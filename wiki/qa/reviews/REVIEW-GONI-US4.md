# REVIEW — GONI-US4 (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-11-17 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design (chưa execute — không có test run / defect; không có automation) |
| Nguồn (AC-source) | `tailieu/[GONI] US4 - Đặt lịch cho Goni.md` (177 dòng, DRAFT 16/11/2026, `US4:<dòng>`) — đọc toàn bộ: BR1…BR18 `US4:66-83`, AC1…AC50 `US4:92-148`, OQ1…OQ8 `US4:163-170`. Spec phụ thuộc chỉ đối chiếu dòng dẫn: US7 Epic SĐT AC7 / AC8 (`07 [EPIC-SĐT] US7 …`:83-84), US3 AC33 (`US3:122`) |
| Artifact | `wiki/qa/test-cases/GONI-US4.md` (1064 dòng, 483 case: A 342 / B 141), `wiki/qa/test-plans/TP-GONI-US4.md`, `wiki/qa/intake/INTAKE-GONI-US4.md`, `_parts-GONI-US4/ID-MAP.md` + `BRIEF.md` (chỉ dùng tra) |
| Không FEAT spine | AC-source = BR + AC của US4; không contract §3 → ⑤ chấm theo chữ spec + nhất quán intake ↔ plan ↔ case |
| Quyết định coi là đã chốt (Hồng 17/11) | shift-left qua gate high-risk; giữ 3 hard gate; duyệt GA-01…GA-32 (áp có điều kiện); GA-07 (AND 3 điều kiện), GA-05 (G11 chỉ 2 nút); R1/R2/R3/R5 nhóm A blocking; 3 case P8 bổ sung; case `Chờ Q-nn` không tính phủ; `Blocked (Chờ Q-18)` là việc lúc chạy |
| Không đọc (danh sách cấm) | `qa-testcase-mobile`, ZALO-OTP-2, G032, NR-SUPPORT-01-S2, `_parts/EPIC-WS-US1-*`, TP-G032, TP-EPIC-WS-US1, INTAKE-G032, `wiki/qa/_backup/`, `tailieu/12-new-request-*`, `luong-dong-bo-gopany.html`; chuỗi tấn công không trích nguyên dạng (grep 0 payload trong file) |

## 1. Kết luận

**Total 89/100 (88,67) · gate: pass · 0 must-fix critical/high · 1 must-fix medium · 8 should-fix · 3 nit.**

Điểm mạnh (đều tính lại bằng script trên bảng case, không tin số trong file):
- 483/483 case có Trace thật: 0 `no-such-ac`, mã BR ∈ 1…18, AC ∈ 1…50; 197 trích `US4:<dòng> "…"` ở Note: số dòng đúng 100% (AC1 `:92`, AC9 `:100`, BR1 `:66`, BR18 `:83`, G11 `:58`, OQ1 `:163`), 17 lệch chữ chỉ do đổi dấu nháy hoặc diễn giải ngắn.
- Chuỗi UI trong "…" ở Expected nhóm A: 69 case có chuỗi không khớp nguyên văn spec, đã rà từng chuỗi — đều là dữ liệu test do case tự đặt (tên lịch, ví dụ `Race-M1`), thay `[tên]` / `[thứ ngày]` bằng giá trị, hoặc chữ lấy từ US7 AC7 / AC8 (`US7:83-84`: "Bạn đã dùng hết hạn mức miễn phí", "Xác thực số điện thoại", "Hết hạn mức, làm mới lúc HH:MM", "Bạn đã dùng hết hạn mức chat. Hạn mức sẽ làm mới lúc HH:MM.") và US3 AC33 "Đã xoá cuộc trò chuyện" (`US3:122`). 0 chuỗi bịa.
- Ma trận AC → case (50 dòng) và BR → case (18 dòng) khớp 100% tính lại từ cột Trace BR (bỏ 34 case Chờ toàn phần, bỏ `(liên quan)`, bỏ `(biên)`); chỉ lệch 2 trace phụ có `(liên quan)` ([GNDL_274] BR12, [GNDL_294] BR16) — đúng quy ước, không phải lỗi.
- Cột Round / Error Code / Date / Tester đúng quy ước (483 `Todo ×3`, trống ×3); Expected nhóm A 0 `ĐO & GHI` (16 lần nhắc tới nằm ở Note / tham chiếu sang case B); nhóm B 141/141 `ĐO & GHI`, 0 câu khẳng định kiểu requirement ngoài dòng `ĐO & GHI`; Evidence 483/483, Nguồn 342/342 nhóm A, `Lý do thêm` 138/141 nhóm B (3 thiếu: 466 / 467 / 468 — nit).
- Không bịa mã lỗi: Error Code 483 trống; cột "Mã lỗi BE" spec trống → [GNDL_094], [217], [218], [222], [313], [325], [388] ghi rõ "không bịa / Chờ Q-31".
- Hard gate: data-integrity (hạn mức Δ = số kết quả × 1 câu, chạy trùng 302–310, không vượt 5 lịch 311–315 + 15–23/177–181/222–225, cascade 314/330–335), security-test (GA-12 (1)…(4): 319–329; (5) màn khoá ở B 450–451), cross-service-e2e (265 Android + 266 iOS, 336–338, G11 + push 267–269, BR11 284–290) đều có case **nhóm A**. TP §4.2 đủ điều kiện phủ ở mức thiết kế.
- 14 số trong bảng Thống kê (A 342 / B 141; Positive / Negative / Edge / UI / Security / Performance A và B; Chờ toàn phần 34; Chờ một phần 19 + B 0; ❓ 59 / 11; Q-18 112 / 57; gate data-integrity 75 + 6, security-test 13 + 3, cross-service-e2e 25 + 0; theo mục A1 … B8; BR 18/18, AC 50/50; 14 dòng charter / PS) và Q-18 "169 case" đều đúng.
- 90 tham chiếu chéo `[GNDL_nnn]` giữa case: 0 ID không tồn tại, 0 tham chiếu trỏ sai đích sau đánh số lại (đối chiếu Purpose đích từng cặp); 5 tham chiếu US3 (`GNLS_121/122/127/147/281`) đều đúng nội dung.
- Mọi mã GA (31 mã khác nhau, ≤ GA-32) và Q (58 mã khác nhau, ≤ Q-61) trong cột Trace / Expected / Note đều nằm trong bảng GA-01…GA-32 / Q-01…Q-61; bảng Q và bảng GA khớp "Case liên quan / Case áp" (chỉ vài case áp mà không nhắc mã — xem SF-7).

