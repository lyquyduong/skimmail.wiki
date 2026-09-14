[English](Feature-Server-keywords) · **Tiếng Việt** · [中文](Feature-Server-keywords-zh)

# Server keyword

Từ **1.12.0**, SkimMail có thể hiển thị các IMAP keyword mà máy chủ thư của bạn
báo về — những tag bạn đã đặt ở Thunderbird, Apple Mail hay bất kỳ client nào
khác — dưới dạng chip **chỉ đọc** bên cạnh thư. Nó **mặc định tắt**, là một
preference theo từng thiết bị, và SkimMail không bao giờ ghi keyword ngược trở
lại.

## Nó giải quyết chuyện gì

Nếu bạn vốn đã gắn tag cho thư ở một client khác, công sức đó trước nay vô hình
ở đây. SkimMail đã lưu mọi flag máy chủ báo về từ rất lâu trước bản này, làm mới
chúng ở mỗi lượt sync, và không render cái nào cả. Công tắc này bật phần hiển
thị lên, chỉ vậy thôi.

## Bật nó lên

**Settings ▸ Appearance ▸ Hiện keyword từ máy chủ.**

Preference này nằm trong trình duyệt, cạnh theme của bạn. Nó **không** gắn với
tài khoản và **không đồng bộ**: bật ở bàn làm việc không bật cho điện thoại của
bạn.

## Chip hiện ở đâu

- **Trong danh sách thư** — tối đa hai chip mỗi dòng, rồi một chip `+N` mà
  tooltip liệt kê phần còn lại. Dòng thư phần lớn thời gian đã mang sẵn một chip
  bundle, và danh sách là chỗ để quét mắt chứ không phải để đọc.
- **Trong khung đọc** — danh sách đầy đủ nằm dưới header, không giới hạn, sau
  một nhãn nhỏ "Keyword từ máy chủ (chỉ đọc)".

Các chip được vẽ với viền **đứt nét**. Mọi thứ sửa được trong SkimMail đều có
viền liền: kiểu viền là tín hiệu "tôi có đổi được cái này không?", giữ tách khỏi
màu sắc — thứ trả lời "đây là tag nào?".

## Những keyword nào được hiện

Một keyword xuất hiện nếu nhiều khả năng là do con người đặt: `$Important`,
`$followed`, `$memo`, `$muted`, và mọi keyword tự đặt mà máy chủ của bạn chấp
nhận. Dấu `$` đầu được bỏ đi khi hiển thị, và các chip được sắp xếp để không xáo
trộn giữa các lượt sync.

Hai họ bị lọc bỏ:

- **System flag** — `\Seen`, `\Flagged`, `\Deleted` và mọi flag hệ thống trong
  tương lai. Ngữ pháp IMAP quy định một keyword không bao giờ bắt đầu bằng dấu
  gạch chéo ngược, nên đây là một quy tắc chính xác chứ không phải một danh sách
  phải bảo trì.
- **Keyword của máy**, lấy từ registry *IMAP and JMAP Keywords* của IANA: kết
  quả lọc spam và quét (`$Junk`, `$NotJunk`, `$Phishing`), sổ sách giao thức
  (`$MDNSent`, `$Forwarded`, `$Submitted`), các flag máy chủ đặt lúc giao thư
  (`$HasAttachment`, `$Imported`, `$New`…), chỉ số màu `$MailFlagBitN` — vốn là
  một con số chứ không phải một từ — và các bản sao viết thường của system flag
  bên JMAP, vì `$flagged` chỉ là một ngôi sao thứ hai.

Việc so khớp bỏ qua hoa thường, đúng như đặc tả IMAP yêu cầu: Thunderbird ghi
`$label1`, tài liệu ghi `$Label1`, và chúng là một flag. Hai cách viết của cùng
một keyword gộp thành một chip, hiển thị theo đúng cách viết hoa mà máy chủ dùng
— bạn mới là người có thẩm quyền về cách bạn viết hoa tag của chính mình, không
phải SkimMail.

Một keyword từ một máy chủ chưa ai gặp có thể lọt qua thành một chip lạc lõng.
Đó là kiểu hỏng được chấp nhận của một danh sách chặn không bao giờ đầy đủ được:
không gì vỡ, chỉ một cái chip trông là lạ.

## Tài khoản Gmail sẽ không hiện gì

**Tài khoản Gmail sẽ hoàn toàn không hiện keyword nào**, và không setting nào
đổi được điều đó. Gmail phơi label ra dưới dạng *thư mục* IMAP chứ không phải
keyword, và không báo cái nào qua giao thức. Google Workspace cũng vậy.

