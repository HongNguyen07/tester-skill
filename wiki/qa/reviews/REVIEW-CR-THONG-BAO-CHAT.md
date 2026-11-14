# REVIEW — CR-THONG-BAO-CHAT (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-11-14 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design (chưa execute — không có test run / defect) |
| Nguồn | `tailieu/chat-notification-telegram-doc.md` (194 dòng, `TBCH-DOC:<dòng>`) — đọc toàn bộ, đối chiếu từng dòng trích. Tài liệu kỹ thuật của Dev, không phải spec BA (GA-01 / Q-01) |
| Artifact | `wiki/qa/intake/INTAKE-CR-THONG-BAO-CHAT.md` (472 dòng), `wiki/qa/test-plans/TP-CR-THONG-BAO-CHAT.md` (504 dòng), `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md` (478 dòng, 167 case: A 60 / B 107) |
| Không FEAT spine | AC-source = trục R-01…R-15 của intake + 9 kịch bản §6 (`TBCH-DOC:175-183`); không có contract §3 → ⑤ chấm theo câu chữ `TBCH-DOC` và tính nhất quán intake ↔ plan ↔ case |
| Quyết định coi là đã chốt | lane high-risk shift-left; `Chờ Q-nn` không tính phủ; GA-01…GA-11; a11y không bật (ngoại lệ có chủ ý); nhóm B dùng `ĐO & GHI` |

## 1. Kết luận

**Total 83/100 · gate: loop-back (loop 0 → qa-test-case-writer) · 1 must-fix high + 1 must-fix medium · 12 should-fix (+ 1 ghi chú nhỏ) · 5 nit.**

Điểm mạnh: 60/60 case nhóm A có Trace thật (R + dòng `TBCH-DOC` tồn tại và đúng chủ đề); 54/60 Expected bám đúng điều tài liệu nói ở dòng được trích; nhóm B (107 case) không bịa yêu cầu — mọi suy luận kỹ thuật đều gắn "dự kiến / đối chiếu / suy từ" và nằm sau `ĐO & GHI`. Số liệu Thống kê, ma trận theo R, bảng Q khớp bảng thật (đếm lại bằng script). Ghép 3 part không làm đổi nội dung case ngoài hai dòng Note đã khai ([TBCH_09], [TBCH_32]).

Lỗi chính: **sáu case nhóm A (TBCH_45–50) khẳng định "log không chứa nội dung tin" như tiêu chí Pass/Fail** — tài liệu không nói điều này (đây là bất biến QA tự suy, intake/plan xếp ở R-13 nhóm B, và chính intake Q-30 hỏi "`SafeLog` che dữ liệu nào?" chưa có trả lời). Theo SCORING, ≥ 1 out-of-spec trong nhóm A → ① ≤ 3, và must-fix high → gate loop-back. Ngoài ra có một số mâu thuẫn nhỏ giữa ba artifact (chi tiết §6, §8) làm ⑤ = 4.

## 2. Verify-on-disk (script, không tin số trong file)

| Kiểm | Kết quả |
| --- | --- |
| Số dòng case, ID liên tục, 15 ô | 167 dòng, `[TBCH_01]…[TBCH_167]` liên tục, mọi dòng bảng (kể cả group row) đủ 15 ô; A 60 (`:33-107`) / B 107 (`:115-239`) |
| Category | A: Positive 40 · Negative 9 · Edge case 11; B: Edge case 78 · Security 16 · Performance 6 · Negative 5 · UI 2 — khớp Thống kê `:326`; mọi giá trị nằm trong 6 giá trị hợp lệ |
| Round / Error Code / Date / Tester | 167/167 `Todo ×3`; Error Code, Date, Tester trống (không dùng Error Code cho `ERR-*`) — đúng skill §2 |
| ĐO & GHI | Nhóm A: 0 case có "ĐO & GHI" ở bất kỳ ô nào; nhóm B: 107/107 có "ĐO & GHI" đầu mỗi dòng Expected |
| Expected theo bước | Mọi số bước trong Expected đều tồn tại trong Steps (script, 0 lệch) |
| Note | A 60/60 có `Ưu tiên`, `Nguồn`, `Evidence`; B 107/107 có `Nguồn`, `Evidence`, `Loại: QA bổ sung`; B thiếu `Lý do thêm`: [TBCH_152], [TBCH_161], [TBCH_162] (SF-8) |
| Trace BR | Không ô trống; mọi `TBCH-DOC:<n>` ≤ 194; B 107/107 có "(liên quan)" hoặc `HQ-n` |
| Chờ (nhóm A) | 15 case có Note "Không tính phủ tới khi Q-nn đóng": [10, 11, 12, 23, 32, 37–43, 55–57] — khớp `:285`, `:327`. `Chờ Q-` trong cột Expected: 25 case (= 15 + 10 nhánh phụ [27, 28, 44–50, 60]) — khớp `:334` |
| Gray-box | A 26 = 17 cả case + 9 một bước; B 19 = 14 + 5; tổng 45 — khớp `:329`, TP `:144` |
| Theo R / HQ | 18 hàng (R-01…R-15, HQ-4/6/8): A / B từng hàng khớp `:340-357` |
| Bảng Q (35 dòng) | Cột "Case liên quan" khớp Q-nn tìm được trên từng dòng case (Chờ / A / B), trừ [TBCH_161] ghi `INTAKE-SUP:217 (Q-19)` — Q-19 của NR-SUPPORT-01, không phải Q-19 của TBCH (nit) |
| Tham chiếu `[TBCH_n]` | Mọi tham chiếu thuộc 1…167 và đúng case (đọc nội dung từng cặp, ví dụ [TBCH_45]→[01], [46]→[13], [47]→[24], [48]→[26], [49]→[22], [50]→[44], [54]→[31], [135]→[17]/[18]/[30]) |
| Nhãn tin | Nhãn `TBCH-<nn>-…` trong Steps / Data / Expected luôn mang đúng số ID của case; ngoại lệ: tên tệp `tbch-208.png/.pdf` ở [TBCH_40] (ID tạm trước ghép) — SF-7 |
| Ghép từ part | So 167 case với 3 part trong `_backup/…_parts/` qua `id-map.md`: Steps / Data / Expected / Precondition không đổi; chỉ Note [TBCH_09], [TBCH_32] khác (đúng changelog `:478`); phần khác biệt còn lại là đổi mã Q tạm → Q-21…Q-29 |
| Nguồn ngoài `TBCH-DOC` | `G027:88` (BR04 ngoại lệ @Mention của Zalo) ✓; `NR12:481` ("chưa có tab SUPPORT riêng", tab "Tất cả") ✓; `NR-SUPPORT-01-S1.md:75-79` — `[SUP1_44]`/`[SUP1_48]` lọc frame WebSocket, `[SUP1_45]` mở Trung tâm thông báo, tab Tất cả, khẳng định phủ định ✓ (đính chính ở [TBCH_32] đúng) |

## 3. Anti-hallucination — kiểm toàn bộ 60 case nhóm A

Quy ước: **OK** = Trace đúng + Expected nằm trong điều tài liệu nói ở dòng đó (hoặc suy trực tiếp từ sơ đồ / bảng, có nhãn GA). **OK\*** = đúng nguồn nhưng có phần suy luận / giả định đã khai. **✗** = có khẳng định tài liệu không nói.

