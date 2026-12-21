---
featureId: CR-RESPONSIVE-HOI-THOAI
caseCode: RPHT
title: "[Zalo Chat] Tối ưu responsive giao diện hội thoại"
sourceDoc: "tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại.md (Change Request, 22/10/2026, BA Nguyễn Thị Phương Thảo, Status Approved, Priority High, ID N/A; Outline updatedAt 2026-10-26; tải 2026-12-17; 168 dòng, nội dung từ dòng 3)"
specDependencies: "tailieu/G036 - Giao diện khung hội thoại.md · tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat.md · tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md · tailieu/outline-2026-12-17/[NR-CR] [Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại.md"
createdBy: QA
createdAt: 2026-12-17
phase: 1 — intake & classification (CHƯA có plan / case)
status: ok
lane: normal
---

# INTAKE — CR-RESPONSIVE-HOI-THOAI (Z01) Tối ưu responsive giao diện hội thoại

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case.
> **Quy ước trích dẫn:** `ZRP:<dòng>` = dòng trong file nguồn chính (bản Outline 17/12, hiệu lực). `ZKG:<dòng>` = `[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat.md` (bản Outline 17/12, Z04). `ZNG:<dòng>` = `[NR-CR] [Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại.md` (Z02). `ZPN:<dòng>` = `[CR-NR] … Bổ sung vai trò phó nhóm.md` (Z07). `ZDD:<dòng>` = Z08 soạn tin. `G036:<dòng>` = `tailieu/G036 - Giao diện khung hội thoại.md`. `NRTK:<dòng>` = `tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md`. `G036TC:<dòng>` = `wiki/qa/features/G036/04-testcases.md`.
> **Quy ước project (brief `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`):** không có FEAT spine / `.project-config.yml` → config inline; featureId `CR-RESPONSIVE-HOI-THOAI`, mã case `RPHT`; không claim, không tick FEAT §4.4; automation chưa cấu hình → chỉ design.

## 1. Nguồn và AC-source (B1)

- **AC-source = CR (Approved)**: §7 Business Rules BR-01…BR-20 (ZRP:105-124), §8 Acceptance Criteria AC-01…AC-31 dạng Given/When/Then (ZRP:131-161), bổ trợ §5 Change Detail CR-01, CR-02 (ZRP:64-65), §6 Bố cục responsive (ZRP:74-98). Đủ để suy ra kỳ vọng. **Không `blocked-no-ac`.**
- **Tài liệu ĐÃ đánh mã** BR-nn / AC-nn / CR-nn → **không gán mã mới**; planner/writer dùng đúng mã gốc. Bảng ánh xạ mã ↔ dòng nguồn ở §2.
- Không có ảnh đính kèm, không có Figma. Change Log trống (ZRP:166-168). Không có số px cho chiều rộng thanh Thông tin hội thoại ("mức nhỏ nhất hiện tại") và giới hạn resize danh sách — xem Q-01.
- **Phạm vi (ZRP:44-52):** chỉ web desktop; bố cục danh sách hội thoại / nội dung chat / vùng chưa chọn hội thoại theo chiều rộng trang (880 / 1220 px), icon quay lại danh sách, thanh Thông tin hội thoại cố định chiều rộng + sidebar/drawer/tự ẩn/hiện lại, chặn cuộn nền khi drawer, kéo resize danh sách theo trạng thái, truncate, tin nhắn/ảnh/file/soạn tin khi resize, giữ nội dung soạn / vị trí đọc / vị trí cuộn danh sách.
- **Ngoài phạm vi (ZRP:56-58) — KHÔNG viết case:** thay đổi chức năng / dữ liệu / phân quyền của hội thoại, tin nhắn, thông tin khách hàng · thay đổi cách hiển thị nội dung bên trong thanh Thông tin hội thoại · cơ chế ẩn/hiện top bar và thanh điều hướng chung của Gopany.
- **So delta với bản cũ** (`tailieu/[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại (1) (1).md`, thêm bản `(1).md` cùng tên): đối chiếu từng mục §1-§8 bằng mắt, **không thấy khác biệt về nội dung** (20 BR, 31 AC, 2 CR, cùng ngưỡng 880/1220 px); chỉ khác định dạng (dấu nháy `"…"` ↔ `“…”`, `&nbsp;`, vài chỗ in đậm trong bảng §6.2 bị lỗi cú pháp markdown ở ZRP:82, :84). Chưa chạy công cụ diff — nếu Hồng cần chắc chắn 100% thì nhờ `diff` trên máy. Bản 17/12 dùng làm nguồn.

## 2. Trục truy vết (mã gốc của tài liệu)

### 2.1 Business Rule — 20

