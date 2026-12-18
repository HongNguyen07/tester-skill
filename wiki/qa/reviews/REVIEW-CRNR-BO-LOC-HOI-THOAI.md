# REVIEW-CRNR-BO-LOC-HOI-THOAI (BLHT) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-CRNR-BO-LOC-HOI-THOAI.md` + `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md` (160 case = A 118 / B 42, mã BLHT; ID-MAP ở `wiki/qa/test-cases/_parts-CRNR-BO-LOC-HOI-THOAI/ID-MAP.md`) + `wiki/qa/intake/INTAKE-CRNR-BO-LOC-HOI-THOAI.md` (có mục "Q bổ sung từ Phase 3", Q-13…Q-23). Nguồn: `tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung bộ lọc hội thoại cá nhân và điều chỉnh hành vi lọc danh sách hội thoại.md` (93 dòng, tiền tố `ZBL:`) + 2 ảnh `anh/Z05-bo-loc-1.png`, `anh/Z05-bo-loc-2.png`.
- Mode: design · shift-left · lane **high-risk** (Hồng nâng 17/12, hard gate `security-test`) · loopIteration 0 · reviewer: qa-reviewer · 2026-12-18 · read-only (không sửa case / plan / intake, không git). Chuẩn chấm: brief `OUTLINE-1712/_brief-orchestrator.md` §4–§8, `wiki/SCORING.md`, skill `qa-test-case-writing`.
- Kết quả: **gate pass, total 91.33**; 0 critical / high (không có must-fix chặn gate); 3 should-fix mức medium, 6 should-fix mức low, 5 nit/ghi chú. Các chỗ TP lệch seed đã biết (ghi ở `_notes-dot2-gop.md` mục "Sau gộp — Z05") chỉ ghi nhận ở §6, không trừ điểm.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 4     # ① 0 no-such-ac, 0 out-of-spec ở nhóm A; trừ vì: [104] khai Trace AC-17 nhưng đo hội thoại KHÔNG mở (SF-2); 14 case Expected dựa GA-06 (page size 20 / mô hình quyền) mà Trace không có GA-06 (SF-1); [010] Expected cho Ctrl/Shift vượt chữ tài liệu (N-1)
    attribution: 5      # ② 118/118 case A có Evidence + Nguồn; 41/41 trích ngoặc kép ZBL/G003/G017/G019/G020/TD0929 khớp nguyên văn đúng dòng; 57/57 cặp "ZBL:dòng ↔ AC/BR" đúng; finding của review này đều gắn file:dòng
    contradiction: 5    # ⑤ 0 Expected trái ZBL / ảnh; tự tính lại thứ tự + đếm từ seed TP §3.1 cho ~25 case: 0 lệch; phần chưa chốt đều Chờ Q + KHÔNG tính phủ (A) hoặc ĐO & GHI (B)
    subtotal: 14
  quality:
    acCoverage: 5       # 21/21 AC, 12/12 BR + CR-01, NR-01, CR-02 có >= 1 case nhóm A không Chờ (script); AC-09, AC-14, AC-17 phủ một phần — xem SF-2 về AC-17
    caseCompleteness: 4 # Happy + Edge đủ ở mức BR (trừ BR-08: nhóm A không có Edge, chỉ có charter [158] nhóm B); Error = 5 case Negative vì tài liệu không có mã lỗi / thông báo lỗi; nhiều AC chỉ có Happy ở mức AC (AC-01, 03, 07, 10–12, 16, 18, 19, 21) nhưng Edge nằm ở BR tương ứng
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 91.33          # 40*(14/15) + 60*(4.5/5) = 37.33 + 54.0
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # nên áp SF-1…SF-3 (vá cơ học bằng qa-test-case-writer / planner) trước khi chạy thực thi; không cần loop-back, không cần re-review đầy đủ
```

Ghi chú gate: không có critical/high; ⑤ = 5; không có finding thiếu evidence; total >= 85 → pass theo `wiki/SCORING.md`. Không có finding nào chạm điều kiện chặn (`pass-without-evidence`, `result-contradicts-spec`, AC blocking uncovered).

## 2. Kiểm máy / đối chiếu nguồn

Đã đọc đủ 160/160 case (118 A + 42 B), không chỉ mẫu. Phần "đối chiếu từng dòng + tự tính lại seed" làm kỹ cho: toàn bộ 21 case Security ([016]–[019], [047]–[050], [084], [097], [102]–[104], [130]–[133], [147]–[150]), toàn bộ 13 case Chờ ([015], [022], [023], [030], [032], [035], [036], [073], [079], [102], [103], [148], [149]) và ~55 case A còn lại (vượt mốc 30).

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc (`CRNR-BO-LOC-HOI-THOAI.md`) | 160 hàng `[BLHT_nnn]` (001–160 liên tục, không trùng), mọi hàng đủ 15 ô; header 15 cột đúng template (`:29-30`, `:177-178`); bảng Round 1/2/3 = 160 khớp (`:21-23`); Error Code / Date / Tester trống 160/160; Category chỉ thuộc 6 giá trị cho phép |
| Expected theo bước | 160/160: mọi dòng bắt đầu bằng số bước và số đó có trong Steps (0 lệch, đếm bằng script); 0 "ĐO & GHI" ở nhóm A; 42/42 nhóm B có ĐO & GHI |
| Note | 118/118 A có `Evidence:`; 42/42 B có `Ưu tiên` + "Loại: QA bổ sung" |
| Thống kê (`:261-280`) | Khớp thực đếm: A Positive 56 / Negative 5 / Edge 42 / UI 2 / Security 13; B Edge 16 / UI 14 / Security 8 / Performance 4; Chờ A 11 + B 2; B gắn ❓ = 13 (danh sách ID khớp); ma trận BR (`:282-299`) và AC (`:301-325`) khớp Trace thật |
| Phủ AC / BR (chỉ nhóm A, không tính Chờ) | 21/21 AC có >= 1 case ([104] là case duy nhất đếm cho AC-17 — SF-2); BR-01…BR-12, CR-01, NR-01, CR-02 đều có >= 1 case. Vế BR không AC → nhóm A đúng quy ước brief §4: BR-10 ([001]–[008]), BR-11 ([110]–[113]), BR-12 ([114]–[118]), bố cục, "Tất cả bỏ lọc nhanh" ([008], [029]), "lọc không đánh dấu đã đọc" ([081]), "Chưa đọc theo logic hiện tại" ([101]) |
| Chờ ↔ KHÔNG tính phủ | 13 case có `Chờ Q-nn` trong Expected (11 A + 2 B); 13/13 có "KHÔNG tính phủ" + `❓ Cần chốt`; 0 case A Chờ hàng loạt (Q-01 ×3, Q-02 ×2, Q-03 ×4, Q-04 ×2); Q-19 chỉ chặn bước 2 của [036] (không thêm case Chờ). Chữ `Chờ Q-nn` chỉ nằm đúng phần phụ thuộc, phần khẳng định được vẫn viết (vd [022] bước 3, [102]/[103] bước 1) |
| GA chỉ dùng khi đã duyệt | Trace chỉ có GA-01…GA-06 (GA-01 ×26, GA-02 ×9, GA-03 ×9, GA-04 ×6, GA-05 ×10, GA-06 ×28) — đúng 6 GA Hồng duyệt 17/12; 0 GA lạ |
| Bài học đợt 1 "nhắc GA ở Expected/Note → Trace có GA" | **Đạt**: script đối chiếu Expected/Note/Precondition/Data với Trace → 0 case nhắc GA mà Trace thiếu. (Riêng GA-06 ngầm định xem SF-1) |
| Trace → nguồn | Mọi mã có thật: CR-01/NR-01/CR-02 `ZBL:46-48`, BR-01…BR-09 `ZBL:54-62`, AC-01…AC-21 `ZBL:68-88`; BR-10/11/12 là mã QA gán (đã khai ở "Trục trace" `:14` và intake §2.1) |
| Trích dẫn | Đối chiếu bằng script với `ZBL`, `G003`, `G017`, `G019`, `G020`, `TD0929`: 41/41 trích ngoặc kép khớp nguyên văn; 57/57 cặp "`ZBL:dòng` ↔ AC-xx/BR-xx" đúng (AC-nn = dòng 67+nn, BR-nn = dòng 53+nn); mọi `ZBL:<dòng>` nằm trong 21–88. Spot-check tay: `G003:208` (staff chỉ thấy hội thoại gán cho mình, chưa gán cần BR18), `G003:407` (Chưa đọc cập nhật sau khi chuyển tab), `G003:424` (menu Phân loại / Đánh dấu chưa đọc), `G020:85/93/157/158/178`, `G017:91/356/396`, `G019:118/185/263`, `TD0929:106-108/113/124/132` — đều đúng dòng và chữ (lưu ý `TD0929:124` và `:132` nói ngược nhau về Chưa đọc; [101] chọn `:132`, đã ghi "bản tin, căn cứ hành vi đang chạy") |
| Ảnh | `Z05-bo-loc-2.png`: ô Tìm kiếm + icon đồng hồ báo thức (Nhắc hẹn) + icon người kèm dấu + (Tạo nhóm) ở hàng trên; hàng dưới "Tất cả ▾" + "Phân loại ▾"; menu 5 mục đúng thứ tự, tick ở Tất cả → khớp [001], [004], [006]. `Z05-bo-loc-1.png`: icon lọc thẻ là ba vạch → khớp [002] |
| Tự tính lại từ seed (TP §3.1–3.2) | Thứ tự + đếm khớp: [004], [005], [007], [009], [013] (15 dòng đầu + 70), [016] (7 + 30 = 37), [017], [018], [019] (32), [024], [025], [028] (6/4), [029], [031], [033], [034] (3 / 21 nhóm), [037], [038], [040], [042], [043], [045], [047]–[050] (20/10, 20/20/5, 20+16, 8 + 20/38), [057], [059], [063], [064], [066], [070], [072], [073], [077], [084], [086], [095], [097], [099], [100], [102], [104] — 0 lệch. Các chỗ phụ thuộc thứ tự "Nhóm BG" / My Documents là chỗ TP chưa ghi seed (đã biết, §6) |
| Payload | 0 payload (grep script / alert / OR 1=1 / javascript: / onerror) — case security mô tả bằng lời, đúng brief §5 |
| Hard gate `security-test` | Phủ đủ SEC-1…SEC-12 của TP §5.3 → [016]/[017] (SEC-1), [130] (SEC-2), [018] (SEC-3), [019] (SEC-4), [047] (SEC-5), [048] (SEC-6), [132]/[133] (SEC-7), [147] (SEC-8), [102]–[104] (SEC-9), [148] (SEC-10), [149] (SEC-11), [150] (SEC-12); thêm [049], [050], [084], [097], [131]. Tổng 21 case Security (A 13 + B 8), U-NV "Ngô Thu Hà" xuyên suốt, kiểm cả UI lẫn response/frame (HAR, WS). "Cá nhân / tải thêm không lộ hội thoại ngoài quyền" có 9 case nhóm A ([016], [017], [019], [047]–[050], [084], [097]) → đạt về phủ |
| Q ↔ case | Bảng Q-01…Q-23 (`:231-259`) khớp Note từng case và intake mục "Q bổ sung" (Q-13 [007]/[129], Q-14 [128], Q-15 [127], Q-16 [051]–[058]/[132]/[133], Q-17 [056], Q-18 [037]/[046], Q-19 [036]/[078], Q-20 [139], Q-21 [146], Q-22 [100]/[104]/[158], Q-23 [153]); 12 Q cũ + 11 Q mới = 23 đúng intake; 0 Q chặn toàn cục |
| Gộp part | ID-MAP: 161 dòng part (23A+13B / 35A+6B / 28A+9B / 32A+15B) → 160 (bỏ 1 trùng P4-339 ≡ P1-034 → [129]); tham chiếu chéo `[BLHT_nnn]` trong case đều <= 160, 0 tham chiếu ID part cũ còn sót |
| Độn / trùng | Không có cặp trùng hoàn toàn; gần trùng có lý do riêng ghi ở Purpose/Note ([064]/[071]/[072]/[063] khác nguồn kích hoạt; [092]/[094] khác ở mốc "đã tải xong"). a11y hơi nhiều — SF-6 |

## 3. Lưu ý cho orchestrator (tóm tắt sự cố đã biết, không trừ điểm)

Đã đối chiếu `_notes-dot2-gop.md` mục "Sau gộp — Z05": các chỗ TP lệch / thiếu seed mà case đã đi trước (timestamp "Nhóm BG 01…15" ở [041], [087], [089], [039]; My Documents có trong Tất cả không ở [059], [062]; đáp án Người lạ của U-NV rỗng / U-ADM chỉ "Tạ Minh Khôi" ở [018], [020]; seed mới "Lâm Gia Phúc" [056], thiết bị S-SEND, "Nhóm Thử Lọc P3/P3B" [061]/[141], "Thẻ tạm BLHT" [151], "tai-lieu-10mb.pdf" [141]; AC-07 dùng MA-03 "Phan Thu Uyên" thay MA-01 ở [065]; thứ tự chạy ở `:365-372`; công cụ giữ/thả API ở [089]–[092]) — đều **khớp** với ghi chú, planner sửa TP là đủ. Thêm hai chỗ TP chưa có trong ghi chú: TP §2 (`TP:46`) và §7 (`TP:245`) giới hạn a11y "~5 case" nhưng file có 10 (SF-6); TP `status: Ready` / intake `lane: normal` chưa cập nhật sau Hồng duyệt (đã biết).

## 4. Must-fix (chặn gate)

Không có. 0 critical, 0 high.

## 5. Should-fix

| # | Mức | Case · dòng (`CRNR-BO-LOC-HOI-THOAI.md`) | Vấn đề | Đề xuất (builder: qa-test-case-writer; TP: planner) |
| --- | --- | --- | --- | --- |
| SF-1 | medium (`GA ở Trace` — bài học đợt 1) | [026] `:62`, [038] `:75`, [040] `:77`, [041] `:78`, [046] `:83`, [087] `:133` (Expected dựa page size 20 / `G003:66-67`); [047] `:84`, [048] `:85`, [049] `:86`, [050] `:87`, [097] `:145`, [102] `:152`, [103] `:153`, [104] `:154` (Expected dựa mô hình quyền "chỉ thấy hội thoại gán cho mình") | Hai giả định này nằm ở GA-06 (intake §5: nhân sự assign một phần; TP §8 gán Q-10 "page size 20 → GA-06", Q-12 → GA-06) nhưng Trace các case trên không có `GA-06`, trong khi 28 case khác có GA-06 ở Trace cho cùng giả định ([016]–[019], [059], [084]…) — không nhất quán; brief §4: "dựa GA ghi `GA-nn` ở Trace" | Thêm `· GA-06` vào Trace 14 case trên (sửa cơ học). Nếu muốn giữ "page size 20" ngoài GA thì ghi rõ ở TP §3.1 / Quy ước và Q-10 |
| SF-2 | medium (overclaim trace + phủ AC-17) | [104] `:154` (Trace "BR-08 · BR-01 · AC-17"); ma trận AC `:321`; ma trận BR-08 `:296`; Thống kê AC `:272` | [104] đo mất quyền hội thoại **không mở** ("Vũ Hoàng Duy"; khung chat đang mở "Ngô Bảo Châu") — đó là câu đầu của BR-08 `ZBL:61`, không phải AC-17 (`ZBL:84`: "User mất quyền xem hội thoại **đang mở**" → "Khung chat xử lý theo luồng mất quyền hiện tại"). Hai case đo đúng AC-17 là [102], [103] đều `Chờ Q-04`. Vậy ma trận ghi AC-17 "Phủ một phần" nhờ [104] là phủ gián tiếp; phần Then của AC-17 (khung chat) = 0 phủ cho tới khi Q-04 trả lời. Hồng đã chọn nhãn "Phủ một phần" (ghi chú gộp) nên **không trừ acCoverage**, nhưng Trace nên trung thực | Bỏ `AC-17` khỏi Trace [104] (giữ `BR-08 · BR-01`, Evidence/Nguồn giữ nguyên), hoặc ghi vào dòng AC-17 `:321`: "vế Then (khung chat) chưa phủ — chỉ [102], [103] Chờ Q-04; [104] chỉ phủ BR-08 câu 1". Báo BA: AC-17 là AC duy nhất có Then hoàn toàn phụ thuộc Q chặn |
| SF-3 | medium (hard gate — thiếu hướng tấn công) | Nhóm security: [131] `:194`; TP §5.3 `TP:190-205` | Hard gate "không lộ hội thoại ngoài quyền" mới kiểm **dữ liệu trả về** khi dùng UI bình thường ([131] đọc response, [047]–[050] đếm dòng). Chưa có case nào **thay đổi tham số của request danh sách / tải thêm** (đổi tài khoản Zalo sang "Hải Vy", đổi điều kiện mục lọc, dịch trang tải thêm sang hội thoại gán người khác) rồi gửi lại bằng DevTools / công cụ replay — hướng chính của lỗi IDOR khi "lọc trên tập có quyền xem trước khi tải từng phần" (`ZBL:57`). Lane high-risk nên có | Thêm 1 case nhóm B, Ưu tiên Cao, mô tả bằng lời (không payload): U-NV mở DevTools, lấy request tải danh sách "Cá nhân", sửa tham số tài khoản / trang sang giá trị ngoài quyền (TK-HV, "Khách BG 031…"), gửi lại; Expected `ĐO & GHI`: phản hồi từ chối hoặc rỗng, không chứa hội thoại ngoài quyền (lộ = Blocker). Planner thêm SEC-13 vào TP §5.3 |
| SF-4 | low | [075] `:118`, [077] `:120`, [080] `:123`, [082] `:126` (Precondition "Phân loại … (chọn trước) … S-CHUA") ↔ định nghĩa S-CHUA `:336` | S-CHUA định nghĩa "mở tab mới … giá trị lọc đặt **sau khi mở trang**", còn Precondition 4 case này ghi tài khoản đã "chọn trước" rồi vào S-CHUA — mâu thuẫn thứ tự, và phụ thuộc việc giá trị lọc còn giữ khi mở tab mới (Q-06, GA-04 chỉ chốt F5 cùng tab). Executor có thể làm sai thứ tự và case hỏng | Đổi: bỏ "(chọn trước)" khỏi Precondition; thêm đầu Steps "Bấm 'Phân loại ▾', chọn … " (bước 1), đánh lại số bước Expected; hoặc ghi rõ "chọn trước → F5 → vẫn chưa chọn hội thoại" nếu muốn dựa BR-12 |
| SF-5 | low | B có `❓ Cần chốt` nhưng Note thiếu "KHÔNG tính phủ": [127] `:189`, [128] `:190`, [129] `:191`, [139] `:204`, [146] `:211`, [151] `:218`, [152] `:219`, [153] `:220`, [158] `:226`, [159] `:227`, [160] `:228`; a11y Q-08 thiếu: [138] `:203`, [140] `:205` | Brief §4 + TP §7(6): Q chưa chốt ghi "KHÔNG tính phủ"; ở đợt 1 (trend H1: "13 B có Note KHÔNG tính phủ") các case B ❓ đều có. Trong file này chỉ [148], [149], [119]–[125] có. Không ảnh hưởng phủ (B không tính phủ) nhưng không nhất quán | Thêm "KHÔNG tính phủ" vào Note 13 case trên |
| SF-6 | low (độn / vượt trần TP) | a11y: [119]–[125] `:180-186`, [138] `:203`, [140] `:205`, [159] `:227` | 10 case a11y/tương tác dropdown, TP §2 `TP:46` và §7 `TP:245` đặt trần ~5 (nhẹ, nhóm B). [119] Esc, [120] click ngoài, [121] bấm lại dropdown — cùng một menu, 2–3 bước, cùng câu hỏi Q-08; [159] (EX-5 charter) gần trùng [119]–[121], [124], [138] | Gộp [119]+[120]+[121] thành 1 case nhiều bước (mỗi bước một ĐO & GHI); giữ [122], [123], [124], [125] và [138] (khác ở "nháp/tệp không mất"). Charter [159] giữ vì TP §5.4 EX-5 yêu cầu, nhưng ghi Note "bao gồm [119]–[121] khi chạy thăm dò" |
| SF-7 | low | [113] `:165` (Steps bước 1) ↔ [112] `:164` | [112] ghi "chọn tài khoản 'Lan Anh' nếu form yêu cầu"; [113] không, trong khi Expected bước 3 giả định nhóm mới nằm trong danh sách Lan Anh khi bỏ VIP | Thêm "chọn tài khoản 'Lan Anh' nếu form yêu cầu" vào Steps [113] bước 1 |
| SF-8 | low | [059] `:98`, [074] `:117` | Expected liệt kê "chỉ hội thoại 1:1 của Lan Anh … đúng thứ tự (8 dòng)" nhưng caveat "Gopany Shop OA (Q-02) không kiểm" chỉ nằm ở Note; [011], [015], [030], [055] đã đưa caveat vào Expected | Thêm "(không xét 'Gopany Shop OA', Q-02)" vào Expected bước 2 của [059] và [074] cho nhất quán |
| SF-9 | low | [132] `:196` (SEC-7, B) | Bước 2–3 kiểm "tin mới từ 1:1 ngoài quyền không làm dòng hiện ra ở **Cá nhân**" — vế này đã có chữ trong tài liệu (BR-01 `ZBL:54` "trong phạm vi hội thoại user có quyền xem" + BR-05 `ZBL:58`), theo quy ước Hồng (brief §4) nên là nhóm A, đặc biệt vì là hard gate. TP `TP:200` xếp B (planner quyết định) | Tách [132]: bước Cá nhân → case A (Trace BR-05 · BR-01 · GA-06), phần "Chưa đọc / Tất cả" + frame WS giữ ở B. Nếu planner giữ B thì ghi lý do ở Note |

## 6. Nit / ghi chú

| # | Vị trí | Nội dung |
| --- | --- | --- |
| N-1 | [010] `:42` | Ctrl / Shift + click vào mục menu: Expected "menu đóng; dropdown hiển thị …" là cách hiểu hợp lý của `ZBL:46`, `ZBL:55`, nhưng modifier-key không có trong tài liệu; nếu thực tế menu xử lý khác nên chuyển sang ĐO & GHI ở nhóm B, hoặc rút Expected về "chỉ một mục có tick" |
| N-2 | thứ tự nhóm (skill §2 "Positive → Negative → Edge case" trong mỗi nhóm) | 17 case sai thứ tự trong nhóm: [008] `:39`, [029] `:65`, [031] `:67`, [033] `:69`, [040] `:77`, [041] `:78`, [042] `:79`, [043] `:80` (Negative đứng giữa Positive), [044] `:81`, [055] `:93`, [063] `:102`, [064] `:103`, [076] `:119`, [078] `:121`, [086] `:131`, [093] `:141`, [096] `:144` — sắp xếp lại khi sửa file (không ảnh hưởng nghiệm thu) |
| N-3 | B security `Ưu tiên` | 6 case ghi "Cao (P1)" / "P1 (Cao)" ([132] `:196`, [133] `:197`, [147]–[150] `:213-216`) — skill chỉ cho P1/P2/P3; đổi thành "P1" |
| N-4 | [005] `:36` | Chạy được một lần cho mỗi user (giá trị lọc được giữ — Q-06); Round 2/3 cần user mới hoặc xoá giá trị lọc; Note đã nêu một phần — đưa vào "Thứ tự chạy" `:365-372` |
| N-5 | [062] `:101` bước 4 | Khẳng định dòng My Documents có lại trong Tất cả (vị trí không xét) trong khi TP §3.1 chưa nói My Documents có trong Tất cả — đã nằm trong ghi chú gộp ("planner sửa TP §3.1"); ghi nhận, không trừ |

## 7. Ảnh hưởng chéo

Đồng ý với intake §6 (không có case hiện có kiểm bố cục / bộ lọc danh sách hội thoại, không có case cũ cần sửa). Thêm một lưu ý cho đợt 2: case [056] (Z05) dùng "Gửi Gopany" (`TD0929:113`) cho người chưa kết bạn nhắn lần đầu — cùng chủ đề Người lạ với các feature Z liên quan danh sách hội thoại; không sửa case cũ (brief §7).

## 8. Kết luận

Chất lượng bám nguồn tốt: toàn bộ 160 case trace mã thật, Expected đúng chữ `ZBL`, đếm và thứ tự tính được từ seed, Chờ ↔ KHÔNG tính phủ nhất quán và không đánh Chờ hàng loạt, bài học "GA ở Trace" đợt 1 được áp (0 lệch), hard gate security phủ đủ SEC-1…12 với 9 case Cá nhân / tải thêm ở nhóm A. Không có must-fix. Nên vá cơ học trước khi thực thi: SF-1 (thêm GA-06 ở 14 case), SF-2 (Trace [104] / nhãn AC-17), SF-3 (thêm 1 case can thiệp tham số request cho hard gate), SF-4 (Precondition "chọn trước" ở 4 case S-CHUA); phần còn lại là chỉnh nhẹ. Báo BA: AC-17 (Q-04), AC-09/AC-14 (Q-03), 11 case A Chờ (Q-01…Q-04) là phần chưa phủ khi sign-off.

---

## Loop 1 (18/12) — re-review rút gọn

- Phạm vi: `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md` (nay **161 case = A 118 / B 43**, mã BLHT) + `wiki/qa/test-plans/TP-CRNR-BO-LOC-HOI-THOAI.md` (đã đồng bộ). Mode design · shift-left · lane high-risk · loopIteration 1 · reviewer qa-reviewer · read-only (không sửa case / TP / intake, không git). Tiêu chí: các mục SF của loop 0 (mục 5) + [BLHT_161] + kiểm "sửa không sinh lỗi mới". Giữ nguyên phần loop 0 ở trên.
- Quyết định Hồng 18/12 (brief `OUTLINE-1712/_brief-orchestrator.md` §7 cuối) đã áp: **SF-6, SF-9, N-2 KHÔNG làm (giữ ID)** — không trừ điểm; **AC-17 giữ nhãn "Phủ một phần"** (chưa chốt).
- Kết quả: **gate pass, total 94.00** (loop 0: 91.33); **0 must-fix**; SF loop 0 đã đóng hết (trừ 3 mục Hồng không làm); 0 lỗi mới nghiêm trọng; còn 1 nit mới + các nit cũ.

### L1.1 Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① SF-1 (GA-06 ở Trace 14 case) đóng; SF-2 Trace [104] vẫn có AC-17 nhưng Note / ma trận / Thống kê đã nói thẳng phạm vi (không còn overclaim) — theo quyết định Hồng; còn nit N-1 [010] (modifier key) chưa đụng
    attribution: 5      # ② 118/118 A có Evidence; [BLHT_161] có Nguồn ZBL:54 / ZBL:57 / ZBL:40 + Evidence HAR; không có Passed (design) → không có pass-without-evidence
    contradiction: 5    # ⑤ 0 Expected trái ZBL / TP; [BLHT_161] khớp TP §5.3 SEC-13 từng chi tiết; 4 case S-CHUA hết mâu thuẫn Precondition ↔ S-CHUA
    subtotal: 15
  quality:
    acCoverage: 5       # 21/21 AC, 15/15 BR / request có >= 1 case nhóm A không Chờ (như loop 0; AC-09 / AC-14 / AC-17 phủ một phần theo nhãn đã giải thích)
    caseCompleteness: 4 # không đổi: BR-08 nhóm A không có Edge (chỉ charter B), không có Error theo mã vì tài liệu không nêu; a11y vượt trần TP (SF-6 Hồng không làm — không trừ)
    defectQuality: n/a  # design
    automationStability: n/a
  total: 94.00          # 40*(15/15) + 60*(4.5/5) = 40 + 54
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

Gate: 0 critical / high / must-fix; ⑤ = 5; không có finding thiếu evidence; total >= 85 → pass.

### L1.2 Từng SF của loop 0

| # | Trạng thái | Kiểm trên disk |
| --- | --- | --- |
| SF-1 (GA-06 ở Trace) | **Đóng** | Trace của đủ 14 case ([026], [038], [040], [041], [046], [047]–[050], [087], [097], [102], [103], [104]) đều có `GA-06` (script đọc ô Trace). Script đối chiếu "GA nhắc ở Precondition / Steps / Data / Expected / Note ↔ Trace": 0 case nhắc GA mà Trace thiếu (161 case) |
| SF-2 (AC-17 / [104]) | **Đóng** (theo phương án "ghi rõ phạm vi", nhãn giữ theo Hồng) | Trace [104] vẫn `BR-08 · BR-01 · AC-17 · GA-06`, nhưng Note [104] ghi "đo vế danh sách (câu đầu BR-08 `ZBL:61`) … vế khung chat của AC-17 (`ZBL:84`) chưa phủ, chờ Q-04 ([BLHT_102], [BLHT_103])"; ma trận AC-17 (`:323`), ma trận BR-08 và Thống kê (`:274`) cùng chữ này; nhãn "Phủ một phần" |
| SF-3 (hard gate thiếu hướng can thiệp request) | **Đóng** | [BLHT_161] — xem L1.3. TP §5.3 có SEC-13 (`TP:247`), §2 / §7 cập nhật 22 case security |
| SF-4 (Precondition "chọn trước" ↔ S-CHUA) | **Đóng** | [075], [077], [080], [082]: grep "(chọn trước)" toàn file = 0; bước 1 mới "chọn tài khoản … đóng popup"; số bước Steps / Expected / Evidence đánh lại khớp (script: Expected chỉ dùng số bước có trong Steps, thứ tự tăng; Evidence [077] "bước 3, 4", [080] "bước 3", [082] "bước 3, 4" đúng nội dung) |
| SF-5 ("KHÔNG tính phủ" ở B ❓) | **Đóng** | 13 case B có ❓ ([127]–[129], [139], [146], [148], [149], [151]–[153], [158]–[160]) đều có "KHÔNG tính phủ"; [138], [140] (a11y Q-08) cũng đã có. Chiều ngược: 13/13 case `Chờ Q-` (A 11 + B 2) có "KHÔNG tính phủ" + ❓ |
| SF-6 (gộp a11y) | Không làm — Hồng | Giữ ID; không trừ điểm. TP §2 ghi rõ "10 case, SF-6 chờ Hồng" |
| SF-7 ([113] chọn tài khoản) | **Đóng** | [113] bước 1 có "chọn tài khoản 'Lan Anh' nếu form yêu cầu" |
| SF-8 (caveat OA) | **Đóng** | [059], [074] Expected bước 2 có "(không xét "Gopany Shop OA", Q-02)" |
| SF-9 (tách [132]) | Không làm — Hồng | Giữ nguyên; TP ghi chú SF-9 chờ Hồng; không trừ điểm |
| N-3 (Ưu tiên P1) | **Đóng** | [132], [133], [147]–[150] đều `Ưu tiên: P1`; 161/161 case có `Ưu tiên: P1/P2/P3` |
| N-2 (thứ tự nhóm) | Không làm — Hồng | Giữ ID; không trừ điểm |
| N-1, N-4, N-5 | Còn (nit, không yêu cầu sửa) | [010] modifier key, [005] chạy một lần / user, [062] My Documents (TP đã sửa §3.1) — không ảnh hưởng gate |

### L1.3 [BLHT_161] (`CRNR-BO-LOC-HOI-THOAI.md:230`, nhóm B, Security, SEC-13)

| Kiểm | Kết quả |
| --- | --- |
| Trace có thật | `BR-04 (liên quan) · BR-01 (liên quan) · GA-06` — đúng dạng nhóm B; BR-04 = `ZBL:57`, BR-01 = `ZBL:54`, đều tồn tại và đúng nội dung; GA-06 đã duyệt 17/12 (quyền một phần, U-NV chỉ thấy hội thoại gán cho mình) |
| Mô tả bằng lời, không payload | Đạt: Steps chỉ "sửa giá trị tham số tài khoản / trang bằng giá trị thật lấy từ phiên U-ADM", Note ghi rõ "không dùng request / payload nguyên dạng"; grep script / SQL / alert / javascript: = 0 |
| ĐO & GHI | Đạt: 5/5 bước Expected bắt đầu `ĐO & GHI` (mã HTTP, nội dung phản hồi, số bản ghi) kèm "kỳ vọng tham chiếu" (từ chối / rỗng, không có "Bùi Thế Anh", "Quách Mỹ Duyên", "Âu Quốc Việt", "Nhóm Đối tác Hải Vy", "Khách BG 031…055"; lộ = Blocker). Vế "phản hồi từ chối / rỗng" không có chữ trong tài liệu → đúng chỗ ở nhóm B |
| Ưu tiên · Loại | `Ưu tiên: P1`; `Loại: QA bổ sung — security-test (SEC-13…)`; có "Lý do thêm"; Evidence HAR 2 phiên + screenshot |
| Khớp TP §5.3 SEC-13 (`TP:247`) | Khớp: 2 phiên (U-NV "Ngô Thu Hà" / U-ADM "Quản trị Blht"), sửa tham số tài khoản sang "Hải Vy" (TK-HV, ngoài quyền), sửa trang / vị trí sang lần tải chứa "Khách BG 031" và trang kế sau trang cuối, F5 rồi tải lại "Cá nhân"; cột Case của TP trỏ [BLHT_161], Trace TP trùng Trace case, "B (P1), ĐO & GHI". Seed khớp TP §3.1 (HV-01/HV-02/HV-N1/HV-G1, "Khách BG 001…030" gán U-NV / 031…055 gán Hoàng Minh Đức, page size 20 → 20 / 10 như [047]). Công cụ replay có ở TP §5.1 / Entry (`TP:60`, `TP:209`) |
| 15 ô · Round | 15 ô đủ, Round 1/2/3 `Todo`, Error Code / Date / Tester trống |
| Tự dựng / khôi phục | Case không đổi trạng thái hệ thống (chỉ đọc + gửi lại request) nên không cần Hậu điều kiện |

Nit mới (N-6, không trừ điểm): Note [161] còn ghi "TP §5.3 chưa có SEC-13, planner bổ sung" — TP nay đã có SEC-13 (`TP:247`); nên đổi thành "đã có ở TP §5.3 SEC-13" khi đụng file lần sau.

### L1.4 Kiểm "sửa không sinh lỗi mới" (script trên 161 hàng)

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 161 hàng `[BLHT_nnn]` liên tục 001–161, không trùng; **161/161 đủ 15 ô**; A = 001–118, B = 119–161; bảng Round 1/2/3 = 161 |
| Expected ↔ Steps | 161/161: mọi số bước ở Expected có trong Steps và tăng dần; 0 "ĐO & GHI" ở nhóm A; 43/43 nhóm B có ĐO & GHI |
| Chờ ↔ KHÔNG tính phủ | 13 case `Chờ Q-` = A 11 ([015], [022], [023], [030], [032], [035], [036], [073], [079], [102], [103]) + B 2 ([148], [149]); 13/13 đủ "KHÔNG tính phủ" và ❓; ma trận BR / AC liệt kê đúng các case này ở cột "Chờ", không tính phủ |
| Note | 118/118 A có `Evidence:`; 43/43 B có `Ưu tiên` + "Loại: QA bổ sung" |
| Thống kê | Khớp thực đếm: A Positive 56 / Negative 5 / Edge 42 / UI 2 / Security 13; B Edge 16 / UI 14 / **Security 9** / Performance 4; tổng 161 (A 118 · B 43); Chờ 13 (A 11 · B 2); B ❓ = 13 (danh sách ID khớp); dòng hard gate có SEC-13 [161]; ma trận BR (15/15: 10 đã phủ + 5 một phần) và AC (21/21: 18 + 3) khớp Trace; TP §5.3 / §7 (161 = 160 + [161]; security 22 = A 13 + B 9) khớp |
| GA ở Trace | 0 case nhắc GA ở Precondition / Steps / Data / Expected / Note mà Trace thiếu; Trace chỉ GA-01…06 |
| Tham chiếu chéo | Max `[BLHT_nnn]` được nhắc trong file = 161; 0 ID part cũ |
| Payload | 0 |
| Dòng Lịch sử 18/12 | Liệt kê đúng các mã đã sửa (đối chiếu SF-1/2/3/4/5/7/8, N-3 với nội dung thật: khớp); ghi đúng "Chưa làm: SF-6, SF-9, N-2" |

### L1.5 Còn lại sau loop 1

- **Must-fix: 0.**
- **Should-fix: 0 mới.** Không-làm theo Hồng: SF-6 (a11y 10 case so trần ~5), SF-9 ([132] vế Cá nhân ở B), N-2 (thứ tự trong nhóm) — không trừ điểm.
- **Nit:** N-1 [010] (Ctrl / Shift + click ngoài chữ tài liệu), N-4 [005] chạy một lần / user, N-5 [062] My Documents (TP đã bổ sung), **N-6** Note [161] stale về TP.
- **Báo BA (không đổi so loop 0):** AC-17 (Q-04) là AC duy nhất có vế Then hoàn toàn phụ thuộc Q; AC-09 / AC-14 (Q-03); 11 case A Chờ (Q-01…Q-04).
- `nextAction: continue-to-qa-wiki-logger`.
