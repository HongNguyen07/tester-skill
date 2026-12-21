---
id: TP-CR-RESPONSIVE-HOI-THOAI
feature: CR-RESPONSIVE-HOI-THOAI   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-18
status: Draft          # Draft | Ready | Executing | Signed-off
lane: normal
caseCode: RPHT
sourcePrefix: ZRP:
---

# TP-CR-RESPONSIVE-HOI-THOAI: Test Plan — [Zalo Chat] Tối ưu responsive giao diện hội thoại (Z01)

> Test plan cho feature Z01, run OUTLINE-1712 đợt 3. Nguồn AC/BR = `wiki/qa/intake/INTAKE-CR-RESPONSIVE-HOI-THOAI.md` §2 (tài liệu **đã tự đánh mã** BR-01…BR-20, AC-01…AC-31, CR-01, CR-02 → **giữ nguyên mã gốc**, không gán mã mới) + tài liệu gốc `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại.md` (168 dòng, Approved, updatedAt 2026-10-26; trích nguồn `ZRP:<dòng>`).
> Brief chung: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (quy ước §4, danh sách cấm §5, quyết định Hồng §7, bài học §8, quyết định sau đợt 2).
> Test-DESIGN chạy shift-left. **GA-01…GA-07 của intake đã được Hồng duyệt (17/12)** → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định. **Plan này không đề xuất GA mới.** Q mới: Q-17…Q-19 (planner, §5.2) và Q-20…Q-24 (Phase 3, intake mục 10) tiếp nối intake; case phụ thuộc Q chặn: viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ" (và theo quy tắc SCORING HB-064: AC chỉ có case Chờ không tính vào phần thiếu khi chấm design).
> **Đồng bộ 18/12 (sau gộp 7 part + review loop 0):** TP khớp file case `wiki/qa/test-cases/CR-RESPONSIVE-HOI-THOAI.md` — **213 case = nhóm A 183 ([RPHT_001]–[RPHT_183]) + nhóm B 30 ([RPHT_184]–[RPHT_213]), `Chờ` 18** (ước ban đầu ≈ 290 / B ≈ 25 / Chờ 19–21 — chênh do gộp mốc biên vào chuỗi nhiều bước, không bỏ vế BR/AC nào). Mọi ID `[RPHT_nnn]` trong TP là **ID sau review loop 0** (bảng ID part → ID file gộp: `wiki/qa/test-cases/_parts-CR-RESPONSIVE-HOI-THOAI/ID-MAP.md`). Review: `wiki/qa/reviews/REVIEW-CR-RESPONSIVE-HOI-THOAI.md` (PASS 91,33; 0 MF).

## 1. Scope

- **FEAT:** Không có FEAT spine — `CR-RESPONSIVE-HOI-THOAI (Z01)` — trên **web desktop** Zalo Chat (Chăm sóc khách hàng → Hội thoại, `ZRP:153`): bố cục danh sách hội thoại / nội dung chat / vùng "chưa chọn hội thoại" theo chiều rộng trang (ngưỡng **880 / 1220 CSS px**), icon quay lại danh sách ở `< 880`, thanh Thông tin hội thoại cố định chiều rộng + chế độ sidebar (`>= 1220`) / drawer (`< 1220`) + tự ẩn / hiện lại + chặn cuộn nền khi drawer, kéo resize danh sách theo trạng thái, truncate, tin nhắn / ảnh / file / soạn tin khi resize, giữ nội dung soạn / vị trí đọc / vị trí cuộn danh sách.
- **In scope (QA black-box)** — test depth: Happy / Edge / Error phủ **mọi AC (31) và mọi BR (20)** (AC-11 chỉ có case `Chờ Q-02`, xem §5.3 D1) + biên ngưỡng 879/880/1219/1220 + chuyển trạng thái + exploratory nhỏ (flaky-risk) + a11y nhẹ (nhóm B). Automation chưa cấu hình → Phase 4/5 bỏ qua:
  - Bố cục theo chiều rộng + vào khu vực Hội thoại + icon quay lại (BR-01, BR-02 vế danh sách/chat, BR-04, BR-20 vế bố cục; AC-07, AC-08, AC-11, AC-23, AC-24; §6.1 ngưỡng theo viewport — [RPHT_007], quy tắc không AC → nhóm A; §6.2, §6.3).
  - Thanh Thông tin: chiều rộng cố định, chặn kéo resize, sidebar / drawer, đóng, click ngoài, backdrop trong suốt, popup phía trên (BR-05, BR-06, BR-10, BR-11, BR-19; AC-01, 02, 12, 13, 14, 29).
  - Máy trạng thái tự ẩn / hiện lại + resize nhiều lần (BR-07, 08, 09, 13, BR-02 vế thanh; AC-03, 04, 05, 06, 16, 17, 18, 20).
  - Chặn cuộn nền khi drawer + kéo resize danh sách (BR-12, BR-14; AC-15, 19, 21, 22; `ZRP:98`).
  - Truncate, tin nhắn / ảnh / file / soạn tin khi resize, giảm chiều cao, zoom (BR-15, BR-16, BR-20 vế chiều cao + zoom; AC-25, 26, 30, 31).
  - Quay lại danh sách, giữ vị trí cuộn danh sách, giữ nội dung soạn, giữ vị trí đọc (BR-03, BR-17, BR-18; AC-09, 10, 27, 28).
  - Giữ vị trí cuộn danh sách khi danh sách cạnh chat (§4.1, `ZRP:52` — [RPHT_179], [RPHT_180]) và Sidebar Thành viên / Sidebar Nhóm chung theo quy tắc sidebar / drawer (GA-04 đã duyệt, Expected khẳng định — [RPHT_181]–[RPHT_183]); **nhóm A** (3 case GA-04 chuyển từ nhóm B sang A sau review SF-3).
  - QA bổ sung (nhóm B, 30 case = 14,1%): exploratory, a11y nhẹ, regression chéo, các Q không chặn (ĐO & GHI).
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `ZRP:56-58`, không viết case):** thay đổi chức năng / dữ liệu / phân quyền của hội thoại, tin nhắn, thông tin khách hàng · **cách hiển thị nội dung bên trong** thanh Thông tin hội thoại · cơ chế ẩn / hiện top bar và thanh điều hướng chung của Gopany (thuộc Z04 KGHT). Không viết case mobile / cảm ứng / trình duyệt di động (GA-03). Không viết case dưới 390 px.
- **Ranh giới với feature cùng đợt (tránh nhân đôi):**
  - **Z04 KGHT** (đã đối chiếu `TP-CR-KHONG-GIAN-HIEN-THI.md` §7.3 "ranh giới KGHT ↔ RPHT" — khớp, không phải sửa gì): KGHT giữ "top bar / right sidebar / khung Goni luôn ẩn" kể cả khi resize + mở/đóng sidebar Thông tin (ZKG AC-09, AC-11), chỉ kiểm sidebar ở `>= 1220`, **không** khẳng định sidebar vs drawer / ngưỡng px / giữ vị trí cuộn. RPHT **không** kiểm top bar / right sidebar; chỉ kiểm ngưỡng 880 / 1220, danh sách, thanh Thông tin. Chung PC: build đã có Z04 (GA-01). Case AC-23 / AC-24 của RPHT chỉ kiểm **bố cục theo chiều rộng**, không kiểm top bar.
  - **Z08 DDST:** vùng soạn tin **đã mở rộng** / thu gọn khi resize thuộc DDST (TP-CRNR-DINH-DANG-SOAN-TIN §5 X-6; `CRNR-DINH-DANG-SOAN-TIN.md:39`). RPHT khối P5 chỉ kiểm vùng soạn tin ở **trạng thái mặc định**; biến thể "soạn tin mở rộng" ghi 1 case nhóm B ([RPHT_210], Q-24) phụ thuộc Z08 được triển khai.
  - **Z05 BLHT:** responsive của bộ lọc không viết ở BLHT (`TP-CRNR-BO-LOC-HOI-THOAI.md:37, :332`; `CRNR-BO-LOC-HOI-THOAI.md:378`) → RPHT chỉ kiểm danh sách giãn / truncate, **không** kiểm menu lọc; 1 case ĐO & GHI nhóm B ([RPHT_213], Q-12) xem ô tìm kiếm / bộ lọc ở đầu danh sách khi giãn toàn khu vực.
  - **Z02 NGTF:** dòng xem trước dạng "Tên người gửi: tên file dài" dùng làm dữ liệu truncate (BR-15); không lặp quy tắc rút gọn 20 ký tự của Z02 ([RPHT_212] nhóm B kiểm một dòng + "…" khi thu hẹp, Expected theo ZNG đã chốt).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-31 mỗi AC ≥ 1 case (vế `[n]` nào có Given/Then riêng thì có case riêng). BR-01…BR-20 + §6 không có AC riêng (intake §2.3: 8 quy tắc) → **nhóm A**, Trace ghi BR / mục §6. Thực tế 183 case nhóm A; AC-11 chỉ có `Chờ Q-02` ([RPHT_014], [RPHT_015]) |
| System / E2E | ✅ | Máy trạng thái thanh Thông tin (CHƯA / SB / DR / ẨN / ĐÓNG) × 3 khoảng chiều rộng × có/không hội thoại; chuỗi resize nhiều bước (khối P3 [RPHT_058]–[RPHT_098]); luồng danh sách ↔ chat ↔ quay lại (khối P6 [RPHT_155]–[RPHT_178]). Không E2E xuyên service (không có hard gate) |
| Regression | ✅ | `regression-scope`: G036 (khung chat 390–1600 px), NR sidebar Thành viên / Nhóm chung, Z02 truncate — chỉ **case QA bổ sung** ([RPHT_211]–[RPHT_213]); không viết lại case của feature khác |
| Exploratory | ✅ (5 charter [RPHT_196]–[RPHT_200] + 2 case trình duyệt khác [RPHT_201], [RPHT_202], nhóm B) | `flaky-risk`: kéo cửa sổ liên tục, resize nhanh qua nhiều ngưỡng, zoom + resize, popup mở lúc resize, mở drawer lúc cuộn quán tính, Firefox / Edge; Back/Forward [RPHT_203], [RPHT_204] |
| Accessibility (a11y) | ✅ (nhẹ, **5 case nhóm B** [RPHT_191]–[RPHT_195], ĐO & GHI) | Tài liệu không có AC a11y → không khẳng định Expected (Q-10): Esc đóng drawer, focus vào / trả focus, nhãn icon quay lại / đóng, Tab không rơi vào vùng ẩn, thứ tự Tab khi backdrop |
| Perf-smoke | ☐ | Tài liệu không có yêu cầu hiệu năng → **0 case**; hiệu ứng mờ / giật khi mở-đóng drawer chỉ ghi ở exploratory ([RPHT_200]). Không đặt ngưỡng thời gian |
| Security-test / cross-service-e2e / multi-tenant | ☐ | Không chạm hard gate (intake §3; `ZRP:56` không đổi quyền / dữ liệu) |

## 3. Môi trường + dữ liệu