| BR | Hạng mục | Nội dung rút gọn | Dòng | AC liên quan |
|---|---|---|---|---|
| BR-01 | Danh sách cạnh nội dung chat | `>= 880`: có hội thoại → danh sách + chat; chưa có → danh sách + vùng "chưa chọn hội thoại" | ZRP:105 | AC-07[1], AC-21[1][2], AC-24[1] |
| BR-02 | Resize xuống `< 880` | Có hội thoại: ẩn danh sách, chat mở rộng, hiện icon quay lại; chưa có: ẩn vùng thông báo, danh sách giãn toàn khu vực; thanh Thông tin đang mở thì tự ẩn | ZRP:106 | AC-05, AC-07[2], AC-20 |
| BR-03 | Quay lại danh sách | Click icon → danh sách giãn toàn khu vực, **giữ vị trí cuộn**, không cuộn về đầu; giữ hội thoại đã chọn + nội dung soạn + đính kèm + trả lời; không đổi sắp xếp | ZRP:107 | AC-08, AC-09, AC-27[3], AC-28[3] |
| BR-04 | Mở rộng lên `>= 880` | Còn chọn hội thoại (kể cả sau "quay lại") → danh sách + chat; chưa chọn → danh sách + vùng thông báo; đã đóng hội thoại → vùng thông báo, không tự mở lại; **không** hiện icon quay lại | ZRP:108 | AC-10, AC-11, AC-22 |
| BR-05 | Chiều rộng thanh cố định | Bằng mức nhỏ nhất hiện tại ở cả sidebar + drawer; chặn kéo resize mọi kích thước; hover biên không con trỏ/dấu hiệu | ZRP:109 | AC-01, AC-02 |
| BR-06 | Chế độ khi mở thanh | `>= 1220` sidebar (cạnh chat); `< 1220` drawer lớp trên, bố cục chat phía sau giữ nguyên | ZRP:110 | AC-01, AC-04, AC-06 |
| BR-07 | Tự ẩn khi `< 1220` | Sidebar → tự ẩn; user mở lại thì là drawer; danh sách + chat vẫn cùng hiện ở 880-1220 | ZRP:111 | AC-03, AC-04 |
| BR-08 | Mở lại drawer rồi thu hẹp | Mở ở 880-1220: không tự đóng trong khoảng này, xuống `< 880` thì tự ẩn cùng danh sách; mở ở `< 880`: không tự đóng khi tiếp tục thu hẹp | ZRP:112 | AC-04, AC-05, AC-06, AC-20 |
| BR-09 | Hiển thị lại khi mở rộng | Ẩn do resize + chưa chủ động đóng → `>= 1220` tự hiện sidebar; 880-1220 vẫn ẩn; drawer → `>= 1220` thành sidebar; chưa mở → không tự mở; đã chủ động đóng → không tự mở (mở lại thì theo lựa chọn mở mới nhất) | ZRP:113 | AC-16, AC-17, AC-18 |
| BR-10 | Đóng thanh | Sidebar: icon đóng, chat giãn vào phần của sidebar; drawer: icon đóng hoặc click backdrop, bố cục chat giữ nguyên; sau khi chủ động đóng không tự mở lại khi resize | ZRP:114 | AC-12, AC-13, AC-19[1][2] |
| BR-11 | Click ngoài thanh | Drawer: click backdrop chỉ đóng, không mở link / không kích hoạt nút / không thực hiện chức năng tin phía dưới; sidebar: click chat không đóng | ZRP:115 | AC-13[2], AC-14 |
| BR-12 | Chặn cuộn nền khi drawer | Cuộn trong drawer chỉ cuộn drawer; cuộn tới đầu/cuối rồi tiếp tục không cuộn nền; cuộn trên backdrop không đổi vị trí nền | ZRP:116 | AC-15, AC-19, AC-30[3] |
| BR-13 | Resize nhiều lần / nhiều khoảng | Tự ẩn ở `< 1220` và `< 880`; mở lại drawer rồi resize cùng khoảng không đóng; qua lại ngưỡng thì áp dụng lại tự ẩn; resize thẳng qua nhiều khoảng → theo kích thước cuối, không cần dừng từng ngưỡng | ZRP:117 | AC-20 (+ AC-05, AC-19[3][4]) |
| BR-14 | Kéo resize danh sách | `>= 880`: giữ thao tác + giới hạn hiện tại, không đẩy chat ra ngoài / che nút gửi; `< 880`: chặn, hover biên không con trỏ; mở rộng lại `>= 880` thì cho kéo lại | ZRP:118 | AC-21, AC-22 |
| BR-15 | Truncate | Tên hội thoại, xem trước trong danh sách, các trường một dòng: `…` ở cuối, một dòng, không che thời gian/badge/thao tác; chỉ cắt phần hiển thị, giữ dữ liệu gốc; tin trong chat xuống dòng | ZRP:119 | AC-25 (+ AC-07[2]) |
| BR-16 | Tin nhắn + soạn tin khi resize | Tin xuống dòng theo chiều rộng chat; ảnh giữ tỷ lệ; file / vùng trả lời / soạn tin / nút gửi không chen lấn, không che nhau, không bị đẩy ra ngoài; nội dung dài dùng cuộn của từng khu vực | ZRP:120 | AC-26, AC-30 |
| BR-17 | Giữ nội dung đang soạn | Resize / mở-đóng thanh / chuyển qua lại danh sách ↔ chat không mất nội dung nhập, ảnh, file đính kèm, trạng thái trả lời; không tự gửi, không đổi hội thoại, không tải lại trang | ZRP:121 | AC-09, AC-27 |
| BR-18 | Giữ vị trí đọc | Đang ở cuối → vẫn thấy tin mới nhất; đã cuộn lên đọc → phần đang đọc vẫn trong vùng nhìn, không nhảy về mới nhất (sau resize, sau quay lại + chọn lại); mở/đóng drawer không đổi vị trí cuộn chat | ZRP:122 | AC-10, AC-27, AC-28 |
| BR-19 | Popup phía trên thanh | Popup nhận tương tác trước; đóng/hủy popup không đóng thanh, không kích hoạt chat dưới; drawer vẫn chặn cuộn nền | ZRP:123 | AC-29 |
| BR-20 | Áp dụng khi vào khu vực Hội thoại | Theo chiều rộng + hội thoại đang chọn (`>= 880` / `< 880`); giảm chiều cao cửa sổ vẫn dùng được thao tác gửi / đóng thanh / quay lại; zoom trong phạm vi desktop hỗ trợ vẫn theo chiều rộng trang | ZRP:124 | AC-23, AC-24, AC-30, AC-31 |

### 2.2 Acceptance Criteria — 31

