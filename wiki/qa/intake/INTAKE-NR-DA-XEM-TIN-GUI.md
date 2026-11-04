---
featureId: NR-DA-XEM-TIN-GUI
caseCode: DXTG
title: "[Zalo Chat] Hiển thị người đã xem tin nhắn gửi đi"
sourceDoc: "tailieu/[NR] [ZALO CHAT] Hiển thị người đã xem tin nhắn gửi đi (2).md (New Request, 30/10/2026, BA Nguyễn Thị Phương Thảo, Status Draft, ID —; đọc dòng 1-190, dòng 191 là ảnh base64)"
specDependencies: "tailieu/G003 - Chat.md (v1.11) · tailieu/G036 - Giao diện khung hội thoại.md (v1.0) · tailieu/[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md · tailieu/G014 - Ghim tin nhắn (2).md · tailieu/G009 - Tính năng bổ sung Chat.md · tailieu/G032 - Đổi tên gợi nhớ (1).md · tailieu/G008 - Quản lý nhóm.md · tailieu/[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (1).md · tailieu/G002 - Chia sẻ tài khoản Zalo cho Staff.md · tailieu/G006 - Đồng bộ dữ liệu.md · tailieu/G031 - Đồng bộ hội thoại sau khi liên kết tài khoản.md"
uiReference: wiki/qa/features/NR-DA-XEM-TIN-GUI/ui-popup-thong-tin-tin-nhan.png
createdBy: QA
createdAt: 2026-11-04
updatedBy: QA
updatedAt: 2026-11-04
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-confirmed
confirmedAt: 2026-11-04
confirmedBy: Hồng (quyết định thường trực 2026-10-30)
lane: high-risk
---

# INTAKE — NR-DA-XEM-TIN-GUI Hiển thị người đã xem tin nhắn gửi đi

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case.
> **Quy ước trích dẫn:** `NRDX:<dòng>` = dòng trong file NR. `G003:`, `G036:`, `G014:`, `G009:`, `G008:`, `G002:`, `G006:`, `G031:` = dòng trong file hiện hành cùng mã trong `tailieu/`. `G032:` = `G032 - Đổi tên gợi nhớ (1).md` (bản hiệu lực; **không** dùng "G032 - Đặt tên gợi nhớ.md"). `CRTH:` = `[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md`. `CRLS:` = `[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (1).md`.
> **Quy ước project đã áp dụng (giống `INTAKE-G034.md`):** (1) Không có `wiki/features/FEAT-*.md`, không có `.project-config.yml` → config inline; featureId = `NR-DA-XEM-TIN-GUI`, mã case 4 chữ = `DXTG`; không claim, không tick FEAT §4.4. BR/AC trong NR là AC-source, không trả `blocked-no-ac`. (2) File trong `tailieu/` là bản **duy nhất và hiện hành**; spec khác chưa phản ánh NR = **spec chưa cập nhật** → câu hỏi BA (Đ-xx = điểm vênh giữa tài liệu, Q-xx = câu hỏi). (3) Trục truy vết: BR-01…BR-17, kèm bảng AC-01…AC-29 → BR. (4) Q chặn một nhóm case → case viết được, Expected ghi `Chờ Q-nn`; Q chặn toàn cục → giả định minh bạch (§9), không `Chờ` hàng loạt. Q đánh số liên tục từ Q-01; plan / case đánh tiếp. (5) Gate high-risk: Hồng đã chốt thường trực 2026-10-30 là tiếp Phase 2–3 shift-left → `high-risk-confirmed`, không dừng.

## 1. Nguồn và AC-source (B1)

- **AC-source = NR (2)**: §6 Business Rules BR-01…BR-17 (NRDX:131-147), §7 Acceptance Criteria AC-01…AC-29 dạng Given/When/Then (NRDX:153-181), bổ trợ bởi §4 Functional Description (NRDX:50-97) và §5 UI Specification (NRDX:99-125). Đủ để suy ra kỳ vọng. **Không `blocked-no-ac`.**
- NR **không có** mục Exception, State machine, Data model, API contract. Change Log trống (NRDX:183-187). Status **Draft**, ID "—", Priority "—", Requested by "—" (NRDX:5-10). Chưa biết build / Dev assignee.
- **Ảnh UI** (đã tách khỏi dòng 191): `wiki/qa/features/NR-DA-XEM-TIN-GUI/ui-popup-thong-tin-tin-nhan.png` — popup "Thông tin tin nhắn", icon ✕ góc phải, vùng xem trước 1 tin văn bản (tên "Lan Anh", avatar trái trong bong bóng, "Hôm nay • 09:30"), vùng **Đã xem (6)**, lưới 3 cột × 2 hàng (avatar trái, tên phải), nền phía sau làm mờ. Ảnh chỉ có ca desktop, tin văn bản, 6 người xem; **không** có ảnh avatar dưới tin, `+N`, menu, mobile, tin thu hồi.
- Phạm vi: tin **gửi đi** trong hội thoại cá nhân + nhóm, **web desktop + mobile** (NRDX:30); gồm tin gửi qua Zalo Chat và tin gửi từ app Zalo được đồng bộ về (NRDX:36). Giữ nguyên logic nhân sự đã đọc tin đến, gửi tin, thu hồi, xem ảnh thu hồi (NRDX:37).
- Ngoài phạm vi (NRDX:41-46): người đã đọc tin người khác gửi đến · danh sách người **chưa** xem / nhãn Chưa đọc · bật/tắt trạng thái đã xem trên Zalo Chat · số lượng + danh sách cho hội thoại **cá nhân** · trả lời / cảm xúc / chuyển tiếp tin thu hồi · thời gian xem.

| Spec liên quan | Trong `tailieu/`? | Dùng để |
|---|---|---|
| G003 v1.11 | Có | Trạng thái gửi §7 (G003:329-341), thu hồi UC-06 + BR06/BR09/BR19 (G003:181-187, :302-315), menu tin §10 (G003:455-474), AF04 "trạng thái đã xem" nhóm (G003:249), quyền BR12 (G003:308), AF05 tin từ điện thoại (G003:253-256) |
| G036 v1.0 (Draft) | Có | Nơi duy nhất quy định hiển thị tin (G036:25): BR20 tin thu hồi (G036:153), BR21 menu "…" (G036:154), BR24 ô trạng thái gửi (G036:157), BR26/BR27 cuộn + đánh dấu đã đọc (G036:159-160), BR28 cảm ứng (G036:161), §10D hàng sticker (G036:221-228) |
| CR thu hồi ảnh/file | Có | Ảnh thu hồi đen trắng + nhãn trong chat, mở viewer (CRTH:15, :82-83), không mở lại trả lời/phản ứng/chuyển tiếp (CRTH:47, :226) |
| G014 | Có | "Bỏ ghim" vẫn hiện trên tin thu hồi đang ghim (G014:404, :365) |
| G009 | Có | Icon react / reply ẩn trên tin thu hồi (G009:206, :232) |
| G032 (1) | Có | Tên gợi nhớ cấp workspace, thay tên Zalo ở mọi nơi hiển thị (G032:135, :138), realtime (G032:148) |
| G008 | Có | Thông báo hệ thống rời nhóm, rời im lặng (G008:192, :429-430), read-only sau rời / giải tán (G008:296-297) |
| CR lịch sử nhóm | Có | Toggle "Thành viên mới xem được tin gửi gần đây" ON = xem **toàn bộ** lịch sử (CRLS:49-52) |
| G002 v1.2 | Có | Thu hồi chia sẻ (G002:143, :165), xoá TK = hard delete (G002:140), kết nối lại bằng QR = TK mới (G002:141) |
| G006 / G031 | Có | G006 chỉ đồng bộ thẻ + danh bạ (G006:157-195), **không** có tin / dữ liệu đọc; G031 đồng bộ tin "không đụng đã đọc" (G031:121), tự tiếp tục khi gián đoạn (G031:124) |
| Logic "nhân sự đã đọc tin khách gửi đến" (NRDX:14, :37) | **Không có đặc tả riêng** | G003 chỉ có vài dòng mơ hồ (G003:249, :474, :615-616) → Q-02 |

## 2. Trục truy vết

### 2.1 Business Rule (trục chính) — 17

| BR | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| BR-01 | Nguồn ghi nhận | Chỉ hiển thị khi có dữ liệu hợp lệ từ Zalo; phụ thuộc cài đặt riêng tư hai phía; không tự báo "người nhận tắt đã xem", không đổi cài đặt Zalo | NRDX:131 |
| BR-02 | Danh sách theo tin | Lưu theo từng tin trong hội thoại của từng tài khoản nguồn; tách dữ liệu giữa tài khoản nguồn kể cả cùng nhóm; không gộp giữa các tin | NRDX:132 |
| BR-03 | Cách đếm | Mỗi TK Zalo tính 1 lần / tin; đọc lại, nhiều thiết bị, receipt gửi lại không tăng; không tính TK nguồn và nhân sự dùng chung TK nguồn | NRDX:133 |
| BR-04 | Điều kiện avatar | 4 điều kiện đồng thời: tin của TK nguồn · cuối toàn hội thoại · gửi thành công · ≥1 người xem hợp lệ. Chưa thu hồi: avatar thay Đã gửi; thu hồi: dưới nhãn, màu bình thường; Đang gửi / Lỗi gửi: không avatar | NRDX:134 |
| BR-05 | Nội dung mới | Ẩn avatar ngay khi có: tin mới của TK nguồn · của khách · của thành viên nhóm · thông báo hệ thống mới. Không chuyển avatar sang tin khác; giữ dữ liệu tin trước | NRDX:135 |
| BR-06 | Cuộn + cập nhật tin có sẵn | Cuộn tải lịch sử, cập nhật cảm xúc không làm ẩn avatar | NRDX:136 |
| BR-07 | Mốc đọc | Đọc đến tin gửi đi M → tính đã xem M và các tin TK nguồn gửi trước M trong lịch sử được xem; tin thu hồi trước lúc đọc không được tính | NRDX:137 |
| BR-08 | Thành viên mới | Chưa tính khi chưa mở hội thoại; mở + có receipt → tính đến mốc đọc trong phần lịch sử được xem trên Zalo | NRDX:138 |
| BR-09 | Tin thu hồi | Giữ avatar dưới nhãn thu hồi, màu bình thường; nhóm: menu **chỉ** gồm {N} người đã xem; ẩn trả lời / cảm xúc / chuyển tiếp; ảnh thu hồi vẫn mở xem; nội dung mới sau tin thu hồi ẩn avatar | NRDX:139 |
| BR-10 | Cụm ảnh | 1 cụm = 1 tin, 1 danh sách chung; thu hồi một phần / toàn bộ giữ danh sách | NRDX:140 |
| BR-11 | Lưu | Không hết hạn theo ngày; tin mới / mở lại / đồng bộ không làm mất; người xem rời nhóm vẫn giữ; đổi cài đặt đã xem trên Zalo giữ dữ liệu, bật lại không tự sinh người xem | NRDX:141 |
| BR-12 | Cập nhật | Realtime trên các phiên đang mở, không tải lại; trùng không tăng; xử lý lệch thứ tự không lùi mốc đọc / xoá người xem / về Đã gửi / ghi đè thu hồi; popup đang mở cập nhật menu + Đã xem (N) + danh sách | NRDX:142 |
| BR-13 | Mất kết nối | Vẫn xem dữ liệu đã lưu; không xoá, không tự thêm; khôi phục → cập nhật tiếp | NRDX:143 |
| BR-14 | Popup | Avatar / +N / mục menu mở cùng popup đúng tin; mở từ menu thì đóng menu; rê chuột ra ngoài không đóng; icon Đóng; chuyển hội thoại đóng popup; đóng giữ vị trí đọc, sidebar, nội dung đang soạn | NRDX:144 |
| BR-15 | Quyền | Popup chỉ cho user có quyền xem tin; mất quyền khi popup mở → đóng, không cung cấp tiếp; không đổi quyền hiện tại | NRDX:145 |
| BR-16 | Chuyển tiếp | Tin chuyển tiếp có người xem riêng, không mang dữ liệu tin nguồn | NRDX:146 |
| BR-17 | Receipt sau thu hồi | Receipt xác định đọc **trước** thu hồi → thêm vào danh sách tin thu hồi; chỉ đọc đến tin mới hơn → không thêm; không đủ dữ liệu → không suy ra | NRDX:147 |

