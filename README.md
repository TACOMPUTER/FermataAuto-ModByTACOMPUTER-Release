# Fermata Auto – Bản Mod cho Mazda 3 (núm xoay) 🚗

> Bản mod của **TACOMPUTER-ClaudeAI**, dựa trên Fermata 2.0.2 (Andrey Pavlenko, GPLv3).
> Dành cho xe chỉ có **núm xoay** (Mazda 3 Commander Knob) chạy qua **Android Auto**.

📥 **Tải bản mới nhất:** mục **Releases** → tải file `.apk`.

---

## 1. Bạn được gì?

| Tiện ích | Mô tả ngắn |
|---|---|
| 🎛️ **Điều khiển 100% bằng núm** | Nghiêng núm để nhảy nút, nhấn núm để bấm. Không cần chạm màn hình. |
| 🎵 **Cụm Media gọn trên màn xe** | Phát/Tạm dừng, Bài trước/sau, Tắt tiếng, YouTube, Yêu thích, TV, Web, Toàn màn hình, chỉnh sáng/tối màn xe. |
| 🗺️ **MultiNAV – dẫn đường nhiều điểm** | Nói hoặc gõ tối đa 4 điểm đến, gửi sang Vietmap Live / Google Maps / microG Maps / Waze. |
| 🎤 **Ra lệnh bằng giọng nói** | "Dẫn đường đến …", mở kênh TV, YouTube, hỏi trợ lý AI; địa điểm quen (nhà, cơ quan…) nhớ sẵn. |
| 🤖 **Trợ lý AI trên micro** | Hỏi đáp nhiều lượt bằng Gemini / Claude / ChatGPT (dùng key của bạn, miễn phí), xe đọc câu trả lời. |
| 💬 **Bong bóng cảnh báo, tốc độ** | Bong bóng Vietmap Live hoặc Waze Mod hiện ngay trên màn xe (Rõ / Mờ / Dời). |
| 🌙 **Tắt màn xe thông minh** | Nhấn đúp nút Trước: màn đen với đồng hồ, ngày âm lịch, la bàn, cao độ và bong bóng. |
| 🔋 **Dòng pin, theme, cursor** | Dòng pin trên đỉnh màn xe, theme tối/sáng/theo đèn xe, chỉnh cursor. |

---

## 2. Cụm Media – từng nút làm gì?

Cụm Media hiện trên màn xe, chia 4 khu. Nghiêng núm để nhảy giữa các nút, nhấn để bấm.

![Cụm Media](images/cum-media.png)

- **Bong bóng GT** (nút 1–6): chỉnh bong bóng cảnh báo/tốc độ. Các nút Rõ, Mờ, Di chuyển sáng lên khi bong bóng đang hiện.
- **Micro** (7–8): Micro để nói lệnh; MultiNAV để dẫn đường nhiều điểm.
- **Điều khiển Media** (9–18): điều khiển nhạc/video đang phát và mở nhanh YouTube, TV, Web.
- **Màn hình xe** (19–22): sáng hơn, tắt màn, tối hơn, menu nhỏ.

---

## 3. MultiNAV – dẫn đường nhiều điểm

Bấm nút **MultiNAV** trong khu Micro. Có thể **gõ bằng bàn phím điện thoại** hoặc **nói**.

![MultiNAV](images/multinav.png)

**Nhập bằng bàn phím:** gõ tới đâu, gợi ý hiện tới đó. Chọn một gợi ý để chốt điểm.

**Nhập bằng giọng nói:** bấm Micro rồi nói, ví dụ:
- "Dẫn đường đến *[địa chỉ]*", có thể thêm "bằng bản đồ số 2".
- Chỉ **một** kết quả: xe đọc lại địa chỉ, bạn nói "Đúng" hoặc "Sai".
- **Nhiều** kết quả (ví dụ "nhà thuốc Long Châu"): xe đọc "Hãy chọn danh sách địa điểm bên dưới" và hiện danh sách như khi gõ phím. Nghiêng núm xuống để chọn địa điểm, nhấn để chốt. Xong mới tới bước chọn bản đồ.
- Địa điểm quen (nhà, cơ quan…) nhớ sẵn trong *Địa điểm gọi nhanh*: nói tên là đi.
- Nói "Không, địa điểm là …" hoặc "Không, bản đồ số 2" để sửa nhanh.

