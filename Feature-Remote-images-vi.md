[English](Feature-Remote-images) · **Tiếng Việt** · [中文](Feature-Remote-images-zh)

# Ảnh từ xa trong thư

Từ **1.11.0**, SkimMail hiện được ảnh mà một lá thư trỏ tới. Chính máy chủ đi
lấy ảnh — qua đúng egress mà account đó dùng để nhận thư — nên server của
người gửi nói chuyện với instance của bạn chứ không bao giờ với trình duyệt
của bạn. Không có gì được tải về cho tới khi bạn yêu cầu: mọi lá thư vẫn tới
với ảnh từ xa bị giữ lại.

## Nó giải quyết chuyện gì

Một tấm ảnh từ xa trong email là một cái biên nhận. Ngay khi client tải nó,
người gửi biết thư đã được mở, mở khoảng lúc nào, và từ khoảng đâu. Đó là lý
do SkimMail luôn cắt bỏ chúng.

Thứ nó thiếu là đường để đổi ý. Một thư xác nhận giao hàng toàn ảnh, một cái
vé, một hoá đơn scan — đọc không được, mà cũng chẳng có nút nào. 1.11.0 giữ
nguyên mặc định (giữ lại) và thêm đường thoát: theo từng thư, theo từng người
gửi, cộng một công tắc cho cả instance dành cho người vận hành không muốn dính
gì tới chuyện này. Ở 1.11.0, một nửa số đó chỉ tồn tại trong API; từ **1.11.1**
mọi điều khiển đều đã có màn hình.

## Ba lớp, và lớp nào thắng

| Quyết định | Ai đặt được | Phạm vi | Bị cái gì đè |
|---|---|---|---|
| Tắt ảnh từ xa cho cả instance | `owner` | mọi user, mọi thư | không gì |
| `never` cho một người gửi | `operator`, `owner` | thư của user đó từ người gửi đó | công tắc instance |
| `always` cho một người gửi | `operator`, `owner` | thư của user đó từ người gửi đó | công tắc instance, `never` |
| Hỏi — mặc định | bất kỳ ai đã đăng nhập | một lá thư, cho tới khi bạn chuyển thư khác | tất cả các dòng trên |

Thứ tự này không tuỳ tiện:

- **Công tắc instance thắng tất cả**, kể cả người gửi mà đích thân bạn đã đánh
  dấu "always". Người quản trị tắt ảnh từ xa là đã ra một quyết định riêng tư
  cho cả instance, và một tuỳ chọn lưu từ tháng trước không được phép âm thầm
  mở lại nó.
- **`never` thắng `always`.** Giữa hai quyết định thường trực, cái không tải gì
  là cách sai an toàn hơn.
- **"Show images" trên một lá thư không bao giờ được ghi lại.** Hiện ảnh một
  lần không phải là giấy uỷ quyền thường trực cho một người gửi chưa ai bảo
  lãnh — đó là việc của nút thứ hai. Mở thư khác là nó reset.

Quyết định theo người gửi thuộc về chính user đã đặt nó. Trong
`AUTH_MODE=users`, hai người có thể nghĩ khác nhau về cùng một bản tin.

## Hiện ảnh cho một thư

Khi một lá thư có ảnh từ xa và chưa có quyết định thường trực nào phủ lên,
khung đọc hiện một thanh phía trên nội dung:

> 🛡 Đã chặn ảnh từ xa · **Hiện ảnh** · **Luôn hiện từ người gửi này** ·
> **Không bao giờ từ người gửi này**

**Hiện ảnh** nạp lại đúng lá thư đó với ảnh đi qua proxy của SkimMail. Nó chỉ
áp cho lá thư bạn đang xem, trong trình duyệt này, cho tới khi bạn mở lá khác.

Nếu công tắc instance đang tắt thì không có nút nào — chỉ một dòng nói rõ như
vậy, vì không có gì bạn bấm mà chạy được. Nếu người gửi nằm trong danh sách
`never` của bạn, bạn nhận một dòng khác, **kèm đường quay lại**; xem bên dưới.

## Tin một người gửi lâu dài

**Luôn hiện từ người gửi này** ghi một quyết định thường trực cho địa chỉ gửi
đó và tải ảnh ngay, cho lá thư này lẫn mọi lá sau của họ. Bên cạnh nó, từ
**1.11.1**, là **Không bao giờ từ người gửi này** — ghi điều ngược lại: không
gì từ địa chỉ đó được lấy về nữa.

