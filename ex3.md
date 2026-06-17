# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

**Prompt mới thiết kế:**  
"Hãy phân tích đoạn code Java dưới đây để kiểm tra xem có xử lý đúng nghiệp vụ tính thuế VAT 10% cho hóa đơn không. Đặc biệt, hãy xem xét trường hợp giá trị `amount` nhỏ hơn hoặc bằng 0 (số âm hoặc bằng 0). Nếu phát hiện lỗi logic, hãy chỉnh sửa lại code để đảm bảo chỉ tính VAT cho hóa đơn hợp lệ và chặn các giá trị không hợp lệ."

---

**Đoạn code Java đã được AI sửa đổi:**
```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Giá trị hóa đơn phải lớn hơn 0 để tính VAT");
        }
        return amount * 0.1;
    }

}
