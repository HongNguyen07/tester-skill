# REVIEW-CR-TIN-GHIM-LIEN-KET — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-CR-TIN-GHIM-LIEN-KET.md` + `wiki/qa/test-cases/CR-TIN-GHIM-LIEN-KET.md` (68 case = A 45 / B 23, mã TGLK) + `wiki/qa/intake/INTAKE-CR-TIN-GHIM-LIEN-KET.md` (kèm mục Q bổ sung Phase 3) + `_parts-CR-TIN-GHIM-LIEN-KET/ID-MAP.md`. Nguồn: `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Mở liên kết và thông báo sao chép trong popup tin ghim.md` (80 dòng, trích `ZTG:`).
- Mode: design · shift-left (đợt 1, Z09) · loopIteration 0 · reviewer: qa-reviewer · ngày 2026-12-17 · read-only (không sửa case / plan / intake, không git).
- Kết quả: **gate pass, total 91.33**, 0 critical / high, **0 must-fix**, 6 should-fix, 7 nit.
- Hard gate: không (lane normal, flag regression-scope + flaky-risk) — khớp brief §7 (Z09 không có hard gate).

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 68/68 case trace mã thật (BR-01…BR-06, AC-01…AC-08, TOAST-01/02, GA-02…GA-08); 0 no-such-ac; 0 out-of-spec trong mục A; mục B đúng 23 case, không case B nào khẳng định như requirement
    attribution: 4      # ② 45/48 trích có ngoặc kép khớp nguyên văn (3 lệch lành tính); trừ vì GA-07 thiếu ở Trace 3 case (SF-1) và liên kết Q↔case không mirror 6 chỗ (SF-4)
    contradiction: 5    # ⑤ 0 Expected trái spec; vênh CRLS BR-09 ↔ CR này đã khai (intake X-01, Q-08) và viết theo CR này (Approved, mới hơn)
    subtotal: 14
  quality:
    acCoverage: 5       # 8/8 AC, 6/6 BR, 2/2 TOAST có case nhóm A không Chờ; 7 case Chờ đều ở nhóm B, không tính phủ
    caseCompleteness: 4 # AC-03 / AC-05 / AC-06 chỉ có Happy (SF-5); phần còn lại đủ Happy/Edge/Error
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 91.33          # 40*(14/15) + 60*(4.5/5) = 37.33 + 54.00
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

Ghi chú gate: không có must-fix; ⑤ = 5; ② không có `pass-without-evidence` (design; 68/68 case có dòng Evidence trong Note); total ≥ 85.

## 2. Kiểm máy (script đọc đúng 68 hàng bảng)

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 68/68 hàng đủ 15 ô; ID `TGLK_001…068` liên tục, không trùng; A = hàng 30-80, B = hàng 88-111 trong file case; Round 1-3 đều `Todo`; Error Code / Date / Tester trống 68/68 |
| Thống kê khớp đếm thật | A 45 (Positive 29 / Negative 5 / Edge 11), B 23 (Edge 16 / UI 4 / Security 3), Chờ 7 (`TGLK_046→052`), `❓ Cần chốt` ở Note 18 (B), "KHÔNG tính phủ" 7 (đúng 7 case Chờ), bảng Manual test 68/68/68 — **khớp hoàn toàn** (`CR-TIN-GHIM-LIEN-KET.md:19-23`, `:133-142`) |
| Expected theo bước | 68/68 case: mọi số đầu dòng Expected đều có trong Steps, thứ tự tăng dần; nhóm A 0 lần "ĐO & GHI", 0 lần "Chờ" |
| Trích nguồn | 48 trích `ZTG:`/`CRLS:` có ngoặc kép: 45 khớp nguyên văn, 3 lệch lành tính (xem N-7). Trích `G036:153` (BR20 giữ nội dung tin thu hồi/xóa), `G015:142`, `G015:207` (cand.vn trần không là link): đúng. `CRLS:57/58/93/97/122` đúng (BR-09, BR-10, icon copy, AC-20) |
| Ma trận BR / AC / TOAST → case | Dựng lại từ cột Trace: AC-01 8 case, AC-02 2, AC-03 2, AC-04 2, AC-05 1, AC-06 1, AC-07 5, AC-08 3, TOAST-01 5, TOAST-02 2; "Chính/Phụ" của BR-01…BR-06 khớp Trace (`:148-170`) |
| ID-MAP | 68 dòng, 68 ID mới duy nhất, Purpose khớp từng case (0 lệch); đối chiếu lịch sử cập nhật (P1 42 = 27 A + 15 B, P2 26 = 18 A + 8 B) khớp |
| GA ở Trace | GA-02…GA-08 có ở Trace khi Expected dựa vào, trừ GA-07 (SF-1). GA-01 khai chung ở đầu file, không lặp ở Trace (N-6) |
| Payload | 0 payload thật. F-SCRIPT (`:111`, `:208`) và F09-d (`:91`, `:199`) mô tả bằng lời; `window.opener` ở [TGLK_058] là lệnh quan sát, không phải payload |
| Q mirror | Mọi Q có case liên quan khớp chiều case→bảng; 6 liên kết bảng Q→case không có chiều ngược (SF-4). Q-08 không gắn case (đúng, chỉ ảnh hưởng chéo) |