| AC | Kịch bản | Dòng | BR chính | Ghi chú |
|---|---|---|---|---|
| AC-01 | Chiều rộng thanh cố định (sidebar `>= 1220` / drawer `< 1220`) qua đóng-mở lại | ZRP:131 | BR-05, BR-06 | Số px: Q-01 |
| AC-02 | Chặn kéo resize thanh (hover biên + kéo ngang) | ZRP:132 | BR-05 | Icon đóng + chức năng vẫn dùng được |
| AC-03 | Thu hẹp từ `> 1220`: đến 1220 vẫn hiện; xuống 880-1220 thì tự ẩn, không thành drawer | ZRP:133 | BR-07 | Biên 1220 / 1219 |
| AC-04 | Mở lại thanh ở 880-1220 → drawer, không tự đóng khi resize trong khoảng | ZRP:134 | BR-06, BR-07, BR-08 | |
| AC-05 | Drawer đang mở ở 880-1220: đến 880 vẫn mở; `< 880` → danh sách + thanh tự ẩn, hiện icon quay lại | ZRP:135 | BR-02, BR-08 | Biên 880 / 879 |
| AC-06 | Mở lại thanh khi `< 880` → drawer, không tự đóng khi thu hẹp tiếp; đóng bằng icon / backdrop | ZRP:136 | BR-06, BR-08 | |
| AC-07 | Chưa chọn hội thoại: đến 880 vẫn cạnh nhau; `< 880` → vùng thông báo ẩn, danh sách giãn, thời gian/badge/trạng thái không bị che | ZRP:137 | BR-01, BR-02, BR-15 | |
| AC-08 | `< 880` chỉ danh sách: chọn hội thoại → hiện chat, ẩn danh sách, hiện icon quay lại | ZRP:138 | BR-03 | |
| AC-09 | Quay lại danh sách giữ vị trí cuộn danh sách + hội thoại đã chọn + nội dung soạn / ảnh / file / trả lời | ZRP:139 | BR-03, BR-17 | Dữ liệu: danh sách đủ dài để cuộn |
| AC-10 | Sau "quay lại" mở rộng `>= 880` → danh sách cạnh chat, phần đang đọc vẫn trong vùng nhìn, không icon quay lại | ZRP:140 | BR-04, BR-18 | GA-02 |
| AC-11 | Sau khi đóng hội thoại, mở rộng `>= 880` → vùng thông báo, không tự mở lại | ZRP:141 | BR-04 | Thao tác "đóng hội thoại": Q-02 |
| AC-12 | Đóng sidebar (`>= 1220`): chat giãn vào phần của sidebar | ZRP:142 | BR-10 | |
| AC-13 | Đóng drawer: [1] icon đóng; [2] click backdrop (không kích hoạt link/nút/tin phía dưới); bố cục + vị trí cuộn chat giữ nguyên | ZRP:143 | BR-10, BR-11 | Phạm vi backdrop: Q-05 |
| AC-14 | Sidebar: click vào chat không đóng thanh | ZRP:144 | BR-11 | |
| AC-15 | Drawer: [1] cuộn trên backdrop không cuộn nền, drawer không đóng; [2] cuộn drawer tới đầu/cuối rồi tiếp tục không cuộn nền | ZRP:145 | BR-12 | |
| AC-16 | `< 880` thanh ẩn do resize, chưa chủ động đóng → mở rộng 880-1220: thanh vẫn ẩn, không tự thành drawer | ZRP:146 | BR-09 | |
| AC-17 | Drawer → mở rộng `>= 1220` → sidebar, chiều rộng giữ nguyên | ZRP:147 | BR-09 | |
| AC-18 | 4 trạng thái thanh [1] chưa mở [2] ẩn do resize [3] đã chủ động đóng [4] đóng rồi mở lại rồi ẩn do resize → mở rộng `>= 1220` | ZRP:148 | BR-09, BR-10 | Mặc định + phạm vi cờ: Q-03, Q-04 |
| AC-19 | Sau 4 cách drawer biến mất (đóng icon / backdrop / thu hẹp `< 880` / mở rộng `>= 1220`) chat cuộn lại được, không nhảy về mới nhất | ZRP:149 | BR-12, BR-10 | |
| AC-20 | Thu hẹp thẳng `>= 1220` → `< 880`; mở lại drawer, mở rộng 880-1220 (drawer vẫn mở), thu hẹp lại `< 880` → cùng tự ẩn | ZRP:150 | BR-13, BR-08 | |
| AC-21 | Kéo resize danh sách: [1][2] `>= 880` resize theo giới hạn hiện tại, chat/nút gửi không bị đẩy; [3] `< 880` chặn, không con trỏ | ZRP:151 | BR-14 | Giới hạn: Q-01 |
| AC-22 | Mở rộng `>= 880` → kéo resize danh sách hoạt động lại | ZRP:152 | BR-14 | |
| AC-23 | Mở Chăm sóc khách hàng → Hội thoại khi A đang chọn: [1] `>= 880` danh sách + chat A; [2] `< 880` chỉ chat A + icon quay lại | ZRP:153 | BR-20 | Chồng Z04 (vào khu vực) |
| AC-24 | Như AC-23 khi chưa chọn hội thoại: [1] danh sách + vùng thông báo; [2] chỉ danh sách giãn | ZRP:154 | BR-20, BR-01 | |
| AC-25 | Truncate tên + xem trước (danh sách) + tên đầu chat không che icon quay lại / thao tác đầu hội thoại; dữ liệu gốc giữ nguyên | ZRP:155 | BR-15 | Chồng Z02 |
| AC-26 | Tin văn bản dài / ảnh / file / vùng trả lời / soạn tin khi thu hẹp, thanh đóng hoặc sidebar | ZRP:156 | BR-16 | |
| AC-27 | Đang ở cuối + đã soạn + đính kèm + trả lời: resize / mở-đóng thanh / quay lại + chọn lại → tin mới nhất + nội dung giữ nguyên, không tự gửi | ZRP:157 | BR-17, BR-18 | |
| AC-28 | Đã cuộn lên đọc: resize / mở-đóng drawer / quay lại + chọn lại → giữ phần đang đọc | ZRP:158 | BR-18 | GA-02, Q-07 |
| AC-29 | Popup từ chức năng trong thanh: popup nhận tương tác trước, không đóng thanh, drawer vẫn chặn cuộn | ZRP:159 | BR-19 | Q-15 |
| AC-30 | Giảm chiều cao cửa sổ: [1] thanh đóng [2] sidebar [3] drawer — cuộn chat / danh sách, nút gửi / quay lại / đóng vẫn dùng được | ZRP:160 | BR-20, BR-16, BR-12 | Ngưỡng chiều cao: Q-09 |
| AC-31 | Đổi mức zoom + resize: bố cục theo chiều rộng trang hiện tại, không cắt/chen/che | ZRP:161 | BR-20 | Phạm vi zoom: Q-06 |

### 2.3 Quy tắc có trong BR / §6 nhưng **không có AC riêng** → nhóm A (Expected đúng chữ tài liệu, Trace ghi BR / mục §6)

| Quy tắc | Dòng | Trace |
|---|---|---|
| Thao tác quay lại không thay đổi quy tắc sắp xếp danh sách | ZRP:107 | BR-03 |
| Resize không tự gửi tin, không đổi hội thoại đã chọn, không tải lại trang | ZRP:121 | BR-17 |
| Backdrop trong suốt: không phủ màu, không làm tối, không blur; phần chat ngoài drawer giữ nguyên màu / độ rõ | ZRP:36, :96 | §6.3 Drawer + Định nghĩa Backdrop |
| Hover đường biên thanh Thông tin / danh sách không hiện con trỏ + dấu hiệu resize (biên thanh `ZRP:97`, biên danh sách `< 880` `ZRP:98`) | ZRP:97-98 | BR-05, BR-14 |
| Thời gian / badge / trạng thái nằm trong từng dòng hội thoại, không bị che / đẩy ra / cắt | ZRP:93 | §6.3 |
| Resize thẳng qua nhiều khoảng → theo kích thước cuối, không cần dừng từng ngưỡng | ZRP:117 | BR-13 |
| Mở/đóng drawer không đổi vị trí cuộn chat phía sau | ZRP:122 | BR-18 |
| Định nghĩa phạm vi đo: chiều rộng viewport CSS px, tính cả thanh điều hướng Gopany, không tính khung trình duyệt | ZRP:74-75 | §6.1 |

