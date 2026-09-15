[English](Feature-Backup-and-restore) · **Tiếng Việt** · [中文](Feature-Backup-and-restore-zh)

# Backup và restore

Từ **1.2.0**, SkimMail có thể ghi toàn bộ trạng thái của nó vào một archive duy
nhất — tài khoản, thư, thiết lập, và cả master key dùng để giải mã credential
đã lưu — rồi khôi phục nó lên bất kỳ server SkimMail nào, kể cả server đang
chạy một database engine khác.

## Nó giải quyết chuyện gì

SkimMail lưu credential hộp thư của bạn ở dạng mã hoá bằng một master key nằm
trên server. Vì vậy chép `skimmail.db` đi đâu đó **không phải** là một bản
backup: thiếu key thì nó không đọc được, mà để key ở một chỗ khác thì việc khôi
phục trở thành một quy trình hai mảnh chẳng ai từng diễn tập. Thêm nữa,
`pg_dump`, `mysqldump` và việc chép file SQLite là ba quy trình cho ba engine, và
không cái nào chuyển được giữa các engine.

Nên archive ở đây là một **bản dump logic**: mỗi bảng được stream thành JSONL
vào một file `tar.gz`, một định dạng chung cho SQLite, PostgreSQL và MySQL, khôi
phục được sang cả ba, với master key nằm bên trong.

## Nó nằm ở đâu

**Settings ▸ Backup**, vai trò **owner**. Mọi route trong khu vực này đều chỉ
dành cho owner — đây là màn hình có thể trao ra một bản sao của tất cả, và cũng
là màn hình có thể xoá sạch tất cả.

## Một archive chứa những gì

- **Users** (gồm cả hash mật khẩu) và toàn bộ bảng `settings`.
- **Accounts**, kèm blob credential đã mã hoá, và **account groups**.
- **Các egress endpoint** (proxy, config WireGuard, token relay), đã mã hoá.
- **Mailboxes, messages, bản ghi đính kèm, sync state, tag, snooze, pin.**
- **Cờ người gửi** — muted, VIP, quyết định về ảnh, URL unsubscribe đã cache.
- **Device token**, **undo log**, **audit log**, **chỉ mục body cache**.
- **`master.key`** là một entry riêng — không có nó thì credential đã mã hoá
  trong archive sẽ không bao giờ mở lại được.
- **`manifest.json`**: phiên bản định dạng, phiên bản ứng dụng đã ghi nó,
  dialect của database, các phiên bản migration schema, và số dòng của từng
  bảng.

**Nội dung thư đã cache và blob đính kèm là tuỳ chọn** và **mặc định tắt**. Bật
*Include cached bodies & attachments* nếu bạn muốn có chúng; chúng làm archive
lớn hơn rất nhiều, mà dù sao SkimMail cũng tải lại chúng từ mail server của bạn
sau khi restore.

## Một archive không chứa những gì

- **Session.** Một lần restore đăng xuất tất cả mọi người, theo thiết kế.
- **File `.env`, unit systemd, hay bất cứ thứ gì ngoài database.** Cấu hình ở
  mặt phẳng environment là phần bạn phải tự backup — xem
  [Cấu hình](Configuration-vi).
- **Plugin.** Chúng được tải lại; xem [Vận hành](Operations-vi).
- **Chỉ mục tìm kiếm.** FTS5 contentless không dump được; nó được dựng lại từ
  các thư đã khôi phục.
- **Các dòng migration schema.** Thay vào đó, phiên bản được ghi trong manifest.
- **Mã OTP đã dò được.** Chỉ cờ boolean từng được lưu, nên ở đây không có gì để
  rò rỉ.

## Mã hoá, và thứ duy nhất bạn không được làm mất

Đặt mật khẩu cho archive thì nó được bọc trong container AES-256-GCM theo chunk
của SkimMail và mang đuôi `.skimbak`. Để trống mật khẩu thì bạn nhận một file
`.tar.gz` trần — **với master key của bạn nằm bên trong**, nghĩa là ai cầm file
đó cũng đọc được mật khẩu các tài khoản của bạn. Màn hình có cảnh báo điều này,
và đó là cảnh báo duy nhất trên trang này đáng hiểu theo nghĩa đen.

Mật khẩu là **bắt buộc** với đích S3: archive được mã hoá trước khi rời server,
và một bản backup lên cloud theo lịch mà không có mật khẩu sẽ bị từ chối chứ
không được upload.

