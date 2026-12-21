# REVIEW-NR-XEM-TRUOC-FILE (XTFL, Z11) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-NR-XEM-TRUOC-FILE.md` + `wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md` (309 case = A 264 / B 45, mã XTFL, gộp từ 7 part, ID-MAP ở `wiki/qa/test-cases/_parts-NR-XEM-TRUOC-FILE/ID-MAP.md`) + `wiki/qa/intake/INTAKE-NR-XEM-TRUOC-FILE.md` (có mục "Q bổ sung từ Phase 3": Q-21…Q-39). Nguồn: `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại.md` (310 dòng, tiền tố `ZXT:`; ZC-008, Approved).
- Mode: design · shift-left · lane high-risk (hard gate security-test + cross-service-e2e) · loopIteration 0 · reviewer: qa-reviewer · 2026-12-18 · read-only (không sửa case / TP / intake, không git). Chuẩn chấm: `wiki/SCORING.md`, brief `OUTLINE-1712/_brief-orchestrator.md` §4–§8, ghi chú gộp `_notes-dot2-gop.md` (mục Z11 + "Sau gộp — Z11"), skill `qa-test-case-writing`.
- Kết quả: **gate loop-back (block), total 91.33**. 1 must-fix (high, sửa cơ học 4 ô Expected + Note + 1 dòng ma trận, KHÔNG cần chờ BA): cụm Q-37 — [XTFL_222], [XTFL_223], [XTFL_227] khẳng định vế vị trí ảnh khi về mức 1 (vế mà chính Q-37 xác nhận là mâu thuẫn tài liệu) trong khi [XTFL_234] ghi Chờ; 7 should-fix; ghi chú. Mọi thứ còn lại sạch (kiểm máy 309/309). Sau khi vá MF-1, gate chuyển pass mà không cần chấm lại toàn bộ.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 309/309 Trace là mã gốc có thật (NR-01, BR-01…39, AC-01…48, TOAST-01/02) hoặc mã gán intake §2.2; 0 no-such-ac, 0 out-of-spec ở nhóm A; vế BR/bảng không AC đều ở nhóm A; GA-01…13 đều đã Hồng duyệt; GA-14 không xuất hiện ở Trace/Expected/Note của bất kỳ case nào
    attribution: 5      # ② 264/264 case A và 45/45 case B có Evidence; 183 trích nguyên văn `ZXT:<dòng>` đối chiếu bằng script: 170 khớp ngay, 13 còn lại kiểm tay đều lành tính (khác định dạng bảng/backtick, hoặc trích THUHOI / ESC / NRDS / GA-10 đúng nguồn khai); Thống kê + ma trận khớp thực đếm
    contradiction: 4    # ⑤ Q-37: Expected của [222] bước 5, [223] bước 4+7, [227] bước 3 khẳng định "giữ tại vị trí con trỏ" khi về mức 1 — trái BR-29 (ZXT:224) khi con trỏ lệch tâm; Q-37 tự nhận "hai câu không thể cùng đúng" (MF-1). Hard gate ⑤ < 5
    subtotal: 14
  quality:
    acCoverage: 5       # 48/48 AC, 39/39 BR, mỗi cái có ≥ 1 case nhóm A KHÔNG Chờ (script); AC-27 [3] và vế trang 2 chỉ Chờ Q-11 — đúng, AC-27 vẫn có [187][188]
    caseCompleteness: 4 # Happy/Edge/Error đủ ở các AC trọng yếu (AC-06 8 nhánh, 09, 19, 26, 28, 29, 31, 37, 38, 45); AC-14/15/18/22/34/36/46/47 chỉ một loại case A (Happy) — phần Edge/Error nằm ở case BR hoặc nhóm B, chấp nhận được
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 91.33          # 40*(14/15) + 60*(4.5/5) = 37.33 + 54.00
  gate: loop-back       # SCORING gate 2: ⑤ < 5 → loop-back (không cho pass dù total ≥ 85); MF-1 mức high
  weakDim: []
