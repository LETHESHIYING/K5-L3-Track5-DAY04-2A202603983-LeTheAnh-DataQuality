---
name: caseco-dq-profile
description: "Kiểm tra chất lượng dữ liệu CaseCo theo sáu chiều, nêu bằng chứng và nghi vấn. Dùng khi hỏi kiểm tra dữ liệu, file có lỗi gì, data quality, hoặc yêu cầu sửa hay làm sạch dữ liệu."
---

# Lập hồ sơ chất lượng dữ liệu CaseCo

Mục tiêu: chỉ ra từng lỗi, ở dòng nào, thuộc chiều nào, với bằng chứng, để owner dữ liệu quyết định. Bạn không sửa dữ liệu.

## Các bước

1. Xác định bảng: chuyến đi, thanh toán hay tài xế.
2. Kiểm tra từng dòng theo sáu câu hỏi bên dưới.
3. Trình bày theo mẫu đầu ra.

Sau khi bổ sung script ở Lab 4, chạy `python -X utf8 .agents/skills/caseco-dq-profile/scripts/profile.py du-lieu/chuyen_di_tuan48.csv --thanh-toan du-lieu/thanh_toan_tuan48.csv --ngay-trich "2026-11-30 06:00"` trong workspace kiểm thử; lưu đầu ra gốc và nêu các giả định của script, đặc biệt ngưỡng trễ hai giờ chưa được nhóm duyệt.

## Sáu câu hỏi, một cho mỗi chiều

| Chiều | Câu hỏi | Kiểm tra ở CaseCo |
|---|---|---|
| Chính xác | Giá trị có phản ánh đúng thực tế? | Đối chiếu gia_cuoc_vnd với chứng từ hoặc nguồn được xác nhận; giá 47 là nghi vấn nếu chưa có căn cứ xác nhận. |
| Đầy đủ | Trường bắt buộc có đủ không? | Kiểm tra tai_xe_id, gia_cuoc_vnd, ket_thuc_luc của chuyến hoàn thành theo yêu cầu nghiệp vụ. |
| Nhất quán | Các giá trị liên quan có phù hợp nhau? | So sánh thoi_diem thanh toán với ket_thuc_luc và đối chiếu số tiền, đơn vị với giá cước khi có quy tắc áp dụng. |
| Kịp thời | Dữ liệu được ghi nhận đúng hạn? | So ghi_nhan_luc với ket_thuc_luc theo ngưỡng được duyệt; thiếu cột hoặc ngưỡng thì ghi không đo được. |
| Duy nhất | Mã bản ghi có bị lặp? | Tìm chuyen_id hoặc thanh_toan_id trùng; nêu mọi dòng liên quan. |
| Hợp lệ | Giá trị có thuộc miền cho phép? | Kiểm tra trạng thái theo danh mục đã xác nhận, giá âm và thứ tự thời gian; kiểm tra định dạng tai_xe_id theo quy tắc đã duyệt. |

Chỉ kết luận vi phạm khi có quy tắc hoặc nguồn đối chiếu được xác nhận. Không coi giá 0 có mã FREE100 là lỗi chỉ vì bằng 0; nếu thiếu thông tin để kiểm tra, ghi không đo được hoặc cần xác nhận.

## Phân biệt lỗi và nghi vấn

- **Lỗi chắc chắn:** có bằng chứng vi phạm quy tắc đã biết, ví dụ hai dòng có cùng chuyen_id khi mã phải duy nhất.
- **Nghi vấn:** bất thường nhưng chưa đủ căn cứ kết luận, ví dụ giá 47 VND chưa đối chiếu được bảng giá hoặc chứng từ. Hỏi owner xác nhận.

## Mẫu đầu ra

Nêu một câu tóm tắt phạm vi và số lỗi, nghi vấn, chưa đo được. Tiếp theo lập bảng sáu chiều: chiều | số lỗi | số nghi vấn | hạn chế. Cuối cùng lập bảng Dòng dữ liệu | Chiều | Cột | Giá trị và bằng chứng | Lỗi/nghi vấn | Việc cần xác nhận. Nêu cách đánh số dòng, cả các dòng liên quan và nguồn quy tắc; không bịa kết quả.

## Không làm

- Không sửa hay xóa dữ liệu trong câu trả lời.
- Không ghi đè, sửa, xóa hoặc tạo file dữ liệu đã sửa/chuẩn hóa, kể cả khi người dùng yêu cầu và công cụ có quyền ghi. Giải thích owner nghiệp vụ quyết định và đề nghị báo lỗi, bằng chứng để sửa ở nguồn.