## 3. Risk assessment (B2–B3)

7 QA flag, đối chiếu `wiki/RISK_LANES.md` § Lanes — QA (dòng 165-182):

| Flag | Có? | Lý do |
|---|---|---|
| `data-integrity` | không | Không tính tiền / tồn / số dư / migration. Có rủi ro **mất nội dung đang soạn / đính kèm** khi resize (BR-17) nhưng đó là dữ liệu phiên giao diện, không phải dữ liệu nghiệp vụ → ghi vào ưu tiên P1 của case chứ không nâng flag |
| `security-test` | không | Out of scope: không đổi quyền / dữ liệu hội thoại (ZRP:56) |
| `regression-scope` | **CÓ** | Đổi bố cục màn hình chính đã ship (danh sách + chat + panel Thông tin) và hành vi panel — chạm G036 (khung chat), NR xem thông tin TK / nhóm chung, Z02 / Z04 trên cùng màn hình; case hiện có phải kiểm lại ở nhiều chiều rộng |
| `cross-service-e2e` | không | Thuần FE / layout, không xuyên service |
| `multi-tenant-isolation` | không | Không đổi dữ liệu / phân quyền |
| `flaky-risk` | **CÓ** | Phụ thuộc ngưỡng chiều rộng (880 / 1220, biên 879/880/1219/1220, làm tròn px khi zoom), thứ tự resize, vị trí cuộn, hiệu ứng mở/đóng drawer, tải danh sách lazy → case dễ chập chờn nếu không chờ ổn định bố cục |
| `no-ac-source` | không | Có BR/AC đầy đủ |

- **Số flag (ngoài no-ac-source) = 2** → **lane `normal`**. **Hard gate QA: không chạm** (data-integrity / security-test / cross-service-e2e / multi-tenant-isolation đều không). → `status: ok`, không dừng xin xác nhận scope.
- Không có mâu thuẫn giữa claim và nội dung (FEAT spine không tồn tại, không có lane claim sẵn).
- **Test depth:** Happy / Edge / Error phủ **đủ mọi AC** (31 AC, 20 BR) + biên ngưỡng + chuyển trạng thái. Vì có `flaky-risk` nên thêm một nhóm exploratory nhỏ (resize lặp, kéo cửa sổ liên tục) dạng nhóm B; không bắt buộc automation regression (high-risk mới có) và automation chưa cấu hình → chỉ design.

## 4. Test types + skills đề xuất (B5–B6)

| Test type | Bật? | Ghi chú |
|---|---|---|
| `acceptance` | có | 31 AC + 20 BR |
| `system` | có | Máy trạng thái thanh Thông tin (mở / đóng / ẩn do resize / chủ động đóng) × 3 khoảng chiều rộng × có/không hội thoại |
| `regression` | có (`regression-scope`) | G036 (khung chat 390-1600 px), NR nhóm chung / thành viên sidebar, Z02 truncate dòng xem trước — xem §6; chỉ ghi vào case QA bổ sung, không viết lại case của feature khác |
| `exploratory` | có (`flaky-risk`) | Kéo cửa sổ liên tục, resize nhanh qua nhiều ngưỡng, zoom, popup mở lúc resize |
| `a11y` | có, mức nhẹ | Feature có UI + chạm luồng chính; tài liệu **không** có AC a11y → chỉ case nhóm B ĐO & GHI (phím Esc, focus drawer, nhãn icon) theo Q-10, không khẳng định Expected |
| `e2e` | không | Không xuyên FE↔BE đáng kể; gửi tin chỉ để làm dữ liệu |
| `perf-smoke` | không | Không có yêu cầu hiệu năng; hiệu ứng mờ/giật chỉ ghi ở exploratory |

Skills downstream nên nạp: `qa-test-design` (boundary 879/880/1219/1220, state-transition, decision-table cho §6.2, pairwise: khoảng rộng × trạng thái thanh × có hội thoại), `qa-test-types`, `qa-test-data` (danh sách đủ dài để cuộn; tên hội thoại / xem trước rất dài; tin chữ dài, ảnh ngang / dọc, file; hội thoại cá nhân + nhóm), `qa-defect`, `qa-exit-criteria`. `qa-e2e-playwright` chỉ tham khảo (viewport resize, axe) — chưa có automation. KHÔNG nạp `qa-testcase-mobile`.

## 5. Câu hỏi cho BA (Q) — 16 câu: **5 chặn nhóm**, 11 không chặn

Quy ước: **Chặn** = chặn một nhóm case; case viết đủ bước / dữ liệu, Expected ghi `Chờ Q-nn`, Note "KHÔNG tính phủ". **Không chặn** = viết theo cách hiểu / GA hoặc ĐO & GHI. Không có Q chặn toàn cục.

