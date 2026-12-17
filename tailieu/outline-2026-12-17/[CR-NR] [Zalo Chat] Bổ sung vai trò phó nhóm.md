<!-- nguồn: https://docs.gopany.tech/doc/crnr-zalo-chat-bo-sung-vai-tro-pho-nhom-dlOr6vfRQB | id 153c436f-f53c-4f16-96ab-8af3a9b1247a | updatedAt 2026-11-26T01:56:18.942Z | tải 2026-12-17 -->

| Request |     |     |     |
|:--------|:----|:----|:----|
| Component | \[Zalo Chat\]<br>Bổ sung vai trò phó nhóm | ID  | ZC-024 |
| Requested by | Mingi - Khách hàng | Date | 17/11/2026 |
| Priority | Medium |     |     |
| Status  | Approved |     |     |
| Written by | BA - Nguyễn Thị Phương Thảo | Supervised by | BA - Nguyễn Thị Phương Thảo |


## 1. Current Situation

Hiện tại, Zalo Chat đã đồng bộ vai trò phó nhóm từ Zalo và hiển thị nhãn Phó nhóm tại Sidebar Thành viên. Tuy nhiên, hệ thống chỉ xét quyền quản trị nhóm cho trưởng nhóm. Tài khoản Zalo đang liên kết là phó nhóm trên Zalo vẫn được xử lý như thành viên thường, nên user thao tác qua tài khoản đó không đổi được cài đặt nhóm, không duyệt được người xin vào nhóm, không đổi được tên nhóm và không xóa được thành viên tại Zalo Chat, dù tài khoản có các quyền này trên Zalo. Trưởng nhóm cũng phải mở ứng dụng Zalo để thêm, gỡ phó nhóm. Đoạn chat nhóm tại Zalo Chat chưa hiển thị thông báo khi vai trò phó nhóm, thành viên nhóm, hình thức tham gia nhóm thay đổi.

Tại Zalo Chat, bổ sung quyền quản trị cho phó nhóm và đồng bộ vai trò phó nhóm hai chiều với Zalo. Phó nhóm cùng trưởng nhóm quản trị nhóm ngay tại Zalo Chat. Trưởng nhóm thêm, gỡ phó nhóm tại Sidebar Thành viên mà không cần mở ứng dụng Zalo. Đoạn chat nhóm hiển thị thông báo khi các thay đổi này xảy ra.


## 2. Expectation

| Mục tiêu | Nội dung |
|:---------|:---------|
| Phó nhóm quản trị được nhóm | User thao tác qua tài khoản là phó nhóm thực hiện được các thao tác quản trị như trưởng nhóm, trừ giải tán nhóm, chuyển quyền trưởng nhóm, thêm/gỡ phó nhóm. |
| Thêm, gỡ phó nhóm tại Zalo Chat | Trưởng nhóm thêm, gỡ phó nhóm ngay tại Sidebar Thành viên. Kết quả được ghi lên Zalo. |
| Vai trò luôn khớp với Zalo | Vai trò phó nhóm tại Zalo Chat và Zalo luôn giống nhau. Thay đổi ở bên nào thì bên còn lại cập nhật theo. |
| Theo dõi thay đổi trong hội thoại | User thấy thông báo trong đoạn chat nhóm khi thành viên được thêm/gỡ vai trò phó nhóm, được thêm vào/bị xóa khỏi nhóm, khi hình thức tham gia nhóm thay đổi. |


## 3. Scope of Work

### 3.1. In Scope

Áp dụng cho hội thoại nhóm tại Zalo Chat, gồm cả cộng đồng Zalo đang hiển thị tại Zalo Chat, trong phạm vi hội thoại mà user có quyền truy cập.

* Bổ sung nhãn Phó nhóm tại popup Danh sách thành viên và danh sách chọn trưởng nhóm mới khi trưởng nhóm rời nhóm.
* Điều chỉnh icon Xóa tại dòng thành viên của Sidebar Thành viên thành icon ⋮ mở popover thao tác thành viên.
* Bổ sung thao tác Thêm phó nhóm, Gỡ vai trò phó nhóm tại popover thao tác thành viên.
* Điều chỉnh quyền quản trị nhóm cho phó nhóm tại popup Cài đặt nhóm, Sidebar Thông tin hội thoại, đầu hội thoại nhóm, popup Thông tin nhóm, popup Nhóm chung, Sidebar Nhóm chung và card bình chọn.
* Điều chỉnh nhãn mức quyền và nhãn toggle làm nổi tin nhắn tại popup Cài đặt nhóm.
* Điều chỉnh tab Nhóm của tôi tại popup Nhóm chung, Sidebar Nhóm chung.
* Điều chỉnh danh sách chọn trưởng nhóm mới khi trưởng nhóm rời nhóm.
* Bổ sung thông báo trong đoạn chat nhóm khi thêm/gỡ phó nhóm, thêm/xóa thành viên, đổi hình thức tham gia nhóm.
* Điều chỉnh đồng bộ vai trò phó nhóm thành hai chiều giữa Zalo Chat và Zalo.

*Note: Giữ nguyên logic nghiệp vụ hiện tại về phân quyền tài khoản/hội thoại, đồng bộ vai trò phó nhóm từ Zalo và nhãn vai trò tại Sidebar Thành viên, quyền Quản lý nhóm, thêm thành viên và link nhóm (G008 BR05, BR15, G033 BR04), đổi tên và avatar nhóm (G008 UC-04, BR05b), xóa thành viên (G008 UC-06, BR08), rời nhóm, chuyển quyền trưởng nhóm, giải tán nhóm (G008 UC-07, BR09, BR10, §10C), Cài đặt nhóm (G026), bình chọn (G025), quyền gửi tin trong nhóm (G003 BR21), xem lịch sử nhóm cho thành viên mới (CR Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới), popup Thông tin nhóm, popup Nhóm chung, Sidebar Nhóm chung (NR Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại), đổi tên nhóm tại đầu hội thoại (NR Bổ sung thao tác đổi tên nhanh và thông báo đổi tên nhóm trong hội thoại), xử lý khi tài khoản Zalo ngắt kết nối, ngoại trừ các thay đổi được mô tả trong tài liệu này.*

### 3.2. Out of Scope

* Không bổ sung thao tác Thêm phó nhóm, Gỡ vai trò phó nhóm, Xóa khỏi nhóm tại popup Danh sách thành viên của popup Thông tin nhóm.
* Không bổ sung thao tác Chuyển quyền trưởng nhóm vào popover thao tác thành viên tại Sidebar Thành viên.
* Không bổ sung cài đặt riêng của cộng đồng Zalo, gồm cài đặt Quyền xem danh sách thành viên.
* Không bổ sung tạo cộng đồng, nâng cấp nhóm lên cộng đồng tại Zalo Chat.
* Không bổ sung thao tác phó nhóm tự bỏ vai trò phó nhóm của tài khoản Zalo đang liên kết.
* Không bổ sung thông báo trong đoạn chat nhóm khi thành viên tham gia nhóm qua link/mã QR, rời nhóm, khi chuyển quyền trưởng nhóm.
* Không thay đổi thứ tự danh sách thành viên tại Sidebar Thành viên, popup Danh sách thành viên.
* Không thay đổi điều kiện quyền của Thêm thành viên, Link nhóm.


## 4. Change Details

