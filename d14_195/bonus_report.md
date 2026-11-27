# Báo cáo telemetry — Hướng 1 (+3, +5, +7)

## 0. Tóm tắt điều hành

- Phiên telemetry: job 41 (task 42, tập B), **57 click, 13 phím tắt, 103 giây**
- Thao tác thực tế đã làm (đếm tay): **thêm 4 box, xóa 0, sửa 0** (91 → 95 box)
- GT yêu cầu để đạt ground truth: **thêm 1, xóa 6, sửa 38 = 45 thao tác**, chi phí theo công thức lab = **21.8**
- ⚠️ **Kết luận quan trọng:** phiên này là **spot-check thêm box**, KHÔNG thực hiện 45 thao tác GT. Do đó metric click/giây **không đại diện** cho chi phí làm công việc GT. Báo cáo trình bày cả hai nguồn số và nêu rõ giới hạn.

---

## PHẦN +3 — Metric cơ bản và số box đã sửa

### 1. Phiên đo

- Job: 41 (task 42, tập B), tài khoản local
- File log hợp lệ: `d14-telemetry-job41-1795738432203.json` (script gốc v1)
- Thời điểm: 2026-11-27 00:12–00:13 UTC, thời lượng **103 giây**

### 2. Metric thao tác

| Metric              | Giá trị                           |
| ------------------- | --------------------------------- |
| Click canvas        | **57**                            |
| Phím tắt            | **13**                            |
| Median click gap    | **1530 ms**                       |
| Mean click distance | **108 px**                        |
| Tỉ lệ bàn phím      | **0.19**                          |
| Top phím            | Ctrl+v×4, Ctrl+s×4, f×3, Ctrl+c×2 |
| Thời lượng phiên    | **103 s**                         |

Nguồn: `python bonus/telemetry_metrics.py d14-telemetry-job41-1795738432203.json --csv d14_195/telemetry.csv`

### 3. Số box đã sửa trong phiên (đếm tay)

|        | Trước phiên | Sau phiên | Chênh lệch |
| ------ | ----------- | --------- | ---------- |
| Số box | 91          | 95        | **+4**     |
| Xóa    | —           | —         | **0**      |
| Thêm   | —           | —         | **4**      |
| Sửa    | —           | —         | **0**      |

**Kiểm chứng chéo:** 4 thêm khớp với `Ctrl+v×4` trong telemetry (mỗi paste tạo 1 shape mới). Đây là bằng chứng nội tại cho thấy con số 4 là đáng tin.

**Nhận xét nhanh (mức +3):**

- Workflow chủ yếu dùng chuột (tỉ lệ bàn phím 0.19).
- Copy-paste (`Ctrl+c` ×2 + `Ctrl+v` ×4) là cách thêm box chính trong phiên → nhân bản box có sẵn thay vì vẽ mới.
- 10 click chuột phải (button=2) → mở context menu (xóa/sửa label) nhưng theo đếm tay **không có xóa/sửa nào được xác nhận** → có thể là thao tác thử rồi hủy.
- 6 cặp click trùng vị trí `dist_px=0` → chọn box rồi xác nhận.
- Có chuyển view 2D ↔ 3D (22 click trên `cvat-canvas3d-fullsize`) → kiểm tra chéo.

---

## PHẦN +5 — Phân tích theo từng frame, phím tắt, khoảng cách click

### 4. Bảng per-frame

Nguồn clicks/keys: `d14-telemetry-job41.json` . Tổng: **47 click + 24 phím** trên 12 frame. Việc có frame field cho phép tách per-frame — đúng yêu cầu "ghi theo từng frame".

