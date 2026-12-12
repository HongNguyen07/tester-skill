---
featureId: ADM-004
caseCode: CDGG
title: "[ADM-004] Cấp điểm GOni theo gói (Gopany Admin web + phía doanh nghiệp mua gói)"
sourceDoc: "tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 004 - Cấp điểm GOni theo gói - thanhnt - 12-12-2026.md (v1.1, Status 'Chờ dev', 626 dòng; 15 quy tắc, 36 tiêu chí nghiệm thu dạng checklist (mục 11), 6 luồng phụ, 8 ngoại lệ, 3 toast TB-01..03, 1 thông báo đẩy PU-01; mục 14 'không còn câu hỏi nghiệp vụ mở'; 8D / 9 = N/A)"
specDependencies: "ADM-003 (Điểm GOni / người dùng của gói; Luồng phụ 02 đặt lại số dư, RB04) · ADM-002 (kỳ 1–12 tháng) · ADM-005 (số điểm theo tác vụ; nhãn 'Dùng Goni' trong lịch sử) · ADM-006 / ADM-007 (CHƯA có spec) · luồng thanh toán QR (CHƯA có spec) · docs/00–08 · Nguồn/ (Trả lời Cấp điểm GOni, Kiểm chứng Điểm GOni, Phiếu hỏi dev ADM-002..004)"
uiReference: "KHÔNG có thiết kế: A004:33, A004:427-433 ('Thiết kế: chưa có'; mục Điểm GOni, hộp thoại Điều chỉnh, ô 'Cộng Điểm GOni của gói' đều 'Chưa có' mã node) → chỉ kiểm chữ + hành vi theo mô tả; có sơ đồ BPMN (so-do/ADM - 004) nhưng không dùng làm nguồn kỳ vọng"
outline: "chưa có đường dẫn"
createdBy: QA
createdAt: 2026-12-12
updatedBy: QA
updatedAt: 2026-12-12
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực → tiếp Phase 2–3 shift-left
lane: high-risk
---

# INTAKE — ADM-004 Cấp điểm GOni theo gói

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case. Run /qa-orchestrator 12/12/2026 cho ADM-002…ADM-005; file này chỉ của ADM-004.
> **Quy ước trích dẫn:** `A004:<dòng>` = spec ADM-004 (dòng thật của file; dùng số dòng này, không dùng số dòng khi dump). Quy tắc nn ở dòng 304+nn (Quy tắc 01 `A004:305` … Quy tắc 10 `A004:319`; Quy tắc 11–15 `A004:325-329`). Tiêu chí nghiệm thu (mục 11, không đánh số trong spec) **QA tự đánh AC01…AC36 theo thứ tự xuất hiện** (bảng §2.2) — writer dùng đúng mã này trong Trace. `A002:` / `A003:` / `A005:` = spec ADM-002 / 003 / 005 cùng thư mục. `DOCnn:` = `docs/nn-*.md`. `NG-CD:` = Nguồn "Trả lời câu hỏi Cấp điểm GOni", `NG-KC:` = Nguồn "Kiểm chứng Điểm GOni trên app và admin", `NG-PH:` = Nguồn "Phiếu hỏi dev - ADM-002 đến ADM-004". `US3:` / `US4:` = `tailieu/[GONI] US3…` / `US4…`; `US7:` = story US7 EPIC-SĐT trong thư mục export (2).
> **Quy ước project đã áp dụng:** (1) Không FEAT spine, không `.project-config.yml` → config inline (`wiki/qa/features/ADM/_brief-orchestrator.md`); featureId = `ADM-004`, mã case `CDGG`, tiền tố trích `A004:`; không claim, không tick FEAT §4.4. (2) 🔴 gạch ngang = đã bỏ, không viết case; ⏳ = chờ dev → viết theo đề xuất BA (CH-ADM-054 / 055 / 056 là ⏳ của spec này; **không có câu BA mở**). (3) Mục 12 *Ngoài phạm vi*, 8D, 9 → không case; không có contract API, không mã lỗi kỹ thuật (CH-CHUNG-002 chưa chốt). (4) PC-SP-01: thao tác thành công KHÔNG toast (A004:144, :154, :463; DOC01:134) — bản dev còn toast thì kỳ vọng đúng spec là không có. (5) Quy tắc có trong bảng quy tắc mà không có AC riêng → **nhóm A** (Expected đúng chữ spec, Trace "Quy tắc nn"); nhóm B chỉ cho phần phụ thuộc Q / chỉ đo được. (6) Q chặn một nhóm → Expected `Chờ Q-nn`, Note "KHÔNG tính phủ"; Q chặn rộng → giả định minh bạch GA-nn (§9), không `Chờ` hàng loạt. (7) Không nạp `qa-testcase-mobile`; case bảo mật mô tả bằng lời, không viết payload nguyên dạng.

## 1. Nguồn và AC-source (B1)

### 1.1 AC-source

- **AC-source = ADM-004**: mục 11 *Tiêu chí nghiệm thu* (36 checklist, `A004:517-569`) + mục 3 Luồng chính / Luồng phụ / Ngoại lệ (`A004:105-195`) + mục 5 bảng 8 ngoại lệ (`A004:288-295`) + mục 6 Quy tắc 01–15 (`A004:305-329`) + mục 7 trạng thái (`A004:339-358`). Ví dụ số nằm ngay trong AC / luồng phụ (`A004:224`, `:246`, `:257`) → đủ để suy ra kỳ vọng định lượng. **Không `blocked-no-ac`.**
- **Tình trạng spec:** v1.1 "Chờ dev"; Dev assignee "Chưa giao" (`A004:26`, `:30`); mục 14 "Không còn câu hỏi nghiệp vụ mở" (`A004:601`) **nhưng 3 câu kỹ thuật ⏳ vẫn Mở** (CH-ADM-054 / 055 / 056, `DOC08:71-73`, `NG-PH`) và nhiều khoảng trống ở §4 dưới đây (không chặn "viết", chặn "kỳ vọng cụ thể" ở từng điểm). Số tiêu chí thực đếm là **36**, không phải ~39 (đã đếm từng dòng `A004:518-524` 7 · `:527-530` 4 · `:533-535` 3 · `:538-539` 2 · `:542-547` 6 · `:550-551` 2 · `:554-555` 2 · `:558-564` 7 · `:567-569` 3).
- **Bản chất feature:** gần như toàn bộ là **hành vi nền (hệ thống tự chạy theo sự kiện thanh toán và theo thời gian)**; phần có màn hình của QA chỉ là **Gopany Admin**: mục *Điểm GOni* ở chi tiết doanh nghiệp (số dư, hạn dùng, gói, số người dùng, bảng Lịch sử giao dịch), hộp thoại *Điều chỉnh điểm GOni* và ô *Cộng Điểm GOni của gói* trong hộp thoại *Đổi gói* (`A004:426`). Phía doanh nghiệp: không màn mới ở spec này, số dư hiện ở trang Goni thuộc ADM-006 (`A004:425`) — **hiện bản dev chưa có khái niệm điểm** (`NG-KC:8`: trang Goni chỉ có "0/30 lượt") → kiểm phía app chỉ được ở PU-01 + bấm mở trang Goni, còn "số dư mới hiện ở trang Goni" `Chờ ADM-006` (Q-17, GA-11).
- **Tài liệu chưa có:** thiết kế UI (`A004:427-433`); đặc tả thanh toán QR (`A004:33`, `:580`, `:591`) — trigger của Luồng chính; ADM-006 (trừ điểm, hiện số dư, chuông 20%); ADM-007 (điểm mua lẻ); gói Enterprise; ADM-001 chỉ có Reverse REPORT. → Q-05 (công cụ giả lập sự kiện thanh toán / thời gian) là Q môi trường quan trọng nhất.
- **Quy tắc không có AC riêng (case nhóm A, Trace "Quy tắc nn"):** Quy tắc 01 (không đụng điểm mua lẻ — chỉ AC05 chạm), 03 (số dư thuộc workspace — chỉ AC26 chạm), 07 (đặt = số cấp, không cộng dồn — AC04 chạm), 12 vế *lý do tối đa 255 ký tự* và *hạn dùng giữ nguyên* (AC19 chạm), 14 (giao dịch không sửa / không xoá; trường của giao dịch; Nhật ký hoạt động — chỉ AC19 nhắc Nhật ký), 15 (quyền — AC23 / AC24 chạm), 10B (bảng lịch sử: sort / filter / 20 dòng / màu / rỗng / lỗi tải), 10C (hộp thoại: mặc định Cộng, chỉ nhận chữ số, bộ đếm 255, không đóng khi bấm ngoài), mục 15 (thời gian chạy tác vụ định kỳ "vài phút"), mục 16 (phát hành: backfill số dư, rollback). Chi tiết §2.3.

### 1.2 Spec / tài liệu liên quan đã đọc (chỉ phần dẫn)

| Tài liệu | Dùng để |
|---|---|
| ADM-003 (`A003:`) | Điểm GOni / người dùng của gói (`A003:266`); **sửa điểm gói → đặt lại số dư mọi doanh nghiệp đang dùng gói = Điểm mới × số người dùng đã mua, hạn giữ nguyên, điểm mua lẻ không đổi** (`A003:282`, RB04 `DOC05:30`); "doanh nghiệp đang dùng gói" = gói hiện tại là gói này **và còn hạn** (`A003:284`); cùng thành công hoặc cùng không (`A003:285`); PU-01 của ADM-003 (`A003:287`, `:424-425`); gói cũ mặc định 0 điểm, nhập trước khi bật trừ điểm (`A003:297`); nếu phát hành ADM-003 trước ADM-004 thì hộp thoại xác nhận ẩn (`A003:555`); AC đặt lại (`A003:458`) |
| ADM-002 (`A002:`) | Kỳ = 1–12 tháng, chọn trong ô, không gõ tay (`A002:344`); kỳ có gói dùng thì khoá Số tháng, không xoá (`A002:358`); app khách gia hạn theo số tháng của kỳ — **chưa có spec** (`A002:670`) |
| ADM-005 (`A005:`) | Bộ *Tác vụ Goni* dùng ở lịch sử điểm "Dùng Goni" (`A005:267`, `:448`); số điểm đã trừ lưu cứng (`A005:283`); phát hành mỗi tác vụ 1 điểm (`A005:234`) — ADM-004 chỉ hiển thị nhãn, dòng "Dùng Goni" do ADM-006 sinh |
| docs/05 | RB04 (sửa kéo theo), **RB05 hết hạn cùng kỳ, không lấy lại được** (`DOC05:31`), RB06 số dư không âm (`DOC05:32`) |
| docs/06 (dbml) | Mô hình tham khảo (không phải nguồn kỳ vọng): bảng số dư chỉ có **một** cột "Điểm chờ hiệu lực" + "Ngày bắt đầu chờ" (`DOC06:49-50`), "Ngày vào gói Miễn phí" mốc chu kỳ (`DOC06:51`), 10 *Loại giao dịch điểm* (`DOC06:55-66`) |
| docs/07 | 2 sự kiện PU-01 cùng mã ở ADM-003 và ADM-004 (`DOC07:19-20`); **cả hai "khác quy ước chung — PM, anh Thành duyệt"** (`DOC07:31-32`) |
| docs/01, docs/02, docs/04, docs/08 | Thành công không toast, lỗi toast 8 giây (`DOC01:134`); kiểm quyền mọi thao tác, vai trò Admin / PO / Tester (`DOC01:131-132`); Nhật ký hoạt động (`DOC01:135`); UTC+7 `dd/mm/yyyy hh:mm` (`DOC01:108`); thuật ngữ (`DOC02:28-37`); quyền mới (`DOC04:17`); sổ câu hỏi CH-ADM-035…056 (`DOC08:52-73`) |
| Nguồn/ | `NG-CD` (câu trả lời BA CH-ADM-035…053 nguyên văn); `NG-KC` (bản dev: trang Goni chưa có điểm; hạn mức phiên 5 giờ tính theo tài khoản `NG-KC:9`; phân bố gói Free 356 `NG-KC:12`); `NG-PH` (3 câu ⏳ của ADM-004, cột Trả lời trống) |
| US3 / US4 / EPIC-SĐT US7 | Giao chéo hạn mức ↔ điểm — §4.4 |

## 2. Trục truy vết

### 2.1 Quy tắc nghiệp vụ (trục chính) — 15 quy tắc + trạng thái

| QT | Nội dung rút gọn | Dòng | AC chạm |
|---|---|---|---|
| 01 | 2 loại điểm: theo gói (hết cùng kỳ) / mua lẻ (ADM-007); ADM-004 không đụng điểm mua lẻ | `A004:305` | AC05 (gián tiếp) |
| 02 | Điểm cấp = Điểm GOni / người dùng × **số người dùng của gói đã mua** (không phải số thành viên đang có) | `A004:306` | AC01, AC03, AC15 |
| 03 | Mọi gói (Miễn phí, Cơ bản, Mở rộng, Tùy chỉnh / Enterprise): số dư thuộc **workspace**, thành viên dùng chung | `A004:307` | AC26 |
| 04 | Điểm theo gói hết hạn đúng lúc kỳ kết thúc (gói hết hạn **hoặc bị thay bằng gói khác**); về 0, giao dịch Hết hạn; không chuyển kỳ / gói sau | `A004:313` | AC04, AC09, AC10 |
| 05 | Cấp **một lần** cho trọn kỳ ngay khi thanh toán QR xác nhận + gói kích hoạt; gói năm cấp đủ cả năm; không cấp lúc tạo đơn | `A004:314` | AC01, AC02, AC03 |
| 06 | Kích hoạt gói + cấp điểm cùng thành công hoặc cùng không; mỗi đơn chỉ cấp một lần (theo mã đơn) | `A004:315` | AC06, AC07 |
| 07 | Cấp = **đặt** số dư = số cấp (không cộng vào số cũ); ngoại lệ mua thêm người dùng là cộng | `A004:316` | AC04 |
| 08 | Gia hạn cùng gói: kỳ cũ hết thì điểm cũ mất; kỳ mới bắt đầu mới cấp đủ; gia hạn sớm → khoản **Chờ hiệu lực**, không cộng ngay | `A004:317` | AC08 |
| 09 | Gói Miễn phí: khi vào gói và mỗi 30 ngày kể từ ngày vào gói → **đặt lại** = Điểm Free / người × số người dùng gói Free, hạn 30 ngày | `A004:318` | AC12–AC14 |
| 10 | Mua thêm người dùng giữa kỳ: cộng đủ Điểm / người × số người thêm, không chia theo ngày còn lại, hạn giữ nguyên; bớt người không trừ | `A004:319` | AC15, AC16 |
| 11 | Đổi gói tay: ô **Cộng Điểm GOni của gói** mặc định tắt; tắt = không đụng số dư / hạn; bật = cấp như mua gói (hết hạn điểm cũ, đặt mới, hạn = hết kỳ mới) | `A004:325` | AC17, AC18 |
| 12 | Điều chỉnh tay: Cộng / Trừ, nguyên ≥ 1, **lý do bắt buộc ≤ 255**, chỉ điểm theo gói, hạn giữ nguyên, trừ không âm | `A004:326` | AC19–AC22 |
| 13 | Cấp, gia hạn, hết hạn, đặt lại Free, thêm người dùng, đổi gói tay: **không** chuông / push riêng; **chỉ điều chỉnh tay gửi PU-01** | `A004:327` | AC11, AC27–AC30 |
| 14 | Mọi thay đổi số dư ghi 1 giao dịch (loại, ± điểm, số dư sau, hạn, nguồn, lý do, thời gian); không sửa / xoá; điều chỉnh tay + đổi gói tay ghi thêm Nhật ký hoạt động | `A004:328` | (AC19 phần Nhật ký) |
| 15 | 2 quyền mới: **Xem điểm GOni của doanh nghiệp**, **Điều chỉnh điểm GOni** (gồm ô Cộng điểm khi đổi gói); hệ thống kiểm ở mọi thao tác | `A004:329` | AC23, AC24 |
| Trạng thái | Khoản điểm theo gói: **Hiệu lực · Chờ hiệu lực · Hết hạn** (bảng + sơ đồ) | `A004:339-358` | AC08, AC09, AC36 |