## 2. Xác minh 5 lỗi agent gộp tự báo (xếp loại theo rubric)

| # | Lời khai | Kiểm chứng trên disk | Xếp loại |
| --- | --- | --- | --- |
| 1 | 3 case `[GNDL_140]`, `[141]`, `[189]` ghi "cross-service" thiếu "-e2e" | **Đúng**: `GONI-US4.md:219`, `:220`, `:286` ghi `Loại: … cross-service`; 25 case khác ghi `cross-service-e2e`. File **tự khai** 3 case này không đếm gate (`:835`). Nội dung 3 case đúng là chuỗi BE → app (giờ chạy theo UTC+7, xoá lịch rồi không chạy) nên nhiều khả năng là gõ thiếu | should-fix low (SF-1): hoặc đổi nhãn thành `cross-service-e2e` (gate 25 → 28; sửa `:831`, `:835`), hoặc ghi lý do không là E2E. Không ảnh hưởng điều kiện pass vì 25 case còn lại đã đủ chuỗi |
| 2 | Chú thích dưới Thống kê còn 3 ID cũ (193, 194, 265) | **Không còn trên disk**: `:835` hiện ghi `[GNDL_140], [GNDL_141], [GNDL_189]` = ID mới đúng (ID-MAP :242, :243, :303: 193→140, 194→141, 265→189). `[GNDL_193]`, `[194]`, `[265]` còn xuất hiện ở ma trận là case thật khác (A5 / A6). File sửa lúc 19:18 | **Đã đóng**, không phải finding. Memory / báo cáo gộp stale |
| 3 | `[GNDL_149]` (`Chờ Q-41`) vênh `[GNDL_310]` | **Đúng, và nặng hơn ghi chú**: `:230` bước 5 `Chờ Q-41: tại 08:00 lịch vẫn chạy, bị bỏ hay bị dời`; `:456` bước 4 khẳng định "Đúng 2 kết quả mới … H1 − H0 = đúng 2 câu" ở giờ hẹn kế ≤ 2 phút sau Chạy bù. BR7 `US4:72` nói hai lần chạy cùng lịch cách ≥ 1 giờ; Q-41 (`:743`) ghi "QA tạm: chỉ assert mỗi lần chạy xảy ra tính đúng 1 câu" — [GNDL_310] assert nhiều hơn QA tạm của chính Q-41. [GNDL_310] là case nhóm A hard gate (data-integrity + cross-service-e2e) và đứng trong ma trận AC49 / BR9 / BR10 như case không Chờ. File đã ghi vênh ở Note hai case + `:815` (minh bạch), nhưng Expected không gắn `Chờ Q-41` | **must-fix medium (MF-1)**. ① −1. Không nâng ⑤ vì BR7 ↔ BR10 / AC49 là mâu thuẫn của chính spec, file khai rõ, và [GNDL_149] không khẳng định điều ngược lại |
| 4 | Intake ghi "480 case" và ID trước gộp trong Q-33…61 / GA-19…32 | **Đúng**: `INTAKE-GONI-US4.md:12`, `:452`, `:667`, `:709` ghi 480 (thực tế 483 = 480 + 3 case P8, `ID-MAP.md` "483 dòng part → 483 case"). 53 / 64 tham chiếu `GNDL_nnn` ở §8 Q-33…61 và §9 GA-19…32 là ID part cũ (`:452`, `:601` có khai "ID trước gộp"); 442 / 483 ID đổi số. Ví dụ `:488` Q-41 "GNDL_201, GNDL_202" → đúng là [GNDL_148], [GNDL_149]; [GNDL_202] hiện là case "tab trống" của A5 | should-fix (SF-2): đổi sang ID hiện hành theo `ID-MAP.md` (bảng Q của case file `:697-763` đã dùng ID mới). ② −1 |
| 5 | 11 case nhóm B trace không có BR; 5 case nhóm A trace `— · AC21` | **Nhóm A: không phải lỗi**. [GNDL_089]–[093] `:149-153`: `— · AC21` đúng rule `qa-test-case-writing/skill.md` §3.5 ("Dấu `—` là lời khai chưa có BR, không phải ô trống") và `INTAKE:92` (AC21 → BR: `—`). **Nhóm B: số 11 không chính xác** — 12 case B không có mã BR: 2 là `N/A — QA bổ sung` hợp lệ ([403] `:594`, [479] `:691`); 9 chỉ có `ACn (liên quan)` ([362]–[364] `:532-534`, [372]–[373], [421]–[423], [456]); 1 là [483] `:695` trace `GA-13 · Q-15` (không có BR, AC, cũng không `N/A`) | should-fix low (SF-5) cho [483] + 9 case AC-only (rule §3.6: ghi BR liên quan nếu có, không có thì `N/A — QA bổ sung`). Không ảnh hưởng ① (AC-source thật, đều nhóm B) |

