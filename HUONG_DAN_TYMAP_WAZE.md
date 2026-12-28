# Hướng Dẫn Sử Dụng & Lắp Đặt TYMAP Waze (ESP32-S3 / ESP32-C3)

Tài liệu hướng dẫn chính thức cho hệ thống **TYMAP Waze** gồm ứng dụng Android **TYMAP Waze** (`v1.29+`), giao thức **HLP/1** qua Bluetooth BLE / Classic SPP, và màn hình HUD rời dùng **ESP32-S3 (GC9A01 tròn 240×240)** hoặc **ESP32-C3 (OLED SSD1306 128×64)**.

---

## 1. Tính năng chính của TYMAP Waze

- **Dẫn đường Waze đầy đủ lên màn hình rời:** Tốc độ thực tế (`km/h`), giới hạn tốc độ, cảnh báo quá tốc độ, camera tốc độ, vùng cấm vượt, chỉ dẫn làn đường, mũi tên rẽ kế tiếp & rẽ sau đó, khoảng cách, ETA và tên đường.
- **4 chế độ hiển thị trên ESP32:**
  - `HUD (0)`: Mũi tên dẫn đường lớn, khoảng cách, tốc độ, giới hạn tốc độ và cảnh báo giao thông.
  - `MAP (1)`: Truyền khung hình bản đồ trực tiếp từ Waze sang màn hình ESP32.
  - `MIX (2)`: Bản đồ kết hợp mini-HUD và cảnh báo ở góc màn hình.
  - `STATUS (3)`: Màn hình chờ hiển thị đồng hồ, trạng thái kết nối BLE và điện áp bình ắc quy.
- **Tích hợp Google Maps (2 cách):**
  1. **Share vị trí từ Google Maps sang TYMAP Waze:** Hỗ trợ link rút gọn `maps.app.goo.gl`, `goo.gl/maps`, tọa độ `@lat,lng`, `q=lat,lng` để ghim điểm đến và mở dẫn đường trực tiếp trên Waze.
  2. **Dẫn đường trực tiếp trên Google Maps → HUD ESP32:** Khi bạn dẫn đường bằng Google Maps, TYMAP Waze đọc thông báo chỉ đường và gửi mũi tên + khoảng cách sang ESP32 ở **chế độ HUD thuần (`HUD_MODE`, không bật `MAP`/`MIX`)**. Khi Google Maps ngừng dẫn đường, ESP32 tự động quay về **chế độ chờ (`STATUS_MODE`)**.
- **Chạy nền ổn định khi tắt màn hình điện thoại:** Foreground service `HudLinkService` duy trì truyền dữ liệu liên tục ngay cả khi khóa màn hình, giúp tiết kiệm pin và giảm nóng máy.
- **Cập nhật OTA trong app:** Tự kiểm tra và cập nhật **App TYMAP Waze** (`tymap_waze_ota.json`) và **Firmware ESP32** (`tymap_fw_ota.json`) từ `phamngocty/tymapwebside`.

---

## 2. Tải về & Phiên bản hiện hành

