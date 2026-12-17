<!-- nguồn: https://docs.gopany.tech/doc/crnr-zalo-chat-bo-sung-bo-loc-hoi-thoai-ca-nhan-va-dieu-chinh-hanh-vi-loc-danh-sach-hoi-thoai-qqUTDSfBb5 | id 22b6b1e4-1644-41b0-b0cb-e178013f2c23 | updatedAt 2026-12-14T06:14:25.959Z | tải 2026-12-17 -->

| Request |     |     |     |
|:--------|:----|:----|:----|
| Feature | \[Zalo Chat\]<br>Bổ sung bộ lọc hội thoại cá nhân và điều chỉnh hành vi lọc danh sách hội thoại | ID  | ZC-022 |
| Requested by | Mingi- Khách hàng | Date | 16/11/2026 |
| Priority | High |     |     |
| Status  | Approved |     |     |
| Written by | BA - Nguyễn Thị Phương Thảo |     |     |

## 1. Business Objective

Danh sách Tất cả hiển thị xen kẽ hội thoại cá nhân và hội thoại nhóm. Khi các nhóm liên tục có tin nhắn mới, các cuộc trao đổi 1:1 với khách hàng bị đẩy xuống dưới, khiến user khó theo dõi và rà soát các hội thoại cần xử lý. Hiện đã có bộ lọc Nhóm, nhưng user chưa thể xem riêng danh sách hội thoại cá nhân.

Bổ sung bộ lọc Cá nhân để user tập trung theo dõi các cuộc trao đổi 1:1, giảm thao tác cuộn tìm và tìm kiếm từng khách hàng. Đồng thời, điều chỉnh hành vi khi lọc danh sách để user tiếp tục đọc, soạn tin trong hội thoại đang mở và chủ động chọn hội thoại muốn trao đổi.

## 2. Expectation

| Mục tiêu | Nội dung |
|:---------|:---------|
| Điều chỉnh sắp xếp khu vực đầu danh sách hội thoại | Đưa Nhắc hẹn và Tạo nhóm lên bên phải ô Tìm kiếm.<br>Gom các mục lọc nhanh vào dropdown trên hàng dưới ô tìm kiếm. Đặt nút Phân loại bên phải dropdown để mở bộ lọc tài khoản Zalo và thẻ. |
| Lọc hội thoại cá nhân | Chọn Cá nhân để xem riêng các cuộc trao đổi 1:1, gồm hội thoại với bạn bè và người chưa kết bạn. Danh sách áp dụng cùng tài khoản Zalo và thẻ user đang chọn. |
| Lọc danh sách hội thoại | Khi đổi bộ lọc, chỉ cập nhật danh sách bên trái. Nếu đang mở hội thoại, user tiếp tục đọc và soạn tin trong hội thoại đó, kể cả khi hội thoại nằm ngoài kết quả lọc. Nếu chưa chọn hội thoại, khung chat tiếp tục hiển thị "Chưa có đoạn hội thoại nào được chọn" cho đến khi user chủ động mở một hội thoại. |

## 3. Scope of Work

### 3.1. In Scope

Áp dụng tại khu vực danh sách hội thoại trên Zalo Chat web desktop.

* Bổ sung bộ lọc hội thoại Cá nhân, kết hợp với điều kiện tài khoản Zalo và thẻ.
* Gom các mục lọc nhanh vào dropdown. Đưa icon Nhắc hẹn, icon Tạo nhóm lên cạnh ô Tìm kiếm. Điều chỉnh icon lọc hội thoại theo thẻ thành nút Phân loại trên hàng bên dưới.
* Điều chỉnh hành vi tự động mở hội thoại khi lọc danh sách, áp dụng khi đang mở hội thoại và khi chưa chọn hội thoại.
* Giữ nguyên nghiệp vụ Nhắc hẹn và Tạo nhóm, điều kiện lọc của Tất cả, Chưa đọc, Nhóm, Người lạ, tài khoản Zalo và thẻ, thời điểm cập nhật danh sách Chưa đọc, logic tìm kiếm độc lập với bộ lọc và quyền truy cập hội thoại. Khi hội thoại được mở từ Nhắc hẹn, Tạo nhóm nằm ngoài bộ lọc, danh sách bên trái tiếp tục áp dụng bộ lọc đang chọn. Khi tải lại trang, giữ các giá trị lọc đang áp dụng.

