---
id: TP-CR-DAN-ANH-SOAN-TIN
feature: CR-DAN-ANH-SOAN-TIN   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-18
status: Ready (shift-left; Phase 3 xong + gộp 201 case + review loop 0 pass 94 — đồng bộ TP 18/12; điểm CẦN Hồng quyết ở §5.3 / §9)          # Draft | Ready | Executing | Signed-off
updatedAt: 2026-12-18
lane: high-risk   # theo intake (4 flag + 1 hard gate cross-service-e2e), giữ nguyên
caseCode: DAAN
sourcePrefix: ZDA:
---

# TP-CR-DAN-ANH-SOAN-TIN: Test Plan — Dán ảnh trực tiếp tại khu vực soạn tin (Zalo Chat)

> Test plan cho feature Z03 (CR Zalo Chat, Approved, ID N/A). Nguồn AC/BR = `wiki/qa/intake/INTAKE-CR-DAN-ANH-SOAN-TIN.md` §2 (tài liệu **tự đánh mã**: CR-01/02, BR-01…BR-22, AC-01…AC-46 — không gán mã mới) + tài liệu gốc `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Điều chỉnh hành vi dán ảnh trực tiếp tại khu vực soạn tin.md` (Outline NAYfIdgEh8, updatedAt 2026-10-26, 273 dòng, Change Log mới nhất v1.0.2 20/10/2026; trích `ZDA:<dòng>`). **Không có ảnh** `anh/Z03-*.png`; link Figma node 35-2 chưa mở được (GA-08).
> Brief chung: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (quy ước §4, danh sách cấm §5, quyết định Hồng §7, bài học §8 + "Quyết định sau đợt 2").
> **Đối chiếu bản cũ:** bản `…(3).md` v1.0.2 (memory: bản hiệu lực trước đây) khớp bản Outline 17/12 — spot-check 4 mã BR-03 / BR-08 / AC-26 / AC-45 lệch đúng −4 (BR) / −13 (AC) như intake §1.1; **không có khác biệt nội dung**. Từ ngữ đã gạch (tổng 25 MB, 1.580 bytes) **không viết case**.
> **Phân tích /qa-flow cũ** (`wiki/qa/features/CR-DAN-ANH-SOAN-TIN/`, chỉ đọc, KHÔNG sửa): tái dùng 4 cách hiểu đã chốt với Hồng trong debate S4b (D2-1, D2-2, D2-3, D4-1 — xem §3.6) và Q cũ → Q mới (cột "Q cũ" intake §8).
> **Lane high-risk (intake):** shift-left Phase 2–3 theo quyết định Hồng 17/12 (brief §7 mục 1); hard gate `cross-service-e2e` giữ nguyên. **GA-01…GA-08 của intake đã được Hồng duyệt (brief §7 mục 2)** → case dựa GA ghi `GA-nn` ở cột Trace, Expected viết như khẳng định. **GA-09 (planner đề xuất, §5.5) CHƯA DUYỆT** — KHÔNG dùng làm căn cứ Expected.

## 1. Scope

- **FEAT:** Không có FEAT spine — `CR-DAN-ANH-SOAN-TIN (Z03)` — Ctrl+V ảnh tại ô soạn tin Zalo Chat (desktop) không còn mở popup Gửi Media mà đưa ảnh vào **khu vực ảnh đính kèm** (thumbnail, tối đa **25 ảnh**); mỗi ảnh có **mô tả riêng** (≤ **2000 bytes**) nhập qua **Modal Nhập mô tả** + popup **Huỷ mô tả**; gửi ảnh cùng nội dung soạn / @mention / khi đang trả lời; điều chỉnh hiển thị 1 ảnh, nhiều ảnh (cụm), mô tả sau gửi (CR-01, CR-02, BR-01…BR-22, `ZDA:70-99`).
- **In scope (QA black-box)** — test depth high-risk: Happy / Edge / Error phủ đủ AC-01…AC-46 + BR-01…BR-22 + UI §6.1–6.6 + bảng §5.3 (10 hàng) + §5.4 (4 hàng × {1 ảnh, nhiều ảnh} × {có, không mô tả}) + e2e phía Zalo (hard gate) + regression X-R1…X-R9 + exploratory (charter) + a11y (≤ 5) + perf-smoke (≤ 3); automation bỏ qua (chưa cấu hình), chỉ design:
  - Dán ảnh, danh sách đính kèm, `{n} ảnh`, cuộn ngang, hover icon, tooltip, giới hạn 25 ảnh (BR-01, BR-03, BR-16, BR-17; AC-01, 02, 19–22, 24–29; §6.1).
  - Modal Nhập mô tả: mở, chuyển ảnh, nhập (Enter / `@`), 2000 bytes, Lưu / gỡ, mô tả trên thumbnail (BR-04…BR-10; AC-04…09, 16, 18; §6.2, §6.4).
  - Đóng modal / popup Huỷ mô tả / lớp tương tác / a11y (BR-11…BR-15; AC-10…17, 46; §6.2 Hủy + vùng tối, §6.3).
  - Gửi thông thường + hiển thị sau gửi + @mention + giữ nội dung + nháp theo hội thoại (BR-02, BR-18, BR-19, BR-20; §5.3; AC-03, 23, 30–37, 44, 45; §6.5, §6.6).
  - Gửi khi đang trả lời + thứ tự + nội dung dài + gửi lại (BR-21, BR-22; §5.4; AC-38…43).
  - Regression (popup Gửi Media từ icon, dán văn bản / link, reply + mention tự động không ảnh, Esc trong chat, §8 ảnh đã gửi trước triển khai, resize / giao thoa Z08), exploratory, perf-smoke, case ĐO & GHI cho Q chưa chốt.
  - **Số case thực sau Phase 3 + gộp (18/12): 201 = nhóm A 147 / nhóm B 54** (ước ban đầu ~261, xem §7).
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `ZDA:58-62`, `ZDA:266`):** luồng icon Gửi ảnh (vẫn popup Gửi Media — chỉ hồi quy "vẫn popup"); dán video / âm thanh / tệp / kéo thả (không viết case xác nhận chức năng); chỉnh sửa ảnh nguồn; **đổi thứ tự ảnh bằng kéo thumbnail** (AC-20 chỉ kiểm "không đổi thứ tự"); **lưu nháp ảnh qua tải lại trang / đóng trình duyệt / thiết bị khác** (không viết case khẳng định; nhiều lắm 1 case ĐO & GHI); chuyển đổi dữ liệu lịch sử (§8 chỉ hồi quy "không đổi").
- **Giữ nguyên (`ZDA:54`) — chỉ regression, không rà sâu:** phân quyền, điều kiện gửi tin, định dạng + dung lượng **từng** ảnh (5 MB — G003:268, `ZDL:35` xác nhận Z13 không áp cho dán ảnh), trạng thái gửi, trình xem ảnh, thao tác với ảnh đã gửi.
- **Không viết case (đã gạch):** tổng dung lượng 25 MB / thông báo "Tổng kích thước ảnh tải lên phải nhỏ hơn 25 M" (BR-01 vế cuối, BR-03, BR-16 vế "tính lại tổng dung lượng", AC-25…28, AC-45 vế tổng); "1.580 bytes" (BR-08, §6.2, AC-09).
- **Không giả định hành vi Z08** (định dạng + mở rộng khu vực soạn tin; Z08 chưa có spec cho giao thoa với khu vực ảnh): chỉ case ĐO & GHI (Q-17).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | Có | AC-01…AC-46 mỗi AC ≥ 1 case; BR có / không có AC (BR-02 vế xóa ảnh giữ mention, BR-05 vế "đã có mô tả → hiện nội dung đã lưu", BR-06 vế nút chuyển ảnh, BR-11 vế "về đúng giá trị đã lưu", BR-15 vế "click trường / thumbnail / nút không đóng modal", BR-16 vế số lượng, BR-22 vế "nội dung dài tự tách"), UI §6.1–6.6, §8 → **nhóm A**, Trace ghi BR hoặc mục (quyết định Hồng 20/11 + brief §4) |
| System / E2E | Có (**hard gate `cross-service-e2e`**) | Gopany FE → BE → hub Zalo → app / web Zalo của **K** và **M1** (§3.1): quan sát **đồng thời hai phía** (khung chat Gopany + app Zalo người nhận). Bảng E2E-1…E2E-8 ở §5.3 liệt kê case bắt buộc có evidence phía Zalo |
| Regression | Có | `regression-scope`: X-R1…X-R9 (intake §7). Chạy tay |
| Exploratory | Có | High-risk + `flaky-risk`: 5 charter EX-1…EX-5 (§5.4), viết thành case nhóm B dạng charter |
| Accessibility (a11y) | Có (nhẹ) | **≤ 5 case nhóm B** trong P3 (modal / popup: focus, Tab, Esc, trả focus, icon hover-only vs bàn phím, tên truy cập của icon). Tài liệu không nêu yêu cầu a11y → Expected "ĐO & GHI" + "KHÔNG tính phủ" |
| Perf-smoke | Có (nhẹ) | **≤ 3 case nhóm B** trong P6 (PS-1…PS-3, §5.4). **Không đặt ngưỡng giây** (tài liệu không có) — ghi thời gian đo vào Actual |
| Security-test | Không (theo dõi) | Không đổi permission / auth / tenant (`ZDA:54`). **Theo dõi Q-11:** nếu nháp lưu server / dùng chung giữa nhân viên cùng TK Zalo → nâng `security-test`. Chỉ 2 case nhóm B "ký tự đặc biệt trong mô tả hiển thị nguyên văn" (P6, mô tả bằng lời, **không payload** — brief §5) |

## 3. Môi trường + dữ liệu

- **Env:** môi trường `*.gopany.test` có CRM Zalo Chat (repo không có `.project-config.yml` → tên env cụ thể chốt lúc thực thi). Chạy chính: staging/test `*.gopany.test`; local không áp dụng (cần hub Zalo thật). **GA-01:** Chrome desktop bản mới trên Windows, phím **Ctrl+V**, cửa sổ ≥ 1366 × 768 (trừ case resize chủ động [DAAN_147] 1366 → 1024 px, [DAAN_188] 900 px, và **thu hẹp có điều kiện** ở [DAAN_010] (IMG-01…15) và [DAAN_033] (IMG-01…12): chạy ở 1366 px trước; **nếu ở 1366 px dải thumbnail không tràn thì thu hẹp cửa sổ tới khi tràn / phải cuộn ngang, ghi `window.innerWidth` vào Actual** — nằm ở **[DAAN_010] Steps b2** và **[DAAN_033] Steps b1**; kiểm chiều rộng bằng Console `window.innerWidth`; kích thước thumbnail chưa có Figma — GA-08, nên số ảnh vừa một hàng không đặt cứng). Cmd+V macOS / Edge / Firefox chỉ ghi nhận, không tính phủ.
- **Công cụ:** (1) chụp màn hình vào clipboard (Win+Shift+S) để tạo ảnh bitmap clipboard; copy file ảnh từ Explorer (Ctrl+C) để dán file; (2) DevTools Network → **Offline** / throttle để tạo lỗi gửi một phần (AC-43; Dev tiêm lỗi từng ảnh nếu cần — Q-10); (3) DevTools Network xác nhận không có request gửi khi dán / Lưu (BR-01, BR-09); (4) công cụ quay màn hình có đồng hồ (Esc / lớp tương tác / gửi nhanh); (5) axe hoặc DevTools tab Accessibility (a11y, [DAAN_167]); (6) **Notepad++** (Encoding UTF-8, đọc "length" ở thanh trạng thái) để **đếm byte** chuỗi trong trường mô tả (Quy ước 3 "Đếm byte" của file case; dùng ở [DAAN_042]–[DAAN_048]); Notepad để soạn `ND-20.txt` / `ND-30.txt` và dựng IMG-30 (chụp màn hình chữ "IMG-30"); (7) DevTools Console (`window.innerWidth`) kiểm chiều rộng cửa sổ khi thu hẹp ([DAAN_147], [DAAN_188]); (8) DevTools Network Throttling "Slow 3G" / "Slow 4G" / "Offline" (AC-43, [DAAN_175]) — tự trả về "No throttling" ở hậu điều kiện; (9) File Explorer (copy file ảnh Ctrl+C) và hồ sơ Chrome riêng cho NS-B ([DAAN_106], [DAAN_172]).
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua; bước E2E / a11y thiết kế để sau chuyển Playwright (`qa-e2e-playwright` chỉ để thiết kế); không dùng REST-assured / Karate. **Đề xuất danh sách nên tự động hoá sau:** bảng quyết định §5.3 (10 hàng) và §5.4 (4 hàng × biến thể) — chạy lại mỗi release. Evidence: ảnh chụp khu vực đính kèm / modal / popup ở bước kiểm Expected; ảnh chụp **app Zalo** của K / M1 cho case e2e; quay màn hình cho Esc / lớp / gửi nhanh.
- **Tenant / workspace:** không bật `multi-tenant-isolation` (intake). BR-18 là cô lập **theo hội thoại + tài khoản Zalo**, không phải tenant. Không dùng dữ liệu production thật. Case bảo mật mô tả bằng lời (brief §5).
- **Tìm kiếm / khớp chuỗi:** phạm vi **không có** tìm kiếm. Chỗ duy nhất có khớp chuỗi là **danh sách chọn @mention** (logic G008 hiện tại, khi gõ `@` + từ khoá trong nhóm). Đã kiểm seed (tính tay, §3.3 bảng "Khoá @mention") — **tên TK nguồn / nhân sự Gopany / tên nhóm không trùng chuỗi khoá**; khoá `An` **cấm dùng** (khớp "Phạm An Nhiên", "Vũ Kim Ngân" khi bỏ dấu, "Hà Thu Trang").

### 3.1 Seed chính thức (tên cụ thể — writer dùng nguyên văn trong Data / Expected, không placeholder)

