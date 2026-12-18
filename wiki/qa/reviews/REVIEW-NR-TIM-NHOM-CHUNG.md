# REVIEW-NR-TIM-NHOM-CHUNG (TNCH, Z06) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-NR-TIM-NHOM-CHUNG.md` + `wiki/qa/test-cases/NR-TIM-NHOM-CHUNG.md` (219 case = A 180 / B 39, mã TNCH, gộp 6 part) + `wiki/qa/intake/INTAKE-NR-TIM-NHOM-CHUNG.md` (có Q-21…Q-35 bổ sung Phase 3). Nguồn: `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung tìm kiếm nhóm chung theo tên thành viên.md` (143 dòng, tiền tố `ZTN:`; BR-01…14 ở dòng 74-87, AC-n ở dòng 92+n).
- Mode: design · shift-left · lane high-risk (hard gate `security-test`) · loopIteration 0 · reviewer: qa-reviewer · 2026-12-18 · read-only (không sửa case / plan / intake). Chuẩn chấm: brief `OUTLINE-1712/_brief-orchestrator.md` §4–§8, `wiki/SCORING.md`, skill `qa-test-case-writing`.
- Kết quả: **gate pass, total 94 (cách đếm loại 5 AC chỉ còn Chờ Q — xem mục 1; đếm nghiêm = 82)**; 0 critical / high; 2 must-fix medium (không chặn gate); 5 should-fix; 6 nit / ghi chú TP.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① mọi Trace BR/AC/GA là mã có thật (BR-01…19 theo INTAKE §2.1, AC-01…45 khớp ZTN:93-137, GA-01…12 Hồng duyệt); 0 no-such-ac; 0 out-of-spec ở nhóm A; GA-13/GA-14 KHÔNG xuất hiện ở Trace / Expected nào (chỉ ở ghi chú đầu file :5 và Quy ước :461 với chữ "chưa duyệt")
    attribution: 5      # ② mọi trích ZTN:<dòng> + G017/G003/G002/G001/G032 đối chiếu đúng dòng (1 trích G017:362 hơi lệch — nit N-2); Thống kê / ma trận khớp thực đếm; 0 finding không có file:line
    contradiction: 5    # ⑤ 0 Expected trái spec / trái TP §3.6-3.7; tự tính lại từ seed 0 lệch; phần mơ hồ đều Chờ Q + "KHÔNG tính phủ"
    subtotal: 15
  quality:
    acCoverage: 5       # CÁCH ĐẾM LOẠI AC chỉ còn case Chờ Q: 40/40 AC còn lại có >=1 case nhóm A không Chờ. NGHIÊM: 40/45 = 88,9% -> 3 (AC-03, 11, 12, 34, 40 chỉ có case Chờ Q-17 / Q-05)
    caseCompleteness: 4 # Happy/Edge/Error đủ ở hầu hết AC; vài AC chỉ có Chờ cho nhánh Error / Edge (SF-4) và 1 AC thiếu Edge thật sự
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 94             # 40*(15/15) + 60*(4.5/5) = 40 + 54 ; nghiêm: 40 + 60*(3.5/5) = 82
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # áp MF-1, MF-2 (vá cơ học bằng writer) trước khi commit; không cần re-review đầy đủ
```

**Ghi chú về acCoverage (cần orchestrator / Hồng biết).** 5 AC (AC-03, AC-12, AC-34, AC-40 do Q-17 "tên theo nguồn"; AC-11 do Q-05 "chưa xác nhận cùng nhóm") chỉ có case `Chờ` — đúng quyết định shift-left của Hồng (brief §7: "Expected `Chờ Q-nn`, Note KHÔNG tính phủ", không thu hẹp phạm vi). Case đã viết đủ bước + dữ liệu, chỉ thiếu kỳ vọng chốt. Theo tiền lệ DOT2 / DOT3 của NR-THONG-TIN-TK-NHOM-CHUNG, tôi chấm acCoverage 5 trên mẫu số đã loại các AC này và nêu thẳng số nghiêm. **Số nghiêm: 40/45 → acCoverage 3 → total 82 < 85 → công thức cho loop-back.** Loop-back không giải được vì nguyên nhân nằm ở Q chưa chốt (writer không có thông tin mới) — nếu orchestrator muốn dùng số nghiêm thì nextAction đúng là `escalate-user` (gửi Q-17, Q-05 cho BA), không re-run writer. Trong cả hai cách: 0 critical/high, ⑤ = 5, không có finding thiếu evidence.

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 219 hàng `[TNCH_nnn]` (001–219 liên tục, không trùng), mọi hàng đủ 15 ô; Round 1/2/3 = 219 `Todo`; Error Code / Date / Tester trống 219/219; Expected: mọi dòng bắt đầu bằng số bước có trong Steps; 0 "ĐO & GHI" ở nhóm A; nhóm B 100% "Ưu tiên" + "Loại: QA bổ sung" |
| Thống kê (`NR-TIM-NHOM-CHUNG.md:333-349`) | Khớp thực đếm: A 180 / B 39; A Positive 60 / Negative 27 / Edge 62 / UI 4 / Security 27; B Positive 2 / Negative 1 / Edge 15 / UI 11 / Security 7 / Performance 3; Chờ = 22 (A 22, B 0), mọi case Chờ đều có `❓ Cần chốt` + Note "KHÔNG tính phủ" (43 case nhắc "Cần chốt" gồm cả 21 case không chặn: Q-nn ghi nhận, Expected vẫn khẳng định theo spec); Ưu tiên P1 121 / P2 66 / P3 32 |
| Hard gate `security-test` | Danh sách nhóm A ở `:349` = 44 case, trùng khớp 44/44 với số case có Category Security hoặc Note "security-test"; nhóm B Security = 7 ([184], [188], [189], [192], [193], [194], [212]). Đọc toàn bộ 44 + 7 case |
| Trace → nguồn | BR 19/19, AC 45/45 có ở ma trận (`:351-425`); 40/45 AC có case A không Chờ; 4/4 OOS đã phủ phủ định; GA chỉ 01…12, Trace có GA khi Expected dựa GA |
| GA-13 / GA-14 | grep toàn file: chỉ ở `:5` (cảnh báo), `:12` (căn cứ), `:35`/`:71`/`:174`/`:184` (cột mục đích [007], [038], [126], [134] — chỉ là chữ trong mô tả, không phải Trace/Expected), `:300`, `:302`, `:461`, `:485`. **0 Expected / Trace dựa GA-13 hoặc GA-14.** GA-14 chỉ ở Precondition như ràng buộc dựng seed. Phụ thuộc còn sót: [074] bước 3 (MF-1) |
| Trích nguồn | Đối chiếu nguyên văn ≥ 60 trích `ZTN:` (BR `:74-87`, AC `:93-137`, OOS, changelog `:143`) và G017 / G003 / G002 / G001 / G032 — khớp, trừ N-2 |
| Payload | 0 payload; case API ([085]–[091]) mô tả bằng lời, ghi "brief §5" |
| Q ↔ case | Bảng Q (`:291-331`) khớp Note từng case; Q-04 (cache 30 giây G017 BR22/23) 5 case Chờ ([022], [024], [079], [083], [143]); Q-05 2 ([055], [056]); Q-06 3 ([097], [133], [180]); Q-17 8 ([017], [018], [051], [052], [057], [069], …); Q-22 (seed trùng tên TK) khai ở TP |
| Mẫu đối chiếu nguồn từng dòng | ≥ 35 case A không Chờ đọc đối chiếu (gồm [001]–[009], [038]–[050], [058]–[065], [070]–[078], [084]–[090], [111], [118], [126], [134], [140], [142]) + 22/22 case Chờ + 44/44 case security. Sai lệch tìm thấy: MF-1, MF-2, SF-1…SF-5, N-1…N-6 |

## 3. Tự tính lại kết quả tìm từ seed (TP §3.4-3.5, §3.6-3.7)

Mô hình hoá seed bằng script (khớp không dấu / có dấu, bỏ nhóm giải tán, nguồn rời, người khớp rời, người khớp = tài khoản nguồn; lọc phạm vi trước gộp; Admin: phần phụ trách trước, còn lại mới nhất trước; nhân sự: theo ZA rồi mã nhóm). 15 từ khoá, 0 lệch so với Expected của case:

| Từ khoá · vai | Kết quả tính lại | Case đối chiếu | Khớp |
| --- | --- | --- | --- |
| `Trúc` · NS1 | 2 dòng: G02 (ZA-01) → G03 (ZA-03); G04 (NS5) bị loại | [060], [007]–[009] | Khớp |
| `Hải Đăng` · NS1 / ADM1 | NS1: 1 (G22); ADM1: 4 (G22 → G21 → G20 → G19) | [085] (NS1), [038]–[045] (nhóm Hải Đăng) | Khớp |
| `Bảo Thy` · NS1 | 1 dòng gộp G23 (ZA-01 + 02 + 04) | [111] bước 2 | Khớp |
| `Thục Đan` · NS1 | 2 dòng G95 (5 nguồn), G96 (8 nguồn) | [111] bước 3 | Khớp |
| `Quyên` · NS1 | 5 dòng nhóm (GQ1…GQ5) + 7 liên hệ cá nhân = 12 | [111] bước 4 | Khớp |
| `Gia Khiêm` · ADM1 | 1 dòng gộp G24 (ZA-03 + 04 + 05) | [074], [069] | Khớp (xem MF-1) |
| `Vĩnh Khang` · ADM1 | G31 (Admin phụ trách) → G30 (14:30) → G29 (14:00); G29 chỉ chip ZA-03 | TP T35; [104] (dùng từ khoá này) | Khớp |
| `Quế Chi` · NS1 | 2 dòng riêng G85A, G85B | TP T14; [055], [056] (Chờ Q-05) | Khớp |
| `Bội Linh` · NS1 | 1 (G80@ZA-07) | [140] | Khớp |
| `Nhã Phương` · NS1 | 2 (G99@ZA-01, G100@ZA-07) | [142] | Khớp |
| `Thịnh Phát` · NS1 | 1 (G105) | [118] | Khớp |
| `Thơm` · NS1 | 3 nhóm G90/91/92 (thứ tự ZA-01 → 03 → 04) | [098], [112], [113], [116] | Khớp |
| `Kỳ Duyên` · ADM1 | G70 (ADM1 phụ trách) → G72 → G71 | [076], [078] | Khớp |
| `Nhật Hạ` · NS1 | 0 (G73 NS5/chưa phân công) | [075] (dùng ADM1: 1 dòng, chip ZA-02 → ZA-03) | Khớp |
| Từ khoá khác (`88` → [006]; `Diệu` → [115]; `Mộng Điệp` NS1/ADM1/ADM2 → [099]–[101], [105], [106]) | tính theo script, đối chiếu Expected các case trong ô trái | — | Khớp, trừ va chạm seed Q-22 đã khai |

## 4. Must-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer) |
| --- | --- | --- | --- | --- |
| MF-1 | medium | [TNCH_074] `NR-TIM-NHOM-CHUNG.md:113` (Steps bước 3, 4, 6; Expected bước 3); Trace BR-11 · AC-37 · BR-04 | Case là nhóm A **không Chờ** nhưng Expected bước 3-6 dựa vào hội thoại G24 gộp 3 nguồn có tên khác nhau theo nguồn (ZA-04 "Lê Nguyễn Bảo Trâm", ZA-05 "Võ Hoàng Lê Hải Nam") — chính là seed Q-17 "tên theo nguồn" (+ GA-13 chưa duyệt) mà [069] đã Chờ. Note đã tách vế "2 chip + +1" sang [069] nhưng vế gộp 3 nguồn vẫn ở lại | Giữ bước kiểm "mở không tạo phân công" nhưng dựng bằng một nhóm cùng tên ở mọi nguồn (hoặc dùng G không đổi tên theo nguồn); hoặc đánh `Chờ Q-17` cho bước 3 và ghi "KHÔNG tính phủ" |
| MF-2 | medium | [TNCH_140] `:190` (Expected bước 4); Note `ZTN:84`, `ZTN:114` | Expected bước 4 khẳng định "không hiện lịch sử, không hiện popup cảnh báo mất kết nối" — nguồn `ZTN:84` chỉ nói ngắt kết nối **không làm mất quyền xem lịch sử khi còn quyền**; vế "không popup cảnh báo" là suy diễn của writer (bám GA-07 "khung chat không đổi" nhưng GA-07 không bàn popup). Over-assertion ở nhóm A | Rút Expected về đúng nguồn + GA-07: "Không mở hội thoại Nhóm TNCH-80; khung chat vẫn là Nhóm TNCH-22"; vế "không popup / không lịch sử" chuyển thành `ĐO & GHI` hoặc tách thành case B |

Cả hai là medium, đề xuất cụ thể, không kích hoạt loop-back (severity guide); nên vá trước khi chạy thực thi vì [074] chạm hard gate `security-test`.

## 5. Should-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| SF-1 | medium | [TNCH_060] `:96` (Pre, Note "Seed") | Case yêu cầu "ZA-01 là trưởng nhóm (key) của nhóm Zalo G04" — thuộc tính chưa có ở TP §3.5; writer đã ghi "báo orchestrator, không tự thêm" (đúng quy trình). Ngoài ra Steps bước 1 đăng nhập ADM1 trong khi Pre nêu NS1 (hợp lý vì cần Admin xem thông tin nhóm, nhưng Pre nên ghi cả ADM1) | Orchestrator thêm thuộc tính trưởng nhóm cho G04 vào TP §3.5; Pre ghi "ADM1 (bước 1) và NS1" |
| SF-2 | medium | [TNCH_118] `:164` (Expected bước 2) | Expected viết "Thịnh Phát nằm sau ký tự thứ 20" nhưng "Thịnh" bắt đầu ở ký tự thứ 17 (tên rút gọn "…Quốc Thịn…" đã chứa "Thịn"), chỉ "h Phát" nằm sau ký tự 20 — keyword chưa kiểm được đúng biên "hoàn toàn sau ký tự 20". Nhãn bước 3 (20 ký tự) tính đúng | Thêm bước dùng từ khoá `Phát` (nằm hoàn toàn sau ký tự 20) hoặc sửa câu Expected thành "dù có phần nằm sau ký tự thứ 20" |
| SF-3 | medium | AC-03, AC-11, AC-12, AC-34, AC-40 (ma trận `:377-425`; Thống kê `:347`) | 5 AC chỉ phủ bằng case Chờ (Q-17 ×4, Q-05 ×1); vế AC-37 nguồn D và AC-40 vẫn phụ thuộc seed tên theo nguồn (MF-1) | Hồng duyệt GA-13 (hoặc BA chốt Q-17 / Q-05) rồi writer đổi Chờ → Expected thật; Q-17 nên nâng "Chặn nhóm" trong TP §5 vì chặn 4 AC |
| SF-4 | medium | AC-03, 11, 12, 34, 40 (ma trận AC `:377-425`) | 5 AC này không có lớp Happy / Edge / Error nào ở dạng không Chờ (chỉ case Chờ) nên không đạt đủ 3 lớp; là lý do caseCompleteness chỉ 4 | Sau khi chốt Q-17 / Q-05 (SF-3), đổi Chờ → Expected để mỗi AC có đủ 3 lớp, hoặc ghi rõ ở ma trận AC lớp nào còn thiếu |
| SF-5 | nit→medium | [TNCH_142] `:192` Trace "BR-11 · BR-16 · AC-22" | Scenario nhân sự → Admin giữa chừng, nhưng AC-22 (theo ZTN:114) nói về trường hợp mất quyền xem; kịch bản đúng BR-11 + BR-16 nên bỏ AC-22 khỏi Trace để khỏi over-claim phủ AC-22 | Sửa Trace thành "BR-11 · BR-16" |

## 6. Nit / ghi chú

| # | Case · dòng | Ghi chú |
| --- | --- | --- |
| N-1 | [TNCH_085] `:127` bước 3 | Expected giả định phản hồi API có trường "tổng Liên hệ" — chưa chắc API trả tổng; nếu không có, ghi "nếu có" |
| N-2 | [TNCH_111] `:155` Note | `G017:362` ("tiêu đề + số lượng") nên trỏ dòng đúng của hiển thị tổng trong G017 (sai ~vài dòng); không ảnh hưởng Expected |
| N-3 | TP §3.6 | Seed `Oa` / `Gia Huy`: lệch seed đã biết (bỏ qua, theo yêu cầu) |
| N-4 | TP §3.6 T3, T8a | Va chạm seed với tên TK (Q-22) — đã khai, không phạt thêm |
| N-5 | TP §3.6 T39 / PP5 | T39 ghi G72 → G71 → G70 nhưng mô hình Admin "phần phụ trách trước" cho G70 → G72 → G71 (ADM1) — case [076], [078] đúng theo quy tắc BR; T39 áp ADM-T (không phụ trách): G72 → G71 → G70 khớp [080], [082]. Hai kịch bản cùng từ khoá nên dễ nhầm khi chạy. PP5: từ khoá nên là "8" thay vì "a" (lỗi TP, chỉ ghi nhận) |
| N-6 | TP / intake | TP §5.1 / Exit / §6 và trạng thái intake còn cũ (chưa cập nhật sau Phase 3); GA-04 chưa có case (chờ Q-07); chưa có seed tài khoản Zalo "huỷ liên kết"; [217] cần ~60 nhóm seed; Q-19 nên đánh dấu chặn; Q-30 (màu chip đỏ / xanh) chỉ ghi nhận |

## 7. Ảnh hưởng chéo

- Q-17 (tên theo nguồn) chung với G032 BR01 (tên gợi nhớ dùng chung workspace) → khi BA chốt, cập nhật đồng thời 8 case Chờ + MF-1 + AC-03/12/34/40.
- Q-04 (cache 30 giây G017 BR22/23) ảnh hưởng chung CRNR-BO-LOC-HOI-THOAI (Z05): cùng cơ chế "tìm lại không còn dòng cũ".
- Phạm vi nhân sự / Admin (BR-04, BR-11, BR-16) giao với NR-CHUC-VU-PHAN-QUYEN và NR-TK-LIEN-KET (quyền xem / chia sẻ tài khoản nguồn): thay đổi quyền ở đó đổi Expected các case [058]–[065], [140], [142].
- Seed thêm trưởng nhóm G04 (SF-1) không ảnh hưởng case khác.

## 8. Kết luận

- 0 critical / high. ① 5, ② 5, ⑤ 5; acCoverage 5 (loại 5 AC Chờ Q; nghiêm 3), caseCompleteness 4; **total 94, gate pass** (nghiêm 82, nextAction chuyển `escalate-user` vì nguyên nhân là Q-17 / Q-05 chưa chốt).
- GA-13 và GA-14 không làm căn cứ Expected nào; riêng [074] còn lệ thuộc nhẹ (MF-1).
- Hard gate `security-test` phủ đủ: phạm vi Admin / nhân sự, kiểm lại quyền lúc mở, mở không tạo phân công, workspace khác, API mô tả bằng lời, đổi vai trò giữa chừng.
- Việc tiếp: writer vá MF-1, MF-2 + SF-1…SF-5; orchestrator: seed trưởng nhóm G04, TP §5.1 cũ; gửi BA Q-17, Q-05; Hồng duyệt / bác GA-13, GA-14.

## 9. Loop 1 (18/12)

Re-review rút gọn sau quyết định Hồng 18/12: (1) nhận cách chấm 94 (AC chỉ có case Chờ Q không tính vào phần thiếu acCoverage khi chấm design); (2) GA-13 / GA-14 chưa duyệt, gửi BA; (3) chỉ viết case mới cho seed mới, không gộp / sắp lại. Mode design · loopIteration 1 · read-only. File nay **224 case = A 184 / B 40** (Chờ 23). **Số nhóm B cũ [TNCH_181]–[TNCH_219] nay là [TNCH_185]–[TNCH_223] (+4); [TNCH_224] là case B mới.** Mọi số B trong các mục 2–8 ở trên là số cũ (loop 0). [TNCH_181]–[TNCH_184] nay là case A mới (nối sau [TNCH_180]).

### 9.1 Các finding loop 0 đã đóng chưa (đọc lại từng case)

| Finding | Kết quả | Căn cứ (`NR-TIM-NHOM-CHUNG.md`) |
| --- | --- | --- |
| MF-1 [074] | **Đã đóng** | `:113` dựng lại trên G25 (ZA-03 ADM1 + ZA-04 NS5) và G73 (ZA-02 NS5 + ZA-03 chưa phân công), tên thành viên giống nhau ở mọi nguồn → không cần Q-17 / GA-13. Tự tính lại: `Thùy Thương` (ADM1) ra G25 chip ZA-03, ZA-04 (kèm G26/27/28 là nhóm khác); `Nhật Hạ` ra 1 dòng G73 chip ZA-02 → ZA-03. Expected khớp AC-37 (`ZTN:129`) và `ZTN:84`. Vế G24 (3 nguồn) tách sang [069] Chờ Q-17 (Note nêu rõ) |
| MF-2 [140] | **Đã đóng** | `:190` Expected bước 4 chỉ còn "không mở hội thoại Nhóm TNCH-80; khung chat vẫn là Nhóm TNCH-22 (GA-07)"; vế lịch sử / popup cảnh báo chuyển vào Note "Quan sát (không phải tiêu chí pass)" |
| SF-1 [060] | **Đã đóng** (mức case) | `:96` Pre ghi ADM1 (bước 1) + NS1; thuộc tính "ZA-01 là trưởng nhóm G04" đã vào TP (TP đồng bộ 18/12) |
| SF-2 [118] | **Đã đóng** | `:164` thêm bước 6–7 từ khoá `Phát` (ký tự 23–26, hoàn toàn sau ký tự 20) → đúng 1 dòng TNCH-105; Expected bước 2 sửa "có phần nằm sau ký tự thứ 20". Tự đếm ký tự: nhãn "Nguyễn Văn Quốc Thịn…" = 20 ký tự |
| SF-5 [142] | **Đã đóng** | `:192` Trace còn "BR-11 · BR-16" |
| SF-3 / SF-4 (5 AC chỉ Chờ; caseCompleteness) | **Không đổi, theo quyết định Hồng** | (1) nhận cách chấm 94; (2) GA-13/14 gửi BA. Vẫn 40/45 AC có case A không Chờ; AC-40 thêm [TNCH_181] nhưng vẫn Chờ (Q-22) nên không đổi số |
| N-1 [085] | **Đã đóng** | `:127` "nếu phản hồi có trường tổng Liên hệ thì…" |
| N-2 [111] | **Đã đóng** | `:155` Note đã trỏ `G017:361` "Mỗi nhóm có tiêu đề + số lượng" (đối chiếu đúng dòng 361) |
| N-6 [217] → nay [221] | **Đã đóng** | `:294` dùng bộ perf GP01–GP60, từ khoá `Perf`; ADM1 60 dòng GP60 (08:00) → GP01 (07:01), NS1 30 dòng GP01–GP30 — khớp TP T46; Expected `ĐO & GHI` |

Các điểm còn mở ở TP / intake (§5.1, Exit, §6, Q-30, PP5, Oa / Gia Huy…) chỉ ghi nhận, không trừ điểm theo yêu cầu.

### 9.2 Chấm 5 case mới (tự tính lại từ seed TP §3.3 / §3.5 D / T42–T45 bằng `add_tnch/calc.py` và mô hình seed riêng)

| Case | Seed · từ khoá · vai | Tính lại | Kết luận |
| --- | --- | --- | --- |
| [TNCH_181] A, Edge, Chờ Q-22 — Trace BR-08 · AC-40 · BR-04 · BR-03 (`:239`) | G110@ZA-04 (NS5 14:00) + @ZA-08 (ADM1 15:00), G111 (NS5 14:30), G112 (ADM1 09:00), G96; `Miền Nam`; ADM1 | ADM1 khớp mọi vị trí: G112 → G111 → G110 (chip ZA-04, không "+N", nhãn `Kho 2468 Miền Nam`) → G96 (ZA-01, ZA-02 "+5"); tổng 4; không khớp theo nghĩa "người khớp ≠ chính nguồn" thì còn G112, G111 (2 dòng) | Khớp T42 và Expected. Chờ Q-22(a) đúng, có "KHÔNG tính phủ", ghi nhánh Q-22 = "không" quay về [104]. Dòng đầu 112 / sau là 111 là khẳng định (thuộc AC-38, không tính AC-40): chấp nhận, xem N-7 |
| [TNCH_182] A, Edge, GA-04 — Trace BR-06 · GA-04 · BR-07 (`:241`) | G113@ZA-01 (NS1 14:25), 2 thành viên "Vi Ngọc Hân" / "Mẫn Ngọc Hân"; `Ngọc Hân`, `Mẫn Ngọc Hân`; NS1 | `Ngọc Hân`: 2 dòng riêng G113, chip ZA-01, tổng 2; `Mẫn Ngọc Hân`: 1 dòng, tổng 1; 1 nguồn nên mở thẳng, không popover | Khớp T43. GA-04 nằm trong GA-01…GA-12 Hồng duyệt 17/12 (intake `:161`, `:224`), có ở Trace, đúng quy ước. Căn cứ `ZTN:79` + GA-04. Thứ tự giữa 2 dòng không khẳng định — đúng |
| [TNCH_183] A, Security, BR-03 · BR-04 (`:243`) | ZA-X9 "Phùng Bá Lực" đã Ngắt kết nối rồi Xoá; GX9 (NS1 14:45); đối chứng G115@ZA-01; `Bích Ly`; ADM1 | Mô hình seed: chỉ G115 (chip ZA-01); không có GX9 / chip ZA-X9; tổng 1 | Khớp T45. Bước 1 "8 tài khoản, không có Phùng Bá Lực" theo `G001:155` "(đã xóa khỏi danh sách)" (đã đối chiếu `G001:141` BR04, `:155`). Q-36 không chặn, Pre và Note nêu rõ cách hiểu "huỷ liên kết = Xoá" là của planner. Không Chờ chấp nhận được vì Expected đi theo chữ `ZTN:37`, `:76` |
| [TNCH_184] A, Security, BR-03 · BR-04 (`:244`) | Như [183]; NS1 từng phụ trách GX9; `Tôn Nữ Bích Ly`; NS1 | Chỉ G115; tổng 1 | Khớp T45 (NS1). Có trong danh sách hard gate. Xem N-8 |
| [TNCH_224] B, Edge, GA-04 — Trace BR-06 (liên quan) · GA-04 (`:298`) | G114@ZA-01 (NS1 14:35), 2 người khác nhau trùng tên "Từ Bảo Ngân"; `Bảo Ngân`; NS1 | 1 dòng G114, chip ZA-01, tổng 1 (gộp theo tên, GA-04) | Khớp T44. Nhóm B đúng quy ước: Expected `ĐO & GHI`, kỳ vọng nêu là "giả định", Ưu tiên P3, "Loại: QA bổ sung" |

Cả 5 case: 15 ô đủ, Round 1/2/3 `Todo`, Error / Date / Tester trống, Expected theo bước (số bước nằm trong Steps), Evidence trong Note, không payload, không dùng GA-13 / GA-14 làm căn cứ.

### 9.3 Đổi số nhóm B (+4) và tính nhất quán

- So sánh từng case: 39/39 case B cũ giữ nguyên nội dung (purpose, trace, pre, steps, data, exp, note), chỉ đổi số; mọi tham chiếu `[TNCH_nnn]` trong 219 case cũ, sau khi đổi +4 cho 181–219, trùng 100% với tham chiếu trong file mới. Các ghi chú đổi chỉ do đổi số ([037], [071], [168], [178]: khác 0 ký tự sau chuẩn hoá số). 0 tham chiếu trỏ tới ID không tồn tại; 0 tham chiếu cũ còn trỏ sai vào 181–184.
- Chuỗi ID liên tục 001–224, không trùng; bảng đổi số trong ID-MAP (mục "Đổi số nhóm B") khớp thực tế.
- Case có sửa nội dung loop 1 đúng 7 case yêu cầu + [221]: [060], [074], [085], [111], [118], [140], [142], [221]; không có case cũ nào bị đổi ngoài danh sách.

### 9.4 Thống kê / ma trận khớp đếm

| Kiểm | Kết quả |
| --- | --- |
| Thống kê (`:347-357`) | A 184 / B 40; A Positive 60 · Negative 27 · Edge 64 · UI 4 · Security 29; B Positive 2 · Negative 1 · Edge 16 · UI 11 · Security 7 · Performance 3 — khớp thực đếm |
| Chờ | 23 (A 23, B 0) khớp; thêm [181] Q-22; mỗi case có `❓ Cần chốt` + "KHÔNG tính phủ" |
| Hard gate `security-test` | A 46 (thêm [183], [184]) khớp thực đếm; B 7 ([188], [192], [193], [196], [197], [198], [216]) khớp |
| AC / BR (`:352-353`, ma trận `:369-373`, `:427`, `:430`) | 40/45 AC, 19/19 BR; AC-40 ghi "Chưa phủ — chỉ có Chờ" gồm [104] (Q-17) và [181] (Q-22(a)); BR-03 / BR-04 thêm [183], [184]; BR-06 / BR-07 thêm [182] và [224] ở lời giải thích; AC-37 ghi [074] dựng trên G25 / G73 |
| Q-36 | Có ở bảng Q của file case (`:341`) và intake (`:267`), mức không chặn, gắn [183] / [184] |

### 9.5 Finding mới loop 1

0 critical / high / must-fix. Không có should-fix mới.

| # | Mức | Case · dòng | Ghi chú |
| --- | --- | --- | --- |
| N-7 | nit | [TNCH_181] `:239` Trace | Expected khẳng định "Nhóm TNCH-112 đứng trước 111" (ưu tiên Admin), nhưng Trace chưa có AC-38 (Note giải thích vế này thuộc AC-38). Nên thêm AC-38 vào Trace hoặc ghi rõ "vế này ngoài Trace" |
| N-8 | nit | [TNCH_184] `:244` | Q-36 hỏi riêng "hội thoại / phân công cũ của tài khoản đã xoá có còn được xét ở tìm nhóm chung không" — đó chính là vế Expected "phân công cũ không đưa nhóm vào kết quả". Expected theo chữ `ZTN:37`, `:76` (nhân sự mất quyền xem tài khoản đã xoá) nên không đổi thành Chờ; nhưng khi BA trả lời Q-36, soát lại [183], [184] trước |

### 9.6 Score loop 1

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 5 case mới trace đúng BR / AC / GA-04 (đã duyệt); 0 no-such-ac; 0 out-of-spec nhóm A; GA-13 / GA-14 không làm căn cứ ([074] đã bỏ phụ thuộc G24)
    attribution: 5      # ② trích ZTN / G001:141, :155 / G017:361 / TP T42–T46 đối chiếu đúng; Thống kê, ma trận, đổi số B khớp thực đếm
    contradiction: 5    # ⑤ tự tính lại 5 case mới + 3 case sửa từ seed: 0 lệch; Chờ Q-22 / Q-36 đúng quy ước
    subtotal: 15
  quality:
    acCoverage: 5       # theo quyết định Hồng 18/12: AC chỉ có case Chờ Q không tính vào phần thiếu; 40/40 AC còn lại có case A không Chờ. Nghiêm: 40/45 = 88,9% → 3 (total 82), không đổi so với loop 0
    caseCompleteness: 4 # thêm Edge GA-04 ([182]) và Security ([183], [184]); 5 AC Chờ vẫn thiếu đủ 3 lớp
    defectQuality: n/a
    automationStability: n/a
  total: 94             # 40*(15/15) + 60*(4.5/5)
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

Kết luận loop 1: các finding loop 0 (MF-1, MF-2, SF-1, SF-2, SF-5, N-1, N-2, [221]) đã đóng; 5 case mới đạt (0 lệch seed, GA-04 đã duyệt, Chờ ↔ KHÔNG tính phủ đúng); đổi số B +4 không hỏng tham chiếu; Thống kê / ma trận khớp đếm. **Gate pass, total 94.**
