---
featureId: NR-XEM-TRUOC-FILE
caseCode: XTFL
title: "[Zalo Chat] Bổ sung xem trước file trong hội thoại"
sourceDoc: "tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại.md (New Request ZC-008, 19/11/2026, BA Nguyễn Thị Phương Thảo, Status Approved, Priority Medium, Outline updatedAt 2026-12-14; đọc đủ dòng 1-310, trích ZXT:<dòng>)"
specDependencies: "tailieu/G003 - Chat.md · tailieu/G011 - Panel Thông tin.md · tailieu/[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md · tailieu/[CRNR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh (1).md · tailieu/[Zalo chat] Điều chỉnh lại hành vi hiển thị khi click nút ESC trong khi ảnh đang mở.md · tailieu/[NR] [Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại.md · tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tăng giới hạn dung lượng tại popup Gửi tập tin.md"
uiReference: "— (NR không có ảnh / Figma; cột User Interface = —)"
createdBy: QA
createdAt: 2026-12-17
phase: "1 — intake & classification"
status: confirmed — Hồng chốt shift-left 17/12 (giữ high-risk, duyệt GA-01…GA-13; GA-14 của planner chưa duyệt)
lane: high-risk
---

# INTAKE — NR-XEM-TRUOC-FILE Xem trước file Word / Excel / PDF / ảnh-dạng-file ngay trong hội thoại

> Phase 1 (qa-intake-classifier), run /qa-orchestrator 17/12/2026 (dòng Z11 của `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`).
> **Quy ước trích dẫn:** `ZXT:<dòng>` = dòng trong file NR nguồn. `Z13:<dòng>` = CR "Tăng giới hạn dung lượng tại popup Gửi tập tin" (cùng thư mục outline-2026-12-17). `G003:`, `G011:` = file cùng mã trong `tailieu/`. `THUHOI:` = `[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md`. `TXA:` = `[CRNR] … trình xem ảnh (1).md`. `ESC:` = `[Zalo chat] Điều chỉnh lại hành vi hiển thị khi click nút ESC…md`. `NRDS:` = NR "Hiển thị người gửi và tên file trên danh sách hội thoại". Tên file tiếng Việt có thể khác chuẩn Unicode, tra bằng glob.
> **Quy ước project (theo brief):** không có FEAT spine / `.project-config.yml` → config inline; web desktop; automation chưa cấu hình (Phase 4/5 bỏ qua); không tick FEAT §4.4. Tài liệu là bản duy nhất và hiện hành; spec khác chưa phản ánh NR hoặc lệch nhau = spec chưa cập nhật → câu hỏi BA. NR **có đánh mã sẵn** (NR-01, BR-01…BR-39, AC-01…AC-48, TOAST-01/02) nên dùng nguyên mã tài liệu; chỉ gán mã cho phần chưa có mã (bảng/UI) ở §2.2.

## 1. Nguồn và AC-source (B1)

- **AC-source = NR**: §4 NR-01 (ZXT:66), §7 Business Rules BR-01…BR-39 (ZXT:196-234), §9 Acceptance Criteria AC-01…AC-48 dạng Given/When/Then (ZXT:255-302), bổ trợ §5 UI Specification (ZXT:74-142), §6 Bảng quy tắc (ZXT:148-188), §8 Toast (ZXT:244-245). Đủ để suy ra kỳ vọng. **Không `blocked-no-ac`.**
- Status **Approved**; ID ZC-008; Change Log trống (ZXT:308-310). Không ảnh UI / Figma.
- **Phạm vi In (ZXT:25-32):** màn Hội thoại **web máy tính**, hội thoại cá nhân + nhóm, mọi TK Zalo đang liên kết mà user xem được theo phân quyền. Đổi hành vi click thẻ file đủ điều kiện (tải → mở Trình xem file); tooltip "Nhấn để xem trước" + trạng thái đang tải ở thẻ; Trình xem file; xem trước Word `.doc/.docx`, Excel `.xls/.xlsx`, PDF `.pdf`, ảnh dạng file `.jpg/.jpeg/.png`.
- **Out of Scope (ZXT:38-46) → KHÔNG viết case xem trước, chỉ viết case phủ định/regression khi NR có nêu hành vi giữ nguyên:** ảnh `.gif/.webp/.heic`…; `.ppt/.pptx/.txt/.zip/.rar`, video, audio…; xem trước tại Tài liệu của Panel Thông tin, popup tin ghim, trích dẫn, dòng tin danh sách hội thoại, kết quả tìm kiếm; sửa/in/chia sẻ file; tìm trong file; chuyển qua lại giữa file; xoay ảnh; app mobile; lưu lịch sử xem.
- **Giữ nguyên (ZXT:34):** gửi/hiển thị/tải tin file, toast tải file, giới hạn gửi 5 MB, thu hồi/xóa (G003), phân quyền/phân công (G002, G003), xem lịch sử khi TK mất kết nối (G010), đồng bộ khi nối lại (G006, G031), hiển thị người gửi (NRDS), zoom scroll/double click/kéo ảnh của trình xem ảnh — chỉ verify phần thay đổi.

## 2. Trục truy vết

### 2.1 Bảng yêu cầu (mã của tài liệu)

| Mã | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| NR-01 | Xem trước file | Hover thẻ file đủ điều kiện → tooltip; click vùng thẻ → mở Trình xem file (không tải); click icon Tải xuống → tải + TOAST-01; nội dung theo loại file (Word/Excel qua bộ xem Microsoft; PDF qua PDF.js; ảnh qua trình duyệt); thanh thông tin file; file không đủ điều kiện giữ hành vi tải | ZXT:66 |
| BR-01…BR-03 | Phạm vi | Chỉ thẻ file trong khung chat; mọi nguồn tin file (khách, nhóm, user gửi, TK gửi từ app Zalo, chuyển tiếp); tin thu hồi/xóa vẫn xem trước được | ZXT:196-198 |
| BR-04 | Tin cũ | Tin gửi trước triển khai xét như tin mới; không lấy được file → TOAST-02 + tự tải | ZXT:199 |
| BR-05 | Quyền | Kiểm quyền như khi tải file, không thêm quyền mới; hội thoại nhóm chỉ-đọc (T1 rời/bị xóa/giải tán) vẫn xem trước | ZXT:200 |
| BR-06…BR-08 | Điều kiện / dung lượng | Xác định trước khi hover, theo đuôi + dung lượng + trạng thái tin, không thử mở bộ xem, không xét hạn link; Word/PDF/ảnh ≤ 10 MB, Excel ≤ 5 MB; tin không dung lượng → tải | ZXT:201-203 |
| BR-09…BR-14 | Mở / lấy file | Lấy file trước khi mở; không lấy được (link hết hạn / không còn trên Zalo / lỗi kết nối) → không mở + TOAST-02 + tự tải, không TOAST-01; chờ tối đa 15 giây; chỉ nhận click đầu; click file khác khi đang lấy → dừng file trước; chuyển hội thoại khi đang lấy → không mở | ZXT:204-209 |
| BR-15, BR-37 | Tải xuống | Icon Tải xuống (thẻ + Trình xem) tải file gốc + TOAST-01; không đổi điều kiện xem trước; kết quả như icon trên thẻ tại cùng thời điểm | ZXT:210, :232 |
| BR-16 | Chỉ xem | Không sửa/in/chia sẻ; không trả lời / chuyển tiếp / ghim / thu hồi / xóa tại Trình xem | ZXT:211 |
| BR-17…BR-19 | Đóng | Đóng không hủy trả lời/nội dung soạn/vị trí cuộn; nội dung tải xong sau khi đóng không tự mở lại; tải lại trang/Back → đóng; click thông báo trình duyệt → đóng + chuyển hội thoại | ZXT:212-214 |
| BR-20, BR-21 | Mở lại / thanh thông tin | Mỗi lần mở bắt đầu trang đầu / sheet mặc định / mức 1; avatar + tên người gửi lấy lúc mở và giữ khi đang mở | ZXT:215-216 |
| BR-22, BR-23 | Ctrl + cuộn / cuộn | Ctrl + cuộn chỉ đổi zoom nội dung (cả Excel đã chọn ô); cuộn trong Trình xem không cuộn hội thoại sau | ZXT:217-218 |
| BR-24…BR-26 | Bộ xem Microsoft | Hiển thị như file gốc; không hiện sửa/tải/in/chia sẻ, giao diện tiếng Việt; chỉ cấp link tạm 5 phút, không chứa tên file / người gửi, link mới mỗi lần mở, không cấp link gốc Zalo | ZXT:219-221 |
| BR-27 | PDF / ảnh | Lấy theo quyền, hiển thị trên trình duyệt, không gửi ra ngoài | ZXT:222 |
| BR-28…BR-32 | Zoom | Mức 1 PDF / ảnh (vừa vùng, giữ tỷ lệ, ảnh không lớn hơn gốc); 8 mức 0,5→4; icon disable ở 0,5 / 4; đổi kích thước cửa sổ giữ mức, tính lại mức 1 | ZXT:223-227 |
| BR-33…BR-35 | Lỗi | Word/Excel: thông báo lỗi của bộ xem; PDF/ảnh: trạng thái lỗi 5.6; không toast; Tải xuống + Đóng vẫn dùng; mất kết nối khi đang mở không tự đóng | ZXT:228-230 |
| BR-36, BR-38, BR-39 | Thay đổi khi đang mở | Thu hồi/xóa tin, mất quyền, gỡ phân công, TK mất kết nối/hủy liên kết → giữ nguyên, không đóng, không toast; tin mới không đóng; mở/xem/đóng không gửi lên Zalo, không đổi đọc/chưa đọc, không phân công, không đẩy lên đầu | ZXT:231, :233-234 |
| AC-01…AC-48 | Acceptance | 48 AC, ~125 nhánh [1]…[n] | ZXT:255-302 |
| TOAST-01, TOAST-02 | Toast | 01: tải file ("Đã bắt đầu tải file. Kiểm tra mục tải xuống của trình duyệt."); 02: không xem trước được ("Không thể xem trước file này. Đã bắt đầu tải file, kiểm tra mục tải xuống của trình duyệt.") | ZXT:244-245 |