**Nhân sự Gopany (đăng nhập Zalo Chat web, mỗi người một phiên trình duyệt riêng):**

| Mã | Tên hiển thị | Quyền | Dùng cho |
| --- | --- | --- | --- |
| NS-A | "QA Dán An" | Được chia sẻ TK **P-A**, **P-B**, **P-C** (G002), có quyền gửi | Người thao tác mặc định mọi case |
| NS-AD | **Tài khoản quản trị workspace** (tên cụ thể chốt lúc dựng môi trường — chưa có trong seed; **thiếu thì [DAAN_200] = NA môi trường**) | Ngắt kết nối TK Zalo được (`G002:142`, `G002:154`) — NS-A chỉ là nhân sự được chia sẻ, **không** ngắt kết nối được | Chỉ [DAAN_200] (ngắt kết nối **P-C** khi H-KC đang có nháp ảnh), chạy **cuối vòng** (§3.5); sau case phải kết nối lại P-C |
| NS-B | "QA Dán Bình" | Được chia sẻ TK **P-A** (cùng NS-A dùng chung một TK Zalo) | Chỉ Q-11 (nháp giữa hai nhân viên) + phiên thứ 2 khi cần |

**Tài khoản Zalo liên kết (Gopany):**

| Mã | Tên | Dùng cho |
| --- | --- | --- |
| P-A | "Phạm An Nhiên" | TK nguồn **chính** (người gửi). Mọi hội thoại H-K, H-K2, H-G, H-G2, H-GR |
| P-B | "Đoàn Thế Vinh" | TK thứ 2 — chỉ BR-18 / AC-23 (nháp thuộc đúng **tài khoản Zalo**): hội thoại **H-KB** với cùng khách K |
| P-C | "Bùi Thanh Mai" | TK thứ 3 **chỉ để ngắt kết nối** (Q-12): hội thoại **H-KC** với K. Case ngắt kết nối chạy **cuối vòng** (§3.5) |

**Người nhận Zalo thật (app / web Zalo trên thiết bị riêng — cần cho e2e):**

| Mã | Tên Zalo | Vai trò |
| --- | --- | --- |
| K | "Vũ Kim Ngân" | Khách; bạn của P-A, P-B, P-C. Người nhận **chính** hội thoại cá nhân; quan sát cụm / mô tả / thứ tự tin |
| K2 | "Trương Quốc Huy" | Khách thứ 2 — hội thoại **H-K2** (chuyển hội thoại, nháp theo hội thoại) |
| M1 | "Hà Thu Trang" | Thành viên nhóm; **người được trả lời / @mention** trong H-G; quan sát tin trong nhóm |
| M2 | "Lý Gia Bảo" | Thành viên nhóm; **trưởng nhóm** H-GR; người thứ 2 để @mention nhiều người |

**Hội thoại (Gopany hiển thị theo TK nguồn — H-K và H-KB cùng tên "Vũ Kim Ngân" nhưng khác TK: luôn chọn **đúng TK** ở bộ chọn tài khoản và ghi TK trong Precondition):**

| Mã | Tên hiển thị | TK nguồn | Loại / thành viên | Dùng cho |
| --- | --- | --- | --- | --- |
| H-K | "Vũ Kim Ngân" | P-A | Cá nhân 1:1 | Nền cho gần như mọi case cá nhân; e2e phía K |
| H-K2 | "Trương Quốc Huy" | P-A | Cá nhân 1:1 | Chuyển hội thoại, nháp (AC-23) |
| H-KB | "Vũ Kim Ngân" | **P-B** | Cá nhân 1:1 | Nháp theo TK Zalo (BR-18) |
| H-KC | "Vũ Kim Ngân" | **P-C** | Cá nhân 1:1 | Ngắt kết nối (Q-12), chạy cuối vòng |
| H-G | "Nhóm DAAN Dán Ảnh" | P-A | Nhóm: P-A, K, M1, M2 (P-A thành viên thường, **có quyền gửi**) | @mention, reply nhóm, §5.4 hàng 1/2/4, e2e phía M1 |
| H-G2 | "Nhóm DAAN Phụ" | P-A | Nhóm: P-A, K2, M1 | Chuyển nhóm → nhóm, nháp |
| H-GR | "Nhóm DAAN Chỉ Trưởng Phó" | P-A | Nhóm: P-A (thành viên **thường**), M2 (trưởng nhóm), K; cài đặt "Chỉ trưởng và phó nhóm được nhắn tin" (cùng mức quyền `ZPN:257`) | Q-12 (ô soạn bị chặn) |

**Tin gốc để Reply (K / M1 gửi trước bằng app Zalo; tin đã có trong khung chat Gopany trước khi chạy):**

| Mã | Hội thoại | Người gửi | Nội dung |
| --- | --- | --- | --- |
| TG-K1 | H-K | K | "[DAAN] Tin gốc của Ngân để trả lời" |
| TG-M1 | H-G | M1 | "[DAAN] Tin gốc của Trang để trả lời" |
| TG-K2 | H-K | K | "[DAAN] Tin gốc của Ngân để thu hồi" — chỉ cho case tin gốc bị thu hồi ([DAAN_181]). **Thu hồi không khôi phục được → mỗi Round K gửi một TG-K2 MỚI ở bước 1 của [DAAN_181]** (không dựa TG-K2 dựng sẵn từ Setup) |
| TG-ẢNH | H-K | K | 1 ảnh bất kỳ — chỉ cho case reply tin ảnh ([DAAN_118]) |
| TG-CŨ | H-K | P-A | **IMG-09 + Ghi chú `[DAAN] TG-CU ghi chu truoc trien khai`**, gửi **trước khi bật tính năng** (qua popup Gửi Media, trên **bản build trước CR**) — chỉ X-R8 / §8 ([DAAN_146]); không có bản build cũ → NA môi trường |

### 3.2 Bộ ảnh

- **IMG-01…IMG-25:** JPG ≤ 1 MB (~200 KB), **số in to giữa ảnh** (01…25) + dải màu riêng; thứ tự số = thứ tự mong đợi. **IMG-26:** JPG **dọc**; **IMG-27:** JPG **ngang**; **IMG-28:** JPG **vuông**; **IMG-29:** PNG; **IMG-30:** PNG **tạo lúc chạy bằng chụp màn hình (bitmap clipboard)**, ghi chữ "IMG-30" trên màn hình trước khi chụp. **IMG-1x1:** PNG 1×1.
- **Ảnh ranh giới dung lượng từng ảnh (G003:268, giới hạn 5 MB):** **IMG-S47** = JPG **4.700.000 byte** (hợp lệ dù hiểu MB = 10⁶ hay MiB); **IMG-S53** = JPG **5.300.000 byte** (vượt dù hiểu MB hay MiB). **Cố ý bỏ 4,9 / 5,0 / 5,1 MB của intake** vì vùng 5.000.001–5.242.879 byte chưa rõ MB hay MiB → Expected không tính được. **IMG-S47-01…25** = 25 bản của IMG-S47 (tổng 117.500.000 byte) cho nhánh Q-02 ([DAAN_024]). **IMG-S47 + IMG-S47-01…03** cũng là bộ ảnh của **AC-43** (gửi lại phần lỗi — [DAAN_135]–[DAAN_138]): ảnh nặng để quá trình tải đủ lâu mà kịp bật Offline (bản TP đầu chỉ ghi "ND-1 + A, B, C").
- **Định dạng không hợp lệ (Q-03):** IMG-F.gif, IMG-F.webp, IMG-F.svg, IMG-F.bmp, IMG-F.heic (nhỏ, nhìn rõ nội dung).
- **Ảnh trùng:** dán **IMG-01 hai lần** (cùng file) → mong đợi **2 thumbnail** (BR-01: "Ảnh mới được thêm vào cuối danh sách, không thay thế" — không loại trùng).
- Lưu **sha256** từng file gốc để đối chiếu ảnh nhận phía Zalo.

### 3.3 Chuỗi dùng chung (đã tính tay — Expected dùng nguyên các số này)

**(a) Mô tả ảnh (ASCII, không dấu cách ở mẫu truncate để khỏi dính Q-14):**

| Mã | Chuỗi | Ký tự | Bytes | Hiển thị trên thumbnail (BR-10) |
| --- | --- | ---: | ---: | --- |
| MT-A / MT-B / MT-C / MT-D | `MT-A-01` / `MT-B-02` / `MT-C-03` / `MT-D-04` | 7 | 7 | đủ (≤ 8) |
| MT-A2 / MT-B2 | `MT-A-sua` / `MT-B-sua` (bản **sửa**, dùng để phân biệt với MT-A / MT-B đã lưu) | 8 | 8 | đủ (đúng 8) |
| MT-8 | `Mota-A08` | 8 | 8 | **đủ** `Mota-A08` (AC-07 ảnh A) |
| MT-9 | `Mota-B009` | 9 | 9 | `Mota-B00…` = 8 ký tự đầu + "…" (AC-07 ảnh B); mở lại modal vẫn đủ `Mota-B009`; gửi đi đủ 9 ký tự |
| MT-AT | `@Lan kiem tra` | 13 | 13 | Chỉ kiểm trong modal: **không** mở danh sách thành viên, **không** tạo mention — AC-18[2]; seed không có thành viên nào tên chứa "Lan". Chuỗi có dấu cách nên phần rút gọn trên thumbnail phụ thuộc Q-14 → **không** kiểm dải thumbnail của chuỗi này |
| MT-SP | chỉ 3 dấu cách + 2 lần xuống dòng | 5 | 5 | **trống** (BR-07) — không có dải (AC-17) |
| MT-VN-SP *(**không dùng** trong file gộp)* | `Chụp màn hình lỗi` | 17 | — | 8 ký tự đầu **tính cả dấu cách** = `Chụp màn…`; **không tính dấu cách** = `Chụpmành…`. Không case nào dùng: dải 8 ký tự có dấu cách / nhiều dòng / khoảng trắng đầu đã ĐO ở [DAAN_156] (Q-22), chữ có dấu nhiều byte ở [DAAN_055] (`Đườngphố` / `Đườngphốcổ`) |
| MT-ML *(Chờ Q-14)* | `Dòng 1` ⏎ `Dòng 2` | 13 | — | cách hiển thị nhiều dòng trên 1 dải: ĐO & GHI (Q-14) |

**(b) Chuỗi đo giới hạn 2000 bytes (BR-08, AC-09)** — mỗi chuỗi gồm các **khối 10 byte** `iii-ABCDEF` (iii = 001…200) nên nhìn cuối chuỗi biết ngay đã nhận tới đâu:

| Mã | Dựng | Bytes | Kết quả mong đợi khi gõ / dán vào trường mô tả trống |
| --- | --- | ---: | --- |
| SB-1999 | 199 khối + `200-ABCDE` (bỏ chữ `F` cuối) | 1999 | Nhận đủ; gõ thêm **1** ký tự → nhận (đủ 2000), ký tự thứ 2 → không nhận |
| SB-2000 | 200 khối, kết thúc `…200-ABCDEF` | 2000 | Nhận đủ; Lưu đủ 2000 bytes (AC-09[1]); gõ thêm → **không** thêm (AC-09[2]) |
| SB-2001 | SB-2000 + `Z` | 2001 | Dán vào trường trống → nhận đúng 2000, **mất `Z`**, trường kết thúc `…200-ABCDEF` |
| SB-2500 | 250 khối | 2500 | Dán vào trường trống → nhận đúng SB-2000 (kết thúc `…200-ABCDEF`, **không** có khối `201-`) (AC-09[3]) |
| SB-1995 + `XYZ123456789` | SB-1995 = 199 khối + `200-A` (1995 bytes); dán 12 byte `XYZ123456789` | 1995 + 12 | Còn 5 byte → nhận `XYZ12` → trường kết thúc `…200-AXYZ12` (**2000 bytes**); phần `3456789` bị bỏ (AC-09[3], BR-08 "chỉ nhận phần còn lại") |
| Riêng từng ảnh | A đủ SB-2000, B nhập `MT-B-02` | — | B vẫn nhập được (giới hạn **không cộng** giữa ảnh — BR-08) |

**(c) Đa byte — toàn bộ `Chờ Q-05` (GA-02: chỉ ASCII khẳng định được):**

| Mã | Dựng | Nếu UTF-8 | Nếu UTF-16 | Nếu "2000 ký tự" |
| --- | --- | --- | --- | --- |
| VN-1100 | `ệ` (U+1EC7, dạng dựng sẵn NFC) × 1100, dán vào trường trống | nhận **666** ký tự (1998 bytes) | nhận **1000** ký tự (2000 bytes) | nhận **1100** ký tự (đủ) |
| SB-1999 + xuống dòng | SB-1999 rồi nhấn Enter | xuống dòng = 1 byte → tổng **2000** → Lưu được | xuống dòng = 2 byte (CRLF) → tổng **2001** → không nhận | — |

Ba kết quả của VN-1100 khác nhau hẳn nên một lần dán phân biệt được (a)/(b)/(c) của Q-05. Ghi **số ký tự nhận được** vào Actual, không kết luận fail.

**(d) Nội dung ô soạn:**

