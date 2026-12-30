# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Input | Output | Trường hợp lỗi |
|---|---|---|---|
| Xem lịch theo tiêu chí | Tiêu chí (str) | Danh sách suất chiếu đã sắp xếp | Sai tiêu chí: Tiêu chí phải là 1, 2 hoặc 3 |
| Đặt vé | Mã suất (str), số vé (str) | Mã suất và số ghế còn lại | Không có suất, hết vé hoặc số vé không hợp lệ |
| Xem suất còn vé | Danh sách suất chiếu | Danh sách suất còn ghế, xếp theo giờ tăng | Không có suất còn vé thì trả danh sách rỗng |
| Thoát | Lựa chọn 4 | Kết thúc chương trình | Không có |

## 2. Luồng chương trình

 Tạo danh sách suất chiếu bằng make_shows().
 Hiển thị menu chính.
 Người dùng chọn chức năng:
  - Chọn 1: Nhập tiêu chí, kiểm tra và sắp xếp lịch chiếu.
  - Chọn 2: Nhập mã suất và số vé, kiểm tra rồi đặt vé.
  - Chọn 3: Lọc các suất còn vé và sắp xếp theo giờ.
  - Chọn 4: Kết thúc chương trình.
 Nếu dữ liệu không hợp lệ, in thông báo lỗi và tiếp tục menu.
 Lặp lại cho đến khi người dùng chọn 4.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Python so sánh các phần tử trong tuple từ trái sang phải.
Nếu phần tử đầu bằng nhau thì tiếp tục so sánh phần tử tiếp theo.
- Tiêu chí 1: (giờ, phòng)
- Tiêu chí 2: (-ghế trống, giờ, phòng)
- Tiêu chí 3: (tên phim, giờ)
Tiêu chí 2 sử dụng số ghế có dấu âm để sắp xếp giảm dần, còn giờ và phòng vẫn tăng dần.

### Chạy tay tiêu chí 2

| Mã suất | Khóa tuple |
|---|---|
| S01 | (-42, "19:30", 3) |
| S02 | (-120, "09:15", 1) |
| S03 | (-42, "09:15", 2) |
| S04 | (0, "21:50", 1) |
| S05 | (-80, "14:00", 2) |
| S06 | (-42, "19:30", 1) |

Thứ tự sau khi sắp xếp:

S02: 120 ghế
S05: 80 ghế
S03: 42 ghế, 09:15, P2
S06: 42 ghế, 19:30, P1
S01: 42 ghế, 19:30, P3
S04: 0 ghế

## 4. Vì sao reverse=True sai

Nếu sử dụng khóa (ghế trống, giờ, phòng) với reverse=True, Python sẽ sắp xếp giảm dần tất cả phần tử trong tuple.
Nhóm 42 ghế sẽ có thứ tự sai:
- S01: 19:30, P3
- S06: 19:30, P1
- S03: 09:15, P2
Trong khi thứ tự đúng phải là:
- S03: 09:15, P2
- S06: 19:30, P1
- S01: 19:30, P3

Vì vậy, cần dùng khóa (-ghế trống, giờ, phòng) để chỉ giảm dần số ghế, các tiêu chí còn lại vẫn tăng dần.

## 5. Big-O, sorted và list.sort()

- sort_shows có độ phức tạp O(n log n) do sử dụng sorted().
- Với 20.000 suất chiếu, mỗi lần sắp xếp thực hiện một lần sorted().
Sự khác nhau:
- sorted(): Trả về một danh sách mới, không làm thay đổi danh sách ban đầu.
- list.sort(): Sắp xếp trực tiếp danh sách ban đầu và trả về None.
Vì yêu cầu không thay đổi lịch gốc nên sử dụng sorted().