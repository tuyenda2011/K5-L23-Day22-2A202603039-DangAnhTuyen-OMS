# Báo cáo cá nhân Day 22 OMS — Đặng Anh Tuyền

**Mã học viên:** 2A202603039  
**Vai trò:** C — Nhóm trưởng, phụ trách kiểm tra chất lượng nhãn (QC)  
**Bộ dữ liệu:** Ca A, gồm 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg`

## Phần việc phụ trách

Phụ trách chia việc, nhận nhãn từ Đức và Lâm, kiểm tra chất lượng và tổng hợp thành bộ nhãn chung. Các vấn đề phát hiện trong quá trình kiểm tra được ghi lại cùng cách xử lý để nhóm theo dõi và Tá có căn cứ viết báo cáo chung.

Sau khi nhận đủ nhãn, đã kiểm số lượng, tên và kích thước ảnh theo gói được phát. Nhãn chính được gộp vào bản chung; nhãn gán độc lập được giữ riêng để đối chiếu. Bản trước sửa nằm trong `exports/before/`, bản sau các vòng sửa nằm trong `exports/after/`. Các tệp bàn giao ban đầu được giữ để theo dõi thay đổi.

## Đóng góp và kiểm chéo

### Kiểm tra và chỉnh sửa nhãn

Đã chạy công cụ kiểm tra bằng môi trường Conda `day08`, đồng thời đối chiếu cả 20 ảnh với các khung nhãn. Việc xem ảnh giúp phát hiện thêm những chỗ công cụ không báo, như đồ vật bị ghi thành người, thiếu khung trẻ và bộ điểm cơ thể chưa khớp ghế.

Những trường hợp đã xử lý gồm:

- **w04, w05:** Chỉnh khung trẻ để bao phần cơ thể nhìn thấy. Với w05, bổ sung dấu bị che và ghi dây an toàn chưa rõ do ảnh tối. Không bổ sung bộ điểm cơ thể vì chưa xác định đáng tin cậy đủ 6 điểm nhìn thấy.
- **w09:** Bỏ bộ điểm cơ thể ghi sai ghế và chỉ có 5 điểm nhìn thấy, giữ khung người trong OMS.
- **w12, w16, w19:** Đổi hộp, túi và ba lô từ nhãn người thành đồ vật; bỏ các thuộc tính tuổi và dây an toàn không phù hợp.
- **w13:** Bổ sung khung trẻ và bộ điểm cơ thể sau khi đối chiếu ảnh với bản gán độc lập của Đức.
- **w15:** Sửa nhãn người ở S5 thành trẻ, bật cờ kiểm tra và bổ sung khung ghế trẻ em riêng.
- **w17, w18:** Bổ sung khung trẻ còn thiếu ở S3. Với w18, đánh dấu bị che và để nhãn dây an toàn chưa rõ.
- **w20:** Bổ sung khung trẻ và đổi ghế của bộ điểm cơ thể thành S5, khớp với vị trí bên phải ảnh.
- **Bản độc lập w08 của Lâm:** Bổ sung cờ `can_review` cho trẻ trong bản làm việc đã kiểm; giữ nguyên tệp bàn giao gốc.

Các chỉnh sửa đã được ghi trong sổ kiểm tra. Những lỗi đã sửa mang trạng thái `fixed`. Các cờ kiểm tra hợp lệ của trẻ mang trạng thái `ignored` và có giải thích đi kèm.

### Kết quả QC mới nhất

Sau khi sửa và xem lại các khung đã thay đổi, đã chạy lại công cụ và so sánh hai phiên bản:

| Nội dung | Trước chỉnh sửa | Sau chỉnh sửa |
| --- | ---: | ---: |
| Số ảnh OMS | 20 | 20 |
| Số ảnh trong tệp Pose | 8 | 8 |
| Số khung đối tượng | 36 | 41 |
| Số bộ điểm cơ thể | 7 | 7 |
| Lỗi công cụ báo | 0 | 0 |
| Cảnh báo | 4 | 8 |

Tám cảnh báo ở bản sau sửa đều là cờ `can_review` của trẻ. Các cờ này được giữ theo hướng dẫn và đã có lý do trong sổ kiểm tra. Số cảnh báo tăng do bổ sung các khung trẻ và sửa nhãn tuổi, không phải còn tám lỗi chưa xử lý.

Phiếu QC đã điền đủ tám mục `yes` theo kết quả kiểm hiện tại. Sổ kiểm tra không còn mục ở trạng thái chờ xử lý hoặc đã xác nhận nhưng chưa sửa. Với các ảnh thiếu sáng, khung được đặt theo phần cơ thể nhìn thấy; các trường hợp không gán thêm điểm cơ thể đã được ghi lý do.

### Hồ sơ bàn giao cho người tổng hợp báo cáo

Đã chuẩn bị đủ ba tệp QC:

- `qc/qc_form.csv`: Kết quả tám câu kiểm tra, bằng chứng và người kiểm.
- `qc/review_log.csv`: Các vấn đề phát hiện, cách xử lý và trạng thái sau kiểm tra.
- `qc/pack_manifest.jsonl`: Danh sách 20 ảnh, trong đó có 8 ảnh yêu cầu gán điểm cơ thể; được tạo bằng lệnh cài gói của bài.

Các tệp trên cùng nhãn trước/sau và số liệu kiểm tra được chuẩn bị để Tá hoàn thiện báo cáo nhóm. Phần việc kiểm và sửa các vấn đề đã ghi nhận trong vòng QC này đã hoàn tất. Trước khi nộp, nhóm còn cần hoàn thiện báo cáo chung, kiểm đủ báo cáo cá nhân và chạy lệnh kiểm toàn bộ hồ sơ bài nộp.

## Bằng chứng

- [Nhãn OMS trước sửa](../../exports/before/oms.xml) và [sau sửa](../../exports/after/oms.xml).
- [Nhãn Pose trước sửa](../../exports/before/pose.xml) và [sau sửa](../../exports/after/pose.xml).
- [Phiếu tám câu QC](../../qc/qc_form.csv).
- [Sổ kiểm tra và xử lý vấn đề](../../qc/review_log.csv).
- [Danh sách dữ liệu bài làm](../../qc/pack_manifest.jsonl).
- Kết quả chạy công cụ được lưu cục bộ trong `reports/before/`, `reports/after/` và `reports/compare/`. Số liệu chính đã được đưa vào bảng trên.
- [Thông tin nhóm](../../TEAM.md) và [phân công trong báo cáo nhóm](group_report.md#phân-công-và-lệnh-chạy-lại).