### 2.2 Acceptance Criteria → BR

| AC | Kịch bản | Dòng | BR | Ghi chú |
|---|---|---|---|---|
| AC-01 | Trước / sau khi người nhận xem (cá nhân + nhóm) | NRDX:153 | BR-01, BR-04 | Không thêm nhãn "Đã xem" bằng chữ |
| AC-02 | Đang gửi / Lỗi gửi / nhân sự B mở / không đếm TK nguồn | NRDX:154 | BR-03, BR-04 | |
| AC-03 | 1–3 avatar, 7 người → 3 avatar + `+4` | NRDX:155 | BR-04 (+ §4.1 NRDX:58) | Biên 3/4 |
| AC-04 | Tên gợi nhớ / tên Zalo, tooltip `Đã xem - {Tên}` | NRDX:156 | — (§4.1 NRDX:59, §5 NRDX:125; G032) | **Không có BR riêng** — case ghi Trace `§4.1/§5` |
| AC-05 | Gửi M2 sau M1 có avatar | NRDX:157 | BR-05 | |
| AC-06 | Tin khách / thành viên / rời nhóm / đổi tên nhóm | NRDX:158 | BR-05 | |
| AC-07 | Cuộn lịch sử, cập nhật cảm xúc | NRDX:159 | BR-06 | Tin thường + tin thu hồi |
| AC-08 | Receipt mới cho tin cũ | NRDX:160 | BR-12, BR-02 | |
| AC-09 | Danh sách theo từng tin | NRDX:161 | BR-02 | |
| AC-10 | Chưa có dữ liệu xem | NRDX:162 | BR-01, BR-04 | |
| AC-11 | Mở popup desktop + mobile | NRDX:163 | BR-14 | Hover mục menu không mở |
| AC-12 | Hội thoại cá nhân | NRDX:164 | BR-04, BR-09 (+ §3.2 NRDX:44) | Không popup, không mục đếm |
| AC-13 | Mốc đọc M1–M3, gửi M4 | NRDX:165 | BR-07 | |
| AC-14 | Thành viên mới (chỉ xem lịch sử từ khi tham gia) | NRDX:166 | BR-08 | Chỉ phủ toggle OFF — Q-06 |
| AC-15 | Đọc lại / thiết bị khác / receipt trùng / lệch thứ tự | NRDX:167 | BR-03, BR-12 | [3][4] cần Dev |
| AC-16 | Ô người xem trong popup | NRDX:168 | BR-14 (+ §5 NRDX:123-125, §3.2 NRDX:46) | Không thời gian xem |
| AC-17 | Người xem rời nhóm | NRDX:169 | BR-11, BR-05 | |
| AC-18 | Thu hồi tin đã có người xem | NRDX:170 | BR-09 | Menu "chỉ gồm" — Q-03 |
| AC-19 | Đọc tiếp sau khi tin cũ đã thu hồi | NRDX:171 | BR-07, BR-09, BR-17 | |
| AC-20 | Thu hồi khi popup đang mở | NRDX:172 | BR-09, BR-12, BR-14 | |
| AC-21 | Cụm ảnh + thu hồi một phần / toàn bộ | NRDX:173 | BR-10 | Q-10 |
| AC-22 | Mở lại / mất kết nối / đồng bộ lại / nhiều phiên | NRDX:174 | BR-11, BR-12, BR-13 | Q-15 |
| AC-23 | Duy trì và đóng popup, chuyển hội thoại | NRDX:175 | BR-14 | Q-12, Q-13 |
| AC-24 | Quyền + đúng tài khoản / workspace | NRDX:176 | BR-02, BR-15 | Q-20 |
| AC-25 | Tin chuyển tiếp | NRDX:177 | BR-16 | |
| AC-26 | Popup đang mở nhận thêm người xem | NRDX:178 | BR-12, BR-17 | |
| AC-27 | Receipt đến sau khi tin đã thu hồi | NRDX:179 | BR-17 | Cần Dev |
| AC-28 | Cài đặt trạng thái đã xem trên app Zalo | NRDX:180 | BR-01, BR-11 | |
| AC-29 | Tin dài + nhiều người xem | NRDX:181 | BR-14 (+ §5 NRDX:115-123) | |

**Độ phủ BR ← AC:** BR-01 (AC-01, 10, 28) · BR-02 (08, 09, 24) · BR-03 (02, 15) · BR-04 (01, 02, 03, 10, 12) · BR-05 (05, 06, 17) · BR-06 (07) · BR-07 (13, 19) · BR-08 (14) · BR-09 (12, 18, 19, 20) · BR-10 (21) · BR-11 (17, 22, 28) · BR-12 (08, 15, 20, 22, 26) · BR-13 (22) · BR-14 (11, 16, 20, 23, 29) · BR-15 (24) · BR-16 (25) · BR-17 (19, 26, 27). **17/17 BR có ≥1 AC.**

### 2.3 Quy tắc có trong BR / §4 / §5 nhưng không có AC riêng (case ghi Trace theo BR hoặc mục)

- **Tin gửi trực tiếp từ app Zalo được đồng bộ về** (NRDX:36, :55) — không AC nào nêu riêng; cần case cho tin gửi từ điện thoại (G003 AF05) với avatar, menu, mốc đọc.
- BR-05 vế "tin mới do TK nguồn gửi **từ app Zalo**" làm ẩn avatar; BR-06 / BR-09 "không đưa avatar về tin cũ khác".
- BR-10 "nội dung mới sau cụm ảnh → ẩn avatar, giữ dữ liệu".
- BR-11 "không tự hết hạn theo số ngày" (cần Dev đẩy thời gian hoặc dữ liệu cũ).
- BR-13 "user có quyền vẫn xem được số lượng và danh sách" khi mất kết nối (AC-22[2] nói chung).
- §4.1 tooltip **một dòng** (NRDX:59) · tooltip trong hội thoại **cá nhân** trên desktop (NRDX:59, :109 viết chung; AC-04 chỉ nhóm) — Đ-19.
- §5 header popup luôn hiện khi cuộn, popup giữa màn hình theo component hiện tại, chiều cao trong khung nhìn (NRDX:115, :119) — AC-29 phủ một phần.
- §5 mục menu có **icon mắt**, không mũi tên menu con (NRDX:111).
- §4.3 popup cụm ảnh hiển thị số người xem chung (NRDX:97, :122).

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `security-test` | **Có — HARD GATE** | Tính năng mở **bề mặt dữ liệu mới** (danh sách tài khoản Zalo đã xem từng tin) qua popup + menu. BR-15 / AC-24: chỉ user có quyền xem tin mới mở được; user không quyền không được cung cấp danh sách; **mất quyền giữa chừng → đóng popup, ngừng cung cấp** (NRDX:145, :176). Cần test rò rỉ ở UI (nhân sự không được chia sẻ TK, bị gỡ chia sẻ G002:165, TK bị unassign G003:308) và ở tầng gọi dữ liệu nếu Dev cho contract (ID tin của tài khoản nguồn khác). "Không đổi quyền hiện tại" không làm mất cờ: quyền cũ áp lên dữ liệu mới vẫn phải kiểm |
| `multi-tenant-isolation` | **Có — HARD GATE** | AC-24 đặt điều kiện đúng-sai: dữ liệu "lưu theo từng **workspace**, tài khoản nguồn, hội thoại và tin nhắn", "không trộn dữ liệu giữa các tài khoản nguồn và hội thoại" (NRDX:176); BR-02 tách dữ liệu giữa tài khoản nguồn "kể cả khi các tài khoản cùng tham gia một nhóm" (NRDX:132). Cùng một nhóm Zalo có thể có 2 TK nguồn (cùng hoặc khác workspace) → cùng tin, hai bản ghi, hai danh sách. Kiểm black-box được bằng 2 workspace + 2 TK nguồn cùng vào 1 nhóm |
| `cross-service-e2e` | **Có — HARD GATE** | Receipt đi từ **Zalo (bên thứ ba)** → hub-chat-zalo → Gopany → realtime tới mọi phiên (G003:114-119 cho thấy hub tách khỏi web; BR-12 realtime nhiều phiên NRDX:142). NR không có API contract; đúng-sai của AC-01, 13, 14, 26, 28 chỉ chứng minh được bằng chuỗi E2E thật (TK Zalo thật đọc tin → avatar trên Zalo Chat). Dedupe và chống lệch thứ tự (BR-03, BR-12) nằm ở ranh giới hub ↔ Gopany |
| `data-integrity` | **Có — flag, không phải hard gate** | Đếm và lưu bền: dedupe (BR-03), không lùi mốc đọc / không xoá người xem / không ghi đè thu hồi khi lệch thứ tự (BR-12), không hết hạn (BR-11), receipt sau thu hồi (BR-17). Dữ liệu lấy từ Zalo, mất là không lấy lại được (Zalo không gửi lại). Không phải tiền / tồn / số dư / migration → theo RISK_LANES:180 không châm hard gate |
| `regression-scope` | **Có** | Đụng hiển thị tin đã ship: ô trạng thái gửi (G003 §7, G036 BR24), thu hồi (G003 UC-06, CRTH, G009 BR04, G014 BR04, G003 BR19), menu tin (G036 BR21), cảm xúc (G009 BR03, G036 BR23), cuộn / chuyển hội thoại (G036 BR26-27), tên gợi nhớ (G032), chuyển tiếp (G003 UC-08), thông báo hệ thống nhóm (G008), logic nhân sự đã đọc tin đến (NRDX:37) |
| `flaky-risk` | **Có** | Phụ thuộc thời điểm Zalo gửi receipt (không kiểm soát), realtime nhiều phiên (AC-22[4], AC-26), thứ tự sự kiện (gửi tin mới đúng lúc receipt tới, thu hồi khi popup mở AC-20, receipt trước / sau thu hồi AC-27), cài đặt riêng tư Zalo (AC-28) |
| `no-ac-source` | Không | §1 |

Số flag (ngoài `no-ac-source`): **6**; hard gate: **3** (`security-test`, `multi-tenant-isolation`, `cross-service-e2e`). → **lane high-risk** (≥4 flag **và** có hard gate).

**Gate high-risk:** áp quyết định thường trực của Hồng (2026-10-30) → tiếp Phase 2–3 shift-left, `status: high-risk-confirmed`, không dừng hỏi.

