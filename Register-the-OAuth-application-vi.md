[English](Register-the-OAuth-application) · **Tiếng Việt** · [中文](Register-the-OAuth-application-zh)

# Register the OAuth application (Đăng ký ứng dụng OAuth)

Đăng nhập bằng Google hoặc Microsoft chỉ chạy được sau khi **bạn** đã đăng ký
một ứng dụng với provider đó và đưa client id + secret của nó cho SkimMail.
SkimMail không kèm sẵn client dùng chung nào (xem "Ứng dụng OAuth là của bạn"
ở [Accounts](Feature-Accounts-vi)) — trang này là hướng dẫn từng bước trên
console, cho cả hai provider, từ đầu đến cuối.

## Bạn có thực sự cần cái này không?

Với đa số người dùng Gmail thì không. Một **app password** tốn hai phút,
không cần Google Cloud project, và thu hồi được dễ như một OAuth grant. Đọc
[App password hay OAuth?](Gmail-or-Outlook-sign-in-choice-vi) trước, rồi quay
lại đây chỉ khi trang đó nói OAuth là đường đúng (hoặc duy nhất) — điều này
luôn đúng với Outlook.com, Hotmail và Live.com, vì Microsoft không cấp app
password cho tài khoản cá nhân nào cả.

## Trước khi bắt đầu

Bạn cần:

- **Với Google:** một tài khoản Google. Không cần trả phí và không cần
  quyền đặc biệt nào để tạo một Google Cloud project.
- **Với Microsoft:** một tài khoản Microsoft có quyền truy cập Azure portal.
  Đăng ký ứng dụng nằm trong Microsoft Entra ID, không đòi hỏi subscription
  Azure trả phí — theo đúng tài liệu của Microsoft, chứ không phải điều dự án
  này đã tự tay kiểm chứng (xem cảnh báo ở đầu phần Microsoft bên dưới).
- **Biết `BASE_URL` có được đặt trên instance này hay không.** Xem
  Settings ▸ About ▸ Setup health, hoặc xem [Configuration](Configuration-vi).
  Nó quyết định bạn thực sự cần redirect URI nào trong hai cái dưới đây:
  - Nếu `BASE_URL` **có** đặt, SkimMail cung cấp cách thường (redirect flow)
    và bạn cần **cả hai** redirect URI.
  - Nếu `BASE_URL` **không** đặt, chỉ cách dán tay được cung cấp, và bạn chỉ
    thực sự cần cái thứ hai (loopback). Đăng ký cả hai luôn cũng không mất gì
    và đỡ phải quay lại console nếu sau này bạn đặt `BASE_URL`.

Cả hai redirect URI đều đăng ký trên **cùng một ứng dụng duy nhất** — mỗi
provider đăng ký một app, không phải hai.

| Redirect URI | Cần khi |
|---|---|
| `<BASE_URL>/api/oauth/callback` | `BASE_URL` được đặt (cách thường) |
| `http://localhost:8642` | Luôn cần (cách dán tay, cho instance không có địa chỉ công khai) |

## Google

### 1. Tạo hoặc chọn một Google Cloud project