nextAction: loop-back-to-qa-test-case-writer   # loopIteration = 0 → còn 1 vòng; chỉ cần sửa MF-1 rồi re-review 5 ô, không chạy lại toàn bộ
```

Ghi chú gate: không có critical; không có finding thiếu evidence; total 91.33 ≥ 85. Gate bị chặn ở ⑤ < 5 theo SCORING mục GATE.2 (mâu thuẫn nguồn). Đây là chặn do một lỗi cô lập, không phải do chất lượng chung.

## 2. Kiểm máy / đối chiếu nguồn

Script dựng trong scratchpad (read-only), đọc bảng 309 hàng từ `NR-XEM-TRUOC-FILE.md`:

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 309 hàng `[XTFL_001]`…`[XTFL_309]` liên tục, không trùng ID; mọi hàng đủ 15 ô; Round 1/2/3 = `Todo` 309/309; Error Code, Date, Tester trống 309/309; ID-MAP: 313 dòng part − 4 trùng = 309 (A 266→264, B 47→45) khớp |
| Expected theo bước | 309/309 dòng Expected bắt đầu bằng số bước và số đó có trong Steps (0 lệch); 0 "ĐO & GHI" ở nhóm A; 45/45 nhóm B có ĐO & GHI |
| Nhóm A | 264/264 có `Ưu tiên`, `Loại`, `Evidence:` ở Note; nhóm B 45/45 có `Ưu tiên`, "Loại: QA bổ sung…", `Evidence:`, Trace dạng "(liên quan)" hoặc GA |
| GA ↔ Trace | 0 case nhắc `GA-nn` ở Expected / Note / Pre / Data / Steps mà Trace thiếu GA đó (bài học lỗi số 1 đợt 1: đã sạch). 68 case A có GA ở Trace = số trong Thống kê |
| GA-14 (chưa duyệt) | `grep GA-14` toàn file chỉ có 5 chỗ, cả 5 đều là câu "chưa được Hồng duyệt — không assert" (dòng 5, 12, 484, 507, 752). Không case nào dựa GA-14 ở Trace/Expected. [XTFL_160] (A) và [XTFL_289] (B, bước 7) ghi `Chờ Q-20` đúng; Note [160] nêu rõ "không dùng mốc tải file làm tiêu chí tên miền". Một biên giới nhỏ ở [158]/[159]: SF-2 |
| Chờ Q ↔ KHÔNG tính phủ | 16 case có `Chờ Q-nn` trong Expected (A 14: 030, 071, 072, 075, 155, 156, 157, 160, 166, 167, 189, 190, 234, 252; B 2: 276, 289) — đủ 16/16 có Note "KHÔNG tính phủ" + `❓ Cần chốt`, khớp Thống kê (`:538`). 0 case "Chờ" ở Expected mà thiếu Note; 0 Note "KHÔNG tính phủ" mà Expected không có Chờ. Không Q nào chặn toàn cục → không đánh Chờ hàng loạt, đúng quy ước |
| Blocked ≠ Chờ | Q-03: 66 case nhắc, Q-19: 47 case nhắc — đều ghi `Blocked (Q-03/Q-19 mục n)` ở Note, KHÔNG nằm trong Expected `Chờ` (đúng TP §3.1, brief §8) |
| AC / BR coverage | Mọi AC-01…48 và BR-01…39 có ≥ 1 case nhóm A không Chờ. Ma trận AC → case (`:596-648`) khớp Trace theo script. Vế "phủ một phần" khai đúng: BR-26/27/28/39, AC-27, riêng AC-33 khai sai (MF-1) |
| Trích nguồn | 183 trích có ngoặc kép ở Note "Nguồn:" — 170 khớp nguyên văn đúng dòng. 13 ca lệch do định dạng/nguồn khác (bảng `ZXT:160-163` bị tách ô, backtick `Hôm nay lúc HH:mm`, trích THUHOI:119/:172, ESC:27, NRDS:35 đã kiểm trong các file `tailieu/` tương ứng, GA-10 trích đúng INTAKE §9) |
| Chuỗi nguyên văn | Toàn bộ tooltip "Nhấn để xem trước", "Lưu về máy", "Đóng", "Thu nhỏ", "Phóng to", "Đặt lại thu phóng", nhãn "Trang" + "/ {Tổng}", TOAST-01 (chữ K hoa), TOAST-02, tiêu đề + mô tả lỗi 5.6 khớp `ZXT:80, 98-99, 117-121, 130-132, 141-142, 244-245`; không dùng nhầm toast "Đã bắt đầu tải ảnh…" |
| Payload | 0 payload (grep `script/onerror/javascript:/<img/<svg`: chỉ có chữ "Đếm bằng script" ở Thống kê). FX21/FX26/FX27 mô tả bằng lời |
| OOS (`ZXT:38-46`) | Không có case "xem trước" cho `.pptx/.webp/.zip`; chỉ case phủ định [007], [008], [010], [045]–[049]. Không case sửa/in/chia sẻ/tìm trong file/xoay ảnh/mobile |
| Thống kê (`:530-548`) | Khớp thực đếm: A Positive 98 / Negative 53 / Edge 89 / UI 10 / Security 14; B Edge 21 / UI 11 / Security 7 / Perf 5 / Negative 1; Chờ A 14, B 2; Q-theo-case (Q-01:1, Q-05:3, Q-06:2, Q-11:2, Q-20:2, Q-22:2, Q-23:1, Q-26:1, Q-36:1, Q-37:1 = 16) khớp |
| Mẫu đối chiếu từng dòng | **≥ 125 case A** đọc đủ Steps/Expected/Note đối chiếu `ZXT`: 001–007, 009–016 (qua Purpose/Expected), 018–031, 033–040, 043–050, 051–079 (phần lớn), 080–113 (phần lớn), 115, 117–129, 131–136, 140–145, 149–168, 169, 177, 180–181, 183, 185, 187–194, 197, 200–201, 203, 205–209, 213, 215, 218, 221–227, 229, 232, 234, 236, 240–250, 252–264. Toàn bộ Security (A 14: 150–154, 155, 156, 157, 162, 166, 167, 158–160, 121, 122), cross-service ([136], [128], [129], [039]–[042], [084], [123], [124], [168]), Chờ (16/16) và B (45/45) đã đọc từng dòng |

## 3. Kiểm riêng theo yêu cầu

### 3.1 Q-37 (mâu thuẫn AC-33[2] / T63-3 / T63-4 với BR-29) và [XTFL_222], [XTFL_223], [XTFL_234]

Nguồn: `ZXT:287` AC-33[2] "ảnh chuyển về mức 1, chi tiết Y giữ tại vị trí con trỏ"; `ZXT:184-185` T63-3/T63-4 "lấy vị trí con trỏ làm điểm zoom" (kể cả khi về mức 1); `ZXT:224` BR-29 "Ở mức 1, ảnh căn giữa, hiển thị trọn trong vùng nội dung". Con trỏ lệch tâm → hai câu không cùng đúng (đúng như Q-37 mô tả; mô tả Q-37 chính xác, trích dòng đúng).

| Case | Dòng | Nhận xét |
| --- | --- | --- |
| [XTFL_234] (A, Edge) | `:339` | **Đạt.** Cuộn chuột xuống về mức 1 tại điểm lệch tâm: Expected 2 chỉ W = 1,25 × W1; Expected 4 giữ `W = W1` còn vế vị trí là `Chờ Q-37` (nêu rõ cả hai cách hiểu, hộp bao trùng B1 hay giữ Y); Note `❓ Cần chốt: Q-37` + `KHÔNG tính phủ (phần vị trí ảnh)`; Trace BR-29 · T63-3. Đúng quy ước brief §4 |
| [XTFL_222] (A, Positive) | `:327` | **Chưa đạt.** Expected 5 khẳng định "Ảnh chuyển về mức 1 (W = W1); chi tiết Y giữ tại vị trí con trỏ" — chính vế bị Q-37 nghi ngờ. Note có "Liên quan Q-37 … case này chỉ assert điều AC-33[2] nêu" nhưng KHÔNG có `❓ Cần chốt` / `KHÔNG tính phủ`; Quy ước dữ liệu #3 còn quy định dung sai ≤ 2 px nên case sẽ **fail oan** nếu hệ thống căn giữa đúng BR-29 |
| [XTFL_223] (A, Edge) | `:328` | **Chưa đạt.** Bước 4 (mức 0,5 → double click → mức 1) và bước 7 (mức 4 → double click → mức 1, điểm P chọn khi chạy) khẳng định "X / P giữ tại vị trí con trỏ" — cùng vế mâu thuẫn, và mở rộng sang 2 ngữ cảnh mà AC-33[2] không nêu (chỉ nêu từ mức 2). Note **không nhắc Q-37**, Trace `T63-4 · BR-31` không báo vế phụ thuộc Q |
| [XTFL_227] (A, Positive) — phát hiện thêm | `:332` | **Chưa đạt.** Bước 3 (Ctrl + cuộn lên từ mức 0,75 về mức 1) khẳng định "W = W1 (mức 1); Y giữ tại vị trí con trỏ" — cũng là về mức 1 bằng thao tác lấy con trỏ làm điểm zoom (T63-2), cùng vế Q-37; Note không nhắc Q-37 |

Hệ quả: vế "giữ tại con trỏ khi về mức 1" đang được khẳng định ở 3 case A và để Chờ ở 1 case A — **cùng một vế được đối xử ngược nhau**; ma trận AC-33 (`NR-XEM-TRUOC-FILE.md:632`) ghi "Đã phủ 4 nhánh theo chữ AC" nên nhánh [2] được tính phủ dù phụ thuộc Q-37 ("Chặn một phần" theo chính bảng Q, `:524`). Vi phạm brief §4 ("Case phụ thuộc câu hỏi chưa chốt: Expected ghi `Chờ Q-nn`, Note KHÔNG tính phủ") và SCORING ⑤ → MF-1.

Các case về mức 1 khác đã rà, **không** dính Q-37: [229] (icon Phóng to/Thu nhỏ lấy tâm vùng nội dung → khớp BR-29), [232] (Kính lúp, "ảnh căn giữa" — `ZXT:186, :131`), [221], [224], [226], [236] (đi từ mức 1 ra ngoài, hoặc không assert vị trí khi về mức 1), [241]/[242] (BR-32).

### 3.2 GA-14 không được làm căn cứ Expected

Đạt, với một biên giới nhỏ. Chi tiết ở §2 (dòng "GA-14") và SF-2: [XTFL_158] Expected 5 / [XTFL_159] Expected 3 viết "không có request nào tới bộ xem Microsoft hay dịch vụ xem tài liệu trực tuyến" — vế "hay dịch vụ xem tài liệu trực tuyến nào" trùng nửa sau của GA-14 (`TP:269`), trong khi chữ tài liệu chỉ đủ để khẳng định "bộ xem Microsoft" (định nghĩa `ZXT:57` + PDF.js/trình duyệt `ZXT:58, :162-163`).

### 3.3 Lưu ý Q-03 / Q-19 (không phải lỗi artifact)

Q-03 chặn thực thi 66 case (60 nhóm A) và Q-19 chặn 47 case. Hai hard gate (`cross-service-e2e`: [136], [128], [129]; `security-test` link tạm: [150]–[154]) **chưa chứng minh được** nếu Q-03/Q-19 mục 6 không xử lý; sign-off có điều kiện do Hồng quyết (đã ghi ở Thống kê và TP §4). Không trừ điểm vì thiết kế đã đủ, `Blocked` đúng chỗ.

## 4. Must-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer) |
| --- | --- | --- | --- | --- |
| MF-1 | high (`result-contradicts-spec`, ⑤; + coverage over-claim ở ma trận AC-33) | [XTFL_222] `:327` Expected 5; [XTFL_223] `:328` Expected 4 + 7 (và Note); [XTFL_227] `:332` Expected 3 (và Note); ma trận `:632` | Khẳng định "giữ tại vị trí con trỏ" ở thời điểm ảnh về mức 1 trong khi Q-37 (`ZXT:287` / `:184-185` vs `:224`) xác nhận hai câu tài liệu mâu thuẫn; [234] cùng vế đã `Chờ Q-37`. Ma trận AC-33 tính nhánh [2] là "Đã phủ" | (a) [222] bước 5: giữ `Ảnh chuyển về mức 1 (W = W1)`, đổi phần sau thành `Chờ Q-37: chi tiết Y giữ tại vị trí con trỏ (AC-33[2]) hay ảnh căn giữa, hiển thị trọn (BR-29)`; Note thêm `❓ Cần chốt: Q-37` + `KHÔNG tính phủ (phần vị trí ảnh)`. (b) [223] bước 4 và 7: giữ `W = W1` + trạng thái icon (đây là phần BR-31/T63-4 đã khẳng định: enable trở lại), phần "X / P giữ tại vị trí con trỏ" → `Chờ Q-37`; thêm Note như (a). (c) [227] bước 3: giữ `W = W1 (mức 1)`, phần vị trí → `Chờ Q-37`; thêm Note như (a); bước 2 và 4 giữ nguyên (không về mức 1). (d) Ma trận AC-33 (`:632`): đổi "Đã phủ 4 nhánh theo chữ AC" thành "Phủ một phần — [2] vế vị trí ảnh Chờ Q-37 (case [222] chỉ tính phủ phần mức 1 / W = W1); [1][3][4] đủ"; cập nhật Thống kê Chờ A 14 → 17 (Q-37: 1 → 4) và bảng Q-37 (`Chờ: [234], [222], [223], [227]`). Không đổi Trace, không thêm case; không cần chờ BA |

## 5. Should-fix

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-1 | medium | [XTFL_119] `:187` Expected 6 | Expected rẽ nhánh "lấy được file thì Trình xem mở, không lấy được thì toast TOAST-02 + tự tải" — mỗi nhánh đúng theo T62-3/T62-4 (`ZXT:173-174`) nhưng case không phân biệt được "đúng" với "lỗi": nếu sau thu hồi hệ thống không lấy được file do bug thì vẫn pass. BR-03 (`ZXT:198`) khẳng định tin thu hồi vẫn xem trước được; `[043]` cùng loại dữ liệu đã viết deterministic | Pre ghi rõ "tin thu hồi nhưng file còn trên Zalo (còn nguồn)" như [043]; Expected 6 = tooltip + Trình xem mở `F1_THU_HOI_DANG_MO.pdf` (bỏ nhánh "không lấy được"; nhánh đó đã có ở [061] với bản `…_MAT_NGUON`); nếu dữ liệu không đạt → ghi "dữ liệu chưa đạt" vào Note (cách [145]/[149]) |
| SF-2 | medium | [XTFL_158] `:240` Expected 5; [XTFL_159] `:241` Expected 3 | "hay dịch vụ xem tài liệu trực tuyến [nào]" rộng hơn chữ tài liệu (`ZXT:222` "không gửi file ra hệ thống bên ngoài", `ZXT:57` định nghĩa "Bộ xem Microsoft") và trùng nửa sau GA-14 (`TP:269`) chưa duyệt. Nhóm A khẳng định cả cụm | Giới hạn Expected còn "không có request nào tới bộ xem Microsoft (host ghi ở bước 2 của [158])"; phần "dịch vụ xem tài liệu khác" chuyển sang vế `Chờ Q-20` (đã có [160]); Note [158] giữ câu "Phạm vi khẳng định" |
| SF-3 | medium (nhóm B khẳng định như requirement) | [XTFL_282] `:431` Expected 1–2; [XTFL_281] `:430` Expected 2; [XTFL_284] `:433` Expected 5 | Nhóm B nhưng Expected bước 1–2 khẳng định (trạng thái lỗi 5.6 chữ nguyên văn — vế BR-34 đã phủ ở [243]–[249]; tên file tại thanh thông tin = tên thẻ — `ZXT:96`; "mở lại hiển thị bình thường"). Theo quy tắc: nhóm B không khẳng định như requirement | Bỏ các vế đã phủ ở case A (282: giữ ĐO & GHI phần "tab mới / hộp thoại / request / Console", ghi tham chiếu "[kỳ vọng theo BR-34]" như [278]); [281]/[284] chuyển phần khẳng định thành `ĐO & GHI … [kỳ vọng QA: …]` |
| SF-4 | low | [XTFL_080] `:140` Purpose + Expected 4 | "Thông tin gửi đúng khuôn 3 phần … ngăn bằng ' - '" nhưng Data lấy tên gợi nhớ "Anh Bảo - HĐ" (TP §3.2 B2) chứa chính " - " → thực tế có 4 đoạn, tester không tách được 3 phần | Bỏ chữ "3 phần" khỏi Purpose/Expected (giữ "dạng `{Tên} - {Thời gian} - {Dung lượng}`") hoặc đổi dữ liệu [080] sang người gửi có tên không chứa " - " (ví dụ D "Đinh Văn Dũng") |
| SF-5 | low | [XTFL_057] `:105` Expected 3 | Nhóm A khẳng định "Ngay khi quá mốc 15 giây" nhưng Q-24 (sai số quanh mốc) chưa trả lời; Note không nêu dung sai, [268] (B) mới đo | Thêm vào Expected/Note: dung sai QA đọc trên video (ví dụ ≤ 1 giây, ghi giây thực vào Note) kèm tham chiếu Q-24 không chặn; không đổi vế khẳng định "không toast trước mốc" |
| SF-6 | low | [XTFL_073] `:125` Expected 4; [XTFL_074] `:126` Expected 4 | "Không có mục tải `F8_CHAM.pdf` / không phát sinh tải" sau khi chuyển hội thoại: BR-14 (`ZXT:209`) chỉ nêu "không mở Trình xem"; "không tải" suy ra từ BR-09 (`:204`, nhánh lấy được: không tải). Q-23 chỉ phủ nhánh thất bại | Thêm vào Note: "Nguồn: BR-09 (nhánh lấy được file: không tải)" hoặc ghi rõ phần "không tải" suy ra; giữ khẳng định |
| SF-7 | low | Thống kê `:538`, ma trận `:584` (BR-29), TP §7 | Sau MF-1 cần đồng bộ BR-29 "Đã phủ" (nếu [222]/[223] từng được tính cho BR-29) — kiểm lại danh sách "Khẳng định" của BR-29 và ghi vế vị trí khi về mức 1 là "Chờ Q-37" | Làm cùng lượt với MF-1(d) |

## 6. Ghi chú / nit (không trừ điểm)

| # | Vị trí | Nội dung |
| --- | --- | --- |
| N-1 | Nhóm B perf / a11y | B Performance = 5 ([268], [294], [307], [308], [309]) so với TP §2 "tối đa ~3"; a11y ~6 ([273], [297]–[301]) so với "~5". [268] đo 15 giây (lặp [057]) và [294] (FX29 pixel lớn) là phần thêm. Chấp nhận vì mỗi case có lý do riêng ("Lý do thêm" ở Note), nhưng nếu muốn đúng trần: gộp [309] vào [307] |
| N-2 | [XTFL_153] `:234`, [XTFL_163]–[165] `:246-248` | Note có `❓ Cần chốt: Q-29 / Q-31` nhưng Expected không Chờ — đúng (Q không chặn Expected; đã ghi "chỉ ghi nhận" / "dữ liệu chưa đạt") |
| N-3 | [XTFL_168], [187], [188] (`:257, :280, :281`) | Expected "trang 1 hiển thị trọn" bám chữ BR-28 (`ZXT:223`) nhưng Q-34 (thanh công cụ nổi có che đáy trang 1 không) mở; bảng Q đã ghi "nếu BA trả lời 'được che' thì sửa Expected 3 case" — theo dõi khi Q-34 có đáp án |
| N-4 | [XTFL_162] `:245` | A (Security) chỉ kiểm U0 không thấy hội thoại (UI), không chứng minh "không bổ sung quyền mới" ở tầng link/tệp; phần đó có ở [280] (B, dán địa chỉ) và [278] (B, sửa định danh link). Hợp lý vì tài liệu không mô tả hành vi API; nên giữ nhóm B ở trạng thái "ĐO & GHI" như hiện tại |
| N-5 | Hard gate security — "link không dùng chéo tài khoản / workspace" | Chỉ có ở B ([278]); nhóm A không có vì BR-26 không nêu — đúng quy ước (TP §3.5) |
| N-6 | [XTFL_121] `:189`, [XTFL_123], [XTFL_124] | Case AC-45 [2][3][4]: Note [121] ghi "Blocked nếu chưa có Q-19 mục 7" nhưng [123]/[124] chỉ ghi ở Precondition ("có cách ngắt T2 có kiểm soát (Q-19 mục 7)"); thêm dòng `Thực thi: Blocked (Q-19 mục 7)` ở Note cho thống nhất với [121]/[166] |
| N-7 | `TP` (đã biết, ghi nhận không trừ điểm lặp — `_notes-dot2-gop.md` §"Sau gộp — Z11") | TP §3.3.3 thiếu F5_CU.docx, F3_CU.pdf, F1_K2_DONG_BO.pdf, F1_XOA_DANG_MO.pdf; §3.2/§3.3 thiếu người gửi + hội thoại (F1.pdf C trong N1, F5.docx D trong N1, F7.png T1 từ app Zalo trong N1, F1.pdf CV-K5, "Tin M - XTFL", AV-2, "Đinh Văn Dũng XT"); dữ liệu P7 (ANH-B1, F1_DXTG.pdf, F5_GUI_P7.docx, F2_GUI_P7.pptx, "XTFL-P7 tin M"; bỏ F1_R5.pdf); §3.1 W-HEP 1280×1024; §3.3.2 đuôi OOS (.gif .heic .txt .rar video audio), Excel đổi đuôi, FX33, JPEG đổi đuôi .png; N3/N4 (Q-31); §5.3 Q-21…Q-39 + GA-14; §7 xếp nhóm A/B theo file gộp (TP §7 xếp `.doc/.xls/.jpeg`, hoa/thường, biên ±1 B… vào B, file gộp xếp A — file gộp đúng quy ước brief §4); `status: Draft`; intake `status: high-risk-pending-confirmation` stale; TP `:306-324` còn trỏ path part cũ. Planner sẽ sửa — không lặp trừ điểm |
| N-8 | Chờ Q-01 / Q-05 / Q-06 / Q-11 / Q-20 / Q-22 / Q-23 / Q-26 / Q-36 | Mọi case Chờ liệt kê vế Chờ và vế khẳng định tách rõ (bước nào Chờ, bước nào khẳng định). Đây là mẫu tốt, không đổi |
| N-9 | Trùng / độn | Không có cặp trùng hoàn toàn. 5 cặp chồng một phần đã ghi ở ID-MAP và Note ([249]↔[107], [259]↔[100], [255]↔[106], [262]–[264] Firefox, [290]↔[285]) — giữ, đồng ý. Đã gộp 4 case trùng ở bước gộp (509→[106], 605→[045]–[049], 346+622→[289]) — xác nhận đúng như Hồng đã quyết |

## 7. Ảnh hưởng chéo

Đồng ý với mục "Ảnh hưởng chéo" của file case (`NR-XEM-TRUOC-FILE.md:754-762`) và intake §4A (CRNR-TRINH-XEM-ANH, NR-DA-XEM-TIN-GUI [DXTG_165] Chờ Q-12(c) ↔ Q-38, THUHOI Đ-05, CR-DUNG-LUONG-GUI-TEP Đ-01 / bộ D13, ESC Đ-02). Không bổ sung, không sửa case cũ (brief §7).

## 8. Kết luận

Chất lượng bám nguồn rất tốt cho 309 case: trace thật, Expected theo bước 309/309, trích nguồn khớp 170/183 (13 còn lại kiểm tay lành tính), GA đã duyệt ghi ở Trace đủ, GA-14 không làm căn cứ, 16 case Chờ đều có "KHÔNG tính phủ", Blocked tách khỏi Chờ, 0 payload, ma trận AC/BR khớp Trace theo script, hard gate được phủ (phần chạy được phụ thuộc Q-03 / Q-19).

Chỉ một vấn đề chặn: cụm Q-37 — vế mà tài liệu tự mâu thuẫn đang được khẳng định ở [222], [223], [227] và đếm là "đã phủ" AC-33[2], trong khi [234] ghi Chờ đúng. Vá cơ học (4 ô Expected, 3 Note, 1 dòng ma trận + Thống kê) bằng qa-test-case-writer, không chờ BA; sau đó chỉ cần re-review 5 ô (đã chỉ ra ở MF-1) là chuyển gate pass. SF-1…SF-3 nên làm cùng lượt. Việc còn lại thuộc planner (TP lệch đã biết) và qa-wiki-logger.

---

## Loop 1 (18/12) — re-review sau khi qa-test-case-writer sửa MF-1 + SF-1…SF-7 + N-6

- Phạm vi: chỉ các ô đã sửa + kiểm lại cơ học toàn file (parse lại 309 hàng bằng script, đọc nguyên văn từng ô sửa, đối chiếu nguồn `ZXT`). Không sửa case / TP / intake, không git. Lịch sử cập nhật cuối file (`NR-XEM-TRUOC-FILE.md:776`) liệt kê mã case đã sửa — khớp với những gì tìm thấy trên disk.
- Kết quả: **gate pass, total 94.00** (loop 0: 91.33 loop-back). MF-1 đã đóng; SF-1…SF-7 và N-6 đã đóng; không phát sinh lỗi mới ở mức must-fix/should-fix; còn 3 nit.

### 1. Score loop 1

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① không đổi: 309/309 Trace thật, GA-14 không ở Trace/Expected, 0 out-of-spec ở nhóm A
    attribution: 5      # ② không đổi: Evidence 309/309; trích ZXT ở các ô sửa khớp nguyên văn (ZXT:57/58/162/163/184-185/198/204/209/222/224/226/287)
    contradiction: 5    # ⑤ MF-1 đóng: cả 4 case Q-37 ([222][223][227][234]) cùng đối xử `Chờ Q-37` ở vế vị trí ảnh khi về mức 1; không còn khẳng định trái BR-29
    subtotal: 15
  quality:
    acCoverage: 5       # 48/48 AC có case A khẳng định không phụ thuộc Chờ (AC-27, AC-33 khai "phủ một phần" đúng); 39/39 BR có case A khẳng định (BR-26/27/28/39 phủ một phần, khai đúng)
    caseCompleteness: 4 # không đổi
    defectQuality: n/a
    automationStability: n/a
  total: 94.00          # 40*(15/15) + 60*(4.5/5) = 40 + 54
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

### 2. Kiểm MF-1 (Q-37)

| Ô | Dòng | Kết quả |
| --- | --- | --- |
| [XTFL_222] b5 | `:327` | Đạt. Giữ `W = W1`; vế "Y giữ tại vị trí con trỏ" đổi thành `Chờ Q-37 …` nêu cả hai cách hiểu (AC-33[2] / BR-29), yêu cầu ghi tọa độ Y + hộp bao ảnh, "không kết luận theo dung sai ≤ 2 px" (hết nguy cơ fail oan). Note: `❓ Cần chốt: Q-37`, `KHÔNG tính phủ (phần vị trí ảnh…); phần W = W1 vẫn khẳng định`. Purpose đã thêm "(vị trí Y … chờ Q-37)". Bước 2 vẫn khẳng định W = 2 × W1 |
| [XTFL_223] b4, b7 | `:328` | Đạt. Bước 4 và 7 giữ `W = W1` + trạng thái icon enable (đúng BR-31, `ZXT:226`), vế vị trí X / P → `Chờ Q-37`. Bước 2, 5 không về mức 1 → khẳng định đủ. Note đầy đủ, Nguồn `ZXT:185`, `ZXT:226` |
| [XTFL_227] b3 | `:332` | Đạt. Bước 3 `W = W1` khẳng định, vị trí → `Chờ Q-37`; bước 2 và 4 (không về mức 1) giữ khẳng định, Note ghi rõ "Bước 2 và 4 … khẳng định đủ". Purpose ghi "(nấc về mức 1: vị trí chờ Q-37)" |
| [XTFL_234] | `:339` | Giữ nguyên, đã đạt từ loop 0 |
| Ma trận AC-33 | `:632` | Đạt: "Phủ một phần, [2] vế vị trí Chờ Q-37 … [XTFL_222] chỉ tính phủ phần về mức 1 / W = W1; [1][3][4] đủ"; Khẳng định [221][224][225], Có vế Chờ [222] |
| Ma trận T63-2 / T63-4 / BR-29 | `:665`, `:667`, `:584` | Đạt: [227], [222]/[223], [234] ghi ở "Có vế Chờ"; hàng BR-29 nêu rõ vế vị trí khi về mức 1 Chờ Q-37 |
| Bảng Q-37 | `:524` | Đạt: Chờ [222][223][227][234], "Chặn một phần … Chờ ở cả 4 case; phần W = W1 và trạng thái icon vẫn khẳng định" |
| Quy ước #3 | `:724` | Đạt: dung sai ≤ 2 px chỉ dùng khi mức đích khác 1; thao tác về mức 1 chỉ ghi tọa độ + hộp bao, không dùng để Pass/Fail |
| Thống kê | `:536`, `:541` | Đạt: Chờ A 19 (liệt kê đủ 19 mã), B 2; theo Q: Q-01:1 · Q-05:3 · Q-06:2 · Q-11:2 · Q-20:4 · Q-22:2 · Q-23:1 · Q-26:1 · Q-36:1 · Q-37:4 = 21 = A 19 + B 2 (khớp script) |

### 3. Kiểm SF

| SF | Kết quả |
| --- | --- |
| SF-1 [XTFL_119] `:187` | Đạt. Pre ghi "sau khi thu hồi file vẫn còn trên Zalo (còn nguồn, như [XTFL_043])"; Expected 6 chỉ còn nhánh mở được `F1_THU_HOI_DANG_MO.pdf` + tooltip + không tự tải / không toast; Note có nhánh "dữ liệu chưa đạt" và chỉ [XTFL_061] cho nhánh không lấy được. Trace thêm BR-03, Nguồn `ZXT:198` |
| SF-2 [XTFL_158] `:240`, [XTFL_159] `:241` (+ BR-27 `:582`, Q-20 `:507`, [160] `:242`) | Đạt. Expected 5/3 khẳng định đúng vế "không request tới bộ xem Microsoft" (`ZXT:57/58/162/163`); vế "dịch vụ xem tài liệu khác" → `Chờ Q-20` đối chiếu host ở [160]; Note `KHÔNG tính phủ (phần dịch vụ xem tài liệu khác)` + "Phạm vi khẳng định". GA-14 vẫn không là căn cứ (Note [160] giữ câu "chưa được Hồng duyệt"). Ma trận BR-27 = "Phủ một phần"; bảng Q-20 liệt kê [158][159][160][289]; Thống kê Q-20: 4 |
| SF-3 [XTFL_281] `:430`, [XTFL_282] `:431`, [XTFL_284] `:433` | Đạt. Toàn bộ Expected là `ĐO & GHI … [kỳ vọng QA: …]` hoặc `[kỳ vọng theo BR-34 — phủ ở [XTFL_243]–[XTFL_249]]`; không còn khẳng định như requirement ở nhóm B. [284] thêm thao tác mở lại ở bước 5 và Expected 5 khớp Steps |
| SF-4 [XTFL_080] `:140` | Đạt. Bỏ "3 phần"; Expected 4 ghi "Anh Bảo - HĐ - {Thời gian gửi} - {Dung lượng}" và chú thích tên gợi nhớ chứa sẵn " - " |
| SF-5 [XTFL_057] `:105` | Đạt. Expected 3 thêm "dung sai đo ≤ 1 giây; ghi giây thực vào Note"; Note nói rõ đây là sai số đọc video của QA, không phải quy tắc tài liệu; bảng Q-24 (`:511`) cập nhật, Q-24 vẫn không chặn |
| SF-6 [XTFL_073] `:125`, [XTFL_074] `:126` | Đạt. Note ghi rõ vế "không tải" suy ra từ `ZXT:204` BR-09, BR-14 chỉ nêu không mở Trình xem |
| SF-7 | Đạt. BR-29 (`:584`) đã đồng bộ với MF-1 |
| N-6 [XTFL_121]/[123]/[124] `:189`, `:191`, `:192` | Đạt. Cả ba có dòng `Thực thi: Blocked (Q-19 mục 7) nếu chưa có cách … có kiểm soát` |

### 4. Kiểm lỗi mới do việc sửa

Script (parse lại 309 hàng) cho kết quả:

- 309 hàng, 15 ô, A 264 / B 45; ID liên tục; Round 1/2/3 = `Todo`; Error Code trống; 0 payload; 0 GA ở nội dung mà thiếu ở Trace; GA-14 không có ở Trace/Expected.
- Số bước Expected ↔ Steps: 0 lệch (kể cả [222], [223], [227], [284], [158], [159]); 0 Expected nhóm A có "ĐO & GHI"; 45/45 nhóm B có ĐO & GHI.
- Chờ ↔ KHÔNG tính phủ: 21 case có `Chờ Q-nn` ở Expected (A 19, B 2) = 21 case có Note "KHÔNG tính phủ"; 0 Chờ thiếu Note, 0 Note thừa. Danh sách khớp Thống kê `:536`.
- Phủ: 48/48 AC và 39/39 BR vẫn có case A khẳng định. BR-27 giờ chỉ còn case phủ một phần ([158][159] khẳng định vế bộ xem Microsoft, vế khác Chờ) — đã khai đúng "Phủ một phần" ở ma trận và Thống kê (`:538`, thêm BR-27 vào danh sách phủ một phần). Đúng tinh thần quy ước (không over-claim).

### 5. Còn lại (không chặn)

- **MF còn lại: 0. SF còn lại: 0.**
- Nit loop 1:
  - N-10: ma trận BR-22 (`:577`, [227]), BR-30 (`:585`, [227]), BR-31 (`:586`, [223]) vẫn liệt kê case dưới "Khẳng định" mà không thêm "Có vế Chờ" (phần khẳng định của BR đó — W, icon, Ctrl + cuộn không về mức 1 — vẫn đúng, các BR đều còn case khẳng định khác); nên đồng bộ cho gọn.
  - N-11: BR-27 hiện không còn case nào khẳng định toàn vế (hard gate security-test) — chỉ chấp nhận được vì vế tên miền "bên ngoài" chưa có căn cứ duyệt (GA-14); khi Q-20 có đáp án cần mở khóa [158][159][160][289].
  - N-12: Hard gate cross-service-e2e / security-test vẫn phụ thuộc Q-03 / Q-19 khi thực thi (`Blocked`) — sign-off có điều kiện đã được Hồng quyết; không trừ điểm.
- Các ghi chú loop 0 (N-1…N-5, N-7…N-9) giữ nguyên; lệch TP đã biết (N-7) thuộc planner, không trừ lặp.

Kết luận loop 1: gate **pass** (total 94.00, ①5 ②5 ⑤5, acCoverage 5, caseCompleteness 4). nextAction: `continue-to-qa-wiki-logger`.

---

## Loop 2 (18/12) — re-review rút gọn: 6 case mới theo quyết định Hồng 18/12 + đổi số nhóm B

> **Lưu ý đánh số:** mọi ID nhóm B ở phần loop 0 và loop 1 phía trên (vd [XTFL_281], [XTFL_282], [XTFL_284], [XTFL_276], [XTFL_289], [XTFL_268]…) là **số cũ (trước 18/12)**; từ loop 2 nhóm B cũ `[XTFL_265]–[XTFL_309]` đổi thành `[XTFL_270]–[XTFL_314]` (+5); **từ 21/12 (v1.0.1) nhóm B dịch thêm +8** — `[XTFL_270]–[XTFL_315]` (số loop 2) thành `[XTFL_278]–[XTFL_323]` — nên tổng so với số loop 0–1 là **+13** (vd [XTFL_276] → [XTFL_289], [XTFL_289] → [XTFL_302]); case B mới v1.0.1 `[XTFL_324]`–`[XTFL_328]`, case A mới `[XTFL_270]`–`[XTFL_277]`. Phần loop 2 bên dưới đã được **đổi sang số 21/12** (chỉ ID nhóm B; các con số tổng lúc 18/12 — 315 hàng, A 269 / B 46, Chờ 22 — giữ nguyên làm số liệu loop 2; số sau v1.0.1 ở mục Loop 3). Bảng đối chiếu: `wiki/qa/test-cases/_parts-NR-XEM-TRUOC-FILE/ID-MAP.md` mục "Bảng đổi số nhóm B" (+5) và "21/12 v1.0.1: nhóm B +8". Case mới của loop 2: A `[XTFL_265]`–`[XTFL_269]` (mục A.8, `NR-XEM-TRUOC-FILE.md:390`), B `[XTFL_323]` (cũ `[XTFL_315]`; mục B.8, `:515`). Số dòng `file:dòng` của file case trong loop 0–2 là của bản 18/12 (file đã dịch dòng sau 21/12) — tra theo ID case.

- Phạm vi: 6 case mới (đọc nguyên văn từng ô, đối chiếu `ZXT`), kiểm tính toàn vẹn tham chiếu sau đổi số, Thống kê / ma trận / Chờ ↔ KHÔNG tính phủ bằng script (parse lại 315 hàng — số lúc 18/12). Không sửa case / TP / intake, không git.
- Kết quả: **gate pass, total 94.00** (không đổi so với loop 1). 0 must-fix; 1 should-fix thấp (ma trận AC-02); 2 nit.

### 1. Score loop 2

```yaml
score:
  antiHallucination: {faithfulness: 5, attribution: 5, contradiction: 5, subtotal: 15}
  quality: {acCoverage: 5, caseCompleteness: 4, defectQuality: n/a, automationStability: n/a}
  total: 94.00
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

