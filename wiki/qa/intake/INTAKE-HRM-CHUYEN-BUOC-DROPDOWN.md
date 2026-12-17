---
featureId: HRM-CHUYEN-BUOC-DROPDOWN
caseCode: CBDD
title: "[HRM][Dự án][CR] Chuyển bước tác vụ bằng dropdown (CR-QLCV-08)"
sourceDoc: "tailieu/outline-2026-12-17/[HRM][Dự án][CR]_Chuyển bước tác vụ bằng dropdown.md (Change request CR-QLCV-08, Change Date 12/12/2026, Status Draft, Requested by / Written by / Supervised by để trống; Outline updatedAt 2026-12-17T01:58:23Z; đọc đủ dòng 1-144, trích HCB:<dòng>)"
uiReference: "Wireframe 'Gopany – Dự án và Tác vụ (bản hoàn chỉnh)' — artifact claude.ai (HCB:108), KHÔNG mở được từ repo; User Flow là embedded content (HCB:118), KHÔNG đọc được. UI chỉ dựa vào mô tả chữ ở HCB:106-114"
createdBy: QA
createdAt: 2026-12-17
phase: "1 — intake & classification"
status: confirmed — Hồng chốt shift-left 17/12
lane: high-risk
---

# INTAKE — HRM-CHUYEN-BUOC-DROPDOWN Chuyển bước tác vụ bằng dropdown ở đầu chi tiết tác vụ

> Phase 1 (qa-intake-classifier), run /qa-orchestrator 17/12/2026, dòng H1 của `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`.
> **Quy ước trích dẫn:** `HCB:<dòng>` = dòng trong file nguồn; `HMT:<dòng>` = `[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md` (CR-QLCV-03, dùng để rà chéo).
> **Quy ước project (brief §1):** không có `.project-config.yml`, không có FEAT spine → config inline, disciplines = [qa], web (HRM module Dự án), automation chưa cấu hình (Phase 4/5 bỏ qua). Không claim / không tick FEAT §4.4.

## 1. Nguồn và AC-source (B1)

- **AC-source = CR**: Business Rules BR-01…BR-05 (HCB:49-87) + Acceptance Criteria dạng Tình huống / Thao tác / Kết quả (HCB:91-104). Đủ để suy ra kỳ vọng → **không `blocked-no-ac`**.
- Tài liệu **đã tự đánh mã** (BR-01…05, AC-01…09 + AC-11…13, CR-01…03) → **không gán mã mới**; dùng nguyên mã nguồn. Bảng ánh xạ mã ↔ dòng ở §2.
- **Phạm vi In Scope (HCB:27-31):** dropdown chuyển bước ở chi tiết tác vụ, **cả 3 dạng mở** Sidebar / Modal / Toàn màn hình · danh sách chỉ hiện bước người dùng được phép chuyển · bỏ các nút "→ Chuyển sang …".
- **Out of Scope (HCB:33-37), KHÔNG viết case:** thay đổi thao tác kéo thả trên Kanban (nhưng **AC-13 buộc so sánh kết quả kéo thả = dropdown**, nên kéo thả chỉ xuất hiện như "đối chứng", không test hành vi kéo thả riêng) · cấu hình workflow / chuyển bước / điều kiện / quyền chuyển bước (chỉ dùng làm dữ liệu chuẩn bị) · chuyển bước nhiều tác vụ cùng lúc.
- **Chất lượng tài liệu — các điểm thiếu / lỗi (chi tiết ở Q-01):** Status **Draft**; thiếu **AC-10** (nhảy AC-09 → AC-11, HCB:101-102); HCB:60 câu "liệt kê ." bị cụt; HCB:136 câu "Các tình huống  được nghiệm thu" bị cụt; wireframe + User Flow không đọc được.

## 2. Trục truy vết

### 2.1 Bảng mã ↔ dòng nguồn

