# Brief orchestrator — run 21/12/2026: 2 tài liệu Outline mới + delta Z11 v1.0.1

Brief chung cho mọi sub-agent của run /qa-orchestrator này. Đọc hết trước khi làm.

**Run này nối tiếp run OUTLINE-1712.** Đọc thêm `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` và **áp nguyên** các mục
§1 (project config), §3 (quy tắc đọc tài liệu), §4 (quy ước test case), §5 (danh sách CẤM đọc / nạp), §6 (đầu ra theo phase),
§8 (bài học + quyết định đã chốt). Bảng feature §2 và gate §7 của brief đó KHÔNG áp cho run này — dùng §2 / §7 bên dưới.

## 1. Bối cảnh

Hồng quét lại 2 trang cha Outline ngày 21/12/2026 ("[HRM]_Công việc" `/doc/hrm_cong-viec-frHSBWxLTG`, "Zalo Chat"
`/doc/zalo-chat-08iBREVMMK`). So với bản tải 17/12:
- 2 tài liệu Zalo Chat **mới tạo 21/12**, chưa có test case → viết mới (N1, N2).
- Z11 "Bổ sung xem trước file trong hội thoại" có **v1.0.1 (18/12)**: sửa BR-32 (bản mới GẠCH đoạn "thay đổi kích thước cửa sổ",
  thay bằng "thay đổi mức thu phóng trang trình duyệt" — bản cũ không gạch), thêm AC-49 → cập nhật delta cho NR-XEM-TRUOC-FILE (XTFL, 315 case).
- Các trang khác đổi `updatedAt` 18/12 07:21 chỉ do đổi tiêu đề ([CR-NR] → [NR]), nội dung giữ nguyên → không làm gì.
- HRM không có tài liệu mới.

## 2. Feature của run

Nguồn tải 21/12 vào `tailieu/outline-2026-12-21/` (dòng 1 = comment nguồn + updatedAt, dòng 2 trống, nội dung từ dòng 3;
ảnh ở `anh/`). Trích nguồn bằng `<Tiền tố>:<dòng file>`.

| # | Feature id | Mã case | Tiền tố | File nguồn (trong `tailieu/outline-2026-12-21/`) | Ghi chú |
|---|---|---|---|---|---|
| N1 | NR-HOI-THOAI-NGUOI-LA | HTNL | `ZNL:` | `[NR] [Zalo Chat] Bổ sung hiển thị hội thoại với người lạ.md` | 116 dòng; Status trống (có thể còn Draft) |
| N2 | NR-TIM-TK-BO-LOC | TKBL | `ZTB:` | `[NR] [Zalo Chat] Bổ sung tìm kiếm trong bộ chọn tài khoản của bộ lọc hội thoại.md` (ảnh `anh/N2-bo-chon-tai-khoan.png`) | 94 dòng; Approved; liên quan Z05 bộ lọc |
| Z11Δ | NR-XEM-TRUOC-FILE (đã có) | XTFL | `ZXT1:` (bản mới) — bản cũ vẫn `ZXT:` | `[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại v1.0.1.md`; bản cũ `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại.md` | Delta: BR-32 sửa (dòng mới ~227), AC-49 mới (~303), Change Log v.1.0.1 (~311) |

Hai bản Z11 chỉ khác 3 chỗ trên (đã diff). Với Z11Δ: **chỉ** xử lý case chạm BR-32 / AC-49; không viết lại, không đánh số lại case
cũ; case mới nối cuối nhóm A (sau `[XTFL_269]`) hoặc nhóm B theo quy ước "chỉ viết case mới" Hồng chốt 18/12 — nếu chèn vào nhóm
A làm dịch ID nhóm B thì ghi bảng đổi ID vào `_parts-NR-XEM-TRUOC-FILE/ID-MAP.md`. Case cũ verify hành vi "đổi kích thước cửa
sổ giữ mức zoom" (BR-32 cũ, nay bị gạch ở v1.0.1) phải được sửa hoặc đánh dấu bỏ — không để Expected mâu thuẫn bản mới.

## 3. Rà chéo gợi ý (bổ sung §3 brief OUTLINE-1712)

- N1 người lạ ↔ danh sách hội thoại / bộ lọc: `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md` (Z05), `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md`,
  `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG.md`, `NR-TIM-NHOM-CHUNG.md` (Z06), `NR-NGUOI-GUI-TEN-FILE.md` (Z02), `NR-TK-LIEN-KET.md` (Z12).
