---
name: G034 nguồn spec + trạng thái design
type: project
discipline: QA
---

G034 "Phân công hội thoại hàng loạt" (tab thứ 2 của Thiết lập hội thoại; id `G034`, mã case `PCHL`). Không có FEAT spine, không `.project-config.yml`.

Nguồn: `tailieu/G034 - Phân công hội thoại hàng loạt.md` (v1.2, 2026-10-08, Draft, 442 dòng; 14 BR, 37 AC) + spec hiện hành: G002 (BR09), G003 v1.11 (UC-07, BR02/BR11/BR15/BR18), G008, G020, G017 (BR03), `CR-005 - Staff có quyền assign được unassign (2).md` (bản viết lại 08/10; `CR5b`, bản cũ = `CR5a`). Outline: `/doc/nr-zalo-chat-phan-cong-hoi-thoai-hang-loat-IDQSj8fDTy` (docs.gopany.tech; đã đẩy 2026-11-03, cập nhật lại sau commit).

Trạng thái 2026-11-04 (design-only, chưa execute): lane high-risk (Hồng xác nhận shift-left 2026-11-02), hard gate `security-test`, flag `security-test`/`data-integrity`/`regression-scope`/`flaky-risk`. 212 case (A 162 / B 50), 30 `Chờ Q-nn` (nhóm A), 132 tính phủ; BR 14/14 (đủ 12, một phần BR09/BR12), AC 37/37 (đủ 33, một phần AC-03/15/27/32). Review 86 loop-back → 97 escalate (MF-5 [PCHL_211]) → 100 pass sau Hồng duyệt sửa. Artifact: `wiki/qa/intake/INTAKE-G034.md`, `wiki/qa/test-plans/TP-G034.md`, `wiki/qa/test-cases/G034.md`. Quality-trend có 3 dòng G034.

29 câu hỏi Q-01…Q-29 chờ BA/Dev; **chặn:** Q-03 (cột nhân sự gồm ai; gán cho TK Zalo chưa chia sẻ; 2 case Chờ), Q-06 (gán/gỡ đồng thời; 3 case Chờ), Q-16 (URL/API trả gì; [PCHL_08], [PCHL_09], [PCHL_103]). Đáng kể: Q-09, Q-18. Đ-01 (G003 v1.11 vẫn chỉ Admin gỡ), Đ-03 (phạm vi xem G034 BR02 vs G002 BR09).

**Giả định minh bạch (không Chờ hàng loạt):** Q-02 nhân sự thấy mọi hội thoại của tài khoản Zalo được chia sẻ (G034 BR02; 2 case chỉ đúng theo BR02: [PCHL_13], [PCHL_50]); Q-04 quyền vào tab là "hoặc" (9 case: [PCHL_02]-[PCHL_05], [PCHL_10], [PCHL_100], [PCHL_101], [PCHL_204], [PCHL_211]). Mọi con số phủ có điều kiện này. [PCHL_204]-[PCHL_206] là giả định QA, không tính phủ AC.

**Phụ thuộc Dev:** hook tạo lỗi một phần ([PCHL_126]); seed ≥201 / ≥1.000 hội thoại; script reset phân công; cách cấp quyền "Phân công khách hàng"; request thật qua HAR (Q-16). BA: Q-03/Q-06/Q-16, Q-09, Q-18.

**Why:** Hồng quyết 2026-11-02 shift-left: case phụ thuộc Q chặn ghi `Chờ Q-nn`, không tính phủ. INTAKE/TP-CR-005 còn dựa CR-005 bản cũ (HB-023). Bài học: HB-021 (tự tính lại tri-state ☐/▣/☑ theo bộ dữ liệu), HB-022 (không gợi số cho reviewer), HB-020 (Q đánh số tiếp từ intake).
**How to apply:** BA trả lời Q-03/Q-06/Q-16 → gỡ `Chờ`, tính lại độ phủ + hàng matrix (chú thích ⁷). Q-02/Q-04 chốt khác giả định → rà 2 + 9 case nêu trên. Sau commit, cập nhật lại trang Outline.
