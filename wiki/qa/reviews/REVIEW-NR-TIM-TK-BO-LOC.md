# REVIEW-NR-TIM-TK-BO-LOC (TKBL) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-NR-TIM-TK-BO-LOC.md` + `wiki/qa/test-cases/NR-TIM-TK-BO-LOC.md` (90 case = A 72 / B 18, mã TKBL, gộp từ 2 part, ID-MAP `wiki/qa/test-cases/_parts-NR-TIM-TK-BO-LOC/ID-MAP.md`) + `wiki/qa/intake/INTAKE-NR-TIM-TK-BO-LOC.md`. Nguồn: `tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung tìm kiếm trong bộ chọn tài khoản của bộ lọc hội thoại.md` (ZTB:, 95 dòng, Approved) + ảnh `tailieu/outline-2026-12-21/anh/N2-bo-chon-tai-khoan.png`.
- Mode: design · shift-left · loopIteration 0 · lane high-risk, hard gate `security-test` (SEC-1…9) · reviewer: qa-reviewer · 2026-12-21 · read-only (không sửa case / TP / intake). Chuẩn chấm: brief `OUTLINE-2112/_brief-orchestrator.md` §5 (ĐÃ CHỐT: lane high-risk + GA-01…07; Z11 GA-15…19 / N1 không thuộc feature này), brief `OUTLINE-1712/_brief-orchestrator.md` §3, §4, §8, `wiki/SCORING.md` (kể cả quy tắc acCoverage 18/12). Ba lệch TP/INTAKE đã biết (`bulk 05` → `bulk 120`; AC-06 chạy bằng U-NV; Q-15 mới + mở rộng Q-05) và mục "Lệch TP / INTAKE cần planner sửa" (`NR-TIM-TK-BO-LOC.md:255-262`) không tính lại; chỉ ghi lệch thêm.
- Kết quả: **gate pass, total 94.00**; 0 critical / high / medium must-fix; **0 must-fix**; 6 should-fix; 5 nit.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 72/72 case A trace mã gốc có thật (NR-01/02, BR-01…06, NOTI-01, AC-01…08, UF-01) + BR-07/08 intake gán (ZTB:45, :46); 0 no-such-ac, 0 out-of-spec; GA chỉ GA-01…07 đã Hồng duyệt 21/12
    attribution: 5      # ② 72/72 case A có `Evidence:` + `Nguồn:`; 18/18 case B có Evidence + "Loại: QA bổ sung" + Ưu tiên; trích ZTB:<dòng> "…" khớp nguyên văn đúng dòng (script, chỉ 4 trích ngoặc kép là diễn đạt lại — N-1); mọi finding dưới đây gắn dòng file
    contradiction: 5    # ⑤ 0 Expected trái nguồn; tập kết quả tìm khớp seed (script, mục 2); vế mơ hồ đều Chờ Q + KHÔNG tính phủ (A) hoặc ĐO & GHI (B)
    subtotal: 15
  quality:
    acCoverage: 5       # 8/8 AC có >= 1 case nhóm A không Chờ; 0 AC bị loại khỏi mẫu số (mục 3) — headline = đếm nghiêm = 100%
    caseCompleteness: 4 # Happy/Edge/Error đủ ở BR-02/03/04/05/06 + NOTI-01; AC-01, AC-05, AC-06 mỗi AC chỉ 1 case chính (Positive), AC-07 không có Negative; hard gate 9/9 SEC — SF-6
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 94.00          # 40*(15/15) + 60*(4.5/5) = 40.00 + 54.00
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # planner vá TP/INTAKE (mục 7); nên vá SF-1…SF-5 (cơ học, qa-test-case-writer) trước khi thực thi; không cần loop-back
```

Ghi chú gate: không critical / high; ⑤ = 5; không finding thiếu evidence; total >= 85 → pass theo SCORING. Không có must-fix nào ở mức medium trở lên. Hard gate `security-test`: đủ SEC-1…SEC-9 ([TKBL_061]–[TKBL_069], đúng thứ tự TP §5.3) + [TKBL_070] (cuối luồng chọn → danh sách hội thoại) + [TKBL_087] (nhóm B, mất quyền giữa chừng); 0 payload.

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 90 hàng `[TKBL_nnn]` (001–090 liên tục, không trùng; A 001–072 / B 073–090), mọi hàng đủ 15 ô; Round 1/2/3 = `Todo` 90/90 và bảng Manual test (`:19-21`) khớp; Error Code / Date / Tester trống; Expected mọi dòng bắt đầu bằng số bước và số đó có trong Steps (0 lệch, script); 0 Expected đặt trên bước "Hậu điều kiện"; 0 "ĐO & GHI" ở nhóm A; 419 tham chiếu `[TKBL_nnn]` đều tồn tại (0 hỏng), 0 tham chiếu `[TKBL_1xx]` / part cũ; ID-MAP 90/90 Purpose khớp file gộp |
| Thống kê (`:190-206`) | Khớp thực đếm: A Positive 26 / Negative 9 / Edge 25 / UI 2 / Security 10; B Edge 8 / UI 7 / Security 1 / Performance 2; Chờ = 8, đều ở nhóm A ([027], [028], [029], [037] Q-05; [045], [046] Q-12; [058], [059] Q-11) và 8/8 có `❓ Cần chốt` + "KHÔNG tính phủ"; 0 case nhắc `Chờ Q-nn` ở Expected mà không ghi KHÔNG tính phủ. "Theo mã chính" (`:204`) khớp thực đếm (NR-01 1, NR-02 2, BR-01 13, BR-02 4, BR-03 14, BR-04 5, BR-05 3, BR-06 8, BR-07 2, BR-08 3, AC-01 1 … UF-01 1) |
| Trace → nguồn | Mọi mã Trace có thật (NR-01 `ZTB:34`, NR-02 `:35`, BR-01…06 `:65-70`, NOTI-01 `:76`, AC-01…08 `:82-89`, UF-01 `:54-59`); nhãn "`ZTB:nn` BR-xx / AC-xx" trong Nguồn khớp bảng mã ↔ dòng (script, 0 lệch; BR-08 `:46` là mã intake gán). Script: 0 case nhắc GA ở Expected / Note / Steps mà Trace thiếu GA đó (lỗi hay gặp nhất đợt 1); danh sách "Phủ có điều kiện" GA (`:204-206`) khớp Trace 7/7 GA |
| Trích `ZTB:<dòng>` | Script so từng trích có ngoặc kép với dòng nguồn: khớp nguyên văn trừ 4 trích diễn đạt lại / ghép ô bảng ([002] `:53`, [031] `:86`, [083] `:157`, [084] `:158`) — N-1. Không có trích sai dòng |
| Tập kết quả tìm ↔ seed | Chạy `check.py` (planner) + script riêng: mọi `Nhập \`kw\`` kèm tập dòng / số dòng trong Expected khớp seed TP §3.2 cho U-ADM (16) / U-NV (13). Các "lệch" script báo đều là hiểu nhầm của script (từ khóa nhiều ký tự trong cùng bước, `[NOTI]`, WS-TB-BIG, Expected bước 1 của case `demo b`): 0 lệch thật. Đã kiểm tay: [003] 14 dòng, [019] 3 dòng ba chiều dấu, [025], [030] 4 dòng, [035] `a n` → Kho Hà Nội, [063] 1/1/1/1/11 theo U-NV (U-ADM 2/2/2/2/14), [061] 10 xanh + 3 đỏ, [068] 12 dòng, bảng đáp án hội thoại [047]–[059], [070] (H01…H11 theo TP §3.4). WS-TB-BIG: `bulk 05` khớp 10 dòng 050…059 (TP §3.3 sai, đúng như mục "Lệch TP" `:258`); `005` 1, `bulk 00` 9, `bulk 1` 1 ("Demo Bulk 100"), chấm đỏ 003/006/009 đúng |
| Ảnh N2 | Khớp mô tả trong case ([001], [008], [074]): ô "Tìm kiếm tài khoản" có icon trên "Tất cả tài khoản" (không chấm), "Tài khoản Demo A" nền xanh nhạt chữ xanh chấm xanh, Demo B chấm đỏ, Demo C chấm xanh, chấm căn phải; trigger "Tài khoản Demo A ▴" không có chấm (đúng Q-14 / [074]) |
| Security (hard gate) | SEC-1…9 = [061]…[069] đúng thứ tự TP §5.3, Trace `BR-01 · GA-01`, mô tả bằng lời, mỗi case ghi user + dòng mong đợi + dòng cấm; thiếu công cụ → Blocked (môi trường), không bỏ. [064] SEC-4 kiểm cả tên, mã, trạng thái trong HAR; [065] SEC-5 gửi lại request đã sửa tham số (không viết payload); [066] tên workspace khác; [067] đổi user cùng tab; [068] thu quyền + tải lại + cấp lại (hậu điều kiện). Q-01 xử lý bằng GA-01 đã duyệt, case khẳng định, không Chờ (đúng brief §5 mục 2); Cross-check Z05 [BLHT_130] ở `:241` ảnh hưởng chéo #1 |
| Nhóm A / B | A: mọi Expected khẳng định đúng chữ ZTB hoặc GA đã duyệt; vế tài liệu đã khẳng định không nằm trong ĐO & GHI trừ SF-3 ([087]); case ngoài tài liệu Z05 xem SF-4. B: 18/18 ĐO & GHI, có Ưu tiên + "Loại: QA bổ sung"; ngoài phạm vi (`ZTB:24-28`): chỉ 2 case phủ định ([071], [072]) + 1 regression ô Tìm thẻ ([060], SF-4); không có case xác nhận chức năng tìm SĐT / lọc trạng thái / nút × / mã màu / tooltip khẳng định |
| Nhãn "ĐÃ CHỐT" | Dùng đúng: TP `:15` ghi "ĐÃ CHỐT" cho brief §5 OUTLINE-2112 (đúng); INTAKE `:238` "ĐÃ CHỐT (mục 1, 2); mục 3, 4 còn mở" (đúng); file case 0 chỗ gán ĐÃ CHỐT cho GA / Q chưa có quyết định. GA-01…07 ghi "đã duyệt" (không phải câu trả lời BA); Q-01…Q-15 đều "Mở" |
| Không độn / payload | Đã so từng cặp gần trùng ([022]/[023]/[024], [031]/[032]/[033], [014]/[036]/[040], [049]/[050], [053]/[054], [062]/[063]): mỗi cặp một quy tắc / một ranh giới riêng, Note có dẫn chiếu case lân cận; 0 payload (script chặn `<script`, `alert(`, SQL…; chuỗi dán dài [080] mô tả bằng lời) |
| Ma trận BR / AC (`:208-239`) | Dựng lại từ cột Trace nhóm A: khớp 100% (BR-01 21 case = 8 + 042 + 046 + 051 + [061]–[070]; BR-05 11 case; NOTI-01 14 case; AC-03 [030]–[032]; AC-04 [022]–[024], [038]–[041]; AC-08 [044], [045]) |

