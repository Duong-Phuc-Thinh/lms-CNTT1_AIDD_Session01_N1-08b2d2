### Phân tích kế hoạch AI

Tôi không bấm `Proceed` ở bước 1 và 2 vì kế hoạch của AI quá đơn giản và thiếu sót logic nghiệp vụ quan trọng:

1. **Thiếu logic kết hợp:** Kế hoạch tách biệt việc sắp xếp theo `due` và việc đưa `done` xuống cuối. Nếu thực hiện tuần tự như vậy mà không xử lý đồng thời, logic sẽ bị sai (ví dụ: việc đã xong nhưng có hạn sớm vẫn phải đứng trước việc chưa xong có hạn muộn, hoặc ngược lại tùy theo cách hiểu, nhưng yêu cầu là nhóm đã xong phải xuống cuối).
2. **Thiếu xử lý `null`:** Kế hoạch không đề cập đến việc xử lý giá trị `null` (việc chưa có hạn). Nếu chỉ so sánh chuỗi `due`, `null` sẽ gây lỗi hoặc sắp xếp không đúng ý muốn (đưa `null` lên đầu hoặc cuối tùy engine).

**Trường hợp kế hoạch chưa nói tới:**
- Kế hoạch chưa nói tới việc giữ thứ tự ổn định (stable sort) cho các công việc có cùng hạn và cùng trạng thái `done`.
- Kế hoạch chưa xác định rõ thứ tự ưu tiên giữa `done` và `due` (ví dụ: việc đã xong có hạn sớm có đứng trước việc chưa xong có hạn muộn không?). Theo yêu cầu, việc đã xong phải xuống cuối, nên trạng thái `done` phải là tiêu chí ưu tiên cao nhất.