[English](Home) · [Tiếng Việt](Home-vi) · **中文**

# SkimMail

**一次浏览你所有的收件箱。** SkimMail 是一个轻量、自托管、以*阅读优先*
（read-first）为原则的多账户邮件阅读器：IMAP 内核，支持 Gmail 与 Outlook 的
OAuth，打包成单个内嵌 React 界面的 Go 可执行文件。SQLite 已内置，因此一套可用的
安装不需要数据库服务器、不需要消息队列，也不需要任何外部服务。

> **当前版本：1.18.0**（2026-09-18）· Linux 与 macOS，amd64 与 arm64 ·
> Community Edition 免费。

---

## 从这里开始

| 如果你想…… | 请看 |
|---|---|
| 在十分钟内跑起来 | **[Installation](Installation-zh)** |
| 指向你自己的域名、配置 OAuth、修改登录方式 | **[Configuration](Configuration-zh)** |
| 弄清某个功能到底做什么 | 下方的 **功能页** |
| 备份、看日志、升级、安装插件 | **[Operations](Operations-zh)** |
| 给别人一个登录账号，或者收回一个 | **[用户与角色](Users-and-roles-zh)** |
| 在暴露到公网之前加固 | **[Security](Security-zh)** |
| 修复出问题的地方 | **[Troubleshooting](Troubleshooting-zh)** · **[FAQ](FAQ-zh)** |

从零到一个能用的收件箱，最快的路径：

```bash
curl -fsSLO https://lyquyduong.github.io/skimmail/docker-compose.yml
docker compose up -d
# 然后打开 http://localhost:8080
```

首次启动时，SkimMail 会打印一个**一次性 claim code**。你需要它来创建第一个账户；
正是它能阻止陌生人抢在你之前接管这套实例 —— 参见 [Security](Security-zh)。

---

## SkimMail 能做什么

**同时读取来自各处的邮件**

- **多账户 IMAP** —— 任意服务器，只需主机、端口和一个应用专用密码。
- **Gmail 与 Outlook 的 OAuth**（IMAP 上的 XOAUTH2）。可选，并且使用**你自己的**
  Google 或 Azure 应用凭据 —— SkimMail 没有共享应用，也不会回连任何厂商。自
  **1.18.0** 起，没有公网 HTTPS 地址的实例也能连接：批准登录后，把加载失败
  的那个地址复制下来，再粘贴回去即可。见
  [应用专用密码还是 OAuth？](Gmail-or-Outlook-sign-in-choice-zh) 与
  [Accounts（账户）](Feature-Accounts-zh)。
- **统一收件箱**，含轻量会话线索与三栏布局。阅读窗格运行在沙箱中：HTML 会被净化，
  远程图片在你按下 **Show images** 之前一律拦下——而当你按下时，是 SkimMail 自己
  经由该账户的 egress 去取。见[邮件中的远程图片](Feature-Remote-images-zh)。
- **账户分组** —— 可命名、可着色，让十几个邮箱依然清晰。
- **实时收信** —— IMAP IDLE 通过 WebSocket 推送到浏览器，并以轮询作为兜底。无论
  浏览器是否打开，后端都持续同步。
- **两级搜索** —— 针对主题与发件人的本地 SQLite FTS5 索引，并在本地索引无法回答
  时可选回退到服务端搜索。见[搜索](Feature-Search-zh)。

**快速处理完它们**

- 稍后提醒（snooze）、置顶、带邮件计数的分栏收件箱、多选批量操作，以及一键退订
  （RFC 8058）。
- **已加星标** —— 你标记过的所有邮件，跨全部账户，汇总为一个视图
  （[已加星标](Feature-Starred-zh)，1.13.0）；以及阅读窗格里的**移动到文件夹**，
  撤销方式与归档相同（[移动到文件夹](Feature-Move-to-folder-zh)，1.13.0）。
- **被静音的发件人与 VIP** 会列在 Settings ▸ Security 中并可撤销，且自 1.13.0 起
  只属于你自己，而不再属于整个实例。见
  [静音与 VIP 发件人](Feature-Muted-and-VIP-senders-zh)。
- 全程键盘优先，另有专注／分拣模式和命令面板（<kbd>⌘K</kbd>）。
- 可作为 **PWA** 安装，并支持浏览器 **Web Push**，只推送你真正在意的邮件。
- 界面支持 **English、Tiếng Việt 与中文**，深色与浅色主题。
- **标签** —— 按 <kbd>T</kbd> 手动给一封邮件打标签，或者让规则在邮件到达时打上；
  一键筛选、`tag:` 搜索操作符，以及用来重命名、合并或彻底移除一个标签的橡皮擦（均
  自 1.16.0 起）。见[标签](Feature-Tags-zh)——以及可选的只读芯片，用来显示你在另
  一个邮件客户端里设置的标签：[服务器关键字](Feature-Server-keywords-zh)。
