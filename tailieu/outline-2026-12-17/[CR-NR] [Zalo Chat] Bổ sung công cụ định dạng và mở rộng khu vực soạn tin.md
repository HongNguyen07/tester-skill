<!-- nguồn: https://docs.gopany.tech/doc/crnr-zalo-chat-bo-sung-cong-cu-dinh-dang-va-mo-rong-khu-vuc-soan-tin-SvMVlbBERM | id ebc516c2-303f-4075-ba61-b4dd8ac80036 | updatedAt 2026-12-17T04:33:16.027Z | tải 2026-12-17 -->

| Request |     |     |     |
|:--------|:----|:----|:----|
| Feature | \[Zalo Chat\]<br>Bổ sung công cụ định dạng và mở rộng khu vực soạn tin | ID  | —   |
| Requested by | Mingi- Khách hàng | Date | 14/11/2026 |
| Priority | Medium |     |     |
| Status  | Approved |     |     |
| Written by | BA - Nguyễn Thị Phương Thảo |     |     |

## 1. Business Objective

Khu vực soạn tin trong Zalo Chat có chiều cao giới hạn và mới hỗ trợ một số công cụ định dạng văn bản. Bổ sung công cụ định dạng và thao tác mở rộng khu vực soạn tin để user dễ trình bày, kiểm tra và chỉnh sửa tin nhắn dài ngay trong hội thoại.

## 2. Expectation

| Mục tiêu | Nội dung |
|:---------|:---------|
| Mở rộng khu vực soạn tin | Click Mở rộng trên thanh định dạng để vùng soạn chiếm khoảng 2/3 chiều cao khu vực hội thoại. Click Thu gọn để trở về chiều cao thông thường và tiếp tục dùng thanh định dạng. |
| Bật và tắt thanh định dạng | Click icon A để hiện, ẩn thanh định dạng. Ctrl + Shift + X thực hiện cùng hành vi. Nếu thanh định dạng được ẩn lúc vùng soạn đang mở rộng, vùng soạn đồng thời thu gọn. Khi hiện lại thanh định dạng, vùng soạn ở chiều cao thu gọn. |
| Tiếp tục tại vị trí đang chỉnh sửa | Khi hiện, ẩn thanh định dạng và khi đổi chiều cao vùng soạn, vị trí chèn chữ vẫn nhìn thấy ngay sau thao tác. Nếu đang bôi đen chữ, vùng chọn được giữ. |
| Quay lại hội thoại đang soạn | Khi rời hội thoại lúc vùng soạn đang mở rộng rồi quay lại, vùng soạn thu gọn, thanh định dạng vẫn hiện và bản nháp giữ nội dung, định dạng. |
| Trình bày nội dung | User gạch ngang, đổi cỡ đúng phần chữ được chọn, thụt lề theo đoạn văn thường và xóa định dạng theo phạm vi thao tác. |
| Sửa lại từng bước | Click Hoàn tác để lùi một bước chỉnh sửa, click Làm lại để khôi phục một bước vừa hoàn tác. |
| Nhận biết công cụ | Hover lên từng icon để xem tooltip tiếng Việt tương ứng. |

## 3. Scope of Work

### 3.1. In Scope

Áp dụng cho khu vực soạn tin trong hội thoại cá nhân và hội thoại nhóm trên Zalo Chat web desktop.

* Bổ sung Mở rộng / Thu gọn, phím tắt Ctrl + Shift + X và hành vi của icon A khi khu vực soạn tin đang mở rộng.
* Bổ sung Gạch ngang chữ, Cỡ chữ, Xóa tất cả định dạng, Tăng thụt lề, Xóa thụt lề, Hoàn tác và Làm lại.
* Hiển thị tooltip tiếng Việt cho công cụ định dạng.
* Giữ nguyên logic và hành vi hiện tại của các công cụ In đậm, In nghiêng, Gạch chân, Danh sách dấu đầu dòng, Danh sách đánh số, Màu chữ và Bỏ màu. Giữ nguyên thao tác xuống đoạn bằng Enter và xuống dòng trong cùng đoạn bằng Shift + Enter.

### 3.2. Out of Scope

* Không hỗ trợ tạo liên kết (Create link) từ thanh định dạng.
* Không bổ sung danh sách lồng nhau bằng công cụ thụt lề.

## 4. Definition