**Độ phủ NR ← AC:** NR-01 có 48 AC. Mọi BR đều có ít nhất một AC hoặc nằm trong bảng quy tắc (xem §2.2 BR không có AC riêng).

### 2.2 Quy tắc không có mã BR / không có AC riêng — gán mã để Trace (planner/writer dùng đúng mã này)

| Mã gán | Nội dung | Dòng | AC phủ một phần? |
|---|---|---|---|
| T61-1…T61-4 | Bảng điều kiện xem trước: Word `.doc/.docx` ≤ 10 MB · Excel `.xls/.xlsx` ≤ 5 MB · PDF ≤ 10 MB · Ảnh `.jpg/.jpeg/.png` ≤ 10 MB; đuôi không phân biệt hoa/thường; tin Đã gửi/Đã nhận | ZXT:160-163, :150-156 | AC-01, 04, 05, 06 (chưa đủ `.doc`, `.xls`, `.jpeg`, `.PDF`/`.JPG`, tên nhiều dấu chấm) → nhóm A, Trace T61 + BR-06/07 |
| T62-1…T62-4 | Bảng xử lý khi click thẻ: (1) không đủ điều kiện → tải + TOAST-01; (2) Đang gửi/Lỗi gửi → giữ hành vi; (3) lấy được → icon đang tải rồi mở, không tab mới; (4) không lấy được → TOAST-02 + tự tải | ZXT:171-174 | AC-04, 07, 09, 03 |
| T63-1…T63-7 | Bảng thao tác zoom PDF × ảnh (icon, Ctrl+cuộn, cuộn thường, double click, Kính lúp, nội dung vượt vùng, tại giới hạn) | ZXT:182-188 | AC-24, 28, 29, 30, 33, 34 (còn thiếu ô PDF double click; ảnh Ctrl+cuộn; icon ảnh tâm vùng) |
| UI51-1…3 | Thẻ file: vùng thẻ (tooltip, con trỏ bàn tay) · icon loại file → icon đang tải · icon Tải xuống ("tooltip giữ như hiện tại", áp dụng mọi thẻ) | ZXT:80-82 | AC-01, 03, 08 |
| UI52-1…6 | Trình xem: vùng nội dung · avatar người gửi (không click được) · tên file (truncate + tooltip, không click được) · "Thông tin gửi" `{Tên} - {Thời gian} - {Dung lượng}` · icon Tải xuống (tooltip "Lưu về máy") · icon Đóng (tooltip "Đóng") | ZXT:94-99 | AC-13…18 |
| UI52-ESC | Cách đóng: icon Đóng đóng mọi loại; Esc đóng PDF/ảnh (kể cả đang tải / lỗi / đang nhập ô số trang), **không** đóng Word/Excel; click vùng trống không đóng | ZXT:86-90 | AC-19, 20 |
| UI53-1 | Bộ xem Microsoft: Word trang đầu (cuộn dọc); Excel sheet mặc định (chuyển sheet, cuộn, click ô, không sửa); tiếng Việt; không hiện sửa/tải/in/chia sẻ; lỗi → thông báo của bộ xem, không toast | ZXT:107 | AC-23, 37 |
| UI54-1…7 | PDF: vùng trang (cuộn dọc, thanh cuộn ngang / Shift + cuộn, không kéo trang, bôi đen + copy, link mở tab mới, ô nhập liệu không nhập được, chuột phải menu trình duyệt) · nhãn "Trang" · ô số trang (nhập hợp lệ / không hợp lệ / blur) · "/ {Tổng}" · Thu nhỏ · Kính lúp ("Đặt lại thu phóng") · Phóng to | ZXT:115-121 | AC-24…32 |
| UI54-NOTE | PDF: icon đang tải ở giữa đến khi trang 1 hiện; nền tối; thanh công cụ nổi giữa cạnh dưới, chỉ hiện sau trang 1 và luôn hiện khi cuộn; khung trang trống khi trang chưa tải | ZXT:111 | AC-03, 32 |
| UI55-1…4 | Ảnh dạng file: ảnh (theo chiều file gốc, cuộn chuột trên ảnh zoom tại con trỏ, ngoài ảnh không đổi, double click 1↔1,5, kéo khi vượt vùng, chuột phải menu trình duyệt) · Thu nhỏ · Kính lúp · Phóng to; toolbar nổi giữa cạnh dưới, chỉ hiện sau khi ảnh hiển thị | ZXT:125, :129-132 | AC-33, 34, 35 |
| UI56-1…3 | Trạng thái lỗi PDF/ảnh: icon lỗi · tiêu đề "Không thể xem trước file này" · mô tả "File có thể bị lỗi hoặc không đúng định dạng. Vui lòng tải xuống để kiểm tra."; toolbar ẩn, thanh thông tin giữ, không hỏi mật khẩu | ZXT:136-142 | AC-38, 39 |
| OOS-NEG | Phủ định phạm vi: hover/click file `.pptx/.webp/…` không tooltip; vị trí ngoài phạm vi giữ hành vi (Panel Tài liệu, ghim, trích dẫn, danh sách, tìm kiếm) | ZXT:38-46, :196 | AC-01, 04, 42 (còn thiếu kết quả tìm kiếm) |

**Quy tắc có trong BR / bảng nhưng không có AC riêng → nhóm A** (theo quy ước Hồng chốt 20/11): BR-16 (không có thao tác tin nhắn tại Trình xem), BR-23 (cuộn không cuộn nền), BR-24/25 (nội dung bộ xem Microsoft, tiếng Việt), BR-26 (link tạm — AC-48 chỉ nêu hết hạn), BR-27 (không gửi file ra ngoài — kiểm bằng giám sát mạng), BR-28/29/30 (mức 1, 8 mức), BR-31 (icon disable/enable), BR-32 (đổi kích thước — AC-36 chỉ PDF mức 2 / ảnh mức 1), BR-33/35 (Word/Excel lỗi; mất kết nối với Word/Excel — AC-39 chỉ PDF), BR-36 (mất quyền, gỡ phân công), BR-37, BR-12 (click liên tục khi đang lấy file), BR-13, BR-18/19, BR-21 (avatar/tên Zalo đổi khi đang mở — AC-16 chỉ tên gợi nhớ).

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `security-test` | **Có — châm hard gate** | NR đưa vào **lối truy cập file mới**: link tạm cho **bộ xem Microsoft** (dịch vụ bên thứ ba lấy file hợp đồng / báo giá / chứng từ của khách) — ZXT:221 BR-26, :58 — hết hiệu lực 5 phút, không chứa tên file / người gửi, mỗi lần mở link mới, không lộ link gốc Zalo. Quyền xem trước "như quyền tải" (BR-05, ZXT:200) nhưng link tạm là **token truy cập không đi qua phiên user** (suy ra: Microsoft không có cookie của user) → là một auth flow mới cần test rò rỉ (link dùng lại sau 5 phút, link của file khác, link không gắn workspace, đoán link, hội thoại bị mất quyền). PDF / ảnh: xác nhận không gửi ra ngoài (BR-27). Quyền theo hội thoại / phân công / chỉ-đọc cũng là điều kiện đúng-sai (AC-43, 44, 45) |
| `cross-service-e2e` | **Có — châm hard gate** | Chuỗi Gopany ↔ Zalo (lấy file, link hết hạn / không còn trên Zalo) ↔ **Microsoft Office viewer** (nhúng) ↔ PDF.js trên trình duyệt. Hành vi xem Word/Excel phụ thuộc dịch vụ ngoài (ZXT:103 "Microsoft có thể thay đổi không báo trước"); chỉ kiểm được bằng E2E thật với tin file thật từ Zalo |
| `regression-scope` | **Có** | Đổi hành vi **click thẻ file** (tải → mở viewer) trên luồng chat đã ship; chung với tải file / TOAST-01, thu hồi/xóa file (THUHOI:116-123), giới hạn gửi file (G003:300), trình xem ảnh (TXA), Panel Tài liệu (G011:74), danh sách hội thoại (NRDS:35), đọc/chưa đọc / thứ tự danh sách (BR-39) |
| `flaky-risk` | **Có** | Chờ lấy file 15 giây (BR-11), icon đang tải, link 5 phút (BR-26), PDF tải dần theo trang (AC-32), mất kết nối khi đang mở (AC-39), tooltip theo hover, Microsoft viewer tải bất đồng bộ, click liên tục 3 lần (AC-11) |
| `data-integrity` | Không | Không tiền / tồn / số dư / migration. Mở / xem / đóng không đổi dữ liệu hội thoại (BR-39 → kiểm trong regression, không flag riêng) |
| `multi-tenant-isolation` | Không (kiểm trong security) | NR không đặt cô lập tenant làm điều kiện đúng-sai riêng; ca link tạm không truy cập chéo workspace nằm trong `security-test` |
| `no-ac-source` | Không | §1 |