| Mã | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| CR-01 | Gộp nút → dropdown | Mỗi chuyển bước là một nút "→ Chuyển sang …" nhiều hàng → gộp vào **một dropdown đặt tại tên bước hiện tại** | HCB:43 |
| CR-02 | Ẩn chuyển bước không được phép | Trước: nút mờ không lý do → nay **ẩn**, danh sách chỉ còn bước chuyển được | HCB:44 |
| CR-03 | Đầu chi tiết gọn một hàng | Các tab Tổng quan / Checklist / Bình luận hiện ngay bên dưới | HCB:45 |
| BR-01 | Vị trí và cách hiển thị | Nút có viền: biểu tượng theo loại bước + tên bước hiện tại + ▾; cùng hàng: mã tác vụ, sao chép link, chọn dạng mở, đóng; như nhau ở 3 dạng mở; không còn nút "→ Chuyển sang …" | HCB:49-54 |
| BR-02 | Danh sách lựa chọn | Chỉ chuyển bước **đi ra từ bước hiện tại**, kể cả chuyển bước cấu hình từ "Bất kỳ bước nào"; thứ tự theo cấu hình; mỗi dòng = nhãn bước đích + biểu tượng + màu theo loại bước; **≥2 chuyển bước cùng tới một bước → thêm tên chuyển bước trước nhãn**; dự án chưa cấu hình chuyển bước → liệt kê (câu cụt, xem Q-01); không liệt kê bước hiện tại; danh sách dài → cuộn **bên trong** dropdown, không đẩy nội dung; không còn bước → vẫn mở được, hiện "Không có bước để chuyển" | HCB:56-63 |
| BR-03 | Chuyển bước không được phép | Không thuộc nhóm được bấm → **không hiện**; hệ thống **vẫn kiểm tra quyền phía hệ thống** khi chuyển; chuyển bước có yêu cầu trước khi chuyển mà tác vụ chưa đáp ứng → **vẫn hiện**, báo thiếu khi chọn | HCB:65-69 |
| BR-04 | Thực hiện chuyển bước | Chọn bước = cùng nghiệp vụ kéo thẻ Kanban, theo cài đặt workflow: (1) kiểm tra lại quyền tại thời điểm chọn, thu hồi → báo không chuyển được, giữ bước; (2) có yêu cầu mà chưa đáp ứng → hộp "Chưa thể <tên chuyển bước>" liệt kê mục thiếu, giữ bước; (3) có câu hỏi thêm → form; Hủy giữ bước; điền đủ ô bắt buộc + xác nhận mới chuyển; (4) không cài, hoặc đã đáp ứng và không có câu hỏi → **chuyển ngay**, không hộp / form; thành công: dropdown đổi tên bước mới, tác vụ sang cột mới, **lịch sử ghi người chọn + tên chuyển bước + bước cũ → mới + câu trả lời**, **tự động hoá gắn chuyển bước + quy tắc "Tác vụ vào bước" chạy như hiện tại**, hiện thông báo kết quả. Không đổi dạng mở / tab đang xem / nội dung đang nhập. Dropdown đóng khi chọn xong, bấm ra ngoài, Esc | HCB:71-82 |
| BR-05 | Bàn phím + trình đọc | Tab tới dropdown; Enter / Space mở; ↑/↓ di chuyển; Enter chọn; Esc đóng + trả focus về dropdown; đọc là **"Chuyển bước, bước hiện tại: <tên bước>"** | HCB:84-87 |
| AC-01 | Bước nhiều chuyển bước | Mở tác vụ ở "PO BA Tiếp nhận" (7 chuyển bước) → chỉ có dropdown, không nút "→ Chuyển sang"; tab hiện ngay dưới | HCB:93 |
| AC-02 | Mở dropdown | Đủ chuyển bước đi ra, đúng thứ tự cấu hình, nhãn đích theo màu loại bước, không có bước hiện tại | HCB:94 |
| AC-03 | Chưa cấu hình chuyển bước | Hiện "Chuyển sang <tên bước>" cho mọi bước khác bước hiện tại | HCB:95 |
| AC-04 | Không đủ quyền | Người không thuộc nhóm được bấm → chuyển bước đó không có trong danh sách | HCB:96 |
| AC-05 | Chuyển thành công | Chuyển bước **không** cài yêu cầu / câu hỏi → chuyển ngay; dropdown hiện bước mới; sang cột mới; lịch sử; thông báo | HCB:97 |
| AC-06 | Không có bước để chuyển | "Không có bước để chuyển" | HCB:98 |
| AC-07 | Ba dạng mở | Dropdown hiện và hoạt động như nhau ở Sidebar / Modal / Toàn màn hình; chuyển bước không đổi dạng mở hay tab đang xem | HCB:99 |
| AC-08 | Bàn phím | Tab → Enter → ↑/↓ → Esc; mở / chọn / đóng bằng bàn phím; đóng xong focus về dropdown | HCB:100 |
| AC-09 | Laptop nhỏ 14–15 inch | Tổng quan / Checklist / Bình luận không bị thu nhỏ hay đẩy khuất vì khu vực chuyển bước | HCB:101 |
| (AC-10) | **không có trong tài liệu** | Xem Q-01 | HCB:101→102 |
| AC-11 | Thiếu yêu cầu | Chuyển bước có yêu cầu "checklist phải xong", checklist chưa xong → hộp "Chưa thể …" liệt kê mục thiếu; giữ bước | HCB:102 |
| AC-12 | Có câu hỏi thêm | Form mở; Hủy giữ bước; điền đủ ô bắt buộc + xác nhận → chuyển + lưu câu trả lời vào lịch sử | HCB:103 |
| AC-13 | Kéo thả = dropdown | Kéo thẻ Kanban sang bước đích của AC-05 / 11 / 12 → kết quả giống hệt chọn trong dropdown | HCB:104 |

User Story (HCB:124-128): "Xem tác vụ không bị che" ← AC-01, AC-09 · "Chuyển bước nhanh" ← AC-02, 03, 05, 07, 08, 13 · "Chỉ thấy bước được phép" ← AC-04, 06, 11, 12. Definition of Done: HCB:132-136.

**Độ phủ BR ← AC:** BR-01 (AC-01, 07, 09) · BR-02 (AC-02, 03, 06) · BR-03 (AC-04, AC-11 một phần) · BR-04 (AC-05, 11, 12, 13, 07) · BR-05 (AC-08). **5/5 BR có ≥1 AC; 3/3 CR có BR đỡ.**

