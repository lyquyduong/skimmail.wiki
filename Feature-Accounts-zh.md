[English](Feature-Accounts) · [Tiếng Việt](Feature-Accounts-vi) · **中文**

# Accounts（账户）

从 **0.1.0** 起：多账户 IMAP，外加通过 OAuth 接入 Gmail 和 Outlook。这是
SkimMail 最基础的能力——在一个统一收件箱里读取来自不同服务商的多个邮箱——这
一页就是它的参考文档。

## 解决什么问题

自托管者的邮件很少只在一个地方：一个私人 Gmail、一个工作用的 Outlook、几个
你自己运营的域名上的 IMAP 邮箱。SkimMail 独立连接每一个，如果你为某个账户指
定了自己的网络路径就走那条路径（见 [Connections](Feature-Connections-zh)），
并保留一份本地的、以阅读优先的邮件头缓存（也可以选择缓存正文——见[邮件正文
缓存](Feature-Message-body-cache-zh)），这样统一收件箱才能快，而不需要每个服
务商都支持同一套协议扩展。

## 位置

**Settings ▸ Accounts。** 查看账户列表对每一个已登录用户开放（**viewer** 及
以上）；添加、编辑、同步、重新认证和测试连接是 **operator** 的操作；删除一个
账户仅限**所有者**。各角色具体意味着什么见[用户与角色](Users-and-roles-zh)。

## 添加一个 IMAP 账户

主机、端口、安全方式（`tls` / `starttls` / `none`）、用户名（留空则默认为邮
箱地址）和密码，外加两个可选的按账户覆盖项：一个出口（这个账户的流量走哪个
代理、VPN 或 relay——见 [Connections](Feature-Connections-zh)）和一个以天为
单位的同步深度。

**添加一个账户是一次真实的连接测试，而不只是保存一个表单。** 在账户被写入数
据库之前，SkimMail 会真的拨号连接服务器并列出它的邮箱——如果你选了出口，就通
过那个出口——这样一个配置错误的代理会被立刻捕获，而不是之后表现为一次悄无声
息的同步失败。验证失败就完全拒绝保存这个账户。

## 添加一个 Gmail 或 Outlook 账户（OAuth）

**SkimMail 自己不附带任何共享的 OAuth 客户端。** 要让「Connect Gmail」或
「Connect Outlook」按钮出现，运维者必须先自己注册一个 OAuth 应用——一个申请
`gmail.modify` 权限范围的 Google Cloud 项目，或者一个申请 Microsoft Graph
`Mail.ReadWrite` 权限的 Azure AD 应用——然后把它的 client id 和 secret 设置为
环境变量（`GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET` 或
`MICROSOFT_CLIENT_ID`/`MICROSOFT_CLIENT_SECRET`，两者都仅限环境变量——见
[配置](Configuration-zh)）。只要某个服务商的这两个值没有同时设置，那个服务商
的连接按钮就会被拒绝（`oauth_not_configured`），而不是显示出来却坏掉。

配置好之后，点击连接会跳转到服务商自己的授权同意界面，用返回的 code 换取一
个 token，并用主密钥加密后存储。**`BASE_URL` 必须在生产环境里正确设置，这一
切才能工作**：服务商会跳转回一个精确的、预先注册好的回调 URL，而当
`BASE_URL` 没有设置时，SkimMail 唯一的兜底是猜测一个 `localhost` 地址，这不
会匹配为真实域名注册的回调地址。

## 编辑一个账户

每个字段都是独立打补丁的——请求里没有出现的字段会保持不变，绝不会被重置为默
认值。创建之后可以修改的内容：显示名称、所属的 group（见 [Account
groups](Feature-Groups-zh)）、重新指定出口、bind address、同步深度，以及暂
停/恢复该账户自己的同步（这也会同时清除自动停止状态，效果和一次成功的重新认
证一样）。

## 重新认证

**IMAP 账户**有一个 **Re-authenticate** 操作，接受一个新密码，用和添加账户时
一样的方式重新验证，并且——如果这个账户的同步曾因反复失败而被自动停止（见
[同步与同步健康](Feature-Sync-health-zh)）——立刻恢复同步。