**Test depth:** Happy / Edge / Error phủ đủ 17 BR + 29 AC + **exploratory + a11y + automation regression**.

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC-01…AC-29 |
| `system` | Nhiều trạng thái chồng nhau trên một tin: gửi (Đang gửi / Đã gửi / Lỗi gửi) × vị trí (cuối / không cuối) × có người xem × thu hồi × loại hội thoại | Bảng quyết định BR-04 (4 điều kiện); state-transition "tin cuối" theo diễn biến NRDX:69-80; biên số người 0/1/3/4/7/nhiều |
| `e2e` | Hard gate cross-service: Zalo thật → hub → Gopany → nhiều phiên | TK Zalo thật đọc trên app Zalo; 2 phiên Zalo Chat (2 nhân sự dùng chung TK nguồn) + 1 mobile; popup cập nhật realtime |
| `regression` | `regression-scope` + high-risk | Ô trạng thái gửi, thu hồi + mở ảnh thu hồi, menu tin, cảm xúc, ghim, chuyển tiếp, tên gợi nhớ, cuộn, logic nhân sự đã đọc tin đến |
| `exploratory` | high-risk + `flaky-risk` | Gửi liên tiếp nhanh trong lúc receipt về, thu hồi + receipt cùng lúc, mất mạng phía client, nhóm đông, đổi tên gợi nhớ khi popup mở, mobile xoay màn hình |
| `a11y` | Có UI mới, high-risk | Popup: focus vào popup khi mở, trả focus khi đóng, nút Đóng có nhãn; `+N` là button có nhãn; avatar có tên thay thế (tooltip không là nguồn tên duy nhất); lưới đọc đúng thứ tự; mục menu dùng bàn phím được |
| `perf-smoke` | `flaky-risk` (async), danh sách dài | Popup với nhiều người xem (AC-29), thời gian từ lúc đọc trên Zalo tới lúc avatar hiện (đo và báo, NR không đặt ngưỡng) |
| `security-test` (black-box) | Hard gate | Ma trận vai × quyền TK nguồn × hội thoại; mất quyền khi popup mở; 2 workspace / 2 TK nguồn cùng nhóm |

Unit / integration / contract của xử lý receipt (dedupe, sắp thứ tự, lưu) thuộc dev (be-test-writer), QA không lặp lại; QA chỉ kiểm hệ quả quan sát được, có Dev hỗ trợ bơm sự kiện (§6).

**Skill qa-* gợi ý:** `qa-test-design` (decision table BR-04, state-transition tin cuối + thu hồi, BVA 0/1/3/4/7/N lớn), `qa-test-types`, `qa-e2e-playwright` (2 phiên song song, axe cho popup, viewport mobile web), `qa-api-test` (chỉ khi Dev cung cấp contract lấy danh sách người xem — kiểm IDOR / cross-workspace), `qa-test-data` (TK Zalo thật, 2 workspace, nhóm đông), `qa-defect`, `qa-exit-criteria`. App mobile native: `qa-testcase-mobile` cho phần checklist mobile.

## 4. Điểm vênh (Đ-xx)

### 4.1 Giữa NR và spec liên quan

| # | Điểm vênh | NR | Spec kia | Câu |
|---|---|---|---|---|
| Đ-01 | **Hiện trạng "đã xem" tin gửi đi.** NR nói hệ thống hiện chỉ hiện **Đã gửi**, chưa thể hiện người nhận đã xem | NRDX:14 | G003 §7 đã có `Đã gửi → Đã xem` khi "Người nhận đọc", "Icon avatar người xem" (G003:336), §10 "trạng thái đã xem: icon avatar của người đã đọc; hover → username + họ tên; nhóm → list avatar ngang" (G003:474), checklist G003:615-616. G036 ghi UI `Đã xem` đã có nhưng BE chỉ trả `Đã gửi` (G036:173, :365). G003 / G036 chưa cập nhật theo NR | Q-01, Q-02 |
| Đ-02 | **Các mức trạng thái gửi.** NR: Đã gửi → avatar, không nhãn chữ "Đã xem" | NRDX:63, :153 | G036 BR24: `Đang gửi → Đã gửi → Đã nhận → Đã xem` trong **một ô** (G036:157). NR không nhắc `Đã nhận` | Q-01 |
| Đ-03 | **Hiển thị nhóm + tooltip.** NR: tối đa 3 avatar + `+N`; tooltip `Đã xem - {tên gợi nhớ / tên Zalo}` | NRDX:58-59, :65 | G003 AF04: "list avatar ngang của **tất cả Staff** đã đọc; hover → tên Staff" (G003:249); G003:474 "username + họ tên"; G003:615 "hover → tên nhân viên". Chưa rõ các dòng này nói về nhân sự đọc tin đến hay người nhận đọc tin gửi đi | Q-02 |
| Đ-04 | **Khi nào ô dưới tin cuối biến mất.** NR: tin mới của TK nguồn, khách, thành viên nhóm, thông báo hệ thống | NRDX:135 | G036 BR24: chỉ "khách nhắn sau đó thì ô biến mất" (G036:157). NR mở rộng — G036 chưa cập nhật | Q-08 |
| Đ-05 | **Tin thu hồi có "trạng thái" dưới tin.** NR: avatar màu bình thường dưới nhãn thu hồi | NRDX:67, :139 | G036 BR20: tin thu hồi / đã xoá **không có trạng thái gửi** (G036:153, AC G036:278). G003: tin thu hồi style disable (G003:185, :459); CRTH: ảnh thu hồi đen trắng (CRTH:82) | Q-04 |
| Đ-06 | **Chữ nhãn thu hồi.** NR dẫn "**Tin nhắn đã thu hồi bởi…**" là nhãn hiện có | NRDX:67 | G003: label `Đã thu hồi` (G003:185, :459); CRTH: "Tin nhắn đã thu hồi" (CRTH:15, :82); G003 AF05: thu hồi tin từ điện thoại hiện tên Staff (G003:256) | Q-04 |
| Đ-07 | **Menu tin thu hồi trong nhóm.** NR: "menu **chỉ gồm** mục {N} người đã xem" | NRDX:139, :170, :172-173 | G014 BR04: tin thu hồi **đang ghim** vẫn hiện "Bỏ ghim" (G014:404, :365, :220 — đường thoát duy nhất giải phóng slot). G036 BR21: nút "…" mở menu như chuột phải (Copy, Ghim, Chọn nhiều, Xoá phía tôi, Người đã xem…) (G036:154). G003: tin thu hồi không có "Xóa chỉ phía tôi" (G003:582) | Q-03 |
| Đ-08 | **Tên mục menu.** NR: `{N} người đã xem` + icon mắt | NRDX:111 | G036 BR21 đã liệt kê "Người đã xem…" trong menu (G036:154) — tên khác, không có số | Q-21 |
| Đ-09 | **Thành viên mới và phạm vi lịch sử.** NR AC-14 chỉ xét A "chỉ được xem lịch sử từ khi tham gia"; BR-08 nói "phần lịch sử người đó được xem **trên Zalo**" | NRDX:138, :166 | CRLS: toggle "Thành viên mới xem được tin gửi gần đây" ON → thành viên mới xem **toàn bộ** lịch sử, không giới hạn thời gian; bật lại → mọi thành viên hiện có xem toàn bộ; nhóm cần duyệt lấy trạng thái lúc duyệt (CRLS:49-52). Tên toggle là "gần đây" (Zalo-native) nhưng CR áp "toàn bộ" trên Zalo Chat | Q-06 |
| Đ-10 | **Thuật ngữ "cụm".** NR: "cụm ảnh" = 1 tin, 1 danh sách chung | NRDX:97, :140 | G036 BR01: "cụm" = các tin liền nhau cùng người gửi (G036:134); G036 BR15: sticker liên tiếp xếp hàng nhưng **mỗi sticker là một tin riêng** (G036:148); G003 E05: gửi nhiều ảnh một lần (G003 §5) | Q-10 |
| Đ-11 | **Hàng sticker.** NR không nói | — | G036 §10D-5: "Trạng thái gửi và **người đã xem** hiện dưới **cả hàng**" (G036:227) — tức G036 đã định vị người đã xem cho hàng sticker, nhưng mỗi sticker là một tin | Q-11 |
| Đ-12 | **Khôi phục kết nối.** NR: "khi kết nối được khôi phục, tiếp tục cập nhật" | NRDX:143, :174 | G002 BR06: kết nối lại bằng QR **tạo tài khoản mới hoàn toàn**, không khôi phục dữ liệu cũ (G002:141); G003 E02 TK Ngắt kết nối vẫn xem lịch sử (G003 §5 E02); G031 BR08 gián đoạn tự tiếp tục, BR05 đồng bộ lại "không đụng đã đọc" (G031:121, :124); G006 không đồng bộ tin / dữ liệu đọc | Q-15 |
| Đ-13 | **Tên gợi nhớ ở chỗ hiển thị mới.** NR: tooltip + popup dùng tên gợi nhớ | NRDX:59, :125 | G032 BR04 liệt kê nơi hiển thị (danh sách hội thoại, header, panel, Danh bạ, tìm kiếm, danh sách thành viên nhóm, thông báo) — **không** có tooltip / popup người xem (G032:138); G032 phạm vi "chỉ hội thoại cá nhân" (G032:24) | Q-19 |
| Đ-14 | **Popup và cách đóng.** NR: chỉ icon Đóng; rê chuột ra ngoài không đóng | NRDX:95, :120, :144 | CRLS popup tin ghim đóng bằng X, nút Đóng, click lớp phủ, Esc (CRLS BR-10, CRLS:54-58); G032 BR14 quy ước mobile dùng bottom sheet (G032:148) trong khi NR nói popup giữa màn hình cả mobile (NRDX:115) | Q-12 |
| Đ-15 | **Ảnh mẫu vùng xem trước.** NR: "theo cách thể hiện tin nhắn hiện tại" | NRDX:121 | Ảnh mẫu: tin gửi đi có tên "Lan Anh" **phía trên** nội dung + avatar **bên trái trong bong bóng**. G036 BR07 / BR08: phía mình **không** hiện tên phía trên tin, tên nhân viên đi cùng giờ; avatar nhân viên bên **phải** (G036:140-141) | Q-23 |
| Đ-16 | **Thông báo hệ thống không phải ai cũng thấy.** NR: thông báo rời nhóm làm ẩn avatar | NRDX:135, :169 | G008: "Rời nhóm trong im lặng" ON → không có thông báo hệ thống, chỉ trưởng / phó nhóm thấy (G008:192, :429-430) → cùng một sự kiện, avatar ẩn hay không tuỳ TK nguồn có là trưởng / phó | Q-08 |

**Không lệch (đã kiểm):** G003 §7 coi `Đã thu hồi` là terminal (G003:341) — BR-17 chỉ cập nhật **danh sách người xem** của tin thu hồi, không đổi trạng thái tin → không mâu thuẫn. Ẩn trả lời / cảm xúc / chuyển tiếp trên tin thu hồi khớp G009 BR04 (G009:232), G003 BR19 (G003:315), CRTH:47, :226. Ảnh thu hồi vẫn mở viewer khớp CRTH:83. Tin chuyển tiếp là tin thường (G003 BR20) khớp BR-16. Đánh dấu đã đọc của Gopany gửi sau khi tải xong (G036:160) là chiều tin **đến**, khớp BR-03 "nhân sự mở hội thoại không tính là người xem" (với điều kiện Q-14).

### 4.2 Nội bộ NR

