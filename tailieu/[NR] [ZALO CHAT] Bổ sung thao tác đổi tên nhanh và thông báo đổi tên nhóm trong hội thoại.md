&nbsp;

| New request |  |  |  |
| :---- | :---- | :---- | :---- |
| Component | \[Zalo Chat\]<br>Bổ sung thao tác đổi tên nhanh và thông báo đổi tên nhóm trong hội thoại | ID | — |
| Requested by | — | Date | 15/10/2026 |
| Priority | Medium |  |  |
| Status | Approved |  |  |
| User Interface | — |  |  |
| Written by | BA \- Nguyễn Thị Phương Thảo | Supervised by | — |

&nbsp;

# 1\. *Business Objective*

Tại Zalo Chat, hệ thống hiện hỗ trợ đặt, đổi và gỡ tên gợi nhớ của khách hàng, cùng thao tác đổi tên nhóm tại sidebar Thông tin hội thoại. Bổ sung icon chỉnh sửa tại đầu hội thoại để user thao tác nhanh trong lúc chat. Đồng thời, bổ sung thông báo trong đoạn chat khi đổi tên nhóm thành công, giúp user theo dõi các lần thay đổi tên nhóm.

# 2\. *Expectation*

| Mục tiêu | Nội dung |
| :---- | :---- |
| Đổi tên nhanh tại đầu hội thoại | Hover vào khu vực đầu hội thoại để hiển thị icon chỉnh sửa cạnh tên. Click icon để mở popup Đặt tên gợi nhớ trong hội thoại cá nhân, popup Đổi tên nhóm trong hội thoại nhóm. |
| Theo dõi việc đổi tên nhóm | Khi đổi tên nhóm thành công, hiển thị thông báo trong đoạn chat với tên nhóm mới. Thông báo chỉ cung cấp thông tin, không có tương tác. |

&nbsp;

# 3\. *Scope of Work*

## 3.1. In Scope

Áp dụng cho hội thoại cá nhân và hội thoại nhóm trong Zalo Chat trên giao diện web desktop.

- Bổ sung icon chỉnh sửa cạnh tên tại đầu hội thoại. Hover vào khu vực đầu hội thoại để hiển thị icon, click icon để mở popup tương ứng với loại hội thoại.  
- Hội thoại cá nhân sử dụng popup Đặt tên gợi nhớ hiện có. Hội thoại nhóm sử dụng popup Đổi tên nhóm.  
- Giữ nguyên thao tác tại sidebar Thông tin hội thoại. Thao tác tại đầu hội thoại và sidebar cùng sử dụng dữ liệu của đúng liên hệ, nhóm đang mở.  
- **Giữ nguyên toàn bộ logic đặt, đổi, gỡ tên gợi nhớ và đổi tên nhóm hiện tại**, bao gồm giới hạn ký tự, chuẩn hóa dữ liệu nhập, quyền thao tác, điều kiện kết nối, validation, xác nhận, hủy, xử lý lỗi, đồng bộ và cập nhật tên hiển thị. Hội thoại cá nhân áp dụng quyền đặt tên gợi nhớ theo logic hiện tại. Hội thoại nhóm áp dụng quyền đổi tên nhóm theo logic hiện tại.  
- Bổ sung thông báo trong đoạn chat khi đổi tên nhóm thành công từ đầu hội thoại và sidebar. Giữ nguyên toast message hiện tại.

## 3.2. Out of Scope

- Không hỗ trợ hiển thị thông báo trong đoạn chat khi đặt, đổi và gỡ tên gợi nhớ cá nhân.  
- Không hỗ trợ bổ sung thao tác đặt tên gợi nhớ từ Danh bạ.  
- Không hỗ trợ chỉnh sửa trường Họ và tên trong Hồ sơ khách hàng trong phạm vi yêu cầu này.

# 4\. *New Request*