| ID  | Current Behavior | New Behavior | Reason |
|:----|:-----------------|:-------------|:-------|
| CR-01 | Zalo Chat đã đồng bộ vai trò phó nhóm từ Zalo và hiển thị nhãn Phó nhóm tại Sidebar Thành viên. Hệ thống chỉ xét quyền quản trị cho trưởng nhóm, tài khoản là phó nhóm được xử lý như thành viên thường. Popup Danh sách thành viên, danh sách chọn trưởng nhóm mới chưa hiển thị nhãn Phó nhóm. | • Hệ thống xét quyền quản trị theo vai trò phó nhóm đã đồng bộ, theo Bảng quyền theo vai trò nhóm.<br>• Hiển thị nhãn Phó nhóm tại popup Danh sách thành viên, danh sách chọn trưởng nhóm mới.<br>• Vai trò phó nhóm đồng bộ hai chiều. Thêm/gỡ tại Zalo Chat được ghi lên Zalo. Thay đổi trên ứng dụng Zalo được cập nhật về Zalo Chat mà user không cần tải lại trang. | Tài khoản là phó nhóm trên Zalo có đúng quyền tại Zalo Chat. |
| CR-02 | Các thao tác quản trị nhóm chỉ dành cho tài khoản là trưởng nhóm. | • Phó nhóm thực hiện được các thao tác quản trị như trưởng nhóm theo Bảng quyền theo vai trò nhóm, trừ giải tán nhóm, chuyển quyền trưởng nhóm, thêm/gỡ phó nhóm.<br>• Điều kiện quyền Gopany đi kèm từng thao tác giữ nguyên.<br>• Trưởng nhóm/phó nhóm thêm thành viên thì thành viên vào nhóm ngay, không qua duyệt. Bước duyệt chỉ áp dụng cho người tham gia qua link/mã QR. | Phó nhóm quản trị được nhóm ngay tại Zalo Chat như trên Zalo. |
| CR-03 | Popup Cài đặt nhóm có toggle "Làm nổi tin nhắn trưởng nhóm". Các quyền của thành viên có 2 mức "Tất cả mọi người" / "Chỉ trưởng nhóm". Chỉ trưởng nhóm chỉnh được, người khác xem các điều khiển ở trạng thái disable kèm note cuối popup. | • Toggle đổi thành "Làm nổi tin nhắn trưởng và phó nhóm". Khi bật, tin của trưởng nhóm và phó nhóm hiển thị nổi bật.<br>• Mức quyền "Chỉ trưởng nhóm" đổi thành "Chỉ trưởng và phó nhóm". Vẫn chỉ có 2 mức.<br>• Quyền sửa thông tin nhóm khóa ở mức "Chỉ trưởng và phó nhóm".<br>• Trưởng nhóm và phó nhóm chỉnh được toàn bộ điều khiển. Note cuối popup đổi "trưởng nhóm" thành "trưởng và phó nhóm". | Cài đặt nhóm khớp với vai trò thực tế trên Zalo. |
| CR-04 | Tab Nhóm của tôi, xóa người được xem khỏi nhóm chung, icon đổi tên nhóm, mục Quản lý nhóm tại popup Thông tin nhóm chỉ xét vai trò trưởng nhóm. | • Tab Nhóm của tôi gồm nhóm mà tài khoản là trưởng nhóm/phó nhóm.<br>• Tài khoản là phó nhóm xóa được người được xem là thành viên thường khỏi nhóm chung.<br>• Icon đổi tên nhóm, điều khiển trong Cài đặt nhóm hiển thị, enable cho phó nhóm theo Bảng điều kiện thao tác. | Các màn mới tại popup Thông tin nhóm, Nhóm chung dùng cùng quyền với phó nhóm. |
| CR-05 | Khi trưởng nhóm rời nhóm, danh sách chọn trưởng nhóm mới hiển thị các thành viên còn lại, không phân biệt vai trò. | • Phó nhóm xếp lên đầu danh sách, kèm nhãn Phó nhóm. Vẫn chọn được thành viên khác.<br>• Phó nhóm tự rời nhóm theo luồng của thành viên thường, không chọn người thay. | Trưởng nhóm chọn nhanh người kế nhiệm đang quản trị nhóm. |
| CR-06 | Sidebar Thành viên hiển thị nhãn "Trưởng nhóm" / "Thành viên" dưới tên. Dòng thành viên không phải trưởng nhóm có icon Xóa. Click icon Xóa để mở popup xác nhận xóa thành viên. | • Icon Xóa đổi thành icon ⋮. Click icon ⋮ để mở popover thao tác thành viên, các mục hiển thị theo Bảng thao tác tại popover thành viên.<br>• Xóa khỏi nhóm là một mục trong popover. Click để mở popup xác nhận xóa thành viên hiện tại.<br>• Phó nhóm xóa được thành viên thường. | Gom các thao tác quản trị thành viên vào một popover. |
| NR-01 | N/A              | Bổ sung thao tác Thêm phó nhóm, Gỡ vai trò phó nhóm tại popover thao tác thành viên của Sidebar Thành viên. Hệ thống ghi vai trò lên Zalo, Zalo xác nhận thành công mới cập nhật tại Zalo Chat. | Trưởng nhóm không cần mở ứng dụng Zalo để phân công quản trị nhóm. |
| NR-02 | N/A              | Bổ sung thông báo trong đoạn chat nhóm theo mục 10 khi thành viên được thêm/gỡ vai trò phó nhóm, được thêm vào/bị xóa khỏi nhóm, khi hình thức tham gia nhóm thay đổi, gồm thay đổi thực hiện tại Zalo Chat và trên Zalo. | Thành viên trong nhóm theo dõi được thay đổi người quản trị, thành viên và cách tham gia nhóm. |


## 5. Entry Points

*Note: Popup Danh sách thành viên của popup Thông tin nhóm không có thao tác Thêm phó nhóm, Gỡ vai trò phó nhóm, Xóa khỏi nhóm.*

| STT | Entry Point | Vị trí | Thao tác | Kết quả |
|:----|:------------|:-------|:---------|:--------|
| 1   | Thêm phó nhóm | Popover thao tác thành viên tại dòng thành viên thường của Sidebar Thành viên, mở từ icon Thành viên tại Sidebar Thông tin hội thoại của hội thoại nhóm | User click icon ⋮, sau đó click Thêm phó nhóm | Gửi yêu cầu thêm thành viên làm phó nhóm lên Zalo. |
| 2   | Gỡ vai trò phó nhóm | Popover thao tác thành viên tại dòng phó nhóm của Sidebar Thành viên | User click icon ⋮, sau đó click Gỡ vai trò phó nhóm | Gửi yêu cầu gỡ vai trò phó nhóm lên Zalo. |
| 3   | Xóa khỏi nhóm | Popover thao tác thành viên tại dòng thành viên của Sidebar Thành viên | User click icon ⋮, sau đó click Xóa khỏi nhóm | Mở popup xác nhận xóa thành viên hiện tại. |


## 6. User Flow

### UF-01. Thêm phó nhóm

**Description:** User thêm một thành viên thường làm phó nhóm tại Sidebar Thành viên của hội thoại nhóm mà tài khoản Zalo đang liên kết là trưởng nhóm.

| Step | User Action | System Response |
|:-----|:------------|:----------------|
| 1    | Click icon ⋮ tại dòng thành viên thường của Sidebar Thành viên. | Mở popover thao tác thành viên. Popover hiển thị các mục theo Bảng thao tác tại popover thành viên. |
| 2    | Click Thêm phó nhóm. | Hệ thống gửi yêu cầu thêm thành viên làm phó nhóm lên Zalo.<br>• Thêm phó nhóm thành công: hệ thống đóng popover và hiển thị toast theo TOAST-01. Đồng thời dòng thành viên hiển thị nhãn Phó nhóm, đoạn chat nhóm hiển thị thông báo theo NOTI-01.<br>• Thêm phó nhóm không thành công do Zalo trả lỗi: hệ thống đóng popover và hiển thị toast theo TOAST-03. Vai trò của thành viên giữ nguyên.<br>• Tài khoản Zalo đang liên kết không còn là trưởng nhóm: hệ thống đóng popover, hiển thị toast theo TOAST-06 và cập nhật lại vai trò theo BR-08.<br>• Tài khoản Zalo đang liên kết ngắt kết nối: hệ thống không gửi yêu cầu, đóng popover và hiển thị popup Cảnh báo ngắt kết nối Zalo hiện tại. |
|      | **Dòng sự kiện phụ** |                 |
| 3    | Click liên tục Thêm phó nhóm. | Hệ thống chỉ ghi nhận lượt click đầu tiên, không phát sinh nhiều lần gửi liên tiếp theo thao tác của user. |
| 4    | Click ra ngoài popover/nhấn Esc. | Đóng popover và không thêm phó nhóm. Sidebar Thành viên giữ nguyên từ khóa tìm kiếm và vị trí cuộn. |