### 2.2 Tiêu chí nghiệm thu (mục 11) → Quy tắc / luồng

| AC (QA đánh) | Dòng | Kịch bản rút gọn | Quy tắc / luồng | Ghi chú |
|---|---|---|---|---|
| AC01 | `:518` | Mở rộng tháng 3 người (1.000/người), thanh toán 10:00 12/12/2026 → số dư 3.000, hạn **11/01/2027**; giao dịch "Mua gói Mở rộng" +3.000 | QT02, 05, 07 · LC | **Q-01** (cách tính hạn) |
| AC02 | `:519` | Tạo đơn chưa thanh toán → số dư không đổi | QT05 · 10H | |
| AC03 | `:520` | Gói năm 12.000/người, 1 người → 12.000 ngay, hạn hết năm | QT05 | Q-01 |
| AC04 | `:521` | Miễn phí còn 50, mua Cơ bản 1.000 → "Hết hạn" −50 rồi "Mua gói" +1.000 → 1.000 | QT04, 07 | Q-10 (mua giữa kỳ trả phí) |
| AC05 | `:522` | Gói 0 điểm → số dư 0, giao dịch "Mua gói" 0 điểm; điểm mua lẻ còn nguyên | QT01 · 3a | **Q-15** (0 điểm hiển thị) |
| AC06 | `:523` | Sự kiện xác nhận cùng đơn gửi 2 lần → chỉ 1 giao dịch "Mua gói" | QT06 · NL08 | Q-05, Q-07 |
| AC07 | `:524` | Lỗi ghi điểm (giả lập) → gói cũng không kích hoạt; thử lại thành công thì có đủ cả hai | QT06 · NL01 | **⏳ CH-ADM-054**; cần fault-injection (Q-05) |
| AC08 | `:527` | Kỳ hết 12/01 còn 800; gia hạn 05/01 → tới 12/01 vẫn 800; 13/01 00:00 → "Hết hạn" −800, "Gia hạn" +3.000, hạn 12/02 | QT08 · LP01 | **Q-01, Q-04, Q-06** |
| AC09 | `:528` | Kỳ hết không gia hạn → "Hết hạn" toàn bộ, rơi về Free, "Điểm gói Miễn phí" +200 | QT04 · LP02 | Q-06, Q-08 |
| AC10 | `:529` | Gói năm còn 5.000 lúc hết năm → về 0, không chuyển sang gói sau | QT04 | Q-06 |
| AC11 | `:530` | Không chuông / push nào khi cấp, gia hạn, hết hạn | QT13 | |
| AC12 | `:533` | Tạo workspace 10/12/2026 (Free 200/người, 1 người) → 200, hạn 09/01/2027 | QT09 · LP03 | Q-08 |
| AC13 | `:534` | Còn 50 tới 09/01/2027 → đặt lại 200 (không phải 250), hạn 08/02/2027 | QT09 | Q-08 (giao dịch nào) |
| AC14 | `:535` | Rơi về Free ngày 13/01 → chu kỳ tính từ 13/01, lần đặt lại kế 12/02 | QT09 | |
| AC15 | `:538` | Tùy chỉnh 5.000/người, 4 người, còn 2.000; thêm 2 người khi còn 15/30 ngày → 12.000, hạn không đổi | QT10 · LP04 | Q-04 (khoản chờ), Q-20 |
| AC16 | `:539` | Bớt 1 người → số dư không đổi | QT10 | |
| AC17 | `:542` | Đổi gói tay sang Mở rộng 3 người, ô **tắt** → gói đổi, số dư + hạn giữ nguyên, **không có giao dịch điểm** | QT11 · LP05 | **Q-03** (vênh QT04) |
| AC18 | `:543` | Đổi gói tay, bật ô → xem trước "… đặt thành 3.000 điểm, hết hạn ngày …"; lưu → "Hết hạn" điểm cũ, "Đổi gói Mở rộng (quản trị viên)" +3.000 | QT11 | **Q-02** |
| AC19 | `:544` | Điều chỉnh Cộng 500 lý do "Bù lỗi" → +500, hạn không đổi; lịch sử "Điều chỉnh: Bù lỗi" +500 kèm email QTV; Nhật ký có dòng | QT12, 14 · LP06 | Q-16 |
| AC20 | `:545` | Trừ 5.000 khi số dư 1.200 → "Số điểm trừ vượt số dư hiện có (1.200). Vui lòng nhập số nhỏ hơn." | QT12 · NL07 | |
| AC21 | `:546` | Lý do trống → "Lý do không được để trống." | NL05 | |
| AC22 | `:547` | Số điểm 0 hoặc 1.5 → "Số điểm không hợp lệ. Vui lòng nhập số nguyên từ 1." | NL04 | Q-11 |
| AC23 | `:550` | Không quyền **Xem** → không thấy mục Điểm GOni | QT15 · 10E | |
| AC24 | `:551` | Có Xem, không **Điều chỉnh** → không thấy nút Điều chỉnh, không thấy ô Cộng điểm khi đổi gói | QT15 · 10E | Q-13 |
| AC25 | `:554` | Điều chỉnh workspace A không đổi số dư B; chủ B không nhận PU-01 | QT03 · multi-tenant | |
| AC26 | `:555` | Mọi thành viên workspace A thấy cùng một số dư (trang Goni — ADM-006) | QT03 | **Chờ ADM-006** (Q-17, GA-11) |
| AC27 | `:558` | Điều chỉnh thành công → **không** toast; chủ không mở app nhận push "Điểm GOni đã được điều chỉnh" · "‹Tên›: +500 điểm. Số dư hiện là 3.500 điểm." + chuông; bấm mở app.gopany.com/goni | QT13 · PU-01 | Q-12 |
| AC28 | `:559` | Chủ đang mở app → chỉ chuông; âm thanh theo cấu hình thông báo | PU-01 | |
| AC29 | `:560` | Đã tắt push loại này, hoặc chưa cấp quyền thông báo → chỉ chuông | PU-01 | |
| AC30 | `:561` | Hai lần điều chỉnh +500, −200 trong 5 phút → một thông báo "+300 điểm. Số dư hiện là …" | PU-01 gộp | Q-12 |
| AC31 | `:562` | Lỗi hệ thống khi điều chỉnh → toast TB-02, tự tắt 8 giây, dữ liệu còn nguyên | NL03 | |
| AC32 | `:563` | Lỗi hệ thống khi đổi gói → toast TB-01 | NL03 | |
| AC33 | `:564` | Mất quyền khi hộp thoại mở → toast TB-03, hộp thoại đóng | NL06 | Q-19 |
| AC34 | `:567` | Bấm **Điều chỉnh** hai lần liên tiếp → một giao dịch | idempotency | |
| AC35 | `:568` | Goni trừ điểm đúng lúc QTV trừ tay → không số dư âm; lần trừ tay thiếu số dư bị Ngoại lệ 07 | QT12 · RB06 | **Cần ADM-006** (Q-05, Q-17) |
| AC36 | `:569` | Sửa Điểm GOni của gói (ADM-003) khi workspace có khoản chờ hiệu lực → khoản chờ giữ số cấp lúc thanh toán (📌), không bị đặt lại | QT08 × ADM-003 RB04 | **Q-04** |

### 2.3 Quy tắc / phần có trong spec nhưng không có AC riêng

| # | Phần | Dòng | Xử lý |
|---|---|---|---|
| N1 | QT01 không đụng điểm mua lẻ (mọi luồng: cấp, hết hạn, đặt lại, điều chỉnh, đổi gói) | `A004:305`, `:490` | Nhóm A; **ADM-007 chưa có** → dev seed điểm mua lẻ để quan sát (Q-05) |
| N2 | QT07 đặt ≠ cộng dồn (Mua gói khi số cũ còn > 0 qua mọi đường) | `A004:316` | Nhóm A |
| N3 | QT12 lý do 1–255 ký tự (biên 254 / 255 / 256; bộ đếm 255); hạn dùng giữ nguyên (cả khi Cộng / Trừ); chỉ tác động điểm theo gói | `A004:326`, `:376`, `:453` | Nhóm A (biên: 255 hợp lệ, 256 → hành vi chưa nói → Q-19) |
| N4 | QT14 giao dịch bất biến + đủ trường (loại, ± điểm, số dư sau, hạn, nguồn, lý do, thời gian); không UI sửa / xoá; Nhật ký hoạt động cho điều chỉnh + đổi gói tay | `A004:328`, `:489` | Nhóm A; chữ dòng Nhật ký → Q-16 |
| N5 | 10B bảng lịch sử: 6 cột, sort Thời gian (mặc định mới nhất trên cùng), filter khoảng ngày + Loại nhiều lựa chọn, 20 dòng/trang, "+3.000" xanh / "−800" đỏ, rỗng "Chưa có giao dịch điểm nào.", lỗi "Không tải được lịch sử điểm." + Thử lại | `A004:437-449`, `:279` | Nhóm A (không có AC) |
| N6 | 8B 10 loại giao dịch + nhãn hiển thị ("Mua gói ‹Tên gói›", "Gia hạn ‹Tên gói›", "Hết hạn", "Điểm gói Miễn phí", "Đặt lại điểm gói Miễn phí", "Thêm ‹n› người dùng", "Đổi gói ‹Tên gói› (quản trị viên)", "Điều chỉnh: ‹lý do›", "Cập nhật điểm gói ‹Tên gói›", "‹Loại tác vụ›") | `A004:383-394` | Nhóm A; "Dùng Goni" / "Cập nhật điểm gói" do ADM-006 / ADM-003 sinh |
| N7 | 10C hộp thoại Điều chỉnh: Cộng / Trừ (mặc định Cộng), Số điểm chỉ nhận chữ số, Lý do nhiều dòng + bộ đếm, dòng xem trước, Huỷ / Điều chỉnh, **không đóng khi bấm ra ngoài**; hộp thoại Đổi gói thêm ô (mặc định tắt) | `A004:453-455` | Nhóm A |
| N8 | 10E quyền: mục Điểm GOni / nút Điều chỉnh / ô Cộng điểm (cần **Đổi gói doanh nghiệp + Điều chỉnh điểm GOni**) | `A004:474-480` | Nhóm A; đổi vai trò có hiệu lực ngay ở thao tác kế (`DOC01:132`) |
| N9 | 3a gói Điểm/người = 0 → vẫn hết hạn điểm cũ, đặt 0, giao dịch Mua gói 0 điểm (AC05 phủ nhánh mua; nhánh gia hạn / đổi gói bật với gói 0 điểm không có AC) | `A004:156-159` | Nhóm A (nhánh không AC → B nếu Expected chỉ suy ra) |
| N10 | Mục 15: số dư luôn là số mới nhất (không hiện số cũ); tác vụ tự chạy "chậm nhất vài phút" sau mốc; dồn nhẹ 00:00 khi nhiều kỳ hết cùng ngày | `A004:611-612` | Nhóm A (dung sai → GA-02) |
| N11 | Mục 16: **backfill** mọi workspace khi phát hành (gói trả phí còn hạn → Điểm × số người dùng đã mua, hạn = ngày hết kỳ; Free → điểm Free, chu kỳ 30 ngày từ ngày phát hành), làm **sau** khi nhập Điểm GOni cho mọi gói Đang bán; quay lại bản cũ: ngừng cấp + ngừng hết hạn, giữ lịch sử; trước khi bật ADM-006 chỉ ghi số dư | `A004:621-626` | Nhóm A (verify trên môi trường dựng sẵn) — loại giao dịch backfill chưa có (Q-09) |
| N12 | 10H danh sách "Không được làm" (8 điều) | `A004:484-491` | Mỗi điều = 1 case phủ định, Trace theo QT tương ứng |
| N13 | Ngoại lệ 06 (mất quyền): nút Điều chỉnh / ô tương ứng ẩn + Nhật ký ghi *Yêu cầu ghi* bị từ chối | `A004:293`, `:169-171`, `:187-189` | AC33 chạm toast + đóng hộp thoại; phần ẩn nút / Nhật ký là nhóm A |

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Có? | Cơ sở |
|---|---|---|
| `data-integrity` | **CÓ** | Số dư điểm của workspace = tài sản đã trả tiền (đặt / cộng / hết hạn / đặt lại; **RB05 "không lấy lại được"** `DOC05:31`); sổ giao dịch bất biến (QT14); cấp trùng theo mã đơn (QT06); không âm (RB06); **migration backfill** (mục 16); khớp `Số dư sau` từng dòng |
| `security-test` | **CÓ** | 2 quyền mới (Xem / Điều chỉnh), ô Cộng điểm cần 2 quyền, kiểm quyền ở **mọi thao tác** (QT15, `DOC01:132`), thu hồi quyền khi hộp thoại mở (NL06), rò rỉ dữ liệu điểm sang người không có quyền Xem |
| `regression-scope` | **CÓ** | Chạm hộp thoại **Đổi gói doanh nghiệp đang chạy** (thêm ô); tương tác ADM-003 (đặt lại RB04, trang chọn gói); luồng thanh toán QR kích hoạt gói; mọi luồng đổi gói / gia hạn hiện có |
| `cross-service-e2e` | **CÓ** | Thanh toán QR (xác nhận → kích hoạt gói → cấp điểm, cùng giao dịch) ↔ tác vụ định kỳ (hết kỳ, Free 30 ngày) ↔ Gopany Admin ↔ push / chuông tới app khách ↔ trang Goni (ADM-006) |
| `multi-tenant-isolation` | **CÓ** | Số dư theo workspace; điều chỉnh A không đổi B, chủ B không nhận PU-01 (AC25); phạm vi dữ liệu "thay cho Multi-tenant Isolation" (`A004:553`) |
| `flaky-risk` | **CÓ** | Phụ thuộc thời gian / async: 00:00 hết kỳ, +30 ngày Free, gộp thông báo 5 phút, tác vụ định kỳ "vài phút", bấm 2 lần, trừ đồng thời, sự kiện thanh toán đến lặp / đồng thời |
| `no-ac-source` | KHÔNG | 36 AC + 15 quy tắc + 6 luồng phụ + 8 ngoại lệ |

Số flag (ngoài `no-ac-source`): **6** → **≥ 4 → lane high-risk**. **Hard gate chạm: 4/4** — `data-integrity`, `security-test`, `cross-service-e2e`, `multi-tenant-isolation`. **Ghi chú trung thực:** đây là công cụ quản trị nội bộ (admin.gopany.test, không phải ứng dụng người dùng cuối) nên `multi-tenant-isolation` đúng nghĩa "workspace A không rò sang B" chứ không phải tenant theo hạ tầng; đọc chặt rubric vẫn chạm vì số dư / thông báo gắn theo workspace và spec tự đặt mục "Phạm vi dữ liệu" (`A004:553`). **Lane không phụ thuộc cách diễn giải** (6 flag ≥ 4; `data-integrity` và `security-test` chạm cả khi đọc chặt). **Cần Hồng xác nhận:** (a) giữ 4 gate hay hạ `multi-tenant-isolation` về flag; (b) giữ `data-integrity` cho "số dư điểm" (sổ ghi theo tiền).