| ID | Current Behavior | New Behavior | Reason |
| :---- | :---- | :---- | :---- |
| NR-01 | User muốn đặt, đổi tên gợi nhớ của khách hàng và đổi tên nhóm phải mở sidebar Thông tin hội thoại để thực hiện. | Bổ sung icon chỉnh sửa cạnh tên tại đầu hội thoại cá nhân và hội thoại nhóm, cho phép user đổi tên nhanh trong lúc chat. Với user có quyền thao tác tương ứng, hover vào khu vực đầu hội thoại để hiển thị icon. Tooltip là **Đặt tên gợi nhớ** đối với hội thoại cá nhân và **Đổi tên nhóm** đối với hội thoại nhóm. Icon tiếp tục hiển thị khi con trỏ ở trong khu vực này, bao gồm trên icon. Rời khỏi khu vực thì ẩn icon.<br><br>Click icon trong hội thoại cá nhân để mở popup Đặt tên gợi nhớ hiện có của đúng khách hàng. Click icon trong hội thoại nhóm để mở popup Đổi tên nhóm của đúng nhóm đang mở. Thao tác được cả khi sidebar đang đóng và khi sidebar đang mở, giữ nguyên trạng thái sidebar. | Giúp user đặt, đổi tên gợi nhớ và đổi tên nhóm nhanh trong lúc chat. |
| NR-02 | Khi đổi tên nhóm thành công, hệ thống chỉ hiển thị toast message, chưa hiển thị thông báo trong đoạn chat. | Khi đổi tên nhóm thành công từ đầu hội thoại và sidebar, hiển thị một thông báo hệ thống trong đoạn chat tại thời điểm đổi tên thành công. Giữ nguyên toast message hiện tại.<br><br>Thông báo được căn giữa đoạn chat, gồm icon bút minh họa và nội dung **Tên nhóm đã đổi thành "{Tên nhóm mới}"**. Phần tên nhóm mới hiển thị in đậm.<br><br>Thông báo chỉ cung cấp thông tin, không có tương tác. Click vào icon bút và nội dung thông báo không mở popup, không thực hiện thao tác chỉnh sửa.<br><br>Mỗi lần đổi tên thành công hiển thị một thông báo. Đổi tên thất bại không tạo thông báo. Khi nhóm tiếp tục được đổi tên, các thông báo trước đó giữ nguyên nội dung tên nhóm của từng lần thay đổi. | Giúp user nhận biết và theo dõi các lần thay đổi tên nhóm ngay trong hội thoại. |

&nbsp;

# 5\. *Acceptance Criteria*

*Note: Các AC tập trung vào vị trí thao tác mới và thông báo đổi tên nhóm trong đoạn chat. Toàn bộ logic xử lý đặt, đổi, gỡ tên gợi nhớ và đổi tên nhóm giữ nguyên theo hệ thống hiện tại.*

