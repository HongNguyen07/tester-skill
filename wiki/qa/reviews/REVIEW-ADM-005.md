# REVIEW — ADM-005 Cấu hình điểm GOni theo tác vụ (qa-reviewer, design mode, loop 0)

| Mục | Giá trị |
| --- | --- |
| Ngày | 2026-12-12 |
| Reviewer | qa-reviewer (Phase 8, `/qa-orchestrator`) |
| Mode | design, shift-left (CHƯA execute: không có test run / defect; chưa cấu hình automation nên `defectQuality` và `automationStability` = n/a, loại khỏi avg) |
| Nguồn (AC-source) | `wiki/qa/features/ADM/_src/A005.md` (482 dòng, trích `A005:<dòng>`): đọc toàn bộ. AC mục 11 `A005:378-426` (AC01–AC31 do intake gán), Quy tắc `:223-244`, Ngoại lệ `:136-159` + `:206-213`, TB-01…03 `:347-349` |
| Artifact | `wiki/qa/test-cases/ADM-005.md` (571 dòng; 272 case = A 187 / B 85), `test-plans/TP-ADM-005.md`, `intake/INTAKE-ADM-005.md`, `test-cases/_parts-ADM-005/ID-MAP.md`, `features/ADM/_brief-orchestrator.md`, `wiki/SCORING.md`, mẫu so chuẩn `reviews/REVIEW-ADM-002.md`, `REVIEW-ADM-003.md` |
| Quyết định coi là đã chốt (Hồng 12/12) | shift-left Phase 2–3; 3 hard gate data-integrity + security-test + cross-service-e2e; GA-01…GA-13 đã duyệt; mã AC01…AC31 |
| Chưa duyệt | GA-14 (`INTAKE-ADM-005.md:391`), GA-15 (`:392`) — cả hai là quy ước thực thi |
| Không đọc | danh sách cấm của brief §5; không đọc payload thật (0 dòng payload trong file case: grep `<script` / `onerror` / `DROP TABLE` / `OR 1=1` / `alert(` = 0) |

Phương pháp: (1) script máy trên cả 272 dòng case (parse 15 ô/dòng): ID trùng, dải ID, Category / Round / Error Code, Trace trống, đánh số Expected theo bước, `ĐO & GHI` ở nhóm A, nhãn Chờ ↔ "KHÔNG tính phủ", thẻ `GA-nn` ở mọi ô so với Trace, Q-nn trong case so với bảng Q (:371-416), 359 cụm trích `A005:<dòng> "…"` đối chiếu `A005.md`, seed (CFG/GIA/GT/KQ/ENV/VT/C/A) so với TP §3.2, thống kê và ma trận BR/AC so với số đếm của tôi, near-duplicate (Jaccard Steps+Expected). (2) Đọc tay: toàn bộ nhóm A đã tóm tắt (Steps + Expected + cờ Chờ / Blocked / Gate) theo 6 dải ID, và toàn bộ 85 nhóm B. Không chạy được gì (chưa có build) nên mọi điểm là điểm thiết kế.

## 1. Kết luận

**Total 89/100 · gate: loop-back · 0 critical / 0 high · 2 must-fix (medium) · 9 should-fix · 2 nit.**

Gate = loop-back vì (a) `⑤ = 4 < 5` (hard gate theo SCORING.md), (b) còn 2 must-fix. Cả hai là sửa Expected / Trace / mã GA ở ~24 case, không thiết kế lại. Loop 1 nhỏ.

Điểm mạnh (tự đếm lại, không tin số trong file):
- Cấu trúc sạch: 272/272 dòng đủ 15 ô; 0 ID trùng; dải ID 001–032, 034–043, 071–121, 141–192, 211–261, 281–317, 351–389 (7 dải liền) khớp "Phân bố theo part" và ID-MAP; Round đều `Todo`, Error Code / Date / Tester trống; Expected đánh số theo bước 272/272 và mọi số đều có trong Steps; nhóm A 0 `ĐO & GHI`; nhóm B 85/85 Expected là `ĐO & GHI` hoặc `Chờ`, đều có `Loại: QA bổ sung` + `Lý do thêm`, Trace chỉ "(liên quan)". Thống kê (A 86/36/40/12/13, B 2/3/58/9/10/3; Chờ toàn phần A 4 + B 3; Chờ một phần A 4; "KHÔNG tính phủ" A 8 + B 3; Gate 82 / 20 / 17; Automation 66; `❓` 13 / 16; GA-01 38 case) khớp số đếm của tôi.
- Khoảng trống ID là chủ ý và nhất quán: chỉ 1 ID bị loại ([CHTV_033] → [CHTV_118]); script quét mọi `[CHTV_nnn]` trong file: duy nhất [CHTV_033] được nhắc ngoài dải (dòng 11, 302, 439, 571, đều là ghi chú loại bỏ). Không dùng lại số đã xoá.
- **Bài học đợt 1: GA ở mọi ô phải có trong Trace → đạt.** Quét Purpose / Precondition / Steps / Data / Expected / Note: 0 case nhắc `GA-nn` mà Trace thiếu (đợt 1 ADM-003 là 44, ADM-002 là 69).
- Trace thật: 0 `no-such-ac`. Mọi token Trace là AC01–AC31, Quy tắc 01–12, Ngoại lệ 01–08, TB-01…03, bước luồng, mục 8A–8C / 10A–10H / 13 / 15 / 16, `A002` / `A004` Quy tắc 15 (kiểm `A002.md:368`, `A004.md:329` có thật và tên quyền ở [CHTV_355] khớp), `DOC01:134`, `DOC05:18` (có thật). 0 `out-of-spec-case` ở mục A.
- Trích dẫn: 353 / 359 cụm `A005:<dòng> "…"` khớp nguyên văn đúng dòng. 6 cụm còn lại là diễn giải trong dấu "…" (SF-8).
- Seed: mọi mã CFG / GIA / GT / KQ / ENV / VT / A / DN / C dùng trong case đều có trong TP §3.2 (a)–(h) hoặc §3.1 (C1–C10: C4 `TP:204`, C7, C8, C9). 0 mã thiếu (đợt 1 ADM-003 thiếu 14).
- Quy ước Chờ đúng: nhóm A `Chờ Q` trong Expected = 8 case (233, 234, 244, 245, 292, 309, 311, 365) khớp 4 "Chờ toàn phần" + 4 "Chờ một phần"; "KHÔNG tính phủ" ở Note nhóm A = đúng 8 case đó; nhóm B 3 case (315, 316, 368). Không Chờ hàng loạt cho Q-01 / Q-02 / Q-04 / Q-05 / Q-06 (đặt GA + `Blocked` lúc chạy, Expected giữ chữ spec): đúng chỉ thị Hồng §8.1.
- AC coverage thật: 31/31 AC có ≥ 1 case nhóm A không Chờ toàn phần (xem bảng ở §3). Ma trận AC (`ADM-005.md:494-529`) và ma trận Quy tắc (`:475-493`) khớp Trace thật trừ 1 chỗ (SF-7).

