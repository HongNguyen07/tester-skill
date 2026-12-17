---
id: TP-NR-CHUC-VU-PHAN-QUYEN
feature: NR-CHUC-VU-PHAN-QUYEN   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-17
status: Approved (design xong, review 94 pass 17/12)          # Draft | Ready | Executing | Signed-off
lane: high-risk
caseCode: CVPQ
sourcePrefix: ZCV:
---

# TP-NR-CHUC-VU-PHAN-QUYEN: Test Plan — Bổ sung hiển thị chức vụ khi phân quyền và phân công nhân sự (Zalo Chat)

> Test plan cho feature Z10. Nguồn AC/BR = `wiki/qa/intake/INTAKE-NR-CHUC-VU-PHAN-QUYEN.md` §3 (bảng ánh xạ mã ↔ dòng nguồn) + tài liệu gốc `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung hiển thị chức vụ khi phân quyền và phân công nhân sự.md` (53 dòng, updatedAt 2026-12-16, Approved; trích nguồn `ZCV:<dòng>`).
> Brief chung: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (quy ước §4, danh sách cấm §5, quyết định Hồng §7).
> Test-DESIGN chạy shift-left (Hồng chốt 17/12): case phụ thuộc Q chặn viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". Hồng đã duyệt toàn bộ GA-01…GA-11 của intake → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định.

## 1. Scope

- **FEAT:** Không có FEAT spine — `NR-CHUC-VU-PHAN-QUYEN (Z10)` — hiển thị **chức vụ ngay dưới tên nhân viên** tại 3 khu vực Zalo Chat (popup Phân quyền nhân sự; màn gán nhân sự trong hội thoại; tab Phân công hội thoại hàng loạt), lấy theo ID nhân viên từ Gopany (HRM) và cập nhật real time khi đổi chức vụ (`ZCV:21`, `ZCV:33`, `ZCV:37-38`).
- **In scope (QA black-box)** — test depth: Happy / Edge / Error phủ đủ AC-01…AC-04 + exploratory + a11y (nhẹ) + regression + perf-smoke (nhẹ); automation bỏ qua (chưa cấu hình):
  - Hiển thị chức vụ dưới tên tại 3 khu vực (BR-01…BR-04; AC-01, AC-02, AC-03), gồm cả danh sách đã chọn / có thể chọn, khu vực người đang phụ trách, mục có badge số hội thoại.
  - Lấy chức vụ theo ID nhân viên + áp dụng cho nhân sự đã phân quyền/phân công từ trước (BR-05, BR-06).
  - Cập nhật real time khi đổi chức vụ ở Gopany, E2E HRM → Zalo Chat (BR-07, AC-04).
  - Biên / lỗi: chức vụ trống (Q-01), chức vụ dài (Q-02), nhiều chức vụ (Q-03), nhân sự nghỉ việc (Q-06), lỗi lấy chức vụ (Q-10), quyền xem (Q-11).
  - Regression 3 màn đã ship: popup phân quyền (G002), panel Assign (G003 UC-07), tab Phân công hàng loạt (G034) — chọn/tick/lưu/tìm theo tên không vỡ khi thêm dòng chức vụ.
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `ZCV:25-27`, không viết case):** tạo/sửa chức vụ từ Zalo Chat; hiển thị đơn vị trực thuộc / kiêm nhiệm; tìm kiếm, lọc, sắp xếp nhân sự theo chức vụ / phòng ban / trạng thái / loại nhân sự (case chỉ kiểm "ô tìm theo tên vẫn chạy", không kiểm tìm theo chức vụ).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-04 mỗi AC ≥ 1 case; BR-01, BR-05, BR-06 không có AC riêng → nhóm A, Trace ghi BR |
| System / E2E | ✅ | `cross-service-e2e` (hard gate): đổi chức vụ ở Gopany HRM → thấy ở 3 khu vực Zalo Chat (AC-04); system: đã chọn ↔ có thể chọn, đang phụ trách ↔ chưa gán, đổi chức vụ giữa chừng |
| Regression | ✅ | `regression-scope`: G002 popup, G003 panel Assign, G034 tab hàng loạt. Chạy tay (automation chưa cấu hình) |
| Exploratory | ✅ | `flaky-risk` + high-risk: đổi chức vụ khi popup đang dở thao tác, nhiều phiên, đổi liên tiếp, mất/nối lại kết nối — ghi charter ngắn, không phải case chi tiết |
| Accessibility (a11y) | ✅ (nhẹ) | Chỉ dòng chức vụ: thứ tự đọc tên → chức vụ, độ tương phản, cắt chữ. Không làm bộ a11y đầy đủ; tối đa ~2 case nhóm B |
| Perf-smoke | ✅ (nhẹ) | Danh sách nhân sự dài (200+ người) mở popup / panel / tab không lag khi thêm dòng chức vụ; độ trễ real time ≤ 5 giây (GA-07). Smoke, không thay perf test chuyên sâu; tối đa ~2 case nhóm B |
| Security-test | ☐ | Intake: không bật (không đổi quyền/auth/tenant). Theo dõi **Q-11**: nếu BA trả lời chức vụ giới hạn theo quyền → bật flag, nâng hard gate và bổ sung case (mô tả bằng lời, không payload) |

