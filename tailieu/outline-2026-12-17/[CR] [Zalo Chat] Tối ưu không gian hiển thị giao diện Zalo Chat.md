<!-- nguồn: https://docs.gopany.tech/doc/cr-zalo-chat-toi-uu-khong-gian-hien-thi-giao-dien-zalo-chat-AM0DqfxFme | id 0ab73728-d7a0-4129-9249-8e39fda99833 | updatedAt 2026-10-27T07:42:57.674Z | tải 2026-12-17 -->

| Request |     |     |     |
|:--------|:----|:----|:----|
| Component | \[Zalo Chat\]<br>Tối ưu không gian hiển thị giao diện Zalo Chat | ID  | N/A |
| Requested by | AVZ - Khách hàng | Date | 19/10/2026 |
| Priority | Medium |     |     |
| Status  | Approved |     |     |
|         |     |     |     |
| Written by | BA - Nguyễn Thị Phương Thảo |     |     |

 

## 1. Current Behavior

Hiện tại, top bar và right sidebar của Gopany đang hiển thị cố định tại các khu vực trong builder. Hai thanh chiếm một phần chiều cao và chiều rộng màn hình. Khi user mở Goni/AI Assistance từ right sidebar, khung trợ lý làm vùng Zalo Chat thu hẹp thêm.

Tại mục Hội thoại, khi user hover vào bất kỳ thành phần nào trên top bar, tiêu đề **Quản lý tin nhắn** xuất hiện phía trên và làm toàn bộ khung Zalo Chat co lại theo chiều cao. Khi user đưa chuột ra khỏi khu vực top bar, tiêu đề biến mất và khung chat mở rộng trở lại.

Tại **Chăm sóc khách hàng → Hội thoại** trên desktop, điều chỉnh ẩn top bar, right sidebar và khung Goni/AI Assistance để Zalo Chat sử dụng phần không gian được giải phóng. Đồng thời bỏ hiển thị tiêu đề **Quản lý tin nhắn** và hành vi hover làm co khung chat. Khi user rời mục Hội thoại, hai thanh hiển thị lại theo màn hình đích. Thay đổi chỉ nhằm tối ưu giao diện, giữ nguyên logic nghiệp vụ hiện tại.

## 2. Expectation

| Mục tiêu | Nội dung |
|:---------|:---------|
| Tăng không gian hiển thị Zalo Chat | Ẩn top bar và right sidebar khi user ở mục Hội thoại. Khung Zalo Chat sử dụng phần chiều cao và chiều rộng được giải phóng. Khung Goni/AI Assistance cũng được ẩn nếu đang mở trước khi user vào Hội thoại. |
| Mở rộng danh sách hội thoại và nội dung chat | Phần chiều cao tăng thêm giúp cả danh sách hội thoại và nội dung chat hiển thị được nhiều hơn. Phần chiều rộng tăng thêm dành cho vùng nội dung hội thoại. Chiều rộng danh sách hội thoại bên trái kế thừa logic hiện tại. |
| Giữ bố cục ổn định khi di chuyển chuột | Bỏ tiêu đề Quản lý tin nhắn và hành vi hover liên quan. Khung Zalo Chat không co lại, mở rộng trở lại khi user di chuyển chuột vào và ra khỏi khu vực phía trên. |
| Áp dụng theo màn hình đang truy cập | Truy cập trực tiếp bằng đường dẫn và tải lại trang cũng áp dụng cùng bố cục. Khi rời mục Hội thoại, top bar và right sidebar hiển thị lại theo màn hình đích. |

 

## 3. Scope of Work

### 3.1. In scope

* Điều chỉnh bố cục desktop tại Chăm sóc khách hàng → Hội thoại.
* Ẩn top bar, right sidebar và khung Goni/AI Assistance trong mục Hội thoại.
* Mở rộng khung Zalo Chat vào phần không gian được giải phóng.
* Bỏ hiển thị tiêu đề trang "Quản lý tin nhắn" và hành vi hover liên quan.
* Áp dụng khi chưa chọn hội thoại, danh sách hội thoại rỗng, đang mở hội thoại cá nhân, đang mở hội thoại nhóm và chuyển giữa các hội thoại.
* Áp dụng khi mở mục Hội thoại bằng điều hướng, truy cập trực tiếp bằng đường dẫn và tải lại trang.
* Hiển thị lại top bar và right sidebar khi user chuyển sang mục khác, bao gồm các mục khác trong Chăm sóc khách hàng.
* Giữ nguyên logic nghiệp vụ, chức năng chat, phân quyền và xử lý dữ liệu hiện tại. Thanh điều hướng bên trái và sidebar Thông tin hội thoại tiếp tục hoạt động theo logic hiện tại.

