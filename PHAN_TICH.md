# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem các bưu cục | str | <stt>. <tên bưu cục>: <số> bưu phẩm | — |
| Nhận bưu phẩm |office_text, code, time_text: str | Đã nhận <MÃ> tại bưu cục <tên> | Kiểm tra đúng thứ tự: Lỗi: Bưu cục phải từ 1 đến <k>; Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số; ... |
| Xem bảng kê chung | str | Danh sách <stt>. <giờ> \| <mã> và Tổng <n> bưu phẩm, <c> phép so sánh | Không có bưu cục / rỗng:... . Không sửa dữ liệu gốc. |
| Xem bưu phẩm trong khung giờ | start_text, end_text: str | Danh sách <stt>. <giờ> \| <mã> | Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00 |
| Thoát | str | Tạm biệt! | Menu khác 1-5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5 |

## 2. Luồng chương trình
1. Khởi tạo offices = make_offices() gồm 3 bưu cục mẫu.
2. Lặp vô hạn:
   - Gọi show_menu() và đọc choice
   - Nếu choice == "1": in số bưu phẩm của từng bưu cục.
   - Nếu choice == "2": nhập bưu cục số, mã bưu phẩm, giờ nhận; gọi add_parcel() trong `try...except ValueError
   - Nếu choice == "3": gọi merge_all(offices), in show_rows(rows) và dòng tổng Tổng <n> bưu phẩm, <c> phép so sánh
   - Nếu choice == "4": nhập giờ bắt đầu, giờ kết thúc; gọi in_window() trong try...except ValueError; nếu rỗng in Không có bưu phẩm trong khung giờ này, ngược lại gọi show_rows(rows)
   - Nếu choice == "5": in Tạm biệt! và break
   - Khác 1-5: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay
GIẢI THUẬT: 
1. Khởi tạo result = [] và total_comparisons = 0
2. Duyệt từng (name, parcels) trong offices:
   - Gọi result, comps = merge_two(result, parcels)
   - Cộng total_comparisons += comps
3. Trả về (result, total_comparisons)

## 4. Quy định cùng giờ
- Trong merge_two(left, right), điều kiện left[i][0] <= right[j][0] dùng dấu <= 
- Do merge_all trộn lần lượt từ bưu cục 1 đến bưu cục k, các bưu phẩm của những bưu cục đứng trước luôn nằm bên left, còn bưu cục đang xét nằm bên right 
- Khi hai bưu phẩm cùng giờ nhận, phần tử ở left (bưu cục đứng trước) luôn được ưu tiên lấy trước, bảo đảm tính ổn định tuyệt đối

## 5. Chi phí khi có k bưu cục
Với k bưu cục, mỗi bưu cục m bưu phẩm:

Số phần tử được chép qua các lần trộn lần lượt là: m + 2m + 3m + ... + km = m * k(k + 1)/2, cỡ O(k^2 * m) (xấp xỉ (k^2 * m)/2).
Cách trộn khác tốn ít hơn: Dùng trộn chia để trị - trộn cặp (bưu cục 1, 2), (3, 4), ... rồi tiếp tục trộn các kết quả lại theo từng tầng. Khi đó tổng chi phí giảm xuống còn O(k * m * log k)