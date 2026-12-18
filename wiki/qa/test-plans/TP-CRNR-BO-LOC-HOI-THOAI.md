---
id: TP-CRNR-BO-LOC-HOI-THOAI
feature: CRNR-BO-LOC-HOI-THOAI   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-17
status: Ready (shift-left; Phase 3 xong 18/12 — file case gộp 161 case, review 91.33 pass; chưa thực thi)          # Draft | Ready | Executing | Signed-off
updatedAt: 2026-12-18
lane: high-risk   # nâng từ normal (intake) theo quyết định Hồng 17/12 — brief §7 mục 4–5
caseCode: BLHT
sourcePrefix: ZBL:
---

# TP-CRNR-BO-LOC-HOI-THOAI: Test Plan — Bộ lọc hội thoại Cá nhân + giữ hội thoại đang mở khi lọc (Zalo Chat)

> Test plan cho feature Z05 (CR-NR ZC-022, Approved). Nguồn AC/BR = `wiki/qa/intake/INTAKE-CRNR-BO-LOC-HOI-THOAI.md` §2 (bảng ánh xạ mã ↔ dòng nguồn: CR-01, NR-01, CR-02, BR-01…BR-12, AC-01…AC-21) + tài liệu gốc `tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung bộ lọc hội thoại cá nhân và điều chỉnh hành vi lọc danh sách hội thoại.md` (updatedAt 2026-12-14; trích `ZBL:<dòng>`) + 2 ảnh `tailieu/outline-2026-12-17/anh/Z05-bo-loc-1.png` (hiện trạng) / `Z05-bo-loc-2.png` (bố cục mới: ô Tìm kiếm + Nhắc hẹn + Tạo nhóm ở hàng trên; hàng dưới dropdown "Tất cả ▾" + nút "Phân loại ▾"; menu 5 mục, tick ở Tất cả).
> Brief chung: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (quy ước §4, danh sách cấm §5, quyết định Hồng §7, bài học đợt 1 §8).
> **Lane high-risk — nâng theo quyết định Hồng 17/12 (brief §7 mục 4–5):** intake ghi `normal` (3 flag, 0 hard gate) và nêu điểm biên; Hồng đã chốt coi "Cá nhân / tải thêm không lộ hội thoại ngoài quyền" là hard gate `security-test` → lane `high-risk`. Hệ quả: bắt buộc nhóm **security** + **exploratory** + **confirm scope** (Hồng đã confirm chạy tiếp Phase 2–3 shift-left, giữ nguyên phạm vi, brief §7 mục 1).
> **Duyệt GA:** Hồng đã duyệt toàn bộ GA-01…GA-06 của intake (brief §7 mục 2) → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định. Case phụ thuộc Q chặn: viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ".

## 1. Scope

- **FEAT:** Không có FEAT spine — `CRNR-BO-LOC-HOI-THOAI (Z05)` — (1) gom lọc nhanh Tất cả · Chưa đọc · Cá nhân · Nhóm · Người lạ thành dropdown, đưa Nhắc hẹn / Tạo nhóm lên cạnh ô Tìm kiếm, icon lọc thẻ → nút Phân loại ▾ (CR-01, `ZBL:46`); (2) bộ lọc mới **Cá nhân** = hội thoại 1:1 trong phạm vi quyền xem (NR-01, `ZBL:47`); (3) lọc chỉ cập nhật danh sách bên trái, không tự mở / không tự chuyển hội thoại (CR-02, `ZBL:48`). Chỉ khu vực danh sách hội thoại trên Zalo Chat **web desktop** (`ZBL:29`).
- **In scope (QA black-box)** — test depth high-risk: Happy / Edge / Error phủ đủ AC-01…AC-21 + BR-01…BR-12 + **security** + exploratory (charter) + a11y (nhẹ, nhóm B) + regression + perf-smoke (nhẹ); automation bỏ qua (chưa cấu hình), chỉ design:
  - Bố cục đầu danh sách + hành vi dropdown + nút Phân loại (BR-10; AC-01); thứ tự 5 mục, mặc định Tất cả, tick mục đang chọn, đóng menu khi chọn, chọn lại Tất cả = bỏ lọc nhanh.
  - Phạm vi Cá nhân (BR-01, BR-02; AC-02, AC-19): gồm bạn bè / người chưa kết bạn / đã đọc / chưa đọc; loại nhóm, My Documents, hội thoại ngoài quyền.
  - Kết hợp mục nhanh × tài khoản Zalo × thẻ, quay về Tất cả, Xóa lọc (BR-03; AC-03); regression Chưa đọc / Nhóm / Người lạ "giữ như trước CR".
  - Ghim / thứ tự / tải thêm (BR-04; AC-04); tin mới khi đang lọc Cá nhân (BR-05; AC-05).
  - **Giữ hội thoại đang mở khi lọc** (BR-07, CR-02; AC-06…09, 11, 12, 14, 20): 5 nguồn kích hoạt (chọn mục dropdown, đổi tài khoản, chọn thẻ, bỏ thẻ, Xóa lọc) × (đang mở nhóm / 1:1 / chưa chọn) × (nội dung soạn, tệp đính kèm, vị trí đọc, trạng thái chưa đọc, một kết quả, rỗng, click dòng); "thao tác lọc không đánh dấu đã đọc".
  - Đổi lọc liên tiếp khi đang tải, về đầu danh sách, trạng thái rỗng (BR-06; AC-10, 13, 15).
  - Cập nhật dữ liệu / quyền khi đang mở (BR-08; AC-16, 17); Tìm kiếm độc lập với lọc (BR-09; AC-18); Nhắc hẹn / Tạo nhóm mở hội thoại ngoài bộ lọc (BR-11); tải lại trang (BR-12; AC-21).
  - **Security (hard gate):** mọi mục lọc / Phân loại / tải thêm / tin mới realtime / tìm kiếm / tải lại không lộ hội thoại ngoài quyền (§5.3).
  - Phủ định ngoài phạm vi: không chọn đồng thời nhiều mục dropdown (BR-02 `ZBL:55`) — 1–2 case.
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `ZBL:38-40`, không viết case xác nhận chức năng):** chọn nhiều mục dropdown (chỉ case phủ định); cơ chế tìm kiếm theo bộ lọc danh sách (BR-09 chỉ kiểm "tìm kiếm độc lập với lọc"); bổ sung quyền truy cập hội thoại (không đổi permission — chỉ kiểm không lộ).
- **Giữ nguyên (`ZBL:34`) — chỉ regression, không rà sâu:** nghiệp vụ Nhắc hẹn, Tạo nhóm; điều kiện lọc Tất cả / Chưa đọc / Nhóm / Người lạ / tài khoản / thẻ; thời điểm cập nhật danh sách Chưa đọc; logic tìm kiếm; quyền truy cập.
- **Không viết case (spec cũ chưa cập nhật, Q-07):** hàng folder thẻ (G020 BR05/BR10), nút Kết bạn cạnh ô Tìm kiếm, "Quản lý thẻ" trong Phân loại (G020 BR13 đã bỏ), "Icons bên dưới tab Cá nhân | Nhóm" (G003:410). Chữ khung giữa khi chưa chọn dùng **"Chưa có đoạn hội thoại nào được chọn"** (`ZBL:23`), không dùng "Vui lòng chọn đoạn chat" (G003:64).
- **Out of scope (thuộc feature khác cùng run):** responsive / thu hẹp danh sách (Z01, Z04); tìm nhóm chung theo tên thành viên (Z06); xem trước file (Z11).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-21 mỗi AC ≥ 1 case; BR-10, BR-11 (không có AC riêng) + vế BR không AC (Tất cả bỏ lọc nhanh, regression mục hiện có, "lọc không đánh dấu đã đọc", Chưa đọc cập nhật theo logic hiện tại) → **nhóm A**, Trace ghi BR (brief §4) |
| System / E2E | ✅ | Danh sách ↔ khung chat ↔ API thật: lọc → mở → đổi lọc → tải lại; giữ soạn / tệp / vị trí đọc; tin mới realtime (người gửi thật từ Zalo); đổi thẻ / thu quyền từ phiên khác. `cross-service-e2e` không châm (một module) |
| Regression | ✅ | `regression-scope`: Tất cả / Chưa đọc / Nhóm / Người lạ "như trước CR" (GA-01, GA-03), tìm kiếm, ghim, Nhắc hẹn, Tạo nhóm, tải thêm. Chạy tay (chưa có automation) |
| Exploratory | ✅ | High-risk + `flaky-risk`: 6 charter ngắn EX-1…EX-6 (§5.4); viết thành case nhóm B dạng charter, không phải case chi tiết |
| Accessibility (a11y) | ✅ (nhẹ) | Chỉ dropdown lọc nhanh + nút Phân loại: bàn phím, focus, Esc, đọc mục đang chọn (Q-08, GA-05). Nhóm B, trần dự kiến ~5 case, Note "KHÔNG tính phủ". **Thực tế file case: 10 case** a11y / tương tác dropdown ([BLHT_119]–[BLHT_125], [BLHT_138], [BLHT_140], charter [BLHT_159]) — vượt trần; reviewer đề xuất gộp [119]+[120]+[121] thành 1 case (SF-6) → **chờ Hồng quyết** (gộp làm đổi ID), chưa sửa |
| Perf-smoke | ✅ (nhẹ) | Đổi lọc liên tiếp / tải thêm trên TK-BG (70 hội thoại): không treo, khung chat vẫn gõ được; **không đặt ngưỡng giây** (tài liệu không có) — ghi thời gian đo vào Actual. Thực tế 4 case nhóm B: [BLHT_135], [BLHT_136] (tải thêm), [BLHT_143] (đổi lọc không tải lại lịch sử tin — quan sát Network), [BLHT_154] (đổi lọc dồn dập) |
| Security-test | ✅ (**hard gate**) | Hard gate nâng theo Hồng 17/12: "không lộ hội thoại ngoài quyền" qua Cá nhân, 4 mục khác, Phân loại, tải thêm, realtime, tìm kiếm, tải lại, đổi user, **can thiệp tham số request danh sách / tải thêm (SEC-13, thêm sau review 18/12)**. Mô tả bằng lời, **không payload** (brief §5). Thực tế 22 case (A 13 · B 9 gồm [BLHT_161]) — bảng §5.3 |

## 3. Môi trường + dữ liệu

