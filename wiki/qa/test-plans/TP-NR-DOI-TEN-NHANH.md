---
id: TP-NR-DOI-TEN-NHANH
feature: NR-DOI-TEN-NHANH (chưa có FEAT — không có FEAT spine; nguồn = NR "Bổ sung thao tác đổi tên nhanh và thông báo đổi tên nhóm trong hội thoại", Approved 15/10/2026, + spec phụ thuộc trong tailieu/)
caseCode: DTNH
createdBy: QA
createdAt: 2026-11-16
status: Ready          # Draft | Ready | Executing | Signed-off — Ready = design xong (Hồng chọn "Duyệt, chạy review" trong phiên /qa-orchestrator 17/11/2026; review loop 1 = 95 pass), CHƯA có build để chạy
lane: high-risk
---

# TP-NR-DOI-TEN-NHANH: Test Plan — [Zalo Chat] Đổi tên nhanh tại đầu hội thoại + thông báo đổi tên nhóm trong đoạn chat

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md` và không có `.project-config.yml` → config inline (disciplines = [qa], nền tảng **web desktop**, automation **chưa có hạ tầng**). AC-source =
> - `tailieu/[NR] [ZALO CHAT] Bổ sung thao tác đổi tên nhanh và thông báo đổi tên nhóm trong hội thoại.md` (New Request, 15/10/2026, BA Nguyễn Thị Phương Thảo, Status **Approved**, ID "—"; đọc đủ dòng 1-81; trích `DTNH-NR:<dòng>`): §1-§3 (DTNH-NR:16-43), §4 **NR-01, NR-02** (DTNH-NR:49-50), §5 **AC-01…AC-08** (DTNH-NR:60-67), §6 Data Migration (DTNH-NR:73). NR không có mã BR, Exception, state machine, ảnh UI; Change Log trống (DTNH-NR:77-79).
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-NR-DOI-TEN-NHANH.md` — nguồn + spec phụ thuộc §1, bảng NR / AC §2.1, quy tắc không có AC §2.2, căn cứ "logic hiện tại" C1…C14 §2.3, flag / lane §3, điểm vênh Đ-01…Đ-10 §4, ảnh hưởng chéo §4A, dữ liệu §5, black-box vs cần Dev §6, regression R1…R9 §7, câu hỏi Q-01…Q-32 §8 (Q-21…Q-23 ở plan mục 5.3; Q-24…Q-32 phát sinh từ case, ghi ở intake §8), giả định GA-01…GA-09 §9, rủi ro RK-01…RK-08 §10. Plan này **không chép lại** các mục đó, chỉ trỏ.
>
> **Cách test (đã chốt):** NR là bản duy nhất và hiện hành; spec khác (G032 (1), G011, G008, G026, G003, G036…) chưa phản ánh NR hoặc tự lệch nhau = **spec chưa cập nhật**, không phải thiếu file. Trục truy vết = **NR-01 / NR-02 + AC-01…AC-08** (không có BR). Quy tắc chỉ có ở INTAKE §2.2 (giữ trạng thái sidebar, cùng dữ liệu hai nơi, tooltip đúng chữ, không backfill, hủy popup không tạo thông báo…) → Trace theo NR-01 / NR-02 / mục NR, case thuộc **nhóm B (QA bổ sung)** nếu không có AC.
>
> **Chuỗi UI:** dùng NGUYÊN VĂN NR: tooltip *"Đặt tên gợi nhớ"* (cá nhân) / *"Đổi tên nhóm"* (nhóm); thông báo *Tên nhóm đã đổi thành "{Tên nhóm mới}"* (tên mới in đậm, icon bút, căn giữa). Tiêu đề popup tên gợi nhớ giữ baseline G032 *"Đổi tên gợi nhớ"* (GA-09). Chỗ NR không nêu (nút / Enter / Esc của popup nhóm, avatar / tên người đổi, mốc giờ, thu gọn) → case ghi ❓ + tên câu hỏi, **không** tự chế chuỗi.
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa` / `status.qa`, **KHÔNG tick FEAT §4.4**. Khi BA / orchestrator tạo FEAT → backfill `feature:` và tick row "Test plan".
>
> **Quyết định của Hồng (16/11/2026):** giữ lane **high-risk** (4 flag, **không hard gate**), chọn **shift-left tiếp Phase 2–3**, **duyệt hết GA-01…GA-09**, không thu hẹp phạm vi. Case phụ thuộc Q chặn một nhóm (**Q-09** — vai đổi tên nhóm ngoài trưởng nhóm) viết đủ bước + dữ liệu, Expected ghi `Chờ Q-09`, **không tính phủ**. **Q-01 / Q-02** chặn toàn cục → áp **GA-01 / GA-02**, mọi số phủ **có điều kiện GA-01, GA-02** (không `Chờ` hàng loạt). Câu hỏi gửi BA song song. Công cụ / baseline của Dev (Q-21 mới) chặn **thực thi**, không chặn thiết kế: chưa có → `Blocked (Chờ Q-21)`.
>
> Quy ước nhãn case: `Chờ Q-nn` = case viết đủ bước + dữ liệu, Expected ghi "theo NR + giả định tạm (nếu có) + tên câu hỏi"; chưa đóng, **không tính vào AC coverage**. Case dùng giả định GA-xx ghi câu điều kiện ở cột Note.

## 1. Scope

- **FEAT:** NR-DOI-TEN-NHANH — tại **đầu hội thoại** (hội thoại cá nhân + nhóm, web desktop) thêm **icon chỉnh sửa cạnh tên** hiện khi hover (chỉ user có quyền hiện tại), click mở popup *Đặt tên gợi nhớ* của đúng khách hàng / popup *Đổi tên nhóm* của đúng nhóm, dùng được khi sidebar đóng hoặc mở và giữ nguyên trạng thái sidebar; và khi **đổi tên nhóm thành công** (từ đầu hội thoại **hoặc** sidebar) hiển thị thêm **một thông báo hệ thống trong đoạn chat** (căn giữa, icon bút, tên mới in đậm, không tương tác), giữ nguyên toast; toàn bộ logic đặt / đổi / gỡ tên gợi nhớ và đổi tên nhóm hiện tại giữ nguyên (DTNH-NR:16, :22-23, :31-37).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, regression, exploratory, a11y, security-test (black-box), trên:

- **NR-01, NR-02** (DTNH-NR:49-50), **AC-01…AC-08** (DTNH-NR:60-67);
- Quy tắc không có AC riêng (INTAKE §2.2): giữ trạng thái sidebar khi mở popup, cùng dữ liệu đúng liên hệ / nhóm giữa đầu hội thoại và sidebar (và khi chuyển hội thoại), tooltip đúng chữ, vị trí thông báo theo thời điểm thành công, **không backfill** (DTNH-NR:73), hủy / đóng popup không tạo thông báo;
- **Phủ định ngoài phạm vi** (nhóm B): đặt / đổi tên gợi nhớ không tạo thông báo (AC-03 chỉ nêu gỡ; DTNH-NR:41), không có entry mới ở Danh bạ (DTNH-NR:42), không có thao tác mới ở Hồ sơ khách hàng (DTNH-NR:43);
- **Chuỗi cross-service thật:** đổi tên nhóm / tên gợi nhớ từ Gopany → hub-chat-zalo → Zalo (bên thứ ba) → cập nhật hệ thống → realtime nhiều phiên; có / không có thông báo (AC-06[1] vs [2]) phụ thuộc kết quả thật từ Zalo (flag `cross-service-e2e`);
- **Quyền** (flag `security-test`): ma trận vai × loại hội thoại × kết nối; user không quyền **không có lối vào** từ header; mất quyền khi popup đang mở. **Ép đường vào ở tầng dữ liệu** cần công cụ Dev (Q-21 #5);
- **Hồi quy** logic hiện có mà NR chạm (nhóm **X**, mục 1.6) và **smoke "logic hiện tại" qua lối vào mới** (bảng parity header ↔ sidebar, mục 1.5-j).

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — tạo bản ghi thông báo, gọi Zalo, đồng bộ realtime, contract hub ↔ Gopany, kiểm quyền ở tầng service. QA **không lặp lại**; chỉ kiểm hệ quả quan sát được.
- **NR §3.2 (DTNH-NR:41-43):** thông báo trong đoạn chat khi đặt / đổi / gỡ tên gợi nhớ cá nhân · thao tác đặt tên gợi nhớ từ Danh bạ · sửa trường Họ và tên trong Hồ sơ khách hàng. Không viết case chức năng; chỉ viết case **âm tính** "không xuất hiện" (N9, AC-03 vế không thông báo).
- **Logic nội tại giữ nguyên** (DTNH-NR:36): giới hạn ký tự, chuẩn hoá nhập, quyền, kết nối, validation, hủy, xử lý lỗi, đồng bộ — **không rà sâu** (INTAKE phạm vi đã giới hạn); chỉ **smoke** qua lối vào mới + hồi quy ở nhóm X. Sâu hơn thuộc test case G032 / G008 hiện có.
- **Mobile / màn hẹp** (NR chỉ web desktop, DTNH-NR:31). Không `qa-testcase-mobile`.
- **Thông báo từ nguồn ngoài Gopany** (đổi tên trên app Zalo, do người khác đổi): NR chỉ nói "từ đầu hội thoại và sidebar" → chỉ quan sát / `Chờ Q-03`, không viết kỳ vọng chức năng.
- **Perf-smoke:** không áp dụng (không batch / đọc nặng; INTAKE §3.1).
- **Hành vi nội tại của Zalo** (khi nào Zalo từ chối, giới hạn tần suất đổi tên): không phải đối tượng test; khi Zalo cư xử khác kỳ vọng → `Blocked` + Dev xác nhận, không tự gán defect Gopany.

### 1.3 Nhóm test (chiến lược thiết kế)

Mỗi NR / AC thuộc **đúng một** nhóm chính; tham chiếu chéo ghi ở cột "Ghi chú" / mục 1.5. Số case là **ước lượng** (qa-test-case-writer chốt; mỗi AC ≥ 1 case, Happy + Edge + Error theo testDepth). `Chờ` = số case ước lượng ở trạng thái `Chờ Q-nn`.

> **Đặt tên nhóm:** theo brief, **X = nhóm hồi quy**; exploratory + a11y đặt là **XP** (giữ quy ước `TP-NR-DA-XEM-TIN-GUI`; khác TP-G034 / TP-CRNR). Tên nhóm dữ liệu (NHOM-…) tách khỏi tên nhóm case (N1…N9) để khỏi nhầm.

| Nhóm | Tên | NR / AC | Kỹ thuật thiết kế | Q / GA liên quan | Ước lượng (≈ Chờ) |
|---|---|---|---|---|---|
| **N1** | Icon đầu hội thoại: hover / tooltip / ẩn / mở popup đúng đối tượng | NR-01 · AC-01, AC-04[1] | **Decision table "hiện icon"** loại hội thoại × quyền × kết nối × hover (mục 1.5-a); **EP vùng hover** (GA-01); boundary rê vào / ra / lên icon; tên dài cắt `…`; chuyển hội thoại | Q-01 (GA-01), Q-08 (GA-06), Q-11 (GA-09), Q-19 | ~24 (≈1) |
| **N2** | Đặt / đổi / gỡ tên gợi nhớ từ icon (cá nhân) | NR-01 · AC-02, AC-03 | **EP** chưa có / đã có tên × nhập hợp lệ / để trống; smoke chuẩn hoá (trim, thu gọn) + biên 40; hủy ✕ / Esc / nền; cập nhật nơi hiển thị; không thông báo (mục 1.5-b) | Q-12 (Enter), Q-11, Q-18 (GA-08) | ~28 (≈3) |
| **N3** | Đổi tên nhóm từ icon (nhóm) | NR-01 · AC-05 | EP tên hợp lệ; **boundary** 1 / 100 / 101 ký tự, trống (Lưu disabled); prefill đúng nhóm; hủy; cập nhật header / sidebar / danh sách hội thoại / tìm kiếm (mục 1.5-c) | Q-10 (GA-07), Q-12 (c), Q-15, Q-09 (chỉ ca trưởng nhóm viết đủ) | ~22 (≈3) |
| **N4** | Quyền hiển thị icon + đường vào (security-test) | NR-01 · AC-04[2] (+ AC-01 Given) | **Ma trận** vai Gopany × vai Zalo trong nhóm × loại hội thoại × kết nối (mục 1.5-d); header ↔ sidebar cùng ca; mất quyền khi popup mở; đổi vai khi popup mở | **Q-09 [CHẶN nhóm]**, Q-08, Q-19, **Q-21** (#5) | ~28 (≈9) |
| **N5** | Thông báo đổi tên nhóm trong đoạn chat — thành công | NR-02 · AC-06[1], AC-08 | **Bảng nguồn thông báo** (mục 1.5-e); EP định dạng (căn giữa, icon bút, chữ cố định, tên đậm); chuỗi A → B → C; đếm "một thông báo mỗi lần"; vị trí theo thời gian; giữ toast; không chưa đọc / push; preview danh sách = baseline | Q-02 (GA-02), Q-03, Q-04 (GA-03), Q-05 (GA-04), Q-06 (GA-05), Q-14, Q-15 | ~30 (≈6) |
| **N6** | Đổi tên nhóm thất bại / hủy → không tạo thông báo | NR-02 · AC-06[2] | EP nguyên nhân thất bại {ngắt kết nối, mất mạng, không quyền, Zalo từ chối, lỗi lưu thông báo} × lối vào {header, sidebar}; hủy / đóng popup; toast + popup giữ như hiện tại | Q-08 (GA-06), Q-15 (c, d), **Q-21** (#2, #3) | ~14 (≈2) |
| **N7** | Thông báo không tương tác + hiển thị nội dung tên | NR-02 · AC-07 (+ quy tắc tên) | EP thao tác {click icon bút, click nội dung, double-click, chuột phải, hover}; EP tên {100 ký tự, ngoặc kép, ký tự HTML (mô tả bằng lời), emoji, khoảng trắng đầu / cuối}; Expected "nguyên văn tên đã lưu, không thực thi nội dung, không vỡ in đậm / layout" | Q-07, Q-14 (d) | ~18 (≈5) |
| **N8** | Hai lối vào cùng dữ liệu · trạng thái sidebar · nhiều phiên | NR-01 (phần sidebar / dữ liệu) · NR-02 (realtime) | **State** popup {đóng, mở} × sidebar {đóng, mở} (mục 1.5-f); đổi từ sidebar ↔ header cho cùng kết quả; ≥ 2 phiên / nhân sự (phiên đang mở, phiên mở sau); chuyển hội thoại khi popup mở | Q-04 (GA-03), Q-13, Q-10 | ~24 (≈4) |
| **N9** | Âm tính ngoài phạm vi + không backfill (nhóm B) | NR §3.2, §6 | EP {đặt / đổi tên gợi nhớ, gỡ, hủy popup, Danh bạ, Hồ sơ KH, nhóm đổi tên trước khi có build, icon ở vị trí khác} → không thông báo / không entry mới | GA-09 | ~10 (0) |
| **X** | Hồi quy X-R1…X-R9 (R1–R9 của DTNH, khác "R9" của DXTG) + parity header ↔ sidebar | — | Mục 1.6; bảng parity validation × lối vào (mục 1.5-j); chạy lại sau mỗi lần Dev sửa | Q-02, Q-05, Q-18 | ~26 (≈1) |
| **XP** | Exploratory + a11y | — | Charter XP-01…XP-12 (mục 2) + checklist a11y XA-01…XA-08 | Q-13, Q-16, Q-17, Q-19, Q-12 | ~12 charter + ~8 a11y (≈2; không đếm AC) |

> **Số liệu thực tế sau Phase 3 (17/11/2026):** bộ case thực tế sau loop 1 (bổ sung case Negative AC-02 / AC-03 theo MF-3, thêm [DTNH_50]): **231 case (A 192 / B 39)** (đã gộp P1 / P2; review loop 0 đếm 228 = A 189 / B 39). **Chờ 39**, `Blocked (Chờ Q-21)`: A 16 / B 1. **Số hiện hành và ma trận NR / AC → case xem mục *Thống kê* trong `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md`**; các con số ước lượng dưới đây là plan 16/11, không dùng làm số nghiệm thu. Q-24…Q-32 phát sinh từ case (intake §8).

**Tổng ước lượng (plan 16/11) ≈ 244 case (khoảng 210–270) gồm ~12 charter XP, trong đó ≈ 36 `Chờ`** (N1 1 + N2 3 + N3 3 + N4 9 + N5 6 + N6 2 + N7 5 + N8 4 + X 1 + XP 2). Chờ theo Q chính: Q-09 ≈ 9, Q-07 ≈ 3, Q-12 ≈ 3, Q-14 ≈ 3, Q-15 ≈ 3, Q-04 ≈ 3, Q-03 ≈ 2, Q-10 ≈ 2, còn lại ≈ 8 (Q-02 / Q-13 / Q-19…). **Case cần công cụ / baseline Dev (Q-21) ≈ 14** (Zalo từ chối, ép quyền tầng dữ liệu, đối chiếu log thông báo) — viết đủ, **không** tính vào Chờ, nhưng khi chạy có thể `Blocked`.

**Đếm cấu trúc:** NR = 2/2 (NR-01 ở N1–N4, N8; NR-02 ở N5–N7, N8). 8 AC = N1 AC-01 + N2 AC-02, AC-03 + N3 AC-05 + N4 AC-04 + N5 AC-06 + N7 AC-07 + N5 AC-08 = **8**. Quy ước: **AC-04** đếm ở N4 (nhánh [1] viết ở N1 / N4 làm Happy, nhánh [2] ở N4); **AC-06** đếm ở N5 (nhánh [1]) và N6 (nhánh [2]) — mỗi nhánh [n] có ≥ 1 case; mỗi AC ≥ 1 case **không Chờ** (xem exit 4.2 cho AC-04[2] nhóm). Bảng nhóm cột "NR / AC" ghi AC-04[1] ở N1 chỉ để chỉ nơi viết Happy.

### 1.4 Giả định minh bạch (theo quyết định thường trực 2026-10-30, Hồng duyệt 16/11/2026)

GA-01…GA-09 giữ nguyên INTAKE §9 (không chép câu chữ, chỉ nêu điều kiện số phủ). **Plan không thêm GA mới**; câu hỏi mới → Q-21…Q-23 (mục 5.3); Q-24…Q-32 phát sinh từ case, ghi ở intake §8.

| GA | Từ Q | Giả định áp trong plan + case | Điều kiện số phủ |
|---|---|---|---|
| **GA-01** | Q-01 (toàn cục) | "Khu vực đầu hội thoại" = toàn bộ thanh header (avatar, tên, dòng số thành viên, hàng icon thao tác — G003:445-450); hover bất kỳ điểm nào trong thanh → icon hiện cạnh tên; rời thanh → ẩn; thanh ghim, vùng tin, sidebar **không** thuộc vùng; tên dài cắt `…` thì icon vẫn thấy | N1 (AC-01, AC-04[1]), N4, N8 (toàn bộ case hover) |
| **GA-02** | Q-02 (toàn cục) | Thông báo NR-02 là **một** dòng mới mỗi lần đổi thành công từ header / sidebar. Nếu thực tế còn thông báo hệ thống thứ hai cho cùng lần đổi (Zalo đồng bộ về) → **ghi nhận thực tế** (Defect hoặc Q cho BA), không đổi kỳ vọng hàng loạt. **Trước khi thực thi chạy 1 lần đổi tên nhóm trên baseline trước NR** để biết hiện trạng | N5 (AC-06[1], AC-08), N6, X (R4, R5) |
| **GA-03** | Q-04 | Thông báo hiện realtime cho mọi nhân sự / phiên có quyền xem nhóm (cùng TK nguồn + nhóm); phiên mở sau vẫn thấy; TK nguồn khác `Chờ Q-04` | N5, N8 |
| **GA-04** | Q-05 | NR không đổi preview danh sách; chỉ kiểm tên nhóm cập nhật + "preview không đổi so với baseline", **không assert nguyên văn preview** | N3, N5, X-R5 |
| **GA-05** | Q-06 | Thông báo NR-02 là tin hệ thống: không cộng chưa đọc, không push / chuông, không đổi badge | N5, X-R6 |
| **GA-06** | Q-08 | TK ngắt kết nối: icon **vẫn hiện** theo quyền, click → toast chặn theo logic hiện tại, **không mở popup**, không tạo thông báo | N1 (H4, H9), N4, N6 |
| **GA-07** | Q-10 | "Popup Đổi tên nhóm" = màn đổi tên nhóm hiện có của sidebar (ô prefill tên hiện tại, Lưu disabled khi trống, 1-100 ký tự). Case chỉ assert phần NR nêu (mở đúng nhóm, prefill, đóng không lưu, thành công → thông báo); nút / Esc / Enter / nền mờ **ghi nhận thực tế** | N3, N8 |
| **GA-08** | Q-18 | "Logic hiện tại" tên gợi nhớ = **G032 (1)** (ghi lên Zalo, 40 ký tự, BR06 quyền, BR10 CONNECTED); build kiểm thử coi là đã có sidebar đủ; Dev xác nhận | N2, X (R1) |
| **GA-09** | Q-11 + DTNH-NR:73 | Tooltip luôn *Đặt tên gợi nhớ* (cá nhân) / *Đổi tên nhóm* (nhóm), kể cả khi đã có tên; chữ thông báo đúng NR; **không backfill**; tiêu đề popup tên gợi nhớ giữ baseline *Đổi tên gợi nhớ* | N1, N2, N5, N9 |

Nếu BA / Dev trả lời khác một giả định → rà lại toàn bộ case đã tính phủ thuộc các nhóm ở cột phải, vai test data và số liệu **trước** sign-off.

### 1.5 Thiết kế theo nhóm

**(a) N1 — Decision table "hiện icon" (NR-01, AC-01, AC-04; DTNH-NR:49, :60, :63).** Điều kiện: C1 loại hội thoại {cá nhân, nhóm} · C2 quyền (theo logic hiện tại) · C3 TK Zalo liên quan {CONNECTED, ngắt kết nối} · C4 con trỏ {trong vùng, ngoài vùng, trên icon}.

| # | C1 | C2 | C3 | C4 | Kỳ vọng | Nguồn | Case ở |
|---|---|---|---|---|---|---|---|
| H1 | cá nhân | có (quyền xem hội thoại **hoặc** danh bạ — C4 INTAKE) | CONNECTED | trong vùng | icon cạnh tên, tooltip *Đặt tên gợi nhớ* | AC-01[1], AC-04[1] | N1 |
| H2 | cá nhân | có | CONNECTED | trên icon | icon **giữ nguyên**, không nhấp nháy | AC-01[1] | N1 |
| H3 | cá nhân | có | CONNECTED | ngoài vùng | icon ẩn | AC-01[2] | N1 |
| H4 | cá nhân | có | ngắt kết nối | trong vùng | icon hiện; click → toast, **không** popup (GA-06) | GA-06 | N1 / N6 |
| H5 | cá nhân | **không** | — | trong vùng | **không** icon | AC-04[2] | N4 |
| H6 | nhóm | trưởng nhóm (3 spec đồng ý có quyền) | CONNECTED | trong vùng | icon, tooltip *Đổi tên nhóm* | AC-01[1], AC-04[1] | N1 |
| H7 | nhóm | thành viên thường | — | trong vùng | không icon (suy từ cả 3 spec) | AC-04[2] | N4 — `Chờ Q-09` |
| H8 | nhóm | phó nhóm | — | trong vùng | ❓ | AC-04, C9 | N4 — `Chờ Q-09` |
| H9 | nhóm | Admin / quyền "Quản lý nhóm" không phải trưởng nhóm | — | trong vùng | ❓ | AC-04, C9 | N4 — `Chờ Q-09` |
| H10 | nhóm | trưởng nhóm | ngắt kết nối | trong vùng | icon hiện; click → toast "Tài khoản Zalo đang ngắt kết nối…", không popup (GA-06) | GA-06, G011:116 | N1 / N6 |
| H11 | nhóm đã rời / bị xoá / giải tán (read-only); khách chưa kết bạn; Admin xem nhưng không được gán | — | — | trong vùng | **khớp hành vi sidebar hiện tại** (ghi thực tế, header phải = sidebar) | Q-19 | N1 / N4 |

- **EP vùng hover (GA-01):** avatar, tên, dòng số thành viên (nhóm), khoảng trống giữa tên và hàng icon, trên từng icon thao tác khác (Tìm kiếm, Đánh dấu chưa đọc, Gắn thẻ, Show/Hide panel phải, Assign) → icon sửa **hiện**; thanh ghim, popup cảnh báo Mất kết nối TK (G003 E02), vùng tin nhắn, sidebar → **không** hiện. (Avatar trong header: G003:447-449 chỉ liệt tên + số thành viên + hàng icon → hỏi Q-01 (a), case rê vào avatar đánh ❓.)
- **Boundary hành vi:** rê vào → ra → vào nhanh (không kẹt icon, không nhấp nháy); con trỏ đứng yên trên icon vài giây (icon giữ, tooltip ổn định); chuyển sang hội thoại khác khi con trỏ đang trong vùng (icon và popup theo hội thoại **mới**); tên rất dài bị cắt `…` (icon vẫn thấy, không đè hàng icon bên phải); cửa sổ hẹp / sidebar mở làm header chật.
- **Popup đúng đối tượng (AC-01[3]):** cá nhân mở popup tên gợi nhớ của **đúng khách** (prefill tên hiện có nếu đã đặt); nhóm mở popup đổi tên của **đúng nhóm** (prefill tên nhóm hiện tại). Mở hội thoại K1 rồi K2 / NHOM-T rồi NHOM-M liên tiếp → không lẫn đối tượng.
- **Tooltip (GA-09):** đúng chữ NR; không thêm / bớt dấu; tooltip hiện khi hover icon.

**(b) N2 — Tên gợi nhớ qua icon (AC-02, AC-03; INTAKE C1-C8).**
- **EP trạng thái khách:** K1 chưa có tên gợi nhớ ([1]) · K2 đã có ([2]) · K3 chưa kết bạn (G032:145) · K4 bạn của 2 TK (đổi tên có ghi lên **cả hai** TK; E03 nêu tên TK khi một TK rớt, G032:121).
- **Luồng:** mở popup từ icon → nhập tên hợp lệ → *Lưu* (= "Xác nhận" của NR, GA tạm Q-12) → tên cập nhật ở **đầu hội thoại, sidebar, danh sách hội thoại, nơi liên quan** (theo logic hiện tại, trong phạm vi TK Zalo + liên hệ); **assert hai nơi cùng dữ liệu**.
- **Gỡ (AC-03):** K2 có tên → xoá hết ô nhập → *Lưu* (nút Lưu không disabled khi trống — C3) → về tên Zalo ở header / sidebar / nơi liên quan; **không** thông báo trong đoạn chat. Vế **Enter** → `Chờ Q-12`.
- **Smoke chuẩn hoá (chỉ qua lối header):** khoảng trắng đầu / cuối + liên tiếp (trim + thu gọn); biên **39 / 40 / 41** ký tự (chặn tại input, bộ đếm `n/40`); ký tự đặc biệt / emoji. Chi tiết sâu thuộc G032 — plan chỉ xác nhận lối mới **cho cùng kết quả** (parity, mục 1.5-j).
- **Hủy:** ✕ / Esc / click nền mờ → đóng, không lưu, không thông báo; mở lại → prefill tên cũ.
- **Cô lập TK nguồn:** tên gợi nhớ chỉ trong phạm vi TK nguồn + khách đang thao tác (AC-02); hội thoại của TK nguồn khác với cùng khách không đổi (Dev xác nhận phạm vi — chỉ quan sát).
- **Ghi lên Zalo (GA-08):** kiểm tra phía app Zalo của X thấy tên gợi nhớ mới (Zalo thật).

**(c) N3 — Đổi tên nhóm qua icon (AC-05; INTAKE C10-C13).**
- NHOM-T (X trưởng nhóm) mở popup từ icon → prefill tên hiện tại → nhập tên hợp lệ → xác nhận → tên đổi ở **header, sidebar, danh sách hội thoại**, kết quả tìm kiếm hội thoại; phía app Zalo của X thấy tên mới (Zalo thật).
- **Boundary tên nhóm:** 1 · 99 · **100** · **101** (chặn / không cho nhập quá 100 — assert theo G008:132, ghi thực tế cách chặn) · trống (Lưu disabled, G008:130-132) · toàn khoảng trắng · khoảng trắng đầu / cuối (chuẩn hoá hay nguyên văn → ghi thực tế, liên quan Q-07 c).
- **Hủy / đóng:** không đổi tên, không thông báo, tên cũ giữ.
- **Cùng tên cũ / đổi liên tiếp:** lưu đúng tên đang có → `Chờ Q-15 (c)`.
- **Đúng nhóm:** mở popup ở NHOM-T, chuyển sang NHOM-M trước khi xác nhận → đổi **đúng** nhóm đã mở popup (hoặc popup đóng khi chuyển — ghi thực tế, Q-13).
- Case ở nhóm NHOM-P / Admin → thuộc N4 `Chờ Q-09`.

**(d) N4 — Ma trận quyền (security-test; AC-04, INTAKE C4, C9).** Vai Gopany: **A** (Admin / Owner), **B** (có quyền xem hội thoại, không là Admin), **C** (chỉ quyền xem danh bạ), **D** (không có cả hai), **E** (quyền "Quản lý nhóm" nếu Q-09 cần). Vai Zalo của X trong nhóm: trưởng nhóm · phó nhóm · thành viên thường. Bề mặt: S1 icon header · S2 icon / ✎ sidebar · S3 popup từ icon · S4 popup **đang mở** khi mất quyền · S5 đường vào ngoài UI (URL / link sâu, ép gọi) · S6 so khớp header ↔ sidebar cùng ca.
- **Cá nhân (không `Chờ`):** B / C → có icon (quyền xem hội thoại **hoặc** danh bạ); D → không icon (AC-04[2]); sidebar ✎ cùng kết quả; D cố mở bằng đường khác → toast "Bạn không có quyền…" + log (G032:120 E02, G011:115 E03) — phần log cần Dev.
- **Nhóm (`Chờ Q-09`, trừ ca trưởng nhóm):** trưởng nhóm → icon (viết đủ, tính phủ AC-04[1]); thành viên thường / phó nhóm / Admin / quyền Quản lý nhóm → bước đủ, Expected `Chờ Q-09`. Đối chiếu **sidebar** từng ca (Đ-08: sidebar ẩn hay toast).
- **Mất quyền khi popup mở (S4):** A gỡ quyền của B khi B đang mở popup từ icon → xác nhận không lưu được / popup đóng (ghi thực tế thời điểm đóng), không tạo thông báo; X bị hạ khỏi trưởng nhóm khi popup nhóm đang mở → `Chờ Q-09` vế kỳ vọng.
- **Ép đường vào (S5):** không có quyền mà gọi trực tiếp đổi tên (API / thao tác) → từ chối + log — cần Dev (Q-21 #5) → `Blocked (Chờ Q-21)`, **không** phải `Chờ`; UI âm tính S1–S3 chạy ngay.
- Không viết payload tấn công nguyên dạng; ép đường vào mô tả bằng lời.

**(e) N5 — Bảng nguồn thông báo (NR-02, AC-06, AC-08; DTNH-NR:50, :65, :67).**

| # | Nguồn thao tác | Kết quả | Thông báo trong đoạn chat | Toast | Nguồn | Case ở |
|---|---|---|---|---|---|---|
| T1 | Header (icon) | thành công | **đúng 1** thông báo | giữ nguyên | AC-06[1] | N5 |
| T2 | Sidebar | thành công | **đúng 1** thông báo | giữ nguyên | AC-06[1], NR-02 | N5 |
| T3 | Header / sidebar | thất bại | **không** | giữ nguyên xử lý lỗi hiện tại | AC-06[2] | N6 |
| T4 | Header / sidebar | hủy / đóng popup | **không** | không | suy từ NR-02 | N6 |
| T5 | Header | A → B (2 lần liên tiếp thành công) | **2** thông báo: A giữ nguyên, B mới | mỗi lần 1 toast | AC-08 | N5 |
| T6 | Sidebar rồi header xen kẽ A → B → C | 3 thông báo, mỗi cái đúng tên từng lần | — | — | AC-08 | N5 |
| T7 | Đổi tên thành công khi nhóm đang trống / chỉ có tin cũ | thông báo ở cuối đoạn chat theo thời điểm | — | — | NR-02 "tại thời điểm" | N5 |
| T8 | Đổi tên trên **app Zalo / người khác** | ❓ | `Chờ Q-03` (và Q-02: có sinh trùng không) | — | Q-03 | N5 — `Chờ` |
| T9 | Đổi **tên gợi nhớ** (đặt / đổi / gỡ) | **không** | — | theo logic hiện tại | DTNH-NR:41, AC-03 | N9 |

- **EP định dạng (assert phần NR nêu):** căn giữa đoạn chat; icon bút + chữ *Tên nhóm đã đổi thành "{Tên mới}"*; **chỉ** tên mới in đậm; tên khớp tên vừa đổi; **không** assert avatar / tên người đổi / mốc giờ / thu gọn (Q-14 — `Chờ`). Thông báo cũ **không đổi tên** khi nhóm đổi tiếp.
- **Đếm** là điểm then chốt (GA-02): sau mỗi lần thành công đếm số dòng thông báo mới trong đoạn chat (≥ 2 phiên, F5) — không 0, không 2.
- **Thứ tự thời gian:** đổi tên khi có tin đến cùng lúc (người khác nhắn) → thông báo xếp theo thời điểm thành công; không assert theo giây (flaky) — ca đua để XP.
- **Chưa đọc / push (GA-05):** thông báo không cộng badge chưa đọc, không đẩy thông báo; **preview** danh sách hội thoại so baseline (GA-04).
- **Không backfill:** nhóm đã đổi tên trước khi có build không có thông báo cho các lần đó (case ở N9).

**(f) N8 — State popup × sidebar + dữ liệu hai nơi (NR-01; DTNH-NR:35, :49).**

| Trạng thái đầu | Sự kiện | Kỳ vọng | Ghi chú |
|---|---|---|---|
| sidebar **đóng**, popup đóng | click icon header | popup mở; sidebar **vẫn đóng** | NR-01 |
| sidebar **mở**, popup đóng | click icon header | popup mở; sidebar **vẫn mở** | NR-01 |
| popup mở (sidebar đóng) | xác nhận thành công | popup đóng; sidebar vẫn đóng; tên mới ở header; mở sidebar → cùng tên | |
| popup mở (sidebar mở) | xác nhận thành công | sidebar vẫn mở và hiện tên mới **ngay** (không cần tải lại) | |
| popup mở | hủy (✕ / Esc / nền) | đóng, không đổi; sidebar không đổi trạng thái | GA-07 ghi thực tế |
| sidebar đang **sửa tại chỗ** (đổi tên nhóm) | click icon header | ghi thực tế: sidebar thoát chế độ sửa? popup mở? | Q-13 — exploratory |
| popup mở | chuyển hội thoại khác | ghi thực tế (popup đóng / ở lại?), không đổi nhầm đối tượng | Q-13 |
| popup mở ở phiên P1 | phiên P2 đổi tên nhóm / tên gợi nhớ | ghi thực tế popup P1 hiển thị gì; không ghi đè tên mới vô ý | Q-13 / Q-16 |

- **Dữ liệu hai nơi:** đổi từ header → sidebar / danh sách / tìm kiếm hiện cùng tên; đổi từ sidebar → header hiện cùng tên; so cho cả cá nhân và nhóm.
- **Nhiều phiên (≥ 2 nhân sự, GA-03):** P1 (nhân sự A đổi) · P2 (nhân sự B đang mở cùng nhóm: thấy tên mới + thông báo **không tải lại**, trong T_wait) · P3 (B mở nhóm **sau** khi đổi: vẫn thấy thông báo). Một phiên sidebar đóng, một phiên sidebar mở. TK nguồn thứ hai cùng nhóm → `Chờ Q-04`.

**(g) N6 — Thất bại (AC-06[2]; DTNH-NR:65).** EP nguyên nhân × lối vào {header, sidebar}:
- **Ngắt kết nối TK** (NHOM-Y): icon hiện, click → toast, không popup (GA-06); hoặc đã mở popup rồi TK rớt → xác nhận → toast lỗi, popup / form giữ, **không** thông báo.
- **Mất mạng** (DevTools Offline) trước khi xác nhận: lỗi theo logic hiện tại, không thông báo; có mạng lại → không tự sinh thông báo (không đổi tên thật thì không có).
- **Không quyền** (mất quyền giữa chừng, N4 S4): không thông báo.
- **Zalo từ chối / không phản hồi** có kiểm soát: cần Dev (Q-21 #2) → `Blocked (Chờ Q-21)`; tên nhóm **không đổi**, không thông báo, form giữ.
- **Đổi tên thành công nhưng lưu thông báo lỗi** (Q-15 d): ghi thực tế, `Chờ Q-15`.
- Sau mỗi ca thất bại: F5 / mở phiên khác → **không** có dòng thông báo nào xuất hiện muộn.

**(h) N7 — Thông báo không tương tác + hiển thị tên (AC-07; DTNH-NR:66).**
- **Không tương tác:** click icon bút, click chữ thường, click tên in đậm, double-click, chuột phải, hover (không tooltip lạ) → không mở popup, không vào chế độ sửa, không thay đổi nội dung (AC-07). Icon bút chỉ minh hoạ.
- **Tên hiển thị:** 100 ký tự (ngắt dòng / cắt / tràn → `Chờ Q-07 (a)`); có dấu ngoặc kép (chữ đúng nguyên văn, không vỡ cặp ngoặc quanh tên); ký tự HTML (mô tả bằng lời khi viết case: hiển thị nguyên chữ, không thực thi, không vỡ in đậm); emoji / ký tự Unicode dài; khoảng trắng đầu / cuối (tên đã chuẩn hoá hay nguyên văn → `Chờ Q-07 (c)`). Expected chắc: "hiển thị đúng nguyên văn tên đã lưu, không thực thi nội dung, không vỡ layout".
- Thông báo trong nhóm tin hệ thống thu gọn / ghim / trích dẫn → `Chờ Q-14 (c, d)`.

**(i) N9 — Âm tính ngoài phạm vi (nhóm B).** (i) đặt, đổi, gỡ tên gợi nhớ (từ header / sidebar) → không dòng thông báo mới trong đoạn chat; (ii) hủy popup → không thông báo; (iii) Danh bạ không có entry đặt tên gợi nhớ mới; (iv) Hồ sơ khách hàng không có thao tác mới / không thêm sửa Họ và tên; (v) nhóm đã đổi tên trước build → không backfill (baseline từ nhóm cũ); (vi) icon đổi tên **không** xuất hiện ở danh sách hội thoại / danh bạ / tin nhắn; (vii) hội thoại cá nhân **không** có thông báo kiểu NR-02 dù đổi tên gợi nhớ.

**(j) X — parity header ↔ sidebar (smoke "logic hiện tại" qua lối vào mới).** Bảng một case / dòng, lối header so sidebar **cùng dữ liệu cùng kết quả**:

| Hạng mục (logic giữ nguyên) | Tên gợi nhớ | Tên nhóm |
|---|---|---|
| Giới hạn ký tự (biên trên) | 40 (`n/40`) | 100 |
| Trống | cho Lưu (gỡ) | Lưu disabled |
| Khoảng trắng đầu / cuối / liên tiếp | trim + thu gọn | ghi thực tế |
| Hủy ✕ / Esc / nền | đóng không lưu | ghi thực tế (GA-07) |
| TK ngắt kết nối | toast + không popup | toast + không popup |
| Không quyền | không icon | không icon (Q-09) |
| Lỗi hệ thống / Zalo | toast + giữ form | toast + giữ form |

Mỗi dòng ≥ 1 case (cặp header / sidebar, ~8 case); kết quả khác nhau giữa hai lối là defect hoặc Q cho BA (RK-04).

### 1.6 Ma trận hồi quy (nhóm X) — INTAKE §7

| Mã | Nội dung | Spec đối chiếu | Ưu tiên | Ghi chú |
|---|---|---|---|---|
| **X-R1** | Đổi tên gợi nhớ **ở sidebar** (G032 UC-01, E01-E07, BR07 trim) không đổi khi thêm icon header | G032 (1) | Blocking | GA-08; baseline |
| **X-R2** | Đổi tên nhóm **ở sidebar** (G008 UC-04: Lưu disabled khi trống, 1-100 ký tự, toast) không đổi | G008:129-135; G011 | Blocking | GA-07 |
| **X-R3** | Header hội thoại: tên, số thành viên (nhóm), hàng icon, thanh ghim, popup cảnh báo Mất kết nối TK (G003 E02) **không bị đè / lệch** bởi icon mới; tên dài vẫn cắt `…`, icon vẫn thấy | G003:445-450, :477 | Blocking | RK-03 |
| **X-R4** | **Tin hệ thống khác** (thêm / rời nhóm, đổi ảnh nhóm…) hiển thị như cũ — không bị đổi sang định dạng NR-02 | G036; G008:192, :429-430 | Blocking | Đ-02, Q-14 |
| **X-R5** | Danh sách hội thoại cập nhật tên nhóm / tên gợi nhớ như cũ; preview tin cuối theo baseline | AC-05; G032:138; NRDS:72, :115 | Cao | GA-04, Q-05 |
| **X-R6** | Chưa đọc không đổi khi có thông báo | G029:91, :142 | Cao | GA-05 |
| **X-R7** | **Avatar người xem DXTG**: thông báo mới làm ẩn avatar / trạng thái dưới tin gửi đi cuối (NR11:94, :115, :171) | NR-DA-XEM-TIN-GUI | Cao | liên quan Q-08 cũ của DXTG; orchestrator rà baseline R9 của DXTG |
| **X-R8** | **Toast hiện tại** giữ nguyên chữ và thời điểm (cả tên gợi nhớ và tên nhóm) | DTNH-NR:37, :65 | Blocking | R8 |
| **X-R9** | Tên gợi nhớ ở các nơi cũ (danh sách hội thoại, header, panel, danh bạ, tìm kiếm, thành viên nhóm) không đổi sau thay đổi từ lối mới | G032 BR01/BR04 | Cao | |
| **X-P** | **Parity** header ↔ sidebar (bảng 1.5-j) | mục 1.5-j | Blocking | ~8 case |

Chạy lại **X-R1, X-R2, X-R3, X-R4, X-R8** sau **mọi** lần Dev sửa. Ứng viên `wiki/qa/regression-suite/` khi ổn định. Case cũ bị ảnh hưởng (chỉ ghi, **không sửa** ở đây): `G032.md` (TC-G032-19, 29-31, 85-88, 122-125, 147, 159), `NR-DA-XEM-TIN-GUI.md` (DXTG_65, :182, :282 R9), `TP-NR-DA-XEM-TIN-GUI.md` (:131, :264 nhóm G4), `wiki/qa/features/G036/04-testcases.md` (G036_88, 89, 115 giả định tin hệ thống có avatar + tên — lệch NR-02), INTAKE §4A-C.

## 2. Test types áp dụng

Intake: `lane = high-risk`; flags `security-test`, `regression-scope`, `cross-service-e2e`, `flaky-risk`; **hard gate: 0**. `testDepth` = Happy + Edge + Error đủ NR-01, NR-02 + AC-01…AC-08 + exploratory + a11y + automation regression (**chỉ lập danh sách ứng viên**, hạ tầng chưa có — Q-20).

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | Mỗi AC ≥ 1 case; nhóm N1–N7. AC-01…AC-08 phải có ≥ 1 case **không Chờ** (exit, mục 4.2) |
| System / E2E | ✅ | Flag `cross-service-e2e` (không phải hard gate nhưng **bắt buộc in-scope** theo flag): (1) chuỗi thật Gopany → Zalo → hệ thống: đổi tên nhóm / tên gợi nhớ thành công, phía app Zalo thấy tên mới; (2) **≥ 2 phiên / nhân sự** cùng nhóm; (3) có / không có thông báo theo kết quả thật (AC-06); (4) system: decision table "hiện icon" (H1–H11), bảng nguồn thông báo (T1–T9), state popup × sidebar |
| Security (black-box) | ✅ | Flag `security-test`: N4 — ma trận vai × loại hội thoại × kết nối, không quyền không có đường vào, mất quyền khi popup mở; ép đường vào tầng dữ liệu cần Dev (Q-21 #5) |
| Regression | ✅ | Flag `regression-scope`: X-R1…X-R9 + parity X-P (mục 1.6) |
| Exploratory | ✅ | `testDepth` sâu + `flaky-risk`. Charter: **XP-01** rê chuột nhanh quanh icon / tooltip; **XP-02** đổi tên liên tiếp nhanh, A → B → A, hai nhân sự cùng đổi (Q-16); **XP-03** phiên khác đổi tên khi popup đang mở / mất quyền khi popup mở; **XP-04** mở popup rồi đóng / mở sidebar, đổi kích thước cửa sổ, zoom 200%; **XP-05** tên rất dài / nhiều dạng ký tự / emoji (mô tả bằng lời); **XP-06** mất mạng giữa lúc xác nhận, Zalo xác nhận chậm; **XP-07** nhiều tab cùng nhân sự; **XP-08** đổi tên nhóm trên **app Zalo / người khác** — quan sát có thông báo / sinh trùng không (Q-02, Q-03); **XP-09** header chật (thanh ghim + popup cảnh báo Mất kết nối TK (G003:266 E02) + tên dài + sidebar mở); **XP-10** bộ gõ tiếng Việt (Telex / VNI) trong popup + Enter (Q-12); **XP-11** chuyển hội thoại liên tục khi popup mở (Q-13); **XP-12** hội thoại đặc biệt (nhóm đã rời / giải tán, khách chưa kết bạn, Admin xem không được gán) — Q-19 |
| Accessibility (a11y) | ✅ | Checklist **XA-01…XA-08** (axe qua Playwright + kiểm tay bàn phím / trình đọc màn hình): XA-01 tới được icon bằng Tab hay chỉ hover (Q-17 a); XA-02 nhãn đọc của icon (= tooltip?); XA-03 tooltip tiếp cận được; XA-04 focus vào popup khi mở, giữ trong popup, trả focus về icon / header khi đóng; XA-05 Esc đóng popup (ghi thực tế); XA-06 thông báo đổi tên có được trình đọc nhận (vùng thông báo, Q-17 c); XA-07 độ tương phản icon bút và chữ in đậm; XA-08 axe popup đổi tên nhóm / tên gợi nhớ. NR không yêu cầu a11y → mức nghiệm thu theo **Q-17 (d)** (tạm WCAG 2.1 AA); không Fail nếu NR không yêu cầu bàn phím — ghi nhận lỗi tiềm năng |
| Perf-smoke | ☐ | Không áp dụng (INTAKE §3.1: không batch / đọc nặng) |
| API (REST-assured / Karate) | ☐ (có điều kiện) | Chỉ khi Dev công bố contract / endpoint kiểm quyền (Q-21 #5) → ép đường vào không quyền. Không bịa endpoint |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env (config inline):** local / staging / uat. **Chạy chính = staging** — bắt buộc nối **hub-chat-zalo với Zalo thật** (flag cross-service) và có baseline build trước NR (Q-21 #1); **uat** smoke N1 / N3 / N5 / N8 + X-R1…R4, X-R8 trước go-live; **local** chỉ UI / a11y nếu Dev cấp hội thoại giả (không tính là bằng chứng cross-service).
- **Web desktop:** Chrome bản mới nhất (**chính**, toàn bộ); thêm **1 trình duyệt khác** (Edge hoặc Firefox bản mới nhất — **phụ**: smoke N1, N3, N5, N7 + a11y). Độ phân giải 1366×768 và 1920×1080; cửa sổ hẹp (header chật) + zoom 200% cho X-R3 / XP-04 / XP-09. **Mobile / màn hẹp di động: ngoài phạm vi** (DTNH-NR:31).
- **Chưa có thông tin:** URL env, build, Dev assignee, Priority (DTNH-NR:5-10; ID "—"). Chặn **thực thi**, không chặn viết case. Mỗi run ghi build / commit + "NR Approved 15/10/2026".

### 3.2 Chiến lược dữ liệu test

> Tên tạm do QA đặt (dùng trong case); tài khoản thật điền khi được cấp (Q-22). **Không** dùng khách / TK / nhóm production hay nhóm có người thật ngoài team. **Dùng nhóm / hội thoại riêng cho DTNH — không dùng lại nhóm G4 của DXTG** (INTAKE §4A-C). Tên test gắn tiền tố `[QA-DTNH]` (tính vào giới hạn ký tự khi test biên 100 / 101). Bài học HARNESS_BACKLOG (bất biến dữ liệu dùng chung): **test case khai báo dữ liệu một chỗ** (mục *Quy ước dữ liệu* cuối file case); writer không định nghĩa lại.

**Workspace + nhân sự (Gopany) — một workspace W1 là đủ** (cô lập workspace là logic giữ nguyên, kiểm trong hồi quy, INTAKE §3):

| ID | Vai | Dùng để |
|---|---|---|
| A | Admin / Owner | Đổi vai / gỡ quyền người khác khi popup mở (N4 S4), đối chứng quyền |
| B | Có quyền xem hội thoại, **không** là Admin, không là trưởng nhóm | Ma trận quyền cá nhân + nhóm; phiên thứ hai (N8) |
| C | Chỉ quyền xem **danh bạ** | AC-04 cá nhân (có quyền qua danh bạ — C4) |
| D | **Không** có cả quyền xem hội thoại và danh bạ | AC-04[2] cá nhân; cách mở hội thoại do writer / Dev xác nhận (link sâu, hoặc gỡ quyền khi đang mở nếu không mở được) |
| E | Quyền "Quản lý nhóm" (nếu Q-09 cần) | Ma trận nhóm `Chờ Q-09` |

**Tài khoản nguồn (TK Zalo thật):** **X** (W1, CONNECTED) là TK chính; **Y** (W1) để **ngắt kết nối có kiểm soát** (N1 H4/H10, N6); phía nhóm: X là **trưởng nhóm** / **thành viên thường** / (nếu BA xác nhận có phó nhóm, Q-09) **phó nhóm**. X dùng được **app Zalo trên điện thoại** (xem tên gợi nhớ / tên nhóm mới sau khi đổi, đổi tên nhóm trên app cho XP-08 / Q-03).

**Hội thoại cá nhân (tên dữ liệu K…):** **K1** chưa có tên gợi nhớ · **K2** đã có tên gợi nhớ · **K3** chưa kết bạn (G032:145) · **K4** bạn của **2 TK** (X và Y — kiểm E03 nêu tên TK, G032:121) · hội thoại của Y (ngắt kết nối).

**Nhóm (tên dữ liệu NHOM-…; mỗi nhóm có ≥ 2 thành viên Zalo thật ngoài X):**

| Nhóm | Đặc điểm | Dùng cho |
|---|---|---|
| **NHOM-T** | X **trưởng nhóm** (nhóm dùng lại được cho đổi tên không đếm) | N1, N3, N5, N7, N8, N4 (ca có quyền) |
| **NHOM-T2…Tn** | X trưởng nhóm, **mỗi case đếm thông báo dùng một nhóm riêng** hoặc ghi mốc đếm đầu | AC-08 (đếm), T5 / T6 — thông báo không xoá được |
| **NHOM-M** | X **thành viên thường** | N4 `Chờ Q-09` (H7), chuyển hội thoại |
| **NHOM-P** | X **phó nhóm** (chỉ dựng nếu Q-09 cho thấy có phó nhóm) | N4 `Chờ Q-09` (H8) |
| **NHOM-Y** | Nhóm của **TK Y** (ngắt kết nối được) — Y trưởng nhóm | N6 ngắt kết nối, H10 |
| **NHOM-OUT** | Nhóm X đã rời / bị xoá / giải tán (read-only, G003:321) | N1 / N4 (Q-19, H11) — chạy cuối đợt |
| **NHOM-2TK** | Nhóm có **2 TK nguồn** (X và TK thứ hai cùng hoặc khác workspace) | N5 / N8 `Chờ Q-04` |

**Tên test (khai báo một chỗ trong case):** TEN-NG (ngắn), TEN-100 (đúng 100 ký tự kể cả `[QA-DTNH]`), TEN-101 (101, chặn), TEN-KHOANG (khoảng trắng đầu / cuối / liên tiếp), TEN-NGOAC (có dấu ngoặc kép), TEN-HTML (có ký tự giống thẻ HTML — **mô tả bằng lời**, không viết payload nguyên dạng), TEN-EMOJI, TEN-AB-C (ba lần đổi A → B → C), TEN-GN-40 / GN-39 / GN-41 (tên gợi nhớ biên 40), TEN-TRUNG (đúng tên đang có, Q-15 c).

**Phiên:** ≥ 2 phiên đồng thời cùng nhóm (nhân sự khác nhau, trình duyệt / profile khác); một phiên **sidebar đóng**, một phiên **sidebar mở**; T_wait cấu hình để chờ thông báo realtime (đề xuất 30 s, Q-23), poll không assert theo giây.

**Thứ tự đợt chạy:** (1) **chụp baseline trước NR** (hành vi sidebar, đổi tên nhóm có sinh thông báo nào không — GA-02, header, preview danh sách); (2) case đọc / hover; (3) đổi tên (mỗi lần đổi nhóm **thật gửi lên Zalo và không hoàn tác được thông báo** → mỗi case tạo bản ghi mới, giãn nhịp); (4) thao tác phá dữ liệu / trạng thái (ngắt kết nối Y, rời nhóm, gỡ quyền, đổi vai) đặt **cuối** hoặc trên nhóm riêng.

**Evidence:** screenshot header (hover có / không icon) + tooltip, popup, thông báo trong đoạn chat, toast, sidebar; ≥ 2 phiên; ghi build, nhân sự, vai Zalo, TK nguồn, mốc giờ đổi tên, mốc giờ quan sát thông báo, số thông báo trước / sau.

### 3.3 Tách tenant / TK nguồn (không phải hard gate, vẫn ghi)

- Flag `multi-tenant-isolation` **không bật** (INTAKE §3). Vẫn: dùng **W1 riêng cho test**, không dùng hội thoại / nhóm của workspace khác; không trộn dữ liệu với nhóm dùng chung G4 / G1 của DXTG; kiểm cô lập TK nguồn (tên gợi nhớ chỉ trong phạm vi TK + khách đang thao tác, AC-02) qua K4 và NHOM-2TK (`Chờ Q-04`) như **hồi quy**, không phải case security.
- Nếu BA trả lời Q-04 theo hướng thông báo phải cô lập theo TK nguồn / workspace → xem lại flag (có thể bật `multi-tenant-isolation` → nâng thành hard gate).

### 3.4 Automation

- Định hướng theo config inline: **Playwright** (`e2eWeb`; nhiều browser context song song cho ≥ 2 phiên / nhiều vai, axe-core cho a11y) và **REST-assured** (`apiBe`) / **Karate** (`apiAlt`) cho API **chỉ khi** Dev công bố contract (Q-21 #5). **Hạ tầng automation chưa có** (Q-20) → vòng này **chỉ lập danh sách ứng viên, "chưa chạy"**; Hồng / QA lead chốt có chấp nhận danh sách thay cho chạy thật.
- **Ứng viên automation (Phase 4):**
  - **Playwright E2E (ưu tiên cao, ổn định):** N4 ma trận quyền cá nhân (mỗi vai một context: icon có / không có); N5 định dạng thông báo (căn giữa, icon bút, chữ cố định, tên đậm — assert qua DOM + screenshot visual) và **đếm** thông báo sau 1 / 2 / 3 lần đổi (T1, T2, T5, T6); N7 click không tương tác; N8 state popup × sidebar (sidebar đóng / mở giữ nguyên) và ≥ 2 context (P1 đổi, P2 thấy); X-P parity; X-R3, X-R4, X-R8.
  - **Playwright, cẩn thận flaky:** N1 hover / ẩn / tooltip (dùng `hover` + chờ có điều kiện; không `waitForTimeout`; tooltip assert theo text, lặp ≥ 3 lần).
  - **Playwright + axe:** XA-08 (popup), XA-04 / XA-05 (focus, Esc).
  - **API:** ép đường vào không quyền (N4 S5) — chỉ khi có contract Q-21 #5.
- **Manual:** mọi case cần **Zalo thật** (đổi tên thật, kiểm phía app Zalo của X), Zalo từ chối có kiểm soát, ngắt kết nối TK, đổi tên từ app Zalo (XP-08), trình đọc màn hình (XA-06), mọi XP.
- **Flaky:** không retry mù; chờ có điều kiện (poll tới T_wait); case hai phiên chạy lặp ≥ 3 lần trước khi đưa vào suite; hover và đếm thông báo không assert theo giây.
- `reportEvidence: true`: mọi run lưu screenshot / trace (video cho case hover + realtime).

### 3.5 Phụ thuộc Dev / BA phải có trước khi **chạy**

| # | Phụ thuộc | Ai | Để chạy được | Ảnh hưởng nếu thiếu |
|---|---|---|---|---|
| 1 | **Baseline build trước NR** (hoặc bộ ảnh chụp: sidebar hiện có ✎ chưa, đổi tên nhóm sinh thông báo nào không, header, preview) — Q-18 | Dev (Q-21 #1) | GA-02 (một lần đổi, đúng một thông báo), X-R1…R9, Đ-07 (sidebar có ✎?) | So theo spec thay vì bản cũ — yếu hơn; không phân định được "thông báo trùng" do NR hay có sẵn |
| 2 | **Cách làm Zalo từ chối / không phản hồi đổi tên có kiểm soát** (mock hub, cờ thử nghiệm, TK bị hạn chế…) | Dev (Q-21 #2) | AC-06[2] nhánh Zalo từ chối (N6) | Chỉ kiểm được các nguyên nhân thất bại khác (ngắt kết nối, mất mạng, không quyền) — AC-06[2] **phủ một phần**, user ghi nhận |
| 3 | **Cách tạo / khôi phục ngắt kết nối TK** (Y) có kiểm soát | Dev (Q-21 #3) | N1 H4 / H10, N6 ngắt kết nối, X | Nếu UI có sẵn nhánh Ngắt kết nối thì dùng; không thì `Blocked` |
| 4 | **Nơi xem bản ghi thông báo theo nhóm** (log tạo thông báo) | Dev (Q-21 #4) | Đối chiếu số thông báo khi UI nghi trùng / thiếu (RK-01), phân định Zalo vs Gopany | Defect "trùng thông báo" khó phân định nguồn |
| 5 | **Endpoint / mô tả kiểm quyền ở tầng dữ liệu** (ép đổi tên không quyền → từ chối + log) | Dev (Q-21 #5) | N4 S5, API automation | S5 `Blocked (Chờ Q-21)`; hard gate không có, nhưng flag `security-test` mới phủ UI — user chấp nhận trước sign-off |
| 6 | **Tạo lỗi 500 / lỗi hệ thống có kiểm soát khi Lưu tên gợi nhớ / đổi tên nhóm** (toast E06, G032:124) | Dev (Q-21 #6 / f) | [DTNH_50] (AC-02[1], lỗi 500 khi Lưu tên gợi nhớ), nhánh lỗi lưu của N6 | `Blocked (Chờ Q-21)`; AC-02 vẫn có Negative khác (mất mạng, E05) |
| 7 | **Build + env staging nối Zalo thật**, Dev assignee | Dev / BA | Mọi thực thi | — |
| 8 | **TK Zalo thật + nhóm test + vai (trưởng nhóm / thành viên / phó nhóm nếu có)** | PO / Dev / QA lead (Q-22) | Mọi case cross-service | Không có chuỗi thật → chỉ UI |
| 9 | Trả lời **Q-09** (quyền đổi tên nhóm) | BA | N4 nhánh nhóm ngoài trưởng nhóm | `Chờ`, không tính phủ |
| 10 | Dev xác nhận "popup Đổi tên nhóm" dựng mới hay có sẵn (Q-10 / GA-07), sidebar sửa tại chỗ hay cùng popup | Dev / BA | N3, N8 | Ghi thực tế, kỳ vọng nút / Esc / Enter chờ |

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa` (be.done + fe.done); NR không có API contract. Entry thực tế:

