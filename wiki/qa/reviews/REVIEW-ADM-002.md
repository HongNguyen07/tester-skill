# REVIEW — ADM-002 Kỳ thanh toán (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-12 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design, shift-left (CHƯA execute: không có test run / defect; không có automation → `defectQuality`, `automationStability` = n/a) |
| Nguồn (AC-source) | `wiki/qa/features/ADM/_src/A002.md` (718 dòng, trích `A002:<dòng>`): đọc toàn bộ; AC mục 11 `A002:586-661` (AC01–AC53 do QA đánh mã, INTAKE §2.3), QT `:342-376`, NL `:315-332`, TB-01…09 `:546-554` |
| Artifact | `wiki/qa/test-cases/ADM-002.md` (883 dòng, 428 case: A 322 / B 106), `test-plans/TP-ADM-002.md`, `intake/INTAKE-ADM-002.md`, `test-cases/_parts-ADM-002/ID-MAP.md`, `features/ADM/_brief-orchestrator.md` |
| Quyết định coi là đã chốt (Hồng 12/12) | shift-left Phase 2–3; hard gate data-integrity + security-test; GA-01…GA-13 đã duyệt; mã AC01–AC53 |
| Chưa duyệt | GA-14…GA-29 (writer đề xuất ở Phase 3) |
| Không đọc | danh sách cấm trong brief (qa-testcase-mobile, ZALO-OTP-2, G032, NR-SUPPORT-01-S2, `_parts/EPIC-WS-US1-*`, TP-G032, TP-EPIC-WS-US1, INTAKE-G032, `wiki/qa/_backup/`, `tailieu/12-new-request-*`, `luong-dong-bo-gopany.html`); không đọc payload thật, case security chỉ mô tả bằng lời |

Phương pháp: file ~560 KB nên kết hợp (1) script kiểm máy trên cả 428 case (cấu trúc 15 cột, đánh số Expected, trích dẫn `A002:<dòng>`, chuỗi UI trong "…", trùng lặp, thẻ AC / Q / GA) và (2) đọc tay các vùng rủi ro cao (case hard gate, race, migration, hiển thị an toàn, nhật ký, P1/P2/P4/P5/P6/P7/P8/P9). Phần P3 (case 158–203) và một số nhóm B (120–128, 191–203, 265–276, 321–335, 452–462, 540–547, P9 601–618) chỉ đọc lấy mẫu + script, KHÔNG đọc từng dòng.

## 1. Kết luận

**Total 86/100 · gate: loop-back · 0 critical / 0 high · 3 must-fix medium · 6 should-fix · 2 nit.**

Gate = loop-back do (a) `⑤ = 4 < 5` (hard gate theo SCORING.md) và (b) còn must-fix. Cả 3 must-fix đều là sửa nhãn / chữ trong vài case, không phải thiết kế lại; loop 1 nhỏ.

Điểm mạnh (đã tính lại, không tin số trong file):
- Cấu trúc sạch: 428/428 dòng đủ 15 ô, 0 trùng ID, Expected nhóm A đánh số theo bước, nhóm A 0 `ĐO & GHI`, nhóm B dùng `ĐO & GHI` đúng chỗ.
- Trace thật: không có mã AC / QT / NL / TB bịa; số dòng `A002:<dòng>` trong Note khớp spec ở mức dòng (đã kiểm từng cụm cho các case hard gate và mẫu P1/P2/P4–P9); chuỗi UI trong "…" khớp spec hoặc là dữ liệu test do case tự đặt.
- Mỗi AC trong 53 AC có ≥ 1 case nhóm A không bị gắn "KHÔNG tính phủ".
- Hard gate data-integrity (94 case A gắn gate trong Note) và security-test (58 case A) đều có case thật: migration QT18, RB01/RB02, duy nhất tên, xoá cứng, nhật ký; ma trận quyền R0–R7, SSO không có vai trò admin, hiển thị an toàn (GA-11, 14 case P9 561–574 chỉ mô tả bằng lời).
- Quy ước Chờ đúng ở các case đã đọc ([030] `Chờ Q-25` + `[giả định …]` + "KHÔNG tính phủ"; [498] "KHÔNG tính phủ").
- ID-MAP: 430 dòng part → 428 case; 2 case bị loại có ghi đích hấp thụ ([KYTT_296] → [KYTT_364] `ADM-002.md:282`, [KYTT_176] → [KYTT_017] `ADM-002.md:57`); khoảng trống ID theo dải part là có chủ ý (lệnh "không đánh lại số"), không phải mất case.