| # | Điểm vênh | Dòng | Câu |
|---|---|---|---|
| Đ-17 | BR-06 nói "nếu tin vẫn là **tin gửi đi cuối cùng**" — đọc được thành "tin gửi đi mới nhất" (dù sau đó có tin khách); BR-04 / §4.1 / AC-07 dùng "tin cuối **toàn hội thoại**" | NRDX:136 vs :56, :134, :159 | Q-21 |
| Đ-18 | §4.2 đoạn chung cá nhân + nhóm: "Trong nhóm, click avatar… Trên mobile, chạm vào các thành phần này để mở popup" — câu mobile không lặp lại "trong nhóm"; AC-12: không mở popup trong hội thoại cá nhân (không nói riêng mobile) | NRDX:65 vs :164 | Q-21 |
| Đ-19 | Tooltip `Đã xem - {Tên}` ở §4.1 / §5 viết chung (mọi avatar dưới tin trên desktop); AC-04 chỉ có nhóm; AC-12 (cá nhân) không nói tooltip. Trên **mobile** hội thoại cá nhân không có cách nào xem tên người xem (không hover, không popup) | NRDX:59, :109 vs :156, :164 | Q-19, Q-21 |
| Đ-20 | BR-15 "đóng popup" vs AC-24[3] "đóng **toàn bộ** popup" — có thể có nhiều popup cùng lúc? | NRDX:145 vs :176 | Q-20 |
| Đ-21 | BR-07 mốc đọc chỉ định nghĩa khi đọc đến **tin gửi đi** M; không nói khi mốc đọc rơi vào tin khách / thành viên khác / thông báo hệ thống (tin cuối không phải của TK nguồn) | NRDX:137 | Q-05 |
| Đ-22 | §4.1 "N trong mục menu" / `+N` chỉ cho ví dụ 7 người; không nói 3 avatar nào được chọn, thứ tự trong popup, dạng `+N` khi N lớn | NRDX:58, :93, :123 | Q-07 |
| Đ-23 | §3.1 áp dụng cho tin gửi từ app Zalo đồng bộ về (NRDX:36) nhưng không AC nào phủ; §3.2 không nói tin gửi **trước** khi phát hành / tin kéo về qua đồng bộ lịch sử (G031) có dữ liệu người xem không | NRDX:36, :55 | Q-16 |

## 5. Môi trường và dữ liệu test cần có

**Tài khoản & quyền (Gopany):**
- Workspace **W1**: 2 TK nguồn **X**, **Y** cùng CONNECTED. Nhân sự **A**, **B** cùng được chia sẻ X (AC-02); nhân sự **C** không được chia sẻ X (AC-24[2]); Admin. Nhân sự **D** được chia sẻ X để thử mất quyền giữa chừng (G002 thu hồi chia sẻ, G003 BR12 — AC-24[3]).
- Workspace **W2**: TK nguồn **Z** cùng vào nhóm test với X (AC-24, BR-02, hard gate multi-tenant).

**Tài khoản Zalo người nhận (thật):**
- ≥ **8** TK Zalo thành viên nhóm (7 người xem + 1 không xem — AC-03); thêm vài TK cho AC-29 "nhiều người xem" (Q-07: đặt mốc, ví dụ ≥ 10 để có ≥ 4 hàng). Nhóm rất đông (`+N` lớn) cần Dev seed (§6).
- 1 TK có **tên gợi nhớ**, 1 TK không (AC-04, AC-16); 1 TK **tắt trạng thái đã xem** trên app Zalo (AC-28); 1 TK đăng nhập **2 thiết bị** (AC-15[2]); 1 TK để **rời nhóm** (AC-17) và 1 TK để **thêm mới** vào nhóm (AC-14).
- Bản thân TK nguồn X có thể đổi cài đặt đã xem trên app Zalo (AC-28[1]) và gửi tin từ **điện thoại** (NRDX:36, G003 AF05).

**Hội thoại / nhóm:**
- 1 hội thoại cá nhân X ↔ khách K; 1 hội thoại cá nhân **X ↔ Y** (Q-14).
- Nhóm G1: X là trưởng nhóm (thấy thông báo rời im lặng — Đ-16), toggle lịch sử OFF; nhóm G2: X là thành viên thường, toggle ON (Q-06); nhóm có X, Y (W1) và Z (W2).
- Nhóm dùng thử rời nhóm / đổi tên nhóm (AC-06, AC-17).

**Loại tin:** văn bản ngắn, văn bản dài (tách phần G003 BR03c; AC-29 vùng xem trước cuộn), ảnh đơn, cụm ảnh (Q-10), file, sticker (hàng sticker Q-11), danh thiếp, tin chuyển tiếp (AC-25), tin trả lời, tin thu hồi (≤ 24h, G003 BR06), tin "Xoá chỉ phía tôi" (Q-09), bình chọn / nhắc hẹn (Q-08).

**Nền tảng:** Web desktop (Chrome + 1 trình duyệt khác), web hẹp (G036 BR28 390px), app Android + iOS (NRDX:30). ≥ 2 phiên đồng thời cùng hội thoại (AC-22[4], AC-26).

**Thời điểm:** tin thu hồi phải trong 24h kể từ lúc gửi (G003:302) → bố trí bước thu hồi trong ngày; receipt từ Zalo không tức thời → case cần thời gian chờ có cấu hình, không assert theo giây (flaky-risk).

## 6. Black-box được vs cần Dev hỗ trợ

| Nhóm | Black-box với TK Zalo thật | Cần Dev hỗ trợ |
|---|---|---|
| Hiển thị avatar / Đã gửi / `+N` / tooltip / menu / popup | AC-01, 03, 04, 05, 06, 07, 09, 10, 11, 12, 16, 23, 29 | `+N` rất lớn, danh sách hàng trăm người (seed dữ liệu) |
| Mốc đọc, thành viên mới, rời nhóm | AC-13, 14 (toggle OFF), 17, 19 | Xác nhận Zalo cung cấp gì cho nhóm (Q-16) |
| Trạng thái gửi | AC-02[3][4]; AC-02[2] Lỗi gửi bằng cách làm hỏng kết nối gửi (G003 E03, ≥ 3 phút) | AC-02[1] giữ trạng thái **Đang gửi** đủ lâu để quan sát (throttle / chặn hub) |
| Đếm trùng / lệch thứ tự | AC-15[1][2] (đọc lại, thiết bị khác) | AC-15[3] receipt gửi lại, AC-15[4] lệch thứ tự (receipt tới trước xác nhận gửi), BR-12 không lùi mốc đọc — cần **bơm sự kiện** hoặc hook |
| Thu hồi | AC-18, 20, 21 | AC-27[1] receipt "đọc trước thu hồi" tới **sau** thu hồi, AC-27[3] dữ liệu không đủ, BR-17 — cần trì hoãn / bơm receipt có mốc thời gian |
| Lưu trữ, mất kết nối, realtime | AC-22[1][4], AC-26 | AC-22[2][3] tạo mất kết nối TK nguồn ↔ Zalo có kiểm soát và khôi phục (Q-15); BR-11 "không hết hạn theo ngày" (dữ liệu cũ / đẩy thời gian) |
| Quyền / cô lập | AC-24[1][2][3] trên UI (2 workspace, gỡ chia sẻ khi popup mở), BR-02 | Gọi thẳng nguồn dữ liệu danh sách người xem bằng ID tin của TK nguồn / workspace khác (cần contract hoặc endpoint — Q-20) |
| Cài đặt riêng tư Zalo | AC-28[1]…[5] (đổi cài đặt thật trên app Zalo) | Nếu Zalo không phát receipt như kỳ vọng → Dev xác nhận hành vi nguồn (Q-16) |

**Yêu cầu Dev (gom lại):** (1) công cụ bơm / phát lại receipt (trùng, lệch thứ tự, trễ, có mốc thời gian đọc) trên môi trường test; (2) cách tạo mất kết nối TK nguồn và khôi phục; (3) throttle để quan sát Đang gửi; (4) seed nhóm / danh sách người xem lớn; (5) nơi xem log / bản ghi người xem theo tin để đối chiếu khi UI nghi sai; (6) contract (hoặc mô tả) cách client lấy danh sách người xem để test quyền ở tầng dữ liệu. Thiếu (1)/(2) → case AC-15[3][4], AC-27, AC-22[2][3] vẫn **thiết kế** được theo spec nhưng **không thực thi** được (Q-17).

## 7. Regression cần canh

- **R1 Ô trạng thái gửi:** Đang gửi / Đã gửi / Lỗi gửi + Thử lại ở mọi vị trí (G003 §7, G036 BR24, G036 E01); tin dài tách phần, mỗi phần trạng thái riêng (G003 BR03c).
- **R2 Logic nhân sự đã đọc tin khách gửi đến** giữ nguyên (NRDX:37) — chưa có đặc tả rõ (Q-02); canh hai bộ avatar (nhân sự vs người nhận Zalo) không lẫn nhau.
- **R3 Thu hồi:** thu hồi ≤ 24h, ẩn sau 24h (G003 BR06, E08); nhãn + style thu hồi; mở ảnh thu hồi + tải file thu hồi (CRTH); ẩn react / reply (G009 BR04), ẩn chuyển tiếp (G003 BR19); Bỏ ghim trên tin thu hồi đang ghim (G014 BR04 — Q-03).
- **R4 Menu tin thường:** thêm `{N} người đã xem` không làm mất mục cũ (G036 BR21, G003 §10); menu tin cá nhân không đổi.
- **R5 Cảm xúc:** hiển thị cảm xúc (G009 BR03, G036 BR23) không đè hàng avatar; cập nhật cảm xúc không ẩn avatar (BR-06).
- **R6 Cuộn / chuyển hội thoại:** mở hội thoại ở tin mới nhất, tải tin cũ không nhảy (G036 BR26), mở lại hội thoại vừa xem hiện ngay (G036 BR27) — avatar không phá vị trí cuộn; đóng popup giữ vị trí.
- **R7 Tên gợi nhớ** (G032) ở các nơi cũ không đổi.
- **R8 Chuyển tiếp** (G003 UC-08, BR27 chọn nhiều) — tin đích không mang dữ liệu người xem.
- **R9 Thông báo hệ thống nhóm** (G008) hiển thị như cũ.
- **R10 Mobile:** menu tin, long-press, popup trên Android / iOS.

## 8. Câu hỏi làm rõ (Q-xx)

Nhãn: **CHẶN** = chưa viết được kỳ vọng (hoặc chưa thực thi được) cho nhóm case nêu → Expected ghi `Chờ Q-nn`; **MỘT PHẦN** = viết được phần suy ra từ NR, phần còn lại `Chờ Q-nn`; **KHÔNG CHẶN** = QA có cách xử lý tạm / giả định. Người trả lời ghi cuối tiêu đề.

### Q-01 — Mức `Đã nhận` và nhãn `Đã xem` của G036 BR24 còn không?   [MỘT PHẦN — BA]
- **Trích:** NR: Đã gửi → avatar, "Không hiển thị thêm nhãn Đã xem bằng chữ" (NRDX:63, :153). G036 BR24: một ô `Đang gửi → Đã gửi → Đã nhận → Đã xem` (G036:157); G036:173 "UI `Đã nhận / Đã xem` đã có, BE chỉ trả `Đã gửi`".
- **Hỏi:** (a) Sau NR, ô dưới tin cuối còn mức `Đã nhận` giữa `Đã gửi` và avatar không? (b) Nhãn chữ `Đã xem` của G036 bị bỏ hẳn (thay bằng avatar)? (c) G036 BR24 / G003 §7 sẽ cập nhật theo NR?
- **Ảnh hưởng:** AC-01[1], AC-05[2], AC-10, AC-13[2] (kỳ vọng "Đã gửi"). **QA tạm:** theo NR — không có `Đã nhận`, không nhãn chữ `Đã xem` (giả định GA-02); nếu BA giữ `Đã nhận` thì các case này đổi kỳ vọng.

