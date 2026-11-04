## 1. Background

Tài khoản đăng ký bằng Google có thể chưa có mật khẩu. Khi thực hiện đổi số điện thoại ở bước cần xác nhận bằng mật khẩu, người dùng chưa có mật khẩu sẽ không thể tiếp tục.

Cần hiển thị chức năng **Tạo mật khẩu** thay cho **Đổi mật khẩu** đối với tài khoản Google chưa có mật khẩu. Từ thông báo trong luồng đổi số điện thoại, người dùng có thể điều hướng trực tiếp đến chức năng Tạo mật khẩu.

## 2. User Story

**Là** người dùng có tài khoản Google chưa có mật khẩu,\n**Tôi muốn** có chức năng Tạo mật khẩu và có thể truy cập trực tiếp từ thông báo khi đổi số điện thoại cần mật khẩu,\n**Để** tạo mật khẩu và tiếp tục xác nhận đổi số điện thoại.

## 3. Scope

**In Scope**

* Với tài khoản Google chưa có mật khẩu: đổi chức năng và tiêu đề màn hình từ **Đổi mật khẩu** thành **Tạo mật khẩu**; nút thực hiện là **Tạo mật khẩu**.
* Màn Tạo mật khẩu chỉ có **Mật khẩu mới** và **Xác nhận mật khẩu mới**; không hiển thị hoặc yêu cầu Mật khẩu hiện tại.
* Khi đổi số điện thoại cần xác nhận bằng mật khẩu mà tài khoản chưa có mật khẩu: hiển thị thông báo với hai nút **Hủy / Tạo mật khẩu**.
* Cho phép điều hướng trực tiếp từ thông báo đến Tạo mật khẩu và tiếp tục đổi số điện thoại sau khi tạo thành công.
* Hỗ trợ truy cập trực tiếp chức năng Tạo mật khẩu từ phần tài khoản.
* Sau khi tạo thành công, hiển thị chức năng Đổi mật khẩu cho những lần truy cập tiếp theo.

**Out of Scope**

* Thay đổi chính sách mật khẩu, kiểm tra độ hợp lệ và xử lý lỗi hiện có ngoài những điều chỉnh nêu trên.
* Thay đổi luồng Quên mật khẩu.
* Thay đổi OTP hoặc các bước khác của luồng đổi số điện thoại.
* Thay đổi luồng Đổi mật khẩu đối với tài khoản đã có mật khẩu.

## 4. User flow

 ![](/api/attachments.redirect?id=b2476538-70ec-4894-af44-9a3cc4d89243 " =1024x1536")


## 5. Wireframe

 ![](/api/attachments.redirect?id=04e0459e-5330-4dd9-81ac-0489a76179e1 " =2048x321")

| Màn | Nội dung hiển thị và hành vi |
|-----|------------------------------|
| **00 — Tài khoản** | Kiểm tra trạng thái mật khẩu: chưa có → hiển thị **Tạo mật khẩu**; đã có → **Đổi mật khẩu**. Chọn Tạo mật khẩu mở trực tiếp màn 03. |
| **01 — Thông tin tài khoản** | Giữ điểm truy cập đổi số điện thoại hiện tại. Là màn quay về sau thông báo tạo mật khẩu thành công nếu người dùng đi từ luồng đổi số điện thoại. |
| **02 — Thông báo chưa có mật khẩu** | Tiêu đề **Bạn chưa có mật khẩu**; nội dung **Vui lòng tạo mật khẩu để tiếp tục đổi số điện thoại.**; nút **Hủy / Tạo mật khẩu**. Chọn Tạo mật khẩu → màn 03. |
| **03 — Tạo mật khẩu** | Tiêu đề **Tạo mật khẩu**; ô **Mật khẩu mới / Xác nhận mật khẩu mới**; nút **Hủy / Xác nhận**. Không hiển thị hoặc yêu cầu Mật khẩu hiện tại. |
| **03a — Trạng thái thành công của màn 03** | Hiển thị **Tạo mật khẩu thành công.** ngay trên màn 03 cho cả hai cách truy cập. Nếu đến từ đổi số điện thoại: sau thông báo mới về màn 01. Nếu truy cập trực tiếp: kết thúc luồng tạo mật khẩu trực tiếp. Đây là trạng thái của màn 03, không phải màn chức năng mới. |

## 6. Business Rules

