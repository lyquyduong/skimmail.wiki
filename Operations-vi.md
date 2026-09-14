[English](Operations) · **Tiếng Việt** · [中文](Operations-zh)

# Vận hành

Chạy SkimMail sau khi đã cài: giữ dữ liệu an toàn, nhìn được nó đang làm gì,
cập nhật nó, và hiểu những gì nó tự làm trên đĩa mà không cần ai bảo.

Mọi màn hình nhắc ở đây đều là màn hình **có thật** trong bản đã phát hành. Chỗ
nào chưa có giao diện, trang này nói thẳng và đưa lệnh thay thế.

## Mọi thứ nằm ở đâu

Một thư mục duy nhất, `DATA_DIR` — với gói apt là `/var/lib/skimmail`:

| Đường dẫn | Là gì |
| --- | --- |
| `skimmail.db` | Cơ sở dữ liệu: tài khoản, header thư, rule, cài đặt |
| `blobs/` | Nội dung thư đã cache (xem [Cache nội dung thư](Feature-Message-body-cache-vi)) |
| `master.key` | Khoá mã hoá mọi mật khẩu tài khoản đang lưu |
| `plugins/` | Plugin runtime, tải về khi cần |

**Mất `master.key` là không cứu được.** Mọi mật khẩu tài khoản trong cơ sở dữ
liệu đều mã hoá bằng nó, và từ 1.11.0 nội dung thư đã cache cũng vậy. Một cơ sở
dữ liệu không có khoá không phải là instance bị suy giảm — nó là instance
**không đọc được**. Bản sao lưu nào đáng giá thì phải chứa cả hai; sao lưu mỗi
`skimmail.db` gần như vô nghĩa.

Chiều ngược lại cũng đúng, và đây là chỗ người ta hay làm sai khi dọn dẹp: xoá
`master.key` mà giữ cơ sở dữ liệu là trạng thái **tệ nhất** trong ba khả năng.
Xoá cả `DATA_DIR` hoặc không xoá gì.

## Sao lưu và phục hồi

**Settings ▸ Backup.** Một bản sao lưu là một archive duy nhất chứa cơ sở dữ
liệu, blob, và master key. Đích đến là một thư mục cục bộ hoặc một bucket tương
thích S3. Đặt mật khẩu thì archive được mã hoá bằng mật khẩu đó; để trống thì
không.

Phục hồi là **thay thế** instance: mọi bảng bị xoá sạch rồi nạp lại, và mọi
phiên đăng nhập bị huỷ nên ai cũng phải đăng nhập lại. Bí mật được mã hoá lại
từ khoá của archive sang khoá của máy đích trên đường vào — đó chính là thứ cho
phép một archive phục hồi lên máy chưa từng thấy master key gốc.

Hai điều nên biết trước khi cần tới:

- **Archive không bao giờ được mã hoá bằng khoá at-rest của chính instance.**
  Nếu có, archive sẽ chỉ phục hồi được lên đúng cái máy đã tạo ra nó — đúng cái
  máy bạn không còn. Thứ bảo vệ archive là mật khẩu bạn đặt.
- **Thử đích đến trước khi tin nó.** Nút bên cạnh phần cài đặt đích chạy một
  lượt đi-về thật vào đúng bucket thật.

## Log

**Settings ▸ Logs.** Mức log chỉnh được lúc chạy — đổi là có hiệu lực ngay,
không cần khởi động lại. Ghi log ra file kèm xoay vòng là tuỳ chọn; khi tắt,
log đi vào journal:

```
sudo journalctl -u skimmail -f
```

Nhớ `sudo`. Thiếu nó bạn sẽ thấy journal rỗng hoặc thiếu chứ **không** thấy lỗi
— đọc lên cứ như "chẳng có gì xảy ra", trong khi thực ra bạn không được phép
xem.

## Cập nhật

**Settings ▸ Updates.** SkimMail kiểm tra một release feed và có thể tự cập
nhật tại chỗ. Chữ ký minisign của binary tải về được xác minh **trước khi** thay
thế bất cứ thứ gì, và **binary ship không kèm khoá xác minh thì chỉ dừng ở mức
thông báo** — nó báo có bản mới rồi từ chối cài, thay vì cài một thứ nó không
kiểm được.

Đường apt vẫn như thường:

```
sudo apt update && sudo apt install --only-upgrade skimmail
```

