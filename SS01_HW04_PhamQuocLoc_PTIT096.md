# BÀI 4: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng)

**Mã nguồn ban đầu:**

```java
import java.util.List;

public class NumberFinder {
    public static boolean hasLargeNumber(List<Integer> numbers) {
        for (int i = 0; i < numbers.size(); i++) {
            if (numbers.get(i) > 100) {
                return true;
            }
        }
        return false;
    }
}
Prompt 1: "Tối ưu hóa code Java này giúp tôi chạy nhanh hơn."
Prompt 2: "Hãy chuyển đổi hàm Java duyệt mảng bằng vòng lặp for dưới đây sang sử dụng Java Stream API để code ngắn gọn và dễ bảo trì hơn. Giải thích lý do tối ưu."
Đáp án: Prompt 2
Phân tích và lý do lựa chọn:
Prompt 2 là prompt mang lại kết quả tối ưu và chính xác nhất theo Lesson 2 về kỹ thuật thiết kế Prompt.
Lý do chọn Prompt 2:

Prompt có mục tiêu rõ ràng và cụ thể: chuyển từ vòng lặp for sang Java Stream API.
Chỉ rõ các tiêu chí mong muốn: code ngắn gọn và dễ bảo trì hơn.
Yêu cầu AI giải thích lý do tối ưu → giúp hiểu rõ hơn về thay đổi.
Tuân thủ tốt nguyên tắc prompt engineering: Specific, Contextual, Goal-oriented và có ràng buộc rõ ràng.

Lý do Prompt 1 chưa tốt:

Quá mơ hồ và chung chung (“tối ưu hóa… chạy nhanh hơn”).
AI có thể tối ưu theo nhiều hướng khác nhau (ví dụ: dùng parallel stream, thay đổi thuật toán, early return, …) không đúng với ý đồ của bài tập là sử dụng Stream API.
Không có ràng buộc về phong cách code cũng như yêu cầu giải thích, dẫn đến kết quả không nhất quán và khó kiểm soát.

Kết luận: Một prompt tốt cần nêu rõ mục tiêu, ràng buộc cụ thể và ngữ cảnh để AI trả về kết quả đúng như mong đợi. Prompt 2 đáp ứng tốt các tiêu chí này.
