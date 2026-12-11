# Đối chiếu AGENTS.md cũ với quy tắc nghiệp vụ

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch | Dòng biến mất khỏi bảng (`DELETE FROM bookings`) | Còn dòng, có `cancelled_at` | evidence/01-truoc-show-bookings.txt → 02-sau-kiem-ba-quy-tac.txt |
| 2 | API hủy | `DELETE /api/bookings/:id` | `PATCH /api/bookings/:id/cancel` | 01-truoc… (DELETE trả 200) → 02-sau… (PATCH 200, DELETE 404) |
| 3 | Lịch đã hủy trong danh sách | Không có khái niệm đã hủy | Không hiện trong `GET /api/bookings` | 02-sau… mục 3a; 04-sau-ui-da-huy-khong-hien.png |
| 4 | Đặt lại khung giờ đã hủy | Không kiểm được (dòng bị xóa nên tình cờ đặt được) | Đặt lại được (201), lịch còn hiệu lực vẫn 409 | 02-sau… mục 3b |
| 5 | AGENTS.md: "không làm mất thông tin quan trọng" | Mơ hồ: agent hiểu "xóa dòng" là an toàn | Cấm DELETE; hủy = ghi `cancelled_at` | AGENTS.md mục Dữ liệu |
| 6 | AGENTS.md: "REST chuẩn, xử lý lỗi đầy đủ" | Không nói route, mã lỗi | Ghi rõ route PATCH và mã 200/400/404/409 | AGENTS.md mục API |
| 7 | AGENTS.md: "Giao diện đẹp, đồng nhất" | Không kiểm được | Màu #b3121b, bo 8px, thẻ, xác nhận trên thẻ | AGENTS.md mục Giao diện |
| 8 | AGENTS.md: "Code sạch" | Không kiểm được; thiếu quy định migration cho `data.db` có sẵn | Migration `ADD COLUMN` nếu thiếu; mỗi thay đổi kèm lệnh kiểm | AGENTS.md mục Dữ liệu, Mã nguồn |

Kết quả kiểm sau sửa (DB cũ không có cột `cancelled_at` vẫn được migrate tự động): xem `evidence/`.
