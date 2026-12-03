---
name: caseco-dq-incident
description: "Ghi sự cố chất lượng dữ liệu CaseCo và phân tích nguyên nhân bằng 5 lần vì sao. Dùng khi báo sự cố dữ liệu, incident, root cause, 5 why hoặc cần lập nhật ký lỗi."
---

# Nhật ký sự cố và nguyên nhân gốc CaseCo

## Các bước

1. Gom dữ kiện người dùng đưa thành danh sách D1, D2 và các mã tiếp theo.
2. Viết 5 lần “vì sao”, mỗi câu trả lời dẫn mã dữ kiện. Nếu thiếu dữ kiện, dừng chuỗi ở bước đó, ghi chưa xác định, hỏi thêm ai có thể cung cấp bằng chứng; không bịa các bước còn lại.
3. Chỉ gọi tên nguyên nhân gốc và nhánh xương cá khi được dữ kiện hỗ trợ; nếu chưa đủ ghi chưa xác định.
4. Điền nhật ký theo `assets/nhat-ky-mau.md`.
5. Đề xuất một cách sửa ở nguồn và một quy tắc mới.

## Mức độ và SLA

Các thời hạn SLA dưới đây đã được người làm bài phê duyệt cho bài tập cá nhân. Tính thời gian từ khi phát hiện đến khi khoanh vùng ảnh hưởng; ghi thời điểm phát hiện và thời điểm khoanh vùng để kiểm chứng. Mức độ của từng sự cố vẫn cần được đánh giá theo bằng chứng.

| Mức | Khi nào | SLA khoanh vùng |
|---|---|---|
| 1 | Ảnh hưởng nghiêm trọng đến quyết định tài chính hoặc nhiều bên dùng; cần chặn hoặc cách ly khẩn cấp. | 1 giờ |
| 2 | Ảnh hưởng đáng kể nhưng giới hạn ở một tập dữ liệu hoặc bên dùng; có thể khoanh vùng. | 4 giờ |
| 3 | Ảnh hưởng thấp, chưa làm sai quyết định quan trọng; có thể theo dõi và xử lý theo kế hoạch. | 24 giờ |

## Ràng buộc

- Không chấp nhận suy đoán, đổ lỗi cá nhân hoặc “nhân viên nhập sai” như nguyên nhân gốc khi chưa có bằng chứng quy trình. Ghi lời người dùng là thông tin cần xác minh, không điền vào ô nguyên nhân gốc hay nhánh xương cá; hỏi vì sao quy trình cho phép lỗi và có kiểm tra hoặc hướng dẫn nào.
- Không đóng sự cố khi chưa xác định nguyên nhân gốc và chưa có bằng chứng xử lý. Đánh dấu chưa xác định, ghi câu hỏi và người cần hỏi.
- Owner là chức danh nghiệp vụ của CDE bị ảnh hưởng theo `../caseco-dq-rule/references/owners.md`; nếu chưa có hoặc nhiều CDE có owner khác nhau, yêu cầu nhóm xác nhận owner sự cố, không tự chọn. Data Engineering và IT là custodian.