Một người gửi bạn đã từ chối sẽ hiện dòng này thay cho các nút:

> 🛡 Không bao giờ tải ảnh từ người gửi này · **Đổi lại**

**Đổi lại** chuyển người gửi từ `never` sang `always` — nó là nút hoàn tác cho
một cú bấm lỡ tay, chứ không phải nút đặt lại. Đưa họ về *hỏi mỗi lần* là thứ
duy nhất không có nút; đó là `""` qua API, ở dưới.

Ba điều đáng biết:

- Cả hai nút đều cần role **`operator`** hoặc **`owner`**. Trên tài khoản
  `viewer`, nút vẫn được vẽ nhưng request bị từ chối, và lần hiện một-lần vẫn
  giữ nguyên như cũ. Xem [Người dùng và phân quyền](Users-and-roles-vi).
- Quyết định được khoá theo **địa chỉ From**, viết thường. Nó không phải luật
  theo domain và cũng không phải pattern: `news@example.com` và
  `noreply@example.com` là hai quyết định tách rời.
- Quyết định theo người gửi thuộc về người đã đặt nó, nên dưới `AUTH_MODE=users`
  danh sách `never` của bạn là của riêng bạn.

**Trước 1.17.0, phép tra cứu đó so sánh nhầm chuỗi với bất kỳ người gửi nào có
tên hiển thị — tức là gần như mọi người gửi.** Nó đọc toàn bộ trường `From` của
thư, `Name <addr@host>`, rồi so với địa chỉ trần lưu trên bản ghi người gửi,
nên một quyết định thường trực `never` (hoặc `always`) âm thầm không có tác
dụng gì với những thư đó — chúng rơi về trạng thái hỏi mỗi lần, y hệt một người
gửi chưa có quyết định nào. Đã sửa ở 1.17.0 (SKIMMAIL-189): phép tra cứu giờ
trích địa chỉ ra trước, đúng như cách đặt policy vẫn luôn làm.

Để quay về hỏi mỗi lần, hoặc để script hoá bất cứ việc nào ở trên, hãy dùng
API. Đăng nhập trước và giữ lại session cookie:

```bash
curl -sS -c /tmp/skim.cookies -H 'Content-Type: application/json' \
  -d '{"username":"owner","password":"YOUR-PASSWORD"}' \
  http://localhost:8080/api/auth/login
```

Ở chế độ passphrase, username bị bỏ qua; gửi passphrase vào `password`. Nếu đã
bật xác thực hai lớp, lời gọi này trả về một challenge và đi bằng trình duyệt
sẽ nhanh hơn.

Sau đó đặt quyết định thường trực cho một người gửi:

```bash
curl -sS -b /tmp/skim.cookies -X POST -H 'Content-Type: application/json' \
  -d '{"policy":"never"}' \
  http://localhost:8080/api/senders/newsletter@example.com/images
```

`"policy"` nhận `"always"`, `"never"`, hoặc `""` để quay lại hỏi mỗi lần. Chuỗi
rỗng là giá trị duy nhất trong ba giá trị đó không có nút trên giao diện.

## Tắt ảnh từ xa cho cả instance

Công tắc instance **mặc định bật** — "bật" ở đây nghĩa là người đọc được phép
hỏi. Tắt nó đi là không một tấm ảnh nào được tải cho bất kỳ ai, bất kể tuỳ
chọn theo người gửi nói gì, và proxy từ chối cả khi có người gọi thẳng vào nó.

Từ **1.11.1** nó là một checkbox: **Settings ▸ Security ▸ Ảnh từ xa ▸ Cho phép
ảnh từ xa**. Chỉ `owner` đổi được; những người khác thấy trạng thái hiện tại
với ô bị khoá. Nó vẫn hiện cả khi `AUTH_MODE=none`, vì đây là thuộc tính của
instance chứ không phải của một danh tính — một instance không ai đăng nhập
vẫn đi lấy ảnh.

Trên **1.11.0** hoàn toàn không có màn hình nào. Vẫn công tắc đó qua API, cho
script hoặc cho bản đó:

```bash
curl -sS -b /tmp/skim.cookies -X PUT -H 'Content-Type: application/json' \
  -d '{"remote_images":false}' \
  http://localhost:8080/api/settings/reading
```

