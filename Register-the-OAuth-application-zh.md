[English](Register-the-OAuth-application) · [Tiếng Việt](Register-the-OAuth-application-vi) · **中文**

# Register the OAuth application（注册 OAuth 应用）

用 Google 或 Microsoft 登录，只有在**你自己**向该提供商注册了一个应用、并把
它的 client id 和 secret 交给 SkimMail 之后才能用。SkimMail 不附带任何共用
的客户端（见 [Accounts](Feature-Accounts-zh) 里的"OAuth 应用由你自己注
册"）——这一页就是在两家提供商的控制台上,从头到尾一步步完成这项注册的操作
指南。

## 你真的需要这个吗？

对大多数 Gmail 用户来说，不需要。**应用专用密码**两分钟搞定，不用 Google
Cloud 项目，撤销起来和 OAuth 授权一样容易。先看
[应用专用密码还是 OAuth？](Gmail-or-Outlook-sign-in-choice-zh)，只有那一页
告诉你 OAuth 是正确（或唯一）路径时才回到这里——对 Outlook.com、Hotmail 和
Live.com 来说这永远成立，因为 Microsoft 根本不为个人账户签发应用专用密码。

## 开始之前

你需要：

- **对 Google：**一个 Google 账号。创建 Google Cloud 项目不需要付费，也不
  需要任何特殊权限。
- **对 Microsoft：**一个有权访问 Azure 门户的 Microsoft 账号。注册应用位
  于 Microsoft Entra ID 中，不需要付费的 Azure 订阅——这是 Microsoft 自己
  文档所说的，而不是本项目亲手验证过的（见下面 Microsoft 部分开头的提
  示）。
- **知道这个实例上是否设置了 `BASE_URL`。**查看 Settings ▸ About ▸ Setup
  health，或见 [Configuration](Configuration-zh)。它决定了你实际需要下面
  哪一个重定向 URI：
  - 如果 `BASE_URL` **已设置**，SkimMail 会提供常规重定向方式，你需要**两
    个**重定向 URI。
  - 如果 `BASE_URL` **未设置**，只会提供手工粘贴方式，你严格来说只需要第
    二个（loopback）重定向 URI。两个都注册也无妨，以后设置 `BASE_URL` 时
    就不用再跑一趟控制台了。

两个重定向 URI 都注册在**同一个应用**上——每个提供商注册一个应用，而不是
两个。

| 重定向 URI | 何时需要 |
|---|---|
| `<BASE_URL>/api/oauth/callback` | 设置了 `BASE_URL` 时（常规方式） |
| `http://localhost:8642` | 始终需要（手工粘贴方式，用于没有公网地址的实例） |

## Google

### 1. 创建或选择一个 Google Cloud 项目

前往 [console.cloud.google.com](https://console.cloud.google.com)，创建一
个新项目，或者选一个你愿意专门用于此事的现有项目。这个项目里的其他任何东西
都不需要与 SkimMail 共享。

### 2. 启用 Gmail API

在 APIs & Services ▸ Library 中，找到 **Gmail API** 并为该项目启用它。

### 3. 配置 OAuth 同意屏幕

这是你批准登录时邮箱看到的那个画面。设置：

- **User type。**选择 **External**，除非这个项目属于一个 Google Workspace
  组织，并且你只打算登录同一组织内部的账户——这种情况下才有 **Internal**
  可选，它会完全跳过验证方面的问题。
- **Scopes。**添加 `https://mail.google.com/`、
  `https://www.googleapis.com/auth/userinfo.email`，以及 `openid`——正是
  SkimMail 请求的那几个范围（见 [Accounts](Feature-Accounts-zh) 里的
  "OAuth 应用由你自己注册"，了解为什么没有更窄的范围能用）。
- **Publishing status：In production，而不是 Testing。**这是人人都容易跳
  过的一步，跳过它正是七天陷阱：见下文。


### 3b. 填写 App domain——注意这些是**你的**页面

Google 把这一节叫作 **App domain** 或 **Branding**，它要三个链接：**应用主页**、
**隐私政策**、**服务条款**。Google 自己的说明讲清了原因：*"To protect you and
your users, Google only allows apps using OAuth to use Authorised Domains."*

**它们描述的是你的应用，不是 SkimMail 这个项目。** 这个 OAuth 应用是你注册的，
所以在 Google 眼里你就是它的开发者。你的用户看到的同意屏幕上挂的是你的链接，而
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)
——包括其中的 Limited Use 要求——适用于作为开发者的**你**。Solutions101 看不到
你的应用，也无法代它行事。

