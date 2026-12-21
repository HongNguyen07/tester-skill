<!-- nguồn: https://docs.gopany.tech/doc/nr-zalo-chat-bo-sung-tim-kiem-trong-bo-chon-tai-khoan-cua-bo-loc-hoi-thoai-U8KWVZzgTy | id 7cae829e-6a44-4860-b877-a46c33a17040 | updatedAt 2026-12-21T02:13:00.977Z | tải 2026-12-21 -->

| Request |     |     |     |
|:--------|:----|:----|:----|
| Feature | \[Zalo Chat\] Bổ sung tìm kiếm trong bộ chọn tài khoản của bộ lọc hội thoại | ID  |     |
| Requested by | BA - Nguyễn Thị Phương Thảo | Date | 15/12/2026 |
| Priority | Medium |     |     |
| Status  | Approved |     |     |
| Written by | BA - Nguyễn Thị Phương Thảo |     |     |

## 1. Business Objective

Tại Zalo Chat → Hội thoại → Lọc hội thoại theo thẻ, bộ chọn tài khoản hiển thị toàn bộ tài khoản Zalo đã liên kết. Khi danh sách dài, user phải cuộn để tìm tài khoản cần xem hội thoại.

Bổ sung ô tìm theo tên ngay trong bộ chọn để user tìm nhanh tài khoản cần lọc. Bổ sung chấm trạng thái sau tên để user nhận biết tài khoản đang kết nối, tài khoản đã ngắt kết nối trước khi chọn.

## 2. Scope of Work

### 2.1. In Scope

* Bổ sung tìm kiếm theo tên tài khoản Zalo trong bộ chọn tài khoản của bộ lọc hội thoại.
* Bổ sung chấm trạng thái kết nối trên từng dòng tài khoản trong danh sách và trong kết quả tìm kiếm.

### 2.2. Out of Scope

* Không hỗ trợ tìm theo số điện thoại trong bộ chọn tài khoản.
* Không bổ sung bộ lọc theo trạng thái kết nối.
* Không bổ sung chức năng cho ô tìm thẻ và danh sách thẻ.

## 3. Request

| ID  | Current Behavior | New Behavior | Reason |
|:----|:-----------------|:-------------|:-------|
| NR-01 | Bộ chọn hiển thị danh sách tài khoản. User cuộn danh sách để tìm theo tên. | Bổ sung ô "Tìm kiếm tài khoản". Danh sách cập nhật real time theo từ khóa user nhập. | Giúp user tìm nhanh tài khoản cần xem hội thoại. |
| NR-02 | Dòng tài khoản hiển thị tên tài khoản. | Hiển thị chấm trạng thái sau tên từng tài khoản. | Giúp user nhận biết trạng thái kết nối ngay trong bộ chọn. |

## 4. UI Specification

*Bảng chỉ mô tả các thành phần bổ sung trong bộ chọn tài khoản. Các thành phần hiện có áp dụng theo logic hiển thị và thao tác hiện tại.*

 ![Bộ chọn tài khoản với ô tìm kiếm và chấm trạng thái sau tên tài khoản demo](/api/attachments.redirect?id=6a33d189-9930-4e3d-976a-1c838c5ec51e)

| UI Element | Control Type | Required? | Default Value | Mô tả |
|:-----------|:-------------|:----------|:--------------|:------|
| Tìm kiếm tài khoản | Search input | Không     | Trống         | Nằm ở đầu danh sách xổ xuống, phía trên dòng "Tất cả tài khoản". Hiển thị icon tìm kiếm và placeholder "Tìm kiếm tài khoản". |
| Trạng thái kết nối | Icon         | N/A       | Theo trạng thái tài khoản | Chấm tròn sau tên, căn phải trên từng dòng tài khoản. Chấm xanh biểu thị đang kết nối. Chấm đỏ biểu thị ngắt kết nối. Dòng "Tất cả tài khoản" không hiển thị chấm. |

## 5. User Flow

**UF-01. Tìm và chọn tài khoản để lọc hội thoại**

