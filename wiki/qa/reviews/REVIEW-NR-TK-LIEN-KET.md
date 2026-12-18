# REVIEW-NR-TK-LIEN-KET (TKLK) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-NR-TK-LIEN-KET.md` + `wiki/qa/test-cases/NR-TK-LIEN-KET.md` (102 case = A 86 / B 16, mã TKLK, gộp từ 3 part, ID-MAP `wiki/qa/test-cases/_parts-NR-TK-LIEN-KET/ID-MAP.md`) + `wiki/qa/intake/INTAKE-NR-TK-LIEN-KET.md` (mục "Q bổ sung từ Phase 3" Q-16…Q-20). Nguồn: `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Tìm kiếm, lọc và cuộn danh sách tài khoản liên kết.md` (92 dòng, ZC-020, tiền tố `ZLK:`).
- Mode: design · shift-left · loopIteration 0 · reviewer: qa-reviewer · 2026-12-18 · read-only (không sửa case / plan / intake). Chuẩn chấm: brief `OUTLINE-1712/_brief-orchestrator.md` §4–§8, `wiki/SCORING.md`, skill `qa-test-case-writing`. Các chỗ TP lệch đã biết ở `_notes-dot2-gop.md` mục "Sau gộp — Z12" (Q-19/Q-20 chưa vào §5.2, từ khóa §3.4, thứ tự chạy §3.1/§3.6, NS-A [071], WS-A10/WS-BIG, công cụ, §7 số thực tế) chỉ ghi nhận, không trừ điểm.
- Kết quả: **gate pass, total 94**; 0 critical / high; **0 must-fix**; 7 should-fix; 6 nit.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 86/86 case nhóm A trace mã gốc có thật (NR-01/02, CR-01, BR-01…07, NOTI-01…05, AC-01…11) hoặc "— · CR-01 · G00x" (5 case regression, đúng skill §3.5); 0 no-such-ac, 0 out-of-spec; mọi GA dùng là GA-01…GA-08 đã Hồng duyệt (GA-09 không dùng)
    attribution: 5      # ② 66/66 trích `ZLK:<dòng> "…"` khớp nguyên văn đúng dòng (script); G001/G002/G031/G034 khớp; Thống kê + 2 ma trận khớp thực đếm; mọi finding dưới đây gắn dòng file
    contradiction: 5    # ⑤ 0 Expected trái nguồn; phần mơ hồ đều Chờ Q + KHÔNG tính phủ (A) hoặc ĐO & GHI (B); tự tính lại ~55 từ khóa trên seed: 0 lệch
    subtotal: 15
  quality:
    acCoverage: 5       # 11/11 AC + 7/7 BR + NR-01/NR-02/CR-01 + 5/5 NOTI có >=1 case nhóm A không Chờ (26/26)
    caseCompleteness: 4 # Happy/Edge/Negative đủ ở AC-02…AC-06; AC-09 / AC-10 chỉ luồng thành công (+ [068]) — SF-6
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 94             # 40*(15/15) + 60*(4.5/5) = 40.0 + 54.0
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # SF-1…SF-4 nên vá cơ học trước khi chạy thực thi; không cần loop-back
```

Ghi chú gate: không critical/high; ⑤ = 5; không finding thiếu evidence; total >= 85 → pass theo SCORING.

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 102 hàng `[TKLK_nnn]` (001–102 liên tục, không trùng, A 001–086 / B 087–102), mọi hàng đủ 15 ô; Round 1/2/3 = `Todo` 102/102 và bảng Manual test (`:20-22`) khớp; Error Code / Date / Tester trống 102/102; Expected mọi dòng bắt đầu bằng số bước và số đó có trong Steps (0 lệch, script); 0 "ĐO & GHI" ở nhóm A; mọi dòng nhóm B có "Ưu tiên" + "Loại: QA bổ sung" + ĐO & GHI; mọi case nhóm A có `Evidence:`; ID chéo trong Steps/Expected/Note/Quy ước trỏ đúng case |
| Thống kê (`:183-197`) | Khớp thực đếm: A Positive 45 / Negative 9 / Edge 23 / UI 2 / Security 5 / Performance 2; B Edge 13 / UI 1 / Security 2; Chờ A = 6 ([020] Q-18, [048]/[049]/[050]/[071] Q-01, [058] Q-07), Chờ B = 8 ([087] Q-17, [088] Q-02, [089] Q-03, [093]/[094] Q-08, [096] Q-09, [097] Q-11, [098] Q-20); 14/14 case Chờ có `❓ Cần chốt` + "KHÔNG tính phủ"; [090]/[091] ĐO & GHI có ❓ (Q-05, Q-14); 7 case phụ thuộc QR ([063]-[065], [067]-[070]) khớp |
| Trace → nguồn | Mọi mã Trace có thật (`ZLK:44-46` Request, `:52-58` BR, `:66-70` NOTI, `:76-86` AC); tài liệu tự đánh mã nên không có BR do QA tự đánh (đúng `Trục trace`). GA-01…GA-08 có trong INTAKE §6 (`INTAKE:175-182`); case nhắc GA ở Expected/Note đều có GA đó ở Trace (script: 0 thiếu — lỗi hay gặp nhất ở đợt 1) |
| Trích `ZLK:<dòng>` | Script đối chiếu 66 trích có ngoặc kép với `cat -n` nguồn: 65 khớp nguyên văn, 1 khác định dạng (`[TKLK_004]` dùng dấu `/` ngăn 3 lựa chọn của `ZLK:45`, lành tính). Số dòng AC/BR/NOTI trong Note đều đúng (AC-01 :76 … AC-11 :86) |
| Trích spec cũ | `G001:47-53, 96-97, 139-141, 198, 210-215, 218-227` (modal "Đăng nhập tài khoản Zalo" / "Kết nối lại tài khoản Zalo", đếm ngược 100 giây, bảng 9C, Xóa chỉ khi Ngắt kết nối), `G002:135, 200-201, 215, 220` (toast "Tài khoản đã ngắt kết nối. Vui lòng kết nối lại", "3 nhân sự", icon ẩn nếu thiếu quyền), `G031:162-164` (nút Đồng bộ, banner, toast), `G034:21` (tab Phân công hội thoại) đều khớp dòng và chữ |
| Expected tính từ seed | Dựng lại bằng script (so không dấu cả hai chiều, đ ≡ d, khớp liên tiếp, SĐT khớp từ đầu số nội địa có/bỏ 0) ~55 từ khóa dùng trong case trên seed TP §3.3: tập thẻ và số lượng khớp 100% (vd `ng` = 8 thẻ, `hang` = 4, `0912` = TK-10 + TK-12, `86` = TK-04 + TK-09, `88` = TK-10, `pham` = TK-05). WS-BIG: 099 / 118 / 10 / 4 thẻ cuối hàng, `0900000012`, `090000001` (10 thẻ 010–019), hàng 8 = 036–040 đều khớp |
| Vế BR không AC → nhóm A | BR-01 → [044]-[047]; BR-02/03 ranh giới → [013], [014], [019], [021], [024]; BR-04 ô trống sau trim → [029]; BR-05 → [051]-[062]; BR-07 → [072]-[075]; NOTI-01 ưu tiên → [036]-[039]; "không còn điều khiển phân trang" → [052], [085]. Đều nhóm A, Expected đúng chữ nguồn |
| Hard gate / lane | Lane normal, không hard gate (đúng TP §5). Flag `security-test`: BR-01 độc lập Q-01 phủ bởi [044] (TK-X1 ở WS-OTHER) + [007], [017]; theo vai [048]-[050], [071] Chờ Q-01 đúng quy ước "Q chặn cục bộ, không Chờ hàng loạt" |
| Payload | 0 payload (grep script/alert/OR 1=1/DROP: không có); [100] mô tả bằng lời, đúng brief §5 |
| OOS (`ZLK:36-38`) | Không case tra cứu TK ngoài danh sách, sắp xếp, phân trang (chỉ phủ định "không còn điều khiển phân trang"), nút (×) (GA-09), a11y, chức vụ. [076]-[080] chỉ kiểm thao tác thẻ còn dùng được trong vùng cuộn (TP §1, §5), Trace dạng `— · CR-01 · G00x` đúng skill §3.5 |
| Q ↔ case | Bảng Q-01…Q-20 (`:162-181`) khớp Note từng case; Q-16…Q-20 đã có ở intake mục "Q bổ sung" (`INTAKE:254-266`); 0 Q chặn toàn cục |
| Chờ ↔ không tính phủ | Không case Chờ nào được tính vào ma trận BR/AC như phủ độc lập: BR-01 phủ bởi [044]-[047], BR-03 vế `09` Chờ Q-18, CR-01 vế biên vùng Chờ Q-07, BR-06 vế mất quyền xem Chờ Q-01 đều ghi trạng thái "Đã phủ (vế … Chờ …)" |

### Truy vết AC (nhóm A, không tính case Chờ)

| AC | Case | Lớp |
| --- | --- | --- |
| AC-01 | [001] (+ [002]-[004]) | Happy, UI |
| AC-02 | [006] (+ BR-02 [007]-[016]) | Happy, Edge ([013], [014]), Error ([011], [012]) |
| AC-03 | [017] (+ [018]-[026]) | Happy, Edge ([019], [024]), Error ([021], [025], [026]) |
| AC-04 | [027] | Happy, Edge ([028], [029]); Error qua NOTI-04 [042] |
| AC-05 | [030], [031] | Happy, Edge ([033], [035]), Error ([043]) |
| AC-06 | [036]-[043] | Happy, Edge, Error đủ [1] [2] [3] |
| AC-07 | [051]-[055] | Happy, Edge ([057]) |
| AC-08 | [059], [060] | Happy, Edge ([062]) |
| AC-09 | [063], [064] | Happy, Edge ([070] GA-07); Error: không có (SF-6) |
| AC-10 | [065], [066], [067] | Happy, Negative ([068]); Chờ [071]; Error thất bại: không có (SF-6) |
| AC-11 | [072]-[074] | Happy, Edge ([075]) |

## 3. Ghi nhận các điểm writer / orchestrator nêu

**(a) "Không phân biệt dấu" đọc hai chiều (`hằng` khớp "Hàng").** Đồng ý với quyết định của Hồng (`_notes-dot2-gop.md:98`), cách viết đúng `ZLK:53` ("không phân biệt … dấu tiếng Việt") và đã khai ở Quy ước 11 (`NR-TK-LIEN-KET.md:252`). Chỗ hở: Quy ước 11 chỉ liệt kê [007] bước 3–5 và [008] bước 5, bỏ sót [082] bước 2 (`:123`, gõ Telex ra "Hằng" mà Expected vẫn là 4 thẻ có "Hàng") — xem SF-2.

**(b) Seed lệch AC-05[3].** [030] bước 4 (`:62`) liệt kê 4 thẻ Ngắt kết nối thay vì "B và C" của `ZLK:80`: lệch có chủ ý, ghi rõ ở Note, đúng BR-04 (`ZLK:55`, lọc Ngắt kết nối + ô trống = mọi thẻ Ngắt) và TP §3.4. Không phải mâu thuẫn nguồn; chỉ báo BA/Hồng rằng AC-05[3] "B và C" là dữ liệu tối thiểu, muốn khớp chữ cần workspace riêng chỉ có A, B, C (nit N-2).

**(c) `09` (Q-18).** [020] (`:50`) viết đủ bước, Expected `Chờ Q-18`, Note "KHÔNG tính phủ"; căn cứ TK-10 "Shop 0988 Online" chứa `09` đúng (`ZLK:53-55`: 2 ký tự khớp tên). Các từ khóa SĐT còn lại ([018], [022]-[024], [033]) đều từ 3 chữ số trở lên hoặc không có `0` đầu 2 chữ số nên không dính Q-18. Đạt.

**(d) 8 case cần QR.** Đúng như Thống kê (7 ở nhóm A + [094]); Note đều có "Blocked (môi trường), không bịa kết quả" và hậu điều kiện TK-15; [052] có phương án thay dùng QR (nit N-3).

## 4. Must-fix

Không có.

## 5. Should-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer) |
| --- | --- | --- | --- | --- |
| SF-1 | medium | [TKLK_054] `:90` b3; [061] `:98` b1, b3; [062] `:99` b3; [072] `:111` b2; [080] `:120` b1 (nguồn `ZLK:46`, `ZLK:52`; GA-03) | Steps "kéo / lăn thanh cuộn xuống cuối" rồi Expected khẳng định hàng cuối ("Shop Test 116…120", "117-119", "096…099") nhưng Q-10 (tải một lần hay tải thêm khi cuộn) chưa chốt. Nếu env tải thêm thì "cuối" lần đầu chưa phải cuối thật → fail oan. Chỉ [085] `:127` b2 có câu "nếu danh sách tải thêm khi cuộn, chờ tới khi không tải thêm" | Thêm vào Steps của 5 case trên đúng câu ở [085]: "kéo xuống cuối, lặp lại tới khi không còn thẻ mới được tải"; Expected giữ nguyên |
| SF-2 | medium | [TKLK_082] `:123` b2; Quy ước 11 `:252` | Expected b2 (gõ Telex ra "Hằng" → 4 thẻ gồm "Bán Hàng…", "Kho Bán Hàng…", "Chăm Sóc Khách Hàng") chỉ đúng khi đọc hai chiều (`hằng` ↔ "Hàng"); Quy ước 11 báo "nếu chốt một chiều thì sửa hai case [007], [008]" — thiếu [082]. Nếu BA/Hồng đổi, b2 sẽ bị bỏ sót | Sửa Quy ước 11 thành "ba case: [007] b3–5, [008] b5, [082] b2"; thêm 1 dòng ở Note [082], [007], [008]: "Expected phụ thuộc đọc hai chiều (Quy ước 11)". Khi chốt một chiều, [082] b2 còn đúng 1 thẻ "Nguyễn Thị Thu Hằng" |
| SF-3 | medium | [TKLK_049] `:84` b4 | Note nói bước 3–6 khẳng định theo GA-01 (không phụ thuộc Q-01), nhưng b4 viết "TK-08 không có trong S → 'Không có tài khoản hợp lệ'" — khẳng định S theo giả định TP §3.6 (NS-B chỉ thấy TK-03/05/07/12), đúng phần Q-01 đang chờ ở b2. Nếu BA chốt Staff thấy cả 14 thẻ, b4 sai | b4 viết điều kiện: "= S ∩ {Kho Bán Hàng Sài Gòn}; nếu S theo phân quyền G002 (không có TK-08) → 'Không có tài khoản hợp lệ', nếu S = 14 thẻ → hiện thẻ đó" (hoặc ghi `Chờ Q-01` cho vế "TK-08 ∉ S"). b5, b6 đã viết dạng S ∩ — giữ |
| SF-4 | low | [TKLK_058] `:94` b2 | b2 khẳng định "vị trí thanh cuộn của trang như bước 1" nhưng Steps b2 lăn chuột "tới khi hàng 3 hiển thị hết và vùng không cuộn thêm" — tức đã chạm biên đúng chỗ Q-07 (`ZLK:46`) đang chờ; nấc lăn cuối có thể kéo trang theo | Đổi Steps b2 thành kéo thanh cuộn của vùng (không lăn chuột) hoặc lăn dừng trước biên 1 nấc; vế chạm biên dồn xuống b3–b4 (đã Chờ Q-07). Phần "giữa vùng không kéo trang" đã có [053] |
| SF-5 | low | [TKLK_036] `:69` b3 ↔ [TKLK_014] `:43` b2 | Cùng vector: 1 ký tự có khoảng trắng đầu / cuối (`  a  ` vs `␣a␣`) → "Nhập từ 2 ký tự để tìm kiếm" (`ZLK:53`, `ZLK:66`); TP §7 dặn không lặp ranh giới giữa các part. Brief §4 "không độn case" | Bỏ b3 của [036] (giữ b2 và b4: chữ thông báo, vị trí, 4 thành phần hàng tiêu đề) hoặc đổi sang vector khác ([014] chưa có, vd Tab / khoảng trắng không ngắt NBSP — chỉ nếu BA muốn) |
| SF-6 | low (`missing-case-class`: Error) | AC-09 ([063], [064] `:101-102`); AC-10 ([065]-[068] `:103-106`) | Chỉ có luồng thành công (+ [068] không khớp điều kiện). Không có Error: Kết nối lại / Thêm liên kết thất bại, hết hạn QR, hủy giữa chừng. Tài liệu không nêu thông báo hay kết quả cho các nhánh này nên chỉ [095] `:147` (B, ĐO & GHI) chạm tới | Giữ nguyên, không thêm case (tránh độn): ghi ở Thống kê "Error AC-09 / AC-10 chờ BA (tài liệu chỉ mô tả thao tác thành công)"; khi BA bổ sung thì nâng [095] lên A |
| SF-7 | low | [TKLK_093] `:145` b2 (b4); [098] `:150` b1, b4; [094] `:146` b4 | Brief §8: vế tài liệu đã khẳng định không nằm trong ĐO & GHI nhóm B. b2 của [093] "ĐO & GHI: thẻ hiển thị số nhân sự mới (tham chiếu '2 nhân sự')" là AC-10[2] (`ZLK:85`, `G002:215`) — đã có A [066]; các b1/b4 của [098], [094] chỉ là kiểm dữ liệu dựng / khôi phục | [093] b2 viết khẳng định "Thẻ … hiển thị '2 nhân sự'" (hoặc bỏ), giữ ĐO & GHI chỉ cho vị trí cuộn (b3, Chờ Q-08). Các b khôi phục chuyển thành "Hậu điều kiện" ở Note |

## 6. Nit

| # | Vị trí | Nội dung |
| --- | --- | --- |
| N-1 | Note [065] `:103`, [067] `:105`, [068] `:106`, [069] `:107`, [070] `:108`, [094] `:146`; Quy ước 6 `:247` | Lý do "từ khóa `ng` (8 thẻ) nhạy với thẻ thêm" không đúng: tên "Hồ Thị Mai Lan" (TK-15) không chứa `ng` (so không dấu: "ho thi mai lan"), `ng` vẫn ra 8 thẻ. Hậu điều kiện vẫn đúng vì TK-15 làm lệch các đếm 14 / 10 / 4, thứ tự và [027], [056], [064]… Sửa câu thành "các đếm 14 / 10 / 4 và thứ tự thẻ nhạy với thẻ thêm" |
| N-2 | [030] `:62`; TP §3.4 | AC-05[3] `ZLK:80` "Hiện B và C" vs Expected 4 thẻ: lệch minh bạch (xem §3b). Gợi ý báo BA / Hồng; không trừ điểm |
| N-3 | [052] `:88` | Phương án thay (WS-LK + Kết nối lại TK-09) chỉ ghi bước khôi phục trong Precondition / Note, không có bước trong Steps như [063]/[064]. Thêm bước 5 "khôi phục TK-09 về Ngắt kết nối" để executor không bỏ sót |
| N-4 | [006] `:35` b4 | AC-02[2] `ZLK:77` "Nhập lại **cùng từ khóa** với nhiều khoảng trắng giữa" — (b) là chữ thường, không có khoảng trắng đầu / cuối, khác (a). Mục đích vẫn đạt; nếu muốn sát chữ: (b) = `␣␣THU␣␣␣␣HANG␣␣` |
| N-5 | [076]-[080] `:116-120` | Expected lấy từ G001/G002/G031 (spec cũ, `ZLK:38` "theo logic hiện tại"): nếu UI thật khác thì fail oan, đã có Q-19 cho tên nút; [079] bấm Đồng bộ làm thay đổi dữ liệu env (đã ghi P3) |
| N-6 | TP §5.2, §3.4, §3.1/§3.6, §7; intake status | Các lệch TP đã nêu ở `_notes-dot2-gop.md` (Q-19/Q-20 chưa vào TP, từ khóa chưa vào §3.4, thứ tự chạy, §7 số thực tế ~113 vs 102): planner sửa — không trừ điểm lặp |

## 7. Ảnh hưởng chéo (đã ghi ở TP §5.1 / intake §4, đồng ý, không bổ sung)

`G001` / `G002` gọi "bảng / dòng", ZLK gọi **thẻ**; dropdown trạng thái trong thẻ khác dropdown lọc ở hàng Danh sách tài khoản (case đã ghi rõ ở Quy ước đầu file). `G031:162` đặt Đồng bộ + Chọn nhân viên trên cùng card với đường dẫn "Cài đặt tin nhắn" khác `ZLK:13` (Q-15, Q-19); `G001:206` có Xuất Excel mà NR không nhắc (Q-11, [097]); `G002:220` icon phân quyền chỉ hiện với quyền "Quản lý tài khoản Zalo" nên [071] dùng NS-A. Không có case cũ của G001 / G002 / G031 trong repo; `G034.md` không bị ảnh hưởng. Không sửa case cũ (brief §7).

## 8. Kết luận

Chất lượng bám nguồn rất tốt: trace thật, trích dẫn nguyên văn, Expected tính lại từ seed khớp 100%, Chờ / GA ghi đúng quy ước, thống kê và ma trận khớp thực đếm, 0 payload. Không có lỗi chặn gate. Nên vá cơ học SF-1…SF-4 (cách đọc "cuối vùng" khi Q-10 chưa chốt, Quy ước 11 thiếu [082], giả định Q-01 lọt vào [049] b4, biên cuộn của [058]) bằng qa-test-case-writer trước khi chạy thực thi; SF-5…SF-7 và nit xử lý khi tiện. Sau đó qa-wiki-logger ghi nhận; không cần re-review đầy đủ.
