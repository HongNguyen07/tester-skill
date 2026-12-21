---
featureId: NR-TIM-TK-BO-LOC
caseCode: TKBL
title: "[Zalo Chat] Bổ sung tìm kiếm trong bộ chọn tài khoản của bộ lọc hội thoại"
sourceDoc: "tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung tìm kiếm trong bộ chọn tài khoản của bộ lọc hội thoại.md (NR, ID trống, BA Nguyễn Thị Phương Thảo, Requested 15/12/2026, Priority Medium, Status Approved; Outline updatedAt 2026-12-21T02:13Z; tải 21/12/2026; đọc đủ 95 dòng, trích ZTB:<dòng>; Change Log v1.0 15/12/2026)"
uiReference: "tailieu/outline-2026-12-21/anh/N2-bo-chon-tai-khoan.png (khối 'LỌC HỘI THOẠI THEO THẺ': ô 'Tìm thẻ…', thẻ 'Thẻ mẫu' (1), trigger 'Tài khoản Demo A ▴'; danh sách xổ xuống: ô 'Tìm kiếm tài khoản' trên cùng, 'Tất cả tài khoản' (không chấm), 'Tài khoản Demo A' (đang chọn, nền xanh nhạt, chấm xanh), 'Tài khoản Demo B' (chấm đỏ), 'Tài khoản Demo C' (chấm xanh); chấm căn phải)"
createdBy: QA (qa-intake-classifier)
createdAt: 2026-12-21
phase: "1 — intake & classification (CHƯA có plan / case)"
status: high-risk-confirmed   # Hồng xác nhận 21/12/2026 (brief OUTLINE-2112 §5): lane high-risk, hard gate security-test; duyệt GA-01…GA-07
lane: high-risk
---

# INTAKE — NR-TIM-TK-BO-LOC (TKBL) Tìm kiếm + chấm trạng thái trong bộ chọn tài khoản của bộ lọc hội thoại

> Phase 1 (qa-intake-classifier). Run OUTLINE-2112, dòng N2 trong `wiki/qa/features/OUTLINE-2112/_brief-orchestrator.md` (áp §1, §3, §4, §5, §6, §8 của `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`).
> **Quy ước trích dẫn:** `ZTB:<dòng>` = dòng trong file nguồn N2. `ZBL:` = file CR-NR bộ lọc (Z05, `tailieu/outline-2026-12-17/`). `ZLK:` = file Z12 tìm kiếm tài khoản liên kết (`tailieu/outline-2026-12-17/`). `G020:` = `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md`. Case `[BLHT_nnn]` = `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md`; case `[TKLK_nnn]` = `wiki/qa/test-cases/NR-TK-LIEN-KET.md`.
> **Config inline (brief §1):** không có FEAT spine / `.project-config.yml`; discipline = QA black-box, web desktop (Zalo Chat, `*.gopany.test`); automation chưa cấu hình → chỉ design, không tick FEAT §4.4. Không nạp `qa-testcase-mobile`; case bảo mật mô tả bằng lời, không payload.

## 1. Nguồn và AC-source (B1)

- **AC-source = ZTB**: NR-01, NR-02 (§3, ZTB:34-35), BR-01…BR-06 (§6, ZTB:65-70), NOTI-01 (§7, ZTB:76), AC-01…AC-08 dạng Given/When/Then (§8, ZTB:82-89), UF-01 (§5, ZTB:54-59), bảng UI (§4, ZTB:45-46) + ảnh. **Không `blocked-no-ac`.**
- Phiếu: Status **Approved**, Priority **Medium**, Date 15/12/2026, ID để trống (ZTB:5-8). Change Log chỉ có v1.0 (ZTB:95) → chưa có delta. Bản tải 21/12 là bản hiệu lực.
- **Bản chất:** thay đổi nhỏ trên **một control** — danh sách xổ xuống chọn tài khoản Zalo trong khối "Lọc hội thoại theo thẻ" (ZTB:13): thêm ô tìm theo tên (real time) và chấm trạng thái kết nối sau tên. Không đổi API lọc hội thoại, không đổi quyền (ZTB:39: "các thành phần hiện có áp dụng theo logic hiển thị và thao tác hiện tại").
- **Khối "Lọc hội thoại theo thẻ" = popup Phân loại của Z05 (xác nhận bằng tài liệu):** tiêu đề đúng chữ `LỌC HỘI THOẠI THEO THẺ` nằm ở mockup `G020:244`, ô Tài khoản mặc định "Tất cả tài khoản" ở `G020:85, :176-177, :254-259`; ZBL:46 chỉ nói nút **Phân loại ▾** "mở popup lọc hiện tại". Vậy đường dẫn dùng trong case: Zalo Chat → Hội thoại → bấm **Phân loại ▾** → ô **Tài khoản** (GA-04, Q-10 xin BA xác nhận tên).

### In scope (ZTB:19-22)
- Tìm theo **tên** tài khoản Zalo trong bộ chọn tài khoản của bộ lọc hội thoại (ô "Tìm kiếm tài khoản", real time).
- **Chấm trạng thái kết nối** trên từng dòng tài khoản (danh sách + kết quả tìm): xanh = đang kết nối, đỏ = ngắt kết nối; "Tất cả tài khoản" không chấm (ZTB:46).
- Luồng chọn / không chọn sau khi tìm (UF-01 bước 3, 3a, 3b): chọn tài khoản → đóng bộ chọn + hiển thị tên + lọc hội thoại cùng các thẻ đang chọn; chọn "Tất cả tài khoản"; bấm ra ngoài giữ giá trị cũ (ZTB:57-59).

### Out of scope (ZTB:24-28) — KHÔNG viết case xác nhận chức năng
- Tìm theo **số điện thoại** trong bộ chọn → chỉ 1 case phủ định (nhập SĐT / chuỗi số của tài khoản không ra kết quả theo SĐT; Trace ZTB:26).
- **Bộ lọc theo trạng thái kết nối** → case phủ định "không có control lọc theo trạng thái" (chỉ chấm hiển thị).
- Ô **tìm thẻ** và danh sách thẻ → chỉ regression "không đổi" (nhóm B), không rà sâu.
- Giữ nguyên (ZTB:39, ZBL:34 qua Z05): điều kiện lọc hội thoại theo tài khoản/thẻ, quyền truy cập, thanh cuộn theo hành vi hiện tại.

## 2. Trục truy vết

Tài liệu **đã tự đánh mã** NR-01, NR-02, BR-01…BR-06, NOTI-01, AC-01…AC-08, UF-01 → **giữ nguyên mã**. Intake chỉ **gán thêm** BR-07, BR-08 cho hai thành phần UI không nằm trong bảng BR (planner / writer dùng đúng các mã này). Không gán mã cho UF-01 (đã có bước 1…3b, ánh xạ vào BR-02/BR-06/AC-06/AC-07).