- **Env:** môi trường `*.gopany.test` có CRM Zalo Chat (không có `.project-config.yml` → tên env chốt lúc thực thi). Chạy chính: staging/test `*.gopany.test`; local không áp dụng (cần dữ liệu Zalo thật + realtime). **Chỉ web desktop.**
- **Trình duyệt:** Chrome desktop bản mới (chính, mọi case). Firefox hoặc Edge: tối đa 2 case nhóm B ([RPHT_201], [RPHT_202], ĐO & GHI) vì hành vi chặn cuộn / overscroll khác nhau theo trình duyệt. Trình duyệt di động / thiết bị cảm ứng **không verify**.
- **Điều kiện hệ thống:** U-ADMIN đăng nhập có quyền vào Chăm sóc khách hàng → Hội thoại; tài khoản Zalo liên kết ZA-RP đang hoạt động (Active) có đủ hội thoại seed §3.2 (+ seed bổ sung); build **đã có Z04** (top bar / right sidebar / Goni ẩn trong Hội thoại — GA-01) **và Z08** nếu muốn chạy [RPHT_210] (biến thể soạn tin; thiếu → `Blocked (môi trường)`); [RPHT_212] cần Z02 đã deploy (SB-P7-02).
- **Cách dựng chiều rộng (GA-01):** chiều rộng trang = `window.innerWidth` (CSS px, 100% zoom mặc định). **Biên 879 / 880 / 1219 / 1220 dựng bằng DevTools → Toggle device toolbar / Responsive, nhập chính xác chiều rộng** (ghi `window.innerWidth` thực vào Data). Kéo cửa sổ thật chỉ dùng ở các case "resize trực tiếp" ([RPHT_007] bước 4–5, [RPHT_059], [RPHT_196]) và exploratory. Chiều cao chuẩn **900 px**; mức thấp **500 px** (GA-07). Dải kiểm 390–1920 px (GA-03); biên bắt buộc 879, 880, 1219, 1220.
- **Quy ước R0 (mọi case trừ khi ghi khác; theo Quy ước R0 của file case `wiki/qa/test-cases/CR-RESPONSIVE-HOI-THOAI.md`, mục "Môi trường và thao tác chung" — danh sách ngoại lệ chỉ lấy ở đó, không liệt kê riêng ở TP):** mở **cửa sổ ẩn danh mới** (không còn cửa sổ ẩn danh khác đang mở), đăng nhập U-ADMIN (quyền vào Chăm sóc khách hàng → Hội thoại, WS-RP, ZA-RP Active), build đã có Z04 (GA-01), bật DevTools → Toggle device toolbar / **Responsive**, **DPR = 1**, Width × Height theo bước 1 của case (mặc định 1920 × 900), zoom trình duyệt 100%. Cuối case: đặt zoom 100%, xoá soạn dở nếu có, kéo danh sách về Lw0 nếu đã kéo, đóng cửa sổ ẩn danh. Lý do: hội thoại đang chọn, cờ "đã chủ động đóng / ẩn do resize", nội dung soạn và mức zoom có thể lưu theo phiên (Q-04, Q-19) — cửa sổ mới tránh nhiễm trạng thái từ case trước (**mặc định D4, chưa Hồng chốt**). Ngoại lệ: theo danh sách ở Quy ước R0 của file case, cộng ngoại lệ ghi ở Precondition / bước của từng case (vd các case có F5 hoặc mở lại cửa sổ ẩn danh giữ trạng thái qua tải lại) — TP không liệt kê lại để hai bản không lệch chữ (review N-8).
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua; không REST-assured / Karate. Evidence: ảnh chụp toàn trang có hiển thị `window.innerWidth` (DevTools) cạnh vùng Hội thoại; thao tác chuyển trạng thái → quay video có thanh DevTools; cuộn → ảnh trước / sau có đánh dấu tên tin / tên hội thoại đầu vùng nhìn.

### 3.1 Quy ước seed (mọi part tham chiếu giống nhau)

- Mọi tên hội thoại / tin / tệp trong Expected phải lấy **nguyên văn** từ bảng §3.2–§3.4. Thứ tự danh sách = thứ tự **lúc dựng seed**: dựng ngược từ HT-60 → HT-01 để HT-01 trên cùng (nếu hệ thống sắp theo quy tắc khác thì ghi thứ tự thực ở bước đầu — **Expected luôn viết theo tên hội thoại và thứ tự tương đối so với ảnh chụp trước**, không tự chọn quy tắc sắp xếp; `ZRP:107` chỉ yêu cầu "không thay đổi quy tắc sắp xếp").
- **Không gửi tin / không nhận tin mới trong lúc chạy** (làm danh sách đổi thứ tự), trừ case ghi rõ. Case cần tin mới đến ([RPHT_206], Q-13) dùng HT-10, **chạy cuối mỗi Round**, và ghi thứ tự sau khi nhận.
- **Số "vùng nhìn thấy"** của danh sách ở H = 900 phụ thuộc chiều cao dòng build thật: ghi vào Data lần chạy đầu (dự kiến 10–12 dòng). Case cuộn danh sách đối chiếu bằng **tên dòng đầu tiên nhìn thấy** trước / sau, không dùng px tuyệt đối.
- **Case chỉ đổi trạng thái giao diện** (không đổi dữ liệu nghiệp vụ). Đổi dữ liệu duy nhất: nội dung soạn / đính kèm / trả lời chưa gửi (client) — tự dựng đầu case, tự xoá cuối case (Postcondition). Không có case làm đổi dữ liệu dùng chung nên **không có thứ tự chạy bắt buộc**, trừ ràng buộc §3.5 (badge; [RPHT_206] cuối Round).
- Nút / icon mở thanh Thông tin hội thoại, icon đóng, icon quay lại: tài liệu không nêu hình / nhãn (Q-10) → Data ghi **tên / biểu tượng thực tế của build** ở lần chạy đầu; Expected dùng cụm "icon quay lại danh sách hội thoại", "icon đóng thanh", "nút mở thanh Thông tin hội thoại" đúng chữ tài liệu.

### 3.2 Hội thoại seed (workspace WS-RP, tài khoản Zalo ZA-RP)

| Mã | Tên hội thoại (nguyên văn) | Loại | Vị trí lúc dựng | Nội dung / trạng thái | Dùng cho |
| --- | --- | --- | ---: | --- | --- |
| HT-01 | `Nguyễn Thị Lan` | Cá nhân | 1 | 6 tin ngắn `NTL-01`…`NTL-06`; đã đọc hết | Hội thoại "A" mặc định cho bố cục / thanh Thông tin (khối P1, P2, P3, P4) |
| HT-02 | `Trần Thị Phương Anh - Phòng Kinh doanh Khu vực Miền Nam - Dự án Gopany Responsive 2026` (86 ký tự) | Cá nhân | 2 | Tin cuối (xem trước) `Chị gửi em file báo giá chi tiết cho đợt triển khai quý IV năm 2026, nhớ kiểm tra lại các hạng mục trước khi gửi khách nhé` (≈ 120 ký tự); **badge chưa đọc 12** | AC-25 truncate tên + xem trước + không che thời gian / badge (khối P5). **Không mở** trước khi kiểm (§3.5) |
| HT-03 | `Nhóm Chăm sóc khách hàng khu vực Hà Nội - Hải Phòng - Quảng Ninh 2026` (69 ký tự) | Nhóm | 3 | Xem trước `Nguyễn Văn Hải: Anh em lưu ý lịch họp giao ban sáng thứ Hai tuần sau đã dời sang 14:00 chiều, mọi người xác nhận tham dự giúp mình`; **badge 5** | AC-25 (nhóm) (khối P5). Không mở trước khi kiểm |
| HT-04 | `An` | Cá nhân | 4 | Xem trước `OK`; đã đọc | **Đối chứng**: tên + xem trước ngắn **không** có `…` ở mọi chiều rộng (khối P5) |
| HT-05 | `Lê Minh Châu` | Cá nhân | 5 | **120 tin** đánh số `LMC-001`…`LMC-120` (mỗi tin 1 dòng chữ, giãn cách 1 phút), tin cuối `LMC-120` | Vị trí đọc / cuối (BR-18, AC-27, AC-28), cuộn chat (khối P4, P6); **AC-27[3] / AC-28[3] dùng HT-05 (`LMC-060`) hoặc HT-47 (`VMK-30`), không dùng HT-35**. "Đang đọc" = cuộn sao cho `LMC-060` nằm giữa vùng nhìn. **Entry:** drawer Thông tin của HT-05 phải cuộn được ở H = 500 (§4) |
| HT-06 | `Cửa Hàng Hoa Mai` | Cá nhân | 6 | **≥ 100 tin chưa đọc** (badge 2–3 chữ số; ghi giá trị badge hiển thị thực: `99+` hay số cụ thể) + icon trạng thái nào có sẵn trên dòng (ghim / tắt thông báo / nhãn — nếu build có thì đặt và ghi tên icon) | Badge rộng + trạng thái không bị đẩy ra / cắt (AC-07, AC-25). Không mở trước khi kiểm |
| HT-07 | `Bùi Gia Hân` | Cá nhân | 7 | Tin hỗn hợp theo §3.3 (văn bản dài, chuỗi liền, ảnh ngang, ảnh dọc, file tên dài, liên kết `LINK-01`, tin để trả lời) | AC-13, AC-26, AC-30, BR-11 (khối P2, P5) |
| HT-08 | `Nhóm Test Responsive 8 thành viên` | Nhóm | 8 | 8 thành viên, có `Hà Mỹ Linh`; 4 tin `NTR-01`…`NTR-04`, **≥ 1 tin `NTR-nn` do thành viên khác U-ADMIN / ZA-RP gửi, hiển thị avatar người gửi** (SB-P2 c) | Hội thoại nhóm cho bố cục / thanh; popup từ chức năng trong thanh (AC-29, [RPHT_050]–[RPHT_055]); Sidebar Thành viên ([RPHT_181], [RPHT_182], Q-14 / Q-23) |
| HT-09 | `Nguyễn Hoàng Thiên Phúc - Trưởng nhóm Kinh doanh Khu vực Tây Nguyên - Dự án Gopany Responsive 2026` (98 ký tự) | Cá nhân | 9 | 4 tin ngắn `NHTP-01`…`NHTP-04`; đã đọc hết | **Tên dài ở đầu chat** (AC-25): không che icon quay lại / thao tác đầu hội thoại (khối P5) |
| HT-10 | `Cao Thị Mỹ Duyên` | Cá nhân | 10 | 3 tin `CTMD-01`…`CTMD-03` | Tin mới đến khi chat ẩn (Q-13, [RPHT_206]): từ điện thoại khách gửi `CTMD-MOI-01` |
| HT-11…HT-60 | `Khách RP 011` … `Khách RP 060` (số 3 chữ số = số thứ tự) | Cá nhân | 11…60 | Mỗi hội thoại 1 tin `Tin nền 011`…`Tin nền 060`; đã đọc | Làm danh sách đủ dài để cuộn (≥ 5 màn hình). Ngoại lệ ghi đè ở dưới (HT-35, HT-44, HT-46, HT-47, HT-48); case dùng thêm `Khách RP 055`, `Khách RP 059`, `Khách RP 060` làm hội thoại "khác" (vd [RPHT_012] chọn `Khách RP 060` ở cuối danh sách) |
| HT-35 | `Đỗ Thanh Tùng` (thay `Khách RP 035`) | Cá nhân | 35 | 12 tin `DTT-01`…`DTT-12`; đã đọc | **Hội thoại "A" sâu trong danh sách** — AC-09, AC-10, BR-17 soạn dở (chủ yếu khối P6 và [RPHT_013]): phải cuộn danh sách xuống mới thấy. **Không dùng cho AC-27[3] / AC-28[3]** (12 tin ngắn: không có phần "đang đọc", không xuống dòng lại) |
| HT-44 | `Nhóm Tệp Responsive RP` (thay `Khách RP 044`) — **SB-P7-02** | Nhóm | 44 | ZA-RP + thành viên `Trương Nguyễn Hoàng Bảo Ngọc`; **tin cuối** là tệp `Bao-cao-ket-qua-kinh-doanh-quy-4-nam-2026-ban-cuoi-da-duyet.xlsx` do `Trương Nguyễn Hoàng Bảo Ngọc` gửi (không đặt tên gợi nhớ); đã đọc; **dựng sau khi Z02 đã deploy** (phụ thuộc Z02) | [RPHT_212] (dòng xem trước "Tên người gửi: tên file dài" khi thu hẹp 1920 → 390). Thiếu → `Blocked (môi trường)` |
| HT-46 | `Hà Mỹ Linh` (thay `Khách RP 046`) — **SB-P7-01** | Cá nhân | 46 | Cùng người là thành viên HT-08, **không phải bạn bè Zalo** của ZA-RP (header có chip Nhóm chung, `NRTK:299`); 2 tin `HML-01`, `HML-02` do `Hà Mỹ Linh` gửi; đã đọc | [RPHT_183] (Sidebar Nhóm chung mở từ chip Nhóm chung — lối mở khác, GA-04). Thiếu → `Blocked (môi trường)` |
| HT-47 | `Võ Minh Khôi` (thay `Khách RP 047`) — **SB-P6-01** | Cá nhân | 47 | **60 tin** `VMK-01`…`VMK-60` giãn cách 1 phút, mỗi tin = mã tin + đoạn cố định ≈ 230 ký tự (xem dưới bảng); đã đọc hết | AC-28[1] / BR-18: cần tin **xuống dòng lại** khi resize (tin HT-05 chỉ 1 dòng ngắn). "Đang đọc" = `VMK-30` giữa vùng nhìn. Dùng ở [RPHT_169], [RPHT_170], [RPHT_171], [RPHT_174], [RPHT_176]. **Thiếu → các case này `Blocked (môi trường)`** |
| HT-48 | `Phan Thị Thu Thảo` (thay `Khách RP 048`) | Cá nhân | 48 | 5 tin `PTTT-01`…`PTTT-05` | Hội thoại "B" để chuyển A → B → A (GA-02, Q-04, Q-22; [RPHT_157], [RPHT_178], [RPHT_188], [RPHT_189]) |