| Case | Dòng nguồn đã đối chiếu | Kết quả |
| --- | --- | --- |
| 01 | `:176` "Không hiện popup; log … already_read", `:16`, `:61-66` | OK (thời điểm log ≈ W suy từ `:61` + `:145`) |
| 02, 03 | `:16`, `:25` / `:26`; `:145` | OK\* — quy tắc 1 (`:16`) tổng quát, §6#2 chỉ ví dụ dm; mở rộng sang group / channel hợp lý, đã ghi Note |
| 04 | `:16`, `:145`, `:54-59` | OK\* — hai cửa sổ liên tiếp là hệ quả của TTL, không có kịch bản §6 |
| 05 | `:175` "Sau ~8–10 giây … popup" | OK (Chrome chạy nền Bật = GA-04 đã khai) |
| 06, 07 | `:177` "Có hiện popup sau ~8–10 giây" | OK (hình thức OS / toast không assert) |
| 08 | `:17` "… tab khác …", `:24` | OK |
| 09 | `:178`, `:18`, `:106`, `:54-59` | OK\* — "đợt hai thay thẻ đợt một" suy từ "thông báo đợt sau tự thay thế" (`:178`) + TTL; thiếu nhãn `[giả định GA-02]` ngay trong Expected (SF-3) |
| 10, 11, 12 | `:178`, `:76-78`, `:62-63` | OK — đúng là Chờ (tài liệu không nói số lần nảy / nội dung thẻ) |
| 13 | `:55-56`, `:144` | OK |
| 14, 15 | `:54-59`, `:24` | OK\* — Pass/Fail ở mốc 7s / 9s là hệ quả TTL 8 s; plan §3.4 đã chốt A |
| 16 | `:27`, `:183` "Giữ nguyên cửa sổ 120 giây …" | OK |
| 17 | `:25`, `:180` | OK (thêm A cùng nhận — `:25` "mọi thành viên trừ người gửi") |
| 18 | `:26`, `:181` | OK |
| 19 | `:24` "Người còn lại" | OK\* — "tab khác của người gửi không nhận" là suy từ "người còn lại" (SF-5) |
| 20 | `:26`, `:93`, `:181` | OK\* — như 19 |
| 21 | `:27`, `:183` | OK |
| 22 | `:142`, `:183` | OK |
| 23 | `:22`, `:27`, `:146` | OK — Chờ Q-12 |
| 24 | `:143`, `:179`, `:53` | OK |
| 25 | `:28`, `:141` | OK (chỉ assert "không đi digest") |
| 26 | `:141`, `:53` | OK (không `window_open` suy từ thứ tự `:53` → `:54`) |
| 27 | `:29`, `:32` | OK |
| 28 | `:29` "Tức thì", `:95` | OK\* — "Có thẻ thông báo giao việc" không có trong tài liệu (MF-2) |
| 29 | `:24`, `:29`, `:32` | **✗ một phần** — bước 6 "chuông của B có bản ghi cho việc được giao" không có trong tài liệu (MF-2) |
| 30 | `:67-69` | OK |
| 31 | `:194` | OK |
| 32 | `:67-69`, `:27` | OK — Chờ Q-12, Q-13 |
| 33–36 | `:75-78`, `:106`, `:24-27` | OK |
| 37–40 | `:62-63`, `:75` | OK — Chờ Q-05 (tài liệu không mô tả nội dung) |
| 41–43 | `:70` | OK — Chờ Q-06 |
| 44 | `:72-73`, `:97`, `:146` | OK\* — "7 thành viên không làm chậm người có thiết bị" và Trace `§6#8` là suy / ghép (SF-1) |
| **45–50** | `:145`, `:144`, `:143`, `:141`, `:142`, `:146` (reason đúng) | **✗** — mỗi case có một bước khẳng định "không có dòng nào chứa nhãn tin (log không chứa nội dung tin)": tài liệu không nói (MF-1) |
| 51 | `:191`, `:115-117` | OK |
| 52 | `:192` (12 hoặc 15) | OK |
| 53 | `:119-120`, `:27` | OK |
| 54 | `:194` | OK |
| 55, 56, 57 | `:191`, `:24-26`, `:98`, `:189-194` | OK — Chờ Q-15 |
| 58 | `:182` | OK |
| 59 | `:164`, `:182`, `:160-163` | OK\* — ngưỡng 10 s là GA-03 (tài liệu: "vài giây") |
| 60 | `:94`, `:97` | OK — chỉ assert "không mất thông báo" (đúng ý `:94`), cơ chế Chờ Q-32 |

**Nhóm B** (đọc toàn bộ 107 case, đối chiếu dòng trích của ≥ 60 case trải đều R-01…R-15, HQ-4/6/8): không có yêu cầu bịa. Các khẳng định không có trong tài liệu đều ở dạng "dự kiến / đối chiếu / suy từ …" nằm sau `ĐO & GHI` và không phải tiêu chí Pass/Fail. Bất biến bảo mật ([TBCH_98]–[105], [108], [109], [111], [113], [114], [137], [140], [144], [150]) ghi rõ "bất biến suy ra, vi phạm = defect Cao" đúng TP §4.2. Còn lại là trích dẫn chưa chính xác (SF-6): [TBCH_143] gán ngữ nghĩa `collapse_key` của FCM cho `TBCH-DOC:95, :106`; [TBCH_156] ghi `tries: 1`, `timeout: 85` ở `:125` (đúng là `:99`, `:128`); [TBCH_133] "trước CR là 120 s cho mọi kind" và [TBCH_165] "job gom chỉ tác động thông báo" là suy luận ghi như đối chiếu nguồn.

## 4. Độ phủ (đếm lại bằng script)

