# REVIEW-NR-CHUC-VU-PHAN-QUYEN (CVPQ) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-NR-CHUC-VU-PHAN-QUYEN.md` + `wiki/qa/test-cases/NR-CHUC-VU-PHAN-QUYEN.md` (52 case = A 36 / B 16, mã CVPQ) + `wiki/qa/intake/INTAKE-NR-CHUC-VU-PHAN-QUYEN.md` (có §13 Q-13…Q-15). Nguồn: `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung hiển thị chức vụ khi phân quyền và phân công nhân sự.md` (53 dòng, tiền tố `ZCV:`).
- Mode: design · shift-left · loopIteration 0 · reviewer: qa-reviewer · 2026-12-17 · read-only (không sửa case / plan / intake). Chuẩn chấm: brief `OUTLINE-1712/_brief-orchestrator.md` §4–§7, `wiki/SCORING.md`, skill `qa-test-case-writing`.
- Kết quả: **gate pass, total 94**; 0 critical / high; 2 must-fix medium (sửa cơ học, không chặn gate); 6 should-fix; 5 nit.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① mọi Trace BR là mã gốc có thật (NR-01, AC-01…AC-04) hoặc BR-01…BR-07 QA đánh theo INTAKE §3 (đã khai ở "Trục trace"); 0 no-such-ac, 0 out-of-spec ở nhóm A; vế BR không AC (BR-01, BR-05, BR-06) đều ở nhóm A
    attribution: 5      # ② mọi trích ZCV:<dòng> + G002/G003/G034 đối chiếu nguyên văn đúng dòng (xem §2); Thống kê / ma trận khớp thực đếm
    contradiction: 5    # ⑤ 0 Expected trái spec; phần mơ hồ đều Chờ Q + KHÔNG tính phủ (A) hoặc ĐO & GHI (B)
    subtotal: 15
  quality:
    acCoverage: 5       # 4/4 AC, 7/7 BR, mỗi cái có >=1 case nhóm A không Chờ
    caseCompleteness: 4 # Happy/Edge đủ cả 4 AC; Error cho AC-01…AC-03 chỉ có ở nhóm B ([CVPQ_042], Chờ Q-10) — SF-4
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 94             # 40*(15/15) + 60*(4.5/5) = 40.0 + 54.0
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # nên áp MF-1, MF-2 (vá cơ học bằng writer) trước khi commit; không cần re-review đầy đủ
```

Ghi chú gate: không có critical/high; ⑤ = 5; không có finding thiếu evidence; total >= 85 → pass theo SCORING. MF-1/MF-2 là medium (severity guide: "must-fix, đề xuất cụ thể") — không kích hoạt loop-back nhưng MF-2 chạm hard gate `cross-service-e2e` nên nên sửa trước khi chạy thực thi.

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 52 hàng `[CVPQ_nnn]` (001–052 liên tục, không trùng), mọi hàng đủ 15 ô; bảng Round 1/2/3 = 52 khớp (`NR-CHUC-VU-PHAN-QUYEN.md:20-22`); Round 3 cột `Todo` 52/52; Error Code / Date / Tester trống 52/52; Expected: mọi dòng bắt đầu bằng số bước và số đó có trong Steps (0 lệch, đếm bằng script); 0 "ĐO & GHI" ở nhóm A |
| Thống kê (`:124-131`) | Khớp thực đếm: A 36 / B 16; A Positive 21 / Negative 1 / Edge 14; B Negative 1 / Edge 5 / UI 6 / Security 2 / Performance 2; Chờ A = 5 ([004], [010], [015], [021], [032]) đều có `❓ Cần chốt` + Note "KHÔNG tính phủ"; 19 case "phủ có điều kiện" (`:136`) khớp đúng số case có GA ở Trace |
| Trace → nguồn | Mọi mã Trace có thật: NR-01 `ZCV:33`; AC-01…AC-04 `ZCV:44-47`; BR-01…BR-07 theo INTAKE §3 (`:40-56`); GA-01…GA-10 có trong INTAKE §8. Hard gate `cross-service-e2e` phủ bởi [CVPQ_024] (3 khu vực) + [025]–[028], [030]–[031] |
| Trích `ZCV:<dòng>` | Đối chiếu `cat -n` nguồn: `ZCV:21, 26, 27, 33, 37, 38, 44, 45, 46, 47, 13` — mọi trích ngoặc kép khớp nguyên văn (các dấu `…` chỉ cắt giữa câu) |
| Trích spec cũ | `G002:42-43, 51-60, 110` (tuỳ chọn "Hiển thị cuộc hội thoại chưa gắn nhân sự", số nhân sự ở dòng TK, "Lưu thất bại. Vui lòng thử lại."), `G003:193-197`, `G034:64-70, 237, 253-255` ("Sẽ thêm {tên} vào {n} hội thoại", "Đã phân công {n} hội thoại", ☑ ▣ ☐, "Khoá khi chưa chọn hội thoại nào", nút Huỷ/Lưu, Admin mặc định "Thêm vào") đều khớp dòng và chữ |
| Hard gate phủ | [CVPQ_024] E2E đổi chức vụ ở HRM → popup (Z1) + màn gán (Z2) + tab hàng loạt (Z3) cùng mở; có Trace AC-04 · GA-07, Evidence, Hậu điều kiện khôi phục. Đạt về phủ; còn vấn đề đo ≤ 5 giây (MF-2) |
| Payload | 0 payload (grep: dòng "script" duy nhất là chữ "bằng script" ở Thống kê) |
| Vế BR không AC → nhóm A | BR-01 → [001]; BR-05 → [017]–[020]; BR-06 → [022], [023] — đều nhóm A, Expected đúng chữ `ZCV:33`, `ZCV:37` |
| Case dựa GA ghi GA ở Trace | Đạt (19/19 case A có GA ở Trace ứng với Expected dựa GA-01/02/04/05/07/10). Chỉ lệch nhỏ: nit N-2 |
| Độn / trùng | Không có cặp trùng hoàn toàn; ID-MAP ghi 5 cặp đã rà (đồng ý giữ cả 5); 1 cặp gần trùng ngoài ID-MAP: [022] ↔ [002]+[005] (SF-5) |
| OOS (`ZCV:25-27`) | Không có case kiểm tạo/sửa chức vụ ở Zalo Chat, đơn vị trực thuộc, tìm/lọc theo chức vụ ([036] ghi rõ không kiểm tìm theo chức vụ). [020] chỉ kiểm "đúng một chức vụ" theo GA-04, đúng chỗ intake §8 chỉ định nhóm A |
| Q ↔ case | Bảng Q-01…Q-15 (`:104-118`) khớp Note từng case: Q-01 [021],[032]; Q-04 [004],[010]+[041]; Q-10 [042]; Q-13 [015]; Q-14 [010]; Q-15 [024]. Q-04/Q-10/Q-13/Q-14/Q-01 là 5 Q chặn cục bộ; 0 Q chặn toàn cục → đúng quy ước "không đánh Chờ hàng loạt" |

## 3. Trả lời 2 điểm writer nêu

**(a) NV-06 / NV-07 / NV-08 chưa có tên, giữ `{tên NV-07}` / "(tên theo seed)".** Cách xử lý không sai chữ spec: `{tên}` là khuôn của `G034:66` ("Sẽ thêm {tên} vào {n} hội thoại") và writer đã khai ở `:165`. Nhưng vẫn là chỗ hở của template ("Data = giá trị cụ thể", Expected chép nguyên văn): [CVPQ_035] bước 4 (`:70`) và [CVPQ_047] bước 2 (`:91`) có Expected chưa so khớp được chuỗi; Data của [003] (`:32`), [020] (`:52`), [040] (`:83`), [052] (`:96`) ghi "tên theo seed". Đề nghị **SF-1** (đặt tên cho 3 NV này ở khối seed `:164` và thay placeholder) — không phải must-fix vì tên là dữ liệu dựng env, không phải hành vi cần BA chốt.

**(b) `[CVPQ_045]` ghi "chờ Q-07" chữ thường trong ĐO & GHI nhóm B (`:89`, bước 4).** Kết luận: **đúng về nội dung, lệch về cách ghi — chỉ là nit (N-1), không phải lỗi.** Lý do: 045 ở nhóm B, Expected là `ĐO & GHI` + `[chưa có kỳ vọng, chờ Q-07]`, đúng skill §2 (nhóm B dùng ĐO & GHI / ❓ Cần chốt, không phải tiêu chí pass) và Note có `❓ Cần chốt: Q-07`. Phần "mất socket rồi nối lại" thật sự chưa có GA nào (GA-07 chỉ nói ≤ 5 giây ở phiên đang mở và "tải lại luôn ra chức vụ hiện tại" — bước 5 của 045 đã dựa đúng phần đó). Chỗ không nhất quán: (1) [042] (`:86`) ghi `Chờ Q-10` viết hoa + Note "KHÔNG tính phủ", còn 045 viết thường và không có "KHÔNG tính phủ"; (2) Thống kê `:128` đếm Chờ nhóm B = 1 (chỉ 042), trong khi 045 cũng có chữ chờ Q; (3) bảng Q-07 (`:110`) ghi "Không chặn — GA-07" dù phần reconnect không được GA-07 che. Không ảnh hưởng độ phủ (nhóm B không tính phủ). Đề xuất N-1: đổi bước 4 thành `[chưa có kỳ vọng — ❓ Q-07, phần nối lại socket]` (bỏ chữ "chờ") **hoặc** viết hoa `Chờ Q-07` + Note "KHÔNG tính phủ" + sửa Thống kê thành B Chờ = 2 (tổng 7) — chọn một, nhất quán với [042].

## 4. Must-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer) |
| --- | --- | --- | --- | --- |
| MF-1 | medium (`result-contradicts-spec` nhẹ: Expected không kiểm được) | [CVPQ_030] `NR-CHUC-VU-PHAN-QUYEN.md:64` (Steps bước 5, Expected bước 5) | Steps bước 5 chỉ có "Tab H: đổi NV-03 về 'Kế toán', bấm 'Lưu'" — không có bước nào quan sát Z1; vậy mà Expected 5 khẳng định về Z1 và viết điều kiện kép: "trở về 'Kế toán' ở Z1 **sau khi mở lại hoặc** trong ≤ 5 giây". "Hoặc" làm Expected không xác định (tester pass cả khi không real time) và lệch tinh thần AC-04 "không cần … mở lại popup" (`ZCV:47`) | Thêm vào bước 5: "…; quay lại Z1 (không tải lại, không mở lại popup), quan sát dòng NV-03". Expected 5: "Dòng NV-03 trở về 'Kế toán' trong ≤ 5 giây, popup vẫn mở" (bỏ "sau khi mở lại hoặc"). Nếu muốn giữ phần phục hồi khi chỉ mở lại → tách thành 1 dòng ĐO & GHI ở nhóm B, không để ở A |
| MF-2 | medium (đo lường hard gate `cross-service-e2e`) | [CVPQ_024] `:58` (Steps bước 6, Expected bước 6); cùng kiểu: [025] `:59`, [026] `:60`, [027] `:61`, [028] `:62`, [031] `:65` | Hard gate yêu cầu "≤ 5 giây ở cả 3 khu vực". Steps bước 6: "Chuyển lần lượt sang Z1, Z2, Z3 … đo thời gian từ mốc lưu đến khi dòng NV-03 đổi chữ". Vì 3 khu vực nằm ở 3 tab riêng (giả định Q-15) và chỉ xem được một tab một lúc, thời gian chuyển tab cộng dồn vào số đo: tab Z3 luôn bị đo trễ hơn Z1; thêm nữa tab nền có thể bị trình duyệt giảm tốc timer/socket nên "thấy chữ mới khi vừa chuyển tab" không chứng minh được ≤ 5 giây. Case có thể pass/fail do cách đo, không do hành vi real time → vi phạm "kết quả kiểm chứng được" | Đổi bước 6 sang cách quan sát đồng thời: xếp Z1/Z2/Z3 thành 3 cửa sổ trình duyệt cạnh nhau (hoặc quay màn hình có đồng hồ) trước bước 5, bấm "Lưu" ở H rồi đọc 3 cửa sổ cùng lúc; Evidence = video/ảnh có mốc giờ. Cho [025]–[028], [031]: thêm câu "Giữ tab quan sát ở cửa sổ nhìn thấy được (không để ở tab nền) trong lúc chờ". Nếu muốn tab nền cũng đúng → thêm 1 case nhóm B "ĐO & GHI: tab nền" thay vì ngầm gộp |

## 5. Should-fix

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-1 | medium | [035] `:70` bước 4 Expected; [047] `:91` bước 2 Expected; Data [003] `:32`, [020] `:52`, [040] `:83`, [052] `:96`; giải thích `:165` | `{tên NV-07}` và "(tên theo seed)" — chuỗi Expected chưa so khớp được, Data chưa cụ thể | Đặt tên cho NV-06 / NV-07 / NV-08 ở khối seed `:164` (và TP §3), rồi thay vào Data/Expected: vd "Sẽ thêm Võ Minh Quân vào 1 hội thoại" |
| SF-2 | low | [004] `:33` (bước 4 + Expected 4); [046] `:90` (bước 5 + Expected 5) | Expected nói "không có phân quyền mới nào được lưu" / "phân quyền của NV-02 không bị lưu" nhưng không có bước nào mở lại popup để kiểm (bấm "Hủy"/đóng xong là hết) | Thêm bước cuối: "Mở lại popup Phân quyền nhân sự của TK-A, tìm NV-07 (NV-02)" và Expected: "NV-07 (NV-02) vẫn ở nhóm có thể chọn, chưa tick" |
| SF-3 | low | Thống kê `:135` (mục "Điều kiện phủ", phần chưa phủ) | Danh sách "phần chưa phủ cho đến khi BA trả lời" liệt kê Q-01, Q-04, Q-14, Q-13 nhưng không có **Q-10** (lỗi lấy chức vụ) — trong khi TP §4 (`TP:82`) và intake §7 coi Q-10 là Q chặn cục bộ; Hiện chỉ còn [042] nhóm B, nên phần này không có case A nào | Thêm vào `:135`: "lỗi lấy chức vụ từ Gopany (AC/BR-05 — Q-10): chỉ có [CVPQ_042] nhóm B, chưa có Expected nhóm A" |
| SF-4 | medium (`missing-case-class`: Error) | AC-01, AC-02, AC-03 (nhóm A) | Đủ Happy + Edge cho cả 4 AC; Error chỉ AC-04 ([029], [032]). AC-01…AC-03 không có case Error ở nhóm A (lỗi lấy chức vụ chỉ ở [042] nhóm B vì Q-10). Tài liệu không có thông báo lỗi nào nên Error ở đây = "không lấy được chức vụ" — hợp lý để Chờ Q-10 | Giữ nguyên [042] ở nhóm B nhưng ghi rõ ở Thống kê (cùng chỗ SF-3) rằng Error AC-01…AC-03 chờ Q-10; khi BA trả lời, chuyển [042] lên A. Không thêm case mới (tránh độn) |
| SF-5 | low | [022] `:55` ↔ [002] `:31` + [005] `:34` | [022] bước 2–3 (tick NV-07, Lưu, mở lại, đọc NV-07 ở nhóm đã chọn "CEO") lặp [005]; phần "NV-01 phân quyền cũ có chức vụ" đã nằm ở [002] (Trace đã có BR-06). Giá trị riêng của 022 chỉ là "cùng bố cục cũ/mới" | Gộp ý "bản ghi cũ không cần phân quyền lại, cùng bố cục với bản ghi mới" thành 1 dòng Expected bổ sung ở [005] (thêm bước đọc NV-01 cùng lúc) rồi bỏ [022]; hoặc giữ nhưng bỏ bước 2–3 trùng và đổi thành kiểm "sau khi Lưu, dòng NV-01 cũ không đổi vị trí/chức vụ". Nếu giữ nguyên, ghi `Lý do giữ` ở Note |
| SF-6 | medium (độc lập case) | [023] `:56` (Precondition dựng từ [011]); [011] `:41` (Postcondition "giữ lại nếu chạy [CVPQ_023] ngay sau"); ảnh hưởng [010] `:40`, [034] `:69`, [035] `:70` (Precondition "CV-03 chưa gán") | Chuỗi phụ thuộc 011 → 023: nếu 011 fail/bỏ qua thì 023 không chạy được; nếu giữ NV-07 ở CV-03 cho 023 thì 034/035/010 (cần CV-03 chưa gán) sai tiền điều kiện nếu chạy sau | [023] tự dựng: thêm Steps đầu "Mở hội thoại CV-03, bấm icon Assign, tick NV-07, Lưu" + Postcondition "bỏ gán NV-07 khỏi CV-03" (như đã có), bỏ ràng buộc "dựng bằng [011]". Hoặc ghi thứ tự chạy [010] → [011] → [023] → khôi phục → [034], [035] vào TP §4 |

## 6. Nit

| # | Vị trí | Nội dung |
| --- | --- | --- |
| N-1 | [045] `:89`, Thống kê `:128`, bảng Q `:110` | Xem §3(b): thống nhất cách ghi "Chờ/chờ Q" ở nhóm B và đếm Chờ B |
| N-2 | [023] `:56` Trace "BR-06 · BR-04 · AC-03" | Expected dùng trạng thái ▣ (có ở n/N — nội dung GA-10) nhưng Trace không có GA-10 (trong khi [012]–[014], [027] có). Thêm `GA-10` ở Trace [023] |
| N-3 | [037] `:80` Trace "BR-05 (liên quan) · GA-03" | Case kiểm chức vụ dài làm vỡ layout, gắn BR-01 (bố cục tên → chức vụ) / BR-02 · BR-03 hợp hơn BR-05 (tra theo ID). Đổi "(liên quan)" sang BR-01 |
| N-4 | [009] `:39`, [011] `:41`, [018] `:50` | Expected dựa vào "khu vực người đang phụ trách" (cấu trúc đang nghi ngờ ở Q-04) nhưng Note không có "Lưu ý Q-04" như [025]/[026]; thêm một dòng "Lưu ý Q-04: vị trí khu vực người đang phụ trách theo UI hiện hành" để executor không fail oan |
| N-5 | `TP-NR-CHUC-VU-PHAN-QUYEN.md:82` (Exit), `:113-116` (§7), intake `:7-8` (`status: high-risk-pending-confirmation`) | Còn nói Q chặn cục bộ là (Q-01, Q-04, Q-10) — chưa tính Q-13, Q-14; dải ID `CVPQ_001–040/041–080` khác file gộp (đã giải thích ở ID-MAP); intake status chưa cập nhật sau khi Hồng duyệt GA. Cho orchestrator/qa-wiki-logger ghi nhận khi chốt; không sửa trong review |

## 7. Ảnh hưởng chéo (đã ghi trong intake §9, đồng ý, không bổ sung)

`wiki/qa/test-cases/G034.md` (PCHL: so khớp text hàng nhân sự / ô "Tìm nhân sự", `:31, :42, :109, :278`) và `wiki/qa/test-cases/CR-005.md` (`:83, :128, :149, :154`) có thể lệch nếu so khớp cả khối hàng sau khi thêm dòng chức vụ. Popup Phân quyền nhân sự chưa có case nào khác trong repo. Không sửa case cũ (brief §7).

## 8. Kết luận

Chất lượng bám nguồn tốt: trace thật, trích dẫn đúng, Chờ/GA ghi đúng quy ước, hard gate được phủ, thống kê khớp. Hai chỗ cần vá trước khi thực thi: MF-2 (cách đo ≤ 5 giây khi 3 tab, đây là hard gate) và MF-1 (Expected [030] bước 5 không có bước quan sát và có điều kiện "hoặc"). Không cần loop-back; vá cơ học bằng qa-test-case-writer rồi qa-wiki-logger.