### 2.1 Bảng ánh xạ mã ↔ dòng ZTB

| Mã | Hạng mục | Nội dung rút gọn | Dòng ZTB |
|---|---|---|---|
| NR-01 | Ô tìm kiếm tài khoản | Thêm ô "Tìm kiếm tài khoản"; danh sách cập nhật real time theo từ khóa | :34 |
| NR-02 | Chấm trạng thái | Chấm trạng thái sau tên từng tài khoản | :35 |
| BR-01 | Phạm vi danh sách | Toàn bộ tài khoản đã liên kết **gồm cả ngắt kết nối**; cuộn theo hành vi hiện tại; tìm áp dụng trên **toàn bộ** danh sách (kể cả dòng chưa cuộn tới); kết quả **giữ thứ tự hiện tại** | :65 |
| BR-02 | Mở bộ chọn / khôi phục | Mỗi lần mở: ô trống + đánh dấu giá trị đang áp dụng. Ô trống (kể cả chỉ nhập khoảng trắng) → "Tất cả tài khoản" đứng đầu + toàn bộ tài khoản. Nhập 1 ký tự khác khoảng trắng → ẩn "Tất cả tài khoản" | :66 |
| BR-03 | So khớp tên | Trim + gộp khoảng trắng liên tiếp thành một; bỏ qua dấu câu / ký tự đặc biệt; không phân biệt hoa-thường và dấu tiếng Việt; khớp khi tên **chứa** cụm đã nhập ở **bất kỳ vị trí nào, đúng thứ tự, liền nhau** sau xử lý | :67 |
| BR-04 | Ngưỡng | Bắt đầu tìm từ **2 ký tự chữ/số**; khoảng trắng, dấu câu, ký tự đặc biệt không tính; có nội dung khác khoảng trắng nhưng chưa đủ → NOTI-01 (vd `a`, `a@`, `@@`) | :68 |
| BR-05 | Cập nhật kết quả | Đủ ngưỡng → real time theo từ khóa mới nhất; mỗi tài khoản khớp một dòng kèm chấm; không khớp → NOTI-01; kết quả từ khóa trước không thay thế kết quả hiện tại (kể cả vừa xóa hết) | :69 |
| BR-06 | Áp dụng lựa chọn | Nhập/sửa/xóa từ khóa chỉ cập nhật danh sách trong bộ chọn; **chọn** mới áp dụng bộ lọc; còn 1 kết quả vẫn chờ user chọn; thẻ đang chọn tiếp tục áp dụng | :70 |
| **BR-07** (intake gán) | Thành phần "Tìm kiếm tài khoản" | Search input, không bắt buộc, mặc định trống; nằm **đầu danh sách xổ xuống, phía trên dòng "Tất cả tài khoản"**; icon tìm kiếm + placeholder "Tìm kiếm tài khoản" | :45 (+ :41, ảnh) |
| **BR-08** (intake gán) | Thành phần "Trạng thái kết nối" | Chấm tròn **sau tên, căn phải** từng dòng tài khoản; xanh = đang kết nối, đỏ = ngắt kết nối; dòng "Tất cả tài khoản" không chấm | :46 (+ ảnh) |
| NOTI-01 | Thông báo | "Không có tài khoản hợp lệ" — [1] có nội dung khác khoảng trắng nhưng chưa đủ 2 ký tự; [2] đủ ngưỡng và không tên nào khớp; vị trí: trong danh sách xổ xuống, dưới ô tìm kiếm | :76 |

**Acceptance Criteria → BR (Trace chính):**

| AC | Kịch bản | BR / NR / NOTI | Dòng ZTB |
|---|---|---|---|
| AC-01 | Mở và cuộn danh sách (đang chọn A, nhiều tài khoản; cuộn tới cuối) | BR-02, BR-01, BR-07 | :82 |
| AC-02 | Tìm theo một phần tên (`MIEN   b@a` → "Demo Miền Bắc", dòng chưa cuộn tới; ẩn "Tất cả tài khoản") | NR-01, BR-03, BR-01, BR-02 | :83 |
| AC-03 | Ngưỡng bắt đầu tìm (`a`, `a@`, `@@` → NOTI-01; `an` → khớp gồm "Demo An"; cả 4 ẩn "Tất cả tài khoản") | BR-04, BR-02, NOTI-01 | :84 |
| AC-04 | Không khớp + khôi phục ([1] không khớp → chỉ NOTI-01; [2] xóa hết, [3] toàn khoảng trắng → đủ danh sách thứ tự ban đầu) | BR-05, BR-02, NOTI-01 | :85 |
| AC-05 | Trạng thái + thứ tự (A đang kết nối đứng trước B ngắt kết nối; trước/sau tìm `demo` A trước B; chấm xanh/đỏ; "Tất cả tài khoản" không chấm) | NR-02, BR-08, BR-01, BR-05 | :86 |
| AC-06 | Đóng bộ chọn khi chưa chọn (đang lọc A + thẻ; tìm B; bấm ra ngoài; mở lại) | BR-06, BR-02 | :87 |
| AC-07 | Chọn tài khoản và về "Tất cả tài khoản" ([1] tìm và chọn B; [2] mở lại chọn Tất cả) | BR-06, BR-02 | :88 |
| AC-08 | Đổi từ khóa liên tiếp (`an` → `tu`; xóa hết; kết quả cũ không ghi đè) | BR-05, BR-02, NR-01 | :89 |

**Độ phủ:** 8 BR (6 gốc + 2 gán) · 8 AC · 2 NR · 1 NOTI. Mọi BR gốc có ≥ 1 AC. BR-07 chỉ có vế vị trí ở AC-01/AC-02 (ẩn khi nhập), placeholder/icon không có AC → nhóm A. BR-08 có AC-05.

### 2.2 Quy tắc có trong tài liệu nhưng không có AC riêng (nhóm A, Trace ghi BR — quy ước Hồng)