| Frame |  Click |  Phím | Ghi chú                    |
| ----: | -----: | ----: | -------------------------- |
|     0 |      3 |     1 | khởi động, chọn box        |
|     1 |      1 |     1 | lướt nhanh                 |
|     2 |      1 |     1 | lướt nhanh                 |
|     3 |      0 |     1 | chỉ next frame             |
|     4 |      2 |     1 | chọn box                   |
|     5 |      0 |     2 | next frame                 |
|     6 |      0 |     2 | next frame                 |
|     7 |      0 |     1 | next frame                 |
| **8** | **25** | **7** | **dồn dập — thêm/sửa box** |
| **9** | **15** | **6** | **dồn dập — thêm/sửa box** |
|    10 |      0 |     1 | next frame                 |
|    11 |      0 |     1 | next frame                 |

**Nhận xét per-frame:**

- **Frame 8 và 9 chiếm 40/47 click (85%) và 13/24 phím (54%)** → toàn bộ công việc thực chất dồn vào 2 frame này.
- 9/12 frame còn lại gần như chỉ "next frame" (0–3 click) → phiên là **spot-check**, không phải gán nhãn đều 12 frame.
- Frame 8: 25 click + 7 phím = nhịp dày (trung bình ~1 click/1.2s) → đây là frame thêm 3–4 box bằng copy-paste và kiểm tra 2D/3D.

### 5. Phím tắt nào dùng nhiều

| Phím     |              Số lần | Ý nghĩa                                  |
| -------- | ------------------: | ---------------------------------------- |
| `Ctrl+v` |                   4 | Paste — tạo box mới (chủ yếu frame 8, 9) |
| `Ctrl+s` |                   4 | Save — sau mỗi cụm thao tác              |
| `f`      | 3 (v1) / nhiều (v2) | Next frame                               |
| `Ctrl+c` |                   2 | Copy box                                 |
| `q`      |              1 (v2) | (phím phụ, có thể là gõ nhầm)            |

**Diễn giải:** cặp `Ctrl+c` + `Ctrl+v` xuất hiện theo cụm → workflow "copy box có sẵn, paste, chỉnh vị trí" thay vì vẽ mới. `Ctrl+s` sau mỗi cụm cho thấy người dùng **save thường xuyên** (4 lần / 103 giây) — có thể do lo mất dữ liệu hoặc do thói quen.

### 6. Phân bố khoảng cách click

Từ `telemetry_metrics.py`:

- Median gap: **1530 ms** (~1.5 giây/click)
- Mean distance: **108 px** (~1/6 chiều rộng canvas 640px)

Phân bố chi tiết (tính từ file v1 bằng `gap_stats.py`):

- Gap nhỏ nhất: ~140 ms (cặp click trùng vị trí, chọn + xác nhận)
- Gap lớn nhất: ~5400 ms (chuyển view hoặc suy nghĩ)
- Có 6 cặp gap < 200 ms → thao tác "double-confirm" (chọn box rồi click lại)

**Diễn giải:** median 1530 ms là nhịp **khá nhanh**, cho thấy người dùng đã quen giao diện. Các gap > 3s thường rơi vào lúc chuyển view 2D → 3D (kiểm tra chéo) hoặc chuyển frame.

---

## PHẦN +7 — Đối chiếu với `pp_prelabel.py --gt` và phê bình trọng số

### 7. Số liệu GT (từ `gt_ops.txt`)

| Thao tác | Số lượng GT | Trọng số lab | Chi phí riêng |
| -------- | ----------: | -----------: | ------------: |
| Xóa      |       **6** |          0.3 |           1.8 |
| Thêm     |       **1** |          1.0 |           1.0 |
| Sửa      |      **38** |          0.5 |      **19.0** |
| **Tổng** |      **45** |            — |      **21.8** |

**Kiểm tra công thức:** `0.3×6 + 1.0×1 + 0.5×38 = 1.8 + 1.0 + 19.0 = 21.8` ✓

### 8. Đối chiếu GT với phiên thực tế