Số flag (ngoài `no-ac-source`): **4** (`security-test`, `cross-service-e2e`, `regression-scope`, `flaky-risk`) → **high-risk theo đếm (≥ 4)**. Hard gate: **2** — `security-test` (link tạm cho bên thứ ba, ZXT:221) và `cross-service-e2e` (Gopany ↔ Zalo ↔ Microsoft).

> **Lưu ý cho Hồng (tính chất phán đoán):** nếu coi link tạm 5 phút chỉ là chi tiết kỹ thuật của "tải file", `security-test` chỉ còn là flag (như DTNH, nơi quyền giữ nguyên). Ở đây NR **thêm kênh truy cập mới ra bên thứ ba** nên intake xếp là hard gate. Lane vẫn high-risk dù chỉ còn `cross-service-e2e` hoặc chỉ còn đếm flag.

**Gate high-risk:** `status: high-risk-pending-confirmation` — parent dừng, xin Hồng xác nhận scope trước Phase 2.

**Test depth:** Happy / Edge / Error phủ đủ NR-01 + BR-01…BR-39 + AC-01…AC-48 + bảng T61/T62/T63 + UI §5 + **exploratory + a11y + automation regression** (automation: chỉ lập danh sách ứng viên, hạ tầng chưa có).

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC-01…AC-48 (nhóm A) |
| `system` | Stateful: thẻ file → đang lấy → Trình xem → đóng; zoom / trang | Decision table điều kiện xem trước (đuôi × dung lượng × trạng thái tin × lấy được file); state-transition Trình xem (mở / đang tải / lỗi / đóng); mức zoom 8 mức × icon enable/disable |
| `e2e` | `cross-service-e2e` | Tin file thật từ Zalo (khách, nhóm, app Zalo của T1, chuyển tiếp) → Word/Excel qua Microsoft viewer; link hết hạn / file không còn trên Zalo; TK mất kết nối |
| `regression` | `regression-scope` + high-risk | Tải file từ thẻ (TOAST-01), file thu hồi/xóa, trình xem ảnh, tin ảnh gửi qua mục ảnh, Panel Tài liệu / ghim / trích dẫn / danh sách / tìm kiếm, đọc-chưa đọc, thứ tự danh sách, Esc thoát đoạn chat |
| `exploratory` | high-risk + `flaky-risk` | Click liên tục nhanh, đổi hội thoại giữa lúc lấy file, đóng khi đang tải, nhiều tab, đổi kích thước cửa sổ khi zoom, file lạ (tên dài / nhiều dấu chấm / emoji), PDF 300 trang, ảnh rất lớn |
| `a11y` | UI mới có overlay + hover | Focus vào / trả focus khi mở / đóng, Esc, Tab trong Trình xem, nhãn icon, tooltip; tương phản trên nền tối (Q-12) |
| `security-test` (black-box) | Flag + gate | Ma trận vai × quyền × loại hội thoại; link tạm (hết hạn 5 phút, link mới mỗi lần, không chứa tên file / người gửi, không dùng lại); PDF/ảnh không phát sinh request ra bên ngoài (giám sát mạng); mất quyền khi đang mở / trước click |
| `perf-smoke` | `flaky-risk` do async | Mở file ở mốc 10 MB / 5 MB, PDF 300 trang, ngưỡng 15 giây — chỉ smoke, không đo tải |

Unit / integration / contract (tạo link tạm, gọi Zalo, PDF.js nội bộ) thuộc dev, QA không lặp lại.

**Skill qa-* gợi ý:** `qa-test-design` (decision table điều kiện xem trước, state-transition Trình xem, boundary 10/5 MB + mức zoom 0,5/4 + số trang), `qa-test-types`, `qa-e2e-playwright` (hover tooltip, Ctrl+cuộn, kéo ảnh, axe cho a11y), `qa-api-test` (kiểm link tạm / quyền ở tầng API nếu Dev cung cấp), `qa-test-data` (bộ file F1…F33, nhóm / hội thoại riêng), `qa-defect`, `qa-exit-criteria`. **Không** `qa-testcase-mobile` (web desktop).

## 4. Điểm vênh (Đ-xx)

| # | Điểm vênh | NR | Spec kia | Câu |
|---|---|---|---|---|
| Đ-01 | **Giới hạn gửi file.** NR nói giữ nguyên "giới hạn gửi file 5 MB" | ZXT:34 | CR Tăng dung lượng (Approved, updatedAt 16/12, **sau** NR 14/12) nới lên **25 MB/tệp, 30 MB/lần** (Z13:21, :41, :63); G003:300 còn 5 MB/file. Ngưỡng xem trước 10 / 5 MB nay có thể gặp trên tin file do chính Gopany gửi | Q-16 |
| Đ-02 | **Esc.** Esc đóng Trình xem PDF / ảnh, không đóng Word / Excel | ZXT:89 | Hành vi hiện tại: Esc khi lightbox ảnh đóng = **thoát đoạn chat về danh sách** (ESC:7, :27 "khi không có lightbox đang mở giữ theo logic hiện tại"). Với Word / Excel Trình xem không đóng — Esc có thoát đoạn chat không? | Q-02 → GA-02 |
| Đ-03 | **Đóng bằng click vùng ngoài.** Trình xem file: click vùng trống **không** đóng | ZXT:90 | Trình xem ảnh: click vùng tối **đóng** (TXA:21, :48, :94); trình xem ảnh không có phím tắt (TXA:39) trong khi Trình xem file có Esc. Hai trình xem cho hai kiểu hành vi khác nhau — **không phải mâu thuẫn** (NR tách riêng), ghi để case regression không nhầm | — (ghi nhận) |
| Đ-04 | **Kéo ảnh phóng to.** Trình xem file: thả chuột → ảnh **giữ vị trí vừa kéo** | ZXT:187, :288 | Trình xem ảnh: kéo "cả ảnh trong vùng tối" thả → ảnh **trở về vị trí cũ** (TXA:97); kéo ảnh vượt vùng xem thì giữ vị trí (TXA:96). Phần "kéo ảnh phóng to vượt vùng" khớp; không mâu thuẫn | — |
| Đ-05 | **File thu hồi: click thẻ.** NR cho xem trước file thu hồi/xóa (BR-03) | ZXT:198, :295 | THUHOI mở lại **thao tác tải** cho file thu hồi, nói rõ "không bổ sung chức năng mở/xem trước nội dung file" (THUHOI:51), vùng tải xuống không bị vô hiệu hóa (THUHOI:121-122). NR này là bản **mới hơn** nên mở rộng; THUHOI:17 ("không cho tải") là hiện trạng đã bị CR đó đổi | Q-06 (thu hồi + mất nguồn) |
| Đ-06 | **Lỗi tải sau khi xem trước thất bại.** NR: tự tải theo "logic tải hiện tại", không toast TOAST-01 | ZXT:205, :174 | THUHOI:172, :174, :220, :221 có toast lỗi riêng ("File không còn khả dụng để tải xuống", "Không thể tải file. Vui lòng thử lại.") — nếu tự tải cũng lỗi sẽ chồng với TOAST-02 | Q-07 → GA-04 |
| Đ-07 | **Tên người gửi / avatar.** NR dùng "người gửi đang hiển thị" | ZXT:95, :97 | NRDS (người gửi trên danh sách) có quy tắc tên người gửi riêng (rút gọn 20 ký tự…); Trình xem hiển thị tên đầy đủ — chưa thấy NR nói mốc rút gọn | GA-13 (không áp dụng mốc 20 ký tự; truncate theo độ rộng, ZXT:96) |
| Đ-08 | **Nơi tạo "ảnh dạng file".** NR định nghĩa là ảnh gửi bằng chức năng gửi tệp **từ app Zalo** | ZXT:55 | Popup Gửi tập tin của Gopany chỉ chấp nhận `.PDF .DOC .DOCX .XLS .XLSX .PPT .PPTX .TXT .ZIP .RAR` (Z13:41) — **không có `.jpg/.png`** → ảnh dạng file chỉ có từ app Zalo hoặc khách. AC-13[3]/AC-40[2] "user A gửi từ Zalo Chat" chỉ dùng cho Word / Excel / PDF | §5 dữ liệu |