### UF-02. Gỡ vai trò phó nhóm

**Description:** User gỡ vai trò của một phó nhóm tại Sidebar Thành viên của hội thoại nhóm mà tài khoản Zalo đang liên kết là trưởng nhóm.

| Step | User Action | System Response |
|:-----|:------------|:----------------|
| 1    | Click icon ⋮ tại dòng phó nhóm của Sidebar Thành viên. | Mở popover thao tác thành viên. Popover hiển thị các mục theo Bảng thao tác tại popover thành viên. |
| 2    | Click Gỡ vai trò phó nhóm. | Hệ thống gửi yêu cầu gỡ vai trò phó nhóm lên Zalo.<br>• Gỡ thành công: hệ thống đóng popover và hiển thị toast theo TOAST-02. Đồng thời dòng thành viên không còn nhãn Phó nhóm, đoạn chat nhóm hiển thị thông báo theo NOTI-02.<br>• Gỡ không thành công do Zalo trả lỗi: hệ thống đóng popover và hiển thị toast theo TOAST-04. Thành viên vẫn là phó nhóm.<br>• Tài khoản Zalo đang liên kết không còn là trưởng nhóm: hệ thống đóng popover, hiển thị toast theo TOAST-06 và cập nhật lại vai trò theo BR-08.<br>• Tài khoản Zalo đang liên kết ngắt kết nối: hệ thống không gửi yêu cầu, đóng popover và hiển thị popup Cảnh báo ngắt kết nối Zalo hiện tại. |
|      | **Dòng sự kiện phụ** |                 |
| 3    | Click liên tục Gỡ vai trò phó nhóm. | Hệ thống chỉ ghi nhận lượt click đầu tiên, không phát sinh nhiều lần gửi liên tiếp theo thao tác của user. |
| 4    | Click ra ngoài popover/nhấn Esc. | Đóng popover và không gỡ vai trò phó nhóm. Sidebar Thành viên giữ nguyên từ khóa tìm kiếm và vị trí cuộn. |

### UF-03. Xóa thành viên khỏi nhóm tại Sidebar Thành viên

**Description:** User xóa một thành viên khỏi nhóm từ popover thao tác thành viên tại Sidebar Thành viên, khi tài khoản Zalo đang liên kết là trưởng nhóm/phó nhóm.

| Step | User Action | System Response |
|:-----|:------------|:----------------|
| 1    | Click icon ⋮ tại dòng thành viên của Sidebar Thành viên. | Mở popover thao tác thành viên. Popover hiển thị các mục theo Bảng thao tác tại popover thành viên. |
| 2    | Click Xóa khỏi nhóm. | Đóng popover và mở popup xác nhận xóa thành viên hiện tại. Áp dụng logic xóa thành viên hiện tại của hệ thống. |
|      | **Dòng sự kiện phụ** |                 |
| 3    | Click ra ngoài popover/nhấn Esc. | Đóng popover và không mở popup xác nhận xóa thành viên. |


## 7. Bảng quy tắc

### 7.1. Bảng quyền theo vai trò nhóm

*Note: Bảng dùng để tra thao tác mà từng vai trò nhóm thực hiện được. Vai trò nhóm là vai trò của tài khoản Zalo đang liên kết của hội thoại. Cột Điều kiện quyền Gopany nêu điều kiện phân quyền Gopany đi kèm, giữ nguyên theo hiện tại. ✓ là thực hiện được, ✗ là không thực hiện được.*

| STT | Thao tác | Trưởng nhóm | Phó nhóm | Thành viên thường | Điều kiện quyền Gopany |
|:----|:---------|:-----------:|:--------:|:-----------------:|:-----------------------|
| 1   | Thêm phó nhóm/Gỡ vai trò phó nhóm | ✓           | ✗        | ✗                 | Admin/có quyền Quản lý nhóm |
| 2   | Chuyển quyền trưởng nhóm | ✓           | ✗        | ✗                 | Không xét              |
| 3   | Giải tán nhóm | ✓           | ✗        | ✗                 | Không xét              |
| 4   | Xóa thành viên thường tại Sidebar Thành viên | ✓           | ✓        | ✗                 | Không xét              |
| 5   | Xóa phó nhóm tại Sidebar Thành viên | ✓           | ✗        | ✗                 | Không xét              |
| 6   | Xóa trưởng nhóm | ✗           | ✗        | ✗                 |                        |
| 7   | Xóa người được xem khỏi nhóm tại popup Nhóm chung/Sidebar Nhóm chung | ✓           | ✓, khi người được xem là thành viên thường | ✗                 | Admin/có quyền Quản lý nhóm, có quyền truy cập hội thoại nhóm |
| 8   | Đổi tên nhóm, avatar nhóm | ✓           | ✓        | ✗                 | Admin/có quyền Quản lý nhóm |
| 9   | Chỉnh popup Cài đặt nhóm | ✓           | ✓        | Chỉ xem           | Không xét              |
| 10  | Duyệt/Từ chối người xin vào nhóm | ✓           | ✓        | ✗                 | Không xét              |
| 11  | Gửi tin (gồm danh thiếp, nhãn dán), ghim tin nhắn, tạo bình chọn, tạo ghi chú/nhắc hẹn khi quyền tương ứng đặt mức "Chỉ trưởng và phó nhóm" | ✓           | ✓        | ✗                 | Không xét              |
| 12  | Kết thúc bình chọn do người khác tạo, xem kết quả bình chọn đang ẩn | ✓           | ✓        | ✗                 | Không xét              |
| 13  | Thêm thành viên, Link nhóm | Không xét vai trò | Không xét vai trò | Không xét vai trò | Admin/có quyền Quản lý nhóm |
| 14  | Rời nhóm | ✓, chọn trưởng nhóm mới trước khi rời | ✓        | ✓                 | Không xét              |

### 7.2. Bảng điều kiện thao tác

*Note: Bảng dùng để xác định thành phần hiển thị theo quyền của user và vai trò nhóm của tài khoản Zalo đang liên kết. Áp dụng cho Sidebar Thành viên, Sidebar Thông tin hội thoại, đầu hội thoại nhóm, popup Thông tin nhóm, popup Cài đặt nhóm, popup Nhóm chung, Sidebar Nhóm chung và card bình chọn.*

