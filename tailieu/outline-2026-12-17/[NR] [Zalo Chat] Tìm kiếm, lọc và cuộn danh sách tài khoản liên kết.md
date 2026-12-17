<!-- nguồn: https://docs.gopany.tech/doc/nr-zalo-chat-tim-kiem-loc-va-cuon-danh-sach-tai-khoan-lien-ket-VhDtqtHc8F | id c1fd5144-5f8f-4e7a-b7cb-d26191821bc2 | updatedAt 2026-12-14T08:17:58.161Z | tải 2026-12-17 -->

| Request |     |     |     |
|:--------|:----|:----|:----|
| Feature | \[Zalo Chat\]<br>Tìm kiếm, lọc và cuộn danh sách tài khoản liên kết | ID  | ZC-020 |
| Requested by | Mingi- Khách hàng | Date | 14/11/2026 |
| Priority | Low |     |     |
| Status  | Approved |     |     |
| Written by | BA - Nguyễn Thị Phương Thảo |     |     |

## 1. Business Objective

Tại **Chăm sóc khách hàng → Thiết lập hội thoại → Liên kết tài khoản**, danh sách tài khoản Zalo đang phân trang và chưa có thanh tìm kiếm hay bộ lọc trạng thái. User phải duyệt qua các trang để tìm tài khoản cần thao tác hay rà soát tài khoản ngắt kết nối. Khi cuộn trang để xem danh sách, các thao tác ở đầu khu vực có thể ra khỏi vùng nhìn thấy.

Bổ sung thanh tìm kiếm tài khoản Zalo theo tên và số điện thoại, bộ lọc trạng thái kết nối và vùng cuộn riêng cho danh sách. User có thể tìm tài khoản cần thao tác và rà soát các tài khoản ngắt kết nối ngay tại màn **Liên kết tài khoản**.

## 2. Expectation

| Mục tiêu | Nội dung |
|:---------|:---------|
| Tìm tài khoản Zalo | Hiển thị kết quả tìm kiếm trong vùng danh sách theo tên tài khoản và số điện thoại. |
| Xem tài khoản theo trạng thái kết nối | Hiển thị tài khoản theo kết quả lọc trạng thái. Khi có từ khóa tìm kiếm, kết quả gồm các tài khoản thỏa mãn đồng thời điều kiện tìm kiếm và điều kiện lọc. |
| Duyệt danh sách và tiếp tục thao tác | User cuộn vùng thẻ để xem các tài khoản còn lại. Tiêu đề **Danh sách tài khoản**, ô tìm kiếm, bộ lọc trạng thái và nút **Thêm liên kết** luôn hiển thị khi cuộn danh sách. |

## 3. Scope of Work

### 3.1. In Scope

* Bổ sung tìm kiếm tài khoản Zalo theo tên và số điện thoại.
* Bổ sung lọc tài khoản theo trạng thái kết nối và áp dụng đồng thời với điều kiện tìm kiếm.
* Hiển thị thanh cuộn dọc trong vùng thẻ để user xem các tài khoản ngoài vùng hiển thị.
* Hiển thị kết quả tìm kiếm, kết quả lọc và thông báo trong vùng danh sách.

### 3.2. Out of Scope

* Không hỗ trợ tra cứu tài khoản Zalo ngoài danh sách tài khoản liên kết.
* Không bổ sung tùy chọn sắp xếp danh sách.
* Không bổ sung quyền và thao tác quản lý tài khoản tại màn **Liên kết tài khoản**. Các thao tác **Thêm liên kết**, **Chọn nhân viên**, **Kết nối lại**, **Ngắt kết nối** và **Xóa liên kết** áp dụng theo logic hiện tại.

## 4. Request

