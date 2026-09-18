[English](Troubleshooting) · **Tiếng Việt** · [中文](Troubleshooting-zh)

# Troubleshooting

Các lỗi có thật, mỗi mục theo dạng **triệu chứng → nguyên nhân → cách sửa**.
Không có gì trong trang này là giả định — mọi mục đều đến từ một báo lỗi có
thật, một mục trong changelog, hoặc một breaking change có chủ đích với cách
xử lý đúng của nó.

## `journalctl -u skimmail` không hiện gì cả

**Triệu chứng.** Bạn chạy `journalctl -u skimmail | grep 'claim code'` ngay
sau khi cài gói apt và không thấy output nào — không lỗi, chỉ trống trơn.

**Nguyên nhân.** `skimmail.service` chạy dưới một system user riêng, không
có quyền, tên `skimmail`, không phải bạn. Không có root, `journalctl` mặc
định giấu unit của user khác, và thay vì hiện code, nó in ra một dòng gợi ý
là bạn cần thêm quyền — dòng này dễ bị bỏ sót nếu bạn đang grep đúng cụm
`'claim code'` mà dòng gợi ý đó lại không chứa những chữ đó.

**Cách sửa.** Thêm `sudo`:

```bash
sudo journalctl -u skimmail | grep 'claim code'
```

Lỗi này được báo lại đủ nhiều trên bản 1.9.1 nên mọi bản sao của hướng dẫn
này mà dự án phát hành — banner sau khi cài apt, `/etc/default/skimmail`, và
chính setup wizard — giờ đều ghi rõ `sudo journalctl`. Nếu bạn đang theo một
hướng dẫn cũ hơn hoặc một trang đã cache không ghi vậy, cứ thêm `sudo` vào.

## `skimmail claim-code` không tìm thấy instance của bạn

**Triệu chứng.** Chạy lệnh claim-code bằng tay — chẳng hạn sau khi làm mất
code từ log — báo lỗi quyền truy cập, hoặc (đáng lo hơn) chạy thành công và
in ra một code mà server đang chạy từ chối khi bạn dán vào.

**Nguyên nhân.** `/etc/default/skimmail` là một systemd `EnvironmentFile`:
systemd đọc file này và truyền các biến đó cho tiến trình *chỉ khi chính
systemd khởi động unit*. Nó không bao giờ được đọc bởi một lệnh shell gõ
tương tác — nên `sudo -u skimmail skimmail claim-code`, chạy trực tiếp ở
prompt, không có `DATA_DIR` và rơi về mặc định sẵn có `./data`, tính theo
thư mục shell của bạn đang đứng lúc đó. Tuỳ quyền truy cập ở đó, việc này
hoặc lỗi hẳn, hoặc — kết quả rối hơn — âm thầm tạo một database dùng-rồi-bỏ
*ngay tại đó* và in ra một code trông hoàn toàn hợp lệ cho một instance
không phải cái đang thực sự chạy.

**Cách sửa.** Luôn truyền `--data-dir` rõ ràng cho bản cài apt:

```bash
sudo -u skimmail skimmail --data-dir /var/lib/skimmail claim-code --rotate
```

Từ 1.9.1, lệnh này cũng từ chối chạy hẳn nếu thư mục đó không chứa master
key nào, nên một đường dẫn sai giờ báo lỗi rõ ràng thay vì kết quả
sai-database-âm-thầm ở trên.

## Một subcommand gõ sai từng khởi động thêm một server thứ hai

**Triệu chứng (1.9.0 trở về trước).** Bạn gõ `skimmail claimcode` (thiếu dấu
gạch ngang) hay một lỗi gõ gần giống khác. Ban đầu không có gì rõ ràng là
sai — rồi server *thật*, vốn đang chạy sẵn, chết vì lỗi port đã bị chiếm, và
một claim code lạ hoắc xuất hiện trong log.

**Nguyên nhân.** Trước 1.9.1, các subcommand không nhận diện được rơi qua
hết mọi `if` trong bộ điều phối lệnh mà không có `else` cuối cùng nào — nên
một lỗi gõ không tạo ra lỗi, nó rơi tuốt xuống "không có command nào" và
khởi động một **server SkimMail đầy đủ thứ hai** nhắm vào bất cứ gì `./data`
resolve ra từ chỗ bạn gõ lệnh. Instance thứ hai đó tự tạo claim code riêng,
ghi vào log, rồi thất bại khi cố bind vào port mà server thật đã giữ sẵn.

**Cách sửa.** Nâng cấp lên **1.9.1 trở lên**, nơi một subcommand không nhận
diện được sẽ in usage và thoát với mã khác 0 thay vì rơi qua:

```
$ skimmail claimcode
skimmail: unknown command "claimcode"
usage: skimmail [--data-dir <path>] [command]
...
```

Nếu bạn vẫn đang dùng 1.9.0, cách giảm thiểu thực tế đơn giản là gõ
subcommand cẩn thận, và kiểm tra `systemctl status skimmail` (hoặc
`docker ps`) sau khi chạy một lệnh, để một tiến trình thứ hai lạc loài lộ ra
ngay lập tức thay vì bị phát hiện muộn.

