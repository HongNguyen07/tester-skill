# REVIEW-CRNR-PHO-NHOM (PHNH, Z07) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-CRNR-PHO-NHOM.md` (428 dòng) + `wiki/qa/test-cases/CRNR-PHO-NHOM.md` (229 case = A 184 / B 45, mã PHNH, gộp từ 7 part, ID-MAP `wiki/qa/test-cases/_parts-CRNR-PHO-NHOM/ID-MAP.md`) + `wiki/qa/intake/INTAKE-CRNR-PHO-NHOM.md` (GA-01…11, mục "Q bổ sung từ Phase 3" Q-19…37). Nguồn đối chiếu: `tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung vai trò phó nhóm.md` (288 dòng, tiền tố `ZPN:`).
- Mode: design · shift-left · loopIteration 0 · lane **high-risk**, hard gate `security-test` (SEC-1…15) + `cross-service-e2e` (E2E-1…10) · reviewer: qa-reviewer · 2026-12-18 · read-only (không sửa case / TP / intake; planner đang sửa TP song song, các mục TP đang sửa không tính là lỗi).
- Kết quả: **gate pass, total 94.00** (headline = đếm nghiêm, 0 AC bị loại khỏi mẫu số); 0 critical / high; **0 must-fix**; 3 should-fix; 8 nit.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① mọi case A trace mã gốc có thật (CR/NR/UF/EP/QT1-n/QT2-n/QT3-n/BR/AC/TOAST/NOTI/MIG + phủ định ZPN:49-56); 0 no-such-ac; 0 out-of-spec trong nhóm A; GA chỉ GA-01…11 đã duyệt, GA-12/13 chưa duyệt = 0 chỗ dùng làm căn cứ; case B đều có "Loại: QA bổ sung" + Ưu tiên
    attribution: 5      # ② trích "…" khớp dòng và chữ với ZPN (QT1-n = 129+n, QT2-n = 150+n, QT3-n = 164+n, BR-n = 177+n, AC-n = 247+n, TOAST 222-227, NOTI 236-241, MIG 280-282); Evidence ở Note; Chờ ↔ "KHÔNG tính phủ" 9/9 (A) + 7/7 (B)
    contradiction: 5    # ⑤ 0 Expected trái nguồn / contract; vế chưa chốt đều Chờ Q hoặc ĐO & GHI; AC-25[1] không chấm thứ tự (GA-12 chưa duyệt), [181] Chờ Q-20
    subtotal: 15
  quality:
    acCoverage: 5       # headline 26/26 AC, 36/36 BR, QT1 14, QT2 7, QT3 7, CR 6, NR 2, UF 3, EP 3, TOAST 6, NOTI 6, MIG 3 + phủ định ZPN:49-56 8/8 có >= 1 case nhóm A KHÔNG Chờ. AC bị loại khỏi mẫu số: KHÔNG CÓ -> đếm nghiêm cũng 100%
    caseCompleteness: 4 # Happy / Edge / Error đủ ở phần lớn AC; trừ 1 vì phủ một phần QT1-11 (vế "tạo ghi chú", Q-26) / BR-33 (Q-09) và vài cụm gần trùng (N-3, N-4)
    defectQuality: n/a      # design
    automationStability: n/a  # chưa cấu hình automation
  total: 94.00          # 40*(15/15) + 60*(4.5/5) = 40.0 + 54.0
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

