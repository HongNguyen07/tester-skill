---
featureId: HRM-MO-TAC-VU-3-DANG
caseCode: MTVD
title: "[HRM][Dự án][CR] Mở tác vụ theo 3 dạng hiển thị (Sidebar / Modal / Toàn màn hình) — CR-QLCV-03"
sourceDoc: "tailieu/outline-2026-12-17/[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md (129 dòng; Outline updatedAt 2026-12-17T02:35Z; Change ID CR-QLCV-03; Change Date 01/12/2026; Status Draft; Written by Đặng Quang Dũng)"
specDependencies: "CR-QLCV-08 (H1, HRM-CHUYEN-BUOC-DROPDOWN) dùng lại 3 dạng mở và đặt nút chọn dạng mở ở đầu chi tiết tác vụ. Wireframe DA-01 (HMT:87) không có trong tailieu/."
uiReference: "Wireframe DA-01 · Danh sách dự án + Kanban thu gọn lọc.html (link tương đối HMT:87, KHÔNG có file trong repo / outline-2026-12-17). Không có ảnh."
createdBy: QA
createdAt: 2026-12-17
phase: "Phase 1 — intake & classification"
status: ok
lane: normal
totalQuestions: 11
blockingQuestions: 2
totalAssumptions: 6
---

# INTAKE — HRM Mở tác vụ theo 3 dạng hiển thị (CR-QLCV-03)

> Phase 1 (qa-intake-classifier). Chỉ intake, không chứa plan / case.
> **Quy ước trích dẫn:** `HMT:<dòng>` = `tailieu/outline-2026-12-17/[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md`. `HCB:<dòng>` = `tailieu/outline-2026-12-17/[HRM][Dự án][CR]_Chuyển bước tác vụ bằng dropdown.md` (H1, dùng để rà chéo).
> **Quy ước project đã áp dụng (theo `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`):** không FEAT spine, không `.project-config.yml` → config inline; featureId = `HRM-MO-TAC-VU-3-DANG`, mã case = `MTVD`; không claim, không tick FEAT §4.4. Tài liệu trong `tailieu/` là bản duy nhất; thiếu quy tắc = spec chưa cập nhật → ghi thành Q-xx. Automation chưa cấu hình → chỉ design. Chỉ verify trong In Scope.

## 1. Nguồn và AC-source (B1)

**Quyết định: KHÔNG `blocked-no-ac`.** Tài liệu có đủ nguồn kiểm chứng được:

- 3 BR đánh mã sẵn (`HMT:45-64`) — BR-01, BR-02, BR-03.
- 9 AC dạng bảng Tình huống / Thao tác / Kết quả mong đợi (`HMT:68-78`) — AC-01…AC-09, đo được (mở Sidebar, chuyển Modal, tải lại…).
- Bảng 3 user story trỏ ngược AC (`HMT:109-113`), Definition of Done (`HMT:117-121`), flow mermaid (`HMT:93-105`).

Lưu ý chất lượng nguồn (không chặn):
- Status = **Draft**, Requested by / Priority / Supervised by để trống, Change Log trống (`HMT:5-8`, `HMT:125-129`) → tài liệu chưa được duyệt; mọi case coi là theo bản Draft 17/12.
- Wireframe DA-01 chỉ là link tương đối, **không có file** → phần hình xem trước / vị trí menu chỉ kiểm theo mô tả chữ (Q-11).
- Mục User Interface (`HMT:82-85`) có quy tắc không thuộc BR nào → QA gán `BR-04` (xem §2).

## 2. Trục truy vết (mã tài liệu + mã vế do QA đặt)

Tài liệu đã đánh mã BR-01…03 và AC-01…09: **giữ nguyên mã**. Vì mỗi BR gộp nhiều vế độc lập (có vế không có AC riêng), QA tách chữ cái a/b/c… để Trace chính xác. Mục User Interface chưa có mã → gán `BR-04`.

### 2.1 Business Rules (vế con)