Đoạn cố định của `VMK-nn` (SB-P6-01): `VMK-nn Báo cáo khảo sát khách hàng khu vực phía Bắc: tổng hợp ý kiến về thời gian phản hồi, chất lượng tư vấn, quy trình giao hàng và đề xuất cải tiến cho quý tiếp theo, đề nghị các bộ phận liên quan rà soát và phản hồi trước cuối tuần.`

**Danh sách trống / không chọn:** trạng thái "chưa có cuộc hội thoại được mở" (AC-07, AC-24, BR-01) dựng bằng cửa sổ ẩn danh mới vào Hội thoại **mà không click hội thoại nào** — hệ thống có tự giữ hội thoại đang chọn từ phiên trước không là **Q-19** (không chặn; [RPHT_184] đo trước cách dựng). **Khối P1 / P4 / P5:** hệ thống tự mở sẵn một hội thoại → ghi Data, case `Blocked (môi trường)`, không bịa kết quả. **Khối P6 / P7** (cần "chỉ có danh sách" ở `< 880`): bấm icon quay lại danh sách, ghi Data, không cần `Blocked`.

### 3.3 Dữ liệu tin nhắn trong HT-07 `Bùi Gia Hân` (AC-26, AC-30, BR-15, BR-16)

| Mã tin | Nội dung | Dùng cho |
| --- | --- | --- |
| `TXT-DAI` | Đoạn văn 5 câu ≈ 480 ký tự, bắt đầu `Chào anh chị, em gửi lại toàn bộ nội dung trao đổi hôm qua` và kết thúc `…em xin cảm ơn.` | Xuống dòng theo chiều rộng chat (BR-16) |
| `TXT-LIEN` | Chuỗi 90 ký tự **liền, không khoảng trắng**: `A1B2C3D4E5` lặp 9 lần | Kiểm không tràn / không đẩy ngoài vùng chat; **cách ngắt (xuống dòng giữa chuỗi hay cuộn ngang trong tin) là Q-18** → chỉ khẳng định "không tràn ra ngoài vùng hiển thị, không che" (Expectation `ZRP:24`) ([RPHT_136]), vế cách ngắt ĐO & GHI ([RPHT_209]) |
| `ANH-NGANG` | Ảnh `anh-ngang-1600x900.jpg` — tỷ lệ gốc 16:9 (1,778) | Ảnh giữ đúng tỷ lệ: đo `rộng ÷ cao` hiển thị bằng DevTools ở mỗi chiều rộng chat, so với 1,778; dung sai ghi vào Data (tài liệu không có dung sai → không tự đặt ngưỡng). **Tin do khách gửi** (SB-P2 b) |
| `ANH-DOC` | Ảnh `anh-doc-600x1200.jpg` — tỷ lệ gốc 1:2 (0,5) | Như trên, với ảnh dọc. **Tin do khách gửi** |
| `FILE-DAI` | Tệp `Bao-cao-ket-qua-kinh-doanh-quy-4-nam-2026-ban-cuoi-da-duyet.xlsx` (64 ký tự gồm đuôi) | File không chen lấn / không đẩy ngoài. **Tin do khách gửi**; tên file dài cắt "…" hay xuống dòng = Q-21 ([RPHT_133] chỉ khẳng định không chen / không bị đẩy) |
| `LINK-01` | Tin **do khách gửi** `Xem chi tiết báo giá tại https://gopany.vn/bao-gia` (**SB-P2 a**; dựng cùng HT-07, trước HT-06…HT-01 để không đổi thứ tự) | Liên kết dưới backdrop / click liên kết: [RPHT_043], [RPHT_044], [RPHT_047] (+ nhóm B [RPHT_195], [RPHT_211]; thiếu `LINK-01` thì bỏ vế liên kết ở hai case nhóm B) |
| `TL-05` | Tin chữ ngắn `TL-05` do khách gửi | Tin để **trả lời** → vùng trả lời hiển thị trên ô soạn tin |

SB-P2 (b): `ANH-NGANG`, `ANH-DOC`, `FILE-DAI`, `LINK-01`, `TL-05` là tin **do khách gửi** (canh trái, nằm ngoài vùng drawer) — [RPHT_045].

Nội dung **soạn dở** (client, chưa gửi) dùng ở khối P6 / P7 (tự dựng đầu case, xoá cuối case):
- `DT-TXT` = `Em gửi anh bản nháp hợp đồng, anh xem giúp em` (45 ký tự).
- `DT-ANH` = ảnh đính kèm `dinh-kem-1.jpg` (800×600).
- `DT-FILE` = tệp đính kèm `hop-dong-nhap.pdf`.
- `DT-TL` = trả lời tin `DTT-08` (HT-35) / `LMC-118` (HT-05).
- Chuỗi nhập thử `RP-P5-CAO` (ĐG), `RP-P7-Z08` ([RPHT_210]) — xoá, không gửi.

### 3.4 Bảng tra Expected (writer lấy trực tiếp, không tự suy diễn)

**(a) Bố cục danh sách / chat theo chiều rộng** (chưa mở thanh Thông tin; suy từ `ZRP:82-84`, BR-01, BR-02, BR-04, BR-20). Ký hiệu **L** = danh sách hội thoại, **C** = nội dung chat, **VT** = vùng thông báo chưa chọn hội thoại, **↩** = icon quay lại danh sách.

| Chiều rộng W (CSS px) | Đang chọn hội thoại A (chat hiển thị) | Chưa chọn hội thoại | Sau khi click ↩ (A vẫn được chọn) |
| --- | --- | --- | --- |
| 1920 · 1221 · **1220** | L + C; không ↩ | L + VT | — |
| **1219** · 1000 · 881 | L + C; không ↩ | L + VT | — |
| **880** | L + C; không ↩ | L + VT | — |
| **879** · 600 · 390 | **chỉ C** (giãn vào phần của L) + ↩ trước tên hội thoại | **chỉ L** (giãn toàn khu vực), VT ẩn | **chỉ L** (giãn toàn khu vực); không ↩ (chat đang ẩn); A giữ được chọn |

Quy tắc đi kèm: ↩ hiển thị **khi và chỉ khi** `W < 880`, đang chọn hội thoại **và** chat đang hiển thị (`ZRP:91`). Chuyển `879 → 880` (mở rộng): sau "quay lại" → L + C của A; chưa chọn → L + VT; đã đóng hội thoại (thao tác hiện tại) → L + VT, không tự mở lại A (**`Chờ Q-02`**, `ZRP:108`; [RPHT_014], [RPHT_015]).

**(b) Chuỗi chuyển trạng thái thanh Thông tin** (máy trạng thái suy từ BR-06…BR-13, AC-03…AC-06, AC-16…AC-20; tính tay, đã đối chiếu từng bước với chữ BR/AC). Trạng thái thanh: **SB** = sidebar mở · **DR** = drawer mở · **ẨN** = ẩn do resize, chưa chủ động đóng · **ĐÓNG** = user đã chủ động đóng · **CHƯA** = chưa từng mở. Mọi chuỗi bắt đầu từ trạng thái do **user thao tác tường minh** (mở / đóng bằng nút) nên **không phụ thuộc mặc định Q-03**. Hội thoại đang chọn = HT-01 (HT-08 cho nhóm).

| Chuỗi | Bước (W CSS px → trạng thái thanh; L = danh sách cạnh chat) | Trace | Khối (case thực: xem dưới bảng) |
| --- | --- | --- | --- |
| **S-A** tự ẩn khi thu hẹp | Bắt đầu 1400, mở thanh → **SB**, L hiện · →1221 **SB** · →**1220 SB** (AC-03[1], vẫn hiện cả L, C, sidebar) · →**1219 ẨN** (L, C vẫn hiện; **không** tự thành DR) · →1000 **ẨN** · →880 **ẨN**, L hiện | BR-07, AC-03 | P3 |
| **S-B** mở lại ở 880–1220 | Từ S-A bước 1000 (**ẨN**): mở thanh → **DR**, chiều rộng chat **không đổi** · →900 **DR** · →881 **DR** · →**880 DR**, L hiện · →**879**: thanh → **ẨN** và **L ẩn**, C + ↩ hiện | BR-06, BR-08, AC-04, AC-05 | P3 |
| **S-C** mở lại ở < 880 | Từ S-B bước 879 (**ẨN**): mở thanh → **DR** · →600 **DR** · →390 **DR** (không tự đóng khi tiếp tục thu hẹp) · đóng bằng icon đóng → **ĐÓNG** (hoặc click backdrop) | BR-08 vế 2, AC-06 | P3 (đóng `< 880`: P3; đóng 880–1220: P2) |
| **S-D** không tự mở drawer khi mở rộng | Bắt đầu 700, thanh **ẨN** (chưa đóng): →880 **ẨN**, L + C hiện, ↩ biến mất · →1000 **ẨN** · →1219 **ẨN** (không DR) · →**1220 SB** (tự hiện lại, BR-09 vế 1) | BR-09, AC-16 | P3 |
| **S-E** DR → SB | Bắt đầu 1000, mở thanh → **DR** · →1219 **DR** · →**1220 SB**, chiều rộng thanh **bằng DR** (AC-17), L hiện · →**1219 ẨN** (BR-07 / BR-13: qua ngưỡng áp dụng lại tự ẩn) | BR-09 vế 2, BR-13, AC-17 | P3 |
| **S-F** thẳng ≥1220 → <880 | Bắt đầu 1500, **SB** → thẳng **700**: thanh **ẨN**, **L ẩn**, chỉ C + ↩ (không cần dừng ở 1220 / 880) | BR-13, BR-02, AC-20[1] | P3 |
| **S-G** mở lại + qua lại 880 | Từ S-F: mở thanh ở 700 → **DR** · →1000: **DR vẫn mở**, L hiện cạnh C · →**700**: thanh **ẨN** + L **ẩn** cùng lúc | BR-13, BR-08, AC-20[2] | P3 |
| **S-H** thẳng nhiều khoảng, quay lại | 1500 **SB** → thẳng **390** (**ẨN**, L ẩn) → thẳng **1500**: **SB** hiện lại, L hiện · 1500 **SB** → 1000 **ẨN** → 1500 **SB** | BR-13, BR-09 | P3 |
| **S-I** 4 trạng thái → ≥1220 (AC-18) | [1] **CHƯA** (tải trang ở 1000, không mở) →1220: **không** tự mở · [2] mở ở 1400, →1000 **ẨN**, →1400: **SB** tự hiện · [3] mở ở 1400, **đóng bằng icon đóng (ĐÓNG)**, →1000, →1400: **không** tự mở · [4] như [3] rồi mở lại ở 1400 (SB), →1000 **ẨN**, →1400: **SB** tự hiện | BR-09, BR-10, AC-18 | P3 |
| **S-J** không hội thoại | Chưa chọn, 1500: L + VT · →880 L + VT · →879 **chỉ L** (VT ẩn), không ↩, thời gian / badge không bị che · →880 L + VT (thanh không mở được vì không có chat) | BR-01, BR-02, AC-07 | P1 |
| **S-K** quay lại rồi mở rộng | 700, chọn HT-35: chỉ C + ↩ → click ↩: chỉ L, HT-35 giữ chọn → →880: L + C của HT-35, **không ↩** → →700: chỉ C của HT-35 + ↩ (BR-02: hội thoại đang chọn) | BR-03, BR-04, AC-10 | P1 / P6 |

**Case thực của từng chuỗi (ID sau review loop 0):** S-A [RPHT_058] · S-B [RPHT_063] (+ [RPHT_066] vế 879) · S-C [RPHT_069] (đóng `< 880`: [RPHT_070] icon, [RPHT_071] backdrop) · S-D [RPHT_073] · S-E [RPHT_077] · S-F [RPHT_092] · S-G [RPHT_093] · S-H [RPHT_094], [RPHT_095] · S-I [RPHT_079] ([1]), [RPHT_080] ([2]), [RPHT_081]–[RPHT_083] ([3]), [RPHT_084]–[RPHT_085] ([4]) · S-J [RPHT_008]–[RPHT_010] (AC-07 chính [RPHT_009]) · S-K [RPHT_013]. Chuỗi gộp nhiều mốc W vào 1 case, mỗi mốc có dòng Expected theo số bước riêng.

**(c) Mốc zoom trên màn hình 1920 device px** (phục vụ AC-31, `ZRP:74`: CSS px = device px ÷ zoom; số lẻ giữ nguyên, **không làm tròn**):

