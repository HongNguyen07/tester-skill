---
id: TP-NR-NGUOI-GUI-TEN-FILE
feature: NR-NGUOI-GUI-TEN-FILE   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-18
status: Draft (Phase 2 xong; Phase 3 xong — 167 case; review loop 0 PASS 91.33; TP đồng bộ 18/12 theo báo cáo gộp / review / sửa — chưa thực thi)          # Draft | Ready | Executing | Signed-off
lane: high-risk   # nâng từ normal (intake) theo quyết định Hồng 17/12 — brief §7 mục 4–5 (hard gate cross-service-e2e)
caseCode: NGTF
sourcePrefix: ZNG:
---

# TP-NR-NGUOI-GUI-TEN-FILE: Test Plan — Hiển thị người gửi và tên file trên danh sách hội thoại (Zalo Chat, Z02)

> Test plan cho feature Z02 (NR-CR, Approved, Priority Medium). Nguồn AC/BR = `wiki/qa/intake/INTAKE-NR-NGUOI-GUI-TEN-FILE.md` §2 (bảng ánh xạ mã ↔ dòng nguồn: NR-01, CR-01, BR-00…BR-28, AC-01…AC-26) + tài liệu gốc `tailieu/outline-2026-12-17/[NR-CR] [Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại.md` (Outline updatedAt 2026-10-26; trích `ZNG:<dòng>`). Tài liệu **không có ảnh / Figma** (không có `anh/Z02-*`).
> Brief chung: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (quy ước §4, danh sách cấm §5, quyết định Hồng §7 + "sau đợt 2", bài học §8).
> **Tái dùng phân tích cũ (chỉ đọc, không sửa):** `wiki/qa/features/NR-NGUOI-GUI-TEN-FILE/` (`01-requirement-analysis.md`, `02-alignment-summary.md`, `cau-hoi-gui-BA.md` — Q-01…Q-13 giữ nguyên mã để khớp bản đã gửi BA 27/10; **BA chưa trả lời câu nào**).
> **Lane high-risk — nâng theo quyết định Hồng 17/12 (brief §7 mục 4–5):** intake ghi `normal` (3 flag, 0 hard gate) và nêu điểm biên; Hồng chốt coi `cross-service-e2e` (luồng app Zalo → hub-chat-zalo → Gopany) là **hard gate** → lane `high-risk`. Hệ quả: e2e bắt buộc, có nhóm exploratory + a11y nhẹ + perf-smoke nhẹ + security nhẹ; Hồng đã confirm chạy tiếp Phase 2–3 shift-left, giữ nguyên phạm vi (brief §7 mục 1).
> **Duyệt GA:** Hồng đã duyệt toàn bộ GA-01…GA-07 của intake (brief §7 mục 2) → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định. **Plan này KHÔNG có GA mới** (§8.2). Case phụ thuộc Q chặn: viết đủ bước / dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ".
> **Đồng bộ sau Phase 3 (18/12/2026):** file case `wiki/qa/test-cases/NR-NGUOI-GUI-TEN-FILE.md` = **167 case (A 131 / B 36), Chờ 18** (Q-01 ×14, Q-02 ×2, Q-03 ×2), ID liên tục `[NGTF_001]`…`[NGTF_167]`; bảng ID part → ID file gộp + bảng dịch nhóm B (+2) ở `wiki/qa/test-cases/_parts-NR-NGUOI-GUI-TEN-FILE/ID-MAP.md`; review `wiki/qa/reviews/REVIEW-NR-NGUOI-GUI-TEN-FILE.md`. **Mọi ID case trong TP này là ID file gộp hiện hành** (dải 001–070 / 101–170 / 201–270 / 301–370 ở §7 chỉ là kế hoạch ban đầu của part, không còn dùng). Các mục sửa: §2, §3.1, §3.2, §3.4–§3.6, §4 (+ §4.1), §5.1–§5.5, §6, §7 (+ §7.1–§7.3), §8.1, Lịch sử.
> **Công cụ:** không có Bash trong phiên planner → độ dài tên, bảng rút gọn mobile (§3.5) được **đếm tay hai lần**; script kiểm lại ở `/tmp/claude-1001/s/010774706121/scratchpad/plan_ngtf/check_seed.py` (chạy `python3 -I`, **chưa chạy**) — writer / reviewer nên chạy trước khi dùng số liệu.

## 1. Scope

- **FEAT:** Không có FEAT spine — `NR-NGUOI-GUI-TEN-FILE (Z02)` — trên sidebar danh sách hội thoại, **dòng tin nhắn** (tin hiển thị gần nhất, dưới tên hội thoại) bổ sung **người gửi** (`{Tên}: ` theo nguồn gửi), thay `[Tệp]` bằng **icon đính kèm + tên file** (không tên giữ `[Tệp]`) và thể hiện **nhãn `[Đã thu hồi]` / `[Đã xóa]`**, giữ một dòng, rút gọn theo desktop / mobile (NR-01 `ZNG:41`, CR-01 `ZNG:42`).
- **In scope (QA black-box)** — test depth high-risk: Happy / Edge / Error phủ đủ **26 AC + 29 mã BR (BR-00…BR-28) + NR-01 + CR-01**; cross-service e2e; exploratory (charter); a11y nhẹ; perf-smoke nhẹ; security nhẹ; automation bỏ qua (chưa cấu hình), chỉ design:
  - Người gửi theo nguồn (BR-00…BR-07; AC-01…AC-10): nhân sự qua Gopany (cá nhân + nhóm, mọi người thấy cùng tên kể cả người gửi — không lấy người được phân công), tài khoản Zalo liên kết gửi từ app Zalo, khách cá nhân (không tiền tố), thành viên nhóm (gợi nhớ → tên Zalo, theo liên hệ đúng tài khoản), đặt / đổi / gỡ tên gợi nhớ, hai tài khoản liên kết, trả lời / chuyển tiếp.
  - Nội dung + file (BR-08…BR-10, BR-22, CR-01; AC-11…AC-13): loại tin ngoài file giữ nhãn hiện tại, file có tên (icon trước tên, **một icon chung**), file không tên `[Tệp]`.
  - Thu hồi / xóa (BR-11…BR-13, BR-28; AC-14…AC-21): ma trận nguồn gửi × nơi thu hồi × loại tin (text, ảnh, sticker, file có / không tên), tiền tố giữ theo người gửi ban đầu, tin tiếp theo thay thế (không giữ nhãn cũ).
  - Thông báo hệ thống (BR-14; AC-22); rút gọn desktop / mobile, mốc 20 ký tự, cả dòng một dòng (BR-15…BR-17, BR-20, BR-21, BR-23; AC-23…AC-25); thứ tự `Người gửi → nhãn → nội dung`, dấu `: ` (BR-19); không làm mờ item, không chồng giờ / badge (BR-24); vị trí dòng (BR-18).
  - Hồi quy đã đọc / chưa đọc, quyền xem, lọc, badge, thứ tự (AC-26); Data Migration tin lịch sử (BR-25…BR-27 — **không có AC**, nhóm A theo quy ước brief §4).
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `ZNG:33-35`, không viết case xác nhận chức năng — chỉ case phủ định "không phát sinh"):** ảnh thu nhỏ tại dòng tin nhắn; icon riêng theo loại file; mở / tải file từ dòng tin nhắn.
- **Giữ nguyên (`ZNG:29`) — chỉ regression, không rà sâu:** phân quyền, phân công hội thoại, thu hồi / xóa (nghiệp vụ), lưu giữ tin nhắn, đồng bộ dữ liệu, các thành phần khác của danh sách và chi tiết hội thoại.
- **Không viết case (đã có case của feature khác — tránh nhân đôi):** click dòng tin file trên danh sách không mở Trình xem / không tải file → đã có `[XTFL_048]` (`wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md:90`, Trace `ZXT:296 AC-42[4]`; `ZXT:40`, `ZXT:196` nói dòng tin nhắn giữ hành vi hiện tại). NGTF chỉ nêu trong §8.3 ảnh hưởng chéo.
- **Out of scope (thuộc feature khác cùng run):** responsive / thu hẹp danh sách ở mốc 880 px (Z01 `ZRP:83`, `:98`), không gian hiển thị (Z04), bộ lọc "Cá nhân" (Z05 — chỉ chạm 1 case hồi quy AC-26), xem trước file (Z11), giới hạn dung lượng gửi tệp (Z13).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-26 mỗi AC ≥ 1 case; BR không có AC riêng (BR-00, BR-01, BR-19, BR-22, BR-24, BR-25…BR-28) → **nhóm A**, Trace ghi BR (brief §4); Expected khẳng định đúng chữ tài liệu |
| System / E2E | ✅ (**hard gate** `cross-service-e2e`) | App Zalo thật (3 tài khoản chủ + 7 khách / thành viên) ↔ hub-chat-zalo ↔ Gopany web + app mobile: gửi, thu hồi, đổi tên Zalo / gợi nhớ, đồng bộ đa client (chuỗi XS-1…XS-8, §5.2). **Thực tế sau Phase 3: 104 / 167 case có thao tác trên app Zalo thật** (đếm bằng script trên Steps / Precondition, 18/12; ước ≈ 35 của bản plan đầu **sai** vì chưa tính tin khách / thành viên gửi đến — cũng phải gửi từ app Zalo); 63 case không cần app Zalo (47 W-set chỉ thao tác Gopany + 16 case đọc R-set / bộ H). Chia lô theo tài khoản + thiết bị: §3.6. Chờ đồng bộ tối đa `T_wait` = 30 giây — **ĐO & GHI**, không phải SLA (GA-06) |
| Regression | ✅ | `regression-scope`: danh sách hội thoại là luồng chính đã ship — loại tin giữ nhãn hiện tại (AC-11), thông báo hệ thống (AC-22), đã đọc / chưa đọc + quyền xem + lọc + badge + thứ tự (AC-26), tab Chưa đọc / lọc tài khoản / bộ lọc "Cá nhân" mới (Z05). Ước ≈ 14 case (A) |
| Exploratory | ✅ | High-risk + `flaky-risk`: 5 charter EX-1…EX-5 (§5.4), viết thành case nhóm B dạng charter: `[NGTF_156]`–`[NGTF_160]` |
| Accessibility (a11y) | ✅ (nhẹ) | **Trần ≈ 5 case** (thực tế 5: `[NGTF_161]`–`[NGTF_165]`), nhóm B, không tính phủ AC, không có spec a11y: đọc đủ nội dung khi bị cắt `…`; tương phản nhãn `[Đã thu hồi]` / `[Đã xóa]`; icon đính kèm với trình đọc màn hình; thứ tự đọc `Người gửi → nhãn → nội dung`; zoom 200 % giữ một dòng. Công cụ: NVDA (Windows), TalkBack (Android), axe DevTools |
| Perf-smoke | ✅ (nhẹ) | **Trần ≈ 2 case** (≤ 3; thực tế 2: `[NGTF_166]`, `[NGTF_167]`), nhóm B: 20 tin dồn dập vào một nhóm; đổi kích thước cửa sổ liên tục. **Không đặt ngưỡng giây** (tài liệu không có; Q-12) — ghi thời gian đo vào Actual |
| Security-test | ✅ (nhẹ — **không phải hard gate**) | Intake: không đổi phân quyền / phân công (`ZNG:29`). Chỉ 3 hướng: (1) quyền xem không đổi — nhân sự chỉ được xem hội thoại gán cho mình không thấy tin / tên của hội thoại khác (AC-26, nhóm A); (2) tên người / tên file chứa ký tự đặc biệt, chuỗi có thẻ in đậm (không phải thẻ script) hiển thị **nguyên văn**, không thành định dạng (nhóm B, mô tả bằng lời, không payload — brief §5); (3) tên Zalo / gợi nhớ không lấy chéo tài khoản (AC-08, nhóm A). Case: `[NGTF_115]` (quyền xem), `[NGTF_154]`, `[NGTF_155]` (nguyên văn), `[NGTF_025]` (không lấy chéo TK) |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường, thiết bị, công cụ

- **Env:** môi trường `*.gopany.test` có CRM Zalo Chat + **tài khoản Zalo thật đã liên kết** (không có `.project-config.yml` → tên env cụ thể chốt lúc thực thi). Chạy chính: staging / test `*.gopany.test`; local không áp dụng (cần Zalo thật + đồng bộ realtime). **Workspace riêng cho NGTF** (hoặc hội thoại riêng), không dùng chung hội thoại của DTNH / XTFL / DXTG / BLHT (các TP đó dùng tên "Mingi Store", "Lan Anh"… — tránh đè dòng "tin cuối").
- **Desktop:** Chrome stable mới nhất, Windows. **W-WIDE = 1920×1080** (zoom 100 %, sidebar kéo rộng tối đa nếu UI cho phép — dùng cho [1] "đủ chỗ" của AC-23 / AC-24); **W-NARROW = 1366×768** (zoom 100 %, sidebar mặc định — dùng cho "không đủ chỗ", AC-23[2], AC-25). Ghi kích thước thật vào Note. Web < 880 px thuộc Z01 (chỉ 1–2 case `Chờ Q-02`).
- **Mobile (GA-01 — "Mobile" = app Gopany Android / iOS):** **MB-AND** = 1 điện thoại Android chạy app Gopany (thiết bị chính), **MB-IOS** = 1 iPhone (smoke lặp 2–3 case trọng yếu: biên 20 / 21 ký tự, tên file dài, thu hồi). **Rủi ro Entry:** G003 ghi Mobile app ngoài phạm vi (`G003:650` OOS08) — nếu app Gopany **chưa có** màn danh sách hội thoại Zalo Chat ở env test → mọi case "Mobile (app)" **Blocked (môi trường)**, không đổi Expected, báo trong sign-off (AC-24 chưa thực thi). **Phạm vi:** 35 case có GA-01 ở Trace (Thống kê file case) chạy trên app Gopany; ngoài ra **baseline BL-0 phiên bản mobile** (MB-AND, danh sách lọc ZC, chụp ở Đợt 0 — §3.4) là điều kiện của `[NGTF_084]` bước 4 (thiếu → Blocked môi trường). Việc xác nhận env mobile thuộc mục "CẦN Hồng quyết (chưa chốt)" §5.5.
- **S-SEND (thiết bị Zalo thật):** cần đăng nhập app Zalo của: chủ **ZA**, **ZB**, **ZC** (3 tài khoản liên kết) và 7 tài khoản khách / thành viên **K1…K7** (§3.2). Có thể dùng chung 1–2 điện thoại và đổi tài khoản; gợi ý 3 thiết bị **D1 / D2 / D3** và thứ tự lô theo tài khoản đang đăng nhập: §3.6. Case **gửi đồng thời** cần **≥ 2 thiết bị Zalo** (hoặc app Zalo + Zalo web): `[NGTF_024]` (ZA và ZB gửi trong 5 giây), `[NGTF_156]` (EX-1), `[NGTF_166]` (perf 20 tin); case **quan sát** đa client (XS-7 `[NGTF_128]`, `[NGTF_129]`, EX-2 `[NGTF_157]`) cần ≥ 2 cửa sổ / thiết bị xem cạnh nhau. 104 / 167 case dùng app Zalo thật (§2) → S-SEND là tài nguyên khan hiếm, lên lịch trước.
- **Phiên Gopany:** S-ADM (Admin), S-A (NS-A), S-B (NS-B), S-V (NS-V), S-P (NS-P) — mỗi người một cửa sổ ẩn danh / trình duyệt riêng; S-MA / S-MI = app mobile đăng nhập NS-A. **Phiên bổ sung (có trong file case, Quy ước 5):** **S-20** = phiên Chrome riêng đăng nhập NS-20 (`[NGTF_091]`); **S-21** = phiên riêng NS-21 (`[NGTF_092]`, `[NGTF_101]`, `[NGTF_104]`, `[NGTF_106]`); **S-R** = phiên NS-R, **S-X** = phiên NS-X (Q-06: đổi tên / vô hiệu hóa sau khi gửi — `[NGTF_132]`, `[NGTF_133]`; NS-R, NS-X **tự khôi phục** cuối case). Mỗi phiên là cửa sổ Chrome riêng, không dùng chung với S-A / S-B.
- **Công cụ:** quay màn hình **có đồng hồ**, 2 cửa sổ / 2 thiết bị cạnh nhau cho realtime (brief §8 — không chuyển tab tuần tự); DevTools (Network xem dữ liệu danh sách khi `null` / rỗng); NVDA, TalkBack, axe DevTools (a11y); tệp nội dung ≥ 2.500 ký tự có sẵn trên máy (tin dài tách phần — G003:84 ngưỡng 1.000 ký tự, có thể đổi theo CR-004 → dùng ≥ 2.500 để chắc chắn tách).
- **Hạ tầng Dev cần cung cấp (Q-DEV, Entry — thiếu mục nào → case liên quan `Blocked (môi trường)`, KHÔNG `Chờ`, không đổi Expected):**
  1. Mốc **T-deploy** (thời điểm bản NGTF được triển khai lên env) — để biết tin nào là "lịch sử" (§3.4).
  2. Tạo tin **file không có tên**: **FN-1** (thiếu trường tên file) và **FN-2** (trường tên là chuỗi rỗng) — cả bản trước deploy (HIS-6) lẫn bản mới (case ở P2).
  3. Tin **"Đã xóa"** cho nguồn khách / thành viên nhóm / từ app Zalo (G003:183 chỉ cho "Xóa chỉ phía tôi" với tin **mình gửi từ web Gopany** → Q-14). **Riêng tin gửi từ app Zalo (G003:458):** tin gửi từ điện thoại **không có "Xóa" trên Gopany** → Dev phải cung cấp **cách đưa tin gửi từ app Zalo sang trạng thái "Đã xóa"** (case `[NGTF_065]`, Chờ Q-01; nhóm AC-20 `[NGTF_062]`–`[NGTF_066]`, `[NGTF_068]`, `[NGTF_072]`; HIS-8 `[NGTF_125]`). Khách / thành viên: dùng "Xóa" của tin nhận (G003:456). Không dựng được → Round `NA` ("dữ liệu chưa đạt"), Expected giữ nguyên.
  4. Tin gửi qua Gopany **không có người thực hiện được ghi nhận** (Q-06) — ĐO & GHI.
  5. Tin trạng thái **"Đang gửi" / "Gửi thất bại"** ổn định (Q-09 — G003:333-335).
  6. Tin từ app Zalo có **thể thu hồi** (cửa sổ thu hồi của Gopany "chỉ khi còn trong 24 giờ" — theo case `CUMA_34`; mọi case thu hồi **tự gửi tin rồi thu hồi trong cùng case**, không dùng tin cũ).
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua; bước E2E / a11y thiết kế để sau chuyển Playwright (web) — **mobile app và app Zalo không có script**. Không dùng REST-assured / Karate. Evidence: ảnh chụp dòng tin nhắn ở bước kiểm Expected; **quay màn hình có đồng hồ** cho realtime / đồng bộ; ảnh chụp song song app Zalo ↔ Gopany cho case cross-service.
- **Tenant / workspace:** không bật `multi-tenant-isolation` (intake). AC-08 là tách dữ liệu **giữa các tài khoản Zalo trong cùng workspace** (có case rò rỉ chéo TK). Không dùng dữ liệu production thật; tên người trong seed là **dữ liệu tổng hợp**, không phải người thật.

