# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Nguyễn Xuân Khánh
- **MSSV:** `2A202603075`
- **Vai trò:** Người B (Ca sáng `class-a`, seat map `zoe_rear_v1`, ảnh `960×640`)

## Phần việc phụ trách

1. **Gán mới OMS (5 ảnh trống `prelabel=none`, `d22_wa06.jpg`–`d22_wa10.jpg`):** tổng **9 box** (`4 child_seat`, `3 person`, `2 item`), bản cuối phân bố `6` box ở `S3` và `3` box ở `S5`.
   - `d22_wa06.jpg`, `d22_wa07.jpg`: mỗi ảnh 1 `child_seat` trống ở `S3`.
   - `d22_wa08.jpg`: 1 `child_seat` (`S3`), 1 `person` (`S3`, `age=child`, `belt=not_fastened`, `can_review=false`), 1 `person` (`S5`, `age=adult`, `belt=not_fastened`, `can_review=false`).
   - `d22_wa09.jpg`: 1 `child_seat` (`S3`), 1 `person` (`S5`, `age=adult`, `belt=not_fastened`, `can_review=false`).
   - `d22_wa10.jpg`: 2 `item` (`S3`, `S5` ở bản cuối).
2. **Gán Pose 17 điểm (4 ảnh `pose_required=true`: `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`):** tổng **5 skeleton** (mỗi skeleton đủ 17 ID theo phía ảnh, gắn thuộc tính `seat` khớp box `person`).
   - `d22_wa08.jpg`: `p1` (`seat=S3`, trẻ: `14` visible, `1` occluded [ID 7], `2` outside [ID 3, 5]) và `p2` (`seat=S5` bản cuối, người lớn: `14` visible, `3` outside [ID 4, 16, 17]).
   - `d22_wa09.jpg`: `p1` (`seat=S5` bản cuối, người lớn: `6` visible, `2` occluded [ID 12, 13], `9` outside [ID 1–4, 6, 8, 10, 16, 17]; đạt ngưỡng scope `≥ 6` visible và có mốc đầu ID 5 visible).
   - `d22_wa13.jpg`: `p1` (`seat=S3`, trẻ: `15` visible, `1` occluded [ID 12], `1` outside [ID 5]).
   - `d22_wa20.jpg`: `p1` (`seat=S5` bản cuối, trẻ: `14` visible, `2` occluded [ID 12, 13], `1` outside [ID 4]).

## Đóng góp và kiểm chéo

- **Chỉnh sửa từ `before` sang `after` theo review (`qc/review_log.csv`):**
  - Sửa `item` `b2` trên `d22_wa10.jpg` từ `seat=S4` sang `seat=S5` theo vị trí ghế phải ảnh.
  - Sửa thuộc tính `seat` từ `S3` sang `S5` cho 3 skeleton: `d22_wa08.jpg` (`p2`), `d22_wa09.jpg` (`p1`) và `d22_wa20.jpg` (`p1`).
- **Kiểm chéo / đối chiếu với phần việc thành viên khác:**
  - Đối chiếu khớp `seat` giữa 2 skeleton do mình gán (`d22_wa13.jpg` `p1` ở `S3`, `d22_wa20.jpg` `p1` ở `S5`) với box `person` (`b3`) do Người C sửa từ `work_noisy.xml`, và đối chiếu bản gán độc lập lần 2 (bản D) trên `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` cùng reviewer.
- **Ca đã giải quyết:**
  - **Trùng `seat` trên `d22_wa08.jpg` và lệch `seat` + điểm khuất trên `d22_wa20.jpg`:** Ở bản `before`, `d22_wa08.jpg` có cả `p1` (trẻ, `S3`) và `p2` (người lớn ngồi ghế phải) đều mang `seat=S3`; `d22_wa20.jpg` có `p1` mang `seat=S3` trong khi trẻ ngồi ở `S5` (`b3`) và hông phải ảnh (ID 12) bị khuất. Đã sửa `p2` (`wa08`) và `p1` (`wa20`) về `seat=S5`, đồng thời đổi ID 12 của `wa20-p1` từ `visible` sang `occluded` (`occluded="1"`), giúp bản `after` khớp 1–1 giữa pose và box `person`.

## Bằng chứng

- **Ảnh phụ trách:** `d22_wa06.jpg`–`d22_wa10.jpg` (OMS); `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` (Pose).
- **Mã annotation (`work/after/`):**
  - OMS: `27536920911a2cff-b1` (`wa06`), `22da5db6e05d25b9-b1` (`wa07`), `2e0451039b057f52-b1..b3` (`wa08`), `bfbfd55b1e3ce714-b1..b2` (`wa09`), `97140d707cb88cbb-b1..b2` (`wa10`).
  - Pose: `2e0451039b057f52-p1..p2` (`wa08`), `bfbfd55b1e3ce714-p1` (`wa09`), `a227a59d85cedf62-p1` (`wa13`), `693a2f20979fcd5f-p1` (`wa20`).
- **Tệp xuất và kiểm tra:**
  - `exports/before/oms.xml`, `exports/before/pose.xml`, `exports/after/oms.xml`, `exports/after/pose.xml`.
  - `qc/qc_form.csv` (mục 2, 3, 6, 7, 8) và `qc/review_log.csv` (các dòng `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa10.jpg`, `d22_wa20.jpg`).
  - Kết quả checker toàn bộ bản `after` (`oms_lab check`): `n_images=20`, `n_boxes=41`, `n_poses=10`, `n_error=0`, `n_review=8` (riêng `2e0451039b057f52-b2` trên `d22_wa08.jpg` còn `R_CHILD_REVIEW_FLAG` đã được reviewer xác nhận giữ nguyên trong `qc/review_log.csv`).