**Gate high-risk:** parent áp quyết định thường trực của Hồng (2026-10-30, shift-left) nếu còn hiệu lực → tiếp Phase 2–3, case chờ Q ghi `Chờ Q-nn`, Q chặn rộng → GA (§9); nếu không → DỪNG hỏi scope trước khi qa-test-planner.

**Test depth:** Happy / Edge / Error đủ Quy tắc 01–15 + AC01–AC36 + vế không có AC (§2.3) + **thời gian** (giả lập ngày: biên 00:00, +30 ngày, tháng ngắn, năm nhuận 29/02/2028, gói năm) + **idempotency / atomic** (đơn lặp, lỗi ghi điểm) + **phân quyền 5 tổ hợp** (Xem / Điều chỉnh / Đổi gói) + **multi-tenant** (A vs B) + **thông báo 4 trạng thái** (không mở app / đang mở / đã tắt push / chưa cấp quyền) + migration backfill + exploratory + a11y (hộp thoại, lỗi tại chỗ, màu xanh / đỏ không chỉ dựa màu) + automation regression (chưa cấu hình → chỉ design, ghi candidate).

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC01–AC36 + 15 quy tắc |
| `system` | Stateful: vòng đời khoản điểm (Hiệu lực ↔ Chờ hiệu lực → Hết hạn) × sự kiện (mua, gia hạn sớm, hết kỳ, thêm người, đổi gói, điều chỉnh, đặt lại ADM-003) | State-transition 3 trạng thái × 9 sự kiện (bảng `A004:341-345`); decision table (ô Cộng điểm × quyền × gói mới); boundary: số điểm 0 / 1 / 1,5 / lớn, lý do 254 / 255 / 256, Điểm/người 0 / 1, số người 1 / n, kỳ 1 / 12 tháng, 29–31 ngày, +30 ngày Free (10/12 → 09/01 → 08/02), 5 phút gộp (4:59 / 5:00 / 5:01), trang 20 / 21 dòng |
| `e2e` | Thanh toán → kích hoạt → cấp điểm → mục Điểm GOni Admin; tác vụ định kỳ → hết hạn → Free; điều chỉnh → PU-01 → app | Cần công cụ giả lập thanh toán + thời gian (Q-05) |
| `security-test` (black-box) | Hard gate | 5 tổ hợp vai trò × (mục Điểm / nút Điều chỉnh / ô Cộng điểm); thu hồi quyền giữa chừng (UI + thao tác ghi bị từ chối + Nhật ký *Yêu cầu ghi*); thao tác ghi khi UI ẩn nút (nếu Dev cho contract — Q-13); lý do chứa thẻ markup / ký tự đặc biệt hiển thị như chữ thường ở lịch sử + push (mô tả bằng lời, không viết payload) |
| `multi-tenant` | Hard gate | A / B: điều chỉnh, đổi gói, cấp điểm chỉ đổi đúng workspace; push chỉ tới chủ A; lịch sử không lẫn |
| `regression` | `regression-scope` + high-risk | §7 R1–R7 |
| `exploratory` | high-risk + `flaky-risk` | Bấm đôi / hai tab / hai QTV cùng điều chỉnh; đổi vai trò giữa chừng; mua gói đúng sát 00:00; sự kiện thanh toán lặp / đồng thời; điều chỉnh liên tục để gộp thông báo; dữ liệu lịch sử lớn (~20.000 dòng/năm — mục 15) |
| `a11y` | UI mới (hộp thoại, ô chọn, bảng, lỗi tại chỗ) | Focus vào hộp thoại, Esc đóng, lỗi tại chỗ đọc được, "+3.000" xanh / "−800" đỏ không chỉ dựa màu, nút Cộng / Trừ có nhãn |
| `perf-smoke` | `data-integrity` + `flaky-risk` (tác vụ định kỳ) | **ĐO & GHI:** số dư mới xuất hiện cùng lúc màn thanh toán thành công; độ trễ tác vụ định kỳ sau mốc (mục 15 "vài phút"); mở lịch sử với nhiều dòng (không hứa ngưỡng — chưa có số, GA-02) |

### 3.2 Skill downstream nên load

`qa-test-design` (state-transition khoản điểm, boundary ngày / số / ký tự, decision table quyền × ô × thông báo) · `qa-test-types` · `qa-test-data` (ma trận workspace + điều khiển thời gian §5) · `qa-test-case-writing` (template, Trace theo Quy tắc / AC) · `qa-defect` · `qa-exit-criteria`. `qa-api-test` **chỉ khi** Dev cấp contract (spec thuần nghiệp vụ, mục 9 = N/A; CH-ADM-056 ⏳ — Q-13). `qa-e2e-playwright` **tuỳ chọn** nếu sau này bật automation cho Admin web (hiện chưa cấu hình). **Không** `qa-testcase-mobile`.

## 4. Điểm đã rõ (Đ-nn), điểm vênh / khoảng trống (V-nn), ảnh hưởng chéo

### 4.1 Điểm đã rõ (viết case được ngay, không chờ Q)

| # | Điểm đã rõ | Nguồn |
|---|---|---|
| Đ-01 | Điểm cấp = Điểm GOni / người × **số người dùng đã mua** của đơn (3 × 1.000 = 3.000; 5 × 5.000 = 25.000); không nhân theo thành viên đang có | QT02 `A004:306`, `:486` |
| Đ-02 | Cấp **một lần**, đúng lúc thanh toán QR xác nhận + gói kích hoạt; gói năm cấp đủ cả năm; đơn chờ thanh toán không cấp | QT05 `A004:314`, `:484` |
| Đ-03 | Cấp = **đặt** số dư = số cấp; điểm theo gói cũ còn > 0 → giao dịch **Hết hạn** (số âm) trước, rồi **Mua gói** (+); nếu còn 0 thì không ghi Hết hạn (bước 4 "nếu số còn lại > 0") | QT04, QT07 `A004:110-111`, `:313`, `:316` |
| Đ-04 | Điểm theo gói hết hạn đúng thời điểm kỳ kết thúc; về 0 (không chuyển sang kỳ / gói sau); điểm mua lẻ không đổi | QT04, QT01 `A004:313`, `:485`, `:490`; RB05 |
| Đ-05 | Gói 0 điểm: vẫn hết hạn điểm cũ + số dư 0 + giao dịch "Mua gói" 0 điểm; số dư hiện 0 (chỉ còn điểm mua lẻ nếu có) | 3a `A004:156-159`, AC05 |
| Đ-06 | Mỗi đơn cấp 1 lần (theo mã đơn): sự kiện xác nhận lần 2 bị bỏ qua, không cấp trùng, không màn hình | QT06, NL08 `A004:193-195`, `:315`, `:488` |
| Đ-07 | Kích hoạt gói + cấp điểm **cùng thành công / cùng không**; lỗi ghi điểm → gói không kích hoạt, luồng thanh toán thử lại, thử lại thành công thì có cả hai | QT06, NL01 `A004:190-192`, `:288`; ⏳ CH-ADM-054 |
| Đ-08 | Gia hạn cùng gói: khoản kỳ mới **Chờ hiệu lực**, số dư chưa đổi; tới thời điểm kỳ mới: "Hết hạn" số còn lại rồi "Gia hạn" = điểm kỳ mới; ví dụ 800 → 3.000, hạn 12/02/2027 | QT08, LP01 `A004:117-122`, `:224`, `:317` |
| Đ-09 | Gia hạn **sau khi** kỳ đã hết (đã rơi về Free) đi như luồng chính: điểm Free hết hạn, cấp điểm gói mua | LP01 `A004:225` |
| Đ-10 | Kỳ hết không gia hạn: tác vụ định kỳ cho hết hạn toàn bộ, ghi Hết hạn, workspace chuyển Free, cấp điểm Free; điểm mua lẻ không đổi; không thông báo riêng (kể cả sắp hết hạn) | LP02 `A004:123-127`, `:233-236`, CH-ADM-053 |
| Đ-11 | Gói Miễn phí: vào gói → số dư = Điểm Free / người × số người dùng gói Free, hạn 30 ngày; mỗi 30 ngày kể từ ngày vào gói → **đặt lại** (không cộng dồn); rơi từ trả phí về Free → mốc chu kỳ = ngày rơi về | QT09, LP03 `A004:128-132`, `:246-247`, AC12–AC14 |
| Đ-12 | Mua thêm người dùng: cộng **đủ** Điểm/người × số người thêm (không chia theo ngày còn lại), hạn giữ nguyên, giao dịch "Thêm ‹n› người dùng"; bớt người không trừ điểm | QT10, LP04 `A004:133-137`, `:257-258`, AC15–AC16 |
| Đ-13 | Đổi gói tay: ô "Cộng Điểm GOni của gói" **mặc định tắt**, chỉ hiện khi người bấm có **Đổi gói doanh nghiệp + Điều chỉnh điểm GOni**; tắt = không đụng số dư / hạn / không giao dịch điểm; bật = Hết hạn điểm cũ + đặt mới (giao dịch "Đổi gói bởi quản trị viên"); xem trước "Số dư điểm theo gói sẽ được đặt thành 3.000 điểm, hết hạn ngày 12/01/2027." | QT11 `A004:138-145`, `:268-269`, `:325`, `:455` |
| Đ-14 | Điều chỉnh tay: Cộng / Trừ (mặc định Cộng); Số điểm nguyên ≥ 1 (chỉ nhận chữ số); Lý do bắt buộc 1–255; chỉ điểm theo gói; hạn giữ nguyên; trừ không âm; ghi giao dịch "Điều chỉnh tay" có lý do + email người thực hiện + Nhật ký hoạt động; đóng hộp thoại, mục Điểm GOni hiện số mới, dòng lịch sử mới trên cùng, **không toast** | QT12, QT14 `A004:146-155`, `:326`, `:453` |
| Đ-15 | **Chữ lỗi nguyên văn:** "Số điểm không hợp lệ. Vui lòng nhập số nguyên từ 1." · "Lý do không được để trống." · "Số điểm trừ vượt số dư hiện có (1.200). Vui lòng nhập số nhỏ hơn." (số trong ngoặc = số dư hiện có, kể cả vừa giảm do Goni dùng; dòng xem trước cập nhật) · TB-01 "Không đổi được gói" / "Lỗi hệ thống. Vui lòng thử lại sau." · TB-02 "Không điều chỉnh được điểm" / cùng mô tả · TB-03 "Không thực hiện được thao tác" / "Không có quyền thực hiện. Vui lòng liên hệ quản trị viên."; toast mức Lỗi tự tắt 8 giây | NL03–NL07 `A004:175-188`, `:291-294`, `:468-470` |
| Đ-16 | Hộp thoại Huỷ / Esc / × → đóng, không đổi gì; hộp thoại Điều chỉnh **không đóng khi bấm ra ngoài**; lỗi hệ thống → hộp thoại giữ dữ liệu, gói / số dư không đổi | NL02 `A004:163-165`, `:172-174`, `:289`, `:453` |
| Đ-17 | Thông báo: **chỉ điều chỉnh tay gửi PU-01** tới chủ workspace (chuông; app đang mở → chỉ chuông; không mở app → push + chuông; tắt push / chưa cấp quyền → chỉ chuông; gộp 5 phút = 1 thông báo tổng thay đổi + số dư mới nhất, thông báo mới thay cũ; gửi cả ngoài giờ; bấm mở trang Goni). Mọi luồng khác **không** chuông / push / toast | QT13, PU-01 `A004:495-511`, AC27–AC30 |
| Đ-18 | Quyền: không Xem → ẩn mục Điểm GOni; có Xem không Điều chỉnh → ẩn nút Điều chỉnh + ô Cộng điểm (đổi gói không đụng điểm); hệ thống tự kiểm ở mọi thao tác; thu hồi giữa chừng → TB-03 + hộp thoại đóng + nút ẩn + Nhật ký *Yêu cầu ghi* bị từ chối | QT15, 10E, NL06 `A004:293`, `:474-480` |
| Đ-19 | Phạm vi workspace: số dư và thông báo theo từng workspace; mọi thành viên cùng một số dư; điều chỉnh A không đổi B | QT03, AC25, AC26 |
| Đ-20 | Giao dịch điểm **không sửa, không xoá**; nguồn = mã đơn / "Gói dịch vụ #‹mã›" / email QTV / "Hệ thống"; gói bị sửa / xoá sau đó không đổi giao dịch cũ; mã đơn lưu cứng | QT14, 8A, 8C `A004:328`, `:375`, `:405-406`, `:489` |
| Đ-21 | Lịch sử giao dịch (mục Điểm GOni): mới nhất trên cùng, 20 dòng/trang, sort theo Thời gian, filter khoảng ngày + Loại (nhiều lựa chọn), "+3.000" xanh / "−800" đỏ, rỗng "Chưa có giao dịch điểm nào.", lỗi "Không tải được lịch sử điểm." + Thử lại | 10B `A004:279`, `:437-449` |
| Đ-22 | **Ngoài phạm vi (không viết case):** điểm mua lẻ (ADM-007), số điểm mỗi tác vụ (ADM-005), trừ điểm / chặn khi hết / chuông 20% / hiện số dư ở trang Goni (ADM-006), luồng thanh toán QR, gói Enterprise tự chọn điểm, hoàn điểm khi hoàn tiền / huỷ gói | mục 12 `A004:575-582` |

### 4.2 Điểm vênh / khoảng trống (V-nn) — gửi BA

