# REVIEW-CR-RESPONSIVE-HOI-THOAI (RPHT) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-CR-RESPONSIVE-HOI-THOAI.md` + `wiki/qa/test-cases/CR-RESPONSIVE-HOI-THOAI.md` (213 case = A 180 / B 33, mã RPHT, gộp từ 7 part, ID-MAP `wiki/qa/test-cases/_parts-CR-RESPONSIVE-HOI-THOAI/ID-MAP.md`) + `wiki/qa/intake/INTAKE-CR-RESPONSIVE-HOI-THOAI.md` (mục 10 "Q bổ sung từ Phase 3" Q-17…Q-24). Nguồn: `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại.md` (168 dòng, Approved, tiền tố `ZRP:`).
- Mode: design · shift-left · loopIteration 0 · lane normal (không hard gate) · reviewer: qa-reviewer · 2026-12-18 · read-only (không sửa case / plan / intake). Chuẩn chấm: brief `OUTLINE-1712/_brief-orchestrator.md` §4–§8, `wiki/SCORING.md` (gồm quy tắc acCoverage HB-064), skill `qa-test-case-writing`. 12 mục "Planner TP" đã biết ở `_notes-dot3-gop.md` mục "GỘP Z01" chỉ ghi nhận, không trừ điểm; mặc định D1–D5 là CẦN Hồng quyết (chưa chốt), không tính là lỗi.
- Kết quả: **gate pass, total 91.33 (headline) / 85.33 (đếm nghiêm)** — cả hai cùng phía ngưỡng 85; 0 critical / high; **0 must-fix**; 5 should-fix; 6 nit.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 4     # ① 180/180 case A trace mã gốc có thật (CR-01/02, BR-01…20, AC-01…31, §4.1/§6.1/§6.3), 0 no-such-ac, 0 out-of-spec thật; trừ 1 vì 5 case nhóm B Positive ([204]–[206], [211], [212]) có Expected khẳng định (SF-3) và [154] Chờ thừa (SF-1)
    attribution: 5      # ② 180/180 case A có `Evidence:`; mọi nhãn "ZRP:<dòng> (BR/AC-nn)" khớp đúng dòng (script, 0 sai); NRTK/G036/ZDD/ZNG/G011 trích đúng dòng (đã mở đối chiếu); mọi finding dưới đây gắn dòng file
    contradiction: 5    # ⑤ 0 Expected trái ZRP; mọi mốc zoom tính lại đúng (1219,2 / 1219,33 / 879,2 / 879,33 / 866,67 / 1745,45 / 1097,14…); GA dùng chỉ GA-01…07 (đã Hồng duyệt)
    subtotal: 14
  quality:
    acCoverage: 5       # headline: 30/30 sau khi loại AC-11 (chỉ Chờ Q-02, HB-064). Đếm nghiêm: 30/31 = 96.8% -> 4
    caseCompleteness: 4 # Happy/Edge/Negative đủ ở hầu hết AC; AC-07, AC-08, AC-14, AC-24 chỉ Positive (biên 880/879 nằm trong bước của case); AC-11 chỉ Chờ
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 91.33          # 40*(14/15) + 60*(4.5/5) = 37.33 + 54.00   (đếm nghiêm: 40*(14/15) + 60*(4/5) = 85.33)
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # SF-1…SF-3 nên vá trước khi chạy thực thi; không cần loop-back
```

Ghi chú gate: không critical/high; ⑤ = 5; không finding thiếu evidence; total >= 85 ở cả hai cách đếm → pass.

**acCoverage — minh bạch HB-064.**
- AC loại khỏi mẫu số (headline): **AC-11** — Q-02 ("đóng cuộc hội thoại bằng thao tác hiện tại" là thao tác nào); case `Chờ`: [RPHT_014] `:47`, [RPHT_015] `:48`; hai case đã viết đủ bước + dữ liệu (b3 "thao tác đóng hội thoại hiện có của build (ghi vào Data)"), Expected phần phụ thuộc Q ghi `Chờ Q-02`, Note "KHÔNG tính phủ" → đủ điều kiện loại.
- **Hai số:** headline 30/30 = 100% (acCoverage 5, total 91.33); đếm nghiêm 30/31 = 96.8% (acCoverage 4, total 85.33). Cùng phía ngưỡng gate 85 (nhưng chỉ cách 0,33 điểm — nếu có thêm 1 SF rơi vào trừ điểm thì phía nghiêm xuống dưới 85; nên vá SF-1…SF-3).
- Độ nhạy theo quyết định chưa chốt: nếu Hồng chọn D2 = "Chờ cả 5 mức zoom" thì AC-31 cũng chỉ còn case Chờ ([145]–[150] chuyển Chờ) → headline 29/29, nghiêm 29/31 = 93.5% (vẫn acCoverage 4). Nếu chọn D1 = khẳng định AC-11 theo thao tác đóng có sẵn thì nghiêm = 31/31.
- BR 20/20, CR-01/CR-02, 8/8 quy tắc §2.3 intake và §4.1/§6.1/§6.3: mỗi mục ≥ 1 case nhóm A không Chờ (ma trận khớp).

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 213 hàng `[RPHT_nnn]` (001–213 liên tục, không trùng, A 001–180 / B 181–213), mọi hàng đủ 15 ô (script); Error Code trống 213/213; Round 1/2/3 = `Todo` 213 khớp bảng Manual test (`:20-22`); ID-MAP 213 dòng, 213 ID cũ / 213 ID mới duy nhất, 0 Purpose lệch giữa ID-MAP và file chính; mọi `[RPHT_nnn]` trong file đều tồn tại (0 tham chiếu hỏng) |
| Expected theo bước | 213/213 Expected bắt đầu bằng số bước và số đó có trong Steps (0 lệch, script); bước chỉ dựng (R0, đặt W, hậu điều kiện) được phép bỏ số (xem N-1: [137] b5) |
| Nhóm A | 180/180 có `Evidence:` ở Note; 0 "ĐO & GHI" trong Expected nhóm A; GA nhắc ở Expected/Note/Data/Steps đều có ở Trace (script: 0 thiếu — lỗi hay gặp nhất ở đợt 1); GA dùng: GA-01 (108 case), GA-03 (51), GA-04 (10), GA-06 (9), GA-02 (9), GA-07 (7) — không GA-05, không GA ngoài 01–07 |
| Nhóm B | 33/33 có "Ưu tiên" + "Loại: QA bổ sung"; ĐO & GHI có ở 31/33 — thiếu ở [206] `:338`, [211] `:347` (Expected khẳng định; xem SF-3) |
| Chờ ↔ KHÔNG tính phủ | 18/18 case có `Chờ Q-nn` trong Expected đều có "KHÔNG tính phủ" và `❓ Cần chốt` ở Note; 0 `❓` thừa. Đếm khớp Thống kê (`:382-396`) và intake §10: Q-02 ×2 ([014], [015]), Q-03 ×1 ([086]), Q-04 ×5 ([087]–[091]), Q-05 ×3 ([048], [049], [106]), Q-06 ×4 ([151]–[154]), Q-17 ×2 ([160], [161]), Q-20 ×1 ([182], B) |
| Trace → nguồn | Mọi mã có thật: CR-01 `ZRP:64`, CR-02 `ZRP:65`, BR-01…20 `ZRP:105-124`, AC-01…31 `ZRP:131-161`. Script đối chiếu mọi nhãn dạng "`ZRP:<dòng>` (BR/AC-nn)" trong Note với `ZRP` thật: 0 sai dòng. ("AC-42" ở [206] là AC của tài liệu NRTK, ghi "NRTK AC-42" — đúng) |
| Trích tài liệu khác | Đã mở đối chiếu: `NRTK:74` (avatar người gửi), `:75`, `:79`, `:99`, `:102` (X / overlay / Esc), `:114`, `:117`, `:157`, `:158`, `:299`, `:573`, `:575`; `G036:159-161`, `ZDD:19, 22, 83, 84, 87`, `ZNG:63, 67, 73, 75`, `G011:73` — đều khớp; ngoại lệ ghi nhận ở N-5 |
| Số học zoom (TP §3.4c) | Tính lại: 1920/1,1 = 1745,45; /1,75 = 1097,14; /2,5 = 768; /3 = 640; /0,9 = 2133,33; 1525/1,25 = 1220; 1524/1,25 = 1219,2; 1829/1,5 = 1219,33; 1099/1,25 = 879,2; 1319/1,5 = 879,33; 1300/1,25 = 1040; 1300/1,5 = 866,67 → đều đúng |
| Thống kê / ma trận | A Positive 97 / Negative 17 / Edge 64 / UI 2; B Positive 5 / Edge 23 / UI 5 — khớp thực đếm; ma trận AC → case (`:426-461`) khớp Trace từng AC; "52/53 mã" đúng (AC-11 duy nhất chỉ Chờ) |
| OOS (`ZRP:56-58`) | Không case đổi chức năng/dữ liệu/phân quyền, không kiểm nội dung bên trong thanh (case popup [050]–[055], Sidebar Thành viên [204]–[205] là hành vi thanh/popup theo BR-19 + GA-04), không kiểm top bar / right sidebar / Goni (grep: 0), không mobile/cảm ứng; case chỉ xuyên Z04 ở mức GA-01 |
| Payload | 0 (feature không có case bảo mật); không đụng danh sách cấm brief §5 |

### Truy vết AC (nhóm A, không tính Chờ) — lớp Happy / Edge / Negative

| AC | Case | Lớp |
| --- | --- | --- |
| AC-01 | [028] [029] (+[032]) | Happy, Edge |
| AC-02 | [030] [031] [033] | Negative, Edge |
| AC-03 | [058]–[061] | Happy, Negative |
| AC-04 | [063]–[065] [060] [075] | Happy, Edge |
| AC-05 | [066] [067] [068] [065] | Happy, Edge, Negative |
| AC-06 | [069]–[072] | Happy, Edge, Negative |
| AC-07 | [009] | Happy (biên 880/879 trong bước) — SF-5 |
| AC-08 | [011] [012] | Happy |
| AC-09 | [155]–[157] [159] | Happy, Edge |
| AC-10 | [175]–[177] | Happy, Edge |
| AC-11 | — (chỉ Chờ [014] [015]) | loại khỏi mẫu số (Q-02) |
| AC-12 | [034] [039] | Happy, Edge |
| AC-13 | [035]–[038] [044]–[047] | Happy, Negative, Edge |
| AC-14 | [042] [043] | Happy |
| AC-15 | [099]–[105] | Happy, Edge |
| AC-16 | [073]–[076] | Happy, Edge |
| AC-17 | [077] [078] [060] [096] | Happy, Edge |
| AC-18 | [079]–[085] (+Chờ [086]–[091]) | Happy [1]–[4] |
| AC-19 | [107]–[112] | Happy, Edge |
| AC-20 | [092] [093] [097] | Happy, Edge |
| AC-21 | [113]–[119] [123] | Happy, Edge, Negative |
| AC-22 | [120]–[122] | Happy, Edge |
| AC-23 | [016] [017] [020] | Happy, Edge |
| AC-24 | [018] [019] | Happy |
| AC-25 | [124]–[130] | Happy, Edge, Negative |
| AC-26 | [131]–[138] | Happy, Edge |
| AC-27 | [163]–[167] | Happy, Edge |
| AC-28 | [169]–[174] | Happy, Edge |
| AC-29 | [050]–[055] | Happy, Negative, Edge |
| AC-30 | [139]–[144] | Happy, Edge, Negative |
| AC-31 | [145]–[150] (+Chờ [151]–[154]) | Happy, Edge |

## 3. Ghi nhận trọng tâm (độ phủ biên khi gộp, Expected theo bước)

**(a) Gộp mốc biên chiều rộng — không phát hiện sót.** Đã đối chiếu TP §3.4(a) (bảng 4 dải × 3 cột) và chuỗi S-A…S-K (`TP:118-130`) với case:
- Cột "đang chọn hội thoại": 1920/1221/1220 → [001] `:31`; 1219/1000/881/880 → [005] `:35`; 880→879→600→390 → [002] `:32`; mở rộng 700→879→880→1220→1920 → [003] `:33`; resize thẳng → [006] `:36`.
- Cột "chưa chọn": 1920/1220/1219/1000/880 → [008] `:39`; 1000→880→879→700→500→390 → [009] `:40`; qua lại 879↔880 → [010] `:41`. Cột "sau quay lại": [011]–[013].
- Máy trạng thái: S-A [058], S-B [063]+[066], S-C [069], S-D [073], S-E [077], S-F [092], S-G [093], S-H [094]/[095], S-I [079]–[085], S-K [013]. Biên 1219/1220 ở [024]/[025]/[058]/[098], 880/879 ở [026]/[027]/[066]/[076]/[122], 390 ở [137]/[168]/[125]. 4 biên bắt buộc 879/880/1219/1220 đều có ít nhất một case khẳng định cho từng AC có ngưỡng (AC-03/04/05/06/07/16/17/19/20/21/22/23/24).
- Vế BR/AC: đã rà từng vế [n] của 31 AC và 20 BR (kể cả BR-09 vế 3–4, BR-13, BR-14 vế 3, BR-19 vế "popup đóng, drawer tiếp tục chặn cuộn", ZRP:97/98, §6.1) — mỗi vế có ≥ 1 case; không phát hiện vế sót. Số case ít hơn TP (213 vs ~290) chủ yếu do gộp mốc vào chuỗi bước, không do bỏ vế.

**(b) Case nhiều bước vẫn chấm được từng mốc.** Mọi case gộp mốc W đều dùng Expected đánh số theo bước: mỗi lần "Nhập chiều rộng n" / "Đặt W = n" kèm 1 dòng Expected có số bước ([001] b2–b4, [003] b2–b6, [005] b3–b6, [009] b2–b7, [124] b2–b4, [132] b2–b6, [162] b4–b10, [168] b7–b14, [145]–[150] mỗi mốc kèm `innerWidth` đọc được). "Như bước n" chỉ dùng khi mốc lặp cùng kết quả. Evidence đòi screenshot/`innerWidth` "ở từng bước có Expected". Rủi ro còn lại (chấp nhận được): chuỗi 7–15 bước ([077] 10 bước, [162] 11, [168] 15) — lỗi ở bước giữa làm bước sau mất ý nghĩa; nên ghi trong Quy ước chung "Fail ở bước k → ghi bước k vào Note/defect, các bước sau đánh dấu NA hoặc chạy lại từ R0" (N-2).

**(c) Trùng lặp.** Không có cặp trùng thật (ID-MAP mục "Rà trùng" đã nêu lý do giữ cả hai). Cặp gần nhất, nếu Hồng chọn rút quy mô (D3): [036]↔[070], [038]↔[071], [142]↔[143] (N-3).

**(d) Khả thi seed / thứ tự chạy.** Thứ tự chạy ràng buộc ([009] [124] [125] [128] đầu mỗi Round vì HT-02/03/06 còn badge; [203] cuối) khớp TP §3.5 và không case nào khác mở HT-02/03/06 (script grep Steps/Precondition). Seed dùng ngoài TP §3.2–§3.3 (LINK-01, SB-P2, SB-P6-01 HT-47, SB-P7-01 HT-46, SB-P7-02 HT-44) đã khai ở "Seed bổ sung chưa có trong TP" và case ghi `Blocked (môi trường)` nếu thiếu → là mục Planner TP đã biết, không trừ điểm. "Chưa chọn hội thoại" dựng bằng cửa sổ ẩn danh mới (Q-19): [008] [009] [018] [019] [117] [121] [125] [154] phụ thuộc; có `Blocked` thay vì bịa — chấp nhận.

## 4. Must-fix

Không có.

## 5. Should-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer) |
| --- | --- | --- | --- | --- |
| SF-1 | medium | [RPHT_154] `:229` (b3, Purpose); Thống kê `:382-396`; ma trận AC-31 `:460`; intake `:240` | `Chờ Q-06` thừa: b3 đặt zoom **150%** (đúng mức D2 mặc định "125% / 150% khẳng định", [146] [148] [149] [150] đã khẳng định 150%) → 1300/1,5 = **866,67 < 880** theo mọi cách làm tròn (867 / 866 / 867) nên `ZRP:84` §6.2 `< 880` [2] cho kết quả xác định, không phụ thuộc Q-06 (Q-06 chỉ ảnh hưởng mốc sát ngưỡng như [151]–[152], và mức zoom ngoài 125–150%). Note chính writer ghi "mốc 866,67 … thêm so TP, có thể bỏ" (`_notes-dot3-gop.md`, Z01 P5 [431]). Ngoài ra Purpose nói "bố cục `< 880`" nhưng b1–b2 ở 1300/1040 (≥ 880) — lệch chữ | Viết Expected b3 khẳng định: "866,67 < 880: chỉ danh sách giãn toàn khu vực, vùng thông báo chưa chọn hội thoại ẩn, không icon quay lại (ZRP:84 [2], BR-20)", bỏ `Chờ Q-06` + "KHÔNG tính phủ" + "[giả định Q-06]"; sửa Purpose thành "Chưa chọn hội thoại, 100% → 125% → 150% trên Width 1300 (CSS 1300 / 1040 / 866,67): qua 880 danh sách giãn toàn khu vực". Hệ quả: Chờ 18 → 17 (Q-06 ×4 → ×3), cập nhật Thống kê, ma trận AC-31, intake §10, ID-MAP (dòng "Case `Chờ` = 18"). Nếu Hồng chọn D2 = Chờ cả 5 mức thì giữ nguyên |
| SF-2 | medium | [RPHT_099] `:163` b6 + Expected 6–7 (L1 = L0); so với Quy ước "Backdrop" `:514`, [048] `:91`, [106] `:170` | [099] b6 **khẳng định** lăn chuột trên **danh sách hội thoại** khi drawer mở không cuộn danh sách, trong khi Q-05 (backdrop phủ toàn viewport hay chỉ khu vực hội thoại; click danh sách / thanh điều hướng trái) đang chặn và [048] (click danh sách), [106] (lăn trên thanh điều hướng trái) đều `Chờ Q-05`. Nếu BA chốt backdrop chỉ phủ khu vực chat thì "lăn trên danh sách" là vùng ngoài backdrop → kỳ vọng b6 có thể sai oan. Căn cứ b6 là `ZRP:145` AC-15[1] liệt kê "danh sách hội thoại" nhưng điều kiện trigger của AC-15[1] là "cuộn chuột **trên backdrop**" | Tách b6 (và L1 = L0 ở Expected 7) sang [106] (Chờ Q-05), hoặc giữ ở [099] nhưng Expected b6 ghi `Chờ Q-05 (danh sách có thuộc backdrop không)` + Note "KHÔNG tính phủ" cho vế đó; [099] còn lại (b5 trên vùng chat) giữ khẳng định. Nếu giữ nguyên thì thêm vào Note giải thích rõ ràng vì sao list coi là "nội dung phía sau" (ZRP:96 "trang phía sau không nhận thao tác cuộn") |
| SF-3 | medium | [RPHT_204] `:336`, [205] `:337`, [206] `:338`, [211] `:347`, [212] `:348` (nhóm B, Positive) | 5 case nhóm B có Expected **khẳng định** (không ĐO & GHI toàn phần): [204]–[206] theo GA-04 (đã duyệt), [211] theo `G036:161` BR28, [212] theo ZNG BR-09/17. Script: [206], [211] **không** có từ "ĐO & GHI" nào. Theo quy ước Hồng ("nhóm B chỉ cho phần phụ thuộc Q / chỉ đo được") và skill: Expected khẳng định ở mục B lẫn lộn với nhóm A; vế đã chốt (GA-04) không nên nằm nhóm B | [204]–[206]: GA-04 đã duyệt và Expected khẳng định → chuyển sang nhóm A (Trace ghi `BR-nn · GA-04`, bỏ "(liên quan)"; ĐO & GHI chỉ giữ ở b5 [204]/[205] cho Q-23) — nhóm B còn 30/213 = 14,1% (≤ ~15% intake §8). [211] [212]: giữ nhóm B (regression chéo theo tài liệu khác) nhưng Note ghi rõ "Expected theo G036 BR28 / ZNG BR-09, BR-17 (tài liệu khác đã chốt), không phải requirement Z01" và thêm 1 vế ĐO & GHI (vd [211] đo Wc từng mốc đã có → ghi "ĐO & GHI: Wc ở 4 mốc") để khớp mẫu nhóm B |
| SF-4 | low | [RPHT_105] `:169` b2–b6 | A: phím cuộn (PageDown / mũi tên / End / PageUp / Home) khi drawer mở không cuộn chat. Nguồn `ZRP:96` chỉ nói "thao tác cuộn" chung; AC-15 chỉ nêu "cuộn chuột". b2 click vào khoảng trống vùng chat → focus nằm ở chat/ body khi bấm phím; focus có thể ở drawer tuỳ build (Q-10 chưa chốt focus drawer) → khả năng fail oan, trace chỉ `BR-12 · §6.3 Drawer`, thiếu AC-15 | Giữ nhóm A nhưng (1) thêm AC-15 vào Trace; (2) Note ghi "phím cuộn là một dạng 'thao tác cuộn' (ZRP:96) — suy ra, không phải chữ AC"; (3) thêm bước ghi `document.activeElement` **trước** b4 (hiện chỉ ghi ở b6) để kết quả đối chiếu được. Hoặc chuyển nguyên case sang B ĐO & GHI (Q-10) nếu Hồng muốn chỉ khẳng định chữ AC |
| SF-5 | low | [RPHT_008] `:39`, [010] `:41`; ma trận AC-07 `:436` | AC-07 chỉ trace ở [009] (một case gánh cả [1] 880 và [2] `< 880`, lại thuộc nhóm chạy đầu Round và phụ thuộc Q-19). [008] (chưa chọn, 880…1920) và [010] (qua lại 879 ↔ 880) kiểm đúng hai vế của AC-07 nhưng Trace chỉ `BR-01/BR-04 · CR-01` → nếu [009] `Blocked` thì AC-07 mất phủ trên ma trận dù [008] [010] vẫn chạy được | Thêm `AC-07` vào Trace [008] (vế [1]) và [010] (vế [2], biên 879/880); cập nhật ma trận AC-07 thành [009] + phụ [008], [010]. Không thêm case |

## 6. Nit

| # | Vị trí | Nội dung |
| --- | --- | --- |
| N-1 | [RPHT_137] `:210` b5 | b5 "Đặt W = 390" không có dòng Expected (b6, b7 ghi "Như bước 3/4"). Thêm "5. Vẫn chỉ hiển thị nội dung chat `Lê Minh Châu` và icon quay lại" để mốc 390 có kết quả riêng |
| N-2 | Quy ước chung (`:480-560`, R0 ở `:506`); [077] `:133`, [162] `:243`, [168] `:250` (10–15 bước) | Chưa có quy tắc ghi kết quả khi chuỗi dài fail giữa chừng. Thêm 1 dòng vào "Môi trường và thao tác chung": "Fail ở bước k: ghi bước k + mốc W vào Note/defect, các bước sau đánh NA hoặc chạy lại từ R0 — không đánh Pass phần còn lại" |
| N-3 | [RPHT_142]/[143] `:216-217`; [036]/[070] `:78`/`:124`; [038]/[071] `:80`/`:125` | Gần trùng (đã ghi "Chồng một phần"/ID-MAP). Nếu Hồng rút quy mô theo D3: gộp [142]+[143] (cùng AC-30 [3], H = 500, W = 1000 / 700 → 2 mốc W trong 1 case); [036]→[070], [038]→[071] (đều đóng drawer `< 880`). Không bắt buộc |
| N-4 | Thống kê `:382-396`; TP `:260`, `:273` | Nhóm B = 33/213 = 15,5% (> ~15% ở intake §8; TP §7 (`TP:260`, `:273`) ước ≈ 25 = 8,6%). Sẽ về 14,1% nếu SF-3 chuyển [204]–[206] sang A; TP §7 nên ghi số thực |
| N-5 | [RPHT_178] `:263`; [RPHT_144] `:218` | [178] Expected "mở ở tin mới nhất (G036 BR26)" nhưng Trace chỉ `BR-18 · GA-02`, không có G036 BR26 → thêm "G036 BR26 (`G036:159`)" vào Trace/Note. [144] suy "chỉ chiều rộng quyết định bố cục" từ `ZRP:124` + `ZRP:80-84` (bảng phân theo chiều rộng) — chấp nhận, nhưng nên ghi "suy ra từ BR-20, §6.2" ở Note |
| N-6 | TP §3.4(c) `TP:141` (bổ sung ngoài 12 mục Planner đã biết) | TP liệt kê cửa sổ rộng chạm biên lẻ: 1524 / 1829 (quanh 1220) và **1759 = 879,5 (200%), 1539 = 879,43 (175%)** quanh 880; case dùng **1099 = 879,2 (125%)** và **1319 = 879,33 (150%)** ([152] `:227`) và **1300 → 866,67** ([154]). Planner cập nhật TP §3.4(c) theo mốc thực dùng; TP §5.2 dòng Q-06 `:213` nên ghi số Chờ thực (4, hoặc 3 nếu SF-1) thay "~3" |

## 7. Điểm cần Hồng quyết (không phải lỗi)

- **D1 (Q-02):** hiện giữ `Chờ` → AC-11 chỉ có [014] [015] Chờ (headline loại; nghiêm 96,8%). Nếu coi "thao tác đóng hiện có" là đủ để khẳng định thì nghiêm = 100%.
- **D2 (zoom):** hiện 125% / 150% khẳng định ([145]–[150]), mốc lẻ + mức khác Chờ Q-06 ([151]–[154]). Quyết định này quyết định có SF-1 hay không; nếu Hồng chọn Chờ cả 5 mức thì [145]–[150] đổi Chờ và AC-31 chỉ còn Chờ.
- **D4 (R0):** cửa sổ ẩn danh mới + đăng nhập U-ADMIN cho **mỗi case × 3 Round** (≈ 640 lượt dựng) — nếu Hồng không chấp nhận, Precondition của gần như mọi case phải viết lại (xem R0 `:506`).
- **ĐG:** "thao tác gửi dùng được" kiểm không gửi thật (elementFromPoint); muốn bấm gửi thật cần hội thoại seed riêng chưa có trong TP.
- **D5 / menu lọc `< 880`:** [213] `:349` chỉ ĐO & GHI → báo BA (không case nào khẳng định responsive của menu lọc, `TP:194`).
- Kèm SF-2 (Q-05 có bao gồm danh sách trong backdrop không) và SF-3 (case dựa GA-04 đã duyệt nằm nhóm A hay B) cần Hồng chốt hướng trước khi writer sửa.

## 8. Kết luận

Chất lượng cao: trace thật 100%, Expected đúng chữ ZRP, mọi trích dẫn khớp dòng, Chờ ↔ "KHÔNG tính phủ" ↔ `❓` khớp 18/18, GA chỉ dùng 01–07 đã duyệt, Thống kê / 2 ma trận khớp thực đếm, ID-MAP không lệch. Việc gộp mốc biên vào case nhiều bước **không làm sót** biên 879/880/1219/1220 hay vế BR/AC nào, và mỗi mốc vẫn có Expected theo bước riêng nên chấm được từng mốc. Không có lỗi chặn gate; nên vá SF-1…SF-3 (Chờ thừa ở [154], bước lăn trên danh sách ở [099] mâu thuẫn cách xử lý Q-05, 5 case nhóm B khẳng định) bằng qa-test-case-writer trước khi chạy thực thi; SF-4, SF-5 và nit xử lý khi tiện. Sau khi vá không cần re-review đầy đủ — chỉ re-check các dòng đã sửa và Thống kê / ma trận.

## Re-review loop 1 (18/12)

- Mode: design · shift-left · loopIteration 1 · re-review rút gọn · lane normal · reviewer: qa-reviewer · read-only (không sửa case / TP / intake / ID-MAP). Phạm vi: xác minh SF-1…SF-5, N-1, N-2, N-4, N-5, N-6 của loop 0 đã đóng (dẫn ID mới); dịch ID nhất quán ở file case / ID-MAP / intake mục 10 / TP; TP viết lại cả file (chưa từng chạy script) rà kỹ. File case 213 hàng (A 183 / B 30); `chk.py` → `rows 213 lientuc True dup [] cho 18 err []`.
- Kết quả: **gate pass, total 94.00 (đếm nghiêm 88.00)**; 0 critical / high; **0 must-fix**; 1 should-fix mới (SF-6, low — cùng loại D6); 4 nit mới (N-7…N-10). Các mục D1…D6, ĐG, Q-xx chưa chốt ở TP §5.3 là điểm Hồng quyết — không tính lỗi, không trừ điểm.

### 1. Trạng thái từng mục loop 0 (dẫn ID mới)

| Mục | Trạng thái | Xác minh trên disk |
| --- | --- | --- |
| SF-1 | Đã đóng | [RPHT_154] `:229`: Purpose "Width 1300 đổi zoom 100% → 125% → 150% (CSS 1300 / 1040 / 866,67)"; Expected b3 khẳng định "`visualViewport.width` = 866,67 (±1; `innerWidth` 866 hoặc 867 — cả hai < 880): vùng thông báo ẩn, chỉ danh sách giãn toàn khu vực, không icon quay lại (`ZRP:84` §6.2 `< 880` [2], BR-20)". Đối chiếu nguồn: `ZRP:84` [2] "ẩn vùng thông báo chưa chọn hội thoại, giãn danh sách hội thoại chiếm toàn bộ khu vực hội thoại" (khớp); `ZRP:124` BR-20 vế `< 880` chưa chọn → chỉ danh sách giãn (khớp); `ZRP:74` CSS px (khớp). Không còn `Chờ Q-06` (script: Q-06 chỉ ở [151] [152] [153]); Note ghi "nếu Hồng đổi D2 → bước 2–3 thành `Chờ Q-06`" (không viết thành quyết định) |
| SF-2 | Đã đóng | [RPHT_099] `:163`: Expected b6 + vế L1 / Y1 ở b7 → `Chờ Q-05` (có "danh sách có thuộc backdrop không"); b1–b5 và `T1 = T0` b7 vẫn khẳng định; Note "❓ Cần chốt: Q-05 — bước 6 và vế L1 / Y1 ở bước 7 KHÔNG tính phủ" + trích `ZRP:145` / `:116` / `:96`. Chỉ bước 6–7 Chờ — đúng. Thống kê `:390`, Q-05 (`:361`), TP §5.2 `:254` đều "Q-05 ×4, [099] chỉ bước 6–7" |
| SF-3 | Đã đóng | [RPHT_181] `:275`, [182] `:276`, [183] `:277` là nhóm A (Trace bỏ "(liên quan)": `BR-05 · BR-07 · BR-09 · BR-10 · GA-04 · GA-06 · GA-01` / `BR-06 · BR-08 · BR-12 · BR-07 · BR-13 · BR-10 · AC-17 · GA-04 · GA-06 · GA-01 · GA-03` / `BR-07 · BR-08 · BR-10 · NRTK AC-42 · GA-04 · GA-06 · GA-01`): Expected đánh số theo bước, 0 "ĐO & GHI" (script), Note có `Evidence:`, Note nhắc GA nào thì Trace có GA đó; Q-23 chỉ "ghi Data, không chấm". Nhóm B còn 30/213 = 14,1%. [RPHT_211] `:347`, [212] `:348` giữ nhóm B: thêm "ĐO & GHI" (Wc 4 mốc; chiều cao dòng) + "Nguồn Expected" ghi rõ là tài liệu khác (`G036:161`; `ZNG:63, :67, :73, :75`) — đúng đề xuất loop 0 |
| SF-4 | Đã đóng | [RPHT_105] `:169`: Trace `BR-12 · AC-15 · §6.3 Drawer`; bước 4 ghi `document.activeElement` **trước** khi nhấn phím (b5), ghi lại ở b7; Note "phím cuộn là một dạng 'thao tác cuộn' (`ZRP:96`) — suy ra, không phải chữ AC"; ma trận AC-15 `:444` ghi "phím cuộn (suy ra từ 'thao tác cuộn' `ZRP:96`): [RPHT_105]" |
| SF-5 | Đã đóng | [RPHT_008] `:39` Trace `BR-01 · AC-07 · CR-01 · GA-01 · GA-03` (Note: AC-07 [1] — bước 6 tại 880); [RPHT_010] `:41` Trace `BR-04 · BR-02 · BR-01 · AC-07 · CR-01 · GA-03` (Note: AC-07 [2] — bước 5, 879); ma trận AC-07 `:436` "[RPHT_009] (đủ [1] [2]); phụ [RPHT_008], [RPHT_010]". Đúng vế: `ZRP:137` AC-07 [1] 880 vẫn cạnh nhau, [2] `< 880` ẩn vùng thông báo + giãn |
| N-1 | Đã đóng | [RPHT_137] `:210` Expected có dòng 5 "Vẫn chỉ hiển thị nội dung chat `Lê Minh Châu` và icon quay lại trước tên" |
| N-2 | Đã đóng | Quy ước `:508` "Ghi kết quả case nhiều bước khi fail giữa chừng" (Fail tại bước đầu tiên sai, mốc sau chạy tiếp hoặc NA, không Pass phần chưa chạy); TP §3.6 `:184` và §5 `:218` khớp |
| N-4 | Đã đóng | TP §7 `:302` + §1 `:30` + §5.3 D3 `:284` ghi số thực B 30 = 14,1% (ước ≈ 25 / 8,6% ghi là ước ban đầu) |
| N-5 | Đã đóng | [RPHT_178] `:263` Trace `BR-18 · G036 BR26 · GA-02`, Note trích `G036:159` (đọc lại: BR26 "mở hội thoại luôn ở tin mới nhất" — khớp); [RPHT_144] `:218` Note "suy ra từ BR-20 (`ZRP:124`) và §6.2 (`ZRP:80-84`)" |
| N-6 | Đã đóng | TP §3.4(c) `:154-158` dùng mốc thực của case: 1525 / 1524 / 1830 / 1829 / 1100 / 1099 / 1320 / 1319 / 1300 (khớp [151] `:226`, [152] `:227`, [154] `:229`), ghi bỏ 1759 / 1539; TP §5.2 `:255` Q-06 "×3" |
| N-3 | Cố ý không sửa | Chờ D3 Hồng (TP §5.3 `:284`) — không tính lỗi |

### 2. Dịch ID — nhất quán

- Bảng dịch ID-MAP `:292-318`: 27 dòng, đối chiếu từng cặp với bảng "ID gộp → ID mới" ở đầu file (`:226-228` A từ B, `:203-235` B): P7 619–621 → [181]–[183]; P1 021 → [184]; P2 138 → [185]; P4 326–327 → [186]–[187]; P6 525–527 → [188]–[190]; P7 603–618 → [191]–[206]; 622–628 → [207]–[213] — khớp. Bảng chính 213 dòng: ID mới duy nhất 1…213 (script), nhóm A/B của mỗi dòng khớp vị trí (≤ 183 = A), **213/213 Purpose khớp tiêu đề case** trong file chính.
- File case: 1015 tham chiếu `[RPHT_nnn]`, **0 tham chiếu hỏng**; mọi tham chiếu tới ID ≥ 181 trong Note / Expected / Steps ([136] → [209]; [188] → [189]; [202] → [201]; [205] [206] → [203]; mục A7 `:265-267`; tiêu đề B1/B2/B4/B6/B7 `:283-314`) trỏ đúng nghĩa; ma trận BR / AC (`:397-480`), "Câu hỏi cần chốt" (`:351-380`: Q-01 [185] [186], Q-04 [183], Q-14 [181]–[183], Q-17 [160] [161], Q-20 [185], Q-22 [188] [189], Q-23 [181] [182] [199], Q-24 [210]), thứ tự chạy ([009] [124] [125] [128] đầu; [206] cuối), bảng khối → dải ID (`:491-497`) đúng. Thống kê tự đếm lại: A Positive 100 / Negative 17 / Edge 64 / UI 2 = 183; B Positive 2 / Edge 23 / UI 5 = 30; Chờ 18 = A 17 + B 1 (Q-02 [014] [015]; Q-03 [086]; Q-04 [087]–[091]; Q-05 [048] [049] [099] [106]; Q-06 [151]–[153]; Q-17 [160] [161]; Q-20 [185]) — khớp; 18/18 có "KHÔNG tính phủ" + `❓`, 0 `❓` thừa.
- Intake: mục 10 (`:225-240`) tiêu đề dải A 001–183 / B 184–213; Q-17 [160] [161], Q-18 [136] [209], Q-19 [184], Q-20 [185], Q-21 [133], Q-22 [188] [189], Q-23 [181] [182] [199], Q-24 [210] — đúng; dòng `:240` ghi cả số lúc gộp lẫn số sau review (Q-05 ×3 → ×4, Q-06 ×4 → ×3).
- TP: **131 ID duy nhất trong TP, 0 ID không tồn tại**; đã đọc ngữ cảnh từng tham chiếu ≥ 179 (≈ 130 vị trí) và các tham chiếu mốc / seed: Q-02 [014] [015]; Q-03 [086]; Q-04 [087]–[091] ([090] F5 đúng); Q-05 [048] [049] [106] [099] b6–7; Q-06 [151]–[153]; Q-17 [160] [161]; Q-20 [185]; Q-21 [133]; HT-47 → [169] [170] [171] [174] [176] (script: 5/5 case dùng `Võ Minh Khôi`); HT-48 → [157] [178] [188] [189] (script khớp); HT-10 → [206]; HT-46 → [183]; HT-44 → [212]; LINK-01 → [043] [044] [047] [195] [211] (script khớp); AC-27[3] / AC-28[3] không dùng HT-35 (script: [167] [173] [174] dùng `Lê Minh Châu` / `Võ Minh Khôi`).

### 3. TP viết lại — rà kỹ

| Mục | Kết quả |
| --- | --- |
| §3.6 ↔ file case (Quy ước `:505-545`) | Khớp từng định nghĩa: Đặt W / H, C0, C1, MT, MT-W, ĐT, ĐG (nhập `RP-P5-CAO`, `elementFromPoint`, không gửi), Z(n%, D) (Responsive không áp zoom vào `innerWidth` → cách dự phòng gắn DevTools bên phải; `visualViewport.width`), ĐCL (`$0.getBoundingClientRect()`), W0 (`min-width` Computed, ±1 px, ghi một lần), Đo vị trí cuộn (L0 / T0 / T1 / T / Y / Đ0), Đ1D / ĐTL, Fail giữa chừng. R0 (TP `:57`): giống file case `:507` cộng ngoại lệ [090] (F5 — Pre của [090] `:147` ghi "không áp R0 ở bước 3 và 5") và [187] (F5 + cửa sổ ẩn danh thứ hai — Steps b4–b5 `:303`); xem N-8 |
| §3.4(c) mốc lẻ | 125%: 1525 → 1220 · 1524 → 1219,2 · 1100 → 880 · 1099 → 879,2; 150%: 1830 → 1220 · 1829 → 1219,33 · 1320 → 880 · 1319 → 879,33; 1300 → 1040 / 866,67. Tính lại đều đúng; khớp Steps / Data [151] [152] [154] (và [145]–[150], [198]). Bảng CSS px (1745,45 / 1536 / 1280 / 1097,14 / 960 / 768 / 640) tính lại đúng |
| Seed | SB-P2 (LINK-01, tin khách gửi, `NTR-nn` do thành viên khác) ↔ [043] [044] [045] [047] [052] [053]; SB-P6-01 (HT-47, `VMK-nn`, vị trí 47) ↔ [169]–[171] [174] [176]; SB-P7-01 (HT-46 `Hà Mỹ Linh`, chip Nhóm chung) ↔ [183]; SB-P7-02 (HT-44, tệp `Bao-cao-…xlsx`) ↔ [212]; HT-35 → HT-05 / HT-47 cho AC-27[3] / AC-28[3] ↔ case; `Entry` ghi 5 case phụ thuộc SB-P6-01 đúng ID. Thứ tự chạy §3.5 ↔ file case khớp; script: ngoài [009] [124] [125] [128] không case nào mở HT-02 / 03 / 06 ([129] chỉ chép dòng `Trần Thị Phương Anh - …`, ghi "không mở") |
| ZDD:22 / :87 | Đối chiếu nguồn Z08 bản 17/12: `ZDD:22` "Quay lại hội thoại đang soạn — Khi rời hội thoại lúc vùng soạn đang mở rộng rồi quay lại, vùng soạn thu gọn, thanh định dạng vẫn hiện và bản nháp giữ nội dung, định dạng"; `ZDD:21` = "Tiếp tục tại vị trí đang chỉnh sửa"; `ZDD:87` BR-04 "Trạng thái mở rộng được đặt lại khi user rời hội thoại…"; `ZDD:19` / `:83` (Mở rộng / BR-01) — TP X8 `:235`, Q-24 `:274`, [210] `:345` trích đúng chữ |
| Nguồn "168 dòng" | Đếm lại: 168 dòng nội dung (dòng 168 là hàng trống của bảng Change Log; file không có newline cuối → `wc -l` = 167, brief §2 ghi 167). TP `:14` "168 dòng" khớp cách đánh số `ZRP:<dòng>` đang dùng (AC-31 = `ZRP:161`, 168 dòng cuối). Không sai |
| Dải ID / số lượng (§7) | P1 21 · P2 38 · P3 41 · P4 27 · P5 31 · P6 27 · P7 28 (A 5 + B 23) = **213**; B 30 = 1 + 1 + 2 + 3 + 23 (đúng); B 30/213 = 14,1%; phân bổ nhóm B P7 `:327` cộng 5 + 5 + 2 + 2 + 1 + 1 + 2 + 1 + 1 + 3 = 23 |
| §5.2 | 24 Q = 5 chặn nhóm + 2 chặn cục bộ + 17 không chặn; Chờ theo Q = 2 + 1 + 5 + 4 + 3 + 2 + 1 = **18** (A 17 + B 1) — khớp case |
| §5.3 | D1…D6 + ĐG đều ghi "chưa chốt"; "ĐÃ CHỐT" chỉ gồm GA-01…07, shift-left, HB-064, không sửa case feature cũ (đúng brief §7). Không mục nào bị viết như quyết định (grep "chốt / duyệt" toàn TP: 0 vị trí sai) |
| Tham chiếu chéo ngoài feature | Đã mở đối chiếu: `G036:159-161`, `G036/04-testcases.md:206, :210, :231`, `NR-THONG-TIN-TK-NHOM-CHUNG.md:298-299, :304`, `CRNR-DINH-DANG-SOAN-TIN.md:39`, `TP-CRNR-DINH-DANG-SOAN-TIN.md:70`, `CRNR-BO-LOC-HOI-THOAI.md:378`, `TP-CRNR-BO-LOC-HOI-THOAI.md:37, :332`, `NR-TIM-NHOM-CHUNG.md:287`, `G020…md:220` — đúng nội dung |

### 4. Score (theo `wiki/SCORING.md`)

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 183/183 case A trace mã gốc thật (script: mọi AC-01…31, BR-01…20, CR-01/02 có >= 1 case; 0 no-such-ac); SF-1 / SF-3 đã đóng (không còn Chờ thừa, 3 case GA-04 nằm nhóm A, 2 case B có nguồn tài liệu khác ghi rõ); GA chỉ 01–04, 06, 07 (+ GA-05 chỉ ở dòng Q-16), 0 case nhắc GA mà Trace thiếu (chk.py)
    attribution: 5      # ② 183/183 case A có `Evidence:`; nhãn nguồn khớp dòng (ZRP:84, :124, :145, :161, :96, :74, :137 đọc lại; ZDD:19, :21, :22, :83, :87; G036:159-161); mọi finding dưới đây gắn dòng file
    contradiction: 5    # ⑤ 0 Expected trái ZRP; mốc zoom 866,67 / 1040 / 1219,2 / 1219,33 / 879,2 / 879,33 tính lại đúng; TP ↔ file case ↔ ID-MAP ↔ intake khớp (213 = 183 + 30, Chờ 18)
    subtotal: 15
  quality:
    acCoverage: 5       # headline: 30/30 sau khi loại AC-11 (chỉ Chờ Q-02: [014] [015]; đủ bước + dữ liệu). Đếm nghiêm: 30/31 = 96,8% -> 4. Script: 31/31 AC + 20/20 BR + CR-01/02 đều có case nhóm A trace tới; chỉ AC-11 không có case A không Chờ
    caseCompleteness: 4 # AC-07 nay có Edge ([010]); AC-08, AC-14, AC-18, AC-24 vẫn chỉ Positive (script lớp Positive / Edge / Negative theo Trace) — biên 879/880/1219/1220 nằm trong bước của chuỗi gộp, không độn
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 94.00          # headline: 40*(15/15) + 60*(4.5/5) = 40.00 + 54.00
  totalStrict: 88.00    # đếm nghiêm acCoverage = 4: 40.00 + 60*(4.0/5) = 40.00 + 48.00
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # 0 critical/high, 0 must-fix, ⑤ = 5, không finding thiếu evidence, total >= 85 ở cả hai cách đếm
```

