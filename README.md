# CNTT03 - AIDD Session 05 - Ex02: Quy ước chung chung làm mất dữ liệu

## 1. Bảng đối chiếu `AGENTS.md` và hiện trạng trước sửa

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch (dữ liệu) | Dòng `id=1` biến mất khỏi bảng `bookings`; không có cột `cancelled_at`. `AGENTS.md` chỉ ghi mơ hồ *"Dữ liệu phải an toàn, không làm mất thông tin quan trọng."* | Không xóa dòng; chỉ ghi thời điểm ISO vào cột `cancelled_at` (`UPDATE ... SET cancelled_at = ?`). | [before-show-bookings.txt](evidence/before-show-bookings.txt) → [after-show-bookings.txt](evidence/after-show-bookings.txt) |
| 2 | API hủy lịch | Dùng `DELETE /api/bookings/:id`. `AGENTS.md` chỉ ghi *"API viết theo chuẩn REST, xử lý lỗi đầy đủ."* nên agent chọn `DELETE`. | Bắt buộc dùng `PATCH /api/bookings/:id/cancel` (200 `{ ok: true }`, 404 nếu không thấy/đã hủy). | Network: `DELETE /api/bookings/1` → `PATCH /api/bookings/1/cancel` (200 OK) |
| 3 | Danh sách & đặt lại khung giờ đã hủy | `AGENTS.md` không quy định hành vi sau khi soft-delete (`GET /api/bookings` và kiểm tra trùng giờ `POST /api/bookings` chưa lọc `cancelled_at IS NULL`). | Lịch đã hủy không hiện trong danh sách (`WHERE cancelled_at IS NULL`) và khung giờ đó đặt lại được (`POST /api/bookings` trả `201`). | [after-cancel-ui.png](evidence/after-cancel-ui.png), [after-rebook-ui.png](evidence/after-rebook-ui.png), [after-show-bookings.txt](evidence/after-show-bookings.txt) |
| 4 | Các dòng quy ước mơ hồ khác trong `AGENTS.md` | *"Giao diện đồng nhất, đẹp và dễ dùng."*, *"Code sạch, dễ bảo trì."* — không đo lường hay kiểm được. | Thay bằng tiêu chí cụ thể (layout thẻ, định dạng ngày/giờ, màu `#b3121b`, nút bo `8px`, `npm run build` không lỗi). | [app/AGENTS.md](app/AGENTS.md) |

## 2. Bằng chứng dữ liệu (`npm run show:bookings`)

### Trước sửa (sau khi hủy `id=1` — dòng bị xóa mất)
```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┤
│ 0       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │
│ 1       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┘
```

### Sau sửa (sau khi hủy `id=1` và đặt lại đúng khung giờ `Phòng Sen` `2026-12-14` `09:00–10:00`)
```text
┌─────────┬────┬─────────┬───────┬───────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title             │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼───────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'   │ '2026-12-14' │ '09:00'    │ '10:00'  │ '2026-12-11T08:17:01.317Z' │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách'  │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'       │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 1       │ 'Nam' │ 'Họp lại sau hủy' │ '2026-12-14' │ '09:00'    │ '10:00'  │ null                       │
└─────────┴────┴─────────┴───────┴───────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

## 3. Cấu trúc thư mục

- `app/` — Mã nguồn dự án đã sửa cùng `app/AGENTS.md` mới.
- `ai-log.md` — Nhật ký giao việc theo mẫu.
- `evidence/` — Ảnh chụp màn hình và đầu ra `show:bookings` trước và sau khi sửa.
