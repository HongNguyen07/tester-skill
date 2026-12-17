<!-- nguồn: https://docs.gopany.tech/doc/hrmdu-ancr_chuyen-buoc-tac-vu-bang-dropdown-NDrmX5wwmM | id 8d6cffc7-1c06-46e4-b50d-a0e7f146b716 | updatedAt 2026-12-17T01:58:23.598Z | tải 2026-12-17 -->

| Change request |     |     |     |
|----------------|-----|-----|-----|
| Change Title   | Chuyển bước tác vụ bằng dropdown | Change ID | CR-QLCV-08 |
| Requested by   |     | Change Date | 12/12/2026 |
| Priority       |     | Status | Draft |
| Written by     |     | Supervised by |     |

## Current Situation

Đầu chi tiết tác vụ hiển thị mỗi chuyển bước thành một nút riêng "→ Chuyển sang …". Ví dụ có 7 nút, xếp thành 4 hàng ngay dưới tên bước.

* Số nút tăng theo số chuyển bước của workflow, nên khu vực này chiếm phần lớn chiều cao panel.
* Trên laptop 14–15 inch, các tab Tổng quan, Checklist, Bình luận bị đẩy xuống và gần như không dùng được.
* Nút không đủ điều kiện chỉ hiện mờ, người dùng không biết vì sao không bấm được.

## Expectation

* Tên bước hiện tại ở đầu chi tiết tác vụ trở thành một dropdown. Bấm vào thì mở danh sách các chuyển bước đi được từ bước hiện tại.
* Đầu chi tiết tác vụ gọn trong một hàng, ưu tiên chỗ cho Tổng quan, Checklist và Bình luận.
* Chuyển bước người dùng không được phép thực hiện thì không hiện trong danh sách.
* Chọn bước trong dropdown và kéo thẻ trên Kanban đi qua cùng một nghiệp vụ chuyển bước, theo cài đặt workflow. Yêu cầu trước khi chuyển và câu hỏi thêm chỉ áp dụng khi chuyển bước đó có cài trong workflow; lịch sử và tự động hoá giữ nguyên.

## Scope

**In Scope**

* Dropdown chuyển bước trong chi tiết tác vụ ở cả 3 dạng mở: Sidebar, Modal, Toàn màn hình.
* Danh sách chỉ hiện các bước người dùng được phép chuyển tới.
* Bỏ các nút "→ Chuyển sang …" rời ở đầu chi tiết tác vụ.

**Out of Scope**

* Thay đổi thao tác kéo thả thẻ trên Kanban. Kéo thả vẫn dùng chung nghiệp vụ chuyển bước ở BR-04.
* Cấu hình workflow, chuyển bước, điều kiện và quyền chuyển bước.
* Chuyển bước nhiều tác vụ cùng lúc.

## Change Details

| ID  | Hiện trạng | Thay đổi |
|-----|------------|----------|
| CR-01 | Mỗi chuyển bước là một nút "→ Chuyển sang …", xếp nhiều hàng ở đầu chi tiết tác vụ. | Gộp các chuyển bước vào một dropdown đặt tại tên bước hiện tại. |
| CR-02 | Nút không đủ điều kiện chỉ hiện mờ, không có lý do. | Ẩn chuyển bước người dùng không được phép; danh sách chỉ còn các bước chuyển được. |
| CR-03 | Khu vực nút đẩy các tab Tổng quan, Checklist, Bình luận xuống dưới. | Đầu chi tiết tác vụ gọn một hàng; các tab hiện ngay bên dưới. |

## Business Rules

**BR-01 · Vị trí và cách hiển thị**

* Dropdown là một nút có viền ở đầu chi tiết tác vụ, gồm biểu tượng theo loại bước, tên bước hiện tại và mũi tên ▾.
* Cùng hàng với dropdown: mã tác vụ, nút sao chép link, nút chọn dạng mở và nút đóng.
* Áp dụng như nhau cho Sidebar, Modal và Toàn màn hình.
* Không còn hiển thị các nút "→ Chuyển sang …" rời.

**BR-02 · Danh sách lựa chọn**

* Chỉ liệt kê các chuyển bước đi ra từ bước hiện tại, kể cả chuyển bước cấu hình từ "Bất kỳ bước nào". Thứ tự theo cấu hình workflow.
* Mỗi dòng là nhãn bước đích, có biểu tượng và màu theo loại bước. Khi có từ hai chuyển bước cùng tới một bước, hiện thêm tên chuyển bước trước nhãn để phân biệt.
* Dự án chưa cấu hình chuyển bước: liệt kê .
* Không liệt kê bước hiện tại.
* Danh sách dài thì cuộn bên trong dropdown, không đẩy nội dung chi tiết tác vụ.
* Không còn bước nào người dùng được chuyển tới: dropdown vẫn mở được và hiện "Không có bước để chuyển".

