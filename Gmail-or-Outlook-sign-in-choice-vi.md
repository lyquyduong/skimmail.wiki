[English](Gmail-or-Outlook-sign-in-choice) · **Tiếng Việt** · [中文](Gmail-or-Outlook-sign-in-choice-zh)

# Gmail hay Outlook: app password hay OAuth

Kết nối một hộp thư Gmail hoặc Outlook vào SkimMail luôn quy về một trong hai
loại credential: **app password** (một mật khẩu thứ hai, chỉ dùng cho IMAP),
hoặc **đăng nhập bằng Google/Microsoft** (OAuth2, kiểu flow "Continue with
Google" mà nhiều app khác cũng dùng). Trang này nói về *chọn cái nào*. Còn
từng bước làm thế nào — scope, redirect URI, các cái bẫy — xem
[Accounts](Feature-Accounts-vi).

Đừng mặc định OAuth là lựa chọn an toàn hơn. Với một instance Gmail một
người vận hành, app password thường là lựa chọn tốt hơn: tốn hai phút, không
cần đăng ký gì với Google, và thu hồi được dễ như một OAuth grant. Đọc phần
so sánh dưới đây trước khi chọn.

## Câu trả lời ngắn gọn

| Hộp thư của bạn | Dùng | Vì sao |
|---|---|---|
| Gmail hoặc Google Workspace, app password được phép | **App password** | Hai cú bấm, không cần Google Cloud project, thu hồi độc lập |
| Gmail hoặc Google Workspace, admin đã chặn app password | **OAuth** | Đường app password đã bị đóng với bạn |
| Outlook.com, Hotmail, hoặc Live.com (tài khoản Microsoft cá nhân) | **OAuth — lựa chọn duy nhất** | Microsoft không cấp app password cho tài khoản cá nhân |
| Tài khoản Microsoft 365 công ty/trường học, app password được phép | **App password** | Đơn giản nhất, nếu admin cho phép |
| Tài khoản Microsoft 365 công ty/trường học, app password bị chặn | **OAuth** | Lựa chọn duy nhất của bạn |
| Server IMAP khác (domain riêng của bạn, host khác) | Credential mà server đó cấp | OAuth của SkimMail chỉ phủ Google và Microsoft |

Nếu bạn chỉ muốn câu trả lời, không cần lý do:

- **Gmail cá nhân, không có admin nào can thiệp** — bật 2-Step Verification,
  tạo một app password, xong trong hai phút. Bỏ qua toàn bộ phần OAuth bên
  dưới.
- **Outlook.com, Hotmail hoặc Live.com** — bạn không có lựa chọn nào khác. Đi
  thẳng vào OAuth, và đọc "OAuth sẽ tốn của bạn những gì" trước để không bị
  bất ngờ.
- **Tài khoản Google/Microsoft công ty hoặc trường học** — hỏi người quản trị
  xem app password có được phép không, trước khi làm bất cứ điều gì khác. Câu
  trả lời đó quyết định luôn cho bạn.

## OAuth sẽ tốn của bạn những gì, trước khi bạn bắt đầu

Đây là phần khiến người ta bị bất ngờ ngay sau hai bước đầu, nên nó nằm ở đây
thay vì ở cuối trang. Trước khi nút "Continue with Google/Microsoft" làm được
việc gì, **operator** (tức là bạn) phải:

- **Tự đăng ký ứng dụng OAuth của riêng bạn** với Google hoặc Microsoft.
  SkimMail không kèm sẵn client dùng chung nào — xem mục "Ứng dụng OAuth là
  của bạn" ở [Accounts](Feature-Accounts-vi) để biết vì sao, và xem
  [Register the OAuth application](Register-the-OAuth-application-vi) để
  biết các bước cụ thể trên console.
- **Đăng ký hai redirect URI** trên cùng ứng dụng đó, không phải một — một
  cho server có địa chỉ công khai, một cho server không có.
- **Riêng với Google: chuyển ứng dụng từ "Testing" sang "In production"**,
  nếu không sign-in sẽ ngừng hoạt động mỗi bảy ngày. Cái giá phải trả là
  cảnh báo "unverified app" lúc consent, điều này là bình thường chứ không
  phải cấu hình sai.

Không có cái nào trong số này tồn tại ở đường app password. Nếu nghe có vẻ
nhiều việc hơn bạn muốn làm, thì đúng là thường nhiều hơn mức một tài khoản
Gmail cần — xem phần tiếp theo.

## Gmail và Google Workspace

### App password

Vẫn dùng được. Google đã ngừng cho phép đăng nhập "less secure apps" từ
2025-03-14, nhưng app password là một cơ chế khác, không bị ảnh hưởng bởi
thay đổi đó.

- Bật **2-Step Verification** trên tài khoản Google trước — không có 2FA thì
  không có app password.
- Tạo một cái từ trang cài đặt bảo mật của chính tài khoản Google. Hai cú
  bấm sau khi 2-Step Verification đã bật.
- Không cần Google Cloud project, không consent screen, không cần thẩm
  định, và không dính cái bẫy bảy ngày mô tả bên dưới.
- Thứ bạn đang cất là một credential có thể mở toàn bộ hộp thư qua IMAP —
  giống hệt bất kỳ mật khẩu IMAP nào. Nó thu hồi được từ trang tài khoản
  Google một cách độc lập, không đụng đến mật khẩu chính.
- Trong SkimMail, thêm nó như một **tài khoản IMAP** bình thường: host
  `imap.gmail.com`, port `993`, security `tls`, username là địa chỉ Gmail
  của bạn, password là app password. Xem "Thêm một tài khoản IMAP" ở
  [Accounts](Feature-Accounts-vi).

### OAuth

Đáng làm khi admin Workspace đã chặn app password ở tổ chức của bạn, hoặc khi
bạn không muốn cất một mật khẩu mở được toàn bộ tài khoản. Nó không "an toàn
hơn, hiển nhiên rồi" với một instance một người vận hành — nó đổi một mật
khẩu bạn kiểm soát lấy một ứng dụng bạn giờ phải đăng ký, duy trì, và giữ cho
thoát khỏi trạng thái "Testing". Xem "Thêm một tài khoản Gmail hoặc Outlook
(OAuth)" ở [Accounts](Feature-Accounts-vi) để biết scope, redirect URI, và
hai cái bẫy (quy tắc bảy ngày và cảnh báo "unverified app" bình thường).

**Tình trạng:** Gmail qua OAuth đã được xác minh chạy được đầu-cuối vào
2026-09-17 — một Google Cloud client thật, một hộp thư thật, mailbox liệt kê
được và mail sync được. Đường này đã được thử thật, không chỉ được viết ra.

## Outlook.com, Hotmail, và Microsoft 365

### Tài khoản cá nhân — chỉ OAuth, không có gì để chọn

Nếu địa chỉ của bạn kết thúc bằng `@outlook.com`, `@hotmail.com` hoặc
`@live.com`, Microsoft không cấp app password cho nó, và đã tắt hẳn xác thực
cơ bản cho những tài khoản này. OAuth ở đây không phải là đường được khuyến
nghị — nó là đường *duy nhất*. Không có gì để cân nhắc.

### Tài khoản công ty hoặc trường học — hỏi admin trước

Một tài khoản Microsoft 365 công ty hoặc trường học vẫn có thể có app
password, nhưng admin của tổ chức có thể và thường sẽ tắt nó. Nếu được phép,
app password là đường đơn giản hơn, cùng kiểu đánh đổi như Gmail. Nếu bị
chặn, OAuth là lựa chọn duy nhất của bạn.

**Tình trạng, nói thẳng:** OAuth của Microsoft được nối lần đầu tiên ngày
18/09/2026 — một tài khoản Outlook **cá nhân**, một app registration thật,
liệt kê 13 thư mục, thư về bình thường. Trước ngày đó chưa ai trong dự án
chứng kiến bất kỳ phần nào của nó chạy, và con đường tài khoản cá nhân ở trên
cũng là trường hợp Microsoft duy nhất đã được chứng kiến. Tài khoản Microsoft
365 **cơ quan hoặc trường học** thì vẫn là tài liệu chứ chưa phải kinh
nghiệm: đó là một registration khác, dưới quyền một quản trị viên có thể chặn
ứng dụng. Đợt gia hạn đầu tiên của tài khoản cá nhân thì đã được chứng kiến và
đi qua sạch sẽ; còn quá vài giờ đầu thì chưa. Nếu bạn kết nối một hộp thư
Outlook hoặc Microsoft 365, một báo cáo về kết quả thật sự hữu ích.

## Nếu bạn đã kết nối một hộp thư từ trước 1.18.0

Các lượt đăng nhập OAuth Gmail và Outlook thực hiện trước 1.18.0 được cấp
theo sai quyền — quyền dành cho web API của mỗi provider chứ không phải cho
IMAP — và không thể nâng cấp tại chỗ. Nếu bạn đã kết nối một trong hai hộp
thư đó ở bản cũ hơn, bạn cần kết nối lại một lần. Xem "Re-authenticate" ở
[Accounts](Feature-Accounts-vi); vẫn là nút đó, và nó làm đúng việc cần làm.

## Trang này không nói về

Bảng scope đầy đủ, cả hai redirect URI, cái bẫy bảy ngày, kết nối lại sau khi
grant hết hạn, và chuyện gì xảy ra khi lẽ ra phải có một OAuth client dùng
chung nhưng không có — tất cả những cái đó là *quy trình*, và nó nằm ở
[Accounts](Feature-Accounts-vi), không phải ở đây.

## Xem thêm

- [Accounts](Feature-Accounts-vi) — quy trình thiết lập đầy đủ cho tài khoản
  IMAP và OAuth, gồm scope, redirect URI, và re-authenticate
- [Register the OAuth application](Register-the-OAuth-application-vi) — các
  bước cụ thể trên console của Google và Microsoft
- [Configuration](Configuration-vi) — biến môi trường `GOOGLE_CLIENT_ID` /
  `MICROSOFT_CLIENT_ID` và `BASE_URL`
- [Security](Security-vi) — SkimMail bảo vệ gì và không bảo vệ gì một khi
  hộp thư đã được kết nối

---

SkimMail · skimmail@base101.app · 2026-09-18 · commit `f525934`
