[English](Troubleshooting) · [Tiếng Việt](Troubleshooting-vi) · **中文**

# Troubleshooting

真实发生过的问题，每一条都按**现象 → 原因 → 解决办法**来写。这一页里没
有任何假设性的内容——每一条都来自一个真实的 bug 报告、changelog 里的一
条记录，或者一次有意为之、并且有正确应对方式的破坏性改动。

## `journalctl -u skimmail` 什么都不显示

**现象。** 刚装完 apt 软件包，运行
`journalctl -u skimmail | grep 'claim code'`，什么输出都没有——没有报
错，就是空的。

**原因。** `skimmail.service` 是以一个专用的、没有特权的系统用户
`skimmail` 运行的，不是你。没有 root 权限时，`journalctl` 默认会隐藏其
他用户的 unit，并且不会打印 claim code，而是打印一条提示，告诉你需要更
高的权限——如果你正好在 grep `'claim code'` 这几个字，而这条提示里又不
包含这几个字，就很容易漏看。

**解决办法。** 加上 `sudo`：

```bash
sudo journalctl -u skimmail | grep 'claim code'
```

这个问题在 1.9.1 上被报告得足够多，以至于项目里每一处给出这条指令的地
方——apt 安装完之后的横幅、`/etc/default/skimmail`、以及安装向导本
身——现在都明确写着 `sudo journalctl`。如果你正在看的是一份更旧的指南
或者一个被缓存的、没写 `sudo` 的页面，照样把 `sudo` 加上。

## `skimmail claim-code` 找不到你的实例

**现象。** 手动运行 claim-code 命令——比如在日志里的 code 丢失之后——
报出权限错误，或者（更让人担心）成功运行并打印出一个 code，但你粘贴进去
时，正在运行的服务器却拒绝它。

**原因。** `/etc/default/skimmail` 是一个 systemd 的 `EnvironmentFile`：
systemd 会读取它，*只有在 systemd 自己启动这个 unit 时*才会把里面的变量
交给进程。它永远不会被一条交互式敲出来的 shell 命令读取——所以直接在提
示符下运行 `sudo -u skimmail skimmail claim-code`，是没有 `DATA_DIR`
的，会退回到内置默认值 `./data`，按你的 shell 当时所在的目录去解析。视
那里的权限而定，这要么直接失败，要么——更让人困惑的结果——悄悄*就地*新
建一个用完即弃的数据库，并打印出一个看起来完全合法、但对应的并不是真正
在运行的那个实例的 code。

**解决办法。** apt 安装始终显式传入 `--data-dir`：

```bash
sudo -u skimmail skimmail --data-dir /var/lib/skimmail claim-code --rotate
```

从 1.9.1 起，这条命令还会直接拒绝在一个不包含任何主密钥的目录里运行，所
以路径写错了现在会得到一条清晰的报错，而不是上面那种悄悄跑错数据库的结
果。

## 一次拼错的子命令曾经会多启动一个服务器

**现象（1.9.0 及更早版本）。** 你输入了 `skimmail claimcode`（少了个连
字符）或者别的类似手误。一开始看不出明显问题——然后*真正*已经在运行的
那个服务器，会因为端口被占用而崩溃，同时日志里冒出一个陌生的 claim
code。

**原因。** 在 1.9.1 之前，无法识别的子命令会一路穿过命令分发逻辑里的每
一个 `if`，最后没有任何 `else` 兜底——所以一次手误不会产生报错，而是会
一路落到"没有给出任何命令"，从而启动**第二个完整的 SkimMail 服务器**，
指向 `./data` 在你敲命令的那个位置解析出来的路径。这第二个实例会生成自
己的 claim code，写进日志，然后在尝试绑定真正的服务器早已占用的端口时
失败。

**解决办法。** 升级到 **1.9.1 或更新版本**，在那之后无法识别的子命令会
打印用法说明并以非零状态退出，而不是一路穿透下去：

```
$ skimmail claimcode
skimmail: unknown command "claimcode"
usage: skimmail [--data-dir <path>] [command]
...
```

如果你还在用 1.9.0，实际的缓解办法就是敲子命令时仔细一点，并且在运行之
后检查一下 `systemctl status skimmail`（或者 `docker ps`），这样一个多
出来的进程会立刻显现出来，而不是过后才被发现。

