---
name: OUTLINE-1712 nguồn Outline + trạng thái design (16 tài liệu, 3 đợt; cả 3 đợt design xong)
description: Run /qa-orchestrator 17/12/2026 cho 16 tài liệu Outline (docs.gopany.tech, trang "[HRM]_Công việc" + "Zalo Chat") chưa có case, tải vào tailieu/outline-2026-12-17/; brief wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md; chia 3 đợt (đợt 1 H1 H2 H3 Z08 Z09 Z10 Z13 design xong 17/12 — 558 case, commit ed5e8df; đợt 2 Z05 Z11 Z12 Z06 xong 18/12 — 802 case, review 94 pass, commit 916986a; đợt 3 Z07 Z04 Z03 Z02 Z01 xong 18/12 — 877 case, review 94.00 pass cả 5, chưa commit); không FEAT, chưa execute; tổng 16 tài liệu = 2.237 case
type: project
discipline: QA
created: 2026-12-17
lastVerified: 2026-12-18
---

> Cập nhật 18/12 (đợt 3): cả 16 tài liệu design xong; đợt 3 mô tả ở mục "Đợt 3" bên dưới (chưa commit).

16 tài liệu Outline (Gopany web: HRM module Dự án / Nhân sự + CRM Zalo Chat) chưa có test case, chạy `/qa-orchestrator` 17/12/2026. **Không FEAT spine, không `.project-config.yml`** (config inline ở brief); automation chưa cấu hình → chỉ design (shift-left), không execute, không sign-off.

**Nguồn:** `tailieu/outline-2026-12-17/` (dòng 1 mỗi file = comment nguồn + updatedAt, nội dung từ dòng 3; ảnh ở `anh/`). Bản Outline 17/12 là bản hiệu lực; bản cũ trong `tailieu/` (dán ảnh "(3)", người gửi & tên file, không gian hiển thị "(1)", responsive "(1) (1)") chỉ để rà chéo. Tài liệu không đánh BR/AC → intake gán mã theo thứ tự xuất hiện (ngoại lệ: DLGT đã có mã CR-01 / UF-01 / BR / AC; đợt 2: BLHT, TKLK, TNCH, XTFL tài liệu tự đánh mã, intake chỉ gán thêm mã cho quy tắc thiếu mã). Tiền tố trích: `HCB:` `HMT:` `HTK:` `ZDD:` `ZTG:` `ZCV:` `ZDL:` `ZBL:` `ZXT:` `ZLK:` `ZTN:` `ZPN:` `ZKG:` `ZDA:` `ZNG:` `ZRP:`.

**Quyết định của Hồng 17/12:** gate high-risk → shift-left Phase 2–3, case phụ thuộc Q chặn ghi `Chờ Q-nn` + Note "KHÔNG tính phủ"; duyệt hết GA của 16 intake (case dựa GA ghi `GA-nn` ở Trace); chia 3 đợt, dừng báo Hồng giữa đợt; Z02 + Z05 nâng high-risk; H2 thêm a11y (tối đa 2 case B). Hard gate: H1 `security-test`; Z10 `cross-service-e2e`; Z11 `security-test` + `cross-service-e2e`; Z06 `security-test`; Z07 `security-test` + `cross-service-e2e`; Z03 / Z02 `cross-service-e2e`; Z05 `security-test`. Không sửa case của feature cũ bị ảnh hưởng (CR-004, CR-LICH-SU-NHOM, G026, G033, G036, NR-THONG-TIN-TK-NHOM-CHUNG…) — chỉ ghi "Ảnh hưởng chéo".

**Đợt 1 (xong 17/12): 558 case, 7 feature, review 88.67–94 đều `pass`, đã commit ed5e8df:**

