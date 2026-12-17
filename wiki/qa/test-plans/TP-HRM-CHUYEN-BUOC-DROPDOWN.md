---
id: TP-HRM-CHUYEN-BUOC-DROPDOWN
feature: HRM-CHUYEN-BUOC-DROPDOWN   # không có FEAT spine (brief §1) → dùng feature id kebab, mã case CBDD
createdBy: QA
createdAt: 2026-12-17
status: Approved (design xong, review 91.33 pass 17/12)          # Draft | Ready | Executing | Signed-off
---

# TP-HRM-CHUYEN-BUOC-DROPDOWN: Test Plan — Chuyển bước tác vụ bằng dropdown (CR-QLCV-08)

> Test plan cho 1 feature (không có FEAT). Nguồn AC/BR = `tailieu/outline-2026-12-17/[HRM][Dự án][CR]_Chuyển bước tác vụ bằng dropdown.md` (trích `HCB:<dòng>`), mã BR/AC dùng đúng mã nguồn (BR-01…05, AC-01…09 + AC-11…13, CR-01…03).
> Intake: `wiki/qa/intake/INTAKE-HRM-CHUYEN-BUOC-DROPDOWN.md` (Q-01…Q-17, GA-01…GA-11, bảng mã ↔ dòng §2.1, vế BR không AC §2.2).
> Brief run: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (§4 quy ước, §5 danh sách cấm, §7 quyết định Hồng 17/12: shift-left Phase 2–3, duyệt hết GA, giữ hard gate theo intake).
> Test-DESIGN chạy ngay (shift-left); chỉ execution mới cần entry ở mục 4.

## 1. Scope
- **In scope (QA black-box):**
  - Dropdown chuyển bước ở đầu chi tiết tác vụ, **cả 3 dạng mở** Sidebar / Modal / Toàn màn hình (HCB:29); đầu chi tiết gọn một hàng, các tab Tổng quan / Checklist / Bình luận hiện ngay dưới (CR-01, CR-03).
  - Danh sách lựa chọn: chỉ chuyển bước đi ra từ bước hiện tại, thứ tự theo cấu hình, nhãn + biểu tượng + màu theo loại bước, trùng đích, "Bất kỳ bước nào", chưa cấu hình chuyển bước, rỗng "Không có bước để chuyển", cuộn trong dropdown (BR-02).
  - Ẩn chuyển bước không được phép (CR-02, BR-03), kiểm quyền phía hệ thống tại thời điểm chọn (kể cả gọi tắt UI, thu hồi quyền giữa chừng), chuyển bước thiếu yêu cầu **vẫn hiện**.
  - Thực hiện chuyển bước (BR-04): quyền → yêu cầu ("Chưa thể …") → câu hỏi thêm (form) → chuyển ngay; lịch sử, tự động hoá gắn chuyển bước + "Tác vụ vào bước", thông báo kết quả, Kanban cột mới, không đổi dạng mở / tab / nội dung đang nhập, đóng dropdown 3 cách.
  - Bàn phím + trình đọc màn hình (BR-05, AC-08), laptop nhỏ (AC-09).
  - **Đối chứng kéo thả = dropdown** (AC-13) — chỉ so kết quả, không test thao tác kéo thả riêng.
  - Phụ thuộc chéo H2 (CR-QLCV-03, `HMT:`): giữ nội dung đang nhập, ghi nhớ dạng mở sau chuyển bước (intake X-2, X-3).
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu, HCB:33-37 — KHÔNG viết case):** thay đổi thao tác kéo thả Kanban · cấu hình workflow / chuyển bước / điều kiện / quyền chuyển bước (chỉ là dữ liệu chuẩn bị) · chuyển bước nhiều tác vụ cùng lúc. Không có AC-10 (Q-01/GA-01) → không bịa case. Không verify wireframe / User Flow (không đọc được).
- **Feature:** HRM-CHUYEN-BUOC-DROPDOWN — gộp các nút "→ Chuyển sang …" thành một dropdown tại tên bước hiện tại, chỉ hiện chuyển bước người dùng được phép, dùng chung nghiệp vụ chuyển bước với kéo thả Kanban.