Hai số (94.00 / 88.00) cùng phía ngưỡng 85; phía nghiêm đã lên từ 85.33 (loop 0). AC loại khỏi mẫu số khi chấm headline: **AC-11** — Q-02, case `Chờ` [RPHT_014] `:47`, [RPHT_015] `:48`. `qa-wiki-logger` giữ cột "AC phủ %" theo số nghiêm: **30/31 AC = 96.8%** (52/53 mã BR/AC/CR = 98.1%).

### 5. Phát hiện mới

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-6 | low | [RPHT_182] `:276` bước 4 + Expected 4 (nhóm A, Trace `BR-12 · GA-04`); [RPHT_201] `:331` bước 4 + Expected 4 (nhóm B); TP §5.3 D6 `:288`, §5 `:211` | Cùng loại SF-2 loop 0: bước "lăn chuột trên **danh sách hội thoại**" khi drawer đang mở, Expected **khẳng định** "dòng đầu danh sách vẫn là L0" — nhưng backdrop có phủ danh sách hay không là Q-05 (đang mở); [099] b6 đã đổi sang `Chờ Q-05` còn [182] b4 / [201] b4 thì chưa. D6 hiện chỉ liệt kê [051] [053] [055], thiếu hai vị trí này. Nếu BA trả "danh sách vẫn cuộn được" thì [182] (nhóm A, gồm cả [201]) fail oan. Chưa đủ trừ điểm vì chữ AC-15 [1] / `ZRP:159` có nêu "danh sách hội thoại … không cuộn", và các case đã ghi Evidence | Thêm [182] b4 và [201] b4 vào D6 (TP §5.3, §5 dòng Q-05, Q-05 `Câu hỏi cần chốt`); nếu Hồng muốn xử lý như [099]: [182] b4 → `Chờ Q-05` + "KHÔNG tính phủ" (Chờ A 17 → 18), [201] b4 → ĐO & GHI (nhóm B). Không đổi gì nếu Hồng chọn "danh sách thuộc backdrop" |

