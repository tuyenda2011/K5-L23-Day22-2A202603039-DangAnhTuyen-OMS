# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- Nhóm Đặng Anh Tuyền, L2 — ca A (ca sáng), gói `class-a-student`. Manifest [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl) gồm 20 ảnh RGB tổng hợp `d22_wa01.jpg`–`d22_wa20.jpg`, kích thước 960 × 640 px; 10 ảnh gán mới và 10 ảnh hiệu chỉnh từ prelabel. Pose yêu cầu trên 8 ảnh: w01, w03, w04, w05, w08, w09, w13, w20.
- Nguồn SVIRO / DFKI, Renault Zoe, camera hàng ghế sau `sviro_zoe_rear`, seat map [`zoe_rear_v1`](../../config/seat_maps/zoe_rear.json). S3 bên trái ảnh, S4 giữa, S5 bên phải; S1 và S2 không xuất hiện. Seat xác định theo vị trí hông đặt lên ghế, không chỉ dựa vào tâm box. S4 là ghế có thật nhưng không có người ngồi giữa trong bộ ảnh được chọn.
- Giấy phép CC BY-NC-SA 4.0; ghi công SVIRO / DFKI, không sử dụng thương mại, giữ cùng giấy phép nếu phát hành bản chỉnh sửa; không đưa JPEG lớp, prelabel hoặc gold lên fork public. Xem [quy định dữ liệu](../../docs/DATA_USAGE.md) và [giấy phép](../../data/licenses/SVIRO.md). Ảnh là render, không phải hành khách thật. Nguồn không có gold belt đã xác nhận; nhóm gán theo bằng chứng nhìn thấy, không báo accuracy belt hay recall trẻ thật.

## Before/after và ca khó

Số liệu chạy lại bằng `oms_lab normalize`, `check` và `compare` trên bốn XML đã bàn giao, dùng `qc/pack_manifest.jsonl` để đối chiếu mã ảnh và kích thước. Các bản nhãn: [OMS before](../../exports/before/oms.xml), [Pose before](../../exports/before/pose.xml), [OMS after](../../exports/after/oms.xml), [Pose after](../../exports/after/pose.xml).

| Chỉ số | Before | After |
| --- | ---: | ---: |
| Ảnh OMS | 20 | 20 |
| Ảnh trong XML Pose | 8 | 8 |
| Tổng box | 36 | 41 |
| Box person | 19 | 20 |
| Box child_seat | 14 | 15 |
| Box item | 3 | 6 |
| Person có age=child | 3 | 8 |
| Skeleton | 7 | 7 |
| ERROR | 0 | 0 |
| REVIEW | 4 | 8 |

Bản đầu có 3 `R_PENDING` và 1 `R_SCOPE`. Bản cuối có 8 `R_PENDING`, đều là box trẻ đã bật `can_review`; không còn `R_SCOPE` hoặc `R_CHILD_REVIEW_FLAG` trong kết quả checker. Tổng skeleton không đổi do bỏ skeleton sai scope ở w09 và thêm skeleton ở w13. Số box tăng 5 gồm 4 box trẻ (w13, w17, w18, w20) và 1 box ghế trẻ (w15); các đổi lớp không làm tăng số box.

Theo báo cáo của A/B/C và [review log](../../qc/review_log.csv), hai lượt gán OMS độc lập thực hiện trên w08, w11, w13, w15, w17; pose độc lập trên w08, w13, w20. Các bản độc lập gốc và JPEG lớp không nằm trong ZIP tổng hợp, nên không tính IoU/IAA giữa hai lượt hoặc tuyên bố đã xem lại ảnh gốc trong bước tổng hợp. Các quyết định quan sát ảnh dưới đây được dẫn từ reviewer và người gán nhãn.