## 2. Test types áp dụng
Lane high-risk, testDepth = deep (intake §4): Happy / Edge / Error đủ AC + exploratory + a11y; automation regression chỉ thiết kế.

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | 12 AC (AC-01…09, AC-11…13) mỗi AC ≥ 1 case; vế BR không có AC → nhóm A, Trace ghi BR (intake §2.2). Mức quan trọng: phân biệt AC-04 (thiếu quyền → **ẩn**) và AC-11 (thiếu yêu cầu → **vẫn hiện**, báo khi chọn). |
| System / E2E | ✅ | Luồng nhiều bước quyền → yêu cầu → form → chuyển → lịch sử → Kanban → tự động hoá, qua UI FE↔BE, 3 dạng mở. Hard gate security-test: kiểm quyền phía hệ thống bằng đường **không đi qua UI** (API trực tiếp) và kịch bản thu hồi quyền bằng hai phiên. |
| Regression | ✅ | `regression-scope` + high-risk: đối chứng kéo thả = dropdown (AC-13), hộp "Chưa thể", form hỏi thêm, lịch sử, tự động hoá dùng chung nghiệp vụ. Đánh dấu "nên tự động hoá" trong test case (AC-01, 02, 04, 05, 07, 08, 11, 12, 13 + API quyền). |
| Exploratory | ✅ | high-risk + `flaky-risk`: tác vụ bị đổi bước khi dropdown đang mở (stale), bấm chọn hai lần, tên bước/mã dài, dropdown trong Modal bị cắt, mở rộng bàn phím. Là case nhóm B, Expected `Chờ Q-11` / `Chờ Q-13` / `Chờ Q-16`, Note "KHÔNG tính phủ". |
| Accessibility (a11y) | ✅ | Bắt buộc (BR-05 / AC-08 + high-risk). Theo GA-10: cây accessibility / axe của trình duyệt, **không** dùng NVDA / VoiceOver thật; kiểm chuỗi "Chuyển bước, bước hiện tại: <tên bước>". Phần mở rộng (quay vòng, Home/End, live region) → nhóm B `Chờ Q-16`. |
| Perf-smoke | ☐ | Không áp dụng — không batch / read-heavy (intake §4). |

## 3. Môi trường + dữ liệu
- **Env:** chưa chốt (Q-07). Môi trường chính = **staging** (high-risk, cần workflow mẫu + nhiều tài khoản), UAT để xác nhận cuối; local không dùng vì cần dữ liệu workflow chuẩn. Trình duyệt chính: Chrome desktop. Viewport: **1366×768** và **1440×900** (zoom 100%, GA-07) cho AC-09; 1920×1080 làm đối chứng. Sidebar hẹp / Modal cho case nhóm B (Q-13).
- **Test data — dự án + workflow mẫu (cấu hình là chuẩn bị, KHÔNG test — HCB:36).** Mã seed dưới đây dùng chung cho P1 và P2; writer tham chiếu đúng mã, không tự đặt mã khác:

  | Mã seed | Mô tả | Dùng cho |
  | --- | --- | --- |
  | DA-A | Dự án **đã cấu hình chuyển bước**, có bước "PO BA Tiếp nhận" với **7 chuyển bước đi ra** (AC-01) | AC-01, 02, 05, 07 |
  | DA-B | Dự án **chưa cấu hình chuyển bước** (AC-03, GA-04) | AC-03 |
  | BUOC-ANY | Một chuyển bước cấu hình từ **"Bất kỳ bước nào"** tới bước X | BR-02 |
  | BUOC-DUP | **Hai chuyển bước cùng tới một bước đích** (tên chuyển bước khác nhau) | BR-02, GA-03 |
  | BUOC-DAI | Bước có **≥ 12 chuyển bước đi ra** (kiểm cuộn trong dropdown) | BR-02 |
  | BUOC-CUOI | Bước cuối **không có chuyển bước đi ra** / mọi chuyển bước ngoài quyền (AC-06, GA-08) | AC-06 |
  | CB-SIMPLE | Chuyển bước **không** cài yêu cầu / câu hỏi (AC-05) | AC-05, AC-07, BR-04.4 |
  | CB-REQ-CL | Chuyển bước cài yêu cầu **"checklist phải xong"**; kèm tác vụ có checklist chưa xong (AC-11) | AC-11 |
  | CB-REQ-ASG | Chuyển bước cài yêu cầu **"phải có người thực hiện"**; tác vụ chưa có người (GA-05) | BR-03, BR-04.2 |
  | CB-FORM | Chuyển bước cài **câu hỏi thêm** (≥ 1 ô bắt buộc + ≥ 1 ô không bắt buộc) (AC-12) | AC-12 |
  | CB-REQ-FORM | Chuyển bước cài **cả yêu cầu và câu hỏi**; tác vụ thiếu yêu cầu (GA-05: chỉ hiện "Chưa thể", không mở form) | BR-04.2/3 |
  | CB-AUTO | Chuyển bước gắn **tự động hoá** + bước đích có quy tắc **"Tác vụ vào bước"** (Q-10) | BR-04.4 |
  | CB-QUYEN | Chuyển bước giới hạn theo **nhóm được bấm** | AC-04, BR-03, BR-04.1 |
  | CB-QUYEN (biến thể có câu hỏi thêm) | *Đồng bộ từ file case 17/12:* biến thể CB-QUYEN **kèm câu hỏi thêm** (form) để kiểm thu hồi quyền sau khi form đã mở (xin Q-07) | [CBDD_090] (Q-20) |
  | U-MULTI | *Đồng bộ từ file case 17/12:* thành viên dự án thuộc **cả nhóm được bấm N1 và nhóm không được bấm N2** của CB-QUYEN (tài khoản dựng thêm ngoài seed gốc, xin Q-07) | [CBDD_091] (Q-19) |
  | ANH-TRUOC-CR | *Đồng bộ từ file case 17/12:* **ảnh chụp bản trước CR ở 1366×768** (hoặc build cũ) để so vùng nội dung ba tab (GA-07); thiếu ảnh → theo phương án ghi ở case | [CBDD_034]–[CBDD_036] |