### 3.2. Out of scope

* Không hỗ trợ điều chỉnh giao diện mobile trong CR này.
* Không hỗ trợ thay đổi bố cục và hành vi hover tại các mục khác trong builder.
* Không hỗ trợ bật lại top bar và right sidebar bằng nút ẩn/hiện, thao tác hover trong mục Hội thoại.
* Không hỗ trợ bổ sung vị trí truy cập thay thế cho các chức năng trên hai thanh bị ẩn.

## 4. Change Details

| ID  | Current Behavior | New Behavior | Reason |
|:----|:-----------------|:-------------|:-------|
| CR-01 | • Top bar và right sidebar hiển thị cố định tại các khu vực trong builder.<br>• Mở Goni/AI Assistance làm vùng Zalo Chat thu hẹp thêm.<br>• Hover vào bất kỳ thành phần nào trên top bar làm xuất hiện tiêu đề Quản lý tin nhắn và co khung Zalo Chat theo chiều cao. Đưa chuột ra khỏi top bar thì tiêu đề biến mất, khung chat mở rộng trở lại. | • Tại Chăm sóc khách hàng → Hội thoại trên desktop, ẩn toàn bộ top bar và right sidebar. Khung Goni/AI Assistance cũng được ẩn nếu đang mở trước khi user vào Hội thoại.<br>• Khung Zalo Chat sử dụng phần chiều cao được giải phóng từ top bar và phần chiều rộng được giải phóng từ right sidebar, cùng phần không gian của khung trợ lý nếu trước đó đang mở.<br>• Phần chiều cao tăng thêm dành cho cả danh sách hội thoại và nội dung chat. Phần chiều rộng tăng thêm dành cho vùng nội dung hội thoại. Chiều rộng danh sách hội thoại kế thừa logic hiện tại.<br>• Bỏ tiêu đề Quản lý tin nhắn và hành vi hover liên quan. Khung Zalo Chat giữ nguyên vị trí, kích thước khi user di chuyển chuột vào và ra khỏi khu vực phía trên, với kích thước cửa sổ không đổi.<br>• Truy cập trực tiếp bằng đường dẫn và tải lại trang cũng áp dụng cùng bố cục.<br>• Khi rời mục Hội thoại, hai thanh hiển thị lại theo màn hình đích.<br>• Thanh điều hướng bên trái và các chức năng bên trong Zalo Chat tiếp tục hoạt động theo logic hiện tại. | Tăng không gian xem danh sách hội thoại và nội dung chat, giúp user tập trung trao đổi với khách hàng. Giữ bố cục chat ổn định khi di chuyển chuột. |

 

## 5. Xác định thành phần

 ![](/api/attachments.redirect?id=6ba41c8a-dc12-49c2-b1cf-9b265c9088ac)

| Thành phần | Mô tả |
|:-----------|:------|
| Top bar của Gopany | Thanh cố định phía trên, chứa chọn workspace, Hướng dẫn nhanh, ngôn ngữ, thông báo và tài khoản. |
| Right sidebar của Gopany | Thanh cố định bên phải. User click nút Goni/AI Assistance trên thanh để mở khung trợ lý. |
| Khung Goni/AI Assistance | Khung trợ lý mở ra khi user click Goni/AI Assistance trên right sidebar, làm thu hẹp vùng nội dung bên cạnh. |
| Tiêu đề trang | Dòng "Quản lý tin nhắn" nằm phía trên khung Zalo Chat, xuất hiện khi user hover vào bất kỳ thành phần nào trên top bar. |
| Thành phần bên trong Zalo Chat | Danh sách hội thoại, đầu hội thoại, nội dung chat, vùng soạn tin và sidebar Thông tin hội thoại. Các thành phần này tiếp tục sử dụng theo logic hiện tại. |

 

## 6. Business Rules

