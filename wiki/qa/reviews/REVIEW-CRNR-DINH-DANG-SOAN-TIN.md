# REVIEW — CRNR-DINH-DANG-SOAN-TIN (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-17 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator` run OUTLINE-1712, Z08) |
| Mode | design (chưa execute — không có test run / defect; không có automation) |
| Nguồn | `tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung công cụ định dạng và mở rộng khu vực soạn tin.md` (145 dòng, v1.0.1, `ZDD:<dòng>`) — đọc toàn bộ, đối chiếu từng AC/BR |
| Artifact | `wiki/qa/intake/INTAKE-CRNR-DINH-DANG-SOAN-TIN.md` (155 dòng) · `wiki/qa/test-plans/TP-CRNR-DINH-DANG-SOAN-TIN.md` (97 dòng) · `wiki/qa/test-cases/CRNR-DINH-DANG-SOAN-TIN.md` (351 dòng, 120 case: A 89 / B 31) · `wiki/qa/test-cases/_parts-CRNR-DINH-DANG-SOAN-TIN/ID-MAP.md` |
| Không FEAT spine | AC-source = NR-01…07, CR-01, BR-01…15, AC-01…25 của chính tài liệu; không contract §3 → ⑤ chấm theo câu chữ tài liệu + GA đã duyệt + tính nhất quán intake ↔ plan ↔ case |
| Quyết định coi là đã chốt | Hồng 17/12: Z08 lane normal, không hard gate; duyệt hết GA-01…GA-08; case phụ thuộc Q chặn → `Chờ Q-nn` + "KHÔNG tính phủ" |
| Rule đối chiếu | `qa-test-case-writing/skill.md` (15 cột, nhóm A/B, Trace BR, Expected theo bước, Error Code trống), brief `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` §4–§5, §7 |

## 1. Kết luận

**Total 91.33/100 · gate: pass · 0 critical/high · 2 must-fix medium · 9 should-fix · 5 nit.**

Điểm mạnh: 120/120 case có Trace thật (chỉ NR/CR/BR/AC có trong tài liệu, 0 `no-such-ac`, 0 `out-of-spec-case`); 25/25 AC, 48/48 vế, 15/15 BR, 8/8 NR+CR, 16/16 tooltip Definition, 6/6 hàng bảng §7 đều có case nhóm A không Chờ; mọi quy tắc BR không có AC riêng (BR-03 phần thanh, BR-07 popover, BR-09…14, NR-05, CR-01) nằm ở nhóm A với Expected bám đúng chữ; 21/21 case `Chờ Q-nn` đều ở nhóm B và đều có "KHÔNG tính phủ"; Expected đánh số theo bước 120/120 (0 bước lệch); Error Code trống 120/120; 0 payload; ma trận BR/AC/NR khớp Trace 100%; không có case mâu thuẫn chữ tài liệu.

Điểm cần sửa: (MF-1) 4 case nhóm A dựa GA nhưng thiếu GA/BR ở Trace; (MF-2) [112] dữ liệu "~90 dòng ngắn" không đảm bảo vượt 2.000 ký tự → case có thể không kích hoạt tách tin. Còn lại là phần khẳng định của tài liệu nằm lẫn trong ĐO & GHI ở nhóm B, hồi quy "như hiện tại" không có baseline, và thủ tục (Note thiếu Ưu tiên, TP stale).

## 2. Verify-on-disk (script trên bảng case, không tin số trong file)

