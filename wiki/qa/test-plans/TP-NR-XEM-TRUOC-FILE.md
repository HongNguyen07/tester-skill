---
id: TP-NR-XEM-TRUOC-FILE
feature: NR-XEM-TRUOC-FILE   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-17
status: Ready (shift-left; Phase 3 xong 18/12 — file case gộp 309 case, +6 case FX33–FX41 theo quyết định Hồng 18/12 → 315 case A269/B46; review loop 0 = 91.33 loop-back (MF-1 Q-37) → đã sửa MF-1 + SF, re-review loop 1 = 94.00 PASS (0 MF/SF); Chờ 22 (A20/B2, thêm Q-35); chưa thực thi; **21/12 delta v1.0.1 (BR-32 mới, AC-49): kế hoạch 328 case = A277/B51, Chờ 27 (A25/B2), nhóm B dịch +8 — case chưa viết, xem mục "Cập nhật v1.0.1 (21/12/2026)"**)          # Draft | Ready | Executing | Signed-off
updatedAt: 2026-12-21
lane: high-risk
caseCode: XTFL
sourcePrefix: ZXT:
---

# TP-NR-XEM-TRUOC-FILE: Test Plan — Bổ sung xem trước file trong hội thoại (Zalo Chat, Z11)

> Test plan cho feature Z11 (New Request ZC-008, Approved, BA Nguyễn Thị Phương Thảo, Outline updatedAt 14/12/2026). Nguồn AC/BR = `wiki/qa/intake/INTAKE-NR-XEM-TRUOC-FILE.md` (§2 bảng mã, §8 Q-01…Q-19, §9 GA-01…GA-13) + tài liệu gốc `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại.md` (309 dòng, trích nguồn `ZXT:<dòng>`).
> Brief chung: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (quy ước §4, danh sách cấm §5, quyết định Hồng §7, bài học đợt 1 §8).
> Test-DESIGN chạy shift-left (Hồng chốt 17/12): case phụ thuộc Q chặn viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". Hồng đã duyệt toàn bộ GA-01…GA-13 của intake → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định.
> **Đồng bộ 18/12 sau Phase 3 + review (loop 1 = 94.00 PASS):** test case chính = `wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md` (gộp 7 part ra 309 case, bỏ 4 trùng; sau đó +6 case cho seed FX33–FX41 theo quyết định Hồng 18/12 → **315 case**: nhóm A `[XTFL_001]`–`[XTFL_269]` = 269, nhóm B `[XTFL_270]`–`[XTFL_315]` = 46; nhóm B cũ 265–309 đã dịch +5 → 270–314, bảng đối chiếu ở ID-MAP mục "Case thêm sau quyết định Hồng 18/12"; **mọi ID nhóm B trong plan này đã đổi sang số mới của 18/12** — riêng đoạn này và mục "Lịch sử" giữ số 18/12; **từ 21/12 (v1.0.1) nhóm B dịch thêm +8, mọi chỗ khác trong plan đã đổi theo**). Q-21…Q-39 phát sinh ở Phase 3 (intake mục "Q bổ sung từ Phase 3") đã đưa vào §5.3. **GA-14 vẫn CHƯA được Hồng duyệt** → không assert; vế tên miền của BR-27 ghi `Chờ Q-20`. Dữ liệu case đang dùng mà plan cũ chưa khai đã bổ sung ở §3.1, §3.2, §3.3.2, §3.3.3. Số `Chờ` chốt: **22 (A 20 / B 2)** — 21 sau re-review + [XTFL_269] `Chờ Q-35`; khớp mục "Thống kê" của file case.
> **Mã dùng nguyên của tài liệu:** NR-01, BR-01…BR-39, AC-01…AC-49 (AC-49 mới ở v1.0.1), TOAST-01/02. Mã gán thêm của intake §2.2: T61-1…4 (bảng điều kiện), T62-1…4 (bảng click thẻ), T63-1…7 (bảng zoom), UI51-1…3, UI52-1…6, UI52-ESC, UI53-1, UI54-1…7, UI54-NOTE, UI55-1…4, UI56-1…3, OOS-NEG.
> **(21/12/2026) Delta v1.0.1:** tài liệu mới `tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại v1.0.1.md` (trích `ZXT1:<dòng>`; `ZXT:` giữ nghĩa bản 17/12) sửa BR-32 (kích thước cửa sổ → **mức thu phóng trang trình duyệt**) và thêm AC-49. Hồng đã duyệt GA-15…GA-19 (GA-14 vẫn chưa). Mọi nội dung delta (seed, cách đo, case mới / sửa, bảng đổi ID +8, Q-40…Q-44) ở mục **"Cập nhật v1.0.1 (21/12/2026)"** trước "Lịch sử". Các mục khác của plan giữ nguyên trừ ID nhóm B (đã đổi +8) và vài số liệu có ghi "21/12".

## 1. Scope

- **FEAT:** Không có FEAT spine — `NR-XEM-TRUOC-FILE (Z11)` — đổi hành vi click thẻ file đủ điều kiện (`.doc/.docx` ≤ 10 MB, `.xls/.xlsx` ≤ 5 MB, `.pdf` ≤ 10 MB, `.jpg/.jpeg/.png` ≤ 10 MB, tin đã gửi/đã nhận) từ "tải về máy" sang mở **Trình xem file** chế độ chỉ xem (Word/Excel qua bộ xem Microsoft, PDF qua PDF.js, ảnh qua trình duyệt) ngay tại hội thoại web máy tính; file còn lại giữ hành vi tải + TOAST-01 (`ZXT:17`, `ZXT:25-32`, `ZXT:66`).
- **In scope (QA black-box)** — test depth: Happy / Edge / Error phủ đủ NR-01 + BR-01…BR-39 + AC-01…AC-48 + bảng T61/T62/T63 + UI §5 + security-test + cross-service-e2e + regression + exploratory + a11y + perf-smoke; automation chưa cấu hình (chỉ liệt kê ứng viên):
  - Điều kiện xem trước + thẻ file: đuôi (kể cả hoa/thường, `.doc/.xls/.jpeg`, tên nhiều dấu chấm/không đuôi), biên dung lượng 10 / 5 MB, trạng thái tin, tooltip "Nhấn để xem trước", con trỏ bàn tay, tin không dung lượng (T61, T62-1/2, UI51, BR-06/07/08; AC-01, 04, 05, 06, 07, 08).
  - Lấy file và mở: icon đang tải, không tab mới/không tải, không lấy được (link hết hạn / không còn trên Zalo / lỗi kết nối / > 15 giây) → TOAST-02 + tự tải, click liên tục, click file khác / đổi hội thoại khi đang lấy, tin gửi trước triển khai, TK mất kết nối (BR-04, 09…14; AC-03, 09, 10, 11, 12, 43).
  - Trình xem chung: thanh thông tin (avatar, tên file truncate, "Thông tin gửi", thời gian, tải xuống, đóng), đóng/mở lại, Esc/click vùng trống, tải lại/Back/thông báo trình duyệt, thay đổi khi đang mở, không ảnh hưởng dữ liệu hội thoại (UI52, BR-15…21, 36…39; AC-13…22, 45, 46, 47).
  - Word/Excel (bộ xem Microsoft) + **link tạm 5 phút** + quyền (UI53-1, BR-05, 22, 24, 25, 26, 33; AC-02[1][2], 23, 24[1][2], 37, 44, 48).
  - PDF (PDF.js): toolbar, số trang, 8 mức zoom, bôi đen/copy/link/form, cuộn nhiều trang, 300 trang (UI54, BR-27, 28; AC-24[3], 25…32).
  - Ảnh dạng file: zoom tại con trỏ, double click, kéo, ảnh nhỏ, resize cửa sổ, EXIF, ảnh pixel lớn (UI55, BR-29…32; AC-24[4], 33…36) + trạng thái lỗi PDF/ảnh (UI56, BR-34, 35; AC-38, 39).
  - Regression (tải từ thẻ, thu hồi/xóa, trình xem ảnh thường, đọc/chưa đọc, Esc thoát đoạn chat, gửi file), a11y, exploratory, perf-smoke, cross-browser smoke.
- **Out of scope (dev sở hữu):** unit / integration / contract (tạo link tạm, gọi Zalo, PDF.js nội bộ) — BE/FE tự lo.
- **Out of scope (theo tài liệu `ZXT:38-46`, KHÔNG viết case xem trước):** `.gif/.webp/.heic`…; `.ppt/.pptx/.txt/.zip/.rar`, video, audio; xem trước tại Panel Tài liệu, popup tin ghim, trích dẫn, dòng tin danh sách hội thoại, kết quả tìm kiếm; sửa/in/chia sẻ; tìm trong file; chuyển qua lại giữa file; xoay ảnh; app mobile; lưu lịch sử xem. Chỉ viết **case phủ định/regression** khi NR nêu hành vi giữ nguyên (OOS-NEG, BR-01, `ZXT:34`): hover/click `.pptx`/`.webp` không tooltip, vị trí ngoài phạm vi giữ hành vi (gồm cả kết quả tìm kiếm — AC-42 chưa nêu nhưng BR-01 `ZXT:196` có).
- **Giữ nguyên (`ZXT:34`) — chỉ verify phần thay đổi:** gửi/hiển thị/tải tin file, TOAST-01, giới hạn gửi (xem Q-16 / Z13), thu hồi/xóa (G003), phân quyền/phân công, lịch sử khi TK mất kết nối (G010), đồng bộ khi nối lại (G006, G031), người gửi trên danh sách (NRDS), zoom của trình xem ảnh thường.

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-49 mỗi AC ≥ 1 case (nhóm A; AC-49 = [XTFL_270]–[XTFL_277], 21/12); BR/bảng không có AC riêng (BR-12/13/16/23/24/25/26/27/28…33/35/36/37, T61/T62/T63 chưa phủ) → nhóm A, Trace ghi BR/T |
| System / E2E | ✅ | State-transition thẻ file (bình thường → đang lấy → Trình xem → đóng / lỗi → tự tải), decision table điều kiện (đuôi × dung lượng × trạng thái tin × lấy được file), 8 mức zoom × icon enable/disable |
| Cross-service E2E | ✅ **hard gate** | Tin file thật Zalo (khách, nhóm, app Zalo của T1, chuyển tiếp) → Gopany lấy file → **bộ xem Microsoft** (Word/Excel) và **PDF.js** (PDF); link hết hạn / file không còn trên Zalo; TK mất kết nối. Ít nhất 1 Word + 1 Excel qua Microsoft thật (phụ thuộc Q-03) |
| Security-test (black-box) | ✅ **hard gate** | Link tạm cho Microsoft (BR-26): không chứa tên file/người gửi, mỗi lần mở link mới, hết hiệu lực 5 phút, không lộ link gốc Zalo; PDF/ảnh không phát sinh request ra bên ngoài (BR-27, giám sát mạng); ma trận vai × quyền × loại hội thoại (BR-05; hội thoại chỉ-đọc, mất quyền trước/trong khi mở); tên file/tệp có ký tự đặc biệt hiển thị an toàn. Mô tả bằng lời, KHÔNG viết payload |
| Regression | ✅ | `regression-scope`: R1…R9 intake §7. Chạy tay |
| Exploratory | ✅ | `flaky-risk` + high-risk: charter ngắn (click nhanh nhiều file, đổi hội thoại giữa lúc lấy, đóng khi đang tải, nhiều tab, resize khi zoom, file lạ, PDF 300 trang) — thêm vào P7. **Thực tế:** 5 charter nhóm B [XTFL_315]–[XTFL_319] (số cũ 307–311); **+ 21/12 (v1.0.1):** 5 case nhóm B ĐO & GHI thu phóng trang [XTFL_324]–[XTFL_328] |
| Accessibility (a11y) | ✅ | Overlay + hover mới: focus vào/trả focus (GA-08 ghi nhận), Tab trong Trình xem, nhãn/tooltip icon, tương phản nền tối. Trần plan ~5 case nhóm B. **Thực tế 6** ([XTFL_286], [XTFL_310]–[XTFL_314]: focus, bàn phím trên thẻ — Q-39, Tab trong Trình xem PDF, NVDA, tương phản + axe, zoom trình duyệt 200%) — vượt trần 1, chấp nhận vì mỗi case có "Lý do thêm" riêng (review N-1) |
| Perf-smoke | ✅ (nhẹ) | Mở file ở mốc 10 MB / 5 MB, PDF 300 trang, ngưỡng chờ 15 giây — chỉ ghi số quan sát, không đo tải. Trần plan ~3 case nhóm B. **Thực tế 5** ([XTFL_281] độ lệch mốc 15 giây — Q-24, [XTFL_307] ảnh FX29 pixel lớn, [XTFL_320] 4 loại ở mốc tối đa, [XTFL_321] PDF 300 trang, [XTFL_322] mở/đóng lặp 20 lần; số cũ 273/299/312/313/314) — vượt trần 2, chấp nhận vì mỗi case có lý do riêng (review N-1). **Không gộp [XTFL_322] vào [XTFL_320] — giữ nguyên theo quyết định Hồng 18/12** |
| Cross-browser smoke | ✅ (nhẹ) | Chrome (chính) + Firefox: mở 4 loại file, toolbar, Esc, Ctrl+cuộn. **Thực tế 4 case nhóm A** [XTFL_262]–[XTFL_264] + [XTFL_277] (v1.0.1 21/12: Firefox smoke thu phóng trang, AC-49) (Firefox smoke để A vì kiểm đúng chữ tài liệu) |
| Automation | ☐ | Chưa cấu hình → Phase 4/5 bỏ qua. Ứng viên sau này (Playwright): tooltip hover, 8 mức zoom + icon disable, ô số trang, Esc theo loại file, click liên tục |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường, trình duyệt, công cụ

- **Env:** `*.gopany.test` — CRM Zalo Chat web desktop (không có `.project-config.yml` → tên env cụ thể chốt lúc thực thi). Env chạy chính: staging/test dùng chung; local không áp dụng (E2E cần Zalo + Microsoft viewer).
- **Hệ điều hành / trình duyệt:** Windows (Ctrl + cuộn theo NR). **Chrome stable mới nhất** (chính, mọi case), **Firefox stable mới nhất** (smoke P7). Edge, Safari/macOS: ngoài phạm vi chạy (ghi nhận). Mobile: ngoài phạm vi (`ZXT:45`).
- **Màn hình:** 1920×1080 (chính), 1366×768 (cho case ảnh/PDF vượt vùng, resize AC-36 — [XTFL_240]–[XTFL_242], [XTFL_309]; [XTFL_314] 1366×768 + zoom Chrome 200%); zoom trình duyệt 100%, scale hệ điều hành 100%. **(21/12) Thu phóng trang trình duyệt 80% / 100% / 150% (AC-49)** cho [XTFL_270]–[XTFL_277], [XTFL_299], [XTFL_324]–[XTFL_328]: cửa sổ 1920×1080, baseline OS scale 100% — cách đặt mốc, cách đo, dung sai ở mục "Cập nhật v1.0.1" (V2, V3); mọi case đổi thu phóng **tự khôi phục 100%** (Ctrl + 0) khi xong.
- **Cửa sổ W-HEP = Chrome 1280×1024** (bổ sung 18/12) cho case cần "trang PDF rộng hơn vùng nội dung" ở AC-30 / T63-6 / T63-7: [XTFL_197], [XTFL_203], [XTFL_204], [XTFL_205]. Lý do: ở 1920×1080 / 1366×768 trang A4 dọc mức 3 có thể không vượt bề rộng vùng nội dung. Đặt kích thước bằng DevTools device toolbar hoặc công cụ đổi cỡ cửa sổ; ghi kích thước thật vào Note.
- **Baseline "giữ hành vi hiện tại"** (Hồng quyết 18/12): trước khi env được triển khai tính năng, quay **video baseline** các thao tác tại [XTFL_032], [XTFL_033], [XTFL_034], [XTFL_045]–[XTFL_049] (Đang gửi / Lỗi gửi, Panel Tài liệu, tin ghim, trích dẫn, dòng danh sách, kết quả tìm kiếm). Nếu env đã triển khai trước khi quay → Hồng chọn nguồn đối chiếu (case cũ G003 / G011 / G014 / NRDS).
- **Throttle có kiểm soát:** [XTFL_214], [XTFL_250], [XTFL_251] cần mạng đủ chậm để thấy tải dần nhưng **không quá 15 giây** lấy file (quá 15 giây là luồng TOAST-02, [XTFL_057]); không đạt → ghi "dữ liệu chưa đạt điều kiện".
- **Công cụ a11y / perf (nhóm B):** NVDA trên Windows ([XTFL_312]); extension axe DevTools + công cụ đo tương phản ([XTFL_313]); Chrome Task Manager đo bộ nhớ tab ([XTFL_321], [XTFL_322]); HAR xuất từ DevTools ([XTFL_004]).
- **Điều kiện trình duyệt:** cho phép thông báo trình duyệt (Notification = Allow) cho AC-21[3]; chặn pop-up KHÔNG bật (để kiểm "không mở tab mới"); thư mục tải xuống trống trước mỗi case kiểm "tải/không tải".
- **Công cụ:** Chrome DevTools (Network: xem request, URL link tạm, throttle Slow 4G/Offline; Console), quay màn hình có đồng hồ (đo 15 giây, real time), 2 cửa sổ/2 tài khoản song song, công cụ tạo file đúng byte (`truncate -s` hoặc `fsutil file createnew`; kiểm lại bằng `stat`/`dir`). Giám sát mạng cho BR-26 / BR-27.
- **Môi trường Microsoft:** bộ xem Microsoft phải **truy cập được link tạm từ internet** (Q-03). Nếu không → case Word/Excel hiển thị lỗi bộ xem; case thiết kế đủ, ghi `Blocked (Q-03)` khi chạy (không `Chờ`).
- **Hạ tầng Dev cần cung cấp (Q-19):** (1) môi trường cho Microsoft; (2) link hết hạn / file không còn trên Zalo / lấy file chậm > 15 giây có kiểm soát; (3) tin không dung lượng; (4) tin Đang gửi / Lỗi gửi ổn định; (5) tin gửi trước triển khai; (6) lấy link tạm + kiểm TTL 5 phút; (7) hủy liên kết / gỡ phân công / thu quyền có kiểm soát. Thiếu mục nào → case liên quan `Blocked`.

