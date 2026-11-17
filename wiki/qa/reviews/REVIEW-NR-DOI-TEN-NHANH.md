# REVIEW — NR-DOI-TEN-NHANH (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-11-17 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design (chưa execute — không có test run / defect; không có automation) |
| Nguồn | `tailieu/[NR] [ZALO CHAT] Bổ sung thao tác đổi tên nhanh và thông báo đổi tên nhóm trong hội thoại.md` (81 dòng, `DTNH-NR:<dòng>`) — đọc toàn bộ, đối chiếu từng dòng trích. Spec "logic hiện tại" đối chiếu bằng `sed -n` dòng cụ thể: G032 (1) (bản hiệu lực), G011, G008, G026, G003, G036, G029, NR11 (DXTG v1.1), NRDS |
| Artifact | `wiki/qa/intake/INTAKE-NR-DOI-TEN-NHANH.md` (491 dòng), `wiki/qa/test-plans/TP-NR-DOI-TEN-NHANH.md` (436 dòng), `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md` (464 dòng, 228 case: A 189 / B 39); bảng ánh xạ ID gộp `wiki/qa/_backup/NR-DOI-TEN-NHANH_2026-11-16_parts/NR-DOI-TEN-NHANH-map.md` (chỉ dùng tra) |
| Không FEAT spine | AC-source = NR-01, NR-02, AC-01…AC-08 (`DTNH-NR:49-50`, `:60-67`); không contract §3 → ⑤ chấm theo câu chữ NR / spec và tính nhất quán intake ↔ plan ↔ case |
| Quyết định coi là đã chốt (Hồng 16/11) | lane high-risk, shift-left; GA-01…GA-09 duyệt; `Chờ Q-nn` không tính phủ; Q-01/Q-02 xử lý bằng GA; case cần công cụ Dev ghi `Blocked (Chờ Q-21)` |
| Rule đối chiếu | `qa-test-case-writing/skill.md` (template 15 cột, nhóm A/B, Trace BR, Expected theo bước, Round, Error Code) |

## 1. Kết luận

**Total 89/100 (88,67) · gate: pass · 0 must-fix critical/high · 3 must-fix medium · 10 should-fix · 3 nit.**

Điểm mạnh: 228/228 case có Trace thật (chỉ NR-01 / NR-02 / AC-01…AC-08, 0 `no-such-ac`); trích dòng NR (`:36`, `:37`, `:41-43`, `:49`, `:50`, `:60-67`, `:73`) và trích spec phụ (G032 / G008 / G011 / G029 / NR11 / NRDS / G036 / G003 / G026) đều khớp nội dung trên disk, kể cả nguyên văn toast (G032:121 E03, :122 E04, :123 E05; G008:266 E03; G011:115 E03, :116 E04); hai phần P1 / P2 gộp sạch (ID liên tục, không còn ID tạm, 247 − 19 = 228 khớp bảng ánh xạ, dữ liệu dùng chung khai một chỗ, độ dài tên test đếm đúng: TEN-100 = 100, TEN-100-TU = 100, TEN-GN-39/40/41 = 39/40/41, bộ đếm "19/40", "20/40" đúng); số liệu Thống kê + Ma trận khớp bảng case (đếm lại bằng script, 0 lệch).

Điểm cần sửa: (1) bước đóng popup **nhóm** viết bằng nút ✕ / Esc / nền mờ và dẫn GA-07 + G032:274 trong khi GA-07 ghi "ghi nhận thực tế" và G032:274 là popup tên gợi nhớ (MF-1); (2) nhãn "AC-04[2] nhánh cá nhân đã phủ" cao hơn thực tế — cả 5 case đều có điều kiện Q-26 hoặc Blocked Q-21 #5 (MF-2); (3) AC-02 / AC-03 không có case Negative / Error ở nhóm A (MF-3). Không có finding nào ở mức critical / high; ⑤ và ② không có finding thiếu evidence → rule 1–2 của gate không kích; total ≥ 85 → pass. 3 must-fix medium nên sửa trong lượt re-run writer kế tiếp (không chặn gate, theo tiền lệ REVIEW-APPLE-SIGNIN-IOS).

## 2. Verify-on-disk (script `an.py` trên bảng case, không tin số trong file)