| Mã | Nội dung | Ghi chú |
| --- | --- | --- |
| ND-1 | `[DAAN] ND-1 nội dung soạn kèm ảnh` | Nội dung ngắn mặc định, hội thoại cá nhân |
| ND-M | `[DAAN] ND-M @Hà Thu Trang xem ảnh` (chọn **@Hà Thu Trang** từ danh sách chọn, không gõ tay) | Nhóm H-G, 1 mention |
| ND-M2 | `[DAAN] ND-M2 @Hà Thu Trang @Lý Gia Bảo xem ảnh` | 2 mention (không nhân bản theo số ảnh — AC-37) |
| ND-5 | 5 dòng `DONG 01 - …` đến `DONG 05 - …`, mỗi dòng 98 ký tự, nối bằng xuống dòng | **494** ký tự — caption dài vừa (≤ mốc). **Dự phòng, chưa dùng — không case nào của file gộp dùng ND-5** (review loop 0, N-12); không cần dựng |
| ND-20 | `DONG 01 - …` đến `DONG 20 - …`; **chuẩn bị sẵn file `ND-20.txt`** (Notepad, xuống dòng Windows) | **1979** ký tự (≤ 2000 → 1 tin) |
| ND-30 | `DONG 01 - …` đến `DONG 30 - …`; **chuẩn bị sẵn file `ND-30.txt`** | **2969** ký tự → **tách 2 tin** theo CR-004 (mốc 2.000, cắt tại xuống dòng gần nhất trước mốc): tin 1 = **DONG 01–DONG 20 (1979 ký tự)**, tin 2 = **DONG 21–DONG 30 (989 ký tự)**; không dòng nào bị cắt giữa chừng. Mốc đúng 2000 / 2001 chỉ nằm ở smoke `TC-CR004-56`; tin 1 có / không giữ xuống dòng cuối (1979 vs 1980 ký tự) tuỳ cách hub cắt — review loop 0 (N-10) gợi ý writer ghi chú ở [DAAN_129], [DAAN_130], [DAAN_132]; TP chỉ ghi nhận, chưa áp |

Mỗi dòng: `DONG nn - ` (10 ký tự) + 88 ký tự `abcdefghij…` = **98**; số ký tự k dòng = 99k − 1 (k = 20 → 1979; k = 21 → 2078 > 2000).

**(f) Dữ liệu writer tự đặt khi viết case (bổ sung vào seed chính thức — nguồn: ID-MAP "Việc planner cần sửa TP" mục 2, Quy ước 7 của file case).** Các chuỗi này nay là seed của TP; executor dùng nguyên văn:

| Nhóm | Dữ liệu | Case dùng |
| --- | --- | --- |
| Chữ trong ô soạn | `abc def` (dán giữa đoạn), ` [DAAN] xoa anh `, ` [DAAN] xoa tat ca `, `[DAAN] doan chu kem anh`, ký tự `X` | [DAAN_001]–[DAAN_028], [DAAN_150] |
| Chữ nhiều byte | `Đườngphố` (8 ký tự / 14 byte UTF-8), `Đườngphốcổ` (10 ký tự / 18 byte), dạng NFC | [DAAN_055] |
| Mô tả trong modal | `@Trang` (gõ trong trường mô tả, không mở danh sách), `␣␣MT-A-01` (2 khoảng trắng đầu — ĐO Q-22), `200-ABCDEQ` (SB-2000 bỏ 1 byte + `Q`), `@Hà Thu Trang xem mo ta` (mô tả chứa chuỗi giống mention) | [DAAN_040], [DAAN_156], [DAAN_043], [DAAN_109] |
| Chữ ô soạn theo case | ` [DAAN] giu noi dung ` ([DAAN_088]), ` [DAAN] huy chinh sua ` ([DAAN_089]), `[DAAN] ND-K2 nhap rieng` ([DAAN_090]), `[DAAN] giu mention ` ([DAAN_064] — có **dấu cách cuối**; writer đã bỏ nhãn "P3" cũ), `[DAAN] ghi chu popup` / `… popup 2`, `[DAAN] tra loi khong anh`, `[DAAN] link kem anh `, `[DAAN] chu dam kem anh` / `… mo ta`, `[DAAN] hoan tac`, `[DAAN] go thu`, `[DAAN] go trong luc gui` | các case P4–P6 tương ứng (xem file case) |
| Link | URL-1 `https://example.com/daan/kiem-tra-link`, URL-2 `https://example.com/daan/IMG-05.jpg` (đường dẫn kết thúc .jpg) | [DAAN_141] (URL-1, URL-2), [DAAN_183] (URL-1) |
| Tệp không phải ảnh | `DAAN-tep.pdf` (~100 KB), `DAAN-video.mp4` (~2 MB), `DAAN-am-thanh.mp3` (~500 KB) | [DAAN_193] (Q-30) |
| Mô tả hàng loạt | `MT-01`…`MT-25`, `MT-10x`, `MT-11` (mô tả riêng từng ảnh để phát hiện lẫn ảnh khi chuyển nhanh) | [DAAN_194] |
| Mô tả ký tự đặc biệt | MT-SPC = `A&B 1<2 3>1 "q" 'n' *dam* _nghieng_ #tag` (40 byte, ký tự đặc biệt HTML + markdown) | [DAAN_199] |
| Chuỗi bảo mật | **MT-XSS / MT-HTML mô tả bằng lời** (chuỗi có thẻ script / thẻ ảnh HTML); nội dung nguyên dạng nằm ở file nội bộ `MT-XSS.txt` / `MT-HTML.txt`, **không ghi vào TP / case** (brief §5) | [DAAN_198], [DAAN_199] |
| Phân ảnh cho case gửi (tránh dùng lại ảnh giữa các case gửi) | IMG-04 → [DAAN_139]; IMG-05 → [DAAN_183]; IMG-07 / 08 → [DAAN_145]; IMG-11 / 12 → [DAAN_186]; IMG-13 → [DAAN_198]; IMG-14 / 15 → [DAAN_199]; dải IMG-01…12 (+ thu hẹp cửa sổ có điều kiện nếu dải chưa tràn ở 1366 px; ghi `window.innerWidth`; Steps b1) → [DAAN_033]; [DAAN_010] Steps b2 | như cột trái |
| Mention thứ hai khi đang trả lời TG-M1 | Trả lời TG-M1 tự thêm `@Hà Thu Trang` (GA-05) → các case đó **không dùng ND-M**; mention thứ hai dùng `@Bảo` (M2) | [DAAN_014], [DAAN_017], [DAAN_064], [DAAN_088], [DAAN_089], [DAAN_117], [DAAN_119], [DAAN_120], [DAAN_124], [DAAN_125], [DAAN_136] |

Ghi chú: các chuỗi 9 ô soạn của P6 liệt kê đầy đủ ở Quy ước 7 của file case; TP không lặp lại từng dòng.

**(e) Khoá @mention (kiểm tính tay, khớp có dấu và bỏ dấu):**

| Khoá gõ sau `@` | Chỉ khớp | Ghi chú |
| --- | --- | --- |
| `Trang` | **M1 "Hà Thu Trang"** | khoá dùng cho ND-M |
| `Bảo` | **M2 "Lý Gia Bảo"** | khoá dùng cho ND-M2 |
| `Lan` | không ai | an toàn cho AC-18 (`@Lan`) |
| `An` | **cấm dùng** — khớp P-A, K, M1 khi bỏ dấu | |

Tên khác trong seed (P-B "Đoàn Thế Vinh", K2 "Trương Quốc Huy", NS-A "QA Dán An", NS-B "QA Dán Bình", tên nhóm) **không chứa** `Trang` / `Bảo` / `Lan` / `Ngân`.

### 3.4 Bảng kết quả mong đợi theo seed (writer dùng để viết Expected §5.3 / §5.4; cột "Zalo" là **bắt buộc quan sát** — hard gate)

Quy ước: ảnh đơn = **IMG-10**; nhiều ảnh = **A = IMG-01, B = IMG-02, C = IMG-03**. **Số tin thực tế phía Zalo của cụm = ĐO & GHI (GA-03, Q-01)** — Expected chỉ khẳng định phần hiển thị đúng chữ tài liệu.

**§5.3 — gửi thông thường (không reply)**

| Hàng | AC | Dữ liệu | Kết quả mong đợi (Gopany + Zalo) |
| --- | --- | --- | --- |
| 1 | AC-30 | IMG-10, không MT, ô soạn trống | Chỉ ảnh IMG-10; **không** tin văn bản rỗng |
| 2 | AC-31 | IMG-10, không MT, **ND-1** | **1 tin**: IMG-10 + ND-1 (không tin văn bản riêng). Nhóm: gửi thêm biến thể **ND-M** → giữ mention @Hà Thu Trang |
| 3 | AC-32 | IMG-10, **MT-A**, trống | Ảnh IMG-10 + `MT-A-01` bên dưới ảnh, cùng khung; không tin văn bản riêng |
| 4 | AC-33 | IMG-10, MT-A, **ND-1** | **Tin 1 = ND-1** (riêng), rồi ảnh IMG-10 + `MT-A-01`; mô tả **không** bị thay bằng ND-1 |
| 5 | AC-34[1] | A, B, C không MT, trống | Chỉ cụm 3 ảnh, **không** dải mô tả |
| 6 | AC-34[2] | A, B, C không MT, **ND-1** | Tin ND-1 riêng **trước** cụm; **không** lặp ND-1 trên từng ảnh |
| 7 | AC-35[1] | A = **MT-A**, B không, C = **MT-C**; trống | Cụm: dải `MT-A-01` trên IMG-01, dải `MT-C-03` trên IMG-03; **IMG-02 không dải** |
| 8 | AC-35[2] | như 7 + **ND-1** | Tin ND-1 trước cụm; ND-1 **không** gán vào IMG-02 |
| 9 | AC-36[1] | A = MT-A, B = **MT-B**, C = MT-C; trống | Cụm: IMG-01 `MT-A-01`, IMG-02 `MT-B-02`, IMG-03 `MT-C-03` |
| 10 | AC-36[2] | như 9 + **ND-1** | Tin ND-1 trước cụm; từng ảnh giữ đúng mô tả |

**§5.4 — gửi khi đang trả lời (reply tin **TG-K1** ở H-K, hoặc **TG-M1** ở H-G)**

| Hàng | AC | Hội thoại | Ô soạn | Kết quả mong đợi |
| --- | --- | --- | --- | --- |
| 1 | AC-38 | H-K (TG-K1) hoặc H-G (TG-M1) | ND-1 (nhóm có thể ND-M) | Tin trả lời (**trích dẫn TG-… + ND**) **trước** ảnh / cụm; mô tả đi cùng đúng ảnh; **kể cả 1 ảnh không MT** — ND-1 **không** ghép vào ảnh; trích dẫn **không** gắn vào ảnh |
| 2 | AC-39 | H-G (TG-M1) | chỉ còn **mention tự động** (GA-05: tag M1 "Hà Thu Trang"), không gõ thêm chữ | Tin trả lời gồm trích dẫn + `@Hà Thu Trang` **trước** ảnh / cụm; ô soạn **không** bị coi là trống |
| 3 | AC-40 | H-K (TG-K1) | trống | Chỉ ảnh / cụm (+ mô tả nếu có); **không** tin trả lời rỗng; **không** trích dẫn gắn ảnh |
| 4 | AC-41 | H-G (TG-M1) | **đã xóa** mention + không còn chữ | như hàng 3 |

Biến thể bắt buộc cho mỗi hàng: {1 ảnh không MT, 1 ảnh có MT, nhiều ảnh (A = MT-A, B không, C = MT-C)}; writer chọn tổ hợp **không độn** (P5).
**AC-42** (đóng vùng trả lời rồi Gửi): 1 ảnh không MT + ND-1 → **cùng 1 tin** (như hàng 2 §5.3); 1 ảnh có MT hoặc nhiều ảnh → ND-1 tin riêng trước ảnh / cụm; **không** tin trả lời.

**25 ảnh / xóa / thứ tự**

| Tình huống | Kết quả mong đợi |
| --- | --- |
| Dán IMG-01…IMG-25 (từng ảnh, hoặc 10 + 10 + 5) | Danh sách **25** ảnh theo đúng thứ tự dán; `25 ảnh` |
| Dán thêm **IMG-26** khi đã 25 | **Không** thêm; thông báo giữa màn hình nguyên văn **"Bạn chỉ nên gửi tối đa 25 ảnh/ lần"**; vẫn 25 ảnh, mô tả + nội dung giữ; **không** tự gửi |
| 25 ảnh → xóa **IMG-13** → dán **IMG-30** | 24 ảnh (IMG-01…12, 14…25) → 25 ảnh với **IMG-30 ở cuối**; Gửi → không mất / không trùng nội dung soạn |
| A, B, C có mô tả → xóa **B** (IMG-02) | Còn A (IMG-01, MT-A) và C (IMG-03, MT-C) đúng thứ tự; `2 ảnh`; nội dung soạn giữ; không mở modal |
| 23 ảnh (IMG-01…23) rồi dán **3 file một lần** (IMG-24, 25, 26) — Q-09(iv) | **ĐO & GHI**: bao nhiêu ảnh được nhận (0 / 2 / 3), có thông báo không; **không** kết luận fail |

### 3.5 Thứ tự chạy + dữ liệu tự dựng / tự khôi phục

