---
name: redmine-analyze
description: Phân tích yêu cầu, điều tra nguyên nhân, đánh giá ảnh hưởng hoặc trả lời “ticket này cần làm gì?” cho ticket VN hoặc JP.
---

# Điều tra và phân tích yêu cầu

Nếu người dùng chỉ cung cấp nội dung, phân tích phần đó và ghi rõ giới hạn nguồn.

1. Đọc ticket và ghép cặp theo [redmine-read](../redmine-read/SKILL.md) qua MCP `redmine-mcp`. Từ JP dùng `find_vn_by_jp`. Từ VN lấy mã JP từ Subject. Khi cặp đã rõ, đọc cả hai bên bằng `get_issue`, gồm lịch sử. Tệp đính kèm không tải được qua MCP, nêu tệp cần xem nếu ảnh hưởng đến kết luận. Dùng lại dữ liệu đã xác minh trong lượt này.
2. Luôn tìm tiền lệ trên VN bằng `search_issues` với `project:"vn"` theo [redmine-search](../redmine-search/SKILL.md), kể cả khi chưa xác định được cặp. Nếu thiếu nguồn, vẫn phân tích phần đã đọc và nêu giới hạn.
3. Xác định ai đề xuất, ai xác nhận và thời điểm. Bình luận mới nhất chưa chắc là quyết định. Dẫn cả hai nguồn nếu còn mâu thuẫn. Đưa giả thuyết và kết luận nội bộ VN vào phần phân tích.
4. Mở đầu bằng mã có link, tiêu đề, trạng thái và người phụ trách. Dùng hai phần sau, bỏ mục con không cần thiết.

## Yêu cầu gốc

Dịch trung thực yêu cầu sang tiếng Việt. Giữ tên màn hình, nhãn tiếng Nhật cần đối chiếu, thuật ngữ, giá trị, điều kiện, ngoại lệ và phủ định. Ghi rõ thay đổi đã xác nhận, nội dung nào bị thay thế và nguồn từng ý quan trọng (ticket, comment hoặc tệp kèm trang/sheet). Không thêm giải pháp hay tiêu chí tự suy ra.

## Phân tích và khuyến nghị

Khi hỏi “ticket cần làm gì?”, trình bày theo thứ tự dưới đây. Với câu hỏi hẹp, chỉ áp dụng phần liên quan.

### Hiện tại và mong muốn

| Tình huống và điều kiện | Hiện tại và nguồn | Mong muốn theo JP | Điểm cần xử lý |
|---|---|---|---|

Mỗi dòng ứng với một tình huống làm thay đổi kết quả. Ưu tiên chênh lệch ảnh hưởng người dùng. Nếu chỉ biết hiện tượng được báo, ghi “Theo báo cáo” và dẫn nguồn. Nếu chưa rõ một phía, ghi “Chưa xác định” và nêu cần kiểm tra gì. Không suy ra hành vi hiện tại từ yêu cầu mới hoặc ngược lại.

### Việc cần làm và ví dụ kiểm tra

- Gắn mỗi việc với tình huống trong bảng. Nêu hành vi cần sửa, phần cần giữ nguyên nếu đã xác nhận và phạm vi ảnh hưởng dự kiến. Nếu chỉ cần điều tra, chỉ rõ điều phải kiểm chứng trước khi đề xuất sửa. Không khẳng định về source khi chưa kiểm tra.
- Đưa ví dụ kiểm tra cụ thể theo dạng **Dữ liệu hoặc trạng thái ban đầu → Thao tác → Kết quả mong đợi**. Ưu tiên trường hợp dễ hiểu sai, ngoại lệ và giá trị ngay dưới, đúng, ngay trên ngưỡng khi phù hợp. Đánh dấu dữ liệu minh họa, không biến giả định thành tiêu chí của JP. Nếu thiếu căn cứ cho kết quả, ghi rõ điểm cần xác minh.
- Nêu ngắn gọn tiền lệ VN đã xác minh kèm link, điểm giống và khác ảnh hưởng đến cách xử lý. Nếu không có kết quả phù hợp, nêu từ khóa và phạm vi đã tra. Không đưa tiền lệ vào yêu cầu gốc.

### Điểm cần xác nhận

Chỉ hiện khi có vướng mắc thực tế làm thay đổi cách xử lý hoặc kiểm chứng. Nêu điều đã chốt kèm nguồn, phần chưa rõ, hệ quả của từng cách hiểu và câu hỏi cụ thể. Không đặt câu hỏi giả định ngoài phạm vi ticket. Tách khuyến nghị khỏi quyết định của khách hàng.
