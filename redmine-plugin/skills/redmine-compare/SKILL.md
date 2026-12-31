---
name: redmine-compare
description: Khi chỉ gửi mã VN hoặc URL ticket VN, đối chiếu đầy đủ với JP. Cũng dùng để kiểm tra bản dịch VN–JP, mâu thuẫn hoặc hỏi VN đã cập nhật đủ chưa.
---

# Đối chiếu yêu cầu VN và JP

Chỉ đối chiếu nội dung. Không tự cập nhật, đăng bình luận, đọc source hay kiểm tra tiến độ.

## Xác định cặp ticket

- Dùng [redmine-read](../redmine-read/SKILL.md) để đọc và ghép cặp qua MCP `redmine-mcp` (`get_issue`, `find_vn_by_jp`). Mã hoặc URL VN đứng riêng bắt đầu từ Subject của VN. Không tìm kiếm trên JP.
- Nếu người dùng chỉ định cả hai, so sánh đúng cặp và nêu rõ khi Subject không xác nhận hoặc trỏ tới mã khác. Nếu thiếu mã hoặc nhiều ứng viên hợp lý, dẫn link và Subject các ứng viên, hỏi mã đối ứng trước khi kết luận.
- Nếu chỉ đọc được một bên, nêu nguồn bị thiếu và phần có thể xác minh. Không kết luận bên kia thiếu yêu cầu. Có thể sử dụng nội dung do người dùng cung cấp, ghi rõ giới hạn phiên bản.

## Đối chiếu

Chỉ khi có thêm yêu cầu điều tra hoặc phân tích, dùng [redmine-analyze](../redmine-analyze/SKILL.md) với cặp và dữ liệu đã xác minh. Đưa tiền lệ VN vào phần phân tích riêng. Không ghép cặp theo từ khóa.

1. Đọc mô tả, trường liên quan, nhật ký thay đổi, bình luận và tệp đặc tả liên quan của cả hai bên. Ghi lại nguồn từng ý. Phân biệt yêu cầu đã xác nhận, đề xuất, câu hỏi chưa chốt và nội dung đã bị thay thế. Không dùng thời điểm cập nhật ticket hoặc bình luận mới nhất làm bằng chứng duy nhất.
2. Lấy yêu cầu khách hàng đã xác nhận trên JP làm mốc. Tách từng hành vi, đối tượng, điều kiện, ngoại lệ, phủ định, giá trị biên, đơn vị, nhãn màn hình và thông báo lỗi. Dịch sát nghĩa sang tiếng Việt, giữ cụm tiếng Nhật quyết định cách hiểu khi cần. So sánh ý nghĩa dù diễn đạt khác nhau.
3. Với từng yêu cầu JP, tìm bằng chứng trong mô tả, bình luận và tài liệu VN. Phân biệt giả thuyết, kết quả điều tra, quyết định nội bộ và câu hỏi còn mở. Nếu trao đổi đã sửa kết luận trong mô tả, nêu rõ cả hai vị trí. Giữ riêng phát hiện chỉ có trên VN.
   - **Đã làm rõ** khi kết quả hoặc quyết định VN phù hợp với yêu cầu, kể cả khi diễn đạt khác.
   - **Còn mở** khi mới có giả thuyết, câu hỏi hoặc chỉ giải quyết một phần. Chỉ rõ phần còn lại.
   - **Mâu thuẫn** hoặc **Đã lỗi thời** khi có bằng chứng kết luận VN trái với JP hoặc dựa trên yêu cầu đã bị thay thế.
   - **Chưa thấy đề cập** khi đã rà soát nhưng chưa tìm thấy trao đổi tương ứng. Nếu thiếu nguồn cần thiết, ghi **Chưa đủ căn cứ**. Không mặc định mọi yêu cầu đều cần điều tra riêng trên VN.
4. Khi JP thay đổi, nêu cũ → mới và nguồn xác nhận. Kiểm tra kết luận VN có còn phù hợp với điều kiện mới hay không. Không suy ra đã triển khai từ việc đã trao đổi. Thiếu lịch sử, tệp hoặc nguồn quyết định thì ghi rõ giới hạn.
5. Nếu được yêu cầu kiểm tra bản dịch, đối chiếu hai chiều phần văn bản cần dịch. Tách ý khớp, thiếu, khác nghĩa, bổ sung hoặc chưa đủ căn cứ. Không tính ghi chú kỹ thuật nội bộ là lỗi dịch.

## Kết quả

Khi chỉ gửi mã hoặc URL VN, hoặc hỏi VN đã cập nhật đủ chưa, ghi gọn link, Subject hai ticket và căn cứ ghép cặp. Trước bảng, tóm tắt theo thứ tự dưới đây. Nếu chỉ hỏi một điểm, giới hạn vào điểm đó.

- **Bối cảnh JP** — Một đến hai câu về thao tác, điều kiện và kết quả khách hàng mong muốn. Nêu thay đổi mới nhất nếu ảnh hưởng đến kết luận VN.
- **Kết luận VN** — Nêu phát hiện hoặc quyết định quan trọng nhất và mức độ đáp ứng JP. Nếu mới có giả thuyết, ghi rõ. Nếu chưa đủ nguồn, nêu giới hạn.
- **Còn mở và bước tiếp theo** — Chỉ ra tình huống chưa giải quyết, hệ quả và việc tiếp theo. Phân biệt việc đã thống nhất trên VN với đề xuất của trợ lý. Bỏ dòng này khi không có điểm cần xử lý.

### Yêu cầu gốc và đối chiếu

| Yêu cầu JP và nguồn | Điều tra, trao đổi VN và nguồn | Đánh giá |
|---|---|---|

Ưu tiên mâu thuẫn và điểm còn mở, giữ từng yêu cầu JP có thể truy ngược đến bằng chứng VN. Dẫn link kèm vị trí mô tả, ngày và tác giả bình luận hoặc tệp và trang/sheet. Nêu phạm vi đã rà soát khi chưa thấy bằng chứng.

### Phân tích và khuyến nghị

Chỉ bổ sung tác động dự kiến, kết luận VN cần xem lại và câu hỏi cụ thể chưa nêu ở phần đầu. Nếu không có gì cần bổ sung, kết thúc sau bảng. Tách giả định khỏi thông tin nguồn. Không đưa thông tin nội bộ vào bản gửi JP.
