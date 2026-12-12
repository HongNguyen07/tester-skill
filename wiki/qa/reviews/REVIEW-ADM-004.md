# REVIEW-ADM-004 — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-ADM-004.md` + `wiki/qa/test-cases/ADM-004.md` (357 case = A 269 / B 88, mã CDGG) + `wiki/qa/intake/INTAKE-ADM-004.md` + `_parts-ADM-004/ID-MAP.md`. Nguồn: `A004.md` (v1.1, 626 dòng), `DOC01` (01-CACH-DOC-DAC-TA).
- Mode: design · shift-left · loopIteration 0 · reviewer: qa-reviewer · ngày 2026-12-12 · read-only (không sửa case / plan / intake).
- Kết quả: **gate pass, total 91**, 0 critical / high, 0 must-fix, 6 should-fix, 4 nit.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 0 no-such-ac, 0 out-of-spec chưa khai báo; 478/488 trích dẫn có ngoặc kép khớp nguyên văn (10 lệch là artefact thoát ký tự / ô bảng), mọi số dòng A004 đúng
    attribution: 4      # ② finding nào cũng có dòng; trừ vì bảng thống kê / bảng Q lệch số thực (SF-4, SF-5)
    contradiction: 5    # ⑤ 0 case khẳng định trái spec; mâu thuẫn spec (Q-02/03/11/37) đều có nhãn giả định
    subtotal: 14
  quality:
    acCoverage: 5       # 36/36 AC có ≥1 case nhóm A tính phủ (AC26 chỉ vế Admin theo GA-11 đã duyệt)
    caseCompleteness: 4 # xem SF-1, SF-6: rollback mục 16 và 3a nhánh gia hạn / thêm người / đổi gói; vài AC chỉ 1 case A
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 91             # 40*(14/15) + 60*(4.5/5) = 37.3 + 54.0
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

Ghi chú gate: không có must-fix; ⑤ = 5; ② không có `pass-without-evidence` (design); total ≥ 85. Điểm ở ngưỡng 91 như ADM-002/003 loop 1.

## 2. Kiểm máy (script, đọc đúng 357 hàng bảng)

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc 15 cột | 357/357 hàng đủ 15 cột; 357 ID duy nhất; Trace / Data / Expected / Note không trống; Expected chỉ đánh số bước có trong Steps (0 lệch) |
| Trích `A004:<dòng>` | 808 trích; 0 vượt 626 dòng; 488 có kèm ngoặc kép → 478 khớp nguyên văn, 10 lệch đều lành tính (`\"` lồng, ô bảng nối bằng "·"; vd [CDGG_225], [CDGG_374], [CDGG_443], [CDGG_497]). Đọc tay thêm 55 trích không ngoặc kép: 55/55 đúng chỗ (vd [CDGG_363]→`:293`, [CDGG_144]→`:534`, [CDGG_572]→`:476-478`, [CDGG_597]→`:609`) |
| Mã AC ↔ dòng | 36 checkbox `A004:518-569`; mọi `AC<nn> (A004:<dòng>)` trong Trace khớp dòng thật (0 lệch) |
| GA ở mọi ô ⊂ Trace | 0 case nhắc GA ở Note / Expected / Steps / Data mà thiếu ở Trace (đạt) |
| Case GA-17…GA-28 | 40 case có Note "phủ có điều kiện" / "KHÔNG tính phủ" / "Chờ một phần" tương ứng; trừ [CDGG_246] (B), [CDGG_539], [CDGG_540] (B, đo & ghi) không cần |
| Nhãn giả định | Q-03 (9/9 case), Q-02 (10/10), Q-37 (3/3 case có ô Thời gian), Q-11 (1/1), Q-08 (2) đều có `[giả định Q-nn: theo A004:<dòng>]` hoặc `Chờ Q-nn` |
| Mã seed ↔ TP §3.2 | 198 token (DN-, G-, OWN-, T-, K-, A1…A9, CT-*, TV) đều có trong TP; chỉ tên gói `CDGG-CB / -NAM / -TC / -FREE / -BF0` theo quy tắc tiền tố `CDGG-` (TP:236) chứ không liệt kê riêng (nit N-2) |
| Hard gate (Note `Gate:`) | A: data-integrity 153 · security-test 28 · cross-service-e2e 56 · multi-tenant-isolation 55 (≥ 1 gate: 208) — khớp thống kê; B: security-test 1 |
| Payload bảo mật | 0 payload thật trong Steps / Data / Expected / Note; [CDGG_523], [CDGG_524] mô tả thẻ markup bằng lời ("dấu ngoặc nhọn mở, chữ b …", "tester tự gõ, không dán payload vào tài liệu") |
| Nhóm B | 88 case; Trace chỉ `N/A` / "(liên quan)"; Expected có `ĐO & GHI` / `Chờ Q-nn … ghi lại` (4 ngoại lệ [CDGG_459]–[CDGG_462] vẫn là Chờ + ghi lại thực tế) — không có case B khẳng định như requirement; không có case A chỉ trace "liên quan" |
| Chuỗi UI trong Expected nhóm A | Chuỗi có ngoặc kép nhưng không có nguyên văn trong spec đều là mẫu của spec điền số / tên seed (nhãn 8B "Mua gói CDGG-MR-T", "Điều chỉnh: Trừ thử", "Số điểm trừ vượt số dư hiện có (0) …") — không phát hiện chuỗi bịa |
| Blocked | 171 case A / 52 case B cần CT-* hoặc `Chờ ADM-006` — mọi case đều nêu công cụ ở Pre / Steps / Note (xem trả lời mục 7) |

