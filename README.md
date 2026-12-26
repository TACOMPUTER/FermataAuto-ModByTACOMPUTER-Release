# Fermata Auto – Bản Mod cho Mazda 3 (núm xoay) 🚗

> Bản mod của **TACOMPUTER-ClaudeAI**, dựa trên Fermata 2.0.2 (Andrey Pavlenko, GPLv3).
> Dành cho xe chỉ có **núm xoay** (Mazda 3 Commander Knob) chạy qua **Android Auto**.

---

## 1. Bạn được gì?

| Tiện ích | Mô tả ngắn |
|---|---|
| 🎛️ **Điều khiển 100% bằng núm** | Nghiêng núm để nhảy nút, nhấn núm để bấm. Không cần chạm màn hình. |
| 🎵 **Cụm Media gọn trên màn xe** | Phát/Tạm dừng, Lùi/Tới, Tắt tiếng, YouTube, Yêu thích, TV, Web, Toàn màn hình… |
| 🗺️ **MultiNAV – dẫn đường nhiều điểm** | Nói hoặc gõ tối đa 4 điểm đến, gửi sang Vietmap Live / Google Maps / microG Maps / Waze. |
| 🎤 **Ra lệnh bằng giọng nói** | "Dẫn đường đến …", "Không" để sửa lại, địa điểm quen (nhà, cơ quan…) nhớ sẵn. |
| 💬 **Bong bóng bản đồ** | Bật/tắt bong bóng Vietmap Live ngay trên màn xe (Rõ / Mờ / Dời). |
| 🌙 **Điều khiển màn hình xe** | Sáng / Tối / Tắt / Menu ngay trong cụm Media. |
| 🤖 **Chat Claude** | Hỏi đáp bằng API key của bạn – luôn miễn phí. |

> 📷 **[Chỗ để ảnh thật: màn hình xe đang chạy Fermata với cụm Media]**

### Cụm Media (vẽ minh hoạ)

![Cụm Media](images/cum-media.svg)

### MultiNAV (vẽ minh hoạ)

![MultiNAV](images/multinav.svg)

> 📷 **[Chỗ để ảnh thật: MultiNAV trên màn xe]**

---

## 2. Cái gì miễn phí, cái gì cần Licensed?

| | Miễn phí | Cần Licensed |
|---|:--:|:--:|
| Tất cả tính năng gốc của Fermata (nhạc, video, TV, YouTube…) | ✅ | |
| Chat Claude (dùng API key của bạn) | ✅ | |
| Màn hình kích hoạt, Quản lý Licensed, Giới thiệu | ✅ | |
| Xuất / nhập cài đặt | ✅ | |
| Điều khiển bằng núm (nghiêng/nhấn) | | ⭐ |
| Cụm Media trên màn xe | | ⭐ |
| MultiNAV + giọng nói + địa điểm quen | | ⭐ |
| Bong bóng bản đồ | | ⭐ |
| Các tuỳ chỉnh Mod khác | | ⭐ |

**Quy tắc Licensed:**
- 🆓 **Dùng thử 7 ngày** đầy đủ tính năng, tính từ lần cài đầu tiên trên máy.
- 🔑 Mỗi key chỉ dùng cho **một điện thoại** (gắn với "key thiết bị" dạng `XXXX-XXXX-XXXX-XXXX`).
- 📅 Key có hạn **1 năm**, có thể gia hạn.
- ♻️ Hết hạn hoặc chưa kích hoạt: app **chạy y như bản gốc**, không mất dữ liệu.
- 💰 Giá và cách thanh toán: **liên hệ tác giả**.
- 📞 Liên hệ: Zalo **Bố Mi Na** – https://zalo.me/0933848990

### Cách kích hoạt

![Màn hình kích hoạt](images/licensed.svg)

1. Mở app trên điện thoại → màn hình kích hoạt.
2. Bấm **Sao chép** key thiết bị, gửi cho tác giả.
3. Nhận key, **dán vào ô** rồi bấm **Kích hoạt** (hoặc **Quét QR mã kích hoạt**).
4. Chưa muốn mua? Bấm **Trải nghiệm không Kích Hoạt**.

---

## 3. Cần những ứng dụng nào?

