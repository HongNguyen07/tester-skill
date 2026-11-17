---
featureId: NR-DOI-TEN-NHANH
caseCode: DTNH
title: "[Zalo Chat] Bổ sung thao tác đổi tên nhanh và thông báo đổi tên nhóm trong hội thoại"
sourceDoc: "tailieu/[NR] [ZALO CHAT] Bổ sung thao tác đổi tên nhanh và thông báo đổi tên nhóm trong hội thoại.md (New Request, 15/10/2026, BA Nguyễn Thị Phương Thảo, Status Approved, ID —, Priority Medium; đọc đủ dòng 1-81, trích DTNH-NR:<dòng>)"
specDependencies: "tailieu/G032 - Đổi tên gợi nhớ (1).md (bản hiệu lực) · tailieu/G011 - Panel Thông tin.md · tailieu/G008 - Quản lý nhóm.md · tailieu/G026 - Cài đặt nhóm (1).md · tailieu/G003 - Chat.md · tailieu/G036 - Giao diện khung hội thoại.md · tailieu/G029 - Đếm tin nhắn chưa đọc.md · tailieu/[NR] [Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại.md · tailieu/[NR] [ZALO CHAT] Hiển thị người đã xem tin nhắn gửi đi v1.1.md"
uiReference: "— (NR không có ảnh / Figma; cột User Interface = —)"
createdBy: QA
createdAt: 2026-11-16
updatedBy: QA
updatedAt: 2026-11-17
phase: "1 — intake & classification (nội dung intake giữ nguyên bản Phase 1). Trạng thái pipeline 2026-11-17: đã qua Phase 2 (TP-NR-DOI-TEN-NHANH.md) + Phase 3 (test-cases/NR-DOI-TEN-NHANH.md, 231 case: A 192 / B 39) + review loop 0 (89/100) + review loop 1 (95/100 pass) — chờ ghi wiki + commit"
status: high-risk-confirmed
confirmedAt: 2026-11-16
confirmedBy: "Hồng (giữ lane high-risk, chọn 'Tiếp Phase 2–3 ngay'; duyệt GA-01…GA-09)"
lane: high-risk
---

# INTAKE — NR-DOI-TEN-NHANH Đổi tên nhanh tại đầu hội thoại + thông báo đổi tên nhóm trong đoạn chat

> Phase 1 (qa-intake-classifier). Phần thân intake là bản Phase 1; các khối `>` đầu file cập nhật trạng thái theo từng bước pipeline.
> **Trạng thái pipeline (2026-11-17):** đã có plan `wiki/qa/test-plans/TP-NR-DOI-TEN-NHANH.md` và **231 case** `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md` (A 192 / B 39; Chờ 39; `Blocked (Chờ Q-21)` nhóm A 16 / nhóm B 1). **Review loop 1: 95/100 pass, case 231 (A 192 / B 39), chờ ghi wiki + commit.** Lịch sử review (`wiki/qa/reviews/REVIEW-NR-DOI-TEN-NHANH.md`): loop 0 = 89/100 (gate pass, 0 must-fix critical/high, 3 must-fix medium, 10 should-fix; khi đó 228 case, A 189 / B 39, Chờ 37, Blocked 16; case loop 1 thêm 3 case nhóm A, ID cũ ≥ 49 dịch +3; intake không trích ID case cụ thể nên không cần đổi ID). Intake sửa theo review: SF-2, SF-3, SF-4, SF-5, SF-10(b), MF-2 (Q-26); loop 1 thêm mục Dev #6 vào Q-21 — xem Lịch sử cập nhật.
> **Gate (16/11/2026):** Hồng xác nhận giữ lane **high-risk**, chọn **tiếp Phase 2–3 ngay** (shift-left); case vai khác trưởng nhóm ghi `Chờ Q-09`; Q-01 / Q-02 xử lý bằng GA, không `Chờ` hàng loạt; **Hồng duyệt GA-01…GA-09**.
> **Q bổ sung (16/11/2026):** Q-21…Q-23 phát sinh ở plan (`TP-NR-DOI-TEN-NHANH.md` §5.3); Q-24…Q-32 phát sinh ở test case (mã tạm `Q-P1-01…05` → Q-24…Q-28, `Q-P2-01…04` → Q-29…Q-32). Xem §8 cuối.
> **Quy ước trích dẫn:** `DTNH-NR:<dòng>` = dòng trong file NR nguồn. `G032:` = `G032 - Đổi tên gợi nhớ (1).md` (**bản hiệu lực**; không dùng "G032 - Đặt tên gợi nhớ.md"). `G011:` / `G008:` / `G026:` / `G003:` / `G036:` / `G029:` = dòng trong file hiện hành cùng mã trong `tailieu/`. `NRDS:` = NR "Hiển thị người gửi và tên file trên danh sách hội thoại". `NR11:` = NR "Hiển thị người đã xem tin nhắn gửi đi v1.1" (DXTG). Tên file tiếng Việt trong `tailieu/` có thể khác chuẩn Unicode, nên tra bằng glob.
> **Quy ước project (giống `INTAKE-NR-DA-XEM-TIN-GUI.md`):** (1) Không có `wiki/features/FEAT-*.md`, không có `.project-config.yml` → config inline: disciplines = [qa], nền tảng **web desktop**, automation **chưa có**; featureId = `NR-DOI-TEN-NHANH`, mã case 4 chữ = `DTNH`; không claim, không tick FEAT §4.4. NR/AC là AC-source, không trả `blocked-no-ac`. (2) File trong `tailieu/` là bản duy nhất và hiện hành; spec khác chưa phản ánh NR hoặc tự lệch nhau = **spec chưa cập nhật** → câu hỏi BA (Đ-xx = điểm vênh, Q-xx = câu hỏi). (3) Trục truy vết: không có mã BR → **NR-01 / NR-02 + AC-01…AC-08**. (4) Q chặn một nhóm case → case viết được, Expected ghi `Chờ Q-nn`; Q chặn toàn cục → **giả định minh bạch GA-nn (§9)**, không `Chờ` hàng loạt.
> **Phạm vi đã giới hạn:** NR nói "giữ nguyên toàn bộ logic đặt / đổi / gỡ tên gợi nhớ và đổi tên nhóm hiện tại" (DTNH-NR:36). Intake chỉ **dùng** phần đó làm căn cứ cách hiểu (§2.3); chỉ **verify** phần In Scope (icon + popup đầu hội thoại, thông báo trong đoạn chat). Không rà sâu logic cũ.

## 1. Nguồn và AC-source (B1)

- **AC-source = NR**: §4 New Request NR-01, NR-02 (DTNH-NR:49-50) và §5 Acceptance Criteria AC-01…AC-08 dạng Given/When/Then (DTNH-NR:60-67), bổ trợ bởi §1-§3 (DTNH-NR:16-43) và §6 Data Migration (DTNH-NR:73). Đủ để suy ra kỳ vọng. **Không `blocked-no-ac`.**
- NR **không có** mã BR, Exception, state machine, ảnh UI. Change Log trống (DTNH-NR:77-79). Status **Approved**, ID "—", Requested by "—", Supervised by "—" (DTNH-NR:5-10). Chưa biết build / Dev assignee.
- **Phạm vi:** hội thoại cá nhân + hội thoại nhóm, **web desktop** (DTNH-NR:31).
- **Ngoài phạm vi (DTNH-NR:41-43):** thông báo trong đoạn chat khi đặt / đổi / gỡ tên gợi nhớ cá nhân · thao tác đặt tên gợi nhớ từ Danh bạ · sửa trường Họ và tên trong Hồ sơ khách hàng.

| Spec liên quan | Có trong `tailieu/`? | Dùng để |
|---|---|---|
| G032 (1) | Có | Logic tên gợi nhớ hiện tại (§2.3) |
| G011 | Có | Sidebar Thông tin: ✎ cạnh Tên, quyền / kết nối đổi tên nhóm (G011:64, :68, :102, :115-116, :134-138, :186, :199-201, :212-214) |
| G008 | Có | UC-04 đổi tên nhóm, quyền, validation, lỗi (G008:43, :125-135, :264, :291, :302) |
| G026 (1) | Có | Quyền "sửa thông tin nhóm" chỉ trưởng nhóm (G026:24, :82, :129) |
| G003 | Có | Header hội thoại (G003:445-450), ngắt kết nối vẫn xem lịch sử (G003:41, :306) |
| G036 | Có | Tin hệ thống có avatar nhỏ + tên đậm (G036:152), đứng riêng (G036:134), nhóm tin hệ thống thu gọn (G036:111) |
| G029 | Có | Tin hệ thống "đổi tên nhóm" không tính chưa đọc (G029:91, :142) |
| NRDS | Có | Thông báo đổi tên nhóm trên danh sách hội thoại "theo logic hiện tại" (NRDS:72, :115) |
| NR11 (DXTG v1.1) | Có | Thông báo hệ thống mới làm ẩn trạng thái / avatar người xem (NR11:94, :115, :171) |
| G007 / G002 | Có | Quyền xem hội thoại / danh bạ làm căn cứ quyền đặt tên gợi nhớ (qua G032:140); không rà sâu |

## 2. Trục truy vết

### 2.1 Bảng yêu cầu (NR-01, NR-02, AC-01…AC-08)

| Mã | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| NR-01 | Icon đổi tên nhanh | Hover khu vực đầu hội thoại → hiện icon chỉnh sửa cạnh tên (chỉ user có quyền tương ứng). Tooltip **Đặt tên gợi nhớ** (cá nhân) / **Đổi tên nhóm** (nhóm). Icon giữ nguyên khi con trỏ ở trong khu vực, kể cả trên icon; rời khu vực → ẩn. Click → popup Đặt tên gợi nhớ của đúng khách hàng / popup Đổi tên nhóm của đúng nhóm. Dùng được khi sidebar đóng và mở, **giữ nguyên trạng thái sidebar**. Sidebar giữ nguyên; hai nơi dùng cùng dữ liệu đúng liên hệ / nhóm | DTNH-NR:49 (+ :22, :33-36) |
| NR-02 | Thông báo đổi tên nhóm trong đoạn chat | Đổi tên nhóm thành công từ đầu hội thoại **và** sidebar → một thông báo hệ thống tại thời điểm thành công; **giữ nguyên toast**. Căn giữa, icon bút + **Tên nhóm đã đổi thành "{Tên nhóm mới}"**, tên mới in đậm. Chỉ hiển thị, click không làm gì. Mỗi lần thành công một thông báo; thất bại không tạo; thông báo cũ giữ nguyên tên của từng lần | DTNH-NR:50 (+ :23, :37, :73) |
| AC-01 | Hiện icon + mở popup | [1] hover → icon (+ tooltip theo loại); [2] rời → ẩn; [3] hover lại + click → popup đúng loại, đúng đối tượng | DTNH-NR:60 |
| AC-02 | Đặt / đổi tên gợi nhớ từ icon | [1] chưa có tên · [2] đã có tên → nhập tên hợp lệ + Xác nhận thành công → đặt / thay; tên ở đầu hội thoại, sidebar, nơi liên quan cập nhật theo logic hiện tại, trong phạm vi TK Zalo + liên hệ | DTNH-NR:61 |
| AC-03 | Gỡ tên gợi nhớ từ icon | Xoá hết ô nhập + Xác nhận / Enter → gỡ; đầu hội thoại, sidebar, nơi liên quan về tên Zalo; **không** tạo thông báo trong chat | DTNH-NR:62 |
| AC-04 | Icon theo quyền hiện có | [1] có quyền → hiện icon; [2] không quyền → **không hiện** icon (cá nhân theo quyền đặt tên gợi nhớ, nhóm theo quyền đổi tên nhóm hiện tại) | DTNH-NR:63 |
| AC-05 | Đổi tên nhóm từ icon | Popup Đổi tên nhóm từ icon, tên hợp lệ, thành công → đổi đúng nhóm; tên ở đầu hội thoại, sidebar, danh sách hội thoại, nơi liên quan cập nhật theo logic hiện tại | DTNH-NR:64 |
| AC-06 | Thông báo kết quả (cả hai vị trí) | [1] thành công: giữ toast + một thông báo căn giữa, icon bút, tên mới in đậm khớp tên vừa đổi; [2] thất bại: không tạo thông báo, xử lý lỗi giữ nguyên | DTNH-NR:65 |
| AC-07 | Thông báo không tương tác | Click icon bút / nội dung → không mở popup, không chỉnh sửa | DTNH-NR:66 |
| AC-08 | Giữ nội dung các lần trước | Đổi A rồi B → thêm thông báo mới với B, thông báo A giữ nguyên | DTNH-NR:67 |