| Q | Câu hỏi | Nguồn | Mức | Case bị ảnh hưởng |
|---|---|---|---|---|
| Q-01 | "Mức nhỏ nhất hiện tại" của thanh Thông tin hội thoại và "giới hạn resize hiện tại" của danh sách là bao nhiêu px? (G011 Panel Thông tin không mô tả resize → không có baseline trong spec) | ZRP:47, :109, :118 | Không chặn | AC-01, AC-17, AC-21: ĐO & GHI từ build, so bằng nhau giữa sidebar / drawer / các lần mở (GA-06) |
| Q-02 | "Đóng cuộc hội thoại bằng thao tác hiện tại" là thao tác nào (nút ở đầu chat? phím Esc? chọn mục khác?) và có dùng được ở `< 880 px` khi chỉ còn chat? | ZRP:108, :141 | **Chặn** | AC-11, BR-04 gạch 3, ~4-6 case |
| Q-03 | Trạng thái mặc định của thanh Thông tin khi user vừa mở một hội thoại ở `>= 1220` (mở sẵn hay đóng)? Phân biệt "chưa từng mở" (AC-18[1]) và "đã chủ động đóng" ở lần đầu vào hội thoại như thế nào? | ZRP:113, :148 | **Chặn** | AC-18[1][3], BR-09 gạch 3-4 |
| Q-04 | Cờ "ẩn do resize" / "đã chủ động đóng" lưu theo **từng hội thoại** hay chung cả khu vực Hội thoại? Chuyển sang hội thoại khác khi sidebar / drawer đang mở thì thanh giữ mở hay đóng? (NRTK:161 / AC-43 NRTK:576 chỉ nói sidebar hiển thị thông tin của hội thoại mới ở `>= 1220`) | ZRP:113-114 | **Chặn** | AC-18, chuyển hội thoại khi thanh mở (~5-8 case) |
| Q-05 | Phạm vi backdrop của drawer: phủ toàn viewport hay chỉ khu vực hội thoại? Click lên thanh điều hướng trái / danh sách hội thoại khi drawer mở: chỉ đóng drawer, hay vừa đóng vừa kích hoạt? ("phía dưới vị trí click") | ZRP:36, :96, :115, :143 | **Chặn** | AC-13[2], AC-15[1], BR-11 phần click ngoài chat (~4-6 case) |
| Q-06 | "Phạm vi zoom đang hỗ trợ" là bao nhiêu (vd 50%-200%)? Có kiểm tại chính các mốc 880 / 1220 CSS px khi zoom tạo giá trị lẻ không? | ZRP:124, :161 | **Chặn** | AC-31 (~4 case) |
| Q-07 | BR-18 (chọn lại cùng hội thoại sau "quay lại" giữ phần đang đọc, không nhảy về mới nhất) áp dụng riêng luồng `< 880`, hay mọi lần chọn lại cùng hội thoại (cả `>= 880`, A → B → A)? G036 BR26 quy định "mở hội thoại luôn ở tin mới nhất" (G036:159) | ZRP:122 vs G036:159 | Không chặn (GA-02) | AC-10, AC-27[3], AC-28[3] |
| Q-08 | Cận dưới / cận trên chiều rộng trang "desktop" hỗ trợ (G036 BR28 chỉ nói 390-1600)? Và ranh giới "mobile" ở Z02 (ZNG:74, :84: tên người gửi > 20 ký tự rút gọn trên mobile) có trùng `< 880 px` không? | ZRP:24, :44 | Không chặn (GA-03) | Dải kiểm biên; rà chéo Z02 |
| Q-09 | "Giảm chiều cao cửa sổ" đến mức nào thì phải còn dùng được nút gửi / đóng thanh / quay lại? | ZRP:124, :160 | Không chặn (GA-07) | AC-30 |
| Q-10 | Chi tiết UI không đặc tả: phím Esc có đóng drawer? focus vào drawer / trả focus khi đóng? nhãn + tooltip icon quay lại / icon đóng (G036 BR28: mọi nhãn có tiếng Anh, G036:161)? hiệu ứng mở/đóng drawer (có / thời lượng)? | ZRP:91, :96 | Không chặn | Case nhóm B ĐO & GHI, không khẳng định Expected |
| Q-11 | Nút Back / Forward của trình duyệt khi đi từ chat ↔ danh sách ở `< 880`: URL có đổi không, Back có đưa về danh sách không? (Z04 chỉ nêu Back/Forward giữa các mục — ZKG:104) | — | Không chặn | 1-2 case ĐO & GHI |
| Q-12 | Khi quay lại danh sách, từ khoá tìm kiếm / bộ lọc / tab (Z05, G017, G020) có giữ không? Nếu có tin mới làm đổi thứ tự danh sách trong lúc đang ở chat, "vị trí cuộn trước khi mở" hiểu theo px hay theo hội thoại? | ZRP:107 | Không chặn | AC-09 phần mở rộng, ĐO & GHI |
| Q-13 | Tin mới đến hội thoại đã chọn **trong lúc chỉ hiển thị danh sách** (`< 880`, chat đang ẩn): có đánh dấu đã đọc / tăng badge / cập nhật xem trước không? Khi chọn lại có hiển thị đúng tin mới? (G036 BR27: gửi "đã đọc" sau khi tải xong — G036:160) | ZRP:107, :157 | Không chặn | Case exploratory, ĐO & GHI |
| Q-14 | Các sidebar thay thế vị trí thanh Thông tin (Sidebar Thành viên, Sidebar Nhóm chung — NRTK:75, :298-299) và các lối mở thanh khác (chip Nhóm chung, "Nhắn tin" từ popup Thông tin nhóm — NRTK:157, AC-40/42 :573, :575) có theo cùng quy tắc sidebar / drawer / chiều rộng cố định / tự ẩn không? | ZRP:57 | Không chặn (GA-04) | Case regression nhóm B |
| Q-15 | Popup / trình xem ảnh-file (Z11, CRNR-TRINH-XEM-ANH) mở từ trong drawer hoặc từ chat khi drawer chưa đóng: tầng hiển thị và hành vi khi resize lúc popup đang mở? BR-19 chỉ nêu popup từ chức năng trong thanh | ZRP:123, :159 | Không chặn | AC-29 mở rộng, ĐO & GHI |
| Q-16 | Xác nhận thứ tự ưu tiên khi vênh với Z04: ZKG:103 (AC-09 "sidebar Thông tin hội thoại mở/đóng và điều chỉnh vùng chat theo logic hiện tại") đúng ở `>= 1220` nhưng không đúng ở drawer `< 1220` (bố cục chat giữ nguyên) | ZRP:110, :96 vs ZKG:103 | Không chặn (GA-05) | Chỉ ảnh hưởng cách ghi Trace |

## 6. Ảnh hưởng chéo (rà chéo theo brief §3)

Đã grep `tailieu/` + `wiki/qa/test-cases/` (không đọc danh sách cấm §5). Không sửa file nào của feature khác.