- **BR-07 / ZTB:45**: placeholder "Tìm kiếm tài khoản", icon tìm kiếm, Required = Không, mặc định trống, nằm trên "Tất cả tài khoản".
- **BR-08 / ZTB:46**: chấm căn phải, xanh/đỏ; chấm có ở **cả danh sách đầy đủ và kết quả tìm** (BR-05, ZTB:22).
- **BR-01 / ZTB:65**: tài khoản ngắt kết nối **có** trong danh sách và **chọn được**; cuộn "theo hành vi hiện tại".
- **UF-01 bước 3 / 3a / 3b (ZTB:57-59)**: chọn tài khoản đóng bộ chọn + hiện tên + lọc cùng thẻ đang chọn; chọn "Tất cả tài khoản"; bấm ra ngoài giữ giá trị cũ — AC-06/AC-07 phủ một phần.
- **BR-06 / ZTB:70**: còn **một** kết quả vẫn chờ user chọn (không tự chọn); sửa/xóa từ khóa không đổi bộ lọc đang áp dụng; thẻ đang chọn vẫn áp dụng.
- **BR-03 / ZTB:67**: từng thành phần xử lý (trim; gộp nhiều khoảng trắng; bỏ dấu câu; hoa-thường; dấu; khớp ở giữa/cuối tên; **đảo thứ tự từ không khớp**; không liền nhau không khớp). AC-02 chỉ phủ một ví dụ.
- **BR-04 / ZTB:68**: biên 2 ký tự (hai ký tự chữ/số cách nhau bởi khoảng trắng hoặc dấu câu); chữ số tính vào ngưỡng.
- **Out-of-scope phủ định (ZTB:26-27)**: không tìm theo SĐT; không có lọc theo trạng thái kết nối.

## 3. Test-risk assessment (B2–B3, theo `wiki/RISK_LANES.md` § Lanes — QA)

| Flag QA | Châm? | Lý do |
|---|---|---|
| `data-integrity` | Không | Chỉ đọc / tìm / hiển thị; không tiền / tồn / migration |
| `security-test` | **Có — đề xuất coi là hard gate (kế thừa Z05)** | Bộ chọn này là **chính control chọn tài khoản của Z05** — Hồng đã nâng Z05 lên high-risk hard gate `security-test` ("lọc theo tài khoản user được quyền xem, không lộ hội thoại ngoài quyền", brief OUTLINE-1712 §7 mục 4; TP Z05 §5.3). Tài liệu N2 **không đổi permission** (ZTB:39), nhưng **BR-01 nói "toàn bộ tài khoản đã liên kết" mà không nhắc "trong quyền xem"** (ZTB:65), trong khi G020:85 quy định ô Tài khoản "chỉ liệt kê tài khoản user có quyền xem" và Z05 [BLHT_130] kiểm điều đó → thêm ô tìm kiếm **trên toàn bộ danh sách** mở thêm một đường lộ tên tài khoản ngoài quyền (kết quả tìm, chấm trạng thái, chọn). Khác Z12 (ZLK:52 nêu rõ "user có quyền xem"). Xem Q-01, GA-01 |
| `regression-scope` | **Có** | Sửa control dùng chung của khối lọc luồng chính "Hội thoại": ô Tài khoản trong Phân loại (G020 BR02/BR03), nút Phân loại, lọc tài khoản × thẻ; phải giữ nguyên chọn tài khoản, đổi tài khoản khi đang mở hội thoại (Z05 AC-08), Xóa lọc |
| `cross-service-e2e` | Không | Một module Zalo Chat web; chấm trạng thái lấy từ trạng thái liên kết đã có, không có contract mới |
| `multi-tenant-isolation` | Không (ghi nhận) | Không có yêu cầu tenant mới; "toàn bộ tài khoản đã liên kết" ở mức workspace. Vẫn thêm 1 case: từ khóa trùng tên tài khoản của **workspace khác** không ra kết quả (nằm trong nhóm security) |
| `flaky-risk` | **Có** | Real time theo từng phím, đổi từ khóa liên tiếp (AC-08, BR-05 "kết quả cũ không ghi đè" = race), gõ Telex/VNI, trạng thái chấm đổi theo kết nối thật |
| `no-ac-source` | Không | Đủ BR/AC |

**Số flag (ngoài no-ac-source): 3** (`security-test`, `regression-scope`, `flaky-risk`).
**Hard gate:** theo đúng chữ RISK_LANES ("đổi permission / cross-tenant rule / auth flow") thì **không châm** → lane theo số flag = `normal`. **Đề xuất nâng `high-risk` (hard gate `security-test`) theo tiền lệ Z05** vì (a) cùng control Z05 đã gate, (b) BR-01 thiếu ràng buộc quyền (Q-01). Đây là **điểm biên cần Hồng quyết** — xem §9.

**Lane đề xuất = `high-risk`** → status `high-risk-pending-confirmation` (parent dừng hỏi Hồng xác nhận scope; theo quyết định 30/10 gate high-risk chọn tiếp Phase 2–3 shift-left, case phụ thuộc Q ghi `Chờ Q-nn`). Không có mâu thuẫn claim ↔ nội dung (không có FEAT claim).

### Test depth (B4)
Lane high-risk: Happy / Edge / Error phủ **đủ AC-01…AC-08 + BR-01…BR-08** + nhóm **security** (mô tả bằng lời) + **exploratory** (charter) + **a11y** (nhẹ, nhóm B) + **regression** (thiết kế sẵn để automate; automation chưa cấu hình → chỉ design) + confirm scope với Hồng.
Nếu Hồng chọn `normal`: bỏ charter exploratory + a11y; giữ 3-4 case security trong nhóm A/B (BR-01 ZTB:65 vẫn phải được kiểm quyền).

### Recommended test types (B5)
- `acceptance` — luôn (8 AC + BR không AC).
- `system` — stateful: mở → tìm → sửa / xóa → chọn / ra ngoài → mở lại; ghép với thẻ đang chọn và hội thoại đang mở.
- `e2e` — UI flow FE ↔ BE: chọn tài khoản → danh sách hội thoại lọc đúng tài khoản + thẻ; chấm khớp trạng thái liên kết thật (ngắt / kết nối lại).
- `regression` — `regression-scope` + high-risk: Z05 (chọn / đổi tài khoản, Xóa lọc, nút Phân loại), ô Tìm thẻ độc lập, G020 danh sách thẻ theo tài khoản.
- `exploratory` — high-risk + `flaky-risk`: gõ / xóa dồn dập, Telex, dán, đổi tab giữa chừng.
- `a11y` — bắt buộc ở high-risk có UI: bàn phím trong bộ chọn, focus ô tìm, chấm chỉ phân biệt bằng màu (nhóm B).
- `perf-smoke` — `flaky-risk` async: danh sách tài khoản dài (≥ 50-100) gõ real time; chỉ smoke, không ngưỡng ms (GA-07).
- Không recommend unit / integration / contract (của dev).

### Suggested skills (B6)
`qa-test-design` (equivalence / boundary cho ngưỡng 2 ký tự, decision-table cho chuẩn hóa từ khóa × dấu × khoảng trắng, state-transition mở/đóng) · `qa-test-types` · `qa-e2e-playwright` (UI, a11y, race gõ nhanh) · `qa-api-test` (kiểm quyền ở API danh sách tài khoản — mô tả bằng lời) · `qa-test-data` (tài khoản nhiều tên có dấu / trùng cụm, tài khoản ngắt kết nối, nhân sự bị giới hạn quyền, workspace thứ hai) · `qa-defect` · `qa-exit-criteria`. **Không nạp `qa-testcase-mobile`** (brief §5).