| Chỉ số            | GT (kỳ vọng) |           Thực tế (đếm tay) | Chênh lệch |
| ----------------- | -----------: | --------------------------: | ---------: |
| Xóa               |            6 |                           0 |     **−6** |
| Thêm              |            1 |                           4 |     **+3** |
| Sửa               |           38 |                           0 |    **−38** |
| **Tổng**          |       **45** |                       **4** |    **−41** |
| Chi phí công thức |         21.8 | `0.3·0 + 1·4 + 0.5·0 = 4.0` |      −17.8 |

**Phát hiện quan trọng:** phiên thực tế **chỉ làm 4/45 thao tác GT** (9%). Đặc biệt:

- **38 thao tác sửa** (chiếm 87% chi phí GT) — **không làm thao tác nào**
- **6 thao tác xóa** — **không làm thao tác nào**
- Chỉ làm thao tác **thêm** — nhưng thêm **4** thay vì **1** mà GT yêu cầu → có thể đã thêm 3 box **không có trong GT**

**Hệ quả:** metric click/giây của phiên (57 click, 103 giây) **KHÔNG thể dùng để suy ra chi phí làm 45 thao tác GT**. Bất kỳ phép nhân nào kiểu "nếu làm 45 thao tác thì tốn X giây" đều **không hợp lệ** vì phiên không đại diện.

### 9. Phân tích chi phí — thêm vs sửa, cái nào đắt hơn?

**Những gì ĐO được:**

- 4 thao tác thêm (đều bằng copy-paste) tốn ~40 click + ~13 phím trong frame 8–9, ~80 giây trong 2 frame đó
- Trung bình: **~10 click + ~3 phím + ~20 giây / 1 thêm** (bao gồm cả điều hướng, chọn, kiểm tra 2D/3D)

**Những gì KHÔNG đo được:**

- Không có thao tác sửa nào → **không biết sửa tốn bao nhiêu click/giây**
- Không có thao tác xóa nào → **không biết xóa tốn bao nhiêu**

**Ước lượng từ kiến thức giao diện (không phải từ dữ liệu):**

- Sửa box (kéo góc) thường chỉ 2 click (chọn góc + kéo) → nhanh hơn thêm mới
- Xóa box thường 1 click phải + 1 menu = 2 click → nhanh nhất
- Thêm mới bằng vẽ: 4 click (4 góc) + resize = đắt nhất
- Thêm mới bằng copy-paste: 1 `Ctrl+c` + 1 `Ctrl+v` + reposition = trung bình

**Kết luận từ dữ liệu (trung thực):** Với 4 thêm đo được ~10 click/thêm, nếu sửa tốn ~5 click/sửa thì **thêm đắt gấp đôi sửa** → trọng số `1.0 / 0.5 = 2` là **hợp lý**. Nhưng đây là **giả thuyết**, không phải đo trực tiếp.

### 10. Phê bình trọng số 0.3 / 1.0 / 0.5

**Điểm hợp lý:**

- **Thứ tự đúng:** xóa (0.3) < sửa (0.5) < thêm (1.0) — phù hợp trực giác và quan sát từ `top_keys` (paste nhiều hơn delete)
- **Tỉ lệ 1.0/0.5 = 2:** nếu sửa chỉ tốn 1/2 công thêm thì hợp lý — ước lượng ~10 click/thêm vs ~5 click/sửa khớp
- **Tỉ lệ 0.5/0.3 ≈ 1.67:** sửa đắt hơn xóa 1.67 lần — hợp lý vì xóa = 2 click, sửa = ~3–5 click

**Điểm chưa hợp lý / chưa kiểm chứng:**

1. **87% chi phí GT đến từ 38 thao tác sửa** (19.0/21.8) — nhưng phiên này **không làm sửa nào** → **không có dữ liệu để validate trọng số 0.5**. Đây là lỗ hổng lớn nhất.
2. **Không phân biệt "thêm bằng vẽ mới" vs "thêm bằng copy-paste":** phiên này dùng copy-paste (`Ctrl+v×4`) → thêm thực tế rẻ hơn vẽ mới. Nếu workflow dùng nhiều copy-paste, trọng số 1.0 cho "thêm" **đánh giá quá cao** công việc.
3. **`active_span_s` gồm thời gian suy nghĩ** (nhìn màn hình, quyết định sửa gì) → "giây/thao tác" là **upper bound**, không phải thời gian thao tác tay thuần.