Ghi chú gate: không critical / high; ⑤ = 5; không finding thiếu evidence; total >= 85 → pass theo SCORING. **Hai số acCoverage (HB-064):** headline = 100%, đếm nghiêm = 100% (0 AC chỉ có case `Chờ Q`) — trùng nhau, cùng phía ngưỡng 85 (94.00 / 94.00). **AC bị loại khỏi mẫu số: không có.**

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| `chk.py ... CRNR-PHO-NHOM.md PHNH` | 0 lỗi |
| Cấu trúc | 229 hàng `[PHNH_nnn]` liên tục (A 001–184 ở dòng 26–258, B 185–229 ở dòng 259–318), 15 ô mỗi hàng; Round 1/2/3 = `Todo`; Expected bắt đầu bằng số bước có trong Steps |
| Thống kê (dòng 363–382) | Khớp thực đếm: Chờ 16 (A 9: [097][100] Q-08, [107][108] Q-11, [133] Q-09, [181] Q-20, [182][183] Q-05, [184] Q-06; B 7: [192] Q-24, [193] Q-25, [198][199] Q-12, [214] Q-31, [217][218] Q-13) |
| Chờ ↔ "KHÔNG tính phủ" | 16/16 có `❓` + "KHÔNG tính phủ"; không Q nào Chờ hàng loạt (Q-01/Q-03 có GA-01/GA-03 theo mặc định Hồng) |
| GA ↔ Trace | Mọi GA-nn nhắc ở Steps / Expected / Note đều có ở Trace; GA-12/13 = 0 chỗ làm căn cứ (xem N-2 cho GA-03 thiếu nhất quán) |
| Payload | 0 payload; [222] (SEC-14) mô tả chuỗi bằng lời, mẫu lấy từ checklist bảo mật nội bộ |
| Nhóm B | 45/45 có ĐO & GHI hoặc ghi rõ là QA bổ sung; ngoại lệ [195][196] xem SF-2 |
| Ma trận BR / AC | Dựng lại từ cột Trace: khớp, ngoại trừ N-1 |

### Ma trận quyền QT1 / QT2 / QT3 (trưởng / phó / thành viên)

Đủ ô: QT1 (14 mục) · QT2 (7) · QT3 (7) đều có case A không Chờ; vai trò × (có / không quyền Quản lý nhóm / Admin) phủ ở [007]–[015] (icon ⋮ và popover), [016]–[019] (xóa), [021][022] (ép trái quyền), [024]–[029] (thêm / gỡ phó), [066]–[076] (QT1-11 năm mức "Chỉ trưởng và phó nhóm"), [088]–[094] (popup Cài đặt nhóm). Hai vế phủ một phần: QT1-11 vế "tạo ghi chú" (SF-1), BR-33 (Q-09).

### SEC-1…15 (hard gate security-test)

Đối chiếu TP §5.3 + ID-MAP §4 + file case: đủ 15 mục, mỗi mục có ≥ 1 case, thao tác trái quyền ép bằng lời theo Quy ước 8 (DevTools Network blocking + Copy as fetch, không payload): SEC-1…10 qua [021][022][048]–[051][056][058][064][065][086][087][147][148]; SEC-11 [158][159] **phủ một phần** (đúng mặc định Hồng); SEC-12 [098][099][100] ([100] Chờ Q-08, bước ép vẫn mô tả đủ); SEC-13 [149][150][216] ([216] nhóm B, Q-21 có thể đóng → sang A); SEC-14 [222] nhóm B; SEC-15 [041]. Ngoài bảng TP: [057] [081] (đề nghị planner bổ sung vào SEC — TP đang sửa §5.3 nên không tính lỗi).

### E2E-1…10 (hard gate cross-service-e2e)

Đủ 10 mục, mọi case trong bảng quan sát hai phía (Gopany + app Zalo): E2E-1 [024][025][026] · E2E-2 [030][031] · E2E-3 [037][038] · E2E-4 [110]–[113] · E2E-5 [023] · E2E-6 [114][115][116] · E2E-7 [118][119] · E2E-8 [077][078][082][167][169][170][175] · E2E-9 [171][172] · E2E-10 [125][126][129].

### Khả thi seed + thứ tự chạy

Seed U-ADM/U-QL/U-NQ/U-MT, TK-B/C/D, nhóm N1–N10, N6-01…06, N7, NP3, NC-1…5, CD-1 đều có ở TP §3.1; không case nào dùng nhóm / TK ngoài bảng. Case đảo trạng thái (thêm / gỡ phó, xóa thành viên, MIG) có baseline BL-* hoặc thủ tục TT-EP/EP2/EP3/ES/EL/EN trong TP; MIG 1 lần / Round (Round 2 / 3 `NA`) khớp [109][134][179]. TP đang sửa mục seed bổ sung và thứ tự chạy → chỉ ghi nhận, không tính lỗi.