| ID  | Quy tắc |
|:----|:--------|
| BR-01 | Khi user ở Chăm sóc khách hàng → Hội thoại trên desktop, hệ thống ẩn toàn bộ top bar và right sidebar của Gopany. Các mục khác trong builder tiếp tục hiển thị hai thanh theo logic hiện tại. |
| BR-02 | Khi user chuyển từ mục khác vào Hội thoại trong lúc khung Goni/AI Assistance đang mở, hệ thống ẩn cả right sidebar và khung trợ lý. Khung Zalo Chat mở rộng vào phần chiều rộng trước đó do thanh bên phải và khung trợ lý chiếm. Trạng thái mở/đóng trợ lý ở các mục khác kế thừa logic hiện tại. |
| BR-03 | Khung Zalo Chat sử dụng phần chiều cao được giải phóng từ top bar và phần chiều rộng được giải phóng từ right sidebar. Phần không gian sau khi ẩn các thành phần này trở thành không gian hiển thị của Zalo Chat. |
| BR-04 | Phần chiều cao tăng thêm được sử dụng cho cả danh sách hội thoại và nội dung chat. Phần chiều rộng tăng thêm dành cho vùng nội dung hội thoại. Chiều rộng danh sách hội thoại bên trái kế thừa logic hiện tại. |
| BR-05 | Hệ thống bỏ hiển thị tiêu đề trang "Quản lý tin nhắn", đồng thời bỏ phần không gian dành cho tiêu đề này. Di chuyển chuột vào và ra khỏi vùng phía trên không làm xuất hiện lại top bar, tiêu đề trang và khung Zalo Chat giữ nguyên vị trí và kích thước, không bị đẩy xuống, co lại rồi mở rộng trở lại theo hành vi hover cũ khi kích thước cửa sổ không đổi. |
| BR-06 | Bố cục mới được áp dụng trong toàn bộ thời gian user ở mục Hội thoại, kể cả khi chưa chọn hội thoại và khi danh sách hội thoại rỗng. Việc chọn hội thoại cá nhân, chọn hội thoại nhóm và chuyển giữa các hội thoại không làm hai thanh, khung Goni/AI Assistance và tiêu đề trang xuất hiện lại. |
| BR-07 | Truy cập trực tiếp bằng đường dẫn đến mục Hội thoại và tải lại trang tại mục này cũng áp dụng cùng bố cục như khi user truy cập qua thanh điều hướng. |
| BR-08 | Khi user rời mục Hội thoại, top bar và right sidebar được hiển thị lại theo màn hình đích, kể cả khi chuyển sang mục khác trong Chăm sóc khách hàng. Khi user quay lại Hội thoại, hai thanh tiếp tục được ẩn và khung Zalo Chat sử dụng phần không gian được giải phóng. |
| BR-09 | Thanh điều hướng bên trái tiếp tục hiển thị và hoạt động theo logic hiện tại. |

 

## 7. Acceptance Criteria

