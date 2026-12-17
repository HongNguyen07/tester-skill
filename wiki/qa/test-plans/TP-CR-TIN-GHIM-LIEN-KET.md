---
id: TP-CR-TIN-GHIM-LIEN-KET
feature: CR-TIN-GHIM-LIEN-KET
caseCode: TGLK
createdBy: QA
createdAt: 2026-12-17
status: Approved (design xong, review 91.33 pass 17/12)          # Draft | Ready | Executing | Signed-off
lane: normal
---

# TP-CR-TIN-GHIM-LIEN-KET: Test Plan — [Zalo Chat] Mở liên kết và thông báo sao chép trong popup tin ghim

> Test plan cho 1 feature (không có FEAT spine → không tick §4.4, không claim). Nguồn AC/BR = CR `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Mở liên kết và thông báo sao chép trong popup tin ghim.md` (trích `ZTG:<dòng>`, nội dung từ dòng 3) + `wiki/qa/intake/INTAKE-CR-TIN-GHIM-LIEN-KET.md` (BR-01…BR-06, AC-01…AC-08, TOAST-01/02, Q-01…Q-08, GA-01…GA-08, X-01…X-10).
> Test-DESIGN chạy shift-left (CR Status = Approved, ZTG:8). Quyết định Hồng 17/12 (brief §7): duyệt hết GA; case phụ thuộc Q chặn → viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ"; không thu hẹp phạm vi.
> **Mã BR/AC dùng đúng mã của intake:** BR-01…BR-04, AC-01…AC-08, TOAST-01/02, CR-01/02 là mã gốc của tài liệu; **BR-05** (Data Migration, ZTG:75) và **BR-06** (giữ nguyên logic hiện tại, ZTG:30, :34-35) do QA gán — writer KHÔNG đổi mã.

## 1. Scope

- **FEAT:** CR-TIN-GHIM-LIEN-KET — trong popup **Tin nhắn** của tin ghim (popup của CR lịch sử nhóm), URL hiển thị thành liên kết có màu + gạch chân, click mở đúng địa chỉ ở tab trình duyệt mới và popup vẫn mở giữ vị trí cuộn; icon **Sao chép** hiện toast **Thành công** / **Thất bại** theo kết quả ghi bộ nhớ tạm; áp dụng cả tin ghim cũ (ZTG:13-22, :41-42, :75).
- **In scope (QA black-box):**
  - *Nhận diện + hiển thị URL (BR-01, AC-01, AC-04):* 4 dạng `http://`, `https://`, `www.…`, `zalo.me/g/…`; màu + gạch chân từng URL; văn bản/dấu câu ngoài URL giữ nguyên; nội dung không URL hiển thị văn bản.
  - *Mở liên kết (BR-02, AC-01, AC-02):* tab mới, đúng địa chỉ đủ đường dẫn, tham số, phần sau `#`.
  - *Trạng thái popup (BR-03, AC-02):* popup còn mở trên tab Zalo Chat, giữ vị trí cuộn; click nhiều liên kết liên tiếp.
  - *Loại tin (AC-03, AC-05, AC-06):* ảnh có mô tả (+ video theo GA-08), tin thu hồi, tin xóa; các vùng "nội dung đang hiển thị" khác (tên tệp, "Từ {Tên}", chuyển tiếp) chỉ ĐO & GHI theo Q-04.
  - *Toast sao chép (BR-04, TOAST-01/02, AC-07, AC-08):* chữ nguyên văn, popup còn mở, dán ra đủ văn bản + URL + xuống dòng, thất bại → thử lại thành công.
  - *Data Migration (BR-05, ZTG:75):* tin ghim cũ (ghim trước triển khai) vs tin ghim mới cùng quy tắc.
  - *Giữ nguyên logic (BR-06):* nội dung được sao chép, trạng thái khả dụng icon Sao chép, đóng/mở/cuộn popup, thao tác trong popup không kích hoạt màn phía sau (regression, X-04).
  - *Nhóm B (QA bổ sung, chỉ phần phụ thuộc Q hoặc chỉ đo được):* biên nhận diện (Q-01, Q-02 → `Chờ`), URL rất dài (Q-03), tương tác ngoài click trái + tab opener (Q-05), vị trí/thời lượng/dồn dập toast (Q-06), loại tin × toast (Q-07), a11y nhẹ, exploratory clipboard.
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo); không viết case cho phần dev kiểm.
- **Out of scope (theo CR, ZTG:32-35):** điều kiện mở popup, điều hướng đến tin trong khung chat, quyền xem lịch sử nhóm; nội dung được sao chép và trạng thái khả dụng icon Sao chép (chỉ kiểm **không đổi**, thuộc BR-06). Không viết lại case điều kiện mở popup của CRLS. Không verify trang đích của liên kết (nội dung bên thứ ba) — chỉ kiểm địa chỉ mở ra.
- **Không in-scope:** E2E xuyên service (không có luồng FE-BE nhiều bên, theo intake), perf-smoke, popup danh sách "Tin nhắn đã ghim" của G014 (khác popup, X-08), toast "Đã chuyển tiếp" của G003 (chỉ tham chiếu đo, X-10), CRLS_158/CRLS_70…78/CRLS_139 (chỉ ghi ảnh hưởng chéo, không sửa).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-08 mỗi AC ≥ 1 case; BR không có AC riêng (BR-05, BR-06, màu + gạch chân phần ngoài AC-01) → nhóm A, Expected đúng chữ tài liệu, Trace ghi BR |
| System / E2E | ✅ (System) / ☐ (E2E) | System = luồng nhiều bước trong 1 popup: cuộn → click liên kết → tab mới → quay lại; copy → toast → thử lại; dán ra ngoài. **Không E2E** (không xuyên service, không FE-BE nhiều bên) |
| Regression | ✅ | `regression-scope`: popup CRLS đã ship — đóng bằng X / Đóng / lớp phủ / Esc, giữ vị trí cuộn + nội dung đang soạn, không kích hoạt màn phía sau, nội dung copy và icon disabled không đổi (X-03, X-04) |
| Exploratory | ✅ | `flaky-risk`: quyền clipboard bị chặn/khôi phục, bấm Sao chép dồn dập, đóng popup khi toast hiện, URL/dấu câu biên. Ghi nhận bằng ĐO & GHI, không tạo case độn |
| Accessibility (a11y) | ✅ (nhẹ) | Liên kết không chỉ phân biệt bằng màu (có gạch chân), tiêu cự + Tab/Enter trên liên kết, nhãn đọc màn hình của icon Sao chép và toast. Tối đa vài case nhóm B, không audit axe đầy đủ |
| Perf-smoke | ☐ | Không chạm hiệu năng |