| Ảnh / annotation | Vấn đề | Xử lý và bằng chứng |
| --- | --- | --- |
| `d22_wa11.jpg` — `865da63d190cf090-b1`, `-b2` (prelabel) | Prelabel dùng S1/S2 ngoài tầm camera | B sửa thành S3/S5 theo seat map; xem báo cáo B. |
| `d22_wa04.jpg` — `7fceb871ac636a18-b2` | Box trẻ chưa bao phần chân nhìn thấy | QC mở rộng box trong biên ảnh; giữ `age=child`, `can_review=true`. |
| `d22_wa05.jpg` — `ccd364e53932983f-b1` | Trẻ bị che, vùng đầu/thân tối; chưa đủ 6 điểm visible đáng tin cậy | QC mở rộng box, bật occluded, `belt=unknown`; giữ OMS, không thêm skeleton; ngoại lệ scope ghi trong log. |
| `d22_wa08.jpg` — `2e0451039b057f52-b3` (bản độc lập B) | Bản độc lập thiếu cờ can_review của trẻ | QC bật cờ trong bản làm việc độc lập, không thay bản bàn giao gốc; bản after có hai skeleton S3/S5. |
| `d22_wa09.jpg` — `bfbfd55b1e3ce714-p1` (before) | Skeleton S3 không khớp box người S5, chỉ 5 visible | QC bỏ skeleton sai, giữ OMS. Ngoại lệ được ghi log; cần bảo đảm người S5 thực sự không đủ scope nếu không vẽ lại. |
| `d22_wa12.jpg`, `d22_wa16.jpg`, `d22_wa19.jpg` | Hộp, túi, ba lô nhầm thành person | QC đổi thành item và bỏ thuộc tính age, belt, can_review không phù hợp. |
| `d22_wa13.jpg` — `a227a59d85cedf62-b3`, `-p1` (after) | Bản chính B thiếu người và pose; A có skeleton độc lập | QC bổ sung box trẻ S3 và skeleton từ bản độc lập sau đối chiếu. |
| `d22_wa15.jpg` — `74ee075b719f8332-b2` (after) | Trẻ S5 nhầm adult, thiếu ghế trẻ riêng | Sửa age=child, bật can_review, thêm child_seat, giữ belt theo bằng chứng reviewer. |
| `d22_wa17.jpg`, `d22_wa18.jpg` — `1de5b86e08166adf-b3`, `a9386ad6dd959ee4-b3` (after) | Thiếu box trẻ S3 | Bổ sung box trẻ; w18 bị che và belt=unknown. |
| `d22_wa20.jpg` — `693a2f20979fcd5f-b3`, `-p1` (after) | Pose S3 sai ghế, thiếu box person | QC bổ sung box trẻ S5, sửa seat của skeleton thành S5 để khớp OMS. |

**Kiểm tra độ đầy đủ pose khi tổng hợp:** after có 7 skeleton, trên 6/8 ảnh pose. w05 và w09 không có skeleton; log đã ghi lý do nêu trên. Ngoài ra `d22_wa03.jpg` có hai box person S3/S5 nhưng chỉ một skeleton S5 (`9a8d59567e9aa209-p1`, 9 visible); box S3 `9a8d59567e9aa209-b2` chưa có skeleton tương ứng và chưa thấy lý do trong review log. Cần reviewer mở JPEG gốc: nếu đủ scope (ít nhất 6 visible và có mốc đầu visible hoặc occluded) thì bổ sung skeleton; nếu không, ghi bằng chứng ngoại lệ. Với w09, cũng cần xác nhận scope của người S5, không suy rằng bộ điểm sai S3 tự chứng minh người S5 không đủ scope. Đây là các điểm cần xác nhận, không phải kết luận từ quan sát ảnh của người tổng hợp.

## QC và quyết định bàn giao