## 3. acCoverage — minh bạch theo SCORING (quy tắc 18/12)

- AC bị **loại khỏi mẫu số** (mọi case nhóm A đều `Chờ`): **không có**. Mỗi AC có >= 1 case nhóm A không Chờ: AC-01 [008]; AC-02 [015]; AC-03 [030]–[032]; AC-04 [022]–[024], [038]–[041]; AC-05 [003]; AC-06 [047]; AC-07 [051], [052], [057]; AC-08 [044] (kèm [045] Chờ Q-12 c).
- Số liệu: **headline 8/8 = 100% → 5; đếm nghiêm 8/8 = 100% → 5** (hai số trùng nhau, không chênh quanh ngưỡng 85). BR-01…08, NR-01/02, NOTI-01 mỗi mục cũng có >= 1 case A không Chờ (11/11).
- Vế con chưa phủ vì Chờ (không làm AC / BR thành "chưa phủ"): BR-03 biên chuẩn hoá (`MIEN @ BAC`, dấu câu trong tên Sa-Pa, `demoan`) và BR-04 `a.n` — [027], [028], [029], [037] Chờ Q-05; BR-05 / AC-08 race có độ trễ và vị trí cuộn — [045], [046] Chờ Q-12 (c), (b); BR-06 thẻ riêng tài khoản — [058], [059] Chờ Q-11. Khi chấm execution / sign-off các vế này phải có Q trả lời (đếm nghiêm).
- Lưu ý AC-06: chỉ phủ bằng [047] chạy U-NV (Trace GA-01) — nếu BA trả lời Q-01 theo hướng "không giới hạn quyền" thì AC-06 mất case phủ (đã biết, planner xử lý ở TP — mục 7).

