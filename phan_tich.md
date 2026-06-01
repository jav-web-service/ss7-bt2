Tại sao chỉ in log trong @Before Advice không thể ngăn chặn phương thức gốc thực thi?

Cơ chế của @Before Advice: Advice loại này chỉ chạy trước khi phương thức mục tiêu được gọi. Nó không có khả năng thay đổi hoặc chặn luồng thực thi sau đó.

In log không ảnh hưởng đến control flow: Lệnh System.out.println chỉ ghi thông tin ra console, không hề tác động đến việc có tiếp tục gọi phương thức gốc hay không.

Hậu quả: Dù in ra cảnh báo "TRUY CẬP BỊ TỪ CHỐI", phương thức addProduct vẫn được gọi bình thường, dẫn đến vi phạm quy tắc nghiệp vụ.

Giải pháp đúng: Muốn ngăn chặn thực thi, phải ném Exception (ví dụ RuntimeException hoặc AccessDeniedException). Khi exception được ném ra, JVM sẽ ngắt luồng chạy và không gọi phương thức gốc.x`