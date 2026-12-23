# Ghi chú điều phối run OUTLINE-2312 (chỉ orchestrator ghi)

## Phase 0 (23/12)
- Quét toàn collection "Gopany Space Home" (1368 trang). Hồng chọn chạy 1 tài liệu: "[NR] Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost" (id bf942b38-2249-494d-bc89-8e3572546475, v1.4, Approved, updatedAt 2026-12-23T07:18).
- Tải vào tailieu/outline-2026-12-23/ (678 dòng, không có ảnh) + tài liệu tham chiếu "Bot noti - khách mới đăng ký" (285 dòng, chỉ đọc).
- Feature NR-BOT-NOTI-DOI-GOI, mã BNDG, tiền tố BND: / BNDK:.

## Phase 1
- Đã giao qa-intake-classifier (23/12).
- Intake xong (INTAKE-NR-BOT-NOTI-DOI-GOI.md): lane high-risk (6 flag); hard gate chắc cross-service-e2e, đề xuất security-test; data-integrity + multi-tenant chỉ flag; đề xuất bỏ a11y.
- Mã: 12 FR, 15 BR, 38 AC (không AC-24), 6 NT, 20 Mẫu, NFR-01…06 (BND:109-114) + PRE-01…03, DoD-01…06.
- Ước ~170 case (158–181), 4 part: P1 loại tin giao dịch, P2 Hết hạn + không gửi, P3 nội dung + che liên hệ, P4 channel/môi trường/Company/lỗi/NFR/regression. Chờ ~10–12, Blocked môi trường ~50–70.
- Q-01…Q-21; chặn cục bộ Q-02 (nội bộ đặt DN còn hạn mua lớn hơn), Q-04 (Nguồn gói khi nội bộ gia hạn hộ/đổi/tặng), Q-15 (ngày tính năng chạy), Q-19 (6+1 tháng số tiền Mẫu 14 vs APP002:175). Gửi BA thêm Q-11 (tên gói Cá nhân/Đội nhóm/DN vs Cơ bản/Mở rộng/Tùy chỉnh), Q-18 (mã ưu đãi tặng gói không có spec), Q-20 (Mua thêm kỳ tính lại vs ADM004:319).
- GA-01…GA-14 đề xuất. M-01…M-20 mâu thuẫn nội bộ. E-01…E-14 điều kiện Dev/môi trường.
- Ảnh hưởng chéo: APP002:332,:335 + ADM-003.md (tên gói "Cơ bản"); APP002:175 (6+1); ADM004:319 + ADM-004.md:129,:597 (Mua thêm); ADM002:39,:376.

## Quyết định Hồng 23/12 sau Phase 1 → brief §6 (shift-left, hard gate cross-service-e2e + security-test, bỏ a11y, duyệt GA-01…14, Staging + AC-35 mỗi môi trường 1 case, seed riêng).

## Phase 2
- Đã giao qa-test-planner (23/12).
- TP xong: 170 case (A 142 / B 28), Chờ 10 (Q-02×3, Q-19×2, Q-04×4, Q-15×1), phụ thuộc hook ~88; part P1 001–060 (52), P2 101–160 (44), P3 201–260 (38), P4 301–360 (36). E-15…E-17 thêm. Seed U-01…U-37, MM-01…04, C-01…C-128 (BNDG_nn_…), SEED-LOG §3.7, cách tính Expected §3.8. Q-15↔GA-12: AC-15 chính C-39 theo GA-12, chỉ C-40 Chờ Q-15. Mặc định đang áp: AC-35 Production Blocked nếu không có; U-02 +84 / U-11 email 1 ký tự nhờ Dev seed; ≥30 Company/1 chủ cần Dev xác nhận; E-02 mốc ngày tính năng chạy; tách lịch với ADM-003/004.