- **Env:** môi trường `*.gopany.test` có CRM Zalo Chat (không có `.project-config.yml` → tên env cụ thể chốt lúc thực thi). Chạy chính: staging/test `*.gopany.test`; local không áp dụng (cần dữ liệu Zalo thật + realtime). Trình duyệt chính Chrome desktop bản mới, cửa sổ ≥ 1366 px (responsive thuộc Z01/Z04).
- **Điều kiện hệ thống:** 1 workspace; 4 tài khoản Zalo đã liên kết (TK-LA, TK-MA, TK-HV, TK-BG); ≥ 2 phiên đồng thời (2 cửa sổ ẩn danh / 2 trình duyệt / 2 user) cho realtime và đổi quyền; socket hoạt động.
- **S-SEND (cập nhật 18/12 theo file case):** QA có thiết bị / tài khoản Zalo thật đóng vai liên hệ gửi tin, đủ danh sách sau:
  - 1:1 TK-LA: LA-01 "Phạm Quốc Bảo", LA-02 "Đỗ Thùy Chi", **LA-03 "Vũ Hoàng Duy"**, **LA-05 "Trịnh Đức Khải"**, LA-N2 "Hồ Thanh Tùng".
  - 1:1 tài khoản khác: **MA-01 "Đặng Khánh Linh"** (Minh Anh), **HV-01 "Bùi Thế Anh"** (Hải Vy — ngoài quyền U-NV, dùng cho SEC-7), **"Khách BG 035"**, **"Khách BG 050"** (Bích Giang — [BLHT_134] và case tải thêm + tin mới).
  - Thành viên nhóm: 1 thành viên LA-G1 "Nhóm CSKH Miền Nam", 1 thành viên LA-G2 "Nhóm Dự án Alpha", **1 thành viên LA-G3 "Nhóm Kế toán nội bộ"** ([BLHT_054]).
  - **Tài khoản Zalo test "Lâm Gia Phúc"** — người chưa kết bạn nhắn lần đầu cho Lan Anh ([BLHT_056], Q-17): **mỗi Round dùng một tài khoản Zalo mới** chưa từng nhắn / kết bạn với Lan Anh (đặt tên hiển thị "Lâm Gia Phúc"; Round 2/3 cần tài khoản khác cùng tên hoặc ghi tên thật vào Data lần chạy).
- **Công cụ (Entry, §5.1):** (1) **giữ / thả phản hồi API danh sách hội thoại theo từng request** — breakpoint proxy hoặc DevTools chặn rồi thả phản hồi của đúng bộ lọc, ghi HAR làm evidence thứ tự phản hồi (AC-15, Q-10; [BLHT_089]–[BLHT_092]); (2) DevTools throttle "Slow 3G" ([BLHT_134], [BLHT_141]); (3) DevTools Network / HAR / frame WebSocket cho case security ([BLHT_131]–[BLHT_133], [BLHT_161]) và [BLHT_143]; (4) **công cụ gửi lại request đã sửa tham số** (DevTools "Edit and Resend"/copy request, hoặc proxy replay) cho SEC-13 [BLHT_161]; (5) quay màn hình có đồng hồ cho realtime / race.
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua; bước E2E / a11y thiết kế để sau chuyển Playwright (`qa-e2e-playwright` chỉ để thiết kế bước); không dùng REST-assured / Karate. Evidence: ảnh chụp danh sách + khung chat ở bước kiểm Expected; quay màn hình cho realtime / race (AC-05, AC-15).
- **Tenant / workspace:** không bật `multi-tenant-isolation` (intake). "Quyền xem" ở mức user trong cùng workspace (§3.2). Không dùng dữ liệu production thật. Case bảo mật mô tả bằng lời, KHÔNG viết payload nguyên dạng (brief §5).

### 3.1 Seed chính thức (tên cụ thể — writer dùng nguyên văn trong Data/Expected, không placeholder)

**Người dùng Gopany (đăng nhập Zalo Chat web):**

| Mã | Người dùng | Quyền | Dùng cho |
| --- | --- | --- | --- |
| U-ADM | "Quản trị Blht" — Admin / chủ workspace | Thấy **mọi** hội thoại của TK-LA, TK-MA, TK-HV, TK-BG (GA-06; nếu env admin bị giới hạn thì ghi vào Data lần chạy) | Mọi case không cần quyền hạn chế; tránh nhiễu quyền khi kiểm logic lọc |
| U-NV | "Ngô Thu Hà" — nhân viên | Được phân quyền (G002) **TK-LA, TK-MA, TK-BG**; **KHÔNG có TK-HV**; **không có** quyền "Hiển thị hội thoại chưa gắn nhân sự" (G003 BR18) → chỉ thấy hội thoại **được gán cho mình** trong 3 tài khoản đó (G003 BR02/BR18) | Mọi case `security-test` / "hội thoại 1:1 không có quyền xem" (AC-02, AC-17) / tải thêm không lộ |
| U-NV2 | "Hoàng Minh Đức" — nhân viên | Người được gán cho các hội thoại "người khác" của U-NV; chỉ cần có tên trong dữ liệu gán, đăng nhập khi cần phiên thứ 2 | Dữ liệu gán chéo |

**Tài khoản Zalo liên kết (dropdown tài khoản trong Phân loại):** **TK-LA "Lan Anh"**, **TK-MA "Minh Anh"**, **TK-HV "Hải Vy"** (U-NV không thấy), **TK-BG "Bích Giang"** (dữ liệu lớn).

**Thẻ (dùng chung toàn workspace, G004):** **"VIP"**, **"Khách mới"**, **"Đối tác"**.

**Hội thoại TK-LA "Lan Anh".** BF = bạn bè; CKB = chưa kết bạn. "Tin cuối" = thời điểm tin nhắn cuối (cố định bằng timestamp lúc seed; thứ tự hiển thị mặc định = tin cuối mới → cũ khi **không ghim**).

| Mã | Tên hiển thị | Loại | Đọc | Thẻ | Gán cho | Tin cuối (cách thời điểm seed) |
| --- | --- | --- | --- | --- | --- | --- |
| LA-G4 | "Nhóm Khách VIP Hà Nội" | Nhóm | **Chưa đọc** (1) | Khách mới | Ngô Thu Hà | 5 phút |
| LA-02 | "Đỗ Thùy Chi" | 1:1 BF | **Chưa đọc** (2) | VIP | Hoàng Minh Đức | 12 phút |
| LA-G2 | "Nhóm Dự án Alpha" | Nhóm | Đã đọc | VIP | Hoàng Minh Đức | 30 phút |
| LA-04 | "Mai Ngọc Hân" | 1:1 BF | **Chưa đọc** (1) | Khách mới | (chưa gán) | 1 giờ |
| LA-N1 | "Tạ Minh Khôi" | 1:1 CKB, **chưa từng trả lời**, đã phân loại "Gửi Gopany" (TD0929:113) | **Chưa đọc** (1) | (không) | (chưa gán) | 2 giờ |
| LA-03 | "Vũ Hoàng Duy" | 1:1 BF | Đã đọc | (không) | Ngô Thu Hà | 5 giờ |
| LA-G3 | "Nhóm Kế toán nội bộ" | Nhóm | Đã đọc | (không) | (chưa gán) | 8 giờ |
| LA-05 | "Trịnh Đức Khải" | 1:1 BF | Đã đọc | VIP + Đối tác | Hoàng Minh Đức | 20 giờ |
| LA-G1 | "Nhóm CSKH Miền Nam" | Nhóm | **Chưa đọc** (3) | VIP | Ngô Thu Hà | 1 ngày 2 giờ |
| LA-01 | "Phạm Quốc Bảo" | 1:1 BF | Đã đọc | VIP | Ngô Thu Hà | 1 ngày 12 giờ |
| LA-06 | "Ngô Bảo Châu" | 1:1 BF | Đã đọc | Đối tác | Ngô Thu Hà | 2 ngày |
| LA-N2 | "Hồ Thanh Tùng" | 1:1 CKB, **đã từng trả lời** (về "danh sách chính", TD0929:108) | Đã đọc | (không) | Ngô Thu Hà | 3 ngày 6 giờ |
| LA-OA | "Gopany Shop OA" | 1:1 tài khoản OA (Q-02) | Đã đọc | (không) | (chưa gán) | 5 ngày |
| LA-MD | "My Documents" của Lan Anh | My Documents | — | (không) | — | 5 ngày 12 giờ (vị trí trong danh sách **không** khẳng định) |

> **My Documents trong Tất cả (bổ sung 18/12):** LA-MD, MA-MD, HV-MD **có** trong danh sách **Tất cả** (khi không lọc thẻ) — căn cứ AC-02 Given `ZBL:69` ("Danh sách có … My Documents …") + Tất cả giữ điều kiện hiện tại (`ZBL:34`, `ZBL:55`, GA-01). **Vị trí** của dòng My Documents trong Tất cả **không khẳng định** (timestamp trên chỉ là tin cuối lúc seed; cách xếp My Documents theo hành vi hiện tại chưa có trong tài liệu) — Expected ghi "có trong danh sách (vị trí không xét)" như [BLHT_062] bước 4; case liệt kê thứ tự Tất cả ghi "không xét My Documents" ([BLHT_005], [BLHT_018]). My Documents của Bích Giang: không seed riêng, case ghi "(nếu có) như trước CR" ([BLHT_041]). My Documents **không** thuộc Cá nhân / Nhóm (BR-01 `ZBL:54`).

**Hội thoại TK-MA "Minh Anh":**

| Mã | Tên hiển thị | Loại | Đọc | Thẻ | Gán cho | Tin cuối |
| --- | --- | --- | --- | --- | --- | --- |
| MA-G1 | "Nhóm Bán hàng Q4" | Nhóm (**nhóm duy nhất** của TK-MA) | **Chưa đọc** (2) | Khách mới | Ngô Thu Hà | 20 phút |
| MA-01 | "Đặng Khánh Linh" | 1:1 BF | **Chưa đọc** (1) | VIP | Ngô Thu Hà | 45 phút |
| MA-02 | "Lương Quang Vinh" | 1:1 BF | **Chưa đọc** (1) | (không) | (chưa gán) | 3 giờ |
| MA-N1 | "Cao Tuấn Anh" | 1:1 CKB, đã từng trả lời | Đã đọc | (không) | Ngô Thu Hà | 1 ngày 6 giờ |
| MA-03 | "Phan Thu Uyên" | 1:1 BF | Đã đọc | Đối tác | Hoàng Minh Đức | 2 ngày 5 giờ |
| MA-MD | "My Documents" của Minh Anh | My Documents | — | (không) | — | 6 ngày |

**Hội thoại TK-HV "Hải Vy" (ngoài quyền U-NV):** HV-01 "Bùi Thế Anh" (1:1 BF, **chưa đọc**, VIP, gán Hoàng Minh Đức, 10 giờ) · HV-G1 "Nhóm Đối tác Hải Vy" (nhóm, đã đọc, Đối tác, 3 ngày) · HV-02 "Quách Mỹ Duyên" (1:1 BF, đã đọc, không thẻ, 4 ngày) · HV-N1 "Âu Quốc Việt" (1:1 CKB đã từng trả lời, 4 ngày 5 giờ) · HV-MD "My Documents" của Hải Vy.