## 2. Anti-hallucination

- **① Faithfulness = 4.** Không có `no-such-ac`. Trừ 1: [KYTT_586] (`ADM-002.md:422`) khẳng định ở nhóm A "hạn = đúng 1 tháng kể từ ngày bắt đầu kỳ / đúng 12 tháng", trong khi `A004:95` và `A004:111` chỉ nói hạn điểm = "ngày hết hạn của kỳ" (suy diễn hành vi của feature khác, xem MF-2).
- **② Attribution = 4.** Trừ 1: 6 case ([439], [440], [442]–[445]) ghi "áp GA-06 / [theo GA-06]" cho hành vi mà GA-06 (INTAKE:432) KHÔNG nói; nguồn thật là GA-21 (chưa duyệt) (MF-1). Tham chiếu ngược Q/GA → case còn hở (SF-1).
- **⑤ Contradiction = 4.** Không case nào trái chữ spec / contract (8D/9 N/A, không assert mã lỗi). Trừ 1 vì MF-1 (case khẳng định như đã được GA duyệt) và MF-2 (Expected nhóm A vượt chữ nguồn). Không flaky / không có run để chấm flaky.
- **Subtotal 12 / 15.**

## 3. Chất lượng

- **acCoverage = 5** (53/53 AC có case nhóm A không "KHÔNG tính phủ"). Lưu ý đây là phủ danh nghĩa; phủ có điều kiện xem §5.
- **caseCompleteness = 4.** Theo Category toàn file, nhóm A: Positive 119 / Negative 87 / Edge 80 / UI 13 / Security 23 (nhóm B 0 Positive, đúng bản chất ĐO & GHI). Mức 4 là đánh giá có lấy mẫu; tôi KHÔNG chạy script riêng đếm Happy / Edge / Error cho từng AC, nên không liệt kê AC thiếu lớp nào. Một số AC hiển thị (UI, toast) thiên về Positive là hợp lệ.
- defectQuality = n/a, automationStability = n/a.
- **Total = 40·(12/15) + 60·(4,5/5) = 32 + 54 = 86.**
- weakDim = [].

## 4. Findings

### Must-fix

| # | Sev | Case · dòng | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| MF-1 | medium | [KYTT_439] `ADM-002.md:331`, [440] `:333`, [442] `:335`, [443] `:336`, [444] `:338`, [445] `:339` (↔ INTAKE:432 GA-06, INTAKE:454 GA-21) | Ghi "áp GA-06 / [theo GA-06]" cho vế "thao tác lỗi không ghi dòng Thay đổi dữ liệu". GA-06 (đã duyệt) chỉ nói kiểm quyền / RB01 / RB02 qua API và "không assert mã HTTP"; vế "lỗi mạng / lỗi hệ thống / sai dữ liệu một ô không ghi nhật ký, thử lại thành công ghi đúng 1 dòng" là GA-21 (Đổi kỳ vọng một vế, CHƯA duyệt). Hậu quả: nhãn che việc case hard gate data-integrity đang dựa vào GA chưa duyệt; nếu Hồng bác GA-21 thì các bước đó sai mà không ai nhìn ra từ nhãn. | Đổi "áp GA-06 / [theo GA-06]" thành "áp GA-21 (chưa duyệt)" ở các bước đó; đánh dấu rõ vế nhật ký là chưa tính phủ, phần toast / hộp thoại giữ dữ liệu vẫn tính phủ. Cập nhật cột "Case ảnh hưởng" của GA-21 cho khớp. |
| MF-2 | medium | [KYTT_586] `ADM-002.md:422` (↔ `A004:95`, `:111`, `:224`) | Expected nhóm A khẳng định "hạn = đúng 1 tháng kể từ ngày bắt đầu kỳ" / "đúng 12 tháng". Spec ADM-004 chỉ nói hạn điểm theo "ngày hết hạn của kỳ"; cách tính ngày thuộc ADM-004 (chính case cũng ghi ở GA-29). Đây là diễn giải hành vi feature khác, không phải chữ spec. | Giữ bước 4 "hạn bằng baseline cùng gói" (bám GA-29); bước 2–3 đổi thành "ĐO & GHI hạn thực tế, đối chiếu độ dài kỳ Tháng = 1 / Năm = 12" hoặc chuyển phần số tháng sang nhóm B. |
| MF-3 | medium | [KYTT_373] `ADM-002.md:294` (↔ GA-22 INTAKE:455, Q-46 INTAKE:399) | Case security-test: Note nói "KHÔNG tính phủ (áp GA-22 mới, chưa Hồng duyệt)" nhưng bước 6 trong Expected vẫn khẳng định như yêu cầu ("thao tác ghi khi mất Xem bị chặn, dữ liệu không đổi") và không có `Chờ Q-46` / `[giả định GA-22]` như quy ước Chờ ([030] làm đúng). Người chạy đọc Expected sẽ không biết đây là giả định. | Thêm `Chờ Q-46:` và `[giả định GA-22: …]` vào bước 6, giữ "KHÔNG tính phủ" ở Note. |

