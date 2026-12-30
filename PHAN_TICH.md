# Phân tích và thiết kế: phiếu phản biện tự động

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `table_step` | `func`, `table` (list) | List số thứ tự dòng không đạt | Hàm lỗi: ghi dòng đó vào list |
| `compare_step` | `func`, `brute`, `cases` (list) | Số bộ có kết quả khác nhau | Hàm lỗi: tính là 1 bộ sai |
| `side_effect_step` | `func`, `table` (list) | List số thứ tự dòng bị đổi dữ liệu | Hàm lỗi sau khi sửa list: vẫn ghi nhận |
| `decide` | `failed_rows`, `wrong`, `total`, `changed_rows` | Chuỗi `"giữ"`, `"sửa"` hoặc `"loại bỏ"` | Sai hơn một nửa: `"loại bỏ"` |
| `review` | `name` (str), `func`, `brute`, `table`, `cases` (list) | List gồm 5 dòng phiếu phản biện | Tổng hợp lỗi, tác dụng phụ và quyết định |


## 2. Bước 1: đọc hiểu bốn bản AI

| Bản | Từng dòng làm gì | Dự đoán vấp ở bước nào | Kết quả phiếu |
|---|---|---|---|
| A | `sort()` xếp giảm dần trực tiếp trên `sales`, sau đó lấy `k` phần tử đầu. | Bước 4: tác dụng phụ do sửa list ban đầu. | Sửa |
| B | Sao chép list, lặp `k` lần tìm số lớn nhất rồi xóa khỏi list phụ. | Bước 2, 3: lỗi `ValueError` khi `k` lớn hơn số phần tử. | Sửa |
| C | Xếp tăng dần rồi lấy `[-k:]`. | Bước 2, 3: sai thứ tự kết quả và lỗi khi `k = 0`. | Loại bỏ |
| D | Xếp giảm dần trên list mới rồi lấy `k` phần tử đầu. | Không vấp lỗi. | Giữ |

## 3. Bản C: dòng 3 của bảng và lát cắt [-0:]
Dòng 3 của TABLE:

sales = [5, 5, 5]
k = 2
expected = [5, 5]

Bản C thực hiện:
return sorted(sales)[-k:]

Kết quả:
sorted(sales)       # [5, 5, 5]
sorted(sales)[-2:]  # [5, 5]

Dòng 3 đạt vì kết quả đúng yêu cầu.

Bẫy khi k = 0:
sales = [3, 9]
k = 0
sorted(sales)[-0:]

Trong Python, -0 = 0, nên:
sorted(sales)[-0:]  # [3, 9]
Trong khi kết quả đúng phải là [].
Ngoài ra, bản C sắp xếp tăng dần nên dòng 4 và dòng 5 cũng sai thứ tự kết quả.

Cách sửa:
return sorted(sales, reverse=True)[:k]

## 4. Giải thuật side_effect_step và lưu đồ
Ý tưởng: Tạo bản sao danh sách, lưu dữ liệu ban đầu, gọi hàm cần kiểm tra rồi so sánh trước và sau khi gọi.

Các bước thực hiện:

Tạo changed_rows rỗng.

Duyệt từng dòng trong table.

Tạo bản sao data = list(sales).

Sao lưu trạng thái ban đầu vào before.

Gọi func(data, k).

Nếu hàm báo lỗi thì bỏ qua lỗi và tiếp tục kiểm tra.

Nếu data != before, thêm số thứ tự dòng vào changed_rows.

Trả về changed_rows.

Lưu đồ:

          BẮT ĐẦU
              |
     changed_rows = []
              |
       Duyệt từng dòng
              |
       Tạo data = list(sales)
              |
       before = list(data)
              |
        Gọi func(data, k)
              |
         Có báo lỗi?
          /       \
        Có         Không
        |            |
     Bỏ qua          |
        \            /
         So sánh data
          với before
              |
         data != before?
          /       \
        Có         Không
        |            |
   Thêm số dòng      |
        \            /
         Duyệt tiếp
              |
        Hết các dòng?
          /       \
        Chưa       Rồi
         |           |
       Lặp lại   Trả changed_rows
                     |
                  KẾT THÚC

## 5. Nhật ký giữ – sửa – loại bỏ

| Bản | Phần mã | Quyết định | Bằng chứng | Dòng sửa đề xuất |
|---|---|---|---|---|
| A | `sales.sort(reverse=True)` | Sửa | B2 đạt 6/6, B3 sai 0/200 nhưng sửa dữ liệu dòng 4, 5, 6. | Dùng `sorted(sales, reverse=True)`. |
| B | `for _ in range(k)` | Sửa | B2 sai dòng 5, B3 sai 54/200 bộ do `ValueError`. | Dùng `range(min(k, len(rest)))`. |
| C | `sorted(sales)[-k:]` | Loại bỏ | B2 sai dòng 4, 5, 6; B3 sai 128/200 bộ. | Dùng `sorted(sales, reverse=True)[:k]`. |
| D | `sorted(sales, reverse=True)[:k]` | Giữ | B2 đạt 6/6, B3 sai 0/200, không có tác dụng phụ. | Không cần sửa. |

**Kết luận:** Bản D đáp ứng đầy đủ yêu cầu nghiệp vụ nên được giữ lại. Bản A cần sửa tác dụng phụ, bản B cần xử lý trường hợp `k` lớn hơn số phần tử, bản C bị loại bỏ vì sai hơn một nửa số bộ đối chiếu.
