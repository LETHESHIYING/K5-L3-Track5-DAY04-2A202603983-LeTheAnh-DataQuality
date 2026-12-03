# Nhật ký sự cố chất lượng dữ liệu · Cá nhân LeTheAnh

> Mỗi sự cố một mục, đánh mã DQ-1, DQ-2… theo thứ tự. Lab 4 cần ít nhất một mục cho lỗi nặng nhất của tuần 48.
> Skill 3 nháp, nhóm duyệt. Mỗi lần "vì sao" dẫn một dữ kiện trong danh sách, ví dụ "(D2)". Thiếu dữ kiện thì dừng và ghi **Cần hỏi thêm:**, không bịa.
> Nhánh xương cá chọn một trong: con người, quy trình, hệ thống, dữ liệu đầu vào, đo lường, môi trường.
> Owner là chức danh nghiệp vụ trong `references/owners.md`, không phải Data Engineering hay IT.
> Đổi dòng tiêu đề dưới đây thành `### DQ-1 · <tên ngắn của sự cố>` rồi điền.

### DQ-1 · Nguy cơ sai đơn vị thanh toán trong doanh thu

| Trường | Giá trị |
|---|---|
| Quy tắc trượt | Chưa có quy tắc được nhóm duyệt |
| Phát hiện lúc, bởi | 2026-12-03 khoảng 11:25 giờ Việt Nam · Codex, qua script profile và kiểm tra SQL |
| Mức độ | 1 · đề xuất vì có nguy cơ sai doanh thu; nhóm cần xác nhận phạm vi và mức độ |
| Owner | Giám đốc tài chính, theo `owners.md` cho `thanh_toan.don_vi` và `so_tien` |
| SLA | Đề xuất 1 giờ khoanh vùng nếu mức 1 được duyệt; chưa phải SLA cam kết |
| Ảnh hưởng | `doanh_thu_theo_kenh.doanh_thu_vnd` có nguy cơ sai; mức sai thực tế chưa được kiểm chứng |
| Trạng thái | mới · bản nháp chờ nhóm duyệt và xác minh |

**Dữ kiện:** D1: `thanh_toan_tuan48.csv` dòng dữ liệu 10, chuyến CX48011, `so_tien=160`, `don_vi=nghin_VND`; script ghi trong `skill-test-evidence/lab4-profile-raw.txt`. D2: `du-lieu/sql/02_stg_thanh_toan.sql` giữ cả số tiền và đơn vị. D3: `du-lieu/sql/03_doanh_thu_theo_kenh.sql` cộng trực tiếp `so_tien` thành `doanh_thu_vnd` mà không quy đổi đơn vị. Bản nháp skill 3: `skill-test-evidence/lab4-incident.jsonl`.

**5 lần vì sao**

1. Vì sao doanh thu có nguy cơ sai đơn vị? Vì SQL cộng thẳng số tiền trong khi dữ liệu có đơn vị `nghin_VND` (D1, D3). Nếu đơn vị nghĩa là nghìn đồng, 160 tương đương 160.000 VND; cần xác nhận nghĩa đơn vị và kết quả pipeline.
2. Vì sao SQL không quy đổi? Chưa xác định; D2–D3 không cho biết quyết định thiết kế hoặc kiểm soát.
3. Chưa xác định; dừng vì thiếu dữ kiện.
4. Chưa xác định; dừng vì thiếu dữ kiện.
5. Chưa xác định; dừng vì thiếu dữ kiện.

**Nguyên nhân gốc:** Chưa xác định · **Nhánh xương cá:** hệ thống (tạm thời, dựa trên D3: pipeline SQL cộng thẳng không quy đổi; nhóm cần xác minh)

**Sửa ở nguồn:** Đề xuất xác nhận hợp đồng và chuẩn hóa đơn vị tại nguồn; xem xét quy đổi tại pipeline sau khi nhóm xác nhận.
**Quy tắc mới:** Đề xuất kiểm tra đơn vị thanh toán và cách ly đơn vị không có ánh xạ quy đổi được duyệt; ngưỡng và hành động cần nhóm quyết định.
**Cần hỏi thêm:** Chủ nguồn thanh toán xác nhận nghĩa đơn vị và hợp đồng; Data Engineering cung cấp yêu cầu và lịch sử SQL; Giám đốc tài chính xác nhận ảnh hưởng, mức độ và SLA.
