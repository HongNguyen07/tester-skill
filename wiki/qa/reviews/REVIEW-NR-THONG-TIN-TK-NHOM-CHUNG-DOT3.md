# REVIEW — NR-THONG-TIN-TK-NHOM-CHUNG, đợt 3 (P6) (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-08 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design (chưa có test run / defect; không có automation) |
| Loop | 0 — review đầu tiên của đợt 3 |
| Phạm vi chấm | **Chỉ P6** (`wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P6.md`, 292 dòng, 76 case `[TTN6_01]`…`[TTN6_76]`). P1…P5 đã exit (đợt 1 91/100, đợt 2 91/100) — chỉ đọc để kiểm ranh giới / trùng lặp / tham chiếu chéo và để rà phủ hợp nhất |
| Nguồn | `tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md` (633 dòng, `NRTT:<dòng>`); tra thêm `tailieu/G003 - Chat.md` (BR12, BR18, E02) và `tailieu/G002 - Chia sẻ tài khoản Zalo cho Staff.md` (AF02, BR08) |
| Artifact đối chiếu | `wiki/qa/test-plans/TP-NR-THONG-TIN-TK-NHOM-CHUNG.md` (§1.3 P6, §1.4 B1/B1a/B1b/B1c/B16/B17, §1.6, §3.2, §4.2 đợt 3 `:581`, §5.2), `wiki/qa/intake/INTAKE-NR-THONG-TIN-TK-NHOM-CHUNG.md` (Đ-18…Đ-22, §11 Q-03/05/06), `wiki/qa/features/NR-THONG-TIN-TK-NHOM-CHUNG/_brief-writer.md`, `REVIEW-…-DOT2.md` (định dạng) |
| Không FEAT spine | AC-source = BR / AC / TOAST / bảng 7.x của NRTT; ⑤ chấm theo câu chữ NRTT, quyết định của Hồng (brief + plan) và độ nhất quán giữa các artifact |
| Quyết định của Hồng áp dụng | GA-05/06/07 duyệt; GA-01/02/03/04/08 không duyệt (Q-05, Q-02, Q-03, Q-06, Q-04 `Chờ`); MF-1 (vế BR không AC → nhóm A); 02/12: kết quả khi click ở nhóm A, chỉ realtime trước click `Chờ Q-06`; Q-26…Q-39 không trọng yếu; Q-40…Q-43 tạm không trọng yếu (chờ Hồng xác nhận) |

**Phạm vi đọc:** toàn văn P6 (3 lần đọc: 1–49, 50–149, 150–293); brief; DOT2; SCORING; NRTT `:98`, `:113`, `:115`, `:140`, `:156`, `:384-412`, `:453-504`, `:514-522`, `:539-542`, `:557`, `:577`, `:610`, `:617`, `:619`, `:622`; TP `:130-160`, `:240-272`, `:296`, `:573-600`; INTAKE `:312-316`, `:385-392`, `:446-462`; P4 `[TTN4_75]`, `[77]`; P3 `[TTN3_70]`; đối chiếu HQ ở P1 / P2 / P5. **Kiểm cơ học bằng script** (`scratchpad/rev3/chk.py`, Python `-I`): số case, 15 ô, ID liên tục / trùng, A trước B, Category, `Chờ Q-nn`, `ĐO & GHI`, Expected theo bước, `Todo ×3`, Error / Date / Tester trống, Note đủ Nhóm / Ưu tiên / Nguồn / Evidence / Lý do thêm, mã AC / BR / TOAST trong Trace có thật, 149 cặp `NRTT:<dòng> <AC|BR|TOAST-nn>`, 170 chuỗi trong ngoặc kép đi kèm `NRTT:<dòng>`, 14 chuỗi toast / popup, tham chiếu chéo `[TTN6_nn]`, độ giống Purpose với 5 file còn lại (ngưỡng 0,62 / 0,72), từ khóa P6 trong Expected của P1–P5. **Không đọc:** file bị cấm trong brief, `wiki/qa/_backup/`, skill `qa-testcase-mobile`. Không có chuỗi payload tấn công trong P6.

## 1. Kết luận

**Total 91/100 (91,33) · gate theo SCORING: pass · 0 critical / high · 2 must-fix medium (MF-1, MF-2) · 6 should-fix · 10 ghi nhận.**
**Exit đợt 3 (TP `:581`): CHƯA ĐẠT cho tới khi MF-1 + MF-2 đóng** (đều sửa nhanh, không cần viết lại case) **và Hồng chốt 6 điểm ở mục 9.** Giống tiền lệ đợt 1 lần đầu (89 pass + 2 MF medium → sửa → re-review loop 1).

Điểm chính:

1. **Cơ học sạch:** 76/76 case đủ 15 ô, ID liên tục không trùng, A (55) trước B (21), A 0 `ĐO & GHI`, B 21/21 `ĐO & GHI` và 0 `Chờ`, 76/76 `Todo ×3`, Error / Date / Tester trống, Expected đánh số khớp Steps (0 lệch), Note đủ Nhóm / Ưu tiên / Nguồn / Evidence (76/76) và Lý do thêm (B 21/21), số đếm của writer khớp độc lập (mục 2).
2. **Faithfulness cao:** 0 `no-such-ac`, 0 `out-of-spec-case`; **149/149 cặp `NRTT:<dòng> <mã>` đúng dòng** (tốt hơn đợt 2: 327/329); toast, popup giới hạn, câu xác nhận xóa nguyên văn; phần `Chờ` chép nguyên văn phương án (a)/(b)/(c) của INTAKE Q-05 / Q-06, không khẳng định bằng lập luận GA bị bác.
3. **Bám đúng quyết định 02/12:** 13 case "popup đang mở, quyền đổi rồi mới click" ([15]–[17], [19], [20], [24]–[27], [29], [30], [40], [53]) ở nhóm A kèm "Chặn thực thi một phần"; chỉ 18 case realtime `Chờ Q-06`.
4. **Hai vấn đề thật:** MF-1 BR-03 (chủ sở hữu P6) chỉ có Trace ở case `Chờ` → còn 1 BR chưa phủ ở rà hợp nhất (BR 51/52); MF-2 chữ "Chờ Q-05" nằm trong ô Expected của 8 case khẳng định → đếm `Chờ` bằng Grep cột Expected (cách TP `:167` dùng) ra 34 thay vì 26 và làm AC-09 / AC-89 trông như không có case khẳng định.
5. **Rủi ro chạy được:** SF-1 (bước sau trang 403 ở [15], [17]), SF-2 (U-E chưa được chia sẻ Z2 ở [39], [40]) có thể chặn tester dựng ca.

