# REVIEW — GONI-US3 (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-11-17 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design (chưa execute — không có test run / defect; không có automation) |
| Nguồn | `tailieu/[GONI] US3 - Lịch sử trò chuyện và Cài đặt Goni.md` (163 dòng, DRAFT 16/11/2026, `US3:<dòng>`) — đọc toàn bộ. Spec phụ thuộc đối chiếu bằng grep dòng cụ thể: US7 Epic SĐT BR1 / BR5 / BR6 / BR9 (`07 [EPIC-SĐT] US7 …`:58, :62, :63, :66) và mặc định 3 / 30 câu (:60, :61) |
| Artifact | `wiki/qa/test-cases/GONI-US3.md` (806 dòng, 365 case: A 220 / B 145), `wiki/qa/test-plans/TP-GONI-US3.md`, `wiki/qa/intake/INTAKE-GONI-US3.md` (Q-01…Q-47, GA-01…GA-22), `_parts-GONI-US3/ID-MAP.md` + `BRIEF.md` (chỉ dùng tra) |
| Không FEAT spine | AC-source = BR1…BR14 (`US3:64-77`) + AC1…AC44 (`US3:86-136`); không contract §3 → ⑤ chấm theo câu chữ spec + nhất quán intake ↔ plan ↔ case |
| Quyết định coi là đã chốt (Hồng 17/11) | shift-left qua gate high-risk; giữ 2 hard gate data-integrity + security-test; duyệt GA-01…GA-22 (áp có điều kiện); "Bất biến" nhóm B → nhóm A (127, 130, 146–149); case phụ thuộc Q chặn ghi `Chờ Q-nn`, không tính phủ |
| Rule đối chiếu | `qa-test-case-writing/skill.md` + `wiki/qa/test-cases/_template.md` (15 cột, nhóm A/B, Trace BR, Expected theo bước, Round, Error Code) |
| Không đọc (danh sách cấm 403) | `qa-testcase-mobile`, ZALO-OTP-2, G032, NR-SUPPORT-01-S2, `test-cases/_parts/`, TP-G032, TP-EPIC-WS-US1, INTAKE-G032, `wiki/qa/_backup/`, `tailieu/12-new-request-*`, `luong-dong-bo-gopany.html`; chuỗi tấn công không trích nguyên dạng |

## 1. Kết luận

**Total 89/100 (88,67) · gate: pass · 0 must-fix critical/high · 1 must-fix medium · 6 should-fix · 3 nit.**

Điểm mạnh: 365/365 case có Trace thật (0 `no-such-ac`, 0 mã BR / AC ngoài BR1…BR14, AC1…AC44); chuỗi UI nhóm A khớp nguyên văn spec (script đối chiếu mọi chuỗi trong dấu "…" của Expected nhóm A với spec: phần còn lại đều là dữ liệu test do case tự đặt); mọi hành vi suy từ GA đều ghi điều kiện ở Note (GA-03 / 07 / 09 / 10 / 12 / 17 / 21 / 22 …) hoặc nhãn `[giả định Q-33]`, `[giả định GA-11]`; hai hard gate có tiêu chí pass đủ ở nhóm A (xoá nguyên tử + cascade 113–137, 138–149; security 196–212 đủ 4 bất biến GA-12); 44/44 AC có ≥ 1 case không Chờ toàn phần — tính lại bằng script từ cột Trace BR, khớp ma trận AC `:645-690` và ma trận BR `:624-639`; 10 con số Thống kê (category A / B, 10 Chờ toàn phần, 26 Chờ một phần, ❓ 35 / 52, 21 B có Chờ) đều đúng.

Điểm cần sửa: (1) vế phụ BR7 / BR8 / BR13 (có chữ trong spec, không có AC) nằm ở nhóm B nhưng Expected viết như tiêu chí pass, trong đó 6 case gắn hard gate data-integrity — trái định nghĩa nhóm B của template và lệch cách xử lý BR1 / BR5 ở ma trận (MF-1). Còn lại là should-fix: lỗ hổng Q-38 đã biết, TP chưa cập nhật sau gộp, nhãn Purpose của GNLS_149, v.v.

## 2. Verify-on-disk (script trên bảng case, không tin số trong file)

