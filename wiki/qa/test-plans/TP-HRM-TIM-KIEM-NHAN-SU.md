---
id: TP-HRM-TIM-KIEM-NHAN-SU
feature: HRM-TIM-KIEM-NHAN-SU   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng feature id kebab, mã case TKNS
createdBy: QA
createdAt: 2026-12-17
status: Approved (design xong, review 91.33 pass 17/12)          # Draft | Ready | Executing | Signed-off
---

# TP-HRM-TIM-KIEM-NHAN-SU: Test Plan — [HRM] Tối ưu tìm kiếm Danh sách Nhân sự (CR-NS-01)

> Phase 2 (qa-test-planner), run /qa-orchestrator OUTLINE-1712, đợt 1, dòng H3.
> Nguồn AC/BR = `tailieu/outline-2026-12-17/[HRM]_Tối ưu tìm kiếm Danh sách Nhân sự.md` (trích `HTK:<dòng>`), đã đánh mã sẵn **BR-01…BR-07, AC-01…AC-14** (dùng nguyên mã, không gán mới). `UI-1…UI-4` không có mã trong tài liệu → Trace ghi `UI` kèm dòng (HTK:160-163).
> Intake: `wiki/qa/intake/INTAKE-HRM-TIM-KIEM-NHAN-SU.md` (lane normal, 21 Q = 13 từ intake §8 + Q-14…Q-21 bổ sung ở Phase 3, GA-01…GA-06). **Kết quả design (17/12):** file case chính `wiki/qa/test-cases/HRM-TIM-KIEM-NHAN-SU.md` — 130 case (nhóm A `[TKNS_001]`–`[TKNS_109]` = 109, nhóm B `[TKNS_110]`–`[TKNS_130]` = 21), review `wiki/qa/reviews/REVIEW-HRM-TIM-KIEM-NHAN-SU.md` 91.33 pass. Brief: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`.
> Tài liệu **Status Draft**, wireframe (HTK:165) và ảnh không có trong repo → kỳ vọng UI chỉ theo chữ tài liệu.
> Không có FEAT → không tick §4.4. Automation chưa cấu hình → chỉ design (Phase 4/5 bỏ qua).

## 1. Scope
- **In scope (QA black-box):** acceptance theo 14 AC / 7 BR · system (từ khóa × bộ lọc × sắp xếp × phân trang × chế độ xem, hai màn) · e2e nhẹ (UI ↔ API chung) · regression hai màn khi không có từ khóa · exploratory ngắn (gõ nhanh, tên lạ) · perf-smoke.
  - Màn **Danh sách nhân sự** (3 chế độ Lưới / Danh sách / Bảng) và màn **Nghỉ phép nhân sự** (dùng chung API) — HTK:29.
  - Việc cần đo: chuẩn hóa từ khóa, 5 trường tìm, mức khớp 1-5 (một từ), nhóm cụm 1-3 (nhiều từ), đúng dấu, A–Z + tie-break, quyền/bộ lọc áp **trước** xếp hạng, xếp hạng **trước** phân trang, trang 1 khi đổi điều kiện, trạng thái rỗng/lỗi/gõ nhanh.
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu, HTK:33):** thay đổi hồ sơ, cấp/đổi quyền xem, tìm kiếm ở màn hình khác. Quyền xem chỉ là **điều kiện lọc** (không verify việc cấp quyền).
- **FEAT:** (không có FEAT) HRM-TIM-KIEM-NHAN-SU — CR-NS-01: ô tìm nhân sự ưu tiên khớp họ tên (4 mức) rồi email/mã/chức vụ/phòng ban, cụm nhiều từ gõ dở ở từ cuối, đúng dấu rồi A–Z, cùng logic cho Danh sách nhân sự và Nghỉ phép nhân sự.

## 2. Test types áp dụng
| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | Mỗi AC-01…AC-14 ≥ 1 case; quy tắc BR không có AC riêng → nhóm A, Trace ghi BR (intake §2.2). Dùng decision table mức 1-5 × nhóm cụm 1-3 × đúng dấu × A–Z |
| System / E2E | ✅ | System: trạng thái từ khóa × lọc × sắp xếp × phân trang × chế độ xem (BR-06). E2E nhẹ UI ↔ API chung ở hai màn (AC-11), không cross-service |
| Regression | ✅ | Cờ `regression-scope`: bộ lọc / sắp xếp / phân trang / số dòng / 3 chế độ xem / tổng số của **cả hai màn khi không có từ khóa**; khôi phục lựa chọn sắp xếp sau khi xóa từ khóa. Màn Nghỉ phép: smoke chức năng ngoài tìm kiếm |
| Exploratory | ✅ | Ngắn (cờ `flaky-risk`): gõ nhanh, tên lạ, tổ hợp nhiều trường. Ghi charter trong P4 |
| Accessibility (a11y) | ☐ | Lane normal, UI chỉ thêm nhãn Phù hợp nhất + khóa sắp xếp. Chỉ thêm 1-2 case nhóm B nếu BA xác nhận Q-10 |
| Perf-smoke | ✅ | Smoke: xếp hạng toàn bộ trước phân trang trên tập lớn + gõ nhanh. **Không đặt ngưỡng** (không có SLA, Q-12) |

**Chiến lược thiết kế (cho writer):** (1) decision table BR-03 mức 1-5 và BR-04 nhóm 1-3 → mỗi ô ≥ 1 case, không độn; (2) mỗi ví dụ HTK:131-135 → 1 case nhóm A trên **seed chuẩn** (§3.2); (3) boundary: tên 1 từ / 2 từ / nhiều từ, tên trống, tên = email; (4) pairwise không cần — dùng case rời cho từng quy tắc; (5) security: kết quả **và tổng số** không lộ người ngoài quyền/bộ lọc (không viết payload nguyên dạng).

## 3. Môi trường + dữ liệu
- **Env:** web HRM `*.gopany.test` (brief §1; repo không có `projectConfig.qa.environments`). Run chính = môi trường test của team (không dùng env **work** của khách Mingi). Module Nhân sự → **Danh sách nhân sự** và **Nghỉ phép nhân sự**.
- **Automation:** chưa cấu hình (Playwright/REST-assured/Karate không dùng ở run này). Evidence khi execute: ảnh chụp danh sách kết quả kèm từ khóa + bộ lọc + trang hiện tại; với case gõ nhanh/lỗi: ghi lại bước throttling.
- **Tenant:** tài liệu không đặt cô lập tenant là điều kiện đúng-sai (intake: không có `multi-tenant-isolation`) → dữ liệu seed nằm trong **một workspace test duy nhất**; "quyền xem" xét theo tài khoản trong workspace đó.

### 3.1 Tài khoản
| Mã TK | Vai | Dùng cho |
|---|---|---|
| TK-ADMIN | Admin Workspace (xem toàn bộ) | Baseline, mọi case chức năng (HTK:184) |
| TK-QL | Quản lý | Đối chiếu quyền (HTK:184) |
| TK-HCNS | Hành chính nhân sự | Đối chiếu quyền (HTK:184) |
| TK-HEP | Có quyền xem **hẹp hơn** (vd chỉ thấy Phòng Kinh doanh, nếu hệ thống cấu hình được theo phòng ban) | Test rò rỉ qua kết quả + tổng số. Phạm vi cụ thể ghi vào Pre-condition theo hành vi hiện hành (GA-06); ma trận tuyệt đối `Chờ Q-02` |
| TK-NOPERM | Không có quyền vào màn | Negative truy cập (chỉ ghi nhận hành vi hiện hành, không verify cấp quyền) |

### 3.2 Bộ seed chuẩn "TKNS-SEED" (dùng chung cho **mọi** part)
Tên người là **dữ liệu giả** (không dùng dữ liệu khách Mingi). Hồ sơ nạp theo thứ tự `SD-nn` tăng dần → thứ tự tạo = ID tăng dần (proxy cho tie-break "ID nhân sự tăng dần", Q-11). Email mặc định `tkns.sdNN@seed.test` (bắt đầu bằng "tkns" — **không dùng từ khóa bắt đầu bằng "tk"**). Mọi hồ sơ trạng thái Đang làm việc trừ khi ghi khác. Mọi hồ sơ có đủ 5 trường; chức vụ/phòng ban trong cột "CV / PB".

**Nguyên tắc vùng từ khóa:** các nhóm dưới đây được dựng để **một từ khóa chỉ chạm đúng nhóm của nó** (đã rà: không hồ sơ nào ngoài nhóm có từ tên/họ/đệm/email/mã/chức vụ/phòng ban bắt đầu bằng cùng tiền tố). Writer **không tự thêm/sửa hồ sơ seed** — cần thêm thì báo orchestrator để bổ sung vào TP (tránh làm lệch kết quả của part khác). Từ khóa ngoài danh sách §3.3 phải tự rà lại với toàn bộ seed trước khi viết Expected.

| Mã | Tên hiển thị | Mã NS | CV / PB | Ghi chú / vai trò trong test |
|---|---|---|---|---|
| **Nhóm AN** | | | | |
| SD-01 | Đỗ Văn An | NV011 | Nhân viên / P. Kinh doanh | "An" mức 1 |
| SD-02 | Nguyễn Văn Anh | NV012 | Nhân viên / P. Kinh doanh | mức 2 |
| SD-03 | Trần An Bình | NV013 | Nhân viên / P. Hành chính | mức 3 (đệm trùng) |
| SD-04 | Lê Anh Tú | NV014 | Nhân viên / P. Công nghệ | mức 4 (đệm bắt đầu bằng) |
| SD-05 | `anbeohust19@gmail.com` (tên hiển thị = email) | NV015 | Nhân viên / P. Công nghệ | email = `anbeohust19@gmail.com`; mức 5; AC-05 |
| SD-06 | Hoàng Thị Lan | NV016 | Nhân viên / P. Hành chính | bẫy "Lan" (an giữa từ) |
| SD-07 | Phan Văn Hùng | NV017 | Nhân viên / P. Kinh doanh | bẫy "Phan"/"Văn" |
| **Nhóm YẾN + cụm Hải** | | | | |
| SD-08 | Lê Thị Yến | NV021 | Nhân viên / P. Hành chính | |
| SD-09 | Nguyễn Thị Hải Yến | NV022 | Nhân viên / P. Hành chính | |
| SD-10 | Phạm Thị Yên | NV023 | Nhân viên / P. Hành chính | khác dấu Yên |
| SD-11 | Trần Yến Nhi | NV024 | Nhân viên / P. Hành chính | đệm = Yến |
| SD-12 | Nguyễn Thị Thơm | NV025 | Nhân viên / P. Hành chính | email `thomnguyen@seed.test`; bẫy họ Nguyễn / email (HTK:85) |
| SD-13 | Lê Hải Yên | NV031 | Nhân viên / P. Hành chính | |
| SD-14 | Trần Hải Yến Nhi | NV032 | Nhân viên / P. Hành chính | cụm "Hải Yến" nằm trước từ cuối |
| SD-15 | Nguyễn Hải Minh Yến | NV033 | Nhân viên / P. Hành chính | "Hải y" KHÔNG khớp (Hải … Minh … Yến) |
| **Nhóm MÃ** | | | | |
| SD-16 | Đinh Mai Chi | **NV001** | Nhân viên / P. Công nghệ | "nv00" |
| SD-17 | Vũ Quốc Bảo | **NV002** | Nhân viên / P. Công nghệ | "nv00"; tên chính Bảo < Chi → xếp trước SD-16 dù mã lớn hơn (chứng minh sort theo tên, không theo mã) |
| SD-18 | Cao Minh Khải | NV100 | Nhân viên / P. Công nghệ | mã KHÔNG bắt đầu bằng "nv00" |
| SD-19 *(tùy chọn)* | Bùi Thanh Hà | HRNV001 | Nhân viên / P. Công nghệ | mã chứa "nv00" ở giữa, không bắt đầu → không khớp; chỉ dùng nếu hệ thống cho nhập mã dạng này |
| **Nhóm KẾ TOÁN** | | | | |
| SD-20 | Mai Thu Hương | NV041 | Kế toán viên / Phòng Kế toán | khớp cả chức vụ + phòng |
| SD-21 | Lâm Quốc Tuấn | NV042 | Trưởng phòng / Phòng Kế toán | khớp phòng |
| SD-22 | Trịnh Kế Toán | NV043 | Chuyên viên / P. Hành chính | **tên tự dựng** để có "họ tên khớp cụm" (HTK:134) — dùng cho case `Chờ Q-13(a)` |
| SD-23 | Ngô Thanh Huyền | NV044 | Chuyên viên kế toán tổng hợp / Phòng Tài chính | chức vụ nhiều từ; chỉ khớp chức vụ |
| SD-24 *(tùy chọn)* | Võ Thành Long | NV045 | CV: Nhân viên + Chuyên viên pháp chế · PB: Phòng Vận hành + Phòng Pháp chế | nhiều chức vụ/phòng ban (GA-05); từ khóa riêng "Pháp chế"/"Vận hành"; chỉ dùng nếu hệ thống cho gán nhiều giá trị |
| **Nhóm ĐẠT (sort phụ)** | | | | |
| SD-30 | Trần Văn Đạt | NV051 | Nhân viên / P. Kinh doanh | |
| SD-31 | Lê Minh Đạt | NV052 | Nhân viên / P. Kinh doanh | |
| SD-32 | Lê Văn Đạt | NV053 | Nhân viên / P. Kinh doanh | trùng họ+đệm+tên với SD-33 |
| SD-33 | Lê Văn Đạt | NV054 | Nhân viên / P. Kinh doanh | trùng hết SD-32, khác ID/mã/email (tạo sau) |
| SD-34 | Đạt | NV055 | Nhân viên / P. Kinh doanh | tên **1 từ** |
| SD-35 | Phạm Đạt | NV056 | Nhân viên / P. Kinh doanh | tên 2 từ |
| SD-36 | Lê Đạt | NV057 | Nhân viên / P. Kinh doanh | 2 từ, đệm trống vs SD-31 |
| SD-37 | *(tên trống)* | NV063 | Nhân viên / P. Kinh doanh | email `datnoname@seed.test`; khớp qua email (BR-02 HTK:63) |
| SD-38 | `datminh@seed.test` (tên hiển thị = email) | NV061 | Nhân viên / P. Kinh doanh | email = tên hiển thị |
| SD-39 | `datvan@seed.test` (tên hiển thị = email) | NV062 | Nhân viên / P. Kinh doanh | email = tên hiển thị |
| **Nhóm LINH (quyền / bộ lọc / trạng thái)** | | | | |
| SD-41 | Phạm Thùy Linh | NV071 | Nhân viên / P. Kinh doanh | |
| SD-42 | Trương Mỹ Linh | NV072 | Nhân viên / P. Hành chính | |
| SD-43 | Bùi Gia Linh | NV073 | Nhân viên / P. Kinh doanh | **trạng thái Nghỉ việc** (kỳ vọng ẩn/hiện theo mặc định của màn — GA-06) |
| SD-44 | Đoàn Khánh Linh | NV074 | Nhân viên / P. Công nghệ | ngoài phạm vi TK-HEP (nếu cấu hình được) |
| **Nhóm NAM (phân trang, AC-10)** | | | | |
| SD-60 | Vũ Hoài Nam | NV201 | Nhân viên / P. Kinh doanh | mức 1, họ cuối bảng chữ cái |
| SD-61 | Vương Quốc Nam | NV202 | Nhân viên / P. Kinh doanh | mức 1 |
| SD-62 | Võ Thành Nam | NV203 | Nhân viên / P. Kinh doanh | mức 1 |
| SD-63…SD-104 | `<Họ> Nam <Tên>` — 14 họ × 3 tên = 42 hồ sơ | NV204…NV245 | Nhân viên; SD-63…83 (21) = P. Kinh doanh, SD-84…104 (21) = P. Công nghệ | mức 3 (đệm "Nam"); họ theo thứ tự: Bạch, Bùi, Cao, Chu, Dương, Đào, Đinh, Đỗ, Hà, Hồ, Huỳnh, Lâm, Lý, Mai · tên chính: Cường, Dũng, Hùng (duyệt họ trong vòng ngoài, tên trong vòng trong theo thứ tự tạo) · **⚠ Q-15 (17/12):** thứ tự họ ở hàng này (Dương < Đào < Đinh < Đỗ) theo quy ước so A–Z "đ/ư… là chữ cái riêng ngay ở lần so đầu" (cách 2), trong khi hàng `Kế toán` ở §3.3 (Hương < Huyền) theo quy ước "so chữ cái gốc trước" (cách 1) → **hai hàng dùng hai quy ước so chữ có dấu khác nhau**, chờ BA chốt Q-15; **chưa sửa giá trị** ở TP (case `[TKNS_068]`, `[TKNS_075]`, `[TKNS_079]`, `[TKNS_080]`, `[TKNS_082]` đã ghi `Chờ Q-15` cho vế này) |
| **Nhóm ký tự đặc biệt (nhóm B, Q-08)** | | | | |
| SD-50 *(tùy chọn)* | Nguyễn Văn A-B | NV081 | Nhân viên / P. Hành chính | dấu gạch trong tên; chỉ dùng nếu hệ thống cho nhập |

**Quy mô:** ~66 hồ sơ cố định (~60 + SD-ĐX1…ĐX6; không kể tùy chọn). Từ khóa ký tự đặc biệt (phần trăm, gạch dưới, gạch chéo ngược…) không cần hồ sơ riêng: kỳ vọng "không trả cả danh sách" vì không hồ sơ nào chứa ký tự đó → `Chờ Q-08`. Seed bổ sung SD-ĐX1…ĐX6 (Hồng duyệt 17/12): xem §3.2A. Seed đề xuất còn chờ SD-ĐX7/8 (chờ BA chốt Q-06(a), không nằm trong số ~66): xem §3.3A.

### 3.3 Thứ tự kỳ vọng chuẩn trên **toàn seed** (đã tự kiểm theo BR-03/04/05, GA-01…GA-04)
> Ví dụ HTK:129-135 chỉ xét "các hồ sơ được liệt kê" → **thứ tự tương đối** của các hồ sơ ví dụ đúng như tài liệu; hồ sơ seed khác (vd SD-13…15 khi tìm Yến) xen vào như bảng dưới. Writer thấy mâu thuẫn với BR → báo orchestrator, **không tự sửa bảng**.

| Từ khóa | Thứ tự kỳ vọng (toàn seed, trang 1 đủ chứa) | Căn cứ |
|---|---|---|
| `An` | SD-01 → SD-02 → SD-03 → SD-04 → SD-05 (đúng 5 hồ sơ; SD-06, SD-07 không có) | M1→M5, HTK:131, AC-01, AC-05 |
| `Yến` | SD-08 → SD-15 → SD-09 → SD-13 → SD-10 → SD-14 → SD-11 (SD-12 loại) | M1 đúng dấu (Lê < Nguyễn; "Hải Minh" < "Thị Hải") → M1 khác dấu (Lê < Phạm) → M3 (đệm "Hải Yến" < "Yến"), GA-03. Tương đối: SD-08 < SD-09 < SD-10 < SD-11 khớp HTK:132 |
| `yen` (không dấu) | SD-08, SD-09, SD-10, SD-13, SD-15 cùng M1, bỏ bước đúng dấu → A–Z theo tên chính (Yên < Yến, GA-03) → họ → đệm; sau đó M3 SD-14, SD-11 | AC-08, BR-05 HTK:107 — writer tự suy thứ tự chi tiết, ghi `Chờ Q-07` nếu chạm cặp thanh điệu ngoài ví dụ |
| `nv00` | SD-17 → SD-16 (SD-18, SD-19 không có) | M5 mã, A–Z tên chính Bảo < Chi, HTK:133 |
| `Kế toán` | SD-22 (nhóm 1) → SD-20 → SD-23 → SD-21 (nhóm 3, A–Z tên chính Hương < Huyền < Tuấn) | BR-04 N1/N3, AC-04, HTK:134, Q-13 · **⚠ Q-15 (17/12):** thứ tự Hương < Huyền ở hàng này theo quy ước "so chữ cái gốc trước" (cách 1), còn hàng nhóm NAM ở §3.2 (`TP:106`) theo "đ/ư… là chữ cái riêng" (cách 2) → hai quy ước so chữ có dấu khác nhau, chờ Q-15; **chưa sửa giá trị** (cách 2 sẽ cho Huyền → Hương; case `[TKNS_023]`, `[TKNS_027]` đã ghi `Chờ Q-15` cho vế này) |
| `Hải y` | SD-13 → SD-09 → SD-14 (SD-15 loại) | N1 (Yên < Yến, A–Z) → N2, AC-06, HTK:135 |
| `Hải Yến` | SD-09 → SD-13 → SD-14 | N1 đúng dấu → N1 khác dấu → N2, AC-07, GA-04 |
| `Đạt` / `dat` | SD-34 → SD-36 → SD-31 → SD-32 → SD-33 → SD-35 → SD-30 (M1), rồi M5 email/tên trống: SD-37, SD-38, SD-39 (SD-38 < SD-39; vị trí SD-37 so với SD-38/39 = `Chờ Q-06(b)`) | BR-05 A–Z, thành phần trống trước (HTK:108), trùng hết → ID tăng (SD-32 < SD-33), AC-09, Đ→d (HTK:49) |
| `Linh` | Theo baseline TK-ADMIN không từ khóa (GA-06): SD-43 (nếu màn hiện Nghỉ việc) → SD-44 → SD-41 → SD-42 (A–Z họ: Bùi < Đoàn < Phạm < Trương) | BR-01 HTK:51, BR-06 HTK:115-116 |
| `Nam` | SD-62 → SD-60 → SD-61 (M1, A–Z họ: Võ < Vũ < Vương) → rồi 42 hồ sơ M3 theo tên chính Cường → Dũng → Hùng, trong mỗi tên theo họ A–Z. **Tổng = 45** (lọc P. Kinh doanh = 24; P. Công nghệ = 21) | AC-10, BR-06 HTK:116-117 |
| `Kim Ngân` *(seed duyệt 17/12)* | SD-ĐX3 (nhóm 1) → SD-ĐX2 (nhóm 2, xuất hiện 1 lần dù khớp cả phòng ban) → SD-ĐX4 (nhóm 3); đúng 3 hồ sơ | BR-04 N1/N2/N3, HTK:100 "chọn vị trí tốt nhất" — nếu SD-ĐX2 bị xếp theo phòng ban thì đứng sau SD-ĐX4 (A–Z Khoa < Phúc) |
| `Hòa` *(seed duyệt 17/12)* | SD-ĐX5 → SD-ĐX6 (mức 3; SD-ĐX5 có một phần khớp đúng dấu) → SD-06 → SD-60 (mức 4, A–Z tên chính Lan < Nam); đúng 4 hồ sơ | BR-05 HTK:107, BR-03(M3)/(M4) |
| `Hoa` (không dấu) *(seed duyệt 17/12)* | SD-ĐX6 → SD-ĐX5 (bỏ bước đúng dấu; cùng tên chính, cùng họ → đệm Diệp < Hòa) → SD-06 → SD-60; đúng 4 hồ sơ | BR-05 HTK:106-107 |

*Lưu ý A–Z họ Võ / Vũ / Vương (GA-03):* "vo" < "vu" < "vuong" → `Nam` mức 1 = SD-62 → SD-60 → SD-61.

**Chuẩn bị phân trang (AC-10):** gọi P = số dòng/trang **nhỏ nhất** của màn (quan sát, ghi Pre-condition). Với 45 hồ sơ "Nam": P=10 → 5 trang, P=20 → 3 trang. Trước khi gõ từ khóa, chọn sắp xếp A–Z theo tên để 3 hồ sơ mức 1 (họ Võ/Vũ/Vương) nằm **trang cuối** → sau khi gõ "Nam" phải lên **đầu trang 1** (chứng minh xếp hạng trước phân trang). Nếu mặc định của màn khác, writer ghi lựa chọn sắp xếp ở Pre-condition theo quan sát.

### 3.2A Seed chính thức bổ sung — SD-ĐX1…ĐX6 (Hồng duyệt 17/12)

> **Thuộc bộ TKNS-SEED §3.2** (seed chính thức, cùng quy tắc §3.2: dữ liệu giả, trạng thái Đang làm việc, đủ 5 trường). Đặt thành mục riêng sau §3.3 thay vì chèn vào bảng §3.2 để **giữ nguyên số dòng `TP:106`, `TP:121`** mà file case, intake và review đang trích. Chuyển từ §3.3A sang theo quyết định Hồng 17/12 (brief `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` §7); SD-ĐX7/8 vẫn ở §3.3A.

| Mã | Tên hiển thị | Mã NS | CV / PB | Ghi chú / vai trò trong test |
|---|---|---|---|---|
| SD-ĐX1 | "Hồ Quý Xuân" — tên **lưu** "Hồ" + 2 khoảng trắng + "Quý" + 3 khoảng trắng + "Xuân" + 1 khoảng trắng cuối | NV999 | Nhân viên / P. Hành chính | email `tkns.sdx1@seed.test`; tên hồ sơ lưu có khoảng trắng thừa (nhóm B, Q-08) → `[TKNS_121]` |
| SD-ĐX2 | Kim Ngân Phúc | NV991 | Nhân viên / **Phòng Kim Ngân** | email `tkns.sdx2@seed.test`; cụm "Kim Ngân" vừa nằm trước từ cuối họ tên (nhóm 2) vừa khớp phòng ban (nhóm 3) — BR-04 HTK:100 → `[TKNS_108]` |
| SD-ĐX3 | Lò Kim Ngân | NV992 | Nhân viên / P. Hành chính | email `tkns.sdx3@seed.test`; đối chứng nhóm 1 (cụm đến từ cuối) cho SD-ĐX2 → `[TKNS_108]` |
| SD-ĐX4 | Âu Minh Khoa | NV993 | Nhân viên / **Phòng Kim Ngân** | email `tkns.sdx4@seed.test`; đối chứng nhóm 3 (chỉ khớp phòng ban) cho SD-ĐX2 → `[TKNS_108]` |
| SD-ĐX5 | Hoa Hòa Khánh | NV994 | Nhân viên / P. Hành chính | email `tkns.sdx5@seed.test`; tên đệm "Hòa" nhập cùng dạng với từ khóa (dấu huyền trên "o"); họ "Hoa" (khác dấu) + đệm "Hòa" (đúng dấu) cùng mức 3 — BR-05 HTK:107 → `[TKNS_109]` |
| SD-ĐX6 | Hoa Diệp Khánh | NV995 | Nhân viên / P. Hành chính | email `tkns.sdx6@seed.test`; đối chứng: chỉ họ "Hoa" khớp khác dấu, mức 3 → `[TKNS_109]` |

*Nhóm bổ sung 17/12:* giữ mã đề xuất `SD-ĐXn` (không gán số SD mới) để khớp case `[TKNS_108]`, `[TKNS_109]`, `[TKNS_121]`. Nạp **sau** SD-104 (và hồ sơ tùy chọn), theo thứ tự SD-ĐX1 → SD-ĐX6. Cần tạo phòng ban mới "Phòng Kim Ngân" (không thuộc P. Kinh doanh / P. Công nghệ → không đổi tổng "Nam" và phạm vi TK-HEP). Planner rà lại 17/12 với toàn seed + mọi từ khóa trong cột Data của file case: SD-ĐX1…ĐX6 chỉ đổi kết quả của các từ khóa mới `Kim Ngân`, `Hòa`/`Hoa`, `Quý Xuân`/`Xuân`; mọi hàng §3.3 cũ giữ nguyên.

### 3.3A Seed đề xuất còn chờ (SD-ĐX7/8 — chờ BA chốt Q-06(a))

> Bổ sung 17/12 từ mục "Đề xuất bổ sung seed" của file case chính. **Hồng duyệt 17/12 SD-ĐX1…ĐX6 → đã chuyển vào seed chính thức** §3.2A (thuộc TKNS-SEED §3.2, giữ mã `SD-ĐXn`) và §3.3 (hàng `Kim Ngân`, `Hòa`, `Hoa`). Mục này **chỉ còn SD-ĐX7/8**: **CHƯA thuộc seed chính thức §3.2**, không đưa vào số "~66 hồ sơ"; chỉ nạp sau khi BA chốt Q-06(a) và planner đưa vào §3.2. Case cần seed này (`[TKNS_107]`) chưa chạy được trước đó (ghi NA + lý do). Mã nhân sự NV99x; email mặc định `tkns.<mã đề xuất>@seed.test`. Kỳ vọng dự kiến dưới đây chỉ để planner rà lại, không thay §3.3.

| Mã đề xuất | Hồ sơ (tên hiển thị · mã · CV / PB) | Phục vụ | Case | Trạng thái |
|---|---|---|---|---|
| SD-ĐX7 | hồ sơ tên hiển thị là email `kietdup@seed.test` · NV996 · Nhân viên / P. Hành chính | BR-02 HTK:64 "giữ các hồ sơ trùng tên thành bản ghi riêng" theo nghĩa trùng tên hiển thị email (Q-06(a)); email lưu trùng nếu hệ thống cho phép, không thì email lưu khác nhau (tên hiển thị vẫn trùng). **Chỉ thêm sau khi BA chốt Q-06(a)** | `[TKNS_107]` | Chờ BA chốt Q-06(a) |
| SD-ĐX8 | hồ sơ thứ hai cùng tên hiển thị `kietdup@seed.test` · NV997 · Nhân viên / P. Hành chính | Cặp với SD-ĐX7 | `[TKNS_107]` | Chờ BA chốt Q-06(a) |

**Ràng buộc tiền tố từ khóa cho mọi seed thêm** (để không làm lệch Expected hiện có; nguồn: file case, mục "Đề xuất bổ sung seed"):
- Không có từ nào (họ, đệm, tên, chức vụ, phòng ban) hay email / mã bắt đầu bằng `th`, `ye`, `toan`, `chuy`, `vu`, `tai`, `tong`.
- Không bắt đầu bằng các tiền tố từ khóa khác đang dùng với số kết quả cố định: `an`, `y`, `hai`, `ha` (đi liền một từ bắt đầu bằng `yen`), `van`, `dat`, `nam`, `linh`, `bao`, `pham`, `ke`, `phap`, `truong`, `thom`, `zq`, `anbeohust`, `datnoname`, `hoa`, `kim`, `kietdup` (từ khóa của `[TKNS_107]`–`[TKNS_109]`; `hoa` đã khớp sẵn SD-06 "Hoàng Thị Lan" và SD-60 "Vũ Hoài Nam" ở mức 4); mã không bắt đầu bằng `nv0`, `nv1`; email chỉ bắt đầu bằng `tk` khi theo mẫu `tkns.*`. Không có cụm "Phòng Kế…", "Hải Minh", "Kế toán".
- Không thêm hồ sơ vào P. Kinh doanh / P. Công nghệ (tổng "Nam" 24 / 21 và phạm vi TK-HEP đang cố định).
- ĐX1…ĐX8 đã được writer rà theo các ràng buộc trên; ĐX2…ĐX8 chỉ đổi kết quả của các từ khóa mới `Kim Ngân`, `Hòa`/`Hoa`, `kietdup`. ĐX1…ĐX6 planner đã rà lại 17/12 với toàn seed trước khi đưa vào §3.2 (xem ghi chú dưới bảng §3.2A); ĐX7/8 rà lại khi BA chốt Q-06(a), trước khi đưa vào §3.2.

### 3.4 Công cụ
DevTools throttling (trễ không đều giữa hai request: từ khóa cũ phản hồi sau từ khóa mới — BR-07), chặn request / offline (tạo lỗi). Ghi rõ các bước tạo trễ trong Steps (cờ `flaky-risk`).

## 4. Entry / Exit criteria
- **Entry (execution):** không có FEAT/`deps.qa` → thay bằng: (1) bản CR-NS-01 đã deploy lên `*.gopany.test`; (2) bộ seed TKNS-SEED (§3.2 + §3.2A) đã nạp + xác nhận số lượng (~66 hồ sơ = ~60 + SD-ĐX1…ĐX6 Hồng duyệt 17/12); (3) đủ tài khoản §3.1; (4) màn Nghỉ phép nhân sự truy cập được (nếu chưa → phần Nghỉ phép giữ `Chờ Q-01`). Test-DESIGN (plan/case) shift-left theo quyết định Hồng 17/12, **không chờ** Q chặn một phần.
- **Exit (sign-off):** (brief không cấu hình `projectConfig.qa.exitCriteria` → dùng mặc định template)
  - AC coverage = 100% (AC-01…AC-14, mỗi AC ≥ 1 case; case `Chờ Q-nn` ghi "KHÔNG tính phủ")
  - 7/7 BR có ≥ 1 case; mọi ví dụ HTK:131-135 có case riêng
  - Blocking severity pass 100%; open critical defects = 0
  - Evidence đầy đủ cho mọi case pass (ảnh thứ tự kết quả)
  - Case `Chờ Q-nn` được liệt kê trong báo cáo, chốt lại sau khi BA trả lời

## 5. Rủi ro / lane
- **Lane:** `normal` (RISK_LANES § QA). Test depth = Happy / Edge / Error phủ đủ mọi AC.
- **Hard gates chạm:** **không có** (0 hard gate; Hồng chốt giữ theo intake, brief §7.5 không liệt kê H3).
- **Flag mềm → ảnh hưởng test focus:**
  - `security-test` (mềm): kết quả **và tổng số** chỉ gồm người được xem; quyền/bộ lọc áp trước ranking + phân trang → P3 có case TK-HEP / trạng thái / bộ lọc, đối chiếu baseline không từ khóa (GA-06).
  - `regression-scope`: hai màn dùng chung API → regression không-từ-khóa ở P3/P4.
  - `flaky-risk`: gõ nhanh (AC-14), tie-break ổn định (AC-09) → lặp ≥ 3 lần cùng từ khóa, ghi bước throttling.
- **Rủi ro khác:** tổ hợp quy tắc lớn (5 mức × 3 nhóm × đúng dấu × A–Z × email-name) · ranking sau phân trang (chỉ lộ khi > 1 trang) · tài liệu Draft + deadline 30/12/2026 · màn Nghỉ phép chưa được mô tả (Q-01) · không có wireframe (Q-10).
- **Câu hỏi mở (21 Q = 13 intake + 8 Phase 3, 0 chặn toàn cục):** chặn một phần Q-01, 02, 03, 04, 06, 08, 10 (case `Chờ Q-nn`); không chặn Q-05, 07, 09, 11, 12, 13 (đã có GA/Note). GA-01…GA-06 đã được Hồng duyệt (brief §7.2) → Expected viết như khẳng định, Trace ghi `GA-nn`.
- **Q bổ sung Phase 3 (Q-14…Q-21, nguồn: bảng "Câu hỏi cần chốt" của file case chính, chi tiết ở intake §14):**
  - Q-14 (không chặn): trường hiển thị trong Lưới/Danh sách/Bảng; hồ sơ tên trống hiển thị gì — ảnh hưởng cách đối chiếu SD-37, SD-32/33.
  - **Q-15 (chặn một phần):** A–Z tiếng Việt khi có dấu phụ (u/ư, d/đ) — GA-03 chưa nói rõ; **TP §3.2 (`TP:106`) và §3.3 (`TP:121`) đang dùng hai quy ước khác nhau** → chờ BA, chưa sửa. Case `Chờ Q-15`: `[TKNS_023]`, `[TKNS_027]`, `[TKNS_068]`, `[TKNS_075]`, `[TKNS_079]`, `[TKNS_080]`, `[TKNS_082]`.
  - Q-16 (không chặn nhóm A): giữ từ khóa khi chuyển màn / tải lại trang → `[TKNS_110]` (nhóm B, ĐO & GHI).
  - Q-17 (không chặn, giả định): bộ lọc Phòng ban, sắp xếp A–Z/Z–A, ≥ 2 giá trị số dòng/trang — 20 case giả định, danh sách ở file case (Quy ước 6).
  - Q-18 (đã xử lý 17/12): SD-ĐX1 được Hồng duyệt 17/12, đã vào seed chính thức §3.2A → `[TKNS_121]` không còn thiếu seed (vẫn `Chờ Q-08` ở vế chuẩn hóa tên hồ sơ).
  - Q-19 (không chặn nhóm A): lỗi lúc đổi trang/bộ lọc → `[TKNS_128]`. Q-20 (không chặn nhóm A): cơ chế bỏ phản hồi cũ khi đổi bộ lọc/số dòng/trang/chế độ xem → `[TKNS_126]`. Q-21 (không chặn): phản hồi lỗi cũ về muộn không hiển thị → `[TKNS_102]`.

## 6. Liên kết
- Test cases: **file chính** `wiki/qa/test-cases/HRM-TIM-KIEM-NHAN-SU.md` — 130 case, nhóm A `[TKNS_001]`–`[TKNS_109]` (109), nhóm B `[TKNS_110]`–`[TKNS_130]` (21); `Chờ Q-nn` 39 case (A 23 / B 16); 1 case còn có điều kiện seed đề xuất (`[TKNS_107]`, SD-ĐX7/8 §3.3A, chờ BA chốt Q-06(a)); `[TKNS_108]`, `[TKNS_109]`, `[TKNS_121]` dùng seed SD-ĐX1…ĐX6 đã duyệt 17/12 (§3.2A). Part cũ giữ làm nguồn ở `wiki/qa/test-cases/_parts-HRM-TIM-KIEM-NHAN-SU/` (`HRM-TIM-KIEM-NHAN-SU-P1…P4.md`), bảng ID part → ID file chính ở `wiki/qa/test-cases/_parts-HRM-TIM-KIEM-NHAN-SU/ID-MAP.md`
- Review: `wiki/qa/reviews/REVIEW-HRM-TIM-KIEM-NHAN-SU.md` (91.33 pass, 17/12)
- Test runs: `wiki/qa/test-runs/HRM-TIM-KIEM-NHAN-SU_*.md`
- FEAT: không có (không có FEAT spine)
- Intake: `wiki/qa/intake/INTAKE-HRM-TIM-KIEM-NHAN-SU.md` · Brief: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`
- Nguồn: `tailieu/outline-2026-12-17/[HRM]_Tối ưu tìm kiếm Danh sách Nhân sự.md` (tiền tố `HTK:`)