## 3. Must-fix

Không có.

## 4. Should-fix

- **SF-1 — QT1-11 vế "tạo ghi chú" chưa có case.** `CRNR-PHO-NHOM.md:350` (Q-26), `:372`, `:413`; case [PHNH_074][PHNH_075] (dòng 118–119) chỉ phủ "nhắc hẹn loại Mọi người". Đề xuất: giữ "phủ một phần" nhưng thêm vào ma trận QT1-11 (dòng 413) câu "vế ghi chú: KHÔNG tính phủ (Chờ Q-26)", và thêm 1 case Chờ Q-26 (nhóm A, ❓ + "KHÔNG tính phủ") đủ bước để chạy ngay khi Q-26 chốt; hoặc ghi vào Note [074] rằng ghi chú chưa phủ.
- **SF-2 — [PHNH_195] (dòng 278) và [PHNH_196] (dòng 279) là nhóm B nhưng Expected khẳng định như requirement.** [195] bước 3–5 (tên / avatar hiện ngay, về giá trị cũ) và [196] bước 2–3, 5 (nút Lưu disabled / enabled, tên không đổi) không dùng ĐO & GHI; nguồn là G008 UC-04, không phải ZPN. Đề xuất: đổi các bước đó sang "ĐO & GHI: …" và để Fail điều kiện nằm ở Note, hoặc chuyển sang nhóm A với Trace `G008 UC-04` + Evidence nếu QT1-08 / QT2-03 chấp nhận G008 UC-04 làm căn cứ.
- **SF-3 — Thống kê dòng 374 ("Nhóm B đều KHÔNG tính phủ") lệch với thực tế.** Chỉ 7 case B Chờ có "KHÔNG tính phủ"; các case B khác ([195][196][197][200][201][222]) không Chờ. Đề xuất sửa câu thành "Nhóm B không tính vào phủ requirement; 7 case B Chờ Q có ❓ + KHÔNG tính phủ".

## 5. Nit

- **N-1** Ma trận BR / AC liệt kê case mà cột Trace của case không chứa mã tương ứng: 46 tham chiếu (vd dòng 390 CR-01 liệt kê [031][024][125][004]; dòng 391 CR-02 liệt kê [085][013][007][062]; dòng 397 NR-02 liệt kê [175][174][034][169][172]; dòng 499 AC-01 liệt kê [005]; dòng 508 AC-08 liệt kê [023]). Đề xuất: thêm mã vào Trace hoặc ghi "(liên quan)" ở ma trận.
- **N-2** GA-03 không nhất quán ở Trace: [055][126][129][130] (user U-NQ / W-NQ) dựa quyền không Admin nhưng Trace không có GA-03 như các case cùng loại.
- **N-3** [017] và [023] (dòng 47 / 53) gần trùng phần "phó xóa G"; tách rõ [017] chỉ Gopany, [023] chỉ luồng hai phía hoặc gộp Note.
- **N-4** [024] và [025] (dòng 55 / 56) gần trùng bước thêm phó; ghi rõ khác biệt (tên gợi nhớ vs hiệu lực mọi nơi) ở Purpose.
- **N-5** Giả định NRTT / Quy ước 15 ở [002][003][135][137] nên ghi nguồn giả định trong Note thay vì chỉ ở Quy ước.
- **N-6** [118] (dòng 173) vs AC-22: Expected đang theo Q-32 chưa chốt; thêm "Theo giả định Q-32" vào Note.
- **N-7** Trích dòng DTNH ở một số Note lệch vài dòng so với nguồn; kiểm lại trước khi chạy.
- **N-8** Q-33 / Q-34 trùng số với feature khác (số Q riêng từng feature); đề nghị luôn ghi kèm tiền tố feature khi nhắc từ ngoài file này.

