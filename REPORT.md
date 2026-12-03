# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`.
- **Bộ test:** 30 ảnh, gồm 76 `car`, 5 `truck` và 9 `pedestrian`, tổng cộng 90 box nhãn.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do:** dùng danh sách khởi tạo với seed 42, sau đó kiểm tra tính đa dạng của cảnh, góc nhìn, ánh sáng và đối tượng. Tôi thay `d19_047.jpg` bằng `d19_001.jpg` vì `d19_007.jpg` và `d19_047.jpg` gần như cùng một khung hình tại cùng giao lộ. Danh sách vòng 0 có 20 ID khác nhau và các ảnh đều tồn tại trong pool.
- **Quy ước khi gán nhãn:** chỉ gán các xe và người nhìn thấy đủ để xác định lớp; không gán rơ-moóc riêng; xe buýt/shuttle lớn được bỏ qua; ảnh không có đối tượng hợp lệ được duyệt với 0 box. Các ảnh gần giống nhau được gán nhất quán. Ảnh ngược sáng được gán nếu vẫn nhận ra được hình dạng hoặc đèn hậu.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.616 | 0.735 | 0.800 | 0.766 | 0.834 | 0.191 | 0.823 |
| round0 | 20 | 0.723 | 0.804 | 0.822 | 0.813 | 0.880 | 0.550 | 0.739 |
| round1 | 35 | 0.765 | 0.752 | 0.878 | 0.810 | 0.884 | 0.593 | 0.819 |
| round2 | 50 | 0.800 | 0.718 | 0.878 | 0.790 | 0.891 | 0.673 | 0.836 |

AP50 được tính trên cùng bộ test cố định 30 ảnh ở IoU 0,50. Các vòng dùng cùng `yolo26n.pt`, 50 epoch, kích thước ảnh 640 và `freeze=23`.

## 3. Từng vòng active learning

Tất cả ảnh được chọn ở vòng 1 và vòng 2 đều đã được duyệt đầy đủ.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 63 / 0 / 0 / 10 / 4 | Các ảnh được chọn theo độ bất định của model, chủ yếu là cảnh giao thông có nhiều xe hoặc đối tượng nhỏ, dễ nhầm giữa nền đường và vật thể. |
| round2 | 15 / 15 | 41 / 3 / 0 / 2 / 3 | Các ảnh còn lại có độ tin cậy thấp hoặc ít box; nguyên nhân chính là ngược sáng, bóng cây và xe/người ở xa. |

## 4. Phân tích

- So với baseline, mAP50 tăng từ 0.616 lên 0.800 sau round2, tăng 0.184. Recall tăng từ 0.800 lên 0.878, cho thấy model bỏ sót ít hơn. Precision giảm từ 0.735 xuống 0.718, nên model vẫn còn một số dự đoán nhầm.
- Lớp cải thiện nhiều nhất là `truck`: AP50 tăng từ 0.191 lên 0.673. Đây là lớp có ít nhãn nhất trong test, vì vậy các ảnh active learning bổ sung giúp model học rõ hơn nhưng kết quả vẫn nhạy với số lượng mẫu nhỏ. `car` tăng từ 0.834 lên 0.891; `pedestrian` tăng nhẹ từ 0.823 lên 0.836.
- Ở round2, số liệu test có `car`: 25 FP và 5 FN; `truck`: 5 FP và 2 FN; `pedestrian`: 1 FP và 4 FN. Điều này cho thấy lỗi chính còn lại là nhận nhầm một số xe trong cảnh đường phố và bỏ sót người nhỏ hoặc bị che khuất.
- Model chọn ảnh khác với lựa chọn thủ công ở vòng 0: model ưu tiên ảnh có dự đoán không chắc chắn, ảnh có nhiều đối tượng, đối tượng nhỏ, ngược sáng hoặc bị che khuất. Cách chọn này bổ sung các trường hợp khó thay vì chỉ chọn cảnh nhìn rõ.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi hình nên chưa đại diện cho mọi điều kiện giao thông, thời tiết và góc nhìn. Vì vậy kết quả có thể thay đổi trên dữ liệu ngoài bộ test.
- Tôi dừng ở round2 sau khi đã hoàn thành 50 ảnh train và hai vòng active learning. Nếu có thêm hai giờ, tôi sẽ kiểm tra các ảnh có FP/FN cao trong `test_predictions.csv`, rà soát nhãn các trường hợp ngược sáng và thử thêm round3 nếu model còn chọn được ảnh mới.