- [Phiếu QC](../../qc/qc_form.csv): 8/8 câu `yes` do Đặng Anh Tuyền ghi, có bằng chứng và người kiểm. Đây là kết quả QC đã bàn giao, không đồng nghĩa tất cả pose đã đủ scope.
- [Review log](../../qc/review_log.csv): 21 dòng vấn đề, 12 `fixed`, 9 `ignored`, 0 `open`, 0 `confirmed`. Trong 9 dòng ignored có ngoại lệ pose w05 và 8 cờ review trẻ hợp lệ. Một số vấn đề được ghi theo các vòng QC trung gian; số liệu before/after cuối lấy trực tiếp từ XML, không suy từ số dòng log.
- Bản after có 0 ERROR; 8 `R_PENDING` tại w04, w05, w08, w13, w15, w17, w18, w20. Giữ `can_review=true` theo guideline, không tắt để giảm cảnh báo. Checker không tự phát hiện người bị bỏ sót hoặc kiểm toàn bộ scope theo ảnh.

**Đề xuất quyết định: HOLD (tạm thời).** Nhóm đã xử lý các vấn đề ghi trong log và bản cuối qua kiểm tra schema; tuy nhiên cần bổ sung xác nhận scope w03/S3 và w09/S5 trước khi đề xuất Release. Không có gold của Coach trong gói nên chưa xác định được tỷ lệ lỗi box hay accuracy thuộc tính, không suy từ 0 ERROR rằng độ chính xác là 100%. Theo rubric, Release cần tỷ lệ lỗi box ≤ 5% và thuộc tính được chấm ≥ 98%; Hold khi tỷ lệ lỗi trên 5% đến 10% hoặc có thuộc tính dưới 98%, hoặc thiếu bằng chứng bàn giao; Rework được ưu tiên nếu lỗi trên 10%, có từ 3 đơn vị cùng kiểu lỗi hoặc bỏ sót/gán sai trẻ trong gold. Sau khi reviewer xác minh các ca pose, cập nhật nhãn/log/phiếu QC nếu cần, chạy lại checker và thống nhất quyết định với nhóm trưởng. Coach quyết định điểm dựa trên gold và hồ sơ.

## Phân công và lệnh chạy lại

| Thành viên | Phần việc |
| --- | --- |
| A — Nguyễn Cao Ngọc Đức — 2A202603178 | OMS chính w01–w10; pose chính w01, w03, w04, w05, w08, w09; OMS độc lập w11, w13, w15, w17; pose độc lập w13, w20. [Báo cáo A](2A202603178_NguyenCaoNgocDuc.md). |
| B — Trần Thọ Lâm — 2A202603025 | Sửa OMS chính w11–w20; pose chính w13, w20; OMS và pose độc lập w08. [Báo cáo B](2A202603025_TranThoLam.md). |
| C — Đặng Anh Tuyền — 2A202603039 | Nhóm trưởng/QC: nhận và gộp nhãn, review, sửa lỗi, phiếu QC và review log. [Báo cáo C](2A202603039_DangAnhTuyen.md). |
| D — Lê Trung Tá — 2A202603213 | Tổng hợp số liệu, ca khó, đối chiếu hồ sơ, ghi các ca pose cần xác nhận và đề xuất bàn giao. [Báo cáo D](2A202603213_LeTrungTa.md). |

Danh sách chính thức: [TEAM.md](../../TEAM.md). Lệnh chạy từ gốc repo với môi trường Python đã cài dependency theo README. Với máy đã cài gói lớp, có thể thay `qc/pack_manifest.jsonl` bằng `work/images.jsonl` theo hướng dẫn lab; khi chỉ có hồ sơ bài nộp, manifest QC đủ để kiểm XML nhưng không kiểm được nội dung JPEG.

```powershell
python -m oms_lab normalize --input exports/before --manifest qc/pack_manifest.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest qc/pack_manifest.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Nguồn tổng hợp: hướng dẫn lab, guideline, rubric, manifest, XML before/after, báo cáo A/B/C và hai CSV QC. Có sử dụng ChatGPT hỗ trợ đọc hồ sơ, chạy lại checker và soạn bản dự thảo tổng hợp; thành viên D và nhóm trưởng cần kiểm nội dung, xác nhận phần việc và quyết định cuối trước khi nộp.
