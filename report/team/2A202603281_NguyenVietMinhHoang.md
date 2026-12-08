# Báo cáo cá nhân Day 22 OMS

- **Họ và tên**: Nguyễn Viết Minh Hoàng
- **MSSV**: `2A202603281`
- **Vai trò**: Người C — Sửa nhãn OMS prelabel (`w11`–`w20`)
- **Ca / Bộ ảnh**: Ca sáng (`class-a`, `d22_wa11.jpg`–`d22_wa20.jpg`)

## Phần việc phụ trách

- Tham gia bước **Calibration** chung của nhóm trên 4 ảnh `d22_c01.jpg`–`d22_c04.jpg` để thống nhất seat map (`config/seat_maps/zoe_rear.json`: chỉ sử dụng `S3`, `S4`, `S5`, không gán `S1`/`S2`), quy ước lớp (`person`, `child_seat`, `item`) và các thuộc tính (`seat`, `age`, `belt`, `can_review`, `occluded`).
- Phụ trách toàn bộ **10 ảnh OMS có prelabel nhiễu (`w11`–`w20`, tức `d22_wa11.jpg`–`d22_wa20.jpg`)**, tương ứng Job 3 (`w11`–`w15`) và Job 4 (`w16`–`w20`) trong Task OMS:
  - Rà soát từng ảnh gốc theo [docs/GUIDELINE.md](../../docs/GUIDELINE.md), phát hiện và sửa toàn bộ lỗi cố ý từ `data/prelabels/work_noisy.xml` (sai mã ghế, thiếu người/ghế trẻ, nhầm lớp `person`/`item`, trùng box, thiếu thuộc tính `belt`, sai `age` và cờ `can_review`).
  - Giữ đúng độc lập quy trình: không mở XML lượt gán độc lập lần 2 của Người D trên các ảnh chồng lấp (`d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`) trước khi hoàn tất bản `before`.

## Đóng góp và kiểm chéo

### 1. Các lỗi prelabel đã phát hiện và sửa trên `d22_wa11.jpg`–`d22_wa20.jpg`
- **`d22_wa11.jpg`**: Sửa lỗi layout `seat=S1` → `S3` cho `person` bên trái (`E_SEAT_LAYOUT`); bổ sung box `person` bị bỏ sót ở `S5` (`age=adult`, `belt=unknown`, `occluded=1`).
- **`d22_wa12.jpg`**: Sửa nhầm lớp thùng carton ở `S5` từ `person` → `item`; bổ sung thuộc tính `belt=unknown` đang bị thiếu (`E_SCHEMA`) cho `person` ở `S3`.
- **`d22_wa13.jpg`**: Bổ sung box `person` (em bé trong ghế sơ sinh ở `S3`, `age=child`, `belt=not_fastened`, `can_review=true`, `occluded=1`) bị prelabel bỏ sót; giữ `child_seat` (`S3`) và `item` (`S5`).
- **`d22_wa14.jpg`**: Xóa box `person` trùng lặp ở `S3` (`R_DUP_SEAT`), chuẩn hóa `belt=not_fastened` theo dây đai đỏ không cài trên trụ C.
- **`d22_wa15.jpg`**: Sửa nhãn tuổi trẻ ở `S5` từ `age=adult` → `age=child`, bật `can_review=true`; bổ sung box `child_seat` bị thiếu ở `S5`.
- **`d22_wa16.jpg`**: Sửa nhầm lớp túi đen ở `S3` từ `person` → `item`; giữ `child_seat` trống ở `S5`.
- **`d22_wa17.jpg`**: Bổ sung box `person` (trẻ ở `S3`, `age=child`, `belt=not_fastened`, `can_review=true`) bị prelabel bỏ sót; giữ cả 2 `child_seat` (`S3`, `S5`).
- **`d22_wa18.jpg`**: Bổ sung box `person` (em bé nằm ngược trong ghế sơ sinh ở `S3`, `age=child`, `belt=unknown`, `can_review=true`) bị prelabel bỏ sót; giữ cả 2 `child_seat` (`S3`, `S5`).
- **`d22_wa19.jpg`**: Sửa nhầm lớp balo đỏ ở `S3` từ `person` → `item`; bổ sung thuộc tính `belt=not_fastened` bị thiếu cho `person` ở `S5`.
- **`d22_wa20.jpg`**: Bổ sung box `person` (trẻ ở `S5`, `age=child`, `belt=not_fastened`, `can_review=true`) bị prelabel bỏ sót; giữ cả 2 `child_seat` (`S3`, `S5`).

### 2. Kiểm chéo và ca khó đã giải quyết
- **Kiểm chéo**: Tự chạy bộ lệnh `oms_lab normalize` và `oms_lab check` trên toàn bộ 10 ảnh `w11`–`w20` trước khi bàn giao cho Reviewer (Người E), đồng thời đối chiếu lại các trường hợp `age=child` và `belt` trên 4 ảnh chồng lấp (`wa11`, `wa13`, `wa15`, `wa17`) trong bước review để chốt bản `exports/after/oms.xml`.
- **Ca khó tiêu biểu — `d22_wa18.jpg` (em bé trong vùng tối ở `S3`)**: Ở độ sáng gốc, ghế sơ sinh ngược chiều ở `S3` rất tối nên dễ nhầm là ghế trống giống như prelabel đã bỏ sót. Khi kiểm tra kỹ vùng tối trong ảnh, phát hiện em bé nằm đầu hướng xuống dưới và chân hướng lên trên trong ghế sơ sinh (`[170, 382, 348, 595]`). Đã bổ sung đầy đủ box `person` với `seat=S3`, `age=child`, `belt=unknown` (không đủ căn cứ quan sát dây đai trong bóng tối), bật `can_review=true` để tránh lỗi bỏ sót trẻ (điều kiện Rework theo Rubric).

## Bằng chứng

- **Phạm vi ảnh đã xử lý**: `d22_wa11.jpg` đến `d22_wa20.jpg` (10 ảnh, tổng 24 box sau khi sửa: 11 `person`, 9 `child_seat`, 4 `item`).
- **Kết quả tự kiểm checker trên 10 ảnh `w11`–`w20`**:
  - `n_images = 10`, `n_boxes = 24`, **`n_error = 0`**, **`n_review = 5`**.
  - Cả 5 mục `REVIEW` đều là `R_PENDING` (`can_review=true`) cho đúng 5 box trẻ được xác nhận trên `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`, `d22_wa18.jpg`, `d22_wa20.jpg`.
- **Tệp liên quan**:
  - `exports/before/oms.xml` và `exports/after/oms.xml` (phần ảnh `d22_wa11.jpg`–`d22_wa20.jpg`).
  - `qc/qc_form.csv`, `qc/review_log.csv` và `report/team/group_report.md` (phần đối chiếu `before`/`after` và các ca review trên `w11`–`w20`).