- **截图安全模式** —— 把屏幕上的每一个地址、姓名和主题都换成逼真的替代内容，让你
  可以在不公开自己邮件的前提下截取界面。默认关闭；见
  [截图安全模式](Feature-Screenshot-safe-mode-zh)。

**像基础设施一样运维**

- **规则与信号** —— 匹配邮件后打标签、通知你，或调用 webhook。渠道包括 Telegram、
  Slack、Discord、Teams 和 Google Chat。
- **按账户出口（egress）** —— 让每个账户的 IMAP 流量分别走 SOCKS5/HTTP 代理、内嵌的
  WireGuard 隧道，或你自行部署的 serverless relay。出口是**失败即关闭**的：所选
  通道不通时，该账户会被标记为 degraded 并停止同步，而不会悄悄从你的家庭 IP 泄漏
  出去。
- **同步健康度** —— 一块看板显示哪些账户落后，并在反复失败时自动停止并告警。
- **备份与恢复** —— 加密归档，按计划执行，可写入本地目录或任意兼容 S3 的存储桶。
- **有上限且加密的邮件正文缓存** —— 正文留在磁盘上，第二次阅读即时完成；默认静态
  加密，按容量与保留期限封顶，并随所属账户一起删除。见
  [邮件正文缓存](Feature-Message-body-cache-zh)。
- **自我升级** —— 基于已签名的发行版（minisign + SHA-256）；若用软件包安装，则用
  `apt upgrade`。
- **插件按需安装** —— Cloudflare Tunnel、Tailscale 以及 WireGuard 引擎，使基础
  可执行文件保持精简。

---

## SkimMail 刻意不做的事

先了解边界，能替你省下一整轮评估。

- **它不发送邮件。** SkimMail 是阅读器。没有写信窗口，没有 SMTP，也没有需要操心的
  投递性问题。这是设计决策，不是等待填补的空缺。
- **按用户的访问控制自 1.10.0 起存在，前后用了四个版本才真正做完。** 在
  `AUTH_MODE=users` 下，每个账户拥有自己的邮箱，看不到别人的；每个用户是
  `owner`、`operator` 或 `viewer`。用 `skimmail user add` 创建。直到 1.12.0 之
  前仍有五个操作会越过这条边界，**到 1.13.0 之前又有六个**——其中包括搜索：任何
  能登录的人都能拿到所有人的主题与发件人——**到 1.14.0 之前还有两个**：服务端搜索
  和账户的"Test connection"按钮会用别人保存的密码和网络出口打开别人的邮箱——**到
  1.18.0 之前又多了一个**：**Sync now** 按钮上有着一模一样的漏洞。所以**任何共享
  实例都请运行 1.18.0**。单用户安装从未受影响。见[用户与角色](Users-and-roles-zh)
  与 [Security](Security-zh)。
- **1.18.0 中 AI 功能仍处于隐藏状态**——但隐藏一个按钮是界面上的决定，不是一道安
  全边界。六个 AI 路由就在可执行文件里，在每一个版本里都注册着，没有任何一个带
  licence 检查；任何持有 session 的人都能直接调用，每个路由都会把邮件正文发给你
  配置的 provider。什么都没配置就什么都不会发送。见 [Security](Security-zh) 和
  `PRIVACY.md`，它更正了早期版本在同一段代码上说错的三件事。现在 AI 是*唯一*完全
  没有界面的区域：**Settings ▸ Storage 自 1.14.0 起已可见** —— 文件系统 ↔ S3 的
  blob 引擎，带真实的连接测试和可中断续跑的迁移，以及当前使用的数据库驱动。让它
  隐藏了十一个版本的，是旁边一块屏幕声称切换到 Postgres 或 MySQL 需要重新编
  译——这自 1.4.3 起就不再成立。
- **升级到 1.18.0 之后，把每一个 Gmail 或 Outlook 账户都重新连接一次。** 本版本
  之前 SkimMail 请求的权限对邮件服务器来说是错的，在那些权限下拿到的登录状态无法
  原地升级。见 [Accounts（账户）](Feature-Accounts-zh)。