| # | Vênh / gap | Chỗ A | Chỗ B | Câu |
|---|---|---|---|---|
| V-01 | **QT04 / bảng trạng thái nói điểm hết hạn khi "bị thay bằng gói khác"** ↔ **QT11 / LP05 / AC17: đổi gói tay (ô tắt) giữ nguyên số dư và hạn, "tới hạn dùng cũ thì hết hạn như thường"** — đổi gói tay là "thay gói" nhưng không hết hạn điểm | `A004:313`, `:345` | `A004:268`, `:325`, `:542` | Q-03 → GA-03 |
| V-02 | **Cách tính ngày hết kỳ chưa được viết ở đâu**: AC01 kỳ 1 tháng bắt đầu 12/12 → hạn **11/01/2027**; LP01 kỳ hết 12/01 → kỳ mới hết 12/02 (kỳ bắt đầu 13/01); preview đổi gói "hết hạn ngày 12/01/2027"; Free +30 ngày (10/12 → 09/01 → 08/02; 13/01 → 12/02); hạn là **ngày** ("dd/mm/yyyy") nhưng hết hạn xảy ra "13/01 lúc 00:00". Tháng ngắn (bắt đầu 31/01), gói năm (29/02), kỳ n = 2…11 tháng, hạn là cuối ngày hay 00:00 hôm sau — spec thanh toán chưa có | `A004:518`, `:224`, `:141`, `:246-247` | `A002:344` (kỳ 1–12 tháng); thanh toán QR chưa spec | Q-01 → GA-01 |
| V-03 | **Khoản Chờ hiệu lực chỉ có 1 chỗ lưu** (`DOC06:49-50`) nhưng spec không nói gia hạn lần 2 khi đã có khoản chờ; mua thêm / bớt người, đổi gói tay (bật ô), mua gói khác, sửa điểm gói khi có khoản chờ; và **UI không có chỗ nào hiện khoản chờ** (mục Điểm GOni chỉ có 4 trường + lịch sử `A004:279`; giao dịch "Gia hạn" chỉ ghi đến ngày kỳ mới) → AC36 và AC08 chỉ kiểm chứng gián tiếp | `A004:317`, `:370`, `:279`, `:569` | `A003:282` (RB04 chỉ nói "mọi doanh nghiệp đang dùng gói") | Q-04 → GA-05 |
| V-04 | **Free: 2 chỗ nói khác nhau về "Hết hạn" lúc đặt lại**: bảng trạng thái "Hiệu lực → Hết hạn: tròn 30 ngày (Miễn phí)... Giao dịch Hết hạn; khoản mới thành Hiệu lực" ↔ LP03 / AC13 chỉ ghi "đặt lại 200, giao dịch Đặt lại gói Miễn phí" (không nói có giao dịch Hết hạn −50). Cũng không nói giờ trong ngày của mốc 30 ngày, và số người dùng của gói Free lấy ở đâu | `A004:345` | `A004:130`, `:534` | Q-08 → GA-06 |
| V-05 | **Hai PU-01 cùng mã, cùng tiêu đề / người nhận khác, quy tắc gộp khác nhau**: ADM-003 gộp "chỉ giữ thông báo mới nhất (số dư mới nhất)" ↔ ADM-004 gộp "một thông báo với **tổng thay đổi** và số dư mới nhất"; QT13 "**chỉ** điều chỉnh tay mới gửi PU-01" (ngữ cảnh ADM-004) nhưng ADM-003 cũng gửi PU-01 khi đặt lại số dư; điều chỉnh +500 rồi −500 (tổng 0) trong 5 phút → "+0"?; cả hai PU-01 còn "PM, anh Thành duyệt" (chưa duyệt) | `A004:506`, `:327` | `A003:287`, `DOC07:19-20`, `:31-32` | Q-12 → GA-07 |
| V-06 | **Mục 16 "Làm sau khi QTV nhập Điểm GOni cho mọi gói Đang bán (ADM-003 Quy tắc 15)"** ↔ ADM-003 Quy tắc 15 chỉ nói "chỉ **bật trừ điểm** (ADM-006) sau khi…". Backfill dùng "số người dùng đã mua" lấy từ đơn nào cho workspace cũ; **8B không có loại giao dịch cho backfill / khởi tạo**; nhập Điểm cho gói **sau** backfill thì ADM-003 RB04 đặt lại (số dư 0 → Điểm × người) — đúng ý hay hỏng sổ? | `A004:622` | `A003:297`, `:555`, `A004:383-394` | Q-09 → GA-14 |
| V-07 | **Nâng / hạ cấp giữa kỳ**: mua gói khác khi gói trả phí còn hạn → theo QT04 + QT07 điểm còn lại mất ngay (giống AC04 nhưng nguồn là gói trả phí còn hạn); spec chỉ minh hoạ bằng Free → trả phí; "Hoàn điểm khi hoàn tiền / huỷ gói" nằm ngoài phạm vi (`A004:582`) — khách mất điểm đã trả tiền mà không có quy tắc bù | `A004:521`, `:313`, `:316` | `A004:582` | Q-10 → GA-15 |
| V-08 | **Race biên giữa thanh toán và hết kỳ**: thanh toán gia hạn xác nhận 00:02 ngày 13/01 trong khi tác vụ hết kỳ (mỗi ~5 phút, ⏳ CH-ADM-055) chưa chạy → "gia hạn sớm" (Chờ → Hết hạn + Gia hạn) hay "luồng chính" (Hết hạn + Mua gói)? Loại giao dịch cuối khác nhau (Gia hạn vs Mua gói); và trong khoảng trễ số dư hiển thị điểm cũ hay 0? | `A004:117-122`, `:225`, `:612` | `NG-PH` CH-ADM-055 | Q-10, Q-06 |
| V-09 | **Số tiêu chí ~39 (theo yêu cầu) ↔ thực 36**; "Phạm vi dữ liệu" của spec thay cho Multi-tenant (`A004:553`) chỉ 2 tiêu chí | — | — | ghi chú, không Q |
| V-10 | **Nguồn gốc cũ còn trong `Nguồn/`**: CH-ADM-020 bản trả lời gốc "Không hết hạn, cộng dồn" (🔴 đã bị thay bởi QT04 / CH-ADM-043); CH-ADM-042 bản gốc "gói team thì là cá nhân" → làm rõ "Miễn phí, cá nhân, team: chung" (QT03). Kiểm chứng **app thật** chưa có điểm (`NG-KC:8`) và "200 lượt/tháng" không có trên app (`A004:623`). QA chỉ dùng 🟢 | `DOC08:37`, `NG-CD:16` | `A004:307`, `:313` | oos / ghi chú |

### 4.3 Ảnh hưởng chéo (đã rà: ADM-002, ADM-003, ADM-005, US3, US4, EPIC-SĐT US7; case wiki GONI-US3 / GONI-US4)

| # | Với | Điểm giao | file:dòng | Hệ quả cho QA ADM-004 |
|---|---|---|---|---|
| X-01 | **ADM-002 (kỳ)** | Kỳ 1–12 tháng, chọn trong ô, không gõ; kỳ có gói dùng → khoá Số tháng, không xoá; kỳ Ngừng dùng vẫn giữ ở gói cũ → hạn dùng của điểm lấy theo **số tháng của kỳ** của đơn. App khách gia hạn theo số tháng của kỳ — chưa có spec | `A002:344`, `:358`, `:670`; `DOC05:28-29` | Test data cần gói gắn kỳ 1 và 12 tháng (AC01 / AC03); kỳ khác (2–11) chỉ boundary theo Q-01; **sửa số tháng kỳ đang dùng bị chặn** nên không có case "đổi độ dài kỳ giữa chừng" |
| X-02 | **ADM-003 (điểm của gói)** | (a) Điểm GOni / người là **đầu vào** của QT02 (gói cũ mặc định 0, nhập trước bật trừ điểm); (b) **sửa điểm gói → đặt lại số dư = Điểm mới × số người dùng đã mua**, hạn giữ nguyên, **ghi đè cả tăng lẫn giảm**; giao dịch loại "Đặt lại theo gói" nhãn "Cập nhật điểm gói ‹Tên gói›"; (c) "đang dùng gói" = gói hiện tại là gói này **và còn hạn** → workspace Free (356) cũng bị đặt lại; (d) AC36 = khoản chờ không bị đặt lại; (e) PU-01 của ADM-003 vs ADM-004 (V-05); (f) nếu phát hành ADM-003 trước ADM-004, hộp thoại xác nhận ẩn | `A003:266`, `:282-287`, `:223-225`, `:297`, `:555`; `A004:393`, `:569`; `DOC05:30`; `NG-KC:12` | Case giao nhau **thuộc part P8** (không lặp case ADM-003): kiểm số dư + giao dịch "Cập nhật điểm gói" ở **mục Điểm GOni của ADM-004**; kiểm AC36; Free reset không đổi mốc 30 ngày; PU-01 không gộp chéo (đo & ghi) |
| X-03 | **ADM-005 (điểm theo tác vụ)** | Lịch sử điểm hiện nhãn "‹Loại tác vụ›" cho dòng "Dùng Goni" (bộ Tác vụ Goni: Chat / Bài đăng / Báo giá / Ảnh); số điểm đã trừ lưu cứng (đổi cấu hình không đổi lịch sử); phát hành mỗi tác vụ 1 điểm; chưa bật trừ điểm trước ADM-006 | `A005:267`, `:283`, `:234`, `:448`, `:477-478`; `A004:394` | ADM-004 chỉ **hiển thị** dòng "Dùng Goni" (do ADM-006) → case filter / nhãn "Dùng Goni" `Chờ ADM-006` hoặc dùng dev seed (Q-05); **không** kiểm ADM-005 ở đây |
| X-04 | **US7 EPIC-SĐT (hạn mức ChatGoni)** | Hạn mức khung 5 giờ (3 / 30 câu, tính theo **tài khoản**, `NG-KC:9`) **chạy song song** với điểm (tính theo **workspace**); CH-ADM-017: "mỗi lượt trừ 1 điểm, vẫn giữ hạn mức 5 giờ" (đã bị ADM-003 QT06 🟢 đổi thành trừ theo tác vụ ADM-005). US7 ghi **ngoài phạm vi** "Gói trả phí khi đã xác thực mà vẫn hết hạn mức" — chính là điểm GOni sau này | EPIC main (export (2)) `:118`, `:138`; US7 `:32`, `:59`; `A003:276`; `DOC08:34` | Hiện (chưa bật ADM-006) ADM-004 **không đổi** hành vi hạn mức → R1 regression: hạn mức 5 giờ không bị cấp điểm làm thay đổi; **khi ADM-006 bật** màn / thẻ hết hạn mức cần thêm biến thể "hết điểm → Nâng cấp gói" (CH-ADM-041) → rà lại (Q-18) |
| X-05 | **US4 Goni (đặt lịch)** | Mỗi lần lịch chạy là 1 câu hạn mức (BR9) qua tài khoản ChatGPT dùng chung; AC31 / AC48 / AC49 "màn / thẻ hết hạn mức theo US7"; khi điểm theo tác vụ áp vào Chat, **lịch chạy có trừ điểm workspace không, hết điểm lúc đến giờ thì sao** — chưa ai trả lời | `US4:13`, `:74`, `:126`, `:146-147`; wiki `GONI-US4.md:259` (nhóm AC31) | Không ảnh hưởng ADM-004 hiện tại; ghi **Q-18** để khi ADM-006 có spec rà lại case GONI-US4 nhóm AC31 / AC48 / AC49 |
| X-06 | **US3 Goni (menu trái / Cài đặt)** | E10 "Hạn mức của bạn" 3 thanh (Chat %, Ảnh, Giọng nói) — chưa có chỗ hiện **điểm** / số dư; BR13 hai công tắc thông báo "Kết quả của lịch đã đặt" + "Hạn mức mở lại" — **PU-01 của ADM-004 là loại push thứ ba chưa thuộc công tắc nào** ("Người dùng tắt được: Có — tắt thông báo đẩy loại này", nhưng ở đâu?) | `US3:58`, `:75-76`; wiki `GONI-US3.md:18` (E10); `A004:510` | Q-12 (công tắc tắt push loại "điều chỉnh điểm" nằm đâu); không đổi case GONI-US3 hiện tại |
| X-07 | **Thanh toán QR (chưa spec)** | Trigger "xác nhận đủ tiền, kích hoạt gói"; sự kiện có thể đến lại; cơ chế thử lại / Telegram nhóm vận hành (thuộc luồng thanh toán); nhắc gia hạn thay cho thông báo điểm sắp hết hạn | `A004:33`, `:87`, `:191`, `:236`, `:580` | Không có nơi để QA phát sự kiện → Q-05 (môi trường) là chặn thực thi lớn nhất |
| X-08 | **ADM-006 / ADM-007 (chưa spec)** | Số dư hiển thị ở trang Goni; trừ điểm; thứ tự trừ gói trước hay lẻ trước; dòng "Dùng Goni"; điểm mua lẻ cộng vào tổng | `A004:425`, `:593`, `:621` | AC26, AC35 + "số dư mới hiện ở trang Goni" `Chờ ADM-006` (GA-11); điểm mua lẻ chỉ qua dev seed |

**Case wiki bị ảnh hưởng:** `wiki/qa/test-cases/GONI-US3.md`, `GONI-US4.md` — **chưa** ảnh hưởng (grep "điểm GOni" / "ADM-00" = 0 kết quả; hai file chỉ nói hạn mức). Ảnh hưởng tiềm tàng khi ADM-006 bật: `GONI-US4.md:259` (AC31 — màn hết hạn mức), nhóm AC48 / AC49, `GONI-US3.md:18` (E10). Không sửa file của feature khác.

## 5. Môi trường và dữ liệu test cần có

**Môi trường:** Gopany Admin `admin.gopany.test` (web, đăng nhập Gopany SSO); app khách (Android + iOS) **chỉ để nhận PU-01 và bấm mở trang Goni** (không kiểm số dư ở app — GA-11); một trình duyệt + có thể 2 trình duyệt / 2 QTV cho race.

**Cần "điều khiển thời gian & sự kiện" (QA black-box không tự làm được) — yêu cầu Dev (Q-05):**
1. **Phát sự kiện "thanh toán xác nhận, gói kích hoạt"** cho: đơn mua mới (gói / kỳ / số người tuỳ chọn, mã đơn tuỳ chọn), đơn **gia hạn** (cùng gói; sớm / sau hết kỳ), đơn **thêm người dùng**; gửi **lặp cùng mã đơn** và **đồng thời 2 sự kiện** (AC06).
2. **Giả lập ngày / đồng hồ BE** (nhảy tới 12/01 23:59, 13/01 00:00, +30 ngày Free, tháng ngắn, năm nhuận 29/02/2028, hết năm) **hoặc** cờ kích **tác vụ định kỳ** (hết kỳ + chu kỳ Free) theo yêu cầu; cho biết tần suất thật (CH-ADM-055).
3. **Fault-injection:** lỗi ghi điểm sau khi thanh toán xác nhận (AC07, NL01); lỗi hệ thống / mất kết nối khi **Đổi gói** và khi **Điều chỉnh** (TB-01 / TB-02); thu hồi quyền khi hộp thoại đang mở (NL06 — đổi vai trò qua tài khoản quản lý vai trò).
4. **Xem dữ liệu BE:** bảng số dư (gồm khoản **Chờ hiệu lực**, ngày bắt đầu chờ, ngày vào Free), bảng giao dịch (đối chiếu từng dòng), Nhật ký hoạt động (cả *Yêu cầu ghi* bị từ chối).
5. **Seed giao dịch "Dùng Goni" + điểm mua lẻ** (ADM-006 / 007 chưa có) cho filter lịch sử, AC35, N1.
6. **Môi trường phát hành (mục 16):** bản dữ liệu "trước phát hành" để chạy backfill + kịch bản rollback.

**Ma trận workspace (mỗi workspace = 1 dòng Data; case chạy tác vụ định kỳ / xoá dữ liệu tiêu hao → seed lại, ghi dùng 1 lần):**

| Mã | Trạng thái | Dùng cho |
|---|---|---|
| W-MR | **Mở rộng tháng**, 3 người × 1.000, còn 800, hạn 12/01/2027 (không khoản chờ) | AC08, AC17–18, AC19, AC25, QT04 |
| W-CHO | W-MR + **đã gia hạn sớm** (khoản chờ 3.000 từ 13/01) | AC08, AC36, V-03, ADM-003 RB04 |
| W-CHO2 | W-CHO + gia hạn lần 2 / mua thêm người / đổi gói khi có khoản chờ | Q-04 (viết bước, `Chờ Q-04`) |
| W-NAM | **Gói năm** 12.000/người, 1 người, còn 5.000, hết năm | AC03, AC10 |
| W-TC | **Tùy chỉnh** 5.000/người, 4 người, còn 2.000, kỳ còn 15/30 ngày | AC15–16 |
| W-FREE | **Free** 200/người × 1, tạo 10/12/2026, còn 50 | AC12–14, AC04, AC09 |
| W-FREE2 | Rơi từ trả phí về Free ngày 13/01 | AC14 |
| W-0 | Gói **0 điểm** (+ điểm mua lẻ còn nguyên) | AC05, N1, N9 |
| W-HET | Kỳ **đã qua hạn**, chưa tác vụ định kỳ chạy | Q-06, V-08 |
| W-MOI | Workspace **mới tạo** + đơn **chờ thanh toán** | AC02, AC12 |
| W-B | **Workspace B** (đối chứng, cùng gói) | AC25 |
| W-LON | Nhiều giao dịch (> 20, > 40) | 10B phân trang, sort, filter |
| W-TRONG | Workspace **chưa có giao dịch** | 10B rỗng |
| W-ROLE-1…5 | Tài khoản QTV: (Xem + Điều chỉnh + Đổi gói) · (Xem only) · (Điều chỉnh only, không Xem) · (Đổi gói không Điều chỉnh) · (không quyền) | AC23–24, QT15, NL06, Q-13 |
| OWN-1…4 | Chủ workspace trên app: **không mở app** · **đang mở app** · **đã tắt push loại này** · **chưa cấp quyền thông báo** | AC27–AC30 |