## 4. Câu hỏi cần BA (Q-01…Q-12)

Phân loại: **Chặn cục bộ** = một nhóm case chưa khẳng định được → viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". **Không chặn** = xử lý bằng giả định GA. **Không có Q chặn toàn cục** (Q-10 được xử lý bằng GA-04, vì tài liệu + G020:244 đã chỉ cùng một popup).

| Q | Câu hỏi | Căn cứ | Chặn? | Case bị ảnh hưởng | Xử lý tạm |
|---|---|---|---|---|---|
| **Q-01** | **Quyền xem tài khoản:** "toàn bộ tài khoản Zalo đã liên kết" (BR-01) có nghĩa **toàn bộ trong quyền xem của user** (như G020:85 "chỉ liệt kê tài khoản user có quyền xem", Z05 [BLHT_130]) không? Nhân sự chỉ được phân một phần tài khoản: bộ chọn + kết quả tìm kiếm có tuyệt đối không hiện tài khoản ngoài quyền (kể cả khi từ khóa khớp đúng tên đó)? Admin thấy tất cả? | ZTB:39, :65 · G020:85 · [BLHT_130] `CRNR-BO-LOC-HOI-THOAI.md:193` | **Chặn cục bộ** (nhóm security) | ~4-6 case | GA-01 (hiểu theo G020:85); case security khẳng định theo GA-01, ghi `GA-01` ở Trace; BA trả lời khác → sửa. Hard gate nên không để Expected "trống" |
| Q-02 | Khi **chưa đủ ngưỡng** (`a`, `a@`, `@@`): danh sách tài khoản còn hiển thị bên dưới NOTI-01 hay **chỉ** còn NOTI-01? AC-04[1] viết "chỉ hiển thị…", AC-03[1]-[3] chỉ viết "hiển thị…" | ZTB:55, :68, :84-85 | Không chặn | ~5 case | GA-03: chỉ NOTI-01 (theo UF-01 bước 2 + AC-04[1]) |
| Q-03 | **"Thứ tự hiện tại"** (BR-01) cụ thể là thứ tự nào (theo tên / thời điểm liên kết / trạng thái)? Có đưa tài khoản đang chọn lên đầu không? Tài khoản ngắt kết nối nằm xen kẽ hay cuối? | ZTB:65, :86 | Không chặn | ~4 case | GA-05: thứ tự quan sát khi mở lần đầu; kiểm tương đối trước/sau tìm; seed đặt tên + thứ tự cụ thể |
| Q-04 | **"Không phân biệt dấu"** có hai chiều không (từ khóa có dấu khác vẫn khớp, vd `hằng` ↔ "Hàng")? Có gồm `đ`/`Đ` ≡ `d`/`D`? AC-02 chỉ có chiều không dấu → có dấu. **Cùng điểm đang gửi BA ở Z12** (ZLK:53) | ZTB:67 · ZLK:53 · `INTAKE-NR-TK-LIEN-KET.md:159, :181` | Không chặn | ~4 case | GA-02: thống nhất cách hiểu với Z12 (hai chiều + `đ ≡ d`); một câu trả lời BA áp cho cả hai feature |
| **Q-05** | **Thứ tự xử lý khoảng trắng và ký tự đặc biệt:** `MIEN @ BAC` (ký tự đặc biệt **giữa hai từ**) sau khi bỏ `@` thành hai khoảng trắng liên tiếp — có gộp lại một khoảng trắng để khớp "Miền Bắc" không? Dấu câu trong **tên** tài khoản ("Demo-An", "A.B", emoji, tên chỉ gồm dấu) có bị bỏ qua khi so khớp không (BR-03 chỉ nói "bỏ qua" khi so khớp từ khóa với tên)? Từ khóa `demoan` (không khoảng trắng) có khớp "Demo An" không? **(mở rộng 21/12 sau Phase 3)** Dấu câu **giữa hai chữ** của từ khóa (`a.n`): không tính vào ngưỡng (đủ 2 chữ → có kết quả) nhưng bỏ `.` thành `an` hay thay bằng khoảng trắng thành `a n` (tập kết quả khác nhau) — case [TKBL_037] | ZTB:67-68 · khác Z12 GA-05 (`INTAKE-NR-TK-LIEN-KET.md:182`: ký tự đặc biệt khớp nguyên văn) | **Chặn cục bộ** | ~3-4 case (biên chuẩn hóa) | Phần khớp theo AC-02 (`b@a` → `ba`) khẳng định bình thường; các tổ hợp trên `Chờ Q-05`, không tính phủ |
| Q-06 | **"2 ký tự chữ, số"**: chữ ngoài Latin (CJK, Cyrillic), emoji, chữ số full-width có tính là chữ/số không? Chữ có dấu tổ hợp (Telex đang gõ dở) tính 1 ký tự? | ZTB:68 | Không chặn | ~2 case (exploratory) | Chỉ khẳng định với chữ Latin + số; còn lại ĐO & GHI |
| Q-07 | Khi **đang tìm**, dòng tài khoản đang áp dụng (A) vẫn được đánh dấu nếu có trong kết quả? Chọn lại **chính giá trị đang áp dụng** có tính là thay đổi (đóng bộ chọn, danh sách hội thoại có tải lại / về đầu không)? BR-02 chỉ nói đánh dấu "mỗi lần mở" | ZTB:66, :70, :87 · Z05 Q-13 (`INTAKE-CRNR-BO-LOC-HOI-THOAI.md:258`) | Không chặn | ~3 case | Nhóm B ĐO & GHI; không khẳng định ngoài chữ BR-02 |
| Q-08 | **Chấm trạng thái**: (a) tài khoản ở trạng thái trung gian (đang kết nối lại, cần đăng nhập lại, lỗi phiên) hiện chấm gì? (b) trạng thái đổi khi bộ chọn **đang mở** thì chấm cập nhật real time hay chỉ lần mở sau? (c) có tooltip / nhãn chữ cho chấm (người mù màu)? (d) tài khoản đã **xóa liên kết (DELETED)** ẩn như G020:185 / G010? | ZTB:46 · G020:36, :158, :185, :200 | Không chặn | ~5 case | GA-06: chỉ kiểm hai trạng thái xanh / đỏ; (a)(b)(c) nhóm B ĐO & GHI; (d) theo G020:185 nhóm B |
| Q-09 | **Tương tác bộ chọn** (tài liệu chỉ nêu bấm ra ngoài): Esc có đóng không? Điều khiển bàn phím (Tab / mũi tên / Enter chọn dòng)? Mở bộ chọn có tự đưa con trỏ vào ô tìm không? Ô tìm có nút xóa nhanh (×) không? Dán chuỗi dài / giới hạn độ dài? | ZTB:59 · Z05 Q-08 (`INTAKE-CRNR-BO-LOC-HOI-THOAI.md:159`) · Z12 GA-09 (`INTAKE-NR-TK-LIEN-KET.md:186`) | Không chặn | ~6 case nhóm B (a11y) | Nhóm B ĐO & GHI, "KHÔNG tính phủ"; không viết case nút × (như Z12 GA-09) |
| Q-10 | Xác nhận **"bộ chọn tài khoản của bộ lọc hội thoại" = ô Tài khoản trong popup Phân loại (Z05)** và tên màn đúng chữ "Lọc hội thoại theo thẻ"/"Phân loại"? Sau khi chọn tài khoản, **chỉ** danh sách xổ xuống đóng (popup còn mở để chọn thẻ) hay đóng cả popup? ZTB:57 "Đóng bộ chọn" | ZTB:13, :57 · G020:244-259 · ZBL:46 | Không chặn (GA-04) | Mọi case (đường dẫn mở) + ~3 case luồng chọn | GA-04; sai đường dẫn chỉ cần sửa Precondition / bước 1 |
| **Q-11** | **Thẻ đang chọn khi đổi sang tài khoản khác bằng tìm kiếm:** BR-06 / UF-01 bước 3: "lọc… cùng các thẻ đang chọn". G020 BR03 (`:177`): chọn một tài khoản thì danh sách thẻ **chỉ còn thẻ thuộc tài khoản đó**. Thẻ đang chọn không thuộc tài khoản mới: còn áp dụng, bị bỏ, hay ẩn? (thẻ dùng chung xuyên tài khoản theo G004 BR12 thì không xung đột) | ZTB:57, :70 · G020:177, :185 · Z05 [BLHT_025] `CRNR-BO-LOC-HOI-THOAI.md:61` | **Chặn cục bộ** | ~2-3 case | Dùng thẻ **dùng chung** (vd "VIP" theo seed Z05) cho case chính; case thẻ riêng tài khoản `Chờ Q-11` |
| Q-12 | (a) Cập nhật real time có debounce / độ trễ tối đa? (b) Khi đổi từ khóa, vị trí cuộn danh sách về đầu không? (c) **Hỏi Dev:** dựng được độ trễ / thứ tự phản hồi để tái hiện AC-08 ("kết quả trước không ghi đè") không? Tài khoản có nhiều (≥ 100) để kiểm cuộn / hiệu năng? | ZTB:34, :69, :89 · Z05 Q-10 (`INTAKE-CRNR-BO-LOC-HOI-THOAI.md:161`) | Không chặn | ~5 case | GA-07 (không đo ms); AC-08 chạy khi dựng được độ trễ, nếu chưa thì exploratory + `Chờ Q-12` |