### Should-fix

| # | Sev | Chỗ | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| SF-1 | medium | Cột Trace / Note của 428 case ↔ `ADM-002.md:632` (GA-23), bảng GA-26 / GA-27, Q-49 | Tham chiếu ngược hở: GA-23 chỉ xuất hiện 1 lần (ở bảng GA, không ở case nào), GA-26 và GA-27 0 lần, Q-49 0 lần, Q-50 1 lần trong phần case. Bảng GA-23 liệt kê ~25 case nhật ký phụ thuộc R5 xem được Nhật ký, nhưng không case nào nói điều kiện đó ở Note. Khi Q-49 trả lời khác không tra ngược được case ảnh hưởng. | Thêm "áp GA-23 / Q-49" vào Note các case [421]–[434], [439]–[445], [448]–[450]; GA-26 / GA-27 / Q-50 tương tự. |
| SF-2 | medium | `INTAKE-ADM-002.md:532-533` (YAML §12) | YAML stale: `questions.total: 24`, assumptions chỉ GA-01..13, trong khi bảng đã có Q-01…Q-62 và GA-01…GA-29. | Cập nhật YAML (Q-62, GA-29, GA-14…29 chưa duyệt). |
| SF-3 | medium | `TP-ADM-002.md:7` | `status: Draft`, chú thích ghi "Ready khi Phase 3 gộp xong"; Phase 3 đã gộp. | Chuyển `Ready` khi đóng loop (hoặc ghi lý do giữ Draft, vd chờ duyệt GA-14…29). |
| SF-4 | medium | [KYTT_442] `ADM-002.md:335`, [237]/[238]/[246] (vd `:204`), [498] `:358` | Case nhận "Đổi kỳ vọng (một vế)" (GA-20, GA-21) hoặc "KHÔNG tính phủ" (GA-25): cần ghi bước nào bị ảnh hưởng ngay tại case (Expected hoặc Note). Hiện đa số nằm ở bảng GA và ID-MAP phần "Trạng thái phủ đổi ở bước gộp". | Mỗi case một dòng Note "vế chưa tính phủ: bước n (GA-xx)". |
| SF-5 | low | Skill `qa-test-case-writing/skill.md` (quy tắc ID "liên tục, B sau A") ↔ ID-MAP | ID-MAP có chủ ý lệch quy tắc ID (dải có khoảng trống, không đánh lại số). | Ghi 1 dòng ở đầu Thống kê của file case: "ID theo dải part, khoảng trống là chủ ý, đối chiếu ID-MAP" để người sau không coi là mất case. |
| SF-6 | low | 49 dòng có "phiên A / phiên B" trong `ADM-002.md` | Nghĩa rõ (2 tab / 2 tài khoản đồng thời) nhưng chữ "A / B" trùng với "nhóm A / nhóm B" ở Trace / Stats, dễ đọc nhầm (đặc biệt trong case ghi cả "nhóm B" lẫn "phiên B"). | Đổi thành "phiên 1 / phiên 2" hoặc "tab 1 / tab 2". Đây là cách gọi, không ảnh hưởng điểm. |