Hard-gate bắt buộc theo flag: không (hard gate = 0). Flag chạm: `regression-scope`, `flaky-risk`.

## 3. Môi trường + dữ liệu

- **Env:** web Gopany CRM Zalo Chat (`*.gopany.test`, theo brief §1) — `.project-config.yml` không có danh sách environments. Env chạy chính: bản test của Gopany đã triển khai CR này; khi thực thi cần xác định build/URL và ghi vào run. Trình duyệt chính: Chrome desktop (mới nhất); dò chéo ≥ 1 trình duyệt khác (Firefox hoặc Safari) cho hành vi clipboard/tab mới (flaky-risk); mỗi case ghi trình duyệt + phiên bản. Chỉ web desktop (popup CRLS dùng trên web; mobile ngoài phạm vi CR này).
- **Tài khoản (dựng theo kịch bản CRLS, GA-01):** 1 nhóm Zalo `NHOM-TGLK`, toggle **Thành viên mới xem được tin gửi gần đây = OFF**; **A** = trưởng nhóm (gửi + ghim tin, thu hồi, xóa); **B** = thành viên vào nhóm **SAU** khi toàn bộ tin ghim đã được gửi → B click tin ghim trước mốc tham gia → mở popup **Tin nhắn** (CRLS:81). Người thực thi đăng nhập Gopany bằng tài khoản của B. Điều kiện mở popup không phải đối tượng test (ZTG:34) — chỉ là điều kiện đầu.
- **Dữ liệu seed chung (A gửi + ghim TRƯỚC khi B vào nhóm).** Mã F dùng chung cho 2 part; writer tham chiếu theo mã này, không tự đặt fixture khác trừ khi ghi rõ trong Test Data của case:

| Mã | Tin ghim cần dựng | Dùng cho | Part |
|---|---|---|---|
| F01 | Văn bản có đủ: URL `http://…`, URL `https://…`, `www.example.com`, `zalo.me/g/…`; một URL kèm dấu `.` hoặc `,` đứng ngay sau; nhiều URL trên cùng dòng và ở nhiều dòng | AC-01, BR-01, BR-02 | P1 |
| F02 | Văn bản dài ≈ 120 dòng (cuộn được), URL có đường dẫn + tham số `?a=1&b=2` + `#phan` đặt ở giữa và gần cuối; URL thứ 2 khác để click liên tiếp | AC-02, BR-02, BR-03 | P1 |
| F03 | Ảnh có mô tả chứa URL | AC-03 | P1 |
| F04 | Video có mô tả chứa URL (GA-08) | BR-01 (video) | P1 |
| F05 | Văn bản không URL (có dấu chấm, ký tự gần giống URL như `abc.def` không tiền tố — chỉ đưa vào nếu không thuộc Q-01) | AC-04 | P1 |
| F06 | Tin văn bản có URL rồi **thu hồi** (ghim còn) | AC-05, GA-06 | P1 |
| F07 | Tin văn bản có URL rồi **xóa** (ghim còn) | AC-06, GA-06 | P1 |
| F08 | Tin tệp tên có dạng URL (vd `www.abc.com.pdf`); tin **chuyển tiếp** có URL; tên người gửi chứa URL ("Từ {Tên}") | Q-04 ĐO & GHI | P1 |
| F09 | Bộ tin biên nhận diện: domain trần (`example.com`, `cand.vn`), `HTTPS://` hoa/thường lẫn lộn, email, IP/`localhost`, scheme khác (`ftp://`, `mailto:`) — mô tả bằng lời, không viết chuỗi script | Q-01 → `Chờ` | P1 |
| F10 | Bộ tin biên dấu câu: URL kèm `; : ! ?`, `)`, `]`, dấu nháy, `…`; URL trong ngoặc/trích dẫn; `?`, `#`, `&`, `%` giữa/cuối URL | Q-02 → `Chờ` | P1 |
| F11 | URL rất dài không khoảng trắng (≥ 300 ký tự) | Q-03 ĐO & GHI | P1 |
| F12 | Văn bản nhiều dòng (≥ 3 dòng, có dòng trống) chứa URL, kèm 1 tin tiếng Việt có dấu / ký tự mã hóa trong URL | AC-07, BR-06 (nội dung dán), BR-02 | P2 (+P1 cho phần mã hóa) |
| F13 | Ảnh/video **không** text (icon Sao chép disabled) | BR-06, Q-07 | P2 |
| F14 | Tin tệp (icon Sao chép enabled, sao chép tên tệp), tin thu hồi/xóa còn nội dung (copy được) | Q-07, GA-05 | P2 |
| F15 | **Tin ghim cũ (migration):** nhóm/tin ghim đã tồn tại và được ghim **trước** khi build có CR này được triển khai, chứa URL (văn bản + 1 ảnh có mô tả) | BR-05 | P1 |

  **Đồng bộ từ file case 17/12 (cụ thể hoá fixture, không đổi mã F):** F05 tách **F05a** (văn bản không URL) / **F05b** (dấu chấm, số, ngày; không chứa chuỗi dạng domain — thuộc Q-01) · F08 tách **F08-tệp / F08-tên / F08-chuyển tiếp** · F09 gồm 4 bộ a–d · F10 gồm 3 bộ a–c · F12 tách **F12-mã hóa / F12-A / F12-B** · F14 tách **F14-TỆP / F14-TH / F14-XÓA** (tin riêng của nhóm toast, khác F06/F07) · F15 tách F15-văn bản / F15-ảnh, đối chứng tin ghim mới dựng ở nhóm phụ **`NHOM-TGLK-MOI`** · **fixture bổ sung ngoài bảng F: `F-SCRIPT`** (tin có 1 URL `https` + 1 chuỗi có dạng thẻ script do người dựng tự soạn, ghi chuỗi vào evidence ngoài repo — dùng cho [TGLK_069]) · **U1 / U2** = URL ở dòng 60 / dòng 115 của F02. Bản nội dung cụ thể của từng fixture nằm ở mục "Quy ước dữ liệu & điều kiện chung" của file case chính.

  **Cách dựng F15 (rủi ro, orchestrator cần biết):** chỉ có giá trị nếu có dữ liệu ghim từ **trước triển khai** — dùng nhóm/tin ghim cũ có sẵn trên môi trường (nhập URL vào tin trước khi nâng build) hoặc snapshot trước nâng cấp; nếu môi trường đã nâng build và không còn tin cũ, case BR-05 ghi rõ nguồn dữ liệu đã dùng (tin ghim có `createdAt`/ngày ghim trước ngày triển khai) và đánh dấu giả định. Không tạo tin cũ bằng cách sửa dữ liệu trực tiếp. Mốc ngày triển khai điền khi thực thi.
