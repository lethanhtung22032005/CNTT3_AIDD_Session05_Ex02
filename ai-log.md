# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hủy một lịch rồi xem dữ liệu bằng `npm run show:bookings`; đọc AGENTS.md và chỉ ra dòng không kiểm được hoặc còn thiếu. | Thấy `DELETE` xóa hẳn dòng; AGENTS.md cũ chỉ có 4 câu chung chung. | Chạy DELETE rồi show:bookings (evidence/01-truoc-show-bookings.txt). |
| 2 | Viết lại AGENTS.md thành quy ước kiểm được (dữ liệu, API, giao diện, mã nguồn), mỗi dòng có cách kiểm. | AGENTS.md mới ở ex02/app/AGENTS.md. | Đọc lại từng dòng: có lệnh hoặc kết quả cụ thể để kiểm. |
| 3 | Sửa chức năng hủy lịch. (Không nhắc lại quy tắc; agent chỉ đọc AGENTS.md.) | Thêm cột `cancelled_at` + migration, `PATCH /api/bookings/:id/cancel`, lọc lịch đã hủy ở GET, kiểm trùng bỏ qua lịch đã hủy, frontend gọi PATCH. | Chạy curl + show:bookings + bấm thử trên web (evidence/02, 04, 05). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Với AGENTS.md cũ, agent dựng hủy bằng `DELETE` và xóa dòng, vì "dữ liệu an toàn" không nói rõ. Khi sửa, nguy cơ kế tiếp là quên migration: `data.db` đã có sẵn không có cột `cancelled_at`.
- Phát hiện bằng cách nào: show:bookings sau khi hủy thấy dòng mất. Với migration, thử trên DB tạo bằng schema cũ.
- Đã xử lý và kiểm lại ra sao: Thêm `ALTER TABLE ... ADD COLUMN` có điều kiện và ghi thành quy ước trong AGENTS.md. Kiểm đủ ba quy tắc: còn dòng có `cancelled_at`; PATCH 200, PATCH lại/DELETE 404; lịch đã hủy không hiện trong danh sách; đặt lại đúng khung giờ được 201, trùng lịch còn hiệu lực 409.

Ghi chú trung thực: bước 3 chạy trong cùng phiên với bước 2 chứ không phải hội thoại mới hoàn toàn; chỉ AGENTS.md được dùng làm nguồn quy tắc. Tiêu đề lịch "Đặt lại" trong file kiểm bị lỗi hiển thị do curl trên Windows (lỗi mã hóa console), không phải lỗi ứng dụng.