### 2.2 Vế BR không có AC riêng → **nhóm A**, Trace ghi BR (đúng chữ tài liệu)

| Vế quy tắc | BR / dòng |
|---|---|
| Biểu tượng + tên bước + ▾ trong nút **có viền**; 4 phần tử cùng hàng (mã tác vụ, sao chép link, chọn dạng mở, đóng) | BR-01 / HCB:51-52 |
| Chuyển bước cấu hình từ **"Bất kỳ bước nào"** có trong danh sách | BR-02 / HCB:58 |
| Hai chuyển bước cùng tới một bước → hiện thêm **tên chuyển bước trước nhãn** | BR-02 / HCB:59 |
| Danh sách dài **cuộn bên trong dropdown**, không đẩy nội dung chi tiết | BR-02 / HCB:62 (+ UI HCB:111) |
| Dropdown mở **đè lên** nội dung, không đẩy xuống; rê chuột / phím ↑↓ thì dòng được **làm nổi** | UI / HCB:111-112 |
| Chuyển bước có yêu cầu mà chưa đáp ứng vẫn **hiện** trong danh sách (phân biệt với AC-04) | BR-03 / HCB:69 |
| **Kiểm tra quyền phía hệ thống** khi chuyển, kể cả khi danh sách đã ẩn; quyền thu hồi giữa chừng → báo không chuyển được, giữ bước | BR-03 / HCB:68, BR-04.1 / HCB:76 |
| Yêu cầu + câu hỏi thêm **chỉ** áp dụng khi chuyển bước đó có cài trong workflow; thứ tự kiểm: quyền → yêu cầu → câu hỏi → chuyển (suy từ thứ tự 1→4) | BR-04 / HCB:23, 76-79 |
| Chuyển bước **không đổi dạng mở, tab đang xem, nội dung đang nhập** | BR-04 / HCB:81 (AC-07 chỉ nêu dạng mở + tab) |
| Dropdown **đóng khi chọn xong / bấm ra ngoài / Esc** | BR-04 / HCB:82 |
| Lịch sử ghi đủ 4 trường; automation "gắn chuyển bước" + "Tác vụ vào bước" chạy; có thông báo kết quả | BR-04 / HCB:79 (AC-05 chỉ nêu "lịch sử ghi lại") |
| Tên đọc bởi trình đọc màn hình đúng chuỗi "Chuyển bước, bước hiện tại: <tên bước>" | BR-05 / HCB:87 |
| Tên bước đổi theo khi chuyển (dropdown hiện bước mới) + loại bước mới → biểu tượng / màu mới | BR-01, BR-04 / HCB:51, 79 |

## 3. Đánh giá rủi ro test (B2)

### 3.1 Cờ QA (đối chiếu `wiki/RISK_LANES.md` § Lanes — QA)

| Flag | Bật? | Căn cứ |
|---|---|---|
| `no-ac-source` | **Không** | Có BR + AC testable (HCB:49-104) |
| `security-test` | **Có** | Hiển thị theo quyền (BR-03 / AC-04: chuyển bước không thuộc nhóm → phải **ẩn**, không rò rỉ); **kiểm tra quyền phía hệ thống tại thời điểm chọn** (BR-03 HCB:68, BR-04.1 HCB:76) → cần test phân quyền + thu hồi quyền giữa chừng + gọi tắt UI |
| `regression-scope` | **Có** | Đụng luồng chuyển bước — luồng nghiệp vụ chính của module Dự án đã ship; thay đầu chi tiết tác vụ ở **cả 3 dạng mở**; dùng chung nghiệp vụ với kéo thả Kanban (AC-13), lịch sử, tự động hoá (HCB:79, 134) → cần hồi quy kéo thả + form hỏi thêm + hộp "Chưa thể" + lịch sử |
| `flaky-risk` | **Có** | Tự động hoá chạy theo chuyển bước (thời điểm chạy không nêu, HCB:79); thu hồi quyền / đổi bước đồng thời (HCB:76); dropdown đóng / focus / overlay phụ thuộc timing; Kanban cập nhật cột mới |
| `data-integrity` | Không | Không tiền / tồn kho / số dư / migration. Lưu ý: ghi lịch sử + đổi trạng thái tác vụ là dữ liệu nghiệp vụ nhưng không thuộc loại hard gate |
| `cross-service-e2e` | Không (theo tài liệu) | Tài liệu không nêu nhiều service; tự động hoá có thể đi qua service khác nhưng chưa có căn cứ — hỏi ở Q-10 |
| `multi-tenant-isolation` | Không | Cô lập dự án / workspace không phải điều kiện đúng-sai của CR |

**Số cờ (ngoài `no-ac-source`): 3** (`security-test`, `regression-scope`, `flaky-risk`) → theo bảng đếm cờ thuần tuý = **normal**.

### 3.2 Hard gate QA — quyết định

