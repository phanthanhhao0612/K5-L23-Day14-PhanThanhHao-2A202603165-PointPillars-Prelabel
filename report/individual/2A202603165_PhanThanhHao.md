# Báo cáo Day 14 — Phan Thanh Hảo — 2A202603165

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603165`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ 0.1 lên khoảng 0.3–0.4); `min_points` là tham số phụ, giúp thêm một chút (5–10 điểm).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box **thừa** nhiều hơn hẳn box sót. Cấu hình gốc ra 76 box trên 3 frame trong khi nhãn chuẩn chỉ có 44 (s01f11: 32 vs 19, s04f37: 18 vs 11, s05f06: 26 vs 14). Trên ảnh BEV và ảnh camera, rất nhiều hộp Car/Cyclist đỏ-xanh lá nằm trên bụi cây, dải phân cách và hàng rào ven đường (cam05, cam06, cam07, cam08 của s01f11 và s05f06) — đây là false positive điểm tin cậy thấp. Với `score_thr=0.1` các box này đều lọt qua, và mỗi box thừa tốn 0.3 điểm xóa. Nâng `score_thr` sẽ loại phần lớn chúng; rủi ro là mất vài xe ở xa (mỗi box sót tốn 1.0), nên tôi đoán ngưỡng tối ưu ở mức vừa phải (~0.3) chứ không phải 0.5. `min_points` giúp bỏ các box rất xa/thưa điểm nhưng ít tác dụng với false positive trên bụi cây vì ở đó có nhiều điểm LiDAR.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 33 | 1 | 0 | 10.9 |
| `best_config.json` | 29 | 1 | 0 | 9.7 |

- Tham số đã đổi trong `best_config.json`: `min_points` 0 → 10. `score_thr` giữ 0.1 (0.1 và 0.2 cho cùng chi phí 9.7, sweep lấy giá trị đầu tiên). Các tham số khác giữ như gốc.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```
Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s01f11: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.6 (tốt nhất có thể 3.6)
  s04f37: cấu hình chọn {'score_thr': '0.1', 'min_points': '10'} → 3.1 (tốt nhất có thể 1.6)
  s05f06: cấu hình chọn {'score_thr': '0.1', 'min_points': '10'} → 3.0 (tốt nhất có thể 2.1)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: **Không ổn định.** Khi bỏ s01f11 ra, hai frame còn lại chọn `score_thr=0.5`, và cấu hình đó làm s01f11 tốn 7.6, gấp đôi mức tốt nhất 3.6, vì frame này có nhiều xe/người xa điểm thấp bị lọc mất (mỗi box sót tốn 1.0). Ngược lại s04f37 và s05f06 tốt nhất ở ngưỡng cao hơn (1.6 và 2.1) nhưng cấu hình chung chỉ đạt 3.1 và 3.0. Tôi vẫn chọn `score_thr=0.1, min_points=10` vì nó có tổng chi phí thấp nhất trên cả 3 frame, không frame nào bị tệ hơn cấu hình gốc (3.9→3.6, 3.4→3.1, 3.6→3.0), và `min_points` chỉ bỏ box thưa điểm nên rủi ro làm sót vật thật thấp hơn so với nâng `score_thr`.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603165/compare/s01f11.jpg)

- `scripts/pp_compare.py` báo giảm **11%** công sửa trên tập A (tổng chi phí 10.9 → 9.7; s01f11 3.9→3.6, s04f37 3.4→3.1, s05f06 3.6→3.0).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Đúng về chẩn đoán, sai về tham số.** Đúng là box thừa chiếm gần hết công sửa: cấu hình gốc phải xóa 33 box, chỉ thêm 1 và sửa 0. Nhưng `score_thr` không phải tham số giảm công nhiều nhất: từ 0.1 lên 0.2 chi phí không đổi (10.9), còn từ 0.3 trở lên chi phí *tăng* (12.4 với `min_points=0`) vì số box phải thêm nhảy từ 1 lên 4–10. Các false positive trên bụi cây có điểm tin cậy không thấp hơn xe thật ở xa, nên lọc theo score cắt cả xe thật, và mỗi box sót tốn 1.0, đắt hơn 3 lần một box xóa (0.3). Tham số thực sự giúp là `min_points` (0→10): bỏ được 4 box thừa thưa điểm (xóa 33→29) mà không làm sót thêm box nào. Tôi đã đánh giá thấp `min_points` khi cho rằng box thừa trên bụi cây đều nhiều điểm.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603165/frames_B.txt --config d14_2A202603165/best_config.json --gt d14_2A202603165/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 19 | 4 | 1 | 10.2 |