| Zoom | CSS px | Khoảng | | Zoom | CSS px | Khoảng |
| --- | ---: | --- | --- | --- | ---: | --- |
| 100% | 1920 | ≥ 1220 | | 175% | 1097,14 | 880–1220 |
| 110% | 1745,45 | ≥ 1220 | | 200% | 960 | 880–1220 |
| 125% | 1536 | ≥ 1220 | | 250% | 768 | < 880 |
| 150% | 1280 | ≥ 1220 | | 300% | 640 | < 880 |
| 90% | 2133,33 | ≥ 1220 | | | | |

Cửa sổ rộng (device px) để chạm biên ở các mức zoom **thực dùng trong case** ([RPHT_151], [RPHT_152], [RPHT_154]; `Z(n%, D)`, §3.6):
- Quanh 1220 CSS px: 125% → **1525** px = 1220; **1524** px = 1219,2 (lẻ, `Chờ Q-06` làm tròn) · 150% → **1830** px = 1220; **1829** px = 1219,33 (lẻ, `Chờ Q-06`).
- Quanh 880 CSS px: 125% → **1100** px = 880; **1099** px = 879,2 (lẻ, `Chờ Q-06`) · 150% → **1320** px = 880; **1319** px = 879,33 (lẻ, `Chờ Q-06`).
- Mốc không sát ngưỡng, **đã khẳng định**: width thiết bị **1300** — 100% = 1300, 125% = **1040**, 150% = **866,67** (< 880 theo mọi cách làm tròn: 866 / 867 → chưa chọn hội thoại: VT ẩn, chỉ L giãn toàn khu vực; [RPHT_154], review SF-1). Mốc `1759` (200% = 879,5) và `1539` (175% = 879,43) của bản TP trước **không dùng** (đã bỏ).
- Mức zoom khác (90% = 2133,33 CSS px — [RPHT_153] bước 7 dùng; 110% / 175% / 200% / 250% / 300%): [RPHT_153] `Chờ Q-06` (D2 §5.3). 125% / 150% khẳng định ở [RPHT_145]–[RPHT_150], [RPHT_154], [RPHT_198] (mặc định D2).

### 3.5 Ràng buộc chạy

- **Thứ tự chạy:** [RPHT_009], [RPHT_124], [RPHT_125], [RPHT_128] chạy **đầu tiên mỗi Round** (cần HT-02 / HT-03 / HT-06 **còn badge**); [RPHT_206] chạy **cuối mỗi Round** (nhận tin mới `CTMD-MOI-01` vào HT-10 làm đổi thứ tự danh sách; Round sau, Expected các case đọc theo ảnh chụp trước của chính case — §3.1).
- **Badge:** HT-02, HT-03, HT-06 chỉ còn badge **trước lần mở đầu tiên**. Các case dùng badge của chúng (AC-07, AC-25 — [RPHT_009], [RPHT_124], [RPHT_125], [RPHT_128]) phải chạy **trước** mọi case mở các hội thoại này, hoặc dựng lại badge bằng tin chưa đọc từ điện thoại khách (làm hội thoại đó nhảy lên đầu danh sách → ghi thứ tự mới, Expected theo tên). Case khác không mở HT-02 / HT-03 / HT-06.
- Case mở HT-35 / HT-05 / HT-07 để soạn dở: Postcondition xoá nội dung soạn / bỏ đính kèm / bỏ trả lời.
- Case đo bằng DevTools Responsive: tắt "Device pixel ratio" mô phỏng khác 1 (giữ DPR = 1) để `innerWidth` = giá trị nhập.
- **Kéo resize danh sách (khối P4, [RPHT_113]–[RPHT_123], …):** mọi case kéo ghi Lw0 ở đầu và **kéo đường biên về Lw0** (±1 px) ở bước cuối. Nếu [RPHT_187] (nhóm B) cho thấy chiều rộng danh sách đã kéo **được lưu ngoài phiên** (tài khoản / server) → trước các case bố cục khối P1 / P5 và Z04 (X-1 Z04) phải thêm **bước đặt lại chiều rộng danh sách mặc định**; chạy [RPHT_187] sớm trong Round để biết.

### 3.6 Thủ tục chung (định nghĩa đúng như file case — mục "Quy ước dữ liệu và điều kiện chung")

| Ký hiệu | Định nghĩa |
| --- | --- |
| **Đặt W = n / H = n** | Nhập Width (hoặc Height) = n vào ô Responsive, giữ chiều còn lại; **chờ bố cục ngừng chuyển động** rồi mới quan sát / đo / chụp; đọc `window.innerWidth` (`innerHeight`) ở Console — phải bằng n, khác thì ghi giá trị thực vào Data. "Nhập thẳng một lần" = nhập ngay giá trị cuối, không qua giá trị trung gian (BR-13) |
| **C0** | Chọn hội thoại: click dòng hội thoại trong danh sách. Ở `W < 880` nếu đang hiển thị nội dung chat của hội thoại khác (hệ thống tự giữ lựa chọn — Q-19) thì bấm icon quay lại danh sách trước rồi mới chọn; ghi vào Data |
| **C1** | Sau khi chọn hội thoại, nếu thanh Thông tin đang hiển thị (mặc định chưa chốt — Q-03) thì bấm icon đóng thanh; ghi trạng thái mặc định quan sát được vào Data (dữ liệu cho Q-03) |
| **MT** — mở thanh tường minh | (Sau khi chọn hội thoại ở `W >= 1220`) thanh đã hiện sẵn → bấm icon đóng thanh rồi bấm nút mở thanh; chưa hiện → bấm nút mở. Kết thúc: sidebar, thao tác cuối của user là "mở" → không phụ thuộc Q-03. Theo BR-09 vế 4, nhánh "đóng rồi mở" cho kỳ vọng giống nhánh "mở" |
| **MT-W** | Như MT nhưng ở W hiện tại: `< 1220` → drawer (BR-06); `>= 1220` → sidebar |
| **ĐT** — đóng thanh tường minh | (Ở `W >= 1220`) thanh chưa hiện → bấm nút mở rồi bấm icon đóng; đã hiện → bấm icon đóng. Thao tác cuối là "đóng", chưa mở lại → khi resize thanh không tự mở lại (BR-09 vế 4, BR-10) |
| **ĐG** — "thao tác gửi dùng được", **không gửi thật** | Nhập chuỗi thử `RP-P5-CAO` vào ô soạn tin; nút gửi hiển thị trọn trong vùng nhìn, `document.elementFromPoint(x, y)` tại tâm nút trả về nút gửi (hoặc phần tử con), nút không mờ / không disabled; sau đó **xoá nội dung, không bấm gửi** — gửi tin làm đổi thứ tự danh sách seed dùng chung (§3.1, §3.5). Muốn bấm gửi thật → cần hội thoại seed riêng chưa có trong TP (điểm chờ Hồng, §5.3 "ĐG") |
| **Z(n%, D)** — dựng mức zoom (AC-31) | Responsive Width = D (device px, DPR 1), zoom trình duyệt n% (Ctrl + / Ctrl − / Ctrl + 0 hoặc menu ⋮ → Thu phóng), chờ ổn định; đọc `innerWidth` và `visualViewport.width`; CSS px = D ÷ n (`ZRP:74`). **Responsive không áp zoom vào `innerWidth` (đọc vẫn = D)** → cách dự phòng: tắt Responsive, gắn DevTools bên phải, đặt zoom n%, **kéo vạch chia DevTools** tới khi `innerWidth` = giá trị đích; ghi cách dựng vào Data; **cả hai cách không đạt → `Blocked (môi trường)`**. Mốc lẻ (vd 1219,2) đọc bằng `visualViewport.width` |
| **ĐCL** — đo chồng lấn / nằm trong vùng | Inspect phần tử, Console `$0.getBoundingClientRect()`. "Không che / không chồng" theo chiều ngang = mép phải phần tử trái ≤ mép trái phần tử phải; theo chiều dọc = mép dưới phần tử trên ≤ mép trên phần tử dưới. "Nằm trong chiều rộng chat" = left ≥ left khung nội dung chat và right ≤ right khung nội dung chat |
| **W0** (GA-06, Q-01) | "Mức nhỏ nhất hiện tại" của thanh = CSS `min-width` của phần tử thanh (DevTools → Computed), hoặc chiều rộng đo trên build trước CR khi kéo hết cỡ về phía hẹp. Ghi **một lần** ở lần chạy đầu (Entry §4), dùng chung cho mọi case nhắc W0; so khớp ±1 px. Ký hiệu đo: **Wt** = chiều rộng thanh / drawer, **Wc** = chiều rộng vùng nội dung chat, **Wkv** = chiều rộng khu vực hội thoại (`ZRP:75`), **Lw** = chiều rộng danh sách (Computed width) |
| **Đo vị trí cuộn** | Không đo px tuyệt đối (§3.1): **L0 / L** = tên dòng hội thoại đầu tiên nhìn thấy; **T0 / T1** = ảnh chụp cùng khung trước / sau (ghi tên tin đầu vùng nhìn); **T** (khối P4) = mã tin `LMC-nnn` đầu tiên nhìn thấy trọn vẹn; **Y** = `window.scrollY`. **Đ0** = cuộn `Lê Minh Châu` để `LMC-060` nằm giữa vùng nhìn. "Đang ở cuối" = vừa chọn `Lê Minh Châu`, `LMC-120` ở đáy khung (GA-02, không dung sai; vùng sát đáy → [RPHT_190]); "đang đọc" = `LMC-060` (HT-05) / `VMK-30` (HT-47) khoảng giữa vùng nhìn |
| **Đ1D / ĐTL** | **Đ1D** (một dòng): chiều cao phần tử tên / xem trước bằng chiều cao phần tử tương ứng của dòng đối chứng `An` / `OK` (HT-04) ±1 px, không có ký tự ở dòng thứ hai. **ĐTL** (tỷ lệ ảnh): `rect.width ÷ rect.height` so với 1,778 (`ANH-NGANG`) / 0,5 (`ANH-DOC`); không có dung sai → ghi sai lệch vào Data, lệch rõ rệt = không giữ tỷ lệ |
| **Fail giữa chừng** (case nhiều bước) | Ghi `Fail` cho Round đó tại **bước đầu tiên sai** (số bước + mốc W / zoom vào Note / defect); các mốc sau vẫn chạy tiếp và ghi Actual nếu dựng được trạng thái, hoặc `NA` cho mốc phụ thuộc bước sai — không đánh `Pass` phần còn lại khi chưa chạy |

## 4. Entry / Exit criteria

- **Entry (execution):** (không có FEAT → không có `deps.qa`)
  - Tính năng Z01 đã deploy lên env `*.gopany.test`, build đã có Z04 (GA-01).
  - Seed §3.2–§3.3 đã dựng (60 hội thoại, HT-02 / 03 / 06 còn badge) **+ seed bổ sung:** SB-P2 (`LINK-01`, người gửi = khách, `NTR-nn` do thành viên khác), SB-P6-01 (HT-47 `Võ Minh Khôi`, 60 tin `VMK-01…60` — thiếu → các case [RPHT_169], [RPHT_170], [RPHT_171], [RPHT_174], [RPHT_176] `Blocked (môi trường)`), SB-P7-01 (HT-46 `Hà Mỹ Linh` — [RPHT_183]), SB-P7-02 (HT-44 `Nhóm Tệp Responsive RP`, phụ thuộc Z02 — [RPHT_212]).
  - **Kiểm 1 lần khi dựng seed:** drawer Thông tin hội thoại của HT-05 **cuộn được ở H = 500** ([RPHT_100], [RPHT_101], [RPHT_106]; [RPHT_103] cần drawer **không** cuộn được ở H = 900 — vẫn cuộn → H = 1200 → vẫn cuộn → `NA`); ghi số dòng nhìn thấy của danh sách ở H = 900; ghi tên / biểu tượng nút mở thanh, icon đóng, icon quay lại (Data); **ghi W0 (quy ước W0, §3.6)** một lần.
  - DevTools có Responsive mode; công cụ quay video; Firefox / Edge nếu chạy [RPHT_201], [RPHT_202]; build có Z08 nếu chạy [RPHT_210].
  - Test-DESIGN (case) shift-left, không chờ các điều kiện trên.
