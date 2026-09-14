[English](Feature-Starred) · **Tiếng Việt** · [中文](Feature-Starred-zh)

# Đã gắn sao

Từ **1.13.0**, sidebar có thêm view **Đã gắn sao**: mọi lá thư bạn đã gắn sao,
trên mọi tài khoản, mới nhất trước. Bản thân ngôi sao không mới — nó có trong
danh sách thư từ bản đầu tiên. Thứ còn thiếu là một chỗ để đọc lại nó.

## Nó giải quyết chuyện gì

Gắn sao một lá thư nghĩa là ghi cờ `\Flagged` lên mail server của bạn, rồi
SkimMail không bao giờ hỏi lại cờ đó nữa. Bạn đánh dấu được thư để quay lại,
nhưng sau đó không tìm lại được. Một dấu đánh mà chỉ ghi được chứ không đọc lại
được thì không phải một tính năng, và đây là cách sửa nhỏ nhất mà thành thật:
một view liệt kê đúng những gì bạn đã đánh dấu.

## Nó nằm ở đâu

**Sidebar ▸ Đã gắn sao**, ngay dưới *Tạm ẩn*. Nó cũng có trong command palette —
bấm <kbd>⌘K</kbd> rồi gõ `starred` (hoặc `flagged`, `marked`).

View này loại trừ lẫn nhau với *Tạm ẩn*: mở cái này thì đóng cái kia. Mỗi lúc
chỉ một view đặc biệt được mở, vì "vừa tạm ẩn **vừa** gắn sao" không phải câu
hỏi mà danh sách trả lời được.

## Gắn sao hoạt động thế nào

- **Rê chuột lên một dòng trong danh sách thư.** Ngày tháng ở cuối dòng được
  thay bằng ba nút — pin, sao, chọn — và nút ở giữa là ngôi sao. Khung đọc
  **không có** nút sao; nút hình ngôi sao trên thanh công cụ khung đọc là
  **VIP**, đánh dấu *người gửi* chứ không phải lá thư. Xem
  [Người gửi mute và VIP](Feature-Muted-and-VIP-senders-vi).
- Ngôi sao được ghi lên **mail server trước** — đó chính là cờ IMAP `\Flagged`
  tiêu chuẩn — rồi mới phản chiếu xuống dòng cache. Nếu server từ chối, phía
  SkimMail cũng không đổi gì; bạn không bị rơi vào cảnh chỉ mình SkimMail tin là
  có ngôi sao đó.
- Vì là cờ IMAP thật, nó **dùng chung với các trình mail khác của bạn**. Gắn sao
  trong Thunderbird, Apple Mail hay giao diện web của Gmail thì nó hiện ở đây
  sau lần sync kế tiếp của hộp thư đó; bỏ sao ở bên kia thì nó cũng biến khỏi
  view này y như vậy.

## View này chứa những gì

Mọi thư đã cache có mang ngôi sao, từ mọi tài khoản **bạn** sở hữu, ở mọi thư
mục SkimMail đã cache, sắp xếp mới nhất trước.

Hai hệ quả đáng biết:

- **Nó không bị lọc như hộp thư đến.** Một lá thư đã gắn sao mà bạn cũng đã tạm
  ẩn, hoặc đến từ người gửi bạn đã mute, vẫn hiện ở đây. Đó là chủ đích: khi bạn
  mở danh sách những thứ đã đánh dấu để quay lại, lá thư bạn giấu khỏi hộp thư
  đến chính là lá bạn đang tìm.
- **Thư đã lưu trữ hay đã xoá không có ở đây.** Những thao tác đó chuyển thư
  trên mail server và bỏ dòng cache, nên chúng rời view này cùng với mọi thứ
  khác. Ngôi sao vẫn còn trên server; chỉ là SkimMail không còn lá thư để liệt
  kê.

## Giới hạn

| | |
|---|---|
| Có từ | 1.13.0 |
| Phạm vi | chỉ các tài khoản của chính bạn |
| Sắp xếp | mới nhất trước, cố định |
| Phân trang | không — view trả về cả danh sách |
| Lọc theo tài khoản | không có |

- **Không có "Tải thêm"**, vì không có trang: view trả về mọi thư đã gắn sao
  trong một lượt. Với hộp thư có hàng nghìn thư mang cờ, đó là một phản hồi lớn
  và một danh sách dài.
- **Bộ lọc bundle và bộ lọc tag không áp dụng** khi view này mở; hàng lọc bị ẩn.
- **Chọn nhiều thư vẫn dùng được** — bạn chọn được các dòng ở đây rồi đánh dấu
  đã đọc, lưu trữ, xoá hoặc mute người gửi — nhưng **không có bỏ sao hàng
  loạt**. Sao phải gỡ từng cái một.
- ~~Khi chưa gắn sao thư nào, màn hình rỗng là màn hình "Inbox zero" chung~~ —
  **đã sửa ở 1.14.0.** Ở 1.13.0, mục Đã gắn sao khi rỗng lại chúc mừng bạn vì hộp
  thư trống và đưa ra một nút Sync chẳng giúp được gì; nay nó nói rõ là bạn chưa
  gắn sao lá thư nào.
- **Chế độ an toàn khi chụp màn hình vẫn áp dụng ở đây** y như mọi danh sách
  khác.

## Nó không làm gì

- **Nó không tạo thư mục trên mail server.** Không có gì bị chuyển hay sao chép;
  đây là một view trên những gì SkimMail đã có sẵn.
- **Nó không phải saved search.** Không có tiêu chí nào để sửa và không có gì để
  đặt tên — nó là đúng một câu hỏi cố định: "tôi đã gắn sao những gì?".
- **Nó không tách theo tài khoản.** Mọi thứ bạn sở hữu nằm trong một danh sách;
  muốn chỉ xem sao của một hộp thư thì bản này không có công cụ nào.
- **Nó không hiện thư nằm ngoài cửa sổ sync.** Một lá thư gắn cờ từ nhiều năm
  trước mà SkimMail chưa bao giờ tải về thì không có trong cache, nên không thể
  liệt kê. Xem `SYNC_DEPTH_DAYS` ở [Cấu hình](Configuration-vi).

## Xem thêm

- [Chuyển vào thư mục](Feature-Move-to-folder-vi) — thao tác còn lại thêm vào
  khung đọc ở 1.13.0
- [Người gửi mute và VIP](Feature-Muted-and-VIP-senders-vi) — vì sao thư của
  người gửi đã mute vẫn hiện trong view này
- [Tìm kiếm](Feature-Search-vi) — cách còn lại để tìm một lá thư bạn nhớ

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `37dc713`