## 2. Anti-hallucination

- **① Faithfulness = 5.** Không `no-such-ac`, không `out-of-spec-case`. Case mục B (85) đều ĐO & GHI / Chờ, không khẳng định như requirement. Các vế suy ra (gõ lại đúng số đã lưu, "Lưu bị chặn thì không có dòng Nhật ký 'Sửa'") có nguồn gốc rõ nhưng chưa ghi là "suy từ" (SF-2), không bịa.
- **② Attribution = 4.** Trừ 1: cách tạm của Q-34 ("đăng nhập lại nếu tải lại chưa thấy quyền mới") dùng ở [237], [242], [243] mà không có mã GA hay nhãn (MF-2); 4 case nhóm A chỉ có Trace "(liên quan)" ([357], [362], [364], [365]) kèm [365] khẳng định vế AC27 mà không dẫn GA-14 (SF-3); nhãn Q-35 / GA-15 chỉ có ở 8 case (MF-1).
- **⑤ Contradiction = 4.** Không case nào trái chữ spec: mâu thuẫn spec đã xử lý đúng (Q-04 `A005:329` ↔ `:394`: gõ không nhận / dán giữ chuỗi, lỗi khi Lưu, nhãn `[giả định Q-04: theo A005:394]` ở 095–100, 103, 363; Q-02 `A005:117`: nhãn ở 025, 028, 233; Q-38 `A005:234` ↔ `:225`: [358] chỉ kiểm Chat / Bài đăng / Báo giá = 1, ca ảnh nhiều lần với cấu hình 1·1·1·1 chỉ ở [368] nhóm B `Chờ Q-38`, các case ảnh khác dùng Ảnh = 10 / 15 theo `:225`). Trừ 1 vì lệch **trong nội bộ artifact**: (a) quy tắc Q-35 / GA-15 (lịch sử có thể gộp theo ngày) áp ở 8 case nhưng 19 case anh em vẫn khẳng định "dòng riêng cho từng lần tạo" (MF-1); (b) GA-01 đã duyệt viết "KHÔNG tính phủ cho tới khi ADM-006 bật" (`INTAKE:373`, `TP:164`) còn Note case viết "Blocked + phủ có điều kiện" (SF-4); (c) Q-30 chỉ cắm cờ ở [091] còn [143] cùng phụ thuộc mà không cờ (SF-1).
- **Subtotal = 13 / 15.**

## 3. Chất lượng

AC coverage thật (đối chiếu từng dòng `A005:378-426`; "A chính" = case nhóm A có AC làm mã chính, không "(liên quan)", không Chờ toàn phần):

