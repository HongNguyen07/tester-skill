# REVIEW-HRM-TIM-KIEM-NHAN-SU — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-HRM-TIM-KIEM-NHAN-SU.md` + `wiki/qa/test-cases/HRM-TIM-KIEM-NHAN-SU.md` (127 case = A 106 / B 21, mã TKNS) + `wiki/qa/intake/INTAKE-HRM-TIM-KIEM-NHAN-SU.md` (kèm §14 Q-14…Q-21) + `wiki/qa/test-cases/_parts-HRM-TIM-KIEM-NHAN-SU/ID-MAP.md`. Nguồn: `tailieu/outline-2026-12-17/[HRM]_Tối ưu tìm kiếm Danh sách Nhân sự.md` (198 dòng, trích `HTK:`).
- Mode: design · shift-left (đợt 1, H3) · loopIteration 0 · reviewer: qa-reviewer · 2026-12-17 · read-only (không sửa case / plan / intake, không git).
- Kết quả: **gate pass, total 91.33**, 0 critical / high, **3 must-fix (medium)**, 7 should-fix, 4 nit.
- Hard gate: không (lane normal; cờ mềm security-test, regression-scope, flaky-risk) — khớp brief §7 (H3 không hard gate). Case security mềm ([069], [074], [075], [076], [077]) đã có đủ kết quả + tổng số + baseline GA-06.
- Viết tắt: `TC` = `wiki/qa/test-cases/HRM-TIM-KIEM-NHAN-SU.md`; `TP` = `wiki/qa/test-plans/TP-HRM-TIM-KIEM-NHAN-SU.md`.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 127/127 case có Trace thật (BR-01…07, AC-01…14, UI HTK:160-163, GA-01…06); 0 no-such-ac; 0 out-of-spec ở mục A; mục B đúng 21 case (Trace "liên quan" / "N/A — QA bổ sung")
    attribution: 4      # ② 77 trích có ngoặc kép: 67 khớp nguyên văn, 10 lệch lành tính (dấu …, ô bảng); số dòng HTK đều hợp lệ (≤ 198); trừ vì 3 case thiếu dòng Evidence (MF-3) và 1 câu phân tích sai ở Quy ước 8 (MF-1)
    contradiction: 5    # ⑤ 0 Expected trái spec; 0 trái GA; ngưỡng thu hẹp: MF-1 là điểm chưa quarantine hết (đã có Q-15) chứ không phải mâu thuẫn nguồn
    subtotal: 14
  quality:
    acCoverage: 5       # 14/14 AC có ≥ 1 case nhóm A không Chờ; 7/7 BR có case
    caseCompleteness: 4 # 3 vế BR chưa có case (MF-2); AC-04 vế "xếp sau nhóm họ tên" chỉ có case Chờ (SF-1); AC-04/05/07 thiếu Negative riêng (không bắt buộc)
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 91.33          # 40*(14/15) + 60*(4.5/5) = 37.33 + 54.00
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # nên áp MF-1, MF-3 (vá cơ học bằng writer) + quyết định seed cho MF-2 trước khi chạy thực thi; không cần re-review đầy đủ
```

Ghi chú gate: không có critical/high; ⑤ = 5; không có `pass-without-evidence` (design); total ≥ 85 → pass. MF medium không kích hoạt loop-back theo SCORING nhưng MF-1 ảnh hưởng 4 Expected có thể Fail oan khi chạy.

## 2. Kiểm máy / đối chiếu nguồn (script đọc đúng 127 hàng bảng, `/tmp/claude-1001/s/010774706121/scratchpad/review_h3/`)

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 127/127 hàng đủ 15 ô; ID `TKNS_001…127` liên tục, không trùng; A = `TC:27-146`, B = `TC:155-179`; Round 1-3 đều `Todo`; Error Code / Date / Tester trống 127/127; Trace BR không trống |
| Expected theo bước | 127/127 case: mọi dòng Expected bắt đầu bằng số bước, số bước có trong Steps, thứ tự tăng; nhóm A 0 lần "ĐO & GHI"; nhóm B 21/21 có "ĐO & GHI" |
| Thống kê khớp thực đếm | A 106 = Positive 44 / Negative 12 / Edge 40 / UI 6 / Security 4; B 21 = Edge 12 / Positive 4 / Negative 1 / Security 2 / Performance 2; case A có `Chờ Q-` 18, B có Chờ hoặc `❓ Cần chốt` 16; bảng Manual test 127 ×3 — **khớp hoàn toàn** (`TC:209-218`). Lưu ý 7 case A (072, 073, 081, 082, 086, 087, 090) có `❓ Giả định … Q-17` (không phải Cần chốt) nên tổng ký hiệu ❓ ở A là 25 (N-3) |
| Chờ Q ↔ Note | 18/18 case A và 15/15 case B có `Chờ Q-nn` trong Expected đều có "KHÔNG tính phủ" trong Note. [107] có `❓ Cần chốt: Q-16` nhưng không có Chờ (ĐO & GHI, Q không chặn) — hợp lệ |
| Ma trận | BR→case và AC→case dựng lại từ cột Trace: 14/14 AC và 7/7 BR khớp từng ID (0 lệch). GA: không case nào nhắc GA trong Note/Expected/Precondition mà thiếu ở Trace (kiểm token `GA-0n`); riêng phụ thuộc ngầm GA-06 / GA-04 xem SF-2 |
| ID-MAP | 127 dòng, 127 ID mới duy nhất, Purpose khớp 127/127; 17 cặp "gần giống" giữ — xem §3.5 |
| Payload | 0 payload (grep thẻ script, hàm cảnh báo, dấu nháy ghép chuỗi: 0 hit); [108]-[112] mô tả bằng lời |
| Trích nguồn | 77 trích có ngoặc kép: 67 khớp nguyên văn; 10 lệch lành tính ([009], [014], [020], [022], [025]×2, [026], [067], [073], [101]: dấu "…" hoặc ghép từ ô bảng) |
| Mô phỏng thứ tự (xem §3.1) | Dựng lại seed TP §3.2 + BR-03/04/05 bằng script, chạy ≈ 60 case có thứ tự/số lượng/phân trang |

## 3. Câu hỏi riêng của Hồng

### 3.1 Tính đúng của Expected thứ tự/kết quả so với seed (≥ 15 case → tự tính lại 60 case)

Dựng lại 100 hồ sơ SD-01…SD-104 (không kể tùy chọn SD-19/24/50), cài mức 1-5 / nhóm cụm 1-3 / đúng dấu / A–Z / tie-break, chạy các từ khóa: An, Yến, yen, ye, Yế, th, Thị, Hải, Hải y, Hải Yến, Hải Yên, Hai Yến, Hải Minh, Hải Minh Y, Yến Hải, Ha Yen, ai Yến, Hải en, nv00, nv100, v001, gmail, thomnguyen, Kế toán, Toán, Kế toán v, Chuyên viên kế toán, Phòng Kế, Chuy, Tổng, Tài, Trưởng phòng, Đạt, dat, Lê Văn Đạt, Văn, Vũ, Phạm, Phan, Bảo, uyên, Linh (đủ/ẩn Nghỉ việc/TK-HEP = P. Kinh doanh), An (lọc P. Kinh doanh / P. Công nghệ), Nam (toàn bộ / P. Kinh doanh / P. Công nghệ, P = 10), Zqwk.

**Kết luận: Expected khớp mô phỏng ở mọi case, trừ hai điểm phụ thuộc cách so A–Z** (xem MF-1). Danh sách đã tái tính, 0 lệch: [001]-[005], [007], [008], [009], [010], [011], [013], [014], [015], [016], [018], [019], [020], [021], [022], [025], [026], [028], [029], [030], [031], [033]-[044], [045]-[049], [051]-[059], [060] (phần chắc chắn), [062], [063]-[065], [068]-[070], [072]-[074], [078], [081], [083]-[091], [098]-[106]. Đặc biệt:
- [028] `th`: đúng 9 dòng (Thơm mức 2 → 8 hồ sơ mức 4), "Nguyễn Thị Thơm" chỉ 1 lần.
- [045]/[064]/[098]/[102]/[104]/[106] "Yến": Lê Thị Yến → Nguyễn Hải Minh Yến → Nguyễn Thị Hải Yến → Lê Hải Yên → Phạm Thị Yên → Trần Hải Yến Nhi → Trần Yến Nhi (khớp TP:118); [049] `yen`: Lê Hải Yên → Phạm Thị Yên → Lê Thị Yến → … đúng.
- [055]/[059]/[091] "Đạt": Đạt → Lê Đạt → Lê Minh Đạt → Lê Văn Đạt ×2 → Phạm Đạt → Trần Văn Đạt → (3 hồ sơ email) đúng; [014] bước 3 "Phạm Đạt đứng thứ 6/7" đúng.
- [073] (lọc P. Công nghệ, P = 10): trang 1 và 1 dòng ở trang cuối đúng; [075] tổng 24 / 3 trang / trang cuối 4 dòng đúng về số lượng.
- [078]/[079]/[081]/[082]: ba hồ sơ mức 1 lên đầu, tổng 45 / 24, số trang 5 / 3 đúng; trang 5 (Hồ, Huỳnh, Lâm, Lý, Mai Nam Hùng) đúng.

**Lệch có điều kiện (không phải lệch cứng):** [023], [027] (đã `Chờ Q-15`) và [075] (`TC:108`), [079] (`TC:113`), [080] (`TC:115`), [082] (`TC:117`) — chỉ đúng nếu "đ" là chữ cái riêng sau "d" ngay lần so đầu (Dương → Đào → Đinh → Đỗ). Xem MF-1.

### 3.2 Quyết định GA-03 (u/ư) ở [023]/[027] → Chờ Q-15

- **Hợp lý ở mức quyết định**: TP:121 ghi "Hương < Huyền < Tuấn" (so chữ gốc trước), GA-03 chỉ liệt kê a<ă<â, d<đ và thanh điệu; đọc nghĩa đen "chuẩn tiếng Việt" thì ư đứng sau u → Huyền trước Hương, ngược TP. Hai part đọc GA-03 hai cách (`TC:311`). Đưa riêng vế Hương/Huyền sang Chờ, giữ phần còn lại khẳng định (4 hồ sơ, mỗi người một dòng, Tuấn đứng cuối theo cả hai cách), Note "KHÔNG tính phủ vế thứ tự Hương/Huyền", Trace bỏ GA-03 — đúng quy ước brief §4. Mô phỏng xác nhận: cách "chữ gốc trước" → Hương, Huyền, Tuấn; cách "chữ cái riêng" → Huyền, Hương, Tuấn; Tuấn luôn cuối.
- **Nhưng chưa nhất quán**: câu "các cặp A–Z khác (… D/Đ, họ nhóm NAM …) cho cùng kết quả theo cả hai cách" (`TC:311`) **sai** với D/Đ (MF-1). Không còn cặp u/ư nào khác phụ thuộc: Võ/Vũ/Vương cho cùng kết quả cả hai cách (đã mô phỏng), Hà/Hồ/Huỳnh, Bạch/Bùi, Lâm/Lý/Mai, Bảo/Chi, Hương/Tuấn cũng vậy.
- Đề xuất nhanh nhất: giữ Chờ Q-15 và mở rộng sang vế Dương/Đ (MF-1). Nếu Hồng/BA chốt nghĩa đen GA-03 (đ, ư là chữ cái riêng) thì TP:121 sai và [023]/[027] đổi thành Huyền → Hương → Tuấn, bỏ Chờ.

### 3.3 "Đề xuất bổ sung seed" SD-ĐX1…8 và vế "Chưa phủ — chờ seed"

- **Không bịa**: mỗi đề xuất gắn một câu cụ thể của tài liệu (SD-ĐX1 ↔ HTK:49 + Q-08; ĐX2/3/4 ↔ HTK:100; ĐX5/6 ↔ HTK:107; ĐX7/8 ↔ HTK:64 theo nghĩa Q-06(a)), có "Kỳ vọng dự kiến" tự kiểm được, có ràng buộc "không làm lệch Expected hiện có" (`TC:321-336`), ghi rõ "chờ orchestrator/Hồng", ĐX7/8 chỉ thêm sau BA chốt Q-06(a). Tôi dựng lại ĐX2/3/4: tìm `Kim Ngân` → ĐX3 (nhóm 1) → ĐX2 (nhóm 2) → ĐX4 (nhóm 3); nếu ĐX2 bị xếp theo phòng ban thì Khoa < Phúc sẽ đảo vị trí → phân biệt được, thiết kế tốt. ĐX5/6 tương tự (Hòa: ĐX5 trước ĐX6 dù "Diệp" < "Hòa").
- **Không vế nào phủ được bằng seed hiện có**: HTK:100 cần một người khớp ở hai nhóm khác nhau (tên cụm giữa + phòng ban) — SD-22 "Trịnh Kế Toán" không có phòng/chức vụ "Kế toán", SD-20 chỉ khớp hai trường cùng nhóm 3; HTK:107 cần một người có hai phần khớp cùng mức, một đúng dấu một khác dấu — không hồ sơ nào có hai từ khớp cùng từ khóa; HTK:64 (trùng tên hiển thị email) không có hai hồ sơ cùng tên email.
- **Điểm trừ**: không có case nào cho 3 vế này, kể cả dạng có điều kiện như [118] ("chỉ chạy sau khi bổ sung seed"), [032], [117] — không nhất quán (MF-2). Ma trận đã ghi "Phủ một phần" trung thực (`TC:227-230`, `:246`, `:255`, `:258`).
- Nit nhỏ cho ràng buộc seed: ĐX5/ĐX6 có họ "Hoa"; từ khóa `Hòa` (chuẩn hóa "hoa") cũng khớp họ "Hoàng Thị Lan" (SD-06) và đệm "Vũ Hoài Nam" (SD-60) ở mức 4 → Expected của case tương lai cần ghi "Hoàng/Hoài xuất hiện sau, không xen vào"; thêm `hoa` vào danh sách tiền tố cần rà (`TC:333-338`).

### 3.4 Giả định Q-17 minh bạch chưa

**Phần lớn đã minh bạch**: Q-17 có trong bảng Q (`TC:203`), Quy ước 6 (`TC:309`) nêu rõ ba giả định (bộ lọc Phòng ban, sắp xếp A–Z / Z–A theo tên, ≥ 2 giá trị số dòng/trang) và "sai giả định → chỉnh Data/Precondition, không đổi kỳ vọng theo BR"; 9 case có "❓ Giả định … Q-17" trong Note; [096] còn có phương án thay khi màn không có bộ lọc Phòng ban. Còn thiếu: xem SF-3.

### 3.5 17 cặp gần giống trong ID-MAP (giữ cả)

Rà lại từng cặp theo "có lý do riêng không":
- **Hợp lý (12/17)**: [021]↔[045] (verdict ví dụ tài liệu ↔ thứ tự đầy đủ BR-05), [015]↔[056], [014]↔[055], [016]↔[020], [007]↔[037]/[052]/[053], [018]↔[058], [055]↔[059]↔[091], [020]↔[063] và [045]↔[064] (thêm màn Nghỉ phép), [065]↔[070], [069]↔[074], [098]↔[104] và [105]↔[106] (hai màn), [029]↔[094], [023]↔[027], [078]↔[126] (A vs perf-smoke nhóm B), cụm khung bước giống nhau [001]-[005], [108]-[110], [034]-[041].
- **Biên giới (SF-4)**: [045]↔[046]/[047]/[048] và [055]↔[056]/[057]/[058] cùng một lượt tìm; [046], [047], [048], [056], [057], [058] là tập con khẳng định của [045]/[055]. ID-MAP nêu lý do "Fail chỉ đúng quy tắc hỏng, có thể chạy chung một lượt" — chấp nhận được, nhưng đây là chỗ gần "độn" nhất.
- Không có cặp trùng thật (cùng Steps + Data + Expected).

## 4. Must-fix

| # | Mức | Vị trí | Vấn đề | Đề xuất (builder: qa-test-case-writer, trừ khi ghi khác) |
| --- | --- | --- | --- | --- |
| MF-1 | medium (`result-contradicts-spec` tiềm ẩn: Expected chỉ đúng với một cách so A–Z chưa chốt; metric ⑤ nhưng chưa trừ vì đã có Q-15) | `TC:311` (Quy ước 8, câu "D/Đ … họ nhóm NAM … cho cùng kết quả theo cả hai cách"); `TC:201` (Q-15 chỉ gắn [023], [027]); [075] `TC:108` (bước 3 trang 1 "…Dương → Đào → Đinh", bước 4 "Chu → Dương → Đào → Đinh Nam Hùng"); [079] `TC:113` (bước 2 trang 1 và bước 4 danh sách họ "Bạch, Bùi, Cao, Chu, Dương, Đào, Đinh, Đỗ, …"); [080] `TC:115` (bước 2 trang 3 "Chu → Dương → Đào → Đinh → Đỗ …"); [082] `TC:117` (bước 3 trang 1); gốc ở `TP:106` (họ NAM theo d<đ) so với `TP:121` (Kế toán theo chữ gốc trước) | Hai hàng của TP dùng hai quy ước so khác nhau. Mô phỏng: nếu so chữ gốc trước (đ = d rồi mới xét dấu phụ — đúng cách mà Q-15 phương án 1 và TP:121 dùng), "Đào" (dao) < "Đinh" (dinh) < "Đỗ" (do) < "Dương" (duong). Khi đó [075] trang 1 kết thúc "…Chu → Đào → Đinh → Dương", trang cuối "Chu → Đào → Đinh → Dương Nam Hùng"; [080] trang 3 = Chu, Đào, Đinh, Đỗ, Dương, Hà, Hồ, …; [079]/[082] tương tự; toàn bộ "Nam" trang 1 (không lọc) kết thúc "…Chu, Đào, Đinh, Đỗ" thay vì "…Chu, Dương, Đào, Đinh". Quy ước 8 tuyên bố D/Đ cho cùng kết quả là **sai**; Q-15 (`TC:201`) nêu "ă/â/đ/ê/ô/ơ/ư" nhưng chỉ [023]/[027] có Chờ | Chọn một trong hai và áp nhất quán: **(a)** (đề xuất, ít sửa) giữ GA-03 chưa chốt: ở [075], [079], [080], [082] đổi vế thứ tự của "Dương" so với "Đào/Đinh/Đỗ" sang `Chờ Q-15` + Note "KHÔNG tính phủ vế thứ tự họ Dương/Đ" (các vế tổng, số trang, ba hồ sơ mức 1 ở đầu, hồ sơ cuối giữ khẳng định); thêm [075]/[079]/[080]/[082] vào cột "Case liên quan" của Q-15 (`TC:201`, `INTAKE §14`); sửa câu sai ở `TC:311` và Q-15 trong intake (mở rộng nêu đ/d). **(b)** nếu Hồng/BA chốt nghĩa đen GA-03 (ă, â, đ, ê, ô, ơ, ư là chữ cái riêng): Expected nhóm NAM giữ nguyên, [023]/[027] đổi thành Huyền → Hương → Tuấn, bỏ Chờ Q-15, và planner sửa `TP:121` (Hương < Huyền sai) |
| MF-2 | medium (`missing-case-class` ở cấp vế BR; ma trận đã báo trung thực) | `TC:255` (BR-04 HTK:100), `TC:258` (BR-05 HTK:107), `TC:246` (BR-02 HTK:64 nghĩa trùng tên email); đề xuất seed `TC:324-329` | 3 vế đúng chữ tài liệu chưa có **bất kỳ** case nào, dù brief §4 yêu cầu "vế BR không AC → nhóm A, Expected khẳng định đúng chữ" và writer đã viết case có điều kiện seed cho [118] (SD-ĐX1), [032] (SD-24), [117] (SD-50) | (1) **Orchestrator/Hồng duyệt SD-ĐX2…ĐX6** (đã rà không lệch Expected hiện có, ngoại trừ nit `hoa` ở §3.3) và bổ sung TP §3.2; (2) writer thêm 2 case nhóm A có điều kiện seed: "Kim Ngân" (ĐX3 → ĐX2 → ĐX4, Trace BR-04 · BR-04(N1)(N2)(N3), Note "chỉ chạy sau khi nạp ĐX2-4") và "Hòa" (ĐX5 → ĐX6, Trace BR-05 · GA-04, ghi Hoàng Thị Lan / Vũ Hoài Nam xếp sau); (3) vế HTK:64 theo nghĩa email trùng: viết case có điều kiện sau khi BA chốt Q-06(a), như `TC:329` đề xuất |
| MF-3 | medium (`no-evidence-plan`) | [094] `TC:132`, [096] `TC:134`, [097] `TC:135` | Note thiếu dòng `Evidence:` (124/127 case còn lại đều có) | Thêm `Evidence: screenshot …` — [094] ảnh trạng thái rỗng + danh sách sau khi xóa từ khóa (so baseline); [096] ảnh tổng số/3 dòng đầu trước khi lọc và trạng thái rỗng sau khi lọc; [097] ảnh màn Nghỉ phép trước/sau khi gõ |

## 5. Should-fix (không chặn gate)

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-1 | medium | [024] `TC:53`; ma trận `TC:253` ("N1 trước N3 … Đã phủ"), `TC:282` (AC-04 "Đã phủ") | Thứ tự nhóm 1 trước nhóm 3 cho từ khóa nhiều từ là **chữ của BR-04** (HTK:94-98) và AC-04 "xếp sau nhóm họ tên" (HTK:146). Q-13(a) chỉ hỏi ví dụ HTK:134 có nhầm không; kết quả Expected suy trực tiếp từ bảng BR-04 nên không phụ thuộc Q-13(a). Hiện chỉ [024] kiểm quy tắc này và [024] là Chờ → vế "N1 trước N3" thực tế KHÔNG được phủ nhưng ma trận ghi "Đã phủ" (intake §8 cũng xếp Q-13 là "KHÔNG CHẶN") | Tách [024] thành vế khẳng định theo BR-04 (SD-22 đứng đầu, rồi SD-20/23/21 — cặp Hương/Huyền giữ Chờ Q-15) và chỉ để Chờ Q-13(a) cho câu "ví dụ HTK:134 có thật không"; hoặc sửa ma trận thành "Phủ một phần" |
| SF-2 | low | [063] `TC:95`, [064] `TC:96`, [068] `TC:100` (thiếu GA-06); [037] `TC:67` (thiếu GA-04) | Precondition của [063]/[064]/[068] "có trong tập hợp lệ của cả hai màn (đối chiếu baseline)" là cách hiểu GA-06 nhưng Trace không ghi, trong khi 15 case khác ghi. [037] liệt kê "Nguyễn Thị Hải Yến, Lê Hải Yên, Trần Hải Yến Nhi" theo thứ tự — thứ tự Yến trước Yên dựa GA-04 | Thêm `GA-06` vào Trace [063], [064], [068]; thêm `GA-04` vào Trace [037] hoặc ghi "thứ tự hai hồ sơ đầu kiểm ở [052]" |
| SF-3 | low | `TC:203` (Q-17 liệt kê 9 case) so với `TC:309` (Quy ước 6 liệt kê 9 + 7 case khác); [078] `TC:112`, [083] `TC:119`, [126] `TC:178` (Precondition "sắp xếp A–Z theo tên"); [125] `TC:176` ("số dòng/trang = 10") | Giả định "có lựa chọn A–Z theo tên" và "có giá trị số dòng 10" dùng ở 4 case không nằm trong danh sách Q-17 lẫn Quy ước 6; danh sách Q-17 (9) ≠ Quy ước 6 (16) | Đồng bộ một danh sách (cả bảng Q-17 và intake §14) gồm [071]-[073], [078], [081]-[084], [086]-[088], [090], [096], [105], [107], [119], [121], [123], [125], [126]; [083] thêm Note "giả định Q-17" |
| SF-4 | low | [046]/[047]/[048] `TC:77-79`, [056]/[057]/[058] `TC:87-89`, [060] `TC:91` | Mỗi case là tập con khẳng định của [045] / [055] / [019] (cùng lượt tìm "Yến" / "Đạt"); [060] bước 5 lặp "datminh < datvan" của [019] bước 3 | Giữ được nhờ "Fail chỉ đúng quy tắc" nhưng nên ghi vào Note "chạy chung một lượt với [045]/[055], không tính thêm lượt" hoặc gộp [046]-[048] thành vế của [045]; [060] bỏ vế datminh < datvan (giữ vế mức 1 → mức 5 + Chờ Q-06(b)) |
| SF-5 | low | [126] `TC:178` (bước 3), [125] `TC:176` (bước 3) | Hai case nhóm B có Expected khẳng định như requirement (không "ĐO & GHI"): [126] bước 3 "Trang 1 bắt đầu bằng Võ Thành Nam → …" là AC-10 đã có ở [078]/[079]; [125] bước 3 "Hiển thị báo lỗi (theo BR-07)" đã có ở [105]. Theo brief §4, nhóm B chỉ đo | Đổi sang "ĐO & GHI: trang 1 có đúng thứ tự như [078] không" hoặc bỏ vế khẳng định, giữ thời gian/đo |
| SF-6 | low | [062] `TC:93` | Q-04(c) nêu "đúng dấu ở từ đầu, sai ở từ cuối"; case tự thừa nhận "với seed hiện tại chưa tạo khác biệt quan sát được" (hai cách tính cùng cho Yên trước Yến) — nên [062] thực chất lặp [052] ngược chiều, không đo được vế (c) | Ghi Note "vế (c) chưa quan sát được, cần seed phân biệt; hiện kiểm đối xứng với [052]" hoặc đề xuất seed mới (vd hồ sơ khớp "Hải" đúng dấu + từ cuối khác dấu và hồ sơ ngược lại, với từ khóa 2 từ) vào mục "Đề xuất bổ sung seed" |
| SF-7 | low | `TC:333-338` (ràng buộc seed), `TC:327-328` (ĐX5/ĐX6) | Xem §3.3: ĐX5/ĐX6 họ "Hoa" làm từ khóa `Hòa` khớp thêm Hoàng Thị Lan, Vũ Hoài Nam; `hoa` chưa trong danh sách tiền tố đã dùng | Thêm `hoa` vào danh sách cần rà; Expected case tương lai ghi tương đối |

## 6. Nit

| # | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- |
| N-1 | `TC:207` (Q-21 liệt kê [102], [103]); [103] `TC:142` | [103] (từ khóa cũ thành công về muộn, từ khóa mới lỗi) không phụ thuộc cách đọc của Q-21 (phản hồi **lỗi** cũ), Note không nhắc Q-21 | Bỏ [103] khỏi cột "Case liên quan" của Q-21 hoặc thêm Q-21 vào Note |
| N-2 | `TP:6` (status Draft), `TP:121`, `TP:155`, `TP:163-171` (trỏ `HRM-TIM-KIEM-NHAN-SU-P<n>.md`, dải ID 001-260, "~127" nhưng chưa nhắc Q-14…Q-21); intake front matter | TP/intake chưa cập nhật sau bước gộp (file gộp, ID 001-127, Q-14…21) | Cập nhật khi có dịp (không đổi ID/thống kê) |
| N-3 | `TC:217` ("❓ Cần chốt 18") | 7 case A có `❓ Giả định … Q-17` không tính vào 18 nhưng cũng mang ký hiệu ❓; dễ nhầm khi đếm | Thêm dòng chú: "+7 case ❓ Giả định Q-17 (khẳng định, không Chờ)" |
| N-4 | [108]/[109]/[110] `TC:157-159` | Ba case cùng khung 3 bước, chỉ khác ký tự (phần trăm / gạch dưới / gạch chéo ngược) | Giữ (mỗi ký tự là rủi ro khác), nhưng có thể gộp thành một case 3 dữ liệu như [006]/[030] nếu muốn gọn |

## 7. Ảnh hưởng chéo

Không có (intake §4A đã rà: không có spec HRM Danh sách nhân sự / Nghỉ phép nhân sự trong `tailieu/`, không case hiện có bị ảnh hưởng). Không sửa file feature khác.

## 8. Việc cho orchestrator / wiki-logger

- Không loop-back: `nextAction: continue-to-qa-wiki-logger`. Khuyến nghị gọi lại qa-test-case-writer một lượt ngắn để áp MF-1 (đổi 4 vế Expected + Q-15), MF-3 (thêm 3 dòng Evidence), SF-1, SF-2; MF-2 cần Hồng/orchestrator duyệt seed SD-ĐX2…6 trước.
- Gửi BA cùng Q-01…Q-13: Q-15 nên hỏi gộp "chuẩn A–Z: chữ cái có dấu (ă â đ ê ô ơ ư) là chữ riêng hay xét sau chữ gốc" — một câu quyết định cả Hương/Huyền lẫn Dương/Đào.
- Q-14 (hiển thị mã/email trên thẻ), Q-18 (seed ĐX1), Q-06(a) (nghĩa "trùng tên") gửi Dev/BA cùng đợt để chạy được [010], [017], [018], [058], [091], [118].
- Case có điều kiện seed không chạy được ngay: [022] (SD-19 nếu có), [032] (SD-24), [117] (SD-50), [118] (SD-ĐX1).