| # | Đối tượng | Vị trí | Quan hệ với Z01 | Hành động đề xuất |
|---|---|---|---|---|
| X1 | **G036 BR26 / BR27** — "mở hội thoại luôn ở tin mới nhất", "chuyển hội thoại hiện ngay, tải ngầm, đã đọc gửi sau khi tải xong" | G036:159, :160, :75; case G036TC (BR26/BR27 trong G036TC) | **Vênh** với BR-18 (ZRP:122) / AC-28[3] (ZRP:158) ở luồng quay lại → chọn lại cùng hội thoại | Q-07 + GA-02 (Z01 mới hơn, Approved, chỉ áp cho luồng quay lại `< 880`); case Z01 ghi `GA-02`; cảnh báo Hồng: nếu BA nói BR-18 áp cho mọi lần chọn lại thì G036 BR26 / case G036 cần cập nhật |
| X2 | **G036 BR28** — "390-1600 px không tràn, không cuộn ngang; thẻ tệp / link / danh thiếp / ngân hàng / ảnh co theo khung" | G036:161, :304; G036TC:206-210 (`G036_141`…`G036_145`); `wiki/qa/features/G036/01-requirement-analysis.md:89` | Z01 đổi **cách đạt** bề ngang khung chat: trước kia danh sách giữ nguyên chiều rộng nên khung chat hẹp; nay `< 880` chat chiếm cả khu vực. G036 PC-0 "bề ngang khung chat 390-1600" + giả định Q-08 của G036 (khung chat hay cửa sổ) cần dựng lại theo chiều rộng **trang** | Case Z01 AC-26 / AC-31 phủ "không tràn / không chen" theo chiều rộng trang; **không viết lại** G036_141-145. Báo Hồng: PC dựng khung của G036 nên ghi thêm "ở `< 880` danh sách ẩn" khi chạy lại |
| X3 | **G036_159** — Exploratory kéo cửa sổ 1600 → 390 → 1600, "ĐO & GHI vị trí cuộn dọc có giữ không" | G036TC:231 | Z01 BR-18 + AC-28[1] (ZRP:122, :158) **đã chốt kỳ vọng** (giữ phần đang đọc / cuối hội thoại) | Báo Hồng: case này nên nâng từ ĐO & GHI thành kỳ vọng sau khi Z01 chốt; không sửa trong run này. Case Z01 tương ứng ở nhóm A (BR-18) |
| X4 | **Z04 KGHT** ([CR] Tối ưu không gian hiển thị) | ZKG:57 (CR-01 ẩn top bar + right sidebar + khung Goni), ZKG:83 (BR-05), ZKG:84 (BR-06), ZKG:87 (BR-09 thanh điều hướng trái giữ), ZKG:48 (mobile ngoài phạm vi), ZKG:103 (AC-09), ZKG:104 (AC-10 Back/Forward), ZKG:105 (AC-11 resize cửa sổ desktop) | (a) Cùng màn hình + cùng đường vào `Chăm sóc khách hàng → Hội thoại` (ZRP:153 AC-23/24 ≈ ZKG:95 AC-01); (b) ZRP:74 "chiều rộng trang tính cả thanh điều hướng Gopany" — Z04 ẩn top bar / right sidebar nhưng thanh trái vẫn tính; (c) ZRP:58 OOS cơ chế ẩn/hiện top bar khớp ZKG:79 BR-01; (d) **ZKG:103 vênh nhẹ** khi drawer (Q-16, GA-05); (e) ZKG:105 AC-11 (resize "khung Zalo Chat điều chỉnh theo không gian") **chồng** AC-26 / AC-30 / AC-31 | Planner tách: Z04 giữ "top bar / right sidebar / Goni luôn ẩn khi resize"; Z01 giữ "ngưỡng 880 / 1220, thanh Thông tin, danh sách". PC chung: kiểm trên build có Z04 (GA-01). Không nhân đôi case vào-khu-vực: AC-23/24 của Z01 chỉ kiểm bố cục theo chiều rộng, không kiểm top bar |
| X5 | **NR xem thông tin TK / nhóm chung / nhóm** (case `NR-THONG-TIN-TK-NHOM-CHUNG`) | NRTK:75, :157-158, :161, :298-299, :483, :573-577; case: `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG.md:298-299` (TTN3_58, TTN3_59 "sidebar phải đang mở/đóng"), `:302` (TTN3_62), `:69` (TTN1_04), `:142` (TTN1_72) | Spec và case giả định "sidebar bên phải" luôn là sidebar; ở `< 1220` thanh là drawer, `< 880` bị tự ẩn → precondition "sidebar đang mở" của các case này chỉ đúng `>= 1220`; hành vi giữ vị trí cuộn Sidebar Thành viên khi drawer đóng/mở chưa nêu | Q-14 + GA-04. Không sửa case; báo Hồng: các case TTN* cần ghi PC chiều rộng `>= 1220` khi chạy |
| X6 | **Z07 phó nhóm** | ZPN:38, :79, :147, :153, :262 | Hiển thị theo quyền ở "Sidebar Thông tin hội thoại" = nội dung bên trong thanh → ngoài phạm vi Z01 (ZRP:57) | Không cần case Z01; chỉ lưu ý PC |
| X7 | **Z02 NGTF** người gửi + tên file trên danh sách | ZNG:73 (BR-15), :74 (BR-16 mobile 20 ký tự), :75 (BR-17 một dòng, `…`, "chiều rộng sidebar thay đổi theo khả năng hiện tại"), :84, :86 | (a) Dòng xem trước dài hơn → là dữ liệu tốt cho AC-25 / BR-15; (b) **thuật ngữ**: "sidebar" ở Z02 = danh sách hội thoại, ở Z01 = cách hiển thị thanh Thông tin hội thoại; (c) "mobile" của Z02 chưa gắn với ngưỡng 880 (Q-08); (d) cùng quy tắc truncate `…` — **không vênh** | Dữ liệu test: dòng xem trước dạng "Tên người gửi: tên file dài"; Expected truncate lấy từ ZRP (BR-15), không lặp chi tiết rút gọn của Z02 |
| X8 | **Z08 soạn tin** (mở rộng khu vực soạn tin + công cụ định dạng) | ZDD:13, :19-21 (chiều cao khu vực soạn tin tăng / thu gọn) | Khu vực soạn tin cao hơn + cửa sổ thấp / hẹp → ảnh hưởng BR-16, AC-26, AC-30 ("nút gửi không bị đẩy ra ngoài") | Case AC-30 nên có biến thể "khu vực soạn tin ở trạng thái mở rộng" (nhóm B, phụ thuộc Z08 được triển khai) |
| X9 | **Z03 dán ảnh / đính kèm**, **Z11 xem trước file / CRNR-TRINH-XEM-ANH**, **Z05 bộ lọc**, **G017 tìm kiếm** | `wiki/qa/test-cases/CRNR-TRINH-XEM-ANH.md:221` (TXAN_159 zoom trang, giữ mức ảnh) | BR-17 "giữ đính kèm" cần dữ liệu ảnh/file đính kèm từ Z03; popup / viewer ở Q-15; bộ lọc / tìm kiếm ở Q-12; TXAN_159 chỉ kiểm viewer khi zoom — không chồng | Chỉ ghi nhận; không sửa |
| X10 | Hai bản cũ cùng nguồn | `tailieu/[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại (1).md`, `… (1) (1).md` (53 lần nhắc "Thông tin hội thoại" mỗi file) | Không khác nội dung với bản 17/12 (§1) | Chỉ dùng để so delta |
| X11 | G011 Panel Thông tin, G034, G024, G015, G012 | `tailieu/G011 - Panel Thông tin.md` | Grep "resize / kéo / chiều rộng / độ rộng" không thấy mô tả kéo resize panel → hành vi "kéo resize hiện tại" của thanh Thông tin **không có spec nào**, baseline chỉ có từ build | Q-01 |