| STT | Thao tác | Điều kiện | Hiển thị khi thỏa mãn điều kiện | Hiển thị khi không thỏa mãn điều kiện |
|:----|:---------|:----------|:--------------------------------|:--------------------------------------|
| 1   | Thêm phó nhóm/Gỡ vai trò phó nhóm | Thỏa mãn đồng thời:<br>• User là Admin/có quyền Quản lý nhóm.<br>• Tài khoản Zalo đang liên kết là trưởng nhóm trên Zalo. | Popover hiển thị Thêm phó nhóm tại dòng thành viên thường, Gỡ vai trò phó nhóm tại dòng phó nhóm. | Popover không hiển thị Thêm phó nhóm, Gỡ vai trò phó nhóm. |
| 2   | Xóa khỏi nhóm tại Sidebar Thành viên | Thỏa mãn một trong các điều kiện:<br>• Tài khoản Zalo đang liên kết là trưởng nhóm, dòng thành viên là phó nhóm/thành viên thường.<br>• Tài khoản Zalo đang liên kết là phó nhóm, dòng thành viên là thành viên thường. | Popover hiển thị Xóa khỏi nhóm. | Popover không hiển thị Xóa khỏi nhóm. |
| 3   | Đổi tên nhóm, avatar nhóm | Thỏa mãn đồng thời:<br>• User là Admin/có quyền Quản lý nhóm.<br>• Tài khoản Zalo đang liên kết là trưởng nhóm/phó nhóm. | Hiển thị icon đổi tên nhóm tại Sidebar Thông tin hội thoại, đầu hội thoại nhóm, popup Thông tin nhóm. Click avatar nhóm tại Sidebar Thông tin hội thoại để đổi avatar theo hiện tại. | Không hiển thị icon đổi tên nhóm. Không đổi được avatar nhóm. |
| 4   | Chỉnh popup Cài đặt nhóm, duyệt/từ chối người xin vào nhóm | Tài khoản Zalo đang liên kết là trưởng nhóm/phó nhóm. | Các điều khiển enable.          | Các điều khiển bị disable, hiển thị note cuối popup với nội dung "trưởng và phó nhóm". |
| 5   | Xóa người được xem khỏi nhóm tại popup Nhóm chung/Sidebar Nhóm chung | Thỏa mãn đồng thời:<br>• User là Admin/có quyền Quản lý nhóm.<br>• User có quyền truy cập hội thoại nhóm.<br>• Thỏa mãn một trong các điều kiện:<br>+Tài khoản Zalo đang liên kết là trưởng nhóm.<br>+ Tài khoản Zalo đang liên kết là phó nhóm, người được xem là thành viên thường. | Hiển thị icon ... khi hover dòng nhóm. Trong chế độ chọn nhiều, checkbox của nhóm enable. | Không hiển thị icon ... tại dòng nhóm. Trong chế độ chọn nhiều, checkbox của nhóm bị disable, dòng nhóm hiển thị màu nhạt. |
| 6   | Tab Nhóm của tôi | Có ít nhất một nhóm user được phép xem mà tài khoản Zalo đang liên kết là trưởng nhóm/phó nhóm. | Hiển thị tab Tất cả và Nhóm của tôi. | Hiển thị một danh sách, không hiển thị tab. |
| 7   | Kết thúc bình chọn | Thỏa mãn một trong các điều kiện:<br>• Tài khoản Zalo đang liên kết là người tạo bình chọn.<br>• Tài khoản Zalo đang liên kết là trưởng nhóm/phó nhóm. | Hiển thị thao tác Kết thúc bình chọn theo hiện tại. | Không hiển thị thao tác Kết thúc bình chọn. |

### 7.3. Bảng thao tác tại popover thành viên

*Note: Bảng dùng để xác định các mục trong popover thao tác thành viên tại Sidebar Thành viên theo vai trò của tài khoản Zalo đang liên kết và vai trò của dòng thành viên. Icon ⋮ thay vị trí icon Xóa hiện tại và chỉ hiển thị tại dòng có ít nhất một mục. Dòng của chính tài khoản Zalo đang liên kết không hiển thị icon ⋮.*

| STT | Tài khoản Zalo đang liên kết | Dòng thành viên | Popover hiển thị |
|:----|:-----------------------------|:----------------|:-----------------|
| 1   | Trưởng nhóm, user là Admin/có quyền Quản lý nhóm | Thành viên thường | • Thêm phó nhóm<br>• Xóa khỏi nhóm |
| 2   | Trưởng nhóm, user là Admin/có quyền Quản lý nhóm | Phó nhóm        | • Gỡ vai trò phó nhóm<br>• Xóa khỏi nhóm |
| 3   | Trưởng nhóm, user không phải Admin, không có quyền Quản lý nhóm | Thành viên thường/Phó nhóm | Xóa khỏi nhóm    |
| 4   | Phó nhóm                     | Thành viên thường | Xóa khỏi nhóm    |
| 5   | Phó nhóm                     | Phó nhóm khác   | Không hiển thị icon ⋮ |
| 6   | Thành viên thường            | Mọi dòng        | Không hiển thị icon ⋮ |
| 7   | Mọi vai trò                  | Trưởng nhóm     | Không hiển thị icon ⋮ |


## 8. Business Rules