| Feature (mã) | Case (A / B) | Review | Ghi chú |
|---|---|---|---|
| HRM-CHUYEN-BUOC-DROPDOWN (CBDD) | 91 (76 / 15) | 91.33 | high-risk, `security-test`; 19 case Chờ; Q-01…Q-21; Q-07 seed chặn khi chạy |
| HRM-MO-TAC-VU-3-DANG (MTVD) | 51 (42 / 9) | 88.67 | normal + a11y; `[MTVD_041]` bỏ trống; Q-02, Q-04 chặn cục bộ; Q-01…Q-11 |
| HRM-TIM-KIEM-NHAN-SU (TKNS) | 130 (109 / 21) | 91.33 | normal; 23 A + 16 B Chờ; seed SD-ĐX chờ duyệt; Q-01…Q-21 |
| CRNR-DINH-DANG-SOAN-TIN (DDST) | 120 (89 / 31) | 91.33 | normal; 0 A Chờ; Q-01 có thể nâng `cross-service-e2e`; review còn 2 must-fix (MF-1 GA ↔ Trace, MF-2 `[DDST_112]`) chưa xác nhận đã vá |
| CR-TIN-GHIM-LIEN-KET (TGLK) | 69 (46 / 23) | 91.33 | normal; 0 A Chờ; Q-01…Q-12 |
| NR-CHUC-VU-PHAN-QUYEN (CVPQ) | 52 (36 / 16) | 94 | high-risk, `cross-service-e2e` ([CVPQ_024]); 7 Chờ; Q-01…Q-15 |
| CR-DUNG-LUONG-GUI-TEP (DLGT) | 45 (39 / 6) | 91 | normal; 6 A Chờ (Q-02 / Q-03); Q-05 (backend / Zalo đã nâng ngưỡng) quyết định chạy gửi thật được không; Q-01…Q-05 |

Điểm review đợt 1 chấm trên bản **trước vá**; số case trong review lệch file case cuối ở CBDD (88 → 91), TKNS (127 → 130), TGLK (68 → 69), MTVD (A 43 / B 8 → A 42 / B 9), DLGT (A 36 / B 9 → A 39 / B 6) — không re-review sau vá (HB-060, HB-061).

**Đợt 2 (xong 18/12): 802 case (A 657 / B 145), 4 feature, review cuối 94 `pass` cả 4 (Z11 qua loop-back → loop 1 → loop 2), đã commit 916986a (chưa push).** *Số 791 / 160 / 309 / 219 trong bản trước là số lúc gộp — bảng dưới là số cuối sau quyết định Hồng 18/12.* File case `wiki/qa/test-cases/<ID>.md`, TP `wiki/qa/test-plans/TP-<ID>.md`, review `wiki/qa/reviews/REVIEW-<ID>.md`, intake `wiki/qa/intake/INTAKE-<ID>.md`; ghi chú gộp `wiki/qa/features/OUTLINE-1712/_notes-dot2-gop.md` (nằm trong repo, thay cho notes scratchpad đã mất — HB-063); part gốc + ID-MAP ở `wiki/qa/test-cases/_parts-<ID>/`.

