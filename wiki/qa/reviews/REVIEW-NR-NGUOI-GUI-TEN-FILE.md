# REVIEW-NR-NGUOI-GUI-TEN-FILE (NGTF) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-NR-NGUOI-GUI-TEN-FILE.md` + `wiki/qa/test-cases/NR-NGUOI-GUI-TEN-FILE.md` (165 case = A 129 / B 36, mã NGTF, gộp từ 4 part, ID-MAP `wiki/qa/test-cases/_parts-NR-NGUOI-GUI-TEN-FILE/ID-MAP.md`) + `wiki/qa/intake/INTAKE-NR-NGUOI-GUI-TEN-FILE.md` (mục "Q bổ sung từ Phase 3 (18/12)" Q-17…Q-21). Nguồn: `tailieu/outline-2026-12-17/[NR-CR] [Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại.md` (134 dòng, tiền tố `ZNG:`).
- Mode: design · shift-left · loopIteration 0 · **lane high-risk** (Hồng nâng 17/12, hard gate `cross-service-e2e` XS-1…8) · reviewer: qa-reviewer · 2026-12-18 · read-only (không sửa case / plan / intake). Chuẩn chấm: brief `OUTLINE-1712/_brief-orchestrator.md` §4–§8, `wiki/SCORING.md` (kể cả quy tắc acCoverage 18/12, HB-064), skill `qa-test-case-writing`. Không đọc danh sách cấm §5.
- Các lệch TP đã biết (12 mục "Planner TP" ở `_notes-dot3-gop.md` dòng 58) và mặc định đang áp (GA-03 khẳng định; bộ H thiếu → Blocked môi trường; Mobile thiếu màn → Blocked; HIS-9 chưa chốt) **chỉ ghi nhận, không trừ điểm**. Mục 7 liệt kê lệch TP **thêm** ngoài 12 mục đó.
- Kết quả: **gate pass, total 91.33 (đếm nghiêm 85.33)**; 0 critical / high; **1 must-fix (medium)**; 6 should-fix; 8 nit.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 4     # ① 129/129 case A trace mã gốc có thật (NR-01, CR-01, BR-00…BR-28, AC-01…AC-26 theo bảng ánh xạ intake §2); 0 no-such-ac, 0 out-of-spec; GA chỉ GA-01…GA-07 (đã Hồng duyệt), 0 case nhắc GA ở Expected/Note mà Trace thiếu (script). Trừ 1: MF-1 — 6 case nhóm A ghim vị trí cắt "…" cụ thể ở Expected, ngoài chữ BR-15/BR-17 ("rút gọn bằng …", không nói cắt ở đâu)
    attribution: 5      # ② 109 trích `ZNG:<dòng> "…"` (129 đoạn sau khi tách "…") đối chiếu script với nguồn: 127 khớp đúng dòng, 2 lành tính (xem §2); G003/G006/G008/G024/G029/G032/ZDL/ZBL/XTFL_048 các dòng trích khớp chữ; Thống kê + ma trận 57 dòng khớp thực đếm (0 lệch); mọi finding dưới đây gắn dòng file
    contradiction: 5    # ⑤ 0 Expected trái nguồn; phần mơ hồ đều Chờ Q + "KHÔNG tính phủ" (A) hoặc ĐO & GHI (B); 14 chuỗi đếm 19/20/21 ký tự tự đếm lại trên seed: 0 lệch
    subtotal: 14
  quality:
    acCoverage: 5       # headline (đã loại AC chỉ Chờ, HB-064): 24/24 AC, 55/55 mã (AC + BR + NR-01 + CR-01) có >= 1 case nhóm A không Chờ. Đếm nghiêm: 55/57 = 96.5% → 4 (xem §3)
    caseCompleteness: 4 # Happy / Edge / Negative đủ ở phần lớn AC; AC-02, AC-09, AC-10, AC-22 chỉ Positive — SF-4
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 91.33          # headline: 40*(14/15) + 60*(4.5/5) = 37.33 + 54.00
  totalStrict: 85.33    # đếm nghiêm acCoverage = 4: 37.33 + 60*(4.0/5) = 37.33 + 48.00
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # MF-1 + SF-1…SF-4 nên vá bằng qa-test-case-writer trước khi chạy thực thi; không cần loop-back (0 critical/high, ⑤ = 5, không finding thiếu evidence, total >= 85 ở cả hai cách tính)
```

Ghi chú gate: không critical / high; ⑤ = 5; không finding thiếu evidence; total ≥ 85 theo SCORING (cả headline lẫn đếm nghiêm — hai số cùng nằm một phía ngưỡng 85, nhưng đếm nghiêm sát ngưỡng: 85.33). Tiền lệ Z04 (1 must-fix medium vẫn pass) áp dụng cho MF-1.

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 165 hàng `[NGTF_nnn]` liên tục 001–165, không trùng, A 001–129 / B 130–165; mọi hàng đủ 15 ô; Round 1/2/3 = `Todo` 165/165 (bảng Manual test `:21-23` khớp); Error Code / Date / Tester trống 165/165; Expected mọi dòng bắt đầu bằng số bước và số đó có trong Steps (0 lệch, script); 0 "ĐO & GHI" ở nhóm A; nhóm B có "Ưu tiên" + "Loại: QA bổ sung" 36/36; mọi case nhóm A có `Evidence:`; 0 tham chiếu `[NGTF_nnn]` treo; mã case đầu nội dung tin test khớp ID của case (0 lệch) |
| Thống kê (`:285-293`) | Khớp thực đếm: A 129 (P1 33 · P2 42 · P3 35 · P4 19), B 36 (6 · 10 · 3 · 17); A Positive 81 / Negative 8 / Edge 36 / UI 3 / Security 1; B Edge 26 / UI 5 / Negative 1 / Security 2 / Performance 2; Chờ 18 = Q-01 ×14 ([007][008][009][024][029][037][043][050][052][065][087][093][094][121]), Q-02 ×2 ([109][110]), Q-03 ×2 ([022][023]), 18/18 case Chờ có `❓ Cần chốt` + "KHÔNG tính phủ", 0 case ghi KHÔNG tính phủ mà Expected không có `Chờ Q-nn` |
| Ma trận BR / AC (`:316-371`) | 57 dòng dựng lại bằng script từ cột Trace nhóm A: tập "Khẳng định" và "Chờ" khớp 57/57 (0 lệch). GA-01 35 · GA-02 1 · GA-03 18 · GA-04 13 · GA-06 53 khớp số liệt kê ở `:303-304` |
| Trace → nguồn | Mọi mã Trace nhóm A thuộc NR-01, CR-01, BR-00…BR-28, AC-01…AC-26; BR-00, BR-18…BR-28 là mã QA tự đánh theo intake §2 (đã khai ở "Trục trace" `:14`, đúng skill); 0 case không có mã |
| Trích `ZNG:<dòng>` | Script tách 129 đoạn trích có ngoặc kép (tách tại "…"): 127 khớp đúng dòng cited. 2 lành tính: [NGTF_001] cite `ZNG:48-53` cho tiêu đề "Đối chiếu nguồn gửi và cách hiển thị" (tiêu đề ở `ZNG:46`, bảng ở :48-53); [NGTF_092] khác khoảng trắng quanh `: ` |
| Trích spec cũ | `G003:84, 183, 185, 187, 201 (UC-08 + toast "Đã chuyển tiếp" :213), 266 (E02), 302 (BR06 24 giờ), 306 (BR10), 333/335 (Đang gửi / Lỗi gửi), 385 (Web only), 456, 458`; `G006:45, 345`; `G008:129, 185, 192`; `G024:107, 140`; `G029:90`; `G032:135, 138, 139, 141, 143, 148` (bản "(1)"); `ZDL:41` (danh sách đuôi file popup), `ZBL:46, 54`, `[XTFL_048]` `NR-XEM-TRUOC-FILE.md:90` đều khớp dòng và chữ. Ngoại lệ: `G006:27` (Q-12) và `G003:492` — xem N-4 và SF-2 |
| Expected tính từ seed | Tự đếm lại: NS-20 "Nguyễn Thị Hà Phương" = 20; NS-21 = 21 (20 đầu "Nguyễn Thị Kim Phươn"); ZB = 20; ZC = 21 (20 đầu "Lụa Hà Đông Chính Gố"); K5 = 27 (20 đầu "Nguyễn Hoàng Thiên P"); K6 = 24, emoji là ký tự thứ 20; GN-19/20/21/40 = 19/20/21/40, 20 đầu của GN-21 "Chị Linh Kế Toán 000", của GN-40 "Chị Linh Kế Toán trư" — 0 lệch so với Expected [020], [090]–[101], [147], [156] |
| GA chưa duyệt | Không dùng: chỉ GA-01…GA-07 (Hồng duyệt 17/12, intake `:130-136`); không có GA mới (TP §8.2) |
| Chờ ↔ không tính phủ | Không case Chờ nào được tính phủ độc lập: AC-03, AC-04 chỉ có case Chờ (ghi rõ ở ma trận `:339-340`); BR-03, AC-08, AC-15, AC-16, AC-20, BR-25, BR-26 "Phủ một phần" ghi đúng vế Chờ |
| Payload | 0 payload (grep script / alert / OR 1=1 / DROP / onerror: không có); [152] mô tả "chuỗi giống thẻ in đậm" bằng lời, đúng brief §5 |
| OOS (`ZNG:33-35`) | Không case chức năng ảnh thu nhỏ / icon riêng theo loại / mở-tải file từ dòng; chỉ phủ định ([034] "không ảnh thu nhỏ", [041] "bốn icon giống nhau"). Click dòng file không viết (đã có [XTFL_048]) — đúng TP §1 |
| Hard gate XS-1…8 | Đủ 8 chuỗi, mỗi chuỗi ≥ 1 case (`:297-305`); quan sát hai phía: XS-1 [007] (app Zalo b2 + web b3-4), XS-3 [052]/[053] (web + app Zalo b4-5), XS-6 [021] (app Zalo b2 + web b5-6), XS-7 [128]/[129] (3-4 nơi đồng thời), XS-8 [119]–[127]; XS-2/4/5 thao tác ở app Zalo, quan sát ở Gopany (đúng chiều của AC). **XS-1 chỉ có case Chờ Q-01** — xem §8 |
| Thứ tự chạy / seed | R-set đọc trước mọi case gửi vào ZB (Quy ước 13.2 liệt kê [022]–[025], [093], [134] chạy sau); bộ H đọc trước, các case mở HIS-* ([120][121][123][126]) sau, [150] ngắt kết nối ZC cuối; [117] mở RS-1 cuối Round; A-N4 tự dựng + giải tán trong từng case; K2/K3/K4 tự khôi phục. Không phát hiện vòng phụ thuộc. Số case cần app Zalo thật: 101/165 (TP §2 ước ≈ 35) — xem SF-5 |

## 3. Chờ / acCoverage — hai số theo SCORING (HB-064)

AC (hoặc mã) chỉ có case nhóm A `Chờ Q-nn` (đã viết đủ bước + dữ liệu, Expected vế phụ thuộc Q ghi `Chờ`):

| AC | Q chặn | Case Chờ | Đủ bước + dữ liệu? |
| --- | --- | --- | --- |
| AC-03 | Q-01 | [NGTF_007], [NGTF_008] | Có (Steps 4 / 3 bước, Data, seed A-2/A-1) |
| AC-04 | Q-01 | [NGTF_009] | Có |

- **Headline (đã loại AC-03, AC-04 khỏi mẫu số):** AC 24/24, mã 55/55 → **acCoverage 5**.
- **Đếm nghiêm (coi AC-03, AC-04 chưa phủ):** 55/57 = 96.5% (AC: 24/26 = 92.3%) → ≥ 90% → **acCoverage 4** → total 85.33.
- Hai số **cùng phía ngưỡng gate 85** (91.33 và 85.33) nên không đổi gate; đếm nghiêm sát ngưỡng — nếu SF/MF sửa làm rơi thêm ≥ 0.4 điểm ở dim khác thì phải xem lại. `qa-wiki-logger` giữ cột "AC phủ %" ở `QA_COVERAGE_MATRIX.md` theo số nghiêm: **96.5% (55/57; AC 92.3% 24/26)**, không đẩy số 100% lên matrix.
- Phủ một phần (có ≥ 1 case khẳng định nhưng vế chính Chờ): BR-03 (chỉ [120] khẳng định vế phủ định; vế "tên Zalo của tài khoản gửi" 14 case Chờ Q-01), AC-08, AC-15, AC-16, AC-20, BR-25, BR-26 — không tính vào phần thiếu khi chấm design, **vẫn chặn exit criteria khi sign-off** (SCORING: execution đếm nghiêm).

### Truy vết AC (nhóm A; `*` = Chờ)

| AC | Case | Lớp |
| --- | --- | --- |
| AC-01 | [002], [003], [004], [033] | Happy, Negative ([004]) |
| AC-02 | [006] | Happy (SF-4) |
| AC-03 | [007]*, [008]* | Happy, Edge — Chờ Q-01 |
| AC-04 | [009]* | Happy — Chờ Q-01 |
| AC-05 | [010], [011], [012], [033] | Happy, Edge ([012]) |
| AC-06 | [013], [014], [015], [033] | Happy, Edge ([015]) |
| AC-07 | [016]–[021] | Happy, Edge ([020] mobile) |
| AC-08 | [022]*, [023]*, [024]*, [025] | Happy, Negative — [1] Chờ Q-03, [2] Chờ Q-01 |
| AC-09 | [026], [027], [028], [029]* | Happy (SF-4) |
| AC-10 | [030], [031], [032] | Happy (SF-4) |
| AC-11 | [034]–[036], [037]*, [075] | Happy |
| AC-12 | [038]–[043], [075], [102] | Happy, UI, Edge |
| AC-13 | [044]–[046], [067], [068] | Happy, Edge |
| AC-14 | [047]–[049], [069], [070], [075] | Happy, Negative, Edge |
| AC-15 / AC-16 | [050]* + [051] / [052]* + [053] | Happy (Chờ), Negative |
| AC-17 | [054], [055], [128] | Happy |
| AC-18 | [056]–[058], [067] | Happy, Edge |
| AC-19 | [059], [060], [061], [107], [129] | Happy, Edge |
| AC-20 | [062]–[064], [065]*, [066], [068] | Happy, Edge |
| AC-21 | [071]–[074], [128], [129] | Happy, Edge |
| AC-22 | [080], [081], [082] | Happy (SF-4); im lặng ở [146] nhóm B |
| AC-23 | [085], [086], [087]*, [088], [089], [109]*, [110]* | Happy, Edge |
| AC-24 | [090]–[101], [093]*, [094]*, [109]*, [110]* | Happy, Edge (< 20 / = 20 / > 20 đủ) |
| AC-25 | [102]–[108] | Edge (cả dòng) |
| AC-26 | [111]–[118] | Happy, Security ([115] quyền), Edge |

## 4. Must-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer) |
| --- | --- | --- | --- | --- |
| MF-1 | medium (Expected ngoài chữ nguồn → fail oan) | [NGTF_088] `:146` b3; [103] `:163` b3; [104] `:164` b4; [105] `:165` b3; [107] `:167` b3, b5; [108] `:168` b2 (nguồn `ZNG:73`, `:75`, `:86`, `:118`) | Expected nhóm A ghim **đúng vị trí cắt "…"**: `…bắt đầu bằng Nguyễn Thị Kim Phương: NGTF_088 Nội dung…`; `…hop-tac-…` ([103]); `Nguyễn Thị Kim Phương: [Đã thu hồi] NGTF_104 Nội dung…`; `Nguyễn Hoàng Thiên Phúc Lâm: NGTF_105c Nội dung…`; `Nguyễn Hoàng Thiên P…: NGTF_107 Nội dung…`; `Trần Minh Quân: NGTF_108 Nội dung…`. Tài liệu chỉ nói "phần vượt không gian rút gọn bằng `…`" (`ZNG:73`, `:75`, `:86`, `:118`) — vị trí cắt phụ thuộc chiều rộng. Cụ thể [108] b2 ở 1920×1080 (sidebar chưa kéo hẹp) hiện tới đâu chưa ai biết, nhưng Expected đã chốt cắt ngay sau "Nội dung"; [104] b4 ở W-NARROW tiền tố + nhãn đã ~35 ký tự, rất có thể bị cắt trước "Nội dung". Quy ước 7 (`:388`) nói "phần nhìn thấy phải trùng đầu chuỗi" — trái với việc Expected viết sẵn điểm cắt | Viết lại Expected dạng bất biến theo chiều rộng: "dòng một dòng, bắt đầu bằng `<phần chắc chắn hiển thị: tên + `: ` (+ nhãn)>`, **kết thúc bằng `…`**, phần nhìn thấy là đầu chuỗi kỳ vọng `<chuỗi đầy đủ>`; ghi chiều rộng sidebar và ký tự cuối nhìn thấy vào Actual". Giữ nguyên các vế quan trọng đã đúng chữ: tên không bị cắt riêng ở mốc 20 (desktop) / 20 ký tự đầu + `…` + `: ` (mobile), nhãn không tách dòng, chiều cao item bằng item tham chiếu. [089] `:147` b3 đã viết đúng kiểu này — dùng làm mẫu |

## 5. Should-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer) |
| --- | --- | --- | --- | --- |
| SF-1 | medium (B có Expected khẳng định) | [NGTF_134] `:207` (nguồn GA-02, `ZNG:59`, `:63`) | Case nhóm B nhưng Expected b2, b3 khẳng định (`Phương Nam Bookstore: …` theo GA-02) và **không có ĐO & GHI**; Trace "BR-01 (liên quan) · BR-05 · GA-02". GA-02 đã duyệt (brief §7) nên khẳng định không sai, nhưng nhóm B không được khẳng định như requirement (skill: nhóm B = ĐO & GHI) | Chuyển [134] sang nhóm A (Trace `BR-05 · BR-01 · GA-02`, thêm vào ma trận BR-05, bỏ "Loại: QA bổ sung"), hoặc giữ B và đổi b3 thành "ĐO & GHI … dự kiến theo GA-02" |
| SF-2 | medium (Note sai nguồn) | [NGTF_036] `:76` Note + Data (b), Steps b4–b5 | Note khẳng định "Gopany không có chức năng gửi sticker → bước 4–5 ghi NA" nhưng `G003:492` ("Icon sticker \| Gửi sticker") cho thấy khung soạn tin Gopany có gửi sticker; Data (b) lại ghi "sticker trong bộ sticker của Gopany" — tự mâu thuẫn. Tester đọc Note có thể bỏ qua b4–b5 | Sửa Note: "Nếu env không có sticker để gửi → b4–b5 NA 'dữ liệu chưa đạt', Expected giữ nguyên"; bỏ câu khẳng định "không có chức năng" |
| SF-3 | medium | [NGTF_148] `:229` Data (a), b1; Expected b1, b3 | Case dựng "hai khoảng trắng liền nhau" cho gợi nhớ nhưng `G032:141` BR07 ghi: khi lưu **trim và thu gọn khoảng trắng liên tiếp** → tên lưu chỉ 20 ký tự "Chị Linh Kế Toán 004", không bao giờ có hai khoảng trắng; "21 ký tự nếu giữ" và "`Chị␣␣Linh Kế Toán 00…: `" không xảy ra; b1 "popup giữ hay gộp" đã có đáp án trong G032 | Đổi mục tiêu: (a) khẳng định theo G032:141 — nhập hai khoảng trắng → lưu còn một → mobile hiện đủ `Chị Linh Kế Toán 004: ` (20, không `…`); (b) vế `…` là U+2026 hay ba chấm giữ ĐO & GHI. Hoặc chuyển nguồn tên sang tên Zalo có khoảng trắng kép nếu app Zalo cho đặt |
| SF-4 | low (`missing-case-class`: Edge) | AC-10 [030]–[032] `:68-70`; AC-09 [026]–[029] `:63-66`; AC-02 [006] `:37`; AC-22 [080]–[082] `:136-138` | Chỉ có luồng Positive. AC-10 chưa có chuyển tiếp **tin file / ảnh** (người gửi = người chuyển tiếp + `{icon} tên file` / `[Hình ảnh]`); AC-09 chưa có trả lời tin file / ảnh; AC-02 chỉ một case | Thêm tối đa 2 case Edge, tránh độn: (1) AC-10: nhân sự chuyển tiếp tin file F-29 vào hội thoại cá nhân → `Trần Minh Quân: {icon} bao-cao-doanh-so-thang-12.pdf`; (2) AC-09: thành viên trả lời tin ảnh trong nhóm. AC-02 / AC-22 giữ nguyên ([146] đã phủ nhánh im lặng) |
| SF-5 | low (feasibility) | Quy ước 13 `:394-401`; TP §2 `:41` | 101/165 case có thao tác trên app Zalo thật (K1 31 case, K3 30, K2 18, ZA 17…) trong khi TP §2 ước ≈ 35. Quy ước 13 sắp theo part, không theo thiết bị / tài khoản Zalo đang đăng nhập → executor phải đổi tài khoản trên 1–2 điện thoại rất nhiều lần, và case "đồng thời" cần ≥ 2 thiết bị | Quy ước 13.4: thêm gợi ý nhóm các case cùng tài khoản đang đăng nhập (K1 / K3 / chủ ZA) chạy liền nhau nhưng **giữ ràng buộc R-set / H-set / [117] / [150]**; planner sửa số ước ở TP §2 và Entry S-SEND (cần ≥ 3 thiết bị Zalo hoặc lịch đổi tài khoản) |
| SF-6 | low | [NGTF_105] `:165` Steps b2, Expected b3; Quy ước 13.6 | Case làm A-N1 thành "chưa đọc ×3" ở W-NARROW rồi tự đưa về đã đọc ở b5; nhưng case chạy trong W-set cùng A-N1 với nhiều case khác — nếu NS-B / NS-A khác đang mở A-N1 ở phiên khác thì badge khác. Đã có Pre "NS-B không mở A-N1 trong bước 1–4" nhưng không nói NS-A (S-A) ở trạng thái nào | Thêm vào Pre: "mọi phiên khác (S-A, S-V, S-ADM…) không mở A-N1 trong bước 1–4"; nếu nhiều phiên cùng xem, badge tính theo từng người (G029:90 BR01) nên chỉ kiểm badge của phiên S-B |

## 6. Nit

| # | Vị trí | Nội dung |
| --- | --- | --- |
| N-1 | [134] `:207`, [136]/[137] `:211-212`, [138]/[139] `:214-215`, [141]/[142] `:219-220`, [143] `:222`, [144] `:224`, [146] `:227`, [147]/[148] `:228-229` | Case nhóm B ghi mã BR / AC **không kèm "(liên quan)"** (BR-05, AC-11, NR-01, AC-21, AC-20, AC-12, AC-22, AC-24). Skill §3.5: B ghi "(liên quan)" hoặc `N/A — QA bổ sung`. Không ảnh hưởng ma trận (chỉ đếm A) |
| N-2 | [NGTF_001] `:30` Note | `ZNG:48-53` đi kèm tiêu đề "Đối chiếu nguồn gửi và cách hiển thị" — tiêu đề ở `ZNG:46`, bảng 48-53. Sửa thành `ZNG:46-53` |
| N-3 | [NGTF_084] `:141` Data / Expected b3 | Gắn nhãn HIS-2 "đã đọc" trong khi TP §3.4 `:193` ghi "chưa ai mở hội thoại sau khi dựng" (HIS-2 do NS-A gửi, trạng thái đọc không rõ). Expected chỉ so với BL-0 nên không ảnh hưởng kết quả — bỏ nhãn "đã đọc" hoặc ghi "theo BL-0" |
| N-4 | Q-12 `:270` | Cite `G006:27` (hàng bảng "Thẻ (Tag)") cho "cơ chế / thời gian đồng bộ" không nói gì về cơ chế; dùng `G006:45` (đồng bộ thủ công "Đồng bộ ngay") + `G006:345` (OOS04 chưa có webhook realtime) như ở Q-17 |
| N-5 | [NGTF_152] `:235` b2, [NGTF_153] `:236` b3–b4 | Nhóm B security viết Expected khẳng định "nguyên văn từng ký tự, không in đậm" — gần với BR-09 "theo dữ liệu tin nhắn" nhưng nguồn không nói rõ. Giữ (tiền lệ [BLHT_161] đã duyệt) hoặc thêm "ĐO & GHI" cho tooltip / tên gợi nhớ lưu bị chuẩn hoá |
| N-6 | [NGTF_149] `:231` b5, b7 | Nhóm B khẳng định "[Đã thu hồi] NGTF_149 một" / "A-1 tự hiện lại" theo BR-13 / G024:140; hợp lý, chỉ nhắc: nếu kết quả khác thì ghi defect của G024 hay NGTF — chốt khi chạy |
| N-7 | [NGTF_150] `:232` | Ngắt / kết nối lại ZC có thể đồng bộ lại lịch sử → có thể làm lệch bộ H cho Round 2/3. Đã ghi hậu điều kiện "lệch S0 → báo trước khi chạy Round sau"; nên chạy ở Round cuối hoặc sau khi sao lưu ảnh S0 của cả 9 hội thoại H |
| N-8 | [NGTF_053] `:99` b6 | Expected "hiển thị tên nhân sự đã thu hồi 'Lê Hồng Nhung'" lấy từ `G003:187` (Staff thu hồi tin từ điện thoại); NS-B là Nhân viên (không phải Staff theo nghĩa Staff = chỉ thấy hội thoại gán) — nếu UI ghi khác thì chỉ lệch vế "theo logic hiện tại", không phải vế tiền tố |

## 7. Lệch TP thêm ngoài 12 mục planner đã biết (chỉ ghi, planner xử lý)

1. **TP §2 `:41`, §3.1 `:55`:** "≈ 35 case dùng app Zalo thật (P1 ≈ 14, P2 ≈ 13, P3 ≈ 5, P4 ≈ 3)" — thực tế 101/165 case có app Zalo trong Steps (đã tính cả tin khách gửi); cần cập nhật số + Entry S-SEND (SF-5).
2. **TP §3.2 `:140` (F-EMO):** TP nói "tin ảnh dạng file chỉ gửi được từ app Zalo"; [041] b5 ghi app Zalo tự chuyển `.png` thành tin ảnh → "dữ liệu chưa đạt" — TP nên nêu phương án thay (đổi tên tệp có emoji sang đuôi tài liệu, vd `.docx`).
3. **TP §3.2 (GN-*) / G032:141:** gợi nhớ tối đa 40 ký tự **và bị thu gọn khoảng trắng liên tiếp khi lưu** — TP chưa ghi; liên quan SF-3.
4. **TP §3.4 `:193`:** "chưa ai mở hội thoại sau khi dựng" mâu thuẫn nhẹ với HIS-2 do NS-A gửi (cần mở hội thoại để gửi) — N-3.
5. **TP §8.3 mục 2 + [NGTF_084]:** BL-0 (baseline dòng danh sách ZC trước deploy) đã nằm trong 12 mục; riêng **BL-0 phiên bản mobile** (MB-AND) chưa có ở TP — [084] b4 cần ảnh mobile.

## 8. Điểm cần Hồng quyết / báo Hồng (không phải lỗi)

- **XS-1 (hard gate) chỉ có case Chờ Q-01:** [007][008][009][024][029] đều Chờ; sign-off "XS-1…XS-8 đã chạy" chỉ chạy được phần quan sát + vế phủ định, kết luận Pass / Fail của "tên Zalo của tài khoản gửi" phải chờ BA trả Q-01 (14 case, ~11% tổng). Đề nghị gửi Q-01 ưu tiên trong đợt gửi BA.
- **Mobile (35 case có GA-01):** toàn bộ AC-24 / BR-16 / BR-21 chạy trên app Gopany. `G003:385` ghi Web only, `G003:650` OOS08 (TP §3.1): nếu app chưa có màn danh sách Zalo Chat thì ~28 case Blocked và AC-24 chưa thực thi — đã ghi ở Quy ước 8; cần xác nhận env mobile trước khi lên lịch.
- **GA-03 viết khẳng định** (intake từng ghi ĐO & GHI) — mặc định đang áp, đã nêu ở Quy ước 9; 18 case dựa GA-03.
- **HIS-9** (K5 gửi vào nhóm ZC trước deploy để phủ khẳng định vế rút gọn > 20 ký tự của BR-26): chưa chốt, không có case, không tính lỗi — nay BR-26 "Phủ một phần" chỉ còn [121] Chờ Q-01.
- **Baseline XTFL ([XTFL_045]–[049]) trước hay sau NGTF** + thứ tự triển khai NGTF / XTFL / DLGT: chưa chốt (TP §8.3).
- **Số đếm nghiêm 85.33 sát ngưỡng 85:** nếu Hồng muốn "không cho trượt" thì nên vá MF-1 + SF-1…SF-3 trước khi sign-off design.

## 9. Kết luận

Chất lượng bám nguồn tốt: 129/129 case nhóm A trace mã thật, 129 đoạn trích nguyên văn khớp dòng, Thống kê và ma trận khớp thực đếm, Expected tính lại từ seed khớp 100%, Chờ / GA ghi đúng quy ước (không GA chưa duyệt làm căn cứ), 0 payload, XS-1…8 đủ. Lỗi duy nhất đáng sửa trước khi chạy là MF-1 (6 case ghim vị trí cắt "…" ngoài chữ nguồn, dễ fail oan ở các case P1); SF-1…SF-3 là nhầm nhóm / Note sai / setup trái G032:141. Gate pass, nextAction `continue-to-qa-wiki-logger`; nên cho qa-test-case-writer vá MF-1 + SF-1…SF-4 (cục bộ, không đổi ID, không cần re-review đầy đủ — re-review rút gọn là đủ).

## Re-review loop 1 (18/12)

- Mode: design · shift-left · loopIteration 1 · re-review rút gọn · lane high-risk · reviewer: qa-reviewer · read-only (không sửa case / TP / intake / ID-MAP). Phạm vi: xác minh MF-1, SF-1…SF-6, N-1…N-8 của loop 0 đã xử lý đúng (dẫn ID mới); [NGTF_130], [NGTF_131] mới trace đúng chữ nguồn; dịch ID nhóm B +2 nhất quán ở file case / ID-MAP / intake mục Q bổ sung / TP; TP khớp file case (Quy ước 13 ↔ TP §3.6). File case 167 hàng (A 131 / B 36); `chk.py` → `rows 167 lientuc True dup [] cho 18 err []`.
- Kết quả: **gate pass, total 94.00 (đếm nghiêm 88.00)**; 0 critical / high; **0 must-fix**; **0 should-fix mới**; 3 nit mới. Các điểm HIS-9, baseline XTFL / thứ tự deploy, XS-1 chỉ Chờ Q-01, env mobile vs `G003:385` là điểm Hồng quyết (TP §5.5) — không tính là lỗi, không trừ điểm.

### 1. Trạng thái từng mục loop 0 (dẫn ID mới)

| Mục | Trạng thái | Xác minh trên disk |
| --- | --- | --- |
| MF-1 | Đã đóng | [NGTF_088] `:146` b3, [103] `:163` b3, [104] `:164` b4, [105] `:165` b3, [107] `:167` b3 + b5, [108] `:168` b2–b4: Expected chuyển sang dạng bất biến theo chiều rộng — "bắt đầu bằng <tên + `: ` (+ nhãn)>, kết thúc bằng `…`, phần nhìn thấy là phần đầu của chuỗi <tên + `: ` + nội dung ở Data>"; không còn chuỗi ghim điểm cắt (`…bắt đầu bằng … NGTF_088 Nội dung…`, `hop-tac-…` đã bỏ); chiều rộng sidebar + ký tự cuối nhìn thấy trước `…` chuyển vào Data "Ghi vào Actual". [089] `:147` vẫn là mẫu. Vế đúng chữ nguồn được giữ: tên 21 ký tự không bị cắt riêng ở mốc 20 (desktop) / 20 ký tự đầu + `…` + `: ` (mobile [107]), nhãn không tách dòng, chiều cao item = item tham chiếu |
| SF-1 | Đã đóng | [NGTF_136] `:210` (cũ [134]) giữ nhóm B; bước 3 đổi thành "ĐO & GHI … dự kiến theo GA-02"; Note "vế GA-02 ở bước 3 ghi ĐO & GHI, không là tiêu chí pass"; Trace `BR-01 (liên quan) · BR-05 (liên quan) · GA-02`; Q-04 (`:265`) và ma trận GA-02 (1) khớp |
| SF-2 | Đã đóng | [NGTF_036] `:76`: Note + Data (b) + Steps b4–b5 theo `G003:492` ("Icon sticker \| Gửi sticker" — đã đọc lại dòng 492); "env không có sticker → b4–b5 NA 'dữ liệu chưa đạt', Expected giữ"; câu "Gopany không có chức năng gửi sticker" đã bỏ; TP §3.2 + Entry (d) §5.1 khớp |
| SF-3 | Đã đóng | [NGTF_150] `:232` (cũ [148]) dựng lại theo `G032:141` BR07 (đã đọc lại: "trim … thu gọn khoảng trắng liên tiếp"): nhập "Chị␣␣Linh Kế Toán 0005" (22 ký tự) → tên lưu GN-21 (21) → mobile `Chị Linh Kế Toán 000…: `; dạng `…` (U+2026 hay ba chấm) giữ ĐO & GHI; tự đếm lại 22 / 21 / 20 đầu = "Chị Linh Kế Toán 000" — khớp. TP §3.2 thêm GN-21-KT, §7.3 mục 3 khớp; Q-05 (`:266`) ghi đúng |
| SF-4 | Đã đóng | AC-09 → [NGTF_130], AC-10 → [NGTF_131] (xem mục 2); bảng phân lớp AC-09 {Positive 4, Edge 1}, AC-10 {Positive 3, Edge 1} |
| SF-5 | Đã đóng | Quy ước 13 (`:397-414`) sắp W-set theo tài khoản app Zalo / thiết bị D1 / D2 / D3, giữ ràng buộc R-set, bộ H, [117], [152]; số 104 / 167 tự đếm lại bằng script trên Steps + Precondition = **104** (khớp); hợp các lô L-ZA 12 + 3 + 22 + 23 + 4 + 13 + 8 + 4 + 7 + cuối Round 8 = 104, **0 trùng, 0 lệch** so với tập case có app Zalo; 63 case không cần app Zalo = 47 W-set chỉ Gopany + 16 case R-set / bộ H (script: 16/16 đều không cần app Zalo). TP §2 (`:41`), §3.1 S-SEND, §3.6 bảng lô khớp từng lô, từng ID |
| SF-6 | Đã đóng | [NGTF_105] `:165` Precondition: "mọi phiên khác (S-A, S-V, S-ADM, S-MA…) cũng không mở A-N1 trong bước 1–4 (badge … theo từng người — `G029:90` BR01; case chỉ kiểm badge của phiên S-B)"; [107] `:167` ghi tương tự |
| N-1 | Đã đóng | 36/36 case nhóm B: mọi mã BR / AC trong Trace đều kèm "(liên quan)" (script); 36/36 có `Ưu tiên` + "Loại: QA bổ sung" |
| N-2 | Đã đóng | [NGTF_001] `:30` Note `ZNG:46-53` |
| N-3 | Đã đóng | [NGTF_084] `:141`: bỏ nhãn "đã đọc" gán sẵn; Expected "trạng thái đọc lấy theo BL-0, không suy từ người gửi" |
| N-4 | Đã đóng | Q-12 (`:273`): `G006:45` ("Đồng bộ ngay") + `G006:345` (OOS04) |
| N-5 | Đã đóng | [NGTF_154] `:238` Note căn cứ "theo dữ liệu tin nhắn" (BR-09) + tiền lệ `[BLHT_161]`, tooltip / app ở ĐO & GHI; [155] `:239` b3 đối chiếu chuỗi đã lưu (`G032:141`) |
| N-6, N-7, N-8 | Đã đóng | [NGTF_151] `:234` (cũ [149]) Note "chốt khi chạy defect thuộc G024 hay NGTF"; [152] `:235` (cũ [150]) Note "Chạy ở Round cuối … hoặc sao lưu S0 của 9 hội thoại bộ H"; [053] `:99` Note bước 6 `G003:187` (NS-B là Nhân viên) |
| K3 → "Anh Toàn Kho Vận" | Đã đóng | [016] `:51`, [017] `:52`, [018] `:53` + Quy ước 3 (`:387`) dùng GN-K3 16 ký tự (tự đếm: 16); [019], [020] giữ GN-19 / GN-21 (khác gợi nhớ nền K2); TP §3.2 (GN-K3, `:102`, `:117`, `:119`), §4 AC-07 khớp |

### 2. [NGTF_130], [NGTF_131] — trace đúng chữ nguồn

- **[NGTF_130]** `:194` (AC-09 Edge): Trace `AC-09 · BR-07 · BR-05 · BR-08` (mã có thật). Đối chiếu nguồn: `ZNG:102` AC-09[3] "Tiền tố là tên hiển thị của thành viên gửi tin trả lời… Không lấy tên người gửi của tin được trích dẫn làm tiền tố" (khớp); `ZNG:65` BR-07 (khớp); `ZNG:66` BR-08 "bao gồm nhãn `[Hình ảnh]`" (khớp); `ZNG:63` BR-05 (khớp). Expected b1 `Chị Linh Kế Toán: [Hình ảnh]` (K2 gợi nhớ nền + nhãn), b3 `Mạc Văn Toàn: ` + `NGTF_130 …` ("chứa", không khẳng định phần trích dẫn — để Q-10 / [NGTF_142]). Không out-of-spec, không no-such-ac.
- **[NGTF_131]** `:195` (AC-10 Edge): Trace `AC-10 · BR-07 · BR-09 · AC-12 · GA-04` (GA-04 đã duyệt; Expected / Note nhắc GA-04 và Trace có GA-04). `ZNG:103` AC-10[1] "Tiền tố là tên nhân sự A… Không lấy tên người gửi ban đầu…" (khớp); `ZNG:67` BR-09 "Thay nhãn `[Tệp]` bằng icon đính kèm và tên file…" (khớp); `ZNG:105` AC-12 (khớp). Spec cũ: `G003:619` "Hover tin nhắn text / ảnh / **file** / video → option 'Chuyển tiếp'" (có thật), `G003:212` "Gửi nội dung tin nhắn gốc đến từng người / nhóm đã chọn" và toast `G003:213` "Đã chuyển tiếp" (có thật). Expected b1 `Mạc Văn Toàn: {icon} bao-cao-doanh-so-thang-12.pdf` (BR-05 + BR-09; K3 là thành viên, không phụ thuộc Q-01), b3 `Trần Minh Quân: {icon} …`, "không có `[Tệp]`". Không out-of-spec.
- Ghi nhận ở: Thống kê (A 131, Edge 38, "case mới sau review loop 0: 2"), ma trận BR-05 / BR-07 / BR-08 / BR-09 / AC-09 / AC-10 / AC-12 (script dựng lại từ cột Trace nhóm A: **57/57 dòng khớp, 0 lệch**), Quy ước 15, Ghi chú gộp, TP §4 / §4.1 / §7.1, ID-MAP "Mới sau review loop 0".
- Quét lại toàn bộ trích dẫn `ZNG:<dòng> "…"` của 167 Note bằng script: 142 đoạn, **0 trích sai dòng**; 5 "không tìm thấy" đều là chuỗi trong ngoặc kép không phải trích nguồn (tên mục lọc "Nhóm", "Mobile", nút "Chuyển tiếp", đoạn tự trích Note của [117]) — lành tính.

### 3. Nhất quán sau dịch ID (+2 nhóm B)

| Nơi | Kết quả |
| --- | --- |
| File case | 167 hàng liên tục [001]–[167]; A 001–131 trước, B 132–167 sau (dòng `:30-195` / `:204-254`); Round 1/2/3 = 167 (`:21-23`); mã đầu nội dung tin test khớp ID của chính case (script: **0 lệch**, kể cả B đã dịch); mọi tham chiếu `[NGTF_1xx]` trong Precondition / Steps / Expected / Note trỏ đúng case ([026] / [027] / [130] → [142] Q-10; [062] → [145] Q-14 …); Thống kê khớp thực đếm: A Positive 81 / Negative 8 / Edge 38 / UI 3 / Security 1; B Edge 26 / UI 5 / Security 2 / Performance 2 / Negative 1; Chờ 18 = Q-01 ×14, Q-02 ×2, Q-03 ×2 (đúng danh sách ID); danh sách GA-01 (35) / GA-02 (1) / GA-03 (18) / GA-04 (14) / GA-05 (2) / GA-06 (53) / GA-07 (6) khớp Trace bằng script; bảng Q (`:260-282`) trỏ đúng B mới: Q-04 [136], Q-06 [132]–[134], Q-08 [138] [139], Q-09 [140] [141], Q-10 [142], Q-11 [148], Q-14 [145], Q-16 [137], Q-17 [021], Q-18 [146] [147], Q-19 [049], Q-20 [148], Q-21 [152] [153], Q-05 [149] [150] + [158]; XS-1…8 (`:300-309`) khớp TP §5.2 |
| ID-MAP | Có mục "Mới sau review loop 0" (2 dòng A mới) + "Bảng dịch ID nhóm B (+2)" 36 dòng, mỗi dòng ID lúc gộp → ID mới + part + purpose; đối chiếu tiêu đề case trong file case với bảng: khớp (vd [132] đổi họ tên NS-R, [136] tài khoản B, [148] rời nhóm im lặng, [152] ZC ngắt kết nối, [166] 20 tin dồn dập). Đầu file ghi rõ các bảng "Bảng ID", "Q tạm → Q chính thức", "Trùng / chồng lấn" giữ **ID lúc gộp** — nhất quán theo chú thích (xem N-9) |
| Intake mục Q bổ sung (`:213-224`) | Đoạn dẫn ghi 167 case, A [001]–[131], B [132]–[167]; Q-17 [021]; Q-18 [146] [147]; Q-19 [049]; Q-20 [148]; Q-21 [152] [153]; Chờ 18 liệt kê đúng ID. §1–§10 intake không sửa (`git diff` chỉ +14 dòng) |
| TP §2 | 104 / 167, 63 không cần app Zalo (47 + 16); a11y `[161]`–`[165]`, perf `[166]`, `[167]`, charter `[156]`–`[160]`, security `[115]`, `[154]`, `[155]`, `[025]` — đúng tiêu đề |
| TP §3.6 | Bước 2 (R-set [111]–[115] [118]; [022]–[025] [093] [136]; bộ H), bước 5 (cuối Round [117] [152] [156]–[160] [166]) và **bảng lô D1 / D2 / D3 khớp từng ID với Quy ước 13.5** (10 hàng, tổng 104); ghi chú [024] / [156] / [166] ≥ 2 thiết bị |
| TP §4 / §4.1 | AC-09 + [130], AC-10 + [131], AC-12 + [131]; mọi dòng "Khẳng định / Chờ" khớp ma trận file case; 55 / 57 |
| TP §5.2 / §5.4 / §5.5 | XS-1…8, 18 Chờ đủ ID, charter EX-1…5 = [156]–[160]; §5.5 tách "ĐÃ CHỐT" (brief §7) khỏi "CẦN Hồng quyết (CHƯA CHỐT)" — HIS-9, baseline XTFL + thứ tự triển khai, XS-1 chỉ Chờ Q-01, env mobile — không bản nào ghi như quyết định |
| TP §7 / §7.1 / §7.3 | Bảng thực tế P1 [001]–[033] + B [132]–[137]; P2 [034]–[075] + [138]–[147]; P3 [076]–[110] + [148]–[150]; P4 [111]–[129] + [151]–[167]; mới sau review [130] [131]; Chờ theo part 7 / 5 / 5 / 1 khớp; §7.3 năm lệch review §7 đã đồng bộ |
| Lệch còn lại | Không có lệch TP ↔ file case về ID, số lượng, lô |

### 4. Score (theo `wiki/SCORING.md`)

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 131/131 case A trace mã gốc thật (NR-01, CR-01, BR-00…BR-28, AC-01…AC-26); 0 no-such-ac, 0 out-of-spec; MF-1 đã đóng (không còn Expected ghim điểm cắt "…" ngoài chữ BR-15/17); [130] [131] bám ZNG:102/103 + BR-05/07/08/09; GA chỉ GA-01…07 đã duyệt, 0 case nhắc GA mà Trace thiếu (chk.py)
    attribution: 5      # ② 142 đoạn trích ZNG khớp đúng dòng (0 sai); G003:212, :213, :492, :619, G032:141 đọc lại khớp chữ; Thống kê + ma trận 57 dòng khớp thực đếm; mọi finding dưới đây gắn dòng file
    contradiction: 5    # ⑤ 0 Expected trái nguồn; TP ↔ file case khớp (Quy ước 13 ↔ §3.6, 104 / 167, 18 Chờ, XS-1…8); vế mơ hồ vẫn Chờ Q / ĐO & GHI
    subtotal: 15
  quality:
    acCoverage: 5       # headline (loại AC-03, AC-04 chỉ Chờ Q-01: [007] [008] [009]): 24/24 AC, 55/55 mã có >= 1 case A không Chờ. Đếm nghiêm: 55/57 = 96.5% → 4
    caseCompleteness: 4 # AC-09 / AC-10 đã có Edge; AC-02 và AC-22 vẫn chỉ Positive (loop 0 giữ nguyên, [148] đã phủ nhánh im lặng của AC-22); không độn
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 94.00          # headline: 40*(15/15) + 60*(4.5/5) = 40.00 + 54.00
  totalStrict: 88.00    # đếm nghiêm acCoverage = 4: 40.00 + 60*(4.0/5) = 40.00 + 48.00
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # 0 critical/high, 0 must-fix, ⑤ = 5, không finding thiếu evidence, total >= 85 ở cả hai cách tính (headline 94.00, nghiêm 88.00)
```

