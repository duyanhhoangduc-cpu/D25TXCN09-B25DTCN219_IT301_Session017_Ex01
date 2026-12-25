# phân tích lỗi màn hình thứ tự giao

## 1. chạy tay mã cũ

Lúc đầu codes_out là bản sao của codes còn minutes_out = minutes nên cùng trỏ
vào list phút gốc. Sau mỗi lượt của vòng ngoài:

| lượt i | codes_out | minutes_out và minutes gốc |
|---|---|---|
| ban đầu | LZ501, LZ502, LZ503, LZ504, LZ505 | 42, 18, 35, 12, 27 |
| 0 | LZ501, LZ502, LZ503, LZ504, LZ505 | 12, 18, 35, 42, 27 |
| 1 | LZ501, LZ502, LZ503, LZ504, LZ505 | 12, 18, 35, 42, 27 |
| 2 | LZ501, LZ502, LZ503, LZ504, LZ505 | 12, 18, 27, 42, 35 |
| 3 | LZ501, LZ502, LZ503, LZ504, LZ505 | 12, 18, 27, 35, 42 |

LZ504 có 12 phút nhưng sau khi xếp nó vẫn ở vị trí 3, còn phút 12 ở vị trí 0.
Vì vậy mã LZ501 bị ghép nhầm với 12 phút.

## 2. lỗi sửa dữ liệu gốc

Dòng minutes_out = minutes làm hai tên cùng trỏ vào một list. Khi đổi chỗ
minutes_out thì minutes gốc cũng đổi theo. codes gốc không đổi vì codes_out =
codes.copy() tạo ra list mới.

## 3. mã không đi cùng thời gian

Dòng đổi chỗ minutes_out chỉ đổi thời gian, không đổi mã tương ứng. Ở bước B4
cần đổi codes_out ở cùng hai vị trí như minutes_out.

## 4. lỗi khi không có đơn

summary gọi delivery_board rồi lấy sorted_codes[0] và sorted_codes[-1].
Khi list rỗng thì IndexError ở summary, delivery_board vẫn trả về hai list rỗng.

## 5. các lỗi và dữ liệu nhỏ nhất

| lỗi | dòng/vị trí | dữ liệu nhỏ nhất làm lộ |
|---|---|---|
| sửa list phút gốc | minutes_out = minutes | codes [A, B], phút [2, 1] |
| mã không đi cùng phút | chỉ đổi chỗ minutes_out | codes [A, B], phút [2, 1] |
| summary lỗi khi rỗng | truy cập phần tử đầu và cuối | codes [], phút [] |

Có 3 lỗi chính. Tóm tắt ghép nhầm mã và phút là hậu quả của lỗi không đổi mã,
không tính là lỗi thứ tư.

## 6. bộ nhớ phụ sau khi sửa

Hàm chép cả hai list nên dùng thêm O(n), khoảng 2n chỗ chứa tham chiếu.
Chấp nhận được vì cần giữ nguyên dữ liệu gốc và tạo ra bảng mới.

## 7. phép so sánh và đổi chỗ với 2.000 đơn

Số phép so sánh là 2.000 x 1.999 / 2 = 1.999.000.
Tối đa đổi chỗ 1.999 lần. Mỗi lượt đổi cả mã và phút vẫn tính là một lần.

## 8. năm bộ dữ liệu thử

| trường hợp | dữ liệu vào | mong đợi và kết quả chạy thật |
|---|---|---|
| rỗng | [], [] | [], []; Không có đơn |
| một đơn | [A], [7] | [A], [7]; gần nhất và xa nhất A (7 phút) |
| hai đơn cùng thời gian | [A, B], [5, 5] | [A, B], [5, 5] |
| đơn gần nhất ở cuối | [A, B, C], [8, 6, 2] | [C, B, A], [2, 6, 8] |
| đã xếp sẵn | [A, B, C], [1, 3, 9] | [A, B, C], [1, 3, 9] |

Kết quả chạy thật khớp với mong đợi ở cả năm trường hợp.
