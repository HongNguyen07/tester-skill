---
name: CRNR-TRINH-XEM-ANH nguồn spec + trạng thái design
type: project
discipline: QA
---

CR/NR "[CR/NR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh" (id `CRNR-TRINH-XEM-ANH`, mã case `TXAN`, Approved 15/10/2026). Không có FEAT spine, không `.project-config.yml`.

Nguồn: `tailieu/[CRNR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh (1).md` (39 BR, 27 AC, 166 dòng) + spec cha kế thừa: `[CR] Bổ sung các thao tác đối với ảnh đang được mở ra xem trong đoạn chat (1).md` (v1.1, CR-ANH-VIEWER), `[Zalo chat] Điều chỉnh lại hành vi hiển thị khi click nút ESC trong khi ảnh đang mở.md`, `[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md`. Đ-01: spec cha cấm cuộn chuột/nhấp đúp zoom, CRNR thay thế → không dùng case đó của spec cha. Outline: `/doc/nr-bo-sung-thao-tac-va-cai-thien-hien-thi-trinh-xem-anh-M5gQO0BzKD` (docs.gopany.tech; trang case dưới "4. Testcase").

Trạng thái 2026-11-04 (design-only, chưa execute): lane normal, flag `regression-scope` + `flaky-risk`, không hard gate. 197 case (A 156 / B 41), 40 `Chờ Q-nn` (nhóm A), 116 tính phủ; BR 38/39, AC 26/27 (chưa phủ BR-24, AC-22). Review 88/100 pass (vòng 0 = 77 loop-back; 3 must-fix đóng; 2 nit sửa 04/11). Artifact: `wiki/qa/intake/INTAKE-CRNR-TRINH-XEM-ANH.md`, `wiki/qa/test-plans/TP-CRNR-TRINH-XEM-ANH.md`, `wiki/qa/test-cases/CRNR-TRINH-XEM-ANH.md`. Quality-trend đã có 2 dòng (reviewer append).

27 câu hỏi Q-01…Q-27 chờ BA/Dev; **chặn theo nhóm:** Q-01 (nấc scroll/trackpad; 4 case Chờ), Q-02 (vị trí ảnh sau zoom khi ảnh nhỏ/lệch tâm vs CR:125; 14 case Chờ), Q-03 (BR-24 kéo cả ảnh; AC-21[3] vs AC-22[3]; 7 case Chờ; AC-22 + BR-24 chưa phủ). Q-24 (cụm nút khi resize) chặn một phần — [TXAN_197].

**Giả định minh bạch (cấp case, ghi `[giả định Q-nn]`):** Q-01 chuột nấc cứng (1 nấc = 1 mức); Q-04(c); Q-05 double click = `dblclick`; Q-07 ảnh nhỏ ×1,5 kích thước hiển thị ban đầu; Q-13 dung sai ±1 px kích thước, ±2 CSS px vị trí; Q-14 chỉ chuột trái; Q-15 chỉ assert trạng thái cuối; Q-17 "ảnh" = hộp bao ảnh đang hiển thị; Q-19 như icon Đóng; Q-21 tin cũ = gửi trước build CRNR; Q-22 chi tiết dưới con trỏ giữ vị trí màn hình. Q-02 và Q-03 **không** giả định (tách case Chờ).

**Phụ thuộc Dev (phủ ≠ chạy được):** `data-zoom`/`data-rotate` để đọc mức zoom (câu hỏi cũ CR-ANH-VIEWER còn mở; fallback đo kích thước ±1 px); seed ảnh (HT-ANH ≥50 tin, ảnh nhỏ/lớn/lệch tâm, nguồn đen trắng, tin cũ, ảnh thu hồi + tài khoản thứ hai); chặn request/throttle để dựng ảnh đang tải/lỗi ([TXAN_123]-[TXAN_131]).

**Why:** user chốt flow shift-left: case phụ thuộc Q chặn ghi `Chờ Q-nn`, không tính phủ. Spec cha chưa có test case nên regression kế thừa nằm ở nhóm B ([TXAN_146]-[TXAN_160]) — xem HB-016. Bài học viết case: HB-017 (Q MỘT PHẦN → Chờ, không `[giả định]`), HB-018 (tra CR:107 trước khi kỳ vọng mức zoom sau Xoay), HB-019 (Edit từng phần file lớn).
**How to apply:** BA/Dev trả lời Q-01/Q-02/Q-03 → gỡ `Chờ`, tính lại độ phủ + hàng matrix (chú thích ⁶). Hồng báo "oos" cho Q phụ thuộc Epic chưa chốt → đóng theo phạm vi. Đẩy Outline bằng API documents.update + attachments (key hỏi Hồng, không lưu).
