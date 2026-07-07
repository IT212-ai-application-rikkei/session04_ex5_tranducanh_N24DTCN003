# Bài 5: Sáng tạo - Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ (Fraud Detector)

---

## Mô tả ý đồ thiết kế quy trình 2 bước

Quy trình được thiết kế theo mô hình **Iterative Prompting**:

- **Bước 1 (Sinh mã nguồn lần đầu):** Yêu cầu AI tạo lớp `FraudDetector` hoàn chỉnh với logic nghiệp vụ cơ bản. Ở bước này, AI thường sinh ra thuật toán duyệt lồng nhau O(N^2) vì dễ cài đặt và trực quan.
- **Bước 2 (Kiểm chứng chéo hiệu năng):** Sau khi có code lần đầu, gửi tiếp prompt thứ hai yêu cầu AI đóng vai chuyên gia tối ưu, phân tích điểm nghẽn và tối ưu thuật toán lên O(N log N) bằng cách gom nhóm theo `cardId` và sắp xếp theo thời gian.

Cách tiếp cận này giúp AI có ngữ cảnh từ bước 1, hiểu rõ cấu trúc code hiện tại trước khi tối ưu, tránh việc phải viết lại từ đầu.

---

## Bước 1: Prompt sinh mã nguồn (Code Generation Prompt)

```
Bạn hãy đóng vai trò là một Kỹ sư Java chuyên phát triển các hệ thống FinTech. Hãy tạo một lớp Java có tên FraudDetector với phương thức detectFraud(List<Transaction> transactions).

Yêu cầu nghiệp vụ phát hiện giao dịch đáng ngờ:

1. Một giao dịch có giá trị (amount) vượt quá 100,000,000 VND sẽ lập tức bị gắn cờ đáng ngờ.
2. Nếu xuất hiện hai giao dịch liên tiếp trên cùng một thẻ (cardId) được thực hiện tại hai vị trí địa lý khác nhau (ví dụ: "Hanoi" và "Saigon") trong khoảng thời gian dưới 10 phút, cả hai giao dịch này đều bị gắn cờ đáng ngờ.

Ràng buộc kỹ thuật:
- Sử dụng Java 8 Date Time API (LocalDateTime) để tính toán chênh lệch thời gian giữa hai giao dịch.
- Lớp Transaction có sẵn các field: String transactionId, String cardId, LocalDateTime timestamp, String location, double amount.
- Kết quả trả về là Set<String> chứa transactionId của các giao dịch bị gắn cờ.
- Xử lý các trường hợp biên: danh sách null (ném IllegalArgumentException), danh sách trống (trả về Set rỗng), giao dịch thiếu thông tin địa điểm (location null) thì bỏ qua kiểm tra khoảng cách địa lý.

Hãy trình bày mã nguồn Java hoàn chỉnh trong khối code, có chú thích nghiệp vụ bằng tiếng Việt.
```

---

## Bước 2: Prompt kiểm chứng chéo hiệu năng (Performance Audit Prompt)

```
Bạn hãy đóng vai trò là một Chuyên gia tối ưu hiệu năng thuật toán (Performance Architect) cho hệ thống FinTech.

Dưới đây là mã nguồn lớp FraudDetector đã được tạo ra trước đó. Khi danh sách giao dịch lên tới 10,000 phần tử, thuật toán hiện tại sử dụng hai vòng lặp lồng nhau O(N^2) sẽ gây chậm hệ thống.

Hãy thực hiện các yêu cầu sau:
1. Phân tích điểm nghẽn hiệu năng (bottleneck) trong code hiện tại.
2. Đề xuất và viết lại mã nguồn tối ưu hơn, sử dụng kỹ thuật: gom nhóm các giao dịch theo cardId (Map<String, List<Transaction>>), sau đó sắp xếp mỗi nhóm theo thời gian tăng dần và chỉ so sánh các giao dịch liền kề nhau (lân cận), đưa độ phức tạp từ O(N^2) xuống O(N log N).
3. Giữ nguyên tất cả các ràng buộc nghiệp vụ và xử lý biên ở bước 1.
4. Trình bày kết quả gồm: phân tích hiệu năng (dạng danh sách) và mã nguồn Java hoàn chỉnh đã tối ưu (khối code).
```

