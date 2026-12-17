<!-- nguồn: https://docs.gopany.tech/doc/cr-zalo-chat-mo-lien-ket-va-thong-bao-sao-chep-trong-popup-tin-ghim-N5cjpwtiyj | id a3e7aaf8-232d-4711-b8f1-06b87bcff98c | updatedAt 2026-12-16T06:18:19.011Z | tải 2026-12-17 -->

| **Change Request** | <br> | <br> | <br> |
|----------------|-----|-----|-----|
| Feature        | \[Zalo Chat\]<br>Mở liên kết và thông báo sao chép trong popup tin ghim | ID  | <br> |
| Requested by   | <br> | Date | 13/11/2026 |
| Priority       | Medium | <br> | <br> |
| Status         | Approved | <br> | <br> |
| Written by     | BA - Nguyễn Thị Phương Thảo | <br> | <br> |

## 1. Current Situation

Trong popup **Tin nhắn** của tin ghim, URL hiển thị dưới dạng văn bản. User phải sao chép và dán URL vào thanh địa chỉ trình duyệt để mở trang.

Khi sao chép nội dung tin ghim thành công, popup chưa có toast xác nhận kết quả. User khó nhận biết nội dung đã được sao chép vào bộ nhớ tạm.

## 2. Expectation

| Mục tiêu | Nội dung |
|:---------|:---------|
| Mở trực tiếp liên kết | URL trong nội dung popup hiển thị dưới dạng liên kết. User click để mở đúng địa chỉ trong tab trình duyệt mới. |
| Thông báo kết quả sao chép | Hiển thị toast message khi thao tác sao chép thành công và khi thao tác thất bại. |

## 3. Scope of Work

### 3.1. In Scope

* Nhận diện, hiển thị và mở URL trong popup **Tin nhắn** của tin ghim trên Zalo Chat, áp dụng cho tin bình thường, tin đã thu hồi và tin đã xóa.
* Hiển thị toast message theo kết quả sao chép qua icon **Sao chép** trong popup này.
* Giữ nguyên logic nghiệp vụ hiện tại của popup **Tin nhắn**, gồm điều kiện mở, đóng, hiển thị nội dung theo trạng thái tin và thao tác sao chép.

### 3.2. Out of Scope

* Không bổ sung điều kiện mở popup, điều hướng đến tin nhắn trong khung chat và quyền xem lịch sử nhóm.
* Không thay đổi nội dung được sao chép và trạng thái khả dụng của icon **Sao chép**.

## 4. Change Details

| ID  | Current Behavior | New Behavior | Reason |
|:----|:-----------------|:-------------|:-------|
| CR-01 | URL trong nội dung popup hiển thị dưới dạng văn bản. User phải sao chép và dán URL vào thanh địa chỉ trình duyệt để mở trang. | Hiển thị từng URL dưới dạng liên kết có màu và gạch chân. Khi user click, mở đúng URL trong tab trình duyệt mới. Popup vẫn mở trên tab Zalo Chat tại vị trí đang đọc. | Giảm thao tác sao chép và dán URL thủ công khi user cần truy cập địa chỉ trong tin ghim. |
| CR-02 | Popup chưa có toast xác nhận khi sao chép thành công. | Khi user click icon **Sao chép**, hiển thị toast message theo mẫu hiện tại của hệ thống, tương ứng với kết quả sao chép. Nội dung từng toast được quy định tại mục 6. | Giúp user nhận biết nội dung đã được sao chép thành công và biết khi nào cần thử lại. |

## 5. Business Rules

| ID  | Nội dung | Mô tả |
|:----|:---------|:------|
| BR-01 | Nhận diện và hiển thị URL | Hệ thống nhận diện từng URL trong nội dung đang hiển thị trong popup **Tin nhắn**, gồm địa chỉ bắt đầu bằng `http://`, `https://` và địa chỉ web viết ngắn như `www.example.com`, `zalo.me/g/…`. Mỗi URL được hiển thị thành một liên kết có màu và gạch chân. Phần văn bản và dấu câu nằm ngoài URL giữ nguyên cách hiển thị. |
| BR-02 | Mở liên kết | Khi user click liên kết, trình duyệt mở đúng địa chỉ trong tab mới, gồm đầy đủ đường dẫn, tham số và phần sau dấu `#` nếu có. |
| BR-03 | Trạng thái popup sau khi mở liên kết | Popup **Tin nhắn** vẫn mở trên tab Zalo Chat và giữ vị trí cuộn tại thời điểm user click liên kết. |
| BR-04 | Thông báo kết quả sao chép | Sau khi có kết quả ghi nội dung vào bộ nhớ tạm, hiển thị toast message tương ứng. Popup vẫn mở sau thao tác. |