Đọc lại giá trị — cái này thì user nào đã đăng nhập cũng gọi được:

```bash
curl -sS -b /tmp/skim.cookies http://localhost:8080/api/settings/reading
```

Người đọc sẽ thấy "Ảnh từ xa đang tắt trên máy chủ này" ở chỗ trước kia là các
nút. Đặt lại `true` để cho phép hỏi trở lại; trong lúc công tắc tắt, không
quyết định theo người gửi nào bị mất.

## Khi bạn bấm Show images, cái gì rời khỏi máy chủ

- **SkimMail đi lấy, trình duyệt của bạn thì không.** Nội dung thư được phục vụ
  như một document riêng với policy chỉ cho phép ảnh từ proxy của chính
  SkimMail và tuyệt đối không gì khác — không script, không font, không frame,
  không kết nối.
- **Lượt lấy ảnh đi qua egress của account đó.** Nếu bạn đã định tuyến account
  qua proxy SOCKS5/HTTP, qua tunnel WireGuard hay qua relay, ảnh đi ra đúng
  đường mà thư của nó đi. Một account bạn kỳ công giấu sau proxy không bị lộ vì
  một tracking pixel.
- **Gần như không có gì đi kèm request.** Chỉ `Accept: image/*` và
  `User-Agent: SkimMail`. Không cookie, không `Referer`, không
  `Accept-Language` — thứ vừa là dấu vân tay vừa thường là quốc gia.
- **Tên miền do SkimMail phân giải, không phải proxy của bạn**, và kết nối được
  mở tới đúng địa chỉ đã kiểm. Địa chỉ loopback, private, link-local (kể cả địa
  chỉ metadata của cloud), unspecified và multicast đều bị từ chối — nên
  `<img src="http://192.168.1.1/">` trong thư của người lạ không thể khiến
  proxy của chính bạn thò tay vào mạng của chính bạn.
- **Ảnh đã hiện nằm trong cache trình duyệt một giờ.** Đó là thiết lập về
  riêng tư chứ không phải về tốc độ: mỗi lần miss là thêm một lần chạm vào
  server của người gửi.

Người gửi vẫn biết được gì, và trang này không giả vờ ngược lại: rằng thư đã
được mở, mở lúc nào, và IP công cộng mà egress của account đó đi ra. Ảnh từ xa
vẫn là một cơ chế theo dõi. SkimMail đổi **ai** bị nhìn thấy, chứ không đổi
việc **có** bị nhìn thấy hay không.

## Điều gì đổi ở 1.18.0

**Trước 1.18.0, bấm Show images không làm gì cả, với bất kỳ thư nào, mãi
mãi.** Khung đọc render mỗi thân thư trong một frame bị khoá chặt, và một hệ
quả phụ của việc khoá đó là trình duyệt ngừng gắn session của bạn vào bất cứ
thứ gì frame đó yêu cầu — nên mọi request lấy ảnh đều nhận về "chưa đăng
nhập" trước cả khi server của SkimMail kịp thử lấy tấm ảnh, và ảnh vẫn vỡ dù
bạn bấm bao nhiêu lần hay server của người gửi khoẻ mạnh tới đâu. Đã sửa ở
1.18.0 (SKIMMAIL-209): frame giờ same-origin đúng cho những request cần
session của bạn, và vẫn bị khoá chặt ở mọi khía cạnh còn lại quan trọng —
không gì trong một lá thư chạy được code, submit được form, mở được cửa sổ,
hay điều hướng đi đâu cả. Điều mới duy nhất mà thay đổi same-origin đó mở ra,
và cách nó được đóng lại, nằm ở [Security](Security-vi).

**Một lượt lấy ảnh thất bại giờ nói rõ lý do, trong log server.** Cho tới bản
này, không gì ghi lại lý do một ảnh từ xa không tải được — tám nguyên nhân
khác nhau, từ một địa chỉ bị chặn tới một server đã chết tới một file thật ra
không phải ảnh, tất cả đều tạo ra cùng một response rỗng và không một dòng
log nào. Giờ mỗi nguyên nhân tự nêu tên mình. Chỉ **host** của ảnh được ghi
lại, không bao giờ ghi địa chỉ đầy đủ — một link trong thư thường là duy nhất
cho từng người nhận, và log thì tải về được.

## Giới hạn

