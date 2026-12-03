# Quy tắc chất lượng cho CDE · Bài cá nhân

Ngưỡng tối đa 0 dòng vi phạm mỗi ngày đã được người làm bài phê duyệt cho sáu quy tắc. Danh mục và giả định nghiệp vụ vẫn cần xác minh; owner theo owners.md. Cách đo chưa được chuyển thành SQL hoặc chạy.

### DQ-R01 · Giá cước không được thiếu

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · chuyến hoàn thành, theo ngày ghi nhận |
| Ngưỡng | Tối đa 0 dòng vi phạm mỗi ngày · đã phê duyệt |
| Đo bằng | Đếm dòng giá NULL; đề xuất chạy lúc 06:00 |
| Owner | Giám đốc vận hành |
| Khi trượt | Đề xuất mở sự cố mức 2, báo Chuyên viên dữ liệu Vận hành |
| Phục vụ quyết định | Vận hành đánh giá dữ liệu chuyến trước khi sử dụng |

**Hành động khi trượt:** đề xuất cách ly

**Nguồn:** Codex (viết nháp); người làm bài chỉ duyệt ngưỡng, chưa chỉnh sửa nội dung khác


### DQ-R02 · Giá cước âm

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · chuyến hoàn thành, theo ngày ghi nhận |
| Ngưỡng | Tối đa 0 dòng vi phạm mỗi ngày · đã phê duyệt |
| Đo bằng | Đếm dòng giá nhỏ hơn 0; cần nhóm xác nhận quy ước hoàn tiền; đề xuất chạy lúc 06:00 |
| Owner | Giám đốc vận hành |
| Khi trượt | Đề xuất mở sự cố mức 2, báo Chuyên viên dữ liệu Vận hành |
| Phục vụ quyết định | Vận hành đánh giá dữ liệu chuyến trước khi sử dụng |

**Hành động khi trượt:** đề xuất cảnh báo

**Nguồn:** Codex (viết nháp); người làm bài chỉ duyệt ngưỡng, chưa chỉnh sửa nội dung khác

### DQ-R03 · Trạng thái không được thiếu

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.trang_thai` · mọi chuyến, theo ngày ghi nhận |
| Ngưỡng | Tối đa 0 dòng vi phạm mỗi ngày · đã phê duyệt |
| Đo bằng | Đếm dòng trạng thái NULL hoặc rỗng; đề xuất chạy lúc 06:00 |
| Owner | Giám đốc vận hành |
| Khi trượt | Đề xuất mở sự cố mức 2, báo Chuyên viên dữ liệu Vận hành |
| Phục vụ quyết định | Vận hành đánh giá dữ liệu chuyến trước khi sử dụng |

**Hành động khi trượt:** đề xuất cách ly

**Nguồn:** Codex (viết nháp); người làm bài chỉ duyệt ngưỡng, chưa chỉnh sửa nội dung khác


### DQ-R04 · Trạng thái thuộc danh mục

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.trang_thai` · trạng thái không trống, theo ngày ghi nhận |
| Ngưỡng | Tối đa 0 dòng vi phạm mỗi ngày · đã phê duyệt |
| Đo bằng | Đếm dòng ngoài danh mục dự kiến hoan_thanh, huy; cần nhóm xác nhận; đề xuất chạy lúc 06:00 |
| Owner | Giám đốc vận hành |
| Khi trượt | Đề xuất mở sự cố mức 2, báo Chuyên viên dữ liệu Vận hành |
| Phục vụ quyết định | Vận hành đánh giá dữ liệu chuyến trước khi sử dụng |

**Hành động khi trượt:** đề xuất cảnh báo

**Nguồn:** Codex (viết nháp); người làm bài chỉ duyệt ngưỡng, chưa chỉnh sửa nội dung khác


### DQ-R05 · Chuyến hoàn thành cần mã tài xế

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · chuyến hoàn thành, theo ngày ghi nhận |
| Ngưỡng | Tối đa 0 dòng vi phạm mỗi ngày · đã phê duyệt |
| Đo bằng | Đếm dòng mã NULL hoặc rỗng; đề xuất chạy lúc 06:00 |
| Owner | Giám đốc vận hành |
| Khi trượt | Đề xuất mở sự cố mức 2, báo Chuyên viên dữ liệu Vận hành |
| Phục vụ quyết định | Vận hành đánh giá dữ liệu chuyến trước khi sử dụng |

**Hành động khi trượt:** đề xuất cách ly

**Nguồn:** Codex (viết nháp); người làm bài chỉ duyệt ngưỡng, chưa chỉnh sửa nội dung khác


### DQ-R06 · Định dạng mã tài xế

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · chuyến hoàn thành có mã, theo ngày ghi nhận |
| Ngưỡng | Tối đa 0 dòng vi phạm mỗi ngày · đã phê duyệt |
| Đo bằng | Đếm dòng không theo mẫu dự kiến TX và bốn chữ số; cần xác nhận hậu tố -B; đề xuất chạy lúc 06:00 |
| Owner | Giám đốc vận hành |
| Khi trượt | Đề xuất mở sự cố mức 3, báo Chuyên viên dữ liệu Vận hành |
| Phục vụ quyết định | Vận hành đánh giá dữ liệu chuyến trước khi sử dụng |

**Hành động khi trượt:** đề xuất cảnh báo

**Nguồn:** Codex (viết nháp); người làm bài chỉ duyệt ngưỡng, chưa chỉnh sửa nội dung khác