## 3. Must-fix

Không có.

## 4. Should-fix (không chặn gate; nên sửa trước khi chạy hoặc ở lần cập nhật kế)

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-1 | medium | [CDGG_156] (`ADM-004.md:127`), [CDGG_362] (`:222`), [CDGG_224] (`:145`); thống kê `:716` | Ba case ghi "KHÔNG tính phủ" trong khi có vế **đúng chữ spec** chắc chắn: 156 bước 5 (không "Hết hạn" mới, không "Mua gói" mới, lịch sử còn nguyên) = `A004:625` "Ngừng cấp và ngừng cho hết hạn; giữ nguyên lịch sử điểm"; 362 bước 3 (số dư vẫn 3.000, lịch sử không có dòng) = `A004:329` "Hệ thống kiểm ở mọi thao tác". Chỉ phần "cách kiểm rollback / mã lỗi gọi thẳng" mới Chờ (Q-09(e), Q-13(c)). Quy ước Hồng: "phần chắc chắn của case Chờ một phần vẫn tính phủ" — ba case này tự mâu thuẫn với quy ước (cùng lúc vừa nằm danh sách "Chờ một phần" vừa "KHÔNG tính phủ"). Hệ quả: mục 16 rollback bị khai là khoảng trống dù spec đủ chữ để phủ; hard gate security-test mất bằng chứng server-side | qa-test-case-writer: đổi Note thành "Chờ một phần (Chờ Q-…) — vế <chữ spec> vẫn tính phủ"; ma trận `:716` ghi rollback "Phủ một phần (156)" thay vì "Đã phủ" lẫn "khoảng trống" |
| SF-2 | medium | [CDGG_422] (`:259`), [CDGG_428] (`:266`), [CDGG_430] (`:268`), [CDGG_431] (`:270`), [CDGG_432] (`:271`) | GA-23 (chuông cùng tiêu đề / nội dung với đẩy): ở 422 có marker `[GA-23 …]` ngay trong Expected, nhưng 428 / 430 / 431 / 432 khẳng định nguyên văn chữ chuông ở bước Expected **không có marker**, chỉ có dòng "phủ có điều kiện" ở Note. Lõi của AC28 / AC29 là "chỉ chuông, không đẩy" — nếu chuông hiện chữ khác thì case fail oan vế lõi | Tách Expected: dòng 1 "Chuông có thông báo mới" (chắc chắn); dòng 2 chữ tiêu đề / nội dung kèm `[GA-23 chờ duyệt]`; Note ghi vế chữ phụ thuộc GA-23 |
| SF-3 | medium | [CDGG_503] (`:318`); thống kê `:579`, `:575` | Nguồn của 503 trích `A004:555` "Mọi thành viên của workspace A thấy cùng một số dư" nhưng case kiểm **hai quản trị viên** ở Admin — người quan sát khác với chữ AC. Hợp lệ theo GA-11 (đã duyệt) nhưng nên ghi rõ "vế Admin của AC26, không phải vế thành viên". 502 / 503 còn bị tính vào danh sách `Chờ ADM-006` / Blocked (`:579`) dù không cần ADM-006 hay CT-* để chạy | Sửa Nguồn 503 / Note 502 / ma trận AC26 thành "phủ một phần (vế Admin, GA-11)"; gỡ 502, 503 khỏi danh sách Blocked (171 → 169) |
| SF-4 | low | Bảng Q `:513`–`:535` | Cột "Case liên quan" ghi 228 liên kết Q↔case; **58 liên kết** case không hề nhắc Q đó ở Trace / Note / Expected / Steps (Q-21: 13/14 case; Q-24: 21/24; Q-43: 4/4; Q-29: 3/3; Q-31: 3/5; Q-41: 3/4; Q-35: 3/6; Q-39: 2/4; Q-34: 2/3; Q-42: 1/9; Q-28, Q-37, Q-40: 1 mỗi). Một số có GA thay thế (Q-29 → GA-18, Q-31 → GA-19, Q-43 → GA-27) nhưng Q-21 / Q-24 là ảnh hưởng thật (nhãn "Mua gói ‹Tên gói›", thứ tự chạy) | Hoặc thêm dòng `Ghi nhận: Q-21 …` vào các case (như 001 đã làm) hoặc đổi cột bảng thành "Case ảnh hưởng gián tiếp" |
| SF-5 | low | Thống kê `:575`, `:580` | Số liệu không khớp đếm thật: "Automation candidate" A ghi 74, đếm được 81; "Note ghi KHÔNG tính phủ" A ghi 38, đếm được 40 (thêm [CDGG_151], [CDGG_152] — cụm "phần này không tính phủ" ở phần loại giao dịch backfill). Văn bản nói "đếm bằng script" | Chạy lại đếm, sửa hai ô; 151 / 152 nên ghi rõ là "một phần" để khỏi bị đếm vào cột toàn phần |
| SF-6 | low | [CDGG_241] (`:408`), [CDGG_100] (`:395`), [CDGG_240] (`:407`) | 3a nhánh đổi gói bật ô: spec `A004:143` "ô bật thì cấp điểm **như bước 3–5**" — 3a là nhánh của bước 3 nên "số dư = 0 khi gói 0 điểm" có cơ sở chữ spec; hiện cả nhánh để nhóm B `ĐO & GHI`. Nhánh gia hạn (100) và thêm người (240) thì spec không có chữ → B là đúng | Tuỳ chọn: tách vế "số dư = 0" của 241 thành case nhóm A "phủ có điều kiện" (cần Hồng duyệt GA mới), giữ phần dòng lịch sử ở B |

