# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem kho sách) | Không cần nhập thêm | Từng đầu sách kèm STT (`1. FB001 \| ...`) và dòng `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>` | Kho rỗng: `Kho sách đang trống.` |
| 2 (Nhập sách) | - Mã có sẵn: `code: str`, `qty_text: str`<br>- Mã mới: `code: str`, `title: str`, `price_text: str`, `qty_text: str` | - Mã đã có: `Mã đã có: <tên> (tồn <cũ>).` → `Đã cộng thêm sách. Tồn mới: <mới>.`<br>- Mã mới: `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.` | - Số lượng/giá bán sai (`0`, `-2`, `2.5`, `abc`, trống): `Lỗi: Số lượng phải là số nguyên dương` (hoặc `Giá bán phải là số nguyên dương`), kho giữ nguyên<br>- Thiếu mã/tên hoặc trùng mã: `Lỗi: <thông báo>` |
| 3 (Bán sách) | `code: str`, `qty_text: str` | `Đã bán. <tên> còn <n> cuốn.` (bán hết thì còn `0` cuốn) | - Mã không có: `Lỗi: Mã sách <MÃ> không có trong kho`<br>- Bán quá tồn: `Lỗi: Không đủ sách: còn <n> cuốn`<br>- Số lượng sai: `Lỗi: Số lượng phải là số nguyên dương` |
| 4 (Top 3 tồn nhiều nhất) | Không cần nhập thêm | `Top 3 sách tồn nhiều nhất:` và tối đa 3 dòng xếp giảm dần theo tồn (bằng nhau giữ thứ tự trong kho) | Kho rỗng: `Kho sách đang trống.` |
| Menu | `choice: str` (`"1"`–`"5"`) | Gọi chức năng tương ứng; `"5"` in `Đã đóng sổ kho. Hẹn gặp lại!` và thoát | Nhập ngoài `"1"`–`"5"` (vd `x`, `abc`, rỗng): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```text
KHỞI TẠO books = make_books()
LẶP VÔ HẠN:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    NẾU choice == "1":
        Gọi show_books(books) (in từng đầu sách và tổng từ stock_summary)
    NGƯỢC LẠI NẾU choice == "2":
        Nhập code -> gọi find_book(books, code)
        Nếu đã có -> in tên + tồn, nhập qty_text -> gọi add_stock(...)
        Nếu chưa có -> nhập title, price_text, qty_text -> gọi add_book(...)
        (Bắt ValueError để in "Lỗi: <thông báo>")
    NGƯỢC LẠI NẾU choice == "3":
        Nhập code, qty_text -> gọi sell_book(...) trong try/except ValueError
    NGƯỢC LẠI NẾU choice == "4":
        Gọi top_stock(books, 3) -> in top 3 (không làm đổi thứ tự của books)
    NGƯỢC LẠI NẾU choice == "5":
        In "Đã đóng sổ kho. Hẹn gặp lại!" và thoát vòng lặp
    NGƯỢC LẠI:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- **Vì sao không được sắp xếp thẳng trên danh sách kho (`books.sort(...)`):** Hàm `sort()` sửa trực tiếp danh sách `books` tại chỗ, làm xáo trộn thứ tự các đầu sách ban đầu trong kho (ảnh hưởng đến các thao tác xem kho và thứ tự nhập ban đầu). Ngoài ra, khi có nhiều sách tồn bằng nhau, cần giữ đúng thứ tự xuất hiện của chúng trong kho gốc.
- **Bộ nhớ phụ của giải pháp:** Dùng `sorted(books, key=lambda book: book[2], reverse=True)` tạo một **bản sao mới** có kích thước `n` (và Python Timsort dùng tối đa $O(n)$ bộ nhớ tạm, còn thuật toán `sorted` giữ ổn định thứ tự ban đầu khi khóa bằng nhau). Do đó bộ nhớ phụ là **$O(n)$** theo số đầu sách `n`.

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho sách (`stock_summary`) | $O(n)$ | Duyệt qua toàn bộ `n` đầu sách đúng một lần để in và tính tổng số cuốn, tổng giá trị tồn. |
| 2. Nhập sách (`find_book`, `add_stock`, `add_book`) | $O(n)$ | Phải tìm kiếm tuần tự qua tối đa `n` đầu sách để kiểm tra mã đã tồn tại hay chưa; cộng tồn hoặc `append` vào cuối là $O(1)$. |
| 3. Bán sách (`sell_book`) | $O(n)$ | Tìm kiếm tuần tự theo mã tốn $O(n)$; kiểm tra và trừ tồn tốn $O(1)$. |
| 4. Top 3 tồn nhiều nhất (`top_stock`) | $O(n \log n)$ | Gọi `sorted()` trên danh sách `n` đầu sách tốn $O(n \log n)$ thời gian, sau đó cắt `[:3]` tốn $O(1)$. |