### 4A. Ảnh hưởng chéo (grep `tailieu/` + `wiki/qa/` — theo brief §3)

**A. Logic / spec cũ bị lật hoặc ảnh hưởng**

| # | Spec cũ | Nội dung cũ | NR-XEM-TRUOC-FILE | Xử lý |
|---|---|---|---|---|
| X1 | `tailieu/[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md`:17, :25, :51, :116-123 | File thu hồi: trước CR bị chặn tải; CR mở lại tải; "không bổ sung xem trước" | BR-03 / AC-41: file thu hồi / xóa vẫn **xem trước** được, thẻ giữ hiển thị thu hồi | Đ-05: NR mới hơn; case thu hồi dùng Trace BR-03 + THUHOI; cần dữ liệu file thu hồi còn nguồn / mất nguồn |
| X2 | `tailieu/G003 - Chat.md`:300, :268; `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tăng giới hạn dung lượng tại popup Gửi tập tin.md`:41, :63 | 5 MB/file → CR nâng 25 MB/file, 30 MB tổng | ZXT:34 viết "giữ 5 MB" | Đ-01 / Q-16: không đổi ngưỡng xem trước (10 / 5 MB). Dữ liệu test file 10-25 MB có thể tạo từ Gopany sau khi CR triển khai |
| X3 | `tailieu/[Zalo chat] Điều chỉnh lại hành vi hiển thị khi click nút ESC trong khi ảnh đang mở.md`:7, :11, :27 | Esc khi lightbox mở chỉ đóng lightbox, không thoát đoạn chat; khi không có lightbox thì "logic hiện tại" (thoát về danh sách) | AC-19[2][3] Esc đóng Trình xem; AC-19[4][5] Esc **không** đóng Word / Excel | Đ-02 / Q-02: case "Esc không thoát đoạn chat" cho PDF/ảnh viết được (Nhóm A); Word/Excel ghi GA-02 |
| X4 | `tailieu/[CRNR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh (1).md`:20, :53, :63, :71, :85, :96-97 | Mức zoom 0,5→4; cuộn lên = phóng to; double click 1↔1,5; không cuộn nền; kéo ảnh phóng to | NR dùng lại **cùng bộ mức**, cùng quy tắc ảnh dạng file (ZXT:178, :129, :185) | Không đổi; regression: mức zoom và scroll của trình xem ảnh **thường** (tin ảnh) không bị ảnh hưởng. Case Trình xem file dùng Trace T63 / BR-30, không dẫn chiếu case TXA |
| X5 | `tailieu/[NR] [Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại.md`:35, :67 | Danh sách hội thoại không mở / tải file từ dòng tin; hiển thị tên file | BR-01 / AC-42[4]: click dòng tin file trên danh sách giữ hành vi hiện tại | Case phủ định XTFL; trùng ý NRDS:35 nhưng khác feature — không sao chép |
| X6 | `tailieu/G011 - Panel Thông tin.md`:74, :132, :189 | Mục Tài liệu = tóm tắt file đã gửi | BR-01 / AC-42[1]: Tài liệu của Panel không xem trước | Giữ nguyên hành vi click; case phủ định |
| X7 | `tailieu/[CR] Bổ sung các thao tác đối với ảnh đang được mở ra xem trong đoạn chat (1).md`:68 | Toast tải ảnh: "Đã bắt đầu tải ảnh…" | TOAST-01 dùng "Đã bắt đầu tải file…" cho file | Khác loại tin (ảnh vs file) — không mâu thuẫn; lưu ý không dùng nhầm khi assert |

**B. Q cũ được trả lời / thu hẹp:** không có Q cũ nào về xem trước file trong `wiki/qa/intake/` (grep "xem trước", "Trình xem file" chỉ khớp nội dung trình xem ảnh / ảnh dạng "dạng file" ở các test case khác). `NR-NGUOI-GUI-TEN-FILE` (`wiki/qa/features/NR-NGUOI-GUI-TEN-FILE/01-requirement-analysis.md`) ghi tin file trên danh sách "không mở/tải" — khớp BR-01.

**C. Case / plan hiện có bị ảnh hưởng (chỉ grep, không sửa)**

| File | Dòng | Ảnh hưởng |
|---|---|---|
| `wiki/qa/test-cases/CRNR-TRINH-XEM-ANH.md` | :10 (nguồn), :91, :181 (case Tải ảnh / thu hồi) | Không đổi — Trình xem file là overlay khác. Regression: tin ảnh gửi qua mục ảnh vẫn mở trình xem ảnh cũ; **ảnh dạng file** (`.jpg/.jpeg/.png` ≤ 10 MB) nay mở Trình xem file, `.webp/.gif` vẫn tải |
| `wiki/qa/test-cases/CR-CUM-ANH.md` | 50 dòng nhắc "Tải xuống / tải file / .zip" (vd :106-108) | Tải ảnh trong cụm ảnh giữ nguyên; không phải thẻ file. Không đổi |
| `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md` | :47, :85, :208 | Tin file trong hội thoại nhận avatar người đã xem; mở Trình xem file không đổi trạng thái đã xem / đọc (BR-39) — thêm một case XTFL đối chiếu, không sửa DXTG |
| `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md` / G036 `wiki/qa/features/G036/04-testcases.md` | (grep 6 chỗ "xem trước") | Chủ yếu preview danh sách hội thoại — khác khái niệm "xem trước file"; không ảnh hưởng |
| Run này: Z13 `CR-DUNG-LUONG-GUI-TEP` (feature DLGT) | — | Dữ liệu test tin file 10-25 MB phụ thuộc DLGT triển khai (Q-16); hai feature dùng chung bộ file mẫu — khai báo một chỗ ở plan XTFL, không để writer định nghĩa lại |

**Không bị ảnh hưởng (đã kiểm):** G002 / G006 / G010 / G031 (chỉ dẫn chiếu "giữ nguyên" — không rà sâu theo brief §3 "chỉ verify trong In Scope").

## 5. Môi trường và dữ liệu test cần có

- **Tài khoản & quyền:** Workspace **W1**; TK Zalo **T1** CONNECTED (+ T2 để thử ngắt kết nối / hủy liên kết); nhân sự **A** (xem được hội thoại), **E** (nhân sự khác, gửi tin file từ Zalo Chat), **B-không-quyền** (mất quyền xem / gỡ phân công), 2 phiên cùng hội thoại.
- **Hội thoại:** cá nhân T1 ↔ khách **B**; nhóm **N1** (thành viên C, D…), nhóm chỉ-đọc (T1 rời / bị xóa / giải tán), hội thoại với khách **C** (cho AC-12, AC-21); dùng hội thoại **riêng** cho XTFL (đừng lẫn với DXTG / DTNH).
- **Bộ file mẫu (khai báo một chỗ, writer không định nghĩa lại):** F1 PDF 2 MB; F5 `.docx`; F6 `.xlsx` 3 sheet; F7 `.png`; F8 PDF 9 MB; F10…F17 mốc 10 / 5 MB và vượt; F13 PDF 20 trang; F33 PDF 300 trang; F19-F21 PDF trang dọc / ngang / trang 2 lớn hơn; F22 PDF scan; F23 PDF có link; F32 PDF có form; F24 PNG nhỏ; F25-F27 Word / Excel hỏng / mật khẩu / vượt khả năng; F28-F31 PDF hỏng / đổi đuôi / mật khẩu / PNG 0 byte; file `.doc`, `.xls`, `.jpeg`, đuôi hoa `BAO_GIA.XLSX`, `.pptx`, `.webp`, `.txt`, tên có nhiều dấu chấm / rất dài / emoji.
- **Ảnh dạng file:** chỉ tạo từ **app Zalo** hoặc do khách gửi (Đ-08); không tạo được từ popup Gửi tập tin của Gopany.
- **Tin file đặc biệt cần Dev tạo / giả lập:** tin không có dung lượng (AC-04[4]); tin gửi trước thời điểm triển khai (AC-10); link file hết hạn; file không còn trên Zalo; lấy file chậm > 15 giây; TK T1 mất kết nối; tin Đang gửi / Lỗi gửi (Q-19).
- **Thời gian:** cần tin gửi hôm nay / hôm qua / trước đó (AC-14) — ngày hiện tại thay đổi, dùng tin tạo trong ngày chạy hoặc đổi giờ máy test.
- **Nền tảng:** web desktop (Chrome + 1 trình duyệt khác), có DevTools / proxy giám sát mạng (BR-26, BR-27), khả năng throttle / offline. Mobile ngoài phạm vi (ZXT:45).
- **Môi trường Microsoft:** bộ xem Microsoft phải **truy cập được link tạm từ internet** (Q-03).

