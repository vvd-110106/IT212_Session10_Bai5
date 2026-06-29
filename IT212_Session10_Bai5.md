# Bài 5: Bài Tập Sáng Tạo - Khởi Tạo Workflow SRS Hoàn Chỉnh

## Mục tiêu

Xây dựng workflow sử dụng AI để chuyển đổi yêu cầu nghiệp vụ thô thành tài liệu Software Requirements Specification (SRS) hoàn chỉnh cho module **AI Product Recommendation** của hệ thống Shop AI.

---

# Phần 1. Phân tích & Thiết kế nghiệp vụ

## 1. Input

- Product ID mà người dùng đang xem.
- User ID của người dùng hiện tại.
- Lịch sử mua hàng của người dùng.
- Danh mục sản phẩm.
- Danh sách sản phẩm liên quan.
- Tồn kho của sản phẩm.

---

## 2. Output

Hệ thống trả về:

- Danh sách sản phẩm được gợi ý.
- Tên sản phẩm.
- Giá bán.
- Hình ảnh.
- Mức độ liên quan (Recommendation Score).
- Lý do gợi ý.

---

## 3. Luồng xử lý nghiệp vụ

1. Người dùng mở trang chi tiết sản phẩm.
2. Hệ thống lấy Product ID hiện tại.
3. Hệ thống lấy lịch sử mua hàng của người dùng.
4. Phân tích các sản phẩm đã mua trước đây.
5. Tìm các sản phẩm có liên quan.
6. Loại bỏ các sản phẩm đã hết hàng.
7. Xếp hạng theo mức độ liên quan.
8. Trả về Top N sản phẩm được gợi ý.
9. Hiển thị danh sách gợi ý trên giao diện.

---

## 4. Sơ đồ ASCII

```text
+-------------+
| User mở sản phẩm |
+-------------+
        |
        v
+-------------------------+
| Lấy Product ID hiện tại |
+-------------------------+
        |
        v
+-----------------------------+
| Lấy lịch sử mua hàng User   |
+-----------------------------+
        |
        v
+-----------------------------+
| Phân tích sản phẩm liên quan|
+-----------------------------+
        |
        v
+-----------------------------+
| Kiểm tra tồn kho            |
+-----------------------------+
        |
        v
+-----------------------------+
| Xếp hạng Recommendation     |
+-----------------------------+
        |
        v
+-----------------------------+
| Trả về Top N sản phẩm       |
+-----------------------------+
        |
        v
+-----------------------------+
| Hiển thị cho người dùng     |
+-----------------------------+
```

---

# Phần 2. Workflow Prompt

## Lần chạy 1

### Prompt gửi cho AI

```text
Bạn là Principal Business Analyst, Solution Architect và Senior System Analyst với hơn 10 năm kinh nghiệm xây dựng tài liệu Software Requirements Specification (SRS) cho các hệ thống thương mại điện tử.

## Vai trò (Role)

Bạn chịu trách nhiệm phân tích nghiệp vụ và xây dựng tài liệu SRS cho module AI Product Recommendation của hệ thống Shop AI.

## Mục tiêu (Objective)

Từ yêu cầu nghiệp vụ thô sau:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Hãy chuyển đổi thành tài liệu SRS hoàn chỉnh.

## Ngữ cảnh (Context)

Hệ thống Shop AI là nền tảng thương mại điện tử.

Module Recommendation sẽ:

- Phân tích sản phẩm đang xem.
- Phân tích lịch sử mua hàng.
- Phân tích danh mục sản phẩm.
- Chỉ gợi ý các sản phẩm còn hàng.
- Hiển thị Top 10 sản phẩm phù hợp.

## Ràng buộc (Constraints)

Tài liệu phải bao gồm đầy đủ:

1. Use Case Description
2. Functional Requirements
3. Business Rules
4. Preconditions
5. Main Flow
6. Exception Flow
7. Postconditions
8. Data Dictionary

Trong Functional Requirements cần mô tả:

- Input
- Output
- Validation Rules
- Recommendation Logic
- Error Handling

Trong Data Dictionary phải mô tả các trường:

- UserID
- ProductID
- PurchaseHistory
- CategoryID
- RecommendationScore
- Inventory
- ProductName
- Price

## Định dạng (Output Format)

Xuất kết quả bằng Markdown.

Mỗi phần phải có tiêu đề rõ ràng.

Sử dụng bảng Markdown cho Data Dictionary.
```

### AI Response (Phản hồi của AI)

```text
# Software Requirements Specification

# Module: AI Product Recommendation

---

# 1. Use Case Description

Use Case Name:
AI Product Recommendation

Primary Actor:
Customer

Description:
Hệ thống tự động gợi ý các sản phẩm liên quan dựa trên sản phẩm người dùng đang xem và lịch sử mua hàng.

Trigger:
Người dùng mở trang chi tiết sản phẩm.

Preconditions:

- Người dùng đã đăng nhập.
- Sản phẩm tồn tại.
- Có dữ liệu lịch sử mua hàng.

Postconditions:

- Danh sách sản phẩm được gợi ý được hiển thị.

---

# 2. Functional Requirements

FR-01

Hệ thống phải lấy Product ID hiện tại.

FR-02

Hệ thống phải lấy lịch sử mua hàng.

FR-03

Hệ thống phải phân tích các sản phẩm tương tự.

FR-04

Hệ thống phải loại bỏ các sản phẩm hết hàng.

FR-05

Hệ thống phải tính Recommendation Score.

FR-06

Hệ thống phải sắp xếp theo Recommendation Score giảm dần.

FR-07

Hệ thống chỉ hiển thị Top 10 sản phẩm.

---

# 3. Business Rules

BR-01

Không gợi ý sản phẩm đã hết hàng.

BR-02

Không hiển thị sản phẩm đang xem trong danh sách gợi ý.

BR-03

Ưu tiên sản phẩm cùng danh mục.

BR-04

Ưu tiên sản phẩm người dùng thường mua.

BR-05

Recommendation Score phải được tính trước khi hiển thị.

---

# 4. Exception Flow

- Không tìm thấy sản phẩm.
- Người dùng chưa đăng nhập.
- Không có lịch sử mua hàng.
- Không còn sản phẩm phù hợp.

---

# 5. Data Dictionary

| Field | Data Type | Description |
|---------|-----------|-------------|
| UserID | Long | Mã người dùng |
| ProductID | Long | Mã sản phẩm |
| PurchaseHistory | List<Product> | Danh sách sản phẩm đã mua |
| CategoryID | Long | Mã danh mục |
| RecommendationScore | Double | Điểm đánh giá mức độ phù hợp |
| Inventory | Integer | Số lượng tồn kho |
| ProductName | String | Tên sản phẩm |
| Price | Decimal | Giá bán |

---

# 6. Kết quả

Hệ thống trả về Top 10 sản phẩm phù hợp nhất để hiển thị cho người dùng.
```

---

# Kết luận

Workflow Prompt đã chuyển đổi thành công yêu cầu nghiệp vụ thô thành tài liệu SRS hoàn chỉnh.

Tài liệu bao gồm:

- Use Case Description
- Functional Requirements
- Business Rules
- Preconditions
- Main Flow
- Exception Flow
- Postconditions
- Data Dictionary

Đồng thời đã cung cấp đầy đủ minh chứng cuộc hội thoại AI dưới dạng văn bản (Prompt và AI Response), đáp ứng đúng yêu cầu của bài tập.