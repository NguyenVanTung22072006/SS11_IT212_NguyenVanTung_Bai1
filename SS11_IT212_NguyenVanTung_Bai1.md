Phương án B tốt nhất vì có đủ 5 thành phần của Prompt:

* Vai trò: Senior Java Developer → sinh code theo chuẩn doanh nghiệp.  
* Mục tiêu: Viết `PaymentValidator` kiểm tra thẻ tín dụng.  
* Ngữ cảnh: Dùng trong hệ thống E-commerce trước khi gọi API thanh toán.  
* Ràng buộc: Java 17, thuật toán Luhn, xử lý lỗi (`IllegalArgumentException` khi rỗng/chứa chữ).  
* Định dạng: Chỉ trả về code → đúng nhu cầu sử dụng.

→ Giảm lỗi, giảm suy đoán (hallucination), đầu ra chính xác hơn.

### Loại A

* Prompt quá ngắn, thiếu ngữ cảnh và ràng buộc.  
* Dễ sinh code thiếu validation hoặc không xử lý lỗi.

### Loại C

* Mở rộng sai phạm vi (database, JDBC…).  
* Dễ lệch yêu cầu, sinh nội dung dư thừa và không cần thiết.