## 3. Anti-hallucination

- **① Faithfulness = 4.** 342 case nhóm A đều trace AC / BR thật, chuỗi UI nguyên văn, hành vi suy từ GA đều ghi điều kiện ở Note (GA-01 … GA-32) hoặc nhãn `[giả định …]`. Trừ 1: [GNDL_310] (MF-1) khẳng định ở nhóm A hành vi mà BR7 và QA tạm của Q-41 chưa cho phép (2 kết quả trong < 1 giờ sau Chạy bù).
- **② Attribution = 4.** Mọi claim phủ trong ma trận có ID case thật (tính lại 0 chênh); 90 tham chiếu chéo đúng; mọi finding ở đây có `file:line` đã verify. Trừ 1: INTAKE §8 / §9 trỏ 53 ID case cũ + "480" (SF-2) làm claim "Ảnh hưởng" của Q-33…61 không truy được; nhãn "Chờ toàn phần" của 14 case thực ra còn ≥ 1 bước không Chờ (SF-3).
- **⑤ Contradiction = 5.** Không case nào mâu thuẫn chữ spec / contract; 4 mâu thuẫn của spec (Đ-24, Đ-01, Đ-11, GA-05) đều khai (`:804-815`) và case theo hướng GA đã duyệt; Q-46 / GA-24 / GA-09 nhất quán giữa A4 / A8 / B; [GNDL_149] ↔ [GNDL_310] là vênh mức chắc chắn (MF-1), không phải case nói ngược nhau (149 không khẳng định ngược). Không flaky (design).
- **Subtotal 13 / 15.**

## 4. Độ phủ AC / BR (đếm lại)

- **AC 50/50** có ≥ 1 case nhóm A không Chờ toàn phần; 0 AC chỉ có case Chờ. BR 18/18 (BR7 vế "≥ 1 giờ" chỉ [GNDL_147]; BR14 phần ngày giờ chip kết quả Chờ Q-51 — ma trận ghi "Phủ một phần", đúng).
- **Không phủ ảo:** 34 case Chờ toàn phần bị loại khỏi ma trận (kiểm từng dòng); 19 case Chờ một phần chỉ tính phần kiểm được. Chiều ngược lại (nhãn quá thận trọng): 14 / 34 case ([GNDL_004], [005], [032]–[035], [085], [148], [149], [153], [159], [164], [165], [245]) có ≥ 1 bước Expected không Chờ (vd [245] `:366` bước 3 "tóm tắt không quá 100 ký tự" = chữ BR12 + GA-28) — chỉ làm ma trận hụt phủ, không thổi phủ (SF-3).
- **Happy / Edge / Error** (Category của case nhóm A không Chờ toàn phần, theo cột Trace; không tính `(biên)`): 7 AC không có Positive (AC4, 14, 15, 16, 18, 22, 31 — đều là AC hiển thị lỗi, đối ứng hợp lệ nằm ở case khác); **29 AC không có Negative** và **9 AC không có Edge**; **6 AC chỉ có Positive** (AC3 [007]; AC10 [042], [043]; AC13 [055]–[057]; AC27 [125], [126]; AC29 [150]–[152], [154], [155]; AC38 [197]–[201]) — nhiều AC thuần hiển thị không có nhánh lỗi, nhưng AC3, AC29, AC38 có thể thêm biên (SF-4).

## 5. Findings

### Must-fix

| # | Sev | Case · dòng | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| MF-1 | medium | [GNDL_310] `GONI-US4.md:456` (↔ [GNDL_149] `:230`, Q-41 `:743`, BR7 `US4:72`, Thống kê `:826`, ma trận BR7 `:851` / AC49 `:918`) | Case nhóm A, hard gate data-integrity + cross-service-e2e, bước 4 khẳng định "Đúng 2 kết quả mới (1 chạy bù, 1 giờ hẹn T2) … H1 − H0 = đúng 2 câu" khi giờ hẹn kế T2 còn ≤ 2 phút sau Chạy bù. BR7 nói hai lần chạy cùng lịch cách ≥ 1 giờ; Q-41 chưa chốt và "QA tạm" của chính Q-41 là chỉ assert mỗi lần chạy xảy ra tính 1 câu; [GNDL_149] ghi `Chờ Q-41` cho cùng tình huống. Nếu BA chốt "lần kế bị bỏ / dời", tester sẽ ghi Fail oan một case hard gate | Giữ bất biến "Δ % hạn mức = số kết quả thực tế × 1 câu, không có kết quả thứ ba / không trùng" ở bước 4; chuyển vế "đúng 2 kết quả" sang `Chờ Q-41`. Thêm [GNDL_310] vào danh sách "Chờ một phần" (19 → 20 ở `:826` và dòng đầu mục A `:33`), ghi nhãn Q-41 trong ma trận AC49 `:918` / BR10 |

### Should-fix

