[English](Feature-Sync-health) · **Tiếng Việt** · [中文](Feature-Sync-health-zh)

# Sync và Sync Health

SkimMail sync trên **server**, trong một daemon chạy bất kể có ai mở ứng dụng
hay không. Từ **1.3.0** có thêm một bảng chỉ hiện những tài khoản cần để ý, và
một cầu dao tự ngắt để dừng một tài khoản đang hỏng thay vì nện mãi vào một hộp
thư đã chết.

## Nó giải quyết chuyện gì

Sync mà phụ thuộc vào một tab trình duyệt đang mở thì không phải sync — đó là
một nút refresh với vài bước thừa. Daemon của SkimMail giữ IMAP IDLE cho từng
tài khoản, nên thư mới đã nằm sẵn trong cache khi bạn mở ứng dụng.

Điều đó sinh ra bài toán thứ hai mà trang này nói tới: cái gì chạy không người
trông thì cũng hỏng không người biết. Một tài khoản vừa đổi mật khẩu sẽ hỏng
mãi, chu kỳ này qua chu kỳ khác, và bạn phát hiện ra sau vài tuần. Bảng Sync
Health và cầu dao auto-stop là hai nửa của câu trả lời — *chỉ cho tôi thấy cái
gì đang hỏng*, và *đừng thử lại cái sẽ không bao giờ chạy được*.

## Nó nằm ở đâu

**Settings ▸ Sync**, vai trò **operator**. Trạng thái theo từng tài khoản cũng
hiện ở **Settings ▸ Accounts**, và công tắc sync của một tài khoản nằm trên thẻ
của nó.

## Một lần sync diễn ra thế nào

Ba trigger, tất cả đều ở phía server:

- **IMAP IDLE** cho INBOX và các thư mục được theo dõi — đường thời gian thực;
- một **background poll** làm phương án dự phòng, để một IDLE bị rớt không thể
  âm thầm làm chết một tài khoản (mặc định 5 phút một lần);
- **Sync now** cho một tài khoản, từ Settings ▸ Accounts hoặc từ bảng Sync
  Health.

Mọi lượt chạy đều đi qua một scheduler trung tâm giới hạn số lượt sync chạy song
song và số lượt được *khởi động* mỗi phút, để hai mươi tài khoản không cùng gọi
nhà cung cấp trong một giây.

