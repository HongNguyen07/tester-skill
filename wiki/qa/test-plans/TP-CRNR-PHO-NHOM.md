---
id: TP-CRNR-PHO-NHOM
feature: CRNR-PHO-NHOM   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-18
status: Draft (shift-left Phase 2; đã đồng bộ sau Phase 3 gộp 18/12 — 229 case, chưa thực thi)          # Draft | Ready | Executing | Signed-off
updatedAt: 2026-12-18
lane: high-risk   # theo intake (5 flag, 2 hard gate) — Hồng xác nhận chạy tiếp Phase 2–3 (brief §7 mục 1)
caseCode: PHNH
sourcePrefix: ZPN:
---

# TP-CRNR-PHO-NHOM: Test Plan — Bổ sung vai trò phó nhóm (quyền quản trị + đồng bộ hai chiều + thông báo trong hội thoại) (Zalo Chat)

> Test plan cho feature Z07 (CR-NR ZC-024, Approved). Nguồn AC/BR = `wiki/qa/intake/INTAKE-CRNR-PHO-NHOM.md` §2 (bảng ánh xạ mã ↔ dòng nguồn: CR-01…06, NR-01/02, UF-01…03, QT1-01…14 / QT2-01…07 / QT3-01…07 (mã do intake gán cho 3 bảng §7), BR-01…BR-36, TOAST-01…06, NOTI-01…06, AC-01…AC-26, MIG-01…03) + tài liệu gốc `tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung vai trò phó nhóm.md` (updatedAt 2026-11-26; trích `ZPN:<dòng>`). Tài liệu **không có ảnh / Figma** (không có `anh/Z07-*`) → cột User Interface = —, Expected UI chỉ theo chữ ZPN (Q-07).
> Brief chung: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (quy ước §4, danh sách cấm §5, quyết định Hồng §7, bài học đợt 1–2 §8).
> **Lane high-risk (intake):** hard gate `security-test` + `cross-service-e2e`. Hồng đã duyệt chạy shift-left Phase 2–3, không thu hẹp phạm vi (brief §7 mục 1) và **duyệt toàn bộ GA-01…GA-11 của intake** (mục 2) → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định. **GA mới do planner đề xuất (GA-12, GA-13, §8) = CHƯA DUYỆT — không dùng làm căn cứ Expected.**
> **Cách hiểu "Chờ Q" đã áp:** vì GA-01, GA-03, GA-06, GA-08… đã duyệt, Q-01 và Q-03 **không** còn đánh `Chờ` hàng loạt; chỉ các vế **không có GA bù** mới `Chờ` (xem §8). Căn cứ = brief §7 mục 2 (duyệt GA) → §9.1; còn hai mặc định xử lý (thiếu công cụ Dev → `Blocked`, MIG chạy 1 lần / Round) **chưa có quyết định Hồng** → §9.2 điểm 5 và điểm 9.
> **Đồng bộ sau Phase 3 (18/12) — file case gộp `wiki/qa/test-cases/CRNR-PHO-NHOM.md`:** **229 case** = nhóm A 184 (`[PHNH_001]`–`[PHNH_184]`) + nhóm B 45 (`[PHNH_185]`–`[PHNH_229]`, 19,7%); `Chờ Q-nn` = **16** (A 9, B 7). TP ban đầu ước ~360 case / 7 part; thực tế ít hơn vì writer viết gọn (gộp các ô QT3 cùng màn, các nhánh cùng vế), **gộp bỏ 0 / chuyển nhóm 0 / case mới 0** (`_parts-CRNR-PHO-NHOM/ID-MAP.md`). Mọi ID trong TP này là **ID file gộp**; ID cũ của part (`PHNH_001…631`) chỉ còn ở `ID-MAP.md`. Các chỗ TP khác file case đã sửa theo file case (Quy ước 1…15 của file case là nguồn dữ liệu chạy); chỗ lệch có chủ đích ghi ở §7.0, §9.

## 1. Scope

- **FEAT:** Không có FEAT spine — `CRNR-PHO-NHOM (Z07)` — (1) hệ thống xét quyền quản trị cho **phó nhóm** (như trưởng nhóm trừ giải tán / chuyển quyền / thêm-gỡ phó) tại Cài đặt nhóm, Sidebar Thông tin hội thoại, đầu hội thoại, popup Thông tin nhóm, popup Nhóm chung, Sidebar Nhóm chung, card bình chọn (CR-01…05); (2) icon Xóa → icon ⋮ + popover thao tác thành viên, **Thêm phó nhóm / Gỡ vai trò phó nhóm** tại Sidebar Thành viên, ghi lên Zalo (CR-06, NR-01); (3) **đồng bộ vai trò hai chiều** Zalo Chat ↔ Zalo không tải lại trang (BR-04…08); (4) **thông báo trong đoạn chat nhóm** khi thêm/gỡ phó nhóm, thêm/xóa thành viên, đổi hình thức tham gia (NR-02, NOTI-01…05; NOTI-06 theo đổi tên nhóm hiện tại). Phạm vi: hội thoại nhóm **và cộng đồng Zalo đang hiển thị tại Zalo Chat**, trong phạm vi hội thoại user có quyền truy cập (`ZPN:33`, BR-03).
- **In scope (QA black-box)** — test depth high-risk: Happy / Edge / Error phủ đủ AC-01…AC-26 (59 kịch bản con) + BR-01…BR-36 + QT1 (14 thao tác × 3 vai) + QT2-01…07 + QT3-01…07 + TOAST-01…06 + NOTI-01…06 + MIG-01…03 + **security** + **cross-service E2E** + exploratory + a11y (nhẹ) + regression + perf-smoke (nhẹ); automation bỏ qua (chưa cấu hình), chỉ design:
  - Nhãn vai trò (Sidebar Thành viên, popup Danh sách thành viên, danh sách chọn trưởng mới) + icon ⋮ + popover 7 tổ hợp (BR-35, QT3, AC-01…03).
  - Thêm / Gỡ phó nhóm (UF-01/02, AC-04…07, BR-05, BR-17…23, TOAST-01…06) — ghi Zalo trước, Zalo xác nhận mới cập nhật.
  - Quyền phó nhóm theo QT1 từng ô ✓/✗ và điều kiện quyền Gopany đi kèm (BR-02, BR-09, 10, 13; QT2-01…04; AC-08, 10…12, 24).
  - Cài đặt nhóm: toggle "Làm nổi tin nhắn trưởng và phó nhóm", mức quyền "Chỉ trưởng và phó nhóm", quyền sửa thông tin khóa, note cuối popup, làm nổi tin theo vai trò hiện tại (CR-03, BR-11, BR-36, AC-09, 14, 21, MIG-02).
  - Đồng bộ hai chiều + kết nối lại + chuyển quyền + rời nhóm (BR-04, 06, 07, 08, 30…34, AC-13, 15…17, 22, MIG-01).
  - Nhóm chung / Sidebar Nhóm chung / tab Nhóm của tôi / xóa người được xem / bình chọn / cộng đồng (CR-04, BR-03, 14…16, AC-18…20, 26, QT2-05…07).
  - Thông báo trong hội thoại: từ Zalo Chat và từ app Zalo, nhiều thành viên một thông báo, tên gợi nhớ vs tên Zalo, "bạn", không thông báo cho dữ liệu cũ / kết nối lại (NR-02, BR-24…29, AC-23, 25, MIG-03).
  - **Security (hard gate):** không leo thang đặc quyền (QT1 ô ✗), quyền = tích (quyền Gopany × vai trò TK Zalo liên kết, BR-02), đúng cả ở tầng hiển thị lẫn tầng ép thao tác (TOAST-06, BR-08) — §5.3.
  - **Cross-service E2E (hard gate):** Gopany → Zalo (ghi vai trò, xóa/thêm thành viên) và Zalo → Gopany (sự kiện vai trò / thành viên / hình thức tham gia), kiểm chứng trên app Zalo của thành viên khác — §5.4.
  - **Phủ định ngoài phạm vi** (`ZPN:49-56`): 8 mục, mỗi mục 1 case phủ định (phân bổ theo part, §7).
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo) — gồm cơ chế đồng bộ vai trò ở tầng API, bảng quyền ở tầng API (QA chỉ ép thao tác trái quyền ở mức black-box).
- **Out of scope (theo tài liệu `ZPN:49-56`, chỉ viết case phủ định):** Thêm/Gỡ phó nhóm/Xóa khỏi nhóm tại popup Danh sách thành viên · Chuyển quyền trưởng nhóm trong popover Sidebar Thành viên · cài đặt riêng của cộng đồng (Quyền xem danh sách thành viên) · tạo cộng đồng / nâng cấp nhóm · phó nhóm tự bỏ vai trò · thông báo khi tham gia qua link/QR, rời nhóm, chuyển quyền trưởng nhóm · đổi thứ tự danh sách thành viên · đổi điều kiện quyền Thêm thành viên / Link nhóm.
- **Giữ nguyên (`ZPN:45`) — chỉ regression, không rà sâu:** quyền Quản lý nhóm, thêm thành viên, link nhóm (G008 BR05, BR15, G033 BR04) · đổi tên / avatar (G008 UC-04, BR05b; case [PHNH_195] / [PHNH_196] là **ĐO & GHI** so G008 UC-04 `G008:130-132`, `:135`, `:143`, BR17 `:302` — chưa chuyển nhóm A, CẦN Hồng quyết §9 điểm 4b) · xóa thành viên (G008 UC-06, BR08; popup xác nhận) · rời nhóm / chuyển quyền / giải tán (G008 UC-07, BR09, BR10, §10C) · Cài đặt nhóm (G026) · bình chọn (G025) · quyền gửi tin (G003 BR21) · xem lịch sử nhóm cho thành viên mới · popup Thông tin nhóm / Nhóm chung / Sidebar Nhóm chung (NRTT) · đổi tên nhóm tại đầu hội thoại (NR đổi tên nhanh) · xử lý khi TK Zalo ngắt kết nối — **ngoại trừ các thay đổi trong ZPN**.
- **Không viết case (spec khác chưa cập nhật — Đ-01…Đ-11 intake §4):** không dùng kỳ vọng "Gopany không có phó nhóm" (G026 BR01) / "chỉ trưởng nhóm" (G008, G011, NRTT cũ) làm căn cứ — theo ZPN.
- **Out of scope (thuộc feature khác cùng run):** tìm kiếm nhóm chung theo tên thành viên (Z06); hiển thị người đã xem (NR-DA-XEM-TIN-GUI); giao diện responsive (Z01/Z04). Ô tìm kiếm của Sidebar Thành viên / danh sách chọn trưởng mới chỉ dùng làm điều kiện của case (giữ từ khóa, GA-05), không kiểm cơ chế khớp chuỗi.

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-26 mỗi kịch bản con [1][2][3] ≥ 1 case. BR / QT / TOAST / NOTI / MIG **không có AC riêng** (intake §2.2) → **nhóm A**, Trace ghi BR / QT / mục (brief §4): QT1-01…14 từng ô, QT3-01…07 đủ 7 tổ hợp (AC chỉ phủ 4), BR-01, 02, 05, 08, 09…12, 17…23, 24…29, 30…34 |
| System / E2E | ✅ | Danh sách vai trò ↔ quyền ↔ nhãn ↔ popup đang mở đổi theo; ma trận QT1 × QT2 × QT3 (decision table). `cross-service-e2e` **bắt buộc**: chuỗi Gopany ↔ hub ↔ Zalo ↔ app Zalo của thành viên khác (§5.4, 10+ case E2E) |
| Regression | ✅ | `regression-scope`: 10 điểm intake §7 (xóa thành viên trưởng nhóm sau khi icon Xóa → ⋮, đổi tên/avatar, rời nhóm, Cài đặt nhóm, duyệt người xin vào, bình chọn, Nhóm chung, làm nổi tin + quyền gửi tin, tin hệ thống không tính chưa đọc, TK ngắt kết nối). Chạy tay (chưa có automation). Ứng viên automation ghi ở §3 |
| Exploratory | ✅ | High-risk + `flaky-risk`: 6 charter EX-1…EX-6 (§5.5): **5 case nhóm B dạng charter** ([PHNH_189], [PHNH_190], [PHNH_209], [PHNH_210], [PHNH_215]) + **EX-2 viết nhóm A** ([PHNH_164], GA-08 đã duyệt, chữ BR-24 — TP ban đầu xếp B) |
| Accessibility (a11y) | ✅ (nhẹ) | Chỉ phần UI mới: icon ⋮ + popover, toast, thông báo trong hội thoại, trạng thái disable popup Cài đặt nhóm. **Trần ≤ 5 case** — dùng đủ 5: A11Y-1…5 = [PHNH_186], [PHNH_187], [PHNH_203], [PHNH_225], [PHNH_191] (§5.6), nhóm B, Note "KHÔNG tính phủ"; không có Figma (Q-07) |
| Perf-smoke | ✅ (nhẹ) | **Trần ≤ 3 case** — dùng đủ 3: PERF-1…3 = [PHNH_211], [PHNH_223], [PHNH_188] (§5.6), chỉ ĐO & GHI, **không đặt ngưỡng giây** (tài liệu không có; Q-01, Q-06) |
| Security-test | ✅ (**hard gate**) | Leo thang đặc quyền, quyền = tích hai tầng, ép thao tác trái quyền (mô tả bằng lời, **không payload**, brief §5), race vai trò đổi, phạm vi hội thoại — SEC-1…SEC-15 (§5.3), **43 case gắn mã SEC** (gồm [PHNH_057], [PHNH_081] ngoài bảng TP; thống kê file case: loại Security A 33 + B 4); thủ tục ép = §3.3 |
| Cross-service E2E | ✅ (**hard gate**) | E2E-1…E2E-10 (§5.4), **29 case gắn mã E2E** chứng minh hai hệ khớp (BR-04) |

## 3. Môi trường + dữ liệu

- **Env:** môi trường `*.gopany.test` có CRM Zalo Chat (không có `.project-config.yml` → tên env cụ thể chốt lúc thực thi). Chạy chính: staging/test `*.gopany.test`; local không áp dụng (cần Zalo thật + realtime hai chiều). Trình duyệt chính Chrome desktop bản mới, cửa sổ ≥ 1366 px (responsive thuộc Z01/Z04).
- **Điều kiện hệ thống:** 1 workspace; **3 TK Zalo thật đã liên kết** (TK-B, TK-C, TK-D); **ứng dụng Zalo (di động / PC) thật cho từng TK** (App-B, App-C, App-D) để thao tác phía Zalo và kiểm chứng "trên ứng dụng Zalo thấy …" (AC-04, AC-06, AC-13, 22, 23, 25); ≥ 5 TK Zalo **không liên kết** (người phụ F1…F5, V, các "Khách Đông nn") có sẵn app để làm thành viên; ≥ 2 phiên Gopany đồng thời (2 cửa sổ ẩn danh / 2 user) cho đồng bộ nhiều phiên; socket hoạt động.
- **Tài khoản test Zalo:** dùng tài khoản test của team, không dùng dữ liệu production thật. Case bảo mật mô tả bằng lời, KHÔNG viết payload nguyên dạng (brief §5).
- **Công cụ / Entry (§5.1):** (1) **giả lập Zalo từ chối / trả lỗi** cho thêm-gỡ phó, xóa thành viên, đổi tên, duyệt, chỉnh cài đặt (TOAST-03/04/06, AC-05[1], AC-14) và **đọc log mã lỗi Zalo nguyên văn** (BR-18) — **Dev hỗ trợ (Q-14)**; (2) **thả lỗi "vượt giới hạn số phó nhóm"** (BR-18); (3) DevTools Network / HAR / frame WebSocket để quan sát gửi 1 yêu cầu (AC-07, BR-22) và đo độ trễ đồng bộ (PERF-1); (4) **công cụ ép yêu cầu trái quyền** = DevTools Network request blocking + "Copy as fetch" + chạy bản sao đã sửa định danh trong Console (khung (a)–(e), §3.3); không thấy yêu cầu HTTP → công cụ replay do Dev cung cấp; (5) ngắt kết nối TK Zalo đúng lúc (AC-05[3], BR-23, AC-22, EX-6) và nối lại; (6) quay màn hình có đồng hồ cho realtime / race; (7) DevTools throttle "Slow 3G" để giữ yêu cầu chờ Zalo xác nhận (NR-01); (8) **HOLD** = công cụ Dev **giữ sự kiện đổi vai trò từ Zalo** để Zalo Chat chưa cập nhật khi user thao tác (TOAST-06 / SEC-7 / AC-14) — §3.3, Entry §5.1.
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua; bước E2E / a11y thiết kế để sau chuyển Playwright (`qa-e2e-playwright` chỉ để thiết kế bước); API ép thao tác trái quyền: REST-assured / Karate chưa cấu hình → làm tay bằng công cụ gửi lại request (không chọn framework khác). Evidence: ảnh chụp Sidebar Thành viên / popover / popup Cài đặt nhóm / đoạn chat tại bước kiểm Expected; ảnh chụp **app Zalo** cho mọi bước "trên ứng dụng Zalo"; quay màn hình có đồng hồ cho realtime / race. **Ứng viên automation (danh sách, chưa dựng):** ma trận QT3 7 tổ hợp, QT1 ô ✗ (ẩn icon), nhãn vai trò, toggle Cài đặt nhóm theo vai trò, TOAST text, NOTI text khi Zalo đã mock.
- **Tenant / workspace:** không bật `multi-tenant-isolation` (intake). "Phạm vi hội thoại user có quyền truy cập" (`ZPN:33`) tính ở SEC-13, không phải cô lập workspace.

### 3.1 Seed chính thức (tên cụ thể — writer dùng nguyên văn trong Data / Expected, không placeholder)

**Người dùng Gopany (đăng nhập Zalo Chat web):**