## 5. Nit

- N-1: INTAKE:127 (§2.3 N12) và INTAKE:444 (§11 "10H … 9 điều") vẫn ghi 9 điều; spec `A004:484-491` có **8**. Đã có ghi chú đối chiếu ở INTAKE:422 và TP:152 ("intake ghi 9"), ADM-004.md ghi 8 và ma trận phủ đủ 10H-1…10H-8 → không thiếu case. Nên sửa hai dòng gốc thành 8 cho khỏi lệch.
- N-2: TP §3.2 nên liệt kê tên gói `CDGG-CB`, `CDGG-NAM`, `CDGG-TC`, `CDGG-FREE`, `CDGG-BF0` (hiện chỉ có G-CB … và quy tắc tiền tố TP:236); `TV1…TV3` ở TP:400 còn `TV2` dùng riêng trong [CDGG_427], [CDGG_507].
- N-3: [CDGG_387] (`:251`) tính cộng dồn Số dư sau, loại "Đặt lại Free" và "Cập nhật điểm gói" khỏi phép cộng nhưng **không** loại "Mua gói" / "Đổi gói QTV" dù Q-35 liệt kê cả bốn loại "đặt" là chưa rõ; đúng khi luôn có dòng "Hết hạn" ngay trước (AC `:521`) — nên ghi điều kiện đó vào Note.
- N-4: Expected [CDGG_282] bước 3 / [CDGG_301] bước 2 khẳng định dòng xem trước cho **Trừ** theo mẫu `:148` — xem trả lời mục 1; chỉ cần Note nói rõ vế nào phụ thuộc GA-20 (hiện ghi chung "phủ có điều kiện").

