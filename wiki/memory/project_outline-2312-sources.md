---
name: OUTLINE-2312 nguồn Outline 23/12 + trạng thái design (BNDG — Bot noti khách thay đổi gói, Mattermost)
description: Run /qa-orchestrator 23/12/2026 nối tiếp OUTLINE-1712 / 2112 — Hồng quét TOÀN collection Outline "Gopany Space Home" (1368 trang), chọn 1 tài liệu "[NR] Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost" (v1.4 Approved, id bf942b38), tải vào tailieu/outline-2026-12-23/; brief wiki/qa/features/OUTLINE-2312/_brief-orchestrator.md; design xong 23/12 — BNDG 143 case (A 123 / B 20), Chờ 10, review 94.00 pass (loop 0 + loop 1), 122/143 case cần hook Dev; chưa commit, không FEAT, chưa execute
type: project
discipline: QA
created: 2026-12-23
lastVerified: 2026-12-23
---

Run `/qa-orchestrator` 23/12/2026 (nối tiếp OUTLINE-1712 / OUTLINE-2112 — áp nguyên §3, §4, §5, §6, §8 brief OUTLINE-1712, trừ dòng "Nền tảng" §1). **Không FEAT spine, không `.project-config.yml`**; automation chưa cấu hình → chỉ design (shift-left), không execute, không sign-off.

**Nguồn:** Hồng quét **toàn collection** "Gopany Space Home" ngày 23/12 (1368 trang — khác 2 run trước chỉ quét 2 trang cha, HB-079) rồi chọn **1 tài liệu**: "[NR] Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost" — Outline id `bf942b38-2249-494d-bc89-8e3572546475`, 2. Product Management › 2.2. PRDs › CMS Document, **Status Approved, v1.4 (22/12)**, updatedAt 2026-12-23T07:18, BA Đỗ Văn An, 678 dòng, không ảnh. Tải vào `tailieu/outline-2026-12-23/` (dòng 1 = comment nguồn + updatedAt, dòng 2 trống, nội dung từ dòng 3). Tiền tố trích: **`BND:<dòng>`**. Tài liệu tham chiếu **chỉ đọc, không viết case**: "[NR] Bot noti - Thông báo khách hàng mới đăng ký tài khoản Gopany về Mattermost" (285 dòng, tiền tố **`BNDK:`**) — dùng rà quy tắc che SĐT / email (BR-07) và tách channel (BR-10); Hồng chưa chọn chạy tài liệu này (còn là tài liệu chưa có case). Change Log gạch ngang (v1.3) = bản cũ, không viết case.

**Mã:** feature id `NR-BOT-NOTI-DOI-GOI`, mã case **BNDG** `[BNDG_nnn]`. Tài liệu: FR-01…12, BR-01…15, **AC-01…39 (không có AC-24 — bỏ ở v1.4, không tạo case / không gán lại số)**, NT-01…06, Mẫu 1…20, NFR-01…06 + PRE-01…03 + DoD (intake gán mã). Tính năng phía hệ thống (backend + Job Hết hạn 08:00 VN) gửi tin vào channel Mattermost Private "Thông báo - Khách thay đổi gói", 4 môi trường (Dev / Staging / PreProduction / Production); kiểm black-box: mua gói trên web Gopany → quan sát tin trong channel; không có UI mới.