| ID  | Nội dung | Business Rule |
|:----|:---------|:--------------|
| BR-01 | Vai trò nhóm | Trong một nhóm, mỗi tài khoản Zalo đang liên kết chỉ có một vai trò nhóm tại một thời điểm. |
| BR-02 | Vai trò nhóm | Mọi user thao tác qua tài khoản Zalo đang liên kết mang vai trò nhóm của tài khoản đó, kể cả Admin. Admin thao tác qua tài khoản là thành viên thường không có quyền quản trị nhóm. |
| BR-03 | Vai trò nhóm | Cộng đồng Zalo đang hiển thị tại Zalo Chat áp dụng toàn bộ logic của tài liệu này như nhóm. Trưởng cộng đồng, phó cộng đồng tương ứng trưởng nhóm, phó nhóm. Nhãn vai trò vẫn hiển thị "Trưởng nhóm", "Phó nhóm", "Thành viên". |
| BR-04 | Đồng bộ vai trò hai chiều | Vai trò phó nhóm được đồng bộ hai chiều giữa Zalo Chat và Zalo. Danh sách phó nhóm của một nhóm tại Zalo Chat luôn giống danh sách phó nhóm trên Zalo. Hệ thống không lưu vai trò phó nhóm chỉ tồn tại tại Zalo Chat mà Zalo chưa ghi nhận. |
| BR-05 | Đồng bộ vai trò hai chiều | Chiều Zalo Chat lên Zalo: khi user thêm/gỡ phó nhóm tại Zalo Chat, hệ thống gửi thay đổi lên Zalo trước. Chỉ khi Zalo xác nhận thành công, hệ thống mới cập nhật vai trò tại Zalo Chat. Đồng thời thay đổi có hiệu lực trên ứng dụng Zalo của mọi thành viên nhóm. Zalo trả lỗi thì vai trò giữ nguyên ở cả Zalo Chat và Zalo, hệ thống hiển thị toast theo TOAST-03 khi thêm phó nhóm, theo TOAST-04 khi gỡ. |
| BR-06 | Đồng bộ vai trò hai chiều | Chiều Zalo về Zalo Chat: khi vai trò phó nhóm thay đổi trên ứng dụng Zalo, hệ thống cập nhật nhãn vai trò, quyền thao tác và các thành phần hiển thị theo Bảng điều kiện thao tác mà user không cần tải lại trang. Áp dụng khi trưởng nhóm thêm/gỡ phó nhóm, chuyển quyền trưởng nhóm cho phó nhóm, phó nhóm rời nhóm/bị xóa khỏi nhóm trên Zalo. Popup Cài đặt nhóm đang mở chuyển sang trạng thái tương ứng với vai trò mới, không đóng popup. |
| BR-07 | Đồng bộ vai trò hai chiều | Khi tài khoản Zalo đang liên kết kết nối lại sau thời gian ngắt kết nối, hệ thống cập nhật lại vai trò phó nhóm theo Zalo cho các nhóm của tài khoản, gồm cả thay đổi phát sinh trong thời gian ngắt kết nối. Hệ thống không tạo thông báo trong hội thoại cho các thay đổi này, chỉ cập nhật nhãn vai trò và quyền thao tác. |
| BR-08 | Đồng bộ vai trò hai chiều | Khi user thực hiện thao tác quản trị mà Zalo từ chối do vai trò của tài khoản Zalo đang liên kết đã thay đổi, hệ thống hiển thị toast theo TOAST-06, cập nhật lại vai trò theo Zalo và ẩn/disable thao tác theo Bảng điều kiện thao tác. Dữ liệu tại Zalo Chat giữ nguyên trạng thái trước thao tác. |
| BR-09 | Quyền của phó nhóm | Phó nhóm thực hiện được các thao tác quản trị như trưởng nhóm theo Bảng quyền theo vai trò nhóm, trừ giải tán nhóm, chuyển quyền trưởng nhóm, thêm/gỡ phó nhóm. Điều kiện quyền Gopany đi kèm từng thao tác giữ nguyên. |
| BR-10 | Quyền của phó nhóm | Cài đặt nhóm và thao tác liên quan trực tiếp tới giải tán nhóm, chuyển quyền trưởng nhóm, thêm/gỡ phó nhóm chỉ trưởng nhóm được thực hiện. Luật này áp dụng cho cả cài đặt nhóm, thao tác được bổ sung sau. Phó nhóm đổi được toàn bộ điều khiển hiện có của popup Cài đặt nhóm. |
| BR-11 | Mức quyền trong Cài đặt nhóm | Quyền sửa thông tin nhóm luôn ở mức "Chỉ trưởng và phó nhóm" và không đổi được sang "Tất cả mọi người". |
| BR-12 | Xóa thành viên | Phó nhóm chỉ xóa được thành viên thường. Chỉ trưởng nhóm xóa được phó nhóm. Không ai xóa được trưởng nhóm. Logic xóa và popup xác nhận xóa giữ nguyên theo hiện tại. |
| BR-13 | Thêm thành viên | Khi tài khoản Zalo đang liên kết là trưởng nhóm/phó nhóm thêm thành viên vào nhóm, thành viên được thêm vào nhóm ngay, không qua bước duyệt, kể cả khi nhóm đang bật duyệt thành viên tham gia qua link. Bước duyệt chỉ áp dụng cho người tham gia nhóm qua link/mã QR. Điều kiện quyền Gopany của thao tác Thêm thành viên giữ nguyên. |
| BR-14 | Xóa người được xem khỏi nhóm chung | Với nhóm mà tài khoản Zalo đang liên kết là phó nhóm, hệ thống chỉ cho xóa người được xem khi người được xem là thành viên thường. Khi xóa nhiều nhóm, nhóm mà người được xem đã trở thành trưởng nhóm/phó nhóm tại thời điểm gửi được tính là nhóm xóa không thành công, các nhóm khác tính kết quả theo logic xóa nhiều nhóm hiện tại. |
| BR-15 | Bình chọn | Phó nhóm kết thúc được bình chọn do người khác tạo và luôn xem được kết quả bình chọn đang ẩn, như trưởng nhóm. |
| BR-16 | Tab Nhóm của tôi | Tab Nhóm của tôi gồm các nhóm trong danh sách Nhóm chung mà tài khoản Zalo đang liên kết là trưởng nhóm/phó nhóm. Khi danh sách cập nhật mà không còn nhóm nào thỏa mãn, hệ thống ẩn hai tab và hiển thị một danh sách. |
| BR-17 | Thêm, gỡ phó nhóm | Thêm phó nhóm chỉ áp dụng cho thành viên thường đang ở trong nhóm. Gỡ vai trò phó nhóm chỉ áp dụng cho thành viên đang là phó nhóm. Sau khi gỡ, thành viên vẫn ở trong nhóm với vai trò thành viên thường. |
| BR-18 | Thêm, gỡ phó nhóm | Hệ thống không giới hạn số phó nhóm của một nhóm. Zalo từ chối thêm phó nhóm do vượt giới hạn thì hệ thống hiển thị toast theo TOAST-03 và ghi log nguyên văn mã lỗi Zalo trả về. |
| BR-19 | Thêm, gỡ phó nhóm | Thêm phó nhóm thành công: thành viên được thêm làm phó nhóm có quyền của phó nhóm ngay. Nếu thành viên đó là một tài khoản Zalo đang liên kết, mọi user thao tác qua tài khoản đó có quyền của phó nhóm tại hội thoại nhóm của tài khoản. |
| BR-20 | Thêm, gỡ phó nhóm | Gỡ thành công: thành viên trở về thành viên thường và mất quyền của phó nhóm ngay. Nếu thành viên đó là một tài khoản Zalo đang liên kết, popup Cài đặt nhóm đang mở tại hội thoại của tài khoản đó chuyển sang trạng thái chỉ xem. |
| BR-21 | Thêm, gỡ phó nhóm | Thành viên đã rời nhóm/bị xóa khỏi nhóm trước khi yêu cầu được gửi: hệ thống không thêm/gỡ, hiển thị toast theo TOAST-05 và cập nhật lại danh sách thành viên. |
| BR-22 | Thêm, gỡ phó nhóm | Hệ thống chỉ ghi nhận lượt click đầu tiên tại Thêm phó nhóm, Gỡ vai trò phó nhóm, không phát sinh nhiều lần gửi liên tiếp theo thao tác của user. |
| BR-23 | Thêm, gỡ phó nhóm | Tài khoản Zalo đang liên kết ngắt kết nối: hệ thống không gửi yêu cầu thêm/gỡ và hiển thị popup Cảnh báo ngắt kết nối Zalo hiện tại. |
| BR-24 | Thông báo trong hội thoại khi vai trò thay đổi | Khi một thành viên được thêm/gỡ vai trò phó nhóm thành công tại Zalo Chat/trên Zalo, hệ thống hiển thị thông báo trong đoạn chat của hội thoại nhóm tại thời điểm thay đổi, theo NOTI-01 khi thêm, theo NOTI-02 khi gỡ. Mỗi lần thay đổi tạo một thông báo. Thao tác không thành công không tạo thông báo. Các thông báo trước đó giữ nguyên. |
| BR-25 | Thông báo trong hội thoại khi vai trò thay đổi | Khi phó nhóm rời nhóm, được chuyển quyền trưởng nhóm, hệ thống không hiển thị thông báo theo NOTI-02. Khi phó nhóm bị xóa khỏi nhóm, hệ thống chỉ hiển thị thông báo theo NOTI-04, không hiển thị thêm thông báo theo NOTI-02. |
| BR-26 | Thông báo trong hội thoại khi vai trò thay đổi | {Tên hiển thị} trong thông báo hiển thị tên gợi nhớ của thành viên, không có tên gợi nhớ thì hiển thị tên Zalo. |
| BR-27 | Thông báo thay đổi thành viên, hình thức tham gia | Khi thành viên được thêm vào nhóm, bị xóa khỏi nhóm tại Zalo Chat/trên Zalo, hệ thống hiển thị thông báo trong đoạn chat của hội thoại nhóm theo NOTI-03, NOTI-04. Nhiều thành viên được thêm trong cùng một lần thì hiển thị một thông báo, tên các thành viên ngăn cách bằng dấu phẩy. |
| BR-28 | Thông báo thay đổi thành viên, hình thức tham gia | {Tên người thực hiện} trong NOTI-03, NOTI-04 hiển thị "bạn" khi tài khoản Zalo đang liên kết của hội thoại là người thực hiện. Người khác thực hiện thì hiển thị tên gợi nhớ của người đó, không có tên gợi nhớ thì hiển thị tên Zalo. |
| BR-29 | Thông báo thay đổi thành viên, hình thức tham gia | Khi duyệt thành viên tham gia qua link được bật/tắt thành công tại Zalo Chat/trên Zalo, hệ thống hiển thị thông báo theo NOTI-05. Thao tác không thành công không tạo thông báo. |
| BR-30 | Chuyển quyền trưởng nhóm | Khi trưởng nhóm chuyển quyền trưởng nhóm, người được chọn trở thành trưởng nhóm. Người được chọn đang là phó nhóm thì mất vai trò phó nhóm. Người chuyển quyền trở thành thành viên thường và mất toàn bộ quyền quản trị nhóm. |
| BR-31 | Rời nhóm | Khi trưởng nhóm rời nhóm, danh sách chọn trưởng nhóm mới hiển thị phó nhóm ở đầu danh sách, kèm nhãn Phó nhóm. User vẫn chọn được thành viên thường làm trưởng nhóm mới. Logic rời nhóm còn lại giữ nguyên theo hiện tại. |
| BR-32 | Rời nhóm | Phó nhóm rời nhóm theo luồng rời nhóm của thành viên thường, không chọn người thay. Thành viên cuối cùng rời nhóm thì nhóm giải tán theo hiện tại. |
| BR-33 | Rời nhóm | Khi một thành viên rời nhóm trong im lặng, trưởng nhóm và phó nhóm nhận được thông tin thành viên rời nhóm, thành viên khác không nhận thông báo. Nội dung checkbox rời nhóm trong im lặng tại popup Rời nhóm đổi "trưởng nhóm" thành "trưởng nhóm và phó nhóm". |
| BR-34 | Rời nhóm | Khi trưởng nhóm xóa một phó nhóm khỏi nhóm, vai trò phó nhóm của thành viên đó mất theo. |
| BR-35 | Nhãn vai trò | Sidebar Thành viên giữ nhãn vai trò hiện tại "Trưởng nhóm", "Phó nhóm", "Thành viên" dưới tên thành viên. Popup Danh sách thành viên, danh sách chọn trưởng nhóm mới hiển thị thêm nhãn "Phó nhóm" tại dòng phó nhóm, dòng trưởng nhóm và thành viên thường giữ hiển thị hiện tại. Nhãn cập nhật theo vai trò nhóm hiện tại. Thứ tự danh sách thành viên giữ nguyên theo hiện tại. |
| BR-36 | Làm nổi tin nhắn | Khi toggle làm nổi tin nhắn đang bật, tin của trưởng nhóm và phó nhóm hiển thị nổi bật theo cách làm nổi tin hiện tại của hệ thống. Hệ thống xác định tin được làm nổi theo vai trò hiện tại của người gửi, áp dụng cho cả tin đã gửi trước đó. Người vừa bị gỡ vai trò phó nhóm thì các tin đã gửi không còn được làm nổi. Người vừa được thêm làm phó nhóm thì các tin đã gửi được làm nổi. Toggle tắt thì tin hiển thị như tin thường. |


