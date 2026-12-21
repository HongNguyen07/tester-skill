<!-- nguồn: https://docs.gopany.tech/doc/nr-zalo-chat-bo-sung-hien-thi-hoi-thoai-voi-nguoi-la-nSRfXt08Rd | id f4314b8e-b7ae-42d6-a55a-26b4e89285ae | updatedAt 2026-12-21T05:50:57.552Z | tải 2026-12-21 -->

| **New Request** |     |     |     |
|-------------|-----|-----|-----|
| Feature     | \[Zalo Chat\] Bổ sung hiển thị hội thoại với người lạ | ID  | ZC-023 |
| Requested by | BA - Nguyễn Thị Phương Thảo | Date | 17/11/2026 |
| Priority    | Medium |     |     |
| Status      |     |     |     |
| Written by  | BA - Nguyễn Thị Phương Thảo |     |     |

## 1. Business Objective

Nhân sự cần tìm lại những khách đang trao đổi nhưng chưa kết bạn với tài khoản Zalo phụ trách, gồm cả khách nhắn đến và khách được nhân sự chủ động liên hệ. Bộ lọc Người lạ tập hợp các hội thoại này để nhân sự có thể tiếp tục tư vấn, phản hồi và gửi lời mời kết bạn mà không phải mở từng hội thoại để kiểm tra quan hệ.

## 2. Scope of Work

### 2.1. In Scope

* Hiển thị hội thoại 1:1 với người chưa kết bạn tại mục Người lạ trong dropdown lọc danh sách hội thoại trên Zalo Chat web desktop. Áp dụng cho hội thoại đã có trước khi triển khai và hội thoại phát sinh mới, trong phạm vi user có quyền xem.
* Tự cập nhật danh sách đang mở khi Gopany ghi nhận thay đổi quan hệ. Hội thoại vẫn hiển thị theo tên tại Tất cả và các bộ lọc khác theo điều kiện hiện tại của từng mục.

### 2.2. Out of Scope

* Không hỗ trợ hội thoại với tài khoản Zalo OA.
* Không bổ sung tìm kiếm giới hạn trong kết quả của bộ lọc Người lạ.

## 3. Điều kiện hiển thị tại Người lạ

Bảng dưới áp dụng cho hội thoại 1:1 đã được tạo, user có quyền xem, chưa ẩn và khớp Phân loại đang chọn. Quan hệ được xét giữa tài khoản Zalo liên kết của hội thoại và người đang trao đổi.

| Trạng thái Gopany đã ghi nhận | Kết quả tại Người lạ |
|-------------------------------|----------------------|
| Hai bên chưa kết bạn          | Hiển thị, kể cả khi chỉ tài khoản Zalo liên kết đã gửi tin. |
| Lời mời do một trong hai bên gửi đang chờ chấp nhận | Hiển thị. Thu hồi, từ chối lời mời vẫn giữ hội thoại trong danh sách. |
| Hai bên đã kết bạn            | Không hiển thị.      |
| Hai bên đã xóa bạn            | Hiển thị lại ngay khi Gopany ghi nhận thay đổi, kể cả khi tin gần nhất được gửi lúc hai bên còn là bạn. |
| Gopany chưa từng xác định được quan hệ | Tạm chưa hiển thị. Khi có kết quả, Gopany tự xét lại hội thoại. |
| Gopany ghi nhận tài khoản của người đang trao đổi đã bị xóa | Không hiển thị.      |

## 4. Business Rules

