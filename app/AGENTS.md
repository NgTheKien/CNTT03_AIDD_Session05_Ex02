# Quy ước dự án

## 1. Dữ liệu & Hủy lịch (Soft Delete)
- Bảng `bookings` trong SQLite (`server/db.js`) phải có cột `cancelled_at TEXT` (mặc định `NULL`). Nếu tệp `server/data.db` đã tồn tại từ trước mà chưa có cột `cancelled_at`, phải tự động bổ sung bằng `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` khi khởi động server.
- Khi hủy lịch, **tuyệt đối không xóa dòng dữ liệu** (`DELETE FROM bookings`). Thay vào đó, chỉ ghi thời điểm hủy theo chuẩn ISO-8601 (`new Date().toISOString()`) vào cột `cancelled_at` cho bản ghi có `id = ? AND cancelled_at IS NULL`.
- Cách kiểm tra: chạy `npm run show:bookings` sau khi hủy — dòng dữ liệu vẫn còn trong bảng và có giá trị thời gian trong cột `cancelled_at`.

## 2. API hủy lịch
- Endpoint hủy lịch bắt buộc là `PATCH /api/bookings/:id/cancel` (không dùng `DELETE /api/bookings/:id`).
  - Hủy thành công (`changes > 0`): trả về HTTP `200` với `{ "ok": true }`.
  - Không tìm thấy hoặc lịch đã bị hủy trước đó (`changes === 0`): trả về HTTP `404` với `{ "error": "Không tìm thấy" }`.
- Frontend (`src/MyBookings.jsx`) phải gọi `PATCH /api/bookings/${id}/cancel` khi người dùng bấm xác nhận hủy.

## 3. Hiển thị danh sách & Đặt lại khung giờ đã hủy
- `GET /api/bookings` (cả khi có và không có tham số `?owner=...`) chỉ trả về các lịch chưa hủy (`WHERE b.cancelled_at IS NULL`), sắp xếp theo `b.date ASC, b.start_time ASC`.
- `POST /api/bookings` khi kiểm tra trùng giờ (`clash`) chỉ kiểm tra trên các lịch chưa hủy (`AND cancelled_at IS NULL`), để khung giờ của lịch đã hủy có thể được đặt lại bình thường.

## 4. Giao diện & Kiểm tra trước khi xong
- Giữ nguyên quy ước giao diện hiện có của ứng dụng: danh sách dạng thẻ, ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`, màu chính `#b3121b`, nút bo góc `8px`, xác nhận hủy ngay trên thẻ bằng nút `"Chắc chắn hủy"` (không dùng `confirm()`), trạng thái trống có lời nhắn và nút `"Đặt phòng"`.
- Sau khi sửa code, chạy `npm run build` phải thành công không có lỗi.