| # | Sev | Vị trí | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| SF-1 | low | [GNDL_140] `:219`, [141] `:220`, [189] `:286` | Loại ghi `cross-service` (thiếu `-e2e`); không đếm vào gate (`:835`), gate cross-service-e2e A = 25 | Đổi nhãn → `cross-service-e2e` rồi cập nhật `:831` (25 → 28) và `:835` (A3 + 2, A4 + 1), hoặc đổi thành nhãn khác và xoá câu `:835` |
| SF-2 | medium-low | `INTAKE-GONI-US4.md:12`, `:452`, `:667`, `:709` (480); `:456-568` (Q-33…61), `:603-616` (GA-19…32) | "480 case" lỗi thời (483); 53 / 64 tham chiếu case dùng ID trước gộp (vd `:488` Q-41 "GNDL_201, GNDL_202" → [148], [149]) | Đổi sang ID hiện hành theo `ID-MAP.md`; sửa 480 → 483 (480 + 3 case P8); bỏ câu "ID trước gộp" sau khi đổi |
| SF-3 | low | Thống kê `:825`, đầu mục A `:33`; 14 case liệt kê ở mục 4 | "Chờ toàn phần" định nghĩa là "kỳ vọng chính", nhưng 14 / 34 case còn bước không Chờ; ma trận BR12 / AC44 hụt [GNDL_245] | Ghi rõ định nghĩa "kỳ vọng chính Chờ" trong Thống kê, hoặc chuyển [GNDL_245] (và các case có assert độc lập) sang "Chờ một phần" để phần kiểm được tính phủ |
| SF-4 | low | AC3 [007], AC10, AC13, AC27, AC29, AC38 | 6 AC chỉ có case Positive; 29 AC không có Negative, 9 không có Edge (Category) | Thêm Edge cho AC3 (giờ "8 giờ sáng mai" sát nửa đêm / ngày mai khác tháng), AC29 (menu cho lịch hoàn thành), AC38 (mốc ngày khác múi giờ / sắp xếp cùng mốc); các AC thuần hiển thị còn lại không cần |
| SF-5 | low | [GNDL_483] `:695`; [362]–[364] `:532-534`, [372]–[373], [421]–[423], [456] | Trace nhóm B không có mã BR (1 case không có cả AC) | [483] → `N/A — QA bổ sung` (hoặc `BR9 (liên quan)`); 9 case AC-only thêm BR liên quan nếu có (vd AC13–15 → `BR2 (liên quan)`) |
| SF-6 | low | `TP-GONI-US4.md` front matter + `:59-60`, `:121`, `:316` | TP vẫn `status: Draft`, dải ID kế hoạch 001–570 / "ước 380–460", GA-01…GA-18, Q-01…Q-32; chưa cập nhật sau gộp (483 case, GA-19…32, Q-33…61) | Cập nhật TP (như tiền lệ GONI-US3 SF-3) trước sign-off |
| SF-7 | low | [GNDL_076] (GA-01 bảng `:772`, Note nhắc GA-07), [GNDL_472], [GNDL_470], [GNDL_480], [GNDL_037], [GNDL_268], [GNDL_295], [GNDL_453], [GNDL_302]–[GNDL_310] (GA-32) | Bảng GA "Case áp" liệt kê case mà Trace / Note không nhắc mã GA tương ứng (GA-30 cho [268], [295]; GA-32 cho 9 case 302–310; …) → điều kiện áp không ghi ở Note | Thêm mã GA vào Note (hoặc bỏ case khỏi cột "Case áp") |
| SF-8 | low | Plan P5 `:83`; mục A5 | Plan gán `data-integrity` cho P5 (đủ 5, cuộc BE tạo) nhưng 35 case A5 không ghi gate ở Note (`:835` có khai) — bất biến nằm ở A8 (311, 313, 315, 335) | Ghi gate ở [GNDL_222]–[225] (AC42) hoặc sửa plan cho khớp |

### Nit

- Trace có mã màn `G7` ([GNDL_105]), `G11` ([267]), `G13` ([291]–[293]) — hợp lệ như mã phụ (rule §3.1) nhưng không phải BR / AC.
- [GNDL_313] `:` dòng Expected "**Mã lỗi kỳ vọng:** Chờ Q-31" không đánh số bước (rule §2 cho phép riêng dòng này, nên đánh "4." để thống nhất).
- [GNDL_466], [467], [468] nhóm B thiếu `Lý do thêm` (138 / 141 có). [GNDL_042] Note "sắc độ ĐO & GHI" nằm ở case nhóm A (không ở Expected; thực chất tham chiếu sang B).

## 6. Chấm điểm (SCORING.md)

| Metric | Điểm | Lý do |
| --- | ---: | --- |
| ① Faithfulness | 4 | 483 case trace thật, chuỗi UI nguyên văn, GA có điều kiện; trừ 1 vì MF-1 ([GNDL_310]) |
| ② Attribution | 4 | Ma trận 0 chênh, 90 tham chiếu chéo đúng, finding có `file:line`; trừ 1 vì INTAKE trỏ 53 ID cũ + "480" (SF-2) và nhãn "Chờ toàn phần" lỏng (SF-3) |
| ⑤ Contradiction | 5 | Không mâu thuẫn spec / contract; mâu thuẫn spec (Đ-24, Đ-01, Đ-11, GA-05, BR7 ↔ BR10) đều khai; MF-1 chấm ở ① |
| **Subtotal** | **13 / 15** | |
| acCoverage | 5 | 50 / 50 AC có case không Chờ toàn phần (tính lại từ cột Trace) |
| caseCompleteness | 4 | Happy / Edge / Error đủ ở AC trọng tâm (AC1, 4, 9, 30–34, 41–45, 47–49); 29 AC không Negative, 9 không Edge, 6 chỉ Positive (SF-4) |
| defectQuality | n/a | design mode, chưa execute |
| automationStability | n/a | `automationPresent: false` (manual, chưa có stack mobile — GA-18) |

```
total = 40 × (13 / 15) + 60 × (avg(5, 4) / 5) = 34,67 + 54,00 = 88,67 → 89
gate: pass (0 must-fix critical/high; ⑤ = 5; không có pass-without-evidence; total ≥ 85)
weakDim: []
```

## 7. Gửi tiếp