| Hạng mục | Kết quả |
| --- | --- |
| R-01…R-15 | 15/15 có ≥ 1 case nhóm A không Chờ (khớp `:330`). R chỉ phủ bằng gray-box: R-13 (6 case cả case), R-14 (4 case không Chờ, cả case), **R-11** ([TBCH_44]: phần black-box của case chỉ kiểm B/C vẫn nhận — không kiểm R-11; hành vi R-11 chỉ quan sát được qua log `no_device`) — file chỉ cảnh báo R-13, R-14 (SF-1) |
| R chỉ có case Chờ ở một vế | R-03 (số lần nảy, nội dung), R-06 (vế "giữ lọc presence" — chỉ [TBCH_23] Chờ; "giao tin" chỉ ở B [TBCH_116]), R-10 (nội dung, bấm thẻ), R-12 (chuông support), R-14 (Đ-03, hiệu lực reload) |
| §6#1…#9 | 9/9 có ≥ 1 case nhóm A không Chờ: #1 [05]; #2 [01], [45]; #3 [06], [07], [33]; #4 [09]; #5 [24], [47]; #6 [17], [34]; #7 [18], [20], [35]; #8 [58], [59] (+ [44]); #9 [16], [21], [22], [36], [49]. #1 và #4 chỉ có 1 / 1 case không Chờ |
| `kind` (bảng `:24-29`) | dm / group / channel (audience, 8 s, `ignorePresence = true`, tag): có. support (@mention, 120 s, tag): có; **presence giữ nguyên chỉ có [TBCH_23] Chờ**. task (không digest): [25], [26]; khóa `workflow-{id}` + presence chỉ ở B ([126]–[128]). Hệ thống (tức thì, tag giữ nguyên): [28]; presence giữ nguyên: [29] |
| `reason` (§5) | 6/6 có case riêng ([45]–[50]) + case nguồn ([01], [13], [22], [24], [26], [44]) |
| Rollback (§7) | Hàng 1 (`FAST_WINDOW=120`): [51]; hàng 2 (12 / 15): [52] (12), [153] B (12, 15); hàng 3 (`llen` tăng, `FAST_WINDOW=20`, tăng `processes`): [59] (`llen`) — **không có case cho W = 20 hay tăng tiến trình** (SF-12); hàng 4 (`PUSH_TYPE_WORKFLOW=false`): [31], [54] |
| Thay đổi mã (§3.1–3.2) | `notifiesEveryMessage` (channel): [18], [20]; `windowSeconds()` một biến TTL + delay: [13]–[15]; `$tries` / `$backoff`: [60]; `collapseKey` / tag: [33]–[36]; `ignorePresence`: [06]–[08], [29], [55]; Horizon `local` supervisors (`:99`): chỉ [TBCH_156] B (ĐO & GHI); SW đọc `notification.tag`: [33], [141], [163] |
| Yêu cầu của tài liệu chưa có case | Không có yêu cầu "chặn" nào bị bỏ sót; chỉ các điểm ở SF-12 (W = 15 / 20, tăng `processes`, supervisor `local` ở nhóm A, presence giữ nguyên của support) |
| Nhãn "Đã phủ / Phủ một phần" | Chưa nhất quán: R-03, R-10 "Phủ một phần" nhưng R-06, R-12, R-14 cũng có vế chỉ có case Chờ mà ghi "Đã phủ" (SF-1). Headline `:330` "Đã phủ 13 / Phủ một phần 2" vì vậy lạc quan (theo cùng tiêu chí: 10 / 5) |

## 5. Chất lượng case theo rule skill

- 15 cột, Category hợp lệ, Round `Todo`, Error Code trống, nhóm A không "ĐO & GHI", Expected đánh số theo bước, Data cụ thể (nhãn tin `TBCH-<nn>-<lần>-<giây>`), Steps chạy lại được nhờ `P1-PRE` / `P2-PRE` / `P3-*` định nghĩa ở "Quy ước dữ liệu" — đạt.
- Ký hiệu đều có định nghĩa; chưa định nghĩa ở file case: cách lấy biến `registration` trong các case P1 (chỉ `P3-TAG` mô tả), PS-01…PS-04 / X1…X10 / AUTO-0n (nằm ở TP). Nit.
- Case trùng lặp vô ích — xem SF-2 ([16] ≈ [21] ≈ [36]; [26] ≈ [48]; [44] ≈ [50]; [31] ⊂ [54]; các case R-13 chạy lại tình huống rồi kiểm lại đúng bước log đã có ở case nguồn).
- Thứ tự trong nhóm (skill §2: Positive → Negative → Edge case): [TBCH_16] Positive đứng sau hai case Edge ([14], [15]) — nit.

## 6. Nhất quán intake ↔ plan ↔ case

Khớp: mã R-01…R-15, Q-01…Q-35 (35 câu; intake §13 phân loại 1 + 5 + 2 + 12 + 15 = 35), GA-01…GA-11, Đ-01…Đ-06, HQ-1…HQ-8; số 167 / 60 / 107, Chờ 15, gray-box 45 (31 cả case + 14 một bước), bảng thực tế Phase 3 của plan `:121-144`; quy ước "tính phủ" (`Chờ` chỉ khi Note "Không tính phủ tới khi") nhất quán giữa file case, plan §5.2 và intake; Q chặn thực thi (Q-24, Q-28, Q-33) đúng số case ở plan `:464` và file `:272`, `:276`, `:281`.

Lệch (chi tiết ở SF):
1. Intake `:89` và plan `:155`: "R-01…R-07 có kịch bản; R-08…R-15 không → 7/15", nhưng intake §2.2 (`:70-82`) và plan Bảng 1 (`:57-73`) gán §6#1 và #4 cho R-10, §6#2 và #5 cho R-13, §6#8 cho R-15 → ít nhất 10/15 (SF-9).
2. Plan `:38` + intake §2.3 xếp "người gửi không nhận push" ở nhóm B, nhưng [TBCH_19], [TBCH_20] (A) assert nó là Fail; [TBCH_101] (B) lại viết "group chưa có case nhóm A" (SF-5).
3. Plan `:456` "Q-13 → không tính Chờ nhóm A" nhưng [TBCH_32] là case Chờ Q-12 + Q-13 (`:285-286`, intake `:458` `chờTrongCase` có Q-13) (SF-10).
4. Plan `:274` (§3.3) yêu cầu đo `llen` kèm thời điểm popup cuối của kịch bản (vì `llen` không đếm job `delay`, Q-35), [TBCH_59] không ghi thời điểm popup cuối (SF-4).
5. File case `:360` "bước cần bản trước CR: A [27]–[29]", nhưng [TBCH_29] chỉ nhắc baseline có điều kiện ở Note (SF-11).

## 7. Must-fix

| ID | Sev | Vị trí | Vấn đề + trích nguồn | Đề xuất | Ai sửa | Metric / category |
| --- | --- | --- | --- | --- | --- | --- |
| MF-1 | high | `CR-THONG-BAO-CHAT.md:90` [TBCH_45] bước 5; `:91` [46] bước 6; `:92` [47] bước 6; `:93` [48] bước 5; `:94` [49] bước 6; `:95` [50] bước 6 | Nhóm A khẳng định như tiêu chí Pass/Fail: "Không có dòng nào chứa "TBCH-nn-…" (log không chứa nội dung tin)". `TBCH-DOC:56`, `:66`, `:93`, `:137` chỉ nói `SafeLog::info('chat.notify.skipped', reason=…)` "kèm trường `reason`"; không câu nào nói log không chứa nội dung tin. Intake Q-30 còn hỏi "`SafeLog` che dữ liệu nào?" (chưa có đáp). Intake §3.1 / plan §2 xếp "log không chứa nội dung tin" ở R-13 **nhóm B**, và [TBCH_150] (B, ĐO & GHI, bất biến) đã kiểm. Thêm: bước tìm chuỗi nói "toàn bộ log vừa lấy (mọi dòng, không riêng `chat.notify.skipped`)" trong khi các bước trước chỉ lọc `chat.notify.skipped` → không có dữ liệu để thực hiện; và nếu quét mọi dòng worker có thể trùng với log hợp lệ khác → đỏ giả | Xoá bước đó và vế "(log không chứa nội dung tin)" khỏi Expected của 6 case nhóm A (đánh số lại bước, giữ Evidence "trích dòng log"); giữ kiểm nội dung log duy nhất ở [TBCH_150] (B). Nếu muốn giữ trong A: phải có nguồn (BA / Dev trả lời Q-30) và ghi `Chờ Q-30` | writer | ① out-of-spec-case |
| MF-2 | medium | `:69` [TBCH_28] bước 3; `:70` [TBCH_29] bước 6 | [28] Expected "Có thẻ thông báo giao việc" và [29] "chuông của B có bản ghi cho việc được giao" + "không có thẻ OS" cho người online: `TBCH-DOC:29` chỉ nói thông báo hệ thống "Theo từng sự kiện · Tức thì · `workflow-{notificationId}` · `ignorePresence = false`"; không nói sự kiện giao việc có sinh push web, có sinh bản ghi chuông, hay mức nào là "online" (Q-21). Đỏ giả nếu giao việc vốn không sinh thẻ / chuông ở bản trước CR | [28] bước 3: "nếu có thẻ: t1 − t0 < W, tag không bắt đầu `chat-conv-`; không có thẻ → ghi, đối chiếu baseline (Q-02 b)" thay vì khẳng định có. [29] bước 6: bỏ vế chuông khỏi Expected (chuyển Evidence / `ĐO & GHI`); vế "không có thẻ OS" gắn `[giả định Q-21]` | writer | ① out-of-spec |

