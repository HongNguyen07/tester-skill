---
featureId: APP-004
caseCode: GNLK
title: "[APP-004] Ghi nhận link giới thiệu (referral link tracking & attribution)"
sourceDoc: "tailieu/outline-2026-12-24/[APP-004] Ghi nhận link giới thiệu.md (Outline v1.2 22/12/2026, Status Chờ dev, BA thanhnt, Priority P1; updatedAt 2026-12-23T08:42Z; tải 24/12/2026; đọc đủ 610 dòng, trích P004:<dòng>; 14 ảnh tailieu/outline-2026-12-24/anh/APP004-nn-dongNNN.png đã xem đủ)"
referenceDoc: "tailieu/outline-2026-12-24/[ADM-010] Thời gian ghi nhận link.md (A010:, chỉ đọc, KHÔNG viết case) · tailieu/outline-2026-12-24/[APP-002] Thanh toán lần đầu.md (P002:, v1.8 Draft, chỉ đọc, KHÔNG viết case) · wiki/qa/features/ADM/_src/01,02,05,07 (DOCnn:, bản 12/12, không có dòng nào về giới thiệu)"
uiReference: "Trang đăng ký (DK-01…DK-04) + màn Giới thiệu bạn bè (GT-01…GT-05) + 3 sơ đồ (ảnh 01, 02, 03/04/05). Chưa có Figma (P004:40)"
createdBy: QA (qa-intake-classifier)
createdAt: 2026-12-24
phase: "1 — intake & classification (CHƯA có plan / case)"
status: high-risk-confirmed
lane: high-risk
---

# INTAKE — APP-004 (GNLK) Ghi nhận link giới thiệu

> Phase 1 (qa-intake-classifier). Run OUTLINE-2412 (`wiki/qa/features/OUTLINE-2412/_brief-orchestrator.md`, áp §3, §4, §5, §6, §8 của `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` + §3 `wiki/qa/features/ADM/_brief-orchestrator.md` + HB-079…HB-081).
> **Trích dẫn:** `P004:<dòng>` = file nguồn feature. `A010:` = ADM-010. `P002:` = APP-002 v1.8 Outline. `P2:` (trong `wiki/qa/features/APP-002/`) = APP-002 **v1.6 local** — số dòng lệch ≈ +16 so với v1.8. `Case <file>:<dòng>` = `wiki/qa/test-cases/`.
> **Config inline:** không FEAT spine; QA black-box; automation chưa cấu hình → chỉ design (Phase 1–3, 8–10). Không nạp `qa-testcase-mobile`. Case bảo mật mô tả bằng lời.
> **Ghi chú tuân thủ §5 CẤM:** hai lệnh grep thống kê thư mục `wiki/qa/test-cases/` có quét kèm vài file trong danh sách CẤM (chỉ nhận tên file / số đếm, KHÔNG mở, KHÔNG dùng nội dung).

## 1. Nguồn và AC-source (B1)

- **AC-source = P004 mục 11** (P004:423-476): 38 tiêu chí `- [ ]` dạng "điều kiện → kết quả", **không đánh số** → intake gán **AC-01…AC-38** theo thứ tự xuất hiện (§2.3). Có Quy tắc 01…18 (P004:247-264), Ngoại lệ (P004:229-236), Luồng chính/phụ (P004:115-170, :209-220), bảng trạng thái (P004:275-278), UI 10C/10D/10E/10H/10I. **Không `blocked-no-ac`.**
- **Bản chất:** tính năng web (trang đăng ký công khai + màn Giới thiệu bạn bè) có logic nền theo thời gian: ghi lượt bấm → nhớ trên trình duyệt trong N × 24 giờ (N = 0…180, đặt ở ADM-010) → gắn người giới thiệu khi **tạo xong** tài khoản → xét **quyền lợi** (tách khỏi **ghi vết**, v1.2) → số liệu Lượt mở link / Chờ đăng ký / Đã đăng ký (Qua link · Quay lại sau · Nhập mã) + hạn chiến dịch.
- **Bản duy nhất:** bản Outline 24/12 là bản duy nhất (brief §1); câu trả lời CH-APP-035…060 và `Nguồn/2026-12-22 …` mà APP-004 dẫn **không có ở local** → không bịa; thiếu thì thành Q.
- Đọc theo ADM brief §3: mục 8D, 9 = N/A (P004:42, :337, :344) → không có contract; **không toast khi thành công** (P004:260, :386, :390); ⏳ CH-APP-044/045/046 viết theo chữ đặc tả, phần phụ thuộc → Q / nhóm B, **không chặn toàn cục** (P004:516-518).
- Changelog (P004:16-20) chỉ để hiểu; căn cứ là thân tài liệu.

### In scope
Ghi lượt bấm khi mở link; trang đăng ký (banner, ô mã tự điền/khóa/trống); nhớ lượt bấm trên trình duyệt (đóng/mở lại, qua Google/Apple/OTP); N = 0; "lần bấm sau cùng"; điều kiện gắn (ghi vết) + nguồn đăng ký; quyền lợi (xét một lần lúc tạo xong); máy tự động; người giới thiệu bị khóa; chỉ tài khoản mới; không ghi được lượt bấm; Luồng phụ 02 Giới thiệu bạn bè (hạn chiến dịch, 5 thẻ, tooltip, lỗi Thử lại); phạm vi dữ liệu; việc hệ thống tự chạy (Job Hết hiệu lực).

### Out of scope (P004:481-494, :256, :234) — KHÔNG viết case khẳng định
Hoa hồng (tỷ lệ/xác nhận/chi trả), chống tự giới thiệu, thưởng lượt reset Goni & điều kiện "Hợp lệ", giảm giá giới thiệu khi thanh toán (APP-002), nhập mã tay **sau** khi đã tạo tài khoản (7 ngày), đặt Thời gian ghi nhận link ở Admin (`ADM-010`: Quy tắc 10, Ngoại lệ 06–10, TB-01…03, Luồng phụ 01 chỉ là con trỏ), tạm dừng/bật lại chiến dịch, báo cáo admin, link mở app di động, các ô khác của chiến dịch, bảng "Bạn bè đã mời". Chỉ dùng ADM-010 để **dựng tiền điều kiện** (brief §1).

## 2. Trục truy vết

Tài liệu không đánh mã AC → **intake gán AC-01…AC-38**; Quy tắc / Ngoại lệ / mã bước / TB giữ nguyên mã đặc tả. Intake gán thêm mã phụ cho bảng trạng thái (TT), UI (UI/PQ/KL), hiệu năng (HN), triển khai (TK), điều kiện (PRE/POST), quan hệ (QH). **Tổng mã truy vết chính = 128** (18 QT + 7 NL + 38 AC + 28 bước + 4 TT + 9 UI + 3 PQ + 11 KL + 1 ô 10C + 1 mục 10I + 3 HN + 5 TK) + 12 mã phụ (PRE 4, POST 3, QH 5). **Không có TB-xx trong APP-004** (TB-01…03 thuộc ADM-010; APP-004 "không có thông báo nổi" P004:390, **không có thông báo đẩy** P004:418 → case đối chứng "không toast / không báo").

### 2.1 Quy tắc 01…18 (P004:247-264)

| Mã | Nội dung rút gọn | Dòng |
|---|---|---|
| QT-01 | Ghi lượt bấm: chưa đăng nhập + mã đúng + người GT không bị khóa + không phải máy tự động → ghi (mã, người GT, chiến dịch, thời điểm, hạn, trình duyệt, lần mở) + mở trang có banner & mã tự điền; chiến dịch tắt/hết hạn vẫn ghi | :247 |
| QT-02 | Hạn = thời điểm bấm + N × 24 giờ; N lấy từ chiến dịch áp cho người GT **ngay lúc bấm**; không theo ngày kết thúc chiến dịch; ví dụ N=7, 01/12 10:00 → 08/12 10:00 | :248 |
| QT-03 | Chiến dịch áp: đối tác (thành viên) → mặc định đang chạy → "chiến dịch cuối cùng người đó thuộc về" (chỉ lấy N + ghi vết); không có chiến dịch chạy thì không có link/mã chia sẻ nhưng link cũ vẫn ghi | :249 |
| QT-04 | Nhớ lượt bấm mới nhất tới hết hạn (đóng trình duyệt/tắt máy vẫn còn); ghi **trước** khi sang Google/Apple/OTP; mở lại trang đăng ký không qua link → không banner, ô mã trống nhưng vẫn gắn; **N = 0**: chỉ giữ trong lần mở từ link | :250 |
| QT-05 | Lần bấm sau cùng thay lượt cũ (hạn tính lại, cũ → Bị thay thế; Chờ đăng ký cũ −1, mới +1; cùng người không đổi); link không ghi được (QT-07, QT-17) không thay | :251 |
| QT-06 | Điều kiện gắn lúc tạo xong: (1) N≥1 trước hạn / N=0 còn trong lần mở từ link, (2) mã còn đúng, (3) người GT không khóa; chiến dịch tắt/hết hạn **không** cản gắn; thiếu → tạo TK, không gắn, không báo | :252 |
| QT-07 | Link không hợp lệ (mã sai/người GT khóa): ô mã trống + ẩn banner, không ghi, không cộng Lượt mở, không báo lỗi; lượt đang giữ giữ nguyên | :253 |
| QT-08 | Ô Mã giới thiệu: từ link → tự điền, khóa, "không sửa, xoá được" (**mâu thuẫn 10H, xem M-01**); lần khác → trống gõ được; tự nhập mã khác → gắn theo mã tự nhập (Nhập mã), lượt đang giữ → Bị thay thế; nhập đúng mã lượt → gắn theo lượt; mã tự nhập không áp N | :254 |
| QT-09 | Chỉ tài khoản mới: đã có tài khoản mở link/đăng ký → không ghi, không gắn | :255 |
| QT-10 | N của chiến dịch 0–180 bắt buộc (đặt theo ADM-010 Quy tắc 01) — chỉ đọc ở đây | :256 |
| QT-11 | Lượt mở link +1 mỗi lượt bấm được ghi, mở lại cộng nhiều lần, không lọc trùng; không ghi thì không cộng | :257 |
| QT-12 | Chờ đăng ký = số **trình duyệt** giữ lượt **Còn hạn**; Đã gắn / Hết hiệu lực / Bị thay thế / N=0 không đếm; ước tính theo trình duyệt (xoá dữ liệu / đóng ẩn danh vẫn đếm tới hết hạn) | :258 |
| QT-13 | Hạn chiến dịch ở Giới thiệu bạn bè: "Đang diễn ra · Kết thúc dd/mm/yyyy" / "… · Không giới hạn" / "Đã kết thúc dd/mm/yyyy" (ngày tắt hoặc ngày kết thúc, "ngày nào tới trước"), giờ VN, số liệu vẫn hiện | :259 |
| QT-14 | Gắn thành công không toast | :260 |
| QT-15 | Quyền lợi (hoa hồng, thưởng reset, giảm giá APP-002) khi lúc tạo xong: (1) chiến dịch của lượt bấm còn chạy, (2) người GT vẫn thuộc chiến dịch đó; không đủ → vẫn gắn để theo dõi; chiến dịch tắt rồi thay mới → lượt cũ không quyền lợi; mã tự nhập → quyền lợi theo cơ chế hiện có | :261 |
| QT-16 | Nguồn đăng ký: Qua link (cùng lần mở, kể cả đi Google/Apple/OTP) · Quay lại sau (lần mở khác) · Nhập mã; Đã đăng ký = tổng 3 nguồn + TK gắn trước bản sửa (không nguồn) | :262 |
| QT-17 | Máy tự động (bot, trình tạo ảnh xem trước…) không ghi, không cộng Lượt mở, Chờ đăng ký; ⏳ cách nhận biết do dev (CH-APP-044) | :263 |
| QT-18 | Không ghi được lượt bấm: vẫn mở trang có banner + mã cho lần này; tạo xong trong lần này → gắn theo mã trên link "như mã tự nhập"; rời trang không nhớ | :264 |