### 3.2 Seed chính thức (tên cụ thể — writer dùng nguyên văn trong Data / Expected, không placeholder)

**Quy tắc dữ liệu chung:** (a) mỗi tin test có **nội dung bắt đầu bằng mã case**, vd `NGTF_012 chào` — để nhận ra đúng tin trong dòng và tránh nhầm với tin case khác; (b) tên nhập dạng chuẩn Unicode **NFC**; (c) **họ tên hồ sơ nhân sự Gopany = tên hiển thị trong chi tiết hội thoại** (Q-15: nguồn tên nhân sự chưa rõ; seed đặt trùng để Expected không phụ thuộc); (d) mỗi case **tự gửi tin của mình** ở bước đầu rồi mới đọc dòng (dòng chỉ hiện tin gần nhất), không dùng tin còn sót của case trước, trừ bộ H / R chỉ đọc (§3.4, §3.5).

**Nhân sự Gopany (đăng nhập Zalo Chat web / app):**

| Mã | Tên (độ dài) | Vai trò / quyền | Dùng cho |
| --- | --- | --- | --- |
| U-ADM | "Quản trị Ngtf" | Admin / chủ workspace — thấy mọi hội thoại ZA, ZB, ZC; thao tác đổi hồ sơ nhân sự, vô hiệu hóa, gán hội thoại, đặt gợi nhớ | Dựng / khôi phục dữ liệu; AC-26 (so với Staff) |
| NS-A | "Trần Minh Quân" (14) | Nhân viên — quyền xem + gửi mọi hội thoại ZA, ZB, ZC; được phân công A-1, A-N1 (cùng NS-B, NS-V) | "Nhân sự A" của AC-01/02/09/10/14/16/17; mobile < 20 |
| NS-B | "Lê Hồng Nhung" (13) | Như NS-A | "Nhân sự B"; xem cùng tên; hai phiên |
| NS-P | "Đỗ Thanh Phong" (14) | Nhân viên — **được phân công A-2** (hội thoại 1:1 với K2); không gửi tin trong các case người gửi | BR-02 / AC-03: **không** lấy người được phân công làm người gửi |
| NS-L | "Vũ Khánh Ly" (11) | Nhân sự **đã liên kết** ZA, ZB, ZC (người quét QR); không gửi | AC-03: **không** dùng tên nhân sự liên kết / thực hiện đồng bộ |
| NS-V | "Hoàng Quốc Việt" (15) | **Staff** — chỉ thấy hội thoại **được gán cho mình** (A-1, A-N1), không có quyền "hội thoại chưa gắn nhân sự" | AC-26 quyền xem; BR-02 Admin vs Staff |
| NS-20 | "Nguyễn Thị Hà Phương" (**20**) | Như NS-A | Biên mobile = 20 (AC-24[2], nhân sự) |
| NS-21 | "Nguyễn Thị Kim Phương" (**21**) | Như NS-A | Biên mobile = 21 (AC-24[3], nhân sự); desktop tên đầy đủ (AC-23) |
| NS-R | "Bế Thị Hương" (12) → đổi tạm "Bế Thị Hương Giang" (18) | Như NS-A | Q-06 đổi tên sau khi gửi; **tự khôi phục** |
| NS-X | "Kiều Anh Tuấn" (13) | Như NS-A | Q-06 vô hiệu hóa sau khi gửi; **tự khôi phục** (kích hoạt lại) |

**Tài khoản Zalo liên kết (tên Zalo = tên hồ sơ trên app Zalo = tên hiển thị ở màn Liên kết tài khoản — để các nguồn tên có thể có của Q-01 đều cho cùng giá trị):**

| Mã | Tên Zalo (độ dài) | Dùng cho |
| --- | --- | --- |
| **ZA** | "Hoa Mai Boutique" (16) | Tài khoản chính của W-set; < 20 |
| **ZB** | "Phương Nam Bookstore" (**20**) | Biên mobile = 20 (tên Zalo TK gửi từ app); R-set; AC-08 |
| **ZC** | "Lụa Hà Đông Chính Gốc" (**21**) | Biên mobile = 21; bộ H (tin lịch sử) |

**Khách / thành viên (tài khoản Zalo thật, tên là tên Zalo; "gợi nhớ" = tên gợi nhớ đặt trong Gopany theo G032):**

| Mã | Tên Zalo (độ dài) | Gợi nhớ nền (baseline) | Vai trò |
| --- | --- | --- | --- |
| K1 | "Đinh Công Sơn" (13) | (không) | Khách 1:1 với ZA / ZB / ZC; thành viên A-N1, A-N4 |
| K2 | "Tạ Phương Linh" (14) | **"Chị Linh Kế Toán"** (16) — đặt **sau** khi bộ H gửi xong, trước Round | Khách 1:1; thành viên có gợi nhớ (AC-06[1], AC-07) |
| K3 | "Mạc Văn Toàn" (12) | (không) — case AC-07 đặt tạm **GN-K3 "Anh Toàn Kho Vận"** (16) rồi gỡ (§3.2 bảng gợi nhớ) | Thành viên **chưa có** gợi nhớ (AC-06[2]). **Entry:** K3 có trong **Danh bạ ZA** (để đặt gợi nhớ qua Danh bạ → Option → Đổi tên — `[NGTF_016]`–`[NGTF_020]`); điện thoại K3 có sẵn tệp F-29 (`[NGTF_131]`) |
| K4 | "Hồ Bảo Trâm" (11) | (không) — case Q-03 đặt tạm theo từng TK (xem bảng "Dữ liệu tự đặt" dưới) | Cùng một người có liên hệ trên ZA và ZB (AC-08). **Entry:** K4 là **bạn Zalo của ZA** (để thêm vào A-N4 ở `[NGTF_081]`) |
| K5 | "Nguyễn Hoàng Thiên Phúc Lâm" (**27**) | (không) | Tên Zalo thành viên > 20 |
| K6 | "Quỳnh Trang Shopee 🌸 Đẹp" (**24**; emoji là ký tự thứ **20**) | (không) | Tên có emoji ở biên 20 (GA-03: emoji = 1 ký tự) |
| K7 | "Lương Văn Kiên" (14) | (không) | **Người lạ** (chưa kết bạn) nhắn ZA — hội thoại cá nhân không tiền tố |

**Tên gợi nhớ dùng để chạy biên (đặt **trong case** cho K2 — khôi phục "Chị Linh Kế Toán" — hoặc cho K3 ở các case AC-07 — khôi phục "không có"; tối đa 40 ký tự và **thu gọn khoảng trắng liên tiếp khi lưu** theo G032:141 BR07 — tên lưu không còn hai khoảng trắng liền nhau):**

| Mã | Giá trị | Độ dài | Dùng cho |
| --- | --- | ---: | --- |
| GN-19 | "Chị Linh Kế Toán 03" | 19 | K2: `[NGTF_095]`; K3: `[NGTF_019]` |
| GN-20 | "Chị Linh Kế Toán 004" | 20 | K2: `[NGTF_021]`, `[NGTF_096]`, `[NGTF_149]` (dạng NFD); K3: `[NGTF_017]`, `[NGTF_158]` |
| GN-21 | "Chị Linh Kế Toán 0005" | 21 | K2: `[NGTF_097]`; K3: `[NGTF_020]` |
| GN-21-KT | "Chị␣␣Linh Kế Toán 0005" — **22 ký tự khi nhập** (hai khoảng trắng liền nhau sau "Chị"; `␣` = 1 khoảng trắng) | 22 → **lưu thành GN-21** (21) | K2: `[NGTF_150]` (kiểm mốc 20 tính trên tên **đã lưu**, không phải chuỗi đã nhập) |
| GN-40 | "Chị Linh Kế Toán trưởng phòng Tài chính." | 40 | K2: `[NGTF_089]`, `[NGTF_099]` |
| **GN-K3** | **"Anh Toàn Kho Vận"** | **16** | **K3: `[NGTF_016]`, `[NGTF_017]` (bước đặt đầu), `[NGTF_018]`** |

**Giá trị gợi nhớ K3 (đổi 18/12):** bản TP đầu dùng "Chị Linh Kế Toán" cho K3 — **trùng đúng gợi nhớ nền của K2 trong cùng nhóm A-N1** (hai thành viên cùng tên → dòng không phân biệt được người gửi). Đổi thành **GN-K3 = "Anh Toàn Kho Vận" (16 ký tự; < 20 nên desktop = mobile)**: khác K2 "Chị Linh Kế Toán", khác tên Zalo K3 "Mạc Văn Toàn", không chứa "Khách Hàng" (không ảnh hưởng case tìm kiếm §3.3). Dòng kỳ vọng khi K3 gửi vào A-N1 sau khi đặt: `Anh Toàn Kho Vận: {nd}`. GN-19/20/21 đặt cho K3 (AC-07) là chuỗi **khác** gợi nhớ nền K2 nên giữ nguyên. **Case dùng gợi nhớ K3 cần writer cập nhật nếu muốn khớp:** `[NGTF_016]` (Data b; Expected bước 4), `[NGTF_017]` (Data b1; bước 3 "đang hiện …"; Expected bước 2), `[NGTF_018]` (Data b; Expected bước 2; bước 4 giữ `Mạc Văn Toàn:`), Quy ước 3 của file case (câu "trùng … chờ planner đổi giá trị"); các case K3 khác (`[NGTF_017]` b2, `[NGTF_019]`, `[NGTF_020]`, `[NGTF_158]` bước 3 — GN-19/20/21) **không cần đổi**; `[NGTF_155]` đặt gợi nhớ ký tự đặc biệt riêng cho K3 — không liên quan. TP **không sửa** file case.

**Dữ liệu tự đặt (writer đặt ở Phase 3, chép vào TP):**

| Mã | Giá trị | Độ dài | Dùng cho |
| --- | --- | ---: | --- |
| GN-K4-ZA | "Chị Trâm Sỉ Lẻ" — gợi nhớ K4 trên **ZA** | 14 | `[NGTF_022]`, `[NGTF_023]` (AC-08[1], Chờ Q-03); gỡ cuối case |
| GN-K4-ZB | "Chị Trâm Đại Lý" — gợi nhớ K4 trên **ZB** | 15 | `[NGTF_022]`, `[NGTF_023]` (Chờ Q-03); gỡ cuối case |
| Nhóm tạm Q-16 | **"Nhóm Thử Rời Nhóm NGTF"** — thành viên ZA, K1, K3; do chủ ZA tạo trên app Zalo; **giải tán cuối case**; không chứa "Khách Hàng" | — | `[NGTF_137]` (K3 rời nhóm trong im lặng, Q-16) |

**Hội thoại (mỗi hội thoại có tên riêng — case dùng đúng mã):**

| Mã | Tài khoản | Hội thoại | Loại | Gán | Dùng |
| --- | --- | --- | --- | --- | --- |
| A-1 | ZA | "Đinh Công Sơn" (K1) | 1:1 bạn bè | NS-A, NS-B, NS-V | W — người gửi cá nhân, thu hồi, file |
| A-2 | ZA | "Tạ Phương Linh" (K2) | 1:1 bạn bè | **NS-P** | W — BR-02 (người phân công ≠ người gửi) |
| A-7 | ZA | "Lương Văn Kiên" (K7) | 1:1 **người lạ** | (chưa gán) | W — khách không tiền tố (AC-05) |
| A-N1 | ZA | **"Nhóm Khách Hàng Hoa Mai"** | Nhóm (ZA, K1, K2, K3, K4, K5, K6) | NS-A, NS-B, NS-V | W — người gửi nhóm, thành viên, thu hồi |
| A-N3 | ZA | "Nhóm Chung Hai Cửa Hàng" | Nhóm (**ZA và ZB cùng là thành viên**, K3) | NS-A, NS-B | W — Q-04 / GA-02 |
| A-N4 | ZA | "Nhóm Thử Đổi Tên NGTF" | Nhóm tạm (ZA, K1, K2, K3; K4 được thêm ở `[NGTF_081]`) | NS-A, NS-B | W — AC-22 (đổi tên nhóm, thêm / rời thành viên): `[NGTF_080]`–`[NGTF_082]`, `[NGTF_148]`. **Dựng bằng popup "Tạo nhóm chat" (G008)** trên S-ADM (U-ADM): nhập tên nhóm, chọn tài khoản **ZA**, chọn thành viên K1, K2, K3 → **ZA là trưởng nhóm**; **giải tán cuối case** ("Giải tán nhóm" ở panel thông tin nhóm, xác nhận; còn dòng thì xoá hội thoại theo luồng hiện hành — §3.6) |
| A-N5 *(mã TP, case gọi theo tên)* | ZA | **"Nhóm Thử Rời Nhóm NGTF"** | Nhóm tạm (ZA, K1, K3) | (chưa gán) | W — Q-16 `[NGTF_137]`; chủ ZA tạo trên app Zalo, giải tán cuối case |
| B-N7 | ZB | "Nhóm Thử Phân Biệt TK" | Nhóm (ZB, K3, K4) | NS-A, NS-B | W — AC-08 (K4 gửi vào A-N1 và B-N7) |
| B-N3 | ZB | "Nhóm Chung Hai Cửa Hàng" | (cùng nhóm A-N3 từ phía ZB) | NS-A, NS-B | W — Q-04 |
| C-N6 | ZC | "Nhóm Thử Rút Gọn ZC" | Nhóm (ZC, K1, K2) | NS-A, NS-B | W — AC-24 (tên Zalo 21 ký tự gửi từ app) |
| **R-set** (ZB) | ZB | RS-1…RS-4 + B-N7, B-N3 | — | NS-A, NS-B | **Chỉ đọc**, §3.5 |
| **H-set** (ZC) | ZC | HIS-1…HIS-8 | — | NS-A, NS-B | **Chỉ đọc, dựng TRƯỚC deploy**, §3.4 |

**Tên file và nội dung mẫu (độ dài tính cả đuôi; tệp tạo ngoài repo, không commit):**