| Mã | Nội dung rút gọn | Dòng | AC phủ |
|---|---|---|---|
| BR-01a | Sidebar = panel bên phải; Modal = hộp thoại nổi; Toàn màn hình = vùng nội dung chính | HMT:47, 84 | AC-02, 03, 04 (một phần) |
| BR-01b | Chỉ một dạng chi tiết được mở tại một thời điểm | HMT:48 | không có AC riêng → nhóm A |
| BR-01c | Chưa có lựa chọn hợp lệ → dùng Sidebar | HMT:49, 18 | AC-01 |
| BR-01d | Menu luôn đánh dấu dạng đang dùng; chọn dạng khác áp dụng ngay | HMT:50, 40 | AC-01 (đánh dấu), AC-02/03/04 (áp dụng ngay) |
| BR-02a | Lưu lựa chọn cuối cùng trên trình duyệt, dùng cho các lần mở sau | HMT:54, 41 | AC-05 |
| BR-02b | Giữ sau khi đóng tác vụ, tải lại trang hoặc quay lại ứng dụng trên cùng trình duyệt | HMT:55, 27 | AC-05, AC-06 ("quay lại ứng dụng / rời trang" không có AC → nhóm A) |
| BR-02c | Giá trị lưu không hợp lệ hoặc không đọc được → Sidebar, không chặn thao tác | HMT:56 | AC-07 |
| BR-02d | Trình trình duyệt chặn ghi → áp dụng dạng vừa chọn trong phiên; tải lại dùng giá trị hợp lệ đọc được, mặc định Sidebar | HMT:57 | không có AC riêng → nhóm A |
| BR-02e | Không đồng bộ lựa chọn sang trình duyệt / thiết bị khác | HMT:58, 31 | không có AC riêng → nhóm A |
| BR-03a | Đổi dạng không đổi tác vụ đang xem, nội dung đã nhập hoặc dữ liệu đã lưu | HMT:62, 19, 40 | AC-08 (nội dung nhập + tác vụ); "dữ liệu đã lưu" không có AC → nhóm A |
| BR-03b | Đóng chi tiết đưa người dùng về đúng dự án và chế độ xem trước đó | HMT:63 | AC-09 |
| BR-03c | Đóng tác vụ không xóa lựa chọn dạng mở đã lưu | HMT:64 | AC-09 (vế sau), AC-05 |
| BR-04a | Menu "Mở tác vụ dạng": ba thẻ theo thứ tự **Modal, Toàn màn hình, Sidebar** | HMT:82 | không có AC → nhóm A |
| BR-04b | Mỗi thẻ có hình xem trước; thẻ đang chọn có nền và viền nhấn mạnh | HMT:83, 39 | AC-01 (một phần) |
| BR-04c | Cả ba dạng đều có tiêu đề tác vụ và thao tác đóng/quay lại rõ ràng | HMT:85 | không có AC → nhóm A |

*(HMT:84 lặp lại BR-01a; HMT:86-87 là wireframe, không kiểm.)*

### 2.2 Acceptance Criteria (giữ mã tài liệu)

| Mã | Tình huống | Vế BR | Dòng |
|---|---|---|---|
| AC-01 | Lần đầu mở → Sidebar, đánh dấu Sidebar trong menu | BR-01c, BR-01d, BR-04b | HMT:70 |
| AC-02 | Đang xem → chọn Modal → cùng tác vụ chuyển Modal ngay | BR-01a, BR-01d, BR-03a | HMT:71 |
| AC-03 | Đang xem → chọn Toàn màn hình → chiếm vùng nội dung chính | BR-01a, BR-01d | HMT:72 |
| AC-04 | Đang ở dạng khác → chọn Sidebar → panel bên phải | BR-01a, BR-01d | HMT:73 |
| AC-05 | Đã chọn Modal; đóng; mở tác vụ khác → Modal | BR-02a, BR-02b, BR-03c | HMT:74 |
| AC-06 | Đã chọn Toàn màn hình; tải lại; mở tác vụ → Toàn màn hình | BR-02b | HMT:75 |
| AC-07 | Giá trị lưu lỗi / không đọc được → Sidebar; trang vẫn thao tác được | BR-02c | HMT:76 |
| AC-08 | Nhập nội dung chưa lưu rồi đổi dạng → không mất, không đổi tác vụ | BR-03a | HMT:77 |
| AC-09 | Đóng tác vụ → về đúng dự án / chế độ xem; lựa chọn vẫn lưu | BR-03b, BR-03c | HMT:78 |

