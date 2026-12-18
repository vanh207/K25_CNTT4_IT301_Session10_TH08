# Phân tích và thiết kế: công thức khuyến mãi Haravan

## 1. Input / Output

| Chức năng                        | Dữ liệu nhập (kiểu)                                           | Kết quả in ra khi hợp lệ                                                                                                    | Thông báo trong các bẫy                                                                                                                                                                                                |
| ---------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Xem giá khuyến mãi           | Không cần nhập                                                 | In công thức hiện tại và danh sách mã, tên, giá gốc, giá khuyến mãi theo định dạng `Công thức: ...` và mã | tên                                                                                                                                                                                                                       |
| 2. Đổi công thức               | Chuỗi công thức trên một dòng                               | Chuẩn hóa khoảng trắng rồi in `Đã áp dụng: công thức`                                                              | Công thức sai: `Lỗi: Biểu thức không hợp lệ`; chia cho 0: `Lỗi: Không chia được cho 0`; giá âm: `Lỗi: Giá sau khuyến mãi của mã bị âm`. Công thức cũ được giữ nguyên                  |
| 3. Thử công thức với một giá | Lựa chọn giải pháp 1/2; chuỗi công thức; giá gốc nguyên | In `Kết quả: giá bằng định dạng money`                                                                                 | Lựa chọn sai: `Lựa chọn không hợp lệ.`; công thức sai: `Lỗi: Biểu thức không hợp lệ`; chia cho 0: `Lỗi: Không chia được cho 0`; giá gốc không phải số: `Lỗi: Giá gốc không phải số` |
| 4. Đo so sánh hai giải pháp    | Không cần nhập; chạy n = 1000, 2000, 4000                     | In bảng `n                                                                                                                     | giải pháp 1 (ms)                                                                                                                                                                                                         |
| 5. Thoát                          | Không cần nhập                                                 | In `Đã lưu công thức. Tạm biệt!` rồi kết thúc                                                                       | Không có                                                                                                                                                                                                                 |

Đối với menu chính, lựa chọn không phải `1` đến `5` được in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và chương trình tiếp tục. Công thức trống, phần lạ, số âm liền như `-5`, thiếu/thừa toán hạng đều là `Biểu thức không hợp lệ`. Chia cho 0 chỉ được báo khi phép chia thực sự được xét trước một phép toán hợp lệ khác.

## 2. Luồng chương trình

1. Khởi tạo `Shop` với công thức `gia`.
2. Vòng lặp in menu chính và đọc lựa chọn.
3. Chức năng 1 dùng `promo_prices` để tính từng sản phẩm bằng giải pháp 2.
4. Chức năng 2 chuẩn hóa công thức bằng `split()`/`join()`, thử tính cho từng sản phẩm theo thứ tự, rồi chỉ gán công thức mới nếu mọi kết quả không âm.
5. Chức năng 3 đọc menu phụ, công thức và giá gốc; gọi `eval_v1` hoặc `eval_v2` tùy lựa chọn.
6. Chức năng 4 gọi `benchmark(SIZES)` và in kết quả bằng mili giây.
7. Chức năng 5 in lời thoát và kết thúc vòng lặp.

## 3. Hai giải pháp

### Giải pháp 1

Ý tưởng: duy trì danh sách token. Tìm từ trái sang phải toán tử đầu tiên, kiểm tra hai phần tử ngay trước nó là số, thay cụm hai số và toán tử bằng kết quả. Lặp lại cho đến khi còn một số.

Chạy tay công thức `gia 3 + 2 * 1 - 4 /`, `gia = 1000`:

```text
[1000, 3, +, 2, *, 1, -, 4, /]
[1003, 2, *, 1, -, 4, /]
[2006, 1, -, 4, /]
[2005, 4, /]
[501]
```

Mã giả:

```text
tokens <- to_tokens(text, price)
i <- 0
while i < length(tokens):
    if tokens[i] la operator:
        if i < 2 or hai phan tu truoc khong phai so: INVALID
        result <- apply(tokens[i], tokens[i-2], tokens[i-1])
        thay tokens[i-2:i+1] bang result
        i <- max(0, i-2)
    else i <- i+1
if khong con dung mot so: INVALID
return so con lai
```

Với công thức n toán tử, mỗi lần tìm và chèn lại có thể duyệt/chép phần còn lại của danh sách, do đó tham gia khoảng `O(n^2)` phần tử.

### Giải pháp 2

Ý tưởng: duyệt từng phần tử như máy tính hậu tố bằng ngăn xếp. Khi gặp số thì đẩy vào ngăn xếp; khi gặp toán tử thì lấy hai số ở đỉnh, tính rồi đẩy kết quả trở lại.

Chạy tay công thức `gia 3 + 2 * 1 - 4 /`, `gia = 1000`:

```text
1000 -> [1000]
3    -> [1000, 3]
+    -> [1003]
2    -> [1003, 2]
*    -> [2006]
1    -> [2006, 1]
-    -> [2005]
4    -> [2005, 4]
/    -> [501]
```

Mã giả:

```text
tokens <- to_tokens(text, price)
stack <- rong
for token in tokens:
    if token la so:
        stack.push(token)
    else:
        if stack co it hon 2 so: INVALID
        b <- stack.pop()
        a <- stack.pop()
        stack.push(apply(token, a, b))
if stack khong con dung mot so: INVALID
return stack.pop()
```

Mỗi token được duyệt đúng một lần, gồm khoảng `n` toán tử và `n+1` số: thời gian `O(n)`. Bộ nhớ phụ ngăn xếp lớn nhất `O(n)`.

## 4. So sánh

| Tiêu chí                 | Giải pháp 1                                                                                                                  | Giải pháp 2                                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| Tốc độ (Big-O, số đo) | Xóa/chèn và tìm lại theo danh sách, khoảng `O(n^2)`; máy đo n=1000/2000/4000 lần lượt khoảng 2.13/8.61/33.89 ms | Duyệt token một lần, `O(n)`; máy đo n=1000/2000/4000 lần lượt khoảng 0.33/0.62/1.27 ms |
| Bộ nhớ phụ              | Danh sách token và phần thay thế, `O(n)`                                                                                 | Ngăn xếp tối đa `O(n)`                                                                      |
| Độ dễ đọc             | Trực quan theo mô tả “tìm toán tử, thay cụm” nhưng thao tác thay thế khó theo dõi                                | Rõ ràng theo thuật toán hậu tố/ngăn xếp, nhưng cần hiểu ngăn xếp                     |
| Dễ bảo trì              | Dễ sai khi cập nhật vị trí hoặc dừng vòng lặp, cần xử lý nhiều trường hợp con trỏ                             | Dòng mã ngắn và có cấu trúc, dễ thêm toán tử mới                                      |
| Phù hợp công thức dài | Không phù hợp do tăng rất nhanh                                                                                           | Rất phù hợp và đáp ứng công thức 200.001 phần trong 1 giây                             |

Phiên bản Python, máy đo:

| n     | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
| ----- | ------------------ | ------------------ |
| 1.000 | 2.13               | 0.33               |
| 2.000 | 8.61               | 0.62               |
| 4.000 | 33.89              | 1.27               |

Phiên bản Python, máy đo: Python 3.13.9 trên Windows 64-bit, CPU không ghi nhận qua môi trường chạy.

Lựa chọn và lý do: Chọn giải pháp 2 (ngăn xếp) vì phức tạp tuyến tính, xử lý công thức dài nhanh và mã ngắn/dễ bảo trì. Hai giải pháp được giữ để so sánh và được kiểm tra cùng kết quả/cùng lỗi.