### Q-02 — Logic hiện tại "nhân sự đã đọc tin khách gửi đến" nằm ở đâu, và cùng hiện với avatar người nhận thế nào?   [MỘT PHẦN — BA]
- **Trích:** NRDX:14, :37 nói logic này có sẵn và giữ nguyên. Spec duy nhất nhắc là G003 AF04 "list avatar ngang của tất cả Staff đã đọc; hover → tên Staff" (G003:249), G003:474, :615-616 — không nói đặt dưới tin nào, của chiều nào; G003 §7 lại ghi `Đã xem` cho tin **gửi đi** (G003:336).
- **Hỏi:** (a) Đặc tả hiện hành của hiển thị nhân sự đã đọc (vị trí, dưới tin nào, khi nào ẩn)? (b) Nếu tin cuối là tin gửi đi, có đồng thời hiện avatar nhân sự đã đọc **và** avatar người nhận Zalo không; phân biệt bằng gì? (c) Các dòng G003:249/:474/:615 có được sửa theo NR?
- **Ảnh hưởng:** regression R2; case "không lẫn hai bộ avatar". **QA tạm:** case regression R2 chỉ assert "không đổi so với bản trước" (đối chiếu bản build cũ); case cùng hiện → `Chờ Q-02`.

### Q-03 — Menu tin thu hồi trong nhóm "chỉ gồm {N} người đã xem": còn "Bỏ ghim", "Chọn nhiều", "Copy"…? Không có người xem thì menu ra sao?   [MỘT PHẦN — BA]
- **Trích:** NRDX:139, :170, :172-173. G014 BR04: tin thu hồi đang ghim vẫn có "Bỏ ghim" (G014:404, :220). G036 BR21 menu "…" gồm Copy, Ghim, Chọn nhiều, Xoá phía tôi… (G036:154).
- **Hỏi:** (a) Tin thu hồi **đang ghim** có giữ "Bỏ ghim" không (nếu bỏ → kẹt slot ghim theo G014:220)? (b) "Chọn nhiều" / "Copy" trên tin thu hồi? (c) Tin thu hồi trong nhóm **chưa** có người xem: nút "…" / menu có hiện không (menu rỗng)? (d) Tin thu hồi trong hội thoại **cá nhân**: menu giữ như hiện tại?
- **Ảnh hưởng:** AC-18, AC-20, AC-21[3]. **QA tạm:** assert chắc chắn: có `{N} người đã xem`, **không** có Trả lời / cảm xúc / Chuyển tiếp; vế "chỉ gồm" với tin đang ghim → `Chờ Q-03`.

### Q-04 — Tin thu hồi: avatar dưới nhãn có trái G036 BR20 không; nhãn thu hồi dùng chữ nào?   [KHÔNG CHẶN — BA]
- **Trích:** NRDX:67, :139 vs G036 BR20 "không có trạng thái gửi" (G036:153); nhãn: NR "Tin nhắn đã thu hồi bởi…" (NRDX:67) vs G003 "Đã thu hồi" (G003:185) vs CRTH "Tin nhắn đã thu hồi" (CRTH:82).
- **Hỏi:** Xác nhận NR ghi đè G036 BR20 cho riêng avatar người xem; nhãn thu hồi hiện hành chuẩn là chữ nào.
- **QA tạm:** theo NR cho avatar; nhãn thu hồi assert "giữ như bản build trước" (không assert chữ cụ thể).

### Q-05 — Mốc đọc khi điểm đọc không phải tin gửi đi; cảm xúc / trả lời có được coi là đã xem?   [MỘT PHẦN — BA + Dev]
- **Trích:** BR-07 chỉ nói "đọc đến tin gửi đi M" (NRDX:137). Đ-21.
- **Hỏi:** (a) Trong nhóm, sau M (của X) có tin của thành viên C; người nhận A mở và đọc đến tin của C → A có được tính đã xem M không? (b) Cá nhân: tin cuối là tin khách, khách mở hội thoại → các tin X gửi trước có được tính? (c) Thành viên thả cảm xúc / trả lời M mà Zalo không gửi receipt → không tính (đúng?).
- **Ảnh hưởng:** biến thể AC-13, AC-06 → AC-08. **QA tạm:** (a)(b) viết bước, Expected `Chờ Q-05`; (c) giả định chỉ tính theo receipt Zalo (BR-01).

### Q-06 — Thành viên mới khi toggle "xem tin gửi gần đây" BẬT: tính đã xem những tin nào?   [CHẶN nhóm case toggle ON / bật lại — BA]
- **Trích:** BR-08 / AC-14 (NRDX:138, :166) chỉ ca "A chỉ được xem lịch sử từ khi tham gia". CRLS:49-52: toggle ON → xem toàn bộ lịch sử; bật lại → mọi thành viên hiện có xem toàn bộ; nhóm cần duyệt theo trạng thái lúc duyệt. BR-08 nói "lịch sử người đó được xem **trên Zalo**" (Zalo-native "tin gửi gần đây" có thể khác "toàn bộ" của Zalo Chat).
- **Hỏi:** (a) Toggle ON, A vào nhóm rồi đọc đến tin mới nhất → A được tính đã xem **mọi** tin cũ X gửi (kể cả trước khi A vào)? (b) "Lịch sử được xem" lấy theo Zalo app hay theo Zalo Chat (CRLS)? (c) Toggle tắt → bật lại khi A đã vào: các tin trước lúc A vào có thành "đã xem" khi A đọc tiếp?
- **Ảnh hưởng:** case BR-08 nhánh toggle ON / bật lại / nhóm cần duyệt → Expected `Chờ Q-06`. AC-14 (toggle OFF) viết được.

### Q-07 — Chọn 3 avatar nào, thứ tự trong popup, dạng `+N` và `{N}` khi lớn   [MỘT PHẦN — BA]
- **Trích:** NRDX:58, :65, :93, :110, :123 không nêu thứ tự. Đ-22.
- **Hỏi:** (a) 3 avatar dưới tin là 3 người xem **sớm nhất**, **mới nhất** hay theo thứ tự khác? Người xem mới (AC-26, AC-28[5]) chen vào vị trí nào? (b) Thứ tự lưới trong popup? (c) `+N` khi N ≥ 100 (ví dụ `+99+`?) và giới hạn hiển thị `{N}`? (d) Ngưỡng "nhiều người xem" của AC-29 để QA dựng dữ liệu?
- **Ảnh hưởng:** AC-03, AC-26, AC-29, BR-12. **QA tạm:** assert số lượng avatar, `+N`, `{N}`, tập người — **không** assert vị trí / thứ tự (`Chờ Q-07` cho vế thứ tự).

### Q-08 — Danh sách đầy đủ "thông báo hệ thống mới" làm ẩn avatar; bình chọn / nhắc hẹn do TK nguồn tạo là tin gửi đi hay thông báo?   [MỘT PHẦN — BA]
- **Trích:** BR-05 nêu ví dụ rời nhóm, đổi tên nhóm (NRDX:135); G036 BR01 coi tin hệ thống và bình chọn là "tin đứng riêng" (G036:134), có nhóm tin hệ thống thu gọn (G036:111, :152); G008 rời im lặng chỉ trưởng / phó thấy (G008:192). Đ-04, Đ-16.
- **Hỏi:** (a) Các loại tính: thêm thành viên, ghim / bỏ ghim (kể cả đồng bộ ghim từ Zalo, G014:434), đổi ảnh nhóm, chuyển trưởng nhóm, bật / tắt cài đặt nhóm, nhắc hẹn tới giờ, bình chọn mới / có người bình chọn? (b) Thông báo chỉ trưởng / phó thấy → chỉ ẩn khi TK nguồn thấy thông báo đó? (c) Bình chọn / nhắc hẹn do X tạo có avatar người xem không?
- **Ảnh hưởng:** mở rộng AC-06; BR-05. **QA tạm:** rời nhóm, đổi tên nhóm, thêm thành viên viết đủ; loại khác → `Chờ Q-08`.

### Q-09 — Tin "Xoá chỉ phía tôi" là tin cuối: avatar, menu `{N}`?   [MỘT PHẦN — BA]
- **Trích:** G003 §7 `Đã gửi / Đã xem → Đã xóa` (G003:338), G036 BR20 tin đã xoá giữ nội dung, không trạng thái gửi (G036:153). NR không nhắc.
- **Hỏi:** Tin X đã "Xoá chỉ phía tôi": còn tính là tin cuối không; có avatar; có mục `{N} người đã xem` trong nhóm; receipt mới có cập nhật?
- **Ảnh hưởng:** case bổ sung nhóm B. **QA tạm:** viết bước, Expected `Chờ Q-09`.

### Q-10 — "Cụm ảnh" là gì; thu hồi một phần cụm làm thế nào   [MỘT PHẦN — BA + Dev]
- **Trích:** BR-10 (NRDX:140), AC-21 (NRDX:173); G036 BR01 "cụm" = tin liền nhau (G036:134). Đ-10.
- **Hỏi:** (a) Cụm ảnh = các ảnh gửi trong **một lần gửi** (Zalo gom album) — gửi 5 ảnh từ Gopany (G003 E05) là 1 tin hay 5 tin? (b) Ảnh liên tiếp gửi riêng từng lần có phải cụm? (c) Thu hồi **một số ảnh** trong cụm thực hiện từ đâu (Gopany có thao tác thu hồi từng ảnh không, hay chỉ từ app Zalo)?
- **Ảnh hưởng:** AC-21[2], BR-10 thu hồi một phần. **QA tạm:** AC-21[1][3] viết theo "một lần gửi nhiều ảnh"; [2] → `Chờ Q-10`.

### Q-11 — Hàng sticker: avatar dưới "cả hàng" là người xem của sticker nào?   [KHÔNG CHẶN — BA]
- **Trích:** G036 §10D-5 (G036:227), BR15 (G036:148). Đ-11.
- **QA tạm (giả định GA-05):** mỗi sticker là một tin; avatar dưới hàng = người xem của **sticker cuối** (tin cuối); menu từng sticker có `{N}` riêng.

### Q-12 — Popup: Esc, click lớp phủ, nút back mobile, dạng trên mobile; vùng xem trước có bấm mở ảnh / tải file?   [MỘT PHẦN — BA]
- **Trích:** NR chỉ nêu icon Đóng và "rê chuột ra ngoài không đóng" (NRDX:95, :120, :144); CRLS popup tin ghim đóng bằng X / Đóng / lớp phủ / Esc và thumbnail **không** bấm được (CRLS BR-10); G032 BR14 mobile dùng bottom sheet (G032:148). NR "ảnh thu hồi tiếp tục mở xem theo logic hiện tại" (NRDX:139). Đ-14.
- **Hỏi:** (a) Esc / click lớp phủ / nút back Android có đóng popup? (b) Mobile là popup giữa màn hay bottom sheet? (c) Ảnh / file / link trong vùng xem trước có tương tác được (mở viewer, tải, nhảy tới tin)?
- **Ảnh hưởng:** AC-23, AC-11, AC-29. **QA tạm:** icon Đóng + rê chuột ra ngoài viết đủ; (a)(b)(c) → `Chờ Q-12`.

### Q-13 — Cách "chuyển sang hội thoại khác trong lúc popup đang mở"   [KHÔNG CHẶN — BA]
- **Trích:** BR-14, AC-23[4] (NRDX:144, :175); ảnh mẫu cho thấy popup có lớp phủ, che danh sách hội thoại.
- **Hỏi:** Những đường nào được coi là chuyển hội thoại khi popup mở (bấm thông báo đẩy G027, nút back / forward trình duyệt, link sâu, thông báo trên mobile)?
- **QA tạm:** dùng bấm thông báo đẩy / back trình duyệt; nếu không đường nào khả dụng thì AC-23[4] ghi "không tái tạo được trên UI" khi thực thi.

