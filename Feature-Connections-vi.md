[English](Feature-Connections) · **Tiếng Việt** · [中文](Feature-Connections-zh)

# Connections và egress theo từng tài khoản

Mỗi tài khoản có thể rời khỏi server của bạn bằng đường riêng của nó. Từ
**1.0.0**, SkimMail có thể đẩy traffic của hộp thư này qua một SOCKS5 proxy,
hộp thư kia qua một HTTP proxy, hộp thư thứ ba qua một tunnel WireGuard và hộp
thư thứ tư qua một relay WebSocket do chính bạn triển khai — rồi cho bạn biết
địa chỉ công cộng mà mỗi đường thực sự được quan sát là đi ra từ đó.

## Nó giải quyết chuyện gì

Nhiều hộp thư trên một server self-host nghĩa là chung một địa chỉ IP công
cộng. Nhà cung cấp mail nhìn thấy cùng một địa chỉ đăng nhập vào nhiều tài
khoản, vào cùng những khung giờ, bằng cùng một client. Mối tương quan đó là thứ
bạn không gỡ lại được về sau, và nó là lý do tính năng này tồn tại.

Nhưng gán một egress không chứng minh được rằng nó đang chạy — một proxy đã âm
thầm ngừng proxy trông y hệt một proxy đang hoạt động. Vì thế nửa sau của trang
này nói về **kiểm chứng**: cú dial thật phía sau nút Test, địa chỉ IP egress đo
được, và cảnh báo bật lên khi hai đường hoá ra lại đi tới cùng một địa chỉ.

## Nó nằm ở đâu

**Settings ▸ Connections & Proxy.** Toàn bộ tab này yêu cầu vai trò
**operator** trở lên; riêng việc cài plugin WireGuard engine là owner.

Một egress được gán ở hai chỗ:

- **Settings ▸ Accounts ▸** chọn một tài khoản **▸ Network egress** — lựa chọn
  riêng của tài khoản, kèm một source IP tuỳ chọn.
- **Settings ▸ Groups ▸** một group — mọi tài khoản trong group kế thừa, trừ
  những tài khoản đã tự chọn.

## Bốn loại egress

| Loại | Bạn dán gì vào | Ghi chú |
|---|---|---|
| **SOCKS5** | `socks5://user:pass@host:1080` | chấp nhận cả `socks5h://`; user và password là tuỳ chọn |
| **HTTP proxy** | `http://host:8080` | chấp nhận cả `https://`; tunnel `CONNECT` chuẩn |
| **WireGuard** | một file `.conf` kiểu `wg-quick`, hoặc tên interface của kernel | hai chế độ, xem dưới |
| **Relay** | một hoặc nhiều base URL `wss://` cộng một token | relay WebSocket→TCP bạn tự triển khai |

**WireGuard** có hai chế độ, và chúng không phải hai biến thể của một thứ. Chế
độ *Embedded* chạy tunnel ngay trong tiến trình SkimMail từ file config bạn dán
hoặc kéo thả vào — không cần root, không đụng tới network của host — và cần
plugin `skimmail-egress-wg`, thứ mà tab Connections tự cài và báo trạng thái ở
dải "WireGuard engine". Chế độ *OS interface* dùng một interface kernel do bạn
tự dựng bằng `wg-quick`; SkimMail không quản lý nó và chỉ ghim source IP của
tài khoản này vào địa chỉ bạn nhập.

**Relay** đẩy IMAP qua một WebSocket tới một dịch vụ nhỏ do bạn triển khai —
hoặc một Cloudflare Worker (mã nguồn của nó được nhúng sẵn trong bản build của
bạn và hiển thị ngay trong tab, nên luôn khớp phiên bản protocol mà server này
nói), hoặc chính image container đã publish, chạy bằng một lệnh khác:

```
docker run -d --restart unless-stopped -p 8080:8080 \
  -e RELAY_TOKEN=<your token> \
  ghcr.io/lyquyduong/skimmail:latest skimmail relay
```

Relay từ chối khởi động nếu thiếu `RELAY_TOKEN`, vì một relay không xác thực
chính là một open proxy. Nó chỉ mở những cổng có trong `RELAY_ALLOW_PORTS`, mặc
định là `993,143` — chính cái allowlist đó, chứ không phải token, mới là thứ
ngăn một token bị lộ trở thành open proxy dùng được cho người khác. Endpoint
bắt buộc phải là `wss://`; tối đa 8 cái và được thử lần lượt theo thứ tự, nên
một endpoint chính chết chỉ tốn thêm một lần thử chứ không làm hỏng tài khoản.

