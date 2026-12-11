# Quy ước dự án (kiểm được)

## Dữ liệu
- Không bao giờ `DELETE` dòng trong bảng `bookings`. "Hủy" nghĩa là ghi thời điểm vào cột `cancelled_at` (ISO 8601, UTC); dòng còn nguyên.
- Đổi cấu trúc bảng phải có migration an toàn cho `data.db` đã có (`ALTER TABLE ... ADD COLUMN` nếu cột chưa tồn tại), không yêu cầu xóa `data.db`.
- Kiểm: sau khi hủy, `npm run show:bookings` vẫn thấy dòng đó và cột `cancelled_at` có giá trị.

## API
- Hủy lịch: `PATCH /api/bookings/:id/cancel`. Không có route `DELETE` cho bookings.
- Mã trả về: 200 thành công, 400 dữ liệu sai, 404 không tìm thấy hoặc đã hủy rồi, 409 trùng giờ. Lỗi trả JSON `{error: "<tiếng Việt>"}`.
- `GET /api/bookings` chỉ trả lịch chưa hủy (`cancelled_at IS NULL`).
- Kiểm trùng giờ khi đặt chỉ tính lịch chưa hủy: khung giờ của lịch đã hủy đặt lại được.

## Giao diện
- Chữ giao diện tiếng Việt. Hủy lịch xác nhận ngay trên thẻ bằng nút "Chắc chắn hủy", không dùng `confirm()`.
- Màu chính #b3121b, nút bo góc 8px. Danh sách dạng thẻ, không dùng bảng.
- Lịch đã hủy không hiện trong danh sách của người dùng.

## Mã nguồn
- Mỗi thay đổi hành vi phải kèm cách kiểm bằng lệnh cụ thể (curl hoặc `npm run show:bookings`).
- Không thêm thư viện mới khi chưa cần.