| Bước | Thao tác của user | Phản hồi của hệ thống |
|:-----|:------------------|:----------------------|
| 1    | Mở bộ chọn tài khoản tại "Lọc hội thoại theo thẻ". | Ô tìm kiếm trống. Hiển thị "Tất cả tài khoản" và toàn bộ tài khoản đã liên kết. Đánh dấu giá trị đang áp dụng. User có thể chọn ngay một giá trị trong danh sách. |
| 2    | Nhập tên tài khoản. | Cập nhật danh sách theo từ khóa mới nhất. Hiển thị các tài khoản khớp. Với từ khóa chưa đủ ngưỡng tìm và trường hợp tìm không có kết quả, hiển thị "Không có tài khoản hợp lệ". User có thể sửa từ khóa ngay tại bước này. |
| 2a   | Xóa hết từ khóa.  | Khôi phục danh sách như bước 1. |
| 3    | Chọn một tài khoản. | Đóng bộ chọn, hiển thị tên tài khoản đã chọn và lọc hội thoại theo tài khoản đó cùng các thẻ đang chọn. |
| 3a   | Chọn "Tất cả tài khoản". | Đóng bộ chọn và hiển thị hội thoại của tất cả tài khoản theo các thẻ đang chọn. |
| 3b   | Bấm ra ngoài khi chưa chọn giá trị mới. | Đóng bộ chọn. Danh sách hội thoại tiếp tục áp dụng giá trị đã chọn trước khi mở. |

## 6. Business Rules

| ID  | Nội dung | Business Rule |
|:----|:---------|:--------------|
| BR-01 | Phạm vi danh sách | Bộ chọn hiển thị toàn bộ tài khoản Zalo đã liên kết, gồm cả tài khoản ngắt kết nối. Khi danh sách dài hơn chiều cao của bộ chọn, user cuộn để xem tiếp theo hành vi hiện tại. Tìm kiếm áp dụng trên toàn bộ danh sách. Kết quả giữ thứ tự hiện tại. |
| BR-02 | Mở bộ chọn và khôi phục danh sách | Mỗi lần mở, ô tìm kiếm trống và giá trị đang áp dụng được đánh dấu. Khi ô trống, kể cả khi user chỉ nhập khoảng trắng, hiển thị "Tất cả tài khoản" ở đầu và toàn bộ tài khoản bên dưới. Ngay khi user nhập một ký tự khác khoảng trắng, ẩn "Tất cả tài khoản". |
| BR-03 | So khớp tên | Hệ thống bỏ khoảng trắng đầu và cuối, gộp nhiều khoảng trắng liên tiếp giữa các từ thành một khoảng trắng. Khi so khớp từ khóa với tên tài khoản, hệ thống bỏ qua dấu câu và ký tự đặc biệt, không phân biệt chữ hoa, chữ thường và dấu tiếng Việt. Tên khớp khi chứa cụm ký tự đã nhập ở bất kỳ vị trí nào, đúng thứ tự và liền nhau sau khi xử lý. |
| BR-04 | Ngưỡng tìm kiếm | Bắt đầu tìm từ 2 ký tự chữ, số. Khoảng trắng, dấu câu và ký tự đặc biệt không được tính vào ngưỡng. Nếu ô có nội dung khác khoảng trắng nhưng chưa đủ 2 ký tự dùng để tìm, hiển thị NOTI-01. Ví dụ gồm `a`, `a@`, `@@`. |
| BR-05 | Cập nhật kết quả | Khi đủ ngưỡng, danh sách cập nhật real time theo từ khóa mới nhất. Mỗi tài khoản khớp hiển thị trên một dòng, kèm chấm trạng thái. Khi không có tên khớp, hiển thị NOTI-01. Kết quả của từ khóa trước không thay thế kết quả hiện tại, kể cả khi user vừa xóa hết từ khóa. |
| BR-06 | Áp dụng lựa chọn | Nhập, sửa và xóa từ khóa chỉ cập nhật danh sách trong bộ chọn. User chọn một giá trị để áp dụng bộ lọc tài khoản. Khi chỉ còn một kết quả, hệ thống vẫn chờ user chọn. Các thẻ đang chọn tiếp tục được áp dụng. |

## 7. Notification

| ID  | Trường hợp | Nội dung hiển thị | Vị trí |
|:----|:-----------|:------------------|:-------|
| NOTI-01 | \[1\] Ô có nội dung khác khoảng trắng nhưng chưa đủ 2 ký tự dùng để tìm. \[2\] Đủ ngưỡng tìm và không có tên tài khoản khớp. | Không có tài khoản hợp lệ | Trong danh sách xổ xuống, dưới ô tìm kiếm. |

