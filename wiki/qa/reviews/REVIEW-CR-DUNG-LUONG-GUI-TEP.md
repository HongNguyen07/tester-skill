# REVIEW-CR-DUNG-LUONG-GUI-TEP (DLGT) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-CR-DUNG-LUONG-GUI-TEP.md` + `wiki/qa/test-cases/CR-DUNG-LUONG-GUI-TEP.md` (45 case = A 36 / B 9, mã DLGT) + `wiki/qa/intake/INTAKE-CR-DUNG-LUONG-GUI-TEP.md`. Nguồn: `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tăng giới hạn dung lượng tại popup Gửi tập tin.md` (80 dòng, tiền tố `ZDL:`).
- Mode: design · shift-left · loopIteration 0 · reviewer: qa-reviewer · 2026-12-17 · read-only (không sửa case / plan / intake). Chuẩn chấm: brief `OUTLINE-1712/_brief-orchestrator.md` §4 + §7, `wiki/SCORING.md`.
- Kết quả: **gate pass, total 91**; 0 critical / high; 2 must-fix medium (sửa cơ học); 5 should-fix; 3 nit.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① mọi Trace BR là mã gốc có thật (CR-01, BR-01..03, AC-01..04, UF-01 b1-b3/2a-2c); 0 no-such-ac, 0 out-of-spec ở nhóm A
    attribution: 4      # ② trích ZDL đúng dòng; trừ vì GA-01 chi phối Expected ở 23 case nhưng không có trong Trace (MF-2)
    contradiction: 5    # ⑤ 0 Expected trái spec; phần mơ hồ (Q-02/Q-03) đều Chờ + KHÔNG tính phủ; không khẳng định phần chữ message vượt tổng
    subtotal: 14
  quality:
    acCoverage: 5       # 4/4 AC, 10/10 kịch bản con có >=1 case nhóm A không Chờ (AC-02[3] vế "đồng thời" chỉ Chờ Q-02 nhưng vế chính có 006/007)
    caseCompleteness: 4 # mỗi AC đủ Happy/Edge/Error x 2 kênh; thiếu Error cho UF-01 b3 nhánh gửi thất bại ở nhóm A (MF-1)
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 91             # 40*(14/15) + 60*(4.5/5) = 37.3 + 54.0
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # nên áp MF-1, MF-2 (vá cơ học bằng writer) trước khi commit; không cần re-review đầy đủ
```

Ghi chú gate: không có critical/high; ⑤ = 5; ② không có finding thiếu evidence (design); total >= 85 → pass theo SCORING. MF-1/MF-2 là medium (severity guide: "must-fix, đề xuất cụ thể") — không kích hoạt loop-back nhưng vi phạm quy ước brief §4 / quyết định Hồng nên nêu rõ.

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 45 hàng `[DLGT_nnn]` (001-045 liên tục, không trùng), đủ 15 cột; bảng Round 1/2/3 = 45 khớp; Error Code trống 45/45; Expected chỉ đánh số bước có trong Steps (0 lệch) |
| Thống kê (`CR-DUNG-LUONG-GUI-TEP.md:101-106`) | Khớp thực đếm: A 36 / B 9; A Positive 10 / Negative 15 / Edge 10 / UI 1; B Positive 1 / Negative 2 / Edge 4 / Security 1 / Performance 1; Chờ 6 (DLGT_021-026) |
| Trace → nguồn | Mọi mã Trace tồn tại trong `ZDL:41, 51-57, 63-65, 71-74`; nhánh `[1][2][3]`, `b2[4]`, `2a/2b/2c` đúng cấu trúc `ZDL:52, 55-57, 65, 72-74` |
| Trích `ZDL:<dòng>` | 49 trích có ngoặc kép: 45 khớp nguyên văn; 4 lệch lành tính (dấu chấm / `\[3\]` / ngắt ô bảng): [DLGT_002] `ZDL:41`, [021] `ZDL:65`, [022] `ZDL:65`, [027] `ZDL:57`; số dòng đều đúng |
| Số học byte (GA-01) | Mọi tổng ghi ở Data đúng (vd 26.214.399 + 5.242.880 = 31.457.279; 26.214.400 + 5.242.881 = 31.457.281; 6 x 5.242.880 + 5.242.881 = 36.700.161; 31.457.280 + 1.048.576 = 32.505.856) |
| Chuỗi UI | Mô tả mới ([DLGT_001]) khớp `ZDL:41`/`:71`; message vượt tệp khớp `ZDL:65` (`Tệp: "{Tên tệp}" vượt quá kích thước tối đa là 25 MB`); message vượt tổng KHÔNG bịa chữ (GA-02: chỉ nêu "30 MB" + vị trí) |
| Chờ Q | 6/6 case Chờ (021-026) có `❓ Cần chốt` + Note "KHÔNG tính phủ"; phần khẳng định được (không vào danh sách theo `ZDL:72`/`:65[1]`, tệp đang chờ giữ nguyên theo GA-04) vẫn đứng đúng chữ |
| GA ở Trace | GA-02 (013, 014, 020, 025, 028, 029, 032), GA-03 (033-036), GA-04 (028, 029, 032), GA-05 (003) đều có trong Trace — đạt. **GA-01 không có ở Trace case nào** → MF-2 |
| Payload / độn case | 0 payload (D12 mô tả bằng lời); không có cặp case trùng nhau hoàn toàn (cặp thiết bị / kéo thả khác kênh theo `ZDL:27`) |
| Số case so TP | TP ước 46 (dự phòng tới 050), thực 45; dải ID nhóm trong TP §6 lệch thực tế vài vị trí (nit N-2) |

## 3. Câu hỏi riêng: DLGT_042 (UF-01 b3 nhánh gửi thất bại ở nhóm B)

**Kết luận: sai nhóm — phải có phần ở nhóm A.** `ZDL:53` có chữ khẳng định: "Khi gửi thất bại, hệ thống hiển thị thông báo theo luồng gửi hiện tại". Theo brief §4 và quyết định Hồng 20/11 (vế BR/UF không có AC → nhóm A, khẳng định đúng chữ; nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được), phần **"có hiển thị thông báo gửi thất bại (theo luồng gửi hiện tại), tệp không hiện như đã gửi thành công"** là đúng chữ tài liệu nên khẳng định được ở nhóm A; chỉ **nguyên văn / vị trí thông báo** mới là "chỉ đo được" (nhóm B / `ĐO & GHI`). Hiện [DLGT_042] (`CR-DUNG-LUONG-GUI-TEP.md:82`) đẩy cả nhánh sang B nên ma trận `UF-01 b3` (`:119`) ghi "Phủ một phần", và AC-04 không có case Error nào ở nhóm A. Đây là MF-1.

## 4. Must-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer) |
| --- | --- | --- | --- | --- |
| MF-1 | medium (`missing-case-class` / sai nhóm) | [DLGT_042] `CR-DUNG-LUONG-GUI-TEP.md:82`; ma trận `:119`; Thống kê `:103-106` | Nhánh gửi thất bại của UF-01 b3 (`ZDL:53`) có chữ khẳng định nhưng đang 100% ở nhóm B với Expected `ĐO & GHI`; nhóm A không có case Error cho bước 3 | Chuyển [DLGT_042] sang nhóm A, Trace `UF-01 b3`, Expected bước 5: "hiển thị thông báo gửi thất bại theo luồng gửi hiện tại" (đúng chữ `ZDL:53`), tệp không hiện như đã gửi thành công; vế nguyên văn / vị trí thông báo / trạng thái popup sau khi mạng trở lại giữ `ĐO & GHI` trong Note hoặc tách 1 case B. Giữ cờ flaky (ngắt mạng lệch thời điểm). Cập nhật Thống kê (A 37 / B 8), ma trận UF-01 b3 → "Đã phủ". ID có thể giữ [DLGT_042] hoặc thêm [DLGT_046] cho nhánh A |
| MF-2 | medium (quy ước Trace GA) | `CR-DUNG-LUONG-GUI-TEP.md:33-47` ([DLGT_004]-[017]), `:60-63` ([028]-[031]), `:67` ([034]); bổ sung [032] `:64`, [033] `:66`, [035] `:68`, [036] `:69` | Brief §4: case dựa GA-nn ghi GA-nn ở Trace. GA-01 (1 MB = 1.048.576 B, quyết định "đúng 25 MB / đúng 30 MB hợp lệ", ±1 B) chi phối Expected của 14 case biên 004-017 + 028-031, 034, nhưng chỉ nằm ở Note ("Giả định: GA-01 (Q-04)"), **0/45 case có GA-01 ở Trace**. [032], [033], [035], [036] cũng dựa tệp đúng 25 MB / tổng đúng 30 MB theo byte mà không nhắc GA-01 ở đâu | Thêm `GA-01` vào cột Trace (sau BR/AC) cho 004-017, 028-036 (trừ ô không dựa byte: 027). Case 018/019/020/021-026 chỉ cần nếu muốn nhất quán (Expected không phụ thuộc định nghĩa MB) |

## 5. Should-fix

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-1 | medium | [DLGT_039] `:79`, [DLGT_038] `:78` | Hai case hồi quy ở nhóm B nhưng Expected là chữ tài liệu: [039] 10 định dạng được nhận = `ZDL:41` (danh sách định dạng) + BR-01 `ZDL:63` "thêm các tệp đúng định dạng vào danh sách chờ gửi"; [038] tệp sai định dạng không vào danh sách = `ZDL:63` (chính [023]/[026] đã dùng làm Expected nhóm A, `:54`, `:57`). Cùng nhóm lỗi với MF-1 nhưng mức thấp hơn vì không phải vế bắt buộc của AC | Chuyển [039] sang nhóm A, Trace `CR-01 · BR-01`, Expected "10/10 tệp vào danh sách chờ"; [038] gộp vào nhóm A (Trace `BR-01`) với Expected "không vào danh sách", vế nguyên văn thông báo giữ `ĐO & GHI`. Nếu giữ B thì bỏ chữ "kỳ vọng hồi quy" đang đóng vai Expected |
| SF-2 | low | `:94-95` (bảng Q-04, Q-05) | Mirror Q ↔ case lệch: Q-04 thiếu [010], [028], [029], [032] (Note có GA-01 hoặc dựa byte) — sẽ đủ sau MF-2; Q-05 liệt kê [042] nhưng [042] không nhắc GA-03 ở đâu | Cập nhật cột "Case liên quan" sau khi sửa MF-2 |
| SF-3 | low | `:146-160` (bảng D1…D13) | Cột "Dùng trong" thiếu case nhóm B: D3 thiếu [041]; D2 / D4 thiếu [043], [045]; D10 thiếu [045] (dùng `FILE-FMT-1MB.pdf`); D8 đủ | Bổ sung số case |
| SF-4 | low | [DLGT_017] `:47`, [DLGT_020] `:51` | Gần trùng mục đích: [017] (6 x 5 MB tổng đúng 30 MB) trùng biên với [015]/[016] và gặp lại ở [030], [034]; [020] (7 tệp, vượt xa biên) trùng cơ chế với [013]/[014]. Có lý do riêng ("nhiều tệp một lần", "vượt xa biên") nhưng là ứng viên bỏ đầu tiên nếu Hồng muốn gọn | Giữ nếu muốn đủ lớp "nhiều tệp"; nếu gọn, bỏ [017] (đã có [030], [034]) |
| SF-5 | low | [DLGT_023] `:54`, [DLGT_026] `:57` | Hai case Chờ Q-02 / Q-03 dùng tổ hợp "sai định dạng + quá dung lượng" và "hợp lệ + sai định dạng": `ZDL:65` / `:72` chỉ nói thứ tự báo lỗi giữa hai giới hạn dung lượng, còn tổ hợp với định dạng chỉ suy ra từ `ZDL:30` ("thứ tự báo lỗi", "tệp lỗi"). Đã có Chờ nên không sai, nhưng Trace nên ghi rõ là suy ra | Thêm ghi chú "suy ra từ `ZDL:30`" vào Note (Q-02 trong intake đã hỏi) |

## 6. Nit

- N-1: [DLGT_001] `:29` bước 2 Expected có "danh sách chờ gửi trống" — `ZDL:51` không nói; nên bỏ hoặc chuyển vào Precondition.
- N-2: TP §6 ước 46 case và dải ID theo nhóm (vd E 025-027, H 039-043) lệch bản thực (45 case; chọn lẫn = 024-026, hồi quy = 038-041) — TP là bản ước, không cần sửa, chỉ lưu ý khi đối chiếu.
- N-3: Ma trận BR → case ở `:113` ghi "DLGT_004 → DLGT_017, 018, 019, 020, 029, 030, 033, 034" nhưng BR-01 cũng được [010], [028], [031] trace — nên liệt kê đủ (ma trận AC → case `:128-137` không lệch).

## 7. AC traceability

| AC | Kịch bản | Case A (không Chờ) | Lớp |
| --- | --- | --- | --- |
| AC-01 | mô tả | 001, 002, 003 (+ 036 bước 1) | Happy 001, Edge 003, Regression chuỗi cũ 002 |
| AC-02 | [1] <25 | 004 (thiết bị), 005 (kéo thả) | Happy |
| AC-02 | [2] =25 | 008, 009 (+ 010 đối chứng 5 MB+1) | Edge |
| AC-02 | [3] >25 | 006, 007, 018, 019; vế "đồng thời vượt tổng" 021, 022 Chờ Q-02 | Error |
| AC-03 | [1] <30 / [2] =30 / [3] >30 | 011, 012 / 015, 016, 017 / 013, 014, 020 | Happy / Edge / Error |
| AC-04 | [1] cộng dồn vượt | 028, 029, 032 (+ 030 cộng dồn tới đúng 30 MB) | Error + Edge |
| AC-04 | [2] gỡ → thêm → Gửi | 031, 035 | Happy (Error gửi thất bại → MF-1) |
| AC-04 | [3] lượt mới 25 MB | 036 | Happy |
| BR-03 [3], UF-01 b2 [4] | vượt đồng thời / chọn lẫn | 021-026 (Chờ Q-02 / Q-03 — không tính phủ) | — |

Độ phủ AC = 4/4 (100%); vế BR/UF không có AC đã nằm nhóm A đúng chữ: mô tả cũ biến mất (002, `ZDL:41`), nguyên văn message vượt tệp (018, `ZDL:65`), vị trí message (019, `ZDL:30`/`:65`), tệp đã gỡ không tính (031, `ZDL:56`/`:64`), Hủy không gửi (027, `ZDL:57`), lượt mới tính riêng (036, `ZDL:64`). Ngoại lệ duy nhất: nhánh gửi thất bại (MF-1) và hai quy tắc định dạng (SF-1).

## 8. Nhật ký

| Ngày | Ai | Việc |
| --- | --- | --- |
| 2026-12-17 | qa-reviewer | Review design loop 0, total 91, gate pass, 2 MF medium + 5 SF + 3 nit; append `wiki/quality-trend.md` |