| Kiểm | Kết quả |
| --- | --- |
| Số dòng case, 15 ô, ID | 365 dòng `[GNLS_001]…[GNLS_365]` liên tục, không trùng, mọi dòng đủ 15 ô; A `:37-333` (001–220), B `:338-522` (221–365) |
| Category | A: Positive 100 · Negative 25 · Edge case 75 · Security 20; B: Positive 20 · Negative 10 · Edge case 89 · UI 15 · Security 4 · Performance 7 — khớp Thống kê `:613` |
| Round / Error Code / Date / Tester | 365/365 `Todo ×3`; Error Code, Date, Tester trống; Manual test 365 / 365 / 365 (`:28-30`) |
| Trace BR | 0 ô trống; mã hợp lệ {BRn, ACn, GA-10, GA-12, `—`, `N/A — QA bổ sung`}; 2 token lạ `E2` ([GNLS_046] `:103`), `E8` ([GNLS_061] `:123`) là mã màn, không phải BR / AC (nit) |
| Steps / Expected theo bước | Steps đánh số liên tục 365/365; Expected: 0 số bước vượt Steps; 11 dòng B dùng "1–3." dạng dải (hợp lý với ĐO & GHI) |
| `ĐO & GHI` | Nhóm A: 0 case (Expected và Note); nhóm B: 134/145 (11 case B không có ĐO & GHI: 270, 277, 278, 301, 302, 303, 306, 307, 309, 320, 321 — xem MF-1) |
| `Chờ Q-nn` | A: 36 case = 10 Chờ toàn phần (011, 088, 111, 112, 164, 168, 171, 176, 190, 202) + 26 một phần — khớp `:614-615`; B: 21 — khớp |
| Note | A 220/220 có `Nguồn` + `Evidence`; B 145/145 có `Evidence`, 65 B không có `Nguồn` (hợp lệ: `Lý do thêm`); `❓ Cần chốt` A 35 / B 52 — khớp `:616` |
| Ma trận AC / BR → case | Tính lại tập case phủ cho 44 AC + 14 BR từ cột Trace BR (trừ 10 Chờ toàn phần): 0 chênh lệch so với ma trận; BR13 = 0 case nhóm A (ma trận ghi đúng "Chưa phủ nhóm A") |
| Tham chiếu chéo `[GNLS_nnn]` | 114 tham chiếu trong Pre / Steps / Expected / Note: 0 ID không tồn tại; đối chiếu mục đích case đích của 87 case có tham chiếu — đều đúng ngữ cảnh (đánh số lại sau gộp không làm lệch) |
| Trích spec phụ | US7 BR1 (khung 5 giờ, giờ làm mới = cuối khung), BR5 (chỉ % + giờ), BR6 (xác thực = SĐT đã xác thực), BR9 (3/3 → 3/30 = 10%) khớp [GNLS_178], [GNLS_183], [GNLS_188], [GNLS_191] |
| Q / GA | Mọi `Q-nn` trong case ∈ Q-01…Q-47, `GA-nn` ∈ GA-01…GA-22; bảng Q (`:527-575`) / GA (`:581-604`) khớp INTAKE (Q-30…Q-47 `:374-453`, GA-17…GA-22 `:478-485`, yaml `:558-565`) |
| Nội dung nhạy cảm | [GNLS_209]–[GNLS_212], [GNLS_211] mô tả bằng lời ("cặp dấu nhỏ hơn / lớn hơn như thẻ markup"), không có chuỗi tấn công nguyên dạng |

## 3. Anti-hallucination — nhóm A (220 case)

- **Trace thật:** 220/220 trỏ BR / AC có thật; 15 case ghi `— · ACn` cho AC không gắn BR (AC6, AC8, AC19, AC24, AC38, AC39, AC41…) đúng INTAKE §2.2.
- **Chuỗi UI nguyên văn:** các câu AC10 / AC17 / AC18 / AC22 / AC30 / AC31 / AC32 / AC33 / AC35 / AC36 / AC43 và "Hạn mức 5 giờ · đã dùng 0%" khớp spec từng ký tự; chuỗi còn lại trong Expected là tên cuộc / từ khoá của sổ dữ liệu.
- **Hành vi ngoài spec có nhãn:** nhóm ngày 2–7 / 8–30 (GA-09, [GNLS_016]), không giới hạn số cuộc ([GNLS_033], GA-07), lỗi mất mạng dùng chung câu AC30 / AC35 ([GNLS_109], [110], [168], [176], `[giả định Q-24]` / Chờ), từ khoá hiện đúng chữ đã gõ ([GNLS_052]–[054], [063], `[giả định Q-33]`), cam ≥ 80% / đen 100% cho cả 3 thanh E10 (GA-03, [GNLS_181], [186], [187]) — mọi chỗ đều ghi điều kiện, không trình bày như requirement.
- **10 case sửa khi gộp (kiểm từng case):**
  - [GNLS_121] (nhận bước 4 của P7-613): bước "chờ đủ 1 phút … mở L1" khớp GA-21 / Q-39; phân định Critical vs Medium rõ; đối chứng link hoạt động nằm ở [GNLS_218] — đạt.
  - [GNLS_143] (nhận đối chứng link của P7-614): Precondition có ảnh link hoạt động trước xoá; bước 3 "Link đã chia sẻ" để `Chờ Q-15` — đạt.
  - [GNLS_148] (nhận từ P7-606): bước 1 có đối chứng link LB1; Trace `BR8 · AC43 · GA-12 · GA-10 · BR1` — đạt.
  - [GNLS_210] (nhận P2-141 / 142): bước 3 vừa trích đoạn vừa tiêu đề; vế nội dung có điều kiện GA-02 (NA nếu BE chỉ tìm tiêu đề) — đạt.
  - [GNLS_127], [130], [146], [147], [148], [149] (B → A): Expected đã là tiêu chí pass ("Chỉ C3 bị xoá", "không hiện lại nội dung đã xoá", "tất cả hoặc không gì cả", vi phạm = Critical); phần ĐO & GHI cũ chuyển sang Evidence / `Chờ Q-18(c)(d)` / `Chờ Q-24`; 0 `ĐO & GHI` còn sót ở nhóm A — đạt. Một điểm nhỏ: Purpose [GNLS_149] hứa "không đưa về Cài đặt" nhưng Expected không assert (SF-2).
