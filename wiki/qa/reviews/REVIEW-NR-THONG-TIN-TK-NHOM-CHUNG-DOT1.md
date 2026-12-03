# REVIEW — NR-THONG-TIN-TK-NHOM-CHUNG, đợt 1 (P1 + P3) (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-11-20 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design (chưa có test run / defect; không có automation) |
| Phạm vi chấm | **Chỉ P1 + P3** theo exit đợt 1 (TP `:414`). P2, P4, P5, P6 chưa viết theo quyết định của Hồng (case theo đợt): không trừ điểm, không tính AC của các phần đó vào mẫu số |
| Nguồn | `tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md` (633 dòng, `NRTT:<dòng>`). Spec "logic hiện tại" chỉ mở đúng dòng được trích: G032 (1) `:135`, `:138`, `:141`, `:142`; G008 `:113-118`; G002 `:141`, `:152`, `:229`; CRAV `:15-19`; DTNH-NR `:60` |
| Artifact | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P1.md` (297 dòng, 101 case), `…-P3.md` (296 dòng, 96 case), `wiki/qa/test-plans/TP-NR-THONG-TIN-TK-NHOM-CHUNG.md` (499 dòng), `wiki/qa/intake/INTAKE-NR-THONG-TIN-TK-NHOM-CHUNG.md` (643 dòng), `wiki/qa/features/NR-THONG-TIN-TK-NHOM-CHUNG/_brief-writer.md` (83 dòng) |
| Không FEAT spine | AC-source = BR / AC / TOAST / bảng 7.x của NRTT; không có contract §3 nên ⑤ chấm theo câu chữ NRTT và độ nhất quán intake ↔ plan ↔ brief ↔ case |
| Quyết định coi là đã chốt (Hồng 20/11) | high-risk, 4 hard gate, shift-left; GA-05/06/07 duyệt; GA-01/02/03/04/08 không chọn → `Chờ Q-05/02/03/06/04`; Q-02…Q-05 chặn viết, Q-06/Q-23 chặn thực thi; ngoại lệ B1a / B1b; Q-26…Q-31 mức "chờ Hồng chốt" |
| Rule đối chiếu | skill `qa-test-case-writing` (15 cột, nhóm A/B, Trace BR, Expected theo bước); `wiki/SCORING.md`; `agents/qa-reviewer.md` |

**Phạm vi đọc:**

- **Đọc toàn văn:** `agents/qa-reviewer.md`, `wiki/SCORING.md`, plan (499 dòng), brief writer, NRTT `:1-527` (scope, EP, UF-01…09, UI 6.1–6.9, bảng 7.1.1 / 7.1.2 / 7.2 / 7.3, BR-01…BR-55, TOAST), các AC của P1 + P3 (`:534-537`, `:544-548`, `:551-552`, `:561-577`, `:610-611`, `:614`, `:620-621`) cùng ghi chú AC `:530`. **Cả 197 case** đọc các ô Purpose, Category, Trace, Precondition, Steps, Data, Expected (script xác nhận không ô nào dài hơn đoạn đã in ra). Note thì đọc 350–700 ký tự đầu, phần còn lại kiểm bằng script. Đọc toàn văn cả phần cuối hai file: Câu hỏi, Thống kê, Ma trận, Điểm tự quyết, Lịch sử.
- **Lấy mẫu hoặc tra theo dòng:** intake (mục lục, §2.3, §10 GA, §11 Q-02 / Q-06, tiêu đề Q-01…Q-31); AC của P2 / P4 / P5 / P6 không đọc (ngoài phạm vi). Spec phụ chỉ mở dòng được trích.
- **Kiểm cơ học bằng script** (`scratchpad/rev-ttn/parse.py`, `check.py`, `cov.py`): 15 ô, ID, Category, Round, Trace, Expected theo bước, `ĐO & GHI`, `Chờ`, GA, Note, tham chiếu chéo, độ phủ AC / BR / TOAST, bảng Q, độ dài chuỗi tên biên. Có 169 trích dẫn `NRTT:n "…"` và 138 tham chiếu `NRTT:n <mã>`.

## 1. Kết luận

**Total 89/100 (88,67) · gate theo SCORING: pass · 0 must-fix critical/high · 2 must-fix medium · 9 should-fix · 4 nit.**
**Exit đợt 1 của plan (TP `:414`) điều kiện (5) "không must-fix / block" CHƯA đạt** khi MF-1 và MF-2 còn mở. Hai MF này cần Hồng quyết hướng trước, rồi writer sửa ở loop 1 (hoặc Hồng ghi nhận chấp nhận) trước khi mở đợt 2.

**Điểm mạnh** (đã kiểm trên disk):

- 197/197 case đúng template: 15 ô, ID liên tục, A trước B, `Todo ×3`, Error Code / Date / Tester trống, Expected đánh số khớp Steps.
- Trích dẫn NRTT đúng dòng: 165/169 trích nguyên văn khớp. 4 trích còn lại là diễn ý đúng nghĩa, chỉ khác dấu `/`, `→` hoặc dấu nháy. 138/138 tham chiếu `NRTT:n AC-xx / BR-xx / TOAST-xx / UF / EP` trỏ đúng dòng chứa mã.
- Câu chữ UI chép nguyên văn 32/32 lần xuất hiện: câu popup giới hạn ×8, "Không tìm thấy nhóm phù hợp" ×5, câu rỗng Nhóm chung ×4, "Chưa có ảnh nào được chia sẻ" ×3, TOAST-15 ×3, TOAST-16 ×1, placeholder ×8.
- Không case nào trace mã không tồn tại. Không case nào lấn sang P2 / P4 / P5 / P6.
- Ma trận 7.1.1 đủ 4 dòng × 6 vai × trạng thái hội thoại. Có kiểm Network / DOM cho popup giới hạn ở nhóm A ([TTN1_21]). Cô lập 2 TK Zalo có 6 case nhóm A.
- Bảng đếm, Thống kê và Ma trận của cả hai file khớp số đếm độc lập, 0 lệch.

**Điểm cần sửa:**

1. **MF-1:** các vế quy tắc an ninh / riêng tư có trong NR nhưng không có AC (BR-01 Hồ sơ KH / quyền mới, BR-02 ảnh không mở trình xem, BR-12 Hồ sơ KH – Ghi chú / chuyển nhanh / kết quả về muộn, BR-11 emoji / tên nhóm) chỉ nằm ở nhóm B dạng `ĐO & GHI`. Như vậy chúng không có tiêu chí Pass / Fail và không vào hard gate `security-test`.
2. **MF-2:** bốn case tên gợi nhớ một TK ([TTN1_24], [25], [26], [34]) khẳng định bằng đúng lập luận của GA-02, mà GA-02 Hồng đã không chọn. Brief cho phép làm vậy, nhưng plan `:72`, `:194`, `:414` ghi AC-18[2] là `Chờ Q-02`. Ba artifact phía trên vênh nhau, cần Hồng chốt.

## 2. Verify-on-disk (đếm độc lập bằng script, không tin số trong file)

| Kiểm | P1 | P3 | So với file |
| --- | --- | --- | --- |
| Số case / 15 ô / ID | 101 dòng `[TTN1_01]…[TTN1_101]` liên tục, 0 trùng, 101/101 đủ 15 ô; A `:35-119` (79), B `:127-148` (22) | 96 dòng `[TTN3_01]…[TTN3_96]` liên tục, 0 trùng, 96/96 đủ 15 ô; A `:34-116` (79), B `:125-142` (17) | Khớp Manual test, Thống kê, TP `:148`, `:414` |
| Category | A: Positive 43 · Negative 7 · Edge 18 · Security 11; B: Edge 8 · UI 9 · Security 4 · Performance 1 | A: Positive 33 · Negative 7 · Edge 35 · Security 4; B: Negative 2 · Edge 8 · UI 5 · Security 1 · Performance 1 | Khớp P1 `:174`, P3 `:162`; mọi giá trị hợp lệ |
| Nhóm plan (Note) | MO 8+1 · QX 14+2 · TEN 12+3 · DL 14+4 · AV 14+3 · DONG 9+1 · X 8+8 | DEM 16+1 · TAB 20 · DH 12+1 · CHIP 20 · CN 11 · X 0+15 | Khớp P1 `:181-190`, P3 `:171-178`; 197/197 có mã nhóm |
| Round / Error / Date / Tester | 101/101 `Todo ×3`; trống | 96/96 `Todo ×3`; trống | Đúng skill §2 |
| Trace BR | 0 trống; mã chỉ thuộc BR-01/02/08/09/10/11/12/14/15/20, AC P1, `—`, `(liên quan)`, `N/A — QA bổ sung` | 0 trống; mã chỉ thuộc BR-07/08/11/26…34/46, AC P3, TOAST-15/16, `—`, `(liên quan)`, `N/A` | 0 `no-such-ac` |
| Expected theo bước | 0 lệch (mọi số trong Expected có trong Steps; mọi case có số) | 0 lệch | Đúng quy ước 2026-10-15 |
| `ĐO & GHI` | A 0 · B 22/22 | A 0 trong Expected (chỉ nhắc chéo ở Note [TTN3_49], [72]) · B 17/17 | Đúng |
| `Chờ Q-nn` | A 2: [TTN1_27], [28] (Q-02, chép (a)/(b) nguyên văn intake `:442`) | A 1: [TTN3_65] (Q-06) | Khớp P1 `:176`, P3 `:163`, TP `:216-217` |
| Chặn thực thi | 16 (A 12 / B 4) | 12 (A 9 / B 3; [TTN3_76] viết chữ thường "chặn thực thi một phần") | Khớp P1 `:190`, P3 `:165`, `:178` |
| `❓ Cần chốt` | A 2 · B 13 | A 1 · B 1 | Khớp P1 `:176` |
| Bảng Q ↔ case | 13/13 hàng khớp tuyệt đối | Q-30 liệt [TTN3_16], [80] nhưng hai case không nhắc Q-30; Q-28 liệt [43], Q-29 liệt [73] mà case không nhắc (SF-8) | — |
| Tham chiếu chéo | 0 tham chiếu hỏng | 0 hỏng; 7 tham chiếu tiến (vd [TTN3_10] → [76]–[78]) đều là phụ thuộc thứ tự dữ liệu, có ghi ở Note và TP `:350` | — |
| Chuỗi biên (NFC) | TEN-24/25/26 = 24/25/26 ký tự; TEN-25V/26V = 25/26 ký tự (34/35 bytes); TEN-EMO-25/26 = 25/26; GN-40 = 40; 25 ký tự đầu GN-40 = "QA-TTN GN-BonMuoiKyTu-Kha" đúng [TTN1_34]; TEN-25P = 25 ký tự nhưng có **4** khoảng trắng (Data ghi 5, nit) | G-TENDAI = 37 ký tự, 25 ký tự đầu = "QA-TTN Hội khách thân thi" đúng [TTN3_30] | — |
| Nội dung nhạy cảm | Ca ký tự đặc biệt mô tả bằng lời ([TTN3_36]); không có chuỗi tấn công nguyên dạng | | Đúng brief |

## 3. Anti-hallucination

- **① Trace thật:** 158/158 case nhóm A trỏ BR / AC / mục có thật. Case dựa trên UF hoặc mục UI mà không có BR ghi `— · UF-01.8 · §6 note`, `— · AC-xx · <mục>`, đúng skill §3.5. 39/39 case nhóm B có `(liên quan)` hoặc `N/A — QA bổ sung`, kèm `Lý do thêm`.
- **Hành vi trong Expected có nguồn:** đã đối chiếu từng nhóm.
  - Thành phần popup đầy đủ / giới hạn: NRTT `:251`, `:454`, `:536`.
  - Ma trận 7.1.1: `:390-395`. Popup của chính TK: `:466`, `:565`.
  - Cắt tên 25 ký tự và tooltip: `:463`, `:552`. Ngày sinh `dd/mm/yyyy` / `dd/mm` / `••/••/••••`: `:444-447`.
  - Ảnh/Video 3 mục + ô mũi tên, trình xem chỉ có Phóng to / Thu nhỏ: `:465`, `:562-563`. AC-78[1]: `:611`.
  - Đếm và sắp nhóm chung: `:476-477`, `:566`. Theo TK: `:567`. Tab: `:478`, `:568`. Chuẩn hóa từ khóa: `:480`, `:570`.
  - Chip: `:482`, `:572`. Sidebar: `:298-306`, `:573-577`. "Giữ nguyên tới khi mở lại": `:484`, `:614`. Dòng cũ + TOAST-15 / 16: `:459`, `:523-524`, `:621`.
  - Hồi quy: Sidebar Thành viên G008 `:113-118`; trình xem ảnh hội thoại CRAV `:15`; icon sửa tên DTNH-NR `:60`. Đều đúng nguồn.
- **Điểm còn mở không bị tự chọn cách hiểu:**
  - Q-26, Q-27, Q-28 (phần BR-08 dòng đã cuộn tới) và Q-29, Q-30 được để ở nhóm B hoặc không assert.
  - [TTN3_65] chỉ để `Chờ Q-06` cho phần thời điểm, đúng GA-04 không chọn.
  - Kết bạn ở AC-44 dựng bằng app Zalo, nên không dùng GA-03.
  - Không case nào assert trang 403 (GA-01) hay link (GA-08).
- **Trừ ① (MF-2):** [TTN1_24], [25], [26], [34] ghi ở Note "Không `Chờ Q-02`: chỉ một TK liên quan, NR … và G032 … cho cùng kết quả quan sát". Đây chính là nội dung GA-02 mà Hồng không chọn (intake `:422`: "case chỉ có một TK liên quan dùng kỳ vọng chung của NR và G032").
- **⑤:** không case nào trái chữ NRTT. Vênh chỉ có giữa các artifact phía trên (plan ↔ brief ↔ case, MF-2 và SF-4). Theo tiền lệ các review trước, loại vênh này xếp should-fix, ⑤ giữ 5.

## 4. Độ phủ đợt 1 (đếm độc lập, chỉ AC / BR / TOAST plan giao cho P1, P3)

| Phần | Mục được giao (TP `:153-162`, `:414`) | Có case nhóm A không `Chờ` | Ghi chú |
| --- | --- | --- | --- |
| P1 · AC | AC-01, 02, 03, 04, 18, 19, 28, 29, 30, 31, 32, 77 + AC-15[2], AC-78[1] (14) | **14/14** | AC-18: [1] có [TTN1_23]. [2] chỉ có [TTN1_24] không Chờ, mà case này đang vướng MF-2. Nếu chuyển [24] sang Chờ thì AC-18 thành phủ một phần nhưng **vẫn đạt điều kiện (1)** |
| P1 · BR | BR-01, 02, 10, 11, 12, 14, 15 (7) | **7/7** | Vế BR-01 / 02 / 11 / 12 không có AC chỉ nằm ở B (MF-1) |
| P1 · bảng | 7.1.1 #1–#4 + ghi chú; 7.2 #1–#4; 7.3 #1–#4 | đủ dòng | 7.3#2 vế "Giới thiệu / Giới tính bị che" chưa có case (SF-6) |
| P3 · AC | AC-11, 12, 13, 33, 34, 35, 37, 38, 39, 40, 41, 43, 44, 82, 90, 91 + AC-36[1][2] (18) | **18/18** | AC-44 phủ một phần: vế ẩn chip là [TTN3_65] `Chờ Q-06`; vế quay lại và chuyển hội thoại là [66], [67] |
| P3 · BR | BR-08, 26, 27, 28, 29, 30, 32, 33, 34, 46 (10) (+ BR-07 vế dòng cũ) | **10/10** (+ BR-07: 4 case) | BR-08 vế "số nhóm = 0 khi quay lại" chưa có case (SF-7) |
| P3 · TOAST / bảng | TOAST-15, TOAST-16; 7.2#8 | 15: 3 case · 16: 1 case · 7.2#8 vế chưa xác định: [TTN3_16] | 7.2#8 vế lấy thất bại chỉ ở B ([TTN3_80]) |

`coverage% = 32/32 mục AC giao cho đợt 1 có ≥ 1 case nhóm A không Chờ = 100%`, nên acCoverage = 5. Ma trận AC → case (P1 `:210-225`, P3 `:203-221`) khớp script, 0 lệch. Chỉ có nhãn "AC-18 Đã phủ" ở P1 `:217` mâu thuẫn TP `:150`, `:414` ("[2] `Chờ Q-02`"), xem MF-2.

**Lớp case (nhóm A, không Chờ).** Theo nhóm thì đủ Happy / Edge / Error trừ P1-MO và P1-X (chỉ Positive, Negative nằm ở P1-QX) và P3-DH (Positive + Edge). Theo từng AC thì nhiều AC chỉ có một lớp: AC-01, 02, 15[2], 18, 30, 32, 77, 12, 13, 35, 38, 41, 43, 91 chỉ có Positive; AC-19, 44, 78[1], 90 chỉ có Edge. Phần lớn là AC một kịch bản, nên không xếp must-fix. Các lỗ đáng kể nêu ở MF-1, SF-1, SF-2.

## 5. Trọng tâm high-risk

**5.1 Ma trận 7.1.1** (decision table, dựng lại từ case):

| Vai | Gán người khác (chỉ U-E) | Gán cho user / A+E | Chưa gán | Chưa có hội thoại |
| --- | --- | --- | --- | --- |
| U-AD | [15] đầy đủ | — | [15] đầy đủ | [15] đầy đủ |
| U-QLTK | [16] đầy đủ | — | [16] | [16] |
| U-PCKH | [17] đầy đủ (GA-05, Blocked nếu chưa cấp) | — | [17] | [17] |
| U-HT | [13] **giới hạn** | — | [12], [19] đầy đủ | [03]–[06] đầy đủ |
| U-A | [09], [10], [21] giới hạn | [01], [02], [23]… đầy đủ | [11] giới hạn | [14] giới hạn |
| U-E | — | [18] đầy đủ (chỉ E và A+E) | — | — |
| TK nơi mở (ghi chú `:386`) | [22] cùng E2: Z1 giới hạn / Z2 đầy đủ | | | |
| TK đã ngắt kết nối | [71] giới hạn, [69] / [70] đầy đủ | | | |

Đủ 4 dòng × 6 vai plan liệt kê × 5 trạng thái, có kiểm tầng dữ liệu (Network + DOM ở [TTN1_21], nhóm A, có HAR).

Còn hở:

- **(a)** không có vai **U-QLN** (chỉ có quyền Quản lý nhóm). Đây là quyền "nặng" nhưng không nằm ở dòng 1 nên phải ra popup giới hạn. Là negative an ninh dễ bị Dev nhầm (SF-1).
- **(b)** kiểm Network / DOM mới làm cho 1 trong 3 nhánh của dòng 4 (E1 gán người khác). KC (chưa gán) và D (chưa có) có thể đi đường lấy dữ liệu khác (SF-2).
- **(c)** popup giới hạn có ảnh bìa / avatar không mở trình xem (BR-02) chỉ ở B (MF-1).

**5.2 Cô lập 2 TK Zalo** (BR-12, AC-34):

- [TTN1_22]: quyền xét theo TK nơi mở.
- [TTN1_46]: dữ liệu bị che / không bị che theo từng TK.
- [TTN1_47]: giữ TK qua popup mở tiếp.
- [TTN3_06], [07], [08]: AC-34 qua dòng, chip và header Sidebar.
- [TTN1_27], [28]: tên gợi nhớ 2 TK, `Chờ Q-02`.

Tất cả là nhóm A, Category Security, có evidence ghi TK liên kết. Hở: chuỗi "Thông tin nhóm của nhóm Z2 → popup TK → Nhóm chung" phải đếm nhóm của Z2 (BR-12 × BR-26). [TTN1_47] ghi "số chấm ở P3", nhưng P3 chỉ mở từ hội thoại cá nhân (SF-5).

**5.3 Dữ liệu riêng tư 7.3:**

- 4 trạng thái × trường có [TTN1_35]–[39] và [TTN1_49]–[53].
- Không lấy được → ẩn, không hiện dạng bị che: [39], [53].
- Không dùng Hồ sơ KH / Ghi chú để điền ([TTN1_86]) chỉ là B ĐO & GHI (MF-1).
- 7.3#2 với Giới thiệu / Giới tính chưa có (SF-6).

## 6. Đánh giá quy ước "vế BR không có AC → nhóm B (ĐO & GHI)"

Quy ước lấy từ TP `:17` và `:40`. Intake §2.3 (`:227`) chỉ nói "case ghi Trace theo BR hoặc mục", **không** nói phải là nhóm B. Writer làm đúng plan và đã tự nêu điểm này (P1 `:282` #1, P3 `:289` #14).

Tuy vậy quy ước này **không hợp lý** cho lane high-risk:

1. **Trái skill.** Skill `qa-test-case-writing` §3 coi nhóm A là "theo requirement". BR có trong NR Approved là requirement dù không có AC. Nhóm B dành cho case ngoài tài liệu (§3.6).
2. **Áp không đồng đều.** Quy tắc chỉ có ở UF / UI được giữ ở A: UF-01.8 [TTN1_63]–[66], [TTN3_48]; §6.1#2 [TTN1_41]; BR-14 nút đóng [TTN1_60]; §6.4 `:299` [TTN3_68]. Trong khi đó vế BR rõ ràng, kiểm được lại bị đưa xuống B.
3. **Mất tiêu chí Pass / Fail cho quy tắc an ninh.** Các vế bị ảnh hưởng: BR-01 "không tạo Hồ sơ KH, không cấp quyền truy cập mới" ([TTN1_80]); BR-02 "ảnh bìa / avatar popup giới hạn không mở trình xem" ([TTN1_81]); BR-12 "không dùng Hồ sơ KH, Ghi chú nội bộ", "dữ liệu người trước không hiển thị ở người sau", "ẩn kết quả về sau khi đóng" ([TTN1_86], [87], [88]). Theo exit sign-off (TP `:420`), hard gate `security-test` chỉ tính case nhóm A không Chờ, nên các vế này sẽ không bao giờ chặn sign-off dù sai.
4. **Vế BR-11 bị đưa xuống B tuy NR quy định tất định.** BR-11 nói rõ "tính cả … ký tự đặc biệt và emoji" ([TTN1_83]). Áp cho tên nhóm thì có cả NRTT `:290` §6.3#4 và `:463` ([TTN3_82], [83]).
5. **Sẽ vỡ ở đợt 2.** TP `:422` (hard gate `data-integrity`) đòi BR-44 "giữ phân công / Hồ sơ KH / trưởng nhóm" phải pass, trong khi TP `:40` xếp đúng vế đó vào B. BR-06 ưu tiên TOAST-14 (P6), BR-51 (P5), BR-41 vế giải tán (P4), BR-54 (P4) cũng gặp tình huống tương tự.

**Đề xuất:** giữ nhóm B cho vế thật sự chưa rõ (Q còn mở) hoặc chỉ đo được (thứ tự hiển thị [TTN1_89], video [TTN1_90] theo GA-07, trạng thái lỗi "hiện tại" [TTN3_80] phần hình thức, [TTN3_81] Q-28). Chuyển sang **nhóm A** (Trace `BR-xx · <mục>`, Expected khẳng định theo chữ NR, các case đã ghi sẵn câu "đối chiếu BR"): [TTN1_80], [81], [83], [86], [87], [88] (Blocked Q-23), [TTN3_82], [83], và phần "không số / không (0) / không chip" của [TTN3_80]. Sửa TP §1.1 `:40` thành "vế BR không có AC → nhóm A nếu kiểm được theo chữ NR; nhóm B nếu phụ thuộc Q chưa trả lời", và áp đồng nhất cho đợt 2–3.

## 7. Ranh giới B1…B15 và trùng lặp P1 ↔ P3

- **P1:**
  - Không có case mất quyền / ngắt kết nối giữa chừng (B1).
  - AC-78[1] đặt ở P1 đúng B2. Click icon tên gợi nhớ khi ngắt kết nối để cho P2 ([TTN1_69] Note).
  - Nhóm chung chỉ chấm có / không ([TTN1_47]).
  - Thông tin nhóm / Danh sách thành viên chỉ dùng làm lối vào và để quay lại (B4).
  - Có HQ-1/2/3/4/7 (B12).
  - [TTN1_25] trace thêm BR-20 nhưng chỉ chấm hiển thị, đã ghi ranh giới. Chấp nhận.
- **P3:**
  - Thông tin nhóm chỉ kiểm mở / đóng / quay lại (B3): [TTN3_39], [40], [57], [59]–[61], [66].
  - Không có TOAST-02 / 403. AC-82, AC-91, TOAST-15 / 16 đúng B1b. Không có icon `...` hay chọn nhiều (P4).
  - Dẫn chiếu BR-11 ≤ 2 case, dùng TEN-26 (B5).
  - Hồi quy duy nhất `:299` đúng B12. Cách thu hồi quyền nhóm là bỏ phân công (gỡ chia sẻ TK để cho P6, P3 `:283` #8).
- **Trùng lặp:** không có case trùng giữa P1 và P3. BR-08 ở P1 là chuỗi popup TK / thành viên, ở P3 là chuỗi Nhóm chung. Dòng Nhóm chung trên popup giới hạn chỉ viết ở P1 (P3 `:287` #12).

## 8. Must-fix

| ID | Sev | Vị trí | Vấn đề + trích nguồn | Đề xuất | Ai sửa | Metric / category |
| --- | --- | --- | --- | --- | --- | --- |
| MF-1 | medium | P1 `:127` [TTN1_80], `:128` [81], `:130` [83], `:133` [86], `:134` [87], `:135` [88]; P3 `:127` [TTN3_82], `:128` [83], `:125` [80] (phần không số / không chip); TP `:40` | Vế BR có trong NR nhưng không có AC bị đặt ở nhóm B, Expected dạng `ĐO & GHI (đối chiếu BR-xx …)`, tức không có tiêu chí Pass / Fail. Các vế: BR-01 (NRTT:453), BR-02 (:454), BR-11 (:463, :290), BR-12 (:464), 7.2#8 (:434). Trong đó BR-01, BR-02, BR-12 thuộc hard gate `security-test` mà exit sign-off chỉ tính case nhóm A (TP `:420`). Ma trận P1 `:198`, `:199`, `:204` đã ghi chú "chỉ ở nhóm B", tức minh bạch nhưng vẫn để lỗ | Hồng chốt hướng ở §6. Sau đó planner sửa TP §1.1 `:40` (và TP `:422` cho đợt 2), writer chuyển các case trên sang nhóm A với Expected khẳng định đúng chữ NRTT (giữ Blocked Q-23 cho [88]; [80] chỉ khẳng định "không số / không Nhóm chung (0) / không chip"). Đánh số lại theo quy ước "A trước B" và ghi ID-MAP | Hồng → planner + writer | quality-caseCompleteness · missing-case-class (pass criteria ở B) |
| MF-2 | medium | P1 `:60` [TTN1_24], `:61` [25], `:62` [26], `:70` [34]; ma trận P1 `:217`; Điểm tự quyết P1 `:283` #2; TP `:72`, `:194`, `:414`; intake `:422`; brief `_brief-writer.md` (mục Quyết định, ý tên gợi nhớ) | Note các case ghi "Không `Chờ Q-02`: chỉ một TK liên quan, NR … và G032 … cho cùng kết quả quan sát". Đây đúng là nội dung GA-02 đã bị bác (intake `:422`). Plan ghi "Mọi ca lưu / hiển thị tên gợi nhớ (kể cả 1 TK) → `Chờ Q-02`" (TP `:194`) và exit đợt 1 "AC-18 phủ một phần ([2] `Chờ Q-02`)" (TP `:414`). Brief lại cho phép khẳng định khi kết quả quan sát như nhau. Writer làm đúng brief (brief ghi "brief thắng plan"), nên lỗi nằm ở chỗ quyết định bị ghi hai cách. Kết luận Expected vẫn đúng chữ NR / G032 (một TK thì hai mô hình cho cùng kết quả) | Hồng chọn một hướng. **(a) Theo plan:** đổi Expected tên ở [24], [25], [26], [34] thành `Chờ Q-02` kèm phương án; AC-18 thành "phủ một phần" (vẫn có [TTN1_23] cho [1]); P1 ma trận `:202`, `:217` và Thống kê sửa theo. **(b) Theo brief:** ghi ngoại lệ vào intake §10 GA-02 và TP `:72`, `:194`, `:208`, `:414` ("1 TK, kết quả quan sát trùng → khẳng định"). Đợt 2 (P2-GN) sẽ gặp lại đúng câu hỏi này nên cần chốt trước | Hồng → writer hoặc planner | ①-faithfulness / ②-attribution · decision-conflict (GA bị bác) |

Không có must-fix critical / high.

## 9. Should-fix

| ID | Sev | Vị trí | Vấn đề | Đề xuất | Ai sửa |
| --- | --- | --- | --- | --- | --- |
| SF-1 | medium | P1-QX `:44-57`; TP `:71`, `:284` | Ma trận 7.1.1 không có vai **U-QLN** (chỉ có quyền Quản lý nhóm, được chia sẻ Z1). NRTT `:390` dòng 1 không có Quản lý nhóm, và `:530` liệt Quản lý nhóm là quyền riêng, nên với hội thoại cá nhân gán người khác / chưa gán / chưa có thì U-QLN phải ra popup giới hạn. Đây là negative an ninh dễ nhầm vì Quản lý nhóm là quyền quản trị | Thêm 1 case Security nhóm A cho U-QLN × {E1, KC, D} → popup giới hạn (dạng [TTN1_15]) | writer |
| SF-2 | medium | P1 `:56` [TTN1_21] | Kiểm Network / DOM của popup giới hạn mới làm với E1 (gán người khác). Hai nhánh còn lại của 7.1.1#4 là KC (chưa gán, không quyền dòng 3) và D (chưa có hội thoại) | Lặp bước 2–5 cho KC và D, hoặc thêm 2 case. Không cần Dev vì cách tìm chuỗi trên toàn bộ response đã chạy được | writer |
| SF-3 | low–medium | P3 `:138` [TTN3_92] | Tầng dữ liệu của AC-36[2] để ở B và chặn bởi Q-22. P1 [TTN1_21] cho thấy tìm chuỗi trên mọi response / DOM làm được không cần Dev, và TP `:183` (B13) giao kiểm tầng dữ liệu AC-36[2] cho P3 | Đưa phần "không response / DOM nào chứa tên G-C1…G-C5" lên nhóm A (Security). Phần xác định request giữ chặn Q-22 | writer |
| SF-4 | low | TP `:357` vs P3 `:101` [TTN3_65] | TP `:357` vẫn ghi "T_wait vẫn dùng cho kết bạn / trạng thái đổi từ app Zalo (AC-27, AC-44)", trong khi [TTN3_65] đã `Chờ Q-06` theo GA-04 bị bác, và TP `:216` cũng đã ghi nhận điều đó | Sửa TP `:357` cho thống nhất. Chốt trước đợt 2 vì AC-27 (P2) gặp lại đúng chỗ này | planner |
| SF-5 | low | P1 `:84` [TTN1_47]; P3 `:40-41` [TTN3_06], [07] | BR-12 "giữ cùng tài khoản qua các popup mở tiếp theo" × BR-26: popup TK mở từ Thông tin nhóm của nhóm Z2, sau đó vào Nhóm chung, thì số và danh sách phải theo Z2. [TTN1_47] để phần này cho P3, nhưng P3 chỉ mở từ hội thoại cá nhân | Thêm 1 case P3-DEM (Security, multi-tenant): chuỗi G-Z2a → Thông tin nhóm → B → Nhóm chung phải ra "Nhóm chung (2)", chỉ G-Z2a, G-Z2b | writer |
| SF-6 | low | P1 `:74` [TTN1_37] | 7.3#2 với Giới thiệu / Giới tính bị che thì không hiển thị dòng (NRTT `:445`). B-CHE chỉ ẩn SĐT và ngày sinh nên vế này chưa có case | Cho B-CHE ẩn thêm giới tính với người lạ, rồi assert không có dòng Giới tính (Blocked Q-08 như [37]) | writer |
| SF-7 | low | P3 `:186` (ma trận BR-08), `:284` #9 | BR-08 vế "Số nhóm được phép xem bằng 0 khi quay lại → trạng thái rỗng" (NRTT `:460`) chưa có case riêng. Writer đã tự nêu | Thêm 1 case: B0' chỉ có 1 nhóm chung, B rời nhóm lúc Thông tin nhóm đang mở rồi quay lại. Có thể gộp với kết quả của Q-28 | writer |
| SF-8 | low | P3 `:149-153` (bảng Q); [TTN3_16] `:49`, [80] `:125`, [43] `:78`, [73] `:110` | Bảng Q liệt Q-30 cho [TTN3_16], [80], Q-28 cho [43], Q-29 cho [73], nhưng Note các case đó không nhắc Q tương ứng (lượt gán số chính thức chỉ chạm [72], [73], [81], [96] — P3 `:296`) | Thêm `❓ Cần chốt: Q-30` vào Note [16], [80]; `Q-28` vào [43]; `Q-29` vào [73] (hoặc bỏ khỏi bảng Q) | writer |
| SF-9 | low | P1 `:127-148` (B, 22 case); P3 `:125-142` (B, 17 case); P3 `:130-142` [TTN3_84]–[96] | Note nhóm B thiếu dòng `Ưu tiên` (39/39). 13 case P3 [84]–[96] thiếu dòng `Nguồn` (skill §2, cột Note) | Bổ sung `Ưu tiên: P2/P3`, và `Nguồn: TP §… / NRTT:…` cho [84]–[96] | writer |

**Ghi nhận cho Hồng (không phải lỗi case):** Q-28 có thể đóng nhanh. AC-11[3] (NRTT `:544`) yêu cầu quay lại từ Thông tin nhóm phải phản ánh dữ liệu hiện tại (tab Nhóm của tôi biến mất), tức là đã ngầm chọn phương án (a) của Q-28. Writer cũng đã khẳng định [TTN3_43] theo AC này. Q-26, Q-27, Q-29, Q-30, Q-31: đồng ý đề xuất "không trọng yếu" của writer.

## 10. Nit

- [TTN1_32] `:68` Data ghi "gồm 5 khoảng trắng" nhưng TEN-25P chỉ có 4. Tổng 25 ký tự vẫn đúng.
- [TTN1_77] `:117` badge vai trò ghi "(Trưởng nhóm / trống)", trong khi G008 `:117` là "Trưởng nhóm / Phó nhóm / trống".
- Bốn trích dẫn diễn ý không nguyên văn trong dấu ngoặc kép ([TTN1_03] `:392`, [21] `:453`, [31] `:463`, [63] `:102`): đúng nghĩa nhưng khác ký hiệu `/`, `→`, `'...'`. Nên chép đúng chữ hoặc bỏ ngoặc kép.
- [TTN3_76] `:113` ghi "chặn thực thi một phần" chữ thường, các case khác viết "Chặn thực thi". Nên viết thống nhất để script đếm đúng.

## 11. AC traceability (tóm tắt)

- **P1:**
  - AC-01 (2) · AC-02 (5) · AC-03 (3) · AC-04 (2) · AC-15[2] (1).
  - AC-18: [1] 1 case; [2] 1 case không Chờ, xem MF-2; 2 case `Chờ Q-02`.
  - AC-19 (6) · AC-28 (5) · AC-29 (7) · AC-30 (4) · AC-31 (1) · AC-32 (1) · AC-77 (2) · AC-78[1] (1).
  - BR-01 (18) · BR-02 (8) · BR-10 (5 + 2 Chờ) · BR-11 (6) · BR-12 (4 + 2 Chờ) · BR-14 (13) · BR-15 (3).
- **P3:**
  - AC-11 (3) · AC-12 (3) · AC-13 (3) · AC-33 (2) · AC-34 (2) · AC-35 (2) · AC-36[1] (1) · [2] (1).
  - AC-37 (6) · AC-38 (1) · AC-39 (3) · AC-40 (3) · AC-41 (3) · AC-43 (1) · AC-44 (2 + 1 Chờ Q-06) · AC-82 (3) · AC-90 (1) · AC-91 (3).
  - BR-07 (4) · BR-08 (13) · BR-26 (5) · BR-27 (8) · BR-28 (4) · BR-29 (1) · BR-30 (16) · BR-32 (4) · BR-33 (5 + 1 Chờ) · BR-34 (8) · BR-46 (3).
  - TOAST-15 (3) · TOAST-16 (1).
- Không mục nào của đợt 1 chỉ có case `Chờ`.

## 12. Không kiểm chứng được

- Build và hành vi thực trên staging.
- Zalo có trả dạng "bị che" không (Q-08, GA-06).
- Cách cấp quyền Phân công khách hàng (Q-07).
- Zalo có cho đặt tên nhóm G-TEN26 và tên có khoảng trắng liên tiếp không ([TTN3_28]).
- Thời điểm đồng bộ thành viên / trưởng nhóm (Q-21), là điểm chờ của [TTN3_20], [43], [75]–[79], [81].
- Figma (Q-25).
- Nội dung "Sidebar Thành viên / nhãn Người lạ / trang 403" (không có trong `tailieu/`).
- AC của P2 / P4 / P5 / P6 không đọc (ngoài phạm vi đợt 1).
- Case cũ trong danh sách cấm đọc.

## 13. Score

```yaml
status: warnings            # 0 critical/high; 2 must-fix medium (MF-1, MF-2); 9 should-fix; 4 nit
mode: design
featureId: "NR-THONG-TIN-TK-NHOM-CHUNG (đợt 1: P1 + P3)"
loopIteration: 0
score:
  antiHallucination:
    faithfulness: 4     # 158/158 case A trace thật, 0 no-such-ac, 0 out-of-spec; 165/169 trích nguyên văn khớp + 4 diễn ý đúng; câu UI 32/32 nguyên văn; trừ 1 vì [TTN1_24]/[25]/[26]/[34] khẳng định bằng lập luận của GA-02 (Hồng không chọn) — MF-2
    attribution: 4      # 138/138 tham chiếu NRTT:n <mã> đúng dòng; spec phụ G032/G008/G002/CRAV/DTNH đúng dòng; trừ 1 vì nhãn "AC-18 Đã phủ" (P1:217) trái TP:150/:414, TP:357 trái [TTN3_65], bảng Q P3 liệt 4 case không nhắc Q, 13 case B thiếu Nguồn
    contradiction: 5    # không case nào trái chữ NRTT; vênh chỉ giữa các artifact phía trên (MF-2, SF-4) — theo tiền lệ là should-fix
    subtotal: 13
  quality:
    acCoverage: 5           # 32/32 mục AC giao cho đợt 1 (P1 14, P3 18) có ≥1 case nhóm A không Chờ = 100%; BR 7/7 + 10/10; TOAST 2/2; 7.1.1 / 7.2#1–#4, #8 / 7.3 đủ dòng
    caseCompleteness: 4     # nhóm đủ lớp; trừ vì vế an ninh BR-01/02/12 + BR-11 không có Pass/Fail (MF-1), thiếu vai U-QLN (SF-1), Network chỉ 1/3 nhánh 7.1.1#4 (SF-2); nhiều AC một kịch bản chỉ một lớp
    defectQuality: n/a      # design mode
    automationStability: n/a   # automationPresent: false
  total: 89                 # 40*(13/15) + 60*(avg(5,4)=4.5/5) = 34.67 + 54.00 = 88.67 → 89
  gate: pass                # SCORING rule 1: 0 critical/high · rule 2: ⑤ = 5, không pass-without-evidence · rule 3: 88.67 ≥ 85
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # theo SCORING. NHƯNG exit đợt 1 của plan (TP:414 điều kiện 5 "không must-fix") chưa đạt → orchestrator trình Hồng MF-1 / MF-2 (cần quyết hướng), re-run writer loop 1 rồi mới mở đợt 2
```