## Phase 3
- Giao 4 writer P1–P4 song song (23/12).
- P3 xong: 28 case [BNDG_201]–[228] (A 24 / B 4), Chờ 0; hook 22 (E-01 13, E-17 11, E-11 7, E-14 7, E-02 5, E-15 2, E-16 1). Q-P3-01 (ngày 29–31). Lệch TP: 28 vs 38 (không độn); thêm Company bản sao _b (C-63_b, C-64_b, C-71_b, C-74_b, C-75_b, C-76_b, C-70_b, C-16_b — C-16_b có thể trùng P1 → _c); Q-13 thêm [227]; [205] Gia hạn còn hạn không Gói trước ở A; U-11 không đăng ký được → Actual/NA. BR-04 phần (nội bộ đặt)/Nguồn gói phủ ở P1/P2.
- P2 xong: 36 case [BNDG_101]–[136] (A 33 / B 3), Chờ 5 (Q-04 [120]–[123] chỉ dòng Kỳ/Nguồn gói; Q-15 [114]); AC-15 theo GA-12 [113]; 36/36 cần hook. Q-P2-01 (mở workspace trước Job) [134], Q-P2-02 (QR hết hạn + nội bộ kích hoạt: FR-07 hay FR-08) [135]. Lệch TP: 36 vs 44; Company _b/_c: C-38_b, C-41_b, C-42_b, C-53_b, C-55_b, C-55_c; đề xuất Company đệm BNDG_DEM_U06/_U08/_U03 + quy ước [ĐỆM][KHÔNG-MỞ]; U-03, U-09 thành viên C-33; C-37 dựng khác TP; teardown chừa C-31, C-47, C-48, C-51 tới sau S6.
- P4 xong: 37 case [BNDG_301]–[337] (A 26 / B 11), Chờ 0; B 5 case ĐO & GHI (Q-16, Q-17, Q-10). BR-11, NFR-05 chỉ gián tiếp ([330], [329]) — ngoài black-box. AC-35 301–304. Q-P4-01 (Company mặc định AC-37), Q-P4-02 (log Hết hạn ghi ID tài khoản nào). Lệch TP: A 26/B 11 vs 23/13; C-88…C-92 hai tên trong TP §3.6 → planner sửa; C-125 thêm U-01/U-03/U-06; Company _b/_c; case B tham chiếu ID A cần đổi theo ID-MAP; [307][325][326] quét cuối Round.
- P1 xong: 42 case [BNDG_001]–[042] (A 40 / B 2: Q-07, Q-08), Chờ 5 (Q-02 [036]–[038]; Q-19 [011][012]); 54/54 mã P1 có case A. Hook: E-01 24, E-14 13, E-07 10, E-15 8, E-16 3, E-08 2. Q-P1-01 (gói tặng còn hạn mua trả phí) [008]. Vế BR-14 "hết hạn chưa về Miễn phí" chỉ có ở P2 C-41 (AC-16) → kiểm Expected có "⏳ Gói trước". Lệch TP: 42 vs 52; C-24/C-25 lên A [020][022]; seed mới C-03_b, C-17_b, C-21_b, C-24_b + 7 _b cùng trạng thái; thêm [023] BR-13 6+1 so như 6 tháng.
- Tổng 4 part: 143 case (A 123 / B 20), Chờ 10. Q mới: Q-P1-01, Q-P2-01/02, Q-P3-01, Q-P4-01/02.

