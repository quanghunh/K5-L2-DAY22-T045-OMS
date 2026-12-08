# Báo cáo cá nhân Day 22 OMS

- Họ tên: Võ Khắc Xuân Nguyên
- MSSV: 2A2020503122
- Nhóm: T045
- Vai trò: Người A, ảnh trống w01–w05, pose trên w01, w03, w04, w05.
- Bộ ảnh: class-a, tiền tố `d22_wa`, ảnh SVIRO tổng hợp của camera Renault Zoe hàng sau.

## Phần việc phụ trách

Tôi phụ trách gán OMS trên `d22_wa01.jpg`–`d22_wa05.jpg` và Pose 17 trên `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`. Công việc gồm gán box, điền thuộc tính person, gán skeleton và sửa nhãn theo phản hồi review.

Trong cả hai bản before và after, phần A có 8 box gồm 6 `person` và 2 `child_seat`; không có box `item`. Bốn ảnh pose chứa 5 skeleton, mỗi skeleton đủ 17 ID, tổng cộng 85 bản ghi điểm.

| Ảnh | Box person | Box child_seat | Skeleton |
|---|---:|---:|---:|
| d22_wa01.jpg | 1 | 0 | 1 |
| d22_wa02.jpg | 1 | 0 | 0 |
| d22_wa03.jpg | 2 | 0 | 2 |
| d22_wa04.jpg | 1 | 1 | 1 |
| d22_wa05.jpg | 1 | 1 | 1 |
| **Tổng** | **6** | **2** | **5** |

Seat map áp dụng là S3 bên trái ảnh, S4 ở giữa và S5 bên phải ảnh; xác định seat theo vị trí hông trên bệ ghế. Nhãn của phần A sử dụng S3 và S5. Mọi ảnh trong phạm vi này có kích thước 960 × 640 pixel theo manifest.

## Đóng góp và kiểm chéo

### Những thay đổi sau review

[Review log](../../qc/review_log.csv) ghi nhận reviewer Huỳnh Nhật Quang và quy phần sửa ở wa01, wa02, wa03 cho người A. Đối chiếu hai XML xác nhận các thay đổi sau:

| Ảnh và đối tượng | Before | After | Kết quả |
|---|---|---|---|
| d22_wa01.jpg, person b1 | `seat=S5`, trong khi pose p1 là S3 | `seat=S3`; tọa độ box giữ nguyên | Box và pose cùng S3. Review log xác nhận người ngồi bên trái ảnh. |
| d22_wa02.jpg, person b1 | `seat=S3`; box `[509.40, 51.96, 947.60, 637.34]` | `seat=S5`; box `[510.38, 51.96, 948.58, 637.34]` | Sửa seat theo nhận định review; hai cạnh x của box dịch sang phải 0,98 px, kích thước box giữ nguyên. |
| d22_wa03.jpg, person ở S3 | `age=adult`, `can_review=true`; đứng thứ hai trong XML | `age=adult`, `can_review=false`; đứng thứ nhất trong XML | Giải quyết cảnh báo `R_PENDING` của người lớn S3 theo review log; box và các thuộc tính còn lại giữ nguyên. |

Tổng cộng có 3 box trên 3 ảnh thay đổi nội dung: 2 thay đổi seat, 1 thay đổi can_review và 1 điều chỉnh tọa độ box. Không thêm hoặc xóa box trong phần A. Các thuộc tính age, belt và occluded của những đối tượng được ghép tương ứng giữ nguyên.

Ở wa03, hai box person đổi thứ tự trong XML. Khi đối chiếu, người S3 được nhận diện theo box và vị trí, tương ứng `before b2 → after b1`; người S5 tương ứng `before b1 → after b2`. Việc đổi số thứ tự này không phải thêm hoặc xóa người.

### Kết quả pose và kiểm tra cấu trúc

Đối chiếu theo từng ảnh và skeleton cho thấy nhãn, seat, tọa độ và trạng thái điểm của cả 5 skeleton thuộc A giữ nguyên giữa before và after. Bốn skeleton đạt `IN_SCOPE`; skeleton wa05-p1 được checker phân loại `OUT_OF_SCOPE` do không có mốc đầu.

| Chỉ số trong phạm vi người A | Before | After |
|---|---:|---:|
| Ảnh OMS | 5 | 5 |
| Box | 8 | 8 |
| Ảnh pose | 4 | 4 |
| Skeleton | 5 | 5 |
| ERROR của checker | 0 | 0 |
| REVIEW của checker | 3 | 2 |

