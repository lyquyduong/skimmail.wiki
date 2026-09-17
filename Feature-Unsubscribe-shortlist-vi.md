[English](Feature-Unsubscribe-shortlist) · **Tiếng Việt** · [中文](Feature-Unsubscribe-shortlist-zh)

# Unsubscribe shortlist

Một danh sách ngắn, có xếp hạng, gồm những người gửi hàng loạt mà bạn cứ để thư
của họ không đọc — dựng hoàn toàn từ thư đã có sẵn trên server của bạn, không
gọi model, không cần API key, và không gửi request tới ai cho tới khi bạn bấm
một nút. Được dựng lại trên header `List-Unsubscribe` ở **1.15.0**.

## Nó giải quyết chuyện gì

Phần lớn tiếng ồn trong hộp thư đến từ một nhúm người gửi mà bạn từng đồng ý
nhận và từ đó không mở nữa. Tìm ra họ bằng tay nghĩa là sắp xếp thư của chính
mình theo một con số mà bạn không nhìn thấy. Màn hình này tính đúng con số đó —
tỷ lệ thư của một người gửi mà bạn để không đọc — rồi cho bạn xem hai mươi cái
tệ nhất.

Nó cũng rất cẩn thận về việc *những* người gửi nào được đề xuất cắt. Tới 1.14.0,
việc chọn lọc dùng bundle `newsletter` của chính SkimMail, vốn được gán theo
từng thư từ từ khoá: đo trên một cơ sở dữ liệu thật, một người gửi rải 6 thư vào
`newsletter` và 63 thư vào `primary`, nên shortlist trả về đúng một dòng trong
khi bốn ứng viên rõ rành rành nằm chỗ khác. Bỏ hẳn bộ lọc còn tệ hơn — danh sách
không lọc đứng đầu là 451 thư từ `no-reply@accounts.google.com`, và đề nghị bạn
huỷ đăng ký thư bảo mật tài khoản là gây hại chứ không phải bỏ sót.
`List-Unsubscribe` là tuyên bố ở mức RFC của chính người gửi rằng thư này là thư
hàng loạt, và đó chính là lằn ranh mà cả hai cách làm trước đều đang mò tìm.

## Nó nằm ở đâu

Hai lối vào, cả hai đều trong ứng dụng chính:

- **Command palette** — bấm <kbd>⌘K</kbd> rồi gõ `unsubscribe` (hoặc
  `newsletter`, `bulk`, `cleanup`).
- **Bộ lọc bundle Newsletters** — khi shortlist không rỗng, một chip hiện lên
  cạnh hàng bộ lọc: *"N senders worth cutting · M unread"*. Nó nói *senders*,
  không phải *these senders*: từ 1.15.0 shortlist chọn theo header chứ không
  theo bundle, nên những người gửi nó nêu tên không nhất thiết là những người
  đang được lọc trên màn hình.

Đọc shortlist là mức **viewer**. Cả hai hành động của nó — unsubscribe và mute —
là mức **operator**.

Tính năng này **không nằm sau feature flag nào**. Nó nằm sau flag AI suốt mười
một bản phát hành vì mã của nó tình cờ được xếp chung file với các tính năng AI,
chứ không phải vì nó cần model; và chính sự vô hình đó là lý do duy nhất khiến
một tính năng đang chạy tốt không ai dùng.

## Một người gửi vào danh sách bằng cách nào

Một người gửi đủ điều kiện khi, trên các tài khoản **bạn** sở hữu:

- ít nhất một thư của họ mang **header `List-Unsubscribe` không rỗng**;
- họ đã gửi **từ 3 thư trở lên**; và
- **từ 2 thư trở lên** chưa đọc;
- và bạn **chưa mute** họ.

Người gửi được gom theo địa chỉ viết thường, xếp hạng theo số thư chưa đọc rồi
tới tổng số, và danh sách giới hạn ở **20**. Mỗi dòng hiện địa chỉ, `N unread of
M`, và một thanh vẽ tỷ lệ chưa đọc — vốn là toàn bộ lý lẽ cho việc cắt người gửi
đó, được vẽ ra thay vì để bạn tự suy.

**Trước 1.17.0, việc gom nhóm so sánh nhầm chuỗi.** Câu truy vấn gom theo toàn
bộ dòng `From`, chứ không phải địa chỉ bên trong nó, nên một người gửi từng đổi
tên hiển thị — *Weekly Digest*, rồi *Shop Weekly*, rồi *Shop Weekly Deals* — bị
đếm thành ba người gửi riêng biệt, nhỏ hơn, thay vì một. Trên một hộp thư thật
đo được khi sửa lỗi này, một domain đã vỡ thành mười chín nhóm trên 59 thư, mỗi
nhóm đều quá nhỏ để vượt mốc 3 thư. Đã sửa ở 1.17.0 (SKIMMAIL-189): việc gom
nhóm giờ dựa trên địa chỉ, thứ không đổi theo tên hiển thị.

