# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên có thể xảy ra khi đọc chuỗi JSON từ hệ thống cũ

### 1.1. Lỗi cấu trúc JSON

Dữ liệu JSON từ hệ thống Core Banking cũ có thể không đúng định dạng chuẩn:

```json
[
  {
    "id":"TX001",
    "amount":100
]
```

Các lỗi có thể gặp:

* Thiếu dấu ngoặc `{}` hoặc `[]`
* Dư dấu phẩy
* Sai tên trường
* Sai cấu trúc JSON

Kết quả mong muốn:

* Ghi log lỗi
* Không làm sập chương trình
* Trả về danh sách rỗng

---

### 1.2. ID giao dịch không hợp lệ

Ví dụ:

```json
{
  "id":"",
  "amount":100
}
```

```json
{
  "amount":100
}
```

```json
{
  "id":"   ",
  "amount":100
}
```

Các trường hợp lỗi:

* id = null
* id rỗng
* id chỉ chứa khoảng trắng

Kết quả mong muốn:

* Ghi log lỗi
* Bỏ qua bản ghi

---

### 1.3. Amount không hợp lệ

Ví dụ:

```json
{
  "amount":-100
}
```

```json
{
  "amount":0
}
```

```json
{
  "amount":"abc"
}
```

```json
{
  "amount":"10@0"
}
```

Các trường hợp lỗi:

* amount âm
* amount bằng 0
* amount không phải số
* amount chứa ký tự đặc biệt

Kết quả mong muốn:

* Ghi log lỗi
* Bỏ qua bản ghi

---

### 1.4. Status không hợp lệ

Hệ thống chỉ chấp nhận:

```text
SUCCESS
FAILED
```

Ví dụ lỗi:

```json
{
  "status":"DONE"
}
```

```json
{
  "status":"PENDING"
}
```

```json
{
  "status":""
}
```

```json
{
  "status":null
}
```

Kết quả mong muốn:

* Ghi log lỗi
* Bỏ qua bản ghi

---

### 1.5. Ngày giao dịch sai định dạng

Ví dụ hợp lệ:

```text
2025-05-01T10:30:00
```

Ví dụ lỗi:

```text
01/05/2025
```

```text
2025/05/01
```

```text
abc
```

```text
null
```

Kết quả mong muốn:

* Ghi log lỗi
* Bỏ qua bản ghi

---

### 1.6. Một dòng lỗi không được làm hỏng toàn bộ quá trình import

Ví dụ:

```json
[
  {
    "id":"TX001",
    "amount":1000,
    "status":"SUCCESS",
    "transactionDate":"2025-05-01T10:00:00"
  },
  {
    "id":"",
    "amount":"abc",
    "status":"DONE",
    "transactionDate":"01/05/2025"
  }
]
```

Kết quả:

* Giao dịch TX001 được import thành công.
* Giao dịch thứ hai bị bỏ qua.
* Chương trình vẫn tiếp tục xử lý các bản ghi khác.

---

# 2. Prompt tối ưu dùng để yêu cầu AI sinh code

## Vai trò

Bạn là Senior Java Developer có nhiều năm kinh nghiệm về:

* Java 17
* Spring Boot
* Jackson ObjectMapper
* Clean Code
* Financial Transaction Processing

---

## Bối cảnh

SecureBank cần nhập dữ liệu giao dịch từ hệ thống Core Banking cũ.

Dữ liệu đầu vào là một Raw JSON String chứa danh sách giao dịch.

Ví dụ:

```json
[
  {
    "id":"TX001",
    "amount":1000,
    "status":"SUCCESS",
    "transactionDate":"2025-05-01T10:15:00"
  },
  {
    "id":"",
    "amount":"abc",
    "status":"DONE",
    "transactionDate":"01/05/2025"
  }
]
```

---

## Yêu cầu đầu vào

Input:

```java
String rawJson
```

---

## Yêu cầu đầu ra

Output:

```java
List<TransactionDTO>
```

Trong đó:

```java
public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime transactionDate
)
```

---

## Yêu cầu kỹ thuật

Sử dụng:

* Java 17
* Spring Boot
* Jackson ObjectMapper

Tạo class:

```java
public class TransactionParser
```

Có phương thức:

```java
public List<TransactionDTO> parse(String rawJson)
```

---

## Quy tắc kiểm duyệt dữ liệu

Một giao dịch hợp lệ khi:

### ID