## 7. Chia part cho writer (kế hoạch ban đầu — đã gộp, xem thực tế bên dưới)

> **Thực tế sau Phase 3/8 (17/12) — thay cho cột "Dải ID dành riêng" / "Ước" của bảng kế hoạch bên dưới:** 4 part đã gộp thành **file chính** `wiki/qa/test-cases/HRM-TIM-KIEM-NHAN-SU.md`, đánh số lại liên tục. **130 case: nhóm A `[TKNS_001]`–`[TKNS_109]` (109), nhóm B `[TKNS_110]`–`[TKNS_130]` (21).** Bảng ID cũ → mới: `_parts-HRM-TIM-KIEM-NHAN-SU/ID-MAP.md`. Không dùng dải 001–260 / dải dành riêng từng part nữa.
>
> | Part cũ | Số case part | ID gốc part | ID file chính |
> |---|---|---|---|
> | P1 | 32 A | 001–032 | `[TKNS_001]`–`[TKNS_032]` (giữ số) |
> | P2 | 30 A | 071–100 | `[TKNS_033]`–`[TKNS_062]` |
> | P3 | 31 A + 1 B | 141–172 | A `[TKNS_063]`–`[TKNS_093]`; B `[TKNS_110]` |
> | P4 | 13 A + 20 B | 211–243 | A `[TKNS_094]`–`[TKNS_106]`; B `[TKNS_111]`–`[TKNS_130]` |
> | Thêm sau review 17/12 (MF-2) | 3 A | — | `[TKNS_107]`–`[TKNS_109]` (lúc thêm: có điều kiện seed; từ 17/12 `[TKNS_108]`, `[TKNS_109]` dùng seed đã duyệt §3.2A, `[TKNS_107]` còn điều kiện seed §3.3A) |
>
> Số thực tế: nhóm A 109, nhóm B 21, tổng 130 (ước ban đầu ~127: A ~110, B ~17); `Chờ Q-nn`: A 23, B 16; giả định Q-17 khẳng định (không Chờ): 11 A.
>
> **Phần dưới là kế hoạch ban đầu**, giữ nguyên để truy vết — đừng dùng dải ID và số ước trong bảng này làm số thực.