| # | Vị trí | Nội dung (nit) |
| --- | --- | --- |
| N-7 | TP `:73`, `:74`, `:80`, `:101`, `:108`; file case `:196-199`, `:201`, `:206`, `:236`, `:245-250`, `:261`, `:310` | Số ký tự ghi **lệch +1** (đếm lại bằng script): HT-02 ghi 87 → thực 86; HT-03 70 → 69; HT-09 99 → 98; `FILE-DAI` "65 ký tự gồm đuôi" → 64; `DT-TXT` 46 → 45. Không Expected nào dùng ngưỡng ký tự nên không fail oan; sửa số để tester đối chiếu seed không bị lệch |
| N-8 | TP `:57` (R0) ↔ file case `:507`; [184] `:288` | Quy ước R0 trong file case chỉ liệt kê ngoại lệ [007] / [059] / [196] / [201] / [202]; TP thêm [090], [187] (đúng với Pre của hai case) nhưng ghi "định nghĩa thực dùng trong file case" → hai bản không trùng chữ. [184] (b3–b6: rời Hội thoại, F5, tab mới, đóng cửa sổ ẩn danh mở lại) cũng không nằm trong danh sách nào. Thêm [090] [187] [184] vào R0 của file case hoặc đổi chữ ở TP thành "cộng ngoại lệ ghi ở Precondition" |
| N-9 | TP §3.4(c) `:147-152`; [154] `:229` | Bảng CSS px thiếu hàng 90% / 2133,33 mà [153] b7 `:228` dùng (TP `:158` chỉ nhắc "90%" không kèm số); Trace [154] không có `§6.2` dù Expected b3 dẫn `ZRP:84` §6.2 (thêm cho đồng bộ với [152] / [153]) |
| N-10 | Ma trận AC `:444` (AC-15 [1] liệt kê [104]), `:448` (AC-19 "`< 880`: [112]"); Thống kê "Phủ có điều kiện" (`:395`) | [104] có Trace `BR-12 · BR-08 · BR-13 · AC-20` (không AC-15), [112] có `BR-12 · AC-06 · BR-10` (không AC-19; Given AC-19 là 880–1220, [112] ở 700) — ma trận cite hai case "phụ" mà Trace không có mã đó; danh sách GA-06 chỉ ghi [028] [029] [032] [077] [078], thiếu [181]–[183] [185] cũng Trace GA-06. Đồng bộ ma trận ↔ Trace khi sửa lượt sau |