## 3. Môi trường + dữ liệu

- **Env:** môi trường `*.gopany.test` có cả **Gopany HRM (module Nhân sự)** và **CRM Zalo Chat** (không có `.project-config.yml` → không có danh sách env cấu hình; tên env cụ thể chốt lúc thực thi). Env chạy chính: staging/test dùng chung `*.gopany.test`; local không áp dụng (E2E cần 2 hệ).
- **Điều kiện hệ thống:** 1 workspace, ≥ 1 tài khoản Zalo đã liên kết (TK-A), ≥ 2 phiên đồng thời (2 trình duyệt / 2 người dùng) cho real time, kết nối socket hoạt động.
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua. Bước E2E/a11y được thiết kế để sau này chuyển Playwright (`qa-e2e-playwright` chỉ để thiết kế bước); không dùng REST-assured/Karate. Evidence: ảnh chụp màn hình từng khu vực ở bước kiểm Expected.
- **Test data — bộ seed dùng chung (đặt tên để mọi part tham chiếu giống nhau):**

| Mã | Dữ liệu | Dùng cho |
| --- | --- | --- |
| S-WS | Workspace test + TK-A (tài khoản Zalo đã liên kết), Admin có quyền mở popup/gán/phân công | Mọi case; dùng tài khoản **Admin** để tránh phụ thuộc điều kiện quyền assign của CR-005 (`CR005 (2):37`) |
| S-HR | Tài khoản có quyền đổi chức vụ trên Gopany HRM (Q-12: ai/ở màn nào — chốt cùng Dev; nếu chưa rõ thì ghi bước "đổi chức vụ ở màn Nhân sự" theo UI hiện hành) | AC-04, E2E |
| NV-01 | "Nguyễn Văn An", chức vụ **"Chuyên viên kinh doanh"**, **đã phân quyền** TK-A và **đang phụ trách** CV-01 (có từ trước khi bật tính năng) | AC-01 đã chọn, AC-02 khu vực đang phụ trách, BR-06 |
| NV-02 | "Nguyễn Văn An" (**trùng tên NV-01, khác ID**), chức vụ **"Trưởng phòng Kinh doanh"**, chưa phân quyền, đủ điều kiện gán | BR-05 (trùng tên khác ID → nhận diện bằng chức vụ), AC-01 có thể chọn |
| NV-03 | "Trần Thị Bình", chức vụ **"Kế toán"**, đã phân quyền TK-A, đang phụ trách CV-02 | AC-01/02/03 |
| NV-04 | "Lê Văn Cường", **không có chức vụ** (trống) | Q-01 (case `Chờ Q-01`) |
| NV-05 | "Phạm Thị Dung", chức vụ **rất dài** (~100 ký tự, có dấu tiếng Việt) | Q-02 / GA-03 (chỉ kiểm không vỡ layout, không đẩy mất checkbox/badge) |
| NV-06 | Nhân viên đã **nghỉ việc / ngừng hoạt động** nhưng còn trong danh sách đã phân quyền/phân công. *Đồng bộ từ file case 17/12:* tên **"Đỗ Văn Giang"**, chức vụ cuối **"Nhân viên kho"** | Q-06 / GA-06 |
| NV-07 | Nhân viên **đủ điều kiện gán nhưng chưa phụ trách hội thoại nào**, chức vụ ngắn (vd "CEO"). *Đồng bộ từ file case 17/12:* tên **"Võ Minh Quân"**, chức vụ **"CEO"** (dòng tóm tắt tab hàng loạt so khớp "Sẽ thêm Võ Minh Quân vào n hội thoại", khuôn G034:66) | AC-02/AC-03 danh sách có thể chọn; chức vụ ngắn |
| NV-08 | Nhân viên có **nhiều chức vụ / kiêm nhiệm** (nếu Gopany cho tạo). *Đồng bộ từ file case 17/12:* tên **"Bùi Thị Hà"**, chính **"Trưởng phòng Hành chính"**, kiêm nhiệm **"Thư ký Ban giám đốc"** | Q-03 / GA-04 (chỉ hiện một chức vụ chính) |
| NV-LIST | Danh sách ≥ 200 nhân viên (có thể dựng bằng nhân bản/import ở staging) | perf-smoke, cuộn danh sách dài |
| NV-USER | Tài khoản người dùng **không có quyền module Nhân sự** nhưng mở được màn gán/phân công | Q-11 / GA-09 |
| CV-01 / CV-02 / CV-03 | CV-01: NV-01 phụ trách; CV-02: NV-03 phụ trách; CV-03: chưa gán ai (chọn cả 3 ở tab hàng loạt để ra trạng thái ☑ ▣ ☐) | AC-02, AC-03 |

