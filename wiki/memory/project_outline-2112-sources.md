---
name: OUTLINE-2112 nguồn Outline + trạng thái design (2 tài liệu mới + delta Z11 v1.0.1; design xong)
description: Run /qa-orchestrator 21/12/2026 nối tiếp OUTLINE-1712 — Hồng quét lại 2 trang cha Outline (docs.gopany.tech "[HRM]_Công việc", "Zalo Chat"), tải vào tailieu/outline-2026-12-21/; brief wiki/qa/features/OUTLINE-2112/_brief-orchestrator.md, ghi chú wiki/qa/features/OUTLINE-2112/_notes.md; 3 feature design xong 21/12 — HTNL (mới) 127 case, TKBL (mới) 90 case, XTFL (v1.0.1) 315 → 328 case; review 94.00 pass cả 3; chưa commit, không FEAT, chưa execute
type: project
discipline: QA
created: 2026-12-21
lastVerified: 2026-12-21
---

Run `/qa-orchestrator` 21/12/2026 (nối tiếp OUTLINE-1712 — áp nguyên §1, §3, §4, §5, §6, §8 brief đó). **Không FEAT spine, không `.project-config.yml`**; automation chưa cấu hình → chỉ design (shift-left), không execute, không sign-off.

**Nguồn:** `tailieu/outline-2026-12-21/` (dòng 1 = comment nguồn + updatedAt, nội dung từ dòng 3; ảnh ở `anh/`). So với bản tải 17/12: 2 tài liệu Zalo Chat **mới tạo 21/12** (N1, N2); Z11 có **v1.0.1 (18/12)**; các trang khác đổi `updatedAt` 18/12 07:21 chỉ do đổi tiêu đề ([CR-NR] → [NR]), nội dung giữ nguyên → không làm gì (HB-074); HRM không có tài liệu mới. Tiền tố trích: `ZNL:` (N1), `ZTB:` (N2), `ZXT1:` (Z11 bản mới; bản cũ vẫn `ZXT:`).

**Quyết định của Hồng 21/12 — ĐÃ CHỐT (brief §5):**
1. Gate: shift-left cả 3 → Phase 2–3. Giữ lane high-risk cho N1 (`security-test` + `cross-service-e2e`), N2 (`security-test`, theo tiền lệ Z05), Z11 như cũ. N1 viết trên bản 21/12 dù Status trống. Case phụ thuộc Q chặn → `Chờ Q-nn` + "KHÔNG tính phủ"; Q chặn toàn cục → giả định minh bạch.
2. GA: duyệt hết — N1 GA-01…11, N2 GA-01…07, Z11 GA-15…19 (GA-15: AC-36 vẫn hiệu lực theo chữ → giữ `[XTFL_240]`–`[242]`). GA-14 Z11 (cũ) vẫn CHƯA duyệt.
3. ID case mới Z11 nối sau `[XTFL_269]`; nhóm B dịch +8; case B mới nối cuối nhóm B; bảng đổi ID ở `_parts-NR-XEM-TRUOC-FILE/ID-MAP.md`.
4. Z05 bị N1 lật định nghĩa "Người lạ": chỉ báo ảnh hưởng chéo, KHÔNG sửa Z05 trong run này.

**Quyết định của Hồng sau design (21/12) — ĐÃ CHỐT (brief mục 5–8):**
5. Commit: 1 commit cả run (file của run + phần của run trong file wiki dùng chung; giữ 6 staged deletion NR-THONG-TIN; không push).
6. HTNL AC-23 (SF-3): giữ `Chờ Q-02` ở `[HTNL_099]`, `[HTNL_100]`, gửi Q-02 cho BA / Dev (webhook "xoá bạn" G007 còn Pending OQ01); headline 94 / nghiêm 88 giữ nguyên.
7. TKBL seed: 1 user U-ADM "Quản trị Blht" thuộc cả WS-TB và WS-TB-2; user vai "Quản trị Tkbl" chỉ là phương án dự phòng khi môi trường không cho.
8. Outline: đăng 2 trang mới (HTNL, TKBL) dưới 5.4. Testcase → CRM, tiêu đề theo tên file tài liệu. **CHƯA** cập nhật trang Outline Xem trước file (XTFL); **CHƯA** push.

**3 feature (số lấy từ file case / REVIEW):**

| Feature (mã) | Case (A / B) | Chờ | Review | Q | Hard gate / ghi chú |
|---|---|---|---|---|---|
| NR-HOI-THOAI-NGUOI-LA (HTNL, mới) | 127 (112 / 15) | 8 (đều A: Q-02 ×4, Q-03 ×3, Q-05 ×2) | loop 0 **94.00 pass** (nghiêm 88.00; AC-23 chỉ Chờ Q-02/Q-03), 0 MF | Q-01…Q-24 | `security-test` (Security 27) + `cross-service-e2e`; Blocked (môi trường) có điều kiện 32 = 24 cần hook / seeder Dev + 8 cần TK Zalo thật / QR → điều kiện sign-off; AC 25/26, BR 28/28 |
| NR-TIM-TK-BO-LOC (TKBL, mới) | 90 (72 / 18) | 8 (Q-05 ×4, Q-12 ×2, Q-11 ×2) | loop 0 **94.00 pass**, 0 MF | Q-01…Q-15 | `security-test` SEC-1…9 (Security 11); AC 8/8; AC-06 chỉ `[TKBL_047]` chạy U-NV, phụ thuộc GA-01 |
| NR-XEM-TRUOC-FILE (XTFL, v1.0.1) | **328 (277 / 51)** (từ 315: A +8 `[270]`–`[277]`, B +5 `[324]`–`[328]`, B cũ +8 → `[278]`–`[323]`) | 27 (A 25 / B 2; thêm Q-40 ×1, Q-41 ×4) | re-review loop 3 **94.00 pass**, 0 MF | Q-01…Q-44 (Q-40…44 mới) | `security-test` + `cross-service-e2e` như cũ; AC 49/49, BR 39/39; Q-03 `Blocked` 69 case |