### 2.2 Ngoại lệ (P004:229-236) và mã bước

| Mã | Nội dung | Dòng |
|---|---|---|
| NL-01 (bước 2c) | Mã sai / người GT khóa → không banner, ô trống, không báo lỗi; lượt đang giữ giữ nguyên | :229 |
| NL-02 (2d) | Không ghi được lượt bấm → vẫn banner/ô mã; ghi nhật ký lỗi hệ thống; đăng ký ngay thì gắn theo mã trên link như mã tự nhập | :230 |
| NL-03 (5b) | Lượt hết hạn; N=0 và đã đóng trang → không banner, ô trống | :231 |
| NL-04 (7b) | Tạo xong khi quá hạn / N=0 không còn trong lần mở từ link / người GT vừa khóa → không gắn, Hết hiệu lực | :232 |
| NL-05 (6b) | SĐT/email/Google/Apple đã có tài khoản → theo luồng đăng nhập hiện có, không gắn | :233 |
| NL-06…10 | Chuyển sang ADM-010 Ngoại lệ 01…05 — **không case** | :234 |
| NL-11 (LP02 2c) | Không tải được số liệu → "Không tải được số liệu giới thiệu. Vui lòng bấm Thử lại." + nút **Thử lại** → về bước 1 | :235 |
| NL-12 (2e) | Máy tự động → dừng, không ghi, không cộng | :236 |

| Nhóm bước | Mã | Dòng |
|---|---|---|
| Luồng chính | B-1 mở link (:115) · B-2 ghi lượt/banner (:116) · B-3 rời trang (:118) · B-4 tự mở lại trang ĐK (:119) · B-5 đọc lượt còn hạn (:120) · B-6 nhập SĐT/email/Google/Apple (:122) · B-7 tạo xong → gắn/nguồn/quyền lợi (:124) · B-8 vào app, không toast, Đã đăng ký +1, Chờ −1 (:125) | :115-125 |
| Luồng phụ (thành công) | B-1a đã đăng nhập (:130) · **B-2a1** lượt của link khác/cùng link → thay (:133-134) · B-2b chiến dịch tắt/hết hạn (:137) · B-3a đăng ký ngay (:140) · B-5a tự nhập mã B (:143) · B-6a ô trống, tự nhập (:146) · B-7a đủ gắn nhưng không quyền lợi (:149) | :130-149 |
| Ngoại lệ-nhánh | B-2c (:155) · B-2d (:158) · B-2e (:161) · B-5b (:164) · B-6b (:167) · B-7b (:170) | :155-170 |
| Luồng phụ 02 (Xem kết quả) | LP2-1 bấm Giới thiệu bạn bè, khung xương (:209) · LP2-2 lấy chiến dịch + số liệu (:211) · LP2-3 rê chuột tooltip (:213) · LP2-2a Không giới hạn (:216) · LP2-2b chưa ai mở → thẻ 0 (:217) · LP2-2c lỗi tải (:218) · LP2-2d chiến dịch tắt/hết hạn, không link/mã chia sẻ (:219) · "số liệu lấy mới mỗi lần mở màn" (:220) | :209-220 |

Luồng phụ 01 (P004:194-196) = con trỏ sang ADM-010 → không case. **Tổng 28 mã bước** (8 + 7 + 6 + 3 + 4).

### 2.3 AC mục 11 — gán AC-01…AC-38 (theo thứ tự xuất hiện, giữ nhóm)

**Nhóm "Ghi nhận và gắn" (21 AC, P004:425-447)**

| AC | Kịch bản (rút gọn) | Trace | Dòng |
|---|---|---|---|
| AC-01 | Chưa đăng nhập mở link người có chiến dịch chạy → banner "‹tên› mời bạn dùng Gopany ERP", ô mã điền sẵn, khóa, dấu tích; Lượt mở +1 | QT-01, QT-11 | :427 |
| AC-02 | N=7, bấm 01/12 10:00, đóng trình duyệt; 05/12 mở thẳng trang ĐK → không banner, ô trống, gõ được | QT-04 | :428 |
| AC-03 | Cùng ví dụ, ĐK + xác thực xong **08/12 09:59** → gắn, Quay lại sau, **có quyền lợi**; **10:01** → tạo TK, không gắn, không báo | QT-02, QT-06, QT-16 (+QT-15) | :429 |
| AC-04 | Mở trang ĐK 09:58 (hạn 10:00), xác thực xong 10:01 → không gắn; mốc = lúc xác thực xong | QT-06 | :430 |
| AC-05 | Bấm link rồi ĐK ngay → gắn, Qua link | QT-16 | :431 |
| AC-06 | Bấm link, đi Google/Apple/gửi mã rồi quay về xác thực xong → gắn, Qua link | QT-04 | :432 |
| AC-07 | Người GT thuộc chiến dịch đối tác N=90 → lượt hạn 90 ngày, không theo mặc định | QT-03 | :433 |
| AC-08 | Chiến dịch không giới hạn ngày kết thúc, N=30 → lượt hết hạn sau 30 ngày | QT-02 | :434 |
| AC-09 | Bấm link A rồi link B, ĐK trong hạn → gắn B; lượt A Bị thay thế; Chờ A −1, B +1 | QT-05 | :435 |
| AC-10 | Bấm lại link A ngày 6 (N=7) → hạn tính lại; Chờ A không đổi | QT-05 | :436 |
| AC-11 | Giữ lượt A, quay lại tự nhập mã B → gắn B, Nhập mã; lượt A Bị thay thế | QT-08 | :437 |
| AC-12 | Giữ lượt A, tự nhập đúng mã A → gắn A, Quay lại sau | QT-08 | :438 |
| AC-13 | Mã sai hoặc người GT bị khóa → không banner, ô trống gõ được, không ghi, Lượt mở không đổi | QT-07 | :439 |
| AC-14 | Giữ lượt còn hạn của A, mở link mã sai → lượt A giữ nguyên; quay lại ĐK vẫn gắn A | QT-07 | :440 |
| AC-15 | N=0: bấm rồi ĐK ngay → gắn; bấm, đóng trang, mở lại trang ĐK rồi ĐK → không gắn | QT-04, QT-06 | :441 |
| AC-16 | N=0: bấm, đi Google rồi quay về xác thực xong → gắn | QT-04 | :442 |
| AC-17 | Trình duyệt đã đăng nhập mở link → vào thẳng app, Lượt mở không đổi | QT-09 | :443 |
| AC-18 | ĐK bằng SĐT đã có tài khoản → không gắn | QT-09 | :444 |
| AC-19 | Người GT bị khóa trước lúc khách tạo xong → không gắn; lượt Hết hiệu lực | QT-06 | :445 |
| AC-20 | Gửi link qua Zalo/Facebook (tự tạo ảnh xem trước) → Lượt mở, Chờ đăng ký không đổi tới khi người thật bấm | QT-17 | :446 |
| AC-21 | Tạo xong + gắn → không toast; Đã đăng ký +1 đúng nguồn, Chờ −1 | QT-12, QT-14 | :447 |

**Nhóm "Quyền lợi" (6 AC, P004:449-456)**

| AC | Kịch bản | Trace | Dòng |
|---|---|---|---|
| AC-22 | Chiến dịch còn chạy lúc tạo xong → có quyền lợi; trang chọn gói có giảm giá giới thiệu (APP-002) | QT-15 | :451 |
| AC-23 | Mặc định N=30 có lượt còn hạn; admin tắt, tạo mặc định mới N=7; ĐK ngày 20 → gắn, **không** quyền lợi, không giảm giá | QT-02, QT-15 | :452 |
| AC-24 | Chiến dịch hết hạn 10/12; bấm 08/12 (N=7), ĐK 12/12 → gắn, không quyền lợi | QT-02, QT-15 | :453 |
| AC-25 | Người GT đã tắt chiến dịch, khách mở link cũ → vẫn banner/ô mã khóa; Lượt mở +1; ĐK trong hạn → gắn, không quyền lợi | QT-01, QT-03 | :454 |
| AC-26 | Người GT bị gỡ khỏi chiến dịch đối tác sau khi bấm; ĐK trong hạn → gắn, không quyền lợi | QT-15 | :455 |
| AC-27 | Mỗi lần gắn: không có câu báo cho khách, có hay không quyền lợi | QT-14, B-7a | :456 |