- N2 tìm kiếm bộ chọn tài khoản ↔ `CRNR-BO-LOC-HOI-THOAI.md` + `TP-CRNR-BO-LOC-HOI-THOAI.md` + `INTAKE-CRNR-BO-LOC-HOI-THOAI.md` (Z05 — bộ
  chọn tài khoản của bộ lọc, Q đang mở), `NR-TK-LIEN-KET.md` (Z12 — quy tắc tìm kiếm tài khoản, "không phân biệt dấu" còn gửi BA),
  `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md`.
- Z11Δ ↔ case XTFL hiện có chạm BR-32 / resize / zoom (grep `BR-32`, `kích thước cửa sổ`, `resize`, `thu phóng` trong
  `wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md`, TP, INTAKE).
- Chỉ báo ảnh hưởng chéo (file:dòng), **không sửa case của feature khác**.

## 4. Đầu ra

Như §6 brief OUTLINE-1712: `wiki/qa/intake/INTAKE-<ID>.md`, `wiki/qa/test-plans/TP-<ID>.md`, `wiki/qa/test-cases/<ID>.md`
(part nếu lớn: `wiki/qa/test-cases/_parts-<ID>/<ID>-P<n>.md`), `wiki/qa/reviews/REVIEW-<ID>.md`. Với Z11Δ: thêm mục
"Cập nhật v1.0.1 (21/12)" vào INTAKE / TP / file case hiện có (lịch sử cập nhật), không tạo file mới.
Ghi chú điều phối: `wiki/qa/features/OUTLINE-2112/_notes.md` (chỉ orchestrator ghi).

## 5. Quyết định của Hồng (run này) — ĐÃ CHỐT 21/12/2026

1. **Gate:** shift-left cả 3 (N1, N2, Z11Δ) → Phase 2–3. Giữ lane **high-risk** cho N1 (`security-test` + `cross-service-e2e`)
   và N2 (`security-test`, theo tiền lệ Z05); Z11 giữ high-risk như cũ. N1 viết trên bản 21/12 dù Status trống (rủi ro ghi ở TP).
   Case phụ thuộc Q chặn → `Chờ Q-nn` + Note "KHÔNG tính phủ"; Q chặn toàn cục → giả định minh bạch, không Chờ hàng loạt.
2. **GA:** duyệt hết GA đề xuất ở 3 intake — N1 GA-01…GA-11, N2 GA-01…GA-07, Z11 GA-15…GA-19 (gồm GA-15: AC-36 vẫn hiệu
   lực theo chữ → giữ [XTFL_240]–[XTFL_242], chỉ sửa theo intake). Case dựa GA ghi `GA-nn` ở Trace. Q liên quan vẫn gửi BA.
   GA-14 Z11 (cũ) vẫn CHƯA duyệt như 18/12.
3. **ID case mới Z11:** nối sau `[XTFL_269]` (cuối nhóm A); nhóm B dịch +N (N = số case A mới) như tiền lệ 18/12; cập nhật
   tham chiếu ID nhóm B ở INTAKE / TP / REVIEW và bảng đổi ID trong `_parts-NR-XEM-TRUOC-FILE/ID-MAP.md`. Case B mới nối cuối nhóm B.
4. **Z05 bị N1 lật định nghĩa "Người lạ":** chỉ báo ảnh hưởng chéo, KHÔNG sửa Z05 trong run này (xử lý riêng sau).

### Quyết định của Hồng sau design (21/12/2026) — ĐÃ CHỐT

5. **Commit:** 1 commit cả run (file của run + phần của run trong file wiki dùng chung; giữ 6 staged deletion NR-THONG-TIN; không push).
6. **HTNL AC-23 (SF-3 review loop 0):** giữ `Chờ Q-02` ở [HTNL_099] và [HTNL_100], gửi Q-02 cho BA/Dev (webhook "xoá bạn" G007 còn Pending OQ01). Headline 94 / nghiêm 88 giữ nguyên.
7. **TKBL seed:** 1 user (U-ADM "Quản trị Blht") thuộc cả WS-TB và WS-TB-2; user vai "Quản trị Tkbl" chỉ là phương án dự phòng khi môi trường không cho.
8. **Outline:** đăng 2 trang mới (HTNL, TKBL) dưới 5.4. Testcase → CRM, tiêu đề theo tên file tài liệu. CHƯA cập nhật trang Outline Xem trước file; CHƯA push.
