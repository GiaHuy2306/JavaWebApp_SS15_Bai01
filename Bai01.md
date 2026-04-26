# Phần 1 - Phân tích logic

## Sai sót 1: Điều kiện giá không đúng

Phương thức hiện tại sử dụng `PriceLessThan`, nghĩa là chỉ lấy các sản phẩm có giá nhỏ hơn mức giá nhập vào.

Tuy nhiên theo yêu cầu nghiệp vụ, hệ thống cần lấy cả những sản phẩm có giá bằng mức giá tối đa (nhỏ hơn hoặc bằng).

Điều này dẫn đến việc các sản phẩm có giá đúng bằng mức giá người dùng nhập sẽ không được hiển thị.

### Ví dụ dữ liệu

| Tên sản phẩm | Danh mục    | Giá        | Tồn kho |
|-------------|------------|------------|---------|
| A           | Điện thoại | 9.000.000  | 10      |
| B           | Điện thoại | 10.000.000 | 5       |

Người dùng tìm với:
- Danh mục: Điện thoại
- Giá tối đa: 10.000.000

Kết quả mong muốn:
- A và B

Kết quả thực tế từ code hiện tại:
- Chỉ có A

---

## Sai sót 2: Thiếu điều kiện kiểm tra tồn kho

Yêu cầu nghiệp vụ quy định chỉ hiển thị các sản phẩm còn hàng, tức là số lượng tồn kho phải lớn hơn 0.

Phương thức hiện tại không có điều kiện này nên vẫn trả về các sản phẩm đã hết hàng.

### Ví dụ dữ liệu

| Tên sản phẩm | Danh mục    | Giá        | Tồn kho |
|-------------|------------|------------|---------|
| C           | Điện thoại | 8.000.000  | 0       |
| D           | Điện thoại | 7.000.000  | 3       |

Kết quả mong muốn:
- Chỉ có D

Kết quả thực tế từ code hiện tại:
- C và D

---

## Kết luận

Phương thức hiện tại sai ở hai điểm:
1. Điều kiện giá không bao gồm trường hợp bằng giá tối đa
2. Không kiểm tra số lượng tồn kho

Cả hai vấn đề này khiến kết quả trả về không đúng với yêu cầu nghiệp vụ