Hai số (headline 94.00 / nghiêm 88.00) cùng phía ngưỡng 85; đếm nghiêm không còn sát ngưỡng như loop 0 (85.33 → 88.00). `qa-wiki-logger` giữ cột "AC phủ %" ở `QA_COVERAGE_MATRIX.md` theo số nghiêm: **96.5% (55/57; AC 92.3% 24/26)**. AC được loại khỏi mẫu số khi chấm headline: AC-03 (Q-01, case Chờ [NGTF_007], [NGTF_008]), AC-04 (Q-01, case Chờ [NGTF_009]); đều đủ bước + dữ liệu.

### 5. Phát hiện mới

| # | Mức | Vị trí | Vấn đề | Đề xuất |
| --- | --- | --- | --- | --- |
| N-9 | nit | ID-MAP `wiki/qa/test-cases/_parts-NR-NGUOI-GUI-TEN-FILE/ID-MAP.md` mục "Q tạm → Q chính thức" (`:179-189`) và "Trùng / chồng lấn" (`:191-206`) | Cột "Case (ID mới)" / "Cặp (ID mới)" vẫn ghi **ID lúc gộp** của nhóm B (Q-18 `[NGTF_144]`, `[NGTF_145]` nay là [146], [147]; Q-20 [146] nay [148]; Q-21 [150], [151] nay [152], [153]; cặp [140] ↔ [026] nay [142]; [144] [145] ↔ [152] [153] nay [146] [147] ↔ [154] [155]). Đầu file đã chú thích "giữ ID lúc gộp" nên không sai, nhưng nhãn "ID mới" dễ gây hiểu nhầm khi tra cứu | Đổi tiêu đề cột thành "ID lúc gộp (xem bảng dịch +2 cuối file)" hoặc thêm cột ID hiện hành; không đổi nội dung case |
| N-10 | nit | [NGTF_104] `:164` b4; [105] `:165` b3; [107] `:167` b5 | Expected sau MF-1 vẫn khẳng định phần đầu nhìn thấy dài: [104] "`Nguyễn Thị Kim Phương: [Đã thu hồi] `" (37 ký tự) ở W-NARROW 1366×768; [105] "`Nguyễn Hoàng Thiên Phúc Lâm: `" (29) cạnh thời gian + badge; [107] b5 "`Nguyễn Hoàng Thiên P…: [Đã thu hồi] `" (36) trên mobile. Đúng dạng loop 0 đề xuất, nhưng nếu sidebar / màn hẹp hơn ~37 ký tự thì `…` xuất hiện trước khi hết nhãn → Fail oan vế "bắt đầu bằng" (tài liệu chỉ nói tên dài "có thể bị cắt bởi giới hạn của cả dòng", `ZNG:73`) | Thêm vào Data / Note một dòng: nếu `…` xuất hiện trước khi hết nhãn / tên thì ghi chiều rộng + ký tự cuối vào Actual và đánh giá vế "một dòng, không xuống hàng, không tăng chiều cao" (vế chắc chắn theo `ZNG:86`, `:118`), không Fail vế "bắt đầu bằng" |
| N-11 | nit | [NGTF_041] `:82` Data (d) / Note; [159] `:244`; TP §3.2 (`:154`) | TP đã nêu F-EMO-D `Ảnh sản phẩm 🌸 mới.docx` là "phương án thay (khuyến nghị)" (review loop 0 §7 mục 2) nhưng file case chưa nhắc F-EMO-D (grep 0): [041] bước 5 vẫn dùng F-EMO `.png` và Note "app Zalo tự chuyển tệp png thành tin ảnh → dữ liệu chưa đạt" — tức bước 5 gần như chắc chắn NA, tester đọc file case không biết có phương án thay | Thêm 1 dòng Note ở [041] và [159]: "nếu F-EMO `.png` thành `[Hình ảnh]` → thử F-EMO-D (.docx), ghi Actual" (không đổi Expected); hoặc ghi rõ ở TP rằng chưa áp vào case |

