# Báo cáo Day 14 — Nguyễn Bảo Khánh — 2A202603191

- Mã học viên dùng với `--student`: `2A202603191`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`**. Tôi dự đoán tăng từ 0.1 lên khoảng **0.4** sẽ giảm chi phí rõ nhất. `min_points` chỉ giúp thêm một chút (dự đoán 5 tốt hơn 0, còn 10 bắt đầu làm mất box xa thưa điểm).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?):
  - **Box thừa áp đảo.** Cấu hình gốc đo với `ref_A.json` (bán kính 50 m) cho ra 78 xóa, 6 thêm, 10 sửa, chi phí 34.4. Riêng phần xóa đã chiếm 23.4 điểm (~68%). Theo từng frame: s01f44 có 26 xóa / 4 thêm, s03f51 có 32 / 1, s05f03 có 20 / 1. Trên ảnh BEV và camera, phần lớn hộp đỏ (thừa) nằm trên dải bụi cây, hàng rào ven đường và cột. Ở s03f51 có cả chuỗi hộp Cyclist xanh lá dọc hàng rào bên phải. Mỗi frame còn có một hộp Car đè lên chính xe ego ở tâm (~0.5 m).
  - **Box thừa có score thấp hơn box đúng.** Hầu hết box thừa có score 0.3–0.6. Phần lớn box khớp nhãn có score ≥ 0.7. Vì vậy nâng `score_thr` sẽ cắt được nhiều box thừa.
  - **Rủi ro khi nâng ngưỡng quá cao:** có vài box đúng có score 0.33–0.5, chủ yếu ở s01f44. Mất một box đúng tốn +1.0 (phải thêm lại), trong khi xóa một box thừa chỉ tiết kiệm 0.3. Cắt một box đúng phải đổi được khoảng 3–4 box thừa mới có lời. Vì thế tôi đoán mức tối ưu nằm quanh 0.4 thay vì 0.5.
  - **Vì sao `min_points` yếu hơn:** nhiều box thừa có rất nhiều điểm, ví dụ hộp quanh xe ego (~500 điểm) và hộp trên bụi cây gần xe (500–1700 điểm). Ngược lại, một số box đúng ở xa chỉ có 15–25 điểm. Lọc theo số điểm khó tách hai nhóm này, nên ngưỡng cao còn có thể làm mất box đúng.
  - Các box sót (6) là Pedestrian/Cyclist gần xe, một Bus và một Truck. Model KITTI vốn yếu hoặc không có các lớp này, nên không tham số lọc nào trong sweep cứu được chúng.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                |     |      |     |         |
| `best_config.json` |     |      |     |         |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603191/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603191/frames_B.txt --config d14_2A202603191/best_config.json --gt d14_2A202603191/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
|     |      |     |         |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
