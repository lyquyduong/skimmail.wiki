[English](Gmail-or-Outlook-sign-in-choice) · [Tiếng Việt](Gmail-or-Outlook-sign-in-choice-vi) · **中文**

# Gmail 还是 Outlook：应用专用密码还是 OAuth

把 Gmail 或 Outlook 邮箱接入 SkimMail，最终都归结为两种凭证之一：**应用专用
密码**（专门给 IMAP 用的第二个密码），或者**用 Google/Microsoft 账号登录**
（OAuth2，就是很多应用都用的那种"Continue with Google"式流程）。这一页讲的
是*该选哪一个*。具体怎么做——范围（scope）、重定向 URI、那些坑——见
[Accounts](Feature-Accounts-zh)。

不要默认 OAuth "显然更安全"。对一个单人运维的 Gmail 实例来说，应用专用密码
通常是更划算的选择：两分钟搞定，不用在 Google 那边注册任何东西，撤销起来
和 OAuth 授权一样容易。选之前先看下面的对比。

## 简短回答

| 你的邮箱 | 用 | 因为 |
|---|---|---|
| Gmail 或 Google Workspace，允许应用专用密码 | **应用专用密码** | 两次点击，不用 Google Cloud 项目，能单独撤销 |
| Gmail 或 Google Workspace，管理员已禁用应用专用密码 | **OAuth** | 应用专用密码这条路对你已经关闭 |
| Outlook.com、Hotmail 或 Live.com（个人 Microsoft 账号） | **OAuth——你唯一的选择** | Microsoft 根本不为个人账号签发应用专用密码 |
| Microsoft 365 工作或学校账号，允许应用专用密码 | **应用专用密码** | 如果管理员允许，这是最简单的路 |
| Microsoft 365 工作或学校账号，应用专用密码被禁用 | **OAuth** | 你唯一的选择 |
| 其他 IMAP 服务器（你自己的域名、别的主机） | 那台服务器给你的任何凭证 | SkimMail 的 OAuth 只覆盖 Google 和 Microsoft |

如果你只想要答案，不想看理由：

- **个人 Gmail，没有管理员插手**——打开 2-Step Verification，生成一个应用
  专用密码，两分钟搞定。下面关于 OAuth 的部分可以跳过。
- **Outlook.com、Hotmail 或 Live.com**——你没有别的选择。直接去用 OAuth，
  先看"OAuth 在你开始之前要付出什么"，免得中途被吓到。
- **工作或学校用的 Google/Microsoft 账号**——先问管理它的人是否允许应用专
  用密码，别的什么都先别做。这个答案会替你决定。

## OAuth 在你开始之前要付出什么

这是最容易在走了两步之后才让人措手不及的部分，所以放在这里，而不是放在最
后。在 OAuth 的"Continue with Google/Microsoft"按钮能真正起作用之前，
**运维者**（也就是你）必须：

- **在 Google 或 Microsoft 那边注册你自己的 OAuth 应用。** SkimMail 不附带
  任何共用的客户端——原因见 [Accounts](Feature-Accounts-zh) 里的"OAuth 应用
  由你自己注册"一节，具体的控制台操作步骤见
  [Register the OAuth application](Register-the-OAuth-application-zh)。
- **在这个应用上注册两个重定向 URI**，不是一个——一个给有公网地址的服务
  器，一个给没有公网地址的服务器。
- **专门针对 Google：把应用从"Testing"切换到"In production"**，否则登录
  会每七天失效一次。代价是同意页面上会出现"未验证的应用"警告，这是正常
  的，不是配置错了。

这些在应用专用密码这条路上都不存在。如果这听起来比你想做的事情多，那通常
确实比一个 Gmail 账号需要的要多——见下一节。

## Gmail 和 Google Workspace

### 应用专用密码

仍然可用。Google 已于 2025-03-14 停用了"less secure apps"登录方式，但应
用专用密码是另一套机制，没有受到那次变更影响。

- 先在 Google 账号上打开 **2-Step Verification**——没开两步验证就没有应用
  专用密码。
- 从 Google 账号自己的安全设置里生成一个。两步验证打开之后，两次点击就
  行。
- 不需要 Google Cloud 项目，不需要同意页面，不需要验证，也不会遇到下面
  说的七天陷阱。