Mọi bí mật trong tab này — URL proxy, config WireGuard, token relay — đều được
mã hoá khi lưu bằng master key của instance và là **ghi-một-chiều**: API chỉ
cho biết có bí mật được lưu hay không, không bao giờ trả về giá trị. Để trống ô
bí mật khi lưu thì giá trị cũ được giữ nguyên.

## Một tài khoản chọn egress của nó thế nào

Thứ tự phân giải là cố định và đúng ba bước:

1. egress **của chính tài khoản**, nếu có;
2. nếu không thì egress **của group** nó thuộc về;
3. nếu không nữa thì **Direct** — địa chỉ của chính server.

Source IP tuỳ chọn (`bind_addr`) đi theo đúng thứ tự đó, và source IP của một
dòng WireGuard chế độ OS thắng cả hai.

## Cái gì đi qua egress

Đi qua: **kết nối IMAP** của tài khoản, **refresh token OAuth** của nó (để nhà
cung cấp thấy một nguồn nhất quán cho tài khoản đó), **ảnh từ xa** tải về cho
thư của tài khoản đó, và cú probe IP egress mô tả bên dưới.

Không đi qua: **notification và alert**, vốn đi thẳng vì webhook trỏ về endpoint
của chính bạn; và **one-click unsubscribe**, vốn đi ra từ địa chỉ của server —
xem [Unsubscribe shortlist](Feature-Unsubscribe-shortlist-vi). Không có egress
cho thư gửi đi, vì SkimMail không gửi thư.

## Test một egress

Nút **Test** trên một dòng mở một **kết nối thật** qua egress đó. Nó không phát
lại những con số đã có sẵn trên dòng, và điều này đúng với cả WireGuard: tunnel
được dial xuyên qua chứ không phải bị hỏi xem nó cảm thấy thế nào.

Đích đến là mail host của một tài khoản đang đi qua egress đó — host duy nhất
mà SkimMail biết chắc bạn thực sự muốn tới. Cố tình **không có phương án dự
phòng tới một nhà cung cấp nổi tiếng**: mở kết nối tới `imap.gmail.com` từ
server của bạn, thay mặt một người có thể chẳng dùng Gmail, là nói cho Google
một điều bạn chưa bao giờ đồng ý chia sẻ. Khi chưa gán tài khoản nào, nửa đó
được bỏ qua và bạn vẫn nhận được IP egress.

**Relay là ngoại lệ**: `/healthz` của nó tự trả lời và giải quyết luôn hai câu
hỏi quan trọng — relay còn sống, và phiên bản protocol nó nói khớp với bản build
này — nên một relay test được ngay từ lúc bạn vừa dán endpoint, và test được cả
khi nó đang tắt. Một relay còn sống nhưng chạy mã cũ sẽ bị báo là thất bại kèm
cả hai số phiên bản, vì lệch phiên bản thì kiểu gì cũng hỏng — chỉ là hỏng muộn
hơn, khó hiểu hơn, giữa lúc đang sync.

Kết quả chính là thứ điền vào dấu "last check ok / failed" của dòng đó. **Một
kết quả đỏ không bao giờ tự tắt dòng và không bao giờ dời tài khoản đi đâu.**

## Địa chỉ IP egress quan sát được

Bấm Test cũng gửi **một** request tới một dịch vụ echo-IP công cộng *xuyên qua*
egress đó rồi đọc lại địa chỉ mà dịch vụ nhìn thấy. Không có gì được suy ra từ
cấu hình của bạn: một egress chưa ai test vẫn hiển thị rõ là chưa xác nhận, chứ
không được báo là đang chạy. Không có bộ đếm giờ, không có probe lúc sync —
trigger duy nhất là một con người bấm Test.

Dịch vụ echo đó là một bên thứ ba. Nó biết địa chỉ egress và biết rằng có ai đó
vừa hỏi; không bao giờ biết hộp thư của bạn, thư của bạn, hay egress đó thuộc
về tài khoản nào. Nếu bạn muốn đó là dịch vụ của chính mình, đặt:

```
EGRESS_IP_PROBE_URL=https://echo.example.org/ip
```

