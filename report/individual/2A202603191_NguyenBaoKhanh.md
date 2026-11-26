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
| Gốc                |  78 |    6 |  10 |    34.4 |
| `best_config.json` |  22 |   15 |   7 |    25.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5` (giữ `min_points = 0`)
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```text
  s01f44: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 11.3 (tốt nhất có thể 11.3)
  s03f51: cấu hình chọn {'score_thr': '0.4', 'min_points': '5'} → 8.8 (tốt nhất có thể 6.4)
  s05f03: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.4 (tốt nhất có thể 7.1)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:
  - **Hướng thay đổi ổn định, giá trị chính xác thì không.** Leave-one-out giữ lại từng frame và chọn cấu hình bằng 2 frame còn lại. Có 2/3 lần nó chọn lại `score_thr=0.5`. Lần bỏ s03f51 thì nó chọn `score_thr=0.4, min_points=5`, vì trên s01f44 + s05f03 hai mức gần như hòa (0.4 cho 18.6, 0.5 cho 18.7). Nhờ vậy s03f51 chỉ đạt 8.8 thay vì 6.4.
  - **Cấu hình chọn bằng leave-one-out vẫn tốt hơn cấu hình gốc trên cả 3 frame:** s01f44 11.3 so với 14.3, s03f51 8.8 so với 10.6, s05f03 7.4 so với 9.5. Tổng leave-one-out là 27.5, so với 25.1 khi tune trên cả 3 frame. Tức là trên frame chưa thấy, mức giảm thực tế ước tính khoảng **20%** (34.4 → 27.5) chứ không phải 27%. Con số 27% có phần lạc quan vì đo trên chính các frame dùng để tune.
  - **Mỗi frame thích một mức khác nhau:** s01f44 và s03f51 tốt nhất ở 0.5, s05f03 tốt nhất ở 0.4 (7.1 so với 7.4). Ở s01f44 (0.2) và s05f03 (0.3), chênh lệch giữa 0.4 và 0.5 còn nhỏ hơn giá của một box bị sót (1.0). Chỉ ở s03f51 chênh lệch mới lớn (2.4), vì frame này có nhiều box thừa score 0.4–0.5 dọc hàng rào và bụi cây.
  - **`min_points` gần như không có tác dụng.** Ở `score_thr=0.5`, cả 0, 5 và 10 cho cùng kết quả. Ở ngưỡng thấp, nó chỉ giảm 0.3–0.9.
  - **Vì sao tôi vẫn chọn `score_thr=0.5, min_points=0`:** (1) mọi lần leave-one-out đều chọn ngưỡng 0.4–0.5 và đều tốt hơn gốc, nên quyết định nâng ngưỡng là đáng tin; (2) 0.5 thắng 2/3 lần leave-one-out và thắng trên tổng 3 frame; (3) giữ `min_points=0` vì đổi tham số này không thay đổi kết quả.
  - **Rủi ro còn lại:** 0.5 là giá trị lớn nhất trong lưới, nên tôi chưa biết ngưỡng cao hơn sẽ tốt hơn hay tệ hơn. Tập A cũng chỉ có 3 frame. Ngoài ra, ngưỡng 0.5 đổi bớt box thừa lấy thêm box sót (thêm tăng từ 6 lên 15), nên ở tập B tôi phải rà kỹ các vật bị sót, nhất là xe hai bánh và xe ở xa.

## 3. Trước/sau (bước 8)

![so sánh s03f51](../../d14_2A202603191/compare/s03f51.jpg)

_Frame s03f51. Bên trái là cấu hình gốc (32 xóa, 1 thêm, 0 sửa → 10.6). Bên phải là `best_config.json` (8 xóa, 4 thêm, 0 sửa → 6.4). Xanh lá là đúng, vàng là cần sửa, đỏ là thừa, xanh dương là bị sót._

- `scripts/pp_compare.py` báo giảm 27% công sửa trên tập A (34.4 → 25.1; s01f44 14.3 → 11.3, s03f51 10.6 → 6.4, s05f03 9.5 → 7.4).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Đúng một phần.** Tôi chọn đúng tham số nhưng đoán sai giá trị tốt nhất.
  - **Đúng: `score_thr` là tham số quyết định và box thừa là nguồn chi phí chính.** Toàn bộ mức giảm đến từ việc nâng `score_thr`. Số xóa giảm từ 78 xuống 22, tiết kiệm 16.8 điểm. Đổi lại số thêm tăng từ 6 lên 15 (+9.0) và số sửa giảm từ 10 xuống 7 (−1.5), nên tổng giảm 9.3. Tôi cũng đoán đúng rằng `min_points` yếu: ở 0.5 nó không đổi gì, ở ngưỡng thấp chỉ giảm tối đa 0.9. Các box sót thuộc lớp model không biết (Bus ở s03f51, Truck ở s05f03) vẫn sót ở mọi cấu hình, đúng như đã đoán.
  - **Sai: tôi đoán 0.4, nhưng 0.5 tốt hơn trên tổng 3 frame (25.1 so với 27.4).** Đi từ 0.4 lên 0.5, số xóa giảm từ 43 xuống 22 (−6.3), số thêm tăng từ 10 lên 15 (+5.0), số sửa giảm từ 9 xuống 7 (−1.0), nên tổng vẫn giảm thêm 2.3. Tôi đã ước lượng quá cao giá của việc mất box đúng. Box đúng có score thấp thường cũng là box lệch cần sửa, nên khi mất nó, người gán nhãn tốn thêm 1.0 nhưng bớt được 0.5 tiền sửa, ròng chỉ khoảng +0.5 chứ không phải +1.0. Ở s01f44 thấy rõ điều này: số sửa giảm từ 5 xuống 3 vì hai box vàng score thấp đã thành box sót (xanh dương).
  - **Ở mức từng frame, dự đoán không sai hẳn:** s05f03 tốt nhất ở 0.4 (7.1 so với 7.4), và leave-one-out cũng có một lần chọn 0.4.
  - **Ảnh s03f51 minh họa đúng cơ chế đã đoán.** Các hộp đỏ trên hàng rào, bụi cây bên phải, ngoài lề đường bên trái và hộp đè lên xe ego ở tâm đều biến mất: số xóa giảm 24 box, tiết kiệm 7.2. Đổi lại, 3 xe thật có score thấp bị lọc mất (hộp xanh dương mới), thêm 3.0. Bus vốn đã sót từ đầu. Tổng chi phí của frame giảm từ 10.6 xuống 6.4.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603191/frames_B.txt --config d14_2A202603191/best_config.json --gt d14_2A202603191/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