**Hệ quả:** ca "đến ngày", hết kỳ, Free 30 ngày, hết hạn, thanh toán lặp **không lặp được** trên cùng dữ liệu → mỗi case ghi rõ workspace dùng 1 lần + ngày giả lập trong Precondition; nếu Q-05 chưa có công cụ → case `Blocked (Chờ Q-05)` (Expected không đổi).

## 6. Black-box được vs cần Dev hỗ trợ

| Nhóm | Black-box (Admin web) | Cần Dev hỗ trợ |
|---|---|---|
| Hộp thoại Điều chỉnh (AC19–AC22, N3, N7, AC34) | **Toàn bộ** trên W-MR / W-B | Lỗi hệ thống (TB-02), xem giao dịch + Nhật ký |
| Ô Cộng điểm trong Đổi gói (AC17–AC18, AC24) | Hiện / ẩn theo quyền, xem trước, lưu | Số người dùng + kỳ lấy từ đâu (Q-02); lỗi hệ thống (TB-01) |
| Mục Điểm GOni + lịch sử (10B, AC23, N5) | **Toàn bộ** | Seed W-LON, giao dịch "Dùng Goni" |
| Quyền (AC23–24, NL06) | 5 vai trò | Thu hồi quyền giữa chừng; contract ghi bị từ chối |
| Cấp khi mua / gia hạn / hết hạn / Free / thêm người (AC01–AC16) | **Chỉ kiểm kết quả** ở mục Điểm GOni | **Phát sự kiện thanh toán, giả lập ngày, kích tác vụ định kỳ** (Q-05) — không có thì không chạy được |
| Idempotency / atomic (AC06–AC07) | Kết quả cuối (1 giao dịch) | Phát lặp / đồng thời; fault-injection (⏳ CH-ADM-054) |
| PU-01 (AC27–AC30) | Điều chỉnh từ Admin | App của chủ ở 4 trạng thái (OWN-1…4), đọc chuông / push; công tắc tắt push (Q-12) |
| Multi-tenant (AC25) | A vs B ở Admin + app chủ B | — |
| Trang Goni phía app (AC26, "lần tải kế tiếp") | **Không** (ADM-006 chưa spec) | Chờ ADM-006 |
| Migration (mục 16) | Kiểm bảng số dư sau backfill | Môi trường + script backfill / rollback |

**Yêu cầu Dev (gom lại):** (1) phát sự kiện thanh toán (mới / gia hạn / thêm người, lặp / đồng thời); (2) giả lập ngày + kích tác vụ định kỳ + cho biết tần suất; (3) fault-injection (ghi điểm, đổi gói, điều chỉnh) + thu hồi quyền; (4) xem số dư / giao dịch / Nhật ký BE; (5) seed W-*, điểm mua lẻ, "Dùng Goni"; (6) bản dữ liệu trước phát hành + backfill + rollback; (7) trả lời ⏳ CH-ADM-054 / 055 / 056; (8) gán 2 quyền mới cho vai trò test.

## 7. Regression cần canh

- **R1 Hạn mức ChatGoni (US7 / US3 E10 / US4 AC31, AC48):** khi chỉ ADM-004 chạy (chưa bật ADM-006) hạn mức 5 giờ, %, màn hết hạn mức **không đổi**; cấp / hết hạn điểm không làm đổi hạn mức.
- **R2 Hộp thoại Đổi gói hiện có:** chọn gói / kỳ / số người, lưu, huỷ, Esc, lỗi — **không đổi khi người bấm không có quyền Điều chỉnh** (ô ẩn); đổi gói không đụng điểm.
- **R3 ADM-003:** trang chọn gói hiện "<số> điểm GOni / người dùng" + "Tổng … dùng chung"; sửa điểm gói → đặt lại số dư (RB04) ghi vào lịch sử ADM-004 và không phá khoản chờ (AC36); tạo gói / sửa trường khác không đụng số dư.
- **R4 ADM-002:** kỳ đang dùng khoá Số tháng; kỳ Ngừng dùng vẫn giữ ở gói cũ; số tháng quyết định hạn dùng.
- **R5 Luồng thanh toán QR / kích hoạt gói:** mua, gia hạn, thêm người dùng vẫn kích hoạt đúng; không có toast / chuông mới ngoài PU-01.
- **R6 Nhật ký hoạt động & vai trò quản trị:** dòng Nhật ký hiện có không đổi; 2 quyền mới xuất hiện trong Vai trò quản trị; vai trò hiện có không mất quyền.
- **R7 Chi tiết doanh nghiệp (Gopany Admin › Khách hàng › Doanh nghiệp):** các mục / nút hiện có còn nguyên khi thêm mục Điểm GOni; ẩn mục khi thiếu quyền Xem không làm hỏng bố cục.

## 8. Câu hỏi làm rõ (Q-nn)

> Phân loại: **[TRỌNG YẾU]** = chặn kỳ vọng ở một nhóm lớn / chạm data-integrity, cần BA hoặc Dev chốt trước khi chạy; **[MỘT PHẦN]** = chặn vài case; **[KHÔNG CHẶN]** = đo & ghi. "→ GA-nn" = đã có giả định minh bạch (§9). ⏳ = còn ở `DOC08` trạng thái Mở (kỹ thuật).

### Q-01 — Cách tính ngày hết kỳ và thời điểm hết hạn của điểm   [TRỌNG YẾU → GA-01 — BA, luồng thanh toán]
Kỳ n tháng bắt đầu ngày D thì ngày hết kỳ là D + n tháng − 1 ngày (AC01: 12/12 → 11/01; LP01: 13/01 → 12/02) — đúng cho mọi n, kể cả bắt đầu 29 / 30 / 31, gói năm qua 29/02? Hạn dùng là **ngày** (`dd/mm/yyyy`) nhưng hết hạn xảy ra "13/01 lúc 00:00" — "hết hạn 12/01" nghĩa là hết hết ngày 12/01 (23:59:59) hay 00:00 ngày 12/01? Giờ nào trong ngày bắt đầu kỳ (thời điểm thanh toán hay 00:00)? Free khác: +30 ngày (V-02). Chặn: AC01, AC03, AC08, AC10, AC15, AC18 (chữ xem trước), ví dụ N10. **Đề xuất GA-01:** dùng chính các ví dụ trong spec làm oracle (AC01 / AC08 / AC18 / AC12–14); biên tháng ngắn / năm nhuận / giờ cuối ngày `Chờ Q-01`.

### Q-02 — Đổi gói tay: kỳ nào, số người dùng nào, và khi gói mới là Miễn phí?   [TRỌNG YẾU → GA-04 — BA]
Xem trước "đặt thành 3.000 điểm, hết hạn ngày 12/01/2027 (theo gói, số người dùng, kỳ đang chọn)" (`A004:141`): hộp thoại Đổi gói hiện có chọn kỳ nhưng **số người dùng** lấy ở đâu (nhập? giữ số cũ? mặc định của gói)? Ngày bắt đầu kỳ mới = lúc bấm Đổi gói? Nếu gói mới là **Miễn phí** và bật ô: theo QT11 (hạn = hết kỳ mới) hay QT09 (30 ngày, mốc vào gói Free)? Đổi sang chính gói đang dùng? **Đề xuất GA-04:** viết bước đầy đủ, Expected theo AC18 (số liệu ví dụ) và theo chữ xem trước; gói Free / số người dùng tự nhập → `Chờ Q-02`.

### Q-03 — Mâu thuẫn QT04 ↔ QT11: đổi gói tay có làm điểm hết hạn không?   [TRỌNG YẾU → GA-03 — BA]
V-01. **Đề xuất GA-03:** theo QT11 / LP05 / AC17 (cụ thể, có AC): ô tắt = giữ nguyên số dư + hạn, tới hạn cũ thì hết hạn như thường; "bị thay bằng gói khác" ở QT04 hiểu là **mua gói mới qua thanh toán** hoặc đổi gói tay **bật ô**. Nếu BA đáp khác → đổi Expected AC17 và 2 case phụ.

### Q-04 — Khoản "Chờ hiệu lực": số lượng, tương tác và cách quan sát   [TRỌNG YẾU → GA-05 — BA, Dev]
V-03. (a) Gia hạn lần 2 khi đã có khoản chờ: cộng dồn / thay / từ chối? (b) Khi đang có khoản chờ: **mua thêm người dùng** (kỳ mới có thêm điểm cho người thêm?), **bớt người**, **mua gói khác**, **đổi gói tay bật ô**, **điều chỉnh tay** (chỉ tác động điểm hiệu lực, hạn "kỳ hiện tại") thì khoản chờ ra sao? (c) Gia hạn rồi tới ngày kỳ mới nhưng gói đã bị đổi trước đó? (d) UI nào cho thấy khoản chờ (mục Điểm GOni không có trường này)? **Đề xuất GA-05:** (1) quan sát khoản chờ chỉ qua dòng "Gia hạn" tại ngày kỳ mới + dev xem bảng số dư; (2) AC08 / AC36 viết đủ; mọi tổ hợp (a)(b)(c) viết bước, Expected `Chờ Q-04`, "KHÔNG tính phủ".

### Q-05 — Công cụ giả lập thanh toán / thời gian / tác vụ định kỳ / lỗi cho QA   [TRỌNG YẾU, CHẶN THỰC THI (không chặn thiết kế) → GA-10 — Dev, QA lead]
§5. Luồng thanh toán QR chưa có spec và chưa có cách tạo "thanh toán xác nhận" trong môi trường test; không có cách nhảy ngày. Không có → AC01–AC16, AC06–AC07 `Blocked`. **GA-10:** viết đủ bước + Expected; trạng thái chạy `Blocked (Chờ Q-05)`; không đổi Expected.

### Q-06 — ⏳ CH-ADM-055: tần suất tác vụ định kỳ, xử lý trễ, và số dư trong khoảng trễ   [TRỌNG YẾU → GA-02 — Dev (⏳ Mở)]
Đề xuất BA: mỗi 5 phút; mục 15 "chậm nhất vài phút". Chưa trả lời: (a) dung sai chấp nhận được khi assert "13/01 00:00"; (b) máy chủ ngừng nhiều giờ / nhiều ngày → bù **đủ** các lần hết hạn và **mọi** chu kỳ Free bị lỡ, hay chỉ 1? (c) trong khoảng trễ số dư **hiển thị bao nhiêu** (mục 15 "không hiện số cũ" ↔ điểm cũ vẫn còn trong DB); (d) ADM-006 có chặn dùng điểm quá hạn chưa job chạy. **GA-02:** dung sai ≤ 5 phút (đề xuất ⏳), assert ở T + 6 phút; (b)(c)(d) `Chờ Q-06`.

### Q-07 — ⏳ CH-ADM-054: atomic + idempotent khi ghi điểm cùng kích hoạt gói   [TRỌNG YẾU → GA-16 — Dev (⏳ Mở)]
Đề xuất BA: cùng giao dịch, khoá theo mã đơn. Nếu Dev trả lời khác (vd. ghi điểm bất đồng bộ) thì AC07 và QT06 đổi. Cũng chưa nói: hai sự kiện **đồng thời** cùng mã đơn → 1 giao dịch (AC06 chỉ nói "gửi 2 lần"); đơn gia hạn / thêm người dùng có mã đơn riêng; thử lại kiểu nào (số lần, quá số lần thì sao — "báo Telegram nhóm vận hành" thuộc luồng thanh toán). **GA-16:** theo spec (cùng thành công / cùng không); kiểm kết quả cuối; số lần thử `Chờ Q-07`.

### Q-08 — Gói Miễn phí: số người dùng, giao dịch khi đặt lại, mốc giờ   [TRỌNG YẾU → GA-06 — BA]
V-04. (a) "Số người dùng của gói Miễn phí" lấy từ đâu (cấu hình gói Free? mặc định 1 như ví dụ 200 × 1)? (b) Mỗi 30 ngày có ghi **Hết hạn −‹còn lại›** rồi **Đặt lại** (2 dòng) hay 1 dòng? (c) Giờ trong ngày của mốc (đúng giờ vào gói hay 00:00)? và hạn 30 ngày = +30 ngày hay hết ngày thứ 30? (d) Rơi về Free: có đủ 2 giao dịch (Hết hạn gói trả phí, Điểm gói Miễn phí)? (e) Free hiện có 356 doanh nghiệp (`NG-KC:12`): sửa Điểm Free ở ADM-003 đặt lại số dư mọi workspace Free **mà không đổi mốc 30 ngày**? **GA-06:** assert số dư + hạn theo AC12–14; số / loại giao dịch "đo & ghi"; (a)(c) `Chờ Q-08`.

### Q-09 — Mục 16: backfill dữ liệu khi phát hành + rollback   [TRỌNG YẾU, data-integrity → GA-14 — BA, Dev]
V-06. (a) Loại giao dịch của số dư khởi tạo (8B không có); (b) "số người dùng đã mua" của gói trả phí cũ lấy từ đơn nào; (c) thứ tự: backfill chạy **sau** nhập Điểm cho mọi gói Đang bán — nếu có gói vẫn 0 điểm lúc backfill rồi nhập sau thì ADM-003 RB04 đặt lại có hợp lệ; (d) workspace đã hết hạn / không có đơn; (e) rollback "ngừng cấp, ngừng hết hạn, giữ lịch sử" — kiểm thế nào. **GA-14:** viết case verify trên môi trường dựng sẵn (số dư = Điểm × số người, hạn = hết kỳ; Free: 30 ngày từ ngày phát hành); (a)(b)(d)(e) `Chờ Q-09`.

### Q-10 — Mua gói khác giữa kỳ (nâng / hạ cấp) và race biên thanh toán ↔ hết kỳ   [MỘT PHẦN → GA-15 — BA]
V-07, V-08. **GA-15:** nâng / hạ cấp khi gói trả phí còn hạn = luồng chính: điểm còn lại hết hạn ngay (QT04 + QT07, AC04 làm mẫu) — không hoàn bù; race 00:00: assert **số dư cuối** (điểm gói mới / kỳ mới), loại giao dịch "đo & ghi".

### Q-11 — Điều chỉnh tay: trần lưu trữ, định dạng số nhập, trừ đúng bằng số dư, độ dài lý do   [MỘT PHẦN → GA-08 — BA, Dev (⏳ CH-ADM-056)]
(a) Cộng làm số dư vượt giới hạn lưu trữ (ADM-003 QT16 đề xuất 2.147.483.647; `NG-PH` CH-ADM-031) — chỉ ADM-003 có Ngoại lệ 05, ADM-004 không có câu; (b) số có dấu +, khoảng trắng, dấu chấm / phẩy nghìn, số rất dài, "1e3", dán chữ — "chỉ nhận chữ số" (`A004:453`) nhưng "không phải số nguyên" cũng là lỗi (Ngoại lệ 04) → có thể nhập được không-phải-số?; (c) Trừ **đúng bằng** số dư → số dư 0 hợp lệ? (QT12 "không âm"); (d) lý do 256 ký tự → chặn gõ / lỗi tại chỗ / cắt; lý do chỉ có dấu cách. **GA-08:** (c) hợp lệ (số dư 0); (a)(b)(d) `Chờ Q-11`.