## 2. Verify-on-disk (đếm độc lập bằng script, không tin số trong file)

| Kiểm | Kết quả | So với file / writer |
| --- | --- | --- |
| Số case / 15 ô / ID | **76** `[TTN6_01]…[TTN6_76]`, 76/76 đủ 15 ô, liên tục, 0 trùng | Khớp Manual test, Thống kê, TP `:147` |
| A / B | A **55** (`:35-94`), B **21** (`:103-128`); A tối đa ID 55, B từ 56 | Khớp 55 / 21 |
| Category | A: Negative 50 · Positive 2 ([20], [49]) · Edge case 3 ([12], [18], [53]); B: Edge case 12 · Positive 3 · Security 4 · UI 2 | Khớp bảng Thống kê `:158` |
| `Chờ` theo định nghĩa của writer (case có kỳ vọng `Chờ` của chính nó) | **26**: Q-06 ×18 ([01]–[05], [09], [10], [12], [13], [18], [35]–[39], [50]–[52]), Q-05 ×7 ([21], [22], [23], [31]–[34]), Q-03 ×1 ([28]) | Khớp `:159`, TP `:147` |
| Grep chữ "Chờ Q-" trong ô Expected | **34** case (A 34): thêm 8 case khẳng định ([15], [16], [17], [19], [24], [25], [26], [27]) chỉ nhắc "(trang 403 xem [TTN6_nn], Chờ Q-05)" làm con trỏ | **Lệch 8 so với 26** → MF-2 |
| `Chờ` ở B / `ĐO & GHI` | B 0 `Chờ`; A 0 `ĐO & GHI`; B 21/21 `ĐO & GHI` | Đúng rule |
| Round / Error / Date / Tester | 76/76 `Todo ×3`, trống | Đúng skill §2 |
| Expected theo bước | 0 lệch, 0 thứ tự sai (bước cuối không có Expected: [11], [42] "Tắt Throttling", [60] bước 4 quan sát — thao tác thuần, được phép) | Đúng quy ước 2026-10-15 |
| `Chặn thực thi` ở Note | A **51** (một phần **14**), B **18**; 4 case A không có (đều đúng: [06], [07], [14], [41] — tải lại / mở lại, không cần công cụ) | Khớp `:161` |
| `❓` ở Note | A 40, B 9 | Khớp `:160` |
| Theo nhóm plan (tổng / A / B / Chờ) | TK 15/12/3/8 · NHOM 11/11/0/5 · CLICK 13/11/2/5 · ZALO 10/8/2/5 · NGAT 10/7/3/0 · XOA 10/6/4/3 · X 7/0/7/0; mã nhóm ở Note khớp dải ID | Khớp 100% `:171-178`, TP `:151-158` |
| Trace BR | A 55/55 và B 21/21 có giá trị; mọi mã AC / BR / TOAST có thật trong NRTT; `UF-05.3` = bảng UF-05 dòng 3 (`:156`) | 0 `no-such-ac`, 0 `template-violation` |
| Dòng NRTT trong Nguồn | **149/149 đúng** (`NRTT:<dòng> <AC|BR|TOAST-nn>` đối chiếu đầu dòng bảng NRTT) | Tốt hơn đợt 2 |
| Chuỗi trong ngoặc kép đi kèm `NRTT:<dòng>` | 170 chuỗi: nguyên văn trừ **1 diễn ý** (`[TTN6_20]` `:55` "popup/Sidebar Nhóm chung", NRTT:459 là "popup Nhóm chung/Sidebar Nhóm chung"); các chuỗi còn lại là trích của INTAKE Q-05 / Q-06 | nit SF-6 |
| Toast / popup nguyên văn | TOAST-01, 02, 14, popup giới hạn, "Nhóm đã chọn:", "Đã xóa khỏi 2 nhóm. 1 nhóm chưa xóa được.", "Chưa xóa được {Tên} khỏi nhóm.", "Bạn không có quyền thực hiện thao tác này"; câu "Bạn có muốn xóa … khỏi nhóm …?" / "… khỏi {n} nhóm đã chọn?" và TOAST-04 đúng mẫu NRTT `:170`, `:187`, `:338`, `:516` | 0 sai chữ |
| Phương án (a)/(b)/(c)/(d) Q-05 / Q-06 | Chép nguyên văn INTAKE `:454-459` | Đúng brief |
| Tham chiếu chéo `[TTN6_nn]` | 0 hỏng; đích đúng: [15]→[21], [16]→[22], [17]→[23], [19]→[33], [24]→[31], [25]→[32], [26]→[33], [27]→[34], [41]→[61], [29]→[59], [43]→[63] | Đã đối chiếu từng đích |
| Trùng với P1–P5 | 0 cặp Purpose ≥ 0,72; cao nhất 0,66 ([09]↔[TTN1_21], khác bản chất: thu hồi giữa chừng vs có quyền); Expected của P1–P5 **0** chữ TOAST-01 / 02 / 14 / "trang 403" / "Cảnh báo ngắt kết nối" / "Bạn không còn quyền" | Đúng B1 / B16 |
| Trùng trong P6 | 17 cặp ≥ 0,72, đều là biến thể nhánh (AC-06 [1][2][3], AC-89 [1][2], Kết bạn / Chấp nhận / tên gợi nhớ, 4 lớp của AC-87 / AC-92) | Đúng thiết kế |
| Rà phủ hợp nhất 6 file (Trace) | **AC 90/90 có case; 82/90 có case nhóm A không `Chờ`** — 8 AC chỉ còn `Chờ` = đúng 8 ngoại lệ của Hồng (AC-20, 21, 23, 88, 83, 80 đợt 2; **AC-06, AC-24 đợt 3**); **BR 51/52** — thiếu duy nhất **BR-03** (MF-1) | MF-1 |