- **Phủ định / ngoài phạm vi** (`US3:34-35`: lưu trữ, xuất, khôi phục sau xoá, luồng chia sẻ, trang Lịch đã đặt, cách tính hạn mức) không có case nhóm A; "không có thùng rác" ở [GNLS_272] (B). Nội dung US1 / US4 / hàng F không bị bịa (chỉ kiểm mở đúng đích, phần trong `Chờ Q-25`, GA-13).

## 4. Độ phủ AC / BR (đếm lại)

| Nhóm | Kết quả |
| --- | --- |
| AC 44/44 | Mỗi AC có ≥ 1 case không Chờ toàn phần; AC mỏng nhất: AC7 (028, 037), AC20 (071), AC30 (109, 110), AC39 (160, 161) — đúng số ma trận |
| BR có case nhóm A | BR1…BR12, BR14 = 13/14; BR13 không có (không AC) — Thống kê `:617` ghi trung thực "13/14 có case" |
| BR "Đã phủ" nhưng vế rõ chữ trong spec chỉ ở nhóm B | **BR7** (ảnh Goni xoá, ảnh lưu máy còn: [GNLS_269], [270]), **BR8** (không ảnh hưởng hạn mức + xác thực SĐT: [GNLS_276]–[278]) — ma trận `:632-633` vẫn ghi "Đã phủ" và Thống kê "đủ 11, một phần 2"; cùng loại tình huống BR1 / BR5 lại ghi "Phủ một phần" (MF-1) |
| Hard gate data-integrity | Xoá một: [113]–[137] (cascade link / lịch / ảnh, hủy, lỗi mất mạng, lỗi giữa chừng Blocked Q-27, double-tap, xoá đang mở); xoá toàn bộ: [138]–[149]. Thiếu A: ảnh Goni bị xoá, hạn mức + SĐT giữ nguyên (đều ở B) |
| Hard gate security-test (GA-12) | (1) ranh giới tài khoản [196]–[202] (202 Blocked Q-27, đã khai); (2) cache sau đổi tài khoản [203]–[207]; (3) link thu hồi [121], [143], [208], [148]; (4) hiển thị an toàn [209]–[212] — đủ 4 bất biến |

Phân bố lớp (A, theo AC): AC không có Negative / Error trong A: AC1, 2, 7, 8, 9, 11, 15, 16, 20, 23, 24, 25, 29, 36, 37, 38, 39, 40, 42 (nhiều AC là hiển thị thuần, Error nằm ở nhóm B hoặc `Chờ`); AC không có Edge: AC1, 10, 13, 14, 20, 35, 38, 42. Chấp nhận được với spec UI-heavy nhưng chưa "đủ 3 lớp" (SF-6).

## 5. Findings

### Must-fix