| ID  | Current Behavior | New Behavior | Reason |
|:----|:-----------------|:-------------|:-------|
| NR-01 | N/A              | Bổ sung thanh tìm kiếm với placeholder **Tìm kiếm tài khoản** trên hàng **Danh sách tài khoản**, bên trái dropdown trạng thái. Thanh tìm kiếm hỗ trợ nhập tên tài khoản và số điện thoại. Kết quả hiển thị real time trong vùng danh sách bên dưới theo nội dung user nhập. | Giúp user tìm nhanh tài khoản cần thao tác. |
| NR-02 | N/A              | Bổ sung dropdown trạng thái giữa thanh tìm kiếm và nút **Thêm liên kết**. Dropdown gồm các lựa chọn sau.<br><br>•**Tất cả**(mặc định)<br>•**Đang hoạt động**<br>•**Ngắt kết nối**<br><br>Danh sách cập nhật theo trạng thái được chọn và từ khóa hiện tại. | Giúp user rà soát tài khoản theo trạng thái kết nối. |
| CR-01 | Danh sách tài khoản sử dụng phân trang. | Thay phân trang bằng cuộn dọc riêng trong vùng danh sách tài khoản. Thao tác cuộn trong vùng danh sách chỉ di chuyển các thẻ tài khoản và giữ nguyên vị trí cuộn của trang. Vùng danh sách hiển thị tối đa 2 hàng thẻ. Thanh cuộn dọc xuất hiện khi nội dung vượt chiều cao của vùng. Tiêu đề **Danh sách tài khoản**, ô tìm kiếm, bộ lọc trạng thái và nút **Thêm liên kết** luôn hiển thị khi cuộn danh sách. | Giúp user duyệt danh sách liên tục và sử dụng các thao tác phía trên khi đang cuộn. |

## 5. Business Rules

| ID  | Nội dung | Business Rule |
|:----|:---------|:--------------|
| BR-01 | Phạm vi tìm kiếm và lọc | Tìm kiếm và lọc trên toàn bộ tài khoản Zalo user có quyền xem tại tab **Liên kết tài khoản**. Kết quả giữ thứ tự hiện tại của danh sách. |
| BR-02 | Tìm kiếm theo tên tài khoản | Kết quả hiển thị real time từ 2 ký tự trở lên sau khi bỏ khoảng trắng đầu và cuối từ khóa. Từ khóa khớp với một phần liên tiếp trong tên tài khoản đã lưu. Tên tài khoản vẫn khớp khi user nhập thừa khoảng trắng giữa các từ. Hệ thống không phân biệt chữ hoa, chữ thường và dấu tiếng Việt. |
| BR-03 | Tìm kiếm theo số điện thoại | Hệ thống bỏ khoảng trắng đầu và cuối từ khóa. Kết quả hiển thị real time từ 2 chữ số trở lên. Hệ thống tìm theo dãy chữ số liên tiếp từ đầu số điện thoại ở định dạng nội địa. Nhập có số `0` đầu và nhập bỏ số `0` đầu cho cùng kết quả. Số lưu dạng `+84` được đối chiếu theo đầu `0` tương ứng. Từ khóa có khoảng trắng giữa các chữ số không khớp theo số điện thoại. |
| BR-04 | Điều kiện lọc trạng thái | **Tất cả** gồm mọi trạng thái. **Đang hoạt động** và **Ngắt kết nối** chỉ gồm tài khoản có trạng thái tương ứng. Thanh tìm kiếm trống sau khi trim thì danh sách chỉ áp dụng bộ lọc trạng thái. Khi tìm kiếm kết hợp lọc, tài khoản phải khớp từ khóa theo ít nhất một trong hai trường tên tài khoản và số điện thoại, đồng thời thỏa mãn điều kiện trạng thái. |
| BR-05 | Điều kiện cuộn danh sách | Vùng thẻ hiển thị tối đa 2 hàng và co theo chiều cao khả dụng. Thanh cuộn dọc chỉ xuất hiện khi nội dung vượt chiều cao thực tế của vùng danh sách. Thay đổi từ khóa hay trạng thái lọc đưa danh sách về đầu và cập nhật thanh cuộn theo số thẻ đang hiển thị. |
| BR-06 | Cập nhật danh sách sau thao tác | Khi danh sách cập nhật sau thao tác trên tài khoản, giữ từ khóa và trạng thái lọc. Áp dụng các điều kiện đang chọn trên dữ liệu tài khoản mới nhất trong phạm vi quyền xem của user. |
| BR-07 | Giá trị mặc định khi mở lại tab | Khi user mở lại tab **Liên kết tài khoản** sau khi rời tab, hiển thị giá trị mặc định. Thanh tìm kiếm trống, dropdown chọn **Tất cả** và vùng danh sách trở về vị trí cuộn mặc định. |

