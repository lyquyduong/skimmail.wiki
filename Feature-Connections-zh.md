[English](Feature-Connections) · [Tiếng Việt](Feature-Connections-vi) · **中文**

# 连接与按账户出口

每个账户都可以用自己的路径离开你的服务器。自 **1.0.0** 起，SkimMail 可以把一个
邮箱的流量送过 SOCKS5 proxy，另一个走 HTTP proxy，第三个走 WireGuard 隧道，第四
个走你自己部署的 WebSocket relay——并且会告诉你每一条路径实际被观测到是从哪个公
网地址出去的。

## 它解决什么问题

一台自建服务器上放着好几个邮箱，就意味着它们共用一个公网 IP。邮件服务商看到的是
同一个地址、在同样的时间段、用同一个客户端登录了好几个账户。这种关联一旦形成就撤
不回来，而这正是本功能存在的理由。

不过，配置了出口并不等于它在工作——一个悄悄停止代理的 proxy，看上去和正常工作的
一模一样。所以本页的后半部分讲的是**验证**：Test 按钮背后那次真实的拨号、实测得
到的出口 IP，以及当两条路径原来通向同一个地址时弹出的那条警告。

## 它在哪里

**设置 ▸ Connections & Proxy。** 整个标签页需要 **operator** 及以上角色；只有安
装 WireGuard engine 插件是 owner 专属。

出口在两个地方分配：

- **设置 ▸ Accounts ▸** 选一个账户 **▸ Network egress** —— 账户自己的选择，外加
  一个可选的源 IP。
- **设置 ▸ Groups ▸** 某个 group —— 组内没有自选出口的账户都会继承它。

## 四种出口

| 类型 | 你填什么 | 说明 |
|---|---|---|
| **SOCKS5** | `socks5://user:pass@host:1080` | 也接受 `socks5h://`；用户名和密码可选 |
| **HTTP proxy** | `http://host:8080` | 也接受 `https://`；标准 `CONNECT` 隧道 |
| **WireGuard** | 一份 `wg-quick` 的 `.conf`，或一个内核接口名 | 两种模式，见下 |
| **Relay** | 一个或多个 `wss://` 基址，加一个 token | 你自己部署的 WebSocket→TCP relay |

**WireGuard** 有两种模式，它们不是同一件事的两个变体。*Embedded* 模式用你粘贴或
拖入的配置，在 SkimMail 进程内部跑隧道——不需要 root，不碰宿主机网络——它需要
`skimmail-egress-wg` 插件，Connections 标签页会替你安装并在 “WireGuard engine”
条上报告状态。*OS interface* 模式使用你自己用 `wg-quick` 拉起来的内核接口；
SkimMail 不管理它，只把这个账户的源 IP 钉到你给的地址上。

**Relay** 把 IMAP 包在 WebSocket 里送到一个你自己部署的小服务——可以是
Cloudflare Worker（它的代码嵌在你这份构建里、直接显示在标签页中，所以永远与本服
务器所说的协议版本一致），也可以是我们已经发布的容器镜像，只是换一条命令启动：

```
docker run -d --restart unless-stopped -p 8080:8080 \
  -e RELAY_TOKEN=<your token> \
  ghcr.io/lyquyduong/skimmail:latest skimmail relay
```

没有 `RELAY_TOKEN` 时 relay 拒绝启动，因为一个不做认证的 relay 就是一台开放代
理。它只开放 `RELAY_ALLOW_PORTS` 中的端口，默认是 `993,143`——真正拦住“token 泄
露后变成别人可用的开放代理”的是这份端口白名单，而不是 token 本身。endpoint 必须
是 `wss://`；最多 8 个，按顺序依次尝试，所以主 endpoint 挂掉只多花一次重试，而不
是让账户降级。

这个标签页里的每一项机密——proxy URL、WireGuard 配置、relay token——都用实例主密
钥加密存储，并且是**只写**的：API 只说明是否存有机密，从不返回其内容。保存时把机
密字段留空，就保留原有的值。

## 一个账户如何选择它的出口

解析顺序是固定的，正好三步：

1. **账户自己的**出口，如果有；
2. 否则是它所在 **group 的**出口；
3. 再否则是 **Direct**——服务器自己的地址。

可选的源 IP（`bind_addr`）遵循同样的顺序，而 OS 模式 WireGuard 行自带的源 IP 优
先于这两者。

## 什么流量走出口

