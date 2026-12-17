# REVIEW — HRM-MO-TAC-VU-3-DANG Mở tác vụ theo 3 dạng hiển thị, CR-QLCV-03 (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-17 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator` đợt 1) |
| Mode | design, shift-left (chưa execute: không có test run / defect). `defectQuality` và `automationStability` = n/a, loại khỏi avg |
| Nguồn (AC-source) | `tailieu/outline-2026-12-17/[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md` (trích `HMT:<dòng>`), đọc toàn bộ: BR-01…03 `HMT:45-64`, AC-01…09 `HMT:70-78`, UI `HMT:82-85`, Scope `HMT:25-33`. `HCB:81` đối chiếu từ file H1 |
| Artifact | `wiki/qa/test-cases/HRM-MO-TAC-VU-3-DANG.md` (180 dòng; 51 case = A 43 / B 8), `wiki/qa/test-plans/TP-HRM-MO-TAC-VU-3-DANG.md`, `wiki/qa/intake/INTAKE-HRM-MO-TAC-VU-3-DANG.md`, brief `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (§4, §5, §7), skill `qa-test-case-writing`, `wiki/SCORING.md` |
| Quyết định coi là đã chốt (Hồng 17/12) | shift-left Phase 2-3; duyệt hết GA-01…GA-06; H2 thêm a11y tối đa 2 case nhóm B; H2 không có hard gate |

Phương pháp: (1) script máy (`python3 -I`) parse cả 51 dòng case: 15 ô/dòng, ID 001-051 liên tục không trùng, Round đều `Todo`, Error Code/Date/Tester trống, mọi số trong Expected có trong Steps, 0 `ĐO & GHI` ở nhóm A, mọi `GA-nn` nhắc ở Note/Expected đều có ở Trace, nhãn `Chờ Q` ↔ "KHÔNG tính phủ" khớp 1-1 ở nhóm A; (2) đối chiếu 34/34 trích dẫn `HMT:<dòng> "…"` khớp nguyên văn đúng dòng nguồn; (3) đọc tay từng case so với AC/BR; (4) đếm lại Thống kê và 2 ma trận.

## 1. Kết luận

**Total 88.67/100 · gate: pass · 0 critical / 0 high · 0 must-fix · 7 should-fix (2 medium, 3 low, 2 nit).**

Điểm mạnh (tự đếm, không tin số trong file):
- Trace thật: 0 `no-such-ac`, 0 `out-of-spec-case`. Mã BR-01…03 / AC-01…09 là mã gốc `HMT:45-78`; vế a/b/c/d và `BR-04` (`HMT:82-85`) do QA đánh, đã khai ở dòng `Trục trace` (`HRM-MO-TAC-VU-3-DANG.md:12`) và khớp INTAKE §2.1 (15 vế).
- Vế BR không có AC nằm đúng nhóm A, Expected đúng chữ: BR-01b [MTVD_009] (`HMT:48`), BR-02d [MTVD_026]-[028] (`HMT:57`), BR-02e [MTVD_029] (`HMT:58`), BR-04a [MTVD_012] (`HMT:82`), BR-04c [MTVD_014] (`HMT:85`), vế "dữ liệu đã lưu" BR-03a [MTVD_036] (`HMT:62`).
- Quy ước Chờ đúng: 4 case nhóm A `Chờ Q` ([030], [031] Q-02; [042], [043] Q-04) đều có Note "KHÔNG tính phủ"; không đánh Chờ hàng loạt. Ma trận không tính 4 case này vào "Đã phủ" (BR-02a vẫn có [015]-[017]; BR-03b có [038]-[040]; AC-09 có [038]-[041]).
- GA: [001], [010], [011], [020]-[028], [030], [031], [037] đều có `GA-nn` ở Trace; Expected viết khẳng định theo GA (trừ case Chờ Q-02 có nhãn `[giả định GA-02]`, đúng §4 skill).
- Nhóm B: 8 case, Expected 100% `ĐO & GHI`; a11y đúng 2 ([050], [051]) theo quyết định Hồng; không payload (case lỗi lưu dùng "Popup", chuỗi rỗng, chuỗi chữ-ký hiệu ngẫu nhiên, mô tả bằng lời).
- Số liệu: Manual test 51/51 mỗi Round; Thống kê A 43 (Positive 24, Negative 7, Edge 9, UI 3), B 8 (Edge 6, UI 2), `Cần chốt` A 4 / B 4 — đếm lại đều khớp. Ma trận BR (15 dòng) và AC (9 dòng) khớp Trace thực.

## 2. Anti-hallucination

- **① Faithfulness = 4.** Không bịa AC/BR. Trừ 1 vì [MTVD_038]/[039]/[040] (nhóm A) khẳng định "bộ lọc và cột thu gọn giống bước 1" trong khi `HMT:63`/`HMT:78` chỉ nói "đúng dự án và chế độ xem trước đó" và Q-04 (INTAKE:144, "chế độ xem gồm những gì") chưa chốt, không có GA phủ vế này (SF-1).
- **② Attribution = 4.** Mọi case A có `Nguồn: HMT:<dòng>` (34/34 trích khớp), mọi finding dưới đây gắn file:line và đã verify trên disk. Trừ 1 vì no-evidence-plan: 39/43 case nhóm A không có `Evidence:` ở Note (chỉ [012], [013], [014], [036]); TP §3 (`TP:52`) có quy tắc evidence chung nhưng định nghĩa design-mode cần field ở từng case (SF-2).
- **⑤ Contradiction = 5.** Không case nào trái chữ AC/BR; không mâu thuẫn giữa plan, intake, case (thứ tự thẻ Modal → Toàn màn hình → Sidebar `HMT:82` đúng ở [012]; thứ tự liệt kê Sidebar/Modal/Toàn màn hình ở scope không bị nhầm). Không có run nên không có flaky / defect-run-mismatch.
- **Subtotal = 4 + 4 + 5 = 13 / 15.**

## 3. Chất lượng

| Dim | Điểm | Căn cứ |
| --- | ---: | --- |
| acCoverage | 5 | 9/9 AC có ≥ 1 case nhóm A không Chờ (AC-01: [001][002][010][013]; AC-02: [003]; AC-03: [004]; AC-04: [005][006]; AC-05: [015]; AC-06: [018]; AC-07: [021]-[025]; AC-08: [032]-[035]; AC-09: [038]-[041]) = 100%. 15/15 vế BR có case |
| caseCompleteness | 4 | AC-07, AC-08, AC-09 đủ Happy + Edge; AC-02/03/04 chỉ Happy, AC-05/06 gần như chỉ Happy; hầu hết AC thiếu lớp Error (một phần vì là chuyển đổi UI thuần). Chi tiết SF-5 |
| defectQuality | n/a | design mode |
| automationStability | n/a | chưa cấu hình automation |

avg quality (bỏ n/a) = (5 + 4) / 2 = 4.5.

## 4. Điểm

```yaml
score:
  antiHallucination: { faithfulness: 4, attribution: 4, contradiction: 5, subtotal: 13 }
  quality: { acCoverage: 5, caseCompleteness: 4, defectQuality: n/a, automationStability: n/a }
  total: 88.67        # = 40*(13/15) + 60*(4.5/5) = 34.667 + 54.000
  gate: pass
  weakDim: []