### 2.3 Ánh xạ User Story / CR-nn (tham chiếu)

| Nguồn | Nội dung | Dòng |
|---|---|---|
| US "Chọn cách xem chi tiết" | AC-01…04 | HMT:111 |
| US "Ghi nhớ lựa chọn" | AC-05…07 | HMT:112 |
| US "Giữ ngữ cảnh" | AC-08, 09 | HMT:113 |
| CR-01 / CR-02 / CR-03 (Change Details) | menu 3 lựa chọn có hình xem trước / áp dụng ngay, giữ nội dung và trạng thái nhập / lưu trên trình duyệt | HMT:39 / 40 / 41 (trùng BR-04b+BR-01d / BR-01d+BR-03a / BR-02a) |

### 2.4 Phạm vi

- **In Scope** (`HMT:25-27`): menu chọn dạng (3 lựa chọn); chuyển dạng khi tác vụ đang mở + ghi nhớ trên cùng trình duyệt; khôi phục sau đóng tác vụ / rời trang / tải lại.
- **Out of Scope** (`HMT:31-33`) — **không viết case**: đồng bộ giữa thiết bị/trình duyệt (chỉ kiểm "không đồng bộ" theo BR-02e, không kiểm cơ chế đồng bộ); ghi nhớ tác vụ cuối cùng đã mở; thay đổi dữ liệu / quyền / form Tạo tác vụ / nghiệp vụ xử lý tác vụ.
- Black-box. Dev giữ unit (đọc/ghi storage, parse giá trị) — QA không lặp lại; QA chỉ kiểm hành vi nhìn thấy trên trình duyệt.

## 3. Test-risk assessment (B2–B4)

### 3.1 Flags (7 flag QA, `wiki/RISK_LANES.md` § Lanes — QA, dòng 165-182)

| Flag | Kết luận | Lý do |
|---|---|---|
| `data-integrity` | không | Đổi dạng chỉ là trình bày (HMT:19, 62); không tiền / tồn / số dư / migration. AC-08 là kiểm "không mất nội dung", không phải tính toàn vẹn dữ liệu nghiệp vụ. |
| `security-test` | không | Quyền nằm ngoài phạm vi (HMT:33). Giá trị lưu ở trình duyệt chỉ là tuỳ chọn hiển thị (xem Q-02 nếu 2 tài khoản dùng chung trình duyệt — chỉ là rò rỉ tuỳ chọn UI, không phải dữ liệu). |
| `regression-scope` | **có** | Đụng luồng "mở chi tiết tác vụ" của module Dự án/Kanban — luồng chính; CR-QLCV-08 (HCB:29, 52, 99) và các thao tác trong chi tiết tác vụ đều chạy trên 3 dạng này. Cần regression mở/đóng chi tiết ở cả 3 dạng. |
| `cross-service-e2e` | không | Lựa chọn lưu ở trình duyệt (HMT:26, 54), không có contract BE nào trong tài liệu. |
| `multi-tenant-isolation` | không | Không có dữ liệu tenant. |
| `flaky-risk` | **có** (ranh giới) | Kết quả phụ thuộc trạng thái storage còn sót giữa các lượt test và thứ tự thao tác (đóng → mở → tải lại); cần dọn storage đầu mỗi case; kịch bản "chặn ghi" / "giá trị hỏng" phải dựng bằng DevTools hoặc chế độ trình duyệt đặc biệt. |
| `no-ac-source` | không | Đã xử lý ở B1. |

