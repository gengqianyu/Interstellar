# Linux 网络协议栈零拷贝（Zero-Copy）深度解析

在传统的静态文件下载或消息队列传输（如 Nginx、Kafka）中，把磁盘文件通过 Socket 发送到网络，需要经历 **4 次上下文切换** 和 **4 次内存拷贝**（含 2 次高开销的 CPU 拷贝）。**零拷贝（Zero-Copy）** 技术的核心目标，就是消除不必要的用户态/内核态切换，以及消除最消耗算力和内存带宽的 **Payload（有效载荷）CPU 拷贝**。

---

## 一、核心认知纠偏：什么是“零拷贝”？

很多初学者容易把“零拷贝”误解为“完全不用 CPU、绕过内核协议栈”。事实并非如此：

```text
一个网络数据包 = 协议头部 (ETH/IP/TCP, 约 54～66 字节) + 数据载荷 Payload (1440B～64KB)
```

1. **省掉的是 Payload 数据的 CPU 拷贝**：海量文件字节不再由 CPU 在内存之间来回搬运，而是由 **DMA（Direct Memory Access，直接内存访问）** 直接在磁盘、内核 **Page Cache（页缓存）** 与网卡之间流转。
2. **包头构建与完整协议栈依然运行**：`sendfile()` / `splice()` **并不是**协议栈旁路技术（DPDK / XDP 才是旁路）。`sk_buff` 结构体、TCP/IP 头部构建、路由查找、Netfilter（iptables/nftables）、TC 和 QDisc 排队规则**一个都不少，全部正常生效**。
3. **收益来自“CPU 缓存保护 + 内存带宽释放”**：以发送 1GB 静态文件为例，传统 `read()` + `write()` 需要 CPU 搬运 **2GB** 字节并冲刷掉 L1/L2/L3 缓存（Cache Pollution）；而开启 **TSO（TCP 分段卸载）** 的 `sendfile()` 发送 1GB 文件，CPU 只需要写入几百 KB 的协议头，载荷 **0 字节 CPU 拷贝**。

---

## 二、6 种数据传输方式全景对照矩阵

| 传输方式 | 上下文切换 | 总拷贝次数（DMA + CPU） | 典型特点与核心局限 |
| --- | --- | --- | --- |
| **传统 `read()` + `write()`** | **4 次** | **4 次**（2 DMA + 2 CPU） | 数据绕行用户态缓冲，兼容性最好，但 CPU 和缓存开销最高 |
| **`mmap()` + `write()`** | **4 次** | **3 次**（2 DMA + 1 CPU） | 省去 Page Cache→用户态拷贝；但**存在 `SIGBUS` 陷阱**（他进程截断文件后访问失效页会导致进程崩溃） |
| **早期 `sendfile()`**（无 SG-DMA） | **2 次** | **3 次**（2 DMA + 1 CPU） | 不进用户态，但网卡不支持 SG-DMA 时仍需 CPU 把 Page Cache 拷贝进 Socket Buffer |
| **现代 `sendfile()` + SG-DMA** | **2 次** | **2 次**（2 DMA + **0 CPU**） | **载荷零 CPU 拷贝**；要求网卡支持 **SG-DMA** 与 **Tx Checksum Offload**，应用无法修改数据内容 |
| **`splice()`**（管道共享 Page） | **4 次**（两次系统调用） | **2 次**（2 DMA + **0 CPU**） | 借由内核管道引用共享内存页，支持在任意两个支持 splice 的 fd 间零拷贝（如 `file → socket`、`socket → socket`） |
| **`MSG_ZEROCOPY`**（Linux 4.14+） | 2 次起（含 `ERRQUEUE` 回收） | **1 次发送 DMA** + **0 CPU** | 面向**用户态动态内存**；需锁页（`pin_user_pages`）和异步完成通知，**仅大包（通常 > 10 KB）划算**，小包反而更慢 |

> **说明**：上表 DMA 次数针对“磁盘冷文件 → 网络发送”路径（`MSG_ZEROCOPY` 针对已有用户态内存→网络，故仅记 1 次发送 DMA）。

---

## 三、`skb` 与 `skb_shared_info` 的真实内存结构

零拷贝能够同时兼顾“完整协议栈”与“载荷零 CPU 拷贝”，关键在于 Linux 把 **`struct sk_buff` 元数据**、**线性数据区（协议头）** 与 **非线性页分片区（载荷）** 解耦：

```text
+-----------------------------------+
|      struct sk_buff (元数据)       |  <-- 独立分配自 skbuff_head_cache
|-----------------------------------|
|  head ────────────────────────────┼───┐
|  data ────────────────────────────┼─┐ │
|  tail (偏移量) ───────────────────┼─┼─┼────────────┐
|  end  (偏移量) ───────────────────┼─┼─┼────────────┼───┐
+-----------------------------------+ │ │            │   │
                                      ▼ ▼            ▼   ▼
                线性数据区 (Linear Area, 连续内存)        紧贴 end 无空隙!
                +-----------+------------------------+---+---------------------------+
                | Headroom  | ETH | IP | TCP 包头     |...| struct skb_shared_info    |
                +-----------+------------------------+---+---------------------------+
                ^           ^                        ^   ^ nr_frags: 页分片数         |
               head        data                     tail end frags[0]: {page,off,len}|
                                                           | frags[1]: {page,off,len}|
                                                           | dataref: 引用计数        |
                                                           +-------------------------+
```