## Cài MySQL thất bại ngay trong lần migration đầu tiên

**Triệu chứng.** Bạn trỏ setup wizard lần đầu (hoặc `bootstrap.env`) vào một
MySQL server. Nút **Test** ở bước database vẫn pass — kết nối mở bình thường
— nhưng instance sau đó không lên được, với một lỗi từ đâu đó bên trong
database driver, không nhắc gì tới migration, schema, hay bất cứ thứ gì bạn
đã cấu hình.

**Nguyên nhân.** Các file migration schema của SkimMail chứa **nhiều câu
lệnh SQL** trong một file, và MySQL driver cần tham số DSN
`multiStatements=true` mới chạy được nhiều hơn một câu lệnh mỗi lần gọi. Nút
**Test** chỉ mở kết nối rồi ping — nó không bao giờ chạy migration — nên một
DSN thiếu tham số đó pass Test rồi thất bại ngay khi migration thật chạy.

**Cách sửa.** Từ **1.9.1**, SkimMail tự đặt `multiStatements=true` lên mọi
DSN của MySQL, dù bạn có ghi hay không, nên lỗi này lẽ ra không còn xảy ra
trên bản hiện tại nữa. Nếu bạn đang gỡ lỗi một bản cài MySQL cụ thể trên
**1.9.0**, tự thêm tham số này vào DSN bằng tay:

```
mysql://user:pass@tcp(host:3306)/skimmail?multiStatements=true
```

— rồi nâng cấp khi có thể. Một điều khác nữa: MySQL được gắn nhãn
**Experimental** trong setup wizard từ 1.9.1. Không có gì bị vô hiệu hoá,
nhưng hành vi upsert theo từng dialect và full-text search trên MySQL vẫn
được ghi nhận là chưa hoàn thiện, và full-text search thực sự hoạt động
khác trên MySQL so với SQLite hay Postgres.

## S3 "Test destination" báo lỗi dù bucket vẫn khoẻ mạnh

**Triệu chứng (chỉ 1.9.0).** Settings ▸ Backup được cấu hình với một bucket
S3-compatible đang hoạt động tốt — credential đúng, bucket tồn tại và chạm
tới được — nhưng bấm **Test destination** vẫn báo lỗi.

**Nguyên nhân.** 1.9.0 thêm việc validate blob storage key, và probe kiểm
tra khả năng chạm tới cho **Test** lại dùng đúng một tên key cố định
(`__skimmail_probe__`) mà chính quy tắc validate mới đó từ chối vì nó bắt
đầu bằng dấu gạch dưới. Lệnh `Stat` của probe trả về "invalid key" thay vì
"not found" như mong đợi, và nút Test báo đó là một lần test thất bại — với
một bucket chưa từng thật sự không chạm tới được.

**Cách sửa.** Nâng cấp lên **1.9.1**, bản này dùng một probe key riêng
(`blob.ProbeKey`) được chọn sao cho vượt qua đúng quy tắc validate mà nó
đang được dùng để test. Không có gì cần cấu hình khác ở phía bạn — bucket
vẫn ổn suốt từ đầu.

## Một tài khoản hiện "Degraded"

**Triệu chứng.** Một tài khoản đang chạy tốt bỗng ngừng sync và hiện
**Degraded** ở Settings ▸ Accounts hay bảng Sync Health, và thư ngừng về
cho tài khoản đó.

**Nguyên nhân — hầu như luôn có chủ đích, từ 1.8.0.** Nếu tài khoản đó
(trực tiếp, hoặc qua group của nó) được gán vào một proxy, WireGuard tunnel
hay relay, và egress đó bị tắt — hoặc bị xoá, hoặc cấu hình của nó hỏng —
tài khoản **không** rơi về kết nối trực tiếp. Nó fail closed: lần sync thất
bại với lỗi kiểu `egress N is disabled`, lỗi đó được ghi lại, và tài khoản
hiện Degraded cho tới khi egress trở lại hoặc bạn đổi thứ tài khoản đang
dùng.

Đây là một thay đổi hành vi có chủ đích, breaking, từ **1.8.0**. Trước đó,
một tài khoản có proxy/VPN bị tắt sẽ âm thầm bắt đầu kết nối *trực tiếp* —
nghĩa là mail server của bạn đột nhiên thấy traffic của tài khoản đó đến từ
IP nhà bạn hay server của bạn thay vì tunnel lẽ ra nó phải đi qua, mà không
có gì báo cho bạn biết chuyện đó đã xảy ra. Degraded là phiên bản hiển thị,
ồn ào, của đúng cái lỗi mà một proxy hay tunnel tồn tại để ngăn chặn.

**Cách sửa.** Quyết định một cách có chủ đích:

- Nếu egress nên trở lại, bật lại nó (hoặc sửa cấu hình của nó) ở Settings ▸
  Connections — tài khoản tự phục hồi.
- Nếu bạn thật sự muốn tài khoản này kết nối trực tiếp, mở tài khoản đó và
  tự đặt connection của nó thành **Direct**. SkimMail sẽ không bao giờ tự ý
  chọn điều đó thay bạn.

## Ảnh vẫn vỡ sau khi bạn bấm Show images

