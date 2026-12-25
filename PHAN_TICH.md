# PHÂN TÍCH – NGUYỄN KIM PRICE FILTER CLI

Danh mục là list tuple (giá, mã, tên), luôn tăng dần theo khóa (giá, mã). Tập codes dùng kiểm tra mã trùng.

## Input / Output
- Xem danh mục: in toàn bộ sản phẩm và tổng số.
- Lọc khoảng: lấy cả hai đầu low <= giá <= high; low > high thì ValueError.
- Lọc dưới mức: giá < price.
- Lọc từ mức trở lên: giá >= price.
- Gợi ý: trả sản phẩm đắt nhất không vượt ngân sách và sản phẩm rẻ nhất vượt ngân sách; thiếu kết quả thì None.
- Thêm: kiểm tra giá, mã NK + 4 chữ số, tên 1–40 ký tự, mã trùng; chèn theo (giá, mã).

## Bisect
bisect_left(catalog,(x,)) tìm vị trí đầu tiên không nhỏ hơn khóa (x,). Vì khóa chỉ có một phần tử, nó đứng trước mọi tuple sản phẩm có giá bằng x.

| Giá | Vị trí | Ý nghĩa |
|---|---:|---|
| 3.990.000 | 1 | Đầu nhóm 3.990.000 |
| 4.000.000 | 3 | Đầu nhóm từ 4.000.000 |
| 8.990.000 | 4 | Đầu nhóm 8.990.000 |
| 9.000.000 | 6 | Đầu nhóm từ 9.000.000 |

- Khoảng: hai mốc bisect_left(low) và bisect_left(high+1), sau đó lấy lát cắt.
- Dưới mức: lấy lát cắt trước mốc price.
- Từ mức trở lên: lấy lát cắt từ mốc price.
- Gợi ý: mốc budget+1; phần tử ngay trước là vừa túi tiền, phần tử tại mốc là vượt ngân sách.
- Thêm: tìm vị trí theo (price, code), rồi insert.

Dùng high+1 vì giá là số nguyên; mốc này nằm sau mọi sản phẩm giá high. bisect_right với khóa (high,) không phù hợp vì khóa ngắn vẫn đứng trước các tuple sản phẩm cùng giá.

## Mã giả
1. Tạo danh mục và tập mã.
2. In menu, nhận lựa chọn.
3. Gọi chức năng xem, lọc, gợi ý hoặc thêm.
4. Bắt ValueError để thông báo và tiếp tục.
5. Thoát thì in số lượng rồi dừng.

## Trường hợp biên
Khoảng ngược báo lỗi; khoảng rỗng trả list rỗng; ngân sách ngoài khoảng giá có thể có một kết quả None; danh mục rỗng trả (None,None). Sản phẩm cùng giá xếp theo mã. Dữ liệu thêm sai hoặc mã trùng không làm thay đổi danh mục.

## Độ phức tạp
Tìm mốc bisect_left: O(log n). Lọc: O(log n+k), với k là số phần tử trả về do lát cắt. Gợi ý: O(log n). Thêm: tìm vị trí O(log n), nhưng list.insert tổng thể O(n); cập nhật set trung bình O(1).