**Số flag (ngoài no-ac-source) = 2. Hard gate = 0** (không gate nào trong 4 gate QA bị châm).

> Ghi chú ranh giới: `flaky-risk` là flag mềm. Nếu Hồng coi không áp dụng → còn 1 flag = lane `tiny` (smoke). Vẫn khuyến nghị giữ **normal** vì bộ AC-01…09 + 3 vế BR không có AC (BR-01b, BR-02d, BR-02e) cần Happy / Edge / Error đủ.

### 3.2 Lane

| Mục | Giá trị |
|---|---|
| Lane | **normal** |
| Test depth | Happy / Edge / Error phủ **đủ mọi AC** (và mọi vế BR) |
| Status | `ok` → sang Phase 2 (`qa-test-planner`); **không dừng xin xác nhận high-risk** |
| Contradiction FEAT vs nội dung thực | không (không có FEAT claim) |

### 3.3 Recommended test types (B5)

| Test type | Bật? | Ghi chú |
|---|---|---|
| `acceptance` | có | AC-01…09 |
| `system` | có | Flow stateful nhiều bước trong FE: mở → đổi dạng → đóng → mở lại → tải lại |
| `regression` | có | `regression-scope`: mở/đóng chi tiết ở cả 3 dạng; không phá luồng chọn dự án / chế độ xem. Dạng thủ công (automation chưa cấu hình) |
| `exploratory` | có | `flaky-risk`: đổi dạng liên tiếp nhanh, nhiều tab, đóng trình duyệt giữa chừng, xoá storage |
| `a11y` | tuỳ chọn, mức nhẹ | UI có, lane normal chạm luồng chính. **Tài liệu H2 không có yêu cầu a11y** (khác H1 có BR-05 `HCB:84-87`) → nếu làm chỉ là nhóm B "ĐO & GHI" (phím tắt vào menu, trạng thái đang chọn không chỉ dựa vào màu), tối đa 2 case. Cần Hồng quyết. |
| `e2e` | không | Chỉ FE + storage trình duyệt, không xuyên service |
| `perf-smoke` | không | Không có yêu cầu hiệu năng |

### 3.4 Suggested skills (B6)

`qa-test-design` (state-transition giữa 3 dạng, boundary giá trị lưu), `qa-test-types`, `qa-test-data` (seed/dọn storage, 2 tài khoản / 2 trình duyệt), `qa-defect`, `qa-exit-criteria`. Không nạp `qa-e2e-playwright` / `qa-api-test` (không automation, không API). Không nạp `qa-testcase-mobile` (brief §5).

## 4. Câu hỏi cho BA (Q-01…Q-11)

Chặn = làm đổi Expected của một nhóm case → case đó ghi `Chờ Q-nn`, Note "KHÔNG tính phủ". Không có Q chặn toàn cục → không cần giả định thay thế hàng loạt.

