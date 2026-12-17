<!-- nguồn: https://docs.gopany.tech/doc/hrmdu-ancr_mo-tac-vu-theo-3-dang-hien-thi-BYo02oShdf | id ba7d3303-82cf-44e7-b9c0-93d6a24ac13f | updatedAt 2026-12-17T02:35:05.107Z | tải 2026-12-17 -->

| Change request |     |     |     |
|----------------|-----|-----|-----|
| Change Title   | Mở chi tiết tác vụ dạng Sidebar, Modal hoặc Toàn màn hình | Change ID | CR-QLCV-03 |
| Requested by   |     | Change Date | 01/12/2026 |
| Priority       |     | Status | Draft |
| Written by     | Đặng Quang Dũng | Supervised by |     |

## Current Situation

Wireframe có ba cách mở chi tiết tác vụ nhưng chưa quy định cách chọn và ghi nhớ lựa chọn. Người dùng có thể phải chọn lại dạng mở.

## Expectation

* Người dùng chuyển giữa Sidebar, Modal và Toàn màn hình.
* Hệ thống ghi nhớ lựa chọn gần nhất; lần sau mở tác vụ dùng lại lựa chọn đó.
* Lần đầu, hệ thống mở dạng Sidebar.
* Đổi dạng chỉ thay cách trình bày, không đổi tác vụ hoặc dữ liệu.

## Scope

**In Scope**

* Menu chọn dạng mở với ba lựa chọn: Sidebar, Modal, Toàn màn hình.
* Chuyển dạng khi tác vụ đang mở và ghi nhớ lựa chọn cho lần sau trên cùng trình duyệt.
* Khôi phục lựa chọn sau khi đóng tác vụ, rời trang hoặc tải lại ứng dụng.

**Out of Scope**

* Đồng bộ lựa chọn giữa các thiết bị/trình duyệt.
* Ghi nhớ tác vụ cuối cùng đã mở.
* Thay đổi dữ liệu, quyền, form Tạo tác vụ hoặc nghiệp vụ xử lý tác vụ.

## Change Details

| ID  | Hiện trạng | Thay đổi |
|-----|------------|----------|
| CR-01 | Chưa có quy tắc thống nhất cho cách mở chi tiết. | Cung cấp menu ba lựa chọn có hình xem trước: Sidebar, Modal, Toàn màn hình. |
| CR-02 | Chưa xác định việc đổi dạng khi đang xem tác vụ. | Áp dụng lựa chọn mới ngay cho tác vụ đang mở; giữ nguyên nội dung và trạng thái nhập hiện tại. |
| CR-03 | Lựa chọn không được ghi nhớ rõ ràng. | Lưu lựa chọn gần nhất trên trình duyệt và dùng lại khi mở tác vụ tiếp theo. |

## Business Rules

**BR-01 · Cách hiển thị**

* Sidebar mở chi tiết trong panel bên phải; Modal mở trong hộp thoại nổi; Toàn màn hình dùng vùng nội dung chính.
* Chỉ một dạng chi tiết được mở tại một thời điểm.
* Khi chưa có lựa chọn hợp lệ, dùng Sidebar.
* Menu luôn đánh dấu dạng đang sử dụng. Chọn dạng khác sẽ áp dụng ngay.

**BR-02 · Ghi nhớ lựa chọn**

* Lưu lựa chọn cuối cùng trên trình duyệt để dùng cho các lần mở tác vụ sau.
* Lựa chọn vẫn được giữ sau khi đóng tác vụ, tải lại trang hoặc quay lại ứng dụng trên cùng trình duyệt.
* Nếu giá trị lưu không hợp lệ hoặc không đọc được, dùng Sidebar mà không chặn thao tác.
* Nếu trình duyệt chặn ghi, áp dụng dạng vừa chọn trong phiên. Lần tải lại dùng giá trị hợp lệ đọc được, mặc định là Sidebar.
* Không đồng bộ lựa chọn sang trình duyệt hoặc thiết bị khác trong CR này.

**BR-03 · Giữ ngữ cảnh và dữ liệu**

* Đổi dạng không đổi tác vụ đang xem, nội dung đã nhập hoặc dữ liệu đã lưu.
* Đóng chi tiết đưa người dùng về đúng dự án và chế độ xem trước đó.
* Đóng tác vụ không xóa lựa chọn dạng mở đã lưu.

## Acceptance Criteria

