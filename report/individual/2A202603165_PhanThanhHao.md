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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603165/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603165/frames_B.txt --config d14_2A202603165/best_config.json --gt d14_2A202603165/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
