# Phân tích và thiết kế: lịch sử ví ZaloPay

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem số dư và khoản chi lớn nhất | không | `Số dư: 411.000đ (tính bằng đệ quy, 6 giao dịch)` và `Khoản chi lớn nhất: ZP003 120.000đ` | Lịch sử dài hơn 500 giao dịch: tính bằng vòng lặp, không in khoản chi lớn nhất. Không có khoản CHI: `largest_spend` trả `None`, in `Chưa có khoản chi nào.`. Bằng nhau lấy khoản đứng trước |
| 2. Nạp hoặc chi | Loại (str), số tiền (str) | `Đã ghi ZP007. Số dư: 261.000đ` | Loại sai: `Lỗi: Loại phải là NAP hoặc CHI`; số tiền không phải số nguyên dương (`0`, `-5`, `1.5`, rỗng): `Lỗi: Số tiền phải là số nguyên dương`; chi quá số dư: `Lỗi: Số dư không đủ: còn 261.000đ`. Chi đúng bằng số dư thì được. Lịch sử không đổi khi lỗi |
| 3. Nạp lịch sử dài | không | `Đã nạp lịch sử 20006 giao dịch.` (6 giao dịch mẫu + 20.000 giao dịch giả lập) | Sau đó chức năng 1 dùng vòng lặp, không bị RecursionError |
| 4. Đo đệ quy và vòng lặp | không | Bảng `n \| đệ quy (ms) \| vòng lặp (ms)` với n = 200, 400, 800 và `Đệ quy với 5000 giao dịch: gặp RecursionError` | Nếu đệ quy chạy được thì in `chạy được` |
| 5. Thoát | không | `Đã đăng xuất ví. Tạm biệt!` | không có |
| Menu chính | Lựa chọn (str) | | Không phải 1-5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```
txs = make_txs()
lặp cho đến khi chọn 5:
    in menu chính, đọc lựa chọn
    thử:
        1: balance(txs) -> in số dư và cách tính
           nếu tính bằng đệ quy (<= 500 giao dịch): in thêm largest_spend(txs)
        2: đọc loại, số tiền -> add_tx -> in "Đã ghi <mã>. Số dư: ..."
        3: txs = make_txs() + make_big_txs(20000) -> in số giao dịch
        4: benchmark((200, 400, 800)) -> in bảng; recursion_fails(5000) -> in kết quả
        5: in lời chào, dừng
        khác: in thông báo lựa chọn sai
    nếu gặp ValueError: in "Lỗi: <thông báo>" và quay lại menu
```

## 3. Call stack của net_rec

Hình call stack với 3 giao dịch (a, b, c), các khung chồng lên nhau, khung cuối cùng nằm trên cùng:

```
net_rec(txs, 3)   -> trả 0              (i = 3 = len(txs): trường hợp cơ sở)
net_rec(txs, 2)   -> chờ: giá trị c + net_rec(txs, 3)
net_rec(txs, 1)   -> chờ: giá trị b + net_rec(txs, 2)
net_rec(txs, 0)   -> chờ: giá trị a + net_rec(txs, 1)
main / balance    -> gọi net_rec(txs, 0)
```

Cao nhất có 4 khung net_rec (i = 0, 1, 2, 3). Sau đó các khung trả kết quả lần lượt từ trên xuống dưới: 0, rồi c + 0, rồi b + (c + 0), rồi a + (b + c).

Số khung cùng lúc với n giao dịch: n + 1 khung (từ i = 0 đến i = n). Mỗi khung có kích thước cố định nên bộ nhớ phụ là O(n).

sys.getrecursionlimit() trên máy của mình: 1000. Với 5.000 giao dịch cần 5.001 khung cùng lúc, vượt giới hạn 1000 nên Python báo RecursionError. Vì vậy `RECURSION_SAFE = 500` để còn dư chỗ cho các khung của main, balance, ...

## 4. Đệ quy và vòng lặp

Phiên bản Python, máy đo: Python 3.12.3, Linux (GCC 13.3.0), đo bằng timeit, `number=20`, lấy trung bình mỗi lần chạy.

| n | Đệ quy (ms) | Vòng lặp (ms) |
|---|---|---|
| 200 | 0.032 | 0.006 |
| 400 | 0.059 | 0.015 |
| 800 | 0.160 | 0.034 |

| Tiêu chí | Đệ quy | Vòng lặp |
|---|---|---|
| Thời gian | O(n), chậm hơn khoảng 4-5 lần vì mỗi lần gọi hàm tốn thêm chi phí tạo khung | O(n), nhanh hơn |
| Bộ nhớ phụ | O(n): n + 1 khung trên stack | O(1): chỉ một biến total |
| An toàn với lịch sử dài | Không: từ khoảng 1000 giao dịch trở lên bị RecursionError | Có: 100.000 giao dịch vẫn chạy trong thời gian ngắn |

Vì sao không tăng giới hạn đệ quy: `sys.setrecursionlimit` chỉ nâng con số cho phép, không làm stack thật nhỏ đi. Mỗi khung vẫn chiếm bộ nhớ, nên với lịch sử rất dài (20.000 giao dịch trở lên) stack của chương trình có thể tràn thật và làm Python bị sập hẳn, không còn là lỗi RecursionError bắt được. Ngoài ra bản vòng lặp đã nhanh hơn, dùng bộ nhớ ít hơn và an toàn với mọi độ dài, nên chỉ cần chọn bản vòng lặp cho lịch sử dài.