- **Dựng popup theo kịch bản CRLS (quy trình chung, mọi case P1/P2 dùng làm điều kiện đầu):** (1) tạo nhóm + A trưởng nhóm, tắt toggle xem tin cũ; (2) A gửi các tin F01…F15 rồi ghim từng tin (thu hồi/xóa F06, F07 sau khi ghim); (3) B tham gia nhóm sau đó (link/mời); (4) B vào nhóm, click từng tin ghim (thanh ghim / `+N ghim` / danh sách ghim) → popup **Tin nhắn** mở. Có thể đặt ≥ 1 tin ghim ở mốc sau tham gia để chứng minh phạm vi (chỉ là đối chứng, không phải case).
- **Clipboard (AC-07, AC-08, GA-03):** thành công = quyền clipboard mặc định/được cấp; thất bại = chặn quyền clipboard của trang trong cài đặt trình duyệt (GA-03), khôi phục quyền để thử lại. Dán thử ở ô nhập ngoài popup (không làm hỏng nội dung đang soạn — dùng ô soạn tin trống hoặc ô ghi chú không gửi). Ghi lại bằng chứng ảnh/video: link màu + gạch chân, tab mới + thanh địa chỉ, toast, nội dung dán.
- **Chống flaky (flaky-risk):** chờ toast xuất hiện bằng quan sát có thời hạn, không dùng mốc cố định; toast tự ẩn theo thời gian (Q-06) → chụp ảnh ngay khi hiện; mỗi case khôi phục quyền clipboard + đóng tab đích trước case kế; lặp lại case copy ≥ 2 lần trước khi kết luận lỗi.
- **Multi-tenant:** không áp dụng (flag không chạm). Dữ liệu dùng nhóm/ tài khoản test riêng, không dùng nhóm khách hàng thật.
- **Automation:** chưa cấu hình (`projectConfig.qa.automation` không có) → Phase 4/5 bỏ qua; kịch bản manual. Nếu sau này tự động hóa: Playwright cho luồng liên kết/tab mới/clipboard; `reportEvidence` = có (trace/screenshot mỗi case pass).
- **Ràng buộc payload (brief §5):** case bảo mật/an toàn liên kết mô tả bằng lời ("chuỗi có thẻ script", "địa chỉ scheme lạ"), không viết payload nguyên dạng.

## 4. Entry / Exit criteria

- **Entry (execution):**
  - Build/bản triển khai có CR này (liên kết hoá + toast) trên môi trường test; popup **Tin nhắn** (CRLS) hoạt động và mở được theo quy trình §3.
  - Dữ liệu seed F01…F15 dựng xong, B mở được popup ở ≥ 1 tin ghim mẫu (smoke điều kiện đầu).
  - Trình duyệt thực thi đã chốt + quyền clipboard điều khiển được; F15 có nguồn dữ liệu cũ hợp lệ (hoặc ghi rõ giả định).
  - Spec hiện hành là bản duy nhất trong `tailieu/`; câu hỏi Q gửi BA song song, không chờ để bắt đầu execution (Q chặn chỉ làm các case `Chờ` hoãn).
