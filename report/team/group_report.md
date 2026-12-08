# Báo cáo nhóm Day 22 OMS

Nhóm T045 · Lớp K5 L2 · Ca sáng (`class-a`) · Repo `K5-L2-DAY22-T045-OMS`

## Seat map và bộ dữ liệu

- **Ca và gói đề:** ca sáng, gói `class-a-student` do Lab Coach phát. Cài bằng `python -m oms_lab install-pack`. Lệnh đã kiểm SHA-256 của 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg` và sinh `qc/pack_manifest.jsonl`. Ảnh lớp, prelabel và ZIP chỉ để trên máy, không đưa lên fork (`.gitignore` đã loại `data/images/d22_w*.jpg`, `data/prelabels/`, `*.zip`).
- **Phạm vi:** 20 ảnh OMS, trong đó 10 ảnh vẽ mới (w01–w10) và 10 ảnh sửa prelabel `work_noisy.xml` (w11–w20). Pose 17 điểm làm trên 8 ảnh có `pose_required=true`: w01, w03, w04, w05, w08, w09, w13, w20. Người D gán độc lập lần hai trên 5 ảnh OMS (w08, w11, w13, w15, w17) và 3 ảnh pose (w08, w13, w20).
- **Seat map áp dụng:** `config/seat_maps/zoe_rear.json` (`zoe_rear_v1`), camera nhìn băng sau Renault Zoe.

  | Mã | Trạng thái | Quy ước nhóm |
  |---|---|---|
  | S1, S2 | `not_present` | Không gán; gán vào là lỗi `E_SEAT_LAYOUT` |
  | S3 | `observable` | Ghế bên **trái ảnh** |
  | S4 | `observable` | Ghế giữa; trong bộ ảnh của ca không có người hay vật nằm giữa |
  | S5 | `observable` | Ghế bên **phải ảnh** |

  Ghế xác định theo **chỗ hông đặt lên bệ ghế**, không theo đầu hay tay. Item lấy ghế theo chỗ vật nằm.
- **Quy ước chốt sau calibration** (4 ảnh `d22_c01`–`c04`):
  - `belt=fastened` chỉ khi thấy dây chéo vai–hông; thấy vùng ngực mà không có dây thì `not_fastened`; ảnh tối, thiếu căn cứ thì `unknown`.
  - Người nhỏ ngồi ghế trẻ hoặc ghế sơ sinh gán `age=child` và bật `can_review`.
  - Ghế trẻ trống vẫn gán `child_seat`.
  - Pose đánh ID theo phía ảnh: ID chẵn là phải ảnh, ID lẻ là trái ảnh.
- **Dữ liệu và giấy phép:** ảnh render SVIRO (Renault Zoe, RGB), giấy phép **CC BY-NC-SA 4.0**, chỉ dùng cho học tập phi thương mại theo `docs/DATA_USAGE.md` và `data/licenses/SVIRO.md`. Người trong ảnh là người tổng hợp; không suy ra tình huống trẻ bị bỏ quên trong xe từ một ảnh.

## Before/after và ca khó

### Quy trình

1. A (w01–w05), B (w06–w10) và C (sửa prelabel w11–w20) gán trên các task CVAT riêng và export CVAT for images 1.1. Reviewer (E) gộp các phần thành `exports/before/oms.xml` (20 ảnh, 41 box) và `exports/before/pose.xml` (8 ảnh, 10 skeleton), giữ nguyên nhãn và tọa độ.
2. Reviewer chạy checker, đối chiếu với bản gán độc lập của D, rồi soát bằng mắt cả 20 ảnh (tăng sáng các ảnh tối wa05, wa09, wa12, wa16).
3. Các thành viên sửa trên CVAT theo danh sách của reviewer. Reviewer gộp lại thành `exports/after/` và chạy checker, `compare`.

### Kết quả checker

| Lượt | Ảnh | Box | Skeleton | ERROR | REVIEW |
|---|---:|---:|---:|---:|---:|
| Prelabel `work_noisy.xml` | 10 | | | 3 | 1 |
| Before | 20 | 41 | 10 | 0 | 9 |
| After | 20 | 41 | 10 | 0 | 8 |

- Prelabel có `E_SEAT_LAYOUT` (wa11 gán S1), 2 lỗi `E_SCHEMA` thiếu belt (wa12, wa19) và `R_DUP_SEAT` (wa14). C đã sửa hết trước lượt before.
- Bản after còn 6 `R_PENDING` (wa05, wa13, wa15, wa17, wa18, wa20): đây là trẻ trên ghế trẻ, đã bật `can_review`, reviewer xác nhận nhãn đúng. Còn 2 `R_CHILD_REVIEW_FLAG` (wa04, wa08), xem mục QC.

### Lỗi checker không phát hiện, reviewer tìm bằng mắt và đã sửa

| Ảnh | Mã | Before | After | Người sửa |
|---|---|---|---|---|
| wa01 | person b1 | `seat=S5`, nhưng người ngồi trái ảnh và pose là S3 | S3 | A |
| wa02 | person b1 | `seat=S3`, nhưng người ngồi phải ảnh | S5 | A |
| wa03 | person (người lớn cúi người, trái ảnh) | bật `can_review` dù tuổi rõ | tắt `can_review` | A |
| wa10 | item b2 (túi) | `seat=S4`, nhưng vật nằm ghế phải ảnh | S5 | B |
| wa11 | person b2 (S5) | `belt=unknown` dù thấy vai–ngực không có dây | `not_fastened` | C |
| wa08 | pose p2 | skeleton người lớn bên phải gán S3 (hai skeleton cùng S3) | S5 | B |
| wa09 | pose p1 | gán S3, nhưng S3 chỉ có child_seat; người nằm ở ghế phải | S5 | B |
| wa20 | pose p1 | gán S3, nhưng bé ngồi ghế trẻ bên phải | S5 | B |

Ba lỗi seat trên box (wa01, wa02, wa10) là cùng một kiểu lỗi. Ba lỗi seat trên pose sẽ làm `verify-submission` báo lỗi vì skeleton không có box person cùng ghế. Sau khi sửa, mọi box và skeleton đều khớp vị trí trái/phải ảnh, và mỗi skeleton có box person cùng ghế.

### Bất đồng giữa hai lượt gán độc lập

So sánh dùng ghép box theo IoU ≥ 0,5; bản 1 là bản của A/B/C, bản 2 là của D.

| Ảnh | Bất đồng | Reviewer chốt |
|---|---|---|
| wa13 | D gán bé trong ghế trẻ thành `item` và không gán `child_seat` S3 | Giữ bản 1 (person child + child_seat S3). Ảnh cho thấy rõ trẻ ngồi ghế trẻ; gán item là lỗi trẻ bị gán sai lớp |
| wa17 | Bản đầu của D gán ghế trẻ trống bên phải thành `item S3` | Giữ `child_seat S5` của bản 1. Bản D cập nhật cũng đã sửa thành child_seat S5 |
| wa15, wa17 | D để `can_review=false` cho trẻ | Giữ `true` theo guideline |
| wa11 | Belt người S5: `unknown` (bản 1) và `not_fastened` (D) | Chọn `not_fastened` vì vùng vai–ngực nhìn thấy, không có dây |
| wa08, wa11, wa13, wa15, wa17 | Cờ `occluded` lệch | Quy ước: bật khi bị vật khác che hoặc bị cắt khung; giữ bản 1 |
| wa08, wa13 | IoU child_seat 0,81, item 0,75 | Cùng vật, cùng lớp và ghế; giữ box bản 1 |
| Pose wa08, wa13, wa20 | Bản D cập nhật cùng ghế với bản after (trong đó wa20 là S5, khớp lỗi seat reviewer đã chỉ ra ở bản before); lệch vị trí điểm phần lớn dưới 25 px; lệch trạng thái 1 điểm ở wa08 (ID 3) và wa20 (ID 12) | Giữ bản after |

### Pose chưa đủ scope

- **wa05, skeleton S3:** trẻ sơ sinh trong ghế quay ngược, ảnh rất tối. Skeleton có 10 điểm visible nhưng không có mốc đầu nào (ID 1–5 đều `outside`), nên chưa thỏa điều kiện "ít nhất một mốc đầu visible hoặc occluded". Reviewer tăng sáng ảnh vẫn không xác định được đầu bé. Hàm `pose_scope` của checker xếp skeleton này là `OUT_OF_SCOPE` (không có mốc đầu). Nhóm giữ skeleton và box OMS, ghi nguyên nhân và bằng chứng trong `qc/review_log.csv` để Coach đối chiếu.
- **wa09, skeleton S5:** người nằm ngang ghế, đúng 6 điểm visible và 1 mốc đầu (ID 5), vừa đủ ngưỡng scope.

## QC và quyết định bàn giao

- Phiếu QC 4: [`qc/qc_form.csv`](../../qc/qc_form.csv). Câu 1, 2, 3, 5, 6, 7, 8 trả lời `yes`; câu 4 trả lời `no`.
- Review log: [`qc/review_log.csv`](../../qc/review_log.csv), 26 dòng, không còn mục `open`. Gồm 12 `fixed` (8 lỗi sửa ở bản after và 4 lỗi prelabel), 11 `confirmed`, 3 `ignored`.
- Báo cáo checker: `reports/before/`, `reports/after/`, `reports/compare/compare.json`. Các thư mục này được sinh lại bằng lệnh ở mục cuối.

**Ước lượng tỷ lệ lỗi theo kết quả review** (nhóm không có gold; Coach tính chính thức):

| Lượt | Box có lỗi / tổng box | Tỷ lệ | Ghi chú |
|---|---|---:|---|
| Before | 7 / 41 | 17,1% | wa01, wa02, wa10 sai seat (3 lỗi cùng kiểu); wa03, wa04, wa08 sai `can_review`; wa11 sai belt |
| After | 2 / 41 | 4,9% | wa04-b2 và wa08-b2 là trẻ nhưng chưa bật `can_review` |

**Quyết định: Hold.**

Căn cứ, theo thứ tự xét của rubric:
- Không thuộc **Rework**: sau review, tỷ lệ lỗi box ước lượng 4,9% (≤ 10%), không còn 3 lỗi cùng kiểu, không có trẻ bị sót hay gán thành người lớn. Bản before ở mức Rework (17,1% và 3 lỗi seat cùng kiểu); bản after đã giải quyết các lỗi đó.
- Chọn **Hold** thay vì Release vì hồ sơ còn hai điểm chưa đủ căn cứ:
  1. Hai box trẻ wa04-b2 và wa08-b2 chưa bật `can_review` (còn `R_CHILD_REVIEW_FLAG`, câu QC 4 là `no`). Reviewer đã xác nhận đây là trẻ trên ghế trẻ và ghi vào review log.
  2. Pose wa05 chưa đủ scope (`OUT_OF_SCOPE` theo `pose_scope`, thiếu mốc đầu). Ngoài ra belt không có nhãn nguồn để đối chiếu nên Coach duyệt tay.
- **Điều kiện chuyển sang Release:** bật `can_review` cho wa04-b2 và wa08-b2, export lại, chạy checker còn đúng 6 `R_PENDING` đã xác nhận, cập nhật câu QC 4 thành `yes`.

## Phân công và lệnh chạy lại

Phân công chi tiết xem [`TEAM.md`](../../TEAM.md) và báo cáo cá nhân trong `report/team/`.

| Vai trò | Thành viên | Phần việc |
|---|---|---|
| A | Võ Khắc Xuân Nguyên (2A202603122) | OMS w01–w05, pose w01, w03, w04, w05; sửa wa01, wa02, wa03 ở bản after |
| B | Nguyễn Xuân Khánh (2A202603075) | OMS w06–w10, pose w08, w09, w13, w20; sửa wa10 và seat pose wa08, wa09, wa20 ở bản after |
| C | Nguyễn Viết Minh Hoàng (2A202603281) | Sửa prelabel OMS w11–w20; sửa belt wa11 ở bản after |
| D | Vũ Việt Anh (2A202603214) | Gán độc lập lần hai: OMS w08, w11, w13, w15, w17; pose w08, w13, w20 |
| E (reviewer, trưởng nhóm) | Huỳnh Nhật Quang (2A202603113) | Seat map, calibration, chạy checker, đối chiếu gán đôi, review 20 ảnh, phiếu QC 4, review log, gộp bản before/after, quyết định bàn giao |

Lệnh chạy lại từ gốc fork, trong terminal đã kích hoạt `.venv`:

```bash
python -m pip install -r requirements.txt
python -m pytest -q
python -m oms_lab preflight --config config/lab.yaml
python -m oms_lab install-pack --pack "../class-a-student"

# Prelabel
python -m oms_lab normalize --input data/prelabels/work_noisy.xml --manifest work/images.jsonl --out work/noisy
python -m oms_lab check --input work/noisy --out reports/noisy --config config/lab.yaml

# Before / after
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare

# Bàn giao
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Bản before và after được gộp từ các export CVAT của từng task (A, B, C). Việc gộp chỉ nối các thẻ `<image>`, đánh lại `id` và bỏ `<meta>`; không đổi nhãn, thuộc tính hay tọa độ.
