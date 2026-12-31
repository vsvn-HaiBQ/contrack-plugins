---
name: redmine-access
description: Kiểm tra kết nối, tài khoản, vai trò và quyền truy cập Redmine VN hoặc JP mà không thử ghi.
---

Theo hệ thống, URL hoặc mã ticket theo quy ước trong [redmine-read](../redmine-read/SKILL.md). Nếu không chỉ định, kiểm tra VN và JP độc lập. Lỗi một bên không cản trở kiểm tra bên còn lại. Chỉ dùng công cụ đọc của MCP `redmine-mcp`.

1. **Kết nối và khóa** — Gọi `get_issue_metadata` với `project`. Lỗi `Set X-Redmine-VN-API-Key in your MCP client headers` (hoặc tương tự cho JP) nghĩa là cấu hình MCP client chưa gửi header khóa của hệ thống đó. Báo người dùng bổ sung header, không yêu cầu dán khóa vào chat. Nếu thành công, báo đọc được tracker, độ ưu tiên và trạng thái.
2. **Tài khoản** — Trên VN, gọi `list_issues` với `project:"vn"`, `assigned_to_id:"me"`, `status:"*"`, `limit:1` để xác nhận khóa gắn với một người dùng và báo có ticket được giao hay không. Trên JP dừng ở bước 1 nếu không có ticket cụ thể.
3. **Ticket cụ thể** — Gọi `get_issue` với `project`, `issue_id`. Gọi thêm `get_issue_metadata` với `issue_id` để xem `allowed_statuses`. Giá trị null nghĩa là Redmine không cung cấp, không có nghĩa là không có quyền.
4. **Đọc danh sách** — Nếu không có mã, trên VN gọi `list_issues` với `project:"vn"`, `status:"*"`, `limit:1`, báo tổng số nếu kết quả có và ticket đầu tiên nếu có.

MCP `redmine-mcp` không trả vai trò hay danh sách quyền. Báo rõ các mục này chưa xác định thay vì suy đoán. Báo riêng kết nối, tài khoản, ticket đọc được, các trường đọc được và lỗi từng bước. Không in nội dung ticket, khóa hoặc dữ liệu nhạy cảm. Quyền ghi còn phụ thuộc workflow và ticket. Không thử ghi hoặc suy ra quyền đóng ticket từ quyền đọc.