| # | Severity | Vị trí | Vấn đề | Đề xuất | Metric / category |
| --- | --- | --- | --- | --- | --- |
| MF-1 | medium | `GONI-US3.md` B4 `:405-408` ([GNLS_269], [270], [272]), `:412-414` ([GNLS_276], [277], [278]); B6 `:443-455` ([GNLS_297]–[309], đặc biệt 301–303, 306, 307, 309 không có ĐO & GHI); ma trận `:632-633`, `:638`; Thống kê `:617` | Vế phụ BR7 / BR8 và toàn bộ BR13 là chữ trong spec (`US3:70`, `:71`, `:76`) nhưng không có AC nên viết ở nhóm B với Expected "Kỳ vọng theo BR7 / BR8 (vế phụ)…" — tiêu chí pass nằm ngoài nhóm A, trái định nghĩa nhóm B ("không phải tiêu chí pass", `_template.md`) và trái cách xử lý BR1 (BR-only vẫn ở A: [GNLS_196]–[201]). Hệ quả: (a) 6 case gắn `Hard gate: data-integrity` ([269], [270], [272], [276], [277], [278]) không tính phủ / không có tiêu chí pass chính thức dù GA-10 (`:592`) nêu rõ "xoá toàn bộ giữ hạn mức đã dùng + xác thực SĐT"; (b) BR7 / BR8 ghi "Đã phủ" và Thống kê "đủ 11, một phần 2" cao hơn thực tế; (c) BR13 = 0 phủ dù spec có câu rõ ("hai công tắc độc lập", "máy chưa cấp quyền thì công tắc tắt", "từ chối thì chỉ cách vào Cài đặt máy") | Chọn một trong hai và ghi quyết định: (i) chuyển [269], [270], [276]–[278] lên nhóm A (Trace BR7 / BR8 + GA-10, như quyết định Hồng với nhóm "Bất biến"), cân nhắc [298]–[303] (vế BR13 có câu rõ) lên A Trace BR13 — rồi cập nhật ma trận + Thống kê; hoặc (ii) giữ ở B, viết lại Expected các case này thành `ĐO & GHI` (bỏ "Kỳ vọng theo BR…") và đổi nhãn BR7 / BR8 thành "Phủ một phần" (Thống kê: đủ 9, một phần 4) | quality-acCoverage / ①-faithfulness (nhãn), `template-violation` + `coverage-label` |

Không có must-fix critical / high: 0 `no-such-ac`, 0 `out-of-spec-case` (case B ở MF-1 bám chữ spec, không bịa), 0 `ac-uncovered`.

### Should-fix

| # | Severity | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-1 | medium | Q-38 `:566`, GA-17 `:599`; [GNLS_114] `:192`, [GNLS_139] `:221` | Lỗ hổng đã biết: hộp thoại xoá một (E5) và xoá toàn bộ chỉ có case "Huỷ"; chạm ngoài hộp thoại / Back (Android) chưa có case (grep "chạm ngoài / Back" ở bước: chỉ 130, 149 [Back sau xoá], 167 [đổi tên], 213, 231, 232, 258, 286). Đây là biên data-integrity: thoát hộp thoại không được kích hoạt xoá | Thêm 2 case B (xoá một + xoá toàn bộ) Edge, Steps chạm ngoài / Back, Expected `ĐO & GHI` đóng hay không + bắt buộc "dữ liệu còn nguyên" ghi vào Evidence; hoặc đưa invariant "không xoá khi không bấm Xoá" lên A theo GA-17 sau khi BA trả lời Q-38 |
| SF-2 | low | [GNLS_149] `:231` | Purpose "không đưa về Cài đặt hay cuộc đã xoá" nhưng Expected bước 1–3 chỉ assert "không hiện lại nội dung cuộc đã xoá / menu trống"; Note nói màn sau mỗi lần Back ghi ở Evidence, không phải tiêu chí pass | Sửa Purpose bỏ "không đưa về Cài đặt" (hoặc thêm Expected nếu muốn assert, nhưng AC43 chưa nói) |
| SF-3 | medium | `TP-GONI-US3.md` `:7` (`status: Draft`), `:58` ("≈ 315 case … ≈ 33 Chờ"), `:301` ("Plan này chưa phát sinh Q mới"), `:331` (chỉ 1 dòng changelog) | Plan chưa đồng bộ sau gộp: thực tế 365 case (A 220 / B 145; 36 Chờ nhóm A), 18 Q mới (Q-30…Q-47), 6 GA mới (GA-17…GA-22), 6 case B → A, Q-46 chặn nhóm đồng bộ. INTAKE đã cập nhật (`:372-485`, `:558-579`), TP thì chưa | Thêm dòng changelog TP + cập nhật status / số liệu / mục 1.4 (GA-17…GA-22) + mục Q; sửa câu "chưa phát sinh Q mới" |
| SF-4 | low | Thống kê `:617`, ma trận BR `:632-633` | Nhãn BR7 / BR8 "Đã phủ" kèm chú thích vế phụ ở B — nhất quán với MF-1, chỉ sửa nhãn nếu chọn phương án (ii) | Đổi nhãn theo quyết định MF-1 |
| SF-5 | low | [GNLS_029] `:76`, [GNLS_038] `:88`, [GNLS_172] `:266` | 3 case chỉ assert "mở đúng đích" rồi `Chờ Q-25` phần còn lại, vẫn tính phủ AC8 / AC41 (Chia sẻ) — đúng GA-13 nhưng AC8 chỉ có 3 case, trong đó [GNLS_217] là hồi quy; nếu US4 / hàng F đổi đích, AC8 / AC24 / AC41 (Chia sẻ) mất phủ ngay | Ghi rõ trong Thống kê / ma trận: AC8, AC24, AC41 (Chia sẻ) phủ ở mức "đúng đích" (GA-13), chờ US4 / hàng F |
| SF-6 | medium | A theo AC (mục 4 trên) | `caseCompleteness`: 19 AC chưa có Negative / Error và 8 AC chưa có Edge ở nhóm A. Một số có tình huống lỗi thật trong spec: AC15 (bấm kết quả của cuộc đã bị xoá ở máy khác — hiện ở B [GNLS_253]), AC38 (không có / 1 chỗ khớp — B [GNLS_289]–[292]), AC42 / AC44 (tải hạn mức / E10 lỗi mất mạng — spec im, Q-24) | Không bắt buộc; nếu muốn nâng 4 → 5: thêm 1 Edge cho AC1 / AC20 / AC42 và chuyển hẳn các Error đã có ở B (253, 289–292) sang A khi Q-06 / Q-24 chốt |