## 6. Black-box được vs cần Dev hỗ trợ

| Nhóm | Black-box (Zalo thật, trình duyệt) | Cần Dev hỗ trợ |
|---|---|---|
| Thẻ file, tooltip, điều kiện xem trước, mốc dung lượng, đuôi hoa/thường | AC-01, 04, 05, 06, 07, 08 | Tin không dung lượng; tin Đang gửi / Lỗi gửi ổn định (AC-07) |
| Trình xem PDF / ảnh, zoom, điều hướng trang, lỗi file | AC-02…03, 24…36, 38 | — |
| Word / Excel qua Microsoft | AC-02, 23, 37 — nếu môi trường truy cập được từ internet | Môi trường public cho Microsoft (Q-03); lấy link tạm để kiểm hết hạn (AC-48, BR-26) |
| Không lấy được file | AC-09 [3] (offline), AC-09 [4] throttle | Link hết hạn [1], file không còn trên Zalo [2], giả lập chậm > 15 giây có kiểm soát [4]; tin gửi trước triển khai + link hết hạn (AC-10) |
| Thay đổi khi đang mở | AC-45 [1][2][3][4] (thu hồi, mất quyền, mất kết nối, hủy liên kết) | Hủy liên kết TK / gỡ phân công có kiểm soát |
| Quyền / bảo mật | UI theo vai; giám sát mạng cho BR-27 | Tầng API kiểm quyền (BR-05), mô tả link tạm (BR-26), log |

**Yêu cầu Dev (gom lại → Q-19):** (1) môi trường cho Microsoft truy cập (Q-03); (2) tạo link hết hạn / file không còn trên Zalo / lấy file chậm > 15 giây; (3) tạo tin không dung lượng; (4) giữ tin Đang gửi / Lỗi gửi; (5) tạo tin gửi trước triển khai; (6) cách lấy link tạm + kiểm TTL 5 phút; (7) hủy liên kết / gỡ phân công / thu quyền có kiểm soát. Thiếu mục nào → case tương ứng `Blocked`, không `Chờ`.

## 7. Regression cần canh

- **R1 Tải file từ thẻ** (icon Tải xuống + TOAST-01, tên file giữ nguyên) không đổi (BR-15).
- **R2 File không đủ điều kiện** (`.pptx`, `.txt`, `.zip`, `.webp`, > ngưỡng, không dung lượng) giữ hành vi tải + TOAST-01.
- **R3 Thu hồi / xóa file** hiển thị như cũ, nhãn thu hồi giữ nguyên (BR-03, THUHOI).
- **R4 Trình xem ảnh thường** (tin ảnh, cụm ảnh): mức zoom, scroll, double click, click vùng tối đóng, Esc — không đổi.
- **R5 Panel Tài liệu / ghim / trích dẫn / dòng danh sách / tìm kiếm** giữ hành vi click (BR-01).
- **R6 Đọc / chưa đọc, thứ tự danh sách, phân công, DXTG avatar người xem** không đổi sau mở / đóng (BR-39).
- **R7 Vị trí cuộn, nội dung đang soạn, trạng thái trả lời** giữ nguyên (BR-17).
- **R8 Esc khi không có Trình xem** giữ logic hiện tại (ESC:27).
- **R9 Gửi file** (giới hạn, định dạng) không đổi (ZXT:34, Z13).

## 8. Câu hỏi làm rõ (Q-xx)

Nhãn: **CHẶN** = chưa viết được kỳ vọng cho nhóm case → Expected `Chờ Q-nn` (hoặc GA nếu chặn toàn cục); **MỘT PHẦN** = viết được phần suy ra từ NR, phần còn lại `Chờ Q-nn`; **KHÔNG CHẶN** = QA có cách xử lý tạm (GA-nn); **CHẶN thực thi** = thiết kế được, chưa chạy được (case `Blocked`, không `Chờ`). **Không có Q chặn toàn cục.**

### Q-01 — "10 MB / 5 MB" quy đổi thế nào và thẻ file hiển thị dung lượng ra sao?   [MỘT PHẦN → GA-01 — BA + Dev]
- **Trích:** BR-07, ZXT:202; bảng ZXT:160-163; AC-06 mốc "đúng 10 MB / 5 MB" ZXT:260. NR không nói 1 MB = 1.048.576 hay 1.000.000 byte; thẻ file hiển thị dung lượng làm tròn thế nào (ZXT:54).
- **Hỏi:** (a) Mốc tính theo byte nhị phân (1 MB = 1024² byte) hay thập phân? (b) Tin có dung lượng hiển thị "10 MB" nhưng thực tế vượt mốc vài byte → xem trước hay tải?
- **Ảnh hưởng:** AC-06 [1][3][5][7] và [2][4][6][8] (biên). **QA tạm:** GA-01.

### Q-02 — Esc với Word / Excel: Trình xem không đóng, nhưng Esc có kích hoạt "thoát đoạn chat" hiện tại không?   [KHÔNG CHẶN → GA-02 — BA + Dev]
- **Trích:** ZXT:89 (Esc không đóng Word/Excel); AC-19[4][5] ZXT:273. ESC:7, :27: Esc khi không có lightbox thoát về danh sách "theo logic hiện tại".
- **Hỏi:** Khi Trình xem Word / Excel đang mở, Esc có làm user thoát khỏi đoạn chat (Trình xem biến mất cùng đoạn chat) không? Nếu focus đang ở trong khung bộ xem Microsoft thì Esc đi đâu?
- **QA tạm:** GA-02.

### Q-03 — Bộ xem Microsoft truy cập được link tạm trên môi trường test (`*.gopany.test`) không?   [CHẶN thực thi — Dev / DevOps]
- **Trích:** BR-26 ZXT:221: link trỏ về Zalo Chat, bên Microsoft phải gọi được link.
- **Hỏi:** Môi trường test có tên miền public (hoặc tunnel) để Microsoft tải file? Nếu không, mọi case Word / Excel hiển thị lỗi bộ xem, chỉ kiểm được vế "mở Trình xem + lỗi".
- **Ảnh hưởng:** AC-02[1][2], AC-05, AC-13[2][3], AC-23, AC-24[1][2], AC-44, UI53-1. Case thiết kế đủ, ghi `Blocked (Q-03)` khi chạy.

### Q-04 — Phạm vi Expected cho phần do Microsoft quyết định   [KHÔNG CHẶN → GA-03 — BA]
- **Trích:** ZXT:103 "Thanh công cụ, số trang, zoom, đang tải, thông báo lỗi thuộc bộ xem Microsoft, Microsoft có thể thay đổi không báo trước"; BR-25 ZXT:220 "giao diện tiếng Việt", "không hiển thị sửa, tải, in, chia sẻ".
- **Hỏi:** Xác nhận phần này chỉ assert: nhúng đúng, nội dung đúng file, ngôn ngữ tiếng Việt, không có nút sửa / tải / in / chia sẻ — không assert vị trí / chữ cụ thể trên giao diện Microsoft.
- **QA tạm:** GA-03.

### Q-05 — Link tạm 5 phút: người xem lâu hơn 5 phút thì sao; "link không trả file" là gì?   [MỘT PHẦN — BA + Dev]
- **Trích:** BR-26 ZXT:221; AC-48 ZXT:302 "[1] Link … gọi lại lúc 10:06 → không trả file".
- **Hỏi:** (a) Word / Excel đang mở quá 5 phút rồi user cuộn / chuyển sheet: bộ xem Microsoft có gọi lại link không, hiển thị lỗi hay vẫn xem được? (b) "Không trả file" = HTTP mã nào / trang gì (QA kiểm bằng DevTools)? (c) Link dùng được **một lần** hay nhiều lần trong 5 phút? (d) Link có thể dùng khi user đã mất quyền không?
- **Ảnh hưởng:** AC-48[1], BR-26, case "xem lâu". **QA tạm:** phần suy ra từ NR (link mới mỗi lần mở, không chứa tên file / người gửi) viết đầy đủ; (a)(c)(d) Expected `Chờ Q-05`.

### Q-06 — Mất quyền xem hội thoại ngay trước khi click thẻ file: kết quả?   [MỘT PHẦN — BA]
- **Trích:** BR-05 ZXT:200 "kiểm quyền như khi tải"; BR-37 ZXT:232 "lần mở tiếp theo áp dụng quyền tại thời điểm mở"; NR không nêu kết quả khi **không có quyền** lúc click (toast gì / trang 403 / như TOAST-02).
- **Hỏi:** User đã mất quyền (hoặc hội thoại đã gỡ phân công) nhưng thẻ file vẫn trên màn hình: click → hiển thị gì, có tự tải không?
- **QA tạm:** Expected `Chờ Q-06`.