| Feature (mã, Z) | Case (A / B) | Chờ | Review | Q | Ghi chú |
|---|---|---|---|---|---|
| CRNR-BO-LOC-HOI-THOAI (BLHT, Z05) | 161 (118 / 43) | 13 (A 11 / B 2) | loop 0 91.33 → **loop 1 94.00 pass** (re-review rút gọn, 0 MF / SF mới) | Q-01…Q-23 (Q-13…23 mới) | high-risk, `security-test` (SEC-1…13); AC 21/21 (một phần AC-09, 14, 17); `[BLHT_161]` SEC-13 đã qua review; SF-6 / SF-9 / N-2 KHÔNG làm (giữ ID) |
| NR-XEM-TRUOC-FILE (XTFL, Z11) | **315 (269 / 46)** (+6 case: A `[XTFL_265]`–`[XTFL_269]` = FX36–41 / FX34 / FX33, B `[XTFL_315]` = FX35; B cũ +5 → `[270]–[314]`) | 22 (A 20 / B 2) | loop 0 91.33 loop-back → loop 1 94.00 → **loop 2 94.00 pass** | Q-01…Q-39 (Q-21…39 mới; Q-35 gắn FX33) | high-risk, `security-test` + `cross-service-e2e`; Q-03 (bộ xem Microsoft vào link tạm) chặn 67 case (61 A) → hard gate e2e chưa chứng minh được nếu chưa xử lý; Q-19 (Dev) 47 case; Q-37 = mâu thuẫn AC-33[2] vs BR-29; GA-14 chưa duyệt; còn vá nhỏ SF-8 (ma trận AC-02 thiếu `[269]`) + N-13 |
| NR-TK-LIEN-KET (TKLK, Z12) | 102 (86 / 16) | 14 (A 6 / B 8) | 94 pass (loop 0; SF-1…7 vá sau, chưa dòng re-review) | Q-01…Q-20 (Q-19, 20 mới) | normal, hard gate 0; 26/26 mã tài liệu; Error AC-09 / 10 chưa có case (chờ BA); 8 case cần QR |
| NR-TIM-NHOM-CHUNG (TNCH, Z06) | **224 (184 / 40)** (+5 case: A `[TNCH_181]`–`[184]`, B `[TNCH_224]`; B cũ +4 → `[185]–[223]`) | 23 (đều A) | loop 0 94 → **loop 1 94 pass** (headline; đếm nghiêm 82, Hồng nhận 94) | Q-01…Q-36 (Q-21…35 mới; Q-22 = seed lệch TP §3.6; Q-36 huỷ liên kết = Xoá TK, không chặn) | high-risk, `security-test`; AC 40/45 (chưa phủ AC-03, 12, 34, 40 Q-17 / Q-22; AC-11 Q-05); GA-13 / GA-14 chưa duyệt (gửi BA); MF-1 / MF-2 đã đóng |

**Quyết định của Hồng 18/12 — ĐÃ CHỐT** (nguồn: brief OUTLINE-1712 mục "Quyết định của Hồng sau đợt 2 (18/12)"):
- GA-13, GA-14 (Z06) và GA-14 (Z11): **chưa duyệt, gửi BA**; giữ case `Chờ Q-17` / `Chờ Q-20`.
- Chấm **design**: AC chỉ có case `Chờ Q` không tính vào phần thiếu `acCoverage` (TNCH = 94) → đã ghi `wiki/SCORING.md` mục "acCoverage (QA)" (HB-064). Execution / sign-off vẫn đếm nghiêm (TNCH 82).
- Đổi mã case: **chỉ viết case mới** cho seed mới (Z11 FX33–FX41, Z06 T42–T46), nối cuối từng nhóm; **không gộp / sắp lại** case cũ (Z05 SF-6 / SF-9 / N-2, Z11 `[309]` → `[307]` chỉ ghi trong TP) — nên nhóm B cũ đổi số (XTFL +5, TNCH +4; ID-MAP ghi bảng đổi).
- Commit: re-review rút gọn Z05 + Z06 (+ case mới Z11) → **1 commit cả đợt 2** (giữ 6 staged deletion NR-THONG-TIN, không push) → chạy đợt 3.

**Còn chưa chốt (mặc định đang áp) / CẦN Hồng quyết hoặc gửi BA:**
- AC-17 BLHT ghi "Phủ một phần" (mặc định); gửi Q-19 cùng Q-03; `[BLHT_036]` b2 Chờ Q-19.
- TKLK: "không phân biệt dấu" hiểu hai chiều (`[TKLK_007]` b3–5, `[TKLK_008]` b5: `hằng` khớp "Hàng"?) → gửi BA; QR thật hay mock cho 8 case (thiếu → `Blocked (môi trường)`).
- TNCH: "huỷ liên kết = Xoá TK" (Q-36) → gửi BA; Q-22(a); 7 case bỏ trùng; `[TNCH_093]` cần seeder; `[TNCH_129]` có thể sang B.
- XTFL: gửi Q-37 sớm; Q-03 chặn 67 case → sign-off có điều kiện?; Q-19 47 case; xác nhận 4 case bỏ trùng; baseline "giữ hành vi hiện tại".