| AC | Case A chính (đếm lại bằng script từ Trace) | Case liên quan thêm / ghi chú |
| --- | --- | --- |
| AC01 | 003–008, 010 | 011 |
| AC02 / AC03 / AC31 | 015, 016 / 024, 025, 026, 028 / 027, 028 | cần seed GIA (GA-02): `Blocked` nếu Dev chưa seed |
| AC04 | 012 | 013 (Quy tắc 01) |
| AC05 / AC06 | 071, 072 / 076–078 | 104, 149, 156, 362 |
| AC07 / AC08 / AC09 / AC11 | 281, 282, 295 / 293, 294, 295 / 298 / 302, 303 | **chỉ có case `Blocked` (GA-01)**: 0 case chạy được khi chưa có ADM-006 / C7; 299, 305, 365 chỉ "(liên quan)" |
| AC10 | 164 | 165, 365 |
| AC12 / AC13 / AC14 / AC15 | 090 / 092, 093, 095, 096 / 088 / 083 | AC12, AC14, AC15 mỗi AC 1 case lõi + biến thể Quy tắc 11 / Ngoại lệ 05 (100–103, 087, 101, 084, 085) |
| AC16 / AC17 / AC18 | 141–145 / 147–151 / 159–162 | |
| AC19 / AC20 | 211–213 / 223–225 | |
| AC21 / AC22 / AC23 | 226, 227 / 230–233 / 238–240 | 228, 229, 246 (R4 / nhật ký / R5); AC22 vế Q-13: 233 Chờ một phần, 234 Chờ toàn phần |
| AC24 | 246, 247, 248 | 310 |
| AC25 / AC26 / AC28 | 146 / 174–177 / 029–031 | 076 (AC25 chỉ "(liên quan)"), 178 |
| AC27 | 306, 307, 308 | **chỉ nhờ GA-14 (chưa duyệt, quy ước thực thi)**. Chấp nhận (§5.3); [365] bước 7 lặp vế này nhưng Trace "(liên quan)" |
| AC29 | 001, 002 | chạy đầu tiên, một lần, ENV-SACH (GA-13) |
| AC30 | 171, 172, 173 | |

- **acCoverage = 5.** 31/31 AC; 12/12 Quy tắc, 8/8 Ngoại lệ, 3/3 TB có case A. Phủ có điều kiện đã nêu ở `ADM-005.md:473` (37 case chờ ADM-006 / C7, 30 case chờ seed giá, ...), nhưng dòng 456 "AC đã phủ 31/31" chưa tách các AC chỉ phủ có điều kiện (SF-5).
- **caseCompleteness = 4.** Nhóm A: Positive 86 / Negative 36 / Edge 40 / UI 12 / Security 13. Nhóm hành vi quan trọng (biên số điểm 0 / 1 / 99999 / 100000 / 100001 / trần / trần + 1, nguyên tử ×5 kiểu lỗi, cùng sửa ×13, ma trận R0–R5, mất quyền, TB-01/02/03, hộp thoại rời trang ×8 đường, Lưu đôi ×3, đổi giá khi mở) đủ Happy / Edge / Error. Trừ 1: (a) vế bảo mật cốt lõi của `security-test` "hệ thống vẫn tự chặn mọi thao tác lưu thiếu quyền" (`A005:358`) chỉ có [244] (Chờ một phần) và [245] (Chờ toàn phần) vì Dev chưa cấp endpoint — thiết kế đúng nhưng hiện chưa có case nào chặn API chạy được; (b) AC27 chỉ có 3 case cùng một loại quan sát (không có Negative độc lập); (c) Q-30 chưa cắm đủ cờ (SF-1).
- defectQuality = n/a (chưa execute); automationStability = n/a (chưa cấu hình, loại khỏi avg).
- **Total = 40·(13/15) + 60·(4,5/5) = 34,7 + 54,0 = 88,7 ≈ 89.**
- weakDim = [].

## 4. Findings

### Must-fix

| # | Sev | Case · dòng | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| MF-1 | medium | **19 case nhóm A** (+ [248], [287] sửa dở) khẳng định "dòng lịch sử riêng cho từng lần tạo / từng kết quả" mà chưa có Q-35 / GA-15: [281] `ADM-005.md:209` (đã có Q-35 ở Note nhưng Expected vẫn "có dòng … của lần này"), [282] `:210`, [283] `:211`, [286] `:215`, [288] `:217`, [289] `:218`, [290] `:219` (như 281), [291] `:220`, [293] `:223`, [294] `:224`, [295] `:225`, [296] `:226`, [297] `:227`, [298] `:229`, [299] `:230`, [300] `:231`, [303] `:235`, [305] `:237`, [310] `:244`. Nặng nhất: [291] "lịch sử có 4 lần Dùng Goni đúng loại …", [295] "lịch sử: lần tạo cuộc 1 tổng 20, lần tạo cuộc 2 tổng 30", [300] "lần tạo bước 2 vẫn 10, lần tạo bước 4 vẫn tổng 30" (cùng ngày, cùng loại Ảnh), [298] / [299] "dòng lịch sử ở bước 3 vẫn ghi 10" (↔ `A004:394` "có thể gộp theo ngày ở lịch sử"; `INTAKE:353` Q-35; `:392` GA-15; chính [248] / [287] / [358] / [360] / [365] đã được sửa theo hướng không assert cách tách) | Nhóm A của hard gate data-integrity / cross-service-e2e khẳng định cách ghi dòng mà spec cho phép khác: khi chạy dễ Fail giả (đúng số dư nhưng lịch sử gộp). Merge agent chỉ sửa 2 / 21 case (248, 287) trong cụm; đồng thời 248 bước 5 và 287 bước 5 vẫn nói "tổng 2 điểm cho câu trả lời này" / "tổng 6 cho 3 câu trả lời" (cũng là tổng theo lần tạo, vỡ nếu gộp theo ngày) | Với 19 case trên cộng [248], [287]: đổi vế lịch sử thành chuẩn GA-15 "số dư trước / sau + tổng giao dịch 'Dùng Goni' của đúng loại tác vụ **tăng** đúng N (ghi riêng hoặc gộp theo ngày — nhãn tác vụ vẫn phải có)"; thêm `GA-15` vào Trace + Note "phủ có điều kiện (GA-15 chờ duyệt)" (hoặc, nếu Hồng không duyệt GA-15, nhãn `[giả định Q-35]`); bổ sung các case này vào cột "Case liên quan" của Q-35 (`ADM-005.md:411`, `INTAKE:353`) và vào danh sách GA-15 (`:429`, `INTAKE:392`). Phần "không có dòng điều chỉnh / hoàn" ([299], [300], [301], [302], [304]) là khẳng định âm, giữ nguyên |
| MF-2 | medium | [237] `ADM-005.md:194` (Steps 2 cứng "đăng xuất, đăng nhập lại"), [242] `:200`, [243] `:201` (Steps 2 "nếu vẫn … thì đăng xuất / đăng nhập lại — Q-34"), [258] nhóm B `:331` (↔ `INTAKE-ADM-005.md:352` Q-34) | Cách tạm "đăng nhập lại nếu tải lại chưa thấy quyền mới" là quy ước thực thi nhưng không có mã GA và không có nhãn `[giả định Q-34]`: Trace của 237 / 242 / 243 chỉ có GA-06 (GA-06 `INTAKE:378` không nói đến việc đăng nhập lại). [237] còn đăng xuất bắt buộc (không điều kiện), khác [242] / [243]. Cùng loại với GA-14 / GA-15 (quy ước thực thi, không đổi Expected) vốn được đặt mã riêng; cùng chỗ yếu bài học đợt 1 "giả định phải có mã / nhãn" | Chọn 1: (i) đề xuất **GA-16** (mới, chờ duyệt) ở `INTAKE §9` "đăng nhập lại khi tải lại chưa thấy đổi quyền — quy ước thực thi, ghi lại bước nào thấy quyền mới", thêm `GA-16` vào Trace 237 / 242 / 243 / 258 và Note "phủ có điều kiện (GA-16 chờ duyệt)"; hoặc (ii) nhãn `[giả định Q-34]` ngay tại Steps 2 của 237 / 242 / 243. Đồng nhất [237] với cách "tải lại trước, đăng nhập lại nếu chưa thấy" của 242 / 243 |