| ID  | Tiêu chí | Given | When | Then |
|:----|:---------|:------|:-----|:-----|
| AC-01 | Áp dụng khi chưa mở hội thoại | User sử dụng desktop và có quyền truy cập mục Hội thoại. | \[1\]User mở mục Hội thoại khi chưa chọn cuộc hội thoại nào.<br><br>\[2\] User mở mục Hội thoại khi danh sách hội thoại rỗng. | \[1\]Hệ thống hiển thị trạng thái chưa chọn hội thoại theo logic hiện tại. Top bar, right sidebar và tiêu đề trang không hiển thị. Khung Zalo Chat sử dụng phần không gian của các thành phần bị ẩn.<br><br>\[2\] Hệ thống hiển thị trạng thái danh sách rỗng theo logic hiện tại và áp dụng cùng bố cục. |
| AC-02 | Áp dụng với hội thoại cá nhân và nhóm | User đang ở mục Hội thoại trên desktop. | \[1\]User mở một hội thoại cá nhân.<br><br>\[2\] User mở một hội thoại nhóm. | \[1\]Bố cục mới tiếp tục được áp dụng. User xem và trao đổi tin nhắn trong hội thoại cá nhân theo logic hiện tại.<br><br>\[2\] Bố cục mới tiếp tục được áp dụng. User xem và trao đổi tin nhắn trong hội thoại nhóm theo logic hiện tại. |
| AC-03 | Sử dụng phần không gian được giải phóng | User đang mở một hội thoại trên desktop. Cửa sổ có cùng kích thước khi đối chiếu trước và sau thay đổi. | User xem danh sách hội thoại và nội dung chat theo bố cục mới. | Khung Zalo Chat sử dụng thêm chiều cao từ khu vực top bar và phần tiêu đề trang bị loại bỏ. Vùng nội dung hội thoại sử dụng thêm chiều rộng từ khu vực right sidebar bị ẩn. Chiều rộng danh sách hội thoại kế thừa logic hiện tại. |
| AC-04 | Vào Hội thoại khi AI Assistance đang mở | User đang ở một mục khác trên desktop và đã mở khung Goni/AI Assistance từ right sidebar. | User chuyển đến Chăm sóc khách hàng → Hội thoại. | Toàn bộ top bar, right sidebar và khung Goni/AI Assistance được ẩn. Vùng Zalo Chat mở rộng vào phần không gian trước đó do các thành phần này chiếm. |
| AC-05 | Bỏ hành vi hover làm co khung Zalo Chat | User đang ở mục Hội thoại trên desktop. Kích thước cửa sổ không thay đổi trong quá trình kiểm tra. | User di chuyển chuột vào, di chuyển trong rồi đưa chuột ra khỏi khu vực phía trên, nơi top bar từng hiển thị. | Không hiển thị lại top bar và tiêu đề "Quản lý tin nhắn". Trong suốt quá trình di chuyển chuột, khung Zalo Chat giữ nguyên vị trí và kích thước, không bị đẩy xuống, co lại rồi mở rộng trở lại theo hành vi hover cũ. |
| AC-06 | Chuyển giữa các hội thoại | User đang mở một hội thoại trong mục Hội thoại trên desktop. | User lần lượt chuyển sang các hội thoại cá nhân và hội thoại nhóm khác. | Bố cục mới được duy trì. Top bar, right sidebar, khung Goni/AI Assistance và tiêu đề trang không xuất hiện lại. |
| AC-07 | Truy cập trực tiếp và tải lại trang | User sử dụng desktop và có quyền truy cập mục Hội thoại. | \[1\]User truy cập trực tiếp đường dẫn đến mục Hội thoại.<br><br>\[2\] User tải lại trang khi đang ở mục Hội thoại. | \[1\]Hệ thống áp dụng cùng bố cục như khi truy cập qua thanh điều hướng.<br><br>\[2\]Hệ thống tiếp tục áp dụng bố cục mới sau khi tải lại trang.<br><br>Việc hiển thị hội thoại đang chọn kế thừa logic hiện tại. |
| AC-08 | Rời mục Hội thoại và quay lại | User đang ở mục Hội thoại trên desktop. | \[1\]User chuyển sang một mục khác trong Chăm sóc khách hàng.<br><br>\[2\]User chuyển sang một khu vực khác trong builder.<br><br>\[3\] User quay lại mục Hội thoại. | \[1\]Top bar và right sidebar hiển thị lại theo màn hình đích.<br><br>\[2\]Top bar và right sidebar hiển thị lại theo màn hình đích.<br><br>\[3\]Top bar, right sidebar, khung Goni/AI Assistance và tiêu đề trang được ẩn. Zalo Chat sử dụng phần không gian được giải phóng.<br><br>Trạng thái mở/đóng khung Goni/AI Assistance ngoài mục Hội thoại kế thừa logic hiện tại. |
| AC-09 | Sử dụng sidebar Thông tin hội thoại | User đang mở một hội thoại trong mục Hội thoại trên desktop. | User mở rồi đóng sidebar Thông tin hội thoại của Zalo Chat. | Sidebar Thông tin hội thoại mở/đóng và điều chỉnh vùng chat theo logic hiện tại. Top bar và right sidebar của Gopany tiếp tục được ẩn. |
| AC-10 | Điều hướng bằng Back/Forward | User đã chuyển giữa mục Hội thoại và một mục khác trong builder trên cùng tab trình duyệt. | User dùng Back và Forward của trình duyệt để chuyển lại giữa hai mục. | Khi màn hình đích là Hội thoại, hệ thống áp dụng bố cục mới. Khi màn hình đích là mục khác, top bar và right sidebar hiển thị lại theo màn hình đích. |
| AC-11 | Thay đổi kích thước cửa sổ desktop | User đang ở mục Hội thoại. Kích thước cửa sổ trước và sau thay đổi đều thuộc giao diện desktop. | User thay đổi chiều cao và chiều rộng cửa sổ. | Khung Zalo Chat điều chỉnh theo không gian hiện có. Top bar, right sidebar, khung Goni/AI Assistance và tiêu đề trang tiếp tục được ẩn, phần không gian của các thành phần này tiếp tục được sử dụng cho Zalo Chat. |

 

## 8. Data Migration

Không yêu cầu chuyển đổi dữ liệu. Thay đổi chỉ áp dụng cho bố cục và hành vi hiển thị giao diện.

## 9. Change Log

| Version | Date | Nội dung thay đổi |
|:--------|:-----|:------------------|