| Kiểm | Kết quả |
| --- | --- |
| Số dòng case, 15 ô | 120 dòng `[DDST_001]…[DDST_120]` liên tục, không trùng, mọi dòng đủ 15 ô; A `:30-135` (89), B `:144-176` (31) |
| Category | A: Positive 66 · Negative 3 · Edge case 14 · UI 6; B: Positive 3 · Edge case 23 · UI 5 — khớp Thống kê `:208-209`; mọi giá trị hợp lệ |
| Round / Error Code / Date / Tester | 120/120 `Todo ×3`; Error Code, Date, Tester trống; Manual test 120 ×3 (`:21-23` (Manual test)) |
| Trace BR | 0 ô trống; mọi mã ∈ {NR-01…07, CR-01, BR-01…15, AC-01…25 (+vế), `§4 Definition`, `§3.1`, GA-nn, Q-nn, `N/A — QA bổ sung`, `— · §3.1 (ZDD:36)`}; 0 mã ngoài tài liệu |
| Expected theo bước | Mọi số bước trong Expected tồn tại trong Steps (0 lệch); 0 dòng Expected không số |
| `ĐO & GHI` | Nhóm A: 0 case; nhóm B: dùng cho case thăm dò (đúng quy ước) |
| `Chờ Q-nn` | A: 0; B: 21 ([092]–[097], [100], [102], [104]–[107], [110]–[118]) khớp `:210` và bảng Q `:184-200`; 21/21 Note có "KHÔNG tính phủ" + `❓ Cần chốt: Q-nn` |
| Q ↔ case | Mọi `Q-nn` Chờ trong case khớp cột "Case liên quan" (0 lệch). Q-02/03/04/05/09/11 liệt kê case "theo GA" không nhắc Q-nn trong case — đúng thiết kế (case ghi GA-nn) |
| Ma trận BR / AC / NR → case | Tính lại từ Trace nhóm A: 0 lệch (BR 15 hàng, NR+CR 8 hàng, AC 48 vế); 0 AC không có case; không vế nào chỉ dựa case Chờ |
| Tooltip Definition | 16/16: [033] 6 icon cũ + [034] 3 + [035] 4 + [036] 1 + [037] 2 = 16 (đối chiếu `ZDD:49-64`) |
| GA ở Trace | GA-01: 14 case (khớp `:214`) · GA-07: 19 · GA-06: 12 · GA-05: 8 · GA-02: 4 · GA-03: 4 · GA-04: 2 · GA-08: 1 — số liệu Thống kê khớp thực đếm; còn thiếu ở 4 case A + 7 case B (xem MF-1, SF-5) |
| Trích nguồn `ZDD:` | 93 trích có ngoặc kép: 70 khớp nguyên văn; 23 lệch lành tính (thêm nhãn vế `[n]`, bỏ số gạch ngang v1.0.0, nối hai ô bảng bằng `→`/`/`/`—`, ví dụ `:68 [DDST_033]`, `:80-87`); 0 trích sai nội dung; dòng tham chiếu tối đa `ZDD:140` ≤ 145 |
| Tham chiếu chéo `[DDST_nnn]` | 0 tham chiếu tới ID không tồn tại; 0 tham chiếu tiến |
| Nội dung nhạy cảm | 0 payload; chỉ có "Alpha", "Bravo", "https://example.com" |
| Note | 120/120 có `Evidence`, `Loại`; A 89/89 có `Nguồn`; B 31/31 có `Lý do thêm` hoặc `Loại: QA bổ sung`; **`Ưu tiên` thiếu ở [100]–[109]** (nit/SF-8) |

## 3. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 120/120 Trace thật; 0 no-such-ac, 0 out-of-spec
    attribution: 4      # ② Evidence 120/120, trích 93/93 đúng nội dung; trừ 1: GA không ghi ở Trace (4 A + 7 B), Note thiếu Ưu tiên ở 10 B, dữ liệu [112] mơ hồ
    contradiction: 5    # ⑤ 0 case mâu thuẫn chữ tài liệu / GA; 0 flaky (design)
    subtotal: 14
  quality:
    acCoverage: 5       # 25/25 AC, 48/48 vế, 15/15 BR đều có case A, không Chờ
    caseCompleteness: 4 # Happy/Edge đủ; Error/Negative mỏng (A chỉ 3 Negative) nhưng đặc thù UI, phần còn lại ở B; vài khẳng định tài liệu lẫn ĐO & GHI
    defectQuality: n/a  # design, chưa có defect
    automationStability: n/a  # chưa có suite
  total: 91.33          # 40*(14/15) + 60*(avg(5,4)=4.5 /5) = 37.33 + 54.00
  gate: pass
  weakDim: []
