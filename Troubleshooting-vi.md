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

**Nguyên nhân.** Dấu đó là cố ý — SkimMail không bao giờ trả về một pixel
trắng, vì pixel trắng thì không phân biệt được với một tracking pixel đã tải
thành công. Có gì đó đã từ chối tấm ảnh, và các ứng viên thường gặp là:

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

**Cách sửa.** Nâng lên **1.12.0**, nơi cả năm đều mang điều kiện đó và mỗi cái
đều có một test sẽ đỏ nếu điều kiện bị gỡ. Không có thay đổi cấu hình nào và
cũng không có cách lách trên bản cũ hơn — nếu instance của bạn có nhiều hơn một
người đăng nhập thì đây không phải bản nâng cấp tuỳ chọn. **Instance một người
dùng chưa bao giờ bị ảnh hưởng**, vì không có user thứ hai nào để vươn sang.
Group đã bị xoá thì không lấy lại được, trừ khi khôi phục từ
[backup](Operations-vi). Xem
[Người dùng và phân quyền](Users-and-roles-vi).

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

SkimMail · skimmail@base101.app · 2026-09-13 · commit `59e3951`