*Note: Hover icon hiển thị tooltip tương ứng.*

| Tooltip | Mô tả |
|:--------|:------|
| Định dạng văn bản | Hiện và ẩn thanh định dạng. |
| In đậm  | In đậm chữ. |
| In nghiêng | In nghiêng chữ. |
| Gạch chân | Gạch chân chữ. |
| Gạch ngang chữ | Gạch ngang chữ. |
| Cỡ chữ  | Đổi cỡ chữ. |
| Màu chữ | Đổi màu chữ. |
| Xóa tất cả định dạng | Đưa nội dung trong phạm vi thao tác về định dạng mặc định. |
| Danh sách dấu đầu dòng | Trình bày nội dung dưới dạng danh sách dấu đầu dòng. |
| Danh sách đánh số | Trình bày nội dung dưới dạng danh sách đánh số. |
| Tăng thụt lề | Dịch đoạn văn thường vào thêm một mức. |
| Xóa thụt lề | Đưa đoạn văn thường về lề mặc định. |
| Hoàn tác | Lùi một bước chỉnh sửa. |
| Làm lại | Khôi phục một bước vừa hoàn tác. |
| Mở rộng | Tăng chiều cao khu vực soạn tin. |
| Thu gọn | Trả khu vực soạn tin về chiều cao thông thường. |

## 5. Request

| ID  | Current Behavior | New Behavior | Reason |
|:----|:-----------------|:-------------|:-------|
| NR-01 | N/A              | Bổ sung nút Mở rộng / Thu gọn trên thanh định dạng. Khi mở rộng, khu vực soạn tin sử dụng khoảng 2/3 chiều cao khu vực hội thoại. Khi thu gọn, khu vực soạn tin trở về chiều cao thông thường và thanh định dạng vẫn hiển thị. | Tăng diện tích soạn và chỉnh sửa tin nhắn dài. |
| NR-02 | Click icon A để hiện, ẩn thanh định dạng. | Bổ sung phím tắt Ctrl + Shift + X với hành vi tương tự click icon A. Khi thanh định dạng đang ẩn, thao tác sẽ hiện thanh và giữ khu vực soạn tin ở chiều cao thu gọn. Khi thanh định dạng đang hiện, thao tác sẽ ẩn thanh. Nếu khu vực soạn tin đang mở rộng, thao tác đồng thời thu gọn khu vực soạn tin. Khi hiện lại thanh định dạng, khu vực soạn tin vẫn ở chiều cao thu gọn. | Giúp user chuyển nhanh giữa các trạng thái soạn tin. |
| NR-03 | N/A              | Bổ sung Gạch ngang chữ. Khi bôi đen, click icon để gạch ngang phần chữ được chọn. Khi chỉ đặt con trỏ, trạng thái gạch ngang áp dụng cho phần chữ gõ tiếp. | Giúp user đánh dấu phần chữ cần gạch ngang trong tin nhắn. |
| NR-04 | N/A              | Bổ sung **Cỡ chữ**. Click icon **Cỡ chữ**để mở popover. Các lựa chọn và giá trị tương ứng gồm:<br><br>•**Rất lớn**~~(27 pt)~~ (20)<br>•**Lớn**~~(24 pt)~~ (18)<br>•**Trung bình**(~~20 pt~~  15, mặc định)<br>•**Nhỏ**~~(17 pt)~~  (13)<br>***==(v1.0.1)==***<br>Popover hiển thị tên lựa chọn. Giá trị trong ngoặc dùng để áp dụng định dạng. Khi có vùng bôi đen, cỡ đã chọn áp dụng cho đúng phần chữ đó. Khi chỉ đặt con trỏ, cỡ đã chọn áp dụng cho chữ gõ tiếp. | Giúp user điều chỉnh cỡ từng phần chữ trong cùng tin nhắn. |
| NR-05 | N/A              | Bổ sung **Xóa tất cả định dạng**. Khi có vùng bôi đen, đưa cỡ chữ, màu chữ và kiểu chữ về mặc định trong đúng phần bôi đen. Chữ ngoài vùng chọn giữ nguyên định dạng chữ, kể cả chữ nằm trong cùng đoạn.<br><br>Với đoạn văn đang thụt lề có chữ thuộc vùng chọn, đưa đoạn về lề mặc định. Với mục dấu đầu dòng và mục đánh số có chữ thuộc vùng chọn, chuyển mục tương ứng thành đoạn văn thường.<br><br>Khi không bôi đen, áp dụng cho toàn bộ nội dung đang soạn. Giữ nội dung chữ và các vị trí xuống dòng. | Giúp user đưa nội dung về định dạng mặc định trong một thao tác. |
| NR-06 | N/A              | Bổ sung Tăng thụt lề và Xóa thụt lề. Mỗi lần tăng thêm 16 px, tối đa 5 mức thụt. Xóa thụt lề đưa đoạn về lề mặc định trong một lần bấm. | Giúp user trình bày đoạn văn theo mức thụt lề cần dùng. |
| NR-07 | N/A              | Bổ sung hai nút để lùi và khôi phục từng bước chỉnh sửa nội dung. | Giúp user sửa thao tác vừa thực hiện mà vẫn tiếp tục trên bản nháp hiện tại. |
| CR-01 | Tooltip của các icon định dạng hiện có hiển thị tiếng Anh. | Khi hover icon, hiển thị tooltip tiếng Việt thay cho tooltip tiếng Anh hiện tại:<br><br>• bold →**In đậm**<br>• italic →**In nghiêng**<br>• underline →**Gạch chân**<br>• bullet list →**Danh sách dấu đầu dòng**<br>• ordered list →**Danh sách đánh số**<br>• text color →**Màu chữ** | Giúp user nhận biết chức năng của từng icon. |