### Q-12 — PU-01: tổng 0, gộp chéo ADM-003, người nhận, công tắc tắt   [MỘT PHẦN → GA-07 — BA, PM duyệt]
V-05. (a) +500 rồi −500 trong 5 phút → thông báo "+0" hay không gửi (ADM-003 có nhánh "số dư trước = mới thì không gửi", ADM-004 không); (b) cửa sổ 5 phút cố định hay trượt; gộp với PU-01 của **ADM-003** (đặt lại do sửa gói) không; (c) "Chủ của workspace" khi nhiều chủ / chủ vừa đổi / tài khoản chủ bị khoá; (d) công tắc "tắt push loại này" ở đâu (US3 E9 chỉ 2 công tắc — X-06); (e) PU-01 còn "PM, anh Thành duyệt" (`DOC07:31-32`) → chưa duyệt, ghi nhận. **GA-07:** PU-01 của ADM-003 và ADM-004 là 2 sự kiện độc lập (không gộp chéo, đo & ghi); (a)(c)(d) `Chờ Q-12`.

### Q-13 — Quyền: Điều chỉnh không có Xem; mặc định gán; kiểm quyền ở thao tác ghi   [MỘT PHẦN → GA-09 — BA, Dev (⏳ CH-ADM-056)]
(a) Có Điều chỉnh mà không có Xem: mục Điểm GOni ẩn → **không thể** điều chỉnh (nút nằm trong mục); ô Cộng điểm khi đổi gói có hiện (đủ 2 quyền "Đổi gói" + "Điều chỉnh", không cần Xem)? Điều chỉnh có **bao hàm** Xem không? (b) Khi phát hành vai trò Admin / PO / Tester mặc định có quyền nào (cần cho test data); (c) ghi thao tác khi UI đã ẩn nút (gọi thẳng) → 403 + Nhật ký *Yêu cầu ghi* (cần contract — spec thuần nghiệp vụ, CH-ADM-056 ⏳). **GA-09:** hai quyền độc lập; thiếu Xem thì không thấy mục nên không điều chỉnh được; ô Cộng điểm chỉ cần "Đổi gói doanh nghiệp + Điều chỉnh" (đúng 10E `A004:478`); (b)(c) `Chờ Q-13`.

### Q-14 — Mục Điểm GOni: trường hiển thị, workspace chưa có số dư, khoản chờ, bố cục   [KHÔNG CHẶN — BA, Design]
4 trường (Số dư điểm theo gói · Hạn dùng · Gói · Số người dùng) (`A004:279`): "Số dư" chỉ điểm theo gói hay tổng (có cộng điểm mua lẻ không — `A004:368` nói tổng chỉ "khi dùng Goni"); Hạn dùng có giờ không; workspace **chưa backfill** / không có số dư hiện gì; Free hiện "Số người dùng" bao nhiêu; không có thiết kế (`A004:431`) → bố cục / vị trí tab `Chờ thiết kế`, chỉ kiểm chữ.

### Q-15 — Lịch sử giao dịch: 0 điểm, thứ tự cùng thời điểm, nhãn dài, bộ lọc   [KHÔNG CHẶN → GA-12 — BA]
(a) Giao dịch "Mua gói" **0 điểm** hiện "+0" / "0" / màu? (b) "Hết hạn" và "Mua gói" cùng thời điểm: mới nhất trên cùng → thứ tự nào; (c) nhãn "Điều chỉnh: ‹lý do›" lý do dài / xuống dòng; (d) filter khoảng ngày (cả ngày đầu / cuối? múi giờ UTC+7), Loại (có "Dùng Goni" / "Cập nhật điểm gói"); (e) Sort "—" các cột khác (chỉ Thời gian). **GA-12:** assert chữ nhãn + số + màu xanh / đỏ theo 8B / 10B; (a)(b) đo & ghi.

### Q-16 — Nhật ký hoạt động cho điều chỉnh / đổi gói tay   [KHÔNG CHẶN — BA]
QT14: "ghi thêm Nhật ký hoạt động" — hành động (vd. "Điều chỉnh điểm GOni" / "Đổi gói"), đối tượng (`Doanh nghiệp #mã`), bảng Thay đổi (Trường · Trước · Sau) gồm gì; đổi gói **ô tắt** có dòng điểm không; cấp / hết hạn tự động **không** ghi Nhật ký (chỉ giao dịch) — đúng? Theo `DOC01:135` + `A003:286` (mẫu "Đặt lại điểm GOni"). Đo & ghi.

### Q-17 — Trang Goni phía app khi ADM-006 chưa có spec   [CHẶN THỰC THI một phần → GA-11 — BA]
AC26, "trang Goni và mọi chỗ hiện số dư thấy số mới ở lần tải kế tiếp" (`A004:113`), PU-01 "bấm mở trang Goni (app đang mở thì chuyển về trang Goni)". Bản dev chưa có điểm (`NG-KC:8`). **GA-11:** kiểm số dư ở Admin; phía app chỉ kiểm PU-01 + bấm mở đúng trang; "số dư hiện ở trang Goni" `Chờ ADM-006`.

### Q-18 — Giao chéo điểm ↔ hạn mức khi ADM-006 bật (lịch Goni, màn hết hạn mức)   [KHÔNG CHẶN ADM-004 — BA]
X-04, X-05, X-06: lịch chạy (US4 BR9) có trừ điểm theo tác vụ Chat; hết điểm lúc đến giờ hiện thẻ nào (US4 AC48 chỉ có "hết hạn mức"); màn hết hạn mức US7 màn 16 thêm biến thể "hết điểm, Nâng cấp gói" (CH-ADM-041); E10 hiện điểm ở đâu. Ghi nhận, rà lại case GONI-US3 / GONI-US4 khi ADM-006 có spec.

### Q-19 — Hộp thoại: biên 256 ký tự, số dư đổi lúc đang mở, hiệu lực ngay của quyền thu hồi   [KHÔNG CHẶN — BA, FE]
(a) Lý do dài hơn 255: không gõ thêm / lỗi (N3); (b) số dư đổi (Goni trừ, QTV khác) khi hộp thoại đang mở → dòng xem trước cập nhật khi nào (Ngoại lệ 07 chỉ nói sau lỗi trừ vượt); (c) hai QTV cùng điều chỉnh (kết quả cuối + lần sau thấy số mới); (d) Ngoại lệ 06 "nút ẩn": ngay hay sau tải lại; (e) nút Điều chỉnh khi đang gửi: khoá? (AC34 bấm hai lần → 1 giao dịch — hiển thị trạng thái đang xử lý?). Đo & ghi.

### Q-20 — Gói Tùy chỉnh / Enterprise và gói bị sửa / xoá sau khi cấp   [KHÔNG CHẶN — BA]
(a) "Tùy chỉnh 5.000/người" (AC15, `A004:306`): gói Tùy chỉnh có **một** Điểm/người cố định hay khách tự chọn (CH-ADM-025: "tuỳ chỉnh số lượng goni" — sau này thành Enterprise, ngoài phạm vi `A004:581`); (b) 8C "Gói bị sửa / xoá sau đó không đổi giao dịch cũ" nhưng ADM-003 QT07 **sửa điểm gói thì ghi đè số dư** (đúng, qua RB04) — giao dịch cũ giữ nguyên, số dư đổi; xoá gói (ADM-001 chưa spec) khi còn workspace dùng. Đo & ghi.

**Tổng Q: 20** — **[TRỌNG YẾU] 9** (Q-01…Q-09; Q-05 là chặn thực thi, Q-06 / Q-07 là ⏳ kỹ thuật của spec), [MỘT PHẦN] 4 (Q-10…Q-13), [KHÔNG CHẶN / CHẶN THỰC THI một phần] 7 (Q-14…Q-20). **Không có Q BA mở ở docs/08**; 3 câu ⏳ Mở (CH-ADM-054 → Q-07, CH-ADM-055 → Q-06, CH-ADM-056 → Q-11 / Q-13) ảnh hưởng kỳ vọng như trên.

### Q-21…Q-43 — mới từ Phase 3 (test design, gộp 12/12/2026)

Phát sinh khi viết case 9 part (mã tạm `Q-P<n>-nn`; bảng đổi mã: `wiki/qa/test-cases/_parts-ADM-004/ID-MAP.md`). Đã gộp câu trùng ý: Q-P1-02 + Q-P6-03 → Q-22; Q-P1-04 + Q-P2-01 → Q-24; Q-P4-03 + Q-P5-01 → Q-31; Q-P6-01 + Q-P8-01 → Q-35. Q-P7-01 (thời điểm hiện toast TB-03 khi mất quyền lúc hộp thoại mở) **không đánh số mới** — nhập vào Q-19(d). Không Q mới nào chặn toàn bộ feature. Trạng thái + case: `wiki/qa/test-cases/ADM-004.md` mục "Câu hỏi cần chốt".

- **Q-21** (mới từ Phase 3; mã tạm Q-P1-01) — ‹Tên gói› trong nhãn "Mua gói ‹Tên gói›" / "Gia hạn ‹Tên gói›" / "Đổi gói ‹Tên gói› (quản trị viên)" là tên thật của gói (vd `CDGG-MR-T`) hay tên Loại gói ("Mở rộng")? Case đối chiếu theo tên thật của seed. **Trích:** `A004:385`, `:518`. **Case:** [CDGG_001], [CDGG_005]–[CDGG_007], [CDGG_009], [CDGG_012], [CDGG_014]–[CDGG_018], [CDGG_020], [CDGG_021], [CDGG_030]. **Chặn:** KHÔNG CHẶN (mọi case có nhãn so theo tên thật seed; BA đáp "tên loại" → chỉ đổi chuỗi so sánh).
- **Q-22** (mới từ Phase 3; mã tạm Q-P1-02 + Q-P6-03) — Cột Nguồn và Hạn dùng của từng loại giao dịch: Nguồn là mã đơn / email QTV / "hệ thống"? dòng "Hết hạn" có Hạn dùng không? **Trích:** `A004:375`, `:110`, `:446`. **Case:** [CDGG_028], [CDGG_388], [CDGG_399]. **Chặn:** KHÔNG CHẶN (nhóm B đo & ghi).
- **Q-23** (mới từ Phase 3; mã tạm Q-P1-03) — Đơn mua mà Điểm × số người vượt trần lưu trữ số dư: chặn đơn, cắt trần hay báo lỗi? **Trích:** `A004:368`. **Case:** [CDGG_032]. **Chặn:** KHÔNG CHẶN (nhóm B).
- **Q-24** (mới từ Phase 3; mã tạm Q-P1-04 + Q-P2-01) — CT-CLOCK giả lập giờ cho toàn môi trường hay theo từng workspace? (nhảy đồng hồ qua 12/01/2027 làm seed khác hết hạn theo) **Trích:** TP 3.2 (g), `A004:612`. **Case:** [CDGG_013], [CDGG_022], [CDGG_023], [CDGG_029], [CDGG_074], [CDGG_080], [CDGG_083]–[CDGG_085], [CDGG_087], [CDGG_089], [CDGG_090], [CDGG_092]–[CDGG_098], [CDGG_100]–[CDGG_104]. **Chặn:** KHÔNG CHẶN thiết kế — ảnh hưởng **thứ tự chạy** (case nhảy đồng hồ chạy trên seed / môi trường cô lập).
- **Q-25** (mới từ Phase 3; mã tạm Q-P2-02) — Gia hạn **sau** khi kỳ đã hết (workspace đã rơi về Free): nhãn giao dịch là "Gia hạn ‹Tên gói›" hay "Mua gói ‹Tên gói›"? **Trích:** `A004:225` ↔ `:386` ↔ `:111`. **Case:** [CDGG_086]. **Chặn:** MỘT PHẦN ([CDGG_086] Chờ một phần).
- **Q-26** (mới từ Phase 3; mã tạm Q-P2-03) — Tác vụ định kỳ (hết kỳ + kích khoản chờ) có atomic không — lỗi giữa bước "Hết hạn" và "Gia hạn" thì sao? **Trích:** `A004:315`, `:343`, `:345`. **Case:** —. **Chặn:** KHÔNG CHẶN (chưa có case; cần CT-FAULT cho tác vụ định kỳ).
- **Q-27** (mới từ Phase 3; mã tạm Q-P3-01) — Workspace rời gói Free (mua gói trả phí) trước mốc 30 ngày: chu kỳ Free cũ có còn chạy / bị huỷ, khi rơi lại về Free tính mốc nào? **Trích:** `A004:318`, `:313`. **Case:** [CDGG_158]. **Chặn:** KHÔNG CHẶN (nhóm B).
- **Q-28** (mới từ Phase 3; mã tạm Q-P3-02) — Script backfill (mục 16) chạy lại lần hai có idempotent không (không cấp trùng)? **Trích:** `A004:622`. **Case:** [CDGG_159]. **Chặn:** KHÔNG CHẶN (nhóm B) — nên trả lời trước sign-off (data-integrity).
- **Q-29** (mới từ Phase 3; mã tạm Q-P4-01) — Bớt người dùng giữa kỳ thực hiện qua kênh nào (app khách / Admin / chỉ Dev)? Spec không có màn bớt người. **Trích:** `A004:539`, `:258`. **Case:** [CDGG_217], [CDGG_218], [CDGG_246]. **Chặn:** KHÔNG CHẶN (GA-18 đã duyệt 12/12: bớt bằng công cụ Dev).
- **Q-30** (mới từ Phase 3; mã tạm Q-P4-02) — Đổi gói tay ô tắt: sau hạn dùng cũ của điểm, gói mới chưa cấp điểm thì số dư ra sao (0 tới kỳ kế? cấp khi nào?) **Trích:** `A004:268`. **Case:** [CDGG_242]. **Chặn:** KHÔNG CHẶN (nhóm B).
- **Q-31** (mới từ Phase 3; mã tạm Q-P5-01 + Q-P4-03) — "Bấm Điều chỉnh hai lần liên tiếp" (AC34) — khoảng cách bao nhiêu là "liên tiếp"; bấm đúp nút Lưu của hộp thoại Đổi gói có cùng bảo vệ không (mở rộng Q-19(e)) **Trích:** `A004:567`. **Case:** [CDGG_245], [CDGG_315], [CDGG_316], [CDGG_323]. **Chặn:** MỘT PHẦN (GA-19 đã duyệt 12/12: bấm đúp < 1 giây).
- **Q-32** (mới từ Phase 3; mã tạm Q-P5-02) — Hai ô Số điểm và Lý do cùng sai: hiện cả hai lỗi tại chỗ hay lần lượt? **Trích:** `A004:175-180`, `:291-292`. **Case:** [CDGG_322]. **Chặn:** KHÔNG CHẶN (nhóm B).
- **Q-33** (mới từ Phase 3; mã tạm Q-P5-03) — Dòng xem trước "Số dư sau điều chỉnh: …" khi chưa nhập / nhập không hợp lệ: ẩn, hiện số dư hiện tại hay "—"? **Trích:** `A004:148`. **Case:** [CDGG_281], [CDGG_320]. **Chặn:** KHÔNG CHẶN.
- **Q-34** (mới từ Phase 3; mã tạm Q-P5-04) — Đơn vị đếm 255 ký tự của Lý do (emoji / tổ hợp dấu / xuống dòng tính mấy) **Trích:** `A004:326`. **Case:** [CDGG_326]. **Chặn:** KHÔNG CHẶN (biên ASCII tính phủ; ký tự đặc biệt nhóm B).
- **Q-35** (mới từ Phase 3; mã tạm Q-P6-01 + Q-P8-01) — Số điểm của giao dịch kiểu "đặt" (Mua gói / Đổi gói / Đặt lại / Cập nhật điểm gói) là mức đặt hay hiệu số so với số dư cũ; có kèm dòng "Hết hạn" trước đó không? **Trích:** `A004:372`, `:388-389`, `:393`, `:405`. **Case:** [CDGG_387], [CDGG_398], [CDGG_512], [CDGG_516], [CDGG_517], [CDGG_534]. **Chặn:** KHÔNG CHẶN (case assert Số dư sau; Số điểm đo & ghi).
- **Q-36** (mới từ Phase 3; mã tạm Q-P6-02) — Bấm tiêu đề cột Thời gian của bảng lịch sử: đảo chiều sort hay không có tác dụng? **Trích:** `A004:441`. **Case:** [CDGG_372], [CDGG_400]. **Chặn:** MỘT PHẦN (GA-21 — đổi kỳ vọng, chờ BA (Hồng chốt 12/12), [CDGG_372] KHÔNG tính phủ).
- **Q-37** (mới từ Phase 3; mã tạm Q-P6-04) — Định dạng Thời gian bảng lịch sử: `hh:mm dd/mm/yyyy` (`A004:441`) ↔ quy ước chung `DOC01:108` — **mâu thuẫn spec**. **Trích:** `A004:441`, `DOC01:108`. **Case:** [CDGG_030], [CDGG_290], [CDGG_368], [CDGG_385]. **Chặn:** KHÔNG CHẶN — case theo `A004:441` + nhãn `[giả định Q-37: theo A004:441]`.
- **Q-38** (mới từ Phase 3; mã tạm Q-P6-05) — Bộ lọc ra 0 dòng: hiện trạng thái rỗng nào; đổi lọc có quay về trang 1? **Trích:** `A004:448`. **Case:** [CDGG_393]. **Chặn:** KHÔNG CHẶN (nhóm B).
- **Q-39** (mới từ Phase 3; mã tạm Q-P8-02) — Lý do điều chỉnh chứa thẻ markup: lưu / hiển thị nguyên văn như chữ hay lọc ký tự? **Trích:** `A004:376`, `:392`. **Case:** [CDGG_523], [CDGG_524], [CDGG_539], [CDGG_540]. **Chặn:** MỘT PHẦN (GA-25 — vế hiển thị chờ BA (Hồng chốt 12/12)).
- **Q-40** (mới từ Phase 3; mã tạm Q-P8-03) — Goni trừ điểm và QTV trừ tay **đồng thời**: thứ tự khoá, lần nào bị Ngoại lệ 07. **Trích:** `A004:568`. **Case:** [CDGG_533]. **Chặn:** KHÔNG CHẶN ([CDGG_533] nhóm B đo & ghi; [CDGG_509] là trừ tuần tự, Chờ một phần ADM-006 — không thuộc Q-40).
- **Q-41** (mới từ Phase 3; mã tạm Q-P9-01) — Chỉ bật ADM-004 (chưa bật ADM-006): ChatGoni có trừ điểm / sinh giao dịch "Dùng Goni" không; hạn mức chat giữ nguyên? **Trích:** `A004:621`. **Case:** [CDGG_561]–[CDGG_563], [CDGG_600]. **Chặn:** KHÔNG CHẶN.
- **Q-42** (mới từ Phase 3; mã tạm Q-P9-02) — Chuẩn a11y nghiệm thu (WCAG mức nào, trình đọc màn hình nào) **Trích:** spec không có mục a11y. **Case:** [CDGG_579]–[CDGG_587]. **Chặn:** KHÔNG CHẶN (nhóm B đo & ghi).
- **Q-43** (mới từ Phase 3; mã tạm Q-P9-03) — Nhãn thật của hộp thoại Đổi gói và màn Vai trò quản trị (tên nút / ô) để so baseline hồi quy. **Trích:** `A004:141`, `:455`. **Case:** [CDGG_564], [CDGG_565], [CDGG_572], [CDGG_573]. **Chặn:** KHÔNG CHẶN (GA-27 đã duyệt 12/12).