1. **Setup trước vòng:** liên kết P-A, P-B, P-C; dựng hội thoại §3.1; K / M1 gửi TG-K1, TG-M1, TG-K2, TG-ẢNH; gửi TG-CŨ **bằng bản build trước CR** (hoặc ghi rõ nếu không có bản cũ → X-R8 ghi Blocked môi trường).
2. **Nhóm không gửi — lặp lại được:** **[DAAN_029]–[DAAN_092] (trừ [DAAN_056]) và [DAAN_156]–[DAAN_167]** (khớp Quy ước 8 mới của file case, rà theo Steps 18/12; 64 + 12 = 76 hàng, chỉ [DAAN_056] gửi thật). **Ngoại lệ [DAAN_085]:** click vị trí nút Gửi khi popup Huỷ mô tả đang mở — **chỉ gửi nếu Fail** (lớp tối không chặn nút Gửi); Enter ở các case này là trong trường mô tả / điều hướng bàn phím modal, không gửi. Ngoài hai khoảng, case **không gửi** (Quy ước 8): [DAAN_001]–[DAAN_015], [DAAN_017], [DAAN_019], [DAAN_020], [DAAN_022], [DAAN_028], [DAAN_141], [DAAN_142], [DAAN_146]–[DAAN_151], [DAAN_153], [DAAN_154], [DAAN_172], [DAAN_173], [DAAN_184], [DAAN_185], [DAAN_187], [DAAN_188], [DAAN_190], [DAAN_191], [DAAN_193]–[DAAN_196]. Mỗi case **tự dựng** danh sách đính kèm bằng dán lại và **tự khôi phục** bằng "Xóa tất cả" + xóa ô soạn ở Postcondition (nháp có thể còn khi chuyển hội thoại — BR-18). Không dựa danh sách của case khác.
3. **Nhóm gửi thật (không khôi phục được):** **khoảng [DAAN_093]–[DAAN_138]** (§5.3 [093]–[113]; §5.4 + nội dung dài + gửi lại [114]–[138]) **cộng** các case gửi ngoài khoảng theo Quy ước 8 mới của file case: nhóm A [DAAN_016], [DAAN_018] (bấm Gửi khi không còn ảnh — không được tạo tin rỗng), [DAAN_021], [DAAN_023]–[DAAN_027], [DAAN_056], [DAAN_139], [DAAN_140] (nếu popup cho gửi), [DAAN_143]–[DAAN_145]; nhóm B [DAAN_152] (bước Enter / Gửi), [DAAN_155], [DAAN_168]–[DAAN_171], [DAAN_174] (nếu Enter gây gửi), [DAAN_175]–[DAAN_183], [DAAN_186], [DAAN_189] (nếu cho gửi), [DAAN_192], [DAAN_197]–[DAAN_201]. **Reset seed** (dựng lại / kiểm lại TG-K1, TG-M1, TG-ẢNH và trạng thái hội thoại H-K, H-G) **trước khi chạy khoảng [093]–[138]** và **giữa các Round**, vì tin gửi đi tích luỹ trong khung chat và không khôi phục được. Mỗi case gửi **một lần**, đánh dấu bằng nội dung `[DAAN]` + thời điểm chạy; khi đối chiếu chỉ đọc **tin mới nhất**. Không gửi song song hai case vào cùng hội thoại. Case làm đổi state (Offline, thu hồi TG-K2) tự bật / tắt trong case.
4. **Cuối vòng:** case ngắt kết nối **P-C** ([DAAN_200], Q-12; cần NS-AD §3.1) và exploratory EX-4 ([DAAN_201], chuyển hội thoại giữa lúc gửi 25 ảnh). **[DAAN_107]** (25 ảnh hiển thị) và **[DAAN_175]** (mạng chậm) chạy **sau** các case §5.3 ([093]–[113]); [DAAN_181] tự gửi TG-K2 mới ở bước 1. Sau case ngắt kết nối phải **kết nối lại P-C** hoặc ghi vào báo cáo.
5. **Tiền đề Entry của P5:** smoke `TC-CR004-56` trong `wiki/qa/test-cases/CR-004.md:150` (tin đúng 2.000 ký tự qua hub không bị Zalo tách lại) phải đã pass, nếu không **không chạy** các case ND-20 / ND-30 (lỗi sẽ do mốc, không do DAAN).

### 3.6 Cách hiểu trong debate /qa-flow cũ (D2-1…D4-1) — D2-1, D2-3, D4-1 tái dùng; D2-2 đã thu hẹp 18/12 và ĐÃ CHỐT (Hồng 21/12)

| # | Cách hiểu (Hồng đã khớp) | Dùng cho |
| --- | --- | --- |
| D2-1 | Ctrl+V khi con trỏ giữa đoạn chữ: **chữ hai bên giữ nguyên**, ảnh xuống khu vực đính kèm; **con trỏ còn ở giữa chỉ ĐO & GHI** (tài liệu không nói) | BR-02, P1 (dán giữa "abc def") |
| D2-2 | Mention còn là mention sau modal / Lưu / Hủy / xóa ảnh: **tag highlight, tin đánh dấu "liên quan"** (phía Gopany). **Bản gốc Hồng đã khớp trong debate gồm "người được nhắc nhận thông báo, kể cả tắt thông báo hội thoại" (G008:228). Đã thu hẹp 18/12 (orchestrator) và **ĐÃ CHỐT (Hồng 21/12): giữ thu hẹp**, xem §5.3 "ĐÃ CHỐT"; vế "ghi Actual thông báo phía app Zalo" chỉ áp cho case [095][108][109], có Steps + Precondition thiết bị; [117][119][120][136] chỉ khẳng định mention highlight / một lần, không có vế thông báo):** "push notification riêng kể cả khi tắt thông báo hội thoại" (G008:228, G008:304) là **browser push của Gopany** — chỉ áp cho người dùng đang dùng Gopany. Với người nhận dùng **app Zalo** (M1, M2 trong e2e) **không khẳng định** có / không thông báo nhắc tên, **chỉ ghi Actual** (nếu khác kỳ vọng → báo BA, không kết luận fail) | BR-02, BR-19, AC-03, AC-31, AC-37 (M1 / M2 bật hoặc tắt thông báo nhóm trên app Zalo để **quan sát và ghi Actual**, không để chấm Pass / Fail) |
| D2-3 | Không tự gửi = **không tin mới trong khung chat**; trạng thái trả lời còn = **quote preview + icon X vẫn hiển thị** (G009:96, :303) — kiểm cả hai | BR-02, BR-13, AC-03 |
| D4-1 | Modal ảnh chưa có mô tả: trường **trống**, placeholder **"Nhập mô tả cho ảnh"**, tiêu đề **"Nhập mô tả"**, nút Lưu **disable**; không sao chép ô soạn sang | BR-04, BR-05, AC-04, AC-06 |

## 4. Bản đồ AC → part → dữ liệu (46 AC)

Part: P1…P6 là **nhãn lịch sử** của 6 writer part (§7); sau gộp 18/12 ID đã đánh lại liên tục `[DAAN_001]`…`[DAAN_201]` — bảng ID cũ → mới ở `wiki/qa/test-cases/_parts-CR-DAN-ANH-SOAN-TIN/ID-MAP.md`, **ma trận AC → case thật ở file case mục "Ma trận AC → case"**. Quy đổi nhãn → dải ID thực (nhóm A + nhóm B): P1 [001]–[028] + [148]–[155]; P2 [029]–[057] + [156]–[160]; P3 [058]–[087] + [161]–[167]; P4 [088]–[113] + [168]–[175]; P5 [114]–[138] + [176]–[181]; P6 [139]–[147] + [182]–[201]. "Chờ" = Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". "ĐO" = ĐO & GHI.

| AC | Part | Dữ liệu / người dùng | Ghi chú |
| --- | --- | --- | --- |
| AC-01 | P1 | NS-A; H-K và H-G; IMG-01 | Không popup Gửi Media; không có request gửi (DevTools) |
| AC-02 | P1 | IMG-01 (MT-A đã lưu) → dán IMG-02, IMG-03 | A giữ `MT-A-01`; B, C chưa MT; thứ tự 01, 02, 03 |
| AC-03 | P4 ([DAAN_088], [DAAN_089]) | H-G, reply TG-M1, **chữ + `@Bảo`** (không dùng ND-M), IMG-01 + IMG-02 (MT-A) | Qua Lưu **và** Hủy: chữ, mention, reply (quote preview + X) giữ; không tự gửi. **Đổi so với bản đầu (ND-M):** trả lời TG-M1 tự thêm mention M1 (GA-05) → ND-M sẽ trùng `@Hà Thu Trang`; mention thứ hai dùng `@Bảo` (cũng áp [DAAN_014], [DAAN_017], [DAAN_064]) |
| AC-04 | P2 | IMG-01 (MT-A), IMG-02 (chưa), IMG-03 (MT-C); click B bằng icon rồi thumbnail | B trống; mở A hiển thị `MT-A-01` (BR-05 vế "nội dung đã lưu") |
| AC-05 | P2 | IMG-10 chưa MT → nhập `MT-A-01` → Lưu | Thumbnail IMG-10 có dải; ảnh khác không đổi; không gửi |
| AC-06 | P2 | IMG-10 | [1] Lưu disable [2] enable |
| AC-07 | P2 | A = IMG-01 `Mota-A08`; B = IMG-02 `Mota-B009` | §3.3(a) |
| AC-08 | P2 | A, B, C = IMG-01/02/03; A→`MT-A-sua`, B→`MT-B-sua`, về A, Lưu | C không đổi; không gán nhầm |
| AC-09 | P2 | SB-1999 / 2000 / 2001 / 2500 / 1995 | ASCII khẳng định; đa byte Chờ Q-05 |
| AC-10 | P3 | A có `MT-A-sua` chưa lưu; [1] Hủy [2] vùng tối [3] đóng modal / Esc | Popup Huỷ mô tả; modal còn mở. Esc lan hội thoại: ĐO (Q-13) |
| AC-11 | P3 | A, B đã chỉnh chưa lưu → Huỷ mô tả | Bỏ cả A và B; giữ mô tả đã lưu, ảnh, ND, mention, reply |
| AC-12 | P3 | popup mở; [1] Quay lại [2] icon Đóng [3] Esc | Chỉ đóng popup |
| AC-13 | P3 | IMG-10 chưa MT; chưa nhập; 4 cách đóng | Không popup; giữ ảnh + ND |
| AC-14 | P3 | nhập `abc` rồi xóa hết | Lưu disable; đóng ngay |
| AC-15 | P3 | A `MT-A-sua` chưa lưu, sang B trống; Hủy / vùng tối | Vẫn popup; Lưu vẫn lưu A |
| AC-16 | P2 [1] / P3 [2] | A đã lưu `MT-A-01`; xóa hết | [1] Lưu → gỡ, thumbnail hết dải [2] Hủy → không popup, `MT-A-01` giữ |
| AC-17 | P3 | MT-SP | Lưu disable; đóng không popup; không mô tả rỗng |
| AC-18 | P2 | H-G; Enter; MT-AT | Xuống dòng, không gửi; `@Lan` không mở danh sách, không mention |
| AC-19 | P1 | A, B, C có MT; ND-1; xóa B | §3.4 |
| AC-20 | P1 | A, B, C có MT; kéo C trước A | Vẫn A, B, C; gửi theo A, B, C |
| AC-21 | P1 | nhiều ảnh + MT; ND-M; reply TG-M1; Xóa tất cả | Giữ ND-M, mention, reply |
| AC-22 | P1 | IMG-10; ô soạn trống; xóa ảnh | Ẩn khu vực; không gửi rỗng. Ô soạn chỉ khoảng trắng: Q-08 ĐO |
| AC-23 | P4 ([DAAN_090]–[DAAN_092]) | H-K (nháp), H-K2, H-KB (cùng khách K, TK **P-B**) | Cùng phiên, không tải lại trang (GA-07). Chữ ô soạn khi chuyển hội thoại: TP đầu ghi "ĐO (Q-11)" nhưng **[DAAN_090] đang khẳng định theo `ZDA:238`** ("Quay lại A hiển thị đúng nội dung, ảnh và mô tả chưa gửi của A") — **CẦN Hồng quyết (chưa chốt)**, xem §5.3: giữ khẳng định hay tách bước 6–7 sang nhóm B ĐO & GHI |
| AC-24 | P1 | ND-1 dán từ Notepad | Không popup; không thêm ảnh |
| AC-25 | P1 ([DAAN_023]) + P4 ([DAAN_107]) | IMG-01…25 + MT cho 3 ảnh + ND-1; Gửi | **[DAAN_023]** = case khẳng định duy nhất (đủ 25 ảnh, đúng thứ tự, đúng mô tả, ND-1 tin riêng trước ảnh; cả phía Zalo). **[DAAN_107]** (Chờ Q-01) = cách **hiển thị cụm 25 ảnh** ở Gopany + Zalo — **TP bản đầu tự mâu thuẫn** (§4 / §5.3 đặt ở P1, §7 đặt ở P4); đã thống nhất theo ID-MAP: case hiển thị 25 ảnh ở **P4**, ID **[DAAN_107]**, không còn case P1 nào lặp. Phía Gopany "một cụm, đủ 25 ô, đúng thứ tự" đã có ở `CRCA:65`, `CRCA:155` + [CUMA_14] → Q-01 gửi BA chỉ còn bố cục cụm 25 ảnh + phía Zalo. Nhánh IMG-S47-01…25 (25 × 4.700.000 byte) **Chờ Q-02** = [DAAN_024] |
| AC-26 | P1 | 10 + 10 + 5 rồi dán IMG-26 | §3.4 |
| AC-27 | P1 | 25 ảnh + MT + ND-1; dán IMG-26 | §3.4; thông báo nguyên văn |
| AC-28 | P1 | xóa IMG-13, dán IMG-30, Gửi | e2e; không trùng / mất ND |
| AC-29 | P1 | IMG-S53; IMG-F.gif / .webp / .svg / .bmp / .heic; nháp hợp lệ trước đó (IMG-01 + ND-1) | Giữ nháp hợp lệ + không gửi ảnh lỗi khẳng định; thumbnail / thông báo **Chờ Q-03** |
| AC-30…36 | P4 | §3.4 hàng 1…10 | e2e |
| AC-37 | P4 | H-G; ND-M2; 3 ảnh | Mention **một lần** trước cụm, đúng M1, M2 |
| AC-38…41 | P5 | §3.4 §5.4 | e2e |
| AC-42 | P5 | §3.4 | e2e |
| AC-43 | P5 ([DAAN_135]–[DAAN_138]) | DevTools Offline (Slow 3G → Offline); ND-1 + **IMG-S47 + IMG-S47-01…03** (ảnh nặng để kịp cắt mạng; bản đầu chỉ ghi "A, B, C") | Chỉ thử lại phần lỗi, không gửi trùng ([DAAN_135], [DAAN_136] khẳng định); lỗi trong cụm / một ảnh trong cụm **Chờ Q-10** = [DAAN_137], [DAAN_138] (chặn **cục bộ**, xem §5.3 / §5.5; [DAAN_138] cần công cụ Dev tiêm lỗi 1 ảnh) |
| AC-44 | P4 | tin vừa gửi (hàng 3 + hàng 5 §5.3) | Mở đúng ảnh; chuyển / zoom / xoay / tải giữ nguyên |
| AC-45 | P4 | Enter; click Gửi | GA-06: Ctrl+Enter không kiểm; Q-15 |
| AC-46 | P3 | popup mở; [1] click vùng ảnh / thumbnail / Lưu phía sau [2] Esc | Chỉ popup nhận tương tác |