| Mã | Tên file | Độ dài | Dùng cho |
| --- | --- | ---: | --- |
| F-20 | `bao-gia-thang-12.pdf` | 20 | File có tên ngắn — AC-12; **đúng 20** (kiểm mốc 20 chỉ áp cho tên người) |
| F-29 | `bao-cao-doanh-so-thang-12.pdf` | 29 | File > 20 vẫn hiển thị đủ nếu đủ chỗ (AC-12, AC-25 "không cắt ở 20") |
| F-VN | `Báo giá quý 4 – bản cuối.xlsx` | 29 | Tên tiếng Việt có dấu, khoảng trắng, dấu gạch ngang dài |
| F-80 | `Hop-dong-nguyen-tac-hop-tac-kinh-doanh-nam-2026-ban-cuoi-cung-da-ky-xac-nhan.pdf` | 80 | Tên rất dài — rút gọn theo cả dòng (AC-25) |
| F-EMO | `Ảnh sản phẩm 🌸 mới.png` | 22 | Tên có emoji — **tin ảnh dạng file chỉ gửi được từ app Zalo** (popup Gửi tập tin của Gopany chỉ nhận PDF / DOC / DOCX / XLS / XLSX / PPT / PPTX / TXT / ZIP / RAR — `ZDL:41`, theo TP Z11). **Lưu ý (review §7 mục 2):** app Zalo **tự chuyển tệp `.png` thành tin ảnh** → ở `[NGTF_041]` bước 5 dòng sẽ là `[Hình ảnh]` chứ không phải tên file → ghi "dữ liệu chưa đạt" (Round `NA` bước đó, Expected giữ). **Phương án thay (khuyến nghị):** đổi đuôi tệp emoji sang đuôi tài liệu — **F-EMO-D** `Ảnh sản phẩm 🌸 mới.docx` (23 ký tự, emoji = 1) — để vẫn kiểm được "tên có emoji + một icon chung"; riêng loại **png** của BR-22 (bước 5 `[NGTF_041]`) coi là không dựng được qua app Zalo, ghi Actual. Case dùng F-EMO: `[NGTF_041]`, charter EX-4 `[NGTF_159]` |
| F-SPEC | `Phiếu_thu (1) & phụ lục #2 [bản 3].docx` | 39 | Ký tự đặc biệt, dấu ngoặc vuông (không nhầm với nhãn `[…]`) |
| F-HTML | Tệp đặt tên gồm chuỗi giống **thẻ in đậm** bao quanh chữ "in-dam" rồi đuôi `.txt` — **mô tả bằng lời, không viết nguyên dạng** (nếu hệ điều hành / Zalo không cho đặt tên có ký tự `<` `>` → thay bằng tên có `&`, `%`, dấu nháy đơn, ghi vào Actual) | — | Hiển thị nguyên văn, không thành định dạng (security nhẹ, nhóm B) |
| FN-1 / FN-2 | Tin file **không có tên** (thiếu trường / chuỗi rỗng) — Dev tạo (Q-DEV 2) | — | AC-13, BR-10 (`[Tệp]`, không hiện `null` / `undefined`) |
| NDUNG-DAI | Đoạn text ≥ 120 ký tự, bắt đầu bằng mã case, vd `NGTF_nnn Nội dung rất dài để kiểm tra việc rút gọn cả dòng trên danh sách hội thoại, lặp lại thêm cho chắc chắn tràn một dòng ở mọi chiều rộng` | ≥ 120 | AC-23[2], AC-25 |

Ảnh / sticker: ảnh `ANH-NG1` (JPG ≈ 300 KB, gửi qua **mục ảnh**, không phải thẻ file) và 1 sticker có sẵn trong app Zalo (K1 / K3 / chủ ZA gửi); nhân sự gửi sticker từ Gopany bằng **icon sticker ở khung soạn tin** (G003:492 "Icon sticker" → "Gửi sticker" — Gopany **có** hỗ trợ; `[NGTF_036]` bước 4–5) — env không có sticker để chọn thì ghi "dữ liệu chưa đạt" (bước đó `NA`), Expected giữ nguyên. **Entry:** có ít nhất 1 sticker chọn được ở khung soạn tin Gopany; điện thoại K3 có tệp F-29 (`[NGTF_131]`).

### 3.3 Bảng đáp án chuẩn — dòng tin nhắn (tính được từ seed)

`{nd}` = nội dung tin; `{icon}` = icon đính kèm chung (hình dạng **không kiểm**, GA-04); mọi dòng là **một dòng**, không xuống dòng.

| # | Nguồn gửi | Hội thoại | Người gửi cụ thể | Dòng kỳ vọng (desktop, đủ chỗ) | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| D1 | Nhân sự qua Gopany | A-1 (cá nhân) | NS-A | `Trần Minh Quân: {nd}` | Mọi nhân sự có quyền xem (NS-A, NS-B, NS-V, U-ADM) thấy **cùng** tiền tố (AC-01) |
| D2 | Nhân sự qua Gopany | A-1 | NS-B | `Lê Hồng Nhung: {nd}` | Không lấy người được phân công (BR-02) |
| D3 | Nhân sự qua Gopany | A-N1 (nhóm) | NS-A / NS-B | `Trần Minh Quân: {nd}` / `Lê Hồng Nhung: {nd}` | AC-02 |
| D4 | Chính tài khoản gửi từ app Zalo | A-1 hoặc A-N1 | ZA | `Hoa Mai Boutique: {nd}` | **Chờ Q-01** (nguồn tên); AC-03 / AC-04 |
| D5 | Khách gửi trong cá nhân | A-1 | K1 | `{nd}` (không tiền tố) | AC-05; BR-04 |
| D6 | Khách (người lạ) gửi | A-7 | K7 | `{nd}` | AC-05 |
| D7 | Thành viên nhóm **có** gợi nhớ | A-N1 | K2 (baseline gợi nhớ) | `Chị Linh Kế Toán: {nd}` | AC-06[1] |
| D8 | Thành viên nhóm **chưa** có gợi nhớ | A-N1 | K3 | `Mạc Văn Toàn: {nd}` | AC-06[2]; đặt gợi nhớ → đổi (AC-07) |
| D9 | Thu hồi — tin Gopany | A-1 | NS-A | `Trần Minh Quân: [Đã thu hồi] {nd}` | AC-14 |
| D10 | Thu hồi — tin app Zalo | A-1 | ZA | `Hoa Mai Boutique: [Đã thu hồi] {nd}` | AC-15 / AC-16; **Chờ Q-01** |
| D11 | Thu hồi — tin khách (cá nhân) | A-1 | K1 | `[Đã thu hồi] {nd}` (nhãn đứng đầu dòng) | AC-18; BR-11 |
| D12 | Thu hồi — tin thành viên nhóm | A-N1 | K3 | `Mạc Văn Toàn: [Đã thu hồi] {nd}` | AC-19 |
| D13 | Đã xóa | (theo nguồn) | — | thay `[Đã thu hồi]` bằng `[Đã xóa]` | AC-20; cách dựng Q-14 |
| D14 | File có tên (khách, cá nhân) | A-1 | K1 | `{icon} bao-gia-thang-12.pdf` | AC-12; không còn `[Tệp]` |
| D15 | File có tên (Gopany, nhóm) | A-N1 | NS-A | `Trần Minh Quân: {icon} bao-cao-doanh-so-thang-12.pdf` | AC-12; popup Gopany nhận PDF |
| D16 | File không tên | A-1 / A-N1 | K1 / K3 | `[Tệp]` / `Mạc Văn Toàn: [Tệp]` | AC-13; không icon (GA-04) |
| D17 | File đã thu hồi có tên (GA-07) | A-1 | K1 | `[Đã thu hồi] {icon} bao-gia-thang-12.pdf` | BR-28 + GA-07 |
| D18 | Tin tiếp theo thay thế | A-1 | — | dòng = người gửi + nội dung tin mới, **không** `[Đã thu hồi]` | AC-21 |

**Rút gọn mobile (BR-16, AC-24, GA-03: tên > 20 ký tự → 20 ký tự đầu + `…` + `: `; mốc 20 chỉ tính trên tên):**

| Tên | Độ dài | Mobile (tiền tố) | Desktop (đủ chỗ) |
| --- | ---: | --- | --- |
| "Trần Minh Quân" (NS-A) | 14 | `Trần Minh Quân: ` | giống nhau |
| "Chị Linh Kế Toán 03" (GN-19) | 19 | `Chị Linh Kế Toán 03: ` | giống nhau |
| "Chị Linh Kế Toán 004" (GN-20), "Nguyễn Thị Hà Phương" (NS-20), "Phương Nam Bookstore" (ZB) | 20 | giữ đủ, không `…` | giống nhau |
| "Chị Linh Kế Toán 0005" (GN-21) | 21 | `Chị Linh Kế Toán 000…: ` | tên đầy đủ |
| "Nguyễn Thị Kim Phương" (NS-21) | 21 | `Nguyễn Thị Kim Phươn…: ` | tên đầy đủ |
| "Lụa Hà Đông Chính Gốc" (ZC) | 21 | `Lụa Hà Đông Chính Gố…: ` | tên đầy đủ |
| "Quỳnh Trang Shopee 🌸 Đẹp" (K6) | 24 | `Quỳnh Trang Shopee 🌸…: ` (emoji = 1, ký tự thứ 20 — không bị cắt đôi) | tên đầy đủ |
| "Nguyễn Hoàng Thiên Phúc Lâm" (K5) | 27 | `Nguyễn Hoàng Thiên P…: ` | tên đầy đủ |
| "Chị Linh Kế Toán trưởng phòng Tài chính." (GN-40) | 40 | `Chị Linh Kế Toán trư…: ` | tên đầy đủ |

Khoảng trắng và dấu câu **có tính**, chữ có dấu = 1 ký tự (GA-03, tiền lệ `ZTN:83` — chưa phải xác nhận của chính tài liệu này). Mobile + thu hồi: ví dụ `Nguyễn Thị Kim Phươn…: [Đã thu hồi] {nd}` (nhãn và nội dung **không** tính vào mốc 20).

**Tìm kiếm (case nhóm B ĐO & GHI "kết quả tìm kiếm có áp dụng dòng tin nhắn mới không"):** từ khóa **"Khách Hàng"** (và không dấu "khach hang") chỉ khớp tên hội thoại **"Nhóm Khách Hàng Hoa Mai"** (A-N1); **không** khớp "Nhóm Chung Hai Cửa Hàng" (chuỗi là "Cửa Hàng", không có "Khách"), không khớp tên Zalo TK / nhân sự / gợi nhớ / tên file / nội dung tin (mã case `NGTF_nnn…`). Không dùng từ khóa "Hoa Mai" hoặc "Phương Nam" (trùng tên TK ZA / ZB và tên nhóm → lẫn nguồn khớp — bài học §3.6 Z06). Dòng tin nhắn trong kết quả: **ĐO & GHI** (chưa có nguồn nói).

### 3.4 Bộ H — tin lịch sử (Data Migration BR-25…BR-27) — chỉ đọc, dựng **TRƯỚC** deploy

Dựng ở **Đợt 0, trước khi triển khai NGTF** (hoặc Dev cung cấp bản ghi lịch sử tương đương gửi **trước T-deploy**). **Không ai gửi thêm tin vào HIS-*** trong cả Round; chỉ đọc. Tin gửi cách nhau ≥ 2 phút. **Trạng thái đọc (sửa theo review §7 mục 4 + N-3):** "chưa ai mở hội thoại sau khi dựng" **không đúng cho HIS-2** — NS-A phải mở hội thoại K2 trên ZC để gửi tin → trạng thái đọc **theo NS-A**. Đọc / chưa đọc / badge là **theo từng người** (G029:90 BR01), nên trạng thái HIS-1 / HIS-2 **không suy từ người gửi mà lấy từ ảnh BL-0** (bên dưới), xem bằng phiên NS-A (S-A / S-MA). Dự kiến theo NS-A (xác nhận bằng BL-0): HIS-2 **đã đọc** (NS-A đã mở để gửi), HIS-1 **chưa đọc** (K1 gửi, chưa ai mở). Ngoài HIS-2, **không ai mở HIS-1, HIS-3…HIS-8** sau khi dựng (case AC-26 dùng R-set, không dùng bộ H).

**Baseline BL-0 (Đợt 0, BR-24 `[NGTF_084]`):** ngay sau khi dựng bộ H, **trước khi triển khai NGTF**, chụp danh sách hội thoại **lọc tài khoản ZC** ở hai nơi: (a) **web** — S-A (NS-A), Chrome W-WIDE, zoom 100 %; (b) **mobile** — S-MA (MB-AND, đăng nhập NS-A, màn danh sách hội thoại Zalo Chat). Ảnh phải thấy HIS-1 và HIS-2 (vị trí avatar, tên, dòng, giờ, badge, màu / cỡ chữ, trạng thái đọc / chưa đọc). Cũng chụp **chi tiết** HIS-1…HIS-3 (cho `[NGTF_120]`, `[NGTF_126]`) và ảnh toàn bộ 9 hội thoại H làm S0 (Round sau / `[NGTF_152]` ngắt – kết nối ZC dùng đối chiếu). Thiếu BL-0 (web hoặc mobile) → `[NGTF_084]` (bước web / bước 4 mobile) **Blocked (môi trường)**, không đổi Expected. `[NGTF_084]` chỉ **đọc** bộ H, không mở HIS-*.

| Mã | Tài khoản · hội thoại | Tin cuối (nội dung) | Người gửi / nguồn | Dòng kỳ vọng sau deploy (desktop) |
| --- | --- | --- | --- | --- |
| HIS-1 | ZC · 1:1 K1 | `HIS-1 khách hỏi giá` | K1 (khách) | `HIS-1 khách hỏi giá` |
| HIS-2 | ZC · 1:1 K2 | `HIS-2 đã gửi báo giá` | **NS-A qua Gopany** | `Trần Minh Quân: HIS-2 đã gửi báo giá` |
| HIS-3 | ZC · 1:1 K3 | `HIS-3 đã nhận hàng` | **Chủ ZC gửi từ app Zalo** | `Lụa Hà Đông Chính Gốc: HIS-3 đã nhận hàng` (**Chờ Q-01**); **không** gán tên nhân sự nào (BR-27) |
| HIS-4a | ZC · nhóm "Nhóm Lịch Sử NGTF" (ZC, K2, K3) | `HIS-4a thành viên chưa gợi nhớ` | K3 (chưa gợi nhớ) | `Mạc Văn Toàn: HIS-4a thành viên chưa gợi nhớ` |
| HIS-4b | ZC · nhóm "Nhóm Lịch Sử NGTF 2" (ZC, K2, K3) | `HIS-4b thành viên có gợi nhớ` | K2 (gợi nhớ nền "Chị Linh Kế Toán" đặt **sau** khi gửi) | `Chị Linh Kế Toán: HIS-4b thành viên có gợi nhớ` (tên gợi nhớ **hiện hành**, BR-26) |
| HIS-5 | ZC · 1:1 K4 | tin file `bao-cao-doanh-so-thang-12.pdf` (F-29) | K4 (khách) | `{icon} bao-cao-doanh-so-thang-12.pdf` |
| HIS-6 | ZC · 1:1 K5 | tin file **không tên** (Dev, FN-1) | K5 | `[Tệp]` |
| HIS-7 | ZC · 1:1 K6 | `HIS-7 khách thu hồi` rồi **K6 thu hồi** trước deploy | K6 | `[Đã thu hồi] HIS-7 khách thu hồi` |
| HIS-8 | ZC · 1:1 K7 | `HIS-8 tin đã xóa` ở trạng thái đã xóa (Dev, Q-14) | K7 | `[Đã xóa] HIS-8 tin đã xóa` |

- **Nếu env đã triển khai NGTF trước khi dựng** → Dev cung cấp bản ghi lịch sử tương đương (tin có thời điểm trước T-deploy); **không** thay bằng tin mới (mất ý nghĩa Data Migration — "không yêu cầu phát sinh thêm tin nhắn", `ZNG:125`). Không có → case P4 mục Data Migration `Blocked (môi trường)`.
- Case đổi gợi nhớ K2 để kiểm BR-26 (HIS-4b: gỡ → `Tạ Phương Linh:`, đặt lại → `Chị Linh Kế Toán:`) = `[NGTF_123]`, **tự khôi phục** "Chị Linh Kế Toán". Case đọc bộ H: `[NGTF_084]`, `[NGTF_119]`–`[NGTF_127]`, `[NGTF_152]`.
- **HIS-9 — CHƯA CHỐT, KHÔNG có trong bộ H hiện tại:** đề xuất K5 "Nguyễn Hoàng Thiên Phúc Lâm" (27 ký tự) gửi vào một nhóm ZC **trước deploy** để phủ khẳng định vế rút gọn > 20 ký tự của BR-26. Chưa dựng, chưa có case; BR-26 vế đó chỉ có `[NGTF_121]` (Chờ Q-01) → "Phủ một phần". Xem §5.5 mục 1 (Hồng quyết).

### 3.5 Bộ R — hội thoại chỉ đọc cho AC-26 (tài khoản ZB)