- **Đồng bộ từ file case 17/12 (cụ thể hoá vận hành, không đổi seed):** tên NV-06 / NV-07 / NV-08 là tên giả do file case đặt bổ sung (sau review SF-1) — nếu env dựng với tên khác thì ghi tên thật vào Data của lần chạy · mở 3 khu vực real time ở **3 cửa sổ riêng Z1 / Z2 / Z3** + cửa sổ Gopany HRM **H**, xếp cạnh nhau, không để cửa sổ quan sát ở tab nền (giả định Q-15) · [CVPQ_023] tự gán NV-07 vào CV-03 và tự khôi phục; CV-03 phải chưa gán khi chạy [CVPQ_010], [CVPQ_034], [CVPQ_035].
- **Dữ liệu "trước khi triển khai" (BR-06):** tính năng chỉ thêm hiển thị, không đổi dữ liệu phân quyền/phân công → dùng các phân quyền/phân công **đã tồn tại sẵn** trên env (tạo trước khi build có chức vụ được deploy, hoặc bản ghi cũ nhất có sẵn); ghi rõ trong Precondition của case. Nếu env đã deploy sẵn mà không còn dữ liệu cũ → ghi chú giới hạn, không giả lập bằng cách khác.
- **Tenant/workspace:** không bật `multi-tenant-isolation` (intake). Dữ liệu chỉ trong 1 workspace; chỉ có 1 case nhóm B nhẹ "không hiện chức vụ của người ngoài workspace" (GA-09). Không dùng dữ liệu production thật.
- **Đổi chức vụ trong khi test:** sau mỗi case có đổi chức vụ ở HRM phải **khôi phục** giá trị ban đầu của NV tương ứng (ghi vào Postcondition) để không làm lệch các case sau; case real time dùng NV riêng (NV-03 hoặc NV-07) nếu có thể.
- **Case bảo mật** (chỉ nếu Q-11 bật): mô tả bằng lời, không viết payload nguyên dạng (brief §5).

## 4. Entry / Exit criteria

- **Entry (execution):** (không có FEAT → không có `deps.qa`)
  - Tính năng hiển thị chức vụ đã deploy lên env `*.gopany.test`, cả Gopany HRM và Zalo Chat chạy cùng env.
  - Bộ seed §3 đã dựng; có ≥ 2 phiên/trình duyệt; có tài khoản đổi chức vụ ở HRM (S-HR).
  - Real time (socket) hoạt động trên env.
  - Test-DESIGN (case) shift-left, không chờ điều kiện trên.
