# REVIEW-NR-BOT-NOTI-DOI-GOI (BNDG) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-NR-BOT-NOTI-DOI-GOI.md` + `wiki/qa/test-cases/NR-BOT-NOTI-DOI-GOI.md` (143 case = A 123 / B 20, mã BNDG, gộp từ 4 part, ID-MAP `wiki/qa/test-cases/_parts-NR-BOT-NOTI-DOI-GOI/ID-MAP.md`) + `wiki/qa/intake/INTAKE-NR-BOT-NOTI-DOI-GOI.md`. Nguồn: `tailieu/outline-2026-12-23/[NR] Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost.md` (`BND:`, v1.4, 678 dòng, Approved); tham chiếu chỉ đọc `…khách hàng mới đăng ký…` (`BNDK:`), không viết case.
- Mode: design · shift-left · loopIteration 0 · lane high-risk, hard gate `cross-service-e2e` + `security-test` · reviewer: qa-reviewer · 2026-12-23 · read-only (không sửa TP / INTAKE / case / part). Chuẩn chấm: brief `OUTLINE-2312/_brief-orchestrator.md` §6 (ĐÃ CHỐT: shift-left, GA-01…14 duyệt, Staging + AC-35 mỗi môi trường 1 case, seed riêng), brief `OUTLINE-1712/_brief-orchestrator.md` §3, §4, §5, §8, `wiki/SCORING.md` (kể cả quy tắc acCoverage 18/12, HB-064).
- Kết quả: **gate pass, total 94.00**; 0 block (critical / high); **2 major** (should-fix, không loop-back); 10 minor.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 123/123 case A trace mã gốc có thật (FR-01…12, BR-01…15, AC-01…39 trừ AC-24, NT-01…06, Mẫu 1…20) + mã intake gán (NFR-01…06, PRE-01…03, DoD-03…05); 0 no-such-ac, 0 template-violation; GA chỉ GA-01…14 đã Hồng duyệt 23/12; 0 case khẳng định Out of Scope (BND:55-66)
    attribution: 5      # ② 123/123 case A có `Evidence:`; 20/20 case B có `Ưu tiên` + "Loại: QA bổ sung" + ĐO & GHI; 38 trích "…" cạnh `BND:<dòng>` kiểm khớp (script, 2 lệch cosmetic — m-10); mọi finding dưới đây gắn file:dòng
    contradiction: 5    # ⑤ 0 Expected trái nguồn (BR-01 thứ tự, BR-03 ma trận, BR-04…08, BR-07, BR-12); 0 lệch case ↔ TP ↔ ID-MAP (số đếm khớp thực đếm); vế mơ hồ đều Chờ Q hoặc ĐO & GHI
    subtotal: 15
  quality:
    acCoverage: 5       # 38/38 AC (AC-01…39 trừ AC-24) có ≥ 1 case nhóm A không Chờ; 0 AC bị loại khỏi mẫu số (mục 3) — headline = đếm nghiêm = 100%
    caseCompleteness: 4 # Positive / Edge / Negative đủ theo họ AC / BR; trừ: BR-14 vế "chưa về Miễn phí" phủ một phần (M-1), 8 case "không có tin" thiếu đối chứng (M-2), mỗi AC thường chỉ 1 case chính
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 94.00          # 40*(15/15) + 60*(4.5/5) = 40.00 + 54.00
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # nên vá M-1, M-2 + minor cơ học trước Round; không loop-back
```

- **Headline (SCORING 18/12) = 94.00; "nghiêm" = 94.00** (không có AC nào chỉ có case Chờ → hai số trùng nhau, không chênh quanh ngưỡng 85).
- Độ nhạy (không phải điểm chính thức): nếu coi AC-15 là "phủ mỏng" (mục 5, m-5) thì 37/38 = 97.4% → acCoverage 4 → total 88.00 (vẫn ≥ 85). Nếu M-2 bị tính là lỗi correctness (caseCompleteness 3) → 88.00 (vẫn pass).
- Ghi chú gate: không critical / high; ⑤ = 5; không finding thiếu evidence; total ≥ 85 → pass. Hard gate `security-test`: SEC-1…10 đủ (SEC-1 [122]; SEC-2 [123]; SEC-3 [102][103]; SEC-4 [104]; SEC-5 [111]; SEC-6 [109][135]; SEC-7 [135] B; SEC-8 [089][123]; SEC-9 [139] B; SEC-10 [101][119]); 0 payload (script chặn `<script`, `alert(`, SQL, `onerror`, `javascript:`; tên Company đặc biệt [139]–[141] mô tả bằng lời). Hard gate `cross-service-e2e`: web → sandbox callback → kích hoạt → tin ([001]–[040], [113][114]); Job 08:00 → tin Hết hạn ([041], [119]); 4 môi trường AC-35 ([098]–[101]).

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 143 hàng `[BNDG_nnn]` liên tục 001–143, A 001–123 / B 124–143, mọi hàng đủ 15 ô; Round 1/2/3 = `Todo` 143/143 (khớp bảng Manual test `:18-22`); Error Code / Date / Tester trống; Expected mọi dòng bắt đầu bằng số bước và số đó có trong Steps (0 lệch, script); 0 Expected đặt trên bước "Hậu điều kiện"; 0 "ĐO & GHI" ở nhóm A; 0 tham chiếu `[BNDG_nnn]` hỏng; 3 case có bước cuối không Expected ([068] b6, [101] b4, [128] b6) đều có chủ đích (ghi Data / evidence / lặp tuỳ chọn) |
| ID-MAP | 143/143 hàng khớp Purpose + Category + nhóm A/B với file gộp (script); 6 Q tạm → Q-22…27 khớp; `C-16_b` P3 → `C-16_c` đúng |
| Trace → nguồn | Mọi mã Trace nằm trong tập hợp lệ (script); GA nhắc ở Expected / Note / Steps đều có trong Trace (0 vi phạm — lỗi hay gặp nhất đợt 1); nhãn `BND:<dòng>` (AC / FR / BR / NT) khớp bảng dòng nguồn (65 tham chiếu; 17 "lệch" là hàng con của bảng BR-01 / BR-03, đúng); max dòng viện dẫn 678 = hết file |
| Thống kê / ma trận | Dựng lại từ Trace + Note: Category A (54 / 18 / 35 / 14 / 2) và B (13 / 3 / 2 / 2) khớp `:297`; E-01…E-17 (68, 32, 4, 8, 5, 34, 27, 3, 6, 4, 10, 2, 2, 25, 12, 5, 18) khớp `:327-343` và TP §3.2 `:84-89`; 133/143 có E, 122/143 ngoài sandbox khớp TP `:91`; ma trận FR/BR/NT/NFR/PRE/DoD (`:355-404`), AC (`:408-447`), Mẫu (`:451-472`) khớp 100% cột Trace nhóm A không Chờ (BR-10 ở script lệch do ký tự `\|` trong ô, đã tự kiểm bằng mắt: đúng); 103 mã: 98 phủ + 3 một phần + 2 chưa phủ nhóm A (BR-11, NFR-05) khớp `:300` |
| Chờ Q | Đúng 10: Q-02 ×3 [036]–[038], Q-04 ×4 [060]–[063], Q-15 ×1 [054], Q-19 ×2 [011][012]; 10/10 có `❓ Cần chốt` + "KHÔNG tính phủ"; 0 Chờ ngoài danh sách brief §6; AC-15 chính [053] dùng GA-12 không Chờ (đúng quyết định Hồng); mọi case Chờ đã viết đủ bước + dữ liệu |
| Expected tính được từ seed | 0 chỗ chép số ví dụ Mẫu (script tìm `112.000`, `9.767.800`, `19.000`, companyId 243/518/1027/864/305, tên Company mẫu, `*******678`, ngày 21/12…): chỉ còn trong câu **phủ định** hoặc "vd" ([074] "không phải giá trị Mẫu 1", [084], [085]); số tiền = `{TT bước n}` (Tổng thanh toán GA-05); ngày = `{T±k}` / `{T+n tháng}`; chuỗi che = cột "Chuỗi che kỳ vọng" TP §3.4 (kiểm tay U-01…U-11: `*******101`, `*******102`, `n***@testmail.gopany.test`, `t***@gmail.com`, `p***@…`, `h***@gmail.com`, `l***@…`, `a***@…` đúng BR-07) |
| BR-01 / BR-03 | Thứ tự xét #1…#6 và tiêu đề 6 loại đúng chữ `BND:185-190`; ma trận loại × dòng kiểm tay trên [074] (11 dòng), [075] (14), [078] (11), [081] (12), [082] (13), [083] (10) — đúng số dòng, đúng thứ tự Company → Gói → Gói trước → Kỳ → Người dùng → Dung lượng → Số tiền → Hết hạn → Nguồn gói → Liên hệ → Thời gian; Kỳ ẩn ở gói tặng / nội bộ đặt ([046][047]); Mua thêm "cũ → mới nếu tăng" ([033]–[035], [082]) |
| BR-04…08, BR-12 | "⏳ Gói trước: {tên}, hết hạn dd/MM/yyyy" + "(nội bộ đặt)" ([006][017][031]); Nguồn gói ∈ {Mã ưu đãi, Nội bộ đặt}; Số tiền VNĐ chấm nghìn + " đ" ([084][085]); ngày dd/MM/yyyy ([086]); Thời gian `dd/MM/yyyy HH:mm:ss (VN)`, lúc kích hoạt, giờ VN ([087][088]); Company 2 dòng thụt lề, companyId số không ngoặc kép, name giữ nguyên không che ([107][108]); đúng 1 dòng liên hệ theo cách đăng ký, người mua vs chủ ([089]–[097]) |
| BR-15 / Job | 08:00 VN ([041] tự nhiên, [119]), hôm trước ([041][051]), bỏ Company còn hạn ([048][049][050]), chỉ gửi tin không đổi trạng thái ([041][043][121]), không chạy bù ([052]), idempotent ([055]–[057]), quá hạn trước mốc ([053][054]). Mọi kết luận "Job không gửi" có [ĐỐI-CHỨNG] (log Job + Company đối chứng có tin) trừ [053] (đã tự ghi lý do, `:97`) |
| Nhóm A / B | Vế BR không có AC (BR-02/03/04/05/06/07/08/09/10/12/13/14/15, NFR-01/03/06, PRE, DoD-03…05) đều ở nhóm A (Expected khẳng định đúng chữ tài liệu, Trace ghi BR); nhóm B 20/20 là ĐO & GHI / chỉ đo được / gián tiếp; 0 vế tài liệu đã khẳng định bị nhét vào ĐO & GHI (ngoại lệ nhẹ: m-9) |
| Out of Scope | 0 case khẳng định hành vi mới cho `BND:55-66`; case âm chỉ ở FR-07, FR-09, FR-10, FR-11, AC-14…17, AC-25…28; "kỳ ngắn hơn khi còn hạn" (BND:62) không bị khẳng định — [004] là Nâng gói (khác gói), [124] B ĐO & GHI; AC-24 không có case |
| Nhãn "ĐÃ CHỐT" | Dùng đúng cho brief §6 (23/12); GA ghi "đã duyệt", không phải câu trả lời BA; Q-01…27 đều "Mở"; không có chỗ gán ĐÃ CHỐT cho thứ chưa có quyết định |

## 3. acCoverage — minh bạch theo SCORING (quy tắc 18/12)

- AC bị **loại khỏi mẫu số** (mọi case nhóm A đều `Chờ`): **không có**. Hai AC có case Chờ đi kèm vẫn có case khẳng định không Chờ: AC-12 → [010] (Chờ [011][012] Q-19: vế Số tiền / ai được hưởng); AC-15 → [053] (Chờ [054] Q-15: biên T−1). AC-28 có [047][050][070][071] không Chờ ([061] Chờ Q-04 chỉ ở vế Kỳ / Nguồn gói).
- Số liệu: **headline 38/38 = 100% → 5; đếm nghiêm 38/38 = 100% → 5.** BR-01…15 (trừ BR-11), FR-01…12, NT-01…06, Mẫu 1…20, NFR (trừ NFR-05), PRE, DoD-03…05 đều có ≥ 1 case A không Chờ (script).
- Vế con chưa phủ vì Chờ (không làm AC / BR thành "chưa phủ"): BR-05 / AC-12 vế Số tiền 6 + 1 [011]; BR-13 / AC-12 [012]; BR-01 / BR-02 ca nội bộ đặt DN còn hạn [036]–[038]; BR-03 / BR-04 / FR-09 dòng Kỳ + Nguồn gói [060]–[063]; BR-15 biên mốc [054]. Khi chấm execution / sign-off các vế này phải có Q trả lời (đếm nghiêm).

## 4. Must-fix (critical / high)

Không có.

## 5. Major (should-fix, không loop-back)

| # | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer; vế TP: qa-test-planner) |
| --- | --- | --- | --- |
| **M-1** | BR-14 vế "hết hạn **chưa** về Miễn phí" — [BNDG_048] `NR-BOT-NOTI-DOI-GOI.md:92` (bước 2 `:92`), ma trận BR-14 `:382`, "Kiểm điểm chéo" `:474-489`, TP `:470` ↔ nguồn `BND:233` | Nguồn viết "gói cuối cùng trước khi hết hạn, **dù workspace đã về Miễn phí hay chưa**". Vế "đã về Miễn phí" có ≥ 8 case ([005][006][007][013]–[015][017]–[019][028][029][031][032][040], mọi case H2). Vế "chưa về" chỉ có [048], mà bước 2 chính là "U-01 chuyển sang workspace C-41" (mở workspace sau ngày hết hạn → FR-11 / `BND:61`, `:237` đưa về Miễn phí) và **bước 2 không có Expected** → case không chứng minh được trạng thái "chưa về". Đánh giá mức độ: **major nhẹ** — Expected của [048] (Gia hạn + "⏳ Gói trước: Đội nhóm, hết hạn {T−1}") đúng ở cả hai trạng thái nên rủi ro lọt lỗi thấp, nhưng đây là thay đổi chính của v1.2 và ma trận đã tự ghi "Phủ một phần"; không ảnh hưởng acCoverage (AC-16 / AC-05 vẫn có case) | **(a) Làm ngay, rẻ, giữ ID:** thêm Expected bước 2 của [048] (dạng ghi Actual, không phải ĐO & GHI nhóm A): "ghi gói hiển thị ngay khi mở workspace C-41 (Miễn phí / Đội nhóm đã hết hạn)"; Note: "hiện Đội nhóm đã hết hạn → case phủ vế 'chưa về'; hiện Miễn phí → vế 'chưa về' = NA, BR-14 giữ Phủ một phần". **(b) Đủ 100%:** thêm 1 case A mới ID `[BNDG_144]` nối cuối nhóm A (đúng quy ước 18/12, không đánh lại) theo đề xuất `:488` (FR-08, đơn Gia hạn Đội nhóm 12 tháng tạo khi còn hạn T−1, chuyển khoản sai nội dung, [KHÔNG-MỞ] qua 00:00 ngày T, nội bộ kích hoạt 06:30–07:55 → 1 tin "🔁 KHÁCH GIA HẠN GÓI" + "⏳ Gói trước: Đội nhóm, hết hạn {T−1}", Job 08:00 không Hết hạn). Cần: Company mới C-129 ở TP §3.6, E-01 + E-07; **kèm 1 Q mới** (loại tin xác định lúc tạo đơn hay lúc kích hoạt — nếu lúc tạo đơn thì đơn còn hạn → không có Gói trước, case không chứng minh được vế này) và rủi ro Q-24 (QR 15 phút) → nếu vướng thì case `Chờ Q-nn`, vẫn không tính phủ. **(c) Nếu không làm (a)/(b):** giữ "Phủ một phần", ghi rõ ở TP §4.2 (xem m-8) là ngoại lệ chấp nhận |
| **M-2** | Case "không có tin" của giao dịch / FR-09 thiếu đối chứng "bot đang sống": [064] `:112`, [065] `:113`, [067] `:115`, [068] `:116`, [070]–[073] `:119-122` (và [039] bước 3 `:75` chỉ trước tin dương cùng case nên chấp nhận được) | Các case Job đã có [ĐỐI-CHỨNG] (quy ước P2 `:574`: log Job + Company đối chứng có tin) nên phủ định chứng minh được. 8 case giao dịch / nội bộ ở trên kết luận "không có tin mang companyId …" chỉ dựa [LỌC] theo companyId + cửa sổ 5 / 20 phút, không có tin dương nào trong cùng cửa sổ chứng minh webhook / bot đang chạy (case webhook lỗi [109]–[112], [133], [135], [137], [138] có thể chạy cùng ngày, `:610`) → có thể Pass giả khi bot hỏng. [066] và [069] không bị vì có tin dương sau đó | Thêm 1 khuôn quy ước chung (P2 `:572` hoặc "Chung toàn feature" `:498`) **[ĐỐI-CHỨNG-GD]**: trong cùng cửa sổ quan sát có ≥ 1 tin dương khác (tin dựng / case lân cận, Thời gian nằm trong cửa sổ, đúng Staging); không có → kết luận "không có tin" = NA (không Pass). Gắn vào Expected cuối của 8 case. Cách rẻ nhất: xếp mỗi case âm ngay cạnh một case mua gói dương (vd [001]) hoặc bắt đối chứng = tin dựng của case đó |

## 6. Minor

| # | Case · dòng | Vấn đề | Đề xuất |
| --- | --- | --- | --- |
| m-1 | [126][127][128][133]–[143] Note (`:219-221`, `:240-254`) vs Thống kê `:298` | 14/20 case B chỉ ghi "Ưu tiên" + "Loại: QA bổ sung", thiếu dòng "KHÔNG tính phủ" (6 case B còn lại có); mục B (`:201`) và Thống kê `:298` đã khẳng định cả nhóm "không tính vào độ phủ" nên không sai nghĩa | Thêm "KHÔNG tính phủ" vào Note 14 case (cơ học) |
| m-2 | [BNDG_037] `:72`, [BNDG_038] `:73` | Chờ Q-02 quá rộng: BR-01 #5 đòi "lớn hơn" nên ca "bằng" / "nhỏ hơn" rơi #6 Gia hạn theo chữ tài liệu; còn hạn → không có "⏳ Gói trước" (BR-03). [038] Expected còn viết "'🔁 KHÁCH GIA HẠN GÓI' là ứng viên duy nhất" nhưng vẫn Chờ. Chỉ vế Kỳ / ngày hết hạn mới phụ thuộc Q-02 (gói nội bộ không có kỳ) | Chuyển vế "loại tin = Gia hạn, không Gói trước" sang khẳng định (hoặc ghi rõ lý do giữ Chờ); Chờ chỉ cho Kỳ + Hết hạn. Không đổi số case Chờ (10 → vẫn 10, mỗi case còn vế Chờ) |
| m-3 | [BNDG_110] `:178` Expected b2 | Khẳng định số "t2 − t1 < 60 giây" trong nhóm A; tài liệu không có ngưỡng, TP §2 "Perf-smoke … không đặt ngưỡng" (GA-13); vế định lượng đã ở B [133] (`:240`) | Đổi thành "khách đi tiếp ngay, không chờ hết thời gian chờ của Mattermost; ghi t2 − t1 vào Actual" (hoặc dời ngưỡng sang [133]) |
| m-4 | [BNDG_023] `:55` Expected b3 | "Thanh toán thành công" không có nhánh "hệ thống không cho mua lại khi còn hạn → ghi Actual, Round = NA" như [020][022][004]; kỳ 6 tháng khi đang dùng "6 + 1" có thể bị coi là kỳ ngắn hơn (OOS `BND:62`) | Thêm nhánh NA như các case lân cận |
| m-5 | [BNDG_053] `:97` (AC-15) | Company hết hạn **T−3**, Job ngày T chỉ lấy gói "hết hạn hôm trước" (T−1, `BND:235`) → không gửi tin dù quy tắc mốc có hay không; case chỉ chứng minh "không dồn tin cũ". Vế phân biệt mốc nằm ở [054] (Chờ Q-15). AC-15 vì thế đếm là phủ nhưng mỏng | Ghi vào Note [053]: "không phân biệt quy tắc mốc với quy tắc 'hôm trước'; phần phân biệt ở [054]"; báo BA (Q-15) rằng AC-15 thực chất xoay quanh biên T−1 |
| m-6 | [BNDG_085] `:141` | Expected "ST < 1.000.000 đ" và "đúng 1 dấu chấm" khẳng định không điều kiện; [084] đã có nhánh hedge "BG-01 < 1.000.000 → NA" cho chiều ngược lại | Thêm nhánh: ST ngoài [1.000; 1.000.000) → ghi Data, vế "đúng 1 dấu chấm" NA |
| m-7 | INTAKE `:207` | Tiêu đề §5 vẫn "GA-01…GA-14 — CHƯA DUYỆT, chờ Hồng ở gate", trái `:11` (status `high-risk-confirmed`, GA duyệt) và TP §5.4 `:408` "ĐÃ DUYỆT 23/12" | Sửa nhãn thành "ĐÃ DUYỆT 23/12/2026 (brief OUTLINE-2312 §6)" |
| m-8 | TP `:364` (§4.2 Exit) | "mỗi … BR-01…15, … NFR-01…06 có ≥ 1 case" nhưng BR-11 / NFR-05 chỉ phủ gián tiếp ở nhóm B ([136] `:244`, [135] `:243`) và BR-14 một phần (M-1) → sign-off không bao giờ đạt chữ | Thêm câu ngoại lệ: BR-11, NFR-05 ngoài black-box (chỉ B, cần Dev rà E-13); BR-14 vế "chưa về" nếu chưa làm M-1(b) |
| m-9 | [BNDG_124] `:210` Expected b4 | ĐO & GHI "có dòng '⏳ Gói trước' không" trong khi BR-03 Hạ gói ghi "Có" (`BND:199`); phần đáng đo là ngày trong dòng đó (ngày tương lai?) | Bỏ vế "có / không", giữ vế ngày |
| m-10 | [BNDG_107] `:174`, [BNDG_020] Nguồn, [BNDG_013] Nguồn | `<T−1>` thay `{T−1}` (ký hiệu không thống nhất); trích `BND:199` ở [020] ghép nhãn cột "Gói trước:" với ô bảng; trích `BND:233` ở [013] lồng ngoặc kép (nguồn có `"Nâng gói: Miễn phí → Đội nhóm"` trong ngoặc kép) | Cosmetic, sửa khi có dịp |

## 7. BR-11 và NFR-05 chỉ gián tiếp ở B ([135][136]) — có hợp lý ngoài black-box không

**Hợp lý.** BR-11 ("channel, mẫu tin, giờ Job do dev cấu hình cứng") và NFR-05 ("URL webhook / token lưu trong cấu hình server, không ghi trong mã nguồn") là ràng buộc về nơi lưu cấu hình, không có hành vi quan sát được từ web Gopany hay Mattermost:
- Hệ quả quan sát được của BR-11 đã có ở nhóm A qua BR-10 (tên channel + Private, [098]–[104]), BR-03 / NT (mẫu tin, [074]–[083]), BR-15 (giờ Job 08:00, [041], [119]).
- NFR-05: không chứng minh được "không có trong mã nguồn" từ bên ngoài; [135] kiểm phía trình duyệt (Network / View Source không lộ URL, token, tên channel, lý do lỗi) và ghi rõ không thay cho rà cấu hình của Dev (E-13) — trung thực. [136] chỉ quan sát gián tiếp (không có mục cấu hình bot trong admin theo `BND:56`, giờ Job ổn định 2 ngày) và ghi "không khẳng định BR-11".
- Cách xếp đúng quy ước Hồng 20/11 (nhóm B chỉ cho phần "chỉ đo được"); ma trận (`:379`, `:394`) và TP §1 `:29` ghi minh bạch "Chưa phủ nhóm A — gián tiếp".
- Chỉ cần vá câu chữ exit criteria (m-8). Nếu Hồng muốn "đóng" hai mã này: xin Dev biên bản rà cấu hình (E-13) làm evidence thay case.

## 8. Điểm cần Hồng quyết (không trừ điểm)

1. **BR-14 vế "chưa về Miễn phí"** (M-1): (a) chỉ thêm quan sát bước 2 [048]; (b) thêm case A `[BNDG_144]` FR-08 + Company C-129 + 1 Q mới; (c) giữ Phủ một phần. Khuyến nghị: (a) ngay + (b) nếu Dev có E-07 kích hoạt đơn đã tạo ở ngày T.
2. **8 case âm thiếu đối chứng** (M-2): thêm khuôn [ĐỐI-CHỨNG-GD] vào quy ước chung (khuyến nghị) hay chấp nhận rủi ro Pass giả.
3. **Rủi ro thực thi:** 122/143 case (85%) cần hook / quyền Dev ngoài sandbox (E-01 68 case, E-02 32, E-14 25, E-17 18 …); INTAKE ước 50–70 Blocked. Nếu Dev chưa cấp E-01 / E-02 / E-06 trước Round thì gần như toàn bộ P1 / P2 `Blocked (môi trường)` — nên chốt hook với Dev trước khi lên lịch Round (TP §5.2 mục 1).
4. **4 Q chặn cục bộ + Q-11, Q-18, Q-20** vẫn mở, gửi BA: Q-02, Q-04, Q-15 (kèm nhận xét m-5: AC-15 xoay quanh biên T−1), Q-19; Q-11 (tên gói), Q-18 (mã ưu đãi tặng gói — thiếu mã = Blocked E-08), Q-20 (ADM004:319).
5. **Các lệch writer ↔ TP đã được planner đồng bộ** (Company đệm, bản sao `_b/_c`, E-16 = 4 link, C-24 / C-25 lên A…): TP đã sửa, không tính lại; chỉ còn m-7, m-8.

## 9. Việc cần planner / writer vá (không loop-back)

- **Writer:** M-1(a), M-2 (8 case), m-1 (14 case), m-2 ([037][038]), m-3 ([110]), m-4 ([023]), m-5 ([053] Note), m-6 ([085]), m-9 ([124]), m-10. M-1(b) chỉ khi Hồng chọn.
- **Planner:** m-7 (INTAKE `:207`), m-8 (TP `:364`), M-1(b) nếu chọn (TP §3.6 thêm C-129, E-01 / E-07, Q mới ở INTAKE §4 + TP §5.5), khuôn [ĐỐI-CHỨNG-GD] (M-2).

---

# Loop 1 — re-review rút gọn (2026-12-23, sau khi Hồng chọn "sửa hết")

- Phạm vi: diff từng ô giữa bản case trước sửa (`/tmp/claude-1001/s/010774706121/scratchpad/fix_BNDG/NR-BOT-NOTI-DOI-GOI.before.md`) và `wiki/qa/test-cases/NR-BOT-NOTI-DOI-GOI.md` hiện tại; đọc lại INTAKE `:207`, `:337`; TP `:108`, `:314`–`:320`, `:364`, `:398`–`:407`, `:505`. Chạy lại script cấu trúc / trace / E-xx / ma trận / ID-MAP trên bản mới. Read-only.
- Kết quả: **gate pass, total 94.00** (không đổi); 0 block, 0 major mở thật sự (M-1 xử lý theo phương án (a) có chủ đích, M-2 đóng), 0 lỗi mới do sửa.

## L1.1 Kiểm máy (bản mới)

- 143 dòng, mọi dòng đủ 15 ô; A 123 / B 20; 0 mã trace sai; 0 GA nêu trong chữ mà thiếu ở Trace; 0 Expected thiếu theo bước; 0 payload. Chờ vẫn 10 ([011][012][036][037][038][054][060][061][062][063]), đủ "KHÔNG tính phủ" và `❓ Cần chốt`. Phân loại không đổi (A 54 / 18 / 35 / 14 / 2, B 13 / 3 / 2 / 2).
- Nhóm B: [126][127][128][133]–[143] nay đều có "KHÔNG tính phủ".
- E-xx không đổi; ID-MAP khớp 143/143; ma trận khớp Trace (chỉ còn dương tính giả BR-10 do `\|` trong ô, ma trận đúng). TP: 80 mã `[BNDG_nnn]` duy nhất, đều trong 001–143.

## L1.2 Trạng thái từng finding

| Finding | Trạng thái | Bằng chứng |
|---|---|---|
| M-1 BR-14 "chưa về Miễn phí" | **Xử lý theo (a), phủ một phần có chủ đích** | [048] Steps ghi "gói hiển thị khi workspace C-41 mở", Expected bước 2 ghi Actual gói hiển thị (Miễn phí hay Đội nhóm đã hết hạn), bước 4 đúng ở cả hai trạng thái; Note + ma trận BR-14 vẫn ghi "Phủ một phần". Không tạo case mới (đúng lựa chọn Hồng) |
| M-2 "không có tin" thiếu đối chứng | **Đóng** | Quy ước chung mục 15 + TP §3.3 `:108` khuôn [ĐỐI-CHỨNG-GD]: không có tin dương đối chứng cùng cửa sổ → `NA`, không Pass; áp ở [064][065][067][068][070]–[073] (Steps / Data / Expected / Note) |
| m-1 nhóm B thiếu "KHÔNG tính phủ" | Đóng | L1.1 |
| m-2 [037][038] Chờ quá rộng | Đóng | Expected khẳng định Gia hạn (BR-01 #6), không có dòng "Gói trước"; Chờ Q-02 chỉ còn Kỳ / ngày hết hạn / Người dùng – Dung lượng; Note "Phạm vi Chờ"; Trace thêm BR-03 |
| m-3 [110] ngưỡng 60 giây | Đóng | ngưỡng định lượng bỏ khỏi A, chỉ ghi t2 − t1 vào Actual; ngưỡng ở B [133] |
| m-4 [023] nhánh NA | Đóng | Expected bước 3 có nhánh NA + Note |
| m-5 [053] / AC-15 | Đóng (ghi nhận hạn chế) | Note nêu hạn T−3 không phân biệt luật "mốc" với "hôm trước"; ma trận AC-15 ghi "phủ mỏng" |
| m-6 [085] | Đóng | Data / Expected có nhánh 1.000 ≤ ST < 1.000.000, ngoài khoảng → NA cho vế "1 dấu chấm" |
| m-7 INTAKE `:207` | Đóng | tiêu đề "ĐÃ DUYỆT 23/12/2026 (Hồng, brief §6 mục 2…)" + dòng lịch sử `:337` |
| m-8 TP §4.2 BR-11 / NFR-05 | Đóng | `TP:364` ghi ngoại lệ (ngoài black-box, chỉ kiểm gián tiếp B [135][136]); lịch sử `:505` |
| m-9 [124] | Đóng | bỏ vế "có dòng Gói trước không" (BR-03 đã quy định Có), chỉ đo ngày |
| m-10 trích dẫn / placeholder | Đóng | [013][020] sửa câu trích; [107] `<T−1>` → `{T−1}` |
| TP §5.3 ID gộp, C-94_c / C-98_c | Đóng | `TP:314`, `:317`, `:320` ghi `_c` là dự phòng, không bắt buộc dựng; SEC-1…10 mỗi ID một dòng, case dẫn chiếu tồn tại |

## L1.3 Lỗi mới do sửa

Không có lỗi phải sửa. Hai ghi nhận mức nit, không trừ điểm:
- [037][038] nay khẳng định Gia hạn cho "số lượng nhỏ hơn / bằng" trong khi INTAKE Q-02 (`:173`) cũng hỏi "nhỏ hơn thì sao". Khẳng định bám đúng chữ BR-01 #5 / #6 (`BND:189`–`190`) và vế Kỳ / ngày hết hạn vẫn Chờ nên chấp nhận được. Nếu BA trả lời Q-02 theo hướng khác thì sửa lại [037].
- [ĐỐI-CHỨNG-GD] là quy ước gắn với case dương lân cận; thứ tự chạy do tester sắp. Không phải lỗi thiết kế.

## L1.4 Score (loop 1)

```yaml
score:
  antiHallucination: { faithfulness: 5, attribution: 5, contradiction: 5, subtotal: 15 }
  quality:
    acCoverage: 5       # 38/38; AC-15 "phủ mỏng" nhưng [053] là case A không Chờ nên vẫn tính phủ; 0 AC bị loại khỏi mẫu số; headline = nghiêm = 100%
    caseCompleteness: 4 # còn: BR-14 vế "chưa về Miễn phí" phủ một phần có chủ đích (a), AC-15 mỏng, mỗi AC thường 1 case chính; M-2 đã đóng nhưng điểm giữ 4 vì hai chỗ hở còn ghi nhận
    defectQuality: n/a
    automationStability: n/a
  total: 94.00          # 40*(15/15) + 60*(4.5/5)
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

- Độ nhạy (không chính thức): tính AC-15 là chưa phủ → 37/38 → acCoverage 4 → total 88.00, vẫn ≥ 85. Theo SCORING (HB-064) AC-15 chỉ bị loại khỏi mẫu số khi mọi case A của nó là Chờ, nên không áp dụng.
- Còn lại cho Hồng / BA (không chặn): xin Dev hook trạng thái gói để [048] ghi nhận chính xác; chờ BA trả lời Q-02 để mở [037][038]; 104 / 18 case A / B cần hook Dev ngoài sandbox (số 122 / 143 không đổi).