**BR-03 · Chuyển bước không được phép**

* Người dùng không thuộc nhóm được bấm của chuyển bước: chuyển bước đó không hiện trong danh sách. 
* Hệ thống vẫn kiểm tra quyền phía hệ thống khi chuyển bước, kể cả khi danh sách đã ẩn lựa chọn.
* Chuyển bước có cài yêu cầu trước khi chuyển trong workflow (ví dụ checklist phải xong, phải có người thực hiện) vẫn hiện trong danh sách dù tác vụ chưa đáp ứng. Hệ thống báo thiếu khi người dùng chọn (BR-04).

**BR-04 · Thực hiện chuyển bước**

Chọn một bước trong dropdown dùng cùng nghiệp vụ chuyển bước như kéo thẻ trên Kanban, theo cài đặt workflow của chuyển bước đó:


1. Hệ thống kiểm tra lại quyền phía hệ thống tại thời điểm chọn. Nếu quyền đã bị thu hồi thì báo không chuyển được, tác vụ giữ nguyên bước.
2. Chuyển bước có cài yêu cầu trước khi chuyển trong workflow và tác vụ chưa đáp ứng: hiện hộp "Chưa thể <tên chuyển bước>" liệt kê mục còn thiếu. Tác vụ giữ nguyên bước.
3. Chuyển bước có cài câu hỏi thêm trong workflow: mở form hỏi thêm. Hủy thì giữ nguyên bước. Điền đủ ô bắt buộc rồi xác nhận mới chuyển.
4. Chuyển bước không cài yêu cầu hay câu hỏi thêm trong workflow, hoặc tác vụ đã đáp ứng yêu cầu và không có câu hỏi: chuyển ngay, không hiện hộp hay form nào. Thành công: dropdown đổi sang tên bước mới, tác vụ sang cột mới trên Kanban. Lịch sử ghi người chọn, tên chuyển bước, bước cũ → bước mới và câu trả lời (nếu có). Tự động hoá gắn với chuyển bước và quy tắc "Tác vụ vào bước" chạy như hiện tại. Hiện thông báo kết quả.

* Chuyển bước không đổi dạng mở, tab đang xem hoặc nội dung đang nhập.
* Dropdown đóng khi chọn xong, bấm ra ngoài hoặc nhấn Esc.

**BR-05 · Bàn phím và trình đọc màn hình**

* Tab tới dropdown; Enter hoặc Space để mở; mũi tên lên/xuống để di chuyển; Enter để chọn; Esc để đóng và trả focus về dropdown.
* Dropdown được đọc là "Chuyển bước, bước hiện tại: <tên bước>".

## Acceptance Criteria

| ID  | Tình huống | Thao tác | Kết quả mong đợi |
|-----|------------|----------|------------------|
| AC-01 | Bước có nhiều chuyển bước | Mở tác vụ ở bước PO BA Tiếp nhận (7 chuyển bước). | Đầu chi tiết tác vụ chỉ có dropdown tên bước, không còn nút "→ Chuyển sang …". Các tab Tổng quan, Checklist, Bình luận hiện ngay bên dưới. |
| AC-02 | Mở dropdown | Bấm vào tên bước. | Danh sách hiện đủ các chuyển bước đi ra từ bước hiện tại, đúng thứ tự cấu hình, mỗi dòng là nhãn bước đích theo màu loại bước. Không có bước hiện tại. |
| AC-03 | Dự án chưa cấu hình chuyển bước | Mở dropdown. | Danh sách hiện "Chuyển sang <tên bước>" cho mọi bước khác bước hiện tại. |
| AC-04 | Không đủ quyền | Người không thuộc nhóm được bấm mở dropdown. | Chuyển bước đó không có trong danh sách. |
| AC-05 | Chuyển thành công | Chọn chuyển bước không cài yêu cầu trước khi chuyển hay câu hỏi thêm trong workflow. | Tác vụ chuyển ngay, không cần thao tác thêm. Dropdown hiện bước mới; tác vụ sang cột mới trên Kanban; lịch sử ghi lại; có thông báo kết quả. |
| AC-06 | Không có bước để chuyển | Mở dropdown khi không còn chuyển bước nào được phép. | Hiện "Không có bước để chuyển". |
| AC-07 | Ba dạng mở | Mở cùng tác vụ ở Sidebar, Modal, Toàn màn hình. | Dropdown hiện và hoạt động như nhau ở cả ba dạng. Chuyển bước không đổi dạng mở hay tab đang xem. |
| AC-08 | Bàn phím   | Tab tới dropdown, Enter, mũi tên, Esc. | Mở, chọn, đóng được bằng bàn phím; đóng xong focus quay về dropdown. |
| AC-09 | Màn hình laptop nhỏ | Mở tác vụ trên laptop 14–15 inch như hiện trạng. | Nội dung Tổng quan, Checklist, Bình luận không bị thu nhỏ hay đẩy khuất vì khu vực chuyển bước. |
| AC-11 | Thiếu yêu cầu | Chọn chuyển bước có cài yêu cầu checklist phải xong trong workflow, khi checklist chưa xong. | Hiện hộp "Chưa thể …" liệt kê mục còn thiếu; tác vụ giữ nguyên bước. |
| AC-12 | Có câu hỏi thêm | Chọn chuyển bước có cài câu hỏi thêm trong workflow. | Form mở. Hủy thì giữ bước. Điền đủ ô bắt buộc rồi xác nhận thì chuyển và lưu câu trả lời vào lịch sử. |
| AC-13 | Kéo thả và dropdown như nhau | Kéo thẻ trên Kanban sang bước đích của AC-05, AC-11, AC-12. | Kết quả giống hệt khi chọn bước đó trong dropdown. |