### 2. Chấm 6 case mới

| Case | Dòng | Nhóm | Đối chiếu nguồn | Kết quả |
| --- | --- | --- | --- | --- |
| [XTFL_265] .gif + .heic | `:396` | A (Negative) | `ZXT:38` OOS ("Không hỗ trợ xem trước file ảnh định dạng `.gif`, `.webp`, `.heic`…"); `ZXT:171` T62-1 (đuôi không có trong Bảng → tải theo logic tải hiện tại + TOAST-01, Trình xem không mở); `ZXT:80` UI51-1 (file không đủ điều kiện: hover không tooltip); `ZXT:244` TOAST-01 chữ nguyên văn | Đạt. Trace BR-06 · T62-1 · OOS-NEG thật. Expected theo bước (2, 3, 4, 5, 6, 7 đều có trong Steps). Có Evidence, dữ liệu dự phòng "app Zalo tự chuyển thành tin ảnh → NA". Không trùng [007] (.pptx), [008] (.webp), [010] (.zip) |
| [XTFL_266] .txt + .rar | `:397` | A (Negative) | `ZXT:39` ("Không hỗ trợ xem trước file `.ppt`, `.pptx`, `.txt`, `.zip`, `.rar`, video, audio…"), `ZXT:171`, `ZXT:80`, `ZXT:244` | Đạt. Note nêu lý do tách khỏi [007]/[010]; không trùng case nào (grep `.txt/.rar` toàn file: chỉ A.8 + ghi chú) |
| [XTFL_267] .mp4 + .mp3 | `:398` | A (Negative) | `ZXT:39` ("video, audio và các đuôi file khác không có trong Bảng điều kiện xem trước"), `ZXT:171`, `ZXT:80`, `ZXT:244` | Đạt. Cùng khuôn [265]/[266]; dữ liệu NA nếu app chuyển thành tin video / âm thanh |
| [XTFL_268] FX34.xlsx (PDF đổi đuôi .xlsx) | `:400` | A (Negative) — vế BR-33 "đổi đuôi" không có AC riêng → nhóm A theo quy ước | `ZXT:228` BR-33 (đổi đuôi → thông báo lỗi bộ xem Microsoft, không toast, Tải xuống + Đóng dùng được); `ZXT:201` BR-06 (xác định điều kiện theo đuôi / dung lượng / trạng thái, không mở bộ xem để thử); `ZXT:156` note lỗi bộ xem; `ZXT:244` TOAST-01 | Đạt. Trace BR-33 · BR-06 · T61-2 · GA-03 (GA-03 đã duyệt, ghi ở Trace; Note nêu "không assert chữ / vị trí thông báo lỗi Microsoft"). Thực thi `Blocked-môi trường (Q-03)` — không phải Chờ (đúng TP §3.1). Expected 1 (tooltip do đủ điều kiện), 3 (lỗi bộ xem, không toast), 4 (TOAST-01 khi tải; Trình xem vẫn mở), 5 (đóng) khớp nguồn. Không trùng [146] (Word FX22) |
| [XTFL_269] FX33.pdf link nội bộ | `:402` | A (Edge) | `ZXT:115` UI54-1 ("Link có sẵn trong file PDF: click để mở link tại tab mới của trình duyệt. Trình xem file giữ nguyên trang, mức zoom đang xem" — không tách link web / link nội bộ); `ZXT:256` AC-02[3] (F1.pdf: trang 1, mức 1, "Trang 1 / {Tổng}", icon Thu nhỏ / Kính lúp / Phóng to) | Đạt. Bước 1 khẳng định theo AC-02[3] đúng chữ; bước 3–5 `Chờ Q-35` (ghi nhận tab mới hay chuyển trang, không kết luận Pass/Fail); Note `❓ Cần chốt: Q-35` + `KHÔNG tính phủ (vế link nội bộ của UI54-1)`; link web đã khẳng định ở [208]. Bước 2 "Phóng to 2 lần → mức 1,5" đúng thang 8 mức. Không trùng [208] |
| [XTFL_323] (cũ [XTFL_315]) FX35.png (JPEG đổi đuôi .png) | `:520` | B (Edge case, "Loại: QA bổ sung, exploratory") | `ZXT:229` BR-34 (không đọc được ảnh đổi đuôi → trạng thái lỗi 5.6); `ZXT:136` note 5.6 | Đạt. Expected toàn bộ `ĐO & GHI`, không khẳng định như requirement; Trace "(liên quan)"; Note nêu "Lý do thêm" (BR-34 không nêu trường hợp ảnh vẫn đọc được) và chỉ [247] / [002] / [213] cho phần đã khẳng định. Không trùng [247] (FX24.jpg không đọc được) |