- **Exit (sign-off):**
  - AC coverage = 100%: AC-01…AC-04 và BR-01…BR-07 mỗi mục ≥ 1 case (case `Chờ Q-nn` KHÔNG tính phủ; liệt kê riêng, chốt khi Q được trả lời).
  - Blocking severity pass = 100%; open critical defects = 0.
  - Evidence đầy đủ cho mọi case pass (ảnh chụp khu vực hiển thị chức vụ).
  - Hard gate `cross-service-e2e`: AC-04 E2E (HRM → 3 khu vực Zalo Chat) pass, không bỏ qua.
  - Q chặn cục bộ (Q-01, Q-04, Q-10; + Q-13, Q-14 bổ sung Phase 3 17/12) còn mở → case liên quan ở trạng thái Chờ, ghi vào báo cáo sign-off là phần chưa phủ.
- *(Lưu ý: repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

## 5. Rủi ro / lane

- **Lane:** high-risk (theo luật "có ≥ 1 hard gate"; theo số flag chỉ là normal — Hồng đã chốt giữ high-risk, shift-left Phase 2–3).
- **Hard gate chạm:** `cross-service-e2e` — chức vụ nằm ở Gopany, Zalo Chat lấy theo ID nhân viên (`ZCV:37`); AC-04 yêu cầu đổi ở HRM rồi thấy ngay ở Zalo Chat (`ZCV:38`, `ZCV:47`) → bắt buộc có E2E hai hệ.
- **Flag khác:** `regression-scope` (3 màn đã ship: G002, G003, G034); `flaky-risk` (real time/socket, 3 màn mở cùng lúc, đổi liên tiếp).
- **Không chạm:** `data-integrity` (chỉ hiển thị), `multi-tenant-isolation`, `auth/payment`; `security-test` theo dõi theo Q-11.
- **Rủi ro chính và cách xử lý trong plan:**

| Rủi ro | Xử lý |
| --- | --- |
| Lệch mô tả UI giữa tài liệu mới và spec cũ (popup "đã chọn / có thể chọn" vs G002 1 danh sách + 3 tab; "khu vực người đang phụ trách" không có ở G003) — **Q-04, chặn cục bộ** | Bước thao tác viết "theo UI hiện hành"; Expected "chức vụ dưới tên" viết theo chữ AC (GA-02); phần phụ thuộc cấu trúc ghi `Chờ Q-04` |
| Chức vụ trống (Q-01) và lỗi lấy chức vụ (Q-10) chưa có Expected | Viết đủ bước/dữ liệu, Expected `Chờ Q-01` / `Chờ Q-10`, Note "KHÔNG tính phủ" |
| Real time không đo được nếu không có ngưỡng | Ngưỡng ≤ 5 giây ở mọi phiên (GA-07, đã duyệt; đề xuất QA, chờ BA xác nhận) |
| Real time đè lên thao tác chưa lưu | GA-08: chỉ đổi chữ chức vụ, giữ tick/ô tìm/hội thoại đã chọn/scroll/focus |
| Case hiện có bị ảnh hưởng (G034 PCHL, CR-005): so khớp text cả khối hàng nhân sự có thể lệch | Chỉ ghi "Ảnh hưởng chéo" báo Hồng (intake §9.3); **không sửa** case cũ |
| Chưa có case nào của popup Phân quyền nhân sự trong repo | CVPQ tự dựng bước mở popup (icon phân quyền tại dòng tài khoản, tab Liên kết tài khoản — G002:49-61) |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/NR-CHUC-VU-PHAN-QUYEN.md` (Phase 3 gộp P1 + P2; `[CVPQ_001]`–`[CVPQ_052]`; part cũ `NR-CHUC-VU-PHAN-QUYEN-P1.md`, `-P2.md` + `ID-MAP.md` ở `wiki/qa/test-cases/_parts-NR-CHUC-VU-PHAN-QUYEN/`)
- Review: `wiki/qa/reviews/REVIEW-NR-CHUC-VU-PHAN-QUYEN.md` (94/100, pass)
- Test runs: `wiki/qa/test-runs/NR-CHUC-VU-PHAN-QUYEN_*.md`
- Intake: `wiki/qa/intake/INTAKE-NR-CHUC-VU-PHAN-QUYEN.md` (bảng ánh xạ mã §3, Q-01…Q-12 §7, GA-01…GA-11 §8, ảnh hưởng chéo §9)
- FEAT: không có (brief §1) — không tick §4.4

## 7. Chia part cho writer

> **Cập nhật 17/12 (đồng bộ metadata sau Phase 3/8):** Phase 3 xong, gộp vào **file chính `wiki/qa/test-cases/NR-CHUC-VU-PHAN-QUYEN.md`** (đánh số lại liên tục): **52 case = 36 nhóm A `[CVPQ_001]`–`[CVPQ_036]` + 16 nhóm B `[CVPQ_037]`–`[CVPQ_052]`**. Case `Chờ Q-nn` thực tế = **7** (A 5: [CVPQ_004] Q-04, [CVPQ_010] Q-14/Q-04 một phần, [CVPQ_015] Q-13, [CVPQ_021] Q-01, [CVPQ_032] Q-01; B 2: [CVPQ_042] Q-10, [CVPQ_045] Q-07). Q bổ sung Phase 3: **Q-13** ([CVPQ_015], chặn cục bộ), **Q-14** ([CVPQ_010], chặn cục bộ), **Q-15** ([CVPQ_024], không chặn; giả định 3 cửa sổ riêng) → tổng 15 Q, 5 chặn cục bộ (Q-01, Q-04, Q-10, Q-13, Q-14), 0 chặn toàn cục (mục 4 / 5 phía trên chỉ nêu Q-01, Q-04, Q-10 — bổ sung Q-13, Q-14). Part cũ ở `wiki/qa/test-cases/_parts-NR-CHUC-VU-PHAN-QUYEN/` (P1 dải part `CVPQ_001`–`CVPQ_028` = 23 A + 5 B; P2 dải part `CVPQ_041`–`CVPQ_064` = 13 A + 11 B), bảng ID cũ → mới ở `_parts-NR-CHUC-VU-PHAN-QUYEN/ID-MAP.md`. Bảng dưới là **kế hoạch ban đầu** (dải 001–040 / 041–080, ước ~53) — chỉ còn giá trị lịch sử.

Tổng ước **~53 case** (khoảng 46–60 theo intake §10). Plan chia **2 part** để mỗi part dưới trần ~55 và tách theo bản chất: P1 = hiển thị tĩnh (AC-01…AC-03 + BR-05/06 + biên hiển thị), P2 = động/real time + lỗi/quyền + regression + a11y/perf. Nếu orchestrator muốn 1 writer duy nhất thì gộp P1+P2 vẫn ≈ 53 < 55, nhưng khuyến nghị 2 part vì phạm vi high-risk và nhiều case Chờ/GA cần rà kỹ. Ký hiệu: **A** = nhóm A (requirement), **B** = nhóm B (QA bổ sung).

| Part | Phạm vi BR / AC / vế | Nhóm B | Dải ID dành riêng | Số ước | Seed dùng chung | GA / Q liên quan |
| --- | --- | --- | --- | --- | --- | --- |
| **P1** — Hiển thị chức vụ tại 3 khu vực | BR-01 (bố cục tên → chức vụ) · BR-02/AC-01 (popup: đã chọn + có thể chọn) · BR-03/AC-02 (màn gán: danh sách chọn + khu vực đang phụ trách) · BR-04/AC-03 (tab hàng loạt: Nhân sự, mục có badge) · BR-05 (theo ID, trùng tên khác ID) · BR-06 (đã phân quyền/phân công từ trước) | Có: chức vụ dài (GA-03), nhân sự nghỉ việc (GA-06), badge không che/đẩy dòng chức vụ (GA-10) | `CVPQ_001`–`CVPQ_040` (dùng liên tục từ 001, không nhảy cóc) | ~31 | S-WS, NV-01…NV-08, CV-01…CV-03 | GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-10 · **Q-01** (Chờ), **Q-04** (Chờ một phần), Q-02, Q-03, Q-05, Q-06, Q-09 |
| **P2** — Real time, lỗi/quyền, regression, a11y/perf | BR-07/AC-04 (real time: từng khu vực, cả 3 khu vực mở cùng lúc, mọi phiên, đổi liên tiếp, thao tác dở, E2E HRM → Zalo Chat) · lỗi lấy chức vụ · quyền xem/ngoài workspace · regression G002/G003/G034 · a11y nhẹ · perf-smoke nhẹ · exploratory charter | Có: ngưỡng ≤ 5 giây (GA-07), giữ trạng thái thao tác (GA-08), quyền xem + ngoài workspace (GA-09), lỗi lấy chức vụ (GA-11), a11y, perf | `CVPQ_041`–`CVPQ_080` (dùng liên tục từ 041) | ~22 | S-WS, S-HR, NV-03, NV-07, NV-USER, NV-LIST, CV-01…CV-03, 2 phiên trình duyệt | GA-07, GA-08, GA-09, GA-11 · **Q-10** (Chờ), Q-07, Q-08, Q-11, Q-12 |

**Phân bổ chi tiết ước lượng (để writer bám, không phải danh sách case):**

- **P1 (~31):** popup AC-01 ~8 · màn gán AC-02 ~8 · tab hàng loạt AC-03 ~7 (3 trạng thái ☑ ▣ ☐, badge — GA-10) · BR-05/06 ~4 (trùng tên khác ID, đã phân quyền/phân công từ trước, tra theo ID) · biên hiển thị ~4 (chức vụ trống `Chờ Q-01`, dài, nhiều chức vụ, nghỉ việc). BR-01 được phủ ở mọi khu vực, không tách case riêng nếu đã assert "ngay dưới tên" trong case của khu vực.
- **P2 (~22):** real time ~9 (AC-04 E2E ba khu vực cùng mở; từng khu vực riêng nếu cần; phiên thứ hai; đổi liên tiếp → giá trị cuối; có thao tác dở GA-08; tải lại ra chức vụ hiện tại; không cần mở lại popup) · lỗi/quyền ~4 (lỗi lấy chức vụ `Chờ Q-10`, GA-11 nếu đã duyệt; người dùng không quyền Nhân sự GA-09; không hiện người ngoài workspace; mất rồi nối lại kết nối) · regression ~5 (popup: tick/lưu/tìm theo tên; panel Assign: chọn/lưu/tìm; tab hàng loạt: tìm nhân sự/chọn/lưu — không vỡ) · a11y ~2 · perf-smoke ~2.

**Lưu ý khi giao writer:**

1. **Trace:** dùng đúng mã intake (BR-01…BR-07, AC-01…AC-04); BR-01, BR-05, BR-06 không có AC riêng → nhóm A, Trace ghi BR; thêm `GA-nn` sau BR/AC. Trích nguồn `ZCV:<dòng>`.
2. **Chặn cục bộ, không chặn toàn cục:** chỉ Q-01, Q-04, Q-10 (+ Q-13, Q-14 bổ sung Phase 3; Q-15 không chặn) → `Chờ Q-nn` cho đúng phần phụ thuộc; **không** đánh Chờ hàng loạt (không có Q chặn toàn cục). Các Q khác viết theo GA như kết quả khẳng định.
3. **Q-04:** bước mở popup/màn gán viết "theo UI hiện hành" (không bám 3 tab lọc của G002 cho tới khi BA trả lời); Expected chức vụ vẫn theo chữ AC.
4. **GA-10:** cột trái "người đang phụ trách dưới hội thoại" của tab hàng loạt **giữ nguyên như G034**, không assert có chức vụ (AC-03 chỉ nói danh sách Nhân sự).
5. **Real time (P2):** mọi case real time ghi rõ thời gian quan sát (≤ 5 giây) và phiên quan sát; khôi phục chức vụ sau khi đổi (Postcondition).
6. **Không viết case cho OOS** (`ZCV:25-27`): không kiểm tìm/lọc theo chức vụ, không kiểm đơn vị/kiêm nhiệm hiển thị.
7. **Không độn case**: mỗi case một lý do riêng; a11y và perf mỗi loại tối đa ~2 case nhóm B.
8. **Nhóm B** chỉ cho phần ngưỡng/layout/lỗi/quyền nêu ở bảng; hiển thị đúng chữ AC là nhóm A.
9. **Danh sách cấm brief §5** vẫn áp dụng (không nạp `qa-testcase-mobile`; không đọc file cấm).

## Lịch sử
- 17/12/2026 đồng bộ metadata sau Phase 3/8 (status → Approved; mục 7 trỏ file case chính 52 case + part cũ/ID-MAP; Chờ thực tế 7; Q-13…Q-15; tên NV-06/07/08 đồng bộ từ file case). Không đổi phạm vi / chiến lược.