```

Gate: không critical/high, ⑤ = 5, ② không có `pass-without-evidence`, total 88.67 ≥ 85 → **pass**. nextAction: `continue-to-qa-wiki-logger`.

## 5. Must-fix

Không có.

## 6. Should-fix

| ID | Mức | Case · dòng | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-1 | medium (faithfulness, `out-of-spec` một phần) | [MTVD_038] `HRM-MO-TAC-VU-3-DANG.md:79`, [MTVD_039] `:80`, [MTVD_040] `:81` | Expected nhóm A khẳng định giữ "bộ lọc" và "cột thu gọn" sau khi đóng. `HMT:63` / `HMT:78` chỉ có "đúng dự án và chế độ xem trước đó"; Q-04 hỏi đúng điểm này (INTAKE:144), không có GA. Trái §4 brief (nhóm A đúng chữ tài liệu, phần phụ thuộc Q thì Chờ/nhóm B) | Giữ ở A: đúng dự án A + đúng chế độ Kanban/Danh sách. Tách vế bộ lọc / cột thu gọn sang `ĐO & GHI` (nhóm B) hoặc ghi `Chờ Q-04` + "KHÔNG tính phủ" cho riêng vế đó; hoặc xin Hồng duyệt GA mới "chế độ xem gồm bộ lọc và cột thu gọn" rồi ghi GA ở Trace |
| SF-2 | medium (`no-evidence-plan`) | 39 case A trừ [012] `:43`, [013] `:45`, [014] `:47`, [036] `:76` | Note không có `Evidence:` | Thêm `Evidence:` tối thiểu cho case có trạng thái nhìn thấy (screenshot dạng + menu đánh dấu), log DevTools cho nhóm [021]-[028] |
| SF-3 | low (độn case) | [MTVD_041] `:83` ≈ [016] `:50` ≈ [040] `:81` bước 3-5; [MTVD_023] `:59` ≈ [021] `:57` | [041] và [016] cùng luồng "Toàn màn hình → đóng → mở tác vụ khác vẫn Toàn màn hình"; [040] đã kiểm BR-03c ("lựa chọn vẫn được lưu"). [023] Data là chuỗi lạ ngoài 3 lựa chọn, cùng lớp tương đương với "Popup" ở [021] (INTAKE Q-05 phân "chuỗi hỏng" nghĩa là lỗi parse, Data hiện không thể hiện điều đó) | Gộp/bỏ [041] hoặc đổi thành "đóng-mở 3 lần ở Modal" có lý do khác; [023] đổi Data thành giá trị lỗi định dạng (vd chuỗi có dấu ngoặc dở dang mô tả bằng lời, không payload) hoặc bỏ |
| SF-4 | low | [MTVD_033] `:73`, [MTVD_034] `:74` | Expected bước 4 có điều kiện "(mở lại tab nếu giao diện đang ở tab khác)": không kiểm chứng rõ, phụ thuộc GA-05 nhưng Trace không có GA-05 | Thêm bước bấm tab chứa ô nhập rồi mới kiểm; hoặc thêm GA-05 vào Trace |
| SF-5 | low (`missing-case-class`) | AC-02/03/04 (`:31`-`:34`); AC-05/06/08/09 | Chỉ Happy, khai thác hầu hết ở chế độ Danh sách; thiếu Edge (đổi dạng khi mở từ Kanban; mở tác vụ có nội dung dài) và Error cho AC-05/06/08/09 | Thêm tối đa 2-3 case Edge có lý do riêng (vd [004]/[005] biến thể Kanban, AC-08 đổi dạng khi tab Bình luận có nội dung chưa gửi dài). Không độn |
| SF-6 | nit | TP `TP-HRM-MO-TAC-VU-3-DANG.md:78`, `:82` vs case | Plan dành A `001-045` / B `046-055`, thực tế A `001-043` / B `044-051` (51 case, ngoài ước 41-49); chỉ ghi ở Lịch sử `HRM-MO-TAC-VU-3-DANG.md:179` | Ghi chú sau trong TP khi sửa tiếp; không cần sửa ID |
| SF-7 | nit | Nhóm B `:94`-`:101`; [MTVD_019] `:54`; [MTVD_014] `:47` | Note nhóm B không có `Loại: QA bổ sung` (skill §3.6; hiện `Loại: exploratory`/`a11y`); [019] Data "một trang bất kỳ của module Nhân sự" chưa cụ thể; [014] Expected chép "rõ ràng" (đúng chữ nguồn nhưng khó kiểm) | Thêm `Loại: QA bổ sung`; nêu tên trang cụ thể; ghi tiêu chí thấy được (nút "Đóng"/mũi tên quay lại hiển thị) |

## 7. Ghi chú

- 0 case hiện có bị ảnh hưởng (INTAKE §6 X-4); phụ thuộc duy nhất H1 (X-1): tên tab Tổng quan / Checklist / Bình luận dùng ở [037] khớp `HCB:15`, `HCB:93`; "giữ tab đang xem" `HCB:81`.
- Q chặn cục bộ: Q-02 ([030], [031]), Q-04 ([042], [043]); chưa có câu trả lời BA, các case đó không tính phủ.
- Không dùng làm điều kiện gate: SF-1/SF-2 nên sửa trước khi execute; không cần loop-back.
