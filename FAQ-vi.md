[English](FAQ) · **Tiếng Việt** · [中文](FAQ-zh)

# Câu hỏi thường gặp

Những câu dự án này thực sự nhận được, trả lời từ mã nguồn chứ không từ chuyện
nó *nên* hoạt động thế nào. Chỗ nào câu trả lời trung thực là "nó không làm
việc đó", thì đó chính là câu trả lời.

## SkimMail gửi thư được không?

**Không, và đó chính là chủ đích.** SkimMail đọc thư. Nó không gửi, và không có
đường SMTP đi ra nào cả.

Đây là một ranh giới cố ý, không phải tính năng còn thiếu. Ngay khi một sản
phẩm gửi thư, nó thừa hưởng cả mảng deliverability — SPF, DKIM, DMARC, uy tín
IP, blocklist — một công việc toàn thời gian và vuông góc với việc đọc thư cho
tốt. Mỗi giờ không tiêu vào deliverability là một giờ tiêu vào hộp thư.

## Vì sao ảnh không hiện, và đổi thế nào?

Mặc định ảnh từ xa bị giữ lại, vì tải một ảnh là báo cho người gửi biết thư đã
được mở, lúc nào, và đại khái từ đâu. Đó đúng là cơ chế của một tracking pixel.

Bạn đổi được theo từng thư (**Hiện ảnh**), theo người gửi (**Luôn hiện** /
**Không bao giờ**), hoặc cho cả instance. Chi tiết ở
[Ảnh từ xa trong thư](Feature-Remote-images-vi).

Khi ảnh được hiện, **máy chủ tải chúng, không phải trình duyệt của bạn** — và
tải qua đúng đường mạng mà tài khoản đó dùng cho thư. Máy chủ người gửi thấy
instance của bạn, không thấy bạn.

## Bấm Hiện ảnh rồi mà ảnh vẫn vỡ

Thường là do định dạng. SkimMail xác định một ảnh là gì bằng cách **đọc chính
các byte**, không tin `Content-Type` của người gửi, và chỉ phục vụ các định dạng
raster phổ biến.

- **SVG bị từ chối có chủ đích.** Nó là tài liệu, không phải ảnh: một SVG có thể
  mang `<script>`, mà phục vụ từ chính origin của SkimMail thì đó là script chạy
  trong phiên của bạn.
- **AVIF bị từ chối** vì bộ sniff của Go không nhận ra nó. Chấp nhận nó đồng
  nghĩa với tin vào nhãn của người gửi — đúng thứ duy nhất thiết kế này không
  làm.

Nguyên nhân khác: máy chủ người gửi sập hoặc từ chối, ảnh lớn hơn 5 MB, hoặc
địa chỉ phân giải về mạng nội bộ (bị từ chối vì SSRF).

## Tôi xoá một tài khoản mà số dung lượng không giảm

Với **S3**, đó là đúng như thiết kế. Lượt dọn một-lần chỉ **đếm** những đối
tượng nó không nhận diện được rồi dừng, vì bucket đó có thể đang chứa cả archive
sao lưu của bạn. Nó sẽ không xoá thứ nó không chắc. Xem mục *Cache tự làm gì*
trong [Vận hành](Operations-vi) để biết lệnh dọn.

Với lưu trữ **trên đĩa** thì số phải giảm. Nếu chưa, có thể lượt hoà giải chưa
chạy — nó chạy một lần, lúc khởi động.

Cũng lưu ý: chỉ lưu trữ trên đĩa mới được tính vào thanh dung lượng của bản
Community — thanh đó đo `DATA_DIR`, còn blob trên S3 không nằm trong đó.

## `go version -m` báo `vcs.modified=true`. Binary của tôi bị can thiệp à?

Không. Nó nghĩa là cây mã nguồn có thay đổi chưa commit lúc binary được biên
dịch — thực tế là script phát hành build lại và nhúng lại giao diện web trong
lúc compiler đang chạy. `vcs.revision` vẫn khớp tag phát hành, và artifact vẫn
được ký.

