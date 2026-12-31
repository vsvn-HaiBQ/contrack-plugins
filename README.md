# Contrack Marketplace

Marketplace riêng cho Copilot CLI và Codex. [Redmine Contrack](./redmine-plugin/README.md) cung cấp agent `redmine` và 5 skill. Không kèm server, cấu hình MCP hay API key.

## Cài đặt nhanh

Cần quyền đọc `vsvn-HaiBQ/contrack-plugins`, Git, Copilot CLI đã đăng nhập và `redmine-mcp` đã cấu hình. Nếu đang dùng bản local, gỡ bản đó bằng `copilot plugin uninstall redmine-contrack` để tránh trùng.

Dán hai lệnh sau vào terminal một lần. Không cần clone repo hay tải file.

```powershell
copilot plugin marketplace add vsvn-HaiBQ/contrack-plugins
copilot plugin install redmine-contrack@contrack
```

Mở phiên `copilot` mới, chọn agent `redmine` bằng `/agent` và thử: **Kiểm tra quyền truy cập Redmine VN**.

## Cập nhật tự động (tùy chọn)

Trong `~\.copilot\settings.json` (hoặc `settings.json` tại `COPILOT_HOME`), tìm `extraKnownMarketplaces` → `contrack`. Thêm dòng `"autoUpdate": true,` ngay trước `"source"`. Giữ nguyên các mục khác. Không cần sửa cấu hình MCP.

Copilot CLI kiểm tra cập nhật khi mở phiên tương tác hoặc `-p` trong thư mục tin cậy, trừ khi bị tắt toàn cục hoặc bởi chính sách. Không áp dụng cho SDK/server. Cập nhật thủ công: `copilot plugin update redmine-contrack@contrack`.

## Phát hành

Chỉ dùng repo **private** vì plugin có URL nội bộ. Lần đầu tạo repo GitHub trống `vsvn-HaiBQ/contrack-plugins`, xác nhận Private và kiểm tra `git remote -v`, sau đó:

```powershell
git push --atomic -u origin main v1.0.1
```

Các lần sau, sửa plugin trong repo này. Tăng cùng phiên bản SemVer ở [plugin Copilot](./redmine-plugin/plugin.json), [marketplace Copilot](./.github/plugin/marketplace.json) và [plugin Codex](./redmine-plugin/.codex-plugin/plugin.json): PATCH cho sửa lỗi, MINOR cho tính năng tương thích, MAJOR cho thay đổi không tương thích. Marketplace Codex được khai báo tại [.agents/plugins/marketplace.json](./.agents/plugins/marketplace.json). Kiểm thử, commit, tạo tag `vX.Y.Z` và push cùng `main`. Marketplace theo nhánh mặc định, không đợi tag. Chỉ cấp quyền đọc cho thành viên cần sử dụng.
