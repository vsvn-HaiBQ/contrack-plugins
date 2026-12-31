---
name: redmine-search
description: Tìm theo nội dung, lỗi tương tự và tiền lệ trên VN, kể cả ticket đóng. Tra mã đối ứng hay chỉ lọc danh sách dùng redmine-read.
---

# Tìm nội dung Redmine VN

Chỉ tìm trong ct_contrack qua MCP `redmine-mcp`. Khi có từ khóa, tìm trực tiếp. Khi tìm tiền lệ của một ticket, dùng [redmine-read](../redmine-read/SKILL.md) để lấy từ khóa và xác định cặp VN nếu đầu vào là JP. Dùng lại dữ liệu đã xác minh trong lượt này. Nếu chưa rõ cặp, vẫn tra theo nội dung đã biết.

## Tìm và xác minh

1. Gọi `search_issues` với `project:"vn"` và `query` là một từ hoặc cụm từ, không kèm dấu nháy kép. Có thể đặt `parent_id` để giới hạn trong một ticket cha. Ưu tiên tên màn hình, thông báo lỗi, API hoặc thuật ngữ Việt/Nhật đặc trưng. Không tìm với `project:"jp"`.
2. Công cụ chỉ tìm trong tiêu đề và mô tả, kể cả ticket đóng. Không tìm trong bình luận hay tệp. Khi nội dung cần tìm thường chỉ có trong bình luận, thử thêm từ khóa có khả năng nằm ở tiêu đề hoặc mô tả, và nêu rõ giới hạn này khi báo kết quả.
3. Thử vài từ khóa đồng nghĩa hoặc khác ngôn ngữ khi kết quả ít. Nếu số kết quả có vẻ bị giới hạn, thu hẹp từ khóa và nêu rằng có thể còn kết quả chưa xem.
4. Loại mã VN trùng giữa các từ khóa. Khi tìm tiền lệ, loại cả ticket VN đang điều tra. Đọc `get_issue` với `project:"vn"` để kiểm tra ngữ cảnh, kể cả bình luận, trước khi dẫn link. Chỉ đếm ticket đã xác minh.

## Trả kết quả

Khi tìm tiền lệ, ưu tiên ticket trùng điều kiện phát sinh và hành vi. Với mỗi kết quả đã xác minh, nêu điểm giống, kết luận đã có và khác biệt giới hạn khả năng áp dụng. Nếu chỉ giống tên màn hình hoặc chưa rõ cách xử lý, nói rõ. Trạng thái đóng không chứng minh nguyên nhân hay cách sửa.

Trả lời bằng tiếng Việt. Với tìm kiếm độc lập, ưu tiên kết quả sát nhất, ghi link VN, Subject, trạng thái, vị trí khớp và trích đoạn ngắn. Khi điều tra, đưa nhận định vào phần Phân tích và khuyến nghị. Phân biệt tiền lệ với yêu cầu hiện tại. Không tiết lộ ghi chú nội bộ cho JP.

Nếu chưa thấy kết quả phù hợp, báo từ khóa và phạm vi đã kiểm tra (tiêu đề và mô tả VN). Không kết luận không tồn tại ticket liên quan hoặc chuyển sang tìm trên JP.