### 3.2. Out of Scope

* Không hỗ trợ chọn đồng thời nhiều mục trong dropdown lọc nhanh.
* Không bổ sung cơ chế tìm kiếm theo bộ lọc danh sách hội thoại.
* Không bổ sung quyền truy cập hội thoại.

## 4. Request

| ID  | Current Behavior | New Behavior | Reason |
|:----|:-----------------|:-------------|:-------|
| CR-01 | • Các mục Tất cả, Chưa đọc, Nhóm, Người lạ nằm trên hàng tab dưới ô Tìm kiếm.<br>• Icon Nhắc hẹn và Tạo nhóm nằm bên phải hàng tab.<br>• Icon lọc hội thoại theo thẻ nằm bên phải ô Tìm kiếm. Icon hiện không có tooltip. ![](/api/attachments.redirect?id=8b13a18a-e663-4e5d-84d9-695514ac8f32) | • Gom các mục lọc nhanh thành dropdown gồm:<br>– Tất cả<br>– Chưa đọc<br>– Cá nhân<br>– Nhóm<br>– Người lạ<br><br>• Dropdown chỉ cho chọn một giá trị. Giá trị mặc định là Tất cả. Click dropdown để mở menu, click một mục để áp dụng và đóng menu. Menu đánh dấu mục đang chọn.<br>• Chọn lại Tất cả trong menu để bỏ điều kiện lọc nhanh.<br>• Đưa icon Nhắc hẹn và Tạo nhóm lên bên phải ô Tìm kiếm, theo thứ tự từ trái sang phải.<br>• Điều chỉnh icon lọc hội thoại theo thẻ thành nút Phân loại kèm mũi tên. Đặt nút bên phải dropdown lọc nhanh trên hàng bên dưới ô Tìm kiếm. Click Phân loại mở popup lọc hiện tại. ![](/api/attachments.redirect?id=2c1a0383-6f94-4976-8bd3-e30f7bcfb086)                                          | Gom các lựa chọn lọc vào cùng một hàng và bố trí riêng các thao tác Nhắc hẹn, Tạo nhóm cạnh ô tìm kiếm. |
| NR-01 | N/A              | Bổ sung bộ lọc hội thoại Cá nhân trong dropdown lọc nhanh.<br><br>• Chọn Cá nhân để hiển thị hội thoại 1:1 giữa tài khoản Zalo liên kết và một người dùng Zalo khác, trong phạm vi user có quyền xem.<br>• Bao gồm hội thoại đã đọc, chưa đọc, với bạn bè và người chưa kết bạn.<br>• Không hiển thị hội thoại nhóm và My Documents.<br>• Kết quả đồng thời đáp ứng điều kiện tài khoản Zalo và thẻ đang áp dụng. Chọn lại Tất cả để xem cả hội thoại cá nhân và nhóm đáp ứng các điều kiện đó. | Giúp user theo dõi riêng các cuộc trao đổi 1:1 mà không phải nhớ tên và tìm từng khách hàng. |
| CR-02 | • Đang mở hội thoại: Khi user lọc, khung chat tự chuyển sang hội thoại đầu tiên thoả mãn điều kiện lọc.<br>• Chưa chọn hội thoại: Khi user lọc, khung chat tự mở hội thoại đầu tiên trong danh sách hội thoại, kể cả khi hội thoại đó không thoả mãn điều kiện lọc. | Thao tác lọc chỉ cập nhật danh sách hội thoại bên trái. Áp dụng khi chọn mục trong dropdown lọc nhanh, thay đổi tài khoản Zalo, chọn thẻ, bỏ thẻ và xóa lọc trong Phân loại.<br><br>• Đang mở hội thoại: giữ đúng hội thoại đó, nội dung đang soạn, tệp đang đính kèm và vị trí đọc trong khung chat. Áp dụng cả khi hội thoại đang mở bị loại khỏi kết quả lọc.<br>• Chưa chọn hội thoại: tiếp tục hiển thị trạng thái "Chưa có đoạn hội thoại nào được chọn".<br>• Kết quả lọc rỗng: chỉ hiển thị trạng thái rỗng tại danh sách bên trái. Khung chat giữ trạng thái trước khi lọc.<br>• Hệ thống không tự mở hội thoại đầu tiên và không tự chuyển sang hội thoại khác, kể cả khi kết quả lọc chỉ còn một hội thoại.<br>• Khi user click một hội thoại trong danh sách, mở đúng hội thoại được chọn theo luồng hiện tại. | User chủ động chọn hội thoại cần trao đổi và tiếp tục thao tác trong khung chat khi lọc danh sách. |