**Triệu chứng.** Bạn bấm **Show images** và một phần hoặc toàn bộ ảnh hiện ra
là dấu ảnh vỡ của trình duyệt.

**Trước 1.18.0, chuyện này xảy ra với mọi thư, mọi lần, bất kể các nguyên
nhân bên dưới.** Frame của khung đọc bị khoá theo cách cũng tước luôn session
của bạn khỏi mọi request lấy ảnh nó gửi đi, nên lượt lấy luôn thất bại với
"chưa đăng nhập" trước cả khi server của SkimMail kịp thử ảnh của người gửi.
Đã sửa ở 1.18.0 (SKIMMAIL-209). Nếu bạn đang ở bản cũ hơn, nâng cấp chính là
cách sửa; các nguyên nhân bên dưới chưa quan trọng, vì chưa có gì vượt qua
được lượt thất bại đầu tiên đó. Các lượt thất bại giờ cũng được ghi log, kèm
nguyên nhân và host của ảnh (không bao giờ ghi địa chỉ đầy đủ) — trước bản
này không có gì được ghi lại cả.

**Ở 1.18.0 trở lên, có gì đó đã từ chối tấm ảnh**, và dấu đó là cố ý —
SkimMail không bao giờ trả về một pixel trắng, vì pixel trắng thì không phân
biệt được với một tracking pixel đã tải thành công. Các ứng viên thường gặp
là:

- **Định dạng.** Chỉ PNG, JPEG, GIF, WebP, BMP và ICO được phục vụ. **SVG
  luôn bị từ chối** (nó là document và có thể mang script), còn **AVIF bị từ
  chối** vì bộ sniff nội dung của Go không nhận ra nó — cho qua tức là tin vào
  nhãn của chính người gửi.
- **Kích thước hoặc thời gian.** Quá 5 MiB, hoặc chậm hơn 10 giây.
- **Địa chỉ nằm trong mạng của bạn.** Loopback, private, link-local và địa chỉ
  metadata đều bị từ chối ngay cả khi bạn đã yêu cầu hiện ảnh.
- **Egress.** Ảnh được lấy qua chính egress của account đó. Nếu đường đó đang
  hỏng thì lượt lấy hỏng theo; và nếu egress là proxy HTTP từ chối CONNECT
  trên cổng 80 thì ảnh `http://` thuần hoàn toàn không lấy qua đó được.
- **Từ tấm thứ 201 trở đi** trong một lá thư, hoặc ảnh trỏ bằng địa chỉ tương
  đối hay nhúng trong thư (`cid:`) — những thứ đó bị giữ lại và không bao giờ
  hiện.

**Cách sửa.** Nếu là từ chối vì định dạng thì không có gì để cấu hình; tấm ảnh
đó sẽ không về. Với mọi trường hợp còn lại, kiểm tra connection của account
trong Settings ▸ Connections, và đọc
[Ảnh từ xa trong thư](Feature-Remote-images-vi) để biết đủ danh sách giới hạn.

## Dung lượng đĩa không giảm sau khi nâng lên 1.11.0

**Triệu chứng.** 1.11.0 nói là có dọn rác nội dung thư đã cache, nhưng thư mục
dữ liệu hoặc bucket vẫn to y như cũ.

**Nguyên nhân.** Hai lý do khác nhau, tuỳ storage engine của bạn:

- **Trên S3, không có gì bị xoá tự động cả.** Lượt chạy một lần ở lần khởi
  động đầu tiên của 1.11.0 chỉ đếm những object không lá thư nào nhận là của
  mình rồi dừng ở đó, vì bucket ấy có thể đang chứa cả archive backup của bạn.
  Dòng log lúc khởi động kết thúc bằng `needs_purge=true`.
- **Trên filesystem, blob mồ côi bị xoá** bởi chính lượt chạy một lần đó,
  nhưng *trần dung lượng* thì áp một cách lười: một lượt dọn cưỡi lên một
  request bình thường sau khi đã cache thêm khoảng 64 MiB nội dung mới. Vì vậy
  một instance nằm không sẽ ở trên trần cho tới khi có người mở thư.

**Cách sửa.** Trên S3, và chỉ khi bạn chắc chắn bucket không chứa gì ngoài
cache của SkimMail, hãy chạy lệnh purge thủ công: **Settings ▸ Security ▸ Cache
nội dung thư ▸ Dọn phần không rõ chủ** (chỉ `owner`). Nút này có từ **1.11.1**;
trên 1.11.0 vẫn việc đó nhưng chỉ có ở API:

```bash
curl -sS -b /tmp/skim.cookies -X POST http://localhost:8080/api/settings/cache/purge
```

Trên filesystem, hãy đọc dòng `reconciled body cache` trong log khởi động
trước khi kết luận là chẳng có gì xảy ra. Chi tiết cho cả hai:
[Cache nội dung thư](Feature-Message-body-cache-vi).

## Hoá ra nội dung thư đã cache không hề được mã hoá

**Triệu chứng.** Bạn đặt `BLOB_ENCRYPT` trên một instance 1.11.0, tin rằng mã
hoá at-rest cho nội dung thư đang bật, nhưng thực tế thì không.