## 6. Điểm cần Hồng quyết

1. GA-12 / GA-13 (TP §8.1) chưa duyệt: giữ AC-25[1] không chấm thứ tự và [181] Chờ Q-20 — duyệt hay chờ BA.
2. Q-21 có thể đóng → chuyển [216] từ nhóm B sang A (tăng phủ SEC-13).
3. SEC-11 phủ một phần ([158][159]): chấp nhận hay đề nghị Dev cung cấp công cụ (Q-14).
4. SF-1 / SF-2: thêm case Chờ Q-26 và chuyển [195][196] sang ĐO & GHI hay A.

## Re-review loop 1 (18/12)

- Mode: design · shift-left · loopIteration 1 · re-review rút gọn · reviewer: qa-reviewer · read-only (không sửa case / TP / intake / ID-MAP). Phạm vi: xác minh SF-1…SF-3, N-1…N-8 của loop 0 đã đóng đúng; TP sau 2 lượt planner khớp file case. File case 229 case (A 184 / B 45); `chk.py` → `rows 229 lientuc True dup [] cho 16`, `err []`. Đối chiếu bản trước sửa (bản sao trong scratchpad `fix_PHNH/`) với file hiện tại: 63 hàng đổi (46 hàng sửa cột Trace, 27 hàng sửa Note, 2 hàng sửa Expected = [195], [196]); ID, Round, Chờ không đổi.
- Kết quả: **gate pass, total 94.00** (headline = đếm nghiêm, 0 AC bị loại khỏi mẫu số); 0 critical / high; **0 must-fix**; 1 should-fix mới (SF-4, TP + file case, medium); 2 nit mới (N-9, N-10). Các điểm mặc định của orchestrator / Hồng (SF-1 không thêm case Q-26, SF-2 [195][196] giữ B, GA-12/13, Q-21 → [216], SEC-11 một phần) **không tính là lỗi, không trừ điểm**.

### 1. Trạng thái từng mục loop 0