Chung: 0 payload; GA-14 không xuất hiện ở case mới; không `Chờ` ở 5 case còn lại (chỉ [269]); Round 1/2/3 `Todo`, Error Code trống, Expected theo bước = Steps (0 lệch).

### 3. Đổi số nhóm B — kiểm toàn vẹn

- Script (lúc 18/12): 315 hàng, đủ 15 ô, A 269 (`[XTFL_001]`–`[XTFL_269]`) / B 46 (số lúc đó `[XTFL_270]`–`[XTFL_315]`, **nay `[XTFL_278]`–`[XTFL_323]`** sau +8 của 21/12), ID liên tục không trùng; mục B.1…B.7 + B.8 tiêu đề dải số khớp (số 21/12: B.1 278–280, B.2 281–284, B.3 285–290, B.4 291–297, B.5 298–302, B.6 303–309, B.7 310–322, B.8 323; số 18/12: B.1 270–272, B.2 273–276, B.3 277–282, B.4 283–289, B.5 290–294, B.6 295–301, B.7 302–314, B.8 315) và đúng +5 so với dải B cũ của loop 0–1 (+13 tính cả v1.0.1). Sau v1.0.1 file có thêm mục A.9 `[XTFL_270]`–`[XTFL_277]` và B.9 `[XTFL_324]`–`[XTFL_328]`: A 277 / B 51 / 328 hàng (kiểm ở Loop 3).
- Mọi `[XTFL_nnn]` được nhắc trong file đều tồn tại (0 tham chiếu hỏng).
- Đối chiếu nội dung các tham chiếu từ case sang B (ID đã đổi sang số 21/12; số 18/12 lần lượt [273], [281], [290], [299], [303]→[278], hard gate B [283]–[287] [294] [281] / cross-service [289], tên gợi nhớ dài [279]): [057]→[281] (đo độ lệch 15 giây) ✓; [127]→[289] (request mạng, Chờ) ✓; [212]→[298] (Ctrl + cuộn ngoài vùng nội dung) ✓; [217]→[307] (FX29 pixel lớn) ✓; [311]→[286] (focus bàn phím) ✓. Bảng Q (Q-03, Q-04, Q-12 / GA-08, Q-15 / GA-11, Q-17…, Q-35…), Thống kê hard gate (B bổ trợ [291]–[295], [302], [289]; cross-service B [297]) và mục dữ liệu chưa có ở TP (tên gợi nhớ dài → [287]) đều trỏ đúng case theo Purpose.
- Ma trận BR / AC / mã gán khớp Trace theo script: mọi mã có danh sách case nhóm A bằng đúng tập case có mã đó ở Trace, **trừ AC-02** (SF-8). Ma trận chỉ liệt kê nhóm A, B không có trong ma trận như trước.