Header `List-Unsubscribe` được đọc **trong lúc sync**, từ 1.15.0 trở đi. Thư
được cache bởi phiên bản cũ không mang tín hiệu này cho tới khi một lần sync gặp
lại nó, còn thư cũ hơn cửa sổ sync của tài khoản thì không bao giờ. Đó là lý do
một danh sách rỗng không chứng minh hộp thư của bạn sạch, và là lý do màn hình
nói rõ nó đang ở trường hợp nào.

Còn một trường hợp thứ ba, được đóng lại ở **1.16.1**: một dòng mà thư của nó
đã biến mất khỏi server cũng không bao giờ được liệt kê lại, nên trước đây nó
cứ nằm đây, trông y hệt thư mà sync đơn giản là chưa kịp xem xét. Từ 1.16.1,
[sync](Feature-Sync-health-vi#xoá-thư-mà-server-không-còn-giữ-nữa) tự xoá dòng
đó ở lượt chạy kế tiếp của nó, và nó biến khỏi số đếm của màn hình này theo —
không phải vì bạn đã unsubscribe hay mute gì cả.

## Hai hành động, và vì sao chúng không giống nhau

Chúng nằm cạnh nhau với trọng lượng ngang nhau, và sự khác biệt giữa chúng là
điều quan trọng nhất trên trang này.

**Unsubscribe** yêu cầu server mở lá thư mới nhất của người gửi đó, đọc header
`List-Unsubscribe` và `List-Unsubscribe-Post` **trực tiếp** từ nhà cung cấp mail
của bạn, rồi hành động theo đó. Bốn kết cục, cộng thêm một thất bại:

| Kết quả | Chuyện gì đã xảy ra |
|---|---|
| **Đã huỷ đăng ký** | người gửi hỗ trợ one-click theo RFC 8058 và đã chấp nhận một `POST` |
| **Đã mở trang của người gửi** | có link `https` nhưng không one-click; nó mở trong tab mới để bạn hoàn tất |
| **Đã mở một email huỷ đăng ký** | chỉ có `mailto:`; thư nháp được mở để bạn gửi |
| **Không có lựa chọn huỷ đăng ký** | thư không có header dùng được — mute là cách duy nhất để dừng nó |
| **Yêu cầu thất bại** | không có gì được gửi đi; bạn có thể mute thay thế |

**Mute** ghi một cờ cục bộ lên người gửi. Không có gì rời khỏi server của bạn,
nó có hiệu lực ngay, và thư của người gửi đó thôi xuất hiện trong các danh sách
inbox.

**Trước 1.17.0, cả hai nửa sau đây đều không hoạt động một khi `From` của người
gửi mang tên hiển thị — tức là gần như mọi người gửi.** Việc kiểm tra "đã mute
chưa", và việc tra cứu URL huỷ đăng ký đã cache, đều so sánh địa chỉ trên bản
ghi người gửi với *toàn bộ* dòng `From`, nên không bao giờ khớp được. Một người
gửi bạn đã mute vẫn cứ được đề xuất lại mỗi lần bạn mở lại màn hình này, và một
URL SkimMail đã tìm thấy và cache cho một người gửi thì không bao giờ tìm lại
được nữa. Cả hai đã được sửa ở 1.17.0 (SKIMMAIL-189).

**Huỷ đăng ký là nói cho người gửi biết địa chỉ của bạn còn sống và có người
đọc.** Với một newsletter đàng hoàng thì điều đó ổn và là kết cục sạch sẽ hơn.
Với một người gửi kiểu spam thì đó là một xác nhận bạn không rút lại được, và
**mute mới là lựa chọn đúng** — modal có nói điều này ngay phía trên danh sách.

Một chi tiết đáng nắm cho ai định tuyến tài khoản qua proxy: việc đọc header
dùng **kết nối của chính tài khoản đó**, nên nó đi qua egress của tài khoản.
Nhưng cú `POST` one-click theo sau được server gửi **từ địa chỉ của chính nó**,
qua một client được gia cố chống SSRF (từ chối các địa chỉ private, loopback,
link-local và cloud-metadata) — nó **không** đi qua egress của tài khoản. Xem
[Connections và egress theo từng tài khoản](Feature-Connections-vi).

Mỗi khi một URL huỷ đăng ký được tìm thấy, nó được **cache lên bản ghi người
gửi** để có lịch sử những gì bạn đã hành động. Cache đó chỉ được ghi *sau* một
lần tra cứu thành công, nên nó là lịch sử chứ không bao giờ là năng lực: một
người gửi bạn chưa từng huỷ đăng ký thì ô đó rỗng, và không nút nào bị chặn vì
nó.

## Khi danh sách rỗng

Danh sách rỗng là trạng thái **chính** của màn hình này, và có bốn lý do khác
nhau dẫn tới nó. Chúng không thay thế cho nhau được, và tới trước 1.15.0 thì tất
cả — cộng cả một request lỗi — đều in ra đúng một dòng vui vẻ chúc mừng bạn.

| Nó nói gì | Nghĩa là | Làm gì |
|---|---|---|
| **Chưa sync gì cả** | trên máy này chưa có thư nào | thêm một tài khoản và sync |
| **N bulk sender, chưa ai đáng cắt** | có thư hàng loạt; chưa ai vượt mốc 3 thư / 2 chưa đọc | không cần làm gì — đây là một câu trả lời thật |
| **Chưa lá thư nào của bạn được kiểm tra** | thư đã lưu, nhưng chưa lần sync nào đọc header `List-Unsubscribe` từ nó | sync lại; thư nằm trong cửa sổ sẽ nhận được tín hiệu |
| **Đã kiểm N thư, và không có thư hàng loạt nào** | SkimMail đã nhìn và không người gửi nào có lựa chọn huỷ đăng ký | không cần làm gì; lưu ý nó chỉ tính thư gần đây |

Còn một trạng thái thứ năm, tách riêng: **Không tải được shortlist.** Nó là một
màn hình riêng có nút thử lại, và nó nói thẳng rằng không có gì bị thay đổi và
không có gì được gửi tới người gửi nào — vì danh sách này dựng từ thư đã lưu sẵn
ở đây và không bao giờ liên lạc với nhà cung cấp của bạn chỉ để được vẽ ra.

## Giới hạn

| | |
|---|---|
| Có từ | 1.15.0 ở dạng này (bản thân màn hình thì cũ hơn) |
| Vai trò | viewer để đọc · operator để unsubscribe hoặc mute |
| Số dòng | tối đa 20 |
| Mốc | 3 thư, 2 trong số đó chưa đọc |
| Phạm vi | các tài khoản bạn sở hữu |
| Xếp hạng | nhiều thư chưa đọc nhất trước, rồi tới tổng nhiều nhất |

- **Người gửi đã mute bị loại khỏi danh sách nhưng vẫn được đếm là bulk sender.**
  Con số "N bulk sender" trả lời câu hỏi *ở đây có thư hàng loạt hay không*, và
  một người gửi bạn đã mute là thư hàng loạt bạn đã xử lý rồi.
- **Việc mute từ màn hình này chỉ thực sự loại bỏ được người gửi kể từ 1.17.0.**
  Trước đó, phép kiểm tra loại trừ không thể khớp với một người gửi có tên hiển
  thị, nên người gửi đã mute vẫn cứ hiện lại ở đây dù việc mute đã có hiệu lực ở
  mọi nơi khác.
- **Thư nằm ngoài cửa sổ sync của tài khoản là vô hình với tính năng này**, theo
  cả hai hướng: nó không được đếm và header của nó không bao giờ được đọc.
- **Số đếm của một người gửi có thể giảm vì sync đã đối chiếu và xoá một dòng
  đã mất, không phải vì bạn vừa hành động.** Từ 1.16.1, thư đã bị xoá trên một
  client khác biến khỏi cache ở lượt sync kế tiếp — xem
  [Xoá thư mà server không còn giữ nữa](Feature-Sync-health-vi#xoá-thư-mà-server-không-còn-giữ-nữa)
  — và con số trên màn hình này giảm theo.
- **Danh sách không tự làm mới khi đang mở.** Mở lại thì nó tính lại.
- **Một dòng vừa bị mute biến khỏi danh sách trên màn hình** ngay khi bạn mute;
  con số nền thay đổi ở lần mở sau.

## Nó không làm gì

- **Nó không tự động huỷ đăng ký, và không huỷ hàng loạt.** Mỗi dòng là một cú
  bấm có chủ ý, và hai trong bốn kết cục kết thúc trong trình duyệt của bạn chứ
  không phải trên server.
- **Nó không dùng AI.** Không model, không key, không nhà cung cấp. Nó là một
  truy vấn cơ sở dữ liệu trên những header bạn đã có.
- **Nó không xoá gì cả.** Huỷ đăng ký không gỡ những thư bạn đã nhận, và mute
  cũng vậy — xem [Người gửi mute và VIP](Feature-Muted-and-VIP-senders-vi) để
  biết cách gỡ mute.
- **Nó không kiểm chứng rằng việc huỷ đăng ký đã có tác dụng.** Một POST
  one-click trả về 2xx được báo là đã được chấp nhận; còn người gửi có tôn trọng
  nó hay không là chuyện giữa bạn và họ.
- **Nó không đoán.** Một người gửi không có header `List-Unsubscribe` sẽ không
  bao giờ xuất hiện ở đây, dù họ có gửi bao nhiêu thư chưa đọc đi nữa.

## Xem thêm

- [Người gửi mute và VIP](Feature-Muted-and-VIP-senders-vi) — mute làm gì, và gỡ
  nó ở đâu
- [Connections và egress theo từng tài khoản](Feature-Connections-vi) — request
  nào dùng egress của tài khoản và request nào không
- [Sync và Sync Health](Feature-Sync-health-vi) — lần sync đọc header, và cửa sổ
  giới hạn nó
- [Câu hỏi thường gặp](FAQ-vi) — các câu trả lời ngắn hơn về newsletter và bundle

---

SkimMail · skimmail@base101.app · 2026-09-17 · commit `97c7846`