### Should-fix

| # | Sev | Chỗ | Vấn đề | Sửa |
| --- | --- | --- | --- | --- |
| SF-1 | medium | [143] `ADM-005.md:121` (↔ [091] `:101`, Q-30 `:406`) | [143] (A) Steps 1–2: chỉ xoá trống ô Bài đăng rồi bấm Lưu, Expected 2 khẳng định lỗi "Số điểm không được để trống." — đúng phụ thuộc Q-30 mà [091] đã cắm `❓ Q-30` + "nếu Lưu tắt thì bước 3 Blocked". [143] không có cờ nào; bảng Q-30 chỉ liệt 091 / 120 / 186 | Thêm `❓ Q-30` vào Note [143] + "nếu nút Lưu tắt khi chỉ có ô trống thì bước 2 Blocked"; thêm [143] vào bảng Q-30 (hoặc đổi Steps: sửa thêm ô khác như [090]) |
| SF-2 | medium | [169] `:151`, [170] `:152`, [213] `:166`, [240] `:198` | Nhóm A khẳng định "lưu thất bại (ô trống / mất mạng / TB-01 / TB-03) không có dòng 'Sửa Điểm GOni theo tác vụ' mới", Note dẫn `A005:242` — câu này chỉ nói "mỗi lần lưu ghi một dòng". Vế "lần không lưu được không ghi" suy ra từ Quy tắc 10 + 11 + `A005:284` (📌 lưu cứng trước / sau), không có chữ riêng (ADM-002 loop 0 MF-1 đã gặp đúng kiểu này). Mức rủi ro thấp hơn vì suy luận chặt | Ghi rõ "(suy từ Quy tắc 10 + 11 + 8C)" ở Nguồn, hoặc mở rộng GA-10 một dòng "lần lưu thất bại không ghi dòng 'Sửa …'" |
| SF-3 | medium | [365] `:270` (E2E gate), [357] `:257`, [362] `:266`, [364] `:268` | 4 case nhóm A chỉ có Trace "(liên quan)" (skill: nhóm A phải có ≥ 1 mục chính). [365] bước 7 khẳng định "không có thông báo đẩy / chuông" từ giờ T tới hết bước 6 (khác cửa sổ 10 phút của GA-14) mà Trace không có GA-14 và AC27 chỉ "(liên quan)" | [365]: đưa `Quy tắc 05 · AC07 · AC10 · AC27` lên làm mã chính, thêm `GA-14` (+ Note "cửa sổ quan sát") cho bước 7. [357] → `Quy tắc 10`; [362] → AC05 / AC06 hoặc chuyển nhóm B; [364] → `Quy tắc 12` / AC17 |
| SF-4 | low | [248] `:207`, [358] `:259` (↔ `INTAKE:373`, `TP:164`) | (a) Note còn mẩu thừa "(chuẩn hoá khi gộp)" (2 chỗ). (b) Note đổi chữ GA-01 từ "KHÔNG tính phủ cho tới khi ADM-006 bật" sang "Blocked + tính phủ có điều kiện GA-01": đúng nghĩa (xem §5.1) nhưng INTAKE / TP chưa đồng bộ, và 36 case GA-01 còn lại chỉ ghi "Blocked" | Xoá "(chuẩn hoá khi gộp)"; thêm 1 dòng vào INTAKE §9 GA-01 + `TP §1.4` "Note ghi 'Blocked, phủ có điều kiện' tương đương 'KHÔNG tính phủ cho tới khi ADM-006 bật'" |
| SF-5 | low | `ADM-005.md:456`, `:473` (Thống kê) | "AC đã phủ 31/31" chưa tách AC chỉ phủ có điều kiện: AC07, AC08, AC09, AC11 (chỉ case `Blocked` GA-01), AC27 (GA-14), AC02 / AC03 / AC05 / AC31 (seed GA-02), AC29 (ENV-SACH GA-13). Dòng `:450` chỉ đếm GA-14 / GA-15 | Thêm 1 dòng "AC phủ có điều kiện (GA-01 / GA-02 / GA-13 / GA-14)" kèm danh sách |
| SF-6 | low | `INTAKE-ADM-005.md:449-459` (YAML §12), `TP-ADM-005.md:7`, `:158-178`, `:352-362` | **Đã biết.** YAML: `questions.total: 22` (thực 40), `assumptions` chỉ GA-01…13 (thiếu GA-14 / GA-15), `estimate` "chia 4 part" (thực 6 part), `status: high-risk-pending-confirmation`. TP: `status: Draft`; §1.4 chỉ GA-01…13, §4.2 Exit chỉ biết "Chờ" / "KHÔNG tính phủ (chờ duyệt GA mới)" mà chưa có hạng "phủ có điều kiện (GA-14 / 15 chờ duyệt)" | Cập nhật YAML; TP thêm GA-14 / GA-15 (+ GA-16 nếu chọn hướng MF-2) ở §1.4 và hạng "phủ có điều kiện" ở §4.2; chuyển `Ready` khi đóng loop |
| SF-7 | low | `ADM-005.md:522` (ma trận AC25) ↔ [076] `:82` | Ma trận liệt [076] là case phủ AC25, nhưng Trace [076] là "AC25 (liên quan)" (chỉ [146] có AC25 chính). Phủ AC25 vẫn đủ nhờ [146] | Bỏ 076 khỏi cột "Case phủ" hoặc đưa AC25 lên mã chính |
| SF-8 | low | [026] `:67`, [301] `:232`, [233] `:189`, trích dẫn: [004] `:42`, [031] `:74`, [037] `:281`, [091] `:101`, [103] `:116`, [165] `:147` | (a) [026] Expected bước 3 nhắc câu "Chưa có giá mỗi điểm GOni. …" không có `[giả định Q-02: theo A005:117]` (025 / 028 / 233 có). (b) [301] Expected số dư không có `[giả định Q-01]` (31 / 32 case GA-01 có). (c) [233] đòi trạng thái chưa có giá nhưng Trace không có GA-02. (d) 6 cụm trích là diễn giải trong "…" (004, 031, 037, 091, 103, 165) và [165] dẫn `A005:88` trong khi chữ ở `:87` | Bổ sung nhãn / GA; sửa dòng / bỏ dấu "…" |
| SF-9 | low | [074] `:80` ↔ [008] `:46` | Chồng nhau ở bước 2 (2 nút tắt, không "Đã sửa"). ID-MAP (`:19`) giữ cả hai: đồng ý (008 là AC01 hiển thị; 074 là Quy tắc 11 bấm Lưu khi không đổi, thêm bước 3–4 và so "Cập nhật lần cuối"). Chỉ nên bỏ vế quan sát nút ở [074] bước 2 hoặc ghi "như [008]" để lúc chạy không đo hai lần | Tuỳ chọn |

