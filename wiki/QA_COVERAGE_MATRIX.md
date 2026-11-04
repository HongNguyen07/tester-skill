# QA Coverage Matrix — GENERATED VIEW (đừng hand-edit)

> **View sinh ra** từ các file nguồn: `wiki/features/FEAT-*.md` (AC/US) +
> `wiki/qa/test-cases/*.md` + `wiki/qa/test-runs/*.md` + `wiki/qa/defects/*.md`.
> `qa-wiki-logger` regenerate. 1 hàng = 1 FEAT. Nguồn chuẩn ở file FEAT/test-cases, KHÔNG ở đây.

## Ma trận phủ theo feature

> **Lưu ý regenerate 2026-09-28:** project chưa có `wiki/features/FEAT-*.md` cho 2 dòng dưới
> (nguồn = raw spec `wiki/document/srs/*.md`). Cột "FEAT" ghi id + `(no FEAT spine)`; cột
> "# AC"/"QA status" là suy ra từ chính file test-cases (không có `status.qa`/milestones để mirror).
> `git pull` bị skip (agent chạy này không có Bash) — số liệu đọc trực tiếp từ working tree.
>
> **Cập nhật 2026-10-30:** thêm hàng CR-LICH-SU-NHOM (cũng `no FEAT spine`; nguồn = phiếu CR trong `tailieu/`).
> Các hàng ZALO-OTP / Z-02 giữ nguyên số của lần regenerate trước (không đọc lại nguồn lần này).
>
> **Cập nhật 2026-10-31:** thêm NR-SUPPORT-01 (cũng `no FEAT spine`; nguồn = tài liệu NR trong `tailieu/`): 1 hàng tổng + 3 hàng con thụt `↳` cho slice S1/S2/S4 (hàng con nằm trong hàng tổng, không cộng dồn). Số liệu đọc từ file case/intake/initiative; các hàng cũ không đổi.
>
> **Cập nhật 2026-11-04:** thêm CRNR-TRINH-XEM-ANH (cũng `no FEAT spine`; nguồn = tài liệu CR/NR trong `tailieu/`). Các hàng cũ không đổi; số liệu hàng mới đếm lại bằng Grep trên file case (197 ID, 40 `Chờ Q-`).
>
> **Cập nhật 2026-11-04 (lần 2):** thêm G034 (cũng `no FEAT spine`; nguồn = spec G034 trong `tailieu/`). Các hàng cũ không đổi; số liệu hàng mới đếm lại bằng Grep trên file case (212 ID, 30 `Chờ Q-`).

| FEAT | # AC | # Test case | AC phủ % | Đã chạy % | Passed % | Defect mở | QA status | Sign-off |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ZALO-OTP *(no FEAT spine)* | n/a¹ | 102 | 100%² | 0% | 0% | 0 | in-progress | ☐ |
| Z-02 *(no FEAT spine)* | 31 | 95 | 100%³ | 0% | 0% | 0 | in-progress | ☐ |
| CR-LICH-SU-NHOM *(no FEAT spine)* | 27 (+13 BR) | 183 (A 142 / B 41) | 85%⁴ (23/27) | 0% | 0% | 0 | in-progress (design) | ☐ |
| NR-SUPPORT-01 *(no FEAT spine, 8 slice INIT-001)* | 16 (+34 BR, 24 FR) | 299 (S1 55 / S2 142 / S4 102; 5 slice còn lại chưa thiết kế) | 50%⁵ (8/16) | 0% | 0% | 0 | in-progress (design 3/8 slice) | ☐ |
| ↳ NR-SUPPORT-01-S1 *(Quyền, cô lập, đường vào)* | 3 sở hữu (+3 BR) | 55 (A 50 / B 5) | 100%⁵ (3/3) | 0% | 0% | 0 | in-progress (design, review 94 pass) | ☐ |
| ↳ NR-SUPPORT-01-S2 *(Khách: tạo, danh sách, chi tiết)* | 2 sở hữu (+5 BR) | 142 (A 128 / B 14) | 100%⁵ (2/2; AC-02 chỉ vế tạo) | 0% | 0% | 0 | in-progress (design, review 94 pass) | ☐ |
| ↳ NR-SUPPORT-01-S4 *(Gopany: hàng chờ, nhận, giao, trả lời)* | 3 sở hữu (+5 BR) | 102 (A 82 / B 20) | 100%⁵ (3/3) | 0% | 0% | 0 | in-progress (design, review 94 pass) | ☐ |
| CRNR-TRINH-XEM-ANH *(no FEAT spine)* | 27 (+39 BR) | 197 (A 156 / B 41) | 96%⁶ (26/27) | 0% | 0% | 0 | in-progress (design) | ☐ |
| G034 *(no FEAT spine)* | 37 (+14 BR) | 212 (A 162 / B 50) | 100%⁷ (37/37, có điều kiện Q-02/Q-04) | 0% | 0% | 0 | in-progress (design) | ☐ |