## 5. Business Rules

| ID  | Nội dung | Business Rule |
|:----|:---------|:--------------|
| BR-01 | Phạm vi Cá nhân | Hiển thị hội thoại 1:1 giữa tài khoản Zalo liên kết và một người dùng Zalo khác, trong phạm vi hội thoại user có quyền xem. Bao gồm hội thoại đã đọc, chưa đọc, với bạn bè và với người chưa kết bạn. Hội thoại nhóm và My Documents không thuộc kết quả Cá nhân. |
| BR-02 | Chọn bộ lọc nhanh | Mỗi lần chỉ áp dụng một mục. Chọn mục mới thay thế mục đang chọn. Tất cả, Chưa đọc, Nhóm, Người lạ áp dụng điều kiện lọc hiện tại. Hội thoại 1:1 với người chưa kết bạn thuộc Cá nhân và xuất hiện trong Người lạ khi đáp ứng điều kiện hiện tại của mục đó. |
| BR-03 | Kết hợp với Phân loại | Danh sách hiển thị các hội thoại đồng thời đáp ứng mục lọc nhanh, điều kiện tài khoản Zalo và điều kiện thẻ đang áp dụng. Đổi mục lọc nhanh giữ tài khoản Zalo và thẻ đang chọn. Chọn lại Tất cả bỏ điều kiện lọc nhanh và giữ các điều kiện trong Phân loại. Thao tác Xóa lọc trong Phân loại thực hiện theo logic hiện tại. |
| BR-04 | Ghim, sắp xếp và tải thêm | Áp dụng điều kiện lọc trên tập hội thoại user có quyền xem trước khi tải từng phần. Khi user cuộn xuống, chỉ tải thêm các hội thoại khớp điều kiện đang áp dụng. Hội thoại ghim chỉ xuất hiện nếu khớp bộ lọc. Các hội thoại đã lọc áp dụng thứ tự hiển thị và ưu tiên ghim hiện tại. |
| BR-05 | Tin nhắn mới | Khi đang chọn Cá nhân, hội thoại 1:1 khớp các điều kiện đang áp dụng cập nhật theo thứ tự hiện tại. Tin mới từ hội thoại nhóm không đưa nhóm vào danh sách Cá nhân và không đổi giá trị trên dropdown. |
| BR-06 | Đổi điều kiện lọc và trạng thái danh sách | Khi điều kiện lọc thay đổi, đưa danh sách bên trái về đầu. Nếu user đổi liên tiếp trong lúc đang tải, chỉ hiển thị kết quả ứng với điều kiện mới nhất. Khi kết quả Cá nhân đã tải xong và không có hội thoại phù hợp, hiển thị "Không có hội thoại cá nhân phù hợp." tại danh sách bên trái. Trạng thái rỗng của các mục hiện có áp dụng nội dung hiện tại. |
| BR-07 | Giữ hội thoại đang mở khi lọc | Chọn mục lọc nhanh, thay đổi tài khoản Zalo, chọn thẻ, bỏ thẻ và xóa lọc trong Phân loại chỉ cập nhật danh sách bên trái. Nếu đang mở hội thoại, giữ hội thoại đó, nội dung đang soạn, tệp đang đính kèm và vị trí đọc trong khung chat, kể cả khi dòng hội thoại biến mất khỏi danh sách. Nếu chưa mở hội thoại, tiếp tục hiển thị "Chưa có đoạn hội thoại nào được chọn". Hệ thống không tự mở hội thoại khi lọc, kể cả khi danh sách chỉ còn một kết quả. Thao tác lọc không đánh dấu hội thoại là đã đọc. Khi kết quả rỗng, trạng thái khung chat trước khi lọc được giữ. User click một dòng hội thoại để mở hội thoại đó theo luồng hiện tại. |
| BR-08 | Cập nhật dữ liệu và quyền truy cập | Nếu dữ liệu thay đổi khiến hội thoại không còn khớp bộ lọc, cập nhật danh sách theo logic hiện tại và giữ khung chat khi user còn quyền xem. Thời điểm cập nhật danh sách Chưa đọc tiếp tục theo logic hiện tại. Nếu user mất quyền xem hội thoại đang mở, xử lý theo luồng mất quyền hiện tại. |
| BR-09 | Tìm kiếm | Kết quả Tìm kiếm độc lập với điều kiện lọc danh sách hội thoại. Khi user chọn một kết quả, mở hội thoại theo luồng tìm kiếm hiện tại và giữ điều kiện lọc danh sách. Khi thoát tìm kiếm, hiển thị lại danh sách theo bộ lọc đang áp dụng và giữ hội thoại vừa mở. |