### Nit

- NIT-1: Trace `E2` ([GNLS_046]) và `E8` ([GNLS_061]) là mã màn, không phải BR / AC — bỏ hoặc chuyển sang Note.
- NIT-2: B ghi Trace không có "(liên quan)" ở [GNLS_269], [270], [272], [275], [276], [278], [279], [280], [297]–[309], [363]–[365] — template §3.6 yêu cầu "(liên quan)" hoặc `N/A — QA bổ sung` (xử lý cùng MF-1).
- NIT-3: [GNLS_041] / [048] có kiểm chứng "log proxy" trong Expected nhóm A (đã đánh dấu "bỏ qua nếu proxy không đọc được") — nên chuyển phần proxy sang Evidence để Expected không phụ thuộc công cụ.

## 6. Chấm điểm (SCORING.md)

| Metric | Điểm | Lý do |
| --- | ---: | --- |
| ① Faithfulness | 4 | 0 `no-such-ac` / out-of-spec ở nhóm A; chuỗi UI nguyên văn; GA có điều kiện. Trừ 1: pass-criteria BR7 / BR8 / BR13 nằm ở nhóm B và nhãn "Đã phủ" BR7 / BR8 cao hơn thực tế (MF-1) |
| ② Attribution | 4 | Mọi khẳng định phủ có ID case; 114 tham chiếu chéo đúng; mọi finding ở đây có `file:line` verify-on-disk. Trừ 1: nhãn BR7 / BR8 "Đã phủ" (ma trận `:632-633`) dựa trên case gộp vế phụ mà vế phụ không có case nhóm A |
| ⑤ Contradiction | 5 | Không mâu thuẫn spec; không case tự mâu thuẫn; Q-46 / GA-01 nhất quán ([GNLS_119], [147], [326]–[337]); GA-04 phù hợp AC32 / AC33; TP lạc hậu so với case (SF-3) là chậm cập nhật, không mâu thuẫn nội dung |
| **Subtotal** | **13 / 15** | |
| acCoverage | 5 | 44/44 AC có case không Chờ toàn phần (tính lại từ cột Trace) |
| caseCompleteness | 4 | Happy / Edge / Error đủ ở AC trọng tâm (AC12, 21, 28, 33, 41, 43, 44); 19 AC thiếu Negative, 8 AC thiếu Edge ở nhóm A (SF-6) |
| defectQuality | n/a | design mode, chưa execute |
| automationStability | n/a | `automationPresent: false` (GA-14: manual, chưa có stack mobile) |

```
total = 40 × (13 / 15) + 60 × (avg(5, 4) / 5) = 34,67 + 54,00 = 88,67 → 89
gate: pass (0 must-fix critical/high; ⑤ = 5; ② không có pass-without-evidence; total ≥ 85)
weakDim: []
```

## 7. Gửi tiếp

- `gate: pass` → `continue-to-qa-wiki-logger` (không cần loop-back). MF-1 + SF-1 + SF-3 nên sửa trước sign-off / khi BA trả lời Q-38, Q-46; không chặn Phase 9.
- Không sửa test case / plan / run / defect (read-only). Chưa có dấu hiệu cần mở `HARNESS_BACKLOG`: weakDim rỗng.

---

# Loop 1 — re-review (qa-reviewer, design mode, loop 1)