---

## Minh chứng thực tế - Log chat 2 lượt

### LUOT CHAT 1: Sinh mã nguồn lần đầu (Bước 1)

**User:**

```
[Code Generation Prompt như ở Bước 1]
```

**AI (Assistant):**

Dưới đây là lớp `FraudDetector` hoàn chỉnh với logic phát hiện giao dịch đáng ngờ:

```java
import java.time.LocalDateTime;
import java.time.Duration;
import java.util.*;

public class FraudDetector {

    private static final double MAX_AMOUNT = 100_000_000.0;
    private static final long SUSPICIOUS_TIME_MINUTES = 10;

    /**
     * Phat hien cac giao dich dang ngo trong danh sach giao dich.
     *
     * @param transactions Danh sach giao dich can kiem tra
     * @return Set<String> chua transactionId cua cac giao dich bi danh dau
     * @throws IllegalArgumentException neu danh sach null
     */
    public Set<String> detectFraud(List<Transaction> transactions) {
        if (transactions == null) {
            throw new IllegalArgumentException("Danh sach giao dich khong duoc null");
        }

        Set<String> flaggedTransactions = new HashSet<>();

        if (transactions.isEmpty()) {
            return flaggedTransactions;
        }

        // Buoc 1: Kiem tra giao dich vuot qua 100,000,000 VND
        for (Transaction txn : transactions) {
            if (txn.getAmount() > MAX_AMOUNT) {
                flaggedTransactions.add(txn.getTransactionId());
            }
        }

        // Buoc 2: Kiem tra hai giao dich lien tiep cung the, khac dia diem, trong 10 phut
        for (int i = 0; i < transactions.size(); i++) {
            Transaction txn1 = transactions.get(i);

            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction txn2 = transactions.get(j);

                // Chi so sanh neu cung cardId
                if (!txn1.getCardId().equals(txn2.getCardId())) {
                    continue;
                }

                // Neu thieu thong tin dia diem thi bo qua
                if (txn1.getLocation() == null || txn2.getLocation() == null) {
                    continue;
                }

                // Kiem tra khac dia diem
                if (txn1.getLocation().equals(txn2.getLocation())) {
                    continue;
                }

                // Tinh khoang thoi gian giua hai giao dich
                long minutesDiff = Math.abs(
                    Duration.between(txn1.getTimestamp(), txn2.getTimestamp()).toMinutes()
                );

                // Neu duoi 10 phut -> danh dau ca hai
                if (minutesDiff < SUSPICIOUS_TIME_MINUTES) {
                    flaggedTransactions.add(txn1.getTransactionId());
                    flaggedTransactions.add(txn2.getTransactionId());
                }
            }
        }

        return flaggedTransactions;
    }
}
```

**Lớp Transaction (giả định):**

```java
import java.time.LocalDateTime;

public class Transaction {
    private String transactionId;
    private String cardId;
    private LocalDateTime timestamp;
    private String location;
    private double amount;

    public Transaction(String transactionId, String cardId,
                       LocalDateTime timestamp, String location, double amount) {
        this.transactionId = transactionId;
        this.cardId = cardId;
        this.timestamp = timestamp;
        this.location = location;
        this.amount = amount;
    }

    public String getTransactionId() { return transactionId; }
    public String getCardId() { return cardId; }
    public LocalDateTime getTimestamp() { return timestamp; }
    public String getLocation() { return location; }
    public double getAmount() { return amount; }
}
```

---

### LUOT CHAT 2: Kiểm chứng chéo hiệu năng và tối ưu (Bước 2)

**User:**

```
[Performance Audit Prompt như ở Bước 2]
```

**AI (Assistant):**

#### Phân tích điểm nghẽn hiệu năng (Bottleneck Analysis)

