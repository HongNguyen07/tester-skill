---
id: TP-CR-LICH-SU-NHOM
feature: CR-LICH-SU-NHOM (không có FEAT spine — nguồn = phiếu CR + spec hiện hành trong tailieu/)
createdBy: QA
createdAt: 2026-10-30
status: Draft          # Draft | Ready | Executing | Signed-off
lane: high-risk
---

# TP-CR-LICH-SU-NHOM: Test Plan — Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (Zalo Chat)

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md`. AC-source =
> - Phiếu CR `tailieu/[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (1).md` (143 dòng; trích `CR:<dòng>`): Change Details CR-01, CR-02 (CR:42-43), **13 BR** (CR:49-61), bảng 5.1 **6 tình huống** (CR:69-74), bảng 5.2 **3 trường hợp** (CR:80-82), UI popup **6 element** (CR:90-95), **27 AC** (CR:103-129), Data Migration **4 dòng** (CR:135-138). Mục 9 Change Log trống, không có số version.
> - Spec hiện hành (BẢN DUY NHẤT trong `tailieu/`): G026 (toggle, duyệt), G033 (link/QR), G014 + G036 (ghim), G011 (kho), G017 (tìm kiếm), G024 (xóa lịch sử), G029/G027/G031 (chưa đọc, thông báo, đồng bộ), G019/G025/G011a (nhắc hẹn, bình chọn, ghi chú), G008, G002. Các spec này **chưa chứa nội dung CR** = spec chưa cập nhật, không phải thiếu tài liệu.
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-CR-LICH-SU-NHOM.md` (baseline §2.1, delta D1-D9 §2.2, dấu hiệu đổi mô hình gating §2.3, flag/lane §3, dẫn chiếu treo §4, spec bị chạm §5, regression R1-R14 §8, câu hỏi Q-01…Q-16 §9).
>
> **Cách test (đã chốt):** spec hiện hành + delta của CR. Trục truy vết = **Business Rule**. Hành vi mới/đổi mà spec hiện hành chưa có gắn nhãn **"nguồn: CR only"** cho tới khi BA cập nhật spec. G026 BR03 hiện ghi "Zalo tự quyết, Gopany không gate, ~2 tuần" mâu thuẫn trực tiếp BR-01/BR-02 → là câu hỏi Q-01, **không** dùng "~2 tuần" làm kỳ vọng.
>
> **Chuỗi UI, mã lỗi, endpoint, tên field:** dùng NGUYÊN VĂN tài liệu (vd nhãn **Tin nhắn**, **Từ {Tên người gửi}**, **[File]**, **Đóng** ở CR:90-95). KHÔNG tự chế; chỗ tài liệu không nêu → case ghi ❓ + tên câu hỏi.
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa`/`status.qa` và KHÔNG tick checklist FEAT §4.4. Khi BA/orchestrator tạo FEAT, backfill `feature:` và tick row "Test plan".
>
> **Quyết định của user sau gate high-risk (2026-10-30):** tiếp Phase 2-3 ngay (shift-left); case phụ thuộc câu hỏi chặn ghi `Chờ Q-nn`, **không tính phủ**; câu hỏi gửi BA song song; **không thu hẹp phạm vi** — migration §8 và BR-13 vẫn trong plan (nhóm riêng).
>
> Quy ước nhãn case: `Chờ Q-nn` = case viết đủ bước + dữ liệu, ô "Kết quả mong đợi" ghi theo CR + giả định tạm (nếu có) + tên câu hỏi; chưa đóng, chưa tính vào AC coverage.

## 1. Scope

- **FEAT / CR:** CR-LICH-SU-NHOM — khi toggle **Thành viên mới xem được tin gửi gần đây = ON**, thành viên mới xem được toàn bộ lịch sử nhóm không giới hạn thời gian; quyền xem theo từng thành viên, giữ khi tắt, mở cho mọi thành viên hiện có khi bật lại; thành viên không có quyền click tin ghim trước mốc tham gia thì mở popup thông tin tin ghim (chỉ đọc); kèm migration vá lịch sử thiếu cho thành viên bị ảnh hưởng. Áp dụng hội thoại nhóm trên desktop/mobile (CR:22).

### 1.1 Delta của CR (đối tượng kiểm chính)

| # | Delta | Trước CR (spec hiện hành) | Nguồn CR | Nhãn nguồn |
|---|---|---|---|---|
| D1 | Phạm vi lịch sử khi BẬT: **toàn bộ, không giới hạn thời gian** | Một phần, ~2 tuần, Zalo quyết, Gopany không gate (G026:62, :130, :225) | CR:13, CR:49 | CR only (G026 BR03 mâu thuẫn → Q-01) |
| D2 | **Quyền xem theo từng thành viên**; giữ khi tắt toggle | Không có khái niệm này | CR:14, CR:51 | CR only |
| D3 | **Bật lại** → mọi thành viên hiện có (kể cả vào lúc OFF) xem toàn bộ, không cần tham gia lại | Không nêu | CR:15, CR:50, CR:106 | CR only |
| D4 | Duyệt: căn toggle **tại thời điểm được duyệt**, không lấy lúc gửi yêu cầu | G026 BR08 không nói mốc | CR:52 | CR only |
| D5 | OFF vẫn xem được: tin ghim, nhắc hẹn, bình chọn, ghi chú nội bộ, hồ sơ KH; xem các mục này không mở thêm tin cũ | Chỉ ghim có ngoại lệ mốc (G014 BR18) | CR:53 | CR only (ghim: khớp G014 BR18) |
| D6 | **Popup thông tin tin ghim** (mới) cho thành viên không có quyền, ghim trước mốc: chỉ đọc, không điều hướng, không mở tin xung quanh; xem/cuộn/copy; đóng bằng X, Đóng, lớp phủ, Esc | Không có; click ghim = nhảy tới tin (G036 BR26/AF04; G014 OOS01 còn ghi backlog) | CR:43, CR:54-58, CR:90-97 | CR only (+ Q-07 "logic hiện tại") |
| D7 | Tin cũ khi có quyền: xem ở chat, **tìm được** (trong hội thoại + hợp nhất), kho cập nhật; không "xem trong chat nhưng không tìm thấy" | Kho/tìm kiếm theo từng spec (G011 BR04, G017 BR13) | CR:27, CR:60 | CR only (Q-05 chồng G011 BR04) |
| D8 | Mở quyền xem lịch sử **không** tính tin mới: không tăng chưa đọc, không phát lại thông báo, không đẩy nhóm lên đầu | Tiền lệ cho tin đồng bộ: G031 BR09/BR10, G029 | CR:61, CR:127 | CR only (tiền lệ G031) |
| D9 | **Migration:** giữ trạng thái toggle, không tự bật; giữ quyền đã có; vá lịch sử thiếu cho thành viên bị ảnh hưởng, không trùng tin, không cần rời/vào lại/bật-tắt lại | — | CR:129, CR:135-138 | CR only (Q-03, Q-04, Q-15) |

### 1.2 KHÔNG đổi (chỉ kiểm bằng regression, CR:29, CR:33-36)

Đồng bộ cài đặt với Zalo; quyền chỉnh cài đặt nhóm (chỉ trưởng nhóm); phân quyền tài khoản/hội thoại (G002); phân công nhân sự; luồng tham gia nhóm; ghim/bỏ ghim; thao tác với tin nhắn; cài đặt mặc định khi tạo nhóm mới; xóa lịch sử trò chuyện (G024); trạng thái tải và xử lý lỗi kết nối; **bố cục và cách hiển thị tin ghim** ở màn hội thoại và danh sách ghim (CR:33); luồng rời nhóm / tham gia lại ("kế thừa logic Zalo", CR:35). Không có phân quyền xem riêng từng tin (CR:34). Không chỉnh sửa nội dung tin ghim tại popup (CR:36).

### 1.3 In scope / Out of scope

- **In scope (QA black-box):** acceptance, system, e2e, regression, exploratory, a11y, perf-smoke.
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo — vd unit test hàm tính quyền xem, contract API tin nhắn/tìm kiếm/kho, test job backfill ở mức đơn vị).
- **Ghi nhận, không bịa case:** mốc khi rời nhóm rồi tham gia lại (Q-04; CR:35 để nguyên logic Zalo); chuỗi toast copy và hành vi mobile của popup (Q-14); lấy tin từ nguồn Zalo khi nguồn không trả hết (Q-03).

### 1.4 Nhóm case (chiến lược thiết kế)

Số BR/AC khớp tổng 13 BR + 27 AC của phiếu (mỗi BR/AC thuộc đúng một nhóm chính; tham chiếu chéo ghi ở cột "Ghi chú").

| Nhóm | Tên | Kỹ thuật thiết kế | BR | AC | Nguồn khác | Ghi chú |
|---|---|---|---|---|---|---|
| **N1** | State-transition quyền xem lịch sử | State-transition (mục 1.5) + bảng quyết định kênh tham gia × trạng thái toggle lúc vào/lúc duyệt | 5: BR-01, 02, 03, 04, 11 | 11: AC-01…09, AC-11, AC-26 | Bảng 5.1 (6 tình huống T1-T6) | AC-11 giao với N3b (điều hướng ghim sau bật lại) |
| **N2** | Ma trận bề mặt rò rỉ (security) | Ma trận bề mặt × trạng thái quyền (mục 1.6); không có quyền = âm tính | 2: BR-05, BR-12 | 2: AC-23, AC-24 | — | BR-05 cũng chạm BR-06 (không mở tin xung quanh) |
| **N3a** | Popup tin ghim — nội dung & tương tác | Ma trận loại tin × thao tác × cách đóng (mục 1.7); biên cuộn/độ dài | 4: BR-07 (phần hiển thị), 08, 09, 10 | 10: AC-12…20, AC-22 | UI §6 (6 element) | Kết quả rõ từ CR, tính phủ được (trừ ô Q-08, Q-14) |
| **N3b** | Click tin ghim — điều hướng vs popup | Bảng quyết định quyền × thời điểm ghim × điểm click | 1: BR-06 | 2: AC-10, AC-21 | Bảng 5.2 (3 trường hợp) | Chờ Q-05 (mốc gửi/ghim), Q-07, Q-08; BR-07 nhãn thu hồi giao với N3a |
| **N4** | BR-13: không coi lịch sử cũ là tin mới | Trạng thái trước/sau (chưa đọc, thông báo, vị trí danh sách) × có/không tin mới xen kẽ | 1: BR-13 | 1: AC-25 | — | Tiền lệ G031 BR09/BR10; Q-13 |
| **N5** | Migration §8 (nhóm riêng) | Đối chứng dữ liệu A/B/C trước/sau triển khai; đối chiếu số tin 100%, dedupe, thứ tự, trạng thái | — (§8 4 dòng) | 1: AC-27 | Data Migration CR:135-138 | Chờ Q-03, Q-04, Q-15 |
| **N6** | Regression R1-R14 | Mục 5.3 | — | — | Spec hiện hành bị chạm | Chạy lại sau mỗi lần Dev sửa |
| **X** | Exploratory / a11y / perf-smoke | Charter (mục 2) | — | — | — | Không thuộc đếm AC |

Tổng: BR 5+2+(4+1)+1 = 13 (BR-07 thuộc N3a cho hiển thị, BR-06 thuộc N3b); AC 11+2+10+2+1+1 = 27.

### 1.5 Trục N1: state-transition quyền xem

Trạng thái quyền của một thành viên (với một nhóm): **N** = chỉ xem từ mốc tham gia (+ các mục BR-05); **F** = có quyền xem toàn bộ lịch sử. Sự kiện: vào/được duyệt lúc toggle ON hoặc OFF; trưởng nhóm bật; trưởng nhóm tắt.

| Trạng thái trước | Sự kiện | Trạng thái sau | Nguồn |
|---|---|---|---|
| (chưa là thành viên) | Vào (mời / link không duyệt / QR không duyệt) lúc ON | F | BR-01, AC-01[1], AC-06[1], AC-09[1] |
| (chưa là thành viên) | Vào lúc OFF | N | BR-01, AC-01[2], AC-06[2], AC-09[2] |
| (chờ duyệt) | Duyệt lúc ON (bất kể toggle lúc gửi yêu cầu) | F | BR-04, AC-07[1], AC-08[1], AC-09[3] |
| (chờ duyệt) | Duyệt lúc OFF (bất kể toggle lúc gửi yêu cầu) | N, mốc = lúc được duyệt | BR-04, AC-07[2], AC-08[2], AC-09[4] |
| N | Bật toggle | F (mọi thành viên hiện có, không cần vào lại) | BR-02, AC-04, AC-23 |
| F | Tắt toggle | F (giữ) | BR-03, AC-02, AC-05 |
| N | Tắt toggle | N | BR-03 |
| F | Đóng/mở lại hội thoại, tải lại trang, desktop/mobile | F (không tính lại theo trạng thái OFF hiện tại) | AC-26 |
| N | (đã có tin ghim trước mốc) bật toggle rồi click ghim | F → điều hướng + highlight | BR-11, AC-11 |

Bảng 5.1 ánh xạ: T1 = ON→A vào; T2 = ON→A vào→OFF; T3 = OFF→B vào; T4 = OFF→B vào→ON; T5 = OFF→B vào→ON→OFF; T6 = A,B đã F→OFF→C vào. **Chuỗi mở rộng (QA, kỳ vọng suy ra từ BR-03 "nhiều lần"):** CR mới có 1 chu kỳ ON→OFF→ON→OFF; thêm chuỗi ≥3 chu kỳ, và C vào ở mỗi điểm OFF/ON xen kẽ, kiểm A/B giữ F và C đúng N hoặc F theo toggle lúc vào. Đánh nhãn "QA mở rộng, nguồn BR-03".

**Kênh tham gia × toggle (bảng quyết định):** mời (user có quyền thêm thành viên), link không duyệt, link cần duyệt, QR không duyệt, QR cần duyệt (AC-09 [1]-[4]) × toggle xem tin cũ lúc vào/duyệt (ON/OFF) × (với kênh cần duyệt) toggle lúc gửi yêu cầu (ON/OFF) và có/không đổi toggle trước khi duyệt (AC-08) → kỳ vọng F hoặc N theo BR-04. Kênh khác ngoài mời/link/QR (vd danh thiếp, hội thoại 1-1 chuyển nhóm) không có trong phiếu → không viết case, ghi vào câu hỏi nếu BA cần.

### 1.6 Trục N2: ma trận bề mặt rò rỉ (security-test)

Cột trạng thái: **N** (không có quyền) và **F** (có quyền). Ô N = phải **không** lộ tin trước mốc (âm tính, trọng tâm hard gate); ô F = phải thấy đủ, đúng thứ tự, đúng người gửi/ngày giờ gốc/trạng thái, không trùng (BR-12, AC-23).

| Bề mặt | N (không có quyền, tin trước mốc) | F (có quyền) | Ghi chú |
|---|---|---|---|
| Khung chat: cuộn lên / tải thêm | Chỉ tin từ mốc tham gia | Toàn bộ, kể cả nhiều tháng trước | Cuộn tới đầu hội thoại; tải lazy (G036 BR26, G031) |
| Khung chat: tin xung quanh khi click ghim (BR-06) | Không mở | Có (điều hướng + highlight) | Gộp với N3b |
| Tìm kiếm **trong hội thoại** | Không trả tin trước mốc | Trả tin cũ (từ khóa trong tin trước mốc) | BR-12 |
| Tìm kiếm **hợp nhất** (toàn cục) | Không trả tin trước mốc | Trả tin cũ | BR-12; tách riêng với "trong hội thoại" (intake chỉ ra AC chỉ có 1) |
| Kho Ảnh | Không có ảnh trước mốc | Có ảnh cũ | AC-23, AC-24, G011 |
| Kho Video | Như trên | Như trên | |
| Kho Tài liệu | Như trên | Như trên | |
| Kho Liên kết | Như trên | Như trên | |
| Thanh ghim / `+N ghim` / danh sách ghim | Thấy ghim; click → popup (trước mốc) | Thấy; click → điều hướng | BR-05, BR-06 |
| Nhắc hẹn | Xem được; **không** mở thêm tin cũ | Xem được | BR-05; click-through ❓ Q-06 |
| Bình chọn | Xem được; không mở thêm tin cũ | Xem được | BR-05; ❓ Q-06 |
| Ghi chú nội bộ | Xem được; không mở thêm tin cũ | Xem được | BR-05; ❓ Q-06 |
| Hồ sơ khách hàng | Xem được; không mở thêm tin cũ | Xem được | BR-05 |
| Trả lời trích dẫn trỏ tới tin trước mốc, @mention, chuyển tiếp, tin hệ thống | ❓ chưa nêu trong CR | Đủ | Q-06 (chỉ dò hành vi hiện tại, không đóng case) |
| **API** (danh sách tin theo hội thoại, phân trang lùi, tìm kiếm, kho, chi tiết tin theo id) | Từ chối hoặc không trả dữ liệu trước mốc; **kiểm server-side, không chỉ ẩn ở UI** | Trả đủ | Dùng request thật quan sát từ app, phát lại bằng phiên không có quyền; không tự chế endpoint/field |
| Thông báo đẩy | Không lộ nội dung tin cũ | — | Q-13 |

Biến thể kiểm: thành viên N sau khi **bật lại rồi tắt** thì F (không phải N); thành viên C (vào sau khi tắt) vẫn N dù A, B là F (T6); người **không** phải thành viên nhóm (đối chứng); workspace khác (theo dõi `multi-tenant-isolation`, xem 3.3).

### 1.7 Trục N3: popup tin ghim (BR-06…10, UI §6, AC-10…22)

- **Điều kiện mở popup:** thành viên **không có quyền xem tin cũ** + click ghim **trước** mốc tham gia (BR-06, bảng 5.2 dòng 2). Có quyền → điều hướng; không quyền + ghim từ mốc trở đi → điều hướng (bảng 5.2 dòng 1, 3). Mốc tính theo **lúc gửi tin gốc hay lúc ghim** → Q-05 (QA tạm theo CR:43: tin gốc trước mốc).
- **Loại tin ghim:** văn bản ngắn / dài nhiều dòng (vượt vùng hiển thị, AC-12); ảnh có mô tả; ảnh không mô tả riêng nhưng có text gửi kèm trong cùng tin (AC-13[2]); ảnh chỉ có ảnh, kèm một tin văn bản riêng sát cạnh (AC-14, kiểm không lấy nhầm); video có text / không text (AC-15); tệp (AC-16, 17); tin **thu hồi** (ảnh → thumbnail đen trắng + nhãn, AC-21); tin **xóa**; video/tệp thu hồi và tin xóa "chỉ phía tôi" không có AC → Q-08, không đóng.
- **Thao tác × kết quả (UI §6):** hiển thị **Tin nhắn** (tiêu đề cố định), **Từ {Tên người gửi}** (tên theo quy tắc hiển thị hiện tại → Q-14), nội dung, chân popup cố định khi cuộn; icon copy bên trái chân popup (enabled: văn bản, tệp, ảnh/video có text; disabled: ảnh/video không text — BR-09); **X** góc phải trên; nút **Đóng** phải chân popup.
- **Copy (BR-09):** văn bản → toàn bộ nội dung nhiều dòng (AC-18); ảnh/video có text → text thuộc tin đó (AC-13, AC-15); tệp → tên tệp, **không** kèm nhãn [File] (AC-17); ảnh/video không text → disabled (AC-14, AC-15[2]). Dán ra ô soạn/ứng dụng khác để so khớp. Toast thành công/thất bại "kế thừa logic hiện tại" → Q-14 (QA dò hành vi hiện tại, không bịa chuỗi).
- **Chỉ hiển thị (BR-10, AC-20, AC-22):** click thumbnail, video, icon tệp, tên tệp, vùng nội dung → popup giữ nguyên, không mở viewer, không phát, không mở/tải tệp, không điều hướng, không kích hoạt thao tác màn sau.
- **Đóng (AC-19):** 4 cách (X, Đóng, click lớp phủ, Esc) × giữ vị trí cuộn hội thoại + nội dung đang soạn (nhập dở rồi mở popup) + không kích hoạt thao tác phía sau (vd click lớp phủ đúng lên một tin/nút phía sau).
- **Điểm click ghim:** thanh ghim (1 ghim), `+N ghim`, bảng danh sách ghim; Enter/Space trên dòng ghim (G036:239) → Q-07 (QA tạm áp popup ở mọi điểm click ghim cho tới khi BA chốt).
- **Sau bật lại:** cùng ghim đó → điều hướng + highlight, không popup (BR-11, AC-11).
- **Thay đổi giữa chừng (exploratory):** ghim bị bỏ ghim / tin bị thu hồi / thành viên được mở quyền (bật lại) khi popup đang mở → Q-14.

## 2. Test types áp dụng

Intake khuyến nghị acceptance, system, e2e, regression, exploratory, a11y, perf-smoke; `testDepth` = deep (lane high-risk). Hard gate `data-integrity` + `security-test` + `cross-service-e2e` (tạm) → bắt buộc có kiểm quyền rò rỉ xuyên bề mặt (kể cả API), migration đối chiếu 100%, E2E Zalo ↔ Gopany.

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | Mỗi BR/AC ≥ 1 case Happy + Edge + Error đủ 13 BR / 27 AC / bảng 5.1 / 5.2 / UI §6 (CR đã có AC Given/When/Then, không cần sinh AC mới). Phần S1 (có quyền) gắn `Chờ Q-01/Q-02`; phần popup nội dung rõ ngay |
| System / E2E | ✅ | (1) **N1** chuỗi bật/tắt × thành viên × thời điểm vào (state-transition) với ≥2 phiên trình duyệt + 1 phiên mobile; (2) Zalo ↔ Gopany: đổi toggle ở Gopany → thành viên vào → xem lịch sử → tìm kiếm → kho (`cross-service-e2e`, tạm hard gate); (3) đổi toggle từ app Zalo (❓ Q-11); (4) AC-26 mở lại hội thoại, tải lại trang, desktop/mobile; (5) **N5** migration trước/sau. Gồm kiểm quyền API (`qa-api-test` định hướng) cho N2 |
| Regression | ✅ | `regression-scope`: R1-R14 (mục 5.3) trên 10+ spec đã ship. Chạy lại R1-R7 sau MỌI lần Dev sửa. Ứng viên `wiki/qa/regression-suite/` khi ổn định |
| Exploratory | ✅ | `testDepth=deep` + `flaky-risk`. Charter: (1) đổi toggle liên tục / đổi giữa lúc gửi yêu cầu và lúc duyệt / đổi đúng lúc trưởng nhóm bấm Duyệt (Q-10); (2) biên mốc: tin gửi cùng giây / sát lúc tham gia (Q-16); (3) nhiều phiên/thiết bị cùng tài khoản, mở lại hội thoại, tải lại; (4) tin mới thật xen vào lúc bật lại (Q-13); (5) thành viên đã xóa lịch sử rồi được mở quyền (Q-09); (6) rời nhóm rồi tham gia lại để dò mốc (Q-04, chỉ ghi quan sát, CR:35); (7) thao tác dồn dập trong popup (Esc + click phủ + cuộn); (8) ghim bị bỏ khi popup mở (Q-14) |
| Accessibility (a11y) | ✅ | Popup tin ghim (UI mới): focus vào popup khi mở và trả về đúng phần tử gọi khi đóng, **focus trap**, Tab/Shift+Tab, Esc, nhãn đọc được cho X / **Đóng** / icon copy (và trạng thái disabled), đọc được nội dung dài/cuộn bằng bàn phím và trình đọc màn hình, tương phản/nhãn thumbnail thu hồi (đen trắng + nhãn). Công cụ định hướng: axe qua Playwright. Không có hình giao diện, chỉ có UI Spec chữ (Q-14) → không bịa layout |
| Perf-smoke | ✅ | Nhóm lịch sử rất lớn: mở hội thoại, cuộn lùi, tìm kiếm, mở kho sau khi mở quyền (bật lại); backfill nền không chặn UI. Smoke, không thay perf test chuyên sâu; ngưỡng ❓ Q-12 → ghi mốc đo, chưa assert cứng |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env (theo config inline):** local / staging / uat. Chạy chính = **staging** (lane high-risk, cần Zalo thật/sandbox + dữ liệu lịch sử gần thật + job migration); **uat** smoke N1/N3a + sign-off trước go-live; **local** chỉ cho popup/a11y nếu Dev cung cấp dữ liệu giả (chưa có thông tin).
- **Chưa có thông tin:** URL env, build trước/sau sửa, tài khoản test, trạng thái dev, cách xem quyền xem của từng thành viên ở lớp API (Q-04) → chặn **thực thi**, không chặn viết case.
- Ghi build/commit **trước sửa** và **sau sửa** làm khoá so sánh (mục 4.1).

### 3.2 Bộ dữ liệu

> Tên tạm do QA đặt (tham chiếu trong case); tài khoản thật điền khi Dev/BA cấp. **"Thành viên" = tài khoản Zalo là thành viên nhóm** (giả định tạm cho tới khi Q-02 trả lời); chưa dựng nhân sự Gopany × tài khoản Zalo (G002) cho nhóm case này.

**Vai (tối thiểu):**

| ID | Vai | Dùng để |
|---|---|---|
| U-LD | Trưởng nhóm (bật/tắt toggle, duyệt) | Tác nhân đổi toggle, duyệt, ghim |
| U-AD | User có quyền thêm thành viên (mời) | Kênh "mời" (AC-01…05) |
| A, B, C | Thành viên theo bảng 5.1 (mỗi kịch bản dùng bộ A/B/C riêng hoặc nhóm riêng) | State-transition N1 |
| U-X | Người **không** phải thành viên | Đối chứng âm tính (API/link trực tiếp) |
| U-STF (nếu cần) | Staff Gopany có quyền xem tài khoản Zalo của thành viên | Đối chứng lớp quyền G002 (Q-02) — chỉ khi BA trả lời |

**Nhóm Zalo thật (mỗi nhóm có đủ dữ liệu):**

- Tin ở **nhiều mốc**: nhiều tháng trước, vài ngày trước, vài giờ trước, **sát thời điểm tham gia** (cho biên Q-16).
- Đủ loại tin: văn bản dài nhiều dòng (vượt vùng popup), ảnh có mô tả, ảnh có text gửi kèm cùng tin, ảnh không text (+ tin văn bản riêng sát cạnh), video có/không text, tệp (tên dài), liên kết, **tin thu hồi** (ảnh, video, tệp, text), **tin xóa**.
- **Tin ghim** các loại trên, có ghim **trước** và **sau** mốc tham gia, ghim bởi người khác, đủ 3 ghim (giới hạn G014) để kiểm `+N ghim`.
- Nhắc hẹn, bình chọn, ghi chú nội bộ, hồ sơ khách hàng tạo **trước** mốc tham gia.
- Từ khóa tìm kiếm cố định nằm trong tin trước mốc (đối chiếu ô N/F).
- Link nhóm + QR nhóm; cấu hình **Duyệt thành viên tham gia qua link** ON/OFF; toggle **Thành viên mới xem được tin gửi gần đây** ON/OFF.
- Nhóm **lịch sử rất lớn** (perf-smoke) và nhóm nhiều thành viên để dựng song song 6 tình huống 5.1.
- **Phiên:** ≥2 phiên trình duyệt (profile riêng) cho cùng tài khoản, 1 phiên mobile; kiểm tải lại + mở lại hội thoại (AC-26).

**Quy tắc reset (không "un-join" được quyền):** đã vào nhóm thì không đưa lại về "chưa vào" trong cùng nhóm; rời rồi tham gia lại **không** là cách reset vì mốc/quyền theo "logic Zalo" (CR:35, Q-04). Vì vậy:

1. **Tạo nhóm mới cho mỗi kịch bản state-transition** (T1…T6, AC-01…09). Tin "cũ" trong nhóm mới là tin gửi vài giờ đến vài ngày trước khi vào.
2. **Mâu thuẫn dữ liệu cần Dev giải:** tin "nhiều tháng trước" (AC-01, BR-01 "không giới hạn thời gian") **không dựng được** bằng nhóm tạo mới vì không lùi ngày gửi được. Cần **nhóm lịch sử dài** có sẵn (Dev seed/import hoặc nhóm thật lâu năm trên staging). Mỗi nhóm kiểu này chỉ dùng được **một lần** cho mỗi tài khoản thành viên mới → cần bể tài khoản thành viên đủ lớn hoặc Dev tạo bản sao nhóm. Chặn bởi Q-03 (nguồn dữ liệu) + hỗ trợ Dev.
3. Giữ ảnh chụp trạng thái nhóm / thành viên / quyền / số tin trước mỗi kịch bản (cho đối chiếu).

**Dữ liệu migration N5 (dựng trên bản TRƯỚC sửa, giữ qua nâng cấp):**

| Nhóm | Mô tả | Mục đích | Nguồn |
|---|---|---|---|
| **A** | Vào lúc toggle ON nhưng thiếu tin cũ (lỗi hiện tại tái hiện được) | Sau triển khai: xem **đủ** lịch sử, không rời/vào lại | AC-27[1], CR:137 |
| **B** | Vào lúc OFF → trưởng nhóm bật → tắt; vẫn thiếu tin cũ | Sau triển khai: xem đủ | AC-27[2], CR:137 |
| **C** (đối chứng âm tính) | Chưa từng thuộc diện được xem toàn bộ (vào lúc OFF, toggle chưa từng bật sau đó) | Sau triển khai: **vẫn chỉ** từ mốc tham gia + BR-05, không bị mở nhầm | AC-27 câu cuối, CR:136 |
| **Toggle** | Nhóm cũ có toggle ON và OFF | Giữ nguyên trạng thái, không tự bật, nhóm mới giữ mặc định hiện tại | CR:135 |

Cần **hai trạng thái môi trường**: chưa chạy migration và đã chạy; ghi **số tin của từng nhóm trước/sau** (cùng danh sách id/nội dung/người gửi/ngày giờ/trạng thái) để đối chiếu 100% và kiểm không trùng.

**Cảnh báo:** KHÔNG dùng nhóm/khách/tài khoản **production** hoặc nhóm có người thật. Tin test gửi vào nhóm Zalo thật có thể tới người dùng thật → chỉ dùng tài khoản và nhóm test riêng trên staging/uat. Nội dung ghi chú nội bộ/hồ sơ KH chỉ chứa dữ liệu giả.

### 3.3 Cô lập (theo dõi `multi-tenant-isolation`, chưa là hard gate)

CR không đổi phạm vi tenant; cô lập ở đây là **giữa các thành viên trong cùng hội thoại** (đã nằm trong N2). Vẫn kiểm tối thiểu: (1) phát lại request tin/tìm kiếm/kho của nhóm trong workspace này bằng phiên workspace khác → bị từ chối; (2) bộ dữ liệu workspace chính và workspace thứ hai tách riêng, không dùng chung nhóm giữa các case chạy song song. Nâng hard gate nếu migration chạy xuyên workspace hoặc kiểm workspace nằm trong logic quyền bị sửa (Q-15).

### 3.4 Automation

- Định hướng theo config inline: **Playwright** (`e2eWeb`; ≥2 browser context song song, axe cho a11y) và **REST-assured** (`apiBe`) / **Karate** (`apiAlt`) cho API.
- **Ứng viên automation (Phase 4, theo `testDepth=deep` "automation regression"):**
  - **Playwright E2E:** (a) N3a popup — ma trận loại tin × thao tác × 4 cách đóng, giữ cuộn + nội dung đang soạn, focus trap/Esc/axe; (b) N1 state-transition — chuỗi bật/tắt × vào × xem lịch sử với nhiều context; (c) N3b điều hướng vs popup theo quyền.
  - **API (kiểm quyền server-side):** N2 — danh sách tin/phân trang lùi/tìm kiếm/kho/chi tiết tin theo id cho vai N, F, U-X và workspace khác; data-driven theo ma trận mục 1.6. Request lấy từ app thật, không tự chế.
  - **Script đối chiếu migration (hỗ trợ):** so sánh số tin/id/nội dung/ngày giờ/trạng thái/dedupe trước-sau cho A/B/C.
- **Manual:** thiết lập nhóm Zalo thật và quyền ở Zalo, đổi toggle từ app Zalo (Q-11), thông báo đẩy desktop/mobile, mobile, exploratory, đọc trình đọc màn hình, cảm nhận độ trễ/cuộn mượt (perf-smoke), dựng và chụp trạng thái dữ liệu migration.
- Vòng này (Phase 2-3): viết kế hoạch + case; automation chỉ xác nhận ứng viên.
- `reportEvidence: true`: mọi run lưu screenshot/trace; request/response (HAR) cho ô API; log/đối chiếu migration; ghi build, user, nhóm, trạng thái toggle/quyền trước-sau, mốc thời gian từng phiên.

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa` (be.done + fe.done). Entry thực tế:

1. **Env + build:** URL env; build **trước sửa** (baseline) và **sau sửa** (Dev báo xong). Trạng thái dev chưa biết.
2. **Bộ dữ liệu mục 3.2 dựng được:** nhóm lịch sử dài (không lùi ngày được, cần Dev), tài khoản U-LD/U-AD/A/B/C/U-X, bể tài khoản thành viên đủ dùng, nhóm lịch sử rất lớn.
3. **Đo baseline TRƯỚC khi Dev deploy bản sửa lên env test — BẮT BUỘC (cổng entry của cả vòng):** tái hiện lỗi mô tả ở CR:5 (toggle ON mà thành viên mới vẫn không xem được tin cũ), quan sát hiện trạng cho T1-T6 (ai xem được gì), phạm vi thực tế của lịch sử (~2 tuần theo quan sát G026:225), nhóm A/B/C đúng dạng "thiếu tin" (dùng làm dữ liệu migration), hành vi click ghim hiện tại (nhảy tới tin theo G036 hay khác), cách tìm kiếm/kho đang trả tin cũ. Lưu ảnh chụp + số tin trước migration vào `wiki/qa/test-runs/CR-LICH-SU-NHOM_baseline.md`. Nếu đã deploy bản sửa → dựng lại từ commit trước hoặc ghi "không đo được baseline" và chuyển case đối chiếu sang ❓.
4. **Điều kiện theo nhóm:**
   - N1, N2 **ô F**, N4: build sau sửa + **Q-01, Q-02, Q-12** (và Q-13 cho N4) đã trả lời hoặc user chốt "oos". **Ô N của N1/N2** thực thi và tính phủ ngay với giả định tạm Q-02 (thành viên = tài khoản Zalo liên kết); số phủ có điều kiện Q-02 (xem 5.2).
   - N5: phần không phụ thuộc Q-15 (CR:135 giữ toggle/không tự bật; nhóm C âm tính CR:136-137) thực thi ngay khi migration đã chạy; phần A/B "thiếu tin"/backfill chờ Q-04, Q-15 (mục dưới).
   - N3a: build sau sửa; có thể thực thi ngay (kể cả khi Q-14 chưa trả lời: ô toast/tên/mobile ghi quan sát).
   - N3b: + **Q-05, Q-07, Q-08** đã trả lời hoặc "oos".
   - N5 (case A/B "thiếu tin" và kết quả backfill): build sau sửa + **migration đã chạy** trên env + **Q-03, Q-04, Q-15** đã trả lời + dữ liệu A/B/C trước migration đã chụp.
   - Toggle từ app Zalo / lỗi đẩy toggle: Q-11.
5. Dev/BA đã nhận 16 câu hỏi (Q-01…Q-16). Case `Chờ Q-nn` thực thi sau khi có trả lời; **không chờ** để thực thi các case đã rõ (N3a, ô N của N2, case thuần "chỉ từ mốc tham gia", regression trừ ngưỡng thời gian).
6. Cách xem backfill/quyền ở lớp API/DB cho QA ở env test (Q-04, Q-15) để kiểm không trùng tin.

### 4.2 Exit (sign-off) — theo config inline + bổ sung từ intake

- **AC coverage = 100%** — mỗi BR/AC (13 BR, 27 AC, bảng 5.1/5.2, UI §6, 4 dòng migration) và R1-R14 có ≥ 1 case. Case `Chờ Q-nn` **không tính phủ**: sign-off cần mọi `Chờ` đã trả lời và thực thi, hoặc user ghi nhận loại/hoãn rõ ràng (vd "oos" khi câu hỏi phụ thuộc open question chưa chốt).
- **Regression R1-R14:** ma trận R → case nằm ở file test case `wiki/qa/test-cases/CR-LICH-SU-NHOM.md` (writer bổ sung). R9, R10, R11 là case nhóm B hoặc ghi "hoãn" kèm lý do; "hoãn" phải được user ghi nhận mới được loại khỏi điều kiện phủ.
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: N2 (rò rỉ), N5 (migration), N1 (state-transition), R1-R7.
- **Bổ sung từ intake §11:**
  - **0 lỗi rò lịch sử:** không bề mặt nào (chat, tìm kiếm trong hội thoại/hợp nhất, kho, API, popup, nhắc hẹn/bình chọn/ghi chú/hồ sơ) lộ tin trước mốc cho thành viên N.
  - **Migration đối chiếu 100%:** số tin, id/nội dung/người gửi/ngày giờ/trạng thái, thứ tự đều khớp trước/sau; không trùng tin; nhóm C không bị mở nhầm; toggle giữ nguyên, không tự bật.
  - **Mọi câu hỏi CHẶN (Q-01, Q-02, Q-03, Q-04, Q-05, Q-11, Q-12, Q-15) đã đóng hoặc được user chốt "oos".**
- **Evidence đầy đủ** cho mọi case pass (screenshot/trace/HAR/log; build, user, nhóm, trạng thái toggle/quyền trước-sau, mốc thời gian).
- Baseline trước sửa đã đo và lưu; mọi khác biệt trước/sau giải thích được bằng delta D1-D9; khác biệt ngoài delta = nghi regression → defect hoặc hỏi BA.

## 5. Rủi ro / lane

- **Lane:** `high-risk` (INTAKE-CR-LICH-SU-NHOM; user đã xác nhận scope và cho tiếp Phase 2-3).
- **Flags:** `data-integrity` (hard gate), `security-test` (hard gate), `cross-service-e2e` (hard gate tạm, theo Q-01/Q-03), `regression-scope`, `flaky-risk` — 5 flag. **Theo dõi:** `multi-tenant-isolation`.
- **Hard gates chạm:** data-integrity (migration/backfill, cấp quyền sai khó thu hồi), security-test (không rò lịch sử qua nhiều bề mặt, kể cả API), cross-service-e2e (Zalo ↔ hub ↔ Gopany ↔ tìm kiếm/kho). Hạ cross-service-e2e nếu Dev trả lời Q-03 là chỉ ở lớp Gopany.

### 5.1 Ảnh hưởng tới test focus

- **`data-integrity` →** N5 là nhóm riêng: đối chiếu trước/sau 100%, dedupe, thứ tự, trạng thái tin (thu hồi/xóa/sửa), idempotent nếu chạy lại (Q-15), nhóm C âm tính, cập nhật tìm kiếm/kho đi cùng. Khó quay lui → ưu tiên chạy trên bản sao môi trường, chụp trạng thái trước.
- **`security-test` →** N2 xuyên bề mặt + API; ô N luôn kiểm cả "ẩn ở UI nhưng API vẫn trả". Thành viên không có quyền sau bật rồi tắt = F, không được hạ về N (hồi quy quyền).
- **`cross-service-e2e` →** chuỗi Zalo ↔ Gopany; đổi toggle ở Zalo (Q-11), nguồn dữ liệu (Q-03).
- **`flaky-risk` →** backfill nền, độ trễ tìm kiếm (G017:289), đổi toggle giữa lúc gửi yêu cầu và lúc duyệt, đổi toggle liên tục, đồng bộ nhiều phiên. Xử lý: mỗi case dùng nhóm/thành viên riêng, chờ có giới hạn tối đa X và ghi lại thay vì assert "ngay", lặp ≥3 lần các case đồng thời, đảo thứ tự thao tác.
- **`regression-scope` →** mục 5.3; R1-R7 chạy lại sau mỗi lần sửa.

### 5.2 Câu hỏi đang CHẶN → nhóm case `Chờ Q-nn`

Case vẫn viết (bước + dữ liệu), kết quả mong đợi ghi theo CR + giả định tạm + tên câu hỏi; **không tính phủ**.

| Q | Mức (intake) | Nhóm / case bị ảnh hưởng | Giả định tạm |
|---|---|---|---|
| **Q-01** Đổi mô hình gating Zalo → Gopany? | CHẶN BR-01…03, §8 | N1 (mọi case có kết quả F), N2 ô F, N5 | Theo CR (Gopany quyết hiển thị); chưa đóng. Case thuần "chỉ từ mốc tham gia" (kết quả N) không chờ |
| **Q-02** "Thành viên/user" là ai (tài khoản Zalo hay nhân sự Gopany)? | CHẶN (đã chốt phương án minh bạch, xem dưới bảng) | Ô F của N1/N2 `Chờ`; **ô N của N1/N2 vẫn viết và tính phủ có điều kiện Q-02**; N5 dữ liệu A/B/C có điều kiện Q-02; không viết case chủ thể Staff × tài khoản | Thành viên = tài khoản Zalo liên kết là thành viên nhóm |
| **Q-03** Nguồn + giới hạn "toàn bộ không giới hạn thời gian"; media cũ | CHẶN dữ liệu | N5; N1/N2 ô F với lịch sử nhiều tháng; kho (thumbnail vs bản nguồn); case nhóm lịch sử rất lớn | Chỉ assert phần dữ liệu có thật; không kỳ vọng "đủ" tới khi Dev nêu nguồn/giới hạn |
| **Q-04** "Thời điểm tham gia" + tập thành viên bị ảnh hưởng; rời/tham gia lại | CHẶN AC-27, §8 | N5 (dựng và nhận diện A/B/C); N1 biên rời/tham gia lại (chỉ ghi quan sát) | Mốc = lúc vào/được duyệt (CR:52); rời-vào lại chỉ khám phá |
| **Q-05** Mốc của tin ghim: gửi tin gốc hay lúc ghim? | CHẶN BR-06, AC-10 | N3b: AC-10[2][3], AC-11, ghim trước/sau, bỏ ghim rồi ghim lại | Theo thời điểm gửi tin gốc (CR:43) |
| **Q-11** Toggle đổi từ app Zalo / lỗi đẩy toggle | CHẶN case Zalo ↔ Gopany | E2E nhánh "đổi toggle ngoài Gopany", hoàn tác toggle khi lỗi/DISCONNECTED (R1) | Chỉ dò hành vi, không kỳ vọng cấp/thu quyền |
| **Q-12** Độ trễ/trạng thái đang tải sau mở quyền | CHẶN ngưỡng | N1 bật lại, N2 AC-23 (tìm được, kho cập nhật), N5, perf-smoke | Chờ tối đa X, ghi lại; không assert "ngay" |
| **Q-15** Migration: job, idempotent, dedupe, rollback | CHẶN một phần của N5 | **Không phụ thuộc Q-15 (viết và tính phủ):** case chỉ dựa CR:135 (giữ nguyên trạng thái toggle, không tự bật khi triển khai, mặc định nhóm mới giữ nguyên) và đối chứng âm tính nhóm C (CR:136-137: không bị mở nhầm, vẫn chỉ từ mốc tham gia + BR-05). **`Chờ Q-04/Q-15`:** case cần dữ liệu A/B "thiếu tin" hoặc kết quả backfill (bổ sung tin, không trùng, thứ tự, trạng thái, cập nhật tìm kiếm/kho, idempotent, rollback) | Đối chiếu trước/sau theo CR:138; chưa kỳ vọng idempotent/rollback |

**Phương án minh bạch cho Q-02 (orchestrator chốt 2026-10-30):** ô N (không có quyền, kết quả "chỉ từ mốc tham gia + BR-05") của N1/N2 vẫn viết và **tính phủ**, dựa giả định tạm "thành viên = tài khoản Zalo liên kết". **Mọi con số phủ của N1/N2 và dữ liệu A/B/C của N5 là có điều kiện Q-02:** nếu BA trả lời chủ thể khác (vd nhân sự Gopany/Staff), phải rà lại toàn bộ dữ liệu A/B/C, vai và các case đã tính phủ trước khi sign-off. Ô F của N1/N2 vẫn `Chờ Q-01/Q-02`, không tính phủ.

**MỘT PHẦN** (phần suy được vẫn viết, phần còn lại `Chờ`): Q-06 (nhắc hẹn/bình chọn/ghi chú/hồ sơ click-through; reply/mention) → N2 ô BR-05 click-through; Q-07 ("logic hiện tại" điều hướng G014 vs G036; điểm click ghim, Enter/Space) → N3b; Q-08 (nhãn thu hồi/xóa; video/tệp thu hồi) → N3a ô AC-21, N3b; Q-09 (mốc xóa lịch sử G024 × mở quyền) → N2/R7; Q-10 (thời điểm "được duyệt", race, từ chối) → N1 biên; Q-13 (BR-13 chi tiết) → N4. **KHÔNG CHẶN:** Q-14 (toast copy, tên người gửi, mobile popup, Esc trên mobile; QA dò hành vi hiện tại), Q-16 (biên mốc giây; ghi quan sát ở exploratory).

**Viết và tính phủ ngay (không chờ BA; có điều kiện Q-02 nếu liên quan chủ thể):** N3a (AC-12…20, AC-22; trừ ô Q-08/Q-14); ô N (không có quyền, kết quả "chỉ từ mốc tham gia + BR-05") của N1 và N2; N5 phần CR:135 và nhóm C âm tính; duyệt AC-07/08/09 phần kết quả đã rõ theo CR; N4 theo tiền lệ G031; R1-R14 trừ ngưỡng thời gian.

### 5.3 Regression cần canh (theo INTAKE §8)

| Mã | Nội dung | Spec | Ưu tiên |
|---|---|---|---|
| R1 | Toggle và đồng bộ Zalo: bật/tắt vẫn lưu; hoàn tác khi lỗi/DISCONNECTED; người không phải trưởng nhóm chỉ đọc | G026 | Blocking |
| R2 | Duyệt và link/QR: hàng chờ, Duyệt/Từ chối, vào thẳng khi tắt duyệt | G026 BR08, G033 | Blocking |
| R3 | Ghim: tối đa 3, thứ tự, đồng bộ hai chiều, mất quyền giữa chừng, thanh ghim + `+N ghim` + popup danh sách; **bố cục không đổi** (CR:33) | G014, G036 | Blocking |
| R4 | Tìm kiếm: phạm vi, nhãn *"Đã thu hồi"*, độ trễ, tin nhóm đã rời; hai bề mặt trong hội thoại / hợp nhất | G017 | Blocking |
| R5 | Kho Ảnh/Video/Tài liệu/Liên kết có và không có quyền; mốc xóa lịch sử | G011 | Blocking |
| R6 | Chưa đọc, thông báo, danh sách: không đổi sau khi mở quyền (BR-13); tin mới thật vẫn tính | G029, G027, G028 | Blocking |
| R7 | Xóa lịch sử (BR07) và Ẩn (BR08): mốc xóa vẫn hiệu lực sau mở lịch sử (Q-09) | G024 | Blocking |
| R8 | Nhắc hẹn/bình chọn/ghi chú/hồ sơ: không đổi với thành viên có quyền; đúng khi không có quyền | G019, G025, G011a | Cao |
| R9 | Đồng bộ hội thoại: "Đồng bộ lại" chỉ bổ sung phần thiếu, không đụng ẩn/ghim/đã đọc; không trùng với backfill | G031 BR05 | Cao |
| R10 | Rời nhóm/giải tán: lịch sử còn xem được; ô nhập disable | G008 BR11 | Cao |
| R11 | Phân quyền Staff theo tài khoản Zalo không đổi bởi CR | G002 | Cao |
| R12 | Thu hồi ảnh/file trong chat: viewer, đen trắng, nhãn không đổi; popup tin ghim là ngoại lệ không mở viewer | CR thu hồi ảnh/file | Cao |
| R13 | a11y popup (Tab/Shift+Tab, Esc, focus, đọc nội dung dài) | — | Cao |
| R14 | Mobile + Desktop cùng hành vi (AC-26 [3]) | — | Cao |

### 5.4 Rủi ro riêng

- **Spec mâu thuẫn trực tiếp CR (Q-01):** nếu BA không cập nhật G026 BR03, hai bộ kỳ vọng cùng tồn tại; case N1 viết theo CR nhưng chưa đóng.
- **Dữ liệu nhiều tháng không dựng được bằng nhóm mới (3.2):** có thể làm hai tiêu chí "không giới hạn thời gian" và "tạo nhóm mới mỗi kịch bản" không đồng thời đạt; cần Dev seed hoặc nhóm lịch sử dài, bể tài khoản thành viên.
- **Rò lịch sử qua bề mặt phụ:** tìm kiếm hợp nhất, kho, API phân trang, link trực tiếp, reply-quote/@mention (Q-06), thông báo đẩy; "ẩn ở UI nhưng API vẫn trả".
- **Cấp quyền sai không thu hồi được (migration):** nhóm C âm tính là bắt buộc; hồi quy ngược nếu thành viên bị hạ từ F về N sau tắt (BR-03).
- **Nguồn lịch sử không đầy đủ (Q-03):** media cũ chỉ có thumbnail, "toàn bộ" có thể không đạt.
- **Backfill nền và độ trễ (Q-12, flaky):** thấy trong chat nhưng chưa tìm được; thứ tự/dedupe khi có tin mới xen kẽ (Q-13).
- **Race duyệt/toggle (Q-10):** toggle đổi đúng lúc bấm Duyệt; yêu cầu bị từ chối rồi gửi lại.
- **Dẫn chiếu treo:** "logic hiện tại" của điều hướng/highlight (G014 OOS01 vs G036), toast copy, tên người gửi, nhãn thu hồi (*"Đã thu hồi"* vs *"Tin nhắn đã thu hồi"*) — Q-07, Q-08, Q-14.
- **Chưa có hình mobile của popup (Q-14):** a11y và kiểm bố cục mobile chỉ theo UI Spec chữ.
- **Chưa biết build/trạng thái dev:** baseline có thể mất nếu Dev deploy sớm (4.1).

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/CR-LICH-SU-NHOM.md` (Phase 3 — đã có, 165 case, 2026-10-30; review Phase 8 chấm 79/100, loop-back vòng 1)
- Test runs: `wiki/qa/test-runs/CR-LICH-SU-NHOM_*.md` (kể cả `CR-LICH-SU-NHOM_baseline.md`)
- Intake: `wiki/qa/intake/INTAKE-CR-LICH-SU-NHOM.md`
- Phiếu CR: `tailieu/[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (1).md`
- Spec hiện hành: G026 · G033 · G014 · G036 · G011 · G017 · G024 · G029 · G027 · G031 · G019 · G025 · G011a · G008 · G002 (tên file đầy đủ: INTAKE §Khung đầu + §5)
- FEAT: **chưa tồn tại** — khi BA/orchestrator tạo `wiki/features/FEAT-<NNN>.md`, backfill `feature:` và tick row "Test plan".

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-10-30 | QA | Tạo test plan lần đầu (Phase 2) từ INTAKE-CR-LICH-SU-NHOM: scope delta D1-D9; chia nhóm N1 state-transition (5 BR/11 AC), N2 ma trận rò rỉ (2 BR/2 AC), N3a/N3b popup ghim (5 BR/12 AC), N4 BR-13 (1 BR/1 AC), N5 migration, N6 regression R1-R14; 7 test type (có perf-smoke, không unit/integration/contract); dữ liệu nhóm Zalo + A/B/C + quy tắc reset (nhóm mới mỗi kịch bản; mâu thuẫn dữ liệu "nhiều tháng"); entry gồm baseline trước sửa, migration đã chạy, câu hỏi chặn theo nhóm; exit theo config + 0 rò lịch sử + migration 100% + mọi Q chặn đóng/"oos"; bảng nhóm case `Chờ Q-nn`. Không có FEAT nên bỏ verify claim và tick FEAT §4.4. |
| 2026-10-30 | QA | Sửa theo qa-reviewer (gate loop-back vòng 1, 79/100): thống nhất §4.1 và §5.2 về Q-02 (ô N của N1/N2 viết và tính phủ với giả định "thành viên = tài khoản Zalo liên kết", số phủ có điều kiện Q-02, rà lại A/B/C nếu BA trả lời khác); tách Q-15 trong N5 (CR:135 và nhóm C âm tính không chờ Q-15; case A/B "thiếu tin"/backfill chờ Q-04/Q-15); §4.2 ghi ma trận R1-R14 → case ở file test case, R9/R10/R11 nhóm B hoặc hoãn kèm lý do; §6 cập nhật trạng thái test case (165 case) và review. |