具体意味着：

- **你需要一个自己控制并且能验证的域名。** 页面必须放在它上面，隐私政策必须和
  主页在**同一个域名**下，而且你要在 Google Search Console 里把该域名验证为
  **Domain property**——DNS 层的 TXT 记录，而不是"URL prefix"类型。
- **`*.github.io` 地址行不通。** 验证 Domain property 意味着在那个名字下放一条
  TXT 记录，而 `github.io` 的 DNS 区域不归你。请用你自己拥有的域名。
- **authorized domains 必须覆盖项目里的每一个 URI，包括你的 redirect URI**
  ——对 SkimMail 来说就是 `<BASE_URL>/api/oauth/callback`，在*你自己服务器*的
  域名上。
- **如果你根本没有公网域名**，这又是一个该用手工粘贴流程的理由，它的 redirect
  落在 `http://localhost:8642`。

**写隐私政策。** 它必须描述你的实例如何处理 Google 用户数据。你可以把 SkimMail
自己的隐私声明当作起点——但要读过并改写，不要照抄。它如实描述了它所针对的那个
版本的软件行为，而不是别人可以代你作出的声明。有两件事它无从知道：你是否配置了
通知渠道，以及你是否配置了 AI 提供商。两者都会把数据发往别处，只要你用了，就都
必须在你的政策里公开。

### 4. 创建 OAuth 客户端

在 APIs & Services ▸ Credentials 中，创建一个类型为 **Web application** 的
新 OAuth 客户端 ID——不是 Desktop app。SkimMail 在每次请求令牌时都会发送
client secret（它在两种流程里都是 confidential client），而只有 Web
application 客户端才会被签发 secret。

### 5. 添加两个重定向 URI

在这个客户端的 **Authorized redirect URIs** 里，添加上面"开始之前"表格中
的 URI（一个或两个）。手动输入要格外精确，更好的做法是：保存好
`BASE_URL` 之后，直接从 Settings ▸ About ▸ Setup health ▸ OAuth 复制——手
工输入重定向 URI 是 `redirect_uri_mismatch` 最常见的成因。

### 6. 把 client ID 和 secret 填入 SkimMail

复制 Google 显示给你的 **Client ID** 和 **Client secret**，然后把两者都填
入 SkimMail 的 Settings ▸ About ▸ Setup health ▸ OAuth ▸ Google。它们立即
生效——不需要重启——除非环境变量里设置了 `GOOGLE_CLIENT_ID` /
`GOOGLE_CLIENT_SECRET`，那样的话环境变量始终优先，字段会显示为锁定。

### 七天陷阱

同意屏幕若停留在 **Testing** 发布状态，对 name、email、profile 之外的任何
范围——其中就包括邮件范围——所签发的 refresh token 会被 Google **在七天后
吊销**。届时账户停止同步，需要每周重新连接一次。把应用切换到
**In production**（上面第 3 步）就能终止这种情况。代价是同意页面上的
"unverified app" 警告，以及 100 个用户的上限，对自托管实例来说两者都可以
接受。

### "unverified app" 警告是正常的

`https://mail.google.com/` 属于**受限**范围，在你的应用通过 Google 独立安
全评估之前，同意页面就会给出该警告。这是预期之内的，不是配置错误，也不应
该通过请求更窄的范围来"修复"它——更窄的范围（比如 `gmail.modify`）只授予
Gmail 的 REST API，而 `imap.gmail.com` 会直接拒绝它。

## Microsoft

> **按这种方式做的 Microsoft 注册已于 2026-09-18 成功用过一次**——接入了一
> 个个人 Outlook 账户，列出 13 个文件夹，邮件同步成功。那是本项目第一次亲
> 眼看它跑起来，也是目前唯一被亲眼看过的 Microsoft 情形：Microsoft 365 的
> **工作或学校**租户属于另一种注册，其管理员可以直接屏蔽此应用，而还没有人
> 试过。下面的步骤描述的是每个控件*做什么*，而不承诺确切的标签或点击路径
> ——控制台界面一直在被重新命名，一个说得斩钉截铁却是错的按钮名，比一句描
> 述更糟。如果你连接了一个 Microsoft 邮箱，反馈一下实际发生了什么（以及和
> 这一页有什么不同）会非常有用。