- Hard gate `security-test` ("Đổi permission / cross-tenant rule / auth flow cần test rò rỉ"): **kích hoạt có chủ ý (bảo thủ)**. Lý do: CR **không đổi luật quyền** (cấu hình quyền chuyển bước nằm ngoài phạm vi, HCB:36), nhưng **đổi cách quyền được thể hiện** (nút mờ → ẩn hẳn, HCB:44) và **ép kiểm tra quyền phía hệ thống ở thời điểm chọn** (HCB:68, 76). Hai điểm này đúng là chỗ rò rỉ quyền xảy ra (lộ chuyển bước trái quyền trong danh sách; chọn được khi đã bị thu hồi). Test phân quyền + rò rỉ là bắt buộc → coi chạm gate.
- Gate `data-integrity` / `cross-service-e2e` / `multi-tenant-isolation`: không kích hoạt.
- **Ghi chú cho Hồng:** nếu Hồng coi "không đổi luật quyền" là không chạm gate thì lane **hạ xuống normal** (3 cờ). Hệ quả: bỏ exploratory + automation regression; vẫn giữ a11y vì BR-05 / AC-08 là yêu cầu của CR. Khuyến nghị: **giữ high-risk**.

## 4. Lane, test depth, test type, skill (B3-B6)

```yaml
status: confirmed — Hồng chốt shift-left 17/12   # trước đó: high-risk-pending-confirmation
featureId: "HRM-CHUYEN-BUOC-DROPDOWN"
lane: high-risk
flags: [security-test, regression-scope, flaky-risk]
hardGatesTriggered: [security-test]
testDepth: "Happy/Edge/Error đủ AC + exploratory + a11y + automation regression (chưa cấu hình → chỉ thiết kế, Phase 4/5 bỏ qua) + confirm scope với user"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
```

- `acceptance`: mọi AC. `system`: luồng nhiều bước (quyền → yêu cầu → form → chuyển → lịch sử). `e2e`: UI FE↔BE, Kanban + lịch sử + tự động hoá. `regression`: lane high-risk + `regression-scope` (kéo thả cùng nghiệp vụ). `exploratory`: high-risk + `flaky-risk` (đồng thời, quyền thu hồi, click nhanh, dropdown trong Modal bị cắt). `a11y`: bắt buộc (UI + BR-05 + high-risk).
- Không đề xuất `perf-smoke` (không batch / read-heavy). Không lặp white-box (unit / integration / contract là của dev).
- Skill: `qa-api-test` cho kiểm tra quyền phía hệ thống (gọi chuyển bước khi không có quyền); `qa-test-data` cho workflow mẫu + tài khoản theo nhóm (Q-07); `qa-e2e-playwright` cho a11y (axe / cây accessibility) + 3 dạng mở.

## 5. Câu hỏi cần BA (Q) — Q-01…Q-17

Chú giải: **Chặn cục bộ** = vài case không viết được Expected đúng → `Chờ Q-nn`, "KHÔNG tính phủ". **Không chặn** = có giả định GA, case vẫn viết đủ. **Không có Q chặn toàn cục.**