| ID  | Nội dung | Business Rule |
|-----|----------|---------------|
| BR-01 | Phạm vi lọc và tải thêm | Khi user chọn Người lạ, server áp dụng điều kiện tại mục 3 và các điều kiện hiển thị của user trên toàn bộ hội thoại thuộc phạm vi truy cập, sau đó sắp xếp và phân trang kết quả. Mở bộ lọc, tải thêm và đổi Phân loại sử dụng dữ liệu quan hệ trên server, không gọi Hub cho từng dòng hội thoại. |
| BR-02 | Hội thoại đủ điều kiện | Chỉ xét hội thoại 1:1 đã được tạo. Loại trừ hội thoại nháp, nhóm, My Documents và tài khoản OA. Một lời mời kết bạn kèm lời chào chưa tạo hội thoại. User xóa lịch sử vẫn thấy hội thoại đủ điều kiện theo nghiệp vụ xóa lịch sử hiện tại. |
| BR-03 | Tài khoản nguồn và quyền xem | Cùng một khách trao đổi với hai tài khoản Zalo liên kết thì xét riêng từng cặp. Với từng user, áp dụng quyền truy cập tài khoản, quyền xem hội thoại theo phân công, quyền xem hội thoại chưa gán, trạng thái ẩn và Phân loại hiện tại. Khi có thay đổi về quyền, phân công, thẻ, trạng thái ẩn, danh sách của user cập nhật theo kết quả mới. Gỡ phân công chỉ làm hội thoại rời danh sách của user khi user mất quyền xem thực tế. |
| BR-04 | Thay đổi quan hệ | Chấp nhận kết bạn thành công trên Gopany làm hội thoại rời Người lạ. Xóa bạn thành công đưa hội thoại đủ điều kiện vào lại, không cần tin mới. Thao tác thất bại giữ kết quả theo quan hệ đã ghi nhận. Với thay đổi bên ngoài Gopany, áp dụng mục 5. |
| BR-05 | Tin nhắn đầu tiên | Hội thoại được xét từ tin đầu tiên ở cả hai chiều. Với tin đến, xét khi Gopany nhận tin. Với tin do tài khoản liên kết gửi, xét khi gửi thành công trên Gopany. Nếu gửi từ ứng dụng Zalo, xét khi Gopany đồng bộ được tin. Nếu chưa xác định được quan hệ, xử lý theo mục 5. Không cần bên kia phản hồi. Tin gửi thất bại chưa đưa hội thoại nháp vào danh sách. Đọc tin, trả lời và chiều của tin gần nhất không thay đổi điều kiện lọc. |
| BR-06 | Trạng thái kết nối | Tài khoản mất kết nối dùng quan hệ gần nhất đã xác nhận. Khi kết nối lại, Gopany tự đối chiếu quan hệ của các hội thoại 1:1, gồm thay đổi trong thời gian mất kết nối. Với tài khoản mới liên kết, xét từng hội thoại khi có dữ liệu. Với tài khoản từng xóa liên kết, chỉ xét hội thoại lịch sử sau khi được phép hiển thị theo nghiệp vụ khôi phục tại mục 7. |
| BR-07 | Danh sách và khung chat đang mở | Khi quan hệ thay đổi, hệ thống giữ lựa chọn lọc, vị trí cuộn và thứ tự tương đối của các dòng còn lại. Dòng mới đủ điều kiện xuất hiện đúng vị trí trong phần đã tải. Nếu còn trang sau và dòng thuộc trang chưa tải, dòng xuất hiện khi user tải đến vị trí đó. Nếu danh sách đã tải hết, thêm dòng ngay, kể cả khi đây là dòng đầu tiên.<br>Khi hội thoại đang mở rời danh sách do đổi quan hệ, user còn quyền xem tiếp tục đọc, soạn tin và giữ tệp đang đính kèm. Nếu dòng xuất hiện lại trong phần đang hiển thị, đánh dấu dòng đang chọn. User chủ động ẩn hội thoại đang mở thì đóng khung chat theo nghiệp vụ ẩn hiện tại. User mất quyền xem thì áp dụng nghiệp vụ thu hồi quyền hiện tại. |
| BR-08 | Ảnh hưởng tới dữ liệu hội thoại | Việc phân loại lại chỉ cập nhật danh sách. Giữ nguyên thời gian hoạt động, số chưa đọc và phân công. Không phát thông báo riêng cho việc thêm, bỏ dòng khỏi bộ lọc. Tin nhắn mới và lời mời kết bạn áp dụng nghiệp vụ thông báo hiện tại. |
| BR-09 | Ghim và sắp xếp | Trong tập kết quả đủ điều kiện, hiển thị hội thoại ghim trước theo nghiệp vụ ghim hiện tại. Các hội thoại còn lại xếp theo thời gian tin gần nhất. Thời điểm xóa bạn, xác định quan hệ, khôi phục dữ liệu đều không làm mới thời gian tin nhắn. |
| BR-10 | Tìm kiếm và bỏ ẩn | Tìm kiếm áp dụng phạm vi tìm kiếm và quyền xem hiện tại. Khi thoát tìm kiếm, trở về Người lạ cùng các giá trị Phân loại đang chọn. Mở một liên hệ chưa có hội thoại từ kết quả tìm kiếm chỉ mở nháp. Một hội thoại đang ẩn hiện lại khi user mở từ kết quả tìm kiếm, khi có tin mới theo nghiệp vụ ẩn hiện tại, khi user chọn Hoàn tác sau thao tác ẩn. Khi hội thoại hiện lại, xét toàn bộ điều kiện lọc của user. |
| BR-11 | Tải lại trang | Giữ mục Người lạ và các giá trị tài khoản, thẻ trong Phân loại. Hiển thị kết quả theo dữ liệu hiện tại ngay sau khi tải lại. |
| BR-12 | Danh sách trống | Khi danh sách không có dòng đủ điều kiện hiển thị, hiện "Chưa có hội thoại với người lạ", kể cả khi đang áp dụng Phân loại. Khi có dòng đầu tiên, danh sách thay trạng thái trống bằng dòng hội thoại. Nếu chưa chọn hội thoại, khung chat tiếp tục hiển thị "Chưa có đoạn hội thoại nào được chọn" đến khi user chủ động mở. |

