---
featureId: CR-LICH-SU-NHOM
title: Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (Zalo Chat)
sourceDoc: tailieu/[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (1).md (143 dòng; mục 9 Change Log trống, không có version)
specHienHanh: G026 (v1.0, 2026-08-17) · G033 (v1.0, 2026-10-02) · G014 (2026-07-27) · G036 (v1.0, 2026-10-09) · G011 (2026-08-04) · G017 (2026-07-29) · G024 (2026-08-26) · G029 · G031 · G019 · G011a · G025 · G008 · G002 — chưa chứa nội dung CR
createdBy: QA
createdAt: 2026-10-30
updatedBy: QA
updatedAt: 2026-10-30
confirmedBy: Hồng (QA)
confirmedAt: 2026-10-30
phase: Phase 1 intake xong; Phase 2-3 đã chạy (shift-left, user chọn tiếp ngay) — plan `TP-CR-LICH-SU-NHOM.md`, case `CR-LICH-SU-NHOM.md` (165 case); Phase 8 review 79/100, loop-back vòng 1
status: high-risk-confirmed
lane: high-risk
---

# INTAKE — CR Lịch sử nhóm cho thành viên mới

> Phase 1 (qa-intake-classifier). Intake này chỉ phân loại; plan và case nằm ở file riêng (xem `phase` ở front matter).
> Quy ước trích dẫn: `CR:<dòng>` = dòng trong phiếu CR (file nguồn ở front matter). `<mã>:<dòng>` = dòng trong file hiện hành cùng mã ở `tailieu/` (G026, G014, G036, G011, G017, G024, G031, G008, G002, G019).
> **Quy ước project đã áp dụng:** (1) không có `wiki/features/FEAT-*.md`, BR / AC / bảng tình huống của phiếu CR là AC-source, không trả `blocked-no-ac`; (2) file trong `tailieu/` là bản duy nhất, spec hiện hành chưa chứa nội dung CR = spec chưa cập nhật, ghi thành câu hỏi cho BA, không báo "thiếu tài liệu"; (3) QA test theo spec hiện hành + delta trong CR; (4) trục truy vết là Business Rule. Không bịa mã lỗi, endpoint, tên field.

## 1. Nguồn và AC-source (B1)

Đã đọc toàn bộ phiếu CR. AC-source xác nhận:

| Hạng mục | Số lượng | Vị trí |
|---|---|---|
| Change Details | 2 (CR-01 đổi hành vi xem lịch sử; CR-02 mới: popup tin ghim) | CR:42-43 |
| Business Rule | **13** (BR-01 … BR-13) | CR:49-61 |
| Bảng 5.1 phạm vi xem theo thay đổi toggle | **6** tình huống | CR:69-74 |
| Bảng 5.2 hành vi click tin ghim | **3** trường hợp | CR:80-82 |
| UI Specification (popup) | **6** element: Tiêu đề, Người gửi, Nội dung, Icon copy, Icon Đóng, nút Đóng | CR:90-95 |
| Acceptance Criteria Given/When/Then | **27** (AC-01 … AC-27), nhiều AC có nhánh [1]..[4] | CR:103-129 |
| Data Migration | **4** dòng (cài đặt nhóm, quyền xem của thành viên, thành viên bị ảnh hưởng, dữ liệu tin nhắn) | CR:135-138 |

Kết luận B1: **đủ AC-source**, không `blocked-no-ac`. Phiếu tự nhận có hai phần: (a) sửa hành vi đã có, vì "toggle đã bật nhưng thành viên mới vẫn không xem được" (CR:5, CR:42), tức có yếu tố khắc phục lỗi + migration; (b) tính năng mới là popup tin ghim (CR-02).

**Trục trace = BR.** Bảng BR → AC (kiểm độ phủ của chính phiếu CR):

| BR | AC phủ | Ghi chú độ phủ |
|---|---|---|
| BR-01 | AC-01, AC-06, AC-09, bảng 5.1 | Phủ mời / link / QR. Không có AC cho thêm thành viên qua luồng khác (vd danh thiếp, hội thoại 1-1 → nhóm) vì phiếu chỉ nêu "mời, link/QR" |
| BR-02 | AC-04, AC-23, bảng 5.1 dòng 4 | |
| BR-03 | AC-02, AC-03, AC-05, AC-26, bảng 5.1 dòng 2, 5, 6 | "Bật/tắt nhiều lần" mới có 1 chu kỳ (ON→OFF→ON→OFF) |
| BR-04 | AC-07, AC-08, AC-09 [3][4] | Không có AC cho trưởng nhóm **từ chối** hoặc yêu cầu chờ lâu rồi mới duyệt |
| BR-05 | AC-24 (+ nhánh [2] của AC-01, 03, 05, 06, 07, 08, 09) | AC-24 gộp 5 mục (ghim, nhắc hẹn, bình chọn, ghi chú, hồ sơ) vào 1 AC; không AC riêng cho click từng mục |
| BR-06 | AC-10, bảng 5.2 | |
| BR-07 | AC-21 | Chỉ nêu ảnh thu hồi; không có AC cho video/tệp thu hồi, tin xóa |
| BR-08 | AC-12 … AC-16 | |
| BR-09 | AC-13 … AC-18, AC-20 | |
| BR-10 | AC-19, AC-20, AC-22 | |
| BR-11 | AC-11 | |
| BR-12 | AC-23, AC-24 (âm tính) | Chỉ có 1 AC cho khung chat + tìm kiếm + kho; không tách "tìm trong hội thoại" và "tìm kiếm hợp nhất" |
| BR-13 | AC-25 | Chỉ nêu chưa đọc / thông báo / vị trí danh sách; không nêu thông báo đẩy desktop vs mobile |
| §8 Migration | AC-27, AC-26 | |

**Chưa có AC trong phiếu (QA đánh dấu, chờ BA bổ sung hoặc xác nhận):** từ chối yêu cầu tham gia; thành viên rời rồi tham gia lại; mobile riêng (AC-26 [3] chỉ nhắc "desktop/mobile" một dòng); hội thoại có người dùng đã xóa lịch sử (G024); nhãn / thu hồi cho video, tệp trong popup; độ trễ sau khi bật lại.

## 2. Baseline "TRƯỚC CR" so với delta

### 2.1 Baseline (spec hiện hành nói gì)

| Khía cạnh | Quy tắc hiện hành (nguyên văn / sát nghĩa) | Dòng |
|---|---|---|
| Toggle và phạm vi lịch sử | **BẬT** → thành viên mới vào nhóm xem được **một phần lịch sử gần đây**; "phạm vi do **Zalo tự quyết**; Gopany chỉ đẩy toggle — quan sát ~2 tuần"; **TẮT** → chỉ thấy tin **từ lúc vào** | G026:62 (UC-03), G026:130 (BR03), G026:178 (AC-BR03) |
| Gopany có gate không | "Gopany **chỉ đẩy toggle, KHÔNG tự gate**. Quan sát 17/08: thấy đến ~04/08 (≈2 tuần) — chỉ tham chiếu" | G026:225 |
| Ai chỉnh toggle | Chỉ trưởng nhóm; người khác chỉ đọc; lỗi lưu / tài khoản DISCONNECTED → hoàn tác toggle | G026:26, G026:112-113 (E01, E02), G026:136 (BR07) |
| Duyệt thành viên | Duyệt BẬT → người xin vào ở trạng thái CHỜ DUYỆT, chỉ trưởng nhóm Duyệt/Từ chối; TẮT → vào thẳng. Link/QR đi "đúng luồng tham gia hiện có" | G026:70, G026:132 (BR08), G033:27, G033:225, G033:481-482 |
| Chưa lưu "mốc tham gia" | "Lịch sử thành viên (ai đã từng vào/rời nhóm lúc nào)" = **Out of scope / Backlog**. G026 không có lịch sử bật/tắt toggle | G008:485 (OOS05) |
| Rời nhóm | Sau rời / giải tán: ô nhập bị disable, lịch sử chat vẫn lưu và hiển thị | G008:297 (BR11), G017:206-207, G017:288 |
| Ghim ngoại lệ mốc | Khu vực ghim **không áp mốc thời điểm phân quyền** (ngoại lệ có chủ ý của G002 BR03); nhóm có sẵn 3 ghim → thành viên mới thấy đủ 3 ghim ngay lần mở đầu | G014:729, G014:418 (BR18), G014:648-649 (AC-BR22) |
| Click ghim | G014 OOS01: "Nhảy tới vị trí tin gốc khi click một dòng trong danh sách ghim" = **Backlog**. G036 (mới hơn): "Bấm một ghim → nhảy tới tin được ghim, tô sáng, bảng tự đóng"; AF04 / BR26: nhảy tới tin, tô sáng vài giây | G014:710, G036:237, G036:111, G036:159, G036:292 |
| Trạng thái thu hồi trong danh sách ghim | Nhãn *"Đã thu hồi"* / *"Đã xóa"* kèm nội dung gốc rút gọn ≤100 ký tự; ảnh/video/tệp hiển thị `[Hình ảnh]` · `[Video]` · `[File]` | G014:414 (BR14) |
| Kho Ảnh/Video/Tài liệu/Liên kết | Tổng hợp từ **toàn bộ lịch sử hội thoại, kể cả tin trước thời điểm phân quyền** (G002 BR03) | G011:77, G011:132 (BR04), G011:210 |
| Quyền xem của Staff | Staff được phân quyền tài khoản Zalo thấy **toàn bộ lịch sử tin nhắn** của tài khoản đó | G002:137 (BR03 [CHANGED v1.2]), G002:241 |
| Tìm kiếm | "**Không giới hạn thời gian lịch sử**"; tin nhóm đã rời vẫn tìm được; tin vừa nhận cần "một khoảng rất ngắn" mới tìm được; migration: nạp lại toàn bộ lịch sử vào sổ tra cứu | G017:284 (BR13), G017:288 (BR17), G017:289 (BR18), G017:542 |
| Đồng bộ lịch sử | Kéo toàn bộ hội thoại + tin, cách kéo LAZY (mở hội thoại nào mới tải sâu); media / file cũ dung lượng lớn ngoài phạm vi; "lấy được TỚI ĐÂU" còn chờ dev | G031:118 (BR02), G031:203 (OOS03), G031:226 (OQ02) |
| Tin đồng bộ không phải tin mới | Tin đồng bộ về không đẩy thông báo (G027), không tính chưa đọc (G029); xếp theo thời gian thật, không đẩy tin cũ lên như tin mới | G031:125-126 (BR09, BR10), G031:169 |
| Xóa lịch sử | Mốc xóa theo (người dùng × hội thoại); mọi tin ≤ mốc không hiện với người đó ở mọi điểm hiển thị (tìm kiếm, ghim, kho); ghim ≤ mốc chỉ ẩn khỏi "Tin đã ghim" của người xóa | G024:72, G024:242-243 |
| Nhắc hẹn | Click nhắc hẹn → mở hội thoại, **nhảy tới nhắc hẹn trong hội thoại** | G019:58, G019:118 (BR07) |
| Ghi chú / hồ sơ | Quyền xem ghi chú = quyền xem hội thoại; mất quyền xem → ẩn | G011a:114 (BR03), G011a:120 (BR09) |
| Realtime ghim | Mọi thay đổi ghim broadcast realtime tới mọi phiên đang mở hội thoại | G014:409 (BR09) |

**Baseline KHÔNG nói (không được đoán):** "thời điểm tham gia" của từng thành viên được lưu ở đâu; có khái niệm "quyền xem toàn bộ lịch sử" theo từng thành viên hay không; hành vi khi bật lại toggle với thành viên hiện có; hành vi click nhắc hẹn / bình chọn / ghi chú tạo trước thời điểm tham gia; popup thông tin tin ghim.

### 2.2 Delta thật của CR

| # | Delta | Trước (spec hiện hành) | Sau CR | CR |
|---|---|---|---|---|
| D1 | Phạm vi lịch sử khi BẬT | Một phần, ~2 tuần, **Zalo quyết**, Gopany không gate | **Toàn bộ**, không giới hạn thời gian | CR:13, CR:49 |
| D2 | Quyền xem theo từng thành viên | Không có khái niệm; chỉ "mới vào nhóm" xem theo toggle | Mỗi thành viên có quyền xem toàn bộ lịch sử, **giữ khi tắt** toggle | CR:14, CR:51 |
| D3 | Bật lại toggle | Không nêu | **Mở toàn bộ lịch sử cho tất cả thành viên hiện có**, gồm người đã vào lúc OFF, không cần tham gia lại | CR:15, CR:50, CR:106 |
| D4 | Duyệt tham gia | G026 không nói mốc | Căn trạng thái toggle **tại thời điểm được duyệt**, không lấy lúc gửi yêu cầu | CR:52 |
| D5 | Các mục vẫn xem được khi OFF | Chỉ ghim (G014 BR18) có ngoại lệ mốc | + nhắc hẹn, bình chọn, ghi chú nội bộ, hồ sơ khách hàng; xem các mục này không mở thêm quyền xem tin cũ | CR:53 |
| D6 | Popup thông tin tin ghim (mới) | Không có | Click ghim trước mốc tham gia (không có quyền) → popup chỉ đọc, không điều hướng, không mở tin xung quanh; xem, cuộn, copy, đóng bằng X / Đóng / lớp phủ / Esc | CR:43, CR:54-58, CR:90-97 |
| D7 | Lịch sử cũ ở các phần liên quan | Khung chat, tìm kiếm, kho theo từng spec | Khi có quyền: xem ở chat, tìm được qua tìm kiếm trong hội thoại + hợp nhất, kho cập nhật; không xảy ra "xem trong chat nhưng không tìm thấy" | CR:60 |
| D8 | Không coi lịch sử cũ là tin mới | G031 đã nêu cho tin đồng bộ | Mở quyền xem không tăng chưa đọc, không phát lại thông báo, không đẩy nhóm lên đầu danh sách | CR:61 |
| D9 | Migration | — | Giữ trạng thái toggle; thành viên có quyền giữ quyền; **bổ sung lịch sử thiếu** cho thành viên đã bị ảnh hưởng, không trùng tin, không cần rời / vào lại / bật tắt lại | CR:135-138 |

### 2.3 Có phải đổi mô hình gating từ Zalo sang Gopany?

**Có dấu hiệu rất mạnh là có, và CR không nói thẳng.** Lý do (không kết luận thay BA):

- G026 BR03 / G026:225 ghi rõ: phạm vi do Zalo quyết, "Gopany **KHÔNG tự gate**". CR yêu cầu hành vi mà Zalo native không có hoặc không bảo đảm: **quyền theo từng thành viên**, **giữ quyền khi tắt toggle** (D2), **bật lại mở cho thành viên hiện có** (D3), **thời điểm duyệt quyết định** (D4), **không giới hạn thời gian** (D1). Các hành vi này cần Gopany lưu trạng thái "ai có quyền xem toàn bộ" và quyết định hiển thị, tức Gopany **đang gate** ở lớp hiển thị / lưu trữ.
- Đồng thời CR:29 viết "Giữ nguyên logic nghiệp vụ hiện tại về đồng bộ cài đặt với Zalo": toggle vẫn đẩy sang Zalo. Không rõ hai điều này khớp nhau thế nào: nếu Zalo trả lại ~2 tuần (như quan sát 17/08, G026:225), Gopany lấy phần còn lại từ đâu (Q-03).
- G026 BR03 (G026:62, :130, :178, :225) mâu thuẫn trực tiếp với CR-01 / BR-01 / BR-02. Theo quy ước, đây là **spec chưa cập nhật** (G026 v1.0 2026-08-17), nhưng ở đây còn là **đổi quyết định kiến trúc** đã ghi "có chủ ý" nên ghi thành câu hỏi riêng (Q-01), không coi là chỉnh câu chữ.
- Nếu đúng là đổi mô hình, một số quy tắc khác đã chốt trên "Zalo quyết" cần rà lại: G011 BR04, G017 BR13 (xem Q-05 và §5).

## 3. B2-B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do |
|---|---|---|
| `data-integrity` | **Có — HARD GATE** | §8 Data Migration: bổ sung lịch sử còn thiếu cho thành viên đã bị ảnh hưởng, "giữ nguyên nội dung, người gửi, ngày giờ gửi và trạng thái, đúng thứ tự, **không trùng tin**" (CR:138); chạy một lần lúc triển khai, khó quay lui nếu cấp nhầm quyền xem. Cấp quyền sai = lộ dữ liệu không thu hồi được |
| `security-test` | **Có — HARD GATE** | CR đổi quy tắc ai được xem dữ liệu nào: thành viên không có quyền **không được lộ tin cũ** qua khung chat, tìm kiếm, kho, popup, nhắc hẹn / ghi chú / bình chọn (BR-05 cuối, AC-24, AC-27 "không mở tin cũ cho thành viên chưa từng thuộc diện"). Cần test phân quyền + rò rỉ qua nhiều bề mặt, gồm API |
| `cross-service-e2e` | **Có — HARD GATE (tạm, theo Q-01/Q-03)** | Toggle vẫn đẩy sang Zalo (CR:29, G026:62, G026:113); lịch sử đến từ nguồn Zalo / hub qua đồng bộ lazy (G031:118, OQ02 G031:226); sau đó đổ về lưu trữ, tìm kiếm (sổ tra cứu G017:542) và kho. Flow Zalo ↔ hub ↔ Gopany BE ↔ search ↔ FE cần verify E2E. Spec chưa nêu service cụ thể: nâng / hạ khi Dev trả lời Q-03 |
| `regression-scope` | **Có** | Đụng nhiều luồng đã ship: G026 (toggle, duyệt), G033 (link/QR), G014 + G036 (ghim, nhảy tới tin), G011 (kho), G017 (tìm kiếm), G029 / G027 (chưa đọc, thông báo), G024 (xóa lịch sử), G019 / G025 / G011a (nhắc hẹn, bình chọn, ghi chú), G031 (đồng bộ) |
| `flaky-risk` | **Có** | Phụ thuộc thời gian và async: backfill chạy nền; độ trễ tìm kiếm (G017:289); toggle đổi giữa lúc gửi yêu cầu và lúc duyệt (BR-04, AC-08); đổi toggle liên tục (BR-03 "nhiều lần"); tin gửi sát thời điểm tham gia; đồng bộ nhiều phiên / thiết bị (AC-26) |
| `multi-tenant-isolation` | Không — theo dõi | CR không đổi phạm vi tenant. Cô lập ở đây là cô lập giữa các thành viên trong cùng hội thoại (xếp vào `security-test`). Nâng nếu migration chạy xuyên workspace hoặc kiểm workspace nằm trong logic quyền bị sửa |
| `no-ac-source` | Không | §1 |

Số flag (ngoài no-ac-source): **5**; hard gate: **3** (`data-integrity`, `security-test`, `cross-service-e2e`; gate thứ 3 xác nhận sau Q-03). → **lane high-risk** (căn: hard gate; số flag cũng ≥ 4).

**Test depth:** Happy / Edge / Error đủ mọi BR và AC + **exploratory + a11y + automation regression + confirm scope với user**.

**Test types:** `acceptance`, `system` (chuỗi bật / tắt toggle × thành viên × thời điểm tham gia, nhiều bước stateful), `e2e` (Zalo ↔ Gopany: đổi toggle → vào nhóm → xem lịch sử → tìm kiếm → kho; desktop + mobile), `regression`, `exploratory` (biên mốc tham gia, đổi toggle liên tục, nhiều phiên), `a11y` (popup tin ghim: focus trap, Esc, nhãn nút, đọc được nội dung dài), `perf-smoke` (nhóm lịch sử rất lớn: mở, cuộn, tìm kiếm, kho sau khi mở quyền; backfill nền không chặn UI). Unit / integration / contract của lớp quyền và backfill thuộc dev (be-test-writer), QA không lặp lại.

**Skills:** `qa-test-design` (bảng quyết định vai × toggle × mốc, state-transition của quyền xem, biên mốc), `qa-test-types`, `qa-e2e-playwright` (nhiều phiên, popup, a11y), `qa-api-test` (kiểm quyền server, rò rỉ qua tìm kiếm / kho), `qa-test-data` (nhóm có lịch sử nhiều tháng, nhiều thành viên theo từng kịch bản 5.1, dữ liệu lỗi trước migration), `qa-defect`, `qa-exit-criteria`.

## 4. Bảng dẫn chiếu của CR (treo / lệch)

| Dẫn chiếu trong CR | Kiểm với spec hiện hành | Kết luận |
|---|---|---|
| "theo logic hiện tại" cho điều hướng + highlight khi click ghim (CR:16, 54, 59, 80, 82, 113, 123) | Không trỏ mã spec. Chỉ có G036 BR26 / AF04 / §10E (nhảy tới tin, tô sáng vài giây). **G014 OOS01 vẫn ghi "nhảy tới tin gốc" là Backlog** | Treo + mâu thuẫn giữa G014 và G036 (Q-07) |
| "Phản hồi sao chép thành công/thất bại kế thừa logic hiện tại" (CR:57) | Không trỏ spec; không tìm thấy chuỗi toast sao chép trong các G đã đọc | Treo (Q-14) |
| "Tên kế thừa quy tắc hiển thị người gửi hiện tại" (CR:91) | Có tên gợi nhớ (G032), tên Zalo, người đã rời | Treo (Q-14) |
| "Tin nhắn đã thu hồi" / "nhãn trạng thái hiện tại" (CR:55, 92, 123) | G014 BR14 dùng *"Đã thu hồi"* / *"Đã xóa"*; CR thu hồi ảnh/file dùng *"Tin nhắn đã thu hồi"* (`[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md:15`) | Lệch nhãn (Q-08) |
| "Giữ nguyên … luồng tham gia nhóm, xóa lịch sử trò chuyện … ngoại trừ các thay đổi trong CR" (CR:29) | G024 BR07 mốc xóa là một cơ chế ẩn tin theo người dùng | Cần chốt tương tác (Q-09) |
| "kế thừa logic Zalo hiện tại" cho rời nhóm / tham gia lại (CR:35) | Spec Gopany: G008 BR11 (rời nhóm giữ lịch sử), không nêu tham gia lại và mốc | Treo (Q-04) |
| `Kho Ảnh/Video/Tài liệu/Liên kết` (CR:27, 60) | G011 là spec kho; G011 BR04 ghi "toàn bộ lịch sử, kể cả trước thời điểm phân quyền" | Mâu thuẫn một phần với BR-05 / AC-24 (Q-05) |
| Mục 9 Change Log trống | Không có version CR | Không có số phiên bản để dẫn; ghi nguồn "CR Lịch sử nhóm, bản (1)" |
| Phiếu không dẫn mã G-spec nào | Các spec bị chạm do QA tự truy ra | QA tự truy vết (§5 dưới) |

## 5. Spec hiện hành bị chạm (cần cập nhật nếu áp CR; QA không sửa spec)

| Spec | Dòng | Nội dung hiện tại | Phải đổi theo CR |
|---|---|---|---|
| G026 | 22, 62, 130, 178, 225 | "một phần lịch sử gần đây, Zalo tự quyết, KHÔNG tự gate, ~2 tuần" | Toàn bộ + quyền theo từng thành viên + giữ khi tắt + bật lại (Q-01) |
| G026 | 70, 132 (BR08) | Duyệt thành viên | Mốc = thời điểm được duyệt (BR-04) |
| G033 | 27, 225, 481-482 | Link/QR đi luồng tham gia hiện có | Ghi thêm: phạm vi lịch sử xem theo toggle tại thời điểm vào / được duyệt |
| G014 | 710 (OOS01), 414 (BR14), 418 (BR18), 729 | Nhảy tới tin gốc = backlog; nhãn *"Đã thu hồi"*; ngoại lệ mốc của khu vực ghim | Thêm popup thông tin tin ghim; thống nhất OOS01 với G036; xác nhận BR18 vẫn đúng |
| G036 | 111, 159, 237, 292 | Bấm ghim → nhảy tới tin + tô sáng | Thêm nhánh không có quyền → popup |
| G011 | 77, 132 (BR04), 210 | Kho = toàn bộ lịch sử, kể cả trước thời điểm phân quyền | Kho tôn trọng quyền xem lịch sử của thành viên |
| G017 | 284 (BR13), 289 (BR18), 542 | Không giới hạn thời gian; độ trễ ngắn; nạp lại lịch sử khi triển khai | Tìm kiếm hợp nhất + trong hội thoại theo quyền; cập nhật khi mở quyền |
| G024 | 72, 242-243 | Mốc xóa lịch sử per user | Tương tác với mở quyền xem lịch sử (Q-09) |
| G029 / G027 / G031 | G029:57-99, G031:125-126 | Tin đồng bộ không badge / push | Mở rộng cho "mở quyền xem lịch sử" (BR-13) |
| G019 / G025 / G011a | G019:118 (BR07), G011a:114 (BR03), G025:24 | Click nhắc hẹn nhảy tới nhắc hẹn trong hội thoại; quyền ghi chú = quyền xem hội thoại | Hành vi khi thành viên không có quyền xem tin cũ (Q-06) |
| G008 | 485 (OOS05), 297 (BR11) | Lịch sử thành viên (vào / rời lúc nào) = backlog | Cần lưu mốc tham gia (Q-04) |
| G002 | 137 (BR03) | Staff thấy toàn bộ lịch sử tài khoản Zalo | Phân biệt quyền theo tài khoản (Staff) và theo thành viên nhóm (Q-02) |

## 6. Business Rule

### 6.1 BR của CR (13) — xem §1; đối chiếu spec hiện hành

| ID | Nội dung rút gọn | Đối chiếu spec hiện hành |
|---|---|---|
| BR-01 | Thành viên mới: ON → toàn bộ lịch sử; OFF → chỉ từ lúc tham gia + các mục BR-05; áp cho mời và link/QR | Đổi G026:62 / :130 |
| BR-02 | Bật toggle → mọi thành viên hiện có có quyền xem toàn bộ, gồm người vào lúc OFF | Mới |
| BR-03 | Tắt toggle → người đã có quyền giữ; người vào sau chỉ từ lúc vào; đúng khi bật / tắt nhiều lần | Mới |
| BR-04 | Duyệt: căn toggle tại thời điểm **được duyệt** | Mới; liên quan G026:70, :132 |
| BR-05 | Các mục vẫn xem được khi không có quyền: ghim, nhắc hẹn, bình chọn, ghi chú nội bộ, hồ sơ khách hàng; xem không mở thêm quyền xem tin cũ | Khớp một phần G014 BR18; mới với 4 mục còn lại |
| BR-06 | Click ghim: có quyền → điều hướng + highlight; không quyền + ghim trước mốc → popup; ghim từ lúc tham gia → điều hướng | Mới; "logic hiện tại" = G036 (Q-07) |
| BR-07 | Popup: tin xóa / thu hồi giữ trạng thái; ảnh thu hồi đen trắng + nhãn | Liên quan G014:414; CR thu hồi ảnh/file |
| BR-08 | Nội dung popup: đúng người gửi, đúng nội dung của tin ghim; ảnh/video kèm text lấy text thuộc tin đó; tệp: icon + **[File]** + tên; dài thì cuộn | Mới |
| BR-09 | Copy: văn bản; ảnh/video kèm text → text; không text → icon disabled; tệp → tên tệp | Mới |
| BR-10 | Popup chỉ hiển thị: không mở viewer / phát / mở tệp / tải / điều hướng; đóng bằng X, Đóng, lớp phủ, Esc; giữ vị trí cuộn và nội dung đang soạn; không kích hoạt màn phía sau | Mới |
| BR-11 | Bật lại → click ghim trước mốc điều hướng + highlight | Mới |
| BR-12 | Có quyền → tin cũ xem ở chat, tìm được (trong hội thoại + hợp nhất), kho cập nhật; không "thấy trong chat mà không tìm được" | Đổi phạm vi G011:132, G017:284 |
| BR-13 | Mở lịch sử không tăng chưa đọc, không phát lại thông báo, không đẩy nhóm lên đầu | Tiền lệ G031:126 (BR10), G031:125 (BR09) |

### 6.2 Quy tắc hiện hành bị chạm (cho regression)

G026 BR02, BR03, BR07, BR08 · G033 BR08, BR10 · G014 BR02, BR04, BR09, BR14, BR18, BR19, AF04, AC-BR22 · G036 BR25, BR26, AF04 · G011 BR04 · G017 BR03, BR11, BR13, BR17, BR18 · G024 BR02, BR07, BR08 · G029 BR07, BR09, BR10 · G027 (push) · G031 BR02, BR09, BR10, OOS03 · G019 BR07, BR12 · G011a BR03, BR09 · G002 BR03 · G008 BR11, OOS05 · CR thu hồi ảnh/file (viewer, nhãn).

## 7. Điều kiện dữ liệu / môi trường

- **Nhóm test** (mỗi nhóm có tin ở nhiều mốc: nhiều tháng trước, vài giờ trước, sát thời điểm tham gia; đủ loại tin: text dài, ảnh có / không text, video có / không text, tệp, liên kết, tin thu hồi, tin xóa, tin ghim; có nhắc hẹn, bình chọn, ghi chú, hồ sơ tạo **trước** thời điểm tham gia):
  - Nhóm có đủ 3 ghim (giới hạn G014), ghim trước và sau mốc; ghim bởi người khác.
  - Nhóm lịch sử rất lớn (perf-smoke), nhóm nhiều thành viên để dựng đủ 6 tình huống 5.1 (A, B, C) song song.
- **Vai / trạng thái**: trưởng nhóm; thành viên vào lúc ON; vào lúc OFF; vào qua mời / link không duyệt / link cần duyệt / QR (4 biến thể AC-09); thành viên chờ duyệt đổi toggle giữa hai lần.
- **Hai lớp quyền** (Q-02): Staff × tài khoản Zalo (G002) và thành viên × nhóm; dựng cả Admin, Staff có / không có quyền xem tài khoản.
- **Phiên**: ≥ 2 phiên trình duyệt cho cùng tài khoản, 1 phiên mobile, kiểm tải lại trang và mở lại hội thoại (AC-26).
- **Dữ liệu cũ cho migration (AC-27)**: nhóm A (vào lúc ON nhưng thiếu tin cũ), nhóm B (vào lúc OFF → bật → tắt, thiếu tin cũ), nhóm C (thành viên **chưa từng** được cấp quyền, để đối chứng âm tính). Cần môi trường chưa chạy migration + môi trường đã chạy.
- **Quan sát**: truy vết backfill (log / DB / API) để kiểm không trùng tin; cách đọc quyền xem của từng thành viên ở lớp API (Q-04).
- **Zalo**: tài khoản Zalo thật / sandbox để đổi toggle từ cả Gopany và app Zalo (Q-11); môi trường `staging` / `uat` (config inline); CR chưa nêu build.
- **Dữ liệu đã dùng** (QA ghi nhận trước khi test): chụp trạng thái nhóm / tin / quyền trước và sau migration.

## 8. Regression cần canh

- **R1 Toggle và đồng bộ Zalo (G026):** bật / tắt vẫn lưu, hoàn tác khi lỗi / DISCONNECTED (E02); người không phải trưởng nhóm chỉ đọc (E01).
- **R2 Duyệt và link/QR (G026 BR08, G033):** hàng chờ, Duyệt / Từ chối, vào thẳng khi tắt duyệt.
- **R3 Ghim (G014, G036):** 3 ghim tối đa, thứ tự LIFO, đồng bộ hai chiều với Zalo, mất quyền giữa chừng (AF04, BR19), thanh ghim + `+N ghim` + popup danh sách. Không đổi bố cục (CR:33).
- **R4 Tìm kiếm (G017):** phạm vi, nhãn *"Đã thu hồi"*, độ trễ, tin nhóm đã rời; hai bề mặt "trong hội thoại" và "hợp nhất".
- **R5 Kho Ảnh / Video / Tài liệu / Liên kết (G011):** với thành viên có và không có quyền; xem theo mốc xóa lịch sử.
- **R6 Chưa đọc, thông báo, danh sách (G029, G027, G028):** không đổi sau khi mở quyền (BR-13); tin mới thật vẫn tính.
- **R7 Xóa lịch sử (G024 BR07) và Ẩn (BR08):** mốc xóa vẫn có hiệu lực sau khi mở lịch sử (Q-09).
- **R8 Nhắc hẹn / bình chọn / ghi chú / hồ sơ (G019, G025, G011a):** không đổi với thành viên có quyền; hiển thị đúng khi không có quyền (BR-05).
- **R9 Đồng bộ hội thoại (G031):** bấm Đồng bộ lại → chỉ bổ sung phần thiếu, không đụng ẩn / ghim / đã đọc (BR05); không trùng với backfill của CR.
- **R10 Rời nhóm / giải tán (G008 BR11):** lịch sử vẫn xem được; ô nhập disable.
- **R11 Phân quyền Staff (G002):** quyền tài khoản không bị đổi bởi CR.
- **R12 Thu hồi ảnh / file (CR thu hồi):** viewer, đen trắng, nhãn trong chat không đổi; popup tin ghim là ngoại lệ không mở viewer.
- **R13 a11y popup:** phím Tab / Shift+Tab, Esc, focus khi mở / đóng, đọc nội dung dài.
- **R14 Mobile + Desktop:** cùng hành vi (AC-26 [3]).

## 9. Câu hỏi làm rõ cho BA

Nhãn: **CHẶN** = chưa viết được kỳ vọng cho nhóm case nêu; **MỘT PHẦN** = viết được phần suy ra từ spec, phần còn lại chờ; **KHÔNG CHẶN** = QA có cách xử lý tạm. Ưu tiên theo mức ảnh hưởng.

### Q-01 — Đây là đổi mô hình gating từ "Zalo quyết" sang "Gopany quyết"?   [CHẶN toàn bộ BR-01 … BR-03, §8 — Cao/BA + Dev]
- **Trích CR:** "xem được **toàn bộ** tin nhắn trong nhóm trước thời điểm tham gia, không giới hạn thời gian" (CR:49); "thành viên đã có quyền xem toàn bộ lịch sử vẫn tiếp tục xem được" khi tắt (CR:51); "bật lại … tất cả thành viên đang trong nhóm có quyền xem toàn bộ lịch sử" (CR:50); "Giữ nguyên … đồng bộ cài đặt với Zalo" (CR:29).
- **Spec hiện hành:** G026:62, :130, :225 "một phần lịch sử gần đây, phạm vi do **Zalo tự quyết**, Gopany **KHÔNG tự gate**, quan sát ~2 tuần".
- **Vì sao hỏi:** quyền theo từng thành viên, giữ khi tắt, mở khi bật lại là trạng thái của Gopany, không phải của Zalo. Nếu là Gopany gate thì G026 BR03 phải viết lại và case phải kiểm hai lớp (Zalo + Gopany). Nếu Zalo vẫn quyết một phần thì CR "toàn bộ" không thể đạt chỉ bằng toggle.
- **Đề xuất QA:** BA xác nhận bằng một câu: "Gopany quyết hiển thị, Zalo chỉ là nguồn dữ liệu" hay ngược lại; sửa G026 BR03. QA tạm viết case theo CR (Gopany quyết) nhưng chưa đóng.
- **Chốt của orchestrator (2026-10-30, sau xác nhận gate):** case có kết quả "xem toàn bộ" đánh trạng thái `Chờ Q-01`; không tính là đã có kỳ vọng được duyệt cho tới khi BA trả lời.

### Q-02 — "Thành viên" / "user" là ai: tài khoản Zalo liên kết hay nhân sự Gopany?   [CHẶN — Cao/BA]
- **Trích CR:** "thành viên mới", "A tham gia nhóm", "A mở hội thoại", "trưởng nhóm bật toggle", "User có quyền thêm thành viên mời A" (CR:103-110); AC-26 [3] "A truy cập hội thoại trên desktop/mobile" (CR:128); "phạm vi hội thoại mà user có quyền truy cập" (CR:22).
- **Spec hiện hành:** G026 "làm giống Zalo", chỉ trưởng nhóm chỉnh (G026:19, :26); G002:137 Staff thấy toàn bộ lịch sử tài khoản Zalo; G011:132 kho = toàn bộ lịch sử.
- **Vì sao hỏi:** nhiều nhân sự Gopany dùng chung 1 tài khoản Zalo (G002). Nếu "thành viên" là tài khoản Zalo (thành viên của nhóm Zalo), thì quyền xem lịch sử theo tài khoản, mọi Staff của tài khoản đó thấy như nhau. Nếu theo từng nhân sự Gopany thì cần thêm mốc "tham gia" cho từng Staff (G002 BR03 v1.2 đã nói Staff thấy toàn bộ). Ba loại ca khác hẳn: thêm tài khoản Zalo vào nhóm; thêm Staff vào tài khoản; thêm khách (người ngoài hệ thống) vào nhóm (khách không dùng Gopany, không có "xem lịch sử").
- **Đề xuất QA:** BA chỉ rõ chủ thể quyền và bảng chủ thể × tình huống 5.1. QA không viết case chủ thể cho tới khi có trả lời.
- **Chốt của orchestrator (2026-10-30, sau xác nhận gate):** viết case và tính độ phủ với giả định tạm **"thành viên = tài khoản Zalo liên kết"**; mọi con số độ phủ là **có điều kiện Q-02**, phải ghi rõ điều kiện này khi báo cáo, và rà lại nếu BA trả lời khác.

### Q-03 — Nguồn dữ liệu và giới hạn của "toàn bộ lịch sử không giới hạn thời gian"   [CHẶN data — Cao/Dev + BA]
- **Trích CR:** "toàn bộ … không giới hạn thời gian" (CR:49); "Bổ sung lịch sử còn thiếu" (CR:138); nội dung đính kèm hiển thị ở khung chat, tìm kiếm, kho (CR:27).
- **Spec hiện hành:** G031:118 kéo lazy; G031:203 OOS03 "Đồng bộ media/file cũ dung lượng lớn" = chưa làm; G031:226 OQ02 "Lấy được TỚI ĐÂU?" chờ dev; G026:225 Zalo trả ~2 tuần.
- **Vì sao hỏi:** nếu Zalo / hub không trả hết, "toàn bộ" không đạt; media cũ có thể chỉ có thumbnail, không có bản nguồn (liên quan CR thu hồi: "có thumbnail không đồng nghĩa bản nguồn còn tồn tại"). Case kỳ vọng khác nhau.
- **Đề xuất QA:** Dev nêu nguồn backfill, giới hạn thực tế, xử lý media thiếu; BA chốt kỳ vọng khi nguồn thiếu (cắt, báo, hay không hiển thị).

### Q-04 — Xác định "thời điểm tham gia" và tập thành viên bị ảnh hưởng (migration)   [CHẶN AC-27, §8 — Cao/Dev + BA]
- **Trích CR:** "A đã tham gia khi toggle = ON, nhưng không xem được tin cũ do lỗi" và "B tham gia khi toggle = OFF, sau đó trưởng nhóm đã bật rồi tắt" (CR:129); "Không mở tin cũ cho thành viên chưa từng thuộc diện" (CR:129); "thành viên đã được cấp quyền … khi tính năng được bật lại" (CR:137); rời nhóm / tham gia lại "kế thừa logic Zalo" (CR:35).
- **Spec hiện hành:** G008:485 OOS05 "Lịch sử thành viên (ai vào/rời lúc nào)" = Backlog; G026 không có lịch sử bật / tắt toggle.
- **Vì sao hỏi:** để khắc phục cho A, B (và không mở cho C) hệ thống phải biết toggle tại thời điểm họ vào và việc bật lại về sau. Spec không lưu dữ liệu đó. Cũng chưa rõ mốc khi người rời rồi tham gia lại (mốc lần đầu hay lần gần nhất) và khi quyền đã có rồi rời nhóm.
- **Đề xuất QA:** Dev nêu cách tái dựng tập thành viên bị ảnh hưởng và nguồn "thời điểm tham gia"; BA chốt mốc khi tham gia lại. Cần dữ liệu thật hoặc dữ liệu giả lập để QA dựng nhóm A / B / C.

### Q-05 — "Thời điểm" của tin ghim: tính theo lúc gửi tin gốc hay lúc ghim?   [CHẶN BR-06, AC-10 — Cao/BA]
- **Trích CR:** "tin ghim được gửi trước thời điểm tham gia" / "được gửi từ thời điểm tham gia" (CR:81-82, CR:112).
- **Spec hiện hành:** G014:418 (BR18): khu vực ghim không áp mốc; G014:648-649 (AC-BR22).
- **Vì sao hỏi:** tin gửi trước khi B vào nhưng được ghim **sau** khi B vào có thuộc "trước thời điểm tham gia" không (B không có quyền xem tin gốc). Popup hay điều hướng? Cùng câu hỏi cho ghim trước, bỏ ghim rồi ghim lại, thay thế ghim (UC-04).
- **Đề xuất QA:** BA chốt: so sánh theo thời điểm **gửi tin gốc** với mốc tham gia (QA đoán theo CR:43, "không có quyền xem tin nhắn trước thời điểm tham gia"). Chờ xác nhận.

### Q-06 — Nhắc hẹn, bình chọn, ghi chú, hồ sơ tạo trước mốc: click / mở ra đâu?   [MỘT PHẦN — Cao/BA]
- **Trích CR:** "vẫn xem được: nhắc hẹn, bình chọn, ghi chú nội bộ, hồ sơ khách hàng. Xem các mục này không mở thêm quyền truy cập các tin nhắn cũ" (CR:53); "không mở thêm các tin cũ khác trong chat, tìm kiếm và kho" (CR:126).
- **Spec hiện hành:** G019:58, :118 (BR07) click nhắc hẹn → mở hội thoại và **nhảy tới nhắc hẹn trong hội thoại**; G025: bình chọn là Zalo-native trong nhóm; G011a:114 (BR03) ghi chú theo quyền xem hội thoại.
- **Vì sao hỏi:** CR chỉ chặn điều hướng cho **tin ghim** (có popup). Với nhắc hẹn / bình chọn tạo trước mốc, click có nhảy tới tin gốc trong chat không (vi phạm "không mở tin cũ")? Cũng chưa nêu cho: trả lời trích dẫn (reply) trỏ tới tin trước mốc, @mention, tin chuyển tiếp, tin hệ thống, kết quả tìm kiếm hợp nhất tên nhóm.
- **Đề xuất QA:** BA liệt kê mọi điểm "nhảy tới tin" mà thành viên không có quyền có thể chạm và kết quả (popup / chặn / hiển thị tối thiểu).

### Q-07 — "Logic hiện tại" của điều hướng + highlight: G014 và G036 đang mâu thuẫn   [MỘT PHẦN — Cao/BA]
- **Trích CR:** "điều hướng đến đúng tin và highlight theo logic hiện tại" (CR:54, CR:59, CR:80); "Không thay đổi bố cục … tin ghim tại màn hội thoại và danh sách tin đã ghim" (CR:33).
- **Spec hiện hành:** G014:710 (OOS01) nhảy tới vị trí tin gốc = Backlog; G036:237, :111, :159, :292 bấm ghim = nhảy tới + tô sáng vài giây + bảng đóng.
- **Vì sao hỏi:** QA lấy G036 (2026-10-09, mới hơn) làm "logic hiện tại". Cần BA xác nhận và cập nhật G014. Popup mới phải áp ở **cả** thanh ghim (1 ghim), `+N ghim`, bảng danh sách ghim; hay chỉ một chỗ? Bàn phím Enter / Space trên dòng ghim (G036:239) sẽ mở popup hay nhảy?
- **Đề xuất QA:** theo G036; áp popup ở mọi điểm click ghim cho tới khi BA chốt khác.

### Q-08 — Nhãn / hiển thị tin thu hồi, tin xóa trong popup   [MỘT PHẦN — Trung bình/BA]
- **Trích CR:** "giữ trạng thái hiển thị tương ứng với tin trong đoạn chat. Thumbnail ảnh thu hồi hiển thị đen trắng và nhãn trạng thái hiện tại" (CR:55, CR:92, CR:123).
- **Spec hiện hành:** G014:414 (BR14) nhãn *"Đã thu hồi"* / *"Đã xóa"* kèm nội dung gốc rút gọn; CR thu hồi ảnh/file: ảnh đen trắng + *"Tin nhắn đã thu hồi"*, nhưng viewer **cho mở** trong chat.
- **Còn mở:** nhãn chính xác trong popup (chuỗi nào, vị trí); tin xóa "chỉ phía tôi" có hiện nội dung không; video / tệp thu hồi; media nguồn thiếu (Q-03) thì thumbnail lấy đâu; popup mở viewer bị chặn dù ảnh thu hồi trong chat được mở (đã ghi, không mâu thuẫn vì khác bề mặt).
- **Đề xuất QA:** BA cho bảng trạng thái (bình thường, thu hồi, xóa) × loại tin (text, ảnh, video, tệp) → hiển thị trong popup.

### Q-09 — Tương tác với mốc xóa lịch sử (G024)   [MỘT PHẦN — Trung bình/BA]
- **Trích CR:** "Giữ nguyên … xóa lịch sử trò chuyện" (CR:29).
- **Spec hiện hành:** G024:72 mọi tin ≤ mốc xóa không hiện với người đó ở mọi điểm; G024:243 ghim ≤ mốc chỉ ẩn khỏi "Tin đã ghim" của người xóa.
- **Còn mở:** thành viên đã xóa lịch sử rồi được mở quyền (bật lại / migration): tin ≤ mốc xóa có hiện lại không (QA đoán: không, giữ nguyên G024); popup ghim cho tin ≤ mốc xóa; hai mốc (xóa, tham gia) cùng áp dụng, mốc nào thắng.
- **Đề xuất QA:** BA xác nhận "mốc xóa luôn thắng"; case chéo G024 × CR.

### Q-10 — Duyệt: thời điểm "được duyệt" và các biên   [MỘT PHẦN — Trung bình/BA]
- **Trích CR:** "căn cứ trạng thái toggle … tại thời điểm được duyệt vào nhóm, không lấy trạng thái lúc gửi yêu cầu" (CR:52); AC-07 / AC-08 / AC-09 [3][4].
- **Còn mở:** "thời điểm được duyệt" = lúc trưởng nhóm bấm Duyệt hay lúc Zalo xác nhận vào nhóm; toggle đổi đúng lúc bấm Duyệt (race); yêu cầu bị từ chối rồi gửi lại; duyệt hàng loạt; mốc xem tin từ thời điểm được duyệt hay từ lúc gửi yêu cầu khi OFF (AC-07 [2] nói "từ thời điểm được duyệt").
- **Đề xuất QA:** theo CR (mốc = lúc được duyệt); case biên và đồng thời để exploratory.

### Q-11 — Toggle đổi từ app Zalo (không qua Gopany) và lỗi đẩy toggle   [CHẶN case Zalo ↔ Gopany — Cao/Dev + BA]
- **Spec hiện hành:** G026:112-113 (E02) lưu thất bại / DISCONNECTED → hoàn tác toggle; G026:136 (BR07). Spec đã đọc không nêu Gopany nhận biết thế nào khi trưởng nhóm đổi toggle trên app Zalo.
- **Còn mở:** quyền xem cấp ngay khi UI bật hay khi Zalo xác nhận; trưởng nhóm đổi trên app Zalo → Gopany cập nhật khi nào và có áp BR-02 / BR-03 không; hoàn tác toggle thì quyền đã cấp ở Gopany có thu hồi không (BR-03 nói không thu hồi).
- **Đề xuất QA:** Dev và BA chốt sự kiện đổi toggle nào kích hoạt cấp quyền. Chưa viết kỳ vọng cho nhánh lỗi / ngoài Gopany.

### Q-12 — Độ trễ và trạng thái đang tải sau khi mở quyền   [CHẶN ngưỡng — Trung bình/BA + Dev]
- **Trích CR:** "Tin hiển thị đúng thứ tự … không trùng tin" (CR:125); "trạng thái tải và xử lý lỗi kết nối" giữ nguyên (CR:29); "không xảy ra tình trạng xem được tin trong chat nhưng không tìm thấy" (CR:60).
- **Spec hiện hành:** G017:289 tin mới cần "một khoảng rất ngắn" mới tìm được; G036:159 (BR26) tải tin cũ khi còn cách đầu ~3 màn hình; G031:84-87 lazy.
- **Còn mở:** sau khi bật lại, bao lâu A thấy tin cũ, tìm được, kho cập nhật; trong lúc chờ, A thấy gì (rỗng, đang tải, thiếu một phần); nhóm lịch sử rất lớn.
- **Đề xuất QA:** BA / Dev chốt ngưỡng (≤ N giây hoặc "khi tải xong"); nếu không QA assert theo "hội tụ trong khoảng chờ tối đa X" và ghi giới hạn.

### Q-13 — BR-13: chi tiết "không coi lịch sử cũ là tin mới"   [MỘT PHẦN — Trung bình/BA]
- **Trích CR:** CR:61; AC-25 "Không có tin nhắn mới phát sinh trong lúc thay đổi cài đặt" (CR:127).
- **Còn mở:** nếu có tin mới thật trong lúc backfill, thứ tự và chưa đọc đúng không; tin cũ chèn vào **trước** vị trí "đã đọc" / vị trí đang xem; thông báo đẩy desktop và mobile; sắp xếp danh sách theo tin cuối thật (G031:125 BR09); trường hợp hội thoại đang Ẩn (G024 BR08) hoặc tắt thông báo (G028).
- **Đề xuất QA:** theo tiền lệ G031 BR09 / BR10; thêm case có tin mới xen kẽ.

### Q-14 — Chuỗi, hành vi "kế thừa logic hiện tại" trong popup, mobile   [KHÔNG CHẶN — Thấp/BA]
- **Trích CR:** "Phản hồi sao chép thành công/thất bại kế thừa logic hiện tại" (CR:57); "Tên kế thừa quy tắc hiển thị người gửi hiện tại" (CR:91); "Popup hiển thị giữa màn hình, có lớp phủ" (CR:86); đóng bằng Esc (CR:97).
- **Còn mở:** chuỗi toast copy; tên người gửi dùng tên gợi nhớ (G032) hay tên Zalo, người đã rời nhóm; mobile không có Esc: nút Back / vuốt xuống? bố cục popup trên mobile có khác không (phiếu chỉ có wireframe chữ, không có hình); điều gì xảy ra nếu tin ghim bị bỏ ghim / thu hồi trong lúc popup đang mở (G014:409 BR09 realtime).
- **Đề xuất QA:** BA / design cho ảnh giao diện mobile + danh sách chuỗi; QA tạm dò hành vi hiện tại của app.

### Q-15 — Migration: job, idempotent, dedupe, rollback   [CHẶN case migration — Cao/Dev]
- **Trích CR:** "hoàn tất xử lý dữ liệu cũ" (CR:129); "không tạo trùng tin" (CR:138); "Không tự bật tính năng khi triển khai" (CR:135).
- **Còn mở:** job chạy lúc nào, bao lâu, người dùng thấy gì trước khi xong; chạy lại có an toàn (idempotent); khóa dedupe là gì (id tin Zalo?); giữ trạng thái tin (thu hồi, xóa, sửa) và thứ tự; kế hoạch rollback nếu cấp nhầm quyền (data-integrity hard gate); cập nhật sổ tra cứu (G017:542) và kho đi cùng hay sau.
- **Đề xuất QA:** Dev cung cấp mô tả job + cách kiểm (số tin trước / sau, hash). QA dựng dữ liệu A / B / C (§7).

### Q-16 — Biên thời điểm tham gia   [KHÔNG CHẶN — Thấp/Dev]
- Tin gửi cùng giây / sát thời điểm tham gia thuộc phía nào; đồng hồ Zalo hay Gopany làm chuẩn; múi giờ; độ chính xác mốc (giây hay mili giây). QA tạm dò bằng case biên và ghi hành vi quan sát vào kết quả khám phá.

**Tổng: 16 câu.** CHẶN việc viết kỳ vọng (toàn bộ hoặc một phần nhóm case): **Q-01, Q-02, Q-03, Q-04, Q-05, Q-11, Q-12, Q-15**. MỘT PHẦN: Q-06, Q-07, Q-08, Q-09, Q-10, Q-13. KHÔNG CHẶN: Q-14, Q-16.

**Chốt của orchestrator về mâu thuẫn §9 / §10 (Q-01, Q-02):** Q-01 và Q-02 được ghi CHẶN ở trên, còn §10 liệt kê một số nhóm "viết được ngay". Hai điều này không loại trừ nhau: viết case vẫn được, nhưng case có kết quả "xem toàn bộ" mang trạng thái `Chờ Q-01`, và độ phủ báo cáo là có điều kiện Q-02 (giả định tạm thành viên = tài khoản Zalo liên kết).

## 10. Viết được ngay (không chờ BA)

- **Popup tin ghim (BR-07 … BR-10, AC-12 … AC-22):** nội dung, cuộn, copy theo loại tin, click vào thumbnail / icon tệp không làm gì, đóng bằng 4 cách, giữ vị trí cuộn + nội dung đang soạn, không kích hoạt màn sau (trừ nhãn thu hồi, chuỗi toast, mobile: Q-08, Q-14).
- **Kịch bản 5.1 theo CR** với giả định chủ thể = thành viên (A, B, C) khi đã có Q-02: 6 tình huống + AC-02 … AC-05 như state-transition.
- **Duyệt (AC-07, AC-08, AC-09)** theo CR; biên đồng thời để exploratory (Q-10).
- **BR-13 / AC-25** theo tiền lệ G031.
- Regression R1 … R14 (trừ ngưỡng thời gian).
- **Không viết:** kỳ vọng cho migration (AC-27), nguồn dữ liệu / media thiếu, ngưỡng độ trễ, toggle ngoài Gopany, chủ thể quyền (Q-01 … Q-04, Q-11, Q-12, Q-15).

## 11. Khuyến nghị cho qa-test-planner

1. **Thiết kế theo state-transition của quyền xem**, không theo từng AC rời: trạng thái {chưa có quyền, có quyền toàn bộ} × sự kiện {vào lúc ON, vào lúc OFF, bật, tắt, duyệt} → 6 tình huống 5.1 + chuỗi dài (nhiều lần bật / tắt).
2. **Đối chiếu âm tính xuyên bề mặt:** mỗi case "không có quyền" kiểm đủ khung chat, tìm kiếm trong hội thoại, tìm kiếm hợp nhất, kho (Ảnh / Video / Tài liệu / Liên kết), ghim, nhắc hẹn, bình chọn, ghi chú, link trực tiếp / API (security-test).
3. **Migration là nhóm riêng:** nhóm A / B / C, chạy trên môi trường trước / sau; kiểm không trùng tin, thứ tự, trạng thái, giữ nguyên toggle, không tự bật.
4. **Hai nền tảng:** desktop và mobile cho AC-26, popup, thông báo đẩy (BR-13).
5. **Automation regression:** `qa-e2e-playwright` cho chuỗi bật / tắt + vào nhóm + xem lịch sử + popup; `qa-api-test` cho kiểm quyền server và rò rỉ qua tìm kiếm / kho.
6. **Không dựa vào "~2 tuần":** con số quan sát 17/08 (G026:225) chỉ tham chiếu; kết quả mong đợi mới là "toàn bộ".
7. **Exit criteria** (config inline): AC coverage 100, pass rate blocking 100, open critical defects 0. Với CR này, thêm tiêu chí: không rò rỉ lịch sử cho thành viên không có quyền (0 lỗi), migration đối chiếu số tin 100%.

## 12. Kết quả intake (output block)

```yaml
status: high-risk-confirmed   # user (Hồng) xác nhận gate ngày 2026-10-30; trước đó high-risk-pending-confirmation
featureId: "CR-LICH-SU-NHOM"
lane: high-risk
flags: [data-integrity, security-test, cross-service-e2e, regression-scope, flaky-risk]
hardGatesTriggered: [data-integrity, security-test, cross-service-e2e]   # cross-service-e2e tạm, xác nhận theo Q-03
watch: [multi-tenant-isolation]   # nâng nếu migration chạy xuyên workspace
testDepth: "Happy/Edge/Error đủ BR/AC + exploratory + a11y + automation regression, confirm scope với user"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
reason: "CR đổi mô hình hiển thị lịch sử nhóm (G026 BR03 'Zalo quyết, Gopany không gate, ~2 tuần' sang 'toàn bộ, quyền theo từng thành viên, giữ khi tắt, bật lại mở cho tất cả'), kèm migration backfill. Hard gate: data-integrity (backfill, không trùng tin), security-test (không rò lịch sử cho thành viên không có quyền qua chat / tìm kiếm / kho / popup), cross-service-e2e (Zalo ↔ hub ↔ Gopany). 13 BR / 27 AC đủ AC-source."
nextAction:
  - "Gate high-risk đã được user xác nhận (2026-10-30), chọn tiếp Phase 2-3 ngay (shift-left): plan TP-CR-LICH-SU-NHOM.md, case CR-LICH-SU-NHOM.md (165 case); Phase 8 review 79/100, loop-back vòng 1"
  - "Ưu tiên BA: Q-01 (mô hình gating), Q-02 (chủ thể quyền), Q-03 (nguồn + giới hạn), Q-04 (mốc tham gia + tập bị ảnh hưởng), Q-05 (mốc của tin ghim), Q-15 (migration)"
  - "Case kết quả 'xem toàn bộ' đánh Chờ Q-01; độ phủ có điều kiện Q-02 (giả định tạm thành viên = tài khoản Zalo liên kết). Chưa viết kỳ vọng cho migration, nguồn dữ liệu, ngưỡng độ trễ, toggle từ app Zalo"
```

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-10-30 | QA (qa-intake-classifier) | Tạo intake lần đầu cho CR Lịch sử nhóm: xác nhận AC-source (13 BR, bảng 5.1 / 5.2, UI 6 element, 27 AC, §8 migration 4 dòng), baseline trước CR vs delta D1-D9, kết luận dấu hiệu đổi mô hình gating (G026 BR03 vs CR), bảng dẫn chiếu treo / lệch, spec bị chạm, flag + lane (high-risk; hard gate data-integrity, security-test, cross-service-e2e), regression R1-R14, 16 câu hỏi (Q-01…Q-16), khuyến nghị cho test planner. |
| 2026-10-30 | QA (theo yêu cầu orchestrator) | Hồng (QA) xác nhận gate high-risk, chọn tiếp Phase 2-3 (shift-left). Front matter: status `high-risk-pending-confirmation` → `high-risk-confirmed`, thêm `confirmedBy`, `confirmedAt`, cập nhật `phase` (plan TP-CR-LICH-SU-NHOM.md, 165 case, Phase 8 review 79/100 loop-back vòng 1). Thêm câu chốt của orchestrator cho Q-01 (case "xem toàn bộ" = `Chờ Q-01`) và Q-02 (giả định tạm thành viên = tài khoản Zalo liên kết, độ phủ có điều kiện Q-02) ở §9, kèm đoạn giải thích mâu thuẫn §9/§10. Cập nhật output block §12. Sửa dòng trích G014 AC-BR22 thành 648-649 theo reviewer; thêm G014:409 (BR09 realtime) vào baseline §2.1 và Q-14. Các mục khác giữ nguyên. |
