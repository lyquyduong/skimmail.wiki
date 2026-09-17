[English](Feature-Accounts) · **Tiếng Việt** · [中文](Feature-Accounts-zh)

# Accounts (Tài khoản)

Từ **0.1.0**: nhiều tài khoản IMAP, cộng thêm Gmail và Outlook qua OAuth. Đây
là thứ cơ bản nhất SkimMail làm — đọc nhiều hộp thư từ nhiều provider khác
nhau trong một unified inbox — và trang này là tài liệu tham khảo cho nó.

## Vấn đề nó giải quyết

Mail của một người self-host hiếm khi nằm một chỗ: một Gmail cá nhân, một
Outlook công việc, vài mailbox IMAP trên domain bạn tự chạy. SkimMail kết nối
tới từng cái độc lập, qua đường mạng riêng của từng tài khoản nếu bạn gán một
đường (xem [Connections](Feature-Connections-vi)), và giữ một cache header
cục bộ, đọc-trước (và tuỳ chọn cả nội dung — xem [Cache nội dung
thư](Feature-Message-body-cache-vi)) để unified inbox nhanh mà không cần mọi
provider hỗ trợ cùng một tập mở rộng giao thức.

## Nằm ở đâu

**Settings ▸ Accounts**. Xem danh sách tài khoản mở cho mọi người đã đăng
nhập (**viewer** trở lên); thêm, sửa, sync, re-authenticate và test một kết
nối là hành động của **operator**; xoá một tài khoản chỉ dành cho **owner**.
Xem [Người dùng và phân quyền](Users-and-roles-vi) để biết mỗi vai nghĩa là
gì.

## Thêm một tài khoản IMAP

Host, port, security (`tls` / `starttls` / `none`), username (mặc định là
địa chỉ email nếu để trống) và password, cộng thêm hai override tuỳ chọn
theo từng tài khoản: một egress (proxy, VPN hay relay nào lưu lượng tài
khoản này dùng — xem [Connections](Feature-Connections-vi)) và một sync
depth tính bằng ngày.

**Thêm một tài khoản là một lượt kết nối thật, không chỉ lưu form.**
SkimMail quay số vào server và liệt kê mailbox của nó trước khi tài khoản
được ghi vào cơ sở dữ liệu — qua đúng egress đã gán nếu bạn chọn một, nên một
proxy cấu hình sai bị bắt ngay lập tức thay vì lộ ra sau này như một lượt
sync lỗi âm thầm. Xác thực thất bại thì từ chối lưu tài khoản hoàn toàn.

## Thêm một tài khoản Gmail hoặc Outlook (OAuth)

**SkimMail không ship sẵn OAuth client dùng chung nào của riêng nó.** Để có
nút "Connect Gmail" hay "Connect Outlook" xuất hiện, operator phải tự đăng ký
ứng dụng OAuth của riêng mình trước — một project Google Cloud xin scope
`gmail.modify`, hoặc một app Azure AD xin Microsoft Graph `Mail.ReadWrite` —
rồi đặt client id và secret của nó thành biến môi trường
(`GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET` hoặc
`MICROSOFT_CLIENT_ID`/`MICROSOFT_CLIENT_SECRET`, cả hai đều env-only — xem
[Cấu hình](Configuration-vi)). Thiếu một trong hai giá trị cho một provider,
nút connect của provider đó bị từ chối (`oauth_not_configured`) thay vì hiện
ra rồi hỏng.

Khi đã cấu hình, việc connect chuyển hướng tới màn hình đồng ý của chính
provider, đổi code trả về lấy token, và lưu token đã mã hoá dưới master key.
**`BASE_URL` phải được đặt đúng để việc này hoạt động ở production**: provider
chuyển hướng về đúng một callback URL đã đăng ký sẵn, và phương án dự phòng
duy nhất SkimMail có khi `BASE_URL` chưa đặt là một phỏng đoán `localhost`
sẽ không khớp với callback đã đăng ký cho một domain thật.

## Sửa một tài khoản

Mỗi trường được patch độc lập — một request bỏ qua một trường thì giữ
nguyên trường đó, không bao giờ bị reset về mặc định. Những gì sửa được sau
khi tạo: tên hiển thị, thuộc group nào (xem [Account
groups](Feature-Groups-vi)), gán lại egress, bind address, sync depth, và
tạm dừng/tiếp tục sync của riêng tài khoản đó (việc này cũng xoá luôn trạng
thái tự-dừng, giống một lần re-auth thành công).

## Re-authenticate

**Tài khoản IMAP** có một hành động **Re-authenticate** nhận mật khẩu mới,
xác thực lại y hệt lúc thêm tài khoản, và — nếu sync của tài khoản đó từng bị
tự động dừng do lỗi liên tiếp (xem [Sync và Sync
Health](Feature-Sync-health-vi)) — tiếp tục ngay lập tức.

**Tài khoản OAuth không có nút tương đương.** Một token Gmail hay Outlook đã
hết hạn hay bị thu hồi ở phía provider không phải thứ bạn "re-authenticate"
tại chỗ; cách sửa là xoá tài khoản rồi connect lại qua màn hình đồng ý, đó
cũng chính là cách lấy một token mới.