## 3. Anti-hallucination

- **① Faithfulness (5):** 55/55 case A trace mã có thật; 0 `no-such-ac`; 0 `out-of-spec-case`; 21/21 case B có `(liên quan)` / `N/A — QA bổ sung`, Expected toàn `ĐO & GHI`, "kỳ vọng theo BR-xx" chỉ nằm trong ngoặc làm mốc so sánh (không khẳng định Pass / Fail). Vế quy tắc không AC (BR-06 ưu tiên TOAST-14 `[39]`/`[40]`, BR-12 ẩn kết quả muộn `[11]`/`[42]`, BR-17, BR-18 mất quyền, BR-42 vế không còn trong danh sách `[53]`, BR-55 `[46]`–`[49]`/`[54]`/`[55]`) viết ở nhóm A với Expected đúng chữ NRTT (MF-1). Không có bước "nếu có hộp xác nhận" ở `[28]`; không lập luận GA bị bác. Mở rộng nhẹ ngoài chữ NRTT (ghi nhận, không trừ): `[06]`/`[41]` kết quả tìm kiếm hội thoại; `[11]`/`[42]` "không có trong DOM" (NRTT chỉ nói "ẩn kết quả" / "không xuất hiện"); `[30]` popup Đặt tên gợi nhớ không hiển thị.
- **② Attribution (4):** mọi finding bên dưới gắn file:line + đã verify; 149/149 dòng NRTT đúng; số đếm của writer khớp độc lập. Trừ 1 vì lỗi nhỏ gom lại: 8 case khẳng định mang chữ "Chờ Q-05" trong Expected (MF-2), ma trận BR-04 liệt kê `[50]` (`Chờ Q-06`) trong cột khẳng định (`:187`), ma trận BR-06 `:188` ghi `[42]` (Trace BR-12) và bỏ `[19]`, `[TTN6_57]` có trong bảng Q-40 nhưng Note không nhắc Q-40, 1 chuỗi trích diễn ý (`[20]`). Không có `pass-without-evidence` (design mode; 76/76 case có `Evidence`).
- **⑤ Contradiction (5):** không case nào trái chữ NRTT (đã đối chiếu từng Expected của `[01]`–`[05]`, `[13]`–`[17]`, `[19]`, `[24]`–`[30]`, `[35]`–`[42]`, `[43]`–`[55]` với AC-06/07/08/09/24/87/89/92, BR-03/04/06/07/09/12/17/18/22/40/41/42/54/55, TOAST-01/02/04/05/14). Hai chỗ căng *giữa các artifact / trong spec* (không phải mâu thuẫn của case) được ghi ở mục 8: Đ-18 (`[13]` đóng ngay vs `[19]`/`[26]` cần popup chưa nhận), BR-54 vs BR-55 (`[68]`, đã là Q-42). `[TTN6_53]` "n = 2" đúng BR-42; "ẩn icon ..., disable checkbox" ở nhóm hết trưởng đúng BR-41 (`NRTT:491`).

## 4. Hard gate (verify trên disk)

| Hard gate | Case nhóm A không `Chờ` | Phần `Chờ` / chưa phủ | Kết quả |
| --- | --- | --- | --- |
| **security-test** | `[06]`, `[07]`, `[08]` (DOM popup giới hạn mở lại, B13), `[11]` (kết quả muộn BR-12), `[15]`–`[17]`, `[19]`, `[20]`, `[24]`–`[27]`, `[29]`, `[30]`, `[40]`–`[42]` | Realtime: `[01]`–`[05]`, `[09]`, `[10]`, `[12]`, `[13]`, `[35]`–`[39]`, `[50]`–`[52]` `Chờ Q-06`; hình thức 403 `Chờ Q-05`; B: `[58]` (Back / cache) `ĐO & GHI`, `[62]` (phát lại request) Blocked Q-22 | **Đạt có điều kiện** — đúng GA-04 / GA-01 không duyệt; sign-off cần Q-05 + Q-06 đóng hoặc Hồng ghi nhận "oos" (TP `:585`). Số case khẳng định nhiều hơn plan dự kiến (plan ước ≈ 40 `Chờ`, thực 26) |
| **multi-tenant-isolation** | `[27]`, `[41]`, `[42]` (thu hồi Z2) | `[35]`–`[39]` `Chờ Q-06`; vế "Z1 không bị ảnh hưởng khi gỡ Z2" chỉ ở B `[61]`/`[65]` `ĐO & GHI` | **Đạt, có khe hở** — SF-4 |
| **data-integrity** | `[53]` (BR-42), `[54]`, `[55]` (không xóa khi ngắt kết nối trước Đồng ý), `[11]`, `[42]` | `[50]`–`[52]` `Chờ Q-06`; `[66]`, `[67]`, `[69]` B `ĐO & GHI` (Q-41, Q-17) | **Đạt** |
| **cross-service-e2e** | `[43]`–`[49]`, `[54]`, `[55]` (Z3 / Dev giả lập), `[28]`/`[29]` có kiểm app Zalo | `[28]` `Chờ Q-03`; chạy được cần Q-23 | **Đạt (thiết kế)**; thực thi phụ thuộc Q-23 |

## 5. Độ phủ P6 (đếm độc lập; chỉ case nhóm A không `Chờ`)