### Nit
- N-1 [KYTT_586] mô tả hơi dài, tách vế "kích hoạt đúng" khỏi "hạn" (xem MF-2).
- N-2 Một số Evidence ghi "video" cho case flaky-risk ([005], [034], [441]) là đúng; nên thêm tiêu chí "không assert mili giây" ở Steps cho đồng đều với [441].

## 5. Đánh giá việc chia GA-14…GA-29

**Cách chia hợp lý:** tiêu chí "đổi kỳ vọng" so với "quy ước thực thi / phạm vi / dữ liệu" đúng với thứ cần biết ở sign-off, vì nó trả lời "case nào chưa được tính phủ nếu Hồng chưa duyệt". Danh sách "đổi kỳ vọng" (GA-14, 15, 16, 20, 21, 22, 25) khớp với các case gắn "KHÔNG tính phủ" trong Stats (4 A + 16 B); nhóm còn lại (GA-17, 18, 19, 23, 24, 26, 27, 28, 29) không động tới chữ Expected.

**Rủi ro:**
1. **GA-21 đụng hard gate data-integrity.** 9 case nhắc GA-21 trong phần case (INTAKE:454 liệt kê [308], [310], [312], [439], [440], [442]…), có cả case gate data-integrity. Vì chỉ "một vế" nên các case vẫn được tính phủ; nhưng khi nhãn sai thành GA-06 (MF-1) thì rủi ro biến mất khỏi tầm nhìn. Đề nghị Hồng duyệt GA-21 riêng, không gộp.
2. **GA-22 / GA-25 làm giảm nhẹ phủ có thật:** [373] là 1 trong các case security-test, [498] thuộc luồng gói; cả hai KHÔNG tính phủ, nên security gate thực tế thiếu 1 case cho tới khi Q-46 chốt. Chấp nhận được vì số case security còn lại lớn.
3. **GA loại "quy ước thực thi" vẫn được tính phủ nhưng có điều kiện thật.** GA-23 (R5 xem được Nhật ký) là điều kiện tiền đề cho ~25 case nhật ký data-integrity; nếu Q-49 trả lời khác thì cả cụm bị chặn mà phủ danh nghĩa vẫn "đủ". GA-17 (Dev seed gắn / gỡ gói, nếu không có thì `Blocked`) và GA-29 / [586] (cần build ADM-004) cùng loại: phủ trên giấy, phụ thuộc môi trường. Số "53/53 AC" nên đi kèm số "phủ có điều kiện" khi báo Hồng.
4. **Duyệt cả lô một lần dễ che chi tiết.** Nên duyệt 7 GA "đổi kỳ vọng" từng cái (kèm Q), 9 GA "quy ước" có thể duyệt lô.
5. **Nhãn mã tạm** (GA-P5-01 + GA-P7-01 gộp thành GA-21): hai đề xuất nguồn gốc khác nhau (P5 lỗi UI, P7 nhật ký) gộp một mã khiến Hồng chỉ chấp nhận / bác bỏ cả hai cùng lúc; nên tách thành hai vế nếu Q-06 và Q-17 trả lời khác nhau.

## 6. Hard gate

- **data-integrity: đủ.** Migration QT18 + cân bằng RB01/RB02 + duy nhất tên + xoá cứng + nhật ký đều có case A. Điểm cần sửa: nhãn GA-06 → GA-21 (MF-1) và điều kiện GA-23 (SF-1).
- **security-test: đủ.** Ma trận R0–R7 / 4 quyền mới, SSO không có vai trò admin, thu hồi quyền khi đang mở hộp ([373], MF-3), hiển thị an toàn GA-11 (P9, mô tả bằng lời, không có payload thật). Giới hạn: không kiểm quyền qua API do chưa có contract (GA-06 / Q-06), nằm ở nhóm B hoặc `Chờ`, đúng quy ước.

## 7. Trạng thái nextAction

`loop-back-to-qa-test-case-writer` (loopIteration 0): sửa MF-1, MF-2, MF-3 + SF-1, SF-4 (chỉ nhãn / Note / Expected vế giả định); SF-2, SF-3 do orchestrator cập nhật intake / plan. Sau loop, nếu MF đóng và `⑤ = 5` thì total ≈ 90+ → pass.

---

