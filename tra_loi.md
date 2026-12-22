# P2. Đo hộp trên trang bảng giá phòng của nhà nghỉ

## 1 & 2. Bảng dự đoán và kết quả đo thực tế

*(Bề rộng khối cha `.page` là `90%` của `body`: ở khung nhìn 390 px là **`351px`**; ở khung nhìn 1280 px là **`1152px`**).*

| Khối | Dự đoán ở 390 px (tính đến viền / nội dung / cách trái) | Dự đoán ở 1280 px | Đo được | Đúng/Sai |
|---|---|---|---|---|
| `.room-b` | 351 / 315 / 0 | 1152 / 1116 / 0 | như dự đoán | Đúng |
| `.room-a` | 387 / 351 / 0 | 1188 / 1152 / 0 | *(tự đo)* | *(tự đánh giá)* |
| `.room-c` | 330.8 / 280.8 / 10.1 | 971.6 / 921.6 / 90.2 | *(tự đo)* | *(tự đánh giá)* |
| `.room-d` | 300 / 252 / 25.5 | 300 / 252 / 426 | *(tự đo)* | *(tự đánh giá)* |
| `.room-e` | 351 / 291 / 0 | 1152 / 1092 / 0 | *(tự đo)* | *(tự đánh giá)* |
| `.note-box` | 207.5 / 175.5 / 143.5 | 608 / 576 / 544 | *(tự đo)* | *(tự đánh giá)* |

### Chi tiết phép tính (mặc định `content-box`, `html` = 16px)
- **`.room-a` (`content-box`):**
  - `width: 100%` (vùng nội dung): `351px` (390) / `1152px` (1280).
  - Bề rộng tính đến viền: `+ padding (16×2) + border (2×2) = +36px` → **`387px`** (390) / **`1188px`** (1280).
  - Cách mép trái `.page`: **`0px`**.
- **`.room-c` (`content-box`):**
  - `width: 80%` (vùng nội dung): `0.8 × 351 = 280.8px` (390) / `0.8 × 1152 = 921.6px` (1280).
  - Bề rộng tính đến viền: `+ padding (24×2) + border (1×2) = +50px` → **`330.8px`** (390) / **`971.6px`** (1280).
  - Cách mép trái `.page` (`margin: 0 auto`): `(351 - 330.8) / 2 =` **`10.1px`** (390) / `(1152 - 971.6) / 2 =` **`90.2px`** (1280).
- **`.room-d` (`border-box`):**
  - Bề rộng tính đến viền cố định **`300px`** ở cả hai khung nhìn.
  - Vùng nội dung: `300 - padding (20×2) - border (4×2) = 300 - 48 =` **`252px`**.
  - Cách mép trái `.page` (`margin: 0 auto`): `(351 - 300) / 2 =` **`25.5px`** (390) / `(1152 - 300) / 2 =` **`426px`** (1280).
- **`.room-e` (không đặt `width`, thiếu kiểu nét viền nên `border-width = 0`):**
  - Bề rộng tính đến viền bằng kín `.page`: **`351px`** (390) / **`1152px`** (1280).
  - Vùng nội dung: trừ `padding (30×2) = 60px` → **`291px`** (390) / **`1092px`** (1280).
  - Cách mép trái `.page`: **`0px`**.
- **`.note-box` (`content-box`, `1rem = 16px`):**
  - `width: 50%` (vùng nội dung): `0.5 × 351 = 175.5px` (390) / `0.5 × 1152 = 576px` (1280).
  - Bề rộng tính đến viền: `+ padding (16×2) = +32px` → **`207.5px`** (390) / **`608px`** (1280).
  - Cách mép trái `.page` (`margin-left: auto`): `351 - 207.5 =` **`143.5px`** (390) / `1152 - 608 =` **`544px`** (1280).

---

## 3. Khối làm tràn ngang ở 390 px & lỗi viền của `.room-e`
- **Khối làm trang cuộn ngang ở 390 px:** **`.room-a`** (khối "Phòng đơn").
  - **Vị trí mép phải của khối:** `.page` rộng `351px` và căn giữa (`margin: 0 auto`), nên mép trái `.page` cách mép trái màn hình `(390 - 351) / 2 = 19