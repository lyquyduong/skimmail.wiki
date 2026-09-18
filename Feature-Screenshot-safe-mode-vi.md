[English](Feature-Screenshot-safe-mode) · **Tiếng Việt** · [中文](Feature-Screenshot-safe-mode-zh)

# Chế độ an toàn khi chụp màn hình

Từ **1.12.0**, SkimMail có thể thay mọi danh tính trên màn hình bằng dữ liệu
giả trông như thật, để bạn chụp được giao diện mà không công bố thư của mình.
Nó **mặc định tắt**, là một preference theo từng thiết bị chứ không phải setting
của tài khoản, và nó không đổi gì trên server.

## Nó giải quyết chuyện gì

Chụp màn hình một trình đọc thư là một bài toán riêng tư không có lời giải thủ
công nào tử tế. Bôi mờ bằng tay thì sót đúng cái dòng vừa cuộn vào khung; tạo
một tài khoản demo thì được một hộp thư rỗng, đúng thứ bức ảnh mà không ai muốn
nhìn; còn soát bốn mươi dòng trước mỗi lần chụp là việc thực tế chẳng ai làm —
nhất là người đang đính một ảnh chụp vào một bug report cuối một buổi chiều tệ
hại.

Chế độ an toàn khi chụp màn hình xoá bỏ lựa chọn giữa "trông thật" và "an toàn"
bằng cách **thay thế chứ không che giấu**. Một bản tin vẫn đọc ra bản tin, một
biên nhận vẫn ra biên nhận; hình dáng của một hộp thư bận rộn còn nguyên, còn
nội dung của nó thì không.

## Bật nó lên

**Settings ▸ Appearance ▸ Chế độ an toàn khi chụp màn hình.** Một công tắc, có
hiệu lực ngay, không cần nạp lại trang.

Một badge ghi **AN TOÀN CHỤP MÀN HÌNH** nằm ở đỉnh cửa sổ suốt thời gian nó
bật, để bạn không thể bỏ quên nó rồi nhầm những tiêu đề bịa ra là thư thật của
mình. Có thể tắt badge trong 60 giây — đủ để chụp một tấm không dính nó — rồi
nó tự quay lại.

## Cái gì được thay thế

| Trên màn hình | Thành |
|---|---|
| Địa chỉ người gửi | `sender-NN@example.com`, ổn định theo từng địa chỉ |
| Tên hiển thị của người gửi | một cái tên trung tính trong danh sách cố định |
| Chữ cái trên avatar | chữ đầu của cái tên *đã được thay* |
| Tiêu đề | một tiêu đề thay thế khớp với bundle của dòng đó |
| Dòng xem trước | một đoạn xem trước thay thế khớp cùng bundle ấy |
| Địa chỉ account của chính bạn, ở sidebar và trong các dòng | `account-NN@example.com` |
| Tên tệp đính kèm, phần hiển thị | một phần tên trung tính, giữ nguyên đuôi file |

`example.com` được RFC 2606 dành riêng đúng cho mục đích này, nên không gì sinh
ra ở đây có thể trùng với một địa chỉ đang tồn tại.