**Độ phủ NR ← AC:** NR-01 (AC-01, 02, 03, 04, 05) · NR-02 (AC-05 phần danh sách / tên, AC-06, 07, 08). **2/2 NR có ≥1 AC.**

### 2.2 Quy tắc có trong NR nhưng không có AC riêng (case ghi Trace theo NR-01 / NR-02 / mục)

- **Giữ nguyên trạng thái sidebar** khi mở popup từ icon, cả sidebar đóng lẫn mở (DTNH-NR:49).
- **Cùng dữ liệu đúng liên hệ / nhóm** giữa đầu hội thoại và sidebar; chuyển hội thoại thì icon / popup theo hội thoại mới (DTNH-NR:35, :73).
- **Tooltip đúng chữ** Đặt tên gợi nhớ / Đổi tên nhóm (AC-01[1] có nêu; chữ in đậm ở DTNH-NR:49).
- **Thông báo "tại thời điểm đổi tên thành công"** → vị trí theo thứ tự thời gian so với tin đến cùng lúc (DTNH-NR:50).
- **Ngoài phạm vi vẫn cần case phủ định:** đặt / đổi tên gợi nhớ không tạo thông báo (AC-03 chỉ nêu gỡ; DTNH-NR:41); không có entry mới ở Danh bạ (DTNH-NR:42).
- **Không backfill:** thông báo chỉ cho các lần đổi tên thành công từ khi triển khai (DTNH-NR:73).
- **Hủy / đóng popup** không tạo thông báo (suy từ "chỉ tạo khi thành công", DTNH-NR:50).

### 2.3 Căn cứ cách hiểu "logic hiện tại" (chỉ dùng làm căn cứ, không rà sâu)

| # | Nội dung NR gọi "logic hiện tại" (DTNH-NR:36) | Căn cứ hiểu | Ghi chú |
|---|---|---|---|
| C1 | Giới hạn ký tự tên gợi nhớ | 40 ký tự, chặn tại input, bộ đếm `n/40` đổi màu khi chạm 40 (G032:141 BR07, :119 E01, :221) | Chắc |
| C2 | Chuẩn hoá dữ liệu nhập tên gợi nhớ | Khi lưu: trim đầu / cuối + thu gọn khoảng trắng liên tiếp; không giới hạn loại ký tự (G032:141 BR07) | Chắc |
| C3 | Gỡ tên gợi nhớ | Xoá trắng ô rồi **Lưu**; nút Lưu **không disabled** khi trống; không có nút "Gỡ" riêng (G032:139 BR05, :106 AF02, :222) | NR AC-03 viết "Xác nhận / Enter" — xem Đ-04 |
| C4 | Quyền đặt tên gợi nhớ | Có quyền xem hội thoại **hoặc** xem danh bạ; không cần quyền Quản lý tài khoản Zalo (G032:140 BR06, :25); không quyền → icon ✎ ẩn, toast + log nếu ép (G032:120 E02, :201) | Chắc |
| C5 | Điều kiện kết nối (tên gợi nhớ) | Tất cả TK liên quan CONNECTED mới mở được màn; rớt → toast E03 nêu tên TK, **không mở màn**, **icon ✎ vẫn hiện** (G032:144 BR10, :121 E03, :110 AF06) | Chắc |
| C6 | Xác nhận / hủy / lỗi (tên gợi nhớ) | Hủy: ✕ / Esc / click nền mờ đều đóng không lưu, không có nút Hủy chữ (G032:105 AF01, :274, :218); lỗi E04-E07 giữ màn nhập + toast (G032:122-125; E06 lỗi hệ thống 500 = G032:124) | Chắc |
| C7 | Đồng bộ + cập nhật tên hiển thị (tên gợi nhớ) | Dữ liệu cấp workspace, realtime mọi client (G032:135 BR01, :148 BR14); ghi lên tất cả TK liên quan, Zalo xác nhận mới lưu (G032:142 BR08); thay tên ở mọi nơi gồm **header chat** (G032:138 BR04) | Chắc |
| C8 | Popup web tên gợi nhớ | Popup giữa màn ~420px, tiêu đề **"Đổi tên gợi nhớ"**, ✕, ô nhập prefill, ⊗, `n/40`, nút Lưu (G032:262-267, :273) | NR gọi "popup Đặt tên gợi nhớ" — xem Đ-05 |
| C9 | Quyền đổi tên nhóm | **Ba bản lệch nhau:** G008 BR05b = Admin / quyền "Quản lý nhóm" **và** trưởng hoặc phó nhóm (G008:43, :291); G011 BR08 = chỉ trưởng nhóm (G011:136, :200); G026 = sửa thông tin nhóm chỉ trưởng nhóm, không có phó nhóm (G026:24, :82, :129) | **Không chọn được 1 bản** → Q-09 |
| C10 | Validation đổi tên nhóm | 1-100 ký tự; Lưu disabled khi ô trống (G008:130-132, :302 BR17, :438); trim / chuẩn hoá tên nhóm **không được nêu** | NR "chuẩn hoá dữ liệu nhập" chỉ chắc cho tên gợi nhớ |
| C11 | Điều kiện kết nối (đổi tên nhóm) | Khoá khi TK Zalo Ngắt kết nối + toast "Tài khoản Zalo đang ngắt kết nối. Vui lòng kết nối lại" (G011:116 E04, :138 BR10, :201) | Chắc; icon hiện hay ẩn → Q-08 |
| C12 | Xác nhận / lỗi / đồng bộ đổi tên nhóm | Thao tác lỗi gửi Zalo → toast lỗi + giữ nguyên popup / form (G008:264 E01); nhận xác nhận Zalo rồi mới cập nhật hệ thống; tên mới hiện ngay ở panel + danh sách hội thoại (G008:135); không quyền → toast "Bạn không có quyền thực hiện thao tác này" + log (G011:115 E03) | Chắc |
| C13 | Hình thức "popup Đổi tên nhóm" | G008 UC-04: click icon bút → ô tên **chuyển thành editable field** trong panel + nút Lưu (G008:129-130); **không** mô tả popup | NR nói popup hiện có → Q-10 |
| C14 | Vị trí "đầu hội thoại" | Header hội thoại: tên (nhóm: tên + số thành viên bên dưới) + hàng icon Tìm kiếm / Đánh dấu chưa đọc / Gắn thẻ / Show-Hide panel phải / Assign (G003:445-450; **không liệt kê avatar**); thanh ghim cạnh header (G003:477) | Không nêu hover hay icon sửa tên → Q-01 |

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `security-test` | **Có — flag, KHÔNG phải hard gate** | AC-04 đặt điều kiện đúng-sai theo **quyền** (có quyền → icon, không quyền → không icon). Quyền được **giữ nguyên**, không đổi permission / cross-tenant rule / auth flow nên không châm hard gate. Nhưng icon là **lối vào mới** ở tầng header: phải kiểm user không quyền không có đường vào (ẩn icon, ép bằng URL / API vẫn bị từ chối, G011:115, G032:120), và quyền nhóm đang **ba bản lệch** (C9) nên rủi ro hiển thị sai quyền cao |
| `regression-scope` | **Có** | Đụng luồng đã ship: đổi tên gợi nhớ (G032), đổi tên nhóm (G008 UC-04, G011 sidebar), header hội thoại (G003:445-450), tin hệ thống trong đoạn chat (G036 BR19, BR01), preview danh sách (NRDS:72, :115), đếm chưa đọc (G029:91), avatar người xem dưới tin cuối (NR11:94, :115, :171) |
| `cross-service-e2e` | **Có — flag, không phải hard gate** | Đổi tên nhóm / tên gợi nhớ ghi lên Zalo (bên thứ ba) rồi mới cập nhật hệ thống (G008:135, G032:142). Việc có / không có thông báo (AC-06[1] vs [2]) phụ thuộc kết quả thật từ Zalo → chỉ chứng minh được bằng chuỗi E2E (Gopany → hub → Zalo → realtime nhiều phiên). NR **không đổi contract** giữa các service nên không châm hard gate |
| `flaky-risk` | **Có** | Thông báo sinh "tại thời điểm thành công" + realtime nhiều phiên (Q-04); hai người đổi cùng lúc / liên tiếp nhanh (Q-16); thứ tự thông báo so với tin đến cùng lúc; hover / tooltip theo con trỏ (khó ổn định khi tự động hoá) |
| `data-integrity` | Không | Không tiền / tồn / số dư / migration. Không backfill (DTNH-NR:73). Thông báo là lịch sử hiển thị, sai không hỏng dữ liệu nghiệp vụ; tên gợi nhớ / tên nhóm là logic giữ nguyên |
| `multi-tenant-isolation` | Không | Cô lập workspace / TK nguồn của tên gợi nhớ (G032:135, :286) là phần "giữ nguyên"; NR không đặt isolation làm điều kiện đúng-sai. Kiểm trong regression (không flag riêng). Ca TK nguồn thứ hai cùng nhóm: Q-04 |
| `no-ac-source` | Không | §1 |

Số flag (ngoài `no-ac-source`): **4** (`security-test`, `regression-scope`, `cross-service-e2e`, `flaky-risk`); hard gate: **0** → **lane high-risk** theo luật đếm (≥ 4 flag).

> **Lưu ý cho gate (đã quyết):** high-risk ở đây đến từ **đếm flag**, không từ hard gate. Có phương án hạ xuống normal nếu coi `security-test` (quyền giữ nguyên) và `flaky-risk` không đáng kể (còn 2 flag). **Hồng đã chọn giữ high-risk (16/11/2026).** Xem thêm Q-20 (automation chưa có).

**Gate high-risk:** `status: high-risk-confirmed`. Hồng xác nhận 16/11/2026: giữ lane high-risk, **tiếp Phase 2-3 ngay** (shift-left). Case vai khác trưởng nhóm ghi `Chờ Q-09`; Q-01 / Q-02 xử lý bằng GA-01 / GA-02, không `Chờ` hàng loạt. Hồng duyệt toàn bộ GA-01…GA-09 (§9).

**Test depth:** Happy / Edge / Error phủ đủ NR-01, NR-02 + AC-01…AC-08 + **exploratory + a11y + automation regression** (automation: chỉ lập danh sách ứng viên — hạ tầng chưa có, Q-20).

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC-01…AC-08 |
| `system` | Nhiều bước, hai lối vào (header / sidebar) × hai loại hội thoại × có / không quyền × kết nối | Bảng quyết định "hiện icon" (loại hội thoại × quyền × kết nối); state: popup mở / đóng × sidebar đóng / mở |
| `e2e` | Flag cross-service: đổi tên thật qua Zalo; nhiều phiên | Đổi tên nhóm thật → thông báo hiện ở phiên thứ hai; đổi từ đầu hội thoại và từ sidebar cùng kết quả |
| `regression` | `regression-scope` + high-risk | G032 (đổi tên gợi nhớ ở sidebar), G008 UC-04, header G003, tin hệ thống G036, preview danh sách, chưa đọc, avatar người xem DXTG |
| `exploratory` | high-risk + `flaky-risk` | Đổi tên liên tiếp nhanh, hai nhân sự cùng đổi, tên rất dài / nhiều dạng ký tự, mở popup trong lúc đổi sidebar, rê chuột nhanh quanh icon |
| `a11y` | UI mới có hành vi hover | Icon chỉ hiện khi hover: tiếp cận bằng bàn phím, nhãn đọc, tooltip, focus vào popup / trả focus; thông báo đổi tên cho trình đọc (Q-17) |
| `security-test` (black-box) | Flag `security-test` | Ma trận vai × quyền × loại hội thoại; không quyền không có đường vào; mất quyền khi popup đang mở |
| `perf-smoke` | Không | Không batch / đọc nặng |

Unit / integration / contract (tạo bản ghi thông báo, gọi Zalo) thuộc dev, QA không lặp lại; QA kiểm hệ quả quan sát được.