| Kiểm | Kết quả |
| --- | --- |
| Số dòng case, 15 ô, ID | 228 dòng `[DTNH_01]…[DTNH_228]` liên tục, không trùng, mọi dòng đủ 15 ô; A `:33-242` (189), B `:251-292` (39) |
| Category | A: Positive 66 · Negative 27 · Edge case 73 · Security 18 · UI 5; B: Edge case 23 · Negative 6 · UI 9 · Performance 1 — khớp Thống kê `:337-346`; mọi giá trị trong 6 giá trị hợp lệ |
| Round / Error Code / Date / Tester | 228/228 `Todo ×3`; Error Code, Date, Tester trống; Manual test 228 / 228 / 228 (`:20-24`) |
| Trace BR | 0 ô trống; 0 mã ngoài {NR-01, NR-02, AC-01…AC-08, DTNH-NR:<dòng>, `—`, `N/A — QA bổ sung`}; 0 `no-such-ac` |
| Expected theo bước | Mọi số bước trong Expected tồn tại trong Steps (0 lệch); mọi case có số bước |
| `ĐO & GHI` | Nhóm A: 0 case; nhóm B: 39/39 |
| `Chờ Q-nn` | A: 37 case (khớp `:346`); B: 0. Chờ theo Q khớp bảng `:347` (Q-02 xuất hiện dạng "Chờ Q-03, Q-02" ở [DTNH_108]) |
| `Blocked (Chờ Q-21)` | 16 case ([DTNH_20], [62], [72], [84], [100], [101], [113]–[115], [119], [120], [126], [172], [188], [189], [206]) khớp `:348` và Q-21 `:320`; không case nào nhắc Q-21 mà thiếu nhãn |
| Note | 228/228 có `Ưu tiên`, `Loại`, `Evidence`; A 189/189 có `Nguồn`; `❓ Cần chốt` A 62 / B 16 khớp `:349`; B thiếu `Loại: QA bổ sung` ở [DTNH_201]–[228] (SF-9) |
| Ma trận NR / AC → case | Tính lại phủ / Chờ cho 18 hàng (NR-01 91/27, NR-02 61/11, AC-01[1] 11/0, [2] 4/0, [3] 5/1, AC-01 2/0, AC-02[1] 8/1, [2] 6/0, AC-02 6/0, AC-03 5/3, AC-04[1] 6/0, [2] 5/10, AC-04 1/3, AC-05 11/5, AC-06[1] 28/9, [2] 14/1, AC-07 10/2, AC-08 4/0) — khớp `:360-377`; tổng hợp theo AC `:383-390` khớp |
| Bảng Q ↔ case | Mọi `Q-nn` trong case ∈ Q-01…Q-32; "Case liên quan" khớp thực tế trừ 4 ô liệt kê case không nhắc Q (SF-6) |
| Gộp P1 / P2 | Không còn `P1_` / `P2_` / `Q-P1/P2` trong bảng case; 99 + 148 − 19 = 228; map có 19 dòng `Loại`; không target trùng ngoài các dòng gộp đã nêu `:464` |
| Tham chiếu chéo | `[DTNH_nn]` trong Precondition / Steps / Note: 0 tham chiếu tới ID không tồn tại; 0 tham chiếu tiến (case trước dẫn case sau) |
| Nội dung nhạy cảm | [DTNH_142] / `TEN-HTML` mô tả bằng lời (`:193`, `:453`), không có chuỗi tấn công nguyên dạng |

## 3. Anti-hallucination — kiểm nhóm A (189 case)

- **Trace thật:** 189/189 trỏ NR-01 / NR-02 / AC-0x; 25 case X ([DTNH_165]–[189]) ghi `— · NR-0x (X-Rn / X-P)` đúng skill §3.5; nhóm B 39/39 ở mục B với `(liên quan)` hoặc `N/A — QA bổ sung` đúng §3.6 (kể cả [DTNH_204], [205] Danh bạ / Hồ sơ KH).
- **Hành vi trong Expected có nguồn:** đối chiếu từng nhóm — định dạng thông báo (`NR:50`), một thông báo mỗi lần / không tạo khi thất bại / giữ A khi đổi B (`:50`, `:65`, `:67`), không tương tác (`:66`), giữ trạng thái sidebar (`:49`), prefill / Lưu không disabled khi trống / ⊗ / 40 ký tự / trim (G032:64-67, :139, :141, :219-222, :119), Lưu disabled + 1-100 (G008:130-132, :302), toast ngắt kết nối / mất mạng / không quyền (G032:121, G008:266, G011:115-116), chưa đọc (G029:91), avatar người xem (NR11:94, :115, :171) — **đúng nguồn**. Phần NR không nói (Enter, nút / Esc của popup nhóm, avatar / tên người đổi, thu gọn, vai khác trưởng nhóm, cắt / ngắt dòng, TK nguồn khác, đổi từ app Zalo) đều ghi `Chờ Q-nn` hoặc `[giả định …]`.
- **Không có case bịa nguồn** (`no-such-ac`) hoặc hành vi hoàn toàn ngoài spec. Điểm trượt còn lại là nhãn / dẫn GA-07 và vài trích dẫn lệch dòng (MF-1, SF-6) nên ① = 4.
- **Phủ định ngoài phạm vi** (`NR:41-43`) đặt đúng ở B (`ĐO & GHI`), không trình bày như requirement; không backfill ([DTNH_206], `NR:73`).

## 4. Độ phủ (đếm lại bằng script)

| AC | Không Chờ (A) | Chờ | Lớp (A, không Chờ) | Nhận xét |
| --- | --- | --- | --- | --- |
| AC-01 | 22 | 1 | Positive 8 · Edge 12 · UI 1 · Negative 1 | đủ |
| AC-02 | 20 | 1 | Positive 15 · Edge 5 · **Negative 0** | thiếu Error (MF-3) |
| AC-03 | 5 | 3 | Positive 4 · Edge 1 · **Negative 0** | thiếu Error (MF-3) |
| AC-04 | 12 | 13 | Positive 4 · Security 7 · Edge 1 | [2] phủ có điều kiện (MF-2) |
| AC-05 | 11 | 5 | Positive 6 · Edge 5 | Error nằm ở N6 (AC-06[2]) |
| AC-06 | 41 | 10 | Positive 14 · Edge 12 · Negative 12 · UI 2 · Security 1 | [2] có 5 case Blocked khi chạy (đã khai) |
| AC-07 | 10 | 2 | Negative 8 · Edge 2 | đủ |
| AC-08 | 4 | 0 | Positive 3 · Edge 1 | lỗi khi đổi B nằm ở [DTNH_118] — chấp nhận |

`coverage% = 8/8 AC có ≥ 1 case nhóm A không Chờ = 100%` → acCoverage 5 (theo công thức). NR 2/2. Lưu ý: AC-04[2] và AC-06[2] chỉ "phủ" theo định nghĩa thiết kế (Blocked không phải Chờ); khi thực thi mới biết (MF-2).

## 5. Chất lượng case theo rule skill