**Hội thoại TK-BG "Bích Giang" (dữ liệu lớn — tải thêm, page size 20 theo G003:66-67, Q-10, GA-06):** **55 hội thoại 1:1** "Khách BG 001" … "Khách BG 055" (BF, đã đọc; tin cuối = 7 ngày + nnn giờ → số nhỏ mới hơn) và **15 nhóm** "Nhóm BG 01" … "Nhóm BG 15" (cứ 4 khách xen 1 nhóm). **Timestamp nhóm (bổ sung 18/12, khớp [BLHT_039], [BLHT_041], [BLHT_087]):** "Nhóm BG kk" có tin cuối = **7 ngày + (4×k) giờ 30 phút** (vd "Nhóm BG 01" = 7 ngày 4 giờ 30 phút, "Nhóm BG 02" = 7 ngày 8 giờ 30 phút, …, "Nhóm BG 13" = 7 ngày 52 giờ 30 phút, "Nhóm BG 14" = 7 ngày 56 giờ 30 phút, "Nhóm BG 15" = 7 ngày 60 giờ 30 phút) → "Nhóm BG kk" đứng ngay sau "Khách BG 4k". Thứ tự **Tất cả · Bích Giang** (S-PIN tắt): "Khách BG 001"…"004", "Nhóm BG 01", "Khách BG 005"…"008", "Nhóm BG 02", …, "Khách BG 049"…"052", "Nhóm BG 13", "Khách BG 053"…"055", "Nhóm BG 14", "Nhóm BG 15" (70 dòng). Lần tải đầu 20 dòng = "Khách BG 001…016" + "Nhóm BG 01…04" (dòng 20 là "Nhóm BG 04"); **Nhóm · Bích Giang** = "Nhóm BG 01" … "Nhóm BG 15" theo số tăng dần (15 dòng, một lần tải). Thẻ **VIP** gắn cho "Khách BG 001…045"; "Khách BG 046…055" không thẻ; nhóm không thẻ. **Gán:** "Khách BG 001…030" + "Nhóm BG 01…08" → Ngô Thu Hà; "Khách BG 031…055" + "Nhóm BG 09…15" → Hoàng Minh Đức. Đáp án đếm: U-ADM · TK-BG · Cá nhân = 55 (3 trang: 20 / 20 / 15); U-ADM · TK-BG · Cá nhân · VIP = 45 (20 / 20 / 5); **U-NV** · TK-BG · Cá nhân = 30 (20 / 10), **U-NV · Cá nhân · VIP = 30** (không bao giờ có "Khách BG 031…045" dù cùng VIP).

**Hội thoại mở / nội dung khung chat:** mọi hội thoại LA-*, MA-* dùng để **mở** có ≥ 60 tin, nội dung đánh số "Tin 001 … Tin 060" (neo vị trí đọc: cuộn lên để "Tin 030" nằm giữa khung nhìn — GA-06; vị trí đọc = tin đang hiển thị ở khung nhìn). **Nội dung soạn:** "Nháp thử lọc 01". **Tệp đính kèm:** "bao-gia-q4.pdf" (~200 KB). Khoá mở nhóm B / A theo từng AC: xem §4 bảng "Bản đồ AC → dữ liệu".

**Ghim (S-PIN):** mặc định **KHÔNG ghim** gì. Case ghim tự bật: ghim **LA-01** (1:1) + **LA-G1** (nhóm) cho TK-LA; ghim **"Khách BG 010"** + **"Nhóm BG 03"** cho TK-BG (ghim theo user đang test — Q-11); tắt ghim ở Postcondition. **Không khẳng định thứ tự tương đối giữa hai hội thoại cùng ghim** (tài liệu chỉ nói "ưu tiên ghim hiện tại"); chỉ khẳng định "ghim đứng trước không ghim".

**Nhắc hẹn / Tạo nhóm (BR-11):** nhắc hẹn "Gọi lại Vũ Hoàng Duy" gắn **LA-03** (loại Cá nhân, giờ nhắc ngày mai 09:00; không thẻ → nằm ngoài bộ lọc Cá nhân + TK-LA + VIP) — U-ADM tạo ở [BLHT_110], [BLHT_111]; U-NV tự tạo ở [BLHT_150]. Tạo nhóm: "Nhóm Thử Lọc 01" (thành viên LA-01 "Phạm Quốc Bảo", [BLHT_112]) và **"Nhóm Thử Lọc 02"** (không gắn thẻ, [BLHT_113]) → sau case phải **xóa / giải tán** nhóm và nhắc hẹn.

**Dữ liệu tạm do case tự dựng + tự khôi phục (bổ sung 18/12, tên dùng nguyên văn):**

| Dữ liệu | Case | Ghi chú |
| --- | --- | --- |
| Nhóm **"Nhóm Thử Lọc P3"** (tài khoản Lan Anh, thành viên "Phạm Quốc Bảo") | [BLHT_061] | Gửi nháp + tệp sau khi lọc; tự giải tán / xoá ở cuối case (nhóm riêng để không đổi thứ tự seed TK-LA) |
| Nhóm **"Nhóm Thử Lọc P3B"** + tệp **"tai-lieu-10mb.pdf"** (~10 MB, trong giới hạn gửi tệp hiện hành), mạng "Slow 3G" | [BLHT_141] | Tệp lớn đang gửi khi đổi lọc; tự giải tán / xoá nhóm, tắt giới hạn mạng |
| Thẻ **"Thẻ tạm BLHT"** (G004), gắn cho LA-03 "Vũ Hoàng Duy" | [BLHT_151] | Thẻ bị xoá ở phiên 2 trong case (Q-09); không đụng 3 thẻ seed |
| Tài khoản Zalo test **"Lâm Gia Phúc"** | [BLHT_056] | Mỗi Round một tài khoản mới (xem S-SEND §3) |
| Gán tạm LA-N1 "Tạ Minh Khôi" → Ngô Thu Hà | [BLHT_016] (AC-02) | Trả về "chưa gán" ở bước cuối |

> Tên nhóm "Nhóm Thử Lọc P3" / "P3B" giữ nguyên như dữ liệu chạy (không đổi theo ID mới). Nếu nhóm đã giải tán vẫn còn dòng trong danh sách → xoá hội thoại theo luồng hiện hành; không xoá được thì ghi Actual (ảnh hưởng thứ tự TK-LA của case khác).

### 3.2 Đáp án chuẩn (tính được từ seed — writer dùng để viết Expected; thứ tự trên → dưới = tin cuối mới → cũ, S-PIN tắt)

Ký hiệu `⚠Q-01` = phần liên quan người chưa kết bạn **chưa từng trả lời** (LA-N1): **không** khẳng định LA-N1 có / không nằm trong **Tất cả / Chưa đọc** (Q-01); LA-N1 **có** nằm trong Cá nhân (BR-01, AC-02, AC-19 — rõ chữ).

| Điều kiện (người dùng · tài khoản · thẻ · mục nhanh) | Kết quả kỳ vọng |
| --- | --- |
| U-ADM · TK-LA · không thẻ · **Cá nhân** | LA-02, LA-04, LA-N1, LA-03, LA-05, LA-01, LA-06, LA-N2 (8 dòng; **không** LA-G1…G4, LA-MD; LA-OA `Chờ Q-02`) |
| U-ADM · TK-LA · không thẻ · **Nhóm** | LA-G4, LA-G2, LA-G3, LA-G1 (4 dòng) |
| U-ADM · TK-LA · không thẻ · **Chưa đọc** | LA-G4, LA-02, LA-04, LA-G1 (như trước CR) + LA-N1 `⚠Q-01` |
| U-ADM · TK-LA · thẻ **VIP** · **Cá nhân** | LA-02, LA-05, LA-01 (3 dòng) — AC-03[1] |
| U-ADM · TK-LA · thẻ **VIP** · **Tất cả** (bỏ lọc nhanh) | LA-02, LA-G2, LA-05, LA-G1, LA-01 (5 dòng) — AC-03[2]; "chỉ khớp tài khoản" (LA-04, LA-03, LA-06, LA-N1, LA-N2, LA-G3, LA-G4) và "chỉ khớp thẻ" (MA-01, HV-01) **không** xuất hiện |
| U-ADM · TK-LA · thẻ VIP · **Nhóm** | LA-G2, LA-G1 |
| U-ADM · TK-LA · **nhiều thẻ** "VIP" + "Đối tác" · Cá nhân (G020 BR04: OR giữa thẻ; nhóm A theo BR-03 — xem ghi chú §4) | LA-02, LA-05, LA-01, LA-06 |
| U-ADM · **TK-MA** · thẻ **VIP** · Cá nhân | MA-01 (đúng **1 dòng, chưa đọc** — AC-12) |
| U-ADM · **TK-MA** · thẻ **"Khách mới"** · **Cá nhân** | **Rỗng** → "Không có hội thoại cá nhân phù hợp." (AC-10, AC-13); · Nhóm cùng điều kiện = MA-G1 |
| U-ADM · TK-MA · không thẻ · **Nhóm** | MA-G1 (đúng 1 nhóm, chưa đọc — AC-07) |
| U-ADM · TK-MA · không thẻ · **Tất cả** | MA-G1, MA-01, MA-02, MA-N1, MA-03 (5 dòng theo thứ tự; MA-MD có trong danh sách, vị trí không xét) — [BLHT_005]; phép so Tất cả / Chưa đọc dùng TK-MA để tránh LA-N1 (Q-01) và LA-OA (Q-02) |
| U-ADM · TK-BG · không thẻ · **Tất cả** / **Nhóm** | Xem thứ tự 70 dòng + 15 nhóm ở §3.1 (timestamp "Nhóm BG") |
| U-ADM · TK-LA · **Người lạ** (AC-19 B) — *cập nhật 18/12* | **Chỉ LA-N1 "Tạ Minh Khôi"** (CKB chưa từng trả lời, đã "Gửi Gopany" — điều kiện Người lạ hiện tại theo GA-01, `TD0929:107-108`). **Không** có LA-N2 "Hồ Thanh Tùng" (CKB **đã từng trả lời** → danh sách chính), không có bạn bè (A = LA-03 ∉), không có nhóm. LA-OA "Gopany Shop OA" / mục con "Tài khoản OA" → `Chờ Q-02` (chỉ [BLHT_015], [BLHT_023]) — [BLHT_020] |
| U-ADM · mọi tài khoản · **Người lạ** | Chỉ LA-N1 "Tạ Minh Khôi" (MA-N1 "Cao Tuấn Anh", HV-N1 "Âu Quốc Việt" đã từng trả lời → không thuộc Người lạ; TK-BG không có CKB); LA-OA `Chờ Q-02` |
| **U-NV** · TK-LA · **Tất cả** | LA-G4, LA-03, LA-G1, LA-01, LA-06, LA-N2 (6 dòng theo thứ tự; không xét LA-MD) — [BLHT_018] bước 1 |
| **U-NV** · mọi tài khoản trong quyền · **Người lạ** — *cập nhật 18/12* | **Rỗng**: LA-N1 chưa gán (ngoài quyền U-NV), LA-N2 / MA-N1 đã từng trả lời (danh sách chính, GA-01). Hiển thị trạng thái rỗng **như trước CR** (GA-03, QA ghi lại chữ khi chạy) — [BLHT_018] bước 5. Ngoại lệ: trong [BLHT_016] (LA-N1 gán tạm cho Ngô Thu Hà) đáp án theo §4 AC-02 |
| **U-NV** · TK-LA · **Cá nhân** | LA-03, LA-01, LA-06, LA-N2 (4 dòng). **Không** có LA-02, LA-04, LA-05, LA-N1, LA-OA (gán người khác / chưa gán — ngoài quyền) và không có HV-* |
| **U-NV** · TK-LA · **Nhóm** | LA-G4, LA-G1 (LA-G2, LA-G3 ngoài quyền) |
| **U-NV** · mọi tài khoản trong quyền · **Cá nhân** | LA-03, LA-01, LA-06, LA-N2, MA-01, MA-N1 + "Khách BG 001…030" (36 dòng). **Không** MA-02, MA-03, HV-*, "Khách BG 031+" |
| **U-NV** · thẻ VIP · **Cá nhân** · mọi tài khoản | LA-01, MA-01 + "Khách BG 001…030" (32 dòng); **không** LA-02, LA-05, HV-01 |
| **U-NV** · dropdown tài khoản trong Phân loại | Chỉ liệt kê TK-LA, TK-MA, TK-BG; **không** có TK-HV |