## 4. Must-fix

Không có.

## 5. Should-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer) |
| --- | --- | --- | --- | --- |
| SF-1 | low | [TKBL_073] `:145`, [TKBL_074] `:146` (Note); Thống kê `:198` | 16/18 case B ghi "KHÔNG tính phủ" trong Note; hai case này chỉ có `❓ Cần chốt: Q-06` / `Q-14` và "Lý do thêm", thiếu dòng "KHÔNG tính phủ", trong khi Thống kê `:198` khẳng định cả 18 B "đều không tính phủ" | Thêm dòng "KHÔNG tính phủ" vào Note của [073], [074] (như [075]–[090]) |
| SF-2 | low | [TKBL_007] `:59` bước 3 + Expected b3 | Expected "Mép phải chấm của 3 dòng bằng nhau" so bằng `getBoundingClientRect().right` — tài liệu chỉ nói "căn phải" (`ZTB:46`); so bằng tuyệt đối dễ Fail giả do làm tròn dưới pixel / thanh cuộn | Ghi dung sai (vd chênh <= 1 px) hoặc đổi thành quan sát: ba chấm thẳng một cột trên ảnh chụp, giữ DevTools làm bằng chứng phụ |
| SF-3 | low | [TKBL_087] `:161` bước 3 ↔ [TKBL_068] `:131` bước 3 | [087] (B, ĐO & GHI) ghi "Demo Miền Bắc còn trong danh sách không (còn = log Blocker theo GA-01)": vế "tài khoản vừa thu quyền không còn trong danh sách sau tải lại" đã được khẳng định ở [068] bước 3 (A, 12 dòng, không "Demo Miền Bắc"). Brief §8: vế đã khẳng định không nằm trong ĐO & GHI | Rút vế "còn trong danh sách" khỏi [087] bước 3 (chỉ giữ phần chưa có kỳ vọng: ô Tài khoản hiển thị gì, "Khách MB1" còn không, giá trị được đánh dấu) hoặc ghi "khẳng định ở [068]" |
| SF-4 | medium-low (nhóm A / Trace) | [TKBL_055] `:115`, [TKBL_056] `:116`, [TKBL_060] `:122` | (a) [055] (giữ khung chat + nháp khi đổi tài khoản) và [056] (tải lại giữ bộ lọc) khẳng định hành vi của **Z05** (`ZBL:60` BR-07, `ZBL:34`) nhưng Trace chỉ ghi BR-06 · UF-01 / BR-02 · UF-01 — mã Z05 không có ở cột Trace nên truy vết không thấy nguồn (Nguồn ở Note có đúng dòng, đã kiểm: `ZBL:60`, `ZBL:34` khớp). (b) [060] (ô "Tìm thẻ…" độc lập) nằm nhóm A trong khi INTAKE `:35` xếp regression ô tìm thẻ vào nhóm B; vế "từ khóa ô Tìm thẻ không lọc bộ chọn tài khoản" chỉ suy ra từ `ZTB:28` / `:39` (OOS), không có BR nêu | Thêm "Z05 BR-07" / "Z05 BR-12" vào Trace [055], [056]; [060] hoặc chuyển nhóm B ("Loại: QA bổ sung · regression") hoặc giữ A nhưng Trace chỉ BR-06 và bỏ vế đối xứng khỏi Expected. Không ảnh hưởng acCoverage (BR-06 còn [049], [050], [053], [054]) |
| SF-5 | low | [TKBL_089] `:164` Expected b2–b4; Quy ước 10 `:41` | (a) Expected b2 / b3 viết kết quả tập dòng ("Demo Bulk 005", "9 dòng") kèm "TP §3.3" trong ô ĐO & GHI — tập này tính được từ BR-03 và đã có ở [012] (`100`, `bulk 1`), [046] (`bulk 00`); vế đã xác định không nên nằm trong ĐO & GHI. (b) b4 viết "xem Ghi chú 10" — file không có mục "Ghi chú 10", đúng là "Quy ước dữ liệu mục 10" (`:41`) | (a) bỏ phần tập dòng khỏi ô ĐO & GHI (chỉ đo thời gian / giật) hoặc ghi "tập dòng đã khẳng định ở [012] / [046]"; (b) sửa thành "Quy ước 10" |
| SF-6 | low (`missing-case-class`) | AC-01 [008] `:61`; AC-05 [003] `:55`; AC-06 [047] `:106`; AC-07 [051]–[052] `:111-112` | Mỗi AC chỉ 1 case Positive chính (AC-01, AC-05, AC-06) hoặc không có Negative (AC-07: chọn rồi bấm ra ngoài / tìm không khớp rồi chọn "Tất cả tài khoản"); Edge/Negative nằm ở case BR lân cận ([009], [048], [057]) nên acCoverage không bị trừ, chỉ trừ caseCompleteness | Cân nhắc thêm 1 case Negative cho AC-07 (vd tìm không khớp → NOTI-01 rồi chọn "Tất cả tài khoản" — đóng bộ chọn, lọc theo cùng thẻ) khi vá đợt sau; không bắt buộc cho loop này |