**Bổ sung sau Phase 2–3 (21/12/2026, mới — nhóm B ĐO & GHI, không chặn):**

| Q | Câu hỏi | Căn cứ | Chặn? | Case bị ảnh hưởng | Xử lý tạm |
|---|---|---|---|---|---|
| Q-13 | **Hai tài khoản trùng tên hiển thị:** BR-05 "mỗi tài khoản khớp một dòng" → 2 dòng giống hệt? Phân biệt bằng gì? Đánh dấu giá trị đang áp dụng có đánh dấu cả hai? | ZTB:69, :66 | Không chặn | [TKBL_085] | ĐO & GHI, không seed tên trùng ở seed chính (dựng tạm, TP §3.2) |
| Q-14 | **Ô trigger** (giá trị đang chọn, vd "Tài khoản Demo A ▴") có hiện chấm không? Ảnh minh hoạ không có chấm ở trigger; NR-02 / BR-08 chỉ nêu dòng danh sách + kết quả tìm | ZTB:22, :46, ảnh | Không chặn | [TKBL_074] | ĐO & GHI |
| **Q-15** | **"Bấm ra ngoài" (UF-01 bước 3b) trúng control khác trong cùng popup Phân loại** (ô chọn thẻ, ô "Tìm thẻ…"): chỉ đóng bộ chọn tài khoản, hay đồng thời thực hiện thao tác của control đó (chọn thẻ)? (mã tạm Q-P2-01 ở part) | ZTB:59 | Không chặn | [TKBL_086] | ĐO & GHI, "KHÔNG tính phủ"; case bấm ra ngoài khác chọn vùng ngoài popup / khung chat |

**Tổng: 15 Q — 3 chặn cục bộ (Q-01, Q-05, Q-11), 12 không chặn (9 ban đầu + Q-13, Q-14, Q-15), 0 chặn toàn cục.** Thực tế Phase 3: 8 case `Chờ Q-nn` (Q-05 ×4, Q-11 ×2, Q-12 ×2) + 18 case nhóm B ĐO & GHI.

## 5. Giả định đề xuất (GA-01…GA-07)

> **ĐÃ DUYỆT 21/12/2026** (Hồng, brief `wiki/qa/features/OUTLINE-2112/_brief-orchestrator.md` §5 mục 2: GA-01…GA-07). Case dựa trên GA ghi `GA-nn` ở cột Trace (sau BR/AC); Expected viết theo GA như kết quả khẳng định. Q liên quan vẫn gửi BA — BA trả lời khác thì sửa.

| GA | Giả định | Dùng cho |
|---|---|---|
| **GA-01** | "Toàn bộ tài khoản đã liên kết" (BR-01) = **toàn bộ tài khoản trong quyền xem của user** (G020:85; ZTB:39 "áp dụng logic hiện tại"; Z05 [BLHT_130]). Nhân sự giới hạn quyền (U-NV theo seed Z05: quyền TK-LA / MA / BG, không TK-HV) không thấy tài khoản ngoài quyền trong danh sách **và** trong kết quả tìm, kể cả khi từ khóa khớp đúng tên | Q-01; BR-01, security |
| **GA-02** | "Không phân biệt dấu" hiểu **hai chiều** và gồm `đ ≡ d` — **thống nhất với Z12** (`INTAKE-NR-TK-LIEN-KET.md:181`, TP Z12 §3.1; Hồng giữ mặc định, đang gửi BA). Có câu trả lời BA thì sửa cả hai feature | Q-04; BR-03 |
| **GA-03** | Chưa đủ ngưỡng: hiện **chỉ** NOTI-01 (không dòng tài khoản nào), như AC-04[1]; áp cả `a`, `a@`, `@@`, và `a` kèm khoảng trắng | Q-02; AC-03, BR-04, NOTI-01 |
| **GA-04** | Bộ chọn = ô **Tài khoản** trong popup **Phân loại** (Z05). Đường dẫn: Zalo Chat → Hội thoại → bấm **Phân loại ▾** → bấm ô Tài khoản. "Đóng bộ chọn" (ZTB:57-59) = đóng danh sách xổ xuống của ô Tài khoản; popup Phân loại còn mở hay đóng thì ghi quan sát vào Actual, không khẳng định | Q-10; mọi case |
| **GA-05** | "Thứ tự hiện tại" = thứ tự quan sát khi mở bộ chọn lần đầu (ô trống). Seed đặt thứ tự + tên cụ thể ngay trong TP; kết quả tìm giữ thứ tự tương đối đó (AC-05, BR-01) | Q-03; AC-05, BR-01 |
| **GA-06** | Chấm: xanh = đang kết nối, đỏ = ngắt kết nối (ZTB:46); chỉ kiểm hai trạng thái này, nhận biết bằng quan sát màu (xanh/đỏ phân biệt được), không đo mã màu. Dựng tài khoản ngắt kết nối thật (như Z12: QR thật/mock — thiếu → Blocked môi trường) | Q-08; BR-08, AC-05 |
| **GA-07** | "Real time" = kết quả tự cập nhật theo nội dung ô, không cần Enter; chờ kết quả **ổn định sau khi dừng gõ**, không assert số ms, không assert hiệu năng (như Z12 GA-03). Đo "đồng thời" bằng quan sát liên tục, không chuyển tab | Q-12; NR-01, BR-05, AC-08 |

