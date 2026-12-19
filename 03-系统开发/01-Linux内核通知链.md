# Linux 内核通知链

本文以 Linux 5.4 为参考，介绍通知链的通用机制，并以网络设备生命周期为例说明实际应用。

## 1. 核心原理

通知链（Notifier Chain）是 Linux 内核提供的事件通知机制，用于在不同模块之间建立发布者与订阅者的关系。

发布者负责产生事件，订阅者负责注册回调函数。发布者不需要直接依赖每个订阅模块。

```text
事件发布者
    |
    v
通知链
    |
    +--> 回调 A
    +--> 回调 B
    +--> 回调 C
```

通知链本身不是线程、消息队列或异步任务。通常由发布者在当前执行上下文中同步调用订阅者的回调函数。

## 2. 数据结构

核心结构定义于 `include/linux/notifier.h`：

```c
struct notifier_block {
    notifier_fn_t notifier_call;
    struct notifier_block __rcu *next;
    int priority;
};
```

- `notifier_call`：事件回调函数。
- `next`：指向下一个订阅者。
- `priority`：调用优先级，数值越大越先执行。

回调函数的参数：

```c
int callback(struct notifier_block *nb, unsigned long event, void *data);
```

其中 nb 是当前订阅者，event 是事件类型，data 是发布者提供的事件数据。具体事件及数据类型由对应子系统定义，而不是由通用通知链定义。

## 3. 通知链类型

| 类型 | 主要同步机制 | 回调约束 |
|---|---|---|
| Atomic | 自旋锁、RCU | 不得睡眠 |
| Blocking | 读写信号量 | 可睡眠，须满足调用上下文约束 |
| Raw | 由调用者负责同步 | 由具体子系统规定 |
| SRCU | SRCU、互斥锁 | 可睡眠，适合通知频繁而注销较少的场景 |

选择通知链类型时，必须明确事件发布上下文、注册和注销的并发关系，以及回调是否允许阻塞。Raw 不代表不需要锁。

## 4. 注册、通知与注销

以 Raw 通知链为例，其通用接口为：

- `raw_notifier_chain_register()`：注册订阅者。
- `raw_notifier_call_chain()`：发布事件。
- `raw_notifier_chain_unregister()`：注销订阅者。

内部遍历逻辑位于 `kernel/notifier.c` 的 `notifier_call_chain()`。按照优先级依次调用各订阅者，遇到包含 `NOTIFY_STOP_MASK` 的返回值时停止遍历。

常用返回值包括 `NOTIFY_DONE`（未处理）、`NOTIFY_OK`（正常处理）、`NOTIFY_STOP`（停止传播）和 `NOTIFY_BAD`（错误并停止传播）。事件能否被拒绝取决于发布者是否检查并处理返回值。

## 5. 网络设备通知链

Linux 使用 `struct net_device` 表示网络接口。物理网卡和虚拟网卡均可以对应独立的 net_device 对象。

Linux 5.4 在 `net/core/dev.c` 中定义全局 Raw 通知链 `netdev_chain`。它不是每个网卡独立维护的一条链。

网络模块使用：

```c
register_netdevice_notifier(&nb);
unregister_netdevice_notifier(&nb);
```

注册时不指定具体网卡。事件发生时，发布者通过事件数据传递对应设备，订阅者自行筛选。

| 事件 | 含义 |
|---|---|
| NETDEV_REGISTER | 网络设备注册 |
| NETDEV_UNREGISTER | 网络设备注销 |
| NETDEV_UP | 网络设备启用 |
| NETDEV_DOWN | 网络设备关闭 |
| NETDEV_CHANGENAME | 网络设备名称改变 |
| NETDEV_CHANGE | 网络设备状态变化 |

设备存在、管理状态启用、载波有效及业务可达是不同概念，不能仅凭 REGISTER 或 UP 判断链路可用。

注册网络设备通知者时，Linux 5.4 还会同步向新订阅者重放已有设备的 REGISTER 事件，以及已启用设备的 UP 事件。注销订阅者时也存在针对已有设备的合成清理通知。因此必须在注册前完成回调所依赖的资源初始化，注销完成后再释放相关资源。

## 6. USB 网卡拔出案例

USB 网卡拔出后，usbnet 驱动注销对应网络设备。Linux 5.4 的主要调用路径如下（省略辅助步骤）：