**Đợt 3 (xong 18/12): 877 case (A 701 / B 176), 5 feature, Chờ 70, review cuối 94.00 `pass` cả 5 (mỗi feature loop 0 → loop 1 re-review rút gọn), chưa commit.** Chi tiết từng bước (part, Q mới, lệch TP, điểm chờ Hồng, ảnh hưởng chéo): `wiki/qa/features/OUTLINE-1712/_notes-dot3-gop.md`; số liệu cuối ở file case / REVIEW / chú thích ³¹–³⁵ của MATRIX; quality-trend đã đủ 10 dòng (loop 0 + loop 1 × 5, reviewer append).

| Feature (mã, Z) | Case (A / B) | Chờ | Review | Q | Hard gate |
|---|---|---|---|---|---|
| CR-KHONG-GIAN-HIEN-THI (KGHT, Z04) | 67 (56 / 11) | 7 (A 5 / B 2) | 91.33 → 94.00 | Q-01…Q-11 | normal, không có |
| NR-NGUOI-GUI-TEN-FILE (NGTF, Z02) | 167 (131 / 36) | 18 (đều A) | 91.33 → 94.00 (nghiêm 88.00; AC-03, 04 chỉ Chờ Q-01) | Q-01…Q-21 | high-risk (Hồng nâng), `cross-service-e2e` XS-1…8 (XS-1 toàn Chờ Q-01) |
| CR-RESPONSIVE-HOI-THOAI (RPHT, Z01) | 213 (183 / 30) | 18 (A 17 / B 1) | 91.33 → 94.00 (nghiêm 88.00; AC-11 chỉ Chờ Q-02) | Q-01…Q-24 | normal, không có |
| CR-DAN-ANH-SOAN-TIN (DAAN, Z03) | 201 (147 / 54) | 11 (đều A) | 94.00 → 94.00 | Q-01…Q-31 | high-risk, `cross-service-e2e` E2E-1…8 |
| CRNR-PHO-NHOM (PHNH, Z07) | 229 (184 / 45) | 16 (A 9 / B 7) | 94.00 → 94.00 | Q-01…Q-37 | high-risk, `security-test` SEC-1…15 (43 case) + `cross-service-e2e` E2E-1…10 (29 case) |

**Đợt 3 — điểm CẦN Hồng quyết (chưa chốt; mặc định đang áp) / gửi BA** (brief chưa có mục "Quyết định sau đợt 3"; chỉ GA đã duyệt 17/12 là ĐÃ CHỐT):
- KGHT: SF-1 8 case "sát mép phải viewport" tuyệt đối vs GA-02 (đã duyệt, đúng chữ) — nới hay giữ; `[KGHT_035]` quan sát hay Chờ Q-10; "desktop" gồm `< 880` không (Q-01).
- NGTF: gửi **Q-01 ưu tiên** (chặn XS-1 + AC-03 / 04); env mobile (G003:385 "Web only"); thêm HIS-9 dựng trước deploy; baseline XTFL trước / sau + thứ tự triển khai NGTF / XTFL / DLGT; GA-03 khẳng định (intake từng ghi ĐO & GHI).
- RPHT: D1…D6 (Q-02 giữ Chờ; zoom 125 / 150 % khẳng định; ẩn danh mới mỗi case ≈ 640 lượt dựng; menu lọc Z05 `< 880` không ai kiểm → báo BA; lăn danh sách khi popup / drawer mở).
- DAAN: GA-09 (đề xuất, chưa duyệt); D2-2 thu hẹp (bỏ vế người nhận app Zalo nhận thông báo nhắc tên); phần writer tự mở rộng (`[DAAN_064]`, N-9 5 case); `[DAAN_090]`, `[DAAN_181]`, SF-2 giữ tách, `[DAAN_140]` giữ A.
- PHNH: GA-12 / GA-13 (đề xuất) chưa duyệt, 0 chỗ làm căn cứ; SF-1 không thêm case vế "tạo ghi chú" (Q-26); `[PHNH_195]`, `[196]` giữ B; `Blocked (Chờ Q-14)` + MIG 1 lần / Round là mặc định (không phải ĐÃ CHỐT).
- Ảnh hưởng chéo cần báo (không sửa case cũ): Z07 → NR-TIM-NHOM-CHUNG tab "Nhóm của tôi" tính cả phó, NR-THONG-TIN ~30 chỗ "trưởng nhóm", G026 / G025 / G033 / G008; Z03 → CR-CUM-ANH CUMA_66–68; Z04 → TNCH_071 / 196, BLHT, G036; Z01 → G036_141…145 / 159; Z02 → [XTFL_048].

