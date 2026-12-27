# Phân tích và thiết kế: danh sách chờ nâng hạng Vietnam Airlines

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem danh sách ưu tiên | Không nhập dữ liệu | Dòng `n. mã tên | hạng | điểm điểm | giờ` theo thứ tự ưu tiên | Danh sách rỗng thì không có dòng nào |
| Thêm hành khách | Mã, tên, hạng thẻ, điểm, giờ check-in | `Đã thêm VNxxxx` | Kiểm tra lần lượt mã, trùng mã, tên, hạng, điểm, giờ; in đúng các thông báo của đề |
| Cấp ghế | Số ghế trống dạng chuỗi | `Được nâng hạng:` rồi danh sách k người; `Còn n hành khách chờ` | Số ghế ngoài `1..n` hoặc rỗng; danh sách rỗng |
| Thoát | Chọn `4` | `Tạm biệt!` | Lựa chọn menu khác ngoài `1-4` |

Các trường nhập được bỏ khoảng trắng hai đầu. Mã và hạng được chuẩn hóa; tên chỉ xem chuỗi sau khi bỏ khoảng trắng hai đầu. Dữ liệu sai không làm thay đổi danh sách chờ.

## 2. Luồng chương trình

```text
TẠO waitlist = make_waitlist()
VÒNG LẶP:
  in menu
  đọc choice
  nếu 1: in priority_list(waitlist)
  nếu 2: đọc 5 trường; thử add_passenger; bắt ValueError và in "Lỗi: ..."
  nếu 3: đọc số ghế; thử upgrade; bắt ValueError và in "Lỗi: ..."
  nếu 4: in "Tạm biệt!" và kết thúc
  nếu khác: in thông báo lựa chọn sai
```

## 3. Khóa tuple, chạy tay

Khóa mỗi hành khách là:

```text
(TIER_RANK[hạng], -điểm, giờ, mã)
```

`sorted(waitlist, key=...)` so từng phần từ trái sang phải. Hạng nhỏ hơn đứng trước. Chỉ điểm được đổi dấu để điểm lớn hơn có giá trị khóa âm nhỏ hơn. Giờ dạng `HH:MM` có thể so chuỗi tăng dần; mã cũng tăng dần.

7 hành khách mẫu có khóa:

| Mã | Khóa |
|---|---|
| VN1001 | `(3, -52000, "06:40", "VN1001")` |
| VN1002 | `(1, -88000, "06:55", "VN1002")` |
| VN1003 | `(0, -150000, "07:20", "VN1003")` |
| VN1004 | `(1, -88000, "06:30", "VN1004")` |
| VN1005 | `(2, -61000, "06:10", "VN1005")` |
| VN1006 | `(4, 0, "06:05", "VN1006")` |
| VN1007 | `(1, -120000, "07:05", "VN1007")` |

Thứ tự kết quả: `VN1003, VN1007, VN1004, VN1002, VN1005, VN1001, VN1006`. Hai hàng `VN1004` và `VN1002` hòa điểm và hạng; giờ `06:30` đứng trước `06:55`.

## 4. Hai cách làm sai và kết quả sai

So tên hạng trực tiếp bằng chuỗi tăng dần có thể đưa "Bạc" trước "Bạch kim", "Thường" trước "Vàng", từ đó thứ tự hạng sai và Titan có thể không đứng đúng vị trí.

Nếu dùng `(hạng, điểm, giờ)` với `reverse=True`, mọi tiêu chí đều đảo: hạng "Thường" đứng trước, điểm thấp đứng trước, giờ muộn đứng trước, và mã lớn có thể đứng trước mã nhỏ. Đây là sai vì đề yêu cầu hạng cao trước, điểm cao trước, giờ sớm trước, mã nhỏ trước.

`upgrade` luôn lấy thứ tự từ `priority_list(waitlist)` nhưng không sửa danh sách gốc trước khi tính. Sau khi cấp ghế, nó xóa theo mã và giữ nguyên thứ tự đăng ký của các hành khách còn lại bằng cách lọc `waitlist[:]`.

## 5. Big-O

- `priority_list(waitlist)`: `O(n log n)` do một lần `sorted`; tạo list kết quả mới kích thước `n`; tra `TIER_RANK` tốn `O(1)` trung bình vì dict.
- `upgrade(waitlist, k)`: ưu tiên xếp `O(n log n)`, tạo tập mã cấp ghế `O(k)`, lọc danh sách còn lại `O(n)`; tổng là `O(n log n)`.
- `add_passenger`: kiểm tra trùng và thêm cuối; trùng duyệt `O(n)`, thêm cuối `O(1)` trung bình.
