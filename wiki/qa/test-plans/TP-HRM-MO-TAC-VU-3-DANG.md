---
id: TP-HRM-MO-TAC-VU-3-DANG
feature: HRM-MO-TAC-VU-3-DANG   # không có FEAT spine (brief OUTLINE-1712 §1)
createdBy: QA
createdAt: 2026-12-17
status: Approved (design xong, review 88.67 pass 17/12)          # Draft | Ready | Executing | Signed-off
caseCode: MTVD
lane: normal
---

# TP-HRM-MO-TAC-VU-3-DANG: Test Plan — [HRM][Dự án][CR] Mở tác vụ theo 3 dạng hiển thị (CR-QLCV-03)

> Test plan cho feature `HRM-MO-TAC-VU-3-DANG`. Không có FEAT spine → nguồn AC/US = tài liệu Outline (không tick FEAT §4.4).
> **Quy ước trích dẫn:** `HMT:<dòng>` = `tailieu/outline-2026-12-17/[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md` (128 dòng nội dung; Status **Draft**). `HCB:<dòng>` = file H1 `[HRM][Dự án][CR]_Chuyển bước tác vụ bằng dropdown.md`.
> **Nguồn truy vết:** `wiki/qa/intake/INTAKE-HRM-MO-TAC-VU-3-DANG.md` (BR-01a…BR-04c, AC-01…AC-09, Q-01…Q-11, GA-01…GA-06). Hồng đã **duyệt hết GA** và chọn **shift-left Phase 2–3** (brief §7).
> Test-DESIGN bắt đầu ngay (shift-left); execution chờ build theo mục 4.

## 1. Scope
- **In scope (QA black-box):** acceptance theo 9 AC; system (flow stateful trên FE: mở → đổi dạng → đóng → mở lại → tải lại); regression mở/đóng chi tiết tác vụ ở cả 3 dạng; exploratory (flaky-risk); a11y mức nhẹ (**tối đa 2 case nhóm B**, quyết định H2 của Hồng 17/12). Chỉ kiểm hành vi nhìn thấy trên trình duyệt (Sidebar / Modal / Toàn màn hình, menu "Mở tác vụ dạng", ghi nhớ lựa chọn, giữ ngữ cảnh).
  - **Phạm vi chức năng (HMT:25-27):** menu chọn dạng mở (3 lựa chọn); chuyển dạng khi tác vụ đang mở + ghi nhớ trên cùng trình duyệt; khôi phục sau đóng tác vụ / rời trang / tải lại.
  - **Ngoài phạm vi tài liệu — KHÔNG viết case (HMT:31-33):** cơ chế đồng bộ giữa thiết bị/trình duyệt (chỉ kiểm hành vi "không đồng bộ" theo BR-02e); ghi nhớ tác vụ cuối cùng đã mở; thay đổi dữ liệu / quyền / form Tạo tác vụ / nghiệp vụ xử lý tác vụ. Không lặp case "chuyển bước bằng dropdown" (thuộc H1 `HRM-CHUYEN-BUOC-DROPDOWN`).
- **Out of scope (dev sở hữu):** unit / integration / contract (đọc-ghi storage, parse giá trị lưu — Dev giữ). Không có contract BE trong tài liệu.
- **FEAT:** không có (id kebab `HRM-MO-TAC-VU-3-DANG`) — CR-QLCV-03: người dùng chuyển chi tiết tác vụ giữa Sidebar / Modal / Toàn màn hình, hệ thống ghi nhớ lựa chọn gần nhất trên trình duyệt (lần đầu = Sidebar), đổi dạng chỉ đổi cách trình bày (HMT:16-19).