## 6. Toast Notification

| ID  | Điều kiện hiển thị | Tiêu đề | Nội dung |
|:----|:-------------------|:--------|:---------|
| TOAST-01 | Nội dung đã được ghi vào bộ nhớ tạm thành công. | **Thành công** | **Đã sao chép vào bộ nhớ tạm** |
| TOAST-02 | Thao tác ghi nội dung vào bộ nhớ tạm thất bại. | **Thất bại** | **Không thể sao chép nội dung. Vui lòng thử lại.** |

## 7. Acceptance Criteria

| ID  | Scenarios | Given | When | Then |
|:----|:----------|:------|:-----|:-----|
| AC-01 | Tin văn bản chứa nhiều URL | Popup hiển thị một tin có URL bắt đầu bằng `http://`, URL bắt đầu bằng `https://` và địa chỉ web viết ngắn. Có dấu câu đứng sau một URL. | User click từng liên kết. | Từng URL có màu liên kết và gạch chân. Mỗi lần click mở đúng địa chỉ tương ứng trong tab mới. Dấu câu đứng ngoài URL vẫn hiển thị dưới dạng văn bản. |
| AC-02 | Mở URL và quay lại popup | Popup đang mở tại vị trí user đã cuộn đến. URL có đường dẫn và tham số. | User click URL rồi quay lại tab Zalo Chat. | Trình duyệt mở đúng địa chỉ với đầy đủ đường dẫn và tham số trong tab mới. Popup vẫn mở tại vị trí cuộn trước khi click. |
| AC-03 | URL trong mô tả ảnh | Popup hiển thị tin ảnh có URL trong phần mô tả. | User click URL trong mô tả. | URL hiển thị thành liên kết và mở đúng địa chỉ trong tab mới. |
| AC-04 | Nội dung không chứa URL | Popup hiển thị nội dung văn bản không chứa URL. | User xem nội dung popup. | Nội dung hiển thị dưới dạng văn bản. |
| AC-05 | URL trong tin đã thu hồi | Popup của tin ghim đã thu hồi đang hiển thị nội dung có URL. | User click URL. | URL hiển thị thành liên kết và mở đúng địa chỉ trong tab mới. |
| AC-06 | URL trong tin đã xóa | Popup của tin ghim đã xóa đang hiển thị nội dung có URL. | User click URL. | URL hiển thị thành liên kết và mở đúng địa chỉ trong tab mới. |
| AC-07 | Sao chép thành công | Popup hiển thị tin văn bản có URL và nhiều dòng. Icon **Sao chép** khả dụng. | User bấm icon **Sao chép**, sau đó dán nội dung. | Sau khi sao chép thành công, toast **Thành công** với nội dung **Đã sao chép vào bộ nhớ tạm** hiển thị khi popup đang mở. Nội dung dán ra đủ văn bản, URL và các ký tự xuống dòng. |
| AC-08 | Sao chép thất bại | Popup đang mở. Icon **Sao chép** khả dụng. Trình duyệt từ chối ghi vào bộ nhớ tạm. | User bấm icon **Sao chép**. | Hiển thị TOAST-02. Popup vẫn mở để user có thể thử lại. |

## 8. Data Migration

Áp dụng nhận diện, hiển thị và mở liên kết cho cả tin đã ghim trước thời điểm triển khai và tin ghim mới. Sau triển khai, khi user mở lại popup của tin ghim cũ, URL trong nội dung đang hiển thị có thể bấm mở ngay theo cùng quy tắc áp dụng cho tin ghim mới.

## 9. Change Log

| Version | Date | Nội dung thay đổi | Reason |
|:--------|:-----|:------------------|:-------|