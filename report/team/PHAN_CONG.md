# Phân công công việc nhóm — Day 22 OMS

## Phạm vi và nguyên tắc

- Bộ dữ liệu ca A đã giải nén tại thư mục `class-a-student/` ngay trong repo; ảnh nằm trong `class-a-student/data/images/`.
- Có 20 ảnh bài làm `d22_wa01.jpg`–`d22_wa20.jpg`. Trong tài liệu này, `w01` là `d22_wa01.jpg`, các mã còn lại tương tự.
- Gán OMS cho cả 20 ảnh; gán pose 17 điểm trên 8 ảnh `w01, w03, w04, w05, w08, w09, w13, w20` theo scope trong guideline.
- Chỉ Đức và Lâm gán nhãn. Phạm vi gán chính của hai người không trùng nhau. Lượt gán độc lập bắt buộc theo đề được phân riêng bên dưới.
- Tuyền review, kiểm kỹ thuật và QC; Tá tổng hợp tài liệu và kiểm hồ sơ. Khi cần sửa nhãn, người gán phụ trách thực hiện theo kết quả review.
- Calibration trên 4 ảnh `d22_c01`–`d22_c04` do cả nhóm cùng thảo luận trước khi làm; không đưa kết quả calibration vào XML bài nộp.

## A. Nguyễn Cao Ngọc Đức — 2A202603178

**Vai trò: Người gán nhãn A.**

| Công việc | Phạm vi cụ thể |
| --- | --- |
| Gán OMS chính | 10 ảnh `w01–w10`, bắt đầu từ ảnh trống. Gán các lớp và thuộc tính theo `docs/GUIDELINE.md`. |
| Gán pose chính | 6 ảnh `w01, w03, w04, w05, w08, w09`. Kiểm skeleton đúng người và thuộc tính `seat` trùng box OMS. |
| Gán OMS độc lập | 4 ảnh `w11, w13, w15, w17`, gán từ ảnh trong task riêng, không xem nhãn chính của Lâm. |
| Gán pose độc lập | 2 ảnh `w13, w20`, không xem pose chính của Lâm. |
| Sửa sau review | Sửa OMS và pose thuộc phạm vi gán chính sau khi Tuyền chốt vấn đề. |
| Báo cáo cá nhân | Viết `report/team/2A202603178_NguyenCaoNgocDuc.md`, nêu phần đã làm và bằng chứng thực tế. |

**Bàn giao:** lưu và báo Tuyền khi nhãn chính lượt đầu sẵn sàng export before; bàn giao XML gán độc lập riêng trước khi đối chiếu; cung cấp tên ảnh, mã annotation và giải thích ca khó cho Tuyền/Tá. Hoàn tất sửa nhãn trước khi export after.

## B. Trần Thọ Lâm — 2A202603025

**Vai trò: Người gán nhãn B.**

| Công việc | Phạm vi cụ thể |
| --- | --- |
| Gán OMS chính | 10 ảnh `w11–w20`, kiểm và sửa toàn bộ box/thuộc tính từ `data/prelabels/work_noisy.xml` theo ảnh gốc. |
| Gán pose chính | 2 ảnh `w13, w20`, bắt đầu từ ảnh trống. Kiểm skeleton đúng người và thuộc tính `seat` trùng box OMS. |
| Gán OMS độc lập | Ảnh `w08`, gán từ ảnh trong task riêng, không xem nhãn chính của Đức. |
| Gán pose độc lập | Ảnh `w08`, không xem pose chính của Đức. |
| Sửa sau review | Sửa OMS và pose thuộc phạm vi gán chính sau khi Tuyền chốt vấn đề. |
| Báo cáo cá nhân | Viết `report/team/2A202603025_TranThoLam.md`, nêu phần đã làm và bằng chứng thực tế. |

**Bàn giao:** lưu và báo Tuyền khi nhãn chính lượt đầu sẵn sàng export before; bàn giao XML gán độc lập riêng trước khi đối chiếu; cung cấp tên ảnh, mã annotation và giải thích ca khó cho Tuyền/Tá. Hoàn tất sửa nhãn trước khi export after.

## C. Đặng Anh Tuyền — 2A202603039

**Vai trò: Nhóm trưởng, reviewer, kiểm kỹ thuật và QC.**