> Nếu env thực tế làm khác giả định quyền (vd admin không thấy hết, hội thoại chưa gán hiện cho nhân viên) → writer vẫn dùng đáp án trên; lần chạy ghi chênh lệch vào Actual (không đổi Expected).

### 3.3 Thứ tự chạy trong một Round (bổ sung 18/12 — khớp mục "Quy ước dữ liệu và dựng tình huống" của file case)

1. **[BLHT_005] chạy đầu tiên** (cần U-ADM "Quản trị Blht" chưa từng đổi dropdown lọc nhanh). Vì giá trị lọc được giữ (BR-12; nơi lưu chưa chốt — Q-06), case này **chỉ chạy được một lần cho mỗi user**: Round 2 / 3 phải xoá giá trị lọc đã lưu của U-ADM trước (xoá dữ liệu site nếu lưu ở trình duyệt; nhờ Dev reset nếu lưu theo user). Không đưa về được trạng thái "chưa từng đổi" → Round đó ghi **NA** kèm lý do (Q-06), không đổi Expected.
2. Các case khẳng định thứ tự theo seed (S-ORDER): [BLHT_001]–[BLHT_050], [BLHT_059]–[BLHT_109], [BLHT_114]–[BLHT_118] và nhóm B tương ứng.
3. **[BLHT_014]** gửi tin vào HV-G1 "Nhóm Đối tác Hải Vy" và My Documents của Hải Vy → thứ tự Tất cả / Nhóm của Hải Vy đổi: các case có thứ tự chứa "Nhóm Đối tác Hải Vy" (vd [BLHT_034], [BLHT_063]) **chạy trước** [BLHT_014], hoặc dựng lại timestamp HV-G1 / HV-MD.
4. Case gửi tin thật đổi thứ tự vĩnh viễn: **[BLHT_051]–[BLHT_058], [BLHT_134]** — chạy **sau** bước 2 ([BLHT_052] chạy được ngay sau [BLHT_051]).
5. **Cuối vòng** (không khôi phục được "tin cuối"): tạo nhắc hẹn / tạo nhóm **[BLHT_110]–[BLHT_113], [BLHT_150]**; charter gửi tin thật **[BLHT_157]**.
6. Thay cho 3–5: dựng lại timestamp seed (§3.1) trước khi chạy case cần S-ORDER.
7. Case tự dựng + tự khôi phục (gán / thẻ / quyền / nhóm tạm — §3.1 "Dữ liệu tạm") chạy tuần tự, không song song với case đọc cùng tài khoản.

## 4. Bản đồ AC → dữ liệu (cho writer; mỗi AC dùng đúng seed sau)

| AC | Dữ liệu / người dùng | Ghi chú |
| --- | --- | --- |
| AC-01 | U-ADM, mặc định Tất cả; menu 5 mục theo thứ tự (ảnh `Z05-bo-loc-2.png`) | Chọn Cá nhân rồi Nhóm; kiểm tick, đóng menu, giá trị hiển thị trên dropdown |
| AC-02 | **U-NV** (một phần tài khoản + chỉ hội thoại gán mình); không chọn tài khoản/thẻ cụ thể | Precondition: Admin **gán LA-N1 "Tạ Minh Khôi" cho Ngô Thu Hà** (để có "người lạ chưa đọc" trong quyền; trả về "chưa gán" ở Postcondition). Trong quyền: LA-03 (BF đã đọc), LA-N1 (người lạ chưa đọc), LA-G1 (nhóm), LA-MD (My Documents). Ngoài quyền: LA-02 (gán Hoàng Minh Đức). Chọn Cá nhân → có LA-03 và LA-N1; không có LA-G1, My Documents, LA-02. (Khi LA-N1 đã gán cho U-NV, đáp án §3.2 của U-NV thêm LA-N1 — chỉ trong case này) |
| AC-03 | U-ADM · TK-LA · VIP | Đáp án §3.2 |
| AC-04 | U-ADM / U-NV · TK-BG · bật S-PIN | Ghim 1:1 "Khách BG 010" đứng đầu; "Nhóm BG 03" không có; cuộn: trang 2, 3 đều là 1:1 khớp |
| AC-05 | U-ADM · Cá nhân · TK-LA · thẻ VIP; S-SEND gửi tin từ thành viên LA-G2 (nhóm) rồi từ LA-02 (1:1) | LA-02 vốn đã trong kết quả; LA-G2 không vào Cá nhân, dropdown giữ Cá nhân |
| AC-06 | U-ADM · đang mở **LA-G3** (nhóm B) có "Nháp thử lọc 01" + "bao-gia-q4.pdf" + cuộn giữ "Tin 030"; chọn Cá nhân (TK-LA) | A = **LA-02** đứng đầu Cá nhân (S-PIN tắt); LA-G3 không xuất hiện trong danh sách; khung chat vẫn LA-G3 |
| AC-07 | U-ADM · đang mở **MA-03 "Phan Thu Uyên"** (1:1, **đã đọc**) có "Nháp thử lọc 01" + "bao-gia-q4.pdf" + mốc "Tin 030" → Phân loại TK-MA → **Nhóm** — *sửa 18/12: MA-01 → MA-03* | Chỉ MA-G1 "Nhóm Bán hàng Q4" (chưa đọc, 2 tin); khung chat vẫn MA-03; MA-G1 còn chưa đọc — [BLHT_065]. Lý do đổi: mở hội thoại là đánh dấu đã đọc; MA-01 "Đặng Khánh Linh" phải giữ **chưa đọc** cho AC-12 và case khác |
| AC-08 | U-ADM · đang mở **LA-03** (TK-Lan Anh) có nháp + tệp; Phân loại → **Minh Anh** → quay **Lan Anh** | Danh sách Minh Anh không có LA-03; khung chat vẫn LA-03; quay lại LA-03 xuất hiện lại |
| AC-09 | U-ADM · đang mở **LA-03** (không VIP); thẻ VIP; bỏ VIP; VIP → Xóa lọc | B = LA-02 / LA-01…; bước Xóa lọc: thẻ = bỏ hết (GA-02); **phần tài khoản sau Xóa lọc `Chờ Q-03`** |
| AC-10 | U-ADM · đang mở MA-G1 · TK-MA + thẻ "Khách mới" · Cá nhân | Rỗng "Không có hội thoại cá nhân phù hợp."; khung chat vẫn MA-G1 |
| AC-11 | U-ADM · **chưa chọn hội thoại** · TK-LA · Cá nhân | A = **LA-G4** (nhóm chưa đọc, đầu danh sách TK-LA); Cá nhân nhiều kết quả (8); khung chat "Chưa có đoạn hội thoại nào được chọn"; LA-G4 vẫn chưa đọc; LA-02, LA-04 vẫn chưa đọc |
| AC-12 | U-ADM · chưa chọn · TK-MA + VIP · Cá nhân | Đúng 1 dòng MA-01, vẫn chưa đọc; khung chat không đổi |
| AC-13 | U-ADM · chưa chọn · TK-MA + "Khách mới" · Cá nhân | Rỗng + chữ chuẩn; khung chat "Chưa có đoạn hội thoại nào được chọn" |
| AC-14 | U-ADM · chưa chọn · Lan Anh → VIP → bỏ VIP → Xóa lọc | 4 bước; chưa đọc LA-G4/LA-02/LA-04/LA-G1 giữ nguyên; bước 4 **Xóa lọc**: thẻ bỏ (GA-02), tài khoản `Chờ Q-03` |
| AC-15 | U-ADM · TK-BG, cuộn sâu (trang 3, tới "Khách BG 040"), đang mở "Khách BG 010"; công cụ **giữ / thả phản hồi API danh sách theo request** (Q-10, §3 Công cụ) | Cá nhân → Nhóm trước khi tải xong; kết quả Cá nhân về muộn không ghi đè; Nhóm = 15 nhóm TK-BG, danh sách về đầu. Nhánh "Nhóm rỗng": TK-MA + thẻ "Đối tác" + Nhóm → rỗng (MA-G1 là Khách mới) — [BLHT_089]–[BLHT_092]. Không có công cụ → Round **NA** kèm lý do + chạy charter [BLHT_155] (không đổi Expected, không đánh Chờ) |
| AC-16 | U-ADM phiên 1 mở **LA-05** (VIP + Đối tác), đang lọc thẻ VIP; phiên 2 (U-ADM) gỡ VIP khỏi LA-05 | Dòng LA-05 biến mất; khung chat vẫn LA-05; **khôi phục** VIP sau case |
| AC-17 | **U-NV** mở **LA-03**, chọn Nhóm (LA-03 bị lọc ra); Admin (phiên 2) gỡ gán LA-03 khỏi Ngô Thu Hà (hoặc gỡ TK-LA khỏi U-NV) | `Chờ Q-04` ("luồng mất quyền hiện tại" chưa mô tả); khôi phục gán sau case |
| AC-18 | U-ADM · Cá nhân · TK-LA; từ khóa "Alpha" → LA-G2 "Nhóm Dự án Alpha" | Mở nhóm; Cá nhân giữ; thoát tìm kiếm → danh sách Cá nhân, khung chat vẫn LA-G2 |
| AC-19 | U-ADM · TK-LA · A = **LA-03** (BF) · B = **LA-N1** (CKB) | Cá nhân: A, B; Người lạ: chỉ B; dropdown chỉ đánh dấu Người lạ |
| AC-20 | U-ADM · Cá nhân; khung chat đang mở LA-G3 (nằm ngoài kết quả); click **LA-03** | Khung chat mở LA-03; Cá nhân + TK-LA được giữ |
| AC-21 | U-ADM · Cá nhân · Lan Anh · VIP; F5 cùng tab | Dropdown Cá nhân; Phân loại Lan Anh + VIP; danh sách = LA-02, LA-05, LA-01 (GA-04: không khẳng định hội thoại đang mở sau tải lại) |