### 4. Thống kê và Chờ ↔ KHÔNG tính phủ (số liệu lúc 18/12 — sau v1.0.1: 328 case, A 277 / B 51, Chờ 27; xem Loop 3 mục 2)

| Hạng mục | Khai (`:551-572`) | Đếm lại | Khớp |
| --- | --- | --- | --- |
| Tổng | A 269 / B 46 | A 269 / B 46 | ✓ |
| A: Positive / Negative / Edge / UI / Security | 98 / 57 / 90 / 10 / 14 | 98 / 57 / 90 / 10 / 14 | ✓ |
| B: Negative / Edge / UI / Security / Perf | 1 / 22 / 11 / 7 / 5 | 1 / 22 / 11 / 7 / 5 | ✓ |
| Chờ | 22 (A 20 · B 2); theo Q: Q-01:1 · Q-05:3 · Q-06:2 · Q-11:2 · Q-20:4 · Q-22:2 · Q-23:1 · Q-26:1 · Q-35:1 · Q-36:1 · Q-37:4 | giống hệt | ✓ |
| Case có GA ở Trace (A) | 69 | 69 (A) / 77 (cả B) | ✓ |
| Blocked Q-03 / Q-19 | 67 (61 A · 6 B) / 47 | 67 (61 A · 6 B) / 47 | ✓ |
| Chờ ↔ KHÔNG tính phủ | — | 22/22 Chờ có Note "KHÔNG tính phủ"; 0 Note thừa | ✓ |
| AC / BR phủ | 48/48, 39/39 | mọi AC, BR có ≥ 1 case A khẳng định (BR-27 chỉ phủ một phần, đã khai) | ✓ |