Chuyện này đã xảy ra ở vài bản và được **ghi nhận trên từng trang phát hành**
thay vì lặng lẽ sửa bằng cách cắt lại tag — vì cắt lại sẽ đưa byte khác cho
những người đã tải bản cũ. Nguyên nhân nay đã bị chặn ngay trong script phát
hành.

## SkimMail có tính năng AI không?

Có mã cho tóm tắt, phân loại và trích xuất hành động, và nó **đang tắt trong
bản phát hành**. Không có màn hình AI nào chạm tới được, và không có gì rời
instance của bạn đi tới một nhà cung cấp mô hình.

Nếu điều đó thay đổi thì sẽ là một bản phát hành có chủ đích kèm bước xin đồng ý
riêng, vì gửi nội dung thư cho bên thứ ba là một sản phẩm khác với thứ bạn đã
cài.

## MySQL có được hỗ trợ không?

**Thử nghiệm.** SQLite là mặc định, còn Postgres là đích "cơ sở dữ liệu nghiêm
túc" được khuyến nghị. MySQL build được và schema có sẵn, nhưng tìm kiếm toàn
văn hoạt động khác đi và nó được dùng thật ít hơn nhiều. Wizard cài đặt gắn nhãn
thử nghiệm cho nó chính vì vậy.

## Dữ liệu của tôi ở đâu, và gỡ cài đặt thì sao?

Một thư mục — với gói apt là `/var/lib/skimmail`. **Cả `apt remove` lẫn
`apt purge` đều không xoá nó.** Hầu hết mọi người tưởng `purge` sẽ xoá, nhưng
không: không có script gỡ bỏ nào, nên không có gì tự động xoá thư của bạn. Xoá
là một lệnh `rm -rf` thủ công.

Cũng thư mục đó chứa `master.key`, thiếu nó thì cơ sở dữ liệu hoàn toàn không
đọc được. Sao lưu cả hai cùng nhau, hoặc không sao lưu gì. Xem
[Vận hành](Operations-vi).

## Hai người dùng chung một instance được không?

Được, từ 1.10.0, với `AUTH_MODE=users`. Tài khoản, nhóm, thư và tuỳ chọn người
gửi của mỗi người là của riêng họ, và có ba vai trò — owner, operator, viewer.
Trước 1.10.0 chế độ đó chỉ tồn tại trên danh nghĩa: người thứ hai đọc được mọi
hộp thư trên instance.

**Hãy dùng 1.13.0 trước khi cho ai đó dùng chung.** Từ 1.10.0 đến 1.12.0 có mười
một thao tác chặn theo vai trò mà không chặn theo chủ sở hữu — năm cái sửa ở
1.12.0, sáu cái ở 1.13.0, nặng nhất trong sáu cái sau là **tìm kiếm trả về tiêu
đề và người gửi của mọi tài khoản cho bất kỳ ai đăng nhập được**. Instance một
người dùng chưa bao giờ bị ảnh hưởng.

Số lượt đăng nhập là tài nguyên có giới hạn: Community 1, Sponsor 3, Pro không
giới hạn. Giới hạn chỉ chặn **tạo mới** và không bao giờ chặn đọc hay phục hồi —
instance vượt trần vẫn giữ nguyên mọi người đang có. Quản lý người dùng từ máy
chủ bằng `skimmail user`; xem [Người dùng và vai trò](Users-and-roles-vi).

## Sao không thấy tab Storage trong cài đặt?

Nó đang ẩn ở bản này, và ở 1.13.0 vẫn vậy. Phần chuyển blob engine và màn hình
migrate cơ sở dữ liệu nằm sau nó chưa xong, mà ship một màn hình làm dở đụng tới
**nơi thư của bạn được lưu** thì tệ hơn là không ship gì.

Trước đây việc đó còn kéo theo một hệ quả thứ hai: panel cache nội dung thư nằm
trong tab ấy, nên không ai mở được. **Từ 1.11.1 nó ở Settings ▸ Security** —
mức sử dụng, giới hạn dung lượng, thời gian giữ và lệnh purge thủ công — vì việc
bao nhiêu thư của bạn nằm trên cái đĩa này, và nằm bao lâu, là câu hỏi về lưu
giữ dữ liệu chứ không phải về storage engine. Xem
[Cache nội dung thư](Feature-Message-body-cache-vi).