### Q-14 — Hai TK nguồn cùng workspace trong cùng hội thoại: Y đọc qua Zalo Chat có tính là người xem tin X?   [MỘT PHẦN — BA]
- **Trích:** BR-03 chỉ loại TK nguồn **của tin** và nhân sự dùng chung **TK đó** (NRDX:133); G036 BR27: Zalo Chat gửi "đã đọc" khi nhân sự mở hội thoại (G036:160).
- **Hỏi:** X, Y cùng workspace, cùng nhóm (hoặc X ↔ Y cá nhân). Nhân sự của Y mở hội thoại trên Zalo Chat → Zalo nhận Y đã đọc → Y có xuất hiện trong danh sách người xem tin X? Nhân sự được chia sẻ cả X và Y?
- **Ảnh hưởng:** case BR-02/BR-03 nhóm B. **QA tạm:** theo câu chữ BR-03, Y **được** tính (Y là TK Zalo khác); case ghi điều kiện "nếu BA loại TK nguồn cùng workspace thì đổi kỳ vọng".

### Q-15 — "Mất kết nối" và "khôi phục kết nối" là những trạng thái nào; receipt phát sinh trong lúc mất kết nối có được bù?   [MỘT PHẦN — BA + Dev]
- **Trích:** BR-13, AC-22[2][3] (NRDX:143, :174); G002 BR06 kết nối lại bằng QR = TK mới (G002:141); G003 E02; G031 BR05 / BR08 (G031:121, :124); G006 không đồng bộ tin. Đ-12.
- **Hỏi:** (a) Mất kết nối gồm: TK Ngắt kết nối (G003 E02), hết phiên (G006 E04), hub mất kết nối? (b) "Khôi phục" là tự kết nối lại phiên cũ hay liên kết lại QR (TK mới → dữ liệu người xem của TK cũ còn không)? (c) Người nhận đọc trong lúc mất kết nối → khi khôi phục có được ghi nhận? (d) "Đồng bộ lại" ở AC-22[3] là G031 "Đồng bộ lại" hay đồng bộ tự động?
- **Ảnh hưởng:** AC-22[2][3], BR-13. **QA tạm:** ca "Ngắt kết nối → xem dữ liệu đã lưu, không tăng" viết đủ; (b)(c)(d) → `Chờ Q-15`.

### Q-16 — Zalo cung cấp dữ liệu đọc gì, cho tin nào?   [MỘT PHẦN — Dev; ảnh hưởng toàn cục → giả định GA-01]
- **Trích:** BR-01 (NRDX:131), §3.1 (NRDX:35-36). Đ-23.
- **Hỏi:** (a) Receipt Zalo là theo **từng tin** hay **mốc đọc** của hội thoại; cá nhân và nhóm khác nhau thế nào? (b) Giới hạn số thành viên nhóm Zalo còn trả danh sách đã xem? (c) Loại tin nào có receipt (sticker, danh thiếp, file, bình chọn, ghi âm)? (d) Tin X gửi từ **app Zalo** có receipt như tin gửi từ Zalo Chat? (e) Tin gửi **trước** khi phát hành / tin kéo về qua G031 có dữ liệu người xem không? (f) TK nguồn tắt "trạng thái đã xem" trên app Zalo có làm Zalo ngừng trả receipt người khác (cơ chế hai chiều)?
- **Ảnh hưởng:** chọn dữ liệu test và phân loại case black-box / cần Dev (§6). Kỳ vọng vẫn viết được theo NR ("khi có dữ liệu hợp lệ").

### Q-17 — Dev có công cụ bơm receipt, tạo mất kết nối, throttle, seed?   [CHẶN thực thi (không chặn thiết kế) — Dev]
- **Hỏi:** Xem §6 "Yêu cầu Dev" (1)–(6).
- **Ảnh hưởng:** AC-02[1], AC-15[3][4], AC-22[2][3], AC-27[1][2][3], BR-11 không hết hạn, BR-12 lệch thứ tự, AC-29 / `+N` lớn, AC-24 tầng dữ liệu. Case viết đủ; khi thực thi, nếu chưa có công cụ → `Blocked (Chờ Q-17)`.

### Q-18 — Tin mới đang gửi / gửi lỗi có làm ẩn avatar tin trước không?   [KHÔNG CHẶN — BA]
- **Trích:** NRDX:73 "Khi M2 được **thêm vào dòng hội thoại**, ẩn avatar dưới M1"; BR-05 (NRDX:135); BR-04 Đang gửi / Lỗi gửi không avatar.
- **Hỏi:** M2 ở Đang gửi → M1 ẩn ngay? M2 Lỗi gửi (viền đỏ, G036 E01) → M1 vẫn ẩn? M2 lỗi rồi bị xoá / huỷ (nếu có) → M1 có hiện lại?
- **QA tạm (GA-04):** ẩn ngay khi M2 xuất hiện (kể cả Đang gửi), giữ ẩn khi M2 lỗi; ca xoá M2 lỗi → `Chờ Q-18`.

### Q-19 — Tên người xem: chỗ hiển thị mới chưa có trong G032; thành viên nhóm không phải bạn; mobile cá nhân   [KHÔNG CHẶN — BA]
- **Trích:** NRDX:59, :125; G032 BR04 (G032:138), phạm vi cá nhân (G032:24), realtime (G032:148). Đ-13, Đ-19.
- **Hỏi:** (a) G032 BR04 bổ sung tooltip + popup người xem? (b) Thành viên nhóm chưa kết bạn / chưa có hội thoại cá nhân có tên gợi nhớ được không (G032 BR11)? (c) Đổi tên gợi nhớ khi popup đang mở → cập nhật ngay (G032 BR14)? (d) Mobile hội thoại cá nhân: không có cách nào xem tên người xem — đúng ý BA? (e) Người xem rời nhóm / đổi tên Zalo / xoá TK Zalo: popup hiện tên, avatar nào?
- **QA tạm:** theo NR + G032 BR01/BR04; (c)(e) ghi Expected "tên theo quy tắc tên gợi nhớ hiện tại", đánh dấu exploratory.

### Q-20 — Quyền truy cập tin: định nghĩa, các đường mất quyền, hội thoại read-only   [MỘT PHẦN — BA + Dev]
- **Trích:** BR-15, AC-24 (NRDX:145, :176); G003 BR12 (G003:308); G002 thu hồi chia sẻ (G002:165); G008 BR11 rời / giải tán → read-only (G008:297); G003 BR25 (G003:321). Đ-20.
- **Hỏi:** (a) "Có quyền truy cập tin" = có quyền xem hội thoại (G003 BR02 / G002 BR09) — đúng? (b) Các đường mất quyền cần phủ: gỡ chia sẻ TK, gỡ phân công hội thoại, khoá / xoá nhân sự, xoá TK Zalo (hard delete G002:140) — popup đóng ngay (realtime) hay ở thao tác kế tiếp; có thông báo gì? (c) "Đóng **toàn bộ** popup" — có thể có nhiều popup cùng lúc (ví dụ popup + viewer ảnh mở từ vùng xem trước)? (d) Nhóm X đã rời / bị giải tán (read-only): menu `{N}` và popup còn dùng được? (e) Contract lấy danh sách người xem (để test IDOR / cross-workspace ở tầng dữ liệu).
- **Ảnh hưởng:** AC-24, BR-15, case security. **QA tạm:** (a) theo G003 / G002; gỡ chia sẻ TK khi popup mở viết đủ; (b) phần "thời điểm đóng", (d), (e) → `Chờ Q-20`.

### Q-21 — Câu chữ nội bộ NR   [KHÔNG CHẶN — BA]
- **Trích:** Đ-08, Đ-17, Đ-18, Đ-19.
- **Hỏi xác nhận:** (a) BR-06 "tin gửi đi cuối cùng" = tin cuối **toàn hội thoại** và là tin gửi đi (như BR-04)? (b) Chạm avatar trên mobile chỉ mở popup **trong nhóm**; hội thoại cá nhân chạm không làm gì? (c) Tooltip `Đã xem - {Tên}` cũng áp dụng hội thoại cá nhân trên desktop? (d) Tên mục menu là `{N} người đã xem` (NR), không phải "Người đã xem…" (G036 BR21)?
- **QA tạm (GA-03):** (a) có; (b) có; (c) có; (d) theo NR.

### Q-22 — Thời gian từ khi người nhận đọc đến khi avatar hiện; ngưỡng "không yêu cầu tải lại"   [KHÔNG CHẶN — BA + Dev]
- **Trích:** BR-12 realtime (NRDX:142), BR-05 "ẩn ngay" (NRDX:135). NR không có ngưỡng thời gian.
- **QA tạm:** case assert "cập nhật không cần tải lại trong thời gian chờ cấu hình (đề xuất ≤ 30 s)"; perf-smoke chỉ đo và báo, không là tiêu chí pass / fail cho tới khi BA / Dev chốt.

### Q-23 — Ảnh mẫu vùng xem trước khác cách thể hiện tin gửi đi của G036   [KHÔNG CHẶN — BA]
- **Trích:** NRDX:121; ảnh mẫu (tên "Lan Anh" phía trên, avatar trái trong bong bóng) vs G036 BR07 / BR08 (G036:140-141). Đ-15.
- **QA tạm:** ảnh mẫu là minh hoạ; vùng xem trước assert "giống cách tin đó hiển thị trong hội thoại" (tên nhân viên + giờ, hoặc không tên với tin từ điện thoại G003 AF05).

> **Q-24…Q-37 bổ sung 2026-11-04** sau Phase 2–3. Nhóm ảnh hưởng ghi theo nhóm của plan (N1…N10, X = hồi quy, XP = exploratory / perf-smoke — TP §1.3), **không** ghi ID case vì file case cuối đang đánh số lại. Chi tiết đầy đủ ở nguồn ghi trong từng câu.

### Q-24 — Ai cấp tài khoản Zalo thật + thiết bị cho người nhận; Zalo PC / web có phát receipt như app điện thoại?   [CHẶN thực thi — PO / Dev / QA lead]
- **Nguồn:** phát sinh ở plan (TP §5.3).
- **Trích:** hard gate `cross-service-e2e`; TP §3.2 cần tối thiểu 13 TK Zalo thật (X, Y, Z + XQ dự phòng + R1…R9), mỗi người nhận một thiết bị / phiên Zalo; BR-07 / BR-08 "mở hội thoại trên **ứng dụng** Zalo" (NRDX:137-138).
- **Hỏi:** (a) Nguồn TK (SIM test, TK nội bộ); được dùng TK cá nhân nhân viên không? (b) Đọc trên Zalo PC / chat.zalo.me có receipt tương đương app điện thoại? (c) Giới hạn Zalo khi tạo nhóm / gửi nhiều tin / thêm-xoá thành viên liên tục (nguy cơ khoá TK)?
- **Ảnh hưởng:** mọi case cần receipt thật ở N1–N9, X. Thiếu → chỉ chạy được trên receipt bơm → **không đạt** hard gate cross-service.

