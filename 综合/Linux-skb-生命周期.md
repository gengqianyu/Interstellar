# Linux `sk_buff`（`skb`）生命周期详解

在 Linux 内核网络协议栈中，**`sk_buff`（Socket Buffer，套接字缓冲区，简称 `skb`）** 是贯穿收包（Ingress）、转发（Forwarding）与发包（Egress）全链路的核心元数据结构体。你可以把它想象成一张贴在快递包裹外的“物流运单”——真正装货的“纸箱”（数据缓冲区）与运单本身在内存中是分离的，协议栈各层只需移动运单上的偏移量/指针即可完成封装和解封装，无需反复搬运数据。

---

## 一、`sk_buff` 核心内存布局与四指针操作

### 1. 元数据与数据缓冲区的真实布局

> **常见误区纠错**：`head`、`data`、`tail`、`end` **并不存在数据缓冲区内部**，它们是 `struct sk_buff` 元数据结构体里的字段；而且在 **64 位 Linux 内核**（默认启用 `NET_SKBUFF_DATA_USES_OFFSET`）中，`head`、`data` 是指针，而 `tail`、`end` 以及 `mac_header`、`network_header`、`transport_header` 是相对于 `skb->head` 的 **4 字节无符号整数偏移量**（`sk_buff_data_t`），用来节省结构体体积。

```text
+-----------------------------------+
|      struct sk_buff (元数据)       |  <-- 来自 skbuff_head_cache slab
|-----------------------------------|
|  sk      (关联的 struct sock *)    |
|  dev     (网络设备 net_device *)   |
|  len / data_len / truesize        |
|  protocol (如 0x0800 IPv4)         |
|  users   (refcount_t 元数据计数)   |
|  mac_header / network / transport |  <-- 64位下为相对 head 的偏移量
|  head    (指针) ──────────────────┼───┐
|  data    (指针) ──────────────────┼─┐ │
|  tail    (偏移量) ────────────────┼─┼─┼────────┐
|  end     (偏移量) ────────────────┼─┼─┼────────┼────────┐
+-----------------------------------+ │ │        │        │
                                      │ │        │        │
                                      ▼ ▼        ▼        ▼
       线性数据缓冲区 (Linear Data Buffer)                 紧贴 end 无空隙
       +-----------+------------------------+-----------+--------------------+
       | Headroom  |      有效数据区         | Tailroom  | struct             |
       | (预留头)   |  [MAC | IP | TCP | 载荷]| (预留尾)  | skb_shared_info    |
       +-----------+------------------------+-----------+--------------------+
       ^           ^                        ^           ^ | dataref (引用计数)|
      head        data                     tail        end| nr_frags / frags[]|
                                                          +--------------------+
```

- **Headroom（头部预留空间）**：`skb->head` 到 `skb->data` 之间，用于在发包时向前压入各层协议头（如 TCP、IP、以太网头），避免重新分配内存。
- **Tailroom（尾部预留空间）**：`skb->tail` 到 `skb->end` 之间，用于在数据末尾追加字节。
- **`struct skb_shared_info`（共享信息区）**：紧贴在 `skb->end` 之后，存放非线性分片页数组 `frags[]`、分片链表 `frag_list`、**GSO（Generic Segmentation Offload，通用分段卸载）** 信息，以及数据区引用计数 **`dataref`**。

### 2. 四大经典指针移动操作

| 函数 | 移动方向 | 作用与典型场景 | 长度变化 |
| --- | --- | --- | --- |
| `skb_reserve(skb, len)` | `data` 与 `tail` 同时**右移** `len` | 在空缓冲区前端预留 Headroom（发包分配 `skb` 后常用） | `skb->len` 不变 |
| `skb_put(skb, len)` | `tail` **右移** `len` | 在**尾部追加**新数据（如收包写入真实帧长后调用） | `skb->len += len` |
| `skb_push(skb, len)` | `data` **左移** `len` | 在**头部压入**协议头（**发包封装** TCP/IP/ETH 头） | `skb->len += len` |
| `skb_pull(skb, len)` | `data` **右移** `len` | 从**头部剥离**协议头（**收包解封装** ETH/IP/TCP 头） | `skb->len -= len` |

---