**Còn chưa chốt (mặc định đang áp) / CẦN Hồng quyết hoặc gửi BA** (chỉ 4 mục ở brief §5 là ĐÃ CHỐT):
- HTNL **SF-3: ĐÃ CHỐT (Hồng 21/12, mục 6)** giữ `Chờ Q-02` ở `[HTNL_099]`, `[HTNL_100]` (không còn là điểm chờ quyết). Status tài liệu N1 còn trống (Q-01) → không sign-off khi chưa duyệt. Gửi BA / Dev: Q-02 (loại sự kiện Hub; `G007:157`, `:347` webhook "xoá bạn" Pending OQ01), Q-03 (độ trễ), Q-04 (dựng điều kiện khó), Q-05, Q-20.
- TKBL: seed user **ĐÃ CHỐT (Hồng 21/12, mục 7)** — 1 U-ADM "Quản trị Blht" thuộc cả WS-TB và WS-TB-2 ("Quản trị Tkbl" chỉ dự phòng); `[TKBL_060]` giữ nhóm A (mặc định đang áp, chưa chốt). Gửi BA: Q-01 (quyền xem, GA-01), Q-04 (dấu hai chiều — gộp câu Z12), Q-05 + `a.n`, Q-11, Q-12(c).
- XTFL: Q-40 (AC-36 còn hiệu lực?), Q-41 ("tỷ lệ" vs "mức 1 vừa vùng"), Q-42 (BR-32 chỉ PDF + ảnh dạng file vs AC-49 thêm Word / Excel), Q-43, Q-44 → gửi BA; `[XTFL_299]` Ctrl +/−/0 để ĐO & GHI (mặc định); Q-03 / Q-19 / Q-37 từ đợt 2 vẫn mở.

**Ảnh hưởng chéo (báo, không sửa case cũ):**
- **Z05 bị N1 lật định nghĩa "Người lạ"** — seed `CRNR-BO-LOC-HOI-THOAI.md:357` + `INTAKE-CRNR-BO-LOC-HOI-THOAI.md:171` hiểu Người lạ = chưa kết bạn & chưa từng trả lời; ZNL: đã trả lời / lời mời chờ vẫn là Người lạ (`ZNL:79`, `:34`, `:48`), vẫn ở Tất cả (`ZNL:20`, `:65`), loại OA (`ZNL:45`) → `[BLHT_015]`, `[022]`, `[023]`, `[030]`, `[032]` có thể mở `Chờ`; Z05 Q-01 trả lời phần lớn, Q-02 một phần; `[HTNL_001]`–`[004]` xác nhận seed Z05 ngược.
- `[BLHT_130]` (Z05, nhóm B ĐO & GHI) lệch mức kỳ vọng với TKBL nhóm A theo GA-01; Z05 Q-03 chặn `[TKBL_088]`; Z05 Q-08 / Q-09 trả lời một phần (`ZTB:59`); Q-10 áp cho `[BLHT_068]`–`[070]`.
- Z05 Q-03 / Q-08 / Q-09 / Q-10 (xem trên) và **Z12 hai ô "Tìm kiếm tài khoản" khác quy tắc** (dấu câu, ngưỡng 2 ký tự, tìm SĐT; `ZLK:53`, `:62`, `:66`, `:68`); "không phân biệt dấu" hai chiều gộp với câu Z12 đang gửi BA.
- TD0929 `tailieu/thay-doi-28-29-09.html:106-108`, `:113` bị N1 thay; `CR-001.md:224` dựa vào đó; `CRNR-PHO-NHOM.md:198` nhãn Người lạ (cần thống nhất định nghĩa).
- `CRNR-TRINH-XEM-ANH.md:75`, `:158`, `:200`, `:221`, `:227` — hai trình xem có thể khác nhau khi thu phóng trang (Z11 BR-32 mới); CR-CUM-ANH không ảnh hưởng.
- `G007` webhook xoá bạn (Pending OQ01) quyết định nhánh "Hub thiếu sự kiện" của HTNL (AC-23).

**Trạng thái:** design xong cả 3 (21/12), **chưa commit** (Phase 10 qa-git-committer), không push. Outline: chỉ đăng 2 trang mới (HTNL, TKBL), chưa cập nhật trang XTFL, chưa push (mục 8). File: `wiki/qa/test-cases/NR-HOI-THOAI-NGUOI-LA.md`, `NR-TIM-TK-BO-LOC.md`, `NR-XEM-TRUOC-FILE.md`; TP / INTAKE / REVIEW cùng tên; MATRIX hàng + chú thích ³⁶ ³⁷ (và đoạn "Cập nhật v1.0.1" ở ²⁸); HB-074…078; quality-trend đã đủ (HTNL loop 0, TKBL loop 0, XTFL loop 3, reviewer append). Sign-off sau này cần build + seed + chạy thật + evidence; hard gate HTNL / TKBL / XTFL như bảng trên.
