# Báo cáo cá nhân Day 22 OMS

Huỳnh Nhật Quang · MSSV 2A202603113 · Nhóm T045 · Vai trò: Người E (reviewer)

## Phần việc phụ trách

- **Phạm vi ảnh:** review toàn bộ 20 ảnh OMS (`d22_wa01`–`wa20`) và 8 ảnh pose (w01, w03, w04, w05, w08, w09, w13, w20).
- **Loại nhãn:** kiểm box `person`, `child_seat`, `item` cùng các thuộc tính seat, age, belt, `can_review`, cờ `occluded`; kiểm skeleton Pose 17 (ID theo phía ảnh, trạng thái điểm, thuộc tính `seat`, điều kiện scope).
- **Nhóm việc:**
  - Cài gói ca sáng `class-a-student`, chạy `preflight`, chốt seat map `zoe_rear_v1` và các quy ước sau calibration cho cả nhóm.
  - Chạy checker trên prelabel và giao danh sách lỗi cho Người C.
  - Gộp export của A, B, C thành `exports/before/` và `exports/after/`; chạy `normalize`, `check`, `compare`.
  - Đối chiếu bản gán độc lập của Người D; soát bằng mắt cả 20 ảnh.
  - Lập `qc/review_log.csv`, `qc/qc_form.csv`, giao việc sửa cho từng thành viên và đề xuất quyết định bàn giao.

## Đóng góp và kiểm chéo

- **Kiểm prelabel:** checker báo 4 vấn đề trên `work_noisy.xml` (wa11 gán S1, wa12 và wa19 thiếu belt, wa14 hai person cùng S3). Tôi gửi danh sách cho C kèm lưu ý rằng checker không bắt được box lệch, sai tuổi hay thiếu người. Bản before của C đã hết cả 4 lỗi.
- **Đối chiếu gán đôi với D:** trên 5 ảnh OMS và 3 ảnh pose, tôi chốt giữ bản 1 ở wa13 (D gán trẻ thành item và sót child_seat), wa17 (D gán ghế trẻ trống thành item), `can_review` của trẻ ở wa15 và wa17. Tôi chọn belt `not_fastened` của D ở wa11.
- **Soát bằng mắt 20 ảnh:** tìm ra các lỗi mà checker không báo:
  - Seat box sai ở wa01 (S5 → S3), wa02 (S3 → S5), wa10 (S4 → S5).
  - Seat pose sai ở wa08, wa09, wa20 (S3 → S5). Nếu không sửa, `verify-submission` sẽ báo lỗi vì skeleton không có box person cùng ghế.
  - wa03: người lớn bật `can_review` thừa.
  Với các ảnh tối (wa05, wa09, wa12, wa16), tôi tăng sáng để xác nhận có người, ghế trẻ hay vật.
- **Kiểm lại bản sửa:** lượt after đầu tiên A và B chưa sửa phần lớn mục. Tôi so tọa độ box và hông của skeleton với vị trí trái/phải ảnh để chỉ ra chỗ còn sai, yêu cầu A (bản a2) và B gửi lại. Bản after cuối khớp seat ở mọi box và skeleton, checker 0 ERROR.
- **Một ca tôi đã giải quyết:** wa13. Bản 1 gán bé ngồi ghế trẻ bên trái là person child S3 kèm child_seat S3 và skeleton; bản D gán chính vùng đó là `item` và không có child_seat. Tôi mở ảnh: thấy rõ mặt, tay, chân của trẻ trong ghế trẻ, nên đây là `person` với `age=child` theo guideline. Gán thành item là lỗi trẻ bị gán sai lớp, thuộc điều kiện Rework của rubric. Tôi giữ bản 1, ghi dòng `ignored` cho bản D trong review log kèm lý do.
- **Quyết định bàn giao:** tôi đề xuất **Hold**. Tỷ lệ lỗi box ước lượng giảm từ 17,1% (before) xuống 4,9% (after), nhưng còn 2 box trẻ chưa bật `can_review` (wa04, wa08) và pose wa05 chưa đủ scope. Điều kiện chuyển sang Release đã ghi trong báo cáo nhóm.

## Bằng chứng

- `qc/review_log.csv`: 26 dòng có lý do và người kiểm; các dòng về wa01, wa02, wa08, wa09, wa10, wa13, wa20.
- `qc/qc_form.csv`: 8 câu QC 4 kèm tên ảnh và mã box (ví dụ `wa01-b1`, `wa04-b2`, `wa08-b2`).
- `exports/before/oms.xml`, `exports/before/pose.xml`, `exports/after/oms.xml`, `exports/after/pose.xml`.
- Checker: `reports/noisy/issues.csv` (prelabel), `reports/before/issues.csv` (0 ERROR, 9 REVIEW), `reports/after/issues.csv` (0 ERROR, 8 REVIEW), `reports/compare/compare.json`.
- Báo cáo nhóm: mục "Before/after và ca khó" và "QC và quyết định bàn giao" trong `report/team/group_report.md`.
