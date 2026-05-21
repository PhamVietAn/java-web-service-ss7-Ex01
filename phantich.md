# Phân tích

Việc chèn thủ công code đo thời gian bằng `System.currentTimeMillis()` vào từng phương thức đã vi phạm nguyên tắc **Separation of Concerns**.

Logic nghiệp vụ xử lý giao dịch bị trộn lẫn với logic ghi log hiệu năng, gây ra hiện tượng **Code Tangling** và **Code Duplication**.

Cách xử lý phù hợp là tách phần đo thời gian ra thành một **Aspect** riêng bằng Spring AOP, giúp code nghiệp vụ sạch hơn, dễ bảo trì hơn.