Dựng bằng cách gửi theo **thứ tự** sau, cách nhau ≥ 5 phút (T0, T0+5′, T0+10′, T0+15′), B-N3 và B-N7 tạo **trước** T0 (tin cuối cũ hơn). **Chạy các case đọc R-set (AC-26: `[NGTF_111]`–`[NGTF_115]`, `[NGTF_118]`) TRƯỚC mọi case W gửi vào hội thoại ZB** — gồm các case gửi vào B-N7 / B-N3: `[NGTF_022]`–`[NGTF_025]`, `[NGTF_093]`, `[NGTF_136]` (chúng làm đổi thứ tự R-set).

**Badge / chưa đọc tính THEO TỪNG NGƯỜI (G029:90 BR01):** mọi Expected badge, tab Chưa đọc và "Đã đọc / Chưa đọc" của R-set dưới đây là **theo NS-A** (xem bằng S-A / S-MA, NS-A đã mở các hội thoại "Đã đọc"). **Không dùng U-ADM, NS-B hay NS-V để kiểm badge** (mỗi người có trạng thái đọc riêng; Admin thấy cùng dòng tin nhắn như NS-A nhưng badge của Admin có thể khác — `[NGTF_115]` chỉ so **dòng**, không so badge).

| Mã | Hội thoại | Tin cuối | Gửi bởi | Trạng thái | Dòng kỳ vọng |
| --- | --- | --- | --- | --- | --- |
| RS-4 | ZB · 1:1 K2 | file `bao-cao-doanh-so-thang-12.pdf` (T0) | K2 | **Đã đọc** (NS-A đã mở) | `{icon} bao-cao-doanh-so-thang-12.pdf` |
| RS-3 | ZB · nhóm "Nhóm Đối Tác Phương Nam" (ZB, K2, K3, K4) (T0+5′) | `RS-3 ba` (3 tin liên tiếp của K3) | K3 | **Chưa đọc (3)** | `Mạc Văn Toàn: RS-3 ba` |
| RS-2 | ZB · 1:1 K1 (T0+10′) | `RS-2 đã nhận hàng` | NS-B qua Gopany | **Đã đọc** | `Lê Hồng Nhung: RS-2 đã nhận hàng` |
| RS-1 | ZB · 1:1 K4 (T0+15′) | `RS-1 cho em hỏi giá` | K4 | **Chưa đọc (1)** | `RS-1 cho em hỏi giá` |
| B-N7 | ZB · "Nhóm Thử Phân Biệt TK" (T0 − 20′) | `B-N7 khởi tạo` | K4 | Đã đọc | `Hồ Bảo Trâm: B-N7 khởi tạo` |
| B-N3 | ZB · "Nhóm Chung Hai Cửa Hàng" (T0 − 30′) | `N3 khởi tạo` | K3 | Đã đọc | `Mạc Văn Toàn: N3 khởi tạo` |

**Thứ tự kỳ vọng (mới → cũ), lọc tài khoản ZB, mục "Tất cả":** RS-1 → RS-2 → RS-3 → RS-4 → B-N7 → B-N3 (6 hội thoại; **không xét** "My Documents" nếu có — tiền lệ `TP-CRNR-BO-LOC-HOI-THOAI` §3.1). Badge: RS-1 = 1, RS-3 = 3. Tab **Chưa đọc** (ZB): RS-1, RS-3. Quyền: **NS-V** (Staff, chỉ hội thoại gán mình) **không** thấy hội thoại ZB nào (không gán RS-*) — dùng cho AC-26 quyền xem; nếu env cấp khác → ghi Actual, không đổi Expected. Case **mở** RS-1 / RS-3 (làm chuyển "chưa đọc" → "đã đọc") **chạy cuối Round** (`[NGTF_117]`), rồi dựng lại bằng tin mới của K4 / K3. Case đọc R-set ghi ở file case: `[NGTF_111]` (lọc ZB + Tất cả), `[NGTF_112]` (Chưa đọc), `[NGTF_113]` (Nhóm), `[NGTF_114]` (bộ lọc "Cá nhân" — Z05), `[NGTF_115]` (Staff vs Admin), `[NGTF_118]` (mobile).

### 3.6 Thứ tự chạy trong một Round và khôi phục

1. **Đợt 0 (trước deploy):** dựng bộ H (§3.4) → **chụp BL-0** (web S-A + mobile S-MA, lọc ZC; §3.4) và ảnh chi tiết / S0 của bộ H → triển khai NGTF (ghi T-deploy) → đặt gợi nhớ nền K2 = "Chị Linh Kế Toán" → dựng R-set (§3.5).
2. **Đọc trước, không đổi state:** (a) **R-set** — `[NGTF_111]`–`[NGTF_115]`, `[NGTF_118]` chạy **trước mọi case gửi vào hội thoại ZB**, tức trước `[NGTF_022]`–`[NGTF_025]`, `[NGTF_093]`, `[NGTF_136]` (các case gửi vào B-N7 / B-N3 làm đổi thứ tự R-set); (b) **bộ H** — chỉ đọc, không mở HIS-*: `[NGTF_084]`, `[NGTF_119]`, `[NGTF_122]`, `[NGTF_124]`, `[NGTF_125]`, `[NGTF_127]`; **sau đó** các case có mở hội thoại bộ H (chỉ đổi trạng thái đọc): `[NGTF_120]`, `[NGTF_121]`, `[NGTF_123]`, `[NGTF_126]`. H-set / R-set **không bị case khác ghi**; không ai gửi tin vào HIS-* trong cả Round.
3. **W-set (tin test có mã case):** mỗi case tự gửi tin của mình. **Chạy tuần tự, không song song cùng một tài khoản Zalo / hội thoại** (dòng chỉ hiện tin gần nhất). 47 case W chỉ thao tác Gopany chạy xen giữa các lô ở bước 5 theo ID tăng dần; 104 case có app Zalo chạy **theo lô tài khoản** (bảng dưới). Số ID của part cũ không còn dùng — thứ tự là ID file gộp.
4. **Case tự dựng + tự khôi phục:** đổi gợi nhớ K2 (GN-19/20/21/40, GN-21-KT → "Chị Linh Kế Toán"); đặt / gỡ gợi nhớ K3 (GN-K3 "Anh Toàn Kho Vận", GN-19/20/21 → về "không có"); NS-R đổi tên → khôi phục; NS-X vô hiệu hóa → kích hoạt lại; đặt gợi nhớ khác nhau cho K4 trên ZA / ZB (GN-K4-ZA / GN-K4-ZB, Q-03) → gỡ; A-N4 (popup "Tạo nhóm chat", U-ADM) tạo → đổi tên → thêm / rời thành viên → **giải tán cuối case**; nhóm "Nhóm Thử Rời Nhóm NGTF" giải tán cuối `[NGTF_137]`; đổi tên Zalo / gợi nhớ trên app Zalo (BR-06) → khôi phục; ZC ngắt / kết nối lại (`[NGTF_152]`) → kết nối lại.
5. **Cuối Round (không khôi phục được):** `[NGTF_117]` (mở RS-1 rồi dựng lại bằng tin mới), `[NGTF_152]` (ngắt / kết nối lại ZC — hoặc sau khi sao lưu S0 bộ H), charter `[NGTF_156]`–`[NGTF_160]`, perf `[NGTF_166]`; thu hồi chuỗi nhanh.
6. Cách xử lý hội thoại tạm (A-N4) đã giải tán mà vẫn còn dòng trong danh sách → xóa hội thoại theo luồng hiện hành; không xóa được thì ghi Actual (ảnh hưởng thứ tự của case khác).

**Chia lô theo tài khoản app Zalo đang đăng nhập (chép Quy ước 13 của file case, sau review loop 0 — SF-5).** Gợi ý thiết bị S-SEND: **D1** = chủ ZA (giữ suốt Round; chỉ đổi sang ZB / ZC ở lô L-ZBC), **D2** = K1, **D3** = thành viên nhóm (đổi theo lô: K3 → K2 → K5 → K4 / K6 / K7). Chạy lô liền nhau, trong lô theo ID tăng dần; giữ ràng buộc ở bước 2, 5 và dưới bảng. Tổng **104 case** có app Zalo: 12 + 3 + 22 + 23 + 4 + 13 + 8 + 4 + 7 + 8 = 104 (khớp "104 / 167" của Thống kê file case).

| Lô | Thiết bị | Case (`[NGTF_nnn]`) | Số |
| --- | --- | --- | ---: |
| L-ZA | D1 | 007–009, 037, 043, 050–055, 065 | 12 |
| L-ZA + K1 | D1 + D2 | 073, 081, 128 | 3 |
| L-K1 | D2 | 005, 010, 026, 027, 034, 038, 041, 056–058, 063, 071, 075, 078, 083, 102, 138, 143, 146, 147, 151, 162 | 22 |
| L-K3 | D3 = K3 (**029, 137** thêm D1; **032, 079, 116** thêm D2) | 014, 016–020, 029, 030, 032, 035, 040, 059, 064, 079, 082, 116, 129, 131, 137, 139, 148, 153, 155 | 23 |
| L-K2 + K3 | D3 đổi K3 ↔ K2 (hoặc thêm thiết bị K2) | 015, 028, 072, 130 | 4 |
| L-K2 | D3 = K2 (**021** thêm D1; **031, 142** thêm D2) | 012, 013, 021, 031, 060, 089, 095–097, 099, 142, 149, 150 | 13 |
| L-K5 | D3 = K5 | 061, 086, 098, 105, 107, 110, 161, 165 | 8 |
| L-K khác | D3 = K7 / K6 | 001 (K2 + K7), 011 (K7), 033 (K3 + K7), 100 (K6) | 4 |
| L-ZBC | sau bước 2; D1 đổi ZA → ZB → ZC, D3 = K4 | 022–025, 093 (ZB / K4; 022, 023 dùng cả ZA), 087, 094 (ZC) | 7 |
| Cuối Round | bước 5 | 117 (K4), 152 (ZC), 156–160, 166 | 8 |

Ghi chú lô: **`[NGTF_024]`** (ZA và ZB gửi trong 5 giây), **`[NGTF_156]`** (EX-1) và **`[NGTF_166]`** (perf 20 tin) cần **≥ 2 thiết bị Zalo đồng thời**; `[NGTF_160]` (EX-5) dùng ZA, K1, K2, K3 xen kẽ trong ≈ 2 phút. Ràng buộc riêng: `[NGTF_093]` sau R-set; `[NGTF_105]`, `[NGTF_107]` làm A-N1 chuyển chưa đọc → tự đưa về đã đọc ở hậu điều kiện (trong lúc `[NGTF_105]` không phiên nào khác mở A-N1); `[NGTF_116]`, `[NGTF_151]` mở hội thoại để xoá chưa đọc; case tự dựng gợi nhớ K2 / K3 / K4 khôi phục xong mới sang case kế tiếp trong lô.

## 4. Bản đồ AC / BR → dữ liệu (cho writer; mỗi AC dùng đúng seed sau)

| AC / BR | Dữ liệu / người dùng | Ghi chú |
| --- | --- | --- |
| BR-00 | A-1, A-N1; D1, D3, D5, D7 (3 nguồn không phụ thuộc Q) + D4 (Chờ Q-01) | Bảng 4 nguồn; nhãn sau tiền tố, trước nội dung |
| AC-01 | A-1; S-A, S-B, S-V, S-ADM cùng xem; NS-A gửi rồi NS-B gửi | Cả hai thấy `Trần Minh Quân:` rồi `Lê Hồng Nhung:` (D1, D2), kể cả giao diện của chính người gửi. NS-P không gán A-1 |
| BR-02 (phân công) | **A-2** (gán NS-P); NS-A gửi | Tiền tố `Trần Minh Quân:`, **không** `Đỗ Thanh Phong:` |
| AC-02 | A-N1; NS-A, NS-B | D3; không thay bằng tên TK Zalo hoặc tên người phân công |
| BR-01 | A-1 / A-N1 xem bằng S-A, S-V, S-ADM | Phía gửi không phụ thuộc nhân sự đăng nhập; tin gửi từ app Zalo xem bằng nhân sự khác nhau vẫn cùng tiền tố |
| AC-03 | A-1; chủ ZA gửi từ app Zalo | D4 `Hoa Mai Boutique:` — **Chờ Q-01**; vế phủ định: không phải `Vũ Khánh Ly` (NS-L), `Đỗ Thanh Phong`, người thực hiện đồng bộ |
| AC-04 | A-N1; chủ ZA gửi vào nhóm từ app Zalo | D4 trong nhóm — **Chờ Q-01** |
| AC-05 | A-1 (K1), A-7 (K7) | D5, D6 |
| AC-06 | A-N1: K2 (gợi nhớ), K3 (chưa) | D7, D8 |
| AC-07 | A-N1: K3 gửi → NS đặt gợi nhớ **GN-K3 "Anh Toàn Kho Vận"** cho K3 (đổi 18/12 — không dùng "Chị Linh Kế Toán", trùng K2) → đổi GN-20 → gỡ; **mobile** áp lại 20 (K3 gợi nhớ GN-21) | Tên cập nhật theo mốc; nội dung + định danh giữ nguyên; khôi phục K3 về "không có". Case: `[NGTF_016]`–`[NGTF_021]` (K3 gợi nhớ ở 016–020; 021 là K2 đổi trên app Zalo, Q-17) |
| AC-08 | [1] K4 gửi vào A-N1 (ZA) và B-N7 (ZB), gợi nhớ khác nhau theo TK — **Chờ Q-03**; [2] chủ ZA gửi vào A-N1, chủ ZB gửi vào B-N7 từ app Zalo | [2]: `Hoa Mai Boutique:` / `Phương Nam Bookstore:` — **Chờ Q-01**; không lấy tên / nguồn từ TK khác |
| AC-09 | A-1, A-N1: NS-A trả lời tin K1 (A-1); K1 trả lời (A-1); K3 trả lời (A-N1) — **+ `[NGTF_130]`: K3 trả lời tin ảnh `ANH-NG1` do K2 gửi trong A-N1** (Edge, thêm sau review SF-4) | Tiền tố theo người **gửi tin trả lời**, không theo người được trích dẫn (`Mạc Văn Toàn: …`, không `Chị Linh Kế Toán: `); Q-10 nội dung ĐO & GHI ([NGTF_142]) |
| AC-10 | Như AC-09 với **chuyển tiếp** — **+ `[NGTF_131]`: NS-A chuyển tiếp tin file F-29 của K3 (A-N1) sang A-1 "Đinh Công Sơn"** (Edge, thêm sau review SF-4; Entry: điện thoại K3 có F-29) | Người gửi = người thực hiện chuyển tiếp (`Trần Minh Quân: {icon} bao-cao-doanh-so-thang-12.pdf`, không `[Tệp]`) |
| AC-11 | A-1, A-N1: text, `ANH-NG1`, sticker; loại khác ĐO & GHI (video, danh thiếp, link, bình chọn, STK ngân hàng, cụm ảnh) | `[Hình ảnh]`, `[Sticker]` giữ; tiền tố theo nguồn; không ảnh thu nhỏ (GA-05) |
| AC-12 | D14, D15; F-20, F-29, F-VN, F-EMO (từ app), F-SPEC; BR-22 một icon chung (pdf / xlsx / docx / png cùng icon) | Tên file không bị cắt ở 20; tên file > 20 vừa dòng vẫn đủ |
| AC-13 | FN-1, FN-2 (Dev) ở A-1, A-N1 | D16; không `null` / `undefined` |
| AC-14 | A-1: NS-A gửi → NS-A thu hồi (Gopany) — text và file F-29 | D9; thu hồi trong 24 giờ, tự gửi trong case |
| AC-15 | A-1: chủ ZA gửi từ app Zalo → **thu hồi trên app Zalo** | D10 — **Chờ Q-01**; không gán nhân sự Gopany |
| AC-16 | A-1: chủ ZA gửi từ app Zalo → **NS-A thu hồi trên Gopany** | D10 — **Chờ Q-01**; không đổi tiền tố sang `Trần Minh Quân:` |
| AC-17 | A-1: NS-A gửi qua Gopany → **chủ ZA thu hồi trên app Zalo** | D9 `Trần Minh Quân: [Đã thu hồi]…` — **không** Chờ (tiền tố là tên nhân sự); không đổi sang tên TK |
| AC-18 | A-1: K1 gửi → K1 thu hồi (text, ảnh `ANH-NG1`, file `bao-gia-thang-12.pdf`) | D11, D17 |
| AC-19 | A-N1: K3 (tên Zalo), K2 (gợi nhớ) gửi → tự thu hồi | D12; gợi nhớ / tên Zalo theo quy tắc hiện hành |
| AC-20 | 4 nguồn → "Đã xóa" (D13); dựng theo Q-14 | Nguồn không dựng được → "dữ liệu chưa đạt" / Blocked |
| AC-21 | A-1: tin đã thu hồi → gửi tin tiếp theo (D18); tin **không** hiển thị bị thu hồi → dòng không đổi (B) | BR-13 |
| AC-22 | A-N4: ZA đổi tên nhóm, thêm K4, K3 rời nhóm | Thông báo: không tiền tố, không nhãn; nguyên văn ĐO & GHI (Q-11). **Rời nhóm im lặng:** TP đầu ghi "dòng không đổi" theo G008:185 / :192 nhưng G008:185 nói rời im lặng "chỉ trưởng / phó nhóm biết" → **chưa chắc**, **trỏ Q-20** (`[NGTF_148]`, nhóm B ĐO & GHI; `[NGTF_137]` Q-16 cùng thao tác); `[NGTF_082]` dùng rời nhóm **không** im lặng. A-N4 dựng bằng popup "Tạo nhóm chat" (§3.2) |
| AC-23 | NS-21 (A-1), ZC (C-N6), K5 (A-N1) trên **W-WIDE** [1] và NDUNG-DAI trên **W-NARROW** [2] | Tên đầy đủ, không `…` chỉ vì > 20; tràn thì `…` cuối dòng |
| AC-24 | Bảng rút gọn §3.3; NS-A / NS-20 / NS-21; ZB, ZC (C-N6); GN-19/20/21/40, K5, K6 | Mobile (app) — GA-01; biên 19 / 20 / 21 |
| AC-25 | F-80 + NDUNG-DAI + `[Đã thu hồi]` + tên 21 ký tự; desktop / mobile | Một dòng, không tăng chiều cao, không chồng giờ / badge; mốc 20 không áp tên file |
| AC-26 | **R-set** (§3.5), NS-V vs U-ADM; **+ lọc "Cá nhân" (Z05) `[NGTF_114]`** (chỉ khi Z05 đã deploy — `ZBL:46`, `:54`) | Đã đọc / chưa đọc, quyền xem, lọc TK, tab Chưa đọc, thứ tự, badge không đổi. **Badge / chưa đọc tính theo từng người (G029:90 BR01) → Expected tính theo NS-A**, không kiểm badge bằng U-ADM (§3.5). Case: `[NGTF_111]`–`[NGTF_118]` (8 case, A) |
| BR-19 | D5 (không tiền tố, không nhãn), D11 (nhãn, không tiền tố), D1 (tiền tố, không nhãn) | Không dấu `: ` thừa, không khoảng trống thừa |
| BR-24 | Thu hồi / xóa + chưa đọc; **baseline BL-0** (§3.4, web + mobile) cho `[NGTF_084]`; `[NGTF_083]`, `[NGTF_105]`, `[NGTF_111]` | Không làm mờ item; không chồng giờ / badge; màu / cỡ chữ kế thừa; bố cục / đã đọc – chưa đọc của HIS-1, HIS-2 giống BL-0 (chỉ khác chuỗi dòng của HIS-2) |
| BR-25…BR-27 | **H-set** (§3.4) | Không AC; nhóm A. **Lệch đã giữ:** HIS-3 tách `[NGTF_120]` (BR-27, khẳng định vế phủ định) + `[NGTF_121]` (tên Zalo ZC, Chờ Q-01); HIS-8 `[NGTF_125]` nhóm A khẳng định (§7.2). Vế rút gọn > 20 ký tự của BR-26 chưa có người gửi phù hợp → HIS-9 chưa chốt (§5.5) |
| BR-28 | D12 + file đã thu hồi (có tên / không tên) + ảnh / sticker đã thu hồi | Mọi loại tin hỗ trợ |