| Mục | Trạng thái | Xác minh trên disk |
| --- | --- | --- |
| SF-1 | Đóng theo mặc định (không thêm case) | Ma trận QT1-11 (`CRNR-PHO-NHOM.md:413`) ghi "vế 'tạo ghi chú': chưa có case — Chờ Q-26, KHÔNG tính phủ"; Q-26 (`:350`) ghi "chưa có case (sẽ viết khi BA trả lời)"; Thống kê (`:372`) ghi QT1-11 phủ một phần; điểm Hồng quyết 4 (`:682`); TP Q-26 (`TP:477`) + §9.2 điểm 4 (`TP:513`) khớp. [074][075] vẫn chỉ nhắc hẹn "Mọi người" |
| SF-2 | Đóng theo mặc định (giữ B) | [195] (`:278`) bước 3, 4, 5 và [196] (`:279`) bước 2, 3, 4, 5: mọi Expected bắt đầu "ĐO & GHI: …", mong đợi so với G008 UC-04 (`G008:130-132`, `:135`, `:143`, `:302` đọc lại đúng chữ), "khác → ghi Actual, báo BA, không kết luận Fail"; Note ghi "Nhóm B → ĐO & GHI … KHÔNG tính phủ" + "CẦN Hồng quyết (chưa chốt)"; Trace `QT1-08 (liên quan) · G008 UC-04` / `QT2-03 (liên quan) · G008 UC-04`. TP §7.0 P3, §1 regression, §9.2 điểm 4b khớp |
| SF-3 | Đã đóng | Thống kê (`:374`) nay: "Nhóm B (45) … không tính vào phủ requirement … Note của cả 45 case B ghi 'KHÔNG tính phủ': 7 case Chờ Q + 38 case không Chờ". Script: 45/45 case B có "KHÔNG tính phủ" ở Note (bản loop 0: 39/45, thiếu [195], [196], [197], [200], [201], [222]; nay [197], [200], [201], [222] có câu "Nhóm B (QA bổ sung) — KHÔNG tính phủ requirement", [195], [196] có "KHÔNG tính phủ" trong dòng "Nhóm B → ĐO & GHI …") |
| N-1 | Đã đóng (xem mục 2) | 66 cặp Trace thêm mới đều thật; 9 cặp bỏ khỏi ma trận không làm mất phủ mã nào |
| N-2 | Đã đóng | GA-03 vào Trace [055], [126], [129], [130] (+ câu "Theo GA-03 (đã duyệt) … BA trả lời Q-03 khác → lật case" ở Note cả bốn). GA-03 ở Trace nay 11 case A, khớp Q-03 (`:327`), TP §3.1 (`TP:71`), TP Q-03 (`TP:454`) |
| N-3, N-4 | Đã đóng | [017] / [023] và [024] / [025]: Note có đoạn "Phân biệt với …" nêu đúng vế mỗi case chấm (đọc lại 4 case, bước + Expected đúng như Note mô tả). Giữ cả bốn; Quy ước / ma trận ghi "(Review loop 0 N-3 / N-4)" (`:684`) |
| N-5 | Đã đóng | [002] (Giả định NRTT:373, NRTT:221), [003] (Quy ước 15 mục 3), [135], [137] (NRTT:477, NRTT:80, NRTT:300) có dòng "Giả định (không mở Q) …" ở Note |
| N-6 | Đã đóng | [118] Note: "Theo giả định Q-32 (chưa chốt; không chặn, gửi BA) … case viết theo QT3-06; vế popover theo vai mới ở [PHNH_119]" |
| N-7 | Đã đóng | [178] / [227] trích `DTNH-NR:50` (NR-02) và `DTNH-NR:67` (AC-08): mở `tailieu/[NR] [ZALO CHAT] Bổ sung thao tác đổi tên nhanh …md` dòng 50 / 67 đúng chữ; ảnh hưởng chéo trích `NR-DOI-TEN-NHANH.md:127-134` = [DTNH_78]…[DTNH_85] đúng; `G008:130-132` / `:302` đúng |
| N-8 | Đã đóng | Q-33 / Q-34 ghi tiền tố "PHNH Q-33 / PHNH Q-34" và "số Q riêng Z07" ở `CRNR-PHO-NHOM.md:321`; TP `TP:448`, `TP:363`, `TP:484-485` cùng chú thích; intake mục "Q bổ sung" (`INTAKE:267`) cũng có |

### 2. N-1 — 66 cặp Trace mới + 9 cặp bỏ khỏi ma trận