### 3.2 Tài khoản, vai trò, hội thoại (tên cụ thể — writer dùng đúng tên, không để placeholder)

| Mã | Đối tượng | Chi tiết | Dùng cho |
| --- | --- | --- | --- |
| W1 | Workspace test | 1 workspace, cô lập khỏi DXTG / DTNH / DLGT (dùng hội thoại riêng cho XTFL) | Mọi case |
| ADM | Nhân sự **Trần Quản Trị** | Quyền quản trị W1: thu quyền xem, gỡ phân công, hủy liên kết, tạo nhóm | AC-45, BR-36, BR-05 |
| A | Nhân sự **Hoàng Minh Anh** | User chính: xem được hội thoại của T1 (B, C, N1…) theo phân quyền | Mọi case (Given "user A") |
| A2 | Nhân sự **Lý Thanh Tâm** | Phiên thứ 2 / người bị mất quyền xem / bị gỡ phân công (ADM thu rồi khôi phục) | AC-45[2], Q-06, đa phiên |
| E | Nhân sự **Đặng Thu Hà** | Gửi tin file từ Zalo Chat (AC-13[3], AC-40[2]) | Người gửi, nguồn tin |
| U0 | Nhân sự **Phan Quốc Khánh** | **Không** có quyền xem hội thoại của T1 | Ma trận quyền (BR-05) |
| T1 | TK Zalo **"Mingi Store"** (T1a) | CONNECTED, ổn định; dùng cho phần lớn case | Chính |
| T2 | TK Zalo **"Mingi Store 2"** | Dùng riêng cho ngắt kết nối (có thể nối lại) | AC-43, AC-45[3], BR-35 |
| T3 | TK Zalo **"Mingi Store 3"** | Dùng riêng cho **hủy liên kết** (một chiều, làm cuối, liên kết lại sau) | AC-45[4] |
| B | Khách **Bùi Gia Bảo** | Hội thoại cá nhân `CV-B` với T1. Tên gợi nhớ ban đầu **B2 = "Anh Bảo - HĐ"**; đổi thành **B3 = "Anh Bảo - Báo giá"** ở AC-16 rồi **khôi phục**. Dữ liệu đổi tạm (case tự đổi, tự khôi phục): avatar Zalo **AV-1** (hiện tại) → **AV-2** (ảnh khác hẳn AV-1, có sẵn trong app Zalo của B) ở [XTFL_095]; tên gợi nhớ dài 60 ký tự **"Anh Bảo - Phòng Mua hàng chi nhánh Hà Nội - Hợp đồng khung 2026"** ở [XTFL_287] → khôi phục B2 | Chính |
| C | Khách **Cao Thị Chi** | Hội thoại `CV-C` với T1; tên gợi nhớ **C2 = "Chị Chi - Kế toán"**; dùng cho AC-12[2] (đổi hội thoại), AC-21[3] (thông báo), AC-46 | |
| D | Thành viên **Đinh Văn Dũng** | Tên Zalo **D1 = "Đinh Văn Dũng"**, **chưa có** tên gợi nhớ. Đổi tạm tên Zalo thành **"Đinh Văn Dũng XT"** ở [XTFL_096] rồi khôi phục D1 | AC-13[2], AC-15, BR-21 |
| N1 | Nhóm **"Nhóm Hợp đồng Q4"** | Thành viên: T1, C, D (+ E tham gia qua Zalo Chat); T1 còn trong nhóm | AC-13, AC-15, AC-40 |
| N2 / N3 / N4 | Nhóm chỉ-đọc | **"Nhóm Đối tác - T1 đã rời"** (T1 rời), **"Nhóm Đối tác - T1 bị xóa"** (T1 bị xóa khỏi nhóm), **"Nhóm Đối tác - đã giải tán"** (giải tán); mỗi nhóm có tin file F5.docx đã gửi trước đó. **N3 / N4 (Q-31):** trước khi chạy [XTFL_164], [XTFL_165] (và [XTFL_163] cho N2), Dev / QA xác nhận Zalo còn cho Gopany lấy file của tin cũ trong nhóm; nếu không lấy được, case rơi vào BR-10 (TOAST-02 + tự tải) → ghi "dữ liệu chưa đạt" ở Note, **không đổi Expected** | AC-44, BR-05 |
| K2 | Khách **Ngô Bảo Châu** | Hội thoại `CV-K2` với **T2** | AC-43, AC-45[3] |
| K3 | Khách **Vũ Khánh Linh** | Hội thoại `CV-K3` với **T3** | AC-45[4] |
| K5 | Khách **Hồ Ngọc Diệp** | Hội thoại `CV-K5` với T1: **chưa gán** nhân sự, đứng **vị trí thứ 5** trên danh sách; có tin **F1.pdf do K5 gửi** từ app Zalo; trong lúc chạy không khách nào khác gửi tin cho T1 | AC-47, BR-39 ([XTFL_127], [XTFL_289]) |
| Q-DEV | Tài khoản/script Dev | Tạo tin không dung lượng, link hết hạn, chậm > 15 giây, Đang gửi/Lỗi gửi (Q-19) | AC-04[4], 07, 09, 10, 43 |

- Hội thoại phải **riêng cho XTFL**: không dùng chung hội thoại của DXTG/DTNH/NR khác. Mỗi hội thoại ghi rõ T1/T2/T3 + vị trí trên danh sách ở Precondition.
- **Ảnh dạng file** (`.jpg/.jpeg/.png`) **chỉ tạo được từ app Zalo hoặc do khách gửi** (popup Gửi tập tin của Gopany chỉ nhận `.PDF .DOC .DOCX .XLS .XLSX .PPT .PPTX .TXT .ZIP .RAR` — Z13 `ZDL:41`; Đ-08 intake). Vì vậy mọi tin ảnh dạng file trong plan này do **khách B/C gửi từ app Zalo** hoặc **T1 gửi từ app Zalo** (AC-13[4]). Tệp Word/Excel/PDF lớn hơn 5 MB gửi từ Gopany chỉ được khi Z13 (DLGT) đã triển khai (ngưỡng 25 MB/tệp); nếu chưa, khách B gửi từ app Zalo.

#### 3.2.1 Tin cố định theo hội thoại và người gửi (bổ sung 18/12 — theo file case gộp)

Mặc định: **mọi tin file trong `CV-B` do khách B "Bùi Gia Bảo" gửi bằng chức năng gửi tệp của app Zalo, trạng thái Đã nhận**, trừ dòng ghi khác dưới đây hoặc bản sao §3.3.3. Khi một hội thoại có nhiều tin cùng tên (vd F1.pdf lặp do [XTFL_006], [XTFL_040], [XTFL_041], [XTFL_048] tạo thêm), case chọn đúng tin theo **người gửi** ghi ở bảng.

| Hội thoại | Tin | Người gửi / cách gửi | Case dùng |
| --- | --- | --- | --- |
| CV-B | F1.pdf, F5.docx, F6.xlsx, F7.png, F8.pdf, F13.pdf, F16.jpg, F28.pdf, FX19 (tên ~200 ký tự), FX20 `Báo giá 🚀 Quý 4 – bản cuối.pdf` (và các tệp §3.3.1 / §3.3.2 khác khi case nêu) | Khách B, gửi tệp từ app Zalo | Phần lớn case; danh sách tối thiểu cho [XTFL_086], [XTFL_100], [XTFL_312]–[XTFL_315], [XTFL_322] |
| CV-B | Tin văn bản **"Tin M - XTFL"** | Khách B, app Zalo | [XTFL_100], [XTFL_101], [XTFL_102] (nội dung soạn tạm "Nháp XTFL AC19") |
| CV-B | Tin ảnh **`ANH-B1`** — JPG ~1 MB, 1600×1200, gửi qua **mục ảnh** (hiển thị ảnh trực tiếp, không phải thẻ file) | Khách B, app Zalo | [XTFL_254], [XTFL_255], [XTFL_256] (regression R4, đặt cạnh F7.png dạng file) |
| N1 "Nhóm Hợp đồng Q4" | F1.pdf | **C "Cao Thị Chi"** gửi tệp từ app Zalo (A đặt tên gợi nhớ "Chị Chi - Kế toán") | [XTFL_081] (AC-13[1]), [XTFL_259] |
| N1 | F5.docx (~1 MB, 8 trang) | **D "Đinh Văn Dũng"** gửi tệp từ app Zalo (chưa có tên gợi nhớ) | [XTFL_082] (AC-13[2]) |
| N1 | `F1_GUI_TU_ZALOCHAT.pdf` (nội dung = F1.pdf) | **E "Đặng Thu Hà"** gửi từ Zalo Chat (popup Gửi tập tin) | [XTFL_040], [XTFL_083] (AC-13[3]) — xem ghi chú §3.3.3 |
| N1 | F7.png (~1 MB, 2400×1600) | **T1 "Mingi Store"** gửi tệp từ **app Zalo** trên thiết bị đăng nhập T1 | [XTFL_084] (AC-13[4]) |
| N1 | Tin văn bản **"XTFL-P7 tin M"** | C, app Zalo (nhờ C gửi trước bước 1 nếu chưa có) | [XTFL_259] (nháp tạm "XTFL-P7 R7 nhap 😀") |
| N1 | `F1_DXTG.pdf` (nội dung = F1.pdf, ~2 MB) | **A** gửi từ Zalo Chat; C đã mở N1 trên app Zalo (avatar C dưới tin) | [XTFL_257], [XTFL_258] — NA nếu NR-DA-XEM-TIN-GUI chưa triển khai |
| CV-K5 | F1.pdf | **K5 "Hồ Ngọc Diệp"**, app Zalo | [XTFL_127], [XTFL_289] |
| CV-K2 | `F1_K2.pdf`, `F1_K2_DONG_BO.pdf` | K2 "Ngô Bảo Châu", app Zalo (xem §3.3.3) | [XTFL_076], [XTFL_077], [XTFL_091], [XTFL_123] |
| CV-B (gửi trong case) | `F5_GUI_P7.docx` (nội dung = F5.docx, ~1 MB), `F2_GUI_P7.pptx` (nội dung = F2.pptx, ~3 MB) — có sẵn trên máy test | **A** gửi qua popup Gửi tập tin trong case | [XTFL_261] (regression R9; không kiểm giới hạn gửi) |

- Bản sao `F1_R5.pdf` (đề xuất của part P7) **không cần** — case gốc P7-605 đã bỏ do trùng [XTFL_045]–[XTFL_049].

### 3.3 Bộ file mẫu (khai báo MỘT chỗ — writer KHÔNG định nghĩa lại)

- **Quy ước:** 1 MB = 1.048.576 byte (GA-01). **10 MB = 10.485.760 B; 5 MB = 5.242.880 B.** Tệp biên tạo **đúng theo byte** (tạo từ tài liệu thật rồi đệm cuối tệp tới đúng byte; **phải mở được** bằng Word/Excel/trình đọc PDF/trình xem ảnh trước khi gửi). Tệp lưu **ngoài repo** (vd `~/gopany-test-files/xtfl/`), không commit. Tên tệp trên thẻ chính là tên ghi ở cột "Tên file" (kèm đuôi đúng chữ hoa/thường). Hai tệp khác loại cùng số (vd `F13.xlsx` của AC-06 và `F13.pdf` của AC-25…) là tệp khác nhau — **luôn ghi đủ đuôi** trong Data/Steps.
- Các biên PDF/Word/Excel **trùng** bộ D13 của DLGT (`FILE-PDF-10MB-m1B/…/-p1B.pdf`, `FILE-DOCX-10MB`, `FILE-XLSX-5MB` ±1 B — `TP-CR-DUNG-LUONG-GUI-TEP` §3): cùng nội dung/byte, khác tên hiển thị; XTFL dùng tên F-code dưới đây, DLGT không kiểm xem trước.
- **Tổng số trang** ghi ở bảng là căn cứ để Expected viết "Trang 1 / N" — không lấy số khác.

#### 3.3.1 Tệp theo AC (mã F của tài liệu)

| Mã | Tên file | Định dạng | Dung lượng | Nội dung / đặc điểm | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| F1 | `F1.pdf` | PDF | ~2 MB | **6 trang** A4 dọc; mỗi trang in lớn "F1 - TRANG n/6"; có chữ chọn được (đoạn văn trang 1 và trang 3) | AC-01, 02, 03, 08, 16, 18, 24, 29…31, 40, 42, 43, 45…47 |
| F2 | `F2.pptx` | PowerPoint | ~3 MB | 3 slide | AC-01[2], 04[1] (ngoài phạm vi → tải) |
| F3 | `F3.pdf` | PDF | ~18 MB (> 10 MB) | 12 trang, mở được | AC-01[3], 04[2] |
| F4 | `F4.webp` | WebP | ~1 MB | ảnh WebP | AC-01[4], 04[3] |
| F5 | `F5.docx` | Word | ~1 MB | **8 trang**; trang 1 tiêu đề "BAO GIA F5 - TRANG 1"; có đoạn chữ đỏ đậm, bảng 3×3, 1 ảnh nhúng, số trang ở chân trang | AC-02, 11, 12, 13, 19, 24, 44, 48 |
| F6 | `F6.xlsx` | Excel | ~1 MB | **3 sheet S1, S2, S3** (S1 mặc định, thứ tự S1→S2→S3); S1!B5 = "HD-0001", ô tô nền vàng, 1 ô công thức; S2 có biểu đồ | AC-02, 13, 19, 23, 24 |
| F7 | `F7.png` | PNG | ~1 MB | **2400×1600 px** (lớn hơn vùng nội dung); chữ "X" tại ~25%/30% từ trái/trên, chữ "Y" tại ~70%/60% (làm chi tiết X, Y) | AC-02[4], 13[4], 19, 24[4], 33, 34, 36 |
| F8 | `F8.pdf` | PDF | ~9 MB | **30 trang** nặng (ảnh độ phân giải cao, tải lâu) | AC-03, 12, 20 |
| F9 | `F9.pdf` | PDF | **tin không có dung lượng** | Nội dung = F1.pdf; Dev tạo tin không mang dung lượng (Q-19 mục 3) | AC-04[4], BR-08 |
| F10 | `F10.docx` | Word | **10.485.760 B** | đúng 10 MB, mở được | AC-06[1] |
| F11 | `F11.docx` | Word | **10.485.761 B** | +1 B | AC-06[2] |
| F12 | `F12.xlsx` | Excel | **5.242.880 B** | đúng 5 MB | AC-06[3] |
| F13 | `F13.xlsx` | Excel | **5.242.881 B** | +1 B | AC-06[4] |
| F14 | `F14.pdf` | PDF | **10.485.760 B** | đúng 10 MB, mở được | AC-06[5] |
| F15 | `F15.pdf` | PDF | **10.485.761 B** | +1 B | AC-06[6] |
| F16 | `F16.jpg` | JPEG | **10.485.760 B** | đúng 10 MB, mở được | AC-06[7] |
| F17 | `F17.jpg` | JPEG | **10.485.761 B** | +1 B | AC-06[8] |
| F18 | `F18.pdf` | PDF | ~2 MB | Nội dung = F1 (6 trang); **tin gửi trước thời điểm triển khai** (Dev/dữ liệu cũ, Q-19 mục 5) | AC-10 |
| F13 (PDF) | `F13.pdf` | PDF | ~3 MB | **20 trang** A4 dọc, mỗi trang "F13 - TRANG n/20" | AC-20, 22, 25, 26, 28, 39 |
| F19 | `F19.pdf` | PDF | ~1 MB | 4 trang; **trang 1 dọc** (A4) | AC-27[1] |
| F20 | `F20.pdf` | PDF | ~1 MB | 3 trang; **trang 1 ngang** (A4 landscape) | AC-27[2] |
| F21 | `F21.pdf` | PDF | ~1 MB | 3 trang; trang 1 dọc A5, **trang 2 dọc A3 (lớn hơn trang 1)**, trang 3 A4 | AC-27[3] (Chờ Q-11) |
| F22 | `F22.pdf` | PDF | ~2 MB | 2 trang **ảnh scan, không có chữ** | AC-31[2] |
| F23 | `F23.pdf` | PDF | ~1 MB | 3 trang; **link L** ("Link L" → `https://example.org/xtfl-link-l`) tại trang 2 | AC-31[3] |
| F24 | `F24.png` | PNG | ~20 KB | **320×200 px** (nhỏ hơn vùng nội dung) | AC-35 |
| F25 | `F25.docx` | Word | ~0,6 MB | Bản F5.docx bị **cắt mất phần cuối** (hỏng) | AC-37[1] |
| F26 | `F26.xlsx` | Excel | ~1 MB | Bản F6.xlsx **có mật khẩu mở** (mật khẩu ghi sổ test data, không viết vào case) | AC-37[2] |
| F27 | `F27.xlsx` | Excel | ~3 MB | 1 sheet cực lớn/định dạng phức tạp, mục tiêu **vượt khả năng hiển thị** của bộ xem Microsoft — Dev/QA xác minh thực tế trước (nếu Microsoft vẫn đọc được thì ghi "dữ liệu chưa đạt", không đổi Expected) | AC-37[3] |
| F28 | `F28.pdf` | PDF | ~1 MB | PDF **hỏng** (cắt mất bảng tham chiếu cuối tệp) | AC-38[1] |
| F29 | `F29.pdf` | PDF | ~1 MB | Tệp **.docx đổi đuôi thành .pdf** | AC-38[2] |
| F30 | `F30.pdf` | PDF | ~1 MB | PDF **có mật khẩu mở** | AC-38[3] |
| F31 | `F31.png` | PNG | **0 byte** | Tệp rỗng; Dev tạo tin file 0 byte (Zalo có thể không cho gửi — Q-19) | AC-38[4] |
| F32 | `F32.pdf` | PDF | ~1 MB | 2 trang; **trang 1 có ô nhập liệu Q** (textbox AcroForm) | AC-31[4] |
| F33 | `F33.pdf` | PDF | ~8 MB | **300 trang**, mỗi trang in "F33 - TRANG n/300" | AC-32 |

#### 3.3.2 Tệp bổ sung của QA (mã FX — phủ định dạng/biên chưa có trong AC)

