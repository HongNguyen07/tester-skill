---
name: NR-SUPPORT-01 nguồn + trạng thái design
type: project
discipline: QA
---

New Request "Ticket hỗ trợ giữa Gopany và công ty khách" (id `NR-SUPPORT-01`, mã case `SUP<n>` theo slice). Không có FEAT spine, không có `.project-config.yml`.

Nguồn: `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md` v1.0.0 (31/10/2026, Codex viết từ code hrm-api + gopany-operation-fe-v2): 24 FR, 34 BR, 16 AC, 40 TC, ma trận quyền §12, API §13, 13 điểm mở §15. AC gộp (16 AC cho 34 BR) nên trục trace = BR. Trích dẫn `NR:<dòng>`. Initiative: `wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md` (8 slice). Intake: `wiki/qa/intake/INTAKE-NR-SUPPORT-01.md` (high-risk-confirmed 2026-10-31, 4 hard gate).

Thứ tự slice: S1 → S2 → S4 → S3 → S5 → S7 → S6 → S8. Mã case `SUP1`, `SUP2`, `SUP4`… (vd `[SUP1_01]`).

Trạng thái 2026-10-31 (design-only, chưa execute): S1 55 case, S2 142, S4 102 (tổng 299), review 94 pass cả 3. S3/S5/S6/S7/S8 chưa bắt đầu. AC phủ 8/16 (7 đủ + AC-02 vế tạo), BR có case 13/34. Matrix: hàng tổng + 3 hàng con, footnote ⁵ trong `wiki/QA_COVERAGE_MATRIX.md`.

37 câu hỏi Q-01…Q-37 (Q-01…Q-13 = §15 của NR, còn lại QA thêm). Chặn thực thi: Q-01, 14, 15, 16, 17, 20. Chặn kỳ vọng: Q-05, 09, 11, 12. **Quy ước mã Q:** slice đặt mã tạm `Q-S<n>-nn`, chỉ orchestrator gán số Q chính thức vào intake (HB-013), vì S1 và S2 từng cùng đề xuất Q-27.

Dev status theo NR: đã merge `dev` 31/10 (hrm-api MR !4975, FE MR !3320), đã migration + `support:install` trên Test (công ty nhà id 38), **chưa nghiệm thu**. Test là môi trường dùng chung, không có đồng hồ thử → S3/S5/S6/S7 cần ADR-001 (`wiki/document/adr/ADR-001_support-ticket-test-env-clock-strategy.md`, Proposed).

**Why:** Hồng (QA) xác nhận gate high-risk 2026-10-31, chọn shift-left: viết case ngay, case phụ thuộc Q chặn kỳ vọng ghi `Chờ Q-nn`, không tính phủ; kỳ vọng mặc định theo code trong NR; không dùng TC tác giả hay báo cáo dev làm bằng chứng đạt.
**How to apply:** khi làm S3/S5/S6/S7/S8 dùng lại intake này (không phân loại lại), theo thứ tự trên; khi Q được trả lời → gỡ `Chờ`, tính lại độ phủ và hàng matrix. Cột Error Code trong file case để trống (HB-012); mã lỗi kỳ vọng nằm ở Expected Result.