1. Cài gói dữ liệu bằng `install-pack`, xác nhận đúng ca A, đủ 20 ảnh và 8 ảnh pose; giữ nguyên `qc/pack_manifest.jsonl` do lệnh tạo.
2. Chuẩn bị hoặc phối hợp người có quyền tạo task CVAT: OMS 20 ảnh, Pose 8 ảnh; cấu hình nhãn theo hai tệp `config/cvat_oms_labels.json` và `config/cvat_pose_labels.json`. Bố trí task riêng cho lượt gán độc lập và kiểm quyền sửa/export.
3. Thu export nhãn chính ở cấp task, định dạng CVAT for images 1.1, lưu `exports/before/oms.xml` và `exports/before/pose.xml` trước khi sửa theo review. Giữ XML độc lập riêng để đối chiếu, không trộn vào XML chính.
4. Review trực quan toàn bộ 20 ảnh OMS và 8 ảnh pose theo guideline và seat map `config/seat_maps/zoe_rear.json`; kiểm thiếu người, ghế trẻ, thuộc tính, skeleton và phạm vi pose.
5. Đối chiếu hai lượt OMS trên `w08, w11, w13, w15, w17` và hai lượt pose trên `w08, w13, w20`. Chốt từng bất đồng cùng Đức/Lâm, giao người gán chính sửa và cung cấp kết luận/bằng chứng cho Tá ghi log.
6. Chạy normalize, checker và compare trước/sau; cung cấp lỗi cùng tên ảnh cho Tá. Kiểm lại bằng mắt các mục REVIEW, xử lý `R_CHILD_REVIEW_FLAG` theo đề và xác nhận kết quả sửa.
7. Thu export cuối vào `exports/after/oms.xml` và `exports/after/pose.xml`; kiểm OMS đủ 20 ảnh, Pose đúng 8 ảnh.
8. Trực tiếp hoàn thiện `qc/qc_form.csv`: đủ 8 mục, câu trả lời `yes`, `no` hoặc `N/A`, bằng chứng và người kiểm. Chốt Release/Hold/Rework theo kết quả thực tế; không điền sẵn kết luận.
9. Chạy `strip-metadata`, `verify-submission`; kiểm tệp trước khi commit/push và chuẩn bị tag `day22-submission` tại bản nộp cuối theo `SUBMISSION.md`.
10. Viết `report/team/2A202603039_DangAnhTuyen.md` và cung cấp kết quả chạy lệnh, QC, quyết định bàn giao cho Tá.

**Bàn giao:** bốn XML before/after, manifest gói, phiếu QC và kết quả kiểm thực tế; danh sách bất đồng, quyết định và bằng chứng để Tá tổng hợp báo cáo.

## D. Lê Trung Tá — 2A202603213

**Vai trò: Tổng hợp báo cáo, review log và kiểm hồ sơ bài nộp.**

1. Cập nhật danh sách, mã học viên và phân công trong `TEAM.md`; giữ cấu trúc bảng theo mẫu và để trống hàng thứ 5.
2. Tạo `qc/review_log.csv` từ mẫu, giữ nguyên cột `image,issue,status,reason,reviewer`. Ghi từng vấn đề theo bằng chứng và kết luận do Tuyền/Đức/Lâm cung cấp; dùng trạng thái `open`, `confirmed`, `ignored` hoặc `fixed`.
3. Với lỗi checker, dùng đúng giá trị `file_name` trong `issues.csv` cho cột `image`. Ghi người thực sự kiểm vào `reviewer`; cập nhật `fixed` sau khi Tuyền xác nhận đã sửa.
4. Viết đủ bốn mục của `report/team/group_report.md`: seat map và bộ dữ liệu; before/after và ca khó; QC và quyết định bàn giao; phân công và lệnh chạy lại. Dùng số liệu, kết luận và bằng chứng thực tế do nhóm cung cấp.
5. Đối chiếu danh sách tệp theo `SUBMISSION.md`, kiểm đường dẫn trong báo cáo, UTF-8 và tiêu đề hai CSV; báo Tuyền các phần còn thiếu để hoàn thiện.
6. Thu đủ bốn báo cáo cá nhân, kiểm tên tệp và mã học viên khớp `TEAM.md`; không viết thay nội dung đóng góp cá nhân của các thành viên.
7. Viết `report/team/2A202603213_LeTrungTa.md`, nêu công việc tổng hợp và kiểm hồ sơ đã thực hiện.

**Bàn giao:** `TEAM.md` đã điền, review log, báo cáo nhóm hoàn chỉnh và danh sách kiểm hồ sơ gửi Tuyền trước khi chốt bản nộp.

## Thứ tự phối hợp và điều kiện hoàn thành

| Mốc | Người phụ trách | Điều kiện hoàn thành |
| --- | --- | --- |
| Chuẩn bị | Tuyền; cả nhóm calibration | Đúng gói ca A, task và quyền truy cập sẵn sàng, thống nhất guideline. |
| Gán lượt đầu và độc lập | Đức, Lâm | Hoàn thành đủ phạm vi được giao. Không xem nhãn của người kia trên ảnh overlap trước khi cả hai đã export. |
| Lưu before | Tuyền | Đã lưu hai XML nhãn chính trước khi sửa theo review; giữ riêng bản độc lập. |
| Review và sửa | Tuyền review; Đức/Lâm sửa; Tá ghi log | Đã đối chiếu đủ ảnh overlap, ghi bất đồng và kiểm lại sửa đổi. |
| Lưu after và QC | Tuyền | Đủ hai XML cuối, đã chạy checker/compare, phiếu QC có bằng chứng và quyết định. |
| Hoàn thiện hồ sơ | Tá tổng hợp; mỗi người viết báo cáo cá nhân | Đủ báo cáo nhóm, bốn báo cáo cá nhân, TEAM và hai CSV. |
| Chốt nộp | Tuyền; mỗi thành viên nộp LMS | Chạy kiểm bài nộp, kiểm fork/tag public; mỗi người nộp cùng URL fork theo hướng dẫn lớp. |

Lưu ý: đây là kế hoạch phân công, không phải xác nhận các hạng mục đã hoàn thành. Giữ JPEG lớp, ZIP và các bản gán độc lập phục vụ đối chiếu trên máy; chỉ đưa các tệp cần nộp vào fork public theo `SUBMISSION.md`.