**Nhóm "Xem kết quả giới thiệu" (7 AC, P004:458-466)**

| AC | Kịch bản | Trace | Dòng |
|---|---|---|---|
| AC-28 | Chiến dịch kết thúc 31/01/2027 → "Đang diễn ra · Kết thúc 31/01/2027" | QT-13 | :460 |
| AC-29 | Không giới hạn → "Đang diễn ra · Không giới hạn" | QT-13 | :461 |
| AC-30 | Đã tắt 15/12/2026 → "Đã kết thúc 15/12/2026"; 5 thẻ vẫn hiện | QT-13 | :462 |
| AC-31 | 1 trình duyệt mở 3 lần + trình duyệt khác 1 lần, chưa ai ĐK → Lượt mở 4, Chờ đăng ký 2 | QT-11, QT-12 | :463 |
| AC-32 | Một trong hai quá hạn → Chờ 1, Lượt mở vẫn 4 | QT-12 | :464 |
| AC-33 | 3 Qua link + 2 Quay lại sau + 1 Nhập mã → Đã đăng ký 6, "Qua link 3 · Quay lại sau 2 · Nhập mã 1" | QT-16 | :465 |
| AC-34 | Thẻ Chờ đăng ký ngay sau Lượt mở link; 3 tooltip đúng câu 10D | UI-02, UI-04…06 | :466 |

**Nhóm "Thông báo" (1 AC) và "Phạm vi dữ liệu" (3 AC)**

| AC | Kịch bản | Trace | Dòng |
|---|---|---|---|
| AC-35 | Giới thiệu bạn bè không tải được → "Không tải được số liệu giới thiệu. Vui lòng bấm Thử lại." | NL-11, UI-09 | :470 |
| AC-36 | A chỉ thấy số của A; không có cách xem số của B | PQ-03, KL-11 | :474 |
| AC-37 | Giới thiệu bạn bè không lộ tên/SĐT/IP/trình duyệt của người chưa đăng ký | KL-11 | :475 |
| AC-38 | Gửi thẳng yêu cầu gắn cho TK đã có → từ chối, TK không đổi, có dòng nhật ký | PQ-02, KL-07, QT-09 | :476 |

**Độ phủ AC:** mọi QT có ≥ 1 AC **trừ** QT-10 (con trỏ ADM-010), QT-18 (không AC; chỉ Ngoại lệ 02), QT-13 phần "ngày nào tới trước" (AC-30 chỉ có ví dụ ngày tắt), QT-12 vế "xoá dữ liệu/ẩn danh vẫn đếm" (không AC). NL-02, NL-12 chỉ có AC gián tiếp (AC-20 cho NL-12; NL-02 không có AC).

### 2.4 Quy tắc / bảng không có AC riêng → nhóm A, Trace ghi QT (quy ước Hồng)
QT-05 phần "người GT cùng không đổi", QT-07 phần giữ nguyên lượt, QT-08 vế nhập đúng mã lượt, QT-11 "không lọc trùng", QT-12 (các trạng thái không đếm), QT-13 vế "ngày nào tới trước", QT-15 vế "tắt rồi thay → lượt cũ không quyền lợi", QT-16 vế "TK gắn trước bản sửa", QT-18 toàn bộ, mục 7 (TT-01…04), 10H (KL-01…11), 10E, 8C (QH-01…05), mục 15/16.

### 2.5 Mã phụ

| Nhóm | Mã → nội dung → dòng |
|---|---|
| Trạng thái lượt bấm (mục 7) | **TT-01** (chưa có) → Còn hạn: Lượt mở +1; Chờ +1 nếu trình duyệt chưa có lượt còn hạn của người này và N≥1 (:275) · **TT-02** Còn hạn → Đã gắn: Đã đăng ký +1, Chờ −1 (:276) · **TT-03** Còn hạn → Hết hiệu lực (quá hạn; N=0 đóng trang; người GT khóa): Chờ −1 (:277) · **TT-04** Còn hạn → Bị thay thế (bấm link khác/bấm lại; tự nhập mã khác rồi tạo xong): Chờ người cũ −1 (:278) · ghi chú "chiến dịch tắt/hết hạn không đổi trạng thái lượt" (:280) |
| UI 10C / 10D | **UI-01** nhãn hạn 3 câu (:377) · **UI-02** hàng 5 thẻ, Chờ đăng ký mới ngay sau Lượt mở (:378) · **UI-03** dòng nguồn dưới Đã đăng ký (:379) · **UI-04/05/06** tooltip Lượt mở / Chờ đăng ký / Đã đăng ký (:380-382) · **UI-07** gắn thành công → vào app, không toast (:386) · **UI-08** không gắn được → không báo gì (:387) · **UI-09** lỗi tải + Thử lại (:388) · **UI-10C** ô Mã giới thiệu (nhãn, khóa, dấu tích xanh, ghi chú "Tự điền từ link giới thiệu") (:367) |
| Quyền 10E | **PQ-01** trang công khai, đã đăng nhập vào thẳng app (:396) · **PQ-02** hệ thống từ chối mọi yêu cầu gắn cho TK đã có / TK khác + nhật ký (:397) · **PQ-03** Giới thiệu bạn bè: đã đăng nhập, chỉ số của mình; chưa đăng nhập → trang đăng nhập (:398) |
| Điều không được làm 10H | **KL-01** gắn khi quá hạn (:404) · KL-02 quyền lợi khi chiến dịch tắt/hết hạn/người GT rời (:405) · KL-03 bỏ ghi vết vì chiến dịch tắt (:406) · KL-04 ghi gì cho người GT bị khóa (:407) · KL-05 tự điền/banner khi quay lại không qua link (:408) · KL-06 sửa/xoá ô mã tự điền (:409) · KL-07 gắn cho TK đã có (:410) · KL-08 báo lỗi khi không gắn/không quyền lợi (:411) · KL-09 đổi hạn lượt đã ghi khi chiến dịch đổi N/kết thúc (:412) · KL-10 đếm lượt mở của máy tự động (:413) · **KL-11** lộ tên/SĐT/IP/trình duyệt người chưa đăng ký (:414) |
| Thông báo đẩy 10I | **TP-01** không có thông báo đẩy khi có lượt bấm/lượt chờ (:418) — case đối chứng |
| Hiệu năng (mục 15) | **HN-01** ⏳ chờ (mở link → ô mã; mở Giới thiệu bạn bè) CH-APP-046 (:529) · **HN-02** độ bền: giữ đủ N ngày tới 180, mọi trình duyệt hỗ trợ kể cả Safari, qua đóng/tắt máy/Google/Apple/OTP; không áp ẩn danh đã đóng / xoá dữ liệu (:530) · **HN-03** Job chuyển quá hạn + lượt người GT bị khóa sang Hết hiệu lực (:531) |
| Triển khai (mục 16) | **TK-01** phát hành cùng ADM-010, trước/cùng APP-002 (:540) · **TK-02** dữ liệu cũ: CD-01 30 ngày, CB-DD01 90 ngày, lượt cũ ⏳, TK gắn trước bản sửa không nguồn nhưng vẫn vào tổng (:541) · **TK-03** quay lại bản cũ ⏳ (:542) · **TK-04** không báo trước; dùng thông báo cookie hiện có; tooltip tự giải thích (:543) · **TK-05** ghi sự kiện theo dõi sau phát hành (lượt bấm, gắn, Hết hiệu lực/Bị thay thế kèm lý do, lượt bỏ qua do máy tự động) (:544) |
| Điều kiện | PRE-01 mã đúng + người GT không khóa (:93) · PRE-02 chưa đăng nhập (:94) · PRE-03 trình duyệt cho lưu dữ liệu, không thì chỉ gắn khi ĐK ngay (:95) · PRE-04 chiến dịch **không** là điều kiện ghi (:97) · POST-01 lượt ghi hạn N×24h, Lượt mở +1 (:101) · POST-02 gắn + chiến dịch + nguồn, Đã gắn (:102) · POST-03 có quyền lợi khi chiến dịch còn chạy (:103) |
| Quan hệ 8C | QH-01 chiến dịch (tắt/hết hạn lượt vẫn Còn hạn) · QH-02 người GT (khóa → lượt Còn hạn → Hết hiệu lực) · QH-03 trình duyệt (xoá dữ liệu → mất lượt) · QH-04 TK mới một người GT · QH-05 hoa hồng/thưởng/giảm giá chỉ đọc TK có quyền lợi (:329-333) |

### 2.6 Ảnh (đã xem đủ 14) ↔ đặc tả

