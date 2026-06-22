# Bài 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

## 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất.

## 2. Phân tích chi tiết sự tối ưu của Phương án B
Phương án B hoàn hảo vì nó kết hợp chặt chẽ giữa **Kỹ thuật Chain-of-Thought (CoT)** và **Cấu trúc 5 thành phần của Prompt**:

- **Bối cảnh & Vai trò (Context & Role):** "Java Developer chuyên nghiệp kiêm chuyên gia tài chính". Điều này giúp AI thiết lập ngữ cảnh lập trình với tư duy cẩn trọng của ngành tài chính (không để xảy ra sai sót tiền bạc).
- **Nhiệm vụ (Task):** "Viết một class Java tính thuế thu nhập cá nhân (TNCN) lũy tiến dựa trên thu nhập chịu thuế". Rất rõ ràng, không vòng vo.
- **Ràng buộc (Constraints/Rules):** Yêu cầu cụ thể "sử dụng Java 17" và đặc biệt là "sử dụng `BigDecimal` để tránh sai số". Đây là điểm sáng cực kỳ lớn, vì tính toán tiền tệ trong Java dùng `double` hay `float` sẽ gây ra lỗi sai số thập phân. Việc cung cấp sẵn ranh giới của 7 bậc thuế giúp AI không bị "ảo giác" (hallucinate) ra các mức thuế cũ hoặc sai luật.
- **Định dạng đầu ra (Format):** Yêu cầu in ra các bước suy luận trước rồi mới sinh code sau.
- **Quy trình thực hiện (CoT - Chain of Thought):** Đây là phần ăn điểm nhất. Bằng cách ép AI thực hiện 4 bước: 
  1. Phân tích cách tính thu nhập tính thuế.
  2. Lên công thức từng bậc.
  3. **Dry-run (chạy tay)** với case 30 triệu, 1 người phụ thuộc, không bảo hiểm. 
  4. Mới viết code. 
  -> Việc thực hiện *Dry-run* đóng vai trò như một bài test TDD (Test-Driven Development). Khi AI bắt buộc phải tính nhẩm từng bước và ra một con số cụ thể, nó sẽ tự động nhận ra các lỗi logic (như tính sai số tiền lọt vào từng bậc) trước khi chuyển hóa thành code.

## 3. Phân tích lý do loại trừ Phương án A và C

- **Phương án A:** Mắc lỗi **Zero-shot** quá ngắn. Bắt AI "tự bơi". AI có thể sẽ dùng kiểu dữ liệu `double` (sai lầm chết người trong ngành tài chính), tự "bịa" ra mức giảm trừ gia cảnh hoặc bậc thuế của năm nào đó do không được cung cấp luật hiện hành. Nếu logic rẽ nhánh if-else bị sai biên (boundary condition), AI cũng không tự phát hiện được vì không có bước Dry-run (CoT).
- **Phương án C:** Mắc lỗi **Over-engineering (Làm quá vấn đề)**. Tính thuế TNCN là một bài toán tính toán tuần tự trên các bậc (bậc sau phụ thuộc vào số dư sau khi lấp đầy bậc trước). Việc dùng "Java Stream API song song (parallel)" ở đây là cực kỳ lố bịch, vô nghĩa về mặt thuật toán, tốn tài nguyên overhead, và thậm chí sẽ gây sai số do tình trạng Race Condition.

---

## 4. Mã nguồn Java do AI sinh ra (Từ phương án B)