¹ Spec ZALO-OTP không đánh số AC — trace theo Section/S-step; proxy gần nhất là errorCode
(spec `tailieu/7` + `tailieu/8`): **17/17 = 100%** (thêm 30029 `account_already_verified` + 11000 cho verify; xem `qa/test-cases/ZALO-OTP.md` §2.9).
² Cập nhật 2026-10-02 theo `tailieu/8-verify-ma-otp.md` (verify-zalo-otp): 90→102 case (TC-91→102).
98/102 case đã resolve; 4 case ❓ (TC-04, TC-06 Gap #6; TC-11 Gap #5; TC-67 Gap #7) và 2 case ⚠️
(TC-60, TC-99 — Gap #8, thứ tự kiểm tra 30029/30014 vs 30028/30025) chờ BA/BE; không tính vào coverage
cho tới khi trả lời (không loại khỏi ma trận AC vì dòng đó vẫn có case khác phủ). Review: 85/100 pass (lần 2).
Gap còn mở: #1–#8 (xem `qa/test-cases/ZALO-OTP.md` §3; HB-002/HB-004/HB-005).
³ 31/31 AC (§11 spec) có ≥1 case không phụ thuộc gap; 17/95 case đánh dấu ❓ chờ 18 OQ ở
`qa/test-cases/Z-02.md` §3 (không ảnh hưởng tỉ lệ AC phủ vì mỗi AC còn case khác đã executable).
⁴ CR-LICH-SU-NHOM (phiếu CR "Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới", cập nhật 2026-10-30, mã case CRLS): **lane high-risk**, 3 hard gate (`data-integrity`, `security-test`, `cross-service-e2e` — gate thứ 3 tạm, xác nhận theo Q-03). 183 case = nhóm A (theo requirement) 142 + nhóm B (QA bổ sung) 41; trong A có 63 case `Chờ Q` (không tính phủ), 79 case không `Chờ`. AC phủ 23/27 = 85% **chỉ tính case A không `Chờ Q`**; 4 AC chưa có case không `Chờ` (AC-02, 04, 11, 23) do bị chặn bởi Q-01/Q-12; BR có case không `Chờ` 11/13 (thiếu BR-02, BR-11). **Con số có điều kiện Q-02** (giả định tạm "thành viên = tài khoản Zalo liên kết"); BA trả lời khác → rà lại. Review: 82/100 (vòng 2, gate `escalate`; vòng 1 = 79 loop-back). 16 câu hỏi Q-01…Q-16 chờ BA/Dev, **chặn**: Q-01, 02, 03, 04, 05, 11, 12, 15. Design-only — chưa execute nên không sign-off. Nguồn: `qa/intake/INTAKE-CR-LICH-SU-NHOM.md` · `qa/test-plans/TP-CR-LICH-SU-NHOM.md` · `qa/test-cases/CR-LICH-SU-NHOM.md`.
⁵ NR-SUPPORT-01 (New Request "Ticket hỗ trợ giữa Gopany và công ty khách" v1.0.0 31/10/2026, mã case SUP1/SUP2/SUP4; cập nhật 2026-10-31): **lane high-risk** (`high-risk-confirmed` 2026-10-31, shift-left), 6 flag, **4 hard gate** (`security-test`, `multi-tenant-isolation`, `data-integrity`, `cross-service-e2e`; 2 gate sau tạm theo Q-01/Q-14/Q-17). Design-only 3/8 slice (S1, S2, S4; S3, S5, S6, S7, S8 chưa bắt đầu). **Hàng tổng:** 299 case = nhóm A 260 (S1 50 / S2 128 / S4 82) + nhóm B 39 (5/14/20); không trùng AC giữa slice. AC phủ 8/16 = 50% **chỉ tính case A không `Chờ Q`**: 7 AC phủ đủ (AC-01, 03, 04, 05, 06, 08, 11) + AC-02 phủ vế "tạo" (vế "trả lời" thuộc S3); 8 AC còn lại (AC-07, 09, 10, 12, 13, 14, 15, 16) thuộc S3/S5/S6/S7/S8 chưa thiết kế (nếu chỉ tính AC phủ đủ: 7/16 = 44%). BR sở hữu có case 13/34 (S1: BR-01, 02, 16; S2: BR-03, 04, 05, 06, 24; S4: BR-08, 09, 10, 17, 23). **Case tính phủ (không `Chờ` toàn phần):** S1 41 (4 `Chờ`: Q-12 x2, Q-30 x2), S2 117 (35 `Chờ`, trong đó 11 `Chờ` toàn phần), S4 74 (8 `Chờ`) — mỗi slice đếm theo định nghĩa trong file case của slice, tổng 232. **Review:** 94/100 `pass` cả 3 slice (vòng 2 sau loop-back 86). **37 câu hỏi Q-01…Q-37** (`qa/intake/INTAKE-NR-SUPPORT-01.md` §7): **chặn thực thi** Q-01, 14, 15, 16, 17, 20 (+ Q-04, Q-11 một phần); **chặn kỳ vọng** Q-05, 09, 11, 12; chặn kỳ vọng một phần (S1/S2/S4 chạm) Q-28, 30 và các Q MỘT PHẦN khác (Q-02, 03, 06, 07, 08, 10, 18, 19, 23–27, 31–34). Dev status theo NR: đã merge `dev` 31/10 (hrm-api MR !4975, FE MR !3320), đã migration + `support:install` trên Test (công ty nhà id 38), **chưa nghiệm thu, chưa chạy ca nào** → không sign-off. Thực thi chờ G0 (Q-16) + Q-20 (Test dùng chung) trước; không có FEAT nên không có `status.qa`/`signedOff` để ghi. Nguồn: `document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md` · `qa/intake/INTAKE-NR-SUPPORT-01.md` · `qa/test-plans/TP-NR-SUPPORT-01-S{1,2,4}.md` · `qa/test-cases/NR-SUPPORT-01-S{1,2,4}.md`.
⁶ CRNR-TRINH-XEM-ANH (CR/NR "Bổ sung thao tác và cải thiện hiển thị trình xem ảnh", Approved 15/10/2026, cập nhật 2026-11-04, mã case TXAN): **lane normal**, flag `regression-scope` + `flaky-risk`, không hard gate. 197 case = nhóm A 156 (Positive 61 / Negative 21 / Edge 67 / UI 7) + nhóm B 41 (gồm regression kế thừa spec cha CR-ANH-VIEWER, chưa có test case riêng). Trong A có **40 case `Chờ Q-nn`** (không tính phủ), 116 case tính phủ. AC phủ 26/27 = 96% **chỉ tính case A không `Chờ`**: phủ đủ 19, phủ một phần 7 (AC-02, 05, 06, 12, 21, 23, 25), **chưa phủ AC-22** (toàn bộ `Chờ Q-03`: AC-21[3] vs AC-22[3] mâu thuẫn). BR có case không `Chờ` 38/39 (đủ 30, một phần 8; **chưa phủ BR-24**, chỉ có case `Chờ Q-03`). **27 câu hỏi Q-01…Q-27** (`qa/intake/INTAKE-CRNR-TRINH-XEM-ANH.md`), **chặn theo nhóm:** Q-01 (nấc scroll/trackpad), Q-02 (vị trí ảnh sau zoom khi ảnh nhỏ/lệch tâm vs CR:125), Q-03 (BR-24 kéo cả ảnh; AC-21[3] vs AC-22[3]). Con số có điều kiện các giả định minh bạch ghi ở file case ("Căn cứ cách hiểu"). Review: **88/100 `pass`** (vòng 1 sau loop-back vòng 0 = 77; 3 must-fix đã đóng; 2 nit sửa 2026-11-04). Phủ ≠ chạy được: cần Dev cung cấp `data-zoom`/`data-rotate` để đọc mức zoom, seed ảnh, chặn request ảnh (ảnh đang tải/lỗi). Design-only — chưa execute nên không sign-off; không có FEAT nên không có `status.qa`/`signedOff`. Nguồn: `qa/intake/INTAKE-CRNR-TRINH-XEM-ANH.md` · `qa/test-plans/TP-CRNR-TRINH-XEM-ANH.md` · `qa/test-cases/CRNR-TRINH-XEM-ANH.md`.
⁷ G034 ("Phân công hội thoại hàng loạt", tab thứ 2 của Thiết lập hội thoại; spec v1.2 2026-10-08, Draft; cập nhật 2026-11-04, mã case PCHL): **lane high-risk** (Hồng xác nhận shift-left 2026-11-02), hard gate `security-test`; flag `security-test` / `data-integrity` / `regression-scope` / `flaky-risk`. 212 case = nhóm A 162 (Positive 64 / Negative 27 / Edge 60 / Security 11) + nhóm B 50 (Edge 27 / UI 9 / Security 10 / Performance 4). Trong A có **30 case `Chờ Q-nn`** (không tính phủ), 132 case tính phủ. AC phủ 37/37 = 100% **chỉ tính case A không `Chờ`**: phủ đủ 33, một phần 4 (AC-03, 15, 27, 32); BR 14/14 (đủ 12, một phần BR09, BR12). **Con số có điều kiện 2 giả định minh bạch: Q-02** (phạm vi xem của nhân sự theo G034 BR02, không phải G002 BR09) **và Q-04** (quyền vào tab là "hoặc"); BA chốt khác → đổi/bỏ 2 case chỉ đúng theo BR02 ([PCHL_13], [PCHL_50]) và 9 case ma trận quyền. [PCHL_204]-[PCHL_206] (request thật qua HAR, Q-16) là giả định QA, **không tính phủ AC**. **29 câu hỏi Q-01…Q-29** (`qa/intake/INTAKE-G034.md`), **chặn:** Q-03 (cột nhân sự gồm ai + gán cho tài khoản Zalo chưa chia sẻ), Q-06 (gán/gỡ đồng thời), Q-16 (URL/API trả gì); MỘT PHẦN đáng kể: Q-09, Q-18. Đ-01 (G003 v1.11 vẫn chỉ Admin gỡ) và Đ-03 (phạm vi xem G034 BR02 vs G002 BR09) chờ BA. **Review: 100/100 `pass`** (vòng 0 = 86 loop-back; vòng 1 = 97 `escalate` do MF-5 [PCHL_211] dữ liệu mâu thuẫn, hết lượt loop; Hồng duyệt sửa → vòng 2 = 100). Phủ ≠ chạy được: cần Dev cấp hook lỗi một phần ([PCHL_126]), seed ≥201 / ≥1.000 hội thoại, script reset phân công, cách cấp quyền "Phân công khách hàng". Lưu ý: INTAKE/TP-CR-005 còn dựa bản CR-005 cũ (tailieu có "CR-005 ... (2).md"), chưa rà. Design-only — chưa execute nên không sign-off; không có FEAT nên không có `status.qa`/`signedOff`. Nguồn: `qa/intake/INTAKE-G034.md` · `qa/test-plans/TP-G034.md` · `qa/test-cases/G034.md`.

Đã chạy %/Passed % = 0% cho cả 9 dòng (4 dòng NR-SUPPORT-01 gồm 1 dòng tổng + 3 dòng con S1/S2/S4; dòng con nằm trong dòng tổng, không cộng dồn) — `qa/test-runs/` chỉ có `_template.md`, chưa có run nào.
Defect mở = 0 — `qa/defects/` chỉ có `_template.md`, chưa có defect nào được tạo.

## Chú thích cột
- **AC phủ %**: AC có ≥1 test case / tổng AC.
- **Đã chạy %**: test case có ≥1 run / tổng case.
- **Passed %**: case pass (evidence-backed) / tổng case.
- **QA status**: mirror `status.qa` trong FEAT (waiting | ready | in-progress | review | done).
- **Sign-off**: ✅ khi `milestones.qa.signedOff=true`.

## Protocol regenerate (qa-wiki-logger)
1. `git -C <wiki> pull`.
2. Glob `wiki/features/FEAT-*.md` (đọc AC + status.qa) + `wiki/qa/test-cases/*` + `test-runs/*` + `defects/*`.
3. Tính roll-up per FEAT → ghi đè bảng trên.
4. `git push`.

> Merge-safe: view là hàm thuần của nguồn chuẩn — 2 người regenerate → nội dung y hệt.
