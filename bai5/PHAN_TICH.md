# Phân tích lỗi: bộ đệm điểm GPS

## 1. \_size và \_capacity sau 6 lần append (mã hiện tại)

| Lần append | \_size | \_capacity | Số tham chiếu chép thêm |
| ---------- | ------ | ---------- | ----------------------- |
| 1          | 1      | 1          | 0                       |
| 2          | 2      | 3          | 1                       |
| 3          | 3      | 3          | 0                       |
| 4          | 4      | 5          | 3                       |
| 5          | 5      | 5          | 0                       |
| 6          | 6      | 7          | 5                       |

Vì sao len ra 7: hàm len đang lấy capacity nên ra 7 thật ra size chỉ có 6

## 2. Chỉ số \_normalize_index cho qua; chỉ số trỏ vào ô dự phòng

các chỉ số hợp lệ cho qua:
chỉ số không âm: 0, 1, 2, 3, 4, 5, 6
chỉ số âm: -6, -5, -4, -3, -2, -1

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

Tổng số lần chép: Với n chẵn, tổng tham chiếu chép thêm bằng n^2 chia cho 4. Khi thêm 10000 điểm, tổng số lần chép là 25000000.
Big-O trung bình: Chi phí khấu hao cho mỗi lần thêm là O(n) (tuyến tính theo số phần tử hiện có), chậm dần khi mảng ngày càng dài

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

Khi thêm 10 điểm (nhân đôi sức chứa): Mảng mở rộng 4 lần ở các mốc 1 -> 2, 2 -> 4, 4 -> 8, và 8 -> 16, chép tổng cộng 1 + 2 + 4 + 8 = 15 tham chiếu.Vì sao 10000 điểm chép 16383 tham chiếu: Mốc mở rộng cuối cùng nâng sức chứa từ 8192 lên 16384
Tổng số phần tử phải chép qua các lần nhân đôi là tổng cấp số nhân từ 1 đến 8192 bằng 16.384 - 1 = 16383

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

Bộ nhớ dự phòng lớn nhất: Ngay sau khi nhân đôi sức chứa từ k lên 2k (đang có k phần tử), số ô trống tối đa là k ô — chiếm 50% tổng sức chứa (tỷ lệ ô dự phòng trên phần tử thật tối đa là 1 : 1)
Sự đánh đổi: Chấp nhận tốn thêm dung lượng bộ nhớ (tối đa 50% vùng nhớ cấp phát lúc vừa mở rộng) để đổi lấy thời gian thêm phần tử trung bình nhanh và ổn định ở mức O(1) khấu hao

## 6. Bộ dữ liệu thử

| Dữ liệu                                | Kết quả mong đợi                       | Sau khi sửa                                       |
| -------------------------------------- | -------------------------------------- | ------------------------------------------------- |
| kiểm tra độ dài mảng rỗng              | độ dài 0 và đọc vị trí đầu tiên bị lỗi | độ dài bằng 0, báo lỗi vượt phạm vi               |
| mảng có 6 phần tử và đọc phần tử thứ 7 | báo lỗi và không trả về gì             | báo lỗi phạm vi                                   |
| thêm 8 phần tử vào mảng rỗng           | độ dài bằng 8, tổng lần chép là 7      | độ dài bằng 8, sức chứa bằng 8 và tổng 7 lần chép |
