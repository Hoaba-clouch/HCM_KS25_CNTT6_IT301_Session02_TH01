# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem danh sách & tổng thu hộ) | Không cần nhập thêm (dùng danh sách `orders: list`) | In từng dòng `<stt>. <mã> \| <người nhận> \| <quận> \| <tiền>` và dòng `Tổng: <số đơn> đơn, thu hộ <tổng tiền>`. | Danh sách rỗng (`[]`): in `Danh sách đơn đang trống.` |
| 2 (Thêm đơn mới) | `code` (`str`), `name` (`str`), `district` (`str`), `cod_text` (`str`) | Chuẩn hóa `code` (`.strip().upper()`), kiểm tra hợp lệ, thêm vào cuối `orders` và in `Đã thêm đơn <MÃ>. Hiện có <n> đơn.` | **Bẫy 1 (dữ liệu sai, danh sách giữ nguyên):** in `Lỗi: <thông báo>` với các trường hợp: `Mã đơn không được để trống`, `Mã đơn <MÃ> đã tồn tại` (kể cả khi gõ chữ thường/khoảng trắng như `gh1001`), `Người nhận không được để trống`, `Quận không được để trống`, `Tiền thu hộ phải là số nguyên không âm` (với `-5000`, `12.5`, `abc`, chuỗi rỗng). |
| 3 (Tra cứu đơn theo mã) | `code` (`str`) | Chuẩn hóa `code` (`.strip().upper()`), tìm thấy thì in `Tìm thấy: <chi tiết đơn> (đã so sánh <k> mã).` | **Bẫy 2 (gõ không chuẩn hoặc không có):** `  gh1003 ` vẫn tìm thấy `GH1003` sau 3 lần so sánh; không tìm thấy thì in `Không tìm thấy đơn <MÃ> (đã so sánh <n> mã).` |
| 4 (Đếm đơn theo quận) | `district` (`str`) | So sánh không phân biệt hoa thường và bỏ khoảng trắng hai đầu; in `Quận <tên> có <k> đơn.` (quận chưa có đơn thì `k = 0`). | Nhập tên quận toàn khoảng trắng hoặc rỗng: in `Lỗi: Quận không được để trống`. |
| Menu (Điều khiển & Thoát) | `choice` (`str`: `"1"` đến `"5"`) | Gọi chức năng 1–4 tương ứng; chọn `"5"` in `Đã lưu ca làm việc. Tạm biệt!` và thoát vòng lặp. | **Bẫy 3 (lựa chọn sai như `abc`, `7`, `2.5`, nhấn Enter rỗng):** in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại hỏi tiếp, không dừng chương trình. |

## 2. Luồng chương trình

```text
Khởi tạo orders = make_orders()
Lặp vô hạn:
    In menu chính (1..5)
    Đọc lựa chọn choice = input(...).strip()
    Nếu choice == "1":
        Nếu orders rỗng -> in "Danh sách đơn đang trống."
        Ngược lại -> duyệt in từng đơn kèm STT, tính và in tổng số đơn + tổng thu hộ
    Ngược lại nếu choice == "2":
        Đọc code, name, district, cod_text
        Thử gọi add_order(orders, code, name, district, cod_text):
            Thành công -> in "Đã thêm đơn <MÃ>. Hiện có <n> đơn."
            Bắt ValueError -> in "Lỗi: <thông báo>" (orders không đổi)
    Ngược lại nếu choice == "3":
        Đọc code
        Gọi order, steps = find_order(orders, code)
        Nếu tìm thấy -> in "Tìm thấy: <đơn> (đã so sánh <steps> mã)."
        Ngược lại -> in "Không tìm thấy đơn <MÃ> (đã so sánh <steps> mã)."
    Ngược lại nếu choice == "4":
        Đọc district và bỏ khoảng trắng hai đầu
        Nếu rỗng -> in "Lỗi: Quận không được để trống"
        Ngược lại -> đếm bằng count_by_district và in "Quận <tên> có <k> đơn."
    Ngược lại nếu choice == "5":
        In "Đã lưu ca làm việc. Tạm biệt!" và thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | `1` (VD: `GH1001`) | `1` (tốt nhất) |
| Mã ở cuối | `5` (VD: `GH1005`) | `n` (xấu nhất) |
| Mã không có | `5` (VD: `GH9999`) | `n` (xấu nhất) |

- Với danh sách có `n` đơn (`n >= 1`):
  - **Trường hợp tốt nhất:** `1` bước so sánh (khi mã cần tìm nằm ở vị trí đầu tiên).
  - **Trường hợp xấu nhất:** `n` bước so sánh (khi mã cần tìm nằm ở vị trí cuối cùng hoặc không có trong danh sách). Nếu `n = 0` thì tốn `0` lần so sánh.

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách và tổng thu hộ (`show_orders` / `total_cod`) | `O(n)` | Phải duyệt qua toàn bộ `n` đơn trong danh sách để in từng đơn và cộng dồn tiền thu hộ. |
| 2. Thêm đơn mới (`add_order`) | `O(n)` | Trước khi thêm vào cuối danh sách (`O(1)`), phải gọi `find_order` duyệt tối đa `n` đơn để kiểm tra trùng mã. |
| 3. Tra cứu đơn theo mã (`find_order`) | `O(n)` | Tìm kiếm tuần tự từ đầu đến cuối; trường hợp xấu nhất (ở cuối hoặc không tồn tại) phải so sánh đủ `n` mã (tốt nhất `O(1)`). |
| 4. Đếm đơn theo quận (`count_by_district`) | `O(n)` | Phải duyệt qua tất cả `n` đơn trong danh sách để kiểm tra tên quận của từng đơn. |