## 8. Acceptance Criteria

| ID  | Scenarios | Given | When | Then |
|:----|:----------|:------|:-----|:-----|
| AC-01 | Mở và cuộn danh sách | Bộ lọc đang chọn tài khoản A. Workspace có nhiều tài khoản đã liên kết. | Mở bộ chọn và cuộn đến cuối danh sách. | Ô tìm kiếm trống. "Tất cả tài khoản" đứng đầu, A được đánh dấu. User cuộn để xem đủ các tài khoản đã liên kết. |
| AC-02 | Tìm theo một phần tên | Danh sách có tài khoản "Demo Miền Bắc". User chưa cuộn đến dòng này. | Nhập  `MIEN   b@a` . | Kết quả hiển thị "Demo Miền Bắc". Dòng "Tất cả tài khoản" được ẩn. |
| AC-03 | Ngưỡng bắt đầu tìm | Danh sách có "Demo An". | \[1\] Nhập `a`. \[2\] Nhập `a@`. \[3\] Nhập `@@`. \[4\] Nhập `an`. | \[1\]–\[3\] Hiển thị "Không có tài khoản hợp lệ". \[4\] Hiển thị các tài khoản khớp, gồm "Demo An". Cả bốn trường hợp đều ẩn "Tất cả tài khoản". |
| AC-04 | Từ khóa không khớp và khôi phục danh sách | Bộ chọn đang mở. | \[1\] Nhập một tên đủ 2 ký tự và không khớp tài khoản nào. \[2\] Xóa hết từ khóa. \[3\] Nhập toàn khoảng trắng. | \[1\] Chỉ hiển thị "Không có tài khoản hợp lệ" dưới ô tìm kiếm. \[2\], \[3\] Hiển thị "Tất cả tài khoản" và toàn bộ tài khoản theo thứ tự ban đầu. |
| AC-05 | Hiển thị trạng thái và thứ tự kết quả | "Demo A" đang kết nối, đứng trước "Demo B" đã ngắt kết nối. | Mở bộ chọn, sau đó nhập `demo`. | Trước và sau khi tìm, A đứng trước B. Sau tên A có chấm xanh, sau tên B có chấm đỏ. Dòng "Tất cả tài khoản" khi hiển thị không có chấm. |
| AC-06 | Đóng bộ chọn khi chưa chọn kết quả | Bộ lọc đang áp dụng tài khoản A và một thẻ. | Tìm tên B để danh sách chỉ còn B. Bấm ra ngoài, sau đó mở lại. | Trong lúc tìm và sau khi đóng, danh sách hội thoại vẫn lọc theo A và thẻ đã chọn. Khi mở lại, ô tìm kiếm trống, hiển thị đầy đủ danh sách và đánh dấu A. |
| AC-07 | Chọn tài khoản và trở về tất cả tài khoản | Bộ lọc đang áp dụng một thẻ. | \[1\] Tìm và chọn B. \[2\] Mở lại bộ chọn, chọn "Tất cả tài khoản". | \[1\] Bộ chọn đóng và hiển thị tên B. Danh sách hội thoại lọc theo B và thẻ đang chọn. \[2\] Bộ chọn đóng và hiển thị "Tất cả tài khoản". Danh sách hội thoại lọc theo cùng thẻ trên tất cả tài khoản. |
| AC-08 | Đổi từ khóa liên tiếp | "Demo An" và "Demo Tú" lần lượt khớp với `an` và `tu`. | \[1\] Nhập `an`, đổi ngay thành `tu`. \[2\] Xóa hết từ khóa. | \[1\] Chỉ hiển thị kết quả của `tu`. \[2\] Hiển thị lại "Tất cả tài khoản" và toàn bộ danh sách. Kết quả tìm trước đó không ghi đè danh sách này. |

## 9. Change Log

| Version | Date | Written by | Change Description |
|:--------|:-----|:-----------|:-------------------|
| 1.0     | 15/12/2026 | BA - Nguyễn Thị Phương Thảo | Tạo mới đặc tả tìm kiếm và hiển thị trạng thái kết nối trong bộ chọn tài khoản. |