| ID  | Tình huống | Thao tác | Kết quả mong đợi |
|-----|------------|----------|------------------|
| AC-01 | Lần đầu mở | Chưa có lựa chọn lưu; mở tác vụ. | Mở Sidebar và đánh dấu Sidebar trong menu. |
| AC-02 | Chuyển sang Modal | Đang xem tác vụ; chọn Modal. | Cùng tác vụ chuyển sang Modal ngay. |
| AC-03 | Chuyển sang Toàn màn hình | Đang xem tác vụ; chọn Toàn màn hình. | Cùng tác vụ chiếm vùng nội dung chính. |
| AC-04 | Chuyển sang Sidebar | Đang xem ở dạng khác; chọn Sidebar. | Chi tiết chuyển thành panel bên phải. |
| AC-05 | Đóng rồi mở lại | Đã chọn Modal; đóng rồi mở một tác vụ khác. | Tác vụ mới mở dạng Modal. |
| AC-06 | Tải lại trang | Đã chọn Toàn màn hình; tải lại và mở tác vụ. | Tác vụ mở dạng Toàn màn hình. |
| AC-07 | Lựa chọn lưu lỗi | Giá trị lưu không hợp lệ hoặc không đọc được. | Mở Sidebar; trang vẫn thao tác được. |
| AC-08 | Giữ nội dung | Nhập nội dung chưa lưu rồi đổi dạng. | Nội dung đang nhập và tác vụ không bị mất hoặc đổi. |
| AC-09 | Quay lại dự án | Đóng tác vụ đang mở. | Trở về đúng dự án/chế độ xem; lựa chọn dạng mở vẫn được lưu. |

## User Interface

* Menu Mở tác vụ dạng có ba thẻ theo thứ tự Modal, Toàn màn hình, Sidebar.
* Mỗi thẻ có hình xem trước; thẻ đang chọn có nền và viền nhấn mạnh.
* Sidebar là panel bên phải; Modal là hộp thoại nổi; Toàn màn hình dùng vùng nội dung chính.
* Cả ba dạng đều có tiêu đề tác vụ và thao tác đóng/quay lại rõ ràng.

Wireframe: [DA-01 · Danh sách dự án + Kanban thu gọn lọc.html](DA-01%20%C2%B7%20Danh%20s%C3%A1ch%20d%E1%BB%B1%20%C3%A1n%20+%20Kanban%20thu%20g%E1%BB%8Dn%20l%E1%BB%8Dc.html)

## User Flow

**1. Mở tác vụ và ghi nhớ dạng xem**

```mermaid
flowchart TD
  A[Mở tác vụ] --> B{Có dạng xem đã lưu hợp lệ?}
  B -->|Có| C[Mở theo dạng đã lưu]
  B -->|Không| D[Mở Sidebar]
  C --> E{Đổi dạng xem?}
  D --> E
  E -->|Có| F[Chọn Sidebar, Modal hoặc Toàn màn hình]
  F --> G[Giữ nội dung đang nhập và ghi nhớ lựa chọn]
  G --> H[Đóng chi tiết, quay lại dự án]
  E -->|Không| H
  H --> I[Lần mở sau dùng dạng đã chọn]
```

## User Story

| User Story | Người dùng | Tiêu chí |
|------------|------------|----------|
| Chọn cách xem chi tiết | Là thành viên dự án, tôi muốn chọn Sidebar, Modal hoặc Toàn màn hình để phù hợp với cách làm việc. | AC-01 đến AC-04 |
| Ghi nhớ lựa chọn | Là thành viên dự án, tôi muốn lần sau mở tác vụ vẫn dùng dạng đã chọn. | AC-05 đến AC-07 |
| Giữ ngữ cảnh | Là thành viên dự án, tôi muốn đổi cách hiển thị mà không mất tác vụ hoặc nội dung đang làm. | AC-08, AC-09 |

## Definition of Done

* Ba dạng mở hoạt động và có trạng thái đang chọn rõ ràng.
* Lựa chọn được ghi nhớ, khôi phục và dùng Sidebar khi dữ liệu lưu không hợp lệ.
* Đổi dạng không làm mất tác vụ, nội dung đang nhập hoặc dữ liệu đã lưu.
* Đóng chi tiết đưa người dùng về đúng chế độ xem trước đó.
* Các tình huống AC-01 đến AC-09 được nghiệm thu.

## Change Log

| Version | Date | Người thay đổi | Nội dung |
|---------|------|----------------|----------|
|         |      |                |          |
|         |      |                |          |
|         |      |                |          |