MF-1 chặn gate theo SCORING rule 1 (severity high). MF-2 medium, không tự chặn gate nhưng làm Pass/Fail của [TBCH_28], [TBCH_29] có thể sai.

## 8. Should-fix

| ID | Sev | Vị trí | Vấn đề | Đề xuất | Ai sửa |
| --- | --- | --- | --- | --- | --- |
| SF-1 | medium | `:330`, `:370-386`, `:88` [TBCH_44], `:401` | Nhãn trạng thái không nhất quán: R-03, R-10 "Phủ một phần" nhưng R-06 (vế presence giữ nguyên chỉ [TBCH_23] Chờ), R-12 (chuông support chỉ [TBCH_32] Chờ), R-14 (Đ-03, hiệu lực reload chỉ [55]–[57] Chờ) vẫn "Đã phủ". R-11 chỉ phủ bằng log (phần black-box của [TBCH_44] không kiểm R-11) nhưng không nằm trong cờ "Chỉ gray-box" (`:386` chỉ R-13, R-14). [TBCH_44] Trace `§6#8` — case chỉ gửi 1 tin, không có thẻ thay thế / `llen`, đang được liệt vào hàng §6#8 (`:401`) | Áp một tiêu chí: vế có Chờ → "Phủ một phần" (→ Đã phủ 10 / một phần 5); thêm R-11 vào "chỉ gray-box"; bỏ `§6#8` khỏi Trace [TBCH_44] (giữ "nhóm 10 người") và khỏi `:401` | writer (ma trận) |
| SF-2 | medium | `:52` [16], `:59` [21], `:79` [36]; `:66` [26], `:93` [48]; `:88` [44], `:95` [50]; `:73` [31], `:100` [54]; `:90-95` [45]–[50] | Trùng lặp: [16] / [21] / [36] cùng kịch bản support @mention, B offline, chờ D (mỗi lần ≥ 2,5 phút × 2) — khác nhau chỉ ở kiểu "offline" và assert tag; [26] ≈ [48] và [44] ≈ [50] (cùng tình huống, cùng 2 / 7 dòng log); [31] là tập con của [54]; mỗi case R-13 "thực hiện bước … của [TBCH_xx] một lần" = chạy lại tình huống thay vì dùng chung lần chạy | Ghi "chạy chung lần chạy với [TBCH_xx], ghi kết quả riêng" cho [45]–[50] (như [TBCH_10] đã làm); gộp [36] vào [21] (thêm assert tag) hoặc [16] vào [21]; bỏ [31] hoặc gộp vào [54]; nếu giữ [16] thì ghi rõ khác biệt là "thoát hẳn Chrome" (S5) | writer |
| SF-3 | medium | `:44` [TBCH_09] bước 4 | Expected bước 4 khẳng định đợt hai (giây 17–19) thay thẻ đợt một mà không có nhãn `[giả định GA-02]` ngay trong Expected (skill §4: kỳ vọng tạm phải gắn nhãn trong Expected); Q-04 chặn nhóm R-03 và Note chỉ ghi "phụ thuộc Q-04 (a)" | Thêm `[giả định GA-02, Đ-01]` vào bước 4 (vế "đợt hai … thay thẻ") và bước 6; phần chắc chắn (số thẻ ≤ 1, đợt một trong W…W+2) giữ nguyên | writer |
| SF-4 | medium | `:106` [TBCH_59] bước 2, 5; TP `:274` | Plan §3.3 yêu cầu `llen` đo kèm thời điểm popup cuối (`llen` không đếm job `delay`, Q-35); case không ghi thời điểm popup cuối nên khó tách "queue sạch" khỏi "job còn nằm ở tập delay". Bước 2 "`llen` = 0 trước khi nhắn" dễ đỏ giả trên môi trường dùng chung (queue `task-notifications` có job của người khác) | Thêm bước ghi giây thẻ cuối (từ [TBCH_58] hoặc poll) và so với mốc `tlast + W`; bước 2 đổi thành "ghi giá trị nền", Expected chỉ so sau khi trừ nền | writer |
| SF-5 | low | `:56` [19], `:57` [20], `:160` [101]; plan `:38`; intake §2.3 | Bất biến "người gửi không nhận trên tab / thiết bị khác" nằm A ở [19], [20] (có Fail) nhưng plan / intake xếp B; [101] (B) viết "group chưa có case nhóm A cho bất biến người gửi". Nguồn `:24-26` ("người còn lại", "trừ người gửi") đủ để giữ ở A | Giữ ở A; cập nhật plan `:38` + intake §2.3 ("dm / channel / group: A"), thêm Trace/Note rõ "suy từ `:24-26`"; sửa Note [TBCH_101] hoặc thêm case A cho group | planner + writer |
| SF-6 | low | `:68` [27] Note; `:208` [143]; `:225` [156]; `:237` [165]; `:197` [133]; `:205` [140] | Trích dẫn chưa chính xác: [27] trích "Luồng OmnichannelChat … hoàn toàn giữ nguyên" gán `:29` (thực ở `:32`); [143] gán ngữ nghĩa `collapse_key` của FCM cho `TBCH-DOC:95, :106` (tài liệu không nêu); [156] `tries: 1`, `timeout: 85` ghi `:125` (đúng `:99`, `:128`); [165] "job gom chỉ tác động thông báo" và [133] "trước CR 120 s mọi kind" là suy luận ghi như đối chiếu; [140] `:75` (đúng `:75-76`) | Sửa số dòng; suy luận đánh dấu "[kiến thức QA, tài liệu không nêu]" | writer |
| SF-7 | low | `:83` [TBCH_40] (6 chỗ: Precondition, Steps, Data) | Tên tệp `tbch-208.png`, `tbch-208.pdf` dùng ID tạm trước ghép (ID chính thức 40) — trái quy ước `:427` "nhãn mang đúng số ID" | Đổi `tbch-40.*` hoặc tên trung tính | writer |
| SF-8 | low | `:220` [152], `:231` [161], `:232` [162]; `:68` [27], `:69` [28], `:88` [44], `:107` [60] | B thiếu `Lý do thêm:` trong Note (skill §2); bốn case A có `Chờ Q-` ở nhánh phụ trong Expected nhưng Note không có `❓ Cần chốt: Q-nn` (skill §4) | Bổ sung hai dòng Note | writer |
| SF-9 | low | Intake `:86`, `:89`; TP `:155` | "7/15 mã R có kịch bản §6" mâu thuẫn bảng §2.2 (R-10 ← #1, #4; R-13 ← #2, #5; R-15 ← #8) và Bảng 1 của plan → ít nhất 10/15 (R-01…R-07, R-10, R-13, R-15) | Sửa số và danh sách ở hai nơi | intake + planner |
| SF-10 | low | TP `:456`; intake `:458` | Plan nói Q-13 không tính Chờ nhóm A; thực tế [TBCH_32] Chờ Q-12 + Q-13 (file `:285-286`) | Sửa dòng Q-13 của plan: "1 case ([TBCH_32]) Chờ cùng Q-12" | planner |
| SF-11 | low | `:360`, `:70` [29] | "bước cần bản trước CR: A [27]–[29]": [TBCH_29] không có bước baseline (chỉ Note có điều kiện) | Đổi thành A [27], [28] | writer |
| SF-12 | low | Nguồn `:187-194`, `:99`, `:27`; không có case | Chưa có case: `CHAT_NOTIFY_FAST_WINDOW=20` và tăng số tiến trình `workflow-worker` / `processes` (`:193`); supervisor `local` của `:99` chỉ ở [TBCH_156] B (ĐO & GHI); "giữ lọc presence" của support chỉ ở [TBCH_23] Chờ | Ghi "lớp tương đương với W = 12 / 15" hoặc thêm W = 20 vào [TBCH_52]; hỏi Dev cách quan sát `processes`; không cần thêm case nếu chấp nhận ĐO & GHI | writer |

Ngoài ra [TBCH_22] (`:60`) chỉ chạy 2 lần (bước 1–3 + bước 5) trong khi `P2-NEG` (`:453`) và GA-09 yêu cầu âm tính lặp ≥ 3 lần — plan §3.4 cho phép support 2 lần nhưng Note case không nói; thêm một dòng "support: 2 lần theo TP §3.4" hoặc chạy 3 lần (low).

## 9. Nit

- `:35` [TBCH_02] "quy tắc §1.1", `:42` [TBCH_08] "§1.2" — ký hiệu chưa định nghĩa (dùng "quy tắc 1 / 2 của §1").
- `:44` [TBCH_09], `:105` [TBCH_58]: dùng `registration.getNotifications()` — ở P1 chưa nói lấy `registration` bằng `navigator.serviceWorker.getRegistration()` (P3-TAG định nghĩa sau).
- `:231` [TBCH_161] ghi `Q-19` — là Q-19 của NR-SUPPORT-01, dễ nhầm với Q-19 của TBCH.
- `:52` [TBCH_16] (Positive) đứng sau hai Edge ([14], [15]) trong khối R-04.
- Intake `:96-98`, `:436`: `security-test` và `cross-service-e2e` được ghi "flag, không châm hard gate", trong khi `wiki/RISK_LANES.md:178-179` liệt cả hai là hard gate QA; lane không đổi (high-risk) nên chỉ là nhãn, nhưng nên ghi "ngoại lệ có chủ ý, lý do …" như đã làm với a11y.

## 10. AC traceability (tóm tắt)

15/15 R có ≥ 1 case nhóm A không Chờ (R-13, R-14 và R-11 chỉ có gray-box); 9/9 kịch bản §6 có ≥ 1 case không Chờ (SF-1). Lớp case theo R (nhóm A): R-02 chỉ Positive (Edge ở B [62]–[82]); R-05 Positive + bất biến người gửi (người ngoài ở B [98]–[101]); R-07 chỉ Negative (Edge ở B [122]); R-10 Positive (Edge ở B [140]–[143]); R-11 chỉ Negative; R-13 chỉ Positive. Chấp nhận được vì nhóm B bù Edge / Error có chủ ý.

## 11. Không kiểm chứng được

Ticket `260910002_305` và yêu cầu BA; hành vi trước CR; mã nguồn BE / FE (chỉ có link `file:///home/tuong-chien/…`); `SafeLog` có che nội dung không; ngữ nghĩa FCM (`collapse_key`, vòng đời Service Worker, thông báo foreground) ở các case B; việc môi trường test có cấp đủ quyền gray-box / người đổi env (Q-02, Q-03, Q-15) và Chrome kênh Beta cho profile A (TP §3.1); nội dung đầy đủ `NR-SUPPORT-01-S1.md` ngoài dòng 75-79, `G028` / `G029` / `G003` ngoài các dòng intake trích (`G027:43-44, :71, :88-89`, `G028:43`, `G029:91`, `G003:124` đã đối chiếu nhanh).

## 12. Score

```yaml
status: must-fix            # 1 high (chặn gate) + 1 medium
mode: design
featureId: "CR-THONG-BAO-CHAT"
loopIteration: 0
score:
  antiHallucination:
    faithfulness: 3     # 60/60 Trace thật, nhưng 6 case A (TBCH_45–50) khẳng định yêu cầu ngoài tài liệu ("log không chứa nội dung tin") → trần 3 theo SCORING (≥ 1 out-of-spec); nhóm B sạch
    attribution: 4      # 167/167 có Nguồn + Evidence; vài trích dẫn sai dòng / gán suy luận cho dòng tài liệu (SF-6)
    contradiction: 4    # không trái chữ TBCH-DOC; nhưng intake ↔ plan ↔ case lệch (7/15 vs §2.2; bất biến người gửi A/B; Q-13 Chờ; llen) — SF-5, 9, 10, 4
    subtotal: 11
  quality:
    acCoverage: 5           # 15/15 R + 9/9 §6 có case nhóm A không Chờ (có điều kiện gray-box cho R-11/13/14)
    caseCompleteness: 4     # A thiên Positive; Edge/Error nằm ở B; vài vế chỉ có Chờ (SF-1)
    defectQuality: n/a      # design mode
    automationStability: n/a   # automationPresent: false
  total: 83                 # 40*(11/15) + 60*(4.5/5) = 29.33 + 54.0 = 83.3
  gate: loop-back           # rule 1 (must-fix high MF-1) + rule 3 (total < 85)
  weakDim: []
nextAction: loop-back-to-qa-test-case-writer   # sửa MF-1, MF-2 (+ SF-1…SF-4 nên sửa cùng lượt); plan/intake sửa SF-5, 9, 10; re-review loop 1
```

---

# Loop 1 — re-review sau loop-back (qa-reviewer, design mode, 2026-11-14)

| Mục | Giá trị |
| --- | --- |
| Đầu vào | Bản chụp trước sửa `…/scratchpad/CR-THONG-BAO-CHAT.pre-loopback1.md`; `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md` (483 dòng, 167 case: A 60 / B 107); `wiki/qa/test-plans/TP-CR-THONG-BAO-CHAT.md` (510 dòng); `wiki/qa/intake/INTAKE-CR-THONG-BAO-CHAT.md` (476 dòng; bản trước vòng vá: `…/INTAKE-CR-THONG-BAO-CHAT.before.md`); nguồn `tailieu/chat-notification-telegram-doc.md` đọc lại toàn bộ |
| Cách kiểm | Đọc lại nguồn; diff từng từ trên 40 case bị sửa (167 → 167 dòng, ID liên tục, không thêm / xoá; 40 case đổi: 2, 8, 9, 16, 19–22, 26–29, 31, 32, 36, 40, 44–50, 52, 54, 59, 60, 101, 102, 109, 133, 140, 143, 149, 150, 152, 156, 161, 162, 165); script đếm lại Chờ / gray-box / ❓ / Lý do thêm / số bước trong Expected / tham chiếu `[TBCH_n]` / nhãn tin; đối chiếu số ở 3 artifact |

## L1.1 Kết luận

**Total 94/100 · gate: pass · 0 must-fix · 6 should-fix mới (1 medium, 2 low, 3 nit) · phán quyết R-08, R-09: nhãn đúng là "Phủ một phần" (should-fix, không chặn gate).**

Cả hai must-fix loop 0 đã sửa đúng. Sáu case nhóm A [TBCH_45]–[TBCH_50] không còn khẳng định "log không chứa nội dung tin"; kiểm nội dung log chỉ còn ở [TBCH_150] (nhóm B, ĐO & GHI). [TBCH_28], [TBCH_29] không còn khẳng định thẻ / chuông giao việc như tiêu chí Pass / Fail. Không có yêu cầu mới nào bịa trên phần diff; số bước trong Expected khớp Steps (script, 0 lệch); mọi tham chiếu `[TBCH_n]` thuộc 1…167 và trỏ đúng bước (kiểm tay: [45]→[01] bước 1–3, [46]→[13] bước 1–2, [47]→[24] bước 1–2, [48]→[26] bước 2–3, [49]→[22] bước 1–2, [50]→[44] bước 1–2, [31]→[54] bước 1–2 / 7 / 8, [36]→[21] bước 2, [59]→[58] bước 1 / 3, [149]→[24], [01]). Số liệu Thống kê / ma trận đếm lại khớp. Còn một nhãn trạng thái lạc quan (R-08, R-09; theo cùng tiêu chí là cả R-05) và vài lỗi chữ nhỏ — chi tiết L1.5.

## L1.2 Trạng thái từng MF / SF của loop 0 (xác minh trên disk)

| ID | Trạng thái | Bằng chứng |
| --- | --- | --- |
| MF-1 | **Đã sửa đúng** | `CR-THONG-BAO-CHAT.md:91-96` [45]–[50]: bước tìm chuỗi nhãn tin và dòng Expected "không có dòng nào chứa …" đã bỏ (grep "không chứa nội dung" nhóm A: 0; còn lại chỉ [140] tiêu đề và [150] tiêu đề, đều nhóm B). Note mỗi case ghi "Dòng log có lộ nội dung tin hay không: không assert … chỉ đo ở [TBCH_150]". Dòng nhóm R-13 (`:90`), Q-30 (`:279`, intake `:361`) khớp. [TBCH_150] (`:218`): bước 1 đo số dòng nền bằng `grep -a -c` ba chuỗi, bước 4 trừ nền, bước 5 mới chỉ ĐO & GHI số dòng chứa nhãn tin theo từng `reason` ("chưa kiểm" nếu chưa chạy đường đó), `[suy luận QA, tài liệu không nêu]` gắn đúng cho bất biến — không có Pass / Fail mới, không bịa yêu cầu, chạy lại được (trừ chỗ nguồn nhãn, N2). Bước 1–5 mới của [45]–[50] đều nằm trong điều tài liệu nói (`:137`, `:141-146`, sơ đồ `:52-80`) hoặc nhãn `[giả định Q-03 b]` / `Chờ Q-03`/`Q-30` |
| MF-2 | **Đã sửa đúng** | [28] (`:70`) bước 3 thành "Nếu có thẻ … không có thẻ: không kết luận Fail", Note nói rõ "tài liệu không nói sự kiện giao việc có sinh push web" (`TBCH-DOC:29`); [29] (`:71`) bước 6: vế chuông chuyển thành Evidence, vế "không có thẻ OS" gắn `[giả định Q-21]` + "không dùng riêng vế này để kết luận Pass / Fail", Note `❓ Cần chốt: Q-21`. Tiêu đề [29] vẫn khẳng định kết quả — xem N1 |
| SF-1 | **Đã sửa (còn lạc quan ở R-05 / R-08 / R-09)** | Ma trận `:369-385` áp một tiêu chí → Đã phủ 10 / Phủ một phần 5; R-11 thêm cờ "Chỉ gray-box"; [44] bỏ `§6#8` khỏi Trace, `:404` chỉ còn [58], [59]. Phán quyết thêm ở L1.4 |
| SF-2 | **Đã sửa đúng** | [45]–[50] chạy chung lần chạy với [01], [13], [24], [26], [22], [44] (kiểm bước từng cặp); [36]→[21]; [31]→[54] (ánh xạ bước 1–3 / 4 / 5 ↔ [54] bước 1–2 / 7 / 8 đúng); [16] / [21] / [36] ghi điểm khác nhau (S5 vs P2-OFF, R-04 vs R-06 vs R-10) — đúng phương án "ghi rõ khác biệt" tôi đề xuất |
| SF-3 | **Đã sửa đúng** | [09] (`:45`) bước 4 gắn `[giả định GA-02, Đ-01]` ngay trong Expected; bước 6 chỉ chấm "phần chắc chắn" |
| SF-4 | **Đã sửa đúng** | [59] (`:107`): bước 2 đo nền N0 (3 lần), bước 6 ghi `tcard` và chỉ dùng mẫu `llen` sau `tcard`; nhãn `[suy luận QA, chờ Q-35]` đúng (`TBCH-DOC:58`, `:162-164` không nói về job `delay`). Còn thiếu `❓ Cần chốt: Q-35` trong Note (N3) |
| SF-5 | **Đã sửa đúng** | Note [19], [20], [101]; plan `:38`, `:95`; intake `:88` và đính chính — bất biến "người gửi không nhận" ở nhóm A (dm / channel), vế group chỉ có [101] nhóm B, ghi rõ ở ma trận R-05 (`:375`) |
| SF-6 | **Đã sửa đúng** | [27] Nguồn `:32` + `:29` (nguyên văn `TBCH-DOC:32` khớp); [143] tách "tài liệu nêu" / `[kiến thức QA]`; [156] `:99` + `:128` (đúng); [140] `:75-76`; [133], [165] đánh dấu `[suy luận QA]` |
| SF-7 | **Đã sửa đúng** | [40] (`:84`): `tbch-40.png/.pdf`, script nhãn lạ ID: 0 |
| SF-8 | **Đã sửa đúng** | Script: nhóm B 107/107 có `Lý do thêm`; nhóm A mọi case có `Chờ Q-` trong Expected đều có `❓ Cần chốt` ở Note ([27], [28], [44], [60] đã thêm) |
| SF-9 | **Đã sửa đúng** | Intake `:90`, plan `:157`: 10/15 (R-01…R-07, R-10, R-13, R-15) — đối chiếu bảng §2.2 / Bảng 1 từng R: khớp; 5/15 không có (R-08, R-09, R-11, R-12, R-14) |
| SF-10 | **Đã sửa đúng** | Plan `:461`, `:472`; intake `:459`; file case `:285-286`: Q-13 ×1 = [TBCH_32] chung Q-12, tổng Chờ 15 |
| SF-11 | **Đã sửa đúng** | `:361` còn [27], [28]; [29] ghi chú không có bước baseline |
| SF-12 | **Đã xử lý bằng tài liệu hoá (chấp nhận)** | [52] Note (`:99`) + `:389`: W = 15 / 20 cùng lớp tương đương W = 12 (`TBCH-DOC:93` một biến `$window`; `:192-193`), chạy lại với 20 nếu Dev dùng; "tăng `processes`" ghi ngoài phạm vi black-box, supervisor `local` ở [156] |
| Ghi chú [22] | **Đã sửa** | `:61` Note "chỉ lặp 2 lần theo TP §3.4 … ngoại lệ có chủ ý so với P2-NEG / GA-09" — plan chưa ghi ngoại lệ này (N5, nit) |
| Nit §1.1 / §1.2, `registration`, [161] Q-19 | **Đã sửa** | `:15` định nghĩa "quy tắc n của §1" = `TBCH-DOC:16-18`; `:429` hàng `registration`; [161] ghi Q-19 của INTAKE-NR-SUPPORT-01 (`INTAKE-NR-SUPPORT-01.md:217` tồn tại) |
| Nit hard gate | **Đã sửa đúng** | Intake `:98-99`, `:104`, yaml `:437`; plan `:204`, `:430-432`: 2 hard gate (`security-test`, `cross-service-e2e`). Tôi đã trích sai số dòng ở loop 0 (ghi `RISK_LANES.md:178-179`); số đúng là `:180-181` (danh sách hard gate), `:173` (security-test), `:175` (cross-service-e2e) — bản của writer đúng |
| Nit [16] đứng sau hai Edge | Chưa sửa (nit, chấp nhận) | `:53` |

## L1.3 Hồi quy do lượt sửa gây ra — kết quả

- **Khẳng định mới ngoài nguồn:** không có trên phần diff. Chỗ mới có thể bị nghi: [44] bước 3 "7 thành viên không làm chậm người có thiết bị" (đã gắn "suy luận QA", căn cứ Pass / Fail là `TBCH-DOC:25`); [46]–[50] mốc "ghi lúc `schedule()` / giờ ≈ giờ gửi (lệch ≤ 1 s)" suy từ thứ tự sơ đồ `:53-59`, `:61-66`, dung sai theo GA-08 — chấp nhận; [28] bước 3 "t1 − t0 < W" chỉ chấm khi có thẻ.
- **Tham chiếu / số bước:** script không còn bước Expected ngoài Steps; mọi `[TBCH_n]` hợp lệ; nhãn tin trong Steps / Data luôn đúng ID (trừ nhãn dựng lại có chủ ý "chỉ dùng khi phải dựng lại"); không còn tham chiếu "[59] bước n" lệch (`:335` nói đúng bước 6); [45]–[50] không còn tham chiếu bước đã bỏ; [149] trỏ [24] bước 1–2 và [01] bước 1–2 đúng (Steps của [24]: 1 xác nhận mute, 2 A gửi; [01]: 1 mở dm, 2 A gửi).
- **Số liệu:** Chờ 15 (ID `10, 11, 12, 23, 32, 37–43, 55–57`); A không Chờ 45 = 23 black-box thuần + 8 một bước + 14 cả case (gray-box A 26 = 17 + 9; 26 − 4 Chờ gray-box = 22 ✓); nhóm A có `Chờ Q-` trong Expected 25 = 15 + 10; nhóm A có `❓ Cần chốt` mà không Chờ: 11 (10 trong `:335` + [29] — N6); nhóm B có `❓`: 55 (54 + [150]); nhóm B ghi "Chờ Q-nn; không tính phủ": 4 ([152], [160]–[162]); Category 40/9/11 và 0/5/78/24; ma trận theo R / HQ (18 hàng) khớp lại từng ô; ma trận §6: #1…#9 đều ≥ 1 case không Chờ.
- **Chỗ chưa kiểm được bằng đọc:** việc "chạy chung lần chạy" giữa case P1 ([01], [13]) và case P2 ([45], [46]) có thực sự dùng được cùng một lần chạy hay không (P1-PRE / P2-PRE khác nhau ở bước dọn con trỏ / thẻ, nhưng không mâu thuẫn trên giấy).

## L1.4 Nhất quán 3 artifact + hai điểm writer nêu

| Điểm | Kết quả |
| --- | --- |
| Số hard gate | 2 ở intake `:98-99`, `:104`, `:437`, plan `:204`, `:430-432`; khớp `RISK_LANES.md:180-181`; mọi chỗ khác (Q-10, Q-17, Q-25, RK-05, [102], [109]) cùng hướng. Dòng log lịch sử intake `:474` ghi "0 hard gate" là changelog append-only — chấp nhận |
| "10/15 R có kịch bản §6" | Intake `:90` = plan `:157` = bảng §2.2 / Bảng 1 (đếm lại từng R) |
| Chờ = 15 | Case `:328`, `:333`, `:385`; plan `:149`, `:424`, `:472`; intake `:459` — khớp |
| Quy ước phủ thiết kế / phủ thực thi | Case `:6`, `:322`; plan `:156` (hàng "Quy ước nhãn case" `:27`); khớp định nghĩa, ghi "phủ thực thi hiện là 0" |
| Mã Q / GA / Đ / HQ | Q-01…Q-35: cột "Mức chặn" bảng Q của file case = tiêu đề Q của intake, 35/35 (script); intake yaml `:453-459` đếm 1 + 5 + 2 + 12 + 15 = 35; GA-01…GA-11, HQ-1…HQ-8 không đổi |
| **(a) R-09 "Đã phủ"** | **Chưa đúng — nhãn đúng là "Phủ một phần"** (L1.5, N1) |
| **(b) R-08 "Đã phủ"** | **Chưa đúng — nhãn đúng là "Phủ một phần"** (L1.5, N1) |

**Phán quyết (a)/(b) theo SCORING.** `wiki/SCORING.md` không định nghĩa nhãn "Đã phủ / Phủ một phần". Chỉ công thức `acCoverage` ở định nghĩa agent: AC (ở đây R) đếm là phủ khi có ≥ 1 case **mục A không Chờ** trace tới; case mục B và case Chờ không tính. Theo công thức: R-08 có [25], [26], R-09 có [27]–[29] → cả hai vẫn "có case", `acCoverage` = 15/15 → 5 (không đổi). Nhưng nhãn trạng thái là một khẳng định phủ ở cấp vế, và chính file case đã chọn cấp vế (`:367`, `:387`: R có vế chỉ được kiểm bằng case Chờ → Phủ một phần; plan `:156`: phủ thiết kế = case nhóm A không Chờ có Expected chấm được; plan `:95`: nhóm B không tính phủ). Áp đúng định nghĩa đó:
- **R-08** (`:378`): vế "khóa `workflow-{notificationId}` + giữ presence" là giá trị nêu rõ ở `TBCH-DOC:28`, chỉ có case nhóm B [126]–[128] (ĐO & GHI, không tính phủ; intake Q-26 giữ "chỉ assert không đi digest") → **Phủ một phần**. Chính hàng R-06 (`:376`) đã liệt "giao tin chỉ có [TBCH_116] ở nhóm B" vào "Chưa phủ" — cùng loại thì phải cùng cách.
- **R-09** (`:379`): vế "thông báo hệ thống giữ lọc presence" (`TBCH-DOC:29`) chỉ còn [29] bước 6 mà Expected ghi "không dùng riêng vế này để kết luận Pass / Fail tới khi Q-21 đóng" → không phải "Expected chấm được" → tương đương Chờ; [28] bước 3 chỉ chấm khi có thẻ → **Phủ một phần**. Phần chấm được thực sự: Omnichannel không mang `chat-conv-` ([27] bước 3–4) và [28] khi có thẻ.
- Cùng tiêu chí cũng chạm **R-05** (`:375`): vế group của bất biến "người gửi không nhận" (`TBCH-DOC:25` "trừ người gửi") chỉ có [101] nhóm B — writer đã ghi rõ trong ô nhưng trạng thái vẫn "Đã phủ". Mức thấp hơn vì phần đối tượng nhận của R-05 chấm được đầy đủ.
- Sau sửa: tối thiểu **Đã phủ 8 / Phủ một phần 7** (R-03, R-06, R-08, R-09, R-10, R-12, R-14); nếu sửa cả R-05: **7 / 8**. Cần đổi ở `:331`, `:375`, `:378`, `:379`, `:387`, changelog `:483`. Plan và intake không chứa số này (grep "Đã phủ" ở hai file: 0).

## L1.5 Finding mới (loop 1)

Không có must-fix (critical / high).

**Should-fix**

| ID | Sev | Vị trí | Lệch + trích nguồn | Cách sửa | Ai sửa |
| --- | --- | --- | --- | --- | --- |
| N1 | medium | `CR-THONG-BAO-CHAT.md:378` (R-08), `:379` (R-09), `:375` (R-05), `:331`, `:387`, `:71` (tiêu đề [TBCH_29]) | Nhãn "Đã phủ" lạc quan so với định nghĩa của chính file / plan (L1.4). Thêm: tiêu đề [29] ("… nhưng không nhận popup thông báo hệ thống") vẫn khẳng định kết quả mà bước 6 đã tạm dừng chấm | R-08, R-09 → "Phủ một phần" (ghi vế đã phủ / chưa phủ như hàng R-06); R-05 cùng tiêu chí; cập nhật số Đã phủ / một phần ở `:331`, `:387`; đổi tiêu đề [29] thành "… thẻ dm đến, thông báo hệ thống: ĐO & GHI tới khi Q-21 đóng" hoặc ghi `[giả định Q-21]` vào tiêu đề | writer |
| N2 | low | `:218` [TBCH_150] bước 5, DATA | "lấy nhãn từ Evidence của từng case": Evidence [45]–[50] không chứa nhãn tin (chỉ "trích dòng log", "ảnh lệnh grep") và P3-LOG (`:469`) cấm đưa nội dung tin vào Evidence; khi chạy chung, nhãn là của case nguồn ("TBCH-01-1-00", "TBCH-13-1-00", "TBCH-24-1-00", "TBCH-26-1-00", "TBCH-22-1-00", "TBCH-44-1-00") — chỗ lấy nhãn không có thật | Đổi: "lấy nhãn từ cột Data / bước ghi nhãn của case nguồn (hoặc ghi lại nhãn đã gửi trong lúc chạy)" | writer |
| N3 | low | `:107` [TBCH_59] Note | Expected bước 6 và Note có `[suy luận QA, chờ Q-35]` nhưng Note không có dòng `❓ Cần chốt: Q-35` (skill §4); `:335` cố ý không coi là nhánh Chờ nhưng Q-35 (`:284`) đã trỏ về [59] | Thêm `❓ Cần chốt: Q-35 (cách đọc llen, bước 6; phần còn lại vẫn chấm)` | writer |

**Nit**

- N4 — `:96` [TBCH_50]: Expected "3. B và C có thẻ …" trong khi Steps bước 3 là "Chờ tới t0 + W + 15 s" (quan sát B / C nằm ở [TBCH_44] bước 3). Sót từ loop 0, không do lượt sửa. Sửa: thêm "quan sát P-B, P-C" vào bước 3 hoặc đổi Expected thành "như [TBCH_44] bước 3".
- N5 — `TP-CR-THONG-BAO-CHAT.md:177` (GA-09 liệt R-06) và `:302` (âm tính R-06 "không @mention" lặp 3) so với `:305` (support 120 s lặp 2): case [22] đã ghi ngoại lệ ở Note (`:61`) nhưng plan chưa. Đọc theo "cụ thể thắng chung" thì không mâu thuẫn; nên thêm một câu vào plan §3.4.
- N6 — `:335`: "10 case … Cả 10 case này đã có dòng ❓" đúng, nhưng [TBCH_29] cũng có `❓ Cần chốt: Q-21` (tổng nhóm A có ❓ mà không Chờ = 11). Thêm "[TBCH_29] cũng có dòng ❓ Cần chốt: Q-21" vào câu liệt kê.

## L1.6 Điều không kiểm chứng được (loop 1)

Như loop 0 (§11) và thêm: (1) khả năng "chạy chung lần chạy" thật giữa case P1 và P2 — chỉ kiểm được trên giấy; (2) hành vi `llen` với job `delay`, "mỗi người nhận một dòng `no_device`", `SafeLog` che gì — suy luận QA, cần Dev (Q-35, Q-30); (3) thao tác `chrome://serviceworker-internals` › Inspect và `self.registration` ở hàng `registration` (`:429`) là kiến thức kỹ thuật về Chrome, không có trong tài liệu và không chạy thử; (4) 127 case không bị sửa không được đọc lại từng chữ — dựa kết quả loop 0 (54/60 nhóm A đúng nguồn, nhóm B không bịa) cộng script đếm / tham chiếu chạy lại toàn bộ 167 case; (5) bản intake "before" chụp trước vòng vá đầu nên diff intake gồm cả phần Q-19…Q-35 bổ sung ở lượt trước; phần thuộc loop-back lấy theo changelog `:476` và đối chiếu từng mục trên disk.

## L1.7 Score

```yaml
status: warnings            # 0 must-fix; 1 should-fix medium (nhãn phủ) + 2 low + 3 nit
mode: design
featureId: "CR-THONG-BAO-CHAT"
loopIteration: 1
score:
  antiHallucination:
    faithfulness: 5     # 60/60 case nhóm A trace thật và Expected nằm trong điều tài liệu nói hoặc đã gắn nhãn giả định / suy luận; MF-1, MF-2 đã sửa, không còn out-of-spec; nhóm B sạch
    attribution: 5      # Nguồn + Evidence 167/167; mọi trích dẫn sửa ở loop 0 (SF-6) đã khớp dòng thật (kiểm [27], [140], [143], [156], [161], RISK_LANES:180-181, NR-SUPPORT-01-S1:75-79); finding loop 1 đều có file:line
    contradiction: 5    # không trái chữ TBCH-DOC; số hard gate, 10/15, Chờ 15, gray-box 45, Q 35, phủ thiết kế / thực thi khớp giữa intake ↔ plan ↔ case; nhãn R-08 / R-09 lạc quan là should-fix (N1), không phải mâu thuẫn nguồn
    subtotal: 15
  quality:
    acCoverage: 5           # 15/15 R + 9/9 §6 có ≥ 1 case nhóm A không Chờ (công thức SCORING không đổi theo nhãn vế)
    caseCompleteness: 4     # A vẫn thiên Positive, Edge / Error ở B; vế chỉ có B / Chờ / giả định: R-03, R-05 (group), R-06, R-08, R-09, R-10, R-12, R-14
    defectQuality: n/a      # design mode
    automationStability: n/a   # automationPresent: false
  total: 94                 # 40*(15/15) + 60*(avg(5,4)=4.5 /5) = 40.0 + 54.0 = 94.0
  gate: pass                # rule 1: không must-fix high/critical; rule 2: ⑤ = 5, không finding thiếu evidence; rule 3: 94 >= 85
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # N1 nên sửa trước khi commit (đổi nhãn + số 7/8 hoặc 8/7), không chặn gate
```