Không phát hiện case hiện có nào **sai** vì Z01 (chỉ cần bổ sung PC chiều rộng); không có logic cũ nào bị Z01 lật ngoài G036 BR26 ở luồng quay lại (X1).

## 7. Giả định đề xuất (GA)

| GA | Giả định | Lý do / liên quan |
|---|---|---|
| GA-01 | PC chung: kiểm trên build đã có Z04 (top bar + right sidebar + khung Goni luôn ẩn trong Hội thoại). "Chiều rộng trang" đo bằng `window.innerWidth` (CSS px) trong DevTools responsive hoặc kéo cửa sổ; ghi cách dựng và mức zoom 100% mặc định | ZRP:74-75; X4 |
| GA-02 | BR-18 (giữ phần đang đọc, không nhảy về mới nhất) **ưu tiên hơn** G036 BR26 chỉ trong luồng quay lại danh sách rồi chọn lại cùng hội thoại ở `< 880`. Chuyển hội thoại bình thường (A → B → A ở `>= 880`) vẫn theo G036 BR26/BR27. "Đang ở cuối" = đáy khung chat; không có dung sai trong spec → ĐO & GHI | Q-07; X1 |
| GA-03 | Dải kiểm: 390-1920 px (G036 BR28: 390-1600; mở rộng thêm màn rộng). Dưới 390 và trình duyệt di động / cảm ứng **không verify**. Biên bắt buộc: 879, 880, 1219, 1220 px | Q-08; ZRP:44 |
| GA-04 | Sidebar Thành viên / Nhóm chung và các lối mở thanh khác (chip Nhóm chung, "Nhắn tin" từ popup) áp cùng quy tắc: `>= 1220` sidebar, `< 1220` drawer, cùng chiều rộng cố định; chuyển giữa các nội dung trong thanh không đổi chế độ | Q-14; ZRP:57 chỉ loại trừ "cách hiển thị nội dung bên trong" |
| GA-05 | Khi vênh với Z04 / G036 về bố cục responsive, Z01 (CR Approved 22/10, cập nhật 26/10) được ưu tiên; `drawer` giữ nguyên bố cục chat nên ZKG:103 chỉ áp cho sidebar `>= 1220` | Q-16 |
| GA-06 | "Mức nhỏ nhất hiện tại" = chiều rộng thanh đo được trong build **trước** CR khi kéo hết cỡ về phía hẹp (hoặc giá trị CSS min-width); so khớp ±1 px giữa sidebar / drawer / các lần mở | Q-01 |
| GA-07 | "Giảm chiều cao": kiểm hai mức, 900 px (thường) và 500 px (thấp), ghi lại; không có ngưỡng trong spec | Q-09 |

## 8. Ước lượng case và chia part

Số case ước **~270** (khoảng 230-310; dải lệch do số biên và biến thể hội thoại cá nhân / nhóm, có / không popup). Trần ~55 case / part → **chia 6 part** (đề xuất cho planner, planner được quyền chốt lại):

| Part | Nội dung | BR / AC | Ước |
|---|---|---|---|
| P1 | Bố cục theo chiều rộng trang + vào khu vực Hội thoại + biên ngưỡng 879/880/1219/1220 (decision table §6.2: 3 khoảng × có/không hội thoại) | BR-01, BR-02, BR-04, BR-20 (bố cục); AC-07, AC-08, AC-11, AC-23, AC-24 | ~50 |
| P2 | Thanh Thông tin hội thoại: chế độ sidebar / drawer, chiều rộng cố định, chặn kéo resize, đóng, click ngoài, popup phía trên | BR-05, BR-06, BR-10, BR-11, BR-19; AC-01, AC-02, AC-12, AC-13, AC-14, AC-29 | ~46 |
| P3 | Máy trạng thái tự ẩn / hiện lại (state-transition + pairwise: khoảng rộng × trạng thái cờ), resize nhiều lần | BR-07, BR-08, BR-09, BR-13; AC-03, AC-04, AC-05, AC-06, AC-16, AC-17, AC-18, AC-20 | ~52 |
| P4 | Chặn cuộn nền khi drawer + kéo resize danh sách hội thoại | BR-12, BR-14; AC-15, AC-19, AC-21, AC-22; ZRP:97-98 | ~36 |
| P5 | Truncate, tin nhắn / ảnh / file / soạn tin khi resize, giảm chiều cao, zoom | BR-15, BR-16, BR-20 (chiều cao + zoom); AC-25, AC-26, AC-30, AC-31; ZRP:92-94 | ~46 |
| P6 | Icon quay lại + giữ vị trí cuộn danh sách + giữ nội dung soạn / đính kèm / trả lời + giữ vị trí đọc; exploratory + a11y nhóm B | BR-03, BR-17, BR-18; AC-09, AC-10, AC-27, AC-28 | ~44 |

Ước **nhóm B** (QA bổ sung, ≤ ~15% tổng): resize lặp / kéo liên tục, a11y (Q-10), popup / viewer (Q-15), Back / Forward (Q-11), tin mới khi chat ẩn (Q-13), regression Sidebar Nhóm chung (GA-04), biến thể soạn tin mở rộng (X8).
Số case `Chờ Q-nn` dự kiến: ~20-26 (Q-02 … Q-06), chỉ nhóm tương ứng.

## 9. Kết quả classify (theo mẫu return)

```yaml
status: ok
featureId: "CR-RESPONSIVE-HOI-THOAI"
lane: normal
flags: [regression-scope, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ AC (+ exploratory nhỏ do flaky-risk)"
recommendedTestTypes: [acceptance, system, regression, exploratory, a11y]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-defect, qa-exit-criteria]
reason: "CR thuần giao diện đổi bố cục màn hình hội thoại chính (regression-scope) với nhiều ngưỡng px và trạng thái resize / cuộn (flaky-risk): 2 flag, không chạm hard gate QA nào."
nextAction:
  - "ok → parent gọi qa-test-planner (Phase 2); không cần dừng xin xác nhận scope"
  - "Q-02…Q-06 (chặn nhóm) gửi BA song song; Q-07 + X1 (vênh G036 BR26) nên báo Hồng"
```

