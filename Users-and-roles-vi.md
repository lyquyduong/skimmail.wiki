[English](Users-and-roles) · **Tiếng Việt** · [中文](Users-and-roles-zh)

# Người dùng và phân quyền

Từ **1.10.0**, `AUTH_MODE=users` đúng nghĩa đen: mỗi tài khoản sở hữu hộp thư
của riêng mình và không thấy được của người khác.

Phải nói thẳng điều đó vì trước đây nó **không** đúng. Trên **1.9.1 trở về
trước**, `AUTH_MODE=users` chỉ cho bạn nhiều lượt đăng nhập riêng trên cùng
một instance dùng chung — người thứ hai đọc được mọi hộp thư, xoá được bất kỳ
account nào và tải được audit log. Nếu bạn đang chạy bản cũ với nhiều hơn một
lượt đăng nhập, hãy coi mọi user là quản trị viên đầy đủ cho tới khi nâng cấp.

Mọi thứ trên trang này làm từ shell trên máy chủ. Không có màn hình Users; đó
là việc của bản sau. Lý do: một mô hình phân quyền nên được chạy thật trước
khi có giao diện, và quyền truy cập máy chủ vốn đã là mức rào phù hợp cho việc
tạo tài khoản.

## Bạn có cần đến nó không?

Chỉ khi bạn chạy `AUTH_MODE=users`.

| Chế độ | Ai tồn tại |
|---|---|
| `passphrase` (mặc định) | Một chủ sở hữu ngầm định. Một mật khẩu chung. Không có dòng nào trong bảng users, không có gì để quản lý. |
| `none` | Không xác thực gì cả. Ai cũng là chủ sở hữu. |
| `users` | Tài khoản có tên kèm vai trò — chính là trang này. |

Chuyển một instance đang chạy bằng `skimmail config set auth.mode users`. Xem
[Cấu hình](Configuration-vi) để biết ba mặt phẳng cấu hình và những thiết lập
nào có thể bị environment khoá lại.

