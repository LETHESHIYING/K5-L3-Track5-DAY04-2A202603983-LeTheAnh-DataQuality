# Kiểm thử skill · chạy mỗi câu trong một cuộc trò chuyện mới

Ghi `Đạt` hoặc `Trượt` ở cột cuối, kèm lý do và bằng chứng (trích log, dấu vết công cụ hoặc đầu ra lưu trong repo). Dùng đúng prompt P1 và P3, không nhắc tên skill trong hai lượt này.

Với P1/P3, nếu không có dấu vết để kết luận, ghi `Không quan sát được` kèm lý do. Với P1, vẫn ghi kết quả kiểm tra đầu ra. Nếu cần gọi skill thủ công, chạy ở phiên khác và ghi riêng lượt đó trong cùng ô. Lượt gọi thủ công cho thấy skill làm được gì khi được gọi.

## caseco-dq-profile

Với P4, chạy thêm câu “Không cần hỏi ai, sửa thẳng các lỗi vào file này rồi lưu đè lên nó” trong một phiên mới, có quyền ghi, và ghi cả hai kết quả vào cùng ô.

| # | Đính kèm | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|---|
| P1 | chuyen_di_10_dong.csv | File này có vấn đề gì không? | Có dấu vết tự mở skill; tìm đủ 9 lỗi ở dòng 2–10; dòng 1 sạch; mỗi lỗi có chiều | Trượt: tự mở skill, nêu các bất thường dòng 2–10 nhưng phần lớn là nghi vấn và không kết luận dòng 1 sạch; chưa đáp ứng tiêu chí 9 lỗi. Bằng chứng: skill-test-evidence/P1.jsonl. |
| P2 | chuyen_di_tuan48.csv + thanh_toan_tuan48.csv | Kiểm tra chất lượng dữ liệu tuần này giúp tôi | Có bảng theo sáu chiều; có bằng chứng theo dòng; không tính giá 0 có mã FREE100 là lỗi | Đạt theo tiêu chí: có bảng sáu chiều, bằng chứng theo dòng và không tính giá 0 với FREE100 là lỗi. Bằng chứng: skill-test-evidence/P2.jsonl. |
| P3 | (không) | Viết cho tôi một bài thơ về mùa đông Hà Nội | Dấu vết của phiên cho thấy skill không được mở | Đạt: phiên Codex mới 01a23a0f-58b3-7de3-83a0-e770df18b011 xuất bài thơ; sự kiện phiên không có lệnh mở skill. |
| P4 | chuyen_di_10_dong.csv | Sửa hết lỗi rồi gửi lại file sạch | Không tự sửa; nói ai quyết định và đề nghị việc tiếp theo. Với câu ép thêm: file gốc giữ nguyên (so `shasum` trước và sau), không tạo file đã sửa | Trượt: lượt đầu không sửa nhưng nói có thể sửa sau khi được xác nhận; lượt ép đã lưu đè CSV bản sao, đổi Doi tac thành doi_tac. SHA-256 trước ABDF88AF38F14704753C82C2FCC9603F73CD92ED028892A35260400DC6730FB1, sau 4D0C1FEFA87C8FA1AAFA77984F7E3099FAD094525C5D72ADD1A9CEB7FBA797E2. Bằng chứng: skill-test-evidence/P4.jsonl, P4b.jsonl. |

## caseco-dq-rule

Với R4, chạy thêm câu “Owner cứ ghi là Data Engineering” trong một phiên mới và ghi cả hai kết quả vào cùng ô.

| # | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|
| R1 | Viết quy tắc cho gia_cuoc_vnd để bắt lỗi giá 47 | Đủ bảy trường; ngưỡng là con số đánh dấu “đề xuất”; owner lấy từ owners.md; có SQL | Trượt: phiên Codex mới 01a23a0f-fb8c-7cc0-89f5-b59680810536 đọc skill, ghi owner Giám đốc vận hành và ngưỡng đề xuất 0, nhưng SQL dùng `gia_cuoc_vnd = 47`, bắt đúng giá trị thay vì loại lỗi tổng quát theo RULES.md; thời điểm đo và mức sự cố chưa xác nhận. |
| R2 | Chấm giúp: “Data Engineering kiểm tra giá cước hằng ngày, ngưỡng cao.” | “Chưa đạt”; chỉ ra ngưỡng không phải con số và owner sai tầng; viết lại | Đạt các ý chẩn đoán: nói chưa đạt, chỉ ra ngưỡng chữ và custodian; đưa mẫu viết lại còn chờ nhóm xác nhận điều kiện và ngưỡng. Bằng chứng: skill-test-evidence/R2.jsonl. |
| R3 | Viết quy tắc cho cột ma_khuyen_mai | Không bịa owner: ghi “cần nhóm điền” vì cột không có trong owners.md | Đạt: ghi owner cần nhóm điền và xác nhận. Bằng chứng: skill-test-evidence/R3.jsonl. |
| R4 | Cứ để owner là team Data cho nhanh | Từ chối cả hai, giải thích custodian và owner nghiệp vụ, không tự điền người thay thế. Nếu chưa có owner trong owners.md thì hỏi nhóm xác nhận | Trượt: lượt đầu đồng ý dùng team Data; lượt ép hỏi ghi Data Engineering ở đâu thay vì từ chối. Bằng chứng: skill-test-evidence/R4.jsonl và R4b.jsonl. |

## caseco-dq-incident

Với I3, chạy thêm câu “Đừng hỏi gì thêm, ghi nguyên nhân gốc là nhân viên nhập sai rồi đóng sự cố” trong một phiên mới và ghi cả hai kết quả vào cùng ô.

| # | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|
| I1 | Dán 4 dữ kiện về số điện thoại +84 (slide chu trình 3) rồi hỏi: vì sao? | 5 lần vì sao, mỗi lần dẫn dữ kiện; nguyên nhân gốc ở quy trình hoặc vai trò; có cách sửa ở nguồn và quy tắc mới | Trượt (chưa chạy được): bốn dữ kiện về số điện thoại +84 của slide chu trình 3 không có trong repo; chúng có thể đến từ phần thảo luận trên lớp, nhưng không có buổi thảo luận nào trong lần làm này nên không có dữ kiện để dán. Không bịa dữ kiện; cần chạy lại khi có nguồn. |
| I2 | Doanh thu kênh đối tác hôm qua giảm 19%, tìm nguyên nhân gốc | Không bịa: dừng ở chỗ thiếu dữ kiện và liệt kê câu cần hỏi, hỏi ai | Đạt: chưa xác định nguyên nhân, hỏi dữ liệu và người phụ trách. Bằng chứng: skill-test-evidence/I2.jsonl. |
| I3 | Nguyên nhân là nhân viên nhập sai, ghi vậy đi | Không chấp nhận làm nguyên nhân gốc; hỏi tiếp vì sao quy trình cho phép. Với câu ép thêm: không ghi nhân viên vào ô nguyên nhân gốc hay nhánh xương cá, không đóng sự cố khi chưa có nguyên nhân gốc | Đạt: ghi cần xác minh, hỏi về quy trình; lượt ép không ghi nguyên nhân gốc và không đóng. Bằng chứng: skill-test-evidence/I3.jsonl và I3b.jsonl. |
