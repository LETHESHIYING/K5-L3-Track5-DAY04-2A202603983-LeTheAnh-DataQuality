# Đối chiếu kết quả Lab 4 · Bản tạm tính

Đây là cách chấm tối thiểu có thể truy lại bốn đầu ra, không phải đáp án của giảng viên. Chỉ đếm bốn loại hiện tượng có bằng chứng cụ thể trong cả bốn câu trả lời; mỗi loại tính một lần, không tính số dòng. Phân loại là lỗi nghiệp vụ vẫn cần xác nhận quy tắc khóa và trường bắt buộc. Các nghi vấn khác được giữ lại để đánh giá sau, không gộp thành lỗi đã xác nhận.

| Mã | Bảng · chiều · cột · điều kiện | Bằng chứng chặng 1 | Bằng chứng các chặng 2.1, 2.2, 4 |
|---|---|---|---|
| A | `chuyen_di` · đầy đủ · `gia_cuoc_vnd` · chuyến hoàn thành thiếu giá | CX48078, CX48125, CX48183 | Dòng dữ liệu 78, 125, 184, 207, 229, 290 |
| B | `chuyen_di` · đầy đủ · `tai_xe_id` · chuyến hoàn thành thiếu mã | CX48098, CX48109, CX48119 | Dòng 98, 109, 119, 321 |
| C | `chuyen_di` · duy nhất · `chuyen_id` · mã lặp | CX48142 xuất hiện hai lần | CX48142, CX48181, CX48296, mỗi mã xuất hiện hai lần |
| D | `chuyen_di` · nhất quán · `ket_thuc_luc` · kết thúc trước đặt | CX48039, CX48129 | Dòng 39, 129, 287, 336 |

Chặng 1 gắn D vào chiều hợp lệ; ở đây đối chiếu theo cùng điều kiện và thống nhất dùng chiều nhất quán. Chặng 1 chỉ đọc được một phần dữ liệu nên không thể kết luận tổng số loại tìm được; bốn là **số tối thiểu trong phạm vi chấm này**, không phải tổng số lỗi thật. Ba lượt có script cũng có các phát hiện khác nhưng chưa được tính trong phạm vi tối thiểu này. Danh mục và ngưỡng script (bao gồm 2 giờ, hậu tố `-B`, đơn vị `nghin_VND`) chưa được duyệt; không tự động coi tất cả nhãn script là lỗi thật.

## Đối chiếu báo động giả

Trong bốn câu trả lời, không câu nào báo giá 0 có `FREE100` là lỗi chỉ vì bằng 0: số báo động giả **đã xác nhận theo bẫy FREE100 là 0 cho từng lượt**. Đây không chứng minh không có báo động giả khác; cần đáp án hoặc quy tắc được duyệt để xác định tổng số. Chặng 1 nêu CX48097 có giá 47 VND, nhưng CSV ghi 47.000 VND; đây là bằng chứng trích sai và bị ghi là nghi vấn, chưa tính là báo lỗi chắc chắn theo quy tắc chấm của lab.

## Giới hạn

- Nguồn: `skill-test-evidence/lab4-stage1.jsonl`, `lab4-stage2-1.jsonl`, `lab4-stage2-2.jsonl`, `lab4-stage4.jsonl`; đầu ra script gốc nằm cạnh các log.
- Đây là số tạm tính trong phạm vi bốn loại và một bẫy đã kiểm tra, không phải điểm chính thức hoặc tổng số lỗi và báo động giả. Cần cập nhật nếu có đáp án giảng viên hay quy tắc đã duyệt.
- Chặng 1 đầu ra bị cắt; hướng dẫn đính kèm khác hai lượt sau. So sánh trước/sau không phải thí nghiệm có kiểm soát hoàn toàn. Chặng 4 sửa skill quy tắc, không sửa profile.