**Từ 1.18.0, việc này còn che cả hover card của account ở sidebar** — popup
hiện ra khi bạn rê chuột vào một dòng account. Trước 1.18.0, chính dòng đó
được mask nhưng card thì không: rê vào một dòng đã mask vẫn in ra địa chỉ
thật, và in to hơn cả dòng đó từng hiện. Đã sửa cùng bản thêm dòng hiển thị
thời hạn OAuth token (tuỳ chọn) vào chính card đó (SKIMMAIL-202); xem
[Accounts (Tài khoản)](Feature-Accounts-vi#biết-trước-khi-nó-hỏng) để biết
card đó hiện gì.

Việc thay thế là **ổn định**: cùng một người gửi ánh xạ thành cùng một bí danh ở
mọi dòng và qua các lần nạp lại, và mỗi lá thư giữ nguyên tiêu đề thay thế của
nó. Nhờ vậy ảnh chụp một hộp thư bận rộn vẫn trông như một hộp thư, chứ không
phải một đám người lạ.

Tiêu đề và đoạn xem trước được khớp theo bundle của dòng — bản tin, giao dịch,
thông báo, hay thư thường — nên kết quả đọc ra như thư thật chứ không phải
nhiễu.

## Cái gì không được thay thế

Đây là phần cần đọc trước khi bấm nút chụp. Bốn thứ được giữ nguyên, có chủ
đích:

- **Tên group của bạn.**
- **Tag do chính rule của bạn gắn.**
- **Server keyword**, nếu bạn đang bật các chip đó.
- **Nội dung trong ô tìm kiếm.**

Đó là chữ của *bạn*, không phải của một người gửi. Bạn đổi tên hay xoá chúng
trong vài giây, còn duyệt tay bốn nghìn người gửi mới là việc chế độ này sinh ra
để tránh. Nếu một group đặt theo tên khách hàng, hãy đổi tên trước khi chụp.

Thêm hai thứ nữa, vì lý do khác:

- **Tệp đính kèm bạn tải về vẫn giữ tên thật**, vì việc thay thế chỉ ở phần
  hiển thị, và một tệp lưu xuống đĩa dưới cái tên bịa ra thì chính là chế độ này
  đang phá hỏng công việc thật thay vì bảo vệ một bức ảnh.
- **Mã một lần không được dò tìm khi chế độ này bật.** Bình thường SkimMail nêu
  ra một mã OTP mà nó thấy trong tiêu đề; ở đây nó không nhìn, nên không mã sống
  nào lọt vào ảnh. Bản thân chip "OTP" vẫn hiện, nên hộp thư giữ nguyên hình
  dáng.

## Thân thư

**Thân thư hoàn toàn không được render khi chế độ này bật.** Thay vào đó bạn
nhận một dòng thông báo ngắn và vài vạch xám giữ chỗ; phần đính kèm bên dưới vẫn
hiện, với tên đã được thay.

Không có chuyện che một phần thân thư, và đây là một sự từ chối có chủ đích chứ
không phải một tính năng còn dang dở. Thân thư là HTML tuỳ ý do người gửi soạn —
thread trích dẫn, chữ ký, số điện thoại, một địa chỉ nướng thẳng vào ảnh — và
mọi quy tắc che "phần riêng tư" của nó đều sẽ là một quy tắc đúng trong hầu hết
trường hợp. Một lời hứa chỉ đúng hầu hết thời gian không phải thứ chế độ này
sinh ra để làm.

Sự từ chối ấy áp cho khung đọc, cho Peek (<kbd>space</kbd>) và cho Focus mode
(<kbd>f</kbd>) như nhau.

## Vì sao nó theo từng thiết bị

Preference này nằm trong trình duyệt, cạnh lựa chọn theme của bạn. Nó **không**
gắn với tài khoản và **không đồng bộ**.

Đó là hình dáng đúng — việc bạn sắp chụp màn hình hay không là chuyện của bạn và
cái máy trước mặt, không phải chuyện của tài khoản — nhưng nó có một hệ quả đáng
nói thẳng: **bật nó trên laptop không bật nó trên điện thoại của bạn.** Nếu bạn
chụp từ một thiết bị thứ hai, hãy bật ở đó nữa. Một cửa sổ ẩn danh không ghi
được local storage thì chỉ giữ setting trong phiên đó.

Nó cũng không phải feature flag của bản phát hành, nên không lần nâng cấp nào tự
bật hay tắt nó thay bạn.

## Giới hạn

| | |
|---|---|
| Có từ | 1.12.0 |
| Mặc định | tắt |
| Phạm vi | một trình duyệt trên một thiết bị |
| Số bí danh người gửi khác nhau | 48 |
| Số tên hiển thị khác nhau | 16 |
| Số tên tệp thay thế | 8 |
| Ngôn ngữ của dữ liệu thay thế | chỉ tiếng Anh |

- **Kho dữ liệu thay thế không được dịch**, bất kể giao diện đang ở ngôn ngữ
  nào. Nó là đạo cụ sân khấu cho một bức ảnh chứ không phải nội dung sản phẩm,
  và một kho thì chỉ có một thứ phải giữ an toàn thay vì ba.
- **Với hơn 48 người gửi trên màn hình, sẽ có hai người dùng chung một bí
  danh.** Đó là va chạm về mặt thẩm mỹ, không phải rò rỉ — không gì về các địa
  chỉ thật khôi phục lại được từ đó.

## Những gì nó không làm

- **Nó không đổi và không gửi bất cứ thứ gì.** Không có gì được ghi vào
  database, không request nào rời trình duyệt vì nó, và tắt đi là giá trị thật
  hiện lại ngay. Mọi cú bấm vẫn tác động lên lá thư thật.
- **Nó không phải việc bôi xoá một tệp đã xuất ra.** Nó thay thứ được vẽ lên màn
  hình. Một ảnh chụp thì an toàn; một bản dump database, một file log hay một
  archive backup hoàn toàn không bị setting này đụng tới.
- **Nó không phải kiểm soát truy cập.** Ai chạm được vào giao diện thì tắt nó
  lại được. Muốn giữ thư khỏi người khác, xem
  [Người dùng và phân quyền](Users-and-roles-vi) và [Bảo mật](Security-vi).
- **Nó không giấu việc thư có tồn tại** — số đếm, ngày tháng, trạng thái chưa
  đọc và hình dáng chung của hộp thư vẫn hiện, mà đó chính là lý do bạn chụp tấm
  ảnh ngay từ đầu.

## Xem thêm

- [Bảo mật](Security-vi) — mô hình mối đe doạ mà cái này nằm bên trong
- [Người dùng và phân quyền](Users-and-roles-vi) — giữ thư khỏi người khác, chứ
  không phải khỏi một cái máy ảnh
- [Server keyword](Feature-Server-keywords-vi) — preference theo thiết bị còn
  lại được thêm ở 1.12.0, và cũng là một trong những thứ chế độ này không thay

---

SkimMail · skimmail@base101.app · 2026-09-18 · commit `f525934`