| Mục P6 sở hữu | Case khẳng định (nhóm A) | Chỉ `Chờ` | Ghi chú |
| --- | --- | --- | --- |
| AC-06 [1][2][3] | — | `[01]`, `[02]`, `[03]` (Q-06) | Ngoại lệ TP `:581` |
| AC-07 | `[06]` (vế tải lại) | `[04]` (Q-06 + Q-05), `[05]` (Q-06) | Phủ một phần |
| AC-08 | `[14]` (vế tải lại, số nhóm chung — B9) | `[13]` (Q-06 + Q-05) | Phủ một phần |
| AC-09 [1][2] | `[24]`, `[25]` (+ `[07]`) | `[31]`, `[32]` (Q-05, 403) | Phủ đủ hai nhánh |
| AC-24 | — | `[28]` (Q-03) | Ngoại lệ TP `:581` |
| AC-87 | `[41]`, `[42]` | `[35]`–`[38]` (Q-06) | Phủ một phần |
| AC-89 [1][2][3][4] | [1] `[15]`, [2] `[16]`, [3] `[17]` (+ `[20]`) | [4] `[18]` (Q-06); 403 `[21]`–`[23]` (Q-05) | Ba nhánh phủ, nhánh [4] `Chờ` |
| AC-92 [1][2][3] | `[43]`, `[44]`, `[45]` | — | Bắt buộc theo TP `:581` — đạt |
| BR-03 | **— (không case nào có BR-03 trong Trace ngoài `[28]`)** | `[28]` | **MF-1** |
| BR-04 | `[07]`, `[08]`, `[11]`, `[24]`, `[25]`, `[29]`, `[30]` | `[01]`–`[05]`, `[09]`, `[10]`, `[12]`, `[50]` | Đạt |
| BR-06 | `[06]`, `[14]`, `[19]`, `[20]`, `[26]`, `[27]`, `[40]`, `[41]` | `[04]`, `[13]`, `[18]`, `[35]`–`[39]`, `[51]`, `[52]` | Đạt (đủ ý 1, 2, 3, 4, 5, 6 ở mức có case) |
| BR-07 vế mất quyền | `[15]`, `[16]`, `[17]`, `[20]` | `[21]`, `[22]` | Đạt |
| BR-09 vế mất quyền | — | `[05]` (Q-06) | Realtime — chấp nhận |
| BR-12 vế ẩn kết quả | `[11]`, `[42]` | — | Đạt |
| BR-17 | `[24]`, `[25]`, `[26]`, `[27]`, `[40]` | `[31]`–`[34]` | Đạt |
| BR-18 vế mất quyền | `[17]`, `[19]` | `[23]` | Đạt |
| BR-22 vế mất quyền | `[29]` (Chấp nhận) | `[28]` (Kết bạn, Q-03) | Phủ một phần |
| BR-42 vế "không còn trong danh sách" | `[53]` | — (`[69]` B cho Đ-22) | Đạt (xem ghi nhận G-3) |
| BR-54 vế mất quyền xem | — | `[50]`, `[51]`, `[52]` (Q-06) | Realtime — chấp nhận |
| BR-55 | `[43]`–`[49]`, `[54]`, `[55]` | — | Đạt |
| TOAST-01 / 02 / 14 | 01: `[29]`, `[30]` (+ `[24]`, `[25]` theo nội dung); 02: `[15]`–`[17]`, `[19]`, `[26]`; 14: `[27]`, `[40]` | — | 3/3 |

**Tính coverage cho rubric.** Theo cách đếm của đợt 2: 8 AC P6 sở hữu, **6/8 = 75%** có case A không `Chờ` (nghiêm → acCoverage 3, total 79,3 → công thức ra `loop-back`). Loại 2 ngoại lệ Hồng cho phép ở TP `:581` (AC-06, AC-24 chỉ có `Chờ`; chúng vẫn có case viết đủ bước + dữ liệu như plan đòi) → **6/6 = 100% → acCoverage 5.** Tôi chấm theo tiền lệ đợt 2 (cùng phương pháp, nêu số nghiêm để orchestrator thấy). **Các mục này vẫn là "chưa phủ thật" tới khi Q-03 / Q-05 / Q-06 đóng**; AC-07 / 08 / 87 chỉ phủ vế tải lại / ẩn kết quả.

**Lớp case (nhóm A, không `Chờ`).** Hầu hết AC của P6 là kịch bản thu hồi (Negative) nên chỉ 1 lớp: AC-89 có Negative + Positive đối chứng (`[20]`) + Edge (`[18]`, `Chờ`); BR-55 có Negative + Positive (`[49]`); các AC còn lại chỉ Negative; Edge / Positive đối chứng nằm ở B (`[56]`, `[57]`, `[60]`, `[61]`, `[65]`, `[74]`) nên không tính. Giữ caseCompleteness 4 (tiền lệ đợt 2: 33/49 AC một lớp vẫn 4); **theo tỉ lệ nghiêm (6/8 AC một lớp) có thể chỉ 3 → total 85,3, vẫn pass.**

## 6. Ranh giới và trùng lặp

- **P6 ↔ P4 (B1a / B1c / B16 / B17):** `[TTN4_86]`/`[87]` (BR-54 chặn đóng / tải lại), AC-49[2] / 60 / 79 / 83 (khi click Đồng ý) **không bị viết lại** ở P6. `[TTN6_54]`/`[55]` (ngắt kết nối khi Xác nhận xóa mở **trước** Đồng ý) khác `[TTN4_91]`/`[92]` (Z3 đã ngắt **trước** khi mở popup). `[TTN6_53]` cùng cơ chế dựng với `[TTN4_32]` nhưng khẳng định khác (vế BR-42 "không còn trong danh sách"; P4 không có — Đ-22).
- **P6 ↔ P3 (B1b, B9):** `[TTN6_14]` / `[15]`–`[17]` chỉ kiểm "mở lại danh sách không còn nhóm, số giảm 1" (B9 giao P6); AC-82 / AC-91 / TOAST-15 / 16 không xuất hiện ở P6. `[TTN3_70]` đã chuyển A theo SF-1 đợt 2 — P6 không có ca "trạng thái kết bạn đổi từ app Zalo".
- **P6 ↔ P1 / P2:** popup giới hạn: P1 giữ nội dung chi tiết, `[TTN6_07]`/`[08]` chỉ kiểm luồng mở lại sau thu hồi + DOM (B13 giao P6). `[TTN6_49]` (BR-16 sau đóng cảnh báo) khác P2 (B2: TK đã ngắt **trước**). `[TTN6_29]` / `[59]` cùng thao tác Chấp nhận nhưng khác mục tiêu (đã nêu ở Điểm tự quyết 9).
- **HQ:** P1 `[TTN1_80]`–`[87]`, P2 `[TTN2_68]`–`[71]`, P5 `[TTN5_82]`–`[87]` đều **nhóm A** (Trace `— · § · HQ-n`); P6 đặt HQ-10 ở B — xem SF-3.
- **Trùng lặp toàn cục:** 0 cặp giữa P6 và P1–P5 (≥ 0,72).