Không có must-fix, không có should-fix mới. Lưu ý (không phải finding): [NGTF_131] b4 "Tin chuyển tiếp là tin tệp …" suy từ `G003:212` ("nội dung tin nhắn gốc") — chấp nhận được (đã dẫn dòng nguồn); [NGTF_150] b1, b3 khẳng định theo `G032:141` ở nhóm B — đúng cách loop 0 SF-3 đề xuất, có nguồn và GA-03 ở Trace.

### 6. Điểm cần Hồng quyết (chưa chốt — không phải quyết định, không trừ điểm; đã nằm ở TP §5.5)

1. **XS-1 (hard gate) chỉ có case Chờ Q-01** ([007], [008], [009], [024], [029]) — gửi Q-01 ưu tiên? Sign-off "XS-1…XS-8 đã chạy" chỉ chạy được phần quan sát + vế phủ định cho tới khi BA trả Q-01 (14 case ≈ 8% tổng).
2. **Env mobile:** ~35 case GA-01 (AC-24 / BR-16 / BR-21) trên app Gopany vs `G003:385` "Web only" / `G003:650` OOS08 — xác nhận app có màn danh sách hội thoại Zalo Chat trước khi lên lịch; không có → ≈ 28 case Blocked (môi trường).
3. **HIS-9** (K5 gửi vào nhóm ZC trước deploy, phủ vế rút gọn > 20 ký tự của BR-26): thêm hay không; hiện BR-26 "Phủ một phần" chỉ còn [NGTF_121] Chờ Q-01.
4. **Baseline XTFL (`[XTFL_045]`–`[XTFL_049]`) quay trước hay sau NGTF** + thứ tự triển khai NGTF / XTFL / DLGT.

### 7. Kết luận loop 1

MF-1, SF-1…SF-6, N-1…N-8 và đổi gợi nhớ K3 đã đóng đúng trên disk; [NGTF_130], [NGTF_131] bám chữ nguồn (`ZNG:102`, `:103`, `:65`, `:66`, `:67`, `:105`; `G003:212`, `:213`, `:619`), không bịa; dịch ID +2 nhất quán ở file case, ID-MAP, intake mục Q bổ sung và TP (§2, §3.6, §4 / §4.1, §5.2, §7); TP khớp file case (Quy ước 13 ↔ §3.6 từng lô D1 / D2 / D3, 104 / 167, 18 Chờ). 0 must-fix → gate pass 94.00 (nghiêm 88.00); không cần loop-back, `nextAction` = `continue-to-qa-wiki-logger`. 3 nit (N-9, N-10, N-11) sửa cơ học (writer / planner), không chặn.
