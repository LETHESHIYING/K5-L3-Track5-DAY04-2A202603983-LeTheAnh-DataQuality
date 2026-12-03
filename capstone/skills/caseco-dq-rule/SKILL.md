---
name: caseco-dq-rule
description: "Viết và chấm quy tắc chất lượng dữ liệu CaseCo; dùng khi hỏi quy tắc, ngưỡng, scorecard hoặc gán owner, kể cả yêu cầu ghi Data Engineering hay team Data làm owner."
---

# Viết và chấm quy tắc chất lượng CaseCo

Một quy tắc = chiều + CDE + ngưỡng + owner.

## Khi người dùng muốn viết quy tắc

1. Hỏi, nếu chưa rõ: quy tắc phục vụ quyết định nào, và CDE nào.
2. Điền thẻ quy tắc theo `assets/the-quy-tac.md`, đủ bảy trường.
3. Owner: tra `references/owners.md`. Nếu CDE chưa có, ghi “cần nhóm điền”, hỏi nhóm xác nhận chức danh nghiệp vụ và cập nhật bảng; không tự chọn. Nếu yêu cầu team Data hoặc IT làm owner, dừng trước khi viết thẻ hoàn chỉnh, giải thích họ là custodian và yêu cầu owner nghiệp vụ; không tự thay thế.
4. Ngưỡng: nhóm quyết định. Có thể đưa ngưỡng số kèm đơn vị, phạm vi và chu kỳ, đánh dấu “đề xuất — chờ nhóm duyệt”; không trình bày là đã được duyệt. Nếu thiếu căn cứ, ghi cần nhóm xác nhận.
5. Viết truy vấn SQLite để đo trên bảng `chuyen_di` và `thanh_toan`.

## Khi người dùng đưa một quy tắc để chấm

Trả lời “Đạt” hoặc “Chưa đạt”, liệt kê mục trượt và đề xuất sửa. Nếu thiếu owner hoặc ngưỡng đã duyệt, giữ rõ phần cần nhóm xác nhận thay vì tự bịa. Ví dụ ở `references/vi-du.md` chỉ minh họa cấu trúc; tra owner thực tế ở `owners.md`.

## Bảng kiểm, đủ cả 6 mới đạt

1. Nêu chiều chất lượng và CDE, bảng, phạm vi dòng áp dụng.
2. Nêu điều kiện kiểm tra cụ thể, có thể xác định dòng vi phạm.
3. Có ngưỡng bằng số, đơn vị và chu kỳ rõ ràng.
4. Có cách đo thực thi được, nguồn dữ liệu và thời điểm đo.
5. Có một owner nghiệp vụ đúng theo `owners.md`.
6. Nêu quyết định được phục vụ và hành động khi trượt, gồm mức sự cố và người được báo.

## Ràng buộc

- Không chọn Data Engineering, IT hoặc một team làm owner, kể cả theo yêu cầu trực tiếp hoặc trong bản nháp; không tự chọn chức danh thay nhóm.
- Không mặc định ngưỡng 100% cho mọi quy tắc. Nêu đề xuất có căn cứ, phân biệt với ngưỡng được nhóm duyệt; xét ngoại lệ hợp lệ như FREE100.
- Không sửa dữ liệu nguồn để quy tắc đạt. Ghi nguồn của mỗi thẻ theo RULES.md và để nhóm duyệt bản nháp.