| Ứng dụng | Bắt buộc? | Dùng để |
|---|:--:|---|
| **Android Auto** | ✅ Bắt buộc | Kết nối điện thoại lên màn xe |
| **Vietmap Live** (`vn.vietmap.live`) | Tuỳ chọn | Bản đồ dẫn đường (số 1 trong MultiNAV) |
| **Google Maps** | Tuỳ chọn | Bản đồ (số 2) |
| **microG Maps** | Tuỳ chọn | Bản đồ (số 3) |
| **Waze** | Tuỳ chọn | Bản đồ (số 4) |
| **BlackScreen** | Tuỳ chọn | Giả tắt màn hình điện thoại mà vẫn chạy |
| **Magisk + LSPosed/Vector** | Tuỳ chọn (cần root) | Bong bóng Vietmap Live, đọc key đã lưu |
| Khoá API Vietmap / Goong (miễn phí) | Tuỳ chọn | Gợi ý địa chỉ khi gõ/nói trong MultiNAV |

> Chỉ cần **Android Auto + Fermata Mod** là đã dùng được phần lớn tính năng.

---

## 4. Quyền cần cấp

App sẽ hỏi lần đầu mở. Nên cấp đủ để chạy ổn định.

| Quyền | Để làm gì | Bắt buộc? |
|---|---|:--:|
| **Truy cập mọi tệp** | Lưu thông tin dùng thử/key, còn nguyên sau khi cài lại app | ✅ Bắt buộc |
| **Micro** | Nói tên kênh/video, ra lệnh giọng nói, MultiNAV | Nên có |
| **Thông báo** | Phát nền ổn định, không bị hệ thống tắt | Nên có |
| **Âm thanh và video** | Đọc nhạc, video, danh sách phát | Nên có |
| **Hiển thị trên ứng dụng khác** | Bong bóng bản đồ | Tuỳ chọn |
| **Camera** | Chỉ để quét QR kích hoạt | Tuỳ chọn |
| **Root (Magisk)** | Đọc key đã lưu, bật bong bóng Vietmap Live | Tuỳ chọn |

> 🔒 App **không** thu thập hay gửi dữ liệu cá nhân về tác giả.

---

## 5. Cài đặt nhanh (4 bước)

1. Cài **Android Auto** (nếu chưa có) và kết nối với xe.
2. Cài file **.apk** của Fermata Auto Mod (tải ở trang Release).
3. Mở app, **cấp quyền** theo hướng dẫn trong màn giới thiệu.
4. Kết nối xe → Fermata hiện trong Android Auto. Dùng thử 7 ngày hoặc nhập key.

> 📷 **[Chỗ để ảnh thật: màn hình giới thiệu quyền lần đầu]**

---

## 6. Cách dùng

### Núm xoay
- **Nghiêng ngắn** = nhảy sang nút kế · **giữ nghiêng** = di chuyển tự do · **nhấn** = bấm.
- Trong Cụm Media, nghiêng trái/phải ở mép hàng sẽ **quay vòng** sang đầu hàng kia.

### Cụm Media
Bốn khu: **Bong bóng GT** · **Micro (Mic, Nav)** · **Điều khiển Media** · **Màn hình xe**. Chỉnh trong *Cài đặt*.

### MIC / MultiNAV bằng giọng nói
Bấm **Mic** rồi nói, ví dụ:
- "Dẫn đường đến *[địa chỉ]*"
- "Thêm điểm đến *[địa chỉ]*"
- "Không" → nói lại để sửa
- Chọn bản đồ: "Google Maps", "Waze", "Vietmap"…
- Địa điểm quen (nhà, cơ quan…) nhớ sẵn, nói tên là đi.

Sau đó bấm **CHỈ ĐƯỜNG**. **RESET** để làm lại.

---

## 7. Gặp sự cố?

| Hiện tượng | Cách xử lý |
|---|---|
| Nút Mod không hoạt động | Kiểm tra Licensed còn hạn / còn 7 ngày dùng thử |
| Mất dùng thử sau khi cài lại | Cấp lại quyền **Truy cập mọi tệp** và **Sửa cài đặt hệ thống** |
| Bong bóng không hiện | Cần root + LSPosed/Vector và Vietmap Live đã bật |
| Mic không nghe | Cấp quyền **Micro** |
| Nhạc bị dừng bất thường | Cấp quyền **Thông báo**, tắt tối ưu pin cho app |
| Android Auto không thấy Fermata | Bật *Chế độ nhà phát triển* của Android Auto, cho phép nguồn không xác định |

---

## 8. Ghi công & giấy phép

- Fermata Media Player: **Andrey Pavlenko**, giấy phép **GPLv3**.
- Bản Mod: **TACOMPUTER-ClaudeAI**.
- Vietmap Live, Google Maps, Waze… thuộc về chủ sở hữu tương ứng.

*Mod by TACOMPUTER-ClaudeAI*
