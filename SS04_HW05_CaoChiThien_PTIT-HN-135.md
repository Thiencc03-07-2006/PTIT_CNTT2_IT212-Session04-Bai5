Dưới đây là bài làm theo đúng yêu cầu 2 bước + quy trình + log minh họa đầy đủ.

---

# 1. Ý tưởng thiết kế quy trình 2 bước

Quy trình được thiết kế theo mô hình **Generate → Audit → Optimize**:

* **Bước 1 (Code Generation Prompt)**: ép AI sinh ra phiên bản đầu tiên theo đúng nghiệp vụ Fraud Detection, chấp nhận thuật toán đơn giản O(N²) để đảm bảo đúng logic.
* **Bước 2 (Performance Audit Prompt)**: đóng vai trò “kiểm toán hiệu năng”, phân tích bottleneck (nested loop), sau đó yêu cầu tái cấu trúc sang mô hình tối ưu hơn (sort + sliding window theo cardId), giảm xuống O(N log N).

→ Mục tiêu: không chỉ sinh code đúng, mà còn có vòng phản biện để tối ưu hóa hiệu năng như trong hệ thống production.

---

# 2. Prompt Bước 1 – Sinh mã nguồn (Code Generation Prompt)

Bạn hãy đóng vai trò là một Java Backend Engineer trong hệ thống FinTech “SmartCheck”.

Nhiệm vụ: xây dựng lớp FraudDetector để phát hiện giao dịch đáng ngờ.

## Yêu cầu nghiệp vụ

Một giao dịch bị coi là đáng ngờ nếu:

1. Giá trị giao dịch > 100,000,000 VND → đánh dấu fraud ngay.
2. Hai giao dịch liên tiếp cùng cardId:

   * xảy ra ở 2 địa điểm khác nhau
   * trong khoảng thời gian < 10 phút
     → cả hai giao dịch đều bị đánh dấu fraud.

## Yêu cầu kỹ thuật

* Sử dụng Java 8
* Sử dụng `LocalDateTime` để xử lý thời gian
* Input: `List<Transaction>`
* Output: `List<Transaction>` đã được gắn cờ fraud (boolean field)
* Xử lý edge cases:

  * null input
  * danh sách rỗng
  * thiếu location hoặc timestamp

## Ràng buộc

* Ưu tiên code dễ hiểu, đúng logic hơn tối ưu hiệu năng
* Có thể sử dụng thuật toán O(N²)
* Không cần tối ưu hiệu năng ở bước này

## Output

* Trả về code Java hoàn chỉnh
* Có class Transaction nếu cần

---

# 3. Log Chat Bước 1 (AI sinh code O(N²))

## AI Response (Bước 1)

```java id="fraud001"
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

class Transaction {
    String cardId;
    double amount;
    String location;
    LocalDateTime time;
    boolean fraud;

    public Transaction(String cardId, double amount, String location, LocalDateTime time) {
        this.cardId = cardId;
        this.amount = amount;
        this.location = location;
        this.time = time;
        this.fraud = false;
    }
}

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        int n = transactions.size();

        for (int i = 0; i < n; i++) {

            Transaction t1 = transactions.get(i);

            if (t1.amount > 100_000_000) {
                t1.fraud = true;
            }

            for (int j = i + 1; j < n; j++) {

                Transaction t2 = transactions.get(j);

                if (t1.cardId.equals(t2.cardId)) {

                    long minutes = Duration.between(t1.time, t2.time).toMinutes();

                    if (minutes < 10 &&
                        !t1.location.equals(t2.location)) {

                        t1.fraud = true;
                        t2.fraud = true;
                    }
                }
            }
        }

        return transactions;
    }
}
```

---

# 4. Prompt Bước 2 – Kiểm chứng & tối ưu hiệu năng

Bạn hãy đóng vai trò là một Java Performance Engineer.

Dưới đây là code FraudDetector:

```java
// (code O(N²) từ bước 1 được cung cấp)
```

## Nhiệm vụ

1. Phân tích độ phức tạp thuật toán hiện tại
2. Xác định bottleneck hiệu năng khi số lượng giao dịch = 10,000
3. Chỉ ra vì sao nested loop gây chậm hệ thống
4. Đề xuất hướng tối ưu hóa thuật toán

## Ràng buộc tối ưu

* Không thay đổi logic nghiệp vụ Fraud Detection
* Giảm độ phức tạp từ O(N²) xuống O(N log N)
* Gợi ý kỹ thuật:

  * Grouping theo cardId
  * Sort theo timestamp
  * So sánh chỉ các phần tử lân cận (sliding window)

## Output

* Phân tích hiệu năng
* Thuật toán tối ưu đề xuất
* Code Java tối ưu hoàn chỉnh

---

# 5. Log Chat Bước 2 (Phân tích + tối ưu)

## AI Response (Bước 2)

### 1. Phân tích hiệu năng

* Thuật toán hiện tại:

  * Nested loop → O(N²)
* Với 10,000 giao dịch:

  * ~100,000,000 phép so sánh
    → gây latency cao / timeout

---

### 2. Bottleneck

* So sánh tất cả cặp giao dịch
* Không tận dụng:

  * grouping theo cardId
  * tính chất thời gian tăng dần

---

### 3. Hướng tối ưu

* Bước 1: group theo `cardId`
* Bước 2: sort theo `LocalDateTime`
* Bước 3: chỉ so sánh giao dịch lân cận trong 10 phút

→ Complexity:

* Sort: O(N log N)
* Scan: O(N)

=> Tổng: **O(N log N)**

---

## 4. Code tối ưu (Final)

```java id="fraud002"
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.*;

class Transaction {
    String cardId;
    double amount;
    String location;
    LocalDateTime time;
    boolean fraud;

    public Transaction(String cardId, double amount, String location, LocalDateTime time) {
        this.cardId = cardId;
        this.amount = amount;
        this.location = location;
        this.time = time;
        this.fraud = false;
    }
}

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        Map<String, List<Transaction>> grouped = new HashMap<>();

        for (Transaction t : transactions) {

            if (t.amount > 100_000_000) {
                t.fraud = true;
            }

            grouped
                .computeIfAbsent(t.cardId, k -> new ArrayList<>())
                .add(t);
        }

        for (List<Transaction> list : grouped.values()) {

            list.sort(Comparator.comparing(t -> t.time));

            for (int i = 1; i < list.size(); i++) {

                Transaction prev = list.get(i - 1);
                Transaction curr = list.get(i);

                long minutes = Duration.between(prev.time, curr.time).toMinutes();

                if (minutes < 10 &&
                    !prev.location.equals(curr.location)) {

                    prev.fraud = true;
                    curr.fraud = true;
                }
            }
        }

        return transactions;
    }
}
```

---

# 6. Kết luận

Quy trình 2 bước này tạo ra một pipeline chuẩn production:

* **Bước 1**: đảm bảo đúng nghiệp vụ (correctness-first, O(N²) chấp nhận)
* **Bước 2**: kiểm toán hiệu năng và tối ưu hóa (performance-first)

👉 Kết quả cuối:

* Logic giữ nguyên
* Hiệu năng tăng từ **O(N²) → O(N log N)**
* Code phù hợp hệ thống FinTech thực tế xử lý dữ liệu lớn