## 2. Test types áp dụng
| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-09 mỗi AC ≥ 1 case; mọi vế BR (a/b/c…) ≥ 1 case có Trace. Vế BR không có AC (BR-01b, BR-02d, BR-02e, BR-04a, BR-04c, "dữ liệu đã lưu" của BR-03a) = **nhóm A**, Expected đúng chữ tài liệu (brief §4). |
| System / E2E | ✅ (system) | Flow nhiều bước trong FE + storage trình duyệt; **không E2E xuyên service** (không có contract BE, HMT:26/54). |
| Regression | ✅ | Cờ `regression-scope`: HQ-1 mở đúng tác vụ/tiêu đề ở 3 dạng; HQ-2 đóng không mất bộ lọc / cột thu gọn / dự án đang xem; HQ-3 điểm giao với thao tác trong chi tiết (chuyển bước H1, checklist, bình luận) — chỉ kiểm điểm giao, không lặp case H1. Thủ công (chưa cấu hình automation). |
| Exploratory | ✅ | Cờ `flaky-risk`: đổi dạng liên tiếp nhanh, nhiều tab, đóng trình duyệt giữa chừng, xoá storage, mở tác vụ khác khi đang mở. Kết quả ĐO & GHI → nhóm B. |
| Accessibility (a11y) | ✅ (nhẹ, ≤ 2 case nhóm B) | Hồng duyệt 17/12. Tài liệu H2 **không có yêu cầu a11y** → chỉ ĐO & GHI: (1) vào menu và chọn dạng bằng bàn phím, (2) trạng thái "đang chọn" không chỉ dựa vào màu. Không tính phủ. |
| Perf-smoke | ☐ | Không có yêu cầu hiệu năng trong tài liệu. |

## 3. Môi trường + dữ liệu
- **Env:** môi trường test HRM Gopany (miền `*.gopany.test`, module Dự án) là env chạy chính (lane normal). Không dùng dữ liệu production. Trình duyệt: ≥ 2 loại (vd Chrome + Firefox) cho BR-02e và kiểm tra khả năng ghi storage; cửa sổ ẩn danh/riêng tư cho kịch bản chặn ghi.
- **Test data / seed dùng chung (cho writer — dùng đúng tên seed, không bịa dữ liệu khác):**
  | Seed | Nội dung | Dùng cho |
  | --- | --- | --- |
  | `S-DA-1` | Dự án **A** có đủ 2 chế độ xem: **Danh sách** và **Kanban** (có bộ lọc đặt sẵn + ≥ 1 cột đã thu gọn để kiểm "về đúng chế độ xem") | BR-03b, AC-09, HQ-2 |
  | `S-DA-2` | Dự án **B** (dự án thứ hai) với ≥ 2 tác vụ | Q-02 (lưu theo dự án?) — case `Chờ Q-02` |
  | `S-TV-1` | ≥ 3 tác vụ trong dự án A có mã/tiêu đề khác nhau và dài vừa đủ; mỗi tác vụ có các tab (Tổng quan / Checklist / Bình luận…) và ô nhập: mô tả, bình luận, checklist | AC-02…AC-06, AC-08, HQ-1, GA-05 |
  | `S-TV-2` | 1 tác vụ có **dữ liệu đã lưu** (mô tả, checklist, bình luận) để so sánh trước/sau đổi dạng | BR-03a vế "dữ liệu đã lưu" |
  | `S-TK-1` | Tài khoản **U1**: thành viên dự án A và B có quyền sửa tác vụ | Mọi case |
  | `S-TK-2` | Tài khoản **U2**: thành viên dự án A, khác U1 | Q-02 (đổi tài khoản trên cùng trình duyệt) — `Chờ Q-02` |
  | `S-TK-3` | Tài khoản **U3**: chỉ có quyền xem (không sửa tác vụ) | Q-10 / GA-06 |
  | `S-LK-1` | Link trực tiếp tới 1 tác vụ (qua nút sao chép link) | Q-04 — case `Chờ Q-04` |
  - **Dọn trạng thái đầu mỗi case (chống flaky):** xoá storage của trang (hoặc dùng hồ sơ trình duyệt mới) trước khi chạy; ghi rõ tiền điều kiện "chưa có lựa chọn lưu" hay "đã chọn X" trong từng case. Không để case sau thừa hưởng lựa chọn của case trước.
  - **Dựng dữ liệu lỗi (GA-03):** dùng DevTools đặt giá trị lưu: ngoài 3 lựa chọn, chuỗi rỗng, chuỗi hỏng; "không đọc được" dựng bằng chặn truy cập storage / chế độ riêng tư. Tên khoá lưu do writer/executor lấy từ DevTools khi chạy (Q-05 chưa có); không viết payload hay mã nguyên dạng vào case (brief §5) — mô tả bằng lời.
  - **Chặn ghi (GA-04):** dựng bằng chặn storage/chế độ riêng tư; "trong phiên" = đến khi tải lại; chưa lưu từ trước → Sidebar; thông báo cho người dùng chỉ ĐO & GHI.
  - **Tenant isolation:** không áp dụng (không flag `multi-tenant-isolation`; không có dữ liệu tenant). Lưu ý duy nhất: lựa chọn lưu ở trình duyệt là tuỳ chọn UI dùng chung nếu 2 tài khoản dùng chung trình duyệt (Q-02/GA-02) — không phải dữ liệu nghiệp vụ.