### Q-07 — Tự tải sau TOAST-02 cũng thất bại thì toast nào, có chồng toast không?   [KHÔNG CHẶN → GA-04 — BA]
- **Trích:** BR-10 ZXT:205 "kết quả tải xử lý theo logic tải hiện tại"; THUHOI:172, :174 (toast lỗi tải).
- **QA tạm:** GA-04.

### Q-08 — Icon Tải xuống trên thẻ file Đang gửi / Lỗi gửi   [KHÔNG CHẶN → GA-05 — BA]
- **Trích:** UI51-3 ZXT:82 "Áp dụng cho mọi thẻ file" vs UI51-1 ZXT:80 "Đang gửi/Lỗi gửi giữ hành vi hiện tại theo trạng thái tin".
- **QA tạm:** GA-05.

### Q-09 — Thời gian gửi: múi giờ, ranh giới nửa đêm, định dạng   [KHÔNG CHẶN → GA-06 — BA]
- **Trích:** UI52-4 ZXT:97 `Hôm nay / Hôm qua lúc HH:mm`, `dd/MM/yyyy lúc HH:mm`; AC-14 ZXT:268. Không nói giờ 24h, múi giờ (trình duyệt hay hệ thống), tin gửi cách nhiều năm; Trình xem mở qua nửa đêm có đổi "Hôm nay" → "Hôm qua" không.
- **QA tạm:** GA-06.

### Q-10 — Tin chuyển tiếp có file: điều kiện xem trước và file lấy theo tin nào?   [KHÔNG CHẶN → GA-07 — BA + Dev]
- **Trích:** BR-02 ZXT:197; UI52-4 ZXT:97; AC-15 ZXT:269 chỉ nói tên người gửi / thời gian.
- **Hỏi:** Dung lượng / tên file / link lấy file theo tin chuyển tiếp hay tin gốc? Tin gốc đã hết hạn link nhưng tin chuyển tiếp còn?
- **QA tạm:** GA-07 (theo tin chuyển tiếp trong hội thoại đang mở).

### Q-11 — PDF: trang khác kích thước trang 1 ở mức 1   [MỘT PHẦN — BA]
- **Trích:** BR-28 ZXT:223 "Các trang khác hiển thị cùng tỷ lệ với trang 1"; AC-27[3] ZXT:281. "Cùng tỷ lệ" là cùng hệ số phóng (trang 2 lớn hơn trang 1, có thể rộng hơn vùng nội dung) hay co theo bề rộng trang 1?
- **QA tạm:** [1][2] viết đầy đủ; [3] trang 2 `Chờ Q-11`.

### Q-12 — "Phủ toàn màn Hội thoại" che những vùng nào; focus bàn phím   [KHÔNG CHẶN → GA-08 — BA]
- **Trích:** ZXT:86 "phủ toàn màn Hội thoại … thanh thông tin cạnh dưới". Danh sách hội thoại, panel phải, thanh điều hướng chung có bị che? Tab / focus trap khi mở, trả focus về thẻ file khi đóng?
- **QA tạm:** GA-08.

### Q-13 — Nút Back / tải lại: sau khi "đóng theo trang", user đang ở đâu?   [KHÔNG CHẶN → GA-09 — BA]
- **Trích:** BR-18 ZXT:213; AC-21[2] ZXT:275 "Trình xem file đóng theo trang".
- **QA tạm:** GA-09.

### Q-14 — Ô số trang PDF: số thập phân, số 0 đầu, khoảng trắng, số rất lớn   [KHÔNG CHẶN → GA-10 — BA]
- **Trích:** UI54-3 ZXT:117 chỉ nêu số 1…tổng hợp lệ; ngoài khoảng / ký tự không phải số / trống → về trang đang xem.
- **QA tạm:** GA-10.

### Q-15 — Ctrl + cuộn và cuộn khi con trỏ nằm ngoài vùng nội dung (thanh thông tin, thanh công cụ)   [KHÔNG CHẶN → GA-11 — BA]
- **Trích:** BR-22 ZXT:217 chỉ nêu "con trỏ trong vùng nội dung"; BR-23 ZXT:218 "cuộn trong Trình xem không cuộn hội thoại".
- **QA tạm:** GA-11.

### Q-16 — Giới hạn gửi file 5 MB (NR) so với 25 MB / 30 MB (CR Dung lượng gửi tệp)   [KHÔNG CHẶN — BA]
- **Trích:** ZXT:34 vs Z13:21, :41, :63 (xem Đ-01).
- **Hỏi:** Xác nhận NR không đổi giới hạn gửi; ngưỡng xem trước 10 / 5 MB giữ nguyên dù tin file từ Gopany có thể tới 25 MB. Hai feature test cùng nhau thì tin file 10-25 MB từ Gopany dùng làm dữ liệu AC-06 [2][4][6].

### Q-17 — Ảnh dạng file: chiều theo EXIF, ảnh pixel rất lớn   [KHÔNG CHẶN → GA-12 — BA]
- **Trích:** UI55-1 ZXT:129 "theo chiều của file gốc", BR-29 ZXT:224 "không lớn hơn kích thước gốc". EXIF orientation: chiều file gốc là pixel thô hay theo EXIF? PNG 10 MB kích thước pixel cực lớn.
- **QA tạm:** GA-12.

### Q-18 — Tên file không có đuôi / nhiều dấu chấm / đuôi kèm khoảng trắng   [KHÔNG CHẶN → GA-13 — BA]
- **Trích:** ZXT:152 "đuôi xác định theo tên file trên thẻ file, không phân biệt hoa thường".
- **QA tạm:** GA-13.

### Q-19 — Dev hỗ trợ dữ liệu / hạ tầng test   [CHẶN thực thi — Dev]
- **Gom (§6):** (1) môi trường cho Microsoft; (2) link hết hạn / file không còn trên Zalo / lấy file chậm > 15 giây; (3) tin không dung lượng; (4) tin Đang gửi / Lỗi gửi ổn định; (5) tin gửi trước triển khai; (6) lấy link tạm + kiểm TTL; (7) hủy liên kết / gỡ phân công / thu quyền có kiểm soát. Thiếu mục nào → case ghi `Blocked`.

**Tổng:** 19 Q — **0 chặn toàn cục**, **4 một phần** (Q-01, Q-05, Q-06, Q-11), **2 chặn thực thi** (Q-03, Q-19), **13 không chặn** (có GA hoặc ghi nhận).

## 9. Giả định đề xuất (GA-nn) — chờ Hồng duyệt khi xác nhận scope

| GA | Giả định | Từ Q |
|---|---|---|
| GA-01 | 1 MB = 1.048.576 byte (nhị phân); mốc "đúng 10 MB / 5 MB" tạo bằng file đúng 10×1024² / 5×1024² byte; "vượt" = +1 byte trở lên | Q-01 |
| GA-02 | Khi Trình xem Word / Excel đang mở, Esc **không** thoát đoạn chat và **không** đóng Trình xem (đúng AC-19[4][5]); với PDF / ảnh, Esc chỉ đóng Trình xem, không thoát đoạn chat | Q-02 |
| GA-03 | Phần do Microsoft quyết định chỉ assert: nhúng đúng, nội dung đúng file, tiếng Việt, không có sửa / tải / in / chia sẻ; không assert chữ hay vị trí cụ thể | Q-04 |
| GA-04 | Nếu tự tải sau TOAST-02 cũng lỗi, hiển thị toast lỗi tải hiện tại; không có TOAST-01; TOAST-02 vẫn hiển thị (không assert thứ tự / chồng toast) | Q-07 |
| GA-05 | Icon Tải xuống trên thẻ Đang gửi / Lỗi gửi giữ **hành vi hiện tại** theo trạng thái tin | Q-08 |
| GA-06 | Thời gian theo giờ trình duyệt (múi giờ Việt Nam) 24 giờ `HH:mm`; "Hôm nay / Hôm qua" xét tại thời điểm mở; không kiểm qua nửa đêm khi đang mở | Q-09 |
| GA-07 | Tin chuyển tiếp: điều kiện (đuôi, dung lượng) và file lấy theo tin chuyển tiếp trong hội thoại đang mở | Q-10 |
| GA-08 | Trình xem phủ toàn vùng màn Hội thoại (danh sách, khung chat, panel); focus vào Trình xem khi mở, trả về thẻ file khi đóng — ghi nhận thực tế, không assert chặt | Q-12 |
| GA-09 | Back / tải lại: Trình xem đóng; không assert điểm đến của Back ngoài việc không còn Trình xem | Q-13 |
| GA-10 | Ô số trang: số thập phân, số âm, khoảng trắng, chuỗi rất dài xem như "không hợp lệ" (về trang đang xem); "012" = 12 | Q-14 |
| GA-11 | Ctrl + cuộn / cuộn ngoài vùng nội dung: ghi nhận hành vi thực tế, không assert; chỉ assert BR-22 / BR-23 trong vùng nội dung | Q-15 |
| GA-12 | Ảnh theo chiều hiển thị mặc định của trình duyệt (kể cả EXIF); ảnh pixel rất lớn vẫn hiển thị vừa vùng ở mức 1 | Q-17 |
| GA-13 | Đuôi = phần sau dấu chấm cuối cùng của tên trên thẻ; tên không có đuôi → không đủ điều kiện (tải) | Q-18 |