## Sync depth: instance default, rồi đến override theo từng tài khoản

Mỗi tài khoản có `sync_depth_days` của riêng nó, và con số nó bắt đầu với là
instance default lấy từ **Settings ▸ Sync ▸ Default sync depth** (nếu không
có thì lấy biến môi trường `SYNC_DEPTH_DAYS`, và cuối cùng là 30 ngày nếu cả
hai đều không đặt). Gõ một con số vào form Add Account sẽ override nó cho tài
khoản đó, vì câu trả lời cụ thể nhất luôn thắng.

**Trước 1.17.0, default đó bị bỏ qua.** Việc tạo tài khoản đóng cứng 30 ngày,
nên một operator chọn 90 — hay toàn bộ lịch sử — vẫn nhận được một tài khoản
sync 30 ngày, không có gì trong log và màn hình Settings vẫn hiện đúng con số
họ đã chọn. Nếu bạn từng đặt trường đó trên một bản cũ và thắc mắc vì sao
không có gì thay đổi, đó là lý do.

**Đổi default không dịch chuyển các tài khoản đã có.** Nó chỉ áp dụng cho tài
khoản tạo sau khi đổi. Một hộp thư đã tồn tại giữ nguyên con số trên dòng của
riêng nó, có chủ ý: một cửa sổ bạn đã chọn cho một tài khoản không nên bị ghi
đè chỉ vì instance default đổi sau đó. Muốn đổi một tài khoản, hãy sửa chính
tài khoản đó.

## Xoá một tài khoản

**Chỉ owner**, và nó làm một việc quan trọng hơn cả xoá dòng: nội dung thư đã
cache của tài khoản bị đánh dấu để dọn trong cùng một transaction (xem [Cache
nội dung thư](Feature-Message-body-cache-vi)), nên một hộp thư đã xoá không
tiếp tục tính vào thanh đo storage mãi mãi. Việc này chỉ xoá bản sao cục bộ
của SkimMail — chính mail vẫn nguyên vẹn ở phía provider, và thêm lại đúng
tài khoản đó sẽ sync lại mọi thứ từ IMAP, header và tất cả, từ đầu.

## Sắp xếp lại

Thứ tự tài khoản hiển thị (cả ở danh sách hợp nhất lẫn view theo từng tài
khoản) là một `sort_order` đã lưu, đổi bằng kéo-thả và lưu bằng một lệnh gọi
— nó thuần tuý là một sở thích hiển thị và không ảnh hưởng tới sync hay
egress.

## Giới hạn

| | |
|---|---|
| Có từ | 0.1.0 (IMAP), OAuth thêm cùng chu kỳ phát hành |
| Vai | viewer xem được danh sách; operator thêm/sửa/sync/reauth/test; owner xoá |
| Giới hạn theo gói | Community 10 · Sponsor 25 · Pro không giới hạn — xem [Plan và license](Feature-License-vi) |
| Đếm theo | instance, không theo user |
| Provider | mọi server IMAP; Gmail và Outlook qua ứng dụng OAuth của chính operator |

## Nó không làm gì

- **Không có ứng dụng OAuth dùng chung/mặc định nào.** Nút connect Gmail và
  Outlook vẫn tắt cho tới khi operator tự đăng ký app của mình với provider
  — đây là một bước setup thật, không phải tính năng thiếu.
- **Xác thực khi thêm tài khoản chỉ kiểm khả năng truy cập, không kiểm khả
  năng gửi.** SkimMail quay số vào server và liệt kê mailbox; nó không bao
  giờ gửi một thư thử, vì SkimMail là trình đọc read-first.
- **Xoá một tài khoản không bao giờ chạm vào mail ở phía provider.** Nó chỉ
  xoá thứ SkimMail đã cache cục bộ.
- **Đổi sync depth không hồi tố theo nghĩa hoàn tác những gì một cửa sổ hẹp
  hơn đã bỏ qua** — nó chỉ đổi cửa sổ mà lượt sync tiếp theo dùng, tính từ
  đây trở đi.

## Xem thêm

- [Account groups](Feature-Groups-vi) — tổ chức tài khoản, và những cài đặt
  một group có thể truyền xuống thành viên của nó
- [Connections](Feature-Connections-vi) — egress theo từng tài khoản (proxy,
  WireGuard, relay) và điều gì xảy ra khi cái đã gán bị tắt hay bị xoá
- [Sync và Sync Health](Feature-Sync-health-vi) — tự động dừng, bảng trạng
  thái, và "Default sync depth" mà tài khoản mới bắt đầu từ đó
- [Plan và license](Feature-License-vi) — giới hạn tài khoản theo gói
  Community/Sponsor/Pro
- [Cấu hình](Configuration-vi) — các biến môi trường OAuth client và
  `BASE_URL`
- [Người dùng và phân quyền](Users-and-roles-vi) — viewer/operator/owner làm
  được gì ở đây

---

SkimMail · skimmail@base101.app · 2026-09-17 · commit `97c7846`
