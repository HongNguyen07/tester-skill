# Quality Trend — điểm review theo thời gian (APPEND-ONLY)

> **Metric evolution.** Mỗi lần review (BE/FE/BA) append 1 dòng. KHÔNG hand-edit lịch sử,
> KHÔNG xoá. Trả lời "chất lượng qua từng round/sprint có lên không". Rubric: `wiki/SCORING.md`.
>
> `weakDim` (dimension < 3) lặp lại ≥2 lần → mở `HARNESS_BACKLOG` (checklist-fix/skill-gap).
> Shared cả BA/BE/FE (wiki là repo chung team share).

| Ngày | Story/Artifact | FEAT | Discipline | Reviewer | Total /100 | ①Faith | ②Attr | ⑤Contra | Gate | weakDim | Loop iter |
|---|---|---|---|---|---|---|---|---|---|---|---|
| _(append khi có review đầu tiên)_ | | | | | | | | | | | |
| 2026-09-28 | TP-ZALO-OTP + test-cases/ZALO-OTP.md | ZALO-OTP | QA | qa-reviewer | 94 | 5 | 5 | 5 | pass | [] | 0 |
| 2026-10-02 | test-cases/ZALO-OTP.md + ZALO-OTP-nghiep-vu.md (update theo tailieu/8, design) | ZALO-OTP | QA | qa-reviewer | 77 | 4 | 3 | 4 | loop-back | [] | 0 |
| 2026-10-02 | test-cases/ZALO-OTP.md + ZALO-OTP-nghiep-vu.md (re-review sau fix, design) | ZALO-OTP | QA | qa-reviewer | 85 | 5 | 4 | 5 | pass | [] | 1 |
| 2026-10-07 | TP-CR-001 + test-cases/CR-001.md (111 case, 35 ❓, design; trục BR) | CR-001 | QA | qa-reviewer | 79 | 4 | 5 | 5 | loop-back | [] | 0 |
| 2026-10-08 | TP-CR-004 + test-cases/CR-004.md (76 case, 31 ❓, 11 ⚠, design; trục BR) | CR-004 | QA | qa-reviewer | 79 | 5 | 4 | 5 | loop-back | [] | 0 |
| 2026-10-08 | TP-G032 + test-cases/G032.md (164 case, 91 blocked/❓ trong đó 48 blocked-OQ01, design; trục BR; nguồn G032 (1)) | G032 | QA | qa-reviewer | 73 | 4 | 5 | 5 | loop-back | [acCoverage] | 0 |
| 2026-10-08 | TP-CR-004 + test-cases/CR-004.md (re-review sau fix, 79 case, 31 ❓, design; trục BR) | CR-004 | QA | qa-reviewer | 77 | 4 | 4 | 3 | escalate | [] | 1 |
| 2026-10-30 | TP-CR-LICH-SU-NHOM + test-cases/CR-LICH-SU-NHOM.md (165 case, 36 B, 58 Chờ Q, design; trục BR; nguồn CR (1)) | CR-LICH-SU-NHOM | QA | qa-reviewer | 79 | 5 | 5 | 4 | loop-back | [] | 0 |
| 2026-10-30 | TP-CR-LICH-SU-NHOM + test-cases/CR-LICH-SU-NHOM.md (re-review sau fix, 183 case = A 142/B 41, 63 Chờ Q nhóm A, design; trục BR; nguồn CR (1)) | CR-LICH-SU-NHOM | QA | qa-reviewer | 82 | 5 | 5 | 5 | escalate | [] | 1 |
| 2026-10-31 | TP-NR-SUPPORT-01-S1 + test-cases/NR-SUPPORT-01-S1.md (55 case = A 50/B 5, 2 Chờ Q-12, design; trục BR; nguồn NR v1.0.0, không FEAT) | NR-SUPPORT-01-S1 | QA | qa-reviewer | 86 | 4 | 4 | 4 | loop-back | [] | 0 |
| 2026-10-31 | TP-NR-SUPPORT-01-S4 + test-cases/NR-SUPPORT-01-S4.md (101 case = A 81/B 20, 5 Chờ Q nhóm A, design; trục BR; nguồn NR v1.0.0, không FEAT) | NR-SUPPORT-01-S4 | QA | qa-reviewer | 86 | 4 | 4 | 4 | loop-back | [] | 0 |
| 2026-10-31 | TP-NR-SUPPORT-01-S1 + test-cases/NR-SUPPORT-01-S1.md (re-review sau fix, 55 case = A 50/B 5, 4 Chờ Q nhóm A [Q-12 x2, Q-30 x2], 41 tính phủ, design; trục BR; nguồn NR v1.0.0, không FEAT) | NR-SUPPORT-01-S1 | QA | qa-reviewer | 94 | 5 | 5 | 5 | pass | [] | 1 |
| 2026-10-31 | TP-NR-SUPPORT-01-S2 + test-cases/NR-SUPPORT-01-S2.md (142 case = A 128/B 14, 34 Chờ Q nhóm A trong đó 9 Chờ toàn phần, design; trục BR; nguồn NR v1.0.0, không FEAT) | NR-SUPPORT-01-S2 | QA | qa-reviewer | 86 | 4 | 4 | 4 | loop-back | [] | 0 |
| 2026-10-31 | TP-NR-SUPPORT-01-S4 + test-cases/NR-SUPPORT-01-S4.md (re-review sau fix, 102 case = A 82/B 20, 8 Chờ Q nhóm A, design; trục BR; nguồn NR v1.0.0, không FEAT) | NR-SUPPORT-01-S4 | QA | qa-reviewer | 94 | 5 | 5 | 5 | pass | [] | 1 |
| 2026-10-31 | TP-NR-SUPPORT-01-S2 + test-cases/NR-SUPPORT-01-S2.md (re-review sau fix, 142 case = A 128/B 14, 35 Chờ Q nhóm A trong đó 11 Chờ toàn phần, 117 tính phủ, design; trục BR; nguồn NR v1.0.0, không FEAT) | NR-SUPPORT-01-S2 | QA | qa-reviewer | 94 | 5 | 5 | 5 | pass | [] | 1 |
| 2026-11-02 | TP-G034 + test-cases/G034.md (199 case = A 149/B 50, 28 Chờ Q nhóm A, 121 tính phủ, 37/37 AC + 14/14 BR có case không Chờ, design, high-risk security-test hard gate; trục BR; nguồn G034 v1.2, không FEAT; giả định minh bạch Q-02/Q-04) | G034 | QA | qa-reviewer | 86 | 4 | 4 | 4 | loop-back | [] | 0 |
| 2026-11-02 | TP-G034 + test-cases/G034.md (re-review sau fix, 212 case = A 162/B 50, 30 Chờ Q nhóm A, 132 tính phủ, 37/37 AC + 14/14 BR có case không Chờ, design, high-risk security-test hard gate; trục BR; nguồn G034 v1.2, không FEAT; 1 must-fix còn lại PCHL_211 dữ liệu ▣) | G034 | QA | qa-reviewer | 97 | 5 | 5 | 4 | escalate | [] | 1 |
| 2026-11-02 | TP-CRNR-TRINH-XEM-ANH + test-cases/CRNR-TRINH-XEM-ANH.md (186 case = A 145/B 41, 32 Chờ Q nhóm A, 113 tính phủ, 26/27 AC + 38/39 BR có case không Chờ, design, lane normal flags regression-scope + flaky-risk; trục BR; nguồn CRNR Approved 15/10/2026, không FEAT; 3 must-fix: TXAN_132-133 mức sau Xoay mâu thuẫn CR:107, TXAN_52-58 phân vùng Q-02 không nhất quán với TXAN_20/22, TXAN_119 kỳ vọng vượt spec) | CRNR-TRINH-XEM-ANH | QA | qa-reviewer | 77 | 4 | 4 | 3 | loop-back | [] | 0 |
| 2026-11-03 | TP-CRNR-TRINH-XEM-ANH + test-cases/CRNR-TRINH-XEM-ANH.md (re-review sau fix, 197 case = A 156/B 41, 40 Chờ Q nhóm A, 116 tính phủ, 26/27 AC (đủ 19, một phần 7) + 38/39 BR (đủ 30, một phần 8) có case không Chờ, design, lane normal; trục BR; nguồn CRNR Approved 15/10/2026, không FEAT; 3 must-fix vòng 0 đã đóng, còn 3 nit/should-fix) | CRNR-TRINH-XEM-ANH | QA | qa-reviewer | 88 | 5 | 5 | 5 | pass | [] | 1 |
| 2026-11-04 | TP-G034 + test-cases/G034.md (re-review sau fix MF-5, 212 case = A 162/B 50, 30 Chờ Q nhóm A, 132 tính phủ, 37/37 AC + 14/14 BR có case không Chờ, design, high-risk security-test hard gate; user-approved fix sau escalate; nguồn G034 v1.2, không FEAT) | G034 | QA | qa-reviewer | 100 | 5 | 5 | 5 | pass | [] | 2 |
| 2026-11-04 | TP-NR-DA-XEM-TIN-GUI + test-cases/NR-DA-XEM-TIN-GUI.md (274 case = A 215/B 59, 34 Chờ Q nhóm A, 181 tính phủ = 163 BR/AC + 18 hồi quy X, 29/29 AC + 17/17 BR có case không Chờ, design, high-risk 3 hard gate; trục BR; nguồn NR Draft 30/10/2026 (2), không FEAT; 3 must-fix: DXTG_133 và DXTG_64 kỳ vọng số người xem bị nhiễm do người thao tác phải mở nhóm (BR-07/BR-11), tên gợi nhớ R1 ở W1 có 3 giá trị (GN-R1 / DXTG_21 / DXTG_211 không khôi phục)) | NR-DA-XEM-TIN-GUI | QA | qa-reviewer | 91 | 5 | 5 | 4 | loop-back | [] | 0 |
| 2026-11-04 | TP-NR-DA-XEM-TIN-GUI + test-cases/NR-DA-XEM-TIN-GUI.md (re-review sau fix, 274 case = A 215/B 59, 32 Chờ Q nhóm A, 183 tính phủ = 166 BR/AC + 17 hồi quy X, 29/29 AC + 17/17 BR có case không Chờ, design, high-risk 3 hard gate; trục BR; nguồn NR Draft 30/10/2026 (2), không FEAT; MF-2, MF-3, SF-1…SF-7 vòng 0 đã đóng, plan đồng bộ S6 tính phủ / 13 TK / CR-004; 1 must-fix còn lại: DXTG_133 precondition R2 đã xem M2 nhưng M1 chỉ có R1 — trái BR-07 NRDX:137, kỳ vọng bước 1 và 4 sai số người; should-fix: test case còn ghi "tối thiểu 12 TK" (dòng 377, 526) lệch plan 13) | NR-DA-XEM-TIN-GUI | QA | qa-reviewer | 91 | 5 | 5 | 4 | escalate | [] | 1 |
| 2026-11-04 | TP-NR-DA-XEM-TIN-GUI + test-cases/NR-DA-XEM-TIN-GUI.md (re-review sau fix loop-back 2, 274 case = A 215/B 59, 32 Chờ Q nhóm A, 183 tính phủ = 166 BR/AC + 17 hồi quy X, 29/29 AC + 17/17 BR có case không Chờ, design, high-risk 3 hard gate; trục BR; nguồn NR Draft 30/10/2026 (2), không FEAT; user-approved fix sau escalate; MF-1b DXTG_133 áp BR-07 NRDX:137 cho R2, SF-A 13 TK, SF-B quy ước GA-02, nit R3=BẬT / DXTG_184 / header B đã đóng; còn nit ngoài file: INTAKE:360 ghi 12 TK, plan §3.2 là 13) | NR-DA-XEM-TIN-GUI | QA | qa-reviewer | 94 | 5 | 5 | 5 | pass | [] | 2 |

## Đọc trend (khi cần)

- **Xu hướng total** theo thời gian per discipline → chất lượng lên/xuống.
- **Contra fail lặp lại** → seam BA↔BE↔FE hay đứt (contract drift) → ưu tiên fix.
- **weakDim lặp** → checklist/skill của dimension đó yếu → harness-improvement.
- **Loop iter cao** (builder phải sửa nhiều vòng) → builder/spec chưa tốt.