**Tổng Q sau Phase 3: 43** — 20 từ Phase 1 + 23 mới từ Phase 3 (Q-21…Q-43).

## 9. Giả định minh bạch đề xuất (GA-nn) — GA-01…GA-16 + 11 GA Phase 3 đã duyệt; GA-21, GA-25 chờ BA

| GA | Giả định | Điều kiện / hệ quả | Q |
|---|---|---|---|
| GA-01 | Ví dụ số trong spec làm oracle cho ngày hết kỳ: kỳ n tháng từ D hết ngày D + n tháng − 1; hạn hiển thị = ngày cuối kỳ `dd/mm/yyyy`; hết hạn thực xảy ra 00:00 ngày kế tiếp (LP01 "13/01 00:00") | Biên tháng ngắn, năm nhuận, giờ cuối ngày: viết bước, Expected `Chờ Q-01` | Q-01 |
| GA-02 | Dung sai tác vụ định kỳ ≤ 5 phút (đề xuất BA ⏳ CH-ADM-055 + mục 15 "vài phút"); assert ở mốc + 6 phút; hiệu năng chỉ đo & ghi | Nếu Dev đáp tần suất khác → đổi mốc assert | Q-06 |
| GA-03 | Đổi gói tay ô **tắt** giữ nguyên số dư + hạn (QT11 / AC17 thắng QT04 "bị thay gói") | BA đáp khác → đổi AC17 + 2 case phụ | Q-03 |
| GA-04 | Đổi gói tay ô **bật**: số người dùng / kỳ theo giá trị hiển thị ở xem trước; Expected theo AC18 (3 × 1.000 = 3.000, hạn theo kỳ chọn) | Gói Free / số người tự nhập → `Chờ Q-02` | Q-02 |
| GA-05 | Quan sát khoản **Chờ hiệu lực** chỉ qua dòng "Gia hạn" tại ngày kỳ mới (+ Dev xem bảng số dư); tổ hợp khoản chờ × (gia hạn lần 2, thêm / bớt người, mua gói khác, đổi gói tay bật, điều chỉnh) = `Chờ Q-04`, "KHÔNG tính phủ" | AC08, AC36 viết đủ và tính phủ | Q-04 |
| GA-06 | Free: assert **số dư + hạn** theo AC12–AC14 (đặt lại, không cộng dồn); số dòng / loại giao dịch (Hết hạn + Đặt lại hay 1 dòng) **đo & ghi**; "số người dùng gói Free" lấy giá trị hiển thị ở mục Điểm GOni | Q-08 (a)(c) `Chờ` | Q-08 |
| GA-07 | PU-01 của ADM-003 và ADM-004 là 2 sự kiện độc lập (không gộp chéo — đo & ghi); gộp ADM-004 = cửa sổ 5 phút theo workspace, 1 thông báo tổng thay đổi + số dư mới nhất | Tổng 0, đổi chủ, công tắc tắt `Chờ Q-12` | Q-12 |
| GA-08 | Điều chỉnh: Trừ **đúng bằng** số dư hợp lệ (số dư 0, QT12 "không âm") | Trần lưu trữ, định dạng số, lý do 256 `Chờ Q-11` | Q-11 |
| GA-09 | Hai quyền độc lập; thiếu Xem thì không thấy mục Điểm GOni → không điều chỉnh được; ô Cộng điểm chỉ cần "Đổi gói doanh nghiệp + Điều chỉnh điểm GOni" (10E) | Gán mặc định / gọi thẳng khi UI ẩn → `Chờ Q-13` | Q-13 |
| GA-10 | Môi trường test có công cụ phát sự kiện thanh toán + giả lập ngày + kích tác vụ định kỳ + fault-injection (Q-05); chưa có → case "đến ngày / thanh toán / lỗi" `Blocked (Chờ Q-05)`, **không đổi Expected** | Viết đủ bước + dữ liệu | Q-05 |
| GA-11 | Phía app chỉ kiểm **PU-01 + bấm mở trang Goni**; mọi "số dư hiện ở trang Goni" / AC26 kiểm ở Admin, phần app `Chờ ADM-006` | Khi ADM-006 có → bổ sung case, không sửa case cũ | Q-17 |
| GA-12 | Lịch sử: assert chữ nhãn (8B) + dấu + màu xanh / đỏ + thứ tự mới nhất trên cùng; giao dịch 0 điểm và thứ tự cùng thời điểm = đo & ghi | | Q-15 |
| GA-13 | PC-SP-01: thành công **không toast** (điều chỉnh, đổi gói); chỉ lỗi mới toast (TB-01…03, mức Lỗi, tự tắt 8 giây). Bản dev hiện toast thành công → ghi defect, không đổi kỳ vọng | | — |
| GA-14 | Migration (mục 16) kiểm trên môi trường dựng sẵn: số dư = Điểm × số người dùng đã mua, hạn = ngày hết kỳ; Free: chu kỳ 30 ngày từ ngày phát hành | Loại giao dịch backfill, nguồn "số người đã mua", rollback `Chờ Q-09` | Q-09 |
| GA-15 | Nâng / hạ cấp khi gói trả phí còn hạn = luồng chính (điểm cũ hết ngay, đặt mới); race 00:00: assert số dư cuối, loại giao dịch đo & ghi | | Q-10 |
| GA-16 | Atomic + idempotent theo spec (cùng giao dịch, khoá mã đơn); kiểm kết quả cuối (không cấp trùng, gói + điểm cùng có / cùng không); số lần thử lại / quá số lần `Chờ Q-07` | ⏳ CH-ADM-054 đáp khác → đổi AC07 / QT06 | Q-07 |

### GA-17…GA-28 — mới từ Phase 3 (gộp 12/12/2026) + GA-29 (sau review) — **Hồng duyệt 11 GA ngày 2026-12-12, 2 GA "đổi kỳ vọng" chờ BA**

GA-01…GA-16 ở trên đã được Hồng duyệt 12/12/2026 (TP-ADM-004 mục 0). Các GA dưới đây do writer đề xuất ở Phase 3 (mã tạm `GA-P<n>-nn`), đánh số chính thức ở bước gộp. **Quyết định Hồng 2026-12-12:** duyệt 11 GA loại "quy ước thực thi / đọc chữ" (GA-17, 18, 19, 20, 22, 23, 24, 26, 27, 28, 29); giữ **chờ BA** 2 GA loại "đổi kỳ vọng" (GA-21; vế hiển thị của GA-25). Loại **"Đổi kỳ vọng"** → case / vế phụ thuộc vẫn ghi "KHÔNG tính phủ (chờ duyệt GA-21)" ([CDGG_372]) hoặc "Chờ một phần (chờ duyệt GA-25)" ([CDGG_523]); loại **"Quy ước thực thi / đọc chữ"** → Expected không đổi, case vẫn phủ có điều kiện, Note "phủ có điều kiện (GA-nn đã duyệt 12/12)".

| GA | Mã tạm | Giả định | Loại | Case ảnh hưởng |
|---|---|---|---|---|
| GA-17 | GA-P3-01 | Giờ assert mốc Free (spec không nêu giờ trong ngày của mốc): workspace tạo 10:00 → CT-CLOCK = ngày đến hạn 10:06; workspace rơi về Free lúc 00:00 → ngày đến hạn 00:06 (sau mốc dù mốc tính ở 00:00 hay đúng giờ vào gói; dung sai GA-02) | Quy ước thực thi → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_144]–[CDGG_150], [CDGG_152], [CDGG_157], [CDGG_158] |
| GA-18 | GA-P4-01 | Bớt người dùng giữa kỳ thực hiện bằng công cụ Dev (CT-SEED) vì spec không có màn bớt người (Q-29) | Quy ước thực thi → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_217], [CDGG_218], [CDGG_246] |
| GA-19 | GA-P5-01 | "Bấm hai lần liên tiếp" = bấm đúp trong < 1 giây (Q-31) | Quy ước thực thi → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_315], [CDGG_316] |
| GA-20 | GA-P5-02 | Dòng xem trước dùng cùng mẫu `A004:148` "Số dư sau điều chỉnh: ‹số› điểm, hết hạn ngày ‹dd/mm/yyyy›" cho mọi số điểm và cả Trừ (spec chỉ nêu ví dụ Cộng 500 → 3.500) | Quy ước đọc chữ spec → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_282], [CDGG_300], [CDGG_301] |
| GA-21 | GA-P6-01 | Bấm lần đầu vào tiêu đề cột Thời gian (đang mặc định mới nhất trước) đảo thành cũ nhất trước (Q-36) | **Đổi kỳ vọng** → KHÔNG tính phủ — **chờ BA** (Hồng chốt 12/12) | [CDGG_372] |
| GA-22 | GA-P7-01 | Với hộp thoại Đổi gói, quyền bị thu hồi để kích Ngoại lệ 06 là "Đổi gói doanh nghiệp" của A7 (hai quyền độc lập — GA-09) | Quy ước thực thi → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_448] |
| GA-23 | GA-P7-02 | Chuông dùng cùng Tiêu đề "Điểm GOni đã được điều chỉnh" + cùng Nội dung với thông báo đẩy (10I `A004:504-505` chỉ có một bộ chữ cho PU-01) | Quy ước đọc chữ spec → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_422], [CDGG_428], [CDGG_430]–[CDGG_432], [CDGG_524], [CDGG_577] |
| GA-24 | GA-P7-03 | 23:00 UTC+7 coi là ngoài giờ làm việc (`A004:511` "gửi ngay cả ngoài giờ làm việc" không định nghĩa khung giờ) | Quy ước thực thi → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_426] |
| GA-25 | GA-P8-01 | Lý do chứa thẻ markup được lưu và hiển thị **nguyên văn như chữ** (không render, không lọc) ở lịch sử / Nhật ký (Q-39) | **Đổi kỳ vọng vế hiển thị** → [CDGG_523] Chờ một phần; [CDGG_524] chỉ là điểm giao (vế không render luôn đúng) → tính phủ — **chờ BA** (Hồng chốt 12/12) | [CDGG_523], [CDGG_524], [CDGG_539], [CDGG_540] |
| GA-26 | GA-P9-01 | Baseline hồi quy = ghi chép / ảnh chụp ở bản trước ADM-004 (hoặc môi trường CT-REL trước phát hành); lệch baseline ở phần ADM-004 không được phép đổi = defect | Quy ước thực thi → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_561]–[CDGG_567], [CDGG_569]–[CDGG_571], [CDGG_573]–[CDGG_576] |
| GA-27 | GA-P9-02 | Hộp thoại Đổi gói hiện có gồm ô chọn gói, kỳ, số người dùng; Steps gọi theo tên chung, nhãn thật ghi lúc chạy (Q-43) | Quy ước thực thi → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_564], [CDGG_565] |
| GA-28 | GA-P9-03 | CT-CLOCK nhảy ngày làm phiên hạn mức ChatGoni 5 giờ mở phiên mới → case có nhảy ngày chỉ so số lượt tối đa, không so số đã dùng | Quy ước thực thi → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_562], [CDGG_563] |
| GA-29 | — (thêm sau review ADM-004, SF-6, 12/12/2026) | Đổi gói tay **bật ô** sang gói có Điểm GOni / người dùng = 0 áp nhánh 3a qua chữ `A004:143` "ô chọn bật thì cấp điểm như bước 3–5" + `A004:157` (3a1): điểm cũ hết hạn (dòng "Hết hạn"), số dư điểm theo gói = 0, hạn = ngày hết kỳ mới; nhãn / số điểm dòng giao dịch 0 điểm và chữ dòng xem trước vẫn đo & ghi ([CDGG_241], nhóm B) | Quy ước đọc chữ spec → phủ có điều kiện — **đã duyệt (Hồng 2026-12-12)** | [CDGG_247] |