| Q | Câu hỏi | Căn cứ | Chặn? | Giả định tạm |
|---|---|---|---|---|
| Q-01 | Menu "Mở tác vụ dạng" đặt ở đâu và mở bằng gì? Có chỉ nằm trong chi tiết tác vụ hay còn ở màn danh sách / Kanban? Chọn xong menu tự đóng không? (H1 ghi nút chọn dạng mở nằm cùng hàng với mã tác vụ, sao chép link, đóng.) | HMT:25, 82 không nói vị trí/trigger; HCB:52, 110 | Không | GA-01 |
| Q-02 | Lựa chọn lưu theo phạm vi nào: **theo trình duyệt** (mọi tài khoản dùng chung) hay theo tài khoản, theo dự án, theo workspace? Đăng xuất / đăng nhập tài khoản khác trên cùng trình duyệt thì lựa chọn còn không? | HMT:26, 54-55 chỉ nói "trên trình duyệt" / "cùng trình duyệt" | **Có** (nhóm case đổi tài khoản / dự án khác) | GA-02 cho các case còn lại; case 2 tài khoản / 2 dự án ghi `Chờ Q-02` |
| Q-03 | "Quay lại ứng dụng" (HMT:55) gồm đóng hẳn trình duyệt rồi mở lại, mở tab mới không? Khi 2 tab cùng mở: đổi dạng ở tab A thì tab B (đang mở tác vụ / mở tác vụ sau đó) thấy ngay hay chỉ lần mở sau? | HMT:27, 55; BR-02e chỉ loại trừ trình duyệt/thiết bị khác | Không | GA-02 (lưu bền qua phiên trình duyệt); hành vi tab B ĐO & GHI |
| Q-04 | AC-09 "đúng dự án và chế độ xem trước đó": "chế độ xem" gồm những gì (danh sách / Kanban / bộ lọc / cột thu gọn …)? Nếu tác vụ được mở bằng **link trực tiếp** (nút sao chép link, F5 khi tác vụ đang mở, mở tab mới) thì đóng chi tiết đưa về đâu? | HMT:63, 78; link tác vụ HCB:52 | **Có** (case link trực tiếp / F5 khi đang mở) | Case mở từ danh sách/Kanban theo đúng chữ AC-09; case link trực tiếp ghi `Chờ Q-04` |
| Q-05 | "Giá trị lưu không hợp lệ / không đọc được" gồm những dạng nào (giá trị ngoài 3 lựa chọn, rỗng, chuỗi hỏng, kiểu sai)? Lưu ở đâu và tên khoá gì để QA dựng dữ liệu lỗi? | HMT:56, 76 không định nghĩa; không nêu cơ chế lưu | Không | GA-03 |
| Q-06 | Khi trình duyệt chặn ghi: "trong phiên" kéo dài đến lúc nào (đến khi tải lại / đóng tab)? Có thông báo gì cho người dùng không? Các tình huống chặn ghi nào cần kiểm (chế độ riêng tư, hết dung lượng, chính sách chặn)? | HMT:57 | Không | GA-04 |
| Q-07 | Đổi dạng giữ những gì ngoài "nội dung đang nhập + tác vụ"? Tab đang xem (Tổng quan / Checklist / Bình luận), vị trí cuộn, focus, file đang tải lên, hộp thoại/form con đang mở (vd "Chưa thể …", form hỏi thêm của CR-QLCV-08) có giữ không? "Nội dung đang nhập" gồm ô nào (mô tả, bình luận, checklist, tên)? | HMT:40 ("trạng thái nhập hiện tại"), 62, 77; HCB:81 (chuyển bước giữ tab) | Không | GA-05 |
| Q-08 | Cách đóng: Modal có đóng bằng Esc / click ra ngoài / nút X? Khi có nội dung chưa lưu mà đóng có cảnh báo không? Toàn màn hình có nút "quay lại" khác nút đóng? | HMT:85 chỉ nói "thao tác đóng/quay lại rõ ràng" | Không | ĐO & GHI (nhóm B), không GA |
| Q-09 | Khi đang mở một tác vụ ở Sidebar, click thẻ tác vụ khác trên Kanban → thay nội dung panel hay đóng rồi mở? Nền (Kanban/danh sách) còn tương tác được ở Sidebar, bị che ở Modal, bị thay bởi chi tiết ở Toàn màn hình? "Toàn màn hình" có còn menu điều hướng / header của app không? | HMT:47-48 ("chỉ một dạng chi tiết được mở tại một thời điểm") không nói về mở tác vụ khác | Không | ĐO & GHI (nhóm B) |
| Q-10 | Người dùng chỉ có quyền xem (không sửa tác vụ) có dùng được menu và có lưu lựa chọn không? | HMT:109-113 chỉ nói "thành viên dự án"; quyền Out of Scope HMT:33 | Không | GA-06 |
| Q-11 | Cần file wireframe DA-01 (hình xem trước 3 thẻ, vị trí menu, màu thẻ đang chọn) — link tương đối không có trong tài liệu tải về. | HMT:87 | Không | Kiểm theo mô tả chữ; chi tiết hình ảnh ĐO & GHI |