> Trần ~55 case/part. Mã case `[TKNS_NNN]`, **mỗi part dùng đúng dải ID dành riêng** (không dùng chung dải; dải rộng hơn số ước để có dư địa, ID trống không sao — orchestrator quyết định có đánh lại số sau khi gộp hay không; nếu đánh lại phải cập nhật Trace). Tất cả part dùng **cùng bộ seed §3.2** và bảng thứ tự §3.3. Tách file theo part để ghi song song.

| Part | Phạm vi (BR / AC / vế) | Dải ID dành riêng | Ước | Seed dùng (xem §3.2) | GA / Q liên quan |
|---|---|---|---|---|---|
| **P1** — Chuẩn hóa, họ tên, từ khóa một từ | **BR-01** (5 trường tìm HTK:48; trim đầu/cuối, gộp khoảng trắng, hoa/thường, dấu, đ/Đ→d HTK:49; giữ bản có dấu để hiển thị HTK:50 — **không** gồm quyền/lọc HTK:51) · **BR-02** (tên chính/họ/đệm, 1 từ + 2 từ, tên = email, tên trống, khóa A–Z cả email, hồ sơ trùng giữ riêng) · **BR-03** (mức 1-5, một lần mỗi người ở mức tốt nhất, bảng trường mức 5, phủ định An≠Lan/Văn, Yến≠Nguyễn/email, người khớp họ tên giữ mức 1-4, mức 5 một nhóm) · AC-01, 02, 03, 04, 05, **AC-08 phần chuẩn hóa** (hoa/thường, khoảng trắng thừa, có/không dấu cùng tập khớp) · ví dụ HTK:131 (An), :132 (Yến), :133 (nv00), :134 (Kế toán) | **TKNS_001–070** | ~46 (BR-01 ~12 · BR-02 ~13 · BR-03 ~21) | SD-01…SD-12, SD-16…SD-18 (+19), SD-20…SD-23 (+24), SD-30, 34, 36…39 (tên trống/tên = email), SD-50 nếu dùng | GA-01, GA-02, GA-05; Q-05→GA-02, Q-09→GA-05. `Chờ`: Q-13(a) (case SD-22 "Kế toán" họ tên khớp cụm), Q-06(a) (nếu hệ thống cho hai hồ sơ cùng tên hiển thị = email; nếu không cho → ghi Note, không đánh Chờ). Q-13(b) viết theo chữ (chức vụ/phòng chỉ một nhóm). Nhóm B: không (Q-08 ở P4) |
| **P2** — Nhiều từ khóa, đúng dấu, A–Z | **BR-04** (liền nhau + đúng thứ tự + đầu từ; từ trước từ cuối nguyên từ, từ cuối nguyên từ/tiền tố; nhóm 1/2/3; Hải y ≠ Hải Minh Yến; chọn vị trí tốt nhất; chức vụ/phòng ban nhiều từ) · **BR-05** (mức → đúng dấu → A–Z; từ khóa có/không dấu; tiền tố đầu từ; một phần khớp đúng dấu là đủ; A–Z tên chính → họ → đệm; thành phần trống trước; trùng hết → ID tăng; đúng dấu không vượt mức, cụm cuối vẫn trước cụm giữa) · AC-02 (phần đúng dấu Yến/Yên), **AC-06, AC-07, AC-08 phần thứ tự đúng dấu, AC-09** · ví dụ HTK:135 (Hải y), HTK:137 (Hải Yến) | **TKNS_071–140** | ~34 (BR-04 ~16 · BR-05 ~18) | SD-08…SD-15 (cụm Hải/Yến), SD-20…SD-23 (chức vụ/phòng nhiều từ), SD-30…SD-39 (sort phụ, trống trước, trùng hết), SD-01…SD-05 (đúng dấu không vượt mức) | GA-03, GA-04; Q-07→GA-03, Q-04→GA-04. `Chờ`: Q-04(b) ("Hai Yến" trộn dấu), Q-04(c) (đúng dấu từ đầu, sai từ cuối), Q-06(b) (so A–Z chéo hồ sơ tên = email vs người thường: SD-37/38/39 với nhau), Q-07 (cặp thanh điệu ngoài ví dụ). Q-11 không chặn: case tie-break SD-32 vs SD-33 viết nhóm A, Note cách đo (Dev cung cấp ID hoặc thứ tự tạo) |
| **P3** — Màn hình, bộ lọc, quyền, phân trang, UI | **BR-06** (cùng logic hai màn; quyền/lọc riêng mỗi màn; thứ tự xử lý quyền/lọc → khớp → mức tốt nhất → đúng dấu + A–Z → phân trang; đổi từ khóa/bộ lọc/số dòng → trang 1; tổng sau lọc + tìm; có từ khóa → Phù hợp nhất; xóa/khoảng trắng thuần → trở lại; đổi Lưới/Danh sách/Bảng giữ điều kiện + thứ tự) · **BR-01 HTK:51** (chỉ trả người được xem, đúng trạng thái, bộ lọc) · **UI-1…UI-4** (HTK:160-163, Trace `UI`) · **AC-10, AC-11, AC-12, AC-13** · security-test mềm (rò rỉ qua kết quả + tổng số) · phần Nghỉ phép (AC-11, UI-4) | **TKNS_141–210** | ~30 (BR-06+UI ~26 gồm Nghỉ phép ~6-8 · quyền/trạng thái/lọc ~4-6) | Nhóm **NAM** (SD-60…SD-104, phân trang + lọc phòng ban), nhóm **LINH** (SD-41…SD-44, quyền/trạng thái), SD-01…SD-05 + SD-30…SD-36 (kiểm giữ thứ tự khi đổi chế độ xem); TK-ADMIN, TK-HEP, TK-NOPERM | GA-06. `Chờ`: Q-01 (vị trí ô tìm/UI/bộ lọc màn Nghỉ phép — Expected chỉ khẳng định "thứ tự giống Danh sách nhân sự trên cùng tập dữ liệu"), Q-02 (ma trận vai tuyệt đối), Q-03 (đổi chế độ xem → trang mấy), Q-10 (chi tiết UI: dropdown Phù hợp nhất, chế độ Bảng, khôi phục lựa chọn trước, hiển thị số lượng) |
| **P4** — Rỗng/lỗi/gõ nhanh, nhóm B, regression, exploratory, perf-smoke | **BR-07** (rỗng "Không tìm thấy nhân sự phù hợp", gõ nhanh chỉ hiển thị phản hồi mới nhất, lỗi giữ từ khóa/bộ lọc + báo lỗi + thử lại) · **AC-14** · **nhóm B**: ký tự đặc biệt / độ dài / Unicode NFC-NFD / nbsp / khoảng trắng trong tên hồ sơ (Q-08) · regression hai màn khi không có từ khóa (bộ lọc, sắp xếp, phân trang, số dòng, 3 chế độ, tổng) · exploratory charter gõ nhanh + tên lạ · perf-smoke (xếp hạng toàn bộ trước phân trang + gõ nhanh; **không ngưỡng**, Q-12) | **TKNS_211–260** | ~17 (BR-07 ~7 · nhóm B ~10) | Nhóm **NAM** (perf/phân trang), SD-01…SD-05 + SD-08…SD-15 (gõ nhanh: đổi giữa "An" ↔ "Yến"), SD-50 nếu có; từ khóa ký tự đặc biệt không cần hồ sơ riêng; công cụ §3.4 | GA-01 (dữ liệu nhóm A chỉ chữ cái; ký tự đặc biệt chỉ ở nhóm B). `Chờ`: Q-08 (mọi case ký tự đặc biệt/độ dài/NFC-NFD/nbsp, trừ phần tài liệu đã nêu: trim/gộp/hoa-thường). Q-12 không chặn: Expected theo chữ (giữ từ khóa/bộ lọc, báo lỗi, cho thử lại), không kiểm chữ thông báo lỗi/debounce |
| **Tổng** | 7 BR · 14 AC · UI-1…4 · 5 ví dụ HTK:131-135 | 001–260 (dải dùng thật ~4 × ≤ 55) | **~127** (nhóm A ~110, nhóm B ~17) | | 13 Q, 6 GA |