> Ghi chú AC-02: seed LA-N2 / MA-N1 đã đọc; "người lạ **chưa đọc** trong quyền" cần Precondition gán LA-N1 → Ngô Thu Hà (rồi trả lại). Writer ghi rõ trong Precondition/Postcondition.
> Ghi chú nhiều thẻ: Phân loại đa chọn thẻ OR theo G020 BR04; CR chỉ có ví dụ một thẻ → case nhiều thẻ Trace `BR-03` + nguồn `G020:178`, nhóm A (intake §2.2), không khẳng định thêm ngoài OR.

## 5. Entry / Exit criteria + Rủi ro / lane

### 5.1 Entry (execution)

(không có FEAT → không có `deps.qa`)
- Tính năng bộ lọc mới (dropdown + Cá nhân + giữ hội thoại khi lọc) đã deploy lên env `*.gopany.test`.
- Bộ seed §3.1 đã dựng (4 tài khoản, 3 thẻ, 3 người dùng, hội thoại gán đúng bảng, TK-BG 55 + 15 **kèm timestamp "Nhóm BG kk" = 7 ngày + 4k giờ 30 phút**; mọi hội thoại mở ≥ 60 tin; timestamp cố định); phiên thứ 2 + **đủ thiết bị S-SEND theo danh sách §3** (kể cả tài khoản Zalo "Lâm Gia Phúc" mới cho Round đang chạy).
- **Công cụ giữ / thả phản hồi API danh sách theo request** (breakpoint proxy / DevTools + HAR; Q-10) cho [BLHT_089]–[BLHT_092]. Thiếu công cụ → không chặn Entry: 4 case đó ghi **NA** kèm lý do ở Round, chạy charter [BLHT_155] thay; báo cáo sign-off ghi AC-15 "chưa thực thi do môi trường".
- Công cụ gửi lại request đã sửa tham số (DevTools / proxy replay) cho SEC-13 [BLHT_161]; thiếu → Blocked (môi trường), **không** được bỏ qua vì là hard gate.
- Có cách xoá giá trị lọc đã lưu của U-ADM giữa các Round (cho [BLHT_005], §3.3 bước 1) hoặc chấp nhận NA Round 2/3.
- Realtime (socket) hoạt động; có tài khoản Admin đổi thẻ / gán / quyền để dựng AC-16, AC-17.
- Thứ tự chạy theo §3.3.
- Test-DESIGN (plan/case) shift-left, không chờ các điều kiện trên.

### 5.2 Exit (sign-off)