Đếm: **11 Q, trong đó 2 chặn (Q-02, Q-04)**, 9 không chặn.

## 5. Giả định đề xuất (GA-01…GA-06)

| GA | Giả định | Dùng thay cho | Ảnh hưởng nếu sai |
|---|---|---|---|
| GA-01 | Menu "Mở tác vụ dạng" nằm ở **đầu chi tiết tác vụ** (cùng hàng với mã tác vụ, sao chép link, đóng — theo HCB:52, 110) và mở được ở cả 3 dạng; menu đóng sau khi chọn | Q-01 | Đổi bước mở menu của mọi case chuyển dạng (sửa Steps, không đổi Expected) |
| GA-02 | Lựa chọn lưu **theo trình duyệt (chung mọi tài khoản/dự án)**, bền qua đóng/mở trình duyệt; không phân biệt tài khoản/dự án | Q-02, Q-03 | Case 2 tài khoản / 2 dự án đã ghi `Chờ Q-02`; các case khác không đổi |
| GA-03 | Lưu bằng storage trình duyệt (localStorage); dữ liệu lỗi dựng bằng DevTools: giá trị ngoài 3 lựa chọn, chuỗi rỗng, chuỗi hỏng; "không đọc được" dựng bằng chặn truy cập storage | Q-05 | Đổi cách dựng dữ liệu ở case AC-07; Expected (Sidebar, vẫn thao tác được) giữ nguyên theo HMT:56, 76 |
| GA-04 | Chặn ghi **không có thông báo** (tài liệu không nói); "trong phiên" = đến khi tải lại; sau tải lại dùng giá trị hợp lệ đọc được trước đó, nếu chưa từng lưu → Sidebar | Q-06 | Đổi Expected vế thông báo — hiện chỉ ĐO & GHI |
| GA-05 | Đổi dạng giữ tab đang xem (suy từ "giữ nguyên … trạng thái nhập hiện tại" HMT:40); vị trí cuộn, focus, hộp thoại con = ĐO & GHI | Q-07 | Case giữ tab chuyển nhóm B nếu BA không xác nhận |
| GA-06 | Mọi người mở được chi tiết tác vụ đều dùng được menu (đây chỉ là tuỳ chọn hiển thị, không đổi quyền HMT:33) | Q-10 | Thêm 1 case Error nếu BA giới hạn |

## 6. Rà chéo — Ảnh hưởng chéo

Phạm vi rà: `tailieu/` và `wiki/qa/test-cases/` (trừ danh sách cấm brief §5), theo brief §3 ("HRM: H1/H2 cùng module Dự án–Kanban — rà nhau và trang Outline Thu gọn cột kanban").