### 7.1 Phủ AC → part (chống sót / chống trùng)
| AC | Part chính | Ghi chú |
|---|---|---|
| AC-01 | P1 | |
| AC-02 | P1 (tập khớp) + P2 (thứ tự đúng dấu) | |
| AC-03, AC-04, AC-05 | P1 | AC-05 tên trống: SD-37 |
| AC-06, AC-07, AC-09 | P2 | |
| AC-08 | P1 (chuẩn hóa) + P2 (thứ tự đúng dấu) | tách rõ hai nửa, Trace cùng AC-08 |
| AC-10, AC-11, AC-12, AC-13 | P3 | AC-12 chế độ xem phần trang `Chờ Q-03` (Đ-01) |
| AC-14 | P4 | |

### 7.2 Quy ước chung cho writer song song
1. **Trace:** ghi mã tài liệu (BR-nn / AC-nn / `UI` kèm dòng) + mã con theo intake §2.1 (`BR-03(M1)…(M5)`, `BR-03(F-mã|F-email|F-chức vụ|F-phòng ban)`, `BR-04(N1|N2|N3)`) + `GA-nn` khi dùng giả định; nguồn `HTK:<dòng>`. "CR-01…04" chỉ dùng khi cần ghi nguồn thay đổi (không phải BR).
2. **Pre-condition** ghi: tài khoản (§3.1), màn (Danh sách nhân sự chế độ Lưới/Danh sách/Bảng, hoặc Nghỉ phép), bộ seed TKNS-SEED (nêu mã SD-nn dùng), trạng thái bộ lọc/sắp xếp.
3. **Dữ liệu:** dùng đúng tên/hồ sơ SD-nn; **không tự thêm/sửa seed**; từ khóa mới ngoài §3.3 phải tự rà với toàn seed. Expected ghi **tên hiển thị có dấu** đúng như seed (BR-01 HTK:50).
4. **Expected** đánh số theo bước Steps (mỗi dòng bắt đầu bằng số bước); case dùng bảng §3.3 chỉ nêu thứ tự các hồ sơ liên quan + câu "không có hồ sơ nào khác xen vào".
5. Quy tắc có trong BR nhưng không có AC → **nhóm A**, Trace ghi BR, Expected đúng chữ tài liệu (intake §2.2). Nhóm B chỉ cho phần phụ thuộc Q / chỉ đo được.
6. Case phụ thuộc Q: viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". Không đánh `Chờ` hàng loạt (không có Q chặn toàn cục).
7. Cột Error Code để trống. Không viết payload nguyên dạng cho case ký tự đặc biệt: mô tả bằng lời ("chuỗi chỉ gồm ký tự phần trăm", "chuỗi có dấu gạch chéo ngược").
8. Không độn case: mỗi case một lý do riêng (ô decision table / ví dụ / biên / Q).
9. Không cần dùng skill/file thuộc danh sách CẤM brief §5.