| Mã  | Quy tắc |
|-----|---------|
| BR01 | Hiển thị Tạo mật khẩu hay Đổi mật khẩu dựa trên trạng thái mật khẩu thực tế của tài khoản. Tài khoản Google đã tạo mật khẩu vẫn sử dụng Đổi mật khẩu. |
| BR02 | Tài khoản Google chưa có mật khẩu được hiển thị Tạo mật khẩu tại mục chức năng và tiêu đề màn hình; nút thực hiện là **Xác nhận**; không phải nhập hoặc xác thực Mật khẩu hiện tại. |
| BR03 | Khi đổi số điện thoại cần mật khẩu, tài khoản chưa có mật khẩu phải được hướng dẫn tạo mật khẩu qua thông báo có nút điều hướng trực tiếp. Không áp dụng yêu cầu này cho thêm số điện thoại lần đầu không cần mật khẩu. |
| BR04 | Cùng một chức năng Tạo mật khẩu được sử dụng khi truy cập trực tiếp từ phần tài khoản hoặc điều hướng từ thông báo đổi số điện thoại. |
| BR05 | Sau khi tạo thành công, tài khoản chuyển sang trạng thái đã có mật khẩu; những lần truy cập tiếp theo hiển thị Đổi mật khẩu và yêu cầu mật khẩu hiện tại theo luồng hiện có. |
| BR06 | Sau khi tạo thành công, phải hiển thị thông báo ngay tại màn 03 cho cả hai cách truy cập. Chỉ với trường hợp đến từ đổi số điện thoại, sau thông báo mới điều hướng về màn 01 – Thông tin tài khoản. Truy cập trực tiếp kết thúc luồng tạo mật khẩu, không áp dụng điều hướng này. Tạo mật khẩu thành công chưa đồng nghĩa đã đổi số điện thoại thành công. |
| BR07 | Chính sách mật khẩu, kiểm tra các trường và xử lý lỗi giữ nguyên logic hiện có ngoài các điều chỉnh của US12. |
| BR08 | Sau khi tạo mật khẩu thành công có thể đăng nhập bằng email và mật khẩu |

## 7. Acceptance Criteria

| Mã  | Tình huống | Kết quả mong đợi |
|-----|------------|------------------|
| AC01 | Tài khoản Google chưa có mật khẩu mở phần tài khoản | Hiển thị mục **Tạo mật khẩu** thay cho **Đổi mật khẩu**. |
| AC02 | Tài khoản chưa có mật khẩu thực hiện đổi số điện thoại đến bước cần mật khẩu | Hiển thị tiêu đề **Bạn chưa có mật khẩu**, nội dung **Vui lòng tạo mật khẩu để tiếp tục đổi số điện thoại.** và hai nút **Hủy / Tạo mật khẩu**. |
| AC03 | Người dùng chọn Hủy tại thông báo | Đóng thông báo, ở lại màn trước đó; không tạo mật khẩu. |
| AC04 | Người dùng chọn Tạo mật khẩu tại thông báo hoặc chọn mục Tạo mật khẩu trong phần tài khoản | Mở trực tiếp màn **Tạo mật khẩu**, có Mật khẩu mới, Xác nhận mật khẩu mới và nút **Xác nhận**; không hiển thị hoặc yêu cầu Mật khẩu hiện tại. |
| AC05 | Người dùng gửi thông tin tạo mật khẩu | Kiểm tra dữ liệu theo chính sách hiện có; dữ liệu không hợp lệ thì hiển thị lỗi tương ứng và không ghi nhận tạo thành công. |
| AC06 | Tạo mật khẩu thành công | Hiển thị **Tạo mật khẩu thành công.** ngay tại **màn 03** cho cả hai cách truy cập. Nếu đến từ đổi số điện thoại: sau thông báo mới về **màn 01 – Thông tin tài khoản**. Nếu truy cập trực tiếp: kết thúc luồng tạo mật khẩu trực tiếp. Khi hiển thị lại phần tài khoản, mục chức năng là **Đổi mật khẩu**. |
| AC07 | Tài khoản đã có mật khẩu truy cập Đổi mật khẩu hoặc thực hiện đổi số điện thoại | Hiển thị **Đổi mật khẩu** và giữ nguyên các luồng hiện tại; không hiển thị thông báo yêu cầu tạo mật khẩu lần đầu. |
| AC08 | Tài khoản chưa có mật khẩu thêm số điện thoại lần đầu theo luồng không yêu cầu mật khẩu | Không bắt buộc tạo mật khẩu; tiếp tục luồng thêm số điện thoại và OTP hiện có. |
| AC09 | Tạo mật khẩu thành công từ luồng đổi số điện thoại | Người dùng thấy thông báo thành công tại màn 03 trước khi hệ thống chuyển về màn 01; không chuyển màn trước rồi mới hiển thị thông báo. |
| AC10 | Hiển thị lại phần tài khoản sau khi đã tạo mật khẩu | Hiển thị **Đổi mật khẩu** thay cho **Tạo mật khẩu**; áp dụng luồng đổi mật khẩu hiện có. |
| AC11 | Tại màn 03 khi chưa nhập đủ thông tin hai ô | Vô hiệu hóa nút xác nhận |
| AC12 | Mật khẩu không hợp lệ | Thông báo lỗi dưới ô nhập mật khẩu mới"Mật khẩu phải có 8-16 ký tự, bao gồm chữ hoa, chữ thường, số và ký tự đặc biệt." |
| AC13 | Mật khẩu không khớp | Thống báo lỗi dưới ô nhập nhập lại mật khẩu mới" Mật khẩu xác nhận không khớp." |

## 8. Open Questions

## 9. Lịch sử thay đổi

| Phiên bản | Ngày | Người cập nhật | Nội dung |
|-----------|------|----------------|----------|
|           |      |                |          |

##