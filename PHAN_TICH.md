# Phân tích lỗi: mã giới thiệu bạn bè

## 1. Chạy tay valid_chars("@B") và valid_chars("A@")

| Lời gọi | Chuỗi | Giá trị trả về |
| ------- | ----- | -------------- |
| 1       | "@B"  | True           |
| 2       | "A@"  | True           |

Hàm hiện tại đang kiểm tra: Hàm hiện tại đang kiểm tra xem có ít nhất một ký tự trong chuỗi thuộc LETTERS + DIGITS hay không

Phần ghép đúng: Đổi or thành and

## 2. Cơ sở của valid_chars

Trả về True có đúng

Nếu đổi cơ sở code == "" thành False mọi chuỗi hợp lệ đi hết qua các ký tự hợp lệ sẽ chạm tới code == "" và nhận False

## 3. Chạy tay count_digit_chars("MOMO100")

Mã hiện tại kiểm tra code[0] in "123456789". Trace lời gọi:

1. count_digit_chars("MOMO100"): 'M' không thuộc "123456789" -> gọi count_digit_chars("OMO100")
2. count_digit_chars("OMO100"): 'O' không thuộc -> gọi count_digit_chars("MO100")
3. count_digit_chars("MO100"): 'M' không thuộc -> gọi count_digit_chars("O100")
4. count_digit_chars("O100"): 'O' không thuộc -> gọi count_digit_chars("100")
5. count_digit_chars("100"): '1' CÓ thuộc "123456789" -> 1 + count_digit_chars("00")
6. count_digit_chars("00"): '0' KHÔNG thuộc "123456789" -> gọi count_digit_chars("0")
7. count_digit_chars("0"): '0' KHÔNG thuộc "123456789" -> gọi count_digit_chars("")
8. count_digit_chars(""): gặp cơ sở code == "" -> trả về 0.

Quay ngược lên:

- count_digit_chars("0") -> 0
- count_digit_chars("00") -> 0
- count_digit_chars("100") -> 1 + 0 = 1
- Các lời gọi phía trên đều cộng thêm 0 -> kết quả cuối cùng là 1.
- Vì chuỗi "123456789" thiếu ký tự "0", nên hai chữ số '0' trong "100" không được đếm.
- Cách sửa: Dùng DIGITS

## 4. Điều kiện độ dài; độ dài biên

Trong is_valid_code, điều kiện viết là len(code) > 6 and len(code) <= 10. Dùng > 6 thay vì >= 6 đã loại bỏ các mã có độ dài đúng bằng 6

Các độ dài biên cần thử: 5, 6, 10, 11

## 5. is_valid_code("") và thứ tự điều kiện

Do Python đánh giá biểu thức logic and theo cơ chế ngắn mạch từ trái sang phải
Nếu đổi thứ tự đưa code[0] in LETTERS lên trước khi chưa kiểm tra len(code) >= 6: Khi gọi is_valid_code(""), Python sẽ đánh giá code[0] trên chuỗi rỗng "" ngay lập tức và gây ra lỗi IndexError: string index out of range

## 6. Bảng thử

| Mã kiểm thử   | Độ dài | Code hiện tại | Kết quả mong đợi | Quy định liên quan |
| ------------- | ------ | ------------- | ---------------- | ------------------ |
| 'MOMO2024'    | 8      | hợp lệ        | hợp lệ           | Đủ 4 quy định      |
| 'MOMO@24'     | 7      | hợp lệ        | không hợp lệ     | Quy định 3         |
| 'MOMO10'      | 6      | không hợp lệ  | hợp lệ           | Quy định 1         |
| 'AB1234'      | 6      | không hợp lệ  | hợp lệ           | Quy định 1         |
| 'MOMO100'     | 7      | không hợp lệ  | hợp lệ           | Quy định 4         |
| '1MOMO23'     | 7      | không hợp lệ  | không hợp lệ     | Quy định 2         |
| 'MOMOVN'      | 6      | không hợp lệ  | không hợp lệ     | Quy định 4         |
| ''            | 0      | không hợp lệ  | không hợp lệ     | Quy định 1 & 2     |
| 'ABCD1'       | 5      | không hợp lệ  | không hợp lệ     | Quy định 1         |
| 'ABCDE1'      | 6      | không hợp lệ  | hợp lệ           | Quy định 1         |
| 'ABCDEFGHI1'  | 10     | không hợp lệ  | hợp lệ           | Quy định 1         |
| 'ABCDEFGHIJ1' | 11     | không hợp lệ  | không hợp lệ     | Quy định 1         |