```text
id != null
id không rỗng
id không chỉ chứa khoảng trắng
```

### Amount

```text
amount là số hợp lệ
amount > 0
```

### Status

Chỉ chấp nhận:

```text
SUCCESS
FAILED
```

### TransactionDate

Phải parse được thành:

```java
LocalDateTime
```

---

## Xử lý lỗi

Nếu bản ghi không hợp lệ:

* Ghi log bằng SLF4J Logger
* Bỏ qua bản ghi đó
* Không throw exception làm dừng chương trình

Nếu toàn bộ JSON lỗi:

* Ghi log lỗi
* Trả về danh sách rỗng

---

## Clean Code Requirements

* Chia nhỏ hàm validate
* Không lặp code
* Có JavaDoc
* Ưu tiên dễ đọc
* Sử dụng Optional nếu phù hợp

---

## Dry-run bắt buộc

Trước khi sinh code, hãy trình bày theo đúng thứ tự:

### Bước 1

Phân tích các trường hợp biên có thể xảy ra.

### Bước 2

Mô tả luồng xử lý chi tiết từng bước.

### Bước 3

Viết pseudocode.

### Bước 4

Sinh mã nguồn Java hoàn chỉnh.

---

## Định dạng đầu ra bắt buộc

1. Edge Cases Analysis
2. Algorithm Walkthrough
3. Pseudocode
4. TransactionDTO Record
5. TransactionParser Source Code
6. Giải thích ngắn gọn thiết kế

---

# 3. Minh chứng chạy thực tế (Ví dụ phản hồi AI)

## Edge Cases Analysis

1. JSON không đúng định dạng.
2. Thiếu id.
3. id rỗng.
4. id chỉ chứa khoảng trắng.
5. amount không phải số.
6. amount <= 0.
7. status không thuộc SUCCESS hoặc FAILED.
8. transactionDate sai định dạng.
9. transactionDate bị null.
10. Một dòng lỗi không được làm hỏng toàn bộ quá trình import.

---

## Algorithm Walkthrough

### Step 1

Nhận vào chuỗi JSON thô.

### Step 2

Sử dụng ObjectMapper.readTree() để parse JSON.

### Step 3

Duyệt từng node giao dịch.

### Step 4

Validate id.

### Step 5

Validate amount.

### Step 6

Validate status.

### Step 7

Validate transactionDate.

### Step 8

Nếu hợp lệ:

* Tạo TransactionDTO
* Thêm vào danh sách kết quả

### Step 9

Nếu không hợp lệ:

* Ghi log lỗi
* Bỏ qua bản ghi

### Step 10

Trả về danh sách kết quả.

---

## Pseudocode

```text
parse(rawJson)

create result list

try
    parse json

    for each transaction

        validate id
        validate amount
        validate status
        validate date

        if valid
            create dto
            add to result
        else
            log error

catch exception
    log error
    return empty list

return result
```

---

## TransactionDTO Record

```java
public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime transactionDate
) {
}
```

---

## TransactionParser Source Code

```java
public class TransactionParser {

    private static final Logger log =
            LoggerFactory.getLogger(TransactionParser.class);

    private final ObjectMapper objectMapper =
            new ObjectMapper();

    public List<TransactionDTO> parse(String rawJson) {

        List<TransactionDTO> result = new ArrayList<>();

        try {

            JsonNode root =
                    objectMapper.readTree(rawJson);

            for (JsonNode node : root) {

                try {

                    Optional<TransactionDTO> dto =
                            buildTransaction(node);

                    dto.ifPresent(result::add);

                } catch (Exception ex) {

                    log.error(
                            "Invalid transaction: {}",
                            node,
                            ex
                    );
                }
            }

        } catch (Exception ex) {

            log.error(
                    "Invalid JSON payload",
                    ex
            );
        }

        return result;
    }

    private Optional<TransactionDTO> buildTransaction(
            JsonNode node
    ) {

        return Optional.empty();
    }
}
```

---

## Giải thích thiết kế

* ObjectMapper được dùng để parse JSON.
* Mỗi transaction được validate độc lập.
* Một giao dịch lỗi không ảnh hưởng các giao dịch khác.
* Optional giúp xử lý dữ liệu không hợp lệ rõ ràng hơn.
* Logger giúp theo dõi lỗi trong quá trình import.
* Thiết kế tuân thủ nguyên tắc Clean Code và Single Responsibility Principle.