## 3. Câu hỏi riêng của Hồng

### 3.1 Vế BR không có AC → nhóm A

Đạt. BR-01 màu + gạch chân từng URL ([TGLK_001]→[TGLK_004], [TGLK_005]); BR-02 phần `#` ([TGLK_013], [TGLK_014]); BR-05 Data Migration ([TGLK_025]→[TGLK_027]); BR-06 giữ nguyên logic ([TGLK_038]→[TGLK_045]) đều ở nhóm A, Expected khẳng định đúng chữ `ZTG:48-51`, `:75`, `:30`, `:34-35`, Trace ghi BR. Không có BR nào chỉ nằm ở nhóm B.

### 3.2 7 case Chờ ([TGLK_046]→[TGLK_052], `:88-94`) — đúng thuộc B

- Cả 7 phụ thuộc Q chặn nhóm: Q-01 ([046]→[049]: domain trần, hoa/thường, email/IP/localhost, scheme khác) và Q-02 ([050]→[052]: `; : ! ?`, ngoặc/nháy, `… ? # & %`).
- Chữ spec chỉ chốt "bốn dạng" (`ZTG:48`) và dấu câu ngoài URL (`ZTG:64`); phần còn lại spec chưa nói. Phần đúng chữ đã nằm ở A: 4 dạng chính ([001]→[005]), `.` `,` theo GA-07 ([007]). Hợp lệ không đánh `Chờ` hàng loạt vì Q-01/Q-02 chỉ chặn nhóm.
- Cả 7 có Note "KHÔNG tính phủ" + `❓ Cần chốt: Q-nn`, Expected mở bằng `Chờ Q-nn:`; bước dữ liệu / thao tác đủ để chạy. Riêng [TGLK_049] bước 4 có vế "ĐO & GHI … nếu chạy mã → báo lỗi bảo mật ngay, không chờ Q-01" — hợp lý.

### 3.3 18 case B có "❓ Cần chốt"

Đếm: Q-01 ×4, Q-02 ×3, Q-03 ×1 ([053]), Q-04 ×3 ([054]→[056]), Q-05 ×3 ([057]→[059]), Q-06 ×3 ([061]→[063]), Q-11 ×1 ([067]) = 18, khớp Thống kê. **18/18 đúng thuộc nhóm B** (phụ thuộc Q hoặc chỉ đo được: tương tác ngoài click trái, tab opener, vị trí/thời lượng toast, dồn dập, đóng popup khi toast hiện, định dạng khi dán). Hai chỗ nên cân nhắc tách một vế đúng chữ spec sang A: SF-2 ([TGLK_053], [TGLK_056]).

### 3.4 Các điểm khác theo brief

