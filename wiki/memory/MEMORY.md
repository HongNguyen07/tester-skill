# Project Memory Index

> Index file. Mỗi entry 1 dòng. Memory content nằm trong file riêng cùng folder.
> Xem [README.md](README.md) để biết format + workflow.

## Feedback (rules từ user)

_(chưa có)_

## Project (facts về initiative, deadline, stakeholder)

- [ZALO-OTP nguồn spec](project_zalo-otp-sources.md) — tailieu/7 (send) + tailieu/8 (verify) là spec theo endpoint, test trên api-dev (discipline=QA)
- [CR-LICH-SU-NHOM nguồn + trạng thái design](project_cr-lich-su-nhom-sources.md) — phiếu CR (1) + G026/G014/G033/G011/G017/G024, mã CRLS, 183 case, 8 Q chặn, giả định Q-02 (discipline=QA)
- [NR-SUPPORT-01 nguồn + trạng thái design](project_nr-support-01-sources.md) — tailieu/12, 8 slice INIT-001 (S1→S2→S4→S3→S5→S7→S6→S8), mã SUP<n>, S1/S2/S4 design xong 31/10 (299 case, review 94), 37 Q, quy ước Q-S<n>-nn (discipline=QA)
- [CRNR-TRINH-XEM-ANH nguồn + trạng thái design](project_crnr-trinh-xem-anh-sources.md) — CRNR Approved 15/10 + spec cha CR-ANH-VIEWER/ESC/thu hồi, mã TXAN, 197 case (A 156/B 41, 40 Chờ), 3 Q chặn (Q-01/02/03), review 88, chờ Dev `data-zoom` (discipline=QA)
- [G034 nguồn + trạng thái design](project_g034-sources.md) — G034 v1.2 + CR-005 (2), mã PCHL, 212 case (A 162/B 50, 30 Chờ), Q-03/06/16 chặn, giả định Q-02/Q-04, review 100, INTAKE/TP-CR-005 chưa rà (discipline=QA)
- [NR-DA-XEM-TIN-GUI nguồn + trạng thái design](project_nr-da-xem-tin-gui-sources.md) — NR "(2)" Draft 30/10 + G003/G036/G032 (1)/CRLS/CRTH, mã DXTG, 274 case (A 215/B 59, 32 Chờ), Q-06/17/24 chặn, giả định GA-01…GA-07, review 94, X = hồi quy / XP = exploratory, không FEAT, chạy qua /qa-orchestrator (discipline=QA)
- [EPIC-SDT-US12 nguồn + trạng thái design](project_epic-sdt-us12-sources.md) — US12 Outline 24/10 (id 25dfba8b…) + EPIC-SĐT final 19/10 (US5/US9/US3/US4), mã TMKG, 132 case (A 94/B 38, 8 Chờ), Q-13/Q-17 chặn thực thi, GA-01…GA-09 (GA-05 = US5 AC18a gỡ, điều kiện tiên quyết), review 94, 1 writer, không FEAT (discipline=QA)
- [CR-THONG-BAO-CHAT nguồn tài liệu Dev + trạng thái design](project_cr-thong-bao-chat-sources.md) — `tailieu/chat-notification-telegram-doc.md` (tài liệu Dev, không BR/AC; trục R-01…R-15 tự dựng), mã TBCH, 167 case (A 60/B 107, 15 Chờ), phủ R 7/8/0, Q-01 chặn toàn cục + Q-02/19/24/28/33 chặn thực thi, GA-01…GA-11, 2 hard gate (`cross-service-e2e` chờ Hồng), review 94, `[SUP1_45]` có thể xanh giả, chưa commit, không FEAT (discipline=QA)
- [NR-DOI-TEN-NHANH nguồn NR + trạng thái design](project_nr-doi-ten-nhanh-sources.md) — NR Approved 15/10 + G032 (1)/G011/G008/G026/G036/G003/G029, mã DTNH, 231 case (A 192/B 39, 39 Chờ, 17 Blocked Q-21), Q-09 chặn nhóm + Q-21/Q-22 chặn thực thi, GA-01…09 duyệt 16/11, review 89 → 95, NR-02 có thể ẩn avatar người xem DXTG (Q-31), chưa commit, không FEAT (discipline=QA)
- [GONI-US3 nguồn US3 + trạng thái design](project_goni-us3-sources.md) — US3 Goni DRAFT 16/11 (Lịch sử trò chuyện + Cài đặt Goni, mobile) + US7/US8 EPIC-SĐT, mã GNLS, 367 case (A 233/B 134, 10 Chờ toàn phần, 31 một phần), AC 44/44, Q-25/26/27 chặn thực thi + Q-46 chặn nhóm đồng bộ, GA-01…GA-22 duyệt 17/11, 2 hard gate (`data-integrity` + `security-test`), review 89 → 91, chưa commit, không FEAT (discipline=QA)
- [GONI-US4 nguồn US4 + trạng thái design](project_goni-us4-sources.md) — US4 Goni DRAFT 16/11 (Đặt lịch cho Goni, mobile) + US7/US8 EPIC-SĐT + US3, mã GNDL, 486 case (A 345/B 141, 29 Chờ toàn phần, 25 một phần), AC 50/50, BR 18/18 (BR7, BR14 một phần), 61 Q, Q-18 chặn thực thi (171 case), GA-01…GA-32 duyệt 17/11, 3 hard gate (`data-integrity` + `security-test` + `cross-service-e2e`), review 89 → 94, chưa commit, không FEAT (discipline=QA)
- [NR-THONG-TIN-TK-NHOM-CHUNG nguồn NR + trạng thái design đợt 1 + 2 + 3 (xong)](project_nr-thong-tin-tk-nhom-chung-sources.md) — NR Approved 09/11 (lưu 16/11, `NRTT:`) + G0xx rà chéo (G032 bản "Đổi tên gợi nhớ (1)"), 6 phần / 3 đợt, mã TTN1…TTN6 `[TTN<n>_<NN>]`; design toàn feature xong 08/12: 579 case (A 480/B 99, 64 Chờ: Q-02 ×20, Q-03 ×9, Q-04 ×8, Q-05 ×7, Q-06 ×20), review 91 / 91 / 91 pass, AC 90/90 (nghiêm 82/90), BR 52/52; Hồng 02/12: SF-1 (b), Q-32…Q-39 không trọng yếu; Hồng 08/12: Q-40, Q-43 không trọng yếu, Q-41, Q-42 bắt buộc trả lời trước sign-off (Q-01…Q-43); bước tiếp gửi BA Q chưa chốt + chờ build; GA-05/06/07 duyệt, 4 hard gate, đợt 3 chưa commit, không FEAT (discipline=QA)
- [ADM Gopany Admin nguồn spec + trạng thái design (ADM-002…ADM-005)](project_adm-gopany-admin-sources.md) — 4 đặc tả `tailieu/Gopany-App/…/dac-ta/ADM/` 12/12 (đọc qua symlink ASCII `wiki/qa/features/ADM/_src/`, tên NFD), mã KYTT / DGGD / CDGG / CHTV, tiền tố `A002:` / `A003:` / `A004:` / `A005:`; design xong cả 4: đợt 1 ADM-002 429 case (A 322/B 107) review 91, ADM-003 358 case (A 261/B 97) review 91 (commit feb457c / cde3d84, chưa push); đợt 2 ADM-004 358 case (A 270/B 88, 4 hard gate, 170 A Blocked chờ CT-*) review 91, ADM-005 272 case (A 187/B 85, AC 22 đầy đủ + 9 có điều kiện) review 89 → 94 (chưa commit); GA mới chưa duyệt (ADM-002 GA-14…29, ADM-003 GA-16, ADM-004 GA-17…29, ADM-005 GA-14/15/16), Q-05 / Q-08 chặn thực thi ADM-003, ADM-006 chặn thực thi ADM-004/005; không FEAT, chưa execute (discipline=QA)
- [OUTLINE-1712 nguồn Outline + trạng thái design (16 tài liệu, 3 đợt)](project_outline-1712-sources.md) — Outline `docs.gopany.tech` tải 17/12 vào `tailieu/outline-2026-12-17/`, brief `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`; đợt 1 xong 17/12: 7 feature CBDD / MTVD / TKNS / DDST / TGLK / CVPQ / DLGT, 558 case (A 437 / B 121), review 88.67–94 pass (chấm trên bản trước vá), hard gate CBDD `security-test` + CVPQ `cross-service-e2e`, GA duyệt hết 17/12, Q mở chờ BA; đã commit ed5e8df; đợt 2 xong 18/12: 4 feature BLHT / XTFL / TKLK / TNCH, 802 case (A 657 / B 145) sau quyết định Hồng 18/12 (XTFL +6, TNCH +5 case mới, nhóm B cũ đổi số), review 94 pass cả 4 (XTFL loop 2; TNCH Hồng nhận 94, đếm nghiêm 82 — quy tắc đã ghi SCORING, HB-064), hard gate `security-test` (BLHT, XTFL, TNCH) + `cross-service-e2e` (XTFL, Q-03 chặn 67 case), đã commit 916986a; đợt 3 xong 18/12 (chưa commit): 5 feature KGHT / NGTF / RPHT / DAAN / PHNH, 877 case (A 701 / B 176), Chờ 70, review 94.00 pass cả 5, hard gate NGTF + DAAN `cross-service-e2e`, PHNH `security-test` + `cross-service-e2e`, điểm chờ Hồng ở `_notes-dot3-gop.md`, HB-068…073; không FEAT (discipline=QA)

## Reference (pointer external systems)

_(chưa có)_

## User (per-team-member, hiếm khi dùng)

_(chưa có)_
