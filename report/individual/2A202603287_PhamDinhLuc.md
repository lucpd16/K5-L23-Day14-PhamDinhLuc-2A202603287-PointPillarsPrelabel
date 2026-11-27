# Báo cáo Day 14 — Phạm Đình Lực — 2A202603287

- Mã học viên dùng với `--student`: `287`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ 0.1 lên khoảng 0.3–0.4) và `min_points` (tăng từ 0 lên 5–10).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Nhìn ảnh BEV tập A, thấy box thừa rất nhiều — model tạo ra các box confidence thấp không ứng với vật thật, thậm chí còn vẽ box lên chính xe gắn LiDAR (ego vehicle). Box bị sót ít hơn đáng kể. Do đó tăng `score_thr` sẽ loại bỏ được phần lớn box giả confidence thấp, và tăng `min_points` sẽ loại thêm các box ở vùng xa có quá ít điểm LiDAR.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 49 | 1 | 15 | 23.2 |
| `best_config.json` | 43 | 2 | 15 | 22.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` → `0.2`, `min_points` từ `0` → `5`.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s01f45: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 11.5 (tốt nhất có thể 9.5)
    s02f23: cấu hình chọn {'score_thr': '0.1', 'min_points': '5'} → 10.1 (tốt nhất có thể 5.6)
    s04f42: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 6.1 (tốt nhất có thể 3.0)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình **không ổn định** giữa các frame — mỗi lần bỏ ra 1 frame thì 2 frame còn lại chọn một bộ tham số hoàn toàn khác nhau (`0.5/0`, `0.1/5`, `0.4/10`), và khi đánh giá trên frame bị giữ lại thì chi phí đều cao hơn đáng kể so với mức tối ưu của riêng frame đó (ví dụ `s02f23` là `10.1` so với `5.6`; `s04f42` là `6.1` so với `3.0`). Tuy nhiên tôi vẫn chọn `best_config.json` (`score_thr=0.2`, `min_points=5`) vì đây là cấu hình có tổng chi phí thấp nhất trên cả 3 frame (`22.4`), đồng thời giữ ngưỡng `score_thr` ở mức vừa phải để tránh làm tăng mạnh số box bị sót (ở `score_thr=0.4–0.5`, số box phải thêm tăng vọt lên 8–13 box).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_287/compare/s02f23.jpg)

- `scripts/pp_compare.py` báo giảm **3.4%** công sửa trên tập A (từ `23.2` xuống `22.4`, giảm `0.8` điểm chi phí).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng về hướng điều chỉnh nhưng sai về mức tăng `score_thr`**. Cả hai tham số đều tăng (`score_thr`: `0.1 → 0.2`, `min_points`: `0 → 5`) và giúp giảm nhẹ chi phí. Tuy nhiên, việc tăng `score_thr` lên `0.3–0.4` như dự đoán lại làm tổng chi phí **tăng lên** (`23.1–24.2`, cao hơn mức gốc `23.2`). Nguyên nhân là trong công thức chi phí, mỗi box xóa chỉ tốn `0.3` nhưng mỗi box bị lọc nhầm phải thêm lại tốn `1.0` (gấp 3,33 lần): ở `score_thr=0.3–0.4`, số box xóa giảm từ 49 xuống còn 27–39 nhưng số box phải thêm tăng từ 1 lên 5–8 nên không có lợi. Chỉ ở `score_thr=0.2, min_points=5` mới bớt được 6 box thừa (`49 → 43`) trong khi chỉ mất thêm 1 box thật (`1 → 2`, số box sửa giữ nguyên `15`), giúp giảm ròng `6×0.3 - 1×1.0 = 0.8` điểm chi phí.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_287/frames_B.txt --config d14_287/best_config.json --gt d14_287/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 246 | 10 | 54 | 110.8 |

- Loại box tốn công sửa nhất ở tập B: Chi phí lớn nhất đến từ **box thừa (false positive) cần xóa** với 246 box (`246 × 0.3 = 73.8`, chiếm ~66,6% tổng chi phí), tập trung nhiều ở lớp `Car` (243 dự đoán so với 90 GT) và `Cyclist` (103 dự đoán so với 17 GT) do `score_thr=0.2` vẫn còn khá thấp. Kế tiếp là **54 box cần sửa** (`54 × 0.5 = 27.0`, ~24,4%), bao gồm chỉnh lại kích thước/tâm/hướng và đổi lớp sang `Truck` (tập B có 7 `Truck` trong GT nhưng model dự đoán 0 `Truck`). Số box bị sót cần thêm là 10 box (`10 × 1.0 = 10.0`, ~9,0%).

## 5. Giới hạn

- **Tập tune quá nhỏ (3 frame):** 3 frame là quá ít để tìm cấu hình tổng quát; kết quả leave-one-out cho thấy lựa chọn tham số biến động mạnh theo từng frame và dễ overfit, nên khi áp dụng sang 12 frame tập B vẫn sinh ra 246 box thừa.
- **Khác biệt miền dữ liệu KITTI → VF:** Model PointPillars huấn luyện trên KITTI (LiDAR 64 tia, chỉ góc nhìn 90° phía trước phải xoay 4 lượt, chỉ có 3 lớp `Car`/`Pedestrian`/`Cyclist`) nên không nhận biết trực tiếp `Truck`/`Bus` (phải dựa vào ngưỡng kích thước, tập B không bắt được `Truck` nào) và tạo nhiều dự đoán nhiễu ở lớp `Cyclist`/`Car` trên dữ liệu VF.
- **Chi phí chỉ là công thức ước lượng:** Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` giúp so sánh định lượng giữa các cấu hình, chưa phải thời gian hay giờ công sửa nhãn thực tế trên CVAT.