- **Exit (sign-off):** (không có `projectConfig.qa.exitCriteria` → dùng mặc định skill `qa-exit-criteria`)
  - AC coverage = 100%: AC-01…AC-08 mỗi AC ≥ 1 case; BR-01…BR-06 mỗi BR ≥ 1 case nhóm A (BR-05, BR-06 không AC riêng vẫn phải có case); TOAST-01, TOAST-02 mỗi cái ≥ 1 case kiểm chữ nguyên văn.
  - Case `Chờ Q-nn` (biên Q-01/Q-02 …) **KHÔNG tính phủ** và không chặn sign-off; chỉ tính khi BA trả lời. Các case ĐO & GHI (Q-03…Q-07) ghi hành vi thực tế, không pass/fail theo suy đoán.
  - Blocking severity pass = 100% (blocking: mở sai địa chỉ, không mở tab mới, popup đóng/mất vị trí cuộn sau click, toast sai chữ/không hiện, nội dung dán thiếu); open critical defects = 0.
  - Regression popup CRLS (đóng/cuộn/copy/không kích hoạt màn sau) không có hồi quy.
  - Evidence đầy đủ cho mọi case pass (ảnh/video + trình duyệt/phiên bản).

## 5. Rủi ro / lane

- **Lane:** `normal` (theo `RISK_LANES.md` § QA). Flags: `regression-scope`, `flaky-risk` (2 flag, 0 hard gate).
- **Hard gates chạm:** không (không auth/payment/data-integrity/cross-service-e2e/multi-tenant-isolation/security-test). Ghi chú: an toàn liên kết (scheme lạ, tab opener, nội dung có thẻ) dò bằng case nhóm B nhưng không tính hard gate vì không đổi quyền/phân quyền.
- **Rủi ro chính và hướng test:**
  - *Nhận diện URL thiếu/thừa* (Q-01 vênh G015 BR01, X-07; Q-02 ranh giới cuối URL) → đúng bốn dạng BR-01 là nhóm A (GA-02, GA-07); biên → `Chờ`, không tự suy.
  - *Hồi quy popup CRLS* khi liên kết hoá nội dung (click không đóng popup, không điều hướng đến tin ghim, không đổi nội dung đang soạn — X-04) → regression trong P2 + BR-03 trong P1.
  - *Vênh tài liệu CRLS ↔ CR này* (X-01, Q-08, X-02, X-03): CR này (Approved, mới hơn) hiệu lực; viết case theo CR này. `CRLS_158`, `CRLS_70…78`, `CRLS_139` **không sửa** — chỉ ghi vào "Ảnh hưởng chéo" báo Hồng.
  - *Clipboard bất đồng bộ + quyền trình duyệt* (flaky) → quy ước chống flaky §3; khác trình duyệt → dò chéo.
  - *Nhầm popup:* popup **Tin nhắn** (CRLS) ≠ popup danh sách "Tin nhắn đã ghim" (G014, X-08) → writer ghi rõ điều kiện đầu trong Precondition.
  - *Tin thu hồi/xóa còn nội dung* dựa GA-06 (G036:153); nếu thực tế ẩn nội dung → ghi lệch, không tự sửa kỳ vọng.
- **Câu hỏi mở (Q-01…Q-08):** 2 Q chặn nhóm (Q-01, Q-02); 0 chặn toàn cục → **không** đánh `Chờ` hàng loạt. Q-03…Q-07 = ĐO & GHI; Q-08 không ảnh hưởng viết case.

## 6. Chia part cho writer

> **Cập nhật 17/12 (đồng bộ metadata sau Phase 3/8):** Phase 3 xong, gộp vào **file chính `wiki/qa/test-cases/CR-TIN-GHIM-LIEN-KET.md`** (đánh số lại liên tục): **69 case = 46 nhóm A `[TGLK_001]`–`[TGLK_046]` + 23 nhóm B `[TGLK_047]`–`[TGLK_069]`** (sau review thêm [TGLK_046] nhóm A, nhóm B dời +1). Case `Chờ Q-nn` thực tế = **7**, đều nhóm B ([TGLK_047]–[TGLK_053]: Q-01 → [047]–[050], Q-02 → [051]–[053]); 18 case nhóm B có `❓ Cần chốt`; nhóm A 0 Chờ. Q-03…Q-06 = ĐO & GHI nhóm B ([TGLK_054]–[TGLK_060], [TGLK_062]–[TGLK_064]); Q-07 đang áp GA-05 ở nhóm A ([TGLK_033]–[TGLK_036], [TGLK_040]; BA trả lời khác thì chuyển nhóm B); **Q bổ sung Phase 3: Q-09** ([TGLK_011], [TGLK_012]), **Q-10** ([TGLK_001], [TGLK_061]), **Q-11** ([TGLK_068]; nhóm A [TGLK_029], [TGLK_038], [TGLK_039]), **Q-12** ([TGLK_030]–[TGLK_032], [TGLK_065]) — đều không chặn; Q-08 không ảnh hưởng case. Part cũ ở `wiki/qa/test-cases/_parts-CR-TIN-GHIM-LIEN-KET/` (P1 dải part `TGLK_001`–`TGLK_042` = 42 case; P2 dải part `TGLK_101`–`TGLK_126` = 26 case), bảng ID cũ → mới + mục "Đổi số sau review 17/12" ở `_parts-CR-TIN-GHIM-LIEN-KET/ID-MAP.md`. Bảng dưới là **kế hoạch ban đầu** (dải 001–050 / 101–150, ước ≈ 68), chỉ còn giá trị lịch sử.