## 9. Toast notification

*Note: Toast hiển thị theo kiểu toast hiện tại của hệ thống. {Tên hiển thị} là tên gợi nhớ của thành viên, không có tên gợi nhớ thì là tên Zalo.*

| ID  | Điều kiện hiển thị | Nội dung |
|:----|:-------------------|:---------|
| TOAST-01 | Thêm phó nhóm thành công. | Đã thêm {Tên hiển thị} làm phó nhóm. |
| TOAST-02 | Gỡ vai trò phó nhóm thành công. | Đã gỡ vai trò phó nhóm của {Tên hiển thị}. |
| TOAST-03 | Thêm phó nhóm không thành công do Zalo trả lỗi. | Không thể thêm phó nhóm. Vui lòng thử lại. |
| TOAST-04 | Gỡ vai trò phó nhóm không thành công do Zalo trả lỗi. | Không thể gỡ vai trò phó nhóm. Vui lòng thử lại. |
| TOAST-05 | Thành viên đã rời nhóm/bị xóa khỏi nhóm trước khi yêu cầu thêm/gỡ được gửi. | Người này không còn trong nhóm. |
| TOAST-06 | Zalo từ chối thao tác quản trị do vai trò của tài khoản Zalo đang liên kết đã thay đổi. | Bạn không còn quyền thực hiện thao tác này. |


## 10. Thông báo trong hội thoại

*Note: Thông báo hiển thị căn giữa đoạn chat của hội thoại nhóm, kèm icon theo loại thông báo, không có tương tác. Tên thành viên trong thông báo hiển thị in đậm. {Tên hiển thị} là tên gợi nhớ của thành viên, không có tên gợi nhớ thì là tên Zalo. {Tên người thực hiện} xác định theo BR-28.*

| ID  | Điều kiện hiển thị | Nội dung |
|:----|:-------------------|:---------|
| NOTI-01 | Thành viên được thêm làm phó nhóm thành công tại Zalo Chat/trên Zalo. | {Tên hiển thị} đã được bổ nhiệm thành phó nhóm |
| NOTI-02 | Thành viên được gỡ vai trò phó nhóm thành công tại Zalo Chat/trên Zalo. | {Tên hiển thị} đã không còn là phó nhóm |
| NOTI-03 | Thành viên được thêm vào nhóm thành công tại Zalo Chat/trên Zalo. | {Tên hiển thị} được {Tên người thực hiện} thêm vào nhóm |
| NOTI-04 | Thành viên bị xóa khỏi nhóm thành công tại Zalo Chat/trên Zalo. | {Tên hiển thị} được {Tên người thực hiện} xóa khỏi nhóm |
| NOTI-05 | Duyệt thành viên tham gia qua link được bật/tắt thành công tại Zalo Chat/trên Zalo. | • Bật: Hình thức tham gia nhóm được thay đổi thành "Cần phê duyệt".<br>• Tắt: Hình thức tham gia nhóm được thay đổi thành "Không cần phê duyệt". |
| NOTI-06 | Tên nhóm được đổi thành công. | Theo thông báo đổi tên nhóm hiện tại của hệ thống. |


## 11. Acceptance Criteria