## 5. Entry / Exit criteria + Rủi ro / lane

### 5.1 Entry (execution)

(không có FEAT → không có `deps.qa`)
- Build có dán ảnh trực tiếp + modal + popup Huỷ mô tả đã deploy lên `*.gopany.test`.
- Seed §3.1–§3.3 đã dựng; **đủ thiết bị Zalo cho K và M1** (K2, M2 bổ sung); 2 phiên trình duyệt (NS-A, NS-B); tin gốc TG-* đã có.
- Công cụ §3 (clipboard, Notepad++, DevTools Offline / Throttling / Console, quay màn hình). Thiếu cách tiêm lỗi từng ảnh (công cụ Dev) → [DAAN_138] (AC-43 nhánh "một ảnh trong cụm") Blocked + `Chờ Q-10`, vẫn chạy được nhánh Offline cả lần gửi ([DAAN_135], [DAAN_136]).
- **Entry bổ sung theo case (ID-MAP "Việc planner cần sửa TP" mục 11):** M1 / M2 có app Zalo **tắt / bật được thông báo nhóm** ([DAAN_095], [DAAN_108], [DAAN_109]) — để **ghi Actual** thông báo nhắc tên phía Zalo, không chấm Pass / Fail (D2-2 §3.6); thiết bị Zalo riêng cho **M2** ([DAAN_117], [DAAN_108]); NS-B có **hồ sơ Chrome riêng** ([DAAN_106], [DAAN_172]); **bản build trước CR** để dựng TG-CŨ ([DAAN_146]); **tài khoản quản trị workspace NS-AD** cho [DAAN_200] (§3.1); công cụ Dev tiêm lỗi 1 ảnh cho [DAAN_138].
- `TC-CR004-56` pass (§3.5 mục 5) trước P5.
- Quyền Figma node 35-2 chưa có → case UI "theo thiết kế" `Chờ Figma / CX review` (GA-08), không chặn Entry.
- Test-DESIGN (plan/case) shift-left, không chờ các điều kiện trên.

### 5.2 Exit (sign-off)