| Mục | Kết luận |
| --- | --- |
| Case dựa GA ghi GA ở Trace | Đạt, trừ GA-07 ở [006], [011], [016] (SF-1) |
| Chờ Q có "KHÔNG tính phủ" | Đạt 7/7 |
| Expected theo bước | Đạt 68/68 |
| Error Code trống | Đạt 68/68 |
| Không payload / F-SCRIPT bằng lời | Đạt (`:111`, `:208`); nit N-5 về "hướng dẫn nội bộ" |
| Không độn / trùng | Không có trùng ID / trùng Purpose; 1 cụm gần trùng ([TGLK_041]→[TGLK_044], SF-6) |
| Thống kê khớp thực đếm | Đạt toàn bộ |

## 4. Must-fix

Không có.

## 5. Should-fix (không chặn gate)

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-1 | medium | [TGLK_006] (`CR-TIN-GHIM-LIEN-KET.md:35`), [TGLK_011] (`:41`), [TGLK_016] (`:46`) | Expected khẳng định dấu `,` `.` đứng sau URL nằm **ngoài** liên kết (006 bước 2 "các dấu `:` `,` `.` ngoài URL … không bị gạch chân"; 011 bước 2/5/8 "không kèm dấu `,` / `.` đứng sau"; 016 bấm dấu `,` / `.` không mở tab). Đây là cách hiểu GA-07 (`ZTG:64` chỉ nói "dấu câu", không nêu dấu nào), nhưng Trace và Note ba case không có GA-07 (chỉ [007] có) | Thêm `GA-07` vào Trace của 006, 011, 016 và dòng `Giả định: GA-07` ở Note, như [TGLK_007] |
| SF-2 | low | [TGLK_056] (`:98`), [TGLK_053] (`:95`) | Hai case nhóm B có vế sát chữ spec. 056: `ZTG:28` áp dụng cho "tin bình thường", `ZTG:48` nói "từng URL trong nội dung đang hiển thị" — URL trong nội dung tin chuyển tiếp có thể coi là đúng chữ BR-01/02, nhưng toàn bộ Expected là "ĐO & GHI" (Q-04 chỉ hỏi vùng "Từ {tên}", tên tệp, chuyển tiếp). 053: bước 3-4 (bấm URL 300 ký tự, địa chỉ mở có đủ ký tự không) là BR-02 "đúng địa chỉ … đầy đủ đường dẫn" (`ZTG:49`); Q-03 chỉ hỏi cách **hiển thị** (ngắt dòng / cắt / tràn) | Giữ B là chấp nhận được (cả hai nằm trong Q-04 / Q-03). Nếu muốn chặt hơn: tách 053 thành "hiển thị URL dài" (B, ĐO & GHI) + "mở đủ địa chỉ" (A, Trace BR-02); với 056 ghi rõ ở Lý do thêm vì sao chưa kết luận được là liên kết, hoặc hỏi BA gộp Q-04 → nếu BA xác nhận thì chuyển A |
| SF-3 | low | [TGLK_064] (`:107`) | Expected bước 2-5 toàn "ĐO & GHI: toast loại nào" trong khi BR-04 (`ZTG:51`) khẳng định toast tương ứng từng kết quả; vế này đã có ở A ([TGLK_030], [TGLK_032]) nên không mất phủ | Giữ B (phần mới là xen kẽ 4 lần đổi quyền, toast sót). Nếu muốn: thêm vào Expected bước 2, 4 "(theo `ZTG:51`: kỳ vọng TOAST-01)" và bước 3, 5 "kỳ vọng TOAST-02" như nhãn tham chiếu, giữ ĐO & GHI cho phần toast sót |
| SF-4 | low | Bảng Q `:121`, `:123`, `:128`, `:129`; Note của [TGLK_022] (`:54`), [TGLK_037] (`:71`), [TGLK_029] (`:63`), [TGLK_038] (`:73`), [TGLK_039] (`:74`), [TGLK_031] (`:65`) | Liên kết một chiều: bảng Q liệt kê Q-04→[022], Q-06→[037], Q-11→[029]/[038]/[039], Q-12→[031] nhưng Note các case đó không nhắc Q tương ứng (6 liên kết) | Thêm `Q liên quan (không chặn): Q-nn` vào Note 6 case (như [TGLK_001] làm với Q-10), hoặc bỏ khỏi cột "Case liên quan" |
| SF-5 | low | AC-03 ([021] `:53`, [026] `:59`), AC-05 ([023] `:55`), AC-06 ([024] `:56`) | Chỉ có Happy; chưa có Edge (vd tin thu hồi/xóa có hai URL + dấu `.` hoặc `,` sau URL; ảnh có mô tả không có URL) — không có Error vì CR không nêu lỗi | Tuỳ chọn, tối đa 1-2 case gộp (không độn): "tin thu hồi/xóa chứa nhiều URL + dấu câu" (Trace BR-01 · AC-05 · AC-06 · GA-06 · GA-07). Không bắt buộc, giữ caseCompleteness 4 |
| SF-6 | low | [TGLK_041]→[TGLK_044] (`:76-79`) | Bốn case cùng setup 6 bước, chỉ khác bước 6 (X / Đóng / lớp phủ / Esc). Logic đóng popup là của CRLS không đổi (`ZTG:30`, `CRLS:58`); giá trị mới của CR là "sau khi click liên kết sang tab khác, popup vẫn đóng được đúng cách". Gần trùng với nhóm case đóng popup đã có ở `CR-LICH-SU-NHOM.md` | Giữ [041] (X), [043] (lớp phủ — rủi ro kích hoạt màn sau) và [044] (Esc — rủi ro mất tiêu cự sau khi quay lại tab, Note đã nêu); cân nhắc bỏ [042] (nút Đóng) hoặc gộp vào [041]. Nếu giữ cả 4, ghi vào Lý do giữ là 4 đường đóng đều có thể bị ảnh hưởng bởi mất tiêu cự |