### 5. Finding loop 2

**Must-fix: 0.**

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-8 | low | Ma trận AC-02 (`NR-XEM-TRUOC-FILE.md:624`) | [XTFL_269] Trace AC-02[3] (bước 1 khẳng định theo AC-02[3], các bước sau Chờ Q-35) nhưng hàng AC-02 chỉ liệt kê [128][129][136][168][213][262] — thiếu [269]; các hàng UI54-1 (`:705`), BR / Q-35 / Thống kê thì đã có | Thêm "Có vế Chờ: [XTFL_269] (bước 1 khẳng định AC-02[3]; vế link nội bộ Chờ Q-35)" vào hàng AC-02. Không đổi trạng thái "Đã phủ" (AC-02[3] còn [168] và [262]) |
| N-13 (nit) | — | [XTFL_269] Note, trích `ZXT:115` | Trong ngoặc kép bỏ cụm "của trình duyệt" ("click để mở link tại tab mới. Trình xem…"; nguồn: "…tại tab mới của trình duyệt. Trình xem…") | Thêm "của trình duyệt" cho đúng nguyên văn |
| N-14 (nit) | — | ID-MAP `:7`, lịch sử gộp (`:798`) | Mô tả "309 case, B 265–309" là số lúc gộp; dòng đầu ID-MAP đã giải thích đổi số nên không gây hiểu sai | Không cần sửa |

Các ghi chú loop 0 / loop 1 còn lại (N-1…N-12, TP lệch đã biết) giữ nguyên. Hard gate `cross-service-e2e` / `security-test` vẫn `Blocked` khi thực thi nếu Q-03 / Q-19 chưa xử lý (sign-off có điều kiện của Hồng); [268] thêm 1 case phụ thuộc Q-03.

Kết luận loop 2: gate **pass** (total 94.00, ①5 ②5 ⑤5, acCoverage 5, caseCompleteness 4). nextAction: `continue-to-qa-wiki-logger`; SF-8 sửa 1 ô khi tiện (qa-wiki-logger / writer), không chặn.

---

## Loop 3 — delta v1.0.1 (21/12/2026)

> **Lưu ý đánh số:** mọi ID nhóm B trong phần loop 2 ở trên đã đổi sang **số 21/12** (+8 so với loop 2; +13 so với loop 0–1). Từ đây dùng số 21/12: A `[XTFL_001]`–`[XTFL_277]` (A.9 mới `[XTFL_270]`–`[XTFL_277]`), B `[XTFL_278]`–`[XTFL_328]` (B.9 mới `[XTFL_324]`–`[XTFL_328]`).

- Phạm vi: chỉ phần delta — 13 case mới (A `[XTFL_270]`–`[XTFL_277]`, B `[XTFL_324]`–`[XTFL_328]`), 7 case cũ sửa (`[XTFL_240]`, `[XTFL_241]`, `[XTFL_242]`, `[XTFL_299]`, `[XTFL_309]`, `[XTFL_314]`, `[XTFL_318]`), đổi số nhóm B +8, ma trận BR-32 / AC-36 / AC-49, Q-40…Q-44, nhất quán TP ↔ case ↔ INTAKE. Nguồn: `tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại v1.0.1.md` (`ZXT1:`; BR-32 `:227`, AC-49 `:303`, Change Log `:311`). Chuẩn chấm: `wiki/SCORING.md` (kể cả mục "acCoverage (QA)"), brief `OUTLINE-2112/_brief-orchestrator.md` §5 (ĐÃ CHỐT: shift-left, GA-15…GA-19 duyệt, GA-14 chưa, ID +8) và `OUTLINE-1712/_brief-orchestrator.md` §4, §8.
- Mode: design · shift-left · lane high-risk · loopIteration 3 (re-review rút gọn delta) · reviewer: qa-reviewer · 2026-12-21 · read-only (không sửa case / TP / intake; chỉ sửa tham chiếu ID trong file REVIEW này theo TP V7).
- Kết quả: **gate pass, total 94.00** (không đổi so với loop 2). 0 must-fix; 2 should-fix thấp (SF-9, SF-10); 3 nit mới (N-15, N-16, N-17). 3 điểm lệch writer tự khai so với TP đều **hợp lý** (mục 3).

### 1. Score loop 3

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 13 case mới + 7 case sửa: Trace là mã thật (BR-32 bản mới, AC-36, AC-49, BR-28/29/30/31, UI54-3, UI56…) hoặc GA-15…GA-19 (Hồng duyệt 21/12); 0 no-such-ac, 0 out-of-spec ở nhóm A (AC-49 nêu cả PDF / ảnh / Excel / Word → [273][274] đúng chữ); GA-14 không xuất hiện ở bất kỳ ô nào
    attribution: 5      # ② 328/328 case có Evidence; 12/12 trích `ZXT1:<dòng>` ở các ô delta khớp nguyên văn (script, bỏ định dạng gạch / nghiêng); mọi finding dưới đây có file:line
    contradiction: 5    # ⑤ [270]/[271]/[273]/[274] Chờ Q-41 vế kích thước [1][3] nhất quán với [299] (chỉ đối chiếu r, không khẳng định); [242] bước 4 Chờ Q-40 không mâu thuẫn [240]/[241]/[309]/[318]; không case nào còn khẳng định "đổi kích thước cửa sổ giữ mức zoom" theo BR-32 cũ
    subtotal: 15
  quality:
    acCoverage: 5       # headline = đếm nghiêm = 49/49 AC (100%); 0 AC bị loại khỏi mẫu số (xem mục 2)
    caseCompleteness: 4 # AC-49: Happy [270]–[274] [277], Edge [275] [276] (+ B [324]–[327]), Negative chỉ ở B [327] [328] — AC dạng đổi trạng thái, không có đường lỗi riêng ở A (giống các AC trạng thái khác ở loop 0)
    defectQuality: n/a
    automationStability: n/a
  total: 94.00          # 40*(15/15) + 60*(4.5/5) = 40 + 54
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