> ID trong mục 1–7 ở trên là **ID loop 0** (365 case). Mục này dùng **ID hiện hành** (367 case), kèm `L0·nnn` khi cần đối chiếu. Ánh xạ: `wiki/qa/test-cases/_parts-GONI-US3/ID-MAP.md` mục "Loop 1".

## L1.1 Kết luận

**Total 91/100 (91,33) · gate: pass · 0 must-fix · 4 should-fix (low) · 1 nit.** MF-1 đóng; SF-1…SF-6 đóng (SF-6 đóng bằng lý do ghi trong Thống kê, không thêm case); SF-3 đóng (TP đã cập nhật, dù ID-MAP còn ghi "Không sửa"). Phát hiện mới (sót ở loop 0): INTAKE Q-30…Q-47 trỏ ID part-local (SF-L1-1).

## L1.2 Verify-on-disk (script tính lại trên bảng case mới, không tin số trong file)

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 367 dòng `[GNLS_001]…[GNLS_367]` liên tục, đủ 15 ô; A `:37-347` (001–233), B (234–367); Round `Todo ×3`, Error Code / Date / Tester trống; Manual test 367 |
| Category | A: Positive 105 · Negative 27 · Edge 80 · UI 1 · Security 20; B: Positive 15 · Negative 8 · Edge 86 · UI 14 · Security 4 · Performance 7 — khớp Thống kê `:609-626` |
| Chờ / ❓ | A: 41 case có `Chờ Q-nn` = 10 Chờ toàn phần (011, 088, 111, 112, 170, 174, 177, 182, 196, 215 — ánh xạ đúng 10 case loop 0) + 31 một phần; B: 18; ❓ Note A 41 / B 49 — khớp |
| `ĐO & GHI` | Nhóm A: 0 (Expected + Note); nhóm B: 129/134, 5 case B không có (308, 309, 311, 322, 323 — đều `Chờ`/ghi nhận, không khẳng định requirement) |
| Trace | 0 ô trống; 0 BR / AC ngoài BR1…BR14, AC1…AC44; `E2` / `E8` đã bỏ; mọi Trace nhóm B có "(liên quan)" hoặc `N/A — QA bổ sung` (NIT-2 đóng) |
| Ánh xạ ID loop 0 → loop 1 | Dựng lại từ ID-MAP: 365 → 365 đơn ánh phủ đủ mọi ID loop 0; 365 mục tiêu duy nhất; chỉ 2 ID mới (288, 289) không có nguồn loop 0 |
| Diff nội dung loop 0 → 1 (sau khi dịch ID trong tham chiếu) | 334/365 case **không đổi** từ Purpose tới Note; 31 case đổi đúng như khai: 124–126, 149–151, 202–208 (B→A, viết lại Expected / Note / Trace), 41, 48 (proxy → Note), 118 (Note: dải tham chiếu 119–126, 282), 155 (Purpose), 285 / 286 / 287 / 306–311 / 365–367 (Trace thêm "(liên quan)"), 46 / 61 (Trace). **Không có thay đổi ngoài khai báo** |
| Tham chiếu chéo `[GNLS_nnn]` | 115 tham chiếu: 0 ID không tồn tại, 0 `L0·` còn sót trong file case; tham chiếu trong 334 case không đổi dịch đúng (diff = 0); 12 tham chiếu mới ở 124–126, 149–151, 155, 285–289 trỏ đúng mục đích (143 = Xoá tất cả, 144 = menu trống sau xoá, 118 = xoá A1 đủ vế…) |
| Ma trận AC / BR → case | Tính lại tập case phủ cho 44 AC + 14 BR (trừ 10 Chờ toàn phần): 58/58 hàng khớp, 0 chênh lệch; mọi AC ≥ 1 case không Chờ (AC20 mỏng nhất: 071); BR13 có 7 case A |
| Bảng Q / GA | Mọi Q-01…Q-47 và GA-01…GA-22 tham chiếu ID tồn tại; 0 case dùng Q / GA mà thiếu trong bảng "Case liên quan" / "Case áp" |
| Chuỗi UI nhóm A | Script đối chiếu lại: mọi chuỗi trong dấu "…" của 13 case mới + các case cũ đều có trong spec hoặc là dữ liệu test; nhãn "Kết quả của lịch đã đặt", "Hạn mức mở lại" khớp `US3:76` |
| TP-GONI-US3 | status `Ready` (`:7`); bảng thực tế (`:79-88`) khớp **đúng** số đếm từ ID-MAP: P1 39+21, P2 28+15, P3 45+11, P4 43+9, P5 27+16, P6 26+22, P7 25+40 = 367, dải ID khớp; Q-30…Q-47 (`:330`), GA-17…GA-22 (`:134-141`), changelog `:361` |
| Thứ tự chạy (`:799-807`) | Chứa đủ ID mới: 124–126, 149–151, 202–208, 288 (đợt 3, "chỉ Huỷ / thoát hộp thoại"), 289 (đợt 5), 282 |

