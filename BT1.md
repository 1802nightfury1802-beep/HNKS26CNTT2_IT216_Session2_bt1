# BÁO CÁO THIẾT KẾ BẢNG MÀU SÁNG VÀ TỐI (MÀN HÌNH CHỜ TÀI XẾ)

## Bước 1: Bảng màu & Kiểm tra tương phản (WCAG AA ≥ 4.5:1)

### 1. Chế độ Sáng (Light Mode)
* **Nền tổng thể:** `#F8FAFC` | **Nền bản đồ:** `#E2E8F0` | **Nền thẻ:** `#FFFFFF`

| STT | Thành phần | Màu chữ | Màu nền | Tỷ lệ tương phản | Trạng thái |
| :---: | :--- | :---: | :---: | :---: | :---: |
| 1 | **Chữ chính trên thẻ** *(Tên tài xế, thời gian)* | `#0F172A` | `#FFFFFF` | **17.9 : 1** | Đạt ($\ge 4.5:1$) |
| 2 | **Huy hiệu Mưa x1.2** | `#9A3412` | `#FFEDD5` | **7.6 : 1** | Đạt ($\ge 4.5:1$) |
| 3 | **Nút Gọi tài xế** *(Điểm nhấn 10%)* | `#FFFFFF` | `#2563EB` | **5.17 : 1** | Đạt ($\ge 4.5:1$) |
| 4 | **Nút Hủy chuyến** *(Cảnh báo)* | `#B91C1C` | `#FEE2E2` | **5.25 : 1** | Đạt ($\ge 4.5:1$) |

> *Ghi chú bổ sung: Chữ phụ như biển số và khoảng cách sử dụng mã màu `#475569` trên nền `#FFFFFF`, đạt tỷ lệ tương phản **7.58 : 1**.*

---

### 2. Chế độ Tối (Dark Mode)
* **Nền tổng thể:** `#0F172A` | **Nền bản đồ:** `#1E293B` | **Nền thẻ:** `#1E293B` *(Viền thẻ `#64748B`)*

| STT | Thành phần | Màu chữ | Màu nền | Tỷ lệ tương phản | Trạng thái |
| :---: | :--- | :---: | :---: | :---: | :---: |
| 1 | **Chữ chính trên thẻ** *(Tên tài xế, thời gian)* | `#F8FAFC` | `#1E293B` | **13.7 : 1** | Đạt ($\ge 4.5:1$) |
| 2 | **Huy hiệu Mưa x1.2** | `#FED7AA` | `#7C2D12` | **6.8 : 1** | Đạt ($\ge 4.5:1$) |
| 3 | **Nút Gọi tài xế** *(Điểm nhấn 10%)* | `#FFFFFF` | `#2563EB` | **5.17 : 1** | Đạt ($\ge 4.5:1$) |
| 4 | **Nút Hủy chuyến** *(Cảnh báo)* | `#FECACA` | `#7F1D1D` | **6.4 : 1** | Đạt ($\ge 4.5:1$) |

> *Ghi chú bổ sung: Chữ phụ sử dụng mã màu `#CBD5E1` trên nền `#1E293B` đạt **10.1 : 1**. Viền thẻ sử dụng `#64748B` trên nền `#1E293B` đạt **3.1 : 1** (đạt chuẩn viền UI $\ge 3:1$).*

---

## Bước 3: Kiểm tra quy tắc 60 - 30 - 10

* **Chế độ Sáng:** **60%** nền tổng thể và khu vực bản đồ (`#F8FAFC` / `#E2E8F0`) — **30%** thẻ thông tin tài xế màu trắng (`#FFFFFF`) kèm huy hiệu cam nhạt (`#FFEDD5`) và nút hủy đỏ nhạt (`#FEE2E2`) — **10%** nút Gọi tài xế màu xanh dương thương hiệu (`#2563EB`).
* **Chế độ Tối:** **60%** nền tối tổng thể và khu vực bản đồ (`#0F172A` / `#1E293B`) — **30%** thẻ thông tin tài xế (`#1E293B` tách lớp bằng viền `#64748B`) cùng các cụm huy hiệu/cảnh báo trầm (`#7C2D12`, `#7F1D1D`) — **10%** nút Gọi tài xế màu xanh dương thương hiệu (`#2563EB`).

---

## Bước 4: Áp dụng thực tế (Màn hình Trình phát nhạc - Spotify)

### Bảng màu ứng dụng Spotify (Now Playing)

* **Chế độ Sáng (Light Mode):**
  1. **Tên bài hát:** `#121212` trên nền `#FFFFFF` $\rightarrow$ **18.7 : 1** (Đạt)
  2. **Tên nghệ sĩ:** `#535353` trên nền `#FFFFFF` $\rightarrow$ **7.7 : 1** (Đạt)
  3. **Nút Phát nhạc (Play):** `#FFFFFF` trên nền xanh lá `#15803D` *(tinh chỉnh từ xanh gốc để đạt chuẩn AA)* $\rightarrow$ **5.1 : 1** (Đạt)

* **Chế độ Tối (Dark Mode):**
  1. **Tên bài hát:** `#FFFFFF` trên nền `#121212` $\rightarrow$ **18.7 : 1** (Đạt)
  2. **Tên nghệ sĩ:** `#B3B3B3` trên nền `#121212` $\rightarrow$ **9.0 : 1** (Đạt)
  3. **Nút Phát nhạc (Play):** `#000000` trên nền xanh lá `#1DB954` $\rightarrow$ **8.6 : 1** (Đạt)

### Mình đã áp dụng ở đâu:
* Mình áp dụng cho màn hình **Trình phát nhạc (Now Playing)** của ứng dụng **Spotify**, nơi người dùng vừa quan sát ảnh bìa vừa thao tác nhanh nút Play/Pause.
* Ở chế độ sáng ngoài trời, mình đẩy màu xanh nút Play sang sắc độ đậm hơn (`#15803D`) để chữ trắng đạt chuẩn **5.1:1**, còn chế độ tối ban đêm giữ màu xanh đặc trưng (`#1DB954`) kết hợp chữ đen (`#000000`) giúp dịu mắt và đạt độ tương phản **8.6:1**.