- **Tài khoản** (≥ 3 nhóm, Q-07): **U-ALL** (thuộc nhóm được bấm mọi chuyển bước) · **U-PART** (chỉ một số chuyển bước, không thuộc nhóm của CB-QUYEN) · **U-NONE** (thành viên không thuộc nhóm nào / chỉ xem, GA-08) · **U-ADMIN** (cấu hình / thu hồi quyền giữa chừng cho case BR-04.1, mở **hai phiên** song song). Mật khẩu / token cấp qua kênh riêng, không ghi vào plan.
- **Tác vụ seed:** mỗi chuyển bước ở trên cần ≥ 1 tác vụ mẫu đặt đúng bước xuất phát; tác vụ checklist **chưa xong** cho CB-REQ-CL; tác vụ có bình luận nhập dở cho case "không đổi nội dung đang nhập". **Không dùng cột Kanban đang thu gọn** khi kiểm "tác vụ sang cột mới" (intake X-8, trang "Thu gọn cột kanban" không có trong repo).
- **Isolation / rò rỉ quyền:** feature không chạm `multi-tenant-isolation` (không phải điều kiện đúng-sai), nên không bắt buộc case cross-tenant. Tuy vậy hard gate `security-test` bắt buộc **negative theo quyền**: U-PART / U-NONE không thấy chuyển bước ngoài quyền, và gọi chuyển bước ngoài quyền bằng đường API bị từ chối, tác vụ giữ nguyên bước. Mỗi lần chạy dùng tác vụ riêng (khôi phục về bước xuất phát sau case) để các case không lẫn trạng thái.
- **Case bảo mật:** mô tả bằng lời (vd "gọi chuyển bước không qua giao diện bằng tài khoản không có quyền"), không viết payload nguyên dạng (brief §5).
- **Automation:** repo chưa cấu hình (brief §1) → Phase 4/5 bỏ qua, chỉ **thiết kế / đánh dấu** case nên tự động hoá (Playwright cho E2E web + a11y bằng axe; kiểm quyền phía hệ thống bằng API test). Khi chạy thủ công, `reportEvidence`: chụp ảnh / ghi lại từng case pass (evidence-backed). Dữ liệu trễ (tự động hoá, lịch sử, thông báo, Kanban) → chờ có điều kiện, tránh sleep cố định (flaky-risk).

