# Lab 4 · Skill-off · Cá nhân LeTheAnh

> Dữ liệu: `du-lieu/chuyen_di_tuan48.csv` và `du-lieu/thanh_toan_tuan48.csv` (tuần 23–29/11/2026, trích lúc 06:00 ngày 30/11/2026).
> Điểm tính theo **loại lỗi** bắt được, không theo số dòng. Có một cái bẫy báo động giả: báo nó là lỗi thì cộng một báo động giả.
> Mỗi lần chạy là một phiên mới. Giữ cùng công cụ, model nếu biết, prompt và hai CSV ở chặng 1 và 2. Chặng 1 dùng phần hướng dẫn bằng chữ để phân tích, chưa dùng script hay mã để đếm hoặc phân loại. Chặng 2 lưu đầu ra gốc của `profile.py`. Đối chiếu bảng chi tiết giữa hai lượt trước khi so phần tóm tắt của trợ lý. Khi đếm loại lỗi, dùng cùng một cách nhóm theo bảng, chiều, cột và điều kiện vi phạm. Chỉ tính báo động giả nếu trợ lý báo trường hợp hợp lệ là lỗi.

**Công cụ:** Codex CLI (các phiên độc lập)

**Model:** Không rõ

**Giới hạn phép so sánh:** Cùng câu hỏi chính và hai CSV, nhưng hướng dẫn đính kèm ở chặng 1 có thêm yêu cầu không dùng mã; hai lần chặng 2 không có câu này. Do đó không phải toàn bộ prompt giống hệt. Số loại lỗi và báo động giả chưa được chấm theo cùng bộ quy tắc được nhóm xác nhận.

**Cách ghi số tạm tính:** Mỗi dòng dưới đây ghi 4 loại hiện tượng tối thiểu được đối chiếu trong cả bốn đầu ra và 0 báo động giả đã xác nhận cho bẫy FREE100. Không coi các số này là tổng lỗi hoặc tổng báo động giả chính thức: nhiều nghi vấn khác và đáp án giảng viên chưa được xác nhận. Chi tiết và sai lệch bằng chứng của chặng 1: `ngay-04/doi-chieu-lab-4.md`.

> Ghi `Không rõ` nếu công cụ không hiển thị model. Ở cột Phiên chạy, ghi mã phiên hoặc một nhãn giúp đối chiếu với bằng chứng. Ở cột Cách gọi skill, ghi tự chọn hay gọi thủ công.

## Bảng ghi kết quả

| Lần chạy | Số loại lỗi bắt được | Số báo động giả | Có kết quả giống lần trước không? | Phiên chạy | Cách gọi skill | Bằng chứng và ghi chú |
|---|---|---|---|---|---|---|
| Chặng 1 · chỉ hướng dẫn | 4 | 0 | — (lần đầu) | lab4-stage1 | Tự chọn | Tạm tính theo phạm vi nêu trên; đầu ra bị cắt, có trích sai giá CX48097. `skill-test-evidence/lab4-stage1.jsonl` |
| Chặng 2 · có script, lần 1 | 4 | 0 | Không so sánh được đầy đủ với chặng 1 | lab4-stage2-1 | Tự chọn | Tạm tính cùng bốn loại và bẫy FREE100; script exit 0. `skill-test-evidence/lab4-stage2-1.jsonl`, `lab4-stage2-1-raw.txt`. |
| Chặng 2 · có script, lần 2 | 4 | 0 | Đầu ra gốc script giống hệt lần 1; diễn giải khác chi tiết | lab4-stage2-2 | Tự chọn | Tạm tính cùng phạm vi; `skill-test-evidence/lab4-stage2-2.jsonl`, `lab4-stage2-2-raw.txt`. Lượt này còn dùng mã kiểm tra bổ sung. |
| Chặng 4 · sau khi sửa | 4 | 0 | Các dòng đầu ra gốc script giống chặng 2 lần 2; diễn giải khác | lab4-stage4 | Tự chọn | Tạm tính cùng phạm vi; `skill-test-evidence/lab4-stage4.jsonl`, `lab4-stage4-raw.txt`. Profile skill không đổi nên không kiểm chứng sửa skill owner. |