| Mã | Tên file | Dung lượng | Đặc điểm | Dùng cho |
| --- | --- | --- | --- | --- |
| FX01 | `FX01.doc` | ~1 MB | Word 97-2003, 2 trang, trang 1 "FX01 - TRANG 1" | T61-1 (`.doc`), BR-06 |
| FX02 | `FX02.xls` | ~1 MB | Excel 97-2003, 2 sheet "SA", "SB" | T61-2 (`.xls`) |
| FX03 | `FX03.jpeg` | ~1 MB | JPEG đuôi **`.jpeg`**, 1600×1200 | T61-4 (`.jpeg`) |
| FX04 | `FX04.png` | **10.485.760 B** | PNG đúng 10 MB (ảnh nén + đệm cuối) | T61-4 biên PNG |
| FX05 | `FX05.png` | **10.485.761 B** | +1 B | T61-4 biên PNG |
| FX06 | `FX06.doc` | **10.485.760 B** | `.doc` đúng 10 MB | T61-1 biên `.doc` |
| FX07 | `FX07.doc` | **10.485.761 B** | `.doc` +1 B | T61-1 biên `.doc` |
| FX08 | `FX08.xls` | **5.242.880 B** | `.xls` đúng 5 MB | T61-2 biên `.xls` |
| FX09 | `FX09.xls` | **5.242.881 B** | `.xls` +1 B | T61-2 biên `.xls` |
| FX10 | `FX10.jpeg` | **10.485.760 B** | `.jpeg` đúng 10 MB | T61-4 biên `.jpeg` |
| FX11 | `F10m.docx` / `F12m.xlsx` / `F14m.pdf` / `F16m.jpg` | **−1 B**: 10.485.759 / 5.242.879 / 10.485.759 / 10.485.759 | Biên dưới 1 byte cho 4 loại | AC-06 (biên) |
| FX12 | `FX12.PDF` | ~1 MB | Đuôi **in hoa** `.PDF` (nội dung = F1) | AC-05 / T61 hoa-thường |
| FX13 | `FX13.JPG` | ~1 MB | Đuôi **in hoa** `.JPG` | T61-4 hoa-thường |
| FX14 | `FX14.Docx` | ~1 MB | Đuôi **chữ hoa-thường lẫn** `.Docx` | T61-1 hoa-thường |
| FX15 | `BAO_GIA.XLSX` | ~1 MB | Nội dung = F6.xlsx, đuôi hoa `.XLSX` (đúng tên AC-05) | AC-05 |
| FX16 | `hop.dong.2026.v2.final.pdf` | ~1 MB | Tên **nhiều dấu chấm**, đuôi `.pdf` (nội dung = F1) | GA-13 |
| FX17 | `HOP_DONG_KHONG_DUOI` | ~1 MB | **Không có đuôi** (nội dung = PDF) | GA-13 → không đủ điều kiện, tải |
| FX18 | `bao-cao.docx.zip` | ~1 MB | Đuôi cuối `.zip`, có `.docx` ở giữa tên | GA-13 → tải |
| FX19 | `FX19_` + tên dài ~200 ký tự + `.pdf` | ~1 MB | **Tên rất dài** (nội dung = F1); Zalo/hệ điều hành có thể giới hạn độ dài → ghi độ dài thực tạo được | AC-17, UI52-3 truncate |
| FX20 | `Báo giá 🚀 Quý 4 – bản cuối.pdf` | ~1 MB | Tiếng Việt có dấu + emoji + gạch dài | UI52-3, hiển thị tên |
| FX21 | Tên chứa ký tự đặc biệt của HTML (dấu và, nháy đơn/kép, dấu nhỏ hơn/lớn hơn xen kẽ chữ thường, không thành thẻ hoàn chỉnh) + `.pdf` | ~1 MB | Do khách gửi từ app Zalo (hệ điều hành có thể cấm một số ký tự → ghi tên thực tạo được) | Security: tên file hiển thị nguyên văn, không bị diễn giải |
| FX22 | `FX22.docx` | ~1 MB | **Tệp .png đổi đuôi thành .docx** | BR-33 (đổi đuôi, Word) |
| FX23 | `FX23.docx` | ~1 MB | Word **có mật khẩu mở** | BR-33 (mật khẩu, Word) |
| FX24 | `FX24.jpg` | ~1 MB | Tệp **.pdf đổi đuôi thành .jpg** | BR-34 (đổi đuôi, ảnh) |
| FX25 | `FX25.png` | ~1 MB | PNG **hỏng** (cắt giữa dữ liệu ảnh) | BR-34 (hỏng, ảnh) |
| FX26 | `FX26.png` | ~1 MB | **Tệp văn bản HTML đổi đuôi thành .png** (mô tả bằng lời, không đính payload) | Security: trạng thái lỗi 5.6, không thực thi nội dung |
| FX27 | `FX27.pdf` | ~1 MB | PDF có **hành động tự chạy khi mở** (mô tả bằng lời); hiển thị trang bình thường | Exploratory/security: không ảnh hưởng Trình xem (Expected chỉ khẳng định BR-27) |
| FX28 | `FX28.jpg` | ~3 MB | JPEG **4000×3000 px có EXIF xoay 90°** (hiển thị dọc ở trình duyệt) | GA-12 |
| FX29 | `FX29.png` | ≤ 10 MB | PNG **12000×8000 px** (pixel rất lớn, nén tốt) | GA-12, ảnh lớn |
| FX30 | `FX30.png` | ~0,5 MB | PNG dọc dài **800×6000 px** | Kéo ảnh dài, mức 1 |
| FX31 | `FX31.pdf` | ~0,3 MB | PDF **1 trang** (hiển thị "Trang 1 / 1") | Biên số trang |
| FX32 | `FX32.pdf` | ~2 MB | 12 trang; **trang 2 rộng hơn vùng nội dung ở mức 1** (A3 ngang) | Q-11 / cuộn ngang |

**Bổ sung 18/12 (đề xuất của writer khi gộp), đã có case theo quyết định Hồng 18/12** — nhóm A mục A.8 `[XTFL_265]`–`[XTFL_269]`, nhóm B mục B.8 `[XTFL_323]` (số 18/12 = 315; hai tệp cùng lớp tương đương gộp một case). Tất cả do khách B gửi tệp từ app Zalo vào `CV-B`, trạng thái Đã nhận, ≤ 10 MB (trừ khi ghi khác).

| Mã | Tên file | Dung lượng | Đặc điểm | Dùng cho |
| --- | --- | --- | --- | --- |
| FX33 | `FX33.pdf` | ~1 MB | 5 trang A4 dọc, mỗi trang in "FX33 - TRANG n/5"; **trang 1 là mục lục có link nội bộ** "Đi tới trang 4" trỏ tới trang 4 cùng file (không phải link web) | Q-35 — **[XTFL_269]** (A, UI54-1 · AC-02[3], `Chờ Q-35`, KHÔNG tính phủ) |
| FX34 | `FX34.xlsx` | ~1 MB | Tệp **.pdf đổi đuôi thành .xlsx** | BR-33 vế đổi đuôi cho **Excel** (Word FX22 ở [XTFL_146]) — **[XTFL_268]** (A, BR-33 · BR-06 · T61-2 · GA-03); cần bộ xem Microsoft → `Blocked (Q-03)` khi chạy |
| FX35 | `FX35.png` | ~1 MB | Ảnh **JPEG đổi đuôi thành .png** | **[XTFL_323]** (B, ĐO & GHI; số 18/12 = 315): trình duyệt có thể vẫn đọc được → ghi nhận hiển thị ảnh hay trạng thái lỗi 5.6 (BR-34 không nêu trường hợp này) |
| FX36 | `FX36.gif` | ~1 MB | Ảnh GIF động, gửi bằng **gửi tệp** (hiển thị thẻ file) | OOS-NEG `ZXT:38`: không tooltip, click tải + TOAST-01 — **[XTFL_265]** (cùng FX37) |
| FX37 | `FX37.heic` | ~1 MB | Ảnh HEIC (chụp từ iPhone), gửi bằng gửi tệp | OOS-NEG `ZXT:38` — **[XTFL_265]** |
| FX38 | `FX38.txt` | ~5 KB | Văn bản thuần tiếng Việt có dấu | OOS-NEG `ZXT:39` — **[XTFL_266]** (cùng FX39) |
| FX39 | `FX39.rar` | ~1 MB | Nén RAR chứa F1.pdf | OOS-NEG `ZXT:39` — **[XTFL_266]** |
| FX40 | `FX40.mp4` | ~3 MB | Video 10 giây, gửi bằng gửi tệp | OOS-NEG `ZXT:39` (video) — **[XTFL_267]** (cùng FX41) |
| FX41 | `FX41.mp3` | ~1 MB | Âm thanh 30 giây, gửi bằng gửi tệp | OOS-NEG `ZXT:39` (audio) — **[XTFL_267]** |

- OOS-NEG nay có: `.pptx` (F2) [XTFL_007], `.webp` (F4) [XTFL_008], `.zip` (FX18) [XTFL_010], `.gif`/`.heic` [XTFL_265], `.txt`/`.rar` [XTFL_266], video/audio [XTFL_267]. **`.ppt` (PowerPoint 97-2003, `ZXT:39`) chưa có tệp mẫu và chưa có case** — cùng lớp tương đương với `.pptx` (F2) nên không bổ sung; nếu Hồng muốn phủ riêng thì thêm tệp `FX42.ppt` và giao writer. Nếu app Zalo tự chuyển GIF / video sang dạng tin ảnh / video (không ra thẻ file) → ghi "không dựng được thẻ file" và bỏ tệp đó, không viết case.

#### 3.3.3 Bản sao dành riêng cho case đổi trạng thái (mỗi case một tin riêng — case KHÔNG dựa state do case khác dựng)

| Tên file (nội dung = F1.pdf, ~2 MB) | Trạng thái tin / nguồn | Hội thoại | Dùng cho |
| --- | --- | --- | --- |
| `F1_THU_HOI.pdf` | Tin **đã thu hồi** (trước khi test) | CV-B | AC-41[1], BR-03 |
| `F1_XOA.pdf` | Tin **đã xóa** (trước khi test) | CV-B | AC-41[2], BR-03 |
| `F1_THU_HOI_DANG_MO.pdf` (×2: bản dự phòng `…_2`) | Tin còn nguyên; case tự **thu hồi khi Trình xem đang mở** (không khôi phục được → mỗi lần chạy 1 tin) | CV-B | AC-45[1], BR-36 |
| `F1_THU_HOI_MAT_NGUON.pdf` | Tin đã thu hồi **và** file không còn trên Zalo | CV-B | Đ-05 intake, BR-03 + BR-10 |
| `F1_HET_HAN.pdf` | Link file **hết hạn** (Dev) | CV-B | AC-09[1] |
| `F1_MAT_NGUON.pdf` | File **không còn trên Zalo** (Dev) | CV-B | AC-09[2] |
| `F8_CHAM.pdf` (nội dung = F8.pdf, ~9 MB) | Lấy file **chậm > 15 giây** (Dev giả lập hoặc throttle có kiểm soát) | CV-B | AC-09[4], BR-11 |
| `F1_LOI_GUI.pdf` / `F1_DANG_GUI.pdf` | Tin **Lỗi gửi** / **Đang gửi** do A gửi từ Zalo Chat (offline/chặn mạng để giữ trạng thái; hoặc Dev) | CV-B | AC-07[1][2] |
| `F1_K2.pdf`, `F1_K3.pdf` | Tin bình thường, đã nhận | CV-K2 (T2) / CV-K3 (T3) | AC-43, AC-45[3][4] |
| `F1_MAT_QUYEN.pdf` | Tin bình thường | CV-B (A2 bị thu quyền rồi khôi phục) | AC-45[2], Q-06 |
| `F1_GUI_TU_ZALOCHAT.pdf` | Tin do **E gửi từ Zalo Chat** | N1 | AC-13[3], AC-40[2] (đồng bộ tên với "F1.pdf" ở Expected: tên hiển thị trên thẻ là tên này). **AC-13[3] trong tài liệu dùng F6.xlsx; plan dùng bản PDF này để tách khỏi Q-03** (quy tắc người gửi không phụ thuộc loại file) — [XTFL_083] |
| `F1_CHUYEN_TIEP.pdf` | Tin **chuyển tiếp** (D chuyển từ tin gốc của C vào N1). Cho AC-15 ([XTFL_092]): tin gốc C gửi ở hội thoại khác **≥ 2 ngày trước** ngày chạy, D chuyển tiếp vào N1 **trong ngày chạy** | N1 | AC-15, AC-40[4], BR-21 ([XTFL_096]) |
| **Bổ sung 18/12:** `F5_CU.docx` (nội dung = F5.docx, ~1 MB) và `F3_CU.pdf` (nội dung = F3.pdf, ~18 MB > 10 MB) | **Tin cũ Dev chèn**, thời điểm gửi **trước ngày triển khai** (Q-19 mục 5) | CV-B | [XTFL_064] (BR-04: xét điều kiện như tin mới — F5_CU có tooltip / mở, F3_CU không tooltip / tải). Phần Word cần Microsoft (Q-03) |
| **Bổ sung 18/12:** `F1_K2_DONG_BO.pdf` (bản sao F1.pdf, ~2 MB) | K2 gửi từ app Zalo **trong lúc T2 đang ngắt**; tin đồng bộ về sau khi T2 nối lại (case tự ngắt ≥ 3 phút rồi nối lại; ghi G1 = giờ gửi trên app K2, G2 = giờ đồng bộ) | CV-K2 (T2) | [XTFL_091] (thời gian = lúc gửi, không phải lúc đồng bộ). Cần Q-19 mục 7; hậu điều kiện T2 CONNECTED |
| **Bổ sung 18/12:** `F1_XOA_DANG_MO.pdf` (×2: bản dự phòng `…_2`) | Tin còn nguyên do B gửi; case tự **xóa khi Trình xem đang mở** (không khôi phục được → mỗi lần chạy 1 tin) | CV-B | [XTFL_120] (BR-36 / BR-37 vế xóa) |

- **Ghi chú cho Expected:** khi AC dùng tên "F1.pdf" cho tin có biến thể trạng thái, Expected viết theo **tên thật trên thẻ** (bảng trên), không chép "F1.pdf" nếu thẻ mang tên khác.

### 3.4 Dữ liệu thời gian (AC-14) và tin đặc biệt

- Ngày hiện tại thay đổi → **không** hard-code "19/11/2026". Chuẩn bị 3 tin file nội dung F1.pdf trong `CV-B`: **T-HN** (gửi **trong ngày chạy**), **T-HQ** (gửi **ngày liền trước ngày chạy**, tạo trước 1 ngày, tránh sát nửa đêm), **T-CU** (gửi **trước ngày liền trước** ≥ 2 ngày; dùng tin cũ có sẵn hoặc đổi giờ máy của A tiến lên rồi khôi phục). Ghi **ngày giờ thật** của từng tin vào Data khi chạy; Expected viết theo mẫu "Hôm nay lúc HH:mm / Hôm qua lúc HH:mm / dd/MM/yyyy lúc HH:mm" với **HH:mm lấy từ thời gian hiển thị của chính tin trong khung chat** (GA-06: giờ trình duyệt, 24 giờ; không kiểm qua nửa đêm khi đang mở).
- **Tin không dung lượng, Đang gửi/Lỗi gửi, trước triển khai, link hết hạn/mất nguồn, chậm > 15 giây, TK mất kết nối/hủy liên kết, thu quyền/gỡ phân công:** cần Dev (Q-19). Chưa có → case `Blocked` (không `Chờ`).
- **Tên gợi nhớ B2 → B3 (AC-16):** khôi phục B2 sau case.
- **Tab thứ hai (AC-16, AC-21):** dùng cùng tài khoản A ở tab/cửa sổ khác.

### 3.5 Quy tắc tenant / dữ liệu

- Không bật `multi-tenant-isolation` (intake): dữ liệu trong W1. Ca "link tạm không dùng chéo workspace/tài khoản" thuộc `security-test` — nhóm B nếu spec không nêu rõ (BR-26 chỉ nêu TTL, không chứa tên/người gửi, link mới mỗi lần, không link gốc Zalo).
- Không dùng dữ liệu production thật; file mẫu là nội dung giả lập. Mật khẩu của F26/F30/FX23 ghi ở sổ test data ngoài repo.
- Case bảo mật mô tả bằng lời ("chuỗi/tên có ký tự đặc biệt của HTML", "tệp HTML đổi đuôi"), **không viết payload nguyên dạng** (brief §5).
- Automation: không cấu hình → không dùng REST-assured/Karate/Playwright ở Phase 4/5; bước thiết kế viết để sau này chuyển Playwright. Evidence: ảnh chụp/quay màn hình tại bước kiểm Expected; ảnh DevTools Network cho BR-26/BR-27/AC-48.

## 4. Entry / Exit criteria

- **Entry (execution):** (không có FEAT → không có `deps.qa`)
  - Tính năng xem trước đã deploy lên env `*.gopany.test`; bộ xem Microsoft truy cập được link tạm (Q-03) — nếu không, case Word/Excel `Blocked`.
  - Bộ file §3.3 đã tạo đúng byte, mở được; bộ tài khoản/hội thoại §3.2 đã dựng; có DevTools/giám sát mạng, throttle/offline.
  - Hạ tầng Dev §3.1 (Q-19) sẵn sàng cho nhóm case tương ứng; DLGT (Z13) đã deploy hoặc dùng khách B gửi từ app Zalo cho file > 5 MB.
  - Video baseline "giữ hành vi hiện tại" đã quay trên bản trước triển khai (§3.1); cửa sổ W-HEP 1280×1024 đặt được; dữ liệu N2/N3/N4 đã xác nhận lấy được file (Q-31).
  - **Q-37 có đáp án trước khi chạy Round 1 phần ảnh dạng file** (A.6): nếu BA chọn "căn giữa, hiển thị trọn" (BR-29) thì sửa Expected [XTFL_222], [XTFL_223], [XTFL_227], [XTFL_234] trước; chưa có đáp án → vế vị trí ảnh khi về mức 1 vẫn `Chờ Q-37`, các vế khác chạy bình thường.
  - Test-DESIGN (case) shift-left, không chờ các điều kiện trên.