Trần ~55 case/part. Tổng ước ≈ 65-70 → **2 part** (cùng mã `TGLK`, cùng tiền tố nguồn `ZTG:`). Mỗi part ghi file riêng; ID dành riêng theo dải (không trùng nhau, không đánh lại số khi gộp).

| Part | File ghi | Phạm vi BR/AC/vế | Nhóm B | Dải ID dành riêng | Số ước | Seed dùng chung | GA / Q liên quan |
|---|---|---|---|---|---|---|---|
| **P1 — Liên kết** | `wiki/qa/test-cases/CR-TIN-GHIM-LIEN-KET-P1.md` | **BR-01** (4 dạng URL, màu + gạch chân từng URL, nhiều URL, dấu câu/văn bản ngoài URL giữ nguyên, AC-04 không URL); **BR-02** (mở từng dạng trong tab mới, đường dẫn + tham số + `#`, tiếng Việt/mã hóa, bàn phím Tab + Enter); **BR-03** (popup còn mở + giữ vị trí cuộn, click nhiều liên kết liên tiếp, quay lại tab); **loại tin** AC-03, AC-05, AC-06 (+ video, tệp/chuyển tiếp/"Từ {Tên}" ĐO & GHI); **BR-05** (tin ghim cũ vs mới). AC: AC-01…AC-06 | Biên nhận diện (domain trần, scheme lạ, `HTTPS://`, email, IP) → `Chờ Q-01`; dấu câu biên + URL trong ngoặc → `Chờ Q-02`; URL rất dài (Q-03); tương tác ngoài click trái + tab opener (Q-05); a11y liên kết (gạch chân không chỉ màu, tiêu cự, Tab/Enter) | `TGLK_001`–`TGLK_050` (dành sẵn 50, dùng ≈ 40, chừa 10 cho bổ sung) | ≈ 40 (BR-01 14 · BR-02 10 · BR-03 5 · loại tin 8 · BR-05 3) | F01, F02, F03, F04, F05, F06, F07, F08, F09, F10, F11, F12 (phần mã hóa URL), F15 | **GA:** GA-01, GA-02, GA-06, GA-07, GA-08. **Q:** Q-01 (Chờ), Q-02 (Chờ), Q-03, Q-04, Q-05 (ĐO & GHI); ~6-8 case `Chờ` |
| **P2 — Toast sao chép + regression** | `wiki/qa/test-cases/CR-TIN-GHIM-LIEN-KET-P2.md` | **BR-04** (TOAST-01 thành công nguyên văn tiêu đề + nội dung, TOAST-02 thất bại nguyên văn, popup còn mở sau cả hai, dán ra đủ văn bản + URL + xuống dòng, thử lại sau thất bại thành công, theo loại tin có icon enabled, icon disabled không toast); **BR-06** (nội dung copy không đổi, trạng thái icon Sao chép không đổi, đóng X / Đóng / lớp phủ / Esc, giữ vị trí cuộn + nội dung đang soạn, không kích hoạt màn phía sau, popup không điều hướng); AC: AC-07, AC-08 | Toast: vị trí/thời lượng/nút đóng/nằm trên lớp phủ, dồn dập, đóng popup khi toast hiện (Q-06 ĐO & GHI); loại tin × toast (Q-07, GA-05); a11y toast + nhãn icon; exploratory clipboard (chặn/khôi phục quyền, mất mạng + copy); hiển thị chuỗi có thẻ script dạng văn bản (mô tả lời) | `TGLK_101`–`TGLK_150` (dành sẵn 50, dùng ≈ 28, chừa 22) | ≈ 28 (BR-04 14 · BR-06 7 · nhóm B 6 · dự phòng 1) | F12, F13, F14 (+ lấy lại F01/F02 làm tin nền cho regression cuộn/đóng) | **GA:** GA-01, GA-03, GA-04, GA-05. **Q:** Q-06, Q-07 (ĐO & GHI); Q-08 không chặn (CR này hiệu lực); không có `Chờ` Q chặn nhóm — nếu gặp biên phụ thuộc Q-01/02 ở P2 thì ghi `Chờ` và tham chiếu case P1 |
| **Tổng** | 2 file | 6 BR + AC-01…AC-08 + TOAST-01/02 | ≈ 6 nhóm B chính + phần B phân tán | 2 dải | **≈ 68** | | |