| Ảnh | Nội dung quan sát | Ghi chú đối chiếu |
|---|---|---|
| 01 (:185) sơ đồ luồng chính | Cổng R01 đã đăng nhập → R02 mã/người GT → ghi lượt → R05 còn hạn → G2 gộp → tạo xong → R07 đủ 3 điều kiện → R15 quyền lợi → 3 điểm ra (Đã gắn có quyền lợi / Đã gắn để theo dõi / TK không người GT) | Khớp mục 3; **ví dụ link `…/r/LINH24` trên ảnh = `work.gopany.space`, chữ đặc tả (P004:115) = `app.gopany.com`** → M-09 |
| 02 (:200) sơ đồ LP02 | Tải được? Có → hạn + 5 thẻ; Không → Ngoại lệ 11 | Khớp |
| 03/04/05 (:561/565/569) | Sơ đồ logic: 2e **kiểm trước** 2c (máy tự động rồi mã) · 6b trước 7 · 7b "thiếu một trong ba" · 7a quyền lợi 2 điều kiện · LP02: 2c → 2d → 2a/bước 2 | Khớp QT-06/15; thứ tự kiểm 1a → 2e → 2c là thông tin thêm (spec chữ không nói thứ tự) |
| DK-01 (:575, ảnh 06) | Banner xanh "Trần Thu Linh mời bạn dùng Gopany ERP · Công ty TNHH Minh An · Mã LINH24"; ô mã LINH24 **xám khóa**, dấu tích xanh, "Tự điền từ link giới thiệu"; nút Gửi mã xác thực mờ khi SĐT trống; Google + Apple | Khớp 10C |
| DK-02 (:579, ảnh 07) | Như DK-01, SĐT đã nhập, nút Gửi mã **xanh sáng** | Khớp 3a |
| DK-03 (:583, ảnh 08) | Không banner; ô "Nhập mã giới thiệu" trống (placeholder) | Khớp bước 5 |
| DK-04 (:587, ảnh 09) | Không banner; ô mã gõ tay "MINH88", nền trắng, **không dấu tích** | Khớp 5a/6a (ô gõ được, kiểm như hiện có — không có ảnh trạng thái kiểm đúng/sai) |
| GT-01…03 (ảnh 10-12) | Nhãn xanh "Đang diễn ra · Kết thúc 31/01/2027" / "… · Không giới hạn"; nhãn **xám** "Đã kết thúc 15/12/2026"; 5 thẻ: Lượt mở link 24 · Chờ đăng ký 5 · Đã đăng ký 6 (dòng "Qua link 3 · Quay lại sau 2 · Nhập mã 1") · Hợp lệ 2 · Lượt reset còn lại 3; tooltip đúng chữ 10D; **GT-03 không có thẻ Link giới thiệu / Mã giới thiệu** (đúng LP2-2d), GT-01/02/05 có Link + Sao chép + Mã QR + Mã giới thiệu | Khớp. Màu nhãn xanh/xám là thông tin thêm (không có chữ trong đặc tả) |
| GT-04 (ảnh 13) | Thẻ chiến dịch **trống trắng**; 5 thẻ có nhãn + icon (i), ô giá trị trống; **không có thẻ Link/Mã** | Chữ spec "khung xương ở thẻ chiến dịch và hàng thẻ số liệu" (:210) — ảnh không có khối xám nhấp nháy → ĐO & GHI, không khẳng định "skeleton xám" |
| GT-05 (ảnh 14) | Dải đỏ thay hàng 5 thẻ: "Không tải được số liệu giới thiệu. Vui lòng bấm Thử lại." + nút **Thử lại**; **Link/Mã vẫn hiện**, thẻ chiến dịch vẫn hiện nhãn "Đang diễn ra · Kết thúc 31/01/2027" | Khớp NL-11; thêm: lỗi chỉ thay hàng thẻ, phần còn lại còn nguyên |

## 3. Test-risk assessment (B2–B3, `wiki/RISK_LANES.md` § Lanes — QA, dòng 165-182)

| Flag QA | Châm? | Lý do |
|---|---|---|
| `data-integrity` | **Có — đề xuất coi là hard gate (điểm biên)** | Gắn người giới thiệu **một lần lúc tạo xong, không có đường sửa trong phạm vi** (P004:311, :313; nhập mã tay sau đăng ký là ngoài phạm vi :489); cờ "có quyền lợi" quyết định hoa hồng / thưởng lượt reset / giảm giá (tiền) (:261, :333); gắn sai/thiếu/dư = sai tiền và sai số liệu người GT, không rollback được. Bot/UI không ghi số dư nhưng **ghi quan hệ tài chính**. Xem §11 mục 1 |
| `security-test` | **Có — hard gate** | Mục 11 "Phạm vi dữ liệu ⚠️" (:472-476) là AC bảo mật rõ: A không xem được số B; không lộ tên/SĐT/IP/trình duyệt người chưa đăng ký (10H :414); gửi thẳng yêu cầu gắn bị từ chối + nhật ký (10E :397). Trang đăng ký công khai (:396) → cần test rò rỉ qua UI + Network/DOM (mô tả bằng lời, không payload) |
| `regression-scope` | **Có** | Hook vào luồng đã ship: trang đăng ký (SĐT/email/Google/Apple/OTP), đăng nhập, nhập mã hiện có, Giới thiệu bạn bè (Hợp lệ, Lượt reset, Bạn bè đã mời "không đổi" :361), hoa hồng/thưởng (:507) |
| `cross-service-e2e` | **Có — hard gate** | Flow xuyên Gopany Admin (chiến dịch + N theo ADM-010, trạng thái/ngày/thành viên đối tác) → App (ghi lượt, gắn, số liệu) → IdP Google/Apple + OTP Zalo/email → APP-002 (giảm giá) + Job hằng ngày (:531); contract nhiều bên (:504-507); mục 16 yêu cầu phát hành cùng ADM-010 |
| `multi-tenant-isolation` | **Có (flag), không châm riêng — điểm biên** | Spec tự ghi mục 11 "thay cho Multi-tenant Isolation" (:472): đơn vị cô lập là **người giới thiệu** (tài khoản), không phải workspace; banner công khai tên + công ty người GT (:117). Case cô lập A/B gộp vào nhóm security-test (AC-36/37) |
| `flaky-risk` | **Có** | Hạn N × 24 giờ, biên phút 09:59/10:01 (:429-430), N tới 180 ngày, Job Hết hiệu lực, Chờ đăng ký "ước tính", nhiều trình duyệt, "lần mở" |
| `no-ac-source` | Không | Có 38 AC + QT + NL |

**Số flag (ngoài no-ac-source): 6** ≥ 4 → **high-risk theo số đếm**. **Hard gate châm chắc: `security-test`, `cross-service-e2e`; đề xuất châm thêm `data-integrity`**; `multi-tenant-isolation` giữ ở mức flag. Không có claim FEAT → không có mâu thuẫn claim ↔ nội dung.

**Lane = `high-risk`** → status `high-risk-pending-confirmation`.

### Test depth (B4)
Happy / Edge / Error **đủ AC-01…AC-38 + QT-01…18 + NL + TT + 10H** + nhóm **security (lời, không payload)** + **exploratory** (charter) + **regression** (đăng ký/đăng nhập/nhập mã/Giới thiệu bạn bè còn đúng; thiết kế sẵn để automate — chưa cấu hình → chỉ design) + **a11y có UI** + confirm scope với Hồng.

### Recommended test types (B5)
- `acceptance` — luôn (38 AC + QT không AC).
- `system` — stateful theo thời gian: lượt bấm (Còn hạn/Đã gắn/Hết hiệu lực/Bị thay thế) × N × chiến dịch (chạy/tắt/hết hạn/đối tác/mặc định) × nguồn.
- `e2e` — Admin (chiến dịch/N) → trang đăng ký (nhiều trình duyệt, Google/Apple/OTP) → Giới thiệu bạn bè của người GT → (APP-002 giảm giá nếu build).
- `regression` — `regression-scope` + high-risk.
- `exploratory` — high-risk + `flaky-risk`: 2 tab cùng trình duyệt bấm link A/B; bấm đúng lúc Job; đổi N trong khi lượt còn hạn; link có ký tự lạ; mở link bằng nhiều trình duyệt trong app.
- `a11y` — **CÓ** (màn Giới thiệu bạn bè, trang đăng ký có UI đổi; bắt buộc ở high-risk có UI): **tối đa 4 case nhóm B** (tooltip bằng bàn phím/trình đọc màn hình; ô mã khóa nhận biết được "chỉ đọc" không chỉ bằng màu; nhãn hạn xanh/xám + lỗi đỏ không chỉ bằng màu; dải lỗi + nút Thử lại focus được). Không có responsive/cỡ chữ trong đặc tả → không thêm.
- `perf-smoke` — HN-01 ⏳ CH-APP-046: chỉ ĐO & GHI (mở link → hiện ô mã; mở Giới thiệu bạn bè), không ngưỡng.
- Không recommend: unit / integration / contract (của dev); cookie/storage kỹ thuật (white-box).

### Suggested skills (B6)
`qa-test-design` (boundary hạn 09:59/10:00/10:01, N=0/1/180; decision-table chiến dịch × N × quyền lợi; state-transition lượt bấm) · `qa-test-types` · `qa-e2e-playwright` (khi cấu hình; nhiều trình duyệt WebKit/Firefox, axe a11y) · `qa-api-test` (gửi thẳng yêu cầu gắn, rò rỉ số liệu — mô tả bằng lời) · `qa-test-data` (người GT theo chiến dịch, tài khoản test dùng 1 lần, N, đồng hồ) · `qa-defect` · `qa-exit-criteria`. **Không nạp `qa-testcase-mobile`** (brief §5).

## 4. Câu hỏi cần BA/Dev (Q-01…Q-26)

Phân loại: **Chặn cục bộ** = một nhóm case chưa khẳng định được → viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". **Không chặn** = giả định GA hoặc nhóm B ĐO & GHI. ⏳ = Dev chưa trả lời (CH-APP-044/045/046), BA ghi "Không chặn" (:516-518) → viết theo chữ đặc tả. **Không có Q chặn toàn cục.**

