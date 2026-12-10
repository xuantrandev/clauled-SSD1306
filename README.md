# Clauled

**Tiếng Việt (mặc định)** | [English](README.en.md)

Thiết bị để bàn dùng ESP32-C3 và màn hình OLED để hiển thị mức sử dụng gói Claude theo thời gian thực. Dữ liệu được đọc trực tiếp từ các header phản hồi API của Anthropic, tương ứng với thông tin trên trang mức sử dụng của claude.ai.

**Mặc định dùng màn hình SSD1306 128×64.** Firmware vẫn hỗ trợ SH1106; cả hai dùng cùng chân I²C: SDA GPIO 4, SCL GPIO 5.

## Mục đích

Thay vì phải mở trang claude.ai để kiểm tra hạn mức, bạn có thể nhìn màn hình trên bàn để biết mức sử dụng hiện tại. Thiết bị mặc định cập nhật mỗi phút.

## Phần cứng cần có

- ESP32-C3 Mini, còn được bán với tên ESP32-C3 SuperMini.
- OLED SSD1306 128×64, I²C tại địa chỉ `0x3C` (mặc định), hoặc SH1106 128×64 với cùng địa chỉ. Chọn bản firmware đúng bộ điều khiển.
- Bốn dây nối.
- Cáp USB-C.
- Gói Claude Pro, Max, Team hoặc Enterprise.

## Đấu dây

| Chân OLED | Chân ESP32-C3 |
|-----------|---------------|
| GND       | GND           |
| VCC       | 3.3V          |
| SDA       | GPIO 4        |
| SCL       | GPIO 5        |

SSD1306 và SH1106 dùng chung cách đấu dây này, không cần chân reset riêng.

## Lấy token

Thiết bị xác thực bằng OAuth token của Claude Code:

1. Cài Claude Code nếu chưa có: `npm install -g @anthropic-ai/claude-code`.
2. Chạy `claude setup-token` trong terminal.
3. Đăng nhập trong trình duyệt được mở ra.
4. Sao chép token xuất hiện trong terminal.

Token có tiền tố `sk-ant-oat01-`. Hãy lưu lại ngay khi được hiển thị để sử dụng khi cấu hình thiết bị. Cần có gói Claude Pro, Max, Team hoặc Enterprise.

## Cấu hình

Có thể nhập WiFi và token qua trình duyệt hoặc điền sẵn trong mã nguồn. Khi tự biên dịch firmware, cả hai cách đều yêu cầu điền `OAUTH_CLIENT_ID` trước khi build.

### Cách A: nhập WiFi và token qua trình duyệt

1. Nạp firmware và trang cấu hình theo hướng dẫn bên dưới.
2. Khi khởi động lần đầu, thiết bị tạo mạng WiFi `ClaudeMonitor`. Kết nối điện thoại hoặc máy tính vào mạng này.
3. Mở `192.168.4.1` trong trình duyệt.
4. Nhập tên WiFi, mật khẩu và token Claude.
5. Nhấn Save. Thiết bị khởi động lại, kết nối WiFi và bắt đầu hiển thị mức sử dụng.

Sau đó, bạn vẫn có thể thay đổi cấu hình bằng cách mở địa chỉ IP hiển thị ở chân màn hình OLED.

### Cách B: điền sẵn trong mã nguồn

Mở `src/main.cpp` và điền các giá trị gần đầu tệp:

```cpp
#define WIFI_SSID       "MyHomeNetwork"
#define WIFI_PASSWORD   "supersecret"
#define OAUTH_TOKEN     "sk-ant-oat01-..."
#define OAUTH_CLIENT_ID "9d1c250a-..."
```

Khi cả tên WiFi và mật khẩu đã được điền, thiết bị kết nối trực tiếp vào mạng khi khởi động. Có thể để trống token rồi nhập qua trình duyệt. Nếu màn hình hiện "Add your token", thiết bị đang chờ bạn nhập token.

Để lấy `OAUTH_CLIENT_ID`, chạy lệnh sau trên máy đã cài Claude Code:

```bash
node -e "
const fs = require('fs');
const b = fs.readFileSync(require('which').sync('claude'));
const m = b.toString('latin1').match(/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}/g);
const id = m && m.find(x => x.startsWith('9d1c'));
console.log(id || 'not found');
"
```

Đây là ID ứng dụng Claude Code, không phải ID tài khoản của bạn. Giá trị này không phải bí mật và có thể thay đổi giữa các phiên bản. Quá trình biên dịch sẽ báo lỗi nếu bạn để trống `OAUTH_CLIENT_ID`.

Để trống thông tin WiFi nếu muốn thiết bị mở trang thiết lập khi khởi động lần đầu.

> [!WARNING]
> Nếu điền token trực tiếp vào mã nguồn, token sẽ được lưu dưới dạng văn bản thuần trong firmware. Không chia sẻ bản firmware có chứa token của bạn.

## Biên dịch và nạp firmware

Đây là dự án PlatformIO. Mở bằng VS Code có cài tiện ích PlatformIO hoặc dùng terminal.

### SSD1306 — mặc định

Môi trường mặc định là `esp32-c3-mini-ssd1306`. Không cần thêm `-e`:

```bash
pio run                    # biên dịch firmware SSD1306
pio run --target erase     # xóa flash khi nạp lần đầu
pio run --target uploadfs  # nạp trang cấu hình web
pio run --target upload    # nạp firmware SSD1306
pio device monitor         # xem log serial, tùy chọn
```

### SH1106 — tùy chọn

Chọn môi trường `esp32-c3-mini` trong PlatformIO hoặc chỉ định bằng `-e`:

```bash
pio run -e esp32-c3-mini                    # biên dịch firmware SH1106
pio run -e esp32-c3-mini --target erase     # xóa flash khi nạp lần đầu
pio run -e esp32-c3-mini --target uploadfs  # nạp trang cấu hình web
pio run -e esp32-c3-mini --target upload    # nạp firmware SH1106
```

Trên Windows, có thể thay `pio` bằng `platformio.exe`. Điền `OAUTH_CLIENT_ID` trước khi biên dịch. Cả hai bản đều giữ SDA GPIO 4 và SCL GPIO 5; bộ điều khiển được chọn lúc biên dịch.

Lệnh `erase` xóa các thiết lập đã lưu. Nên dùng khi nạp lần đầu hoặc khi cấu hình cũ gây lỗi. Cần chạy `uploadfs` ít nhất một lần để nạp trang web; về sau chỉ cần `upload` nếu không thay đổi trang web.

Nếu báo sai loại chip, kiểm tra board trong PlatformIO là `esp32-c3-devkitm-1`.

## Nội dung trên màn hình

Thiết bị tự chuyển giữa hai trang thanh mức sử dụng. Có thể nhấn nút BOOT để chuyển trang thủ công.

```text
Current session          16%
####........................
       Resets in 1h 21m
```

Tiêu đề nằm bên trái, phần trăm bên phải, thanh mức sử dụng ở dưới và thời gian còn lại đến khi đặt lại hạn mức ở giữa. Chân màn hình hiển thị thời gian đến lần cập nhật tiếp theo và địa chỉ IP thiết bị.

Hai trang chính luôn được bật:

- Current session: cửa sổ sử dụng 5 giờ.
- Weekly, all models: cửa sổ sử dụng 7 ngày cho tất cả mô hình.

Nếu API không trả về phần trăm cho một cửa sổ, thiết bị vẫn hiển thị thời gian đặt lại hạn mức nếu có.

## Trang cấu hình

Sau khi thiết bị kết nối WiFi, mở địa chỉ IP của thiết bị trong trình duyệt. Trang web hỗ trợ sử dụng trên điện thoại. Tên các nút bên dưới giữ nguyên như trên giao diện.

### Usage — mức sử dụng

![Mức sử dụng](docs/config-usage.png)

Hiển thị phiên hiện tại bên trái và mức sử dụng tuần bên phải. Phần trăm và thanh mức sử dụng cập nhật khi nhấn Refresh hoặc Poll now. Thời gian đặt lại cho biết còn bao lâu đến khi cửa sổ đó được đặt lại.

### WiFi