Tính năng này dành cho Dovecot, Cyrus, Mailcow, Stalwart và các máy chủ khác có
triển khai IMAP keyword đàng hoàng. Nếu mọi account trên instance của bạn đều là
Gmail, bật công tắc lên sẽ không đổi gì bạn nhìn thấy được, và đó là kết quả
đúng như dự kiến chứ không phải một lỗi.

## Vì sao nó mặc định tắt

Vì bằng chứng cho nó *vắng mặt*, chứ không phải bằng chứng dương — và đó là
chuyện khác với bằng chứng âm.

Phép đo lẽ ra biện minh được cho việc ship nó ở trạng thái bật đã tìm thấy
**không một keyword nào do người dùng đặt trên 918 lá thư**. Nhưng corpus đó là
45 trên 46 account Gmail, mà Gmail về mặt kiến trúc không thể báo keyword qua
IMAP. Nên con số ấy gần như không nói lên điều gì: giả định "người ta gắn tag cho
thư ở client khác" không được nó xác nhận, cũng không bị nó bác bỏ.

Một giả định chưa được xác nhận thì thuộc về phía sau một công tắc do người dùng
tự bật. Nếu bạn chạy Dovecot và gắn tag trong Thunderbird, cái này dành cho bạn
và bạn sẽ thấy ngay; nếu không, hộp thư của bạn chẳng có gì thay đổi.

## Giới hạn

| | |
|---|---|
| Có từ | 1.12.0 |
| Mặc định | tắt |
| Phạm vi | một trình duyệt trên một thiết bị |
| Chiều | luôn luôn chỉ đọc |
| Số chip trên một dòng danh sách | 2, rồi `+N` |
| Số chip trong khung đọc | tất cả |

- **Keyword về theo lượt sync.** Gắn tag cho một lá thư trong Thunderbird thì
  chip hiện ở đây sau lượt sync kế tiếp của hộp thư đó, chứ không tức thì.
- **Thư cũ hơn cửa sổ sync sẽ không hiện tag của nó** cho tới khi thư đó được
  lấy lại. `SYNC_DEPTH_DAYS` (mặc định 30) quyết định header đã được lấy về từ
  bao xa ngay từ đầu — xem [Cấu hình](Configuration-vi).
- **Bạn không lọc được theo keyword.** Các chip chỉ để hiển thị; bộ lọc tag trên
  thanh công cụ là dành cho [tag](Feature-Tags-vi) của chính SkimMail, vốn là
  một thứ khác.

## Những gì nó không làm

- **Nó không bao giờ ghi.** Không nút nào thêm hay bớt một keyword, và đây là
  một sự từ chối có chủ đích chứ không phải một nửa còn dang dở. Keyword thuộc
  về từng mailbox chứ không phải từng account; máy chủ phải quảng bá
  `PERMANENTFLAGS \*` thì mới giữ lại; máy chủ không hỗ trợ thì bỏ lệnh ghi
  trong im lặng, không có lỗi nào để báo cho bạn; và việc gỡ một keyword không
  phân biệt được với việc chưa từng có nó — nên ghi ngược lại có thể phá dữ liệu
  của một client khác trong khi vẫn báo thành công.
- **Nó không phải hệ thống tag thứ hai.** Tag của chính SkimMail do rule gắn và
  lọc được; server keyword là dữ liệu của người khác, hiện ra y như nó vốn có.
  Xem [Tag](Feature-Tags-vi) để biết khác biệt.
- **Nó không đồng bộ giữa các thiết bị của bạn**, vì nó là preference hiển thị
  chứ không phải setting của tài khoản.
- **Nó không bị chế độ an toàn khi chụp màn hình che.** Một keyword là chữ do
  *bạn* viết, nên nó được để nguyên — hãy xem lại các chip trước khi chụp. Xem
  [Chế độ an toàn khi chụp màn hình](Feature-Screenshot-safe-mode-vi).

## Xem thêm

- [Tag](Feature-Tags-vi) — tag của chính SkimMail, do rule gắn và lọc được
- [Chế độ an toàn khi chụp màn hình](Feature-Screenshot-safe-mode-vi) —
  preference theo thiết bị còn lại được thêm ở 1.12.0
- [Cấu hình](Configuration-vi) — `SYNC_DEPTH_DAYS` và thư được lấy về từ bao xa

---

SkimMail · skimmail@base101.app · 2026-09-13 · commit `59e3951`