> **Lưu ý cho planner (dữ liệu seed):** tên mẫu trong tài liệu ("Demo A", "Demo An", "Demo Tú", "Demo Miền Bắc") khớp chéo — `demo` khớp mọi "Demo …"; `an` còn khớp mọi tên chứa "khoản" nếu đặt "Tài khoản Demo …" như ảnh (k-h-o-**an**); `tu` có thể khớp "Tuấn…". Seed phải kiểm tập khớp chuẩn bằng script trước khi chốt Expected (bài học Z12). Ảnh dùng "Tài khoản Demo A/B/C" (3 dòng, A chọn) — chỉ làm minh hoạ UI.

## 6. Ảnh hưởng chéo (rà chéo theo brief §3)

Chỉ báo, **không sửa** case / tài liệu của feature khác. Đã đọc: INTAKE + TP Z05, grep `CRNR-BO-LOC-HOI-THOAI.md`, INTAKE + case Z12, G020.

### 6.1 Z05 — CRNR-BO-LOC-HOI-THOAI (BLHT) — ảnh hưởng chính

| # | Chỗ | `file:dòng` | N2 lật / bổ sung / trả lời |
|---|---|---|---|
| 1 | **Control chính bị đổi** | `wiki/qa/test-plans/TP-CRNR-BO-LOC-HOI-THOAI.md:74` ("dropdown tài khoản trong Phân loại": TK-LA, TK-MA, TK-HV, TK-BG); `INTAKE-CRNR-BO-LOC-HOI-THOAI.md:45` (CR-01 nút Phân loại → popup lọc hiện tại) | N2 **bổ sung ô tìm kiếm + chấm trạng thái** cho đúng ô Tài khoản này. Bước "mở ô Tài khoản → chọn Lan Anh / Minh Anh…" của Z05 **vẫn chạy** (chỉ thêm ô tìm + chấm), nhưng Expected nào mô tả "danh sách ô Tài khoản gồm đúng N dòng" phải rà lại khi N2 lên build |
| 2 | **Case Z05 dùng ô Tài khoản** (BR-03, AC-03) | `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md:59` (nhóm BR-03), `:61` [BLHT_025], `:81` [BLHT_044], `:90` [BLHT_052], `:95` [BLHT_057] (bước 1 "ở ô Tài khoản…") | Chỉ báo: điều hướng bước giữ; thêm chấm sau tên — Expected Z05 không nhắc chấm nên không mâu thuẫn |
| 3 | **Case Z05 đổi tài khoản khi đang mở hội thoại** (AC-08) | `CRNR-BO-LOC-HOI-THOAI.md:108-111` (nhóm "Đổi tài khoản Zalo trong Phân loại khi đang mở hội thoại"), `:211` [BLHT_146] | Cơ chế chọn tài khoản qua tìm kiếm (N2 AC-07) dẫn tới cùng kết quả lọc; Z05 [AC-08] không cần sửa, nhưng cần 1 case N2 chéo "tìm → chọn → hội thoại đang mở được giữ" (thuộc TKBL) |
| 4 | **Quyền / security** | `TP-CRNR-BO-LOC-HOI-THOAI.md:158` (U-NV chỉ liệt kê TK-LA, TK-MA, TK-BG; **không** TK-HV), `:331` (dropdown tài khoản = nhóm B Ưu tiên Cao); `CRNR-BO-LOC-HOI-THOAI.md:193` [BLHT_130] | **Không bị lật nhưng bị thử thách:** ZTB:65 "toàn bộ tài khoản đã liên kết" không nhắc quyền → Q-01 / GA-01. Nếu BA trả lời "toàn bộ, không giới hạn quyền" thì [BLHT_130] + TP:158 sai; nếu giữ quyền thì N2 cần case tìm không lộ (đã có trong TKBL) |
| 5 | **Q đang mở của Z05** | `INTAKE-CRNR-BO-LOC-HOI-THOAI.md:154` (Q-03 Xóa lọc có reset tài khoản?), `:159` (Q-08 tương tác dropdown), `:160` (Q-09 tài khoản bị xóa liên kết khi đang mở) | **N2 không trả lời trọn vẹn câu nào.** Q-03: N2 AC-07[2] chỉ nói chọn "Tất cả tài khoản" → lọc theo thẻ trên tất cả tài khoản, không nói Xóa lọc → **vẫn mở**. Q-08: N2 UF-01 bước 3b (ZTB:59) **trả lời một phần** — bấm ra ngoài đóng bộ chọn **tài khoản** và giữ giá trị cũ; Esc / bàn phím vẫn mở (dropdown lọc nhanh vẫn mở). Q-09: N2 BR-01 xác nhận tài khoản **ngắt kết nối vẫn hiển thị và có trong danh sách** (khớp G020:185 DISCONNECTED giữ); **DELETED** vẫn mở (Q-08d TKBL) |
| 6 | **Q-07 Z05 (spec cũ chưa cập nhật)** | `INTAKE-CRNR-BO-LOC-HOI-THOAI.md:158` | G020 mockup popup (`G020:244-259`) **không có** ô tìm kiếm tài khoản và không có chấm → spec G020 **chưa cập nhật** (đúng quy tắc "chưa cập nhật, không phải thiếu file"); dùng N2 làm nguồn đúng |
| 7 | **Chữ "Tất cả tài khoản"** | `TP-CRNR-BO-LOC-HOI-THOAI.md:74` & case `:189` [BLHT_127] | Khớp nhãn N2 (ZTB:54, :66). Không mâu thuẫn |

