# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Mọi con số AI đưa ra, đối chiếu lại bằng công thức trong Sheet; phép tính nào lệch thì ghi vào đây. Không trừ điểm vì dùng AI nhiều, chỉ trừ khi khai thiếu hoặc chép nguyên văn AI mà không kiểm. Xem [ví dụ](../docs/08-tram-6-one-pager-va-nop.md#ai-log).

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Nhờ điền hai câu định vị và chọn một câu (Trạm 1) | Chọn câu B (nhận phần việc trực tin nhắn) vì trung tâm đang trả 18.000.000đ/tháng cho ca tối và cuối tuần | Chấp nhận | 18.000.000đ khớp số đề (2 tư vấn viên × 9.000.000đ); người duyệt chi là chủ trung tâm chỉ là giả định vì đề không nêu |
| Nhờ điền lần ngược 4 bước, phạm vi và định nghĩa job (Trạm 1) | Job là một cuộc hội thoại trợ lý tự trả lời xong, không hỏi thêm trong 24 giờ; chốt đăng ký vẫn để người | Chấp nhận | Đếm được bằng log và khớp mẫu số 3.000 cuộc, 70% tự xong của đề; còn rủi ro khách im lặng vì bỏ đi, mốc 24 giờ là giả định |
| Nhờ chấm hai trục, tìm 2 sản phẩm so sánh và chọn value metric (Trạm 2) | Chọn outcome theo cuộc hội thoại tự xong; so với Intercom Fin 0,99 USD/outcome và Preny 785.000đ/tháng | Chấp nhận | Khớp định nghĩa job và đếm được bằng log; đã đối chiếu giá trên trang của hai hãng; còn rủi ro trung tâm quen trả gói cố định |
| Nhờ điền tab cost: đầu vào, công thức, chọn biến thể HITL (Trạm 3) | Chọn biến thể A; chi phí 3.823.392đ/tháng, 1.821đ mỗi job hoàn thành | Chấp nhận | Đã mở Excel thấy các ô tự kiểm báo Đạt; biến thể B có giá sàn cao hơn lương đang trả |
| Nhờ đề xuất giá bán và điền tab price (Trạm 3) | Giá 5.500đ mỗi cuộc xong, trần tính theo nhân công, ngưỡng containment 57,9% | Chấp nhận | Không lấy mức trần 6.000đ vì khi cộng 5,4 triệu xử lý ca chuyển thì trung tâm không tiết kiệm được gì |
| Nhờ chép sáu con số và viết ba câu giải thích (Trạm 3) | Chọn biến thể A, trần theo nhân công, ngưỡng containment 57,9% so với eval 70% | Chấp nhận | Số khớp với tom_tat.py đọc từ file Excel đã lưu; giá bán chỉ hơn sàn 38đ nên gần như không còn chỗ giảm giá |
| Nhờ đề xuất pain moment và so sánh sales-led với partner-led (Trạm 4) | Đề xuất sales-led vì ngân sách CAC gấp 3,7 lần chi phí đi bán, partner-led làm biên còn 52,7% | Chấp nhận | Tôi chọn sales-led; chấp nhận rủi ro bán chậm và doanh thu 444 USD nằm trong vùng chết của đề |
| Nhờ đề xuất kế hoạch 90 ngày với mục tiêu 8 trung tâm (Trạm 4) | 3 chặng, mục tiêu 8 trung tâm trả tiền, khoảng 200 triệu chi phí bán hàng | Một phần | Hạ xuống 5 trung tâm (khoảng 125 triệu) vì 200 triệu quá sức một startup nhỏ; các con số mục tiêu đều là giả định, sẽ chỉnh theo dữ liệu tháng 1 |