## 5. Nguồn dữ liệu và thời điểm cập nhật quan hệ

Danh sách đang mở cập nhật real time từ thời điểm Gopany ghi nhận được quan hệ mới. Việc cập nhật tự thực hiện khi tài khoản đang kết nối, kể cả khi user chưa mở hội thoại, chưa tìm kiếm khách và không tải lại trang.

| Tình huống | Cách xử lý |
|------------|------------|
| Hub có sự kiện thay đổi quan hệ | Với loại sự kiện Hub hỗ trợ, khi Gopany nhận sự kiện, cập nhật đúng cặp tài khoản và tự xét lại hội thoại. Áp dụng cho thay đổi từ ứng dụng Zalo của tài khoản liên kết và thay đổi do đối phương thực hiện. |
| Hub thiếu sự kiện nhưng có thể lấy quan hệ hiện tại | Gopany tự đối chiếu quan hệ trên server và cập nhật danh sách khi có kết quả. Cần xác nhận với Dev các loại sự kiện Hub hỗ trợ, thời điểm tự đối chiếu và độ trễ tối đa để nghiệm thu, đặc biệt khi đối phương xóa bạn. |
| Chưa có quan hệ đã xác nhận | Hội thoại vẫn thuộc Tất cả theo quyền xem. Gopany tự xác định quan hệ và xét lại ngay khi có kết quả, dù không phát sinh tin tiếp theo. Việc có tên trong danh bạ đã lưu cũng chưa đủ để xác nhận hai bên hiện là bạn. Chỉ phân loại khi có dữ liệu xác nhận quan hệ. |
| Đối chiếu tạm thời thất bại | Giữ giá trị gần nhất đã xác nhận. Nếu chưa từng có giá trị, tiếp tục chờ xác định. Hệ thống tự kiểm tra lại khi nguồn dữ liệu khả dụng. Lỗi tra cứu không phải căn cứ để xác định tài khoản khách đã bị xóa. |
| Dữ liệu đến muộn, đến lặp | Kết quả cũ không ghi đè quan hệ mới hơn đã xác nhận. Cùng một hội thoại chỉ có một dòng dù tin nhắn, sự kiện, kết quả đối chiếu được đồng bộ nhiều lần. |

Trước khi nghiệm thu, cần xác nhận phạm vi dữ liệu quan hệ hiện có trên server cho các hội thoại cũ. Nếu server thiếu dữ liệu và Hub cũng không cung cấp quan hệ cho một nhóm liên hệ, cần ghi nhận phạm vi chưa thể phân loại. Các hội thoại này tiếp tục áp dụng dòng "Chưa có quan hệ đã xác nhận".

## 6. Acceptance Criteria

Các tình huống độc lập. Mặc định user đang chọn Người lạ, có quyền xem hội thoại đang xét, chưa ẩn hội thoại và Phân loại cho phép hiển thị. Z1, Z2 là hai tài khoản Zalo liên kết. Các nhánh ghi "độc lập" bắt đầu lại từ điều kiện ban đầu.