|  30 |   12 |  38 |    40.0 |

- Loại box tốn công sửa nhất ở tập B: **hộp Car đã khớp nhưng sai kích thước**, phần lớn là **quá hẹp và quá thấp**.
  - **Theo lớp:** Car chiếm 25.7 trên 40.0 điểm chi phí (~64%), gồm 33 sửa (16.5), 5 thêm (5.0) và 14 xóa (4.2). Đứng thứ hai là Cyclist với 9.5 điểm: 15 box thừa, 3 box sót, 4 box sửa. Sau đó là Truck (3.5) và Bus (1.0).
  - **Theo loại thao tác:** "sửa" tốn nhiều nhất, 38 box tương ứng 19.0 điểm (~48% chi phí). Khác với tập A, nơi box thừa chiếm phần lớn, `score_thr=0.5` đã cắt được phần lớn box thừa (chỉ còn 30 xóa trên 12 frame).
  - **Lý do phải sửa:** trong 38 box cần sửa, có 21 lần lệch chiều rộng, 16 lần lệch chiều cao và 8 lần lệch chiều dài (một box có thể lệch nhiều chiều). Chỉ có 4 lần lệch tâm, 1 lần lệch hướng và 2 lần sai lớp. Với 33 box Car cần sửa, chiều lệch luôn là **nhãn lớn hơn dự đoán**: trung vị rộng hơn 0.23 m, cao hơn 0.11 m, và không có box nào phải thu nhỏ. Model học kích thước xe trên KITTI nên ra hộp nhỏ hơn xe trong dữ liệu VF (nhiều SUV và xe cỡ lớn). Hộp của model thường đúng vị trí và hướng nhưng phải kéo rộng hoặc kéo cao.
  - **Box sót (12)** là Car ở xa (19–39 m), 3 Truck, 1 Bus và 3 Cyclist. Truck và Bus model KITTI không biết, còn Cyclist thì model yếu. Box thừa của Cyclist (15) chủ yếu là các vật ven đường mà model nhầm.
  - **Frame tốn công nhất:** s03f06 (5.9), s04f36 (5.3, có 4 box sót) và s01f59 (5.2, có 8 box sửa).

## 5. Giới hạn

- **Chỉ có 3 frame để tune.** Leave-one-out cho thấy lựa chọn giữa 0.4 và 0.5 chưa ổn định (một lần chọn 0.4). Mức giảm 27% trên tập A được đo trên chính các frame dùng để tune, và ước tính theo leave-one-out chỉ còn khoảng 20%. Ngoài ra, 0.5 nằm ở đầu mút của lưới nên tôi chưa biết ngưỡng cao hơn ra sao.
- **Model học trên KITTI, khác dữ liệu VF.** Model chỉ biết Car/Pedestrian/Cyclist, nên Truck và Bus chỉ có được nhờ luật đổi lớp theo kích thước. Kết quả là ở tập B có 3 Truck và 1 Bus bị sót hoàn toàn. Model cũng nhầm nhiều vật ven đường thành Cyclist, và cho ra hộp Car nhỏ hơn xe thật trong VF (lý do chính của 38 box phải sửa).
- **Sweep chỉ thử `score_thr` và `min_points`.** Hai tham số này chỉ xử lý được box thừa. Ở tập B, chi phí lớn nhất lại là sửa kích thước, và các tham số liên quan như `size_pad_m` chưa được thử.
- **Chi phí là công thức, không phải thời gian sửa thật.** Các trọng số 0.3/1.0/0.5 do người ra đề đặt và chưa được đo. Một box lệch 0.21 m một chiều tính bằng đúng một box lệch cả ba chiều. Vì vậy chi phí 40.0 ở tập B không quy đổi được thành số giờ công tiết kiệm.
- **Tập B chưa có số đo cho cấu hình gốc.** Tôi chỉ đo tập B với `best_config.json`, nên không nói được cấu hình đã tune giảm bao nhiêu % trên tập B. Chi phí mỗi frame của tập B (3.3) thấp hơn tập A (8.4 sau tune), nhưng hai tập khác cảnh nên không so trực tiếp được.
- **Nhãn tham chiếu do một mình tôi sửa, xuất phát từ hộp của model.** Nhãn có thể còn lỗi và bị "neo" theo hộp của model. Ví dụ, những hộp lệch dưới ngưỡng 0.2 m dễ bị giữ nguyên, và khi đó công sửa bị tính thấp hơn thực tế.

**Ghi chú về việc dùng AI:** Tôi dùng trợ lý AI (Claude Code) để chạy các lệnh của lab, điền số liệu từ output của script vào các bảng, kiểm tra lại số liệu và câu chữ, và thực hiện commit/push. Vì vậy các commit có dòng `Co-Authored-By: Claude`. Dự đoán ở mục 1, phần nhận xét và kết luận ở mục 2–3, cùng toàn bộ việc sửa nhãn trên CVAT là do tôi tự làm.