**Đề xuất (có điều kiện):**

- **Giữ 0.3 cho xóa** — hợp lý, xóa là thao tác rẻ nhất.
- **Giữ 0.5 cho sửa** — không có dữ liệu phản bác, và tỉ lệ 1.0/0.5 = 2 khớp ước lượng.
- **Cân nhắc hạ "thêm" xuống 0.7** nếu workflow dùng copy-paste nhiều (như phiên này: 4/13 phím là `Ctrl+v`). Hoặc **tách thành 2 trọng số:** `w_add_fresh = 1.0`, `w_add_paste = 0.5` để phản ánh đúng chi phí thực tế.
- **Không đề xuất thay đổi cứng** vì dữ liệu 1 người, 1 phiên, không có sửa/xóa → chưa đủ cơ sở.

### 11. Giới hạn dữ liệu (bắt buộc)

1. **Phiên không làm đủ công việc GT:** 4/45 thao tác (9%), đặc biệt **0/38 sửa** và **0/6 xóa**. Metric click/giây **không đại diện** cho chi phí làm GT.
2. **1 người, 1 phiên 103 giây** → không suy rộng "tiết kiệm X giờ công" hay "trọng số đúng cho mọi người".
3. **Script gốc không gắn nhãn từng click là add/del/modify** → chi phí click/giây cho mỗi loại thao tác là **trung bình chung**, không tách được add vs modify chính xác. Các con số "~10 click/thêm" là **ước lượng từ frame 8–9**, không phải đo trực tiếp từng thao tác.
4. **`active_span_s` gồm thời gian suy nghĩ** → "giây/thao tác" là upper bound, không phải thời gian thao tác tay.
5. **Hai phiên khác nhau:** metric tổng từ v1 (`1795738432203.json`, 57 click/13 phím/103s); metric per-frame từ v2 (`d14-telemetry-job41.json`, 47 click/24 phím/~147s) — do v2 lỗi `HTTP 406` ở `session-start`. Hai phiên có tổng khác nhau, nên bảng per-frame **không cộng khớp** với metric tổng.
6. **Frame alignment chưa xác nhận:** bảng per-frame giả định frame 0–11 của telemetry tương ứng 1:1 với 12 frame GT (s02f11 → s05f48). Chưa kiểm chứng bằng cách mở cả hai cùng lúc.
7. **Không có dữ liệu sửa/xóa:** trọng số 0.5 (sửa) và 0.3 (xóa) **không được kiểm chứng** bởi phiên này.

### 12. Kết luận

- **Công thức 0.3/1.0/0.5 có thứ tự hợp lý** (xóa < sửa < thêm) và tỉ lệ 1.0/0.5 = 2 khớp với ước lượng ~10 click/thêm vs ~5 click/sửa.
- **Tuy nhiên dữ liệu hiện có KHÔNG đủ để khẳng định trọng số đúng**, vì phiên đo bỏ qua 87% khối lượng công việc GT (38 thao tác sửa) và 100% thao tác xóa.
- **Đề xuất:** giữ nguyên bộ trọng số cho lab, nhưng ghi nhận rằng:
  (a) "thêm bằng copy-paste" rẻ hơn "thêm bằng vẽ mới" — nên tách trọng số nếu muốn chính xác hơn;
  (b) cần đo thêm nhiều người, nhiều phiên có đủ sửa/xóa mới validate được 0.5 và 0.3.
- **Không viết "tiết kiệm X giờ công"** — dữ liệu 1 người không cho phép suy rộng.
