# REVIEW — NR-THONG-TIN-TK-NHOM-CHUNG, đợt 2 (P2 + P4 + P5) (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-02 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design (chưa có test run / defect; không có automation) |
| Loop | 0 — review đầu tiên của đợt 2 |
| Phạm vi chấm | **Chỉ P2 + P4 + P5** (exit đợt 2, TP `:523`). P1 + P3 đã exit đợt 1 (91/100, `REVIEW-…-DOT1-LOOP1.md`), chỉ đọc để kiểm ranh giới / trùng lặp / tham chiếu chéo. P6 (đợt 3) chưa viết: không trừ điểm, không tính mẫu số |
| Nguồn | `tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md` (633 dòng, `NRTT:<dòng>`), tài liệu hiện hành G012 "(2)", G032 "(1)", G008, G026 "(1)", G033 "(1)" chỉ tra các dòng được case trích |
| Artifact | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P2.md` (269 dòng, 86 case), `…-P4.md` (351 dòng, 112 case), `…-P5.md` (311 dòng, 102 case), `wiki/qa/test-plans/TP-NR-THONG-TIN-TK-NHOM-CHUNG.md` (621 dòng), `wiki/qa/features/NR-THONG-TIN-TK-NHOM-CHUNG/_brief-writer.md` (93 dòng) |
| Không FEAT spine | AC-source = BR / AC / TOAST / bảng 7.x của NRTT; không có contract §3 nên ⑤ chấm theo câu chữ NRTT, quyết định của Hồng (brief + plan) và độ nhất quán giữa các artifact |
| Rule đối chiếu | skill `qa-test-case-writing` (15 cột, nhóm A / B, Trace BR, Expected theo bước); `wiki/SCORING.md`; `agents/qa-reviewer.md`; quyết định của Hồng 20/11 (GA-05/06/07 duyệt; GA-01/02/03/04/08 không duyệt; MF-1; MF-2; B1a / B1b) và 02/12 (Q-32…Q-39 ĐO & GHI; giữ nhóm A cho case "popup đang mở, quyền / vai đổi rồi mới click"; BR-54 / BR-42 hai vế giao P6) |

**Phạm vi đọc:**

- **Đọc toàn văn:** review đợt 1 loop 1; `wiki/SCORING.md`; brief; TP `:1-263` (scope, §1.3 P2 / P4 / P5, §1.4 B1…B19, §1.5, §1.6, §1.7), `:299-470` (§3.2 dữ liệu, D-1…D-7), `:500-599` (§4.2 exit, §5.2 bảng Q, rủi ro); NRTT `:380-624` (bảng 7.x, 52 BR, 11 TOAST, 90 AC), `:105-122`, `:163-175`, `:233-241`, `:350-366`; phần đầu, Câu hỏi, Thống kê, Ma trận, Quy ước dữ liệu, Điểm tự quyết, Lịch sử của cả ba file case; các case: P2 `[TTN2_05]`, `[06]`, `[07]`, `[09]`, `[10]`, `[11]`, `[14]`, `[16]`, `[17]`, `[18]`–`[22]`, `[25]`–`[29]`, `[31]`, `[36]`, `[42]`, `[43]`, `[44]`, `[46]`, `[47]`, `[50]`, `[51]`, `[61]`, `[65]`, `[70]`; P4 `[01]`, `[07]`, `[13]`, `[18]`, `[19]`, `[28]`–`[32]`, `[36]`, `[38]`, `[41]`, `[44]`, `[49]`, `[52]`–`[54]`, `[56]`–`[59]`, `[63]`, `[67]`, `[68]`, `[75]`, `[77]`–`[79]`, `[86]`, `[87]` và toàn bộ nhóm B; P5 `[01]`, `[03]`, `[06]`, `[13]`, `[14]`, `[23]`, `[25]`, `[26]`, `[28]`–`[37]`, `[42]`, `[44]`, `[47]`, `[48]`, `[51]`, `[52]`, `[56]`, `[57]`, `[65]`, `[66]`, `[68]`, `[92]`, `[96]`; P3 `[TTN3_11]`, `[70]`, `[71]`, `[81]`; P1 `[TTN1_10]`, `[12]`, `[14]`, `[15]`, `[48]`, `[77]`.
- **Kiểm cơ học bằng script** (`scratchpad/rev2/*.py`, Python `-I`): số case, 15 ô, trùng / liên tục ID, A trước B, Category, `Chờ Q-nn`, `ĐO & GHI`, Expected theo bước, `Todo ×3`, Error / Date / Tester trống, Note đủ Nhóm / Ưu tiên / Nguồn / Evidence / Lý do thêm, bảng Câu hỏi ↔ Note, ma trận ↔ cột Trace, tham chiếu chéo `[TTN<n>_nn]` (cả sang P1 / P3), mã AC / BR / TOAST / UF-xx.yy trong Trace có thật trong NRTT, 329 cặp `NRTT:<dòng> <AC|BR|TOAST-nn>`, 138 chuỗi trong ngoặc kép đi kèm `NRTT:<dòng>` và 5 chuỗi `G0xx:<dòng>`, độ tương tự Purpose giữa mọi cặp case của 5 file (ngưỡng 0,72), độ phủ AC / BR / TOAST theo phần.
- **Không đọc:** file bị cấm trong brief, `wiki/qa/_backup/`, skill `qa-testcase-mobile`; không đọc từng dòng toàn bộ 300 case (đọc theo mẫu rủi ro cao + script cho phần còn lại). Không chép chuỗi payload tấn công: 0 chuỗi payload trong ba file.

## 1. Kết luận

**Total 91/100 (91,33) · gate theo SCORING: pass · 0 must-fix · 7 should-fix (1 medium cần Hồng chốt, 1 medium–low, 5 low) · 6 nit.**
**Exit đợt 2 của plan (TP `:523`) ĐẠT**, kèm 1 điểm cần Hồng chốt trước khi mở đợt 3 (SF-1). Chi tiết: mục 5 (độ phủ), mục 8 (exit).

Điểm chính:

1. **Cơ học sạch:** 300/300 case đủ 15 ô, ID liên tục không trùng, A trước B, 300/300 Expected đánh số khớp Steps, A có 0 `ĐO & GHI`, B 48/48 `ĐO & GHI` và 0 `Chờ`, số đếm của writer khớp độc lập (mục 2).
2. **Faithfulness cao:** 0 `no-such-ac`, 0 `out-of-spec-case`; 327/329 dòng NRTT trích đúng; toast, empty state, câu xác nhận xóa nguyên văn; phần `Chờ` chép đúng Q gốc, không khẳng định bằng lập luận GA bị bác (P2 tên gợi nhớ, hộp xác nhận kết bạn Q-03).
3. **Hard gate:** BR-44 (phân công, Hồ sơ KH, trưởng nhóm, lịch sử) ở nhóm A với Expected đúng `NRTT:494`; ma trận quyền xóa 7.1.2#5 đủ; link (Q-04) `Chờ` đúng phần user không Admin / QLN và ngắt kết nối; cô lập Z1 / Z2 có case A.
4. **Vấn đề đáng chú ý nhất (không chặn):** SF-1 — cùng một cơ chế "popup đang mở nhận thay đổi từ Zalo" bị xử lý khác nhau: `[TTN3_70]` (đợt 1) `Chờ Q-06` về thời điểm, còn `[TTN2_50]`–`[53]`, `[65]` (đợt 2) khẳng định sau T_wait ở nhóm A. SF-2 — D-1…D-7: không sai kỳ vọng nào theo NRTT, nhưng D-1 và D-3 có thể gây Fail giả / popup giới hạn khi dựng dữ liệu.

## 2. Verify-on-disk (đếm độc lập bằng script, không tin số trong file)

| Kiểm | P2 | P4 | P5 | So với file / writer |
| --- | --- | --- | --- | --- |
| Số case / 15 ô / ID | **86** `[TTN2_01]…[TTN2_86]`, 86/86 đủ 15 ô, liên tục, 0 trùng | **112** `[TTN4_01]…[TTN4_112]`, 112/112, liên tục, 0 trùng | **102** `[TTN5_01]…[TTN5_102]`, 102/102, liên tục, 0 trùng | Khớp Manual test, Thống kê, TP `:152` |
| A / B | A **71** (`:34-104`), B **15**; A tối đa ID 71, B từ 72 | A **94**, B **18**; A tối đa 94, B từ 95 | A **87**, B **15**; A tối đa 87, B từ 88 | Khớp 71/15 · 94/18 · 87/15 |
| Category A | Positive 35 · Edge case 24 · Negative 11 · Security 1 | Positive 36 · Edge case 32 · Negative 22 · UI 3 · Security 1 | Positive 50 · Edge case 20 · Negative 17 | Khớp bảng Thống kê |
| Category B | Edge case 9 · UI 4 · Positive 2 | Edge case 12 · UI 2 · Security 2 · Negative 1 · Performance 1 | Edge case 10 · UI 2 · Negative 2 · Performance 1 | Khớp; mọi giá trị hợp lệ |
| `Chờ Q-nn` trong Expected (A) | **22**: Q-02 ×14 (`[21]`–`[30]`, `[35]`, `[36]`, `[68]`, `[69]`), Q-03 ×8 (`[43]`–`[48]`, `[62]`, `[64]`) | **2**: Q-06 (`[75]`, `[76]`) | **8**: Q-04 (`[31]`, `[32]`, `[33]`, `[40]`, `[41]`, `[42]`, `[43]`, `[86]`) | Khớp 22 / 2 / 8 (cộng dồn 39 với đợt 1: Q-02 ×20, Q-03 ×8, Q-04 ×8, Q-06 ×3) |
| `Chờ` ở B | 0 | 0 | 0 | Đúng rule |
| `ĐO & GHI` | A 0 · B 15/15 | A 0 · B 18/18 | A 0 · B 15/15 | Đúng rule |
| Dòng chứa chữ "Chờ Q-" nhưng không phải Chờ ở Expected | 6 (`[18]`, `[31]`, `[41]`, `[70]` Note A; `[78]`, `[86]` Note B), đều chỉ nhắc Q ở Note | 1 (`[29]` Note) | 1 (`[30]` Note) | Không phải lỗi |
| Round / Error / Date / Tester | 86/86 `Todo ×3`, trống | 112/112 | 102/102 | Đúng skill §2 |
| Expected theo bước | 0 lệch, 0 thứ tự sai | 0 | 0 | Đúng quy ước 2026-10-15 |
| Chặn thực thi (Note) | 12 (A 10 / B 2) | 44 (A 34 / B 10); "một phần" 7 | 20 (A 15 / B 5); "một phần" 5 | Khớp TP `:176` |
| Theo nhóm plan (tổng / A / B / Chờ) | NT 20/17/3/0 · GN 22/19/3/12 · KB 24/19/5/6 · DSKB 13/12/1/2 · X 7/4/3/2 | QX 16/14/2/0 · MOT 26/26/0/0 · CN 24/24/0/0 · NHIEU 21/19/2/2 · XL 14/9/5/0 · X 11/2/9/0 | ND 19/17/2/0 · NT 5/5/0/0 · QL 9/6/3/0 · LINK 15/15/0/7 · DL 6/5/1/0 · ROI 20/17/3/0 · DS 18/16/2/0 · X 10/6/4/1 | Khớp 100% bảng TP `:154-174` |
| Note đủ Nhóm / Ưu tiên / Nguồn / Evidence | 86/86 | 112/112 | 102/102 | Đúng |
| B có `Lý do thêm` | 15/15 | **9/18** — thiếu `[TTN4_98]`, `[99]`, `[100]`, `[101]`, `[102]`, `[104]`, `[105]`, `[106]`, `[107]` | 15/15 | SF-3 |
| Trace BR | A 71/71 là BR / AC / UF / § / HQ có thật; B 15/15 `(liên quan)` / `N/A` | A 94/94 (2 dòng `— · AC-15[3] · §6.5`, `— · §6.5 note` đúng quy ước TP); B 18/18 | A 87/87 (16 dòng `— · AC-72 / UF-09.x / §6 note / §6.8#6` cho đóng / hủy / HQ-8, đúng quy ước TP); B 15/15 | 0 `no-such-ac`, 0 `template-violation`; mã AC (90) / BR (52) / TOAST / bước UF-xx.yy đều có thật trong NRTT |
| Tham chiếu chéo `[TTNn_nn]` | 92 tham chiếu, 0 hỏng; sang P1 (`[TTN1_10]`, `[12]`, `[14]`, `[15]`, `[48]`, `[77]`) đúng ID mới | 114, 0 hỏng; sang P3 (`[TTN3_12]`, `[13]`) đúng | 105, 0 hỏng; sang P3 (`[TTN3_81]`–`[83]`) đúng | Đã đối chiếu từng đích: không lặp lỗi SF-L1-1 của đợt 1 |
| Dòng NRTT trong Nguồn (cặp `NRTT:n <AC / BR / TOAST-nn>`) | — | — | — | **327/329 đúng**; lệch 2: `[TTN4_12]` (`:45`) "NRTT:480 BR-28" (BR-28 ở `:478`), `[TTN5_03]` (`:36`) "NRTT:600 AC-66[2]" (AC-66 ở `:599`). Bước UF-xx.yy: 0 lệch. SF-5 |
| Trích dẫn ngoặc kép đi kèm `NRTT:n` | 138 chuỗi: **123 nguyên văn đúng dòng**; 15 là diễn ý / viết tắt đặt trong ngoặc kép (liệt kê ở SF-5), không sai nghĩa | | | Câu UI, toast, empty state đều thuộc nhóm nguyên văn |
| Quote `G0xx:<dòng>` | 5 chuỗi: 3 đúng; 2 diễn ý (`[TTN2_28]` G032:121, `[TTN5_83]` G026:34) | | | nit |
| Câu UI / toast nguyên văn | TOAST-11 `Tài khoản Zalo «{Tên tài khoản Zalo}» đang ngắt kết nối. Vui lòng kết nối lại để đổi tên.`; popup giới hạn "Bạn không có quyền xem thông tin tài khoản này. Vui lòng liên hệ quản trị viên để được hỗ trợ." | TOAST-04 / 05 / 06 / 09 / 10 và câu "Bạn có muốn xóa … khỏi nhóm …?" / "… khỏi {n} nhóm đã chọn?", "Nhóm đã chọn:", "Không có nhóm chung trong phạm vi bạn được phép xem", "Không tìm thấy nhóm phù hợp" | TOAST-10 (link), "Không tìm thấy thành viên phù hợp", "Chưa có ảnh nào được chia sẻ trong nhóm này", "Danh sách thành viên ({n})" | 0 sai chữ so với NRTT `:512-524`, `:360`, `:222` |
| Chuỗi tấn công nguyên dạng | Không có | Không có | Không có | Đúng brief |
| Chuỗi biên | Dùng lại TEN-26 / TEN-EMO-26 của P1 (`[TTN4_93]`, `[94]`, `[TTN5_13]`, `[81]`) đúng chuỗi chốt | | | Đúng B5 (≤ 2 case mỗi bề mặt) |

**P1 — mục phụ (trọng tâm 6):** P1 có **7** dòng chứa "Chờ Q-" nhưng chỉ **6** case `Chờ` ở cột Expected (`[TTN1_27]`, `[28]`, `[29]`, `[30]`, `[31]`, `[37]`, đều Q-02). Dòng thứ 7 là `[TTN1_38]` (`:74`): chữ "Chờ Q-02" nằm ở **cột Note** ("không thay bằng tên gợi nhớ vì kỳ vọng tên gợi nhớ đang Chờ Q-02"), Expected không có `Chờ`. **Không phải lỗi**; 6 khớp bảng đếm của P1 và TP `:149`.

## 3. Anti-hallucination

- **① Faithfulness (5):** 252/252 case nhóm A (71 + 94 + 87) trace mã có thật; 0 `no-such-ac`; 0 `out-of-spec-case`. 48/48 case nhóm B có `(liên quan)` / `N/A — QA bổ sung`. Vế quy tắc không AC (BR-19 nháp, BR-44, BR-41 ba vế, BR-54 tải lại, BR-48, BR-49, BR-50 giải tán, BR-51, 7.2#7) viết ở nhóm A với Expected đúng chữ NRTT (MF-1). Mọi kỳ vọng tên gợi nhớ ở P2 là `Chờ Q-02` (14 case Q-02), mọi ca bấm Kết bạn trên Gopany là `Chờ Q-03` (8 case) — **không có bước trung lập "nếu có hộp xác nhận"**, không còn lập luận "NR và G032 cho cùng kết quả" ở bất kỳ case nào (đã grep). Case chỉ dùng tên Zalo (`[TTN2_18]` FG1, mọi case P4 / P5 dùng B4 / B-R chưa có tên gợi nhớ) khẳng định đúng chữ `NRTT:258`, `:462`. Kỳ vọng tạm `[giả định Q-nn]` luôn nằm trong ô `Chờ`. Ba chỗ writer diễn giải ngoài chữ NRTT đều đã ghi minh bạch ở Điểm tự quyết: `[TTN2_09]` "không còn popup nào" (suy từ BR-08 thay nội dung popup, nit), `[TTN4_19]` hội thoại cá nhân giữ nguyên (mở rộng nhẹ BR-44, nit), `[TTN5_52]` chip theo Q-39 (SF-7).
- **② Attribution (4):** không có finding nào của reviewer thiếu file:line; 327/329 dòng NRTT đúng. Trừ 1 vì lỗi nhỏ gom lại: 2 dòng NRTT lệch (SF-5); 15 chuỗi trong ngoặc kép không nguyên văn (SF-5); P4 Điểm tự quyết #3 / #8 còn viết như chưa có quyết định của Hồng 02/12 (SF-4); 6 case có trong bảng Câu hỏi nhưng Note không nhắc Q (SF-6); 9 case B thiếu `Lý do thêm` (SF-3). Không có `pass-without-evidence` (design mode; 300/300 case có `Evidence`).
- **⑤ Contradiction (5):** không case nào trái chữ NRTT (đã đối chiếu từng Expected của mẫu rủi ro cao với dòng NRTT: AC-49, 57, 58, 60, 63, 65, 68, 69, 70, 71, 75, 78, 83, 84; BR-35, 41, 42, 43, 44, 45, 47, 48, 49, 50, 52, 54; TOAST-04/05/06/09/10/11). Vênh giữa các artifact (SF-1 cách xử lý realtime, SF-2 ký hiệu dữ liệu, SF-4 ghi chú cũ) chỉ là nhất quán nội bộ, không đổi kỳ vọng nào so với NRTT; theo tiền lệ đợt 1 (SF-L1-2 / 3) xếp should-fix, giữ ⑤ = 5. SF-1 và SF-2 là hai điểm gần nhất với ngưỡng, xem mục 6, 7.

## 4. Trọng tâm high-risk

| Hard gate | Kiểm trên disk | Kết quả |
| --- | --- | --- |
| **data-integrity** | BR-44 (`NRTT:494`): `[TTN4_18]` (`:52`) hội thoại nhóm / lịch sử (3 tin, gồm tin do B4 gửi) / phân công U-QLN + U-E / trưởng nhóm vẫn Z1; `[TTN4_19]` (`:53`) Hồ sơ KH + Ghi chú nội bộ + phân công Z1–B4; `[TTN4_67]` (`:103`) lặp cho xóa nhiều. Cả ba **nhóm A**, Trace `BR-44`, Expected theo bước, 0 `ĐO & GHI`, Note ghi "vế không có AC — MF-1" | **Đạt.** BR-41 ba vế không AC (`[TTN4_29]`, `[30]`, `[31]`, `[32]`, `[79]`), BR-43 (`[26]`, `[27]`, `[78]`), BR-54 tải lại (`[87]`), BR-05 chống gửi trùng (`[84]`, `[85]`) đều nhóm A. BR-05 vế kết bạn (`[TTN2_44]`, `[64]`) `Chờ Q-03` đúng quyết định |
| **security-test** | Ma trận quyền xóa 7.1.2#5: Admin / QLN × Z1 trưởng / thành viên (`[TTN4_01]`–`[05]`), user không quyền vẫn xem / tìm / mở Thông tin nhóm (`[06]`), nhóm không có quyền hội thoại không xuất hiện (`[07]`), Sidebar cùng quy tắc (`[09]`, `[14]`), mất QLN lúc Đồng ý (`[28]`, `[71]`); phát lại request (`[TTN4_102]`) ở B Blocked Q-22. Quyền xem link: `[TTN5_29]` (U-QLN) / `[34]` / `[35]` (U-QLN, Z1 thành viên) nhóm A; mọi ca user không Admin / QLN (`[31]`, `[32]`, `[33]`, `[42]`, `[86]`) và ngắt kết nối (`[40]`–`[43]`) `Chờ Q-04` với phương án (a) / (b) / (c) nguyên văn | **Đạt, phần Q-04 chưa phủ** (đúng GA-08 không duyệt). U-A xem icon đổi tên: `[TTN5_30]` A (vế đổi tên của AC-63[2]) |
| **multi-tenant-isolation** | `[TTN2_06]` (Nhắn tin mở đúng Z2–E2, không Z1–E2), `[TTN4_40]` (xóa nhóm Z1 không đổi nhóm chung của B4 trên Z2); `[TTN2_29]`, `[30]` (tên gợi nhớ 2 TK) `Chờ Q-02` | **Đạt**; phần tên gợi nhớ 2 TK chưa phủ (MF-2) |
| **cross-service-e2e** | AC-26 `[TTN2_49]`, AC-27 `[50]`–`[53]`, AC-46 `[TTN4_16]`, `[17]`, AC-57 `[65]`, `[66]`, AC-69 `[TTN5_51]`, AC-76 vế Chấp nhận `[TTN2_63]` — đều nhóm A không `Chờ`, Note ghi app Zalo là điểm kiểm; AC-21, AC-76 vế Kết bạn `Chờ Q-03` | **Đạt**; xem SF-1 về AC-27 |

## 5. Độ phủ đợt 2 (đếm độc lập; chỉ case nhóm A không `Chờ`)

| Phần | Mục giao (TP `:92`, `:116`, `:130`, `:182-185`) | Có case A không `Chờ` | Ghi chú |
| --- | --- | --- | --- |
| P2 · AC | 14 trọn + AC-16[1][3], AC-78[2][3] (**18 mục**) | **13/18** | Chỉ còn `Chờ`: AC-20, 21, 23, 88 (trọn), AC-78[2] (nhánh) — đúng ngoại lệ TP `:523`. Phủ một phần: AC-14 (đóng popup `[31]`–`[34]`, vế giữ nguyên tên `[35]` `Chờ`), AC-22 (`[41]`, biến thể Danh sách thành viên `[45]` `Chờ`), AC-76 (Chấp nhận `[63]`; Kết bạn `[62]` `Chờ`) |
| P2 · BR | 16, 19, 20, 21, 22, 23, 25 (7) | **7/7** | BR-20 chỉ phủ vế đóng popup / mở popup (lưu tên `Chờ Q-02`); BR-21 vế gửi `Chờ Q-03`, vế hiển thị (`[37]`, `[38]`, `[56]`…) không Chờ |
| P4 · AC | 21 trọn + AC-15[1][3], AC-36[3] (**24 mục**) | **23/24** | Chỉ còn `Chờ`: AC-83 (`[TTN4_75]`, `[76]`, ngoại lệ B1a + Q-06). Cùng kịch bản (N1 mất quyền xem, N2 mất vai trưởng) vẫn được khẳng định ở `[77]`, `[79]` theo quyết định 02/12 |
| P4 · BR | 05, 09, 31, 35…45, 54 (15) | **15/15** | BR-42 phủ một phần (AC-83); BR-42 vế "không còn trong danh sách trước click" và BR-54 vế "mất quyền xem lúc Đang xử lý" **đúng là không viết** (giao P6-XOA, TP `:143`, `:214-215`) |
| P5 · AC | 15 trọn + AC-16[2] (**16 mục**) | **15/16** | Chỉ còn `Chờ`: AC-80 (`[TTN5_40]`, `[41]`, `[42]`, `[43]`). AC-63 phủ một phần (`[29]` AC-63[1], `[30]` vế đổi tên của AC-63[2]; vế link `Chờ Q-04`) |
| P5 · BR | 07, 18, 47, 48, 49, 50, 51, 52 (8) | **8/8** | BR-48 phủ một phần (user không QLN và ngắt kết nối `Chờ Q-04`) |
| TOAST | 04, 05, 06, 09, 10 (xóa) → P4; 10 (link) → P5; 11 → P2 | **5/7** | P4 đủ 5 (TOAST-04 `[65]`, 05 `[68]`, 06 `[70]`, 09 `[71]`, 10 `[91]`). TOAST-10 (link) và TOAST-11 chỉ có case `Chờ` (`Chờ Q-04` / `Chờ Q-02`, MF-2 liệt kê TOAST-11 ở intake `:424`) |
| Bảng | 7.1.2#1…#6, 7.2#5, #6, #7, #9, #10 | đủ dòng | #1: `[TTN2_18]`, `[19]`; #2–#4: P2-KB / DSKB; #5: `[TTN4_01]`…`[14]`; #6: `[TTN5_23]`…`[28]`; 7.2#7: `[TTN5_34]`, `[38]`, `[39]` |

**Tính coverage cho rubric.** Theo cách đếm nghiêm (Chờ không tính): **51/58 = 87,9%** mục AC. 7 mục thiếu chính là 7 ngoại lệ Hồng cho phép ở TP `:523` (AC-20, 21, 23, 88, 78[2], 83, 80) — chúng có case nhóm A viết đủ bước + dữ liệu đúng như plan đòi. Mẫu số đã loại ngoại lệ: **51/51 = 100% → acCoverage 5**. Nếu không loại ngoại lệ thì 87,9% → acCoverage 3 và total 79,3 → công thức sẽ ra `loop-back`, **chỉ vì các quyết định của Hồng**; không việc nào writer làm được để sửa. Tôi chấm theo đúng các quyết định này (tiền lệ đợt 1: AC-18, AC-44 "phủ một phần" cũng được tính phủ) và nêu con số nghiêm ở đây để orchestrator thấy. **7 mục này vẫn là "chưa phủ thật" tới khi Q-02 / Q-03 / Q-04 / Q-06 đóng.**

**Lớp case (nhóm A, không `Chờ`).** Trong 49 mã AC có case không `Chờ` (đếm theo mã AC, AC chia nhánh tính một), 5 mã có đủ Happy / Edge / Error, 11 mã có 2 lớp, 33 mã chỉ 1 lớp (đa số AC một kịch bản hoặc 4 nhánh cùng loại như AC-14, 47, 72, 12). Ở mức BR / bảng quy tắc P4 bù mạnh (BR-41 / 42 / 43 / 45 Negative + Edge, BVA Chọn tất cả, VIS-…), P2 và P5 tương đương đợt 1. caseCompleteness giữ 4.

## 6. Ranh giới và trùng lặp

- **P2 ↔ P1:** P1 sở hữu nội dung popup, tên 25 ký tự, ma trận 7.1.1; P2 chỉ chạm lại điều kiện kết bạn chung vế 2, 3, 4 bằng tham chiếu (`[TTN2_57]`, `[61]`, `[66]` → `[TTN1_48]`, `[77]`, `[10]`…`[15]`, ma trận `:219`). `[TTN2_15]` (BR-01 vế nháp) và `[TTN2_33]`, `[34]` (BR-09) đúng B19. 0 cặp Purpose giống ≥ 0,72 giữa P1 và P2.
- **P2 ↔ P5 (icon ở Danh sách thành viên):** icon Kết bạn / Chấp nhận chỉ ở P2-DSKB (`[TTN2_56]`–`[67]`). P5 chỉ có `[TTN5_47]` (BR-49 vế vắng mặt ở hội thoại đã lưu, `:84`) và `[TTN5_102]` (B, ngoài phạm vi); không case P5 nào khẳng định hành vi icon khi hoạt động. Đúng B4 / B18.
- **P4 ↔ P6:** grep `TOAST-01`, `TOAST-02`, `TOAST-14`, `403`, "Cảnh báo ngắt kết nối" trong cả 300 case: **0 hit** ở P2 / P4 / P5 (chỉ có trong phần mô tả / Điểm tự quyết). `[TTN4_91]`, `[92]` dùng Z3 đã ngắt kết nối **trước** khi mở popup (B2). B1a (AC-49[2], 60, 79, 83) đúng ở P4: `[28]`, `[71]`, `[91]`, `[75]`/`[76]`. BR-54 vế mất quyền lúc Đang xử lý và BR-42 vế "không còn trong danh sách trước click" **không có** ở P4 — đúng quyết định 02/12 (B16 / B17).
- **P5 ↔ P3:** `[TTN5_44]`–`[47]` dùng G-DL1…G-DL3 (= G-D1…G-D3 sau `[TTN3_81]`–`[83]`, TP RP-08); bước 6 của `[TTN5_44]` ("N1 không có trong Nhóm chung") trùng một phần ý của `[TTN3_11]` (BR-26 / BR-34, `:44`) nhưng khác Trace (AC-10 vs BR-26) và khác dữ liệu (U-AD / G-DL1 vs U-A / G-D1…3) — chấp nhận, không phải trùng. BR-08 vế Thông tin nhóm / Danh sách thành viên (`[TTN5_67]`, `[77]`–`[80]`) đúng B6 / B18.
- **Trùng lặp toàn cục:** 100 cặp Purpose có độ giống ≥ 0,72, **0 cặp giữa hai file khác nhau**; toàn bộ là biến thể nhánh trong một file (AC-14 / 47 / 72 / 12 bốn cách đóng, AC-17 theo vai, AC-45 theo vai) — đúng thiết kế, không độn.
- **Vênh cách xử lý realtime (SF-1)** nằm ở ranh giới P3 ↔ P2 (xem mục 9).

### Kết luận D-1…D-7 (TP `:449-459`, trọng tâm 5)

QA đã mô tả đúng cả 7 điểm (tôi đối chiếu từng ký hiệu với Precondition thực của 300 case). **Không điểm nào làm sai một kỳ vọng so với NRTT**, nhưng 2 điểm (D-1, D-3) có thể gây Fail giả hoặc popup giới hạn nếu dựng dữ liệu đúng chữ từng file.

| # | Mức | Thực tế trên disk | Làm sai kỳ vọng / chặn chạy? | Chuẩn hóa ở đâu |
| --- | --- | --- | --- | --- |
| **D-1** F | Trung bình–thấp | P2 `[TTN2_07]` (`:41`) Pre "gán **chỉ U-A**", Expected bước 5 "chỉ U-A"; P4 `[TTN4_63]` (`:98`) và `[TTN4_98]` (`:145`) F gán U-QLN. P4 chỉ cần *một* hội thoại cá nhân bất kỳ để chuyển sang | Chỉ khi cùng một TK F bị gán cả U-A và U-QLN: `[TTN2_07]` bước 5 "chỉ U-A" **Fail giả**. Không chặn chạy | Sửa tối thiểu ở case: P4 đổi F → F4 (hoặc dùng KC), hoặc `[TTN2_07]` bước 5 viết "giữ nguyên như trước thao tác (ghi lại trước / sau)". Đồng thời thêm F vào bảng hợp nhất TP §3.2 |
| **D-2** P | Thấp | P2 `[TTN2_61]` (`:98`) P = người lạ, thành viên G-T1; P5 `[TTN5_14]` (`:47`) tự định nghĩa tại chỗ "TK P chưa là thành viên [G-M5]" và Quy ước P5 | Không. Hai nghĩa không xung đột vì P5 chỉ cần P chưa ở G-M5 (P2's P ở G-T1) | Đổi ký hiệu P5 → `P-5` ở Quy ước P5 và `[TTN5_14]`; ghi vào TP §3.2 |
| **D-3** H3 / G-Z3 | Trung bình–thấp | P2 `[TTN2_17]` (`:51`), `[27]`, `[66]` và P5 `[TTN5_22]`: hội thoại Z3–H3 gán U-A, H3 ∈ G-Z3; P4 `[TTN4_91]` (`:128`), `[92]`: gán U-QLN, H3 ∈ G-Z3a, G-Z3b | **Có thể chặn chạy P4**: nếu dựng H3 theo P2 / P5 (chỉ gán U-A), U-QLN mở popup H3 sẽ thấy **popup giới hạn** (7.1.1#4) — không có dòng Nhóm chung → `[TTN4_91]`, `[92]` không chạy được. Gán cả U-A và U-QLN và coi G-Z3 = G-Z3a (+ G-Z3b) thì cả ba phần chạy được | TP §3.2: một dòng H3 duy nhất "hội thoại Z3–H3 gán U-A **và** U-QLN; G-Z3 = G-Z3a; G-Z3b thêm" (+ nhắc RP-05: Z3 kết nối lại bằng QR = TK mới, dựng lại một lần cho cả P2 / P4 / P5 / P6) |
| **D-4** U-QLN | Thấp | P1 `[TTN1_19]` gán G-T1; P4 chia sẻ **Z1 + Z2**, nhóm gán theo VIS-… ghi trong Precondition từng case (`U-AD đặt Assign trước case`); P5 chia sẻ Z1, gán G-V1, G-LK, G-LKT, G-LKV, G-Z3 | Không: VIS-… chỉ ràng buộc nhóm chung với **B4**, còn nhóm P5 không chứa B4; chia sẻ Z1 + Z2 là tập cha của Z1. Chỉ cần "đặt gán" lại giữa các phần như P4 đã ghi | TP §3.2: user cơ sở U-QLN = chia sẻ Z1 + Z2, và mỗi phần ghi "gán thêm" thay vì định nghĩa lại ("U-QLN-base + delta") |
| **D-5** TR | Thấp | P3 trưởng G-D1…G-D4; P4 thành viên G-X3/4/6 nhận quyền tạm; P5 trưởng G-DL* (= G-D1…3), TR2 thành viên G-R3 / G-V1 | Không: các vai ở các nhóm khác nhau, dọn bằng bước "Dọn" đã có trong Note | Ghi trong TP §3.2 thứ tự chạy: trả quyền trưởng nhóm cho TR sau P4 trước P5-DL |
| **D-6** tên nhóm | Nit | P4 G-X1 / X2 / X7 tên có tiền tố `QA-TTN Lớp sáng` / `QA-TTN Lớp tối` / `QA-TTN Nhóm VIP`; P3 G-K1…G-K3 tên **không** có tiền tố ("Lớp sáng", "Nhóm VIP", "Lớp tối", P3 `:254`, `:266`) | Không trùng tên thật; người được xem khác nhau (B4 / B) nên từ khóa "Lớp" không lẫn. TP `:458` mô tả "cùng tên" hơi quá | Sửa mô tả TP D-6. P3 G-K thiếu tiền tố `QA-TTN-` quy định ở TP §3.2 (nit đợt 1) |
| **D-7** U-A P4 | Nit | P4 U-A chia sẻ Z1 (plan Z1 + Z2) | Không: mọi case U-A của P4 (`[TTN4_05]`, `[06]`, `[14]`) chỉ dùng Z1 | Giữ, ghi chú trong TP |
| *(ngoài D-)* E1 | Nit | P1 định nghĩa E1 có tên gợi nhớ "QA-TTN E Mot"; P2 `[TTN2_02]`–`[04]`, `[57]` dùng E1 | Không: các case này không khẳng định tên | Ghi vào TP §3.2 hoặc dùng E2 |

**Gợi ý chuẩn hóa:** thêm vào TP §3.2 một *bảng ký hiệu hợp nhất* (F, P, H3, G-Z3, U-QLN, TR) có cột "phần nào dùng, gán cho ai", thay vì để từng file tự định nghĩa; chỉ hai sửa ở mức case (D-1 `[TTN2_07]` / `[TTN4_63]`; D-2 đổi tên ký hiệu).

## 7. Must-fix

**Không có.** Không critical, không high, không medium bắt buộc. (SF-1 là medium nhưng cần *quyết định của Hồng* chứ không phải sửa sai của writer.)

## 8. Exit đợt 2 (TP `:523`) — ĐẠT

| Điều kiện | Kết quả |
| --- | --- |
| Mọi AC / BR / TOAST / bảng của P2 / P4 / P5 có ≥ 1 case nhóm A không `Chờ`, trừ ngoại lệ được phép | **Đạt**: AC 51/51 sau khi loại 7 ngoại lệ (AC-20, 21, 23, 88, 78[2], 83, 80), BR 30/30, bảng đủ dòng; 7 ngoại lệ đều có case nhóm A viết đủ bước + dữ liệu, `Chờ` đúng Q (mục 5). TOAST-10 (link) và TOAST-11 chỉ có `Chờ` — hệ quả của AC-80 / AC-78[2] |
| Bảng kết quả xóa BR-42 "đủ 5 nhánh" | **Đạt**: tất cả thành công TOAST-04 `[TTN4_65]`; một phần TOAST-05 `[68]`; không nhóm nào TOAST-06 `[70]`; mất QLN TOAST-09 `[71]` (+ `[28]`); ngắt kết nối TOAST-10 `[91]`. Kèm {x}+{y}, người được xem đã rời (BR-43) `[78]`, `[79]`. Riêng vế "không còn trong danh sách trước click" giao P6 |
| P4 Điểm tự quyết 3 (Hồng chốt 02/12) | **Đạt**: 8 case (`[28]`–`[32]`, `[71]`, `[77]`, `[79]`) giữ nhóm A, Expected "kiểm tra lại khi click"; P4 giữ 2 `Chờ` (AC-83). Còn lỗi ghi chú: Note `[28]`, `[71]` chưa ghi "một phần", văn bản Điểm tự quyết #3 chưa cập nhật (SF-4) |
| B16 / B17, D-1…D-7 | Đã xử lý ở mục 6; không chặn exit |
| ID liên tục, không trùng; Trace BR; mã nhóm ở Note | **Đạt** |
| Không vượt ranh giới B1…B19 | **Đạt** |
| qa-reviewer ≥ 85, 0 must-fix, ⑤ = 5, không finding thiếu evidence | **Đạt** (91,33; 0; 5; 0) |
| (dừng cho Hồng xem trước đợt 3) | Bước của orchestrator. **Nên đưa SF-1 cho Hồng cùng lúc**: kết quả quyết định có thể đổi số `Chờ` của đợt 2 (AC-27 4 nhánh + AC-75[4]) |

## 9. Should-fix

| ID | Sev | Vị trí | Vấn đề | Đề xuất | Ai sửa |
| --- | --- | --- | --- | --- | --- |
| **SF-1** | medium (cần Hồng chốt) | P2 `[TTN2_50]` `:86`, `[51]` `:87`, `[52]` `:88`, `[53]` `:89`, `[65]` `:102` (A, không Chờ) so với P3 `[TTN3_70]` `:106` (`Chờ Q-06`); TP `:89` (P2-KB "Không Chờ: AC-27"), `:465` (T_wait) | Cùng cơ chế "popup đang mở nhận thay đổi từ Zalo" (AC-27[1]–[4], AC-75[4] cho trạng thái kết bạn đổi trên app Zalo; AC-44 chip ẩn khi thành bạn). Ở `[TTN3_70]` đợt 1 chỉ vế **thời điểm** nhận thay đổi là `Chờ Q-06` ("GA-04 (chờ T_wait) không được duyệt → chưa kết luận Fail"). Ở P2 năm case khẳng định kết quả sau "Chờ tối đa T_wait" như tiêu chí Pass / Fail — đúng điều TP `:465` nói T_wait **không** được dùng ("không dùng để khẳng định kỳ vọng thay cho GA-04"). Brief 20/11: "Realtime … `Chờ Q-06` cho phần cách dựng / thời điểm". TP `:465` chỉ liệt kê P6, AC-83, `[TTN3_70]` nên P2 làm đúng chữ plan, nhưng hai bên nhất quán với nhau thì chưa | Hồng chọn một: **(a)** theo `[TTN3_70]`: ở bước "Chờ T_wait" của 5 case ghi thêm `Chờ Q-06` cho thời điểm, giữ kết quả cuối ở nhóm A (hoặc chuyển case sang Chờ như `[TTN3_70]`), cập nhật TP `:465`, thêm AC-27 vào ngoại lệ §4.2 và bỏ AC-27 khỏi danh sách hard gate cross-service `:531` tới khi Q-06 đóng; **(b)** xác nhận trạng thái kết bạn / lời mời **không** thuộc GA-04 (Q-06 chỉ hỏi về *quyền*), cập nhật TP `:465`, và cân nhắc bỏ `Chờ Q-06` ở `[TTN3_70]` (đợt 1). Nghiêng về (b) vì Q-06 là câu về thay đổi quyền (TP `:228`) | Hồng → planner + writer P2 / P3 |
| **SF-2** | medium–low | P2 `[TTN2_07]` `:41`; P4 `[TTN4_63]` `:98`, `[TTN4_98]` `:145`, `[TTN4_91]` `:128`, `[92]` `:129`; P2 `[TTN2_17]` `:51`, `[27]` `:62`, `[66]` `:103`; P5 `[TTN5_14]` `:47`, `[22]`; TP `:449-459` | D-1 / D-3 (mục 6): F "chỉ U-A" vs gán U-QLN; H3 gán U-A vs U-QLN. Có thể gây Fail giả `[TTN2_07]` hoặc popup giới hạn ở `[TTN4_91]`, `[92]`. TP mới *ghi nhận*, chưa chốt | Thêm "bảng ký hiệu hợp nhất" vào TP §3.2 (F, P, H3, G-Z3, U-QLN, TR) và sửa hai chỗ nhỏ: `[TTN2_07]` bước 5; ký hiệu P5 → `P-5` | planner; writer P2 / P5 |
| **SF-3** | low | P4 `[TTN4_98]` `:145`, `[99]` `:146`, `[100]` `:147`, `[101]` `:148`, `[102]` `:149`, `[104]` `:151`, `[105]` `:152`, `[106]` `:154`, `[107]` `:155` | 9 / 18 case B thiếu dòng `Lý do thêm:` ở Note (skill §3.6; P2 15/15, P5 15/15, P1 / P3 đợt 1 30/30 đều có). Các case này có `Nguồn:` nên lý do suy ra được | Thêm 1 dòng `Lý do thêm:` mỗi case | writer P4 |
| **SF-4** | low | P4 `:336` (Điểm tự quyết #3), `:341` (#8), `:62` `[TTN4_28]`, `:107` `[TTN4_71]` | #3 vẫn viết "Cần quyết trước khi review" và đề nghị Hồng chọn Chờ / không; #8 viết "Không viết" BR-42 vế danh sách mà chưa nói đã giao P6-XOA (B17). Hồng đã chốt 02/12 (TP `:253`). Note `[28]`, `[71]` ghi "Chặn thực thi: Q-22" mà thiếu "một phần … dựng 'chưa cập nhật' (Q-06)" như 6 case còn lại | Cập nhật #3 và #8 theo quyết định 02/12; sửa Note `[28]`, `[71]` | writer P4 |
| **SF-5** | low | Dòng NRTT lệch: P4 `[TTN4_12]` `:45` "NRTT:480 BR-28" (đúng `:478`); P5 `[TTN5_03]` `:36` "NRTT:600 AC-66[2]" (đúng `:599`). Diễn ý đặt trong ngoặc kép: `[TTN2_05]` (`:39`, "đúng tài khoản Zalo liên kết" so với "đang liên kết"), `[TTN2_18]`, `[TTN2_28]` (hai chuỗi), `[TTN4_08]` (`:41`), `[TTN4_17]`, `[TTN4_75]`, `[TTN4_76]` ("Xóa khỏi nhóm (0)"), `[TTN4_79]`, `[TTN5_39]` (`:75`), `[TTN2_26]`, `[TTN2_68]`, `[TTN5_83]` (ba chuỗi trích G012 / G032 / G026, đúng nghĩa) | 2 dòng NRTT sai 1–2 dòng; 15 chuỗi trong ngoặc kép không nguyên văn (không sai nghĩa) | Sửa 2 dòng; bỏ ngoặc kép hoặc chép nguyên văn cho 15 chuỗi | writer P2 / P4 / P5 |
| **SF-6** | low | Bảng Câu hỏi so với Note: P5 `[TTN5_44]` `:81`, `[45]`, `[46]` (Q-37), `[47]` `:84` (Q-38), `[65]` `:103` (Q-39); P4 `[TTN4_32]` `:66` (Q-06) | Bảng liệt kê case nhưng Note của case không nhắc mã Q (brief: "case liệt kê trong bảng câu hỏi phải nhắc mã Q ở Note") | Thêm "Q-37 / Q-38 / Q-39 / Q-06 (không trọng yếu)" vào Note 6 case | writer P4 / P5 |
| **SF-7** | low | P5 `[TTN5_52]` `:90` bước 5 (và Điểm tự quyết #7) | Chip sau Rời nhóm từ Sidebar khẳng định theo (a) của Q-39 ở nhóm A trong khi Hồng chốt Q-39 ĐO & GHI. Căn cứ chữ BR-34 + BR-46 khá chắc và writer đã nêu; nhưng P3 xử lý tình huống tương tự (Q-29) bằng ĐO & GHI | Tách bước chip sang case B (như `[TTN4_103]` cho Q-35) hoặc ghi rõ `[giả định Q-39]` ở bước 5 | writer P5 |

## 10. Nit

- Ma trận ↔ cột Trace: ma trận P5 liệt kê 16 case, P4 10, P2 5 dưới một BR / AC mà cột Trace của case không mang mã đó (đa số là tham chiếu phụ, vd BR-07 / BR-18 ← `[TTN5_44]`–`[46]` Trace `BR-49 · AC-10`; AC-36 ← `[TTN4_36]` Trace `BR-46`; AC-72 ← `[TTN5_63]`, `[64]` Trace `— · UF-09.9`). Không ảnh hưởng độ phủ AC / BR đã đếm theo cột Trace.
- `[TTN2_09]` (`:43`): kỳ vọng "không còn popup nào" nên dẫn BR-08 (một popup, thay nội dung) thay vì chỉ UF-02.1; Note vẫn ghi "NR không nói rõ".
- `[TTN4_19]` (`:53`): bước 2 khẳng định hội thoại cá nhân Z1–B4 giữ nguyên — BR-44 chỉ nêu hội thoại nhóm, lịch sử, phân công, Hồ sơ KH, trưởng nhóm. Mở rộng nhẹ, đã ghi ở Điểm tự quyết #6; có thể dời bước 2 sang `ĐO & GHI`.
- `[TTN2_36]` (`:71`) và 14 case `Chờ Q-02`: ô Expected chép nguyên (a) / (b) của Q-02 (về TOAST-11 / mô hình tên) cho cả case chỉ hỏi icon theo quyền danh bạ; câu "Thêm: icon …" nằm sau. Dễ đọc nhầm; cân nhắc đặt `[giả định Q-02]` ở dòng riêng (cùng nit đợt 1).
- P3 G-K1…G-K3 chưa có tiền tố `QA-TTN-` theo TP §3.2 (đợt 1); xem D-6.
- Hộp "Q-33" ở `[TTN2_31]` `:66` ghi `❓ Cần chốt` nhưng case vẫn A, không Chờ — đúng quyết định 02/12; chỉ nhắc để reviewer đợt 3 không nhầm.

## 11. AC traceability (tóm tắt, nhóm A không `Chờ`)

- **P2:** AC-05 (4) · AC-14 (4 + `[35]` Chờ) · AC-16[1] (1) · AC-16[3] (1) · AC-17 (7) · AC-22 (2) · AC-25 (1) · AC-26 (1) · AC-27 (5) · AC-75 (7) · AC-76 (1; `[62]` Chờ) · AC-78[3] (1) · AC-93 (1); **chỉ Chờ:** AC-20 (`[22]`, `[23]`), AC-21 (`[43]`), AC-23 (`[44]`), AC-88 (`[25]`, `[26]`), AC-78[2] (`[27]`, `[28]`).
- **P4:** AC-45 (9) · AC-46 (3) · AC-47 (6) · AC-48 (1) · AC-49 (2) · AC-50 (2) · AC-51 (1) · AC-52 (5) · AC-53 (3) · AC-54 (2) · AC-55 (2) · AC-56 (3) · AC-57 (3) · AC-58 (2) · AC-59 (1) · AC-60 (1) · AC-61 (1) · AC-62 (1) · AC-79 (1) · AC-84 (1) · AC-15[1] (2) · AC-15[3] (1) · AC-36[3] (1); **chỉ Chờ:** AC-83 (`[75]`, `[76]`).
- **P5:** AC-10 (3) · AC-42 (1) · AC-63 (2: `[29]`, `[30]`) · AC-64 (1) · AC-65 (1) · AC-66 (2) · AC-67 (3) · AC-68 (2) · AC-69 (1) · AC-70 (1) · AC-71 (2) · AC-72 (4) · AC-73 (1) · AC-74 (5) · AC-16[2] (1); **chỉ Chờ:** AC-80 (`[40]`–`[43]`).

## 12. Không kiểm chứng được

- Build và hành vi thực trên staging; Zalo có cho phép đặt tên nhóm G-TEN26 / G-XT26, "phó nhóm" (`[TTN4_110]`), nhóm đã đồng bộ chưa có hội thoại, Cộng đồng / nhóm khóa xem thành viên không.
- Công cụ Dev: "popup chưa nhận thay đổi" (Q-06), lỗi từng nhóm / lỗi rời nhóm / lỗi kết bạn, trễ phản hồi, ngắt kết nối có kiểm soát (Q-23); Network cho QA (Q-22); thời điểm đồng bộ thành viên (Q-21).
- Câu chữ "hiện tại" của popup Đặt tên gợi nhớ (Q-33), Rời nhóm (Q-15), Cài đặt nhóm, màn chia sẻ link; Figma (Q-25).
- Toàn bộ nội dung 300 case: đọc theo mẫu rủi ro cao (mục "Phạm vi đọc") + script cho phần còn lại; không loại trừ được lỗi diễn đạt Expected ở các case chưa đọc từng chữ (đã kiểm: số bước, mã Trace, dòng NRTT, chuỗi UI, `Chờ` / `ĐO & GHI`).
- Intake chỉ đọc `:424`, `:442-446`, `:559-566`, `:608`, `:628`; các mục khác không kiểm.

## 13. Score

```yaml
status: warnings            # 0 must-fix; 7 should-fix (SF-1 medium cần Hồng chốt, SF-2 medium-low, SF-3…7 low); 6 nit
mode: design
featureId: "NR-THONG-TIN-TK-NHOM-CHUNG (đợt 2: P2 + P4 + P5)"
loopIteration: 0
score:
  antiHallucination:
    faithfulness: 5     # 252/252 case A trace thật, 0 out-of-spec; 327/329 dòng NRTT đúng; câu UI / toast nguyên văn; Chờ đúng Q gốc, không khẳng định bằng lập luận GA bị bác
    attribution: 4      # trừ 1: 2 dòng NRTT lệch (SF-5), 15 chuỗi ngoặc kép không nguyên văn, P4 Điểm tự quyết #3 / #8 chưa cập nhật (SF-4), 6 case Q-bảng không nhắc ở Note (SF-6), 9 case B thiếu Lý do thêm (SF-3)
    contradiction: 5    # không case nào trái chữ NRTT; SF-1 / SF-2 / SF-4 chỉ là nhất quán nội bộ giữa artifact, theo tiền lệ đợt 1 giữ 5
    subtotal: 14
  quality:
    acCoverage: 5           # 51/51 mục AC (loại 7 ngoại lệ TP :523 do Hồng cho phép) có case A không Chờ; nghiêm: 51/58 = 87,9% (→ 3, total 79,3). BR 30/30, TOAST 5/7 (TOAST-10 link, TOAST-11 chỉ Chờ)
    caseCompleteness: 4     # 33/49 mã AC chỉ 1 lớp (AC một kịch bản / nhánh cùng loại), P4 bù mạnh ở BR-41/42/43/45 và BVA Chọn tất cả; tương đương đợt 1
    defectQuality: n/a      # design mode
    automationStability: n/a   # automationPresent: false
  total: 91                 # 40*(14/15) + 60*(avg(5,4)=4.5/5) = 37.33 + 54.00 = 91.33 -> 91
  gate: pass                # SCORING rule 1: 0 critical/high · rule 2: ⑤ = 5, không pass-without-evidence · rule 3: 91.33 >= 85
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # exit đợt 2 đạt; SF-1 đưa Hồng chốt cùng bước "dừng cho Hồng xem" trước đợt 3; SF-2…SF-7 sửa nhanh khi tiện, không chặn
```