Before có `R_PENDING` ở wa03 và wa05, cùng `R_CHILD_REVIEW_FLAG` ở wa04. After đã hết cảnh báo wa03; hai cảnh báo wa04 và wa05 còn lại. Checker không sinh `R_SCOPE` cho trạng thái `OUT_OF_SCOPE`, vì vậy số REVIEW không bao gồm vấn đề scope của wa05.

Hai chỉnh sửa seat ở wa01/wa02 được xác định bằng đối chiếu và review ảnh; checker vẫn có thể trả 0 ERROR khi seat sai vị trí nhưng nằm trong tập mã ghế hợp lệ. Kết quả 0 ERROR phản ánh các kiểm tra cấu trúc hiện có, chưa xác nhận độ chính xác nhãn theo gold.

### Ca khó và nội dung cần xử lý tiếp

**d22_wa04.jpg, person b2 ở S3:** cả hai XML đều ghi `age=child` và `can_review=false`. Review log xác nhận là trẻ trên ghế trẻ, nhưng ghi nhận reviewer chấp nhận giữ nguyên cờ. Điều này còn lệch với guideline yêu cầu bật can_review cho box trẻ; phiếu QC mục 4 cũng đang trả lời `no`. Cần bật `can_review=true` nếu giữ kết luận age=child, export lại bản after và cập nhật hồ sơ liên quan.

**d22_wa05.jpg, person b2 và pose p1 ở S3:** box giữ `age=child`, `belt=unknown`, `can_review=true`. Review log mô tả ảnh rất tối và reviewer đã tăng sáng để xem trẻ trong ghế trẻ; cờ review được giữ để thể hiện trường hợp cần xem xét.

Skeleton wa05 có 10 điểm visible và 7 điểm outside, trong đó toàn bộ ID 1–5 đều outside. Dù đủ số điểm visible, skeleton thiếu điều kiện về mốc đầu. Hàm `pose_scope` hiện trả `OUT_OF_SCOPE`, trong khi review log gọi ca này là `UNCERTAIN_SCOPE`.

Qua phần sửa nhãn, điểm cần chú ý là kiểm seat giữa OMS và pose, theo dõi cùng đối tượng khi XML đổi thứ tự, và xem xét cả điều kiện mốc đầu khi đánh giá scope. Hai nội dung wa04 và wa05 cần được làm rõ trước khi coi phần A đã hoàn tất review.

## Bằng chứng

### Các tệp nguồn

- [OMS trước sửa](../../exports/before/oms.xml) và [OMS sau sửa](../../exports/after/oms.xml): phạm vi `d22_wa01.jpg`–`d22_wa05.jpg`.
- [Pose trước sửa](../../exports/before/pose.xml) và [Pose sau sửa](../../exports/after/pose.xml): wa01, wa03, wa04, wa05.
- [Review log](../../qc/review_log.csv): các dòng wa01, wa02, wa03 và các nhận định còn lại ở wa04, wa05.
- [Phiếu QC](../../qc/qc_form.csv): mục 3 về seat và mục 4 về age/can_review.
- [Manifest gói](../../qc/pack_manifest.jsonl) và [guideline](../../docs/GUIDELINE.md).
- [Hàm kiểm tra scope và nhãn](../../oms_lab/qc.py).

### Định danh đối tượng để đối chiếu

Các UID dưới đây do bước normalize tạo. Ký hiệu bN/pN dựa trên thứ tự đối tượng trong XML của từng mốc, không phải khóa cố định giữa hai lần export.

| Bằng chứng | UID before | UID after |
|---|---|---|
| wa01 person đổi seat | `4dd4babc76e23466-b1` | `4dd4babc76e23466-b1` |
| wa02 person đổi seat và tọa độ | `3b9f1166138f40e0-b1` | `3b9f1166138f40e0-b1` |
| wa03 person S3 tắt can_review | `9a8d59567e9aa209-b2` | `9a8d59567e9aa209-b1` |
| wa04 person child chưa bật can_review | `7fceb871ac636a18-b2` | `7fceb871ac636a18-b2` |
| wa05 skeleton thiếu mốc đầu | `ccd364e53932983f-p1` | `ccd364e53932983f-p1` |