Sau đó bấm **CHỈ ĐƯỜNG**. Có nhiều điểm: sang điểm kế khi bạn tới nơi (bán kính "đã tới" chỉnh được). **RESET** để làm lại.

> Gợi ý địa chỉ dùng **API Vietmap** và **API Goong** (miễn phí, không cần thẻ). Dán key trong *Cài đặt > Tiện ích mở rộng > Dẫn đường và giọng nói > MultiNav*.
> Tick **Ưu tiên Goong** (cùng chỗ) để tìm địa chỉ bằng Goong trước, Vietmap dự phòng. Bỏ tick (mặc định): Vietmap trước, Goong dự phòng.

---

## 4. Tiện ích mở rộng (menu Cài đặt)

Mở **Cài đặt > Tiện ích mở rộng**. Có 5 nhóm:

<p align="center"><img src="images/fa-giaodien.png" width="640" alt="Màn xe: YouTube với Cụm Media"></p>
<p align="center"><sub>Trên màn xe: nút <b>≡</b> (khu Màn hình xe, nút cuối) mở menu nhỏ.</sub></p>
<p align="center"><img src="images/fa-menu.png" width="300" alt="Menu nhỏ"></p>
<p align="center"><sub>Menu nhỏ: Cài đặt · Tiện ích mở rộng · Restart · Thoát Menu · Quản lý Licensed · About.</sub></p>
<p align="center"><img src="images/tienich-menu.png" width="640" alt="5 nhóm của Tiện ích mở rộng"></p>


### 4.1. Chung và giao diện
- **Theme màn xe:** A (tối ấm), B (kem sáng), theo ngày/đêm hoặc theo đèn xe. Màu phong cách Claude (nền kem hoặc nâu ấm, thẻ bo tròn, màu nhấn đất nung) áp dụng cho toàn bộ giao diện Fermata trên màn xe: thanh công cụ, danh sách, menu cài đặt, popup. Đổi theme xong kết nối lại Android Auto để thấy màu mới. Trang web (YouTube, trình duyệt) giữ nguyên.
- **Mở YouTube đầu tiên khi lên màn xe:** bật/tắt.
- **Tìm kiếm YouTube bằng giọng nói:** tap thanh tìm kiếm, xe nghe; điện thoại hiện trang **Voice/Key** như MultiNAV (mic sáng khi xe đang nghe, bấm biểu tượng bàn phím để gõ). Thanh địa chỉ của trình duyệt vẫn dùng bàn phím Android Auto.
- **Cursor:** tốc độ di chuyển, kích thước, màu (vàng viền đen hoặc trắng).

<p align="center"><img src="images/fa-theme.png" width="640" alt="Theme màn xe"></p>
<p align="center"><sub>Theme màn xe: A (tối ấm), B (kem sáng), theo ngày/đêm hoặc theo đèn xe.</sub></p>
<p align="center"><img src="images/fa-cursor.png" width="640" alt="Cursor"></p>
<p align="center"><sub>Cursor: tốc độ, kích thước, màu.</sub></p>

### 4.2. Màn xe
- **Cụm Media:** tỷ lệ 100–150%, kích thước mặc định.
- **Dòng pin (đỉnh màn xe):** bật/tắt, độ rõ, kích thước.
- **Màn tắt (đồng hồ, la bàn, bong bóng):** *Nguồn định vị* (Hệ thống GPS hoặc Fused) cho la bàn và cao độ; *cỡ bong bóng khi tắt màn*.

<p align="center"><img src="images/fa-manxe.png" width="640" alt="Màn xe"></p>
<p align="center"><img src="images/fa-pin.png" width="640" alt="Dòng pin"></p>
<p align="center"><sub>Dòng pin đỉnh màn xe: bật/tắt, độ rõ, kích thước.</sub></p>
<p align="center"><img src="images/fa-mantat-cai.png" width="640" alt="Màn tắt: nguồn định vị"></p>
<p align="center"><sub>Màn tắt: chọn nguồn định vị (Hệ thống GPS hoặc Fused) và cỡ khi tắt màn.</sub></p>

