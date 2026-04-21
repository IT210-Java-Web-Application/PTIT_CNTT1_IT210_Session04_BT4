# Báo cáo lựa chọn thiết kế URL

Trong Cách A (/bai3/orders/5), số 5 nằm trong path (đường dẫn) và đại diện trực tiếp cho tài nguyên cụ thể.
Trong Cách B (/bai3/orders?id=5), số 5 nằm trong query parameter và chỉ đóng vai trò là tham số truyền vào.
Theo nguyên tắc RESTful, khi truy cập một đối tượng cụ thể theo ID, nên sử dụng PathVariable vì ID là định danh tài nguyên.
Do đó, Cách A là phù hợp và chuẩn hơn trong trường hợp này.