Vào [console.cloud.google.com](https://console.cloud.google.com) và tạo một
project mới, hoặc chọn một project sẵn có mà bạn sẵn lòng dành riêng cho việc
này. Không có gì khác trong project cần chia sẻ với SkimMail.

### 2. Bật Gmail API

Trong APIs & Services ▸ Library, tìm **Gmail API** và bật nó cho project
này.

### 3. Cấu hình OAuth consent screen

Đây là màn hình hộp thư của bạn thấy khi bạn chấp thuận đăng nhập. Đặt:

- **User type.** Chọn **External** trừ khi project này thuộc một tổ chức
  Google Workspace và bạn chỉ định đăng nhập các tài khoản trong chính tổ
  chức đó, khi đó **Internal** có sẵn và bỏ qua hoàn toàn các câu hỏi thẩm
  định.
- **Scopes.** Thêm `https://mail.google.com/`,
  `https://www.googleapis.com/auth/userinfo.email`, và `openid` — đúng
  scope SkimMail yêu cầu (xem "Ứng dụng OAuth là của bạn" ở
  [Accounts](Feature-Accounts-vi) để biết vì sao không có scope hẹp hơn nào
  dùng được).
- **Publishing status: In production, không phải Testing.** Đây là bước ai
  cũng dễ bỏ qua, và bỏ qua nó chính là bẫy bảy ngày: xem bên dưới.


### 3b. Điền App domain — và lưu ý đây là trang CỦA BẠN

Google gọi phần này là **App domain** hoặc **Branding**, và nó hỏi ba link:
**trang chủ ứng dụng**, **chính sách bảo mật**, và **điều khoản dịch vụ**. Ghi
chú của chính Google giải thích lý do: *"To protect you and your users, Google
only allows apps using OAuth to use Authorised Domains."*

**Chúng mô tả ứng dụng của bạn, không phải dự án SkimMail.** Bạn là người đăng
ký OAuth application này, nên dưới mắt Google bạn là nhà phát triển của nó. Màn
consent người dùng của bạn nhìn thấy mang link của bạn, và
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)
— gồm cả yêu cầu Limited Use — áp lên **bạn** với tư cách nhà phát triển đó.
Solutions101 không nhìn thấy ứng dụng của bạn và không thể hành động thay nó.

Nghĩa là trên thực tế:

- **Bạn cần một tên miền bạn kiểm soát và xác minh được.** Các trang phải nằm
  trên đó, chính sách bảo mật phải **cùng tên miền** với trang chủ, và bạn xác
  minh tên miền ấy dưới dạng **Domain property** trong Google Search Console —
  bản ghi TXT ở tầng DNS, không phải property kiểu "URL prefix".
- **Địa chỉ `*.github.io` không dùng được.** Xác minh Domain property nghĩa là
  đặt một bản ghi TXT tại chính tên đó, mà vùng DNS của `github.io` không phải
  của bạn. Hãy dùng tên miền bạn sở hữu.
- **Authorized domains phải phủ mọi URI của project, kể cả redirect URI** —
  với SkimMail là `<BASE_URL>/api/oauth/callback`, nằm trên tên miền của *máy
  chủ của bạn*.
- **Nếu bạn không có tên miền công khai nào**, đây là thêm một lý do để dùng
  flow dán tay, vì redirect của nó đáp xuống `http://localhost:8642`.

**Viết chính sách bảo mật.** Nó phải mô tả instance của bạn làm gì với dữ liệu
người dùng Google. Bạn có thể lấy tuyên bố bảo mật của chính SkimMail làm điểm
khởi đầu — nhưng hãy đọc và điều chỉnh, đừng chép nguyên. Nó mô tả hành vi phần
mềm một cách trung thực tính đến phiên bản nó được viết cho, và nó không phải
tuyên bố mà người khác có thể phát ngôn thay bạn. Hai thứ nó không thể biết về
instance của bạn: bạn có cấu hình kênh thông báo không, và bạn có cấu hình AI
provider không. Cả hai đều gửi dữ liệu đi đâu đó, và cả hai đều phải được công
bố trong chính sách của bạn nếu bạn dùng.

### 4. Tạo OAuth client

Trong APIs & Services ▸ Credentials, tạo một OAuth client ID mới thuộc loại
**Web application** — không phải Desktop app. SkimMail gửi client secret ở
mọi lượt xin token (nó là confidential client ở cả hai flow), điều mà chỉ
một Web application client mới được cấp.

### 5. Thêm cả hai redirect URI

Trong mục **Authorized redirect URIs** của client này, thêm URI (hoặc các
URI) từ bảng ở "Trước khi bắt đầu" phía trên. Gõ chính xác, hoặc tốt hơn,
copy chúng từ Settings ▸ About ▸ Setup health ▸ OAuth sau khi bạn đã lưu
`BASE_URL` — gõ tay redirect URI là nguyên nhân phổ biến nhất của
`redirect_uri_mismatch`.

### 6. Dán client ID và secret vào SkimMail