![Cấu hình WiFi](docs/config-wifi.png)

Nhập tên mạng và mật khẩu WiFi. Ô SSID hiển thị tên mạng đã lưu. Để trống mật khẩu nếu muốn giữ mật khẩu hiện tại. Lưu thông tin WiFi mới sẽ khiến thiết bị khởi động lại ngay.

### Claude OAuth token

![Cấu hình OAuth](docs/config-oauth.png)

Dán token `sk-ant-oat01-` vào ô access token. Sau khi lưu, dòng "access token saved" màu xanh xác nhận token đã được lưu. Để trống ô này khi lưu các thiết lập khác để giữ token hiện tại. Refresh token là tùy chọn, dùng khi muốn thiết bị tự làm mới access token khi hết hạn.

### Polling and display — chu kỳ cập nhật và hiển thị

![Chu kỳ cập nhật](docs/config-polling.png)

Poll interval quy định khoảng thời gian giữa các lần gọi API, mặc định là 60 giây. Page cycle time quy định thời gian chuyển trang OLED. Chọn Manual nếu muốn tự chuyển bằng nút BOOT.

### Show on screen — nội dung hiển thị

![Nội dung hiển thị](docs/config-screen.png)

Weekly Sonnet only dành cho người dùng gói Max có hạn mức Sonnet riêng. Device uptime hiển thị thời gian thiết bị đã chạy từ lần khởi động gần nhất. Cả hai tùy chọn đều tắt mặc định.

### Actions — thao tác

![Các thao tác](docs/config-actions.png)

- Poll now: gọi API ngay và cập nhật màn hình.
- Refresh: tải lại trạng thái từ thiết bị, không gọi API mới.
- Save settings: lưu cấu hình vào flash.
- Factory reset: xóa cấu hình và đưa thiết bị về chế độ thiết lập ban đầu.

## Xử lý sự cố

**Màn hình nhiễu hoặc hiển thị sai.** Kiểm tra bản firmware khớp bộ điều khiển: `esp32-c3-mini-ssd1306` cho SSD1306 (mặc định), `esp32-c3-mini` cho SH1106. Hai loại có thể trông giống nhau nhưng cần driver khác nhau. Kiểm tra màn hình là 128×64 và các dây nối chắc chắn.

**Màn hình không sáng.** Dùng chương trình quét I²C để xác nhận địa chỉ `0x3C`. Kiểm tra VCC nối 3.3V, SDA nối GPIO 4 và SCL nối GPIO 5.

**Thiết bị liên tục vào chế độ thiết lập.** Cần lưu cả tên WiFi và mật khẩu. Kiểm tra log `[cfg] configured=yes`. Nếu là `no`, thông tin WiFi chưa được lưu đúng. Có thể xóa flash rồi nạp lại.

**Màn hình hiện "Add your token".** WiFi đã kết nối nhưng chưa có token. Mở địa chỉ IP của thiết bị và nhập token `sk-ant-oat01-`.

**Thanh mức sử dụng hiện dấu gạch ngang.** Kiểm tra token và log `[poll] 5h=.. 7d=..`. Nếu có lỗi 401, token có thể không hợp lệ hoặc đã hết hạn và cần thay mới.

**Thời gian đặt lại hiện dấu gạch ngang.** Thiết bị cần đồng bộ giờ qua NTP sau khi kết nối WiFi. Nếu mạng chặn NTP, phần đếm ngược không hoạt động, nhưng thanh mức sử dụng vẫn hiển thị dữ liệu API trả về.

**Nút Save quay mãi khi nhập WiFi.** Sau khi lưu WiFi mới, thiết bị khởi động lại và mạng `ClaudeMonitor` biến mất. Trang web sẽ hiện "Saved, reconnecting". Kết nối lại điện thoại hoặc máy tính vào WiFi nhà bạn rồi mở địa chỉ IP hiển thị trên OLED.

## Về API

Thiết bị đọc các header mức sử dụng do Anthropic trả về trong phản hồi API thông thường và hiển thị chúng trên OLED. Không cần thu thập dữ liệu từ giao diện trang web.

## Giấy phép

MIT.