### 4.1 AC / BR → case (ID file gộp hiện hành)

Rút từ mục "Ma trận BR / AC → case" của file case (18/12). **Khẳng định** = nhóm A không có vế `Chờ`; **Chờ** = `Chờ Q-nn`, KHÔNG tính phủ (HB-064). Ma trận đầy đủ (kể cả BR-01…BR-28 và nguồn `ZNG:`) ở file case.

| AC / BR | Khẳng định | Chờ |
| --- | --- | --- |
| BR-00 | `[NGTF_001]`, `[NGTF_078]`, `[NGTF_079]`, `[NGTF_111]` | — |
| AC-01 · BR-02 (phân công) | `[NGTF_002]`–`[NGTF_004]`, `[NGTF_033]` | — |
| AC-02 | `[NGTF_006]` | — |
| AC-03 · AC-04 | — | `[NGTF_007]`, `[NGTF_008]` · `[NGTF_009]` (Q-01) |
| AC-05 | `[NGTF_010]`–`[NGTF_012]`, `[NGTF_033]` | — |
| AC-06 | `[NGTF_013]`–`[NGTF_015]`, `[NGTF_033]` | — |
| AC-07 | `[NGTF_016]`–`[NGTF_021]` | — |
| AC-08 | `[NGTF_025]` | `[NGTF_022]`, `[NGTF_023]` (Q-03); `[NGTF_024]` (Q-01) |
| AC-09 | `[NGTF_026]`–`[NGTF_028]`, **`[NGTF_130]`** | `[NGTF_029]` (Q-01) |
| AC-10 | `[NGTF_030]`–`[NGTF_032]`, **`[NGTF_131]`** | — |
| AC-11 | `[NGTF_034]`–`[NGTF_036]`, `[NGTF_075]` | `[NGTF_037]` (Q-01) |
| AC-12 (BR-22) | `[NGTF_038]`–`[NGTF_042]`, `[NGTF_075]`, `[NGTF_102]`, `[NGTF_131]` | `[NGTF_043]` (Q-01) |
| AC-13 | `[NGTF_044]`–`[NGTF_046]`, `[NGTF_067]`, `[NGTF_068]` | — |
| AC-14 | `[NGTF_047]`–`[NGTF_049]`, `[NGTF_069]`, `[NGTF_070]`, `[NGTF_075]` | — |
| AC-15 · AC-16 | `[NGTF_051]` · `[NGTF_053]` | `[NGTF_050]` · `[NGTF_052]` (Q-01) |
| AC-17 | `[NGTF_054]`, `[NGTF_055]`, `[NGTF_128]` | — |
| AC-18 · AC-19 | `[NGTF_056]`–`[NGTF_058]`, `[NGTF_067]` · `[NGTF_059]`–`[NGTF_061]`, `[NGTF_107]`, `[NGTF_129]` | — |
| AC-20 | `[NGTF_062]`–`[NGTF_064]`, `[NGTF_066]`, `[NGTF_068]` | `[NGTF_065]` (Q-01) |
| AC-21 | `[NGTF_071]`–`[NGTF_074]`, `[NGTF_128]`, `[NGTF_129]` | — |
| AC-22 (BR-14) | `[NGTF_080]`–`[NGTF_082]` | — |
| AC-23 | `[NGTF_085]`, `[NGTF_086]`, `[NGTF_088]`, `[NGTF_089]` | `[NGTF_087]` (Q-01); `[NGTF_109]`, `[NGTF_110]` (Q-02) |
| AC-24 | `[NGTF_090]`–`[NGTF_092]`, `[NGTF_095]`–`[NGTF_101]` | `[NGTF_093]`, `[NGTF_094]` (Q-01); `[NGTF_109]`, `[NGTF_110]` (Q-02) |
| AC-25 | `[NGTF_102]`–`[NGTF_108]` | — |
| AC-26 | `[NGTF_111]`–`[NGTF_118]` | — |
| BR-19 | `[NGTF_077]`–`[NGTF_079]` | — |
| BR-24 | `[NGTF_083]`, `[NGTF_084]`, `[NGTF_105]`, `[NGTF_111]` | — |
| BR-25 · BR-26 · BR-27 | `[NGTF_119]`, `[NGTF_125]`–`[NGTF_127]` · `[NGTF_122]`–`[NGTF_124]`, `[NGTF_127]` · `[NGTF_120]`, `[NGTF_126]` | `[NGTF_121]` (Q-01; BR-25 / BR-26) |
| BR-28 | `[NGTF_033]`, `[NGTF_048]`, `[NGTF_051]`, `[NGTF_055]`, `[NGTF_057]`, `[NGTF_058]`, `[NGTF_060]`, `[NGTF_066]`–`[NGTF_069]`, `[NGTF_075]`, `[NGTF_083]`, `[NGTF_118]`, `[NGTF_127]` | — |

Mã có ≥ 1 case khẳng định: **55 / 57** (chỉ có Chờ: AC-03, AC-04); phủ một phần: BR-03, AC-08, AC-15, AC-16, AC-20, BR-25, BR-26.

## 5. Entry / Exit criteria + Rủi ro / lane

### 5.1 Entry (execution)

(không có FEAT → không có `deps.qa`)
- Tính năng NGTF đã deploy lên env `*.gopany.test`; **mốc T-deploy** đã biết; bộ H dựng **trước** deploy và **BL-0 (web + mobile) đã chụp trước deploy** (§3.4) — thiếu BL-0 → `[NGTF_084]` Blocked.
- Bộ seed §3.2 đã dựng: 10 nhân sự (đúng vai trò, NS-V chỉ thấy A-1 / A-N1, NS-P gán A-2), 3 tài khoản Zalo liên kết, 7 khách / thành viên, nhóm A-N1 / A-N3 / B-N7 / C-N6, R-set (§3.5), gợi nhớ nền K2; **S-SEND** đủ (3 chủ + 7 khách; 3 thiết bị D1 / D2 / D3, ≥ 2 thiết bị Zalo đồng thời cho `[NGTF_024]`, `[NGTF_156]`, `[NGTF_166]` — §3.6).
- **Dữ liệu / trạng thái bổ sung (từ Phase 3):** (a) **K3 có trong Danh bạ ZA** (đặt gợi nhớ qua Danh bạ — `[NGTF_016]`–`[NGTF_020]`); (b) **K4 là bạn Zalo của ZA** (thêm vào A-N4 — `[NGTF_081]`); (c) **điện thoại K3 có sẵn tệp F-29** (`[NGTF_131]`); (d) Gopany có **icon sticker ở khung soạn tin** (G003:492) và ≥ 1 sticker chọn được (`[NGTF_036]`) — thiếu thì bước đó `NA`; (e) phiên S-20, S-21, S-R, S-X (§3.1); (f) tên hội thoại / nhóm tạm không trùng ("Nhóm Thử Đổi Tên NGTF", "Nhóm Thử Rời Nhóm NGTF" chưa tồn tại lúc bắt đầu); (g) ảnh S0 của 9 hội thoại H trước `[NGTF_152]`.
- Thiết bị: Android + iPhone có app Gopany **có màn danh sách hội thoại Zalo Chat**; thiếu → case Mobile (app) `Blocked (môi trường)`, ghi trong sign-off (AC-24 chưa thực thi).
- Q-DEV 1–6 (§3.1; mục 3 gồm **cách đưa tin gửi từ app Zalo sang "Đã xóa"** — `[NGTF_065]`, G003:458). Thiếu mục nào → case liên quan Blocked, không Chờ.
- Có cách quay màn hình có đồng hồ + 2 cửa sổ cạnh nhau.
- Test-DESIGN (plan / case) shift-left, không chờ các điều kiện trên.

### 5.2 Exit (sign-off)

