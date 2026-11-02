---
name: CR-LICH-SU-NHOM nguồn spec + trạng thái design
type: project
discipline: QA
---

CR "[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới" (id `CR-LICH-SU-NHOM`, mã case `CRLS`). Không có FEAT spine.

Nguồn: phiếu CR `tailieu/[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (1).md` (13 BR, 27 AC) + spec hiện hành bị chạm: G026 (toggle/duyệt), G014 + G036 (ghim, nhảy tới tin), G033 (link/QR), G011 (kho), G017 (tìm kiếm), G024 (xóa lịch sử), G008, G002, G019/G025/G011a, G031.

Trạng thái 2026-10-30 (design-only, chưa execute): lane high-risk, 3 hard gate; 183 case (A 142 / B 41); review 82/100 escalate. Artifact: `wiki/qa/intake/INTAKE-CR-LICH-SU-NHOM.md`, `wiki/qa/test-plans/TP-CR-LICH-SU-NHOM.md`, `wiki/qa/test-cases/CR-LICH-SU-NHOM.md`.

16 câu hỏi Q-01…Q-16 chờ BA/Dev; **8 câu chặn**: Q-01 (đổi mô hình gating G026 BR03), Q-02, Q-03, Q-04, Q-05, Q-11, Q-12, Q-15.

**Giả định tạm (Q-02):** "thành viên = tài khoản Zalo liên kết". Mọi con số độ phủ (AC 23/27 = 85%) là có điều kiện này.

**Why:** BA chưa trả lời; user chốt 2026-10-30 vẫn viết case, case phụ thuộc Q chặn đánh `Chờ Q-nn`, không tính phủ.
**How to apply:** khi BA trả lời Q chặn → gỡ `Chờ`, tính lại độ phủ + dòng matrix; Q-02 khác giả định → rà lại dữ liệu A/B/C và các case N1, N2, §8. Chưa chạy được nếu chưa có dữ liệu seed (xem HB-011).