## 6. Trả lời 9 điểm

1. **GA-20 và GA-23: "đọc chữ → phủ có điều kiện" hay "đổi kỳ vọng"?**
   - **GA-20: giữ "phủ có điều kiện" — không phải đổi kỳ vọng.** Spec `A004:148` (1f2) mô tả **một** dòng xem trước của hộp thoại có cả Cộng lẫn Trừ; mẫu "Số dư sau điều chỉnh: ‹số› điểm, hết hạn ngày …" trung tính với dấu, ví dụ 3.500 chỉ là một giá trị. Các case chỉ thay số (2.800 / 1 / 0) theo công thức; không đổi điều spec nói. Rủi ro còn lại là chữ thật cho Trừ khác mẫu — đúng bản chất "phụ thuộc chữ". Nếu Hồng muốn chặt: chỉ [CDGG_301] bước 2 (Trừ về 0) và [CDGG_282] bước 3 (Trừ) cần đánh dấu vế; [CDGG_300] (Cộng 1) không thực sự cần GA-20 vì Cộng đã có ví dụ.
   - **GA-23: "phủ có điều kiện" chấp nhận được, nhưng chưa đủ tách vế (SF-2).** Spec không nói chuông khác đẩy; 10I chỉ có một bộ Tiêu đề / Nội dung và AC27 viết "thông báo đẩy "…" **và chuông**" (`:558`). Đọc "cùng chữ" là suy diễn hợp lý, không trái chữ nào → không phải đổi kỳ vọng. Nhưng vì chữ chuông là điều spec im lặng, vế "có chuông" (chắc chắn) cần tách khỏi vế "chữ trong chuông" (chờ GA-23) ở 428 / 430 / 431 / 432.
   - Cả hai GA đều đã được liệt kê "cần Hồng quyết" (INTAKE:412, :415) — nên duyệt trước sign-off.
2. **Khoảng trống phủ có thiếu case nhóm A mà spec đủ chữ không?**
   - Mục 16 rollback: **có** — spec `A004:625` đủ chữ cho vế "ngừng cấp, ngừng hết hạn, giữ lịch sử"; [CDGG_156] nên là "Chờ một phần" chứ không "KHÔNG tính phủ" (SF-1). Vế còn lại (cách kiểm rollback) mới Chờ Q-09(e).
   - 3a nhánh gia hạn (100): spec **không** có chữ (3a chỉ gắn bước 3 luồng chính; 1a không tham chiếu bước 3) → nhóm B đúng.
   - 3a thêm người (240): spec 1d2 chỉ có công thức, không nói ghi giao dịch khi 0 điểm → nhóm B đúng.
   - Đổi gói bật ô (241): `A004:143` "cấp điểm như bước 3–5" → vế "số dư = 0" có cơ sở chữ; có thể có 1 case nhóm A "phủ có điều kiện" (SF-6, tuỳ chọn).