## Tôi chụp màn hình SkimMail mà không lộ thư được không?

Được, từ 1.12.0: **Settings ▸ Appearance ▸ Chế độ an toàn khi chụp màn hình**
thay mọi địa chỉ, tên, tiêu đề, đoạn xem trước và tên tệp đính kèm bằng dữ liệu
giả trông như thật, và ngừng render thân thư hoàn toàn. Nó mặc định tắt và đặt
theo từng trình duyệt, không theo tài khoản. Hãy đọc
[Chế độ an toàn khi chụp màn hình](Feature-Screenshot-safe-mode-vi) trước khi
dựa vào nó — đáng chú ý là nó cố tình **không** che tên group, tag từ rule của
bạn, hay ô tìm kiếm.

## Sao tag tôi đặt trong Thunderbird không hiện ra?

Chúng hiện được, từ 1.12.0 — hãy bật **Settings ▸ Appearance ▸ Hiện keyword từ
máy chủ**. Nó mặc định tắt và chỉ đọc.

Nếu bạn đã bật mà vẫn không thấy gì, lý do nhiều khả năng là Gmail: nó phơi
label ra dưới dạng thư mục IMAP và không báo keyword nào cả, nên chẳng có gì để
hiện. Tính năng này dành cho Dovecot, Cyrus, Mailcow và tương tự. Xem
[Server keyword](Feature-Server-keywords-vi).

## Xem lại những thư đã gắn sao ở đâu?

**Sidebar ▸ Đã gắn sao**, từ 1.13.0. Nó liệt kê mọi thư đã gắn sao trên tất cả
tài khoản của bạn. Trước đó ngôi sao chỉ ghi được mà không đọc lại được: bạn đặt
được nó và SkimMail không có chỗ nào hiện lại. Xem
[Đã gắn sao](Feature-Starred-vi).

## Lỡ mute nhầm một người gửi thì gỡ thế nào?

**Settings ▸ Security**, từ 1.13.0 — mọi người gửi bạn đã mute hoặc đánh VIP đều
nằm ở đó kèm nút gỡ. Panel bị ẩn khi danh sách rỗng. Lưu ý: ở 1.13.0 tiêu đề và
các nút của panel hiện ra chuỗi khoá chưa dịch (`settings.sendersUnmute` và
tương tự); chúng vẫn chạy đúng. Xem
[Người gửi mute và VIP](Feature-Muted-and-VIP-senders-vi).

## Sao ở hộp thư hợp nhất tôi không chuyển được thư sang thư mục khác?

Chuyển được, nhưng bộ chọn thư mục liệt kê thư mục của tài khoản **đang chọn ở
sidebar**, mà trong danh sách hợp nhất thì đó chưa chắc là tài khoản của lá thư
đang mở. Hãy chọn tài khoản đó trước. Xem
[Chuyển vào thư mục](Feature-Move-to-folder-vi).

## `BLOB_ENCRYPT=1` là bật hay tắt?

**Bật.** Chỉ `false`, `0`, `no` và `off` mới tắt mã hoá nội dung thư đã cache;
mọi giá trị khác đều để nó bật, vì một setting mặc định bật thì phải hỏng về
phía an toàn.

Điều này **bị ngược ở 1.11.0**, nơi chỉ đúng chữ `true` mới được tính và `1`
lặng lẽ tắt nó đi. Đã sửa ở 1.11.1. Nếu đó đúng là instance của bạn, xem
[Xử lý sự cố](Troubleshooting-vi) để biết cách làm cho phần nội dung bị ảnh
hưởng được mã hoá lại.

---

**Tham khảo** — [Trang chủ](Home-vi) · [Khắc phục sự cố](Troubleshooting-vi) ·
[Vận hành](Operations-vi) · [Bảo mật](Security-vi)

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `37dc713`