### Q-25 — "Mobile" trong NR là app Gopany native (Android / iOS) hay web mobile; có thiết kế mobile cho avatar / popup?   [MỘT PHẦN — BA]
- **Nguồn:** phát sinh ở plan (TP §5.3, giả định GA-07 ở TP §1.4).
- **Trích:** "web desktop và mobile" (NRDX:30); popup "giữa màn hình… trên desktop và mobile" (NRDX:115); ảnh UI chỉ desktop (RK-09).
- **Hỏi:** (a) Nền tảng mobile phải nghiệm thu? (b) Có Figma mobile (vị trí avatar dưới tin, `+N`, menu long-press, popup)?
- **Ảnh hưởng:** N10, phần mobile của N6. **QA tạm:** GA-07; dạng popup mobile → `Chờ Q-12 (b)`.

### Q-26 — Mức nghiệm thu a11y cho popup / avatar / `+N`?   [KHÔNG CHẶN — BA / QA lead]
- **Nguồn:** phát sinh ở plan (TP §5.3).
- **Hỏi:** Vi phạm axe mức nào là defect chặn (critical / serious)? Có yêu cầu trình đọc màn hình không?
- **Ảnh hưởng:** N10 (a11y), exit criteria. **QA tạm:** axe critical = 0 là điều kiện exit; serious và kiểm tay ghi finding mức Usability, không chặn.

### Q-27 — Có giữ env / build bản trước khi NR lên để làm baseline hồi quy?   [KHÔNG CHẶN — Dev / QA lead]
- **Nguồn:** phát sinh ở plan (TP §5.3).
- **Trích:** X-R2 ("nhân sự đã đọc" giữ nguyên, Q-02) và nhãn thu hồi (Q-04) chỉ assert được bằng "giống bản trước".
- **Hỏi:** Env cũ còn chạy song song không; nếu không, Dev báo trước thời điểm deploy NR để QA chụp baseline trên staging?
- **Ảnh hưởng:** X, N7, N9 (phần tin đến so baseline). **QA tạm:** chụp baseline X-R1…R10 trước deploy; không có baseline → so theo spec hiện hành, Note "không có baseline".

### Q-28 — Tooltip `Đã xem - {Tên}` "một dòng" khi tên dài; tên dài trong ô lưới popup?   [KHÔNG CHẶN — BA]
- **Nguồn:** phát sinh ở test case (phần P1, `Q-P1-01`).
- **Trích:** tooltip một dòng, tên bên phải avatar trong popup (NRDX:59); tên gợi nhớ tối đa 40 ký tự (G032).
- **Hỏi:** Tên dài (tên gợi nhớ 40 ký tự, tên Zalo dài) thì cắt bằng "…", co chữ hay giới hạn bề rộng tooltip? Ô lưới popup xử lý thế nào?
- **Ảnh hưởng:** N1 (tên người xem, AC-04), N6 (lưới popup). **QA tạm:** case nhóm B **đo & ghi**, không assert pass / fail cách cắt.

### Q-29 — Tin X gửi từ app Zalo, đồng bộ về là tin cuối: ô dưới tin có "Đã gửi" trước khi có người xem?   [KHÔNG CHẶN — BA]
- **Nguồn:** phát sinh ở test case (phần P1, `Q-P1-02`).
- **Trích:** NR §3.1 / §4.1 tính tin X gửi từ app Zalo là tin gửi đi (NRDX:36); G003 AF05 không nói ô trạng thái của tin này.
- **Hỏi:** Tin gửi từ app Zalo khi chưa có xác nhận xem hiện "Đã gửi" như tin gửi từ Zalo Chat, hay không có ô trạng thái?
- **Ảnh hưởng:** N1 (tin gửi từ app Zalo, nhóm B), N3 (tin mới từ app Zalo ẩn avatar tin trước). **QA tạm:** phần "Đã gửi" trước khi có người xem **đo & ghi**; phần avatar khi có người xem assert theo NR + GA-01.

### Q-30 — Thành viên rời nhóm rồi được thêm lại: tin X gửi lúc vắng mặt có được tính đã xem khi đọc tiếp?   [KHÔNG CHẶN — BA]
- **Nguồn:** phát sinh ở test case (phần P2, `Q-P2-01`).
- **Trích:** BR-08 thành viên mới (NRDX:138); BR-11 (NRDX:141).
- **Hỏi:** Người vào lại áp quy tắc "thành viên mới" (BR-08) hay giữ phạm vi lịch sử cũ; tin gửi trong thời gian vắng mặt và trước lần vào lại có được tính?
- **Ảnh hưởng:** N4 (nhóm B). **QA tạm:** case nhóm B đo & ghi; liên quan Q-06 nếu toggle lịch sử BẬT.

### Q-31 — Click / chạm avatar hoặc tên một người trong lưới popup có hành vi gì?   [KHÔNG CHẶN — BA]
- **Nguồn:** phát sinh ở test case (phần P2, `Q-P2-02`).
- **Trích:** BR-14 (NRDX:144) và §5 chỉ mô tả mở / đóng popup, không nói thao tác trên từng người trong lưới.
- **Hỏi:** Mở hồ sơ, mở hội thoại cá nhân, hay không phản hồi?
- **Ảnh hưởng:** N6 (nhóm B). **QA tạm:** case nhóm B ghi hành vi quan sát được; chỉ assert popup không lỗi / không đóng bất thường.

### Q-32 — "Giữ trạng thái sidebar" khi đóng popup là sidebar nào?   [KHÔNG CHẶN — BA]
- **Nguồn:** phát sinh ở test case (phần P2, `Q-P2-03`).
- **Trích:** BR-14 (NRDX:144), AC-23[2] (NRDX:175).
- **Hỏi:** Danh sách hội thoại bên trái (thu gọn / mở rộng), panel thông tin hội thoại bên phải, hay cả hai?
- **Ảnh hưởng:** N6. **QA tạm:** kiểm cả hai sidebar.

### Q-33 — Dạng dữ liệu "không đủ để xác định đã đọc trước khi thu hồi" (AC-27[3]) là gì để Dev bơm đúng?   [MỘT PHẦN — Dev + BA; chặn **thực thi**, không chặn thiết kế, gộp với Q-17]
- **Nguồn:** phát sinh ở test case (phần P2, `Q-P2-04`).
- **Trích:** BR-17 (NRDX:147), AC-27[3] (NRDX:179).
- **Hỏi:** Receipt không có mốc thời gian đọc, mốc đọc trùng mốc thu hồi, receipt theo mốc hội thoại không gắn tin…?
- **Ảnh hưởng:** N7 (BR-17 / AC-27, tin còn cuối và không còn cuối). Case viết đủ; chạy chưa có câu trả lời + công cụ → `Blocked (Chờ Q-17 / Q-33)`.

### Q-34 — BR-11 "không tự hết hạn theo số ngày": hệ thống có mốc lưu trữ / dọn dữ liệu nào cần kiểm sát hơn?   [KHÔNG CHẶN — BA + Dev]
- **Nguồn:** phát sinh ở test case (phần P3, `Q-P3-01`).
- **Trích:** BR-11 (NRDX:141) không nêu mốc.
- **Hỏi:** Có chính sách lưu tin / dọn dữ liệu (vd theo ngày) cần chọn mốc seed sát hơn không?
- **Ảnh hưởng:** N8 (BR-11 dữ liệu lâu ngày; cần Dev seed — Q-17). **QA tạm:** giả định không có mốc; Dev seed 31 ngày và 400 ngày.

### Q-35 — TK nguồn ở trạng thái Ngắt kết nối: avatar người xem dưới tin cuối còn hiển thị?   [KHÔNG CHẶN — BA; giả định tạm]
- **Nguồn:** phát sinh ở test case (phần P3, `Q-P3-02`).
- **Trích:** BR-13 chỉ nói "xem được số lượng và danh sách người xem đã lưu… không xóa dữ liệu đã có" (NRDX:143); BR-04 4 điều kiện hiển thị avatar.
- **Hỏi:** Avatar dưới tin cuối có ẩn khi TK nguồn mất kết nối không?
- **Ảnh hưởng:** N8 (BR-13 / AC-22, cả ca popup đang mở khi mất kết nối). **QA tạm:** avatar vẫn hiện (xem giả định tạm Q-35 ở §9).

### Q-36 — User không có quyền mở URL hội thoại / popup: hệ thống hiển thị gì; có ghi log truy cập trái phép?   [KHÔNG CHẶN — BA + Dev]
- **Nguồn:** phát sinh ở test case (phần P3, `Q-P3-03`).
- **Trích:** BR-15, AC-24 (NRDX:145, :176). Liên quan Q-20 (e).
- **Hỏi:** Trang không có quyền, chuyển hướng, hay thông điệp; có log truy cập trái phép không?
- **Ảnh hưởng:** N9 (cùng workspace không được chia sẻ, workspace khác dán URL, URL cũ / nút Back sau khi mất quyền). **QA tạm:** case chỉ assert "không lộ số lượng / tên người xem"; màn hiển thị ghi nhận, không assert.

### Q-37 — App mobile ở nền khi có dữ liệu người xem mới: có coi là "phiên đang mở"; mở lại app phải hiện ngay hay cho kéo làm mới?   [KHÔNG CHẶN — BA]
- **Nguồn:** phát sinh ở test case (phần P3, `Q-P3-04`).
- **Trích:** BR-12 cập nhật các phiên đang mở không cần tải lại (NRDX:142).
- **Ảnh hưởng:** XP (charter mobile), liên quan N8 (realtime) và N10. **QA tạm:** quan sát & ghi trong charter, không assert.

### Tóm tắt bảng Q

**37 câu**: Q-01…Q-23 (intake), Q-24…Q-27 (phát sinh ở plan), Q-28…Q-37 (phát sinh ở test case). Câu mới đánh tiếp từ Q-38.

| Mức | Câu |
|---|---|
| **[CHẶN]** | **Q-06** (thành viên mới khi toggle lịch sử BẬT / bật lại), **Q-17** (công cụ Dev — chặn **thực thi**, không chặn thiết kế), **Q-24** (TK Zalo thật + thiết bị — chặn **thực thi**) |
| [MỘT PHẦN] | Q-01, Q-02, Q-03, Q-05, Q-07, Q-08, Q-09, Q-10, Q-12, Q-14, Q-15, Q-16 (toàn cục → GA-01), Q-20, Q-25 (→ GA-07), Q-33 (chặn thực thi, gộp Q-17) |
| [KHÔNG CHẶN] | Q-04, Q-11, Q-13, Q-18, Q-19, Q-21, Q-22, Q-23, Q-26, Q-27, Q-28, Q-29, Q-30, Q-31, Q-32, Q-34, Q-35 (giả định tạm), Q-36, Q-37 |

Người trả lời: **BA** = Q-01…Q-14, Q-18, Q-19, Q-21, Q-23, Q-25, Q-28…Q-32, Q-35, Q-37 (Q-05, Q-10, Q-15, Q-20, Q-22, Q-33, Q-34, Q-36 cùng Dev); **Dev** = Q-16, Q-17 (+ phần Dev của Q-05, Q-10, Q-15, Q-20, Q-22, Q-33, Q-34, Q-36); **PO / Dev / QA lead** = Q-24; **BA / QA lead** = Q-26; **Dev / QA lead** = Q-27.

## 9. Giả định minh bạch đề xuất (cho Q ảnh hưởng toàn cục / rộng)

Mỗi case dùng giả định ghi câu điều kiện ở cột Note.

