# Bài 5 — ZaloPay Wallet History CLI

## Input, output và trường hợp biên

| Chức năng | Input | Output / trường hợp biên |
|---|---|---|
| Xem số dư và khoản chi lớn nhất | Lịch sử giao dịch hiện tại | In số dư, cách tính và số giao dịch. Tối đa 500 giao dịch dùng đệ quy và in thêm khoản chi lớn nhất; không có giao dịch CHI thì báo `Không có khoản chi.`. Trên 500 dùng vòng lặp. |
| Nạp hoặc chi | Loại NAP/CHI và số tiền | Chuẩn hóa loại bằng cách bỏ viền trắng, không phân biệt hoa thường. Từ chối loại sai, số không nguyên/dương; từ chối khoản CHI lớn hơn số dư. Chi đúng bằng số dư được phép. Mọi lỗi giữ nguyên lịch sử. |
| Nạp lịch sử dài | Không có | Nạp lịch sử giả lập để xem được đường xử lý vòng lặp cho lịch sử dài. |
| Đo | Cỡ 200, 400, 800; thử đệ quy với 5.000 | In thời gian hai cách tính và thông báo `gặp RecursionError` hoặc `chạy được`. |
| Menu / thoát | Lựa chọn 1–5 | Lựa chọn sai in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; lựa chọn 5 đăng xuất. |

## Luồng chương trình và thuật toán

Khởi tạo sáu giao dịch mẫu → in menu → điều phối chức năng. `add_tx` kiểm tra loại, số tiền, rồi số dư trước khi tạo mã và thêm giao dịch. `balance` chọn `net_rec` khi số giao dịch không quá `RECURSION_SAFE = 500`, còn lại chọn `net_loop`. `largest_spend` chỉ chạy cho lịch sử ngắn để tránh tràn stack.

- `net_rec(txs, i)`: nếu `i == len(txs)` trả 0; nếu không, cộng giá trị có dấu của giao dịch `i` với lời gọi `net_rec(txs, i + 1)`. Không cắt list.
- `net_loop(txs)`: duyệt từng giao dịch một lần và cộng/trừ vào tổng đang giữ.
- `largest_spend(txs, i)`: trường hợp cơ sở trả `None`; lời gọi đệ quy tìm khoản CHI lớn nhất phần còn lại. So sánh dùng `>=` để khi bằng nhau giữ khoản xuất hiện trước.

### Call stack với 3 giao dịch

```text
net_rec(txs, 0)
  net_rec(txs, 1)
    net_rec(txs, 2)
      net_rec(txs, 3) -> 0  [điểm dừng]
    cộng giao dịch 2 khi trả về
  cộng giao dịch 1 khi trả về
cộng giao dịch 0 khi trả về
```

Với n giao dịch, có tối đa **n + 1 khung** (tính cả khung cơ sở) đồng thời trên stack; bộ nhớ phụ của đệ quy là **O(n)**. `net_loop` dùng **O(1)** bộ nhớ phụ. Cả hai đều có thời gian O(n); vòng lặp tránh chi phí gọi hàm.

Máy chạy bài dùng `sys.getrecursionlimit() == 1000`; `net_rec` với 5.000 giao dịch vượt giới hạn và phát sinh `RecursionError`. Không tăng giới hạn để che lỗi: giới hạn đệ quy nhằm tránh cạn stack; nâng quá cao phụ thuộc môi trường và có thể làm tiến trình cạn stack thay vì thất bại có kiểm soát. Chọn thuật toán vòng lặp theo độ dài giải quyết đúng nguyên nhân.

## Đo đạc và so sánh

Đo bằng `timeit` trên máy hiện tại, Python 3.14, trung bình mỗi lần gọi (ms):

| n | Đệ quy (ms) | Vòng lặp (ms) |
|---:|---:|---:|
| 200 | 0.016 | 0.007 |
| 400 | 0.046 | 0.013 |
| 800 | 0.105 | 0.026 |

Thời gian thực tế thay đổi theo máy và phiên bản Python. Đệ quy dễ diễn đạt phép cộng theo phần còn lại, nhưng dùng O(n) stack và không an toàn khi lịch sử tăng lớn. Vòng lặp nhanh hơn trong số đo này, dùng O(1) bộ nhớ phụ, và phù hợp để xử lý lịch sử dài (bài kiểm tra tự động còn xác nhận 100.000 giao dịch hoàn thành trong giới hạn thời gian).