| Q | Mức | Câu hỏi | Dòng | Xử lý tạm |
|---|---|---|---|---|
| Q-01 | Không chặn | Tài liệu thiếu chữ: (a) HCB:60 "Dự án chưa cấu hình chuyển bước: liệt kê ." bị cụt; (b) HCB:136 "Các tình huống  được nghiệm thu" bị cụt; (c) **thiếu AC-10** (AC-09 → AC-11). AC-10 là AC bị xoá hay chưa viết? Có AC nào chưa có trong bảng không (vd quyền thu hồi, lịch sử, automation)? Status còn **Draft**, có đổi nữa không? | 60, 101-102, 136, 7 | GA-01 |
| Q-02 | **Chặn cục bộ** | "Hiện thông báo kết quả" khi chuyển thành công: dạng gì (toast / banner), **chữ cụ thể**, thời gian hiện? | 79, 97 | Case chỉ kiểm "có thông báo kết quả"; case kiểm chữ → `Chờ Q-02` |
| Q-03 | **Chặn cục bộ** | BR-04.1 quyền bị thu hồi: "báo không chuyển được" — dạng + chữ thông báo; sau đó dropdown **có tự làm mới danh sách** (ẩn bước vừa bị thu hồi) hay giữ nguyên? Tác vụ có bị đổi gì khác không? | 76 | Expected "báo không chuyển được + giữ bước" đúng chữ; phần chữ / làm mới → `Chờ Q-03` |
| Q-04 | Không chặn | "Loại bước" gồm những loại nào, biểu tượng / màu cụ thể từng loại? Màu trong dropdown có trùng màu cột Kanban / badge bước trong workflow không? | 51, 59, 94, 112 | GA-02 |
| Q-05 | Không chặn | Khi ≥2 chuyển bước cùng tới một bước: định dạng dòng "tên chuyển bước + nhãn đích" (ký tự ngăn cách, đậm / nhạt)? Chuyển bước từ "Bất kỳ bước nào" có được gắn dấu hiệu riêng không? | 58-59 | GA-03 |
| Q-06 | Không chặn | Dự án chưa cấu hình chuyển bước (AC-03): (a) thứ tự danh sách "mọi bước khác" theo gì (thứ tự bước / cột)? (b) có phân quyền theo nhóm không hay mọi thành viên thấy đủ? (c) chữ "Chuyển sang <tên bước>" là nhãn nguyên văn? | 60, 95 | GA-04 |
| Q-07 | Không chặn thiết kế (chặn khi chạy) | Môi trường test: có dự án mẫu với bước "PO BA Tiếp nhận" (7 chuyển bước, AC-01), chuyển bước "Bất kỳ bước nào", 2 chuyển bước cùng đích, chuyển bước có yêu cầu (checklist / người thực hiện), có câu hỏi thêm (ô bắt buộc + không bắt buộc), automation mẫu, và ≥3 tài khoản thuộc nhóm khác nhau (được / không được bấm, thành viên chỉ xem) không? Ai cấu hình? | 58-59, 69, 77-78, 93 | Ghi vào bảng Test data của plan; cấu hình workflow là chuẩn bị, không test |
| Q-08 | Không chặn | "Yêu cầu trước khi chuyển" có những loại nào ngoài ví dụ "checklist phải xong", "phải có người thực hiện"? "Câu hỏi thêm" gồm những kiểu ô nào, validation / thông báo ô bắt buộc trống? Hộp "Chưa thể …" liệt kê mục thiếu theo định dạng nào (mỗi yêu cầu một dòng)? Khi cùng lúc thiếu yêu cầu **và** có câu hỏi: chỉ hiện hộp "Chưa thể" (không mở form) đúng không? | 69, 77-78, 102-103 | GA-05 |
| Q-09 | Không chặn | "Lịch sử" xem ở đâu (không có tab Lịch sử trong 3 tab nêu ở HCB:45; có thể là mục trong Tổng quan / Bình luận / hoạt động)? Định dạng hiển thị 4 trường? | 79, 97, 103, 113 | GA-06 |
| Q-10 | **Chặn cục bộ** | Tự động hoá "gắn với chuyển bước" và quy tắc "Tác vụ vào bước": liệt kê loại hành động có thể kiểm (đổi người thực hiện, gửi thông báo, tạo việc …)? Chạy đồng bộ hay bất đồng bộ, độ trễ chấp nhận được? Có chạm service khác (→ `cross-service-e2e`)? | 79, 134 | Case automation → `Chờ Q-10`; "KHÔNG tính phủ" |
| Q-11 | Không chặn | Tác vụ **đã bị người khác chuyển bước** khi dropdown đang mở (danh sách cũ) rồi chọn; **bấm chọn hai lần liên tiếp / trong lúc đang xử lý**; hai người chuyển cùng lúc — hệ thống xử lý thế nào? Dropdown có bị vô hiệu khi đang gửi? | 76, 79 | Case nhóm B (exploratory), Expected `Chờ Q-11` |
| Q-12 | Không chặn | AC-09 "laptop 14–15 inch như hiện trạng": độ phân giải / zoom cụ thể (1366×768, 1440×900, 1536×864)? Tiêu chí đo "không bị thu nhỏ hay đẩy khuất" (so với trước CR; số dòng nội dung nhìn thấy tối thiểu không cần cuộn)? Áp dụng cho cả 3 dạng mở? | 101, 45 | GA-07 |
| Q-13 | Không chặn | "Đầu chi tiết gọn một hàng" khi **tên bước dài / mã tác vụ dài / Sidebar hẹp**: cắt "…", tooltip, hay co lại? Danh sách dropdown có độ rộng tối đa, nhãn dài xử lý thế nào? Dropdown trong **Modal** có bị cắt (overflow) không? | 45, 110-111 | Case nhóm B, `Chờ Q-13` |
| Q-14 | Không chặn | Người **không có quyền sửa tác vụ** (chỉ xem) / tác vụ ở **bước cuối không có chuyển bước đi ra** / tác vụ đã đóng-lưu trữ: dropdown vẫn hiện và bấm mở được (hiện "Không có bước để chuyển") hay bị vô hiệu / ẩn? | 63, 98 | GA-08 |
| Q-15 | Không chặn | Kéo thả: AC-13 chỉ nêu 3 tình huống. Khi **kéo vào cột không được phép** (không thuộc nhóm được bấm, hoặc không có chuyển bước tới cột đó): kết quả có giống "không có trong dropdown" (chặn + báo) không? Quyền phía hệ thống kiểm tra như nhau? | 35, 73, 104 | GA-09; case đối chứng nhóm B |
| Q-16 | Không chặn | BR-05 chỉ nêu Tab / Enter / Space / ↑↓ / Esc. Còn: ↑↓ ở đầu / cuối danh sách có **quay vòng**? Home / End? Tab khi đang mở danh sách (đóng hay đi tiếp)? Bấm ra ngoài thì focus về đâu? Nhãn đọc từng dòng (vd "Chuyển sang X")? Thông báo kết quả có được đọc (live region)? Kiểm bằng trình đọc nào (NVDA / VoiceOver)? | 86-87, 100 | GA-10 |
| Q-17 | Không chặn | Sau chuyển bước thành công: cột Kanban cập nhật **ngay** (kể cả khi chi tiết mở Modal / Toàn màn hình che Kanban) hay khi đóng chi tiết? Người khác đang xem Kanban có thấy cập nhật realtime không? | 79, 97 | GA-11 |