**Trace AC → part:** AC-01…AC-06 → P1 · AC-07, AC-08 → P2. BR → part: BR-01, BR-02, BR-03, BR-05 → P1 · BR-04, BR-06 → P2. BR-06 phần "nội dung không đổi" xuất hiện ở AC-07 (P2). Case giao nhau (vd BR-03 + BR-06 đóng popup sau click liên kết): ghi ở P2 làm regression, P1 chỉ kiểm "popup còn mở + giữ cuộn".

**Quy ước writer (nhắc, theo brief §4 và intake):**
- Mỗi case: 15 cột template `qa-test-case-writing`, Trace `BR-nn` (+ `AC-nn`) rồi `GA-nn` nếu dựa giả định; nguồn `ZTG:<dòng>`; Expected đánh số theo bước Steps; cột Error Code để trống.
- Nhóm A = đúng chữ CR (4 dạng BR-01, TOAST-01/02 nguyên văn, đủ đường dẫn/tham số/`#`, giữ vị trí cuộn, Data Migration). Nhóm B chỉ cho biên phụ thuộc Q hoặc chỉ đo được; không độn case.
- `Chờ Q-01` / `Chờ Q-02`: viết đủ bước + dữ liệu, Expected ghi `Chờ Q-nn`, Note "KHÔNG tính phủ". Q-03…Q-07 không chặn: Expected ghi `ĐO & GHI` + hành vi thực tế cần ghi, Trace nêu Q.
- Chuỗi UI nguyên văn: tiêu đề popup **Tin nhắn**, icon **Sao chép**, TOAST-01 (**Thành công** / **Đã sao chép vào bộ nhớ tạm**), TOAST-02 (**Thất bại** / **Không thể sao chép nội dung. Vui lòng thử lại.**).
- Không viết case cho điều kiện mở popup, điều hướng đến tin, quyền xem lịch sử (ngoài phạm vi). Không payload XSS/injection nguyên dạng.

## 7. Liên kết

- Test cases: `wiki/qa/test-cases/CR-TIN-GHIM-LIEN-KET.md` (Phase 3 gộp P1 + P2; `[TGLK_001]`–`[TGLK_069]`); part cũ `wiki/qa/test-cases/_parts-CR-TIN-GHIM-LIEN-KET/CR-TIN-GHIM-LIEN-KET-P1.md` · `…-P2.md` + `ID-MAP.md`
- Review: `wiki/qa/reviews/REVIEW-CR-TIN-GHIM-LIEN-KET.md` (91.33/100, pass)
- Test runs: `wiki/qa/test-runs/CR-TIN-GHIM-LIEN-KET_*.md`
- Intake: `wiki/qa/intake/INTAKE-CR-TIN-GHIM-LIEN-KET.md`
- Nguồn: `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Mở liên kết và thông báo sao chép trong popup tin ghim.md`
- Spec liên quan: CR lịch sử nhóm (popup Tin nhắn, `CRLS:55-58, :81, :86-97`) · G036 · G015 · G014 · G003
- FEAT: không có (không FEAT spine) — không tick §4.4

## Lịch sử
- 17/12/2026 đồng bộ metadata sau Phase 3/8 (status → Approved; mục 6/7 trỏ file case chính 69 case + part cũ/ID-MAP; Chờ thực tế 7 (nhóm B); Q-09…Q-12; fixture cụ thể hoá + F-SCRIPT). Không đổi phạm vi / chiến lược.
