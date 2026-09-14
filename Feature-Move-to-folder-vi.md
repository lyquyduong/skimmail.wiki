[English](Feature-Move-to-folder) · **Tiếng Việt** · [中文](Feature-Move-to-folder-zh)

# Chuyển vào thư mục

Từ **1.13.0**, khung đọc có thể xếp một lá thư vào bất kỳ thư mục nào khác của
tài khoản đó, với đúng cơ chế hoàn tác năm phút như Archive.

## Nó giải quyết chuyện gì

Trong SkimMail, Archive, Delete và Move là cùng một cơ chế: cả ba đều chuyển lá
thư trên mail server rồi bỏ dòng cache. Hai trong ba cái có nút. Cái thứ ba —
cái mà *bạn* chọn đích đến — có endpoint, và không có nút nào cả, trong một sản
phẩm mà sidebar vốn đã liệt kê sẵn thư mục của bạn.

## Cách dùng

Mở một lá thư, rồi bấm nút **Chuyển vào thư mục** trên thanh công cụ nổi ở đáy
khung đọc, nằm giữa *Archive* và *Snooze*. Một danh sách ngắn các thư mục của
tài khoản đó hiện ra; chọn một cái. Bấm ra ngoài để đóng.

Lá thư biến khỏi danh sách ngay lập tức và một toast báo **Đã chuyển vào
&lt;thư mục&gt;** kèm nút **Hoàn tác**.

## Nó hoạt động thế nào

- **Việc chuyển diễn ra trên mail server của bạn**, bằng lệnh move của IMAP —
  không phải gắn nhãn cục bộ. Các trình mail khác cũng thấy.
- **Bản cache bị bỏ** ngay khi server chấp nhận lệnh chuyển, và bản cache nội
  dung thư cũng vậy: một lệnh move phía server cấp cho lá thư một UID mới ở thư
  mục đích, nên khoá cache cũ không bao giờ đọc lại được nữa. Lá thư xuất hiện
  lại, ở thư mục mới, sau lần sync kế tiếp của thư mục đó.
- **Hoàn tác là thật.** Nó chuyển lá thư về đúng thư mục cũ, dùng chung undo log
  với Archive và Delete. Nó có hiệu lực **năm phút**; sau đó token bị từ chối và
  bạn phải tự chuyển thư về.
- **Nếu server từ chối, không có gì thay đổi.** Dòng cache chỉ bị xoá sau khi
  mail server đã chấp nhận, nên một lệnh chuyển thất bại để lá thư nguyên chỗ
  cũ; danh sách tải lại và nó quay về.

## Giới hạn

| | |
|---|---|
| Có từ | 1.13.0 |
| Vai trò cần có | `operator` hoặc `owner` |
| Đích được liệt kê | thư mục của tài khoản **đang chọn**, trừ thư mục bạn đang đọc |
| Cửa sổ hoàn tác | 5 phút |
| Chuyển hàng loạt | không có |

- **Nút bị ẩn khi không có chỗ nào để chuyển tới** — tài khoản không có thư mục
  nào ngoài thư mục đang mở thì không hiện nút Chuyển, vì một bộ chọn rỗng còn
  tệ hơn là không có nút.
- **Danh sách thư mục thuộc về tài khoản đang chọn ở sidebar**, chưa chắc là của
  lá thư bạn đang đọc. Ở hộp thư hợp nhất — hoặc ở
  [Đã gắn sao](Feature-Starred-vi) — bạn có thể đang đọc thư của một tài khoản
  *khác* với tài khoản đang chọn, mà bộ chọn vẫn liệt kê thư mục của tài khoản
  đang chọn. Nếu bạn chọn một thư mục không tồn tại trong tài khoản của lá thư,
  lệnh chuyển thất bại, lá thư nằm nguyên chỗ cũ và danh sách tải lại. **Hãy
  chọn tài khoản của lá thư ở sidebar trước** thì danh sách sẽ đúng.
- **Chuyển vào chính thư mục lá thư đang nằm là bị từ chối.** Đích đó không có
  trong bộ chọn, và API cũng từ chối.
- **Không có chuyển hàng loạt.** Chọn nhiều thư thì lưu trữ, xoá, đánh dấu đã
  đọc và mute người gửi được; chuyển thư ở bản này là từng lá một.
- **`viewer` không chuyển được thư.** Route này ở mức `operator`, giống mọi thao
  tác khác có ghi lên mail server của bạn. Xem
  [Người dùng và phân quyền](Users-and-roles-vi).

## Nó không làm gì

- **Nó không tạo thư mục.** Chỉ những thư mục mail server đã báo cáo mới được
  liệt kê, và SkimMail không bao giờ tạo hộ bạn.
- **Nó không sao chép.** Lá thư rời thư mục nguồn; không có tuỳ chọn "giữ lại
  một bản ở đây".
- **Nó không phải một rule.** Chuyển một lá thư không dạy SkimMail điều gì về lá
  tiếp theo của cùng người gửi. Muốn hành vi cố định thì dùng màn hình Rules.
- **Nó không giữ nguyên UID của lá thư**, nên một lệnh chuyển đã hoàn tác có thể
  quay về với UID khác trên những server không bảo toàn UID. Lần sync kế tiếp sẽ
  đối chiếu lại theo đúng những gì server đang giữ.

## Xem thêm

- [Đã gắn sao](Feature-Starred-vi) — phần bổ sung còn lại cho bề mặt đọc ở 1.13.0
- [Người dùng và phân quyền](Users-and-roles-vi) — vì sao việc này cần `operator`
- [Cache nội dung thư](Feature-Message-body-cache-vi) — vì sao bản cache nội dung
  bị bỏ khi một lá thư được chuyển

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `37dc713`