## 6. Giả định đề xuất (GA) — chờ Hồng duyệt

| GA | Liên kết | Giả định | Ảnh hưởng case |
|---|---|---|---|
| GA-01 | Q-01 | HCB:60 cụt = nội dung AC-03 (HCB:95): hiện "Chuyển sang <tên bước>" cho mọi bước khác bước hiện tại. HCB:136 cụt = "mọi AC đều được nghiệm thu". Không có AC-10 → bỏ qua, không bịa case | AC-03 |
| GA-02 | Q-04 | "Biểu tượng / màu theo loại bước" kiểm bằng: **nhất quán** với biểu tượng / màu loại bước đó ở nơi khác (cột Kanban / nút đầu chi tiết) + hai bước cùng loại cùng màu; không kiểm mã màu cụ thể | BR-01, BR-02, AC-02 |
| GA-03 | Q-05 | Dòng trùng đích hiển thị **cả hai phần**, tên chuyển bước **đứng trước** nhãn đích, phân biệt được hai dòng; không kiểm ký tự ngăn cách | BR-02 / HCB:59 |
| GA-04 | Q-06 | Dự án chưa cấu hình chuyển bước: thứ tự theo **thứ tự bước (trái → phải trên Kanban)**; mọi thành viên thấy đủ (không có nhóm quyền để lọc) | AC-03 |
| GA-05 | Q-08 | Phạm vi verify yêu cầu = **hai ví dụ trong tài liệu** (checklist phải xong, phải có người thực hiện) + một form hỏi thêm có ô bắt buộc / không bắt buộc; hộp "Chưa thể" khi thiếu yêu cầu **không** mở form hỏi thêm; nội dung mục thiếu / validation form theo hiện trạng kéo thả (AC-13) | BR-03, BR-04, AC-11, AC-12 |
| GA-06 | Q-09 | Lịch sử xem ở **khu vực hiện hành đang hiển thị lịch sử / hoạt động của tác vụ**; case kiểm đủ 4 trường (người chọn, tên chuyển bước, bước cũ → mới, câu trả lời nếu có). Nếu không tìm thấy → ghi defect + hỏi BA | BR-04 / AC-05, AC-12 |
| GA-07 | Q-12 | Laptop nhỏ = viewport **1366×768** và **1440×900** (+ zoom 100%); "không bị đẩy khuất" = ba tab hiện ngay dưới đầu một hàng, vùng nội dung nhìn được lớn hơn / bằng khi còn các nút cũ; kiểm ở cả 3 dạng mở | AC-09 |
| GA-08 | Q-14 | Dropdown **luôn hiện và mở được** với mọi thành viên (không bị vô hiệu); không có bước phù hợp → "Không có bước để chuyển" (BR-02, HCB:63) | AC-06 |
| GA-09 | Q-15 | Kéo thả đối chứng: kéo vào cột không được phép → tác vụ giữ nguyên bước (đối chiếu "không có trong dropdown"); chỉ làm đối chứng AC-13, không test thao tác kéo thả riêng | AC-13 |
| GA-10 | Q-16 | A11y chỉ kiểm điều BR-05 nêu + cây accessibility / axe của trình duyệt (không dùng NVDA / VoiceOver thật); mở rộng (quay vòng, Home / End, đọc từng dòng) → nhóm B `Chờ Q-16` | BR-05, AC-08 |
| GA-11 | Q-17 | Kiểm Kanban theo hai thời điểm: (a) mở Sidebar thì thấy ngay; (b) Modal / Toàn màn hình thì kiểm sau khi đóng chi tiết. Không kiểm realtime đa người | BR-04, AC-05 |

## 7. Ảnh hưởng chéo (rà chéo theo brief §3)

**Kết quả rà:** `grep` toàn `tailieu/*.md`, `tailieu/Gopany-App*`, `wiki/qa/test-cases/*.md`, `wiki/qa/test-plans/*.md`, `wiki/qa/intake/*.md`, `wiki/*.md` với từ khoá Kanban / "Tác vụ vào bước" / "→ Chuyển sang" / "chuyển bước tác vụ" / PO BA / QLCV → **không có kết quả** ngoài hai file HRM trong `tailieu/outline-2026-12-17/`. **Repo chưa có case HRM / Kanban nào** → không có case hiện có bị ảnh hưởng, không có logic cũ bị lật. (Trang Outline "Thu gọn cột kanban" do người khác làm, không có trong repo — không rà được; xem rủi ro bên dưới.)