**Nguyên nhân.** 1.11.0 so giá trị với đúng chữ `true`. Mọi giá trị khác — `1`,
`yes`, `on`, `TRUE` — đều bị đọc ra *tắt*, nên chính hành động xác nhận setting
lại là hành động tắt nó đi. **1.11.1** đảo ngược quy tắc: giờ chỉ `false`, `0`,
`no` và `off` mới tắt, còn mọi giá trị khác đều để mã hoá bật.

**Cách sửa.** Nâng lên 1.11.1 hoặc mới hơn. Việc đó sửa cho các lần ghi mới,
nhưng không có gì được ghi đè tại chỗ, nên nội dung thư đã cache trong giai
đoạn bị ảnh hưởng vẫn nằm nguyên không mã hoá cho tới khi rời khỏi cache. Để
đẩy chúng ra, hạ **Giới hạn dung lượng** hoặc **Giữ trong** ở **Settings ▸
Security ▸ Cache nội dung thư**, lưu lại, rồi đặt về giá trị bạn muốn — nội
dung bị đẩy ra sẽ được lấy lại từ máy chủ thư và cache lại, lần này đã niêm
phong. Dù thế nào cũng không mất gì: một nội dung bị dọn là một cache miss,
không phải một lá thư bị xoá. Xem
[Cache nội dung thư](Feature-Message-body-cache-vi).

## Trên instance nhiều người dùng, Reset groups xoá group của tất cả mọi người

**Triệu chứng.** Có người bấm **Reset groups** và mọi user trên instance đều
mất group, không chỉ riêng người đã bấm. Cùng thời kỳ và cùng gốc rễ: snooze
hay pin của người này rơi vào thư của người kia, một device nhận push biến mất
khỏi tài khoản người khác, và số đếm split-inbox cao bất thường vì nó đếm cả
thư của mọi người.

**Nguyên nhân.** Năm thao tác ra mắt ở 1.10.0 được chặn theo *vai trò* nhưng
không chặn theo *chủ sở hữu*. Bước kiểm tra vai trò trả lời "người này có được
gọi route này không"; không có gì kiểm tra "câu lệnh này chạm vào dòng dữ liệu
của ai". `ResetGroups` là cái tệ nhất, vì các câu lệnh của nó hoàn toàn không
mang điều kiện chủ sở hữu nào.

**Cách sửa.** Nâng lên **1.14.0**. 1.12.0 sửa năm lỗ đó; 1.13.0 sửa **thêm sáu
lỗ nữa** cùng hình dạng, trong đó có việc tìm kiếm trả về tiêu đề và người gửi
của mọi tài khoản cho bất kỳ ai đăng nhập được. Giờ tất cả đều mang điều kiện
chủ sở hữu, và mỗi cái đều có một test sẽ đỏ nếu điều kiện bị gỡ. Không có thay
đổi cấu hình nào và cũng không có cách lách trên bản cũ hơn — nếu instance của
bạn có nhiều hơn một người đăng nhập thì đây không phải bản nâng cấp tuỳ chọn.
**Instance một người dùng chưa bao giờ bị ảnh hưởng**, vì không có user thứ hai
nào để vươn sang. Group đã bị xoá thì không lấy lại được, trừ khi khôi phục từ
[backup](Operations-vi). Xem
[Người dùng và phân quyền](Users-and-roles-vi).

## Nâng lên 1.13.0 xong máy chủ không boot (trùng khoá ở bảng `senders`)

**Triệu chứng.** Gói cài đặt xong xuôi rồi **SkimMail không lên**. Đây không
phải khởi động chậm hay một tính năng bị hỏng: tiến trình thoát ngay trong lúc
khởi động, trước cả khi mở cổng. Với systemd thì unit chuyển sang `failed`
(`systemctl status skimmail`); với Docker thì container thoát và restart policy
đưa nó vào vòng lặp. `/healthz` không trả lời gì cả, vì không có gì đang lắng
nghe.

Dòng cuối trong log nêu tên migration `0016_sender_user_backfill.sql` kèm lỗi
trùng khoá trên bảng `senders`:

```
open store err="run migrations: store: migration 0016_sender_user_backfill.sql: UNIQUE constraint failed: senders.user_id, senders.email"
```

Đó là câu chữ của SQLite. Cùng lỗi đó trên **PostgreSQL** đọc là `duplicate key
value violates unique constraint "senders_pkey"`, còn trên **MySQL** là
`Error 1062: Duplicate entry '…' for key 'PRIMARY'`. Cả ba là cùng một vấn đề;
bản phát hành đưa migration đó xuống cả ba engine y hệt nhau.

**Khởi động lại không giúp được gì, và cũng không làm mọi thứ tệ hơn.** Một
migration chỉ được ghi nhận là đã áp dụng sau khi transaction của nó commit,
nên mỗi lần khởi động đều chạy lại 0016, đụng đúng chỗ trùng khoá đó, rollback
rồi thoát. Bạn khởi động lại bao nhiêu lần cũng được: database vẫn y nguyên như
1.12.0 để lại.