- **Automation:** chưa cấu hình (`projectConfig.qa.automation` không có) → Phase 4/5 bỏ qua, chỉ design; thực thi thủ công. Evidence = ảnh chụp màn hình từng dạng + trạng thái menu (ghi vào test run khi execute).

## 4. Entry / Exit criteria
- **Entry (execution):** build có CR-QLCV-03 triển khai trên env test (menu "Mở tác vụ dạng" mở được; chưa có FEAT `deps.qa` → xác nhận trực tiếp với Dev/Hồng); seed mục 3 đã dựng; tài liệu ở bản Draft 17/12 (Status Draft, Change Log trống — HMT:5-8, 125-129) coi là bản hiệu lực. Test-DESIGN (plan/case) **không chờ** — shift-left.
- **Exit (sign-off)** (mặc định 100 / 100 / 0 — không có `projectConfig.qa.exitCriteria`):
  - AC coverage = 100% (9/9 AC, mỗi AC ≥ 1 case; 15/15 vế BR có Trace; BR-04a/04c cũng có case).
  - Blocking severity pass 100%, không còn defect critical mở.
  - Evidence đầy đủ cho mọi case pass.
  - Case `Chờ Q-nn` (Q-02, Q-04) **KHÔNG tính phủ** cho đến khi BA trả lời; case nhóm B (ĐO & GHI) không tính vào pass-rate blocking.

## 5. Rủi ro / lane
- **Lane: normal** (từ `wiki/RISK_LANES.md` § QA; intake `INTAKE-HRM-MO-TAC-VU-3-DANG.md`). Flag: `regression-scope` (luồng chính "mở chi tiết tác vụ" của Dự án/Kanban), `flaky-risk` (mềm, phụ thuộc storage còn sót/thứ tự thao tác → dọn storage đầu mỗi case). Giữ normal dù `flaky-risk` là flag mềm vì cần Happy/Edge/Error đủ.
- **Hard gates chạm: không** (0/4: không auth/quyền, không data-integrity, không cross-service-e2e, không multi-tenant, không security-test). Hồng không đổi lane; **a11y thêm ≤ 2 case nhóm B** là quyết định riêng cho H2.
- **Rủi ro chính & cách xử lý:**
  | Rủi ro | Xử lý trong plan |
  | --- | --- |
  | Wireframe DA-01 không có file (Q-11) → hình xem trước, vị trí menu, màu thẻ đang chọn chỉ có mô tả chữ | Kiểm theo chữ (BR-04a thứ tự thẻ Modal → Toàn màn hình → Sidebar, HMT:82; thẻ đang chọn có nền + viền, HMT:83); chi tiết hình ảnh ĐO & GHI nhóm B |
  | Q-02 (phạm vi lưu: trình duyệt / tài khoản / dự án) | GA-02: lưu theo trình duyệt chung mọi tài khoản/dự án; case 2 tài khoản / 2 dự án `Chờ Q-02` |
  | Q-04 (đóng chi tiết khi mở bằng link / F5) | Case mở từ danh sách/Kanban theo đúng chữ AC-09; case link trực tiếp + F5 khi đang mở `Chờ Q-04` |
  | Dụng cụ dựng lỗi (storage hỏng/chặn ghi) phụ thuộc trình duyệt | Ghi tên trình duyệt + cách dựng ở Steps; ưu tiên Chrome, đối chiếu thêm Firefox |
  | Phụ thuộc H1 (CR-QLCV-08): menu chọn dạng đặt cùng hàng mã tác vụ/sao chép link/đóng (HCB:52, 110) | GA-01. **Case chéo H1↔H2 thuộc H1; H2 chỉ tham chiếu** (brief giao việc) — case MTVD không lặp chuyển bước, chỉ HQ-3 điểm giao. Plan H1/H2 thống nhất bước "mở menu chọn dạng". |
