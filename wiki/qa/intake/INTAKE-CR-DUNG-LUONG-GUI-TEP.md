# INTAKE — CR-DUNG-LUONG-GUI-TEP (Z13) — Tăng giới hạn dung lượng tại popup Gửi tập tin

> Phase 1 (qa-intake-classifier), run /qa-orchestrator 17/12/2026. Brief: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`.
> Nguồn duy nhất: `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tăng giới hạn dung lượng tại popup Gửi tập tin.md` (tiền tố trích `ZDL:`, 80 dòng; Outline updatedAt 2026-12-16; Status Approved; ngày CR 14/12/2026).
> Mã case: `DLGT` (`[DLGT_001]`…). Không có FEAT spine → featureId = `CR-DUNG-LUONG-GUI-TEP`.

## 1. Kết quả phân loại

```yaml
status: ok
featureId: "CR-DUNG-LUONG-GUI-TEP"
lane: normal
flags: [regression-scope, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ AC (trọng tâm biên 25 MB / 30 MB)"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-defect, qa-exit-criteria]
```

### B1. AC-source — đạt
Tài liệu có sẵn mã: 1 CR-01, 3 BR (BR-01…BR-03), 4 AC (AC-02/03/04 mỗi AC có 3 kịch bản con `[1][2][3]`; AC-01 một kịch bản), 1 User Flow UF-01 (3 bước chính + 3 dòng phụ 2a/2b/2c). AC dạng Given/When/Then đo được → không `no-ac-source`.
Lưu ý hình thức (không chặn): ô `ID` của bảng Change Request để trống (`ZDL:5`), Change Log trống (`ZDL:78-80`) → chưa có version; coi bản 17/12 là bản hiệu lực duy nhất.

### B2–B3. Flag / hard gate

| Flag | Chạm? | Lý do |
|---|---|---|
| data-integrity | không | Không tính tiền/tồn/số dư/migration. Dữ liệu tệp gửi đi không bị biến đổi, chỉ nới ngưỡng. |
| security-test | không | `ZDL:30` giữ nguyên quyền gửi; không đổi auth/permission/tenant-scope. Chỉ cần 1 case hồi quy "không có quyền gửi vẫn không gửi được". |
| regression-scope | **có** | Đụng luồng gửi tập tin đã ship (quyền gửi, định dạng, thêm/gỡ, nút Gửi, kết quả gửi — `ZDL:30`); logic cũ 5 MB / 25 MB bị đổi nên phải hồi quy phần "giữ nguyên". |
| cross-service-e2e | không (ghi nhận) | Luồng đi FE → hub-chat-zalo → Zalo nhưng CR chỉ đổi ngưỡng kiểm ở popup; không đổi contract. Không bật flag; gửi thật 25/30 MB đưa vào e2e nhẹ (xem GA-03 / Q-05). |
| multi-tenant-isolation | không | Không đụng cô lập tenant. |
| flaky-risk | **có** | Gửi/tải lên tệp 25–30 MB phụ thuộc thời gian upload/mạng; thao tác kéo thả và chọn nhiều tệp liên tiếp dễ lệch thời điểm kiểm tra. |
| no-ac-source | không | Xem B1. |

Số flag (ngoài no-ac-source) = 2, hard gate = 0 → **lane normal** (không cần dừng xin xác nhận high-risk).
Cờ contradiction: không có (CR tự nhận Medium, nội dung thực khớp). Điểm cần lưu ý ngược lại: tài liệu nền G003 chưa cập nhật (xem §6).

### B4–B6. Test depth / test types / skills
- Depth = **normal**: Happy / Edge / Error đủ mọi AC; trọng tâm là biên dung lượng (đúng 25 MB, đúng 30 MB, ±1 byte) × 2 kênh (chọn từ thiết bị, kéo thả).
- `acceptance` (luôn) · `system` (stateful: thêm → thêm tiếp → gỡ → gửi → lượt mới) · `e2e` (popup → hội thoại hiển thị tệp, FE↔BE) · `regression` (flag regression-scope) · `exploratory` + `perf-smoke` (flaky-risk: upload lớn, mạng chậm).
- Không recommend `a11y` (CR chỉ đổi chữ mô tả + ngưỡng, không đổi tương tác/cấu trúc UI) — nếu Hồng muốn thêm, 1 case đọc mô tả bằng screen reader là đủ. Không làm lại white-box (unit/integration của dev).
- Skills: `qa-test-design` (boundary / equivalence / state-transition), `qa-test-types`, `qa-test-data` (tệp đúng byte), `qa-defect`, `qa-exit-criteria`. Không cần `qa-e2e-playwright`/`qa-api-test` (automation chưa cấu hình, Phase 4/5 bỏ qua).

## 2. Phạm vi

**In scope** (`ZDL:27-30`): giới hạn dung lượng tại popup Gửi tập tin cho **cả** chọn từ thiết bị và kéo thả; cập nhật mô tả vùng kéo thả và số MB trong inline message. Giữ nguyên: quyền gửi, định dạng được phép, thêm/gỡ tệp, trạng thái nút Gửi, cách xử lý chọn lẫn tệp hợp lệ + tệp lỗi, thứ tự báo lỗi, xử lý kết quả gửi, vị trí inline message (ngay dưới vùng kéo thả, tại thời điểm chọn).
**Out of scope** (`ZDL:34-35`, không viết case): bổ sung định dạng mới; áp giới hạn mới cho gửi ảnh, dán ảnh, gửi video, đính kèm tệp tin nhắn mẫu.

## 3. Bảng ánh xạ mã ↔ dòng nguồn (tài liệu đã đánh mã sẵn — dùng đúng mã gốc)

| Mã | Nội dung rút gọn | Dòng nguồn |
|---|---|---|
| CR-01 | Nới 5 MB/tệp → 25 MB/tệp; 25 MB/lần → 30 MB/lần; đổi mô tả vùng kéo thả (chuỗi cũ → chuỗi mới) | `ZDL:41` |
| UF-01 bước 1 | Mở popup: hiển thị vùng chọn/kéo thả + mô tả định dạng + hai giới hạn | `ZDL:51` |
| UF-01 bước 2 [1]–[4] | Kiểm tra từng tệp + tổng ngay khi thêm; 4 nhánh: hợp lệ / chỉ vượt tệp / chỉ vượt tổng / vượt cả hai | `ZDL:52` |
| UF-01 bước 3 | Bấm Gửi: thành công → tệp hiện trong hội thoại; thất bại → thông báo theo luồng hiện tại | `ZDL:53` |
| UF-01 2a / 2b / 2c | Thêm tệp khi đã có tệp chờ (cộng dồn) / gỡ tệp / Hủy | `ZDL:55`, `ZDL:56`, `ZDL:57` |
| BR-01 | Kiểm tra đồng thời mỗi tệp ≤ 25 MB và tổng ≤ 30 MB; đúng 25 MB / đúng 30 MB vẫn hợp lệ | `ZDL:63` |
| BR-02 | Tổng = tệp vừa chọn + tệp đang chờ; tệp đã gỡ không tính; lượt gửi mới tính riêng | `ZDL:64` (Note `ZDL:15`) |
| BR-03 [1][2][3] | Inline message: vượt tệp (nguyên văn `Tệp: "{Tên tệp}" vượt quá kích thước tối đa là 25 MB`); vượt tổng (mẫu hiện tại, 30 MB); vượt cả hai (thứ tự hiện tại); chọn lẫn hợp lệ + lỗi → logic hiện tại | `ZDL:65` |
| AC-01 | Mô tả vùng kéo thả: sau danh sách định dạng hiện "Tối đa 25 MB mỗi tệp. Tổng dung lượng tối đa 30 MB mỗi lần tải lên." | `ZDL:71` |
| AC-02 [1][2][3] | Một tệp: <25 MB vào danh sách; =25 MB vào danh sách; >25 MB báo inline, không vào danh sách (nếu đồng thời vượt tổng → thứ tự báo lỗi hiện tại) | `ZDL:72` |
| AC-03 [1][2][3] | Nhiều tệp (mỗi tệp ≤25 MB): tổng <30 vào; =30 vào; >30 báo inline vượt tổng | `ZDL:73` |
| AC-04 [1][2][3] | Cộng dồn với tệp đang chờ → vượt 30 báo; gỡ rồi thêm tệp cùng dung lượng rồi Gửi → hội thoại đúng các tệp; lượt mới 25 MB tính riêng, gửi thành công | `ZDL:74` |

Tổng: 3 BR · 4 AC (10 kịch bản con) · 1 CR-01 · 1 UF-01 (7 bước/dòng). Quy tắc có trong BR/CR-01 mà AC không nêu riêng (mô tả cũ phải biến mất, nguyên văn message vượt tệp, thứ tự báo lỗi, tệp đã gỡ không tính, Hủy không gửi) → **nhóm A**, Trace ghi BR/UF tương ứng.

## 4. Câu hỏi cho BA (Q-01…)

Phân loại: **Chặn** = ảnh hưởng Expected của một cụm case (chờ BA, case ghi `Chờ Q-nn`, "KHÔNG tính phủ"); **Không chặn** = đã có giả định GA, case viết được. Không câu hỏi nào chặn toàn cục.

| Q | Câu hỏi | Nguồn gây mơ hồ | Loại | Xử lý tạm |
|---|---|---|---|---|
| Q-01 | Nguyên văn inline message báo **vượt tổng dung lượng** là gì ("theo mẫu hiện tại, với giới hạn 30 MB")? Message vượt từng tệp có nguyên văn (`Tệp: "{Tên tệp}" vượt quá kích thước tối đa là 25 MB`), message vượt tổng thì không. | `ZDL:65` (BR-03[2]), `ZDL:52`[3] | Không chặn | GA-02 |
| Q-02 | Khi vượt **đồng thời** hai giới hạn (một tệp >25 MB và tổng >30 MB), "thứ tự báo lỗi hiện tại" là gì — hiện message tệp hay message tổng, hay cả hai? Khi nhiều tệp cùng vượt 25 MB: một message cho mỗi tệp hay gộp? Khi một tệp vừa sai định dạng vừa quá dung lượng thì báo lỗi nào trước? | `ZDL:52`[4], `ZDL:65`[3], `ZDL:72`[3] | **Chặn** (cụm ~4 case) | Chờ Q-02 |
| Q-03 | Khi lần chọn có tệp hợp lệ lẫn tệp lỗi, hoặc cả lô làm tổng vượt 30 MB: tệp nào được thêm vào danh sách chờ — không tệp nào (chặn cả lô), chỉ tệp làm vượt, hay các tệp đầu đến khi chạm ngưỡng? Với lỗi vượt **tổng**, tài liệu chỉ nói báo inline mà không nói danh sách có thêm tệp mới hay không (khác vượt tệp: "không được thêm"). | `ZDL:30`, `ZDL:65` ("logic hiện tại"), `ZDL:73`[3], `ZDL:74`[1] | **Chặn** (cụm ~4–5 case) | Chờ Q-03 cho phần "tệp nào vào danh sách"; phần "tệp đang chờ trước đó giữ nguyên" dùng GA-04 |
| Q-04 | 1 MB tính theo 1.048.576 byte (MiB) hay 1.000.000 byte? Quyết định tệp "đúng 25 MB / đúng 30 MB" có hợp lệ không và cách tạo tệp biên. | `ZDL:63`, `ZDL:72`[2], `ZDL:73`[2] | Không chặn (giả định, nhưng ảnh hưởng ~8 case biên) | GA-01 |
| Q-05 | Backend / hub-chat-zalo / Zalo đã nâng ngưỡng đồng bộ chưa, để gửi thật tệp 25 MB và lượt 30 MB **thành công** (AC-04[2][3])? Có giới hạn/timeout upload nào chặn trước khi tới 30 MB không? | `ZDL:53`, `ZDL:74`[2][3] | Không chặn | GA-03 |

## 5. Giả định đề xuất (GA-01…)

| GA | Giả định | Dùng cho | Liên quan |
|---|---|---|---|
| GA-01 | 1 MB = 1.048.576 byte. Tệp biên tạo theo byte: 25 MB = 26.214.400 B; 30 MB = 31.457.280 B; biên trên = +1 B, biên dưới = −1 B. Nếu thực tế khác, ghi quan sát vào Note, không tự sửa Expected. | AC-02[1][2][3], AC-03[1][2][3], AC-04 | Q-04 |
| GA-02 | Với message vượt tổng, Expected chỉ khẳng định: hiển thị inline ngay dưới vùng kéo thả, nêu số "30 MB", không chứa số cũ "25 MB" làm tổng; không khẳng định phần chữ còn lại. | AC-03[3], AC-04[1], BR-03[2] | Q-01 |
| GA-03 | Backend/Zalo đã nâng ngưỡng đồng bộ: tệp 25 MB và lượt tổng 30 MB gửi thành công và hiện đúng trong hội thoại; môi trường test có tài khoản Zalo liên kết gửi được. Nếu gửi thật bị lỗi → ghi defect riêng, không đổi Expected. | UF-01 bước 3, AC-04[2][3] | Q-05 |
| GA-04 | Khi lần chọn mới bị từ chối vì vượt tổng, các tệp đã có sẵn trong danh sách chờ **không bị xoá** và vẫn gửi được. | AC-04[1], BR-02 | Q-03 |
| GA-05 | Phạm vi test = popup Gửi tập tin trên web Gopany (Chrome desktop, mở bằng toolbar hội thoại Zalo Chat); không test mobile/app. Chuỗi mô tả kiểm cả 2 trạng thái popup (trống / đã có tệp). | AC-01 | — |

## 6. Ảnh hưởng chéo (rà theo brief §3)

Đã grep `tailieu/` + `wiki/qa/test-cases/` (trừ danh sách cấm §5; không mở `NR-SUPPORT-01-S2.md`).

| # | Phát hiện | Vị trí (file:dòng) | Tác động lên feature này |
|---|---|---|---|
| X-1 | **Tài liệu nền G003 chưa cập nhật** — vẫn ghi "file ≤5MB, mọi định dạng" và E04 ">5MB/file"; UC-02c gửi file dùng icon "Gửi tệp tin". CR này lật giới hạn **tệp tài liệu** sang 25 MB/30 MB nhưng không có version G003 nhắc tới. | `tailieu/G003 - Chat.md:98-104`, `:268-269`, `:300-301`, `:574-575`, `:715` | Không viết Expected theo G003 cho tệp tài liệu; theo CR. Phần ảnh/video giữ 5 MB (CR out of scope `ZDL:35`). Nên nhờ BA xác nhận G003 sẽ cập nhật (đưa vào ghi chú báo Hồng, không phải Q riêng). |
| X-2 | **Case hiện có bị lật**: `TC-CR004-74` "Hồi quy: đính kèm file > 5MB → báo lỗi trước khi upload" (file 5MB+1). Với tệp tài liệu qua popup Gửi tập tin, 5MB+1 giờ **hợp lệ**; chỉ ảnh/video còn 5 MB. | `wiki/qa/test-cases/CR-004.md:173` | Case CR-004 cần Hồng/ người giữ file đánh dấu lại (loại bỏ nhánh "file"), không sửa trong run này. Case DLGT mới có "tệp 5MB+1 gửi được" làm đối chứng. |
| X-3 | Case CR-CUM-ANH về ngưỡng **ảnh** (CUMA_64 ảnh >5 MB, CUMA_65 tổng ảnh >25 MB) ở popup Gửi Media — **không bị ảnh hưởng** (popup khác, out of scope `ZDL:35`). GA-03 của CR-CUM-ANH nhắc G003 BR05 "5 ảnh × 5MB" cũng là ảnh. | `wiki/qa/test-cases/CR-CUM-ANH.md:43`, `:115-116`, `:701-702` | Chỉ cần tránh nhầm popup: DLGT test **Gửi tập tin**, không phải **Gửi Media**. Không viết case "ảnh vẫn 5 MB" (out of scope). |
| X-4 | CR dán ảnh v1.0.1 đã bỏ giới hạn tổng ảnh 25 MB, thay bằng tối đa 25 ảnh; G003 BR05/E05 còn nguyên văn "tổng ≤25MB". Cùng con số 25 nhưng khác đơn vị (ảnh vs MB) → dễ nhầm với "25 MB/tệp" của CR này. | `tailieu/[CR] [Zalo Chat] Điều chỉnh hành vi dán ảnh trực tiếp tại khu vực soạn tin.md:240`, `:260`; `wiki/qa/features/CR-DAN-ANH-SOAN-TIN/01-requirement-analysis.md:59`, `:128` | Chỉ lưu ý khi viết data; dán ảnh out of scope. Không phụ thuộc chéo cần Q. |
| X-5 | Tin nhắn mẫu giữ 5 MB/tệp (G005 BR22, E13) — khớp `ZDL:35` (out of scope). | `tailieu/G005 - Tin nhắn mẫu.md:272`, `:224` | Không ảnh hưởng, ghi để loại trừ. |
| X-6 | Z11 xem trước file: ngưỡng xem trước Word/PDF ≤10 MB, Excel ≤5 MB (`ZXT:202`). Nay gửi được tệp 25 MB từ popup → tệp >10 MB (hoặc >5 MB Excel) trong hội thoại sẽ rơi vào nhánh "click thẻ tải về". | `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại.md:161`, `:202` | Phụ thuộc chéo dữ liệu: tệp lớn gửi bằng DLGT là fixture cho XTFL. DLGT chỉ kiểm tệp **hiện trong hội thoại**, không kiểm xem trước. |
| X-7 | Không có test case hiện hữu cho popup Gửi tập tin / thông báo "vượt quá kích thước tối đa" ngoài X-2 (đã grep `Gửi tập tin`, `tệp tài liệu`, `5MB`, `25 MB` trên `wiki/qa/test-cases/`). `Z-02.md` chỉ khớp "kéo thả" khác ngữ cảnh. Không có file intake/TP/test cho feature này từ trước. | `wiki/qa/test-cases/` | Case DLGT là mới hoàn toàn. |

## 7. Ước lượng case / chia part

Nhóm dự kiến (ước, chưa lập plan):

| Nhóm | BR/AC | Ước số case |
|---|---|---|
| Mô tả vùng kéo thả (chuỗi mới; chuỗi cũ biến mất; trạng thái trống/đã có tệp) | CR-01, AC-01, UF-01 b1 | 3 |
| Một tệp: biên 25 MB (−1 B / đúng / +1 B) × chọn thiết bị / kéo thả; tệp 5 MB+1 vào được | BR-01, AC-02 | 8 |
| Tổng: <30 / đúng 30 / >30 (biên ±1 B) × 2 kênh; nhiều tệp một lần | BR-01, AC-03 | 8 |
| Inline message: nguyên văn vượt tệp (tên tệp), vị trí dưới vùng kéo thả, vượt tổng 30 MB, vượt đồng thời (Chờ Q-02), nhiều tệp lỗi | BR-03, AC-02[3], AC-03[3] | 7 |
| Chọn lẫn hợp lệ + lỗi (Chờ Q-03) | BR-03[3], UF-01 b2 | 3 |
| Cộng dồn / gỡ / lượt gửi mới / Hủy | BR-02, AC-04, UF-01 2a/2b/2c | 9 |
| Gửi thật: 1 tệp 25 MB, lượt 30 MB nhiều tệp, hiện đúng trong hội thoại | UF-01 b3, AC-04[2][3] | 4 |
| Hồi quy "giữ nguyên": định dạng ngoài danh sách vẫn bị chặn, không quyền gửi, nút Gửi bật/tắt, gửi thất bại | `ZDL:30` | 5 |
| Exploratory / perf-smoke (upload 30 MB mạng chậm, kéo thả liên tiếp, đóng popup giữa chừng) | flaky-risk | 3 |
| **Tổng ước** | | **~50 (khoảng 44–58)** |

**Thực tế (đồng bộ 17/12): 45 case = A 39 (`[DLGT_001]`–`[DLGT_039]`) + B 6 (`[DLGT_040]`–`[DLGT_045]`); `Chờ Q-nn` = 6, đều nhóm A ([DLGT_021]–[DLGT_023] Q-02, [DLGT_024]–[DLGT_026] Q-03); không phát sinh Q mới.**

Chia part: **1 part là đủ** (≈50 ≤ trần ~55). Nếu planner thêm biên hoặc dữ liệu nhiều hơn dự kiến vượt 55, chia 2: P1 = AC-01/02/03 + message (BR-01, BR-03), P2 = AC-04 + gửi thật + hồi quy + exploratory (BR-02, UF-01).

Dữ liệu test cần chuẩn bị (cho planner): tệp đúng byte theo GA-01 (24,99 / 25 / 25+1B MB; tổng 29,99 / 30 / 30+1B MB), tệp 5 MB+1 B (đối chứng cũ), tệp đúng định dạng cho phép (.PDF .DOC(X) .XLS(X) .PPT(X) .TXT .ZIP .RAR) và 1–2 tệp sai định dạng, hội thoại có quyền gửi và hội thoại không có quyền gửi, mạng giả lập chậm cho perf-smoke.

## 8. Điểm báo Hồng

1. Lane **normal**, không hard gate, không cần dừng xác nhận.
2. Q-02, Q-03 là hai câu "chặn cục bộ" (≈7–9 case ghi `Chờ Q`); Q-04 (định nghĩa MB) đang xử bằng GA-01 nhưng nên hỏi BA vì ảnh hưởng toàn bộ case biên.
3. **G003 chưa cập nhật** và case `TC-CR004-74` (`CR-004.md:173`) sẽ sai với tệp tài liệu 5MB+1 → cần người giữ CR-004 xử lý ngoài run này.
4. Tài liệu không có AC riêng cho "mô tả cũ biến mất", "tệp đã gỡ không tính", "Hủy không gửi" → viết nhóm A theo BR/UF.

## Nhật ký
| Ngày | Ai | Việc |
|---|---|---|
| 2026-12-17 | qa-intake-classifier | Tạo intake từ bản Outline 17/12 (80 dòng). |
| 2026-12-17 | đồng bộ metadata | Đồng bộ metadata sau Phase 3/8: thêm số case thực tế ở §7 (45 case, Chờ 6 nhóm A); status giữ `ok` (lane normal, không có trạng thái pending); không có mục "Q bổ sung" vì Phase 3 không phát sinh Q mới. |