## MySQL 安装在第一次 migration 时就失败

**现象。** 你把首次运行的安装向导（或者 `bootstrap.env`）指向一个
MySQL 服务器。数据库那一步的 **Test** 按钮通过了——连接能正常打开——但
实例随后起不来，报出的错误来自数据库驱动内部的某个地方，完全没提到
migration、schema，或者任何你配置过的东西。

**原因。** SkimMail 的 schema migration 文件里，每个文件都包含**多条
SQL 语句**，而 MySQL 驱动需要 DSN 参数 `multiStatements=true` 才能在一
次调用里执行多条语句。**Test** 按钮只是打开连接再 ping 一下——它从来不
会真的跑一次 migration——所以一个缺了这个参数的 DSN 会通过 Test，然后
在真正的 migration 跑起来的那一刻失败。

**解决办法。** 从 **1.9.1** 开始，SkimMail 会自己在每一个 MySQL DSN 上
设置 `multiStatements=true`，不管你有没有写它，所以在当前版本上这个问
题理应不会再发生。如果你正在排查的是一个具体运行在 **1.9.0** 上的
MySQL 安装，就手动把这个参数加进 DSN：

```
mysql://user:pass@tcp(host:3306)/skimmail?multiStatements=true
```

——然后有机会就升级。另外说一句：从 1.9.1 起，安装向导里 MySQL 被标注为
**Experimental（实验性）**。没有任何功能被禁用，但按数据库方言划分的
upsert 行为和全文搜索在 MySQL 上仍然被明确标注为尚未完善，而且全文搜索
在 MySQL 上的实际表现确实和 SQLite、Postgres 不一样。

## S3 的 "Test destination" 对一个健康的 bucket 也会报失败

**现象（仅 1.9.0）。** Settings ▸ Backup 配置了一个正常工作的
S3-compatible bucket——凭据正确，bucket 存在也能访问到——但按下
**Test destination** 依然报告失败。

**原因。** 1.9.0 给 blob 存储的 key 加上了校验规则，而 **Test** 用来探
测可达性的那个探针，恰好使用了一个固定的 key 名字
（`__skimmail_probe__`），而这个新校验规则本身就会因为它以下划线开头而
拒绝这个名字。探针的 `Stat` 调用返回的是"invalid key"，而不是预期中的
"not found"，于是按钮把这个结果报告成测试失败——而那个 bucket 其实从来
没有真正不可达过。

**解决办法。** 升级到 **1.9.1**，这个版本使用了一个专门的探针 key
（`blob.ProbeKey`），特意选定为能通过它自己正在被测试的那条校验规则。你
这边不需要改任何配置——bucket 从头到尾都是好的。

## 一个账户显示 "Degraded"

**现象。** 一个原本工作正常的账户停止了同步，在 Settings ▸ Accounts 或
者 Sync Health 看板上显示为 **Degraded**，邮件也不再送达。

**原因——从 1.8.0 起，几乎总是有意为之。** 如果这个账户（直接地，或者
通过它所在的分组）被指定使用某个代理、WireGuard 隧道或者 relay，而这个
出口（egress）被关闭了——或者被删除了，或者它的配置坏掉了——这个账户
**不会**退回到直连。它会 fail closed（失败即关闭）：同步尝试会报出类似
`egress N is disabled` 的错误，这个错误会被记录下来，账户会一直显示
Degraded，直到那个出口恢复，或者你改变这个账户使用的出口。

这是一个从 **1.8.0** 开始的、刻意为之的破坏性行为变更。在这之前，一个
代理/VPN 被关掉的账户会悄悄开始直接连接——也就是说你的邮件服务器会突然
看到这个账户的流量来自你家里或服务器的 IP，而不是它本该经过的那条隧
道，却没有任何提示告诉你这件事发生了。Degraded 就是那个可见、明显的版
本，对应的正是代理或隧道本来就是为了防止发生的那种失败。

**解决办法。** 有意识地做出选择：

- 如果这个出口应该恢复，就在 Settings ▸ Connections 里重新启用它（或者
  修好它的配置)——账户会自动恢复。
- 如果你确实想让这个账户直接连接，就打开这个账户，自己把它的连接设成
  **Direct**。SkimMail 永远不会替你悄悄做这个选择。