- **Exit (sign-off)** (repo không có `projectConfig.qa.exitCriteria` → dùng ngưỡng chuẩn template):
  - AC coverage = 100%: **AC-01…AC-49 mỗi AC ≥ 1 case** (AC-49 từ 21/12); **BR-01…BR-39 mỗi BR ≥ 1 case** (case `Chờ Q-nn` KHÔNG tính phủ; liệt kê riêng, chốt khi Q được trả lời). Thiết kế hiện đạt 48/48 AC, 39/39 BR có ≥ 1 case nhóm A không Chờ (review loop 0). **Phủ một phần** (ghi rõ trong báo cáo sign-off; theo ma trận BR / AC của file case): BR-26 ((a)(c)(d) `Chờ Q-05`), BR-27 (vế dịch vụ xem tài liệu khác + tập tên miền "bên ngoài" `Chờ Q-20`), BR-28 + AC-27[3] ("các trang khác cùng tỷ lệ trang 1" `Chờ Q-11`), BR-39 (vế mạng "không gửi yêu cầu lên Zalo" `Chờ Q-26`, chỉ nhóm B), **AC-33[2] vế vị trí ảnh + BR-29 vế "về mức 1 tại điểm lệch tâm"** (`Chờ Q-37`).
  - **Q-37 — mâu thuẫn nội tại tài liệu** (AC-33[2] `ZXT:287` / T63-3, T63-4 `ZXT:184-185` "giữ chi tiết tại vị trí con trỏ khi về mức 1" vs BR-29 `ZXT:224` "mức 1 ảnh căn giữa, hiển thị trọn"): vế vị trí ảnh khi về mức 1 ở [XTFL_222], [XTFL_223], [XTFL_227], [XTFL_234] ghi `Chờ Q-37`, KHÔNG tính phủ (sửa MF-1 của review loop 0). **Không được sign-off khẳng định AC-33 / BR-29 "đã phủ đủ"** khi Q-37 chưa có đáp án; khi BA chốt → sửa Expected theo đáp án (và đề nghị BA sửa câu tài liệu bị lật) rồi chạy lại 4 case.
  - Blocking severity pass = 100%; open critical defects = 0.
  - Evidence đầy đủ cho mọi case pass.
  - **Hard gate `security-test`:** pass toàn bộ case bảo mật nhóm A — link tạm BR-26 [XTFL_150]–[XTFL_154] (cần Q-03 + Q-19 mục 6), BR-27 [XTFL_158], [XTFL_159] (khẳng định "không request tới bộ xem Microsoft"; vế dịch vụ xem tài liệu khác ở chính 2 case này + vế tên miền [XTFL_160] `Chờ Q-20`), quyền BR-05 [XTFL_121], [XTFL_122], [XTFL_161], [XTFL_162] (+ [XTFL_163]–[XTFL_165] nhóm chỉ đọc); `Chờ Q-05` [XTFL_155]–[XTFL_157], `Chờ Q-06` [XTFL_166], [XTFL_167] ghi là phần chưa phủ. Nhóm B bổ trợ (ghi nhận, không chặn gate): [XTFL_289], [XTFL_291]–[XTFL_295], [XTFL_302]. Không có rò rỉ link / quyền mở.
  - **Hard gate `cross-service-e2e`:** ≥ 1 case Word và ≥ 1 case Excel qua bộ xem Microsoft thật pass ([XTFL_136], [XTFL_128], [XTFL_129]) + E2E PDF/ảnh từ tin Zalo thật pass ([XTFL_039]–[XTFL_042], [XTFL_084], [XTFL_123], [XTFL_124], [XTFL_168]).
  - **Sign-off có điều kiện (Hồng quyết 18/12):** **Q-03 chặn thực thi 66 case (60 nhóm A)** — gần như toàn bộ A.4 + bước Word/Excel ở A.1, A.2, A.3, A.7; nếu Q-03 chưa xử lý thì hard gate `cross-service-e2e` và các case link tạm BR-26 **chưa chứng minh được** → sign-off chỉ có điều kiện, ghi rõ phần chưa chứng minh. **Q-19 chặn thực thi 47 case** (theo 7 mục §3.1) → `Blocked (Q-19 mục n)`, liệt kê theo mục trong báo cáo.
  - Case `Blocked` (Q-03, Q-19) và `Chờ` (Q-01, Q-05, Q-06, Q-11, Q-20, Q-22, Q-23, Q-26, Q-35, Q-36, Q-37 — chốt 22 case = A 20 / B 2 (18/12); **sau v1.0.1 21/12: 27 = A 25 / B 2** (thêm Q-40 1 [XTFL_242] · Q-41 4 [XTFL_270], [XTFL_271], [XTFL_273], [XTFL_274]): Q-01 1 · Q-05 3 · Q-06 2 · Q-11 2 · Q-20 4 · Q-22 2 · Q-23 1 · Q-26 1 · Q-35 1 · Q-36 1 · Q-37 4; danh sách theo mục "Thống kê" của file case) ghi vào báo cáo sign-off là phần chưa phủ.
  - **Q-34 theo dõi:** [XTFL_168], [XTFL_187], [XTFL_188] khẳng định "trang 1 hiển thị trọn" (thấy đủ 4 mép) theo chữ BR-28; nếu BA trả lời thanh công cụ nổi **được che** đáy trang → sửa Expected 3 case trước khi kết luận.

## 5. Rủi ro / lane

- **Lane:** high-risk (intake: 4 flag `security-test`, `cross-service-e2e`, `regression-scope`, `flaky-risk` → ≥ 4 và 2 hard gate). Hồng chốt giữ high-risk + shift-left Phase 2–3 (brief §7.1).
- **Hard gates chạm:**
  - `security-test` — lối truy cập file mới cho **bên thứ ba** (link tạm cho bộ xem Microsoft, `ZXT:221` BR-26): hết hiệu lực 5 phút, không chứa tên file/người gửi, link mới mỗi lần, không lộ link gốc Zalo; PDF/ảnh không gửi ra ngoài (BR-27); quyền xem trước như quyền tải (BR-05, AC-43/44/45).
  - `cross-service-e2e` — Gopany ↔ Zalo ↔ Microsoft viewer ↔ PDF.js.
- **Flag khác:** `regression-scope` (click thẻ file đã ship), `flaky-risk` (15 giây, link 5 phút, PDF tải dần, mất kết nối, tooltip, click liên tục). **Không chạm:** `data-integrity`, `multi-tenant-isolation` (xem §3.5), `auth/payment`.

### 5.1 Rủi ro chính và cách xử lý

| Rủi ro | Xử lý trong plan |
| --- | --- |
| Microsoft không truy cập được link trên `*.gopany.test` (Q-03) → case Word/Excel chỉ kiểm được "mở Trình xem + lỗi bộ xem" | Thiết kế đủ; ghi `Blocked (Q-03)`; Expected assert chỉ phần GA-03 (nhúng đúng, nội dung đúng file, tiếng Việt, không có sửa/tải/in/chia sẻ) |
| Biên 10/5 MB sai do định nghĩa MB (Q-01) | GA-01 + file đúng byte; lệch thực tế → ghi quan sát vào Note, không đổi Expected |
| Đo 15 giây/real time không ổn định (flaky) | Dùng `F8_CHAM.pdf` có kiểm soát (Dev) hoặc throttle; quay màn hình có đồng hồ; quan sát đồng thời, không chuyển tab tuần tự |
| Link tạm 5 phút: hành vi sau khi mở lâu / dùng một lần / sau khi mất quyền chưa nêu (Q-05) | Phần suy ra từ NR viết đầy đủ (mới mỗi lần, không chứa tên/người gửi, hết hạn 5 phút ở AC-48); phần còn lại `Chờ Q-05` |
| Mất quyền trước khi click (Q-06) | `Chờ Q-06`, tách khỏi AC-45[2] (mất quyền **khi đang mở**, đã có kỳ vọng) |
| Esc với Word/Excel có thoát đoạn chat không (Q-02, Đ-02 với ESC) | GA-02: Esc không đóng Trình xem và không thoát đoạn chat; PDF/ảnh Esc chỉ đóng Trình xem (nhóm A cho PDF/ảnh) |
| Giới hạn gửi file 5 MB (NR) lệch với 25/30 MB (Z13) (Đ-01 / Q-16) | Không đổi ngưỡng xem trước; dữ liệu file 10–25 MB dùng làm fixture AC-06 [2][4][6][8]; không viết case "giới hạn gửi" (DLGT lo) |
| Thu hồi: THUHOI nói "không bổ sung xem trước" vs NR cho xem trước (Đ-05) | NR mới hơn → case AC-41 Trace BR-03; báo Hồng ở Ảnh hưởng chéo, không sửa case cũ |
| Ảnh dạng file chỉ tạo từ app Zalo (Đ-08) | Mọi tin ảnh do khách/T1 gửi từ app Zalo; Precondition ghi rõ nguồn |
| Tin gửi trước triển khai / Đang gửi / không dung lượng cần Dev (Q-19) | `Blocked`, không `Chờ`; không giả lập bằng cách khác |
| Hai tệp cùng "mã" khác loại (`F13.xlsx` vs `F13.pdf`) dễ nhầm | §3.3.1 ghi đủ đuôi; writer luôn viết tên đầy đủ trong Data |
| Tên file/tên người gửi hiển thị không an toàn (ký tự đặc biệt) | Case bảo mật nhóm B (FX21), mô tả bằng lời |
| **(18/12) Tài liệu tự mâu thuẫn — Q-37** (AC-33[2] / T63-3 / T63-4 vs BR-29): case khẳng định "giữ tại con trỏ" sẽ fail oan nếu hệ thống căn giữa đúng BR-29 (và ngược lại) | Vế vị trí ảnh khi về mức 1 `Chờ Q-37` ở [XTFL_222], [XTFL_223], [XTFL_227], [XTFL_234]; phần W = W1 và trạng thái icon vẫn khẳng định. **Gửi Q-37 cho BA sớm** (Hồng quyết 18/12). Ảnh hưởng Exit §4 (AC-33 / BR-29 không được khai "đủ") |
| **(18/12) Q-03 chặn 66 case (60 A), Q-19 chặn 47 case** | Sign-off có điều kiện (Hồng quyết 18/12) — §4 Exit; báo cáo sign-off liệt kê case `Blocked` theo Q-03 / Q-19 mục n |
| **(18/12) GA-14 chưa được Hồng duyệt** | Không case nào dựa GA-14; BR-27 vế tên miền / dịch vụ xem tài liệu khác `Chờ Q-20` (4 case: [XTFL_158], [XTFL_159], [XTFL_160] A, [XTFL_302] B); [XTFL_158], [XTFL_159] chỉ khẳng định "không có request tới bộ xem Microsoft" |
| **(18/12) Dữ liệu N3 / N4 có thể không lấy được file (Q-31)** | Xác nhận trước khi chạy (§3.2); không lấy được → "dữ liệu chưa đạt", không đổi Expected [XTFL_163]–[XTFL_165] |
| **(18/12) Thanh công cụ PDF nổi có thể che đáy trang 1 (Q-34)** | [XTFL_168], [XTFL_187], [XTFL_188] viết theo chữ "trọn" của BR-28; BA trả lời "được che" → sửa Expected 3 case |
| **(18/12) Trang A4 dọc mức 3 không vượt vùng nội dung ở 1920×1080 / 1366×768** | Dùng cửa sổ W-HEP 1280×1024 (§3.1) cho [XTFL_197], [XTFL_203]–[XTFL_205] |

### 5.2 Điểm vênh đã ghi (intake §4): Đ-01 (5 MB vs 25/30 MB) · Đ-02 (Esc) · Đ-03 (click vùng ngoài: trình xem file KHÔNG đóng, trình xem ảnh thường CÓ đóng — không mâu thuẫn, regression R4 không nhầm) · Đ-04 (kéo ảnh: giữ vị trí vs trở về — khác trình xem) · Đ-05 (thu hồi) · Đ-06 (tải lỗi sau TOAST-02, GA-04) · Đ-07 (tên người gửi không rút gọn 20 ký tự, GA-13 truncate theo độ rộng `ZXT:96`) · Đ-08 (ảnh dạng file).

### 5.3 Danh sách Q (từ intake §8 + Q bổ sung của planner + Q bổ sung từ Phase 3)

Nhãn: **CHẶN thực thi** = thiết kế được, chạy được khi Dev xử lý → case `Blocked`, không `Chờ`; **MỘT PHẦN** = viết phần suy ra từ NR, phần còn lại `Chờ Q-nn`; **KHÔNG CHẶN** = QA dùng GA đã duyệt, Expected như khẳng định. **Không có Q chặn toàn cục.** Tổng sau Phase 3: **39 Q**, **sau delta v1.0.1 (21/12): 44 Q** (Q-40…Q-44, không Q nào chặn toàn cục) (Q-01…Q-19 intake, Q-20 planner, Q-21…Q-39 Phase 3, Q-40…Q-44 delta — chi tiết + dòng nguồn ở intake mục "Q bổ sung từ Phase 3 (18/12)"; case liên quan đầy đủ ở mục "Câu hỏi cần chốt" của file case). Cột cuối: part (Q cũ) / ID case file gộp (Q mới).