**Skill qa-* gợi ý:** `qa-test-design` (decision table icon × quyền × kết nối, state-transition popup), `qa-test-types`, `qa-e2e-playwright` (2 phiên song song, axe cho a11y, hover), `qa-test-data` (nhóm / vai / TK Zalo — dùng nhóm **riêng**), `qa-defect`, `qa-exit-criteria`; `qa-api-test` chỉ khi Dev cung cấp contract / endpoint kiểm quyền. **Không** `qa-testcase-mobile` (NR chỉ web desktop, DTNH-NR:31).

## 4. Điểm vênh (Đ-xx) — verify trong In Scope

| # | Điểm vênh | NR | Spec kia | Câu |
|---|---|---|---|---|
| Đ-01 | **Hiện trạng thông báo đổi tên nhóm trong đoạn chat.** NR nói hiện "chỉ toast, chưa có thông báo trong đoạn chat" | DTNH-NR:50 | G029 BR02 coi **tin hệ thống "đổi tên nhóm"** là loại tin hiện có, không tính chưa đọc, "chốt trước code" (G029:91, :142). NRDS nói "thông báo đổi tên nhóm" **đã hiển thị trên danh sách** theo logic hiện tại (NRDS:72, :115). Test case cũ giả định đổi tên nhóm sinh tin hệ thống (xem §4A) | Q-02, Q-05 |
| Đ-02 | **Định dạng thông báo.** NR: căn giữa, icon bút, chữ cố định, tên mới đậm, **không** nêu người đổi | DTNH-NR:50, :65 | G036 BR19: tin hệ thống có **ảnh đại diện nhỏ của người làm + tên in đậm** (theo tên gợi nhớ), đứng riêng không gộp cụm, có "nhóm tin hệ thống thu gọn" (G036:152, :134, :111) | Q-14 |
| Đ-03 | **Quyền đổi tên nhóm** ba bản (Admin + trưởng/phó · chỉ trưởng nhóm · chỉ trưởng nhóm, không có phó). NR "theo logic hiện tại" | DTNH-NR:36, :63 | G008:43, :291 · G011:136, :200 · G026:24, :82, :129 (trùng điểm treo của `INTAKE-G033.md`:60-61, :127) | Q-09 |
| Đ-04 | **Nút / phím xác nhận.** NR AC-03: "button **Xác nhận** / ấn **Enter**" | DTNH-NR:62 | G032: nút **Lưu**, không nút Hủy, **không nhắc Enter** (G032:64, :222, :218); `INTAKE-G032.md`:114, :396, :546 ghi G032 (1) đã bỏ Enter / IME. G008: nút **Lưu** (G008:130) | Q-12 |
| Đ-05 | **Tên popup / tooltip.** NR: popup "Đặt tên gợi nhớ", tooltip **Đặt tên gợi nhớ** | DTNH-NR:34, :49 | G032 (1): tiêu đề popup **"Đổi tên gợi nhớ"** (G032:262, :207, :218) | Q-11 |
| Đ-06 | **Hình thức đổi tên nhóm.** NR: "popup Đổi tên nhóm hiện có" | DTNH-NR:34, :49 | G008 UC-04: sửa tại chỗ trong panel (editable field + Lưu), không popup (G008:129-130, :386) | Q-10 |
| Đ-07 | **Sidebar có icon sửa chưa.** NR: hệ thống "hiện hỗ trợ" đổi tên gợi nhớ + đổi tên nhóm tại sidebar | DTNH-NR:16, :47 | G011:17 "✎ Đổi tên gợi nhớ tạm thời **chưa làm** trong sprint hiện tại", :85, :186; G032:193 "✎ cạnh tên là thành phần **mới, chưa có** trên sản phẩm, dev dựng thêm" | Q-18 |
| Đ-08 | **Sidebar không quyền: ẩn hay toast.** NR AC-04[2] (header): **không hiện** icon | DTNH-NR:63 | G011 tự lệch: ẩn / không cho dùng ✎ nhóm với không-trưởng-nhóm (G011:200) vs toast từ chối khi cố đổi (G011:115 E03, :213). G032: ẩn icon + toast khi ép (G032:120). NR giữ nguyên sidebar (DTNH-NR:35) → sidebar và header có thể không thống nhất | Q-09 |
| Đ-09 | **Tên gợi nhớ có ghi lên Zalo không.** (Không thuộc NR, nhưng quyết định kỳ vọng AC-02 "thay tên … đồng bộ") | DTNH-NR:36, :61 | G011:68, :134 "**không** đẩy lên Zalo" vs G032:137, :142 "ghi lên **tất cả** TK Zalo liên quan". G032 hiệu lực (G032:37 nói G011 chỉ còn entry point) | GA-08 |
| Đ-10 | **Thuật ngữ "đầu hội thoại".** NR dùng cho header cạnh tên | DTNH-NR:33, :49 | Test case cũ dùng "đầu hội thoại" cho **đầu danh sách tin khi cuộn lên** (`wiki/qa/test-cases/CR-LICH-SU-NHOM.md`:28, :29, :40). G003 gọi "Header hội thoại" (G003:445) | Q-01 |

### 4A. Ảnh hưởng chéo (grep `tailieu/` + `wiki/qa/`)

Từ khoá: "đổi tên nhóm", "tên gợi nhớ", "đầu hội thoại", "thông báo hệ thống / tin hệ thống". Chỉ liệt kê phần chạm In Scope.

**A. Logic / spec cũ bị lật hoặc mâu thuẫn**

| # | Spec cũ | Nội dung cũ | NR-DOI-TEN-NHANH | Xử lý |
|---|---|---|---|---|
| X1 | G011:17, :85, :186 · G032:193 | Sidebar ✎ tên gợi nhớ "ngoài scope sprint" / "chưa có trên sản phẩm" | NR coi sidebar đã có (DTNH-NR:16) và thêm lối vào thứ hai | Đ-07 / Q-18: cần baseline build; không coi G011:17 là bằng chứng "chưa có" |
| X2 | G011:200 vs G011:115, :213 | ✎ nhóm **ẩn** với không-trưởng-nhóm **và** có toast từ chối khi cố đổi | AC-04[2]: header **không hiện** icon | NR chọn hướng ẩn ở header; sidebar "giữ nguyên" → Đ-08 / Q-09 |
| X3 | G008:43, :291 · G011:136 · G026:24, :82, :129 | Ba bản quyền đổi tên nhóm | NR không chọn bản nào | Q-09 (treo chung `INTAKE-G033.md` Q-33, Q-34) |
| X4 | G008:129-135 | Đổi tên nhóm = sửa tại chỗ (editable field) | NR: popup Đổi tên nhóm | Đ-06 / Q-10 |
| X5 | G029:91, :142 · NRDS:72, :115 | Có tin / thông báo hệ thống "đổi tên nhóm" đã tồn tại (không tính chưa đọc; có trên danh sách) | NR-02 nói chưa có trong đoạn chat | Đ-01 / Q-02 → GA-02 |
| X6 | G036:152, :134, :111 | Tin hệ thống = avatar nhỏ + tên đậm, đứng riêng, thu gọn được | NR-02: căn giữa + icon bút, không nêu người đổi | Đ-02 / Q-14 |
| X7 | G032:274, :218, :64, :222 · `INTAKE-G032.md`:114, :396, :546 | Hủy bằng ✕ / Esc / nền; nút **Lưu**; Enter / IME đã bỏ | AC-03: "Xác nhận / Enter" | Đ-04 / Q-12 |
| X8 | G032:201 | ✎ "hội thoại nhóm không dùng icon này" (nói về panel, tên gợi nhớ) | Header nhóm có icon **Đổi tên nhóm** | Không mâu thuẫn (khác loại icon); case TC-G032-31 vẫn đúng ở sidebar. Ghi để tránh nhầm |

**B. Q cũ được trả lời / thu hẹp**

| Q cũ | Nơi | Tác động của NR này | Trạng thái |
|---|---|---|---|
| Q-08 (loại thông báo hệ thống làm ẩn avatar) | `wiki/qa/intake/INTAKE-NR-DA-XEM-TIN-GUI.md` §8 | Thông báo đổi tên nhóm do NR này tạo là "thông báo hệ thống mới" → làm ẩn trạng thái / avatar dưới tin gửi đi trước (NR11:94, :115, :171) | **Thu hẹp** (có thêm chứng cứ cho loại "đổi tên nhóm" từ Gopany); không đóng; xác nhận lại ở Q-31 |
| Q-11 (nguyên văn thông báo hệ thống đổi tên nhóm trên danh sách) | `wiki/qa/features/NR-NGUOI-GUI-TEN-FILE/cau-hoi-gui-BA.md`:35 · `01-requirement-analysis.md`:175 | NR này cho nguyên văn **trong đoạn chat** (DTNH-NR:50), **không** nói về danh sách | **Chưa đóng**; thêm Q-05 |
| Q-09 (ô trạng thái dưới tin cuối khi sau đó là tin hệ thống) | `wiki/qa/features/G036/cau-hoi-gui-BA.md`:33 | DXTG v1.1 đã trả lời cho avatar / trạng thái người xem (ẩn, NR11:115) | Thu hẹp (chỉ phần avatar người xem) |
| Q-21 (nhóm tin hệ thống đang thu gọn) | `wiki/qa/features/G036/cau-hoi-gui-BA.md`:53 | Thông báo NR-02 có vào nhóm thu gọn không → Q-14 | Vẫn mở |
| Q-33, Q-34 (trưởng / phó nhóm, gate vai trò Gopany) | `wiki/qa/intake/INTAKE-G033.md`:60-61, :127, :188 | NR không trả lời; nay cần cho AC-04[2] | Vẫn mở; liên kết Q-09 |
| Q-20 (Enter / IME) | `wiki/qa/intake/INTAKE-G032.md`:265 | AC-03 nêu lại Enter | **Mở lại** → Q-12 |

> Các Q ở bảng trên mang số của feature khác (DXTG, G036, G033, G032); không nhầm với Q-xx của intake này.

**C. Case / plan cũ bị ảnh hưởng (chỉ grep, không sửa)**

| File | Dòng | Ảnh hưởng |
|---|---|---|
| `wiki/qa/test-cases/G032.md` (chỉ grep) | :96 TC-G032-19 (header chat hiện tên gợi nhớ); :106-108 TC-G032-29/30/31 (✎ cạnh tên, tên dài panel, panel nhóm không có ✎ gợi nhớ); :196-199 TC-G032-85/87/88 (rớt kết nối → toast, icon vẫn hiện); :257-260 TC-G032-122…125 (popup web, ✕, Esc, nền); :294 TC-G032-147; :311 TC-G032-159 (a11y ✎) | Thêm lối vào từ header: các case này vẫn đúng cho sidebar; cần case tương đương từ header (không sửa G032) |
| `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md` | :105 [DXTG_65], :182 (case dùng đổi tên nhóm để đẩy tin cuối), :282 (R9 "thông báo hệ thống hiển thị như cũ") | Từ khi có NR này, đổi tên nhóm **từ Gopany** sinh thêm thông báo mới → baseline R9 và dữ liệu nhóm G4 đổi; case ẩn avatar vẫn đúng nhưng thông báo có định dạng mới |
| `wiki/qa/test-plans/TP-NR-DA-XEM-TIN-GUI.md` | :131 (S2 thông báo hệ thống đổi tên nhóm), :264 (nhóm G4 dùng một lần cho đổi tên / rời / thêm) | Nhóm dữ liệu dùng chung với DTNH: DTNH dùng nhóm **riêng**, không đổi tên G4 |
| `wiki/qa/features/G036/04-testcases.md` | :33, :141 (G036_88), :142 (G036_89), :173 (G036_115) | Giả định đổi tên nhóm → tin hệ thống có avatar + tên đậm (G036 BR19) → lệch NR-02 (Đ-02) |
| `wiki/qa/features/NR-NGUOI-GUI-TEN-FILE/01-requirement-analysis.md` | :26, :87, :175 | AC-22 thông báo đổi tên nhóm trên danh sách "kế thừa logic hiện tại" → Q-05 |
| `wiki/HARNESS_BACKLOG.md` | :261-262 | Bài học "bất biến dữ liệu dùng chung" (tên gợi nhớ, thành phần nhóm) — áp dụng khi chia phần: tên gợi nhớ / nhóm test của DTNH khai báo một chỗ, writer không định nghĩa lại |