## User Interface

Theo wireframe chi tiết tác vụ trong [Gopany – Dự án và Tác vụ (bản hoàn chỉnh)](https://claude.ai/artifact/CcJxkrZWr8TNF648VFi7Uk).

* Đầu chi tiết tác vụ một hàng: biểu tượng loại bước · dropdown tên bước ▾ · mã tác vụ · sao chép link · chọn dạng mở · đóng.
* Dropdown mở thành danh sách ngay dưới tên bước, đè lên nội dung, không đẩy nội dung xuống.
* Mỗi dòng là nhãn bước đích có biểu tượng và màu theo loại bước. Rê chuột hoặc dùng phím mũi tên thì dòng được làm nổi. Chuyển bước không được phép không hiện.
* Các tab Tổng quan, Checklist, Bình luận nằm ngay dưới đầu chi tiết tác vụ.
* Hộp "Chưa thể …" và form hỏi thêm chỉ hiện khi chuyển bước có cài yêu cầu trước khi chuyển hoặc câu hỏi thêm trong workflow; dùng chung cho dropdown và kéo thả.

## User Flow

\[embedded content: Luồng chuyển bước qua dropdown hoặc kéo thả · 3 điểm rẽ\]

Chuyển bước không đủ quyền bị ẩn khỏi danh sách; với chuyển bước có cài trong workflow, thiếu yêu cầu hoặc hủy form hỏi thêm thì tác vụ giữ nguyên bước; không cài thì chuyển ngay. Kéo thẻ trên Kanban đi qua cùng luồng này.

## User Story

| User Story | Người dùng | Tiêu chí |
|------------|------------|----------|
| Xem tác vụ không bị che | Là thành viên dự án, tôi muốn đầu chi tiết tác vụ gọn để đọc mô tả, checklist, bình luận trên laptop nhỏ. | AC-01, AC-09 |
| Chuyển bước nhanh | Là thành viên dự án, tôi muốn chọn bước tiếp theo từ một dropdown tại tên bước. | AC-02, AC-03, AC-05, AC-07, AC-08, AC-13 |
| Chỉ thấy bước được phép | Là thành viên dự án, tôi muốn danh sách chỉ có các bước tôi được chuyển tới, và được báo khi còn thiếu yêu cầu. | AC-04, AC-06, AC-11, AC-12 |

## Definition of Done

* Đầu chi tiết tác vụ không còn các nút "→ Chuyển sang …" rời ở cả 3 dạng mở.
* Dropdown liệt kê đúng chuyển bước theo workflow, chỉ hiện bước người dùng được phép chuyển.
* Dropdown và kéo thả trên Kanban dùng chung nghiệp vụ chuyển bước: yêu cầu trước khi chuyển, form hỏi thêm, lịch sử và tự động hoá chạy theo cài đặt workflow.
* Dùng được bằng bàn phím và trình đọc màn hình.
* Các tình huống  được nghiệm thu.

## Change Log

| Version | Date | Người thay đổi | Nội dung |
|---------|------|----------------|----------|
|         |      |                |          |
|         |      |                |          |
|         |      |                |          |