## 二、收包路径（Ingress）`skb` 生命周期拆解

### 阶段 1：预分配数据页 → 网卡 DMA 写入 → 构造 `skb`

> **DMA 时序重要纠错**：接收端**绝不是**先调用 `napi_alloc_skb()` 再让网卡 DMA 写入。现代高速驱动的真实顺序是：**先预分配裸数据页挂到 Rx Ring → 网卡 DMA 写入 → 中断触发 NAPI `poll()` 后才创建 `skb` 并关联已填满的数据页 → 再补充新的空页给 Rx Ring。**

1. **预分配与挂环**：驱动初始化及收包补充阶段，预先从内核页分配器（如 **`page_pool`** 页池）申请物理内存页，把其 **DMA（Direct Memory Access，直接内存访问）** 地址填入网卡 **Rx Ring Buffer（接收环形缓冲区）** 的描述符中。
2. **网卡 DMA 写入**：数据帧到达网卡后，网卡硬件直接把帧字节 DMA 写入这些预分配的空页，随后触发硬中断，驱动屏蔽**当前队列**中断并调度 **NAPI（New API，中断+轮询结合机制）**。
3. **NAPI `poll()` 中构造 `skb`**：
   - 在 `poll()` 里取出已写入数据的裸页后（先执行 XDP 程序，详见第五节），只有放行（`XDP_PASS`）时才调用 **`napi_alloc_skb()`** 或 **`napi_build_skb()`**（/ `build_skb()`）从 **`skbuff_head_cache`** Slab 缓存池分配 `struct sk_buff` 元数据，并把已收满的数据页挂到该 `skb` 上（`skb_add_rx_frag()` 或直接作为线性头缓冲）。
   - 同时设置 `skb->dev = dev`，并重新申请一张新空页补回 Rx Ring。

### 阶段 2：二层链路层处理（L2）

- **关键函数**：`eth_type_trans()` → `napi_gro_receive()` → `__netif_receive_skb_core()`
- **核心动作**：
  1. **`eth_type_trans(skb, dev)`** 一次性完成三件核心操作：
     - 调用 `skb_reset_mac_header(skb)` 把 `mac_header` 偏移量记录在当前 `skb->data`（以太网帧头起始）。
     - 调用 `skb_pull_inline(skb, ETH_HLEN)` 将 `skb->data` **向后移动 14 字节**（剥离以太网头，使其指向 IP 头）。
     - 解析帧目的 MAC 设置 `skb->pkt_type`（本机/广播/组播/其他），并返回 `EtherType`（如 IPv4 `0x0800`、IPv6 `0x86DD`）赋值给 `skb->protocol`。
  2. 如果开启了 **GRO（Generic Receive Offload，通用接收卸载）**，则同流小包会在 `napi_gro_receive()` 中被合并到 `skb_shared_info->frag_list` 或 `frags[]` 中，降低协议栈逐包开销。

### 阶段 3：三层网络层处理（L3）

- **关键函数**：`ip_rcv()` → `ip_route_input_noref()` → `ip_local_deliver()` → `ip_local_deliver_finish()`
- **核心动作**：
  1. **`ip_rcv()`**：调用 `skb_reset_network_header(skb)` 记录 IP 头偏移量，校验 IP 版本、长度与头部校验和，并触发 Netfilter `PREROUTING`。
  2. **路由绑定**：`ip_route_input_noref()` 查询 **FIB（Forwarding Information Base，转发信息库）**，把目标路由项 `struct dst_entry` 挂到 `skb->_skb_refdst`，决定走向“本地接收”还是“转发”。
  3. **剥离 IP 头**：若为本地接收，经过 Netfilter `INPUT` 后，在 **`ip_local_deliver_finish()`** 中调用 `__skb_pull(skb, ip_hdrlen(skb))` 跳过 IP 头（20B 或含选项），使 `skb->data` 指向传输层头，然后经 `ip_protocol_deliver_rcu()` 按 `iph->protocol` 分发至 L4。

### 阶段 4：四层传输层处理（L4）与 Socket 入队