## 6. Nit

| # | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- |
| N-1 | `TP-CR-TIN-GHIM-LIEN-KET.md:126` (mục 7 Liên kết), `:111-112` (§6) | Đúng như nghi ngờ: mục 7 và bảng §6 còn trỏ `wiki/qa/test-cases/CR-TIN-GHIM-LIEN-KET-P1.md` / `-P2.md` và dải ID `TGLK_001–050` / `101–…`. Hai file part nay nằm ở `_parts-CR-TIN-GHIM-LIEN-KET/`, file gộp là `CR-TIN-GHIM-LIEN-KET.md` (ID `001-068`). TP cũng chưa có Q-09…Q-12, thống kê "≈ 68" vẫn đúng | Cập nhật mục 7 trỏ file gộp + `_parts-…/ID-MAP.md`; thêm ghi chú "Q-09…Q-12 ở intake cuối file" |
| N-2 | [TGLK_061]→[TGLK_068] (`:104-111`) | Note thiếu dòng `Ưu tiên: Pn` (60 case còn lại đều có) | Thêm `Ưu tiên: P3` (hoặc P2 cho [061], [064]) ở đầu Note |
| N-3 | [TGLK_033] (`:67`) | Expected bước 3 "không kèm nhãn [File]" lấy từ `CRLS:119` (AC-17 "không sao chép nhãn [File]"), Note chỉ trích `CRLS:57` | Thêm `CRLS:119 "không sao chép nhãn"` vào Nguồn |
| N-4 | `:38`, `:46`, `:62-71`; `:57` vs `:61` | Thứ tự trong nhóm chưa theo Positive → Negative → Edge: [009] Positive đứng sau Edge [007], [008]; [016] Negative xen giữa Edge; nhóm BR-04 xen Positive / Negative; nhóm BR-04 đặt sau BR-05 | Sắp xếp lại khi có dịp, không đổi ID |
| N-5 | [TGLK_049] bước 4 (`:91`), [TGLK_068] Precondition (`:111`) | "Người chạy soạn theo hướng dẫn của QA lead / hướng dẫn nội bộ" — hướng dẫn này chưa có chỗ lưu; đúng yêu cầu không ghi payload, nhưng người chạy khác có thể không dựng được fixture | Ghi nơi lấy hướng dẫn (ngoài repo) hoặc cho phép tester tự chọn chuỗi giống thẻ markup bất kỳ miễn đã ghi lại trong evidence |
| N-6 | `CR-TIN-GHIM-LIEN-KET.md:5`, `:178` | GA-01 (cách dựng popup) chi phối Precondition 68/68 nhưng không ghi ở Trace; đã khai minh bạch ở đầu file và mục Quy ước dữ liệu & điều kiện chung, Expected không phụ thuộc GA-01 | Chấp nhận (lệch có chủ đích so với brief §4). Khác với CR-DUNG-LUONG-GUI-TEP, GA này không chi phối Expected |
| N-7 | [TGLK_028] (`:62`), [TGLK_030] (`:64`), [TGLK_033] (`:67`) | 3 trích có ngoặc kép lệch nguyên văn: 028 và 030 ghép tiêu đề + nội dung toast bằng " / " (bảng `ZTG:57-58` là hai ô), 033 bỏ chữ "message" ("toast tương ứng" so với "toast message tương ứng") | Lành tính, không cần sửa; nếu muốn đúng nguyên văn thì tách hai trích |