1. **Build + env:** Dev báo xong NR trên **staging nối hub-chat-zalo + Zalo thật**; ghi build / commit + "NR Approved 15/10/2026" vào mọi run. NR đổi (AC đánh số lại) → rà plan + case trước khi chạy.
2. **Baseline trước NR** có (Q-21 #1) hoặc QA chụp **trước khi NR lên env** (Dev báo trước thời điểm deploy).
3. **Dữ liệu mục 3.2 dựng được:** W1; nhân sự A…E; TK X / Y CONNECTED; hội thoại K1…K4; NHOM-T (+ T2…Tn), NHOM-M, NHOM-Y, (NHOM-P nếu có), NHOM-OUT; ≥ 2 phiên / nhân sự.
4. **Theo nhóm:**
   - N1, N2, N3, N5 (thành công), N7, N8, N9, X, XP: build + dữ liệu → chạy ngay (với GA-01…GA-09).
   - **N6** (trừ Zalo từ chối + ngắt kết nối có kiểm soát): chạy ngay; phần cần Dev (#2, #3) sau khi có công cụ — trước đó `Blocked (Chờ Q-21)`.
   - **N4:** cá nhân + trưởng nhóm chạy ngay; **phần ngoài trưởng nhóm sau Q-09**; ép đường vào (S5) sau Q-21 #5.
   - Case `Chờ Q-nn` chạy khi có trả lời; **không chờ** để chạy case đã rõ.
5. Dev / BA đã nhận Q-01…Q-23 + Đ-01…Đ-10. Q chặn thực thi: **Q-21** (công cụ / baseline), **Q-22** (TK + nhóm thật).
6. **GA-02:** đã chạy 1 lần đổi tên nhóm trên baseline trước NR để biết hiện trạng (trước case đếm thông báo).

### 4.2 Exit (sign-off)

- **Phủ NR / AC:** **NR 2/2** và **AC 8/8** có ≥ 1 case **KHÔNG `Chờ`**, đã thực thi, có evidence. Case `Chờ Q-nn` không tính phủ. Sign-off cần mọi `Chờ` đã đóng và thực thi, hoặc user ghi nhận loại / hoãn rõ ràng (vd "oos" khi câu hỏi phụ thuộc open question chưa chốt). **AC-04[2]** nhánh **cá nhân** (D không quyền) **phủ một phần, có điều kiện** (review MF-2): D phải tới được header (nếu không có cả quyền xem hội thoại lẫn danh bạ thì có thể không mở được hội thoại — Q-26) hoặc case `Blocked (Chờ Q-21 #5)`; cần Dev cách dựng trạng thái (Q-26 b), Q-26 đã nâng MỘT PHẦN (intake 17/11); nhánh **nhóm** `Chờ Q-09` — phải đóng Q-09 hoặc user chốt oos / hoãn trước sign-off. **AC-06[2]** phủ bằng ngắt kết nối / mất mạng / không quyền; nhánh **Zalo từ chối** cần Q-21 #2 — chưa có → `Blocked`, ghi "AC-06[2] chưa kiểm nguyên nhân Zalo từ chối", user chấp nhận.
- **Flag `cross-service-e2e`:** các AC lõi **AC-02, AC-03, AC-05, AC-06[1], AC-08** có ≥ 1 case pass bằng **Zalo thật** (phía app Zalo của X thấy tên mới; thông báo sinh sau thành công thật), không chỉ trên môi trường giả; có case trên ≥ 2 phiên / nhân sự.
- **Flag `security-test`:** mọi case N4 **không `Chờ`** pass; **không có** lối vào UI (header, sidebar, popup) cho user không quyền ở các ca đã chốt; mất quyền khi popup mở không lưu được thay đổi. S5 (ép đường vào tầng dữ liệu) chưa có công cụ → `Blocked`, ghi rõ "chưa kiểm tầng dữ liệu", user chấp nhận.
- **Flag `regression-scope`:** X-R1…R9 + X-P pass (so baseline). **Không có** thông báo trùng cho một lần đổi (GA-02) — nếu có → defect hoặc Q cho BA, không sign-off khi chưa xử lý.
- **Flag `flaky-risk`:** case hover / hai phiên đã chạy lặp ≥ 3 lần; không assert theo giây; ca đua thời gian ở XP (không tính phủ AC).
- **Review (qa-reviewer) đạt ngưỡng `wiki/SCORING.md`:** total ≥ 85/100, không must-fix / block (critical / high), ⑤ Contradiction = 5, không finding thiếu evidence; nếu không → `loop-back`.
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: N1, N3, N4 (có quyền / không quyền), N5, N6, X-R1…R4, X-R8, X-P.
- **Điều kiện giả định:** mọi số phủ **có điều kiện GA-01, GA-02** (toàn cục) + GA-03…GA-09 theo bảng mục 1.4. BA / Dev trả lời khác → rà lại case, dữ liệu **trước** sign-off.
- **Q chặn:** Q-09 đã đóng hoặc user chốt oos / hoãn; Q-21 có công cụ / baseline hoặc user ghi nhận phần không chạy được; Q-22 đã cấp đủ TK / nhóm.
- **Automation (flag high-risk):** danh sách ứng viên đã lập (mục 3.4). **Không là điều kiện exit** chạy thật cho tới khi Q-20 chốt; ghi "automation regression chưa chạy — chưa có hạ tầng".
- **a11y:** XA-01…XA-08 đã chạy, ghi finding; axe **critical = 0** trên popup là đề xuất điều kiện exit (chốt theo Q-17 d).
- **Evidence đầy đủ** cho mọi case pass (screenshot / trace / video hover + realtime; build, nhân sự, vai Zalo, TK nguồn, mốc giờ).

## 5. Rủi ro / lane

- **Lane:** `high-risk` (INTAKE §3; Hồng giữ high-risk ngày 16/11/2026 → tiếp Phase 2–3 shift-left). High-risk ở đây đến từ **đếm 4 flag**, không từ hard gate.
- **Flags:** `security-test`, `regression-scope`, `cross-service-e2e`, `flaky-risk`. Không hard gate.
- **Hard gates chạm:** **không có** (`security-test` là **flag** — quyền giữ nguyên nhưng icon là lối vào mới; `cross-service-e2e` là **flag** — NR không đổi contract giữa service). `data-integrity` và `multi-tenant-isolation` không bật (INTAKE §3).

### 5.1 Ảnh hưởng tới test focus

- **`security-test` →** N4: âm tính trên mọi bề mặt (header, sidebar, popup, mất quyền giữa chừng); quyền nhóm đang ba bản lệch (Đ-03) → ma trận vai đủ, kỳ vọng ngoài trưởng nhóm `Chờ Q-09`; không viết payload tấn công nguyên dạng.
- **`cross-service-e2e` →** mọi AC lõi (4.2) có bằng chứng Zalo thật; ghi mốc giờ đổi tên và mốc giờ thấy thông báo; tách "Zalo chậm / từ chối" (Blocked / Dev) khỏi "Gopany không hiển thị" (defect) bằng log Dev (#4).
- **`regression-scope` →** nhóm X, chạy lại X-R1…R4, X-R8 sau mỗi lần sửa; baseline trước NR.
- **`flaky-risk` →** hover / tooltip theo con trỏ, realtime nhiều phiên, đổi liên tiếp: chờ có điều kiện, lặp ≥ 3 lần, ca đua để XP.

### 5.2 Q / giả định ảnh hưởng nhóm nào (Q-01…Q-20 xem INTAKE §8, không chép lại)

| Q / GA | Mức | Nhóm ảnh hưởng | Cách xử lý trong plan |
|---|---|---|---|
| **Q-01 → GA-01** | CHẶN toàn cục | N1, N4, N8 | Giả định minh bạch; số phủ có điều kiện GA-01 |
| **Q-02 → GA-02** | CHẶN toàn cục | N5, N6, X | Giả định "đúng một thông báo mỗi lần"; chạy baseline trước NR; thực tế khác → ghi nhận, không đổi hàng loạt |
| **Q-09** | **CHẶN nhóm** | N4 (nhóm ngoài trưởng nhóm), N1 (H7-H9, H11) | Viết đủ bước + dữ liệu, `Chờ Q-09` (≈ 9), không tính phủ; AC-04[2] nhánh cá nhân phủ có điều kiện Q-26 / Blocked Q-21 #5 |
| Q-03 | MỘT PHẦN | N5, XP-08 | Chỉ hai nguồn Gopany; ca đổi từ app Zalo / người khác `Chờ` |
| Q-04 → GA-03 | MỘT PHẦN | N5, N8 | Realtime mọi phiên có quyền; TK nguồn khác `Chờ` |
| Q-05 → GA-04 | KHÔNG CHẶN | N3, N5, X | So baseline, không assert nguyên văn preview |
| Q-06 → GA-05 | KHÔNG CHẶN | N5, X-R6 | Giả định không chưa đọc / push |
| Q-07 | MỘT PHẦN | N7 | Nguyên văn + không thực thi chắc; ngắt dòng / cắt, trim `Chờ` |
| Q-08 → GA-06 | MỘT PHẦN | N1, N4, N6 | Icon hiện + toast, không popup |
| Q-10 → GA-07 | MỘT PHẦN | N3, N8 | Popup = màn sidebar; nút / Esc / Enter ghi thực tế |
| Q-11 → GA-09 | KHÔNG CHẶN | N1, N2 | Tooltip đúng chữ NR |
| Q-12 | MỘT PHẦN | N2, N3, XP-10 | Lưu = Xác nhận; vế Enter `Chờ` |
| Q-13 | KHÔNG CHẶN | N8, XP | Ghi hành vi thực tế |
| Q-14 | MỘT PHẦN | N5, N7 | Assert phần NR nêu; avatar / tên người / mốc giờ / thu gọn `Chờ` |
| Q-15 | KHÔNG CHẶN | N3, N5, N6 | (a)(b) theo NR / G008; (c)(d) `Chờ` / ghi thực tế |
| Q-16 | KHÔNG CHẶN | XP-02 | Kỳ vọng tối thiểu: mỗi thành công một thông báo, cái cũ không đổi tên |
| Q-17 | KHÔNG CHẶN | XP (XA) | Mức AA tạm, không Fail nếu NR không yêu cầu bàn phím |
| Q-18 → GA-08 | MỘT PHẦN | N2, X, entry | Baseline + Dev xác nhận build |
| Q-19 | KHÔNG CHẶN | N1, N4, XP-12 | Khớp sidebar, ghi thực tế |
| Q-20 | KHÔNG CHẶN | mục 3.4, exit | Chỉ danh sách ứng viên, "chưa chạy" |
| **Q-21** *(mới)* | **CHẶN thực thi** | N4 (S5), N6, entry, GA-02 | Mục 5.3 |
| **Q-22** *(mới)* | **CHẶN thực thi** | Mọi case Zalo thật | Mục 5.3 |
| **Q-23** *(mới)* | KHÔNG CHẶN | N5, N8 | Mục 5.3 |

Q gửi BA / Dev song song; trả lời sau → qa-test-case-writer cập nhật case `Chờ` → đóng + tính phủ.

### 5.3 Câu hỏi MỚI phát sinh ở plan (đánh tiếp từ Q-21)

#### Q-21 — Dev cấp gì để chạy được các ca cần can thiệp: baseline build trước NR, Zalo từ chối đổi tên có kiểm soát, tạo / khôi phục ngắt kết nối TK, xem bản ghi thông báo, kiểm quyền ở tầng dữ liệu?   [CHẶN thực thi — Dev]
- **Vì sao:** Q-21 gồm **6 mục cần Dev (#1…#6, khớp INTAKE §6)**; chưa có cam kết nào. Thiếu #2 → AC-06[2] nhánh Zalo từ chối không kiểm được; thiếu #1 → không phân định "thông báo trùng" (GA-02) và hồi quy so baseline; thiếu #5 → N4 S5 chỉ phủ UI.
- **Hỏi:** (a) Có giữ / dựng lại build + env **trước NR** (hoặc để QA chụp trước khi deploy) không? (b) Cách làm Zalo từ chối / không phản hồi đổi tên có kiểm soát (cờ, mock hub, TK bị hạn chế)? (c) Cách ngắt / nối lại kết nối TK Y có kiểm soát? (d) Nơi xem bản ghi thông báo đổi tên theo nhóm (log / DB / API) để đối chiếu số lượng? (e) Cách gọi / mô tả endpoint đổi tên nhóm + tên gợi nhớ để ép không quyền → từ chối + log? (f) **[#6, bổ sung 17/11]** Cách tạo **lỗi 500 / lỗi hệ thống có kiểm soát** khi Lưu tên gợi nhớ hoặc đổi tên nhóm (toast E06 "Lỗi hệ thống. Vui lòng thử lại sau", G032:124) — phục vụ [DTNH_50] (AC-02[1]) và nhánh lỗi lưu của N6?
- **QA tạm:** case viết đủ; chạy chưa có công cụ → `Blocked (Chờ Q-21)`, **không** `Chờ`, không tính vào Chờ.
- **Ảnh hưởng:** N4 (S5), N6, X, entry.

#### Q-22 — Ai cấp TK Zalo thật + nhóm test (vai trưởng nhóm / thành viên / phó nhóm) + thiết bị; giới hạn tần suất đổi tên nhóm của Zalo?   [CHẶN thực thi — PO / Dev / QA lead]
- **Vì sao:** mỗi lần đổi tên nhóm / tên gợi nhớ là **thao tác thật lên Zalo** (G008:135, G032:142); case đếm thông báo (T5, T6, AC-08) cần **nhiều lần đổi liên tiếp** và nhiều nhóm riêng; thiếu nhóm / vai → không dựng được N4. Zalo có thể giới hạn hoặc khoá TK nếu đổi tên / tạo nhóm quá dày.
- **Hỏi:** (a) Nguồn TK test (SIM test, TK nội bộ) và được dùng TK cá nhân nhân viên không? (b) Cần tối thiểu **TK X + Y + ≥ 2 người thật mỗi nhóm; ≥ 6 nhóm** (NHOM-T, T2…, M, Y, OUT, 2TK) — ai tạo, giữ? (c) Có giới hạn / nguy cơ khoá TK khi đổi tên nhóm liên tiếp (vd ≥ 10 lần / giờ)? (d) Nhóm Zalo **có phó nhóm** không (nối với Q-09)?
- **Ảnh hưởng:** mọi case Zalo thật; thiếu → chỉ UI, không đạt flag `cross-service-e2e`.

#### Q-23 — Thời gian chờ chấp nhận được từ lúc Zalo xác nhận đổi tên đến lúc thông báo hiện ở phiên đang mở / phiên khác?   [KHÔNG CHẶN — BA / Dev]
- **Vì sao:** NR nói thông báo "tại thời điểm đổi tên thành công" (DTNH-NR:50) nhưng không nêu SLA; plan cần T_wait để poll, tránh assert theo giây (`flaky-risk`).
- **Hỏi:** (a) Ngưỡng tối đa (đề xuất ≤ 30 s)? (b) Thông báo hiện cho phiên **đổi** ngay lập tức (cùng lúc toast) hay có độ trễ? (c) Phiên khác đang offline rồi online lại — có thấy thông báo không?
- **QA tạm:** T_wait = 30 s, poll đến khi xuất hiện hoặc hết; ghi mốc giờ; không assert cứng.

### 5.4 Rủi ro riêng của plan (RK-01…RK-08 xem INTAKE §10)

| # | Rủi ro | Mức | Giảm thiểu |
|---|---|---|---|
| RP-01 | **Thông báo / đổi tên không hoàn tác được** → dữ liệu test "tiêu hao", đếm thông báo bị lẫn nếu dùng lại nhóm | Cao | Mỗi case đếm một nhóm riêng hoặc ghi mốc đếm đầu; thứ tự đợt chạy mục 3.2; tên test có tiền tố `[QA-DTNH]` |
| RP-02 | **Zalo giới hạn / khoá TK test** khi đổi tên nhóm / tạo nhóm dày | Cao | Giãn nhịp, không automation đổi tên thật hàng loạt; Q-22 (c); TK dự phòng |
| RP-03 | **Không phân định được lỗi Zalo vs Gopany** khi thông báo thiếu / trùng | Cao | Log Dev (Q-21 d); case `Blocked` khi Dev xác nhận Zalo không xác nhận |
| RP-04 | **Hover / tooltip khó tự động hoá, flaky** | Trung bình | Chờ có điều kiện, lặp ≥ 3 lần, không `waitForTimeout`; ca nhạy thời gian để XP |
| RP-05 | **Hai lối vào lệch hành vi** (header ẩn icon / sidebar toast, popup khác sidebar) | Trung bình | Bảng parity X-P; ghi Đ-06 / Đ-08 vào Note; hỏi BA |
| RP-06 | **Nhóm dữ liệu / baseline dùng chung với DXTG** (X5, X6, §4A-C) | Trung bình | Nhóm riêng DTNH; báo orchestrator rà baseline R9 của NR-DA-XEM-TIN-GUI; **không sửa** case cũ ở bước này |
| RP-07 | **Ước lượng ~244 case** lớn so với nguồn lực chạy manual cross-service | Trung bình | Ưu tiên Blocking trước (4.2); automation ứng viên cho N4 / N5 / N7 / N8; XP gói theo charter |
| RP-08 | **Lane high-risk đòi automation regression nhưng chưa có hạ tầng** (Q-20) | Thấp–TB | Chỉ lập ứng viên; Hồng / QA lead chốt; ghi "chưa chạy" ở exit |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md` (Phase 3; mã case `DTNH`)
- Test runs: `wiki/qa/test-runs/NR-DOI-TEN-NHANH_*.md`
- Intake: `wiki/qa/intake/INTAKE-NR-DOI-TEN-NHANH.md`
- AC-source: `tailieu/[NR] [ZALO CHAT] Bổ sung thao tác đổi tên nhanh và thông báo đổi tên nhóm trong hội thoại.md` (dòng 1-81)
- Spec phụ thuộc: `tailieu/` G032 (1) (bản hiệu lực) · G011 · G008 · G026 (1) · G003 · G036 · G029 · NR "Hiển thị người gửi và tên file trên danh sách hội thoại" · NR "Hiển thị người đã xem tin nhắn gửi đi v1.1"
- Plan tham chiếu cấu trúc: `wiki/qa/test-plans/TP-NR-DA-XEM-TIN-GUI.md`
- FEAT: **chưa tồn tại** — khi BA / orchestrator tạo `wiki/features/FEAT-<NNN>.md`, backfill `feature:` và tick row "Test plan".

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-17 | QA (qa-test-planner) | Loop 1: thêm Q-21 (f) / phụ thuộc Dev §3.5 **#6 "tạo lỗi 500 có kiểm soát khi Lưu tên gợi nhớ / đổi tên nhóm"** (cho [DTNH_50]; các dòng cũ #6–#9 → #7–#10); cập nhật số liệu thực tế: 231 case (A 192 / B 39), Chờ 39, Blocked Q-21 A 16 / B 1. Plan không trích ID case → không đổi ánh xạ ID; "TP §1.5 (e) T6" (bảng nguồn thông báo T1–T9) tồn tại đúng. |
| 2026-11-17 | QA (qa-test-planner) | Cập nhật theo REVIEW-NR-DOI-TEN-NHANH (89 pass): status Draft → **Ready** (Hồng chọn "Duyệt, chạy review" trong phiên /qa-orchestrator 17/11/2026); thêm số liệu thực tế Phase 3 (231 case, A 192 / B 39; tham chiếu *Thống kê* file case; Q-24…Q-32 ở intake §8); sửa R1–R8 → R1–R9 (X-R9 DTNH khác R9 DXTG); "banner Ngắt kết nối" → popup cảnh báo G003 E02 (SF-2); AC-04[2] nhánh cá nhân → phủ một phần có điều kiện Q-26 / Blocked Q-21 #5 (MF-2); ghi Q-01 (a) avatar trong header (SF-10). Plan không có đường dẫn `_parts` (intake / case trỏ `wiki/qa/_backup/NR-DOI-TEN-NHANH_2026-11-16_parts/`). |
| 2026-11-16 | QA (qa-test-planner) | Tạo test plan lần đầu (Phase 2) từ INTAKE-NR-DOI-TEN-NHANH (Hồng giữ high-risk, shift-left Phase 2–3, duyệt GA-01…GA-09): scope black-box NR-01, NR-02 / AC-01…AC-08 + quy tắc không có AC + âm tính ngoài phạm vi + hồi quy "logic hiện tại" mức smoke (parity header ↔ sidebar); 9 nhóm case N1–N9 + X hồi quy + XP exploratory / a11y; kỹ thuật: decision table "hiện icon" H1–H11, bảng nguồn thông báo T1–T9, state popup × sidebar, ma trận quyền vai × loại × kết nối, boundary tên 1 / 100 / 101 và 39 / 40 / 41; ước lượng ≈ 244 case (≈ 36 Chờ, ≈ 14 cần Dev); chiến lược dữ liệu (W1, nhân sự A…E, TK X / Y, K1…K4, NHOM-T / M / P / Y / OUT / 2TK, tên test); ứng viên automation (chưa chạy); phụ thuộc Dev #1–#9; entry / exit; 3 Q mới Q-21…Q-23. Không có FEAT → bỏ verify claim, không tick §4.4. status Draft. |