**Nguyên nhân.** Migration đó nhận nuôi những dòng người gửi được lưu mà không
có chủ — đúng các mute/VIP mà 1.13.0 đi cứu — bằng cách chuyển chúng sang user
đầu tiên. Bảng `senders` khoá theo (chủ sở hữu, địa chỉ), và hoàn toàn có thể
tồn tại hai dòng cho cùng một địa chỉ: một dòng ghi không có chủ (mute hoặc VIP
đặt trong khoảng 1.10.0–1.12.0) và một dòng ghi *có* chủ (lựa chọn về ảnh, hoặc
URL unsubscribe được cache khi bạn bấm nút unsubscribe một chạm — cả hai đường
này luôn ghi đúng chủ sở hữu). Chuyển dòng thứ nhất đè lên dòng thứ hai là đụng
khoá.

Cách dễ dính nhất lại là cặp thao tác bình thường nhất: bạn unsubscribe một
newsletter rồi mute người gửi đó, hoặc bạn chọn *Luôn* / *Không bao giờ nhận ảnh
từ người này* cho một người mà bạn cũng đã mute.

**Cách sửa — nâng lên 1.14.0.** Migration đã được sửa nằm ở bản đó, và nó tự dọn
tình huống này: gộp các cờ mắc kẹt vào dòng đã tồn tại, xoá phần thừa, rồi mới
nhận nốt phần còn lại. Cài 1.14.0 và khởi động dịch vụ. Instance đang kẹt sẽ chạy
xong migration ngay ở lần khởi động đầu tiên và không mất mute hay VIP nào. Không
cần dọn gì trước, vì chưa có gì từng bị áp dụng dở dang.

**Nếu chưa nâng cấp được ngay**, quay về 1.12.0 là chạy lại được lập tức — cài
lại gói cũ, hoặc chạy lại tag container cũ, instance sẽ lên như trước.

Toàn bộ phần dưới đây chỉ dành cho hai tình huống: kiểm *trước khi* nâng cấp xem
mình có dính hay không, và sửa tay nếu buộc phải ở lại 1.13.0. Trên 1.14.0 bạn
không cần đến chúng.

Để biết mình có dính hay không — tốt nhất là *trước khi* nâng cấp — hỏi thẳng
database. Câu này chỉ đọc, an toàn với instance đang chạy:

```sql
SELECT email FROM senders WHERE user_id = 0 AND email IN (
  SELECT email FROM senders WHERE user_id = (SELECT COALESCE(MIN(id), 1) FROM users));
```

Mỗi địa chỉ nó in ra là một va chạm; không in ra gì nghĩa là bạn sẽ không dính.

Nếu bạn muốn tự vá để đi tiếp, **hãy backup trước** (Settings ▸ Backup, hoặc
dừng service rồi copy `DATA_DIR`), sau đó gộp các cờ mồ côi vào dòng đã có chủ
rồi xoá phần thừa:

```sql
UPDATE senders SET
  muted = CASE WHEN email IN (SELECT email FROM (SELECT email FROM senders WHERE user_id = 0 AND muted = 1) t) THEN 1 ELSE muted END,
  vip   = CASE WHEN email IN (SELECT email FROM (SELECT email FROM senders WHERE user_id = 0 AND vip   = 1) t) THEN 1 ELSE vip   END
WHERE user_id = (SELECT COALESCE(MIN(id), 1) FROM users);

DELETE FROM senders WHERE user_id = 0 AND email IN (
  SELECT email FROM (SELECT email FROM senders WHERE user_id = (SELECT COALESCE(MIN(id), 1) FROM users)) t);
```

Hai câu này giữ nguyên mọi mute, VIP, lựa chọn về ảnh và URL unsubscribe bạn
đang có. Khởi động 1.13.0 sau đó, migration sẽ không còn gì để đụng khoá nữa.

**Hai câu lệnh trên đã được kiểm tới đâu:** câu phát hiện và câu vá đã chạy trên
**cả ba engine** — SQLite, **PostgreSQL 16** và **MySQL 8.4**, hai cái sau trên
máy chủ thật chứ không phải mô phỏng. Ở cả ba, câu phát hiện chỉ ra đúng cùng một
địa chỉ va chạm, câu vá chạy sạch, và migration của 1.13.0 sau đó **hoàn tất** thay
vì hỏng — giữ nguyên mọi mute, VIP, quyết định ảnh và unsubscribe URL, không đụng
vào hàng của người dùng khác.

Tính khả chuyển là cố ý: lớp bọc `SELECT … FROM (…) t` bên trong là vì MySQL không
cho đọc trực tiếp bảng mà nó đang UPDATE hay DELETE, còn alias `t` là vì PostgreSQL
bắt buộc phải có.

Dù vậy vẫn cứ sao lưu. Đây là thư của bạn, các câu lệnh do tay người chạy, và một
câu lệnh đã được kiểm không đồng nghĩa với một người gõ đã được kiểm.

## Sau khi nâng cấp, Settings ▸ Security hiện những người gửi bạn không nhận ra

**Triệu chứng.** Bạn nâng một instance **nhiều người dùng** lên 1.13.0, mở
Settings ▸ Security, và danh sách mute/VIP mới có những địa chỉ bạn chưa từng
mute.