| Q | Nội dung | Nhãn | Xử lý trong plan | Part / case chịu ảnh hưởng |
| --- | --- | --- | --- | --- |
| Q-01 | 10 MB/5 MB quy đổi nhị phân hay thập phân; "10 MB" hiển thị nhưng vượt vài byte | **MỘT PHẦN** → GA-01 | Biên ±1 B viết theo GA-01; phần (b) hiển thị/làm tròn `Chờ Q-01` | P1 |
| Q-02 | Esc với Word/Excel có thoát đoạn chat không | KHÔNG CHẶN → GA-02 | Esc không đóng Trình xem, không thoát đoạn chat; PDF/ảnh chỉ đóng Trình xem | P3 |
| Q-03 | Microsoft truy cập link tạm trên `*.gopany.test` | **CHẶN thực thi** (Dev/DevOps) | Case `Blocked (Q-03)` khi chạy. **Thực tế 66 case nhắc Q-03 (60 nhóm A)** → sign-off có điều kiện (§4, Hồng quyết 18/12) | P4 (+ P1, P2, P3, P7) |
| Q-04 | Phạm vi assert cho phần do Microsoft quyết định | KHÔNG CHẶN → GA-03 | Chỉ assert nhúng đúng, nội dung đúng file, tiếng Việt, không sửa/tải/in/chia sẻ | P4 |
| Q-05 | Link tạm: xem > 5 phút; "không trả file" là gì; dùng một lần?; sau khi mất quyền? | **MỘT PHẦN** | Phần suy ra (mới mỗi lần, không chứa tên/người gửi, hết hạn 5 phút AC-48) viết đủ; (a)(c)(d) `Chờ Q-05`; (b) ghi mã/trang thực tế vào Note | P4 |
| Q-06 | Mất quyền ngay trước khi click: kết quả | **MỘT PHẦN** | `Chờ Q-06` | P4 |
| Q-07 | Tự tải sau TOAST-02 cũng lỗi: toast nào | KHÔNG CHẶN → GA-04 | Toast lỗi tải hiện tại, không TOAST-01; không assert thứ tự/chồng | P2 |
| Q-08 | Icon Tải xuống trên thẻ Đang gửi/Lỗi gửi | KHÔNG CHẶN → GA-05 | Giữ hành vi hiện tại theo trạng thái tin | P1 |
| Q-09 | Thời gian gửi: múi giờ/nửa đêm/định dạng | KHÔNG CHẶN → GA-06 | Giờ trình duyệt VN 24 giờ; không kiểm qua nửa đêm | P3 |
| Q-10 | Tin chuyển tiếp: điều kiện/lấy file theo tin nào | KHÔNG CHẶN → GA-07 | Theo tin chuyển tiếp trong hội thoại đang mở | P1, P2, P3 |
| Q-11 | PDF: trang khác kích thước trang 1 ở mức 1 | **MỘT PHẦN** | AC-27[1][2] đủ; [3] trang 2 `Chờ Q-11` | P5 |
| Q-12 | "Phủ toàn màn Hội thoại" che vùng nào; focus | KHÔNG CHẶN → GA-08 | Ghi nhận thực tế, không assert chặt (nhóm B) | P3, P7 |
| Q-13 | Back/tải lại: điểm đến | KHÔNG CHẶN → GA-09 | Chỉ assert Trình xem đóng | P3 |
| Q-14 | Ô số trang: thập phân, 0 đầu, khoảng trắng, số rất lớn | KHÔNG CHẶN → GA-10 | Không hợp lệ → về trang đang xem; "012" = 12 | P5 |
| Q-15 | Ctrl+cuộn/cuộn ngoài vùng nội dung | KHÔNG CHẶN → GA-11 | Ghi nhận, không assert | P5, P6 |
| Q-16 | Giới hạn gửi 5 MB (NR) vs 25/30 MB (Z13) | KHÔNG CHẶN (ghi nhận) | Không đổi ngưỡng xem trước; không viết case "giới hạn gửi" | P1 |
| Q-17 | Ảnh dạng file: EXIF, pixel rất lớn | KHÔNG CHẶN → GA-12 | Chiều hiển thị mặc định của trình duyệt; ảnh lớn vẫn vừa vùng ở mức 1 | P6 |
| Q-18 | Tên không đuôi/nhiều dấu chấm/đuôi kèm khoảng trắng | KHÔNG CHẶN → GA-13 | Đuôi = sau dấu chấm cuối; không đuôi → tải | P1 |
| Q-19 | Dev hỗ trợ dữ liệu/hạ tầng test (7 mục §3.1) | **CHẶN thực thi** (Dev) | Case `Blocked` theo mục thiếu. **Thực tế 47 case nhắc Q-19** (gửi cùng Q-03) | P1, P2, P3, P4, P6 |
| **Q-20 (planner)** | BR-27 "không gửi ra hệ thống bên ngoài": tập domain **được phép** nhận request khi mở PDF/ảnh là gì (domain Gopany? CDN Zalo?) | **MỘT PHẦN** — GA-14 đề xuất **CHƯA được Hồng duyệt** (18/12) | GA-14 (đề xuất, **không dùng**): "bên ngoài" = bất kỳ domain không thuộc tập domain mà luồng tải file hiện tại dùng. Vì GA-14 chưa duyệt: vế tên miền + "dịch vụ xem tài liệu khác" của BR-27 ghi `Chờ Q-20`, KHÔNG tính phủ; chỉ khẳng định "không có request tới bộ xem Microsoft" | [XTFL_160] (A, Chờ), [XTFL_302] (B, Chờ), [XTFL_158], [XTFL_159] (vế Chờ) |
| Q-21 | BR-01 "kết quả tìm kiếm giữ nguyên hành vi" nhưng AC-42 không có nhánh này: tìm kiếm nào, kết quả có liệt kê tin file không | KHÔNG CHẶN | Khẳng định "không mở Trình xem"; kết quả không liệt kê tin file → NA kèm lý do | [XTFL_049] |
| Q-22 | Đang lấy file mà click icon Tải xuống / thẻ không đủ điều kiện: lượt lấy có dừng, Trình xem có mở, icon thẻ ra sao (BR-13) | **MỘT PHẦN** | Vế số phận lượt lấy file `Chờ Q-22` | [XTFL_071], [XTFL_072] (Chờ) |
| Q-23 | BR-14: chuyển hội thoại khi đang lấy, sau đó lượt lấy thất bại / quá 15 giây → có TOAST-02 + tự tải không; icon khi quay lại | **MỘT PHẦN** | `Chờ Q-23` | [XTFL_075] (Chờ) |
| Q-24 | BR-11 "tối đa 15 giây": sai số quanh mốc, mốc tính từ đâu | KHÔNG CHẶN | Nhóm A khẳng định "không toast trước mốc, ngay khi quá mốc" (dung sai đọc video ghi ở Note); nhóm B đo | [XTFL_057], [XTFL_281] (B) |
| Q-25 | Esc / tải lại / Back / mạng chập chờn **khi đang lấy file** (Trình xem chưa mở) | KHÔNG CHẶN | Nhóm B ghi nhận | [XTFL_282]–[XTFL_284] (B) |
| Q-26 | BR-39 / AC-47 "không gửi yêu cầu lên Zalo": request lấy file từ CDN Zalo có tính không; kiểm chứng bằng gì | **MỘT PHẦN** (chỉ nhóm B) | Hệ quả quan sát được khẳng định ở [XTFL_127]; vế tầng mạng `Chờ Q-26` | [XTFL_289] (B, Chờ), [XTFL_127] |
| Q-27 | Tên người gửi dài tại "Thông tin gửi" xử lý thế nào | KHÔNG CHẶN | Nhóm B ghi nhận (tên gợi nhớ 60 ký tự §3.2) | [XTFL_287] (B) |
| Q-28 | Click icon Tải xuống **tại Trình xem** nhiều lần liên tiếp | KHÔNG CHẶN | Nhóm B ghi nhận | [XTFL_288] (B) |
| Q-29 | Link tạm có được chứa riêng đuôi tệp (".docx") không | KHÔNG CHẶN | Chỉ ghi Note, không đổi tiêu chí pass | [XTFL_153] |
| Q-30 | Máy user / mạng không truy cập được bộ xem Microsoft: Trình xem Word/Excel hiển thị gì | KHÔNG CHẶN | Nhóm B ghi nhận | [XTFL_297] (B) |
| Q-31 | Nhóm chỉ đọc do T1 bị xóa / nhóm giải tán: Zalo còn cho lấy file tin cũ không | KHÔNG CHẶN (dữ liệu) | Xác nhận trước khi chạy (§3.2 N2/N3/N4); không lấy được → "dữ liệu chưa đạt" | [XTFL_163], [XTFL_164], [XTFL_165] |
| Q-32 | Ô số trang khi nhiều trang cùng hiển thị / ranh giới hai trang | KHÔNG CHẶN | Case A dừng khi một trang chiếm vùng nội dung; nhóm B ghi nhận | [XTFL_172], [XTFL_301] (B) |
| Q-33 | Thu phóng / điều hướng không bằng chuột (Ctrl +/−/0, pinch, PageUp/Down…) trong PDF | KHÔNG CHẶN | Nhóm B ghi nhận. **(21/12) thu hẹp:** phần "Ctrl + / − / 0 đổi zoom trình duyệt hay zoom nội dung" đã có hướng từ AC-49 (thu phóng trang → nội dung đổi kích thước theo tỷ lệ; xem Q-43c); pinch, PageUp/Down… vẫn mở | [XTFL_299], [XTFL_300] (B) |
| Q-34 | Thanh công cụ PDF nổi có được che đáy trang 1 ở mức 1; "vùng nội dung" có trừ thanh công cụ | KHÔNG CHẶN (theo dõi) | Expected theo chữ "trọn" (thấy đủ 4 mép); BA trả lời "được che" → sửa Expected 3 case | [XTFL_168], [XTFL_187], [XTFL_188] |
| Q-35 | Link **nội bộ** trong PDF: mở tab mới hay chuyển trang | **MỘT PHẦN** (từ 18/12, khi có case) | Seed FX33 (§3.3.2); vế kết quả click link nội bộ `Chờ Q-35`, KHÔNG tính phủ | [XTFL_269] (A, Chờ) |
| Q-36 | Mất kết nối khi PDF / ảnh **đã hiển thị xong**: giữ nội dung hay chuyển trạng thái lỗi (BR-35) | **MỘT PHẦN** | `Chờ Q-36` | [XTFL_252] (Chờ) |
| **Q-37** | **Mâu thuẫn nội tại tài liệu:** AC-33[2] (`ZXT:287`) / T63-3, T63-4 (`ZXT:184-185`) "về mức 1, chi tiết giữ tại vị trí con trỏ" vs BR-29 (`ZXT:224`) "mức 1 ảnh căn giữa, hiển thị trọn" — không cùng đúng khi con trỏ lệch tâm | **MỘT PHẦN — mâu thuẫn tài liệu, gửi BA sớm** (Hồng quyết 18/12) | Vế vị trí ảnh khi về mức 1 `Chờ Q-37`, KHÔNG tính phủ; W = W1 + trạng thái icon vẫn khẳng định. Ảnh hưởng Exit §4 (AC-33 / BR-29 chỉ phủ một phần). BA chọn "căn giữa" → sửa Expected 4 case + đề nghị BA sửa AC-33[2] / T63-3 / T63-4 | [XTFL_222], [XTFL_223], [XTFL_227], [XTFL_234] |
| Q-38 | Vùng xem trước trong popup "Thông tin tin nhắn" (NR-DA-XEM-TIN-GUI) cũng không tooltip / không mở Trình xem? (liên quan DXTG Q-12(c)) | KHÔNG CHẶN | Viết theo chữ BR-01 câu 1 | [XTFL_258] |
| Q-39 | Thẻ file / Trình xem hỗ trợ bàn phím (focus, Enter/Space, focus trap) | KHÔNG CHẶN | Nhóm B ghi nhận; GA-08 cho focus vào / trả | [XTFL_310] (B) |
| **Q-40** (21/12) | **AC-36 còn hiệu lực không?** BR-32 cũ (kích thước cửa sổ) bị gạch nhưng AC-36 (`ZXT1:290`) không gạch, Change Log không nhắc. (a) đổi kích thước cửa sổ giờ hành xử thế nào; (b) hai quy tắc (cửa sổ / thu phóng trang) chồng nhau ra sao; (c) ảnh / PDF ở mức ≠ 1 khi đổi cửa sổ (vế chỉ có ở BR-32 cũ) còn đúng không | **MỘT PHẦN** — GA-15 **đã duyệt 21/12** | GA-15: AC-36 còn hiệu lực theo chữ → [XTFL_240], [XTFL_241] khẳng định (chỉ sửa Trace / Nguồn); [XTFL_242] bước 4 (giữ mức 2 khi đổi cửa sổ) `Chờ Q-40`, KHÔNG tính phủ; [XTFL_309], [XTFL_318] ĐO & GHI | [XTFL_240], [XTFL_241], [XTFL_242] (Chờ), [XTFL_309], [XTFL_318] |
| **Q-41** (21/12) | **"Phóng to theo tỷ lệ" vs "mức 1 vừa vùng nội dung" (BR-28 / BR-29).** (a) mức 1 có **tính lại** theo vùng nội dung mới khi thu phóng trang (kích thước vật lý không đổi, trái AC-49[1][3]) hay giữ kích thước lúc mở rồi nhân tỷ lệ; (b) "kích thước hiển thị ban đầu" AC-49[2] = lúc mở ở 100% hay tính lại; (c) Word / Excel: khung bộ xem Microsoft có đổi kích thước theo tỷ lệ thật không; (d) thanh thông tin / thanh công cụ PDF–ảnh có co theo tỷ lệ không | **MỘT PHẦN** — GA-18 **đã duyệt 21/12** | Vế kích thước [1][3] của AC-49 với PDF / ảnh lớn / Word / Excel `Chờ Q-41`, KHÔNG tính phủ; vế [2][4] và ảnh nhỏ F24 khẳng định; không đánh Chờ hàng loạt | [XTFL_270], [XTFL_271], [XTFL_273], [XTFL_274] (Chờ); [XTFL_324], [XTFL_314] (liên quan) |
| **Q-42** (21/12) | **Phạm vi Word / Excel:** BR-32 mới chỉ nêu "PDF và ảnh dạng file"; AC-49 + Change Log nêu cả Word, Excel. Áp dụng 4 loại? Chỉ assert khung tổng thể hay cả nội dung bên trong (mức zoom Word / Excel "thuộc bộ xem Microsoft", `ZXT1:103`) | **MỘT PHẦN** — GA-16 **đã duyệt 21/12** | GA-16: áp 4 loại theo AC-49 (chi tiết, mới hơn BR-32); Word / Excel chỉ assert khung nội dung tổng thể (GA-03); `Blocked (Q-03)` khi chạy | [XTFL_273], [XTFL_274] |
| **Q-43** (21/12) | **"Tỷ lệ thuận" đo thế nào, mức nào, thao tác nào:** (a) pixel màn hình hay CSS px, sai số; (b) mức ngoài 150 / 100 / 80% (25–500%); (c) thao tác đổi thu phóng: Ctrl + "+" / "−" / "0", menu Chrome, Ctrl + cuộn **ngoài** vùng nội dung, pinch — Trình xem có chặn phím không (BR-22 chỉ chặn Ctrl + cuộn **trong** vùng nội dung) | KHÔNG CHẶN — GA-17 **đã duyệt 21/12** | GA-17: pixel màn hình, dung sai ±3% hoặc ±3 px (lấy lớn hơn); 3 mốc AC-49; case A dùng **menu Chrome**, phím ở [XTFL_299]; pinch / mức ngoài 3 mốc ĐO & GHI | [XTFL_270]–[XTFL_277], [XTFL_299], [XTFL_327] |
| **Q-44** (21/12) | **Trạng thái đi kèm khi đổi thu phóng trang:** AC-49[4] chỉ nêu "mức zoom giữ nguyên" — trang PDF đang xem / ô số trang, vị trí ảnh đã kéo, ô Excel chọn / sheet, trạng thái đang tải / lỗi 5.6, tooltip có giữ không; mở Trình xem lúc thu phóng ≠ 100% thì "mức 1" tính theo đâu | KHÔNG CHẶN — GA-19 **đã duyệt 21/12** | GA-19: chỉ ĐO & GHI, không assert; Trình xem không đóng, không toast | [XTFL_324], [XTFL_326], [XTFL_328] |

> **GA-14 vẫn CHƯA được Hồng duyệt (18/12).** Không case nào dựa GA-14 ở Trace / Expected; nếu Hồng duyệt sau, case BR-27 vế tên miền có thể chuyển từ `Chờ Q-20` sang khẳng định theo GA-14 (giao qa-test-case-writer).

## 6. Liên kết

- Test cases (**file chính để chạy**): `wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md` — 315 case hiện có (A `[XTFL_001]`–`[XTFL_269]`, B `[XTFL_270]`–`[XTFL_315]`) → **sau khi writer viết v1.0.1: 328 case, nhóm A `[XTFL_001]`–`[XTFL_277]`, nhóm B `[XTFL_278]`–`[XTFL_328]`** (kế hoạch ở mục "Cập nhật v1.0.1"); mục "Quy ước dữ liệu và điều kiện chung" (viết tắt PC-W, CC, NC, PC0, BC-P6, NỀN, VID, DLY, GL, NET, MS, LT, W-HEP) đọc trước khi chạy.
- Part gốc (chỉ làm nguồn, không chạy; ID trong part là ID part, không phải ID file chính): `wiki/qa/test-cases/_parts-NR-XEM-TRUOC-FILE/NR-XEM-TRUOC-FILE-P1…P7.md`; bảng ID part → ID file chính, case bỏ do trùng, Q tạm → Q chính thức: `wiki/qa/test-cases/_parts-NR-XEM-TRUOC-FILE/ID-MAP.md`
- Test runs: `wiki/qa/test-runs/NR-XEM-TRUOC-FILE_*.md`
- Review: `wiki/qa/reviews/REVIEW-NR-XEM-TRUOC-FILE.md` (Phase 8: loop 0 = 91.33 loop-back do MF-1 Q-37 → writer sửa MF-1 + SF → loop 1 = **94.00 PASS**, 0 MF/SF)
- Intake: `wiki/qa/intake/INTAKE-NR-XEM-TRUOC-FILE.md` (bảng mã §2, ảnh hưởng chéo §4A, Q §8, GA §9, mục "Q bổ sung từ Phase 3 (18/12)" Q-21…Q-39; mục "Cập nhật v1.0.1 (21/12/2026)" U1–U7: delta, Q-40…Q-44, GA-15…GA-19 đã duyệt)
- Nguồn: `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại.md` (`ZXT:`) · bản v1.0.1 (21/12): `tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại v1.0.1.md` (`ZXT1:`; BR-32 `:227`, AC-49 `:303`, Change Log `:311`) · liên quan: Z13 `wiki/qa/test-cases/CR-DUNG-LUONG-GUI-TEP.md` (25/30 MB, bộ D13 dùng chung), `wiki/qa/test-plans/TP-CR-DUNG-LUONG-GUI-TEP.md`
- FEAT: không có (brief §1) — không tick §4.4

## 7. Chia part cho writer

### 7.0 Kết quả thực tế sau gộp (18/12) — dùng bảng này khi chạy / báo cáo

Part viết 313 case (A 266 / B 47) → gộp còn **309 case (A 264 / B 45)**, bỏ 4 trùng (P6-509 → nhánh mức 0,5 của [XTFL_106]; P7-605 → trùng [XTFL_045]–[XTFL_049]; P4-346 + P7-622 → gộp vào [XTFL_302]; số 18/12 = 294). Đánh số lại liên tục, dải ID part (001–060, 101–160…) **không còn dùng** — tra ID-MAP. **Sau quyết định Hồng 18/12:** thêm 6 case cho seed FX33–FX41 (A.8 `[XTFL_265]`–`[XTFL_269]`, B.8 `[XTFL_315]`), nhóm B cũ dịch +5 → **315 case (A 269 / B 46)**; bảng đổi số ở ID-MAP mục "Case thêm sau quyết định Hồng 18/12". Số `Chờ` chốt (mục "Thống kê" file case): **22 = A 20 / B 2** — Q-01 1 · Q-05 3 · Q-06 2 · Q-11 2 · Q-20 4 ([XTFL_158], [XTFL_159], [XTFL_160], [XTFL_302]) · Q-22 2 · Q-23 1 · Q-26 1 · Q-35 1 ([XTFL_269]) · Q-36 1 · Q-37 4 ([XTFL_222], [XTFL_223], [XTFL_227], [XTFL_234]).

| Mục file case | Part gốc | Nhóm A (ID · số) | Nhóm B (ID · số) |
| --- | --- | --- | --- |
| Điều kiện xem trước + thẻ file | P1 | A.1 [XTFL_001]–[XTFL_049] · 49 | B.1 [XTFL_278]–[XTFL_280] · 3 (cũ 270–272) |
| Lấy file và mở Trình xem | P2 | A.2 [XTFL_050]–[XTFL_079] · 30 | B.2 [XTFL_281]–[XTFL_284] · 4 (cũ 273–276) |
| Trình xem chung | P3 | A.3 [XTFL_080]–[XTFL_127] · 48 | B.3 [XTFL_285]–[XTFL_290] · 6 (cũ 277–282) |
| Word / Excel + link tạm + bảo mật + quyền | P4 | A.4 [XTFL_128]–[XTFL_167] · 40 | B.4 [XTFL_291]–[XTFL_297] · 7 (cũ 283–289) |
| PDF (PDF.js) | P5 | A.5 [XTFL_168]–[XTFL_212] · 45 | B.5 [XTFL_298]–[XTFL_302] · 5 (cũ 290–294) |
| Ảnh dạng file + lỗi PDF / ảnh | P6 | A.6 [XTFL_213]–[XTFL_252] · 40 | B.6 [XTFL_303]–[XTFL_309] · 7 (cũ 295–301) |
| Regression R3…R9 + Firefox smoke / a11y + exploratory + perf-smoke | P7 | A.7 [XTFL_253]–[XTFL_264] · 12 | B.7 [XTFL_310]–[XTFL_322] · 13 (cũ 302–314) |
| Seed FX33–FX41 (thêm sau quyết định Hồng 18/12) | — | A.8 [XTFL_265]–[XTFL_269] · 5 | B.8 [XTFL_323] · 1 (cũ 315) |
| **v1.0.1 (21/12/2026) — BR-32 mới, AC-49 (kế hoạch, chưa viết)** | — | **A.9 [XTFL_270]–[XTFL_277] · 8** | **B.9 [XTFL_324]–[XTFL_328] · 5** |
| **Tổng sau v1.0.1 (kế hoạch)** | | **277** | **51** |

(Bảng trên = số **sau khi dịch +8**. Số 18/12: A 269, B 46, tổng 315. Tổng kế hoạch = 328.)

**Lệch nhóm A/B so với kế hoạch ban đầu (file gộp đúng quy ước brief §4 — plan cập nhật theo):**