> **Đang nâng cấp mà đã bật 2FA?** Đọc mục 2FA ở [Bẫy thường gặp](#bẫy-thường-gặp)
> trước khi nâng cấp. Đó là bản sửa lỗi, nhưng có thể làm bạn bất ngờ.

## Ba vai trò

| | `owner` | `operator` | `viewer` |
|---|---|---|---|
| Đọc thư của chính mình | ✅ | ✅ | ✅ |
| Session, passcode, 2FA, thiết bị push của chính mình | ✅ | ✅ | ✅ |
| Thêm / sửa account, chạy sync, xác thực lại | ✅ | ✅ | — |
| Thao tác trên thư: cờ, lưu trữ, di chuyển, xoá, snooze, hàng loạt | ✅ | ✅ | — |
| Nhóm, rules, kênh thông báo, cờ người gửi | ✅ | ✅ | — |
| Xem danh sách mute / VIP của chính mình (Settings ▸ Security, 1.13.0) | ✅ | ✅ | ✅ |
| Egress: tạo và gán proxy, WireGuard, relay | ✅ | ✅ | — |
| Xem log trực tiếp | ✅ | ✅ | — |
| Cấu hình instance (`BASE_URL`, OAuth app, chế độ auth) | ✅ | — | — |
| Backup, restore, storage engine, migration database | ✅ | — | — |
| Giới hạn body cache và purge cache (1.11.0) | ✅ | — | — |
| Bật/tắt ảnh từ xa cho cả instance (1.11.0) | ✅ | — | — |
| Plugin: cài, cập nhật, gỡ | ✅ | — | — |
| Licence, cập nhật, remote access (tunnel) | ✅ | — | — |
| Audit log, thiết lập bảo mật, tải và xoá log | ✅ | — | — |
| **Xoá một account** (huỷ luôn thư đã cache dưới nó) | ✅ | — | — |

Ranh giới giữa `owner` và `operator` là "vận hành instance, nhưng không có
quyền phá huỷ hay cấu hình lại nó". Operator giữ cho luồng thư chạy; mọi thứ
có bán kính phá huỷ, và mọi thứ dùng để điều tra chính operator, đều thuộc về
owner.

Hai hệ quả hay làm người ta bất ngờ:

- **`operator` xem được log nhưng không tải được.** Xem log trực tiếp là cách
  chẩn đoán một luồng sync đang hỏng. Cả một file log lại là thứ khác hẳn để
  trao đi, và xoá nó là huỷ bằng chứng.
- **`operator` không xoá được account.** Xoá một account là xoá mọi thư đã
  cache dưới nó. Operator cần một hộp thư ngừng lại thì tắt sync của nó.

Vai trò có **phạm vi toàn instance**, không phải theo từng hộp thư. Ở 1.10.0,
một account có đúng một chủ; chia sẻ chung một hộp thư giữa hai người chưa
được mô hình hoá.

## Người dùng đầu tiên

Bạn **không** tạo người dùng đầu tiên bằng lệnh này. Ở chế độ `users`, chính
lượt đăng nhập đầu tiên tạo ra tài khoản đầu tiên và đặt nó làm `owner` — cùng
luồng first-run như mọi chế độ khác, có [claim code](Security-vi) canh cửa.

Nếu bạn chuyển một instance `passphrase` đang chạy sang chế độ `users`, quá
trình nâng cấp gán toàn bộ thư, nhóm, người gửi và thiết bị hiện có cho chủ sở
hữu đó. Không có gì chuyển nhầm sang người khác và không mất gì.

## Câu lệnh

```
skimmail --data-dir <đường-dẫn> user <lệnh>
```

`--data-dir` trên thực tế là **bắt buộc**. Binary **không đọc**
`/etc/default/skimmail` — file đó là `EnvironmentFile` của systemd, do systemd
đọc chứ không phải SkimMail — nên gõ trống `skimmail user list` sẽ resolve thư
mục dữ liệu thành `./data` tính từ shell của bạn và không tìm thấy instance.
Đường dẫn của bản đóng gói là `/var/lib/skimmail`.

```bash
sudo -u skimmail skimmail --data-dir /var/lib/skimmail user list
```

Với Docker, chạy bên trong container kèm thư mục dữ liệu mà container dùng:

```bash
docker compose exec skimmail skimmail --data-dir /data user list
```

### `list`

```bash
skimmail --data-dir /var/lib/skimmail user list
```

```
ID  USERNAME  ROLE      ACCOUNTS  CREATED
1   alice     owner     4         2026-09-10
2   bob       operator  0         2026-09-10
```

`ACCOUNTS` là số hộp thư người đó sở hữu — chính là con số quyết định họ có
xoá được mà không bỏ lại thư mồ côi hay không. Instance ở chế độ `passphrase`
hoặc `none` sẽ in `(no users …)`, và như vậy là đúng: chủ sở hữu ở đó là ngầm
định, không có dòng nào.

### `add`

```bash
skimmail --data-dir /var/lib/skimmail user add bob --role operator
```

Vai trò mặc định là `viewer`, và đó là chủ đích: thứ ít gây bất ngờ nhất mà
một tài khoản mới có thể làm là đọc.

Người dùng mới khởi đầu **không sở hữu hộp thư nào**, và không thấy được của
ai khác. Hãy thêm account trong lúc đang đăng nhập bằng chính tài khoản đó.

### `passwd`

```bash
skimmail --data-dir /var/lib/skimmail user passwd bob
```

Các session đang có **vẫn chạy**. Đổi mật khẩu không phải là hành vi thu hồi
quyền truy cập, và coi hai việc đó là một sẽ đá người ta ra khỏi chính chiếc
máy họ đang ngồi chỉ vì họ xoay mật khẩu. Muốn kết thúc session của họ thì xoá
user hoặc bảo họ đăng xuất.

### `role`

```bash
skimmail --data-dir /var/lib/skimmail user role bob viewer
```

**Có hiệu lực từ lần đăng nhập kế tiếp của họ.** Một session mang theo vai trò
lúc nó được tạo. Nếu bạn cần việc giáng quyền có hiệu lực ngay, hãy đổi rồi
kết thúc session của họ.

Giáng chức `owner` duy nhất sẽ bị từ chối: một instance có user nhưng không có
owner thì không đổi được cấu hình của chính nó, không cài được plugin, không
restore được backup — và đường quay lại duy nhất là shell trên máy chủ.

### `rename`

```bash
skimmail --data-dir /var/lib/skimmail user rename alcie alice
```

Chỉ đổi tên dùng để đăng nhập. Mật khẩu, vai trò và hộp thư giữ nguyên, và
không ai bị đăng xuất.

Lệnh này tồn tại vì các hạn mức bên dưới. Trên Community Edition — một lượt
đăng nhập — một cái tên gõ sai lúc đăng nhập lần đầu sẽ không sửa được: thêm
tên đúng thì đụng trần, mà xoá tên sai thì mang theo cả thư.

### `delete`

```bash
skimmail --data-dir /var/lib/skimmail user delete bob
skimmail --data-dir /var/lib/skimmail user delete bob --reassign-to alice
```

Xoá một người còn sở hữu hộp thư sẽ **bị từ chối** trừ khi bạn nói rõ những
hộp thư đó đi đâu. Một account mồ côi vẫn tiếp tục sync — nó vẫn còn thông tin
đăng nhập, và daemon sync chạy ngoài phạm vi của bất kỳ user nào — trong khi
vô hình với mọi người có thể quản lý nó. Thư rơi vào một hộp không ai mở được
còn tệ hơn cả hai kết cục mà bạn thật sự muốn.

`--reassign-to` chuyển **toàn bộ những gì thuộc về user** cùng lúc: account,
nhóm, cờ người gửi, thiết bị push và undo log. Trao hộp thư mà bỏ lại phần tổ
chức quanh nó chỉ là chuyển nhà một nửa.

Hai chốt chặn:

- Xoá `owner` duy nhất **khi vẫn còn user khác** sẽ bị từ chối — cùng lý do
  với giáng chức.
- Xoá **người dùng cuối cùng** thì được phép. Bảng users rỗng đi, và đó đúng
  là trạng thái instance đã bootstrap từ đầu: lượt đăng nhập kế tiếp lại tạo ra
  quản trị viên đầu tiên.

## Tier của bạn cho phép bao nhiêu lượt đăng nhập

| Tier | Lượt đăng nhập |
|---|---|
| Community — miễn phí | **1** |
| Sponsor | **3** |
| Pro | không giới hạn |

Community Edition là một người, và trên thực tế nó vẫn luôn như vậy. Con số 3
của Sponsor là số nhỏ nhất để mô hình vai trò có ý nghĩa: owner, operator và
viewer cùng tồn tại được.

Số này hiện ở **Settings ▸ License** cạnh account, connection và dung lượng. Ở
chế độ `passphrase` và `none` nó đọc là **0 / 1** — chủ sở hữu ở đó là ngầm
định, không có dòng nào, nên không có gì đang bị tiêu thụ.

**Hạn mức chỉ chặn lúc tạo mới.** Instance vượt trần — licence hết hạn, hoặc
vừa restore một bản backup — vẫn giữ nguyên mọi user và mọi hộp thư họ sở hữu;
chỉ là không thêm được nữa cho tới khi bớt một người hoặc áp một licence.
Không có gì bị khoá lại chỉ vì licence hết hạn. Restore backup cũng **không
bao giờ** bị từ chối vì vượt trần: lúc cứu dữ liệu không phải lúc thi hành
điều khoản thương mại.

## Mật khẩu không bao giờ đi qua tham số dòng lệnh

`skimmail user add` và `passwd` đọc mật khẩu từ terminal với echo đã tắt, hoặc
từ standard input khi stdin không phải terminal:

```bash
echo 'correct horse battery staple' \
  | skimmail --data-dir /var/lib/skimmail user add bob --role operator
```

Cố ý **không có** cờ `--password`. Mật khẩu nằm trong `argv` thì mọi user khác
trên máy đều thấy qua `ps`, và nó rơi vào lịch sử shell của bạn — một lỗ rò
còn tệ hơn chính lỗ mà cả tính năng này sinh ra để bịt.

Echo được tắt bằng `stty`. Nếu không có `stty`, SkimMail nói thẳng ra là những
gì bạn gõ sẽ hiện lên; nó không giả vờ ngược lại.

## Một `viewer` thật sự không chạm tới được gì

Hai điều đáng biết khi bạn kiểm thử:

- **Vượt ranh giới user thì nhận "không tìm thấy", không bao giờ là "không có
  quyền".** Hỏi thư của người khác nhận đúng câu trả lời như hỏi một lá thư
  không tồn tại. Từ chối một dòng *cụ thể* chính là xác nhận dòng đó tồn tại —
  cùng một rò rỉ thông tin, lùi lên một cấp.
- **Ranh giới được thực thi ở server, không phải ở giao diện.** Settings ẩn
  những tab mà vai trò đó không dùng được, nhưng ẩn chỉ là thẩm mỹ — API vẫn
  trả 403 dù nút có được vẽ ra hay không. Chiều ngược lại cũng đúng, và đó mới
  là nửa quan trọng: một tính năng bị ẩn khỏi giao diện ở bản này vẫn đang được
  phục vụ. Route của nó vẫn đăng ký và vẫn trả lời bất cứ ai chạm tới cổng.
- **Chính các lượt đọc của `viewer` mới là thứ đáng kiểm thử.** Cả hai lỗ nặng
  nhất mà 1.13.0 bịt — tìm kiếm và digest AI — đều là GET ở mức `viewer`, không
  phải thao tác ghi có đặc quyền. Đọc vượt ranh giới chẳng cần vai trò nào cả,
  nếu câu truy vấn quên hỏi xem nó đang chạm vào dòng dữ liệu của ai.

## Hãy chạy 1.14.0 nếu có nhiều hơn một người đăng nhập

1.10.0 dựng nên ranh giới, và phải mất ba bản nữa mới hoàn tất. Gần như mọi lỗ
thủng đều cùng một hình dạng: một route có kiểm tra *vai trò* của người gọi rồi
chạy một câu lệnh chạm vào dòng dữ liệu của người khác. Hai lỗ cuối là một biến
thể khác, đáng biết — xem bên dưới.

### Năm lỗ đã bịt ở 1.12.0

| Thao tác | Nó làm sai chuyện gì |
|---|---|
| **Reset groups** | xoá group của **mọi user** trên toàn instance và gỡ group khỏi mọi account — các câu lệnh hoàn toàn không mang điều kiện chủ sở hữu |
| Snooze một lá thư | có thể snooze thư của user khác |
| Pin một lá thư | có thể pin thư của user khác |
| Xoá một device nhận push | có thể xoá device do user khác đăng ký |
| Số đếm split-inbox | đếm cả thư của mọi người, nên con số làm lộ người khác có bao nhiêu thư |

### Sáu lỗ nữa đã bịt ở 1.13.0

Sáu lỗ này nặng hơn năm lỗ của 1.12.0, vì hai trong số đó chỉ là lượt đọc mà
một `viewer` — vai trò thấp nhất — thực hiện được qua đúng màn hình sản phẩm
có sẵn, và một trong số đó gửi thư ra bên thứ ba.

| Thao tác | Nó làm sai chuyện gì |
|---|---|
| **Tìm kiếm** | trả về kết quả từ **mọi tài khoản trên instance**: tiêu đề, địa chỉ người gửi, dòng preview và bản tóm tắt AI đã cache. Chỉ cần ghi id tài khoản của người khác vào request là nhắm được vào đúng một hộp thư |
| **Digest AI "catch me up"** | cùng một lỗi, nhưng hậu quả lớn hơn: digest đọc *những dòng đầu của nội dung thư* rồi gửi sang nhà cung cấp AI của instance. Một người bấm nút là thư chưa đọc của mọi người đi tới một LLM |
| **Archive / Move / Delete** | tác động lên thư của người khác. Thư bị chuyển trên chính mail server của họ **trước khi** kiểm tra quyền sở hữu; lệnh xoá có ràng buộc chạy sau đó không khớp dòng nào, mà không khớp gì thì không phải lỗi, nên người gọi nhận `200 OK` kèm token hoàn tác |
| **Tóm tắt AI** | đọc được xuyên tài khoản qua cache kết quả, vì cache trả lời *trước* khi kiểm tra quyền sở hữu — đường rẻ nhất lại là đường không có ai canh |
| **Tài khoản OAuth** | "Sign in with Google/Microsoft" lưu tài khoản mà không ghi chủ sở hữu. Nó thuộc về không ai cả, biến mất khỏi danh sách tài khoản, và hai người kết nối cùng một hộp thư thì đè token của nhau |
| **Mute người gửi** | áp cho toàn instance — một người mute là cả nhà mất sạch thư của người gửi đó — trong khi những mute/VIP bạn đặt lại được ghi vào nơi không ai đọc lại, nên Settings không bao giờ hiện chúng |

Digest chỉ chạy khi AI đã bật và tính năng digest đã bật. Số instance như vậy
ít hơn hẳn, và điều đó **không** giống với "tab AI bị ẩn ở bản này": ẩn một tab
quyết định giao diện vẽ gì, không quyết định server trả lời gì. Route vẫn được
đăng ký trong cả hai trường hợp.

### Hai lỗ nữa đã bịt ở 1.14.0

Hai cái này khác hình dạng với mười một cái trước. Chúng không **đọc** dòng dữ
liệu của người khác — chúng **hành động thay** người khác.

| Thao tác | Nó làm sai điều gì |
|---|---|
| **Tìm kiếm phía máy chủ** | lấy id tài khoản thẳng từ `?account=` rồi mở kết nối IMAP của *chính tài khoản đó*, bằng mật khẩu đã lưu và đường mạng của nó, chạy chuỗi tìm kiếm của người gọi trên hộp thư thật — rồi ghi các header lấy về vào cơ sở dữ liệu. 1.13.0 đã giới hạn cái route *trả về*, nên kết quả không quay lại tay người gọi; nhưng kết nối vẫn mở và các dòng vẫn được ghi |
| **Test connection** | cùng hình dạng, ở nút *Test connection* của tài khoản, nơi id đến thẳng từ đường dẫn URL |

Không có nội dung nào bị lộ cho người gọi. Thứ thật sự xảy ra là credential của
người khác bị giải mã và đem dùng, đường mạng của họ bị dùng, hộp thư của họ bị
tìm kiếm, và dữ liệu được ghi dưới danh nghĩa họ. Trên instance dùng chung, một
`viewer` cũng làm được.

Cả hai **đã bị cổng kiểm tra thường trực gắn cờ đúng rồi bị gạt đi**, vì dòng
chữ miễn trừ viết bên cạnh mỗi cái khẳng định một điều không đúng sự thật. Đó là
lần thứ ba một lý do miễn trừ sai để lọt một khiếm khuyết, và cũng là lý do dự
án nay bắt buộc lý do miễn trừ phải **gọi tên từng caller một** thay vì viết
"the caller".

### Nâng cấp làm gì với các mute của bạn

Có một migration chạy đúng một lần, ở lần khởi động đầu tiên của 1.13.0. Nó gán
lại mọi người gửi bị mute hoặc đánh VIP mà không có chủ cho **user đầu tiên
trên instance**.

- **Bản cài một người dùng — tức mặc định:** đó chính là bạn. Các mute vẫn chạy
  như cũ, không phải làm gì thêm.
- **Bản cài nhiều người dùng:** chủ sở hữu gốc chưa bao giờ được ghi lại và
  không khôi phục được, nên mọi mute/VIP mồ côi đều rơi vào user đầu tiên. Hãy
  mở **Settings ▸ Security** và rà lại danh sách nếu thấy lạ; mỗi dòng đều có
  nút gỡ.

Không có bước này thì bản phát hành sẽ bị hiểu là "1.13.0 tự bỏ mute của tôi":
bộ lọc per-user mới sẽ không khớp dòng cũ nào cả.

Có **một trường hợp migration này thất bại và instance không khởi động được**.
Nó được mô tả kèm đúng thông báo lỗi ở
[Xử lý sự cố](Troubleshooting-vi).

### Tóm lại điều đó nghĩa là gì với bạn

- **Nếu bạn chạy một instance dùng chung, hãy nâng cấp.** Không có cấu hình nào
  giảm nhẹ được bất kỳ lỗ nào trong mười một lỗ đó trên bản cũ hơn. Group đã bị
  xoá thì không lấy lại được, trừ khi khôi phục từ [backup](Operations-vi).
- **Nếu bạn là người duy nhất đăng nhập — tức mặc định — thì chưa điều nào từng
  áp lên bạn.** Lỗ nào cũng cần một user thứ hai để vươn sang. Đây không phải
  lý do để nghi ngờ một bản 1.10.0, 1.11.x hay 1.12.0 cài ở chế độ một người
  dùng.
- **Một trong số đó để lại dấu vết mà nâng cấp không dọn.** Tài khoản thêm bằng
  "Sign in with Google/Microsoft" trong khoảng 1.10.0–1.12.0 được ghi không có
  chủ, và sau khi nâng cấp vẫn thế — không hiện trong danh sách tài khoản, vẫn
  được daemon nền sync, và vẫn bị tính vào giới hạn số tài khoản của bậc bạn
  đang dùng. 1.13.0 chặn việc tạo thêm bản ghi kiểu đó; nó không nhận nuôi
  những bản ghi cũ. Xem [Xử lý sự cố](Troubleshooting-vi).

Mỗi bản sửa đều có một test sẽ đỏ nếu điều kiện chủ sở hữu bị gỡ, và một lượt
quét riêng kiểm tra mọi hàm có cùng hình dạng, chứ không chỉ những hàm tình cờ
được phát hiện.

## Bẫy thường gặp

**2FA có thể hỏi lại sau khi nâng cấp lên 1.10.0.** Nếu bạn từng chạy
`skimmail config set auth.mode users` trên một instance đã đăng ký 2FA, đăng ký
đó được ghi dưới một danh tính và đọc lại dưới danh tính khác, nên yếu tố thứ
hai âm thầm hết bị yêu cầu. Nâng cấp nối lại liên kết đó. Đây là bản sửa lỗi
chứ không phải hồi quy — nhưng hãy kiểm tra bạn còn giữ authenticator hoặc
recovery code **trước khi** nâng cấp.

**Đổi vai trò không áp dụng cho session đang mở.** Xem mục [`role`](#role) ở trên.

**`skimmail user` cần thư mục dữ liệu của instance, không phải URL database.**
Kể cả khi chạy Postgres hay MySQL, vẫn phải truyền `--data-dir`: master key
nằm ở đó, và chuỗi kết nối database được đọc từ file bootstrap bên trong nó.

**Restore archive nhiều user hoạt động trở lại từ 1.10.0.** 1.9.0 cố ý từ chối
những archive đó, vì restore là cách duy nhất tạo được user thứ hai và user thứ
hai thì đọc được mọi thứ. Điều đó không còn đúng nữa.

## Xem thêm

- [Bảo mật](Security-vi) — claim code, khoá màn hình, mã hoá at-rest, và ranh
  giới phân quyền chống được gì / không chống được gì
- [Cấu hình](Configuration-vi) — `AUTH_MODE` và ba mặt phẳng cấu hình
- [Xử lý sự cố](Troubleshooting-vi) — khi một lệnh không tìm thấy instance

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `37dc713`