- **关键函数**：`tcp_v4_rcv()` / `udp_rcv()`
- **核心动作**：
  1. 记录传输层头部偏移量（`skb_reset_transport_header(skb)`），并查找匹配的 `struct sock`。
  2. **UDP / RAW 路径**：调用 **`sock_queue_rcv_skb()`** 检查接收缓冲区配额（`sk_rmem_alloc`），通过 `skb_set_owner_r(skb, sk)` 绑定 `skb->sk`，然后直接追加到 `sk->sk_receive_queue` 并调用 `sk->sk_data_ready(sk)` 唤醒用户态。
  3. **TCP 路径**：因 TCP 涉及复杂状态机与字节流有序性，不直接走 `sock_queue_rcv_skb()`：
     - 如果用户进程当前正持有 Socket 锁，数据包会先暂存到 **`sk->sk_backlog`** 后备队列，等解锁时统一处理。
     - 若按序到达，经 **`tcp_queue_rcv()`**（或快速路径 `tcp_data_queue()`）追加进 `sk->sk_receive_queue` 并唤醒进程。
     - 若乱序到达，数据包被插入 **`tp->out_of_order_queue`** —— **从 Linux 4.9 开始，该乱序队列已从链表重构为红黑树（`struct rb_root`）**，将高丢包重排场景下的插入/查找复杂度从 O(N) 降至 O(log N)。

### 阶段 5：用户态读取（部分读不会立刻释放 `skb`）

用户态调用 `read()` / `recvfrom()` / `recvmsg()` 时：

1. **UDP（数据报语义）**：一次 `recvfrom()` 消费一个完整报文，即使应用传入的 `buf` 比报文短，多余字节也会被截断丢弃，该 `skb` 读取后随即出队释放。
2. **TCP（字节流语义）**：一次 `read(fd, buf, 100)` 可能只读取了一个 1460 字节 `skb` 的前 100 字节。内核只推进已拷贝偏移量（`tp->copied_seq`），**该 `skb` 会继续留在 `sk_receive_queue` 队首，绝不会立刻释放**。只有当该 `skb` 内所有有效载荷都被读完时，内核才会调用 **`sk_eat_skb()`** 将其出队并释放。

### 阶段 6：销毁、双引用计数与释放语义区分

#### 1. `kfree_skb()` vs `consume_skb()` vs `napi_consume_skb()`

| 释放函数 | 使用语义 | 监控与 Tracepoint 行为 |
| --- | --- | --- |
| **`kfree_skb()`**（Linux 5.17+ 推荐 `kfree_skb_reason()`） | **异常丢包释放**（如校验失败、防火墙拦截、缓冲区满、无匹配 Socket） | 触发 `skb:kfree_skb` tracepoint，可被 `dropwatch` / eBPF 捕获丢包原因 |
| **`consume_skb()`** | **正常消费释放**（如应用正常读完、发包正常完成） | 不计入异常丢包统计，走 `skb:consume_skb` tracepoint |
| **`napi_consume_skb()`** | NAPI `poll()` 批处理上下文中的**正常释放**（如 Tx 清理） | 支持把释放的 `struct sk_buff` 批量放回当前 CPU 的 NAPI 本地缓存池，速度最快 |

#### 2. 双引用计数机制：`skb->users` vs `skb_shared_info->dataref`

释放一个 `skb` 时内核依次处理两层引用计数，防止共享内存被提前回收：

- **`skb->users`（位于 `struct sk_buff`，类型为 `refcount_t`）**：记录有多少地方正在引用**这个 `sk_buff` 元数据头**。调用 `skb_get()` 会加 1；调用 `kfree_skb()` / `consume_skb()` 会减 1，减到 0 时才会调用 `__kfree_skb()` 进入真正的销毁流程（先 `skb_orphan()` 解绑 Socket、`dst_release()` 释放路由，再回收数据区与元数据）。
- **`skb_shared_info->dataref`（位于共享信息区，类型为 `atomic_t`）**：记录有多少个 `sk_buff` 正在共享**同一份数据缓冲区与 `frags[]` 页面**。调用 `skb_clone()` 时，新旧 `skb` 各自拥有独立的元数据头（`users = 1`），但共享同一份数据区，因此 `dataref` 会加 1。只有当所有克隆的 `skb` 都被释放、`dataref` 归零时，底层的线性缓冲区和非线性分片页才真正归还给内存分配器。

---