## 按下 Show images 之后图片仍然是破的

**现象。** 你按下 **Show images**，部分或全部图片显示成浏览器的破图标记。

**原因。** 这个标记是刻意的——SkimMail 从不返回空白像素，因为空白像素和一个成
功加载的跟踪像素长得一模一样。有东西拒绝了这张图片，常见的几种是：

- **格式。** 只提供 PNG、JPEG、GIF、WebP、BMP 和 ICO。**SVG 一律拒绝**（它是
  可以携带脚本的文档），**AVIF 也被拒绝**，因为 Go 的内容嗅探器识别不了它——放
  行就意味着相信发件人自己的标签。
- **大小或耗时。** 超过 5 MiB，或者慢于 10 秒。
- **地址在你的内网里。** loopback、私网、link-local 和 metadata 地址，即使你要
  求显示图片也会被拒绝。
- **egress。** 图片经由该账户自己的 egress 获取。那条路断了，取图就失败；而如
  果 egress 是一个在 80 端口拒绝 CONNECT 的 HTTP proxy，纯 `http://` 的图片根
  本无法通过它取回。
- **一封邮件里第 201 张之后**的图片，或者用相对地址引用、嵌在邮件里
  （`cid:`）的图片——这些一律被拦下，永远不会显示。

**处理。** 如果是格式被拒，那就没有什么可配置的；这张图片不会来了。其它情况，
请在 Settings ▸ Connections 里检查该账户的连接，并阅读
[邮件中的远程图片](Feature-Remote-images-zh) 了解完整的限制清单。

## 升级到 1.11.0 之后磁盘占用没有下降

**现象。** 1.11.0 说它会回收缓存的邮件正文，但数据目录或者 bucket 的大小和之前
一模一样。

**原因。** 取决于你的存储引擎，有两种不同的原因：

- **在 S3 上，任何东西都不会被自动删除。** 1.11.0 首次启动时的一次性清理，只会
  统计没有任何邮件认领的对象然后就停下，因为那个 bucket 可能同时放着你的备份归
  档。启动日志那一行以 `needs_purge=true` 结尾。
- **在文件系统上，孤儿确实会被这同一次一次性清理删掉**，但*容量上限*是惰性执行
  的：一次清理搭在一个普通请求上，且要等大约新缓存了 64 MiB 正文之后才跑。因此
  一个闲置的实例会一直停在上限之上，直到有人去读邮件。

**处理。** 在 S3 上，并且只有当你确定这个 bucket 里除了 SkimMail 的缓存别无他物
时，再调用手动 purge——它在 1.11.0 中仅限 `owner`，并且只有 API：

```bash
curl -sS -b /tmp/skim.cookies -X POST http://localhost:8080/api/settings/cache/purge
```

在文件系统上，先读一读启动日志里的 `reconciled body cache` 那一行，再下"什么都
没发生"的结论。两者的细节见
[邮件正文缓存](Feature-Message-body-cache-zh)。

## 附加两条，关系密切

**恢复备份之后又要求 claim code。** 一份不带任何凭据的备份——或者把备
份恢复到一个全新的目标上——会让实例回到首次运行的状态，作为恢复流程的
一部分，一个新的 claim code 会被自动生成并打印到日志里。这是有意的：更
早的版本曾经把"code 已经用掉"当成"已经被认领过"，这会让任何人都能在一
个刚恢复出来、完全没有 code 的实例上完成设置。读取新 code 的方式和第一
次安装时完全一样（见 [Installation](Installation-zh)）。

**服务器拒绝启动，报 "database is locked"。** 这意味着设置了
`KEY_PROVIDER=passphrase`，但解锁密钥缺失或者不对——检查
`SKIMMAIL_UNLOCK_PASSPHRASE` / `SKIMMAIL_UNLOCK_PASSPHRASE_FILE`，或者
如果需要设置一个新密钥，就运行 `skimmail rekey`。SkimMail 宁可拒绝启
动，也不会在无法解密自己凭据的情况下继续运行——`KEY_PROVIDER` 到底保护
了什么，见 [Security](Security-zh)。

---

SkimMail · skimmail@base101.app · 2026-09-11 · commit `71b2b21`