### Nit
- N-1 Biến thể giá trị cùng mẫu: [081] (Ảnh = 0) ↔ [089] (cả 4 = 0), [082] (1) ↔ [084] (99999) ↔ [085] (100001): Jaccard 0,85–0,94 nhưng khác dữ liệu và khác biên, giữ; có thể chạy dạng data-driven.
- N-2 `TP-ADM-005.md:322` ghi C12 (đặt lại số dư) dùng cho [CHTV_248]; case 248 không nhắc C12 (dùng "ghi số dư trước"). Không đổi kết quả.

## 5. Trả lời các điểm orchestrator yêu cầu kiểm

1. **Hai tự sửa của agent gộp.**
   - Note [248] / [358] đổi "KHÔNG tính phủ cho tới ADM-006 bật" → "Blocked lúc chạy + phủ có điều kiện (GA-01)": **đúng hướng, chấp nhận.** Hồng đã duyệt GA-01 và brief §4 / §8.4 cấm Chờ hàng loạt khi Q chặn toàn cục, Expected phải là khẳng định (nhóm A); `TP §4.2` vốn xử "Blocked ≠ Pass, không sign-off". Ý nghĩa tương đương, chỉ lệch chữ so với `INTAKE:373` / `TP:164` và mới nêu rõ ở 2 / 38 case (SF-4); riêng Expected / Trace không bị đổi. Không phải lỗi.
   - Bỏ vế "cách tách dòng lịch sử" ở Expected [248], [287]: **đúng** (Q-35 mở, `A004:394`), nhưng **chưa đủ**: (i) vẫn còn "tổng 2 điểm cho câu trả lời này" / "tổng 6 cho 3 câu" ở bước 5 (là tổng theo lần tạo); (ii) 19 case anh em khác chưa sửa → MF-1.
