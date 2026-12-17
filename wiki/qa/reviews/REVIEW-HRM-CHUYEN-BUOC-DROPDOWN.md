# REVIEW — HRM-CHUYEN-BUOC-DROPDOWN Chuyển bước tác vụ bằng dropdown, CR-QLCV-08 (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-17 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator` đợt 1) |
| Mode | design, shift-left (chưa execute: không có test run / defect). `defectQuality` và `automationStability` = n/a, loại khỏi avg |
| Nguồn (AC-source) | `tailieu/outline-2026-12-17/[HRM][Dự án][CR]_Chuyển bước tác vụ bằng dropdown.md` (trích `HCB:<dòng>`), đọc đủ dòng 1-144: BR-01…05 `HCB:49-87`, AC-01…09 + AC-11…13 `HCB:93-104` (không có AC-10), Scope `HCB:27-37`. Case chéo H2 đối chiếu `HMT:` ở file `[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md` |
| Artifact | `wiki/qa/test-cases/HRM-CHUYEN-BUOC-DROPDOWN.md` (235 dòng; 88 case = A 74 / B 14), `wiki/qa/test-plans/TP-HRM-CHUYEN-BUOC-DROPDOWN.md`, `wiki/qa/intake/INTAKE-HRM-CHUYEN-BUOC-DROPDOWN.md`, `wiki/qa/test-cases/_parts-HRM-CHUYEN-BUOC-DROPDOWN/ID-MAP.md`, brief `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (§4, §5, §7), skill `qa-test-case-writing`, `wiki/SCORING.md` |
| Quyết định coi là đã chốt (Hồng 17/12) | shift-left Phase 2-3; duyệt hết GA-01…GA-11; hard gate security-test giữ theo intake; Q chặn cục bộ ghi `Chờ Q-nn` |

Phương pháp: (1) script máy (`python3 -I`) parse 88 dòng case: đủ 15 ô/dòng, ID 001-088 liên tục không trùng không hụt, Error Code trống 88/88, mọi `GA-nn` nhắc ở Precondition/Steps/Expected/Note đều có ở Trace (0 lệch), Expected đánh số tăng dần và không vượt số bước (0 lệch), 0 `ĐO & GHI` ở nhóm A, 88/88 có `Evidence:` ở Note; (2) đối chiếu toàn bộ trích dẫn `HCB:<dòng> "…"` và `HMT:<dòng> "…"` ở Note với đúng dòng nguồn: khớp hết (1 dòng khác hoa/thường [CBDD_025] `HCB:96`, lành tính); (3) grep payload (thẻ script, câu SQL, JSON, token, mật khẩu): 0 kết quả; (4) đếm lại Manual test, Thống kê, 2 ma trận; (5) đọc tay từng case so với AC/BR và danh sách vế BR không AC (INTAKE §2.2, 13 vế).

## 1. Kết luận

**Total 91.33/100 · gate: pass · 0 critical / 0 high · 0 must-fix · 7 should-fix (1 medium, 4 low, 2 nit).**

Điểm mạnh (tự đếm, không tin số trong file):
- Trace thật: 0 `no-such-ac`. Mã BR-01…05 / AC-01…09, 11…13 / CR-01…03 là mã gốc `HCB:43-104`; vế `BR-04.1…04.4` do QA tách từ `HCB:76-79`, đã khai ở `HRM-CHUYEN-BUOC-DROPDOWN.md:14` (dòng "Trục trace"), cột Trace luôn ghi `BR-04`. Không bịa AC-10 (`HCB:101→102`), GA-01 ở [CBDD_010].
- Hard gate security-test phủ đủ cả hai chân: (a) ẩn theo quyền: [CBDD_025] U-PART Sidebar (`:55`), [CBDD_026] Modal + Toàn màn hình (`:56`), [CBDD_027] duyệt ↑↓ không dừng ở dòng ẩn (`:57`), [CBDD_021] U-NONE (`:50`), đối chứng [CBDD_022] (`:52`); (b) kiểm quyền phía hệ thống: [CBDD_028] U-PART (`:58`), [CBDD_029] U-NONE (`:59`) gọi thẳng không qua giao diện, [CBDD_052] thu hồi quyền giữa chừng hai phiên (`:88`), [CBDD_053] (`:89`), nhóm B [CBDD_088] (`:136`). Case bảo mật mô tả bằng lời, 0 payload.
- Phân biệt đúng chiều AC-04 (ẩn) / AC-11 (vẫn hiện, báo khi chọn): [CBDD_023]/[024] (`:53`, `:54`) kiểm vế "vẫn hiện" (`HCB:69`), [CBDD_054]/[055] (`:91`, `:92`) kiểm hộp "Chưa thể …" (`HCB:77`, `HCB:102`).
- Vế BR không có AC nằm đúng nhóm A, Expected đúng chữ: nút có viền + 4 phần tử [002]/[003] (`HCB:51-52`), "Bất kỳ bước nào" [009] (`HCB:58`), trùng đích [017] (`HCB:59`), cuộn trong dropdown [012] (`HCB:62`), đè nội dung + làm nổi [013]/[014] (`HCB:111-112`), kiểm quyền hệ thống [028]/[029]/[052], không đổi dạng/tab/nội dung nhập [048]/[049] (`HCB:81`), đóng 3 cách [038]/[046]/[047] (`HCB:82`), lịch sử 4 trường [040]/[061] (`HCB:79`), tự động hoá [050]/[051] (`HCB:79`), tên accessible [070] (`HCB:87`), tên bước/loại bước đổi [044]. 13/13 vế có case.
- Quy ước Chờ: 5 case nhóm A có `Chờ Q` ([039] Q-02, [050]/[051] Q-10, [052] Q-03 một phần, [053] Q-03) đều có Note "KHÔNG tính phủ"; 13 case B Chờ ĐO & GHI; ma trận không tính các case này vào "Đã phủ" (AC-05 vẫn có [038], [040]-[043]; BR-04.4 tự động hoá ghi "Chưa phủ"). Không có Q chặn toàn cục nên không Chờ hàng loạt.
- Số liệu: Manual test 88/88 mỗi Round; Thống kê A 74 (Positive 35, Negative 7, Edge 14, UI 12, Security 6), B 14 (Edge 12, UI 1, Security 1), A Chờ 5 / B Chờ 13 (+[087] không Chờ nhưng không tính phủ) — đếm lại bằng script đều khớp. Hai ma trận BR (15 dòng) / AC (14 dòng) khớp Trace thực.
- Không độn: các cặp gần nhau ([030]-[032] vs [042]/[043] vs [041]; [023]/[024] vs [054]/[055]; [046]/[047] vs [068]; [034]-[036] vs [037]) đều có lý do riêng, đã ghi ở `ID-MAP.md` (mục "Rà trùng").

## 2. Anti-hallucination

- **① Faithfulness = 4.** Không bịa AC/BR, 0 out-of-spec ở nhóm A. Trừ 1 vì [CBDD_085] (`:133`) và [CBDD_086] (`:134`) ở nhóm B nhưng Expected khẳng định "Tác vụ giữ nguyên bước / thẻ ở cột cũ, lịch sử không có dòng chuyển bước" như kết quả pass (khác với các case B còn lại 100% `ĐO & GHI`); xem SF-1.
- **② Attribution = 5.** 88/88 case có `Evidence:` ở Note (no-evidence-plan = 0); mọi case A có `Nguồn: HCB:<dòng>` khớp nguyên văn; mọi finding dưới đây gắn file:line đã verify trên disk. Không có run nên không có `pass-without-evidence`.
- **⑤ Contradiction = 5.** Không case nào trái chữ AC/BR/GA; không mâu thuẫn giữa plan, intake, case (thứ tự kiểm quyền → yêu cầu → câu hỏi → chuyển ở [054]-[057] khớp `HCB:76-79`; thứ tự thẻ Modal / Toàn màn hình / Sidebar `HMT:82` đúng ở `HRM-CHUYEN-BUOC-DROPDOWN.md:225`). Chưa có run nên không có flaky / defect-run-mismatch.
- **Subtotal = 4 + 5 + 5 = 14 / 15.**

## 3. Chất lượng

| Dim | Điểm | Căn cứ |
| --- | ---: | --- |
| acCoverage | 5 | 12/12 AC (AC-01…09, AC-11…13) có ≥ 1 case nhóm A không Chờ: AC-01 [001]; AC-02 [006]-[008], [016], [018]; AC-03 [010], [011], [019], [020]; AC-04 [022], [025]-[029]; AC-05 [038], [040]-[043]; AC-06 [015], [021]; AC-07 [026], [030]-[033], [042], [043], [048], [049], [069], [074]; AC-08 [066]-[069]; AC-09 [034]-[037]; AC-11 [023], [024], [045], [054], [064]; AC-12 [049], [058]-[062], [065]; AC-13 [063]-[065] = 100%. 5/5 BR, 3/3 CR có case |
| caseCompleteness | 4 | Phần lớn AC đủ Happy + Edge + Negative (AC-02, 03, 04, 07, 08, 11, 12). Còn mỏng: AC-01 chỉ [001] (Happy), Edge ở [004]/[005] trace BR-01; AC-06 có Happy + Edge nhưng không có Error; AC-09 chỉ Happy theo viewport × dạng mở; AC-05/AC-13 thiếu Error ngoài kịch bản thu hồi quyền. Phần lớn do tài liệu không nêu hành vi lỗi, nên chỉ trừ 1 |
| defectQuality | n/a | design mode |
| automationStability | n/a | chưa cấu hình automation |

avg quality (bỏ n/a) = (5 + 4) / 2 = 4.5.

## 4. Điểm

```yaml
score:
  antiHallucination: { faithfulness: 4, attribution: 5, contradiction: 5, subtotal: 14 }
  quality: { acCoverage: 5, caseCompleteness: 4, defectQuality: n/a, automationStability: n/a }
  total: 91.33        # = 40*(14/15) + 60*(4.5/5) = 37.333 + 54.000
  gate: pass
  weakDim: []
