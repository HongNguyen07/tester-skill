---
id: TP-CR-DUNG-LUONG-GUI-TEP
feature: CR-DUNG-LUONG-GUI-TEP (không có FEAT spine — nguồn = CR Outline 17/12/2026, Approved)
caseCode: DLGT
createdBy: QA
createdAt: 2026-12-17
status: Approved (design xong, review 91 pass 17/12)          # Draft | Ready | Executing | Signed-off — trước đó Ready (design xong, CHƯA có build để chạy; vẫn chưa có build)
lane: normal
---

# TP-CR-DUNG-LUONG-GUI-TEP: Test Plan — [Zalo Chat] Tăng giới hạn dung lượng tại popup Gửi tập tin

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md` và không có `.project-config.yml` → config inline theo `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` §1. AC-source =
> `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tăng giới hạn dung lượng tại popup Gửi tập tin.md` (80 dòng; tiền tố trích `ZDL:<dòng>`; Outline updatedAt 2026-12-16; Status **Approved**; BA Nguyễn Thị Phương Thảo; ngày CR 14/12/2026). Tài liệu đã đánh mã sẵn: **CR-01**, **UF-01** (3 bước + 2a/2b/2c), **BR-01…BR-03**, **AC-01…AC-04** (AC-02/03/04 mỗi AC 3 kịch bản con `[1][2][3]`). Dùng đúng mã gốc, không đánh mã lại.
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-CR-DUNG-LUONG-GUI-TEP.md` — bảng ánh xạ mã ↔ dòng §3, Q-01…Q-05 §4, GA-01…GA-05 §5, ảnh hưởng chéo X-1…X-7 §6, ước lượng §7. Plan này **không chép lại**, chỉ trỏ.
> - **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa` / `status.qa`, **KHÔNG tick FEAT §4.4**. Khi có FEAT → backfill `feature:`.
> - **Quyết định của Hồng (17/12, brief §7):** duyệt hết GA của intake; case dựa trên GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định. Case phụ thuộc Q chặn → viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". Không có Q chặn toàn cục.
> - **Chuỗi UI nguyên văn (không tự chế):** mô tả vùng kéo thả mới (AC-01, `ZDL:71`) = *"Tối đa 25 MB mỗi tệp. Tổng dung lượng tối đa 30 MB mỗi lần tải lên."* đứng sau danh sách định dạng; chuỗi đầy đủ ở `ZDL:41`; message vượt tệp (BR-03[1], `ZDL:65`) = `Tệp: "{Tên tệp}" vượt quá kích thước tối đa là 25 MB`. Message vượt tổng **không có nguyên văn** (Q-01) → chỉ khẳng định nêu "30 MB" (GA-02).

## 1. Scope

- **FEAT:** CR-DUNG-LUONG-GUI-TEP — tại popup **Gửi tập tin** (web Gopany, hội thoại Zalo Chat), nới giới hạn từ **5 MB/tệp + 25 MB/lần** thành **25 MB/tệp + 30 MB/lần** cho cả chọn từ thiết bị và kéo thả; đổi mô tả vùng kéo thả và số MB trong inline message; các luồng khác giữ nguyên (`ZDL:27-30`, `ZDL:41`).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, regression, exploratory, perf-smoke, trên:

- **CR-01** (`ZDL:41`), **UF-01** bước 1–3 + 2a/2b/2c (`ZDL:51-57`), **BR-01…BR-03** (`ZDL:63-65`), **AC-01…AC-04** (`ZDL:71-74`, 10 kịch bản con + AC-01);
- **Biên dung lượng theo byte** (GA-01): đúng 25 MB, đúng 30 MB, ±1 B, × 2 kênh (chọn từ thiết bị, kéo thả); tệp 5 MB+1 B vào được (đối chứng giới hạn cũ);
- **Cộng dồn / gỡ / lượt gửi mới / Hủy** (BR-02, AC-04, UF-01 2a-2c);
- **Gửi thật** tệp 25 MB và lượt 30 MB, tệp hiện đúng trong hội thoại (UF-01 bước 3, AC-04[2][3]; GA-03);
- Quy tắc có trong BR/CR-01/UF mà AC không nêu riêng → **nhóm A**: mô tả cũ biến mất, nguyên văn message vượt tệp + vị trí ngay dưới vùng kéo thả, tệp đã gỡ không tính, lượt mới tính riêng, Hủy không gửi;
- **Hồi quy "giữ nguyên"** (`ZDL:30`): quyền gửi, định dạng được phép, nút Gửi, kết quả gửi/thất bại → nhóm B;
- **Exploratory + perf-smoke** (flag `flaky-risk`): upload tệp lớn mạng chậm, kéo thả liên tiếp, đóng popup giữa chừng — chỉ đo và ghi số, không assert ngưỡng cứng.

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — kiểm dung lượng ở FE/BE, ngưỡng cấu hình hub-chat-zalo, contract upload. QA không lặp lại; chỉ kiểm hệ quả quan sát được.
- **CR §3.2 (`ZDL:34-35`, không viết case):** bổ sung định dạng mới; giới hạn mới cho **gửi ảnh, dán ảnh, gửi video, đính kèm tệp tin nhắn mẫu** (popup **Gửi Media** là popup khác — không viết case "ảnh vẫn 5 MB"; xem INTAKE X-3, X-4, X-5).
- **Xem trước file** tệp lớn (Z11 / `ZXT:202`): DLGT chỉ kiểm tệp **hiện trong hội thoại**, không kiểm xem trước (INTAKE X-6).
- **Mobile / app Gopany native** (GA-05): chỉ web Chrome desktop.
- **Sửa case cũ bị lật** (`TC-CR004-74`, `CR-004.md:173`; tài liệu nền G003) — chỉ báo Hồng (INTAKE X-1, X-2), không sửa trong run này.

### 1.3 Nhóm test (chiến lược thiết kế)

Mỗi BR/AC thuộc đúng một nhóm chính. Số case là **ước lượng** (qa-test-case-writer chốt; mỗi AC ≥ 1 case, Happy + Edge + Error theo testDepth). `Chờ` = số case ở trạng thái `Chờ Q-nn`.

| Nhóm | Tên | BR / AC / UF | Kỹ thuật thiết kế | Q / GA | Ước lượng (Chờ) |
|---|---|---|---|---|---|
| A | Mô tả vùng kéo thả | CR-01, AC-01, UF-01 b1 | Equivalence: popup trống / đã có tệp; kiểm chuỗi mới có mặt, chuỗi cũ ("tối đa 5MB") biến mất | GA-05 | 3 |
| B | Một tệp — biên 25 MB | BR-01, AC-02[1][2][3], CR-01 | Boundary value (−1 B / đúng / +1 B) × 2 kênh + tệp 5 MB+1 B vào được | GA-01, Q-04 | 7 |
| C | Tổng dung lượng — biên 30 MB | BR-01, AC-03[1][2][3] | Boundary value (30 MB −1 B / đúng / +1 B) × 2 kênh + nhiều tệp nhỏ tổng đúng 30 MB | GA-01, Q-03 (phần tệp vào danh sách khi vượt tổng) | 7 |
| D | Inline message | BR-03[1][2][3], AC-02[3], AC-03[3], UF-01 b2[2][3][4] | Nguyên văn message vượt tệp (tên tệp, số 25 MB); vị trí; vượt tổng nêu 30 MB; vượt đồng thời / nhiều tệp lỗi / sai định dạng + quá dung lượng; tên tệp ký tự đặc biệt | GA-02, Q-01, **Q-02** | 7 (3) |
| E | Chọn lẫn hợp lệ + lỗi | BR-03[3], UF-01 b2, `ZDL:30` | Equivalence theo tổ hợp (hợp lệ + vượt tệp; lô làm tổng vượt; hợp lệ + sai định dạng) | **Q-03** | 3 (3) |
| F | Cộng dồn / gỡ / Hủy | BR-02, AC-04[1], UF-01 2a/2b/2c | State transition: thêm → thêm tiếp → bị từ chối → gỡ → thêm lại → Hủy | GA-04, Q-03 | 7 |
| G | Gửi thật (e2e) | UF-01 b3, AC-04[2][3] | Luồng đầy đủ FE → hub-chat-zalo → Zalo: 1 tệp 25 MB; lượt 30 MB; gỡ rồi thêm rồi Gửi; lượt mới 25 MB tính riêng | GA-03, Q-05 | 4 |
| H | Hồi quy "giữ nguyên" | Scope Note `ZDL:30` | Định dạng ngoài danh sách vẫn bị chặn; 10 định dạng cho phép vẫn nhận; không quyền gửi; nút Gửi bật/tắt; gửi thất bại → thông báo luồng hiện tại | — | 5 |
| I | Exploratory + perf-smoke | flaky-risk | Charter: upload 30 MB mạng chậm; kéo thả/chọn liên tiếp; đóng popup giữa chừng | Q-05 | 3 |
| | **Tổng ước** | | | | **46** (6 Chờ) |

> **Nhóm A/B (requirement vs QA bổ sung):** nhóm B ≈ 9 case = H (5) + I (3) + 1 case tên tệp ký tự đặc biệt (D). Còn lại ≈ 37 case nhóm A (bám BR/AC/UF; quy tắc có BR/UF mà AC không nêu riêng cũng là nhóm A, theo quyết định Hồng). Các nhóm D và E có 6 case `Chờ`.

### 1.4 Bảng phủ AC → nhóm (writer lập dải ID chi tiết trong file case)

| AC | Kịch bản | Nhóm chính | Ghi chú |
|---|---|---|---|
| AC-01 | mô tả popup | A | ≥ 1 case; thêm case trạng thái đã có tệp (GA-05) |
| AC-02 | [1] <25 MB / [2] =25 MB / [3] >25 MB | B (+ D cho message) | mỗi kịch bản ≥ 1 case **mỗi kênh** (thiết bị, kéo thả) |
| AC-03 | [1] <30 / [2] =30 / [3] >30 | C (+ D) | mỗi kịch bản ≥ 1 case **mỗi kênh** |
| AC-04 | [1] vượt tổng khi cộng dồn / [2] gỡ → thêm → Gửi / [3] lượt mới | F ([1]), G ([2][3]) | [2] và [3] là gửi thật → cần GA-03 |
| BR-01 | đồng thời 2 điều kiện, đúng 25/30 hợp lệ | B, C | |
| BR-02 | cộng dồn, tệp gỡ không tính, lượt mới tính riêng | F, G | |
| BR-03 | inline message [1][2][3] | D, E | [3] có Q-02/Q-03 → `Chờ` |

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
|---|---|---|
| Acceptance (theo AC) | ✅ | Mỗi AC ≥ 1 case; AC-02/03 mỗi kịch bản × 2 kênh |
| System / E2E | ✅ | System: state thêm → thêm tiếp → gỡ → Gửi → lượt mới. E2E nhẹ: gửi thật 25 MB / 30 MB, tệp hiện trong hội thoại (GA-03). Intake không bật `cross-service-e2e` vì CR chỉ đổi ngưỡng ở popup, không đổi contract |
| Regression | ✅ | Flag `regression-scope`: phần "giữ nguyên" `ZDL:30` — nhóm H |
| Exploratory | ✅ | Flag `flaky-risk`: 3 charter (nhóm I) |
| Accessibility (a11y) | ☐ | CR chỉ đổi chữ mô tả + ngưỡng, không đổi tương tác/cấu trúc UI (intake B4). Nếu Hồng muốn: tối đa 1 case đọc mô tả bằng screen reader |
| Perf-smoke | ✅ | Đo và ghi số (thời gian upload 25 MB / 30 MB, thời điểm hiện inline message); không assert cứng — không có NFR trong CR |
| Security-test | ☐ | Không chạm: `ZDL:30` giữ nguyên quyền gửi, không đổi auth/permission/tenant. Chỉ 1 case hồi quy "không quyền gửi vẫn không gửi được" (nhóm H). Tên tệp có ký tự đặc biệt mô tả bằng lời, KHÔNG viết payload nguyên dạng |

## 3. Môi trường + dữ liệu

- **Env:** không có `projectConfig.qa.environments`. Dùng môi trường test Gopany web (`*.gopany.test`) có CRM Zalo Chat; **Chrome desktop** (GA-05). Cần build đã bật CR này (Q-05: backend / hub-chat-zalo / Zalo đã nâng ngưỡng đồng bộ chưa — GA-03). Vì chưa có build ở thời điểm design → plan ở trạng thái `Ready`, case chạy khi có build.
- **Tài khoản / hội thoại:**
  - TK Gopany **có quyền gửi** trong hội thoại Zalo Chat của TK Zalo liên kết (gửi được thật, GA-03).
  - TK Gopany **không có quyền gửi** trong cùng hội thoại (nhóm H) — nếu không cấp được → ghi `Blocked`, không đổi Expected.
  - 1 hội thoại Zalo cá nhân dành riêng cho test (người nhận là TK test của QA) để tránh gửi tệp lớn vào khách thật; nhóm G dùng hội thoại này.
- **Chiến lược dữ liệu tệp (biên 25 MB / 30 MB, GA-01 — 1 MB = 1.048.576 B):**
  - Tệp biên tạo **đúng theo byte**, không dùng "25 MB" theo hiển thị của hệ điều hành. Tạo bằng `truncate -s <byte> <tên>` (Linux/macOS) hoặc `fsutil file createnew <tên> <byte>` (Windows). Kích thước tính bằng byte, kiểm lại bằng `stat`/`dir` trước khi dùng.
  - Nếu thực tế hệ thống tính 1 MB = 1.000.000 B (Q-04) → **ghi quan sát vào Note, không tự sửa Expected** (GA-01).
  - **Quy ước đặt tên (dùng chung cho Z11 xem trước file, đợt 2):** `FILE-<ĐUÔI>-<kích thước>[-m1B|-p1B].<đuôi>` (`m1B` = −1 byte, `p1B` = +1 byte). Z11 dùng lại đúng bộ này, không đặt tên khác.
  - Tệp lưu **ngoài repo** (tổng > 300 MB, không commit); thư mục cục bộ ví dụ `~/gopany-test-files/`. Tệp dùng cho DLGT chỉ cần đúng byte và đúng đuôi. Tệp dùng cho Z11 (xem trước) phải **mở được** — tạo từ tài liệu thật rồi pad thêm cuối tệp tới đúng byte.

| Mã dữ liệu | Tên tệp | Kích thước (byte) | Dùng cho |
|---|---|---|---|
| D1 | `FILE-PDF-25MB-m1B.pdf` | 26.214.399 | AC-02[1] (biên dưới), AC-03[1] (D1 + D4) |
| D2 | `FILE-PDF-25MB.pdf` | 26.214.400 | AC-02[2], AC-03[2] (D2 + D4), AC-04, gửi thật |
| D3 | `FILE-PDF-25MB-p1B.pdf` | 26.214.401 | AC-02[3] (biên trên, vượt **chỉ** tệp) |
| D4 | `FILE-ZIP-5MB.zip` | 5.242.880 | tệp đệm tổng: D1+D4 = 30 MB −1 B; D2+D4 = **đúng 30 MB** |
| D5 | `FILE-ZIP-5MB-p1B.zip` | 5.242.881 | AC-03[3] (D2 + D5 = 30 MB +1 B, mỗi tệp ≤ 25 MB); đối chứng giới hạn cũ (5 MB+1 B giờ vào được) |
| D6 | `FILE-ZIP-30MB-p1B.zip` | 31.457.281 | vượt **đồng thời** tệp và tổng bằng 1 tệp (AC-02[3] nhánh "đồng thời vượt tổng", Q-02) |
| D7 | `FILE-ZIP-26MB.zip` | 27.262.976 | nhiều tệp cùng vượt 25 MB (D3 + D7), Q-02 |
| D8 | `FILE-TXT-5MB-1.txt` … `-6.txt` (6 tệp khác tên) | mỗi tệp 5.242.880 | nhiều tệp một lần, tổng đúng 30 MB (6 × 5 MB) |
| D9 | `FILE-DAT-26MB.dat` | 27.262.976 | vừa **sai định dạng** vừa quá dung lượng (Q-02) |
| D10 | `FILE-FMT-1MB.<ext>` cho `pdf, doc, docx, xls, xlsx, ppt, pptx, txt, zip, rar` | mỗi tệp 1.048.576 | hồi quy "định dạng được phép vẫn nhận" |
| D11 | `FILE-DAT-1MB.dat` (đuôi ngoài danh sách) | 1.048.576 | hồi quy "định dạng ngoài danh sách vẫn bị chặn"; chọn lẫn hợp lệ + sai định dạng (Q-03) |
| D12 | bản sao D3 đặt tên có dấu tiếng Việt, khoảng trắng, dấu nháy, `&`, ngoặc vuông (mô tả bằng lời) | 26.214.401 | tên tệp ký tự đặc biệt trong message vượt tệp (nhóm B) |
| D13 *(dùng chung Z11)* | `FILE-PDF-10MB-m1B/…/-p1B.pdf`, `FILE-DOCX-10MB` (±1 B), `FILE-XLSX-5MB` (±1 B) — mở được | 10.485.759 / .760 / .761; 5.242.879 / .880 / .881 | biên xem trước `ZXT:202` (Word/PDF ≤ 10 MB, Excel ≤ 5 MB); đều ≤ 25 MB nên gửi được qua popup này làm fixture hội thoại cho Z11. DLGT **không** kiểm xem trước |
- **Mạng chậm (nhóm I):** DevTools Network throttling (Slow/Fast 3G) hoặc công cụ tương đương; ghi profile đã dùng vào Note.
- **Isolation / tenant:** không chạm cô lập tenant (intake B3). Dùng workspace test riêng, không gửi tệp biên vào hội thoại khách thật.
- **Automation:** chưa cấu hình (`projectConfig.qa.automation` không có) → Phase 4/5 bỏ qua, chỉ design. Khi có: Playwright (E2E web, kéo thả + upload) là ứng viên; `reportEvidence: true` → mọi run cần ảnh chụp inline message + danh sách chờ + hội thoại.

## 4. Entry / Exit criteria

- **Entry (execution):** build/môi trường test có CR này (ngưỡng mới 25 MB/30 MB), popup Gửi tập tin mở được từ toolbar hội thoại Zalo Chat; TK Zalo liên kết gửi được (GA-03); bộ tệp D1…D13 đã tạo và kiểm byte. Test-DESIGN (plan/case) shift-left, KHÔNG chờ build.
- **Exit (sign-off)** (không có `projectConfig.qa.exitCriteria` → dùng mặc định agent):
  - AC coverage = **100%** — mỗi AC-01…AC-04 và **mỗi kịch bản con** `[1][2][3]` ≥ 1 case; AC-02/03 phủ cả 2 kênh. Case `Chờ Q-nn` **không tính phủ** → AC/BR chỉ có case Chờ thì ghi "chưa phủ, chờ Q-nn".
  - Blocking severity pass **100%**; open critical defects **= 0**.
  - Evidence đầy đủ cho mọi case pass (ảnh chụp message / danh sách / hội thoại).
  - Case ghi nhận lệch GA-01 (định nghĩa MB) hoặc GA-03 (gửi thật lỗi) → defect/Note riêng, không tự đổi Expected.

## 5. Rủi ro / lane

- **Lane:** **normal** (INTAKE §1: 2 flag `regression-scope` + `flaky-risk`, 0 hard gate; không cần dừng xin xác nhận).
- **Hard gates chạm:** không có. Ghi nhận: `cross-service-e2e` **không bật** (CR chỉ đổi ngưỡng ở popup); gửi thật 25/30 MB gom vào nhóm G.
- **Rủi ro chính:**

| RK | Rủi ro | Giảm thiểu |
|---|---|---|
| RK-01 | Biên ±1 B sai do định nghĩa MB (Q-04) → ~8 case biên lệch | GA-01 + tạo tệp theo byte; ghi quan sát vào Note; nên hỏi BA |
| RK-02 | Backend/hub/Zalo chưa nâng ngưỡng → gửi thật fail dù popup cho qua (Q-05) | GA-03; defect riêng, không đổi Expected; ghi rõ bước nào fail (popup vs gửi) |
| RK-03 | Upload 25–30 MB chậm/timeout, kéo thả liên tiếp lệch thời điểm kiểm tra (flaky-risk) | Chờ danh sách chờ ổn định trước khi bấm Gửi; ghi thời gian; mạng ổn định cho nhóm A–H, mạng chậm chỉ nhóm I |
| RK-04 | Q-02/Q-03 chưa chốt → 6 case `Chờ` không tính phủ | Viết đủ bước/dữ liệu; Expected `Chờ Q-nn`; gửi BA song song |
| RK-05 | Tài liệu nền G003 và `TC-CR004-74` còn nói 5 MB (INTAKE X-1, X-2) → người chạy đối chiếu nhầm | Expected theo CR; báo Hồng, không sửa case cũ |
| RK-06 | Nhầm popup Gửi tập tin với Gửi Media (ảnh 5 MB/25 MB, `CR-CUM-ANH.md`) | Mỗi case ghi rõ "popup Gửi tập tin"; không viết case ảnh |

## 6. Chia part cho writer

> **Cập nhật 17/12 (đồng bộ metadata sau Phase 3/8):** Phase 3 xong, **1 file chính `wiki/qa/test-cases/CR-DUNG-LUONG-GUI-TEP.md`** (không có part / ID-MAP): **45 case = 39 nhóm A `[DLGT_001]`–`[DLGT_039]` + 6 nhóm B `[DLGT_040]`–`[DLGT_045]`**; dải dự phòng `DLGT_046`–`DLGT_050` chưa dùng (bảng dải ID theo nhóm A–I dưới đây là kế hoạch ban đầu, đã lệch: sau review MF-1/SF-1 gửi thất bại [DLGT_037], hồi quy [DLGT_038], [DLGT_039] chuyển sang nhóm A và đổi số). Case `Chờ Q-nn` thực tế = **6**, đều nhóm A: [DLGT_021]–[DLGT_023] `Chờ Q-02`, [DLGT_024]–[DLGT_026] `Chờ Q-03`; nhóm B 0 Chờ. Không phát sinh Q mới ngoài Q-01…Q-05 (điểm "Hủy / đóng popup giữa chừng rồi mở lại" đưa vào exploratory [DLGT_045], chưa tạo Q). Dữ liệu D1…D13 giữ nguyên như mục 3 (D13 dùng chung Z11, không dùng trong DLGT).

**Kết luận: 1 part.** Ước 46 case ≤ trần ~55/part. Writer ghi vào **một file** `wiki/qa/test-cases/CR-DUNG-LUONG-GUI-TEP.md`, ID `[DLGT_001]…[DLGT_046]`, dự phòng đến `DLGT_050` cho case bổ sung (nhóm B). Nếu writer thấy vượt 55 → dừng, báo orchestrator tách theo gợi ý INTAKE §7: P1 = nhóm A–E (AC-01/02/03 + BR-01/BR-03), P2 = nhóm F–I (AC-04 + BR-02 + UF-01 + hồi quy + exploratory).

| Part | Phạm vi | Nhóm B | Dải ID | Ước (Chờ) | Dữ liệu dùng chung | GA / Q liên quan |
|---|---|---|---|---|---|---|
| P1 (duy nhất) | Toàn feature: A mô tả (001-003) · B một tệp (004-010) · C tổng (011-017) · D inline message (018-024) · E chọn lẫn (025-027) · F cộng dồn/gỡ/Hủy (028-034) · G gửi thật (035-038) · H hồi quy (039-043) · I exploratory/perf-smoke (044-046) | H (039-043), I (044-046), 1 case tên tệp đặc biệt trong D (ví dụ 024) = ≈ 9 | `DLGT_001` – `DLGT_046` (dự phòng 047-050) | 46 (6 Chờ: D ×3 Chờ Q-02; E ×3 Chờ Q-03) | D1…D13 (mục 3), TK có / không quyền gửi, hội thoại test, mạng giả lập chậm (nhóm I) | GA-01…GA-05; Q-01 (GA-02), Q-02, Q-03, Q-04 (GA-01), Q-05 (GA-03) |

**Gợi ý ràng buộc cho writer (không phải test case):**
- AC-02 và AC-03 mỗi kịch bản có **2 case** (chọn từ thiết bị, kéo thả); case cùng biên khác kênh khác nhau ở bước 1, không gộp, nhưng không nhân thêm tổ hợp ngoài bảng nhóm.
- AC-04[2] và AC-04[3] là hai bước nối tiếp (lượt 30 MB đã gửi rồi mới mở lại popup chọn 25 MB) — viết **một case** chuỗi cho [3] hoặc ghi rõ Pre-condition từ case [2].
- Expected message vượt tệp: khẳng định nguyên văn `ZDL:65` kèm đúng tên tệp; vượt tổng: chỉ khẳng định nêu "30 MB" và hiện ngay dưới vùng kéo thả (GA-02); **không** khẳng định phần chữ còn lại.
- "Tệp nào vào danh sách khi lô vượt tổng / chọn lẫn" = Q-03 → `Chờ Q-03`; riêng "tệp đang chờ trước đó không bị xoá và vẫn gửi được" khẳng định theo GA-04.
- Case có tên tệp ký tự đặc biệt: mô tả bằng lời, không viết payload nguyên dạng (brief §5).
- Không đọc/nạp danh sách cấm brief §5.

**Ghi chú nhóm Chờ (GA/Q kèm):**

| Q | Cụm case Chờ | Cách xử lý trong plan |
|---|---|---|
| Q-02 thứ tự báo lỗi | D: vượt đồng thời (D6), nhiều tệp cùng vượt 25 MB (D3 + D7), sai định dạng + quá dung lượng (D9) — 3 case | `Chờ Q-02`, không tính phủ |
| Q-03 tệp nào vào danh sách | E: hợp lệ + vượt tệp; lô làm tổng vượt; hợp lệ + sai định dạng — 3 case. Các case C/F có nhắc "vượt tổng" chỉ khẳng định inline message + GA-04, **không** khẳng định tệp mới có vào danh sách hay không | `Chờ Q-03` |
| Q-01 message vượt tổng | không Chờ — GA-02 (nêu 30 MB, vị trí) | khẳng định có điều kiện |
| Q-04 định nghĩa MB | không Chờ — GA-01 | ghi quan sát vào Note nếu lệch |
| Q-05 backend nâng ngưỡng | không Chờ — GA-03 | defect riêng nếu gửi thật fail |

## 7. Liên kết

- Test cases: `wiki/qa/test-cases/CR-DUNG-LUONG-GUI-TEP.md` (1 file, 1 part; `[DLGT_001]`–`[DLGT_045]`, không có `_parts-…` / ID-MAP)
- Review: `wiki/qa/reviews/REVIEW-CR-DUNG-LUONG-GUI-TEP.md` (91/100, pass)
- Test runs: `wiki/qa/test-runs/CR-DUNG-LUONG-GUI-TEP_*.md`
- Intake: `wiki/qa/intake/INTAKE-CR-DUNG-LUONG-GUI-TEP.md`
- Brief run: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`
- Nguồn: `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tăng giới hạn dung lượng tại popup Gửi tập tin.md`
- FEAT: không có (không tick §4.4)
- Dùng chung dữ liệu với: Z11 `NR-XEM-TRUOC-FILE` (đợt 2) — mục D13 + quy ước đặt tên mục 3
- Ảnh hưởng chéo cần báo Hồng (không sửa trong run này): `tailieu/G003 - Chat.md` (còn 5 MB), `wiki/qa/test-cases/CR-004.md:173` (`TC-CR004-74`) — INTAKE §6 X-1, X-2

## Lịch sử
- 17/12/2026 đồng bộ metadata sau Phase 3/8 (status Ready → Approved; mục 6 ghi dải ID thực tế 001–045 / 45 case, Chờ 6 nhóm A; liên kết review). Không đổi phạm vi / chiến lược.