Ghi chú gate: không critical / high; không finding thiếu evidence; ⑤ = 5; total 94.00 ≥ 85.

**acCoverage — hai số (SCORING mục "acCoverage (QA)"):** headline **49/49 = 100%**, đếm nghiêm **49/49 = 100%** → cùng 5, cùng phía ngưỡng gate. **AC bị loại khỏi mẫu số: không có.** AC-49 có 4 case A không Chờ ([272], [275], [276], [277]); AC-36 có [240], [241] (không Chờ); AC-27, AC-33, AC-49 ghi "phủ một phần" đúng (vế Chờ Q-11 / Q-37 / Q-41). BR: 39/39, BR-32 "phủ một phần" (Q-41), BR-27 giữ nguyên tình trạng loop 1 (N-11).

### 2. Kiểm máy / đối chiếu

Script đọc lại bảng 328 hàng + so với bản `HEAD` (315 case, 18/12) sau khi áp +8 cho ID nhóm B:

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 328 hàng `[XTFL_001]`…`[XTFL_328]` liên tục, mỗi hàng đủ 15 ô; Round 1/2/3 = `Todo` 328/328; Error Code, Date, Tester trống; A 277 / B 51; tiêu đề mục A.9 (270–277), B.1…B.9 (278–328) khớp ID thực |
| So với bản 18/12 | 308/315 hàng cũ **giống hệt** sau +8 (0 ID nhóm B còn số cũ trong ô case); 7 hàng khác = đúng 7 case TP V5: [240][241] (Trace + Note), [242] (Purpose, Trace, Expected, Note), [299] (Purpose, Trace, Steps, Data, Expected, Note), [309][314] (Trace + Note), [318] (Trace, Steps, Expected, Note) |
| Ngoài bảng case | Diff với bản 18/12 (sau +8) chỉ ra đúng các thay đổi khai ở Lịch sử: ghi chú đầu, bảng nguồn / căn cứ / trục Trace, Round, nhãn nhóm "AC-36 — …", mục A.9 / B.9, Q-33 thu hẹp + Q-40…Q-44, Thống kê, ma trận BR-29 / 30 / 31 / 32, AC-36, AC-49 mới, Quy ước #13 (`ZXT1:`) và #14 (thu phóng trang), Ảnh hưởng chéo (TXAN), Lịch sử |
| ID-MAP +8 | Bảng "Đổi số nhóm B (cũ 18/12 → mới 21/12)": 46/46 cặp đều +8, phủ `[XTFL_270]`…`[XTFL_315]` không sót, không trùng; mục "Case mới (13)" khớp Trace thực tế của 13 case |
| Tham chiếu | Mọi `[XTFL_nnn]` trong file case đều tồn tại (0 hỏng). Các tham chiếu chéo A → B kiểm nội dung: [057]→[281], [127]→[289], [212]→[298], [217]→[307], [311]→[286] đều có mặt ở ô Note / Expected và trỏ đúng Purpose. Mọi ID trong Q-24, Q-25, Q-26, Q-12, Q-15, Q-17, Q-20 khớp +8 |
| Expected theo bước | 328/328: số bước ở Expected đều có trong Steps (0 lệch, kể cả [299], [318] thêm bước 5); 0 "ĐO & GHI" ở Expected nhóm A; 51/51 nhóm B có ĐO & GHI; 51/51 B có `Ưu tiên` + "Loại: QA bổ sung"; 328/328 có `Evidence:` |
| GA | 0 case nhắc `GA-nn` ở Pre / Steps / Data / Expected / Note mà Trace thiếu; GA-14 0 chỗ ở bất kỳ ô nào; GA-15 ×3, GA-16 ×2, GA-17 ×11, GA-18 ×5, GA-19 ×2 (Trace) khớp bảng Q |
| Chờ ↔ KHÔNG tính phủ | 27 case `Chờ Q-nn` ở Expected (A 25 + B 2) = 27 case có Note "KHÔNG tính phủ"; 0 thiếu, 0 thừa. Theo Q: Q-01:1 · Q-05:3 · Q-06:2 · Q-11:2 · Q-20:4 · Q-22:2 · Q-23:1 · Q-26:1 · Q-35:1 · Q-36:1 · Q-37:4 · Q-40:1 · Q-41:4 = 27 — khớp Thống kê. Q-41 chặn 4 / 13 case delta, không chặn toàn cục → không Chờ hàng loạt (đúng brief §4 và GA-18) |
| Thống kê | Đếm lại: A Positive 104 / Negative 57 / Edge 92 / UI 10 / Security 14; B Negative 3 / Edge 25 / UI 11 / Security 7 / Performance 5; GA ở Trace (A) 80; `Blocked (Q-03)` ở Note 69 (63 A · 6 B); Q-19 47 — khớp `Thống kê` |
| Ma trận | Hàng BR / AC (kể cả BR-29/30/31/32, AC-36, AC-49) = tập case nhóm A có mã đó ở Trace (script; chỉ khác ở chỗ hàng có chú thích bằng chữ như BR-29 → [222][223][227] theo Trace AC-33 / T63 từ loop 1). 48/48 → 49/49 AC, 39/39 BR có ≥ 1 case A không Chờ |
| Trích nguồn | 12/12 trích `ZXT1:<dòng>` ở các ô delta khớp dòng + nguyên văn (BR-28 `:223`, BR-29 `:224`, BR-30 `:225`, BR-31 `:226`, BR-32 `:227`, AC-36 `:290`, AC-49 `:303`, Change Log `:311`, Note `:103`, `:111`, `:117`, `:136`, `:215`, `:229`). Sai khác duy nhất: Nguồn [273] [274] viết "PDF, ảnh dạng file…" một khoảng trắng, nguồn có hai (không đáng kể) |
| Payload | 0 payload |
| Ảnh hưởng chéo | 5 dòng `CRNR-TRINH-XEM-ANH.md` (:75 [TXAN_45], :158 [TXAN_119], :200 [TXAN_197], :221 [TXAN_159], :227 [TXAN_165]) kiểm tồn tại đúng dòng và nội dung (zoom trang 125% / 150%, đổi cỡ cửa sổ) — chỉ báo, không sửa case TXAN |

### 3. Đánh giá 3 điểm lệch writer tự khai so với TP

| Lệch | Nhận xét | Kết luận |
| --- | --- | --- |
| [XTFL_242] Trace thêm `BR-29` (TP V5: `AC-36[2] · GA-15`) | Bước 5 (`W'' = W1`, mức 1 tính lại theo vùng mới, "kích thước lớn nhất") dựa BR-29 `ZXT1:224` — Nguồn đã trích BR-29. Quy tắc Trace (mã nào đỡ Expected phải có ở Trace) → thêm BR-29 là đúng; [241] cùng nguồn đã có BR-29. Ma trận BR-29 đã liệt kê [242] ở "Có vế Chờ" | **Hợp lý** — TP V5 nên cập nhật theo |
| [XTFL_299] vế kích thước PDF chỉ **đối chiếu** r (không khẳng định) | TP V5 bảo khẳng định r ≈ 1,50 / 0,80, nhưng chính TP V4 đã để [270] (PDF) `Chờ Q-41(a)`. Nếu [299] khẳng định r thì cùng một vế (PDF phóng theo tỷ lệ hay mức 1 tính lại → r ≈ 1,00) bị đối xử ngược nhau giữa [270] và [299] — đúng loại lỗi ⑤ của MF-1 loop 0 (Q-37). Phần khẳng định còn lại ở [299] (Trình xem không đóng, icon enable, chỉ báo thu phóng) không phụ thuộc Q-41 | **Hợp lý, đúng hơn TP** — TP V5 nên sửa; xem N-15 |
| [XTFL_274] không chuyển sang sheet S2 (TP V4: "ô B5 đã chọn, sheet S2 đang xem") | Không Expected nào của [274] dựa sheet; ô chọn / sheet có giữ hay không là vế ghi nhận của GA-19 / Q-44 (không assert). Thêm bước chuyển S2 chỉ làm dài case và thêm điều kiện dữ liệu (sheet S2) mà không có gì để khẳng định. Note [274] đã ghi "ô chọn / sheet có giữ: không assert (Q-44)" | **Hợp lý**; hệ quả: vế Excel của Q-44 chưa có case nào ghi nhận — N-16 |

### 4. Chấm từng nhóm case delta