# Loop 1 — re-review sau khi writer sửa (qa-reviewer, design mode, loopIteration 1)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-12 |
| Artifact đọc lại | `wiki/qa/test-cases/ADM-002.md` (888 dòng, **429 case = A 322 / B 107**), `intake/INTAKE-ADM-002.md` (§12 YAML + bảng GA), `test-plans/TP-ADM-002.md` (frontmatter + dòng 335), `test-cases/_parts-ADM-002/ID-MAP.md` |
| Nguồn đối chiếu | `A002.md` (dòng trích trong Note), `A004.md:95`, `:111`, `:224`; INTAKE:432 (GA-06), :454 (GA-21), :462 (GA-29) |
| Cách làm | Script độc lập: 429 dòng đủ 15 ô, 0 trùng ID, A 322 / B 107, đếm Category khớp bảng Thống kê (A: 119/87/80/13/23; B: 0/7/72/15/12 + 1 Performance); 3 case sửa ([373], [586], [619]) Expected đánh số khớp Steps. Đọc tay [373], [439]–[445], [448]–[450], [462], [575], [576], [586], [619], [389], [237]/[238]/[246]/[498]. Giới hạn như loop 0: chưa đọc từng dòng P3 và một số nhóm B. |

## L1.1 Kết luận

**Total 91/100 · gate: pass · 0 critical / 0 high / 0 must-fix · 1 should-fix (medium) · 4 nit.** `⑤ = 5`, không còn must-fix, total >= 85.

## L1.2 Đối chiếu từng mục loop 0