**Direct** có một dòng riêng trong tab này, gắn nhãn *baseline*. Đó là địa chỉ
mà mọi tài khoản bạn **chưa** gán egress đi ra, và là mốc để đọc mọi dòng khác:
nếu địa chỉ quan sát được của một proxy trùng với địa chỉ này, thì proxy đó
không proxy gì cả.

Bốn điều dòng địa chỉ có thể nói, và chúng không thay thế cho nhau được:

- một địa chỉ kèm thời điểm nhìn thấy — kết quả đo bình thường;
- một địa chỉ gắn nhãn **một mẫu**, dành cho relay — xem phần giới hạn bên dưới;
- **chưa probe** — chưa ai bấm Test;
- **relay đã triển khai nói protocol v1** — nó có trước cả trường này, nên hãy
  triển khai lại relay từ bản build hiện tại thì mới thấy được địa chỉ.

## Khi hai egress dùng chung một địa chỉ

Nếu hai egress *khác nhau* đang bật — hoặc một egress và Direct — được quan sát
là đi ra từ cùng một địa chỉ, một cảnh báo hiện lên phía trên danh sách và gọi
tên chúng. Các tài khoản chia ra hai egress đó thực chất không hề tách biệt:
nhà cung cấp thấy một địa chỉ cho tất cả. Nguyên nhân thường gặp là một egress
không thực sự mang traffic (proxy chết, tunnel bị rò, hai endpoint dùng chung
một exit node).

Cũng phép kiểm tra ấy chạy trên danh sách tài khoản trong **Settings ▸
Accounts**, diễn đạt theo tài khoản thay vì theo egress.

Hai thứ nó cố tình không bao giờ báo: các tài khoản dùng chung một egress **một
cách có chủ ý**, và các **relay**. Một relay serverless phát một địa chỉ mới cho
mỗi kết nối — đo thật: ba lần probe, ba địa chỉ khác nhau trong dải
`2a09:bac5::/32` của Cloudflare — nên so sánh nó sẽ tạo báo động giả sau mỗi lần
probe, và một cảnh báo kêu oan theo lịch thì sẽ không còn ai đọc.

## Tắt một egress là cầu dao, không phải đường vòng

**Đổi ở 1.8.0, và đây là breaking change đáng đọc hai lần.**

Tắt một egress **không** đẩy các tài khoản của nó đi vòng. Chúng giữ nguyên
phép gán, chúng không mượn egress của group, và chúng không chuyển sang Direct —
chúng ngừng sync và chuyển sang Degraded cho tới khi bạn bật lại hoặc chuyển
chúng sang chỗ khác. Quy tắc fail-closed ấy cũng áp dụng cho một egress mà bí
mật của nó không giải mã được, và áp dụng cho cả bốn loại như nhau.

Trước 1.8.0, tắt một proxy sẽ gỡ nó khỏi các tài khoản, và các tài khoản đó
tiếp tục sync **trực tiếp, từ địa chỉ của chính bạn, không một lời cảnh báo** —
còn phép gán thì mất luôn. Chính cái fallback âm thầm đó là thứ đã bị thay thế.

**Xoá** một egress khác với tắt nó. Cơ sở dữ liệu gỡ liên kết mọi tài khoản và
group từng trỏ tới nó (`ON DELETE SET NULL`) và những tài khoản đó chuyển sang
**Direct** ở lần dial kế tiếp. Nếu bạn muốn một tài khoản sync mà không qua
egress, hãy chọn điều đó một cách có chủ ý bằng cách đặt egress của nó thành
Direct — đừng làm bằng cách xoá một dòng.

Một hệ quả cần biết: các picker trong phần tài khoản chỉ liệt kê egress **đang
bật**, nên một tài khoản trỏ vào một egress đã tắt lại hiển thị là *Direct*
trên thẻ của nó ở Settings ▸ Accounts, trong khi thực tế server đang từ chối kết
nối cho nó. Tab Connections mới là màn hình nói thật ở đây — nó ghi rõ một
egress đang tắt đang giữ bao nhiêu tài khoản.

## Health

Mỗi dòng mang một trạng thái suy ra — **healthy / degraded / down / unknown** —
và nó được suy ra từ những tín hiệu SkimMail đã có sẵn chứ không từ một prober
tổng hợp, nên "down" nghĩa là traffic thật đang hỏng.