## 7. Must-fix

| ID | Sev | Vị trí | Vấn đề | Cách sửa cụ thể | Ai sửa |
| --- | --- | --- | --- | --- | --- |
| **MF-1** | medium | P6 `:60` `[TTN6_24]`, `:61` `[25]`, `:63` `[27]` (Trace); `:186` (ma trận BR-03); `:280` (Điểm tự quyết 8) | **BR-03 (chủ sở hữu P6, TP `:204`) không có case nhóm A không `Chờ`:** Trace chính duy nhất ở `[28]` (`Chờ Q-03`). Rà hợp nhất 6 file: BR **51/52**, thiếu đúng BR-03. NRTT:455 có 3 câu thực thi được và đã có case khẳng định: (i) "kiểm tra lại tại thời điểm thao tác" → `[24]`, `[25]`, `[29]`, `[30]`; (ii) "Dùng quyền của user trên tài khoản Zalo đang liên kết" → `[27]`, `[41]`; (iii) "xử lý theo BR-04, BR-06 / BR-17" → `[24]`–`[27]`. Điểm tự quyết 8 của writer chỉ ra đúng hướng sửa | Thêm `BR-03` vào cột Trace: `[TTN6_24]` → `AC-09[1] · BR-03 · BR-17 · BR-04`; `[TTN6_25]` → `AC-09[2] · BR-03 · BR-17 · BR-04`; `[TTN6_27]` → `BR-03 · BR-17 · BR-06 · TOAST-14`. Cập nhật ma trận `:186` thành "Đã phủ ([TTN6_24], [25], [27]; vế Kết bạn `Chờ Q-03` ở [28])", sửa Điểm tự quyết 8 thành đã làm. Không đổi Expected, không đổi ID | writer P6 |
| **MF-2** | medium | P6 `:50` `[15]` bước 5, `:51` `[16]` bước 5, `:52` `[17]` bước 6, `:54` `[19]` bước 4, `:60` `[24]` bước 4, `:61` `[25]` bước 4, `:62` `[26]` bước 4, `:63` `[27]` bước 4; (`:39` `[05]` bước 5 — nhắc "Chờ Q-05" nhưng case là `Chờ Q-06`) | Ô Expected của 8 case **khẳng định** chứa chữ "Chờ Q-05" dưới dạng con trỏ "(trang 403 xem [TTN6_nn], Chờ Q-05)". TP `:167` và các review trước đếm `Chờ` bằng Grep cột Expected → ra **34** thay vì 26, và AC-09 ([24], [25]) + AC-89 ([15], [16], [17]) + BR-17 + BR-18 bị coi là không còn case khẳng định; người chạy lọc theo "Chờ" cũng sẽ bỏ nhầm. Hậu quả thật, không chỉ thẩm mỹ | Trong Expected của 8 case, đổi "(trang 403 xem [TTN6_21], Chờ Q-05)" → "(hình thức trang 403: xem [TTN6_21])" (tương tự cho [22], [23], [31]–[34]); giữ nguyên chữ "Chờ Q-05" chỉ ở các case thật sự `Chờ` ([21]–[23], [31]–[34]) và dòng 403 riêng trong [04], [13], [52]. Sau sửa Grep "Chờ Q-" trong Expected = 26 case A. Bảng Q-05 `:137` đã liệt kê đúng các con trỏ nên không cần sửa | writer P6 |

## 8. Trả lời 6 điểm writer nêu (+ trọng tâm)