| Mục | Trạng thái | Bằng chứng on-disk |
| --- | --- | --- |
| MF-1 GA-06 → GA-21 ở [439], [440], [442]–[445] | **ĐÓNG** | `ADM-002.md:331, 333, 335, 336, 338, 339`: Trace có GA-21 (không còn GA-06), marker `[giả định GA-21 — chưa duyệt]` đặt tại bước Expected chứa vế nhật ký, Note ghi "Vế chưa tính phủ: bước n"; phần toast / hộp thoại giữ dữ liệu vẫn tính phủ. [575] (`:410`) cùng sửa. Bảng GA-21 (`:631`) liệt kê đúng bước từng case, INTAKE:454 khớp trừ [575] (xem nit N-L1-3). Không có hồi quy: [448]–[450] (`:344-346`) và [462] (`:518`) vẫn ghi GA-06 là ĐÚNG, vì GA-06 (INTAKE:432) nói rõ "bị từ chối, không có dòng Thay đổi dữ liệu mới" cho thao tác thiếu quyền. |
| MF-2 [586] suy diễn "đúng 1 / 12 tháng" | **ĐÓNG** | `ADM-002.md:422`: Expected bước 2–3 chỉ còn "hạn dùng điểm theo gói = ngày hết hạn của kỳ mà gói gắn", khớp chữ `A004:95` ("hạn dùng = ngày hết hạn của kỳ") và `A004:111`; bước 4 so baseline [GA-29]. Phần số tháng tách sang **[KYTT_619]** (`:547`): nhóm B (nằm sau `## B` dòng 426), Trace `R8 (liên quan) · QT18 (liên quan) · QT12 (liên quan) · GA-29 · Q-09`, Expected `ĐO & GHI` + "không Pass / Fail", Note "Lý do thêm" + `❓ Cần chốt`, đủ 15 ô, Expected đánh số 2/3/4 khớp Steps. Bảng GA-29 (`:639`) đã thêm [619]. |
| MF-3 [373] thiếu Chờ / giả định | **ĐÓNG** | `ADM-002.md:294`: bước 6 có `[giả định GA-22 — chưa duyệt; Chờ Q-46]`, Note giữ "**KHÔNG tính phủ**", Trace có GA-22. Câu "cách hiển thị ở bước 4 ghi ở case nhóm B" đúng: [KYTT_389] (`:503`, ĐO & GHI, Q-46). Bảng GA-22 (`:632`) khớp. |
| SF-1 tham chiếu ngược GA-23 / GA-26 / GA-27 / Q-49 / Q-50 | **ĐÓNG** | GA-23 có ở Trace + Note ("Điều kiện: R5 xem được Nhật ký (tiền đề GA-23, Q-49)") của [421]–[434], [439], [440], [442]–[445], [448]–[450], [575]; GA-26 ở [520]–[524], [528], [529] (Trace + Note); GA-27 ở 21 case Trace; Q-50 ở [434] (`ADM-002.md:325`) và bảng Q (`:604`). Script xác nhận đủ cả hai cột. |
| SF-2 INTAKE §12 YAML stale | **ĐÓNG** | `INTAKE-ADM-002.md:533` `total: 62` (Q-01…Q-62), :539-541 GA-01…GA-29, `approved` GA-01…13, `pendingApproval` GA-14…29, ghi rõ nhóm "đổi kỳ vọng" = GA-14, 15, 16, 20, 21, 22, 25 (khớp loop 0 §5). |
| SF-3 TP status Draft | **ĐÓNG (có lý do)** | `TP-ADM-002.md:7` vẫn `Draft` nhưng ghi lý do: case chưa thực thi, chờ duyệt GA-14…29, chuyển Ready khi đóng loop; số case 429 (A 322 / B 107) khớp file case; `:335` ghi lịch sử. Chấp nhận. |
| SF-4 ghi vế chưa tính phủ ngay tại case | **ĐÓNG** | Note [237], [238], [246] (`:204, 205, 213`) có "Vế chưa tính phủ: bước 2 / bước 1, phần chữ chú thích …"; [373] có "KHÔNG tính phủ (toàn case: bước 6 …)"; [498] (`:358`) có "KHÔNG tính phủ (toàn case: bước 3 …)"; [439]–[445], [575] có "Vế chưa tính phủ: bước n". |
| SF-5 giải thích khoảng trống ID | **ĐÓNG** | `ADM-002.md:643` ("Về ID: … có khoảng trống chủ ý … đối chiếu ID-MAP"), nêu cả [KYTT_619] là ID mới sau số lớn nhất. |
| SF-6 "phiên A/B" → "phiên 1/2" | **ĐÓNG, không hồi quy** | Còn 0 "phiên A / phiên B" (1 lần duy nhất là dòng nhật ký writer `:888` mô tả việc đổi). Mapping giữ đúng: header (`ADM-002.md:12`) ghi phiên 1 = admin A (tag `[A]`), phiên 2 = phiên P2 = admin B (tag `[B]`). Script: 0 step có `[A]` đi kèm "phiên 2 / P2" và 0 step `[B]` đi kèm "phiên 1" (tức mapping không đảo). "admin A" (49), "admin B" (69), "DN-A…" và "nhóm A / nhóm B" ở Trace / Stats không bị đổi nhầm: 0 chỗ "nhóm 1 / nhóm 2", "admin 1 / 2", "DN-1 / DN-2". Nghĩa "tab 1 / tab 2" ở [RT2] (`:532, :535`) là bản gốc, không phải sản phẩm của lần thay. |
| N-1 [586] dài | **ĐÓNG** | Đã tách vế "số tháng" sang [619]. |
| N-2 Evidence "không assert mili giây" | Mở, không ảnh hưởng điểm | Giữ nit. |

## L1.3 Anti-hallucination (chấm lại)

- **① Faithfulness = 5.** Không `no-such-ac`, không `out-of-spec-case`. [586] đã bám chữ `A004:95`, `:111`; [619] là nhóm B, Expected `ĐO & GHI`, không khẳng định như requirement. 53 AC không đổi.
- **② Attribution = 4.** Mọi claim loop 1 của tôi có `file:dòng`. Trừ 1 vì còn khoảng trống Trace ↔ Note (xem SF-L1-1): 73 cặp (case, GA-nn) với 69 case chỉ nhắc GA-nn ở Note, không có ở Trace, trong đó 4 case nhắc GA chưa duyệt: [213] GA-19 (`:183`), [247] GA-18 (`:214`), [561] GA-28 (`:395`), [128] GA-15 (`:455`) — các GA này chỉ là quy ước thực thi / phạm vi, không đổi Expected nên không phải must-fix.
- **⑤ Contradiction = 5.** Không case nào trái chữ spec. Vế dựa GA chưa duyệt (GA-20, GA-21, GA-22, GA-25) đều có marker tại bước Expected hoặc "KHÔNG tính phủ". [448]–[450] / [462] dùng GA-06 đã duyệt đúng nghĩa. Không flaky / không có run.
- **Subtotal = 14 / 15.**