| Q | Câu hỏi | Căn cứ | Chặn? | Case ảnh hưởng (ước) | Xử lý tạm |
|---|---|---|---|---|---|
| **Q-01** | **Ô mã tự điền "xoá được" hay "không xoá"?** QT-08 viết "tự điền, khóa, không sửa, xoá được" nhưng 10H cấm "sửa, xoá ô mã đã tự điền" và 10C ghi "khóa" | P004:254 vs :409, :367 | **Chặn cục bộ** | ~3 | Khẳng định "không sửa được / khóa / dấu tích"; vế **xoá** `Chờ Q-01` |
| Q-02 | **N = 0 và Chờ đăng ký:** QT-12 "lượt N = 0 không đếm" nhưng TT-02/03/04 và B-2a1 trừ −1 khi Đã gắn / Hết hiệu lực / Bị thay thế, B-2a1 "người mới +1" không xét N → N = 0 có làm Chờ đăng ký âm / sai không? | P004:258 vs :276-278, :134, :251 | **Chặn cục bộ (hẹp)** | ~4 | GA-03: N=0 không +/−; ca N=0 + Bị thay thế/Đã gắn có trừ hay không → `Chờ Q-02` (không tính phủ) |
| **Q-03** | **QT-18 / NL-02 không ghi được lượt bấm:** tài khoản tạo xong "gắn theo mã trên link như mã tự nhập" → nguồn là **Qua link** (QT-16) hay **Nhập mã**? có quyền lợi theo cơ chế nhập mã hay theo QT-15? lượt cũ đang giữ trên trình duyệt thì sao; Lượt mở +1 không? | P004:264, :230 vs :262, :261, :257 | **Chặn cục bộ** | ~3 | Khẳng định chữ "vẫn banner + ô mã" và "rời trang không nhớ"; vế nguồn / quyền lợi / lượt cũ `Chờ Q-03`; dựng lỗi cần E-09 |
| Q-04 | **Chờ đăng ký theo hạn hay theo trạng thái:** lượt quá hạn nhưng Job chưa chuyển Hết hiệu lực — Chờ đăng ký đếm hay không (AC "quá hạn → Chờ 1"); Job chạy lúc nào, bao lâu một lần | P004:258, :464, :531 | Không chặn | ~3 | GA-04: Expected sau khi Dev kích Job (E-02); không khẳng định thời điểm tức thì |
| Q-05 | **"Ngày nào tới trước" (QT-13):** ngày **tắt** được lưu ở đâu / lấy từ đâu; "Kết thúc dd/mm" = còn chạy hết 23:59:59 hay hết từ 00:00 ngày đó; ảnh hưởng quyền lợi biên (AC-24: hết hạn 10/12, ĐK 12/12) | P004:259, :453, :260 | Không chặn | ~4 | GA-05 (còn chạy hết ngày kết thúc, giờ VN; nhãn "Đã kết thúc" = min(ngày tắt, ngày kết thúc)); ca biên đúng ngày ĐO & GHI |
| Q-06 | **"Người giới thiệu vẫn thuộc chiến dịch đó" (QT-15 (2))** với chiến dịch **mặc định** (mọi người đều thuộc?) — chỉ chiến dịch đối tác có "gỡ khỏi"? Người đối tác → mặc định: quyền lợi lượt cũ? | P004:261, :455, :249 | Không chặn | ~2 | Chỉ khẳng định ca đối tác (AC-26); mặc định ĐO & GHI |
| Q-07 | **Người giới thiệu bị khóa:** lượt Còn hạn chuyển Hết hiệu lực **tức thời** hay do Job; mở khóa lại thì lượt có hồi không; "khóa" = trạng thái nào ở Admin; mã tự nhập của người bị khóa thì sao | P004:253, :277, :330, :445, :531 | Không chặn | ~5 | AC-19 khẳng định không gắn + Hết hiệu lực (sau khi Job nếu cần); mở khóa lại ĐO & GHI; cách khóa E-05 |
| Q-08 | ⏳ **CH-APP-044 — nhớ trình duyệt:** cách nhận biết một trình duyệt, "lần mở"; giữ 180 ngày kể cả **Safari** (giới hạn lưu của Safari); ẩn danh đã đóng, chặn lưu dữ liệu, xoá dữ liệu; thông báo cookie hiện có; "chỉ gắn được khi ĐK ngay" khi không cho lưu | P004:250, :95, :309, :516, :530, :543 | Không chặn (⏳) | ~10 | Viết theo chữ; Safari / 180 ngày → nhóm B ĐO & GHI hoặc Blocked (E-01, E-07) |
| Q-09 | ⏳ **CH-APP-044 — máy tự động:** tiêu chí nhận biết (Zalo/Messenger/Facebook preview, bot), người dùng trình duyệt trong app Zalo có tính là người không; có test được trên môi trường dev (link phải mở được từ ngoài) | P004:263, :161, :446 | Không chặn (⏳) | ~4 | Chỉ khẳng định "không ghi/không cộng" khi đúng là preview; Blocked nếu thiếu E-06 |
| Q-10 | ⏳ **CH-APP-046 — tốc độ** mở link → ô mã và mở Giới thiệu bạn bè | P004:529 | Không chặn (⏳) | ~2 | perf-smoke ĐO & GHI, không ngưỡng |
| Q-11 | **Tên miền link:** chữ đặc tả `app.gopany.com/r/LINH24` (:115), sơ đồ `work.gopany.space/r/LINH24` (ảnh 03 :561; GT-01…05), brief `app-dev.gopany.site` | P004:115 vs ảnh sơ đồ 01 (:185) và GT-01 (:593) | Không chặn | 0 (chỉ ghi chú) | GA-08: dùng link do màn Giới thiệu bạn bè cấp (nút Sao chép); chỉ khẳng định đuôi `/r/<mã>` |
| Q-12 | **Quyền lợi của tài khoản Nhập mã** ("theo cơ chế nhập mã hiện có") — cơ chế hiện có là gì khi chiến dịch hết hạn / tắt / người GT rời; mã tự nhập có kiểm "mã còn đúng + người GT không khóa" như QT-06 không | P004:261, :254, :148 | **Chặn cục bộ (hẹp)** | ~3 | Khẳng định nguồn Nhập mã + không áp N + Đã đăng ký +1; vế quyền lợi `Chờ Q-12` |
| Q-13 | **Người GT không còn / chưa có chiến dịch nào** ("chiến dịch cuối cùng người đó thuộc về" không tồn tại): Giới thiệu bạn bè hiện gì, link cũ có ghi không, N lấy ở đâu | P004:249, :219 | Không chặn | ~2 | ĐO & GHI (cần tài khoản chưa từng thuộc chiến dịch, E-04) |
| Q-14 | **PQ-02 "tài khoản khác":** gửi yêu cầu gắn cho tài khoản **của người khác** (không chỉ "đã có") cũng bị từ chối; **nhật ký** ở đâu (màn Admin? log server?) và QA xem bằng cách nào | P004:397, :476, :230 | Không chặn | ~3 | GA-11: Dev cấp công cụ gọi trực tiếp + cách xem nhật ký (E-10); thiếu → Blocked |
| Q-15 | ⏳ **Dữ liệu cũ / quay lại bản cũ (CH-APP-044):** lượt bấm ghi trước bản sửa có đủ thông tin tính hạn không; tài khoản gắn trước bản sửa vào tổng Đã đăng ký nhưng không vào dòng nguồn (khẳng định, QT-16) | P004:541-542, :262 | **Chặn cục bộ (hẹp, ⏳ Dev)** | ~3 | Phần tổng ≠ tổng nguồn khẳng định (nhóm A, cần seed E-13); lượt cũ → `Chờ Q-15` / Blocked |
| Q-16 | **Định nghĩa "lần mở từ link" khi N = 0:** tải lại trang (F5), mở tab mới cùng URL đăng ký, bấm Back, đổi tab Email ↔ Số điện thoại có tính là "đóng trang đăng ký" không | P004:250, :262, :164 | **Chặn cục bộ (hẹp)** | ~3 | Khẳng định 2 ca rõ (đăng ký ngay = gắn; đóng trang rồi mở lại = không); F5 / tab mới `Chờ Q-16` |
| Q-17 | **Banner:** "‹tên›" lấy họ tên / tên hiển thị; "Công ty …" lấy công ty nào khi người GT nhiều workspace, chưa có công ty, tên rất dài; có lộ thông tin ngoài ý muốn cho người lạ không (10H chỉ cấm người **chưa đăng ký**) | P004:117, :427, :414 | Không chặn | ~3 | Expected theo hồ sơ seed (GA-14); biên ĐO & GHI |
| Q-18 | **Chéo APP-002:** APP-002 8C "Chiến dịch tắt: không còn giảm giá cho đơn mới" và v1.6 "người đã gắn được giảm giá ngay", vs APP-004 "quyền lợi xét **một lần lúc tạo xong**" (cờ lưu cứng): TK đã gắn **có quyền lợi**, chiến dịch tắt **sau đó** → mua gói lần đầu còn được giảm không? (AC-22 chỉ nói "còn chạy lúc tạo xong") | P004:313, :261 vs P002:281, :437 | Không chặn (chéo) | ~2 (phần quyền lợi, Blocked) | Chỉ khẳng định cờ lúc tạo xong; vế đơn mua sau ĐO & GHI; gửi BA cả hai feature |
| Q-19 | *(Phase 3, bổ sung 24/12)* Người **đã có tài khoản nhưng chưa đăng nhập** trên trình duyệt (a: chưa từng đăng nhập; b: từng đăng nhập rồi đăng xuất) mở link — có ghi lượt bấm (Lượt mở +1, Chờ +1 "treo" tới hết hạn) không? QT-01 / PRE-02 chỉ đòi "chưa đăng nhập"; QT-09 nói TK đã có thì không ghi | P004:247, :94, :255 | Không chặn | 2 (`[GNLK_142]` B, `[GNLK_123]` A) | Nhóm A không khẳng định vế ghi / không ghi; ĐO & GHI. Liên quan Q-23 |
| Q-20 | Mã trên link có **phân biệt hoa / thường** không (link bị đổi chữ thường khi chia sẻ = mã đúng hay sai — QT-07)? | P004:253 | Không chặn | 1 (`[GNLK_143]` B) | ĐO & GHI; nhóm A dùng đúng link từ nút Sao chép (GA-08) |
| Q-21 | Mã khách **tự gõ** vào ô mã (không có lượt) có được giữ khi bấm Google / Apple rồi quay về không? Quy tắc 04 chỉ nói mã **từ link** | P004:250, :254 | Không chặn | 1 (`[GNLK_146]` B) | ĐO & GHI; nhóm A Nhập mã chỉ dùng SĐT / email |
| Q-22 | Đang giữ lượt A, khách gõ mã **không tồn tại / không hợp lệ** vào ô trống: "kiểm như hiện có" chặn đăng ký hay bỏ qua mã và gắn theo lượt A (Quay lại sau)? | P004:144, :254 | Không chặn | 1 (`[GNLK_147]` B) | ĐO & GHI |
| Q-23 | Trình duyệt chưa đăng nhập bấm link (lượt được ghi), rồi đăng nhập tài khoản **đã có** qua trang đăng ký: lượt còn Còn hạn / Hết hiệu lực / bị xoá? Chờ còn đếm? TK mới tạo sau đó trên cùng trình duyệt có gắn không? (chồng Q-19) | P004:255, :167 | Không chặn | 1 (`[GNLK_150]` B) | ĐO & GHI. Liên quan Q-19 |
| Q-24 | QT-06 điều kiện (2) "mã vẫn đúng": tình huống nào làm mã của lượt **hết đúng** giữa lúc bấm và lúc tạo xong (đổi mã? xoá tài khoản người giới thiệu?) và QA dựng thế nào? | P004:252 | Không chặn | 0 (chưa dựng được case) | QT-06 vế (2) **phủ một phần** tới khi BA / Dev trả lời |
| Q-25 | **Chiến dịch áp (Quy tắc 03) cho người là thành viên của chiến dịch đối tác đã tắt / hết hạn** trong khi chiến dịch mặc định vẫn chạy: là chiến dịch đối tác đó (nhãn "Đã kết thúc …", không Link / Mã, N đối tác) hay chiến dịch mặc định (nhãn "Đang diễn ra …", có Link / Mã, N mặc định)? (chồng Q-06, Q-13) | P004:249, :462, :219 | Không chặn | 8 case A (`[GNLK_011]`, `[012]`, `[085]`, `[089]`, `[094]`, `[095]`, `[097]`, `[112]`) | **Hồng chốt 24/12: giữ giả định** (theo TP §3.4–3.5: đối tác đã tắt / hết hạn vẫn là chiến dịch áp), không Chờ; Expected ghi nhãn `[giả định Q-25]`; 8 case vẫn tính phủ. Nếu BA trả lời "mặc định" → sửa seed R-08 / R-10 và nhãn Expected |
| Q-26 | PQ-02 "hệ thống từ chối mọi yêu cầu gắn cho tài khoản đã có" ↔ cơ chế giữ như hiện có "nhập mã tay sau khi tạo (trong 7 ngày)": TK mới tạo < 7 ngày chưa có người giới thiệu — yêu cầu gắn gửi thẳng bị từ chối hay được nhận qua cơ chế 7 ngày? Ranh giới? (chồng Q-14) | P004:397, :476, :489 | Không chặn | 1 (`[GNLK_166]` B) | ĐO & GHI; nhóm A AC-38 dùng tài khoản ≥ 8 ngày (EX-01 / EX-02) |