- 你存的是一个能通过 IMAP 打开整个邮箱的凭证——和任何一个 IMAP 密码一
  样。它可以单独在 Google 账号页面撤销，不用动主密码。
- 在 SkimMail 里，把它当成一个普通的 **IMAP 账户**添加：主机
  `imap.gmail.com`，端口 `993`，安全方式 `tls`，用户名是你的 Gmail 地
  址，密码是这个应用专用密码。见 [Accounts](Feature-Accounts-zh) 里的"添加一
  个 IMAP 账户"。

### OAuth

当 Workspace 管理员在你的组织里禁用了应用专用密码，或者你不想存一个能打
开整个账号的密码时，才值得这么做。对一个单人运维的实例来说，它并不是
"显然更安全"——它是用一个你自己掌控的密码，换成一个你现在必须注册、维
护、并让它保持在"Testing"状态之外的应用。范围、重定向 URI，以及两个坑
（七天规则和正常的"未验证应用"警告），见 [Accounts](Feature-Accounts-zh) 里
的"添加一个 Gmail 或 Outlook 账户（OAuth）"。

**现状：** Gmail 通过 OAuth 已于 2026-09-17 完成端到端验证——一个真实的
Google Cloud 客户端，一个真实的邮箱，文件夹列出来了，邮件也同步了。这条
路已经被实际跑通过，不只是写出来而已。

## Outlook.com、Hotmail 和 Microsoft 365

### 个人账号——只有 OAuth，没什么可选的

如果你的地址以 `@outlook.com`、`@hotmail.com` 或 `@live.com` 结尾，
Microsoft 根本不为它签发应用专用密码，并且已经永久关闭了这些账号的基本
身份验证。OAuth 在这里不是"推荐路径"——它是*唯一*的路径。没什么好考虑
的。

### 工作或学校账号——先问管理员

Microsoft 365 工作或学校账号仍然可能有应用专用密码，但组织的管理员可以
而且经常会把它关掉。如果允许，应用专用密码是更简单的路，和 Gmail 一样
的取舍。如果被禁用，OAuth 就是你唯一的选择。

**现状，直说：** Microsoft 的 OAuth 于 2026-09-18 第一次被接通——一个**个人**
Outlook 账户，真实的应用注册，列出 13 个文件夹，邮件同步正常。在那之前，本
项目没有人亲眼看过其中任何一环跑起来；而上面这条个人账户的路，也是目前唯一
被亲眼看过的 Microsoft 情形。Microsoft 365 的**工作或学校**账户仍然只是文档
而非经验：那是另一种注册，其管理员可以屏蔽此应用。个人账户的第一次续期已经被
亲眼看过，并且干净地通过了；最初几个小时之后的情况则还没有。如果你接入了一个
Outlook 或 Microsoft 365 邮箱，反馈一下结果会非常有用。

## 如果你在 1.18.0 之前就已经连接过一个邮箱

1.18.0 之前完成的 Gmail 和 Outlook OAuth 登录，被授予的是错误的权
限——那些是给各家提供商的 Web API 用的，不是给 IMAP 用的——并且无法原地
升级。如果你在更早的版本上连接过这两种邮箱中的任何一个，需要重新连接一
次。见 [Accounts](Feature-Accounts-zh) 里的"重新认证"；还是同一个按钮，它会
做该做的事。

## 这一页不涉及什么

完整的范围表、两个重定向 URI、七天陷阱、授权过期后如何重新连接，以及本
该有一个共用 OAuth 客户端但没有时会发生什么——所有这些都是*操作步骤*，
写在 [Accounts](Feature-Accounts-zh) 里，不在这一页。

## 另请参阅

- [Accounts](Feature-Accounts-zh) —— IMAP 和 OAuth 账户的完整设置流程，包括
  范围、重定向 URI 和重新认证
- [Register the OAuth application](Register-the-OAuth-application-zh) ——
  在 Google 和 Microsoft 控制台上的具体步骤
- [Configuration](Configuration-zh) —— `GOOGLE_CLIENT_ID` / `MICROSOFT_CLIENT_ID`
  环境变量和 `BASE_URL`
- [Security](Security-zh) —— 邮箱接入之后，SkimMail 保护什么、不保护什么

---

SkimMail · skimmail@base101.app · 2026-09-18 · commit `f525934`