| # | Đối tượng | Kết quả rà | Hành động |
|---|---|---|---|
| X-1 | **H1 `HRM-CHUYEN-BUOC-DROPDOWN` (CR-QLCV-08)** | Phụ thuộc trực tiếp vào H2: Scope "Dropdown chuyển bước … ở cả 3 dạng mở: Sidebar, Modal, Toàn màn hình" (`HCB:29`); BR-01 "Cùng hàng với dropdown: mã tác vụ, nút sao chép link, **nút chọn dạng mở** và nút đóng. Áp dụng như nhau cho Sidebar, Modal và Toàn màn hình" (`HCB:52-53`); BR-04 "Chuyển bước không đổi dạng mở, tab đang xem hoặc nội dung đang nhập" (`HCB:81`); AC-07 (`HCB:99`); UI một hàng (`HCB:110`); DoD (`HCB:132`). Cho thấy vị trí menu H2 (GA-01) và gợi ý "giữ tab đang xem" (GA-05). **Không lật logic nào của H2.** | Plan H1/H2 phải thống nhất bước "mở menu chọn dạng"; case MTVD không lặp lại case chuyển bước. Giữ vế "giữ tab đang xem" ở H2 là nhóm B/GA-05, không trùng AC-07 của H1 (H1 kiểm dropdown chuyển bước hoạt động ở 3 dạng, H2 kiểm bản thân việc đổi dạng). |
| X-2 | Dạng mở trong H1 gọi là "nút chọn dạng mở" (`HCB:52`) còn H2 gọi "Menu Mở tác vụ dạng" (`HMT:82`) | Cùng một thành phần; hai tài liệu khác thứ tự liệt kê dạng: H2 scope/AC "Sidebar, Modal, Toàn màn hình" (`HMT:25`) vs thẻ trong menu "Modal, Toàn màn hình, Sidebar" (`HMT:82`) | Không mâu thuẫn (thứ tự thẻ ≠ thứ tự liệt kê, thứ tự thẻ là quy tắc BR-04a). Writer dùng đúng thứ tự thẻ HMT:82 ở case kiểm menu. |
| X-3 | Trang Outline "Thu gọn cột kanban" (CR cùng module, DA-01 "Kanban thu gọn lọc") | Đã có case của người khác, **không có trong repo** (brief §3) → không rà được. Wireframe H2 là chính trang DA-01 (`HMT:87`) | Ghi nhận; nếu case ngoài repo có bước "mở tác vụ" thì phụ thuộc mặc định Sidebar (BR-01c). Báo Hồng. |
| X-4 | `wiki/qa/test-cases/` — case HRM/Dự án/Kanban hiện có | Grep "CR-QLCV", "Thu gọn cột", "DA-01", "Kanban" trong wiki (loại `_backup`, file cấm): **không có case HRM–Dự án nào**. Chỉ khớp `INTAKE-NR-SUPPORT-01.md` / `NR-SUPPORT-01-S1.md` (Workflow ticket hỗ trợ — cùng nền hrm-api nhưng là chức năng khác) và `INTAKE-CR-THONG-BAO-CHAT.md` (thông báo chat Workflow) | Không có case nào bị ảnh hưởng; không cần cập nhật case cũ. |
| X-5 | `tailieu/G005 - Tin nhắn mẫu.md:357,452,612` | Tài liệu **khác sản phẩm** (Zalo Chat, mẫu tin nhắn) quy định *không* lưu localStorage mà lưu hệ thống dùng chung. Ngược với H2 (lưu cục bộ trình duyệt, `HMT:54`, 58) | Không áp dụng cho H2 (khác sản phẩm); ghi lại để tránh nhầm khi writer tham chiếu. Không phải mâu thuẫn. |
| X-6 | `tailieu/` còn lại (Zalo Chat: "Sidebar" thông tin hội thoại; `Gopany-App*` prototype dùng localStorage cho `billing-periods:list-view`) | Khác sản phẩm / khác feature; chỉ trùng từ khoá "Sidebar", "localStorage" | Không ảnh hưởng. |
| X-7 | Logic cũ bị lật | Không có bản cũ của H2 trong `tailieu/` (chỉ 1 file); Change Log trống (`HMT:125-129`) | Không có delta để so. |

**Case hiện có bị ảnh hưởng: 0.** Phụ thuộc chéo duy nhất cần quản lý: H1 (X-1), đồng thời hai feature nên được review song song.

## 7. Ước lượng case và chia part