**Q-19…Q-26 do writer nêu ở Phase 3 (case `APP-004.md`, mục "Câu hỏi cần chốt"), planner đưa vào đây theo review m-13 (24/12); gửi BA, không chặn.**

**Tổng: 26 Q — 6 chặn cục bộ (chắc: Q-01, Q-03; hẹp: Q-02, Q-12, Q-15 ⏳ Dev, Q-16), 20 không chặn (trong đó ⏳ Dev: Q-08, Q-09, Q-10), 0 chặn toàn cục.** *(Phase 1 là 18 Q; +8 Q-19…Q-26.)* ⏳ CH-APP-045 (lưu 0–180, ghi hạn, số liệu, cờ quyền lợi) là chi tiết triển khai → **không tạo Q riêng**, viết theo chữ đặc tả. Ước số case `Chờ Q-nn` ≈ 13–16 (~8% tổng), chưa kể Blocked.

## 5. Giả định (GA-01…GA-14) — **ĐỀ XUẤT, CHƯA DUYỆT**

| GA | Giả định | Dùng cho |
|---|---|---|
| GA-01 | Ví dụ ngày giờ trong AC (01/12 10:00, N=7…) chỉ minh hoạ; Expected tính từ **seed/lịch của TP** (thời điểm bấm + N × 24 giờ do Dev dựng — E-01). "Trước hạn" = nhỏ hơn hạn; đúng thời điểm hạn không khẳng định (ĐO & GHI); biên phút dùng ± 1 phút quanh hạn | AC-03, AC-04, QT-02, QT-06 |
| GA-02 | AC-03 vế "09:59 → có quyền lợi" **giả định chiến dịch của lượt bấm vẫn đang chạy** lúc tạo xong (AC không nêu; QT-15 (1)); seed chiến dịch active, không đổi giữa chừng | AC-03, QT-15 |
| GA-03 | **Chờ đăng ký** của lượt N = 0 = không đếm và không +/−; −1 chỉ áp cho lượt đã được đếm (N ≥ 1) | Q-02; QT-12, TT-01…04 |
| GA-04 | Số **Chờ đăng ký** quan sát **sau khi Dev kích Job Hết hiệu lực** (hoặc cửa sổ chạy Job), tính theo hạn thời gian; không assert tức thì ở biên | Q-04; AC-32, HN-03 |
| GA-05 | Chiến dịch "Kết thúc dd/mm/yyyy" còn chạy **hết ngày đó (23:59:59 VN)**; nhãn "Đã kết thúc" = ngày sớm hơn giữa ngày tắt và ngày kết thúc | Q-05; QT-13, AC-24 |
| GA-06 | **Quyền lợi quan sát** qua giảm giá giới thiệu ở trang chọn gói APP-002 (cần chiến dịch có % giảm > 0); APP-002 chưa build → cờ "có quyền lợi" đọc qua kênh Dev cấp (E-08); không suy qua hoa hồng/thưởng reset (ngoài phạm vi) → thiếu = Blocked môi trường, không Chờ Q | AC-22…AC-27, QT-15 |
| GA-07 | Tài khoản **Nhập mã** (không có lượt bấm): Đã đăng ký +1 nguồn Nhập mã, không áp N, không chuyển trạng thái lượt (chỉ lượt đang giữ → Bị thay thế nếu khác mã) | QT-08, QT-16, B-6a |
| GA-08 | Link giới thiệu lấy từ màn Giới thiệu bạn bè của môi trường test (Sao chép), không so tên miền; chỉ khẳng định dạng `/r/<mã>` | Q-11 |
| GA-09 | **Máy tự động** giả lập bằng cách Dev/QA lead chốt (E-06); khi tiêu chí chưa chốt, chỉ khẳng định "preview của app nhắn tin không làm đổi số"; không đoán danh sách bot | Q-09; QT-17, AC-20 |
| GA-10 | Số liệu Giới thiệu bạn bè lấy **mới mỗi lần mở màn** (P004:220): Expected sau khi tải lại, không kiểm real-time/push | LP2-2, AC-31…33 |
| GA-11 | Case "gửi thẳng yêu cầu gắn" và "xem nhật ký" làm bằng công cụ gọi trực tiếp + cách xem log do Dev cấp (E-10), **mô tả bằng lời, không payload**; thiếu công cụ → Blocked môi trường | Q-14; AC-38, PQ-02 |
| GA-12 | "Không lộ PII" kiểm trên **UI + Network/DOM** của màn Giới thiệu bạn bè (đối chiếu chuỗi đã biết của người chưa đăng ký: tên, SĐT/email, IP, tên trình duyệt) và chéo A/B bằng 2 tài khoản | AC-36, AC-37, KL-11 |
| GA-13 | a11y: tối đa **4 case nhóm B**, ghi "Loại: QA bổ sung, a11y"; không thêm responsive/tiêu chuẩn WCAG ngoài đặc tả | §3 |
| GA-14 | Banner: Expected so với **hồ sơ seed của người giới thiệu** (tên, công ty) theo mẫu "‹tên› mời bạn dùng Gopany ERP · ‹công ty› · Mã ‹mã›"; ảnh DK-01 là ví dụ, không so cứng "Trần Thu Linh / Minh An"; seed đặt tên cụ thể ngay trong TP | Q-17; AC-01 |

## 6. Rà mâu thuẫn nội bộ tài liệu (Quy tắc ↔ AC ↔ 10D ↔ ảnh ↔ mục 7 ↔ Luồng/Ngoại lệ)