- **Đếm:** so bản trước / sau, cột Trace thêm 57 cặp mã yêu cầu + 9 cặp phủ định ("— · §3.1 (ZPN:45)", "§3.2 (ZPN:53 / 55)", "§7.3 (ZPN:161)") = **66**, khớp lời writer; thêm 4 GA-03 (N-2), không cặp nào bị xóa khỏi Trace.
- **Lấy mẫu 45 cặp (≈ 60 / 66 cặp, 42 case) — đọc Steps / Expected / Note từng case**, đều có Expected thật sự kiểm vế đó, không có cặp "thêm mã cho khớp ma trận": CR-01 ↔ [024][025][029][030][031][125] (nhãn Phó nhóm ở Sidebar / danh sách chọn trưởng mới, đồng bộ App-D / App-C / hội thoại TK-C, TK-D không tải lại); CR-02 ↔ [009][010][011][012][062][085] (popover phó chỉ "Xóa khỏi nhóm", không icon đổi tên, Thêm thành viên / Link nhóm theo quyền Gopany); QT1-04/05/06 ↔ [013] (6 dòng không icon ⋮ với TK thường), [010] (dòng B, E, C không icon), [007] (dòng B không icon); QT2-01 ↔ [009]; QT1-07 ↔ [150] (NC-4 không icon "…", checkbox disable); QT1-08 ↔ [062]; QT1-09 ↔ [088]; QT2-04 ↔ [109] (b4: mọi điều khiển disable + note có cụm "trưởng và phó nhóm"); AC-01 ↔ [005]; AC-08 ↔ [023] (chuỗi Gopany ↔ App-G, App-B); AC-09 ↔ [090]; AC-20 ↔ [151] (card hiển thị "Kết thúc bình chọn" — khớp ghi chú ma trận "vế card hiển thị thao tác"); CR-06 / UF-03 ↔ [017] (popover → popup xác nhận); NR-01 / BR-04 / BR-24 ↔ [037][038] (D vẫn thường hai bên, không thông báo); BR-24 ↔ [042][043] (b5 không có thông báo); BR-26 ↔ [024]; NR-02 ↔ [027][028][033][034][169][170][171][172][174][175] (NOTI-01…05 trong đoạn chat); BR-27 ↔ [167][170][174]; phủ định ZPN:45 ↔ [088][090][091][094]; ZPN:53 ↔ [048] b3 (tự gỡ vai trò, ép yêu cầu); ZPN:55 ↔ [005] (thứ tự O-SB / O-DS); ZPN:161 ↔ [007][010][015] (dòng chính TK / dòng trưởng không icon).
- **Ma trận ↔ Trace dựng lại bằng script** (BR + AC, ID trong ngoặc "phụ" tính, case "B" loại): bản trước 36 cặp lệch; bản hiện tại **0 lệch** (4 báo giả ở dòng gộp "EP-01 / EP-02" là do script tách "/", đối chiếu tay: [024][046] có EP-01, [030][047] có EP-02).
- **9 cặp bỏ khỏi ma trận** (CR-01: [004][026][027][028]; CR-02: [007][008][013]; NR-02: [026]; NOTI-01: [111]) — case đó thực sự không kiểm vế (vd [004] = BR-01, [111] chỉ NOTI-02). **Không mất phủ nào:** script độc lập từ cột Trace: 119 / 119 mục (AC 26, BR 36, QT1 14, QT2 7, QT3 7, CR 6, NR 2, UF 3, EP 3, TOAST 6, NOTI 6, MIG 3) đều có ≥ 1 case nhóm A không Chờ (CR-01 còn [002][003][005][110][123][125][128]…, CR-02 còn [048][050][053][060][082]…, NR-02 / NOTI-01 còn nhiều case). 0 mục chỉ có case Chờ.

### 3. TP sau 2 lượt planner