走出口的：账户的 **IMAP 连接**、它的 **OAuth token 刷新**（这样服务商看到的是这
个账户始终如一的来源）、为该账户邮件抓取的**远程图片**，以及下面讲的出口 IP 探
测。

不走出口的：**通知与告警投递**，它们直连，因为 webhook 指向的是你自己的
endpoint；以及 **one-click 退订**，它从服务器自己的地址发出——见
[退订短名单](Feature-Unsubscribe-shortlist-zh)。发信没有出口可言，因为 SkimMail
不发信。

## 测试一个出口

某一行上的 **Test** 会通过那个出口打开一条**真实连接**。它不是把行上已有的数字重
放一遍，WireGuard 也一样：隧道是被真正拨通的，而不是被问了一句“你感觉如何”。

目标是某个已经走这个出口的账户的邮件主机——那是 SkimMail 唯一知道你确实想连上去
的主机。这里刻意**不回退到知名服务商**：替一个可能根本不用 Gmail 的人，从你的服
务器连一次 `imap.gmail.com`，等于告诉 Google 一件你从未同意分享的事。当没有账户
分配到这个出口时，这一半会被跳过，而你仍然拿得到出口 IP。

**Relay 是例外**：它的 `/healthz` 自己就能回答，并且一次解决两个要紧的问题——
relay 还活着，以及它所说的协议版本与本次构建一致——所以你刚粘上 endpoint 就能测
试，甚至在它被关掉时也能测。一个能连通但跑着旧代码的 relay 会被报告为失败并写明
两边的版本号，因为版本不一致反正会出问题，只是会更晚、更难懂地出现在同步中途。

测试结果就是填进该行 “last check ok / failed” 印记的东西。**红色结果从不会自动
关掉一行，也从不会挪动任何账户。**

## 观测到的出口 IP

按下 Test 还会**通过**那个出口向一个公共的 echo-IP 服务发送**一次**请求，读回该
服务看到的地址。没有任何东西是从你的配置推断出来的：没人测试过的出口会明确显示为
未确认，而不会被报成正常。没有定时器，同步时也不探测——唯一的触发是有人按下
Test。

那个 echo 服务是第三方。它知道出口地址，也知道有人问了一次；但永远不知道你的邮
箱、你的邮件，或这个出口属于哪个账户。如果你更希望那是你自己的服务，设置：

```
EGRESS_IP_PROBE_URL=https://echo.example.org/ip
```

**Direct** 在这个标签页里有自己的一行，标着 *baseline*。它是你**没有**分配出口的
每个账户实际出去的地址，也是读其它每一行时的参照：如果某个 proxy 观测到的地址和
它相同，那这个 proxy 什么也没做。

地址那一行可能说出四种话，而它们彼此不可互换：

- 一个地址加上看到它的时间——正常的实测结果；
- 一个标着**单次采样**的地址，属于 relay——见下面的限制；
- **尚未探测**——还没有人按 Test；
- **已部署的 relay 说的是协议 v1**——它比这个字段还早，重新用当前构建部署 relay
  才看得到地址。

## 当两个出口来自同一个地址

如果两个*不同的*已启用出口——或一个出口与 Direct——被观测到从同一个地址出去，列表
上方会出现一条警告并点名它们。分散在这些出口上的账户其实根本没有被隔离：服务商看
到的是同一个地址。常见原因是某个出口并没有真的在承载流量（proxy 死了、隧道漏了、
两个 endpoint 共用一个出口节点）。

同样的检查也在**设置 ▸ Accounts** 中按账户而不是按出口的措辞跑一遍。

有两件事它刻意从不报警：**有意**共用一个出口的账户，以及 **relay**。无服务器
relay 每次连接都发一个新地址——实测：三次探测，Cloudflare `2a09:bac5::/32` 里三个
不同的地址——所以拿它去比对会在每次探测后都触发一次假警报，而按时间表喊狼来了的
警告最终没人会读。

## 关掉一个出口是断路器，不是绕路

**1.8.0 的改动，是值得读两遍的破坏性变更。**

关掉一个出口**不会**让它的账户绕道。它们保留这个分配，不会借用所在 group 的出
口，也不会转成 Direct——它们会停止同步并进入 Degraded，直到你把它开回来，或者把
账户挪到别处。同样的 fail-closed 规则适用于机密无法解码的出口，也同等适用于全部
四种类型。

在 1.8.0 之前，关掉一个 proxy 会把它从账户上摘下来，那些账户随后继续**直连同步、
从你自己的地址出去、没有任何提示**——而且那个分配一去不返。被替换掉的正是这种无声
回退。

