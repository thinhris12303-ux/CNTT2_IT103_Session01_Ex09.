# BÀI TẬP THỰC HÀNH: THIẾT KẾ MÀN HÌNH ĐÁNH GIÁ (RATING & FEEDBACK)


## 1. Bảng phân tích 4 tình huống kiểm thử

| Tình huống | Dữ liệu đầu vào | Gửi được? | Giải thích chi tiết | 
| ----- | ----- | ----- | ----- | 
| **Tình huống A** | 5 sao, 0 lý do, 0 ký tự nhận xét (trong hạn 48h) | **Được** | Đã chọn số sao (5 sao > 3 sao nên không bắt buộc chọn lý do), ô nhận xét là tùy chọn và đơn vẫn nằm trong thời hạn 48 giờ. | 
| **Tình huống B** | 2 sao, chưa chọn lý do nào (trong hạn 48h) | **Không** | Chấm từ 1 đến 3 sao bắt buộc phải chọn ít nhất 1 lý do góp ý nên hệ thống chặn gửi và nhắc người dùng bổ sung lý do (Heuristic #5 & #9). | 
| **Tình huống C** | 3 sao, lý do "Món nguội", nhận xét 215 ký tự | **Không** | Dù đã chọn đủ lý do cho mức 3 sao, nội dung nhận xét đang dài **215 ký tự**, vượt quá giới hạn cho phép **15 ký tự** ($215 - 200 = 15$ ký tự). | 
| **Tình huống D** | Mở lại đơn hàng sau 49 giờ | **Không** | Đơn hàng đã quá thời hạn đánh giá quy định là 48 giờ kể từ lúc giao thành công ($49 > 48$ giờ) nên tính năng gửi đánh giá đã bị khóa. | 

## 2. Sơ đồ User Flow (6 ô quy trình + 2 hình thoi điều kiện = 8 khối)

*Hướng dẫn vẽ trên FigJam: Sử dụng phím `R` để tạo hình chữ nhật (đổi sang hình thoi ở thanh công cụ nổi) và phím `X` để kéo mũi tên nối tự dính, đảm bảo không có nhánh cụt.*

```
[1. Mở màn hình Đánh giá đơn hàng]
                 │
                 ▼
        < 2. Đã quá 48 giờ? >
         /                 \
     (Có)                 (Không)
       /                     \
      ▼                       ▼
[3a. Khóa đánh giá      [3b. Hiển thị form chấm sao
 & báo hết hạn 48h]      (1-5 sao) + nút "Bỏ qua"]
      │                       │               \
      │                       │           (Bấm Bỏ qua)
      │                       ▼                 \
      │            < 4. Từ 1-3 sao mà            │
      │             chưa chọn lý do? >           │
      │              /              \            │
      │          (Có)             (Không)        │
      │            /                  \          │
      │           ▼                    ▼         │
      │  [5a. Hiện lỗi nhắc   [5b. Gửi đánh giá  │
      │   chọn lý do / ≤200kt]  thành công]      │
      │           │                    │         │
      │     (Quay lại sửa)             │         │
      │     (lên bước 3b)              │         │
      ▼                                ▼         ▼
      └──────────────────► [6. Quay về Trang chủ] ◄┘

```

*(Lưu ý: Từ ô **5a. Hiện lỗi nhắc chọn lý do / ≤200kt**, kéo 1 mũi tên vòng ngược lại ô **3b** để người dùng sửa lỗi, đảm bảo luồng khép kín).*

## 3. Wireframe màn hình Đánh giá (Thang màu Đen - Trắng - Xám)

Khung điện thoại tỷ lệ `375 x 812` mô phỏng trạng thái người dùng chọn **2 sao** (kích hoạt cụm lý do và thông báo nhắc nhở):

```
+-------------------------------------------------------+
|  [<]          Đánh giá bữa ăn           [ Bỏ qua ]    | <-- Heuristic #3: Nút Bỏ qua luôn hiển thị
+-------------------------------------------------------+
|  Cơm Gà Xối Mỡ - Chi nhánh 1                          |
|  Đơn hàng #SF2026 • Giao lúc 12:30 hôm nay            |
|  ---------------------------------------------------  |
|  Chất lượng món ăn thế nào? (*)                       |
|                                                       |
|       [★]     [★]     [☆]     [☆]     [☆]             | <-- 2 sao tô đen (#111111), 3 sao viền xám
|                  "Chưa hài lòng"                      |
+-------------------------------------------------------+
|  Vui lòng chọn ít nhất 1 lý do góp ý: (42 ký tự)      | <-- Câu nhắc <= 60 ký tự (Heuristic #9)
|                                                       |
|  [ ✓ Món nguội ]   [ Giao chậm ]   [ Thiếu món ]      | <-- Tag đang chọn: nền đen chữ trắng
|  [ Đóng gói chưa tốt ]   [ Lý do khác ]               | <-- Tag chưa chọn: nền xám nhạt #F2F2F2
+-------------------------------------------------------+
|  Nhận xét thêm (Tùy chọn)                             |
|  +-------------------------------------------------+  |
|  | Cơm hơi nguội, mong quán giữ ấm kỹ hơn...       |  |
|  |                                                 |  |
|  |                                        45/200   |  | <-- Bộ đếm ký tự trực quan (Heuristic #5)
|  +-------------------------------------------------+  |
|  (!) Hệ thống tự chặn gửi nếu vượt quá 200 ký tự.     | <-- Heuristic #5: Phòng ngừa lỗi nhập liệu
+-------------------------------------------------------+
|                                                       |
|  +-------------------------------------------------+  |
|  |                 Gửi đánh giá                    |  | <-- Nút CTA đáy: Cao >= 48dp (343 x 52),
|  +-------------------------------------------------+  |     nền đen #111111, chữ trắng #FFFFFF
+-------------------------------------------------------+

```

### Đối chiếu 3 Nguyên tắc Heuristic (Nielsen)

* **Heuristic #3 (Quyền tự do và kiểm soát của người dùng):** Bố trí nút **`Bỏ qua`** ngay góc trên bên phải giúp khách thoát về Trang chủ bất cứ lúc nào mà không bị ép buộc đánh giá.

* **Heuristic #5 (Phòng ngừa lỗi):** Hiển thị bộ đếm ký tự **`0/200`** (hoặc `45/200`) theo thời gian thực ngay góc ô nhập liệu và chỉ kích hoạt nút **`Gửi đánh giá`** khi thỏa điều kiện số sao, lý do (nếu 1–3 sao) và độ dài $\le 200$ ký tự.

* **Heuristic #9 (Giúp người dùng nhận biết, chẩn đoán và khắc phục lỗi):** Dùng câu nhắc ngắn gọn, thân thiện **`Vui lòng chọn ít nhất 1 lý do góp ý:`** (độ dài **42 ký tự** $\le 60$ ký tự yêu cầu) thay vì báo mã lỗi kỹ thuật khô khan.

## 