| Nhóm | Phạm vi | Ước số case |
|---|---|---|
| BR-01 + BR-04 — hiển thị, mặc định, đánh dấu, thứ tự thẻ, tiêu đề/đóng (AC-01…04) | vị trí 3 dạng, chỉ một dạng, mặc định, đánh dấu sau mỗi lần đổi, 6 cặp chuyển dạng (3 theo AC + 3 còn lại gộp), thứ tự thẻ, hình xem trước/thẻ đang chọn, tiêu đề + đóng ở 3 dạng | 16–18 |
| BR-02 — ghi nhớ (AC-05…07) | đóng→mở tác vụ khác ×3 dạng, tải lại, rời trang / quay lại app, giá trị lỗi (ngoài 3 lựa chọn / rỗng / không đọc được), chặn ghi + tải lại, không đồng bộ sang trình duyệt khác | 12–14 |
| BR-03 — giữ ngữ cảnh (AC-08, 09) | nhập chưa lưu → đổi dạng (mô tả / bình luận / checklist), dữ liệu đã lưu không đổi, đóng → về đúng dự án + chế độ xem ×3 dạng, đóng không xoá lựa chọn | 7–9 |
| Nhóm B (ĐO & GHI) | chọn lại đúng dạng đang dùng, đổi dạng liên tiếp nhanh, nhiều tab, tab đang xem / cuộn (Q-07), Esc / click ngoài Modal (Q-08), mở tác vụ khác khi đang mở (Q-09), a11y nhẹ (≤2, nếu Hồng đồng ý) | 6–8 |
| `Chờ Q-nn` (trong số trên) | Q-02 (2 tài khoản / 2 dự án), Q-04 (link trực tiếp / F5 khi mở) | khoảng 3–4 |

**Thực tế (đồng bộ 17/12): 51 case = A 42 (`[MTVD_001]`–`[MTVD_043]`, bỏ trống `[MTVD_041]`) + B 9 (`[MTVD_044]`–`[MTVD_052]`); Chờ: 4 case nhóm A (Q-02 ×2, Q-04 ×2) + 5 case nhóm B (ĐO & GHI); không phát sinh Q mới.** Lane normal, không có `high-risk-pending-confirmation` (Hồng chỉ duyệt GA + thêm a11y ≤ 2 case nhóm B).

**Tổng ước lượng: 41–49 case (≈45). Không cần chia part** (< trần ~55 case/part) → 1 file `wiki/qa/test-cases/HRM-MO-TAC-VU-3-DANG.md`. Nếu BA trả lời Q-04/Q-08/Q-09 làm nở thêm nhánh và tổng vượt 55, tách 2 part theo trục BR-01+BR-04 | BR-02+BR-03.

Độ phủ trục: 9/9 AC, 15/15 vế BR (a/b/c…) cần ≥ 1 case có Trace; ba vế không có AC (BR-01b, BR-02d, BR-02e) + BR-04a, BR-04c, vế "dữ liệu đã lưu" của BR-03a = **nhóm A, Expected khẳng định đúng chữ tài liệu** (quy ước Hồng 20/11); phần phụ thuộc Q hoặc chỉ đo được = nhóm B.

## 8. Hồi quy (cho Phase 2)

- HQ-1 Mở chi tiết tác vụ từ danh sách / Kanban ở cả 3 dạng vẫn đúng tác vụ, đúng tiêu đề.
- HQ-2 Đóng chi tiết ở cả 3 dạng không làm mất bộ lọc / cột thu gọn / dự án đang xem (liên quan trang "Thu gọn cột kanban", không có trong repo).
- HQ-3 Các thao tác khác trong chi tiết (chuyển bước theo CR-QLCV-08, checklist, bình luận) chạy bình thường sau khi đổi dạng — chỉ kiểm điểm giao, không lặp case của H1.

## 9. Output cho parent

```yaml
status: ok
featureId: "HRM-MO-TAC-VU-3-DANG"
lane: normal
flags: [regression-scope, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ AC (đủ mọi vế BR)"
recommendedTestTypes: [acceptance, system, regression, exploratory, a11y-tuy-chon]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Đổi cách mở chi tiết tác vụ + ghi nhớ trong trình duyệt; không chạm tiền/quyền/tenant/service nên 0 hard gate. 2 flag mềm (regression-scope, flaky-risk) → normal."
nextAction:
  - "ok → parent gọi qa-test-planner (Phase 2). 11 Q (2 chặn: Q-02, Q-04), 6 GA, ~45 case, 1 part."
```

17/12 đồng bộ metadata sau Phase 3/8: thêm số case thực tế ở §7 (51 case, Chờ 4 A + 5 B, không Q mới); status giữ `ok` (lane normal, không có trạng thái pending cần đổi).