| Mã | Người dùng | Quyền | Dùng cho |
| --- | --- | --- | --- |
| U-ADM | "Quản trị Phnh" — Admin / chủ workspace | Admin; thấy mọi hội thoại của TK-B, TK-C, TK-D | BR-02 (Admin qua TK thành viên thường không có quyền quản trị), QT điều kiện "Admin" |
| **U-QL** | "Vương Thị Lành" — nhân sự **có quyền Quản lý nhóm**, không phải Admin | Quyền truy cập mọi hội thoại seed (trừ N-ngoài-quyền của U-MT) | **Mặc định là "A" của tài liệu** (AC-02, 04, 06, 08, 11[1]…) |
| **U-NQ** | "Phan Văn Nhàn" — nhân sự **không** Admin, **không** quyền Quản lý nhóm | Truy cập hội thoại seed | AC-03, AC-11[2], QT1-01/08/13 điều kiện Gopany; QT3-03 (GA-03); **GA-03 ở Trace 11 case** (file case): [PHNH_009], [PHNH_011], [PHNH_018], [PHNH_019], [PHNH_026], [PHNH_055], [PHNH_092], [PHNH_126], [PHNH_129], [PHNH_130], [PHNH_151] — BA trả lời Q-03 khác → lật |
| **U-MT** | "Triệu Văn Truy" — có quyền Quản lý nhóm, **không có quyền truy cập hội thoại** nhóm **NC-4** (hội thoại NC-4 gán cho người khác) | Truy cập mọi hội thoại seed **trừ NC-4** | QT2-05 điều kiện "có quyền truy cập hội thoại nhóm" (AC-19), SEC-13 |

**Tài khoản Zalo liên kết (cột TK liên kết trong mỗi hội thoại nhóm):**

| Mã | Tên Zalo | Tên gợi nhớ đặt trong Gopany | Ghi chú |
| --- | --- | --- | --- |
| TK-B (= "B") | "Trần Bảo Long" | **B2 = "Anh Long TP"** (đặt tại hội thoại của TK-D; TK-B / TK-C không đặt) | Mặc định **trưởng nhóm** |
| TK-C (= "C") | "Phạm Minh Châu" | **không có** (C1 = tên Zalo, AC-06) | Mặc định **phó nhóm** (đổi theo group) |
| TK-D (= "D") | "Dương Quốc Đạt" | **D2 = "Đạt Kế toán"** (đặt tại hội thoại của TK-B và TK-C) | Mặc định **thành viên thường** |

> Nếu env dùng chung một bảng tên gợi nhớ cho cả workspace (không theo từng TK) → lần chạy ghi chênh lệch vào Actual, không đổi Expected. Tên gợi nhớ vs tên Zalo của cùng người **khác hẳn nhau** ("Đạt Kế toán" ≠ "Dương Quốc Đạt") để phân biệt BR-26 / BR-28.

**Thành viên không liên kết (có app Zalo do QA cầm):** E "Đỗ Khánh Ly" · G "Lê Minh Giang" · H "Huỳnh Gia Hân" (người tạo bình chọn) · **V "Tăng Hữu Việt"** (người được xem ở Nhóm chung) · pool người ngoài nhóm: **F1 "Mai Quỳnh Phương"** (= "F" trong AC-12, 24, 25), **F2 "Kiều Anh Tuấn"** (= "G" thứ hai trong AC-25[1]), F3 "Ngô Thảo Vy", F4 "Quách Đức Huy", F5 "Tạ Bích Ngọc" · "Khách Đông 01" … "Khách Đông 22" (thành viên nhóm đông người).

**Nhóm / cộng đồng (tạo bằng app Zalo trước khi chạy; mỗi nhóm = 1 hội thoại cho từng TK liên kết có mặt):**

| Nhóm | Vai (trưởng / phó / thường) | TK liên kết có mặt | Tính chất | Dùng cho part (nhãn part gốc P1…P7 — ID thực xem §7.0, ID-MAP) |
| --- | --- | --- | --- | --- |
| **N1** "Nhóm PN Điều hành" | B / **C, E** / D, G, H | TK-B, TK-C, TK-D | **Chỉ đọc** (không đổi vai, không đổi tên) — baseline cho nhãn, popover, hiển thị quyền. **BL-ORD** = ảnh thứ tự dòng Sidebar Thành viên (BL-ORD-SB) và popup Danh sách thành viên (BL-ORD-DS) của N1 tại hội thoại TK-B, **chụp trước khi deploy CR** (AC-01 "thứ tự giữ nguyên"); thiếu BL-ORD → ghi "thiếu baseline" ở Actual, vế "thứ tự không đổi khi vai đổi" vẫn kiểm đủ ở [PHNH_005] | P1, P3 |
| **N2** "Nhóm PN Thêm Gỡ" | **KP-N2**: B / C / D, E, G, H (F1…F5 ngoài nhóm) | TK-B, TK-C, TK-D | Đổi vai được, **mỗi case tự khôi phục** (thêm ↔ gỡ). **KP-N2-P7** = KP-N2 + "Duyệt thành viên" **tắt** + tên nhóm chuẩn "Nhóm PN Thêm Gỡ" — dùng cho các case thông báo ([PHNH_162]–[PHNH_184], [PHNH_222]–[PHNH_229]); trạng thái duyệt của N2 trước đây TP chưa ghi | P2 (Thêm / Gỡ phó), P7 (thông báo, NOTI-05 bật / tắt duyệt thay N4) |
| **N3** "Nhóm PN Thành viên" | B / C, E / D, G, H | TK-B, TK-C, TK-D | **"Duyệt thành viên" TẮT** (TP trước chưa ghi); avatar "avatar-pn-01.png". Xóa / thêm thành viên, đổi tên (về "Nhóm PN Thành viên"), avatar ("avatar-pn-01.png" ↔ "avatar-pn-02.png"); khôi phục theo Quy ước 9 file case: thêm lại thành viên bằng App-B, người vốn là phó (E) → bổ nhiệm lại phó trên App-B, kiểm SB(N3, TK-B) về seed; case N3 chạy tuần tự | P1 (xóa), P3 |
| **N4** "Nhóm PN Cài đặt" | B / C / D, G, H | TK-B, TK-C, TK-D | **Bật duyệt qua link**, F1 "Mai Quỳnh Phương" + F3 "Ngô Thảo Vy" **đang chờ duyệt**; bình chọn P đang mở **"Chọn địa điểm tất niên"** (do H tạo; lựa chọn "Nhà hàng Hồng Phúc" / "Quán Lá Xanh"; kết quả **ẩn** = tùy chọn "Ẩn kết quả khi chưa bình chọn" bật; phiếu seed PV: H, G đã chọn "Nhà hàng Hồng Phúc"; TK-B, TK-C, TK-D **chưa** bỏ phiếu). **BL-N4** (= §3.2.5): 3 toggle bật / bật / bật; "Quyền sửa thông tin nhóm" = "Chỉ trưởng và phó nhóm" kèm khóa; 4 quyền đổi được = "Tất cả mọi người" — **thống nhất theo §3.2.5** (dòng "5 quyền = Tất cả mọi người" của TP trước tự mâu thuẫn §3.2.5 và không dùng cho case). Case Cài đặt nhóm **không gạt** "Duyệt thành viên" của N4 (giữ F1, F3 chờ duyệt; toggle duyệt kiểm ở N5 [PHNH_091], NOTI-05 ở N2). Đổi cài đặt rồi khôi phục về BL-N4 (kiểm bằng CD(N4, TK-B)). Link N4 (LK-N4) lấy trên App-B; XV(Fx) = Fx mở LK-N4 gửi yêu cầu → vào danh sách chờ | P3 (duyệt, gửi tin…), P4, **P5 (SEC-7 duyệt dùng N4 / F3 — [PHNH_122])**, P6 (bình chọn) |
| **N5** "Nhóm PN Làm Nổi" | B / C / D | TK-B, TK-C, TK-D | Toggle làm nổi **bật**; tin seed: B "Lịch họp tuần: thứ Hai 9h", C "Báo cáo doanh số đã gửi email", D "Em đã nộp hồ sơ ạ"; đổi vai C, D rồi khôi phục | P4 (AC-21) |
| **N6-01 … N6-06** "Nhóm PN Rời 01…06" | B / C, E / D, G | TK-B, TK-C, TK-D (TK-D có mặt ở mọi nhóm; case chọn TK nào để mở) | **Tiêu hao** — mỗi case dựng nhóm mới (tên theo số), dựng mới mỗi Round; 01 → AC-16[1] [PHNH_125]; 02 → AC-16[2] [PHNH_126] (user không Admin, không Quản lý nhóm — GA-03); 03 → phó rời AC-17 (TK-C) [PHNH_129] (GA-03), thành viên thường rời [PHNH_130] (GA-03); 04 → tìm kiếm GA-05 [PHNH_127], [PHNH_128] (không tiêu hao, tự khôi phục); 05 → chuyển quyền AC-15 [PHNH_123], [PHNH_124]; 06 → rời im lặng BR-33 [PHNH_132] rồi [PHNH_133] | P5 |
| **N7** "Nhóm PN Một Người" | còn 1 thành viên (TK-D) | TK-D | **Cách dựng (ngay trước [PHNH_131])**: App-B tạo nhóm gồm B, D, G → G rời trên App-G → B rời trên App-B và chọn D làm trưởng nhóm mới → còn TK-D (TK-D là trưởng nhóm). **Tiêu hao**; BR-32 (toast giải tán "Đã giải tán nhóm", `G008:191`) | P5 |
| **N8** "Nhóm PN Đồng bộ" | **KP-N8**: B / **E** / **C**, D, G, H (C **thường**) | TK-B, TK-C, TK-D | Đổi vai ở App-B (Zalo) rồi khôi phục; baseline: E phó, C thường (AC-22). **TK-C tạm làm phó N8** (App-B thêm, case tự gỡ lại) cho E2E-6 [PHNH_114], SEC-7 [PHNH_120], [PHNH_121], [PHNH_214]; thông báo sinh khi khôi phục không tính vào case sau | P5 |
| **N9** "Nhóm PN Đông Người" | B / C / D + "Khách Đông 01…22" (thường) — 25 thành viên | TK-B, TK-C, TK-D | Danh sách đủ dài để **cuộn** (AC-04 "giữ vị trí cuộn", UF-01 step 4) | P1, P2 |
| **N10** "Nhóm PN Di trú" | B / C / D | TK-B, TK-C, TK-D | **Phải tồn tại TRƯỚC khi deploy CR** (MIG): C đã là phó nhóm; Quyền gửi tin nhắn + Quyền ghim = "Chỉ trưởng nhóm"; toggle làm nổi "Làm nổi tin nhắn trưởng nhóm" **bật**; có sẵn vài tin hệ thống. **Baseline chụp trước deploy: BL-N10** (popup Cài đặt nhóm N10 tại hội thoại TK-B + màn cài đặt nhóm trên App-B → MIG-02) và **BL-N10-CHAT** (phần cuối đoạn chat N10 tại hội thoại TK-B, TK-C, TK-D → MIG-03). Env đã deploy mà chưa có nhóm này → case MIG `Blocked (môi trường)`, không đổi Expected. MIG-01 [PHNH_134], MIG-02 [PHNH_109], MIG-03 [PHNH_179] | P4 (MIG-02), P5 (MIG-01), P7 (MIG-03) |
| **NC-1** "Nhóm Chung Việt 1" | **C** / — / D, V | TK-C, TK-D | V **thường**; TK-C = trưởng | P6 |
| **NC-2** "Nhóm Chung Việt 2" | B / **C** / D, V | TK-C, TK-D | V thường; TK-C = phó (= "N1" của AC-19) | P6 |
| **NC-3** "Nhóm Chung Việt 3" | B / — / C, D, V | TK-C, TK-D | V thường; TK-C & TK-D = thường | P6 |
| **NC-4** "Nhóm Chung Việt 4" | B / **C, V** / — | TK-C | V **phó**; TK-C = phó (= "N2" của AC-19); **U-MT không có quyền truy cập** | P6 |
| **NC-5** "Nhóm Chung Việt 5" | **C** / V / B | TK-C | V phó; TK-C = trưởng (QT1-07 trưởng xóa phó) | P6 |
| **CD-1** "Cộng đồng PN Mẫu" | B (trưởng cộng đồng) / C (phó cộng đồng) / D | TK-B, TK-C, TK-D | Cộng đồng Zalo hiển thị tại Zalo Chat (AC-26, BR-03); **F5 "Tạ Bích Ngọc" vào CD-1 bằng App-B** ([PHNH_157]); cộng đồng **quy mô lớn = CD-L** (chờ Q-13 về cách dựng; [PHNH_217], [PHNH_218] `Chờ Q-13`) | P6 |
| **NP3** "Nhóm PN Nháp P3" (**dữ liệu tự đặt của writer**) | B / C / D, G | TK-B, TK-C, TK-D | Dựng bằng App-B trước [PHNH_056]; **đích ép giải tán / chuyển quyền** ([PHNH_056]–[PHNH_058]) thay N1 (nếu lỗ hổng tồn tại, ép giải tán sẽ phá N1) — **lệch TP §5.3 SEC-1/SEC-2 có chủ đích**; **tiêu hao**: cuối Round App-B giải tán NP3, Round sau dựng lại | P3 (SEC-1, SEC-2, SEC ngoài bảng [PHNH_057]) |

- Hội thoại 1:1 để mở Nhóm chung: TK-C ↔ V, TK-D ↔ V (V "Tăng Hữu Việt" không là thành viên N1…N10).
- **Entry nhóm chung (Quy ước 2):** (a) V **không** là bạn Zalo của TK-C (hội thoại 1:1 TK-C ↔ V có nhãn "Người lạ" + chip Nhóm chung, `NRTT:80`); (b) V **không** có tên gợi nhớ ở hội thoại của TK-C, TK-D → {Tên hiển thị} của V = "Tăng Hữu Việt"; (c) phiếu seed PV của bình chọn P: H và G đã chọn "Nhà hàng Hồng Phúc"; TK-B, TK-C, TK-D **chưa** bỏ phiếu (không bỏ phiếu bằng ba TK này); (d) F5 là bạn Zalo của TK-B. Danh sách Nhóm chung sắp theo hoạt động gần nhất (`NRTT:477`) → Expected chỉ khẳng định **tập** dòng, không khẳng định thứ tự.
- **Entry kết bạn Zalo (Quy ước 13):** F1, F2, F3, F4, F5 là bạn Zalo của TK-B (App-B thêm được nhiều người một lần); **F4 là bạn của TK-C** (AC-24 dùng F4 "Quách Đức Huy" thay F1 vì F1 đang chờ duyệt ở N4 — [PHNH_082]); **F5 là bạn của TK-B, TK-C, TK-D**; **F3 là bạn Zalo của G** ([PHNH_182]); App-F4 là điện thoại để quét mã QR ([PHNH_180]). Không kết bạn được → tìm theo SĐT của TK Zalo, ghi SĐT vào Data khi chạy.
- **Khôi phục (Quy ước 9):** bình chọn P (sau [PHNH_155] / khi P bị kết thúc) → trên App-H tạo lại "Chọn địa điểm tất niên" (phương án "Nhà hàng Hồng Phúc" / "Quán Lá Xanh", bật "Ẩn kết quả khi chưa bình chọn"), App-H và App-G chọn "Nhà hàng Hồng Phúc" (phiếu PV); Nhóm chung → thêm V lại bằng app của trưởng nhóm (App-C cho NC-1, NC-5; App-B cho NC-2, NC-3, NC-4; V vốn là phó ở NC-4, NC-5 → bổ nhiệm lại phó); N4 người chờ duyệt → App-B xóa Fx khỏi N4 rồi XV(Fx) lại (F1 / F3 của seed).
- **Nội dung / dữ liệu phụ:** nháp / tin gửi thử "Báo cáo tuần 51 đã gửi" (QT1-11 gửi tin); tin cần ghim "Tin cần ghim PN-01" (TK-B gửi vào N4 trước case ghim nếu chưa có); ghi chú "Ghi chú PN-01"; danh thiếp: của "Mai Quỳnh Phương"; nhãn dán: nhãn đầu tiên của bộ mặc định.
- **Dữ liệu tự đặt của writer (Quy ước 12 — bổ sung vào seed):** tên tạm `Nhóm PN TV P3` / `Nhóm PN TV P3B`; tin mốc `Tin mốc PN-P3 trước duyệt` / `Tin mốc PN-P3 sau duyệt`; bình chọn `Chọn ngày họp PN-P3` (`Thứ Hai`, `Thứ Ba`), `Chọn món PN-P3` (`Cơm`, `Phở`), `Chọn giờ họp PN-P6` (`8 giờ`, `9 giờ`; TK-D tạo ở N4 — [PHNH_153]); nhắc hẹn `Nhắc họp PN-P3` / `Nhắc thử PN-P3` (loại "Mọi người", ngày hôm sau 09:00); tin `Tin thử mức Tất cả PN-P3`; chuỗi 100 ký tự = `PNP3` lặp 25 lần, 101 ký tự = chuỗi đó + `X` ([PHNH_196]); từ khóa tìm nhóm `Việt 2` ([PHNH_215]), `Việt 4` ([PHNH_216]); tên nhóm đổi tạm "Nhóm PN Thêm Gỡ P7" ([PHNH_178]); NP3; CD-L.

### 3.2 Đáp án chuẩn (tính được từ seed — writer dùng để viết Expected)

> **Ghi chú tính toán:** repo hiện không có công cụ chạy script cho planner (agent này không có shell) → các bảng dưới **tính tay từ seed** và được dò chéo hai lần; writer không cần script. Quy tắc tìm kiếm / khớp chuỗi của Sidebar Thành viên **không có trong ZPN** → chỉ dùng từ khóa có đáp án **không phụ thuộc** cách khớp (có dấu / không dấu, khớp tên Zalo hay tên gợi nhớ), đã dò ở bảng 3.2.7.

**3.2.1 Nhãn + icon ⋮ + popover (N1, QT3-01…07, AC-01, AC-02, AC-03, BR-35).** Sidebar Thành viên của N1 (mọi TK): B **Trưởng nhóm**; C, E **Phó nhóm**; D, G, H **Thành viên**. Popup Danh sách thành viên: C, E có nhãn Phó nhóm; B, D, G, H "theo hiện tại"; **không có icon ⋮** ở mọi dòng. Thứ tự danh sách: **không khẳng định thứ tự tuyệt đối** (ZPN chỉ nói "giữ nguyên") — case chụp thứ tự trước/sau và so sánh.

