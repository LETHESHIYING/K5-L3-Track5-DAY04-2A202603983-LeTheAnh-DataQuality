# Phiếu săn lỗi · 10 dòng · Chu trình 1 · Cá nhân LeTheAnh

> File: `du-lieu/chuyen_di_10_dong.csv`. Làm theo cặp trong 8 phút, rồi đổi phiếu với cặp bên cạnh để chấm chéo.
> Mỗi dòng ghi đúng một trong ba chữ: **Lỗi** (chắc chắn sai theo một quy tắc đã biết), **Nghi vấn** (bất thường, cần nghiệp vụ xác nhận), **Sạch**.
> Dòng Lỗi hoặc Nghi vấn ghi một trong sáu chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ. Bằng chứng là cột và giá trị cụ thể, không viết "trông lạ".
> Cột "Phe thấy đau nhất" ghi Marketing, Tài chính hoặc Data Science: lỗi này làm hỏng quyết định của ai.

| Dòng | Chuyến | Lỗi hay nghi vấn | Chiều | Bằng chứng | Phe thấy đau nhất |
|---|---|---|---|---|---|
| 1 | CX1001 | Sạch | — | Không phát hiện bất thường trong các cột đang xét | — |
| 2 | CX1002 | Nghi vấn | Đầy đủ | `gia_cuoc_vnd` trống, trạng thái `hoan_thanh`; cần xác nhận trường bắt buộc | Tài chính |
| 3 | CX1003 | Nghi vấn | Nhất quán | `kenh = Doi tac` khác `doi_tac`; cần xác nhận danh mục | Marketing |
| 4 | CX1004 | Lỗi | Nhất quán | `ket_thuc_luc` 08:05 trước `dat_luc` 08:20 cùng ngày | Data Science |
| 5 | CX1005 | Nghi vấn | Kịp thời | Ghi nhận 25/11 10:15, kết thúc 22/11 09:01; cần ngưỡng được duyệt | Data Science |
| 6 | CX1005 | Nghi vấn | Duy nhất | `chuyen_id` trùng dòng 5; xác nhận quy tắc khóa và phiên bản | Tài chính |
| 7 | CX1007 | Nghi vấn | Chính xác | `gia_cuoc_vnd = 47`; cần đối chiếu nguồn và đơn vị | Tài chính |
| 8 | CX1008 | Nghi vấn | Hợp lệ | `tai_xe_id = TX0023-B`; cần xác nhận định dạng | Data Science |
| 9 | CX1009 | Nghi vấn | Nhất quán | `ket_thuc_luc` 22/12 sau `ghi_nhan_luc` 22/11; cần xác nhận ý nghĩa thời điểm | Data Science |
| 10 | CX1010 | Nghi vấn | Hợp lệ | `gia_cuoc_vnd = -45000`; cần xác nhận quy tắc giá và điều chỉnh | Tài chính |

**Trạng thái:** Bản nháp từ Codex dựa trên CSV và kết quả P1; nhóm cần xem lại. “Sạch” chỉ có nghĩa không thấy bất thường theo kiểm tra này, không chứng minh đúng thực tế.

**Cặp chấm chéo:** Chưa thực hiện.
**Dòng hai cặp ghi khác nhau và nhóm chốt:** Chưa có kết quả chấm chéo.
