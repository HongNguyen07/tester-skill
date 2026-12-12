# REVIEW — ADM-003 Điểm GOni của gói dịch vụ (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-12 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design, shift-left (CHƯA execute: không có test run / defect; không có automation, nên `defectQuality` và `automationStability` = n/a) |
| Nguồn (AC-source) | `wiki/qa/features/ADM/_src/A003.md` (559 dòng, trích `A003:<dòng>`): đọc toàn bộ. AC mục 11 `A003:443-499` (AC01–AC39 do TP gán), Quy tắc `:266-298`, Ngoại lệ `:246-256`, PU-01 `:420-436`, TB-01…04 `:394-397` |
| Artifact | `wiki/qa/test-cases/ADM-003.md` (766 dòng; 358 case = A 261 / B 97), `test-plans/TP-ADM-003.md`, `intake/INTAKE-ADM-003.md`, `test-cases/_parts-ADM-003/ID-MAP.md`, `BRIEF.md` (chỉ dòng 17), `features/ADM/_brief-orchestrator.md`, `wiki/SCORING.md`, `qa-test-case-writing/skill.md` |
| Quyết định coi là đã chốt (Hồng 12/12) | shift-left Phase 2-3; 3 hard gate data-integrity + cross-service-e2e + multi-tenant-isolation; GA-01…GA-15 đã duyệt; mã AC01…AC39 |
| Chưa duyệt | GA-16 (`ADM-003.md:563`), GA-17 (`:564`) |
| Không đọc | danh sách cấm của brief §5; không đọc payload thật; case security chỉ mô tả bằng lời |

Phương pháp: (1) script máy trên cả 358 dòng case: 15 ô, ID trùng, Category / Round / Error Code / Date / Tester, Trace trống, đánh số Expected theo bước, `ĐO & GHI` ở nhóm A, nhãn Chờ / "KHÔNG tính phủ", thẻ GA ở Trace so với Note, thống kê, 296 cụm trích dẫn `A003:<dòng> "…"` đối chiếu với `A003.md`, near-duplicate; (2) đọc tay các case hard gate và vùng rủi ro: P1 (001-045), P2 (071-091), P3 (145-182), P4 (211, 213, 214, 226, 236, 240), P5 (281-297, 325), P6 (351-387), P7 (421-438), P8 (491-514). Không chạy được gì (chưa có build), nên mọi điểm là điểm thiết kế.

## 1. Kết luận

**Total 89/100 · gate: loop-back · 0 critical / 0 high · 3 must-fix (medium) · 9 should-fix · 3 nit.**

Gate = loop-back vì (a) `⑤ = 4 < 5` (hard gate theo SCORING.md), (b) còn 3 must-fix. Cả 3 đều là sửa nhãn / chuỗi tham chiếu / một bảng dữ liệu trong plan; không phải thiết kế lại. Loop 1 nhỏ.

Điểm mạnh (tự đếm lại, không tin số trong file):
- Cấu trúc sạch: 358/358 dòng đủ 15 ô; 0 ID trùng; Round đều `Todo`; Error Code, Date, Tester trống; 0 Trace trống; Expected 358/358 có số bước và mọi số đều tồn tại trong Steps; nhóm A 0 `ĐO & GHI`. Bảng Manual test, Thống kê (A 82/52/91/11/24/1, B 1/6/60/13/9/8; Gate 67 / 14 / 15; Automation 53; `❓` 21 / 35) khớp số đếm của tôi.
- AC coverage thật 39/39: mọi AC có ≥ 1 case nhóm A không bị "Chờ toàn phần" (đối chiếu từng dòng `A003:443-499` với bảng AC của TP, thứ tự và dòng khớp). Không có `no-such-ac`: mọi mã AC / Quy tắc / Ngoại lệ / PU-01 / TB / `1a5a5` / Mục 7, 8C trong Trace đều tồn tại trong spec.
- Trích dẫn: 284 / 296 cụm `A003:<dòng> "…"` khớp nguyên văn đúng dòng. 12 cụm còn lại là diễn giải trong dấu "…" hoặc lệch dòng (SF-5).
- Hard gate đủ case: data-integrity 67 case A (công thức × người dùng, tăng / giảm / bằng, hạn giữ, mua lẻ không đổi, atomic 211-217, nhấp đúp 238-239, Free 356 DN 240-242, không đặt lại khi chỉ sửa trường khác 078-085, bất biến GA-06, migration 435); cross-service-e2e 14 case A, có ca gộp đủ chuỗi admin → số dư → /plan ≤ 1 phút → đẩy + chuông → /goni ([DGGD_513] `ADM-003.md:377`); multi-tenant-isolation 15 case A (DN-X, DN-C, DN-D, 168-172, 232, 296, 308-309, 424, 427, 512).
- Quy tắc 03 / [368]-[370]: tôi kiểm lại `A003:268` (không có gạch ngang: "Không tự nhân, chia theo tháng" là chữ hiện hành), `A003:235` và `A003:413` lặp lại cùng ý. Giữ case là đúng; câu `BRIEF.md:17` mới là sai (xem SF-1). Case 368 (gói năm 10.000 ≠ 12 × 1.000), 369 (năm = tháng 1.000), 370 (sửa gói tháng không đổi gói năm) đều đo đúng vế đó, Expected không vượt chữ spec.
- Quy ước Chờ đúng: nhóm A `Chờ Q` trong Expected = 12 case (036, 091, 157, 226, 236, 237, 243, 244, 307, 426, 432, 438) khớp 11 "Chờ một phần" + 1 "Chờ toàn phần" ([226]); Note "KHÔNG tính phủ" nhóm A = 26 = 12 + 14 case GA-16 / GA-17 chưa duyệt (491-493, 496-499, 503-507, 510, 297); nhóm B "Chờ toàn phần" 7 case (177-180, 318-320) đều có Expected `Chờ Q`. Không Chờ hàng loạt cho Q-05 / Q-08 (đặt `Blocked` lúc chạy, Expected giữ nguyên spec): đúng chỉ thị Hồng.
- ID-MAP: 365 → 358, 7 case bị loại đều ghi ID đích hấp thụ, ID cũ = ID mới; số liệu theo part (P1 53, P2 48, P3 44, P4 45, P5 46, P6 44, P7 32, P8 46) khớp TP §1.3. Khoảng trống ID theo dải part là chủ ý, không reuse số đã xoá.