- 15 cột, thứ tự phần (Manual test · A · B · Câu hỏi · Thống kê · Ma trận · Quy ước dữ liệu · Lịch sử) đúng skill §1; Lịch sử nêu khoảng mã TC (`:463-464`); `Người thiết kế · ngày` có (`:16`).
- Steps chạy lại được nhờ Quy ước dữ liệu (K1…K6, NHOM-…, TEN-…, S0, T_wait); Data cụ thể; Purpose riêng từng case (0 trùng Purpose). Hai cặp case cùng Steps khác Precondition ([147]/[148], [149]/[150]) là tổ hợp trạng thái sidebar — chấp nhận.
- Nhóm A có cụm "ghi nhận / ghi lại" trong Expected (SF-8) — trái tinh thần "nhóm A không `ĐO & GHI`".
- Phụ thuộc thứ tự giữa case ([45]←[44], [66]←[65], [82]←[81], [93]/[94]←[92], [114]←[113], [118]←[116], [180]←[179]) đều ghi trong Precondition ("Sau / Như") — nit.

## 6. Nhất quán intake ↔ plan ↔ case (+ P1 / P2 sau gộp)

Khớp: mã NR / AC, Q-01…Q-32 (intake §8 / §12 `questions: 32`, 5 Q chặn, 12 Q một phần), GA-01…GA-09 (đúng nội dung ở intake §9, TP §1.4, case `:4`), Đ-01…Đ-10, N1…N9 / X / XP / XA, flag + lane, Q-21…Q-23 ở TP §5.3 = intake `:328-349`; P1 / P2 sau gộp dùng chung từ vựng dữ liệu, không còn xung đột tên (TEN-A/B/C, TEN-GN-xx, TEN-EMOJI vs TEN-GN-EMOJI, TEN-100 vs TEN-100-TU / -LIEN).

Lệch (chi tiết ở SF): intake §9 "TP §1.5" (đúng §1.4); TP / intake còn "R1–R8" nhưng TP §1.6 và case có X-R9; TP `status: Draft` + "CHƯA có case" và chưa có số thực tế; intake trỏ `test-cases/_parts/` (đã chuyển `_backup`); "banner Ngắt kết nối (G003:266)" trong khi G003:266 là popup cảnh báo.

## 7. Must-fix

