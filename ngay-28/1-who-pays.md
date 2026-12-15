# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được. Xoá các dòng `<!-- … -->` khi đã viết xong cũng được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI cho trung tâm tiếng Anh, tự động trả lời tin nhắn trên Zalo OA và fanpage | Phần mềm | Chủ trung tâm | Phí thuê bao của các công cụ chatbot khác |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần: trả lời học phí, lịch khai giảng, đặt lịch học thử, ca khó thì chuyển người | Nhân sự | Chủ trung tâm | Lương 2 tư vấn viên ca tối và cuối tuần (18.000.000đ/tháng) |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Trung tâm đang chi sẵn 18.000.000đ/tháng từ túi nhân sự cho đúng việc này, nên chủ trung tâm có khoản để so và để cắt bớt. Nếu xếp vào túi phần mềm, sản phẩm bị so với giá các chatbot thuê bao và khó bán cao hơn.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn buổi tối (18h–23h) và cuối tuần trên Zalo OA và fanpage |
| 2. Hôm nay ai làm | 2 tư vấn viên trực ca tối và cuối tuần |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng cho khoảng 1.350 cuộc (45% × 3.000), khoảng 13.300đ/cuộc; đề không cho số khách bị mất |
| 4. Ai duyệt khoản đó | Chủ trung tâm (giả định) |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, lịch khai giảng | Sản phẩm nhận | |
| Trả lời về kiểm tra trình độ, đặt lịch học thử | Sản phẩm nhận | |
| Ca khó, phụ huynh muốn gặp người | Vẫn để người | Trợ lý không tự xong 30%, khoảng 900 cuộc/tháng |
| Chốt đăng ký khóa sau học thử | Vẫn để người | Giả định: đề không giao việc này cho trợ lý |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn được trợ lý tự trả lời xong, không chuyển người, và khách không hỏi thêm trong 24 giờ sau câu trả lời cuối (mốc 24 giờ là giả định)

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: câu hỏi của phụ huynh được giải quyết mà không cần người trực |
| Đếm tự động được không? Đếm bằng gì? | Được: log hội thoại, không có cờ chuyển người và không có tin nhắn mới trong 24 giờ |
| Viết thành câu chặt được không? | Được, là câu định nghĩa job ở trên |