**Quyết định của Hồng — ĐÃ CHỐT (brief OUTLINE-2312 §6):**
1. Sau Phase 1 (23/12): shift-left → Phase 2–3 ngay; lane **high-risk**, hard gate **`cross-service-e2e` + `security-test`** (che SĐT / email, channel Private, log không PII); `data-integrity`, `multi-tenant-isolation` chỉ flag; **bỏ a11y**; case phụ thuộc Q chặn cục bộ (Q-02, Q-04, Q-15, Q-19) → `Chờ Q-nn` + "KHÔNG tính phủ"; gửi BA Q-02, Q-04, Q-15, Q-19 + Q-11, Q-18, Q-20.
2. Duyệt hết GA-01…GA-14 (case dựa GA ghi `GA-nn` ở Trace); GA-12 đã duyệt → case AC-15 chính `[BNDG_053]` dùng GA-12, không Chờ.
3. Môi trường: mọi case chạy **Staging** (sandbox thanh toán); AC-35 mỗi môi trường 1 case ([BNDG_098]–[101], [119]); thiếu hook E-01…E-17 → `Blocked (môi trường)` (không phải Chờ Q).
4. Seed riêng cho BNDG (không dùng chung ADM-003 / 004); kỳ ưu đãi dùng một lần → mỗi case kỳ ưu đãi một Company mới.
5. Sau review loop 0: **"Sửa hết, chưa commit"** — M-1 phương án (a) ([BNDG_048] Expected bước 2, không thêm case [144]; BR-14 vế "chưa về Miễn phí" vẫn phủ một phần); M-2 khuôn **[ĐỐI-CHỨNG-GD]**; m-1…m-10.

**Kết quả design (số lấy từ file case / REVIEW):** 143 case = **A 123 / B 20** (4 part P1 42 / P2 36 / P3 28 / P4 37), **Chờ 10** (Q-02 ×3 [036]–[038], Q-04 ×4 [060]–[063], Q-15 ×1 [054], Q-19 ×2 [011][012]), **AC 38/38**, mã 98 phủ + 3 một phần / 103 (BR-11, NFR-05 chỉ gián tiếp B [135][136]); **Q-01…Q-27** (4 chặn cục bộ); **review loop 0 94.00 pass → loop 1 94.00 pass** (0 block, 0 lỗi mới; độ nhạy AC-15 phủ mỏng → 88.00). **133/143 case có hook E-xx, 122/143 (85%) cần hook / quyền Dev ngoài sandbox** (E-01 đổi ngày hết hạn 68, E-02 chạy Job 32, E-14 Doanh nghiệp 25, E-17 18) → điều kiện sign-off; Dev chưa cấp E-01 / E-02 / E-06 thì P1 / P2 gần như toàn `Blocked (môi trường)`.

**Còn chờ (không chặn):** BA trả Q-02 (nếu khác chữ BR-01 #5 / #6 thì sửa [037][038]), Q-04, Q-15, Q-19, Q-11 (tên gói Cá nhân / Đội nhóm / Doanh nghiệp vs Cơ bản / Mở rộng / Tùy chỉnh), Q-18 (mã ưu đãi tặng gói không có spec), Q-20 (Mua thêm tính lại vs `ADM004:319`); Dev xác nhận hook E-01…E-17.

**Ảnh hưởng chéo (báo, không sửa case khác):** `APP002:332`, `:335` + `ADM-003.md` (tên gói "Cơ bản"); `APP002:175` (6 + 1 tháng vs Mẫu 14, Q-19); `ADM004:319` + `ADM-004.md:129`, `:597` (Mua thêm, Q-20); `ADM002:39`, `:376` (danh sách kỳ).

**Trạng thái:** design xong 23/12, **chưa commit** (Phase 10 qa-git-committer), không push, Outline **chưa đăng** trang test case. File: `wiki/qa/intake/INTAKE-NR-BOT-NOTI-DOI-GOI.md`, `wiki/qa/test-plans/TP-NR-BOT-NOTI-DOI-GOI.md`, `wiki/qa/test-cases/NR-BOT-NOTI-DOI-GOI.md` (+ `_parts-NR-BOT-NOTI-DOI-GOI/ID-MAP.md`), `wiki/qa/reviews/REVIEW-NR-BOT-NOTI-DOI-GOI.md`; MATRIX hàng + chú thích ³⁸ + đoạn "Cập nhật 2026-12-23"; HB-079…081; quality-trend đã đủ 2 dòng (loop 0, loop 1; reviewer append). Sign-off sau này cần build + sandbox E-06 + hook Dev E-01…E-17 + quyền log (E-05) + seed TP §3 + chạy thật có evidence; hard gate `cross-service-e2e` + `security-test`.