| ID  | Scenarios | Given | When | Then |
|:----|:----------|:------|:-----|:-----|
| AC-01 | Hiển thị nhãn vai trò | Nhóm N1 có B là trưởng nhóm, C là phó nhóm, D là thành viên thường. | \[1\]User A mở Sidebar Thành viên của N1.<br><br>\[2\] User A mở popup Danh sách thành viên của N1 từ popup Thông tin nhóm. | \[1\]Dòng B hiển thị nhãn Trưởng nhóm, dòng C hiển thị nhãn Phó nhóm, dòng D hiển thị nhãn Thành viên. Thứ tự danh sách giữ nguyên.<br><br>\[2\] Dòng C hiển thị nhãn Phó nhóm. Dòng B, dòng D hiển thị theo hiện tại. Popup không có icon ⋮ tại các dòng. |
| AC-02 | Popover thao tác thành viên theo vai trò của tài khoản | Nhóm N1 có B là trưởng nhóm, C và E là phó nhóm, D là thành viên thường. User A có quyền Quản lý nhóm.<br><br>\[1\]Tài khoản Zalo đang liên kết là B.<br><br>\[2\]Tài khoản Zalo đang liên kết là C.<br><br>\[3\] Tài khoản Zalo đang liên kết là D. | A mở Sidebar Thành viên của N1 và click icon ⋮ tại dòng B, E, D khi icon hiển thị. | \[1\]Dòng B không hiển thị icon ⋮. Popover tại dòng E gồm Gỡ vai trò phó nhóm, Xóa khỏi nhóm. Popover tại dòng D gồm Thêm phó nhóm, Xóa khỏi nhóm.<br><br>\[2\]Dòng B, dòng E không hiển thị icon ⋮. Popover tại dòng D chỉ gồm Xóa khỏi nhóm.<br><br>\[3\] Cả ba dòng đều không hiển thị icon ⋮. |
| AC-03 | Thêm phó nhóm khi user không có quyền Gopany | Tài khoản Zalo đang liên kết là trưởng nhóm N1. D là thành viên thường. A không phải Admin, không có quyền Quản lý nhóm. | A click icon ⋮ tại dòng D của Sidebar Thành viên. | Popover chỉ gồm Xóa khỏi nhóm. Không hiển thị Thêm phó nhóm. |
| AC-04 | Thêm phó nhóm thành công | Tài khoản Zalo đang liên kết là trưởng nhóm N1. A có quyền Quản lý nhóm. D là thành viên thường, có tên gợi nhớ D2. | A click Thêm phó nhóm tại popover thao tác thành viên của dòng D. Zalo xác nhận thành công. | Đóng popover, hiển thị toast theo TOAST-01 với tên D2. Dòng D hiển thị nhãn Phó nhóm. Đoạn chat N1 hiển thị thông báo theo NOTI-01 với tên D2. Sidebar Thành viên giữ nguyên vị trí cuộn. Trên ứng dụng Zalo, D là phó nhóm của N1. |
| AC-05 | Thêm phó nhóm không thành công | Tài khoản Zalo đang liên kết là trưởng nhóm N1. A có quyền Quản lý nhóm. D là thành viên thường. A đang mở popover thao tác thành viên tại dòng D.<br><br>\[1\]Zalo trả lỗi khi thêm phó nhóm.<br><br>\[2\]D đã rời N1 trên Zalo.<br><br>\[3\] Tài khoản Zalo đang liên kết vừa ngắt kết nối. | A click Thêm phó nhóm. | \[1\]Đóng popover, hiển thị toast theo TOAST-03. D vẫn là thành viên thường tại Zalo Chat và trên ứng dụng Zalo, không có thông báo trong hội thoại mới.<br><br>\[2\]Đóng popover, hiển thị toast theo TOAST-05. D không còn trong danh sách thành viên.<br><br>\[3\] Hệ thống không gửi yêu cầu, đóng popover và hiển thị popup Cảnh báo ngắt kết nối Zalo hiện tại. D vẫn là thành viên thường. |
| AC-06 | Gỡ vai trò phó nhóm thành công | Tài khoản Zalo đang liên kết là trưởng nhóm N1. A có quyền Quản lý nhóm. C là phó nhóm, có tên Zalo C1, không có tên gợi nhớ. | A click Gỡ vai trò phó nhóm tại popover thao tác thành viên của dòng C. Zalo xác nhận thành công. | Đóng popover, hiển thị toast theo TOAST-02 với tên C1. Dòng C không còn nhãn Phó nhóm. Đoạn chat N1 hiển thị thông báo theo NOTI-02 với tên C1. Trên ứng dụng Zalo, C là thành viên thường của N1, vẫn ở trong nhóm. |
| AC-07 | Click liên tục Thêm phó nhóm | Tài khoản Zalo đang liên kết là trưởng nhóm N1. A có quyền Quản lý nhóm. D là thành viên thường. | A click liên tiếp 3 lần vào Thêm phó nhóm tại popover thao tác thành viên của dòng D. | Hệ thống chỉ gửi một yêu cầu thêm phó nhóm. Chỉ hiển thị một toast theo TOAST-01 và một thông báo trong hội thoại. |
| AC-08 | Phó nhóm xóa thành viên | Tài khoản Zalo đang liên kết là phó nhóm N1. D là thành viên thường. | A click Xóa khỏi nhóm tại popover thao tác thành viên của dòng D, sau đó xác nhận xóa tại popup xác nhận xóa thành viên hiện tại. | D bị xóa khỏi N1 theo logic xóa thành viên hiện tại. D không còn trong danh sách thành viên. |
| AC-09 | Chỉnh Cài đặt nhóm theo vai trò | \[1\]Tài khoản Zalo đang liên kết là phó nhóm N1.<br><br>\[2\] Tài khoản Zalo đang liên kết là thành viên thường N1. A là Admin. | A mở popup Cài đặt nhóm của N1. | \[1\]Các điều khiển enable. A bật/tắt được các toggle, đổi được mức các quyền của thành viên. Quyền sửa thông tin nhóm hiển thị "Chỉ trưởng và phó nhóm" và icon khóa.<br><br>\[2\] Các điều khiển bị disable, hiển thị note cuối popup với nội dung "trưởng và phó nhóm". |
| AC-10 | Mức quyền "Chỉ trưởng và phó nhóm" | Nhóm N1 đặt Quyền gửi tin nhắn ở mức "Chỉ trưởng và phó nhóm".<br><br>\[1\]Tài khoản Zalo đang liên kết là phó nhóm N1.<br><br>\[2\] Tài khoản Zalo đang liên kết là thành viên thường N1. | A mở hội thoại N1. | \[1\]A soạn và gửi được tin nhắn trong N1.<br><br>\[2\] A không gửi được tin nhắn, khu vực soạn tin bị chặn theo logic hiện tại. |
| AC-11 | Phó nhóm đổi tên nhóm | Tài khoản Zalo đang liên kết là phó nhóm N1.<br><br>\[1\]A có quyền Quản lý nhóm.<br><br>\[2\] A không phải Admin, không có quyền Quản lý nhóm. | A mở popup Thông tin nhóm N1 và hover khu vực tên tại đầu hội thoại N1. | \[1\]Popup Thông tin nhóm hiển thị icon đổi tên nhóm. Hover đầu hội thoại hiển thị icon đổi tên nhóm.<br><br>\[2\] Popup Thông tin nhóm không hiển thị icon đổi tên nhóm. Hover đầu hội thoại không hiển thị icon đổi tên nhóm. |
| AC-12 | Phó nhóm duyệt thành viên | Tài khoản Zalo đang liên kết là phó nhóm N1. N1 bật duyệt thành viên tham gia qua link, có F đang chờ duyệt. | A mở mục duyệt thành viên tại popup Cài đặt nhóm và click Duyệt tại dòng F. | F trở thành thành viên N1 theo logic duyệt thành viên hiện tại. Quyền xem lịch sử của F theo trạng thái toggle Thành viên mới xem được tin gửi gần đây tại thời điểm được duyệt. |
| AC-13 | Vai trò thay đổi trên Zalo | A đang mở popup Cài đặt nhóm N1.<br><br>\[1\]Tài khoản Zalo đang liên kết là thành viên thường N1, các điều khiển bị disable. Trưởng nhóm thêm tài khoản này làm phó nhóm trên ứng dụng Zalo.<br><br>\[2\] Tài khoản Zalo đang liên kết là phó nhóm N1, các điều khiển enable. Trưởng nhóm gỡ vai trò phó nhóm của tài khoản trên ứng dụng Zalo. | Hệ thống nhận thay đổi vai trò từ Zalo. A không tải lại trang. | \[1\]Popup Cài đặt nhóm không đóng, các điều khiển chuyển sang enable. Nhãn của tài khoản tại Sidebar Thành viên đổi thành Phó nhóm. Đoạn chat N1 hiển thị thông báo theo NOTI-01.<br><br>\[2\] Popup Cài đặt nhóm không đóng, các điều khiển chuyển sang disable. Nhãn Phó nhóm của tài khoản không còn. Đoạn chat N1 hiển thị thông báo theo NOTI-02. |
| AC-14 | Thao tác khi vai trò vừa bị gỡ trên Zalo | Tài khoản Zalo đang liên kết là phó nhóm N1. Popup Cài đặt nhóm N1 đang mở, các điều khiển enable. Trưởng nhóm vừa gỡ vai trò phó nhóm của tài khoản trên Zalo, Zalo Chat chưa cập nhật. | A tắt toggle làm nổi tin nhắn. Zalo từ chối thao tác. | Hiển thị toast theo TOAST-06. Toggle trở về trạng thái bật. Các điều khiển chuyển sang disable. Nhãn Phó nhóm của tài khoản không còn. |
| AC-15 | Chuyển quyền trưởng nhóm cho phó nhóm | Tài khoản Zalo đang liên kết là trưởng nhóm N1. C là phó nhóm. | A chuyển quyền trưởng nhóm cho C tại Sidebar Thông tin hội thoại. Zalo xác nhận thành công. | C hiển thị nhãn Trưởng nhóm, không còn nhãn Phó nhóm. Tài khoản Zalo đang liên kết trở thành thành viên thường, hiển thị nhãn Thành viên. Popup Cài đặt nhóm N1 chuyển sang trạng thái chỉ xem với A. |
| AC-16 | Trưởng nhóm rời nhóm | Tài khoản Zalo đang liên kết là trưởng nhóm N1. N1 có C, E là phó nhóm, D, G là thành viên thường.<br><br>\[1\]A chọn C tại danh sách chọn trưởng nhóm mới.<br><br>\[2\] A chọn D tại danh sách chọn trưởng nhóm mới. | A click Rời nhóm tại popup Rời nhóm, chọn trưởng nhóm mới và xác nhận. | Cả 2 trường hợp đều hiển thị danh sách với C, E ở đầu kèm nhãn Phó nhóm, sau đó là D, G.<br><br>\[1\]C trở thành trưởng nhóm, không còn vai trò phó nhóm. Tài khoản Zalo đang liên kết rời N1.<br><br>\[2\] D trở thành trưởng nhóm. C, E vẫn là phó nhóm. Tài khoản Zalo đang liên kết rời N1. |
| AC-17 | Phó nhóm rời nhóm | Tài khoản Zalo đang liên kết là phó nhóm N1. N1 còn trưởng nhóm B và thành viên khác. | A click Rời nhóm tại popup Rời nhóm. | Tài khoản Zalo đang liên kết rời N1 theo luồng của thành viên thường, không hiển thị danh sách chọn trưởng nhóm mới. B vẫn là trưởng nhóm. |
| AC-18 | Tab Nhóm của tôi | A được phép xem nhóm chung N1, N2, N3 với B.<br><br>\[1\]Tài khoản Zalo đang liên kết là trưởng nhóm N1, phó nhóm N2, thành viên thường N3.<br><br>\[2\] Tài khoản Zalo đang liên kết là thành viên thường N1, N2, N3. | A mở popup Nhóm chung của B và click tab Nhóm của tôi khi tab hiển thị. | \[1\]Hiển thị tab Tất cả và Nhóm của tôi. Tab Nhóm của tôi gồm N1, N2. N3 chỉ có tại tab Tất cả.<br><br>\[2\] Không hiển thị tab, popup hiển thị một danh sách gồm N1, N2, N3. |
| AC-19 | Phó nhóm xóa người được xem khỏi nhóm chung | A có quyền Quản lý nhóm, có quyền truy cập hội thoại N1, N2. Tài khoản Zalo đang liên kết là phó nhóm N1, N2. B là thành viên thường N1, là phó nhóm N2. | A mở popup Nhóm chung của B, hover dòng N1, sau đó hover dòng N2. | Dòng N1 hiển thị icon ... Click icon mở popover gồm Xóa khỏi nhóm, Chọn nhiều nhóm. Dòng N2 không hiển thị icon ... |
| AC-20 | Phó nhóm kết thúc bình chọn | Tài khoản Zalo đang liên kết là phó nhóm N1. N1 có bình chọn P do thành viên H tạo, đang mở. | A mở card bình chọn P. | Card hiển thị thao tác Kết thúc bình chọn. A kết thúc được P theo logic kết thúc bình chọn hiện tại. |
| AC-21 | Làm nổi tin nhắn theo vai trò hiện tại | N1 bật toggle làm nổi tin nhắn. B là trưởng nhóm, C là phó nhóm, D là thành viên thường. B, C, D đều đã gửi tin trong N1.<br><br>\[1\]Vai trò của B, C, D không thay đổi.<br><br>\[2\]Trưởng nhóm vừa gỡ vai trò phó nhóm của C.<br><br>\[3\] Trưởng nhóm vừa thêm D làm phó nhóm. | A mở hội thoại N1. | \[1\]Tin của B, C hiển thị nổi bật theo cách làm nổi tin hiện tại. Tin của D hiển thị như tin thường.<br><br>\[2\]Tin của B hiển thị nổi bật. Các tin C đã gửi, gồm tin gửi trước khi bị gỡ, hiển thị như tin thường.<br><br>\[3\] Tin của B, C hiển thị nổi bật. Các tin D đã gửi, gồm tin gửi trước khi được thêm làm phó nhóm, hiển thị nổi bật. |
| AC-22 | Cập nhật vai trò sau khi kết nối lại | Tài khoản Zalo đang liên kết là thành viên thường N1 và đang ngắt kết nối. C là thành viên thường, E là phó nhóm N1. Trong thời gian ngắt kết nối, trưởng nhóm thêm C làm phó nhóm và gỡ vai trò phó nhóm của E trên ứng dụng Zalo. | Tài khoản Zalo đang liên kết kết nối lại. A mở Sidebar Thành viên N1. | Dòng C hiển thị nhãn Phó nhóm. Dòng E hiển thị nhãn Thành viên. Popover thao tác thành viên hiển thị theo vai trò mới của C, E. Đoạn chat N1 không hiển thị thông báo theo NOTI-01, NOTI-02 cho các thay đổi này. |
| AC-23 | Phó nhóm rời nhóm, bị xóa khỏi nhóm | Tài khoản Zalo đang liên kết là trưởng nhóm N1. C là phó nhóm N1.<br><br>\[1\]C rời N1 trên ứng dụng Zalo.<br><br>\[2\] A xóa C khỏi N1 tại Sidebar Thành viên. | Hệ thống nhận kết quả thay đổi thành viên. | \[1\]C không còn trong danh sách thành viên. Đoạn chat N1 không hiển thị thông báo theo NOTI-02.<br><br>\[2\] C không còn trong danh sách thành viên. Đoạn chat N1 chỉ hiển thị thông báo theo NOTI-04 "C được bạn xóa khỏi nhóm", không hiển thị thông báo theo NOTI-02. |
| AC-24 | Phó nhóm thêm thành viên khi nhóm bật duyệt thành viên | Tài khoản Zalo đang liên kết là phó nhóm N1. A có quyền Quản lý nhóm. N1 đang bật duyệt thành viên tham gia qua link. F chưa ở trong N1. | A thêm F vào N1 theo luồng thêm thành viên hiện tại. | F được thêm vào N1 ngay, không nằm trong danh sách chờ duyệt. Đoạn chat N1 hiển thị thông báo theo NOTI-03 "F được bạn thêm vào nhóm". |
| AC-25 | Thông báo khi thay đổi thực hiện trên Zalo | Tài khoản Zalo đang liên kết là thành viên thường N1. B là trưởng nhóm N1, có tên gợi nhớ B2. F, G chưa ở trong N1. H là thành viên thường N1.<br><br>\[1\]B thêm F, G vào N1 trong cùng một lần trên ứng dụng Zalo.<br><br>\[2\]B xóa H khỏi N1 trên ứng dụng Zalo.<br><br>\[3\] B bật duyệt thành viên tham gia qua link trên ứng dụng Zalo. | Hệ thống nhận thay đổi từ Zalo. A đang mở hội thoại N1. | \[1\]Đoạn chat N1 hiển thị một thông báo theo NOTI-03 "F, G được B2 thêm vào nhóm".<br><br>\[2\]Đoạn chat N1 hiển thị thông báo theo NOTI-04 "H được B2 xóa khỏi nhóm".<br><br>\[3\] Đoạn chat N1 hiển thị thông báo theo NOTI-05 với nội dung "Cần phê duyệt". |
| AC-26 | Phó cộng đồng tại Zalo Chat | Cộng đồng M1 đang hiển thị tại Zalo Chat. Tài khoản Zalo đang liên kết là phó cộng đồng M1. D là thành viên thường M1. | A mở Sidebar Thành viên của M1 và mở popup Cài đặt nhóm của M1. | Dòng của tài khoản Zalo đang liên kết hiển thị nhãn Phó nhóm. Dòng D có icon ⋮, popover gồm Xóa khỏi nhóm. Các điều khiển của popup Cài đặt nhóm enable. |


## 12. Data Migration

| Phạm vi | Yêu cầu |
|:--------|:--------|
| Vai trò phó nhóm của nhóm hiện có | Giữ nguyên vai trò phó nhóm đã đồng bộ từ Zalo. Sau triển khai, tài khoản đang là phó nhóm có quyền của phó nhóm ngay, trưởng nhóm không cần thêm lại. |
| Cài đặt nhóm | Giữ nguyên trạng thái bật/tắt và mức quyền của các nhóm hiện có. Quyền đang ở mức "Chỉ trưởng nhóm" hiển thị thành "Chỉ trưởng và phó nhóm". |
| Thông báo trong hội thoại | Không tạo thông báo trong hội thoại cho các phó nhóm, thành viên, hình thức tham gia nhóm đã có trước thời điểm triển khai. |


## 13. Change Log

| Version | Date | Nội dung thay đổi | Reason |
|:--------|:-----|:------------------|:-------|
|         |      |                   |        |