2. **ID có khoảng trống giữa dải part:** chủ ý, nhất quán, không phải lỗi (xem §1).
3. **AC27 chỉ phủ bởi [306]–[308] dựa GA-14 (chưa duyệt):** chấp nhận. GA-14 chỉ chọn cửa sổ quan sát (10 phút) — Expected "không chuông / không đẩy" nguyên văn `A005:233`, `:418`, không bị GA-14 đổi; tiền lệ ADM-002 loop 1 (GA quy ước thực thi vẫn tính phủ có điều kiện, đổi kỳ vọng mới "KHÔNG tính phủ"). Điều kiện kèm: Hồng duyệt hoặc bỏ GA-14 trước sign-off, ghi AC27 vào dòng "phủ có điều kiện" (SF-5), và [365] bước 7 phải dẫn GA-14 (SF-3). Cũng cần app khách + Q-18.
4. **Q-34 ở [237], [242], [243]:** chưa có mã GA, cũng không nhãn (MF-2). Đây là điểm yếu duy nhất của bài học "giả định phải có mã" mà thật sự sót, vì mọi quy ước thực thi khác đã có mã (GA-09 … GA-15).
5. **[008] ↔ [074]:** giữ cả hai, chỉ chồng bước 2 (SF-9).
6. **Mâu thuẫn spec:** Q-04 xử lý đúng (GA-04 + nhãn 095–100, 103, 363; gõ / dán tách rõ; 092–094 không cần nhãn vì `:329` và `:394` đều cho "không nhận dấu trừ, dấu thập phân"). Q-38: [358] chọn đúng điểm không đụng mâu thuẫn, [368] nhóm B `Chờ Q-38`. Q-02: nhãn có ở 3 / 4 chỗ (SF-8a).
7. **Hard gate đủ case:** data-integrity 82 case A (nguyên tử 090 / 100–103, biên 083–087, cùng sửa 211–225, Lưu đôi 171–173, áp dụng ngay / không bù 281–305, Nhật ký 164–170); security-test 20 case A (R0–R5, mở thẳng URL, mất quyền 238–243, XSS / chuỗi lệnh 098–099, không dùng chung quyền cũ 228, 356); cross-service-e2e 17 case A (281–310 + 365 gộp). Đủ về thiết kế. Caveat: API-level security chỉ [244] / [245] (Chờ, chờ Dev cấp endpoint); cross-service-e2e toàn bộ `Blocked` đến khi có ADM-006 + C7 (TP §4.2 đã nêu).
8. **Seed khớp TP:** 0 mã thiếu (§1). `PC-SP-01`: mọi case Lưu / Huỷ thành công đều "không toast", đúng spec; cảnh báo của planner (bản dev còn toast) là lỗi của build, không phải artifact.

## 6. Điểm cần Hồng biết (không phải lỗi artifact)

1. **GA-14, GA-15 chưa duyệt** (và GA-16 nếu chọn hướng MF-2): cả ba là quy ước thực thi, không đổi kỳ vọng. Không duyệt: case vẫn chạy, chỉ bỏ điều kiện quan sát / đối chiếu. AC27 (GA-14) và nhóm lịch sử điểm (GA-15) là hai chỗ ảnh hưởng nhiều nhất.
2. **Chặn sign-off, không chặn design:** ADM-006 / C7 (AC07–AC09, AC11 chỉ có case `Blocked`: gate cross-service-e2e chưa ký được), Dev seed giá (GA-02), ENV-SACH (GA-13), C5 giữ tác vụ (GA-11, 7 case), endpoint kiểm quyền (security-test: [244], [245]), C13 ép lỗi hệ thống ([178]).
3. **Mâu thuẫn spec còn mở:** Q-04 (nhập liệu), Q-38 (`A005:234` ↔ `:225`: cấu hình ban đầu 1·1·1·1 "mỗi lượt 1 điểm" ↔ "4 ảnh trừ 4×"; một lượt tạo nhiều ảnh đổi cách tính ngay khi ADM-006 bật dù số vẫn 1 — nên báo nội bộ / chỉnh Ảnh trước khi bật), Q-01 (`:386-390` kiểm số bị trừ ↔ `:478` "chưa trừ điểm của khách").

## 7. Hành động tiếp

`gate: loop-back` (loopIteration 0). Việc cho `qa-test-case-writer`: MF-1, MF-2, SF-1, SF-2, SF-3, SF-4(a), SF-5, SF-7, SF-8, SF-9 (tuỳ chọn). Việc cho orchestrator / `qa-intake-classifier` + `qa-test-planner`: GA-16 đề xuất (nếu chọn hướng i), SF-4(b), SF-6. Re-review sau loop 1 chỉ cần kiểm lại: 21 case MF-1 (19 + [248], [287]), 4 case MF-2, [143], [169] / [170] / [213] / [240], [357] / [362] / [364] / [365], Thống kê (`:450`, `:456`), YAML + TP.

```yaml
status: must-fix
mode: design
featureId: "ADM-005"
loopIteration: 0
score:
  antiHallucination:
    faithfulness: 5
    attribution: 4
    contradiction: 4
    subtotal: 13
  quality:
    acCoverage: 5
    caseCompleteness: 4
    defectQuality: n/a
    automationStability: n/a
  total: 89
  gate: loop-back
  weakDim: []
nextAction: loop-back-to-qa-test-case-writer
```

---