| # | Mâu thuẫn / điểm lệch | Dòng P004 | Xử lý |
|---|---|---|---|
| M-01 | **Ô mã tự điền "xoá được" (QT-08) ↔ "không sửa, xoá" (10H KL-06) ↔ "khóa" (10C, ảnh DK-01)** | :254 vs :409, :367 | **Q-01** (chặn cục bộ) |
| M-02 | **Chờ đăng ký N=0:** QT-12 "N=0 không đếm" ↔ TT-02/03/04 và B-2a1 "−1 / người mới +1" không xét N | :258 vs :134, :251, :276-278 | **Q-02** → GA-03 |
| M-03 | **QT-18 ↔ QT-16 ↔ NL-02:** "gắn theo mã trên link như mã tự nhập" nhưng "Qua link = tạo xong trong cùng lần mở từ link"; quyền lợi theo QT-15 hay cơ chế nhập mã | :264, :230 vs :262, :261 | **Q-03** (chặn cục bộ) |
| M-04 | **AC-03 "09:59 → có quyền lợi"** không nêu chiến dịch còn chạy; QT-15 (1) đòi chiến dịch của lượt bấm còn chạy lúc tạo xong; AC-23/24 cùng cấu trúc ví dụ nhưng nói rõ chiến dịch đã tắt/hết hạn | :429 vs :261, :452-453 | GA-02 (không cần hỏi: AC-03 đọc kèm QT-15) |
| M-05 | **Ví dụ ngày AC (01/12, 05/12, 08/12, 10/12, 12/12, 15/12/2026, 31/01/2027) là ngày quá khứ/xa** so với 24/12/2026 và môi trường không có "tua ngày" | :428-430, :453, :460, :462 | GA-01 (+ E-01); Expected tính từ seed |
| M-06 | **QT-13 "ngày nào tới trước" (ngày tắt / ngày kết thúc):** AC-30 chỉ có ví dụ ngày tắt (15/12); chưa nói ngày tắt lưu ở đâu; ảnh GT-03 là ngày 15/12 | :259, :462, ảnh GT-03 | Q-05 → GA-05 |
| M-07 | **Chờ đăng ký "Còn hạn" (QT-12) ↔ "việc hệ thống tự chạy" chuyển Hết hiệu lực (mục 15)** ↔ AC-32 "quá hạn → Chờ 1" (không nói Job) | :258, :531, :464 | Q-04 → GA-04 |
| M-08 | **Lượt mở link (QT-11) ↔ QT-18:** "Lần mở không ghi được lượt bấm (QT-07, 09, 17) thì không cộng" — **không liệt kê QT-18** (lỗi hệ thống); QT-05 danh sách "không thay lượt đang giữ" cũng thiếu QT-18 | :257, :251, :264 | Q-03 |
| M-09 | **Tên miền link:** `app.gopany.com/r/LINH24` (chữ) ↔ `work.gopany.space/r/LINH24` (ảnh 03, GT-01…05) ↔ môi trường test `app-dev.gopany.site` | :115 vs ảnh :561/:593 | Q-11 → GA-08 |
| M-10 | **Mục 7 TT-01 "Chờ đăng ký +1 nếu trình duyệt chưa có lượt còn hạn **của người này** và N từ 1"** ↔ QT-05 "bấm link khác: người mới cộng 1" (không điều kiện N, và "cùng người không đổi") ↔ AC-10 | :275 vs :251, :436 | Khớp phần chính; vế N=0 → Q-02 |
| M-11 | **QT-08 "xoá được" ↔ B-5a / TT-04 "tự nhập mã khác rồi tạo xong → Bị thay thế":** lượt cũ chỉ chuyển Bị thay thế **khi tạo xong**, không phải khi gõ mã; giữa chừng bỏ đi → lượt cũ vẫn Còn hạn | :143-145, :278 | Khớp (ghi để planner tạo case "gõ mã B rồi bỏ" → Chờ đăng ký A không đổi) |
| M-12 | **TT-03 "người giới thiệu bị khóa → Hết hiệu lực"** ↔ QH-02 "lượt Còn hạn chuyển Hết hiệu lực" ↔ NL-04 "người GT vừa bị khóa" (lúc tạo xong) — tức thời hay Job | :277, :330, :232, :531 | Q-07 |
| M-13 | **Tooltip Chờ đăng ký "Số trình duyệt đã mở link, còn trong thời gian ghi nhận và chưa đăng ký"** — đúng QT-12 nhưng không nói N=0/Bị thay thế; ảnh GT-01 khớp chữ | :381, :258 | Khớp (kiểm chữ đúng 100%) |
| M-14 | **GT-04 ảnh ↔ chữ "khung xương ở thẻ chiến dịch và hàng thẻ số liệu"** | :210, ảnh GT-04 | ĐO & GHI (GA: không khẳng định "xám nhấp nháy") |
| M-15 | **LP2-2d "không có link, mã để chia sẻ" ↔ QT-03 "người GT không có chiến dịch chạy thì không có link/mã (như hiện có); link cũ vẫn ghi"**; ảnh GT-03 không có Link/Mã, ảnh GT-05 (lỗi tải) **có** Link/Mã | :219, :249, ảnh | Khớp; thêm case đối chứng GT-05 giữ Link/Mã |
| M-16 | **Thứ tự kiểm (ảnh 03): 1a → 2e (máy tự động) → 2c (mã) → 2** ↔ chữ đặc tả không quy định thứ tự | ảnh :561 vs :155-163 | Khớp; ĐO & GHI ca giao nhau (máy tự động + mã sai) |
| M-17 | **ADM-010 trạng thái APP-004 "Draft" (A010:346) ↔ APP-004 "Chờ dev" (P004:37)** | A010:346 | Chỉ ghi nhận cho BA; không ảnh hưởng case |
| M-18 | **Sơ đồ DK: "Khách xác thực xong: nhập mã xác thực Zalo hoặc Google/Apple" (ảnh 04 bước 6) ↔ chữ "SĐT hoặc email … Gửi mã xác thực"** (có tab Email trên ảnh DK-01) | ảnh :565 vs :122 | Khớp; E-08 cần nhận mã cả kênh Zalo và email |

## 7. Ảnh hưởng chéo (rà chéo theo brief §3) — chỉ báo, **không sửa file khác**

1. **APP-002 (`P002:` v1.8 Outline ↔ v1.6 local ↔ `wiki/qa/features/APP-002/`)**
   - v1.8 đã đổi "90 ngày cố định" → Thời gian ghi nhận link của chiến dịch (P002:16, :187). Phân tích APP-002 trong wiki dựa trên **v1.6** (số dòng lệch ≈ +16: QT04 `P2:207` ↔ `P002:223`; 8C `P2:263` ↔ `P002:281`) → `wiki/qa/features/APP-002/01-requirement-analysis.md:58, :71`, `02-alignment-summary.md:27, :79, :85` cần đối chiếu lại khi APP-002 được chạy tiếp (không sửa ở đây).
   - **Mâu thuẫn chéo** (Q-18): `P002:281` "Chiến dịch tắt: không còn giảm giá cho đơn mới" + `P002:437` "người đã gắn chiến dịch giới thiệu được giảm giá ngay" ↔ `P004:313` "có quyền lợi xét một lần lúc tạo xong" ↔ `wiki/qa/features/APP-002/02-alignment-summary.md:85` (3c tắt chiến dịch lúc ở bước 2 → TB-01; Q-06 APP-002).
   - Điểm vào APP-002 `P002:187` còn nhắc "mã nhập tay trong 7 ngày sau đăng ký" → khớp APP-004 ngoài phạm vi (`P004:489`) — không mâu thuẫn.
   - AC-22…AC-27 phụ thuộc "trang chọn gói có giảm giá giới thiệu" của APP-002 (Status "Chờ dev", P004:506) → Blocked môi trường nếu chưa build.
2. **ADM-010 (`A010:`)** — N 0–180, "Đổi N chỉ áp lượt sau" (A010:191) khớp P004:248, :412; ô Thời gian ghi nhận link, Xem trước, TB-01…03: **không viết case** (ngoài phạm vi run). ADM-010 cũng "Chờ dev" (A010:36) → nếu chưa build, đặt N phải qua Dev (E-03).
3. **ADM-009 Ưu đãi đăng ký lần đầu** — không có test case trong repo (`wiki/qa/test-cases/ADM-00*.md` chỉ có ADM-002…005); không có dòng nào của ADM-002…005 nhắc chiến dịch giới thiệu (grep "giới thiệu" = 0 trong 4 file ADM). Không ảnh hưởng case hiện có.
4. **Case cũ (grep `wiki/qa/test-cases/`, trừ CẤM):** "mã giới thiệu", "link giới thiệu", "Giới thiệu bạn bè", "referral" = **0 kết quả** → **không có logic cũ bị lật** (vd "quay lại không qua link vẫn gắn", "ô mã khoá" chưa từng được test). Hit "giới thiệu" khác đều không liên quan (câu giới thiệu hồ sơ Zalo: `NR-THONG-TIN-TK-NHOM-CHUNG.md:89, :111, :121, :123`; "giới thiệu shop" `GONI-US4.md:496`; "màn giới thiệu" `APPLE-SIGNIN-IOS.md:458`).
5. **Liên quan trang đăng ký:** `wiki/qa/test-cases/APPLE-SIGNIN-IOS.md` (đăng nhập Apple **iOS**) — APP-004 là **web**, link mở app di động "chưa có" (P004:493) → không trùng; chỉ lưu ý nhánh Đăng nhập bằng Apple trên **web** phải test riêng (E-08), email Apple ẩn.
6. **Case NR-BOT-NOTI-DOI-GOI** (`wiki/qa/test-cases/NR-BOT-NOTI-DOI-GOI.md`): tin "Khách hàng mới đăng ký" (BNDK) là tính năng khác — không thấy tham chiếu nguồn đăng ký/người giới thiệu; không ảnh hưởng.

## 8. Điều kiện cần Dev / môi trường hỗ trợ → dự kiến **Blocked môi trường** (không phải Chờ Q)

Theo HB-081: Dev xác nhận **E-xx** TRƯỚC Phase 3 / trước lịch Round. Ước **~55/190 case (~29%)** phụ thuộc E-01…E-13 (≈25 case chỉ chạy được nếu có E-01 + E-02).

