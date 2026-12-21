---
featureId: CRNR-PHO-NHOM
caseCode: PHNH
title: "[Zalo Chat] Bổ sung vai trò phó nhóm (ZC-024)"
sourceDoc: "tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung vai trò phó nhóm.md (CR-NR, ID ZC-024, Requested by Mingi - Khách hàng, Date 17/11/2026, Priority Medium, Status Approved, BA Nguyễn Thị Phương Thảo; Outline updatedAt 2026-11-26, tải 2026-12-17; 289 dòng, đọc đủ; trích ZPN:<dòng>)"
specDependencies: "tailieu/G008 - Quản lý nhóm.md · G026 - Cài đặt nhóm (1).md · G025 - Bình chọn (1).md · G033 - Màn Link nhóm (1).md · G036 - Giao diện khung hội thoại.md · G003 - Chat.md · G011 - Panel Thông tin.md · G014 - Ghim tin nhắn (2).md · G023 - Gửi danh thiếp & Nhãn dán.md · G029 - Đếm tin nhắn chưa đọc.md · [NR] xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md · [NR] Hiển thị người đã xem tin nhắn gửi đi v1.1.md · [CR] xem lịch sử nhóm cho thành viên mới (1).md"
uiReference: "— (tài liệu không có ảnh / Figma; cột User Interface = —)"
createdBy: QA
createdAt: 2026-12-17
phase: "1 — intake & classification"
status: high-risk-pending-confirmation
lane: high-risk
---

# INTAKE — CRNR-PHO-NHOM Bổ sung vai trò phó nhóm (quyền quản trị + đồng bộ hai chiều + thông báo trong hội thoại)

