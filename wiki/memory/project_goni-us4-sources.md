---
name: GONI-US4 nguồn US4 + trạng thái design
description: US4 Goni DRAFT 16/11 (Đặt lịch cho Goni, mobile) + US7/US8 EPIC-SĐT + US3; mã GNDL, 486 case (A 345/B 141, 29 Chờ toàn phần, 25 một phần), 61 Q, Q-18 chặn thực thi (171 case), GA-01…32 duyệt 17/11, 3 hard gate, review 89 → 94, chưa commit, không FEAT
type: project
discipline: QA
created: 2026-11-18
lastVerified: 2026-11-18
---

GONI-US4 "[GONI] US4 - Đặt lịch cho Goni" (id `GONI-US4`, mã case `GNDL`, ID dạng `[GNDL_nnn]`). App mobile Gopany, Android + iOS; mỗi case chạy cả hai nền tảng. Không có FEAT spine, không `.project-config.yml`; chạy qua `/qa-orchestrator`. Phạm vi: đặt lịch bằng lời (G1 / G2), chip lịch + bảng Sửa lịch (G3), kiểu lặp (G7), menu "…" (G8 / G9), trang Lịch đã đặt (G4 / G10), kết quả theo lịch + push + deep link, ngoại lệ G11–G13.

**Nguồn:** `tailieu/[GONI] US4 - Đặt lịch cho Goni.md` — **DRAFT – chờ review 16/11/2026**, đọc 17/11; 18 BR (`US4:66-83`), 50 AC (`US4:92-148`), OQ1–OQ8 (`US4:163-170`) chưa có kết quả, cột "Mã lỗi BE" trống. Phụ thuộc: US7 / US8 EPIC-SĐT final 19/10, GONI US3 (DRAFT 16/11). **Chưa có tài liệu:** Goni US1 (thẻ lựa chọn giờ), Figma G1–G13, bảng "Lịch mới", màn "Tuỳ chỉnh…" + hộp thoại "Bỏ thay đổi?" (OQ8), 4 mẫu gợi ý (OQ7) → không bịa.

**Quyết định của Hồng (2026-11-17):** lane **high-risk**, shift-left Phase 2–3; Q chặn rộng Q-01…Q-07 xử lý bằng GA (case tính phủ, điều kiện ở Note); Q-18 chặn **thực thi**, không chặn thiết kế. **Giữ 3 hard gate** `data-integrity` · `security-test` · `cross-service-e2e` (sign-off cần qua cả 3). Duyệt GA-01…GA-32 (GA-19…GA-32 ở bước gộp). GA-07: push chỉ gửi khi công tắc lịch AND công tắc toàn cục US3 AND quyền OS bật. GA-05: thẻ G11 đúng chữ AC48, chỉ 2 nút (mâu thuẫn US7 AC7 gửi BA). Hồi quy R1 / R2 / R3 / R5 ở nhóm A, blocking.

**Trạng thái 2026-11-18** (design-only, chưa execute): **486 case GNDL_001–486 = A 345 / B 141**; **29 case A `Chờ` toàn phần**, **25 case A `Chờ Q-nn` một phần**; **AC 50/50, BR 18/18 có case** (đủ 16, một phần BR7 / BR14). **61 câu hỏi Q-01…Q-61** (INTAKE §8), không Q chặn toàn cục; **chặn thực thi:** Q-18 (môi trường rút ngắn chu kỳ, seed, reset, kích push / chạy, xem dữ liệu BE — 171 case nhắc: A 114 / B 57 → `Blocked (Chờ Q-18)`), Q-15, Q-16, Q-17. **Review:** loop 0 = **89/100 pass** (1 must-fix medium + 8 should-fix), loop 1 = **94/100 pass** (0 must-fix). Reviewer đã append 2 dòng quality-trend (không append thêm). **Chưa commit, chưa push. Không FEAT** → không tick §4.4 / §5, không sign-off (`signedOff=false`). Artifact: `wiki/qa/intake/INTAKE-GONI-US4.md`, `wiki/qa/test-plans/TP-GONI-US4.md` (Ready), `wiki/qa/test-cases/GONI-US4.md`, `wiki/qa/reviews/REVIEW-GONI-US4.md`; hàng matrix chú thích ¹⁴. Gộp từ 8 part ở `wiki/qa/test-cases/_parts-GONI-US4/` (`BRIEF.md`, `ID-MAP.md`).

**Why:** run high-risk shift-left 8 writer part (~600 KB) với spec DRAFT có OQ chưa trả lời; lộ friction cho harness (HB-042 gộp part cần Bash; HB-043 agent intake không có Edit — lặp HB-031 / HB-040; HB-044 ID-MAP làm intake lệch ID, lặp HB-041; HB-045 agent plugin chạy được, đối chiếu HB-024).
**How to apply:** BA trả lời Q-01…Q-07 khác GA → rà nhóm case ở bảng GA trong file case, tính lại Thống kê + ma trận + hàng matrix ¹⁴. Q-41 / Q-51 chốt → BR7 / BR14 thành "đủ". Có Figma / tài liệu US1 → bổ sung assert cho case Q-19 / Q-20 / Q-27 / Q-30. Mọi trích `[GNDL_n]` ngoài file case dùng ID chính thức (xem `ID-MAP.md`). Sign-off cần qua đủ 3 hard gate, Q-18 có công cụ Dev (thiếu → 171 case `Blocked`), 29 case `Chờ` toàn phần đóng hoặc Hồng chốt "oos", chạy thật có evidence. Danh sách cấm đọc của run và việc không nạp `qa-testcase-mobile` vẫn áp (HB-034).