Báo "Unable to locate package" ngay sau một bản phát hành hầu như luôn là do
index cục bộ cũ, không phải publish hỏng. Chạy `sudo apt update` trước.

## Plugin

**Settings ▸ Plugins.** Các tính năng egress và tunnel ship dưới dạng plugin
runtime thay vì biên dịch thẳng vào, để binary gốc nhẹ. Trình quản lý cài, cập
nhật và gỡ chúng bằng cách đối chiếu với một manifest đã ký.

Từ 1.10.0 manifest đó **được kiểm chữ ký**: một hash đã ghim chỉ đáng tin bằng
đúng tài liệu mang nó, mà plugin thì chạy như tiến trình con **với quyền của
server**. Thiếu chữ ký là từ chối thẳng — xoá một file không được phép trở
thành cách tắt một phép kiểm.

## Sức khoẻ đồng bộ

**Settings ▸ Sync.** Trạng thái từng tài khoản, lỗi gần nhất, và số lần lỗi
liên tiếp. Tài khoản lỗi nhiều lần sẽ bị **tự động dừng** thay vì thử lại mãi;
bảng này là nơi bạn thấy điều đó và bật lại.

Việc dừng là cố ý, và các tính năng khác tôn trọng nó. Chẳng hạn prefetch nội
dung thư ở nền bỏ qua hoàn toàn tài khoản đã bị tự động dừng, và **không bao giờ
ghi lỗi của chính nó** vào bộ đếm đó — việc chạy nền tuỳ chọn không được phép
làm ngưng một hộp thư vốn khoẻ mạnh.

## Cache tự làm gì

Nội dung thư đã cache nay có vòng đời. Mô tả đầy đủ ở
[Cache nội dung thư](Feature-Message-body-cache-vi); về mặt vận hành, có ba
việc tự xảy ra:

**Một lượt hoà giải ở lần khởi động đầu của 1.11.0.** Nó dựng index cho nội
dung đã được các bản trước cache, và với lưu trữ trên đĩa thì xoá luôn phần mồ
côi chúng để lại. Bạn sẽ thấy đúng một lần:

```
reconciled body cache store=fs indexed=1843 bytes=284127744 extra=12 deleted=12
```

Đúng một lần. Nó ghi lại là đã chạy, nên khởi động lại không lặp.

**Với S3 thì chỉ đếm rồi dừng.** Dòng log kết thúc bằng `needs_purge=true` và
không xoá gì cả, vì bucket đó có thể đang chứa cả archive sao lưu của bạn và
SkimMail sẽ không đoán. Xoá là quyết định của bạn:

**Settings ▸ Security ▸ Cache nội dung thư ▸ Dọn phần không rõ chủ**, hoặc vẫn
việc đó qua API:

```
curl -sS -b cookies -X POST http://localhost:8080/api/settings/cache/purge
```

Chỉ owner, cả hai đường. Nút bấm có từ **1.11.1**; trên 1.11.0, API là lối duy
nhất, vì panel khi đó nằm trong một tab Settings đang ẩn.

**Dọn liên tục.** Vượt `CACHE_MAX_SIZE_MB` thì nội dung lâu không đọc nhất đi
trước; quá `BODY_TTL_DAYS` thì hết hạn theo tuổi. Biến môi trường đặt giá trị
khởi tạo (xem [Cấu hình](Configuration-vi)); từ **1.11.1**, đúng hai giới hạn
đó sửa được trong **Settings ▸ Security**, và giá trị lưu ở đó sẽ thắng biến
môi trường từ lúc ấy trở đi.

## Gỡ SkimMail

`apt remove` dừng và gỡ đăng ký dịch vụ, **để nguyên `DATA_DIR`** — gồm cả
master key. `apt purge` cũng vậy: không có script `postremove` nào, nên không có
gì tự động xoá thư của bạn.

Xoá là việc thủ công và không hoàn tác được:

```
sudo rm -rf /var/lib/skimmail
sudo userdel skimmail          # tuỳ chọn: tài khoản dịch vụ
```

Cài lại mà không xoá thì chạy tiếp đúng chỗ đang dở — không phải tải lại gì cả.

---

**Tham khảo** — [Trang chủ](Home-vi) · [Cấu hình](Configuration-vi) ·
[Bảo mật](Security-vi) · [Khắc phục sự cố](Troubleshooting-vi) ·
[Câu hỏi thường gặp](FAQ-vi)

---

SkimMail · skimmail@base101.app · 2026-09-13 · commit `59e3951`