**Nguyên nhân.** Trước 1.13.0, mute được ghi mà không thuộc về ai cả. Khi nâng
cấp thì phải gán những dòng đó cho một ai đó, nếu không các mute sẽ ngừng hoạt
động, mà chủ sở hữu gốc thì chưa bao giờ được ghi lại — nên tất cả rơi vào user
đầu tiên trên instance. Nếu đó là bạn, bạn vừa thừa kế mute của mọi người.

**Cách sửa.** Gỡ những dòng không phải của bạn ngay tại panel đó: mỗi dòng đều
có nút bỏ mute / bỏ VIP. Không có gì khác bị ảnh hưởng — mute chỉ ẩn thư, chưa
bao giờ xoá thư nào.

Trên bản cài một người dùng thì chuyện này không xảy ra: user đầu tiên là bạn,
và đó vốn là mute của bạn.

## Mọi tài khoản Gmail hoặc Outlook cần kết nối lại sau khi nâng cấp lên 1.18.0

**Triệu chứng.** Sau khi nâng cấp, những hộp thư đang sync bình thường dưới
một lượt đăng nhập Gmail hoặc Outlook bắt đầu lỗi, hoặc xuất hiện màn
re-authenticate ở nơi bạn không ngờ tới.

**Nguyên nhân.** Không phải bug — một thay đổi có chủ đích và gây gián đoạn.
Các bản trước xin Google và Microsoft những quyền dành cho web API của họ,
thứ mà chính mail server của họ từ chối; 1.18.0 sửa lại thành đúng scope mỗi
provider ghi tài liệu cho IMAP. Một lượt đăng nhập được cấp dưới scope cũ
không nâng cấp tại chỗ được.

**Cách sửa.** Kết nối lại từng tài khoản Gmail hoặc Outlook một lần —
Settings ▸ Accounts ▸ tài khoản đó ▸ **Re-authenticate**. Nó đưa bạn về màn
hình đồng ý của provider và cập nhật đúng tài khoản bạn đã có, thay vì tạo
bản trùng. Nếu tài khoản đã bị auto-stop vì lỗi lặp lại, kết nối lại cũng làm
nó chạy tiếp — trước 1.18.0 (SKIMMAIL-201), lưu một lượt đăng nhập mới không
gỡ trạng thái dừng đó, nên tài khoản trông như chưa hề động tới dù đăng nhập
có vẻ đã thành công.

## Đăng nhập Google xong, nhưng hộp thư không bao giờ sync

**Triệu chứng.** Add Account ▸ Google (hoặc Microsoft) hoàn tất bình thường,
một tài khoản xuất hiện trong danh sách, và mọi lượt sync từ đó tới nay đều
lỗi — thường với thông báo kiểu "provider not configured".

**Nguyên nhân (trước 1.18.0, SKIMMAIL-198).** OAuth credential nhập qua
Settings ▸ About ▸ Setup health ▸ OAuth, hoặc đặt bằng `skimmail config set`,
tới được server đang chạy nhưng chưa bao giờ tới được daemon sync nền — daemon
này đã cache một bản config riêng lúc boot và chưa bao giờ refresh lại. Bản
thân lượt đăng nhập thực sự thành công; sync bằng nó thì không. Đây là lời
giải thích khả dĩ nhất nếu đăng nhập Gmail chưa bao giờ chạy trên instance của
bạn — nó chỉ từng chạy khi client id và secret tới từ biến môi trường, thứ
daemon có đọc lúc boot.

**Cách sửa.** Nâng lên 1.18.0. Không cần làm gì thêm cho phần này; daemon giờ
nhận thay đổi config ngay khi được lưu.

## Lưu một setting trong Settings ▸ About lặng lẽ xoá luôn những cái khác

**Triệu chứng.** Bạn lưu một OAuth client ID (hoặc chạy `skimmail config
set`), và sau đó public URL, base path, trusted origins, hoặc "trust proxy
headers" của bạn trống hoặc tắt — những setting bạn không hề đụng tới trong
request đó.

**Nguyên nhân (trước 1.18.0, SKIMMAIL-199).** Một lượt lưu chỉ cung cấp vài
field lại bị xử lý như thể mọi field request không nhắc tới phải bị reset,
thay vì giữ nguyên. Điều này vô hình bất cứ khi nào các giá trị đó tới từ
environment thay vì DB, vì Plane 1 luôn thắng ở đó bất kể database chứa gì —
xem [Configuration](Configuration-vi).

**Cách sửa.** Nâng lên 1.18.0 và nhập lại bất cứ thứ gì đã bị xoá. Lưu một
field giờ giữ nguyên mọi field khác đúng như trước.

## Một lượt đăng nhập Gmail hoặc Outlook thất bại mà không báo lỗi gì cả

**Triệu chứng (trước 1.18.0).** Bạn bấm **Continue with Google** hoặc
**Continue with Microsoft**, chính màn hình của provider từ chối đăng nhập —
bạn bấm Cancel, code đã hết hạn, giới hạn tài khoản của bạn đã đầy, hoặc một
trong vài lý do khác — và SkimMail quay lại y hệt như lúc bạn rời đi. Không
tài khoản nào xuất hiện, và không gì trên màn hình nói rằng có chuyện gì đã
xảy ra.