Copy **Client ID** và **Client secret** Google hiện cho bạn, rồi dán cả hai
vào Settings ▸ About ▸ Setup health ▸ OAuth ▸ Google trong SkimMail. Chúng có
hiệu lực ngay — không cần restart — trừ khi `GOOGLE_CLIENT_ID` /
`GOOGLE_CLIENT_SECRET` được đặt trong environment, khi đó environment luôn
thắng và các ô hiện trạng thái khoá.

### Bẫy bảy ngày

Một consent screen để ở trạng thái publishing **Testing** sẽ cấp refresh
token mà Google **thu hồi sau bảy ngày**, với mọi scope ngoài name, email và
profile — tức là gồm cả scope mail. Tài khoản khi đó ngừng sync và phải nối
lại, mỗi tuần một lần. Chuyển ứng dụng sang **In production** (bước 3 phía
trên) là cách chặn chuyện này. Cái giá là một cảnh báo "unverified app" lúc
consent và trần 100 người dùng, cả hai đều ổn với một instance tự vận hành.

### Cảnh báo "unverified app" là bình thường

`https://mail.google.com/` là scope **bị hạn chế**, nên tới khi ứng dụng của
bạn qua được đợt thẩm định bảo mật độc lập của Google, màn consent còn cảnh
báo về nó. Đó là chuyện dự kiến, không phải cấu hình sai, và không được "sửa"
bằng cách xin một scope hẹp hơn — một scope hẹp hơn (như `gmail.modify`) chỉ
cấp quyền REST API của Gmail, và `imap.gmail.com` từ chối thẳng nó.

## Microsoft

> **Một registration Microsoft làm theo cách này đã được dùng thành công ngày
> 2026-09-18** — nối được một tài khoản Outlook cá nhân, liệt kê 13 thư mục,
> thư về bình thường. Đó là lần đầu tiên dự án này chứng kiến nó chạy, và cũng
> là trường hợp Microsoft duy nhất đã được chứng kiến: tenant Microsoft 365
> **cơ quan hoặc trường học** là một registration khác, nằm dưới quyền một
> quản trị viên có thể chặn thẳng ứng dụng, và chưa ai thử. Các bước dưới đây
> mô tả từng control *làm gì* chứ không cam kết đúng tên nhãn hay đường bấm —
> giao diện console bị đổi tên liên tục, và một tên nút nói chắc nịch mà sai
> thì tệ hơn một câu mô tả. Nếu bạn kết nối một hộp thư Microsoft, một báo cáo
> về những gì thực sự xảy ra (và khác gì so với trang này) thực sự hữu ích.

### 1. Bắt đầu một app registration mới