Hai tín hiệu được gộp lại, cái tệ hơn thắng. **Độ sống của chính egress**: với
WireGuard là tuổi của lần handshake gần nhất (mới hơn 180 giây là healthy, cũ
hơn 600 giây hoặc chưa bao giờ handshake là down); với relay là một cú probe
`/healthz` ngắn, trong đó lệch phiên bản đọc thành degraded vì nó có trả lời
nhưng sẽ hỏng khi traffic thật đi qua. Và **traffic của các tài khoản** đi qua
nó: tất cả tài khoản đều lỗi là down, một số lỗi là degraded, không cái nào lỗi
là healthy.

Một egress đã down trong khi vẫn có tài khoản nằm trên nó cũng sinh ra alert
`proxy_down`, nhiều nhất 30 phút một lần cho mỗi egress, để một đường chết dùng
chung không bắn một alert cho mỗi tài khoản. Xem
[Notifications](Feature-Notifications-vi).

## Giới hạn

| | |
|---|---|
| Có từ | 1.0.0 (relay 1.8.0, egress IP 1.8.1) |
| Vai trò | operator; cài WireGuard engine là owner |
| Community / Sponsor / Pro | **3 / 5 / không giới hạn** connection được cấu hình |
| Endpoint relay | tối đa 8 mỗi dòng, chỉ `wss://`, bắt buộc có token |
| Cổng của relay | mặc định `993,143` (`RELAY_ALLOW_PORTS`) |
| Probe IP | chỉ khi bấm Test, không bao giờ theo lịch |

- **Một relay serverless không bao giờ cho bạn IP tĩnh.** Nếu nhà cung cấp của
  bạn cần một địa chỉ nằm trong allowlist — Gmail context-aware access, Exchange
  conditional access — hãy dùng một VPS có địa chỉ cố định phía sau SOCKS5 hoặc
  WireGuard, hoặc chạy container relay ngay trên VPS đó.
- **Relay không làm bạn mất IMAP IDLE.** SkimMail làm mới IDLE khoảng 3 phút
  một lần và tái tạo tunnel khoảng 25 phút một lần, vì nền tảng đóng socket
  nhàn rỗi sau ~270 giây và kết thúc session ở ~30 phút. Không có gì phải cấu
  hình; ghi ra đây chỉ để một dòng reconnect trong log được đọc như chuyện bình
  thường.
- **Endpoint relay được sàng lọc chống địa chỉ nội bộ** — các dải private,
  loopback, link-local và cloud-metadata bị từ chối lúc lưu và một lần nữa lúc
  kết nối, sau khi phân giải DNS.
- **WireGuard embedded cần plugin của nó.** Thiếu `skimmail-egress-wg` thì
  tunnel không dựng được và các tài khoản trên đó fail closed.

## Nó không làm gì

- **Nó không phải VPN cho cả server.** Chỉ traffic liệt kê ở trên được định
  tuyến; update, tải plugin và gửi webhook thì không.
- **Nó không proxy giao diện web.** Chuyện *bạn* truy cập SkimMail bằng đường
  nào là câu hỏi khác — xem [Bảo mật](Security-vi) về trusted proxies.
- **Nó không giấu bạn khỏi nhà cung cấp mail.** Họ vẫn nhận credential của bạn
  và vẫn biết bạn mở hộp thư nào; thứ thay đổi là địa chỉ họ thấy và khả năng
  họ nối nhiều tài khoản lại với nhau.
- **Nó không đo băng thông theo từng egress.** Dòng WireGuard hiển thị RX/TX
  lấy từ chính tunnel; ngoài ra không đo gì.
- **Nó không probe theo lịch.** Địa chỉ trên một dòng có thể đã cũ. Dấu thời
  gian bên cạnh nói nó cũ tới mức nào.

## Xem thêm

- [Cấu hình](Configuration-vi) — `EGRESS_IP_PROBE_URL` nằm ở đâu trong các mặt
  phẳng config
- [Sync và Sync Health](Feature-Sync-health-vi) — "Degraded" trên một tài khoản
  nghĩa là gì và auto-stop tương tác thế nào với một egress chết
- [Notifications](Feature-Notifications-vi) — alert `proxy_down`
- [Xử lý sự cố](Troubleshooting-vi) — các triệu chứng khi nguyên nhân là egress
- [Vận hành](Operations-vi) — plugin mang engine WireGuard embedded

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `76610cb`