### 4.3. Bong bóng cảnh báo, tốc độ
- **Chọn bong bóng:** Vietmap Live hoặc Waze Mod; bật/tắt (Enabled).
- **Vị trí** (8 vị trí), **tự di chuyển** quanh màn (30 giây – 3 phút), **kích thước**, **độ rõ**.
- Waze Mod: cấp quyền một lần; tự tắt Waze khi RAM thấp.
- Vietmap Live: nhận biết bong bóng đã chạy (nhiều phương án).

<p align="center"><img src="images/fa-bubble-cai.png" width="640" alt="Cài đặt bong bóng"></p>
<p align="center"><sub>Cài đặt bong bóng: chọn Vietmap Live / Waze Mod, vị trí, tự di chuyển, kích thước, độ rõ.</sub></p>
<p align="center"><img src="images/bubble-vml.png" width="640" alt="Bong bóng Vietmap Live trên màn xe"></p>
<p align="center"><sub>Bong bóng Vietmap Live đè lên video, cạnh dòng pin ở đỉnh màn.</sub></p>
<p align="center"><img src="images/bubble-waze.png" width="640" alt="Bong bóng Waze Mod trên màn xe"></p>
<p align="center"><sub>Bong bóng Waze Mod: tốc độ giới hạn và tốc độ xe.</sub></p>

### 4.4. Dẫn đường và giọng nói
- **MultiNav:** Vietmap API key, Goong API key, ứng dụng bản đồ mặc định, thời gian chờ Vietmap Live khởi động, bán kính "đã tới".
- **Âm thanh, giọng đọc:** luồng âm thanh, trộn với nhạc, âm lượng, tốc độ đọc, nút kiểm tra.
- **Địa điểm gọi nhanh:** đặt tên gọi cho địa chỉ ("công ty vợ tôi"), rồi nói "dẫn đường đến công ty vợ tôi".
- **Tạm dừng video khi app khác dùng micro**, và thời gian giữ dừng thêm sau Assistant.

<p align="center"><img src="images/fa-dannduong.png" width="640" alt="Dẫn đường và giọng nói"></p>
<p align="center"><img src="images/fa-multinav-key.png" width="640" alt="MultiNav: API key"></p>
<p align="center"><sub>MultiNav: dán API key Vietmap, Goong, tick <i>Ưu tiên Goong</i> nếu muốn tìm bằng Goong trước. (Key trong ảnh đã che.)</sub></p>

### 4.5. Trợ lý AI (micro)
- Bật **Gemini**, **Claude** hoặc **ChatGPT** và dán API key của bạn (key chỉ lưu trong app, mã hoá khi xuất cấu hình).
- **Thứ tự ưu tiên** khi bật nhiều AI: lỗi hoặc hết quota thì hỏi AI kế tiếp.
- **Cho AI tra cứu Google** (chỉ Gemini): thời tiết, tin tức. **Bắt đầu cuộc trò chuyện mới** để xoá trí nhớ.
- Lệnh của Fermata (dẫn đường, TV, YouTube) luôn chạy **trước** AI.

<p align="center"><img src="images/fa-ai.png" width="640" alt="Trợ lý AI"></p>
<p align="center"><sub>Trợ lý AI (micro): bật từng AI, dán key, chọn thứ tự ưu tiên.</sub></p>

---

## 5. Tắt màn xe: đồng hồ, la bàn, cao độ

**Nhấn đúp nút Trước** (hoặc nút tắt màn trong Cụm Media) để tắt màn xe. Màn đen hiện:
- đồng hồ lớn, thứ ngày tháng và **ngày âm lịch** (kèm can chi năm);
- **la bàn** (hướng bắc, xoay theo hướng xe khi xe chạy) và **cao độ** (GPS);
- có bong bóng: đồng hồ ở 1/3 trên, bong bóng ở 2/3 dưới. Không có bong bóng: đồng hồ phóng to cả màn.