## Gộp
- Giao merge (writer) 23/12.
- Gộp xong NR-BOT-NOTI-DOI-GOI.md: 143 (A 123 [001]–[123] / B 20 [124]–[143]); Chờ 10: Q-02 [036]–[038], Q-04 [060]–[063], Q-15 [054], Q-19 [011][012]. Q-22…Q-27 chính thức. C-16_b của P3 → C-16_c. Hook 133/143 (122 ngoài sandbox). BR-11, NFR-05 gián tiếp B [136][135]; phủ một phần BR-14, NFR-02, NFR-04.
- C-41 = [048]: có dòng Gói trước, nhưng bước 2 mở workspace → về Miễn phí → không chứng minh "chưa về Miễn phí" (BR-14 phủ một phần). Đề xuất (a) Expected bước 2 ghi gói hiển thị, (b) thêm case A FR-08 không ai mở workspace.
- Cảnh báo: [133][134][135] Expected đánh dải "1–3." → giao writer sửa theo bước.
- Giao planner đồng bộ TP (§3.6 seed _b/_c ~30, đệm, thành viên C-33/C-125, C-37, C-88…92 một tên; §3.3 teardown + [ĐỆM]; §3.2 E-16 = 4 link; §5.5/§7 lệch + 143 vs 170).
- [133][134][135] Expected đã sửa theo bước (check 0 lỗi).
- TP đồng bộ xong: §3.6 35 Company _b/_c (C-16_c), đệm, C-33/C-125 thành viên, C-37, C-88…92 một tên; §3.3 [ĐỆM] + teardown; §3.2 E-16=4, bảng E-xx (133/143, 122 ngoài sandbox); §5/§7 ID gộp, §7.1 143 vs 170; INTAKE Q-22…27 (27 Q: 4 chặn). Còn lệch: BR-14 vế chưa về Miễn phí phủ một phần ([048]); C-94_c, C-98_c khai chưa dùng; §4.2/§5.3 chưa ID gộp.

## Phase 8
- Giao qa-reviewer 23/12.
- Review loop 0: PASS 94.00 (headline = nghiêm; độ nhạy AC-15 mỏng → 88). 0 block. Major M-1 BR-14 [048] (a thêm Expected bước 2 / b case A [144] FR-08 / c giữ phủ một phần); M-2 case không có tin [064][065][067][068][070]–[073] thiếu đối chứng bot sống → khuôn [ĐỐI-CHỨNG-GD]. Minor m-1…m-10 (m-1 14/20 B thiếu "KHÔNG tính phủ" — quy ước cũ chấp nhận; m-2 [037][038] Chờ quá rộng; m-3 [110] <60s; m-4 [023] nhánh NA; m-5 [053]; m-6 [085]; m-7 INTAKE:207 GA CHƯA DUYỆT; m-8 TP:364 exit BR-11/NFR-05).
- Hồng chọn "Sửa hết, chưa commit" (brief §6 mục 5). Giao writer sửa case + planner sửa INTAKE/TP song song.
- Planner sửa xong m-7 (INTAKE GA ĐÃ DUYỆT), m-8 (TP §4.2 ngoại lệ BR-11/NFR-05), [ĐỐI-CHỨNG-GD] TP §3.3, §5.3 SEC ID gộp, C-94_c/C-98_c dự phòng.
- Writer sửa xong M-1(a) [048] Actual bước 2 (BR-14 vẫn phủ một phần), M-2 [ĐỐI-CHỨNG-GD] mục 15 + 8 case, m-1…m-6, m-9, m-10; 143 case, Chờ 10; AC-15 ma trận "phủ mỏng". Giao reviewer re-review rút gọn.
- Re-review loop 1: PASS 94.00, 0 block, 0 lỗi mới; M-2 + m-1…m-10 đóng; M-1 (a) BR-14 phủ một phần có chủ đích; AC-15 phủ mỏng vẫn tính (độ nhạy 88). Nit: [037][038] nếu BA trả Q-02 khác thì sửa. REVIEW mục Loop 1 + trend dòng loop 1.

## Phase 9
- Giao qa-wiki-logger 23/12.
- Logger xong: MATRIX dòng 54–55 (Cập nhật 2026-12-23), 98 (hàng BNDG), 171 (³⁸); HARNESS HB-079…081 dòng 749–775; wiki/memory/project_outline-2312-sources.md mới + MEMORY.md dòng 28; trend dòng 93–94 (reviewer).
