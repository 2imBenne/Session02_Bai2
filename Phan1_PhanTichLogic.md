# Phần 1 - Phân tích logic

## 1. Sự khác biệt cơ bản giữa HTTP POST và HTTP PUT
- **Mục đích:**
  - **HTTP POST:** Được thiết kế chủ yếu để gửi dữ liệu xử lý tới một tài nguyên cụ thể, thường dẫn đến việc tạo mới một tài nguyên con (ví dụ: tạo mới một khách hàng).
  - **HTTP PUT:** Được sử dụng để tạo mới hoặc thay thế/cập nhật toàn bộ một tài nguyên tại một URL (URI) xác định trước.

- **Tính chất 'idempotent' (Tính lũy đẳng):**
  - **HTTP POST (Không idempotent):** Nếu bạn gửi cùng một yêu cầu POST nhiều lần, hệ thống sẽ thực hiện hành động đó nhiều lần, dẫn đến việc tạo ra nhiều tài nguyên khác nhau (gây trùng lặp dữ liệu).
  - **HTTP PUT (Idempotent):** Nếu bạn gửi cùng một yêu cầu PUT một lần hay nhiều lần, kết quả trên server vẫn giống nhau. Trạng thái của tài nguyên sau nhiều lần gửi PUT vẫn y hệt như sau lần gửi đầu tiên, không tạo thêm bản ghi mới.

## 2. Tại sao việc sử dụng POST cho cả tạo mới và cập nhật trong trường hợp trên lại dễ dẫn đến lỗi dữ liệu trùng lặp?
Trong mã nguồn ban đầu, logic xử lý sử dụng phương thức `POST` cho cả việc tạo mới và cập nhật. Vấn đề cốt lõi dẫn đến trùng lặp dữ liệu nằm ở đoạn mã sau:

```java
// ...
} else {
    // Nếu ID có nhưng không tìm thấy, lại tạo mới!
    customers.add(customer); // <--- Lỗi logic
    return new ResponseEntity<>(customer, HttpStatus.CREATED);
}
```

- **Logic sai lệch:** Khi một yêu cầu POST gửi đến để "cập nhật" nhưng kèm theo một `id` chưa tồn tại trong danh sách (hoặc do lỗi đồng bộ, người dùng bấm cập nhật nhiều lần khi bản ghi chưa thực sự được lưu đúng cách), thay vì báo lỗi (ví dụ: `404 Not Found`), logic lại tự động thêm bản ghi đó vào danh sách (`customers.add(customer)`).
- **Thiếu tính Idempotent:** Do dùng `POST`, khi người dùng gặp độ trễ mạng và nhấn nút "Cập nhật" (Submit) nhiều lần liên tiếp, các yêu cầu mạng sẽ liên tục được gửi tới máy chủ. Nếu logic bắt lỗi không chặt chẽ, các yêu cầu này đều được xem là tạo mới và chèn thêm nhiều bản ghi với cùng dữ liệu vào danh sách thay vì chỉ sửa một bản ghi duy nhất.