| ID | Scenarios | Given | When | Then |
| :---- | :---- | :---- | :---- | :---- |
| AC-01 | Hiển thị icon và mở popup tại đầu hội thoại | User đang mở hội thoại, có quyền thao tác tương ứng với loại hội thoại theo logic hiện tại. Tài khoản Zalo đáp ứng điều kiện thao tác hiện tại. | \[1\] User hover vào khu vực đầu hội thoại.<br><br>\[2\] User di chuyển con trỏ ra khỏi khu vực đầu hội thoại.<br><br>\[3\] User hover lại và click icon chỉnh sửa cạnh tên. | \[1\] Hiển thị icon chỉnh sửa cạnh tên. Icon tiếp tục hiển thị khi con trỏ di chuyển đến icon. Tooltip là Đặt tên gợi nhớ đối với hội thoại cá nhân và Đổi tên nhóm đối với hội thoại nhóm.<br><br>\[2\] Icon được ẩn.<br><br>\[3\] Hội thoại cá nhân mở popup Đặt tên gợi nhớ của đúng khách hàng. Hội thoại nhóm mở popup Đổi tên nhóm của đúng nhóm đang mở. |
| AC-02 | Đặt và đổi tên gợi nhớ từ icon tại đầu hội thoại | User có quyền đặt tên gợi nhớ theo logic hiện tại, đang mở một hội thoại cá nhân. Tài khoản Zalo đáp ứng điều kiện thao tác hiện tại.<br><br>\[1\] Khách hàng chưa có tên gợi nhớ.<br><br>\[2\] Khách hàng đã có tên gợi nhớ. | User mở popup từ icon chỉnh sửa tại đầu hội thoại, nhập tên hợp lệ và Xác nhận thành công. | \[1\] Hệ thống đặt tên gợi nhớ cho khách hàng.<br><br>\[2\] Hệ thống thay tên gợi nhớ cũ bằng tên mới.<br><br>Tên tại đầu hội thoại, sidebar và các vị trí hiển thị liên quan được cập nhật theo logic hiện tại, trong phạm vi tài khoản Zalo và liên hệ đang thao tác. |
| AC-03 | Gỡ tên gợi nhớ từ icon tại đầu hội thoại cá nhân | Khách hàng đã có tên gợi nhớ. User đã mở popup Đặt tên gợi nhớ từ icon tại đầu hội thoại cá nhân. | User xóa hết nội dung ô nhập và click button Xác nhận/ ấn Enter. | Hệ thống gỡ tên gợi nhớ. Đầu hội thoại, sidebar và các vị trí hiển thị liên quan trở về tên Zalo hiện tại của khách hàng theo logic hiện có. Không tạo thông báo trong đoạn chat. |
| AC-04 | Hiển thị icon theo quyền hiện có | User đang mở hội thoại. Hội thoại cá nhân áp dụng quyền đặt tên gợi nhớ theo logic hiện tại. Hội thoại nhóm áp dụng quyền đổi tên nhóm theo logic hiện tại.<br><br>\[1\] User có quyền thực hiện chức năng tương ứng.<br><br>\[2\] User không có quyền thực hiện chức năng tương ứng. | User hover vào khu vực đầu hội thoại. | \[1\] Hiển thị icon chỉnh sửa cạnh tên.<br><br>\[2\] Không hiển thị icon chỉnh sửa. |
| AC-05 | Đổi tên nhóm từ icon tại đầu hội thoại | User đang mở một hội thoại nhóm, có quyền đổi tên nhóm theo logic hiện tại. Tài khoản Zalo đáp ứng điều kiện thao tác hiện tại. | User mở popup Đổi tên nhóm từ icon chỉnh sửa tại đầu hội thoại, nhập tên hợp lệ và xác nhận đổi tên thành công. | Hệ thống đổi tên của đúng nhóm đang mở. Tên tại đầu hội thoại, sidebar, danh sách hội thoại và các vị trí liên quan cập nhật theo logic đổi tên nhóm hiện tại. |
| AC-06 | Thông báo kết quả đổi tên nhóm trong đoạn chat | User đang thực hiện đổi tên nhóm. Thao tác được kiểm tra tại cả hai vị trí: đầu hội thoại và sidebar. | \[1\] Đổi tên nhóm thành công.<br><br>\[2\] Đổi tên nhóm thất bại. | \[1\] Giữ toast message hiện tại và hiển thị một thông báo hệ thống trong đoạn chat tại thời điểm đổi tên thành công. Thông báo căn giữa, gồm icon bút và nội dung Tên nhóm đã đổi thành "{Tên nhóm mới}". Tên nhóm mới hiển thị in đậm, khớp với tên vừa đổi thành công.<br><br>\[2\] Không tạo thông báo đổi tên nhóm trong đoạn chat. Xử lý lỗi giữ nguyên theo logic hiện tại. |
| AC-07 | Thông báo không có tương tác | Đoạn chat có thông báo đổi tên nhóm. | User click vào icon bút và nội dung thông báo. | Không mở popup, không thực hiện thao tác chỉnh sửa. Icon bút và nội dung chỉ dùng để hiển thị thông tin. |
| AC-08 | Giữ nội dung các lần đổi tên trước | Nhóm đã đổi tên thành A thành công. Đoạn chat đã có thông báo tương ứng. | User tiếp tục đổi tên nhóm thành B thành công. | Bổ sung một thông báo mới với tên B tại thời điểm đổi tên thành công. Thông báo trước đó giữ nguyên tên A. |

&nbsp;

# 6\. *Data Migration*

Tiếp tục sử dụng dữ liệu tên Zalo, tên gợi nhớ và tên nhóm hiện có. Thao tác tại đầu hội thoại sử dụng đúng dữ liệu đang được dùng tại sidebar. Thông báo trong đoạn chat được bổ sung cho các lần đổi tên nhóm thành công từ khi triển khai tính năng.

# 7\. *Change Log*

| Version | Date | Description / Change | Reason |
| :---- | :---- | :---- | :---- |
|  |  |  |  |

&nbsp;