## 4. Entry / Exit criteria
- **Entry (execution):** không có FEAT `deps.qa`; tương đương: tính năng dropdown đã triển khai ở môi trường test (3 dạng mở) và **Q-07 chốt** (dự án mẫu + workflow mẫu + ≥ 3 tài khoản theo nhóm đã dựng, mục 3). Test-DESIGN không chờ.
- **Exit (sign-off):**
  - AC coverage = 100% (12 AC: AC-01…09 + AC-11…13, mỗi AC ≥ 1 test case; 5/5 BR và 3/3 CR có ≥ 1 case). Case `Chờ Q-nn` + Note "KHÔNG tính phủ" **không** tính vào coverage.
  - Blocking severity pass 100% (đặc biệt case security: ẩn theo quyền, kiểm quyền phía hệ thống, thu hồi giữa chừng), không còn defect critical mở.
  - Evidence đầy đủ cho mọi case pass.
  - Case `Chờ Q-nn` đã được BA chốt phải cập nhật Expected rồi mới chạy lại; còn Chờ thì ghi rõ khi sign-off.

## 5. Rủi ro / lane
- **Lane:** **high-risk** (RISK_LANES § QA). Hồng đã quyết 17/12: shift-left Phase 2–3, giữ hard gate theo intake, **duyệt hết GA-01…GA-11** (case dựa GA ghi `GA-nn` ở cột Trace sau BR/AC, Expected viết như kết quả khẳng định).
- **Hard gates chạm:** **security-test** (CR đổi cách thể hiện quyền: nút mờ → ẩn hẳn; ép kiểm quyền phía hệ thống tại thời điểm chọn). Không chạm: auth đăng nhập, payment, data-integrity, cross-service-e2e (chờ Q-10), multi-tenant-isolation.
- **Cờ khác:** `regression-scope` (đụng luồng chuyển bước chính, dùng chung với kéo thả), `flaky-risk` (tự động hoá chạy theo chuyển bước, thu hồi quyền / đổi bước đồng thời, timing đóng dropdown / focus).
- **Rủi ro test:**
  - Tài liệu **Draft**, thiếu AC-10, hai câu cụt (HCB:60, HCB:136), wireframe + User Flow không đọc được → kiểm UI chỉ theo chữ (Q-01, Q-04, Q-13).
  - Viết sai chiều AC-04 / AC-11 (quyền → ẩn; yêu cầu → vẫn hiện).
  - Q-02 (chữ thông báo thành công), Q-03 (báo thu hồi quyền + làm mới danh sách), Q-10 (tự động hoá) chặn cục bộ → `Chờ`, không `Chờ` hàng loạt (không có Q chặn toàn cục).
  - Q-07 (dữ liệu test) cần chốt trước khi chạy.
  - Trang "Thu gọn cột kanban" chưa rà được (intake X-8).

## 6. Chia part cho writer
> **Cập nhật 17/12 (đồng bộ metadata sau Phase 3/8):** Phase 3 đã xong và gộp vào **file chính `wiki/qa/test-cases/HRM-CHUYEN-BUOC-DROPDOWN.md`** (đánh số lại liên tục): **91 case = 76 nhóm A `[CBDD_001]`–`[CBDD_076]` + 15 nhóm B `[CBDD_077]`–`[CBDD_091]`**; case `Chờ Q-nn` = **19** (5 A + 14 B); Q-01…Q-17 + Q-18…Q-21 bổ sung Phase 3. Part cũ giữ ở `wiki/qa/test-cases/_parts-HRM-CHUYEN-BUOC-DROPDOWN/` (P1 dải part 001–040 = 37 A + 3 B; P2 dải part 071–118 = 37 A + 11 B), bảng ID cũ → mới ở `_parts-HRM-CHUYEN-BUOC-DROPDOWN/ID-MAP.md`. Bảng dưới là **kế hoạch ban đầu** (dải ID 001–070 / 071–140 và ước lượng chỉ còn giá trị lịch sử).

**Kết luận: 2 part** (tổng ước ≈ 92 case, trần ~55 case/part). Mã case liên tục xuyên part: `[CBDD_nnn]`; mỗi part có dải ID riêng để 2 writer chạy song song không trùng ID. Đánh số **liên tục từ đầu dải**, không cần lấp đầy dải (phần dư là dự phòng).