```text
usbnet_disconnect()
    unregister_netdev()
        unregister_netdevice()
            unregister_netdevice_queue()
                rollback_registered()
                    rollback_registered_many()
                        call_netdevice_notifiers(NETDEV_UNREGISTER, dev)
                            call_netdevice_notifiers_extack()
                                call_netdevice_notifiers_info()
                                    raw_notifier_call_chain()
                                        notifier_call_chain()
                                            nb->notifier_call()
```

网络设备注销路径在 RTNL 保护下执行。设备已进入注销流程，通知回调可以获得设备信息，但不能将该设备视为仍可正常发送数据的接口。

网络设备事件数据通常通过 `struct netdev_notifier_info` 传递。使用 `netdev_notifier_info_to_dev(data)` 获取对应的 net_device，而不是直接将 data 强制转换为 net_device 指针。

## 7. 实际应用：动态网络接口绑定

例如嵌入式设备使用 USB 蜂窝模组提供 usb0，模组重启后可能注销旧网卡并创建新网卡。即使名称仍然是 usb0，其 ifindex 和对象也可能发生变化。

依赖该接口的内核模块可以订阅网络设备事件：

- REGISTER：匹配目标接口，更新当前接口标识。
- UNREGISTER：仅在注销设备与当前绑定一致时解除绑定。
- CHANGENAME：重新判断设备是否符合配置名称。
- 按需过滤网络命名空间，例如仅处理 `init_net` 中的设备。

名称用于匹配配置，ifindex 用于标识当前命名空间中的接口实例；ifindex 并非永久身份，注销后可能被复用。

通知回调中的临时设备指针不能无保护地保存到异步任务中。若需跨回调使用设备对象，必须建立适当的引用及生命周期保护，并另外判断设备是否仍可用于业务操作。

## 8. 内核通知链与用户态 Netlink

内核通知链用于内核模块之间的同步事件通知。用户态程序不能直接注册内核 notifier_block。

用户态可以通过 RTNETLINK 订阅网络接口变化：

- Socket 地址族：AF_NETLINK。
- 协议：NETLINK_ROUTE。
- 多播组：RTMGRP_LINK。
- 常见消息：RTM_NEWLINK、RTM_DELLINK。

在具备 iproute2 的 Linux 系统上，可使用以下命令观察接口事件：

```sh
ip monitor link
```

| 对比项 | 内核通知链 | RTNETLINK |
|---|---|---|
| 使用者 | 内核模块 | 用户态程序 |
| 传递方式 | 同步回调 | Socket 消息 |
| 事件数据 | 内核对象或结构体 | 序列化消息及属性 |
| 执行上下文 | 发布者调用上下文 | 用户态接收线程 |

RTNETLINK 消息与内核通知事件不是严格一一对应。用户态需要考虑接收缓冲区溢出及状态重新同步，例如通过 RTM_GETLINK 获取当前接口列表。

Netlink 是本机内核与用户态之间的通信机制，不依赖 TCP/IP 网络连接。

## 9. 设计准则

- 回调应保持简洁，避免长时间阻塞事件发布者。
- 遵守调用上下文和锁顺序，避免重复获取调用者已持有的锁。
- 注册前完成初始化，注销并确认相关异步工作退出后再释放资源。
- 区分事件通知、对象生命周期保护与业务状态判断。
- 通知链负责事件分发，不自动提供异步调度、事件持久化或业务可靠性保证。

## 10. 源码阅读索引

以下路径对应 Linux 5.4，可结合实际目标平台源码阅读：

| 文件 | 阅读重点 |
|---|---|
| [include/linux/notifier.h](https://github.com/torvalds/linux/blob/v5.4/include/linux/notifier.h) | 数据结构、通知链类型及返回值 |
| [kernel/notifier.c](https://github.com/torvalds/linux/blob/v5.4/kernel/notifier.c) | 注册、注销、优先级及回调遍历 |
| [include/linux/netdevice.h](https://github.com/torvalds/linux/blob/v5.4/include/linux/netdevice.h) | 网络设备、事件类型及事件数据 |
| [net/core/dev.c](https://github.com/torvalds/linux/blob/v5.4/net/core/dev.c) | 网络设备通知链及设备生命周期 |
| [drivers/net/usb/usbnet.c](https://github.com/torvalds/linux/blob/v5.4/drivers/net/usb/usbnet.c) | USB 网卡断开及注销 |
| [net/core/rtnetlink.c](https://github.com/torvalds/linux/blob/v5.4/net/core/rtnetlink.c) | 用户态网络设备事件通知 |

厂商内核可能存在修改，具体调用顺序及同步约束应以目标平台源码为准。