> Phase 1 (qa-intake-classifier), run /qa-orchestrator 17/12/2026, dòng Z07. Brief: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`.
> **Quy ước project (theo brief §1, §3):** không có `wiki/features/FEAT-*.md`, không có `.project-config.yml` → config inline, disciplines = [qa], nền tảng web (CRM Zalo Chat), automation chưa cấu hình (Phase 4/5 bỏ qua, chỉ liệt kê ứng viên); featureId = `CRNR-PHO-NHOM`, mã case = `PHNH`, tiền tố trích = `ZPN:`; không claim, không tick FEAT §4.4. Tài liệu trong `tailieu/` là bản duy nhất và hiện hành: spec khác chưa phản ánh ZPN = **spec chưa cập nhật**, ghi ở §4A / điểm vênh Đ-xx (không phải thiếu file). Chỉ verify In Scope (ZPN:33-43); phần "giữ nguyên" (ZPN:45) chỉ dùng làm căn cứ.
> **Trích dẫn khác:** `NRTT:` = `[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md`; `DXTG:` = `[NR] … Hiển thị người đã xem tin nhắn gửi đi v1.1.md`; `G0xx:` = dòng trong file hiện hành cùng mã ở `tailieu/`. Tên file tiếng Việt có thể khác chuẩn Unicode → tra bằng glob.

## 1. Nguồn và AC-source (B1)

- **AC-source = ZPN**: §11 Acceptance Criteria **AC-01…AC-26** dạng Given/When/Then (ZPN:248-273, nhiều AC có kịch bản con [1][2][3]), bổ trợ bởi §4 Change Details CR-01…CR-06 + NR-01, NR-02 (ZPN:63-70), §6 User Flow UF-01…UF-03 (ZPN:86-119), §7 ba bảng quy tắc (ZPN:128-171), §8 **BR-01…BR-36** (ZPN:178-213), §9 TOAST-01…06 (ZPN:222-227), §10 NOTI-01…06 (ZPN:236-241), §12 Data Migration (ZPN:280-282). Đủ để suy ra kỳ vọng. **Không `blocked-no-ac`.**
- Tài liệu **đã đánh mã** đầy đủ (CR / NR / UF / BR / AC / TOAST / NOTI) → **dùng nguyên mã tài liệu**. Chỉ ba bảng §7 không có mã → intake gán `QT1-nn` / `QT2-nn` / `QT3-nn` theo STT (§2.1).
- Không có ảnh / Figma / mockup. Change Log trống (ZPN:289). Status **Approved**. Chưa biết build / Dev assignee.
- **Phạm vi:** hội thoại nhóm tại Zalo Chat **gồm cả cộng đồng Zalo đang hiển thị tại Zalo Chat**, trong phạm vi hội thoại user có quyền truy cập (ZPN:33; BR-03).
- **Ngoài phạm vi (ZPN:49-56) — chỉ viết case phủ định, không viết case chức năng:** thao tác Thêm phó nhóm / Gỡ vai trò / Xóa khỏi nhóm tại popup **Danh sách thành viên** của popup Thông tin nhóm · Chuyển quyền trưởng nhóm trong popover Sidebar Thành viên · cài đặt riêng cộng đồng (Quyền xem danh sách thành viên) · tạo cộng đồng / nâng cấp nhóm · phó nhóm tự bỏ vai trò · thông báo khi tham gia qua link/QR, rời nhóm, chuyển quyền trưởng nhóm · đổi thứ tự danh sách thành viên · đổi điều kiện quyền của Thêm thành viên, Link nhóm.
- **Giữ nguyên (ZPN:45):** logic nghiệp vụ hiện tại của quyền Quản lý nhóm, thêm thành viên, link nhóm (G008 BR05, BR15, G033 BR04) · đổi tên/avatar nhóm (G008 UC-04, BR05b) · xóa thành viên (G008 UC-06, BR08) · rời nhóm / chuyển quyền / giải tán (G008 UC-07, BR09, BR10, §10C) · Cài đặt nhóm (G026) · bình chọn (G025) · quyền gửi tin (G003 BR21) · xem lịch sử nhóm cho thành viên mới · popup Thông tin nhóm / Nhóm chung / Sidebar Nhóm chung (NRTT) · đổi tên nhóm tại đầu hội thoại (NR đổi tên nhanh) · xử lý khi TK Zalo ngắt kết nối — "ngoại trừ các thay đổi được mô tả trong tài liệu này".

## 2. Trục truy vết

### 2.1 Bảng ánh xạ mã ↔ dòng nguồn

| Mã | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| CR-01 | Vai trò + nhãn + đồng bộ | Xét quyền theo vai trò phó nhóm đã đồng bộ (theo QT1); nhãn Phó nhóm ở popup Danh sách thành viên + danh sách chọn trưởng nhóm mới; đồng bộ hai chiều, không tải lại trang | ZPN:63 |
| CR-02 | Phó nhóm quản trị | Làm như trưởng nhóm trừ giải tán / chuyển quyền / thêm-gỡ phó nhóm; quyền Gopany đi kèm giữ nguyên; trưởng/phó thêm thành viên → vào ngay không qua duyệt | ZPN:64 |
| CR-03 | Cài đặt nhóm | Toggle "Làm nổi tin nhắn trưởng và phó nhóm"; mức quyền "Chỉ trưởng và phó nhóm" (vẫn 2 mức); quyền sửa thông tin nhóm khóa ở mức đó; trưởng + phó chỉnh toàn bộ; note cuối popup đổi chữ | ZPN:65 |
| CR-04 | Nhóm chung / popup Thông tin nhóm | Tab Nhóm của tôi gồm nhóm trưởng/phó; phó xóa người được xem là thành viên thường; icon đổi tên + điều khiển Cài đặt nhóm theo QT2 | ZPN:66 |
| CR-05 | Trưởng nhóm rời nhóm | Phó nhóm xếp đầu danh sách chọn trưởng mới kèm nhãn, vẫn chọn được người khác; phó nhóm tự rời như thành viên thường | ZPN:67 |
| CR-06 | Sidebar Thành viên | Icon Xóa → icon ⋮ mở popover theo QT3; Xóa khỏi nhóm là một mục; phó nhóm xóa được thành viên thường | ZPN:68 |
| NR-01 | Thêm/Gỡ phó nhóm | Thao tác ở popover; ghi lên Zalo, Zalo xác nhận mới cập nhật Zalo Chat | ZPN:69 |
| NR-02 | Thông báo trong hội thoại | NOTI theo §10 cho thêm/gỡ phó nhóm, thêm/xóa thành viên, đổi hình thức tham gia, từ Zalo Chat và từ Zalo | ZPN:70 |
| UF-01 / UF-02 / UF-03 | Luồng Thêm phó nhóm / Gỡ vai trò / Xóa khỏi nhóm tại Sidebar Thành viên | Step 1-2 + dòng phụ (click liên tục, click ngoài/Esc) | ZPN:86-96 / :98-108 / :110-119 |
| EP-01…03 | Entry points (§5) | Thêm phó nhóm / Gỡ vai trò / Xóa khỏi nhóm | ZPN:79-81 |
| QT1-01…14 | Bảng quyền theo vai trò (§7.1), STT n = dòng 129+n | 14 thao tác × Trưởng / Phó / Thành viên thường + điều kiện quyền Gopany | ZPN:130-143 |
| QT2-01…07 | Bảng điều kiện thao tác (§7.2), STT n = dòng 150+n | 1 Thêm/Gỡ phó · 2 Xóa khỏi nhóm · 3 Đổi tên/avatar · 4 Cài đặt nhóm + duyệt · 5 Xóa người được xem · 6 Tab Nhóm của tôi · 7 Kết thúc bình chọn | ZPN:151-157 |
| QT3-01…07 | Bảng thao tác popover (§7.3), STT n = dòng 164+n | 7 tổ hợp (vai TK liên kết × vai dòng × quyền Gopany) → mục popover / không icon ⋮ | ZPN:165-171 |
| BR-01…BR-36 | Business Rules (§8), BR-n = dòng 177+n | Vai trò (01-03) · đồng bộ (04-08) · quyền phó nhóm (09-11) · xóa/thêm TV (12-13) · nhóm chung + bình chọn (14-16) · thêm/gỡ phó (17-23) · thông báo (24-29) · chuyển quyền/rời (30-34) · nhãn (35) · làm nổi tin (36) | ZPN:178-213 |
| TOAST-01…06 | Toast (§9) | 01 thêm OK · 02 gỡ OK · 03 thêm lỗi · 04 gỡ lỗi · 05 không còn trong nhóm · 06 mất quyền | ZPN:222-227 |
| NOTI-01…06 | Thông báo hội thoại (§10) | 01 bổ nhiệm · 02 không còn là phó · 03 thêm vào nhóm · 04 xóa khỏi nhóm · 05 hình thức tham gia · 06 đổi tên nhóm (theo hiện tại) | ZPN:236-241 |
| AC-01…AC-26 | Acceptance Criteria (§11), AC-n = dòng 247+n | Xem 2.2 | ZPN:248-273 |
| MIG-01…03 | Data Migration (§12) | Giữ phó nhóm đã đồng bộ · giữ cài đặt, đổi nhãn mức quyền · không tạo thông báo cho dữ liệu cũ | ZPN:280-282 |

### 2.2 Độ phủ BR / CR ← AC

| Nhóm | AC phủ | BR / mục **không có AC riêng** → viết **nhóm A**, Trace ghi BR / mục (không đẩy sang nhóm B) |
|---|---|---|
| Nhãn vai trò | AC-01 | BR-01 (một vai trò / thời điểm), BR-35 phần "nhãn cập nhật theo vai trò hiện tại" |
| Popover / icon ⋮ | AC-02, 03 | QT3-01…07 đủ 7 tổ hợp (AC chỉ phủ 4 tổ hợp), BR-02 (Admin qua TK thành viên thường không có quyền quản trị) |
| Thêm / Gỡ phó nhóm | AC-04…07 | UF-01/02 mọi nhánh, TOAST-03/04/06, BR-05 (Zalo lỗi → giữ nguyên cả hai bên), BR-08, BR-17 (chỉ thêm cho thành viên thường / chỉ gỡ cho phó nhóm), BR-18 (không giới hạn số phó nhóm; Zalo từ chối vượt giới hạn → TOAST-03 + log), BR-19, BR-20, BR-21 phần **Gỡ**, BR-22 phần **Gỡ**, BR-23 phần **Gỡ** |
| Quyền phó nhóm | AC-08…12, 19, 20, 24 | QT1-01…14 từng ô (✓/✗), BR-09, BR-10, BR-11, BR-12 (phó không xóa được phó khác / trưởng; chỉ trưởng xóa phó), BR-13, BR-14 phần xóa nhiều nhóm, BR-15 phần xem kết quả bình chọn ẩn |
| Đồng bộ hai chiều | AC-13, 14, 22 | BR-04 (danh sách phó nhóm hai bên luôn khớp), BR-06 các nhánh (chuyển quyền trưởng nhóm cho phó, phó rời / bị xóa trên Zalo), BR-07 |
| Rời nhóm / chuyển quyền | AC-15, 16, 17 | BR-30, BR-31, BR-32 (thành viên cuối rời → giải tán), BR-33 (rời im lặng), BR-34 |
| Tab Nhóm của tôi | AC-18 | BR-16 phần "danh sách cập nhật không còn nhóm → ẩn hai tab" |
| Thông báo | AC-04, 06, 13, 23, 24, 25 | BR-24 (mỗi lần 1 thông báo, thất bại không tạo, thông báo cũ giữ nguyên), BR-25, BR-26, BR-27 (nhiều thành viên 1 thông báo), BR-28, BR-29, NOTI-05 chữ Bật/Tắt, NOTI-06 |
| Làm nổi tin | AC-21 | BR-36 phần "toggle tắt → tin thường" |
| Cộng đồng | AC-26 | BR-03 phần còn lại (nhãn vẫn "Trưởng nhóm / Phó nhóm / Thành viên") |
| Migration | — | MIG-01, MIG-02, MIG-03 |
| Phủ định ngoài phạm vi | — | ZPN:49-56 (xem §1) — cần case phủ định cho từng mục |

**Độ phủ CR/NR ← AC:** CR-01 (AC-01, 13, 22) · CR-02 (AC-08, 10, 12, 24) · CR-03 (AC-09, 10, 14, 21) · CR-04 (AC-11, 18, 19) · CR-05 (AC-16, 17) · CR-06 (AC-02, 03, 08) · NR-01 (AC-04…07) · NR-02 (AC-04, 06, 13, 23, 24, 25). **8/8 có ≥ 1 AC.**

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám tài liệu) |
|---|---|---|
| `security-test` | **Có — HARD GATE** | Tài liệu **đổi quy tắc phân quyền**: mở quyền quản trị (xóa thành viên, đổi tên/avatar, chỉnh Cài đặt nhóm, duyệt người xin vào, kết thúc bình chọn, xem kết quả ẩn…) cho vai trò mới, kèm ràng buộc không leo thang (phó nhóm KHÔNG giải tán / chuyển quyền / thêm-gỡ phó / xóa phó khác / xóa trưởng; QT1-01…14). Quyền là **tích** của hai tầng (quyền Gopany × vai trò của TK Zalo liên kết; BR-02) và phải đúng cả ở tầng hiển thị lẫn tầng ép thao tác (TOAST-06, BR-08). Sai = người không đủ quyền xóa / sửa nhóm thật trên Zalo |
| `cross-service-e2e` | **Có — HARD GATE** | Thêm/Gỡ phó nhóm là **luồng ghi mới Gopany → Zalo**, Zalo xác nhận mới cập nhật (BR-05); chiều **Zalo → Gopany** nhận thay đổi vai trò / thành viên / hình thức tham gia realtime (BR-06, NR-02). Điều kiện đúng-sai của feature là hai hệ khớp nhau (BR-04) → chỉ chứng minh được bằng chuỗi E2E Gopany ↔ hub ↔ Zalo ↔ app Zalo của thành viên khác. *Ghi chú:* ở NR-DOI-TEN-NHANH cùng loại ràng buộc chỉ tính flag vì "không đổi contract"; ở đây có **contract mới hai chiều** nên tính gate. Lane vẫn high-risk dù bỏ gate này (còn `security-test` + ≥ 4 flag) |
| `regression-scope` | **Có** | Đụng luồng đã ship: xóa thành viên (G008 UC-06), đổi tên/avatar (G008 UC-04, G011), rời nhóm / chọn trưởng mới (G008 UC-07), Cài đặt nhóm (G026), bình chọn (G025), quyền gửi tin / nhãn dán / danh thiếp (G003 BR21, G023 BR04), ghim (G014), link nhóm (G033), popup Nhóm chung (NRTT), làm nổi tin (G036 §10C), xem lịch sử nhóm |
| `flaky-risk` | **Có** | Đồng bộ realtime hai chiều không tải lại trang (BR-06); race: vai trò đổi trên Zalo giữa lúc thao tác (BR-08, AC-14), thành viên rời trước khi gửi (BR-21), click liên tục (BR-22), xóa nhiều nhóm khi vai trò đổi (BR-14); thông báo "tại thời điểm thay đổi" + thứ tự; nhiều phiên cùng xem |
| `data-integrity` | **Có — flag yếu, không châm gate** | Không tiền / tồn / số dư. Nhưng §12 Data Migration (giữ phó nhóm đã đồng bộ, đổi nhãn mức quyền cho nhóm cũ, không backfill thông báo) và BR-04 (danh sách phó nhóm hai hệ luôn khớp, không lưu vai trò chỉ tồn tại ở Zalo Chat) là điều kiện toàn vẹn dữ liệu. Nếu Hồng cho là quá tay thì bỏ flag này, lane không đổi (còn 4 flag + 2 gate) |
| `multi-tenant-isolation` | Không | Tài liệu không đặt cô lập workspace làm điều kiện đúng-sai; phạm vi "hội thoại user có quyền truy cập" (ZPN:33) là phân quyền hội thoại, gom vào `security-test`. Kiểm trong regression |
| `no-ac-source` | Không | §1 |

Số flag (ngoài `no-ac-source`): **5** (`security-test`, `cross-service-e2e`, `regression-scope`, `flaky-risk`, `data-integrity`); hard gate: **2** (`security-test`, `cross-service-e2e`) → **lane high-risk** (cả ≥ 4 flag lẫn hard gate).

**Gate high-risk:** `status: high-risk-pending-confirmation` — parent DỪNG, xin Hồng xác nhận scope. Theo quy ước đã chốt 30/10 (shift-left): nếu Hồng chọn tiếp Phase 2-3, case phụ thuộc Q ghi `Chờ Q-nn`, Q chặn toàn cục → GA minh bạch, không `Chờ` hàng loạt (§9).

**Test depth:** Happy / Edge / Error phủ đủ AC-01…26 + BR-01…36 + QT1/2/3 + TOAST + NOTI + MIG, **thêm exploratory + a11y + automation regression** (automation chỉ lập danh sách ứng viên — hạ tầng chưa cấu hình) + confirm scope với Hồng.

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC-01…26 từng kịch bản con, UF-01…03 |
| `system` | Stateful: vai trò đổi → quyền + nhãn + popup đang mở đổi theo | Ma trận QT1 × QT2 × QT3; popup Cài đặt nhóm đang mở chuyển trạng thái không đóng; popup Nhóm chung đổi tab |
| `e2e` | `cross-service-e2e` + UI web ↔ BE ↔ Zalo | Thêm/gỡ ở Zalo Chat → app Zalo của thành viên khác thấy; đổi trên app Zalo → Zalo Chat không tải lại; NOTI-01…05 hai chiều |
| `regression` | `regression-scope`, lane high-risk | Danh sách ở §7; ứng viên automation (§7) |
| `exploratory` | High-risk + `flaky-risk` | Race (vai trò đổi giữa lúc thao tác, click liên tục, thành viên rời giữa chừng), nhiều phiên, nhiều TK liên kết, cộng đồng lớn |
| `a11y` | Có UI mới (icon ⋮, popover, thông báo) ở critical flow quản trị nhóm; bắt buộc ở high-risk có UI | Bàn phím mở ⋮ / Esc / focus trả về, tên truy cập icon ⋮ (Q-07), tương phản chữ in đậm + icon thông báo |
| `perf-smoke` | `flaky-risk` do async timing | Độ trễ đồng bộ Zalo → Zalo Chat; thêm nhiều thành viên một lần (một thông báo, nhiều tên) — chỉ ĐO & GHI, ngưỡng chờ Q-01 / Q-06 |

**Không recommend (thuộc Dev, white-box):** unit / integration / contract cho đồng bộ vai trò, bảng quyền ở tầng API.

### 3.2 Skills downstream nên nạp

`qa-test-design` (decision-table cho QT1/QT2/QT3, state-transition cho vai trò), `qa-test-types`, `qa-api-test` (chỉ black-box: ép thao tác trái quyền qua API, nếu có công cụ), `qa-test-data` (≥ 3 TK Zalo cùng nhóm, vai trò, cộng đồng), `qa-e2e-playwright` (a11y axe + danh sách ứng viên automation), `qa-defect`, `qa-exit-criteria`. Case viết theo `qa-test-case-writing` (brief §4). **KHÔNG** nạp `qa-testcase-mobile`.

## 4. Điểm vênh (Đ-xx) — tài liệu khác chưa cập nhật theo ZPN

| # | Điểm vênh | Dòng | Xử lý |
|---|---|---|---|
| Đ-01 | G026 khẳng định **"Gopany KHÔNG có phó nhóm"** (BR01), chỉ trưởng nhóm chỉnh (BR02), toggle "Làm nổi tin nhắn trưởng nhóm", mức "Chỉ trưởng nhóm", duyệt chỉ trưởng nhóm (BR04, BR08) | G026:19, :24, :26, :46, :78-82, :97, :128-133, :152, :160, :167-169, :175, :193 | **ZPN lật toàn bộ** (CR-03, BR-09…11). Dùng ZPN. Spec G026 chưa cập nhật |
| Đ-02 | G008: **chỉ trưởng nhóm xóa thành viên**, icon **Xóa** | G008:45, :163, :318, :388, :531 | ZPN BR-12 + CR-06: phó nhóm xóa thành viên thường, icon → ⋮ |
| Đ-03 | G008: Staff **không có quyền Quản lý nhóm** thì **ẩn** Xóa thành viên | G008:361, :445 | ZPN QT3-03/QT3-04 + QT1-04/05 ("Không xét" quyền Gopany) cho TK trưởng/phó vẫn có "Xóa khỏi nhóm" → **Q-03** |
| Đ-04 | G011: đổi tên nhóm **chỉ trưởng nhóm** | G011:68, :115, :134-136, :200, :213 | G008 BR05b (G008:291, :43) đã gồm phó nhóm; ZPN QT1-08/QT2-03 chốt: Admin/Quản lý nhóm **và** trưởng/phó. Dùng ZPN |
| Đ-05 | G036 đã có phó nhóm: chìa khóa xám, "Làm nổi tin nhắn trưởng **và phó** nhóm" (G036:213-219, :262-263, :333) — **lệch G026 BR03** (bỏ "và phó") | G036:217-219 vs G026:128, :152 | ZPN BR-36 / CR-03 nhất quán với G036. Chìa khóa / viền không được ZPN nhắc lại → **Q-11** |
| Đ-06 | G014 BR12 / OOS10: quyền ghim "do Zalo quyết định, hệ thống không tự áp thêm điều kiện", thành viên thường ghim được | G014:40, :412, :719 | ZPN QT1-11 liệt ghim tin vào nhóm quyền theo mức "Chỉ trưởng và phó nhóm" (theo G026 BR05 gate). Viết theo ZPN khi quyền đặt mức đó; mức "Tất cả" giữ G014 → **Q-16** |
| Đ-07 | NRTT còn ghi **"trưởng nhóm"** ở tab Nhóm của tôi, xóa người được xem, icon đổi tên, danh sách cập nhật tab | NRTT:137, :165, :173, :179, :280-281, :288, :414-415, :478-479 | ZPN CR-04, BR-14, BR-16, QT2-03/05/06 đổi sang **trưởng/phó**. Dùng ZPN |
| Đ-08 | G033 tham chiếu **G008 BR25** (vai trò trưởng/phó) nhưng G008 chỉ có BR đến **BR22** | G033:520 vs G008:307 | Tham chiếu treo; chỉ ghi nhận, không ảnh hưởng ZPN |
| Đ-09 | DXTG AC-31[3]: cập nhật thông tin nhóm / vai **tối đa 10 phút một lần** vs ZPN BR-06 "không cần tải lại trang" (cảm giác realtime) | DXTG:208 vs ZPN:183 | **Q-01** |
| Đ-10 | ZPN tự lệch nội bộ: BR-10 câu 1 ("Cài đặt nhóm … chỉ trưởng nhóm được thực hiện") vs câu 3 + CR-03 + QT1-09 (phó nhóm chỉnh toàn bộ) | ZPN:187 vs :65, :138 | **Q-02**, GA-02 |
| Đ-11 | ZPN 3.2 "không thông báo khi thành viên **rời nhóm**" vs BR-33 "trưởng và phó nhận được thông tin thành viên rời nhóm trong im lặng" | ZPN:54 vs :210 | **Q-09** |

### 4A. Ảnh hưởng chéo (grep `tailieu/` + `wiki/qa/test-cases/`, trừ danh sách cấm §5 brief)

| Nguồn bị ảnh hưởng | file:dòng | Tác động |
|---|---|---|
| Spec Cài đặt nhóm | `tailieu/G026 - Cài đặt nhóm (1).md:19,24,26,46,54,78-82,97,112,128-133,152,160,167-169,175,193` | Toàn bộ logic "chỉ trưởng nhóm / không có phó nhóm" bị lật (Đ-01). **Chưa cập nhật** |
| Case G026 | `wiki/qa/test-cases/G026_TESTCASES.md:36,55,120,126-129` | Case cũ khẳng định "không có phó nhóm" và nhãn "Chỉ trưởng nhóm" → sai sau ZPN (regression + case cần viết lại; **không sửa ở run này**) |
| Spec Quản lý nhóm | `tailieu/G008 - Quản lý nhóm.md:45,163,185,190,192,291,294,295,318,361,388,397-399,410,445,531` | Xóa thành viên (Đ-02, Đ-03), icon Xóa → ⋮, danh sách chọn trưởng mới (phó lên đầu, BR-31), rời im lặng đổi chữ "trưởng nhóm và phó nhóm" (BR-33), đổi tên/avatar khớp (G008:291) |
| Panel Thông tin | `tailieu/G011 - Panel Thông tin.md:68,115,134-136,200,213` | Đổi tên nhóm chỉ trưởng nhóm — vênh (Đ-04) |
| Bình chọn | `tailieu/G025 - Bình chọn (1).md:109,130,135,136,212-218,232,236`; `wiki/qa/test-cases/G025_TESTCASES.md:91-92` | Kết thúc bình chọn / xem kết quả ẩn / quyền tạo: "người tạo hoặc trưởng nhóm" → thêm phó nhóm (BR-15, QT2-07) |
| Quyền gửi tin, danh thiếp, nhãn dán | `tailieu/G003 - Chat.md:209,317,629`; `tailieu/G023 - Gửi danh thiếp & Nhãn dán.md:112,165,193`; `wiki/qa/test-cases/CR-CUM-ANH.md:692` (H-TP "Chỉ trưởng/phó nhóm được nhắn tin") | G003 BR21 đã gồm phó; G023 viết "Chỉ trưởng nhóm" → theo ZPN QT1-11 là "trưởng và phó". Dữ liệu H-TP của CR-CUM-ANH dùng lại được |
| Ghim tin | `tailieu/G014 - Ghim tin nhắn (2).md:40,412,719` | Đ-06 / Q-16 |
| Link nhóm | `tailieu/G033 - Màn Link nhóm (1).md:173,422,457,520,591`; `wiki/qa/test-cases/G033.md:56,351,363,379,408,475,489` | Q-33 / Q-07 của G033 ("phó nhóm" CHỜ) — ZPN xác nhận **phó nhóm tồn tại** và QT1-13 "Link nhóm: không xét vai trò" (ZPN:142, :56). TC-32, TC-156 cần rà lại; **không sửa** |
| Giao diện khung hội thoại | `tailieu/G036 - Giao diện khung hội thoại.md:47,213-219,262-263,327,333,382` | Đ-05; làm nổi tin theo vai trò hiện tại (BR-36). Case `wiki/qa/features/G036/04-testcases.md` (brief §3) — rà khi chạy regression |
| Hiển thị người đã xem | `DXTG:17,121,185,208`; `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md:425,586` (Q-44), case [DXTG_296]-[DXTG_298], [DXTG_302], [DXTG_303] | ZPN xác nhận vai phó nhóm tồn tại và cách vai đổi (BR-06) — ảnh hưởng điều kiện hiển thị "Đã xem" của nhóm khóa xem thành viên. Đ-09 / Q-01 |
| Thông tin TK Zalo + nhóm chung | `NRTT:137,145,165,173,179,210,226,280-281,288,373,414-415,478-479`; `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG.md:156,249-272` (tab "Nhóm của tôi" ~30 chỗ), `:671` ([TTN4_110] error guessing "người được xem là phó nhóm" — ZPN BR-14 / QT2-05 **đã có đáp án**), `:1654`, `:1698` | Tab / icon ... / checkbox / đổi tên nhóm / nhãn danh sách thành viên đổi theo ZPN. Nhiều case **ĐO & GHI** cần cập nhật; **không sửa** ở run này |
| Đổi tên nhanh | `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md:312` (Q-09 `Chờ Q-09`), `:435` (NHOM-P); `wiki/qa/intake/INTAKE-NR-DOI-TEN-NHANH.md:90,270` | Q-09 của NR đó (ai đổi tên nhóm) **được ZPN QT1-08 / QT2-03 trả lời**: Admin/Quản lý nhóm **và** trưởng/phó. NOTI-06 phụ thuộc NR-02 của NR đó (Q-15) |
| Xem lịch sử nhóm | `tailieu/[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (1).md`; `wiki/qa/test-cases/CR-LICH-SU-NHOM.md` (73 chỗ toggle "xem lịch sử") | Phó nhóm chỉnh được toggle "Thành viên mới xem được tin gửi gần đây" (AC-09[1], AC-12). Regression |
| Tin hệ thống / chưa đọc | `tailieu/G029 - Đếm tin nhắn chưa đọc.md:91` (BR02: tin hệ thống "X đã thêm Y vào nhóm", đổi tên, thành viên rời → **không** tính chưa đọc) | Căn cứ GA-04 cho NOTI-01…05 |
| Z06 cùng đợt | `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung tìm kiếm nhóm chung theo tên thành viên.md:39` ("Admin khác trưởng nhóm Zalo") | Cùng popup Nhóm chung; phạm vi tìm kiếm tab Nhóm của tôi nên rà khi intake Z06 |

Đã grep `tailieu/` tìm "phó nhóm": chỉ G003, G008, G026, G033, G036, DXTG và chính ZPN có nhắc; `[NR] Đổi tên nhanh`, `[CR] lịch sử nhóm`, `[CR] Chuyển chức vụ…` không nhắc. `wiki/qa/test-cases/` có "phó nhóm" ở 6 file (CR-CUM-ANH, G026_TESTCASES, G033, NR-DA-XEM-TIN-GUI, NR-DOI-TEN-NHANH, NR-THONG-TIN-TK-NHOM-CHUNG).

## 5. Môi trường và dữ liệu test cần có

- Web Gopany (CRM Zalo Chat) trên Chrome desktop; **≥ 3 tài khoản Zalo thật liên kết** vào workspace test: một là trưởng nhóm, một là phó nhóm, một là thành viên thường của **cùng nhóm** (mỗi vai = một hội thoại, GA-10); thêm 2 thành viên Zalo không liên kết để làm D, E, F, G, H.
- **Ứng dụng Zalo (di động/PC) của trưởng nhóm** để thao tác phía Zalo (thêm/gỡ phó nhóm, thêm/xóa thành viên, bật duyệt link, chuyển quyền) và để **kiểm chứng "trên ứng dụng Zalo thấy phó nhóm"** (AC-04, AC-06).
- Nhóm test: N1 (đủ 4 vai B trưởng, C/E phó, D/G thường), nhóm bật duyệt qua link, nhóm có bình chọn đang mở (do H tạo), nhóm đặt từng quyền ở mức "Chỉ trưởng và phó nhóm", nhóm cuối cùng chỉ còn 1 thành viên (BR-32), nhóm ≥ 3 chung với một người (AC-18/19), **cộng đồng Zalo** (AC-26, BR-03).
- Người dùng Gopany: Admin, nhân sự có quyền Quản lý nhóm, nhân sự **không** có quyền Quản lý nhóm, nhân sự mất quyền truy cập hội thoại (QT1, QT2).
- Tên: thành viên có tên gợi nhớ (D2, B2) và chỉ có tên Zalo (C1) — BR-26, BR-28.

## 6. Black-box được vs cần Dev hỗ trợ

| Black-box được | Cần Dev / công cụ (→ Q-14) |
|---|---|
| Mọi hiển thị theo vai trò (nhãn, popover, icon, tab, disable / enable), thao tác Thêm/Gỡ/Xóa với Zalo phản hồi bình thường, thông báo và toast hiển thị, Esc / click ngoài, click liên tục (nếu bấm đủ nhanh), thao tác từ app Zalo | Giả lập **Zalo trả lỗi** (TOAST-03/04), **vượt giới hạn phó nhóm** (BR-18) + đọc **log mã lỗi nguyên văn**, **Zalo từ chối do vai trò vừa đổi** (TOAST-06, AC-14), thành viên **rời đúng lúc** trước khi gửi (BR-21, AC-05[2]), **ngắt kết nối TK** đúng lúc (AC-05[3], BR-23), xóa nhiều nhóm khi vai trò đổi đúng thời điểm gửi (BR-14), đo độ trễ đồng bộ (Q-01), ép thao tác trái quyền qua API (security-test) |

## 7. Regression cần canh (ứng viên automation — chưa có hạ tầng)

1. Xóa thành viên (G008 UC-06) sau khi icon Xóa → ⋮: trưởng nhóm vẫn xóa được thành viên / phó nhóm, popup xác nhận đúng.
2. Đổi tên / avatar nhóm (G008 UC-04, NR đổi tên nhanh): trưởng nhóm không hồi quy; thành viên thường vẫn không thấy icon.
3. Rời nhóm: trưởng nhóm bắt buộc chọn trưởng mới; thành viên thường rời bình thường; rời im lặng.
4. Cài đặt nhóm (G026): toggle, 5 quyền, quyền sửa thông tin khóa; thành viên thường vẫn chỉ xem.
5. Duyệt / từ chối người xin vào nhóm (G026 UC-06); thêm thành viên không duyệt; link nhóm (G033).
6. Bình chọn (G025): người tạo vẫn kết thúc được; thành viên thường không.
7. Popup / Sidebar Nhóm chung: tab Nhóm của tôi cho trưởng nhóm không hồi quy; chọn nhiều nhóm; xóa người được xem.
8. Làm nổi tin nhắn (G036 §10C) và gửi tin khi quyền "Chỉ trưởng và phó nhóm" (G003 BR21).
9. Tin hệ thống không tính chưa đọc (G029 BR02), thông báo đổi tên nhóm (NR đổi tên nhanh).
10. Xử lý TK ngắt kết nối + popup Cảnh báo ngắt kết nối.

## 8. Câu hỏi làm rõ cho BA (Q-xx)

Quy ước: **[CHẶN toàn cục]** → GA; **[MỘT PHẦN]** → chỉ nhóm case nêu ghi `Chờ Q-nn` (Note "KHÔNG tính phủ"); **[KHÔNG CHẶN]** → case viết theo giả định / chỉ đo được. **Hiện không có Q chặn toàn cục.**

| Q | Loại | Câu hỏi | Ảnh hưởng |
|---|---|---|---|
| Q-01 | **MỘT PHẦN — BA + Dev** | BR-06 yêu cầu cập nhật vai trò từ Zalo "không cần tải lại trang" nhưng không nêu cơ chế / **ngưỡng thời gian**; DXTG AC-31[3] ghi cập nhật thông tin nhóm **tối đa 10 phút một lần** (DXTG:208). Cơ chế của vai phó nhóm là sự kiện realtime hay đồng bộ định kỳ? Ngưỡng chấp nhận để Pass là bao nhiêu? (NR-DA-XEM-TIN-GUI Q-44 cũng hỏi phần này) | Chờ: AC-13, AC-14 (tiền điều kiện), AC-22 phần thời gian, AC-23[1], AC-25. Còn lại dùng GA-01 |
| Q-02 | KHÔNG CHẶN — BA | BR-10 câu 1 "Cài đặt nhóm … chỉ trưởng nhóm được thực hiện" mâu thuẫn câu 3 ("phó nhóm đổi được toàn bộ điều khiển"), CR-03, QT1-09. Phải hiểu là *cài đặt/thao tác bổ sung sau* mới mặc định chỉ trưởng nhóm? | GA-02: đọc theo QT1-09; không viết case cho "cài đặt bổ sung sau" |
| Q-03 | **MỘT PHẦN — BA** | G008 BR06 (G008:361, :445): nhân sự không có quyền Quản lý nhóm **không thấy** Xóa thành viên. ZPN QT3-03 (trưởng nhóm) và QT3-04 (phó nhóm) cho Xóa khỏi nhóm, QT1-04/05 điều kiện Gopany "Không xét". Xác nhận: **mọi nhân sự** (kể cả không Admin, không Quản lý nhóm) thao tác qua TK trưởng/phó đều xóa được thành viên? (Có chạm tầng phân quyền Gopany nên ảnh hưởng security-test) | Chờ: case "user không phải Admin / không quyền Quản lý nhóm" của QT3-03/04, QT1-04/05 (nhóm A theo chữ ZPN, đánh dấu GA-03) |
| Q-04 | KHÔNG CHẶN — BA | Thông báo NOTI-01…05 có tính tin chưa đọc / hiện ở preview danh sách hội thoại / đẩy thông báo không? Mốc giờ, tách cụm theo G036? ZPN chỉ nói căn giữa, icon, không tương tác | GA-04; chỉ nhóm B / ĐO & GHI |
| Q-05 | KHÔNG CHẶN — BA + Dev | {Tên người thực hiện} NOTI-03/04 (BR-28): khi thay đổi từ Zalo mà Zalo không trả người thực hiện, người thực hiện đã rời nhóm, hoặc là một TK liên kết khác cùng nhóm → hiển thị gì? | Chờ (ca ngoài AC-25) |
| Q-06 | KHÔNG CHẶN — BA | NOTI-03 (BR-27) nhiều thành viên một lần: giới hạn số tên, rút gọn khi rất nhiều (vd 50, 200), tên dài, tên trùng? | Chờ phần cực đoan; ca 2 người theo AC-25[1] viết bình thường |
| Q-07 | KHÔNG CHẶN — BA / Design | Không có Figma / ảnh: vị trí, kích thước, tooltip icon ⋮; icon theo loại thông báo (NOTI-01…05); popover mở hướng nào; điều khiển bằng bàn phím (Tab / Enter / Esc, trả focus) và tên truy cập | a11y chỉ ĐO & GHI; Expected UI theo chữ ZPN |
| Q-08 | KHÔNG CHẶN — BA | Câu chữ đầy đủ note cuối popup Cài đặt nhóm (ZPN chỉ nêu đổi "trưởng nhóm" → "trưởng và phó nhóm", ZPN:65, :154); toast khi ép thao tác trái quyền ở G026 E01 ("Chỉ trưởng nhóm mới thay đổi được cài đặt này", G026:112) có đổi thành "trưởng và phó nhóm"? Hay dùng TOAST-06? | Chờ case ép thao tác; ca hiển thị note: Expected chỉ khẳng định phần chữ "trưởng và phó nhóm" |
| Q-09 | **MỘT PHẦN — BA** | BR-33: rời nhóm trong im lặng, trưởng và phó nhận "thông tin thành viên rời nhóm" — nhận ở đâu, dạng gì (ZPN 3.2 lại nói không thêm thông báo khi rời nhóm; G008:185, :192 nói thông báo hệ thống)? Chỉ đổi chữ checkbox hay có hành vi mới cho phó nhóm? | Chờ: case BR-33 phần "phó nhóm nhận thông tin" (ca đổi chữ checkbox viết bình thường) |
| Q-10 | KHÔNG CHẶN — BA | Danh sách chọn trưởng mới (BR-31 / AC-16): thứ tự giữa nhiều phó nhóm và giữa thành viên thường ("theo hiện tại"?); khi gõ ô tìm kiếm (G008:190) phó nhóm có còn lên đầu? | GA-05 |
| Q-11 | **MỘT PHẦN — BA** | BR-36 "làm nổi bật theo cách hiện tại": chìa khóa **xám** của phó nhóm + viền xanh theo G036 §10C (G036:217-219) hay chỉ viền? G026 BR03 vẫn "bỏ và phó" (Đ-05) | Chờ: chi tiết **chìa khóa xám**; phần "tin phó nhóm nổi bật / tin thường" theo AC-21 viết bình thường (GA-06) |
| Q-12 | KHÔNG CHẶN — BA + Dev | BR-08 / TOAST-06 chỉ nêu **Zalo từ chối do vai trò đổi**. Còn Zalo từ chối vì lý do khác (G008:291 BR05b: nhóm > 100 thành viên, trưởng nhóm khóa quyền sửa) khi **phó nhóm** đổi tên/avatar, xóa thành viên, duyệt… → toast gì? | Chờ (ca lỗi khác vai trò) |
| Q-13 | KHÔNG CHẶN — BA + Dev | Cộng đồng Zalo (BR-03, AC-26): "phó cộng đồng" có thực sự tồn tại trên Zalo; thành viên rất đông → NOTI-03/04 có sinh hàng loạt? Cách dựng cộng đồng test? | Chờ phần quy mô; AC-26 viết bình thường |
| Q-14 | KHÔNG CHẶN — Dev | Công cụ giả lập (§6): Zalo trả lỗi, vượt giới hạn phó nhóm + đọc log, vai trò đổi giữa chừng, thành viên rời giữa chừng, ngắt kết nối giữa chừng, đo độ trễ đồng bộ | Case khó dựng: `Blocked (Chờ Q-14)` khi chạy |
| Q-15 | KHÔNG CHẶN — BA | NOTI-06 "Theo thông báo đổi tên nhóm hiện tại" nhưng **không có BR / AC**: là hành vi của NR đổi tên nhanh (NR-02) hay đã tồn tại? Phó nhóm đổi tên có sinh NOTI-06? | GA-11: 1 case tích hợp, Trace NOTI-06 |
| Q-16 | KHÔNG CHẶN — BA | QT1-11 liệt kê **ghim tin nhắn / gửi danh thiếp, nhãn dán** theo quyền "Chỉ trưởng và phó nhóm", nhưng G014 BR12 / OOS10 nói quyền ghim do Zalo quyết định, hệ thống không áp điều kiện thêm; G023 BR04 viết "Chỉ trưởng nhóm" | GA-07 |
| Q-17 | KHÔNG CHẶN — BA + Dev | BR-24: mỗi thay đổi đúng **một** thông báo. Khi Zalo Chat ghi lên Zalo xong, Zalo có đẩy lại sự kiện cùng thay đổi (echo) và nhiều phiên Gopany cùng xem nhóm → có sinh thêm thông báo / tên "bạn"? | GA-08 |
| Q-18 | KHÔNG CHẶN — BA | BR-08 / TOAST-06 áp cho **mọi** thao tác quản trị trong QT1 (xóa thành viên, đổi tên/avatar, duyệt, chỉnh cài đặt, kết thúc bình chọn…) hay chỉ vài thao tác (AC-14 chỉ nêu toggle)? | GA-09 |

**Tổng: 18 Q — 0 chặn toàn cục, 4 chặn một phần (Q-01, Q-03, Q-09, Q-11), 14 không chặn.**

## 9. Giả định minh bạch (GA-nn) — **chờ Hồng duyệt**

| GA | Giả định | Dùng cho |
|---|---|---|
| GA-01 | Thay đổi vai trò / thành viên / hình thức tham gia từ app Zalo đến Zalo Chat **trong thời gian chờ hợp lý, không cần tải lại trang** (BR-06). Ngưỡng cụ thể chưa có → case ghi **ĐO & GHI thời gian thực** và Expected khẳng định hiệu ứng (nhãn, popup không đóng, thông báo), không khẳng định số giây | Q-01; AC-13, 22, 25 |
| GA-02 | BR-10 đọc theo QT1-09 / CR-03: **phó nhóm chỉnh toàn bộ điều khiển Cài đặt nhóm**; không test "cài đặt / thao tác bổ sung sau" | Q-02 |
| GA-03 | Bảng QT1, QT2, QT3 áp đúng chữ: ô "Không xét" nghĩa là **không cần** quyền Quản lý nhóm / Admin; mọi nhân sự có quyền truy cập hội thoại, thao tác qua TK trưởng/phó, đều thấy ⋮ + Xóa khỏi nhóm | Q-03 |
| GA-04 | NOTI-01…05 đối xử như tin hệ thống hiện tại: **không tính chưa đọc** (G029 BR02, G029:91), không tương tác; hiển thị ở preview / push / mốc giờ chỉ ghi nhận (nhóm B) | Q-04 |
| GA-05 | Danh sách chọn trưởng mới: phó nhóm trước, trong mỗi nhóm giữ thứ tự hiện tại; khi lọc bằng ô tìm kiếm vẫn phó nhóm trước | Q-10 |
| GA-06 | Tin của phó nhóm làm nổi bật **giống** tin trưởng nhóm theo cách hiện tại (G036 §10C); chìa khóa xám là phần chờ Q-11 | Q-11 |
| GA-07 | QT1-11: khi quyền tương ứng (gửi tin, ghim, bình chọn, ghi chú/nhắc hẹn, danh thiếp / nhãn dán) đặt "Chỉ trưởng và phó nhóm" thì phó nhóm làm được, thành viên thường không; mức "Tất cả mọi người" giữ nguyên G014 / G023 | Q-16 |
| GA-08 | Mỗi thay đổi sinh **đúng một** thông báo trong hội thoại, hiển thị cho mọi phiên cùng xem; không echo trùng | Q-17 |
| GA-09 | TOAST-06 + BR-08 áp cho **mọi** thao tác quản trị trong QT1 khi vai trò đã đổi; chỉ phủ đại diện 3-4 thao tác (toggle, xóa thành viên, đổi tên, duyệt), còn lại ghi Note | Q-18 |
| GA-10 | Mỗi hội thoại nhóm có **đúng một** TK Zalo liên kết quyết định vai trò (BR-01); TK nguồn thứ hai cùng nhóm là hội thoại riêng, test độc lập | Dữ liệu §5 |
| GA-11 | NOTI-06 tích hợp: 1 case phó nhóm đổi tên nhóm → thông báo theo NR đổi tên nhanh; không thêm case chi tiết | Q-15 |

## 10. Rủi ro

1. **Leo thang đặc quyền** (security): ✗ trong QT1 bị lọt — phó nhóm giải tán / chuyển quyền / thêm-gỡ phó / xóa phó khác / xóa trưởng; Admin qua TK thành viên thường vẫn quản trị (BR-02); user thiếu quyền Gopany vẫn thấy Thêm phó nhóm (AC-03).
2. **Hai hệ lệch nhau**: ghi Zalo thất bại mà Zalo Chat đã đổi (BR-05); Zalo đổi mà Zalo Chat không cập nhật (BR-04/06); vai trò đổi giữa lúc popup đang mở (AC-13/14).
3. **Thông báo**: trùng (echo), thiếu, sai tên (gợi nhớ vs Zalo), sai thông báo khi phó bị xóa (BR-25: chỉ NOTI-04, không NOTI-02), có thông báo cho dữ liệu cũ hoặc khi kết nối lại (BR-07, MIG-03).
4. **Hồi quy rộng**: tab Nhóm của tôi, icon Xóa → ⋮, Cài đặt nhóm, bình chọn, rời nhóm.
5. **Spec lệch nhau** (§4): kỳ vọng ở G026 / G008 / NRTT cũ sẽ lệch ZPN; nếu QA viết theo spec cũ sẽ ra Fail oan.

## 11. Viết được ngay (không chờ BA)

~85% case: hiển thị nhãn (AC-01), popover 7 tổ hợp (AC-02, 03, QT3), Thêm/Gỡ thành công + lỗi + không còn trong nhóm + click liên tục (AC-04…07, UF-01/02), phó nhóm xóa thành viên (AC-08), quyền gửi tin / đổi tên / duyệt (AC-10…12), Cài đặt nhóm theo vai trò (AC-09), chuyển quyền / rời nhóm (AC-15…17), tab Nhóm của tôi + xóa người được xem (AC-18, 19), kết thúc bình chọn (AC-20), làm nổi tin (AC-21), kết nối lại (AC-22), phó rời / bị xóa (AC-23), thêm TV không qua duyệt (AC-24), thông báo từ Zalo (AC-25 trừ phần Q-01), cộng đồng (AC-26), ma trận QT1, TOAST, NOTI, MIG, phủ định ngoài phạm vi.

## 12. Ước lượng số case và chia part

Ước **~360 case** (khoảng 320-400): AC-01…26 (~59 kịch bản con) → ~120; QT1 14 thao tác × vai (phó / thường / trưởng, đối chiếu quyền Gopany) → ~65; QT2 + QT3 → ~35; BR không AC (§2.2) → ~60; TOAST-01…06 + NOTI-01…06 (thêm 2 nguồn Zalo Chat / Zalo) → ~30; MIG, phủ định ngoài phạm vi, tích hợp NOTI-06 → ~15; nhóm B (race, a11y, exploratory) → ~35. Tỉ lệ nhóm A ≈ 85-90%.

**Cần chia part** (trần ~55 case / part) → **7 part**:

| Part | Phạm vi | Ước |
|---|---|---|
| P1 | Nhãn vai trò, popover ⋮ (QT3-01…07), UF-03, Xóa khỏi nhóm (BR-12, QT2-02, AC-01…03, 08) | ~55 |
| P2 | Thêm / Gỡ phó nhóm (UF-01/02, AC-04…07, BR-05, BR-17…23, TOAST-01…06) | ~55 |
| P3 | Quyền phó nhóm: QT1-01…14, đổi tên/avatar, duyệt, thêm TV không qua duyệt, link nhóm (CR-02, BR-09, 10, 13, AC-11, 12, 24, QT2-01/03) | ~55 |
| P4 | Cài đặt nhóm + làm nổi tin + mức quyền (CR-03, BR-11, 36, AC-09, 10, 14, 21, QT2-04, MIG-02) | ~50 |
| P5 | Đồng bộ hai chiều, kết nối lại, chuyển quyền, rời nhóm (BR-04, 06, 07, 08, 30…34, AC-13, 15…17, 22, 23, MIG-01) | ~55 |
| P6 | Nhóm chung + tab Nhóm của tôi + bình chọn + cộng đồng (CR-04, BR-03, 14…16, AC-18…20, 26, QT2-05…07) | ~45 |
| P7 | Thông báo trong hội thoại (NR-02, BR-24…29, NOTI-01…06, AC-25, MIG-03), phủ định ngoài phạm vi, a11y / exploratory tổng hợp | ~50 |

## 13. Kết quả intake (output block)

```yaml
status: high-risk-pending-confirmation
featureId: "CRNR-PHO-NHOM"
lane: high-risk
flags: [security-test, cross-service-e2e, regression-scope, flaky-risk, data-integrity]
hardGatesTriggered: [security-test, cross-service-e2e]
testDepth: "Happy/Edge/Error đủ AC + exploratory + a11y + automation regression (chỉ ứng viên) + confirm scope với Hồng"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-api-test, qa-test-data, qa-e2e-playwright, qa-defect, qa-exit-criteria]
reason: "CR đổi quy tắc phân quyền quản trị nhóm (phó nhóm), thêm luồng ghi Gopany->Zalo và nhận sự kiện Zalo->Gopany hai chiều; 5 flag, 2 hard gate (security-test, cross-service-e2e)."
nextAction:
  - "parent DỪNG, hỏi Hồng xác nhận scope (high-risk). Nếu 'tiếp Phase 2-3' (shift-left): Q-01/03/09/11 chặn một phần -> case ghi Chờ Q-nn; GA-01..GA-11 chờ Hồng duyệt."
  - "Ước ~360 case, chia 7 part (<=55/part), mã PHNH."
```

## Lịch sử cập nhật

- 2026-12-17: tạo intake Phase 1 (qa-intake-classifier).

## Q bổ sung từ Phase 3 (18/12)

Nối khi gộp 7 part test case (`wiki/qa/test-cases/CRNR-PHO-NHOM.md`, 229 case). Q-19…Q-21 do planner thêm ở TP §8 (chép lại để intake đủ số). Q-22…Q-37 = Q tạm `Q-P<n>-nn` của writer, đổi số khi gộp (đối chiếu ở `wiki/qa/test-cases/_parts-CRNR-PHO-NHOM/ID-MAP.md` §3). **Lưu ý:** Q-33 / Q-34 nhắc ở §4A của intake này là Q của G033 / NR-DA-XEM-TIN-GUI, khác Q-33 / Q-34 dưới đây.

| Q | Mã tạm | Mức | Câu hỏi | Dòng nguồn | Case liên quan (ID mới) / xử lý tạm |
| --- | --- | --- | --- | --- | --- |
| Q-19 | — (TP §8) | Không chặn | Thứ tự các tên trong NOTI-03 / NOTI-04 khi nhiều thành viên một lần (GA-12 đề xuất — chưa duyệt) | `ZPN:204`, `ZPN:272` (AC-25) | [PHNH_169], [PHNH_175], [PHNH_224] B — Mở — BA; không chặn: case A không chấm thứ tự, đo ở nhóm B |
| Q-20 | — (TP §8) | **Chặn** ([PHNH_181] `Chờ Q-20`) | Duyệt người xin vào nhóm có sinh NOTI-03 "được {người thực hiện} thêm vào nhóm" không (`ZPN:54` vs `ZPN:238`; GA-13 đề xuất — chưa duyệt) | `ZPN:54`, `ZPN:238` | [PHNH_077], [PHNH_181] (Chờ) — Mở — BA; Chờ 1 case nhóm A |
| Q-21 | — (TP §8) | Không chặn | Dòng nhóm user không có quyền truy cập hội thoại (U-MT với NC-4) trong Nhóm chung: ẩn hay hiện nhạt? | `NRTT:459`, `NRTT:477` | [PHNH_150], [PHNH_216] B — Mở — không chặn; `NRTT:477`, `NRTT:459` có vẻ đã trả lời "ẩn" → đề xuất BA xác nhận rồi đóng, chuyển [PHNH_216] sang nhóm A |
| Q-22 | Q-P1-01 | Không chặn | Khi một yêu cầu ép thao tác trái quyền bị từ chối (xóa phó / trưởng, giải tán, chuyển quyền, thêm / gỡ phó, đổi tên, duyệt, thêm thành viên, Link nhóm, xóa người được xem, kết thúc bình chọn, thêm phó cộng đồng — không phải do vai trò vừa đổi), hệ thống phản hồi gì cho user (toast, mã lỗi)? ZPN chỉ có TOAST-06 cho trường hợp vai trò vừa đổi (`ZPN:227`, BR-08) | `ZPN:227` | [PHNH_021], [PHNH_022], [PHNH_048], [PHNH_049], [PHNH_050], [PHNH_056], [PHNH_057], [PHNH_058], [PHNH_064], [PHNH_065], [PHNH_081], [PHNH_086], [PHNH_087], [PHNH_147], [PHNH_148], [PHNH_154], [PHNH_159]; thêm: [PHNH_048], [PHNH_049], [PHNH_050] (phản hồi) — Mở — không chặn (kết quả dữ liệu đã khẳng định; phản hồi ghi Actual); gửi BA + Dev cùng Q-08, Q-18 |
| Q-23 | Q-P1-02 | Không chặn | Xóa khỏi nhóm khi người bị xóa đã tự rời nhóm, hoặc vừa được bổ nhiệm phó nhóm (TK liên kết là phó) trong lúc popup xác nhận đang mở: kết quả và toast? TOAST-05 / BR-21 chỉ áp cho Thêm / Gỡ phó (`ZPN:198`, `ZPN:226`) | `ZPN:198`, `ZPN:226` | [PHNH_190] B — Mở — không chặn (nhóm B ĐO & GHI); gửi BA cùng Q-12, Q-18 |
| Q-24 | Q-P2-01 | **Chặn** ([PHNH_192] `Chờ Q-24`) | Esc / click ra ngoài khi Thêm / Gỡ phó nhóm đã gửi và đang chờ Zalo xác nhận: có huỷ yêu cầu không, toast / thông báo khi Zalo xác nhận sau đó? (`ZPN:69`, UF-01/02 dòng phụ 4) | `ZPN:69` | [PHNH_192] (Chờ) B — Mở — BA; Chờ 1 case nhóm B |
| Q-25 | Q-P2-02 | **Chặn** ([PHNH_193] `Chờ Q-25`) | Thêm / Gỡ phó cho người vừa bị phiên khác / app Zalo đổi vai (hai phiên cùng bấm Thêm phó cho một người): phiên chậm hơn nhận toast gì — không thuộc TOAST-03 / 05 / 06? | `ZPN:224`–`ZPN:227` (TOAST-03…06) | [PHNH_193] (Chờ) B — Mở — BA; Chờ 1 case nhóm B |
| Q-26 | Q-P3-01 | Không chặn | QT1-11 "tạo ghi chú / nhắc hẹn": trong Zalo Chat "tạo ghi chú" là thao tác nào (G011a "Ghi chú" là hồ sơ khách hàng nội bộ)? Nhắc hẹn loại "Cá nhân" (`G019:22`) có bị chặn với thành viên thường khi quyền ở "Chỉ trưởng và phó nhóm" không, hay chỉ loại "Mọi người"? | `G019:22` | [PHNH_074], [PHNH_075] — Mở — BA; không chặn: case A chỉ viết vế nhắc hẹn "Mọi người" (QT1-11 phủ một phần) |
| Q-27 | Q-P3-02 | Không chặn | Trưởng / phó thêm bằng "Thêm thành viên" một người đang ở danh sách chờ duyệt (yêu cầu qua link): vào ngay và rời danh sách chờ? Có NOTI-03 "được bạn thêm vào nhóm"? Kết quả tìm kiếm hiển thị người đó thế nào? | `ZPN:190`, `ZPN:271` | [PHNH_200] B — Mở — BA; không chặn (nhóm B ĐO & GHI; lý do AC-24 dùng F4) |
| Q-28 | Q-P4-01 | Không chặn | Trưởng nhóm nới quyền đổi tên & ảnh nhóm cho mọi thành viên ngay trên app Zalo: Zalo Chat hiển thị "Quyền sửa thông tin nhóm" ở mức nào, có ép lại "Chỉ trưởng và phó nhóm" lên Zalo, thành viên thường có icon đổi tên? (BR-11 "luôn", `ZPN:188`) | `ZPN:188` | [PHNH_205] B — Mở — không chặn (nhóm B ĐO & GHI); gửi BA + Dev cùng Q-08 |
| Q-29 | Q-P4-02 | Không chặn | Note cuối popup Cài đặt nhóm có hiển thị khi TK liên kết là trưởng / phó (điều khiển enable) không? QT2-04 (`ZPN:154`) chỉ nêu note ở cột "không thỏa mãn điều kiện" | `ZPN:154` | [PHNH_204] B — Mở — không chặn (nhóm B ĐO & GHI); gửi BA cùng Q-08 |
| Q-30 | Q-P4-03 | Không chặn | Vai trò đổi (thêm / gỡ phó) trong lúc hội thoại nhóm đang mở: tin đã gửi đổi kiểu làm nổi ngay tại chỗ hay chỉ khi mở lại hội thoại? (BR-36 "vai trò hiện tại" vs AC-21 "A mở hội thoại") | `ZPN:213`, `ZPN:268` | [PHNH_206] B — Mở — không chặn (nhóm B ĐO & GHI); gửi BA cùng Q-11 |
| Q-31 | Q-P5-01 | **Chặn** ([PHNH_214] `Chờ Q-31`) | TK liên kết đang là phó nhóm bị xóa khỏi nhóm trên Zalo trong lúc user đang mở popup Cài đặt nhóm / Sidebar của hội thoại TK đó: popup đóng, chuyển chỉ xem hay giữ nguyên? Hội thoại của TK bị xóa còn thao tác gì? (BR-06 `ZPN:183` chỉ nói "trạng thái tương ứng với vai trò mới") | `ZPN:183` | [PHNH_115], [PHNH_214] (Chờ) B — Mở — BA; Chờ 1 case nhóm B |
| Q-32 | Q-P5-02 | Không chặn | AC-22 (`ZPN:269`): Given TK liên kết là thành viên thường, Then "Popover thao tác thành viên hiển thị theo vai trò mới" — nhưng QT3-06 (`ZPN:170`) TK thường không có icon ⋮. BA muốn kiểm "không icon ⋮" hay AC định dùng TK trưởng nhóm? | `ZPN:170`, `ZPN:269` | [PHNH_118] — Mở — không chặn: [PHNH_118] viết theo QT3-06; vế popover theo vai mới có ở [PHNH_119] |
| Q-33 | Q-P6-01 | Không chặn | Popup / Sidebar Nhóm chung đang mở mà vai trò của TK liên kết hoặc của người được xem đổi trên app Zalo: tab "Nhóm của tôi", icon "…", checkbox chọn nhiều có cập nhật ngay? BR-06 (`ZPN:183`, QT2 áp cho Nhóm chung `ZPN:147`) đòi cập nhật không tải lại, còn `NRTT:484` (BR-34, phần giữ nguyên) nói danh sách đang hiển thị giữ tới khi mở lại — mâu thuẫn tài liệu, không phải ngưỡng thời gian của Q-01 | `NRTT:484`, `ZPN:147`, `ZPN:183` | [PHNH_215] B, [PHNH_219] B — Mở — không chặn (nhóm B ĐO & GHI); gửi BA cùng Q-01 |
| Q-34 | Q-P6-02 | Không chặn | Xóa người được xem tại popup Nhóm chung khi TK liên kết vừa mất vai phó / trưởng: dùng TOAST-06 của ZPN "Bạn không còn quyền thực hiện thao tác này." (BR-08, GA-09) hay TOAST-06 của NRTT "Chưa xóa được {Tên hiển thị} khỏi nhóm." (`NRTT:171`, `NRTT:518`)? Nhánh phó có giống nhánh "không còn là trưởng nhóm" của NRTT (không gửi yêu cầu, mất icon "…")? | `NRTT:171`, `NRTT:518` | [PHNH_220] B — Mở — không chặn (nhóm B ĐO & GHI); gửi BA cùng Q-18 |
| Q-35 | Q-P7-01 | Không chặn | Thông báo đã hiển thị (NOTI-01…04) có cập nhật tên khi tên gợi nhớ của thành viên / người thực hiện đổi hoặc bị xóa sau đó, hay giữ tên tại thời điểm tạo? (BR-24 "thông báo trước đó giữ nguyên", BR-26) | `ZPN:201`, `ZPN:203` | [PHNH_227] B — Mở — không chặn (nhóm B ĐO & GHI); gửi BA cùng Q-05, Q-06 |
| Q-36 | Q-P7-02 | Không chặn | Thay đổi thành viên / hình thức tham gia (NOTI-03 / 04 / 05) phát sinh trên Zalo trong lúc TK liên kết ngắt kết nối: khi kết nối lại có tạo thông báo không, đặt theo giờ thay đổi hay giờ nối lại? BR-07 (`ZPN:184`) chỉ quy định cho thay đổi vai trò (không trùng Q-31 / Q-32) | `ZPN:184` | [PHNH_228] B — Mở — không chặn (nhóm B ĐO & GHI); gửi BA + Dev |
| Q-37 | Q-P7-03 | Không chặn | Xóa nhiều thành viên trong một lần (trên app Zalo, nếu app hỗ trợ): một NOTI-04 gộp tên hay mỗi người một thông báo? BR-27 (`ZPN:204`) chỉ quy định "một thông báo" cho thêm nhiều thành viên | `ZPN:204` | [PHNH_229] B — Mở — không chặn (nhóm B ĐO & GHI); gửi BA cùng Q-06, Q-19 |

Tổng case `Chờ` của file gộp = 16 (A 9 / B 7); trong đó Q mới chặn 3 case nhóm B: [PHNH_192] Q-24, [PHNH_193] Q-25, [PHNH_214] Q-31. Q-20 chặn 1 case nhóm A ([PHNH_181]).