- **`struct sk_buff` 与线性数据区是两块分离的内存**，绝不是拼在一起的单一连续块。
- **`struct skb_shared_info` 紧贴在 `skb->end` 之后，中间没有任何空隙**。
- `frags[]` 中保存的不是数据字节本身，而是**物理内存页指针（`struct page *`）、页内偏移量和长度**：

```c
struct skb_shared_info {
    unsigned char   nr_frags;              /* 非线性区包含的物理页数量 */
    skb_frag_t      frags[MAX_SKB_FRAGS];  /* 页分片数组: page 指针 + offset + len */
    /* ... 另含 dataref、frag_list 与 GSO/TSO 元信息 ... */
};
```

---

## 四、`sendfile()` + SG-DMA 内部全过程拆解

```c
ssize_t sendfile(int out_fd, int in_fd, off_t *offset, size_t count);
```

### 第一步：内核查 Page Cache（不触发缺页中断！）

> **常见误区纠错**：在 `sendfile()` 内部，内核态直接检查文件页是否已在 **Page Cache** 中。如果未命中，内核会**直接下发块设备 BIO / DMA 读盘请求**把文件读入 Page Cache，**绝不会触发缺页中断（Page Fault）**！只有当**用户态**直接访问 `mmap()` 映射的虚拟内存且对应物理页不在内存中时，才会触发缺页中断。

### 第二步：构建轻量级 `skb` 并挂载 Page 指针

内核为协议头分配几十到几百字节的线性空间（`skb->head` ～ `skb->end`），然后将 Page Cache 中的物理页引用直接挂载进 `skb_shared_info->frags[]` 并递增页引用计数（`get_page()`）：

```c
/* 伪代码示意：仅写入指针与长度，载荷字节零 CPU 拷贝 */
skb_shinfo(skb)->frags[0].bv_page   = page_cache_page;
skb_shinfo(skb)->frags[0].bv_offset = page_offset;
skb_shinfo(skb)->frags[0].bv_len    = len;
skb_shinfo(skb)->nr_frags++;
```

### 第三步：SG-DMA 分散/聚集发送（硬件前提缺一不可）

零拷贝要真正达成 **0 次 CPU 载荷读取**，网卡硬件必须同时满足**两个前提**：

1. **SG-DMA（Scatter-Gather DMA，分散/聚集直接内存访问）**：网卡驱动把多个不连续的物理地址（描述符 1 指向 `skb` 线性区协议头，描述符 2 指向 `frags[0]` Page Cache 页）填入 Tx Ring，网卡 DMA 控制器在硬件内部把它们拼接成完整的以太网帧发出。
2. **Tx Checksum Offload（发送校验和硬件卸载）**：试想一下，如果网卡不支持校验和卸载，为了计算 TCP/UDP 校验和，CPU 不得不从头到尾**亲自把 Page Cache 里的所有载荷字节读一遍**，缓存依然会被污染、性能大打折扣！

### 第四步：Page 引用归还时机（TCP 需等 ACK！）

- **Tx 完成中断**：网卡发完后释放的是 TCP 发送时生成的**克隆 `skb`**，此时 `dataref` 从 2 降为 1，**Page Cache 的页引用计数仍未释放**！
- **收到对端 TCP ACK**：只有当 `tcp_clean_rtx_queue()` 移除并释放**原始 `skb`** 时，`dataref` 归 0，才会调用 `put_page()` 递减 `frags[]` 中 Page Cache 物理页的引用计数（页本身仍留在 Page Cache 中供复用）。
- **并发修改警示**：如果发送途中文件被其他进程原地覆盖写（In-place overwrite），正在等待重传的 TCP 报文可能会读到**新写入的脏数据**。因此高可靠静态文件服务应避免原地覆盖正在发送的文件（推荐原子写新文件再 `rename()`）。

---

## 五、其他零拷贝与大文件 I/O 方案

### 1. `mmap()` + `write()` 与 `SIGBUS` 陷阱

`mmap()` 把文件 Page Cache 直接映射到进程用户态虚拟地址空间，调用 `write(sock_fd, addr, len)` 时只需内核把映射页的数据拷入 Socket Buffer（仍需 1 次 CPU 拷贝）。

- **重大陷阱**：如果进程 A 用 `mmap()` 映射了一个 10MB 文件，而进程 B 在中途把该文件截断（`truncate`）到 2MB，当进程 A 或内核访问第 3MB 处已失效的虚拟页时，内核会向进程 A 发送 **`SIGBUS` 信号**，默认直接导致进程崩溃！

### 2. `splice()` 管道共享页机制