| Part | Phạm vi BR / AC / vế | Nhóm B thuộc part | Dải ID | Ước | GA / Q liên quan |
| --- | --- | --- | --- | --- | --- |
| **P1 — Hiển thị, danh sách, quyền, ba dạng mở** | **BR-01 + AC-01** (một hàng, nút có viền: biểu tượng + tên + ▾, 4 phần tử cùng hàng, không còn nút cũ, 7 chuyển bước) · **BR-02 + AC-02, AC-03, AC-06** (thứ tự, không có bước hiện tại, "Bất kỳ bước nào", trùng đích, chưa cấu hình, cuộn trong dropdown, mở đè không đẩy nội dung, làm nổi dòng, rỗng) · **BR-03 + AC-04** (ẩn theo nhóm ≥ 2 vai, chuyển bước thiếu yêu cầu vẫn hiện, kiểm quyền phía hệ thống bằng API không qua UI) · **AC-07** (ba dạng mở: dropdown hiện + mở + chọn chuyển ngay + không đổi dạng / tab) · **AC-09** (laptop 1366×768, 1440×900 × 3 dạng) | Q-13: tên bước / mã dài / Sidebar hẹp, dropdown trong Modal bị cắt (≈ 3 case `Chờ Q-13`) | **CBDD_001 – CBDD_070** | **≈ 44** (40-48): A ≈ 41 · B ≈ 3 | GA-01 (AC-03), GA-02 (màu/biểu tượng nhất quán), GA-03 (trùng đích), GA-04 (chưa cấu hình), GA-07 (viewport), GA-08 (AC-06 / Q-14). Q-01, Q-04, Q-05, Q-06, Q-12, Q-13, Q-14, Q-07 |
| **P2 — Thực hiện chuyển bước, bàn phím / a11y, kéo thả, chéo H2** | **BR-04 + AC-05, AC-11, AC-12** (chuyển ngay, hộp "Chưa thể" + mục thiếu, thiếu yêu cầu **và** có câu hỏi → chỉ "Chưa thể", form: Hủy / thiếu ô bắt buộc / đủ, thu hồi quyền giữa chừng BR-04.1, lịch sử đủ 4 trường, tự động hoá + "Tác vụ vào bước", thông báo kết quả, Kanban cột mới, dropdown đổi tên + loại bước, không đổi tab / nội dung đang nhập, đóng 3 cách) · **BR-05 + AC-08** (Tab / Enter / Space / ↑↓ / Esc, focus quay về, tên đọc "Chuyển bước, bước hiện tại: <tên bước>", axe) · **AC-13** (3 tình huống kéo thả = dropdown) · **chéo H2** (X-2 nhập dở + chuyển bước + đổi dạng theo hai thứ tự; X-3 chuyển bước rồi tải lại vẫn đúng dạng mở) | Q-11: stale / chọn hai lần (≈ 4) · Q-16: mở rộng bàn phím (≈ 3) · Q-15: đối chứng kéo thả vào cột không được phép (≈ 2) | **CBDD_071 – CBDD_140** | **≈ 48** (44-52): A ≈ 36 · B ≈ 9 · Chờ trong nhóm A ≈ 6 (Q-02 / 03 / 10) | GA-05 (yêu cầu + form), GA-06 (lịch sử), GA-09 (kéo thả đối chứng), GA-10 (a11y), GA-11 (Kanban Modal / full). Q-02, Q-03, Q-08, Q-09, Q-10, Q-11, Q-15, Q-16, Q-17, Q-07 |