# Loop 1 — re-review (qa-reviewer, design mode, loopIteration 1)

Phạm vi: chỉ kiểm các mục loop 0 yêu cầu (§7) + bất biến toàn file sau khi writer sửa 45 case. Đọc trực tiếp `ADM-005.md`, `INTAKE-ADM-005.md`, `TP-ADM-005.md`; đối chiếu bản trước loop 1 (`ADM-005.before.md` trong scratchpad) để biết case nào đổi. Không đọc file cấm, không đụng ADM-004.

## L1. Kết luận

**Total 94/100 · gate: pass · 0 must-fix · 0 critical / high · còn 4 nit (không chặn).**

Cả 2 must-fix loop 0 (MF-1, MF-2) và 8 / 9 should-fix đã đóng; SF-9 là tuỳ chọn, writer không làm (chấp nhận). `⑤ = 5` nên hard gate thoả; ② không còn finding thiếu evidence.

Bất biến sau sửa (tự đếm lại bằng script trên file hiện tại):
- Vẫn 272 case, A 187 / B 85, ID không đổi, 0 ID trùng, 272/272 dòng đủ 15 ô.
- GA nhắc ở bất kỳ ô nào đều có trong Trace: 0 vi phạm (kể cả GA-14 / GA-15 / GA-16).
- Nhóm A không có Expected `ĐO & GHI`; `Chờ Q` ↔ "KHÔNG tính phủ" vẫn khớp (8 case A, 3 case B).
- Expected vẫn đánh số theo Steps ở các case đã sửa.
- Thống kê: GA-14 / GA-15 / GA-16 ở nhóm A = 4 / 24 / 3, nhóm B = 1 / 1 / 1; khớp INTAKE §9 và TP §1.4.

## L2. Đóng từng finding loop 0

| Finding | Kết quả | Bằng chứng (đọc lại trên disk) |
|---|---|---|
| MF-1 (21 case Q-35 / GA-15) | **Đóng** | 21 case (281–283, 286, 288–291, 293–300, 303, 305, 310) + [248] bước 5 + [287] bước 5: Expected nay khẳng định số dư trước / sau + tổng "Dùng Goni" đúng loại tăng đúng N, ghi rõ "ghi riêng hoặc gộp theo ngày đều đạt, có nhãn tác vụ"; Trace có GA-15 ở cả 24 case A (+ [368] nhóm B). Không còn "dòng riêng cho từng lần tạo". INTAKE Q-35 / GA-15 (dòng 353-355) liệt cùng danh sách 24 + 1. |
| MF-2 (Q-34 không có GA) | **Đóng** | GA-16 mới: INTAKE §9 dòng 393, TP §1.4 dòng 179; Trace [237], [242], [243] có GA-16; [258] nhóm B có GA-16 và là nơi ĐO & GHI thời điểm hiệu lực thật. Kỳ vọng nghiệp vụ giữ nguyên chữ spec (`A005:157-158`, `:355-356`, `:449`), không AC nào chỉ phủ nhờ GA-16. |
| SF-1 ([143] / Q-30) | Đóng | [143] có cờ `❓ Q-30` + "Lưu tắt thì bước 3 Blocked" như [091]; bảng Q-30 đã thêm 143. |
| SF-2 ([169], [170], [213], [240]) | Đóng | Vế "lần không lưu được không ghi dòng Sửa" nay ghi rõ suy từ Quy tắc 10 + 11 + `A005:284`, không gán cho `A005:242`. |
| SF-3 ([357], [362], [364], [365]) | Đóng | Mỗi case có ≥ 1 mục chính ở Trace; [365] Trace nay `Quy tắc 05 · AC07 · AC10 · AC27 · GA-01 · GA-02 · GA-08 · GA-10 · GA-14 · GA-15` (bước 7 dẫn GA-14). |
| SF-4 ([248], [358]; INTAKE / TP) | Đóng | "(chuẩn hoá khi gộp)" còn đúng 1 chỗ, là dòng lịch sử thay đổi `ADM-005.md:575` (nhắc việc đã xoá, không phải nội dung case). INTAKE `:373` và TP §1.4 GA-01 đã thêm câu tương đương "Blocked / phủ có điều kiện GA-01 = KHÔNG tính phủ cho tới khi ADM-006 bật". |
| SF-5 (Thống kê) | Đóng | `ADM-005.md:458`: "AC phủ đầy đủ 22/31" + "AC phủ có điều kiện 9/31" (AC07–AC09, AC11 GA-01; AC27 GA-14; AC02, AC03, AC31 GA-02; AC29 GA-13); dòng GA-14 / 15 / 16 có đủ. TP §4.2 `:357` nêu lại 22 / 9 cùng danh sách, khớp. |
| SF-6 (YAML INTAKE, TP) | Đóng | INTAKE YAML: `questions.total: 40`, `assumptions` có GA-14/15/16, `estimate` 272 case / 6 part. TP §1.4 tiêu đề "GA-01…GA-16" + 3 dòng mới (`:177-179`); §4.2 thêm hạng "phủ có điều kiện (GA-14 / 15 / 16 chờ duyệt)" kèm cách xử lý nếu Hồng bỏ GA. TP `status: Draft` và INTAKE `status: high-risk-pending-confirmation` giữ nguyên: đúng, vì chưa duyệt / chưa thực thi (không phải lỗi). |
| SF-7 ([076] / ma trận AC25) | Đóng | Ma trận không còn liệt [076] là case phủ chính AC25 (chỉ [146]). |
| SF-8 ([026], [301], [233], [165]) | Đóng | [026] có `[giả định Q-02: theo A005:117]`; [301] có `[giả định Q-01]`; [233] bỏ vế đòi trạng thái ngoài spec; [165] diễn giải được ghi rõ là diễn giải. |
| SF-9 ([074] ↔ [008]) | Không làm (tuỳ chọn) | [074] bước 2 vẫn quan sát 2 nút như [008]. Chấp nhận: ID-MAP đã chốt giữ cả hai; chỉ tốn 1 lần nhìn lúc chạy. |
| N-2 (C12 ở `TP:325` — dòng đã dịch từ 322) | Giữ là nit | `grep C12` trong `ADM-005.md` không có case nào nhắc C12 (9 hit đều là chuỗi "AC12"). [248] dùng "ghi số dư trước". Không đổi kết quả. |