| # | Điểm | Kết luận của reviewer |
| --- | --- | --- |
| 1 | AC-89[4] `[TTN6_18]` `Chờ Q-06` | **Hợp lệ, không phải lỗi; Hồng quyết.** Nhất quán TP `:152`, `:263`, INTAKE Đ-19 (AC-89 thuộc phạm vi Q-06) và `[TTN4_75]` (AC-83). Nhưng chữ spec đã rõ cả hai nơi (BR-06 ý 4 `NRTT:458` "không xử lý ngay, kiểm tra lại khi user click"; AC-89[4] `NRTT:619` "giữ nguyên tới khi A thao tác") và `[15]`–`[17]`, `[20]` (nhóm A) đã dựa đúng tiền đề này. Phương án (a) giữ `Chờ` (đúng chữ Hồng 02/12: "giao diện cập nhật realtime trước click" → `Chờ Q-06`); (b) chuyển A, Note "Chặn thực thi một phần" — khi đó AC-89 đủ 4 nhánh. Nghiêng (b) vì quan sát "popup không tự đổi" không cần cơ chế đẩy; nếu chọn (b) nên xét luôn `[TTN4_75]`/`[76]` cho nhất quán |
| 2 | AC-24 `[TTN6_28]` `Chờ Q-03` toàn case | **Đúng quyết định Hồng** (GA-03 không duyệt, TP `:242` liệt kê P6-CLICK AC-24; TP `:581` cho phép AC-24 chỉ `Chờ`) và cùng tiền lệ P2 `[TTN2_43]`–`[48]`. Ghi nhận: kết quả cuối của AC-24 (không tạo lời mời, đóng popup, TOAST-01) **không đổi** dù có hay không hộp xác nhận; chỉ số bước thao tác đổi. Muốn AC-24 vào nhóm A thì cần Hồng cho phép ngoại lệ hẹp cho GA-03 ("dừng ở lần click đầu, hộp xác nhận nếu có ghi lại"). Không sửa nếu Hồng không đổi |
| 3 | BR-03 chỉ Trace ở `[28]` | **Phải sửa — MF-1.** Thêm BR-03 vào Trace `[24]`, `[25]`, `[27]` (chữ BR-03 đã đối chiếu `NRTT:455`) |
| 4 | `[TTN6_53]` dựng vế BR-42 | **Chấp nhận** — Expected khớp NRTT:492 / :491 từng bước (TOAST-05 "Đã xóa khỏi 2 nhóm. 1 nhóm chưa xóa được."; G-X2 bỏ tick, ẩn icon ..., disable checkbox; giữ chế độ chọn nhiều; lượt 2 TOAST-04 n = 2, thoát chế độ chọn nhiều; số nhóm tick ở popup lượt 2 = 2). Ghi nhận G-3: dựng này kiểm "nhóm đã bị bỏ khỏi danh sách ở lượt trước không được tính vào {x} + {y} của lượt sau", không kiểm tình huống Đ-22 (nhóm biến mất khi popup xác nhận đang mở — đã ở B `[69]`); lượt 1 cần Z1 chuyển trưởng nhóm trên app Zalo (Q-21) — đã ghi "Chặn thực thi một phần" |
| 5 | HQ-10 `[TTN6_70]`–`[72]` nhóm B | **Một phần nên sửa — SF-3.** `[70]` (phân công lại) và `[71]` (gỡ chia sẻ Z2, vế ẩn sau tải lại) đã có đối trọng khẳng định ở A (`[06]`, `[41]`) nên để B cho vế thời gian "ngay lập tức" (G003 BR12) là hợp lý. Riêng `[72]` (G003 BR18 `:314`: thiếu quyền "Hiển thị cuộc hội thoại chưa gắn nhân sự" thì không thấy hội thoại chưa gán) **không có đối trọng ở A** và là chữ tài liệu hiện hành rõ ràng; P1 / P2 / P5 đặt mọi HQ ở nhóm A, TP `:589` đưa HQ-10 vào danh sách Blocking phải pass |
| 6 | "Mất quyền TK Zalo" = U-AD2 gỡ chia sẻ Z2 khỏi U-A | **Hợp lệ.** G002 (state "Đang hoạt động → Đã thu hồi" khi Admin bỏ tích nhân sự + Lưu; AF02; BR08 "thu hồi không lưu lịch sử") và G003 BR12 ("unassign khỏi TK → hội thoại ẩn khỏi danh sách") khớp TP §1.3 "Gỡ chia sẻ TK (G002)"; không phá Z1 / Z2. Cần bổ sung: SF-2 (U-E không được chia sẻ Z2 ở `[39]`/`[40]`) và SF-5 (dọn: kiểm hội thoại Z2–B2 còn gán U-A sau khi chia sẻ lại, vì G002 BR08 không lưu lịch sử) |

## 9. Điểm cần Hồng quyết (trước khi mở exit đợt 3)

1. **`[TTN6_18]` AC-89[4]:** giữ `Chờ Q-06` hay chuyển A (reviewer nghiêng chuyển A; xét cùng `[TTN4_75]`/`[76]`). Đổi số: P6 `Chờ` 26 → 25; AC-89 phủ đủ 4 nhánh.
2. **`[TTN6_28]` AC-24:** giữ `Chờ Q-03` toàn case (đúng GA-03), hay cho ngoại lệ hẹp để phần kết quả AC-24 vào nhóm A.
3. **Mức Q-40…Q-43:** reviewer đồng ý Q-40 và Q-43 không trọng yếu. **Q-41** (yêu cầu xóa đã gửi + toast kết quả khi popup đóng do mất quyền) và **Q-42** (BR-54 "không đóng được" mâu thuẫn BR-55 "đóng mọi popup") chạm hard gate data-integrity / cross-service: không chặn *viết* (case B `ĐO & GHI`) nhưng không có Pass / Fail cho tới khi BA trả lời — đề nghị Hồng xếp "không trọng yếu cho thiết kế, bắt buộc có trả lời trước sign-off" và gửi BA cùng Q-17 / Đ-23.
4. **HQ-10:** `[72]` (G003 BR18) sang nhóm A — chọn cách: (a) chuyển case sang A (phải đánh số lại B), hoặc (b) thêm một bước khẳng định vào `[TTN6_24]` ("tải lại → hội thoại Z1–KC6 không còn trong danh sách của U-HT, hội thoại đã gán U-HT còn", căn cứ NRTT:458 BR-06 ý 5 + G003 BR18) — rẻ hơn, không đổi ID.
5. **Chấp nhận số nghiêm của AC:** 6/8 = 75% (AC-06, AC-24 chỉ `Chờ`) là ngoại lệ đã cho phép ở TP `:581`; sign-off toàn feature vẫn cần Q-03 / Q-05 / Q-06 đóng hoặc Hồng ghi "oos".
6. **"Không có trong DOM"** ở `[TTN6_11]`/`[42]` (NRTT chỉ nói "ẩn kết quả" / "không xuất hiện"): giữ nhóm A vì hard gate security (nhất quán BR-02 ở `[TTN6_08]`), hay tách vế DOM sang `ĐO & GHI`.

## 10. Exit đợt 3 (TP `:581`)

| Điều kiện | Kết quả |
| --- | --- |
| 8 AC có case | **Đạt**: 8/8 có case; AC-06, AC-24 chỉ `Chờ` (ngoại lệ được phép); AC-92 (bắt buộc không `Chờ`) có 3 nhánh khẳng định |
| BR-03, 04, 06, 17, 55 + TOAST-01, 02, 14 có case | **Chưa đạt do BR-03** (MF-1); BR-04, 06, 17, 55 và TOAST-01 / 02 / 14 đạt |
| Mọi vế "mất quyền" của BR-07, 09, 12, 18 có case | **Đạt** (BR-07 `[15]`–`[17]`, `[20]`; BR-09 `[05]` `Chờ Q-06`; BR-12 `[11]`, `[42]`; BR-18 `[17]`, `[19]`) |
| qa-reviewer ≥ 85, ⑤ = 5, không finding thiếu evidence | **Đạt** (91,33; 5; 0 pass-without-evidence). Còn 2 must-fix medium chưa đóng |
| Rà ma trận BR → case hợp nhất 6 file | **Làm một phần bằng Trace** (mục 2): AC 90/90 có case, 82/90 khẳng định (8 ngoại lệ đã biết), BR 51/52 (BR-03). Chưa rà TOAST 11/11 theo Expected và từng nhánh của AC-15, 16, 36, 78 — việc của orchestrator / planner sau khi MF-1 đóng |
| Không vượt ranh giới B1…B19 | **Đạt** (mục 6) |
| (dừng cho Hồng) | Cần Hồng chốt mục 9 |