- **Giả định (GA-01…GA-06, Hồng đã duyệt):** GA-01 menu ở đầu chi tiết tác vụ, tự đóng sau khi chọn · GA-02 lưu theo trình duyệt, bền qua đóng/mở trình duyệt · GA-03 storage trình duyệt, lỗi dựng bằng DevTools · GA-04 chặn ghi không có thông báo, "trong phiên" = đến khi tải lại · GA-05 đổi dạng giữ tab đang xem (cuộn/focus/hộp thoại con = ĐO & GHI) · GA-06 mọi người mở được chi tiết đều dùng được menu. Case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết như khẳng định.
- **Q liên quan (11 câu, gửi BA song song; chỉ Q-02, Q-04 chặn cục bộ):** Q-01 vị trí/trigger menu (GA-01) · **Q-02 phạm vi lưu (chặn)** · Q-03 "quay lại ứng dụng"/2 tab (GA-02) · **Q-04 chế độ xem + link trực tiếp (chặn)** · Q-05 định nghĩa giá trị lỗi (GA-03) · Q-06 chặn ghi (GA-04) · Q-07 đổi dạng giữ gì (GA-05) · Q-08 cách đóng Modal/Esc/click ngoài (ĐO & GHI) · Q-09 mở tác vụ khác khi đang mở/nền (ĐO & GHI) · Q-10 người chỉ xem (GA-06) · Q-11 thiếu wireframe DA-01. Không có Q chặn toàn cục → không đánh `Chờ` hàng loạt.
- **Ảnh hưởng chéo:** 0 case hiện có bị ảnh hưởng. Phụ thuộc duy nhất H1 (X-1). Trang Outline "Thu gọn cột kanban" không có trong repo — báo Hồng (case ngoài repo có bước mở tác vụ sẽ phụ thuộc mặc định Sidebar, BR-01c).

## 6. Chia part cho writer
> **Cập nhật 17/12 (đồng bộ metadata sau Phase 3/8):** Phase 3 xong, **1 file chính `wiki/qa/test-cases/HRM-MO-TAC-VU-3-DANG.md`** (không có part / ID-MAP): **51 case = 42 nhóm A `[MTVD_001]`–`[MTVD_043]` (bỏ trống `[MTVD_041]`, không đánh lại số) + 9 nhóm B `[MTVD_044]`–`[MTVD_052]`**; dải còn trống `[MTVD_053]`–`[MTVD_055]`. Case Chờ thực tế: nhóm A **4** ([MTVD_030], [MTVD_031] Chờ Q-02; [MTVD_042], [MTVD_043] Chờ Q-04) + nhóm B **5** có `❓ Cần chốt` ([MTVD_046]–[MTVD_049], [MTVD_052]; ĐO & GHI). a11y nhóm B = 2 case ([MTVD_050], [MTVD_051]). Run này **không phát sinh Q mới** (vẫn Q-01…Q-11, GA-01…GA-06). Dải ID dưới đây (A 001–045 / B 046–055) là kế hoạch ban đầu, lệch thực tế.

**Kết luận: 1 part** (≈ 45 case, dưới trần ~55 case/part) → 1 file `wiki/qa/test-cases/HRM-MO-TAC-VU-3-DANG.md`. Dải ID dành riêng **`[MTVD_001]…[MTVD_055]`**, đánh liên tục; không xung đột mã với feature khác.