- **Trang web & hướng dẫn trực tuyến:** `https://phamngocty.github.io/tymapwebside/`
- **App Android (`TYMAP Waze`):** tải bản mới nhất (`TYMAP_Waze_full.apk`) từ GitHub Releases hoặc cập nhật OTA trong **Cài đặt Mod → Cập nhật**.
- **Firmware ESP32:**
  - `ESP32-S3 GC9A01` (Màn hình tròn 1.28" 240×240, BLE `TYMAP-S3`)
  - `ESP32-C3 OLED` (Màn hình 0.96" 128×64)

---

## 3. Sơ đồ đấu nối phần cứng (Pinout)

### 3.1. ESP32-S3 + Màn hình tròn GC9A01 (240×240 SPI)

| Chức năng | Chân trên module | GPIO ESP32-S3 | Ghi chú |
| :--- | :--- | :--- | :--- |
| SPI Clock | `SCL` / `CLK` | **GPIO 13** | SPI 80MHz |
| SPI Data | `SDA` / `DIN` | **GPIO 12** | MOSI |
| Data / Command | `DC` | **GPIO 11** | — |
| Chip Select | `CS` | **GPIO 10** | — |
| Reset | `RST` / `RES` | **GPIO 9** | — |
| Backlight | `BL` / `BLK` | **GPIO 14** | Mức HIGH |
| Nút `MODE` | Nút bấm 1 | **GPIO 1** | Kéo xuống `GND` khi bấm |
| Nút `ZOOM` | Nút bấm 2 | **GPIO 2** | Kéo xuống `GND` khi bấm |
| Đo điện áp bình | Cầu phân áp | **GPIO 3** | `R1 = 100kΩ`, `R2 = 10kΩ` (tỷ lệ `×11.0`) |
| USB Native | Type-C | **GPIO 19 (D-), GPIO 20 (D+)** | Nạp firmware & Serial debug |

### 3.2. ESP32-C3 + Màn hình OLED SSD1306 (128×64 I2C)

| Chức năng | Chân trên module | GPIO ESP32-C3 | Ghi chú |
| :--- | :--- | :--- | :--- |
| I2C Data | `SDA` | **GPIO 6** | — |
| I2C Clock | `SCL` | **GPIO 7** | — |
| Nút `MODE` | Nút bấm 1 | **GPIO 2** | Kéo xuống `GND` khi bấm |
| Nút `ZOOM` | Nút bấm 2 | **GPIO 3** | Kéo xuống `GND` khi bấm |
| Đo điện áp bình | Cầu phân áp | **GPIO 0** | `R1 = 100kΩ`, `R2 = 10kΩ` (tỷ lệ `×11.0`) |
| USB Native | Type-C | **GPIO 18 (D-), GPIO 19 (D+)** | Nạp firmware & Serial debug |

---

## 4. Cài đặt & Kết nối lần đầu (5 bước)

### Bước 1: Cài APK & Cấp quyền trên Android
1. Cài đặt `TYMAP_Waze_full.apk` (cho phép cài từ nguồn không xác định).
2. Cấp các quyền quan trọng để app hoạt động ổn định:
   - **Thiết bị lân cận / Bluetooth:** để quét và kết nối ESP32.
   - **Vị trí:** chọn **Luôn cho phép** (hoặc cho phép khi dùng app).
   - **Truy cập thông báo (`Notification Access`):** bắt buộc nếu dùng tính năng dẫn đường Google Maps đẩy sang HUD ESP32.
   - **Tắt tối ưu hóa pin (`Không hạn chế`):** để `HudLinkService` không bị Android ngắt khi tắt màn hình.
   - **Hiển thị trên ứng dụng khác (`Overlay`):** nếu bật nút điều khiển nổi hoặc truyền màn hình bản đồ (`MAP`/`MIX`).

### Bước 2: Kết nối ESP32 qua BLE (`HudLink`)
1. Cấp nguồn cho mạch ESP32 (màn hình sẽ hiển thị trạng thái chờ và phát BLE `TYMAP-S3`).
2. Mở app **TYMAP Waze** → vào **Cài đặt Mod → Thiết bị → HUD Link**.
3. Chọn phương thức kết nối **BLE GATT** (khuyên dùng) → bấm chọn thiết bị **`TYMAP-S3`** → bật công tắc **HUD Link**.
4. Khi kết nối thành công, ESP32 tự chuyển theo trạng thái dẫn đường và tự kết nối lại khi bật lại nguồn.

### Bước 3: Sử dụng dẫn đường trên Waze
- Khi chưa dẫn đường: ESP32 ở chế độ chờ **`STATUS`**.
- Khi bắt đầu dẫn đường trên Waze: ESP32 chuyển sang chế độ bạn đã chọn (`HUD`, `MAP` hoặc `MIX`).
- Có thể chuyển qua lại giữa `HUD` / `MAP` / `MIX` / `STATUS` bằng **nút nổi trên app** hoặc **nút `MODE` trên mạch ESP32**.

### Bước 4: Sử dụng với Google Maps
- **Share vị trí sang Waze:** Trong Google Maps, bấm **Chia sẻ (Share)** địa điểm → chọn **TYMAP Waze** → app tự giải mã link (`maps.app.goo.gl`, tọa độ) và mở thẳng ghim/dẫn đường trên Waze.
- **Dẫn đường trực tiếp trên Google Maps:** Bấm **Bắt đầu (Start)** trên Google Maps → ESP32 tự động chuyển sang **`HUD`** để hiển thị mũi tên rẽ, khoảng cách và tên đường (không mở `MAP`/`MIX`). Khi bạn bấm **Thoát** dẫn đường trên Google Maps, ESP32 tự động quay về **`STATUS`**.

### Bước 5: Cập nhật OTA App & Firmware
- Mở **Cài đặt Mod → Cập nhật** để kiểm tra phiên bản mới nhất của **TYMAP Waze APK** hoặc **Firmware ESP32** (`ESP32-S3 GC9A01` / `ESP32-C3 OLED`) và cập nhật trực tiếp.

---

## 5. Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
| :--- | :--- | :--- |
| Dẫn đường Google Maps nhưng ESP32 không hiện mũi tên | Chưa cấp quyền **Truy cập thông báo** cho TYMAP Waze | Vào *Cài đặt Android → Quyền truy cập thông báo* → bật **TYMAP Waze**, sau đó mở lại `HUD Link`. |
| Share link `maps.app.goo.gl` chỉ mở app không ghim | Mạng yếu lúc giải mã redirect hoặc dùng bản cũ | Cập nhật lên **TYMAP Waze v1.29+** và kiểm tra kết nối mạng khi bấm Share. |
| Tắt màn hình điện thoại là ESP32 mất dữ liệu | Android đưa app vào chế độ ngủ | Đặt pin cho **TYMAP Waze** ở mức **Không hạn chế (Unrestricted)**. |
| Không tìm thấy `TYMAP-S3` khi quét BLE | Chưa bật Vị trí / Bluetooth hoặc ESP32 đang kết nối máy khác | Bật Bluetooth + Vị trí trên điện thoại, reset nguồn ESP32 rồi quét lại trong **HUD Link**. |