(GT 307 box, dự đoán 322 box, khớp 303, trên 12 frame. Chi phí = 0.3·19 + 1.0·4 + 0.5·1 = 10.2.)

- Loại box tốn công sửa nhất ở tập B: **box Car thừa**, chiếm 17/19 box phải xóa (5.1/10.2 điểm). Trong đó 12 box là chính **xe thu dữ liệu (ego vehicle)**: mỗi frame model đều ra một box Car có tâm cách LiDAR chỉ 0.4–1.6 m. 5 box Car thừa còn lại nằm ở s01f01; 2 box xóa khác là 1 Pedestrian (s02f52) và 1 Cyclist (s03f58). Tính theo từng box thì **box bị sót** đắt nhất (1.0 điểm/box, gấp hơn 3 lần một box xóa): 4 box phải thêm tốn 4.0 điểm, gồm 3 người đi xe hai bánh (Cyclist) mà model bỏ sót và 1 xe buýt mà model không có lớp Bus để nhận ra. Chỉ có 1 box cần sửa (0.5 điểm).
- Nhận xét: chỉ riêng box ego đã tốn 3.6 điểm (35% chi phí). Lọc box có tâm < 2 m quanh LiDAR trong `postprocess` sẽ bỏ được phần này mà không mất vật thật nào. Chi phí trung bình 0.85/frame trên tập B thấp hơn tập A (9.7/3 ≈ 3.2/frame), một phần vì tập B mới được rà kỹ ở s01f01 (xem Mục 5).

## 5. Giới hạn

- **Chỉ 3 frame để tune.** Leave-one-out cho thấy cấu hình chọn trên 2 frame có thể làm frame thứ 3 tệ gấp đôi (s01f11: 7.6 so với 3.6). Mức giảm 11% trên tập A là đo trên chính dữ liệu đã dùng để chọn, nên lạc quan.
- **Tập B chưa được rà đều tay giữa các frame.** Mọi thay đổi ngoài box ego đều nằm ở s01f01 (s01f01 chi phí 6.3, 11 frame còn lại 0.3–0.6). Ở 4 frame s01f54, s02f26, s03f58, s02f52 vẫn còn nguyên 46 box Cyclist, trong đó 20 box có tâm cao hơn mặt đường >0.4 m và xếp thành hàng dọc lề đường, nhiều khả năng là bụi cây/dải phân cách. Nếu các box đó sai, chi phí thật của tập B sẽ cao hơn 10.2 khá nhiều (mỗi box thừa thêm 0.3), nên số 10.2 là cận dưới.
- **Model KITTI không có Truck/Bus.** PointPillars chỉ ra Car/Pedestrian/Cyclist; xe tải, xe ben, xe buýt (thấy rõ trên camera tập A) chỉ được đổi lớp qua heuristic kích thước (`truck_l_min`, `bus_l_min`), nên lớp Truck/Bus phải sửa tay.
- **Chi phí là công thức, chưa phải thời gian thật.** `0.3·xóa + 1.0·thêm + 0.5·sửa` với ngưỡng IoU 0.3 không tính thời gian thực của từng thao tác (chỉnh hướng/kích thước 3D thường lâu hơn xóa), và box lệch nhưng IoU ≥ 0.3 trong dung sai sẽ không bị tính.