### 1. 开始一个新的 app registration

在 [Azure 门户](https://portal.azure.com)中，前往 Microsoft Entra ID ▸
App registrations ▸ New registration，给它起个名字。

### 2. 选择 supported account types

Azure 会问谁可以登录。SkimMail 始终对 Microsoft 的 **common-tenant** 端点
（`login.microsoftonline.com/common`）发起授权，这正是个人账户和工作/学校
账户能共用同一个注册的原因——所以决定谁真正能登录的是这个设置，而不是
SkimMail 自己的某个设置：

- 如果你只连接 Outlook.com、Hotmail 或 Live.com 邮箱，选 **Personal
  Microsoft accounts only**。
- 如果你希望个人邮箱和工作/学校邮箱都能通过同一个注册登录，选
  **Accounts in any organizational directory and personal Microsoft
  accounts**。
- 如果你只连接自己 tenant 内部的邮箱，选 **Accounts in this
  organizational directory only**。

### 3. 添加 Web 平台和两个重定向 URI

在这个应用的 **Authentication** 设置里，添加一个 **Web** 平台（不是
"Mobile and desktop applications"——那种形态对应 public client，不会发送
secret，而 SkimMail 在每次请求令牌时都会发送 secret）。把上面"开始之
前"表格中的 URI（一个或两个）作为该平台的重定向 URI 添加进去。

### 4. 创建一个 client secret

在 **Certificates & secrets** 里，创建一个新的 client secret，并立刻复制
它的**值**——Microsoft 只会显示这一次。

### 5. 添加 delegated API 权限

在 **API permissions** 里，添加 SkimMail 为邮件请求的 delegated
permission：**Office 365 Exchange Online ▸ IMAP.AccessAsUser.All**。**不
要**再额外添加任何 Microsoft Graph 邮件权限（比如 `Mail.Read` 或
`Mail.ReadWrite`）——一个访问令牌只能携带一个受众，Entra 要么直接以
`AADSTS28000` 拒绝，要么更糟——悄悄签发一个只对先写出的那个资源有效的令
牌，而这个令牌之后会在 IMAP 服务器上失败，报出一个毫无头绪的错误。
SkimMail 在登录时请求的其余范围（`offline_access`、`openid`、`email`、
`profile`）是绑定在你应用自身身份上的标准 OpenID Connect 范围，不是单独
的 API 资源，这里不需要为它们添加权限条目。

### 6. 把 application (client) ID、secret 和 tenant 填入 SkimMail

在应用的 **Overview** 页面，复制 **Application (client) ID**。记下这个应
用注册在哪个 tenant/directory 下——这不会改变谁能登录（那是第 2 步决定
的），但以后如果需要轮换 secret 或修改权限，你会回到这里。把
application (client) ID 和 client secret 的值填入 SkimMail 的
Settings ▸ About ▸ Setup health ▸ OAuth ▸ Microsoft。

## 为什么一个 Web-application 客户端就能承载 `localhost` 重定向

正是这个细节，让注册一个 confidential client、带两个重定向 URI 这件事真
正可行——而不需要两个独立的应用或两种客户端类型。

Google 自己的文档写道，重定向 URI 必须使用 HTTPS，只有一个明确写出的例
外："Localhost URIs (including localhost IP address URIs) are exempt from
this rule."（本地主机 URI，包括本地主机 IP 地址 URI，不受此规则约束。）
Microsoft Entra 对这一个主机名做得更进一步：它在匹配 `localhost` 重定向
URI 时会忽略端口部分——但对 `127.0.0.1` **不会**这样，Entra 把它当成一个
普通的 IP 字面量，端口也要精确匹配。正是这种不对称，才使得 loopback 重定
向用的是字面字符串 `localhost` 而不是一个 IP 地址：`http://127.0.0.1` 甚
至根本无法通过 Azure 门户自己的界面添加——需要改 manifest——而
`http://localhost:8642` 在两家提供商上都只是一个普通 Web application 客
户端上的一条普通记录。

## 验证是否生效

1. 在 Settings ▸ About ▸ Setup health ▸ OAuth 中，用你刚配置好的那个提供
   商旁边的 **Test round trip** 按钮。它会真的向提供商发起一次往返请求再
   返回——接受重定向 URI，但不创建账户——成功时报告
   **"Round trip OK — _n_ ms, redirect URI accepted, no account was
   created."**，如果还有问题则报告 **"_Provider_ rejected the
   request"**。
2. 然后添加一个真实账户：Add account ▸ Google 或 Outlook ▸ *Continue with
   Google/Microsoft*（如果 `BASE_URL` 没有设置，则用 *No public address?
   Connect by pasting the sign-in result instead*）——确认它的文件夹能列
   出来，并且一次同步能完成。

## 故障排查

| 你看到什么 | 原因 | 修复 |
|---|---|---|
| `redirect_uri_mismatch`（出现在提供商自己的同意页面上，你还没来得及回到 SkimMail） | 应用上注册的重定向 URI 和 SkimMail 发送的那个没有逐字符匹配——打错字、结尾多了或少了一个 `/`、`http` 写成了 `https`（或反过来）、端口不对。 | 从 Settings ▸ About ▸ Setup health ▸ OAuth 复制两个重定向 URI，而不是手动输入，并按显示的内容原样注册。 |
| `invalid_client` | 提供商无法识别这一对 client id/secret——通常是复制粘贴出错、secret 在你复制旧值之后被重新生成了，或者这个应用本身已被删除/禁用。 | 从提供商控制台重新复制 client id，并（重新生成后）重新复制 secret，填入 Settings ▸ About ▸ Setup health ▸ OAuth。 |
| `access_denied` | 要么你在提供商的同意页面上点了 Cancel/Deny，要么——专门针对 Google Workspace 的情况——管理员的 API access control 策略直接把应用挡住了（这是比普通 unverified-app 警告更严格的另一种情形；见下文）。 | 重试并在同意页面上批准，或者请 Workspace/tenant 管理员放行这个应用。 |
| "This app is blocked"（Google Workspace） | Workspace 管理员的 API access control 策略限制了组织成员可以授权哪些未验证的第三方应用。这是管理员的决定，不是 SkimMail 或用户的设置。 | 只有 Workspace 管理员能在 Admin console 的 API access control 设置里放行——或者把 Google Cloud 项目切换到 "In production" 并完成验证。 |
| `oauth_not_configured` | SkimMail 自己的错误：在该提供商的 client id 和 client secret 还没有都保存好之前就发起了登录。 | 先在 Settings ▸ About ▸ Setup health ▸ OAuth 下把两个字段都保存好，再提供登录按钮。 |
| `AADSTS28000` | 在 app registration 里，除了 `IMAP.AccessAsUser.All` 之外还添加了一个 Microsoft Graph 邮件权限（比如 `Mail.Read`）——一个访问令牌只能携带一个资源的范围。 | 从 API permissions 中移除那个 Graph 权限，只保留 `IMAP.AccessAsUser.All`。 |
| 一个 Gmail 或 Outlook 账户不断需要重新连接，大约每七天一次 | 七天陷阱：Google 同意屏幕仍处于 **Testing** 发布状态。 | 切换到 **In production**（见上面的 Google 部分）。 |
| 登录失败时，SkimMail 会在屏幕底部用一条消息说明原因 | 自 1.18.0 起属于正常表现。在此之前，这类失败每一次都只是把你送回一个毫无变化的界面——服务器其实在地址栏里写明了原因，却没有任何地方读取它。 | 读那条消息。如果末尾附带一个 SkimMail 无法识别的代码，那是提供商原样传回的代码，值得照原文搜索。 |

## 另请参阅

- [Accounts](Feature-Accounts-zh) —— OAuth 账户的完整参考：范围、两个重定
  向 URI、重新认证，以及 OAuth 能做什么、不能做什么
- [应用专用密码还是 OAuth？](Gmail-or-Outlook-sign-in-choice-zh) —— 你是
  否真的需要 OAuth
- [Configuration](Configuration-zh) —— `BASE_URL`、`GOOGLE_CLIENT_ID` /
  `GOOGLE_CLIENT_SECRET`、`MICROSOFT_CLIENT_ID` / `MICROSOFT_CLIENT_SECRET`
- [Security](Security-zh) —— 邮箱接入之后，SkimMail 保护什么、不保护什么

---

SkimMail · skimmail@base101.app · 2026-09-18 · commit `f525934`