- Plan cũ xếp vào **nhóm B** nhưng file gộp là **nhóm A** (vế có trong bảng / BR không có AC riêng, hoặc dựa GA đã duyệt → khẳng định đúng chữ tài liệu): đuôi `.doc` / `.xls` / `.jpeg` (T61), đuôi hoa / thường (T61, AC-05), biên ±1 B và biên `.doc/.xls/.png/.jpeg` (T61 + GA-01), tên nhiều dấu chấm / không đuôi / đuôi kép (GA-13), GA-05 (P1); FX22, FX23 (BR-33, P4); FX24, FX25 (BR-34), FX28, FX29 (GA-12), FX30 (P6) — phần **đo** hiệu năng FX29 vẫn ở nhóm B [XTFL_307] (số 18/12 = 299); Firefox smoke [XTFL_262]–[XTFL_264] (P7).
- Nhóm B thực tế chỉ gồm: phần phụ thuộc Q không chặn chỉ ghi nhận được (Q-24, 25, 27, 28, 30, 32, 33, 39, GA-08, GA-11), security ngoài chữ tài liệu (link tạm đổi định danh / không lộ, U0 dán địa chỉ, FX21, FX26, FX27), a11y 6, exploratory charter 5, perf-smoke 5.
- Part P1–P7 dưới đây và §7.1 là **kế hoạch ban đầu** (giữ để truy vết); cột "Nhóm B" đã ghi chú phần chuyển sang A.

### 7.0a Kế hoạch ban đầu (17/12)

Tổng ước **~290 case** (khoảng 270–310; nhóm A ~85%; intake §10 ước 240–280 + tách bảo mật/regression/a11y/exploratory/perf thành part riêng nên cao hơn ~10%). Plan chia **7 part** (trần mỗi part ~55 case; ước ở bảng đều ≤ 52). Mỗi part một writer, **ID liên tục từ đầu dải, không nhảy cóc**; mỗi dải 60 ID, **chừa 40 ID trống** giữa các dải (dư địa nếu part tăng). Nếu một part vượt 55 → gộp nhánh cùng kỳ vọng, không vượt trần.

| Part | Phạm vi BR / AC / mã | Nhóm B | Dải ID (riêng, không chồng) | Ước | Đường dẫn part |
| --- | --- | --- | --- | --- | --- |
| **P1** — Điều kiện xem trước + thẻ file | T61-1…4 · T62-1/2 · UI51-1…3 · BR-01/02/03/06/07/08 · AC-01, 04, 05, 06, 07, 08, 40, 41, 42 · OOS-NEG (cả kết quả tìm kiếm) · R1/R2 (click thẻ không đủ điều kiện = tải + TOAST-01, icon Tải xuống) · tên file lạ GA-13 | ~~Có: `.doc/.xls/.jpeg`, hoa/thường, biên ±1 B, tên nhiều chấm/không đuôi/đuôi kép, GA-05~~ → **đã chuyển nhóm A** (18/12); B thực tế 3 (tooltip, con trỏ, Ctrl/chuột giữa/chuột phải) | `XTFL_001`–`XTFL_060` | ~46 | `wiki/qa/test-cases/_parts-NR-XEM-TRUOC-FILE/NR-XEM-TRUOC-FILE-P1.md` |
| **P2** — Lấy file và mở | BR-04, 09…14 · T62-3/4 · UI51-2 · TOAST-02 · AC-03, 09, 10, 11, 12, 43 · icon đang tải/không tab mới/không tải · 15 giây · click liên tục · đổi file/hội thoại khi đang lấy · GA-04, GA-07 | Có: biên 15 giây (có kiểm soát), tự tải lỗi (GA-04), tin chuyển tiếp (GA-07) | `XTFL_101`–`XTFL_160` | ~40 | `…/NR-XEM-TRUOC-FILE-P2.md` |
| **P3** — Trình xem chung | UI52-1…6 · UI52-ESC · BR-15/16/17/18/19/20/21/36/37/38/39 · AC-13…22, 45, 46, 47 · Esc/focus · GA-02, GA-06, GA-08, GA-09 | Có: Esc Word/Excel (GA-02), focus (GA-08), thời gian GA-06, Back GA-09 | `XTFL_201`–`XTFL_260` | ~50 | `…/NR-XEM-TRUOC-FILE-P3.md` |
| **P4** — Word/Excel + link tạm + bảo mật + quyền | UI53-1 · BR-05, 22 (Word/Excel), 24, 25, 26, 27, 33 · AC-02[1][2], 23, 24[1][2], 37, 44, 48 · quyền (ma trận vai, N2/N3/N4, A2 mất quyền, U0) · giám sát mạng (BR-26/27) · E2E Microsoft thật | Có: link tạm (đổi định danh, không lộ), tên file ký tự đặc biệt (FX21), tệp HTML đổi đuôi (FX26). **18/12:** FX22, FX23 (BR-33) và vế "mới mỗi lần" (BR-26) ở **nhóm A**; GA-03 ở A; **không dùng GA-14** (chưa duyệt → `Chờ Q-20`) | `XTFL_301`–`XTFL_360` | ~42 | `…/NR-XEM-TRUOC-FILE-P4.md` |
| **P5** — PDF (PDF.js) | UI54-1…7 · UI54-NOTE · AC-02[3], 24[3], 25, 26, 27, 28, 29, 30, 31, 32 · BR-22 (PDF), 23, 28, 30, 31 (PDF) · T63 cột PDF (cuộn, Shift+cuộn, double click, giới hạn 0,5/4) · GA-10, GA-11 | Có: số trang GA-10 (0 đầu/thập phân/khoảng trắng), PDF 1 trang (FX31), trang rộng (FX32) | `XTFL_401`–`XTFL_460` | ~44 | `…/NR-XEM-TRUOC-FILE-P5.md` |
| **P6** — Ảnh dạng file + lỗi PDF/ảnh | UI55-1…4 · UI56-1…3 · AC-02[4], 24[4], 33, 34, 35, 36, 38, 39 · BR-29, 30, 31 (ảnh), 32 (PDF + ảnh), 34, 35 (PDF/ảnh) · T63 cột ảnh (Ctrl+cuộn ngoài/trên ảnh, double click, Kính lúp tâm, kéo) · GA-11, GA-12 | ~~Có: EXIF (FX28), ảnh pixel lớn (FX29), ảnh dài (FX30), lỗi bổ sung (FX24, FX25)~~ → **đã chuyển nhóm A** (18/12; BR-34, GA-12); B thực tế 7 (Ctrl+cuộn ngoài vùng GA-11, kéo biên, double click nền, đo FX29, nối mạng lại, resize khi lệch) | `XTFL_501`–`XTFL_560` | ~40 | `…/NR-XEM-TRUOC-FILE-P6.md` |
| **P7** — Regression + a11y + exploratory + perf-smoke + cross-browser | R3…R9 (thu hồi hiển thị, trình xem ảnh thường, panel/ghim/trích dẫn/danh sách, đọc-chưa đọc/DXTG, vị trí cuộn/soạn, Esc khi không có Trình xem, gửi file) · a11y · exploratory charter · perf-smoke · Firefox smoke | **Toàn bộ nhóm B** (trừ regression có tiêu chí từ NR/spec cũ) | `XTFL_601`–`XTFL_660` | ~28 | `…/NR-XEM-TRUOC-FILE-P7.md` |

### 7.1 Phân bổ chi tiết ước lượng (để writer bám, không phải danh sách case)

- **P1 (~46):** hover/tooltip/con trỏ AC-01 ~4 · tải khi không đủ điều kiện AC-04 ~4 (gồm tin không dung lượng, Blocked Q-19) · đuôi hoa/thường + đuôi `.doc/.xls/.jpeg` + tên lạ ~9 · biên dung lượng AC-06 ~12 (8 nhánh AC + −1 B + biên `.doc/.xls/.png/.jpeg`) · Đang gửi/Lỗi gửi AC-07 ~2 · tải xuống từ thẻ AC-08 ~2 · nguồn tin AC-40 ~4 · thu hồi/xóa AC-41 ~2 · vị trí ngoài phạm vi AC-42 + tìm kiếm ~5 · OOS-NEG `.pptx/.webp` ~2.
- **P2 (~40):** mở thành công + icon đang tải (AC-03, T62-3) ~6 · không lấy được AC-09 ~6 · trước triển khai AC-10 ~2 · TOAST-02 nội dung/không TOAST-01 ~3 · 15 giây ~4 · click liên tục AC-11 ~3 · đổi file/hội thoại khi đang lấy AC-12 ~4 · TK mất kết nối AC-43 ~3 · BR-04/BR-14 ~4 · chuyển tiếp ~2 · GA-04 ~3.
- **P3 (~50):** thanh thông tin AC-13…18 ~15 · đóng/mở lại AC-19…22 ~12 · tải lại/Back/thông báo AC-21 ~3 · thay đổi khi đang mở AC-45 ~5 · tin mới AC-46 ~2 · không ảnh hưởng dữ liệu AC-47 ~3 · BR-16 (không có thao tác tin nhắn) ~3 · Esc/focus ~4 · BR-17/20/21 ~3.
- **P4 (~42):** mở Word/Excel + Excel 3 sheet/ô B5 (AC-02, 23) ~6 · Ctrl+cuộn Word/Excel (AC-24, BR-22) ~3 · lỗi Word/Excel AC-37 + BR-33 bổ sung ~6 · BR-24/25 ~3 · link tạm BR-26/AC-48 ~9 · BR-27 mạng ~3 · quyền BR-05 + AC-44 + N2/N3/N4 + U0 + A2 ~9 · tên/tệp đặc biệt bảo mật ~3.
- **P5 (~44):** toolbar/mở PDF + AC-02[3] ~4 · cuộn/số trang AC-25/26 ~9 · mức 1 AC-27 ~3 · zoom AC-28/29 ~8 · PDF rộng AC-30 ~3 · bôi đen/link/form/chuột phải AC-31 ~6 · nhiều trang AC-32 ~3 · BR-22/23 (PDF) ~3 · UI54 nhãn/tooltip icon ~5.
- **P6 (~40):** mở ảnh/mức 1 (AC-02[4], 35, BR-29) ~5 · zoom ảnh AC-33 + T63 ~10 · kéo AC-34 ~4 · Ctrl+cuộn ảnh AC-24[4] ~3 · resize AC-36 + BR-32 ~4 · EXIF/ảnh lớn/ảnh dài ~4 · lỗi PDF/ảnh AC-38/UI56 ~7 · mất kết nối AC-39 + BR-35 ~3.
- **P7 (~28):** regression ~10 (R3, R4 ×3, R5, R6, R7, R8, R9) · a11y ~5 · exploratory ~6 · perf-smoke ~3 · Firefox smoke ~3 (+ 1 dự phòng).

### 7.2 Lưu ý khi giao writer (bài học brief §8 + riêng Z11)

1. **Trace:** dùng đúng mã của tài liệu (BR-nn, AC-nn, TOAST-nn) và mã gán của intake (T61/T62/T63/UI5x); **mọi case nhắc GA-nn ở Expected/Note phải có `GA-nn` ở cột Trace (sau BR/AC)** — lỗi hay gặp nhất ở review đợt 1. Trích nguồn `ZXT:<dòng>`.
2. **Nhóm A vs B:** vế tài liệu đã khẳng định **không** được nằm trong "ĐO & GHI" nhóm B. Quy tắc có ở BR/bảng nhưng không có AC riêng (BR-12/13/16/23/24/25/26/27/28…33/35/36/37…) → **nhóm A**, Expected đúng chữ tài liệu, Trace ghi BR. Mỗi case nhóm A có `Evidence:` ở Note; nhóm B có `Ưu tiên` + "Loại: QA bổ sung".
3. **Expected đánh số theo bước của Steps** (mỗi dòng bắt đầu bằng số bước). Cột Error Code để trống; mã lỗi kỳ vọng (nếu có) nằm trong Expected.
4. **Chuỗi nguyên văn:** tooltip "Nhấn để xem trước", "Lưu về máy", "Đóng", "Thu nhỏ", "Phóng to", "Đặt lại thu phóng"; nhãn "Trang" + "/ {Tổng}"; trạng thái lỗi "Không thể xem trước file này" + "File có thể bị lỗi hoặc không đúng định dạng. Vui lòng tải xuống để kiểm tra."; TOAST-01 "Đã bắt đầu tải file. Kiểm tra mục tải xuống của trình duyệt." (chữ K hoa); TOAST-02 "Không thể xem trước file này. Đã bắt đầu tải file, kiểm tra mục tải xuống của trình duyệt." **Không nhầm** với toast tải ảnh ("Đã bắt đầu tải ảnh…", CR ảnh) và toast lỗi tải THUHOI. Tooltip icon Tải xuống **trên thẻ file** "giữ như hiện tại" → **không assert chữ**, chỉ assert hành vi (UI51-3).
5. **Phần do Microsoft quyết định (GA-03):** chỉ assert nhúng đúng, nội dung đúng file (ô B5 = "HD-0001", trang đầu "BAO GIA F5 - TRANG 1", sheet S1/S2/S3), tiếng Việt, không có sửa/tải/in/chia sẻ; **không assert** chữ hay vị trí cụ thể của thanh công cụ/thông báo lỗi Microsoft. Case chờ Microsoft → `Blocked (Q-03)`, không `Chờ`.
6. **Expected tính được từ seed:** số trang theo §3.3 (F1 = 6, F13.pdf = 20, F33 = 300, FX31 = 1…); thời gian gửi theo mẫu với HH:mm lấy từ tin (§3.4); không viết số/ngày không có trong seed. Quy tắc so/làm tròn chưa chốt (hiển thị dung lượng làm tròn, "10 MB" vượt vài byte) → vế đó `Chờ Q-01`, không tự chọn cách hiểu.
7. **Case state do case khác dựng → tự dựng + tự khôi phục.** Dùng **bản sao riêng** §3.3.3 cho mọi case đổi trạng thái (thu hồi, hết hạn, mất nguồn, ngắt kết nối, hủy liên kết, mất quyền). Hủy liên kết T3 làm **cuối** lượt chạy và liên kết lại. Khôi phục tên gợi nhớ B2 sau AC-16.
8. **Đo thời gian real time (15 giây, đóng/hiển thị) và nhiều khu vực:** quan sát đồng thời (quay màn hình có đồng hồ / cửa sổ cạnh nhau), không chuyển tab tuần tự; flaky → ghi thời điểm quan sát ở Note.
9. **Giám sát mạng (BR-26/27):** ghi rõ mở tab Network trước khi click, lọc theo domain, bước kiểm "link không chứa tên file / người gửi", "hai lần mở → hai link khác nhau". Không ghi link thật trong case; Evidence = ảnh DevTools.
10. **Q chặn cục bộ (Q-01 một phần, Q-05, Q-06, Q-11 một phần; sau Phase 3 thêm Q-20 vì GA-14 chưa duyệt, Q-22, Q-23, Q-26, Q-36, Q-37 — §5.3) → `Chờ Q-nn` đúng phần phụ thuộc, Note "KHÔNG tính phủ"; không đánh Chờ hàng loạt** (không có Q chặn toàn cục). Q-03/Q-19 → `Blocked`, case vẫn viết đủ. Phần suy ra từ NR viết đầy đủ như AC-48[2], BR-26 (mới mỗi lần, không chứa tên/người gửi).
11. **OOS (`ZXT:38-46`):** không viết case "xem trước" cho `.pptx/.webp/.txt/.zip` hay Panel/ghim/trích dẫn/danh sách/tìm kiếm — chỉ case phủ định (không tooltip, giữ hành vi, không mở Trình xem) ở P1. Không viết case sửa/in/chia sẻ/tìm trong file/chuyển file/xoay ảnh/mobile/lịch sử xem.
12. **Giới hạn gửi file** thuộc DLGT (Z13): không viết case giới hạn 5/25/30 MB ở XTFL; chỉ dùng file ≥ 5 MB làm dữ liệu xem trước.
13. **Ảnh dạng file** (`.jpg/.jpeg/.png`) chỉ gửi từ app Zalo/khách: Precondition ghi nguồn; không bảo "gửi bằng popup Gửi tập tin".
14. **Không độn case:** mỗi case một lý do riêng; a11y tối đa ~5, perf-smoke tối đa ~3, cross-browser ~3 (**thực tế 18/12:** a11y 6, perf-smoke 5, cross-browser 3 nhóm A — chấp nhận, xem §2). AC-26 (5 nhánh) và AC-06 (8 nhánh) được tách khi **dữ liệu/điều kiện khác nhau**, gộp nhánh chỉ khi cùng kỳ vọng và cùng đường kiểm.
15. **Danh sách cấm brief §5** vẫn áp dụng: không nạp `qa-testcase-mobile`; không đọc `ZALO-OTP-2.md`, `G032.md`, `NR-SUPPORT-01-S2.md`, `_parts/EPIC-WS-US1-*.md`, `TP-G032.md`, `TP-EPIC-WS-US1.md`, `INTAKE-G032.md`, `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`. Case bảo mật mô tả bằng lời, **không viết payload nguyên dạng**.
16. **Script tạm** (nếu có): dùng thư mục con riêng `/tmp/claude-1001/s/010774706121/scratchpad/<việc>_XTFL_P<n>/`, không ghi ở gốc scratchpad.
17. **Ảnh hưởng chéo (ghi để báo Hồng, không sửa case cũ):** `CRNR-TRINH-XEM-ANH.md` (ảnh dạng file nay mở Trình xem file, `.webp/.gif` vẫn tải), `NR-DA-XEM-TIN-GUI.md` (mở Trình xem không đổi trạng thái đã xem — case đối chiếu ở P3/P7), THUHOI (Đ-05), `CR-DUNG-LUONG-GUI-TEP.md` (Đ-01, bộ D13 dùng chung), `ESC` (Đ-02).

## Cập nhật v1.0.1 (21/12/2026)