3. **AC26 chỉ bằng vế Admin (502, 503), vế app 507 Chờ ADM-006: hợp lệ?** Hợp lệ về mặt quy trình: GA-11 do Hồng duyệt ghi rõ "mọi 'số dư hiện ở trang Goni' / AC26 kiểm ở Admin, phần app Chờ ADM-006" (INTAKE:396), TP:104 và TP:522 khai chặn sign-off tham chiếu chéo. Chưa hợp lệ ở cách ghi: AC26 viết "(ở trang Goni — ADM-006)" nên 502 / 503 mới phủ **Quy tắc 03** đầy đủ và AC26 **một phần**; 503 còn trích nguồn của vế thành viên (SF-3). Điểm acCoverage vẫn 5 vì đúng định nghĩa "≥ 1 case nhóm A không Chờ toàn phần", nhưng sign-off phải giữ AC26 ở trạng thái "phủ một phần".
4. **N12 "10H 9 điều".** Spec `A004:484-491` = 8 điều (8 dòng "❌"). ADM-004.md (`:10`, ma trận `:718`–`:725`), TP:152 đều đúng (8; phủ 10H-1…10H-8, mỗi điều ≥ 1 case). INTAKE:127 và INTAKE:444 còn ghi 9 nhưng đã có ghi chú đối chiếu INTAKE:422. Không thiếu case; chỉ cần sửa số ở hai dòng gốc (N-1).
5. **Q-37 (`A004:441` ↔ `DOC01:108`).** Xử lý đúng. Đã xác minh đúng: `A004:441` "`hh:mm dd/mm/yyyy`"; `DOC01:108` (dòng UTC+7) "dạng `dd/mm/yyyy hh:mm`"; và `A002:419` cũng dùng `hh:mm dd/mm/yyyy` — nên theo spec riêng của feature là hợp lý. 3 case có ô Thời gian ([CDGG_290], [CDGG_368], [CDGG_385]) có nhãn `[giả định Q-37: theo A004:441]` trong Expected + `❓` ở Note; [CDGG_030] (B) đo & ghi cả hai dạng; Q-37 nằm trong INTAKE:372 và bảng Q `ADM-004.md`. Không có case nào khẳng định định dạng mà thiếu nhãn.
6. **Ba bản loại trùng + 11 cặp giữ cả hai.** Đã đọc cả bản gốc trong `_parts-ADM-004/`: [CDGG_424]→[CDGG_289] (cùng DN-DC1 Cộng 500 "Bù lỗi", không toast; 289 đã thêm Trace `AC27 · 10D` và quan sát 10 giây); [CDGG_450]→[CDGG_310] (cùng để trống Số điểm, lỗi tại chỗ, không toast; 310 thêm quan sát); [CDGG_568]→[CDGG_516] (cùng Điểm G-RB 1.000→2.000, số dư 700→6.000). Hai cặp đầu loại đúng. Cặp thứ ba chấp nhận được nhưng 568 gốc còn bước "hộp thoại xác nhận đặt lại" của ADM-003 và bước trả seed — thuộc ADM-003, không phải ADM-004; ma trận R3 `:728` đã ghi "vế đặt lại: [CDGG_516] gộp 568" nên không mất truy vết. Đã chạy so độ giống Steps + Expected toàn bộ 357 case: cặp giống nhất (306 / 307, 431 / 432, 286 / 287 / 288) đều khác Data hoặc Precondition hoặc khớp ba cách đóng hộp thoại của spec (`:163`, `:172`) → giữ đúng. Không phát hiện trùng thứ tư.
7. **Case Blocked có ghi rõ công cụ / điều kiện?** Có. Mọi case trong danh sách 171 A / 52 B đều nêu CT-* hoặc điều kiện ở Pre / Steps / Note; riêng 18 case ghi "Blocked" mà Note chỉ ghi chung "thiếu CT-* → Blocked" ([CDGG_141]–[CDGG_147], [149], [150], [158], [362], [525]–[531]) thì tên công cụ nằm ở Pre / Steps. Ghi nhận Blocked **không đổi Expected** ở các case đối chiếu. Lệch nhỏ: 502 / 503 bị đếm vào Blocked nhưng không cần CT-* (SF-3). Đây là rủi ro thực thi (Q-05), không trừ điểm thiết kế.
8. **Hard gate đủ về thiết kế chưa?**
   - data-integrity 153: đủ (đối chiếu số dư / lịch sử trước–sau, DN-WB chỉ đọc, idempotent, atomic, 3a, hết hạn, khoản chờ).
   - multi-tenant-isolation 55: đủ — AC25 có 11 case chính ([CDGG_491]–[CDGG_501]) + DN-WA / DN-WB chủ khác, tài khoản và profile riêng (TP:501), PU-01 không gửi nhầm chủ ([CDGG_427], [CDGG_493]).
   - cross-service-e2e 56: đủ cho phần thanh toán QR → điểm → Admin → PU-01; phần trang Goni app `Chờ ADM-006` (GA-11) chặn sign-off chéo, đã khai.
   - security-test 28: **đủ ở lớp giao diện** (ma trận quyền X / Đ / G, A1…A9, thu hồi quyền, markup trong Lý do); **yếu ở lớp máy chủ**: hai case bỏ qua giao diện là [CDGG_224], [CDGG_362], đều "KHÔNG tính phủ" (SF-1); đọc trực tiếp đường dẫn khi mất quyền Xem chỉ có [CDGG_403] (B, đo & ghi). Cần BA / Dev chốt Q-13(c) trước sign-off. Không case nào có payload thật.