**Logic cũ bị lật:** không có logic Z05 bị lật trực tiếp; N2 là phần **bổ sung** cho control đã có. Điểm duy nhất có nguy cơ lật: phạm vi danh sách theo quyền (Q-01).

### 6.2 Z12 — NR-TK-LIEN-KET (TKLK)

| # | Chỗ | `file:dòng` | Ảnh hưởng |
|---|---|---|---|
| 8 | **"Không phân biệt dấu" hai chiều — điểm đang gửi BA** | `wiki/qa/test-cases/NR-TK-LIEN-KET.md:36-37` [TKLK_007], [TKLK_008]; `:123` [TKLK_082]; `:253` (Quy ước 11); `wiki/qa/test-plans/TP-NR-TK-LIEN-KET.md:246, :266`; `wiki/qa/reviews/REVIEW-NR-TK-LIEN-KET.md:64` | N2 BR-03 (ZTB:67) **cùng cụm chữ** "không phân biệt chữ hoa, chữ thường và dấu tiếng Việt" → **không trả lời** điểm đang gửi BA, kế thừa cùng trạng thái chưa chốt (GA-02 / Q-04). Một câu trả lời BA phải áp cho cả Z12 và N2 |
| 9 | **Hai ô "Tìm kiếm tài khoản" cùng placeholder nhưng quy tắc khác nhau** | `ZLK:53` (≥ 2 ký tự sau trim, **không** bỏ qua dấu câu), `ZLK:62, :66` (NOTI-01 Z12 = "Nhập từ 2 ký tự để tìm kiếm"), `ZLK:68` (NOTI-03 = "Không có tài khoản hợp lệ"); `INTAKE-NR-TK-LIEN-KET.md:39, :49, :51, :182` | Cùng placeholder "Tìm kiếm tài khoản", cùng chữ "Không có tài khoản hợp lệ", nhưng: N2 **bỏ qua dấu câu**, ngưỡng **2 ký tự chữ/số**, **chưa đủ ngưỡng → "Không có tài khoản hợp lệ"** (không phải "Nhập từ 2 ký tự…"), **không tìm SĐT**; Z12 **khớp nguyên văn ký tự đặc biệt** (GA-05), tìm cả SĐT. Khác biệt này do hai tài liệu viết riêng → hỏi BA xác nhận có chủ ý (Q-05). Không sửa case Z12 |
| 10 | **"Thứ tự hiện tại" + quyền xem** | `INTAKE-NR-TK-LIEN-KET.md:73, :178, :185` (GA-01 quyền, GA-08 thứ tự) | N2 BR-01 dùng cụm "giữ thứ tự hiện tại" y hệt; Z12 có GA-01 "quyền xem = tập tài khoản nhìn thấy khi chưa tìm" → dùng làm mẫu cho GA-01 / GA-05 của N2 |
| 11 | **Dữ liệu seed trùng** | `wiki/qa/test-plans/TP-NR-TK-LIEN-KET.md` (seed tài khoản §3) | Nếu hai feature chạy trên cùng workspace test, tên tài khoản seed của TKLK có thể làm kết quả tìm của TKBL khớp thêm dòng → planner TKBL đặt tiền tố tên riêng và kiểm tập khớp bằng script |

### 6.3 G020 và tài liệu khác

| # | Chỗ | `file:dòng` | Ảnh hưởng |
|---|---|---|---|
| 12 | G020 ô Tài khoản = danh sách có quyền | `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md:85, :176-177` | Căn cứ GA-01 (chỉ liệt kê tài khoản có quyền); BR03 "chọn 1 tài khoản → danh sách thẻ chỉ còn thẻ thuộc tài khoản" ↔ N2 BR-06 "thẻ đang chọn tiếp tục áp dụng" → **Q-11** |
| 13 | G020 mockup popup | `G020:244-259` | Không có ô tìm / chấm → N2 bổ sung; G020 chưa cập nhật (Q-10) |
| 14 | G020 / G010 vòng đời tài khoản | `G020:36, :158 (E04), :185 (BR11), :200` | DISCONNECTED **giữ hiển thị** (khớp N2 BR-01 "gồm cả ngắt kết nối"); DELETED **ẩn** → Q-08d; E04 "tự bỏ lọc" giao với việc chọn tài khoản vừa bị xóa khi bộ chọn đang mở (nhóm B) |
| 15 | Z05 ảnh bố cục mới | `tailieu/outline-2026-12-17/anh/Z05-bo-loc-2.png` (nút Phân loại ▾) | Điểm vào bộ chọn của N2; N2 ảnh `N2-bo-chon-tai-khoan.png` thể hiện popup mở sẵn |
| 16 | Test case hiện có khác kiểm ô Tài khoản | grep "Tìm kiếm tài khoản" / "ô Tài khoản" trong `wiki/qa/test-cases/` (trừ danh sách cấm) | Chỉ Z05 (BLHT) và Z12 (TKLK) liên quan; không phát hiện case feature khác bị N2 lật |

## 7. Ước lượng số case và chia part

Ước theo trục BR/AC, mỗi case có lý do riêng (không độn):

| Nhóm | BR / AC | Ước case |
|---|---|---|
| Thành phần UI: ô tìm (vị trí trên "Tất cả tài khoản", placeholder, icon, mặc định trống, không bắt buộc), chấm xanh/đỏ, căn phải, "Tất cả" không chấm, chấm ở cả kết quả tìm | BR-07, BR-08, NR-02, AC-05 | 10-12 |
| Mở bộ chọn / khôi phục / đánh dấu giá trị đang áp dụng / cuộn / TK ngắt kết nối có trong danh sách | BR-01, BR-02, AC-01 | 10-12 |
| So khớp tên: trim, gộp khoảng trắng, hoa-thường, dấu, dấu câu, khớp đầu/giữa/cuối, đảo thứ tự không khớp, không liền nhau, dòng chưa cuộn tới | BR-03, NR-01, AC-02 | 16-20 |
| Ngưỡng 2 ký tự + NOTI-01 (biên `a`, `a@`, `@@`, `an`, 2 ký tự cách nhau, toàn khoảng trắng, chữ số) | BR-04, NOTI-01, AC-03 | 10-12 |
| Cập nhật kết quả: không khớp, xóa hết, toàn khoảng trắng, thứ tự giữ, đổi từ khóa liên tiếp, kết quả cũ không ghi đè, real time | BR-05, AC-04, AC-05, AC-08 | 12-15 |
| Áp dụng lựa chọn: chọn từ kết quả, "Tất cả tài khoản", bấm ra ngoài, mở lại, còn 1 kết quả vẫn chờ, thẻ đang chọn, hội thoại đang mở, chọn TK ngắt kết nối | BR-06, AC-06, AC-07, UF-01 | 12-15 |
| **Security** (hard gate; lời, không payload): nhân sự giới hạn quyền không thấy TK ngoài quyền (danh sách + tìm + tên khớp đúng), chọn TK ngoài quyền bằng sửa tham số request, tên trùng workspace khác, đổi user trong cùng trình duyệt, tải lại | BR-01 (GA-01) | 8-10 |
| Regression Z05 / G020: ô Tìm thẻ độc lập, danh sách thẻ theo tài khoản, Xóa lọc, nút Phân loại, đổi tài khoản khi đang mở hội thoại | — (liên quan) | 6-8 |
| Phủ định ngoài phạm vi: không tìm theo SĐT, không có lọc theo trạng thái | ZTB:26-27 | 2 |
| a11y + exploratory + perf-smoke: bàn phím, focus, chấm chỉ bằng màu, Telex/dán, gõ-xóa dồn dập, danh sách ≥ 100 tài khoản | flaky-risk | 8-10 |