- AC coverage = 100%: AC-01…AC-46 và BR-01…BR-22 mỗi mục ≥ 1 case; **case `Chờ Q-nn` KHÔNG tính phủ — liệt kê riêng, chốt khi Q được trả lời**; khi chấm design, AC chỉ có case Chờ Q không tính vào phần thiếu (quy tắc HB-064, quyết định Hồng 18/12).
- Blocking severity pass = 100%; open critical defects = 0.
- **Hard gate `cross-service-e2e`:** mọi case E2E-1…E2E-8 (§5.3) có evidence **cả hai phía** (khung chat Gopany + app Zalo của K / M1) và pass; sai lệch giữa hai phía (mô tả sai ảnh, thứ tự tin sai, gửi trùng / mất tin) = **Blocker**, chặn sign-off.
- Evidence đầy đủ cho mọi case pass; quay màn hình cho Esc / lớp tương tác / gửi nhanh.
- 5 charter EX-1…EX-5 đã chạy và ghi kết quả (bug → defect).
- **Số Chờ thực (file gộp 18/12) = 11 case nhóm A, 0 nhóm B**, theo Q: **Q-01 [DAAN_107]** · **Q-02 [DAAN_024], [DAAN_140]** · **Q-03 [DAAN_027], [DAAN_028]** · **Q-04 [DAAN_133], [DAAN_134]** · **Q-05 [DAAN_047], [DAAN_048]** · **Q-10 [DAAN_137], [DAAN_138]** (ước ban đầu ~18; Q-05 thực 2 vì gộp SB-1999 + xuống dòng / + `ệ` vào [DAAN_048], vế bộ đếm ĐO ở [DAAN_159]; Q-03 thực 2; Q-14 là ĐO & GHI, không Chờ). Q-01…Q-05 chặn nhóm; **Q-10 "Không chặn" toàn cục (intake §8) và chỉ chặn cục bộ [DAAN_137], [DAAN_138]** (SF-1, §5.3). Case Chờ ghi vào báo cáo sign-off là phần chưa phủ; AC chỉ có case Chờ không tính vào phần thiếu (HB-064) — hiện **mọi AC đều có ≥ 1 case A không Chờ** (headline = đếm nghiêm = 46/46).
- **Q-13 (Esc đóng Modal Nhập mô tả có thể thoát đoạn chat — hiện trạng `ESC:7`; BR-15 chỉ cấm lan cho popup):** Q-13 không chặn, ĐO & GHI ở [DAAN_161]. Các case A dùng Esc rồi quan sát tiếp trên cùng hội thoại — **[DAAN_061], [DAAN_064], [DAAN_069], [DAAN_072], [DAAN_076], [DAAN_080]** — có bước "nếu hệ thống thoát về danh sách đoạn chat → ghi Actual, mở lại hội thoại đang chạy (H-K; riêng [DAAN_064] chạy ở **H-G**) **cùng phiên, không tải lại trang** (GA-07) rồi mới quan sát"; riêng [DAAN_064] thêm nhánh: nếu popup "Huỷ mô tả" / vùng trả lời / nháp **mất sau khi thoát** → ghi Actual, b7–b8 NA, báo Q-13, không kết luận fail (Steps b6); Expected chỉ khẳng định vế modal / popup, **không** khẳng định thoát hay không thoát.
- **Q mới Q-20…Q-31 (12 câu, phát sinh ở Phase 3, đều không chặn — không case nào Chờ vì chúng):** bảng ở §5.5; đã nối vào intake mục "Q bổ sung từ Phase 3 (18/12)". Tổng Q của feature: Q-01…Q-31.
- *(Repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

### 5.3 Rủi ro / lane

- **Lane:** **high-risk** (intake §3: 4 flag + 1 hard gate). Hệ quả: bắt buộc nhóm **e2e phía Zalo** + **exploratory** + **a11y nhẹ** + **confirm scope** (Hồng đã confirm chạy tiếp Phase 2–3 shift-left, giữ nguyên phạm vi — brief §7 mục 1).
- **Hard gate chạm:** `cross-service-e2e` — Gopany FE → BE → hub Zalo → người nhận: kết quả phải khớp **phía Zalo** (mô tả đúng ảnh, tin trước cụm, trích dẫn + mention, thứ tự nhiều tin, retry từng phần). Không chạm `security-test` (theo dõi Q-11), `multi-tenant-isolation`, auth / payment.
- **Flag khác:** `data-integrity` (không phải hard gate: mô tả gán nhầm / mất khi chuyển ảnh, Lưu, Hủy, xóa; gửi trùng / mất ND; cắt 2000 bytes sai), `regression-scope` (đổi hành vi mặc định Ctrl+V), `flaky-risk` (upload tới 25 ảnh; thứ tự tin; overlay + Esc + focus; hover icon; gửi hai lần nhanh).

**Quyết định — tách "ĐÃ CHỐT" và "CẦN Hồng quyết (chưa chốt)"** (nguồn: brief `OUTLINE-1712/_brief-orchestrator.md` §7–§8; review `REVIEW-CR-DAN-ANH-SOAN-TIN.md` loop 0 = pass 94; cập nhật 18/12):

*ĐÃ CHỐT (Hồng):*
- 17/12: gate high-risk → **shift-left Phase 2–3**, giữ hard gate `cross-service-e2e`, không thu hẹp phạm vi; **duyệt GA-01…GA-08**; Z03 thuộc **đợt 3**.
- 18/12: khi chấm review, **AC chỉ có case Chờ Q không tính vào phần thiếu** acCoverage (quy tắc HB-064).
- 20/11: vế BR / bảng quy tắc không có AC riêng → **nhóm A**, Expected khẳng định đúng chữ tài liệu; nhóm B chỉ cho phần phụ thuộc Q / chỉ đo được.
- Cách hiểu D2-1, D2-3, D4-1 của debate /qa-flow cũ (§3.6).
- **21/12 — D2-2 (bản thu hẹp): ĐÃ CHỐT (Hồng 21/12) giữ thu hẹp.** Vế "người được nhắc tên nhận thông báo kể cả khi tắt" (`G008:228` / `:304`, browser push Gopany) không áp phía app Zalo; phía app Zalo chỉ ghi Actual ở [DAAN_095] [DAAN_108] [DAAN_109], khác kỳ vọng → báo BA. Không đổi acCoverage.
- Không sửa case của feature cũ bị ảnh hưởng (CUMA_66–68, CR-004, Z08…): chỉ ghi ở §8.

*Mặc định đang áp (orchestrator / planner đặt, Hồng chưa xác nhận — có thể đảo):* ranh giới 5 MB = IMG-S47 4.700.000 byte / IMG-S53 5.300.000 byte (bỏ 4,9 / 5,0 / 5,1 MB vì MB / MiB); UI "theo thiết kế" (Figma node 35-2 chưa mở) → `Chờ Figma / CX review`, không tính phủ; giao thoa Z08 chỉ ĐO & GHI đến khi BA trả lời Q-17; giữ DAAN phủ AC-38 / 39 / 43 dù CUMA_66–68 trùng; Entry các case ND-20 / ND-30 phụ thuộc smoke `TC-CR004-56`.

*CẦN Hồng quyết (chưa chốt) — không biến thành quyết định.* **Hồng 21/12: các mục 1–6 dưới đây giữ mặc định đang áp, gửi BA** — "giữ mặc định" ≠ BA đã trả lời: nhãn vẫn là "mặc định đang áp", Q vẫn mở. Mục 7 (D2-2) đã chốt, xem "ĐÃ CHỐT" ở trên.
1. **GA-09** (sau gửi: khu vực đính kèm ẩn, ô soạn trống, trạng thái trả lời kết thúc) — **CHƯA DUYỆT**. Hiện không case nào dùng làm căn cứ Expected; sau gửi chỉ ĐO & GHI ([DAAN_169], [DAAN_176], [DAAN_177]), trừ "trạng thái trả lời kết thúc" có chữ `ZDA:134`.
2. **[DAAN_090] — AC-23, chữ ô soạn khi chuyển hội thoại:** TP bản đầu ghi "ĐO (Q-11)"; **case đang khẳng định theo `ZDA:238`** ("Quay lại A hiển thị đúng nội dung, ảnh và mô tả chưa gửi của A"), **chờ Hồng** — giữ khẳng định, hay tách bước 6–7 sang nhóm B ĐO & GHI. (Mọi chỗ TP còn ghi "ĐO" cho vế này đã sửa thành câu trên; không tự quyết.)
3. **[DAAN_181] — tin gốc TG-K2 bị thu hồi khi đang soạn trả lời có ảnh** (Q-29 vế ii): TP xếp ĐO & GHI (nhóm B); `G009:234` BR06 đã nói "trích dẫn → 'Tin nhắn đã thu hồi', ô reply đóng lại" → có tách vế G009 thành 1 case nhóm A hay giữ ĐO & GHI.
4. **SF-1 — Q-10 có là Q "chặn nhóm" không.** TP bản đầu tự mâu thuẫn (`TP:346` giữ mức intake "Không chặn" vs `TP:293` / `:353` xếp chặn nhóm). **Mặc định orchestrator (đã áp trong TP này, báo Hồng, có thể đảo):** Q-10 **"Không chặn" toàn cục** theo `INTAKE:211`; **chặn cục bộ [DAAN_137], [DAAN_138]** (Expected `Chờ Q-10`, "KHÔNG tính phủ"); nhánh ảnh đơn [DAAN_135], [DAAN_136] khẳng định. **CẦN Hồng quyết (chưa chốt):** (a) nâng Q-10 thành **chặn nhóm** (sửa intake §8 `:211` / `:220` thành 6 chặn nhóm), hoặc (b) giữ intake và **chuyển vế "lỗi trong cụm" của [DAAN_137], [DAAN_138] sang ĐO & GHI nhóm B** (không tính phủ). Không đổi acCoverage; E2E-6 vẫn phủ bởi [DAAN_135], [DAAN_136].
5. **SF-2 — gộp hay giữ cụm gần trùng:** [DAAN_058] / [DAAN_059] / [DAAN_061] (AC-10[1][2][3] chỉ khác cách đóng Hủy / vùng tối / Esc) và [DAAN_075] / [DAAN_076] (cùng "xóa hết mô tả đã lưu rồi đóng"). Reviewer gợi ý gộp (−3 case); **mặc định orchestrator: GIỮ tách** (không đổi ID; lý do: lớp overlay nhiều lớp) — **chờ Hồng** gộp hay giữ.
6. **[DAAN_140] — ngoài phạm vi (`ZDA:58`):** case kiểm số liệu cũ G003 (5 ảnh × 5 MB, 25 MB) ở luồng icon Gửi hình ảnh, toàn bộ Chờ Q-02. **Mặc định: giữ nhóm A** (chuyển sang B làm dịch ID cả dải sau nó) — **chờ Hồng** giữ A hay chuyển B (ĐO & GHI, Q-02).
7. ~~**D2-2 — xác nhận thu hẹp** (review loop 1 SF-7)~~ — **ĐÃ CHỐT (Hồng 21/12): giữ thu hẹp** — chỉ ghi Actual phía app Zalo ở [DAAN_095] [DAAN_108] [DAAN_109], khác → báo BA. Không còn là điểm chờ quyết; không đổi acCoverage.

**Case E2E bắt buộc phía Zalo (hard gate):**

Bảng dưới dùng **ID file gộp thực** (đối chiếu: ID-MAP "Case E2E bắt buộc → ID mới" và file case mục "Case E2E bắt buộc"; review loop 0 xác nhận mọi case có quan sát hai phía). Cột "Part" cũ (P1…P6) bỏ — chỉ còn giá trị lịch sử.

| # | Nội dung | Case (ID thực) | Người quan sát |
| --- | --- | --- | --- |
| E2E-1 | §5.3 10 hàng: ảnh / mô tả / tin trước cụm đúng như bảng §3.4 | **[DAAN_093] [DAAN_094] [DAAN_096] [DAAN_097] [DAAN_099]–[DAAN_104]** (hàng 1–10; [DAAN_095] là hàng nhóm của E2E-2; biên 2 ảnh [DAAN_105]) | K (H-K) |
| E2E-2 | Mention trong nhóm (AC-31 nhóm, AC-37): đúng M1, M2, **một lần**, không nhân theo số ảnh (thông báo nhắc tên phía app Zalo **chỉ ghi Actual**, không khẳng định — D2-2 ĐÃ CHỐT Hồng 21/12) | **[DAAN_095] [DAAN_108]** | M1, M2 (H-G) |
| E2E-3 | §5.4 4 hàng + AC-42: trích dẫn + nội dung / mention **trước** ảnh, trích dẫn không gắn ảnh | **[DAAN_114]–[DAAN_128]** | K, M1 |
| E2E-4 | Thứ tự **nội dung trước ảnh / cụm** (BR-22) + nội dung dài ND-30 tách 2 tin rồi cụm | **[DAAN_129]–[DAAN_132]** (+ [DAAN_133], [DAAN_134] Chờ Q-04) | K |
| E2E-5 | 25 ảnh (AC-25): đủ 25 ảnh đúng thứ tự IMG-01…25; hiển thị cụm 25 ảnh **Chờ Q-01** | **[DAAN_023]** (khẳng định) + **[DAAN_107]** (hiển thị cụm 25 ảnh, Chờ Q-01) — **cùng đặt ở file gộp, không còn mâu thuẫn P1 / P4** | K |
| E2E-6 | Gửi lại (AC-43): chỉ phần lỗi gửi lại, **không trùng** phần đã thành công; đúng mô tả | **[DAAN_135] [DAAN_136]** (+ [DAAN_137], [DAAN_138] Chờ Q-10) | K, M1 |
| E2E-7 | Mô tả đúng ảnh phía Zalo (AC-35, AC-36): MT-A trên IMG-01, MT-C trên IMG-03, IMG-02 không dải | **[DAAN_101] [DAAN_102]** (AC-35; AC-36 = [DAAN_103] [DAAN_104]) | K |
| E2E-8 | **Số tin** thực tế của cụm phía Zalo (Q-01) — ĐO & GHI, không kết luận | **[DAAN_168]** (nhóm B) | K |

**Rủi ro chính và cách xử lý trong plan:**

| Rủi ro | Xử lý |
| --- | --- |
| R-1 Gán nhầm / mất mô tả (BR-06, BR-13, AC-08, AC-15) | Ma trận A/B/C với **MT khác nhau từng ảnh** (`MT-A-01`/`MT-B-02`/`MT-C-03` và bản sửa `-sua`); kiểm sau Lưu / Huỷ / xóa / gửi (cả phía Zalo) |
| R-2 Thứ tự gửi / trùng / mất (BR-22, AC-28, AC-43) | Nhấn Gửi 2 lần nhanh (EX-2), Offline giữa chừng, 25 ảnh; quan sát phía Zalo |
| R-3 Lớp tương tác / Esc (BR-14/15, AC-46, Q-13) | Case + EX-1; Esc đóng modal không popup **ĐO** việc có thoát đoạn chat không (Q-13, X-R7) |
| R-4 Đếm bytes (BR-08, Q-05) | GA-02: ASCII SB-* khẳng định; VN-1100 phân biệt 3 cách hiểu, **Chờ Q-05** |
| R-5 Trùng CUMA_66–68 (reply + cụm, nhóm chỉ mention, gửi lại) | DAAN là nguồn chính cho hành vi gửi (intake §11 mục 1); Note ghi "tham chiếu CUMA_66–68"; không sửa CUMA |
| R-6 Hồi quy popup Gửi Media / Ctrl+V văn bản (X-R1, X-R3) | P6 |
| R-7 Rò nháp giữa nhân viên (Q-11) | 1 case ĐO với NS-B dùng chung P-A; nếu nháp lưu server → nâng `security-test` |
| R-8 "Theo thiết kế" không kiểm pixel (GA-08) | Chỉ kiểm **có / không có** thành phần + chữ; kích thước / màu / khoảng cách `Chờ Figma / CX review` |
| R-9 Tin gửi thật không khôi phục | §3.5 mục 3 |
| R-10 Hai hội thoại cùng tên "Vũ Kim Ngân" (H-K / H-KB / H-KC) nhầm TK | Precondition ghi TK; ảnh chụp có tên TK |
| R-11 Ranh giới 5 MB (MB vs MiB) | IMG-S47 / IMG-S53 (§3.2) |

### 5.4 Charter exploratory + perf-smoke — viết thành case nhóm B ([DAAN_191]–[DAAN_197], [DAAN_201])

| Mã | Nội dung | Case thuộc |
| --- | --- | --- |
| EX-1 | Esc nhiều lần, Tab / Shift+Tab, click xuyên lớp giữa modal ↔ popup ↔ hội thoại (đóng / mở liên tục, click vùng tối) — modal / popup không kẹt, không đóng nhầm hội thoại | [DAAN_191] |
| EX-2 | Nhấn **Gửi hai lần nhanh** (Enter + click) với ND-1 + 3 ảnh có MT: không gửi trùng, không mất mô tả (quay màn hình + phía Zalo) | [DAAN_192] |
| EX-3 | Ctrl+V nhiều loại clipboard: ảnh + chữ (Word / trang web), nhiều file, ảnh chụp màn hình (IMG-30), file không ảnh — ghi nhận (Q-09 i, ii). **Thực tế thu hẹp còn tệp không phải ảnh = [DAAN_193] (Q-30)**; ảnh + chữ / nhiều file / chụp màn hình đã có ở [DAAN_150] / [DAAN_148] / [DAAN_002] | [DAAN_193] |
| EX-4 | 25 ảnh + **chuyển hội thoại** giữa lúc đang gửi (Gửi rồi click ngay H-K2): ảnh vẫn đến đúng H-K, nháp H-K2 sạch | [DAAN_201] (cuối vòng) |
| EX-5 | Chuyển ảnh liên tục trong modal với 25 ảnh (thumbnail + nút), mở / đóng modal dồn dập: mô tả không lẫn ảnh | [DAAN_194] |
| PS-1 | Dán 25 ảnh liên tiếp + mở modal chuyển qua cả 25 ảnh: UI không treo; ghi thời gian | [DAAN_195] |
| PS-2 | Gửi 25 ảnh (IMG-01…25): thời gian từ Gửi đến khi đủ phía Zalo; UI vẫn gõ / chuyển được; ghi thời gian | [DAAN_197] |
| PS-3 | Dán 5 ảnh IMG-S47 (4,7 MB): thời gian thumbnail hiện; ghi thời gian | [DAAN_196] |

### 5.5 Câu hỏi (Q của intake + Q mới) và GA

**Q-01…Q-17 giữ nguyên số và mức của intake §8** (5 chặn nhóm Q-01…Q-05; 12 không chặn gồm **Q-10 "Không chặn" `INTAKE:211`**; 0 chặn toàn cục). **Q-10 chặn cục bộ [DAAN_137], [DAAN_138]** (Expected `Chờ Q-10`) — không phải Q chặn nhóm thứ 6; nâng lên chặn nhóm hay chuyển vế đó sang ĐO & GHI là điểm **CẦN Hồng quyết** (§5.3 mục 4). Q-18…Q-31 nối tiếp, **không chặn**; **đã nối vào intake** mục "Q bổ sung từ Phase 3 (18/12)" (Q-18, Q-19 do planner đề xuất ở TP, Q-20…Q-31 do writer phát sinh khi viết case; planner không sửa intake):

| Q | Mức | Câu hỏi | Tài liệu đang ghi | Ảnh hưởng tới test |
| --- | --- | --- | --- | --- |
| **Q-18** (mới) | Không chặn | **Sau khi Gửi thành công** (và sau gửi lỗi một phần), khu vực ảnh đính kèm, thumbnail, mô tả đã lưu và ô soạn ở trạng thái nào: đã xóa sạch / phần lỗi còn trong nháp / phần lỗi hiển thị ở khung chat để Thử lại? | `ZDA:134` chỉ nói "trạng thái trả lời kết thúc"; BR-18 chỉ nói bản nháp **chưa gửi**; AC-43 "thử lại theo cơ chế hiện tại" | Bước quan sát sau gửi ở case P4 / P5 và case ĐO [DAAN_169], [DAAN_176], [DAAN_177]. **Không dùng làm Expected** (GA-09 chưa duyệt) |
| **Q-19** (mới) | Không chặn | **Mô tả dài** (tới 2000 bytes, nhiều dòng) hiển thị sau gửi thế nào: bên dưới ảnh trong khung 1 ảnh (§6.6) và trên **dải tối** của ảnh trong cụm (§6.5) — hiển thị nguyên văn, cắt, cuộn hay "Xem thêm"? Zalo phía nhận có cắt caption không (trùng một phần Q-05) | `ZDA:197`, `ZDA:207` không nêu giới hạn hiển thị | 2 case ĐO: [DAAN_170] (ảnh đơn, SB-2000 / MT-ML), [DAAN_171] (cụm) |
| **Q-20** (mới) | Không chặn | Ctrl+V ảnh khi focus **không nằm trong ô soạn tin** (đã click khung tin nhắn / ô tìm kiếm hội thoại): bỏ qua, vẫn thêm vào khu vực ảnh, hay khác? (gửi BA cùng Q-09) | BR-01 / AC-01 chỉ nói "tại ô soạn tin" | ĐO & GHI [DAAN_153] |
| **Q-21** (mới) | Không chặn | Ảnh **đã có mô tả**: mở modal chưa sửa, hoặc sửa rồi đưa về đúng giá trị đã lưu — nút Lưu disable hay enable? (cùng Q-14) | `ZDA:166` chỉ nêu ảnh chưa có mô tả / xóa hết; BR-11 `ZDA:88` | ĐO & GHI [DAAN_158]; liên quan [DAAN_073] |
| **Q-22** (mới) | Không chặn | Khoảng trắng đầu / cuối mô tả có bị cắt khi Lưu / gửi; dải 8 ký tự tính cả khoảng trắng đầu? (cùng Q-14) | `ZDA:85`, `ZDA:87` | ĐO & GHI [DAAN_156] |
| **Q-23** (mới) | Không chặn | Modal Nhập mô tả có **icon đóng (X)** không — §6.2 không liệt kê, nhưng BR-11, BR-12, AC-10[3], AC-13 nói "đóng modal"; không có icon → bước dùng (X) ghi NA (cùng Q-13) | `ZDA:160-168`, `ZDA:88-89`, `ZDA:225`, `ZDA:228` | [DAAN_060], [DAAN_069], [DAAN_076], [DAAN_080], [DAAN_167] |
| **Q-24** (mới) | Không chặn | Popup Huỷ mô tả đang mở, **click ra ngoài popup** (vùng tối phía sau): đóng như Quay lại, giữ nguyên, hay khác? (cùng Q-13) | AC-46[1] `ZDA:261` chỉ nêu click vùng ảnh / thumbnail / Lưu | [DAAN_085] |
| **Q-25** (mới) | Không chặn | Nhấn chuột trong trường mô tả rồi **nhả trên vùng tối** (bôi chọn chữ kéo ra ngoài) có tính là "click vùng tối" không? (cùng Q-13) | BR-15 `ZDA:92`, §6.2 `ZDA:168` | ĐO & GHI [DAAN_162] |
| **Q-26** (mới) | Không chặn | Sau Lưu / đóng Modal Nhập mô tả focus trả về đâu; Enter ngay sau đó có gửi không? (cùng Q-15) | AC-45 `ZDA:260` chỉ ghi "modal đã đóng" | ĐO & GHI [DAAN_174] |
| **Q-27** (mới) | Không chặn | Nhấn Gửi / Enter khi ảnh vừa dán **chưa tải xong** (mạng chậm): khoá nút Gửi, chờ đủ ảnh, hay gửi phần đã sẵn sàng? (cùng Q-10) | BR-22 `ZDA:99` | ĐO & GHI [DAAN_175] |
| **Q-28** (mới) | Không chặn | Tin trả lời dài bị tự tách: trích dẫn (và mention tự động) nằm ở phần đầu, cuối hay mọi phần; người được nhắc nhận mấy thông báo? (cùng Q-04) | BR-22 `ZDA:99`; CR-004 / G003 / G009 không nói | ĐO & GHI [DAAN_179]; liên quan [DAAN_132] (chỉ khẳng định trích dẫn nằm trên tin văn bản) |
| **Q-29** (mới) | Không chặn | Trạng thái trả lời bị đổi không do user đóng khi đã có ảnh: (i) đổi sang trả lời tin khác; (ii) tin gốc bị thu hồi lúc soạn (`G009:234` BR06): ảnh / mô tả / nội dung có giữ; gửi là tin trả lời hay thông thường? (cùng Q-07) | `ZDA:134` "giữ nguyên logic hiện tại" | ĐO & GHI [DAAN_180], [DAAN_181]; vế (ii) **CẦN Hồng quyết** có tách case A (§5.3 mục 3) |
| **Q-30** (mới) | Không chặn | Ctrl+V **tệp không phải ảnh** (PDF, video, âm thanh) hoặc lẫn ảnh + tệp: bỏ qua, mở popup Gửi Media như trước CR, báo lỗi, hay chèn tên file? (cùng Q-09) | `ZDA:59` chỉ nói "Không bổ sung dán video, âm thanh, tệp tin" | ĐO & GHI [DAAN_193] |
| **Q-31** (mới) | Không chặn | Nội dung có **URL** gửi kèm 1 ảnh không mô tả: card xem trước link (G015) có hiện trong tin ảnh không; khi soạn card và khu vực ảnh bố trí thế nào? (cùng Q-04) | BR-20 `ZDA:97` | ĐO & GHI [DAAN_183] |

Gửi BA gộp: Q-20 + Q-30 cùng Q-09; Q-21, Q-22 cùng Q-14; Q-23…Q-25 cùng Q-13; Q-26 cùng Q-15; Q-27 cùng Q-10; Q-28, Q-31 cùng Q-04; Q-29 cùng Q-07. Mã tạm → chính thức: bảng "Mã Q tạm → chính thức" ở ID-MAP.

**Q chặn nhóm → nhóm case Chờ (không tính phủ), số thực 11 case:** Q-01 [DAAN_107] (cụm 25 ảnh hiển thị phía Zalo; số tin ĐO ở [DAAN_168]) · Q-02 [DAAN_024], [DAAN_140] (25 × IMG-S47 / giới hạn G003 ở luồng icon) · Q-03 [DAAN_027], [DAAN_028] (AC-29: thumbnail có xuất hiện / thông báo lỗi / chiếm chỗ trong 25 / định dạng được dán) · Q-04 [DAAN_133], [DAAN_134] (1 ảnh không MT + ND-30 / ND-20) · Q-05 [DAAN_047], [DAAN_048] (VN-1100 `ệ`, SB-1999 + xuống dòng) · **Q-10 [DAAN_137], [DAAN_138] — chặn cục bộ, Q-10 vẫn "Không chặn" toàn cục** (lỗi một ảnh trong cụm: hiển thị, nút Thử lại, vị trí). **Q-14** (MT-ML, nút chuyển ảnh, chữ "chỉ nên"…) là ĐO & GHI nhóm B / Expected chép nguyên văn — **không Chờ**. Không Q nào chặn toàn cục → **không đánh Chờ hàng loạt**.

**GA đề xuất mới — ĐỀ XUẤT, CHƯA DUYỆT (không làm căn cứ Expected):**

| GA | Cho Q | Đề xuất | Dùng thế nào |
| --- | --- | --- | --- |
| GA-09 (ĐỀ XUẤT — CHƯA DUYỆT) | Q-18 | Sau gửi thành công, khu vực ảnh đính kèm **ẩn**, ô soạn **trống**, trạng thái trả lời đã kết thúc (phần reply có chữ `ZDA:134`) | Writer **không** viết Expected theo GA-09: bước quan sát sau gửi ghi "ĐO & GHI: khu vực đính kèm / ô soạn sau gửi" (nhóm B, Note "KHÔNG tính phủ"), trừ phần "trạng thái trả lời kết thúc" (có chữ tài liệu) |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/CR-DAN-ANH-SOAN-TIN.md` (file gộp sau Phase 3); part làm nguồn ở `wiki/qa/test-cases/_parts-CR-DAN-ANH-SOAN-TIN/CR-DAN-ANH-SOAN-TIN-P1.md` … `-P6.md` (+ `ID-MAP.md` khi gộp)
- Intake: `wiki/qa/intake/INTAKE-CR-DAN-ANH-SOAN-TIN.md` (bảng mã §2, Q-01…Q-17 §8, GA-01…GA-08 §9, ảnh hưởng chéo §11) — **không sửa**; Q-18, Q-19, GA-09 ở TP này
- Phân tích cũ (chỉ đọc): `wiki/qa/features/CR-DAN-ANH-SOAN-TIN/01-requirement-analysis.md`, `02-alignment-summary.md`, `cau-hoi-gui-BA.md`
- Review: `wiki/qa/reviews/REVIEW-CR-DAN-ANH-SOAN-TIN.md` (Phase 8, loop 0: pass 94.00, 0 must-fix, 4 should-fix, 12 nit)
- Test runs: `wiki/qa/test-runs/CR-DAN-ANH-SOAN-TIN_*.md` (chưa có — chưa chạy)
- FEAT: không có (brief §1) — không tick §4.4

## 7. Chia part cho writer

**Số case thực (đồng bộ 18/12 sau Phase 3 + gộp + review loop 0): 201 case = nhóm A 147 + nhóm B 54** (Chờ 11 — §5.2), thay cho ước ban đầu **~261** (khoảng 235–290; intake ước ~275). **Lý do chênh ~60 case:** mỗi writer viết gọn hơn ước của TP (P1 36 so với ~49, P2 34 / ~52, P3 37 / ~43, P4 34 / ~50, P5 31 / ~41; chỉ P6 29 > ~26), **không phải do gộp hay bỏ** (ID-MAP: bỏ 0, chuyển nhóm 0, case mới 0) và **không sót vế** — review loop 0 (`REVIEW-CR-DAN-ANH-SOAN-TIN.md` §3a) đối chiếu từng vế TP §7 với ma trận: mọi BR 22/22, AC 46/46, §6.1–§6.6, §8, X-R, EX, PS, a11y ≤ 5, perf ≤ 3, security nhẹ đều có case; các vế gộp vào case chức năng ([DAAN_031], [DAAN_033], [DAAN_057]; Q-05 gộp SB-1999 + xuống dòng / `ệ` vào [DAAN_048]) giữ đủ Expected. Chỉ hai vế mỏng, không phải sót: BR-03 vế "khi gửi kiểm ≤ 25" không dựng được qua UI (ma trận ghi "Phủ một phần"), AC-29 vế định dạng Chờ Q-03.

*Lịch sử (kế hoạch ban đầu):* tổng ước ~260, chia **6 part**, mỗi part trần ~55, theo cụm BR/AC và bản chất dữ liệu. **Mỗi writer chỉ viết part của mình**; chạm AC thuộc part khác thì tham chiếu, không viết lại. Ký hiệu: **A** = nhóm A (requirement), **B** = nhóm B (QA bổ sung). Sau Phase 3 orchestrator đã gộp part vào file chính, đánh số lại liên tục + `ID-MAP.md`; **dải ID part (cột "Dải ID dành riêng") chỉ còn giá trị lịch sử** — cột "ID thực" là dải trong file gộp. Part đặt ở `wiki/qa/test-cases/_parts-CR-DAN-ANH-SOAN-TIN/` (file part giữ nguyên làm nguồn).

| Part | Phạm vi BR / AC / vế | Seed cần | Ranh giới (không viết) | Dải ID dành riêng (lịch sử) → ID thực | Ước → thực |
| --- | --- | --- | --- | --- | ---: |
| **P1** — Dán ảnh, danh sách đính kèm, giới hạn 25, xóa, ảnh lỗi | **CR-01 · BR-01, BR-03, BR-16, BR-17 · §6.1** (ẩn mặc định, hiện bên dưới ô soạn, 1 hàng cuộn ngang, `{n} ảnh`, hover icon / vẫn hiện trên icon, tooltip nguyên văn **Thêm mô tả** / **Xóa ảnh**, Xóa tất cả là text button, thumbnail theo thứ tự dán) · **AC-01, 02, 19, 20, 21, 22, 24, 25, 26, 27, 28, 29** · BR-02 vế "xóa ảnh không mất mention" · D2-1 (dán giữa đoạn chữ) · Q-09 (i) nhiều file, (ii) ảnh + chữ, (iv) còn 2 chỗ dán 3 file — ĐO | IMG-01…30, IMG-S47 / S53, IMG-F.*, IMG-DUP, ND-1, ND-M; H-K, H-G; §3.4 "25 ảnh / xóa / thứ tự" | Mở modal / mô tả (P2); popup (P3); gửi §5.3 / §5.4 (P4, P5) — **trừ** AC-25 (gửi 25 ảnh, e2e) và AC-28 (gửi sau xóa + dán) thuộc P1; tooltip **Chỉnh sửa mô tả** (P2); dán văn bản (AC-24) chỉ P1, P6 **không** lặp; Q-09 (iii) (P6) | `DAAN_001`–`DAAN_099` → **[DAAN_001]–[DAAN_028] (A 28) + [DAAN_148]–[DAAN_155] (B 8)**; AC-25 hiển thị cụm 25 ảnh thực nằm ở [DAAN_107] (P4) | ~49 → **36** |
| **P2** — Modal Nhập mô tả: mở, chuyển ảnh, nhập, 2000 bytes, Lưu / gỡ, thumbnail | **BR-04…BR-10 · AC-04…09, AC-16[1], AC-18 · §6.2** (tiêu đề, placeholder, thumbnail đánh dấu, nút chuyển ảnh, nút Lưu 5 trạng thái) **· §6.4** · BR-05 vế "đã có mô tả hiện nội dung" · BR-06 vế nút chuyển ảnh · D4-1 · Q-14 (nút chuyển đầu / cuối, `{n} ảnh` khi n = 1) ĐO · tooltip **Chỉnh sửa mô tả** | MT-A…D, MT-A2, MT-B2, MT-8, MT-9, MT-AT, SB-*, VN-1100, MT-VN-SP, MT-ML; IMG-01…03, IMG-10; H-K, H-G | Đóng modal / popup Huỷ mô tả (P3) — kể cả **AC-16[2]**, **AC-17**; gửi (P4, P5) | `DAAN_101`–`DAAN_199` → **[DAAN_029]–[DAAN_057] (A 29) + [DAAN_156]–[DAAN_160] (B 5)** | ~52 → **34** |
| **P3** — Đóng modal, popup Huỷ mô tả, lớp tương tác, a11y | **BR-11…BR-15 · AC-10…15, AC-16[2], AC-17, AC-46 · §6.2 (Hủy, vùng tối) · §6.3** (tiêu đề **Huỷ mô tả**, nội dung nguyên văn "Nội dung mô tả vừa nhập sẽ không được lưu. Bạn có chắc muốn tiếp tục?", 3 điều khiển, hiện giữa màn hình phía trên modal) · BR-11 vế "về đúng giá trị đã lưu" · BR-15 vế "click trường / thumbnail / nút chuyển không đóng modal" · Q-13 (Esc lan xuống chat) ĐO · **a11y ≤ 5** | MT-A, MT-A2, MT-B2, MT-SP; IMG-01…03, IMG-10; H-K | Nhập, 2000 bytes, Lưu (P2); gửi (P4, P5); Esc trong chat khi **không** có modal (X-R7, P6) | `DAAN_201`–`DAAN_299` → **[DAAN_058]–[DAAN_087] (A 30) + [DAAN_161]–[DAAN_167] (B 7, a11y 5 trong đó)** | ~43 → **37** |
| **P4** — Gửi thông thường + hiển thị sau gửi + mention + giữ nội dung + nháp | **BR-02, BR-18, BR-19, BR-20 · §5.3 (10 hàng) · AC-03, 23, 30…37, 44, 45 · §6.5, §6.6** · D2-2 (mention còn là mention), D2-3 (không tự gửi) · biến thể nhóm của các hàng có mention · Q-01 (số tin / 25 ảnh hiển thị — ĐO / Chờ) · Q-11 (nháp 2 nhân viên) ĐO · Q-15 (phím gửi) · Q-19 (mô tả dài) ĐO · bước quan sát sau gửi Q-18 | §3.4 bảng §5.3; ND-1, ND-M, ND-M2; MT-A…D, SB-2000, MT-ML; H-K, H-K2, H-KB, H-G, H-G2; NS-B | §5.4 / reply (P5); nội dung dài + gửi lại (P5); gửi 25 ảnh (P1); 25 ảnh trong cụm hiển thị = 1 case Chờ Q-01 ở **P4** | `DAAN_301`–`DAAN_399` → **[DAAN_088]–[DAAN_113] (A 26) + [DAAN_168]–[DAAN_175] (B 8)** | ~50 → **34** |
| **P5** — Gửi khi đang trả lời, nội dung dài, thứ tự, gửi lại | **BR-21, BR-22 · §5.4 (4 hàng × biến thể) · AC-38…43** · mention tự động (GA-05, Q-07) · tin gốc bị thu hồi (`ZDA:134`, ĐO) · reply tin ảnh (TG-ẢNH) · nội dung dài ND-20 / ND-30 (BR-22 "nội dung dài tự tách"; **Q-04** nhánh 1 ảnh không MT) · lỗi một phần (Offline) + Q-10 · Q-18 (2 case ĐO) · trạng thái gửi kế thừa | §3.4 bảng §5.4; ND-1, ND-M, ND-5, ND-20, ND-30; TG-K1, TG-M1, TG-K2, TG-ẢNH; MT-A, MT-C; H-K, H-G | Gửi thông thường §5.3 (P4); dán / modal (P1–P3) | `DAAN_401`–`DAAN_499` → **[DAAN_114]–[DAAN_138] (A 25) + [DAAN_176]–[DAAN_181] (B 6)**; AC-43 dùng IMG-S47 + IMG-S47-01…03; ND-5 không dùng | ~41 → **31** |
| **P6** — Hồi quy, QA bổ sung, exploratory, perf-smoke | **X-R1** popup Gửi Media từ icon (vẫn popup; đã dán 2 ảnh rồi bấm icon — Q-06 ĐO; Ghi chú không @mention) · **X-R3** dán link / văn bản định dạng (Z08 `ZDD:96`) · **X-R4** reply + mention tự động **không ảnh** · **X-R7** Esc trong chat · **X-R8** §8 ảnh đã gửi trước triển khai (TG-CŨ) · **X-R9** resize + giao thoa Z08 (Q-17 ĐO) · Q-12 (nhóm Chỉ trưởng phó, TK ngắt kết nối, ngắt sau khi dán) · Q-09 (iii) · EX-1…EX-5 · PS-1…PS-3 · 2 case ký tự đặc biệt trong mô tả (mô tả bằng lời) | IMG-01…30, IMG-S47; TG-CŨ; H-K, H-G, H-GR, H-KC; P-C; MT-VN-SP | Không lặp AC của P1–P5; **X-R6 viewer = AC-44 (P4)** nên không có case riêng | `DAAN_501`–`DAAN_599` → **[DAAN_139]–[DAAN_147] (A 9) + [DAAN_182]–[DAAN_201] (B 20)** | ~26 → **29** |
| **Tổng** | | | | | ~261 → **201 (A 147 · B 54)** |

**P6 thực khác kế hoạch (ID-MAP "Việc planner cần sửa TP" mục 10):** X-R6 (trình xem ảnh) = AC-44 → [DAAN_110], [DAAN_111], **không có case hồi quy riêng**; seed **MT-VN-SP không dùng** (§3.3a); EX-3 thu hẹp còn **tệp không phải ảnh = [DAAN_193]** vì ảnh + chữ / nhiều file / chụp màn hình đã có ở [DAAN_150] / [DAAN_148] / [DAAN_002]; P6 thực 29 (> ~26) do tách X-R3 link / văn bản định dạng ([DAAN_141], [DAAN_142]), thêm X-R4 gửi sau Xóa tất cả ([DAAN_144]) và giao thoa link + ảnh ([DAAN_183]).

**Phân bố thực (18/12):** nhóm A **147** · nhóm B **54** (a11y 5 · perf-smoke 3 · security 3 · exploratory + ĐO & GHI + hồi quy / giao thoa còn lại; kế hoạch đầu: A ≈ 215 · B ≈ 46). Case **Chờ Q = 11** (Q-01 ×1 · Q-02 ×2 · Q-03 ×2 · Q-04 ×2 · Q-05 ×2 · Q-10 ×2; Q-14 ĐO không tính Chờ; kế hoạch đầu ≈ 18). Case **ĐO & GHI** (Q-06, 07-sai-lệch, 08, 09, 11, 12, 13, 14, 17, 18, 19): không kết luận fail, "KHÔNG tính phủ".

**Quy ước cho mọi writer (bài học brief §8):** (1) case nhắc `GA-nn` ở Expected / Note → Trace có `GA-nn` đó; GA-09 **không** được dùng; (2) vế tài liệu đã khẳng định (vd 1 ảnh có MT + ND → ND tin riêng trước ảnh) **không** nằm trong ĐO & GHI; (3) mỗi case nhóm A có `Evidence:` ở Note; nhóm B có `Ưu tiên` + "Loại: QA bổ sung"; (4) Expected đánh số theo bước của Steps; cột Error Code để trống; (5) thông báo "Bạn chỉ nên gửi tối đa 25 ảnh/ lần" và popup **Huỷ mô tả** viết **nguyên văn** (kể cả chữ "chỉ nên" — Q-14); (6) mọi tên / chuỗi / số trong Expected lấy **đúng** từ §3; (7) quan sát đồng thời hai phía cho e2e, không chuyển tab tuần tự; (8) case có tiền điều kiện state → tự dựng + tự khôi phục (§3.5); (9) case Trace ghi BR hoặc mục UI; với vế không có AC → nhóm A theo quyết định 20/11.

## 8. Ảnh hưởng chéo (brief §3) — CHỈ báo, không sửa file khác

| # | Đối tượng | Vị trí | Ảnh hưởng | Đề xuất |
| --- | --- | --- | --- | --- |
| 1 | `wiki/qa/test-cases/CR-CUM-ANH.md` — **CUMA_66, CUMA_67, CUMA_68** (reply + cụm; nhóm chỉ mention tự động; gửi lại phần lỗi) | `:118`, `:119`, `:120`; frontmatter `:6`; tiêu đề nhóm `:117`; tổng hợp X-R2 `:581`; `:782` | Nội dung ZDA = bản (3) → 3 case **vẫn đúng**, nhưng **trùng kịch bản** với AC-38 / 39 / 43 của DAAN (P5) và trích dẫn `CRDA:` (lệch −4 BR / −13 AC so với `ZDA:`). CUMA_68 `Chờ` cùng câu với **Q-10** DAAN | Không sửa CUMA. DAAN giữ phủ (quyết định intake §11); Note "tham chiếu CUMA_66–68" để reviewer không tính trùng. Hỏi BA Q-10 **một lần cho cả hai** |
| 2 | `wiki/qa/test-cases/CRNR-DINH-DANG-SOAN-TIN.md` (Z08, đợt 1) | `:320` "Không có vùng trả lời / ảnh đính kèm trong vùng soạn"; `ZDD:84` BR-15 bố cục (không chồng lấp), `ZDD:87` BR-04 (reset mở rộng, giữ nội dung + định dạng), `ZDD:96` BR-13 (mỗi lần dán một bước hoàn tác) | Case Z08 **loại trừ** khu vực ảnh đính kèm / vùng trả lời → **không ai phủ giao thoa** (khu vực ảnh khi vùng soạn mở rộng ~2/3; định dạng + caption 1 ảnh; undo sau dán ảnh) | Q-17 gửi BA; DAAN chỉ ĐO & GHI (P6). Nếu BA trả lời → bổ sung case ở feature phù hợp (việc riêng, không thuộc run) |
| 3 | `wiki/qa/test-cases/CR-004.md` | `TC-CR004-02` `:87`, `TC-CR004-56` `:150` (smoke 2.000 qua hub) | BR-22 "nội dung dài tự tách" kế thừa mốc 2.000; DAAN P5 dựa vào smoke CR-004. Không case CR-004 bị lật | **Entry** P5 phụ thuộc `TC-CR004-56` pass (§3.5 mục 5). Hỏi BA Q-04 |
| 4 | `tailieu/G003 - Chat.md` | `G003:94`, `:268-269`, `:301` | BR05 / E05 "tổng ≤ 25 MB, 5 ảnh × 5 MB" **chưa cập nhật** theo ZDA (bỏ tổng, 25 ảnh); spec lỗi thời, không phải case | Q-02, GA-04; hồi quy X-R1 (icon vẫn popup + còn chặn?) |
| 5 | `tailieu/G036 - Giao diện khung hội thoại.md` | `G036:314` OOS01 "vẫn hiện từng ảnh" | Đã bị CRCA (cụm ảnh v1.1) lật; DAAN không viết case khẳng định OOS01 | Đ-03 intake; Q-01 |
| 6 | `wiki/qa/test-cases/CRNR-TRINH-XEM-ANH.md` (trình xem ảnh) | — | Ảnh gửi từ luồng dán mở viewer theo logic hiện tại (AC-44) → **không lật** case viewer | Chỉ ghi nhận |
| 7 | **Z13 `ZDL:35`** / `wiki/qa/test-cases/CR-DUNG-LUONG-GUI-TEP.md` | `ZDL:35`; grep "dán / Ctrl+V" trong file case Z13: **0 dòng** | Z13 nói rõ không áp dụng giới hạn mới cho dán ảnh → DAAN **không** viết case 25 / 30 MB; case Z13 không phủ dán ảnh → **đúng** | Không làm gì |
| 8 | **Z01 responsive / Z04 không gian** (`ZRP:94`, `:120`; `ZKG:71`) — **cùng đợt 3, chưa có case** | — | Dải thumbnail cuộn ngang, modal, popup khi thu hẹp cửa sổ chưa ai phủ | X-R9 (P6); phối hợp khi Z01 / Z04 có case để tránh trùng |
| 9 | **Z07 phó nhóm** (`ZPN:257` AC-10) — cùng đợt 3 | — | Seed H-GR dùng cùng mức quyền; **không** phụ thuộc case Z07 | Q-12 |
| 10 | `wiki/qa/features/CR-DAN-ANH-SOAN-TIN/cau-hoi-gui-BA.md` (gửi 21/10, chưa có trả lời) | cột "Q cũ" intake §8 | Số Q đã đổi; Q-01 cũ đóng từ v1.0.1; Q-17 (Z08) + Q-18 + Q-19 là **mới** | Orchestrator gửi bảng Q mới (17 + 2) cho BA Thảo |
| 11 | `wiki/QA_COVERAGE_MATRIX.md` | grep `DAAN` / `CR-DAN-ANH` | Chưa có dòng feature | Việc của qa-wiki-logger |
| 12 | `NR-DOI-TEN-NHANH.md`, `NR-THONG-TIN-TK-NHOM-CHUNG.md`, `CR-TIN-GHIM-LIEN-KET.md` | grep "Ctrl+V" | Chỉ dán **văn bản** (đổi tên, ô tìm, popup tin ghim) — không liên quan | Không làm gì |

## 9. Điểm cần Hồng quyết (cập nhật 18/12 sau Phase 3 + review loop 0)

> Các điểm **CẦN Hồng quyết (chưa chốt)** mới nhất ở **§5.3** (GA-09, [DAAN_090], [DAAN_181], SF-1 Q-10, SF-2, [DAAN_140]; Hồng 21/12: giữ mặc định đang áp, gửi BA; D2-2 đã chốt). Danh sách dưới là bản gốc trước Phase 3, giữ để truy vết; mục 2, 3 đã hoàn thành.

1. **GA-09** (sau gửi, khu vực đính kèm ẩn + ô soạn trống) — duyệt / không. Đang để ĐO & GHI nên không chặn.
2. ~~**Q-18, Q-19** (mới, không chặn)~~ — **đã xong:** nối vào intake mục "Q bổ sung từ Phase 3 (18/12)" cùng Q-20…Q-31; còn việc gửi BA.
3. ~~**Chia 6 part (~261 case)**~~ — **đã xong:** viết 6 part, gộp 201 case (A 147 · B 54), ID `[DAAN_001]`…`[DAAN_201]` (§7).
4. **Giữ DAAN phủ AC-38 / 39 / 43 dù CUMA_66–68 trùng** (intake §11 đã đề xuất) — xác nhận để reviewer không tính trùng.
5. **Đổi ảnh ranh giới 4,9 / 5,0 / 5,1 MB (intake) → IMG-S47 4.700.000 byte / IMG-S53 5.300.000 byte** vì MB vs MiB — chấp nhận.
6. **Entry P5 phụ thuộc smoke `TC-CR004-56`** (2.000 ký tự qua hub) — chấp nhận làm tiền đề.
7. **Ghi nhận khoảng trống giao thoa Z08** (CRNR-DINH-DANG-SOAN-TIN loại trừ khu vực ảnh) — chờ BA Q-17; hiện chỉ ĐO & GHI.
8. Chưa có quyền **Figma node 35-2** (GA-08): case UI "theo thiết kế" `Chờ Figma / CX review`, không tính phủ.

## Lịch sử cập nhật

| Ngày | Ai | Thay đổi |
| --- | --- | --- |
| 2026-12-18 | AI (qa-test-planner) — run Outline 17/12, đợt 3, Z03 | Tạo TP theo intake 17/12: 22 BR / 46 AC / 17 Q (+ Q-18, Q-19 mới) / GA-01…08 đã duyệt (+ GA-09 ĐỀ XUẤT); seed cụ thể (NS, 3 TK Zalo, 4 người nhận, 7 hội thoại, ảnh, chuỗi bytes / ký tự / nội dung dài đã tính tay), bảng kỳ vọng §5.3 / §5.4 / 25 ảnh, chia 6 part (~261 case). Chưa chạy script (không có công cụ chạy lệnh — số liệu tính tay, đối chiếu lại ở Phase 3). Chưa commit |
| 2026-12-18 | AI (qa-test-planner) — đồng bộ sau gộp + review loop 0 | Đồng bộ TP với file case gộp 201 case (A 147 · B 54, Chờ 11): làm đủ 12 mục "Planner TP" của ID-MAP; §7 / §5.3 bảng E2E dùng ID thực; số Chờ theo Q (Q-01…Q-05, Q-10); Q-20…Q-31; SF-1 Q-10 = Không chặn toàn cục + chặn cục bộ [DAAN_137][DAAN_138]; công cụ + Notepad++ / Console, ND-5 dự phòng; thứ tự gửi thật [093]–[138] / không gửi [029]–[092] + [156]–[167]; D2-2 thu hẹp (push của Gopany, phía app Zalo chỉ ghi Actual); Q-13 (Esc thoát đoạn chat); §5.3 tách ĐÃ CHỐT vs CẦN Hồng quyết. Không sửa case / intake / review / ID-MAP; không git |
| 2026-12-18 | AI (qa-test-planner) — dọn sau re-review loop 1 | SF-5: D2-2 (§3.6) vế "ghi Actual thông báo phía app Zalo" chỉ áp [095][108][109]. SF-7: tách D2-2 khỏi "ĐÃ CHỐT (Hồng)" (bản thu hẹp 18/12 do orchestrator, không phải quyết định Hồng) → "Mặc định đang áp" + "CẦN Hồng quyết" mục 7; sửa tiêu đề §3.6. N-13: §3 Env + Seed ([010][033] thu hẹp có điều kiện, ghi `window.innerWidth`) khớp Steps. N-14: E2E-6 người quan sát "K, M1". Không đổi acCoverage / Expected / ID; không sửa case / intake / review; không git |
| 2026-12-21 | AI (qa-orchestrator) — ghi quyết định Hồng sau đợt 3 | D2-2 (thu hẹp) chuyển "Mặc định đang áp" + "CẦN Hồng quyết" mục 7 → **ĐÃ CHỐT (Hồng 21/12)** (§3.6 tiêu đề + bảng, §5.3, E2E-2); §5.3 mục 1–6 + §9: ghi "Hồng 21/12: giữ mặc định đang áp, gửi BA" — giữ nhãn mặc định đang áp, Q vẫn mở. Không sửa case / intake / review; không git |