> **Phase 2 delta** — run `/qa-orchestrator` OUTLINE-2112, dòng Z11Δ (`wiki/qa/features/OUTLINE-2112/_brief-orchestrator.md`). Căn cứ: INTAKE mục "Cập nhật v1.0.1 (21/12/2026)" (U1–U7) và **quyết định Hồng 21/12** (brief §5): duyệt **GA-15…GA-19** (GA-15 = AC-36 vẫn hiệu lực theo chữ → giữ [XTFL_240]–[XTFL_242]); ID case A mới nối sau [XTFL_269], nhóm B dịch +N, case B mới nối cuối nhóm B; **GA-14 (cũ) vẫn CHƯA duyệt**. Trích dẫn: `ZXT1:<dòng>` = bản v1.0.1; `ZXT:` = bản 17/12. Bước này **chỉ cập nhật plan** — viết / sửa case do qa-test-case-writer (Phase 3).

### V1. Delta BR-32 / AC-49 (so bản 17/12)

| Chỗ | Bản 17/12 (`ZXT`) | Bản v1.0.1 (`ZXT1`) | Hệ quả test |
| --- | --- | --- | --- |
| BR-32 (`:227`) | "Thay đổi kích thước cửa sổ": PDF / ảnh giữ mức zoom, mức 1 tính lại theo vùng nội dung mới | Đoạn cũ **gạch**; tên mới **"Thay đổi mức thu phóng trang trình duyệt"**: nội dung PDF và ảnh dạng file **đổi kích thước theo tỷ lệ thu phóng của trang**; **mức zoom đã chọn trong Trình xem giữ nguyên** | Case verify BR-32 cũ phải sửa / đổi nhãn (V5); case mới theo BR-32 mới (V4) |
| AC-49 (`:303`) | Không có | Given: Trình xem mở tại thu phóng trang **100%**, lần lượt PDF / ảnh dạng file / Excel / Word. When: đổi **100% → 150% → 100% → 80%**. Then (cả 4 loại): [1] 150% nội dung phóng theo tỷ lệ; [2] về 100% = kích thước ban đầu; [3] 80% thu nhỏ theo tỷ lệ; [4] mức zoom đã chọn trong Trình xem giữ nguyên | 8 case A + 5 case B (V4) |
| Change Log (`:311`) | Trống | v.1.0.1 18/12/2026: nội dung Trình xem đổi kích thước tỷ lệ thuận với thu phóng trang, **PDF, ảnh dạng file, Word, Excel** | Word / Excel được kéo vào (BR-32 chữ vẫn chỉ nêu PDF + ảnh) → GA-16 |
| AC-36 (`:290`, không đổi) | Kích thước cửa sổ: PDF mức 2 giữ mức 2; ảnh mức 1 trọn vùng mới | Giữ nguyên, **không gạch** (BR cha đã gạch) | GA-15: còn hiệu lực theo chữ; Q-40 gửi BA |

### V2. Seed bổ sung và môi trường

Không thêm tệp mẫu mới — dùng lại seed §3.3: **PDF** `F1.pdf` (6 trang, mức 2 / 0,5), `F28.pdf` (PDF hỏng — trạng thái lỗi 5.6), `F8.pdf` (30 trang, throttle để thấy "đang tải"); **ảnh dạng file** `F7.png` (2400×1600, mức 1 vừa vùng) và `F24.png` (320×200, mức 1 = kích thước gốc); **Word** `F5.docx`; **Excel** `F6.xlsx` (S1!B5 = "HD-0001", sheet S2); `F13.pdf` (20 trang) cho [XTFL_299]. Toàn bộ do khách B gửi từ app Zalo vào `CV-B` như §3.2.1.

**Mức thu phóng trang trình duyệt (seed mới, mã TL):**

| Mã | Mức | Cách đặt (Chrome — chính) | Dùng cho |
| --- | --- | --- | --- |
| TL-100 | 100% | Ctrl + 0 (hoặc menu ⋮ → Thu phóng → Đặt lại); xác nhận bằng chỉ báo thu phóng trên thanh địa chỉ | Baseline mọi case; **hậu điều kiện: đưa về TL-100** |
| TL-150 | 150% | **Menu Chrome** ⋮ → Thu phóng: bấm "+" 3 lần (110 → 125 → 150). Với [XTFL_299]: phím Ctrl + "+" × 3 | [XTFL_270]–[XTFL_277], [XTFL_324], [XTFL_326], [XTFL_328] |
| TL-80 | 80% | Từ 100%: menu bấm "−" 2 lần (90 → 80). Phím: Ctrl + "−" × 2 | như trên |
| TL-25 / TL-500 | 25% / 500% | Menu bấm "−" / "+" tới nấc cuối (biên của Chrome) | [XTFL_327] |
| FF-150 / FF-80 | Firefox 150% / 80% | Ctrl + "+" × 4 (110 → 120 → 133 → 150); Ctrl + "−" × 2 (90 → 80); chỉ báo thu phóng ở thanh địa chỉ Firefox | [XTFL_277] |

- **Quy ước chọn thao tác (chi tiết hoá trong phạm vi GA-17):** case **nhóm A** [XTFL_270]–[XTFL_276] đổi thu phóng bằng **menu Chrome** (không phụ thuộc Trình xem có chặn phím hay không — Q-43c); [XTFL_277] (Firefox) dùng phím theo bảng; **phím Ctrl + "+" / "−" / "0" của Chrome** được kiểm riêng ở [XTFL_299] (B). **Không** dùng Ctrl + cuộn (BR-22 chặn trong vùng nội dung; ngoài vùng = GA-11 ghi nhận). Không phủ pinch (ĐO & GHI ở [XTFL_299] bước pinch).
- **Môi trường:** Chrome stable chính; Firefox smoke; cửa sổ 1920×1080 phóng to tối đa, scale OS 100% (ảnh chụp màn hình 1 px = 1 px vật lý); Trình xem mở khi đang ở TL-100. Hạ tầng Dev (Q-19) không cần thêm; Word / Excel vẫn `Blocked (Q-03)` khi chạy.
- **Case tự dựng + tự khôi phục:** mỗi case đặt TL từ TL-100 và **kết thúc ở TL-100** (kể cả khi fail giữa chừng — ghi vào hậu điều kiện).

### V3. Cách đo và dung sai (GA-17 — đã duyệt)