- AC coverage = 100 %: AC-01…AC-26 và NR-01, CR-01, BR-00…BR-28 mỗi mục ≥ 1 case (case `Chờ Q-nn` **KHÔNG tính phủ** — liệt kê riêng, chốt khi Q được trả lời; theo quy tắc chấm design đã chốt 18/12 (HB-064): AC chỉ có case Chờ **không tính vào phần thiếu** khi chấm).
- Blocking severity pass = 100 %; open critical defects = 0.
- **Mọi chuỗi cross-service e2e XS-1…XS-8 đã chạy** (hard gate): kết quả ghi, evidence quay màn hình có đồng hồ; bất kỳ lỗi "sai người gửi" (gán nhầm tên nhân sự / tên TK khác / người thu hồi) = **Blocker** (vi phạm BR-02, BR-03, BR-12).
- Evidence đầy đủ cho mọi case pass (ảnh dòng tin nhắn; quay màn hình cho đồng bộ / realtime).
- Charter exploratory EX-1…EX-5 đã chạy, ghi kết quả (bug → defect).
- Q chặn (Q-01, Q-03, Q-02 một vế) còn mở → case `Chờ` ghi vào báo cáo sign-off là phần chưa phủ. **Thực tế sau Phase 3 (18/12): 18 case Chờ — Q-01 ×14** (`[NGTF_007]`, `[NGTF_008]`, `[NGTF_009]`, `[NGTF_024]`, `[NGTF_029]`, `[NGTF_037]`, `[NGTF_043]`, `[NGTF_050]`, `[NGTF_052]`, `[NGTF_065]`, `[NGTF_087]`, `[NGTF_093]`, `[NGTF_094]`, `[NGTF_121]`), **Q-02 ×2** (`[NGTF_109]`, `[NGTF_110]`), **Q-03 ×2** (`[NGTF_022]`, `[NGTF_023]`) — theo part: P1 7 (Q-01 ×5, Q-03 ×2), P2 5 (Q-01), P3 5 (Q-01 ×3, Q-02 ×2), P4 1 (Q-01). ≈ 11 % tổng (167): trong khoảng ước 15–20, sát ngưỡng "Chờ hàng loạt" (~ 10 %) nhưng **chỉ chặn cục bộ**; đều nhóm A. Sau review: **số mã BR / AC có ≥ 1 case khẳng định = 55 / 57** (thiếu: AC-03, AC-04 chỉ có case Chờ Q-01) — theo quy tắc HB-064, AC chỉ có case Chờ không tính vào phần thiếu khi chấm design (headline 55/55; nghiêm 55/57, review 85.33 sát ngưỡng 85 — ma trận file case giữ số nghiêm).
- *(Repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

**Chuỗi cross-service e2e (hard gate) — mỗi chuỗi gắn ≥ 1 case trong part:**

| Chuỗi | Luồng | AC / BR | Case (file gộp) |
| --- | --- | --- | --- |
| XS-1 | App Zalo (chủ ZA / ZB) gửi → đồng bộ → Gopany hiển thị `{Tên Zalo}: …` | AC-03, AC-04, AC-08[2] (Chờ Q-01) | `[NGTF_007]`, `[NGTF_008]`, `[NGTF_009]`, `[NGTF_024]`, `[NGTF_029]` — **cả 5 đều Chờ Q-01** (xem §5.5 mục 3) |
| XS-2 | Thu hồi trên **app Zalo** tin gửi từ app → Gopany cập nhật nhãn | AC-15 | `[NGTF_050]` (Chờ Q-01), `[NGTF_051]` |
| XS-3 | Thu hồi trên **Gopany** tin gửi từ app → Zalo + Gopany nhất quán | AC-16 | `[NGTF_052]` (Chờ Q-01), `[NGTF_053]` |
| XS-4 | Thu hồi trên **app Zalo** tin gửi qua Gopany → tiền tố giữ tên nhân sự | AC-17 | `[NGTF_054]`, `[NGTF_055]` |
| XS-5 | Khách / thành viên thu hồi trên Zalo → Gopany | AC-18, AC-19 | `[NGTF_056]`–`[NGTF_060]` |
| XS-6 | Đổi tên Zalo / gợi nhớ trên **app Zalo** → đồng bộ về Gopany → tiền tố cập nhật (BR-06 "kế thừa cơ chế và thời điểm hiện tại"; Q-17 — lúc nào đồng bộ) | AC-07, BR-06 | `[NGTF_021]` |
| XS-7 | Đồng bộ đa client: 2 phiên web + app mobile cùng xem một thu hồi / tin mới từ app Zalo | BR-13, AC-21 | `[NGTF_128]`, `[NGTF_129]` (nhóm **A**, TP đầu xếp B); phụ: charter `[NGTF_157]` |
| XS-8 | Tin lịch sử (H-set) hiển thị mới **không cần tin mới** sau deploy | BR-25…BR-27 | `[NGTF_119]`–`[NGTF_127]` (`[NGTF_121]` Chờ Q-01) |

### 5.3 Rủi ro / lane

- **Lane:** **high-risk** — nâng từ `normal` theo quyết định Hồng 17/12 (brief §7 mục 4–5). Theo số flag vẫn là normal (3 flag, intake §3); Hồng đã confirm scope chạy shift-left Phase 2–3.
- **Hard gate chạm:** `cross-service-e2e` — AC-03/04/15/16/17/18/19/20 cần chuỗi app Zalo → hub-chat-zalo → Gopany (`ZNG:61`, `ZNG:70`; `G003:184`). Không chạm `data-integrity` (§7 Data Migration không chuyển đổi dữ liệu, `ZNG:129`), `multi-tenant-isolation` (AC-08 là tách giữa TK trong workspace), `security-test` (phân quyền kế thừa, `ZNG:29`), auth / payment.
- **Flag khác:** `regression-scope` (mọi dòng danh sách đổi hiển thị, AC-26); `flaky-risk` (đồng bộ bất đồng bộ + realtime nhiều client, chưa có SLA — Q-12).

**Rủi ro chính và cách xử lý trong plan:**

| Rủi ro | Xử lý |
| --- | --- |
| **Q-01** nguồn "tên Zalo của tài khoản gửi" (G003:458 ghi tin từ điện thoại không hiện tên) — **chặn cục bộ** | Seed đặt tên Zalo = tên hồ sơ app Zalo = tên ở màn Liên kết (mọi cách hiểu đều cho cùng `Hoa Mai Boutique`); case viết đủ bước, Expected `{Tên Zalo}: {nd}` theo chữ BR-03, vế "nguồn tên" `Chờ Q-01`, Note "KHÔNG tính phủ"; **khi BA trả lời (a) → bỏ nhãn Chờ, giữ Expected** |
| **Q-02** "mobile" là app hay web hẹp | GA-01: Mobile = app Gopany; web mọi chiều rộng dùng quy tắc desktop; chỉ 1–2 case web < 880 px `Chờ Q-02`; app chưa có màn → Blocked (môi trường) |
| **Q-03** tên gợi nhớ khác nhau theo TK (G032 dùng chung workspace) | AC-08[1] `Chờ Q-03`; AC-06 / AC-07 / AC-19 không bị chặn (một gợi nhớ chung) |
| Tin lịch sử phải dựng **trước** deploy | Đợt 0 + Dev cung cấp bản ghi tương đương; không có → Blocked (không thay bằng tin mới) |
| Dòng chỉ hiện **tin gần nhất** → case đè lên nhau | Mỗi case tự gửi tin có mã case; chạy tuần tự; R-set / H-set chỉ đọc (§3.5, §3.6) |
| Thu hồi Gopany chỉ cho tin mình gửi từ web; cửa sổ 24 giờ; "Đã xóa" cho khách / TV / app chưa rõ cách dựng | Q-14; mọi case thu hồi tự gửi rồi thu hồi cùng case; không dựng được → "dữ liệu chưa đạt" / Blocked, Expected giữ nguyên |
| Đồng bộ app Zalo ↔ Gopany không SLA | GA-06: chờ tối đa 30 giây, **ĐO & GHI**; không đặt ngưỡng; quan sát đồng thời (brief §8) |
| Đếm 20 ký tự (dấu, emoji, khoảng trắng) | GA-03 (khẳng định); bảng §3.3 tính sẵn; ghi lại kết quả thực tế, lệch GA → ghi defect + Q-05 |
| Hình dạng icon / nhãn loại tin khác (video, danh thiếp, cụm ảnh…) | GA-04, GA-05: không kiểm hình dạng icon; nhãn ngoài `[Hình ảnh]` / `[Sticker]` ĐO & GHI |
| Trùng chủ đề truncate với Z01 (`ZRP:92`, `ZRP:119`) / Z04 | NGTF chỉ kiểm quy tắc của tài liệu này (mốc 20, thứ tự, một dòng); **không** kiểm mốc 880 px / sidebar thu gọn (thuộc Z01 / Z04) |
| Chi phí thiết bị (3 TK chủ + 7 khách thật; **104 / 167 case** dùng app Zalo, không phải ≈ 35) | Chia lô theo tài khoản + D1 / D2 / D3 (§3.6); ưu tiên XS-1…XS-5; iOS chỉ lặp 4 case (`[NGTF_091]`, `[NGTF_092]`, `[NGTF_101]`, `[NGTF_106]`) |
| **XS-1 (hard gate) chỉ có case Chờ Q-01** (`[NGTF_007]`, `[NGTF_008]`, `[NGTF_009]`, `[NGTF_024]`, `[NGTF_029]`) | Sign-off "XS-1…XS-8 đã chạy" chỉ chạy được phần quan sát + vế phủ định; Pass / Fail "tên Zalo của tài khoản gửi" chờ BA. **Đề xuất (CHƯA CHỐT) gửi Q-01 ưu tiên** — §5.5 mục 3 |
| Seed dùng chung với feature khác trong env | Workspace / hội thoại riêng NGTF; tên người, nhóm, tệp không trùng DTNH / XTFL / DXTG / BLHT |

### 5.4 Charter exploratory (high-risk, flaky-risk) — viết thành case nhóm B dạng charter (P4)

Case file gộp: EX-1 `[NGTF_156]` · EX-2 `[NGTF_157]` · EX-3 `[NGTF_158]` · EX-4 `[NGTF_159]` · EX-5 `[NGTF_160]` (cuối Round — §3.6).

| Charter | Nội dung |
| --- | --- |
| EX-1 | Chuỗi nhanh trong vài giây trên A-1 / A-N1: gửi → thu hồi → gửi tiếp → xóa, ở 3 nguồn (Gopany / app Zalo / khách): dòng cuối **luôn khớp tin hiển thị cuối**, không giữ nhãn cũ, không đổi tiền tố |
| EX-2 | Hai phiên web (S-A, S-B) + app mobile (S-MA) cùng xem khi chủ ZA thu hồi / gửi từ app Zalo: ba nơi cập nhật cùng nội dung; ghi lệch thời điểm |
| EX-3 | Đổi gợi nhớ K2 / K3 dồn dập (đặt → đổi → gỡ) + đổi tên Zalo trên app Zalo (khôi phục) + tên sát biên 19 / 20 / 21 trên desktop và mobile |
| EX-4 | Tên file lạ (F-80, F-EMO, F-SPEC, FN-1, FN-2, F-HTML) + kéo hẹp / rộng sidebar, đổi cỡ cửa sổ, xoay ngang mobile: **một dòng, không tăng chiều cao, không `null` / `undefined`** |
| EX-5 | Nhiều loại tin liên tiếp vào A-N1 từ nhiều người (text, file, ảnh, sticker, trả lời, chuyển tiếp, thông báo hệ thống): dòng luôn khớp tin cuối với đúng người gửi |

### 5.5 Quyết định của Hồng — ĐÃ CHỐT vs CẦN quyết (chưa chốt)

**ĐÃ CHỐT (brief §7; không ghi lại như câu hỏi mở):** (17/12) shift-left Phase 2–3, giữ hard gate theo intake; duyệt hết GA-01…GA-07; **Z02 nâng high-risk** (hard gate `cross-service-e2e`); chạy tiếp cả đợt 3. (18/12) AC chỉ có case Chờ Q **không tính vào phần thiếu** acCoverage khi chấm design (HB-064); chỉ viết case mới cho seed mới, không sắp lại case cũ.

**CẦN Hồng quyết (CHƯA CHỐT) — mặc định đang áp ghi kèm, KHÔNG phải quyết định:**

1. **HIS-9** — K5 "Nguyễn Hoàng Thiên Phúc Lâm" (27 ký tự) gửi vào một nhóm ZC **trước deploy** (Đợt 0) để phủ khẳng định vế **rút gọn > 20 ký tự** của BR-26 (bộ H hiện không có người gửi > 20 ký tự ngoài ZC). Hiện: **không thêm**; BR-26 vế đó chỉ có `[NGTF_121]` (Chờ Q-01) → "Phủ một phần". Nếu chọn thêm: bổ sung HIS-9 vào §3.4 + 1 case P4 khẳng định (cuối nhóm A theo quy tắc "chỉ viết case mới").
2. **Baseline XTFL trước / sau NGTF** + **thứ tự triển khai NGTF / XTFL / DLGT** — video baseline "dòng danh sách" của XTFL (`[XTFL_032]`–`[XTFL_034]`, `[XTFL_045]`–`[XTFL_049]`, TP-NR-XEM-TRUOC-FILE §3.1) quay **trước** hay **sau** khi NGTF deploy (nếu NGTF deploy trước thì dòng đã có tiền tố / icon + tên file, không còn là "hành vi trước NGTF"). Chưa có thứ tự → NGTF chạy độc lập, `[XTFL_048]` không viết lại (§8.3 mục 1, 2).
3. **XS-1 (hard gate) chỉ có case Chờ Q-01** (`[NGTF_007]`, `[NGTF_008]`, `[NGTF_009]`, `[NGTF_024]`, `[NGTF_029]`; Q-01 tổng 14 case ≈ 8 % tổng, 11 % cả Q-02/Q-03). **Đề xuất (chưa chốt): gửi Q-01 ưu tiên** trong đợt gửi BA; trong lúc chờ, XS-1 chỉ chạy được phần quan sát + vế phủ định.
4. **Env mobile** — ~35 case GA-01 (AC-24 / BR-16 / BR-21 chạy trên app Gopany) vs `G003:385` "Web only" / `G003:650` OOS08. Cần xác nhận **app Gopany ở env test có màn danh sách hội thoại Zalo Chat** trước khi lên lịch; nếu không có → ≈ 28 case "Blocked (môi trường)" và AC-24 chưa thực thi (đã ghi ở Entry §5.1, §3.1). Hiện: giữ GA-01 (Mobile = app), thiếu → Blocked.

## 6. Liên kết

- Test cases: **`wiki/qa/test-cases/NR-NGUOI-GUI-TEN-FILE.md`** (file gộp, **167 case** `[NGTF_001]`–`[NGTF_167]`, sau Phase 3 + review loop 0); part gốc (nguồn, ID cũ) ở `wiki/qa/test-cases/_parts-NR-NGUOI-GUI-TEN-FILE/NR-NGUOI-GUI-TEN-FILE-P1.md` … `-P4.md` (§7); **ID-MAP** (ID part → ID file gộp, Q tạm → Q chính thức, bảng dịch nhóm B +2): `wiki/qa/test-cases/_parts-NR-NGUOI-GUI-TEN-FILE/ID-MAP.md`
- Intake: `wiki/qa/intake/INTAKE-NR-NGUOI-GUI-TEN-FILE.md` (bảng ánh xạ mã §2, Q-01…Q-13 §5, GA-01…GA-07 §6, ảnh hưởng chéo §8) — intake ghi `lane: normal`, **không sửa** (plan nâng lane theo Hồng)
- Phân tích /qa-flow cũ (chỉ đọc): `wiki/qa/features/NR-NGUOI-GUI-TEN-FILE/01-requirement-analysis.md`, `02-alignment-summary.md`, `cau-hoi-gui-BA.md`
- Review: `wiki/qa/reviews/REVIEW-NR-NGUOI-GUI-TEN-FILE.md` (loop 0: PASS 91.33; §7 = 5 lệch TP đã đồng bộ ở §3.2, §3.4, §2 / §3.1; §8 = điểm cần Hồng quyết → §5.5)
- Test runs: `wiki/qa/test-runs/NR-NGUOI-GUI-TEN-FILE_*.md` (chưa có — chưa chạy)
- FEAT: không có (brief §1) — không tick §4.4

## 7. Chia part cho writer

> **Kế hoạch ban đầu (bảng dưới giữ nguyên làm lịch sử) — số thực tế + ID file gộp ở §7.1.** Thực tế: **167 case (A 131 / B 36), Chờ 18**.

Tổng ước **≈ 160 case** (khoảng 145–175; intake §9 ước 115–135 + ≈ 25 case do nâng high-risk: 5 charter, 5 a11y, 2 perf, 3 security, ≈ 10 case e2e / hồi quy bổ sung). Chia **4 part** (intake gợi ý 3 part — tăng lên 4 vì high-risk khiến P2 / P3 chạm trần ~55). **Mỗi writer chỉ viết part của mình**; chạm AC thuộc part khác thì chỉ tham chiếu, không viết lại. **A** = nhóm A (requirement), **B** = nhóm B (QA bổ sung).

| Part | Phạm vi BR / AC / vế | Seed cần | Nhóm B dự kiến | Dải ID | Số ước | File part |
| --- | --- | --- | --- | --- | --- | --- |
| **P1** — Người gửi theo nguồn | NR-01 · BR-00 · BR-01 · BR-02 · BR-03 · BR-04 · BR-05 · BR-06 · BR-07 · **AC-01…AC-10** · Q-04 / GA-02 · XS-1, XS-6 | NS-A/B/P/L/V/R/X; ZA, ZB; K1…K4, K7; A-1, A-2, A-7, A-N1, A-N3, B-N3, B-N7; D1–D8, GN-20/21 | Q-06 (đổi tên NS-R, vô hiệu NS-X, tin không có người thực hiện) ~3 · tin dài tách phần ~1 · Admin vs Staff cùng tên ~1 · Q-04 (A-N3, GA-02) ~1 · Q-16 (thành viên đã rời nhóm) ~1 · `Chờ Q-01` ~5 · `Chờ Q-03` ~2 | **`NGTF_001`–`NGTF_070`** (liên tục từ 001) | **≈ 40** (A 33 / B 7) | `wiki/qa/test-cases/_parts-NR-NGUOI-GUI-TEN-FILE/NR-NGUOI-GUI-TEN-FILE-P1.md` |
| **P2** — Nội dung, file, thu hồi / xóa | CR-01 · BR-08 · BR-09 · BR-10 · BR-11 · BR-12 · BR-13 · BR-22 · BR-28 · **AC-11…AC-21** · GA-04, GA-05, GA-07 · XS-2…XS-5 | A-1, A-N1; K1, K3, ZA; F-20, F-29, F-VN, F-EMO, F-SPEC, FN-1, FN-2; `ANH-NG1`, sticker; D9–D18 | Loại tin ĐO & GHI (video, danh thiếp, link, bình chọn, STK, cụm ảnh) ~2 · Q-09 (Đang gửi / thất bại) ~2 · Q-10 (nội dung tin trả lời) ~1 · thu hồi liên tiếp ~1 · tên file ký tự lạ ~2 · `Chờ Q-01` ~5 | **`NGTF_101`–`NGTF_170`** (liên tục từ 101) | **≈ 47** (A 39 / B 8) | `…/_parts-NR-NGUOI-GUI-TEN-FILE/NR-NGUOI-GUI-TEN-FILE-P2.md` |
| **P3** — Hiển thị, rút gọn, thông báo hệ thống | BR-14 · BR-15 · BR-16 · BR-17 · BR-18 · BR-19 · BR-20 · BR-21 · BR-23 · BR-24 · **AC-22…AC-25** · GA-01, GA-03 | NS-A/20/21; ZB, ZC; K5, K6; A-1, A-N1, A-N4, C-N6; GN-19/20/21/40; F-80; NDUNG-DAI; W-WIDE / W-NARROW; MB-AND, MB-IOS | Q-05 (dấu tổ hợp, emoji, khoảng trắng) ~3 · mốc 40 (GN-40) ~1 · `Chờ Q-02` (web < 880 px) ~2 · `Chờ Q-01` (tên Zalo TK ZB / ZC) ~2 · Q-11 nguyên văn thông báo ĐO & GHI | **`NGTF_201`–`NGTF_270`** (liên tục từ 201) | **≈ 38** (A 30 / B 8) | `…/_parts-NR-NGUOI-GUI-TEN-FILE/NR-NGUOI-GUI-TEN-FILE-P3.md` |
| **P4** — Hồi quy, Data Migration, e2e đa client, exploratory / a11y / perf / security | **AC-26** · BR-25 · BR-26 · BR-27 · XS-7, XS-8 · QA bổ sung (hội thoại ẩn G024, TK ngắt kết nối G003 BR10, kết quả tìm kiếm) · security nhẹ · EX-1…EX-5 · a11y ≈ 5 · perf-smoke ≈ 2 | **R-set** (§3.5), **H-set** (§3.4), NS-V, U-ADM, S-MA; F-HTML | Hồi quy: A (AC-26 ≈ 7, Data Migration ≈ 7); B: QA bổ sung ≈ 7 · exploratory 5 · a11y ≈ 5 · perf ≈ 2 · e2e đa client ≈ 2 · `Chờ Q-01` (HIS-3) 1 · Q-14 (HIS-8) ĐO & GHI | **`NGTF_301`–`NGTF_370`** (liên tục từ 301) | **≈ 35** (A 14 / B 21) | `…/_parts-NR-NGUOI-GUI-TEN-FILE/NR-NGUOI-GUI-TEN-FILE-P4.md` |

**Dải ID (kế hoạch ban đầu cho part):** 4 dải không chồng (001–070 / 101–170 / 201–270 / 301–370). Sau Phase 3 orchestrator đã gộp part vào `wiki/qa/test-cases/NR-NGUOI-GUI-TEN-FILE.md`, **đánh số lại liên tục `[NGTF_001]`–`[NGTF_167]`** + ID-MAP (như đợt 1–2). **Từ đây dùng ID file gộp** (§7.1); ID cũ của part chỉ có nghĩa trong file part. Part đặt ở thư mục `wiki/qa/test-cases/_parts-NR-NGUOI-GUI-TEN-FILE/`.

**Ranh giới giữa part (tránh trùng):**
- **P1 ↔ P3:** P1 AC-07 chỉ kiểm **cập nhật tên** khi đặt / đổi / gỡ gợi nhớ (desktop + **1 case** mobile áp lại mốc 20 trên tên mới); P3 AC-24 kiểm **mốc 19 / 20 / 21** với giá trị gợi nhớ / tên **đã có sẵn** (đặt trong Precondition) — không kiểm vòng đặt / đổi / gỡ.
- **P2 ↔ P3:** P2 kiểm **nội dung dòng** (có đúng tiền tố / nhãn / icon / tên file) với tên file ≤ 29 ký tự (vừa dòng); **tên file dài F-80, tràn dòng, một dòng, không tăng chiều cao → P3 (AC-25)**. P2 AC-19 chỉ desktop; mobile + thu hồi → P3 (AC-24 + AC-19, `Nguyễn Thị Kim Phươn…: [Đã thu hồi]`).
- **P2 ↔ P4:** P2 tự gửi rồi thu hồi trong case (W-set); P4 chỉ có tin **lịch sử** (H-set) và R-set chỉ đọc.
- **P3 ↔ P4:** BR-14 / AC-22 ở P3 (A-N4); BR-24 ở P3; AC-26 chỉ P4.
- **BR-19:** P3 (3 case); các part khác **không** lặp kiểm dấu `: `.
- **Chủ đề click dòng file:** không viết (đã có `[XTFL_048]`).

**Phân bổ chi tiết ước lượng (để writer bám, không phải danh sách case):**

- **P1 (≈ 40):** BR-00 + AC-01 + BR-02 phân công + BR-01 đăng nhập khác ≈ 5 · AC-02 ≈ 3 · AC-03 ≈ 2 · AC-04 ≈ 2 · AC-05 ≈ 2 · AC-06 ≈ 3 · AC-07 ≈ 7 (đặt / đổi / gỡ, mobile, đồng bộ từ app Zalo XS-6, hai phiên realtime) · AC-08 ≈ 5 (`Chờ Q-03` ×2, `Chờ Q-01` ×2, không rò chéo ×1) · AC-09 ≈ 3 · AC-10 ≈ 3 · Q-04 / GA-02 ≈ 1 · Q-06 ≈ 3 · tin dài tách ≈ 1.
- **P2 (≈ 47):** AC-11 ≈ 5 · AC-12 ≈ 7 · AC-13 ≈ 3 · AC-14 ≈ 2 · AC-15 ≈ 2 · AC-16 ≈ 2 · AC-17 ≈ 2 · AC-18 ≈ 3 · AC-19 ≈ 3 · AC-20 ≈ 5 · BR-28 (file / ảnh / sticker đã thu hồi) ≈ 4 · BR-12 người thu hồi khác người gửi ≈ 1 · AC-21 ≈ 5 · Q-09 / Q-10 ≈ 3.
- **P3 (≈ 38):** AC-22 ≈ 4 · BR-19 ≈ 3 · BR-18 ≈ 1 · BR-24 ≈ 3 · AC-23 ≈ 4 · AC-24 ≈ 15 (nhân sự 3 · tên Zalo TK 2 · thành viên gợi nhớ 3 · K5 1 · GN-40 1 · nhãn không tính mốc 1 · mốc không áp tên file 1 · Q-05 dấu tổ hợp / emoji / khoảng trắng 3) · AC-25 ≈ 6 · web hẹp `Chờ Q-02` ≈ 2.
- **P4 (≈ 35):** AC-26 ≈ 7 · Data Migration ≈ 7 (HIS-1…HIS-8 gộp theo BR-25 / BR-26 / BR-27) · QA bổ sung ≈ 7 (hội thoại ẩn, TK ngắt kết nối, kết quả tìm kiếm, tên file ký tự đặc biệt ×2, 2 phiên) · EX ≈ 5 · a11y ≈ 5 · perf ≈ 2 · e2e đa client ≈ 2.

**Lưu ý khi giao writer:**

1. **Trace:** dùng đúng mã intake (NR-01, CR-01, BR-00…BR-28, AC-01…AC-26); BR không có AC (BR-00, BR-01, BR-19, BR-22, BR-24…BR-28) → nhóm A, Trace ghi BR; thêm `GA-nn` **sau** BR / AC. Trích nguồn `ZNG:<dòng>`; spec cũ `G003:<dòng>`, `G032:<dòng>`, `G036:<dòng>`, `G008:<dòng>`, `ZXT:<dòng>`, `ZTN:<dòng>`.
2. **Chặn cục bộ, không chặn toàn cục:** chỉ Q-01, Q-03, Q-02 (một vế) → `Chờ Q-nn` cho đúng phần phụ thuộc, Note "KHÔNG tính phủ"; **không** đánh Chờ hàng loạt. Q-05…Q-13 và Q-14…Q-16 không chặn: viết theo GA / giữ hành vi hiện tại, vế chưa có nguồn là **ĐO & GHI** nhóm B. **GA-03: khẳng định** (không ĐO & GHI) nhưng Note ghi nguồn là tiền lệ `ZTN:83`.
3. **Bài học đợt 1–2 (brief §8) — tự kiểm trước khi trả part:**
   - Case nhắc `GA-nn` ở Expected / Note → Trace **phải có** `GA-nn` đó.
   - Vế tài liệu đã khẳng định không được nằm trong ĐO & GHI nhóm B; mỗi case nhóm A có `Evidence:` ở Note; nhóm B có `Ưu tiên` + "Loại: QA bổ sung".
   - **Thứ tự / đếm / kết quả:** Expected tính được từ seed §3.3 – §3.5 (tên + chuỗi dòng cụ thể); không đặt vị trí "My Documents".
   - **Realtime / đồng bộ:** quan sát đồng thời (2 cửa sổ / 2 thiết bị cạnh nhau, quay màn hình có đồng hồ), không chuyển tab tuần tự; chờ tối đa `T_wait` 30 giây (GA-06) rồi ghi thời gian vào Actual.
   - Case có tiền điều kiện state do case khác dựng → **tự dựng + tự khôi phục** (Precondition / Postcondition) — đặc biệt gợi nhớ K2 / K3, NS-R, NS-X, A-N4.
   - Tên người / nhóm / tệp / tài khoản dùng **đúng tên seed §3.2** — không placeholder; mỗi tin test bắt đầu bằng mã case.
   - Dòng tin nhắn là **một dòng** — Expected luôn ghi chuỗi đầy đủ theo §3.3 (kể cả dấu `: ` và khoảng trống).
4. **Mobile (GA-01):** cột Platform ghi "Mobile (app)"; case web < 880 px ghi `Chờ Q-02`; iOS chỉ lặp 2–3 case trọng yếu, ghi rõ thiết bị.
5. **Security** (nhẹ): viết bằng lời, **không payload** (brief §5). F-HTML mô tả "chuỗi có thẻ in đậm", không viết nguyên dạng thẻ script / mã tấn công.
6. **Không độn case:** mỗi case một lý do riêng; case chỉ khác tài khoản thì gộp bằng Data nhiều dòng nếu hợp lý; **không** viết lại case click dòng file (đã có `[XTFL_048]`).
7. **Danh sách cấm brief §5** vẫn áp dụng (không nạp `qa-testcase-mobile`; không đọc file cấm; script tạm ở thư mục con riêng `…/scratchpad/<việc>_NGTF/`).
8. **Không sửa** file feature khác, file wiki dùng chung (MATRIX, HARNESS_BACKLOG, memory), intake, `wiki/qa/features/NR-NGUOI-GUI-TEN-FILE/*`; không git (brief §6).

### 7.1 Số thực tế sau Phase 3 + review loop 0 (ID file gộp — thay cho "số ước" và "dải ID" của bảng trên)

Nguồn: Thống kê của file case + `ID-MAP.md`. Tổng **167 case = A 131 + B 36**; Chờ **18** (Q-01 ×14, Q-02 ×2, Q-03 ×2).

| Part (gốc) | Phạm vi | Số ước | **Thực tế** | A / B | Chờ | ID nhóm A (file gộp) | ID nhóm B (file gộp) |
| --- | --- | ---: | ---: | --- | --- | --- | --- |
| P1 | Người gửi theo nguồn (AC-01…AC-10) | ≈ 40 | **39** | 33 / 6 | 7 (Q-01 ×5: 007, 008, 009, 024, 029; Q-03 ×2: 022, 023) | `[NGTF_001]`–`[NGTF_033]` | `[NGTF_132]`–`[NGTF_137]` |
| P2 | Nội dung, file, thu hồi / xóa (AC-11…AC-21) | ≈ 47 | **52** | 42 / 10 | 5 (Q-01: 037, 043, 050, 052, 065) | `[NGTF_034]`–`[NGTF_075]` | `[NGTF_138]`–`[NGTF_147]` |
| P3 | Hiển thị, rút gọn, thông báo (AC-22…AC-25) | ≈ 38 | **38** | 35 / 3 | 5 (Q-01 ×3: 087, 093, 094; Q-02 ×2: 109, 110) | `[NGTF_076]`–`[NGTF_110]` | `[NGTF_148]`–`[NGTF_150]` |
| P4 | Hồi quy, Data Migration, e2e, exploratory / a11y / perf / security (AC-26, BR-25…27) | ≈ 35 | **36** | 19 / 17 | 1 (Q-01: 121) | `[NGTF_111]`–`[NGTF_129]` | `[NGTF_151]`–`[NGTF_167]` |
| **Mới sau review (SF-4)** | AC-09 / AC-10 Edge | — | **2** | 2 / 0 | 0 | **`[NGTF_130]`** (AC-09 — thành viên trả lời **tin ảnh**), **`[NGTF_131]`** (AC-10 — nhân sự chuyển tiếp **tin file** F-29), cuối nhóm A | — |
| **Tổng** | | ≈ 160 | **167** | **131 / 36** | **18** | `[NGTF_001]`–`[NGTF_131]` | `[NGTF_132]`–`[NGTF_167]` |

- **Nhóm B dịch +2** sau review: nhóm B hiện là `[NGTF_132]`–`[NGTF_167]` (lúc gộp là `[NGTF_130]`–`[NGTF_165]`) — bảng dịch đầy đủ ở `ID-MAP.md` mục "Bảng dịch ID nhóm B (+2)"; mọi ID trong TP này đã theo bản **sau** dịch.
- **Q tạm → chính thức:** Q-17 `[NGTF_021]`, Q-18 `[NGTF_146]`, `[NGTF_147]`, Q-19 `[NGTF_049]`, Q-20 `[NGTF_148]`, Q-21 `[NGTF_152]`, `[NGTF_153]` (§8.1).
- Nhóm B theo loại: Q-06 `[NGTF_132]`–`[NGTF_134]` · Q-16 `[NGTF_137]` · Q-04 `[NGTF_136]` · loại tin Q-08 `[NGTF_138]`, `[NGTF_139]` · Q-09 `[NGTF_140]`, `[NGTF_141]` · Q-10 `[NGTF_142]` · thu hồi biên `[NGTF_143]`, `[NGTF_144]` · Q-14 `[NGTF_145]` · Q-18 `[NGTF_146]`, `[NGTF_147]` · Q-20 `[NGTF_148]` · Q-05 `[NGTF_149]`, `[NGTF_150]` · QA bổ sung `[NGTF_151]`–`[NGTF_155]` · charter EX-1…EX-5 `[NGTF_156]`–`[NGTF_160]` · a11y `[NGTF_161]`–`[NGTF_165]` · perf `[NGTF_166]`, `[NGTF_167]`.

### 7.2 Lệch nhóm / phạm vi so với bảng §7 đã **giữ** khi gộp (quyết định ở part)

1. **Admin vs Staff cùng tên** `[NGTF_003]` → nhóm **A** (theo BR-02 `ZNG:60`), TP xếp B.
2. **XS-7** `[NGTF_128]`, `[NGTF_129]` → nhóm **A** (TP xếp B).
3. **HIS-8** `[NGTF_125]` → nhóm **A khẳng định** theo `ZNG:125` (TP ghi ĐO & GHI); HIS-3 tách `[NGTF_120]` (khẳng định, BR-27) + `[NGTF_121]` (Chờ Q-01).
4. **Case Chờ Q-01 / Q-02 của AC-23 / AC-24 ở nhóm A** (`[NGTF_087]`, `[NGTF_093]`, `[NGTF_094]` Chờ Q-01; `[NGTF_109]`, `[NGTF_110]` Chờ Q-02) — cột "Nhóm B dự kiến" của bảng §7 liệt kê các vế `Chờ Q-01` / `Chờ Q-02` của P3; file case đặt chúng ở nhóm **A** (vế của AC-23 / AC-24) + `Chờ`, KHÔNG tính phủ.
5. **AC-26 thêm lọc "Cá nhân" (Z05)** `[NGTF_114]` — phụ thuộc Z05 đã deploy (`ZBL:46`, `:54`).
6. Thêm ngoài TP: `[NGTF_051]`, `[NGTF_053]` (AC-15 / AC-16: so tiền tố trước / sau thu hồi, vế không phụ thuộc Q-01) và `[NGTF_075]` (mobile BR-28).
7. P2 = 52 (> ước 47): ngoài 3 case ở mục 6, nhóm B thêm Q-14 `[NGTF_145]` + 2 tên file biên `[NGTF_146]`, `[NGTF_147]` (Q-18).

### 7.3 Đồng bộ TP với review §7 (5 lệch)

| # | Lệch (review §7) | Xử lý trong TP |
| --- | --- | --- |
| 1 | "≈ 35 case dùng app Zalo" (§2, §3.1) — thực tế 101 → nay **104 / 167** | Sửa §2, §3.1; chia lô theo tài khoản + D1 / D2 / D3 ở §3.6 |
| 2 | F-EMO: app Zalo tự chuyển `.png` thành tin ảnh | §3.2 bảng tên file: ghi lưu ý + phương án thay F-EMO-D `.docx`; `[NGTF_041]` bước 5 "dữ liệu chưa đạt" |
| 3 | G032 BR07: gợi nhớ ≤ 40 ký tự **và thu gọn khoảng trắng liên tiếp khi lưu** (G032:141) | §3.2 bảng gợi nhớ: thêm quy tắc + GN-21-KT "Chị␣␣Linh Kế Toán 0005" (22 → lưu 21) cho `[NGTF_150]` |
| 4 | "Chưa ai mở bộ H" mâu thuẫn HIS-2 do NS-A gửi | §3.4: trạng thái đọc theo NS-A, lấy từ BL-0, HIS-2 đã mở khi gửi |
| 5 | BL-0 phiên bản mobile chưa có | §3.4 (BL-0 web + mobile), §3.1 (Mobile), §5.1 (Entry) |

## 8. Q, GA và ảnh hưởng chéo

### 8.1 Danh sách Q (Q-01…Q-13 từ intake — giữ mã; Q-14…Q-16 mới của planner)

**Chặn cục bộ (case viết đủ bước / dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ"):**

| Q | Nội dung rút gọn | Part | Case Chờ ước |
| --- | --- | --- | --- |
| **Q-01** | "Tên Zalo của tài khoản gửi" lấy từ trường nào (BR-03 "kế thừa nguồn tên trong chi tiết hội thoại" vs G003:458 tin từ điện thoại không hiện tên) — `ZNG:61`, `:96` | P1, P2, P3, P4 | **14 thực tế** (AC-03, 04, 08[2], 15, 16; AC-11 / AC-12 nguồn app Zalo; AC-20 nguồn app Zalo; AC-23 / AC-24 tên Zalo ZB / ZC; HIS-3): `[NGTF_007]`, `[NGTF_008]`, `[NGTF_009]`, `[NGTF_024]`, `[NGTF_029]`, `[NGTF_037]`, `[NGTF_043]`, `[NGTF_050]`, `[NGTF_052]`, `[NGTF_065]`, `[NGTF_087]`, `[NGTF_093]`, `[NGTF_094]`, `[NGTF_121]` (ước ban đầu ≈ 12). **AC-17 không Chờ** (tiền tố là tên nhân sự) — tinh chỉnh so với intake §5 |
| **Q-02** | "Mobile" là app hay web hẹp (G003 Web only) — xử trục nền tảng bằng **GA-01**; chỉ case web < 880 px | P3 | **2** (`[NGTF_109]`, `[NGTF_110]`) |
| **Q-03** | AC-08[1] tên gợi nhớ khác nhau theo TK vs G032 dùng chung workspace — `ZNG:63`, `:101` | P1 | **2** (`[NGTF_022]`, `[NGTF_023]`; ước ban đầu ≈ 3) |

**Không chặn:** Q-04 (hai TK liên kết cùng nhóm → GA-02) · Q-05 (cách đếm 20 ký tự → GA-03) · Q-06 (nhân sự đổi tên / vô hiệu / tin không có người thực hiện — ĐO & GHI) · Q-07 (design icon → GA-04) · Q-08 (nhãn hiện tại từng loại tin → GA-05) · Q-09 (Đang gửi / Gửi thất bại — ĐO & GHI) · Q-10 (nội dung tin trả lời) · Q-11 (nguyên văn thông báo hệ thống) · Q-12 (cơ chế / thời gian đồng bộ → GA-06) · Q-13 (mã / version / design).

**Q mới của planner (không chặn; gửi BA / Dev cùng đợt; chưa có trong intake — không sửa intake):**

| Q | Câu hỏi | Căn cứ | Xử lý tạm |
| --- | --- | --- | --- |
| **Q-14** | **"Đã xóa" trên dòng tin nhắn** được tạo bởi thao tác nào, ở nguồn nào? G003 chỉ cho "Thu hồi" / "Xóa chỉ phía tôi" với tin **mình gửi từ web Gopany** (staff thu hồi tin gửi từ điện thoại — G003:187). AC-20 liệt kê cả tin khách / thành viên / gửi từ app Zalo. Và "Xóa chỉ phía tôi" có hiển thị `[Đã xóa]` cho **nhân sự khác** không (BR-12 "mọi nhân sự có quyền xem")? | `ZNG:113`, `ZNG:70`; `G003:183`, `:185`, `:187` | Case AC-20 dựng bằng thao tác khả dụng + Dev tạo (Q-DEV 3); nguồn không dựng được → "dữ liệu chưa đạt" / Blocked, **Expected giữ nguyên** |
| **Q-15** | **"Tên nhân sự"** (BR-02) là trường nào — họ tên hồ sơ, tên hiển thị, hay tên đăng nhập? ("kế thừa quy tắc tên đang dùng trong chi tiết hội thoại" — chưa có spec) | `ZNG:60` | Seed đặt họ tên hồ sơ = tên hiển thị trong chi tiết hội thoại để Expected không phụ thuộc |
| **Q-16** | Thành viên nhóm **đã rời / bị xóa khỏi nhóm** sau khi gửi: tiền tố là tên hiện hành, tên lúc gửi, hay giá trị khác? (BR-05, BR-26 "tên hiện hành") | `ZNG:63`, `ZNG:127` | 1 case nhóm B ĐO & GHI: `[NGTF_137]`, không chặn |

**Q mới phát sinh ở Phase 3 (18/12) — Q-17…Q-21** (mã tạm của part → mã chính thức ở `ID-MAP.md`; đã thêm vào cuối intake, mục "Q bổ sung từ Phase 3"; **không chặn**, không có trong plan đầu):

| Q | Câu hỏi | Căn cứ | Case (ID file gộp) | Xử lý |
| --- | --- | --- | --- | --- |
| **Q-17** | Tên gợi nhớ đặt / đổi trên **app Zalo** về Gopany **lúc nào** — chỉ khi bấm "Đồng bộ ngay" hay có đồng bộ nền định kỳ? (BR-06 chỉ ghi "kế thừa cơ chế và thời điểm đồng bộ hiện tại"; Q-12 chỉ hỏi tin / trạng thái thu hồi) | `ZNG:64`; `G006:45`, `:345` (OOS04 chưa có webhook realtime) | `[NGTF_021]` (XS-6) | Trước "Đồng bộ ngay" chỉ ghi Actual; khẳng định chỉ **sau** "Đồng bộ ngay" |
| **Q-18** | Tên file có khoảng trắng đầu / cuối / liền nhau, chỉ có đuôi (`.pdf`) hoặc không có đuôi: hiển thị nguyên văn hay chuẩn hóa? Tên chỉ có đuôi là "có tên" (icon + `.pdf`) hay `[Tệp]`? (mở rộng Q-07) | `ZNG:67`, `:68`, `:85` | `[NGTF_146]`, `[NGTF_147]` (nhóm B) | ĐO & GHI |
| **Q-19** | Theo logic hiện tại, nhân sự có được **thu hồi tin do nhân sự khác** gửi qua Gopany không (`G003:183` "mình gửi từ web Gopany" — "mình" là nhân sự hay tài khoản Zalo)? | `ZNG:70`; `G003:183` | `[NGTF_049]` | Cách dựng: nếu không được thì người thu hồi là U-ADM; gửi Dev / BA |
| **Q-20** | **Rời nhóm trong im lặng:** phía tài khoản liên kết là **trưởng nhóm** có nhận thông báo không; dòng tin nhắn có chuyển sang thông báo không? (TP §4 ghi "dòng không đổi" theo G008:185 / :192 nhưng G008:185 nói rời im lặng "chỉ trưởng / phó nhóm biết") | `ZNG:72`, `:115`; `G008:185`, `:192` | `[NGTF_148]` (nhóm B); §4 AC-22 | ĐO & GHI; gửi BA cùng Q-11 |
| **Q-21** | Quy tắc dòng tin nhắn mới có áp cho nơi hiển thị dòng **ngoài danh sách chính** không: dòng trong **kết quả tìm kiếm**, hội thoại của **tài khoản Ngắt kết nối**? (tài liệu chỉ nói "danh sách hội thoại") | `ZNG:17`, `:81` | `[NGTF_152]`, `[NGTF_153]` (nhóm B) | ĐO & GHI |

**Tổng sau Phase 3 (18/12): 21 Q** (Q-01…Q-13 intake · Q-14…Q-16 plan · Q-17…Q-21 Phase 3) — chặn cục bộ **Q-01, Q-03, Q-02 (một vế)**; không chặn 18; **0 chặn toàn cục**. BA chưa trả lời câu nào (Q-01…Q-13 nằm ở `cau-hoi-gui-BA.md` cột "BA trả lời" còn trống).

### 8.2 GA

- **GA-01…GA-07 (intake §6): đã duyệt 17/12** (brief §7 mục 2) — dùng làm căn cứ Expected, ghi `GA-nn` ở Trace.
- **GA mới: KHÔNG có.** Các điểm planner cân nhắc đều xử lý bằng seed / Q (Q-14, Q-15, Q-16) hoặc đã nằm trong GA-01…GA-07, nên không đề xuất GA thêm. *(Nếu sau này cần: đánh "ĐỀ XUẤT — CHƯA DUYỆT", không dùng làm căn cứ Expected.)*

### 8.3 Ảnh hưởng chéo (brief §3) — CHỈ BÁO, không sửa file khác

Đã đọc lại intake §8 + grep bổ sung `wiki/qa/test-cases/` (trừ danh sách cấm). Kết quả đối chiếu:

| # | Tài liệu / case | Vị trí | Quan hệ với NGTF | Kết luận / đề xuất |
| --- | --- | --- | --- | --- |
| 1 | **`[XTFL_048]`** — `wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md:90` (Z11, đã review) | Precondition ghi "dòng tin nhắn trên danh sách hội thoại hiển thị F1.pdf", Expected 3 "mở hội thoại theo logic hiện tại" | Sau NGTF dòng có **tiền tố người gửi + icon + tên file** | **Không bị lật** (vẫn đúng); mô tả Precondition có thể cập nhật thêm "icon + tiền tố". **Trùng chủ đề "click dòng file không mở / không tải"** → NGTF **không viết lại** (§1) |
| 2 | `TP-NR-XEM-TRUOC-FILE` §3.1 | "Baseline giữ hành vi hiện tại" — video baseline cho `[XTFL_032]–[XTFL_034]`, `[XTFL_045]–[XTFL_049]` gồm "**dòng danh sách**" | Nếu NGTF deploy **trước** khi quay baseline, baseline "dòng danh sách" của XTFL không còn là hành vi trước NGTF (đã có tiền tố / tên file) | **CẦN Hồng quyết (CHƯA CHỐT)** — chi tiết §5.5 mục 2: baseline "dòng danh sách" của XTFL quay **trước** hay **sau** NGTF; thứ tự triển khai NGTF ↔ XTFL ↔ DLGT |
| 3 | `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md:64` `[DTNH_26]`, `:67`, `:69`, `:72`, `:73`, `:84` | Quan sát "dòng K…" trong danh sách sau đặt / đổi / gỡ gợi nhớ | DTNH kiểm **tên hội thoại cá nhân**; NGTF thêm vị trí hiển thị tên gợi nhớ ở **tiền tố nhóm** (BR-06, AC-07) | Không lật; hai feature kiểm hai vị trí khác nhau (tên hội thoại vs tiền tố trong dòng tin nhắn nhóm) |
| 4 | `wiki/qa/test-cases/CR-CUM-ANH.md` | `[CUMA_34]`, `[CUMA_35]` (H-OLD, tin trước deploy) | Mẫu dựng **bộ lịch sử trước deploy** — NGTF bộ H dùng cùng nguyên tắc; cụm ảnh là loại tin mới | Không lật. **Q-08 mở rộng**: nhãn dòng tin nhắn cho **cụm ảnh** chưa có nguồn → NGTF ĐO & GHI |
| 5 | `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md` (Z05) | Case "tin cuối" = **mốc thời gian** seed; bộ lọc "Cá nhân" | Không case nào khẳng định **nội dung chuỗi dòng tin nhắn** | Không lật. NGTF thêm 1 case hồi quy AC-26 chạy trên bộ lọc "Cá nhân" (chỉ khi Z05 đã triển khai) |
| 6 | `NR-DA-XEM-TIN-GUI.md` (DXTG), `NR-TIM-NHOM-CHUNG.md` (TNCH), `CR-THONG-BAO-CHAT.md` (TBCH) | grep "dòng tin nhắn / danh sách hội thoại / tin cuối" | Chỉ dùng "danh sách hội thoại" như **vị trí thao tác**; "tin cuối" = avatar đã xem dưới tin cuối trong khung chat / digest thông báo | **Đóng điểm "chưa kiểm sâu" ở intake §8 mục 12**: không có case nào khẳng định chuỗi dòng tin nhắn trên danh sách → không lật. (Chưa mở đọc từng case; kết luận theo grep ngữ cảnh) |
| 7 | **Z01 responsive** `tailieu/outline-2026-12-17/[CR] … responsive….md` | `ZRP:92` (xem trước: truncate `…` cuối, một dòng, không che giờ / badge), `ZRP:119` BR-15, `ZRP:83`, `:98` (mốc 880 px) | Chủ đề truncate trùng; ZRP không nhắc mốc 20 ký tự | Không lật. **Z01 chưa viết case (đợt 3)** — khuyến nghị writer RPHT **không** kiểm tiền tố / mốc 20 / tên file (thuộc NGTF), NGTF không kiểm mốc 880 px |
| 8 | **Z07 phó nhóm** (đợt 3, chưa viết) | Có thể thêm thông báo hệ thống trên danh sách (bổ nhiệm phó nhóm) | BR-14 / AC-22 "thông báo kế thừa, không tiền tố / nhãn" | **Kiểm khi viết Z07:** nếu có thông báo hệ thống mới thì AC-22 NGTF áp dụng; chưa đọc tài liệu Z07 nên chưa kết luận |
| 9 | `G003 - Chat.md` | `:183` (Thu hồi / Xóa chỉ phía tôi cho tin **mình gửi từ web**), `:185`, `:187` (Staff thu hồi tin từ điện thoại → hiện tên Staff đã thu hồi), `:458`, `:255` (tin từ điện thoại không hiện tên), `:385`, `:650` (Web only, OOS08), `:84` (tách tin > 1.000 ký tự), `:333-335` (Đang gửi / thất bại) | Nguồn của Q-01, Q-02, Q-14; xác nhận nhãn + giữ nội dung khớp BR-11 | **Vênh chưa giải quyết** (Q-01, Q-02, Q-14). G003 không có spec dòng tin nhắn hiện tại |
| 10 | `G032 - Đổi tên gợi nhớ (1).md` (bản hiệu lực) | `:135`, `:136`, `:142`, `:143`, `:148`, `:33`; BR07 (tối đa 40 ký tự — GN-40) | Q-03; BR-06 cập nhật realtime | Vênh AC-08[1] (Q-03) |
| 11 | `wiki/qa/features/G036/04-testcases.md:103`, `:187` | Trích dẫn `[Hình ảnh]`, ghim ảnh (thanh ghim / khung chat) | Không động tới dòng tin nhắn danh sách | Không bị ảnh hưởng. Vênh nhãn `[Nhãn dán]` / `[Tập tin]` (G036:234) vs `[Sticker]` / `[Tệp]` → Q-08 |
| 12 | `CR-004`, `CR-LICH-SU-NHOM`, `G026`, `G033`, `NR-THONG-TIN-TK-NHOM-CHUNG` (brief §3) | CR-004 (tách tin dài, ngưỡng có thể đổi) | Ngưỡng tách tin dài ảnh hưởng case "tin dài tách phần" của P1 | Dùng nội dung ≥ 2.500 ký tự để không phụ thuộc ngưỡng; không case nào lật |

## Lịch sử

- 18/12/2026 **đồng bộ TP sau Phase 3 + review loop 0** (qa-test-planner, run OUTLINE-1712 đợt 3; không sửa case / review / intake): file case 167 case (A 131 / B 36), Chờ 18 (Q-01 ×14, Q-02 ×2, Q-03 ×2), review PASS 91.33. **12 mục báo cáo gộp:** (1) gợi nhớ K3 đổi "Chị Linh Kế Toán" → **GN-K3 "Anh Toàn Kho Vận" (16)** vì trùng K2 trong A-N1 (case ảnh hưởng `[NGTF_016]`, `[NGTF_017]`, `[NGTF_018]`, Quy ước 3); (2) Entry K3 trong Danh bạ ZA, K4 bạn Zalo của ZA; (3) §3.2 dữ liệu tự đặt: gợi nhớ K4 "Chị Trâm Sỉ Lẻ" (ZA) / "Chị Trâm Đại Lý" (ZB), nhóm "Nhóm Thử Rời Nhóm NGTF"; (4) §3.4 / §3.6 Đợt 0 baseline BL-0 (BR-24) + trạng thái đọc HIS-1 / HIS-2 theo NS-A; (5) §3.1 phiên S-20, S-21, S-R, S-X; (6) A-N4 dựng bằng popup "Tạo nhóm chat" (G008), ZA trưởng nhóm, giải tán cuối case; (7) §3.5 badge theo từng người (G029:90 BR01); (8) §7.1 / §5.2 số thực từng part + tổng 167, Chờ 18, trỏ ID-MAP; (9) §7.2 lệch nhóm đã giữ; (10) §8.1 thêm Q-17…Q-21, §4 AC-22 rời im lặng → Q-20; (11) §3.1 Q-DEV 3 cách đưa tin gửi từ app Zalo sang "Đã xóa" (G003:458); (12) §3.6 case gửi vào B-N7 / B-N3 chạy sau khi đọc R-set. **5 mục review §7:** số case dùng app Zalo 104 / 167, F-EMO (.png → ảnh; phương án F-EMO-D), G032 BR07 (thu gọn khoảng trắng), "chưa ai mở HIS" (HIS-2), BL-0 mobile. **Từ báo cáo sửa:** §4 / §4.1 / §7.1 thêm `[NGTF_130]` (AC-09 trả lời tin ảnh), `[NGTF_131]` (AC-10 chuyển tiếp tin file), dải ID nhóm B +2; §3.6 chia lô theo tài khoản + D1 / D2 / D3 và `[NGTF_024]`, `[NGTF_156]`, `[NGTF_166]` cần 2 thiết bị đồng thời; GN-21-KT "Chị␣␣Linh Kế Toán 0005" (22 ký tự, lưu GN-21) cho `[NGTF_150]`; Entry điện thoại K3 có F-29 (`[NGTF_131]`), sticker từ khung soạn tin (`[NGTF_036]`, G003:492). **§5.5 mới:** ĐÃ CHỐT tách khỏi CẦN Hồng quyết (chưa chốt): HIS-9, baseline XTFL + thứ tự triển khai NGTF / XTFL / DLGT, XS-1 chỉ có case Chờ Q-01 (đề xuất gửi Q-01 ưu tiên), env mobile (~35 case GA-01 vs G003:385 "Web only").
- 18/12/2026 tạo plan (Phase 2, qa-test-planner, run OUTLINE-1712 đợt 3). Lane `high-risk` (Hồng nâng 17/12; hard gate `cross-service-e2e`), duyệt GA-01…GA-07, **không có GA mới**; chia **4 part** (dải ID 001–070 / 101–170 / 201–270 / 301–370; ≈ 160 case: P1 ≈ 40, P2 ≈ 47, P3 ≈ 38, P4 ≈ 35); seed có tên (10 nhân sự, 3 TK Zalo ZA/ZB/ZC, 7 khách K1…K7, nhóm A-N1/A-N3/A-N4/B-N7/C-N6, bộ H 9 hội thoại lịch sử, bộ R 6 hội thoại chỉ đọc, tên gợi nhớ GN-19/20/21/40, tên file F-20…F-HTML, FN-1/2) + bảng đáp án chuỗi dòng §3.3 (kể cả rút gọn mobile 20 ký tự) + bản đồ AC → dữ liệu §4; 8 chuỗi cross-service e2e; 5 charter exploratory; Q mới Q-14, Q-15, Q-16 (không chặn); ảnh hưởng chéo (XTFL_048, baseline XTFL, Z01, Z07). Intake không đổi.