| # | Tài liệu | Quan hệ | Trích dẫn | Tác động |
|---|---|---|---|---|
| X-1 | H2 `[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md` (CR-QLCV-03) | **Phụ thuộc chéo trực tiếp.** "Nút chọn dạng mở" nằm cùng hàng với dropdown (HCB:52, 110) — là chính menu của H2 (HMT:25, 82). Ba dạng Sidebar / Modal / Toàn màn hình định nghĩa ở HMT:47 | HCB:52, 99 ↔ HMT:25, 47, 82 | AC-07 của H1 phải dùng ba dạng theo H2; **dạng mặc định Sidebar** (HMT:49, AC-01 HMT:70) làm dạng mở đầu cho case H1 |
| X-2 | H2 — giữ ngữ cảnh | Cả hai nói đổi / chuyển không làm mất nội dung đang nhập | HCB:81 ↔ HMT:40, 62, AC-08 (HMT:77) | Case chéo: nhập dở bình luận → chuyển bước → nội dung còn; nhập dở → đổi dạng → còn. Nên kiểm **thứ tự kết hợp** (chuyển bước rồi đổi dạng; đổi dạng rồi chuyển bước) |
| X-3 | H2 — ghi nhớ dạng mở | Chuyển bước không được đổi dạng mở đã lưu (HCB:81, 99). Lựa chọn lưu trong trình duyệt (HMT:54-55) | HCB:99 ↔ HMT:54-55, AC-05/06 (HMT:74-75) | Case: chuyển bước rồi tải lại → vẫn đúng dạng đã lưu |
| X-4 | H2 — đóng chi tiết | Đóng chi tiết trở về đúng dự án / chế độ xem (HMT:63, AC-09 HMT:78); H1 kiểm Kanban sau khi đóng Modal / Toàn màn hình | HCB:79 ↔ HMT:63 | GA-11 |
| X-5 | H2 — wireframe | Cùng "Gopany – Dự án và Tác vụ (bản hoàn chỉnh)" / wireframe DA-01 (HMT:87); không mở được ở repo | HCB:108 ↔ HMT:87 | Không có nguồn UI chi tiết → mọi kiểm UI chỉ theo chữ (Q-04, Q-13) |
| X-6 | H3 `[HRM]_Tối ưu tìm kiếm Danh sách Nhân sự.md` | Rà từ khoá chuyển bước / Kanban / Dự án → **không liên quan** | — | Không ảnh hưởng |
| X-7 | Test case Zalo Chat (`wiki/qa/test-cases/*.md`) | Khác module (CRM Zalo Chat) | — | Không ảnh hưởng |
| X-8 | Trang Outline "Thu gọn cột kanban" (brief §3) | Cùng module Kanban; có thể đổi cách hiển thị cột / thẻ → ảnh hưởng bước "tác vụ sang cột mới" (AC-05) nếu cột bị thu gọn | (không có trong repo) | **Rủi ro chưa rà được**: khi kiểm tác vụ sang cột mới, tránh cột đang thu gọn; hỏi Hồng có bản tải về không |

## 8. Ước lượng số case và chia part

| Nhóm | Phạm vi | Ước case |
|---|---|---|
| BR-01 hiển thị + AC-01 | Đầu một hàng, 4 phần tử, nút có viền, không còn nút cũ, 7 chuyển bước | 8-10 |
| BR-02 danh sách + AC-02, AC-03, AC-06 | Thứ tự, không có bước hiện tại, "Bất kỳ bước nào", trùng đích, chưa cấu hình, cuộn, không đẩy nội dung, rỗng | 14-16 |
| BR-03 quyền + AC-04 | Ẩn theo nhóm, ≥2 vai, vẫn hiện khi thiếu yêu cầu, kiểm quyền phía hệ thống (API / thu hồi) | 7-9 |
| BR-04 thực hiện + AC-05, 11, 12 | Chuyển ngay, hộp "Chưa thể", form (hủy / thiếu ô / đủ), đóng dropdown 3 cách, lịch sử, automation, không đổi tab / nội dung | 18-22 |
| AC-07 ba dạng + AC-09 laptop | Ma trận 3 dạng × (hiện / chọn / không đổi dạng+tab); 2 viewport | 8-10 |
| BR-05 + AC-08 bàn phím / a11y | Tab, Enter, Space, ↑↓, Esc + focus, tên đọc, axe | 8-10 |
| AC-13 đối chứng kéo thả | 3 tình huống × giống dropdown + 1-2 đối chứng quyền | 5-6 |
| Nhóm B (exploratory, Chờ Q-11 / Q-13 / Q-16) | Stale / click đôi / tên dài / Modal bị cắt / mở rộng bàn phím | 8-10 |
| Chéo H2 (X-2, X-3) | Nhập dở + đổi dạng + tải lại | 3-4 |
| **Tổng ước** | | **≈ 85-105 (lấy 95; nhóm A ≈ 80 / nhóm B ≈ 15)** |
| **Thực tế (đồng bộ 17/12)** | File case chính `HRM-CHUYEN-BUOC-DROPDOWN.md` | **91 case = A 76 + B 15; case `Chờ Q-nn` = 19** (5 A + 14 B; Q chặn cục bộ Q-02 / Q-03 / Q-10) |

- **Chia part: CÓ, 2 part** (trần ~55/part). Gợi ý: **P1** = BR-01, BR-02, BR-03, AC-07, AC-09 (≈ 45-48 case) · **P2** = BR-04, BR-05, AC-13, chéo H2, nhóm B (≈ 47-50 case). Mã `[CBDD_001]…` đánh liên tục xuyên part.
- Phủ nhóm A theo §2.2 (vế BR không AC) — **không độn**: mỗi case một lý do (vai / dạng mở / loại chuyển bước / bàn phím khác nhau).

## 9. Điểm đáng chú ý cho planner / writer