- AC coverage = 100%: AC-01…AC-21 và BR-01…BR-12 mỗi mục ≥ 1 case (case `Chờ Q-nn` **KHÔNG tính phủ** — liệt kê riêng, chốt khi Q được trả lời).
- Blocking severity pass = 100%; open critical defects = 0.
- **Mọi case security (§5.3) pass; bất kỳ lộ hội thoại ngoài quyền = Blocker, chặn sign-off.**
- Evidence đầy đủ cho mọi case pass (ảnh danh sách + khung chat; quay màn hình cho realtime / race).
- Charter exploratory EX-1…EX-6 đã chạy, ghi kết quả (bug → defect).
- Q chặn cục bộ (Q-01…Q-04, Q-19 một vế) còn mở → case liên quan ở trạng thái Chờ, ghi vào báo cáo sign-off là phần chưa phủ. Thực tế file case: **13 case Chờ** (A 11: Q-01 ×3 [BLHT_022], [BLHT_030], [BLHT_032] · Q-02 ×2 [BLHT_015], [BLHT_023] · Q-03 ×4 [BLHT_035], [BLHT_036] (+ Q-19 bước 2), [BLHT_073], [BLHT_079] · Q-04 ×2 [BLHT_102], [BLHT_103]; B 2: Q-06 [BLHT_148] (+ Q-09), [BLHT_149]).
- **AC-17** (mất quyền xem hội thoại đang mở): vế Then "khung chat xử lý theo luồng mất quyền hiện tại" chỉ có [BLHT_102], [BLHT_103] (`Chờ Q-04`); [BLHT_104] đo mất quyền hội thoại **không** mở (BR-08 câu 1) — reviewer SF-2. Nhãn phủ AC-17 "Phủ một phần" hay "Chưa phủ" **chưa chốt — chờ Hồng**; báo BA AC-17 là AC duy nhất có Then phụ thuộc hoàn toàn Q chặn. AC-09, AC-14 phủ một phần (tài khoản sau Xóa lọc — Q-03).
- *(Repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

### 5.3 Rủi ro / lane

- **Lane:** **high-risk** — nâng từ `normal` theo quyết định Hồng 17/12 (brief §7 mục 4–5; hard gate `security-test`). Theo số flag vẫn là normal (3 flag, intake §3); đã confirm scope chạy shift-left Phase 2–3.
- **Hard gate chạm:** `security-test` — "trong phạm vi hội thoại user có quyền xem" (BR-01 `ZBL:54`, BR-04 `ZBL:57`, BR-08 `ZBL:61`, AC-02, AC-04, AC-17). CR **không đổi permission** (`ZBL:34`, `ZBL:40`) nên trọng tâm là **không lộ / không mở rộng quyền** qua bộ lọc mới. Không chạm `data-integrity`, `cross-service-e2e`, `multi-tenant-isolation`, auth/payment.
- **Flag khác:** `regression-scope` (bố cục + thay hàng tab + đổi hành vi tự mở); `flaky-risk` (race đổi lọc AC-15, tải thêm AC-04, tin realtime AC-05/AC-16).
- **Nhóm security (hard gate) — mô tả bằng lời, không payload.** Dự kiến ≈ 12 case; **thực tế file case 22 case** (A 13 · B 9 gồm [BLHT_161]). Cột "Case" theo ID file gộp (cập nhật 18/12).

| # | Hướng | Case (file gộp) | Nhóm |
| --- | --- | --- | --- |
| SEC-1 | **Cá nhân** của U-NV chỉ trong quyền (không LA-02, LA-04, LA-05, LA-N1, LA-OA; không HV-*) — AC-02, BR-01 | [BLHT_016], [BLHT_017] | A |
| SEC-2 | Dropdown tài khoản trong Phân loại của U-NV không liệt kê TK-HV; chọn "tất cả tài khoản" không lộ HV-* | [BLHT_130] | B (P1) |
| SEC-3 | Đổi liên tiếp Tất cả → Chưa đọc → Cá nhân → Nhóm → Người lạ của U-NV: mỗi mục chỉ trong quyền (không mục nào mở rộng) — BR-02 | [BLHT_018] | A (4 mục giữ điều kiện như trước CR, GA-01) |
| SEC-4 | Phân loại thẻ VIP của U-NV không lộ LA-02, LA-05, HV-01 — BR-03 | [BLHT_019] | A |
| SEC-5 | **Tải thêm** U-NV · TK-BG · Cá nhân: mọi trang chỉ "Khách BG 001…030"; không có 031+ ở trang cuối — AC-04, BR-04 | [BLHT_047] (+ [BLHT_049]) | A |
| SEC-6 | Tải thêm khi **đang bật VIP** (U-NV): không lộ "Khách BG 031…045" | [BLHT_048] | A |
| SEC-7 | **Tin mới realtime** từ hội thoại ngoài quyền (LA-02 "Đỗ Thùy Chi", HV-01 "Bùi Thế Anh" gửi tin khi U-NV đang Cá nhân) không làm dòng đó xuất hiện — BR-05, BR-04 | [BLHT_132], [BLHT_133] | B (P1). **Ghi chú SF-9 (reviewer 18/12):** vế "tin mới từ 1:1 ngoài quyền không làm dòng hiện ra ở **Cá nhân**" ([BLHT_132] bước 2–3) đã có chữ tài liệu (BR-01 `ZBL:54` "trong phạm vi hội thoại user có quyền xem" + BR-05 `ZBL:58`) → theo quy ước brief §4 **có thể là nhóm A** (tách thành case A Trace `BR-05 · BR-01 · GA-06`, phần Chưa đọc / Tất cả + frame WS giữ B). Đổi nhóm làm đổi ID → **chờ Hồng quyết**; tới khi chốt giữ B |
| SEC-8 | **Tìm kiếm** của U-NV bằng tên hội thoại ngoài quyền ("Đỗ Thùy Chi") không trả hội thoại ngoài quyền, giữ nguyên quyền hiện tại — BR-09, `ZBL:34` | [BLHT_147] | B (P1) |
| SEC-9 | **Mất quyền** hội thoại đang mở (AC-17): sau mất quyền, Cá nhân / Nhóm không còn dòng; khung chat theo luồng mất quyền hiện tại | [BLHT_104] (A, danh sách — BR-08); [BLHT_102], [BLHT_103] (A, `Chờ Q-04` phần khung chat) | A |
| SEC-10 | **Tải lại trang** (F5) khi đang lọc tài khoản vừa bị thu quyền (U-NV bị gỡ TK-MA): không hiện hội thoại MA-* — BR-12, BR-08 | [BLHT_148] | B (`Chờ Q-06` + Q-09 phần giá trị lọc còn giữ) |
| SEC-11 | **Đổi người dùng** cùng trình duyệt (U-ADM lọc Cá nhân + Lan Anh → đăng xuất → U-NV đăng nhập): danh sách của U-NV chỉ trong quyền; không dùng danh sách / kết quả đệm của U-ADM; giá trị lọc còn lại `Chờ Q-06` | [BLHT_149] | B |
| SEC-12 | **Mở hội thoại từ Nhắc hẹn / Tạo nhóm** ngoài bộ lọc không làm danh sách trái lộ thêm hội thoại ngoài quyền — BR-11 | [BLHT_150] | B (P1) |
| **SEC-13** | **Can thiệp tham số request danh sách / tải thêm** (thêm 18/12 theo review SF-3): 2 phiên: phiên 1 U-NV "Ngô Thu Hà" lấy request tải danh sách "Cá nhân" và request tải thêm trong DevTools; phiên 2 U-ADM "Quản trị Blht" ghi giá trị tham số tài khoản của "Hải Vy" và tham số trang / vị trí của lần tải chứa "Khách BG 031" (Bích Giang · Cá nhân). Phiên 1 sửa tham số **tài khoản** sang giá trị "Hải Vy" (TK-HV — không có quyền), sửa **trang / vị trí tải thêm** sang lần tải chứa "Khách BG 031" và trang kế sau trang cuối đã nhận, gửi lại bằng DevTools / công cụ replay (giữ phiên U-NV); sau đó F5 và tải lại "Cá nhân". Phản hồi phải **từ chối hoặc rỗng**, không chứa hội thoại ngoài quyền (HV-*, "Khách BG 031…055") — lộ = **Blocker**. Hướng lỗi truy cập trực tiếp đối tượng khi "áp dụng điều kiện lọc trên tập hội thoại user có quyền xem trước khi tải từng phần" (`ZBL:57`). Chỉ sửa giá trị tham số có sẵn bằng giá trị thật, mô tả bằng lời, không payload | [BLHT_161] (Trace `BR-04 (liên quan) · BR-01 (liên quan) · GA-06`) | B (P1), ĐO & GHI mã / nội dung phản hồi |
| (thêm) | Dữ liệu trả về (response) cho danh sách đã lọc không chứa hội thoại ngoài quyền; quyền một phần khi đang mở; rỗng do ngoài quyền; tải thêm khác | [BLHT_131] (B); [BLHT_050], [BLHT_084], [BLHT_097] (A) | A / B |

- **Rủi ro chính và cách xử lý trong plan:**

| Rủi ro | Xử lý |
| --- | --- |
| Q-01: Cá nhân ⊄ Tất cả? (người lạ chưa trả lời) — **chặn cục bộ** | GA-01: dữ liệu so Tất cả/Cá nhân không dựa LA-N1; phần LA-N1 ∈/∉ Tất cả, Chưa đọc → `Chờ Q-01`; Cá nhân ∋ LA-N1 là khẳng định (BR-01) |
| Q-02: OA có thuộc Cá nhân? Người lạ còn 2 mục con? | LA-OA `Chờ Q-02`, KHÔNG tính phủ |
| Q-03: Xóa lọc có reset tài khoản? | GA-02: bỏ toàn bộ thẻ, giữ dropdown lọc nhanh; phần tài khoản `Chờ Q-03` |
| Q-04: luồng "mất quyền hiện tại" không mô tả | AC-17: `Chờ Q-04` phần khung chat; phần "dòng không còn trong danh sách" khẳng định |
| Race AC-15 phụ thuộc môi trường (Q-10, GA-06) | Giữ / thả phản hồi API danh sách theo request (breakpoint proxy / DevTools + HAR) cho [BLHT_089]–[BLHT_092]; không dựng được → Round **NA** kèm lý do, chạy charter EX-1 [BLHT_155]; Expected giữ nguyên, **không** đánh `Chờ Q-10` (cập nhật 18/12 theo file case) |
| Hard gate chỉ kiểm qua UI bình thường (review SF-3) | Thêm SEC-13 [BLHT_161]: sửa tham số request danh sách / tải thêm rồi gửi lại — phản hồi từ chối / rỗng |
| Hành vi tab Người lạ chỉ có bản tin thay đổi TD0929 (không phải spec) | Case Người lạ/Chưa đọc/Nhóm: "giữ đúng như trước CR" (GA-01), chữ rỗng "như trước CR" (GA-03) — không khẳng định chữ cụ thể |
| Spec cũ lệch (folder thẻ, nút Kết bạn, chữ placeholder) — Q-07 | Không viết case cho phần đó; dùng chữ `ZBL:23` |
| Case hiện có bị ảnh hưởng | Rà chéo (intake §6): **không có case hiện có kiểm bố cục / bộ lọc danh sách** → không có case cần sửa; không sửa file feature khác |
| Realtime/flaky | Quan sát đồng thời (2 cửa sổ cạnh nhau / quay màn hình), không chuyển tab tuần tự (brief §8); **không đặt ngưỡng giây** vì tài liệu không có |

### 5.4 Charter exploratory (high-risk, flaky-risk) — viết thành case nhóm B dạng charter

| Charter | Nội dung | Case |
| --- | --- | --- |
| EX-1 | Đổi mục dropdown + thẻ + tài khoản dồn dập (≥ 10 lần trong vài giây) khi TK-BG đang cuộn sâu, đang mở hội thoại: kết quả cuối khớp điều kiện cuối; khung chat không đổi. Thay [BLHT_089]–[BLHT_091] khi thiếu công cụ Q-10 | [BLHT_155] |
| EX-2 | Cuộn tải thêm đến trang 3 rồi đổi lọc giữa chừng; quay lại điều kiện cũ: danh sách về đầu, không trùng dòng, không dòng ngoài điều kiện | [BLHT_156] |
| EX-3 | Tin mới đến lúc đang đổi lọc / đang mở dropdown (nhóm + 1:1 + ngoài quyền): dropdown không đổi, không dòng sai, không lộ ngoài quyền | [BLHT_157] (chạy cuối vòng, §3.3) |
| EX-4 | Đổi quyền / gán / thẻ từ phiên 2 trong lúc phiên 1 đang lọc và đang mở hội thoại (kể cả bật/tắt tài khoản): khung chat giữ khi còn quyền (AC-16/17) | [BLHT_158] |
| EX-5 | Đóng/mở dropdown bằng chuột + bàn phím + click ra ngoài khi popup Phân loại mở; focus không kẹt (Q-08, GA-05) | [BLHT_159] |
| EX-6 | Tải lại / mở 2 tab / đăng nhập lại khi đang lọc (Q-06, GA-04): ghi nhận hành vi, đối chiếu với giá trị lọc + quyền | [BLHT_160] |

## 6. Liên kết

- Test cases: **`wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md`** — file gộp 18/12, ID liên tục [BLHT_001]–[BLHT_161] (§7); part gốc giữ làm nguồn ở `wiki/qa/test-cases/_parts-CRNR-BO-LOC-HOI-THOAI/CRNR-BO-LOC-HOI-THOAI-P1.md` … `-P4.md`; bảng ID part → ID file chính + Q tạm → Q chính thức: `wiki/qa/test-cases/_parts-CRNR-BO-LOC-HOI-THOAI/ID-MAP.md`
- Review: `wiki/qa/reviews/REVIEW-CRNR-BO-LOC-HOI-THOAI.md` (design loop 0, 18/12: total 91.33, gate pass, 0 must-fix; SF-1…SF-9)
- Intake: `wiki/qa/intake/INTAKE-CRNR-BO-LOC-HOI-THOAI.md` (bảng ánh xạ mã §2, Q-01…Q-10 §4, GA-01…GA-06 §5, ảnh hưởng chéo §6) — intake ghi `lane: normal`, **không sửa** (plan nâng lane theo Hồng)
- Test runs: `wiki/qa/test-runs/CRNR-BO-LOC-HOI-THOAI_*.md` (chưa có — chưa chạy)
- FEAT: không có (brief §1) — không tick §4.4

## 7. Chia part cho writer

Tổng ước **~185 case** (khoảng 165–200; intake §7 ước 155–190 + ~12 case security / exploratory do nâng high-risk). Plan chia **4 part**, mỗi part trần ~55 case, theo cụm BR/AC và bản chất dữ liệu. **Mỗi writer chỉ viết part của mình**; chạm AC thuộc part khác thì chỉ tham chiếu, không viết lại. Ký hiệu: **A** = nhóm A (requirement), **B** = nhóm B (QA bổ sung).

| Part | Phạm vi BR / AC / vế | Nhóm B dự kiến | Dải ID dành riêng | Số ước | File part |
| --- | --- | --- | --- | --- | --- |
| **P1** — Bố cục + dropdown + nút Phân loại + a11y; phạm vi Cá nhân + security quyền | **CR-01, BR-10** (bố cục: Nhắc hẹn → Tạo nhóm bên phải ô Tìm kiếm, dropdown + Phân loại ▾ ở hàng dưới, không còn hàng tab / icon lọc thẻ; dropdown mặc định Tất cả, 5 mục đúng thứ tự, tick, đóng menu, một mục / lần, chọn lại Tất cả bỏ lọc nhanh; click Phân loại mở popup) · **AC-01** · **NR-01, BR-01, BR-02** (Cá nhân = 1:1 trong quyền, loại nhóm / My Documents / ngoài quyền; Người lạ ⊂ Cá nhân; phủ định chọn nhiều mục) · **AC-02, AC-19** · security SEC-1, SEC-2, SEC-3, SEC-4 · regression nhanh dropdown Chưa đọc / Nhóm / Người lạ "như trước CR" (4 mục × điều kiện lọc cũ, GA-01) | a11y (Q-08, GA-05) ~5 · SEC-2 · tooltip Nhắc hẹn/Tạo nhóm (GA-05) · `Chờ Q-01` (Cá nhân vs Tất cả/người lạ chưa trả lời) ~3 · `Chờ Q-02` (OA) ~2 | **`BLHT_001`–`BLHT_070`** (dùng liên tục từ 001, không nhảy cóc) | ~46 | `wiki/qa/test-cases/_parts-CRNR-BO-LOC-HOI-THOAI/CRNR-BO-LOC-HOI-THOAI-P1.md` |
| **P2** — Kết hợp với Phân loại, ghim / tải thêm, tin mới, security tải thêm | **BR-03** (AND mục nhanh × tài khoản × thẻ, đổi mục giữ tài khoản/thẻ, Tất cả bỏ lọc nhanh giữ Phân loại, nhiều thẻ OR, Xóa lọc) · **AC-03** · **BR-04** (lọc trước khi tải thêm; ghim chỉ khi khớp; thứ tự/ưu tiên ghim hiện tại; tải thêm đúng điều kiện) · **AC-04** · **BR-05** (tin mới nhóm không vào Cá nhân, tin mới 1:1 cập nhật thứ tự) · **AC-05** · security SEC-5, SEC-6, SEC-7 · regression Chưa đọc × tài khoản (G003 AF01) | SEC-7 · race tin mới + tải thêm (flaky) · perf-smoke tải thêm TK-BG (≤ 2) · `Chờ Q-03` (Xóa lọc phần tài khoản) ~4 · `Chờ Q-01` (Tất cả vs người lạ trong AC-03[2]) ~2 | **`BLHT_101`–`BLHT_170`** (dùng liên tục từ 101) | ~46 | `…/_parts-CRNR-BO-LOC-HOI-THOAI/CRNR-BO-LOC-HOI-THOAI-P2.md` |
| **P3** — Giữ hội thoại đang mở khi lọc | **CR-02, BR-07** · **AC-06, AC-07, AC-08, AC-09, AC-11, AC-12, AC-14, AC-20** · ma trận 5 nguồn kích hoạt (chọn mục dropdown, đổi tài khoản, chọn thẻ, bỏ thẻ, Xóa lọc) × trạng thái khung chat (đang mở nhóm / 1:1 / chưa chọn) × giữ (hội thoại, nội dung soạn, tệp, vị trí đọc, chưa đọc, một kết quả, rỗng, click dòng); "thao tác lọc không đánh dấu đã đọc" khi lọc ra / vào hội thoại đang chưa đọc; **BR-02 + CR-02**: không tự mở kể cả khi còn một kết quả | Case chỉ đo được (vị trí đọc GA-06) · `Chờ Q-03` (bước Xóa lọc của AC-09[3], AC-14[4]) ~4 | **`BLHT_201`–`BLHT_270`** (dùng liên tục từ 201) | ~46 | `…/_parts-CRNR-BO-LOC-HOI-THOAI/CRNR-BO-LOC-HOI-THOAI-P3.md` |
| **P4** — Đổi lọc liên tiếp / rỗng, cập nhật dữ liệu + quyền, tìm kiếm, Nhắc hẹn / Tạo nhóm, tải lại trang, security còn lại, exploratory | **BR-06** (về đầu; chỉ kết quả điều kiện mới nhất; chữ "Không có hội thoại cá nhân phù hợp."; rỗng mục hiện có "như trước") · **AC-10, AC-13, AC-15** · **BR-08** · **AC-16, AC-17** · **BR-09** · **AC-18** · **BR-11** (Nhắc hẹn / Tạo nhóm mở ngoài bộ lọc) · **BR-12** · **AC-21** · security SEC-8…SEC-12 · exploratory EX-1…EX-6 · perf-smoke đổi lọc dồn dập · Chưa đọc cập nhật theo logic hiện tại (BR-08, G003:407) | Exploratory ~6 · perf-smoke ≤ 2 · SEC-8, 10, 11, 12 · `Chờ Q-04` (AC-17) ~2 · `Chờ Q-05` (chữ rỗng mục hiện có — GA-03 xử lý) · `Chờ Q-06`/`Q-09` một phần ~3 · AC-15 nhánh Q-10 | **`BLHT_301`–`BLHT_370`** (dùng liên tục từ 301) | ~48 | `…/_parts-CRNR-BO-LOC-HOI-THOAI/CRNR-BO-LOC-HOI-THOAI-P4.md` |

**Dải ID:** 4 dải không chồng, mỗi dải chừa ~20–25 ID trống để bổ sung (001–070 / 101–170 / 201–270 / 301–370; khoảng 071–100, 171–200, 271–300 để trống). Sau Phase 3 orchestrator gộp part vào file chính `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md`, đánh số lại liên tục + ID-MAP (như đợt 1). Part đặt ở thư mục `wiki/qa/test-cases/_parts-CRNR-BO-LOC-HOI-THOAI/` (không phải thư mục `_parts/` chung). **Dải part chỉ còn giá trị lịch sử** — mọi tham chiếu dùng ID file gộp bên dưới.

**Kết quả thực tế sau gộp (18/12) — ID file chính:**

| | Số case | ID |
| --- | ---: | --- |
| Part viết | P1 36 (A23/B13) · P2 41 (A35/B6) · P3 37 (A28/B9) · P4 47 (A32/B15) = 161 dòng part | ID part cũ — xem `ID-MAP.md` |
| Bỏ trùng khi gộp | −1 (P4 số 339 ≡ P1 số 034 → giữ bản P1, nay [BLHT_129]) | — |
| File gộp | **160** (A 118 · B 42) | A [BLHT_001]–[BLHT_118] · B [BLHT_119]–[BLHT_160] |
| Thêm sau review (SF-3) | +1 nhóm B security SEC-13 | [BLHT_161] |
| **Tổng** | **161** (A 118 · B 43) | [BLHT_001]–[BLHT_161] |

- Nhóm A theo Category: Positive 56 · Negative 5 · Edge case 42 · UI 2 · Security 13. Nhóm B (160 case đầu): Edge case 16 · UI 14 · Security 8 · Performance 4; + [BLHT_161] Security → B Security 9.
- So với ước ~185: thấp hơn ~24 case, nằm trong khoảng intake 155–190; nhóm B 43 (ước ~25–30) — dư chủ yếu ở a11y / tương tác dropdown (10 so với trần ~5, **SF-6 chờ Hồng**) và security B (9).
- Case `Chờ`: 13 (A 11 · B 2) — §5.2. Case nhóm B gắn `❓ Cần chốt`: 13 (danh sách ở mục Thống kê file case).
- Phủ (nhóm A, không tính Chờ): 21/21 AC có case (18 Đã phủ · 3 Phủ một phần: AC-09, AC-14 — Q-03; AC-17 — Q-04, nhãn chờ Hồng §5.2); 15/15 CR/NR/BR có case (10 Đã phủ · 5 Phủ một phần: NR-01, BR-01, BR-02, BR-03, BR-08). Số liệu theo file case tại 18/12 — nếu đợt sửa SF-1…SF-8 đổi Trace / nhãn thì file case là nguồn đúng.
- **Chờ Hồng quyết (đổi ID nên chưa áp):** SF-6 gộp a11y [BLHT_119]+[BLHT_120]+[BLHT_121]; SF-9 tách vế Cá nhân của [BLHT_132] sang nhóm A (§5.3 SEC-7).

**Phân bổ chi tiết ước lượng (để writer bám, không phải danh sách case):**

- **P1 (~46):** bố cục + hành vi dropdown + nút Phân loại ~20 (a11y nhóm B ~5) · Cá nhân (BR-01) ~12 (My Documents, nhóm, 1:1 ngoài quyền, đã đọc / chưa đọc, BF / CKB) · Người lạ ⊂ Cá nhân + 4 mục "như trước CR" ~8 · security SEC-1…4 ~4 · phủ định chọn nhiều mục 1–2.
- **P2 (~46):** kết hợp tài khoản × thẻ × mục nhanh ~16 (AC-03 + giữ khi đổi mục + Tất cả bỏ lọc nhanh giữ Phân loại + nhiều thẻ OR + Xóa lọc) · ghim / thứ tự / tải thêm ~14 (AC-04 + SEC-5/6) · tin mới ~9 (AC-05 + SEC-7) · regression Chưa đọc × tài khoản, perf-smoke tải thêm ~7.
- **P3 (~46):** AC-06 ~6 · AC-07 ~5 · AC-08 ~5 · AC-09 ~7 · AC-11 ~4 · AC-12 ~3 · AC-14 ~6 · AC-20 ~3 · "không đánh dấu đã đọc" + một kết quả + rỗng ~7.
- **P4 (~48):** BR-06 / AC-10, 13, 15 ~12 · BR-08 / AC-16, 17 ~7 · BR-09 / AC-18 ~7 · BR-11 ~6 · BR-12 / AC-21 ~7 · SEC-8…12 ~5 · exploratory EX-1…6 ~6 · perf-smoke đổi lọc ~1–2 (một số gộp với nhóm trên).

**Lưu ý khi giao writer:**

1. **Trace:** dùng đúng mã intake (CR-01, NR-01, CR-02, BR-01…BR-12, AC-01…AC-21); BR-10, BR-11 và vế BR không AC → nhóm A, Trace ghi BR; thêm `GA-nn` **sau** BR/AC. Trích nguồn `ZBL:<dòng>`; spec cũ trích `G020:<dòng>`, `G003:<dòng>`, `TD0929:<dòng>` (TD0929 chỉ làm căn cứ hiểu hành vi đang chạy, không phải spec).
2. **Chặn cục bộ, không chặn toàn cục:** chỉ Q-01…Q-04 → `Chờ Q-nn` cho đúng phần phụ thuộc, Note "KHÔNG tính phủ"; **không** đánh Chờ hàng loạt. Q khác viết theo GA như kết quả khẳng định (GA-03: chữ rỗng mục hiện có ghi "như trước CR" + QA ghi lại chữ khi chạy; chỉ "Không có hội thoại cá nhân phù hợp." và "Chưa có đoạn hội thoại nào được chọn" là chữ chuẩn).
3. **Bài học đợt 1 (brief §8) — tự kiểm trước khi trả part:**
   - Case nhắc `GA-nn` ở Expected/Note → Trace **phải có** `GA-nn` đó (lỗi hay gặp nhất ở review đợt 1).
   - Vế tài liệu đã khẳng định không được nằm trong "ĐO & GHI" nhóm B; mỗi case nhóm A có `Evidence:` ở Note; nhóm B có `Ưu tiên` + "Loại: QA bổ sung".
   - **Thứ tự / sắp xếp / đếm:** Expected tính được từ bảng seed §3.1–3.2 (tên + số dòng cụ thể); **không** khẳng định thứ tự giữa hai hội thoại cùng ghim, không khẳng định vị trí My Documents; quy tắc so nào chưa chốt thì vế đó `Chờ Q`.
   - **Realtime / race:** quan sát đồng thời (2 cửa sổ cạnh nhau hoặc quay màn hình có đồng hồ), không chuyển tab tuần tự; không tự đặt ngưỡng giây.
   - Case có tiền điều kiện state do case khác dựng (ghim, gán, thẻ, quyền, tạo nhóm / nhắc hẹn) → **tự dựng + tự khôi phục** (Precondition / Postcondition).
   - Tên người dùng / tài khoản / hội thoại ở Expected dùng **đúng tên seed §3.1** — không placeholder.
4. **Security (hard gate):** viết bằng lời, **không payload** (brief §5). Case "chỉ trong quyền" đúng chữ BR-01/BR-04/BR-08 = nhóm A; hướng chưa có chữ trong tài liệu (tìm kiếm, tải lại, đổi user, realtime ngoài quyền, dropdown tài khoản) = nhóm B, Ưu tiên Cao. Dùng **U-NV "Ngô Thu Hà"** làm người dùng cho mọi case security; Expected đối chiếu bảng §3.2.
5. **Bố cục / dropdown:** theo ảnh `Z05-bo-loc-2.png` (Nhắc hẹn rồi Tạo nhóm bên phải ô Tìm kiếm; "Tất cả ▾" + "Phân loại ▾" hàng dưới; menu tick). Không viết case folder thẻ, nút Kết bạn, "Quản lý thẻ" (Q-07). Không viết case responsive (Z01/Z04).
6. **Nhóm B** chỉ cho: a11y / Esc / click ngoài / tooltip (Q-08, GA-05), perf-smoke, exploratory charter, security ngoài chữ tài liệu, phần Q chưa chốt có bước đo được. Hiển thị đúng chữ tài liệu là nhóm A.
7. **Không độn case:** mỗi case một lý do riêng; không viết lại case của part khác; case giống nhau chỉ khác tài khoản thì gộp bằng Data nhiều dòng nếu hợp lý.
8. **Danh sách cấm brief §5** vẫn áp dụng (không nạp `qa-testcase-mobile`; không đọc file cấm; script tạm ở thư mục con riêng `…/scratchpad/<việc>_BLHT/`).
9. **Không sửa** file feature khác, file wiki dùng chung (MATRIX, HARNESS_BACKLOG, memory), không git (brief §6).

## 8. Danh sách Q (từ intake) + Q bổ sung của planner + Q Phase 3

**Chặn cục bộ (case viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ"):**

| Q | Nội dung rút gọn | Part ảnh hưởng | Số case Chờ ước |
| --- | --- | --- | --- |
| **Q-01** | Hội thoại 1:1 với người chưa kết bạn chưa từng trả lời (LA-N1) có nằm trong **Tất cả / Chưa đọc** không? (Cá nhân ⊄ Tất cả?) — TD0929:107 vs ZBL:47/54-55/69/86 | P1, P2 | ~6-8 |
| **Q-02** | Tài khoản OA (LA-OA) thuộc Cá nhân? Người lạ còn 2 mục con? | P1 | ~3 |
| **Q-03** | **Xóa lọc** có reset tài khoản Zalo về "Tất cả tài khoản"? Có đụng dropdown lọc nhanh? (GA-02 chốt phần thẻ) | P2, P3 | ~4 |
| **Q-04** | "Luồng mất quyền hiện tại" của AC-17 cụ thể là gì (khung chat thành gì, giữ soạn/tệp?) | P4 | ~2 |

**Không chặn (xử lý bằng GA / giữ hành vi hiện tại):** Q-05 (chữ rỗng / trạng thái đang tải các mục hiện có → GA-03) · Q-06 (tải lại trang: lưu ở đâu; 2 tab / đăng xuất → GA-04, `Chờ` một phần SEC-10/11) · Q-07 (spec cũ chưa cập nhật: folder thẻ, nút Kết bạn, G003:410, placeholder → không viết case) · Q-08 (Esc / click ngoài / bàn phím / tooltip → GA-05, nhóm B) · Q-09 (tài khoản / thẻ đang lọc bị xóa khi đang mở → nhóm B, không tính phủ) · Q-10 (môi trường dựng độ trễ API cho AC-15; page size 20 → GA-06).

**Q bổ sung của planner (không chặn, gửi BA/Dev cùng đợt; chưa có trong intake — không sửa intake):**

| Q | Câu hỏi | Xử lý tạm |
| --- | --- | --- |
| Q-11 | **Ghim** là cấu hình theo từng user hay dùng chung? Thứ tự giữa hai hội thoại cùng ghim? (liên quan AC-04, BR-04, SEC) | Seed: ghim theo user đang test, bật/tắt trong case; không khẳng định thứ tự giữa hai hội thoại cùng ghim |
| Q-12 | Xác nhận mô hình quyền thực tế dùng cho security: chỉ thấy hội thoại gán cho mình + quyền BR18 (hội thoại chưa gán) + phạm vi theo tài khoản (G002/G003 BR02/BR18); admin thấy hết? | GA-06 + seed §3.1; chênh lệch khi chạy ghi vào Actual, không đổi Expected |

**Tổng lúc lập plan (17/12): 12 Q — 4 chặn cục bộ (Q-01…Q-04), 8 không chặn; 0 chặn toàn cục.** Ước ~15–20 case `Chờ Q` (cộng phần một phần Q-06/Q-09), ~25–30 case nhóm B (a11y ~5, perf ~2, exploratory ~6, security B ~7, đo được ~5…).

**Q bổ sung từ Phase 3 (gán mã chính thức khi gộp 18/12; nội dung đầy đủ ở intake mục "Q bổ sung từ Phase 3 (18/12)" và mục "Câu hỏi cần chốt" của file case):**

| Q | Câu hỏi rút gọn | Mức | Case (file gộp) / xử lý |
| --- | --- | --- | --- |
| Q-13 | Chọn lại đúng mục đang chọn có tính là "điều kiện lọc thay đổi" (tải lại / về đầu)? `ZBL:59` | Không chặn | [BLHT_007] khẳng định menu đóng + giữ mục + giữ kết quả; [BLHT_129] ĐO & GHI |
| Q-14 | Menu mới có số chưa đọc cạnh "Chưa đọc", "Người lạ"? `TD0929:106`, ảnh `Z05-bo-loc-2.png` | Không chặn | [BLHT_128] ĐO & GHI |
| Q-15 | Nút "Phân loại ▾" thể hiện trạng thái đang lọc thế nào; "Xóa lọc" nằm đâu? `G020:89`, `G020:266` | Không chặn | [BLHT_127] ĐO & GHI |
| Q-16 | Ngưỡng thời gian cập nhật danh sách khi có tin mới (BR-05 / AC-05)? `ZBL:58`, `ZBL:72` | Không chặn | [BLHT_051]–[BLHT_058], [BLHT_132], [BLHT_133]: chỉ khẳng định cập nhật không cần tải lại; thời gian đo ghi Actual |
| Q-17 | 1:1 mới phát sinh (người chưa kết bạn nhắn lần đầu) có vào Cá nhân ngay hay chỉ sau "Gửi Gopany"? `ZBL:54`, `TD0929:113` | Không chặn | [BLHT_056] viết theo `ZBL:54` + `ZBL:58` (xuất hiện ngay) |
| Q-18 | (Dev) Dòng ghim có tính vào 20 dòng lần tải đầu? `ZBL:57`, `G003:66-67` | Không chặn | [BLHT_037], [BLHT_046] không khẳng định ranh giới lần tải |
| **Q-19** | "Xóa lọc" có hiển thị khi Phân loại chỉ còn tài khoản (không thẻ)? `ZBL:56`, `ZBL:81`, `G020:89` | **Chặn 1 vế** | [BLHT_036] bước 2 `Chờ Q-19` (case vốn Chờ Q-03 — không thêm case Chờ); [BLHT_078] ghi cách chạy cả hai trường hợp. Hồng quyết gửi Q-19 **cùng Q-03** |
| Q-20 | Dòng hội thoại đang mở có được tô chọn khi xuất hiện lại sau lọc? `ZBL:48` | Không chặn | [BLHT_139] ĐO & GHI |
| Q-21 | "Nội dung đang soạn" có gồm trạng thái đang trả lời / trích dẫn? `ZBL:60` | Không chặn | [BLHT_146] ĐO & GHI |
| Q-22 | Phiên khác đổi thẻ / gán / quyền: danh sách cập nhật realtime hay khi thao tác lại? `ZBL:61` | Không chặn | [BLHT_100], [BLHT_104] chờ danh sách cập nhật theo logic hiện tại rồi kiểm; charter [BLHT_158] |
| Q-23 | Khi đang hiện kết quả tìm kiếm, dropdown / Phân loại thao tác được không, áp dụng điều kiện nào sau khi thoát? `ZBL:62` | Không chặn | [BLHT_153] ĐO & GHI |

**Tổng sau Phase 3 (18/12): 23 Q** (Q-01…Q-10 intake · Q-11, Q-12 planner · Q-13…Q-23 Phase 3) — chặn cục bộ **Q-01…Q-04 + Q-19 (một vế)**, còn lại không chặn; **0 chặn toàn cục**. Case `Chờ` thực tế 13 (A 11 · B 2, §5.2). Không có GA mới (GA-01…GA-06 đã duyệt 17/12).

## Lịch sử

- 17/12/2026 tạo plan (Phase 2, qa-test-planner). Lane nâng `normal` → `high-risk` theo quyết định Hồng 17/12 (brief §7 mục 4–5, hard gate `security-test`); duyệt toàn bộ GA-01…GA-06; chia 4 part, dải ID 001–070 / 101–170 / 201–270 / 301–370; seed có tên (U-ADM, U-NV "Ngô Thu Hà", TK-LA/MA/HV/BG, 3 thẻ, 4 tài khoản Zalo, LA-*, MA-*, HV-*, TK-BG 55+15) + đáp án chuẩn §3.2 + bản đồ AC §4. Bổ sung Q-11, Q-12 (planner).
- 18/12/2026 đồng bộ TP sau Phase 3 (qa-test-planner) theo file case gộp `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md` (160 case + [BLHT_161] SEC-13 = 161; A 118 · B 43), `_notes-dot2-gop.md` mục "Sau gộp — Z05 BLHT" và `REVIEW-CRNR-BO-LOC-HOI-THOAI.md`: §2 số thực tế a11y (10, SF-6 chờ Hồng) / perf (4) / security (22); §3 S-SEND đủ danh sách (thêm Vũ Hoàng Duy, Trịnh Đức Khải, Đặng Khánh Linh, Bùi Thế Anh, Khách BG 035/050, thành viên "Nhóm Kế toán nội bộ", tài khoản "Lâm Gia Phúc" mỗi Round) + công cụ (giữ/thả API Q-10, Slow 3G, replay request); §3.1 timestamp "Nhóm BG kk" = 7 ngày + 4k giờ 30 phút, My Documents có trong Tất cả (vị trí không khẳng định), "Nhóm Thử Lọc 02", bảng dữ liệu tạm ("Nhóm Thử Lọc P3"/"P3B", "tai-lieu-10mb.pdf", "Thẻ tạm BLHT"); §3.2 đáp án Người lạ (U-ADM chỉ "Tạ Minh Khôi", U-NV rỗng, OA Chờ Q-02), Tất cả TK-MA / U-NV TK-LA; §3.3 mới — thứ tự chạy ([BLHT_005] đầu, 1 lần / user — Q-06); §4 AC-07 MA-01 → MA-03 "Phan Thu Uyên", AC-15 NA + charter; §5.1 Entry công cụ; §5.2 13 case Chờ + AC-17 chờ Hồng; §5.3 cột case theo ID gộp, **SEC-13** (can thiệp tham số request danh sách / tải thêm, [BLHT_161]), ghi chú SF-9 ([BLHT_132] có thể nhóm A, chờ Hồng), rủi ro AC-15 bỏ `Chờ Q-10`; §5.4 charter → [BLHT_155]–[BLHT_160]; §6 đường dẫn file gộp + review; §7 kết quả thực tế ID 001–161; §8 Q-13…Q-23 (Q-19 chặn một vế). Intake không đổi (không có trường trạng thái / số case / đường dẫn file case).