| ID  | Tình huống | Given | When | Then |
|-----|------------|-------|------|------|
| AC-01 | Shop nhắn trước | Lan chưa kết bạn với Z1. Hai bên chưa có hội thoại. | User tìm Lan, mở nháp. Lần gửi đầu thất bại, user gửi lại thành công rồi thoát tìm kiếm. | Gửi thất bại chưa thêm dòng. Sau lần thành công, Người lạ có một dòng tên Lan, dù Lan chưa phản hồi. |
| AC-02 | Tin đầu tiên đồng bộ từ Zalo | Gopany đã xác nhận Lan chưa kết bạn với Z1. Hai bên chưa có hội thoại. | Thử độc lập hai chiều. \[1\] Lan nhắn cho Z1. \[2\] Chủ Z1 nhắn trước cho Lan từ ứng dụng Zalo. | Khi tin được đồng bộ, hội thoại xuất hiện trong Người lạ và Tất cả. Số chưa đọc xử lý theo chiều tin và nghiệp vụ hiện tại. |
| AC-03 | Đọc và trả lời | Hội thoại với Lan đang hiển thị và có tin chưa đọc. | User mở đọc, sau đó gửi tin trả lời. | Hội thoại vẫn thuộc Người lạ sau cả hai thao tác. Số chưa đọc và tin gần nhất cập nhật theo nghiệp vụ hiện tại. |
| AC-04 | Lời mời đang chờ | Hội thoại với Lan đang hiển thị. | Thử độc lập. \[1\] Z1 gửi lời mời rồi thu hồi. \[2\] Lan gửi lời mời rồi Z1 từ chối. | Hội thoại vẫn hiển thị ở cả bước gửi, nhận, thu hồi và từ chối. |
| AC-05 | Chấp nhận kết bạn | Hội thoại với Lan là dòng cuối cùng trong Người lạ. User đang mở, có nội dung nháp và tệp đính kèm. | Thử độc lập. \[1\] User chấp nhận lời mời thành công trên Gopany. \[2\] Lan chấp nhận trên Zalo, Hub gửi sự kiện. | \[1\] Khi thao tác thành công, \[2\] khi Gopany nhận sự kiện, dòng Lan rời danh sách. Bên trái hiện trạng thái trống. Khung chat vẫn mở, nội dung nháp và tệp đính kèm được giữ. |
| AC-06 | Xóa bạn khi đã có hội thoại | Ba hội thoại chưa ghim có tin gần nhất lúc 10h, 9h, 8h cùng ngày. Hội thoại 9h với Lan đang là bạn của Z1. | Thử độc lập. \[1\] Z1 xóa bạn thành công trên Gopany. \[2\] Một bên xóa bạn trên Zalo, Gopany nhận sự kiện. | Hội thoại với Lan xuất hiện giữa dòng 10h và 8h, không cần tin mới. Việc thêm dòng không phát thông báo, không tăng số chưa đọc, không đổi phân công. |
| AC-07 | Hội thoại đang mở vào lại danh sách | User mở hội thoại với Lan từ Tất cả, sau đó chọn Người lạ. Z1 và Lan đang là bạn. Danh sách đã tải hết. | User xóa bạn với Lan thành công từ đầu hội thoại. | Dòng Lan xuất hiện ở trạng thái đang chọn. User tiếp tục ở khung chat với Lan. |
| AC-08 | Vị trí dòng mới khi tải thêm | Một hội thoại vừa đủ điều kiện có vị trí xếp sau dòng cuối đang thấy. | Thử độc lập khi \[1\] còn trang chưa tải, \[2\] đã tải hết danh sách. | \[1\] Giữ vị trí cuộn. Dòng xuất hiện khi tải đến đúng vị trí. \[2\] Dòng xuất hiện ngay ở cuối danh sách. |
| AC-09 | Một khách, hai tài khoản nguồn | Lan có hội thoại với Z1 và Z2. Lan đã là bạn của Z1, chưa là bạn của Z2. | User xem Người lạ với cả hai tài khoản. | Chỉ hội thoại Z2–Lan xuất hiện. |
| AC-10 | Loại trừ hội thoại | User có nhóm, My Documents, hội thoại nháp và hội thoại với OA. Một liên hệ mới chỉ gửi lời mời kèm lời chào. | User chọn Người lạ. | Không hiển thị các hội thoại nêu trên. Lời mời riêng lẻ không tạo dòng hội thoại mới. |
| AC-11 | Tài khoản khách đã xóa | Lan đang hiển thị trong Người lạ. | \[1\] Tra cứu thông tin Lan tạm thời lỗi. \[2\] Sau đó Gopany xác nhận tài khoản Lan đã bị xóa. | \[1\] Giữ dòng Lan theo dữ liệu đã xác nhận. \[2\] Bỏ dòng Lan. |
| AC-12 | Kết hợp Phân loại | Có hai hội thoại đủ điều kiện. H1 thuộc Z1, thẻ VIP. H2 thuộc Z2, thẻ Mới. | Chọn lần lượt \[1\] riêng Z2, \[2\] riêng VIP, \[3\] đồng thời Z2 và VIP. \[4\] Khi đang ở bước 3, H2 được gắn thêm VIP, sau đó gỡ VIP. | \[1\] Chỉ H2. \[2\] Chỉ H1. \[3\] Danh sách trống. \[4\] H2 tự xuất hiện khi gắn thẻ và rời danh sách khi gỡ thẻ. |
| AC-13 | Ghim hội thoại | User đã ghim hai hội thoại. Một khách là bạn của Z1, một khách chưa kết bạn. | User chọn Người lạ. | Chỉ dòng ghim của khách chưa kết bạn xuất hiện trong nhóm ghim, trước các hội thoại chưa ghim. |
| AC-14 | Ẩn và xóa lịch sử theo user | An và Bình đều có quyền xem hội thoại với Lan, cùng Phân loại. An đang mở hội thoại. | \[1\] An ẩn hội thoại. \[2\] An tìm, mở lại rồi thoát tìm kiếm. \[3\] An xóa lịch sử của mình. | \[1\] Dòng Lan rời danh sách của An, khung chat đóng. Bình vẫn thấy Lan. \[2\] Dòng Lan hiện lại cho An. Tin mới làm hiện lại hội thoại đang ẩn theo cùng điều kiện lọc. \[3\] An vẫn thấy dòng Lan với preview trống. |
| AC-15 | Phân công và quyền xem hội thoại chưa gán | An và Bình là nhân sự được chia sẻ Z1. An được xem hội thoại gán cho mình. Bình được xem hội thoại gán cho mình và hội thoại chưa gán. Hội thoại với Lan chưa gán cho ai. | \[1\] Cả hai mở Người lạ. \[2\] Gán riêng hội thoại cho An. \[3\] Gỡ An để hội thoại trở lại chưa gán. | \[1\] Chỉ Bình thấy. \[2\] Chỉ An thấy. \[3\] Chỉ Bình thấy. Danh sách cập nhật theo quyền thực tế ở từng bước. |
| AC-16 | Mở hội thoại ngoài bộ lọc từ tìm kiếm | User đang chọn Người lạ và có quyền xem hội thoại với Mai. Mai đã là bạn của Z1. | User tìm Mai, mở hội thoại rồi thoát tìm kiếm. | Khung chat mở với Mai. Danh sách bên trái trở về Người lạ cùng Phân loại trước khi tìm. Mai không xuất hiện trong danh sách này. |
| AC-17 | Tải lại trang | User đang chọn Người lạ, tài khoản Z1 và thẻ VIP. | User tải lại trang. | Dropdown vẫn chọn Người lạ. Phân loại vẫn chọn Z1 và VIP. Danh sách chỉ hiển thị hội thoại đáp ứng đồng thời các điều kiện đó. |
| AC-18 | Danh sách trống nhận dòng đầu tiên | Chưa chọn hội thoại, Người lạ hiện "Chưa có hội thoại với người lạ". | Một hội thoại đủ điều kiện được thêm vào danh sách. | Thông báo trống được thay bằng dòng hội thoại. Khung chat vẫn hiện "Chưa có đoạn hội thoại nào được chọn". |
| AC-19 | Mất kết nối rồi kết nối lại | Lan thuộc Người lạ và đang chờ chấp nhận lời mời của Z1. | Z1 mất kết nối, Lan chấp nhận trên Zalo. Sau đó Z1 kết nối lại. | Trong lúc mất kết nối, giữ dòng Lan. Khi đối chiếu xác nhận hai bên đã là bạn, dòng tự rời danh sách. |
| AC-20 | Hội thoại có trước khi triển khai | Z1 có hội thoại cũ với Lan chưa kết bạn và Mai đã là bạn. Cả hai không có tin mới. | Gopany xử lý dữ liệu cũ và xác định xong quan hệ. | Chỉ Lan xuất hiện tại Người lạ theo thứ tự hiện tại. Lịch sử, thẻ, ghim, phân công và số chưa đọc được giữ. |
| AC-21 | Tài khoản mới liên kết | Z2 mới liên kết, có một hội thoại với khách chưa kết bạn và một hội thoại với bạn bè. | Hai hội thoại sẵn sàng hiển thị và Gopany xác định được quan hệ cho từng cặp. | Chỉ hội thoại với khách chưa kết bạn xuất hiện trong Người lạ. |
| AC-22 | Có tin trước khi biết quan hệ | Gopany nhận tin của Lan nhưng chưa từng xác định được quan hệ Z1–Lan. | User vẫn để mở bộ lọc. Gopany tự xác định được hai bên chưa kết bạn. | Ban đầu có thể thấy Lan trong Tất cả theo quyền xem. Khi có kết quả, dòng Lan tự xuất hiện trong Người lạ dù user chưa tìm, chưa mở Lan và không nhận thêm tin. |
| AC-23 | Thiếu sự kiện từ bên ngoài | Z1 đang kết nối. Lan là bạn của Z1, đã có hội thoại. | Lan xóa bạn từ điện thoại. Hub không gửi sự kiện. Gopany tự đối chiếu thành công khi user đang xem Người lạ. | Dòng Lan tự xuất hiện theo thứ tự hiện tại trong thời gian tối đa đã thống nhất trước khi nghiệm thu cho nhánh tự đối chiếu. User không cần reload. |
| AC-24 | Kết quả cũ về sau thay đổi mới | Gopany đã xác nhận Z1 và Lan vừa kết bạn. | Một kết quả đối chiếu từ trước lúc kết bạn trả về "chưa kết bạn". Hub đồng bộ lại tin và sự kiện đã xử lý. | Lan tiếp tục ở ngoài Người lạ. Hội thoại không bị nhân đôi. |
| AC-25 | Lọc trước khi phân trang | User được xem 21 hội thoại chưa ghim. 20 hội thoại đầu trong Tất cả đều là bạn. Chỉ hội thoại thứ 21 là người chưa kết bạn. | User chọn Người lạ khi chưa tải trang thứ hai của Tất cả. | Hội thoại thứ 21 xuất hiện ngay ở trang đầu tiên của Người lạ. |
| AC-26 | Liên kết lại tài khoản đã xóa liên kết | Z1 đã kết nối lại. Lịch sử cũ với Lan đang được khôi phục. Một khách mới nhắn đến trong thời gian này. Cả hai đều chưa kết bạn. | Gopany xác định quan hệ của khách mới. Với Lan, thử độc lập hai thứ tự hoàn tất giữa khôi phục lịch sử và xác định quan hệ. | Khách mới xuất hiện ngay khi đủ điều kiện. Dòng lịch sử của Lan chỉ xuất hiện khi cả hai việc hoàn tất. Trạng thái "Đang đồng bộ dữ liệu" của luồng khôi phục thực hiện theo nghiệp vụ hiện tại. |