Case dựa trên GA ghi `GA-nn` ở cột Trace sau BR / AC.

## 10. Ước lượng số case và chia part

Ước tính **~240-280 case** (nhóm A ~85%), không độn:

| Nhóm | Ước |
|---|---|
| AC-01…AC-48 (~125 nhánh [1]…[n], gộp nhánh cùng kỳ vọng khi viết) | ~110-125 |
| BR không có AC riêng + T61 / T62 / T63 chưa phủ (`.doc/.xls/.jpeg`, hoa thường, Ctrl+cuộn ảnh, double click PDF, BR-12/13/16/23/32/33/35/36) | ~45-55 |
| UI §5 (tooltip, truncate, tên người gửi, toolbar PDF / ảnh hiện / ẩn, disable, chuột phải, bôi đen, link) | ~25-30 |
| Phủ định phạm vi (OOS-NEG: `.pptx`, `.webp`, ngoài vị trí; trong đó cả tìm kiếm) | ~8 |
| Bảo mật (link tạm, mạng, quyền, hội thoại chỉ-đọc, mất quyền) | ~10-12 |
| a11y / exploratory / perf-smoke / regression | ~20-25 |

**Cần chia part (trần ~55 case/part) → đề xuất 6 part:**

| Part | Nội dung | Ước |
|---|---|---|
| P1 | Điều kiện xem trước + thẻ file: T61, T62, BR-01/02/03/05/06/07/08, AC-01, 04, 05, 06, 07, 08, 40, 41, 42, 44 | ~50 |
| P2 | Lấy file & mở: BR-04, 09…14, AC-03, 09, 10, 11, 12, 43, TOAST-02; icon đang tải; 15 giây; click liên tục; đổi hội thoại | ~42 |
| P3 | Trình xem chung: thanh thông tin (AC-13…18), đóng / mở lại (AC-19…22, BR-17…21), thay đổi khi đang mở (AC-45…47, BR-36/38/39), BR-15/16/37, Esc / focus | ~48 |
| P4 | Word / Excel + link tạm + bảo mật: AC-23, 37, 48, UI53-1, BR-24/25/26/33, Ctrl+cuộn Word/Excel | ~38 |
| P5 | PDF: UI54, AC-24[3], 25…32, 38, 39, BR-27/28/35, T63 cột PDF | ~52 |
| P6 | Ảnh dạng file + zoom: UI55, AC-24[4], 33…36, T63 cột ảnh, BR-29/30/31/32/22, lỗi ảnh, regression / a11y / exploratory cuối | ~48 |

Writer dùng **mã trace** của §2 (BR-nn, AC-nn, T61-n, T62-n, T63-n, UI5x-n). Bộ file mẫu F1…F33 khai báo một chỗ ở plan (`wiki/qa/test-plans/TP-NR-XEM-TRUOC-FILE.md` §3.3).

**Số thực tế sau Phase 3 (18/12):** plan chia 7 part (thay 6); file case gộp `wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md` = 309 case lúc gộp (bỏ 4 trùng); +6 case seed FX33–FX41 theo quyết định Hồng 18/12 → **315 case** (nhóm A 269 `[XTFL_001]`–`[XTFL_269]`, nhóm B 46 `[XTFL_270]`–`[XTFL_315]`; nhóm B cũ dịch +5, đối chiếu ở ID-MAP mục "Case thêm sau quyết định Hồng 18/12"). Chờ 22 (A 20 / B 2). Số case `Chờ` theo mục "Thống kê" của file case.

## 11. Kết luận Phase 1

- `status: high-risk-pending-confirmation` · `lane: high-risk` · flags (4): `security-test`, `cross-service-e2e`, `regression-scope`, `flaky-risk` · hard gate (2): `security-test`, `cross-service-e2e`.
- `testDepth`: Happy / Edge / Error đủ AC + exploratory + a11y + automation regression (chỉ liệt kê ứng viên) + confirm scope với Hồng.
- `recommendedTestTypes`: acceptance, system, e2e, regression, exploratory, a11y, security-test, perf-smoke.
- `nextAction`: parent **dừng**, xin Hồng xác nhận scope (giữ lane high-risk; chọn tiếp Phase 2-3 theo "shift-left"; duyệt GA-01…GA-13) trước khi gọi `qa-test-planner`. Phần cần Dev (Q-03, Q-19) chỉ ảnh hưởng khâu chạy.

18/12 đồng bộ metadata sau Phase 3/8 (qa-test-planner): status high-risk-pending-confirmation → confirmed (Hồng chốt shift-left 17/12); test plan `wiki/qa/test-plans/TP-NR-XEM-TRUOC-FILE.md`, file case gộp `wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md` (315 case, A 269 / B 46 sau khi thêm 6 case FX33–FX41), review `wiki/qa/reviews/REVIEW-NR-XEM-TRUOC-FILE.md` (loop 0: 91.33 loop-back do MF-1 Q-37 → loop 1: 94.00 PASS, 0 MF/SF; Chờ chốt 21 = A 19 / B 2; sau khi thêm case: 22 = A 20 / B 2, thêm Q-35 ×1). Không đổi phân tích §1–§10 và mục "Q bổ sung từ Phase 3".

## Q bổ sung từ Phase 3 (18/12)

> Phát sinh khi viết test case (7 part), gán mã chính thức ở bước gộp 18/12/2026. Case liên quan theo ID của **file case chính** `wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md` (315 case sau quyết định Hồng 18/12: nhóm A `[XTFL_001]`–`[XTFL_269]`, nhóm B `[XTFL_270]`–`[XTFL_315]` — ID nhóm B trong mục này đã đổi sang số mới; bảng ID part → ID file chính và mã tạm → mã chính thức: `wiki/qa/test-cases/_parts-NR-XEM-TRUOC-FILE/ID-MAP.md`). Số tiếp nối Q-19 của §8 và Q-20 của planner (`TP-NR-XEM-TRUOC-FILE` §5.3). Không Q nào chặn toàn cục; "Chặn một phần" = vế liên quan ghi `Chờ Q-nn`, KHÔNG tính phủ.
>
> Q-20 (planner, BR-27 tập tên miền "bên ngoài") được dùng ở [XTFL_160] (A, Chờ) và [XTFL_294] (B, Chờ). **GA-14 (planner đề xuất cho Q-20) chưa được Hồng duyệt — không assert, không làm căn cứ Expected.**

