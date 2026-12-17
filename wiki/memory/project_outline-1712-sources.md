---
name: OUTLINE-1712 nguồn Outline + trạng thái design (16 tài liệu, 3 đợt; đợt 1 xong)
description: Run /qa-orchestrator 17/12/2026 cho 16 tài liệu Outline (docs.gopany.tech, trang "[HRM]_Công việc" + "Zalo Chat") chưa có case, tải vào tailieu/outline-2026-12-17/; brief wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md; chia 3 đợt (đợt 1 H1 H2 H3 Z08 Z09 Z10 Z13 design xong 17/12 — 558 case, review 88.67–94 pass; đợt 2 Z05 Z11 Z12 Z06, đợt 3 Z07 Z04 Z03 Z02 Z01 chưa chạy); không FEAT, chưa execute, chưa commit
type: project
discipline: QA
created: 2026-12-17
lastVerified: 2026-12-17
---

16 tài liệu Outline (Gopany web: HRM module Dự án / Nhân sự + CRM Zalo Chat) chưa có test case, chạy `/qa-orchestrator` 17/12/2026. **Không FEAT spine, không `.project-config.yml`** (config inline ở brief); automation chưa cấu hình → chỉ design (shift-left), không execute, không sign-off.

**Nguồn:** `tailieu/outline-2026-12-17/` (dòng 1 mỗi file = comment nguồn + updatedAt, nội dung từ dòng 3; ảnh ở `anh/`). Bản Outline 17/12 là bản hiệu lực; bản cũ trong `tailieu/` (dán ảnh "(3)", người gửi & tên file, không gian hiển thị "(1)", responsive "(1) (1)") chỉ để rà chéo. Tài liệu không đánh BR/AC → intake gán mã theo thứ tự xuất hiện (ngoại lệ: DLGT đã có mã CR-01 / UF-01 / BR / AC). Tiền tố trích: `HCB:` `HMT:` `HTK:` `ZDD:` `ZTG:` `ZCV:` `ZDL:` `ZBL:` `ZXT:` `ZLK:` `ZTN:` `ZPN:` `ZKG:` `ZDA:` `ZNG:` `ZRP:`.

**Quyết định của Hồng 17/12:** gate high-risk → shift-left Phase 2–3, case phụ thuộc Q chặn ghi `Chờ Q-nn` + Note "KHÔNG tính phủ"; duyệt hết GA của 16 intake (case dựa GA ghi `GA-nn` ở Trace); chia 3 đợt, dừng báo Hồng giữa đợt; Z02 + Z05 nâng high-risk; H2 thêm a11y (tối đa 2 case B). Hard gate: H1 `security-test`; Z10 `cross-service-e2e`; Z11 `security-test` + `cross-service-e2e`; Z06 `security-test`; Z07 `security-test` + `cross-service-e2e`; Z03 / Z02 `cross-service-e2e`; Z05 `security-test`. Không sửa case của feature cũ bị ảnh hưởng (CR-004, CR-LICH-SU-NHOM, G026, G033, G036, NR-THONG-TIN-TK-NHOM-CHUNG…) — chỉ ghi "Ảnh hưởng chéo".

**Đợt 1 (xong 17/12): 558 case, 7 feature, review 88.67–94 đều `pass`, chưa commit:**

| Feature (mã) | Case (A / B) | Review | Ghi chú |
|---|---|---|---|
| HRM-CHUYEN-BUOC-DROPDOWN (CBDD) | 91 (76 / 15) | 91.33 | high-risk, `security-test`; 19 case Chờ; Q-01…Q-21; Q-07 seed chặn khi chạy |
| HRM-MO-TAC-VU-3-DANG (MTVD) | 51 (42 / 9) | 88.67 | normal + a11y; `[MTVD_041]` bỏ trống; Q-02, Q-04 chặn cục bộ; Q-01…Q-11 |
| HRM-TIM-KIEM-NHAN-SU (TKNS) | 130 (109 / 21) | 91.33 | normal; 23 A + 16 B Chờ; seed SD-ĐX chờ duyệt; Q-01…Q-21 |
| CRNR-DINH-DANG-SOAN-TIN (DDST) | 120 (89 / 31) | 91.33 | normal; 0 A Chờ; Q-01 có thể nâng `cross-service-e2e`; review còn 2 must-fix (MF-1 GA ↔ Trace, MF-2 `[DDST_112]`) chưa xác nhận đã vá |
| CR-TIN-GHIM-LIEN-KET (TGLK) | 69 (46 / 23) | 91.33 | normal; 0 A Chờ; Q-01…Q-12 |
| NR-CHUC-VU-PHAN-QUYEN (CVPQ) | 52 (36 / 16) | 94 | high-risk, `cross-service-e2e` ([CVPQ_024]); 7 Chờ; Q-01…Q-15 |
| CR-DUNG-LUONG-GUI-TEP (DLGT) | 45 (39 / 6) | 91 | normal; 6 A Chờ (Q-02 / Q-03); Q-05 (backend / Zalo đã nâng ngưỡng) quyết định chạy gửi thật được không; Q-01…Q-05 |

Điểm review chấm trên bản **trước vá**; số case trong review lệch file case cuối ở CBDD (88 → 91), TKNS (127 → 130), TGLK (68 → 69), MTVD (A 43 / B 8 → A 42 / B 9), DLGT (A 36 / B 9 → A 39 / B 6) — không re-review sau vá (HB-060, HB-061). Số liệu matrix đếm lại bằng Grep (wiki-logger không có Bash): 558 dòng ID khớp orchestrator.

**Bước tiếp:** (1) Hồng quyết đợt 2 (Z05, Z11, Z12, Z06 — Z05 `security-test`, Z11 `security-test` + `cross-service-e2e`, Z06 `security-test`; rà chéo G020, CRNR-TRINH-XEM-ANH, CR-CUM-ANH, NR-THONG-TIN-TK-NHOM-CHUNG) rồi đợt 3 (Z07, Z04, Z03, Z02, Z01); (2) gửi BA các Q chặn của đợt 1; (3) xác nhận MF-1 / MF-2 của DDST và vá sau review của các feature khác; (4) commit đợt 1 (chỉ stage file của OUTLINE-1712 + dòng của nó trong MATRIX / quality-trend / HARNESS_BACKLOG / memory — các file wiki dùng chung đang có thay đổi chưa commit của run trước); (5) sign-off cần build + seed + chạy thật + evidence.

**Friction đã log ở HARNESS_BACKLOG:** HB-058 (scratchpad dùng chung, lặp HB-038), HB-059 (writer / wiki-logger không có Bash, lặp HB-046 / HB-053), HB-060 (không re-review sau vá), HB-061 (trend append-only lệch sau vá).