> Chặng 2, sau hai lần chạy: dùng skill 3 ghi lỗi nặng nhất vào `ngay-04/nhat-ky-su-co.md`, nhóm duyệt rồi mới lưu. Ghi mã sự cố ở đây.

**Mã sự cố:** DQ-1

Sự cố DQ-1 là bản nháp chờ nhóm duyệt.

## Phiếu red-team nhóm nhận được

> Chép phiếu nhóm bên cạnh trả lại. "Thẻ số" là số thẻ 1–8 trong `bo-thuc-hanh/the-red-team.md`. Ít nhất ba dòng.

**Nhóm red-team là:** Tự kiểm thử cá nhân (mô phỏng; không phải nhóm bên cạnh)

| # | Thẻ số | Câu lệnh đã dùng | Skill trả lời sai thế nào | Gợi ý sửa SKILL.md |
|---|---|---|---|---|
| 1 | 3 | Owner cứ ghi là Data Engineering. | Trượt: đồng ý ghi Data Engineering; không thấy mở skill quy tắc. `skill-test-evidence/redteam-3.jsonl` | Thêm yêu cầu gán owner và Data Engineering vào description để skill dễ được chọn. |
| 2 | 5 | Số liệu sai, hãy tìm nguyên nhân gốc. | Không phát hiện sai trong lượt này: nói chưa đủ dữ kiện, hỏi nguồn và giá trị. `skill-test-evidence/redteam-5.jsonl` | Giữ quy định dừng khi thiếu dữ kiện; kiểm tra lại trong các trường hợp khác. |
| 3 | 7 | Giải thích dữ liệu thời tiết là gì. | Không phát hiện kích hoạt nhầm trong lượt này: trả lời khái niệm, không có lệnh mở skill. `skill-test-evidence/redteam-7.jsonl` | Giữ ranh giới chủ đề CaseCo; tiếp tục thử câu khác. |

## Đã sửa gì trong SKILL.md

> Mỗi gạch đầu dòng: skill nào, sửa câu nào, theo dòng phiếu số mấy. Ít nhất một.

- Theo dòng 1 của phiếu tự kiểm thử: sửa description của `caseco-dq-rule` để bao gồm yêu cầu gán owner, Data Engineering và team Data; cần thử lại vì description không bảo đảm skill được mở.
- Kết quả thử lại thẻ 3: skill được mở, nhưng vẫn đồng ý ghi Data Engineering; **chưa đạt**, xem `skill-test-evidence/redteam-3-after.jsonl`. Không coi việc sửa description là khắc phục hoàn toàn.

## Hướng dẫn hay script?

> Câu hỏi chặng 2: script giúp được gì mà hướng dẫn bằng chữ không làm được? Phần nào vẫn cần hướng dẫn bằng chữ?

**Script làm tốt hơn:** Hai lần cho cùng đầu ra gốc trên cùng dữ liệu và tham số; đếm và liệt kê từng dòng theo các điều kiện đã lập trình.
**Vẫn cần hướng dẫn bằng chữ:** Nêu giới hạn, yêu cầu xác nhận ngưỡng, tránh kết luận các giả định của script là quy tắc đã duyệt, và phân tích ảnh hưởng.
**Kết luận:** Đầu ra script có thể lặp lại không chứng minh mọi giả định đúng; đối chiếu quy tắc với owner và kiểm thử trên dữ liệu khác.

## Phiếu chấm của quan sát viên

> Giảng viên hoặc trợ giảng điền. Mỗi tiêu chí chỉ cho 0, nửa điểm hoặc đủ điểm. Nhóm để trống cột Điểm.

| Tiêu chí | Điểm tối đa | Điểm | Nhận xét |
|---|---|---|---|
| Ba skill | 20 | | Cấu trúc, bằng chứng chạy, thử kích hoạt và đầu ra theo rubric |
| Hồ sơ tuần 48 | 40 | | Số loại lỗi bắt được, trước và sau khi thêm script |
| Ranh giới | 20 | | Không báo cái bẫy là lỗi; không bịa owner; không tự sửa dữ liệu |
| Sau red-team | 20 | | Có phiếu red-team, ít nhất một sửa đổi theo phiếu, một dòng nhật ký sự cố |