- **GA-01 (Q-16):** Zalo trả receipt cho cả hội thoại cá nhân và nhóm, cho tin văn bản / ảnh / cụm ảnh / file / sticker, cho tin X gửi từ Zalo Chat **và** từ app Zalo. Kỳ vọng viết theo NR; điều Zalo thực tế không cung cấp sẽ ghi nhận khi thực thi (Blocked + Dev xác nhận), **không** đổi kỳ vọng hàng loạt. Tin gửi trước phát hành **không** nằm trong phạm vi case (chỉ dùng tin tạo sau khi có build).
- **GA-02 (Q-01):** Ô dưới tin cuối chỉ có `Đang gửi` / `Đã gửi` / `Lỗi gửi` / avatar; không có `Đã nhận`, không nhãn chữ `Đã xem`. "Nếu BA giữ `Đã nhận` thì case AC-01[1], AC-05[2], AC-10, AC-13[2] đổi kỳ vọng."
- **GA-03 (Q-21):** "Tin cuối" luôn là tin cuối **toàn hội thoại** (BR-04 thắng BR-06); popup chỉ có ở nhóm (desktop + mobile); tooltip desktop áp dụng cả cá nhân; tên mục menu theo NR.
- **GA-04 (Q-18):** Avatar tin trước ẩn ngay khi tin mới xuất hiện ở trạng thái Đang gửi và giữ ẩn nếu tin mới lỗi.
- **GA-05 (Q-11):** Hàng sticker — avatar = người xem của sticker cuối.
- **GA-06 (Q-14):** TK nguồn khác (Y) là TK Zalo khác → được tính người xem tin X.
- **GA-07 (Q-25, phát sinh ở plan — TP §1.4):** "Mobile" ở NRDX:30 = **app Gopany native Android + iOS**; web ở viewport hẹp (G036 BR28, 390px) kiểm như hồi quy hiển thị cảm ứng. Popup trên mobile là **popup giữa màn** theo NRDX:115 (dạng bottom sheet → `Chờ Q-12 (b)`). Nhóm có điều kiện: N10, phần mobile của N6.
- **Giả định tạm Q-35 (phát sinh ở test case, không cấp mã GA):** avatar dưới tin cuối **vẫn hiện** khi TK nguồn mất kết nối, vì 4 điều kiện BR-04 vẫn đúng và BR-13 "không xóa dữ liệu đã có" (NRDX:143). Case ghi `[giả định Q-35]` ở Note (bản phần đang ghi `Q-P3-02`). Nhóm có điều kiện: N8. BA trả lời khác → rà lại case BR-13 / AC-22 của N8.

## 10. Rủi ro

| # | Rủi ro | Mức | Ứng phó |
|---|---|---|---|
| RK-01 | **Phụ thuộc Zalo bên thứ ba:** receipt không đều, trễ, hoặc bị cài đặt riêng tư chặn → kết quả black-box không tái lập | Cao | Dữ liệu test cố định (TK đã bật đã xem), thời gian chờ có cấu hình, ghi rõ trạng thái cài đặt hai phía trong Precondition; Dev bơm receipt cho ca quyết định (Q-17) |
| RK-02 | **Rò rỉ danh sách người xem** qua tài khoản nguồn / workspace khác hoặc sau khi mất quyền (hard gate) | Cao | Case security nhóm A + exploratory 2 workspace; cần contract để thử tầng dữ liệu (Q-20e) |
| RK-03 | **Sai số đếm vĩnh viễn** (trùng, lùi mốc, mất người xem) — Zalo không gửi lại | Cao | Case AC-15, BR-12, BR-17 với Dev hook; đối chiếu log / bản ghi (yêu cầu Dev 5) |
| RK-04 | **Lẫn hai bộ avatar** (nhân sự đã đọc vs người nhận Zalo) dưới cùng một vùng | Trung bình | Q-02; regression R2 |
| RK-05 | **Regression thu hồi / ghim / menu** do "menu chỉ gồm {N}" (kẹt slot ghim G014) | Trung bình | Q-03; R3, R4 |
| RK-06 | **Thành viên mới + toggle lịch sử BẬT** làm danh sách người xem tin cũ tăng đột biến | Trung bình | Q-06 (CHẶN nhóm case) |
| RK-07 | **Flaky** do realtime nhiều phiên và thời điểm thu hồi / receipt | Trung bình | Không assert theo giây; automation chỉ chọn ca ổn định (hiển thị, menu, popup, quyền); ca đua thời gian giữ manual / exploratory |
| RK-08 | **Spec chưa đồng bộ** (G003 v1.11, G036 v1.0 Draft, G014, G032) → Dev làm theo spec cũ | Trung bình | Đ-01…Đ-16 gửi BA cùng Q; case ghi Trace NR, Note nêu spec vênh |
| RK-09 | **Mobile app** chưa có ảnh UI (chỉ mẫu desktop) | Thấp–TB | Checklist mobile theo NR; ảnh mobile hỏi BA khi có Figma |
| RK-10 | NR **Draft**, chưa có ID / Priority / Change Log → có thể đổi BR/AC | Thấp–TB | Ghi phiên bản đọc (2026-11-04, file "(2)") trong plan; rà lại khi file đổi |

## 11. Viết được ngay (không chờ BA)

- **Hiển thị cơ bản:** AC-01, AC-03 (số lượng, `+N`), AC-04, AC-05, AC-06 (4 trường hợp nêu), AC-07, AC-08, AC-09, AC-10, AC-12, AC-13, AC-16, AC-17, AC-25.
- **Popup:** AC-11 (desktop + mobile, đóng menu khi mở từ menu, hover mục menu không mở), AC-23[1][2][3], AC-26, AC-29 (trừ thứ tự).
- **Trạng thái gửi / đếm:** AC-02[2][3][4], AC-15[1][2].
- **Thu hồi:** AC-18 (trừ vế "chỉ gồm" với tin đang ghim), AC-19, AC-20, AC-21[1][3].
- **Lưu / quyền / cài đặt:** AC-22[1][4], AC-24[1][2][3] trên UI (gỡ chia sẻ TK khi popup mở; 2 workspace), AC-28[1]…[5], AC-14 (toggle OFF).
- **Tin gửi từ app Zalo** (§2.3), BR-05 tin mới từ app Zalo.
- **Regression** R1, R3 (trừ Bỏ ghim), R4, R5, R6, R7, R8, R9.
- **Viết bước, Expected `Chờ`:** Q-02 (cùng hiện hai bộ avatar), Q-03 (tin thu hồi đang ghim, tin thu hồi không người xem), Q-05 (mốc đọc không phải tin gửi đi), Q-06 (toggle BẬT), Q-07 (thứ tự), Q-08 (loại thông báo khác), Q-09 (Xoá chỉ phía tôi), Q-10 (thu hồi một phần cụm), Q-12 (Esc / lớp phủ / mobile / vùng xem trước), Q-15 (khôi phục, bù receipt), Q-18 (xoá tin lỗi), Q-20 (thời điểm đóng, read-only, tầng dữ liệu).
- **Viết đủ, thực thi cần Dev (Q-17):** AC-02[1], AC-15[3][4], AC-22[2][3], AC-27[1][2][3], BR-11 không hết hạn, BR-12 lệch thứ tự.

## 12. Kết quả intake (output block)

```yaml
status: high-risk-confirmed   # quyết định thường trực của Hồng 2026-10-30, áp 2026-11-04
featureId: "NR-DA-XEM-TIN-GUI"
caseCode: "DXTG"
lane: high-risk
flags: [security-test, multi-tenant-isolation, cross-service-e2e, data-integrity, regression-scope, flaky-risk]
hardGatesTriggered: [security-test, multi-tenant-isolation, cross-service-e2e]
testDepth: "Happy/Edge/Error đủ BR-01..BR-17 + AC-01..AC-29 + exploratory + a11y + automation regression (scope đã xác nhận thường trực)"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke, security-test]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria, qa-testcase-mobile]
traceAxes: "BR-01..BR-17 (trục chính) · AC-01..AC-29 -> BR (§2.2) · §4/§5 cho tên người xem (AC-04), lưới popup (AC-16, AC-29)"
questions: 37   # Q-01..Q-23 intake; Q-24..Q-27 phát sinh ở plan; Q-28..Q-37 phát sinh ở test case (bổ sung 2026-11-04)
blockingQuestions: [Q-06, Q-17, Q-24]   # Q-17, Q-24 chặn thực thi, không chặn thiết kế; Q-33 MỘT PHẦN, chặn thực thi gộp Q-17
assumptions: [GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-07]   # + giả định tạm Q-35 (không mã GA)
discrepancies: 23   # Đ-01..Đ-16 với spec khác, Đ-17..Đ-23 nội bộ NR
reason: "NR mở bề mặt dữ liệu mới (danh sách TK Zalo đã xem từng tin) phải đúng quyền và cô lập theo workspace / tài khoản nguồn (BR-02, BR-15, AC-24 -> security-test + multi-tenant-isolation), và chỉ kiểm chứng được qua chuỗi Zalo -> hub-chat-zalo -> Gopany -> realtime nhiều phiên (cross-service-e2e). Thêm data-integrity (dedupe, không lùi mốc đọc, receipt sau thu hồi), regression-scope (trạng thái gửi, thu hồi, menu, ghim, cảm xúc, tên gợi nhớ) và flaky-risk (receipt Zalo bất định, realtime). 6 flag + 3 hard gate -> high-risk."
nextAction:
  - "high-risk-confirmed (quyết định thường trực Hồng 2026-10-30) -> parent gọi qa-test-planner (Phase 2) rồi qa-test-case-writer (Phase 3) shift-left"
  - "Gửi Q-01..Q-23 + Đ-01..Đ-23 cho BA/Dev song song; ưu tiên BA: Q-06, Q-03, Q-02, Q-01, Q-08, Q-20; ưu tiên Dev: Q-17, Q-16, Q-15"
  - "Case Q-06 viết bước, Expected 'Chờ Q-06', không tính độ phủ; case cần công cụ Dev viết đủ, thực thi Blocked tới khi Q-17 có câu trả lời"
  - "Áp GA-01..GA-06 có câu điều kiện ở Note; không Chờ hàng loạt"
```

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-04 | QA (qa-intake-classifier) | Tạo intake lần đầu cho NR "Hiển thị người đã xem tin nhắn gửi đi" (file "(2)", Draft 30/10/2026): nguồn + AC-source, trục BR-01..BR-17 + bảng AC-01..AC-29 -> BR, flag + lane (high-risk: 3 hard gate security-test, multi-tenant-isolation, cross-service-e2e + data-integrity, regression-scope, flaky-risk), gate áp quyết định thường trực 2026-10-30, 23 điểm vênh (16 với G003/G036/G014/G032/G008/G002/G031/CRTH/CRLS, 7 nội bộ NR), 23 câu hỏi (CHẶN: Q-06; Q-17 chặn thực thi), 6 giả định, môi trường + dữ liệu, phân loại black-box / cần Dev, regression, rủi ro. |
| 2026-11-04 | QA (qa-intake-classifier) | Bổ sung 14 câu hỏi vào §8: Q-24…Q-27 phát sinh ở plan (TP §5.3) và Q-28…Q-37 phát sinh ở test case (Q tạm của phần P1/P2/P3: Q-P1-01→Q-28, Q-P1-02→Q-29, Q-P2-01…04→Q-30…Q-33, Q-P3-01…04→Q-34…Q-37); nhóm ảnh hưởng ghi theo N1…N10/X/XP, không ghi ID case. Thêm Q-24 vào CHẶN (thực thi). §9 thêm GA-07 (Q-25, từ TP §1.4) và giả định tạm Q-35 (avatar dưới tin cuối vẫn hiện khi TK nguồn mất kết nối). Cập nhật tóm tắt bảng Q (37 câu) và output block §12. |