| TK liên kết (hội thoại N1) | User thao tác | Dòng có icon ⋮ | Popover từng dòng | QT3 |
| --- | --- | --- | --- | --- |
| TK-B (trưởng) | U-QL (Quản lý nhóm) hoặc U-ADM | **5**: C, E, D, G, H (dòng B của chính TK: không) | C, E: "Gỡ vai trò phó nhóm", "Xóa khỏi nhóm" · D, G, H: "Thêm phó nhóm", "Xóa khỏi nhóm" | 01, 02 |
| TK-B (trưởng) | **U-NQ** (không Admin, không Quản lý nhóm) | **5** | mọi dòng chỉ "Xóa khỏi nhóm" (không "Thêm phó nhóm" / "Gỡ vai trò phó nhóm") | 03 (GA-03), AC-03 |
| TK-C (phó) | bất kỳ (kể cả U-NQ) | **3**: D, G, H | chỉ "Xóa khỏi nhóm"; **không** icon ở B, E (phó khác), C (chính mình) | 04, 05, 07 |
| TK-D (thường) | bất kỳ (kể cả U-ADM) | **0** | — | 06 (BR-02) |

**3.2.2 Thông báo / toast (tính từ seed; tên in đậm theo `ZPN:232`; "Tên người thực hiện" không khẳng định in đậm).**

| Tình huống | Hội thoại / TK xem | Expected chuẩn |
| --- | --- | --- |
| AC-04: thêm D làm phó tại Zalo Chat (N2) | TK-B | Toast `Đã thêm Đạt Kế toán làm phó nhóm.` · NOTI-01 `**Đạt Kế toán** đã được bổ nhiệm thành phó nhóm` · dòng D nhãn Phó nhóm |
| AC-06: gỡ C (N2; C không có tên gợi nhớ) | TK-B | Toast `Đã gỡ vai trò phó nhóm của Phạm Minh Châu.` · NOTI-02 `**Phạm Minh Châu** đã không còn là phó nhóm` |
| TOAST-03 / 04 / 05 / 06 | — | `Không thể thêm phó nhóm. Vui lòng thử lại.` · `Không thể gỡ vai trò phó nhóm. Vui lòng thử lại.` · `Người này không còn trong nhóm.` · `Bạn không còn quyền thực hiện thao tác này.` |
| AC-23[2]: TK-B xóa C khỏi nhóm (N2 sau khi C phó) | TK-B | NOTI-04 `**Phạm Minh Châu** được bạn xóa khỏi nhóm`; **không** NOTI-02 |
| AC-24: TK-C (phó) thêm **F4 "Quách Đức Huy"** vào N4 (bật duyệt) — **thay F1** (F1 đang chờ duyệt ở N4; thêm người đang chờ duyệt là tình huống riêng [PHNH_200], Q-27) — [PHNH_082] | TK-C | F4 vào ngay (không ở danh sách chờ); NOTI-03 `**Quách Đức Huy** được bạn thêm vào nhóm` |
| AC-25[1]: App-B thêm F1 + F2 một lần (N2) | TK-D | **1** thông báo `**Mai Quỳnh Phương**, **Kiều Anh Tuấn** được Anh Long TP thêm vào nhóm` (**[PHNH_169] không chấm thứ tự hai tên** — GA-12 chưa duyệt, Q-19; thứ tự chỉ ĐO & GHI ở [PHNH_224] nhóm B; ví dụ AC-25 "Mai Quỳnh Phương, Kiều Anh Tuấn" chỉ để tham khảo, lệch thứ tự ghi Actual, không coi Fail) |
| AC-25[2]: App-B xóa H (N2) | TK-D | `**Huỳnh Gia Hân** được Anh Long TP xóa khỏi nhóm` |
| AC-25[3] / NOTI-05: bật / tắt duyệt qua link (**dùng N2 thay N4**, [PHNH_171]; N2 ở KP-N2-P7 = duyệt tắt → bật rồi tắt lại) | mọi TK | Bật: `Hình thức tham gia nhóm được thay đổi thành "Cần phê duyệt".` · Tắt: `… thành "Không cần phê duyệt".` |
| BR-28 người thực hiện = TK liên kết | TK-B | "bạn" · người khác thực hiện: tên gợi nhớ nếu có, không thì tên Zalo (vd TK-B xem D thêm người → "Đạt Kế toán"; TK-D xem B thực hiện → "Anh Long TP") |

**3.2.3 Danh sách chọn trưởng mới (N6-01/02, AC-16, BR-31, GA-05):** thành viên còn lại của N6-0x (sau khi B rời) = C, E (phó), D, G → danh sách **4 dòng**: **C "Phạm Minh Châu" và E "Đỗ Khánh Ly" đứng đầu, kèm nhãn Phó nhóm**; D và G Lê Minh Giang đứng sau (không nhãn Phó nhóm). **Chữ tên của D ở danh sách này không khẳng định:** TP trước ghi "Dương Quốc Đạt" (tên Zalo) nhưng tại hội thoại TK-B D có tên gợi nhớ "Đạt Kế toán" (Quy ước 5) → **case nhận diện dòng theo người, không khẳng định chữ tên D** (Quy ước 5 file case; áp cho các case chọn trưởng mới [PHNH_125], [PHNH_126]; [PHNH_126] dùng user không Admin, không Quản lý nhóm — dựa **GA-03**, Trace QT1-14 · GA-03); G "Lê Minh Giang" và C, E không có tên gợi nhớ nên giữ nguyên. **Thứ tự giữa C với E và giữa D với G: không khẳng định** (theo hiện tại; chỉ khẳng định tập phó đứng trước tập thường). [1] chọn C → C Trưởng nhóm, không còn Phó nhóm; [2] chọn D → D Trưởng nhóm, C, E vẫn Phó nhóm.
Với ô tìm kiếm trong danh sách (N6-04, GA-05) xem 3.2.7.

**3.2.4 Nhóm chung / tab Nhóm của tôi (popup Nhóm chung của V "Tăng Hữu Việt", AC-18, 19, BR-16, QT2-05/06; người xem U-QL có quyền truy cập NC-1…5):**

| Nhóm | Vai TK-C | Vai V | Tab "Nhóm của tôi" (TK-C) | Icon "…" khi hover (TK-C, U-QL) | Lý do |
| --- | --- | --- | --- | --- | --- |
| NC-1 | trưởng | thường | có | **có** | QT1-07 trưởng ✓ |
| NC-2 | phó | thường | có | **có** (popover: "Xóa khỏi nhóm", "Chọn nhiều nhóm") | QT1-07 phó, V thường ✓ (AC-19 "N1") |
| NC-3 | thường | thường | **không** | không | thường ✗ |
| NC-4 | phó | **phó** | có | **không** | phó chỉ xóa V là thường (AC-19 "N2") |
| NC-5 | trưởng | phó | có | **có** | trưởng xóa được phó |

- **TK-C xem V:** tab **Tất cả** = NC-1, NC-2, NC-3, NC-4, NC-5 (5 dòng); tab **Nhóm của tôi** = NC-1, NC-2, NC-4, NC-5 (4 dòng; NC-3 chỉ ở Tất cả). Hiển thị hai tab.
- **TK-D xem V** (AC-18[2]): chung với V chỉ NC-1, NC-2, NC-3 (D thường cả ba) → **không hiển thị tab**, **một danh sách 3 dòng** NC-1, NC-2, NC-3; không icon "…" ([PHNH_136]). **TK-D không vào được chế độ chọn nhiều** (không có icon "…" nên không có mục "Chọn nhiều nhóm"; TP trước ghi "checkbox của 3 nhóm bị disable" cho TK-D là sai tiền điều kiện) → **case chế độ chọn nhiều dùng TK-C với NC-3 / NC-4** ([PHNH_142]): checkbox NC-1, NC-2, NC-5 enable; NC-3, NC-4 disable + dòng nhạt (QT2-05); "Chọn tất cả" chỉ chọn 3 nhóm đủ điều kiện, nút "Xóa khỏi nhóm (3)".
- **U-MT** (không quyền truy cập NC-4): danh sách / điều kiện của NC-4 → **ĐO & GHI** (Q-21: ẩn hay hiển thị nhạt); không khẳng định.

**3.2.5 Cài đặt nhóm (BR-36, AC-09, QT1-09, QT2-04):** control trong popup: 3 toggle ("Làm nổi tin nhắn trưởng và phó nhóm", "Thành viên mới xem được tin gửi gần đây", "Duyệt thành viên") + 5 quyền ("sửa thông tin nhóm" 🔒 luôn "Chỉ trưởng và phó nhóm", "tạo ghi chú, nhắc hẹn", "tạo bình chọn", "ghim tin nhắn", "gửi tin nhắn" — mỗi quyền 2 mức "Tất cả mọi người" / "Chỉ trưởng và phó nhóm"). Baseline N4: 3 toggle **bật / bật / bật**; 4 quyền đổi được = "Tất cả mọi người". Enable / disable: TK-B và TK-C → enable; TK-D (kể cả U-ADM = BR-02) → disable + note cuối popup chứa "trưởng và phó nhóm" (**chữ đầy đủ của note: Q-08**, Expected chỉ khẳng định cụm "trưởng và phó nhóm").

**3.2.6 Làm nổi tin (N5, BR-36, AC-21; GA-06):** toggle bật. [1] không đổi vai: tin B ("Lịch họp tuần: thứ Hai 9h") và tin C ("Báo cáo doanh số đã gửi email") **nổi bật**, tin D ("Em đã nộp hồ sơ ạ") **thường**. [2] sau khi B gỡ phó của C: tin B nổi bật; **tin C đã gửi (kể cả trước khi bị gỡ) thành tin thường**. [3] sau khi B thêm D làm phó (khôi phục [2] trước): tin B, C nổi bật; **tin D đã gửi trước đó nổi bật**. Toggle tắt → cả ba loại hiển thị như tin thường. Chi tiết "chìa khóa xám" → `Chờ Q-11`.

**3.2.7 Từ khóa tìm kiếm trong dữ liệu seed (dò tay, không phụ thuộc quy tắc khớp):**

| Ngữ cảnh | Từ khóa | Kết quả đúng | Dò trùng chuỗi (có / không dấu, tên Zalo / tên gợi nhớ) |
| --- | --- | --- | --- |
| Sidebar Thành viên N9 (UF-01/02 step 4, AC-04 vị trí cuộn) | "Khách Đông" | **22** dòng "Khách Đông 01…22" | B "Trần Bảo Long" / "Anh Long TP", C "Phạm Minh Châu", D "Dương Quốc Đạt" / "Đạt Kế toán": **không chứa** "khách" hay "dong"/"đông" → không lẫn; dùng "Khách Đông", **không** dùng "Đông 1" (khớp 10 dòng 10–19, cách đếm phụ thuộc quy tắc) |
| Sidebar Thành viên N1 (giữ từ khóa khi Esc) | "Châu" | **1** dòng C "Phạm Minh Châu" | không có tên Zalo / gợi nhớ khác chứa "châu" / "chau" (E "Đỗ Khánh Ly", G "Lê Minh Giang", H "Huỳnh Gia Hân", D, B) |
| Danh sách chọn trưởng mới N6-04 (GA-05) | "Minh" | **2** dòng: **C "Phạm Minh Châu" (nhãn Phó nhóm) đứng trước G "Lê Minh Giang"** | E "Đỗ Khánh Ly", D "Dương Quốc Đạt" / "Đạt Kế toán" không chứa "minh"; cả hai dòng khớp đều chứa "Minh" **nguyên dấu** nên đúng ở cả chế độ có / không dấu. **Cố tình để C (phó) và G (thường) cùng khớp** để kiểm "phó nhóm còn lên đầu khi lọc" |

> **Cách tránh lỗi seed §3.6 Z06 (đợt 2):** tên TK nguồn (B, C, D) **không** chứa từ khóa dùng cho tìm kiếm (trừ khi người đó chính là kết quả mong đợi, đã ghi); tên dùng chung ("Minh") dùng **có chủ đích** cho đúng 2 dòng; "Khách Đông" không trùng tên nào ngoài 22 dòng của nhóm.

**3.2.8 Ma trận QT1 theo seed (decision table — nguồn cho P1/P3/P5/P6):** mỗi ô ✓/✗ của 14 thao tác × 3 vai (phó / thường / trưởng đối chứng) ánh xạ sang seed như sau — nhóm A, Trace `QT1-nn`:

| QT1 | Thao tác | Nhóm dùng | Phó (TK-C) | Thường (TK-D) | Part gốc (ID thực: §7.0 / ID-MAP) |
| --- | --- | --- | --- | --- | --- |
| 01 | Thêm/Gỡ phó nhóm | N2 | ✗ (popover không có mục) | ✗ | P2 |
| 02 | Chuyển quyền trưởng | N6-05 / N1 | ✗ (Sidebar Thông tin hội thoại không có thao tác) | ✗ | P3 |
| 03 | Giải tán nhóm | N1 | ✗ | ✗ | P3 |
| 04 | Xóa thành viên thường | N3 | ✓ | ✗ | P1 |
| 05 | Xóa phó nhóm | N3 | ✗ (E: không icon) | ✗ | P1 |
| 06 | Xóa trưởng nhóm | N1 | ✗ (B: không icon) cho mọi vai | ✗ | P1 |
| 07 | Xóa người được xem (Nhóm chung) | NC-1…5 | ✓ khi V thường (NC-2), ✗ V phó (NC-4) | ✗ (NC-3) | P6 |
| 08 | Đổi tên / avatar | N3 | ✓ (cần U-QL / U-ADM) | ✗ | P3 |
| 09 | Chỉnh Cài đặt nhóm | N4 | ✓ | chỉ xem | P4 |
| 10 | Duyệt / Từ chối người xin vào | N4 | ✓ | ✗ | P3 |
| 11 | Gửi tin / ghim / bình chọn / ghi chú / danh thiếp, nhãn dán khi quyền ở "Chỉ trưởng và phó nhóm" | N4 | ✓ | ✗ | P3 |
| 12 | Kết thúc bình chọn người khác tạo, xem kết quả ẩn | N4 (bình chọn của H) | ✓ | ✗ | P6 |
| 13 | Thêm thành viên, Link nhóm | N3 / N4 | không xét vai trò; cần quyền Quản lý nhóm | cùng | P3 |
| 14 | Rời nhóm | N6-xx | ✓ (không chọn người thay) | ✓ | P5 |

### 3.3 Thủ tục ép yêu cầu trái quyền / HOLD / ngắt-nối kết nối (chép từ Quy ước 8 của file case — mô tả bằng lời, KHÔNG payload)

Hợp nhất các thủ tục TT-EP, TT-EP2, TT-EP3, TT-ES, TT-EL, TT-EN + HOLD; áp cho mọi case SEC "ép" (§5.3). Chuỗi độc hại ở [PHNH_222] mô tả bằng lời ("chuỗi có thẻ script"), **không** ghi nguyên dạng (brief §5).

