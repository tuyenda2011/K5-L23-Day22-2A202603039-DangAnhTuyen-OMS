# Báo cáo cá nhân Day 22 OMS · Nguyễn Cao Ngọc Đức

Mã học viên `2A202603178` · Lớp L2 · Người gán nhãn A · Ca A

## Phần việc phụ trách

| Phần việc | Phạm vi | Bản xuất sau khi tự kiểm |
| --- | --- | --- |
| OMS chính | `w01–w10` | 10 ảnh, 17 box |
| Pose chính | `w01`, `w03`, `w04`, `w05`, `w08`, `w09` | 6 ảnh, 6 skeleton có đủ 17 ID mỗi bộ |
| OMS độc lập | `w11`, `w13`, `w15`, `w17` | 4 ảnh, 11 box |
| Pose độc lập | `w13`, `w20` | 2 ảnh, 2 skeleton có đủ 17 ID mỗi bộ |

Nhóm dùng ảnh Renault Zoe hàng ghế sau của ca A. Mã `w04` tương ứng `d22_wa04.jpg`. Em tách các task độc lập khỏi task chính để reviewer đối chiếu hai lượt. Vai trò chung được ghi trong [phân công của nhóm](group_report.md#phân-công-và-lệnh-chạy-lại); phạm vi cá nhân được liệt kê trong bảng trên.

## Đóng góp và kiểm chéo

Em rà lại nhãn OMS theo seat map S3–S5 và kiểm thuộc tính `seat` của skeleton cùng box người. Ở `w04`, em ghi riêng box ghế trẻ và box người ngồi cùng ghế S3. Box người có `age=child`, `can_review=true` và `belt=unknown` do thiếu bằng chứng rõ về dây chéo vai–hông.

Hai XML độc lập dành cho Tuyền đối chiếu với lượt gán của Lâm. Kết luận đối chiếu và vòng sửa theo QC của nhóm sẽ dựa trên review log của Tuyền.

## Bằng chứng

- `d22_wa04.jpg`, annotation `7fceb871ac636a18-b2` có cờ `R_PENDING` vì đã bật `can_review` cho box trẻ.
- `d22_wa05.jpg`, annotation `ccd364e53932983f-b1` cần rà trên vùng ghế trái thiếu sáng. XML pose giữ ảnh này để đối chiếu phạm vi.
- `d22_wa09.jpg`, annotation `bfbfd55b1e3ce714-p1` có 5 điểm visible và bị gắn cờ `R_SCOPE`. Skeleton mang `seat=S3`. Bản OMS chính của ảnh có box người ở S5 và box ghế trẻ ở S3, nên cần reviewer đối chiếu người và seat trước khi chốt.
- Checker trên bản xuất phần A ghi 0 ERROR. Bản chính có 4 mục REVIEW và bản độc lập có 3 mục REVIEW. Các số này thuộc phạm vi phần A trước review nhóm.