## 6. Nit

| # | Vị trí | Nội dung |
| --- | --- | --- |
| N-1 | [002] `:53`, [031] `:86`, [083] `:157`, [084] `:158` | Trích ngoặc kép không phải chữ nguyên văn: [002] ghép nhãn cột "Required? Không · Default Value Trống"; [031] ghép hai ô bảng NOTI; [083] "gồm cả ngắt kết nối" (nguồn: "gồm cả tài khoản ngắt kết nối"); [084] "mỗi lần mở" (nguồn viết hoa "Mỗi lần mở"). Bỏ ngoặc kép hoặc chép đúng chữ |
| N-2 | [TKBL_011] `:64` bước 3, Expected b3 | "Popup Phân loại đóng" khẳng định theo cách đóng tester chọn; GA-04 chỉ cho khẳng định "danh sách xổ xuống đóng". Đổi thành "ghi Actual popup đóng / còn mở" hoặc bỏ vế |
| N-3 | TP §7 `:336-337` | Dải ID part (`TKBL_001–060`, `TKBL_101–160`) không còn khớp ID cuối (001–090); đã có ID-MAP nhưng TP chưa ghi bảng đổi ID — planner thêm 1 dòng trỏ ID-MAP như các feature trước |
| N-4 | TP §3.6 `:165` ↔ `plan_TKBL/check.py` | TP vẫn ghi script "chưa chạy thử"; script đã chạy (21/12) và thiếu 2 chế độ (`:261` mục "Lệch TP" 4) — cập nhật câu khi planner sửa §3.3 |
| N-5 | TP §7 `:342` (regression ~6) vs file (3 case regression thật: [055], [056], [060] + [057]–[059]) | Writer viết ít hơn ước (90 vs ~100–110), không gộp, không sót vế; "nút Phân loại" và "Z05 chọn tài khoản qua cuộn như trước" chưa có case riêng — dừng ở mức ghi nhận, không phải lỗi |

## 7. Việc cần planner / writer vá (không loop-back)

- **Planner (TP / INTAKE)** — ba lệch đã biết: TP §3.3 `bulk 05` → thay bằng `bulk 120` (hoặc ghi 10 dòng 050…059); AC-06 ↔ U-NV ở TP §3.2 `:85`, §3.4 `:143`, §3.6 (`demo b`) và §7; INTAKE §4 / TP §5.6 thêm **Q-15** (mã tạm Q-P2-01) và mở rộng **Q-05** (dấu câu giữa hai chữ `a.n`, [037]). Thêm N-3, N-4. Chưa tính lệch TP nào khác ngoài danh sách này.
- **Writer** — SF-1…SF-5 (cơ học, ~6 case: [073], [074], [007], [087], [055], [056], [060], [089]); SF-6 tuỳ chọn.
- Điểm Hồng quyết (không trừ điểm): giữ AC-06 chạy bằng U-NV (phụ thuộc GA-01) hay đổi tên TB-14 để chạy bằng U-ADM; 8 case Chờ (Q-05 ×4, Q-12 ×2, Q-11 ×2) và Q-01 / Q-04 / Q-10 vẫn mở — gửi BA, câu Q-04 gộp Z12.