- **Phân biệt AC-04 và AC-11:** thiếu **quyền** → bước **ẩn** (AC-04); thiếu **yêu cầu** → bước **vẫn hiện**, báo khi chọn (BR-03 / HCB:69, AC-11). Viết sai chiều là lỗi phổ biến.
- Thứ tự xử lý khi chọn: quyền (hệ thống) → yêu cầu → câu hỏi → chuyển (HCB:76-79). Một chuyển bước thiếu yêu cầu **và** có câu hỏi: theo thứ tự trên chỉ hiện "Chưa thể" (GA-05).
- Kiểm quyền phía hệ thống cần cách **không đi qua UI** (qa-api-test) hoặc kịch bản thu hồi quyền giữa chừng bằng hai phiên.
- Nội dung tự động hoá / lịch sử / thông báo = data có thể trễ → dùng chờ có điều kiện, tránh sleep cố định (flaky-risk).
- Dữ liệu cấu hình workflow là **chuẩn bị**, không test (HCB:36). Q-07 phải chốt trước khi chạy.
- Case bảo mật mô tả bằng lời, không payload nguyên dạng (brief §5).

## 10. Hành động tiếp theo (`nextAction`)

- **high-risk-pending-confirmation → parent DỪNG, hỏi Hồng:** (1) xác nhận lane **high-risk** (gate `security-test` bảo thủ — hạ normal được) hay normal; (2) duyệt **GA-01…GA-11**; (3) chấp nhận **2 part ~95 case**; (4) lưu ý **Q-02, Q-03, Q-10** chặn cục bộ, **Q-07** (dữ liệu test) cần chốt trước khi chạy, **Q-01** (thiếu AC-10 + câu cụt, tài liệu còn Draft) nên gửi BA.
- Theo quy ước shift-left (memory 30/10): nếu Hồng chọn "Tiếp Phase 2–3 ngay" → planner/writer ghi `Chờ Q-nn` cho case phụ thuộc Q-02 / 03 / 10 / 11 / 13 / 16, không `Chờ` hàng loạt (không Q chặn toàn cục).
- Phase 4/5 (automation) bỏ qua do chưa cấu hình; phần "automation regression" của high-risk chỉ dừng ở **thiết kế / đánh dấu case nên tự động hoá** trong plan.

## 11. Q bổ sung từ Phase 3 (17/12)

> Phát sinh khi viết test case (2 part), gán mã chính thức ở bước gộp. Case liên quan theo ID của file gộp `wiki/qa/test-cases/HRM-CHUYEN-BUOC-DROPDOWN.md` (bảng ID part → ID gộp: `wiki/qa/test-cases/_parts-HRM-CHUYEN-BUOC-DROPDOWN/ID-MAP.md`). Cả 4 Q **không chặn**; chưa có GA mới.

| Q | Mã tạm | Mức | Câu hỏi | Dòng | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-18 | Q-P1-01 | Không chặn | Chuyển bước ngoài quyền bị gọi thẳng vào hệ thống (không qua giao diện): phản hồi từ chối có mã trạng thái / chữ thông báo cụ thể nào? Tài liệu chỉ nói "kiểm tra quyền phía hệ thống" | 68 | [CBDD_028], [CBDD_029] — chỉ kiểm tác vụ giữ nguyên bước; phản hồi ghi lại làm evidence, không là tiêu chí pass |
| Q-19 | Q-P1-02 | Không chặn | Người dùng thuộc nhiều nhóm (một nhóm được bấm, một nhóm không) có thấy chuyển bước đó không? Tài liệu chỉ nói "không thuộc nhóm được bấm thì không hiện" | 67 | [CBDD_091] (nhóm B, ĐO & GHI, `Chờ Q-19`, KHÔNG tính phủ; cần tài khoản U-MULTI dựng thêm, xin Q-07). Chưa có case nhóm A: BA chốt xong mới viết Expected khẳng định |
| Q-20 | Q-P2-01 | Không chặn | BR-04.1 kiểm tra quyền "tại thời điểm chọn": nếu quyền bị thu hồi sau khi form hỏi thêm đã mở, lúc bấm xác nhận form hệ thống có kiểm tra lại quyền không (chặn + báo, hay vẫn chuyển)? | 76, 78 | [CBDD_090] (nhóm B, ĐO & GHI, `Chờ Q-20`) |
| Q-21 | Q-P2-02 | Không chặn | Hộp "Chưa thể …" và form hỏi thêm đóng bằng nút nào (OK / Đóng / Hủy); phím Esc có đóng không; bấm ra ngoài hộp có đóng không? | 77-78, 102-103 | [CBDD_054], [CBDD_055], [CBDD_056], [CBDD_059] — Steps ghi "Đóng hộp" / "Bấm Hủy"; chỉ ảnh hưởng cách ghi bước đóng |

---

17/12 đồng bộ metadata sau Phase 3/8: status high-risk-pending-confirmation → confirmed (Hồng chốt shift-left 17/12); thêm số case thực tế ở §8 (91 case, Chờ 19); sửa case liên quan Q-19 → [CBDD_091], Q-20 [CBDD_088] → [CBDD_090].
