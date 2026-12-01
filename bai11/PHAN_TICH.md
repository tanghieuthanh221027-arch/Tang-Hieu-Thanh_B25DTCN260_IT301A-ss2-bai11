
1. Input / Output

| Hàm                                         | Đầu vào (kiểu dữ liệu)          | Trả về khi hợp lệ                                       | Trả về / báo lỗi trong các bẫy                                                                                                        |
| -------------------------------------------- | ------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `discounted_price(price, percent)`         | price : int <br />percent : int     | int: giá sau giảm làm tròn xuống nghìn đồng         | Bẫy 1 : Báo ValueError <br />Bẫy 2 : 99000 , 15 -> 84000<br />Bẫy 3 : nếu sau khi làm tròn < 1000 thì trả về 1000 |
| `apply_discount_in_place(prices, percent)` | prices : list[int]<br />percent : int | None                                                        | Bẫy 1 : Báo ValueError ở phần tử đầu <br />Bẫy 5 : luôn trả về None                                             |
| `discounted_copy(prices, percent)`         | prices : list[int]<br />percent : int | list[int] mới chứa giá sau giảm theo thứ tự | Bẫy 1 : báo ValueError<br />Bẫy 4 : list prices không thay đổi <br />Bẫy 5 : với [] trả về []                      |
| `total_after_discount(prices, percent)`    | prices : list[int]<br />percent : int | int tổng giá sau giảm của mọi sp                 | Bẫy 1 : báo ValueError<br />Bẫy 5 : với [] trả về 0                                                                        |


2. Công thức làm tròn xuống đến nghìn đồng

| Giá gốc | Giảm 15% | Sau làm tròn |
| --------- | --------- | -------------- |
| 259.000   | 220.150   | 220.000        |
| 99.000    | 84.150    | 84.000         |
| 1.500     | 1.275     | 1000           |

3. Hình các list trong bộ nhớ sau mỗi hàm

apply_discount_in_place(prices , percent) , số list trong bộ nhớ : 1 , tên biến prices trỏ tới list ban đầu (bị ghi đè và hàm trả về None)

discounted_copy (prices , percent) , số list trong bộ nhớ : 2 , tên biến prices trỏ tới list ban đầu và preview trỏ tới list mới 

total_after_discount(prices , percent) ,số list trong bộ nhớ : 1 , tên biến prices trỏ tới list ban đầu , biến total là số nguyên không tạo list 

4. Độ phức tạp

| Hàm                        | Thời gian | Bộ nhớ phụ |
| --------------------------- | ---------- | ------------- |
| `discounted_price`        | O(1)       | O(1)          |
| `apply_discount_in_place` | O(n)       | O(1)          |
| `discounted_copy`         | O(n)       | O(n)          |
| `total_after_discount`    | O(n)       | O(1)          |

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè: vì làm như thế sẽ tốn gấp đôi bộ nhớ (hàm discounted_copy tạo 1 list mới)