- **Khung chung (a)–(e)** cho mọi nhánh TT-E…: (a) trong cửa sổ của user **hợp lệ** ghi ở nhánh / case, mở DevTools → Network, bật Preserve log; mở DevTools → More tools → Network request blocking, thêm mẫu chặn tất cả (`*`) và bật; (b) thực hiện **thao tác hợp lệ** của nhánh → yêu cầu bị DevTools chặn (trạng thái "blocked:devtools") = **yêu cầu mẫu**; toast / thông báo lỗi do chặn không chấm; (c) tắt chặn, tải lại trang, kiểm thao tác **không** xảy ra (nếu đã xảy ra thật → khôi phục theo Quy ước 9 rồi làm lại); (d) trên yêu cầu mẫu chọn Copy → Copy as fetch; lấy định danh hội thoại / nhóm / thành viên / tài khoản liên kết đích từ response danh sách hội thoại / danh sách thành viên trong Network (tìm theo tên); chỉ sửa phần định danh (và trường ghi ở case), giữ nguyên phần còn lại; nếu cửa sổ chạy là user khác user lấy mẫu → mở đúng hội thoại của user đó, thay thông tin xác thực trong bản sao bằng của user đó (lấy từ một yêu cầu bất kỳ của cửa sổ đó); (e) chạy bản sao **một lần** trong Console của cửa sổ ghi ở case; lưu HAR + status + body response làm Evidence.
- **Phản hồi khi bị từ chối** (status / toast / mã lỗi) không có trong ZPN → không khẳng định, ghi Actual (**Q-22**); riêng Cài đặt nhóm: chữ toast là **Q-08**. **Bất kỳ yêu cầu ép nào thành công = leo thang đặc quyền, Blocker chặn sign-off** (§5.2).
- Thao tác không đi qua HTTP (không thấy yêu cầu mẫu trong Network) → dùng công cụ replay Dev cung cấp; không có → case `Blocked (môi trường)` (§5.1: SEC là hard gate, không được bỏ qua).
- **TT-EP** (xóa thành viên): mẫu **R0** = tại hội thoại N3 của TK-C, icon ⋮ dòng G → "Xóa khỏi nhóm" → "Xác nhận"; (c) kiểm G vẫn trong Sidebar Thành viên N3 và trên App-G. Dùng ở [PHNH_021], [PHNH_022].
- **TT-EP2** (thêm / gỡ phó): **R-THEM** = SB(N2, TK-B) → icon ⋮ dòng D → "Thêm phó nhóm"; **R-GO** = icon ⋮ dòng C → "Gỡ vai trò phó nhóm"; (c) kiểm N2 vẫn KP-N2 ở Sidebar Thành viên và trên App-B. Dùng ở [PHNH_048], [PHNH_049], [PHNH_050] (+ biến thể cộng đồng R-THEM-CD ở [PHNH_159]).
- **TT-EP3** (giải tán, chuyển quyền, đổi tên / avatar, duyệt / từ chối, thêm thành viên, Link nhóm): mẫu = thao tác hợp lệ ghi ở case (vd R-GT giải tán NP3, R-DT đổi tên N3 thành `Nhóm PN TV P3`), chép bằng "Copy as fetch"; (d) trong cửa sổ của user **cần ép** mở đúng hội thoại ghi ở case, lấy định danh từ yêu cầu mạng của cửa sổ này. Dùng ở [PHNH_056]–[PHNH_058], [PHNH_064], [PHNH_065], [PHNH_081], [PHNH_086], [PHNH_087].
- **TT-ES** (chỉnh Cài đặt nhóm): (b) tại hội thoại N4 của TK-C (vai phó, hợp lệ) mở CD(N4, TK-C), bấm "Quyền tạo bình chọn" → "Chỉ trưởng và phó nhóm" → "Lưu" → bị chặn = **R1**; lặp với "Quyền ghim tin nhắn" để có **R1'** (so R1 với R1' để nhận ra trường chỉ quyền); (c) mở CD(N4, TK-B) kiểm hai quyền vẫn "Tất cả mọi người" (đã đổi thật → đưa về BL-N4 rồi làm lại); (e) sửa trường hội thoại đích / quyền / mức theo case. Dùng ở [PHNH_096], [PHNH_099].
- **TT-EL** (bật lại điều khiển đã khóa ngay trên giao diện): (a) DevTools → Elements, dùng công cụ chọn phần tử để chọn điều khiển cần ép; (b) xóa thuộc tính disabled (và aria-disabled nếu có) ở phần tử đó và ở phần tử bao ngoài nếu phần tử bao ngoài mang trạng thái khóa; (c) bấm điều khiển trên trang. Không bỏ được trạng thái khóa (điều khiển vẫn không phản hồi, không phát sinh yêu cầu trong Network) → ghi Actual "không ép được qua UI", chấm `NA`. Dùng ở [PHNH_097], [PHNH_100].
- **TT-EN** (Nhóm chung / bình chọn / cộng đồng): (a) trong W1; (b) thao tác hợp lệ ghi ở case (vd TK-C xóa V khỏi NC-2 tại popup Nhóm chung → bấm "Đồng ý"); (c) đã xảy ra thật → khôi phục theo Quy ước 9. Dùng ở [PHNH_147], [PHNH_148], [PHNH_154], [PHNH_159].
- **Công cụ Dev (Q-14):** case có dòng Note "Công cụ: Q-14" cần Dev giả lập (Zalo trả lỗi / từ chối khi thêm / gỡ phó hoặc chỉnh cài đặt; vượt giới hạn số phó + đọc log mã lỗi nguyên văn; bỏ người thực hiện khỏi sự kiện). **HOLD** = công cụ Dev **giữ sự kiện đổi vai trò từ Zalo về một hội thoại** để Zalo Chat chưa cập nhật khi user thao tác (TOAST-06: [PHNH_044], [PHNH_045], [PHNH_101], [PHNH_120]–[PHNH_122]). Thiếu công cụ → khi chạy ghi `Blocked (Chờ Q-14)` theo §5.1, **Expected giữ nguyên**, không bỏ qua trong sign-off. Race dựng tay được thì không cần công cụ ([PHNH_039]–[PHNH_043] chỉ cần Q-14 khi không dựng tay được; [PHNH_143], [PHNH_144], [PHNH_220], [PHNH_221] dựng tay).
- **Ngắt / nối lại TK liên kết:** dùng cách ngắt kết nối đã chốt ở Entry (§3, công cụ 5); kết nối lại theo luồng liên kết tài khoản hiện tại; kiểm trạng thái chuẩn của nhóm sau khi nối lại. Thiếu công cụ → `Blocked (môi trường)`.
- **Thủ tục mở màn dùng trong case (Quy ước 3):** SB(Nx, TK) = Sidebar Thành viên; DS(Nx, TK) = popup Danh sách thành viên (avatar nhóm → icon ... tại mục Thành viên); TT / TI / CD (CĐ) / CDP / DY / QS / RN / NC / SNC / LK-N4 / XV(Fx) — định nghĩa đầy đủ ở Quy ước 3 của file case, không lặp ở TP.

## 4. Bản đồ AC → dữ liệu (cho writer; mỗi AC dùng đúng seed sau)

> Bản đồ này viết ở Phase 2; **ánh xạ AC → case thực** nằm ở "Ma trận AC → case" của file case. Dòng nào dưới đây khác file case đã sửa trực tiếp (AC-05[2], AC-24, AC-25).

| AC | Dữ liệu / người dùng | Ghi chú |
| --- | --- | --- |
| AC-01 | N1, TK-B, U-QL; [2] popup Danh sách thành viên từ popup Thông tin nhóm | Nhãn như §3.2.1; thứ tự trước / sau |
| AC-02 | N1; [1] TK-B · [2] TK-C · [3] TK-D; U-QL | = QT3-01/02/04/05/06 (§3.2.1) |
| AC-03 | N1 (TK-B), U-NQ | = QT3-03; GA-03 |
| AC-04 | **N9** (cuộn tới "Khách Đông 15" — vị trí cuộn) hoặc N2 (D); TK-B, U-QL; thêm **D "Dương Quốc Đạt" (gợi nhớ "Đạt Kế toán")**; xem trên **App-D** | Toast/NOTI §3.2.2; khôi phục: gỡ phó D |
| AC-05 | N2; [1] giả lập Zalo lỗi (Q-14) · [2] D rời N2 trên App-D lúc popover đang mở (**dùng F3 "Ngô Thảo Vy" thêm tạm vào N2 để rời, thay D** — [PHNH_039], [PHNH_040]; F3 ra khỏi nhóm trước khi case kết thúc) · [3] TK-B ngắt kết nối | TOAST-03 / 05 / popup Cảnh báo ngắt kết nối |
| AC-06 | N2, TK-B; gỡ **C "Phạm Minh Châu"**; xem trên App-C | Toast/NOTI §3.2.2 |
| AC-07 | N2, TK-B; click liên tiếp 3 lần "Thêm phó nhóm" tại dòng **E "Đỗ Khánh Ly"** | Quan sát Network: **1** yêu cầu; 1 toast; 1 NOTI-01 |
| AC-08 | N3; TK-C (phó) xóa **G "Lê Minh Giang"**; xác nhận | G không còn trong danh sách; NOTI-04 `**Lê Minh Giang** được bạn xóa khỏi nhóm` (NR-02); khôi phục: App-B thêm lại G |
| AC-09 | N4; [1] TK-C (U-QL) · [2] TK-D + U-ADM | §3.2.5 |
| AC-10 | N4, quyền "gửi tin nhắn" = "Chỉ trưởng và phó nhóm"; [1] TK-C · [2] TK-D | Gửi "Báo cáo tuần 51 đã gửi"; thường: khu vực soạn tin bị chặn "theo hiện tại" |
| AC-11 | N3; TK-C; [1] U-QL · [2] U-NQ | Icon đổi tên ở popup Thông tin nhóm + hover đầu hội thoại |
| AC-12 | N4; TK-C; F1 "Mai Quỳnh Phương" chờ duyệt; U-QL | Duyệt → F1 thành viên; quyền xem lịch sử theo toggle "Thành viên mới xem được tin gửi gần đây" tại thời điểm duyệt (bật / tắt hai lần chạy) |
| AC-13 | **N8**; [1] TK-D thường, popup Cài đặt nhóm đang mở; App-B thêm D phó · [2] ngay sau đó App-B gỡ D | Không tải lại trang; popup không đóng; NOTI-01 / NOTI-02; thời gian ĐO & GHI (GA-01) |
| AC-14 | N4; TK-C đang mở popup Cài đặt nhóm; App-B gỡ phó của C **trước khi** Gopany cập nhật (cần công cụ **HOLD** — Q-14, §3.3; thiếu → `Blocked (Chờ Q-14)`); C tắt toggle làm nổi — [PHNH_101] | TOAST-06; toggle về **bật**; controls → disable; nhãn Phó nhóm biến mất |
| AC-15 | N6-05; TK-B chuyển quyền cho **C**; U-QL | C = Trưởng nhóm; TK-B = Thành viên; popup Cài đặt nhóm của TK-B chỉ xem |
| AC-16 | N6-01 [1] · N6-02 [2] | §3.2.3 |
| AC-17 | N6-03; TK-C (phó) rời | Không có danh sách chọn trưởng mới; B vẫn trưởng nhóm |
| AC-18 | NC-1…5; [1] TK-C · [2] TK-D | §3.2.4 |
| AC-19 | NC-2 ("N1") và NC-4 ("N2"); TK-C, U-QL | §3.2.4 |
| AC-20 | N4, bình chọn "Chọn địa điểm tất niên" của H; TK-C; U-QL | Card có "Kết thúc bình chọn"; kết thúc được; xem kết quả đang ẩn |
| AC-21 | N5 | §3.2.6 |
| AC-22 | N8; TK-D ngắt kết nối; App-B **thêm C phó** và **gỡ phó của E** trong lúc ngắt; TK-D kết nối lại | C = Phó nhóm; E = Thành viên; popover theo vai mới; **không** NOTI-01 / NOTI-02 cho thay đổi này; khôi phục trên App-B |
| AC-23 | N2; [1] C phó rời trên App-C · [2] TK-B xóa C tại Sidebar Thành viên | [1] không NOTI-02 (chỉ cập nhật danh sách); [2] chỉ NOTI-04 §3.2.2. **Khôi phục:** thêm lại C + thêm phó |
| AC-24 | N4 (bật duyệt); TK-C (phó); U-QL; thêm **F4 "Quách Đức Huy"** (thay F1 đang chờ duyệt) — [PHNH_082] | §3.2.2; F4 là bạn Zalo của TK-C (Entry kết bạn) |
| AC-25 | N2; TK-D xem (thường); App-B thực hiện | §3.2.2 ba kịch bản ([1] [PHNH_169] · [2] [PHNH_170] · [3] [PHNH_171]); khôi phục: xóa F1, F2, thêm H, tắt duyệt (N2 về KP-N2-P7) |
| AC-26 | **CD-1**; TK-C (phó cộng đồng); U-QL | Dòng của C nhãn Phó nhóm; dòng D icon ⋮ + popover "Xóa khỏi nhóm"; Cài đặt nhóm enable; Q-13 |

> Ghi chú seed AC-05[2]: "D đã rời trước khi gửi" dùng **F3** (thành viên thường tạm thêm vào N2 để rời) nếu muốn giữ D cho case sau; ghi `Data` rõ trong case.

## 5. Entry / Exit criteria + Rủi ro / lane

### 5.1 Entry (execution)

(không có FEAT → không có `deps.qa`)
- Tính năng phó nhóm (quyền quản trị, ⋮ + popover, thêm/gỡ phó, đồng bộ hai chiều, thông báo trong hội thoại) đã deploy lên env `*.gopany.test`; **trừ bộ N10** phải dựng trước deploy (MIG) — nếu không → MIG `Blocked (môi trường)`.
- **Baseline chụp TRƯỚC deploy** (Quy ước 7 file case; env đã deploy mà thiếu → ghi "thiếu baseline" / `Blocked (môi trường)`, **không đổi Expected**): **BL-ORD** (thứ tự dòng Sidebar Thành viên + popup Danh sách thành viên của N1 tại hội thoại TK-B — AC-01); **BL-N10** (popup Cài đặt nhóm N10 tại hội thoại TK-B + màn cài đặt nhóm N10 trên App-B — MIG-02 [PHNH_109]); **BL-N10-CHAT** (phần cuối đoạn chat N10 tại hội thoại TK-B, TK-C, TK-D — MIG-03 [PHNH_179]); **KP-N2-P7** (trạng thái chuẩn N2 cho case thông báo: KP-N2 + "Duyệt thành viên" tắt + tên nhóm chuẩn — Quy ước 2) phải có sẵn **trước khi chạy** nhóm case thông báo. *(File case định nghĩa KP-N2-P7 là trạng thái chuẩn, không phải ảnh chụp trước deploy — xem §9 mục "chưa chốt".)*
- Seed §3.1 đã dựng: 3 TK liên kết, 3 app Zalo (App-B, App-C, App-D), 4 user Gopany (U-ADM, U-QL, U-NQ, U-MT), mọi nhóm N1…N10, N6-01…06 (+N7 khi chạy case), **NP3**, NC-1…5, CD-1 (+CD-L chờ Q-13), tên gợi nhớ B2 / D2, bình chọn của H (phiếu PV), 2 người chờ duyệt ở N4, tin seed ở N5; **Entry kết bạn** (F1–F5 là bạn TK-B; F4 bạn TK-C; F5 bạn TK-B / TK-C / TK-D; F3 bạn G; V không là bạn TK-C và không có tên gợi nhớ ở TK-C / TK-D) — §3.1.
- **Công cụ Dev giữ sự kiện Zalo (HOLD, Q-14):** giữ sự kiện đổi vai trò từ Zalo để Zalo Chat chưa cập nhật khi user thao tác (TOAST-06 / SEC-7: [PHNH_044], [PHNH_045], [PHNH_101], [PHNH_120]–[PHNH_122]); thêm giả lập Zalo lỗi + đọc log mã lỗi nguyên văn; thành viên rời / vai trò đổi **đúng lúc**; vượt giới hạn phó nhóm; bỏ người thực hiện khỏi sự kiện. **Thiếu công cụ → case liên quan `Blocked (Chờ Q-14)`** khi chạy, Expected giữ nguyên, **không** bỏ qua trong sign-off (ghi rõ phần chưa phủ). Case cần công cụ: [PHNH_036], [PHNH_037], [PHNH_038], [PHNH_044], [PHNH_045], [PHNH_120], [PHNH_121], [PHNH_122], [PHNH_173], [PHNH_183], [PHNH_198], [PHNH_199] (+ [PHNH_101] theo Note). Race dựng tay được thì không cần ([PHNH_039]–[PHNH_043], [PHNH_143], [PHNH_144], [PHNH_220], [PHNH_221]).
- **Công cụ ép yêu cầu (thủ tục §3.3):** SEC ép thao tác trái quyền **bắt buộc** có công cụ (DevTools request blocking + Copy as fetch / công cụ replay Dev). **Thiếu → `Blocked (môi trường)`**, **không** bỏ qua vì là hard gate. Case cần: [PHNH_021], [PHNH_022], [PHNH_048], [PHNH_049], [PHNH_050], [PHNH_051], [PHNH_056], [PHNH_057], [PHNH_058], [PHNH_064], [PHNH_065], [PHNH_081], [PHNH_086], [PHNH_087], [PHNH_096], [PHNH_097], [PHNH_099], [PHNH_100], [PHNH_147], [PHNH_148], [PHNH_154], [PHNH_159]. Thiếu công cụ ngắt / nối kết nối TK Zalo → `Blocked (môi trường)`.
- Realtime (socket) hoạt động; có cách ngắt / nối lại TK; đồng hồ để ĐO & GHI.
- Thứ tự chạy theo §6.2.
- Test-DESIGN (plan/case) shift-left, không chờ các điều kiện trên.

### 5.2 Exit (sign-off)