9. **Đối chiếu trích dẫn.** Làm trên toàn bộ: 808 trích, 488 có ngoặc kép (478 khớp nguyên văn, 10 lệch lành tính), + đọc tay 55 trích không ngoặc kép đều đúng chỗ + kiểm riêng dòng của 36 AC. Không có số dòng nào sai. Mã seed: 198 token → mọi mã đều có ở TP §3.2 (ngoại lệ ở N-2).

## 7. Cần Hồng biết

- **Gate pass (91), không có must-fix.** 6 should-fix không chặn; có thể gom thành một lượt sửa nhỏ của qa-test-case-writer (SF-1, SF-2, SF-3, SF-5) mà không cần chạy lại review đầy đủ.
- **Cần Hồng quyết 2 GA đang đánh dấu "cần Hồng quyết":** GA-20 (theo ý tôi: giữ "đọc chữ") và GA-23 (giữ "đọc chữ" nhưng tách vế chữ khỏi vế "có chuông"). GA-17…GA-28 đều chưa duyệt; chỉ GA-21 và vế hiển thị của GA-25 là "đổi kỳ vọng" và đã được xử lý đúng ("KHÔNG tính phủ" / "Chờ một phần").
- **Ba case "KHÔNG tính phủ" quá thận trọng** ([CDGG_156], [CDGG_362], [CDGG_224]) đang làm hai khoảng trống (rollback mục 16, security server-side) trông lớn hơn thực tế; sửa Note là đủ, không cần viết case mới.
- **AC26 phải giữ "phủ một phần"** tới khi ADM-006 có spec.
- **Rủi ro thực thi:** 171 A / 52 B case phụ thuộc CT-* (Q-05); chưa có công cụ thì Round ghi Blocked và không sign-off được cả 4 hard gate — cần Dev / QA lead trả lời Q-05, Q-13(c), Q-09(e) trước khi chạy.
- **INTAKE còn "9 điều" ở hai dòng gốc** (:127, :444) — spec là 8; chỉ lệch tài liệu, không lệch case.