Dưới đây là phần code AI sinh ra sau khi đã hoàn thành các bước phân tích (CoT) và Dry-run:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    // Khai báo các hằng số
    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000"); // 11 triệu
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000"); // 4.4 triệu
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105");        // 10.5%

    /**
     * Hàm tính Thuế Thu nhập cá nhân
     * @param totalIncome Tổng thu nhập
     * @param dependentCount Số người phụ thuộc
     * @param hasInsurance Có đóng bảo hiểm không (true/false)
     * @return Số tiền thuế phải nộp
     */
    public static BigDecimal calculateTax(BigDecimal totalIncome, int dependentCount, boolean hasInsurance) {
        
        // 1. Tính các khoản giảm trừ
        BigDecimal insuranceDeduction = hasInsurance ? totalIncome.multiply(INSURANCE_RATE) : BigDecimal.ZERO;
        BigDecimal dependentsDeduction = DEPENDENT_DEDUCTION.multiply(new BigDecimal(dependentCount));
        BigDecimal totalDeductions = PERSONAL_DEDUCTION.add(dependentsDeduction).add(insuranceDeduction);

        // 2. Xác định thu nhập tính thuế
        BigDecimal taxableIncome = totalIncome.subtract(totalDeductions);

        // Nếu thu nhập tính thuế <= 0 thì không phải đóng thuế
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        // 3. Tính thuế lũy tiến từng phần
        BigDecimal taxAmount = BigDecimal.ZERO;

        // Các mốc giới hạn bậc thuế
        BigDecimal b1 = new BigDecimal("5000000");
        BigDecimal b2 = new BigDecimal("10000000");
        BigDecimal b3 = new BigDecimal("18000000");
        BigDecimal b4 = new BigDecimal("32000000");
        BigDecimal b5 = new BigDecimal("52000000");
        BigDecimal b6 = new BigDecimal("80000000");

        // Bậc 1: Đến 5 triệu (5%)
        if (taxableIncome.compareTo(BigDecimal.ZERO) > 0) {
            BigDecimal amountInThisTier = taxableIncome.min(b1);
            taxAmount = taxAmount.add(amountInThisTier.multiply(new BigDecimal("0.05")));
        }

        // Bậc 2: Trên 5 đến 10 triệu (10%)
        if (taxableIncome.compareTo(b1) > 0) {
            BigDecimal amountInThisTier = taxableIncome.min(b2).subtract(b1);
            taxAmount = taxAmount.add(amountInThisTier.multiply(new BigDecimal("0.10")));
        }

        // Bậc 3: Trên 10 đến 18 triệu (15%)
        if (taxableIncome.compareTo(b2) > 0) {
            BigDecimal amountInThisTier = taxableIncome.min(b3).subtract(b2);
            taxAmount = taxAmount.add(amountInThisTier.multiply(new BigDecimal("0.15")));
        }

        // Bậc 4: Trên 18 đến 32 triệu (20%)
        if (taxableIncome.compareTo(b3) > 0) {
            BigDecimal amountInThisTier = taxableIncome.min(b4).subtract(b3);
            taxAmount = taxAmount.add(amountInThisTier.multiply(new BigDecimal("0.20")));
        }

        // Bậc 5: Trên 32 đến 52 triệu (25%)
        if (taxableIncome.compareTo(b4) > 0) {
            BigDecimal amountInThisTier = taxableIncome.min(b5).subtract(b4);
            taxAmount = taxAmount.add(amountInThisTier.multiply(new BigDecimal("0.25")));
        }

        // Bậc 6: Trên 52 đến 80 triệu (30%)
        if (taxableIncome.compareTo(b5) > 0) {
            BigDecimal amountInThisTier = taxableIncome.min(b6).subtract(b5);
            taxAmount = taxAmount.add(amountInThisTier.multiply(new BigDecimal("0.30")));
        }

        // Bậc 7: Trên 80 triệu (35%)
        if (taxableIncome.compareTo(b6) > 0) {
            BigDecimal amountInThisTier = taxableIncome.subtract(b6);
            taxAmount = taxAmount.add(amountInThisTier.multiply(new BigDecimal("0.35")));
        }

        // Làm tròn lên không lấy phần thập phân (vì là tiền VND)
        return taxAmount.setScale(0, RoundingMode.HALF_UP);
    }
}
```