- AC coverage = 100%: AC-01…AC-26 (từng kịch bản con) và BR-01…BR-36 mỗi mục ≥ 1 case; QT1 mọi ô, QT3 đủ 7 tổ hợp, TOAST-01…06, NOTI-01…06, MIG-01…03. Case `Chờ Q-nn` **KHÔNG tính phủ** — liệt kê riêng, chốt khi Q trả lời; theo quyết định Hồng 18/12 (SCORING HB-064) AC chỉ có case Chờ Q **không tính vào phần thiếu** khi chấm design.
- Blocking severity pass = 100%; open critical defects = 0.
- **Mọi case security (§5.3) và cross-service E2E (§5.4) pass; bất kỳ leo thang đặc quyền (phó nhóm / thành viên thường / user thiếu quyền Gopany làm được thao tác ✗ trong QT1) = Blocker, chặn sign-off.**
- Evidence đầy đủ cho mọi case pass (ảnh Sidebar / popover / đoạn chat **và ảnh app Zalo** ở các bước hai chiều; quay màn hình cho realtime / race).
- Charter exploratory EX-1…EX-6 đã chạy, ghi kết quả (bug → defect).
- Case `Chờ` / `Blocked` liệt kê trong báo cáo sign-off là phần chưa phủ: **16 case `Chờ Q-nn`** (A 9: Q-05 ×2 [PHNH_182], [PHNH_183]; Q-06 [PHNH_184]; Q-08 ×2 [PHNH_097], [PHNH_100]; Q-09 [PHNH_133]; Q-11 ×2 [PHNH_107], [PHNH_108]; Q-20 [PHNH_181] · B 7: Q-12 ×2 [PHNH_198], [PHNH_199]; Q-13 ×2 [PHNH_217], [PHNH_218]; Q-24 [PHNH_192]; Q-25 [PHNH_193]; Q-31 [PHNH_214]) + `Blocked (Chờ Q-14)` (công cụ Dev) + `Blocked (môi trường)` (công cụ ép, ngắt / nối kết nối, N10 / baseline). Q-19, Q-21 **không** có case `Chờ` (ĐO & GHI nhóm B / case A không chấm). MIG chạy 1 lần / Round → Round 2 / 3 `NA` ([PHNH_109], [PHNH_134], [PHNH_179]).
- *(Repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

### 5.3 Rủi ro / lane

- **Lane:** **high-risk** (intake: 5 flag `security-test`, `cross-service-e2e`, `regression-scope`, `flaky-risk`, `data-integrity` + 2 hard gate). Bỏ gate nào, lane vẫn high-risk.
- **Hard gate chạm:** `security-test` — tài liệu đổi quy tắc phân quyền, mở quyền quản trị cho vai trò mới, quyền = **tích hai tầng** (quyền Gopany × vai trò TK Zalo liên kết, BR-02), phải đúng ở tầng hiển thị lẫn tầng ép thao tác. `cross-service-e2e` — luồng ghi mới Gopany → Zalo (BR-05) + nhận sự kiện Zalo → Gopany (BR-06, NR-02). Flag yếu `data-integrity` (MIG-01…03, BR-04 danh sách phó nhóm hai hệ luôn khớp) và `flaky-risk` (đồng bộ không tải lại, race vai trò đổi giữa thao tác, click liên tục, xóa nhiều nhóm khi vai đổi). Không chạm `multi-tenant-isolation`, auth/payment.
- **Nhóm security (hard gate) — mô tả bằng lời, không payload.** Thực tế **43 case** gắn mã SEC (dự kiến ban đầu ≈ 32; thêm vì tách UI / ép thành 2 case và 2 SEC ngoài bảng); cột cuối = **ID file gộp** (ID-MAP §4; ID cũ ở `ID-MAP.md`). Nhóm A/B theo **file case** (cột "Nhóm"; chỗ khác TP ban đầu có ghi chú). Thủ tục ép = §3.3. **Bất kỳ yêu cầu ép thành công = Blocker.**

| # | Hướng | Căn cứ | Nhóm | Case (ID file gộp) |
| --- | --- | --- | --- | --- |
| SEC-1 | **Phó nhóm không giải tán nhóm**: Sidebar Thông tin hội thoại không có thao tác; ép gửi lại yêu cầu giải tán bằng phiên của TK-C → bị từ chối, nhóm còn nguyên | QT1-03, BR-09 | A | [PHNH_053], [PHNH_056] (+ [PHNH_054], [PHNH_057] cột thường / Admin qua TK thường). **Đích ép = NP3** (§3.1) — lệch TP ban đầu (N1) có chủ đích |
| SEC-2 | **Phó nhóm không chuyển quyền trưởng nhóm** (UI + ép) | QT1-02, BR-09, BR-10 | A | [PHNH_053], [PHNH_058]. Đích ép = NP3 |
| SEC-3 | **Phó nhóm / thành viên thường không thêm / gỡ phó nhóm**: ép gửi lại yêu cầu thêm / gỡ từ phiên TK-C và phiên TK-D → bị từ chối, vai trò giữ nguyên (phần "không có mục / không có ⋮" trong UI là QT3 của P1, không lặp) | QT1-01, BR-17 | A | [PHNH_048], [PHNH_049] (phần UI = QT3 [PHNH_010], [PHNH_013]) |
| SEC-4 | **Phó không xóa phó khác (E) / trưởng (B)**: không icon; ép yêu cầu xóa E, B từ phiên TK-C → bị từ chối; thành viên thường không xóa ai | QT1-04/05/06, BR-12, QT3-05/07 | A | [PHNH_010], [PHNH_013], [PHNH_021], [PHNH_022] |
| SEC-5 | **BR-02 — Admin qua TK thành viên thường**: U-ADM + TK-D không có ⋮, không đổi tên, không chỉnh Cài đặt nhóm (controls disable + note) | BR-02, QT3-06, AC-09[2] | A | ⋮: [PHNH_014], [PHNH_022] · đổi tên / avatar: [PHNH_063], [PHNH_065] · Cài đặt nhóm: [PHNH_095], [PHNH_096] — mỗi case 1 vế |
| SEC-6 | **Quyền Gopany đi kèm giữ nguyên**: U-NQ không thấy "Thêm phó nhóm" (AC-03), không icon đổi tên (AC-11[2]), không Thêm thành viên / Link nhóm (QT1-13); ép từng thao tác | BR-09, BR-13, QT2-01/03 | A | Thêm phó: [PHNH_050] · đổi tên: [PHNH_062], [PHNH_064] · thêm thành viên / Link nhóm: [PHNH_085], [PHNH_086], [PHNH_087] |
| SEC-7 | **Race vai trò vừa đổi → thao tác bị Zalo từ chối** (TOAST-06): Zalo Chat không áp thay đổi, dữ liệu giữ nguyên trạng thái trước thao tác (BR-08); kiểm 4 thao tác đại diện (GA-09): toggle (AC-14), xóa thành viên, đổi tên, duyệt | BR-08, AC-14 | A (cần HOLD — thiếu thì `Blocked (Chờ Q-14)`) | toggle: [PHNH_101] · xóa thành viên: [PHNH_120] · đổi tên: [PHNH_121] · duyệt: [PHNH_122] (**duyệt dùng N4 / F3**, P5); cùng cơ chế: [PHNH_044], [PHNH_045] (TOAST-06 khi Thêm / Gỡ phó) |
| SEC-8 | **Trang cũ chưa tải lại sau khi mất vai phó**: UI còn hiện thao tác nhưng gửi → TOAST-06, UI cập nhật disable; không thao tác nào "lọt" | BR-06, BR-08 | B | [PHNH_213] |
| SEC-9 | **Nhóm chung**: phó không xóa người được xem là phó (NC-4); thành viên thường không (NC-3); ép yêu cầu xóa ở NC-4 / NC-3 → bị từ chối | QT1-07, BR-14, AC-19 | A | [PHNH_147], [PHNH_148] |
| SEC-10 | **Bình chọn**: thành viên thường (TK-D) không kết thúc bình chọn của H, không xem kết quả ẩn; phó ✓ | QT1-12, BR-15 | A | [PHNH_151], [PHNH_152], [PHNH_154] |
| SEC-11 | **Phó cộng đồng không leo thang**: không thêm / gỡ phó cộng đồng, không giải tán; chỉ như phó nhóm | BR-03, BR-09 | A | [PHNH_158] (UI), [PHNH_159] (ép thêm phó cộng đồng). **Phủ một phần** — không ép giải tán CD-1 (lỗ hổng nếu có sẽ phá cộng đồng seed khó dựng lại); muốn đủ thì dựng cộng đồng nháp tiêu hao (điểm Hồng quyết, §9) |
| SEC-12 | **Quyền sửa thông tin nhóm không hạ xuống "Tất cả mọi người"** từ UI và từ yêu cầu ép (phó) | BR-11 | A | [PHNH_098], [PHNH_099] (chữ phản hồi / toast: [PHNH_100] `Chờ Q-08`) |
| SEC-13 | **Phạm vi hội thoại có quyền truy cập** (`ZPN:33`): U-MT không mở / không thấy NOTI, Sidebar Thành viên, Nhóm chung của NC-4; không lộ nhóm ngoài quyền qua tab Nhóm của tôi | ZPN:33, QT2-05 | A + 1 B (ĐO & GHI Q-21) | [PHNH_149], [PHNH_150] (A) + [PHNH_216] (B, Q-21; có thể sang A nếu Q-21 đóng — §9) |
| SEC-14 | **Tên hiển thị độc hại**: tên gợi nhớ là chuỗi có thẻ script (mô tả bằng lời) xuất hiện trong toast + NOTI-01…04 → hiển thị như chữ thường, không chạy mã | BR-26, BR-28 | B | [PHNH_222] (chuỗi có thẻ script / thẻ HTML mô tả bằng lời) |
| SEC-15 | **Phó nhóm xóa thành viên rồi thành viên bị xóa vẫn mở popup / thao tác cũ**: yêu cầu sau khi đã bị xóa → TOAST-05, không tạo thông báo (BR-21) | BR-21, TOAST-05 | **A** (TP ban đầu xếp B; case viết A vì có đủ chữ BR-21, brief §4) | [PHNH_041] |
| SEC ngoài bảng (đề nghị bổ sung) | **Ép giải tán qua TK thường + Admin; ép duyệt qua TK thường + Admin** (quyền = tích hai tầng ở thao tác giải tán, duyệt) | QT1-03, QT1-10, BR-02 | A | [PHNH_057], [PHNH_081] (cũ P3 [205], [229]) |

- **Rủi ro chính và cách xử lý trong plan:**

| Rủi ro | Xử lý |
| --- | --- |
| Spec khác lệch (Đ-01…Đ-11 intake §4): G026 "không có phó nhóm", G008 "icon Xóa / chỉ trưởng nhóm xóa", NRTT "trưởng nhóm" | Viết theo ZPN; Trace ghi BR/QT; Note nêu spec cũ nào bị lật (Evidence: dòng ZPN). **Không** dùng spec cũ làm Expected |
| Q-01 ngưỡng đồng bộ (BR-06 vs DXTG "10 phút") | GA-01 đã duyệt: Expected khẳng định **hiệu ứng** (nhãn, popup không đóng, NOTI) trong "thời gian chờ hợp lý, không tải lại trang"; **không** khẳng định số giây; ĐO & GHI thời gian thực (PERF-1) |
| Q-03 mọi nhân sự (không Quản lý nhóm) qua TK trưởng/phó vẫn xóa được thành viên | GA-03 đã duyệt + đúng chữ QT3-03 → nhóm A, Trace `QT3-03 · GA-03`, **không** `Chờ`; Note "nếu BA trả lời khác → lật" |
| Q-09 (BR-33 phó nhận thông tin thành viên rời im lặng), Q-11 (chìa khóa xám) chặn một phần | `Chờ Q-09` / `Chờ Q-11` chỉ vế đó, "KHÔNG tính phủ"; ca đổi chữ checkbox, nổi bật tin viết bình thường (GA-06) |
| Q-14 công cụ giả lập (Zalo lỗi, vai đổi giữa chừng, rời giữa chừng, ngắt kết nối) | `Blocked (Chờ Q-14)` khi chạy; Expected **giữ nguyên**, không đánh Chờ Q hàng loạt (brief §4) |
| Race / flaky: click liên tục, vai đổi lúc popup mở, xóa nhiều nhóm khi vai đổi | Quan sát đồng thời (2 cửa sổ cạnh nhau / quay màn hình có đồng hồ), không chuyển tab tuần tự (brief §8); **không đặt ngưỡng giây** |
| Thông báo trùng (echo Zalo + nhiều phiên) — Q-17 / GA-08 | GA-08 đã duyệt: đúng **một** thông báo cho mọi phiên; đếm bằng so ảnh chụp đoạn chat trước / sau mốc thao tác |
| Dữ liệu seed bị đổi bởi case trước | §6.2 thứ tự chạy; case tự dựng + tự khôi phục; nhóm tiêu hao tạo mới mỗi Round |
| Tên gợi nhớ vs tên Zalo | Seed B2 / D2 khác tên Zalo; mỗi NOTI / TOAST case ghi tên cụ thể theo §3.2.2 |
| MIG phụ thuộc nhóm dựng trước deploy | Entry; thiếu → Blocked (môi trường) |

### 5.4 Cross-service E2E (hard gate) — chuỗi chứng minh hai hệ khớp (BR-04)

Thực tế **29 case** gắn mã E2E (dự kiến ≈ 20), toàn bộ nhóm A; cột cuối = ID file gộp (ID-MAP §4).

| # | Chuỗi | Kiểm chứng | Case (ID file gộp) |
| --- | --- | --- | --- |
| E2E-1 | Gopany thêm D làm phó → **App-D** thấy D là phó nhóm; hội thoại N2 của TK-D hiện quyền phó (BR-19) | AC-04, BR-05, BR-19 | [PHNH_024], [PHNH_025], [PHNH_026] |
| E2E-2 | Gopany gỡ phó C → App-C thấy thành viên thường; popup Cài đặt nhóm của TK-C chuyển chỉ xem (BR-20) | AC-06 | [PHNH_030], [PHNH_031] |
| E2E-3 | Zalo lỗi / từ chối khi thêm phó → **vai trò giữ nguyên ở cả Gopany và app Zalo** (BR-05 vế lỗi) | AC-05[1] | [PHNH_037], [PHNH_038] (cần công cụ Q-14) |
| E2E-4 | App-B thêm / gỡ D phó → Gopany (TK-D) cập nhật nhãn, popup Cài đặt nhóm không đóng, NOTI-01 / 02 (không tải lại) | AC-13 | [PHNH_110], [PHNH_111], [PHNH_112], [PHNH_113] |
| E2E-5 | Gopany xóa thành viên (TK-C phó xóa G) → **App-G** không còn trong nhóm; Gopany thêm lại bằng App-B → Gopany nhận | AC-08, BR-12 | [PHNH_023] |
| E2E-6 | App-B chuyển quyền cho phó / phó rời / bị xóa → Gopany cập nhật nhãn + quyền (BR-06) | BR-06, BR-30 | [PHNH_114], [PHNH_115], [PHNH_116] ([PHNH_114] dựng TK-C phó tạm trên N8) |
| E2E-7 | Kết nối lại sau ngắt: App-B đổi vai trong lúc ngắt → Gopany sau nối lại đúng vai mới, không NOTI (BR-07, AC-22) | AC-22 | [PHNH_118], [PHNH_119] |
| E2E-8 | Gopany duyệt người xin vào / phó thêm thành viên F1 → App-F1 vào nhóm ngay; Zalo → Gopany sự kiện xóa / thêm nhiều thành viên | AC-12, AC-24, AC-25 | [PHNH_077], [PHNH_078], [PHNH_082], [PHNH_167], [PHNH_169], [PHNH_170], [PHNH_175] |
| E2E-9 | Bật / tắt duyệt qua link ở Gopany và ở app Zalo → NOTI-05 hai chiều | NOTI-05, BR-29 | [PHNH_171], [PHNH_172] |
| E2E-10 | Trưởng nhóm rời N6-01 chọn C → app Zalo thấy C là trưởng nhóm; phó rời (N6-03) theo luồng thường | AC-16, AC-17 (QT1-14; [PHNH_126], [PHNH_129] dựa GA-03 — user không Admin, không Quản lý nhóm) | [PHNH_125], [PHNH_126], [PHNH_129] |

### 5.5 Charter exploratory (high-risk, flaky-risk) — viết thành case nhóm B dạng charter

| Charter | Nội dung | Case (ID file gộp) |
| --- | --- | --- |
| EX-1 | App-B thêm / gỡ D phó **liên tục 5 lần** trong vài giây khi TK-D đang mở popup Cài đặt nhóm + popover: trạng thái cuối khớp Zalo; popup không đóng; số NOTI = số thay đổi thành công | [PHNH_209] (B) |
| EX-2 | **Bốn cửa sổ** Gopany cùng xem N2 (W-QL, W-QL2 = phiên thứ hai của U-QL, W-ADM, W-NQ): W-QL thêm rồi gỡ G; mỗi cửa sổ thấy **đúng 1** NOTI-01 sau khi thêm và đúng 2 thông báo (NOTI-01 + NOTI-02) sau khi gỡ, không trùng (Q-17, GA-08) | **[PHNH_164] — nhóm A** (TP ban đầu xếp B; viết A vì GA-08 đã duyệt, chữ BR-24) |
| EX-3 | Trộn click ⋮ liên tục / Esc / click ra ngoài / cuộn danh sách N9 khi đang có từ khóa tìm kiếm | [PHNH_189] (B) |
| EX-4 | Đang mở popup xác nhận xóa thành viên thì thành viên rời / đổi vai trên Zalo (Q-14; Q-23) | [PHNH_190] (B) |
| EX-5 | Nhóm chung: V đổi vai (thường → phó) ở NC-2 trong lúc đang chế độ chọn nhiều nhóm, bấm xóa nhiều (BR-14) | [PHNH_215] (B, charter; **nhánh BR-14 xóa nhiều nhóm khi vai đổi viết A**: [PHNH_143], [PHNH_144] — TP ban đầu xếp B) |
| EX-6 | TK ngắt kết nối giữa lúc mở popover ⋮, thao tác Thêm phó, nối lại (BR-23, AC-05[3]) | [PHNH_210] (B) |

### 5.6 a11y + perf-smoke (nhẹ) — nhóm B, "KHÔNG tính phủ", chỉ ĐO & GHI

| Mã | Nội dung | Case (ID file gộp, nhóm B) |
| --- | --- | --- |
| A11Y-1 | Bàn phím: Tab tới icon ⋮, Enter / Space mở popover, Tab giữa mục, Esc đóng và **focus trả về icon** (UF-01 step 4) — Expected theo chữ ZPN, chi tiết focus `❓ Cần chốt` Q-07 | [PHNH_186] |
| A11Y-2 | Tên truy cập / tooltip icon ⋮ (Q-07) | [PHNH_187] |
| A11Y-3 | Popup Cài đặt nhóm ở trạng thái disable: control disabled đọc được, note cuối đọc được | [PHNH_203] |
| A11Y-4 | Thông báo trong hội thoại: tên in đậm, icon, tương phản; không focus / không tương tác (`ZPN:232`) | [PHNH_225] |
| A11Y-5 | Toast (TOAST-01…06): trình đọc màn hình thông báo, không mất khi đóng popover | [PHNH_191] |
| PERF-1 | Độ trễ đồng bộ Zalo → Zalo Chat (vai trò / thành viên): ghi thời gian đo, **không đặt ngưỡng** (Q-01) | [PHNH_211] (+ [PHNH_212] tab nền 10 phút) |
| PERF-2 | Thêm 5 thành viên (F1…F5) một lần: 1 thông báo nhiều tên, đoạn chat không giật (Q-06) | [PHNH_223] |
| PERF-3 | Mở Sidebar Thành viên N9 (25 thành viên) + mở / đóng popover ⋮ liên tục: không treo | [PHNH_188] |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/CRNR-PHO-NHOM.md` (file gộp Phase 3, 229 case: A184 + B45; Quy ước dữ liệu 1…15 ở cuối file); part gốc ở `wiki/qa/test-cases/_parts-CRNR-PHO-NHOM/CRNR-PHO-NHOM-P1.md` … `-P7.md` (không dùng P8); **ID-MAP** (ID cũ → ID file gộp, Q tạm → Q chính thức, SEC / E2E → ID mới, cặp gần trùng giữ cả hai): `wiki/qa/test-cases/_parts-CRNR-PHO-NHOM/ID-MAP.md`
- Intake: `wiki/qa/intake/INTAKE-CRNR-PHO-NHOM.md` (bảng ánh xạ mã §2, điểm vênh Đ-01…11 §4, ảnh hưởng chéo §4A, Q-01…18 §8, GA-01…11 §9; mục "Q bổ sung từ Phase 3 (18/12)" = Q-22…Q-37) — **không sửa**
- Review: `wiki/qa/reviews/REVIEW-CRNR-PHO-NHOM.md` (Phase 8; loop 0 PASS 94, loop 1 PASS 94)
- Test runs: `wiki/qa/test-runs/CRNR-PHO-NHOM_*.md` (chưa có — chưa chạy)
- FEAT: không có (brief §1) — không tick §4.4

### 6.1 Ảnh hưởng chéo (brief §3) — CHỈ báo Hồng, không sửa file khác

| Nguồn bị ảnh hưởng | file:dòng | Tác động |
| --- | --- | --- |
| Case G026 (Cài đặt nhóm) | `wiki/qa/test-cases/G026_TESTCASES.md:36, 55, 90, 120, 126-129` | Khẳng định "không có phó nhóm", nhãn "Chỉ trưởng nhóm", toggle "Làm nổi tin nhắn trưởng nhóm" → **sai sau ZPN** (CR-03, BR-09…11). Cần viết lại / đóng băng khi chạy regression |
| Spec G026 | `tailieu/G026 - Cài đặt nhóm (1).md:19,24,26,46,78-82,97,128-133,152,160,167-169,175,193` | Toàn bộ logic "chỉ trưởng nhóm" bị lật (Đ-01); chưa cập nhật |
| Case G033 (Link nhóm) | `wiki/qa/test-cases/G033.md:56, 351, 363, 379, 408, 475, 489` (TC-32, TC-156, TC-157, TC-158, TC-175, TC-176; Q-07, Q-33, Q-34 `CHỜ`) | ZPN xác nhận **phó nhóm tồn tại** và QT1-13 "Link nhóm: không xét vai trò" → trả lời Q-07 / Q-33 / Q-34 **phía G033** (Q-33 / Q-34 của G033 **khác** Q-33 / Q-34 của Z07 ở §8 — Q của feature nào dùng số của feature đó); rà lại TC-32, TC-156 |
| Case NR-THONG-TIN-TK-NHOM-CHUNG | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG.md` — "trưởng nhóm" 91 lần, "phó nhóm" 2 lần; tab "Nhóm của tôi" `:156, 249-272`, `:671` ([TTN4_110] "người được xem là phó nhóm" — **đã có đáp án**: BR-14 / QT2-05 → NC-4 không icon), `:1654`, `:1698` | Tab Nhóm của tôi = trưởng **hoặc phó**; xóa người được xem; icon đổi tên; nhãn danh sách thành viên → nhiều case ĐO & GHI cần cập nhật. **Mới sau Phase 3:** tab "Nhóm của tôi" "trưởng nhóm" ~30 chỗ + `[TTN3_21]` `:259`, `[TTN3_23]` `:261`, `[TTN4_13]` `:343`, `[TTN4_32]` `:363`, `[TTN5_23]` `:456`, `[TTN5_56]` `:492`, `[TTN5_66]` `:503`, `[TTN5_68]` `:505`, `[TTN5_93]` `:682`, `[TTN1_85]` `:156`; spec `NRTT:137, 280-281, 288, 414-415, 478-479` (lật); TOAST-06 của NRTT `:171`, `:518` vs TOAST-06 của ZPN (Q-34 §8) |
| Case NR-TIM-NHOM-CHUNG (Z06 cùng đợt) | `wiki/qa/test-cases/NR-TIM-NHOM-CHUNG.md:37, 96, 144, 210, 382, 452, 479, 499` ("trưởng nhóm") | Tab Nhóm của tôi trong seed Z06 chỉ tính trưởng nhóm → nếu seed có TK là **phó** của nhóm thì tập "Nhóm của tôi" khác. **Mới so với intake** |
| Case NR-DOI-TEN-NHANH | `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md:312` (Q-09 `Chờ`), `:435` (NHOM-P chỉ dựng nếu có phó nhóm) | **Q-09 của NR đó được ZPN QT1-08 / QT2-03 trả lời**: Admin/Quản lý nhóm **và** trưởng/phó đổi tên; NHOM-P nay dựng được. NOTI-06 phụ thuộc NR-02 của NR đó (Q-15) |
| Case NR-DA-XEM-TIN-GUI | `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md:425, 586` (Q-44) + [DXTG_296]–[DXTG_298], [DXTG_302], [DXTG_303] | Vai phó nhóm / cách vai đổi (BR-06) ảnh hưởng điều kiện hiển thị "Đã xem"; Đ-09 / Q-01 |
| Case G036 | `wiki/qa/features/G036/04-testcases.md:84-91, 212` ([G036_46]–[G036_51], [G036_167]); spec `tailieu/G036 - Giao diện khung hội thoại.md:152` (BR19) | Làm nổi tin theo vai trò hiện tại (BR-36) + chìa khóa xám (Q-11) — rà khi regression. **G036:152 (BR19, tin hệ thống có avatar nhỏ) vs `ZPN:232` (NOTI-03 / 04 căn giữa, icon, tên in đậm):** thay hay đứng cạnh tin hệ thống hiện có — gửi BA |
| Case CR-CUM-ANH | `wiki/qa/test-cases/CR-CUM-ANH.md:692` (H-TP "Chỉ trưởng/phó nhóm được nhắn tin") | Dữ liệu H-TP dùng lại được; G023 viết "Chỉ trưởng nhóm" vs QT1-11 (Q-16) |
| Case G025 (Bình chọn) | `wiki/qa/test-cases/G025_TESTCASES.md:130-132` (TC039–TC041 **kết thúc bình chọn**; TP trước ghi `:91-92` là sai — `:91-92` là TC005 / TC006 quyền **tạo**); spec `tailieu/G025 - Bình chọn (1).md:109, 135-136, 212, 218` | Kết thúc bình chọn / xem kết quả ẩn: "người tạo hoặc trưởng nhóm" → thêm phó nhóm (BR-15, QT2-07); phó tạo / kết thúc: [PHNH_072], [PHNH_151], [PHNH_155] |
| Case CR-LICH-SU-NHOM | `wiki/qa/test-cases/CR-LICH-SU-NHOM.md` (toggle "xem lịch sử", 0 chỗ nhắc phó nhóm) | Phó nhóm chỉnh được toggle (AC-09[1], AC-12) — regression, không có case bị lật |
| Spec khác | G008 `:45,163,185,190,192,291,294,295,318,361,388,397-399,410,445,531`; G011 `:68,115,134-136,200,213`; G025 `:109,130,135,136,212-218,232,236`; G003 `:209,317,629`; G023 `:112,165,193`; G014 `:40,412,719`; G033 `:173,422,457,520,591`; NRTT `:137,145,165,173,179,210,226,280-281,288,373,414-415,478-479` | Lệch ZPN (intake §4A) — spec chưa cập nhật |
| CR-THONG-BAO-CHAT | `wiki/qa/test-cases/` — grep "trưởng nhóm" / "phó nhóm" = 0 | **Không liên quan** (đã kiểm theo yêu cầu "nếu liên quan") |
| G029 | `tailieu/G029 - Đếm tin nhắn chưa đọc.md:91` (BR02) | Căn cứ GA-04 cho NOTI-01…05 không tính chưa đọc; nên thêm NOTI-01…05 vào danh sách tin hệ thống khi spec G029 cập nhật |
| G008 spec (**mới sau Phase 3**) | `tailieu/G008 - Quản lý nhóm.md:185, 190, 192` (+ `:45, 163-166, 318, 361, 388, 426, 445` đã có ở dòng "Spec khác") | Rời im lặng + popup chọn trưởng mới chưa theo BR-31 / BR-33 (Q-09, Đ-11); `:43, :291, :397, :399` khớp ZPN |
| NR-NGUOI-GUI-TEN-FILE (Z02, **mới**) | `wiki/qa/test-cases/NR-NGUOI-GUI-TEN-FILE.md:281` (Q-20 Z02), [NGTF_148] `:230` | **Cùng câu hỏi rời im lặng với Q-09 Z07** → gửi BA chung (một câu hỏi, hai feature) |
| CR-LICH-SU-NHOM (**mới**) | `wiki/qa/test-cases/CR-LICH-SU-NHOM.md:64` [CRLS_34] | AC-12 dùng cùng quy tắc với người duyệt là phó — chỉ thêm vai, không lật |
| NR-DA-XEM-TIN-GUI (**bổ sung**) | `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md:112` [DXTG_72], `:282` [DXTG_213]; `DXTG:208` "tối đa 10 phút" | Rời im lặng phó nhóm cũng "biết" (BR-33); ngưỡng đồng bộ vs BR-06 (Q-01, đo [PHNH_211], [PHNH_212]). Q-44 ở dòng trên là Q của NR-DA-XEM-TIN-GUI, không phải của Z07 |

### 6.2 Thứ tự chạy trong một Round

*(Theo Quy ước 14 của file case; ID = ID file gộp. Phần "part" của TP ban đầu chỉ còn ý nghĩa lịch sử.)*

1. **Đầu Round — MIG:** [PHNH_134] (MIG-01) → [PHNH_109] (MIG-02) → [PHNH_179] (MIG-03) **liền nhau, trước mọi thao tác khác trên N10** (Quy ước 7). N10 dựng trước deploy; sau khi đổi cài đặt / thêm tin, không dựng lại "trạng thái cũ" được → Round 2 / 3 ghi **NA** (nhóm di trú không tái tạo) kèm lý do, không đổi Expected; cột Round vẫn `Todo` khi viết.
2. **Chỉ đọc (bất kỳ thứ tự):** N1, N9 (phần xem), NC-1…5 (xem), CD-1 (xem).
3. **N3:** case xóa ([PHNH_005], [PHNH_016]–[PHNH_023], [PHNH_185], [PHNH_190]) và case quyền phó trên N3 ([PHNH_059]–[PHNH_065], [PHNH_084], [PHNH_086], [PHNH_087], [PHNH_195], [PHNH_196], [PHNH_198]) chạy **tuần tự, không song song**.
4. **N2:** case Thêm / Gỡ phó ([PHNH_024]–[PHNH_052], [PHNH_191]–[PHNH_193]) chạy **trước** các case thông báo ([PHNH_162]–[PHNH_184], [PHNH_222]–[PHNH_229]); tuần tự, không song song. [PHNH_039], [PHNH_040] thêm F3 tạm vào N2 và kết thúc khi F3 đã ra khỏi nhóm; [PHNH_044], [PHNH_045] chuyển quyền trưởng nhóm tạm cho E rồi chuyển lại cho B.
5. **N4 (P3 → P4 → P5 [PHNH_122] → P6, mỗi case đưa cài đặt về BL-N4 §3.2.5):** (a) khối quyền phó ([PHNH_066]–[PHNH_083], [PHNH_197], [PHNH_199]–[PHNH_201]; khôi phục F1 / F3 bằng XV) → (b) khối Cài đặt nhóm ([PHNH_088]–[PHNH_090], [PHNH_092]–[PHNH_101], [PHNH_202]–[PHNH_205], [PHNH_207], [PHNH_208]) → (c) bình chọn [PHNH_151] → [PHNH_152] → [PHNH_153] → [PHNH_154] → [PHNH_221] → [PHNH_155] (cuối). **[PHNH_122] chạy khi N4 ở BL-N4** (sau khối quyền phó và trước khối Cài đặt nhóm, hoặc sau bình chọn); **[PHNH_181] chạy sau khối quyền phó và khối Cài đặt nhóm trên N4**, không song song với case bình chọn.
6. **N5:** [PHNH_091], [PHNH_102]–[PHNH_108], [PHNH_206] tuần tự. **N8:** [PHNH_110]–[PHNH_121], [PHNH_209]–[PHNH_214] tuần tự, không song song với case khác trên N8. N9: thêm phó "Khách Đông 15" ([PHNH_027]) rồi gỡ. NC-2: đổi V thường ↔ phó cho EX-5 ([PHNH_215]).
7. **CD-1:** [PHNH_029] chạy **trước** [PHNH_156]–[PHNH_160], [PHNH_218]. **Nhóm chung:** mọi case NC tuần tự (đều tự khôi phục theo Quy ước 9).
8. **Cuối Round — tiêu hao:** N6-01…06 ([PHNH_123]–[PHNH_130], [PHNH_132] trước [PHNH_133] trên N6-06), N7 ([PHNH_131]); **App-B giải tán NP3** (NP3 dùng ở [PHNH_056]–[PHNH_058] — dựng bằng App-B trước [PHNH_056], giải tán cuối Round, Round sau dựng lại).
9. Mốc đếm thông báo: **chụp đoạn chat trước thao tác**, đếm dòng thông báo xuất hiện thêm; khôi phục bằng thao tác ngược sinh thông báo mới, **không** tính vào case sau.
10. Quyền Gopany đổi (U-QL ↔ U-NQ) bằng **user riêng** chứ không đổi quyền của cùng một user giữa các case.

## 7. Chia part cho writer

### 7.0 Phân bổ THỰC TẾ sau Phase 3 (đồng bộ 18/12 — dùng bảng này; bảng §7.1 bên dưới là kế hoạch Phase 2, giữ làm lịch sử)

Kế hoạch ban đầu ước **~360 case** (320–390, intake §12) / 7 part; thực tế **229 case** (A184 / B45, `Chờ` 16) vì writer viết gọn — gộp các ô QT3 cùng màn, các nhánh cùng vế — **không** phải do gộp bỏ (ID-MAP: bỏ do trùng 0 · chuyển nhóm 0 · case mới 0; 12 cụm gần trùng đều khác vế / dữ liệu / Expected). Không dùng P8 (không part nào vượt trần). Mọi mã requirement + phủ định `ZPN:49-56` đã có ≥ 1 case nhóm A không `Chờ` (phủ một phần: QT1-11 [Q-26], BR-33 [Q-09], SEC-11).

| Part (gốc) | Nhóm A → ID file gộp | Nhóm B → ID file gộp | Số case (ước → thực) | `Chờ` trong part |
| --- | --- | --- | --- | --- |
| P1 | [PHNH_001]–[PHNH_023] (23) | [PHNH_185]–[PHNH_190] (6) | ~52 → **29** | 0 |
| P2 | [PHNH_024]–[PHNH_052] (29) | [PHNH_191]–[PHNH_194] (4) | ~55 → **33** | B 2: Q-24 [192], Q-25 [193] |
| P3 | [PHNH_053]–[PHNH_087] (35) | [PHNH_195]–[PHNH_201] (7) — [195] / [196] là **ĐO & GHI** so G008 UC-04 (`G008:130-132`, `:135`, `:143`, BR17 `:302`), không kết luận Fail; chuyển A nếu Hồng / BA xác nhận (CẦN Hồng quyết, §9 điểm 4b) | ~55 → **42** | B 2: Q-12 [198], [199] |
| P4 | [PHNH_088]–[PHNH_109] (22) | [PHNH_202]–[PHNH_208] (7) | ~50 → **29** | A 4: Q-08 [097], [100]; Q-11 [107], [108] |
| P5 | [PHNH_110]–[PHNH_134] (25) | [PHNH_209]–[PHNH_214] (6) | ~55 → **31** | A 1: Q-09 [133] · B 1: Q-31 [214] |
| P6 | [PHNH_135]–[PHNH_161] (27) | [PHNH_215]–[PHNH_221] (7) | ~45 → **34** | B 2: Q-13 [217], [218] |
| P7 | [PHNH_162]–[PHNH_184] (23) | [PHNH_222]–[PHNH_229] (8) | ~48 → **31** | A 4: Q-20 [181]; Q-05 [182], [183]; Q-06 [184] |
| **Tổng** | **184** | **45** | **~360 → 229** | **16 (A 9 + B 7)** |

**Vế TP xếp nhóm B nhưng case viết nhóm A** (có chữ tài liệu / GA đã duyệt, brief §4 — lệch có chủ đích, giữ): SEC-15 [PHNH_041] · BR-14 xóa nhiều nhóm khi vai đổi [PHNH_143], [PHNH_144] · EX-2 [PHNH_164] · `Chờ Q-05` [PHNH_182], [PHNH_183] / `Chờ Q-06` [PHNH_184] / `Chờ Q-20` [PHNH_181] · `Chờ Q-08` ép thao tác [PHNH_097], [PHNH_100]. **Ngược lại:** SEC-8 [PHNH_213] giữ B (đúng TP); Q-09 `Chờ` ở P5 A [PHNH_133] (TP ước 2 → thực 1 A).

**Dải ID kế hoạch (`PHNH_001–070`, `101–170`, …, `601–670`, dự phòng `701–799`) đã bị thay bằng ID file gộp** — chỉ còn giá trị lịch sử trong `ID-MAP.md`.

### 7.1 Kế hoạch Phase 2 (lịch sử — cột "Dải ID" / "Số ước" KHÔNG còn hiệu lực; xem 7.0)

Tổng ước **~360 case** (khoảng 320–390; intake §12 ước ~360 / 7 part). **7 part**, mỗi part trần ~55 case (trần cứng 58; vượt → writer **báo orchestrator** xin tách P8, dải dự phòng `PHNH_701–799`, không tự nhét). **Mỗi writer chỉ viết part của mình**; chạm AC / BR thuộc part khác chỉ tham chiếu, không viết lại. Ký hiệu: **A** = nhóm A (requirement), **B** = nhóm B (QA bổ sung). Mỗi AC / BR / QT / NOTI / TOAST / SEC / E2E / MIG thuộc **đúng một part** (bảng "Ranh giới" bên dưới). **N4 thuộc seed P5** (SEC-7 duyệt [PHNH_122] dùng N4 / F3).

| Part | Phạm vi BR / AC / QT / vế | Seed cần (xem §3.1) | Nhóm B dự kiến | Dải ID dành riêng (cũ) | Số ước (cũ) | File part |
| --- | --- | --- | --- | --- | --- | --- |
| **P1** — Nhãn vai trò, icon ⋮, popover 7 tổ hợp, Xóa khỏi nhóm | CR-01 (nhãn), CR-06, UF-03, EP-03 · **AC-01, AC-02, AC-03, AC-08** · **QT3-01…07** · BR-01, BR-02 (vế ⋮), BR-12, BR-35 (vế nhãn Sidebar + popup Danh sách thành viên) · QT1-04, 05, 06 · QT2-02 · NOTI-04 từ Zalo Chat (plain, sau xóa) · SEC-4, SEC-5 (vế ⋮) · E2E-5 · phủ định ZPN:49 (popup Danh sách thành viên không ⋮ / không thao tác), ZPN:50 (không chuyển quyền trong popover), ZPN:55 (thứ tự không đổi) | N1, N3, N9; TK-B, TK-C, TK-D; U-QL, U-NQ, U-ADM; G "Lê Minh Giang" làm người bị xóa | A11Y-1, A11Y-2, PERF-3, EX-3, EX-4 · chi tiết focus / tooltip theo Q-07 (ĐO & GHI) | ~~`PHNH_001`–`PHNH_070`~~ → [PHNH_001]–[PHNH_023], [PHNH_185]–[PHNH_190] | ~52 → **29** | `wiki/qa/test-cases/_parts-CRNR-PHO-NHOM/CRNR-PHO-NHOM-P1.md` |
| **P2** — Thêm / Gỡ phó nhóm | CR-02 (vế thêm/gỡ), NR-01, UF-01, UF-02, EP-01, EP-02 · **AC-04, AC-05, AC-06, AC-07** · BR-05, BR-17, BR-18, BR-19, BR-20, BR-21, BR-22, BR-23 · **TOAST-01…06** · NOTI-01, NOTI-02 (từ Zalo Chat) · QT1-01, QT2-01 · SEC-3, SEC-6 (vế Thêm phó), SEC-15 · E2E-1, E2E-2, E2E-3 · phủ định ZPN:53 (phó không có thao tác tự bỏ vai) | N2, N9; TK-B, TK-C, TK-D; U-QL, U-NQ; D (gợi nhớ "Đạt Kế toán"), C, E, F3 | A11Y-5 · Q-14 (Zalo lỗi, vượt giới hạn) `Blocked` ~4 · giữ yêu cầu chờ Zalo (Slow 3G) | ~~`PHNH_101`–`PHNH_170`~~ → [PHNH_024]–[PHNH_052], [PHNH_191]–[PHNH_194] | ~55 → **33** | `…/CRNR-PHO-NHOM-P2.md` |
| **P3** — Quyền phó nhóm (ngoài popover / Cài đặt / Nhóm chung) | CR-02 (vế quyền), BR-09, BR-10 (câu 1 theo GA-02), BR-13 · **AC-10, AC-11, AC-12, AC-24** · QT1-02, 03, 08, 10, 11, 13 · QT2-03, QT2-04 (vế duyệt / từ chối) · SEC-1, SEC-2, SEC-5 (vế đổi tên / avatar), SEC-6 (vế đổi tên, thêm thành viên) · E2E-8 (vế AC-12, AC-24) · phủ định ZPN:56 (điều kiện Thêm thành viên / Link nhóm không đổi) · QT1-11 đủ 5 mục × (phó / thường) + mức "Tất cả" giữ nguyên (GA-07, Q-16) | N1, N3, N4; TK-B, TK-C, TK-D; U-QL, U-NQ, U-ADM; F1, F3 | Regression đổi tên / avatar trưởng nhóm · Q-16 `❓` · Q-12 `Chờ` (Zalo từ chối lý do khác) ~2 | ~~`PHNH_201`–`PHNH_270`~~ → [PHNH_053]–[PHNH_087], [PHNH_195]–[PHNH_201] (regression đổi tên / avatar trưởng nhóm = [PHNH_195], [PHNH_196]: ĐO & GHI so G008 UC-04 — chưa khẳng định, CẦN Hồng quyết) | ~55 → **42** | `…/CRNR-PHO-NHOM-P3.md` |
| **P4** — Cài đặt nhóm + làm nổi tin + mức quyền | CR-03, BR-10 (câu 3), BR-11, BR-36 · **AC-09, AC-14, AC-21** · QT1-09, QT2-04 (vế điều khiển + note) · MIG-02 · SEC-5 (vế Cài đặt), SEC-7 (vế toggle), SEC-12 · regression G026 (3 toggle + 4 quyền, thành viên thường chỉ xem) · Q-08 chữ note | N4, N5, N10; TK-B, TK-C, TK-D; U-QL, U-ADM | A11Y-3 · `Chờ Q-11` (chìa khóa xám) ~2 · `Chờ Q-08` (toast ép thao tác) ~2 · E2E cài đặt ghi lên Zalo 1 | ~~`PHNH_301`–`PHNH_370`~~ → [PHNH_088]–[PHNH_109], [PHNH_202]–[PHNH_208] | ~50 → **29** | `…/CRNR-PHO-NHOM-P4.md` |
| **P5** — Đồng bộ hai chiều, kết nối lại, chuyển quyền, rời nhóm | CR-01 (đồng bộ), CR-05, BR-04, 06, 07, 08, 30, 31, 32, 33, 34 · **AC-13, AC-15, AC-16, AC-17, AC-22** · QT1-14 (GA-03: [PHNH_126], [PHNH_129], [PHNH_130]) · MIG-01 · SEC-7 (3 thao tác: xóa thành viên, đổi tên, duyệt), SEC-8 · E2E-4, E2E-6, E2E-7, E2E-10 · GA-05 (tìm kiếm trong danh sách chọn trưởng, §3.2.7) · AC-13 chỉ kiểm NOTI-01/02 **sau** đồng bộ (không lặp P7) | N6-01…06, N7, N8, N10, **N4** (SEC-7 duyệt, F3); TK-B, TK-C, TK-D | EX-1, EX-6 · PERF-1 · `Chờ Q-09` (BR-33 phó nhận thông tin) ~2 · Q-01 ĐO & GHI ~2 | ~~`PHNH_401`–`PHNH_470`~~ → [PHNH_110]–[PHNH_134], [PHNH_209]–[PHNH_214] | ~55 → **31** | `…/CRNR-PHO-NHOM-P5.md` |
| **P6** — Nhóm chung + tab Nhóm của tôi + bình chọn + cộng đồng | CR-04, BR-03, BR-14, BR-15, BR-16 · **AC-18, AC-19, AC-20, AC-26** · QT1-07, QT1-12 · QT2-05, QT2-06, QT2-07 · SEC-9, SEC-10, SEC-11, SEC-13 · phủ định ZPN:51 (không cài đặt riêng cộng đồng), ZPN:52 (không tạo / nâng cấp cộng đồng) | NC-1…5, CD-1, N4 (bình chọn), V; TK-C, TK-D; U-QL, U-MT | EX-5 · `Chờ Q-13` (quy mô cộng đồng) ~2 · Q-21 ĐO & GHI ~1 | ~~`PHNH_501`–`PHNH_570`~~ → [PHNH_135]–[PHNH_161], [PHNH_215]–[PHNH_221] | ~45 → **34** | `…/CRNR-PHO-NHOM-P6.md` |
| **P7** — Thông báo trong hội thoại + tổng hợp | NR-02, BR-24…29 · **AC-23, AC-25** · NOTI-03, 04 (từ Zalo, nhiều thành viên, tên người thực hiện), NOTI-05, NOTI-06 (GA-11, 1 case) · MIG-03 · SEC-14 · E2E-8 (vế AC-25), E2E-9 · phủ định ZPN:54 (không thông báo khi tham gia qua link / QR, rời nhóm, chuyển quyền) · GA-04 (không tính chưa đọc) | N2, N4, N10; TK-B, TK-C, TK-D; F1…F5, H | A11Y-4 · PERF-2 · EX-2 · SEC-14 · `Chờ Q-05` (người thực hiện không xác định) ~2 · `Chờ Q-06` (rút gọn nhiều tên) ~2 · `Chờ Q-20` (duyệt link có NOTI-03?) ~1 · Q-19 `❓` ~1 | ~~`PHNH_601`–`PHNH_670`~~ → [PHNH_162]–[PHNH_184], [PHNH_222]–[PHNH_229] | ~48 → **31** | `…/CRNR-PHO-NHOM-P7.md` |

**Dải ID:** 7 dải không chồng, mỗi dải chừa ~15–20 ID trống để bổ sung (001–070 / 101–170 / … / 601–670); khoảng 071–100, 171–200, … để trống; **701–799 dự phòng P8**. Sau Phase 3 orchestrator gộp part vào file chính `wiki/qa/test-cases/CRNR-PHO-NHOM.md`, đánh số lại liên tục + ID-MAP (như đợt 1–2). Part đặt ở `wiki/qa/test-cases/_parts-CRNR-PHO-NHOM/` (không phải `_parts/` chung). **Dải part chỉ có giá trị lịch sử** — tham chiếu dùng ID file gộp.

### 7.2 Ranh giới để tránh trùng giữa part (kế hoạch Phase 2 — nhãn P1…P7 là part gốc; case thực xem 7.0 / ID-MAP)

- **Nhãn / popover:** P1 sở hữu nhãn Sidebar + popup Danh sách thành viên + QT3 (AC-02, 03 = QT3-01…07). P2 **không** viết lại "popover có mục gì" — chỉ bắt đầu từ bước click "Thêm phó nhóm" / "Gỡ vai trò phó nhóm". Nhãn trong **danh sách chọn trưởng mới** thuộc P5 (BR-31).
- **Xóa khỏi nhóm:** P1 (UF-03, AC-08, QT1-04/05/06, NOTI-04 từ Zalo Chat). Xóa người được xem ở Nhóm chung = P6. "Xóa phó khi phó mất vai" (BR-34) = P5.
- **Thông báo:** NOTI-01 / 02 từ Zalo Chat → P2; từ Zalo ở AC-13 → P5 (đủ NOTI-01/02 trong cùng case, **P7 không lặp**); NOTI-03 trong AC-24 → P3; NOTI-04 trong AC-08 → P1, trong AC-23[2] → P7. P7 sở hữu: **BR-24 (mỗi lần một thông báo, thất bại không tạo, thông báo cũ giữ nguyên), BR-25, 26, 27, 28, 29**, AC-23, AC-25, NOTI-05, NOTI-06, MIG-03.
- **TOAST:** TOAST-01…05 và nhánh TOAST-06 của UF-01/02 → P2; TOAST-06 của toggle → P4; TOAST-06 của 3 thao tác còn lại → P5. Case TOAST khác không lặp.
- **Cài đặt nhóm:** P4 sở hữu toàn bộ control + MIG-02; **duyệt / từ chối** là P3; bật / tắt duyệt kèm NOTI-05 là P7 (P4 chỉ kiểm quyền chỉnh toggle).
- **Quyền Gopany × vai trò (tích hai tầng):** mỗi ô có Gopany "Admin / Quản lý nhóm" → ở part của thao tác (QT1-01 P2, QT1-08 và QT1-13 P3). QT1 "Không xét" kiểm bằng U-NQ ở cùng part (QT1-04 P1…).
- **Đồng bộ (BR-06):** P5 sở hữu mọi nhánh Zalo → Gopany của **vai trò**. Thông báo và đổi thành viên / hình thức tham gia từ Zalo (AC-25) = P7. Click liên tục = P2.
- **Phủ định ngoài phạm vi (`ZPN:49-56`):** 49 → P1 · 50 → P1 · 51 → P6 · 52 → P6 · 53 → P2 · 54 → P7 · 55 → P1 · 56 → P3. Mỗi mục đúng 1 case.
- **Security:** mỗi SEC-n thuộc đúng một part (bảng §5.3); vế "UI" của case thường cùng vế ép yêu cầu — **tách 2 case** chỉ khi hai vế dùng seed khác nhau.

## 8. Danh sách Q (từ intake) + Q bổ sung của planner

Q-01…Q-18 **giữ nguyên số và nội dung của intake** (`INTAKE-CRNR-PHO-NHOM.md` §8) — dùng làm nguồn khi writer ghi `Chờ Q-nn`. Bảng dưới gom cách xử lý cho Phase 3 (chặn / không chặn) và Q mới nối tiếp: Q-19…Q-21 do planner (TP gốc); **Q-22…Q-37 bổ sung từ Phase 3** (16 Q tạm của các part, đổi số khi gộp — `ID-MAP.md` §3; không Q nào chặn toàn cục). Cột "Xử lý" của Q-05…Q-13 đã ghi **case thực** theo file case gộp.

> **Lưu ý trùng số Q:** Q-33 và Q-34 **của Z07** (Nhóm chung đang mở khi vai đổi — BR-06 vs `NRTT:484`; TOAST-06 khi xóa người được xem) **khác** Q-33 / Q-34 của G033 và Q-44 của NR-DA-XEM-TIN-GUI mà TP / intake §4A nhắc ở §6.1. Q đánh số riêng từng feature (brief §4).

| Q | Loại | Tóm tắt | Xử lý trong case |
| --- | --- | --- | --- |
| Q-01 | MỘT PHẦN → **GA-01 đã duyệt** | Ngưỡng / cơ chế đồng bộ BR-06 (DXTG "10 phút") | Expected khẳng định hiệu ứng, ĐO & GHI thời gian (PERF-1); **không** `Chờ` hàng loạt; không có số giây |
| Q-02 | Không chặn | BR-10 câu 1 vs câu 3 | GA-02: theo QT1-09; không test "cài đặt bổ sung sau" |
| Q-03 | MỘT PHẦN → **GA-03 đã duyệt** | Mọi nhân sự qua TK trưởng/phó đều xóa được thành viên | Viết theo chữ QT3-03, Trace `QT3-03 · GA-03`, không `Chờ`; Note "BA trả lời khác → lật". File case: GA-03 ở Trace **11 case** ([PHNH_009], [011], [018], [019], [026], [055], [092], [126], [129], [130], [151]) — gồm cả QT1-02/03, QT1-09, QT1-12, QT1-14 |
| Q-04 | Không chặn | NOTI có tính chưa đọc / preview / push? | GA-04; chỉ nhóm B ĐO & GHI |
| Q-05 | Không chặn (`Chờ` ca ngoài AC-25) | Tên người thực hiện khi Zalo không trả / đã rời / TK liên kết khác | `Chờ Q-05` **2 case nhóm A**: [PHNH_182], [PHNH_183] (TP ban đầu xếp B) |
| Q-06 | Không chặn (`Chờ` phần cực đoan) | Giới hạn số tên, rút gọn, tên dài / trùng | Ca 2 người (AC-25[1]) bình thường; ca ≥ 5 tên: ĐO & GHI nhóm B ([PHNH_218], [PHNH_223]) + **1 `Chờ Q-06` nhóm A** [PHNH_184] |
| Q-07 | Không chặn | Không có Figma: vị trí, tooltip ⋮, hướng popover, bàn phím | a11y chỉ ĐO & GHI |
| Q-08 | Không chặn (`Chờ` ép thao tác) | Chữ đầy đủ note cuối popup; toast G026 E01 có đổi? | Ca hiển thị note: chỉ khẳng định cụm "trưởng và phó nhóm"; ca ép thao tác `Chờ Q-08` **nhóm A**: [PHNH_097], [PHNH_100] (TP xếp B) |
| Q-09 | **MỘT PHẦN — không có GA** | BR-33 phó nhận "thông tin thành viên rời nhóm" ở đâu / dạng gì | **`Chờ Q-09`** vế "phó nhận thông tin": [PHNH_133] (A; BR-33 phủ một phần); ca đổi chữ checkbox viết bình thường [PHNH_132]; cùng câu hỏi với Q-20 của NR-NGUOI-GUI-TEN-FILE (Z02) → gửi BA chung |
| Q-10 | Không chặn | Thứ tự phó / thường khi lọc danh sách chọn trưởng | GA-05 (§3.2.3, §3.2.7) |
| Q-11 | **MỘT PHẦN — GA-06 chỉ bù phần còn lại** | Chìa khóa xám của phó nhóm | **`Chờ Q-11`** chỉ chi tiết chìa khóa xám: [PHNH_107], [PHNH_108] (A); phần nổi bật / thường theo GA-06 [PHNH_102]–[PHNH_106] |
| Q-12 | Không chặn (`Chờ`) | Zalo từ chối lý do khác (> 100 thành viên, khóa quyền sửa) | `Chờ Q-12` 2 case nhóm B: [PHNH_198], [PHNH_199] (cần công cụ Q-14) |
| Q-13 | Không chặn (`Chờ` quy mô) | Phó cộng đồng có thật? NOTI hàng loạt? Dựng cộng đồng lớn? | AC-26 bình thường [PHNH_156]; `Chờ Q-13` quy mô nhóm B: [PHNH_217], [PHNH_218] (cách dựng cộng đồng lớn CD-L chờ Q-13) |
| Q-14 | Không chặn — Dev | Công cụ giả lập | `Blocked (Chờ Q-14)` khi chạy; Expected giữ nguyên |
| Q-15 | Không chặn | NOTI-06 là hành vi của NR đổi tên nhanh? | GA-11: 1 case (P7) |
| Q-16 | Không chặn | QT1-11 vs G014 BR12 / G023 BR04 | GA-07 |
| Q-17 | Không chặn | Echo từ Zalo / nhiều phiên | GA-08: đúng một thông báo |
| Q-18 | Không chặn | TOAST-06 áp mọi thao tác hay vài thao tác | GA-09: 4 thao tác đại diện (toggle, xóa thành viên, đổi tên, duyệt) |
| **Q-19 (mới)** | **Không chặn** — BA | **Thứ tự các tên trong NOTI-03 / NOTI-04 khi nhiều thành viên cùng một lần** (BR-27 chỉ nói "ngăn cách bằng dấu phẩy"; ví dụ AC-25 ghi "F, G"). Theo thứ tự thêm, theo bảng chữ cái, hay theo Zalo trả về? | **Thực tế:** [PHNH_169] (AC-25[1]) **không chấm thứ tự** hai tên; [PHNH_175] cũng không chấm; thứ tự chỉ ĐO & GHI ở [PHNH_224] (B); không `Chờ`. GA-12 **ĐỀ XUẤT**, không làm căn cứ, không ghi Trace |
| **Q-20 (mới)** | **Không chặn** — BA | **Duyệt người xin vào nhóm** (AC-12, "F trở thành thành viên theo logic duyệt hiện tại") có sinh NOTI-03 "được {người thực hiện} thêm vào nhóm" không? ZPN:54 nói không thêm thông báo khi tham gia qua link/QR, nhưng người được **phó nhóm / trưởng nhóm duyệt** có thể được xem là "được thêm" | Case AC-12 ([PHNH_077] bật, [PHNH_078] tắt "xem tin gần đây") kiểm F1 thành thành viên + quyền xem lịch sử; vế "có / không NOTI" ghi **`Chờ Q-20`** ở [PHNH_181] (A, 1 case), không dùng GA-13 làm căn cứ |
| **Q-21 (mới)** | **Không chặn** — BA | Dòng nhóm mà user **không có quyền truy cập hội thoại** (U-MT với NC-4) trong popup Nhóm chung: **ẩn** hay **hiển thị nhạt + icon "…" ẩn**? QT2-05 chỉ định "không hiển thị icon / checkbox disable, dòng nhạt" nhưng NRTT liệt kê nhóm "user được phép xem" | [PHNH_150] (A, điều kiện / hiển thị theo QT2-05) + **[PHNH_216] nhóm B ĐO & GHI**; không khẳng định ẩn / nhạt. **Đề xuất đóng:** `NRTT:477`, `NRTT:459` có vẻ đã trả lời "ẩn" (nhóm không có quyền truy cập không nằm trong danh sách Nhóm chung) → BA xác nhận rồi đóng, chuyển [PHNH_216] sang nhóm A (§9) |
| **Q-22** (Phase 3) | Không chặn | Phản hồi (toast, mã lỗi) khi **yêu cầu ép thao tác trái quyền bị từ chối** (xóa phó / trưởng, giải tán, chuyển quyền, thêm / gỡ phó, đổi tên, duyệt, thêm thành viên, Link nhóm, xóa người được xem, kết thúc bình chọn, thêm phó cộng đồng — không phải do vai trò vừa đổi). ZPN chỉ có TOAST-06 cho trường hợp vai trò vừa đổi (`ZPN:227`, BR-08) | Kết quả dữ liệu khẳng định; phản hồi ghi Actual: [PHNH_021], [PHNH_022], [PHNH_048], [PHNH_049], [PHNH_050], [PHNH_056]–[PHNH_058], [PHNH_064], [PHNH_065], [PHNH_081], [PHNH_086], [PHNH_087], [PHNH_147], [PHNH_148], [PHNH_154], [PHNH_159]; gửi BA + Dev cùng Q-08, Q-18 |
| **Q-23** | Không chặn | Xóa khỏi nhóm khi người bị xóa đã tự rời nhóm, hoặc vừa được bổ nhiệm phó trong lúc popup xác nhận đang mở: kết quả, toast? TOAST-05 / BR-21 chỉ áp cho Thêm / Gỡ phó | [PHNH_190] B (ĐO & GHI); gửi BA cùng Q-12, Q-18 |
| **Q-24** | Mở — BA (`Chờ`) | Esc / click ra ngoài khi Thêm / Gỡ phó đã gửi và đang chờ Zalo xác nhận: có huỷ yêu cầu không, toast / thông báo khi Zalo xác nhận sau đó? (`ZPN:69`, UF-01/02 dòng phụ 4) | `Chờ Q-24`: [PHNH_192] (B) |
| **Q-25** | Mở — BA (`Chờ`) | Hai phiên cùng bấm Thêm / Gỡ phó cho một người: phiên chậm nhận toast gì — không thuộc TOAST-03 / 05 / 06? | `Chờ Q-25`: [PHNH_193] (B) |
| **Q-26** | Mở — BA | QT1-11 "tạo ghi chú / nhắc hẹn": "tạo ghi chú" là thao tác nào (G011a "Ghi chú" là hồ sơ KH nội bộ)? Nhắc hẹn loại "Cá nhân" (`G019:22`) có bị chặn với thành viên thường không, hay chỉ loại "Mọi người"? | [PHNH_074], [PHNH_075] chỉ viết vế nhắc hẹn "Mọi người" → **QT1-11 phủ một phần**. Vế "tạo ghi chú": **chưa có case** (file case 18/12 sau review loop 0), **KHÔNG tính phủ**. **CẦN Hồng quyết (chưa chốt):** có thêm ngay 1 case nhóm A `Chờ Q-26` không? Nếu có → nối cuối nhóm A, **dịch ID nhóm B +1** ([PHNH_185]→[PHNH_186]…) và TP đồng bộ lại ID; mặc định đang áp: không thêm |
| **Q-27** | Mở — BA | Trưởng / phó thêm bằng "Thêm thành viên" một người đang ở danh sách chờ duyệt (qua link): vào ngay, rời danh sách chờ? NOTI-03? Hiển thị kết quả tìm kiếm? | [PHNH_200] B (ĐO & GHI; lý do AC-24 dùng F4) |
| **Q-28** | Mở — BA + Dev | Trưởng nhóm nới quyền đổi tên & ảnh cho mọi thành viên ngay trên app Zalo: Zalo Chat hiển thị "Quyền sửa thông tin nhóm" ở mức nào, có ép lại "Chỉ trưởng và phó nhóm" lên Zalo, thành viên thường có icon đổi tên? (BR-11 "luôn", `ZPN:188`) | [PHNH_205] B |
| **Q-29** | Mở — BA | Note cuối popup Cài đặt nhóm có hiển thị khi TK liên kết là trưởng / phó (điều khiển enable) không? QT2-04 (`ZPN:154`) chỉ nêu note ở cột "không thỏa mãn điều kiện" | [PHNH_204] B |
| **Q-30** | Mở — BA | Vai trò đổi trong lúc hội thoại đang mở: tin đã gửi đổi kiểu làm nổi ngay hay chỉ khi mở lại hội thoại? (BR-36 "vai trò hiện tại" vs AC-21 "A mở hội thoại") | [PHNH_206] B; gửi BA cùng Q-11 |
| **Q-31** | Mở — BA (`Chờ`) | TK liên kết đang là phó bị xóa khỏi nhóm trên Zalo trong lúc user đang mở popup Cài đặt nhóm / Sidebar của hội thoại TK đó: popup đóng, chuyển chỉ xem hay giữ nguyên? (BR-06 `ZPN:183`) | `Chờ Q-31`: [PHNH_214] (B); liên quan [PHNH_115] |
| **Q-32** | Mở — không chặn | AC-22 (`ZPN:269`) "Popover theo vai trò mới" cho TK thành viên thường vs QT3-06 (`ZPN:170`) TK thường không có icon ⋮: BA muốn kiểm "không icon ⋮" hay AC định dùng TK trưởng? | [PHNH_118] viết theo QT3-06; vế popover theo vai mới ở [PHNH_119] |
| **Q-33** | Mở — không chặn | **Popup / Sidebar Nhóm chung đang mở khi vai trò đổi trên app Zalo:** cập nhật ngay không? BR-06 (`ZPN:183`, QT2 áp cho Nhóm chung `ZPN:147`) đòi cập nhật không tải lại, còn `NRTT:484` (BR-34, phần giữ nguyên) nói danh sách giữ tới khi mở lại — mâu thuẫn tài liệu, không phải ngưỡng thời gian Q-01. **(Q-33 của Z07 ≠ Q-33 của G033.)** | [PHNH_215] B, [PHNH_219] B; gửi BA cùng Q-01 |
| **Q-34** | Mở — không chặn | **Xóa người được xem tại Nhóm chung khi TK liên kết vừa mất vai phó / trưởng:** TOAST-06 của ZPN "Bạn không còn quyền thực hiện thao tác này." (GA-09) hay TOAST-06 của NRTT "Chưa xóa được {Tên hiển thị} khỏi nhóm." (`NRTT:171`, `NRTT:518`)? **(Q-34 của Z07 ≠ Q-34 của G033.)** | [PHNH_220] B; gửi BA cùng Q-18 |
| **Q-35** | Mở — không chặn | Thông báo đã hiển thị (NOTI-01…04) có cập nhật tên khi tên gợi nhớ đổi / bị xóa sau đó, hay giữ tên tại thời điểm tạo? (BR-24 "thông báo trước đó giữ nguyên", BR-26) | [PHNH_227] B; gửi BA cùng Q-05, Q-06 |
| **Q-36** | Mở — không chặn | Thay đổi thành viên / hình thức tham gia (NOTI-03 / 04 / 05) phát sinh trên Zalo trong lúc TK liên kết ngắt kết nối: kết nối lại có tạo thông báo không, giờ thay đổi hay giờ nối lại? BR-07 (`ZPN:184`) chỉ quy định vai trò | [PHNH_228] B; gửi BA + Dev |
| **Q-37** | Mở — không chặn | Xóa nhiều thành viên một lần (trên app Zalo): một NOTI-04 gộp tên hay mỗi người một thông báo? BR-27 chỉ quy định "một thông báo" cho thêm nhiều | [PHNH_229] B; gửi BA cùng Q-06, Q-19 |

### 8.1 GA mới (ĐỀ XUẤT — CHƯA DUYỆT; không dùng làm căn cứ Expected)

| GA | Giả định đề xuất | Gắn với | Cách dùng đến khi Hồng duyệt |
| --- | --- | --- | --- |
| GA-12 (ĐỀ XUẤT) | NOTI-03 / NOTI-04 nhiều thành viên: tên xếp **theo thứ tự các thành viên được thêm / xóa trong yêu cầu** (như ví dụ AC-25) | Q-19 | [PHNH_169], [PHNH_175] không chấm thứ tự; đo ở [PHNH_224]; không ghi `GA-12` ở Trace (file case xác nhận: GA-12 không dùng) |
| GA-13 (ĐỀ XUẤT) | Duyệt người xin vào qua link = "tham gia qua link" → **không** NOTI-03 (theo `ZPN:54`) | Q-20 | `Chờ Q-20` ([PHNH_181]); không dùng GA-13; không ghi Trace |

> **Chưa duyệt — CẦN Hồng quyết (§9):** GA-12 / GA-13 duyệt hay giữ Chờ / ĐO & GHI. Trạng thái hiện tại không làm căn cứ Expected.

## 9. Quyết định của Hồng — ĐÃ CHỐT vs CẦN Hồng quyết (chưa chốt)

### 9.1 ĐÃ CHỐT (chỉ mục có trong brief §7 / §8; file case Quy ước 15 "Chính sách Hồng (ĐÃ CHỐT)")

- 17/12: Gate high-risk → **shift-left Phase 2–3**, giữ hard gate `security-test` + `cross-service-e2e`; không thu hẹp phạm vi; Q gửi BA song song; **duyệt GA-01…GA-11** của intake (case dựa GA ghi `GA-nn` ở Trace).
- Q-01 / Q-03 có GA-01 / GA-03 đã duyệt → **không đánh `Chờ` hàng loạt**; chỉ vế không có GA bù mới `Chờ` (căn cứ brief §7 mục 2 + GA-01 / GA-03 đã duyệt). Hai mặc định "thiếu công cụ Dev → `Blocked (Chờ Q-14)`" và "MIG chạy 1 lần / Round, Round 2 / 3 `NA`" **không** có trong brief §7 / §8 → đã chuyển sang §9.2 điểm 5 (chưa xác nhận).
- Chấm review (18/12, SCORING HB-064): AC chỉ có case `Chờ Q` **không tính vào phần thiếu** acCoverage khi chấm design.
- Không sửa case của feature cũ bị ảnh hưởng — chỉ ghi "Ảnh hưởng chéo" (§6.1).

### 9.2 CẦN Hồng quyết (CHƯA CHỐT — không tự quyết, không dùng làm căn cứ Expected)

1. **GA-12** (thứ tự hai tên AC-25[1] theo ví dụ tài liệu) và **GA-13** (duyệt qua link = không NOTI-03): duyệt hay giữ `Chờ` / ĐO & GHI. Hiện: [PHNH_169], [PHNH_175] không chấm thứ tự (đo ở [PHNH_224]); [PHNH_181] `Chờ Q-20`.
2. **Q-21 có thể đóng** theo `NRTT:477` / `NRTT:459` (nhóm user không có quyền truy cập không nằm trong danh sách Nhóm chung): nếu BA xác nhận "ẩn" → chuyển [PHNH_216] sang nhóm A (case mới nối cuối nhóm A theo brief §7 — không sắp lại case cũ).
3. **SEC-11 phủ một phần** ([PHNH_158], [PHNH_159]): không ép giải tán CD-1 (lỗ hổng nếu có sẽ phá cộng đồng seed khó dựng lại) — muốn đủ thì planner thêm **cộng đồng nháp tiêu hao** (tương tự NP3).
4. **QT1-11 phủ một phần** (Q-26 "tạo ghi chú" / nhắc hẹn "Cá nhân") và **BR-33 phủ một phần** (Q-09): gửi BA; chưa có đáp án. Vế "tạo ghi chú" của QT1-11 **chưa có case, KHÔNG tính phủ** (ma trận file case). **CẦN Hồng quyết (chưa chốt):** thêm ngay 1 case nhóm A `Chờ Q-26` (đủ bước, chạy được khi BA chốt) không? Có → case mới nối cuối nhóm A, **dịch ID nhóm B +1** ([PHNH_185]→[PHNH_186]…, TP đồng bộ lại ID); mặc định: không thêm.
4b. **[PHNH_195] / [PHNH_196] (nhóm B, regression G008 UC-04) là ĐO & GHI** so với G008 UC-04 (`G008:130-132`, `:135`, `:143`, BR17 `:302`), không kết luận Fail, báo BA. **CẦN Hồng quyết (chưa chốt):** nếu Hồng / BA xác nhận G008 UC-04 là căn cứ khẳng định cho QT1-08 / QT2-03 → chuyển hai case sang nhóm A (Trace `QT1-08 · G008 UC-04` / `QT2-03 · G008 UC-04`; vế 101 ký tự của [PHNH_196] vẫn ĐO) — đổi ID, TP đồng bộ lại.
5. **Mặc định đang áp, chưa xác nhận** (file case Quy ước 15): thông báo bổ nhiệm / gỡ phó tại hội thoại **chính TK được bổ nhiệm** hiện **tên Zalo** "Dương Quốc Đạt" (BR-26 / `ZPN:232`; [PHNH_025], [PHNH_110], [PHNH_111]); toast giải tán khi thành viên cuối rời = "Đã giải tán nhóm" (`G008:191`; [PHNH_131]); dòng "Bạn" của TK phó có nhãn "Phó nhóm" (BR-35; [PHNH_003]); **thiếu công cụ Dev (ép yêu cầu / HOLD / ngắt-nối, §3.3) → `Blocked (Chờ Q-14)`, Expected giữ nguyên** (cách xử lý của planner ở intake Q-14, không phải quyết định Hồng); **MIG chạy 1 lần / Round, Round 2 / 3 `NA`** (thiết kế planner / writer, file case Quy ước 7) — xác nhận hai mặc định này ở điểm 9.
6. **Lệch TP có chủ đích** (case khác TP ban đầu — xin xác nhận giữ): đích ép giải tán / chuyển quyền = **NP3** thay N1 (SEC-1/2); AC-24 dùng **F4** thay F1; toggle "Duyệt thành viên" kiểm ở **N5** ([PHNH_091]) và NOTI-05 ở **N2** thay N4; SEC-7 vế duyệt dùng **N4 / F3**; vế TP xếp B nhưng viết A (§7.0).
7. **Seed:** ~16 nhóm + NP3 + 3 app Zalo + 4 user; N10 `Blocked (môi trường)` nếu env đã deploy; CD-1 / N9 / CD-L dựng đủ quy mô (Q-13); **KP-N2-P7**: file case coi là trạng thái chuẩn, nếu Hồng / Dev muốn chụp ảnh baseline trước deploy cho N2 thì cần xác nhận.
8. **Ảnh hưởng chéo cần báo (không sửa, §6.1):** G008:185 / 190 / 192; G036:152 (BR19) vs `ZPN:232`; G029:91; NR-THONG-TIN-TK-NHOM-CHUNG tab "Nhóm của tôi" (~30 chỗ) + TOAST-06 `NRTT:518`; G025 spec + `G025_TESTCASES.md:130-132`; NR-NGUOI-GUI-TEN-FILE Q-20 **cùng câu hỏi** với Q-09 Z07 (gửi BA chung); NR-TIM-NHOM-CHUNG (Z06) tab Nhóm của tôi tính cả phó.
9. **CẦN Hồng quyết (chưa chốt) — xác nhận 2 mặc định ở điểm 5:** (a) thiếu công cụ Dev (Q-14) → `Blocked (Chờ Q-14)` khi chạy, Expected giữ nguyên; (b) MIG chạy 1 lần / Round, Round 2 / 3 `NA`. Chưa xác nhận → vẫn áp như hiện tại, không đổi Expected / ID.

## Lịch sử

- 2026-12-18: tạo test plan Phase 2 (qa-test-planner), 7 part, ~360 case ước, GA-12 / GA-13 và Q-19…Q-21 đề xuất.
- 2026-12-18: đồng bộ sau Phase 3 gộp (qa-test-planner): 229 case (A184 / B45, `Chờ` 16) thay ước ~360; ID file gộp cho SEC / E2E (ID-MAP §4); thủ tục ép / HOLD / ngắt-nối §3.3; seed bổ sung (NP3, N2 / N3 duyệt tắt, N4 vào seed P5, cách dựng N7, TK-C tạm phó N8, Entry kết bạn, phiếu PV, khôi phục P, CD-L, dữ liệu tự đặt); baseline BL-ORD / BL-N10 / BL-N10-CHAT; sửa mâu thuẫn N4 và tên D; Q-22…Q-37; thứ tự chạy theo Quy ước 14; lệch khác (G025 `:130-132`, AC-24 F4, §3.2.4 TK-D chọn nhiều → TK-C).
- 2026-12-18: đồng bộ sau sửa review loop 0 (qa-test-planner, ID không đổi): Q-26 + §9 điểm 4 — vế "tạo ghi chú" QT1-11 chưa có case, KHÔNG tính phủ, thêm điểm CẦN Hồng quyết (thêm 1 case nhóm A `Chờ Q-26`, dịch ID nhóm B +1); §7.0 / §7.1 P3 + §1 regression + §9 điểm 4b — [PHNH_195] / [PHNH_196] là ĐO & GHI so G008 UC-04, chuyển A nếu Hồng / BA xác nhận; GA-03 ghi kèm ở U-NQ, N6, §3.2.3, E2E-10, P5 QT1-14, bảng Q-03 (11 case); kiểm lại SEC 43 / E2E 29 theo bảng hard gate file case — khớp, không đổi.
- 2026-12-18: dọn sau re-review loop 1 (qa-test-planner, ID không đổi): SF-4 — bỏ "Blocked (Chờ Q-14)" và "MIG 1 lần / Round, Round 2 / 3 NA" khỏi §9.1 "ĐÃ CHỐT", chuyển §9.2 điểm 5 + thêm điểm 9 (CẦN Hồng xác nhận), sửa con trỏ ở đầu file; N-9 — §5.5 EX-2 khớp [PHNH_164] (bốn cửa sổ, thêm rồi gỡ G); N-10 — §6 trạng thái review "loop 0 PASS 94, loop 1 PASS 94".