**删除**一个出口和禁用它不是一回事。数据库会把引用它的每个账户和 group 解绑
（`ON DELETE SET NULL`），这些账户在下一次拨号时走 **Direct**。如果你确实想让某
个账户不经出口同步，请有意识地把它的出口设成 Direct——而不是靠删掉一行。

有一个后果需要知道：账户侧的选择器只列出**已启用**的出口，所以一个指向已关闭出口
的账户，在设置 ▸ Accounts 的卡片上显示为 *Direct*，而实际上服务器正在为它拒绝连
接。在这件事上说真话的是 Connections 标签页——它会写明一个被关掉的出口正扣着多少
个账户。

## 健康状态

每一行都带一个推导出来的状态——**healthy / degraded / down / unknown**——而它是从
SkimMail 已有的信号推导的，不是靠合成探针，所以 “down” 的意思是真实流量正在失
败。

两个信号合并，取更差的那个。**出口自身的存活**：WireGuard 看最后一次握手的年龄
（新于 180 秒是 healthy，老于 600 秒或从未握手是 down）；relay 看一次短暂的
`/healthz` 探测，其中版本不匹配读作 degraded，因为它确实在应答，但真流量一来就会
失败。以及走它的**账户流量**：全部账户都在失败是 down，部分失败是 degraded，都不
失败是 healthy。

一个已经 down 而上面还有账户的出口还会触发 `proxy_down` 告警，每个出口最多 30 分
钟一次，免得一条共用的死路为每个账户各发一条。见
[通知](Feature-Notifications-zh)。

## 限制

| | |
|---|---|
| 起始版本 | 1.0.0（relay 1.8.0，出口 IP 1.8.1） |
| 角色 | operator；安装 WireGuard engine 需 owner |
| Community / Sponsor / Pro | 已配置连接 **3 / 5 / 无限** |
| Relay endpoint | 每行最多 8 个，只能 `wss://`，必须有 token |
| Relay 端口 | 默认 `993,143`（`RELAY_ALLOW_PORTS`） |
| IP 探测 | 仅在按 Test 时，绝不定时 |

- **无服务器 relay 永远给不了你静态 IP。** 如果你的服务商需要白名单地址——Gmail
  context-aware access、Exchange conditional access——请用带固定地址的 VPS 配
  SOCKS5 或 WireGuard，或者把 relay 容器就跑在那台 VPS 上。
- **Relay 不会让你失去 IMAP IDLE。** SkimMail 大约每 3 分钟刷新一次 IDLE、每 25
  分钟回收一次隧道，因为平台会在约 270 秒无数据后关闭套接字、约 30 分钟结束会
  话。没有什么要配置的；写在这里只是为了让日志里的一次重连读起来像例行公事。
- **Relay endpoint 会被筛查内网地址**——private、loopback、link-local 和云元数据
  网段在保存时被拒，DNS 解析之后在连接时再拒一次。
- **Embedded WireGuard 需要它的插件。** 没有 `skimmail-egress-wg` 就建不起隧道，
  其上的账户会 fail closed。

## 它不做什么

- **它不是整台服务器的 VPN。** 只有上面列出的流量会被路由；更新、插件下载和
  webhook 投递都不会。
- **它不给 Web 界面做代理。** *你*怎么访问 SkimMail 是另一个问题——关于 trusted
  proxies 见[安全](Security-zh)。
- **它不能把你藏起来不让邮件服务商看见。** 他们照样收到你的凭据，也照样知道你打
  开了哪个邮箱；变的是他们看到的地址，以及他们把多个账户串起来的能力。
- **它不按出口统计带宽。** WireGuard 行显示来自隧道本身的 RX/TX；此外不做计量。
- **它不定时探测。** 行上的地址可能已经很旧。旁边的时间戳会说它有多旧。

## 另见

- [配置](Configuration-zh) —— `EGRESS_IP_PROBE_URL` 在配置平面中的位置
- [同步与同步健康](Feature-Sync-health-zh) —— 账户上的 “Degraded” 是什么意思，
  以及 auto-stop 与死掉的出口如何相互作用
- [通知](Feature-Notifications-zh) —— `proxy_down` 告警
- [故障排查](Troubleshooting-zh) —— 当病因是出口时的症状
- [运维](Operations-zh) —— 承载 embedded WireGuard 引擎的那个插件

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `76610cb`