## 三、发包路径（Egress）`skb` 生命周期

发送端 `skb` 的生命周期与接收端相反，而且 TCP 为了支持丢包重传，引入了 **“克隆 + Tx/ACK 双阶段释放”** 机制：

1. **创建与预留头**：用户态调用 `send()`/`write()` 后，TCP 通过 `sk_stream_alloc_skb()`（或 `sk_page_frag` 页片复用）分配 `skb`，并调用 `skb_reserve()` 预留足够的 Headroom；UDP/RAW 则常用 `sock_alloc_send_skb()`。
2. **数据写入**：将用户态数据 `copy_from_user()` 拷贝进 `skb` 数据区（`skb_put()` 推进 `tail`）；若是零拷贝 `sendfile()`，则直接把 Page Cache 物理页指针挂入 `skb_shared_info->frags[]`。
3. **TCP 克隆入重传队列**：TCP 发送数据前**必须执行 `skb_clone()`**：
   - **原始 `skb`** 留在 Socket 的**重传队列（`tcp_rtx_queue`）**中，等待对端 ACK。
   - **克隆 `skb`**（共享同一份数据区，`dataref` 变为 2）继续向下发送。
4. **逐层压头封装**：内核沿 L4（TCP/UDP）→ L3（IP）→ L2（`eth_header()`）依次调用 **`skb_push()`** 将协议头压入预留的 Headroom 中。
5. **双阶段释放**：
   - **第一阶段（Tx 完成）**：网卡 DMA 发送完毕并触发 Tx 中断/NAPI 后，驱动解除 DMA 映射，调用 `napi_consume_skb()` / `dev_consume_skb_any()` 释放**克隆 `skb`**。此时 `dataref` 从 2 降为 1，**底层数据页依然保留在内存中**！
   - **第二阶段（收到对端 ACK）**：直到收到对端发回确认该段序号的 TCP ACK 后，`tcp_clean_rtx_queue()` 才从重传队列移除并释放**原始 `skb`**，此时 `dataref` 归零，数据页才真正释放回内存。

---

## 四、`skb_clone()` vs `pskb_copy()` vs `skb_copy()` 对比

在协议栈抓包（`tcpdump`）、TCP 重传、桥接转发或修改包头/载荷时，内核根据修改范围选择三种不同的复制语义：

| 函数 | 复制 `struct sk_buff` 元数据？ | 复制线性数据区（协议头）？ | 复制非线性分片页（`frags[]`）？ | 性能开销与典型场景 |
| --- | --- | --- | --- | --- |
| **`skb_clone()`** | 是 | 否（共享，`dataref++`） | 否（共享） | **最低**。适用于只改元数据不改数据的场景，如 TCP 重传发送、`tcpdump` 抓包镜像 |
| **`pskb_copy()`** | 是 | **是**（仅拷贝线性区） | 否（共享，`page_ref++`） | **中等**。适用于需要修改协议头（如 IP/VLAN/MAC 改写、封装隧道头）但不碰载荷的场景 |
| **`skb_copy()`** | 是 | 是 | **是**（全量深度拷贝） | **最高**。适用于需要修改非线性载荷数据的场景（如某些深层报文改写/加密处理） |

---

## 五、特殊路径：XDP 与转发（Forwarding）

1. **XDP 丢弃（`XDP_DROP`）——绝不调用 `kfree_skb()`！**
   - **重大纠错**：**XDP（eXpress Data Path，内核极速数据路径）** 运行在网卡驱动 `poll()` 刚拿到 DMA 裸数据页、**尚未分配 `struct sk_buff` 之前**。此时传入 eBPF 程序的上下文结构是 **`struct xdp_buff`**。
   - 如果 XDP 返回 `XDP_DROP`，驱动直接把原始数据页**回收到 `page_pool` 或 Rx Ring 复用**，根本没有 `skb` 存在，因此**绝不会调用 `kfree_skb()`**，这也是它能达到千万级 PPS（每秒包数）丢包性能的原因。
