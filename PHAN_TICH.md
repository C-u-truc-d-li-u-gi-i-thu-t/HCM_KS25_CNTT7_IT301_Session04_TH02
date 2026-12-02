# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Trường hợp biên / dữ liệu sai |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Tiền nguyên 1.000.000–10.000.000.000 đồng; lãi suất 0–20%/năm, tối đa 2 số lẻ | Lưu tiền và lãi suất; in `Đã lưu: gửi <tiền>, lãi <xx.xx>%/năm.` | Tiền sai: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`; lãi sai: `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân`. Thông tin cũ chỉ được thay khi cả hai giá trị hợp lệ |
| 2. Số dư sau n tháng | Số nguyên 1–600 | In số dư sau n tháng; lãi tháng = số dư * điểm cơ bản // 120000 | Chưa nhập dữ liệu: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; sai số tháng: `Lỗi: Số tháng phải là số nguyên từ 1 đến 600` |
| 3. Số tháng đạt mục tiêu | Mục tiêu là số tiền nguyên hợp lệ | In số tháng ít nhất để số dư đạt mục tiêu | Đã đạt: 0 tháng. Không tăng: `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`. Quá 600 tháng: `Lỗi: Cần hơn 600 tháng để đạt mục tiêu`. Sai mục tiêu báo lỗi tiền như chức năng 1 |
| 4. Bảng cuối năm | Số năm nguyên 1–50 | In từng dòng `Năm <i>: <tiền>` | Chưa nhập: thông báo yêu cầu chức năng 1; sai năm: `Lỗi: Số năm phải là số nguyên từ 1 đến 50` |
| 5. Thoát | Chọn 5 | In `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` | Menu ngoài 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hiện lại menu |

## 2. Luồng chương trình

Khởi tạo trạng thái tiền gửi và lãi suất chưa có. Mỗi lượt in menu và đọc lựa chọn. Chức năng 1 phân tích cả hai dữ liệu vào biến tạm, chỉ lưu khi cả hai đều hợp lệ. Chức năng 2–4 trước hết kiểm tra trạng thái đã nhập, sau đó đọc tham số, gọi hàm nghiệp vụ và in kết quả. Mọi `ValueError` được chuyển thành dòng `Lỗi: ...` rồi quay về menu. Chức năng 5 kết thúc vòng lặp.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `balance_after` | 0 tháng trả lại số dư hiện tại | Tính lãi một tháng, cộng vào gốc, gọi lại với số tháng giảm 1 | Số tháng nguyên không âm giảm mỗi lần cho đến 0 |
| `months_to_reach` | Số dư >= mục tiêu trả số tháng đã dùng | Tính số dư tháng kế và gọi lại với tháng tăng 1 | Mỗi lần tiến một tháng; nếu lãi tháng bằng 0 thì báo lỗi ngay, nếu chưa đạt sau 600 tháng báo giới hạn |
| `yearly_table` | 0 năm trả danh sách rỗng | Tính số dư sau 12 tháng, đặt vào đầu danh sách rồi gọi lại với năm giảm 1 | Số năm giảm mỗi lần đến 0 |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

`months_to_reach` có tối đa 601 tầng lời gọi: lời gọi ban đầu và tối đa 600 lần tiến tháng. Ở tầng sau tháng thứ 600, hàm kiểm tra đã đạt mục tiêu chưa; nếu chưa thì phát sinh `ValueError` trước khi gọi sâu thêm. Độ sâu này thấp hơn nhiều giới hạn đệ quy mặc định (khoảng 1.000 tầng) của Python, nên tránh `RecursionError`. Trường hợp lãi tháng bằng 0 được nhận diện ngay tại lần tính kế tiếp và không tiếp tục gọi đệ quy.