## 11. Should-fix

| ID | Sev | Vị trí | Vấn đề | Cách sửa cụ thể | Ai sửa |
| --- | --- | --- | --- | --- | --- |
| **SF-1** | medium | `:50` `[15]` bước 6, `:52` `[17]` bước 7 (so với `:51` `[16]` bước 6, `:60` `[24]` bước 5) | Sau bước có "trang 403" (Q-05 (a)/(b) thay vùng hội thoại), bước "Click avatar B6 tại header" ở `[15]` / `[17]` có thể không thực hiện được; `[16]` và `[24]` đã có bước quay lại, hai case này thì không → Expected bước 6 / 7 khẳng định nhưng tester chưa chắc chạy được | Thêm vào đầu bước 6 của `[15]` và bước 7 của `[17]`: "Mở lại hội thoại Z1–B6 nếu hội thoại không còn hiển thị (xem [TTN6_21] / Q-05)", giữ Expected | writer P6 |
| **SF-2** | medium | `:76` `[39]`, `:77` `[40]` bước 2; `:246` (Quy ước dữ liệu U-E) ; TP `:340` | Hai case chuyển hội thoại **Z2–B2** sang U-E, nhưng U-E "được chia sẻ Z1" (TP `:340`) — không chia sẻ Z2 → hệ thống có thể không cho gán; `[40]` là case khẳng định BR-06 ưu tiên TOAST-14 (security). Ngoài ra "trong cùng một lần thao tác" không thực hiện được (gỡ chia sẻ và phân công là hai màn hình) | Định nghĩa "U-E chia sẻ thêm Z2" ở Quy ước P6 (và bảng TP §3.2), hoặc gán sang U-QLN (đã chia sẻ Z1 + Z2). Sửa chữ bước 2: "lần lượt liên tiếp trong ≤ 5 s". `[40]` không phụ thuộc đồng thời (xét trạng thái tại lúc click) nên giữ Expected; `[39]` (`Chờ Q-06`) ghi thêm "hai thao tác không nguyên tử" | writer P6 |
| **SF-3** | medium–low | `:122`–`:124` `[70]`–`[72]`; TP `:589` | HQ-10 chỉ ở B; vế G003 BR18 (`[72]`) không có đối trọng A, trái tiền lệ HQ-1…9 ở A, và TP đưa HQ-10 vào Blocking pass | Chọn (a) hoặc (b) ở mục 9.4; `[70]`, `[71]` giữ B cho vế thời gian | Hồng → writer P6 |
| **SF-4** | low–medium | `:78` `[41]` bước 1, 4 | Hard gate multi-tenant: khẳng định "Z1 không bị ảnh hưởng khi gỡ Z2" chỉ ở B `[61]`. NRTT:458 BR-06 ý 1 nêu phạm vi "của tài khoản đó"; bước 1 của `[41]` đã ghi lại cả `Z1–F6` | Thêm vào Expected bước 4 của `[41]`: "hội thoại Z1–F6 vẫn còn trong danh sách"; `[61]` giữ B cho phần popup Z1 | writer P6 |
| **SF-5** | low | `:43` `[09]`, `:46` `[12]`, `:60` `[24]`, `:67` `[31]` (Precondition); `:63` `[27]`, `:72`–`:79` (Dọn) | (i) AC-09 yêu cầu "vẫn có quyền xem N1" nhưng Precondition không nói hội thoại nhóm G-T1 **gán U-HT**; nếu G-T1 chưa gán, gỡ quyền "Hiển thị chưa gắn nhân sự" làm U-HT mất cả N1. (ii) Dọn "chia sẻ lại Z2": G002 BR08 thu hồi không lưu lịch sử → có thể mất gán hội thoại Z2–B2 / G-Z2a / G-Z2b cho U-A | (i) Thêm "hội thoại nhóm G-T1 gán U-HT" vào Precondition của 4 case; (ii) Dọn: "sau khi chia sẻ lại Z2, kiểm Z2–B2 còn gán U-A, nếu mất thì gán lại" | writer P6 |
| **SF-6** | low | `:187`, `:188` (ma trận); `:55` `[20]` Nguồn; `:104` `[57]` Note; `:131` mục Câu hỏi | Ma trận BR-04 liệt kê `[50]` (`Chờ Q-06`) ở cột khẳng định; ma trận BR-06 ghi `[42]` (Trace BR-12) và bỏ `[19]` (Trace có BR-06); `[20]` trích "popup/Sidebar Nhóm chung" (nguyên văn "popup Nhóm chung/Sidebar Nhóm chung", NRTT:459); `[57]` có trong bảng Q-40 nhưng Note không nhắc Q-40; mục Câu hỏi `:132` tả "Q-05 ×7 … kèm dòng `Chờ Q-05` riêng trong 3 case" nên cập nhật sau MF-2 | Sửa 4 chỗ nhỏ; thêm "❓ Cần chốt: Q-40" vào Note `[57]` | writer P6 |

## 12. Ghi nhận (không sửa, hoặc chờ Hồng)

