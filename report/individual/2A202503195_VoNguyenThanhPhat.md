# Báo cáo Day 14 — Võ Nguyễn Thành Phát - 2A202603195

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `195`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng score_thr
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): box thừa khá nhiều, nhầm lẫn cây/bụi cây thành car/cyclist/pedestrian

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                |  84 |    7 |   9 |    36.7 |
| `best_config.json` |   5 |    9 |   7 |    14.0 |

- Tham số đã đổi trong `best_config.json`: score_thr từ 0.1 -> 0.7
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
    <!-- Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s01f08: cấu hình chọn {'score_thr': '0.7', 'min_points': '0'} → 5.3 (tốt nhất có thể 5.3)
    s02f19: cấu hình chọn {'score_thr': '0.7', 'min_points': '0'} → 4.9 (tốt nhất có thể 4.9)
    s03f34: cấu hình chọn {'score_thr': '0.7', 'min_points': '0'} → 3.8 (tốt nhất có thể 3.8) -->
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình ổn định trên từng frame, không bị nhầm bụi cây/cây nữa vì có score_thr cao nên loại bỏ bớt những vật thể thừa

## 3. Trước/sau (bước 8)

![so sánh](../../d14_195/compare/s02f19.jpg)

- `scripts/pp_compare.py` báo giảm 62% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:
  Dự đoán ở mục 1 là đúng.
  Gốc xóa/thêm/sửa: 21/1/5 -> chi phí là 9.8
  Sau khi cấu hình xóa/thêm/sửa : 3/2/4 -> chi phí 4.9

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_195/frames_B.txt --config d14_195/best_config.json --gt d14_195/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
|   6 |    1 |  38 |    21.8 |

- Loại box tốn công sửa nhất ở tập B: car

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):

  model KITTI không có Bus, tuy có class Truck nhưng không đánh box.Model chỉ dự đoán Car, Pedestrian, Cyclist; lớp Truck có trong nhãn nhưng không được đánh box. Vì vậy xe tải/xe buýt trong dữ liệu sẽ luôn bị sót hoặc bị nhận nhầm thành Car, và phải sửa tay hoàn toàn, mà tuning tham số không khắc phục được

  score_thr cao đánh đổi giữa box thừa và box sót. Ngưỡng 0.7 làm giảm mạnh số box xóa (84 → 5) nhưng số box cần thêm tăng nhẹ (7 → 9), nghĩa là một số vật thể thật bị loại cùng với nhiễu (cây, bụi cây).
