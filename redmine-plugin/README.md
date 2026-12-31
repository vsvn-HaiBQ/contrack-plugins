# redmine-contrack

Plugin Copilot CLI để đọc, tìm, đối chiếu và phân tích ticket Redmine VN (ct_contrack) và JP (w-scms).

- Agent `redmine`: quy tắc chung (phạm vi VN/JP, cách chọn skill, mẫu trả lời, giới hạn thao tác).
- Skill: `redmine-read`, `redmine-search`, `redmine-compare`, `redmine-analyze`, `redmine-access`.

## Yêu cầu

Cần MCP server `redmine-mcp` (HTTP) trong cấu hình global, có header `X-Redmine-VN-API-Key` và header khóa JP tương ứng. Plugin không chứa khóa hay cấu hình MCP.

## Cài đặt

Xem [cài đặt nhanh và bật cập nhật tự động](../README.md).

Gỡ: `copilot plugin uninstall redmine-contrack@contrack`.