## Lịch sử cập nhật
- 2026-12-17: tạo test plan (Phase 2, run /qa-orchestrator OUTLINE-1712, đợt 1, dòng H3). Chia 4 part (so với 3 part gợi ý ở intake §12) để P1 ≤ 46, quyền/bộ lọc gom về P3, BR-07 + nhóm B gom P4.
- 2026-12-17 (đồng bộ metadata sau Phase 3/8): status → Approved (design xong, review 91.33 pass); §6/§7 trỏ file case chính (130 case: A 001–109, B 110–130) + `_parts-…/` + ID-MAP, bảng chia part giữ làm "kế hoạch ban đầu"; thêm Q-14…Q-21 vào §5; thêm §3.3A seed đề xuất SD-ĐX1…ĐX8 (chưa duyệt); ghi chú Q-15 tại hàng nhóm NAM (§3.2) và hàng `Kế toán` (§3.3) — hai quy ước so chữ có dấu khác nhau, chưa sửa giá trị. Không đổi phạm vi/BR/AC/GA.
- 2026-12-17 (Hồng duyệt seed, brief OUTLINE-1712 §7): **SD-ĐX1…ĐX6 vào seed chính thức** — thêm §3.2A (thuộc TKNS-SEED §3.2, giữ mã `SD-ĐXn`, không gán SD mới; đặt sau §3.3 để giữ số dòng `TP:106`/`TP:121`), email `tkns.sdx1…sdx6@seed.test`, phòng ban mới "Phòng Kim Ngân"; planner rà lại với toàn seed + mọi từ khóa trong Data (không đổi hàng §3.3 cũ); §3.3 thêm hàng `Kim Ngân`, `Hòa`, `Hoa`; quy mô ~60 → ~66 (§3.2, §4 Entry); §3.3A chỉ còn SD-ĐX7/8 (chờ BA chốt Q-06(a)), giữ ràng buộc tiền tố từ khóa; Q-18 → đã xử lý (§5); §6/§7 cập nhật số case có điều kiện seed (4 → 1: `[TKNS_107]`). Không đổi phạm vi/BR/AC/GA.