**OAuth 账户没有对应的按钮。** 一个在服务商那边已经过期或被撤销的 Gmail 或
Outlook token，不是你在原地「重新认证」就能解决的；正确做法是删除这个账户，
再通过授权同意界面重新连接一次，这也正是获取新 token 的方式。

## 同步深度：先是实例默认值，再是按账户覆盖

每个账户都有自己的 `sync_depth_days`，它一开始的数值来自实例默认值——
**Settings ▸ Sync ▸ Default sync depth**（如果那里没有设置，就退回到
`SYNC_DEPTH_DAYS` 环境变量；如果两者都没设置，就是 30 天）。在 Add Account
表单里输入一个数字，会为那个账户覆盖这个值，因为最具体的答案总是胜出。

**在 1.17.0 之前，这个默认值被忽略了。** 创建账户的代码把 30 天写死，所以一
个选择了 90 天——或者全部历史——的运维者，得到的账户依旧同步 30 天，日志里
什么都没有，Settings 界面还继续显示他们选过的那个数字。如果你在旧版本上设置
过那个字段，却想不通为什么什么都没变，原因就在这里。

**修改默认值不会移动你已有的账户。** 它只适用于修改之后新创建的账户。已有的
邮箱会在自己那一行上保留原来的数字，这是有意为之：为某个账户选定的窗口，不
应该因为实例默认值之后又变了就被改写。要改一个已有账户，编辑那个账户本身。

## 删除一个账户

**仅限所有者**，而且它做的不只是删掉那一行：这个账户缓存的邮件正文会在同一
个事务里被标记为待清理（见[邮件正文缓存](Feature-Message-body-cache-zh)），
这样一个已删除的邮箱就不会永远继续计入你的存储用量。这只会删除 SkimMail 本
地的副本——邮件本身在服务商那边完好无损，重新添加同一个账户会从 IMAP 重新同
步一切，邮件头和所有内容，从头开始。

## 排序

账户显示的顺序（统一列表和按账户查看都算）是一个保存下来的 `sort_order`，通
过拖放修改，用一次调用持久化——这纯粹是一个显示偏好，不影响同步或出口。

## 限制

| | |
|---|---|
| 起始版本 | 0.1.0（IMAP），OAuth 在同一个发布周期加入 |
| 角色 | viewer 可查看列表；operator 可添加/编辑/同步/重新认证/测试；owner 可删除 |
| 层级限制 | Community 10 · Sponsor 25 · Pro 无限制——见 [Plan and license](Feature-License-zh) |
| 计数方式 | 按实例，不按用户 |
| 支持的服务商 | 任意 IMAP 服务器；Gmail 和 Outlook 通过运维者自己的 OAuth 应用 |

## 它不做什么

- **不提供任何共享/默认的 OAuth 应用。** Gmail 和 Outlook 的连接按钮会一直
  停用，直到运维者自己向服务商注册应用为止——这是一个真实存在的配置步骤，不
  是缺失的功能。
- **添加账户时的验证只检查可达性，不检查投递能力。** SkimMail 拨号连接服务
  器并列出邮箱；它从不发送一封测试邮件，因为 SkimMail 是一个阅读优先的产
  品。
- **删除一个账户绝不会触碰服务商那边的邮件。** 它只删除 SkimMail 本地缓存的
  东西。
- **修改同步深度不会追溯性地找回一个更窄的窗口已经跳过的内容**——它只会改变
  从现在起下一次同步所使用的窗口。

## 另请参阅

- [Account groups](Feature-Groups-zh) —— 组织账户，以及一个 group 能下发给
  其成员的设置
- [Connections](Feature-Connections-zh) —— 按账户的出口（代理、WireGuard、
  relay），以及当已分配的出口被禁用或删除时会发生什么
- [同步与同步健康](Feature-Sync-health-zh) —— 自动停止、状态面板，以及新账
  户据以起步的「Default sync depth」
- [Plan and license](Feature-License-zh) —— Community/Sponsor/Pro 的账户数
  量限制
- [配置](Configuration-zh) —— OAuth 客户端相关的环境变量和 `BASE_URL`
- [用户与角色](Users-and-roles-zh) —— viewer/operator/owner 在这里各自能做
  什么

---

SkimMail · skimmail@base101.app · 2026-09-17 · commit `97c7846`