| ID | Sev | Vị trí | Vấn đề + trích nguồn | Đề xuất | Ai sửa | Metric / category |
| --- | --- | --- | --- | --- | --- | --- |
| MF-1 | medium | `NR-DOI-TEN-NHANH.md:171` [DTNH_121] bước 2; `:205` [153] bước 2; `:207` [155] bước 3; `:172` [122], `:173` [123] (Esc / nền mờ) | Bước đóng **popup nhóm** viết bằng "nút ✕" / Esc / nền mờ, Expected "Popup đóng"; Note dẫn `[giả định GA-07 về nút ✕]` và `G032:274`. GA-07 (INTAKE `:427`, TP `:88`) nói ngược lại: "nút / Esc / Enter / nền mờ **ghi nhận thực tế**", popup nhóm = màn sửa của sidebar (G008:129-130, không có ✕); `G032:274` / `:218` là popup **tên gợi nhớ**. [DTNH_16] `:50` đã viết đúng ("đóng sẵn có") nên các case này không nhất quán với nhau. Hành vi kiểm (hủy → không đổi tên, không thông báo) có trong NR; chỉ cơ chế đóng là chưa có nguồn | Đổi bước thành "đóng popup bằng cách đóng sẵn có (như [DTNH_16] bước 2)"; Expected "Popup đóng; Chờ Q-10: cách đóng"; bỏ dẫn `G032:274` / "GA-07 về nút ✕" ở case nhóm (giữ cho case tên gợi nhớ [DTNH_18], [39]–[41]) | writer | ①/② · out-of-spec-case (nhẹ) / misattributed-GA |
| MF-2 | medium | `:371` (hàng AC-04[2]), `:386`; TP `:335`; intake `:365`, `:409`; case `:111` [65], `:112` [66], `:113` [67], `:121` [74], `:118` [72], `:132` [84] | Ma trận ghi "nhánh cá nhân đã phủ" bằng [65], [66], [72], [74], [84]; nhưng [65] bước 2 và [74] bước 2: "nếu app không cho D mở … ghi lại màn hình và **dừng case (không tính Pass AC-04[2])**"; [66] cần D đã vào được ở [65]; [72], [84] `Blocked (Chờ Q-21)` (#5). Người không có cả quyền xem hội thoại lẫn danh bạ (G032:140 BR06) có thể không tới được header → AC-04[2] có thể không kiểm được, trong khi Q-26 xếp KHÔNG CHẶN và TP exit coi nhánh cá nhân là đủ phủ | Ma trận / thống kê: "Phủ một phần — có điều kiện Q-26 (D tới được header) hoặc Blocked Q-21 #5"; nâng Q-26 thành MỘT PHẦN / CHẶN thực thi ở intake §8 + §12 và ghi vào TP §4.2 `:335`; yêu cầu Dev cách dựng trạng thái (Q-26 b) | writer (ma trận) + planner + intake | ② overclaim "covered" / quality-acCoverage |
| MF-3 | medium | AC-02: nhóm `:63-82` (N2 AC-02), AC-03: `:83-90`; không có case Negative / Error | Đếm: AC-02 không Chờ = Positive 15 · Edge 5 · Negative 0; AC-03 = Positive 4 · Edge 1 · Negative 0 (3 Edge còn lại Chờ). Lỗi khi **Lưu tên gợi nhớ từ header** chỉ có ở [DTNH_189] (Blocked, Trace `X-P`) và [DTNH_196] (B). Các nhánh lỗi có nguồn: G032:123 E05 "Mất kết nối, vui lòng thử lại", :124 E06 "Lỗi hệ thống. Vui lòng thử lại sau", :122 E04. Hủy popup [39]–[41] gắn Positive | Thêm (ID 229+): 1 case Negative trace AC-02 — mất mạng (Offline) khi Lưu từ header → toast E05, giữ popup + nội dung, tên không đổi, app Zalo của X không đổi; 1 case Negative trace AC-02 — lỗi 500 (cần Dev, `Blocked (Chờ Q-21)`) nếu muốn; 1 case Negative trace AC-03 — gỡ tên khi mất mạng → tên gợi nhớ còn nguyên. Cập nhật Thống kê / Ma trận / Lịch sử | writer | quality-caseCompleteness · missing-case-class |

Không có must-fix critical / high.

## 8. Should-fix

| ID | Sev | Vị trí | Vấn đề | Đề xuất | Ai sửa |
| --- | --- | --- | --- | --- | --- |
| SF-1 | medium | `:186` [DTNH_135] bước 2; `:189` [138] | [135] khẳng định hover thông báo "không hiện nút hành động" (nhóm A, không Chờ) trong khi [138] để `Chờ Q-14 (d)` việc menu thao tác tin (ghim / trích dẫn) có xuất hiện cho thông báo hay không; hai case thu hẹp / mở rộng cùng một điều chưa chốt | Giới hạn [135] ở "không hiện tooltip / nút **chỉnh sửa tên nhóm**"; phần menu thao tác chuyển hết sang [138] (Chờ) | writer |
| SF-2 | medium | `:56` [DTNH_20], `:163` [113], `:241` [188], `:225` [172], `:280` [217]; INTAKE `:230` (Q-01 b) | "Banner Ngắt kết nối (G003:266)": G003:266 E02 là **popup cảnh báo** "Mất kết nối tài khoản Zalo {Tên}…" (có thể đóng) hiện khi mở hội thoại của TK ngắt kết nối; không có "banner" trong G003. Các case ngắt kết nối đều mở hội thoại rồi hover / click mà không xử lý popup này → "không mở popup" mơ hồ (popup cảnh báo có thể còn mở) | Thêm bước "đóng popup cảnh báo G003 E02 (nếu có) trước khi hover" vào [20], [113], [114], [115], [188], [172]; đổi "banner" thành "popup cảnh báo" (case, TP §1.6 X-R3, intake Q-01 b) | writer + planner + intake |
| SF-3 | low | TP `:7`, `:14`-`:26` (đầu file), `:432-436`; INTAKE `:12`, `:351`, `:381` | TP `status: Draft` kèm "CHƯA có case", Lịch sử chỉ 1 dòng, không có số thực tế Phase 3 (228 = A 189 / B 39; Chờ 37; Blocked 16; Q-24…Q-32); intake front matter `phase: 1 — … (CHƯA có plan / case)`; intake `:351`, `:381` trỏ `wiki/qa/test-cases/_parts/…` (đã chuyển sang `wiki/qa/_backup/NR-DOI-TEN-NHANH_2026-11-16_parts/`) | Cập nhật status + bảng "thực tế Phase 3" + dòng Lịch sử TP; sửa phase intake; sửa đường dẫn | planner + intake |
| SF-4 | low | INTAKE `:213-222`, `:452`; TP `:69` vs TP `:218` (X-R9) vs case `:217`, `:235` [182] | "R1–R8" ở intake §7 / §11 và TP §1.3, nhưng TP §1.6 có X-R9 và case [DTNH_182] dùng R9 (khác với "R9" của DXTG ở intake §4A-C `:183`) | Thêm R9 vào intake §7, sửa TP `:69` thành R1–R9; ghi rõ "X-R9 (DTNH)" để khỏi nhầm "R9 DXTG" | intake + planner |
| SF-5 | low | INTAKE `:415` | Dẫn "Plan không thêm GA mới (TP §1.5)" — mục giả định của plan là **§1.4** (§1.5 là "Thiết kế theo nhóm") — lỗi đã biết | Sửa thành TP §1.4 | intake |
| SF-6 | low | `:141` [DTNH_92] Note; `:150` [101] bước 3; `:114` [68] Note; Q-table `:323`-`:331` | (a) [92] dẫn "INTAKE §2.1 T6" — intake §2.1 không có T6 (T1–T9 là bảng nguồn thông báo ở TP §1.5 (e)); (b) [101] Expected bước 3 cụt ở "…[DTNH_62], X-R"; (c) [68] dẫn G029:68 E01 (chỉ nói "không tính chưa đọc" cho người không quyền xem) làm nguồn cho "không còn xem được nội dung K1"; (d) Q-table liệt kê [66] (Q-26), [112] (Q-30), [194] (Q-27), [180] (Q-31) dù các case này không nhắc Q tương ứng, trái dòng `:296` "mọi case nhắc tới Q đó, đếm bằng script" | Sửa (a) thành "TP §1.5 (e) T6"; (b) "X-R8"; (c) bỏ G029:68, ghi "suy từ NR:63 + G032 BR06"; (d) bỏ 4 ô hoặc thêm câu nhắc Q vào Note | writer |
| SF-7 | low | `:232` [DTNH_179] bước 4 | Case X Positive khẳng định avatar / trạng thái dưới M1 **ẩn đi** khi có thông báo NR-02, dựa `[giả định NR11:115 áp cho thông báo NR-02]`; Q-31 chưa chốt (intake `:169` tự nói "xác nhận lại ở Q-31") và dòng `[giả định]` chỉ ở Note, không ở Expected | Gắn `[giả định Q-31]` ngay trong Expected bước 4 (skill §4), không dùng riêng để kết luận Pass / Fail | writer |
| SF-8 | low | `:111` [65], `:113` [67], `:121` [74], `:150` [101], `:187` [136], `:222` [169], `:240` [187] | Nhóm A có kỳ vọng kiểu "ghi lại / ghi nhận / ghi thực tế" trong Expected (skill §2: nhóm A không dùng `ĐO & GHI`; chưa rõ → `Chờ Q-nn`). Ví dụ [187] bước 3 "Ghi nhận kết quả"; [136] bước 1 "ghi nhận không focus được" | Chuyển thành `Chờ Q-nn` (Q-26 / Q-07 c / Q-17) hoặc đưa vào Steps / Note | writer |
| SF-9 | low | `:263`-`:292` [DTNH_201]–[228] | Note nhóm B thiếu dòng `Loại: QA bổ sung` (skill `:95`); [190]–[200] có | Thêm `Loại: QA bổ sung, <loại>` | writer |
| SF-10 | low | `:450` (TEN-100-LIEN), `:197` [146]; `:38`-`:39` [06], [07]; INTAKE §9 GA-01 `:421` | (a) Quy ước dữ liệu `:396` "mọi tên test gắn tiền tố `[QA-DTNH]`" nhưng TEN-100-LIEN là 100 chữ "b" không tiền tố → khó nhận dọn dữ liệu; (b) bước "rê vào avatar ở header" ([06], [07]) và GA-01 liệt avatar là phần header, nhưng G003:447-449 chỉ liệt tên + dòng số thành viên + hàng icon (không có avatar) | (a) dùng "[QA-DTNH] " + 90 chữ "b"; (b) ghi Q-01 (a) hỏi BA có avatar trong header không; đánh `❓` ở [06], [07] | writer + intake |

## 9. Nit

- Thứ tự trong nhóm (skill §2 Positive → Negative → Edge): rải rác Edge đứng trước Positive (vd N2 `:67`-`:73`).
- [DTNH_53] bước 2 cho phép "sửa tại chỗ hay popup" trong khi [86], [90], [117], [124] khẳng định sidebar sửa tại chỗ (GA-07 chấp nhận); đồng bộ cách diễn đạt.
- [DTNH_87] bước 4 "chỉ phần tên nhóm mới in đậm" — chưa nói dấu ngoặc kép có in đậm hay không (NR:50 chỉ nói "Phần tên nhóm mới").

## 10. AC traceability (tóm tắt)

AC-01 (22 + 1 Chờ) · AC-02 (20 + 1) · AC-03 (5 + 3) · AC-04 (12 + 13; [2] có điều kiện Q-26 / Blocked Q-21 #5; nhánh nhóm khác trưởng nhóm `Chờ Q-09`) · AC-05 (11 + 5) · AC-06 (41 + 10; [2] nhánh Zalo từ chối Blocked Q-21 #2) · AC-07 (10 + 2) · AC-08 (4 + 0). NR-01 91 + 27 Chờ · NR-02 61 + 11 Chờ. Không NR / AC nào chỉ có case Chờ.

## 11. Không kiểm chứng được

Build / baseline trước NR (Đ-07, Q-18, Q-21 #1); hành vi thực của header (GA-01 vùng hover), popup nhóm (GA-07), có thông báo trùng hay không (GA-02); việc Zalo cấp đủ TK / nhóm / phó nhóm (Q-22); nội dung các spec ngoài các dòng intake / case trích (G019, G021, CR-001, G006 — chỉ intake nêu); case cũ `G032.md`, `TP-G032.md`, `INTAKE-G032.md` (nằm trong danh sách cấm đọc — chỉ dựa dòng intake trích `INTAKE-G032.md:114, :396, :546`); mã nguồn BE / FE (QA black-box).

## 12. Score

```yaml
status: warnings            # 0 critical/high; 3 must-fix medium; 10 should-fix
mode: design
featureId: "NR-DOI-TEN-NHANH"
loopIteration: 0
score:
  antiHallucination:
    faithfulness: 4     # 228/228 Trace thật, 0 no-such-ac; trừ vì 5 case A (DTNH_121/122/123/153/155) gán cơ chế đóng popup nhóm cho GA-07 / G032:274 (GA-07 nói ghi nhận thực tế) và vài trích lệch (SF-6) — không phải hành vi bịa
    attribution: 4      # 228/228 có Nguồn + Evidence, dẫn dòng khớp disk; trừ 4 tham chiếu sai/cụt (INTAKE §2.1 T6, "X-R", G029:68 làm nguồn truy cập, "banner" G003:266) + Q-table 4 ô; mọi finding của review này có file:line
    contradiction: 5    # không case nào trái chữ NR / spec; intake ↔ plan ↔ case chỉ lệch tham chiếu / số hiệu (SF-3…SF-5), P1/P2 sau gộp nhất quán
    subtotal: 13
  quality:
    acCoverage: 5           # 8/8 AC có ≥1 case nhóm A không Chờ = 100% (AC-04[2], AC-06[2] có điều kiện — MF-2)
    caseCompleteness: 4     # AC-02, AC-03 thiếu Negative/Error ở nhóm A (MF-3); các AC còn lại đủ lớp
    defectQuality: n/a      # design mode, chưa có defect
    automationStability: n/a   # automationPresent: false (chỉ danh sách ứng viên)
  total: 89                 # 40*(13/15) + 60*(avg(5,4)=4.5 /5) = 34.67 + 54.00 = 88.67 → 89
  gate: pass                # rule 1: 0 critical/high · rule 2: ⑤ = 5, ② không finding thiếu evidence · rule 3: 88.67 ≥ 85
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # MF-1…MF-3 (medium) + SF-1/SF-2 nên sửa trong lượt writer kế tiếp, không chặn gate
```

---

# Loop 1 — re-review sau sửa (qa-reviewer, design mode, 2026-11-17)

| Mục | Giá trị |
| --- | --- |
| Đầu vào | `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md` (469 dòng, **231 case: A 192 / B 39**), `wiki/qa/test-plans/TP-NR-DOI-TEN-NHANH.md` (441 dòng, `status: Ready`), `wiki/qa/intake/INTAKE-NR-DOI-TEN-NHANH.md` (503 dòng); nguồn NR + spec đọc lại bằng `sed -n` dòng cụ thể (G032 `:123`, `:124`, G003 `:266`, G008, G011, NR11) |
| Cách kiểm | Chạy lại script đếm trên 231 dòng; so từng case bản loop 0 (`scratchpad/orig.md`, 228 case) với bản mới sau ánh xạ ID (≥ 49 → +3): 62 case đổi nội dung, 0 tham chiếu `[DTNH_n]` lệch ngoài các thêm có chủ ý; đọc lại toàn bộ 62 case đổi + 3 case mới; grep chéo intake / TP / case cho `banner`, `Q-26`, `R9`, `TP §1.4`, `_parts`, `Q-21 #`, `Q-07c` |
| Lưu ý đánh số | Các bảng MF / SF ở phần loop 0 phía trên dùng **ID cũ** (bản 228 case; ánh xạ [49]–[228] cũ → [52]–[231]); dòng quality-trend 2026-11-17 đầu tiên cũng dùng ID cũ. Phần loop 1 dùng ID mới |

## L1.1 Kết luận

**Total 95/100 · gate: pass · 0 must-fix critical/high · 1 must-fix medium (mới, do lượt sửa gây ra) · 6 should-fix còn lại / mới (low) · loop 0: 3/3 must-fix đóng, 10/10 should-fix đóng (SF-2 còn sót 1 chỗ ở TP).**

Điểm mạnh: ba must-fix loop 0 đóng thật trên disk; đánh số lại không làm hỏng tham chiếu chéo nào (kiểm bằng so sánh với bản cũ); số liệu Thống kê / Ma trận / Q-table khớp bảng case; intake ↔ plan ↔ case nhất quán về 231 / 192 / 39 / Chờ 39 / Blocked 16 + 1 / R1–R9 / Q-26 MỘT PHẦN / Q-21 #6.
Điểm cần sửa: lượt sửa SF-8 biến [DTNH_104] (baseline, mục đích "ghi hiện trạng") thành khẳng định "không có dòng thông báo" — trái chính Purpose và GA-02 (MF-4 loop 1).

## L1.2 Trạng thái từng MF / SF loop 0 (xác minh trên disk, ID mới)

| Mục | Kết quả | Bằng chứng |
| --- | --- | --- |
| MF-1 (đóng popup nhóm) | **Đóng** | [DTNH_124] `:175`, [DTNH_156] `:209`, [DTNH_158] `:211`: "đóng bằng cách đóng sẵn có (như [DTNH_16])", Note GA-07 "cách đóng ghi nhận thực tế", bỏ dẫn G032:274. [DTNH_125] `:176` (Esc), [DTNH_126] `:177` (click ngoài): Expected `Chờ Q-10`, ghi rõ "G032:274 chỉ quy định cho popup tên gợi nhớ". Bước 3 "nếu popup còn mở thì đóng sẵn có" giúp case chạy được dù Esc / nền mờ không đóng. Q-10 row `:313` đã thêm [DTNH_124]–[126]; Chờ Q-10 = 3 khớp `:347` |
| MF-2 (AC-04[2] overclaim) | **Đóng** | Ma trận hàng AC-04[2] ghi "phủ một phần — cả 5 case có điều kiện ([68], [69], [77] Q-26; [75], [87] Blocked Q-21 #5)"; tổng hợp AC-04 `:33`; Kết luận phủ; Thống kê. [DTNH_68] `:111`-vùng, [DTNH_70], [DTNH_77]: Expected "Header hiện [giả định Q-26: …]", Steps "không mở được → chụp màn hình, dừng, Round = NA, báo Q-26". Intake Q-26 `:367-371` nâng **MỘT PHẦN** (§8, bảng tóm tắt `:411`, `partialQuestions` `:482` = 13); TP exit `:338` + `:370` ghi có điều kiện Q-26 / Blocked Q-21 #5 |
| MF-3 (thiếu Negative AC-02 / AC-03) | **Đóng** | [DTNH_49] `:92` (AC-02[2], Offline → toast E05 "Mất kết nối, vui lòng thử lại" = G032:123, giữ popup + nội dung, tên cũ, bật mạng lại Lưu được), [DTNH_50] `:93` (AC-02[1], lỗi 500 → toast E06 "Lỗi hệ thống. Vui lòng thử lại sau" = G032:124, Blocked Q-21), [DTNH_51] `:94` (AC-03, gỡ tên khi Offline → E05, tên còn nguyên). Đối chiếu nguyên văn toast với G032:123-124: khớp. Lớp AC-02 nay: Positive 15 · Edge 5 · Negative 2; AC-03: Positive 4 · Edge 1 · Negative 1 |
| SF-1 | Đóng | [DTNH_138] `:190` chỉ kiểm "nút / icon **chỉnh sửa tên nhóm**", Note "menu ghim / trích dẫn thuộc Q-14 (d)"; [DTNH_141] giữ `Chờ Q-14` |
| SF-2 (banner → popup cảnh báo) | Đóng, **còn 1 chỗ** | Bước "đóng popup cảnh báo G003:266 E02 nếu hiện" có ở [DTNH_20], [116], [117], [118], [191], [175] (Expected popup cảnh báo đúng nguyên văn G003:266), [220]; intake Q-01 (b) `:232`, RK-03 `:440` sửa; TP §1.6 X-R3 `:214`. Sót: TP `:235` (XP-09) vẫn ghi "banner Ngắt kết nối" |
| SF-3 | Đóng | TP `status: Ready` + bảng "Số liệu thực tế sau Phase 3" `:72` (231 / 192 / 39 / Chờ 39 / Blocked 16 + 1); intake `phase` + `updatedAt`; intake `:353`, `:384` trỏ `wiki/qa/_backup/…_parts/` |
| SF-4 | Đóng | intake §7 `:224` (R9), `:455` "R1-R9"; TP `:69` "X-R1…X-R9 (khác R9 của DXTG)"; [DTNH_185] ghi rõ X-R9 DTNH |
| SF-5 | Đóng | intake §9 "Plan không thêm GA mới (TP §1.4)" |
| SF-6 | Đóng | (a) [DTNH_95] Nguồn "TP §1.5 (e) T6" — TP `:152` có T6; (b) [DTNH_104] không còn "X-R" cụt; (c) [DTNH_71] bỏ G029:68, Nguồn "suy từ NR:63 + G032:140 BR06"; (d) Q-table: script so "Case liên quan" với mọi lần nhắc Q trong 231 case → 0 lệch |
| SF-7 | Đóng | [DTNH_182] bước 4 và [DTNH_183] bước 3 gắn `[giả định Q-31]` trong Expected |
| SF-8 | Đóng (nhưng sinh MF-4) | Script: 0 cụm "ghi nhận / ghi lại / ghi thực tế" trong Expected nhóm A. [DTNH_104] bị đổi sang khẳng định — xem MF-4 |
| SF-9 | Đóng | Script: 39/39 case B có `Loại: QA bổ sung` và `Lý do thêm` |
| SF-10 | Đóng | TEN-100-LIEN = "[QA-DTNH] " + 90 chữ "b" = 100 ký tự (Quy ước dữ liệu `:454`, [DTNH_149]); [DTNH_06], [07] Note `Q-01 (a)`: G003:447-449 không liệt avatar |

## L1.3 Hồi quy do lượt sửa gây ra — kết quả

- **Đánh số lại:** ánh xạ ID đúng (49 → 52 … 228 → 231, không nhảy, không trùng; ID 01–231 liên tục). So 228 case cũ với 231 mới: mọi tham chiếu `[DTNH_n]` trong Precondition / Steps / Expected / Note được dịch đúng; chênh lệch tham chiếu duy nhất là các thêm có chủ ý ([DTNH_125], [126], [156], [158] → [DTNH_124]; [DTNH_124] → [DTNH_16]; [DTNH_69] → [DTNH_68]). 0 tham chiếu tới ID không tồn tại, 0 tham chiếu tiến. Ma trận (18 hàng), tổng hợp theo AC (8 hàng), Q-table (32 hàng), danh sách Blocked, Thống kê đều khớp tính lại bằng script. Intake / TP không trích ID case cụ thể ngoài [DTNH_50] và tổng số — đúng. Dòng quality-trend loop 0 giữ ID cũ (append-only) — đã ghi ở bảng đầu.
- **"Q-21 #" không kèm số:** duy nhất ở dòng chú thích đầu file `:5` ("`Cần Dev: Q-21 #n … Blocked (Chờ Q-21)`") — **không lỗi**, `#n` là ký hiệu mẫu của chú thích. Script: 0 case có `Q-21 #` không theo sau bởi số; mọi case cần công cụ Dev đều mang `Blocked (Chờ Q-21)` (16 A + 1 B). Chỉ lưu ý nhỏ: [DTNH_50] Note viết "Q-21 (… đề nghị bổ sung #6)" và Q-21 row của case ghi "đề xuất bổ sung #6", trong khi intake `:333`, `:335` và TP `:313`, `:398` đã ghi #6 là mục chính thức — nên đồng bộ chữ (SF-L1-4).
- **`[giả định Q-07c]`:** không còn chuỗi `Q-07c` / `Q-15c` / `Q-P1…` trong bảng case. Còn 1 nhãn dạng cũ: [DTNH_190] bước 3 `[giả định Q-07 (c): G008 không nêu trim]` (nhãn có "(c)" trong ngoặc, trái quy ước đã chuẩn hóa "mọi `Chờ Q-nn (x)` → `Chờ Q-nn`"); các ghi chú "Q-07 (vế c …)" ở Note là mô tả vế của Q-07 (hợp lệ, Q-07 có vế c ở intake `:262`). Chỉ cần đổi nhãn thành `[giả định Q-07]` (SF-L1-3).
- **Case mới [DTNH_49]–[51]:** Trace `NR-01 · AC-02[n]/AC-03 · DTNH-NR:36` thật; Expected đánh số theo bước, số bước tồn tại; Nguồn có dòng G032 đúng; không có `ĐO & GHI`; `Todo ×3`; không tham chiếu tiến.

## L1.4 Nhất quán 3 artifact

Khớp: 231 / 192 / 39; Chờ 39; Blocked 16 A + 1 B; Q-26 MỘT PHẦN (intake §8 / §12, case Q-table, TP `:338`, `:370`); R1–R9; Q-21 gồm #6 (intake §6 `:213`, §8, §12 `devTools: 6`; TP §3.5 `:313`, §5.3 (f), Lịch sử); TP §3.5 đánh lại #7–#10 và không còn tham chiếu "#6–#9" cũ nào (grep: 0); GA-01…GA-09 giữ nguyên.
Lệch nhỏ: TP `:235` còn "banner"; TP `:338` còn câu "Q-26 nên nâng mức MỘT PHẦN / CHẶN thực thi ở intake §8" (đã nâng); TP §5.3 Q-21 tiêu đề `:396` và "INTAKE §6 liệt 5 mục" (nay 6); TP Lịch sử `:440` ghi "~229 case" trong khi `:72` ghi 231 (hai mốc khác nhau trong cùng file); intake `:489` còn "loop 1 đang chạy".

## L1.5 Finding mới (loop 1)

| ID | Sev | Vị trí | Vấn đề | Đề xuất | Ai sửa |
| --- | --- | --- | --- | --- | --- |
| MF-4 | medium | `NR-DOI-TEN-NHANH.md:154` [DTNH_104] bước 2; Purpose `:154`; INTAKE Đ-01 `:137`, GA-02 `:424` | Lượt sửa SF-8 đổi Expected từ "ghi nhận có hay không dòng nào trong đoạn chat" thành khẳng định "Đoạn chat **không có** dòng 'Tên nhóm đã đổi thành …'". Nhưng Purpose của chính case là "ghi hiện trạng … để so với GA-02", GA-02 nói "chạy 1 lần trên baseline để biết hiện trạng", và Đ-01 / Q-02 (CHẶN toàn cục) nêu G029:91 + NRDS:72/:115 coi thông báo đổi tên nhóm là loại tin đã tồn tại. Case có thể Fail đúng vào lúc nó đang làm nhiệm vụ phát hiện hiện trạng | Chuyển bước 2 thành `[giả định GA-02: …]` hoặc `Chờ Q-02` (không dùng riêng để kết luận Pass / Fail) — vế "so với NR:50 (chưa có thông báo trong đoạn chat)" giữ ở Note | writer |

| ID | Sev | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-L1-1 | low | TP `:7`, `:440` | "Hồng duyệt bộ case 17/11/2026" ghi trong status comment và Lịch sử, không có nguồn trên disk (intake / case / review không ghi); claim "agreed" cần nguồn | Ghi nguồn (tin nhắn / quyết định ngày 17/11) hoặc bỏ cụm "Hồng duyệt" |
| SF-L1-2 | low | TP `:235`, `:338`, `:396`, `:440`; INTAKE `:489` | Chữ còn sót: "banner Ngắt kết nối" (XP-09); "Q-26 nên nâng…" đã nâng; Q-21 tiêu đề / "liệt 5 mục"; "~229 case" vs 231; "loop 1 đang chạy" | Sửa chữ cho khớp trạng thái hiện tại |
| SF-L1-3 | low | `NR-DOI-TEN-NHANH.md:244` [DTNH_190] bước 3 | Nhãn `[giả định Q-07 (c): …]` còn dạng "(x)" sau khi đã chuẩn hóa | Đổi thành `[giả định Q-07: …]` (vế c ghi ở Note) |
| SF-L1-4 | low | `NR-DOI-TEN-NHANH.md:93` [DTNH_50] Note, `:324` Q-21 row | Case ghi "đề nghị bổ sung #6" / "đề xuất bổ sung #6", intake và TP đã ghi #6 là mục của Q-21 | Đổi thành "Q-21 #6" |
| SF-L1-5 | low | `NR-DOI-TEN-NHANH.md:5` | Chú thích mẫu `Q-21 #n` dễ bị script / người quét nhầm là thiếu số | Viết `Q-21 #<số mục 1–6>` |
| SF-L1-6 | nit | [DTNH_125], [126] | Chờ Q-10 làm hai case hủy bằng Esc / click ngoài không còn tính phủ (Chờ A 37 → 39); [DTNH_124] vẫn phủ AC-06[2] hủy — chấp nhận, ghi để biết | — |

## L1.6 Điều không kiểm chứng được (loop 1)

Việc Hồng đã duyệt bộ case 17/11 (chỉ do TP tự ghi); build / baseline; hành vi thực của header, popup nhóm, Zalo; case cũ nằm trong danh sách cấm đọc (chỉ dựa dòng intake trích).

## L1.7 Score

```yaml
status: warnings            # 0 critical/high; 1 must-fix medium (MF-4); 5 should-fix low + 1 nit
mode: design
featureId: "NR-DOI-TEN-NHANH"
loopIteration: 1
score:
  antiHallucination:
    faithfulness: 4     # 231/231 Trace thật; MF-1 / SF-6 đã đóng; trừ vì [DTNH_104] khẳng định hiện trạng baseline đối nghịch với Purpose / GA-02 / Đ-01 (MF-4)
    attribution: 4      # Nguồn + Evidence 231/231, trích dòng khớp disk, toast E05/E06 nguyên văn; trừ vì claim "Hồng duyệt bộ case 17/11" không có nguồn on-disk + vài chữ sót (SF-L1-1, -2, -3)
    contradiction: 5    # intake ↔ plan ↔ case nhất quán; ánh xạ ID không làm hỏng tham chiếu; không case nào trái chữ NR / spec
    subtotal: 13
  quality:
    acCoverage: 5           # 8/8 AC có ≥1 case nhóm A không Chờ = 100% (AC-04[2], AC-06[2] có điều kiện, đã khai đúng nhãn)
    caseCompleteness: 5     # AC-02 / AC-03 nay có Negative ([DTNH_49]–[51]); AC-05 / AC-08 lỗi nằm ở AC-06[2] — đủ lớp
    defectQuality: n/a
    automationStability: n/a   # automationPresent: false
  total: 95                 # 40*(13/15) + 60*(avg(5,5)=5 /5) = 34.67 + 60.00 = 94.67 → 95
  gate: pass                # rule 1: 0 critical/high · rule 2: ⑤ = 5, không finding thiếu evidence · rule 3: 94.67 ≥ 85
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # MF-4 (medium) + SF-L1-1…5 nên sửa khi tiện, không chặn gate
```