| E | Điều kiện | Case ước | Hệ quả nếu thiếu |
|---|---|---|---|
| E-01 | **Dựng thời gian:** Dev chỉnh "thời điểm bấm" / "hạn" của lượt bấm (hoặc đồng hồ giả lập) để dựng biên 09:59 / 10:01, quá hạn, 6 ngày/7 ngày, **180 ngày** | ~25 | Blocked môi trường: AC-02/03/04/08/10/24/32, TT-03, QT-02 biên |
| E-02 | Kích **Job** chuyển lượt quá hạn / người GT khóa → Hết hiệu lực (hoặc biết chu kỳ chạy) | ~8 | Blocked: AC-19/32, HN-03, TT-03 |
| E-03 | **Đặt N** cho chiến dịch (0, 1, 7, 30, 90, 180) — ADM-010 chưa build → Dev đặt trực tiếp | ~15 | Blocked: N=0, N biên, AC-07/08 |
| E-04 | Chiến dịch **mặc định / đối tác (có thành viên) / tắt / hết hạn / không giới hạn / kết thúc 31/01/2027**; thay chiến dịch (tắt rồi tạo mới); gỡ người GT khỏi đối tác; người GT chưa từng thuộc chiến dịch | ~20 | Blocked từng nhóm; AC-23…26, AC-28…30 |
| E-05 | **Khóa / mở khóa** người giới thiệu (trước khi bấm, giữa lúc đang ĐK) | ~5 | Blocked: AC-13/19, NL-01/04 |
| E-06 | **Máy tự động:** giả lập preview Zalo/Facebook/Messenger/bot trên link; link mở được từ ngoài mạng nội bộ; tiêu chí nhận biết (Q-09) | ~4 | Blocked: AC-20, NL-12, KL-10 |
| E-07 | **Nhiều trình duyệt / máy:** Chrome, Firefox, Edge, **Safari (macOS/iOS)**, cửa sổ ẩn danh, chặn lưu dữ liệu, xoá dữ liệu trang, đóng/tắt máy rồi mở lại; ≥ 2 trình duyệt đếm Chờ đăng ký | ~12 | Blocked: Safari, chặn lưu, 180 ngày (Q-08); AC-31/32 |
| E-08 | **Đăng nhập Google / Apple** trên web (tài khoản test "lần đầu"), **OTP** Zalo + email nhận được; SĐT/email/Google/Apple **đã có tài khoản** (AC-18, NL-05); kho tài khoản test dùng 1 lần + xoá/reset giữa case | ~10 | Blocked: AC-06/16/18, B-6 |
| E-09 | **Giả lỗi không ghi được lượt bấm** (QT-18/NL-02) + xem nhật ký lỗi hệ thống | ~3 | Blocked: NL-02 (cũng Chờ Q-03) |
| E-10 | **Gửi thẳng yêu cầu gắn** người giới thiệu cho TK đã có / TK khác (công cụ gọi trực tiếp) + **xem nhật ký** (Q-14) | ~4 | Blocked: AC-38, PQ-02 |
| E-11 | **Giả lỗi tải số liệu** Giới thiệu bạn bè (chặn mạng / lỗi hệ thống) để thấy NL-11 + Thử lại | ~3 | Blocked: AC-35, GT-05 |
| E-12 | **APP-002 giảm giá chưa build** → cách đọc cờ "có quyền lợi" (màn/báo cáo/ DB read-only) + chiến dịch % giảm > 0 (GA-06) | ~10 | Blocked: AC-03 vế quyền lợi, AC-22…27 |
| E-13 | **Seed số liệu** Giới thiệu bạn bè (Lượt mở 4, Chờ 2, Đã đăng ký 3-2-1) = tạo nhiều tài khoản/lượt bấm; **dữ liệu cũ** (CD-01 30 ngày, CB-DD01 90 ngày, TK gắn trước bản sửa không nguồn, lượt bấm cũ) | ~8 | Blocked: AC-31…33, TK-02 |

## 9. Ước lượng số case và chia part

**Ước ≈ 190 case** (khoảng 175–205), 4 part (bám tiền lệ 143–230 case/feature của run OUTLINE-2312/1712):

| Part | Nội dung | Mã chính | ≈ case |
|---|---|---|---|
| P1 | Ghi lượt bấm + trang đăng ký (DK-01…04) + hạn N × 24h + chiến dịch áp (mặc định/đối tác/không giới hạn/tắt/hết hạn) + N=0 + biên thời gian | QT-01/02/03/07/09/10/11/17/18, NL-01/02/03/12, AC-01/02/03/04/07/08/13/14/17/20/25, B-1…B-5b, DK, PRE/POST | ~58 |
| P2 | Nhớ trình duyệt (đóng/mở, ẩn danh, chặn lưu, Safari, nhiều trình duyệt) + gắn/nguồn/thay thế/Nhập mã/khóa/đã có tài khoản | QT-04/05/06/08/16, NL-04/05, AC-05/06/09…12/15/16/18/19/21, B-2a1/3a/5a/6a/6b/7b, TT-01…04 phần gắn | ~54 |
| P3 | Quyền lợi + Giới thiệu bạn bè (hạn chiến dịch, 5 thẻ, đếm, tooltip, lỗi Thử lại) + Job/Chờ đăng ký | QT-11/12/13/14/15, NL-11, AC-22…35, LP2, UI-01…09, TT-03, HN-03 | ~52 |
| P4 | Bảo mật / phạm vi dữ liệu + 10H + hiệu năng/triển khai/dữ liệu cũ + a11y (≤ 4) + exploratory + regression | AC-36/37/38, PQ-01…03, KL-01…11, TP-01, HN-01/02, TK-01…05, QH | ~30 |

Phân bổ gần đúng: nhóm A ≈ 70% · nhóm B (ĐO & GHI / QA bổ sung) ≈ 30% · `Chờ Q-nn` ≈ 13–16 · Blocked môi trường ≈ 55 (§8).

## 10. Kết quả phân loại (output cho parent)

```yaml
status: high-risk-confirmed
featureId: "APP-004"
lane: high-risk
flags: [data-integrity, security-test, regression-scope, cross-service-e2e, multi-tenant-isolation, flaky-risk]
hardGatesTriggered: [security-test, cross-service-e2e, data-integrity]   # data-integrity: đề xuất (điểm biên); multi-tenant-isolation giữ ở mức flag
testDepth: "Happy/Edge/Error đủ 38 AC + QT01-18 + NL + 10H; +exploratory +a11y (≤4 case B) +automation regression (design); confirm scope với Hồng"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Gắn người giới thiệu một lần (quyết định hoa hồng/giảm giá) theo hạn N×24h trên nhiều trình duyệt, xuyên Admin–App–IdP–Job–APP-002; AC 'Phạm vi dữ liệu' đòi test rò rỉ. 6 flag, hard gate security-test + cross-service-e2e (+ data-integrity đề xuất)."
nextAction:
  - "high-risk-pending-confirmation → parent DỪNG xin Hồng xác nhận (§11); theo tiền lệ 17/12 chọn shift-left Phase 2–3, case phụ thuộc Q chặn ghi Chờ Q-nn"
  - "Dev xác nhận E-01…E-13 (nhất là E-01, E-02, E-03, E-04, E-12) TRƯỚC Phase 3 (HB-081)"
  - "Q-01, Q-03 (+ Q-02, Q-12, Q-16 hẹp) gửi BA song song; Q-08/09/10/15 gửi Dev"
```

## 11. Điểm cần Hồng quyết

1. **Hard gate:** giữ `security-test` + `cross-service-e2e` (chắc); **có châm `data-integrity` không?** (đề xuất châm: gắn một lần, bất khả đảo, quyết định tiền hoa hồng/giảm giá); `multi-tenant-isolation` giữ flag (spec tự thay bằng "Phạm vi dữ liệu").
2. **a11y có** (≤ 4 case nhóm B) — đề xuất đúng mặc định high-risk có UI.
3. **Shift-left Phase 2–3** như tiền lệ 17/12 + 23/12: case phụ thuộc Q-01/03/02/12/16 viết đủ, Expected `Chờ Q-nn`; Q-08/09/10/15 (⏳ Dev) viết theo chữ, không chờ.
4. **Duyệt GA-01…GA-14** (đặc biệt GA-01 seed thời gian thay ví dụ ngày; GA-06 quyền lợi quan sát qua APP-002/kênh Dev).
5. **Chấp nhận Blocked môi trường ~29%** nếu Dev không cấp E-01/E-02/E-12 — hay yêu cầu Dev xác nhận hook trước Phase 3.
6. **Q-18 chéo APP-002** (giảm giá sau khi chiến dịch tắt) — gửi BA cả hai feature, không sửa file APP-002.
7. **Q-11** (tên miền link) — chấp nhận GA-08 (không so tên miền).

## 12. Lịch sử

| Ngày | Ai | Nội dung |
|---|---|---|
| 24/12/2026 | qa-intake-classifier | Tạo intake APP-004 (GNLK) từ Outline v1.2: 128 mã chính + 12 mã phụ, AC-01…38 gán, 18 Q, 14 GA đề xuất, 13 E-xx, ~190 case / 4 part. Status high-risk-pending-confirmation. |
| 24/12/2026 | qa-test-planner | Hồng xác nhận high-risk (brief OUTLINE-2412 §6): status → high-risk-confirmed; hard gate security-test + cross-service-e2e + data-integrity, a11y ≤ 4 case B, duyệt GA-01…GA-14 (GA-03 thay Q-02; GA-07 thống nhất Q-12 chỉ còn Chờ vế quyền lợi / kiểm mã). Sửa 2 lỗi nhỏ: §4 Q-11 cột "Căn cứ" `:551-553 (ảnh)` → "P004:115 vs ảnh sơ đồ 01 (:185) và GT-01 (:593)"; §7 mục 1 "trang chọn gió" → "trang chọn gói". Plan: `wiki/qa/test-plans/TP-APP-004.md` (bổ sung E-14, E-15). |
| 24/12/2026 | qa-test-planner | Sau gộp Phase 3 (file case `wiki/qa/test-cases/APP-004.md`, 169 case): (1) sửa §2.3 AC-38 Trace "KL-10" → **KL-07** — xác minh ở nguồn: 10H `P004:410` "Không gắn người giới thiệu cho tài khoản đã có (Quy tắc 09)" = KL-07; `P004:413` "Không đếm lượt mở của máy tự động" = KL-10; TP §5.3 SEC-3 và part P4 đã dùng KL-07; (2) yaml §10 `status` → high-risk-confirmed (khớp frontmatter). Không sửa phần khác (ước 190 case / E-01…E-13 của INTAKE giữ làm tham chiếu Phase 1; số thực ở TP §7.1, §3.2). |
| 24/12/2026 | qa-test-planner | Sửa theo review loop 0 (m-13): §4 thêm **Q-19…Q-26** (do writer nêu ở Phase 3; căn cứ dòng như file case; Q-25 ghi Hồng chốt 24/12 giữ giả định + nhãn `[giả định Q-25]`), tiêu đề §4 → Q-01…Q-26, tổng 26 Q (21 không chặn). Không sửa phần khác. TP đồng bộ: S2a / S2b, S3 / S4 sau S2b, ID gộp mới (A 134 / B 35). |
| 24/12/2026 | qa-test-planner | Tách S1 theo review loop 1 (N-2): §4 **Q-15 → "Chặn cục bộ (hẹp, ⏳ Dev)"** (khớp file case + TP §8: 1 case Chờ `[GNLK_129]`); dòng tổng đếm lại = **6 chặn cục bộ (Q-01, Q-03, Q-02, Q-12, Q-15, Q-16), 20 không chặn** (26 − 6). Không sửa phần khác. TP §3.3 đồng bộ: S0 T−4 sáng, S0a…S0g, S1 rút gọn, Round T−4 → T+1. |
