# 12 New Request — Ticket hỗ trợ giữa Gopany và công ty khách

| Trường | Giá trị |
|--------|---------|
| Feature | Ticket hỗ trợ giữa Gopany và công ty khách. |
| ID     | NR-SUPPORT-01 |
| Date   | 31/10/2026, múi giờ Asia/Saigon. |
| Status | Đã merge vào `dev` ngày 31/10/2026: hrm-api MR !4975 và gopany-operation-fe-v2 MR !3320. Cùng ngày đã chạy migration và `support:install` trên môi trường Test, công ty nhà là GOPANY COMPANY LIMITED (id 38). Chưa nghiệm thu. |
| Version | 1.0.0   |
| Module | Hỗ trợ / Chăm sóc khách hàng / Cài đặt / Workflow / Thông báo / Goni. |
| Written by | Codex. Người đọc chính là BA và Tester. |

Đọc cùng [tài liệu Dev](https://docs.gopany.tech/doc/13-dev-kien-truc-ticket-ho-tro-khach-hang-ABQzSQFYJa) và [tài liệu DevOps](https://docs.gopany.tech/doc/14-devops-trien-khai-ticket-ho-tro-khach-hang-Y8ShF1SlMu). Tài liệu này tập trung vào nghiệp vụ, hành vi giao diện và các ca kiểm thử.

Nguồn thực thi được ưu tiên hơn plan, báo cáo và thiết kế. Bản đọc backend có HEAD `356490091`; bản đọc web có HEAD `6cfe98d9c`. Đây là commit của worktree được giao, không khẳng định là merge commit hay bản đang chạy trên dev.

| Ký hiệu nguồn | Gốc đường dẫn và tài liệu đối chiếu |
|---------------|-------------------------------------|
| BE            | [hrm-api/source](https://gitlab.gopany.tech/web/hrm-api/-/blob/dev/source/). Đường dẫn BE trong tài liệu tính từ thư mục này; workflow nằm trong hrm-api, dưới `src/Workflow/`. |
| FE            | [gopany-operation-fe-v2/source](https://gitlab.gopany.tech/web/gopany-operation-fe-v2/-/blob/dev/source/). Đường dẫn FE tính từ thư mục này. |
| Plan          | Kế hoạch ticket hỗ trợ (`../../plans/261030-0508-ticket-ho-tro-khach-hang/plan.md`), các phase 01–03 và thư mục `design/` cùng cấp. |
| Báo cáo       | Backend (`../../plans/261030-0508-ticket-ho-tro-khach-hang/reports/phase-01-ket-qua.md`) và web, gồm phần khớp API cập nhật (`../../plans/261030-0508-ticket-ho-tro-khach-hang/reports/phase-02-03-ket-qua.md`). |
| Tài liệu kỹ thuật nguồn | [Support.md](https://gitlab.gopany.tech/web/hrm-api/-/blob/dev/docs/Workflow/Support.md) và [HrmBridge.md](https://gitlab.gopany.tech/web/hrm-api/-/blob/dev/docs/Workflow/HrmBridge.md). |

## 1. Business Context & Objectives — Bối cảnh và mục tiêu

Công ty khách gửi yêu cầu hỗ trợ ngay trong app, theo dõi trao đổi và kết quả xử lý tại một ticket. Đội Gopany tiếp nhận tập trung, phân công, ưu tiên và xử lý theo quy trình; khách chỉ thấy thông tin phù hợp với phía khách. BA dùng tài liệu này để chốt hành vi; Tester dùng để chuẩn bị dữ liệu, kiểm giao diện, API, quyền và các mốc thời gian.

| Thuật ngữ | Ý nghĩa |
|-----------|---------|
| Công ty nhà | Công ty Gopany được xác định bằng `SUPPORT_HOME_COMPANY_ID`; là nơi đặt dự án và đội xử lý ticket. |
| Công ty khách | Công ty sở hữu ticket qua `customer_company_id`. Nhân viên công ty khách không xử lý ticket của công ty khác. |
| Ticket    | Yêu cầu có mã riêng, mặc định dạng `HT-1001`; gắn với một tác vụ trong dự án **Hỗ trợ khách hàng** và một hội thoại `support`. Mã tác vụ theo key dự án, mặc định `CSKH-`, khác mã ticket. |
| Bước nội bộ / trạng thái khách thấy | Bước của tác vụ phục vụ đội xử lý; trạng thái khách thấy là tên và mã nhóm được ánh xạ riêng. Nhiều bước nội bộ có thể cùng một trạng thái khách thấy. |
| Hội thoại với khách | Trao đổi mà người mở, người theo dõi, quản trị công ty khách và người Gopany có quyền xử lý được xem. |
| Ghi chú nội bộ | Tin trong chat của tác vụ ticket, tách khỏi hội thoại với khách. Task kỹ thuật liên kết cũng là thông tin nội bộ. |
| SLA       | Hai thời hạn: phản hồi đầu tiên của người xử lý và xử lý xong. Thời gian tính theo lịch hỗ trợ, mức ưu tiên và ghi đè theo loại gói. |
| Goni      | Có thể trả lời tự động sau khi mở ticket hoặc gợi ý cho người xử lý. Tin tự động của Goni không hoàn tất SLA phản hồi đầu tiên. |

## 2. Scope of Work — Phạm vi

**Trong phạm vi:** web phía khách gồm tạo, danh sách, chi tiết, trả lời, đóng, mở lại, đánh giá và đánh dấu đã đọc; web phía Gopany gồm hàng chờ, tạo thay khách, nhận xử lý, giao người, đổi bước/loại/ưu tiên, trả lời, ghi chú nội bộ, nối hoặc tạo task kỹ thuật, gợi ý Goni và SLA. Trang **Cài đặt › Chăm sóc khách hàng › Ticket** quản lý cấu hình dùng chung. Phạm vi tích hợp gồm thông báo HRM, realtime hội thoại, nhắc khách và tự đóng theo lịch; việc chuyển thiết lập Hội thoại vào Cài đặt được kiểm hồi quy về đường vào và quyền.

**Ngoài phạm vi:** mobile, thông báo email, nhập ticket từ kênh khác, báo cáo thống kê ticket chuyên biệt, khách hỗ trợ lẫn nhau và thay đổi nghiệp vụ Omnichannel. Bốn chỉ số trên danh sách khách vẫn thuộc phạm vi. Không bổ sung vào đặc tả các chức năng chưa có như xoá ticket, sửa tiêu đề sau tạo, quản lý người theo dõi sau tạo hoặc tải tiếp lịch sử ngay trong màn ticket.

## 3. Actors — Vai trò

| Vai trò | Trách nhiệm và phạm vi |
|---------|------------------------|
| Người mở ticket | Nhân viên công ty khách có quyền tạo mới, hoặc người được Gopany chọn khi tạo thay. |
| Người theo dõi | Nhân viên cùng công ty khách được chọn lúc tạo; xem và thao tác trên ticket theo trạng thái. |
| Quản trị công ty khách | Xem mọi ticket của chính công ty, kể cả không mở hoặc theo dõi; được tạo mới và thực hiện hành động phía khách. |
| Nhân viên khách không liên quan | Không xem được ticket của đồng nghiệp nếu không phải người mở, người theo dõi hoặc quản trị. Quyền tạo mới không cấp quyền xem mọi ticket. |
| Người xử lý Gopany | Phiên thuộc công ty nhà, có `support_ticket.handle`; xử lý ticket của mọi công ty khách, không chỉ ticket được giao cho mình. |
| Người thiết lập Gopany | Phiên thuộc công ty nhà, có `support_ticket.settings`; quyền thiết lập độc lập với quyền xử lý. |
| Quản trị công ty nhà | Có quyền xử lý và thiết lập theo kiểm tra admin; không dùng luồng tạo ticket phía khách. |
| Hệ thống và Goni | Hệ thống thực hiện chuyển bước tự động, nhắc và tự đóng; Goni thực hiện phần trả lời/gợi ý khi đủ điều kiện. |

## 4. Preconditions — Điều kiện trước khi dùng


1. Môi trường kiểm thử có bản backend và web tương ứng; đã áp dụng migration quyền `database/migrations/2026_10_30_000001_add_support_ticket_permissions.php` và migration workflow `database/migrations/workflow/2026_10_30_000008_create_support_tables.php`.
2. DevOps đã cấu hình `SUPPORT_HOME_COMPANY_ID`, chạy `support:install` và xác nhận dự án hỗ trợ ở chế độ `custom`. Lệnh cài đặt tạo dữ liệu mặc định, chạy lại không tạo trùng các mục đã có và giữ cấu hình danh mục đã sửa; lệnh cũng đặt lại dự án được dùng về `custom`.
3. Công ty nhà đã bật `workflow_rules`. Cài ticket không tự bật công tắc này. Các chuyển bước của ticket còn chịu quy tắc Workflow; cấu hình chỉ có trong cơ sở dữ liệu chưa đủ chứng minh chuyển bước hoạt động.
4. Phiên đăng nhập chọn đúng công ty; dữ liệu nhân viên đã đồng bộ. Quyền `support_ticket.create`, `support_ticket.handle`, `support_ticket.settings` được cấp và thông tin quyền của phiên đã làm mới.
5. Ca theo lịch cần scheduler workflow hoạt động; `support:process-tickets` chạy mỗi giờ. Ca Goni cần worker hàng đợi `goni-agent`, `GONI_AGENT_ENABLED` và cấu hình cho Goni tham gia dự án của công ty nhà. Ca realtime cần kênh người dùng và dịch vụ realtime hoạt động.
6. Chuẩn bị công ty nhà H, hai công ty khách A/B; quản trị A, người mở A1, người theo dõi A2 không có quyền tạo, người A3 không liên quan; hai người xử lý H1/H2; người H chỉ có quyền thiết lập và người H không có quyền ticket. Dùng tên vai trò và dữ liệu thử, không ghi thông tin liên hệ cá nhân.
7. Chuẩn bị ticket theo từng bước, có/không có người phụ trách, đủ các mức ưu tiên, tài liệu đính kèm thử, task kỹ thuật cùng/khác công ty, lịch nghỉ và gói có/không có ghi đè. Ca thời gian dùng đồng hồ kiểm thử hoặc dữ liệu dựng sẵn trong môi trường cô lập; mốc ngày giờ bên dưới đều theo Asia/Saigon. Code dùng `Asia/Ho_Chi_Minh`, tương ứng giờ Việt Nam UTC+07:00.

Lần viết tài liệu này chỉ đọc nguồn và kiểm tĩnh tài liệu; không chạy ứng dụng, Docker, test có DB, API thật, SSH hoặc lệnh cài đặt/lịch chạy.

## 5. User Interface — Giao diện

### 5.1. Đường vào và phân biệt hai phía

| Màn hình | Đường dẫn web | Nội dung theo code |
|----------|---------------|--------------------|
| Danh sách khách | `/support`    | Nhóm menu **Hỗ trợ**, mục **Hỗ trợ từ Gopany**. Badge là số ticket chờ khách phản hồi trong phạm vi người dùng xem được. |
| Tạo ticket khách | `/support/new` | Nút **Mở ticket mới** chỉ hiện khi `canCreate`. Mở trực tiếp mà không được phép hiện thông báo tại trang. |
| Chi tiết khách | `/support/[code]` | Hội thoại, hoạt động, thuộc tính, thời gian hỗ trợ và đánh giá khi ở trạng thái phù hợp. |
| Hàng chờ Gopany | `/customer-support/tickets` | Menu **Chăm sóc khách hàng › Ticket khách hàng**, cần quyền xử lý. Badge là số ticket chưa nhận. |
| Chi tiết Gopany | `/customer-support/tickets/[code]` | Hội thoại với khách ở giữa; thuộc tính, SLA, ghi chú, task kỹ thuật và công ty ở cột phải. |
| Thiết lập Ticket | `/settings/customer-support/tickets` | **Cài đặt › Công ty › Chăm sóc khách hàng › Ticket**, cần quyền thiết lập. |
| Thiết lập Hội thoại | `/settings/customer-support/conversations` | Gom các phần liên kết tài khoản, thẻ, tin nhắn mẫu và tài khoản ngân hàng; giữ quyền của từng phần. |

Công ty nhà nhận `support/meta.enabled=false`, không có menu Hỗ trợ phía khách. Mở trực tiếp `/support` hiện **Công ty này không dùng Hỗ trợ từ Gopany**. Phía khách bị loại quyền xử lý/thiết lập khỏi danh sách resource của phiên, kể cả quản trị công ty khách. Thiếu quyền xử lý hoặc thiết lập bị chặn ở route web; API vẫn kiểm lại. URL cũ `/customer-support/setting` và các đường con chuyển hướng 307 sang thiết lập Hội thoại.

### 5.2. Danh sách và form tạo phía khách

Danh sách có bốn chỉ số **Đang mở**, **Cần anh/chị phản hồi**, **Đã xử lý tháng này**, **Phản hồi đầu tiên** trung bình 30 ngày qua. Có tìm theo mã/tiêu đề, lọc trạng thái khách thấy, sắp xếp mới cập nhật/mới mở/ưu tiên, phân trang, hai kiểu xem **Danh sách** và **Bảng**. Các dòng nhóm theo trạng thái; **Đã đóng** và **Đã huỷ** mặc định thu gọn, tự mở khi lọc đúng nhóm. Số dòng trong nhóm phản ánh trang hiện tại; các chỉ số phản ánh toàn bộ tập ticket người xem có quyền, không thay đổi theo tìm kiếm/bộ lọc.

Form tạo gồm loại yêu cầu, tiêu đề, mô tả có định dạng, ô bổ sung bắt buộc theo loại, ưu tiên, tệp và người theo dõi cùng công ty. Loại đầu tiên được chọn khi chưa có lựa chọn; đổi loại dùng ưu tiên mặc định nếu mức đó nằm trong danh sách được chọn, nếu không thì giữ mức hiện tại hợp lệ hoặc lấy mức đầu tiên. Tệp được tải lên trước khi gửi body tạo ticket. Tạo thành công chuyển tới chi tiết theo mã trả về.

Web giới hạn tiêu đề 191 ký tự; API kiểm từ 3 đến 255 ký tự. Form web kiểm rỗng, nên tiêu đề chỉ 1–2 ký tự có thể tới backend rồi bị từ chối. Mô tả/tin trả lời dùng trình soạn có định dạng, hỗ trợ chèn khối và gửi nhanh bằng phím tắt; nội dung hiển thị qua bộ lọc HTML. Cột **Goni có thể giúp ngay** chỉ hiện khi loại bật Goni, hiện lời giới thiệu chứ chưa có bài hướng dẫn gợi ý theo nội dung đang nhập.

Tệp đính kèm qua nút chọn tệp giới hạn 10 tệp, ảnh tối đa 2 MiB, tệp khác được phép tối đa 5 MiB, tổng tối đa 15 MiB theo hàm kiểm tệp dùng chung. Khi chọn vượt số chỗ còn lại, web chỉ xét số tệp vừa chỗ. Giới hạn này khác API ticket nhận tối đa 20 mã media; không dùng giới hạn 20 MB mỗi tệp trong thiết kế HTML làm kỳ vọng.

### 5.3. Chi tiết phía khách

Đầu trang có mã, sao chép liên kết, **Mở lại ticket** và **Đóng ticket** theo cờ backend. Nút đóng mở hộp xác nhận. Khi chờ khách, có dải nhắc và nút **Trả lời** cuộn tới ô soạn. Tab **Trao đổi** xếp tin và sự kiện công khai theo thời gian; tab **Hoạt động** chỉ hiện sự kiện. Phản hồi thành công xoá bản nháp/tệp đang soạn; lỗi giữ nội dung để xử lý lại.

Cột phải hiện trạng thái khách thấy, ưu tiên, loại, người mở, người theo dõi, người phụ trách và thời điểm mở. **Thời gian hỗ trợ** trình bày cam kết, đã phản hồi/xử lý và tạm dừng; không có chip `over/soon` như Gopany. Nếu đã quá hạn trước khi dừng, nhãn phần còn lại vẫn có thể nói **Đã quá hạn khi tạm dừng**. Khung **Đánh giá hỗ trợ** xuất hiện ở `resolved` hoặc `closed`; cho chọn 1–5 sao và góp ý khi `canRate=true`.

Trang chi tiết không có điều khiển sửa loại, ưu tiên, người theo dõi hoặc nội dung tạo ban đầu. API có trả `extra`, nhưng bộ chuẩn hoá dữ liệu của hai màn chi tiết hiện không đưa các ô bổ sung này ra giao diện; đây là giới hạn cần chốt ở mục 15.

### 5.4. Hàng chờ và xử lý phía Gopany

Hàng chờ mặc định mở tab **Của tôi** trên web; API không truyền tab mặc định là **Tất cả đang mở**. Năm tab gồm **Của tôi**, **Chưa nhận**, **Sắp quá hạn**, **Quá hạn**, **Tất cả đang mở**. Có lọc công ty/loại, tìm mã/tiêu đề, sắp xếp và nhóm theo bước nội bộ. Ô tìm ghi **Tìm mã, tiêu đề, công ty**, nhưng backend chỉ tìm mã/tiêu đề; tìm công ty phải dùng bộ lọc công ty. Hàng chưa có người có nút **Nhận**.

**Tạo ticket thay khách** mở hộp chọn công ty trước, sau đó chọn người mở thuộc công ty đó, loại, tiêu đề, mô tả, ưu tiên và ô bổ sung. Web không có tệp/người theo dõi trong hộp này và loại có ô tệp bắt buộc bị ẩn. Tạo xong chuyển tới màn xử lý. Danh sách ưu tiên lấy từ `support/meta` của phiên Gopany, chưa theo công ty vừa chọn; có thể đổi sang Khẩn cấp sau khi tạo ở màn xử lý.

Màn xử lý có dải nhắc **Khách hàng thấy mọi tin trong khung này...**, khung gợi ý Goni với **Dùng gợi ý**/**Bỏ qua**, và ô **Trả lời khách hàng**. **Dùng gợi ý** điền nội dung vào bản nháp, chưa gửi khách. Ô **Chuyển sang Chờ khách phản hồi** mặc định được chọn khi bước đích này được phép và ticket chưa ở bước đó. Gửi mà bỏ chọn chỉ trả lời; không tự rời bước chờ khách hiện có.

Hai nút nhanh **Chuyển đội kỹ thuật** và **Đã xử lý** hiện theo lựa chọn bước được backend cho phép. Cột phải cho đổi bước, phụ trách, ưu tiên, loại; mỗi lần chọn gửi riêng một cập nhật. Bước `closed` mặc định không cho người xử lý chọn. Ô soạn phía Gopany hiện vẫn có ở ticket đã đóng/huỷ; backend từ chối gửi với 43002. Ghi chú nằm trong khung riêng **Chỉ Gopany thấy**. Nút **Tạo hoặc nối task kỹ thuật** cần thêm quyền vào module Công việc; mở task theo mã qua `/browse/[code]` còn chịu quyền task.

### 5.5. Thiết lập

Trang gồm **Quy trình**, **Mức ưu tiên và SLA mặc định**, **Ghi đè theo gói dịch vụ**, **Giờ làm việc**, **Tự đóng và nhắc khách**, **Đánh giá hài lòng**, **Goni trả lời tự động**.

| Nhóm | Hành vi ghi và giới hạn giao diện |
|------|-----------------------------------|
| Sửa quy trình | Đổi tên nội bộ, tên khách thấy, loại bước và đồng hồ Chạy/Dừng của các bước có sẵn; **Lưu quy trình** lưu riêng ngay. Web chưa cho thêm/xoá/sắp xếp bước, sửa mã nhóm khách hoặc danh sách người được chuyển. |
| Quản lý loại | Đổi tên, mô tả, ưu tiên mặc định, bật/tắt, các ô bắt buộc chữ/tệp; thêm loại mới. Loại đã lưu chỉ được tắt trên web; nút xoá chỉ dành cho loại vừa thêm trong lần mở hộp. **Lưu loại** lưu riêng ngay. |
| Mức ưu tiên | Đổi thời hạn phản hồi/xử lý bằng phút, giờ hoặc ngày và công tắc **Khách được chọn**. Web không có thao tác thêm/xoá/đổi tên mức ở bảng này. |
| Ghi đè theo gói | Thêm/sửa/bỏ ghi đè cho `free`, `basic`, `expand`, `custom`; hệ số 0,1–10, hỗ trợ 24/7 và quyền chọn Khẩn cấp. **Xong** mới cập nhật bản nháp của trang. |
| Giờ làm việc | Chọn ngày trong tuần, giờ bắt đầu/kết thúc cùng ngày và ngày nghỉ thêm. **Áp dụng** mới cập nhật bản nháp; lịch nghỉ HRM của công ty nhà được dùng thêm khi tính SLA. |
| Số ngày | Tự đóng và mở lại tối đa 365 ngày; nhắc tối đa 90 ngày. Web dùng công tắc; tắt gửi số 0. Ngày của các cửa sổ này là ngày lịch, khác ngày quy đổi SLA. |
| Đánh giá và Goni | Bật/tắt đánh giá, số ngày sửa 0–60; bật/tắt Goni và chọn loại áp dụng. Goni chưa kết nối vẫn lưu được cấu hình; web yêu cầu ít nhất một loại nếu bật Goni. |
| Lưu toàn trang | **Lưu thay đổi** lưu bản nháp các mục chung; **Hủy** bỏ bản nháp này. Không hoàn tác quy trình hoặc loại đã được lưu trong hộp riêng. Nút lưu bị khoá khi chưa đổi, đang ghi hoặc dữ liệu không hợp lệ. |

Nguồn giao diện: FE `src/features/support-ticket/components/{customer,agent,settings}/`, `hooks/`, `utils/{parse-support,parse-settings,ticket-form,ticket-grouping}.ts`; `src/features/menu/{hooks/use-nav-items,utils/with-support-menu}.ts`, `src/constants/{protected-routes,legacy-redirects}.ts`, `src/features/setting/constants/setting-menu.ts`, `src/utils/file-validation.ts`. Thiết kế trong `design/*.dc.html` chỉ dùng để đối chiếu, không lấy số liệu minh hoạ làm dữ liệu thật.

## 6. Functional Requirements — Yêu cầu chức năng

| Mã  | Yêu cầu theo hành vi hiện tại |
|-----|-------------------------------|
| FR-01 | Hệ thống phân biệt công ty nhà và công ty khách, dựng menu và kiểm quyền ở cả web/API. |
| FR-02 | Khách có quyền tạo được mở ticket với loại, tiêu đề, mô tả, ưu tiên, ô bắt buộc, tệp và người theo dõi hợp lệ. |
| FR-03 | Mỗi ticket mới có mã riêng, tác vụ ở dự án hỗ trợ, hội thoại với khách và tin đầu chứa mô tả; không nhận người theo dõi hoặc media khác công ty khách. |
| FR-04 | Danh sách khách chỉ trả ticket có quyền xem, hỗ trợ tìm kiếm, lọc, sắp xếp, phân trang và các chỉ số trong cùng phạm vi quyền. |
| FR-05 | Chi tiết khách trình bày hội thoại, hoạt động công khai, thuộc tính và thời gian hỗ trợ; không trả dữ liệu nội bộ. |
| FR-06 | Khách trả lời bằng nội dung, tệp hoặc cả hai; khi chờ khách hoặc đã xử lý còn hạn, hệ thống đưa về Đang xử lý nếu quy tắc chuyển bước cho phép. |
| FR-07 | Khách đóng ticket theo trạng thái hiện tại, mở lại ticket đã xử lý/đã đóng trong hạn và đánh giá theo cửa sổ cho phép. |
| FR-08 | Hệ thống ghi mốc đọc riêng từng người; hai màn chi tiết gọi đánh dấu đã đọc khi mở và khi có mục cuối mới trong luồng. |
| FR-09 | Gopany xem hàng chờ nhiều công ty với năm tab, số đếm, bộ lọc, nhóm bước và chip SLA. |
| FR-10 | Gopany tạo ticket thay người thuộc công ty khách, có kiểm phạm vi người mở và ghi sự kiện tạo thay. |
| FR-11 | Người xử lý nhận ticket chưa có người; ticket Mới chuyển Đang xử lý. Đã có người khác nhận thì cần đổi phụ trách thay vì nhận lại. |
| FR-12 | Gopany đổi người phụ trách, loại, ưu tiên và bước; backend kiểm dữ liệu, quyền và quy tắc Workflow khi ghi. |
| FR-13 | Trả lời của người xử lý ghi phản hồi đầu tiên một lần; tự nhận ticket nếu chưa có phụ trách và có thể chuyển sang chờ khách. |
| FR-14 | Gopany thêm/xem ghi chú nội bộ trong chat tác vụ riêng; ghi chú không tính là trả lời khách. |
| FR-15 | Gopany nối task kỹ thuật có quyền xem hoặc tạo task trong dự án công ty nhà; thông tin liên kết chỉ dành cho Gopany. |
| FR-16 | Goni trả lời tự động sau tạo khi bật đúng loại và dùng được; lỗi hoặc không trả lời được vẫn giữ ticket cho đội hỗ trợ. |
| FR-17 | Goni có thể gợi ý bản nháp cho người xử lý; chỉ khi người xử lý bấm gửi mới thành tin trả lời của người đó. |
| FR-18 | SLA có hai đồng hồ tính theo lịch hỗ trợ, ưu tiên và ghi đè theo gói; dừng/chạy lại theo bước và tính lại thời hạn còn lại khi đổi ưu tiên. |
| FR-19 | Lịch chạy đồng bộ bước tác vụ, tự đóng ticket đã xử lý và nhắc ticket chờ khách theo cấu hình. |
| FR-20 | Thông báo hỗ trợ đến đúng nhóm người nhận và mở đúng màn ticket theo phía nhận. |
| FR-21 | Tin hội thoại cập nhật qua kênh riêng từng người có liên quan; web tải lại chi tiết khi nhận sự kiện đúng hội thoại. |
| FR-22 | Người có quyền thiết lập quản lý quy trình và loại; giữ các mã bước bắt buộc và ràng buộc dữ liệu đang được dùng. |
| FR-23 | Người có quyền thiết lập quản lý SLA, gói, giờ làm việc, ngày nghỉ, tự đóng, nhắc, mở lại, đánh giá và Goni. |
| FR-24 | Màn hình thể hiện tải/rỗng/lỗi; lỗi nghiệp vụ hiển thị tại chỗ, 404 hiện không tìm thấy; quyền thiết lập Hội thoại và chuyển hướng đường cũ tiếp tục hoạt động. |

## 7. Non-functional Requirements — Yêu cầu phi chức năng

* Phân tách dữ liệu phải được kiểm bằng response và sự kiện realtime, không chỉ bằng việc ẩn thành phần giao diện. Resource khách dùng danh sách trường cho phép; các loại chat khác vẫn giữ kiểm tra cùng công ty.
* Nội dung có định dạng được lọc phía server và khi hiển thị ở web. Không sinh thẻ/liên kết task nội bộ khi khách gõ mã task vào hội thoại hỗ trợ.
* Thao tác tạo và cập nhật chính dùng transaction; lỗi chuyển bước phía Gopany hoàn tác phần đang ghi trong thao tác. Ngoại lệ giữ tin khách khi chuyển bước bị Workflow chặn được nêu ở BR-11.
* API dùng thời điểm ISO 8601 với offset; giao diện định dạng giờ Việt Nam. Không dùng múi giờ máy Tester để suy lại hạn SLA.
* Code gom sự kiện chat liên tiếp trước khi tải lại trong 600 ms; badge menu hỏi lại theo chu kỳ 60 giây. Đây là cấu hình client, không phải cam kết thời gian phản hồi đầu cuối. Chưa có chỉ tiêu hiệu năng hoặc tải đồng thời được nghiệm thu trong nguồn bàn giao.
* Không coi lỗi Goni hoặc lỗi gửi thông báo là thất bại của ticket đã lưu. Hành vi mất kết nối realtime, tranh chấp trên MySQL và chất lượng Goni cần được ghi nhận bằng kiểm tích hợp riêng.

## 8. Activity Diagram — Luồng hoạt động

Sơ đồ thể hiện luồng mặc định. Chuyển bước vẫn phải qua quyền tác nhân của bước đích và quy tắc Workflow; không biểu diễn toàn bộ các đường mà Gopany có thể cấu hình thêm.

```mermaid
flowchart TD
    A[Khách có quyền tạo hoặc Gopany tạo thay] --> B[Kiểm loại, dữ liệu, người và tệp]
    B --> C[Ticket Mới: khách thấy Đã tiếp nhận]
    C --> G{Goni bật đúng loại và dùng được?}
    G -->|Có, trả lời được| H[Đăng tin Goni; SLA phản hồi đầu vẫn chạy]
    G -->|Không hoặc có lỗi| D[Hàng chờ Gopany]
    H --> D
    C --> D
    D --> E[Nhận hoặc trả lời; Đang xử lý]
    E --> F[Chuyển đội kỹ thuật; khách vẫn thấy Đang xử lý]
    F --> E
    E --> W[Chờ khách phản hồi; tạm dừng SLA]
    W -->|Khách trả lời, chuyển bước được phép| E
    W -->|Đủ số ngày, một lần mỗi chu kỳ| N[Nhắc khách]
    N --> W
    E --> R[Đã xử lý; mở đánh giá và hạn mở lại]
    R -->|Khách trả lời hoặc mở lại trong hạn| E
    R -->|Khách đóng hoặc lịch tự đóng| X[Đã đóng]
    X -->|Khách mở lại trong hạn còn lại| E
    C -->|Khách đóng| Y[Đã huỷ]
    E -->|Khách đóng hoặc Gopany huỷ| Y
    W -->|Khách đóng| Y
    R --> T[Đánh giá 1–5 sao khi được bật]
    X --> T
```

## 9. Business Rules — Quy tắc nghiệp vụ

### 9.1. Quyền, dữ liệu và vòng đời

| Mã  | Quy tắc |
|-----|---------|
| BR-01 | `support_ticket.handle` và `support_ticket.settings` chỉ có hiệu lực ở công ty nhà. Admin công ty khách không vượt ranh giới này; công ty nhà không tạo qua API khách. |
| BR-02 | Quản trị khách xem mọi ticket có `customer_company_id` là công ty phiên. Nhân viên khác chỉ xem ticket mình mở hoặc theo dõi. Khách có quyền xem được dùng các hành động trả lời/đóng/mở lại/đánh giá theo trạng thái; không cần giữ quyền tạo mới để thao tác trên ticket đã có. |
| BR-03 | Mã ticket được cấp từ bộ đếm có khoá và cột mã duy nhất; tiền tố mặc định `HT-`, bộ đếm khởi tạo 1000 nên mã đầu mặc định `HT-1001`. Không giả định môi trường đã có dữ liệu còn bắt đầu ở mã này. |
| BR-04 | Tiêu đề API dài 3–255 ký tự; mô tả bắt buộc, tối đa 10.000 ký tự; `extra` tối đa 20 giá trị chữ, mỗi giá trị tối đa 2.000 ký tự. Chỉ ô chữ của loại hiện tại được lưu; ô tệp bắt buộc cần ít nhất một media hợp lệ trong danh sách đính kèm. |
| BR-05 | API tạo/trả lời nhận tối đa 20 media, tạo nhận tối đa 20 người theo dõi. Người dùng truyền bằng UID dạng chuỗi số hoặc giá trị tương ứng, không dùng staff ID nội bộ. Người theo dõi phải thuộc công ty khách; người mở không được lưu lặp làm người theo dõi. Media phải thuộc công ty người gửi; tạo thay khách kiểm media theo công ty khách. |
| BR-06 | Khách chọn mức có `customerSelectable=true`, hoặc `urgent` khi gói cho phép. Khi API bỏ hẳn ưu tiên, mặc định của loại còn có ngoại lệ được chấp nhận dù không cho khách chọn trực tiếp. API tạo thay khách không bị giới hạn ưu tiên như khách; web vẫn dùng danh sách meta nên hẹp hơn API. |
| BR-07 | `closed` và `canceled` là bước kết thúc theo mã, không suy từ `stepType=done`. `resolved` vẫn cho một số thao tác, nhưng bị loại khỏi hàng chờ đang mở. Trạng thái của khách dựa trên `customerKey/customerName`, không nhận tên bước nội bộ. |
| BR-08 | Nhận ticket chưa có người gán người gọi làm phụ trách và người thực hiện tác vụ; chỉ bước `new` tự sang `in_progress`. Nhận lại bởi chính người đang phụ trách không tạo lần gán mới; người khác nhận bị 43007. |
| BR-09 | Người có quyền xử lý được sửa mọi ticket trong hàng chờ, không chỉ ticket của mình. UID phụ trách phải thuộc công ty nhà; API cho `assigneeId=null` để bỏ giao. Đổi loại không tự đổi ưu tiên và không kiểm lại các ô bắt buộc của loại mới. Không có chốt chung cấm PATCH, ghi chú hoặc nối task chỉ vì ticket đã đóng. |
| BR-10 | Người xử lý gửi tin khi ticket chưa kết thúc; nếu chưa có phụ trách thì tự nhận. Tin đầu qua luồng trả lời người xử lý ghi `first_responded_at` một lần. Ticket Mới sang Đang xử lý; `setWaiting=true` tiếp tục chuyển Chờ khách phản hồi. Chuyển bị chặn thì hoàn tác thao tác trả lời phía Gopany. |
| BR-11 | Khách nhắn khi `waiting_customer` hoặc `resolved` trong hạn sẽ yêu cầu chuyển `in_progress`. Nếu `TaskTransitionService` ném `TransitionDeniedException` thì tin vẫn lưu, trả thành công, ticket giữ bước cũ và ghi log. Đây không phải bảo đảm bỏ qua mọi loại lỗi; lỗi không thuộc ngoại lệ này vẫn có thể làm thao tác thất bại. |
| BR-12 | Gửi lại cùng `clientId`, cùng người và cùng hội thoại trong cửa sổ 24 giờ trả chi tiết hiện tại, không thêm tin nữa. Web sinh ID mới mỗi lần gọi hàm gửi; bấm gửi lại thủ công sau lỗi mạng không được bảo đảm dùng cùng ID. |
| BR-13 | Khách đóng ở `resolved` thì sang `closed`; đóng ở bước chưa kết thúc khác thì sang `canceled`. Hai bước kết thúc không nhận tin mới. Khách không mở lại `canceled`. Người xử lý mặc định được Huỷ nhưng không chuyển thẳng sang Đóng vì bước đích chỉ cho khách/hệ thống. |
| BR-14 | Khách mở lại từ `resolved` hoặc `closed` khi hiện tại không sau `reopen_until`. Vào `resolved` đặt hạn bằng thời điểm đó cộng `reopenDays`; đóng sau đó giữ hạn đã có. Mở lại về `in_progress`, xoá mốc xử lý/đóng/hạn mở lại; phản hồi đầu và đánh giá đã có không bị xoá. |
| BR-15 | Đánh giá mở khi cấu hình bật và mã bước là `resolved`/`closed`. Điểm là số nguyên 1–5, góp ý tối đa 2.000 ký tự. Mỗi ticket có một đánh giá chung; bất kỳ khách có quyền xem đều có thể ghi/sửa khi còn hạn. Hạn sửa tính từ lần chấm đầu, không gia hạn khi sửa; lần chấm đầu chưa bị giới hạn số ngày sau xử lý. |
| BR-16 | Ghi chú nằm trong chat tác vụ riêng. API khách không có `notes`, `links`, `taskId`, bước nội bộ, công ty khác hoặc `internalData`; chỉ lấy sự kiện public. Chuyển giữa hai bước cùng mã trạng thái khách là sự kiện internal. Chat API chung chỉ đọc hội thoại support; gửi qua đường đó bị 422. |
| BR-17 | Nối task có sẵn chỉ nhận task chưa xoá thuộc dự án công ty nhà, có quyền xem và không phải task của ticket. Tạo mới dùng quyền tạo task của Workflow. Nối lại cùng task không tạo thêm dòng liên kết, nhưng vẫn có thể thêm sự kiện nối. Nối task không tự chuyển sang bước Chuyển đội kỹ thuật; task kỹ thuật hoàn tất cũng không có luồng riêng tự hoàn tất ticket. |

Nguồn: BE `src/Workflow/Infrastructure/Support/{SupportPermission,SupportAccess,SupportValidation,TicketCodeGenerator,TicketTransitioner,TicketPresenter,TicketMessages,SupportConversationAccess,TicketEvents}.php`, `src/Workflow/Infrastructure/Support/Catalog/SupportStep.php`; `src/Workflow/Core/Components/Support/Customer/{CreateTicket,Reply,Close,Reopen,Rate}/` và `src/Workflow/Core/Components/Support/Agent/{Claim,Reply,Update,LinkTask}/`; `src/Workflow/Infrastructure/Chat/ChatMessageRepository.php`; `src/Workflow/Presentation/API/Resources/Support/`. FE `src/features/support-ticket/api/{customer-tickets,agent-tickets}.ts` và `src/features/support-ticket/components/agent/agent-ticket-properties.tsx`.

### 9.2. Bước và danh mục ban đầu

Các giá trị dưới là bộ cài mặc định, không phải cấu hình bất biến. Quyền tác nhân trong bảng là quyền vào bước đích; chuyển vẫn chịu kiểm tra Workflow và hành động cụ thể phía khách.

| Mã bước | Tên Gopany | Mã / tên khách thấy | Loại bước | SLA | Tác nhân vào bước mặc định |
|---------|------------|---------------------|-----------|-----|----------------------------|
| `new`   | Mới        | `received` / Đã tiếp nhận | `todo`    | Chạy. | Hệ thống đặt lúc tạo.      |
| `in_progress` | Đang xử lý | `in_progress` / Đang xử lý | `in_progress` | Chạy. | Gopany; khách qua trả lời hoặc mở lại. |
| `waiting_customer` | Chờ khách phản hồi | `waiting_customer` / Cần anh/chị phản hồi | `review`  | Dừng. | Gopany.                    |
| `escalated` | Chuyển đội kỹ thuật | `in_progress` / Đang xử lý | `in_progress` | Chạy. | Gopany.                    |
| `resolved` | Đã xử lý   | `resolved` / Đã xử lý | `done`    | Dừng. | Gopany.                    |
| `closed` | Đóng       | `closed` / Đã đóng  | `done`    | Dừng. | Khách hoặc hệ thống.       |
| `canceled` | Huỷ        | `canceled` / Đã huỷ | `canceled` | Dừng. | Khách hoặc Gopany.         |

Nguồn: BE `src/Workflow/Infrastructure/Support/SupportDefaults.php`, `src/Workflow/Infrastructure/Support/Catalog/SupportStep.php`, `src/Workflow/Core/Components/Support/Install/InstallSupportHandler.php`.

| Loại yêu cầu | Mã  | Ưu tiên mặc định | Ô bổ sung bắt buộc | Goni ban đầu |
|--------------|-----|------------------|--------------------|--------------|
| Báo lỗi      | `bug` | Cao.             | Đường dẫn màn lỗi (`duong_dan_man_loi`), ít nhất một tệp Ảnh chụp (`anh_chup`, kiểu file). Kiểm bắt buộc của ticket chỉ yêu cầu media, không kiểm media đó thật sự là ảnh. | Tắt.         |
| Hỏi cách dùng | `howto` | Thấp.            | Không có.          | Bật.         |
| Tài khoản và quyền | `account` | Trung bình.      | Không có.          | Tắt.         |
| Gói dịch vụ và thanh toán | `billing` | Trung bình.      | Không có.          | Tắt.         |
| Đề xuất tính năng | `feature` | Thấp.            | Không có.          | Tắt.         |
| Dữ liệu      | `data` | Cao.             | Không có.          | Tắt.         |

Nguồn: BE `src/Workflow/Infrastructure/Support/SupportDefaults.php` và `src/Workflow/Core/Components/Support/Customer/CreateTicket/CreateTicketHandler.php`.

### 9.3. SLA, lịch và Goni

| Mức ưu tiên | Phản hồi đầu tiên | Xử lý xong | Khách được chọn lúc cài mới |
|-------------|-------------------|------------|-----------------------------|
| Khẩn cấp (`urgent`) | 60 phút.          | 480 phút.  | Không; trừ khi cấu hình cho phép hoặc gói cho phép. |
| Cao (`high`) | 240 phút.         | 960 phút.  | Có.                         |
| Trung bình (`medium`) | 480 phút.         | 2.400 phút. | Có.                         |
| Thấp (`low`) | 960 phút.         | 4.800 phút. | Có.                         |

Nguồn: BE `src/Workflow/Infrastructure/Support/SupportDefaults.php`, `config/support.php`. Các số là phút làm việc trước hệ số gói.

| Mã  | Quy tắc |
|-----|---------|
| BR-18 | Hai hạn SLA bắt đầu tính từ lúc tạo. Lịch mặc định là 08:00–17:30, thứ Hai–thứ Sáu, liên tục trong khoảng này, không có nghỉ trưa riêng. Loại ngày lễ của công ty nhà và ngày nghỉ thêm. Một "ngày" trong thời lượng SLA bằng 480 phút dù khung làm việc mặc định có 570 phút/ngày. |
| BR-19 | Gói khách được chụp vào ticket khi tạo. Thời hạn của mỗi đồng hồ bằng phút mặc định nhân hệ số gói, làm tròn lên và tối thiểu 1 phút. Gói 24/7 đếm phút liên tục, không bỏ cuối tuần/ngày lễ. Chưa có ghi đè thì hệ số 1, theo giờ làm việc và không tự cho Khẩn cấp. |
| BR-20 | Vào bước có `slaClock=pause` ghi mốc dừng. Rời bước dừng sang chạy thì giữ phần phút làm việc còn lại và tính từ lúc chạy lại. Chưa phản hồi đầu thì dời cả hai hạn; đã phản hồi thì không dời hạn phản hồi đầu. Đã quá hạn lúc dừng thì hạn chạy lại bằng thời điểm chạy lại, không được cấp thời lượng mới. |
| BR-21 | Đổi ưu tiên giữ phần thời gian đã dùng, thay tổng cam kết theo mức mới; chỉ tính lại đồng hồ chưa hoàn tất. Nếu thời gian đã dùng vượt mức mới, hạn về mốc tính hiện tại hoặc mốc dừng. Đổi cấu hình chung không có thao tác cập nhật hàng loạt các hạn đã lưu. |
| BR-22 | Với đồng hồ đang chạy: còn 0 phút trở xuống là `over`; còn dương nhưng dưới 60 phút hoặc dưới 25% cam kết là `soon`; còn lại `ok`. Đúng ngưỡng không thoả điều kiện "dưới". Khi hoàn tất, thời điểm hoàn tất không sau hạn là `met`, sau hạn là `missed`. Đồng hồ chưa hoàn tất của ticket kết thúc là `closed`; chip hoạt động khi đã xong là `done`. |
| BR-23 | Hàng chờ lấy đồng hồ phản hồi đầu cho tới khi có phản hồi, sau đó lấy xử lý xong. Bước `resolved`, `closed`, `canceled` mặc định không nằm trong tập đang mở. Sắp theo SLA đưa hạn có thời gian còn lại thấp nhất lên trước; dừng/xong xuống cuối. Số tab được tính sau lọc công ty/loại/từ khoá, trước lọc tab và phân trang. |
| BR-24 | Chỉ số khách tính trên tập có quyền xem: đang mở không gồm các bước `resolved/closed/canceled`; ưu tiên cao gồm `high/urgent`; cần phản hồi là `waiting_customer`; đã xử lý tháng này theo `resolved_at`; chờ đánh giá là `resolved/closed`, chưa chấm và tính năng đánh giá bật. Trung bình phản hồi lấy tối đa 500 ticket mới nhất được tạo trong 30 ngày qua và đã có phản hồi, tính phút làm việc từ tạo tới phản hồi; không trừ riêng thời gian tạm dừng. |
| BR-25 | `support:process-tickets` mỗi giờ lần lượt đồng bộ bước, tự đóng và nhắc; mỗi nhóm lấy tối đa 200 ứng viên mỗi lượt. Mặc định tự đóng sau 3 ngày ở `resolved`, nhắc sau 2 ngày ở `waiting_customer`; tính từ `step_changed_at`, đạt ngưỡng là đủ điều kiện. Nhắc một lần mỗi chu kỳ vào bước chờ. Số 0 tắt tự đóng/nhắc; không coi đó là thực hiện ngay. |
| BR-26 | Bước tác vụ đổi ngoài luồng ticket được đồng bộ khi đọc chi tiết/thao tác có reconcile hoặc khi lịch quét. Mốc SLA và sự kiện được ghi theo lúc đồng bộ, không dựng lại lịch sử thời điểm chuyển ngoài luồng. Chỉ đọc danh sách không tự đồng bộ từng ticket. |
| BR-27 | Goni cần bật chung, bật loại và khả dụng ở công ty nhà. Job sau tạo chạy một lần, không chặn kết quả tạo; chỉ đăng khi model trả kết quả có thể trả lời. Goni không tự nhận, chuyển bước hay hoàn tất SLA phản hồi đầu. Gợi ý dựa trên thông tin ticket và tối đa 20 tin gần đây của hội thoại với khách; không dùng ghi chú nội bộ. |
| BR-28 | Gợi ý Goni có thể rỗng với lý do `disabled`, `not_connected`, `no_suggestion`; web ẩn gợi ý khi lỗi/rỗng. Backend cache gợi ý có nội dung 10 phút theo mã và hội thoại. **Dùng gợi ý** chưa gửi; tin do người xử lý gửi sau đó áp dụng BR-10. |
| BR-29 | Thông báo HRM khác danh sách nhận realtime: trả lời Gopany/xử lý xong/nhắc/tự đóng gửi người mở và người theo dõi; khách trả lời gửi phụ trách; giao người gửi người được giao. Loại người gây sự kiện. Quản trị khách không tự có thông báo chỉ vì là admin, dù vẫn xem được ticket và có thể nhận realtime hội thoại. |
| BR-30 | Realtime hội thoại gửi tới người mở, người theo dõi, quản trị khách hoạt động, phụ trách và người Gopany đã tham gia trao đổi/xử lý. Hook màn ticket chỉ làm mới khi `conversationId` khớp và nhận sự kiện tin; ghi sự kiện nghiệp vụ thuần không tự phát một sự kiện realtime ticket riêng. |

Nguồn: BE `src/Workflow/Infrastructure/Support/{SlaService,SupportCalendars,SupportSettings,TicketTransitioner,TicketGoni,GoniModelSupportResponder,SupportNotifier,SupportConversationAccess}.php`, `src/Workflow/Infrastructure/Support/Jobs/ReplyToTicketJob.php`; `src/Workflow/Core/Components/Support/{Sla,Customer/ListTickets,Agent/ListQueue,Scheduled}/`; `routes/console.php`. FE `src/features/support-ticket/{hooks/use-support-realtime.ts,constants/support.ts,utils/ticket-notification.ts}`.

### 9.4. Ràng buộc Thiết lập

| Mã  | Quy tắc |
|-----|---------|
| BR-31 | PUT thiết lập chung nhận từng khoá; khoá không gửi giữ nguyên. Danh sách ưu tiên/gói khi gửi thay cả danh sách. Thời hạn là số nguyên 1–525.600 phút, xử lý không ngắn hơn phản hồi; không bỏ mức ưu tiên mà ticket hoặc loại đang dùng. Gói không trùng loại và hệ số trong 0,1–10. |
| BR-32 | Giờ làm việc cần 1–7 ngày khác nhau, mã 1–7; giờ HH:MM và kết thúc sau bắt đầu. Ngày nghỉ thêm tối đa 200 ngày dạng YYYY-MM-DD. API kiểm tự đóng/mở lại 0–365, nhắc 0–90, sửa đánh giá 0–60 ngày. `reopenDays=0` đặt hạn tại chính thời điểm xử lý, không phải nhánh vô hiệu hoá độc lập; không xoá hạn đã lưu của ticket cũ. |
| BR-33 | PUT bước gửi cả danh sách, tối đa 30 bước và luôn giữ `new`, `in_progress`, `waiting_customer`, `resolved`, `closed`, `canceled`; bước đang có ticket không bỏ được. Phải còn quy trình hợp lệ của Workflow. API thêm được bước mới với đường vào từ mọi bước; web hiện chỉ sửa bốn thuộc tính nêu tại mục 5.5. |
| BR-34 | PUT loại gửi cả danh sách 1–50 loại; mỗi loại tối đa 10 ô bắt buộc. Ưu tiên mặc định phải tồn tại; mã loại không trùng. Loại bị bỏ khỏi payload nhưng đã có ticket được giữ ở trạng thái ngưng dùng; loại chưa dùng bị xoá. `goni.typeKeys` của thiết lập chung ghi lại cờ Goni theo loại. |

Nguồn: BE `src/Workflow/Infrastructure/Support/{SupportValidation,SupportConfigWriter,SupportSettings,SlaService}.php`; `src/Workflow/Core/Components/Workflow/WorkflowStepRules.php`; FE `src/features/support-ticket/{utils/parse-settings.ts,utils/settings-validation.ts,components/settings/}`.

## 10. Acceptance Criteria — Tiêu chí chấp nhận

Các tiêu chí dưới xác định kết quả cần kiểm, không phải kết quả đã chạy đạt. Các giới hạn và lệch giao diện ở mục 15 phải được ghi riêng khi nghiệm thu.

| Mã  | Given — Điều kiện | When — Thao tác | Then — Kết quả mong đợi |
|-----|-------------------|-----------------|-------------------------|
| AC-01 | Công ty khách đã được bật dùng ticket, người dùng có quyền tạo. | Tạo ticket đủ dữ liệu theo loại. | Có mã ticket, trạng thái Đã tiếp nhận, tin mô tả, người theo dõi hợp lệ và hai hạn SLA; web mở chi tiết. |
| AC-02 | Form thiếu dữ liệu hoặc gửi API sai kiểu/giới hạn. | Gửi tạo hoặc trả lời. | Không có ticket/tin không hợp lệ; web báo lỗi, API 422 có lỗi theo trường; có thể sửa và gửi lại. |
| AC-03 | Có người mở, người theo dõi, admin và người không liên quan ở A/B. | Xem hoặc thao tác ticket A. | Phạm vi đúng BR-02; người ngoài phạm vi nhận 404, không thấy dữ liệu ticket A trong danh sách. |
| AC-04 | Phiên thuộc công ty nhà hoặc khách. | Tải menu và thử đường dẫn/API của phía còn lại. | Công ty nhà không có menu khách; khách không có quyền xử lý/thiết lập; backend vẫn từ chối gọi trực tiếp trái quyền. |
| AC-05 | Ticket chưa có phụ trách. | H1 nhận rồi H2 nhận. | H1 trở thành phụ trách; ticket Mới sang Đang xử lý; H2 nhận 43007, có thể chuyển giao qua cập nhật hợp lệ. |
| AC-06 | H1 có quyền xử lý, ticket đang mở. | Trả lời và chọn chờ khách. | Tin vào hội thoại khách, phản hồi đầu ghi một lần, phụ trách được gán nếu đang trống, bước chờ khách và SLA dừng. |
| AC-07 | Ticket chờ khách hoặc đã xử lý còn hạn. | Khách trả lời.  | Bình thường về Đang xử lý và SLA tiếp tục; khi Workflow chặn đúng ngoại lệ BR-11 thì giữ tin, giữ bước và có log. |
| AC-08 | Quy tắc Workflow chặn bước đích hoặc input chuyển bước không đạt. | Gopany chuyển hoặc gửi kèm chuyển bước. | Trả 422 theo nguyên nhân, không đổi một phần thao tác; giao diện báo tại chỗ. |
| AC-09 | Ticket chưa xử lý, đã xử lý, đã đóng và đã huỷ. | Khách đóng/mở lại/gửi thêm theo từng trạng thái. | Đúng BR-13/14; quá hạn không mở lại, không gửi thêm vào bước kết thúc. |
| AC-10 | Bật đánh giá, ticket đã xử lý/đã đóng. | Chấm và sửa trước/sau hạn. | Điểm 1–5 lưu đúng; giữ thời điểm chấm đầu; quá hạn sửa bị 43006; tắt hoặc sai trạng thái bị 43005. |
| AC-11 | Ticket có ghi chú, task liên kết và sự kiện nội bộ. | Khách xem UI, API và realtime. | Không nhận nội dung nội bộ; Gopany có quyền vẫn xem được các mục đó. |
| AC-12 | Có lịch làm việc, nghỉ lễ, gói và ưu tiên đã biết. | Tạo, tạm dừng/chạy lại, đổi ưu tiên và hoàn tất. | Hai đồng hồ, trạng thái và phần thời gian còn lại đúng BR-18–22; tin Goni không làm đạt phản hồi đầu. |
| AC-13 | Ticket đạt ngưỡng tự đóng/nhắc và scheduler chạy. | Đến lượt quét, rồi quét lại. | Đóng/nhắc đúng nhóm; không nhắc lặp cùng chu kỳ, không xử lý ticket sai bước; 0 tắt tác vụ tương ứng. |
| AC-14 | Goni được bật hoặc không khả dụng. | Mở ticket, lấy và dùng gợi ý. | Có tin/gợi ý thật khi đủ điều kiện; lỗi/rỗng không tạo nội dung giả; dùng gợi ý chỉ điền bản nháp. |
| AC-15 | Người có quyền thiết lập hoặc chỉ có quyền xử lý. | Lưu cấu hình hợp lệ/sai và tải lại. | Chỉ người đủ quyền ghi được; dữ liệu hợp lệ lưu đúng phạm vi, sai không lưu dở; các hộp lưu riêng đúng mục 5.5. |
| AC-16 | Hai phía mở cùng ticket, socket hoạt động. | Một phía gửi tin; tiếp nhận thông báo và tải lại dữ liệu. | Phía nhận đúng người có sự kiện và tin mới, mốc đọc riêng; thông báo mở đúng route. Đổi bước thuần và ghi chú được kiểm theo giới hạn realtime hiện tại. |

## 11. Messages — Câu chữ hiển thị

Chuỗi sau lấy từ FE `messages/vn/support-ticket/support-ticket.json`; `{...}` là biến thay bằng dữ liệu. Bộ `messages/en/support-ticket/support-ticket.json` có cùng tập khoá ở bản đọc. Tên loại/bước và một số câu SLA lấy trực tiếp từ backend, có thể đổi bằng thiết lập.

| Khoá dưới `supportTicket` | Câu chữ | Khi hiển thị |
|-------------------------|---------|--------------|
| `customer.emptyTitle`   | **Chưa có ticket nào** | Danh sách khách rỗng, không có bộ lọc. |
| `customer.unavailableTitle` | **Công ty này không dùng Hỗ trợ từ Gopany** | Meta trả `enabled=false`. |
| `new.forbiddenTitle`    | **Anh/chị chưa được mở ticket** | Mở trang tạo mà meta không cho dùng hoặc không có quyền tạo. |
| `new.forbiddenDescription` | **Chỉ vai trò được cấp quyền mới mở được ticket mới. Liên hệ quản trị công ty để được cấp quyền.** | Giải thích trạng thái không được tạo. |
| `new.errors.attachments` | **Loại yêu cầu này cần ít nhất một tệp đính kèm.** | Loại có ô tệp bắt buộc nhưng chưa chọn tệp. |
| `new.errors.field`      | **Nhập {name}.** | Thiếu ô chữ bắt buộc theo loại. |
| `new.fileLimits`        | **Tối đa 10 tệp. Ảnh tối đa 2 MB, tài liệu tối đa 5 MB.** | Dưới phần chọn tệp; tổng 15 MiB còn được hàm kiểm chung áp dụng. |
| `agent.emptyTitle`      | **Không có ticket nào** | Hàng chờ rỗng; mô tả phụ thay theo tab. |
| `agentDetail.customerVisibleNotice` | **Khách hàng thấy mọi tin trong khung này, gồm cả quản trị công ty {company}. Ghi chú cho đồng nghiệp viết ở mục Ghi chú nội bộ bên phải.** | Trên hội thoại phía xử lý. |
| `agentDetail.notes.onlyGopany` | **Chỉ Gopany thấy** | Khung ghi chú nội bộ. |
| `agentDetail.setWaiting` | **Chuyển sang Chờ khách phản hồi** | Ô chọn khi gửi khách và bước đích được phép. |
| `thread.sideGoni`       | **Goni · trả lời tự động** | Tin có tác giả `kind=goni`. |
| `customerDetail.awaitingSince` | **Gopany đang chờ anh/chị trả lời từ {time}. Thời hạn xử lý tạm dừng tới khi anh/chị phản hồi.** | Ticket ở nhóm chờ khách, có thời điểm chờ. |
| `customerDetail.replyHint` | **Gửi trả lời sẽ đưa ticket về Đang xử lý.** | Ô soạn khi chờ khách; ngoại lệ chuyển bị chặn theo BR-11. |
| `customerDetail.confirmClose.title` | **Đóng ticket này?** | Hộp xác nhận đóng. |
| `customerDetail.confirmClose.description` | **Sau khi đóng, anh/chị vẫn xem lại được trao đổi và có thể mở lại trong thời hạn cho phép.** | Câu chung của hộp xác nhận; chưa phản ánh nhánh đóng thành Huỷ không mở lại được. |
| `customerDetail.rating.thanks` | **Cảm ơn anh/chị đã đánh giá** | Lưu đánh giá thành công. |
| `customerDetail.notFoundTitle` | **Không tìm thấy ticket** | GET chi tiết trả 404. |
| `errors.actionFailed`   | **Không thực hiện được** | Lỗi thao tác; phần mô tả lấy lỗi API hoặc câu thử lại. |
| `composer.sendFailed`   | **Không gửi được tin** | Lỗi trong luồng soạn/gửi hoặc tải tệp. |
| `settings.saved`        | **Đã lưu thiết lập ticket** | Lưu thiết lập chung thành công. |
| `settings.errors.durationOrder` | **Thời hạn xử lý không được ngắn hơn thời hạn phản hồi đầu tiên.** | Kiểm thứ tự hai thời hạn trên form. |
| `settings.goni.notConnected` | **Goni chưa kết nối với công ty Gopany nên chưa trả lời được; thiết lập vẫn lưu.** | `goni.connected=false` ở Thiết lập. |

Không dùng câu UI để suy rộng quyền hoặc bảo đảm hệ thống: quyền thiết lập căn cứ subject, không căn cứ tên vai trò "quản trị chăm sóc khách hàng" trong mô tả; lời giới thiệu Goni không bảo đảm có câu trả lời ngay.

## 12. Permission Matrix — Ma trận quyền

"Theo trạng thái" nghĩa là còn phải đạt BR-07–15. Cột người mở/theo dõi giả định người đó không phải admin. Quyền xem toàn bộ ticket của Gopany không đồng nghĩa mọi người đều nhận realtime hoặc thông báo của mọi ticket.

| Vai trò | Tạo phía khách | Xem ticket khách | Trả lời, đóng, mở lại, đánh giá | Hàng chờ / tạo thay / xử lý | Ghi chú, task kỹ thuật | Thiết lập Ticket |
|---------|----------------|------------------|---------------------------------|-----------------------------|------------------------|------------------|
| Người mở/theo dõi ở A | Chỉ khi có `.create`. | Ticket mình mở/theo dõi ở A. | Được trên ticket có quyền xem, theo trạng thái. | Không.                      | Không.                 | Không.           |
| Nhân viên A không liên quan | Chỉ khi có `.create`. | Không xem ticket A của người khác nếu chưa theo dõi. | Không trên ticket không được xem. | Không.                      | Không.                 | Không.           |
| Quản trị A | Có.            | Mọi ticket thuộc A. | Được trên ticket A, theo trạng thái. | Không.                      | Không.                 | Không.           |
| Người của B, kể cả quản trị | Theo quyền tại B. | Chỉ tập có quyền trong B; ticket A là 404. | Không trên ticket A.            | Không.                      | Không.                 | Không.           |
| Người H có `.handle` | Không qua API khách. | Dùng API agent cho mọi công ty khách. | Dùng thao tác phía Gopany; không chấm thay khách. | Có, không giới hạn theo người phụ trách. | Ghi chú được; tạo/nối/mở task còn chịu quyền Workflow liên quan. | Chỉ khi có thêm `.settings`. |
| Người H chỉ có `.settings` | Không.         | Không có quyền agent chỉ nhờ `.settings`. | Không.                          | Không.                      | Không.                 | Có cả đọc và ghi. |
| Quản trị H | Không.         | Mọi ticket qua API agent. | Theo luồng Gopany.              | Có.                         | Có, vẫn theo ràng buộc task hợp lệ. | Có.              |
| Người H không quyền ticket | Không.         | Không qua API ticket. | Không.                          | Không.                      | Không qua API ticket.  | Không.           |

Nguồn: BE `src/Workflow/Infrastructure/Support/{SupportPermission,SupportAccess,SupportConversationAccess}.php`, `src/Workflow/Core/Components/Support/Agent/LinkTask/LinkTaskHandler.php`, `database/migrations/2026_10_30_000001_add_support_ticket_permissions.php`, `tests/Workflow/Support/{TicketAccessTest,SupportPermissionResourcesTest}.php`. FE `src/constants/protected-routes.ts`, `src/features/menu/hooks/use-nav-items.ts`, `src/features/setting/constants/setting-menu.ts`, `src/features/support-ticket/components/agent/agent-ticket-links.tsx`.

## 13. API cho Tester

### 13.1. Quy ước và response

Prefix trong hrm-api là `/api/workflow/v1`; đường qua Kong là `/hrm-api-workflow/api/v1`. Các đường trong bảng dưới nối vào prefix này. Cần phiên xác thực và `X-Company-Id` đúng công ty; không đưa token vào tài liệu/bằng chứng. `{code}` là mã ticket, controller chuẩn hoá chữ hoa; route chấp nhận chữ, số và dấu gạch nối.

Thành công trả HTTP 200 với `{status:"success",code:200,message:"Thành công",data:...}`, kể cả tạo ticket. Danh sách thêm `links`, `meta`; các chỉ số nằm trong `meta.counts` hoặc `meta.tabCounts`, không ở `data`. Người trong payload dùng UID; `attachments` gửi mã media đã tải lên và đồng bộ, không gửi file nhị phân trực tiếp vào endpoint ticket.

| Nhóm dữ liệu | Trường cần kiểm trong response rút gọn |
|--------------|----------------------------------------|
| Meta         | `enabled`, `canCreate`, `types[{key,name,defaultPriority,goniEnabled,requiredFields}]`, `priorities[{key,name,selectable,commitment}]`, `statuses[{code,name}]`, `supportHours`. |
| Dòng khách   | `id`, `code`, `title`, `type{key,name}`, `priority{key,name}`, `status{code,name}`, `requester`, `assignee`, `messageCount`, `unreadCount`, `needsReply`, `createdAt`, `updatedAt`. |
| Chi tiết khách | Dòng khách cộng `description`, `extra[{key,label,value}]`, `followers`, `conversationId`, `messages`, `hasMoreMessages`, `events`, `sla{hours,firstResponse,resolve}`, `awaitingSince`, `resolvedAt`, `closedAt`, `rating`, `canReply`, `canClose`, `canReopen`, `canRate`. Không có các trường nội bộ ở BR-16. |
| Chi tiết agent | `step{key,name,customerName,isFinal}`, `company`, `companyStats{open,total}`, `taskId`, hội thoại, ghi chú, sự kiện có `visibility/internalData`, `links`, `options{steps,priorities,types}`, `sla{plan,firstResponse,resolve,active,policy}`, `rating`, `goni{enabled,connected}`. |
| Tin nhắn     | `id`, HTML `content`, `createdAt`, `author{id,name,avatar,kind,side}`, `isMine`, `attachments[{id,url,name,type,size,ext}]`. `kind=goni` phân biệt Goni với tin phía Gopany. |
| Đồng hồ agent | `state`, `label`, `hint`, `percent`, `targetMinutes`, `targetLabel`, `dueAt`, `doneAt`, `remainingMinutes`, `elapsedMinutes`; một số trường có thể null. SLA khách không trả cấu trúc này nguyên vẹn. |
| Phân trang   | `meta.currentPage`, `perPage`, `total`, `lastPage`; khách có `counts`; agent có `tabCounts` và `filters`. `tabCounts.dueSoon` là camelCase, còn query tab dùng `due_soon`. |

Nguồn: BE `src/Workflow/Presentation/API/{Controllers/Support,Resources/Support}/`, `src/Workflow/Infrastructure/Support/{TicketPresenter,TicketMessages,SlaService}.php`, `src/Workflow/Core/Components/Support/{Customer/Meta,Customer/ListTickets,Agent/ListQueue}/`, `config/route-attributes.php`.

### 13.2. Phía khách

| Method / endpoint | Tham số hoặc body | Kết quả và điểm kiểm |
|-------------------|-------------------|----------------------|
| `GET support/meta` | Không có body.    | Trả meta; công ty nhà có `enabled=false`, `canCreate=false`, không trả 403 chỉ vì là công ty nhà. |
| `GET support/tickets` | `status`, `q`, `sort`, `page`, `perPage`. | `status` là mã nhóm khách; `q` tối đa 100 ký tự, tìm mã/tiêu đề; `sort=updated/created/priority`, mặc định updated. API cũng nhận `sla` nhưng phía khách xử lý như updated. Mặc định 20 dòng, `perPage` 1–100. |
| `POST support/tickets` | `{type,title,description,priority?,extra?,attachments?,followerIds?}`. | Trả chi tiết khách mới tạo. Các giới hạn và ô bắt buộc theo BR-04–06. |
| `GET support/tickets/{code}` | Mã trên đường dẫn. | Trả chi tiết, có đồng bộ bước tác vụ; không có quyền xem thì 404. |
| `POST support/tickets/{code}/messages` | `{content?,attachments?,clientId?}`. | Cần nội dung hoặc tệp; nội dung tối đa 10.000 ký tự. `clientId` 8–64 ký tự chữ/số/gạch dưới/gạch nối. Trả chi tiết sau thao tác. |
| `POST support/tickets/{code}/close` | Không cần body.   | Trả chi tiết với `closed` hoặc `canceled`; bước kết thúc sẵn bị 43002. |
| `POST support/tickets/{code}/reopen` | Không cần body.   | Từ resolved/closed trong hạn; sai bước 43003, quá hạn 43004. |
| `POST support/tickets/{code}/rating` | `{score,comment?}`. | Trả chi tiết có rating; chưa mở 43005, quá hạn sửa 43006, điểm sai 11000. |
| `POST support/tickets/{code}/read` | Không cần body.   | `{conversationId,lastReadMessageId,unreadCount}`; mốc đọc tiến tới tin cuối, không lùi. |

Nguồn: BE `src/Workflow/Presentation/API/Controllers/Support/CustomerSupportController.php`, `src/Workflow/Core/Components/Support/Customer/`, `src/Workflow/Infrastructure/Support/{SupportValidation,TicketReadMarker}.php`.

Ví dụ body tạo là dữ liệu minh hoạ, không phải ticket đã được tạo trong lần viết này:

```json
{
  "type": "howto",
  "title": "Cần hướng dẫn xuất báo cáo",
  "description": "<p>Xin hướng dẫn các bước xuất báo cáo trên web.</p>",
  "priority": "low",
  "extra": {},
  "attachments": [],
  "followerIds": []
}
```

### 13.3. Phía Gopany

| Method / endpoint | Tham số hoặc body | Kết quả và điểm kiểm |
|-------------------|-------------------|----------------------|
| `GET support/agent/tickets` | `tab`, `status`, `companyId`, `type`, `q`, `sort`, `page`, `perPage`. | Tab nhận `mine/unassigned/due_soon/overdue/open`; mặc định open. Sort nhận `sla/updated/created/priority`, mặc định sla; mặc định 30 dòng, tối đa 100. `status` là mã bước nội bộ; khi có status thì bỏ lọc tab, có thể lấy resolved/closed/canceled. Web chưa có bộ lọc status này. |
| `GET support/agent/companies` | `q`; thêm `companyId` để tìm người. | Không có companyId trả `{items[{id,name}]}` công ty khách; có companyId trả `{items[{id,name,avatar}]}` nhân viên, id là UID. |
| `POST support/agent/tickets` | Body tạo như khách, thêm `companyId`, `requesterId`. | Trả chi tiết agent. Người mở phải thuộc công ty khách đã chọn; không tạo cho công ty nhà. |
| `GET support/agent/tickets/{code}` | Mã ticket.        | Trả chi tiết agent, có ghi chú và liên kết task. |
| `POST support/agent/tickets/{code}/claim` | Không cần body.   | Nhận ticket theo BR-08. |
| `PATCH support/agent/tickets/{code}` | `{step?,assigneeId?,priority?,type?}`. | `assigneeId=null` bỏ giao. Trả chi tiết sau ghi. Không có trường `input` hoặc `transitionId` để điền form Workflow. |
| `POST support/agent/tickets/{code}/messages` | `{content?,attachments?,clientId?,setWaiting?}`. | Cùng giới hạn tin khách; `setWaiting` là boolean. Trả chi tiết, có thể tự nhận và ghi phản hồi đầu. |
| `GET support/agent/tickets/{code}/notes` | Không có bộ lọc/phân trang riêng trong controller. | `{items,hasMore}` từ chat tác vụ. |
| `POST support/agent/tickets/{code}/notes` | `{content}` bắt buộc, tối đa 10.000 ký tự. | Trả ghi chú vừa tạo; không thành tin khách. |
| `POST support/agent/tickets/{code}/links` | `{taskId}` hoặc `{projectId,title,description?}`. | Tiêu đề task mới 3–200 ký tự, mô tả tối đa 10.000; trả chi tiết agent. Task sai phạm vi/không tồn tại có thể là 404; task của chính ticket hoặc không có quyền xem bị 422. |
| `GET support/agent/tickets/{code}/goni-suggestion` | Không cần body.   | `{enabled,connected,text,reason}`; text có thể null. Đây là response JSON thông thường. |
| `POST support/agent/tickets/{code}/read` | Không cần body.   | Cùng cấu trúc mốc đọc như khách. |

Nguồn: BE `src/Workflow/Presentation/API/Controllers/Support/AgentSupportController.php`, `src/Workflow/Core/Components/Support/Agent/`, `src/Workflow/Infrastructure/Support/{SupportValidation,TicketGoni}.php`; FE `src/features/support-ticket/{api/agent-tickets.ts,hooks/use-agent-tickets.ts}`.

Ví dụ cập nhật chuyển bước: `{"step":"waiting_customer"}`. Ví dụ trả lời có chuyển bước: `{"content":"<p>Vui lòng bổ sung các bước tái hiện.</p>","attachments":[],"clientId":"ticket-check-001","setWaiting":true}`. Dùng lại chính `clientId` khi kiểm chống trùng; không suy từ việc web bấm gửi lần nữa.

### 13.4. Thiết lập và lỗi

| Method / endpoint | Hợp đồng rút gọn | Điểm kiểm |
|-------------------|------------------|-----------|
| `GET/PUT support/settings` | GET gồm `homeCompanyId,projectId,codePrefix,minutesPerDay,businessHours,extraHolidays,autoCloseDays,reminderDays,reopenDays,rating,goni,priorities,planOverrides`. PUT chỉ ghi các khoá cấu hình được phép ở BR-31/32. | `businessHours={days,start,end}`; timezone chỉ đọc. `priorities=[{key,name,firstResponseMinutes,resolveMinutes,customerSelectable}]`; `planOverrides=[{planType,factor,support24x7,allowUrgent}]`; `rating={enabled,editDays}`; `goni={enabled,typeKeys}`. Trả lại thiết lập. |
| `GET/PUT support/settings/steps` | GET `{items}`; PUT `{steps:[{key,name,customerKey,customerName,stepType,slaClock,actors}]}`. | Gửi cả danh sách theo thứ tự. `slaClock=run/pause`, `actors` gồm agent/customer/system; kiểm mã bước bắt buộc, bước còn ticket và quy trình hợp lệ. |
| `GET/PUT support/settings/types` | GET `{items}`; PUT `{types:[{key,name,description?,defaultPriority,team?,fields?,goniEnabled?,isActive?}]}`. | `fields=[{label,key?,type?}]`, type là text/file. Khác `requiredFields.kind=text/attachment` trong meta khách. |

Nguồn: BE `src/Workflow/Presentation/API/Controllers/Support/SupportSettingsController.php`, `src/Workflow/Core/Components/Support/Settings/`, `src/Workflow/Infrastructure/Support/{SupportValidation,SupportConfigWriter}.php`; FE `src/features/support-ticket/utils/parse-settings.ts`.

Ví dụ PUT một phần: `{"autoCloseDays":3,"reminderDays":2,"reopenDays":7,"rating":{"enabled":true,"editDays":7}}`. Các giá trị này là mặc định trong code, không khẳng định cấu hình môi trường hiện tại.

| HTTP / errorCode | Nguyên nhân và kết quả cần phân biệt |
|------------------|--------------------------------------|
| 401              | Xác thực không hợp lệ; không phải lỗi nghiệp vụ ticket. |
| 403 / 21000 thông thường | Thiếu quyền tạo/xử lý/thiết lập hoặc phiên sai công ty. API client có xử lý trang không có quyền; không khẳng định mọi lỗi đều ở lại trang. |
| 404 / 10004      | Không có ticket hoặc khách không được xem; cũng áp dụng các đối tượng liên kết ngoài phạm vi ở đường xử lý tương ứng. |
| 422 / 11000      | Sai dữ liệu; `errors` là map trường sang mảng câu lỗi, ví dụ `extra.duong_dan_man_loi`, `attachments`, `priorities.0.resolveMinutes`. |
| 422 / 43001      | Hệ thống ticket chưa được cài đặt hoặc thiếu thành phần cấu hình bắt buộc ở thao tác đang gọi. |
| 422 / 43002      | Ticket đã đóng/huỷ đối với hành động không được phép như nhận hoặc gửi thêm tin. |
| 422 / 43003      | Tác nhân không được chuyển vào bước, hoặc khách gọi mở lại từ bước không hỗ trợ. |
| 422 / 43004      | Không còn hạn mở lại; áp cả tin khách gửi vào resolved đã hết hạn. |
| 422 / 43005      | Đánh giá đang tắt hoặc ticket chưa ở trạng thái mở đánh giá. |
| 422 / 43006      | Quá hạn sửa đánh giá.                |
| 422 / 43007      | Đã có người khác nhận ticket.        |
| 422 / 43008      | Điều kiện thiết lập/ngữ cảnh không hợp lệ; ví dụ tài khoản chưa đồng bộ UID để tạo task kỹ thuật. Không gán mọi lỗi form thiết lập thành mã này. |
| 422 / 43009      | Công ty không hợp lệ, ví dụ tạo thay cho chính công ty nhà. |
| 422 / 42201 hoặc 42202 | Workflow từ chối chuyển bước hoặc thiếu/sai dữ liệu chuyển bước. 42201 có `errors.transition`; 42202 có lỗi trường/thông báo chuyển bước. |

Nguồn: BE `src/Workflow/Infrastructure/Support/SupportError.php`, `src/Workflow/Infrastructure/Shared/WorkflowExceptionRenderer.php`, `src/Workflow/Infrastructure/Support/SupportPermission.php` và các handler Customer/Agent/Settings; FE `src/features/support-ticket/{hooks/use-ticket-mutation.ts,utils/api-error.ts}`, `src/lib/api-client.ts`.

Ví dụ lỗi thực thi theo hợp đồng: `{"status":"error","code":422,"message":"Ticket đã có người nhận","errorCode":43007}`. Lỗi không làm phát sinh việc chuyển sang 403 chỉ để biểu diễn điều kiện nghiệp vụ.

### 13.5. Realtime và Network

Ticket không có stream SSE trong các endpoint trên; Goni trả JSON hoặc đăng tin qua job. Trong Network, kiểm kết nối WebSocket và các request GET tải lại dữ liệu:


1. Client đăng ký kênh `workflow.user.{uid}` bằng phương thức private; phía phát là `private-workflow.user.{uid}`. Kênh chỉ dành cho chính UID đăng nhập, không đổi quyền kênh để cho khách nghe toàn công ty nhà.
2. Hook ticket nghe `.ChatMessageCreated`, `.ChatMessageUpdated`, `.ChatMessageDeleted`; payload phải có `conversationId` kiểu số trùng với chi tiết đang mở. Sau khoảng gom 600 ms, client vô hiệu hoá cache chi tiết và danh sách đúng phía để tải lại.
3. Người chỉ đang xem hàng chờ chưa được coi là người tham gia mọi ticket. Tạo mới hoặc chỉ đổi bước/ưu tiên/phụ trách/đánh giá không được hook này bảo đảm cập nhật tức thì sang phiên khác. Badge có cơ chế hỏi lại 60 giây; danh sách tải lại khi cửa sổ lấy focus.
4. Mốc đọc riêng từng người được backend phát sự kiện đọc qua chat, nhưng hook ticket hiện chỉ nghe ba sự kiện tin trên. Cần tải lại để xác nhận `unreadCount`, không coi badge "cần phản hồi/chưa nhận" là số tin chưa đọc.
5. Ghi chú dùng hội thoại task khác, không khớp `conversationId` của hội thoại khách. Kiểm khách không nhận nội dung ghi chú và ghi nhận giới hạn cập nhật ghi chú giữa hai phiên Gopany.
6. Thông báo có `module=SUPPORT`, `group=SUPPORT`, mã ở `metaData.ticketCode`; ID số trong `redirectId` không đủ để dựng URL. Bốn sự kiện phía khách mở `/support/[code]`; CUSTOMER_REPLIED/ASSIGNED mở `/customer-support/tickets/[code]` nếu còn quyền xử lý. Thông báo hỗ trợ nằm trong tab **Tất cả**, chưa có tab SUPPORT riêng.

Nguồn: BE `src/Workflow/Infrastructure/Support/{TicketMessages,SupportConversationAccess,TicketReadMarker,SupportNotifier,TicketEvents}.php`, `src/Workflow/Infrastructure/Chat/ChatRealtimeNotifier.php`; FE `src/features/support-ticket/{hooks/use-support-realtime.ts,hooks/use-agent-tickets.ts,hooks/use-customer-tickets.ts,constants/support.ts,utils/ticket-notification.ts}`.

## 14. Test Cases — Ca kiểm thử

Đây là 40 ca cần thực thi, chưa đánh dấu đạt trong đợt viết tài liệu. Tài khoản H/A/B theo mục 4. Mỗi biến thể trong một ca cần ghi kết quả riêng; dữ liệu/timestamp cụ thể dưới đây là dữ liệu kiểm thử có kiểm soát, không phải số liệu vận hành. Ưu tiên Cao tập trung vào quyền, vòng đời, dữ liệu và SLA; Trung bình tập trung vào trình bày/hồi quy.

| Mã  | Mục đích | Tiền điều kiện và dữ liệu | Các bước | Kết quả mong đợi | Ưu tiên |
|-----|----------|---------------------------|----------|------------------|---------|
| TC-01 | Kiểm điều kiện cài đặt và lặp lại. | Môi trường thử cô lập chưa cài; DevOps chuẩn bị cấu hình. | Phối hợp kiểm khi thiếu công ty nhà, cài đủ, sửa tên một loại rồi cài lại; kiểm cảnh báo khi workflow_rules tắt. | Thiếu cấu hình được báo; cài đủ có dự án custom, 7 bước, 6 loại, 4 ưu tiên; chạy lại không nhân đôi và giữ tên loại đã sửa; không tự bật workflow_rules. | Cao     |
| TC-02 | Công ty nhà không thấy menu khách. | Admin H, H1 có handle và người H không quyền. | Tải menu, meta; mở trực tiếp `/support` và `/support/new`; gửi body tạo hợp lệ qua API khách. | Không có menu Hỗ trợ phía khách; meta enabled/canCreate false; danh sách khách rỗng; trang không cho dùng/tạo; API tạo bị 403. | Cao     |
| TC-03 | Phân biệt quyền tạo, xử lý và thiết lập. | A1 có create; A2 không create; admin A; H chỉ settings; H1 chỉ handle. | Kiểm nút tạo và API; kiểm resource phiên A; thử route và GET/PUT settings bằng từng người H. | A1/admin A tạo được; A2 không được tạo nhưng vẫn dùng ticket mình theo dõi. A không có handle/settings; H chỉ settings không xử lý; H1 không thiết lập khi chưa được cấp. | Cao     |
| TC-04 | Cô lập công ty và phạm vi người xem. | Ticket A do A1 mở, A2 theo dõi; A3 không liên quan; có ticket B. | Với mỗi vai trò, gọi list/detail/messages/close/reopen/rating/read và GET chat hội thoại bằng dữ liệu hợp lệ. | Admin A thấy mọi ticket A; A1/A2 thấy tập được phép; A3 và B nhận 404 cho ticket A; danh sách và counts không lộ ticket ngoài quyền. | Cao     |
| TC-05 | Tạo ticket luồng chính. | A1 có create; howto đang dùng; Goni tắt để tách phép kiểm. | Mở form, nhập tiêu đề/mô tả có định dạng, chọn A2 theo dõi, gửi; mở bằng A2/admin A. | Tạo một mã duy nhất; mặc định low, trạng thái Đã tiếp nhận; mô tả thành tin đầu, hai hạn được tính; đúng người xem và route chi tiết. | Cao     |
| TC-06 | Ô bắt buộc và biên đầu vào. | Loại bug mặc định; media thử hợp lệ. | Gửi thiếu đường dẫn/tệp; thử tiêu đề 1, 2, 3, 191 ký tự trên web và 255/256 qua API; mô tả 10.000/10.001 và extra 2.000/2.001 qua API. | Thiếu trường và vượt giới hạn bị 422, không tạo dở; web chặn nhập quá 191; API nhận 3–255. Có đủ dữ liệu tạo được; ô file chỉ kiểm có media hợp lệ theo code. | Cao     |
| TC-07 | Tệp, người theo dõi và giới hạn công ty. | Media A/B, tệp ảnh/tệp khác đúng và vượt kích thước; UID A2/B. | Chọn 10 rồi 11 tệp, thử ảnh trên 2 MiB, tệp khác trên 5 MiB, tổng trên 15 MiB; gọi API với 20/21 media và 20/21 follower; gửi media/UID khác công ty. | Web chỉ nhận số tệp trong chỗ còn lại và loại dữ liệu sai dung lượng/đuôi; API chặn quá 20 hoặc sai công ty; không lưu người mở lặp trong followers. | Cao     |
| TC-08 | Ưu tiên theo loại và gói. | Loại có mặc định high/low; hai gói có và không allowUrgent; thêm biến thể mặc định loại không cho chọn. | Đổi loại trên form; đọc meta; gửi urgent trái quyền; gửi không có priority qua API. | Form theo quy tắc chọn mặc định; meta chỉ có mức hợp lệ; urgent trái quyền bị 422. Bỏ hẳn priority dùng ngoại lệ mặc định loại của API, cần phân biệt với payload có priority. | Cao     |
| TC-09 | Danh sách khách và chỉ số. | Nhiều ticket đủ trạng thái/ưu tiên, trong/ngoài 30 ngày, có resolved_at trong tháng; A1 và admin A. | Tìm mã/tiêu đề, lọc in_progress, đổi sort/page/perPage và kiểu xem; mở nhóm đóng/huỷ; thử tập rỗng. | Nhóm in_progress gồm escalated; số liệu theo phạm vi quyền, không theo filter; pendingRating/resolvedThisMonth đúng mốc; không có mẫu phản hồi thì hiện Chưa có; nhóm đóng/huỷ thu gọn trừ khi lọc đúng nhóm. | Trung bình |
| TC-10 | Trả lời, nội dung định dạng và lỗi gửi. | Ticket mở; hai phía được xem; tệp hợp lệ. | Gửi chữ có tiêu đề/danh sách, chỉ tệp, nội dung rỗng; kiểm HTML có script/event handler bằng API; gây lỗi tải tệp/gửi trong môi trường thử. | Nội dung hợp lệ hiện có định dạng; chỉ tệp gửi được; rỗng bị chặn; nội dung nguy hiểm bị lọc. Thành công xoá bản nháp, thất bại giữ bản nháp và không tạo tin lỗi. | Cao     |
| TC-11 | Chống trùng tin và mốc đọc riêng. | Ticket có tin chưa đọc cho A1/H1. | Gửi hai lần cùng clientId trong 24 giờ; gọi read bằng A1 rồi H1; tải lại chi tiết/list. | Chỉ thêm một tin cho cùng ID/người/hội thoại; mốc đọc A1 không làm H1 đã đọc. Không coi thử lại thủ công trên web với ID mới là bảo đảm chống trùng. | Cao     |
| TC-12 | Khách trả lời khi chờ và ngoại lệ Workflow. | Ticket waiting_customer; biến thể đường về in_progress bị Workflow chặn. | A1 trả lời ở cấu hình hợp lệ; lặp trên ticket bị chặn. | Bình thường lưu tin, về in_progress, chạy lại SLA. Với TransitionDeniedException, tin vẫn lưu, bước giữ waiting_customer và có log; không báo tin thất bại chỉ vì bước chưa đổi. | Cao     |
| TC-13 | Hai nhánh đóng của khách. | Một ticket in_progress và một resolved. | Mở hộp đóng rồi huỷ; đóng thật từng ticket; gửi thêm tin; thử mở lại ticket bị huỷ. | Huỷ hộp không đổi. Đóng in_progress thành canceled, không mở lại; đóng resolved thành closed. Tin mới ở closed/canceled bị 43002. Ghi nhận câu xác nhận chưa diễn đạt đúng nhánh Huỷ. | Cao     |
| TC-14 | Mở lại và biên hết hạn. | Ticket resolved/closed với reopenDays=7; đồng hồ thử đặt trước, đúng, sau reopen_until. | Gọi reopen và gửi tin vào resolved tại từng mốc; đóng resolved trước khi mở lại; thử cấu hình 0 và ticket cũ có hạn. | Trước/đúng hạn mở được, sau hạn 43004. Closed phải mở lại trước khi gửi. Đóng không gia hạn; mở lại giữ phản hồi đầu/đánh giá. Đặt 0 không xoá hạn của ticket cũ. | Cao     |
| TC-15 | Đánh giá và quyền sửa chung. | Ticket mở/resolved/closed/canceled; bật đánh giá, editDays=7; A1/A2 có quyền xem. | Chấm 0, 1, 5, 6; góp ý 2.000/2.001 ký tự; A2 sửa đánh giá A1 trước/đúng/sau hạn; tắt đánh giá rồi thử. | Chỉ 1–5 và đúng giới hạn được nhận; mở ở resolved/closed. Một đánh giá chung, A2 sửa được khi còn hạn; không đổi ratedAt; hết hạn 43006, tắt/sai bước 43005. | Cao     |
| TC-16 | Hàng chờ, lọc và SLA tab. | Ticket nhiều công ty, người nhận và SLA; có resolved/closed/canceled. | Mở web, đổi năm tab/lọc/sort/trang; gọi API bỏ tab và thêm status=closed; tìm riêng tên công ty bằng q rồi lọc companyId. | Web mặc định mine, API mặc định open; counts tính trước tab sau bộ lọc. Tập đang mở không gồm resolved/closed/canceled; status qua API lấy ticket đóng được. q không tìm công ty, bộ lọc companyId có hiệu lực. | Cao     |
| TC-17 | Nhận và chuyển giao ticket. | Ticket new chưa giao, ticket đã giao H1, ticket closed. | H1 nhận, nhận lại; H2 nhận; H1 đổi sang H2; thử nhận closed; kiểm đồng thời bằng hai phiên riêng. | Nhận đầu về in_progress và giao H1; nhận lại không thêm sự kiện gán; H2 nhận ticket đã giao bị 43007; PATCH chuyển giao được; closed bị 43002. Kết quả tranh chấp đồng thời phải được ghi riêng trên MySQL. | Cao     |
| TC-18 | Trả lời Gopany và ô chờ khách mặc định. | Ticket new chưa giao, ticket in_progress và waiting_customer. | Gửi bằng H1 với ô chờ mặc định, bỏ chọn, rồi gửi khi đang waiting_customer; H2 trả lời ticket đã giao H1. | Tin đầu tự nhận nếu trống và ghi first_responded_at một lần; ô chọn làm sang waiting. Bỏ chọn không tự rời waiting đang có; H2 không chiếm người phụ trách H1. | Cao     |
| TC-19 | Cập nhật thuộc tính và bước đích. | H1 có handle; UID H2/A1; bước mặc định. | Đổi loại/ưu tiên/phụ trách; gửi null phụ trách qua API; thử giá trị không tồn tại, UID A1 và step=closed; thử lại đúng bước hiện tại. | Giá trị hợp lệ lưu cùng sự kiện; null bỏ giao; loại mới không tự sửa priority/extra. Sai không ghi dở; closed mặc định 43003; cùng bước là không đổi. | Cao     |
| TC-20 | Workflow từ chối và khôi phục toàn bộ thao tác. | Ticket mở, transition bị điều kiện chặn hoặc yêu cầu input không có ở API ticket. | PATCH nhiều thuộc tính kèm step; gửi tin agent kèm setWaiting; sau đó bỏ điều kiện chặn và thử lại. | Lỗi 42201/42202 theo nguyên nhân, không giữ phần cập nhật/tin trong thao tác bị rollback; form ticket chưa có chỗ nhập input Workflow; sau sửa cấu hình chuyển được. | Cao     |
| TC-21 | Tạo thay khách. | H1 có handle; công ty A/B, UID mỗi công ty; loại có/không có file bắt buộc. | Chọn công ty/người, đổi công ty, tạo hợp lệ; API thử UID sai công ty và companyId=H; kiểm lựa chọn urgent. | Có ticket thuộc A, người mở đúng A, sự kiện tạo thay. Sai UID bị 422; công ty nhà 43009. Web không có tệp/follower, ẩn loại cần tệp; ưu tiên trên web theo meta phiên H, API tạo thay nhận mức nội bộ hợp lệ. | Cao     |
| TC-22 | Ghi chú không lộ cho khách. | Ticket có ghi chú với chuỗi đánh dấu riêng; H1 và A1/A2/admin A. | H1 ghi chú; đọc GET khách/list/meta, chat support, chat task và notes API bằng khách; theo dõi socket khách. | Gopany đọc được ghi chú; khách không nhận chuỗi đó, notes, taskId, internalData; notes API bị 403, chat task không xem được. Ghi chú không thành phản hồi đầu hoặc tin công khai. | Cao     |
| TC-23 | Task kỹ thuật và sự kiện nội bộ. | H1 có handle/quyền Workflow; task cùng H, task B, task của ticket; ticket in_progress. | Tạo task mới, nối task có sẵn và nối lặp; thử task sai phạm vi; chuyển escalated; mở chi tiết khách. | Task/liên kết hợp lệ chỉ Gopany thấy, không nhân đôi dòng liên kết; sai bị chặn. Khách vẫn thấy Đang xử lý, không thấy sự kiện chuyển nội bộ cùng nhóm. Nối/hoàn tất task không tự đổi bước ticket. | Cao     |
| TC-24 | SLA giờ làm việc và cuối tuần. | Lịch mặc định, không nghỉ lễ, account/medium, hệ số 1; đồng hồ thử. | Tạo lúc 09:00 ngày 30/10/2026; tạo biến thể 10:00 ngày 31/10/2026; đọc hạn agent. | Ca thứ Sáu có hạn phản hồi 17:00 ngày 30/10 và xử lý 11:00 ngày 05/11. Ca thứ Bảy có hạn phản hồi 16:00 ngày 02/11. Không tự trừ nghỉ trưa. | Cao     |
| TC-25 | Ngày nghỉ đúng công ty. | Dữ liệu TC-24; nghỉ 02–03/11/2026 lần lượt ở H, ở A, hoặc extraHolidays. | Tạo ticket mới ở từng biến thể và đọc hạn xử lý. | Ngày nghỉ H hoặc thêm ở thiết lập đẩy hạn xử lý tới 11:00 ngày 09/11; chỉ nghỉ tại A không đổi hạn 05/11. | Cao     |
| TC-26 | Hệ số gói và hỗ trợ 24/7. | Medium lúc 09:00 ngày 30/10, gói có hệ số 0,5; biến thể 24/7 hệ số 1. | Đọc meta, tạo ticket, đọc hai hạn; đổi gói công ty sau tạo và tải lại ticket. | Hệ số 0,5 cho phản hồi sau 240 phút, lúc 13:00; 24/7 có hạn xử lý 01:00 ngày 01/11. Ticket giữ plan_type đã chụp, không tự chuyển theo gói mới. | Cao     |
| TC-27 | Dừng/chạy lại SLA. | Medium tạo 09:00 ngày 30/10; H1 phản hồi và chờ lúc 10:00; khách trả lời 09:00 ngày 02/11. | Đọc SLA khi dừng; trả lời khách rồi đọc lại; lặp biến thể dừng trước khi có phản hồi đầu. | Còn 2.340 phút xử lý khi dừng; chạy lại có hạn 10:00 ngày 06/11. Hạn phản hồi đã hoàn tất không dời; nếu chưa có phản hồi thì dời cả hạn phản hồi đầu. | Cao     |
| TC-28 | Ngưỡng soon/over và đổi ưu tiên. | Cam kết thử 4.800 phút; đồng hồ còn 1.200, 1.199, 0, âm; thêm cam kết 100 phút còn 60/59. | Đọc trạng thái; đổi medium sang urgent sau khi đã dùng một phần thời gian; thử quá hạn rồi dừng/chạy lại. | 1.200 là ok, 1.199 là soon; 0/âm là over. Cam kết 100: 60 ok, 59 soon. Đổi ưu tiên giữ thời gian đã dùng; chạy lại khi đã quá hạn không cấp lại trọn SLA. | Cao     |
| TC-29 | SLA hoàn tất và trung bình phản hồi. | Tin Goni trước, H1 phản hồi sau; ticket hoàn tất đúng/sau hạn; biến thể từng dừng trước phản hồi. | Đọc firstResponse/resolve, gửi thêm bởi H2, mở lại ticket, đọc KPI. | Goni không ghi phản hồi đầu; H1 ghi một lần; đúng hạn met, sau hạn missed. Mở lại giữ mốc phản hồi đầu. Trung bình/elapsed tính phút làm việc từ tạo tới phản hồi, không trừ riêng dừng. | Cao     |
| TC-30 | Nhắc khách đúng chu kỳ. | waiting_customer, reminderDays=2; đồng hồ trước/đúng ngưỡng. | Đợi hoặc phối hợp chạy lịch trong môi trường thử; chạy lại; cho khách trả lời rồi đưa vào chờ lần hai; thử 0. | Chưa đủ không nhắc; đủ nhắc một lần, không đổi bước; lần chờ mới đủ ngày được nhắc lại. 0 tắt nhắc; đúng người mở/theo dõi nhận. | Cao     |
| TC-31 | Tự đóng và đồng bộ ngoài luồng. | resolved với autoCloseDays=3; ticket khác đã có khách trả lời; tác vụ đổi bước ngoài màn ticket. | Kiểm trước/đúng ngưỡng và chạy lịch lại; thử 0; mở chi tiết ticket có bước lệch. | Chỉ resolved đủ ngày tự closed một lần; đã về xử lý không tự đóng; 0 tắt. Bước lệch được đồng bộ ở chi tiết/lịch, mốc theo lúc đồng bộ; danh sách đơn thuần không bảo đảm đã đồng bộ. | Cao     |
| TC-32 | Goni trả lời tự động và nhánh không trả lời. | howto bật Goni; account tắt; kết nối/hạn mức được kiểm soát. | Tạo từng loại khi khả dụng, tắt, hết hạn mức, lỗi model hoặc outcome handoff. | Chỉ đủ điều kiện và answered có tin Goni; ticket vẫn new/chờ người xử lý, first_responded_at chưa ghi. Các nhánh còn lại không tạo tin giả và không làm tạo ticket thất bại. | Cao     |
| TC-33 | Gợi ý Goni không tự gửi. | H1 mở ticket có Goni khả dụng; có gợi ý thật. | Bấm Dùng gợi ý, sửa rồi gửi; thử Bỏ qua; thử response text null/lỗi. | Dùng chỉ điền bản nháp; gửi mới thành tin của H1 và áp SLA người thật. Bỏ qua không gửi. Rỗng/lỗi ẩn khung, không cản xử lý; ghi nhận cache theo hội thoại. | Trung bình |
| TC-34 | Lưu cấu hình chung và huỷ bản nháp. | Người H có settings; cấu hình đã biết. | Sửa SLA/gói/giờ làm việc/ngày nghỉ/số ngày/đánh giá/Goni; Áp dụng hoặc Xong trong hộp rồi tải lại trước lưu; sau đó sửa và Lưu thay đổi; thử Hủy. | Hộp giờ/gói chỉ cập nhật bản nháp; lưu chung mới bền vững. Hủy bỏ bản nháp; Goni chưa nối vẫn lưu được; thay đổi chung không tự cập nhật hàng loạt hạn ticket cũ. | Cao     |
| TC-35 | Biên và lỗi Thiết lập. | Người H có settings.      | Thử xử lý ngắn hơn phản hồi, 0/525.601 phút, hệ số 0,09/10,01, không ngày làm, giờ kết thúc trước bắt đầu, ngày sai, số ngày vượt giới hạn, gói trùng; gửi phần hợp lệ. | Web/API chặn theo BR-31/32, không lưu dở. PUT một phần giữ khoá bỏ qua; priority đang dùng không bị xoá. Web bật Goni mà không chọn loại thì khoá lưu. | Cao     |
| TC-36 | Sửa bước và loại theo giới hạn UI/API. | Người H có settings; bước/loại đang có ticket. | Đổi tên/clock/type bước rồi Lưu quy trình; thêm/tắt loại và Lưu loại; bấm Hủy trang chính; qua API thử bỏ bước bắt buộc/bước đang dùng và bỏ loại đang dùng. | Lưu riêng không bị Hủy trang hoàn tác. Web không có thêm/xoá bước; API giữ mã bắt buộc và bước còn ticket. Loại đang dùng bị bỏ khỏi payload thành ngưng dùng; ticket cũ vẫn đọc được. | Cao     |
| TC-37 | Realtime tin giữa hai công ty. | A1/A2/admin A/H1 đã nhận ticket cùng mở chi tiết; socket hoạt động. | A1 gửi rồi H1 gửi; quan sát frame và GET; kiểm sự kiện hội thoại khác; đối chiếu badge theo chu kỳ. | Đúng người nhận ChatMessageCreated trên kênh riêng; đúng conversationId làm mới sau gom sự kiện; hội thoại khác không làm mới ticket. Hai phía thấy tin, không dùng độ trễ 600 ms làm cam kết đầu cuối. | Cao     |
| TC-38 | Realtime quyền và giới hạn cập nhật. | Thêm A3/B/H2 chưa tham gia; hai phiên H mở ticket; có thể chỉ đổi step/note. | Gửi tin, ghi chú, đổi bước không gửi tin; quan sát từng kênh; tải lại để đối chiếu. | A3/B/người không thuộc audience không nhận tin; ghi chú không tới khách. Không mặc định mong bước/ghi chú cập nhật ngay phiên khác; ghi nhận hành vi hiện tại và giới hạn mục 15, tải lại thấy dữ liệu đã lưu đúng. | Cao     |
| TC-39 | Thông báo hỗ trợ và điều hướng. | Ticket có A1/A2, admin A không theo dõi, H1 phụ trách, H2 có handle. | Tạo sáu loại sự kiện thông báo; bấm ở từng phía; thử thiếu mã ticket hoặc H đã mất quyền. | Người mở/theo dõi nhận nhóm khách; phụ trách nhận tin khách, người được giao nhận giao việc; không gửi cho tác nhân. Admin không mặc nhiên nhận. URL theo ticketCode/phía; thiếu mã hoặc thiếu handle không điều hướng agent. | Cao     |
| TC-40 | Lỗi, lịch sử dài và hồi quy đường vào. | Ticket không tồn tại, lỗi mạng, ticket hơn 200 tin, dữ liệu extra; quyền Hội thoại khác nhau. | Mở lỗi/404 và thử lại; mở ticket dài; so sánh extra API/UI; vào URL thiết lập Hội thoại cũ và thử chat channel/DM khác công ty. | 404 có trang Không tìm thấy, lỗi khác có thử lại. Màn ticket chưa tải tiếp khi hasMoreMessages; extra chưa hiện dù API có. Redirect 307 đúng trang và giữ quyền panel; chat khác công ty không bị nới quyền bởi support. | Trung bình |

Nguồn đối chiếu ca kiểm: BE `tests/Workflow/Support/Ticket*Test.php`, `SupportPermissionResourcesTest.php`; FE `src/features/support-ticket/utils/__tests__/` và code màn/hook liên quan. Báo cáo lịch sử đã ghi các test tính năng đạt ở môi trường thử của tác giả, đồng thời có lỗi nền ở bộ Workflow và bộ unit web; không dùng báo cáo đó để kết luận 40 ca trên đã đạt dev ngày 31/10/2026.

## 15. Giới hạn đã biết và Câu hỏi mở

Các mục dưới không tự thay đổi phạm vi đã triển khai. Khi code khác plan/thiết kế/báo cáo, kỳ vọng hiện tại theo code được nêu trước; quyết định sửa cần BA/Dev chốt riêng.


 1. **Bằng chứng triển khai và tích hợp:** đã merge và đã dựng trên Test ngày 31/10/2026 (xem tài liệu DevOps, mục 11), nhưng chưa chạy bộ ca kiểm thử trên Test. Báo cáo backend còn ghi chưa kiểm MySQL, Reverb và Goni thật; báo cáo web ghi chưa chạy ghép backend thật. Cần xác nhận phiên bản đang chạy, migration/cài đặt/quyền/công tắc, scheduler, worker và kết quả các ca tranh chấp/realtime/model. Không suy "đã merge" thành "đã nghiệm thu". — Người chốt: Tester và DevOps, phối hợp Dev BE/FE — Hạn: trước nghiệm thu dev.
 2. **Đóng, mở lại và đánh giá:** câu kết quả cần đạt của plan nói hỏi đánh giá khi đóng, nhưng handler và phase chi tiết mở từ resolved. Đóng trước resolved thành canceled, không mở lại; câu xác nhận web lại nói có thể mở lại. `canReply` vẫn true ở resolved hết hạn, nên còn ô soạn nhưng gửi bị 43004; phía agent còn ô gửi ở closed/canceled rồi bị 43002. Cần chốt sửa câu/nút để khớp các nhánh này. — Người chốt: BA và Dev FE/BE — Hạn: trước chốt nghiệm thu vòng đời.
 3. **Tắt cửa sổ thời gian:** UI diễn đạt 0 ngày là tắt mở lại/không sửa đánh giá. Code dùng so sánh thời điểm: reopenDays=0 đặt hạn đúng lúc resolved, editDays=0 giữ cửa sổ tới đúng ratedAt; không có nhánh chặn riêng tại thời điểm bằng hạn. Đổi reopenDays không xoá hạn đã lưu của ticket cũ. Cần chốt kỳ vọng tại biên bằng hạn và tác động lên ticket cũ. — Người chốt: BA và Dev BE — Hạn: trước nghiệm thu ca biên thời gian.
 4. **Realtime chưa bao phủ mọi cập nhật:** thiết kế yêu cầu nhận tin mới và code đã có hook chat, nhưng không có sự kiện ticket riêng cho chỉ đổi bước/giao người/ưu tiên/đánh giá. Notes dùng cache và hội thoại khác; hàng chờ không nghe tất cả ticket. Badge hỏi lại 60 giây không bảo đảm hàng chờ/chi tiết/notes cập nhật tức thì. Cần chốt phạm vi nghiệm thu realtime và nhu cầu bổ sung. — Người chốt: BA, Dev FE/BE và Tester — Hạn: trước nghiệm thu realtime.
 5. **Thiết lập trên ticket đang tồn tại:** writer đổi cấu hình mà không tính lại hàng loạt dueAt hoặc mốc dừng. Khi đọc/tính tiếp, SLA dùng cấu hình hiện tại với hạn đã lưu; đổi clock của bước không cập nhật ngay sla_paused_at của ticket đang đứng tại bước đó. plan_type được chụp khi tạo, trong khi thông tin công ty có thể theo gói hiện tại. Cần chốt chính sách áp dụng cấu hình/gói mới và cách kiểm ticket cũ; không mô tả là luôn chỉ tác động ticket mới. — Người chốt: BA và Dev BE — Hạn: trước cho phép đổi SLA trên môi trường dùng chung.
 6. **Quy ước ngày và thời gian đã phản hồi:** một ngày SLA là 480 phút, lịch mặc định là 570 phút liên tục/ngày. elapsedMinutes và KPI trung bình tính phút làm việc từ tạo đến phản hồi, chưa trừ thời gian tạm dừng, dù hạn SLA đã được dời khi chạy lại. Lỗi đọc lịch nghỉ HRM hiện chỉ ghi lỗi và tiếp tục với ngày nghỉ thêm, không chặn ticket. Cần xác nhận đây là quy ước được BA chấp nhận và cách diễn đạt. — Người chốt: BA, Dev BE và DevOps — Hạn: trước nghiệm thu SLA.
 7. **Giới hạn form và thiết kế:** thiết kế tạo mới ghi 20 MB mỗi tệp; code kiểm 2 MiB/5 MiB, tổng 15 MiB, tối đa 10 tệp trên web, trong khi API nhận 20 media. Tiêu đề web 191, API 255; form không kiểm tối thiểu 3 ký tự. Nhãn Ảnh chụp của loại bug chỉ được backend kiểm có media, không bắt buộc kiểu ảnh. Cần thống nhất câu chữ và giới hạn mong muốn; tài liệu hiện giữ đúng mỗi lớp. — Người chốt: BA và Dev FE/BE — Hạn: trước chốt ca dữ liệu biên.
 8. **Tạo thay khách và hàng chờ:** báo cáo web ban đầu nói chưa làm tạo thay, phần cập nhật và code đã có. Web bỏ loại cần tệp, không chọn người theo dõi và dùng ưu tiên meta phiên nhà thay vì công ty khách vừa chọn; API hỗ trợ rộng hơn. Ô tìm hứa tìm công ty nhưng q chỉ tìm mã/tiêu đề; xem ticket resolved/closed/canceled qua status mới có ở API. Cần chốt bổ sung UI hay giữ giới hạn sử dụng này. — Người chốt: BA và Dev FE — Hạn: trước nghiệm thu thao tác Gopany.
 9. **Phạm vi sửa quy trình:** API cho thêm/bỏ bước không bị ràng buộc, nhưng web chỉ sửa bước có sẵn. Mã bước và mã nhóm trạng thái chi phối hành vi; đổi stepType không đổi định nghĩa closed/canceled. `options.allowed` chỉ kiểm tác nhân bước đích, không bảo đảm Workflow cho chuyển; API ticket chưa nhận input cho transition có form. Cần quy định cấu hình hỗ trợ được phép dùng và thao tác nào thực hiện tại màn Workflow. — Người chốt: BA và Dev BE/FE — Hạn: trước bàn giao Thiết lập.
10. **Lịch sử dài và ô bổ sung:** backend lấy tối đa 200 tin gốc/ghi chú mỗi lần, có cờ còn dữ liệu; parser/màn ticket chưa tải tiếp. API trả `extra`, nhưng hai màn chi tiết chưa trình bày các ô này; đổi loại cũng không yêu cầu điền lại. Cần chốt cách người xử lý đọc thông tin khách bắt buộc nhập và lịch sử cũ. — Người chốt: BA và Dev FE/BE — Hạn: trước nghiệm thu ticket dài và loại Báo lỗi.
11. **Nội dung định dạng và Goni:** báo cáo web cũ nói chuyển HTML thành chữ thường, nhưng code hiện có TicketRichEditor/TicketRichContent, gửi/hiển thị HTML đã lọc. Thiết kế cột Goni có bài hướng dẫn theo nội dung nhập; code chỉ hiện lời giới thiệu theo loại, không kiểm connected tại form tạo. Job Goni chưa có chốt bỏ đăng khi ticket đã đóng hoặc người xử lý đã trả lời trước lúc job hoàn thành. Cần kiểm tích hợp và chốt xử lý kết quả đến muộn, đồng thời không dùng báo cáo cũ làm kỳ vọng chữ thường. — Người chốt: BA, Dev Goni/BE/FE và Tester — Hạn: trước bật Goni cho khách.
12. **Quyền người thao tác và người được giao:** code cho mọi khách có quyền xem sửa đánh giá chung; mọi người H có handle xử lý mọi ticket và có thể sửa thuộc tính/ghi chú/liên kết dù ticket đóng. Khi giao, backend chỉ xác minh UID thuộc H, chưa bắt buộc người được giao có handle. Danh sách nhận realtime của người H đã tham gia được suy từ dữ liệu, không hỏi lại handle trong job. Cần xác nhận hành vi giao người không quyền và thu hồi quyền sau khi tham gia bằng kiểm tích hợp; không tự diễn giải quyền thành chỉ người mở hoặc chỉ phụ trách được thao tác. — Người chốt: BA và Dev BE — Hạn: trước nghiệm thu phân quyền.
13. **Phần Hội thoại và thông báo:** thiết kế có công tắc "Chỉ nhân viên được phân công xem hội thoại", nhưng báo cáo/code phần chuyển trang chỉ giữ các panel hiện có, không thêm công tắc này. Thông báo SUPPORT đã có định tuyến web ở bản hiện tại, khác ghi chú backend ban đầu nói app chưa hỗ trợ; chưa có tab SUPPORT riêng. Admin khách có quyền xem/realtime nhưng không tự nhận thông báo HRM nếu không mở/theo dõi. Cần xác nhận các khác biệt này trong bàn giao, không coi công tắc/tab chưa làm là tính năng đã có. — Người chốt: BA và Dev FE — Hạn: trước nghiệm thu hồi quy menu/thông báo.

Nguồn cho các điểm mở: các handler/presenter/clock được dẫn ở mục 9; FE `src/features/support-ticket/{components/ticket-rich-editor.tsx,components/ticket-rich-content.tsx,components/customer/customer-ticket-page.tsx,components/agent/agent-ticket-page.tsx,components/agent/create-ticket-dialog.tsx,utils/parse-support.ts,hooks/use-support-realtime.ts}`; BE `src/Workflow/Infrastructure/Support/{Jobs/ReplyToTicketJob.php,TicketGoni.php,SupportConversationAccess.php}`; plan, hai báo cáo và các thiết kế được dẫn ở đầu tài liệu.

## 16. Change Log — Lịch sử thay đổi

| Phiên bản | Ngày | Người cập nhật | Nội dung |
|-----------|------|----------------|----------|
| 1.0.0     | 31/10/2026, Asia/Saigon. | Codex.         | Viết NR-SUPPORT-01 theo code hai repo; phủ hai phía và Thiết lập với 24 FR, 34 BR, 16 AC, 40 TC; đối chiếu plan/báo cáo/thiết kế và ghi các điểm cần chốt. Chỉ kiểm tĩnh tài liệu, chưa thực thi ca kiểm trên môi trường chạy thật. |