| Kiểm | Kết quả |
| --- | --- |
| `[PHNH_` trong TP | 179 ID khác nhau, **0 ID không tồn tại** (max 229); mọi khoảng `[a]–[b]` hợp lệ; ID cũ (`PHNH_>229`) chỉ ở §7.1 bảng lịch sử, gạch ngang và gắn "→ ID mới" (`TP:418-428`). Nghĩa đúng — đối chiếu Purpose của ~75 ID được TP nêu tên: EX-1…6 ([209][164][189][190][215][210]), A11Y-1…5 ([186][187][203][225][191]), PERF-1…3 ([211][223][188]), SEC-8 [213], SEC-15 [041], SEC-14 [222], Chờ Q-05…Q-37 từng ID (Q-23 [190], Q-24 [192], Q-25 [193], Q-27 [200], Q-28 [205], Q-29 [204], Q-30 [206], Q-31 [115][214], Q-35 [227], Q-36 [228], Q-37 [229]) |
| SEC (43) | Bảng TP §5.3 vs "Hard gate" của file case (`:537-554`): **43 case khớp tập 43 / 43**; TP có thêm [044][045] chỉ ở cột Ghi chú SEC-7 ("cùng cơ chế"), file case cũng ghi cùng chữ — không phải case gắn mã SEC. A 40 + B 3 ([213][216][222]); TP §2 (`TP:51`) "Security A 33 + B 4" là thống kê loại case, khớp |
| E2E (29) | TP §5.4 vs file case: **29 / 29 khớp**, toàn nhóm A |
| §5.1 Entry | Baseline BL-ORD / BL-N10 / BL-N10-CHAT / KP-N2-P7 khớp Quy ước 7, 2; danh sách case cần công cụ Dev: file case 12 ID, TP 13 ID — chỉ thêm [101] đúng như TP ghi "(+ [PHNH_101] theo Note)" và Quy ước 8 (`:642`) HOLD có [101]; danh sách công cụ ép 22 ID khớp 22 / 22; Chờ 16 khớp Thống kê |
| §3.3 | 12 / 12 gạch đầu dòng của Quy ước 8 có ở TP §3.3 giống chữ (chỉ đổi "TP §5.1" → "§5.1"); chuỗi script [222] ở `TP:194` mô tả bằng lời; **0 payload** ở file case, TP |
| §8 Q-22…37 | 16 Q khớp bảng Q file case (`:346-361`) về nội dung và ID case (script so ID: lệch duy nhất là phần chữ "[PHNH_185]→[PHNH_186]" trong Q-26 và "[119]" trong Q-32, đều là chữ giải thích, không phải ID liên quan); khớp intake "Q bổ sung từ Phase 3" (`INTAKE:267-292`): mã tạm Q-P1-01…Q-P7-03, Q chặn 3 case B + Q-20 một case A |
| §7.0 | Phân bổ A 23 / 29 / 35 / 22 / 25 / 27 / 23 = 184, B 6 / 4 / 7 / 7 / 6 / 7 / 8 = 45, số case 29 / 33 / 42 / 29 / 31 / 34 / 31 = 229, Chờ 16 — khớp |
| §9 | §9.2 (chưa chốt) giữ đúng các điểm mặc định: GA-12 / 13, Q-21 → [216], SEC-11, Q-26 (thêm case hay không), [195][196], giả định đọc chữ — **không** biến thành quyết định. Riêng §9.1 + `TP:18` + Quy ước 15 gán nhãn "ĐÃ CHỐT" cho vài mục chưa có nguồn Hồng — xem SF-4 |

### 4. Should-fix / nit mới

- **SF-4 (medium, TP + file case) — nhãn "ĐÃ CHỐT" gán cho điểm chưa có quyết định Hồng; `TP:18` mâu thuẫn `TP:504`.** `TP:504` (§9.1 "ĐÃ CHỐT") và `CRNR-PHO-NHOM.md:672` ("Chính sách Hồng (ĐÃ CHỐT)") ghi: "cần công cụ Dev → `Blocked (Chờ Q-14)`; MIG chạy 1 lần / Round, Round 2 / 3 `NA`". Brief §7 và intake không có quyết định Hồng nào về hai điểm này (`Blocked (Chờ Q-14)` là cách xử lý của planner ở intake Q-14 `INTAKE:194`; "MIG 1 lần / Round, Round 2 / 3 NA" là thiết kế planner / writer, `TP:384`, Quy ước 7). Phần "Q-01 / Q-03 không Chờ hàng loạt" thì có cơ sở (brief §4 + GA-01 / GA-03 đã duyệt) — nhưng `TP:18` lại ghi "(cần Hồng xác nhận — mục 9 điểm 1)", trong khi §9 điểm 1 nay là GA-12 / 13 (con trỏ treo) và §9.1 gọi chính vế đó là "ĐÃ CHỐT" → hai nơi mâu thuẫn nhau. Đề xuất: bỏ "cần công cụ Dev → Blocked (Chờ Q-14); MIG … NA" khỏi §9.1 (`TP:504`) và Quy ước 15 (`:672`), chuyển sang §9.2 điểm 5 "Mặc định đang áp, chưa xác nhận"; sửa `TP:18` trỏ đúng §9.2 hoặc bỏ "(cần Hồng xác nhận …)". Không đổi Expected, không đổi ID. Không trừ điểm ② (nhãn trong danh sách chính sách, 1 trong 3 vế sai), nhưng cần sửa trước khi Hồng đọc §9.
- **N-9 (nit, TP)** `TP:330` EX-2 ghi "Hai phiên Gopany cùng xem N2 (2 user): phiên 1 thêm phó; phiên 2 thấy nhãn + đúng 1 NOTI-01", còn [PHNH_164] (`CRNR-PHO-NHOM.md:230`) là **bốn** cửa sổ (W-QL, W-QL2, W-ADM, W-NQ), thêm rồi gỡ G. Đề xuất sửa TP §5.5 EX-2 cho khớp.
- **N-10 (nit, TP)** `TP:353` "Review: … (Phase 8, chưa có)" — review loop 0 đã có từ trước (file này). Đề xuất ghi "loop 0 + loop 1".

