[English](Feature-Muted-and-VIP-senders) · **Tiếng Việt** · [中文](Feature-Muted-and-VIP-senders-zh)

# Người gửi mute và VIP

**Mute** một người gửi là giữ thư của họ khỏi các danh sách hộp thư đến của bạn,
không xoá gì và không đụng tới mail server. **VIP** đánh dấu một người liên hệ là
quan trọng. Cả hai là quyết định cố định về một *con người* chứ không phải về một
lá thư, và từ **1.13.0** cả hai thực sự là của bạn: chúng áp lên hộp thư của bạn
chứ không của ai khác, chúng được liệt kê trong Settings, và bạn rút lại được.

Ba thứ đổi ở 1.13.0, và thứ thứ ba là lý do hai thứ đầu có ý nghĩa:

- bạn mute được người gửi của cả một lượt chọn nhiều thư;
- người gửi bị mute và VIP được **liệt kê ở Settings ▸ Security**, mỗi dòng một
  nút gỡ;
- mute trở thành **theo từng user**. Trước 1.13.0, một người mute một newsletter
  là cả instance mất thư đó.

## Mute một người gửi

Mở một lá thư rồi bấm **Mute** trên thanh công cụ khung đọc. Thư của họ ngừng
xuất hiện trong các danh sách hộp thư đến của bạn kể từ lúc đó.

VIP là nút hình ngôi sao ngay bên cạnh.

## Mute hàng loạt

Chọn nhiều thư trong danh sách — rê chuột lên một dòng rồi bấm nút ✓ hiện ra ở
chỗ ngày tháng — rồi bấm **Tắt người gửi** trên thanh lựa chọn.

SkimMail **nêu tên các người gửi và hỏi trước**:

> Tắt 4 người gửi — a@x, b@y, c@z, d@w? Thư của họ sẽ không vào hộp thư nữa.
> Không xoá gì cả.

Câu xác nhận đó không phải phép lịch sự. Mute là thao tác hàng loạt duy nhất có
tác động lớn hơn cái bạn đang nhìn thấy: mười lá thư đã chọn của bốn người liên
hệ sẽ làm im lặng bốn người liên hệ, kể cả thư *tương lai* của họ. Mọi thao tác
hàng loạt khác chỉ làm đúng bằng số dòng bạn đã tick.

Mỗi lá thư được truy ngược về người gửi ở phía server, nên một lá thư bạn không
có quyền xem thì không dùng để mute ai được. Lá thư có `From` không đọc ra được
địa chỉ sẽ bị tính là thất bại và bỏ qua, chứ không mute một địa chỉ rỗng.

## Xem lại và gỡ

**Settings ▸ Security**, ngay dưới phần điều khiển ảnh từ xa, liệt kê mọi người
gửi bạn đã mute hoặc đánh VIP, mỗi dòng kèm nút **bỏ mute** / **bỏ VIP**.

Tới tận 1.13.0 mới có màn hình này. Mute từng là cánh cửa một chiều: API liệt kê
được danh sách người gửi của bạn mà giao diện chưa bao giờ gọi tới, nên dấu vết
duy nhất của một quyết định là việc có ít thư hơn.

Panel **bị ẩn khi danh sách rỗng** — nó xuất hiện lần đầu tiên bạn mute hoặc VIP
một ai đó, cũng chính là lần đầu tiên bạn có thể muốn rút lại.

> **Đã sửa ở 1.14.0.** Ở 1.13.0, tiêu đề panel và hai nút của nó hiện ra tên
> khoá nội bộ — `settings.sendersTitle`, `settings.sendersUnmute`,
> `settings.sendersUnvip` — thay vì nhãn đã dịch, ở cả ba ngôn ngữ giao diện;
> danh sách và hai nút thì vẫn chạy đúng suốt. Các bản dịch thiếu ở *cả ba* file
> ngôn ngữ, nên bài test so ba file với nhau vẫn xanh; 1.14.0 thêm chuỗi dịch và
> thêm một cổng kiểm tra thứ ba bắt được lớp lỗi này.

## Mute lọc chính xác thế nào

- Phép so là **so chuỗi con, không phân biệt hoa thường, trên header `From`**.
  Mute `news@example.com` sẽ ẩn mọi lá thư có người gửi chứa chuỗi đó.
- Nó áp lên **các danh sách hộp thư đến**: hộp thư hợp nhất, danh sách của một
  tài khoản, danh sách của một thư mục, số đếm bundle split-inbox và số đếm theo
  nhóm.
- Nó **không** áp lên [kết quả tìm kiếm](Feature-Search-vi), view
  [Đã gắn sao](Feature-Starred-vi), view Tạm ẩn, hay một luồng thư bạn mở trực
  tiếp. Thư bị mute là bị ẩn chứ không bị bỏ đi, và những bề mặt đó trả lời đúng
  câu hỏi bạn hỏi.