<p align="center"><img src="images/tatman-bubble.png" width="560" alt="Tắt màn xe có bong bóng"></p>
<p align="center"><sub>Tắt màn xe, có bong bóng: đồng hồ ở trên, bong bóng ở 2/3 dưới.</sub></p>
<p align="center"><img src="images/tatman.png" width="560" alt="Tắt màn xe không bong bóng"></p>
<p align="center"><sub>Tắt màn xe, không bong bóng: đồng hồ, la bàn, cao độ phóng to cả màn.</sub></p>

Nghiêng hoặc nhấn núm để bật sáng lại màn xe.

---

## 6. Cái gì miễn phí, cái gì cần Licensed?

| | Miễn phí | Cần Licensed |
|---|:--:|:--:|
| Tất cả tính năng gốc của Fermata (nhạc, video, TV, YouTube…) | ✅ | |
| Chat Claude (dùng API key của bạn) | ✅ | |
| Màn hình kích hoạt, Quản lý Licensed, Giới thiệu | ✅ | |
| Xuất / nhập cài đặt | ✅ | |
| Điều khiển bằng núm (nghiêng/nhấn) | | ⭐ |
| Cụm Media trên màn xe | | ⭐ |
| MultiNAV + giọng nói + địa điểm quen + trợ lý AI | | ⭐ |
| Bong bóng, tắt màn xe, các tuỳ chỉnh Mod khác | | ⭐ |

**Quy tắc Licensed:**
- 🆓 **Dùng thử 7 ngày** đầy đủ tính năng, tính từ lần cài đầu tiên trên máy.
- 🔑 Mỗi key chỉ dùng cho **một điện thoại** (gắn với "key thiết bị" dạng `XXXX-XXXX-XXXX-XXXX`).
- 📅 Key có hạn **1 năm**, có thể gia hạn.
- ♻️ Hết hạn hoặc chưa kích hoạt: app **chạy y như bản gốc**, không mất dữ liệu.
- 💰 Ủng hộ cafe: **thông qua app**.
- 📞 Liên hệ: Zalo **Bố Mi Na** – https://zalo.me/0933848990

### Cách kích hoạt

![Màn hình kích hoạt](images/licensed.svg)

1. Mở app trên điện thoại → màn hình kích hoạt.
2. Bấm **Sao chép** key thiết bị, gửi cho tác giả.
3. Nhận key, **dán vào ô** rồi bấm **Kích hoạt** (hoặc **Quét QR mã kích hoạt**).
4. Chưa muốn mua? Bấm **Trải nghiệm không Kích Hoạt**.


**Cài lại app khi key còn hạn:** app tự phát hiện key đã lưu và hỏi khôi phục, bấm **Khôi phục** là dùng tiếp.

<p align="center"><img src="images/licensed-check.png" width="300" alt="Phát hiện key còn hiệu lực"></p>

---

## 7. Cần những ứng dụng nào?

| Ứng dụng | Bắt buộc? | Dùng để |
|---|:--:|---|
| **Android Auto** | ✅ Bắt buộc | Kết nối điện thoại lên màn xe |
| **Vietmap Live** (`vn.vietmap.live`) | Tuỳ chọn | Bản đồ dẫn đường (số 1 trong MultiNAV), bong bóng |
| **Google Maps** | Tuỳ chọn | Bản đồ (số 2) |
| **microG Maps** | Tuỳ chọn | Bản đồ (số 3) |
| **Waze** / **Waze Mod** | Tuỳ chọn | Bản đồ (số 4), bong bóng Waze |
| **BlackScreen** | Tuỳ chọn | Giả tắt màn hình điện thoại mà vẫn chạy |
| **Magisk + LSPosed/Vector** | Tuỳ chọn (cần root) | Bong bóng Vietmap Live, bật/tắt màn điện thoại |
| Khoá API Vietmap / Goong (miễn phí) | Tuỳ chọn | Gợi ý địa chỉ khi gõ/nói trong MultiNAV |
| Khoá API Gemini / Claude / ChatGPT | Tuỳ chọn | Trợ lý AI trên micro |

> Chỉ cần **Android Auto + Fermata Mod** là đã dùng được phần lớn tính năng.

---

## 8. Quyền cần cấp

App sẽ hỏi lần đầu mở. Nên cấp đủ để chạy ổn định.