Không có cơ chế khôi phục mật khẩu. Mật khẩu không được lưu ở đâu khác ngoài
dạng mã hoá trong chính settings của instance, dành cho backup *theo lịch* — nếu
bạn mất cả mật khẩu lẫn instance thì các archive không mở được nữa. Hãy giữ nó ở
nơi bạn giữ các vật liệu khôi phục khác.

## Tải một bản backup bằng tay

**Settings ▸ Backup ▸ Manual backup ▸ Download Backup.** Archive được dựng và
stream thẳng về trình duyệt; không có gì được ghi vào đích backup của server.
File được đặt tên `skimmail-backup-YYYYMMDD-HHMMSS.skimbak` (hoặc `.tar.gz` nếu
không có mật khẩu).

Bản dump chạy bên trong một snapshot đọc nhất quán, nên một bản backup lấy trong
lúc thư đang về vẫn nhất quán bên trong. Với SQLite nó mở một kết nối thứ hai
chỉ-đọc để không chặn mọi thứ khác; với PostgreSQL và MySQL nó dùng một
transaction chỉ-đọc mức repeatable-read.

Nếu luồng tải bị ngắt giữa chừng, file thu được **không** restore được — cả dấu
chunk cuối của container lẫn phần đuôi gzip đều thiếu, nên nó bị từ chối khi
import thay vì được áp dụng một nửa.

## Backup theo lịch

**Settings ▸ Backup ▸ Automatic backup.** Chọn đích, chu kỳ, và số bản giữ lại.

- **Đích**: một **thư mục cục bộ** trên server (mount một thư mục đồng bộ hoặc
  cloud vào đó thì archive sẽ đi theo thư mục ấy), hoặc bất kỳ bucket
  **tương thích S3** nào — endpoint, bucket, region, access key, secret key,
  tuỳ chọn path-style, và một prefix mặc định là `skimmail-backups/`.
- **Chu kỳ**: 6 giờ, 12 giờ, hằng ngày hoặc hằng tuần. Giá trị khác bạn gửi lên
  sẽ được nắn về mốc gần nhất.
- **Giữ lại**: 1–365 bản. Sau mỗi lần upload thành công, các archive cũ hơn
  **tại đích đó** bị xoá cho đến khi còn đúng số lượng này.
- **Test destination** thăm dò khả năng kết nối và báo thời gian khứ hồi trước
  khi bạn đặt niềm tin vào nó.
- **Run backup now** chạy đúng công việc đó ngay lập tức, tới đích đã lưu.

Bộ lập lịch thức dậy 5 phút sau khi boot rồi cứ 15 phút một lần, và chạy backup
khi đến hạn; settings được đọc lại mỗi nhịp, nên đổi chu kỳ không cần restart.
Một lần chạy thất bại cũng ghi dấu vào bản ghi last-run, nên một đích hỏng dai
dẳng chỉ thử lại mỗi chu kỳ chứ không phải mỗi nhịp. Kết quả — thành công hay
thất bại, dung lượng, và do trigger nào — được hiển thị trên trang và ghi vào
audit log.

Chỉ những file có tên bắt đầu bằng `skimmail-backup-` mới từng được liệt kê hay
xoá, nên trỏ đích vào một thư mục có sẵn thứ khác là an toàn.

## Restore

**Settings ▸ Backup ▸ Import Backup**, rồi kéo thả hoặc chọn một file
`.skimbak` hay `.tar.gz` và xác nhận. **Việc này thay thế tất cả**: mọi tài
khoản, thư và thiết lập trên server bị ghi đè và mọi người bị đăng xuất.

Chuyện gì xảy ra, theo thứ tự: archive được kiểm tra trước (magic của container,
mật khẩu, tính tương thích của manifest và cột) — và nếu bất kỳ bước nào hỏng,
**chưa có gì bị thay đổi cả**. Sau đó sync daemon dừng, các bảng bị xoá và nạp
lại trong một transaction duy nhất, mọi bí mật đã mã hoá được mã hoá lại từ
master key của archive sang key của server này, blob được ghi nếu archive có
mang, chỉ mục tìm kiếm được dựng lại, và sync daemon khởi động lại. Tiến trình
được báo là `wipe → insert → blobs → finalize`.