- **Exit (sign-off):**
  - AC coverage = 100%: AC-01…AC-31, BR-01…BR-20, CR-01, CR-02 và 8 quy tắc §2.3 intake mỗi mục ≥ 1 case (case `Chờ Q-nn` **KHÔNG tính phủ**, liệt kê riêng, chốt khi Q được trả lời). **Mã chỉ có case Chờ:** AC-11 (`Chờ Q-02` — [RPHT_014], [RPHT_015]); AC-31 có case khẳng định ([RPHT_145]–[RPHT_150], [RPHT_154]) + Chờ ([RPHT_151]–[RPHT_153]) nên **không** chỉ-Chờ nếu D2 giữ mặc định. Theo review loop 0: acCoverage headline 30/30 (loại AC-11, HB-064), nghiêm 30/31 = 96,8%.
  - Blocking severity pass = 100%; open critical defects = 0.
  - Evidence đầy đủ cho mọi case pass (ảnh chụp kèm `window.innerWidth`, quay video cho chuỗi resize).
  - Case `Blocked (môi trường)` (không dựng được "chưa chọn hội thoại" — Q-19; thiếu seed bổ sung; thiếu trình duyệt thứ hai; thiếu build Z08 / Z02; zoom không dựng được — Z(n%, D)) và `Chờ Q-nn` còn mở (18 case) → ghi vào báo cáo sign-off là phần chưa phủ.