2. **三层转发（Forwarding）路径**：
   - `skb` 经 `ip_rcv()` → `PREROUTING` → 路由查找发现目标 IP 非本机且开启 `ip_forward=1`，**不会**进入 L4 或 Socket 队列，而是进入 `ip_forward()`（扣减 TTL、触发 `NF_INET_FORWARD`）→ `ip_output()` → `POSTROUTING` → `dev_queue_xmit()` 从出口网卡发出。发完后由 Tx 完成中断调用 `napi_consume_skb()` / `dev_consume_skb_any()` 释放。

---

## 六、Mermaid 时序图

### 1. 收包路径（Ingress）`skb` 生命周期与指针变化时序图

```mermaid
sequenceDiagram
    autonumber
    participant NIC as 网卡硬件(NIC)
    participant Drv as 驱动/NAPI poll()
    participant XDP as XDP Hook(无skb)
    participant L2 as 链路层(eth_type_trans)
    participant L3 as 网络层(IPv4)
    participant L4 as 传输层(TCP/UDP)
    participant App as 用户态应用

    Note over Drv: 预分配空页(page_pool)挂入 Rx Ring
    NIC->>Drv: DMA 写入帧到预分配页,触发中断并屏蔽当前队列
    Drv->>XDP: 传递 xdp_buff(指向裸数据页,尚未分配 skb)
    alt 返回 XDP_DROP
        XDP-->>Drv: 直接回收裸页至 page_pool(绝不调 kfree_skb)
    else 返回 XDP_PASS
        XDP-->>Drv: 放行进入协议栈
        Drv->>L2: napi_alloc_skb()/napi_build_skb() 关联数据页(skbuff_head_cache),并补新页到 Rx Ring
        Note over L2: eth_type_trans() 记录 mac_header 并 skb_pull(14) 剥离以太网头
        L2->>L3: napi_gro_receive() → __netif_receive_skb_core() → ip_rcv()
        Note over L3: reset_network_header,查 FIB 路由绑 _skb_refdst
        Note over L3: ip_local_deliver_finish() 执行 skb_pull(iphdrlen) 剥离 IP 头
        L3->>L4: ip_protocol_deliver_rcu() → tcp_v4_rcv() / udp_rcv()
        alt 异常丢弃(校验失败/防火墙/无 Socket)
            Note over L4: 调用 kfree_skb() 记录异常丢包 tracepoint
        else 正常入队
            Note over L4: UDP 走 sock_queue_rcv_skb()，TCP 走 sk_backlog/tcp_queue_rcv(乱序入红黑树)
            L4->>App: sk_data_ready 唤醒,read()/recv() 拷贝载荷
            Note over L4: TCP 仅部分读取时不释放，读完调 sk_eat_skb() + consume_skb()
        end
    end
```

### 2. 发包路径（Egress）`skb` 克隆、封装与 Tx/ACK 双阶段释放时序图

```mermaid
sequenceDiagram
    autonumber
    participant App as 用户态应用
    participant TCP as 内核 TCP 层(L4)
    participant RTX as TCP 重传队列
    participant IP as 内核 IP/L2 层
    participant Drv as 网卡驱动(Tx Ring)
    participant NIC as 网卡硬件/网络

    App->>TCP: send() 写入数据
    Note over TCP: sk_stream_alloc_skb() 分配 skb,skb_reserve() 预留 Headroom
    Note over TCP: copy_from_user() 写入载荷(skb_put 推进 tail)
    TCP->>RTX: 原始 skb 保留在 tcp_rtx_queue(users=1, dataref=1)
    TCP->>IP: skb_clone() 克隆出发送副本(共享数据页,dataref=2)
    Note over IP: skb_push 压入 TCP 头 → IP 头 → 14B 以太网头
    IP->>Drv: dev_queue_xmit() → ndo_start_xmit()
    Note over Drv: DMA 映射,填 Tx Ring,敲 Doorbell
    Drv->>NIC: 硬件 DMA 读取头+载荷发送至网络
    NIC-->>Drv: 发送完成触发 Tx 中断 / NAPI 清理
    Note over Drv: 阶段 1: 释放克隆 skb(napi_consume_skb),dataref 降为 1,数据页仍保留
    NIC-->>TCP: 收到对端 TCP ACK 报文
    TCP->>RTX: tcp_clean_rtx_queue() 移除已确认原始 skb
    Note over RTX: 阶段 2: 释放原始 skb(consume_skb),dataref 归 0,真正归还数据页与缓存
```