- **Tổng ước ≈ 92 case** (nhóm A ≈ 77, nhóm B ≈ 12; khoảng 85-105 theo intake). Case `Chờ Q-nn` ≈ 16 (P1 ≈ 3, P2 ≈ 13: Q-02 ~2, Q-03 ~2, Q-10 ~2, Q-11 ~4, Q-16 ~3) — tất cả ghi Note "KHÔNG tính phủ".
- **Thực tế (đồng bộ từ file case 17/12): 91 case** (A 76, B 15), **`Chờ Q-nn` = 19** (đều ghi "KHÔNG tính phủ"; [CBDD_089] axe không Chờ nhưng cũng không tính phủ). Phân theo Q: Q-02 → [CBDD_039]; Q-03 → [CBDD_052] (một phần), [CBDD_053]; Q-10 → [CBDD_050], [CBDD_051]; Q-13 → [CBDD_077]–[CBDD_079]; Q-11 → [CBDD_080]–[CBDD_083]; Q-16 → [CBDD_084]–[CBDD_086]; Q-15 → [CBDD_087], [CBDD_088]; Q-20 → [CBDD_090]; Q-19 → [CBDD_091]. Vế "kéo vào cột không được phép → giữ nguyên bước" (GA-09) nay là nhóm A [CBDD_075], [CBDD_076] (thêm sau review).
- **Q bổ sung Phase 3 (Q-18…Q-21), cả 4 không chặn:** Q-18 phản hồi từ chối khi gọi thẳng hệ thống → [CBDD_028], [CBDD_029] (chỉ kiểm giữ nguyên bước) · Q-19 người thuộc nhiều nhóm → [CBDD_091] (nhóm B, chưa có case A) · Q-20 thu hồi quyền sau khi form đã mở → [CBDD_090] (nhóm B) · Q-21 nút đóng hộp "Chưa thể" / form → [CBDD_054], [CBDD_055], [CBDD_056], [CBDD_059]. Q **chặn cục bộ** vẫn là Q-02, Q-03, Q-10; không có Q chặn toàn cục.
- **Ranh giới 2 part (để không trùng / không hụt):**
  - "Quyền phía hệ thống": phần gọi tắt UI (BR-03) → **P1**; phần thu hồi quyền giữa chừng sau khi mở dropdown (BR-04.1, Q-03) → **P2**.
  - "Chuyển bước thiếu yêu cầu **vẫn hiện** trong danh sách" (BR-03 / HCB:69) → **P1** (chỉ kiểm có mặt trong list); "báo thiếu khi chọn" (hộp "Chưa thể") → **P2** (AC-11).
  - AC-07 ở P1 chỉ dùng chuyển bước CB-SIMPLE (chuyển ngay); "không đổi nội dung đang nhập" (HCB:81) → **P2**.
  - Hai điểm "dropdown đổi tên bước + loại bước mới → biểu tượng / màu mới" (BR-01 / BR-04) → **P2** (sau khi chuyển thành công).
  - AC-13 chỉ **đối chứng**; không viết case thao tác kéo thả riêng (Out of scope HCB:35).
- **Dữ liệu seed dùng chung:** toàn bộ bảng mã seed mục 3 (DA-A, DA-B, BUOC-*, CB-*, U-*), một workspace/dự án chuẩn bị chung. P1 chủ yếu dùng DA-A / DA-B / BUOC-ANY / BUOC-DUP / BUOC-DAI / BUOC-CUOI / CB-QUYEN / CB-REQ-ASG + U-ALL / U-PART / U-NONE; P2 chủ yếu dùng CB-SIMPLE / CB-REQ-CL / CB-REQ-ASG / CB-FORM / CB-REQ-FORM / CB-AUTO / CB-QUYEN + U-ALL / U-ADMIN (hai phiên). Mỗi case ghi rõ mã seed trong Preconditions.
- **Quy tắc cho cả 2 writer:** Trace ghi BR (và AC nếu có) + `GA-nn` nếu dựa GA, cột Error Code để trống, Expected đánh số theo bước, nguồn `HCB:<dòng>` (cross H2 thêm `HMT:<dòng>`), không độn case (mỗi case một lý do: vai / dạng mở / loại chuyển bước / phím khác nhau), không đụng danh sách cấm brief §5.

## 7. Liên kết
- Test cases: `wiki/qa/test-cases/HRM-CHUYEN-BUOC-DROPDOWN.md` (Phase 3 gộp P1 + P2; `[CBDD_001]`–`[CBDD_091]`; part cũ + `ID-MAP.md` ở `wiki/qa/test-cases/_parts-HRM-CHUYEN-BUOC-DROPDOWN/`)
- Review: `wiki/qa/reviews/REVIEW-HRM-CHUYEN-BUOC-DROPDOWN.md` (91.33/100, pass)
- Test runs: `wiki/qa/test-runs/HRM-CHUYEN-BUOC-DROPDOWN_*.md` (chưa có — Phase 5 bỏ qua)
- Intake: `wiki/qa/intake/INTAKE-HRM-CHUYEN-BUOC-DROPDOWN.md`
- Brief run: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`
- Nguồn: `tailieu/outline-2026-12-17/[HRM][Dự án][CR]_Chuyển bước tác vụ bằng dropdown.md` · liên quan chéo `[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md` (HMT)
- FEAT: không có (không tick §4.4)

## Lịch sử
- 17/12/2026 đồng bộ metadata sau Phase 3/8 (status → Approved; mục 6 trỏ file case chính 91 case + part cũ/ID-MAP; Chờ thực tế 19; Q-18…Q-21; seed bổ sung U-MULTI, biến thể CB-QUYEN có câu hỏi thêm, ảnh bản trước CR). Không đổi phạm vi / chiến lược.
