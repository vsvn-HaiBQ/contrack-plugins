# Contrack

Plugin VS Code/Copilot và Codex để đọc, tìm, đối chiếu và phân tích ticket Redmine VN (ct_contrack) và JP (w-scms).

- Agent `redmine`: quy tắc chung (phạm vi VN/JP, cách chọn skill, mẫu trả lời, giới hạn thao tác).
- Skill: `redmine-read`, `redmine-search`, `redmine-compare`, `redmine-analyze`, `redmine-access`.

## Kết nối Redmine

Plugin đã khai báo kết nối `redmine-mcp` từ xa. Không cần cài server trên máy hoặc thêm MCP thủ công. Nếu đã khai báo `redmine-mcp` trong cấu hình riêng của client, hãy tắt mục đó để kiểm tra kết nối do plugin cung cấp.

1. Kết nối mạng nội bộ hoặc VPN công ty. Kết nối HTTP không mã hóa API key; chỉ dùng trên mạng nội bộ được phép.
2. Trong Windows, mở **Edit environment variables for your account** và thêm biến người dùng tương ứng với hệ thống bạn dùng: `REDMINE_VN_API_KEY` hoặc `REDMINE_JP_API_KEY`. Lấy khóa từ **My account → API access key** trên Redmine tương ứng. Không lưu khóa trong repo hoặc gửi qua chat.
3. Thoát hẳn rồi mở lại VS Code, Codex hoặc terminal để nhận biến mới. Nếu chạy phiên từ xa, đặt biến trên máy chạy phiên đó.
4. Thử skill `redmine-access` cho VN hoặc JP. Nếu thiếu khóa, kiểm tra biến của đúng hệ thống.

## Cài đặt

Xem [cài đặt nhanh và bật cập nhật tự động](../README.md).

Gỡ: `copilot plugin uninstall contrack@contrack`.