| Quyền | Để làm gì | Bắt buộc? |
|---|---|:--:|
| **Truy cập mọi tệp** | Lưu thông tin dùng thử/key, còn nguyên sau khi cài lại app | ✅ Bắt buộc |
| **Micro** | Ra lệnh giọng nói, MultiNAV, trợ lý AI | Nên có |
| **Vị trí** | Gợi ý địa chỉ gần bạn, la bàn và cao độ khi tắt màn | Nên có |
| **Thông báo** | Phát nền ổn định, không bị hệ thống tắt | Nên có |
| **Âm thanh và video** | Đọc nhạc, video, danh sách phát | Nên có |
| **Hiển thị trên ứng dụng khác** | Bong bóng | Tuỳ chọn |
| **Camera** | Chỉ để quét QR kích hoạt | Tuỳ chọn |
| **Root (Magisk)** | Bong bóng Vietmap Live, bật/tắt màn điện thoại | Tuỳ chọn |

<p align="center"><img src="images/quyen-tatca.png" width="300" alt="Màn giới thiệu quyền"></p>
<p align="center"><sub>Màn giới thiệu: bấm <b>CHẤP NHẬN</b>, app xin từng quyền một.</sub></p>
<p align="center"><img src="images/quyen-hoi.png" width="640" alt="Hộp xin quyền"></p>
<p align="center"><sub>Mỗi quyền hiện một hộp hỏi (ví dụ Thông báo, Ảnh và video): chọn <b>Cho phép</b>.</sub></p>

> 🔒 App **không** thu thập hay gửi dữ liệu cá nhân về tác giả. Khoá API bạn nhập chỉ lưu trong app.

---

## 9. Cài đặt nhanh (4 bước)

1. Cài **Android Auto** (nếu chưa có) và kết nối với xe.
2. Cài file **.apk** của Fermata Auto Mod (tải ở trang Release).
3. Mở app, **cấp quyền** theo hướng dẫn trong màn giới thiệu.
4. Kết nối xe → Fermata hiện trong Android Auto. Dùng thử 7 ngày hoặc nhập key.

**Ảnh minh hoạ cài đặt**

- **Cài file .apk bằng KingInstaller** (nếu máy không cài được trực tiếp): chọn file .apk, bấm **Install as king**.

<p align="center"><img src="images/kinginstaller.png" width="300" alt="KingInstaller"></p>

- **Máy có root (tuỳ chọn):** trong **LSPosed/Vector**, bật mô-đun *Fermata Auto* và tick phạm vi: Fermata Auto, Android Auto, Maps, microG Maps, Vietmap Live, rồi bấm **Áp dụng**.

<p align="center"><img src="images/vector.png" width="300" alt="LSPosed/Vector: phạm vi mô-đun"></p>

- **Magisk > Superuser:** bật quyền root cho **Fermata Auto** (và Black Screen, AA-Logger nếu dùng).

<p align="center"><img src="images/magisk.png" width="300" alt="Magisk Superuser"></p>

Cài đặt của bạn (cỡ bong bóng, độ rõ, theme…) **được nhớ** cho lần sau. Muốn chắc, dùng *Xuất cài đặt* trước khi xoá dữ liệu app (file xuất không kèm key Licensed).

---

## 10. Núm xoay và phím vô lăng

### Núm xoay
- **Nghiêng ngắn** = nhảy sang nút kế · **giữ nghiêng** = di chuyển tự do (con trỏ vàng viền đen) · **nhấn** = bấm.
- Trong Cụm Media, nghiêng trái/phải ở mép hàng sẽ **quay vòng** sang đầu hàng kia.
- Mỗi lần nhảy sang nút khác có tiếng "ding" nhẹ (bật/tắt và chỉnh âm lượng trong *Tiện ích mở rộng*).