## L1.4 Chất lượng (chấm lại)

- **acCoverage = 5** (53/53; [586] vẫn nhóm A, phủ AC liên quan; [619] không tính phủ do là nhóm B). Phủ có điều kiện vẫn như loop 0 §5 mục 3 (GA-17, GA-23, GA-29 / cần ADM-004).
- **caseCompleteness = 4** (giữ nguyên: mức lấy mẫu, không chạy script Happy / Edge / Error từng AC; loop 1 không đổi cấu trúc nhóm A, chỉ thêm 1 case B Edge).
- defectQuality = n/a, automationStability = n/a. weakDim = [].
- **Total = 40·(14/15) + 60·(4,5/5) = 37,3 + 54 = 91,3 → 91.**

## L1.5 Findings còn lại (không chặn gate)

### Should-fix

| # | Sev | Chỗ | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| SF-L1-1 | medium | 69 case, ví dụ [KYTT_089] `ADM-002.md:108` (GA-01), [148]–[153] `:141-146` (GA-03), [157] `:151` (GA-04), [213] `:183` (GA-19), [247] `:214` (GA-18), [561] `:395` (GA-28), [128] `:455` (GA-15) | GA-nn chỉ nhắc ở Note ("áp GA-nn", "đề xuất GA-nn", "(GA-01)") mà Trace không có. Phân bố: GA-01 ×28, GA-03 ×12, GA-11 ×10, GA-09 ×5, GA-04 ×4, GA-05 ×4, GA-07 ×2, GA-12 ×2, GA-08 / GA-10 / GA-15 / GA-18 / GA-19 / GA-28 ×1. Tất cả ở Note, 0 ở Precondition / Steps / Data / Expected. Quy ước brief §8.4: case dựa GA thì ghi GA-nn ở cột Trace. Lưu ý: script orchestrator nêu "mọi GA-nn đều có trong Trace" không khớp kết quả của tôi (tôi quét cả Note; có thể script chỉ quét 4 cột đầu hoặc chỉ GA chưa duyệt). | Thêm GA-nn tương ứng vào Trace; ưu tiên 4 case GA chưa duyệt ([128], [213], [247], [561]) để tra ngược khi Hồng duyệt GA-15 / 18 / 19 / 28. Nếu muốn chặt như ADM-003 (nơi lỗi này được tính must-fix) thì nâng thành must-fix; tôi giữ should-fix vì không đổi Expected, không làm sai phủ, và 65/73 cặp là GA đã duyệt. |

### Nit

- N-L1-1 `ADM-002.md:428`: "Một bảng, **106** case" stale, đúng là 107 (đã có [619]; bảng Thống kê `:647` đã đúng 107).
- N-L1-2 `_parts-ADM-002/ID-MAP.md` chưa ghi [KYTT_619] (đã biết, theo yêu cầu không tính must-fix).
- N-L1-3 `INTAKE-ADM-002.md:454` (GA-21 "Case ảnh hưởng") chưa có [575] và `:462` (GA-29) chưa có [619]; bảng GA trong file case (`:631`, `:639`) đã đủ — nên đồng bộ khi orchestrator chạm intake lần sau.
- N-L1-4 `ADM-002.md:633` (GA-23) ghi dải [439]–[445] nhưng [441] (toast tự tắt 8 giây, `:334`) không dựa nhật ký nên không có GA-23: sửa thành "[439]–[445] trừ [441]".

## L1.6 Hard gate

- **data-integrity: đủ**, nhãn GA đã đúng (GA-21 có marker, GA-06 đúng nghĩa ở [448]–[450]); điều kiện GA-23 giờ tra ngược được.
- **security-test: đủ**; [373] là case KHÔNG tính phủ có chủ ý, [389] (B) ĐO & GHI hiển thị khi mất Xem.

## L1.7 Score & nextAction

```yaml
score:
  antiHallucination: { faithfulness: 5, attribution: 4, contradiction: 5, subtotal: 14 }
  quality: { acCoverage: 5, caseCompleteness: 4, defectQuality: n/a, automationStability: n/a }
  total: 91
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```