## L3. Phán quyết 4 điểm lệch của writer

- **(a) AC05 vẫn "phủ đầy đủ" nhờ [072] không cần seed giá: CHẤP NHẬN.** [072] có Trace AC05 chính và không cần seed giá (GA-02), nên AC05 không rơi vào hạng phủ có điều kiện; con số 22 / 9 nhất quán giữa Thống kê, TP §4.2 và INTAKE. Ghi nhận (nit L4-1): vế "≈ 3.000 ₫" của AC05 chỉ chạy ở [071] (phụ thuộc GA-02); nếu GA-02 bị bác thì vế đó mới mất, không phải toàn AC.
- **(b) GA-15 / GA-16 không thêm AC "phủ có điều kiện" mới: CHẤP NHẬN.** GA-15 chỉ chọn cách đối chiếu (số dư + tổng theo loại) cho các case vốn đã thuộc AC07–AC09, AC11 (đã có điều kiện GA-01) và AC10 / Quy tắc 05; GA-16 chỉ chọn thủ tục tải lại / đăng nhập lại cho AC thuộc P4 và mọi AC đó còn case khác không cần GA-16. Cả hai không đổi kỳ vọng, nên theo tiền lệ ADM-002 loop 1 là quy ước thực thi (phủ có điều kiện ở mức case), không nâng thêm AC vào nhóm 9.
- **(c) [302] giữ vế phủ định "không có dòng 'Dùng Goni' trừ > 0 cho câu trả lời này": CHẤP NHẬN.** Đây là vế đúng chữ spec (Chat = 0 thì không trừ) và không phụ thuộc cách ghi / gộp dòng (Q-35): "không có dòng trừ > 0" đúng cả khi ghi riêng lẫn gộp theo ngày. Nit L4-2: nên bổ sung vào bước đối chiếu "tổng 'Dùng Goni' loại Chat không đổi so với mốc" để vế này cũng chịu được trường hợp gộp theo ngày.
- **(d) N-2 (C12) chưa sửa: CHẤP NHẬN** là nit, không chặn gate (không đổi kết quả thực thi, [248] vẫn đủ để chạy).

## L4. Nit còn lại (không chặn, không cần loop 2)

- L4-1: vế "≈ 3.000 ₫" của AC05 chỉ có [071] và phụ thuộc GA-02 (xem (a)).
- L4-2: [302] thêm mốc tổng Chat trước / sau cho vế phủ định (xem (c)).
- L4-3: Quy tắc 06 phụ thuộc GA-14 ở [306]–[308], [365] bước 7 nhưng ma trận Quy tắc không đánh dấu "có điều kiện"; chỉ là chú thích.
- L4-4: N-2 (C12, `TP-ADM-005.md:325`) và SF-9 ([074] bước 2) như trên.

## L5. Điểm cần Hồng biết

1. Chờ Hồng duyệt hoặc bỏ **GA-14, GA-15, GA-16** (cả ba chỉ là quy ước thực thi; bỏ thì case vẫn chạy, chỉ mất điều kiện quan sát / đối chiếu). Quyết định trước sign-off, không chặn thiết kế.
2. 8 case nhóm A vẫn `Chờ Q` (233, 234, 244, 245, 292, 309, 311, 365 bước liên quan) + 3 case B Chờ (315, 316, 368): đợi BA trả lời, như loop 0.
3. Các mâu thuẫn spec Q-04, Q-38, Q-02, Q-01 không đổi so với loop 0 (đã xử lý bằng nhãn giả định).
4. 3 hard gate (`data-integrity`, `security-test`, `cross-service-e2e`) vẫn đủ case thiết kế; phần chạy được phụ thuộc ADM-006 + C7 và endpoint Dev (như loop 0).

## L6. Score loop 1

```yaml
status: ok
mode: design
featureId: "ADM-005"
loopIteration: 1
score:
  antiHallucination:
    faithfulness: 5
    attribution: 5
    contradiction: 5
    subtotal: 15
  quality:
    acCoverage: 5
    caseCompleteness: 4     # giữ 4: security-test chặn API chỉ có [244] / [245] (Chờ, chờ Dev), AC27 chỉ 1 loại quan sát; Q-30 đã cắm đủ cờ
    defectQuality: n/a
    automationStability: n/a
  total: 94                 # 40*(15/15) + 60*(4.5/5)
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```