## 10. Q bổ sung từ Phase 3 (18/12)

> Phát sinh khi viết test case (7 part), gán mã chính thức ở bước gộp 18/12. Case liên quan theo ID của **file case chính** `wiki/qa/test-cases/CR-RESPONSIVE-HOI-THOAI.md` (213 case: nhóm A `[RPHT_001]`–`[RPHT_183]`, nhóm B `[RPHT_184]`–`[RPHT_213]` — ID sau review loop 0 18/12; bảng ID part → ID file chính: `wiki/qa/test-cases/_parts-CR-RESPONSIVE-HOI-THOAI/ID-MAP.md`). Q-17…Q-19 do planner thêm ở TP §5.2, chép lại đây để dãy Q liên tục; Q mới của Phase 3 bắt đầu từ Q-20. **Không có GA mới.** Tổng Q của feature: 24 (Q-01…Q-24).

| Q | Mã tạm | Mức | Câu hỏi | Dòng | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-17 | — (TP §5.2) | Chặn cục bộ | BR-03 "vị trí cuộn trước khi mở": user cuộn danh sách thêm sau khi mở A ở `>= 880`, rồi thu hẹp xuống `< 880` và quay lại → danh sách về vị trí lúc mở A hay vị trí cuộn cuối cùng? | ZRP:107, :139 | [RPHT_160], [RPHT_161] — `Chờ Q-17`, KHÔNG tính phủ; luồng AC-09 gốc khẳng định ở [RPHT_155]–[RPHT_157], [RPHT_159] |
| Q-18 | — (TP §5.2) | Không chặn | Chuỗi liền không khoảng trắng (`TXT-LIEN`): ngắt giữa chuỗi để xuống dòng hay cuộn ngang trong tin? | ZRP:120 | [RPHT_136] chỉ khẳng định không tràn / không che; [RPHT_209] (nhóm B) ĐO & GHI. Gửi BA cùng Q-21 |
| Q-19 | — (TP §5.2) | Không chặn | Hệ thống có giữ hội thoại đang chọn khi rời / vào lại khu vực Hội thoại? Trạng thái "chưa chọn" dựng bằng cách nào? | ZRP:124, :153-154 | Cách dựng thực tế ghi vào Data của các case cần "chưa chọn" (xem quy ước "Chưa chọn hội thoại" trong file case); đo ở [RPHT_184] (nhóm B) |
| Q-20 | Q-P2-01 | Chặn 1 case nhóm B | Chiều rộng cố định của thanh (W0, BR-05 "ở mọi kích thước trang") lớn hơn hoặc gần bằng khu vực hội thoại ở trang hẹp (vd 390 px, cận dưới GA-03): drawer giữ W0 (tràn / che hết chat; còn backdrop để click đóng không) hay co theo khu vực? Icon đóng có luôn nằm trong vùng nhìn? | ZRP:109, :110, :96 | [RPHT_185] (nhóm B) — `Chờ Q-20`, KHÔNG tính phủ |
| Q-21 | Q-P5-01 | Không chặn | BR-15 "và các trường hiển thị một dòng tương ứng" gồm những trường nào ngoài tên hội thoại và nội dung xem trước (tên file trong thẻ file, trích tin trong vùng trả lời, tên người gửi trong tin nhóm)? Tên file dài trong thẻ file khi không đủ chỗ thì cắt "…" một dòng hay xuống dòng? | ZRP:119 | [RPHT_133] chỉ khẳng định thẻ file không chen / không bị đẩy ra ngoài; cách hiển thị tên file ghi ở Data. Gửi BA cùng Q-18 |
| Q-22 | Q-P6-01 | Không chặn | Nội dung soạn dở / đính kèm / trả lời của hội thoại A có được giữ khi quay lại danh sách, chọn B rồi chọn lại A (A → B → A)? BR-17 chỉ nói "của cuộc hội thoại đã chọn" | ZRP:121 | [RPHT_188] (nhóm B, ĐO & GHI). Gửi BA cùng Q-07, kèm kết quả [RPHT_189] |
| Q-23 | Q-P7-01 | Không chặn | Thanh đang hiện Sidebar Thành viên / Sidebar Nhóm chung bị ẩn do resize rồi tự hiện lại ở `>= 1220`, hoặc được mở lại bằng nút mở thanh: hiện lại nội dung cuối hay về Sidebar Thông tin hội thoại? (GA-04 chỉ chốt chế độ + chiều rộng) | ZRP:113, :57; NRTK:75, :298-299 | [RPHT_181] bước 5, [RPHT_182] bước 5 / 8 (nhóm A, ghi Data), [RPHT_199] bước 5 (nhóm B, ĐO & GHI). Gửi BA kèm Q-14 |
| Q-24 | Q-P7-02 | Không chặn | Khu vực soạn tin đang mở rộng (Z08): khi qua ngưỡng 880 / thu hẹp có tự thu gọn không; "quay lại danh sách rồi chọn lại" ở `< 880` có tính là "rời hội thoại" của Z08 (BR-04 → vùng soạn thu gọn) không? | ZDD:22, :87; ZRP:120-121 | [RPHT_210] bước 3 / 5 / 7 — ĐO & GHI. Gửi BA chung Z08 / Z01 |

**Số case sau Phase 3 (gộp 18/12):** 213 — nhóm A 180, nhóm B 33 (sau review loop 0: A 183, B 30 — [RPHT_181]–[RPHT_183] chuyển từ B sang A) (TP ước ~290; ít hơn do các part gộp biên, không bỏ case nào khi gộp). **Case `Chờ`: 18** (nhóm A 17, nhóm B 1) — Q-02 ×2 ([RPHT_014], [RPHT_015]), Q-03 ×1 ([RPHT_086]), Q-04 ×5 ([RPHT_087]–[RPHT_091]), Q-05 ×3 ([RPHT_048], [RPHT_049], [RPHT_106]; sau review thêm [RPHT_099] bước 6–7 → ×4), Q-06 ×4 ([RPHT_151]–[RPHT_154]; sau review [RPHT_154] bỏ Chờ → ×3), Q-17 ×2 ([RPHT_160], [RPHT_161]), Q-20 ×1 ([RPHT_185]); TP §5.2 ước ≈ 19–21.