## 6. Business Rules

| ID  | Nội dung | Business Rule |
|:----|:---------|:--------------|
| BR-01 | Mở rộng và thu gọn | • **Click Mở rộng:** Khu vực soạn tin tăng chiều cao lên khoảng 2/3 chiều cao khu vực hội thoại, đồng thời mép trên của vùng soạn dịch lên và vùng hiển thị tin nhắn phía trên giảm chiều cao tương ứng. Nút chuyển sang **Thu gọn**.<br><br>•**Click Thu gọn:** Khu vực soạn tin trở về chiều cao thông thường, thanh định dạng vẫn hiển thị và nút chuyển sang **Mở rộng**. |
| BR-15 | Bố cục khu vực hội thoại | Khi mở rộng, thu gọn và khi thay đổi kích thước cửa sổ, chiều cao vùng hiển thị tin nhắn và khu vực soạn tin điều chỉnh theo không gian hội thoại. Vùng nhập, thanh định dạng đang hiển thị và nút Gửi nằm trong khu vực hội thoại, không chồng lấp, không che chữ và không tràn ra ngoài. Khi nội dung đang soạn vượt chiều cao vùng nhập, user cuộn trong vùng nhập và vẫn thao tác được trên thanh định dạng. |
| BR-02 | Hiện và ẩn thanh định dạng | Khi thanh định dạng đang ẩn, click icon A để hiện thanh và giữ khu vực soạn tin ở chiều cao thu gọn. Khi thanh định dạng đang hiện, click icon A để ẩn thanh. Nếu vùng soạn đang mở rộng, vùng soạn đồng thời thu gọn. Click icon A lần nữa để hiện thanh định dạng ở chiều cao thu gọn. Mỗi thao tác giữ nội dung và định dạng đã áp dụng cho bản nháp. |
| BR-03 | Phím tắt | Ctrl + Shift + X thực hiện cùng hành vi với icon A khi user đang thao tác tại vùng nhập tin nhắn. Phím tắt cũng có hiệu lực trên thanh định dạng của hội thoại đang mở. Khi user đang nhập ở ô tìm kiếm và khi đang thao tác trong popup khác, phím tắt không thay đổi trạng thái thanh định dạng và chiều cao vùng soạn tin. |
| BR-04 | Trạng thái vùng soạn khi chuyển hội thoại | Trạng thái mở rộng được đặt lại khi user rời hội thoại. Khi mở lại hội thoại đã rời ở trạng thái mở rộng, khu vực soạn tin hiển thị ở chiều cao thu gọn và thanh định dạng vẫn hiển thị. Nội dung đang soạn và định dạng đã áp dụng được giữ. |
| BR-05 | Giữ vị trí đang soạn | Áp dụng khi user hiện, ẩn thanh định dạng bằng icon A, dùng Ctrl + Shift + X, bấm Mở rộng, bấm Thu gọn. Hệ thống giữ vị trí chèn chữ và vùng bôi đen đang có. Ngay sau khi giao diện đổi trạng thái, vùng nhập cuộn vừa đủ để thấy vị trí đang sửa. Sau khi dán nội dung dài rồi đổi trạng thái vùng soạn, user gõ tiếp ngay sau phần vừa dán. Nếu user đã chuyển con trỏ sang vị trí khác trước khi đổi trạng thái, hệ thống giữ vị trí đang sửa đó. Khi toàn bộ bản nháp vừa trong vùng soạn, hiển thị toàn bộ nội dung. |
| BR-06 | Gạch ngang chữ | Khi bôi đen chữ, click icon **Gạch ngang chữ** để áp dụng gạch ngang cho phần chữ được chọn. Khi phần chọn đã có gạch ngang, click lại để bỏ gạch ngang trên phần chọn đó. Khi chỉ đặt con trỏ, click icon để bật, tắt gạch ngang cho phần chữ gõ tiếp. Chữ ngoài phạm vi thao tác giữ nguyên định dạng. |
| BR-07 | Hiển thị và áp dụng cỡ chữ | Click icon **Cỡ chữ**để mở popover. Popover hiển thị tên lựa chọn theo thứ tự dưới đây. Giá trị pt trong ngoặc dùng để áp dụng định dạng và không hiển thị bên cạnh tên trong popover.<br><br>•**Rất lớn**~~(27 pt)~~  (20)<br>•**Lớn**~~(24 pt)~~  (18)<br>•**Trung bình**(~~20 pt~~  15, mặc định)<br>•**Nhỏ**~~(17 pt)~~  (13)<br>***==(v1.0.1)==***  <br>Khi user bôi đen chữ, cỡ đã chọn áp dụng cho đúng phần chữ bôi đen. Chữ ngoài vùng chọn giữ nguyên cỡ. Khi user đặt con trỏ mà không bôi đen chữ, cỡ đã chọn áp dụng cho phần chữ gõ tiếp tại vị trí đó. |
| BR-08 | Xóa tất cả định dạng | Khi có vùng bôi đen, xóa định dạng chữ trong vùng chọn. Với danh sách dấu đầu dòng, danh sách đánh số và thụt lề, xử lý theo từng đoạn văn và từng mục danh sách có nội dung thuộc vùng chọn. Khi không bôi đen, áp dụng cho toàn bộ nội dung đang soạn. Bỏ in đậm, in nghiêng, gạch chân, gạch ngang chữ, màu tùy chọn, danh sách và thụt lề theo phạm vi. Trả cỡ chữ về Trung bình và màu chữ về mặc định. Giữ nội dung chữ và các vị trí xuống dòng. |
| BR-09 | Phạm vi thao tác | Khi chỉ đặt con trỏ, áp dụng cho đoạn văn thường chứa con trỏ. Khi bôi đen, áp dụng theo từng đoạn văn thường có nội dung thuộc vùng chọn. Toàn bộ các dòng trong đoạn được dịch cùng mức. Các mục bullet và đánh số giữ hành vi hiện tại. |
| BR-10 | Tăng thụt lề | Mỗi lần bấm **Tăng thụt lề**, toàn bộ các dòng trong từng đoạn văn thường thuộc phạm vi thao tác dịch vào thêm 16 px. Tối đa 5 mức thụt. Mức 0 là lề mặc định. Các mức 1 đến 5 lần lượt tương ứng 16, 32, 48, 64 và 80 px tính từ lề trái mặc định. Đoạn đã ở mức 5 giữ nguyên. |
| BR-11 | Xóa thụt lề | Một lần click đưa mọi đoạn văn thường đang thụt lề trong phạm vi về mức 0. Giữ nội dung chữ và các định dạng khác. |
| BR-12 | Trạng thái nút thụt lề | Với một đoạn văn thường, mức 0 vô hiệu hóa **Xóa thụt lề**, mức 1 đến 4 cho phép dùng cả hai nút, mức 5 vô hiệu hóa **Tăng thụt lề**. Khi chọn nhiều đoạn văn thường, **Tăng thụt lề** khả dụng nếu có ít nhất một đoạn dưới mức 5 và **Xóa thụt lề** khả dụng nếu có ít nhất một đoạn trên mức 0. Khi phạm vi thao tác chỉ gồm các mục danh sách, cả hai nút đều bị vô hiệu hóa. |
| BR-13 | Đơn vị chỉnh sửa | Mỗi lần áp dụng một công cụ định dạng tính một bước, kể cả khi áp dụng cho nhiều đoạn. Mỗi lần dán tính một bước. Nội dung gõ liên tục được gom bước theo cơ chế của trình soạn thảo. Các thao tác hiện, ẩn thanh định dạng và mở rộng, thu gọn khu vực soạn tin nằm ngoài lịch sử chỉnh sửa. |
| BR-14 | Hoàn tác và Làm lại | Hoàn tác lùi một bước chỉnh sửa. Làm lại khôi phục một bước vừa hoàn tác. Khi user chỉnh sửa nội dung sau khi hoàn tác, các bước làm lại trước đó không còn khả dụng. Nút tương ứng bị vô hiệu hóa khi không còn bước thực hiện. |