- **G-1** `[TTN6_18]`, `[28]`, HQ-10, Q-40…43: xem mục 8 / 9.
- **G-2** Đ-18: `[13]` (đóng ngay, `Chờ Q-06`) và `[19]`/`[26]` (cần popup chưa nhận thay đổi, khẳng định ở A) không thể cùng chạy trên một bản build trừ khi Dev dựng được "chưa nhận" (Q-23); writer đã ghi Q-06 (c) ở Note — nhất quán với INTAKE `:312`.
- **G-3** `[TTN6_53]`: kiểm đúng chữ BR-42 nhưng lượt 2 là popup mới nên chỉ bắt được lỗi "đếm cộng dồn"; tình huống Đ-22 nằm ở `[69]` (`ĐO & GHI`). Dùng 5 nhóm tiêu hao (RK-05).
- **G-4** Q-05 có 7 case riêng (`[21]`–`[23]`, `[31]`–`[34]`) cho cùng một câu hỏi; hợp lệ theo cách tách "kết quả khẳng định / hình thức 403", nhưng khi Q-05 đóng nên gộp.
- **G-5** `[TTN6_06]`/`[41]` bước 5 (kết quả tìm kiếm) và `[11]`/`[42]` ("không có trong DOM") mở rộng nhẹ chữ NRTT — chấp nhận vì hard gate security / multi-tenant (tiền lệ `[TTN2_*]`, BR-02 ở `[TTN6_08]`).
- **G-6** A nghiêng Negative (50/55) do bản chất thu hồi; Positive đối chiếu "thu hồi người / nhóm khác không đóng nhầm popup" ở B (`[61]`, `[65]`, `[74]`, `ĐO & GHI`) — có thể chuyển một ca sang A nếu Hồng muốn.
- **G-7** `[TTN6_19]` Note "[33] dùng chung" — `[33]` dựng từ popup Thông tin tài khoản chứ không phải Thông tin nhóm; chỉ khác bước đầu.
- **G-8** `[TTN6_52]` ghi "VIS: U-QLN được gán G-X1 và G-X3" chưa có mã VIS-; `[TTN6_51]` dùng G-X9 (có ở P4 / TP `:468`) nhưng không có trong bảng ký hiệu P6.
- **G-9** `[TTN6_39]` (`Chờ Q-06`): "mất cả hai cùng lúc" khó dựng nguyên tử; `[40]` robust (xét tại lúc click).
- **G-10** Điểm tự quyết 8 sẽ lỗi thời sau MF-1; Điểm tự quyết 11 đã ghi chưa kiểm được cách giả lập "mất quyền TK" — mục 8 #6 đã trả lời.

## 13. AC traceability (tóm tắt, nhóm A không `Chờ`)

- AC-06: — (chỉ `Chờ`: `[01]`, `[02]`, `[03]`) · AC-07: `[06]` (chỉ `Chờ`: `[04]`, `[05]`) · AC-08: `[14]` (chỉ `Chờ`: `[13]`) · AC-09: `[24]`, `[25]` (+ `[07]`) · AC-24: — (chỉ `Chờ`: `[28]`) · AC-87: `[41]`, `[42]` (chỉ `Chờ`: `[35]`–`[38]`) · AC-89: [1] `[15]`, [2] `[16]`, [3] `[17]` (+ `[20]`), [4] `Chờ` `[18]` · AC-92: [1] `[43]`, [2] `[44]`, [3] `[45]`.

## 14. Không kiểm chứng được

- Build và hành vi thực trên staging; Dev có công cụ chặn kênh đẩy / trễ phản hồi Zalo / DISCONNECTED có kiểm soát (Q-06, Q-23); Zalo có cho Z1 chuyển trưởng nhóm G-X2 cho TR và Gopany biết khi nào (Q-21); T_wait (độ trễ socket); Z2 / B2 / G-Z2a / G-Z2b đủ dữ liệu; hệ thống có cho gán hội thoại Z2 cho nhân sự chưa được chia sẻ Z2 (SF-2).
- Câu chữ popup Cảnh báo ngắt kết nối "hiện tại", tên nút "Đã hiểu" (Q-16); Figma, mức a11y (Q-25).
- Toàn bộ Expected của 76 case: đọc từng case ở P6 (3 lần đọc) nhưng chỉ đối chiếu chữ NRTT sâu cho mẫu rủi ro cao (liệt kê ở mục 3 ⑤); phần còn lại kiểm bằng script (số bước, mã Trace, dòng NRTT, chuỗi UI, `Chờ` / `ĐO & GHI`).
- Không rà đủ ma trận hợp nhất 6 file theo từng nhánh AC chia nhánh và TOAST theo Expected (chỉ theo Trace) — xem mục 10.
- Không chạy / chưa có test run: ② chấm theo evidence thiết kế và verify-on-disk.

## 15. Score

```yaml
status: warnings            # 0 critical/high; 2 must-fix medium (MF-1, MF-2); 6 should-fix; 10 ghi nhận
mode: design
featureId: "NR-THONG-TIN-TK-NHOM-CHUNG (đợt 3: P6)"
loopIteration: 0
score:
  antiHallucination:
    faithfulness: 5     # 55/55 case A trace thật, 0 out-of-spec; 149/149 dòng NRTT đúng; câu UI / toast nguyên văn; Chờ chép nguyên văn Q gốc
    attribution: 4      # trừ 1: 8 case khẳng định mang chữ "Chờ Q-05" trong Expected (MF-2), ma trận BR-04 / BR-06 lệch, [57] thiếu Q-40, 1 chuỗi trích diễn ý
    contradiction: 5    # không case nào trái chữ NRTT; Đ-18 / BR-54 vs BR-55 là căng của spec, đã ghi Q
    subtotal: 14
  quality:
    acCoverage: 5           # 6/6 AC sau khi loại 2 ngoại lệ TP :581 (AC-06, AC-24); nghiêm 6/8 = 75% -> 3 (total 79,3). BR 51/52 hợp nhất (BR-03, MF-1)
    caseCompleteness: 4     # AC P6 gần như chỉ lớp Negative (bản chất thu hồi); Positive / Edge đối chiếu ở B; nghiêm có thể 3 (total 85,3, vẫn pass)
    defectQuality: n/a      # design mode
    automationStability: n/a   # automationPresent: false
  total: 91                 # 40*(14/15) + 60*(avg(5,4)=4.5/5) = 37.33 + 54.00 = 91.33 -> 91
  gate: pass                # SCORING rule 1: 0 critical/high · rule 2: ⑤ = 5, 0 pass-without-evidence · rule 3: 91.33 >= 85
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # gate SCORING = pass; exit đợt 3 chỉ đóng khi MF-1 + MF-2 được writer sửa (sửa nhanh: Trace + wording) — orchestrator verify bằng Grep rồi mới ghi exit; SF-1, SF-2, SF-4, SF-5, SF-6 sửa cùng lượt; mục 9 chờ Hồng
```