| | |
|---|---|
| Định dạng được phục vụ | PNG, JPEG, GIF, WebP, BMP, ICO |
| Luôn bị từ chối | SVG, AVIF, mọi thứ còn lại |
| Kích thước mỗi ảnh | 5 MiB |
| Thời gian mỗi ảnh | 10 giây |
| Redirect | tối đa bốn lần, mỗi lần đều kiểm lại |
| Số ảnh mỗi thư | 200 tấm đầu |
| Cache trình duyệt | 1 giờ |

- **Kiểu ảnh được quyết bằng cách nhìn vào bytes**, không phải bằng cách tin
  `Content-Type` của người gửi. Một file SVG gắn nhãn `image/png` vẫn bị từ
  chối.
- **SVG bị từ chối có chủ ý.** Nó là document chứ không phải tấm ảnh: một SVG
  mang script, phục vụ từ chính origin của SkimMail, chính là stored XSS trong
  session của bạn.
- **AVIF bị từ chối vì lý do nhạt hơn.** Bộ sniff nội dung của Go không nhận ra
  định dạng này, nên cho nó qua tức là tin vào nhãn của người gửi — đúng cái
  duy nhất thiết kế này không làm. Ảnh AVIF sẽ hiện là ảnh vỡ, và trong 1.11.0
  không có thiết lập nào đổi được điều đó.
- **Ảnh nhúng trong chính lá thư thì không hiện** — chỉ nguồn `http://` và
  `https://` mới đi qua proxy. Nguồn `cid:` và `data:` bị bộ sanitize gỡ, còn
  địa chỉ tương đối (`/logo.png`) bị giữ lại trong im lặng, vì dưới document
  nội dung thư chúng sẽ thành request vào chính API của SkimMail kèm session
  của bạn.
- **Nếu egress của account là proxy HTTP từ chối CONNECT trên cổng 80**, ảnh
  `http://` thuần không lấy qua đó được. HTTPS không bị ảnh hưởng.
- **Ảnh bị từ chối sẽ hiện dấu ảnh vỡ của trình duyệt**, không bao giờ là một
  pixel trắng. Cố ý như vậy: một pixel trắng thì không phân biệt được với một
  tracking pixel đã tải thành công, và bạn sẽ không có cách nào biết "đã bị từ
  chối" khác "người gửi đã nhận được biên nhận".

## Những gì nó không làm

- **Nó không phải proxy đa dụng.** Endpoint nhận một *chỉ số* trong danh sách
  ảnh của một lá thư mà bạn vốn đã có quyền đọc — không bao giờ nhận URL. Đó là
  thứ chặn bất kỳ ai gửi thư được cho bạn biến instance của bạn thành open
  relay, và cũng là lý do không có chỗ nào cho "lấy giúp địa chỉ này".
- **Nó không prefetch ảnh.** Không gì được yêu cầu cho tới khi có người bấm
  nút, hoặc người gửi đã mang sẵn `always`.
- **Nó không có công tắc theo từng account.** Công tắc instance áp cho cả
  instance; quyết định theo người gửi đi theo user chứ không theo hộp thư.
- **Không có danh sách những người gửi bạn đã ra quyết định.** Giao diện chỉ
  hiện quyết định đó ngay trên một lá thư của người gửi ấy, không ở đâu khác;
  soát lại hay xoá hàng loạt là việc 1.15.0 chưa làm được. Panel người gửi thêm
  vào Settings ▸ Security ở 1.13.0 là một danh sách khác — nó chỉ chứa người gửi
  bị mute và VIP, không chứa quyết định về ảnh, dù cả hai được lưu trên cùng một
  người gửi. Xem
  [Người gửi mute và VIP](Feature-Muted-and-VIP-senders-vi).
- **Nó không nhớ "hiện một lần"** — do thiết kế, không phải do bỏ sót.
- **Nó không làm cho việc mở thư trở nên riêng tư.** Xem đoạn ở trên.

## Xem thêm

- [Bảo mật](Security-vi) — mô hình mối đe doạ mà tính năng này nằm trong, và
  encryption at rest
- [Người dùng và phân quyền](Users-and-roles-vi) — vì sao các nút theo người gửi
  cần `operator`
- [Xử lý sự cố](Troubleshooting-vi) — ảnh vẫn vỡ sau khi bấm Show images
- [Cấu hình](Configuration-vi) — egress theo từng account và bảng tra environment

---

SkimMail · skimmail@base101.app · 2026-09-18 · commit `f525934`