| Part | Phạm vi BR / AC / vế | Nhóm B | Dải ID dành riêng | Số ước | Seed dùng chung |
|---|---|---|---|---|---|
| **P1** (duy nhất) → `HRM-MO-TAC-VU-3-DANG.md` | BR-01a/b/c/d + BR-04a/b/c (AC-01…04): vị trí 3 dạng, chỉ một dạng, mặc định Sidebar, đánh dấu sau mỗi lần đổi, 6 cặp chuyển dạng, thứ tự thẻ, hình xem trước/thẻ đang chọn, tiêu đề + đóng ở 3 dạng — `MTVD_001–020` (16–18 case)<br>BR-02a/b/c/d/e (AC-05…07): đóng→mở tác vụ khác ×3 dạng, tải lại, rời trang/quay lại app, giá trị lỗi (ngoài 3 lựa chọn/rỗng/không đọc được), chặn ghi + tải lại, không đồng bộ sang trình duyệt khác — `MTVD_021–035` (12–14)<br>BR-03a/b/c (AC-08, 09): nhập chưa lưu → đổi dạng (mô tả/bình luận/checklist), dữ liệu đã lưu không đổi, đóng → về đúng dự án + chế độ xem ×3 dạng, đóng không xoá lựa chọn — `MTVD_036–045` (7–9)<br>Regression HQ-1…HQ-3: gộp vào các case trên (gắn nhãn Regression), không cộng thêm case riêng nếu đã trùng | **`MTVD_046–055`** (6–8): chọn lại đúng dạng đang dùng; đổi dạng liên tiếp nhanh; nhiều tab (Q-03); tab đang xem/cuộn (Q-07/GA-05); Esc/click ngoài Modal (Q-08); mở tác vụ khác khi đang mở + nền (Q-09); **a11y ≤ 2** (bàn phím vào menu; trạng thái đang chọn không chỉ dựa vào màu) | `MTVD_001–055` | **41–49 (≈ 45)** | `S-DA-1`, `S-DA-2`, `S-TV-1`, `S-TV-2`, `S-TK-1`, `S-TK-2`, `S-TK-3`, `S-LK-1` (mục 3) |

- **Case `Chờ Q-nn` (trong số trên, ≈ 3–4):** Q-02 (đổi tài khoản / dự án khác — `S-TK-2`, `S-DA-2`), Q-04 (link trực tiếp / F5 khi đang mở — `S-LK-1`). Note ghi "KHÔNG tính phủ".
- **GA-nn ở cột Trace:** case menu/vị trí (GA-01), phạm vi lưu/bền qua phiên (GA-02), dựng giá trị lỗi AC-07 (GA-03), chặn ghi (GA-04), giữ tab (GA-05), người chỉ xem (GA-06).
- **Dự phòng:** nếu BA trả lời Q-04/Q-08/Q-09 làm nở nhánh và tổng vượt 55 → tách 2 part theo trục **P1 = BR-01 + BR-04 (+ nhóm B liên quan)** | **P2 = BR-02 + BR-03 (+ nhóm B liên quan)**, ID liên tục (P1 `MTVD_001–030`, P2 `MTVD_031–060`).

## 7. Liên kết
- Test cases: `wiki/qa/test-cases/HRM-MO-TAC-VU-3-DANG.md` (`[MTVD_001]`–`[MTVD_052]`, 51 case, 1 file, không có part cũ)
- Review: `wiki/qa/reviews/REVIEW-HRM-MO-TAC-VU-3-DANG.md` (88.67/100, pass)
- Test runs: `wiki/qa/test-runs/HRM-MO-TAC-VU-3-DANG_*.md`
- Intake: `wiki/qa/intake/INTAKE-HRM-MO-TAC-VU-3-DANG.md` · Brief: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`
- Nguồn: `tailieu/outline-2026-12-17/[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md`
- Liên quan (H1, case chéo thuộc H1): `wiki/qa/intake/INTAKE-HRM-CHUYEN-BUOC-DROPDOWN.md`
- FEAT: không có.

## Lịch sử
- 17/12/2026 đồng bộ metadata sau Phase 3/8 (status → Approved; mục 6 ghi dải ID thực tế 001–052 / 51 case, Chờ 4 A + 5 B; liên kết review). Không đổi phạm vi / chiến lược.