## 7. Ảnh hưởng chéo (chỉ báo, không đề nghị sửa file khác)

Đối chiếu nội dung toast / sao chép với `CRLS_158` và các case CRLS liên quan (`wiki/qa/test-cases/CR-LICH-SU-NHOM.md`):

- **`CRLS_158` (`CR-LICH-SU-NHOM.md:218`, Q-14 `:251`)**: case ĐO & GHI "phản hồi sao chép thành công / thất bại" với bước click icon copy rồi chặn quyền clipboard. CR này đã **xác định kỳ vọng**: thành công = toast **Thành công / Đã sao chép vào bộ nhớ tạm** (`ZTG:57`), thất bại = **Thất bại / Không thể sao chép nội dung. Vui lòng thử lại.** (`ZTG:58`). Phần "chuỗi toast" của Q-14 coi như được trả lời. Steps của `CRLS_158` trùng gần như hoàn toàn với [TGLK_028] + [TGLK_030] + [TGLK_061] (đo vị trí / thời gian): khi thực thi nên chạy gộp, dùng chung bằng chứng, tránh đo hai lần. Phần "đổi icon…" và vị trí / thời gian hiện vẫn mở (Q-06 của TGLK).
- **`CRLS:57` (BR-09)** "Phản hồi sao chép thành công/thất bại kế thừa logic hiện tại" **vênh** `ZTG:15`, `:42` (popup chưa có toast) — intake X-01 / Q-08, chưa có trả lời BA. CRLS cần cập nhật khi Hồng chốt.
- **`CRLS_70`…`CRLS_79` (`CR-LICH-SU-NHOM.md:108-117`)**: copy theo loại tin; từ bản có CR này mỗi lần copy thành công sẽ hiện toast. Expected hiện chỉ kiểm nội dung dán nên không sai, nhưng tester CRLS sẽ thấy toast mới (intake X-03 ghi `70…78`, thực tế đến `79`).
- **`CRLS_139` (`:199`)** mất mạng khi popup đang mở + copy: chồng với [TGLK_065] (TGLK đối chiếu rõ). Ghi clipboard không cần mạng nên toast **Thất bại** chỉ đúng nếu ghi clipboard lỗi; chạy hai case cùng lượt.
- CR này cần **tin ghim cũ** (F15, BR-05): môi trường đã nâng build có thể không còn tin trước triển khai — rủi ro dữ liệu đã nêu ở [TGLK_025] và TP §3; báo Hồng khi lên lịch chạy.

## 8. Việc cho orchestrator / wiki-logger

- Không loop-back: `nextAction: continue-to-qa-wiki-logger`.
- Q-09, Q-10, Q-11, Q-12 ghi "chưa gửi BA / chờ Dev" (`:126-129`) — gửi cùng Q-01…Q-08. Q-12 (cách giả lập clipboard bị từ chối) nên hỏi Dev vì quyết định chạy được [TGLK_030]→[TGLK_032], [TGLK_064].
- Sửa SF-1, SF-4, N-1 là việc nhỏ (không đổi ID, không đổi thống kê); có thể làm ở lượt cập nhật sau, không cần re-review.
