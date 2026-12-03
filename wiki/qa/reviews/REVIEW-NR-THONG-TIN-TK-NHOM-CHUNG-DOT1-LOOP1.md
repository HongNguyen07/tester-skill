# REVIEW — NR-THONG-TIN-TK-NHOM-CHUNG, đợt 1 (P1 + P3) (qa-reviewer, design mode, loop 1)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-01 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design (chưa có test run / defect; không có automation) |
| Loop | 1 — re-review sau khi writer sửa theo `REVIEW-NR-THONG-TIN-TK-NHOM-CHUNG-DOT1.md` (loop 0, 89/100) và quyết định của Hồng 20/11 (MF-1 → nhóm A; MF-2 → mọi tên gợi nhớ `Chờ Q-02`; "sửa hết" SF / nit) |
| Phạm vi chấm | **Chỉ P1 + P3** (exit đợt 1, TP `:417`). P2, P4, P5, P6 chưa viết theo quyết định của Hồng: không trừ điểm, không tính vào mẫu số |
| Nguồn | `tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md` (633 dòng, `NRTT:<dòng>`) |
| Artifact | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P1.md` (301 dòng, 103 case), `…-P3.md` (306 dòng, 100 case), `wiki/qa/test-plans/TP-NR-THONG-TIN-TK-NHOM-CHUNG.md` (504 dòng), `wiki/qa/intake/INTAKE-NR-THONG-TIN-TK-NHOM-CHUNG.md` (649 dòng), `wiki/qa/features/NR-THONG-TIN-TK-NHOM-CHUNG/_brief-writer.md` (88 dòng) |
| Không FEAT spine | AC-source = BR / AC / TOAST / bảng 7.x của NRTT; không có contract §3 nên ⑤ chấm theo câu chữ NRTT và độ nhất quán intake ↔ plan ↔ brief ↔ case |
| Rule đối chiếu | skill `qa-test-case-writing` (15 cột, nhóm A/B, Trace BR, Expected theo bước); `wiki/SCORING.md`; `agents/qa-reviewer.md` |

**Phạm vi đọc:**

- **Đọc toàn văn:** review loop 0; `wiki/SCORING.md`; phần đầu, Câu hỏi, Thống kê, Ma trận, Quy ước dữ liệu, Điểm tự quyết, Lịch sử của cả hai file case; các case đã đổi hoặc mới trong loop 1 (P1 `[TTN1_09]`, `[19]`, `[23]`–`[31]`, `[35]`–`[38]`, `[42]`, `[52]`, `[54]`–`[56]`, `[80]`, `[85]`; P3 `[09]`, `[12]`–`[14]`, `[18]`, `[19]`, `[47]`, `[48]`, `[70]`, `[71]`, `[74]`, `[85]`–`[87]`, `[96]`, `[100]` và nhóm B `[88]`–`[100]`); các dòng TP `:17`, `:40`, `:72`, `:140-151`, `:360`, `:410-432`; intake `:227-232`, `:424`, `:442`, `:527-573`, `:636-649`; brief `:50-70`; NRTT `:386`, `:434`, `:444-447`, `:453-454`, `:460-465`, `:476-477`, `:496`, `:544`, `:551-552`, `:569`, `:620`.
- **Kiểm cơ học bằng script** (`scratchpad/rev1/*.py`): số case, 15 ô, trùng / liên tục ID, A trước B, Category, `Chờ Q-nn`, `ĐO & GHI`, Expected theo bước, `Todo ×3`, Error / Date / Tester trống, Note có Nhóm / Ưu tiên / Nguồn / Evidence, bảng Q ↔ Note, ma trận BR / AC ↔ cột Trace, tham chiếu `[TTN<n>_nn]` chéo, độ phủ AC / BR / TOAST, 179 trích dẫn `NRTT:n "…"` đối chiếu dòng NRTT, độ dài chuỗi biên (NFC).
- **Không đọc:** các AC của P2 / P4 / P5 / P6, file bị cấm, mọi thứ trong `wiki/qa/_backup/`. Không có bản trước của hai file case trên disk (untracked, không có backup trong repo), nên "ánh xạ ID cũ → mới" kiểm bằng nội dung từng tham chiếu, không đối chiếu từng dòng với bản cũ.

## 1. Kết luận

**Total 91/100 (91,33) · gate theo SCORING: pass · 0 must-fix · 4 should-fix (low) · 5 nit.**
**Exit đợt 1 của plan (TP `:417`) ĐẠT:** (1) 32/32 mục AC giao cho P1 / P3 có ≥ 1 case nhóm A không `Chờ`; (1b) mọi vế quy tắc không AC đã ở nhóm A; (2) BR 7/7 + 10/10, TOAST-15 / 16, bảng 7.1.1 / 7.2 / 7.3 đủ dòng; (3) ID liên tục, không trùng; (4) không vượt ranh giới B1–B15; (5) điểm 91 ≥ 85, không must-fix, ⑤ = 5, không `pass-without-evidence`. Điều kiện (6) "dừng cho Hồng xem" là bước của orchestrator, không thuộc review.

**Kết quả loop 0 → loop 1:** MF-1, MF-2, SF-1…SF-9 và 4 nit **đều đã sửa** (SF-5 sửa đúng nội dung nhưng sinh ra lỗi tham chiếu chéo, xem SF-L1-1). Loop sửa **làm phát sinh** 4 điểm should-fix mức thấp, chủ yếu là tham chiếu ID cũ còn sót ở P3 sau khi P1 đánh lại số (không có điểm nào chặn exit):

1. **SF-L1-1:** P3 trỏ `[TTN1_21]` và `[TTN1_47]` là ID cũ của P1. Sau đánh lại số hai ID này là case khác.
2. **SF-L1-2:** TP bảng Q (Q-28, Q-29) liệt case chưa khớp Note của P3.
3. **SF-L1-3:** intake `:442`, `:559` còn mô tả Q-02 là "case 2 TK / nhiều TK liên quan", chưa theo MF-2 (kể cả 1 TK).
4. **SF-L1-4:** `[TTN1_31]` bước 1 khẳng định một tên gợi nhớ không gắn `Chờ Q-02`.

## 2. Verify-on-disk (đếm độc lập bằng script, không tin số trong file)

| Kiểm | P1 | P3 | So với file |
| --- | --- | --- | --- |
| Số case / 15 ô / ID | **103** dòng `[TTN1_01]…[TTN1_103]` liên tục, 0 trùng, 103/103 đủ 15 ô | **100** dòng `[TTN3_01]…[TTN3_100]` liên tục, 0 trùng, 100/100 đủ 15 ô | Khớp Manual test (P1 `:24`, P3 `:23`), Thống kê, TP `:148`, intake `:639`, `QA_COVERAGE_MATRIX` |
| A / B | A **87** (`:35-127`), B **16** (`:135-150`); A trước B (A tối đa ID 87, B từ 88) | A **86** (`:34-124`), B **14** (`:133-147`); A tối đa 86, B từ 87 | Khớp P1 `:176`, P3 `:167` |
| Category | A: Positive 43 · Negative 7 · Edge 22 · Security 15; B: UI 9 · Edge 5 · Security 1 · Performance 1 | A: Positive 33 · Negative 8 · Edge 37 · Security 6 · UI 2; B: Edge 7 · UI 3 · Negative 2 · Security 1 · Performance 1 | Khớp P1 `:177`, P3 `:168`; mọi giá trị hợp lệ |
| Nhóm plan (Note) | MO 9/0 · QX 16/1 · TEN 13/2 · DL 18/1 · AV 14/3 · DONG 9/1 · X 8/8 | DEM 19/1 · TAB 20/0 · DH 14/0 · CHIP 20/0 · CN 11/0 · X 2/13 | Khớp P1 `:185-192`, P3 `:177-183`; 203/203 có mã nhóm |
| `Chờ Q-nn` trong Expected (A) | **6**: `[TTN1_27]`, `[28]`, `[29]`, `[30]`, `[31]`, `[37]` (đều Q-02) | **1**: `[TTN3_70]` (Q-06) | Khớp P1 `:178`, P3 `:169`, TP `:148` (7 Chờ) |
| `Chờ` ở B | 0 | 0 | Đúng rule |
| `ĐO & GHI` | A 0 · B 16/16 | A 0 · B 14/14 | Đúng rule |
| `❓ Cần chốt` (Note) | A 6 · B 13 | A 4 (`[TTN3_18]`, `[19]` Q-30; `[70]` Q-06; `[78]` Q-29) · B 2 (`[87]`, `[100]`); Q-28 đã đóng nên không còn `❓` | Khớp P1 `:178` |
| Chặn thực thi | **17** (A 15 / B 2): QX 3, TEN 1, DL 7, AV 2, DONG 4 | **14** (A 12 / B 2): DEM 4, TAB 1, DH 3, CN 5, X 1 | Khớp P1 `:186-190`, P3 `:170`, `:177-183`; tổng 31 = TP `:148` |
| Round / Error / Date / Tester | 103/103 `Todo ×3`; trống | 100/100 `Todo ×3`; trống | Đúng skill §2 |
| Trace BR | 0 trống; A không có `liên quan` / `N/A`; B đều `(liên quan)` / `N/A` / `§` / `HQ` | như P1 | 0 `no-such-ac`, 0 `template-violation` |
| Expected theo bước | 0 lệch (mọi số trong Expected có trong Steps) | 0 lệch | Đúng quy ước 2026-10-15 |
| Note đủ Nhóm / Ưu tiên / Nguồn / Evidence | 103/103 | 100/100 | SF-9 đóng (loop 0: 39 case B thiếu Ưu tiên, 13 case thiếu Nguồn) |
| B có `Lý do thêm` | 16/16 | 14/14 | Đúng skill §3.6 |
| Bảng Q ↔ Note case | 15 hàng khớp tuyệt đối (Q-02, 07, 08, 12, 16, 18, 20, 22, 23, 24, 25, 26, 27) | Q-28, 29, 30, 31 khớp tuyệt đối; Q-06 liệt `[TTN3_70]` | SF-8 đóng. `Q-1…Q-4` do script bắt nhầm `HQ-n`, không phải Q |
| Tham chiếu chéo trong file | 0 hỏng; không case nào trỏ `[TTN1_nn]` khác trong hàng case | 0 hỏng trong P3; **4 tham chiếu `[TTN1_21]` / `[TTN1_47]` sai ID** (xem SF-L1-1) | — |
| Ma trận BR / AC ↔ cột Trace | 0 lệch thực chất; 2 nit (`[TTN1_08]` trong dải BR-01, `[TTN1_38]` trong hàng AC-19) | 0 lệch | — |
| Trích dẫn `NRTT:n "…"` | **178/179** nguyên văn đúng dòng; còn lại là trích dải `NRTT:61-65` ghép 2 dòng, đúng nghĩa | — (đã gộp) | 4 trích diễn ý của loop 0 đã bỏ ngoặc kép |
| Chuỗi biên (NFC) | TEN-24/25/26 = 24/25/26; TEN-25P = 25 ký tự, **4** khoảng trắng (khớp Data `:71`); TEN-25V/26V = 25/26; TEN-SP25 = 26 (ký tự 25 là khoảng trắng); TEN-EMO-25/26 = 25/26; GN-40 = 40; 25 ký tự đầu GN-40 khớp `[TTN1_37]` | G-TEN26 = 26, 25 ký tự đầu khớp `[TTN3_85]`, `[86]`; G-TENDAI = 37 | Đúng |
| Chuỗi tấn công nguyên dạng | Không có | Không có | Đúng brief |

## 3. Bảng đối chiếu MF / SF / nit của loop 0

| ID loop 0 | Trạng thái | Bằng chứng trên disk |
| --- | --- | --- |
| **MF-1** vế BR không AC → nhóm A | **Đã sửa** | P1: 6 case B → A: BR-01 `[TTN1_09]` `:43`, BR-02 `[25]` `:60`, BR-11 emoji `[38]` `:74`, BR-12 `[54]` `:91`, `[55]` `:92`, `[56]` `:93`. P3: BR-11 tên nhóm `[TTN3_85]` `:123`, `[86]` `:124`; 7.2#8 phần "không số / không (0) / không chip" tách thành `[TTN3_19]` `:52`; BR-08 "dòng đã cuộn tới" `[TTN3_47]` `:82`. Cả 10 case: Trace `BR-xx` / mục, 0 `ĐO & GHI`, Note ghi "nhóm A theo quyết định của Hồng (MF-1)". Expected so với NRTT: `[09]` ↔ `:453` đúng chữ; `[25]` ↔ `:454` ("không mở trình xem"); `[38]` ↔ `:463` (đếm cả emoji); `[54]`–`[56]` ↔ `:464` ba vế đúng chữ; `[TTN3_19]` ↔ `:434`; `[TTN3_47]` ↔ `:460`; `[TTN3_85]`, `[86]` ↔ `:463`, `:290`. Phần còn ở B đều là Q chưa chốt hoặc chỉ đo được: P1 `[88]` (Q-26), `[89]` (Q-18), `[90]` (Q-27), `[91]` thứ tự hiển thị, `[92]`, `[93]` (GA-07), `[94]` (Q-24), `[96]` (Q-20), `[97]` (Q-22), `[98]` (Q-16); P3 `[87]` hình thức lỗi (Q-30), a11y, PS, charter. TP `:17`, `:40`, `:417` (điều kiện 1b), `:420` (hard gate security tính BR-02 / BR-12), intake `:229`, brief `:67` đã đổi theo. |
| **MF-2** tên gợi nhớ → `Chờ Q-02` kể cả 1 TK | **Đã sửa** | `[TTN1_27]` `:63`, `[28]` `:64`, `[29]` `:65`, `[37]` `:73` (cộng `[30]`, `[31]` cũ): Expected ghi `Chờ Q-02` + (a) / (b) chép từ intake + kỳ vọng tạm `[giả định Q-02]`; Note bỏ lập luận "NR và G032 cho cùng kết quả". `[TTN1_38]` dùng tên Zalo có emoji, Note ghi rõ không thay bằng tên gợi nhớ. AC-18 chuyển "phủ một phần" (`[TTN1_26]` `:62` phủ [1]) ở ma trận `:219`, Điểm tự quyết `:285`, Q-02 `:158`, TP `:72`, `:151`, `:417`, intake `:424`, `:593`, brief `:50-52`. Script rà mọi case có chữ "gợi nhớ" trong Expected: 6/6 `Chờ Q-02`; các case khác chỉ nhắc "icon đặt tên gợi nhớ" (vắng mặt), không khẳng định tên. Còn 2 nit nhỏ: SF-L1-3, SF-L1-4 |
| **SF-1** thiếu vai U-QLN | **Đã sửa** | `[TTN1_19]` `:54`: U-QLN × {E1, KC, D} → popup giới hạn, Trace `BR-02 · 7.1.1#4`, Security, Expected đúng NRTT `:454`; dữ liệu U-QLN ở Quy ước `:259`, TP `:285`, ma trận bảng quy tắc `:236` |
| **SF-2** Network / DOM 1/3 nhánh | **Đã sửa** | `[TTN1_23]` `:58`: bước 6–7 lặp cho KC và D (đủ E1, KC, D); Expected từng nhánh; Note giữ "Chặn thực thi một phần Q-22", phát lại request ở `[TTN1_97]` (B) |
| **SF-3** `[TTN3_92]` tầng dữ liệu ở B | **Đã sửa** | `[TTN3_14]` `:47` (A, Security, AC-36[2]): không response / DOM nào chứa tên G-C1…G-C5; `[TTN3_96]` `:143` (B) chỉ còn xác định / phát lại request (Q-22). Lưu ý: tiêu chí tầng dữ liệu vượt chữ NRTT (`:569` chỉ nói "không hiển thị thông tin"); writer đã nêu ở P3 `:296` và căn cứ TP B13, chấp nhận |
| **SF-4** TP T_wait vs `[TTN3_65]` | **Đã sửa** | TP `:360` (T_wait): "chỉ là tham số chờ khi thực thi, không dùng để khẳng định kỳ vọng thay cho GA-04"; không còn câu "AC-27, AC-44" dùng T_wait; `:197` GA-04 ghi nhận |
| **SF-5** chuỗi Z2 → Nhóm chung | **Đã sửa (có lỗi tham chiếu)** | `[TTN3_09]` `:42`: G-Z2a → Thông tin nhóm → B → "Nhóm chung (2)" → chỉ G-Z2a, G-Z2b, không G-T1; đúng NRTT `:464`, `:476`. Note `:42` và Điểm tự quyết `:297` còn trỏ `[TTN1_47]` (ID cũ), xem SF-L1-1 |
| **SF-6** 7.3#2 Giới tính bị che | **Đã sửa** | `[TTN1_42]` `:79`: Giới tính bị che → không hiển thị dòng; Ngày sinh `••/••/••••`, SĐT `••••••••••` vẫn hiện; khớp NRTT `:445`; Note "Blocked nếu Zalo không có tùy chọn ẩn giới tính (Q-08)" |
| **SF-7** BR-08 n = 0 khi quay lại | **Đã sửa** | `[TTN3_48]` `:83` (B0' chỉ 1 nhóm chung G-S1, rời nhóm, quay lại → câu rỗng, ẩn tab và ô tìm kiếm, dòng "Nhóm chung (0)"); khớp NRTT `:460`, `:477`, `:496`; dữ liệu B0', G-S1 ở Quy ước `:257`, `:271`, TP `:318`, `:334` |
| **SF-8** bảng Q ↔ Note P3 | **Đã sửa** | Script: Q-28 [46][47][48], Q-29 [77][78][100], Q-30 [18][19][87] khớp bảng `:156-158` và Note; intake `:537`, `:542`, `:546`, `:572-573` cùng danh sách. Còn TP `:466-467` chưa khớp (SF-L1-2) |
| **SF-9** Note B thiếu Ưu tiên / Nguồn | **Đã sửa** | 203/203 Note có `Ưu tiên`, `Nguồn`, `Evidence`; 30/30 case B có `Lý do thêm` |
| Nit TEN-25P "5 khoảng trắng" | **Đã sửa** | `[TTN1_35]` `:71` ghi 4 khoảng trắng; script đếm 4 |
| Nit badge "(Trưởng nhóm / trống)" | **Đã sửa** | `[TTN1_85]` `:125` (cũ `[77]`) ghi "Trưởng nhóm / Phó nhóm / trống" |
| Nit 4 trích diễn ý có ngoặc kép | **Đã sửa** | `[TTN1_03]`, `[23]`, `[34]`, `[71]`: script 178/179 trích đúng nguyên văn; không còn trích sai |
| Nit "chặn thực thi một phần" chữ thường | **Đã sửa** | `[TTN3_81]` `:118` viết hoa; grep chữ thường chỉ còn ở phần tiêu đề / mô tả / thống kê, không ở Note case |

**Q tạm → chính thức.** Q-26, Q-27 (P1, `:169-170`) và Q-28…Q-31 (P3, `:156-159`) khớp intake `:529-550`, `:571-573`; không còn mã `Q-P<n>-nn` trong hai file case. Q-28 đóng đúng căn cứ AC-11[3] (NRTT `:544`); `[TTN3_46]`, `[47]`, `[48]` khẳng định theo (a). Q-26, 27, 29, 30, 31 "không trọng yếu", ĐO & GHI hoặc chưa có case (Q-31).

## 4. Anti-hallucination

- **① Faithfulness (5):** 173/173 case nhóm A (87 + 86) trace mã có thật (BR / AC / TOAST / UF / EP / bảng 7.x); 0 `no-such-ac`; 0 `out-of-spec-case`. 30/30 case nhóm B có `(liên quan)` / `N/A — QA bổ sung` và `Lý do thêm`. 10 case mới chuyển B → A theo MF-1 đều khẳng định đúng chữ NRTT (bảng ở mục 3), không bịa thêm hành vi. Các kỳ vọng tạm `[giả định Q-02]` nằm trong ô `Chờ`, không dùng để kết luận Pass / Fail. Câu UI vẫn nguyên văn ("Bạn không có quyền xem thông tin tài khoản này. Vui lòng liên hệ quản trị viên để được hỗ trợ.", "Không có nhóm chung trong phạm vi bạn được phép xem", TOAST-15 / 16). `[TTN3_14]` mở rộng AC-36[2] xuống tầng response / DOM: ngoài chữ NRTT nhưng có TP B13 và đã được writer ghi nhận, giữ ở nhóm A (hard gate security).
- **② Attribution (4):** không có finding nào của reviewer thiếu file:line. Trừ 1 vì tham chiếu chéo sai ID ở P3 `:42`, `:47`, `:296`, `:297` (SF-L1-1) và danh sách case trong TP `:466-467` lệch Note (SF-L1-2). Không có `pass-without-evidence` (design mode; 203/203 case có `Evidence`).
- **⑤ Contradiction (5):** không case nào trái chữ NRTT: đã đối chiếu từng Expected của case mới / đổi với dòng NRTT. Vênh giữa các artifact chỉ còn ở mô tả (SF-L1-2, SF-L1-3), không đổi kỳ vọng nào, theo tiền lệ GONI-US3 / US4 loop 1 xếp should-fix, giữ ⑤ = 5.

## 5. Độ phủ đợt 1 (đếm độc lập, chỉ AC / BR / TOAST plan giao cho P1, P3; chỉ case nhóm A không `Chờ`)

| Phần | Mục giao (TP `:153-162`, `:417`) | Có case A không `Chờ` | Ghi chú |
| --- | --- | --- | --- |
| P1 · AC | AC-01, 02, 03, 04, 18, 19, 28, 29, 30, 31, 32, 77 + AC-15[2], AC-78[1] (14) | **14/14** | AC-18: [1] có `[TTN1_26]`; [2] chỉ có case `Chờ Q-02` (`[27]`, `[30]`, `[31]`) → **phủ một phần** theo quyết định của Hồng. AC-19 có `[32]`–`[36]`, `[37]` `Chờ` |
| P1 · BR | BR-01, 02, 10, 11, 12, 14, 15 (7) | **7/7** | BR-10: chỉ vế tên Zalo (`[TTN1_26]`) không `Chờ`, vế tên gợi nhớ `Chờ Q-02`. BR-01 / 02 / 11 / 12 mọi vế quy tắc (kể cả vế không AC) đã có case A |
| P1 · bảng | 7.1.1 #1–#4 + ghi chú; 7.2 #1–#4; 7.3 #1–#4 | đủ dòng | 7.3#2 vế Giới tính bị che có `[TTN1_42]` (SF-6) |
| P3 · AC | AC-11, 12, 13, 33, 34, 35, 37, 38, 39, 40, 41, 43, 44, 82, 90, 91 + AC-36[1][2] (18) | **18/18** | AC-44: [1] ẩn chip thời điểm là `[TTN3_70]` `Chờ Q-06`; vế quay lại / chuyển hội thoại `[71]`, `[72]` không `Chờ` → phủ một phần |
| P3 · BR | BR-08, 26, 27, 28, 29, 30, 32, 33, 34, 46 (10) (+ BR-07 vế dòng cũ, BR-11 dẫn chiếu) | **10/10** | BR-08 đủ vế (dòng đã cuộn tới `[47]`, n = 0 `[48]`); BR-33 vế thời điểm `Chờ Q-06` |
| P3 · TOAST / bảng | TOAST-15, TOAST-16; 7.2#8 | 15: `[81]`, `[82]`, `[84]` · 16: `[83]` · 7.2#8: `[18]`, `[19]` (A), `[87]` (B, hình thức) | Đủ |

`coverage% = 32/32 mục AC giao cho đợt 1 có ≥ 1 case nhóm A không Chờ = 100%` → acCoverage = 5. Hai nhánh còn chờ Q (AC-18[2], thời điểm ẩn chip của AC-44) nằm trong phần "phủ một phần" đã ghi minh bạch ở ma trận (P1 `:219`, P3 `:222`), TP `:417`, `QA_COVERAGE_MATRIX`.

**Lớp case (nhóm A, không `Chờ`).** Số lớp theo AC gần như không đổi so với loop 0: AC-01, 02, 30, 32, 77, 12, 13, 35, 38, 41, 43, 91 chỉ có Positive; AC-19, 44, 78[1], 90 chỉ có Edge; AC-18 nay chỉ còn Positive ([1]). Phần lớn là AC một kịch bản, không xếp must-fix. Các lỗ an ninh lớn của loop 0 (vế BR-01 / 02 / 12, U-QLN, Network 3 nhánh) đã đóng. caseCompleteness giữ 4 vì còn AC một lớp.

## 6. Trọng tâm high-risk (kiểm lại sau sửa)

- **Ma trận 7.1.1:** 4 dòng × 7 vai (nay thêm U-QLN `[TTN1_19]`) × {gán người khác, chưa gán, chưa có}; TK nơi mở `[TTN1_24]` (E2: Z1 giới hạn, Z2 đầy đủ). Network / DOM `[TTN1_23]` đủ 3 nhánh của 7.1.1#4.
- **Cô lập 2 TK Zalo:** `[TTN1_24]`, `[46]`, `[51]`, `[52]`, `[30]`, `[31]` (P1), `[TTN3_06]`…`[09]` (P3, nay có chuỗi Z2 → Thông tin nhóm → TK → Nhóm chung). Tất cả Security hoặc multi-tenant, có evidence ghi TK liên kết.
- **Quy tắc an ninh vế không AC (hard gate `security-test`):** BR-01 `[TTN1_09]`, BR-02 `[25]`, BR-12 `[54]`–`[56]` nay ở nhóm A nên vào tiêu chí sign-off (TP `:420`). TP `:422` (`data-integrity`) cùng cơ chế cho đợt 2.
- **Dữ liệu riêng tư 7.3:** 4 trạng thái × trường (`[TTN1_39]`–`[44]`, `[57]`–`[61]`), thêm Giới tính bị che `[42]`.

## 7. Ranh giới B1…B15 và trùng lặp P1 ↔ P3

- Case mới / chuyển nhóm không vượt ranh giới: `[TTN1_19]` (P1-QX), `[TTN3_09]`, `[14]`, `[47]`, `[48]` chỉ dùng Thông tin nhóm / popup TK làm lối vào và để quay lại (B3 / B4), không kiểm nội dung P5. `[TTN3_85]`, `[86]` dẫn chiếu BR-11 bằng TEN-26 của TTN1 (B5, ≤ 2 case).
- Không có case trùng giữa P1 và P3. `[TTN3_09]` (số / danh sách theo Z2) khác `[TTN1_52]` (dữ liệu hồ sơ theo Z2).

## 8. Must-fix

Không có. Không critical, không high, không medium.

## 9. Should-fix (mới, phát sinh từ loop sửa)

| ID | Sev | Vị trí | Vấn đề | Đề xuất | Ai sửa |
| --- | --- | --- | --- | --- | --- |
| SF-L1-1 | low–medium | P3 `:47` (`[TTN3_14]` Note "cùng cách làm `[TTN1_21]`"); P3 `:42` (`[TTN3_09]` Note "`[TTN1_47]` để cho P3"); P3 `:296` (Điểm tự quyết #15, `[TTN1_21]`); P3 `:297` (#16, `[TTN1_47]`) | P1 đánh lại số (21 → 23, 47 → 52) nhưng 4 tham chiếu trong P3 còn ID cũ. Hiện `[TTN1_21]` là case U-HT mở avatar header hội thoại chưa gán (`:56`), `[TTN1_47]` là case "không lấy được ảnh đại diện" (`:84`). Hai ID đúng là `[TTN1_23]` (Network / DOM, `:58`) và `[TTN1_52]` (TK qua popup mở tiếp, `:89`). Không đổi Trace hay Expected, nhưng người đọc Note sẽ nhảy sai case | Sửa 4 chỗ: `[TTN1_21]` → `[TTN1_23]`, `[TTN1_47]` → `[TTN1_52]` | writer P3 |
| SF-L1-2 | low | TP `:466` (Q-28 liệt `[TTN3_47]`, `[TTN3_46]`, thiếu `[TTN3_48]`); TP `:467` (Q-29 liệt `[TTN3_76]`, `[TTN3_78]`; thực tế Note nhắc Q-29 ở `[77]`, `[78]`, `[100]`, còn `[76]` là case "mất quyền xem cả 3 nhóm", không nhắc Q-29) | Danh sách case của Q-28 / Q-29 trong bảng Q của TP chưa đồng bộ với P3 `:156-157` và intake `:537`, `:542` | Q-28 → `[46]`, `[47]`, `[48]`; Q-29 → `[77]`, `[78]`, `[100]` | planner |
| SF-L1-3 | low | Intake `:442` (tiêu đề Q-02 "chặn viết nhóm case 2 TK / nhiều TK liên quan"), intake `:559` (bảng tóm tắt Q "case 2 TK / nhiều TK liên quan") | Mô tả mức chặn của Q-02 chưa theo MF-2. Cùng file `:424`, `:599` và TP `:72` đã ghi "mọi kỳ vọng tên gợi nhớ, kể cả 1 TK" | Đổi hai chỗ thành "chặn mọi kỳ vọng tên gợi nhớ, kể cả case 1 TK" | intake-classifier |
| SF-L1-4 | low | P1 `:67` (`[TTN1_31]` Expected bước 1) | Bước 1 khẳng định popup Z1 hiển thị "QA-TTN GN Ba" (tên gợi nhớ) mà không có `Chờ Q-02`; quy tắc MF-2 là mọi kỳ vọng tên gợi nhớ ghi `Chờ`. Kết quả này đúng ở cả hai mô hình (a) / (b) nên không sai nội dung, chỉ lệch quy tắc đã chốt | Gắn `Chờ Q-02` (có thể ghi "[giả định Q-02] như nhau ở (a) / (b)") hoặc bỏ khẳng định bước 1, chỉ để bước 3 | writer P1 |

## 10. Nit

- P1 `:220` ma trận AC-19 liệt `[TTN1_38]` (Trace chỉ `BR-11`, không AC-19) và P1 `:200` dải BR-01 `[TTN1_01]`…`[TTN1_09]` gồm `[TTN1_08]` (Trace `AC-77`). Không ảnh hưởng độ phủ.
- P3 `:46` (`[TTN3_13]` Note) "tầng dữ liệu: `[TTN3_96]`" nên thêm `[TTN3_14]` (phần tìm chuỗi nay ở nhóm A).
- P1 `:63` / `:65` / `:73` kỳ vọng tạm `[giả định Q-02]` đặt chung ô Expected cùng phương án (a) / (b): tester dễ đọc nhầm thành tiêu chí Pass. Cân nhắc đặt `[giả định Q-02]` ở dòng riêng. Không bắt buộc.
- P3 `:151` liệt Q nhắc ở Note nhưng thiếu Q-03 (`[TTN3_70]`, kèm GA-03 không duyệt). Không ảnh hưởng.
- P1 `:274` (Quy ước dữ liệu) ghi GN-EMO dùng ở `[TTN1_37]`, `[89]` nhưng `[TTN1_37]` dùng GN-40; chỉ `[89]` (B) dùng GN-EMO.

## 11. AC traceability (tóm tắt, nhóm A không `Chờ`)

- **P1:** AC-01 (2) · AC-02 (5) · AC-03 (3) · AC-04 (2) · AC-15[2] (1) · AC-18 (1, [1]) · AC-19 (5) · AC-28 (5) · AC-29 (7) · AC-30 (4) · AC-31 (1) · AC-32 (1) · AC-77 (2) · AC-78[1] (1).
- **P3:** AC-11 (3) · AC-12 (3) · AC-13 (3) · AC-33 (2) · AC-34 (2) · AC-35 (2) · AC-36[1] (`[12]`) · AC-36[2] (`[13]`, `[14]`) · AC-37 (6) · AC-38 (1) · AC-39 (3) · AC-40 (3) · AC-41 (3) · AC-43 (1) · AC-44 (2) · AC-82 (3) · AC-90 (1) · AC-91 (3).
- `Chờ`: P1 6 case Q-02; P3 1 case Q-06. Không mục nào của đợt 1 chỉ có case `Chờ`.

## 12. Không kiểm chứng được

- Build và hành vi thực trên staging; Zalo có trả dạng "bị che" cho Giới tính không (Q-08, GA-06).
- Cách cấp quyền Phân công khách hàng (Q-07); thời điểm đồng bộ thành viên / trưởng nhóm (Q-21); Figma (Q-25).
- Zalo có cho đặt tên nhóm G-TEN26, tên có khoảng trắng liên tiếp, tên có emoji không.
- Ánh xạ ID cũ → mới theo bảng ở P1 `:300` / P3 `:305`: không có bản trước trên disk để đối chiếu từng dòng; kiểm bằng nội dung từng tham chiếu và bằng script cho cả hai file (chỉ phát hiện SF-L1-1).
- Intake và TP các mục ngoài P1 / P3 không đọc.

## 13. Score

```yaml
status: warnings            # 0 must-fix; 4 should-fix low (SF-L1-1…4); 5 nit
mode: design
featureId: "NR-THONG-TIN-TK-NHOM-CHUNG (đợt 1: P1 + P3)"
loopIteration: 1
score:
  antiHallucination:
    faithfulness: 5     # 173/173 case A trace thật; 10 case mới chuyển B→A khẳng định đúng chữ NRTT; MF-2 đã bỏ lập luận GA-02; 178/179 trích nguyên văn (1 trích dải 61-65)
    attribution: 4      # trừ 1: 4 tham chiếu [TTN1_21]/[TTN1_47] sai ID ở P3 (:42, :47, :296, :297) + TP :466-467 lệch Note P3
    contradiction: 5    # không case nào trái chữ NRTT; vênh chỉ ở mô tả intake :442/:559 (SF-L1-3), theo tiền lệ là should-fix
    subtotal: 14
  quality:
    acCoverage: 5           # 32/32 mục AC giao đợt 1 có >=1 case nhóm A không Chờ (AC-18, AC-44 phủ một phần theo Q); BR 7/7 + 10/10; TOAST 2/2
    caseCompleteness: 4     # vế an ninh BR-01/02/12 + U-QLN + Network 3 nhánh đã đóng; còn nhiều AC một kịch bản chỉ một lớp (Positive hoặc Edge)
    defectQuality: n/a      # design mode
    automationStability: n/a   # automationPresent: false
  total: 91                 # 40*(14/15) + 60*(avg(5,4)=4.5/5) = 37.33 + 54.00 = 91.33 -> 91
  gate: pass                # SCORING rule 1: 0 critical/high · rule 2: ⑤ = 5, không pass-without-evidence · rule 3: 91.33 >= 85
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # exit đợt 1 đạt; SF-L1-1…4 sửa nhanh khi tiện, không chặn. Orchestrator dừng cho Hồng xem (điều kiện 6) trước khi mở đợt 2
```