**Không bị ảnh hưởng (đã kiểm):** G019 (tên hội thoại dùng tên gợi nhớ, G019:214), G021 (OOS05 nhãn STK, G021:225), CR-001 (G032 BR06, CR-001:167), NRDX về tên người xem (NR11:99, :160) chỉ dùng "tên gợi nhớ hiện hành" — NR này không đổi quy tắc tên.

## 5. Môi trường và dữ liệu test cần có

**Tài khoản & quyền (Gopany):** Workspace **W1** có TK nguồn **X** (CONNECTED) và **Y** để thử ngắt kết nối; nhân sự **A** (Admin / Owner), **B** có quyền xem hội thoại nhưng không là trưởng nhóm, **C** chỉ có quyền xem danh bạ, **D** không có cả hai quyền, nhân sự **E** có quyền "Quản lý nhóm" (nếu Q-09 cần). Vai trong nhóm Zalo: X là **trưởng nhóm**, X là **thành viên thường**, (nếu BA xác nhận có phó nhóm) X là phó nhóm.
**Hội thoại:** cá nhân X ↔ khách K1 (chưa có tên gợi nhớ), K2 (đã có tên gợi nhớ), K3 (chưa kết bạn — G032:145); K4 là bạn của **2 TK** để thử E03 nêu tên TK (G032:121). Nhóm **N1** (X trưởng nhóm), **N2** (X thành viên thường), **N3** (X ngắt kết nối), nhóm đã rời / bị xoá (read-only, G003:321). **Dùng nhóm riêng cho DTNH**, không dùng lại G4 của DXTG.
**Tên test:** tên nhóm ngắn, đủ 100 ký tự, 101 ký tự (chặn), có khoảng trắng đầu / cuối, có dấu ngoặc kép, có ký tự HTML (mô tả bằng lời khi viết case, không đưa chuỗi tấn công nguyên dạng vào wiki), emoji, hai lần đổi liên tiếp A → B (AC-08).
**Phiên:** ≥ 2 phiên đồng thời cùng hội thoại (nhân sự khác nhau); 1 phiên sidebar đóng, 1 phiên sidebar mở (NR-01 giữ trạng thái sidebar).
**Nền tảng:** web desktop (Chrome + 1 trình duyệt khác). Mobile / màn hẹp **ngoài phạm vi** (DTNH-NR:31).
**Baseline:** giữ build / ảnh chụp **trước NR** để so: đổi tên nhóm trên baseline có sinh thông báo nào không (Q-02), preview danh sách, header.

## 6. Black-box được vs cần Dev hỗ trợ

