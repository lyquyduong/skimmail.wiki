[English](Feature-Resource-monitor) · **Tiếng Việt** · [中文](Feature-Resource-monitor-zh)

# Resource monitor

Từ **1.3.1**: một chip nhỏ, trung thực ở sidebar cho biết chính tiến trình
SkimMail — và cả máy chạy nó — đang thực sự làm gì, không cần SSH vào hay
dựng riêng một hệ thống giám sát cho một trình đọc mail self-host.

## Vấn đề nó giải quyết

Hầu hết người self-host chạy SkimMail trên một máy nhỏ: một VPS rẻ, một
Raspberry Pi, một máy dư ở nhà. "Cái này có đang gồng không?" là một câu hỏi
hợp lý mà bạn nên trả lời được ngay trong app, không cần mở terminal hay nối
Prometheus chỉ cho một tiến trình.

## Bật nó lên

**Settings ▸ Appearance ▸ Show resource monitor**, mặc định tắt. Đây là một
tuỳ chọn theo từng thiết bị lưu trong trình duyệt (`localStorage`), giống các
công tắc hiển thị khác của màn hình — nó không đồng bộ giữa các thiết bị và
không phải cài đặt phía server.

## Nó hiện ở đâu

Một chip monospace lặng lẽ ở chân sidebar — bộ nhớ và CPU của tiến trình dưới
dạng hai con số, cập nhật sống. Bấm vào nó mở một popover với ba nhóm, mỗi
nhóm kèm một sparkline 60 giây:

- **Process** — bộ nhớ resident (RSS) và CPU tính theo phần trăm của một
  core.
- **Machine** — tổng bộ nhớ và bộ nhớ đã dùng, CPU trên toàn bộ core, số
  core, và liệu các con số có phản ánh **giới hạn cgroup v2** thay vì của
  host hay không (hiện như một chú thích khi chạy trong Docker).
- **Disk**, tất cả tính từ gốc `DATA_DIR` — kích cỡ file database, kích cỡ
  blob cache (xem [Cache nội dung thư](Feature-Message-body-cache-vi)), tổng
  dung lượng dưới `DATA_DIR`, và dung lượng tổng/còn trống của filesystem.

## Không tốn gì khi tắt, trung thực khi không đo được

Công tắc này chặn nhiều hơn cả hiển thị: khi tắt, component không mount chút
nào — không timer, không fetch, không gì chạy cả. Phía server khớp y hệt:
mỗi lượt lấy mẫu được tính **theo yêu cầu**, cho từng request, không có
goroutine nền của riêng nó, nên một instance chưa ai từng mở popover cũng
không tốn gì cho tính năng này.

**Một trường mà nền tảng hiện tại thực sự không đo được thì báo `-1`, không
bao giờ bịa ra một con số.** Ví dụ trên macOS, không có bộ đếm CPU toàn máy
hay con số bộ nhớ đã dùng nào lấy được chỉ từ thư viện chuẩn của Go, nên hai
cái đó hiện là không đo được thay vì đoán mò. Con số disk là mẫu tốn kém tiềm
tàng duy nhất (duyệt `DATA_DIR`), nên được cache tới 60 giây thay vì tính lại
mỗi lượt poll 3 giây.

## Giới hạn

| | |
|---|---|
| Có từ | 1.3.1 |
| Vai | công tắc mở cho bất kỳ ai đã đăng nhập (Appearance ở mức viewer), nhưng dữ liệu đứng sau nó (`GET /api/system/stats`) đòi **operator** — một viewer bật cái này lên sẽ thấy chip kẹt ở "…" và không bao giờ thấy số |
| Phạm vi | theo từng thiết bị (`localStorage`), mặc định tắt |
| Tần suất lấy mẫu | mỗi 3 giây khi mở và tab đang hiện; tạm dừng khi tab bị ẩn |
| Mẫu disk | có cache, làm mới nhiều nhất mỗi 60 giây |
| Chi phí khi tắt | bằng không — không timer client, không lấy mẫu ở server |

## Nó không làm gì

- **Không phải một hệ thống giám sát.** Không có lịch sử nào ngoài cửa sổ 60
  giây, 20 mẫu giữ trong tab trình duyệt; không gì được lưu, xuất, hay vẽ đồ
  thị ở phía server.
- **Không bao giờ cảnh báo.** Không có ngưỡng và không nối vào
  [Notifications](Feature-Notifications-vi) — nó là một con số bạn tự nhìn,
  không phải thứ chủ động báo cho bạn.
- **Không thể trả lời thay cho một khoảng trống của nền tảng.** Một `-1`
  trên CPU/bộ nhớ đã dùng của máy trên macOS là câu trả lời trung thực,
  không phải lỗi cần khắc phục.

## Xem thêm

- [Cache nội dung thư](Feature-Message-body-cache-vi) — thứ gì tạo nên phần
  "blob" trong các con số disk
- [Vận hành](Operations-vi) — những chỗ khác SkimMail cho bạn một con số
  thật, sống thay vì đoán (mức dùng file log, mức dùng cache)

---

SkimMail · skimmail@base101.app · 2026-09-15 · commit `dffbb18`