**Nguyên nhân.** Server đã biết chính xác lý do: handler xử lý callback phân
loại tám kết quả khác nhau và gửi lý do về trên URL trả về dưới dạng
`?oauth_error=<reason>`. Không gì trong giao diện từng đọc tham số đó.

**Đã sửa ở 1.18.0 (SKIMMAIL-206).** Bảy lý do giờ hiện thành câu riêng của
chúng: bạn bấm Cancel hoặc một quản trị viên trên tài khoản đó chặn ứng dụng;
lượt đăng nhập đã hết hạn hoặc đã dùng rồi; provider không trả về authorization
code; provider từ chối exchange; provider không chịu nói hộp thư là địa chỉ
nào; giới hạn tài khoản của gói bạn đã đầy; hoặc — khác hẳn những cái còn lại,
vì thử lại cũng vô ích — đăng nhập đã thành công mà tài khoản vẫn không lưu
được, trường hợp này hãy kiểm tra storage và log của server. Mọi thứ khác, kể
cả một mã do provider bịa ra hay một mã cài vào một link ai đó gửi cho bạn, sẽ
hiện kèm đúng mã đó để bạn tìm kiếm — nhưng chỉ khi nó trông như một mã ngắn
chứ không phải một câu, để không ai dựng được một link khiến chữ hiện ra như
thể chính SkimMail viết ra nó.

## Một tài khoản Gmail hoặc Outlook bạn đã kết nối bị mất

**Triệu chứng.** Bạn thêm hộp thư bằng **Sign in with Google** hoặc **Sign in
with Microsoft**, màn hình cấp quyền chạy xong — mà tài khoản không có trong
danh sách. Hai người kết nối cùng một hộp thư thì lượt sau thay chỗ lượt trước.

**Nguyên nhân.** Từ 1.10.0 đến 1.12.0, đường OAuth lưu tài khoản mà không ghi
chủ sở hữu. Danh sách tài khoản chỉ hiện những tài khoản bạn sở hữu, nên nó
không hiện gì; còn daemon sync nền chạy ngoài mọi phạm vi user, nên nó vẫn cần
mẫn kéo thư của hộp thư đó về một dòng không ai nhìn thấy.

**Cách sửa.** Nâng lên **1.14.0** rồi kết nối lại hộp thư — luồng cấp quyền giờ
ghi đúng chủ sở hữu và tài khoản sẽ hiện ra. Hai người kết nối cùng một hộp thư
thì mỗi người có một tài khoản riêng.

**Điều nâng cấp không làm** là nhận nuôi những tài khoản đã lỡ tạo kiểu đó.
Không có migration nào cho chúng: dòng vô hình vẫn nằm đó, vẫn sync, và vẫn bị
tính vào giới hạn số tài khoản của bậc bạn đang dùng — nên nếu Accounts báo bạn
đã chạm giới hạn trong khi hiện ít hộp thư hơn thế, đây là lý do. Ở 1.13.0, xoá
nó cần truy cập trực tiếp database; không có cách nào trong sản phẩm chạm tới
một dòng không thuộc về ai.

## "Tìm trên máy chủ chạy từng hộp thư một"

**Triệu chứng.** Bạn bấm tab **Máy chủ** dưới ô tìm kiếm khi đang ở hộp thư hợp
nhất, và thay vì kết quả thì nhận một dòng thông báo kèm một hàng nút tài khoản.

**Nguyên nhân.** Tầng máy chủ mở một kết nối tới mail server và tìm trong INBOX
của tài khoản đó. Với hộp thư hợp nhất thì sẽ là mỗi tài khoản một kết nối, nên
SkimMail không làm.

**Cách sửa.** Bấm một trong các nút tài khoản trong thông báo — nó chuyển sang
tài khoản đó và chạy lại đúng câu tìm kiếm ở chế độ máy chủ. Hoặc chọn tài khoản
ở sidebar trước rồi hãy tìm.

Thông báo này mới có ở **1.13.0**. Trước đó, tab Máy chủ ở hộp thư hợp nhất trông
vẫn hoạt động nhưng lặng lẽ chỉ trả kết quả từ cache — tức là trả lời một câu
hỏi khác. Xem [Tìm kiếm](Feature-Search-vi).

## Chuyển vào thư mục bị lỗi, hoặc hiện sai danh sách thư mục

**Triệu chứng.** Bạn bấm **Chuyển vào thư mục** ở khung đọc và danh sách thư mục
không giống thư mục của lá thư đang mở — hoặc bạn chọn một thư mục và lệnh
chuyển thất bại, lá thư quay lại danh sách.

**Nguyên nhân.** Bộ chọn liệt kê thư mục của tài khoản **đang chọn ở sidebar**.
Ở hộp thư hợp nhất, hoặc ở view [Đã gắn sao](Feature-Starred-vi), lá thư bạn mở
có thể thuộc một tài khoản khác, và thư mục bạn chọn có thể không tồn tại trên
server của nó. SkimMail chỉ xoá bản cache sau khi mail server chấp nhận lệnh
chuyển, nên một lệnh bị từ chối không thay đổi gì cả.