| Nhóm | Black-box (Zalo thật, 2 phiên) | Cần Dev hỗ trợ |
|---|---|---|
| Hover / icon / tooltip / popup / sidebar | AC-01, AC-03 (trừ Enter, Q-12), AC-04, NR-01 (giữ trạng thái sidebar) | — |
| Đặt / đổi / gỡ tên gợi nhớ, đổi tên nhóm thành công | AC-02, AC-05, AC-06[1], AC-07, AC-08 | — |
| Thất bại (AC-06[2]) | Ngắt kết nối TK (toast E03 / G011 E04); mất mạng; không quyền | Làm Zalo **từ chối / không phản hồi** có kiểm soát (G032:122 E04, G008:264 E01); **tạo lỗi 500 có kiểm soát** khi Lưu tên gợi nhớ / đổi tên nhóm (G032:124 E06; mục #6) |
| Quyền | Ma trận vai × loại hội thoại (UI) | Ép gọi trực tiếp đổi tên không quyền → từ chối + log (contract / endpoint); mất quyền khi popup mở; dựng trạng thái "không quyền" nếu người không quyền không tới được header (Q-26) |
| Nguồn thông báo | Đổi từ Gopany (header / sidebar) | Đổi tên nhóm trên **app Zalo / do người khác** (Q-03); xem log tạo thông báo để phát hiện trùng (Q-02) |
| Nhiều phiên / nhiều nhân sự | 2 phiên cùng TK nguồn | TK nguồn thứ hai (W2) cùng nhóm (Q-04) |

**Yêu cầu Dev (gom lại):** (1) baseline build trước NR; (2) cách làm Zalo từ chối đổi tên có kiểm soát; (3) cách tạo / khôi phục ngắt kết nối TK; (4) nơi xem bản ghi thông báo theo nhóm để đối chiếu số lượng; (5) endpoint / mô tả kiểm quyền ở tầng dữ liệu; (6) **tạo lỗi 500 (lỗi hệ thống) có kiểm soát khi Lưu tên gợi nhớ / đổi tên nhóm** (toast E06 "Lỗi hệ thống. Vui lòng thử lại sau", giữ nội dung đang nhập — G032:124; bổ sung 17/11 theo case loop 1). Thiếu (2) → AC-06[2] chỉ kiểm được các nguyên nhân thất bại khác (ngắt kết nối, mất mạng, không quyền); thiếu (6) → nhánh lỗi 500 của AC-02 / AC-06[2] ghi `Blocked (Chờ Q-21)`. Sáu mục này được gom thành Q-21 (§8).

## 7. Regression cần canh

- **R1 Đổi tên gợi nhớ ở sidebar** (G032 UC-01 + E01-E07 + BR07 trim) không đổi hành vi khi thêm icon header.
- **R2 Đổi tên nhóm ở sidebar** (G008 UC-04, Lưu disabled khi trống, 1-100 ký tự) không đổi.
- **R3 Header hội thoại** (G003:445-450): tên, số thành viên, hàng icon, thanh ghim không bị đè / lệch bởi icon mới; tên dài vẫn cắt `…`, icon vẫn thấy (tương tự G032:199).
- **R4 Tin hệ thống khác** (thêm / rời nhóm, G008:192, :429-430) hiển thị như cũ — không bị đổi sang định dạng NR-02.
- **R5 Danh sách hội thoại** cập nhật tên nhóm / tên gợi nhớ như cũ (AC-05, G032:138); preview tin cuối theo baseline (Q-05).
- **R6 Chưa đọc** không đổi khi có thông báo (G029:91; GA-05).
- **R7 Avatar người xem DXTG:** thông báo mới làm ẩn avatar dưới tin gửi đi cuối (NR11:94, :115, :171).
- **R8 Toast hiện tại** giữ nguyên chữ và thời điểm (DTNH-NR:37, :65).
- **R9 Tên gợi nhớ ở các nơi cũ** (danh sách hội thoại, header, panel, Danh bạ, tìm kiếm, thành viên nhóm; G032:138 BR04) không đổi sau khi đặt / đổi / gỡ từ lối mới. Đây là **X-R9 của DTNH** trong plan (TP §1.6), **không** phải "R9" của DXTG (§4A-C).

## 8. Câu hỏi làm rõ (Q-xx)

Nhãn: **CHẶN** = chưa viết được kỳ vọng cho nhóm case nêu → Expected `Chờ Q-nn` (hoặc giả định GA nếu chặn toàn cục); **MỘT PHẦN** = viết được phần suy ra từ NR, phần còn lại `Chờ Q-nn`; **KHÔNG CHẶN** = QA có cách xử lý tạm; **CHẶN thực thi** = thiết kế được, chưa chạy được (case `Blocked`, không `Chờ`). Người trả lời ghi cuối tiêu đề.

### Q-01 — "Khu vực đầu hội thoại" gồm những vùng nào; hover ở đâu thì hiện icon?   [CHẶN toàn cục NR-01 → GA-01 — BA]
- **Trích:** DTNH-NR:49 "hover vào khu vực đầu hội thoại … icon tiếp tục hiển thị khi con trỏ ở trong khu vực này, bao gồm trên icon. Rời khỏi khu vực thì ẩn icon". G003:445-450: header có tên (nhóm: + số thành viên) + hàng icon (Tìm kiếm, Đánh dấu chưa đọc, Gắn thẻ, Show/Hide panel phải, Assign) — **không liệt kê avatar**; thanh ghim cạnh header (G003:477). Từ "đầu hội thoại" còn được case khác dùng cho đầu danh sách tin (Đ-10).
- **Hỏi:** (a) Vùng hover là cả thanh header hay chỉ vùng tên; **header có avatar không** (G003:447-449 chưa liệt kê) và avatar có thuộc vùng hover không? (b) Thanh ghim, **popup cảnh báo "Mất kết nối tài khoản Zalo {Tên}…" khi mở hội thoại của TK ngắt kết nối (G003:266 E02, có thể đóng)** có thuộc vùng này không? (c) Icon đặt bên phải tên ngay cạnh chữ (tên dài bị cắt `…` thì icon ở đâu)? (d) Hover vào các icon khác trong header (Tìm kiếm, Assign) có hiện icon sửa tên không?
- **Ảnh hưởng:** AC-01, AC-04, mọi case NR-01. **QA tạm:** GA-01.

### Q-02 — Thông báo "đổi tên nhóm" trong đoạn chat đã tồn tại chưa (từ Zalo đồng bộ về), và NR-02 có sinh trùng không?   [CHẶN toàn cục NR-02 → GA-02 — BA + Dev]
- **Trích:** NR-02 "hệ thống chỉ hiển thị toast … chưa hiển thị thông báo trong đoạn chat" (DTNH-NR:50). Nhưng G029:91 nêu tin hệ thống đổi tên nhóm là loại hiện có; NRDS:72, :115 nói thông báo đổi tên nhóm đã hiển thị trên danh sách; case cũ giả định có (§4A).
- **Hỏi:** (a) Hiện đổi tên nhóm (từ Gopany, từ app Zalo) có dòng nào trong đoạn chat không? (b) Nếu có (do Zalo gửi về), NR-02 thay thế dòng đó hay thêm dòng thứ hai (hai thông báo cho một lần đổi)? (c) Nếu thay thế, thông báo từ lần đổi trên app Zalo có dùng định dạng NR-02 không?
- **Ảnh hưởng:** AC-06[1], AC-08 ("một thông báo mỗi lần"), R4, DXTG R9. **QA tạm:** GA-02.

### Q-03 — Đổi tên nhóm từ app Zalo hoặc do thành viên / TK khác đổi: có hiện thông báo NR-02 không?   [MỘT PHẦN — BA + Dev]
- **Trích:** NR-02 áp dụng "khi đổi tên nhóm thành công **từ đầu hội thoại và sidebar**" (DTNH-NR:37, :50); không nói nguồn khác. G006:181 đã gạch BR09 (không còn tự cập nhật tên nhóm từ Zalo).
- **Hỏi:** (a) Chỉ hai nguồn Gopany (header, sidebar) hay mọi lần đổi? (b) Đổi trên app Zalo của X, hoặc do thành viên khác trong nhóm đổi: tên nhóm trên Gopany có cập nhật và có thông báo không?
- **Ảnh hưởng:** AC-06 mở rộng. **QA tạm:** theo NR — chỉ hai nguồn Gopany; ca "đổi từ Zalo" viết bước, Expected `Chờ Q-03`.

### Q-04 — Thông báo có đồng bộ cho mọi nhân sự / phiên cùng xem nhóm; và với TK nguồn khác cùng nhóm?   [MỘT PHẦN — BA + Dev]
- **Trích:** NR không nêu đồng bộ cho thông báo; AC-02 nói "trong phạm vi TK Zalo và liên hệ đang thao tác" (DTNH-NR:61). Tên gợi nhớ cấp workspace, realtime (G032:135, :148).
- **Hỏi:** (a) Nhân sự khác có quyền xem hội thoại đó, đang mở nhóm, có thấy thông báo ngay (realtime) không? Mở sau đó có thấy không? (b) Nhóm có 2 TK nguồn (cùng / khác workspace): thông báo xuất hiện ở hội thoại của TK nguồn không thực hiện đổi không?
- **Ảnh hưởng:** NR-02 nhiều phiên; flag `cross-service-e2e`. **QA tạm:** GA-03; ca TK nguồn khác `Chờ Q-04`.

### Q-05 — Thông báo có hiện trên danh sách hội thoại (preview tin cuối)?   [KHÔNG CHẶN → GA-04 — BA]
- **Trích:** NR-02 / AC-06 không nói; AC-05 chỉ nói **tên nhóm** trên danh sách cập nhật (DTNH-NR:64). NRDS:72, :115 nói thông báo đổi tên nhóm hiển thị trên danh sách theo logic hiện tại, không tiền tố người gửi.
- **Hỏi:** Sau NR, dòng preview của nhóm vừa đổi tên hiển thị gì (nguyên văn thông báo NR-02, nội dung cũ, hay giữ như baseline)?
- **QA tạm:** GA-04 (so baseline, không assert nguyên văn).

### Q-06 — Thông báo có tính tin chưa đọc / đẩy push không?   [KHÔNG CHẶN → GA-05 — BA]
- **Trích:** NR im. G029:91, :142: tin hệ thống đổi tên nhóm không cộng chưa đọc.
- **Hỏi:** Xác nhận NR-02 là tin hệ thống không tính chưa đọc, không đẩy thông báo (push / chuông)?
- **QA tạm:** GA-05.

### Q-07 — Tên nhóm mới dài, nhiều dòng, ký tự đặc biệt, có dấu ngoặc kép hiển thị thế nào trong thông báo?   [MỘT PHẦN — BA]
- **Trích:** Tên nhóm tối đa 100 ký tự (G008:132, :437); thông báo đặt tên trong ngoặc kép, tên đậm (DTNH-NR:50). NR không nêu ngắt dòng / cắt.
- **Hỏi:** (a) Tên 100 ký tự: ngắt dòng, cắt `…`, hay tràn? (b) Tên chứa dấu ngoặc kép / ký tự HTML / emoji: hiển thị đúng nguyên văn (không thực thi, không vỡ in đậm)? (c) Tên có khoảng trắng đầu / cuối: thông báo hiện tên đã chuẩn hoá hay nguyên văn (tên nhóm không nêu trim, C10)?
- **QA tạm:** viết case; Expected "hiển thị đúng nguyên văn tên đã lưu, không thực thi nội dung, không vỡ layout"; vế ngắt dòng / cắt `Chờ Q-07`.

### Q-08 — TK Zalo ngắt kết nối: icon ẩn hay hiện (rồi toast)?   [MỘT PHẦN → GA-06 — BA]
- **Trích:** AC-01 / AC-02 / AC-05 chỉ xét "TK đáp ứng điều kiện" (DTNH-NR:60-61, :64); AC-04 chỉ xét quyền (DTNH-NR:63). G032:110 AF06 "icon ✎ vẫn hiện, bấm ra toast E03, không mở màn"; G011:116, :201 đổi tên nhóm khi ngắt kết nối → toast.
- **Hỏi:** Header theo đúng G032 AF06 / G011 E04 (icon hiện, click → toast, không popup)? Hay ẩn icon khi ngắt kết nối?
- **QA tạm:** GA-06.

### Q-09 — Ai được đổi tên nhóm (và do đó thấy icon ở header): trưởng nhóm, phó nhóm, Admin, quyền "Quản lý nhóm"?   [CHẶN nhóm case quyền hội thoại nhóm (AC-04[2] nhóm, AC-01 Given nhóm, ma trận security) — BA]
- **Trích:** G008:43, :291 (Admin / quyền Quản lý nhóm **và** trưởng hoặc phó); G011:136, :200 (chỉ trưởng nhóm; ẩn ✎ với người khác) và G011:115, :213 (toast từ chối); G026:24, :82, :129 (chỉ trưởng nhóm, không có phó). NR "theo logic hiện tại" (DTNH-NR:36, :63).
- **Hỏi:** (a) Chốt một bản quyền đổi tên nhóm. (b) Phó nhóm trên Zalo có icon không? (c) Admin / Owner không phải trưởng nhóm có thấy icon không? (d) Sidebar của người không quyền hiện ✎ + toast hay ẩn (header ẩn theo AC-04[2], sidebar "giữ nguyên")?
- **Ảnh hưởng:** AC-04[2], security-test. **QA tạm:** ca trưởng nhóm có quyền (cả 3 bản đồng ý) viết đủ; ca phó nhóm / Admin / thành viên thường → bước đủ, Expected `Chờ Q-09` (Hồng đã chốt 16/11).

### Q-10 — "Popup Đổi tên nhóm" là màn nào; sidebar hiện sửa tại chỗ còn header mở popup?   [MỘT PHẦN → GA-07 — BA]
- **Trích:** DTNH-NR:34, :49 ("popup Đổi tên nhóm hiện có", cùng dữ liệu với sidebar) vs G008:129-130 (editable field trong panel, nút Lưu disabled khi trống), G008:386.
- **Hỏi:** (a) Popup nhóm có sẵn chưa hay dựng mới? (b) Nội dung: tiêu đề, ô nhập prefill tên hiện tại, bộ đếm, nút (Lưu / Xác nhận), cách đóng (✕, Esc, click nền) giống popup tên gợi nhớ (G032:274)? (c) Sidebar sau NR vẫn sửa tại chỗ hay cùng popup?
- **QA tạm:** GA-07 — cách đóng popup nhóm **ghi nhận thực tế** (không mặc định ✕ / Esc / nền mờ của G032:274, vốn là popup tên gợi nhớ).

### Q-11 — Gọi tên "Đặt tên gợi nhớ" (tooltip, NR) và "Đổi tên gợi nhớ" (tiêu đề popup G032) thống nhất thế nào?   [KHÔNG CHẶN — BA]
- **Trích:** DTNH-NR:34, :49, :60 vs G032:262, :207.
- **Hỏi:** Tooltip luôn "Đặt tên gợi nhớ" kể cả khi đã có tên (đang "đổi")? Tiêu đề popup giữ "Đổi tên gợi nhớ"?
- **QA tạm:** GA-09 — tooltip đúng chữ NR (cá nhân "Đặt tên gợi nhớ", nhóm "Đổi tên nhóm"); tiêu đề popup giữ baseline.

### Q-12 — AC-03 "Xác nhận / Enter": nút nào và Enter có submit không?   [MỘT PHẦN — BA]
- **Trích:** DTNH-NR:62 vs G032:64, :222 (nút **Lưu**), `INTAKE-G032.md`:114, :396, :546 (Enter / IME đã bỏ).
- **Hỏi:** (a) "Xác nhận" = nút **Lưu** của G032? (b) Enter có submit (cả khi đang gõ tiếng Việt qua bộ gõ)? (c) Enter ở popup đổi tên nhóm?
- **QA tạm:** nút Lưu = Xác nhận; vế Enter `Chờ Q-12`.

### Q-13 — Đổi tên nhóm từ hai nơi cùng lúc: sidebar đang sửa tại chỗ rồi click icon header; popup mở thì sidebar cập nhật ra sao?   [KHÔNG CHẶN — BA]
- **Trích:** DTNH-NR:35, :49 (cùng dữ liệu; giữ trạng thái sidebar).
- **Hỏi:** Khi sidebar đang ở chế độ sửa, click icon header mở popup: sidebar thoát chế độ sửa? Popup đang mở mà phiên khác đổi tên → popup / sidebar hiển thị gì?
- **QA tạm:** exploratory, ghi hành vi thực tế.

### Q-14 — Định dạng thông báo vs tin hệ thống chuẩn G036 BR19: có avatar / tên người đổi, mốc giờ, tách cụm, nhóm thu gọn?   [MỘT PHẦN — BA]
- **Trích:** DTNH-NR:50 (căn giữa, icon bút, chữ cố định) vs G036:152 (avatar nhỏ + tên đậm), :134 (đứng riêng), :111 (nhóm tin hệ thống thu gọn).
- **Hỏi:** (a) Có hiện người thực hiện không? (b) Có mốc giờ / ngày như mọi tin (G036 BR02-03)? (c) Có thể bị gom vào "nhóm tin hệ thống đang thu gọn"? (d) Ghim / trích dẫn / nhảy tới được không, menu thao tác tin có hiện cho thông báo không (NR chỉ nói không tương tác khi click icon + nội dung)?
- **QA tạm:** theo NR — assert căn giữa, icon bút, chữ cố định, tên đậm, click không làm gì; **không** assert avatar / tên người / thu gọn / mốc giờ / menu thao tác tin.

### Q-15 — Định nghĩa "thành công / thất bại"; hủy popup; đổi thành đúng tên cũ?   [KHÔNG CHẶN — BA]
- **Trích:** DTNH-NR:50, :65 ("thành công" / "thất bại"); G008:135 (Zalo xác nhận mới cập nhật).
- **Hỏi:** (a) "Thành công" = Zalo xác nhận (G008:135)? (b) Hủy / đóng popup không tạo thông báo (suy từ NR) — xác nhận. (c) Lưu đúng tên đang có (hoặc chỉ khác khoảng trắng): có thông báo, hay xem như không đổi? (d) Đổi tên thành công nhưng lưu thông báo lỗi: tên có đổi, toast thế nào?
- **QA tạm:** (a)(b) theo NR / G008; (c)(d) ghi hành vi thực tế.

### Q-16 — Hai nhân sự cùng đổi tên / đổi liên tiếp nhanh: số thông báo, thứ tự, tên cuối?   [KHÔNG CHẶN — BA + Dev]
- **Trích:** AC-08 (DTNH-NR:67) chỉ xét đổi tuần tự; G032:108 AF04 (lần lưu sau thắng) cho tên gợi nhớ.
- **Hỏi:** Hai người đổi gần như cùng lúc: mỗi lần thành công một thông báo theo thứ tự thành công? Tên nhóm cuối cùng lấy theo lần nào?
- **QA tạm:** exploratory; kỳ vọng tối thiểu: mỗi lần thành công đúng một thông báo, thông báo cũ không bị sửa tên.

### Q-17 — A11y: icon chỉ hiện khi hover thì dùng bàn phím / trình đọc thế nào?   [KHÔNG CHẶN — BA / QA lead]
- **Trích:** DTNH-NR:49 (hover là cách duy nhất NR nêu); NR chỉ nêu web desktop (DTNH-NR:31).
- **Hỏi:** (a) Tab tới header có hiện icon / focus được không? (b) Nhãn đọc của icon = tooltip? (c) Thông báo NR-02 có được trình đọc nhận (vùng thông báo) không? (d) Mức nghiệm thu a11y (WCAG 2.1 AA tạm?).
- **QA tạm:** case a11y ghi hành vi thực tế, mức AA tạm; không đánh Fail nếu NR không yêu cầu bàn phím — ghi nhận lỗi tiềm năng.

### Q-18 — Baseline: sidebar hiện đã có ✎ tên gợi nhớ / ✎ đổi tên nhóm chưa; "logic hiện tại" tên gợi nhớ là bản nào?   [MỘT PHẦN → GA-08 — Dev + BA]
- **Trích:** DTNH-NR:16, :47 ("hiện hỗ trợ") vs G011:17, :85, :186 ("ngoài scope sprint") và G032:193 ("thành phần mới, chưa có"); G011:68, :134 ("không đẩy lên Zalo") vs G032:137, :142 (ghi lên Zalo).
- **Hỏi:** Build kiểm thử có sidebar đủ chưa? Hành vi hiện tại theo G032 (1)?
- **QA tạm:** GA-08; Dev xác nhận build (yêu cầu Dev 1) trước khi thực thi.

### Q-19 — Trạng thái hội thoại đặc biệt: icon có hiện không?   [KHÔNG CHẶN — BA]
- **Trích:** NR chỉ nói "có quyền theo logic hiện tại" (DTNH-NR:63). Nhóm đã rời / bị xoá còn lịch sử (G003:321); khách chưa kết bạn vẫn đặt tên gợi nhớ được (G032:145); TK liên quan DELETED không chặn (G032:144); nhóm đã giải tán (G008:191).
- **Hỏi:** Với nhóm đã rời / bị xoá / giải tán (không còn đổi tên được), khách chưa kết bạn, hội thoại Admin xem nhưng không được gán: icon hiện, ẩn hay hiện rồi toast?
- **QA tạm:** theo logic sidebar hiện tại cho từng ca (so với sidebar; header phải khớp sidebar), ghi hành vi thực tế.

### Q-20 — Mức "automation regression" khi chưa có hạ tầng automation?   [KHÔNG CHẶN — Hồng / QA lead]
- **Trích:** Lane high-risk yêu cầu automation regression (RISK_LANES:181-182); config inline: automation chưa có.
- **Hỏi:** Chấp nhận "danh sách ứng viên automation" (hover / tooltip / thông báo / quyền) thay cho chạy thật không?
- **QA tạm:** liệt kê ứng viên trong plan, ghi chú "chưa chạy".

### Q-21…Q-23 — phát sinh ở plan (`wiki/qa/test-plans/TP-NR-DOI-TEN-NHANH.md` §5.3, bổ sung 2026-11-16)

#### Q-21 — Dev cấp gì để chạy được các ca cần can thiệp: baseline build trước NR, Zalo từ chối đổi tên có kiểm soát, tạo / khôi phục ngắt kết nối TK, xem bản ghi thông báo, kiểm quyền ở tầng dữ liệu, tạo lỗi 500 có kiểm soát?   [CHẶN thực thi — Dev]
- **Nguồn:** plan (TP §5.3); mục (f) bổ sung 2026-11-17 từ case loop 1. Gom 6 mục "Yêu cầu Dev" của §6.
- **Vì sao:** chưa có cam kết nào. Thiếu #2 → AC-06[2] nhánh Zalo từ chối không kiểm được; thiếu #1 → không phân định "thông báo trùng" (GA-02) và hồi quy so baseline; thiếu #5 → ma trận quyền chỉ phủ UI; thiếu #6 → nhánh lỗi 500 khi Lưu (toast E06 "Lỗi hệ thống. Vui lòng thử lại sau", giữ nội dung đang nhập — G032:124) không kích được từ UI.
- **Hỏi:** (a) Có giữ / dựng lại build + env **trước NR** (hoặc để QA chụp trước khi deploy) không? (b) Cách làm Zalo từ chối / không phản hồi đổi tên có kiểm soát (cờ, mock hub, TK bị hạn chế)? (c) Cách ngắt / nối lại kết nối TK Y có kiểm soát? (d) Nơi xem bản ghi thông báo đổi tên theo nhóm (log / DB / API) để đối chiếu số lượng? (e) Cách gọi / mô tả endpoint đổi tên nhóm + tên gợi nhớ để ép không quyền → từ chối + log? (f) **(= mục #6)** Cách tạo **lỗi 500 có kiểm soát** khi Lưu tên gợi nhớ (từ header) và khi đổi tên nhóm (cờ, mock, endpoint trả 500 theo yêu cầu) để kiểm toast lỗi hệ thống + giữ popup + tên không đổi + không thông báo?
- **QA tạm:** case viết đủ; chạy chưa có công cụ → `Blocked (Chờ Q-21)`, **không** `Chờ`, không tính vào Chờ.
- **Ảnh hưởng:** nhóm quyền (ép đường vào), đổi tên thất bại (AC-06[2]), **lỗi 500 khi Lưu tên gợi nhớ (AC-02[1], nhánh Negative)**, đối chiếu số thông báo (GA-02), entry.

#### Q-22 — Ai cấp TK Zalo thật + nhóm test (vai trưởng nhóm / thành viên / phó nhóm) + thiết bị; giới hạn tần suất đổi tên nhóm của Zalo?   [CHẶN thực thi — PO / Dev / QA lead]
- **Nguồn:** plan (TP §5.3).
- **Vì sao:** mỗi lần đổi tên nhóm / tên gợi nhớ là **thao tác thật lên Zalo** (G008:135, G032:142); case đếm thông báo (AC-08 và đổi liên tiếp) cần nhiều lần đổi và nhiều nhóm riêng; thiếu nhóm / vai → không dựng được ma trận quyền. Zalo có thể giới hạn hoặc khoá TK nếu đổi tên / tạo nhóm quá dày.
- **Hỏi:** (a) Nguồn TK test (SIM test, TK nội bộ) và được dùng TK cá nhân nhân viên không? (b) Cần tối thiểu **TK X + Y + ≥ 2 người thật mỗi nhóm; ≥ 6 nhóm** — ai tạo, giữ? (c) Có giới hạn / nguy cơ khoá TK khi đổi tên nhóm liên tiếp (vd ≥ 10 lần / giờ)? (d) Nhóm Zalo **có phó nhóm** không (nối Q-09)?
- **QA tạm:** thiếu → chỉ kiểm UI, không đạt flag `cross-service-e2e`; không automation đổi tên thật hàng loạt.
- **Ảnh hưởng:** mọi case Zalo thật.

#### Q-23 — Thời gian chờ chấp nhận được từ lúc Zalo xác nhận đổi tên đến lúc thông báo hiện ở phiên đang mở / phiên khác?   [KHÔNG CHẶN — BA / Dev]
- **Nguồn:** plan (TP §5.3).
- **Vì sao:** NR nói thông báo "tại thời điểm đổi tên thành công" (DTNH-NR:50) nhưng không nêu SLA; cần T_wait để poll, tránh assert theo giây (`flaky-risk`).
- **Hỏi:** (a) Ngưỡng tối đa (đề xuất ≤ 30 s)? (b) Thông báo hiện cho phiên **đổi** ngay lập tức (cùng lúc toast) hay có độ trễ? (c) Phiên khác đang offline rồi online lại — có thấy thông báo không?
- **QA tạm:** T_wait = 30 s, poll đến khi xuất hiện hoặc hết; ghi mốc giờ; không assert cứng.
- **Ảnh hưởng:** nhóm nhiều phiên / realtime (Q-04, GA-03).

### Q-24…Q-28 — phát sinh ở test case phần P1 (`wiki/qa/_backup/NR-DOI-TEN-NHANH_2026-11-16_parts/NR-DOI-TEN-NHANH-P1.md`; trước đây ở `wiki/qa/test-cases/_parts/`; bổ sung 2026-11-16; mã tạm `Q-P1-01…05`)

> P1 chỉ ghi trạng thái "Mở" và nhãn không chặn cho Q-26 (sau review 17/11 nâng lên MỘT PHẦN, xem Q-26); mức dưới đây lấy theo file P1: câu nào có case Expected `Chờ Q-P1-nn` → **MỘT PHẦN** (chặn nhóm case nêu). Nhóm ảnh hưởng ghi theo N1…N4 của P1 (N2 = đặt / đổi / gỡ tên gợi nhớ, N3 = đổi tên nhóm từ icon, N4 = quyền / đường vào), không ghi ID case tạm.

#### Q-24 (= Q-P1-01) — Hội thoại cá nhân chưa có tên gợi nhớ: xóa hết ô nhập (popup đang hiện sẵn tên Zalo) rồi bấm Lưu thì hệ thống làm gì?   [MỘT PHẦN — BA / Dev]
- **Nguồn:** test case P1 (nhóm N2). **Trích:** G032:139 (xoá trắng + Lưu = gỡ), :106 AF02, :219 (ô prefill tên Zalo khi chưa có tên gợi nhớ); AC-03 chỉ xét khách **đã có** tên gợi nhớ (DTNH-NR:62). G032 test case TC-G032-41 (`wiki/qa/test-cases/G032.md`:123) cũng đã nêu câu này.
- **Hỏi:** Đóng popup coi như không đổi, hiện toast, hay gọi ghi tên rỗng lên Zalo?
- **QA tạm:** viết bước; Expected `Chờ Q-24`.

#### Q-25 (= Q-P1-02) — Nhập toàn khoảng trắng: tên gợi nhớ sau khi trim rỗng thì coi là gỡ hay bị chặn; tên nhóm toàn khoảng trắng thì nút xác nhận mờ hay lưu thành tên rỗng?   [MỘT PHẦN — BA]
- **Nguồn:** test case P1 (nhóm N2, N3). **Trích:** G032:141 BR07 (trim + thu gọn khoảng trắng; không nói kết quả rỗng), G008:130-131, :302 BR17 (Lưu disabled khi ô **trống**; không nói toàn khoảng trắng), C10.
- **Hỏi:** (a) Tên gợi nhớ toàn khoảng trắng → gỡ tên hay chặn? (b) Tên nhóm toàn khoảng trắng → nút xác nhận mờ (disabled) hay lưu tên rỗng?
- **QA tạm:** viết bước; Expected `Chờ Q-25`. Liên quan Q-07(c) và Q-15(c).

#### Q-26 (= Q-P1-03) — Nhân sự không có quyền xem hội thoại / danh bạ có tới được header của hội thoại không; nếu không vào được thì kiểm AC-04[2] bằng cách nào; nhân sự chỉ có quyền danh bạ (C) vào hội thoại bằng đường nào?   [MỘT PHẦN (nâng từ KHÔNG CHẶN theo review 17/11, MF-2) — Dev / BA]
- **Nguồn:** test case P1 (nhóm N1, N4); nâng mức theo `REVIEW-NR-DOI-TEN-NHANH.md` MF-2. **Trích:** AC-04[2] (DTNH-NR:63); G032:140 BR06 (quyền xem hội thoại **hoặc** danh bạ — người không có cả hai có thể không tới được header); G003:307 (Admin / Owner thấy mọi hội thoại).
- **Hỏi:** (a) Đường nào (URL trực tiếp, thông báo, tìm kiếm) đưa người không quyền tới header? (b) Nếu không có đường nào, Dev cấp cách dựng trạng thái để kiểm "không hiện icon"? (c) Người chỉ có quyền danh bạ vào hội thoại bằng đường nào?
- **Vì sao nâng:** nhánh AC-04[2] hội thoại **cá nhân** có 5 case, tất cả phụ thuộc Q-26 (người không quyền phải tới được header, nếu không thì dừng, không tính Pass) hoặc `Blocked (Chờ Q-21 #5)` (ép đường vào). Coi nhánh này là "đã phủ" là overclaim.
- **QA tạm:** AC-04[2] nhánh cá nhân **phủ có điều kiện** (D tới được header — Q-26 a — hoặc ép đường vào cần Dev — Q-21 e); nếu không dựng được trạng thái → ghi "không kiểm được", **không** tính Pass AC-04[2]; nhánh nhóm khác trưởng nhóm vẫn `Chờ Q-09`.
- **Ảnh hưởng:** AC-04[2] (cá nhân), ma trận quyền (nối Q-09, Q-21 e).

#### Q-27 (= Q-P1-04) — Tên nhóm dài hơn 100 ký tự: chặn bằng cách nào và chữ báo lỗi nguyên văn là gì?   [MỘT PHẦN — BA]
- **Nguồn:** test case P1 (nhóm N3). **Trích:** G008:132, :437 ("không gõ thêm được" khi > 100 ký tự); G008:288 BR03 (tối đa 100 khi tạo nhóm); không nêu chữ báo lỗi.
- **Hỏi:** Cắt ngay tại ô nhập, nút xác nhận mờ, hay báo lỗi sau khi bấm; chữ báo lỗi nguyên văn?
- **QA tạm:** viết bước; Expected `Chờ Q-27` cho cơ chế chặn / chữ lỗi; phần "không lưu được tên > 100" chắc. Liên quan Q-07(a).

#### Q-28 (= Q-P1-05) — Nhân sự đang mở hội thoại / popup mà bị gỡ quyền: icon có ẩn ngay theo thời gian thực không; popup đóng ngay hay chỉ báo khi bấm xác nhận; chữ toast nguyên văn?   [MỘT PHẦN — BA / Dev]
- **Nguồn:** test case P1 (nhóm N4). **Trích:** G011:115 E03 (toast "Bạn không có quyền thực hiện thao tác này" + log), G032:120 E02; AC-04 chỉ xét lúc hover (DTNH-NR:63).
- **Hỏi:** (a) Icon ẩn ngay (realtime) hay chỉ khi tải lại / hover lại? (b) Popup đang mở: đóng ngay hay chỉ báo khi bấm xác nhận? (c) Chữ toast nguyên văn khi bấm?
- **QA tạm:** viết bước; Expected `Chờ Q-28`. Liên quan Q-09, Q-21(e).

### Q-29…Q-32 — phát sinh ở test case phần P2 (`wiki/qa/_backup/NR-DOI-TEN-NHANH_2026-11-16_parts/NR-DOI-TEN-NHANH-P2.md`; trước đây ở `wiki/qa/test-cases/_parts/`; bổ sung 2026-11-16; mã tạm `Q-P2-01…04`; cả bốn KHÔNG CHẶN)

#### Q-29 (= Q-P2-01) — Nguyên văn toast thành công khi đổi tên nhóm (từ header và từ sidebar) là gì?   [KHÔNG CHẶN — BA / Dev]
- **Nguồn:** test case P2. **Trích:** G008 / G011 không ghi nguyên văn toast thành công; NR chỉ nói "giữ nguyên toast message hiện tại" (DTNH-NR:37, :50, :65).
- **QA tạm:** case so với baseline trước NR (ảnh chụp); không assert chữ cụ thể. Liên quan R8 và yêu cầu baseline (Q-21 a).

#### Q-30 (= Q-P2-02) — Thông báo đổi tên nhóm xếp vị trí theo mốc nào khi có tin khách đến đúng lúc Zalo đang xác nhận (mốc Zalo xác nhận hay mốc Gopany ghi nhận)?   [KHÔNG CHẶN — BA / Dev]
- **Nguồn:** test case P2. **Trích:** NR chỉ nói "tại thời điểm đổi tên thành công" (DTNH-NR:50); §2.2 (vị trí theo thứ tự thời gian).
- **QA tạm:** exploratory, ghi mốc giờ + thứ tự thực tế; không assert cứng. Liên quan Q-16, Q-23.

#### Q-31 (= Q-P2-03) — Thông báo đổi tên nhóm của NR này có thuộc "thông báo hệ thống mới trong dòng hội thoại" làm ẩn trạng thái / avatar người đã xem dưới tin gửi đi trước đó không?   [KHÔNG CHẶN — BA]
- **Nguồn:** test case P2. **Trích:** NR11:94, :115, :171 (thông báo hệ thống mới làm ẩn trạng thái / avatar). Thu hẹp Q-08 của `INTAKE-NR-DA-XEM-TIN-GUI.md` (§4A-B).
- **QA tạm:** theo NR11 — thông báo NR-02 làm ẩn avatar người xem (R7); ghi hành vi thực tế; case dùng `[giả định Q-31]` ngay trong Expected (review SF-7).

#### Q-32 (= Q-P2-04) — Có cho bôi đen / sao chép chữ trong thông báo đổi tên không, hay "chỉ dùng để hiển thị" nghĩa là cấm cả việc chọn chữ?   [KHÔNG CHẶN — BA]
- **Nguồn:** test case P2. **Trích:** AC-07 (DTNH-NR:66: "Icon bút và nội dung chỉ dùng để hiển thị thông tin").
- **QA tạm:** ghi hành vi thực tế; AC-07 chắc chỉ ở "click không mở popup, không chỉnh sửa".

### Tóm tắt bảng Q

**32 câu**: Q-01…Q-20 (intake), Q-21…Q-23 (phát sinh ở plan), Q-24…Q-32 (phát sinh ở test case P1 / P2). Câu mới đánh tiếp từ Q-33. (Q-21 có thêm mục Dev #6 ngày 17/11, số câu không đổi.)

| Mức | Câu |
|---|---|
| **[CHẶN toàn cục → GA]** | **Q-01** (vùng hover → GA-01), **Q-02** (thông báo cũ / trùng → GA-02) |
| **[CHẶN nhóm case]** | **Q-09** (quyền đổi tên nhóm — case quyền nhóm, AC-04[2] nhóm, ma trận security) |
| **[CHẶN thực thi]** (thiết kế được, chạy `Blocked`, không `Chờ`) | **Q-21** (Dev: baseline, Zalo từ chối, ngắt kết nối, log, endpoint quyền, **lỗi 500 có kiểm soát**), **Q-22** (PO / Dev / QA lead: TK Zalo thật, ≥ 6 nhóm, vai, giới hạn tần suất) |
| [MỘT PHẦN] (13) | Q-03, Q-04 (→ GA-03), Q-07, Q-08 (→ GA-06), Q-10 (→ GA-07), Q-12, Q-14, Q-18 (→ GA-08), Q-24, Q-25, **Q-26** (nâng từ KHÔNG CHẶN theo review 17/11 — AC-04[2] nhánh cá nhân phủ có điều kiện), Q-27, Q-28 |
| [KHÔNG CHẶN] | Q-05 (→ GA-04), Q-06 (→ GA-05), Q-11 (→ GA-09), Q-13, Q-15, Q-16, Q-17, Q-19, Q-20, Q-23, Q-29, Q-30, Q-31, Q-32 |

Người trả lời: **BA** = Q-01…Q-03, Q-05…Q-15, Q-17, Q-19, Q-25, Q-27, Q-31, Q-32; **BA + Dev** = Q-02, Q-03, Q-04, Q-16, Q-23, Q-24, Q-28, Q-29, Q-30; **Dev** = Q-21; **Dev + BA** = Q-18, Q-26; **PO / Dev / QA lead** = Q-22; **Hồng / QA lead** = Q-17 (một phần), Q-20. Q chặn thực thi (không chặn thiết kế): **Q-21** (baseline build, công cụ Dev, §6) và **Q-22** (TK + nhóm thật).

## 9. Giả định minh bạch (cho Q ảnh hưởng toàn cục / rộng) — **Hồng duyệt hết GA-01…GA-09 ngày 16/11/2026**

Mỗi case dùng giả định ghi câu điều kiện ở cột Note (ví dụ `[giả định GA-01]`); BA trả lời khác → chỉ đổi bước / Expected của nhóm case nêu, không đổi hàng loạt. Plan không thêm GA mới (TP §1.4); Q-21…Q-32 không cần GA.

| GA | Trạng thái |
|---|---|
| GA-01 … GA-09 | **Hồng duyệt 16/11** |

- **GA-01 (Q-01) — Hồng duyệt 16/11:** "Khu vực đầu hội thoại" = **toàn bộ thanh header** của khung chat giữa (avatar, tên, dòng số thành viên của nhóm, hàng icon thao tác; G003:445-450). Hover bất kỳ điểm nào trong thanh này → icon hiện cạnh tên; rời thanh → ẩn. Thanh ghim, vùng tin nhắn, sidebar **không** thuộc vùng. Tên dài bị cắt `…` thì icon vẫn thấy (tương tự G032:199). *Nhóm có điều kiện:* AC-01, AC-04, NR-01. *Ghi chú 17/11 (không đổi nội dung đã duyệt):* G003:447-449 chỉ liệt tên + dòng số thành viên + hàng icon, **chưa liệt avatar** — vế "avatar" của GA-01 chỉ áp nếu header thực tế có avatar (Q-01 a); case rê vào avatar đánh `❓`.
- **GA-02 (Q-02) — Hồng duyệt 16/11:** Thông báo NR-02 là **một** dòng mới Gopany hiển thị mỗi lần đổi tên thành công từ header / sidebar; kỳ vọng "đúng một thông báo mỗi lần" (AC-06[1], AC-08). Nếu thực tế còn thông báo hệ thống thứ hai cho cùng lần đổi (do Zalo đồng bộ về), case **ghi nhận thực tế** (Defect hoặc Q cho BA), không đổi kỳ vọng hàng loạt. Trước khi thực thi chạy 1 lần đổi tên nhóm trên baseline trước NR để biết hiện trạng.
- **GA-03 (Q-04) — Hồng duyệt 16/11:** Thông báo hiện **realtime** cho mọi nhân sự / phiên có quyền xem hội thoại nhóm đó (cùng TK nguồn + nhóm), như cập nhật tên (G032:148 làm tham chiếu); phiên mở sau vẫn thấy. Hội thoại của TK nguồn khác: `Chờ Q-04`.
- **GA-04 (Q-05) — Hồng duyệt 16/11:** NR này **không đổi** preview danh sách; case chỉ kiểm tên nhóm cập nhật (AC-05) và "preview không đổi so với baseline" (NRDS:72, :115), không assert nguyên văn preview.
- **GA-05 (Q-06) — Hồng duyệt 16/11:** Thông báo NR-02 là tin hệ thống: **không** cộng chưa đọc, **không** đẩy push / chuông (G029:91, :142), không đổi badge.
- **GA-06 (Q-08) — Hồng duyệt 16/11:** TK ngắt kết nối: icon **vẫn hiện** theo quyền, click → toast chặn theo logic hiện tại (G032:110, :121; G011:116, :201), **không mở popup**, không tạo thông báo.
- **GA-07 (Q-10) — Hồng duyệt 16/11:** "Popup Đổi tên nhóm" = màn đổi tên nhóm hiện có của sidebar (G008:129-135: ô prefill tên hiện tại, Lưu disabled khi trống, 1-100 ký tự). Case chỉ assert phần NR nêu (mở đúng nhóm, prefill đúng, đóng không lưu, thành công → thông báo); nút / Esc / Enter / nền mờ **ghi nhận thực tế**.
- **GA-08 (Q-18) — Hồng duyệt 16/11:** "Logic hiện tại" tên gợi nhớ = **G032 (1)** (hiệu lực; ghi lên Zalo, 40 ký tự, BR06 quyền, BR10 CONNECTED); G011:68, :134 ("không đẩy lên Zalo") là chữ cũ. Build kiểm thử coi là đã có sidebar đủ; Dev xác nhận.
- **GA-09 (Q-11 + DTNH-NR:73) — Hồng duyệt 16/11:** Tooltip luôn **Đặt tên gợi nhớ** (cá nhân) / **Đổi tên nhóm** (nhóm), kể cả khi đã có tên; chữ thông báo đúng NR: **Tên nhóm đã đổi thành "{Tên nhóm mới}"**; **không backfill** (chỉ các lần đổi sau khi có build). Tiêu đề popup tên gợi nhớ giữ baseline G032 (**Đổi tên gợi nhớ**).

## 10. Rủi ro

| # | Rủi ro | Mức | Ứng phó |
|---|---|---|---|
| RK-01 | **Sinh trùng thông báo** (NR-02 + thông báo Zalo đồng bộ về) hoặc mất thông báo khi Zalo xác nhận chậm (Q-02, Q-03) | Cao | GA-02; đối chiếu log bản ghi (yêu cầu Dev 4, Q-21 d); baseline trước NR |
| RK-02 | **Quyền đổi tên nhóm lệch ba spec** → icon hiện / ẩn sai, hoặc lộ lối vào cho người không quyền (Q-09); AC-04[2] cá nhân có thể không kiểm được nếu người không quyền không tới header (Q-26) | Cao | Case ma trận vai; ép đường vào ẩn → từ chối + log; hỏi BA chốt bản quyền; Dev dựng trạng thái "không quyền" (Q-26 b, Q-21 e) |
| RK-03 | **Header vỡ bố cục** (tên dài, hàng icon, thanh ghim, popup cảnh báo ngắt kết nối) | Trung bình | R3; case tên dài + panel hẹp (tương tự G032:199) |
| RK-04 | **Hai lối vào không thống nhất** (header ẩn icon, sidebar toast / ẩn) hoặc popup khác sidebar (Đ-06, Đ-08, Q-13) | Trung bình | Case so header ↔ sidebar cùng ca |
| RK-05 | **Regression DXTG / G036** do thông báo mới và nhóm dữ liệu dùng chung (X5, X6, §4A-C) | Trung bình | Dùng nhóm riêng DTNH; báo orchestrator rà baseline R9 của DXTG |
| RK-06 | **Flaky:** hover + tooltip, realtime nhiều phiên, đổi liên tiếp (Q-16, Q-23) | Trung bình | Không assert theo giây; T_wait cấu hình; ca đua thời gian giữ exploratory |
| RK-07 | **Chưa có build / baseline** và Zalo từ chối / lỗi 500 có kiểm soát (Q-18, Q-21, §6) | Trung bình | Yêu cầu Dev 1-2 và 6; case viết đủ, thực thi Blocked tới khi có |
| RK-08 | Automation chưa có hạ tầng nhưng lane high-risk đòi automation regression (Q-20) | Thấp–TB | Chỉ lập ứng viên; Hồng / QA lead chốt |
| RK-09 | **Zalo giới hạn / khoá TK test** khi đổi tên nhóm dày hoặc thiếu TK + nhóm thật (Q-22) | Cao | Giãn nhịp, không automation đổi tên thật hàng loạt; TK dự phòng; thiếu → chỉ kiểm UI, ghi nhận không đạt cross-service |

## 11. Viết được ngay (không chờ BA)

- **Hiển thị / tương tác icon:** AC-01[1][2][3] (áp GA-01), tooltip đúng chữ (GA-09), icon giữ khi con trỏ trên icon, ẩn khi rời; icon không xuất hiện ở Danh bạ (DTNH-NR:42).
- **Tên gợi nhớ:** AC-02[1][2], AC-03 (nút Lưu; trừ Enter); phủ định: đặt / đổi / gỡ không tạo thông báo (DTNH-NR:41, :62); header / sidebar / danh sách cập nhật cùng tên.
- **Đổi tên nhóm:** AC-05 với trưởng nhóm (cả ba spec đồng ý có quyền), cập nhật tên ở header, sidebar, danh sách (AC-05).
- **Thông báo:** AC-06[1] (tên in đậm, căn giữa, icon bút, giữ toast), AC-06[2] (ngắt kết nối, mất mạng, không quyền → không thông báo), AC-07, AC-08, thông báo từ cả header và sidebar; không backfill.
- **Trạng thái sidebar:** mở popup khi sidebar đóng và mở, giữ nguyên trạng thái (DTNH-NR:49).
- **Regression** R1-R9.
- **Viết bước, Expected `Chờ`:** Q-03 (đổi từ app Zalo / người khác), Q-04 (TK nguồn khác), Q-07 (cắt / ngắt dòng), Q-09 (phó nhóm / Admin / thành viên thường), Q-12 (Enter), Q-14 (avatar / tên người đổi, thu gọn, menu thao tác tin), Q-15 (đổi đúng tên cũ), Q-24 (xoá hết khi chưa có tên gợi nhớ), Q-25 (toàn khoảng trắng), Q-27 (tên nhóm > 100), Q-28 (mất quyền khi đang mở).
- **Phủ có điều kiện (không tính "đã phủ" đủ):** **AC-04[2] nhánh cá nhân** — phụ thuộc Q-26 (người không quyền tới được header) hoặc `Blocked (Chờ Q-21 #5)`; nếu không dựng được thì ghi "không kiểm được", không tính Pass.
- **Cần Dev / môi trường (`Blocked`, không `Chờ`):** AC-06[2] do Zalo từ chối (E04), ép quyền ở tầng dữ liệu, số lượng thông báo theo log (RK-01), **lỗi 500 khi Lưu tên gợi nhớ / đổi tên nhóm (E06, mục #6)** — Q-21; mọi case Zalo thật — Q-22.

## 12. Kết quả intake (output block)

```yaml
status: high-risk-confirmed   # Hồng xác nhận 16/11/2026: giữ high-risk, tiếp Phase 2-3 ngay (shift-left)
confirmedAt: 2026-11-16
confirmedBy: Hồng
featureId: "NR-DOI-TEN-NHANH"
caseCode: "DTNH"
lane: high-risk
pipeline:   # trạng thái 2026-11-17 (intake này là bản Phase 1, cập nhật theo bước sau)
  phase: "3 xong; review loop 1: 95/100 pass, case 231 (A 192 / B 39); chờ ghi wiki + commit"
  plan: "wiki/qa/test-plans/TP-NR-DOI-TEN-NHANH.md"
  testCases: "wiki/qa/test-cases/NR-DOI-TEN-NHANH.md (231 case sau loop 1: A 192 / B 39; Chờ 39; Blocked Chờ Q-21: A 16 / B 1)"
  review: "wiki/qa/reviews/REVIEW-NR-DOI-TEN-NHANH.md — loop 1: 95/100 pass (case 231: A 192 / B 39); loop 0: 89/100, gate pass, 0 critical/high, 3 must-fix medium, 10 should-fix, 3 nit"
flags: [security-test, regression-scope, cross-service-e2e, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ NR-01, NR-02 + AC-01..AC-08 + exploratory + a11y + automation regression (automation chỉ danh sách ứng viên, chưa có hạ tầng; scope đã xác nhận 16/11)"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, security-test]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-test-data, qa-defect, qa-exit-criteria]   # qa-api-test chỉ khi Dev có contract; không qa-testcase-mobile
traceAxes: "NR-01, NR-02 (trục chính) · AC-01..AC-08 -> NR (§2.1) · quy tắc không AC riêng (§2.2) · căn cứ logic hiện tại C1..C14 (§2.3)"
questions: 32   # Q-01..Q-20 intake; Q-21..Q-23 phát sinh ở plan; Q-24..Q-32 phát sinh ở test case P1 / P2 (bổ sung 2026-11-16)
blockingQuestions: [Q-01, Q-02, Q-09, Q-21, Q-22]   # Q-01, Q-02 chặn toàn cục -> GA-01, GA-02; Q-09 chặn nhóm case quyền nhóm; Q-21, Q-22 chặn THỰC THI (không chặn thiết kế)
partialQuestions: [Q-03, Q-04, Q-07, Q-08, Q-10, Q-12, Q-14, Q-18, Q-24, Q-25, Q-26, Q-27, Q-28]   # 13; Q-26 nâng từ KHÔNG CHẶN theo review 17/11 (MF-2)
devTools: 6   # Q-21: (1) baseline (2) Zalo từ chối (3) ngắt kết nối (4) log thông báo (5) endpoint quyền (6) lỗi 500 có kiểm soát — #6 bổ sung 2026-11-17
assumptions: [GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-07, GA-08, GA-09]   # Hồng duyệt hết 16/11/2026
discrepancies: 10   # Đ-01..Đ-10
crossImpact: "§4A — 8 logic cũ bị lật / lệch (X1..X8), 6 Q cũ thu hẹp / mở lại, 6 nhóm case / plan bị ảnh hưởng"
reason: "NR thêm lối vào mới (icon hover ở header) cho đổi tên gợi nhớ + đổi tên nhóm và thông báo hệ thống trong đoạn chat. Quyền và logic giữ nguyên nên không có hard gate; 4 flag (security-test do icon là lối vào mới + quyền nhóm lệch ba spec, regression-scope, cross-service-e2e do ghi lên Zalo, flaky-risk do realtime + hover) -> high-risk theo luật đếm. Hồng giữ high-risk (16/11/2026)."
nextAction:
  - "Review loop 1: 95/100 pass (loop 0: 89); chờ ghi wiki + commit; intake đã sửa phần của mình (SF-2, SF-3, SF-4, SF-5, SF-10b, MF-2 Q-26; Q-21 thêm mục Dev #6)"
  - "Gửi Q-01..Q-32 + Đ-01..Đ-10 cho BA / Dev song song; ưu tiên BA: Q-09, Q-02, Q-01, Q-10, Q-14, Q-12, Q-24, Q-25, Q-27, Q-28; ưu tiên Dev / PO: Q-21, Q-22, Q-26, Q-18, Q-02, Q-03"
  - "Q chặn toàn cục (Q-01, Q-02) dùng GA-01, GA-02 (Hồng duyệt) có câu điều kiện ở Note, KHÔNG Chờ hàng loạt; case vai khác trưởng nhóm viết bước, Expected 'Chờ Q-09'; case cần công cụ / TK thật ghi 'Blocked (Chờ Q-21 / Q-22)', không tính vào Chờ"
  - "Dùng nhóm dữ liệu riêng cho DTNH (không dùng lại G4 của DXTG); báo orchestrator rà baseline R9 của NR-DA-XEM-TIN-GUI sau khi NR này lên"
```

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-16 | QA (qa-intake-classifier) | Tạo intake lần đầu cho NR "Bổ sung thao tác đổi tên nhanh và thông báo đổi tên nhóm trong hội thoại" (Approved 15/10/2026): nguồn + AC-source, bảng NR-01 / NR-02 / AC-01…AC-08, căn cứ "logic hiện tại" C1…C14 (G032 (1), G011, G008, G026, G003), flag + lane (high-risk theo đếm 4 flag, 0 hard gate), 10 điểm vênh, ảnh hưởng chéo (8 logic lật / lệch, 6 Q cũ, case / plan bị ảnh hưởng), 20 câu hỏi (CHẶN: Q-01, Q-02 toàn cục → GA; Q-09 nhóm case), 9 giả định, môi trường + dữ liệu, black-box / cần Dev, regression, rủi ro. |
| 2026-11-16 | QA (điều phối) | Hồng xác nhận gate: giữ lane high-risk, chọn "Tiếp Phase 2–3 ngay" (shift-left); case vai khác trưởng nhóm ghi `Chờ Q-09`, Q-01 / Q-02 xử lý bằng GA. Hồng **duyệt GA-01…GA-09**. Cập nhật `status: high-risk-confirmed`, ghi chú gate (đầu file, §3), §9 (GA "Hồng duyệt 16/11"), §12; nội dung Q / Đ / ảnh hưởng chéo giữ nguyên. |
| 2026-11-16 | QA (điều phối) | Bổ sung 12 câu hỏi vào §8: Q-21…Q-23 phát sinh ở plan (`TP-NR-DOI-TEN-NHANH.md` §5.3; Q-21, Q-22 CHẶN thực thi, Q-23 không chặn); Q-24…Q-28 từ test case P1 (`Q-P1-01…05`; Q-26 không chặn, Q-24 / 25 / 27 / 28 MỘT PHẦN theo các case `Chờ`); Q-29…Q-32 từ test case P2 (`Q-P2-01…04`, đều không chặn). Cập nhật bảng tóm tắt Q (32 câu), người trả lời, §6 (gom Q-21), §10 (RK-06, RK-07, thêm RK-09), §11, §12 (questions 32, blockingQuestions, partialQuestions, nextAction). Chưa thêm Q-33 trở đi (chờ báo từ bước gộp). |
| 2026-11-17 | QA (điều phối) | Sửa theo `REVIEW-NR-DOI-TEN-NHANH.md` (loop 0: 89/100 pass): (1) **MF-2** nâng **Q-26 từ KHÔNG CHẶN lên MỘT PHẦN** (AC-04[2] nhánh cá nhân phủ có điều kiện Q-26 hoặc Blocked Q-21 #5) — cập nhật Q-26, bảng tóm tắt Q (13 câu MỘT PHẦN), §6, §10 (RK-02), §11, §12 (`partialQuestions`); (2) **SF-5** §9 "TP §1.5" → "TP §1.4"; (3) **SF-3** `phase` frontmatter + khối trạng thái pipeline + §12 `pipeline`; đường dẫn `test-cases/_parts/` → `wiki/qa/_backup/NR-DOI-TEN-NHANH_2026-11-16_parts/` ở tiêu đề Q-24…Q-28 và Q-29…Q-32; (4) **SF-4** thêm R9 (= X-R9 DTNH, khác "R9 của DXTG") vào §7 và §11 (R1-R9); (5) **SF-2** "banner Ngắt kết nối (G003:266)" → "popup cảnh báo … (G003:266 E02)" ở Q-01 (b) và RK-03; (6) **SF-10 (b)** Q-01 (a) hỏi header có avatar không + C14 / GA-01 ghi chú G003:447-449 chưa liệt avatar (nội dung GA-01 đã duyệt giữ nguyên); thêm Q-10 QA tạm "cách đóng popup nhóm ghi nhận thực tế" (MF-1), Q-14 (d) menu thao tác tin (SF-1), Q-31 `[giả định Q-31]` trong Expected (SF-7). **Loop 1:** bổ sung vào **Q-21** mục Dev **#6 "tạo lỗi 500 có kiểm soát khi Lưu tên gợi nhớ / đổi tên nhóm"** (toast E06 G032:124; case loop 1 mới ghi `Blocked (Chờ Q-21)`): cập nhật tiêu đề / Vì sao / Hỏi (f) / Ảnh hưởng của Q-21, §6, §10 (RK-07), §11, §12 (`devTools: 6`), bảng tóm tắt Q, ghi chú C6 (E06 = G032:124); số liệu case loop 1: **231 case (A 192 / B 39), Chờ 39, Blocked Q-21 A 16 / B 1** (loop 0: 228; A 189 / B 39; Chờ 37; Blocked 16), intake không trích ID case cụ thể (≥ 49 dịch +3) nên không đổi ID. **Kết quả review loop 1: 95/100 pass (loop 0: 89), case 231 (A 192 / B 39), chờ ghi wiki + commit** — cập nhật `phase` frontmatter, khối trạng thái đầu file, §12 `pipeline` và `nextAction`. Phần còn lại giữ nguyên. |
