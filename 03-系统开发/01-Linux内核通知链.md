# Linux 内核通知链

## 1. 核心原理

Fast NAT 启动时，USB 蜂窝模组可能还没创建 `usb0`。即使启动时找到了它，模组重启后，名字仍然叫 `usb0`，接口索引却可能从 7 变成 12。Fast NAT 怎么知道该更新这个索引？

Linux 内核用通知链（Notifier Chain）让多个模块订阅同一类事件。发布者只需调用通知链，无须逐个了解订阅模块的实现。

Linux 把每个网络接口表示为一个 `struct net_device` 对象。以太网口、USB 网卡和虚拟 TUN 接口都由网络核心统一管理。驱动负责向网络核心注册、注销设备，网络核心在这些操作过程中调用关心此类事件的模块。

![usb0 注销时，网络核心把同一个设备事件依次交给通知链上的订阅者](assets/01-Linux内核通知链/01-网络设备与通知链.svg)

**通知链串起的是订阅者。哪张网卡发生了什么事，在调用回调函数时才传进来。**

以 Linux 5.4.61 为例，[`net/core/dev.c`](https://github.com/gregkh/linux/blob/v5.4.61/net/core/dev.c) 中的 `netdev_chain` 是网络设备共用的通知链。Fast NAT 把一个 [`struct notifier_block`](https://github.com/gregkh/linux/blob/v5.4.61/include/linux/notifier.h) 节点挂到这条链上。节点的 `notifier_call` 指向回调函数，`next` 连接下一个节点，`priority` 决定调用顺序，数值大的先调用。

这也解释了为什么可以先启动 Fast NAT。此时 `usb0` 对象可能还不存在，但网络设备通知链已经存在。

## 2. 注册时为什么会收到事件

`linkg_fast_nat_uplink.c` 中，Fast NAT 将回调函数放进一个静态节点，启动时注册该节点。

```c
static struct notifier_block g_uplink_notifier =
{
    .notifier_call = _linkg_fast_nat_uplink_notify,
};
```

```c
ret = register_netdevice_notifier(&g_uplink_notifier);
```

注册函数只接收节点地址。它没有要求指定 `usb0`，也没有要求列出感兴趣的事件。假设目标接口名配置为 `usb0`，下面两种启动顺序都要能找到它。

![先插网卡时由内核向新订阅者回放，后插网卡时由网络核心遍历通知链](assets/01-Linux内核通知链/02-注册回放与设备注册.svg)

- **网卡先出现**。系统正常运行期间，内核挂入新节点后，遍历已有网络设备，逐个向这个新节点回放 `NETDEV_REGISTER`。对于已启用的设备，还会回放 `NETDEV_UP`。注册函数返回前，出口索引就可能已经是 7。
- **Fast NAT 先启动**。注册成功时没有匹配的网卡，出口索引保持为 0。以后驱动注册 `usb0` 时，网络核心沿通知链调用各个订阅者，Fast NAT 再将索引更新为 7。

两条路径都使用同一个回调。注册和回放期间内核持有 RTNL 锁，设备注册、注销也受这把锁保护，避免了先查询再订阅时漏掉中间发生的变化。

**注册成功表示已经开始监听。索引为 0 表示当前没有绑定出口。** 如果注册函数本身返回错误，Fast NAT 会清零索引并向上返回错误，终止本次启动。

## 3. 拔掉 USB 网卡，谁调用了回调

以使用 `usbnet` 驱动框架的网卡为例。拔出设备后，驱动执行 `usbnet_disconnect()`，调用 `unregister_netdev(net)`。沿着 Linux 5.4.61 源码往下看，有三个关键位置。

| 位置 | 执行的操作 |
|---|---|
| [`drivers/net/usb/usbnet.c`](https://github.com/gregkh/linux/blob/v5.4.61/drivers/net/usb/usbnet.c) | 驱动取得要注销的 `net_device`，交给网络核心 |
| `net/core/dev.c` | `unregister_netdevice_queue()` 经 `rollback_registered()` 进入 `rollback_registered_many()`，调用 `call_netdevice_notifiers(NETDEV_UNREGISTER, dev)` |
| [`kernel/notifier.c`](https://github.com/gregkh/linux/blob/v5.4.61/kernel/notifier.c) | 网络核心通过 `raw_notifier_call_chain()` 进入通用逻辑，`notifier_call_chain()` 遍历节点，执行下面这行代码 |

```c
ret = nb->notifier_call(nb, val, v);
```

当遍历到 `g_uplink_notifier` 时，这行代码就调用了 `_linkg_fast_nat_uplink_notify()`。把这一次调用的三个参数展开，就能看出回调如何得知是哪张网卡。

| 回调参数 | 本次调用中传入的内容 |
|---|---|
| `nb` | 当前订阅节点 `&g_uplink_notifier` |
| `event` | 本次事件 `NETDEV_UNREGISTER` |
| `data` | 指向网络设备通知信息的指针，其中的 `dev` 指向正在注销的网卡 |

这条调用路径同步执行。Fast NAT 处理完返回 `NOTIFY_DONE`，内核可以继续调用后面的订阅者。只有返回值带有 `NOTIFY_STOP_MASK` 才会让这次遍历提前结束。Fast NAT 更新索引和忽略无关事件时都返回 `NOTIFY_DONE`。

## 4. 如何从所有网卡中找到 usb0

回调先从通知信息中取出设备，再筛选网络命名空间和事件类型。以下代码节选自 `linkg_fast_nat_uplink.c`。

```c
struct net_device *dev = netdev_notifier_info_to_dev(data);

if (!net_eq(dev_net(dev), &init_net) ||
    (event != NETDEV_REGISTER && event != NETDEV_UNREGISTER && event != NETDEV_CHANGENAME))
{
    return NOTIFY_DONE;
}
```

`init_net` 是系统的初始网络命名空间。不同命名空间可以各有一张叫 `usb0` 的网卡，索引也可能相同。Fast NAT 的 Netfilter 钩子注册在 `init_net`，这里也只跟踪同一命名空间的设备。

保留下来的三种事件定义在 [`enum netdev_cmd`](https://github.com/gregkh/linux/blob/v5.4.61/include/linux/netdevice.h) 中，分别表示注册、注销和改名。

接下来才判断接口名。假设当前绑定的是 `usb0`，索引为 7。如果它改名为 `wan0`，收到 `NETDEV_CHANGENAME` 时，`dev->name` 已经是 `wan0`。如果一开始就过滤掉所有名字不等于 `usb0` 的事件，索引 7 会被错误保留。

![旧设备改名后解除绑定，新设备改名后接管出口，旧设备注销不影响新绑定](assets/01-Linux内核通知链/03-改名与旧设备注销.svg)

图中 7 和 12 是示例索引。对照回调中的两个分支，按顺序看四次事件。

```c
config    = linkg_fast_nat_get_config();
old_index = READ_ONCE(g_uplink_ifindex);

if (event != NETDEV_UNREGISTER && strcmp(dev->name, config->uplink_ifname) == 0 &&
    dev->ifindex != config->ethernet_ifindex && dev->ifindex != config->tun_ifindex)
{
    new_index = dev->ifindex;
}
else if (dev->ifindex == old_index)
{
    // 仅解除当前设备的绑定，旧设备的注销通知不能覆盖新绑定。
    new_index = 0;
}
else
{
    return NOTIFY_DONE;
}
```

1. `usb0` 注册。名称匹配，索引也没有与以太网口或 TUN 冲突，记录 7。
2. `usb0` 改名为 `wan0`。名称不再匹配，但它的索引仍是 7，正是之前绑定的设备，清零。
3. 另一张网卡从 `eth2` 改名为 `usb0`。名称匹配，记录新索引 12。
4. `wan0` 注销。它的索引是 7，当前绑定的是 12，直接返回。

如果直接拔掉当前的 `usb0`，即使名字仍然匹配，`event != NETDEV_UNREGISTER` 也不成立，回调走第二个分支，按索引清零。重新插入后，新的注册事件会重新建立绑定。

**按名称找到符合配置的设备，按索引判断离开的是否为当前设备。** 索引只在对应网络命名空间和设备生命周期内标识接口，注销后可能被复用。

## 5. 更新索引后，谁使用它

只有新旧索引不同时，回调才执行 `WRITE_ONCE(g_uplink_ifindex, new_index)` 并记录日志。报文处理路径通过下面的函数读取当前值。

```c
int linkg_fast_nat_uplink_get_ifindex(void)
{
    return READ_ONCE(g_uplink_ifindex);
}
```

![Fast NAT 通知回调写入出口索引，收发钩子用它判断是否进入公网规则](assets/01-Linux内核通知链/04-出口索引与报文处理.svg)

以图中索引为 12 的 `usb0` 为例，`linkg_fast_nat_main.c` 中两个钩子使用同一个索引。

- **发往公网**。在 `POST_ROUTING`，路由已经选好出接口。若 `state->out->ifindex` 为 12，符合处理条件的 IPv4 报文进入 `UPLINK_TX` 规则，检查是否需要做源地址转换。
- **公网回包**。在 `PRE_ROUTING`，若 `state->in->ifindex` 为 12，报文进入 `UPLINK_RX` 规则，检查是否存在需要反向转换的映射。

这样，字符串比较只发生在相关设备事件中。逐包处理只需读取索引并比较整数，也无须长期保存回调中借用的 `net_device *`。这和[对象生命周期与所有权](../02-软件设计/01-对象生命周期与所有权.md)中只读查询返回快照的做法相同。

`NETDEV_DOWN` 只表示接口被关闭，设备仍可以保留原名和索引，所以这里忽略它。**索引非零只说明已匹配到出口。** 接口有没有 IP、路由是否正确、公网能否访问，还需要分别判断。

## 6. 停止监听时要注意什么

```c
void linkg_fast_nat_uplink_stop(void)
{
    unregister_netdevice_notifier(&g_uplink_notifier);
    WRITE_ONCE(g_uplink_ifindex, 0);
}
```

假设 Fast NAT 正绑定 `usb0`，出口索引为 7。下面两条路径都会让 `_linkg_fast_nat_uplink_notify()` 收到 `NETDEV_UNREGISTER`，但注销的对象不同。

| 对照项 | 拔掉 `usb0` | 停止 Fast NAT，`usb0` 仍连接 |
|---|---|---|
| 入口 | [`unregister_netdev()` 的设备注销路径](https://github.com/gregkh/linux/blob/v5.4.61/net/core/dev.c#L7984-L8025) | [`unregister_netdevice_notifier()`](https://github.com/gregkh/linux/blob/v5.4.61/net/core/dev.c#L1519-L1545) |
| 先移除什么 | `usb0` 从设备列表移除，并进入 `NETREG_UNREGISTERING` | `g_uplink_notifier` 从通知链移除，设备列表不变 |
| 谁收到通知 | 网络核心沿通知链分发该设备的注销事件 | 内核遍历仍存在的设备，只对刚移除的订阅者直接调用清理回调 |
| Fast NAT 怎么处理 | 当前索引匹配，`g_uplink_ifindex` 从 7 清到 0；继续监听 | 同一个回调按索引清零，随后 `linkg_fast_nat_uplink_stop()` 再将索引置 0；不再监听 |
| 用户态看到什么 | `ip monitor link` 可看到 `usb0` 被删除 | 停止监听本身不会产生 `usb0` 的 `RTM_DELLINK` |

**Fast NAT 的 `ifindex=7->0` 日志只说明出口解绑，不能单独作为网卡拔出的证据。**

- **资源有效期**。注册前准备好配置，注销返回后再释放回调依赖的资源。Fast NAT 停止时先撤销 Netfilter 钩子并调用 `synchronize_net()`，再停止出口监听。
- **锁的顺序**。启动和停止时，调用者已持有 `control_lock`。如果同步回调再次申请这把互斥锁，调用者会等待自己释放锁。
- **并发访问**。网络设备通知链使用 Raw 类型，由网络核心通过 RTNL 串行处理这里的设备事件。报文处理可以并发读取索引。`READ_ONCE()` 和 `WRITE_ONCE()` 仅约束单次索引访问，不提供互斥或设备引用。

其他子系统也能使用通知链。阅读代码时先看链头的类型，再判断回调能做什么。Atomic 链的回调不能睡眠，Blocking 和 SRCU 链允许在合适的上下文中睡眠，Raw 链由使用它的子系统规定同步方式。

## 7. 在用户态观察同一次变化

在装有 iproute2 的 Linux 系统上，先运行下面的命令，再插拔测试网卡。

```sh
ip monitor link
```

另开终端查看内核日志。假设拔出前索引为 7，重新接入后分配到 12，Fast NAT 的两条日志应当如下（示例）。

```text
LinkG Fast NAT: uplink=usb0 ifindex=7->0
LinkG Fast NAT: uplink=usb0 ifindex=0->12
```

对照 `ip monitor link` 输出行首的索引和接口名。仅关闭接口时可以看到状态变化，但索引仍然保留。拔掉网卡时会看到接口被删除，重新接入后可以检查同名接口的索引是否变化。

`ip monitor link` 使用本机 Netlink 套接字，通过 `NETLINK_ROUTE` 订阅链路多播组（`RTMGRP_LINK`），接收 `RTM_NEWLINK`、`RTM_DELLINK` 等消息。用户态收到的是接口信息，内核回调拿到的是内核对象。两者的事件并非逐条对应，尤其是 Fast NAT 注册时的回放，只调用新订阅者，终端不会因此再出现一遍网卡注册消息。