- **如果你跑过任何更早的版本，请升级到 1.15.0。** 直到 1.14.0 为止，SkimMail 的
  后台预取在向邮件服务器要正文时，用的方式会**在服务器上把邮件标成已读**——于是你
  从未打开过的邮件，在 webmail 和手机上也显示为已读。1.15.0 阻止了这件事；但它无
  法撤销已经发生的部分，因为没有办法把那些邮件和你真正读过的邮件区分开。详见
  [邮件正文缓存](Feature-Message-body-cache-zh)。
- **它目前不是 source-available 项目。** SkimMail 采用 **Business Source License
  1.1** 授权，以编译后的二进制形式分发，并将在 **2030 年 7 月 23 日之后转为
  AGPL-3.0-or-later**。

---

## 版本（Edition）

Community Edition 免费，且无需授权密钥。付费层级只是提高上限；软件本身没有任何
区别，而且**任何层级都不会删除你的数据** —— 超出上限只会阻止*新建*账户、连接或
分组。

| | 账户 | 登录账号 | 出口连接 | 分组 | 存储 |
|---|---|---|---|---|---|
| **Community** —— 免费 | 10 | 1 | 3 | 2 | 5 GB |
| **Sponsor** | 25 | 3 | 5 | 5 | 15 GB |
| **Pro** —— 付费 | 无限 | 无限 | 无限 | 无限 | 无限 |

"登录账号"指 `users` 表中的行，也就是 `AUTH_MODE=users`。Community 是一个人；
Sponsor 的 3 是能让 owner、operator 与 viewer 同时存在的最小数目。passphrase 与
`none` 模式没有任何行——那里的所有者是隐式的——因此显示为 0 / 1。

Pro 还包含未来对托管式 **AI Triage** 服务的访问权 —— 该服务不在本版本中。

---

## 全部页面

**入门** —— [Installation](Installation-zh) · [Configuration](Configuration-zh) ·
[首次运行的 setup wizard 与 Setup Hub](Feature-Setup-wizard-zh)

**参考** —— [用户与角色](Users-and-roles-zh) · [Security](Security-zh) ·
[Operations](Operations-zh) · [Troubleshooting](Troubleshooting-zh) ·
[FAQ](FAQ-zh)

**阅读与处理** —— [搜索](Feature-Search-zh) · [已加星标](Feature-Starred-zh) ·
[移动到文件夹](Feature-Move-to-folder-zh) · [标签](Feature-Tags-zh) ·
[服务器关键字](Feature-Server-keywords-zh) ·
[静音与 VIP 发件人](Feature-Muted-and-VIP-senders-zh) ·
[退订短名单](Feature-Unsubscribe-shortlist-zh) ·
[邮件中的远程图片](Feature-Remote-images-zh) ·
[截图安全模式](Feature-Screenshot-safe-mode-zh)

**配置与运维** —— [Accounts（账户）](Feature-Accounts-zh) · [应用专用密码还是 OAuth？](Gmail-or-Outlook-sign-in-choice-zh) ·
[Register the OAuth application](Register-the-OAuth-application-zh) ·
[Account groups（账户分组）](Feature-Groups-zh) ·
[连接与按账户出口](Feature-Connections-zh) ·
[同步与同步健康](Feature-Sync-health-zh) · [规则与信号](Feature-Rules-zh) ·
[通知](Feature-Notifications-zh) · [存储设置](Feature-Storage-zh) ·
[邮件正文缓存](Feature-Message-body-cache-zh) ·
[备份与恢复](Feature-Backup-and-restore-zh) ·
[Remote access（远程访问）](Feature-Remote-access-zh) ·
[Resource monitor（资源监控）](Feature-Resource-monitor-zh) ·
[Plan and license（方案与授权）](Feature-License-zh)

三十二个页面，每个功能一页，三种语言各一套。有两个功能刻意没有页面：**AI 工具**，
在本版本里是关闭的，在你真正用得上之前不写；以及**按用户的主题与界面语言**，就是
字面意思。页面 ↔ 功能 ↔ 版本的完整对照表在源码仓库的 `docs/wiki/_index.yml`。

---

## 其他去处

- **下载与发行说明** —— [GitHub Releases](https://github.com/lyquyduong/skimmail/releases)
- **apt 仓库** —— `https://lyquyduong.github.io/skimmail/apt`
- **容器镜像** —— `ghcr.io/lyquyduong/skimmail`
- **报告安全漏洞** —— 见仓库中的 `SECURITY.md`。请勿为安全问题公开提交 issue。
- **许可、层级与商标** —— `LICENSE`、`COMMERCIAL-TERMS.md`、`TRADEMARK.md`、
  `PRIVACY.md`

---

SkimMail · skimmail@base101.app · 2026-09-18 · commit `f525934`
