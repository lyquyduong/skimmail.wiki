[English](Feature-Tags) · **Tiếng Việt** · [中文](Feature-Tags-zh)

# Tag

Tag là một nhãn ngắn, duy nhất, mà SkimMail gắn lên một lá thư ngay khi thư tới,
vì một rule của bạn bảo thế. Bấm vào chip là danh sách lọc theo tag đó. Tag có
từ **1.4.1**; **1.12.0** sửa bốn chuyện quanh nó và làm việc lọc nhanh hẳn trên
hộp thư lớn.

## Nó giải quyết chuyện gì

Bundle phân loại thư theo *nó là gì* — bản tin, biên nhận, thông báo — và
SkimMail tự quyết định điều đó thay bạn. Tag là nửa còn lại: một nhãn do *bạn*
định nghĩa, gắn bởi một điều kiện bạn viết ra, để "mọi thứ từ chủ nhà" hay "hoá
đơn trong quý" trở thành một cú bấm trên thanh công cụ thay vì một lần tìm kiếm
phải gõ lại.

## Một lá thư có tag bằng cách nào

Tag được gắn bởi **rule**, và chỉ bởi rule. Không có nút nào trên một lá thư để
gắn tag cho nó.

1. **Settings ▸ Rules**, thêm một rule, cho nó ít nhất một điều kiện.
2. Điền **Gắn tag** trong phần action của rule đó.
3. Lưu lại. Thư mới khớp rule sẽ tới kèm tag.

Action gắn tag độc lập với các action thông báo của rule — một rule có thể gắn
tag lặng lẽ mà không gửi gì đi đâu cả. Xem màn hình Rules để biết các loại điều
kiện.

Ba hành vi cần biết, vì chúng hay làm người ta bất ngờ:

- **Chỉ thư mới tới mới được gắn tag.** Rule chạy lúc một lá thư được chèn vào
  trong một lượt sync. Thư đã nằm sẵn trong hộp thư khi bạn viết rule sẽ không
  được duyệt lại, và không có nút "áp dụng cho thư cũ".
- **Chỉ thư dưới 48 tiếng mới được đem ra đánh giá.** Một lượt sync đầu tiên kéo
  về hàng tháng lịch sử sẽ không chạy rule lên đống đó — nếu không, viết một
  rule là bắn ra hàng trăm thông báo về thư từ mùa xuân năm ngoái.
- **Một tag cho mỗi lá thư, rule khớp đầu tiên thắng.** Nếu hai rule cùng muốn
  gắn tag cho một lá thư, rule khớp đầu tiên theo thứ tự sẽ đặt tag và các rule
  sau không ghi đè. Cột dữ liệu chỉ giữ một giá trị; tag không chồng lên nhau.

## Lọc theo tag

Bấm vào một chip tag trên bất kỳ dòng thư nào. Thanh công cụ hiện tag đó thành
một chip cùng màu, và danh sách thu lại còn những thư mang nó. Bấm `✕` trên chip
ở thanh công cụ để bỏ lọc.

Nếu bộ lọc không khớp gì, bạn nhận một trạng thái rỗng nói đúng như vậy — "Không
có thư nào gắn *X*" — và mời bạn bỏ lọc. **Trước 1.12.0 nó nói "Inbox zero" và
mời bấm nút Sync**, vừa sai vừa vô ích: sync không thể tạo ra một kết quả khớp,
mà hộp thư của bạn cũng đâu có rỗng.

Việc lọc cũng **nhanh hơn hẳn trên hộp thư lớn kể từ 1.12.0**. Từ 1.4.1 trở đi,
lọc theo tag không có index trong cả ba engine database, nên mỗi lần lọc là một
lượt quét toàn bộ cái bảng lớn nhất bạn có. Migration `0015_tag_index` thêm một
index ở lần khởi động đầu sau khi nâng cấp — SQLite, PostgreSQL và MySQL như
nhau. Bạn không phải làm gì ngoài việc khởi động bản mới.

## Màu sắc

Một chip tag lấy màu theo vị trí của tag trong danh sách tag đang được nạp, đã
sắp xếp, xoay vòng qua năm màu nhấn. Nhờ vậy cùng một tag giữ nguyên màu trong
lúc bạn đang nhìn nó, và chip trên thanh công cụ luôn khớp màu với chip ở dòng
thư sinh ra nó.

**Trước 1.12.0 mọi chip đều cùng một sắc tím**, dù release note của 1.4.1 đã hứa
khác.

Hai hệ quả của việc lấy màu theo vị trí thay vì theo tên:

- Với hơn năm tag khác nhau trên màn hình, sẽ có hai tag dùng chung một màu.
- Màu của một tag có thể đổi giữa các khung nhìn, vì tập tag được nạp đã khác.
  Màu là công cụ hỗ trợ quét mắt, không phải một danh tính.

## Giới hạn

| | |
|---|---|
| Số tag mỗi lá thư | 1 |
| Độ dài tên tag | 40 ký tự |
| Được gắn bởi | chỉ rule, lúc thư tới |
| Chỉ đánh giá thư mới hơn | 48 tiếng |
| Số màu chip | 5, theo vị trí |
| Có từ | 1.4.1 (index từ 1.12.0) |

**Giới hạn độ dài đếm theo ký tự chứ không theo byte, kể từ 1.12.0.** Nó luôn
ghi 40, nhưng lại đo dung lượng lưu trữ — nên cùng một mức giới hạn cho phép
khoảng 40 chữ cái Latin, khoảng 20 chữ tiếng Việt, và chỉ khoảng 13 chữ Hán hay
Nhật. Một tag viết bằng CJK bị cắt cụt vì một lý do mà giao diện không hề giải
thích. Giờ nó đếm ký tự, và 40 nghĩa là 40 ở mọi ngôn ngữ.

## Những gì nó không làm

- **Nó không gắn tag hồi tố.** Viết một rule hôm nay không đụng gì tới đống thư
  đã nằm sẵn trong hộp thư.
- **Nó không chồng nhau.** Một lá thư có một tag, hoặc không có tag nào.
- **Nó không sửa được ngay trên lá thư.** Tag đến từ một rule; muốn đổi thì đổi
  rule — việc đó ảnh hưởng tới thư tương lai, không phải thư quá khứ.
- **Nó không chạm tới máy chủ thư của bạn.** Tag là cột dữ liệu của riêng
  SkimMail. Nó không bao giờ được ghi ra IMAP, và không client nào khác thấy nó.
  Về chiều ngược lại — tag đặt ở một client *khác*, hiện ở đây dưới dạng chỉ đọc
  — xem [Server keyword](Feature-Server-keywords-vi).
- **Nó không bị chế độ an toàn khi chụp màn hình che.** Tag là chữ bạn viết, nên
  nó được để nguyên; hãy xem lại tag trước khi chụp. Xem
  [Chế độ an toàn khi chụp màn hình](Feature-Screenshot-safe-mode-vi).

## Xem thêm

- [Server keyword](Feature-Server-keywords-vi) — loại chip còn lại, chỉ đọc và
  được đặt ở nơi khác
- [Chế độ an toàn khi chụp màn hình](Feature-Screenshot-safe-mode-vi) — nó thay
  gì và không thay gì
- [Vận hành](Operations-vi) — backup, phòng khi một rule gắn nhầm thứ bạn không
  muốn

---

SkimMail · skimmail@base101.app · 2026-09-13 · commit `59e3951`
