# REVIEW-CR-KHONG-GIAN-HIEN-THI (KGHT) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-CR-KHONG-GIAN-HIEN-THI.md` + `wiki/qa/test-cases/CR-KHONG-GIAN-HIEN-THI.md` (66 case = A 55 / B 11, mã KGHT, gộp từ 2 part, ID-MAP `wiki/qa/test-cases/_parts-CR-KHONG-GIAN-HIEN-THI/ID-MAP.md`) + `wiki/qa/intake/INTAKE-CR-KHONG-GIAN-HIEN-THI.md` (gồm mục "Q bổ sung từ Phase 3": Q-09, Q-10, Q-11). Nguồn: `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat.md` (115 dòng, tiền tố `ZKG:`) + ảnh `tailieu/outline-2026-12-17/anh/Z04-khong-gian.png` (đã mở xem).
- Mode: design · shift-left · loopIteration 0 · reviewer: qa-reviewer · 2026-12-18 · read-only (không sửa case / TP / intake). Chuẩn chấm: brief `OUTLINE-1712/_brief-orchestrator.md` §4–§8, `wiki/SCORING.md` (kể cả quy tắc acCoverage 18/12), skill `qa-test-case-writing`. Danh sách "Planner sửa TP" (7 mục, `_notes-dot3-gop.md:45`) đã biết, không tính lại; chỉ ghi thêm lệch TP khác ở mục 7.
- Kết quả: **gate pass, total 91.33**; 0 critical / high; **1 must-fix (medium)**; 7 should-fix; 6 nit.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 4     # ① 55/55 case A trace mã gốc có thật (CR-01, BR-01…09, AC-01…11), 0 no-such-ac, 0 out-of-spec; GA chỉ GA-01…06 đã Hồng duyệt; trừ 1 vì 3 Expected vượt chữ nguồn ([028] b2, [018] b3, [019] b3 — MF-1, SF-2)
    attribution: 5      # ② 38/38 trích `ZKG:<dòng> "…"` khớp nguyên văn đúng dòng (script; 2 "lệch" của script là trích GA, không phải trích nguồn); Thống kê + 2 ma trận khớp thực đếm; mọi finding dưới đây gắn dòng file
    contradiction: 5    # ⑤ 0 Expected trái nguồn; vế mơ hồ đều Chờ Q + KHÔNG tính phủ (A) hoặc ĐO & GHI (B)
    subtotal: 14
  quality:
    acCoverage: 5       # 11/11 AC có >=1 case nhóm A không Chờ; 0 AC bị loại khỏi mẫu số (xem mục 3) — headline = nghiêm = 100%
    caseCompleteness: 4 # Happy/Edge đủ ở AC-01, 03…07, 10, 11; AC-02, AC-09 chỉ Positive; không có lớp Error (CR bố cục FE, tài liệu không mô tả lỗi) — SF-6
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 91.33          # 40*(14/15) + 60*(4.5/5) = 37.33 + 54.00
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # nên vá MF-1 + SF-1…SF-4 (cơ học, qa-test-case-writer) trước khi chạy thực thi; không cần loop-back
```

Ghi chú gate: không critical/high; ⑤ = 5; không finding thiếu evidence; total >= 85 → pass theo SCORING. MF-1 mức medium (SCORING §GATE chỉ chặn critical/high); tiền lệ NR-TIM-NHOM-CHUNG loop 0 (2 MF medium, gate pass).

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 66 hàng `[KGHT_nnn]` (001–066 liên tục, không trùng, A 001–055 / B 056–066), mọi hàng đủ 15 ô; Round 1/2/3 = `Todo` 66/66 và bảng Manual test (`:19-21`) khớp; Error Code / Date / Tester trống 66/66; Expected mọi dòng bắt đầu bằng số bước và số đó có trong Steps (0 lệch, script); 0 "ĐO & GHI" ở nhóm A; mọi case A có `Evidence:`; mọi case B có "Ưu tiên" + "Loại: QA bổ sung" + ĐO & GHI (11/11); ID chéo `[KGHT_nnn]` trong Steps/Expected/Note trỏ đúng case (0 hỏng; "KGHT-103-/132-/133-" còn lại chỉ ở dòng lịch sử `:218`, mô tả việc đổi nhãn) |
| Thống kê (`:167-175`) | Khớp thực đếm: A Positive 37 / Edge case 16 / UI 2; B UI 9 / Edge case 1 / Security 1; Chờ = 7 (A 5: [037], [044], [045] Q-02, [054], [055] Q-01; B 2: [065] Q-05, [066] bước 5 Q-01); 7/7 case Chờ có `❓ Cần chốt` + "KHÔNG tính phủ"; 0 case nào nhắc `Q-nn` ở Expected mà không `Chờ` |
| Trace → nguồn | Mọi mã Trace có thật (CR-01 `ZKG:57`, BR-01…09 `ZKG:79-87`, AC-01…11 `ZKG:95-105`); tài liệu tự đánh mã nên không có BR do QA tự đánh. GA-01…06 có trong INTAKE §6; script: 0 case nhắc GA ở Expected/Note mà Trace thiếu GA đó (lỗi hay gặp nhất ở đợt 1) |
| Trích `ZKG:<dòng>` | Script so 40 trích có ngoặc kép với `cat -n` nguồn: 38 khớp nguyên văn; 2 hit còn lại ([001] `:54`, [020] `:76`) là chuỗi trong dòng GA-02 / "Vế…" bị regex hiểu nhầm, không phải trích nguồn |
| Ma trận BR / AC (`:183-210`) | Đối chiếu từng hàng với cột Trace nhóm A (bỏ Chờ): khớp 100% (BR-01 vế ẩn 15 case, vế mục khác [009]-[011]; BR-09 [027], [028]; AC-01 [001]-[006]; AC-08 [038]-[043]; …). Danh sách "Phủ có điều kiện" GA (`:177`) khớp Trace trừ ba case Chờ / B có GA-01 không liệt kê ([054], [055], [066]) — nit |
| Ảnh Z04 | Khớp mô tả trong case: top bar (chọn workspace "cloudyy", Hướng dẫn nhanh, ngôn ngữ VN, chuông badge 8, avatar), right sidebar (icon Goni trên, nút hỗ trợ dưới), trạng thái chưa chọn ("Chưa có đoạn hội thoại nào được chọn" + nút "Nhắn tin"), ô Tìm kiếm + nút lọc, nút mũi tên mở rộng đầu thanh trái, "0.22 GB". Ảnh có đệm ~1% quanh khung ứng dụng (xem SF-1) |
| Hard gate / lane | Lane normal, 0 hard gate (đúng intake/TP). Case security-only: [065] nhóm B, Chờ Q-05, mô tả bằng lời, 0 payload |
| OOS (`ZKG:48-51`) | Không case mobile / mục khác trong builder / nút ẩn-hiện / vị trí thay thế. [012] (hover dải right sidebar cũ) chạm `ZKG:50` — xem N-1 |
| Q ↔ case | Bảng Q-01…Q-11 (`:149-161`) khớp Note từng case; Q-09/Q-10/Q-11 đã ghi ở intake mục "Q bổ sung"; 0 Q chặn toàn cục |
| Chờ ↔ "KHÔNG tính phủ" | Không case Chờ nào bị tính phủ độc lập: BR-02 vế kế thừa "Phủ một phần", AC-08 câu Goni và AC-11 dải `< 1220` ghi "chưa phủ (Chờ)" (`:187`, `:207`, `:210`) |
| Seed / Expected tính được | Không Expected nào dựa vị trí hội thoại (chọn theo tên); tên HT-01…HT-14, P-01/P-02, W1…W6 khớp TP §3; 6 số đo (`Y_ndA`, …) định nghĩa ở Quy ước 8 trước khi dùng. Chỗ chưa khả thi: SF-3 (Staff) |

## 3. acCoverage — minh bạch theo SCORING (quy tắc 18/12)

- AC bị **loại khỏi mẫu số** (mọi case nhóm A đều `Chờ`): **không có**. Mỗi AC có >= 1 case nhóm A không Chờ: AC-01 [001]-[006]; AC-02 [003], [005], [007], [008]; AC-03 [016]-[021]; AC-04 [013]-[015]; AC-05 [022]-[026]; AC-06 [029]-[032]; AC-07 [033]-[036]; AC-08 [038]-[043]; AC-09 [048], [049]; AC-10 [046], [047]; AC-11 [050]-[053].
- Số liệu: **headline 11/11 = 100% → 5; đếm nghiêm 11/11 = 100% → 5** (hai số trùng nhau, không có chênh lệch quanh ngưỡng 85).
- Vế con chưa phủ vì Chờ (không làm AC thành "chưa phủ"): AC-08 câu "trạng thái mở/đóng Goni ngoài Hội thoại kế thừa" — [037], [044], [045] Chờ Q-02; AC-11 dải `< 1220` — [054], [055] Chờ Q-01; BR-02 vế kế thừa — Chờ Q-02. Khi chấm execution / sign-off các vế này phải có Q trả lời (đếm nghiêm).

## 4. Must-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer) |
| --- | --- | --- | --- | --- |
| MF-1 | medium (`out-of-spec` Expected / có thể mâu thuẫn BR-08) | [KGHT_028] `:86`, Steps b2 + Expected b2; Trace BR-09 · BR-06 | Bước 2 "Bấm lại icon Chăm sóc khách hàng (mục đang chọn)" nhưng Expected khẳng định "vẫn ở khu vực CSKH; top bar, right sidebar và tiêu đề không xuất hiện lại". Tài liệu (`ZKG:87` BR-09, `ZKG:57` bullet cuối) chỉ nói thanh điều hướng "hoạt động theo logic hiện tại"; không nói bấm icon cha CSKH đang chọn đi đâu (giữ Hội thoại / mở menu con / sang mục mặc định của CSKH). Nếu sang mục khác trong CSKH thì theo BR-08 (`ZKG:86` "kể cả khi chuyển sang mục khác trong Chăm sóc khách hàng") hai thanh PHẢI hiện lại → Expected hiện tại fail oan hoặc mâu thuẫn BR-08 | Sửa Expected b2 thành điều kiện theo màn đích, không tự chọn cách hiểu: "Thanh điều hướng phản hồi theo logic hiện tại. ĐO & GHI mục hiển thị sau khi bấm. Nếu màn đích là Hội thoại → top bar, right sidebar, tiêu đề không hiển thị; nếu là mục khác trong CSKH → hai thanh hiển thị theo màn đích (BR-08)". Hoặc bỏ b2 (BR-09 đã có [027] + b3–b5 của chính [028]) |

## 5. Should-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder) |
| --- | --- | --- | --- | --- |
| SF-1 | medium | "sát mép phải / mép dưới viewport" tuyệt đối ở [001] `:54`, [013] `:68`, [014] `:69`, [015] `:70`, [017] `:73`, [018] `:74`, [019] `:75`, [020] `:76`, [051] `:115`, [052] `:116`; GA-02 | GA-02 (đã duyệt) chỉ yêu cầu so tương đối cùng cỡ cửa sổ, không đo px; nhưng 10 Expected khẳng định tuyệt đối "sát mép phải viewport". Ảnh Z04 cho thấy khung ứng dụng có đệm cố định quanh viền (~1% chiều rộng) → build thật có thể có `X_right` ≈ vài px mà vẫn đúng ý CR → fail oan ở các bước đó | Giữ phần so tương đối (`X_right` nhỏ hơn `X_rA`, không còn dải right sidebar) làm tiêu chí; đổi "sát mép phải viewport" thành "không còn dải right sidebar; khoảng đệm còn lại (nếu có) ghi Data" hoặc nêu rõ dung sai bằng đệm đo được ở M-A (`X_rA − W_rs`). Cần Hồng xác nhận vì "sát mép" là chữ của GA-02 |
| SF-2 | low | [KGHT_018] `:74` b3; [KGHT_019] `:75` b3 | "mép dưới danh sách sát mép dưới vùng hiển thị" / "vùng soạn tin ... sát mép dưới vùng hiển thị": `ZKG:82`, `ZKG:97` chỉ nói thêm chiều cao cho danh sách và nội dung chat, không nói gì về mép dưới (và ảnh Z04 có đệm dưới) | Bỏ vế mép dưới khỏi Expected (giữ "cao hơn `H_ndA`"), hoặc chuyển thành ĐO & GHI ở nhóm B ([058]) |
| SF-3 | medium (khả thi seed) | [KGHT_005] `:58` b5; [KGHT_043] `:104` (b2, b4, b6); TP §3.1 | U-STAFF theo TP §3.1 chỉ "có quyền mục Hội thoại, được phân quyền TK-KG1". Hai case buộc Staff vào M-A (Chăm sóc khách hàng → Thiết lập hội thoại — tab này thường cần quyền quản trị, `G034:21` thuộc Thiết lập hội thoại) và M-C (module Dự án). Nếu Staff không có quyền thì [043] Blocked ở bước 2 / 6, [005] kẹt ở bước khôi phục (đăng xuất qua M-A) → GA-06 không phủ AC-08 | Planner thêm vào seed / Entry: "U-STAFF vào được M-A, M-B, M-C (hoặc ghi mục thay thế Staff truy cập được)"; writer: Precondition [043] ghi "xác nhận Staff vào được M-A / M-C, nếu không → đổi sang mục Staff truy cập được và ghi Data"; [005] b5 đăng xuất qua M-B (Trang chủ, mọi user vào được) thay vì M-A |
| SF-4 | medium (khả thi thực thi) | Quy ước 8 "Bộ ghi rect" `:38`; Quy ước 3 `:27`; ảnh hưởng [012], [022]-[026] | (a) Lệnh ghi định kỳ 250 ms dùng `$0` trong callback `setInterval`: `$0` là Command Line API của DevTools, chỉ chắc chắn dùng được lúc đánh giá trực tiếp ở Console, không chắc trong callback chạy sau (nhiều bản Chrome báo `$0 is not defined`) → bộ ghi có thể không chạy, 6 case hover mất bằng chứng chính. (b) Mọi case đo / hover phải mở DevTools; DevTools dock làm viewport nhỏ hơn W1…W6 (TP §3.2 "viewport") và đổi `R_ZC` giữa hai lần mở | (a) Quy ước 8 đổi thành: gán `const el=$0;` trước rồi `setInterval(()=>{const r=el.getBoundingClientRect();console.log(Date.now(),r.top,r.left,r.width,r.height)},250)`. (b) Quy ước 3: "DevTools tách cửa sổ (undock) hoặc dùng Responsive; viewport kiểm bằng `innerWidth × innerHeight`; mở DevTools trước bước đo đầu tiên của case" |
| SF-5 | low | [KGHT_009] `:63`, [KGHT_010] `:64`, [KGHT_011] `:65` (Precondition) | "U-ADMIN vừa đăng nhập (phiên mới, chưa vào Hội thoại trong phiên)" — điều kiện trạng thái do thứ tự chạy, không có bước dựng trong Steps, không nêu lý do; Quy ước 4 [GỐC] không có. Tester đã vào Hội thoại trước đó sẽ không biết cách khôi phục (brief §8: case tự dựng + tự khôi phục) | Thêm Steps 0: "Đăng xuất / mở cửa sổ ẩn danh, đăng nhập lại U-ADMIN, chọn WS-KG" hoặc ghi lý do (đối chứng sạch trước khi có state Hội thoại) và đưa vào Quy ước 15 (thứ tự chạy) |
| SF-6 | low (`missing-case-class`: Edge) | AC-09 ([KGHT_048] `:111`, [049] `:112`); AC-02 ([007] `:60`, [008] `:61`) | AC-09 chỉ có hai case Positive (cá nhân / nhóm), không có Edge; AC-02 cũng chỉ Positive. Lớp Error không áp dụng (CR bố cục FE, tài liệu không mô tả lỗi) | Thêm 1 case Edge cho AC-09 (kèm BR-06): mở sidebar Thông tin, giữ mở, chuyển sang hội thoại khác (cá nhân ↔ nhóm) → hai thanh Gopany vẫn ẩn; ở W1 (không đụng ngưỡng RPHT). AC-02 giữ nguyên (không độn) |
| SF-7 | low | [KGHT_012] `:66`; TP §1 OOS (`TP:35`) vs TP §7.1 P1-d (`TP:241`) | TP tự mâu thuẫn: §1 "KHÔNG viết case … hover để bật lại top bar / right sidebar" nhưng §7.1 liệt kê "hover vùng right sidebar cũ" ở P1-d. Case [012] viết theo §7.1, Expected "right sidebar không xuất hiện lại" dựa BR-01 (ẩn toàn bộ), không phải AC-05 (AC-05 chỉ nói vùng phía trên) | Giữ case; Note đổi thành "kiểm BR-01 (ẩn toàn bộ): hover không làm hiện lại — không phải kiểm tính năng ngoài phạm vi `ZKG:50`"; planner thống nhất TP §1 / §7.1 |

## 6. Nit

| # | Vị trí | Nội dung |
| --- | --- | --- |
| N-1 | [012] `:66` Trace BR-01 · BR-06 | Không có AC trong Trace dù Note trích `ZKG:50` (OOS); BR-06 không nói hover. Cân nhắc Trace chỉ BR-01 (theo SF-7) |
| N-2 | [018] `:74`, [019] `:75` | So "chiều cao khối danh sách / nội dung chat" với `H_ndA` đo ở M-A (màn khác có padding riêng) có thể lệch vài px không do CR. Ghi thêm Data: `Y_top + Height` của khung so với `innerHeight` để đối chiếu độc lập |
| N-3 | [002] `:55` Precondition | "U-ADMIN có >= 1 thông báo chưa đọc" không có trong TP §3 seed (Quy ước 1 "dùng nguyên TP §3, không thêm") — planner thêm vào seed hoặc bỏ vế "kể cả badge" |
| N-4 | [063] `:138`, [064] `:139` | File `KGHT-063-1.png` (PNG 1920×1080 < 1 MB) và chuỗi 300 ký tự không có trong TP §3 seed / §3.5 công cụ — planner thêm vào Entry |
| N-5 | [050] `:114` b2 | "mép dưới khung bám mép dưới viewport" ở 1920×700 có thể gặp `min-height` của khung (trang cuộn) → hedge: "hoặc trang có thanh cuộn dọc theo logic hiện tại" |
| N-6 | Thống kê "Phủ có điều kiện" `:177` | Liệt kê GA-01 thiếu [054], [055], [066] (Chờ / B); không ảnh hưởng điểm |

## 7. Lệch TP ngoài danh sách 7 mục đã biết (ghi nhận, không trừ điểm)

1. TP §7.1 bảng "Case không `Chờ` ≥": AC-03 ≥ 7 (thực 6), AC-04 ≥ 4 (thực 3), AC-05 ≥ 6 (thực 5; [012] hover right sidebar tính vào BR-01). Writer gộp theo "không độn"; mọi vế AC vẫn phủ — planner hạ ngưỡng cho khớp, hoặc xác nhận không cần thêm.
2. TP §3 seed / Entry thiếu: Staff vào được M-A / M-C (SF-3), thông báo chưa đọc của U-ADMIN (N-3), file ảnh + chuỗi dài (N-4).
3. TP §1 (OOS hover bật lại) ↔ §7.1 P1-d (SF-7).
4. TP §3.5 / §3.2: chưa nêu DevTools phải tách cửa sổ / dùng Responsive để viewport đúng W1…W6 (SF-4b).
5. Ảnh hưởng chéo TP §7.2 X-3 / X-4 đã kiểm lại: `NR-TIM-NHOM-CHUNG.md:109` ([TNCH_071]), `:266` ([TNCH_196]); `CRNR-BO-LOC-HOI-THOAI.md:215/:228/:338`; `NR-DA-XEM-TIN-GUI.md:170/:231` — ID và nội dung còn khớp (không stale sau re-review đợt 2); `G036` `[G036_53]`/`[G036_54]` khớp. Đồng ý, không bổ sung.

## 8. Điểm cần Hồng quyết

1. **SF-1** — giữ chữ "sát mép phải viewport" của GA-02 (tuyệt đối) hay nới thành "không còn dải right sidebar + `X_right` nhỏ hơn M-A" (khuyến nghị: nới, vì ảnh Z04 có đệm khung ứng dụng).
2. **AC-07 vế "hội thoại đang chọn" ([KGHT_035] `:95`)** — mặc định đang áp: Expected chỉ khẳng định bố cục, vế chọn lại ghi quan sát (U1/U2). Khuyến nghị giữ nguyên (tài liệu chỉ nói "kế thừa logic hiện tại", không có kỳ vọng cụ thể để Chờ; Q-10 vẫn gửi BA chung Z01 Q-11). Đổi sang `Chờ Q-10` không làm đổi acCoverage (AC-07 vẫn có [033], [034], [036]).
3. Q-01 ("desktop" có gồm `< 880` không) vẫn mở: [054], [055] giữ Chờ, không ảnh hưởng điểm; chỉ cần chốt trước khi sign-off.

## 9. Kết luận

Chất lượng bám nguồn tốt: trace thật 55/55, trích dẫn nguyên văn 38/38, thống kê và hai ma trận khớp thực đếm, Chờ / GA / Evidence / ĐO & GHI đúng quy ước, 0 payload, 0 AC bị loại khỏi mẫu số. Điểm trừ nằm ở Expected vượt chữ nguồn (MF-1 [028] b2; SF-2 mép dưới), Expected tuyệt đối "sát mép" so với GA-02 tương đối (SF-1), và độ khả thi thực thi (Staff, bộ ghi rect, DevTools). Gate pass; nên vá MF-1 + SF-1…SF-4 bằng qa-test-case-writer (cơ học) và planner chỉnh TP theo mục 7 trước khi chạy thực thi, không cần re-review đầy đủ (re-review rút gọn nếu Hồng muốn đóng MF-1).

## Re-review loop 1 (18/12)

- Mode: design · shift-left · loopIteration 1 · re-review rút gọn · reviewer: qa-reviewer · read-only. Phạm vi: xác minh MF-1, SF-2…SF-7, N của loop 0 đã xử lý đúng; [KGHT_050] mới; nhất quán sau dịch ID (+1 từ [KGHT_050] cũ trở đi); TP khớp file case. File case 67 case (A 56 / B 11), `chk.py` → 67 hàng liên tục, 0 trùng, 0 lỗi (Chờ 7).
- Kết quả: **gate pass, total 94.00**; 0 critical / high; **0 must-fix**; 1 should-fix mới (SF-8, TP, low); 2 nit mới. **SF-1 + [KGHT_035] cố ý không sửa — chờ Hồng quyết** (không tính là lỗi chưa sửa, không trừ điểm).

### 1. Trạng thái từng mục loop 0 (dẫn ID mới)

| Mục | Trạng thái | Xác minh trên disk |
| --- | --- | --- |
| MF-1 | Đã đóng | [KGHT_028] b2 Expected chấm theo màn đích thực tế: vẫn Hội thoại → hai thanh không hiện lại (BR-06); mục khác → hai thanh hiện lại theo màn đích (BR-08 `ZKG:86`); màn đích ghi Data; Trace thêm BR-08 (`BR-09 · BR-06 · BR-08`); Note giải thích; ma trận BR-08 ghi "[028] bước 2 chấm có điều kiện" khớp |
| SF-1 | Chờ Hồng (cố ý không sửa) | Expected "sát mép phải" còn ở [KGHT_001], [013], [014], [015], [017], [020], [052], [053] (+ [003] "mép phải không còn dải", [051] "mép dưới bám"). TP §5.4(a) đã ghi "CẦN Hồng quyết (chưa chốt)" — nhưng danh sách ID ở đó lệch, xem SF-8 |
| SF-2 | Đã đóng | [KGHT_018], [KGHT_019] bỏ vế "sát mép dưới"; Expected chỉ so `Y_ndA`/`H_ndA`; mép dưới + `innerHeight` chuyển sang Data "(không chấm)" (kèm N-2) |
| SF-3 | Đã đóng | [KGHT_005] Precondition "U-STAFF có quyền vào M-A/M-C", b5 đăng xuất qua M-B (Trang chủ); [KGHT_043] Precondition như trên; TP §3.1 (dòng 65) + §4 Entry (dòng 178) khẳng định "kiểm trước, không có thì ghi mục thay thế vào Data" |
| SF-4 | Đã đóng | Quy ước 3 (DevTools undock / Responsive, mở trước bước đo đầu, `innerWidth × innerHeight`); Quy ước 8 `const el=$0;` rồi `setInterval(()=>{const r=el.getBoundingClientRect()…` (callback chỉ dùng `el`); Precondition [KGHT_012], [022]–[026] đều ghi DevTools undock / Responsive; TP §3.2 / §3.5 (dòng 157) khớp |
| SF-5 | Đã đóng | [KGHT_009]–[KGHT_011] có bước 1 dựng phiên mới (M-B → đăng xuất → đăng nhập lại → chọn workspace, hoặc cửa sổ ẩn danh) + Note lý do; số bước Expected (3,4 / 3,4 / 3–6) khớp Steps sau khi dịch +1; Quy ước 13 cập nhật; TP §3.6 (dòng 172) khớp |
| SF-6 | Đã đóng | [KGHT_050] mới (AC-09 Edge), xem mục 2 |
| SF-7 + N-1 | Đã đóng | [KGHT_012] Trace chỉ BR-01; Note "kiểm BR-01, không kiểm tính năng hover bật lại (ngoài phạm vi `ZKG:50`)"; TP §1 (dòng 36) phân biệt "tính năng bật lại" với "không bật lại" và §7.1 P1-d cùng nội dung — hết mâu thuẫn |
| N-2 | Đã đóng | [KGHT_018], [KGHT_019] Data ghi mép dưới + `innerHeight` đối chiếu |
| N-3 | Đã đóng | [KGHT_002] bước 1 / Expected 4 chỉ ghi badge "nếu ở M-A có badge", không còn đòi thông báo chưa đọc |
| N-4 | Đã đóng | TP dòng 179: `KGHT-064-1.png` (PNG 1920×1080 < 1 MB, cho [KGHT_064]) + chuỗi 300 ký tự (cho [KGHT_065], nhãn `KGHT-065-1`); nhãn tin trong file case đều khớp số case (script: 0 lệch) |
| N-5 | Đã đóng | [KGHT_051] Expected b2 thêm "hoặc trang có thanh cuộn dọc theo logic hiện tại nếu khung có chiều cao tối thiểu" |
| N-6 | Đã đóng | "Phủ có điều kiện" thêm GA-01 [KGHT_055], [056], [067] và GA-03 [KGHT_060], [067] |

### 2. [KGHT_050] — trace đúng chữ nguồn

- Nguồn `ZKG:103` (AC-09) đọc lại: precondition "User đang mở một hội thoại"; kết quả "Sidebar Thông tin hội thoại mở/đóng … theo logic hiện tại. Top bar và right sidebar của Gopany tiếp tục được ẩn"; `ZKG:84` (BR-06) "chuyển giữa các hội thoại không làm hai thanh, khung Goni/AI Assistance và tiêu đề trang xuất hiện lại".
- Case: Trace `BR-06 · BR-01 · AC-09 · GA-04` (mã có thật, GA-04 đã duyệt); Expected chỉ khẳng định phần nguồn nói (hai thanh Gopany, khung Goni, tiêu đề không xuất hiện lại sau mỗi lần chuyển, bước 3 và 4); phần không có chữ nguồn (sidebar Thông tin còn mở / tự đóng, hiển thị thông tin hội thoại nào) chỉ ghi Data, không chấm (GA-04, Q-07); b5 khôi phục không có Expected; Expected đánh số 2, 3, 4 đều có trong Steps. Loại Edge, P2, Evidence có, đủ 15 ô. **Không out-of-spec, không no-such-ac.**
- Ghi nhận trong: Thống kê (A 56, Edge 17, "case mới sau loop 0: 1"), ma trận BR-01 / BR-06 / AC-09 (`[KGHT_048]`, `[049]`, `[050]`), Q-07 (qua GA-04: [048], [049], [050]), TP §7.1 bảng phủ (AC-09 ≥ 3, `[KGHT_048]`–`[KGHT_050]`).

### 3. Nhất quán sau dịch ID

| Nơi | Kết quả |
| --- | --- |
| File case | 67 hàng [001]–[067] liên tục; A 001–056, B 057–067; Round 1/2/3 = 67; mọi `[KGHT_05x/06x]` trong Precondition / Steps / Expected / Note trỏ đúng case (script + đọc: [006]/[021] "[051]–[056]" = AC-11; [027] → [059] vị trí thanh trái; [064] → [057]/[058] toast/popup; Quy ước 5 / 13 / 15 → [066], [067], [060] đúng). Ma trận BR và AC dựng lại từ cột Trace nhóm A (bỏ Chờ): khớp 100% (BR-01…09, AC-01…11; chênh duy nhất là [013] ghi trong ngoặc ở AC-08, có từ loop 0). Thống kê khớp thực đếm: A Positive 37 / Edge 17 / UI 2; B UI 9 / Edge 1 / Security 1; Chờ 7 (Q-02 ×3, Q-01 ×3, Q-05 ×1) |
| ID-MAP | Bảng ID có dòng "Mới sau review loop 0 → [KGHT_050]", cột ID mới đúng (A/B), mục "Dịch ID sau review loop 0" khớp; hai đoạn đầu giữ số lúc gộp có chú thích rõ — không lỗi |
| Intake mục Q bổ sung (`:192-202`) | Q-09 → [059]/[027]; Q-10 → [035], [046], [047]; Q-11 → [017], [020]; tổng 67 (A 56 / B 11); Chờ 7 liệt kê đúng ID mới. Khớp bảng Q trong file case |
| TP §5.2 | Q-01 ×3 ([055], [056], [067] b5); Q-02 ×3 ([037], [044], [045]); Q-05 [066]; tổng Chờ 7 (A 5 · B 2) — khớp. §3.2 W7/W8 trỏ [052] (case "chỉ đổi chiều rộng") đúng; §4 Entry [052] |
| TP §6 | Trỏ 67 case, review loop 0, ID-MAP — đúng |
| TP §7 / §7.1 | P1 A [001]–[028] + B [057]–[059] = 31; P2 A [029]–[056] + B [060]–[067] = 36 (35 + [050]); tổng 67; bảng phủ: AC-09 ≥ 3 ([048]–[050]), AC-11 [051]–[054] + Chờ [055], [056]; ngưỡng AC-03/04/05 đã hạ khớp thực tế |
| Lệch còn lại | TP §5.4(a) — SF-8 bên dưới |

### 4. Score (theo `wiki/SCORING.md`)

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 56/56 case A trace mã gốc thật; 0 no-such-ac, 0 out-of-spec; 3 Expected vượt chữ nguồn của loop 0 ([028] b2, [018] b3, [019] b3) đã sửa; [KGHT_050] bám ZKG:84 + ZKG:103; "sát mép phải" còn lại bám nguyên văn GA-02 đã duyệt (không phải bịa)
    attribution: 5      # ② trích ZKG đúng dòng; Thống kê + 2 ma trận khớp thực đếm; mọi finding gắn file:line
    contradiction: 5    # ⑤ 0 Expected trái nguồn; TP §1 ↔ §7.1 hết mâu thuẫn; vế mơ hồ vẫn Chờ Q / ĐO & GHI
    subtotal: 15
  quality:
    acCoverage: 5       # 11/11 AC có >= 1 case A không Chờ; 0 AC bị loại khỏi mẫu số; headline = nghiêm = 100%
    caseCompleteness: 4 # AC-09 đã có Edge; AC-02 chỉ Positive (giữ, không độn); không có lớp Error (CR bố cục FE)
    defectQuality: n/a
    automationStability: n/a
  total: 94.00          # 40*(15/15) + 60*(4.5/5) = 40 + 54
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

### 5. Phát hiện mới

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-8 | low (TP, không trừ điểm) | TP `wiki/qa/test-plans/TP-CR-KHONG-GIAN-HIEN-THI.md:243` (§5.4(a)) | Danh sách "10 case" của SF-1 dùng số chưa dịch: ghi `[KGHT_051]`, `[KGHT_052]` (là số cũ) — "chỉ đổi chiều rộng" / "đổi đồng thời" hiện là `[KGHT_052]`, `[KGHT_053]`; `[KGHT_051]` hiện là "chỉ đổi chiều cao" (chỉ có "mép dưới khung bám"). Đồng thời `[KGHT_018]`, `[KGHT_019]` không còn vế "sát mép" sau SF-2 nên không còn thuộc nhóm cần quyết. Nếu Hồng chốt "nới" mà writer sửa theo danh sách này sẽ sửa nhầm case | Planner cập nhật §5.4(a) theo số thực: ["sát mép phải viewport"] [001], [013], [014], [015], [017], [020], [052], [053] (+ [003] vế "mép phải không còn dải", [051] vế "mép dưới bám" nếu Hồng muốn nới cả hai); sửa lại số "10". Dòng ghi chú `_notes-dot3-gop.md:51` cũng còn số cũ |
| N-7 | nit | Case `:27` (Quy ước 3) và `:38` (cuối Quy ước 8) | Quy ước 3 ghi "chưa có mã W trong TP §3.2" cho 1440×1080 / 1280×1080 và Quy ước 8 ghi "TP §3.4 hiện mới định nghĩa `H_top`, `W_rs`, `Y_top`, `X_right` … đã báo planner bổ sung" — TP nay đã có W7 / W8 (§3.2 dòng 80-81) và các số đo phụ (§3.4 dòng 139-143) → câu cũ | Writer đổi thành "W7 / W8 (TP §3.2)" và bỏ câu "đã báo planner" (không đổi Expected) |
| N-8 | nit | [KGHT_043] `:104` Data | Precondition đã nêu "U-STAFF có quyền vào M-A/M-C" nhưng Data không ghi cách xử lý khi Staff không vào được (TP §3.1 / §4 có: "ghi mục thay thế vào Data") | Thêm vào Data "nếu Staff không vào được M-A/M-C: dùng mục Staff truy cập được, ghi Data" |

### 6. Điểm cần Hồng quyết (chưa chốt — không phải quyết định)

1. **SF-1** — 8 case ([001], [013]–[015], [017], [020], [052], [053]) khẳng định "sát mép phải viewport" tuyệt đối theo chữ GA-02 (giữ) hay nới thành "không còn dải right sidebar + `X_right` nhỏ hơn `X_rA`, đệm còn lại ghi Data". Hiện giữ nguyên chờ quyết; không đổi acCoverage.
2. **AC-07 vế "hội thoại đang chọn" ([KGHT_035])** — giữ quan sát hay `Chờ Q-10` (đổi sang Chờ → tổng Chờ 8, acCoverage không đổi).
3. **Q-01** ("desktop" có gồm `< 880` / `880–1219` không) — [055], [056], [067] b5 giữ Chờ; chốt trước sign-off.

### 7. Kết luận loop 1

MF-1, SF-2…SF-7 và N-1…N-6 đã đóng đúng; [KGHT_050] bám chữ nguồn AC-09 + BR-06, không out-of-spec; đánh số / tham chiếu sau dịch ID nhất quán ở file case, ID-MAP, intake mục Q bổ sung và TP §5.2 / §6 / §7 (chỉ lệch TP §5.4(a) — SF-8). 0 must-fix → gate pass 94.00; không cần loop-back. SF-8 + N-7 + N-8 sửa cơ học (planner / writer) hoặc để sau khi Hồng quyết SF-1.