## 6. Acceptance Criteria

| ID  | Scenarios | Given | When | Then |
|:----|:----------|:------|:-----|:-----|
| AC-01 | Chọn mục lọc nhanh | Dropdown ở trạng thái mặc định Tất cả. | \[1\]Mở dropdown.<br>\[2\]Chọn Cá nhân.<br>\[3\] Mở lại dropdown và chọn Nhóm. | \[1\]Menu hiển thị Tất cả, Chưa đọc, Cá nhân, Nhóm, Người lạ theo đúng thứ tự, đánh dấu Tất cả.<br>\[2\]Menu đóng, dropdown hiển thị giá trị Cá nhân.<br>\[3\] Menu đánh dấu Cá nhân khi mở lại. Sau khi chọn Nhóm, menu đóng và chỉ áp dụng điều kiện Nhóm. |
| AC-02 | Xác định kết quả Cá nhân | Danh sách có hội thoại đã đọc với bạn bè, hội thoại chưa đọc với người lạ, hội thoại nhóm, My Documents và một hội thoại 1:1 user không có quyền xem. Không áp dụng tài khoản cụ thể và thẻ. | Chọn Cá nhân. | Hiển thị hội thoại với bạn bè và hội thoại với người lạ. Không hiển thị nhóm, My Documents và hội thoại user không có quyền xem. |
| AC-03 | Kết hợp tài khoản, thẻ và quay về Tất cả | Đang lọc theo một tài khoản Zalo và một thẻ. Có hội thoại cá nhân và hội thoại nhóm khớp cả hai điều kiện. Có thêm hội thoại cá nhân chỉ khớp tài khoản và hội thoại cá nhân chỉ khớp thẻ. | \[1\]Chọn Cá nhân.<br>\[2\] Chọn lại Tất cả. | \[1\]Chỉ hiển thị hội thoại cá nhân thoả mãn cả điều kiện tài khoản và thẻ.<br>\[2\] Hiển thị hội thoại cá nhân và hội thoại nhóm thoả mãn cả hai điều kiện. Giá trị tài khoản và thẻ vẫn được giữ. |
| AC-04 | Ghim và tải thêm | Có nhóm ghim, hội thoại 1:1 ghim và đủ hội thoại 1:1 để tải thêm. | \[1\]Chọn Cá nhân.<br>\[2\] Cuộn xuống để tải thêm. | \[1\]Hội thoại 1:1 ghim được ưu tiên. Nhóm ghim không xuất hiện.<br>\[2\] Các dòng tải thêm đều khớp bộ lọc. |
| AC-05 | Nhận tin khi đang lọc Cá nhân | User đang chọn Cá nhân. Có một nhóm và một hội thoại 1:1 khớp điều kiện tài khoản, thẻ. | \[1\]Nhận tin mới từ nhóm.<br>\[2\] Nhận tin mới từ hội thoại 1:1. | \[1\]Nhóm không xuất hiện. Dropdown vẫn là Cá nhân.<br>\[2\] Hội thoại 1:1 cập nhật tin mới và vị trí theo thứ tự hiện tại. |
| AC-06 | Đang mở nhóm rồi lọc Cá nhân | User đang mở nhóm B, có nội dung đang soạn, tệp đính kèm và đang đọc tại một vị trí trong khung chat. Hội thoại 1:1 A đứng đầu kết quả lọc Cá nhân. | Chọn Cá nhân. | Danh sách bên trái hiển thị A ở đầu và không hiển thị nhóm B. Khung chat vẫn mở nhóm B, giữ nội dung đang soạn, tệp đính kèm và vị trí đọc. |
| AC-07 | Đang mở hội thoại 1:1 rồi lọc Nhóm | User đang mở hội thoại 1:1. Danh sách có đúng một nhóm chưa đọc. | Chọn Nhóm. | Danh sách chỉ hiện nhóm đó. Khung chat vẫn mở hội thoại 1:1. Nhóm chưa đọc giữ trạng thái chưa đọc. |
| AC-08 | Đổi tài khoản khi đang mở hội thoại | User đang mở hội thoại A thuộc tài khoản Lan Anh, có bản nháp và tệp đính kèm. | \[1\]Chọn tài khoản Minh Anh trong Phân loại.<br>\[2\] Chọn lại tài khoản Lan Anh. | \[1\]Danh sách chỉ hiển thị hội thoại của Minh Anh. Khung chat vẫn mở A, giữ bản nháp, tệp đính kèm và vị trí đọc.<br>\[2\] Dòng A xuất hiện lại trong danh sách. Khung chat vẫn mở A. |
| AC-09 | Chọn thẻ và xóa lọc khi đang mở hội thoại | User đang mở hội thoại A không có thẻ VIP. Danh sách có hội thoại B mang thẻ VIP. | \[1\]Chọn thẻ VIP trong Phân loại.<br>\[2\]Bỏ chọn thẻ VIP.<br>\[3\] Chọn lại VIP rồi thực hiện Xóa lọc trong Phân loại. | \[1\]Danh sách hiện B và loại A. Khung chat vẫn mở A.<br>\[2\]A xuất hiện lại trong danh sách.<br>\[3\] Danh sách cập nhật theo kết quả xóa lọc hiện tại. Khung chat vẫn mở A, giữ nội dung đang soạn, tệp đính kèm và vị trí đọc ở cả ba bước. |
| AC-10 | Danh sách Cá nhân rỗng khi đang mở chat | User đang mở một nhóm. Tài khoản và thẻ đang áp dụng không có hội thoại 1:1 phù hợp. | Chọn Cá nhân và đợi danh sách tải xong. | Hiển thị "Không có hội thoại cá nhân phù hợp." ở danh sách bên trái. Khung chat vẫn hiển thị nhóm đang mở. |
| AC-11 | Lọc khi chưa chọn hội thoại và có nhiều kết quả | Khung chat hiển thị "Chưa có đoạn hội thoại nào được chọn". Hội thoại đầu tiên trong danh sách là nhóm A chưa đọc. Có nhiều hội thoại 1:1 phù hợp với Cá nhân. | Chọn Cá nhân. | Chỉ hiển thị các hội thoại 1:1 phù hợp ở bên trái. Khung chat vẫn hiển thị "Chưa có đoạn hội thoại nào được chọn". Không tự mở A và các hội thoại trong kết quả. Trạng thái chưa đọc được giữ. |
| AC-12 | Lọc khi chưa chọn hội thoại và chỉ có một kết quả | Chưa chọn hội thoại. Danh sách có đúng một hội thoại 1:1 khớp tài khoản và thẻ đang áp dụng. Hội thoại này chưa đọc. | Chọn Cá nhân. | Danh sách chỉ có một dòng. Khung chat vẫn hiển thị "Chưa có đoạn hội thoại nào được chọn". Hội thoại đó vẫn chưa đọc. |
| AC-13 | Lọc khi chưa chọn hội thoại và không có kết quả | Chưa chọn hội thoại. Không có hội thoại 1:1 khớp điều kiện đang áp dụng. | Chọn Cá nhân và đợi tải xong. | Danh sách hiển thị "Không có hội thoại cá nhân phù hợp." Khung chat vẫn hiển thị "Chưa có đoạn hội thoại nào được chọn". |
| AC-14 | Lọc bằng Phân loại khi chưa chọn hội thoại | Chưa chọn hội thoại. Tài khoản Lan Anh có hội thoại mang thẻ VIP. | \[1\]Chọn Lan Anh trong Phân loại.<br>\[2\]Chọn thẻ VIP.<br>\[3\]Bỏ chọn VIP.<br>\[4\] Thực hiện Xóa lọc. | Danh sách cập nhật theo điều kiện của từng bước. Cả bốn bước đều giữ trạng thái "Chưa có đoạn hội thoại nào được chọn" và trạng thái chưa đọc của các hội thoại. |
| AC-15 | Đổi lọc liên tiếp khi đang tải | User đang cuộn sâu trong danh sách và đang mở một hội thoại. | Chọn Cá nhân, sau đó chọn Nhóm trước khi tải xong. Kết quả Cá nhân trả về sau kết quả Nhóm. | Danh sách hiển thị từ đầu theo kết quả Nhóm. Kết quả đến muộn không ghi đè danh sách. Nếu bộ lọc Nhóm trả về danh sách rỗng, chỉ hiển thị trạng thái rỗng sau khi kết quả Nhóm tải xong. Khung chat giữ hội thoại và vị trí đọc. |
| AC-16 | Dữ liệu lọc thay đổi khi đang mở hội thoại | User đang mở một hội thoại có thẻ VIP và danh sách đang lọc theo thẻ VIP. | Thẻ VIP bị gỡ và danh sách cập nhật. User vẫn có quyền xem hội thoại. | Dòng hội thoại biến mất khỏi danh sách. Khung chat vẫn mở hội thoại đó. |
| AC-17 | Mất quyền xem hội thoại đang mở | User đang mở một hội thoại 1:1. Hội thoại đã bị lọc ra khỏi danh sách khi chọn Nhóm. | User mất quyền xem hội thoại 1:1 đang mở. | Khung chat xử lý theo luồng mất quyền hiện tại. |
| AC-18 | Mở kết quả tìm kiếm ngoài bộ lọc | Đang chọn Cá nhân. Một hội thoại nhóm khớp từ khóa theo logic tìm kiếm hiện tại. | \[1\]Nhập từ khóa.<br>\[2\]Mở nhóm từ kết quả tìm kiếm.<br>\[3\] Thoát tìm kiếm. | \[1\]Kết quả tìm kiếm hiển thị nhóm.<br>\[2\]Khung chat mở đúng nhóm. Lựa chọn Cá nhân được giữ.<br>\[3\] Danh sách bên trái trở lại kết quả Cá nhân. Khung chat vẫn mở nhóm vừa chọn. |
| AC-19 | Hội thoại với người chưa kết bạn | Có hội thoại 1:1 A với bạn bè và hội thoại 1:1 B với người chưa kết bạn. B đáp ứng điều kiện Người lạ hiện tại. | \[1\]Chọn Cá nhân.<br>\[2\] Chọn Người lạ. | \[1\]Cả A và B xuất hiện.<br>\[2\] Chỉ B xuất hiện. Dropdown chỉ đánh dấu Người lạ. |
| AC-20 | Chủ động mở hội thoại sau khi lọc | Đang chọn Cá nhân, khung chat vẫn mở nhóm A nằm ngoài kết quả. Hội thoại B xuất hiện trong danh sách cá nhân. | User click dòng B. | Khung chat mở B. Các điều kiện lọc đang chọn được giữ. |
| AC-21 | Giữ giá trị lọc khi tải lại trang | Danh sách đang lọc theo Cá nhân, tài khoản Lan Anh và thẻ VIP. | User tải lại trang. | Dropdown vẫn hiển thị Cá nhân. Phân loại vẫn áp dụng Lan Anh và VIP. Danh sách chỉ hiển thị các hội thoại 1:1 đáp ứng các điều kiện đó. |

## 7. Change Log

| Version | Date | Author | Description |
|:--------|:-----|:-------|:------------|