**Bước tiếp:** (1) **đợt 3 chưa commit** — 1 commit cả đợt 3, chỉ stage file của 5 feature + dòng OUTLINE-1712 trong MATRIX / HARNESS_BACKLOG / memory (các file wiki dùng chung còn thay đổi chưa commit của feature khác — NR-THONG-TIN, NR-DA-XEM-TIN-GUI, intake CR-*), không push; đợt 1 ed5e8df + đợt 2 916986a cũng chưa push; (2) gửi BA các Q chặn (đợt 3: NGTF Q-01, RPHT Q-02 / Q-04 / Q-05, KGHT Q-01 / Q-02, DAAN Q-01…Q-05, PHNH Q-05 / 06 / 08 / 09 / 11 / 20 / 26; đợt 2: XTFL Q-03 / Q-19 / Q-37, TNCH Q-17 / Q-22 / Q-36, BLHT Q-03 / Q-04 / Q-19, TKLK Q-01 / Q-07 / Q-18); (3) xác nhận MF-1 / MF-2 của DDST (đợt 1) và TKLK có re-review rút gọn không; vá nhỏ XTFL SF-8 + N-13 nếu chưa xong; (4) sign-off cần build + seed + chạy thật + evidence; hard gate: H1, Z05, Z06 `security-test`; Z10, Z03, Z02 `cross-service-e2e`; Z11, Z07 cả hai (Z11 phụ thuộc Q-03).

**Friction đã log ở HARNESS_BACKLOG:** đợt 1 — HB-058 (scratchpad dùng chung, lặp HB-038), HB-059 (writer / wiki-logger không có Bash, lặp HB-046 / HB-053), HB-060 (không re-review sau vá), HB-061 (trend append-only lệch sau vá); đợt 2 — HB-062 (giới hạn 5 giờ ngắt 12 writer song song, lần 4), HB-063 (scratchpad bị dọn → notes + script mất; notes phải ở repo), HB-064 (chưa có quy tắc acCoverage khi AC chỉ có case Chờ Q), HB-065 (nhãn "Hồng quyết" trần bị đọc thành đã chốt), HB-066 (seed TP vênh bảng kỳ vọng khi tên TK nguồn trùng từ khoá), HB-067 (đính chính số liệu sau vá + HB-060 lặp lần 2). Cập nhật 18/12 lượt cuối: HB-064 đã chốt + ghi SCORING (còn đồng bộ `qa-reviewer`), HB-065 brief đã áp nhãn ĐÃ CHỐT / CẦN Hồng quyết, HB-067 BLHT + TNCH + XTFL đã re-review rút gọn (đổi số nhóm B khi thêm case A → planner đổi cả dòng lịch sử cũ). Đợt 3 — HB-068 (giới hạn 5 giờ ngắt 6 agent; resume bằng `SendMessage` tới agent cũ giữ ngữ cảnh), HB-069 (planner `Write` lại cả TP → dùng `Edit` từng đoạn), HB-070 (nhãn ĐÃ CHỐT gán cho mặc định, lặp HB-065), HB-071 (writer sửa review tự mở rộng phạm vi → báo rõ), HB-072 (báo cáo gộp ghi nhầm ID → đối chiếu ID-MAP), HB-073 (số case thực thấp hơn TP ước 20–37%).