## 6. Notification

*Note: Thông báo hiển thị trong vùng danh sách. Trường hợp từ khóa còn 1 ký tự ưu tiên hiển thị hướng dẫn nhập.*

| ID  | Trường hợp | Nội dung hiển thị |
|:----|:-----------|:------------------|
| NOTI-01 | Từ khóa còn 1 ký tự sau khi trim khoảng trắng đầu và cuối. | **Nhập từ 2 ký tự để tìm kiếm** |
| NOTI-02 | Danh sách tài khoản trống. | **Không có tài khoản hợp lệ** |
| NOTI-03 | Tìm kiếm không có kết quả. | **Không có tài khoản hợp lệ** |
| NOTI-04 | Lọc trạng thái không có kết quả. | **Không có tài khoản hợp lệ** |
| NOTI-05 | Tìm kiếm kết hợp lọc trạng thái và không có tài khoản thỏa mãn đồng thời hai điều kiện. | **Không có tài khoản hợp lệ** |

## 7. Acceptance Criteria

| ID  | Scenarios | Given | When | Then |
|:----|:----------|:------|:-----|:-----|
| AC-01 | Mở danh sách và kiểm tra vị trí thao tác | User có quyền xem danh sách tài khoản. | Mở tab **Liên kết tài khoản**. | Tiêu đề **Danh sách tài khoản** và nút **Thêm liên kết** hiển thị. Thanh **Tìm kiếm tài khoản** đang trống và dropdown chọn **Tất cả**. Tài khoản hiển thị trong vùng thẻ bên dưới. |
| AC-02 | Tìm kiếm theo tên tài khoản | Tài khoản A có tên mẫu nhiều từ, có dấu tiếng Việt và nằm ngoài vùng đang nhìn thấy. User có quyền xem tài khoản A. | \[1\]Nhập một phần tên bằng chữ hoa không dấu, kèm khoảng trắng đầu và cuối.<br><br>\[2\] Nhập lại cùng từ khóa với nhiều khoảng trắng liên tiếp giữa hai từ. | \[1\]Thẻ A hiển thị real time trong vùng kết quả.<br><br>\[2\] Thẻ A vẫn hiển thị trong kết quả. |
| AC-03 | Tìm kiếm theo số điện thoại | Tài khoản A lưu số `+84912345678`. Tên tài khoản không chứa các từ khóa kiểm thử. | \[1\] Nhập  `0912345678`.<br><br>\[2\] Nhập `0912`.<br><br>\[3\] Nhập `912345678`.<br><br>\[4\] Nhập `0912 345678`. | \[1\], \[2\], \[3\]Thẻ A hiển thị trong kết quả.<br><br>\[4\] Thẻ A không hiển thị trong kết quả. |
| AC-04 | Lọc theo trạng thái kết nối | Thanh tìm kiếm trống. Tài khoản A **Đang hoạt động**, tài khoản B **Ngắt kết nối**. | \[1\] Chọn **Tất cả**.<br><br>\[2\] Chọn **Đang hoạt động**.<br><br>\[3\] Chọn **Ngắt kết nối**. | \[1\]Hiển thị A và B.<br><br>\[2\]Chỉ hiển thị A.<br><br>\[3\] Chỉ hiển thị B. |
| AC-05 | Tìm kiếm kết hợp lọc | A đang hoạt động và B ngắt kết nối, cả hai có tên chứa `Ban Hang`. C ngắt kết nối, có tên và số điện thoại không khớp `Ban Hang`. | \[1\] Nhập `ban hang` và chọn **Ngắt kết nối**.<br><br>\[2\] Chuyển sang **Tất cả**, giữ từ khóa.<br><br>\[3\] Chuyển lại **Ngắt kết nối** và xóa từ khóa. | \[1\]Chỉ hiện B.<br><br>\[2\]Hiện A và B.<br><br>\[3\] Hiện B và C. |
| AC-06 | Hiển thị thông báo trong vùng danh sách | User đang ở tab **Liên kết tài khoản**. | \[1\]Nhập từ khóa còn 1 ký tự sau khi bỏ khoảng trắng đầu và cuối.<br><br>\[2\]Áp dụng điều kiện tìm kiếm và lọc không có tài khoản khớp.<br><br>\[3\] Mở tab khi chưa có tài khoản trong phạm vi quyền xem. | \[1\] Hiện **Nhập từ 2 ký tự để tìm kiếm**.<br><br>\[2\], \[3\] Hiện **Không có tài khoản hợp lệ**. Các thành phần trên hàng **Danh sách tài khoản** vẫn hiển thị. |
| AC-07 | Cuộn theo chiều cao vùng danh sách | Lưới có 5 cột và màn hình đủ chỗ cho 2 hàng thẻ. | \[1\]Xem danh sách có 10 tài khoản.<br><br>\[2\]Xem danh sách có 11 tài khoản và cuộn xuống.<br><br>\[3\] Giảm chiều cao cửa sổ để vùng danh sách còn dưới 2 hàng thẻ. | \[1\]Hai hàng vừa vùng hiển thị, không có thanh cuộn dọc.<br><br>\[2\] Có thanh cuộn dọc để xem thẻ hàng tiếp theo. Vị trí cuộn của trang giữ nguyên. Tiêu đề **Danh sách tài khoản**, ô tìm kiếm, bộ lọc trạng thái và nút **Thêm liên kết**luôn hiển thị khi cuộn danh sách. Danh sách không hiển thị điều khiển phân trang.<br><br>\[3\] Vùng danh sách co theo chiều cao khả dụng và cuộn khi nội dung vượt vùng đó. |
| AC-08 | Đổi điều kiện khi đã cuộn | User đang cuộn trong danh sách dài. | Đổi từ khóa hay giá trị dropdown để kết quả chỉ còn một thẻ vừa vùng hiển thị. | Danh sách về đầu, hiển thị thẻ khớp và ẩn thanh cuộn. |
| AC-09 | Cập nhật kết quả sau khi đổi trạng thái | User đã nhập từ khóa và đang lọc **Ngắt kết nối**. Tài khoản A là kết quả duy nhất. | Kết nối lại A thành công và hệ thống cập nhật A sang **Đang hoạt động**. | Thanh tìm kiếm và dropdown giữ giá trị đang chọn. A rời khỏi kết quả và vùng danh sách hiển thị **Không có tài khoản hợp lệ**. |
| AC-10 | Cập nhật danh sách sau thao tác trên thẻ | User đang áp dụng điều kiện tìm kiếm, lọc tài khoản. | \[1\]Thêm liên kết thành công.<br><br>\[2\] Lưu thay đổi tại **Chọn nhân viên**.<br><br>\[3\] Xóa liên kết thành công. | Từ khóa và trạng thái lọc được giữ. \[1\] Thẻ mới xuất hiện nếu thuộc quyền xem và khớp điều kiện hiện tại. \[2\] Thẻ hiển thị theo dữ liệu mới nếu vẫn thuộc quyền xem và khớp điều kiện. \[3\] Thẻ đã xóa rời danh sách. |
| AC-11 | Trở về mặc định khi mở lại tab | User đã nhập từ khóa, chọn trạng thái khác **Tất cả** và cuộn danh sách. | Rời tab **Liên kết tài khoản** rồi mở lại. | Thanh tìm kiếm trống, dropdown chọn **Tất cả** và vùng danh sách trở về vị trí cuộn mặc định. |

## 8. Change Log

| Version | Date | Written by | Change Description |
|:--------|:-----|:-----------|:-------------------|
|         |      |            |                    |