**Ví dụ dùng núm**
1. **Mở YouTube:** nghiêng tới nút YouTube trong Cụm Media, nhấn. Nghiêng tới thanh tìm kiếm, nhấn, xe nghe: bạn nói tên video, chữ hiện vào ô và tìm luôn. Muốn gõ thì bấm biểu tượng bàn phím trên trang Voice/Key của điện thoại.
2. **Dẫn đường bằng giọng nói:** nghiêng tới **Micro**, nhấn, nói "Dẫn đường đến nhà thuốc Long Châu". Danh sách địa điểm hiện ra: nghiêng **xuống** tới địa điểm cần đi, nhấn để chọn, rồi nhấn tiếp bản đồ muốn dùng.
3. **Chỉnh bong bóng cảnh báo:** nghiêng tới nút **Rõ** hoặc **Mờ**, nhấn nhiều lần cho tới khi vừa mắt; kết quả được nhớ cho lần sau.
4. **Dẫn đường nhiều điểm:** nghiêng tới **MultiNAV**, nhấn. Nghiêng tới ô điểm đích, nhấn để nhập; nghiêng xuống danh sách gợi ý, nhấn để chọn; nghiêng tới **CHỈ ĐƯỜNG**, nhấn.
5. **Bật sáng lại màn xe** khi đang tắt màn: nghiêng hoặc nhấn núm bất kỳ.
6. **Huỷ khi đang nghe:** nghiêng núm để huỷ lệnh giọng nói đang chờ.

### Phím vô lăng
| Phím | Làm gì |
|---|---|
| **Nhấn đúp nút Trước (Previous)** | Tắt màn xe (hiện đồng hồ, la bàn, cao độ). Nhấn đúp lần nữa để bật sáng lại. |
| **Giữ nút Sau (Next)** | Bong bóng cảnh báo **rõ hơn**, thêm 10% mỗi 0,5 giây khi còn giữ. |
| **Giữ nút Trước (Previous)** | Bong bóng cảnh báo **mờ hơn**, bớt 10% mỗi 0,5 giây khi còn giữ. |

**Ví dụ dùng phím vô lăng**
1. **Đang chạy, muốn màn xe tối:** nhấn đúp **Trước** — màn chuyển sang đồng hồ. Muốn xem lại bản đồ, nhấn đúp **Trước** lần nữa.
2. **Bong bóng che bản đồ:** giữ **Trước** vài giây cho mờ đi. Cần nhìn rõ cảnh báo tốc độ thì giữ **Sau** cho rõ lại. Không phải rời tay khỏi vô lăng, cũng không cần chạm màn hình.
3. **Đổi thao tác của phím:** trong phần cài đặt phím của Fermata có thể gán hành động "VML bubble: clearer / fainter" cho phím khác.

> Phím vô lăng và núm đều là lệnh gửi từ đầu máy xe qua Android Auto. Nếu xe của bạn gửi phím khác, kiểm tra trong cài đặt phím của Fermata.

---

## 11. Gặp sự cố?

| Hiện tượng | Cách xử lý |
|---|---|
| Nút Mod không hoạt động | Kiểm tra Licensed còn hạn / còn 7 ngày dùng thử |
| Mất dùng thử sau khi cài lại | Cấp lại quyền **Truy cập mọi tệp** và **Sửa cài đặt hệ thống** |
| Bong bóng không hiện | Cần root + LSPosed/Vector và Vietmap Live đã bật (hoặc Waze Mod) |
| Mic không nghe | Cấp quyền **Micro** |
| Xe không đọc câu xác nhận | *Dẫn đường và giọng nói > Âm thanh, giọng đọc*: đổi luồng âm thanh rồi bấm kiểm tra |
| Gợi ý địa chỉ xa, không gần bạn | Chờ điện thoại có vị trí (GPS/mạng), nên chọn địa điểm trong danh sách |
| Nhạc bị dừng bất thường | Cấp quyền **Thông báo**, tắt tối ưu pin cho app |
| Android Auto không thấy Fermata | Bật *Chế độ nhà phát triển* của Android Auto, cho phép nguồn không xác định |

---

## 12. Ghi công & giấy phép

- Fermata Media Player: **Andrey Pavlenko**, giấy phép **GPLv3**.
- Bản Mod: **TACOMPUTER-ClaudeAI**.
- Vietmap Live, Google Maps, Waze… thuộc về chủ sở hữu tương ứng.

*Mod by TACOMPUTER-ClaudeAI*