### 5. Điểm cần Hồng quyết (giữ nguyên mặc định, KHÔNG trừ điểm)

1. GA-12 / GA-13 (`TP:494-495`): duyệt hay giữ [169] không chấm thứ tự + [181] Chờ Q-20.
2. Q-21 → đóng theo `NRTT:477` / `NRTT:459` rồi chuyển [216] sang nhóm A.
3. SEC-11 phủ một phần ([158][159]): chấp nhận, hay dựng cộng đồng nháp tiêu hao.
4. Q-26: có thêm 1 case nhóm A `Chờ Q-26` không (nếu có → dịch ID nhóm B +1, TP đồng bộ lại).
5. [195][196]: giữ nhóm B (ĐO & GHI) hay chuyển nhóm A với Trace `… · G008 UC-04` (đổi ID, TP đồng bộ).
6. (Mới, SF-4) xác nhận hai mặc định "Blocked (Chờ Q-14) khi thiếu công cụ Dev" và "MIG 1 lần / Round, Round 2 / 3 NA" — hay đã nằm trong quyết định nào của Hồng; chưa thì hạ xuống "mặc định đang áp".

### 6. Score (theo `wiki/SCORING.md`)

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 229 case trace mã gốc thật; 66 cặp Trace mới đều có Expected kiểm đúng vế; GA chỉ GA-01…11 đã duyệt, GA-12/13 = 0 chỗ làm căn cứ; 0 payload
    attribution: 5      # ② Evidence 184/184 case A; Chờ ↔ "KHÔNG tính phủ" 16/16 (A 9 + B 7), nhóm B 45/45 ghi KHÔNG tính phủ; trích DTNH-NR:50/67, G008:130-132/302 đúng dòng; SF-4 là nhãn trong danh sách chính sách, không phải trích sai
    contradiction: 5    # ⑤ 0 Expected trái nguồn; ma trận BR/AC ↔ Trace 0 lệch; SEC 43/43, E2E 29/29 khớp TP; vế chưa chốt đều Chờ Q hoặc ĐO & GHI
    subtotal: 15
  quality:
    acCoverage: 5       # headline 119/119 mục (26/26 AC, 36/36 BR, QT1 14, QT2 7, QT3 7, ...) có ≥ 1 case A không Chờ; đếm nghiêm 119/119; AC bị loại khỏi mẫu số: KHÔNG CÓ (headline = nghiêm = 100%)
    caseCompleteness: 4 # Happy/Edge/Error đủ phần lớn AC; còn QT1-11 vế "tạo ghi chú" (Q-26) và BR-33 (Q-09) phủ một phần theo mặc định Hồng; N-3/N-4 đã tách rõ
    defectQuality: n/a
    automationStability: n/a
  total: 94.00          # 40*(15/15) + 60*(4.5/5)
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

Gate: 0 critical / high / must-fix; ⑤ = 5; không finding thiếu evidence; total ≥ 85 → **pass**. **Hai số acCoverage (HB-064): headline 100% = đếm nghiêm 100%** (cùng phía ngưỡng 85; 94.00 / 94.00). **AC bị loại khỏi mẫu số: không có.** SF-4 + N-9 + N-10 chỉ ở TP / nhãn chính sách — sửa tùy ý trước commit, không cần loop 2.