## 7. Mức thụt lề của đoạn văn thường

*Note: Mức 0 là lề mặc định. Mỗi lần bấm Tăng thụt lề, toàn bộ các dòng trong đoạn văn thường dịch vào 16 px, tối đa 5 mức thụt. Xóa thụt lề đưa đoạn về mức 0 trong một lần bấm.*

| Mức hiện tại | Khoảng cách từ lề trái mặc định | Sau khi bấm Tăng thụt lề | Sau khi bấm Xóa thụt lề |
|:-------------|--------------------------------:|:-------------------------|:------------------------|
| 0 – Mặc định | 0 px                            | Mức 1                    | Giữ mức 0               |
| 1            | 16 px                           | Mức 2                    | Mức 0                   |
| 2            | 32 px                           | Mức 3                    | Mức 0                   |
| 3            | 48 px                           | Mức 4                    | Mức 0                   |
| 4            | 64 px                           | Mức 5                    | Mức 0                   |
| 5 – Tối đa   | 80 px                           | Giữ mức 5                | Mức 0                   |

## 8. Acceptance Criteria

| ID  | Scenarios | Given | When | Then |
|:----|:----------|:------|:-----|:-----|
| AC-01 | Mở rộng và thu gọn bằng nút trên thanh định dạng | Thanh định dạng đang hiện ở chiều cao thông thường. | \[1\]Click Mở rộng.<br><br>\[2\] Click Thu gọn. | \[1\]Vùng soạn tin chiếm khoảng 2/3 chiều cao khu vực hội thoại, phần chat thu lại. Nội dung dài cuộn trong vùng nhập.<br><br>\[2\] Vùng soạn trở về chiều cao thông thường, thanh định dạng vẫn hiện. |
| AC-02 | Ẩn thanh định dạng khi đang mở rộng | Khu vực soạn tin đang mở rộng, thanh định dạng đang hiển thị và có bản nháp đã định dạng. | \[1\]User click icon A.<br><br>\[2\] User nhấn Ctrl + Shift + X trong vùng nhập. | \[1\]Thanh định dạng ẩn và khu vực soạn tin thu gọn. Bản nháp giữ nội dung và định dạng.<br><br>\[2\] Thanh định dạng ẩn và khu vực soạn tin thu gọn. Bản nháp giữ nội dung và định dạng. |
| AC-03 | Phạm vi phím tắt | User đang mở hội thoại.<br><br>\[1\]Con trỏ nằm trong ô tìm kiếm.<br><br>\[2\] User đang thao tác trong popup khác. | \[1\] User nhấn Ctrl + Shift +X.<br><br>\[2\] User nhấn Ctrl + Shift + X. | \[1\]Thanh định dạng và chiều cao vùng soạn giữ trạng thái hiện tại.<br><br>\[2\] Thanh định dạng và chiều cao vùng soạn giữ trạng thái hiện tại. |
| AC-04 | Quay lại hội thoại đang soạn | Hội thoại A có bản nháp đã định dạng, vùng soạn đang mở rộng. | Chuyển sang B rồi quay lại A. | Vùng soạn tại A ở chiều cao thu gọn, thanh định dạng vẫn hiện. Nội dung và định dạng của bản nháp được giữ. |
| AC-05 | Giữ vị trí soạn sau khi dán nội dung dài | Nội dung vừa dán dài hơn vùng nhập. Con trỏ nằm ngay sau phần vừa dán.<br><br>\[1\], \[2\]Thanh định dạng đang ẩn.<br><br>\[3\] Thanh định dạng đang hiện, vùng soạn đang thu gọn. | \[1\]User click icon A để hiện thanh định dạng.<br><br>\[2\] User nhấn Ctrl + Shift +X trong vùng nhập để hiện thanh định dạng.<br><br>\[3\] User click Mở rộng, sau đó click Thu gọn. | \[1\]Vị trí chèn vẫn nhìn thấy ngay sau khi thanh định dạng hiện.<br><br>\[2\]Vị trí chèn vẫn nhìn thấy ngay sau khi thanh định dạng hiện.<br><br>\[3\]Vị trí chèn vẫn nhìn thấy sau mỗi lần đổi chiều cao.<br><br>Ở cả ba trường hợp, khi user gõ tiếp, chữ mới xuất hiện ngay sau phần vừa dán. |
| AC-06 | Giữ vùng bôi đen | User đã bôi đen một cụm từ trong bản nháp dài.<br><br>\[1\], \[2\]Thanh định dạng đang ẩn.<br><br>\[3\] Thanh định dạng đang hiện và vùng soạn đang thu gọn. | \[1\]User click icon A để hiện thanh định dạng, click lại để ẩn.<br><br>\[2\] User nhấn Ctrl + Shift +X để hiện thanh định dạng, nhấn lại để ẩn.<br><br>\[3\] User click Mở rộng, sau đó click Thu gọn. | \[1\]Giữ đúng cụm từ bôi đen sau mỗi lần hiện, ẩn bằng icon A.<br><br>\[2\]Giữ đúng cụm từ bôi đen sau mỗi lần hiện, ẩn bằng phím tắt.<br><br>\[3\] Giữ đúng cụm từ bôi đen sau mỗi lần đổi chiều cao. Phần đang chỉnh sửa vẫn nằm trong vùng nhìn thấy sau mỗi thao tác ở cả ba trường hợp. |
| AC-07 | Hiển thị tooltip | Các icon định dạng đang hiển thị. | Hover lần lượt lên từng icon theo mục Definition. | Tooltip đúng tên tiếng Việt. Icon Mở rộng / Thu gọn hiển thị tooltip theo trạng thái hiện tại. |
| AC-08 | Áp dụng và bỏ gạch ngang chữ | User bôi đen một cụm từ chưa gạch ngang. | \[1\]Click Gạch ngang chữ.<br><br>\[2\] Click lại trên cùng vùng chọn. | \[1\]Chỉ cụm từ được chọn có gạch ngang.<br><br>\[2\] Cụm từ trở về trạng thái không gạch ngang. Chữ ngoài vùng chọn giữ nguyên ở cả hai bước. |
| AC-09 | Cỡ mặc định và định dạng chữ gõ tiếp | User bắt đầu nhập nội dung ở định dạng mặc định và không bôi đen chữ. | \[1\]User gõ cụm A.<br><br>\[2\] User đặt con trỏ ngay sau cụm A, chọn Nhỏ, bật Gạch ngang chữ rồi gõ cụm B. | \[1\]Cụm A ở cỡ Trung bình ~~(20 pt)~~ (15).<br><br>\[2\] Cụm B ở cỡ Nhỏ ~~(17 pt)~~ (13) và có gạch ngang. Cụm A vẫn ở cỡ Trung bình, không có gạch ngang.***==(v1.0.1)==***   |
| AC-10 | Xóa định dạng trong phạm vi chọn | Bản nháp có chữ định dạng, đoạn thụt lề và danh sách. User bôi đen qua một phần nội dung. | Click Xóa tất cả định dạng. | Chữ trong vùng chọn về định dạng mặc định. Đoạn thụt lề và mục danh sách thuộc phạm vi chọn được trả về đoạn văn thường theo BR-08. Nội dung chữ và vị trí xuống dòng được giữ. |
| AC-11 | Xóa định dạng toàn bộ bản nháp | Bản nháp có nhiều kiểu định dạng và user không bôi đen chữ. | Click Xóa tất cả định dạng. | Toàn bộ nội dung về định dạng mặc định, giữ chữ và xuống dòng. |
| AC-12 | Tăng đến giới hạn và xóa thụt lề | Con trỏ ở đoạn văn thường mức 0, đoạn có nhiều dòng. | \[1\]Click Tăng thụt lề liên tiếp năm lần.<br><br>\[2\] Click Xóa thụt lề. | \[1\]Toàn bộ dòng của đoạn đều dịch vào thêm 16 px mỗi lần. Ở mức 5, đoạn thụt 80 px và nút Tăng bị vô hiệu hóa.<br><br>\[2\] Đoạn về mức 0 ngay sau một lần bấm. Nút Xóa bị vô hiệu hóa và nút Tăng khả dụng trở lại. |
| AC-13 | Thụt lề khi chọn nhiều đoạn và danh sách | Vùng chọn gồm một đoạn mức 0, một đoạn mức 5 và một mục danh sách. | \[1\]Click Tăng thụt lề.<br><br>\[2\] Click Xóa thụt lề. | \[1\]Đoạn mức 0 lên mức 1, đoạn mức 5 giữ nguyên.<br><br>\[2\] Hai đoạn văn thường về mức 0. Mục danh sách giữ cấu trúc và cấp hiện tại ở cả hai bước. |
| AC-14 | Hoàn tác và Làm lại từng bước | User vừa đổi cỡ chữ rồi đổi màu. | \[1\]Click Hoàn tác hai lần.<br><br>\[2\] Click Làm lại hai lần. | \[1\]Lùi lần đổi màu trước, sau đó lùi lần đổi cỡ.<br><br>\[2\] Khôi phục lần đổi cỡ trước, sau đó khôi phục lần đổi màu. |
| AC-15 | Hoàn tác thao tác trên nhiều đoạn | User vừa tăng thụt lề bằng một lần bấm cho nhiều đoạn. | Click Hoàn tác một lần rồi chỉnh sửa nội dung mới. | Từng đoạn trở về mức trước lần tăng. Sau chỉnh sửa mới, nút Làm lại bị vô hiệu hóa. |
| AC-16 | Xóa định dạng khi chỉ chọn một phần mục danh sách | User bôi đen một cụm từ trong một mục trong danh sách. Phần chữ ngoài vùng chọn trong cùng mục cũng có định dạng chữ. | Click Xóa tất cả định dạng. | Chỉ cụm từ được chọn mất định dạng chữ. Cả mục trở thành đoạn văn thường. Chữ ngoài vùng chọn giữ định dạng chữ, các mục ngoài phạm vi vẫn là mục danh sách. |
| AC-17 | Vô hiệu hóa nút thụt lề trong danh sách | Nội dung đang soạn có danh sách dấu đầu dòng và danh sách đánh số. | \[1\]User đặt con trỏ trong một mục dấu đầu dòng.<br><br>\[2\]User đặt con trỏ trong một mục đánh số.<br><br>\[3\] User bôi đen nội dung chỉ gồm các mục danh sách. | \[1\]Hai nút thụt lề bị vô hiệu hóa.<br><br>\[2\]Hai nút thụt lề bị vô hiệu hóa.<br><br>\[3\] Hai nút thụt lề bị vô hiệu hóa. |
| AC-18 | Hoàn tác thao tác xóa thụt lề | Đoạn văn thường đang ở mức 4. | \[1\]Click Xóa thụt lề.<br><br>\[2\]Click Hoàn tác một lần.<br><br>\[3\] Click Làm lại một lần. | \[1\] Đoạn về mức 0.<br><br>\[2\] Đoạn trở lại mức 4.<br><br>\[3\] Đoạn về mức 0. |
| AC-19 | Hiện thanh định dạng ở chiều cao thu gọn | Thanh định dạng đang ẩn. Khu vực soạn tin đang ở chiều cao thu gọn và có bản nháp. | \[1\]User click icon A.<br><br>\[2\] User nhấn Ctrl + Shift + X trong vùng nhập. | \[1\]Thanh định dạng hiện, khu vực soạn tin vẫn thu gọn.<br><br>\[2\] Thanh định dạng hiện, khu vực soạn tin vẫn thu gọn. Vị trí chèn chữ được giữ ở cả hai trường hợp. |
| AC-20 | Nội dung vừa trong vùng soạn sau khi mở rộng | User vừa dán bản nháp dài hơn vùng thu gọn nhưng vừa trong vùng mở rộng. Vị trí chèn ở cuối nội dung dán. | Click Mở rộng. | Hiển thị toàn bộ bản nháp. Vị trí chèn vẫn ở cuối nội dung dán. |
| AC-21 | Thay đổi giao diện không tạo bước chỉnh sửa | User vừa dán văn bản vào bản nháp. | Bật thanh định dạng, mở rộng rồi thu gọn. Click Hoàn tác một lần. | Nội dung của lần dán được hoàn tác trong một lần bấm. Chiều cao vùng soạn và trạng thái thanh định dạng giữ theo thao tác gần nhất. |
| AC-22 | Đổi nhiều cỡ trong cùng một đoạn văn | Nội dung đang soạn có một đoạn văn với các cụm A, B và phần chữ khác ở cỡ Trung bình. | \[1\]User bôi đen A, click Cỡ chữ và chọn Rất lớn.<br><br>\[2\]User bôi đen B và chọn Nhỏ.<br><br>\[3\]User bôi đen lại A và chọn Lớn.<br><br>\[4\] User giữ vùng chọn A và chọn Trung bình. | \[1\]A đổi sang ~~27 pt~~  20. B và phần chữ khác giữ ~~20 pt.~~  15<br> <br>\[2\]B đổi sang ~~17 pt~~ 13. A giữ ~~27 pt~~ 20.<br><br>\[3\]A đổi sang ~~24 pt~~ 18. B giữ ~~17 pt~~ 13.<br><br>\[4\] A trở về ~~20 pt~~ 15. B giữ ~~17 pt~~ 13. Phần chữ ngoài A và B giữ cỡ ban đầu ở cả bốn bước.***==(v1.0.1)==***   |
| AC-23 | Đổi cỡ một phần chữ trong danh sách | Nội dung đang soạn có danh sách dấu đầu dòng và danh sách đánh số. | \[1\]User bôi đen một cụm trong một mục dấu đầu dòng, click Cỡ chữ và chọn Lớn.<br><br>\[2\] User bôi đen một cụm trong một mục đánh số, click Cỡ chữ và chọn Nhỏ. | \[1\]Cụm được chọn đổi sang ~~24 pt~~ 18. Dấu đầu dòng và cỡ chữ ngoài vùng chọn giữ nguyên.<br><br>\[2\] Cụm được chọn đổi sang ~~17 pt~~ 13. Số thứ tự và cỡ chữ ngoài vùng chọn giữ nguyên.***==(v1.0.1)==***   |
| AC-24 | Giữ bố cục khi mở rộng, thay đổi kích thước và thu gọn | User đang mở hội thoại có nội dung soạn dài hơn vùng nhập ở chiều cao thu gọn. Thanh định dạng đang hiển thị. | \[1\]User click Mở rộng.<br><br>\[2\]User thu hẹp cửa sổ khi vùng soạn đang mở rộng.<br><br>\[3\] User click Thu gọn tại kích thước cửa sổ vừa thay đổi. | \[1\]Mép trên vùng soạn dịch lên, vùng tin nhắn giảm chiều cao tương ứng.<br><br>\[2\]Vùng tin nhắn và vùng soạn điều chỉnh theo không gian hội thoại.<br><br>\[3\]Vùng soạn trở về chiều cao thu gọn, vùng tin nhắn tăng chiều cao tương ứng và thanh định dạng vẫn hiển thị.<br><br>Ở cả ba bước, vùng nhập, thanh định dạng và nút Gửi nằm trong khu vực hội thoại, không chồng lấp, không che chữ và vẫn thao tác được. Khi nội dung vượt chiều cao vùng nhập, user cuộn trong vùng nhập. |
| AC-25 | Giữ vị trí chèn ở giữa bản nháp | Bản nháp dài hơn vùng nhập. Sau khi dán, user đặt lại con trỏ ở giữa một đoạn văn trong bản nháp. | User click Mở rộng rồi click Thu gọn và gõ thêm một ký tự. | Vị trí giữa đoạn vẫn nhìn thấy ngay sau mỗi lần đổi chiều cao. Ký tự mới xuất hiện đúng vị trí user đã đặt con trỏ. |

## 8. Change Log

| Version | Date | Nội dung | Reason |
|:--------|:-----|:---------|:-------|
| v.1.0.1 | 14/12/2026 | Điều chỉnh NR-04, BR-07, AC-09, AC-22, AC-23: Điều chỉnh Cỡ chữ:* Rất lớn: 27 → 20 <br> * Lớn: 24 → 18 <br> * Trung bình (mặc định): 20 → 15 <br> * Nhỏ: 17 → 13 | Khớp với Size chữ Zalo App |