Bên trong một lượt: header được liệt kê theo cửa sổ của tài khoản, những cái mới
được chèn vào, và với mỗi thư vừa chèn SkimMail suy ra bundle của nó, dò mã một
lần, ghi lại header `List-Unsubscribe`, và đánh giá các rule của bạn. Một lượt
thành công xoá lỗi gần nhất của tài khoản và đặt lại bộ đếm lỗi liên tiếp. Từ
**1.16.1** nó còn đối chiếu cache với những gì INBOX trên server thực sự còn
giữ — xem
[Xoá thư mà server không còn giữ nữa](#xoá-thư-mà-server-không-còn-giữ-nữa)
bên dưới.

## Xoá thư mà server không còn giữ nữa

**Từ 1.16.1.** Trước bản này, một lượt sync chỉ từng thêm dòng: nó liệt kê
những gì server có và chèn cái nào mới, chứ chưa bao giờ để ý khi có gì đó biến
mất. Xoá một thư từ điện thoại hoặc từ webmail, và dòng cache của nó vẫn nằm
đây mãi mãi — vẫn hiện trong inbox, vẫn được tính là chưa đọc, vẫn được gộp vào
mọi tổng số của bundle.

Giờ mỗi lượt sync còn hỏi server xem INBOX của nó đang giữ những UID nào, rồi
xoá các dòng cache của những thư đã biến mất — kết án cache nội dung của chúng
cho sweeper dọn dẹp, và xoá thẳng mục trong search-index.

- **Chỉ INBOX.** Đó là hộp thư duy nhất một lượt sync tải header hoặc đối
  chiếu; các hộp thư khác chỉ được liệt kê, không bao giờ được sync hay kiểm
  tra xoá.
- **Một lần tra cứu thất bại không xoá gì cả.** Nếu không liệt kê được hộp
  thư, lượt đối chiếu bị bỏ qua và được ghi log — chỉ một câu trả lời thật từ
  server mới có thể gây xoá, không bao giờ là một lần tìm kiếm thất bại.
- **Toàn bộ hộp thư được kiểm tra, không chỉ cửa sổ sync.** Đối chiếu theo
  đúng tìm kiếm có cửa sổ mà lượt sync vừa chạy sẽ làm mất thư, và nguyên nhân
  là hai mốc thời gian khác nhau mà một lá thư mang theo. Tìm kiếm có cửa sổ
  được server giải theo `INTERNALDATE` — thời điểm thư tới máy chủ — còn mốc mà
  SkimMail lưu và hiện cho bạn là header `Date:` do người gửi ghi. Một lá thư
  vẫn đang nằm trong hộp thư nhưng có `INTERNALDATE` rơi ra ngoài cửa sổ sẽ đơn
  giản là không có trong kết quả đó, và xoá mọi thứ vắng mặt khỏi kết quả ấy sẽ
  vứt mất chính lá thư đó. Hỏi toàn bộ hộp thư loại bỏ sự mập mờ này, đổi lại
  là một lượt liệt kê thêm mỗi lần sync.
- **Một dòng không có UID dùng được thì được để yên.** Nó không thể đối chiếu
  với câu trả lời của server, và "không chứng minh được nó còn ở đó" không
  phải là "đã chứng minh nó mất rồi".
- **Đây chỉ là cục bộ.** SkimMail không bao giờ xoá gì trên mail server của
  bạn ở đây — nó chỉ đang bắt kịp một lần xoá bạn đã làm ở nơi khác.
- **Không cần chạy hay bấm gì cả.** Thư đã xoá trước khi bạn nâng cấp sẽ được
  dọn sạch ở lần sync đầu tiên sau đó.

## Sync depth

Sync depth là cửa sổ header: SkimMail hỏi lùi về quá khứ bao xa. Mặc định là
**30 ngày**; các mốc có sẵn là 30, 90 và **toàn bộ lịch sử** (`0`).

**Đây là thiết lập theo từng tài khoản, bắt đầu từ một instance default.** Một
tài khoản mới khởi đầu bằng bất cứ gì "Default sync depth" ghi ở Settings ▸
Sync (hoặc `SYNC_DEPTH_DAYS` khi chưa lưu gì ở đó). Bạn có thể override nó cho
một tài khoản ngay trong form Add Account, hoặc đổi sau đó ở màn hình sửa của
tài khoản ấy trong Settings ▸ Accounts. Đổi instance default không dịch
chuyển các tài khoản đã tồn tại.

Đáng chọn một cách có chủ ý, vì nhiều tính năng khác thừa hưởng chân trời của
nó. Thư nằm ngoài cửa sổ không bao giờ được tải về, nên nó không tìm kiếm cục bộ
được, không vào được view Đã gắn sao khi bạn gắn sao, và không bao giờ nhận được
tín hiệu `List-Unsubscribe` mà unsubscribe shortlist dựa vào.

## Bảng Sync Health

**Settings ▸ Sync ▸ Sync health** chỉ liệt kê **những** tài khoản cần để ý. Khi
không có gì hỏng, nó nói đúng một dòng — không có bảng đầy dòng xanh để bạn phải
dò.

Một tài khoản hiện ra ở một trong ba trạng thái:

| Trạng thái | Nghĩa là | Bảng cho làm gì |
|---|---|---|
| **Stopped** | sync đã tắt **và** tài khoản đang lỗi — gần như luôn là cầu dao đã nhảy | Resume sync · Retry now |
| **Degraded** | sync đang bật và tài khoản đang lỗi | Retry now · Stop sync |
| **Paused** | sync đã tắt và không có gì lỗi — ai đó đã tắt nó | Resume sync |

Mỗi dòng hiện chuỗi lỗi nguyên văn của nhà cung cấp, lần sync thành công gần
nhất, và — khi cầu dao đang được nạp — một bộ đếm kiểu `2/3 fails`, để bạn thấy
một tài khoản đang đi dần tới chỗ bị dừng. Các nút lọc phía trên thu hẹp danh
sách về một trạng thái.

## Cầu dao auto-stop

Sau **N lần lỗi liên tiếp**, sync nền của một tài khoản bị tắt và goroutine
syncer của nó dừng. N mặc định là **3**; **Settings ▸ Sync ▸ Stop syncing after
failed attempts** đổi nó, và **0 tắt hẳn cầu dao** (thử lại mãi mãi).

Chỉ những lần lỗi liền nhau mới được tính: một lần thành công đặt bộ đếm về
không. Ngưỡng được đọc trực tiếp ở mỗi lần lỗi, nên đổi nó không cần restart.

Khi cầu dao nhảy, ba việc xảy ra cùng lúc: tài khoản dừng, một alert
`account_down` bắn, và — nếu egress mà tài khoản đó dùng đã suy ra là *down* —
một alert `proxy_down` cũng bắn, có khử trùng lặp theo từng egress. Nếu tài
khoản là Gmail hoặc Outlook và chuỗi lỗi trông giống lỗi xác thực, một alert
`oauth_expiring` cũng được phát. Xem [Notifications](Feature-Notifications-vi).

**Không có gì tự khôi phục.** Đó chính là ý đồ: cầu dao tồn tại vì có thứ cần
tới con người — một mật khẩu đã đổi, một OAuth grant hết hạn, một proxy chết.
Sửa nguyên nhân, rồi bấm **Resume sync**.

## Tinh chỉnh scheduler

| Thiết lập | Mặc định | Có hiệu lực |
|---|---|---|
| Max concurrent syncs | 4 (1–64) | ngay lập tức |
| Sync starts / minute | 10 | ngay lập tức |
| Max IDLE connections | 0 = không giới hạn | lần restart sau |
| Background poll interval | 300 giây (tối thiểu 30) | lần restart sau |
| Client idle grace | 1800 giây | lần restart sau |
| Idle downscale when no client | tắt | lần restart sau |
| Sync depth mặc định | 30 ngày | chỉ tài khoản mới — xem bên dưới |
| Stop after failed attempts | 3 (0–50) | ngay lập tức |

Các biến môi trường tương ứng là `MAX_CONCURRENT_SYNCS`, `SYNC_RATE_PER_MIN`,
`MAX_IDLE_CONNECTIONS`, `BACKGROUND_POLL_INTERVAL`, `CLIENT_IDLE_GRACE`,
`IDLE_DOWNSCALE_WHEN_NO_CLIENT`, `SYNC_DEPTH_DAYS` và `SYNC_MAX_RETRIES`. Với
mọi dòng ở trên, chúng cung cấp **giá trị mặc định**, và một giá trị đã lưu ở
Settings ▸ Sync nằm trong database và là thứ daemon dùng từ đó trở đi. Mặt
phẳng nào thắng, và vì sao, xem [Cấu hình](Configuration-vi).

**"Sync depth mặc định" áp dụng cho các tài khoản bạn thêm tiếp theo, không
phải những tài khoản đã có.** Mỗi tài khoản mang cột `sync_depth_days` của
riêng nó, và trường này chỉ cung cấp con số một tài khoản mới bắt đầu với. Đổi
nó có chủ ý để yên các tài khoản đã có — một cửa sổ đã chọn cho một hộp thư
không nên bị ghi đè vì instance default đổi. Muốn đổi một tài khoản đã có,
hãy sửa chính tài khoản đó; xem [Accounts](Feature-Accounts-vi).

Cho tới 1.17.0, trường này được lưu nhưng không bao giờ được đọc: việc tạo
tài khoản đóng cứng 30 ngày bất kể trường này hay `SYNC_DEPTH_DAYS`. Nếu bạn
từng đặt nó trên một bản cũ và không thấy gì thay đổi, đó là lý do, và các tài
khoản tạo hồi đó vẫn giữ đúng 30 mà chúng đã được cấp.

**Idle downscale** đáng biết nếu bạn chạy trên một máy nhỏ: sau khoảng ân hạn mà
không có client nào kết nối, các kết nối IDLE đang mở được hạ xuống thành
polling để tiết kiệm bộ nhớ. Nó không bao giờ dừng sync — nó chỉ đổi cách server
chờ.

## Giới hạn

| | |
|---|---|
| Có từ | 1.3.0 |
| Vai trò | operator |
| Ngưỡng auto-stop | 0–50 lần lỗi liên tiếp, mặc định 3 |
| Đồng thời | 1–64 |
| Sàn của poll interval | 30 giây |
| Phạm vi bảng | các tài khoản bạn sở hữu |

- **Sync nằm ở server và luôn bật.** Đóng ứng dụng không tạm dừng nó; công tắc
  duy nhất là theo từng tài khoản.
- **Bốn trong tám nút cần restart**, và trang có nói rõ cái nào — chúng định
  hình những kết nối đang mở sẵn.
- **Bảng hiện tài khoản, không hiện thư mục.** Một tài khoản có INBOX sync tốt
  mà một thư mục khác lỗi sẽ không được đánh dấu riêng.
- **Giá trị bị nắn chứ không bị từ chối.** Xin 200 lượt sync song song thì bạn
  được 64; xin poll 5 giây thì bạn được 30.

## Nó không làm gì

- **Nó không thử lại theo đường cong backoff sau một lần auto-stop.** Đã dừng là
  dừng cho tới khi một con người khôi phục nó.
- **Nó không đánh giá lại rule hay phân loại lại thư đã lưu.** Chỉ những thư vừa
  chèn mới đi qua đường đó — xem [Rules & Signals](Feature-Rules-vi).
- **Nó không sync ra ngoài.** SkimMail đọc; nó không gửi. Những thay đổi cờ mà
  nó ghi lên server của bạn (đã đọc, gắn sao, chuyển thư mục) là những lần ghi
  duy nhất.
- **Nó không tự nới rộng cửa sổ về quá khứ.** Tăng sync depth ảnh hưởng tới lần
  sync kế tiếp, và thư đã nằm ngoài cửa sổ cũ chỉ được tải về khi lần sync đó
  vươn tới nó.
- **Nó không báo động vì một lần lỗi.** Một chu kỳ hỏng là một dòng Degraded
  trên bảng này, không phải một thông báo.

## Xem thêm

- [Notifications](Feature-Notifications-vi) — các alert mà auto-stop sinh ra
- [Connections và egress theo từng tài khoản](Feature-Connections-vi) — khi
  nguyên nhân của một tài khoản Degraded là con đường, không phải hộp thư
- [Rules & Signals](Feature-Rules-vi) — còn gì chạy bên trong một lần sync
- [Cấu hình](Configuration-vi) — các biến môi trường ở trên
- [Xử lý sự cố](Troubleshooting-vi) — câu trả lời theo triệu chứng khi sync dừng

---

SkimMail · skimmail@base101.app · 2026-09-17 · commit `97c7846`