`splice()` 允许在不经用户态的情况下，通过一个内核 **Pipe（管道）** 在两个文件描述符之间移动数据——本质上是把源端的物理页指针挂入管道环形缓冲区，再从管道转移引用到目标端（如 `socket`）。典型用法需要**两次系统调用（共 4 次上下文切换）**：先 `splice(file_fd → pipe_w)`，再 `splice(pipe_r → sock_fd)`。

### 3. `MSG_ZEROCOPY`（面向用户态动态内存）

对于并非来自磁盘文件、而是在用户态内存中动态生成的数据（如 RPC 响应、内存数据库），Linux 4.14 引入了 `send(fd, buf, len, MSG_ZEROCOPY)`：

1. 内核对 `buf` 对应的用户态内存页执行 **`pin_user_pages()`**（锁页，防止被换出或回收），并直接挂入 `skb_shinfo->frags[]` 供网卡 DMA 发送。
2. 发送完成（TCP 收到 ACK）后，内核通过 Socket 错误队列 **`MSG_ERRQUEUE`** 异步通知应用程序：“这块 `buf` 现在可以安全复用了”。
3. **适用边界**：因为锁页、页表操作与 `ERRQUEUE` 通知本身有固定开销，**仅建议用于大包（通常 > 10 KB）发送**；对于 Redis、普通微服务 RPC 等大量小包场景，`MSG_ZEROCOPY` **反而比普通 `copy_from_user()` 更慢**！

### 4. 超大冷文件：Page Cache 污染、`Direct I/O` 与 `io_uring`

`sendfile()` 依赖 Page Cache，适合**热点文件重复读取**（Nginx 静态资源、Kafka 实时消费追尾）。但如果是**一次性读取数百 GB 的超大冷文件**（如备份、离线分析），大量冷数据会挤出数据库等热缓存造成 **Page Cache 污染**。此时常见替代方案包括：

- **`Direct I/O`（`O_DIRECT`）**：绕过 Page Cache，直接在磁盘与对齐的用户态缓冲区之间进行 DMA 传输（需要应用自行管理缓存与异步调度）。
- **`io_uring`**：Linux 5.1+ 推出的高性能异步 I/O 框架，配合无锁共享提交/完成队列（SQ/CQ）、**Fixed Buffers（注册固定缓冲区）** 以及 **`IORING_OP_SEND_ZC`**，大幅降低系统调用切换开销并支持新一代异步零拷贝。

---

## 六、Mermaid 时序图

### 1. 传统 `read()` + `write()`（4 次拷贝 + 4 次切换）时序图

```mermaid
sequenceDiagram
    autonumber
    participant Disk as 磁盘(块设备)
    participant PC as 内核 Page Cache
    participant User as 用户态 Buffer
    participant SKB as 内核 sk_buff 线性区
    participant NIC as 网卡硬件(NIC)

    Note over User,PC: 切换 1: 用户态 → 内核态 (read 系统调用)
    Disk->>PC: 拷贝 1 (DMA): 读取文件至 Page Cache
    PC->>User: 拷贝 2 (CPU): copy_to_user 拷贝载荷至用户态
    Note over User,PC: 切换 2: 内核态 → 用户态 (read 返回)
    Note over User,SKB: 切换 3: 用户态 → 内核态 (write 系统调用)
    User->>SKB: 拷贝 3 (CPU): copy_from_user 写回 Socket Buffer
    Note over SKB: 内核协议栈封装 TCP/IP/ETH 包头并克隆发送
    SKB->>NIC: 拷贝 4 (DMA): 网卡 DMA 读取头+载荷发送
    Note over User,SKB: 切换 4: 内核态 → 用户态 (write 返回)
```

### 2. `sendfile()` + SG-DMA（2 次 DMA + 0 次 CPU 拷贝 + 2 次切换）零拷贝时序图

```mermaid
sequenceDiagram
    autonumber
    participant User as 用户态应用
    participant VFS as 内核 VFS/Page Cache
    participant Disk as 磁盘(块设备)
    participant Stack as 内核协议栈(sk_buff)
    participant NIC as 网卡硬件(支持 SG-DMA + Tx Csum)

    User->>VFS: 切换 1: 调用 sendfile(sock_fd, file_fd, off, len)
    alt Page Cache 未命中
        VFS->>Disk: 发起块设备 BIO 读盘请求(不触发缺页中断)
        Disk-->>VFS: 拷贝 1 (DMA): 直接写入 Page Cache
    end
    VFS->>Stack: 仅将 Page 指针/偏移/长度挂入 skb_shinfo->frags[] (0 次 CPU 拷贝)
    Note over Stack: CPU 仅构建 TCP/IP/ETH 协议头于线性区
    Note over Stack: 完整经过路由、Netfilter、TC、QDisc,TCP 克隆发送
    Stack->>NIC: 下发 Tx 描述符(描述符1=协议头, 描述符2=Page Cache 页)
    NIC->>NIC: 拷贝 2 (SG-DMA): 硬件直接聚集头+载荷并计算校验和发送
    VFS-->>User: 切换 2: sendfile 返回(内核态 → 用户态)
    Note over Stack,VFS: Tx 完成释放克隆 skb，收到对端 ACK 后释原 skb 才 put_page()
```