- **Không có gì bị xoá, và không có gì được gửi đi.** Thư vẫn đến, vẫn sync, vẫn
  nằm trong cache. Mail server của bạn không được báo gì và không có filter nào
  được tạo ở đó. Bỏ mute là mọi thứ vẫn còn nguyên.

## Theo từng user, từ 1.13.0

Trên instance nhiều người dùng trước 1.13.0, mute áp cho cả instance: bộ lọc hỏi
"người gửi này có bị mute không?" chứ chưa bao giờ hỏi "*ai* mute?". Một người
mute một newsletter là hộp thư của tất cả mọi người sạch bóng thư đó, và với
những người kia thì trông như thư đã ngừng đến.

Cùng lúc đó — và chính điều này che giấu điều kia — endpoint *đặt* cờ lại lưu nó
dưới id instance dành riêng chứ không dưới tên bạn, nên Settings không bao giờ
liệt kê lại được người gửi của bạn. Hai lỗi che nhau: lượt ghi đi vào nơi không
có lượt đọc nào tìm tới, còn bộ lọc lẽ ra phải trượt thì cũng bỏ qua quyền sở
hữu.

Cả hai đã sửa ở 1.13.0. Xem [Người dùng và phân quyền](Users-and-roles-vi) cho
phần còn lại của những sửa chữa theo user ở bản này.

### Nâng cấp làm gì với các mute hiện có

Có một migration chạy đúng một lần, ở lần khởi động đầu tiên của 1.13.0. Nó
**nhận nuôi mọi người gửi bị mute hoặc VIP mà không có chủ** và giao cho user
đầu tiên trên instance.

- **Bản cài một người dùng — tức mặc định — thì đó chính là bạn.** Các mute vẫn
  chạy và bạn không phải đặt lại. Không có bước này thì chúng sẽ không khớp với
  ai cả, và 1.13.0 trông như vừa bỏ mute tất cả.
- **Bản cài nhiều người dùng: chủ sở hữu gốc chưa bao giờ được ghi lại và không
  khôi phục được.** Tất cả rơi vào user đầu tiên. Nếu danh sách ở Settings ▸
  Security có những người gửi bạn không nhận ra thì đó là lý do — gỡ chúng ngay
  tại đó. Nhận nuôi là quyết định bạn hoàn tác được từ giao diện; xoá đi những
  cờ người ta cố ý đặt thì không.

Có một trường hợp migration này thất bại và server không khởi động được. Nó được
mô tả kèm đúng thông báo lỗi và cách xử lý ở
[Xử lý sự cố](Troubleshooting-vi).

## Giới hạn

| | |
|---|---|
| Có từ | mute/VIP có từ lâu; theo từng user, mute hàng loạt và danh sách là 1.13.0 |
| Vai trò cần để thay đổi | `operator` hoặc `owner` |
| Vai trò cần để xem danh sách | `viewer` |
| Cách so khớp | chuỗi con của header `From`, không phân biệt hoa thường |
| Đồng bộ giữa các user | không — danh sách của mỗi người là của riêng họ |

- **`viewer` xem được danh sách của mình nhưng không đổi được.** Nút bỏ mute và
  bỏ VIP gọi một route mức `operator` nên sẽ thất bại với viewer.
- **Không có wildcard, và không mute được cả một domain.** Mỗi lần một địa chỉ.
- **Danh sách hiện địa chỉ, không hiện tên hiển thị.**
- **VIP chỉ ghi nhận sự việc, không làm gì thêm.** Ở 1.13.0 không có gì đọc nó:
  nó không đổi thứ tự sắp xếp, không đổi hành vi thông báo, không đổi rule và
  không đổi khung đọc. Mute mới là nửa thay đổi những gì bạn nhìn thấy.

## Nó không làm gì

- **Nó không unsubscribe hộ bạn.** Mute ẩn những lá thư vẫn tiếp tục đến; nút
  unsubscribe một chạm trong khung đọc mới là thứ yêu cầu người gửi dừng lại.
- **Nó không tạo filter phía server**, nên ứng dụng mail trên điện thoại của bạn
  vẫn hiện đủ.
- **Nó không giấu người gửi khỏi tìm kiếm.** Có chủ đích — bạn đã đi tìm nó mà.
- **Nó không phải block list.** SkimMail không gửi thư và không có cách nào từ
  chối nhận thư.

## Xem thêm

- [Người dùng và phân quyền](Users-and-roles-vi) — những sửa chữa theo user mà
  1.13.0 mang lại
- [Tìm kiếm](Feature-Search-vi) — một trong những nơi mute không áp dụng
- [Ảnh từ xa trong thư](Feature-Remote-images-vi) — quyết định cố định còn lại
  theo người gửi, lưu chung một bảng nhưng liệt kê riêng

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `37dc713`