**Cách sửa.** Chọn đúng tài khoản của lá thư ở sidebar trước, rồi mở thư và
chuyển. Xem [Chuyển vào thư mục](Feature-Move-to-folder-vi).

## Mở khoá xong lại thấy "Your first mailbox" thay vì hộp thư của bạn

**Triệu chứng (từ 1.9.0 đến 1.16.1).** Màn hình khoá bật lên, và trước khi
bạn gõ passcode thì trang được tải lại — bạn nhấn F5, trình duyệt cho tab
ngủ, laptop thức dậy, hoặc bạn chỉ đơn giản mở lại app. Gõ passcode xong,
thay vì hộp thư bạn lại thấy màn hình lần-đầu "Your first mailbox", trên một
instance đang có rất nhiều thư. Chỉ có tải lại trang lần nữa mới sửa được.

**Nguyên nhân.** Lock khi rảnh đã được server thực thi từ 1.9.0: trong lúc
session đang khoá, mọi route API — trừ một vài route — đều trả `423 Locked`,
kể cả route liệt kê hộp thư của bạn. Trước 1.16.2, code phía client nạp danh
sách account bắt mọi lỗi — kể cả `423` đó — và ghi lại thành "bạn có 0 hộp
thư", đúng là trạng thái vẽ ra màn hình setup. Component hiển thị thư của bạn
cố tình không bao giờ unmount (để unlock không làm mất vị trí cuộn hay một
bản nháp đang mở), và cũng chính vì thế không có gì tự chạy lại lượt nạp đó —
chỉ tải lại toàn trang mới khởi động lại được, nên triệu chứng trông giống
một lỗi hiển thị hơn là một vấn đề của lock.

Cùng một lỗi — một request thất bại bị ghi lại thành rỗng thay vì thành thất
bại — xuất hiện ở nhiều chỗ khác cùng lúc: một lượt tải thư thất bại vẽ ra
"Inbox Zero", một danh sách folder thất bại thì biến mất thay vì báo lỗi,
danh sách phiên đăng nhập ở Settings ▸ Security có thể nói "không có phiên
nào đang hoạt động" trong khi bạn đang đọc nó từ chính bên trong một phiên,
và setup hub có thể báo chưa kết nối hộp thư nào trên một instance đang có
nhiều hộp thư. Không cái nào trong số này cần đến lock mới kích hoạt được —
bất kỳ kết nối bị rớt hay lỗi 5xx nào trong lúc một trong các danh sách này
đang tải cũng cho ra cùng một câu trả lời sai và im lặng như vậy.

**Cách sửa.** Nâng cấp lên **1.16.2**. Danh sách hộp thư — và mọi danh sách
khác bị ảnh hưởng — giờ phân biệt "bị từ chối" khác "rỗng" khác "vẫn đang
tải", và một `423` từ một session đang khoá luôn đi tới lớp phủ khoá thay vì
một màn lỗi. Ngay khi bạn mở khoá, danh sách hộp thư được nạp lại tự động;
bạn không cần tải lại trang nữa. 1.16.2 cũng khép lại một lỗ hổng liên quan:
trước đây một session bị khoá chỉ khoá đúng cái tab đã kích hoạt nó, nên một
tab thứ hai đang mở vẫn hiển thị thư của bạn mà không có lớp phủ nào cả — xem
[Bảo mật](Security-vi#screen-lock) để biết các tab giờ đồng bộ với nhau ra
sao, và vì sao một lỗi server lúc khởi động (5xx) không còn hiện ra như màn
đăng nhập nữa. Hành vi cũ không có rủi ro mất dữ liệu — tải lại trang luôn
khôi phục được — và không có gì cần dọn dẹp sau khi nâng cấp.

## Thêm hai mục nữa, liên quan gần

**Restore một backup lại hỏi claim code.** Một backup không mang theo
credential nào — hoặc restore lên một target hoàn toàn mới — đưa instance
về lại trạng thái setup lần đầu, và một claim code mới được tự tạo và in ra
log như một phần của quá trình restore. Đây là chủ đích: một bản release cũ
hơn từng coi "code đã dùng hết" là "đã claim rồi", điều này để bất kỳ ai
hoàn tất setup trên một instance vừa restore mà không cần code nào cả. Đọc
code mới theo đúng cách như lần cài đầu tiên (xem [Installation](Installation-vi)).

**Server từ chối khởi động với thông báo "database is locked".** Điều này
nghĩa là `KEY_PROVIDER=passphrase` đang được đặt nhưng unlock secret bị
thiếu hoặc sai — kiểm tra `SKIMMAIL_UNLOCK_PASSPHRASE` /
`SKIMMAIL_UNLOCK_PASSPHRASE_FILE`, hoặc chạy `skimmail rekey` nếu bạn cần
đặt một secret mới. SkimMail từ chối khởi động thay vì chạy mà không giải
mã được credential của chính nó — xem [Security](Security-vi) để biết
`KEY_PROVIDER` thực sự bảo vệ gì.

---

SkimMail · skimmail@base101.app · 2026-09-18 · commit `f525934`