## L1.3 Đóng từng MF / SF

| # | Trạng thái | Kiểm chứng |
| --- | --- | --- |
| MF-1 | **Đóng** | Phương án (i). 13 case lên A (nhóm "Bất biến" cho BR7 / BR8, group BR13 cuối A6). Expected viết lại thành tiêu chí pass, mỗi case có `Nguồn: US3:70/71/75/76` và câu trích. [GNLS_124] (L0·269), [125] (L0·270), [126] (L0·272), [149]–[151] (L0·276–278) giữ `Hard gate: data-integrity — bất biến GA-10`, Critical khi vi phạm; [GNLS_202]–[208] (L0·297–303) chỉ assert câu BR13, phần không suy ra được giữ `Chờ Q-15 (a)/(b)` hoặc `Chờ Q-45`. Ma trận BR7 / BR8 ghi vế phụ ở A; BR13 "Phủ một phần"; Thống kê "14/14, đủ 11, một phần 3 (BR1, BR5, BR13)" — khớp tính lại. Case giữ B: [GNLS_282] (ảnh / tệp người dùng gửi, không có trong BR7) và [GNLS_306]–[311] (thuần ĐO & GHI / Chờ) hợp lý |
| SF-1 | **Đóng** | [GNLS_288] (xoá một), [GNLS_289] (xoá toàn bộ): Edge, nhóm B, Expected `ĐO & GHI` hành vi, kèm bất biến "không bấm Xoá mà dữ liệu thay đổi = Critical"; Q-38 / GA-17 cập nhật; đưa lên A khi BA trả lời |
| SF-2 | **Đóng** | Purpose [GNLS_155] (L0·149) "… không hiện lại cuộc đã xoá" — khớp Expected |
| SF-3 | **Đóng** | Xem bảng TP ở trên. Còn 1 tồn đọng tài liệu: ID-MAP `:24` ghi "Không sửa" (SF-L1-4) |
| SF-4 | **Đóng** | Ma trận `:627-647` và Thống kê `:617` nhất quán với case |
| SF-5 | **Đóng** | Thống kê ghi AC8 / AC24 / vế Chia sẻ của AC41 phủ mức "mở đúng đích" (GA-13), mất phủ nếu US4 / hàng F đổi đích |
| SF-6 | **Đóng (có lý do)** | Không thêm case. Thống kê liệt kê 27 AC chưa có Negative ở nhóm A — tính lại bằng script: đúng 27, đúng danh sách; lý do (AC hiển thị / điều hướng, spec không nêu lỗi, cột Mã lỗi BE trống; điều kiện lỗi có chữ trong spec đã có Negative: AC10, 18, 22, 30, 35) chấp nhận; con trỏ [GNLS_266] (AC15), [GNLS_325] (AC42 / AC44) đúng. Lưu ý số "27" tính chỉ Category Negative; nếu tính cả Security thì 19 (loop 0) — không mâu thuẫn |
| NIT-1 / 2 / 3 | **Đóng** | Trace bỏ E2 / E8; Trace B đủ "(liên quan)"; "log proxy" ở Note [GNLS_041], [GNLS_048], Expected không còn phụ thuộc proxy |

## L1.4 Soi 13 case mới chuyển nhóm

- **[GNLS_124]–[126], [149]–[151]:** mỗi case bám một câu spec (BR7 "Ảnh Goni đã tạo … cũng bị xoá khỏi Goni", "ảnh … đã lưu về máy thì không ảnh hưởng", "xoá vĩnh viễn, không có thùng rác"; BR8 "Không ảnh hưởng hạn mức đã dùng và trạng thái xác thực SĐT"). Không chuỗi UI ngoài spec; "Số điện thoại", "Chưa xác thực", "Xác thực số điện thoại để có thêm" nguyên văn `US3:58`, `:134`. [GNLS_124] / [125] Blocked (Chờ Q-27 / Q-25) đã khai, không tính phủ trái phép (Trace BR7 · GA-10 không có AC, phủ BR7 nhờ 113–140). [GNLS_149] số Y đọc từ môi trường (GA-03), không Pass / Fail theo con số — đúng.
- **[GNLS_202]–[208]:** Expected đều neo `BR13` bằng trích ngắn; câu không suy ra được → `Chờ`. [GNLS_204] (Android ≤ 12) chỉ assert "hai công tắc tắt" rồi `Chờ Q-45` — trung thực. Điểm nhỏ: [GNLS_203] / [205] bước 5 khẳng định sau khi chọn "Cho phép" công tắc **bật** (suy tự nhiên từ "bật lên sẽ xin quyền", spec không nói rõ) — nên thêm `[giả định BR13]` (nit L1-1).
- Phân loại lớp của 7 case BR13: UI 1, Positive 2, Negative 2, Edge 2 — cải thiện caseCompleteness BR13.