| Q | Mã tạm | Mức | Câu hỏi | Dòng | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-21 | Q-P1-01 | Không chặn | BR-01 (`ZXT:196`) nêu "kết quả tìm kiếm giữ nguyên hành vi hiện tại" nhưng AC-42 không có nhánh này: "kết quả tìm kiếm" là ô tìm trong hội thoại (G003:397) hay tìm kiếm khác; kết quả có liệt kê tin file không; click kết quả hiện làm gì | ZXT:196, :296 (AC-42) | Liên quan / ghi nhận: [XTFL_049] |
| Q-22 | Q-P2-01 | Chặn một phần | BR-13 chỉ nêu click vùng thẻ file khác **đủ điều kiện** khi đang lấy file. Nếu đang lấy file mà user (a) click **icon Tải xuống** của chính thẻ đó / thẻ khác, (b) click thẻ file **không đủ điều kiện** (vd `.pptx`): lượt lấy file có bị dừng không, Trình xem có mở sau đó không, icon thẻ đang lấy ở trạng thái nào (`ZXT:208`, `ZXT:210`) | ZXT:208, :210 | Chờ (KHÔNG tính phủ): [XTFL_071], [XTFL_072] |
| Q-23 | Q-P2-02 | Chặn một phần | BR-14: đang lấy file rồi chuyển hội thoại; nếu sau đó lượt lấy **thất bại / quá 15 giây** thì có TOAST-02 + tự tải (khi user đang ở hội thoại khác) không; quay lại hội thoại cũ thì icon thẻ là icon loại file hay đang tải (`ZXT:206`, `ZXT:209`) | ZXT:206, :209 | Chờ (KHÔNG tính phủ): [XTFL_075] |
| Q-24 | Q-P2-03 | Không chặn | BR-11 "chờ tối đa 15 giây": sai số cho phép quanh mốc; mốc tính từ lúc nhả chuột? (`ZXT:206`) | ZXT:206 | Liên quan / ghi nhận: [XTFL_273] (B) |
| Q-25 | Q-P2-04 | Không chặn | Sự kiện trong lúc đang lấy file (Trình xem chưa mở) chưa đặc tả: (a) Esc (có thoát đoạn chat / có coi như chuyển hội thoại theo BR-14); (b) tải lại trang / Back; (c) mạng mất rồi có lại trước mốc 15 giây (`ZXT:89`, `ZXT:205-206`, `ZXT:213`) | ZXT:89, :205-206, :209, :213 | Liên quan / ghi nhận: [XTFL_274] (B), [XTFL_275] (B), [XTFL_276] (B) |
| Q-26 | Q-P3-01 | Chặn một phần (nhóm B) | BR-39 / AC-47 "không gửi yêu cầu lên Zalo" (`ZXT:234`, `ZXT:301`): (a) request lấy file từ máy chủ / CDN Zalo khi mở Trình xem có tính là "yêu cầu lên Zalo" không; (b) ý vế này là không gửi trạng thái đã xem / đã đọc lên Zalo?; (c) QA kiểm chứng bằng gì (Network trình duyệt không thấy request máy chủ Gopany → Zalo, cần log Dev) | ZXT:234, :301 (AC-47) | Chờ (KHÔNG tính phủ): [XTFL_281] (B)<br>Liên quan / ghi nhận: [XTFL_127] |
| Q-27 | Q-P3-02 | Không chặn | UI52-4 (`ZXT:97`): tên người gửi dài tại "Thông tin gửi" xử lý thế nào (truncate, tooltip, ưu tiên giữ thời gian / dung lượng)? Tài liệu chỉ có quy tắc truncate cho tên file (`ZXT:96`) | ZXT:96-97 | Liên quan / ghi nhận: [XTFL_279] (B) |
| Q-28 | Q-P3-03 | Không chặn | BR-12 (`ZXT:207`) chỉ nói click liên tục "trên thẻ file". Click icon Tải xuống **tại Trình xem** nhiều lần liên tiếp có phát sinh nhiều lần tải / nhiều toast không? | ZXT:207, :98 | Liên quan / ghi nhận: [XTFL_280] (B) |
| Q-29 | Q-P4-01 | Không chặn | BR-26 "link không chứa tên file" (`ZXT:221`): link có được chứa riêng đuôi tệp (".docx", ".xlsx") để bộ xem Microsoft nhận loại tệp không, hay đuôi cũng tính là một phần tên file? | ZXT:221 | Liên quan / ghi nhận: [XTFL_153] |
| Q-30 | Q-P4-02 | Không chặn | Máy user / mạng công ty không truy cập được bộ xem Microsoft (hoặc Microsoft sự cố): Trình xem Word / Excel hiển thị gì — mở Trình xem với vùng lỗi / trống, hay xử lý như không lấy được file (TOAST-02 + tự tải)? BR-33 chỉ nêu lỗi do file (`ZXT:228`) | ZXT:228, :107 | Liên quan / ghi nhận: [XTFL_289] (B) |
| Q-31 | Q-P4-03 | Không chặn | Nhóm chỉ đọc do T1 bị xóa khỏi nhóm / nhóm giải tán (BR-05, `ZXT:200`): Zalo còn cho Gopany lấy file của tin cũ trong nhóm không? Nếu không, case rơi vào BR-10 (TOAST-02 + tự tải) thay vì mở Trình xem — cần xác nhận để dựng dữ liệu N3, N4 | ZXT:200, :298 (AC-44) | Liên quan / ghi nhận: [XTFL_163], [XTFL_164], [XTFL_165] |
| Q-32 | Q-P5-01 | Không chặn | "Số trang đang xem" trên ô số trang (UI54-3, `ZXT:117`) khi nhiều trang cùng hiển thị (mức 0,5 / 0,75) hoặc dừng ở ranh giới hai trang: lấy trang trên cùng, trang chiếm nhiều diện tích nhất hay trang chứa tâm vùng? | ZXT:117 | Liên quan / ghi nhận: [XTFL_172], [XTFL_293] (B) |
| Q-33 | Q-P5-02 | Không chặn | Thao tác không bằng chuột khi Trình xem PDF mở: Ctrl + "+" / "−" / "0", pinch touchpad đổi zoom nội dung (8 mức) hay zoom trình duyệt? PageUp / PageDown / Home / End / mũi tên / Space có điều hướng trang không? NR chỉ nêu chuột (`ZXT:217`, `ZXT:115`) | ZXT:115, :217 | Liên quan / ghi nhận: [XTFL_291] (B), [XTFL_292] (B) |
| Q-34 | Q-P5-03 | Không chặn | Thanh công cụ PDF "nổi ở giữa cạnh dưới vùng nội dung" (`ZXT:111`): ở mức 1, thanh công cụ có được che đáy trang 1 không; vùng nội dung để tính mức 1 (BR-28 "trọn") có trừ phần thanh công cụ không? | ZXT:111, :223 | Liên quan / ghi nhận: [XTFL_168], [XTFL_187], [XTFL_188] |
| Q-35 | Q-P5-04 | Không chặn | Link **nội bộ** trong PDF (mục lục / link tới trang khác cùng file): click mở tab mới (theo chữ UI54-1 "mở link tại tab mới", `ZXT:115`) hay chuyển tới trang đích trong Trình xem? | ZXT:115 | Chờ (KHÔNG tính phủ): [XTFL_269] (A, seed FX33 — TP §3.3.2; thêm 18/12 theo quyết định Hồng) |
| Q-36 | Q-P6-01 | Chặn một phần | Mất kết nối khi nội dung **đã hiển thị xong**: BR-35 (`ZXT:230`) nói "mất kết nối / bộ xem không tải tiếp được nội dung" thì PDF / ảnh hiển thị trạng thái lỗi 5.6; Note 5.6 (`ZXT:136`) chỉ nêu "khi bộ hiển thị không tải tiếp được nội dung". Ảnh đã hiển thị xong / PDF đã tải hết trang mà máy mất kết nối thì **giữ nội dung** (vẫn zoom, cuộn được) hay **chuyển sang trạng thái lỗi**? | ZXT:136, :230, :293 (AC-39) | Chờ (KHÔNG tính phủ): [XTFL_252] |
| Q-37 | Q-P6-02 | **Chặn một phần — mâu thuẫn tài liệu** | **Mâu thuẫn nội tại tài liệu — AC-33[2] / T63-3 / T63-4 với BR-29.** AC-33[2] (`ZXT:287`): double click tại chi tiết Y khi ảnh ở mức 2 → "ảnh chuyển về mức 1, chi tiết Y giữ tại vị trí con trỏ"; T63-3 / T63-4 (`ZXT:184-185`) cũng lấy vị trí con trỏ làm điểm zoom khi về mức 1 → ảnh có thể lệch tâm, bị cắt một phần. BR-29 (`ZXT:224`): "Ở mức 1, ảnh căn giữa, hiển thị trọn trong vùng nội dung". Hai câu không thể cùng đúng khi điểm con trỏ lệch tâm. BA chốt: về mức 1 thì (a) giữ điểm dưới con trỏ (BR-29 chỉ áp dụng khi mở / Kính lúp), hay (b) căn giữa, hiển thị trọn (AC-33[2] và T63-3 / T63-4 phải sửa), hay (c) giữ điểm con trỏ rồi căn lại — khi nào? | ZXT:184-185 (T63-3/4), :224 (BR-29), :287 (AC-33[2]) | Chờ (KHÔNG tính phủ): [XTFL_234]<br>Liên quan / ghi nhận: [XTFL_222]<br>Case theo chữ AC-33[2] / T63-4 vẫn khẳng định "giữ Y tại con trỏ" ([XTFL_222]); nếu BA chọn "căn giữa" → sửa AC-33[2] và đổi Expected [XTFL_222], [XTFL_223] |
| Q-38 | Q-P7-01 | Không chặn | Popup "Thông tin tin nhắn" của NR-DA-XEM-TIN-GUI có vùng xem trước hiển thị tin file như trong hội thoại. BR-01 nói xem trước "chỉ áp dụng cho thẻ file trong khung chat" nhưng danh sách vị trí giữ nguyên không kể popup này. Xác nhận vùng xem trước của popup DXTG cũng **không** có tooltip / không mở Trình xem file? (liên quan DXTG Q-12(c)) | ZXT:196; NR-DA-XEM-TIN-GUI Q-12(c) | Liên quan / ghi nhận: [XTFL_258] |
| Q-39 | Q-P7-02 | Không chặn | Thẻ file đủ điều kiện có hỗ trợ bàn phím không: nhận focus, tooltip "Nhấn để xem trước" khi focus, Enter / Space mở Trình xem? Trình xem có giữ focus bên trong (focus trap) không? | ZXT:80, :86-90 | Liên quan / ghi nhận: [XTFL_302] (B) |