Trong [Azure portal](https://portal.azure.com), vào Microsoft Entra ID ▸
App registrations ▸ New registration, và đặt tên cho nó.

### 2. Chọn supported account types

Azure hỏi ai được đăng nhập. SkimMail luôn xác thực qua endpoint
**common-tenant** của Microsoft (`login.microsoftonline.com/common`), điều
cho phép cả tài khoản cá nhân lẫn công ty/trường học dùng chung một
registration — nên chính cài đặt này, chứ không phải một cài đặt riêng của
SkimMail, quyết định ai thực sự đăng nhập được:

- **Personal Microsoft accounts only** nếu bạn chỉ kết nối hộp thư
  Outlook.com, Hotmail hoặc Live.com.
- **Accounts in any organizational directory and personal Microsoft
  accounts** nếu bạn muốn cả hộp thư cá nhân lẫn công ty/trường học đều đăng
  nhập được qua cùng một registration này.
- **Accounts in this organizational directory only** nếu bạn chỉ kết nối
  hộp thư trong chính tenant của bạn.

### 3. Thêm Web platform và cả hai redirect URI

Trong mục cài đặt **Authentication** của app này, thêm một platform **Web**
(không phải "Mobile and desktop applications" — kiểu đó dành cho public
client, loại không gửi secret, còn SkimMail gửi secret ở mọi lượt xin
token). Thêm URI (hoặc các URI) từ bảng ở "Trước khi bắt đầu" phía trên làm
redirect URI trên platform đó.

### 4. Tạo một client secret

Trong mục **Certificates & secrets**, tạo một client secret mới và copy
ngay **value** của nó — Microsoft chỉ hiện nó đúng một lần.

### 5. Thêm các delegated API permission

Trong mục **API permissions**, thêm delegated permission SkimMail yêu cầu
cho mail: **Office 365 Exchange Online ▸ IMAP.AccessAsUser.All**. **Đừng**
thêm thêm một Microsoft Graph mail permission nào (như `Mail.Read` hay
`Mail.ReadWrite`) cạnh nó — một access token chỉ mang đúng một audience, và
Entra hoặc từ chối thẳng với `AADSTS28000`, hoặc tệ hơn là âm thầm cấp token
cho resource được nhắc trước, thứ rồi thất bại ở IMAP server với một lỗi
chẳng trỏ đi đâu cả. Các scope còn lại SkimMail xin lúc đăng nhập
(`offline_access`, `openid`, `email`, `profile`) là scope OpenID Connect
chuẩn gắn với chính danh tính app của bạn, không phải một API resource
riêng, nên không cần một mục permission ở đây.

### 6. Dán application (client) ID, secret, và tenant vào SkimMail

Từ trang **Overview** của app, copy **Application (client) ID**. Ghi nhớ
app được đăng ký ở tenant/directory nào — điều đó không thay đổi ai đăng
nhập được (cái đó do bước 2 quyết định), nhưng là nơi bạn quay lại nếu sau
này cần xoay secret hay đổi permission. Dán application (client) ID và
client secret vào Settings ▸ About ▸ Setup health ▸ OAuth ▸ Microsoft trong
SkimMail.

## Vì sao một Web-application client duy nhất mang được redirect `localhost`

Đây là chi tiết khiến việc đăng ký một confidential client duy nhất, với hai
redirect URI, thực sự chạy được — thay vì phải cần hai ứng dụng riêng hay
hai loại client.

Tài liệu của chính Google nói redirect URI phải dùng HTTPS, với đúng một
ngoại lệ được nêu tên: *"Localhost URIs (including localhost IP address
URIs) are exempt from this rule."* Microsoft Entra còn đi xa hơn với riêng
hostname này: nó bỏ qua phần port khi so khớp một redirect URI `localhost` —
nhưng **không** với `127.0.0.1`, thứ Entra coi như một IP literal bình
thường, port và tất cả. Sự bất đối xứng đó chính là lý do redirect loopback
là chuỗi literal `localhost` chứ không phải một địa chỉ IP: `http://127.0.0.1`
thậm chí không thể thêm được qua UI của Azure portal — nó cần sửa manifest —
trong khi `http://localhost:8642` là một mục bình thường trên một Web
application client bình thường ở cả hai provider.

## Xác minh nó chạy

1. Trong Settings ▸ About ▸ Setup health ▸ OAuth, dùng nút **Test round
   trip** cạnh provider bạn vừa cấu hình. Nó thực hiện một round trip thật
   tới provider rồi quay lại — chấp nhận redirect URI mà không tạo tài
   khoản nào — và báo **"Round trip OK — _n_ ms, redirect URI accepted, no
   account was created."** khi thành công, hoặc **"_Provider_ rejected the
   request"** nếu vẫn còn sai chỗ nào đó.
2. Sau đó thêm một tài khoản thật: Add account ▸ Google hoặc Outlook ▸
   *Continue with Google/Microsoft* (hoặc *No public address? Connect by
   pasting the sign-in result instead*, nếu `BASE_URL` chưa được đặt) — và
   xác nhận mailbox của nó liệt kê được và một lượt sync hoàn tất.

## Xử lý sự cố

