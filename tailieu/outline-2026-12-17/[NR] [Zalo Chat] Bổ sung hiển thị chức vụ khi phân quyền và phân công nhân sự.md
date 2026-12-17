<!-- nguồn: https://docs.gopany.tech/doc/nr-zalo-chat-bo-sung-hien-thi-chuc-vu-khi-phan-quyen-va-phan-cong-nhan-su-IWFm2Aqk3B | id dd631c0a-170f-4080-a5ec-8f03726cd153 | updatedAt 2026-12-16T03:20:24.846Z | tải 2026-12-17 -->

| New request |     |     |     |
|-------------|-----|-----|-----|
| Component   | \[Zalo Chat\]<br>Bổ sung hiển thị chức vụ khi phân quyền và phân công nhân sự | ID  |     |
| Requested by |     | Date | 10/11/2026 |
| Priority    | Medium |     |     |
| Status      | Approved |     |     |
| Written by  | BA - Nguyễn Thị Phương Thảo |     |     |

## 1. Business Objective

Tại popup **Phân quyền nhân sự** và màn gán nhân sự trong hội thoại, user hiện nhận diện nhân sự theo tên. Khi danh sách có nhiều người hoặc có người trùng tên, user khó xác định đúng người cần chọn.

Bổ sung chức vụ dưới tên nhân sự tại các khu vực phân quyền tài khoản Zalo và phân công hội thoại để user dễ nhận diện và chọn đúng người.

## 2. Scope of Work

### 2.1. In Scope

* Bổ sung hiển thị chức vụ dưới tên nhân viên tại popup **Phân quyền nhân sự**, màn gán nhân sự trong từng hội thoại và tab **Phân công hội thoại** hàng loạt.

### 2.2. Out of Scope

* Không hỗ trợ tạo, chỉnh sửa chức vụ từ Zalo Chat.
* Không bổ sung hiển thị đơn vị trực thuộc và thông tin kiêm nhiệm.
* Không hỗ trợ tìm kiếm, lọc, sắp xếp nhân sự theo chức vụ, phòng ban, trạng thái nhân sự và loại nhân sự.

## 3. New Request

| ID  | Current Behavior | New Behavior | Reason |
|-----|------------------|--------------|--------|
| NR-01 | Các khu vực phân quyền, phân công trong Zalo Chat hiển thị tên nhân sự, chưa hiển thị chức vụ. | Bổ sung chức vụ ngay dưới tên nhân viên trong danh sách đã chọn và danh sách có thể chọn tại popup **Phân quyền nhân sự**, trong danh sách chọn và khu vực người đang phụ trách tại màn gán nhân sự, và trong danh sách **Nhân sự** tại tab **Phân công hội thoại** hàng loạt. | Giúp user nhận diện đúng người khi phân quyền tài khoản Zalo và phân công hội thoại. |

## 4. Hiển thị và cập nhật chức vụ

* Dùng **ID nhân viên** để xác định nhân viên và lấy chức vụ hiện tại của người đó trên Gopany. Áp dụng cả với nhân viên đã được phân quyền, phân công trước khi triển khai tính năng.
* Sau khi lưu thành công thay đổi chức vụ trên Gopany, chức vụ của nhân viên được cập nhật real time tại tất cả khu vực đang hiển thị nhân viên đó trong phạm vi yêu cầu.

## 5. Acceptance Criteria

| ID  | Scenarios | Given | When | Then |
|-----|-----------|-------|------|------|
| AC-01 | Hiển thị chức vụ khi phân quyền tài khoản Zalo | Tài khoản Zalo có nhân viên đã được phân quyền trước khi triển khai tính năng và nhân viên chưa được phân quyền có thể chọn. | User mở popup **Phân quyền nhân sự** tại tab **Liên kết tài khoản**. | Cả hai danh sách đều hiển thị chức vụ hiện tại của từng người ngay dưới tên nhân viên. |
| AC-02 | Hiển thị chức vụ khi gán nhân sự trong hội thoại | Hội thoại có nhân viên được phân công từ trước và có thêm nhân viên đủ điều kiện để gán. | User mở màn gán nhân sự trong hội thoại. | Danh sách chọn và khu vực người đang phụ trách đều hiển thị chức vụ hiện tại dưới tên nhân viên. |
| AC-03 | Hiển thị chức vụ khi phân công hàng loạt | Các hội thoại có nhân viên đang phụ trách và có thêm nhân viên đủ điều kiện để gán. | User chọn các hội thoại tại tab **Phân công hội thoại** hàng loạt. | Danh sách **Nhân sự** hiển thị chức vụ hiện tại dưới tên nhân viên, kể cả các mục có badge số hội thoại đang phụ trách. |
| AC-04 | Cập nhật chức vụ real time | Cùng một nhân viên đang hiển thị tại popup **Phân quyền nhân sự**, màn gán nhân sự trong từng hội thoại và tab **Phân công hội thoại** hàng loạt đang mở. | User đổi chức vụ của nhân viên trên Gopany và lưu thành công. | Cả ba khu vực cập nhật chức vụ mới của nhân viên ngay trên màn đang mở. User không cần tải lại trang hay mở lại popup. |

## 6. Change Log

| Version | Date | Description / Change | Reason |
|---------|------|----------------------|--------|
|         |      |                      |        |