1. **Đối tượng đo (bề rộng, đơn vị px màn hình):** PDF = bề rộng trang đang thấy (đo ở mép trái – phải của trang); ảnh = bề rộng ảnh; Word = bề rộng bảng 3×3 ở trang 1 của `F5.docx`; Excel = bề rộng 1 cột + chiều cao 1 hàng của lưới S1 (`F6.xlsx`) — chỉ để quan sát **khung nội dung tổng thể** (GA-16), không assert thanh công cụ / chữ của Microsoft (GA-03).
2. **Cách đo:** chụp toàn màn hình sau khi nội dung ổn định (chờ 2 giây, không cuộn / không click), đo bằng công cụ thước điểm ảnh (hoặc Chrome DevTools: kích thước phần tử × `devicePixelRatio` để đối chiếu chéo). Ghi W(100%) **hai lần** (lúc đầu và sau khi quay về 100%).
3. **Tỷ lệ:** r(z) = W(z) / W(100% lần đầu). Kỳ vọng r(150%) = 1,50; r(80%) = 0,80; r(100% lần 2) = 1,00.
4. **Dung sai (QA tạm, GA-17):** đạt khi `|r − kỳ vọng| ≤ 3% × kỳ vọng` **hoặc** chênh ≤ 3 px — lấy ngưỡng **lớn hơn**. Ví dụ ảnh `F24.png` (gốc 320 px): 100% → W ≈ 320 px; 150% → 480 ± 14,4 px (3% × 480); 80% → 256 ± 7,7 px.
5. **Vế [4] "mức zoom giữ nguyên" (không đo qua W(100%) vì Q-41a):** đo **tỷ lệ giữa hai mức liên tiếp** ngay tại mỗi mốc TL (ví dụ PDF mức 2 → bấm Phóng to → mức 3: W' / W = 1,5 ± dung sai) và đối chiếu icon enable / disable; khi về TL-100, W = n × W1(TL-100) đúng quy ước mức.
6. **Case "ĐO & GHI" (nhóm B):** chỉ ghi số đo + ảnh chụp, không Pass / Fail; kết quả không chặn gate.
7. **Biến thể thu phóng của Chrome** (bậc 110% / 125% không có trong AC-49) chỉ là bậc trung gian; **không assert** (GA-17).

### V4. Case mới (ID cố định — writer đánh đúng ID này)

**Nhóm A — mục A.9 "Bổ sung v1.0.1 (21/12): BR-32 mới, AC-49" — 8 case `[XTFL_270]`–`[XTFL_277]`** (N = 8; ngay sau `[XTFL_269]`):

| ID | Purpose (rút gọn) | Loại | Trace | Dữ liệu | Chờ Q |
| --- | --- | --- | --- | --- | --- |
| [XTFL_270] | Trình xem PDF mở ở TL-100, đổi 100% → 150% → 100% → 80%: [1] phóng theo tỷ lệ, [2] về 100% = kích thước ban đầu, [3] thu theo tỷ lệ, [4] mức zoom Trình xem giữ | Positive | BR-32 (mới) · AC-49[1]–[4] · GA-17 · GA-18 | `F1.pdf` (trang 1), đo bề rộng trang | **Q-41** vế [1][3] (Expected `Chờ Q-41`, ghi kỳ vọng theo chữ r ≈ 1,50 / 0,80 để so); [2][4] khẳng định |
| [XTFL_271] | Ảnh dạng file **lớn** (mức 1 vừa vùng): cùng chuỗi 150 / 100 / 80 | Positive | BR-32 (mới) · AC-49[1]–[4] · BR-29 · GA-17 · GA-18 | `F7.png` | **Q-41** vế [1][3] (ảnh lớn va BR-29 "vừa vùng"); [2][4] khẳng định |
| [XTFL_272] | Ảnh dạng file **nhỏ** (mức 1 = kích thước gốc, BR-29): cùng chuỗi 150 / 100 / 80 — kỳ vọng đo được độc lập Q-41, **là case khẳng định đỡ AC-49 [1]–[4] cho nhánh ảnh** | Positive | BR-32 (mới) · AC-49[1]–[4] · BR-29 · GA-17 · GA-18 | `F24.png` (320×200) | — |
| [XTFL_273] | Word: cùng chuỗi 150 / 100 / 80; khung nội dung bộ xem Microsoft đổi kích thước theo tỷ lệ; Trình xem không đóng, không toast | Positive | AC-49[1]–[4] · BR-32 (mới, Change Log `ZXT1:311`) · GA-03 · GA-16 · GA-17 · GA-18 | `F5.docx` | **Q-41(c)** vế [1][3]; [2][4] khẳng định; thực thi `Blocked (Q-03)` |
| [XTFL_274] | Excel: cùng chuỗi 150 / 100 / 80; **đo lưới S1** (không chuyển sheet S2); Trình xem không đóng; vế ô B5 đã chọn / sheet đang xem sau khi đổi thu phóng = ĐO & GHI (Q-44, GA-19), không assert (đồng bộ file case sau review loop 3) | Positive | AC-49[1]–[4] · BR-32 (mới) · GA-03 · GA-16 · GA-17 · GA-18 · GA-19 | `F6.xlsx` (lưới S1; B5) | **Q-41(c)** vế [1][3]; [2][4] khẳng định; vế B5 / sheet ĐO & GHI (Q-44); `Blocked (Q-03)` |
| [XTFL_275] | **Mức zoom giữ nguyên** khi đổi thu phóng trang: PDF đã ở mức 2, ảnh đã ở mức 3 → 150% → 100% → 80%; đối chiếu bằng tỷ lệ hai mức liên tiếp + icon (V3.5) | Edge case | BR-32 (mới) · AC-49[4] · BR-30 · GA-17 | `F1.pdf` (mức 2), `F7.png` (mức 3) | — |
| [XTFL_276] | **Biên mức:** PDF ở mức 0,5 (Thu nhỏ disable), ảnh ở mức 4 (Phóng to disable): đổi thu phóng trang — icon vẫn disable, mức giữ | Edge case | BR-32 (mới) · BR-31 · AC-49[4] · GA-17 | `F1.pdf` (mức 0,5), `F7.png` (mức 4) | — |
| [XTFL_277] | **Firefox smoke:** ảnh nhỏ, FF 100% → 150% → 100% → 80% (phím), [1]–[4] theo chữ AC-49; bổ sung cụm Firefox [XTFL_262]–[XTFL_264] | Positive | BR-32 (mới) · AC-49[1]–[4] · GA-17 | `F24.png`, Firefox | — |

**Nhóm B — mục B.9 "Bổ sung v1.0.1 (21/12): thu phóng trang (QA bổ sung)" — 5 case `[XTFL_324]`–`[XTFL_328]`** (nối cuối nhóm B sau khi dịch; mỗi case có "Lý do thêm" + `Ưu tiên` + "Loại: QA bổ sung"):

| ID | Purpose (rút gọn) | Loại | Trace | Chờ / ghi chú |
| --- | --- | --- | --- | --- |
| [XTFL_324] | Đặt TL-150 / TL-80 **trước khi** mở Trình xem: mức 1 của PDF `F1.pdf` / ảnh `F7.png` tính theo vùng nội dung ở thu phóng đó hay ở 100%? ĐO & GHI | Edge case | BR-32 (liên quan) · BR-28 · BR-29 · GA-17 | Liên quan Q-41(a), Q-44 (ghi nhận, không Chờ) |
| [XTFL_325] | Đóng rồi mở lại Trình xem sau khi đã đổi thu phóng: mở lại mức 1, trang đầu (BR-20); thu phóng trang giữ đúng mức user đặt — Gopany không tự đổi / lưu | Edge case | BR-20 · BR-32 (liên quan) | — (vế mức 1 khi thu phóng ≠ 100% ĐO & GHI) |
| [XTFL_326] | PDF `F1.pdf` đang ở trang 6 / ảnh `F7.png` mức 3 đã kéo lệch: đổi 150% → 100% → 80%, ghi ô số trang, trang đang thấy, vị trí ảnh. ĐO & GHI (cùng kiểu [XTFL_309] nhưng cho thu phóng trang) | Edge case | BR-32 (liên quan) · UI54-3 (liên quan) · GA-19 | Q-44 (ghi nhận) |
| [XTFL_327] | Thu phóng cực biên Chrome **25% / 500%**: Trình xem không đóng, không lỗi, nội dung không biến mất. ĐO & GHI | Negative | BR-32 (liên quan) · GA-17 | Q-43(b) (ghi nhận) |
| [XTFL_328] | Đổi thu phóng khi Trình xem đang ở trạng thái **đang tải** (`F8.pdf` throttle, < 15 giây) và **lỗi 5.6** (`F28.pdf`): Trình xem không đóng, không toast, icon Tải xuống / Đóng còn dùng | Negative | BR-32 (liên quan) · BR-34 · UI56 · GA-19 | Q-44 (ghi nhận) |

Ghi chú: (a) [XTFL_299] (cũ 291, sửa ở V5) đóng vai "đổi thu phóng bằng phím"; không tách thêm case phím. (b) **Không** thêm case cho Trình xem ảnh thường (CRNR-TRINH-XEM-ANH, INTAKE U6). (c) Mở rộng charter [XTFL_318] là **sửa case cũ**, không phải case mới. (d) Không độn: [XTFL_272] tách khỏi [XTFL_271] cố ý để AC-49 có case khẳng định không phụ thuộc Q-41 (HB-064); [XTFL_276] chỉ 2 nhánh biên; [XTFL_277] chỉ smoke. (e) Q-41 **không chặn toàn cục** (chặn 4 case) → không Chờ hàng loạt; case dùng dữ liệu không bị ràng buộc "vừa vùng" khẳng định theo chữ (GA-18).
**Chờ mới:** A +5 (`Q-40` [XTFL_242]; `Q-41` [XTFL_270], [XTFL_271], [XTFL_273], [XTFL_274]); B +0 → Chờ **27 = A 25 / B 2**. `Blocked (Q-03)` +2 ([XTFL_273], [XTFL_274]) → tổng **69**. **Số liệu khớp file case sau review loop 3 (21/12): 328 = A 277 / B 51; Chờ 27 = A 25 / B 2; Blocked (Q-03) 69.**

### V5. Case cũ phải sửa (ID cũ → ID sau dịch)

Số dòng `CASE:` là trước khi writer thêm case. Không sửa Expected của case còn đúng.

| Case (cũ → mới) | Nhóm | Sửa gì |
| --- | --- | --- |
| [XTFL_240] → [XTFL_240] (`CASE:349`) | A | **Trace** `BR-32 · AC-36[1]` → `AC-36[1] · GA-15`. **Nguồn** `ZXT:290` AC-36[1]; `ZXT:227` BR-32 → `ZXT1:290` AC-36[1] (bỏ trích BR-32). **Expected giữ nguyên.** Note thêm: "BR-32 cũ đã gạch ở v1.0.1; AC-36 còn hiệu lực theo GA-15 (Q-40)" |
| [XTFL_241] → [XTFL_241] (`CASE:350`) | A | **Trace** `BR-32 · AC-36[2] · BR-29` → `AC-36[2] · BR-29 · GA-15`. **Nguồn:** bỏ trích "Kích thước ở mức 1 tính lại theo vùng nội dung mới" (câu BR-32 **đã gạch**) → `ZXT1:290` AC-36[2] + `ZXT1:224` BR-29. **Expected giữ nguyên** |
| [XTFL_242] → [XTFL_242] (`CASE:351`) | A | **Sửa Expected.** Trace `BR-32` → `AC-36[2] · BR-29 · GA-15` (thêm BR-29 vì bước 5 dựa BR-29 — reviewer loop 3 đã chấp nhận). Bước 3 giữ. **Bước 4** ("W' = 2 × W1', ảnh giữ mức 2 khi đổi cửa sổ" — vế chỉ có ở BR-32 cũ đã gạch) → `Chờ Q-40` (ĐO & GHI W' và W'/W1'; không Pass / Fail). **Bước 5** giữ ("mức 1 tính lại theo vùng mới, W'' = W1") nhưng Nguồn dẫn `ZXT1:290` AC-36[2] + `ZXT1:224` BR-29, không dẫn BR-32. Note: "❓ Cần chốt: Q-40 (một phần)" + "KHÔNG tính phủ (vế giữ mức 2 khi đổi cửa sổ)". Purpose: "…rồi phóng to cửa sổ ở mức 1: mức 1 tính lại theo vùng mới (vế giữ mức 2 chờ Q-40)". Chờ +1 |
| [XTFL_291] → [XTFL_299] (`CASE:457`) | B | **Sửa Expected + Steps.** Trace `BR-22 (liên quan)` → `BR-22 (liên quan) · BR-32 (mới) · AC-49 (liên quan) · GA-17`. Bước 2–3: Ctrl + "+" **3 lần** (đến TL-150); bước 4–5: Ctrl + "0" rồi Ctrl + "−" **2 lần** (TL-80). Expected 3, 5: khẳng định phần **không phụ thuộc Q-41** (Chrome hiển thị đúng mốc thu phóng; mức zoom Trình xem giữ nguyên); vế **kích thước PDF (r ≈ 1,50 / 0,80, dung sai V3) chỉ ĐỐI CHIẾU, không khẳng định** (vì [XTFL_270] `Chờ Q-41`); ghi Note nếu phím không đổi thu phóng Chrome (Trình xem chặn / đổi mức nội dung) → dùng menu Chrome (Q-43c). **Bước 6–7 (pinch) giữ ĐO & GHI.** Note: "Q-33 thu hẹp: phần phím đã có hướng từ AC-49; pinch, PageUp / PageDown vẫn mở". **Giữ ở nhóm B** (còn vế phụ thuộc Q-43c + pinch). Đổi Purpose: "Đổi thu phóng trang bằng phím Ctrl + "+"/"−"/"0" (theo AC-49) và pinch (ghi nhận) khi Trình xem PDF mở" |
| [XTFL_301] → [XTFL_309] (`CASE:473`) | B | **Trace** `BR-32 (liên quan)` → `AC-36 (liên quan)`; "Lý do thêm" + Nguồn `ZXT:227` → `ZXT1:290` (tránh nhầm BR-32 mới = thu phóng trang). Expected ĐO & GHI giữ |
| [XTFL_310] → [XTFL_318] (`CASE:489`) | B | **Trace** + "Lý do thêm" như [XTFL_309]. **Tuỳ chọn:** thêm vào charter 1 bước "đổi thu phóng trang" (Trace `BR-32 (mới) · AC-49 (liên quan)`), vẫn ĐO & GHI |
| [XTFL_306] → [XTFL_314] (`CASE:484`) | B | **Tuỳ chọn:** Trace thêm `AC-49 (liên quan)`; Note: "200% ngoài ví dụ AC-49; AC-49 không nói thanh thông tin / thanh công cụ co theo tỷ lệ (Q-41d)". Expected giữ (ĐO & GHI) |

**Giữ nguyên (không sửa):** nhóm BR-22 Ctrl + cuộn [XTFL_140]–[XTFL_142], [XTFL_198]–[XTFL_201], [XTFL_226], [XTFL_228], [XTFL_249], [XTFL_264]; [XTFL_298] (cũ 290), [XTFL_303] (cũ 295). **Không bỏ case nào** (GA-15 duyệt). Nếu BA trả lời AC-36 đã bị thay → bỏ [XTFL_240]–[XTFL_242]; [XTFL_309] / [XTFL_318] thành ĐO & GHI thuần; đổi nhãn nhóm `CASE:348`.

### V6. Bảng đổi ID nhóm B (cũ 18/12 → mới 21/12, **+8**)

Quy tắc: **ID mới = ID cũ + 8** cho cả 46 case nhóm B; thứ tự trong nhóm B không đổi; nhóm A [XTFL_001]–[XTFL_269] **không đổi**.

| Mục file case | ID cũ | ID mới | Số case |
| --- | --- | --- | --- |
| B.1 (P1) | [XTFL_270]–[XTFL_272] | [XTFL_278]–[XTFL_280] | 3 |
| B.2 (P2) | [XTFL_273]–[XTFL_276] | [XTFL_281]–[XTFL_284] | 4 |
| B.3 (P3) | [XTFL_277]–[XTFL_282] | [XTFL_285]–[XTFL_290] | 6 |
| B.4 (P4) | [XTFL_283]–[XTFL_289] | [XTFL_291]–[XTFL_297] | 7 |
| B.5 (P5) | [XTFL_290]–[XTFL_294] | [XTFL_298]–[XTFL_302] | 5 |
| B.6 (P6) | [XTFL_295]–[XTFL_301] | [XTFL_303]–[XTFL_309] | 7 |
| B.7 (P7) | [XTFL_302]–[XTFL_314] | [XTFL_310]–[XTFL_322] | 13 |
| B.8 (seed 18/12) | [XTFL_315] | [XTFL_323] | 1 |
| **B.9 (mới v1.0.1)** | — | [XTFL_324]–[XTFL_328] | 5 |
| **A.9 (mới v1.0.1)** | — | [XTFL_270]–[XTFL_277] (A) | 8 |

ID nhóm B **được plan / intake / review nhắc** (cũ → mới): 273→281 (đo 15 giây, Q-24) · 274–276→282–284 (Q-25) · 278→286 (focus bàn phím, a11y) · 279→287 (tên gợi nhớ dài, Q-27) · 280→288 (Q-28) · 281→289 (BR-39 / Q-26, Chờ) · 289→297 (Q-30) · 291→299, 292→300 (Q-33) · 293→301 (Q-32) · 294→302 (FX27 / Q-20, Chờ) · 299→307 (FX29 perf) · 301→309 (resize) · 302→310 (Q-39) · 304→312, 305→313 (NVDA / axe) · 306→314 (200%) · 307–311→315–319 (5 charter) · 310→318 (charter resize) · 312→320 · 313→321 · 314→322 (perf) · 315→323 (FX35). Bảng đầy đủ 46 dòng = ID-MAP mục "Đổi số nhóm B (+8) — 21/12" (writer tạo; phần thân bảng này rút gọn theo mục).

### V7. Tham chiếu ID nhóm B cần đổi (grep `XTFL_(2[7-9][0-9]|3[0-1][0-9])` — kiểm lại 21/12)

| File | Việc | Ai |
| --- | --- | --- |
| `INTAKE-NR-XEM-TRUOC-FILE.md` | **Đã sửa 21/12:** dòng 323, 336 (ghi cả số 18/12 và 21/12), 338, 345–349, 351, 353–354, 360 (bảng Q-20…Q-39), các dòng §U1–§U7 chứa [XTFL_29x]/[30x]/[31x] (408–409, 415–417, 424, 427, 431, 452, 456, 467, 469, 478, 495, 497, 502) — mỗi chỗ ghi "(cũ …)"; sửa 2 lỗi trỏ U2.1 / U2.2; GA-15…GA-19 = đã duyệt 21/12 | Planner (xong) |
| `TP-NR-XEM-TRUOC-FILE.md` | **Đã sửa 21/12:** đầu file (status / ghi chú), §2 (Exploratory / a11y / perf / cross-browser), §3.1, §3.2 (B, K5), §3.2.1, §3.3.2 (FX35), §4 (hard gate, Chờ), §5.1 (GA-14), §5.3 (Q-20, Q-24…Q-33, Q-39; thêm Q-40…Q-44), §6, §7.0 (bảng ID + số liệu). **Cố ý giữ số 18/12:** dòng ghi chú đầu file (đoạn "Đồng bộ 18/12") và mục "Lịch sử" 17–18/12 | Planner (xong) |
| `REVIEW-NR-XEM-TRUOC-FILE.md` (**reviewer xử lý, không sửa ở bước này**) | `:195` (ghi chú đánh số: thêm "+8 từ 21/12", trỏ ID-MAP mục mới) · `:197` ("315 hàng") · `:221` ([XTFL_315] → [XTFL_323]) · `:227` (dải B.1…B.8 270–315 → 278–323; A 269 → 277; B 46 → 51; thêm A.9 / B.9) · `:229` ([057]→[273]→[281], [127]→[281]→[289], [212]→[290]→[298], [217]→[299]→[307], [303]→[278]→[286]; hard gate B [283]–[287], [294], [281]; cross-service B [289]; tên gợi nhớ dài [279]) · `:234`–`:243` (Thống kê loop 2: 315 / A 269 / B 46 / Chờ 22) · loop 0–1 `:35, :39, :87, :97–:105, :113, :129–:130, :163–:164, :173–:176, :185, :253` đang dùng **số cũ trước +5** — chỉ cần mở rộng ghi chú `:195`, không sửa từng dòng | Reviewer |
| `wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md`, `_parts-NR-XEM-TRUOC-FILE/ID-MAP.md` | Theo V8 | Writer (Phase 3) |

### V8. Đồng bộ file case (việc của qa-test-case-writer — plan chỉ nhắc)

- Thêm mục A.9 `[XTFL_270]`–`[XTFL_277]` ngay sau A.8; đổi số B → +8 (heading B.1…B.8 + mọi tham chiếu trong file); thêm mục B.9 `[XTFL_324]`–`[XTFL_328]` sau B.8.
- `CASE:348` đổi nhãn nhóm "BR-32 · AC-36 — Thay đổi kích thước cửa sổ…" → "AC-36 — Thay đổi kích thước cửa sổ… (BR-32 cũ đã gạch ở v1.0.1; GA-15)". `CASE:610` ma trận BR-32 → "Thu phóng trang trình duyệt": [XTFL_270]–[XTFL_277] (Chờ: [270][271][273][274] vế [1][3]); thêm hàng AC-36 (độc lập: [240][241][242]) và AC-49 (`CASE:658` hiện chỉ có AC-36).
- Cập nhật: Thống kê (tổng 328; A 277 / B 51; Chờ 27 = A 25 / B 2; Blocked Q-03 +2; GA ở Trace), "Câu hỏi cần chốt" (Q-40…Q-44 + đổi ID B), "Ảnh hưởng chéo", "Lịch sử cập nhật", ID-MAP (mục "Đổi số nhóm B (+8) — 21/12").

### V9. Entry / Exit / rủi ro bổ sung

- **Entry:** không đổi; Word / Excel vẫn `Blocked (Q-03)`. Thêm: Chrome có menu Thu phóng; thước điểm ảnh sẵn sàng (V3).
- **Exit:** AC coverage = **AC-01…AC-49**; AC-49 có ≥ 1 case khẳng định không Chờ ([XTFL_272], [XTFL_275], [XTFL_276], [XTFL_277]). **Phủ một phần (khai trong sign-off):** AC-49 vế [1][3] với PDF / ảnh lớn / Word / Excel (`Chờ Q-41`); AC-36 / BR-32 cũ vế "ảnh ở mức ≠ 1 giữ mức khi đổi cửa sổ" (`Chờ Q-40`, [XTFL_242] bước 4). Thêm vào danh sách Chờ ở §4: Q-40 · Q-41.
- **Rủi ro (21/12):** (1) đo tỷ lệ bằng mắt / ảnh chụp dễ lệch → dung sai GA-17 + đo hai lần W(100%); (2) bậc thu phóng Chrome (110 / 125) khác mốc AC-49 → menu / số lần bấm cố định ở V2; (3) Q-41 chặn 4 case A (không chặn toàn cục); (4) AC-36 "mồ côi" (Q-40) — nếu BA bỏ AC-36 thì bỏ 3 case; (5) Word / Excel qua Microsoft vừa `Blocked (Q-03)` vừa `Chờ Q-41(c)`; (6) Trình xem có thể chặn phím Ctrl + "+" / "−" (Q-43c) → đã tách A (menu) / B (phím) để không fail oan.

## Lịch sử
- 17/12/2026 tạo plan (Phase 2, run OUTLINE-1712 đợt 2). Chia 7 part (intake gợi ý 6; tách regression/a11y/exploratory/perf-smoke thành P7 để P5/P6 không vượt trần ~55). Thêm Q-20/GA-14 (chờ Hồng duyệt).
- 18/12/2026 đồng bộ sau Phase 3 (gộp 309 case A264/B45) + review loop 0 (qa-test-planner). status Draft → Ready (shift-left, chưa thực thi). §3.1 thêm cửa sổ W-HEP 1280×1024, baseline "giữ hành vi hiện tại", throttle, công cụ a11y/perf; §3.2 dữ liệu đổi tạm (AV-1/AV-2, "Đinh Văn Dũng XT", tên gợi nhớ dài 60 ký tự), N3/N4 xác nhận Q-31, K5 có F1.pdf; thêm §3.2.1 tin cố định theo hội thoại + người gửi (N1: F1.pdf của C, F5.docx của D, F7.png của T1 từ app Zalo, `F1_GUI_TU_ZALOCHAT.pdf` của E, "XTFL-P7 tin M", `F1_DXTG.pdf`; CV-B: "Tin M - XTFL", `ANH-B1`; CV-K5; `F5_GUI_P7.docx`, `F2_GUI_P7.pptx`; bỏ `F1_R5.pdf`); §3.3.2 thêm FX33 (PDF link nội bộ), FX34 (Excel đổi đuôi), FX35 (JPEG đổi đuôi .png), FX36–FX41 (`.gif .heic .txt .rar` video audio) — **chưa có case**; §3.3.3 thêm `F5_CU.docx`, `F3_CU.pdf`, `F1_K2_DONG_BO.pdf`, `F1_XOA_DANG_MO.pdf`, ghi chú AC-13[3] dùng bản PDF; §4 Entry/Exit: Q-37 mâu thuẫn tài liệu (AC-33[2]/BR-29 chỉ phủ một phần), phủ một phần BR-26/27/28/39, AC-27, sign-off có điều kiện do Q-03 (66 case, 60 A) và Q-19 (47 case), Q-34 theo dõi [168]/[187]/[188], danh sách case hard gate; §5.1 thêm 6 rủi ro; §5.3 thêm Q-21…Q-39, Q-20 chuyển MỘT PHẦN vì GA-14 vẫn chưa duyệt; §2 trần a11y (~5 → thực 6) và perf (~3 → thực 5); §6 trỏ file gộp + ID-MAP; §7 thêm 7.0 số thực tế theo mục file case, ghi chú nhóm B → A. Không đổi phạm vi / chiến lược.
- 18/12/2026 (sau re-review) cập nhật theo review loop 1 = 94.00 PASS (0 MF/SF, writer đã sửa MF-1 Q-37 + SF): status, ghi chú đầu file, §4 Exit, §5.1, §6, §7.0 — Chờ chốt 21 (A 19 / B 2), Q-20 4 case ([158], [159], [160], [294]), Q-37 4 case ([222], [223], [227], [234]); bỏ "đang loop-back" / "tối thiểu A17". Đối chiếu khớp mục "Thống kê" file case.
- 18/12/2026 (sau quyết định Hồng) đồng bộ việc thêm 6 case cho seed FX33–FX41: A.8 [XTFL_265]–[XTFL_269] (FX36–FX41 OOS-NEG, FX34 Excel đổi đuôi, FX33 `Chờ Q-35`), B.8 [XTFL_315] (FX35); nhóm B cũ 265–309 → 270–314 (+5, theo ID-MAP mục "Case thêm sau quyết định Hồng 18/12") — **mọi ID nhóm B trong plan, kể cả các dòng lịch sử phía trên, đã đổi sang số mới**. Số liệu: 315 case (A 269 / B 46), Chờ 22 (A 20 / B 2, thêm Q-35 ×1); §3.3.2 ghi ID case cho FX33–FX41, ghi chú `.ppt` chưa có tệp mẫu; §2 a11y [XTFL_278], [XTFL_302]–[XTFL_306], perf [XTFL_273], [XTFL_299], [XTFL_312]–[XTFL_314]; không gộp [XTFL_314] vào [XTFL_312] (giữ nguyên theo quyết định Hồng 18/12); §5.3 Q-35 → MỘT PHẦN; §6, §7.0 thêm A.8 / B.8.
- 21/12/2026 (qa-test-planner, Phase 2 delta, run OUTLINE-2112) cập nhật theo tài liệu **v1.0.1** (BR-32 đổi sang "thay đổi mức thu phóng trang trình duyệt", thêm AC-49, Change Log 18/12): thêm mục "Cập nhật v1.0.1 (21/12/2026)" (V1 delta · V2 seed thu phóng TL-100/150/80/25/500 + FF · V3 cách đo + dung sai GA-17 · V4 **8 case A mới** [XTFL_270]–[XTFL_277] + **5 case B mới** [XTFL_324]–[XTFL_328] · V5 sửa 7 case cũ ([XTFL_242], [XTFL_299 cũ 291] sửa Expected; [XTFL_240], [XTFL_241], [XTFL_309 cũ 301], [XTFL_318 cũ 310] sửa Trace / Nguồn; [XTFL_314 cũ 306] tuỳ chọn) · V6 bảng đổi ID nhóm B **+8** · V7 tham chiếu cần đổi · V8 việc đồng bộ file case · V9 Entry / Exit / rủi ro); thêm Q-40…Q-44 vào §5.3 (Q-33 ghi thu hẹp, tổng 44 Q); Hồng duyệt GA-15…GA-19 (GA-14 vẫn chưa); đổi mọi ID nhóm B +8 ở §2, §3.1, §3.2, §3.2.1, §3.3.2, §4, §5.1, §5.3, §6, §7.0 (bảng ID); AC-01…AC-49; kế hoạch **328 case (A 277 / B 51), Chờ 27 (A 25 / B 2)**. **Dòng ghi chú đầu file (đoạn "Đồng bộ 18/12") và các dòng Lịch sử 17–18/12 giữ số ID nhóm B của 18/12.** Chưa viết / sửa file case, chưa sửa ID-MAP, chưa chạy.
- 21/12/2026 đồng bộ sau review loop 3 (94.00 pass; qa-test-planner): V4 [XTFL_274] đo lưới S1, không chuyển S2, vế B5 / sheet ĐO & GHI (Q-44, GA-19); V5 [XTFL_242] Trace thêm BR-29; V5 [XTFL_299] bỏ Expected rẽ nhánh "nếu… khẳng định", vế kích thước PDF (r ≈ 1,50 / 0,80) chỉ đối chiếu vì [XTFL_270] `Chờ Q-41`; số liệu chốt 328 (A 277 / B 51), Chờ 27 (A 25 / B 2), Blocked (Q-03) 69. INTAKE hàng Q-40 sửa [309] / [318].