| Bạn thấy gì | Nguyên nhân | Cách sửa |
|---|---|---|
| `redirect_uri_mismatch` (ngay trên trang consent của provider, trước khi bạn kịp quay lại SkimMail) | Redirect URI đăng ký trên ứng dụng không khớp, từng ký tự một, với cái SkimMail đã gửi — gõ sai, thừa/thiếu dấu `/` cuối, `http` thay vì `https`, hoặc sai port. | Copy cả hai redirect URI từ Settings ▸ About ▸ Setup health ▸ OAuth thay vì gõ tay, và đăng ký cả hai đúng y như hiện. |
| `invalid_client` | Provider không nhận ra cặp client id/secret — thường do copy-paste sai, secret đã bị tạo lại sau khi bạn copy cái cũ, hoặc chính ứng dụng đã bị xoá/vô hiệu hoá. | Copy lại client id và (tạo lại rồi) copy lại secret từ console của provider vào Settings ▸ About ▸ Setup health ▸ OAuth. |
| `access_denied` | Hoặc bạn đã bấm Cancel/Deny trên màn consent của provider, hoặc — riêng với Google Workspace — chính sách API access control của admin đã chặn thẳng ứng dụng (một trường hợp khác, nghiêm ngặt hơn cảnh báo unverified-app thông thường; xem bên dưới). | Thử lại và chấp thuận màn consent, hoặc nhờ admin Workspace/tenant cho phép ứng dụng. |
| "This app is blocked" (Google Workspace) | Chính sách API access control của admin Workspace hạn chế thành viên tổ chức được phép ủy quyền ứng dụng thứ ba chưa xác minh nào. Đây là quyết định của admin, không phải cài đặt của SkimMail hay người dùng. | Chỉ admin Workspace mới cho phép được, từ cài đặt API access control trong Admin console — hoặc chuyển Google Cloud project sang "In production" và hoàn tất thẩm định. |
| `oauth_not_configured` | Lỗi của chính SkimMail: hiện ra khi một lượt đăng nhập được bắt đầu trước khi cả client id lẫn client secret đã được lưu cho provider đó. | Lưu xong cả hai ô dưới Settings ▸ About ▸ Setup health ▸ OAuth trước khi đưa ra nút đăng nhập. |
| `AADSTS28000` | Một Microsoft Graph mail permission (như `Mail.Read`) đã được thêm vào app registration cạnh `IMAP.AccessAsUser.All` — một access token chỉ mang được scope của một resource. | Gỡ Graph permission khỏi API permissions và chỉ giữ lại `IMAP.AccessAsUser.All`. |
| Một tài khoản Gmail hoặc Outlook cứ liên tục cần nối lại, khoảng mỗi bảy ngày một lần | Bẫy bảy ngày: consent screen của Google vẫn ở trạng thái publishing **Testing**. | Chuyển sang **In production** (xem phần Google phía trên). |
| Đăng nhập thất bại và SkimMail giải thích lý do bằng một thông báo ở đáy màn hình | Bình thường kể từ 1.18.0. Trước đó, mọi lỗi loại này đều trả bạn về một màn hình y nguyên — máy chủ có nêu tên lý do trên thanh địa chỉ nhưng không có gì đọc nó. | Đọc thông báo. Nếu nó kết thúc bằng một mã SkimMail không nhận ra thì mã đó đến thẳng từ nhà cung cấp, giữ nguyên, và đáng để tìm kiếm đúng nguyên văn. |

## Xem thêm

- [Accounts](Feature-Accounts-vi) — tài liệu tham khảo đầy đủ về tài khoản
  OAuth: scope, cả hai redirect URI, re-authenticate, và OAuth làm/không làm
  gì
- [App password hay OAuth?](Gmail-or-Outlook-sign-in-choice-vi) — bạn có
  thực sự cần OAuth không
- [Configuration](Configuration-vi) — `BASE_URL`, `GOOGLE_CLIENT_ID` /
  `GOOGLE_CLIENT_SECRET`, `MICROSOFT_CLIENT_ID` / `MICROSOFT_CLIENT_SECRET`
- [Security](Security-vi) — SkimMail bảo vệ gì và không bảo vệ gì một khi
  hộp thư đã được kết nối

---

SkimMail · skimmail@base101.app · 2026-09-18 · commit `f525934`