- *(Lưu ý: repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

## 5. Rủi ro / lane

- **Lane:** normal (2 flag: `regression-scope`, `flaky-risk`; không hard gate).
- **Hard gates chạm:** không có (`data-integrity` — mất nội dung đang soạn chỉ là dữ liệu phiên giao diện, nâng ưu tiên P1 cho case BR-17 chứ không nâng flag; `security-test`, `cross-service-e2e`, `multi-tenant-isolation` không chạm, `ZRP:56`).

| Rủi ro | Xử lý trong plan |
| --- | --- |
| Biên 879 / 880 / 1219 / 1220 và số lẻ khi zoom — flaky, dễ lệch ±1 | Dựng bằng DevTools nhập đúng số, ghi `innerWidth` thực; chờ bố cục ổn định (không còn chuyển động) rồi mới chụp / đối chiếu; mốc lẻ do zoom ([RPHT_151]–[RPHT_153]) → `Chờ Q-06`; [RPHT_154] (866,67) khẳng định vì cách xa 880 |
| Cờ "ẩn do resize" / "đã chủ động đóng" lưu theo hội thoại hay chung, và lưu qua F5 hay không (**Q-04**) | R0 = cửa sổ ẩn danh mới mỗi case; chuỗi S-A…S-K chỉ dùng **một hội thoại** (HT-01) → không dính Q-04; case chuyển hội thoại khi thanh mở = `Chờ Q-04` ([RPHT_087]–[RPHT_091]) |
| Mặc định thanh khi vào hội thoại ở ≥1220 (**Q-03**) | Mọi chuỗi bắt đầu từ thao tác mở / đóng tường minh; chỉ [RPHT_086] "vào hội thoại lần đầu ở ≥1220" `Chờ Q-03` |
| Backdrop phủ đến đâu (**Q-05**) | Click / lăn trên **vùng chat** khẳng định đúng chữ BR-11 / BR-12 / AC-15; **lăn / click lên danh sách hội thoại và thanh điều hướng trái** = `Chờ Q-05` ([RPHT_048], [RPHT_049], [RPHT_106], [RPHT_099] bước 6–7 — review SF-2); [RPHT_051], [RPHT_053], [RPHT_055] (lăn danh sách khi popup mở), [RPHT_182] bước 4, [RPHT_201] bước 4 (lăn danh sách khi drawer mở) cùng logic nhưng **chưa đặt Chờ** — chờ Hồng (§5.3 D6, CẦN Hồng quyết) |
| "Đóng hội thoại bằng thao tác hiện tại" (**Q-02**) chưa xác định thao tác | AC-11 / BR-04 vế 3 `Chờ Q-02` ([RPHT_014], [RPHT_015]) (xem điểm D1) |
| Vênh G036 BR26 ("luôn mở ở tin mới nhất") vs BR-18 ở luồng quay lại | **GA-02 (đã duyệt)**: BR-18 ưu tiên **chỉ** ở luồng quay lại → chọn lại cùng hội thoại ở `< 880`; chuyển A → B → A ở `>= 880` theo G036 BR26 ([RPHT_178], Trace `BR-18 · GA-02` + G036 BR26; [RPHT_189] nhóm B đo A → B → A ở `< 880`) |
| Nút Back / Forward trình duyệt, tìm kiếm / bộ lọc, tin mới khi chat ẩn, popup viewer (Q-11, Q-12, Q-13, Q-15) | Không chặn: ĐO & GHI nhóm B ([RPHT_203]–[RPHT_206], [RPHT_207], [RPHT_208]), không khẳng định Expected |
| Giả định "đang ở cuối" không có dung sai (GA-02) | Case ghi tên tin cuối (`LMC-120`) đang nhìn thấy; không đo px; [RPHT_190] đo vùng sát đáy |
| **Chiều rộng danh sách đã kéo có được lưu ngoài phiên không** ([RPHT_187], nhóm B) | Mọi case kéo ghi Lw0 và kéo về Lw0 ở hậu điều kiện; nếu [RPHT_187] cho thấy có lưu (qua F5 / phiên mới / tài khoản) → **thêm bước đặt lại chiều rộng danh sách mặc định** trước các case bố cục khối P1 / P5 và Z04 (X-1); chạy [RPHT_187] sớm trong Round (§3.5) |
| **Drawer ở 390 px: chiều rộng cố định W0 có vừa khu vực hội thoại, còn backdrop / icon đóng trong vùng nhìn không** (**Q-20**) | [RPHT_185] `Chờ Q-20` (nhóm B, KHÔNG tính phủ); các case khác ở 390 px chỉ mở drawer khi không phụ thuộc điều này |
| Chuỗi 7–15 bước ([RPHT_077] 10 bước, [RPHT_162] 11, [RPHT_168] 15): lỗi ở bước giữa làm bước sau mất ý nghĩa | Quy ước "Fail giữa chừng" (§3.6, review N-2): ghi `Fail` tại bước đầu tiên sai, mốc sau chạy tiếp hoặc `NA` |
| Seed bổ sung (SB-P6-01, SB-P7-01, SB-P7-02, LINK-01) chưa có trong bản TP trước; Z02 / Z08 chưa deploy | Case liên quan `Blocked (môi trường)` — không bịa kết quả; Entry §4 liệt kê |
| Nhiều case giống cấu trúc (3 khoảng × 5 trạng thái) dễ độn | Mỗi case có lý do riêng ghi ở Purpose; chuỗi S-A…S-K đã gộp nhiều bước vào 1 case; đã rà trùng ở ID-MAP (0 cặp trùng thật; N-3: cặp gần trùng [RPHT_142]/[RPHT_143], [RPHT_036]/[RPHT_070], [RPHT_038]/[RPHT_071] chờ D3) |

### 5.1 Ảnh hưởng chéo (brief §3; **CHỈ báo, không sửa file khác**)

Lấy từ intake §6 (X1–X11) và bổ sung từ rà chéo của planner (X12–X14). Chi tiết `file:dòng` xem intake.

| # | Đối tượng | Tác động | Hành động đề xuất cho Hồng |
| --- | --- | --- | --- |
| X1 | **G036 BR26 / BR27** (`tailieu/G036 - Giao diện khung hội thoại.md:159-160`; `wiki/qa/features/G036/04-testcases.md` nhóm BR26/BR27, vd `G036_137`…`G036_140`) | Vênh có điều kiện với BR-18 / AC-28[3] ở luồng quay lại (GA-02 đã duyệt: Z01 ưu tiên, chỉ luồng `< 880`) | Nếu BA trả lời Q-07 là BR-18 áp cho **mọi** lần chọn lại cùng hội thoại → case G036 BR26 phải sửa |
| X2 | **G036 BR28** — `G036_141`…`G036_145` (`04-testcases.md:206-210`) | Bề ngang "khung chat" 390–1600: sau Z01, ở `< 880` khung chat chiếm cả khu vực hội thoại → cách dựng khung 390 px (giả định Q-08 của G036) đổi | Không sửa; khi chạy lại G036 ghi PC "ở `< 880` danh sách ẩn, chiều rộng theo trang" |
| X3 | **`G036_159`** exploratory kéo cửa sổ 1600 → 390 → 1600 (`04-testcases.md:231`), hiện ĐO & GHI vị trí cuộn | BR-18 / AC-28[1] đã chốt kỳ vọng (giữ phần đang đọc / cuối) | Nên nâng từ ĐO & GHI thành kỳ vọng; không sửa trong run này |
| X4 | **Z04 KGHT** (`INTAKE-CR-KHONG-GIAN-HIEN-THI.md`: Q-07 / GA-04 / X-1) | Cùng màn hình + chồng AC-09 (sidebar) / AC-11 (resize) của ZKG; ZKG:103 vênh nhẹ ở drawer (GA-05 đã duyệt: chỉ áp cho sidebar `>= 1220`) | Khi plan KGHT: AC-09 chỉ khẳng định "mở / đóng, hai thanh vẫn ẩn"; không khẳng định sidebar / drawer / ngưỡng px (thuộc RPHT) |
| X5 | **`NR-THONG-TIN-TK-NHOM-CHUNG.md`** `TTN3_58`, `TTN3_59`, `TTN3_62`…`TTN3_64` (dòng 298–304) | Precondition "sidebar phải đang mở / đóng" chỉ đúng `>= 1220`; ở `< 1220` thanh là drawer, `< 880` tự ẩn (GA-04) | Không sửa; ghi PC "W ≥ 1220" khi chạy |
| X6 | **Z07 phó nhóm**, **G011** (không mô tả resize panel) | Hiển thị theo quyền ở thanh = nội dung bên trong → ngoài phạm vi; baseline "mức nhỏ nhất hiện tại" chỉ có từ build (Q-01, GA-06) | Không cần case |
| X7 | **Z02 NGTF** (`ZNG:73-75`, :84) | "sidebar" ở Z02 = danh sách hội thoại (khác Z01); "mobile 20 ký tự" chưa gắn ngưỡng 880 (Q-08) | Dữ liệu truncate dạng "Tên người gửi: tên file dài" ở HT-02 / HT-03 đủ dùng; [RPHT_212] kiểm thêm khi thu hẹp (HT-44, phụ thuộc Z02) |
| X8 | **Z08 DDST** — `CRNR-DINH-DANG-SOAN-TIN.md:39` (case chồng Z01 BR-16), `TP-CRNR-DINH-DANG-SOAN-TIN.md:70` | Đã thống nhất: DDST chỉ kiểm vùng soạn tin **đã mở rộng** khi resize; RPHT khối P5 chỉ trạng thái mặc định → **không chồng** nếu giữ đúng ranh giới §1; [RPHT_210] ghi **Q-24** (`ZDD:22` "rời hội thoại … vùng soạn thu gọn", `ZDD:87` BR-04 — đã đối chiếu nguồn Z08 bản 17/12: dòng 22 = "Quay lại hội thoại đang soạn", dòng 21 = "Tiếp tục tại vị trí đang chỉnh sửa") | Gửi BA chung Z08 / Z01 (Q-24) |
| X9 | **Z05 BLHT** — `CRNR-BO-LOC-HOI-THOAI.md:378`, `TP-CRNR-BO-LOC-HOI-THOAI.md:37, :53, :332` | BLHT loại "responsive (thuộc Z01 / Z04)" → RPHT là nơi duy nhất; Z01 không có BR nào về menu lọc nên chỉ ghi 1 case ĐO & GHI ([RPHT_213], Q-12) | Báo Hồng: không ai kiểm menu lọc ở `< 880` — chấp nhận hay yêu cầu BA bổ sung |
| X10 | `NR-TIM-NHOM-CHUNG.md:287` (case a11y / responsive 2 kích thước popup nhóm chung) | Không chồng (popup, không phải bố cục trang) | Không |
| X11 | **Z03 dán ảnh / Z11 xem trước file / `CRNR-TRINH-XEM-ANH.md` `TXAN_159`** | Dữ liệu đính kèm của BR-17 dùng ảnh / file; popup / viewer ở Q-15; `TXAN_159` chỉ kiểm viewer khi zoom — không chồng | Chỉ ghi nhận |
| X12 | **`G034`, `CR-005`, `CR-001`** (chức vụ / phân công) | Nội dung bên trong thanh Thông tin → không thuộc Z01 | Không |
| X13 | **G020** (`tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md:220-223` vẫn vẽ tiêu đề "Quản lý tin nhắn") | Spec chưa cập nhật theo Z04 (X-2 của KGHT) — không liên quan Z01 | Không |
| X14 | Hai bản cũ cùng nguồn `… (1).md`, `… (1) (1).md` | Không khác nội dung với bản 17/12 (intake §1: so bằng mắt, chưa chạy `diff`) | Nếu Hồng cần chắc 100%: chạy `diff` trên máy |

Không phát hiện case hiện có nào **sai** vì Z01 (chỉ cần bổ sung PC chiều rộng); logic cũ duy nhất bị Z01 ưu tiên là G036 BR26 ở luồng quay lại (X1).

### 5.2 Câu hỏi cần BA (Q) — 24 câu: 5 chặn nhóm + 2 chặn cục bộ (Q-17, Q-20), 17 không chặn

Q-01…Q-16 lấy từ intake §5 (căn cứ + xử lý tạm xem intake); **Q-17, Q-18, Q-19 do planner bổ sung** từ việc tính Expected trên seed (bài học §8: quy tắc chưa chốt thì ghi Q, không tự chọn); **Q-20…Q-24 phát sinh ở Phase 3** (mã tạm Q-P2-01, Q-P5-01, Q-P6-01, Q-P7-01, Q-P7-02 → chính thức theo ID-MAP; nội dung + dòng nguồn ở intake mục 10). **Không có Q chặn toàn cục** → không đánh Chờ hàng loạt. Cột "Case `Chờ` / xử lý" dùng ID thực của file case (sau review loop 0); cột "Part" = khối chủ đề (§7).

| Q | Nội dung rút gọn | Loại | Case `Chờ` / xử lý | Part |
| --- | --- | --- | --- | --- |
| **Q-02** | "Đóng cuộc hội thoại bằng thao tác hiện tại" là thao tác nào; dùng được ở `< 880` khi chỉ còn chat không | **Chặn nhóm** | `Chờ Q-02` ×2: [RPHT_014], [RPHT_015] (AC-11 — đóng hội thoại ở `< 880` / `>= 880` rồi mở rộng; AC-11 không có case phủ khác). Xem D1 | P1 |
| **Q-03** | Mặc định thanh Thông tin khi vừa vào hội thoại ở `>= 1220` (mở sẵn hay đóng); phân biệt "chưa từng mở" / "đã chủ động đóng" lần đầu | **Chặn nhóm** | `Chờ Q-03` ×1: [RPHT_086] ([RPHT_087], [RPHT_089] đồng phụ thuộc). Các chuỗi S-I [1][3] ([RPHT_079], [RPHT_081]–[RPHT_083]) dựng bằng thao tác tường minh → **không Chờ** | P3 |
| **Q-04** | Cờ "ẩn do resize / chủ động đóng" lưu theo hội thoại hay chung; chuyển hội thoại khi thanh đang mở thì giữ mở hay đóng | **Chặn nhóm** | `Chờ Q-04` ×5: [RPHT_087]–[RPHT_091] (chuyển HT-01 → HT-08 khi SB mở; ẩn do resize / ĐÓNG của A áp cho B không; F5 giữ cờ không [RPHT_090]; chọn lại HT-01 [RPHT_091]) | P3 |
| **Q-05** | Backdrop phủ toàn viewport hay chỉ khu vực hội thoại; click / lăn lên danh sách / thanh điều hướng trái khi drawer mở | **Chặn nhóm** | `Chờ Q-05` ×4: [RPHT_048] (click danh sách), [RPHT_049] (click thanh điều hướng trái), [RPHT_106] (lăn trên thanh điều hướng trái), [RPHT_099] bước 6–7 (lăn trên danh sách, review SF-2). Click / lăn trên **chat** → khẳng định. [RPHT_051], [RPHT_053], [RPHT_055], [RPHT_182] bước 4, [RPHT_201] bước 4 chưa đặt Chờ (§5.3 D6, CẦN Hồng quyết) | P2, P4 |
| **Q-06** | "Phạm vi zoom đang hỗ trợ" và làm tròn px lẻ khi zoom | **Chặn nhóm** | `Chờ Q-06` ×3: [RPHT_151] (mốc lẻ quanh 1220: 1219,2 / 1219,33), [RPHT_152] (quanh 880: 879,2 / 879,33), [RPHT_153] (mức zoom ngoài 125% / 150%). [RPHT_154] (866,67) đã khẳng định (review SF-1). Xem D2 | P5 |
| **Q-17** (planner) | BR-03 "vị trí cuộn **trước khi mở** cuộc hội thoại": nếu ở `>= 880` user cuộn danh sách **thêm** sau khi mở A rồi mới thu hẹp xuống `< 880` và quay lại, danh sách về vị trí lúc mở A hay vị trí cuộn cuối cùng? (AC-09 chỉ nêu luồng chọn A ở `< 880`) | **Chặn cục bộ** | `Chờ Q-17` ×2: [RPHT_160], [RPHT_161] (cuộn thêm xuống / lên đầu ở 1000 rồi thu hẹp 700 và quay lại). Luồng AC-09 gốc ([RPHT_155]–[RPHT_157], [RPHT_159]) khẳng định | P6 |
| Q-01 | "Mức nhỏ nhất hiện tại" của thanh và "giới hạn resize hiện tại" của danh sách là bao nhiêu px | Không chặn | GA-06 (đã duyệt): ĐO & GHI từ build, so bằng nhau ±1 px giữa SB / DR / các lần mở (AC-01: [RPHT_028], [RPHT_029], [RPHT_032], [RPHT_077], [RPHT_078]); AC-21 `giữ giới hạn hiện tại` = không đẩy chat ra ngoài ([RPHT_113]–[RPHT_116], [RPHT_120]–[RPHT_123], [RPHT_128]); đo riêng [RPHT_186] | P2, P4 |
| Q-07 | BR-18 áp riêng luồng `< 880` hay mọi lần chọn lại | Không chặn | **GA-02** (đã duyệt): case AC-10 / AC-27[3] / AC-28[3] Trace `GA-02` ([RPHT_167], [RPHT_173]–[RPHT_177]); 1 case A → B → A ở ≥880 theo G036 BR26 ([RPHT_178]); [RPHT_189] (A → B → A ở `< 880`, ĐO & GHI) | P6 |
| Q-08 | Cận dưới / trên chiều rộng desktop; "mobile" của Z02 có trùng `< 880` | Không chặn | **GA-03** (390–1920; biên 879/880/1219/1220) | tất cả |
| Q-09 | "Giảm chiều cao" đến mức nào | Không chặn | **GA-07** (900 và 500 px; [RPHT_139]–[RPHT_144]) | P5 |
| Q-10 | Phím Esc, focus, nhãn / tooltip icon, hiệu ứng mở / đóng drawer | Không chặn | 5 case a11y [RPHT_191]–[RPHT_195] + case hiệu ứng [RPHT_200] nhóm B ĐO & GHI; [RPHT_105] chỉ ghi phần tử focus | P7 |
| Q-11 | Back / Forward trình duyệt khi chat ↔ danh sách ở `< 880` (cùng ý **Q-10 của KGHT**: chọn hội thoại có đổi URL / lịch sử trình duyệt không) | Không chặn | [RPHT_203], [RPHT_204] ĐO & GHI. **Gửi BA chung với KGHT Q-10** | P7 |
| Q-12 | Khi quay lại danh sách: từ khoá tìm / bộ lọc / tab (Z05, G017, G020) giữ không; tin mới đổi thứ tự thì "vị trí cuộn" hiểu theo px hay theo hội thoại | Không chặn | [RPHT_205], [RPHT_206] bước 5, [RPHT_213] ĐO & GHI; không khẳng định | P7 |
| Q-13 | Tin mới đến hội thoại đã chọn khi chỉ hiện danh sách: badge / xem trước / đã đọc | Không chặn | [RPHT_206] exploratory ĐO & GHI (HT-10), chạy cuối Round | P7 |
| Q-14 | Sidebar Thành viên / Nhóm chung và các lối mở thanh khác có theo cùng quy tắc sidebar / drawer | Không chặn | **GA-04** (đã duyệt): chế độ / chiều rộng / tự ẩn **khẳng định, nhóm A** ([RPHT_181]–[RPHT_183], chuyển từ nhóm B sau review SF-3; [RPHT_050]–[RPHT_055] popup); [RPHT_199] (popup lúc resize) nhóm B | P2, P7 |
| Q-15 | Popup / trình xem ảnh-file mở từ drawer hoặc từ chat khi drawer chưa đóng; tầng hiển thị | Không chặn | AC-29 khẳng định cho popup **từ chức năng trong thanh** (đúng chữ BR-19; [RPHT_050]–[RPHT_055]); popup khác / viewer ĐO & GHI ([RPHT_043] chỉ khi sidebar, [RPHT_199], [RPHT_207], [RPHT_208]) | P2, P7 |
| Q-16 | ZKG:103 vênh ở drawer | Không chặn | **GA-05** (đã duyệt): chỉ cách ghi Trace | — |
| **Q-18** (planner) | Chuỗi dài **không có khoảng trắng** (`TXT-LIEN`): ngắt giữa chuỗi để xuống dòng hay cuộn ngang trong tin? BR-16 chỉ nói "xuống dòng theo chiều rộng chat" | Không chặn | [RPHT_136]: Expected chỉ khẳng định "không tràn ra ngoài vùng chat / không che / không vỡ layout" (`ZRP:24`, BR-16 vế không đẩy ra ngoài); cách ngắt ĐO & GHI ở [RPHT_209]. Gửi BA cùng Q-21 | P5, P7 |
| **Q-19** (planner) | Hệ thống hiện có **giữ hội thoại đang chọn** khi rời khu vực Hội thoại rồi quay lại không (AC-23 giả định có)? Trạng thái "chưa chọn" (AC-24) dựng bằng cách nào (phiên mới / đóng hội thoại / tải lại)? | Không chặn | [RPHT_184] đo trước; cách dựng thực tế ghi vào Data; không dựng được (khối P1 / P4 / P5) → `Blocked (môi trường)`, không bịa kết quả; khối P6 / P7 dựng bằng icon quay lại | P1 |
| **Q-20** (Phase 3) | Chiều rộng cố định của thanh (W0, BR-05 "ở mọi kích thước trang") lớn hơn / gần bằng khu vực hội thoại ở 390 px: drawer giữ W0 (tràn / che hết chat, còn backdrop để click đóng không) hay co theo khu vực? Icon đóng có luôn trong vùng nhìn? (`ZRP:109, :110, :96`) | **Chặn cục bộ** (1 case nhóm B) | `Chờ Q-20` ×1: [RPHT_185], KHÔNG tính phủ | P2 |
| Q-21 (Phase 3) | BR-15 "và các trường hiển thị một dòng tương ứng" gồm trường nào ngoài tên + xem trước (tên file trong thẻ file, trích tin trong vùng trả lời, tên người gửi trong nhóm)? Tên file dài trong thẻ file cắt "…" một dòng hay xuống dòng? (`ZRP:119`) | Không chặn | [RPHT_133] chỉ khẳng định thẻ file không chen / không bị đẩy ra ngoài; cách hiển thị tên file ghi Data. Gửi BA cùng Q-18 | P5 |
| Q-22 (Phase 3) | Nội dung soạn dở / đính kèm / trả lời của A có được giữ khi A → B → A (BR-17 chỉ nói "của cuộc hội thoại đã chọn")? (`ZRP:121`) | Không chặn | [RPHT_188] nhóm B ĐO & GHI. Gửi BA cùng Q-07, kèm kết quả [RPHT_189] | P6 |
| Q-23 (Phase 3) | Thanh đang hiện Sidebar Thành viên / Nhóm chung bị ẩn do resize rồi tự hiện lại ở `>= 1220` (hoặc mở lại bằng nút mở thanh): hiện lại nội dung cuối hay về Sidebar Thông tin? GA-04 chỉ chốt chế độ + chiều rộng (`ZRP:113, :57`; `NRTK:75, :298-299`) | Không chặn | [RPHT_181] bước 5, [RPHT_182] bước 5 / 8 (nhóm A, chỉ ghi Data, không chấm); [RPHT_199] bước 5 (nhóm B, ĐO & GHI). Gửi BA kèm Q-14 | P7 |
| Q-24 (Phase 3) | Khu vực soạn tin đang mở rộng (Z08): qua ngưỡng 880 / thu hẹp có tự thu gọn không; "quay lại danh sách rồi chọn lại" ở `< 880` có tính là "rời hội thoại" của Z08 (`ZDD:22`; BR-04 `ZDD:87` → vùng soạn thu gọn) không? | Không chặn | [RPHT_210] bước 3 / 5 / 7 ĐO & GHI. Gửi BA chung Z08 / Z01 | P7 |

**Số case `Chờ` thực = 18** (nhóm A 17, nhóm B 1): Q-02 ×2 · Q-03 ×1 · Q-04 ×5 · Q-05 ×4 (gồm [RPHT_099] bước 6–7) · Q-06 ×3 ([RPHT_151]–[RPHT_153]; [RPHT_154] đã khẳng định) · Q-17 ×2 · Q-20 ×1 ([RPHT_185]) — khớp Thống kê file case; ước ban đầu của TP ≈ 19–21. Chỉ đúng vế phụ thuộc, Note "KHÔNG tính phủ".

### 5.3 Điểm CẦN Hồng quyết (chưa chốt — planner không tự chốt)

**ĐÃ CHỐT (brief §7, §8 — không phải điểm mở):** GA-01…GA-07 duyệt 17/12; shift-left Phase 2–3, case phụ thuộc Q chặn viết đủ bước + `Chờ Q-nn` + "KHÔNG tính phủ"; AC chỉ có case Chờ không tính vào phần thiếu acCoverage khi chấm design (HB-064); không sửa case của feature cũ bị ảnh hưởng chéo. **Các mục D1…D6 và ĐG dưới đây chưa được Hồng chốt** — mặc định đang áp là tạm thời, case viết theo mặc định và ghi trong Note.

- **D1.** Q-02: coi "thao tác đóng hội thoại hiện tại" = **thao tác đóng có sẵn trong build** (ghi vào Data) để **khẳng định** AC-11 / BR-04 vế 3, hay giữ `Chờ Q-02` như intake (thực tế 2 case Chờ [RPHT_014], [RPHT_015]; AC-11 không có case phủ khác — acCoverage nghiêm 30/31 = 96,8%, headline 30/30 sau HB-064)? Case hiện áp dụng intake (Chờ).
- **D2.** AC-31 zoom: coi **125% và 150%** (CSS px 1536 / 1280 trên màn 1920) là "trong phạm vi desktop hỗ trợ" để viết case khẳng định (theo `ZRP:74` đơn vị CSS px + BR-20), mốc lẻ + mức khác `Chờ Q-06`; hay Chờ cả 5? Case hiện: 125% / 150% khẳng định ([RPHT_145]–[RPHT_150], [RPHT_154], [RPHT_198]); `Chờ Q-06` ở [RPHT_151]–[RPHT_153]. Nếu Hồng chọn Chờ cả 5 mức → [RPHT_145]–[RPHT_150], [RPHT_154] bước 2–3, [RPHT_198] bước 2, 3, 5 đổi thành `Chờ Q-06`, AC-31 chỉ còn Chờ (acCoverage nghiêm 29/31 = 93,5%).
- **D3.** Quy mô: số thực **213 case** (A 183 / B 30 = 14,1%, vượt mức ≈ 8,6% ước ban đầu nhưng ≤ ~15% intake §8) thay ước ≈ 290 — do gộp mốc biên vào chuỗi nhiều bước, không bỏ vế BR/AC nào (review: không sót biên 879/880/1219/1220). Chấp nhận hay yêu cầu rút thêm (N-3 review: gộp [RPHT_142]+[RPHT_143]; [RPHT_036]→[RPHT_070]; [RPHT_038]→[RPHT_071])?
- **D4.** Quy ước R0 (cửa sổ ẩn danh mới mỗi case, ≈ 213 × 3 Round ≈ 640 lượt dựng) và dựng biên bằng DevTools Responsive: chấp nhận không? Bác thì Precondition của gần như mọi case phải viết lại.
- **D5.** Z05: không ai kiểm responsive của menu lọc ở `< 880` (X9) — [RPHT_213] chỉ ĐO & GHI; chấp nhận hay đề nghị BA bổ sung.
- **ĐG.** "Thao tác gửi dùng được" kiểm **không gửi thật** (`elementFromPoint`, §3.6) để giữ thứ tự seed; muốn bấm gửi thật cần hội thoại seed riêng (chưa có trong TP) — chấp nhận hay bổ sung seed.
- **D6 (review SF-2 + SF-6 loop 1 — CẦN Hồng quyết, chưa chốt).** [RPHT_051], [RPHT_053], [RPHT_055] (lăn danh sách khi popup mở) **và [RPHT_182] bước 4 (nhóm A), [RPHT_201] bước 4 (nhóm B)** (lăn chuột trên danh sách hội thoại khi drawer đang mở, Expected khẳng định dòng đầu danh sách vẫn là L0) **cùng logic Q-05** với [RPHT_099] bước 6–7 (danh sách có thuộc backdrop không) nhưng **chưa đặt `Chờ Q-05`** — chờ Hồng. Nếu BA trả lời Q-05 "danh sách vẫn cuộn được" → sửa [RPHT_051] bước 8, [RPHT_182] bước 4 (nhóm A, Trace `BR-12 · GA-04`, gồm cả [RPHT_201]) và viết lại [RPHT_099] bước 6–7 theo câu trả lời. **Hướng nếu Hồng chọn xử lý như [RPHT_099]:** [RPHT_182] bước 4 → `Chờ Q-05` + "KHÔNG tính phủ" (Chờ nhóm A 17 → 18, tổng Chờ 18 → 19; Q-05 ×4 → ×5); [RPHT_201] bước 4 → ĐO & GHI (nhóm B, không tính Chờ). Nếu Hồng chọn "danh sách thuộc backdrop" → không đổi gì.

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/CR-RESPONSIVE-HOI-THOAI.md` (file gộp sau Phase 3 + review loop 0: 213 case); part gốc giữ nguyên làm nguồn ở `wiki/qa/test-cases/_parts-CR-RESPONSIVE-HOI-THOAI/CR-RESPONSIVE-HOI-THOAI-P1…P7.md` (ID cũ chỉ có nghĩa trong file part); bảng ID cũ → mới, Q tạm → chính thức, rà trùng: `wiki/qa/test-cases/_parts-CR-RESPONSIVE-HOI-THOAI/ID-MAP.md`
- Review: `wiki/qa/reviews/REVIEW-CR-RESPONSIVE-HOI-THOAI.md` (loop 0: PASS 91,33, 0 MF, 5 SF, 6 N)
- Test runs: `wiki/qa/test-runs/CR-RESPONSIVE-HOI-THOAI_*.md`
- Intake: `wiki/qa/intake/INTAKE-CR-RESPONSIVE-HOI-THOAI.md` (bảng ánh xạ mã §2, ảnh hưởng chéo §6, Q-01…Q-16 §5, GA-01…GA-07 §7, mục 10 Q-17…Q-24)
- Nguồn: `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại.md` (không có ảnh `Z01-*.png`)
- Plan liên quan cùng đợt: `wiki/qa/intake/INTAKE-CR-KHONG-GIAN-HIEN-THI.md` (Z04)
- FEAT: không có (brief §1) — không tick §4.4

## 7. Chia part cho writer (số thực sau gộp)

Số thực **213 case** (A 183, B 30 = 14,1%; `Chờ` 18) thay ước ban đầu ≈ 290 (nhóm A ≈ 265, B ≈ 25 = 8,6%, `Chờ` ≈ 19–21). 7 part viết song song, **mỗi part tự khai seed + tự dựng / tự xoá nội dung soạn dở**; không part nào dựa state do part khác để lại. Bước gộp đã **đánh số lại liên tục** `[RPHT_001]…[RPHT_213]` (nhóm A khối P1 → P7, rồi nhóm B); ID part gốc (`RPHT_001–021`, `101–138`, `201–241`, `301–327`, `401–431`, `501–527`, `601–628`) chỉ còn trong file part và ID-MAP. "Khối Pn" = chủ đề của part n.

| Part (khối) | Đường dẫn part | Phạm vi BR / AC / mục | Dải ID thực (file gộp) | Số thực | Seed dùng | Q / GA chính |
| --- | --- | --- | --- | ---: | --- | --- |
| **P1** — Bố cục danh sách / chat / vùng thông báo + icon quay lại + vào khu vực | `…/_parts-CR-RESPONSIVE-HOI-THOAI/CR-RESPONSIVE-HOI-THOAI-P1.md` | CR-01 · BR-01 · BR-02 (vế danh sách / chat / VT) · BR-04 · BR-20 (vế bố cục khi vào khu vực) · AC-07 · AC-08 · AC-11 · AC-23 · AC-24 · `ZRP:91` (điều kiện icon) · **§6.1 ngưỡng theo viewport ([RPHT_007], ngoài dự kiến TP, nhóm A)** · bảng §3.4(a), S-J, S-K | [RPHT_001]–[RPHT_020] (A) · [RPHT_184] (B) | 21 (A 20 + B 1) | HT-01, HT-02, HT-03, HT-06 (badge, trước khi mở), HT-08, HT-35, HT-60 | GA-01, GA-03 · Q-02 (Chờ), Q-19 |
| **P2** — Thanh Thông tin: chiều rộng, chặn kéo, sidebar / drawer, đóng, click ngoài, popup | `…/CR-RESPONSIVE-HOI-THOAI-P2.md` | CR-02 · BR-05 · BR-06 · BR-10 · BR-11 · BR-19 · AC-01 · AC-02 · AC-12 · AC-13 · AC-14 · AC-29 · `ZRP:36, :96, :97` | [RPHT_021]–[RPHT_057] (A) · [RPHT_185] (B) | 38 (A 37 + B 1) | HT-01, HT-07 (link `LINK-01` / nút / ảnh dưới backdrop), HT-08 (popup từ Sidebar Thành viên → popup Thông tin tài khoản `Hà Mỹ Linh`, `NRTK:75`; nếu build chưa có thì dùng popup khác mở từ chức năng trong thanh và ghi Data) | GA-01, GA-03, GA-04, GA-06 · Q-01, Q-05 (Chờ), Q-10, Q-15, Q-20 (Chờ, B) |
| **P3** — Máy trạng thái tự ẩn / hiện lại + resize nhiều lần | `…/CR-RESPONSIVE-HOI-THOAI-P3.md` | BR-02 (vế thanh tự ẩn) · BR-07 · BR-08 · BR-09 · BR-13 · AC-03 · AC-04 · AC-05 · AC-06 · AC-16 · AC-17 · AC-18 · AC-20 · chuỗi S-A…S-I (đóng drawer `< 880` — vế AC-06: [RPHT_070], [RPHT_071]) | [RPHT_058]–[RPHT_098] (A; không B) | 41 | HT-01, HT-08 (1 case nhóm), HT-01 → HT-08 (Q-04) | GA-01, GA-03, GA-06 · Q-03, Q-04 (Chờ) |
| **P4** — Chặn cuộn nền khi drawer + kéo resize danh sách | `…/CR-RESPONSIVE-HOI-THOAI-P4.md` | BR-12 · BR-14 · AC-15 · AC-19 · AC-21 · AC-22 · `ZRP:98` (hover biên danh sách `< 880`) | [RPHT_099]–[RPHT_123] (A) · [RPHT_186]–[RPHT_187] (B) | 27 (A 25 + B 2) | HT-05 (chat cuộn dài), HT-01, danh sách HT-01…HT-60 | GA-01, GA-03, GA-06 · Q-01, Q-05 (Chờ vùng list / nav trái) |
| **P5** — Truncate, tin nhắn / ảnh / file / soạn tin, chiều cao, zoom | `…/CR-RESPONSIVE-HOI-THOAI-P5.md` | BR-15 · BR-16 · BR-20 (vế chiều cao + zoom) · AC-25 · AC-26 · AC-30 · AC-31 · `ZRP:92-94` · bảng §3.4(c) | [RPHT_124]–[RPHT_154] (A; không B) | 31 | HT-02, HT-03, HT-04, HT-06, HT-09, HT-07 (§3.3) | GA-01, GA-03, GA-07 · Q-06 (Chờ), Q-09, Q-18, Q-21 |
| **P6** — Quay lại danh sách + giữ vị trí cuộn danh sách + giữ nội dung soạn + giữ vị trí đọc | `…/CR-RESPONSIVE-HOI-THOAI-P6.md` | BR-03 · BR-17 · BR-18 · AC-09 · AC-10 · AC-27 · AC-28 | [RPHT_155]–[RPHT_178] (A) · [RPHT_188]–[RPHT_190] (B) | 27 (A 24 + B 3) | HT-35 (A sâu), HT-48 (B), HT-05 (đọc / cuối), **HT-47 (SB-P6-01, AC-28[1])**, §3.3 `DT-*` | GA-01, GA-02, GA-03 · Q-07, Q-12, Q-17 (Chờ), Q-22 |
| **P7** — Giữ cuộn danh sách §4.1 + GA-04 (nhóm A) và QA bổ sung (nhóm B): exploratory, a11y, regression chéo, Q không chặn | `…/CR-RESPONSIVE-HOI-THOAI-P7.md` | §4.1 (`ZRP:52`; [RPHT_179], [RPHT_180]) + Sidebar Thành viên / Nhóm chung theo GA-04 ([RPHT_181]–[RPHT_183], chuyển B → A sau review SF-3) + nhóm B toàn feature (phân bổ thực dưới) | [RPHT_179]–[RPHT_183] (A) · [RPHT_191]–[RPHT_213] (B) | 28 (A 5 + B 23) | HT-05, HT-07, HT-08, HT-10, HT-01, **HT-46 (SB-P7-01), HT-44 (SB-P7-02, phụ thuộc Z02)** | Q-10, Q-11, Q-12, Q-13, Q-14, Q-15, Q-18, Q-23, Q-24 |
| **Tổng** | | | [RPHT_001]–[RPHT_183] (A) · [RPHT_184]–[RPHT_213] (B) | **213** (A 183 + B 30) | | |

**Ranh giới giữa part (writer bám để không nhân đôi):**
- **Icon quay lại:** P1 sở hữu điều kiện hiển thị / không hiển thị + vị trí trước tên + chuyển sang danh sách; P6 sở hữu "giữ trạng thái sau khi bấm". AC-05[2] (P3) chỉ kiểm icon như **một vế** trong Expected của chuỗi S-B, không lập case riêng.
- **Viền thanh Thông tin (`ZRP:97`, AC-02):** P2. **Viền danh sách (`ZRP:98`, AC-21[3]):** P4.
- **Backdrop:** P2 = trong suốt (`ZRP:36, :96`) + click đóng + không kích hoạt tin dưới; P4 = **cuộn** trên backdrop (AC-15[1]) + 4 cách drawer biến mất (AC-19, gồm 2 cách đóng) — P2 chỉ dùng "đóng bằng icon / backdrop" ở AC-13, không lặp AC-19. **Vế đóng AC-06 ở `< 880`: P3 sở hữu ([RPHT_070] icon, [RPHT_071] backdrop)**; P2 giữ đóng ở 880–1220 ([RPHT_035], [RPHT_037]); ba case P2 ở 700 ([RPHT_036], [RPHT_038], [RPHT_047]) chấm AC-13 / BR-11, không chấm AC-06 (ghi "Chồng một phần" ở Note).
- **Vị trí cuộn chat khi mở / đóng drawer (ranh giới AC-13 khối P2 ↔ khối P6):** **khối P2** ([RPHT_035]–[RPHT_038], [RPHT_044]–[RPHT_047]) chấm đúng chữ AC-13 — "bố cục và vị trí cuộn của chat phía sau giữ nguyên" = **bố cục + tin đầu vùng nhìn T1 = T0** trên HT-07 (cuộn được), cuộn lại được; **khối P6** ([RPHT_172]) chấm BR-18 vế 3 / AC-28[2] — **phần đang đọc** (`LMC-060`, HT-05) ở cả 1000 và 700; AC-27[2] ở khối P6. AC-19 (khối P4: [RPHT_107], [RPHT_108], [RPHT_112]) chỉ dùng "drawer đóng, vị trí cuộn giữ nguyên" làm mốc trước khi kiểm chat cuộn lại được, không nhảy về tin mới nhất.
- **BR-17 (giữ nội dung soạn):** P6. P5 AC-26 chỉ kiểm bố cục, **không** soạn dở / đính kèm. P3 chỉ kiểm thanh / danh sách, không kiểm nội dung soạn.
- **BR-02:** vế danh sách / chat / VT → P1; vế "thanh đang mở thì tự ẩn" → P3 (chuỗi S-B, S-F).
- **BR-20:** vế bố cục khi vào khu vực → P1; vế chiều cao + zoom → P5.
- **Chờ Q:** mỗi case Chờ nằm ở part sở hữu AC / BR tương ứng (bảng §5.2); không gom part riêng.

**P7 — phân bổ nhóm B (ước ban đầu ≈ 25):** a11y 5 (Q-10) · exploratory 6 charter (kéo cửa sổ liên tục 1600 → 390 → 1600; resize nhanh qua nhiều ngưỡng; zoom + resize; popup mở lúc resize; mở drawer lúc đang cuộn; Firefox hoặc Edge cho BR-12 + resize) · Back / Forward (Q-11) 2 · tìm kiếm / bộ lọc khi quay lại (Q-12) 1 · tin mới khi chat ẩn (Q-13) 1 · Sidebar Thành viên / Nhóm chung / lối mở khác (Q-14, GA-04) 3 · popup khác / viewer ảnh-file (Q-15) 2 · cách ngắt chuỗi liền (Q-18) 1 · biến thể soạn tin mở rộng (Z08, phụ thuộc Z08 triển khai) 1 · regression chéo 3 (G036 khung chat 390 / 640 / 1000 / 1600 theo X2; dòng xem trước dạng "Tên người gửi: tên file dài" của Z02 khi thu hẹp; ô tìm kiếm / bộ lọc khi danh sách giãn — X9).

**P7 — phân bổ thực (nhóm B khối P7 = 23 case [RPHT_191]–[RPHT_213]; tổng B toàn feature = 30):** a11y 5 [RPHT_191]–[RPHT_195] · charter 5 [RPHT_196]–[RPHT_200] (kéo cửa sổ thật · quét nhanh qua ngưỡng · zoom + chiều rộng · popup lúc resize · cuộn quán tính + hiệu ứng drawer) · Firefox / Edge 2 [RPHT_201], [RPHT_202] · Back / Forward 2 [RPHT_203], [RPHT_204] · tìm kiếm / bộ lọc (Q-12) 1 [RPHT_205] · tin mới khi chat ẩn (Q-13) 1 [RPHT_206] · trình xem ảnh 2 [RPHT_207], [RPHT_208] · chuỗi liền (Q-18) 1 [RPHT_209] · Z08 soạn tin mở rộng (Q-24) 1 [RPHT_210] · regression chéo 3 [RPHT_211] (G036 BR28), [RPHT_212] (Z02), [RPHT_213] (menu lọc, X9). **Sidebar Thành viên / Nhóm chung (GA-04) không còn ở nhóm B** — chuyển nhóm A [RPHT_181]–[RPHT_183]. Nhóm B còn lại nằm ở khối khác: [RPHT_184] (P1), [RPHT_185] (P2), [RPHT_186]–[RPHT_187] (P4), [RPHT_188]–[RPHT_190] (P6).

**Lưu ý đã áp dụng khi giao writer (bài học brief §8 + đợt 1–2; vẫn là chuẩn cho vòng sửa / thực thi):**

1. **Trace:** dùng đúng mã gốc (`CR-01`, `CR-02`, `BR-01…BR-20`, `AC-01…AC-31`; quy tắc không có AC ghi BR / mục §6), thêm `GA-nn` **sau** BR / AC; trích nguồn `ZRP:<dòng>`. Case nhắc `GA-nn` ở Expected / Note → Trace **phải có** GA đó.
2. **Nhóm A (requirement):** mỗi case có `Evidence:` ở Note. Quy tắc có trong BR / bảng quy tắc mà không có AC riêng → **nhóm A**, Expected khẳng định đúng chữ tài liệu. Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được; nhóm B có `Ưu tiên` + "Loại: QA bổ sung"; **vế tài liệu đã khẳng định không được nằm trong ĐO & GHI nhóm B** (vd icon quay lại không hiện ở `>= 880`, backdrop trong suốt; GA-04 đã duyệt → nhóm A).
3. **Expected đánh số theo bước** của Steps; cột Error Code để trống.
4. **Expected phải tính được từ seed:** nêu **tên hội thoại / tên tin / chiều rộng** đúng §3.2–§3.4; dùng bảng §3.4(a)/(b)/(c); không viết "bố cục phù hợp". Đối chiếu danh sách bằng **tên dòng đầu vùng nhìn** trước / sau; ảnh giữ tỷ lệ bằng `rộng ÷ cao` so tỷ lệ gốc (dung sai ghi vào Data, không tự đặt).
5. **Q chưa chốt:** chỉ đánh `Chờ Q-nn` đúng vế phụ thuộc, Note "KHÔNG tính phủ"; **không** đánh Chờ hàng loạt (không có Q chặn toàn cục).
6. **Tự dựng / tự khôi phục:** mỗi case bắt đầu từ R0 (§3); soạn dở / đính kèm / trả lời xoá ở Postcondition; không gửi tin trừ case ghi rõ (làm đổi thứ tự danh sách).
7. **Real time / hiệu ứng:** chờ bố cục ổn định (hết chuyển động) rồi mới chụp; không assert thời gian (tài liệu không có ngưỡng); chuyển cỡ cửa sổ bằng DevTools, ghi `window.innerWidth`.
8. **Không viết case cho OOS** (`ZRP:56-58`), không case mobile, không kiểm top bar / right sidebar / Goni (Z04), không kiểm nội dung bên trong thanh Thông tin. **Không độn case:** mỗi case một lý do riêng ghi ở Purpose (nhiều biên cùng một cơ chế → gộp thành 1 case nhiều bước, theo chuỗi §3.4(b)).
9. **Danh sách cấm brief §5** vẫn áp dụng (không nạp `qa-testcase-mobile`; không đọc các file cấm). Case XSS / injection: không có trong feature này.
10. Part phải tự kiểm bằng script tạm ở **thư mục con riêng** trong scratchpad (`/tmp/claude-1001/s/010774706121/scratchpad/<việc>_RPHT/`), không ghi ở gốc.

## Lịch sử
- 2026-12-18 tạo mới (qa-test-planner, Phase 2, run OUTLINE-1712 đợt 3). GA-01…GA-07 của intake (Hồng duyệt 17/12) giữ nguyên, **không đề xuất GA mới**; bổ sung Q-17 (vị trí cuộn danh sách khi quay lại), Q-18 (chuỗi liền không khoảng trắng), Q-19 (hội thoại đang chọn khi rời / vào lại Hội thoại). Chia 7 part (intake đề xuất 6): tách nhóm B thành P7 và gộp theo ranh giới §7. Q-02…Q-06 giữ chặn nhóm đúng intake; Q-05 thu hẹp xuống vùng danh sách / thanh điều hướng trái. Điểm chờ Hồng: D1–D5 (§5.3).
- 2026-12-18 đồng bộ sau gộp + review loop 0 (qa-test-planner): seed bổ sung SB-P2 / SB-P6-01 (HT-47) / SB-P7-01 (HT-46) / SB-P7-02 (HT-44, phụ thuộc Z02), §3.2 HT-35 không dùng cho AC-27[3] / AC-28[3] (→ HT-05 / HT-47); Entry kiểm drawer HT-05 cuộn được ở H = 500 + quy ước W0; §3.6 thủ tục chung (MT / ĐT / MT-W / ĐG / Z / ĐCL / fail giữa chừng); §3.4(c) mốc lẻ thực dùng 1525 / 1524 / 1830 / 1829 / 1100 / 1099 / 1320 / 1319 / 1300 (bỏ 1759 / 1539); §3.5 thứ tự chạy ([RPHT_009] [RPHT_124] [RPHT_125] [RPHT_128] đầu, [RPHT_206] cuối Round); §5.2 thêm Q-20…Q-24, số Chờ thực 18 theo Q; §7 dải ID thực theo khối, B thực 30/213 = 14,1% (A 183), [RPHT_007] ngoài dự kiến TP, ranh giới AC-13 khối P2 / P6 và vế đóng AC-06; rủi ro chiều rộng danh sách kéo có lưu ngoài phiên ([RPHT_187]); X8 Q-24 trích `ZDD:22` / `ZDD:87` (đã đối chiếu nguồn Z08: dòng 22 là "Quay lại hội thoại đang soạn"); toàn bộ ID tham chiếu theo ID sau review loop 0 (cũ [RPHT_204]–[RPHT_206] → [RPHT_181]–[RPHT_183]; cũ [RPHT_181]–[RPHT_203] → [RPHT_184]–[RPHT_206]); §5.3 giữ D1…D5 + ĐG (chưa chốt), thêm D6 ([RPHT_051], [RPHT_053], [RPHT_055] cùng logic Q-05, chưa đặt Chờ — chờ Hồng).
- 2026-12-18 dọn nit sau re-review loop 1 (qa-test-planner, chỉ sửa TP): N-7 số ký tự seed −1 (HT-02 86, HT-03 69, HT-09 98, `FILE-DAI` 64, `DT-TXT` 45); N-8 R0 ở TP chuyển thành "theo Quy ước R0 của file case" (bỏ danh sách ngoại lệ riêng, không lệch chữ với file case); N-9 bảng zoom §3.4(c) thêm hàng 90% = 2133,33 ([RPHT_153] bước 7); SF-6 D6 + §5 / §5.2 dòng Q-05 thêm [RPHT_182] bước 4 và [RPHT_201] bước 4 (giữ nhãn CẦN Hồng quyết, chưa chốt; ghi hướng nếu chọn như [RPHT_099]). Không đổi ID, không đổi số Chờ (18).