```

nextAction: `continue-to-qa-wiki-logger` (2 MF medium không làm đổi gate; nên sửa trong lúc BA trả lời Q hoặc ở vòng execute).

## 4. Must-fix (medium)

**MF-1 — 4 case nhóm A dựa GA/BR nhưng Trace thiếu** (Hồng chốt: case dựa GA ghi GA ở Trace; GA-01/GA-07 ở các case px/mức đã đủ, còn sót):
- `wiki/qa/test-cases/CRNR-DINH-DANG-SOAN-TIN.md:34` [DDST_005] — Expected dùng tỷ lệ 0,62–0,72 (GA-02) nhưng Trace `BR-01 · AC-01 · NR-01 · §3.1` không có GA-02. → thêm `GA-02`.
- `:122` [DDST_078] — bước 3–6 dùng Ctrl+Shift+X (GA-06: Chrome/Edge, phím Ctrl) nhưng Trace chỉ `GA-05`. → thêm `GA-06`.
- `:134` [DDST_088] và `:135` [DDST_089] — bước 5 đo "dịch 16 px" (GA-07), Trace chỉ `— · §3.1 (ZDD:36) · GA-04`. → thêm `BR-10 · NR-06 · GA-07` (hoặc bỏ bước đo thụt lề khỏi case regression Enter/Shift+Enter, vì đã có [061]–[064]).
- Metric: ②-attribution · category: `trace-gap-ga`.

**MF-2 — [DDST_112] dữ liệu không đảm bảo vượt 2.000 ký tự** (`:168`, cũng `:336` mục "Ngoại lệ ≤ 2.000 ký tự"):
- Steps/Data ghi "khoảng 2.300 ký tự (khoảng 90 dòng ngắn đánh số)" và dòng "Dòng 001 …" → "Dòng 090 …". Với kiểu dòng đã dùng ở SD-04 (`:328`: 65 dòng "Dòng 001 – kiểm thử" ≈ 1.300 ký tự, ≈ 20 ký tự/dòng) thì 90 dòng chỉ ≈ 1.800 < 2.000 → tin không bị tách, bước 2–3 ("đoạn nằm gần ký tự thứ 2.000", "đoạn nằm sau ký tự thứ 2.000") không có điểm tách để quan sát; kết quả Q-01 vô nghĩa. 2.300 / 90 ≈ 25,6 ký tự/dòng — không khớp kiểu dòng của seed.
- Đề xuất: ghi cụ thể dòng mẫu ≥ 26 ký tự (vd "Dòng 001 – kiểm thử nội dung thụt lề"), thêm bước đếm tổng ký tự (công cụ đếm bên ngoài) xác nhận 2.100–2.500, và ghi số thứ tự dòng chứa ký tự thứ 2.000 để chọn đoạn ở bước 2/3. Metric: ②-attribution · category: `data-ambiguous`. (Case này cố ý ngoại lệ so với "≤ 2.000" nên càng cần dữ liệu đo được.)

## 5. Should-fix

- **SF-1 (nhóm B ↔ A, `:149` [DDST_095]):** BR-04 câu cuối (`ZDD:87` "Nội dung đang soạn và định dạng đã áp dụng được giữ") và BR-02 (`ZDD:85` "Mỗi thao tác giữ nội dung và định dạng") khẳng định không kèm điều kiện thanh hiện/ẩn, nhưng Expected bước 3 chỉ ghi "ĐO & GHI … nội dung và định dạng bản nháp có giữ không". Đề xuất: tách thành khẳng định ("nội dung và định dạng bản nháp A được giữ — BR-04") và chỉ để `Chờ Q-04` cho trạng thái thanh định dạng khi quay lại. Đây là vế duy nhất trong 21 case Chờ mà phần chắc chắn bị đẩy sang ĐO & GHI một cách rõ ràng.
- **SF-2 (`:174` [DDST_118], Q-17):** tình huống "1 đoạn mức 5 + 1 mục danh sách" gần như suy ra được từ `ZDD:92` (BR-09: thao tác theo từng đoạn thường, mục bullet/đánh số giữ hành vi hiện tại) + `ZDD:95` (BR-12: một đoạn thường mức 5 → Tăng vô hiệu hóa) + `ZDD:128` AC-13 (đoạn mức 0 + mức 5 + danh sách → Tăng khả dụng). Giữ Chờ là chấp nhận được vì BR-12 chỉ viết cho "một đoạn" hoặc "nhiều đoạn thường" (không viết hỗn hợp); đề xuất Note nêu rõ suy luận này để BA trả lời nhanh, không đổi nhóm.
- **SF-3 (`:144` [DDST_090], `:146` [DDST_092], `:151` [DDST_097]):** có phần tài liệu đã khẳng định đang nằm trong ĐO & GHI: [090] bước 2 — BR-01 (`ZDD:83`) không điều kiện nội dung → tỷ lệ 0,62–0,72 và nút đổi "Thu gọn" là khẳng định (GA-02); [092] — BR-15 (`ZDD:84`) "không chồng lấp, không che chữ, không tràn ra ngoài" khi đổi kích thước cửa sổ, chỉ chiều cao tối thiểu/nút ẩn mới thuộc Q-11; [097] bước 2–3 tương tự (đã có [007] cho phần không chồng lấp). Đề xuất: giữ nhóm B nhưng viết phần đã khẳng định thành Expected thường, `Chờ Q-nn` chỉ cho phần chưa chốt.
- **SF-4 (`:160` [DDST_105], `:161` [DDST_106]):** dòng Expected bước 5 trộn "chữ Alpha về định dạng mặc định (không in đậm)" (BR-08/NR-05 đã khẳng định) với `Chờ Q-10` cho @mention/link/emoji. Đề xuất tách thành hai dòng/hai vế: phần Alpha khẳng định, phần @mention/link/emoji `Chờ Q-10`.
- **SF-5 (GA ở Trace nhóm B):** [107] `:162` (cỡ 18 px, GA-01), [110] `:166` (20 px, GA-01), [111] `:167`, [112] `:168`, [113] `:169`, [114] `:170`, [118] `:174` (32/16/80 px, GA-07) có số px trong Expected/Steps nhưng Trace không có GA-01/GA-07; [110]–[112] cũng ghi `NR-03`/`NR-04`/`NR-06` không kèm "(liên quan)" (quy ước nhóm B). Đề xuất: thêm GA, gắn "(liên quan)" cho mọi mã ở nhóm B.
- **SF-6 (hồi quy "như hiện tại", `:131`–`:133` [DDST_085]–[087], intake X-1):** cụm "hành vi như hiện tại / đối chiếu môi trường / bản trước khi cập nhật" và Evidence "ảnh đối chiếu môi trường tham chiếu" cần một bản baseline trước CR; tailieu không có spec (G009 mô tả toolbar nổi khi bôi đen, 5 nút khác kể cả Block quote — `tailieu/G009 - Tính năng bổ sung Chat.md:151,240`), và repo không có môi trường trước CR. Phần Expected cụ thể (in đậm/nghiêng/gạch chân, mục, đổi và xóa màu) đo được nên giữ nhóm A đúng chữ `ZDD:36`; đề xuất: Precondition ghi rõ nguồn baseline (build/prod trước CR hay xác nhận của BA), nếu không có thì bỏ cụm "đối chiếu" và coi phần cụ thể là tiêu chí pass. Báo Hồng cùng X-1/X-2.
- **SF-7 (`:39` [DDST_009]):** resize khi vùng soạn **thu gọn** — TP §5 (`TP:68`) và intake X-6 (`INTAKE:108`) đã thống nhất case resize của Z08 chỉ kiểm vùng soạn đã mở rộng để khỏi lặp Z01 BR-16 (`[CR] … responsive … :120`). BR-15 (`ZDD:84`) có nêu "khi thay đổi kích thước cửa sổ" nên không phải sai, nhưng có chồng Z01; đề xuất ghi vào Note "một phần chồng Z01 BR-16 — chỉ chạy một lần ở Z01 nếu Hồng muốn", không xóa.
- **SF-8 (`:155`–`:164` [DDST_100]–[DDST_109]):** 10 case nhóm B (part P2) thiếu dòng `Ưu tiên: P?` trong Note — skill `qa-test-case-writing/skill.md:95` quy định thứ tự `Ưu tiên · Loại · ❓ · Nguồn · Evidence`. Thêm P2/P3.
- **SF-9 (wiki ngoài case, chỉ báo — không sửa ở đây):** `TP:62` liệt kê case Chờ = Q-01, 07, 08, 09, 10, 12 (stale: thực tế Q-01, 04, 07, 08, 09, 10, 11, 12, 13–17 — 21 case); `TP:6` status `Draft`; `INTAKE:135` dự kiến 12–15 case Chờ, thực tế 21 (Q-13…Q-17 mới ở `INTAKE:147-155`). Orchestrator/qa-wiki-logger cập nhật khi log.

## 6. Nit

- `:97` [DDST_059]: Purpose "vùng chọn kết thúc ngay đầu đoạn thứ 2" nhưng Steps "đến hết ký tự đầu tiên của đoạn 2" (kết thúc sau 1 ký tự) — chữ Purpose nên khớp ("kết thúc sau ký tự đầu của đoạn 2").
- `:131`–`:135` [DDST_085]–[089]: Trace `— · §3.1 (ZDD:36)` dễ bị đọc là ô trống ở dấu `—` — viết `§3.1 (ZDD:36)` (không có BR/AC; mã nguồn chính là dòng scope).
- `:173` [DDST_117] Category `Positive` nhưng toàn bộ Expected Chờ — chuyển `Edge case` cho thống nhất nhóm B.
- `:133` [DDST_087]: bước "Bỏ màu" ghi "ghi lại vị trí nút" — Q-06/GA-08 đã nêu, thêm vào Precondition cách tìm nút để người chạy khỏi dừng.
- Mục "Thống kê" `:214` ghi GA-02 "3 case" (đúng với nhóm A: [001], [002], [004]) — thêm [005] sau khi sửa MF-1 thành 4; GA-06 "12 case" → 13 (cộng [078]); GA-07 "19" → 21 ([088], [089]).

## 7. Kiểm theo yêu cầu Hồng

1. **Trace BR/AC thật:** đạt (xem §2). 0 `no-such-ac`; B Trace đúng quy ước `(liên quan)` / `N/A — QA bổ sung` (trừ SF-5).
2. **Vế BR không AC phải ở nhóm A đúng chữ — rà 31 case B:**
   - Không phát hiện vế nào của tài liệu bị đẩy hẳn sang B. Mọi quy tắc BR/bảng không AC đều có case A: BR-03 phần thanh [020]; BR-07 popover [042]; BR-09 [061]–[063]; BR-10 bảng 0→5 [064]/[065]; BR-11 [067]–[070]; BR-12 ma trận [065]/[067]/[071]–[075]; BR-13 [076]–[079]; BR-14 [079]–[084]; NR-05 phạm vi [053]/[057]/[059]; CR-01 [033]; bảng §7 đủ 6 hàng; 16 tooltip.
   - Phần khẳng định bị lẫn trong ĐO & GHI/Chờ: [095] (SF-1, rõ nhất), [090]/[092]/[097] (SF-3), [105]/[106] (SF-4); [118] chấp nhận được (SF-2). Không có case Chờ nào chứa vế mà doc đã khẳng định đầy đủ và cần chuyển hẳn sang A.
   - Case B còn lại (Q-07, Q-08, Q-09(a)(b)(c), Q-10, Q-12, Q-13, Q-15, Q-16, Q-01): đều là chỗ tài liệu im lặng/mơ hồ — xác nhận đúng nhóm B.
3. **GA ở Trace:** GA-01 (14/14 case px chính, đúng) và GA-07 (19 case) đều đủ ở nhóm A trừ [088]/[089]; GA-02 thiếu [005]; GA-06 thiếu [078] (MF-1); nhóm B thiếu 7 (SF-5).
4. **Chờ Q có "KHÔNG tính phủ":** 21/21 (ma trận BR/AC không đếm case B; Thống kê `:207-208` khớp).
5. **Expected theo bước:** 120/120.
6. **3 case gộp nhiều vế AC — hợp lý:**
   - [074] (AC-17[1][2], `:117`): hợp lý — hai vế cùng điều kiện (con trỏ trong mục danh sách), cùng kết quả ("hai nút vô hiệu hóa"), chỉ khác loại danh sách; Expected tách bước 3 và 5; plan cho phép gộp khi kỳ vọng giống hệt và kênh giống nhau (`TP:28`).
   - [081] (AC-14[1][2], `:126`): hợp lý — vế [2] (Làm lại hai lần) phụ thuộc trạng thái sau vế [1]; Expected tách bước 5–6 (vế 1) và 7–8 (vế 2); Note ghi lý do.
   - [082] (AC-18[1][2][3], `:127`): hợp lý — ba vế là một chuỗi Xóa → Hoàn tác → Làm lại trên cùng đoạn; Expected tách bước 3/4/5; có đo px mỗi bước.
   - Rủi ro duy nhất: nếu vế đầu lỗi thì các vế sau khó đánh giá — chấp nhận, vì mỗi bước có Expected riêng nên defect vẫn khoanh được vế.
7. **Error Code trống:** 120/120. **Không payload:** đạt. **Không độn/trùng:** ID-MAP rà 7.140 cặp, 0 loại; các cặp gần nhau (011/012, 013/014, 024/025, 027/028, 049/050, 088/089, 093/094) đều khác kênh/vế/nguyên nhân đúng quy tắc TP §7; [015]/[016] khẳng định phần BR-02 câu 2 không có trong AC nên có lý do riêng; [009] chỉ chồng Z01 (SF-7).
8. **Thống kê khớp thực đếm:** đạt (A 89/B 31, Positive/Negative/Edge/UI, 21 Chờ, 48 vế, GA-01 14, GA-07 19); chỉ cập nhật số GA sau MF-1 (nit).

## 8. Ảnh hưởng chéo (chỉ ghi, không đề nghị sửa file khác)

| Với | Điểm chạm | Ghi chú |
| --- | --- | --- |
| `wiki/qa/test-cases/CR-004.md` (tách tin dài >2.000) | [112] (`:168`) dán ~2.300 ký tự có đoạn thụt lề + gạch ngang ở vùng điểm tách; Q-01. CR-004 BR-4/BR-6 (`CR-004.md:98-115`, TC-CR004-17…19, 24…28) chỉ khẳng định cắt văn bản thường (tại xuống dòng → khoảng trắng → cắt cứng), 1:1 với tin Zalo; không có spec cho định dạng khi bị cắt. TC-CR004-23 (`CR-004.md:~115`, ô soạn có thanh định dạng, counter "plaintext", Q-12 CR-004) cùng vùng với Z08 | Chưa thể có Expected cho "định dạng qua tách tin" trước khi BA trả lời Q-01; nếu BA nói định dạng phải đi tới Zalo thì CR-004 TC-17…19 cần bổ sung biến thể có định dạng — chỉ báo Hồng, không sửa |
| Z03 dán ảnh (`CR-DAN-ANH-SOAN-TIN`) | Thumbnail ảnh/mô tả nằm trong vùng soạn → đổi chiều cao "2/3" (Q-11, GA-02 không tính) | Dán ảnh không có trong case Z08; planner Z03 cần lặp Mở rộng/Thu gọn có thumbnail |
| Z01 responsive / Z04 không gian hiển thị | BR-15/AC-24 trùng tinh thần BR-16 Z01 | [009] chồng một phần (SF-7) |
| G009 BR11/OOS04, G005 OOS08, G014 | Tin gửi đi mang định dạng mới; Zalo render natively chỉ 5 loại, màu/cỡ chữ "Zalo không hỗ trợ" (`tailieu/G009 - Tính năng bổ sung Chat.md:240,424`; `G005:542`) | Xem mục 9 |
| `CR-CUM-ANH.md:517` | AC-05 "gửi từ khu vực soạn tin" | không bị lật |

## 9. Nhận xét Q-01 (tin gửi đi giữ định dạng) có nên là rủi ro cross-service không

**Có — nên coi là rủi ro cross-service đang mở, nhưng chưa đổi lane.**
- Lý do: tài liệu chỉ mô tả giao diện soạn (`ZDD:13`, `ZDD:31`); không nói tin đã gửi hiển thị thế nào ở hội thoại Gopany và ở app Zalo người nhận. Spec hiện hành G009 BR11 (`:240`) chỉ liệt kê 5 loại định dạng "Zalo render natively" (Bold/Italic/Underline/Bullet/Block quote) và OOS04 (`:424`) nói màu/cỡ chữ "Zalo không hỗ trợ". Nên rất có khả năng Gạch ngang, Cỡ chữ, Thụt lề, danh sách đánh số, màu chữ bị Zalo bỏ hoặc hiển thị khác bản soạn → người gửi thấy định dạng, người nhận thấy văn bản thường: lỗi nằm ở biên Gopany → Zalo (cross-service), không phải ở UI soạn.
- Mức độ: giá trị nghiệp vụ của CR (trình bày tin nhắn) phụ thuộc vào đáp án; BA cần xác nhận trước khi Dev/QA chạy execute. Hiện chỉ có 3 case [110]–[112] (bước 6 mở app Zalo) — chưa đủ nếu BA xác nhận "định dạng phải tới Zalo": khi đó cần mở rộng ít nhất cho từng công cụ mới (gạch ngang, cỡ chữ, thụt lề, xóa định dạng) + công cụ cũ (đánh số, màu chữ) và trường hợp tin >2.000 ký tự bị tách.
- Gợi ý xử lý (nằm trong thẩm quyền orchestrator/Hồng, không phải reviewer): (a) giữ lane normal + 0 hard gate theo quyết định 17/12 vì tài liệu không nêu luồng này; (b) gắn nhãn "rủi ro cross-service chờ Q-01" ở TP §5 (`TP:66` đã có câu biên, cần thêm vào danh sách Hồng cần biết); (c) khi BA trả lời → nếu "phải đến Zalo đúng" thì nâng hard gate `cross-service-e2e` và viết lại nhóm "gửi tin có định dạng" từ B sang A; nếu "chỉ giữ ở Gopany" thì ghi Expected cho Zalo = plain text và bỏ bước 6. Q-01 cũng nên được gửi BA ở mức ưu tiên cao nhất trong 17 Q (là Q duy nhất có thể đổi lane).

## 10. Tóm tắt trả về

- Total 91.33, gate pass, 0 critical/high, 2 MF medium, 9 SF, 5 nit.
- nextAction: `continue-to-qa-wiki-logger`; MF-1/MF-2 sửa bằng qa-test-case-writer (nhỏ: 4 Trace + 1 dữ liệu) khi tiện, không loop-back bắt buộc.
