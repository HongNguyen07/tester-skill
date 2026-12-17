---
id: TP-CRNR-DINH-DANG-SOAN-TIN
feature: CRNR-DINH-DANG-SOAN-TIN   # không có FEAT spine (không có .project-config.yml) → id kebab, mã case DDST
createdBy: QA (orchestrator run 17/12/2026)
createdAt: 2026-12-17
status: Approved (design xong, review 91.33 pass 17/12)          # Draft | Ready | Executing | Signed-off
---

# TP-CRNR-DINH-DANG-SOAN-TIN: Test Plan — Bổ sung công cụ định dạng và mở rộng khu vực soạn tin (Zalo Chat)

> Test plan cho 1 feature Outline (Z08, mã case `DDST`, tiền tố trích nguồn `ZDD:`). Nguồn AC/BR = tài liệu
> `tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung công cụ định dạng và mở rộng khu vực soạn tin.md`
> (145 dòng, v1.0.1 cập nhật 14/12, tải 17/12). Intake: `wiki/qa/intake/INTAKE-CRNR-DINH-DANG-SOAN-TIN.md`
> (mã NR/CR/BR/AC dùng đúng mã của doc, không gán mã mới; bảng ánh xạ mã ↔ dòng ở intake §2).
> Không có FEAT → không tick FEAT §4.4. Brief chung: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`.
> Test-DESIGN chạy shift-left; case phụ thuộc Q chưa chốt viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ".

## 1. Scope
- **In scope (QA black-box):** acceptance (25 AC + 15 BR + NR-01…07 + CR-01) · system (trạng thái thanh định dạng ↔ mở rộng/thu gọn ↔ bản nháp ↔ lịch sử hoàn tác ↔ rời hội thoại) · regression ("giữ nguyên" công cụ cũ In đậm / In nghiêng / Gạch chân / Danh sách dấu đầu dòng / Danh sách đánh số / Màu chữ / Bỏ màu; Enter xuống đoạn, Shift+Enter xuống dòng — ZDD:36) · exploratory (charter ngắn, flaky-risk) · a11y mức nhẹ (phím tắt, tooltip, trạng thái disabled của nút). Phạm vi UI: khu vực soạn tin Zalo Chat web desktop, hội thoại cá nhân + hội thoại nhóm (ZDD:31).
- **Out of scope (dev sở hữu):** unit / integration / contract của trình soạn thảo (BE/FE tự lo).
- **Out of scope (tài liệu, không viết case):** tạo liên kết (Create link), danh sách lồng nhau bằng thụt lề (ZDD:40–41); nội dung gạch ngang = bản cũ (27/24/20/17 pt) không viết case.
- **Ngoài phạm vi của plan này (ghi để khỏi nhầm):** Tin nhắn mẫu (G005) và toolbar nổi cũ của G009 (X-1/X-2 intake); tooltip "Bỏ màu" (GA-08/Q-06, chỉ kiểm hành vi "giữ nguyên"); trạng thái mặc định thanh định dạng lần đầu / sau F5 / bản nháp sau F5 (GA-03/Q-04); Firefox, macOS, Caps Lock (GA-06/Q-05); tách tin >2.000 ký tự (CR-004 — dữ liệu test giữ ≤ 2.000 ký tự để tránh nhiễu); thumbnail ảnh/file đính kèm trong vùng soạn (thuộc Z03, Q-11).
- **Feature:** CRNR-DINH-DANG-SOAN-TIN — bổ sung nút Mở rộng/Thu gọn (~2/3 chiều cao), phím tắt Ctrl+Shift+X, 8 công cụ mới (Gạch ngang chữ, Cỡ chữ, Xóa tất cả định dạng, Tăng/Xóa thụt lề, Hoàn tác, Làm lại) và tooltip tiếng Việt cho khu vực soạn tin Zalo Chat.

## 2. Test types áp dụng
| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | Mỗi AC-01…AC-25 ≥ 1 case; AC nhiều vế [1][2][3] → mỗi vế ≥ 1 case, trừ khi kỳ vọng giống hệt và kênh thao tác giống nhau. Vế khác kênh (icon A vs Ctrl+Shift+X) phải tách. BR không có AC riêng (BR-03, BR-07 phần popover, BR-09…14, NR-05 phạm vi, CR-01) → nhóm A, Trace ghi BR. |
| System / E2E | ✅ (system) | Chỉ system trên UI: chuỗi trạng thái thanh định dạng ↔ mở rộng ↔ bản nháp ↔ undo/redo ↔ rời/quay lại hội thoại. **Không** e2e xuyên service (doc không có; Q-01 chưa chốt → nếu BA xác nhận tin gửi đi mang định dạng mới thì hỏi lại lane). |
| Regression | ✅ | Công cụ cũ + Enter/Shift+Enter "giữ nguyên"; tooltip 6 icon cũ đổi sang tiếng Việt. Khẳng định "như hiện tại/không đổi" (tailieu không có spec baseline — intake X-1). |
| Exploratory | ✅ | Flaky-risk (caret/vùng chọn/cuộn/resize/gom bước undo). 3 charter, nhóm B: P1 đổi trạng thái liên tiếp + resize; P2 vùng chọn hỗn hợp; P3 undo/redo đan xen đổi trạng thái giao diện. |
| Accessibility (a11y) | ✅ (nhẹ) | Phím tắt, tooltip, trạng thái disabled của nút thụt lề/Hoàn tác/Làm lại. Không có yêu cầu a11y riêng trong doc → không viết case theo WCAG. |
| Perf-smoke | ☐ | Doc không có ngưỡng hiệu năng. |

## 3. Môi trường + dữ liệu
- **Env:** môi trường test Gopany Zalo Chat (`*.gopany.test`) — repo không có `.project-config.yml`/danh sách env; env chính theo lane normal = môi trường test Gopany (tên cụ thể do người chạy điền ở Phase 5). Trình duyệt chuẩn: Chrome (hoặc Edge) desktop Windows/Linux, phím Ctrl (GA-06). Cửa sổ ≥ 900 px cao cho mọi đo kích thước (GA-02), trừ case resize chủ động.
- **Công cụ đo:** DevTools để đo computed `font-size` (px — GA-01), margin/padding-left của đoạn so với đoạn mức 0 (GA-07), tỷ lệ chiều cao vùng soạn / khu vực hội thoại (dung sai 0,62–0,72 — GA-02). Quan sát bằng mắt cho "vị trí chèn nhìn thấy", "không chồng lấp".
- **Tenant isolation:** không áp dụng (không flag multi-tenant-isolation). Dùng tài khoản/hội thoại test riêng, không dùng dữ liệu khách hàng thật; không gửi tin thật tới người nhận ngoài danh sách test.
- **Test data / seed dùng chung** (mọi part dùng đúng tên seed này ở Precondition để gộp file không lệch). Đây là dữ liệu soạn nháp, **không cần gửi** trừ nhóm Chờ Q-01:

| Seed | Nội dung | Dùng cho |
| --- | --- | --- |
| SD-01 | Tài khoản Gopany test đã liên kết Zalo, có quyền gửi; **hội thoại cá nhân A** và **hội thoại cá nhân B** (với tài khoản Zalo test) | AC-04 (A → B → A), mọi case cần 1 hội thoại |
| SD-02 | **Hội thoại nhóm N** mà tài khoản test là thành viên có quyền gửi (cấu hình quyền gửi mặc định) | Case lặp trên nhóm (ZDD:31); Q-12 dùng nhóm quyền gửi "chỉ trưởng/phó nhóm" hoặc đã rời nhóm |
| SD-03 | **Văn bản vừa-vùng-mở-rộng**: ~25–30 dòng ngắn tách bằng Enter (ví dụ "Dòng 01 …") — dài hơn vùng thu gọn nhưng vừa trong vùng mở rộng ở cửa sổ ≥ 900 px cao; ≤ 2.000 ký tự | AC-05, AC-20, AC-21 |
| SD-04 | **Văn bản dài hơn cả vùng mở rộng**: ~60–70 dòng ngắn nhưng vẫn ≤ 2.000 ký tự (ví dụ dòng ~25 ký tự); có thể cần dòng đánh số thứ tự để nhận biết vị trí | AC-01 (cuộn trong vùng nhập), AC-24, AC-25 |
| SD-05 | **Bản nháp định dạng hỗn hợp**: đoạn có in đậm + in nghiêng + gạch chân + gạch ngang chữ + 1 cụm cỡ Rất lớn + 1 cụm màu chữ tùy chọn; 1 danh sách dấu đầu dòng (3 mục); 1 danh sách đánh số (3 mục); 1 đoạn thụt lề mức 2 | AC-02, AC-04, AC-10, AC-11, BR-02 (giữ định dạng) |
| SD-06 | **Đoạn nhiều dòng** (Shift+Enter, 3 dòng trong 1 đoạn) + 3 đoạn thường liền nhau ở mức 0 | AC-12, AC-13, AC-15, BR-09/10 |
| SD-07 | **Cụm từ mốc**: đoạn có cụm A "Alpha", cụm B "Bravo" và chữ khác, toàn bộ cỡ Trung bình | AC-08, AC-09, AC-22, AC-23 |
| SD-08 | **Danh sách**: 3 mục dấu đầu dòng + 3 mục đánh số, mỗi mục có ≥ 2 cụm từ để chọn một phần | AC-16, AC-17, AC-23, AC-13 |
| SD-09 | **Dữ liệu cho ô tìm kiếm và popup khác** (AC-03): ô tìm kiếm hội thoại/tin nhắn trong Zalo Chat; 1 popup bất kỳ đang mở (ví dụ popup chọn emoji hoặc popup khác do writer chọn và mô tả trong Steps) | AC-03 |

  **Đồng bộ từ file case 17/12 (cụ thể hoá seed, không đổi tên seed):** SD-03 mặc định **25 dòng** "Dòng 01 – kiểm thử"… (chỉnh trong 20–30 dòng nếu build không thoả điều kiện AC-20, ghi số dòng vào Evidence) · SD-04 **65 dòng** "Dòng 001 – kiểm thử"…, cụm bôi đen chuẩn "Dòng 040" · SD-05 soạn theo **thứ tự cố định** (đoạn hỗn hợp → đoạn thụt lề mức 2 → bullet 3 mục → đánh số 3 mục) · SD-06 Đoạn M (3 dòng Shift+Enter) + Đoạn 1–3 · SD-07 cụm "Alpha"/"Bravo" cỡ Trung bình · SD-08 "Mục dấu 1…3 alfa beta" + "Mục số 1…3 alfa beta" · SD-09 popup cho AC-03[2] = popup chọn emoji (không dùng popover Màu chữ / Cỡ chữ của chính thanh định dạng làm "popup khác", Q-13). **Dữ liệu ngoài seed:** (1) **ảnh baseline chụp trên build trước CR** (hoặc xác nhận BA nếu không có build cũ) cho regression "giữ nguyên" [DDST_085]–[DDST_089] (intake X-1); (2) **ngoại lệ ≤ 2.000 ký tự: chỉ [DDST_112]** (`Chờ Q-01`) dùng văn bản riêng 62 dòng × 36 ký tự (≈ 2.232 ký tự) để chắc chắn vượt điểm tách tin của CR-004, đếm ký tự bằng công cụ ngoài; mọi case khác giữ ≤ 2.000 ký tự; (3) biến thể SD-02 (nhóm quyền gửi "chỉ trưởng và phó nhóm" / nhóm đã rời) chỉ cho `Chờ Q-12`.

  Ghi chú bắt buộc khi viết dữ liệu: ghi rõ **trạng thái ban đầu** ở Precondition (thanh định dạng hiện/ẩn, vùng soạn thu gọn/mở rộng) vì không kiểm trạng thái mặc định ban đầu (GA-03). Văn bản test dùng nội dung vô hại, không chứa dữ liệu thật; case bảo mật (nếu phát sinh) mô tả bằng lời, không viết payload nguyên dạng (brief §5).
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua (chỉ design). Khi có: Playwright (E2E web + visual + a11y), `reportEvidence: true` → mọi run cần ảnh chụp/video, kèm số đo DevTools.

## 4. Entry / Exit criteria
- **Entry (execution):** build có thanh định dạng mới (Mở rộng/Thu gọn, 8 công cụ, tooltip) deploy ở môi trường test; tài khoản/hội thoại seed SD-01/SD-02 sẵn sàng; BA đã duyệt GA-01…08 (Hồng duyệt hết GA 17/12). Test-DESIGN không chờ.
- **Exit (sign-off):** (mặc định QA do repo không có `qa.exitCriteria`)
  - AC coverage = 100% (25/25 AC có ≥ 1 case; 15/15 BR có ≥ 1 case, kể cả BR không có AC riêng).
  - Blocking severity pass 100%, không còn defect critical mở.
  - Evidence đầy đủ cho mọi case pass (ảnh chụp/video + số đo computed khi case đo px/tỷ lệ).
  - Case `Chờ Q-nn` (Q-01, Q-04 một phần, Q-07, Q-08, Q-09, Q-10, Q-11 một phần, Q-12, và Q-13…Q-17 bổ sung Phase 3) **không tính phủ** — thực tế **21 case Chờ, đều ở nhóm B**, không case nhóm A nào Chờ; khi BA trả lời thì cập nhật Expected và mở lại.

## 5. Rủi ro / lane
- **Lane:** normal (2 flag: `regression-scope`, `flaky-risk`; 0 hard gate — theo intake; Hồng không nâng lane cho feature này ở §7 brief).
- **Hard gates chạm:** không. Biên: nếu BA trả lời Q-01 theo hướng "định dạng mới phải đi tới Zalo/hội thoại đúng" thì thêm `cross-service-e2e` → quay lại orchestrator.
- **Ảnh hưởng test focus:** (a) regression: doc bảo "giữ nguyên" nhưng tailieu không có baseline (G009 mô tả toolbar nổi, 5 nút khác) → chỉ khẳng định "như hiện tại"; (b) flaky: đo caret/cuộn/tỷ lệ chiều cao → ghi cách đo ở Steps, dùng seed cố định, mỗi case đo một lần rồi lặp lại 1 lần khi nghi ngờ; (c) "~2/3" là xấp xỉ → dùng GA-02 (0,62–0,72); (d) đơn vị cỡ chữ px (GA-01); (e) Enter không gửi tin khi soạn (GA-04) — gửi bằng nút Gửi; (f) Hoàn tác chỉ kiểm qua nút, bước xác định = 1 công cụ / 1 lần dán (GA-05).
- **Ảnh hưởng chéo:** không sửa case cũ (CR-004, CR-CUM-ANH…). Báo Hồng: X-1 (baseline G009 lệch), X-2 (G005 chưa đồng bộ), X-3/Q-01 (tin gửi đi), X-5 (Z03 thumbnail đổi chiều cao vùng soạn), X-6 (Z01/Z04 resize — case resize ở đây chỉ kiểm vùng soạn đã mở rộng, tránh lặp Z01).

## 6. Liên kết
- Test cases: `wiki/qa/test-cases/CRNR-DINH-DANG-SOAN-TIN.md` (Phase 3 gộp 3 part; `[DDST_001]`–`[DDST_120]`; part cũ + `ID-MAP.md` ở `wiki/qa/test-cases/_parts-CRNR-DINH-DANG-SOAN-TIN/`)
- Review: `wiki/qa/reviews/REVIEW-CRNR-DINH-DANG-SOAN-TIN.md` (91.33/100, pass)
- Test runs: `wiki/qa/test-runs/CRNR-DINH-DANG-SOAN-TIN_*.md`
- Intake: `wiki/qa/intake/INTAKE-CRNR-DINH-DANG-SOAN-TIN.md`
- Nguồn: `tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung công cụ định dạng và mở rộng khu vực soạn tin.md`
- FEAT: không có (không có FEAT spine).

## 7. Chia part cho writer

> **Cập nhật 17/12 (đồng bộ metadata sau Phase 3/8):** Phase 3 xong, gộp vào **file chính `wiki/qa/test-cases/CRNR-DINH-DANG-SOAN-TIN.md`** (đánh số lại liên tục): **120 case = 89 nhóm A `[DDST_001]`–`[DDST_089]` + 31 nhóm B `[DDST_090]`–`[DDST_120]`**; **21 case `Chờ Q-nn`** (đều nhóm B: [DDST_092]–[DDST_097], [DDST_100], [DDST_102], [DDST_104]–[DDST_107], [DDST_110]–[DDST_118]); 5 Q bổ sung Phase 3 **Q-13…Q-17** (không chặn toàn cục, mỗi Q chặn cục bộ 1 case B: Q-13 [DDST_096], Q-14 [DDST_097], Q-15 [DDST_107], Q-16 [DDST_100] + liên quan [DDST_120] bước 5, Q-17 [DDST_118]). Part cũ ở `wiki/qa/test-cases/_parts-CRNR-DINH-DANG-SOAN-TIN/` (P1 dải part 001–042 = 32 A + 10 B; P2 061–098 = 28 A + 10 B; P3 121–160 = 29 A + 11 B), bảng ID cũ → mới ở `_parts-CRNR-DINH-DANG-SOAN-TIN/ID-MAP.md`. Bảng dưới là **kế hoạch ban đầu** (dải 001–060 / 061–120 / 121–180, ước ≈ 118) — chỉ còn giá trị lịch sử.

Trần ~55 case/part. Chia **3 part**, ước **≈ 118 case** (khoảng 105–135), mục tiêu ~40/part để có buffer. ID case `[DDST_NNN]`; mỗi part dùng **liên tục từ đầu dải, không bỏ số**; dải dành riêng có 60 số mỗi part nên không đụng nhau (chỗ trống cuối dải chấp nhận được, orchestrator đánh lại số khi gộp nếu Hồng muốn). Trích nguồn `ZDD:<dòng>`. Câu hỏi Q-01…Q-12 và GA-01…GA-08 dùng đúng số của intake (không tạo Q mới; phát hiện thêm thì báo lại orchestrator).

| Part | Phạm vi (NR / BR / AC, vế) | Nhóm B | Dải ID dành riêng | Ước | Seed dùng | GA / Q |
| --- | --- | --- | --- | --- | --- | --- |
| **P1** — Khung soạn tin: mở rộng/thu gọn, bật/tắt thanh, phím tắt, chuyển hội thoại, giữ vị trí | NR-01, NR-02 · BR-01, BR-15, BR-02, BR-03, BR-04, BR-05 · AC-01 [1][2], AC-02 [1][2], AC-03 [1][2], AC-04, AC-05 [1][2][3], AC-06 [1][2][3], AC-19 [1][2], AC-20, AC-24 [1][2][3], AC-25 | Biên chiều cao: cửa sổ rất thấp (Q-11), Mở rộng khi bản nháp rỗng, bấm Mở rộng/Thu gọn liên tiếp nhiều lần; lặp AC-01 trên hội thoại nhóm (ZDD:31); exploratory charter đổi trạng thái + resize; a11y phím tắt (Ctrl+Shift+X từ thanh định dạng — BR-03 phần thanh); `Chờ Q-12` (vùng soạn disabled: 1–2 case xác nhận) | `DDST_001`–`DDST_060` | ~40 (36–46) | SD-01, SD-02, SD-03, SD-04, SD-05, SD-09 | GA-02, GA-03, GA-04, GA-06 · Q-04 (không kiểm trạng thái mặc định), Q-05, Q-11, Q-12 |
| **P2** — Công cụ chữ: tooltip, Gạch ngang, Cỡ chữ, Xóa tất cả định dạng | CR-01, NR-03, NR-04, NR-05 · BR-06, BR-07, BR-08 · AC-07, AC-08 [1][2], AC-09 [1][2], AC-10, AC-11, AC-16, AC-22 [1]–[4], AC-23 [1][2] · nhóm A không AC: 16 tooltip (ZDD:47–64, nhóm theo icon cũ/mới/Mở rộng-Thu gọn đổi theo trạng thái), 6 tooltip tiếng Việt thay tiếng Anh (CR-01), tên 4 lựa chọn + thứ tự + không hiển thị giá trị (BR-07), cụm gõ tiếp khi chỉ đặt con trỏ (NR-03/04), Xóa định dạng không bôi đen = toàn bộ / chữ ngoài vùng chọn cùng đoạn giữ nguyên / trả cỡ về Trung bình, màu về mặc định (NR-05/BR-08) | Vùng chọn hỗn hợp (một phần đã gạch ngang / nhiều cỡ) → `Chờ Q-07` hoặc quan sát; `Chờ Q-10` (Xóa định dạng với @mention/link/emoji — 1–2 case); exploratory charter vùng chọn xuyên danh sách/đoạn thụt lề/mục hỗn hợp; không viết case tooltip "Bỏ màu" (GA-08) | `DDST_061`–`DDST_120` | ~40 (36–46) | SD-01, SD-05, SD-07, SD-08 | GA-01 (px), GA-08 · Q-02, Q-06, Q-07, Q-10 |
| **P3** — Thụt lề, Hoàn tác/Làm lại, regression "giữ nguyên", case gửi tin | NR-06, NR-07 · BR-09, BR-10, BR-11, BR-12, BR-13, BR-14 · AC-12 [1][2], AC-13 [1][2], AC-14 [1][2], AC-15, AC-17 [1][2][3], AC-18 [1][2][3], AC-21 · nhóm A không AC: bảng mức thụt lề §7 (ZDD:103–110, đủ 6 mức × Tăng/Xóa), ma trận enable/disable BR-12 (một đoạn mức 0 / 1–4 / 5, nhiều đoạn, chỉ danh sách), mỗi lần dán = 1 bước và 1 công cụ trên nhiều đoạn = 1 bước (BR-13), nút disable khi hết bước (BR-14) · regression ZDD:36: In đậm, In nghiêng, Gạch chân, bullet, đánh số, Màu chữ, Bỏ màu, Enter / Shift+Enter | `Chờ Q-08` (Enter trong đoạn thụt lề / Tăng thụt lề ở đoạn trống), `Chờ Q-09` (undo sau rời hội thoại, sau gửi, Ctrl+Z/Y, ngưỡng gom bước), `Chờ Q-01` (nhóm gửi tin có định dạng mới: 2–3 case); exploratory charter undo/redo đan xen đổi trạng thái giao diện; a11y trạng thái disabled của nút | `DDST_121`–`DDST_180` | ~38 (34–46) | SD-01, SD-03, SD-06, SD-08 | GA-04, GA-05, GA-07 · Q-01, Q-03, Q-08, Q-09 |

**Phủ chéo kiểm lại (25 AC):** P1 = AC-01, 02, 03, 04, 05, 06, 19, 20, 24, 25 (10) · P2 = AC-07, 08, 09, 10, 11, 16, 22, 23 (8) · P3 = AC-12, 13, 14, 15, 17, 18, 21 (7) → 25/25. BR: P1 = 01, 02, 03, 04, 05, 15 · P2 = 06, 07, 08 · P3 = 09, 10, 11, 12, 13, 14 → 15/15. NR: P1 = 01, 02 · P2 = 03, 04, 05 · P3 = 06, 07; CR-01 ở P2.

**Quy tắc chung cho writer (cả 3 part):**
1. Trace BR/AC/NR theo mã doc (ví dụ `AC-05[2], BR-05`); case dựa GA ghi `GA-nn` sau BR/AC; Expected đánh số theo bước của Steps; cột Error Code để trống.
2. Quy tắc nằm trong BR/bảng mà không có AC riêng → nhóm A, Expected khẳng định đúng chữ doc; nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được (biên cửa sổ thấp, vùng chọn hỗn hợp, exploratory, a11y).
3. Chỉ dùng giá trị v1.0.1: Rất lớn 20 · Lớn 18 · Trung bình 15 (mặc định) · Nhỏ 13 (đo px — GA-01); bỏ qua mọi số gạch ngang (27/24/20/17 pt). Popover chỉ hiển thị tên, không hiển thị giá trị.
4. Mức thụt lề đo bằng DevTools: 0/16/32/48/64/80 px (GA-07); đoạn nhiều dòng tạo bằng Shift+Enter. Chiều cao mở rộng chấp nhận 0,62–0,72 (GA-02).
5. Không độn case: mỗi case có lý do riêng; vế [n] khác kênh (icon / phím tắt) tách case. Không viết case cho Out of scope (ZDD:40–41), "Bỏ màu" tooltip, trạng thái mặc định/F5, Firefox/Mac.
6. Case dài-hơn-vùng phải chuẩn bị dữ liệu ≤ 2.000 ký tự (tránh tách tin CR-004), nêu rõ seed SD-0n ở Precondition.
7. Case `Chờ Q-nn`: viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". Không đánh `Chờ` cho phần đã có GA.
8. Không đọc/nạp danh sách cấm brief §5; không sửa file wiki chung; không commit.

## Lịch sử
- 17/12/2026 đồng bộ metadata sau Phase 3/8 (status → Approved; mục 7 trỏ file case chính 120 case + part cũ/ID-MAP; Chờ thực tế 21 (nhóm B); Q-13…Q-17; seed cụ thể hoá + dữ liệu ngoài seed). Không đổi phạm vi / chiến lược.