## 2. Anti-hallucination

- **① Faithfulness = 5.** Không có `no-such-ac`, không có `out-of-spec-case` ở mục A. Case mục B (97) đều có `Loại: QA bổ sung` + `Lý do thêm`, Trace "(liên quan)" / "N/A — QA bổ sung" (trừ P5, xem SF-4), Expected `ĐO & GHI` hoặc `Chờ Q` (một ngoại lệ [DGGD_325] là kết quả suy ra logic, đã nêu `Lý do thêm`).
- **② Attribution = 4.** Trừ 1: tham chiếu GA ở Trace thiếu ở 44 case (MF-1, vi phạm quyết định Hồng #4 và làm hỏng việc "rà lại nhóm case khi BA / Dev trả lời khác GA" của TP §1.4); 12 trích dẫn diễn giải / lệch dòng (SF-5); Q-27 chưa liệt kê hết case bị ảnh hưởng (MF-2).
- **⑤ Contradiction = 4.** Không case nào trái chữ spec hay contract (8D / 9 = N/A, không assert mã lỗi). Trừ 1 vì: (a) cùng một phần tử UI (chân thẻ Lưới `A003:368` ↔ `:105/:443`), [DGGD_002] và [DGGD_436] khẳng định hậu tố "/ người" trong khi [DGGD_107], [DGGD_109] không assert hậu tố đó và [DGGD_002] tự ghi Fail chỉ khi thiếu "1.000 điểm GOni" (MF-2); (b) TP §3.2 không còn khớp dữ liệu seed mà case dùng (MF-3). Không có run nên không chấm flaky.
- **Subtotal = 13 / 15.**

## 3. Chất lượng

- **acCoverage = 5.** 39/39 AC có case nhóm A tính phủ; 14/14 Quy tắc hiện hành, 11 Ngoại lệ (theo bước), PU-01, TB-01…TB-04 có case. Phủ có điều kiện: AC17 (SD9, atomic) chỉ có đúng 1 case lõi [DGGD_211] cộng các case Quy tắc 10 (213-217); AC25 chỉ [DGGD_427]; cả hai `Blocked` nếu chưa có fault-injection / ADM-004. Đây là điều kiện thực thi (TP §4.1), không phải lỗ thiết kế.
- **caseCompleteness = 4.** Phân bố nhóm A: Positive 82 / Negative 52 / Edge 91 / UI 11 / Security 24 / Performance 1; mỗi AC có ≥ 1 case, nhóm hành vi quan trọng (hộp thoại xác nhận, đặt lại tăng / giảm / bằng / 0, phạm vi DN, PU-01 theo trạng thái chủ DN, /plan định dạng số, Ngoại lệ 01-11) đủ Happy / Edge / Error. Trừ 1 vì lấy mẫu chứ không chạy script từng AC: AC04 (1 Positive, Negative đi qua 041 / 044), AC13 (2 Positive, biên 0 / mua lẻ nằm ở 150-155), AC27 (1 Positive, phần "sửa / đặt lại không toast" chỉ ở Expected case khác) mỏng lớp Error / Edge nếu đọc riêng từng AC.
- defectQuality = n/a (chưa execute); automationStability = n/a (chưa cấu hình, bị loại khỏi avg).
- **Total = 40·(13/15) + 60·(4,5/5) = 34,7 + 54,0 = 88,7 ≈ 89.**
- weakDim = [].

## 4. Findings

### Must-fix

| # | Sev | Case · dòng | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| MF-1 | medium | 44 case có `GA-nn` trong Note / Expected nhưng không ở cột Trace: 005, 006, 109, 157 (`ADM-003.md:171`, GA-17), 170, 282, 292-294, 296, 297, 300-306, 308-310 (GA-10 / GA-14 / GA-03), 312, 314, 317, 319, 321 (GA-10, GA-03), 362, 370, 443, 493, 505 (GA-08), 381 (GA-01), 432, 445 (GA-07), 444 (GA-11), 491 (GA-13), 508, 509, 516, 518, 529, 533-535 (↔ chỉ thị Hồng `_brief-orchestrator.md:78`, TP 1.4 `TP-ADM-003.md:169-189`) | Quyết định Hồng #4: case dựa GA phải ghi `GA-nn` ở Trace để khi BA / Dev trả lời khác thì lọc ra đúng nhóm. 44 case dựa GA nhưng Trace trống GA. Nặng nhất: [DGGD_157] Note ghi vế chữ thông báo chặn xoá so baseline "khi GA-17 được duyệt" nhưng Trace không có GA-17 (matrix `ADM-003.md:564` vẫn liệt kê 157 thuộc GA-17); ~20 case P5 dựa GA-10 (Web Push + chuông) không nêu. Ngược chiều: 13 case có GA ở Trace mà Note không ghi điều kiện áp (164-167, 215, 498, 499, 049, 052, 182, 255, 257, 393). | Thêm `GA-nn` vào Trace (sau BR / AC) cho 44 case; Note ghi điều kiện áp cho 13 case ngược chiều. Chỉ sửa nhãn, không đổi Expected. |
| MF-2 | medium | Q-25: [DGGD_002] `:41`, [DGGD_436] `:340`; Q-27: [DGGD_086] `:119`, [088] `:121`, [089] `:122`, [091] `:124`, [513] `:377` (↔ `A003:105/:443` ↔ `:368`; `A003:121` ↔ `:457`) | (a) Q-25: [002] và [436] khẳng định chân thẻ Lưới có "1.000 điểm GOni / người", trong khi [107] `:146`, [109] `:148` chỉ assert "1.000 điểm GOni" và ghi "hậu tố không assert (Q-25)"; [002] tự ghi Fail chỉ khi thiếu "1.000 điểm GOni". [436] còn không nằm trong cột "Case liên quan" của Q-25 (`:520`). (b) Q-27: các Expected đã chọn chữ `A003:121` nhưng không gắn nhãn `[giả định Q-27]` ngay trong Expected (skill §4). Bảng Q-27 (`:522`) liệt kê 086, 088-091, 094, nhưng Note của 088, 089, 091 không nhắc Q-27, và [513] (ca E2E hard gate, step 2 chép trọn nội dung `:121`) không có trong danh sách. Nếu BA chọn `:457` thì Expected của [513] đổi mà không ai biết. | (a) [002] và [436] chuyển phần "/ người" sang `[giả định Q-25]` hoặc chỉ assert phần chung như 107 / 109; thêm 436 vào Q-25. (b) Gắn `[giả định Q-27]` vào Expected của 086, 088, 089, 090, 091, 094, 513; thêm 513 vào bảng Q-27 và Note của 088 / 089 / 091. |
| MF-3 | medium | `TP-ADM-003.md:220-282` (TP §3.2) ↔ `ADM-003.md:711-759` | Mục "dữ liệu test trong case khớp TP §3.2": không khớp hoàn toàn. Case dùng 14 mã seed không có trong TP §3.2 (grep 0 kết quả trong TP): DN-A0 / DN-B0 ([146]), DN-A' / DN-B' ([156]), DN-B2 ([310]), DN-FR ([181]), DN-P1 ([149], [158]), DN-T ([182]), DN-Y ([169]), DN-Y1 / DN-Y2 ([315]), gói P-0U ([175]), P-1DN ([115], [149], [158]), P-DEL ([106], [117], [236]) và nhóm gói "TEST-…" của P6. TP (`:356`, dòng lịch sử) tuyên bố đã "sửa seed", nhưng ma trận seed chỉ có (a)-(d) của mục 3.2; người chạy đọc TP sẽ thiếu dữ liệu. Phần còn lại khớp: P-MR-T đúng 5 DN (A 3 người còn 700, B 1 người còn 300 + N1…N3), số chuẩn 6.000 / 2.000 / 1.500 / 500 (GA-14), DN-C / D / E / X, F / G / R / S1 / S2 / L / H / K / M / N, tham chiếu số case P3 145-182, P4 231 / 257, P5 292-318 đều đúng. | qa-test-planner thêm hàng cho 14 mã + nhóm "TEST-…" vào TP §3.2 (không sửa case). |

### Should-fix

| # | Sev | Chỗ | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| SF-1 | medium | `_parts-ADM-003/BRIEF.md:17` | Câu "QT03 'không tự nhân' bản cũ" là sai; `A003:268` hiện hành. Case [368]-[370] giữ đúng và đã có đính chính ở TP 1.3 và `ADM-003.md:9`, nhưng BRIEF vẫn mang câu sai. Nếu loop-back chạy lại writer theo BRIEF thì có nguy cơ bỏ 368-370. | Ghi chú đính chính trên BRIEF.md (hoặc xoá vế sai) trước khi re-run writer. |
| SF-2 | low | `INTAKE-ADM-003.md:462`, `:488-502` (YAML §14) | Stale sau Phase 3: `questions.total: 22` (thực 58, `:332`), `assumptions` chỉ GA-01…15 (thiếu GA-16 / 17), `splitParts` 7 part (thực 8), dòng `:462` còn ghi "đánh lại khi gộp" trong khi ID giữ nguyên. | Cập nhật YAML + câu `:462`. |
| SF-3 | low | 22 case nhóm A có Trace mở đầu bằng "—" nhưng thật sự kiểm Quy tắc: 491-493, 495-514 (vd [495] `:354` "— · Quy tắc 08", [512] `:375`, [513] `:377`) | Skill §3.2 / §3.5: "—" dành cho case không thuộc BR nào; ma trận (`:617`, `:616`, `:621`, `:622`) lại tính 495, 512, 513 là case phủ Quy tắc 08 / 07 / 12 / 13. | Đưa Quy tắc lên đầu Trace (vd "Quy tắc 08 · hồi quy R1"). |
| SF-4 | low | 16 case nhóm B P5 (312-327, vd `:429`, `:444`) và [451] `:462` | Trace "PU-01 (Gộp) · AC35 (liên quan)": phần PU-01 không có "(liên quan)" như skill §3.6 yêu cầu cho nhóm B. | Thêm "(liên quan)". |
| SF-5 | low | 12 trích dẫn: [155] `:168` và [530] `:480` (cite `A003:282`, chữ "bất kể doanh nghiệp đã dùng bao nhiêu" nằm ở `:223`), [089] `:122` (cite `:121` cho "số nguyên ≥ 0", chữ ở `:266`), [169] `:188` ("gói tháng và gói năm là 2 gói" không phải câu trong `A003:235`), diễn giải trong dấu "…": [016] `:59`, [045] `:97`, [080] `:111`, [083] `:115`, [427] `:328`, [439] `:343`, [499] `:359` | Trích đặt trong "…" phải nguyên văn, đúng dòng (attribution). | Sửa dòng hoặc bỏ dấu "…". |
| SF-6 | low | 35 case P1 (vd [011] `:53`, [013] `:55`, [017] `:61`, [026] `:72`, [043] `:94`) | Steps ghi "các trường bắt buộc khác theo Data" nhưng Data chỉ liệt kê một phần; 3 case ghi "trường khác hợp lệ theo form hiện tại" ([001], [011], [013]); skill §2 cấm "dữ liệu hợp lệ". | Thêm một dòng "gói nền P1" (Loại, Chu kỳ, Giá niêm yết, Số người dùng, Dung lượng, Thứ tự…) vào mục "Dữ liệu test" và dẫn từ Data. |
| SF-7 | low | [DGGD_240] `:228` (AC39) | Nhóm A Performance, Expected bước 5 "xong trong vài giây … ngưỡng tạm ≤ 10 giây … không tự Fail": đây là phép đo, không phải kết quả khẳng định (skill §2 cấm `ĐO & GHI` ở nhóm A). Phần "không nửa vời" của AC39 đã nằm ở 241 / 242. | Tách bước đo sang case nhóm B (hoặc ghi `Chờ Q-21` cho ngưỡng) và để 240 chỉ khẳng định hộp thoại "Cập nhật điểm GOni cho 356 doanh nghiệp?" + hoàn tất + không hiện toast. |
| SF-8 | low | [DGGD_284] `:239` ↔ Q-40 (`:535`) | Nhóm A khẳng định "bấm mục chuông → mở trang Goni" dù Q-40 hỏi chính điểm đó (spec `:433` không giới hạn kênh). Chấp nhận được vì Note đã nêu, nhưng nên gắn `[giả định Q-40]` trong Expected bước 6. | Gắn nhãn. |
| SF-9 | low | `TP-ADM-003.md:7` | `status: Draft` kèm chú thích Phase 3 đã gộp; theo cách của ADM-002 (SF-3 REVIEW-ADM-002) nên chuyển `Ready` khi đóng loop. | Cập nhật khi đóng loop. |

### Nit
- N-1 [DGGD_513] Trace "— · AC03 (liên quan) … Quy tắc 07 · Quy tắc 12 · Quy tắc 13" lẫn "—" với 3 Quy tắc chính (cùng SF-3).
- N-2 [DGGD_360] (UI viewport 375) Expected "không bị cắt mất chữ" gần với assert bố cục; GA-15 chỉ cho assert chữ + hành vi. Giữ nhưng ghi "quan sát".
- N-3 [DGGD_421] Trace "AC24 (đối chứng)" không phải mã trong spec (case là đối chứng suy ra từ `A003:403`); nên chuyển "(liên quan)" hoặc ghi rõ suy ra.

## 5. Điểm cần Hồng biết (không phải lỗi artifact)

1. **GA-16 / GA-17 chưa duyệt** chiếm 14 case nhóm A "KHÔNG tính phủ" (297 + 13 hồi quy R1-R6). Không duyệt GA-17 thì toàn R1 mất chuẩn (cần chụp baseline UI **trước** khi Dev cài bản có ADM-003): chặn sign-off hồi quy, không chặn design.
2. **Chặn sign-off (không chặn design):** Q-05 / GA-05 (cần bản có ADM-004 để xem số dư DN, ~mọi case đặt lại số dư), Q-08 (fault-injection cho AC17 và các case atomic: `Blocked` ≠ Pass nên gate data-integrity chưa thể ký), seed 356 DN, thiết bị nhận đẩy cho ca E2E [513].
3. **Q-27 (hai chữ khác nhau ở `A003:121` và `A003:457`) và Q-25 (chân thẻ Lưới)** là mâu thuẫn nội tại của spec, cần BA chốt; hiện case đã chọn `:121` / thẻ không hậu tố, đúng hướng nhưng nhãn chưa đủ (MF-2).
4. Vênh ví dụ `A003:486` (A = "2.000" nhưng A 3 người = 6.000) đã được xử lý đúng: [281] dùng DN-B (1 người) khớp 2.000; [282] dùng DN-A = 6.000 (GA-14, Q-19).

## 6. Hành động tiếp

`gate: loop-back` (loopIteration 0). Việc cho `qa-test-case-writer`: MF-1, MF-2 (+ SF-3, SF-4, SF-5, SF-6, SF-7, SF-8, N-1…N-3). Việc cho `qa-test-planner`: MF-3, SF-9. Sửa BRIEF.md (SF-1) **trước** khi re-run. Re-review sau loop 1 chỉ cần kiểm lại 44 case (Trace GA), nhóm Q-25 / Q-27, và bảng seed TP.

---

# Loop 1 — re-review (qa-reviewer, design mode, loopIteration 1)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-12 |
| Phạm vi đọc | `test-cases/ADM-003.md` (767 dòng, 358 case = A 261 / B 97, ID không đổi), `test-plans/TP-ADM-003.md` (§3.2 `:219-329`), `_parts-ADM-003/BRIEF.md:17`, `intake/INTAKE-ADM-003.md` YAML §14 (`:464-505`), `features/ADM/_src/A003.md`. Không đọc file cấm của brief §5 |
| Phương pháp | Script đếm lại độc lập, không tin số trong file: 358 dòng đủ 15 ô, 0 ID trùng, Expected đánh số khớp Steps (358/358), nhóm A 0 `ĐO & GHI`, nhóm B Expected `ĐO & GHI` / `Chờ Q` (ngoại lệ [325] vẫn đã nêu `Lý do thêm`), mọi case có `Evidence`; thẻ `GA-nn` ở Precondition / Steps / Data / Expected / Note so với Trace; Trace nhóm A so với AC01–AC39 / Quy tắc / Ngoại lệ trong spec; Trace nhóm B có "(liên quan)"; 316 cụm `A003:<dòng> "…"` đối chiếu nguyên văn với `A003.md`; mọi token `DN-…` / `P-…` / `TEST-…` trong case so với TP §3.2; thống kê (A 82/52/92/11/24/0, Gate 67/14/15, Automation 53, Chờ 12 A + 7 B, KHÔNG tính phủ 26 A + 7 B, `❓` 31/35) đếm lại khớp. Đọc tay: [001], [002], [005], [011], [013], [017], [086], [088]–[091], [094], [107], [109], [157], [240]–[242], [255], [284], [360], [421], [436], [496], [513] và seed của [106], [115], [117], [146], [149], [156], [158], [169], [175], [181], [182], [236], [310], [315] |

## L1.1 Kết luận

**Total 91/100 · gate: pass · 0 critical / 0 high / 0 must-fix · 8 should-fix mới (đều low) · 3 nit.** Cả 3 must-fix loop 0 (MF-1, MF-2, MF-3) đã đóng; ⑤ = 5 nên hết hard gate; total ≥ 85. Điểm trần 91 (không phải 94) vì còn vài chỗ attribution lệch nhỏ (L1.4), không chặn.

## L1.2 Đối chiếu từng mục của loop 0

| Mục | Trạng thái | Bằng chứng (verify trên disk) |
| --- | --- | --- |
| MF-1 GA ngoài Trace | **ĐÓNG** | Script: 0 case nào có `GA-nn` ở Precondition / Steps / Data / Expected / Note mà thiếu ở Trace (trước: 44). 199 case có GA ở Trace. [157] `ADM-003.md:171` Trace "… · GA-17", Note có "KHÔNG tính phủ"; GA-17 liệt kê đúng 14 case ([157], 491–493, 496–499, 503–507, 510) khớp bảng `:564` và INTAKE YAML; GA-16 chỉ [297]. Vế "ngược chiều" (13 case có GA ở Trace mà Note không ghi điều kiện: 049, 052, 164–167, 182, 215, 255, 257, 393, 498, 499) **chưa làm** → SF-L1-3 |
| MF-2(a) Q-25 | **ĐÓNG** | [002] `:41` và [436] `:340` có `[giả định Q-25: …chỉ Fail khi thiếu "1.000 điểm GOni", hậu tố ghi nhận]` ngay tại bước 3 / bước 5; [107] `:146`, [109] `:148`, [496] `:356` có `[giả định Q-25: hậu tố " / người" không assert]`; bảng Q-25 `:520` có đủ 002, 107, 109, 111, 436, 496 và ghi cách đổi Expected khi BA chốt. Các case đọc chân thẻ Lưới còn lại (011, 014, 079, 108, 110, 433) chỉ assert phần chung "N điểm GOni" nên không mâu thuẫn `A003:368` (xem SF-L1-8 về câu "mọi case") |
| MF-2(b) Q-27 | **ĐÓNG** (còn 2 case ngoài danh sách, SF-L1-1) | `[giả định Q-27: theo A003:121]` có ở Expected bước 4 của [086] `:119`, [088] `:121`, [089] `:122`, [090] `:123`, [091] `:124`, [094] `:128` (bước 5) và bước 2 của [513] `:377`; bảng Q-27 `:522` có 086, 088–091, 094, 513; Note 088 / 089 / 091 đều nhắc Q-27 |
| MF-3 seed TP §3.2 | **ĐÓNG** | Script: 68 token `DN-…` / `P-…` + 24 tên `TEST-…` trong case đều có trong TP (trước: 14 mã thiếu). TP mục (e) `:283-297` có DN-A0, DN-B0, DN-A', DN-B', DN-B2, DN-FR, DN-P1, DN-T, DN-Y, DN-Y1, DN-Y2; bảng gói `:236-240` có P-1DN, P-0U, P-DEL, "QA …", "TEST-…". Đối chiếu số liệu với Precondition của [146] (A0 3 người số dư 0, B0 1 người 0), [156] (A' 3 người 700, B' 1 người 300), [310] (B2 300, có chủ), [181] (FR 1 người còn 50, chu kỳ còn 12 ngày), [149] / [158] (P1 1 người còn 300), [182] (T hạn hôm nay), [169] (Y 36.000), [315] (Y1 300 / Y2 gói khác), [175] (P-0U), [106] / [117] / [236] (P-DEL) → khớp. Giá trị bảng "TEST-…" khớp cột Data của [351], [354], [361], [363], [368]–[370], [375], [376], [378], [382], [391], [392]. Còn lệch số đếm "21 gói" (SF-L1-5) |
| SF-1 BRIEF | **ĐÓNG** | `BRIEF.md:17` có đoạn "ĐÍNH CHÍNH (loop 1, SF-1)" nêu `A003:268` hiện hành, giữ 368–370 |
| SF-2 INTAKE YAML | **ĐÓNG một phần** | YAML `:464-505`: `questions.total: 58`, `assumptionsPendingApproval: [GA-16, GA-17]`, `splitParts` 8 part + kết quả 358 case. Câu `INTAKE-ADM-003.md:462` vẫn ghi "đánh lại khi gộp" (nit N-L1-1) |
| SF-3 / N-1 Trace "—" | **ĐÓNG** | Script: 0 case nhóm A có Trace mở bằng "—"; 22 case hồi quy 491–493, 495–514 đã có Quy tắc / Ngoại lệ (vd [495] `:354` "Quy tắc 08 · GA-08", [513] `:377` đủ Quy tắc 07 / 12 / 13). Ma trận BR→case khớp Trace (chênh duy nhất là biến thể có chú thích như "Quy tắc 14 (form sửa)") |
| SF-4 "(liên quan)" nhóm B | **ĐÓNG** | Script: 0 case nhóm B có mã AC / Quy tắc / Ngoại lệ / PU-01 / TB không kèm "(liên quan)"; 312–327 và [451] đúng |
| SF-5 trích dẫn | **ĐÓNG** (3 nit mới) | 313 / 316 cụm khớp nguyên văn đúng dòng (trước 284 / 296). 11 case đã sửa đều khớp. Còn 3 cụm lược chữ trong dấu "…": N-L1-2 |
| SF-6 Data P1 | **ĐÓNG** (còn 3 case ngoài P1, SF-L1-4) | Script: 35 case P1 có "theo Data" đều liệt kê đủ Loại / Chu kỳ / Trạng thái / Giá niêm yết / Số người dùng / Dung lượng / Thứ tự hiển thị. **Giá trị Data P1 không bị trình bày như ràng buộc spec:** mục "Dữ liệu test" dòng `"QA …"` (`ADM-003.md:748`) ghi rõ "Spec chỉ nêu bắt buộc cho Tên gói, Số người dùng ≥ 0, Điểm GOni; các trường còn lại giữ nguyên như bản dev hiện tại (`A003:319`) — giá trị trên là giá trị tester điền, không phải ràng buộc của spec"; tôi kiểm `A003:319` và `A003:266`, đúng chữ. Expected P1 không assert giá trị nền nào ngoài chữ spec (chỉ [005] nhắc "Thứ tự hiển thị" là tên ô theo `A003:376`) |
| SF-7 [240] | **ĐÓNG** | [240] `:228`: Category Edge case, không còn ngưỡng ≤ 10 giây; Expected chỉ khẳng định hộp thoại "Cập nhật điểm GOni cho 356 doanh nghiệp?", hai hộp thoại đóng, không toast, không treo / nửa vời; Note nêu rõ vế thời gian "KHÔNG assert, ĐO & GHI ở [DGGD_255]". [255] `:425` Performance, nhóm B, Expected `ĐO & GHI`, `Lý do thêm` + Q-21 / Q-37. Thống kê A Performance 1→0, Edge 91→92 khớp đếm; ma trận `:707` cập nhật |
| SF-8 [284] | **ĐÓNG** | `:239` bước 6 có `[giả định Q-40: mục chuông cũng mở trang Goni]`; Q-40 `:535` |
| SF-9 TP status | **CHỜ** | `TP-ADM-003.md:7` vẫn `Draft` kèm chú thích đúng; chuyển `Ready` khi orchestrator đóng loop (không phải lỗi) |
| N-2 [360] | **ĐÓNG** | `:286` "quan sát: không bị cắt mất chữ …; không assert bố cục — GA-15" |
| N-3 [421] | **ĐÓNG** | `:321` Trace "A003:403 · AC24 (liên quan)", Note giải thích đối chứng suy ra |

## L1.3 Kiểm hồi quy do sửa hàng loạt

- ID, số lượng, phân nhóm: 358 = A 261 / B 97, 0 trùng, 0 mất; ID-MAP không bị ảnh hưởng.
- Phủ: AC01–AC39 đều có ≥ 1 case nhóm A không "(liên quan)"; Quy tắc 01–04, 07–16 đủ; không mã AC / Quy tắc / Ngoại lệ nào ngoài khoảng của spec (0 `no-such-ac`).
- Việc bỏ "—" đầu Trace ở 22 case hồi quy không làm lệch ma trận BR (đã đối chiếu 14 Quy tắc) và không làm case nào mất khỏi AC.
- Thêm GA vào Trace 45 case: mọi GA thêm đều có chữ GA tương ứng ở Note / Expected (không gắn GA "cho đủ"); không đổi Expected (khớp lịch sử `:767`).
- Sửa [240] không làm mất phủ AC39: [241] (số liệu từng DN, không nửa vời) và [242] (Nhật ký 1 + 356 dòng) vẫn nhóm A và không có ngưỡng thời gian; vế "vài giây" nay chỉ ở nhóm B (ma trận `:707` nói đúng điều này, tiêu đề mục AC39 `:227` còn chữ "xong trong vài giây" là tên AC, chấp nhận).
- Hard gate: data-integrity 67 / cross-service-e2e 14 / multi-tenant-isolation 15 (đếm theo dòng `Gate:` trong Note nhóm A), nhóm B 0 — không đổi so với loop 0; [513] vẫn ca E2E gộp đủ chuỗi, nay có nhãn Q-27 và GA-03 / 08 / 10 / 14 ở Trace.
- Chờ / KHÔNG tính phủ: 12 case nhóm A `Chờ Q` ở Expected + 14 case GA-16 / 17 = 26 A; 7 B Chờ toàn phần. Không có "Chờ hàng loạt" mới.
- Không phát hiện hồi quy nghiêm trọng. Các tồn đọng bên dưới đều là sót trong phạm vi sửa chứ không do sửa gây ra.

## L1.4 Điểm tồn đọng mới (không chặn gate)

| # | Sev | Case · dòng | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| SF-L1-1 | low | [223] `ADM-003.md:209` bước 4; [243] `:232` bước 3 | Expected mô tả nội dung hộp thoại xác nhận theo chữ `A003:121` ("đặt lại theo 3.000 điểm / người dùng") nhưng không gắn `[giả định Q-27]` và không có trong bảng Q-27 `:522`. Nếu BA chọn `A003:457` ("đặt thành"), hai case này đổi mà không ai biết (cùng lỗi MF-2, chỉ còn 2 case, và đây là diễn giải ngắn trong ngoặc chứ không chép nguyên văn) | Thêm nhãn vào Expected 223 / 243, thêm 2 case vào bảng Q-27 |
| SF-L1-2 | low | [026] `:72`, [101] `:137`, [107] `:146` | Cụm trong dấu "…" lược chữ spec không có "…": [026] cite `A003:451` bỏ "(vượt giới hạn đề xuất)"; [101] cite `A003:168-169` ghép hai dòng với "→"; [107] cite `A003:367-369` ghép 3 dòng | Thêm "…" hoặc bỏ dấu trích kép |
| SF-L1-3 | low | 13 case: [049] `:388`, [052] `:391`, [164]–[167] `:182-185`, [182] `:412`, [215] `:199`, [255] `:425`, [257] `:427`, [393] `:451`, [498]–[499] `:358-359` | Vế "ngược chiều" của MF-1 chưa làm: Trace có GA mà Note không ghi điều kiện áp. Không làm hỏng lọc theo Trace (TP 1.4 vẫn đủ điều kiện) | Thêm một dòng "GA-nn: điều kiện áp" vào Note |
| SF-L1-4 | low | [351] `:275`, [354] `:278`, [520] `:470` | Còn viết "ô khác điền giá trị hợp lệ bất kỳ" / "ô khác hợp lệ" / "các ô khác hợp lệ" trong Data (cùng loại lỗi SF-6, ngoài 35 case P1 đã sửa). Skill §2 cấm "dữ liệu hợp lệ" chung chung | Dẫn tới dòng "Gói nền P1" hoặc liệt kê trường |
| SF-L1-5 | low | `ADM-003.md:749`, `TP-ADM-003.md:402` | Ghi "21 gói TEST-…" / "21 dòng"; thực tế bảng TP `:303-321` có 19 dòng = 24 tên `TEST-…` (24 tên có trong cả case và TP, khớp nhau) | Sửa con số thành 24 tên (19 dòng) |
| SF-L1-6 | low | `TP-ADM-003.md:7` | (= SF-9) `status: Draft` | Chuyển `Ready` khi đóng loop |
| SF-L1-7 | low | [001] `:40` Data | Giá niêm yết 199.000 trong khi dòng "Gói nền P1" nói Cơ bản = 99.000 (chỉ khác giá trị tester điền, không sai spec) | Thống nhất hoặc ghi lý do |
| SF-L1-8 | low | `ADM-003.md:520` (bảng Q-25) | Câu "mọi case có bước đọc chân thẻ Lưới gắn nhãn `[giả định Q-25]`" quá rộng: 011, 014, 079, 108, 110, 433 đọc chân thẻ Lưới không gắn nhãn (chỉ assert phần chung nên không mâu thuẫn) | Sửa câu cho đúng: chỉ case assert hoặc đề cập hậu tố mới gắn nhãn |

Nit: N-L1-1 `INTAKE-ADM-003.md:462` còn "(tạm theo part, đánh lại khi gộp)" trong khi ID giữ nguyên; N-L1-2 xem SF-L1-2 (3 cụm lược chữ, nit về attribution); N-L1-3 `ADM-003.md:227` tiêu đề nhóm AC39 còn "xong trong vài giây" (chỉ là tên tiêu chí).

## L1.5 Chấm điểm (theo `wiki/SCORING.md`)

- **① Faithfulness = 5.** 0 `no-such-ac`, 0 `out-of-spec-case` ở mục A; mục B đều có `Loại: QA bổ sung` + `Lý do thêm` + Trace "(liên quan)" / "N/A — QA bổ sung"; Expected nhóm A không còn phép đo. Giá trị Data P1 là dữ liệu tester điền, đã nêu không phải ràng buộc spec.
- **② Attribution = 4.** Đã đóng: Trace GA 44 case, trích dẫn 313 / 316, seed TP. Trừ 1 vì còn: 2 case Q-27 chưa gắn nhãn (SF-L1-1), 13 case GA không có điều kiện ở Note (SF-L1-3), 3 cụm trích lược chữ (SF-L1-2), con số "21 gói" sai (SF-L1-5). Mọi finding của tôi có file:line và đã verify trên disk.
- **⑤ Contradiction = 5.** Không case nào trái chữ spec / contract (8D / 9 = N/A). Hai chỗ spec tự mâu thuẫn (Q-25 `A003:105/:443` ↔ `:368`; Q-27 `A003:121` ↔ `:457`) đã gắn nhãn giả định tại bước, có trong bảng Q và nêu cách đổi Expected; TP §3.2 khớp seed của case. Không có run nên không chấm flaky.
- **Subtotal = 14 / 15.**
- **acCoverage = 5** (39/39 AC, 14/14 Quy tắc hiện hành, Ngoại lệ 01–11, PU-01, TB-01…04; không đổi). **caseCompleteness = 4** (không đổi: AC04 / AC13 / AC27 vẫn mỏng lớp Edge / Error nếu xét riêng từng AC — ý kiến, không phải lỗi). **defectQuality = n/a**, **automationStability = n/a** (chưa execute / chưa cấu hình, loại khỏi avg).
- **Total = 40·(14/15) + 60·(4,5/5) = 37,33 + 54,00 = 91,3 ≈ 91.**
- GATE: không có critical / high / must-fix; ⑤ = 5; không có finding thiếu evidence; total 91 ≥ 85 → **`gate: pass`**. `weakDim = []`.

```yaml
score:
  antiHallucination: { faithfulness: 5, attribution: 4, contradiction: 5, subtotal: 14 }
  quality: { acCoverage: 5, caseCompleteness: 4, defectQuality: n/a, automationStability: n/a }
  total: 91
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

## L1.6 Hành động tiếp

`gate: pass` → `continue-to-qa-wiki-logger`. Không cần loop-back. Việc gợi ý (không chặn) cho lần sửa kế hoặc khi có BA / Dev trả lời: SF-L1-1 (2 nhãn Q-27), SF-L1-3, SF-L1-4, SF-L1-5, N-L1-1. Orchestrator: chuyển `TP-ADM-003.md` `status: Ready` khi đóng loop (SF-9); vẫn nhớ điểm Hồng cần biết ở mục 5 (GA-16 / GA-17 chưa duyệt, Q-05 / Q-08 / seed 356 DN chặn sign-off, Q-25 / Q-27 chờ BA).