## L1.5 Findings còn lại

### Must-fix

Không còn.

### Should-fix (low)

| # | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- |
| SF-L1-1 | `INTAKE-GONI-US3.md` `:377`, `:382`, `:387`, `:392`, `:397`… (Q-30…Q-47, dòng "Ảnh hưởng: GNLS_…") | Các ID trong "Ảnh hưởng" là ID **part-local** (vd Q-33 "GNLS_112, 113, 114, 123" = P2 cũ, nay là [GNLS_052]–[054], [063]); intake không ghi chú điều đó, trong khi bảng Q ở case file (`:527-575`) dùng ID hiện hành → hai nguồn trỏ hai tập case khác nhau (sót ở loop 0, không phải lỗi mới của loop 1) | Thêm câu "ID trong 'Ảnh hưởng' là ID part-local, xem `ID-MAP.md`" hoặc thay bằng ID hiện hành (nguồn chân lý = bảng Q ở case file) |
| SF-L1-2 | `GONI-US3.md` `:799-807`, đợt 1 | "B6 trừ [GNLS_202]–[GNLS_208], [GNLS_306]–[GNLS_311]" — 202–208 nay thuộc **A6**, không còn B6 | Sửa thành "A6 trừ [GNLS_197], [GNLS_201], [GNLS_202]–[GNLS_208]; B6 trừ [GNLS_306]–[GNLS_311]" |
| SF-L1-3 | A theo AC (Thống kê `:619`) | Rationale loop 1 chỉ xử lý thiếu Negative; 8 AC chưa có Edge ở nhóm A (AC1, 10, 13, 14, 20, 35, 38, 42) không được nhắc tới | Thêm vào đoạn "Phân bố lớp" một câu cho Edge (hoặc thêm 1 Edge cho AC1 / AC20 / AC42 — không bắt buộc) |
| SF-L1-4 | `ID-MAP.md` `:24` | Dòng "SF-3 … Không sửa" lỗi thời — TP-GONI-US3 đã cập nhật (`:7`, `:61`, `:79-88`, `:361`) | Đổi thành "Đã sửa ở TP (qa-test-planner)" |

### Nit

- Nit L1-1: [GNLS_203], [GNLS_205] bước 5 thêm nhãn `[giả định BR13]` cho "Cho phép → công tắc bật".

## L1.6 Chấm điểm loop 1 (SCORING.md)

| Metric | Điểm | Lý do |
| --- | --- | --- |
| ① Faithfulness | 5 | 0 `no-such-ac` / out-of-spec; 13 case mới bám câu spec, GA có điều kiện, không chuỗi UI ngoài spec; không còn pass-criteria của vế có chữ trong spec nằm ngoài nhóm A; phần không suy ra được giữ `Chờ` |
| ② Attribution | 4 | Ma trận / Thống kê trung thực (BR7 / BR8 đầy đủ, BR13 một phần), tham chiếu chéo 0 lỗi, diff 334/365 không đổi, mọi finding có `file:line`. Trừ 1: INTAKE Q-30…Q-47 "Ảnh hưởng" trỏ ID part-local, lệch bảng Q ở case file (SF-L1-1) |
| ⑤ Contradiction | 5 | Không mâu thuẫn spec / GA; TP, INTAKE (GA / Q), case file nhất quán về 367 / A 233 / B 134, 22 GA, 47 Q |
| **Subtotal** | **14 / 15** | |
| acCoverage | 5 | 44/44 AC, 14/14 BR có case nhóm A (BR13 một phần), tính lại khớp ma trận |
| caseCompleteness | 4 | BR13 đã có đủ Positive / Negative / Edge; còn 27 AC chưa có Negative (đã giải thích, chấp nhận) và 8 AC chưa có Edge (chưa nhắc — SF-L1-3) |
| defectQuality | n/a | design mode |
| automationStability | n/a | `automationPresent: false` |

```
total = 40 × (14 / 15) + 60 × (avg(5, 4) / 5) = 37,33 + 54,00 = 91,33 → 91
gate: pass (0 must-fix critical/high; ⑤ = 5; không pass-without-evidence; total ≥ 85)
weakDim: []
nextAction: continue-to-qa-wiki-logger
```