**Ghi chú N12 (bước gộp Phase 3, 12/12/2026):** §2.3 N12 (và dòng "10H" ở §11) ghi "10H có 9 điều" — đã đối chiếu `A004:484-491`: 10H có **8** điều; case phủ đủ 10H-1…10H-8 (`ADM-004.md` ma trận). Đã sửa dòng N12 (§2.3) và dòng 10H (§11) thành 8 ngày 2026-12-12 (nit N-1 của `REVIEW-ADM-004.md`).

## 10. Rủi ro

- **R-ro-1 Sai tiền điểm không lấy lại được (RB05):** hết hạn nhầm, đặt thay vì cộng dồn, cấp trùng, trừ âm → khách mất quyền lợi đã trả tiền; sổ giao dịch bất biến nên không "sửa lại" được → kiểm `Số dư sau` từng dòng khớp cộng dồn.
- **R-ro-2 Thời gian:** hết kỳ / Free 30 ngày / gộp 5 phút / 00:00 dồn nhiều kỳ cùng ngày (mục 15); không có điều khiển thời gian thì phần lớn Happy path không chạy được (Q-05).
- **R-ro-3 Đua thanh toán ↔ hết kỳ ↔ ADM-003 reset:** ba nguồn cùng ghi số dư (thanh toán, tác vụ định kỳ, sửa điểm gói) — khoản chờ chỉ có 1 slot (V-03).
- **R-ro-4 Quyền:** ô Cộng điểm lộ cho người không có quyền → cấp điểm trái phép; UI ẩn nhưng ghi vẫn được (cần contract / Nhật ký).
- **R-ro-5 Cô lập workspace:** điều chỉnh nhầm workspace (A thành B), push gửi nhầm chủ; sự kiện đơn gắn sai workspace.
- **R-ro-6 Thông báo:** PU-01 gộp sai (mất lần điều chỉnh), gửi cả khi tắt; 2 PU-01 trùng mã, spec chưa được duyệt (DOC07:31-32).
- **R-ro-7 Spec hở vài chỗ quan trọng:** ngày hết kỳ (V-02), khoản chờ (V-03), Free (V-04), backfill (V-06) — kỳ vọng nhiều case phụ thuộc Q chưa chốt (đã GA).
- **R-ro-8 Phụ thuộc spec chưa viết:** thanh toán QR, ADM-006, ADM-007 → không thể E2E trọn vẹn; AC26 / AC35 / "Dùng Goni" chỉ đo gián tiếp.

## 11. Viết được ngay (không chờ BA)

- **Hộp thoại Điều chỉnh (AC19–AC22, AC34, N3, N7):** Cộng / Trừ, số nguyên ≥ 1, lý do 1–255 (biên 254 / 255), chữ lỗi nguyên văn, xem trước, Huỷ / Esc / ×, không đóng khi bấm ngoài, lưu thành công (số dư mới, lịch sử mới trên cùng, không toast), bấm đôi → 1 giao dịch.
- **Quyền (AC23–AC24, Đ-18):** 5 vai trò × mục / nút / ô; thu hồi giữa chừng (NL06).
- **Mục Điểm GOni + lịch sử (10B, N5, N6):** cột, màu, sort, filter, phân trang 20, rỗng, lỗi tải + Thử lại; nhãn 10 loại giao dịch.
- **Đổi gói tay (AC17–AC18, Đ-13):** ô mặc định tắt, tắt = không đụng, bật = xem trước + lưu, Huỷ, lỗi TB-01.
- **Đặt giá trị theo ví dụ spec (cần Q-05 để chạy, viết ngay được):** AC01–AC16 (viết đủ bước, `Blocked (Chờ Q-05)` khi thi hành), gồm Đ-01…Đ-12.
- **Multi-tenant (AC25):** A / B.
- **PU-01 (AC27–AC30):** 4 trạng thái chủ (OWN-1…4), chữ nguyên văn, gộp 5 phút (biên 4:59 / 5:01); AC31–AC33 toast.
- **10H "Không được làm" (8 điều):** mỗi điều 1 case phủ định.
- **Regression R1–R7; a11y; exploratory** theo §3.1.
- **Viết bước, Expected `Chờ`:** Q-01 (biên ngày), Q-02 (gói Free / số người), Q-04 (khoản chờ tổ hợp), Q-06(b)(c)(d), Q-08, Q-09, Q-11, Q-12, Q-13.
- **Đo & ghi:** dung sai thời gian (GA-02), giao dịch 0 điểm / thứ tự (GA-12), Nhật ký (Q-16), PU-01 chéo ADM-003 (GA-07), hiệu năng, bố cục / màu (chưa có thiết kế).

### 11.1 Gợi ý chia part cho writer

36 AC + 15 quy tắc + 6 luồng phụ + 8 ngoại lệ + 10B / 10C / 10E + mục 15 / 16 + thời gian / quyền / multi-tenant / thông báo → ước **≈ 380–440 case** (>150 → bắt buộc chia). Tiền lệ: GONI-US4 486 case / 50 AC × 2 nền tảng; ADM là 1 nền tảng (web) nhưng nặng thời gian / sự kiện. **Nên chia 8 part** (mỗi part ≤ ~55 case):

| Part | Nội dung | Phủ | Ước |
|---|---|---|---|
| P1 | Cấp khi mua (luồng chính): công thức, đặt không cộng dồn, Hết hạn điểm cũ, gói 0 điểm, đơn chờ thanh toán, gói năm | QT01, 02, 05, 07; AC01–AC05; 3a; N1, N2, N9 | 45–55 |
| P2 | Idempotent + atomic + gia hạn + hết hạn + trạng thái khoản điểm | QT04, 06, 08; AC06–AC11; LP01–LP02; NL01, NL08; mục 7 | 50–60 |
| P3 | Gói Miễn phí 30 ngày + rơi về Free + phát hành / backfill | QT09; AC12–AC14; LP03; N11 (mục 16) | 40–50 |
| P4 | Mua thêm người dùng + Đổi gói tay (ô Cộng điểm) | QT10, QT11; AC15–AC18; LP04, LP05; NL02, NL03 (TB-01) | 50–60 |
| P5 | Điều chỉnh tay (hộp thoại, kiểm dữ liệu, ngoại lệ, giao dịch) | QT12; AC19–AC22, AC34; LP06; NL04, NL05, NL07; N3, N7 | 55–65 |
| P6 | Mục Điểm GOni + lịch sử giao dịch + Nhật ký + quyền | QT14, QT15; AC23–AC24; 10B, 10E; N4–N6, N8, N13 | 45–55 |
| P7 | Thông báo PU-01 + toast + không-thông-báo | QT13; AC11, AC27–AC33; 10D, 10I; NL03, NL06 | 40–50 |
| P8 | Xuyên nhóm: multi-tenant (AC25–AC26), race / đồng thời (AC34–AC35), giao ADM-003 (AC36, RB04, Free reset, PU-01 chéo), nhãn ADM-005 "Dùng Goni", hạn mức (X-04…X-06), hiệu năng mục 15, security, regression R1–R7, a11y, exploratory | AC25, AC26, AC35, AC36; X-02…X-06 | 45–55 |

Mã case `CDGG_001…` (khoảng theo part, tạm; đánh lại khi gộp). Q mới phát sinh ở Phase 3 dùng mã tạm `Q-P<n>-nn`. Cấm writer nạp rule mobile / case cũ có payload.

## 12. Kết quả intake (output block)

```yaml
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực
featureId: "ADM-004"
caseCode: "CDGG"
lane: high-risk
flags: [data-integrity, security-test, regression-scope, cross-service-e2e, multi-tenant-isolation, flaky-risk]
hardGatesTriggered: [data-integrity, security-test, cross-service-e2e, multi-tenant-isolation]   # 4/4; Hồng quyết giữ multi-tenant-isolation hay hạ về flag (admin nội bộ, phạm vi workspace)
testDepth: "Happy/Edge/Error đủ QT01..QT15 + AC01..AC36 + vế không AC (§2.3) + thời gian (giả lập ngày, 00:00, +30 ngày, biên tháng) + idempotency/atomic + phân quyền 5 vai trò + multi-tenant A/B + thông báo 4 trạng thái + migration backfill + exploratory + a11y + automation regression (chưa cấu hình → design, candidate)"
recommendedTestTypes: [acceptance, system, e2e, security-test, multi-tenant, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-test-case-writing, qa-defect, qa-exit-criteria]
optionalSkills: [qa-api-test, qa-e2e-playwright]   # api: chỉ khi Dev cấp contract (CH-ADM-056); playwright: chỉ khi bật automation
excludedSkills: [qa-testcase-mobile]
traceAxes: "QT01..QT15 + trạng thái (trục chính) · AC01..AC36 (QA đánh theo thứ tự mục 11) -> QT/luồng (§2.2) · vế không AC §2.3 (N1..N13)"
sources:
  acSource: "tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 004 - Cấp điểm GOni theo gói - thanhnt - 12-12-2026.md"
  related: ["ADM-003 (A003)", "ADM-002 (A002)", "ADM-005 (A005)", "docs/00-08", "Nguồn/ (Trả lời Cấp điểm GOni, Kiểm chứng Điểm GOni, Phiếu hỏi dev ADM-002..004)", "tailieu/[GONI] US3, US4; EPIC-SĐT US7 (export (2))"]
  unverifiable: ["thiết kế UI (chưa có)", "luồng thanh toán QR (chưa spec)", "ADM-006 / ADM-007 (chưa spec)", "mã lỗi kỹ thuật (CH-CHUNG-002)", "⏳ CH-ADM-054 / 055 / 056"]
platforms: ["Gopany Admin web (admin.gopany.test)", "app khách Android + iOS (chỉ nhận PU-01 / mở trang Goni)"]
testAccountsMatrix: "W-MR, W-CHO, W-CHO2, W-NAM, W-TC, W-FREE, W-FREE2, W-0, W-HET, W-MOI, W-B, W-LON, W-TRONG; W-ROLE-1..5; OWN-1..4 — case thời gian/thanh toán dùng dữ liệu 1 lần"
devDependencies: ["phát sự kiện thanh toán (mới/gia hạn/thêm người, lặp/đồng thời)", "giả lập ngày + kích tác vụ định kỳ + tần suất thật", "fault-injection (ghi điểm, đổi gói, điều chỉnh) + thu hồi quyền", "xem số dư/giao dịch/Nhật ký BE", "seed W-*, điểm mua lẻ, Dùng Goni", "dữ liệu trước phát hành + backfill + rollback", "trả lời CH-ADM-054/055/056", "gán 2 quyền mới cho vai trò test"]
pmBaDependencies: ["ngày hết kỳ + thời điểm hết hạn (Q-01)", "đổi gói tay: kỳ/số người/Free (Q-02)", "vênh QT04 vs QT11 (Q-03)", "khoản Chờ hiệu lực (Q-04)", "Free: giao dịch + mốc (Q-08)", "backfill mục 16 (Q-09)", "PU-01 (Q-12) — PM duyệt", "quyền (Q-13)"]
discrepancies: 10   # V-01..V-10
clarifiedPoints: 22   # Đ-01..Đ-22
crossImpact: 8   # X-01..X-08
questions:
  total: 20   # Q-01..Q-20
  critical: [Q-01, Q-02, Q-03, Q-04, Q-05, Q-06, Q-07, Q-08, Q-09]
  partial: [Q-10, Q-11, Q-12, Q-13]
  nonBlocking: [Q-14, Q-15, Q-16, Q-17, Q-18, Q-19, Q-20]
assumptions: 16   # GA-01..GA-16 (Hồng duyệt 12/12); GA-17..GA-29 mới từ Phase 3: GA-17/18/19/20/22/23/24/26/27/28/29 đã duyệt 12/12, GA-21/25 chờ BA
estimatedCases: "380-440 (36 AC + 15 QT + 6 LP + 8 NL + 10B/C/E + mục 15/16 + thời gian/quyền/multi-tenant/thông báo)"
suggestedParts: 8   # P1..P8 (§11.1)
reason: "Số dư điểm theo gói của workspace (ghi đặt/cộng/hết hạn/đặt lại, sổ bất biến, RB05 không lấy lại được) cấp theo sự kiện thanh toán QR + tác vụ định kỳ theo thời gian, 2 quyền mới, phạm vi workspace, PU-01 push → 6 flag, 4 hard gate. Spec đủ AC để viết case nhưng nhiều kỳ vọng phụ thuộc Q (ngày hết kỳ, khoản chờ, Free, backfill) và QA black-box cần công cụ giả lập thanh toán/thời gian."
nextAction:
  - "high-risk-pending-confirmation → parent áp quyết định thường trực 2026-10-30 (shift-left) nếu còn hiệu lực, tiếp Phase 2–3 với Q-nn/GA-nn; nếu không → DỪNG xin Hồng xác nhận scope (4 hard gate, regression + automation)"
  - "Hồng duyệt GA-01…GA-16; gửi BA: Q-01, Q-02, Q-03, Q-04, Q-08, Q-09 (+ V-01…V-07); gửi Dev: Q-05, Q-06, Q-07 (⏳ CH-ADM-054/055/056)"
```

## Lịch sử cập nhật

| Ngày | Người | Nội dung |
|---|---|---|
| 2026-12-12 | QA (qa-intake-classifier) | Tạo intake Phase 1: 6 flag, 4 hard gate, high-risk; 22 Đ, 10 V, 8 X, 20 Q (9 trọng yếu), 16 GA; ước 380–440 case, 8 part |
| 2026-12-12 | QA (qa-test-case-writer, gộp Phase 3) | Bổ sung §8 "Q-21…Q-43 — mới từ Phase 3" (23 Q, gộp từ 28 mã tạm của 9 part; Q-P7-01 nhập Q-19(d)) và §9 "GA-17…GA-28 — mới từ Phase 3" (12 GA, chưa duyệt) + ghi chú N12 (10H có 8 điều, `A004:484-491`). Không sửa phần khác. File case gộp: `wiki/qa/test-cases/ADM-004.md` (357 case = 269 A / 88 B). |
| 2026-12-12 | QA (qa-test-case-writer, dọn should-fix sau design review 91) | Sửa N12 (§2.3) và §11 "10H … 9 điều" → **8 điều** (`A004:484-491`, nit N-1). §8 Q-21…Q-43 đồng bộ cột case với bảng Q của `ADM-004.md` sau SF-4: bỏ [CDGG_160] khỏi Q-28, [CDGG_319] khỏi Q-31, [CDGG_307], [CDGG_318] khỏi Q-34, [CDGG_509] khỏi Q-40 (case không phụ thuộc Q đó); các liên kết còn lại đã có nhãn Q trong case. §9 thêm **GA-29** (chờ duyệt, phủ có điều kiện — case mới [CDGG_247], SF-6). File case: 358 case = 270 A / 88 B. |
| 2026-12-12 | QA (qa-test-case-writer) | Ghi nhận quyết định Hồng 2026-12-12: **đã duyệt** 11 GA GA-17, 18, 19, 20, 22, 23, 24, 26, 27, 28, 29 (quy ước thực thi / đọc chữ spec — không đổi Expected, case vẫn phủ có điều kiện; GA-20, GA-23 bỏ ghi chú "cần Hồng quyết"); **chờ BA** GA-21 và GA-25 (đổi kỳ vọng — [CDGG_372] vẫn KHÔNG tính phủ, [CDGG_523] vẫn Chờ một phần). Sửa tiêu đề §9, tiêu đề + đoạn dẫn mục GA-17…GA-29, cột Loại bảng GA (thêm trạng thái), dòng **Chặn** của Q-29, Q-31, Q-36, Q-39, Q-43, chú thích YAML `assumptions`. |