Ba kiểu thất bại được báo tách bạch, vì chúng cần ba câu trả lời khác nhau:
**sai mật khẩu**, **không phải archive của SkimMail (hoặc đã hỏng)**, và **được
tạo bởi một SkimMail mới hơn — hãy cập nhật server này trước**. Một archive mà
manifest nhắc tới bảng hoặc cột mà bản build này không biết sẽ bị từ chối vì quá
mới, chứ không được restore một phần.

Một điều nên chuẩn bị tinh thần: nếu archive **không mang credential nào** —
một bản backup lấy trước khi instance từng được claim — thì sau đó instance trở
lại trạng thái chưa claim. SkimMail sinh một claim code mới và in ra log thay vì
khoá bạn ở ngoài. Xem [Bảo mật](Security-vi).

## Kiểm chứng một lần restore

Một bản backup bạn chưa từng restore chỉ là một giả thuyết. Cách rẻ nhất để
kiểm chứng:

1. Khởi động một instance SkimMail **thứ hai, trống rỗng**, với `DATA_DIR`
   riêng của nó — một container với volume tạm là đủ.
2. Claim nó, rồi import archive.
3. Kiểm tra bốn thứ thực sự quan trọng: **các tài khoản** được liệt kê;
   **Settings ▸ Connections** vẫn hiển thị các egress endpoint và bí mật của
   chúng được đánh dấu là đã lưu; một **danh sách thư** tải lên được; và
   **đăng nhập** được bằng credential từ archive, chứ không phải cái bạn vừa
   tạo.
4. Dừng và xoá instance thử nghiệm đó.

Đừng kiểm chứng bằng cách import vào instance đang chạy thật. Restore xoá trước,
và không có undo.

## Giới hạn

| | |
|---|---|
| Có từ | 1.2.0 |
| Vai trò | owner |
| Đích | thư mục cục bộ, S3-compatible |
| Chu kỳ | 6 giờ · 12 giờ · hằng ngày · hằng tuần |
| Số bản giữ | 1–365 |
| Giới hạn upload khi import | 10 GiB |
| Đồng thời | một backup **hoặc** một restore tại một thời điểm, cho cả instance |

- **Blob đi cùng chỉ mục của nó, hoặc không đi.** Bảng chỉ mục body cache luôn
  nằm trong archive, vì các byte được khôi phục mà thiếu nó thì sẽ không bao giờ
  hạch toán hay dọn dẹp được.
- **Đích backup S3 không bao giờ mang khoá mã hoá at-rest.** Bọc archive thêm
  một lớp bằng khoá dẫn xuất từ master key của *chính* instance này sẽ khiến nó
  chỉ restore được trên đúng cái instance mà bạn đang cố khôi phục từ đó.
- **S3 được biên dịch sẵn trong các binary và container image chính thức.** Nếu
  bạn tự build mà không có build tag `s3`, đích này sẽ báo là không khả dụng —
  hãy mount bucket và dùng thư mục cục bộ.

## Nó không làm gì

- **Nó không liên tục và không gia tăng.** Mỗi lần chạy ghi ra một archive hoàn
  chỉnh mới; không có delta và không có point-in-time recovery.
- **Nó không backup máy chủ của bạn.** Biến môi trường, chứng chỉ TLS, cấu hình
  reverse proxy và thư mục plugin đều nằm ngoài phạm vi.
- **Nó không restore được một tài khoản, một hộp thư hay một lá thư.** Restore
  là tất-cả-hoặc-không-gì.
- **Nó không tự kiểm chứng.** Không có gì đọc lại archive sau khi ghi; bước 1
  của phần "Kiểm chứng một lần restore" là việc của bạn.
- **Nó không phải lưu trữ thư.** Restore trả lại cho bạn bản cache thư của
  SkimMail, vốn bị giới hạn bởi cửa sổ sync của từng tài khoản — không phải toàn
  bộ lịch sử ở nhà cung cấp mail.

## Xem thêm

- [Vận hành](Operations-vi) — backup nằm ở đâu giữa các thủ tục vận hành khác
- [Cấu hình](Configuration-vi) — mặt phẳng environment, thứ mà không archive nào
  mang theo
- [Bảo mật](Security-vi) — mã hoá at-rest, master key, và claim code
- [Người dùng và phân quyền](Users-and-roles-vi) — vì sao khu vực này chỉ dành
  cho owner

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `76610cb`
