# Báo cáo công việc cá nhân — Day 22 (OMS Annotation Lab)

- **Họ và tên:** Trần Thọ Lâm
- **Mã sinh viên:** 2A202603025
- **Vai trò:** Người gán nhãn B (Annotator B)
- **Ca thực hành:** Ca sáng (`class-a`, dải ảnh `d22_wa01` – `d22_wa20`)

## 1. Phạm vi công việc đã hoàn thành

| Hạng mục | Phạm vi ảnh | Kết quả / Số lượng | Trạng thái |
| :--- | :--- | :--- | :--- |
| Gán & hiệu chỉnh OMS chính | `d22_wa11` – `d22_wa20` (10 ảnh) | 10 ảnh, 19 boxes, `n_error = 0` | Hoàn thành |
| Gán Pose 17 điểm chính | `d22_wa13`, `d22_wa20` (2 ảnh) | 2 ảnh, 1 skeleton, `n_error = 0` | Hoàn thành |
| Gán OMS & Pose độc lập | `d22_wa08` (1 ảnh) | Xuất riêng `independent/oms.xml` và `independent/pose.xml` | Hoàn thành |
| Sửa sau Review (Rework) | `d22_wa11` – `d22_wa20` | Sửa lỗi schema ghế `S1`/`S2` và đồng bộ thuộc tính | Hoàn thành |

## 2. Chi tiết thực hiện & Bằng chứng kiểm tra

### 2.1. Hiệu chỉnh nhãn OMS chính (`d22_wa11` – `d22_wa20`) và Pose (`d22_wa13`, `d22_wa20`)
- Thực hiện hiệu chỉnh trên CVAT local từ gói prelabel `work_noisy.xml` và đối chiếu với `docs/GUIDELINE.md` (sơ đồ ghế `zoe_rear_v1`).
- **Tự kiểm bằng công cụ `oms_lab check`:**
  - `oms.xml` (`d22_wa11`–`d22_wa20`): `{"n_images": 10, "n_boxes": 19, "n_poses": 0, "n_error": 0, "n_review": 0}`.
  - `pose.xml` (`d22_wa13`, `d22_wa20`): `{"n_images": 2, "n_boxes": 0, "n_poses": 1, "n_error": 0, "n_review": 0}`.

### 2.2. Gán nhãn độc lập (`d22_wa08`)
- Gán mới hoàn toàn trên task tách biệt (`Day22_Lam_3A_Indep_OMS_w08` và `Day22_Lam_3B_Indep_Pose_w08`), không tham chiếu nhãn chính của Người gán nhãn A (Đức).
- Đã bàn giao thư mục `B_Lam/independent/` cho QC (Tuyền) trước phiên đối chiếu độ đồng thuận (IAA).

## 3. Các ca khó & Lỗi điển hình đã xử lý

1. **Lỗi sơ đồ ghế `E_SEAT_LAYOUT` trên ảnh `d22_wa11.jpg`:**
   - *Hiện tượng:* Dữ liệu `work_noisy.xml` gán nhãn ghế `S1` và `S2` cho 2 đối tượng trong ảnh (`865da63d190cf090-b1`, `865da63d190cf090-b2`).
   - *Cách xử lý:* Theo cấu hình camera ZOE Rear (`zoe_rear.json`), hàng ghế trước (`S1`, `S2`) không xuất hiện trong khung hình. Đã cập nhật lại thuộc tính `seat` sang đúng vị trí ghế hàng sau (`S3`/`S5`) và chạy lại `oms_lab check` xác nhận `0` lỗi.
2. **Đồng bộ thuộc tính giữa Pose và OMS (`d22_wa13.jpg`, `d22_wa20.jpg`):**
   - *Cách xử lý:* Kiểm tra thứ tự 17 keypoints (ID chẵn bên phải ảnh), đánh dấu trạng thái bị che khuất (`occluded`/`outside`) cho các khớp bị lưng ghế che hoặc vượt khung hình, đồng thời đảm bảo thuộc tính `seat` của skeleton trùng khớp 100% với box `person` tương ứng.