```

Gate: không critical/high, ⑤ = 5, ② không có `pass-without-evidence`, total 91.33 ≥ 85 → **pass**. nextAction: `continue-to-qa-wiki-logger`.

## 5. Must-fix

Không có.

## 6. Should-fix

| ID | Mức | Case · dòng | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-1 | medium (faithfulness, B-assert) | [CBDD_085] `HRM-CHUYEN-BUOC-DROPDOWN.md:133`, [CBDD_086] `:134` | Nhóm B nhưng Expected khẳng định (bước 4, 5 của [085]; bước 4 của [086]) "Tác vụ giữ nguyên bước … Thẻ ở cột cũ, lịch sử không có dòng chuyển bước" theo GA-09 (đã duyệt) trong khi đầu mục B ghi "Kỳ vọng không phải tiêu chí pass" (`:119`). Đây là vế phân quyền của đường kéo thả (`HCB:23`, `HCB:73`, `HCB:104`) thuộc hard gate security-test, nên không nên nằm ngoài độ phủ | Tách vế "giữ nguyên bước / lịch sử không đổi" sang case nhóm A, Trace `BR-04 · AC-13 · GA-09`; giữ ở B chỉ phần "chặn kéo hay thả rồi báo + nguyên văn thông báo" (`ĐO & GHI`, Chờ Q-15). Hoặc giữ B nhưng đổi Expected các bước đó thành `ĐO & GHI` |
| SF-2 | low (consistency / security) | [CBDD_020] `:49` | Expected cho U-NONE ("không thuộc nhóm nào / chỉ xem", TP §3, `TP-HRM-CHUYEN-BUOC-DROPDOWN.md` bảng tài khoản) thấy đủ n−1 dòng "Chuyển sang …" ở DA-B (theo GA-04). Cùng U-NONE ở DA-A chỉ thấy "Không có bước để chuyển" ([CBDD_021] `:50`); người chỉ xem thấy đủ lựa chọn có thể bị đọc là rò quyền nếu GA-04 hiểu sai | Ghi rõ ở Data/Precondition: ở DA-B U-NONE là thành viên có quyền chuyển (không có nhóm quyền để lọc, GA-04); hoặc bỏ U-NONE khỏi [020] và hỏi BA ở Q-06 (b) trước khi chạy |
| SF-3 | low | [CBDD_027] `:57` | Bước 3 "Nhấn ↓ liên tiếp K lần … đi qua đúng K dòng" ngầm cho rằng danh sách mở chưa có dòng nào nổi và không quay vòng; hai điều này là Q-16 (`INTAKE:138`), chưa chốt | Thêm điều kiện đầu "chưa có dòng nào được làm nổi khi vừa mở" và bỏ vế "đúng K lần" thay bằng "không có lượt nào dừng ở nhãn CB-QUYEN"; phần quay vòng để [CBDD_082] |
| SF-4 | low | [CBDD_034] `:66` | Data cần "ảnh chụp màn hình bản trước CR do Dev / PO cung cấp" để so "vùng nội dung ≥ vùng khi còn nút cũ" (GA-07); mục này không có trong Q-07 / TP §3 (grep 0 kết quả trong `INTAKE-…md` và `TP-…md`) | Thêm vào Q-07 + seed TP: ảnh bản trước CR (hoặc bản build cũ) cho 1366×768; nếu không có thì đổi Expected còn "ba tab thấy ngay dưới đầu một hàng" |
| SF-5 | low | [CBDD_023] `:53`, [CBDD_024] `:54` | Expected "không ẩn, không mờ" — `HCB:69` chỉ nói "vẫn hiện trong danh sách", chữ "không mờ" suy từ `HCB:16`/`HCB:44` (hiện trạng cũ mờ), không phải điều khoản của bước mới | Bỏ "không mờ" hoặc ghi nguồn `HCB:44`; Expected chính: có dòng CB-REQ-ASG / CB-REQ-CL trong danh sách |
| SF-6 | nit | Q-19 (`INTAKE-…md:212`), [CBDD_022] `:52` | (a) Q-19 (người thuộc nhiều nhóm) chưa có case, là điểm rò quyền nhạy với security-test; đã khai "chưa có case" nhưng nên đánh dấu rõ trong Thống kê `HRM-CHUYEN-BUOC-DROPDOWN.md:175`. (b) [022] Expected bước 3 chỉ "N dòng" (đối chứng), không tự kiểm gì ngoài bước 4 | (a) Thêm U-MULTI vào seed khi BA trả lời Q-19; (b) giữ vì [025] phụ thuộc, nhưng ghi "đối chứng cho [025]" ở Note |
| SF-7 | nit | `INTAKE-…md:10`, `:103`; `TP-…md:6`, `:94`; `HRM-CHUYEN-BUOC-DROPDOWN.md:225` | Tồn đọng không ảnh hưởng điểm: intake `status: high-risk-pending-confirmation` và TP `status: Draft` còn nguyên dù Hồng đã chốt 17/12; TP ước Chờ ≈ 16 (thực 18); dòng "Dạng mở" (`:225`) chưa nhắc lựa chọn dạng mở **được lưu trên trình duyệt** (`HMT:54-55`) nên sau [004], [033], [072]-[074] các case "mở ở Sidebar" cần đặt lại dạng | Cập nhật status khi wiki-logger chạy; thêm vào Quy ước dữ liệu: "đầu mỗi case đặt lại dạng mở về Sidebar" |

## 7. Ghi chú

- Q chặn cục bộ: Q-02 ([039]), Q-03 ([052] một phần, [053]), Q-10 ([050], [051]); Q-07 (dữ liệu seed) chặn khi chạy. Chưa có trả lời BA, các case đó không tính phủ. Q-01 (thiếu AC-10, hai câu cụt `HCB:60`, `HCB:136`, trạng thái Draft) vẫn mở, GA-01 xử lý tạm.
- Phụ thuộc chéo H2: [CBDD_072]-[074] dùng đúng `HMT:40`, `HMT:54-55`, `HMT:62`, `HMT:74-75`, `HMT:77`, `HMT:82`; 0 case hiện có bị ảnh hưởng (INTAKE §7).
- Phase 4/5 bỏ qua (chưa cấu hình automation), `automationStability` = n/a. Note "nên tự động hoá" chỉ là đánh dấu cho Phase sau.
- SF-1 nên sửa trước khi execute (liên quan hard gate); không cần loop-back vì không chạm điều kiện chặn của SCORING.