| Nhóm | Dòng | Kết quả |
| --- | --- | --- |
| [XTFL_270] PDF F1.pdf | `:412` | Đạt. Bước 1 / 3 / 5 / 7 / 8 khớp Expected; [1][3] `Chờ Q-41` ghi r để so, [2][4] khẳng định (W lần 2 = W lần 1, Kính lúp không đổi W) — đúng GA-18. Chrome: 100 → "+" ×3 → 150, "−" ×3 → 100, "−" ×2 → 80, "+" ×2 → 100 khớp bậc 110 / 125 / 150, 90 / 80. SF-10 (thiếu BR-28 ở Trace) |
| [XTFL_271] ảnh lớn F7.png | `:413` | Đạt. Cùng khuôn, Chờ Q-41 vế [1][3] (BR-29 "trọn vùng, lớn nhất" va "tỷ lệ"); Trace có BR-29 |
| [XTFL_272] ảnh nhỏ F24.png | `:414` | Đạt, là case khẳng định đỡ AC-49[1]–[4] nhánh ảnh: 320 → 480 ± 14,4 → 320 ± 9,6 → 256 ± 7,7 px (dung sai max(3%, 3 px) = GA-17); ảnh nhỏ hơn vùng ở cả 3 mốc nên mức 1 = kích thước gốc (BR-29 `ZXT1:224`), độc lập Q-41(a). Không độn: tách khỏi [271] có lý do ghi ở Note |
| [XTFL_273] Word, [XTFL_274] Excel | `:415`, `:416` | Đạt. AC-49 nêu cả Word / Excel (`ZXT1:303`, `ZXT1:311`) → nhóm A đúng; chỉ đo khung nội dung tổng thể (GA-03, GA-16); [1][3] `Chờ Q-41(c)`; `Blocked (Q-03)` ghi ở Note, không lẫn với Chờ; Q-03 đã tính vào Thống kê (SF-9 ở bảng Q) |
| [XTFL_275] mức 2 / 3, [XTFL_276] mức biên | `:418`, `:419` | Đạt. Chỉ so tỷ lệ hai mức liên tiếp tại cùng mốc thu phóng + icon + kích thước khi về 100% (TP V3.5) — không phụ thuộc Q-41; số lần bấm đúng (mức 2 = 3 lần Phóng to, mức 3 = 4 lần, mức 0,5 = 2 lần Thu nhỏ, mức 4 = 5 lần Phóng to; 3 → 4 = ×4/3); BR-30 / BR-31 trích đúng `ZXT1:225-226` |
| [XTFL_277] Firefox | `:421` | Đạt. Ctrl + "+" ×4 (110 → 120 → 133 → 150), "−" ×2 (90 → 80) đúng bậc Firefox; Note dự phòng khi phím bị chặn (Q-43c) không kết luận Fail vì phím. SF-10 (Trace thiếu BR-29) |
| [XTFL_324]–[XTFL_328] (B.9) | `:529`–`:533` | Đạt. Toàn bộ Expected là ĐO & GHI (không khẳng định như requirement), mỗi case có "Lý do thêm" + `Ưu tiên` + "Loại: QA bổ sung"; hậu điều kiện đưa thu phóng về 100%; [327] chỉ biên 25% / 500% (GA-17 không assert); [328] giữ lấy file < 15 giây để không rơi vào TOAST-02 (BR-11). Trace ghi `(liên quan)` đúng quy ước B |
| [XTFL_240] [XTFL_241] | `:350`, `:351` | Đạt. Trace `AC-36[1] · GA-15` / `AC-36[2] · BR-29 · GA-15`; Nguồn đổi sang `ZXT1:290` (+ `ZXT1:224`), bỏ trích câu BR-32 đã gạch; Expected giữ nguyên (đúng GA-15 ĐÃ CHỐT) |
| [XTFL_242] | `:352` | Đạt. Bước 4 (vế "ảnh giữ mức 2 khi đổi cửa sổ" chỉ có ở câu BR-32 đã gạch) → `Chờ Q-40`, ghi W', W1', tỷ lệ, không Pass / Fail; bước 3, 5 khẳng định theo AC-36[2] + BR-29; Note `❓ Cần chốt: Q-40` + `KHÔNG tính phủ`; Purpose cập nhật |
| [XTFL_299] | `:476` | Đạt có nit (N-15). Steps đổi đúng Ctrl + "+" ×3 / "0" / "−" ×2; pinch giữ ĐO & GHI; Note Q-33 thu hẹp + Q-43(c) |
| [XTFL_309], [XTFL_314], [XTFL_318] | `:492`, `:503`, `:508` | Đạt. [309] Trace → `AC-36 (liên quan)`, Nguồn `ZXT1:290`, Note nêu BR-32 cũ đã gạch + trỏ [326]; [314] thêm `AC-49 (liên quan)` + Q-41(d); [318] thêm bước 5 "đổi thu phóng trang" (Expected 5 ĐO & GHI, đánh số lại bước 6), Trace thêm `BR-32 (mới) · AC-49 (liên quan)` |

### 5. Finding loop 3

**Must-fix: 0.**

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-9 | low | `NR-XEM-TRUOC-FILE.md:545` (hàng Q-03 bảng "Câu hỏi cần chốt") | Liệt kê 67 case, thiếu [XTFL_273], [XTFL_274] — hai case này ghi `Blocked (Q-03)` ở Note (`:415`, `:416`) và Thống kê `:605` đã khai 69 (63 A · 6 B) | Thêm [XTFL_273], [XTFL_274] vào ô "Nhắc ở Note / Expected" của Q-03 (như [XTFL_268]) |
| SF-10 | low | [XTFL_270] `:412`; [XTFL_277] `:421` | Trace thiếu mã mà Nguồn / Expected dựa vào: [270] Note dẫn `ZXT1:223` BR-28 (lý do `Chờ Q-41`: mức 1 PDF "trọn vùng, lớn nhất") nhưng Trace không có BR-28; [277] Nguồn dẫn `ZXT1:224` BR-29 ("kích thước gốc" của ảnh nhỏ) nhưng Trace không có BR-29 (trong khi [272] cùng dữ liệu có). Hệ quả: ma trận BR-28 / BR-29 không liệt kê hai case này | Thêm `BR-28` vào Trace [270] (+ ma trận BR-28 "Có vế Chờ: … [XTFL_270]") và `BR-29` vào Trace [277] (+ ma trận BR-29 "Khẳng định: … [XTFL_277]") |
| N-15 (nit) | — | [XTFL_299] `:476` Expected 3, 5 (nhóm B) | Expected rẽ nhánh "Nếu phím đổi thu phóng Chrome: chỉ báo 150%; Trình xem không đóng; icon Thu nhỏ / Phóng to enable (AC-49[4])…" — vế mà [270] / [275] đã khẳng định ở nhóm A, nằm trong case nhóm B (quy tắc: B không khẳng định như requirement, SF-3 loop 0). Do TP V5 chỉ định ("khẳng định theo AC-49 + GA-17, giữ nhóm B") nên không tính lỗi writer | Planner: chỉnh TP V5 cho [299] — bước phím chỉ ĐO & GHI (chỉ báo thu phóng, Trình xem còn mở, icon, r) hoặc chuyển vế phím sang nhóm A và để pinch ở B. Không chặn |
| N-16 (nit) | — | [XTFL_274] `:416` Note; B.9 | Q-44 hỏi cả vế Excel ("ô đang chọn / sheet có giữ không") nhưng không case nào ghi nhận: [274] không chuyển S2 và không ghi B5, [326] chỉ PDF / ảnh | Thêm 1 dòng Note ở [274] "ghi nhận B5 còn chọn / sheet S1 giữ không — không Pass / Fail" hoặc thêm bước ĐO & GHI cho Excel vào [326] |
| N-17 (nit, planner) | — | `INTAKE-NR-XEM-TRUOC-FILE.md:466` (hàng Q-40, cột case) | Còn "[XTFL_240], [241], [242], [301], [310]" — [301] / [310] là số cũ (18/12), nay là case khác ([XTFL_301] = ô số trang / Q-32; đúng phải [XTFL_309], [XTFL_318] như `:478` và Q-40 ở file case). TP V7 ghi "INTAKE đã sửa" nên chỉ sót chỗ này | Planner sửa `:466` → `[XTFL_309], [XTFL_318]` |

Việc cho planner (cập nhật TP, không chặn): TP V4/V5 theo 3 điểm lệch ở mục 3 ([242] Trace + BR-29; [299] chỉ đối chiếu r; [274] không S2) và N-15, N-17; TP mục V7 hàng REVIEW có thể ghi "đã xử lý 21/12". Hard gate `cross-service-e2e` / `security-test` không đổi (vẫn `Blocked` khi Q-03 / Q-19 chưa xử lý; [273], [274] thêm 2 case phụ thuộc Q-03).

### 6. Kết luận loop 3

Delta v1.0.1 sạch: 13 case mới bám đúng chữ AC-49 / BR-32 mới, vế phụ thuộc Q-41 để `Chờ` nhất quán giữa A và B (kể cả [299]), có case khẳng định không phụ thuộc Q ([272] [275] [276] [277]) nên AC-49 phủ thật; 7 case cũ sửa đúng TP V5 và không còn khẳng định hành vi của câu BR-32 đã gạch; đổi số nhóm B +8 nhất quán 308/315 hàng giống hệt, ID-MAP 46/46, 0 tham chiếu hỏng. Gate **pass** (total 94.00, ①5 ②5 ⑤5, acCoverage 5 [headline = nghiêm], caseCompleteness 4). nextAction: `continue-to-qa-wiki-logger`; SF-9 / SF-10 vá khi tiện (writer: 1 ô bảng Q, 2 ô Trace, 2 dòng ma trận), N-15 / N-17 thuộc planner.