### 6. Điểm cần Hồng quyết (chưa chốt — không phải lỗi, không trừ điểm; đã nằm ở TP §5.3)

D1 (Q-02: thao tác đóng hội thoại hiện có), D2 (zoom: 125% / 150% khẳng định hay Chờ cả 5 mức — quyết định này quyết định [154] / [145]–[150] / [198]), D3 (quy mô 213; gộp [142]+[143], [036]→[070], [038]→[071]), D4 (R0 = cửa sổ ẩn danh mới mỗi case ≈ 640 lượt dựng), D5 (không ai kiểm responsive menu lọc `< 880`; [213] chỉ ĐO & GHI), D6 (backdrop có phủ danh sách không — [051] [053] [055], thêm [182] b4 / [201] b4 theo SF-6), ĐG (không gửi thật).

### 7. Kết luận loop 1

SF-1…SF-5, N-1, N-2, N-4, N-5, N-6 đã đóng đúng trên disk; ba case GA-04 chuyển sang nhóm A đúng format; dịch ID nhất quán ở file case, ID-MAP (213/213 Purpose khớp), intake mục 10 và TP (131 ID, 0 hỏng, nghĩa đúng); TP mới khớp file case ở §3.6, §3.4(c), seed, §5.2 (Chờ 18), §7 (213 = 183 + 30); ZDD:22 / :87 trích đúng chữ nguồn Z08. 0 must-fix → gate pass 94.00 (nghiêm 88.00); không cần loop-back, `nextAction` = `continue-to-qa-wiki-logger`. SF-6 (một bước ở [182] / [201], cùng loại D6) và 4 nit sửa cơ học khi tiện, không chặn.