**Tổng ước: 95-120 case (điểm giữa ~108)**, gồm ~9-14 case `Chờ Q` / ĐO & GHI (Q-01, Q-05, Q-11) và ~22-28 case nhóm B (security ngoài chữ BR, a11y, exploratory, regression, perf-smoke).

**Chia part: CÓ — 2 part (trần ~60/part, mỗi part ~50-58 case):**

| Part | Nội dung | Ước case |
|---|---|---|
| P1 | Thành phần UI + mở/khôi phục + so khớp + ngưỡng (BR-07, BR-08, BR-01, BR-02, BR-03, BR-04, NOTI-01; AC-01, AC-02, AC-03, một phần AC-05) | ~52-56 |
| P2 | Cập nhật kết quả + áp dụng lựa chọn + security + regression Z05/G020 + phủ định + a11y/exploratory/perf-smoke (BR-05, BR-06, BR-01 quyền; AC-04, AC-05 vế thứ tự, AC-06, AC-07, AC-08) | ~52-58 |

(Nếu Hồng chọn `normal`: bỏ charter exploratory + a11y → ~85-100 case, vẫn 2 part.)

## 8. Kết quả phân loại (output cho parent)

```yaml
status: high-risk-confirmed   # Hồng xác nhận 21/12/2026 (trước đó: high-risk-pending-confirmation)
featureId: "NR-TIM-TK-BO-LOC"
lane: high-risk   # nâng từ normal (3 flag, 0 gate theo chữ RISK_LANES) theo tiền lệ Z05 — ĐÃ XÁC NHẬN 21/12
flags: [security-test, regression-scope, flaky-risk]
hardGatesTriggered: [security-test]   # Hồng xác nhận 21/12; BR-01 không nhắc quyền xem (Q-01 → GA-01 đã duyệt)
testDepth: "Happy/Edge/Error đủ AC-01…AC-08 + BR-01…BR-08 + security (lời, không payload) + exploratory + a11y nhẹ + regression (design, automation chưa cấu hình) + confirm scope"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Thêm ô tìm + chấm trạng thái cho đúng ô Tài khoản trong popup Phân loại của Z05 (Z05 đã high-risk hard gate security-test). Không đổi permission (ZTB:39) nhưng BR-01 'toàn bộ tài khoản đã liên kết' không nhắc quyền xem, trong khi G020:85 quy định chỉ liệt kê tài khoản có quyền → nguy cơ lộ tên tài khoản ngoài quyền qua tìm. 3 flag (normal theo số đếm), nâng high-risk theo tiền lệ Z05."
nextAction:
  - "[ĐÃ XONG 21/12] Hồng chốt: giữ high-risk (security-test), duyệt GA-01…GA-07, shift-left Phase 2–3 → TP-NR-TIM-TK-BO-LOC.md đã tạo"
  - "Q-01, Q-05, Q-11 chặn cục bộ; 9 Q không chặn; 0 chặn toàn cục — gửi BA song song (Q-04 gộp với câu hỏi dấu đang gửi cho Z12)"
  - "Sau xác nhận → qa-test-planner (Phase 2) dùng mã NR-01/02, BR-01…BR-08, NOTI-01, AC-01…AC-08, GA-01…GA-07; mã case TKBL, 2 part"
```

## 9. Điểm cần Hồng quyết — ĐÃ CHỐT 21/12/2026 (mục 1, 2); mục 3, 4 còn mở

> Trạng thái: (1) lane **high-risk** giữ nguyên, (2) **GA-01…GA-07 đã duyệt**. (3) gửi BA gộp và (4) dữ liệu/môi trường chưa đóng — xem TP §3, §4.1.

1. **Lane: `high-risk` (đề xuất, kế thừa Z05) hay `normal`?** Theo chữ RISK_LANES là normal (3 flag, không đổi permission); nâng vì cùng control đã gate ở Z05 và BR-01 thiếu ràng buộc quyền. Z12 (tìm kiếm tài khoản liên kết, ZLK:52 có "quyền xem") được giữ normal — N2 khác ở chỗ không nêu quyền.
2. **Duyệt GA-01…GA-07** (đặc biệt GA-01 quyền xem, GA-02 dấu hai chiều thống nhất Z12).
3. **Gửi BA gộp:** Q-04 (dấu hai chiều) cùng câu đang gửi cho Z12; Q-05 + mục 6.2 #9 (hai ô "Tìm kiếm tài khoản" khác quy tắc: dấu câu, ngưỡng, chữ NOTI, SĐT).
4. Dữ liệu: cần tài khoản **ngắt kết nối thật**, nhân sự **giới hạn quyền** (dùng U-NV "Ngô Thu Hà" của Z05) và workspace thứ hai để kiểm tên trùng — môi trường có sẵn không (thiếu → Blocked môi trường, không bỏ vì hard gate).

## 10. Lịch sử

- 21/12/2026 tạo intake (Phase 1, qa-intake-classifier), run OUTLINE-2112, N2.
- 21/12/2026 (Phase 2, qa-test-planner): Hồng xác nhận lane high-risk (hard gate security-test) + duyệt GA-01…GA-07 → status `high-risk-confirmed`; tạo `wiki/qa/test-plans/TP-NR-TIM-TK-BO-LOC.md`. Q mới Q-13 (tên trùng), Q-14 (chấm ở trigger) ghi ở TP §5.6 (tiếp sau Q-12).
- 21/12/2026 đồng bộ sau gộp + review loop 0 (94.00 pass): file case gộp 90 case (A 72 / B 18, Chờ 8); thêm Q-13, Q-14, Q-15 vào §4 (Q-15 = bấm ra ngoài trúng ô thẻ, [TKBL_086]); mở rộng Q-05 (`a.n`, [TKBL_037]); AC-06 chạy bằng U-NV ([TKBL_047], dựa GA-01 — Q-01 trả lời khác thì mất case phủ AC-06); ID chính theo `_parts-NR-TIM-TK-BO-LOC/ID-MAP.md`.