## 7. Data Migration

| Phạm vi | Xử lý hội thoại đã có trước khi triển khai |
|---------|--------------------------------------------|
| Tài khoản đang kết nối | Xét toàn bộ hội thoại 1:1 hiện có. Dùng quan hệ đã xác nhận trên server, bổ sung kết quả cho các cặp còn thiếu. User nhìn thấy hội thoại đủ điều kiện mà không cần mở lại khách và không cần tin mới. |
| Tài khoản mất kết nối | Dùng dữ liệu gần nhất đã xác nhận cho từng cặp. Các cặp chưa có dữ liệu chờ xác định. Khi tài khoản kết nối lại, tự đối chiếu để bổ sung phần thiếu và cập nhật thay đổi trong thời gian gián đoạn. |
| Tài khoản đã xóa liên kết | Chưa xử lý khi tài khoản còn bị xóa liên kết. Khi liên kết lại đúng tài khoản trong workspace, hội thoại lịch sử hiển thị theo nghiệp vụ khôi phục của G010. Hội thoại mới phát sinh trong thời gian khôi phục được xét độc lập với lịch sử cũ. |
| Hiển thị và bảo toàn dữ liệu | Cập nhật danh sách theo kết quả đã xác định. Không bổ sung trạng thái xử lý riêng cho bước xác định quan hệ. Việc phân loại dữ liệu cũ không tạo hội thoại, không sửa lịch sử, thẻ, ghim, phân công, số chưa đọc, thời gian tin gần nhất và không phát thông báo. |

## 8. Change Log

| Version | Date | Description / Change | Reason |
|---------|------|----------------------|--------|
|         |      |                      |        |