- `gate: pass` → `continue-to-qa-wiki-logger`. MF-1 (medium) + SF-2 + SF-6 nên sửa trước sign-off / khi BA trả lời Q-41; không chặn Phase 9.
- Không sửa test case / plan / intake (read-only). Không có dấu hiệu mở `HARNESS_BACKLOG`: weakDim rỗng.
- Lưu ý chạy: 112 case A + 57 case B cần môi trường Q-18 (`Blocked (Chờ Q-18)`) — cổng cross-service-e2e không qua nếu thiếu môi trường (TP §4.2); đây là việc lúc chạy, không phải lỗi thiết kế.

---

# Loop 1 — 18/11/2026

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-11-18 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`), loop 1 (re-review sau sửa theo loop 0) |
| Mode | design (chưa execute; `automationPresent: false`) |
| Artifact đã đọc lại | `wiki/qa/test-cases/GONI-US4.md` (1072 dòng, 486 case), `wiki/qa/test-cases/_parts-GONI-US4/ID-MAP.md` (chỉ tra), `wiki/qa/intake/INTAKE-GONI-US4.md`, `wiki/qa/test-plans/TP-GONI-US4.md`; AC-source `tailieu/[GONI] US4 - Đặt lịch cho Goni.md` (177 dòng, đối chiếu dòng dẫn) |
| Cách kiểm | Script đọc bảng case (486 dòng, 15 cột) rồi đếm lại từ đầu; không dựa vào số trong file hay điểm loop 0. File case chưa vào git nên không diff được với bản loop 0 — đối chiếu bằng dòng dẫn trong report loop 0. Không đọc danh sách cấm; grep 0 chuỗi tấn công trong file |

## L1.1 Kết luận

**Total 94/100 (94,00) · gate: pass · 0 must-fix · 0 should-fix mới nặng hơn low · 5 finding mới mức low / nit (không chặn).**

Loop 0: MF-1, SF-1, SF-2, SF-3, SF-4, SF-6, SF-7, SF-8 và 3 nit **đã đóng hoàn toàn**; SF-5 **đóng gần hết** (còn 2 case [GNDL_372], [GNDL_373], xếp nit). 3 case mới [GNDL_484]–[GNDL_486] đạt: trace AC thật, chữ assert có trong spec hoặc GA đã duyệt, Expected đánh số theo bước. Hồi quy: số Thống kê, ma trận AC / BR, ID, số cột, GA ↔ case, tham chiếu chéo đều khớp đếm thật; intake không còn ID cũ sai; plan khớp số file case.

## L1.2 Kiểm chứng từng finding loop 0

| # | Trạng thái | Bằng chứng trên disk (đếm lại) |
| --- | --- | --- |
| MF-1 | **Đã đóng** | [GNDL_310] `GONI-US4.md:461`: Purpose "…Δ hạn mức = số kết quả thực tế × 1 câu (số kết quả `Chờ Q-41`)"; bước 4 chỉ khẳng định "nhiều nhất 2 … không có kết quả thứ ba; H1 − H0 = số kết quả mới thực tế × 1 câu", vế "→ đúng 2 kết quả, 2 câu" nằm sau `Chờ Q-41`. Note `:461` ghi "❓ Cần chốt: Q-41 (một phần …)". [GNDL_149] `:231` cùng hướng, Note liên kết ngược [GNDL_310]. [GNDL_310] có trong danh sách Chờ một phần (`:33`, Thống kê), ma trận BR10 `:861`, AC49 `:925`, bảng Q-41 `:748` ("[GNDL_148], [GNDL_149], [GNDL_310]"), đoạn mâu thuẫn `:820`. Không còn vế khẳng định vượt QA tạm của Q-41 |
| SF-1 | **Đã đóng** | [GNDL_140] `:220`, [GNDL_141] `:221`, [GNDL_189] `:288` ghi `cross-service-e2e`. Đếm lại gate nhóm A theo mục (Note có tên gate): data-integrity 78, security-test 13, cross-service-e2e 28; theo mục A1 2 / A3 11 + 2 / A4 13 + 1 / A5 3 / A6 6 + 2 + 6 / A7 13 + 10 / A8 30 + 11 + 9 — khớp Thống kê `:828-835` và tiêu đề từng mục A |
| SF-2 | **Đã đóng** | `INTAKE-GONI-US4.md:12`, `:452`, `:667`, `:709`: 486 case (480 còn lại ở `:667`, `:709` là "480 dòng part" đúng nghĩa, kèm "+ 3 case P8 = 483 sau gộp, + 3 Edge = 486"). 102 tham chiếu `GNDL_nnn` trong intake: 0 ID không tồn tại (ngoại lệ có chủ đích `GNDL_544–546` ID part, `:667`). Đối chiếu bảng Q của file case: 27 / 29 dòng "Ảnh hưởng" Q-33…61 khớp tập ID; GA-19…32: 10 / 14 khớp, 2 lệch là câu "AC … vẫn được phủ bởi [GNDL_157], [158], [160]" / "[GNDL_150]–[152]" ở GA-23 / GA-24 — đúng nội dung (đã đọc Purpose), không sai. Các lệch còn lại xem L1-1 |
| SF-3 | **Đã đóng** | Định nghĩa "Chờ toàn phần / một phần" ở `:842`. [GNDL_005] `:46`, [148] `:230`, [149] `:231`, [153] `:243`, [245] `:371` chuyển sang Chờ một phần, mỗi case có ≥ 1 bước không Chờ khớp phần phủ khai ở ma trận (vd [245] bước 3 "không quá 100 ký tự" + "Chạm để xem."). Đếm lại: Chờ toàn phần 29, Chờ một phần 25 — danh sách ở `:33` và Thống kê giống nhau từng ID, không giao nhau, mọi case có `Chờ Q` ở Expected (54) đều nằm trong 1 trong 2 danh sách. 9 case còn Chờ toàn phần dù có bước không Chờ có khai lý do (`:842`: bước chỉ là tiền đề đã phủ nơi khác) |
| SF-4 | **Đã đóng** | [GNDL_484] AC3 Edge, [GNDL_485] AC29 Edge, [GNDL_486] AC38 Edge (xem L1.3). Đếm lại theo Category của case nhóm A không Chờ toàn phần: AC không có Edge 9 → **6** (AC10, 13, 14, 16, 18, 27 — đều AC hiển thị thuần); 15 AC đủ Positive + Edge + Negative; 28 AC không có Negative (hầu hết AC hiển thị / thao tác không có nhánh lỗi), 7 AC không có Positive (AC4, 14, 15, 16, 18, 22, 31 — AC lỗi). Không bắt buộc thêm |
| SF-5 | **Đóng gần hết** | [GNDL_483] `:700` → `N/A — QA bổ sung` (GA-13 · Q-15 sang Note). [GNDL_362]–[364] `:537-539` → `BR2 (liên quan)`; [421]–[423] `:624-626` và [456] `:673` → `BR12 (liên quan)`. **Còn** [GNDL_372] `:547`, [373] `:548` chỉ `AC21 (liên quan)` (AC21 không gắn BR, lịch sử `:1072` có khai) — không có `N/A — QA bổ sung` như rule §3.6 → nit L1-2 |
| SF-6 | **Đã đóng** | `TP-GONI-US4.md:7` `status: Ready` (kèm giải thích chưa Executing); mục 0 `:33-45` (quyết định 17/11 + 18/11, mục 9–10); 1.3 `:74-122`: bảng "Sau gộp" P1…P8 = 61 / 68 / 64 / 55 / 51 / 55 / 57 / 75, tổng A 345 / B 141 / 486 — khớp đếm theo mục (A1 42 + B1 19 … A8 41 + B8 34) và dải ID `Dải [GNDL_…]` của từng mục; số thực tế `:122-125` = 29 / 25 Chờ, Q-18 171 (114 + 57), gate 78 / 13 / 28 — khớp; 1.4 `:157` GA-01…GA-32; 5.2 `:371-435` Q-01…Q-61. Bảng kế hoạch cũ ở `:76-87` ghi rõ "ID part trước gộp (kế hoạch)", không gây hiểu nhầm |
| SF-7 | **Đã đóng** | Đối chiếu bảng GA (GA-01…GA-32, `:776-807`) với mã GA xuất hiện trong từng case (Purpose / Pre / Steps / Exp / Note / Trace): 0 case "áp mà không nhắc", 0 case nhắc GA mà bảng không liệt kê, cả 32 mã |
| SF-8 | **Đã đóng** | [GNDL_220] `:335`, [222] `:338`, [223] `:339` Note ghi `data-integrity`; dòng giải thích đầu A5 `:296`; tiêu đề A5 `:292` "data-integrity 3" = đếm lại 3 |
| Nit 1 | **Đã đóng** | Token Trace nhóm A: chỉ `BRn`, `ACn`, `GA-n`, `—` (5 case AC21, đúng §3.5), `US3 BRn` (3), `(liên quan)` / `(biên)`; 0 mã màn G7 / G11 / G13 |
| Nit 2 | **Đã đóng** | [GNDL_313] `:465` "Mã lỗi kỳ vọng: Chờ Q-31" nằm trong bước 3, Expected đánh 2, 3, 4 |
| Nit 3 | **Đã đóng** | Nhóm B 141 / 141 có `Lý do thêm` (gồm [466]–[468] `:683-685`) |

## L1.3 Ba case mới (đọc từng cột)

| Case · dòng | Trace AC thật | Chữ assert ↔ nguồn | Expected theo bước | Ghi chú |
| --- | --- | --- | --- | --- |
| [GNDL_484] `:49` (A1, Edge, AC3) | BR1(a) · AC3 · BR5 · BR14 · GA-01 · GA-06 — AC3 `US4:94`, BR14 `US4:79`, AC27 `US4:121` đều có | "Đã đặt lịch" (AC1 / G2), "một lần, vào Mai lúc 08:00" (AC3 nguyên văn), "Không lặp lại" (G7), nhãn "Ngày" (AC27 nguyên văn), "Mai" (BR14); ngày 01/12/2026 và "lần tới" = suy từ "mai" + GA-06, gắn nhãn `[giả định GA-06]`; định dạng ngày không assert (GA-16) | Có: bước 3, 4, 5 (bước 1–2 là thao tác, bỏ số) | Biên nửa đêm + sang tháng (23:45 ngày 30/11), khác [GNDL_007] (giữa tháng). Cần giờ VN 23:45 cuối tháng: `Blocked (Chờ Q-18)` ghi rõ. Có trong bảng GA-01 / GA-06 / GA-16 (`:776`, `:781`, `:791`) |
| [GNDL_485] `:244` (A4, Edge, AC29) | BR4 · AC29 · AC32 · AC33 — `US4:124`, `:127`, `:128` | 5 mục menu + ghi chú "Chạy ngay tính vào hạn mức như một câu hỏi." (AC29 nguyên văn), "Chạy tiếp" thay "Tạm dừng" khi tạm dừng (AC29), "Đã tạm dừng lịch" (AC32), về "Đang hoạt động" (AC33) | Có: 1, 2, 3, 5 (bước 4 thao tác, bỏ số) | Dữ liệu LICH-B (`:1023`) có định nghĩa; khác [GNDL_152] (menu từ bảng Sửa lịch của lịch tạm dừng sẵn). Không có `Chờ`, đúng vì spec đủ chữ |
| [GNDL_486] `:313` (A5, Edge, AC38) | BR4 · AC38 · BR6 · GA-06 · GA-26 — AC38 `US4:134`, BR6 `US4:71` | "Đã chạy [ngày giờ]" + "mới trước" (AC38 nguyên văn); giữ 17/11 23:30 / 22:00 khi máy UTC+9 = BR6 "không đổi theo múi giờ của máy" + GA-06 (nhãn `[giả định GA-06]` ở bước 3, `[giả định GA-26]` ở bước 1); định dạng ngày giờ không assert | Có: 1 và 3 (bước 2 là đổi múi giờ, bỏ số) | `❓ Cần chốt: Q-48` có (Q-48 `:755` liệt kê [GNDL_486]; GA-26 `:801` và GA-06 `:781` có [GNDL_486]). Seed T5 phụ thuộc Dev: `Blocked (Chờ Q-18)` có |

Cả 3 case: 15 cột, `Todo ×3`, Error Code / Date / Tester trống, Evidence + `Nguồn:` + `Khác [GNDL_…]` đủ, Category `Edge case`, ID không trùng (486 ID liên tục 001…486, 0 trùng), có trong ID-MAP (`ID-MAP.md:7`, `:557-559`), có trong tiêu đề mục (`:37`, `:235`, `:294`: 42 / 42 / 36 case — đếm thật khớp). Trích `US4:<dòng> "…"` đối chiếu spec: 192 / 203 khớp nguyên văn, 11 còn lại chỉ rút gọn bằng "…" (vd [GNDL_484] BR14), không bịa chữ.

## L1.4 Rà hồi quy do lượt sửa

| Hạng mục | Kết quả |
| --- | --- |
| Tổng A / B | 345 + 141 = 486 (`:822` Thống kê). A1…A8 = 42 / 56 / 52 / 42 / 36 / 41 / 35 / 41 = 345; B1…B8 = 19 / 12 / 12 / 13 / 15 / 14 / 22 / 34 = 141 |
| Category A / B | Positive 143 / 2 · Negative 55 / 3 · Edge 133 / 113 · UI 2 / 15 · Security 11 / 3 · Performance 1 / 5 — khớp Thống kê |
| `❓ Cần chốt` / Q-18 | 61 / 11 và 114 / 57 — khớp |
| Gate | 78 / 13 / 28 (A); 6 / 3 / 0 (B) — khớp, và khớp theo mục |
| Ma trận BR → case (18 dòng) và AC → case (50 dòng) | Dựng lại từ cột Trace (bỏ `(liên quan)`, `(biên)`, `US3 BRn`, bỏ 29 case Chờ toàn phần): **0 lệch** ở cả cột "Case phủ" lẫn "(Chờ toàn phần, không tính …)"; 18 / 18 BR, 50 / 50 AC đều có ≥ 1 case không Chờ toàn phần |
| Không phủ ảo | Mọi case Chờ toàn phần bị loại khỏi ma trận (đã so từng dòng); 5 case chuyển sang một phần chỉ được tính phần có bước kiểm được (đã đọc Expected [005], [148], [153], [245], [149]/[310]); [GNDL_484]–[486] không `Chờ` toàn phần và có Expected tự đứng |
| Trùng ID / cột | 486 ID liên tục, 0 trùng; 486 / 486 dòng đủ 15 cột; Round `Todo ×3`, Error Code / Date / Tester trống |
| Expected | Nhóm A: mọi đoạn đánh số bước (1 đoạn dạng "1–5." ở [GNDL_325]); số bước có trong Steps, thứ tự tăng, 0 lệch; `ĐO & GHI` nằm ở Expected chỉ ở [GNDL_193] dưới dạng trỏ sang case B (như loop 0). Nhóm B 141 / 141 `ĐO & GHI` |
| Tham chiếu chéo | 1802 lần `GNDL_nnn` trong file: 0 ID không tồn tại; các tham chiếu mới ([GNDL_152], [199], [201], [007] trong 3 case mới; [311], [313], [315], [335], [337] ở dòng giải thích A5) đúng nội dung Purpose |
| INTAKE | 0 ID không tồn tại; 486 thay 480 ở các chỗ đếm case; không còn "ID trước gộp" sai (Q-41 → [148], [149] đúng) |
| Plan | status Ready; mọi số khớp (xem SF-6) |

## L1.5 Anti-hallucination

- **① Faithfulness = 5.** 345 case nhóm A trace AC / BR thật (0 `no-such-ac`, 0 `out-of-spec-case`); chuỗi UI nguyên văn hoặc GA đã duyệt có nhãn; [GNDL_310] hết khẳng định vượt Q-41; 3 case mới đúng spec.
- **② Attribution = 5.** Mọi claim phủ trong ma trận có ID thật (0 lệch); 1802 tham chiếu chéo + 102 tham chiếu intake: 0 ID sai; mọi finding ở đây có `file:line` đã verify. Các chỗ intake còn thiếu case (L1-1) là thiếu bổ sung, không phải claim sai, xếp suggestion.
- **⑤ Contradiction = 5.** Không case nào mâu thuẫn spec; 4 mâu thuẫn của spec + BR7 ↔ BR10 đều khai (`:809-820`) và nhất quán giữa [149] / [310] / Q-41 / ma trận. Không flaky (design).
- **Subtotal 15 / 15.**

## L1.6 Finding mới (tất cả low / nit, không chặn)

### Should-fix (low)

| # | Sev | Vị trí | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| L1-1 | low | `INTAKE-GONI-US4.md:488` (Q-41), `:516` (Q-48), `:610` (GA-26), `:613` (GA-29) so với `GONI-US4.md:748`, `:755`, `:801`, `:804` | Intake "Ảnh hưởng" / "Case áp" chưa cập nhật theo case file: Q-41 thiếu [GNDL_310] (MF-1); Q-48 và GA-26 thiếu [GNDL_486] (case mới); GA-29 chỉ nhắc [285], [286], bảng GA có [GNDL_284]–[286]. Hai tài liệu cùng nói về một Q nhưng tập case khác nhau | Thêm [GNDL_310] vào Q-41, [GNDL_486] vào Q-48 / GA-26, [GNDL_284] vào GA-29 trong intake khi sửa lần sau (không chặn Phase 9) |

### Nit

- **L1-2:** [GNDL_372] `:547`, [GNDL_373] `:548` Trace chỉ `AC21 (liên quan)` — AC21 không gắn BR, nhưng rule §3.6 yêu cầu `BR liên quan` hoặc `N/A — QA bổ sung`; đổi thành `N/A — QA bổ sung · AC21 (liên quan)` hoặc ghi BR liên quan nếu có.
- **L1-3 (có từ trước, loop 0 chưa bắt):** bảng Q `GONI-US4.md:744` Q-37 liệt [GNDL_035] (case `:82` chỉ nhắc Q-13) và `:767` Q-60 liệt [GNDL_305] (case `:456` chỉ nhắc Q-14, GA-32) mà case không nhắc mã Q tương ứng; 6 dòng Q khác liệt case "áp qua GA" nên hợp lệ. Thêm mã Q vào Note hai case hoặc bỏ khỏi cột "Case liên quan".
- **L1-4:** Mục "Sổ dữ liệu và thứ tự chạy" chưa nhắc 3 case mới: `GONI-US4.md:1025-1027` (A5 / B5) ghi chỉ cần seed T3 / T4 / T5 trong khi [GNDL_486] cần thêm máy đổi múi giờ (T12 / TZ-9) và seed T5 có đúng 2 lịch hoàn thành mới nhất — dễ đụng [GNDL_199], [GNDL_201] cùng dùng T5; [GNDL_484] cần giờ VN 23:45 ngày cuối tháng (T6 phụ thuộc ngày chạy) nhưng không có trong đợt nào ở `:1059-1063`. Thêm một dòng ghi dữ liệu / đợt cho [GNDL_484], [GNDL_486].
- **L1-5:** `TP-GONI-US4.md:16` và `INTAKE-GONI-US4.md:5` ghi spec US4 "178 dòng"; tệp thực tế 177 dòng (`wc -l`, như báo cáo loop 0).

## L1.7 Độ phủ (đếm lại)

- AC 50 / 50, BR 18 / 18, 0 AC chỉ có case Chờ. BR7 vế "≥ 1 giờ" vẫn chỉ [GNDL_147] + phần một phần [GNDL_148]/[149]; BR14 phần ngày giờ chip kết quả `Chờ Q-51` — ma trận ghi "Phủ một phần", đúng.
- Happy / Edge / Error: xem SF-4 ở L1.2 (AC không Edge 6; AC không Negative 28; AC không Positive 7).

## L1.8 Chấm điểm (SCORING.md)

| Metric | Điểm | Lý do |
| --- | ---: | --- |
| ① Faithfulness | 5 | 345 case nhóm A trace thật, chữ UI / GA có nguồn; MF-1 đóng; 3 case mới đúng spec |
| ② Attribution | 5 | 0 ID sai trong 1802 + 102 tham chiếu, ma trận 0 lệch, finding có `file:line` (L1-1 chỉ là thiếu bổ sung) |
| ⑤ Contradiction | 5 | Không mâu thuẫn spec; BR7 ↔ BR10 / Q-41 nhất quán ở [149], [310], ma trận |
| **Subtotal** | **15 / 15** | |
| acCoverage | 5 | 50 / 50 AC có case không Chờ toàn phần (dựng lại từ Trace) |
| caseCompleteness | 4 | 15 / 50 AC đủ Positive + Edge + Negative; 28 AC không Negative, 6 không Edge (đều AC hiển thị thuần), 7 không Positive (AC lỗi); AC trọng tâm đủ ba loại — chưa đủ cho 5 |
| defectQuality | n/a | design mode, chưa execute |
| automationStability | n/a | `automationPresent: false` (manual, GA-18) |

```
total = 40 × (15 / 15) + 60 × (avg(5, 4) / 5) = 40,00 + 54,00 = 94,00 → 94
gate: pass (0 must-fix critical/high; ⑤ = 5; không pass-without-evidence; total ≥ 85)
weakDim: []
```

(Loop 0 = 89; tăng 5 do ① +1 [MF-1 đóng] và ② +1 [SF-2, SF-3 đóng]; caseCompleteness giữ 4.)

## L1.9 Gửi tiếp

- `gate: pass` → `nextAction: continue-to-qa-wiki-logger`. loopIteration = 1, không còn must-fix → không escalate.
- L1-1 … L1-5 là nit / low, sửa khi BA trả lời Q-41 / Q-48 hoặc trước sign-off; không chặn.
- Không sửa test case / plan / intake (read-only). weakDim rỗng → không mở `HARNESS_BACKLOG`.
- Việc lúc chạy không đổi: 114 case A + 57 case B cần môi trường Q-18 (`Blocked (Chờ Q-18)`); cổng cross-service-e2e không qua nếu thiếu môi trường (TP §4.2).