| Vấn đề | Chi tiết |
|---|---|
| **Thuật toán O(N^2)** | Vòng lặp `for (int i = ...)` lồng `for (int j = i + 1; ...)` dẫn đến số phép so sánh là N*(N-1)/2. Với N = 10,000 -> ~50 triệu phép so sánh. |
| **So sánh toàn bộ cặp** | Ngay cả những giao dịch khác cardId cũng bị đem ra so sánh, gây lãng phí. |
| **Không tận dụng cấu trúc dữ liệu** | Có thể gom nhóm theo cardId trước, chỉ so sánh trong cùng nhóm, giảm số lượng phép so sánh đáng kể. |

#### Mã nguồn tối ưu (O(N log N))

```java
import java.time.LocalDateTime;
import java.time.Duration;
import java.util.*;

public class FraudDetectorOptimized {

    private static final double MAX_AMOUNT = 100_000_000.0;
    private static final long SUSPICIOUS_TIME_MINUTES = 10;

    /**
     * Phat hien giao dich dang ngo voi thuat toan toi uu O(N log N).
     * - Gom nhom theo cardId: O(N)
     * - Sap xep tung nhom theo thoi gian: O(K log K) voi K la so giao dich moi the
     * - So sanh lân cận trong cung nhom: O(K)
     * => Tong: O(N log N)
     */
    public Set<String> detectFraud(List<Transaction> transactions) {
        if (transactions == null) {
            throw new IllegalArgumentException("Danh sach giao dich khong duoc null");
        }

        Set<String> flaggedTransactions = new HashSet<>();

        if (transactions.isEmpty()) {
            return flaggedTransactions;
        }

        // Buoc 1: Kiem tra giao dich vuot nguong tien
        for (Transaction txn : transactions) {
            if (txn.getAmount() > MAX_AMOUNT) {
                flaggedTransactions.add(txn.getTransactionId());
            }
        }

        // Buoc 2: Gom nhom theo cardId
        Map<String, List<Transaction>> groupedByCard = new HashMap<>();
        for (Transaction txn : transactions) {
            groupedByCard
                .computeIfAbsent(txn.getCardId(), k -> new ArrayList<>())
                .add(txn);
        }

        // Buoc 3: Voi moi the, sap xep giao dich theo thoi gian va so sanh lan can
        for (List<Transaction> group : groupedByCard.values()) {
            // Sap xep theo thoi gian tang dan: O(K log K)
            group.sort(Comparator.comparing(Transaction::getTimestamp));

            // Chi so sanh cac giao dich lien ke: O(K)
            for (int i = 0; i < group.size() - 1; i++) {
                Transaction txn1 = group.get(i);
                Transaction txn2 = group.get(i + 1);

                // Bo qua neu thieu thong tin dia diem
                if (txn1.getLocation() == null || txn2.getLocation() == null) {
                    continue;
                }

                // Bo qua neu cung dia diem
                if (txn1.getLocation().equals(txn2.getLocation())) {
                    continue;
                }

                // Tinh khoang thoi gian
                long minutesDiff = Math.abs(
                    Duration.between(txn1.getTimestamp(), txn2.getTimestamp()).toMinutes()
                );

                // Danh dau neu duoi 10 phut
                if (minutesDiff < SUSPICIOUS_TIME_MINUTES) {
                    flaggedTransactions.add(txn1.getTransactionId());
                    flaggedTransactions.add(txn2.getTransactionId());
                }
            }
        }

        return flaggedTransactions;
    }
}
```

#### So sánh độ phức tạp

| Tiêu chí | Code gốc (Bước 1) | Code tối ưu (Bước 2) |
|---|---|---|
| **Thời gian** | O(N^2) ~ 50 triệu phép so sánh | O(N log N) ~ 10,000 * log(10,000) ~ 132,877 phép so sánh |
| **Không gian** | O(1) | O(N) (lưu Map và List) |
| **Cách tiếp cận** | Duyệt lồng nhau toàn bộ | Gom nhóm -> Sắp xếp -> So sánh lân cận |

Với N = 10,000 giao dịch, code tối ưu nhanh hơn khoảng **376 lần** so với code gốc.
