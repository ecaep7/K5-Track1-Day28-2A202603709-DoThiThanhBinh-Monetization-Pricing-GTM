# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ | cost, B40 |
| Giá sàn (3 ×) | 5.462đ | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.500đ | price, B6 |
| Biên lãi gộp | 66,9% | price, B21 |
| Ngưỡng sống còn | 57,9% | price, B34 |
| Eval hiện tại | 70% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): trung tâm tự xử lý 900 cuộc chuyển người bằng nhân viên của họ, nên khoản 5.400.000đ không vào chi phí của tôi, tôi chỉ chịu phần kiểm tra chất lượng 450.000đ.

## Giá trần: chọn cách nào

- Lý do chọn: theo nhân công ra 9.000.000–12.600.000đ/tháng, theo giá trị ra 32.400.000–81.000.000đ/tháng (mức cao chênh khoảng 6 lần); chọn nhân công vì chủ trung tâm tự kiểm được bằng bảng lương.

## Ngưỡng sống còn

- Một câu: ở giá 5.500đ, tỷ lệ tự trả lời xong phải từ 57,9% trở lên thì biên lãi gộp mới giữ được 60%; eval hiện tại 70%, còn dư 12,1 điểm.
