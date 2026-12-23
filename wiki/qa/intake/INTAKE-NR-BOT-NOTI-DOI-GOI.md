---
featureId: NR-BOT-NOTI-DOI-GOI
caseCode: BNDG
title: "[NR] Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost"
sourceDoc: "tailieu/outline-2026-12-23/[NR] Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost.md (NR, ID trống, BA Đỗ Văn An, Requested by PM 21/12/2026, Priority High, Status Approved; Outline updatedAt 2026-12-23T07:18Z; tải 23/12/2026; đọc đủ 678 dòng, trích BND:<dòng>; Change Log v1.1–v1.4, bản hiệu lực v1.4 22/12/2026)"
referenceDoc: "tailieu/outline-2026-12-23/[NR] Bot noti - Thông báo khách hàng mới đăng ký tài khoản Gopany về Mattermost.md (chỉ đọc, trích BNDK:<dòng>, KHÔNG viết case)"
uiReference: "Không có UI mới trên Gopany (BND:290). Quan sát qua channel Mattermost Private 'Thông báo - Khách thay đổi gói' (BND:221) + màn Bảng giá / thanh toán hiện có (BND:66)"
createdBy: QA (qa-intake-classifier)
createdAt: 2026-12-23
phase: "1 — intake & classification (CHƯA có plan / case)"
status: high-risk-confirmed   # Hồng xác nhận 23/12/2026 (brief OUTLINE-2312 §6): shift-left Phase 2–3, gate cross-service-e2e + security-test, GA-01…14 duyệt
lane: high-risk
---

# INTAKE — NR-BOT-NOTI-DOI-GOI (BNDG) Bot noti Mattermost khi khách thay đổi gói / gói hết hạn

> Phase 1 (qa-intake-classifier). Run OUTLINE-2312 (`wiki/qa/features/OUTLINE-2312/_brief-orchestrator.md`, áp §3, §4, §5, §6, §8 của `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`).
> **Trích dẫn:** `BND:<dòng>` = file nguồn feature. `BNDK:<dòng>` = file tham chiếu "Khách hàng mới đăng ký" (chỉ đọc). `APP002:` / `ADM002:` / `ADM004:` / `ADM009:` = `tailieu/Gopany-App (2)/Gopany-App/dac-ta/{APP|ADM}/…` bản local 12/12/2026. `Case ADM-00n.md:<dòng>` = `wiki/qa/test-cases/`.
> **Config inline:** không FEAT spine; QA black-box; automation chưa cấu hình → chỉ design (Phase 1–3, 8–10). Không nạp `qa-testcase-mobile`. Case bảo mật mô tả bằng lời.

## 1. Nguồn và AC-source (B1)

- **AC-source = BND**: FR-01…FR-12 (BND:91-102), BR-01…BR-15 (BND:181-239), **AC-01…AC-39 dạng Given/When/Then, không có AC-24** (BND:246-283; AC-24 bỏ ở v1.4, BND:678 → không tạo case, không gán lại số), NT-01…NT-06 (BND:297-302), Mẫu 1…20 (BND:306-642). **Không `blocked-no-ac`.**
- **Bản chất:** tính năng phía hệ thống (không UI). 2 trigger: (a) giao dịch mua gói do khách tự tạo **có hiệu lực** → tin ngay; (b) **Job Hết hạn** 08:00 (VN) hằng ngày → tin Hết hạn. 6 loại tin (Nâng gói, Gia hạn, Đổi kỳ, Hạ gói, Mua thêm, Hết hạn) xác định theo BR-01 + BR-14 ("gói trả phí gần nhất"). Che SĐT/email (BR-07), kèm Company (BR-12), 4 môi trường → 1 channel Private (BR-10).
- Lưu ý đọc: Change Log (BND:655-678) chỉ để hiểu; thân tài liệu là căn cứ. Mẫu tin là **ví dụ** (số tiền, companyId, tên Company) → Expected so format / thứ tự dòng / nhãn / quy tắc; số tiền = "khớp số tiền thực trả của đơn" (brief §2).

### In scope (BND:47-53)
Tin khi giao dịch khách tự tạo có hiệu lực (kể cả FR-08 nội bộ kích hoạt đúng đơn khách tạo); tin Hết hạn qua Job; 6 loại tin; nội dung tin (BR-03); channel chung 4 môi trường + dòng Môi trường.

### Out of scope (BND:55-66) — KHÔNG viết case khẳng định
Màn quản lý bot; gửi lại / chạy bù Job; **gói mua trên App Store / Google Play (BND:63)**; tin tổng hợp; đổi luồng/giao diện Bảng giá–thanh toán; khách tự hạ gói/đổi kỳ ngắn hơn khi còn hạn (BND:62); giảm người dùng/dung lượng khi còn hạn (BND:64); đổi cách đưa workspace về Miễn phí (BND:61). Chỉ viết case **âm** ở chỗ FR/AC nói rõ "không gửi tin": FR-07, FR-09, FR-10, FR-11 (BND:97, 99-101), AC-14…AC-17, AC-25…AC-28.

## 2. Trục truy vết

Tài liệu đã đánh mã FR / BR / AC / NT / Mẫu → **giữ nguyên**. Intake **gán thêm** NFR-01…NFR-06 (BND:109-114), PRE-01…PRE-03 (BND:82-84), DoD-01…DoD-06 (BND:647-652). Tổng **mã truy vết chính = 97** (12 FR + 15 BR + 38 AC + 6 NT + 20 Mẫu + 6 NFR) + 9 mã phụ (PRE, DoD).

### 2.1 Bảng ánh xạ

| Mã | Nội dung rút gọn | Dòng BND |
|---|---|---|
| FR-01 | Mua gói cao hơn gói trả phí gần nhất / Company chưa từng có gói trả phí → NT-01 Nâng gói; khách không chờ gửi tin | :91 |
| FR-02 | Mua lại đúng gói đúng kỳ (hoặc đúng gói của gói nội bộ đặt; DN số lượng ít/nhiều hơn) → NT-02 Gia hạn | :92 |
| FR-03 | Đúng gói khác kỳ (kể cả DN đổi số lượng cùng đơn) → NT-03 Đổi kỳ | :93 |
| FR-04 | Mua gói thấp hơn (sau khi gói cũ hết hạn) → NT-04 Hạ gói | :94 |
| FR-05 | Gói (trả phí / tặng mã ưu đãi / nội bộ đặt) hết hạn → Job gửi NT-05; không đổi trạng thái workspace, không khóa nhân sự | :95 |
| FR-06 | DN còn hạn, mua lại cùng kỳ số người dùng/dung lượng lớn hơn → trừ tiền còn lại, kỳ tính lại từ ngày mua → NT-06 Mua thêm | :96 |
| FR-07 | Chưa thanh toán / thất bại / bỏ dở / chuyển tiền sau QR 15 phút → không tin | :97 |
| FR-08 | Chuyển khoản sai nội dung, nội bộ kích hoạt đúng đơn khách tạo → gửi tin như khách tự mua (người mua = người tạo đơn; thời gian = lúc kích hoạt) | :98 |
| FR-09 | Nội bộ tạo đơn mới/đặt/đổi/gia hạn hộ/tặng/thêm số lượng → không tin lúc thao tác; khi gói nội bộ đặt hết hạn → tin Hết hạn có Nguồn gói | :99 |
| FR-10 | Nhập mã ưu đãi tặng gói khi đăng ký → không tin lúc tặng; gói tặng hết hạn → tin Hết hạn có Nguồn gói | :100 |
| FR-11 | Người mở workspace sau hết hạn, về Miễn phí → không tin thêm | :101 |
| FR-12 | Gửi lỗi → không gửi lại; log server (ID tài khoản, companyId, loại, mã giao dịch nếu có, thời điểm, lý do); gói vẫn có hiệu lực; khách không thấy lỗi | :102 |
| BR-01 | Xác định loại theo thứ tự 1 Hết hạn → 2 Nâng → 3 Hạ → 4 Đổi kỳ → 5 Mua thêm → 6 Gia hạn; tiêu đề tin từng loại | :181, :183-190 |
| BR-02 | Điều kiện gửi: giao dịch khách tự tạo có hiệu lực (kể cả FR-08) hoặc Job; ≤ 1 tin/giao dịch; ≤ 1 tin Hết hạn/Company/ngày | :192 |
| BR-03 | Ma trận dòng × loại tin, thứ tự dòng cố định, không dòng trống/"—" | :193, :195-207 |
| BR-04 | Tên gói đúng tên Bảng giá; "Cũ → Mới"; định dạng "⏳ Gói trước: {gói}, hết hạn dd/MM/yyyy" (+ "(nội bộ đặt)"); Nguồn gói ∈ {"Mã ưu đãi","Nội bộ đặt"} | :209 |
| BR-05 | Số tiền = khách thực trả (sau giảm, sau trừ phần còn lại với Mua thêm), VNĐ, chấm nghìn, "đ" | :210 |
| BR-06 | Ngày hết hạn dd/MM/yyyy; Mua thêm tính lại từ ngày mua; tin Hết hạn = ngày gói đã hết hạn | :211 |
| BR-07 | Liên hệ: người mua (tin giao dịch) / chủ workspace (tin Hết hạn); đúng một dòng theo cách đăng ký; che SĐT (+84→0, giữ 3 số cuối, 7 dấu \*) và email (giữ ký tự đầu, 3 dấu \*, giữ từ @) | :212-214 |
| BR-08 | Thời gian: lúc kích hoạt (giao dịch) / lúc Job gửi (Hết hạn); GMT+7, dd/MM/yyyy HH:mm:ss "(VN)" | :215 |
| BR-09 | Lỗi gửi: không gửi lại, chỉ log; không ảnh hưởng thanh toán/kích hoạt | :216 |
| BR-10 | 4 môi trường → 1 channel "Thông báo - Khách thay đổi gói"; dòng đầu "🌐 Môi trường: {Dev|Staging|PreProduction|Production}"; Private; không gửi vào channel khách đăng ký mới | :217, :219-221 |
| BR-11 | Channel, mẫu tin, giờ Job do dev cấu hình cứng | :223 |
| BR-12 | Company = workspace đang thao tác mua (không lấy mặc định/Company khác); Hết hạn lấy Company có gói hết hạn; format `"companyId": <số>` + `"name": "<tên>"` thụt lề, không che | :224-231 |
| BR-13 | Kỳ ∈ {"6 tháng","12 tháng","1 tháng (ưu đãi lần đầu)","6 tháng + 1 tháng ưu đãi"}; "6+1" so như 6 tháng; "1 tháng ưu đãi" → mua 6/12 = Đổi kỳ | :232 |
| BR-14 | Gói trả phí gần nhất (gồm nội bộ đặt, không gồm gói tặng mã; hết hạn vẫn tính dù về Miễn phí) + 2 ví dụ | :233 |
| BR-15 | Job 08:00 (VN): lấy gói hết hạn hôm trước; bỏ Company đang có gói còn hạn; chỉ gửi tin; Company quá hạn trước ngày tính năng chạy không gửi; không chạy bù | :234-239 |
| NFR-01 (gán) | Tin giao dịch gửi ngay khi có hiệu lực; tin Hết hạn theo Job; mỗi thay đổi 1 tin, không gom | :109 |
| NFR-02 (gán) | Gửi tin tách khỏi luồng thanh toán/kích hoạt: không làm chậm, không làm lỗi | :110 |
| NFR-03 (gán) | Idempotent: ≤ 1 tin/giao dịch kể cả callback lặp; ≤ 1 tin Hết hạn/Company/ngày hết hạn | :111 |
| NFR-04 (gán) | Job không làm chậm hệ thống khi nhiều Company hết hạn cùng ngày | :112 |
| NFR-05 (gán) | URL webhook/token trong cấu hình server, không trong mã nguồn (chỉ kiểm gián tiếp → nhóm B / ngoài black-box) | :113 |
| NFR-06 (gán) | Log lỗi không ghi SĐT/email đầy đủ | :114 |
| PRE-01…03 (gán) | Channel chung Private + thành viên Sale/CS · Webhook 4 môi trường kèm tên môi trường · Job cấu hình chạy hằng ngày 4 môi trường | :82, :83, :84 |
| DoD-01…06 (gán) | FR+BR đã làm · AC đã kiểm · channel Private đủ 4 môi trường · Job 4 môi trường không đổi trạng thái workspace · **luồng mua/thanh toán/kích hoạt/hết hạn gói vẫn đúng như trước (regression, DoD-05 :651)** · PO nghiệm thu staging (ngoài QA, DoD-06 :652) | :647-652 |
| NT-01 | Nâng gói — "🚀 KHÁCH NÂNG CẤP GÓI" — FR-01 — Mẫu 1, 2, 3, 4, 13, 14 | :297 |
| NT-02 | Gia hạn — "🔁 KHÁCH GIA HẠN GÓI" — FR-02 — Mẫu 5, 6, 18, 19 | :298 |
| NT-03 | Đổi kỳ — "🗓️ KHÁCH ĐỔI KỲ GÓI" — FR-03 — Mẫu 7, 8, 20 | :299 |
| NT-04 | Hạ gói — "⬇️ KHÁCH HẠ GÓI" — FR-04 — Mẫu 9 | :300 |
| NT-05 | Hết hạn — "⌛ GÓI HẾT HẠN" — FR-05, FR-09, FR-10 — Mẫu 15, 16, 17 | :301 |
| NT-06 | Mua thêm — "➕ KHÁCH MUA THÊM NGƯỜI DÙNG / DUNG LƯỢNG" — FR-06 — Mẫu 10, 11, 12 | :302 |

### 2.2 Mẫu tin 1…20 (BND)

| Mẫu | Tình huống | NT | Dòng | Mẫu | Tình huống | NT | Dòng |
|---|---|---|---|---|---|---|---|
| 1 | Nâng Miễn phí → Cá nhân, SĐT | 01 | :306 | 11 | DN mua thêm dung lượng, Google | 06 | :479 |
| 2 | Nâng Cá nhân → Đội nhóm giữa kỳ, Email | 01 | :322 | 12 | DN mua thêm cả hai, SĐT | 06 | :497 |
| 3 | Nâng lên Doanh nghiệp, Google | 01 | :338 | 13 | Nâng + ưu đãi tháng đầu, Email | 01 | :515 |
| 4 | Nâng sau khi gói cũ hết hạn, SĐT | 01 | :356 | 14 | Nâng 6 tháng + 1 tháng ưu đãi, SĐT | 01 | :531 |
| 5 | Gia hạn Đội nhóm sau hết hạn, SĐT | 02 | :373 | 15 | Gói trả phí hết hạn, SĐT chủ WS | 05 | :547 |
| 6 | Gia hạn DN sau hết hạn, Apple ẩn email | 02 | :390 | 16 | Gói tặng mã ưu đãi hết hạn, Email | 05 | :562 |
| 7 | Đổi kỳ Đội nhóm 12→6 sau hết hạn, Email | 03 | :409 | 17 | Gói nội bộ đặt hết hạn, SĐT | 05 | :577 |
| 8 | Đổi kỳ DN 6→12 + tăng người dùng, Email | 03 | :426 | 18 | Gia hạn sau gói nội bộ đặt, SĐT | 02 | :592 |
| 9 | Hạ gói Đội nhóm → Cá nhân sau hết hạn, SĐT | 04 | :444 | 19 | Gia hạn DN giảm người dùng 6→4, Email | 02 | :609 |
| 10 | DN mua thêm người dùng, Email | 06 | :461 | 20 | Mua tiếp 6 tháng sau tháng ưu đãi, Google | 03 | :628 |

### 2.3 Acceptance Criteria → BR/FR (Trace chính; AC-24 không tồn tại)

| AC | Kịch bản | Trace | Dòng | AC | Kịch bản | Trace | Dòng |
|---|---|---|---|---|---|---|---|
| AC-01 | Nâng lần đầu Miễn phí → Cá nhân 6 tháng | FR-01, BR-01/03/07, Mẫu 1 | :246 | AC-21 | Mua sau gói nội bộ đặt → Gia hạn | FR-02, BR-01/04/14, Mẫu 18 | :266 |
| AC-02 | Nâng giữa kỳ Đội nhóm → DN | FR-01, BR-03, Mẫu 3 | :247 | AC-22 | Giảm người dùng sau hết hạn → Gia hạn | FR-02, BR-01/03, Mẫu 19 | :267 |
| AC-03 | Nâng kèm đổi kỳ (không phải Đổi kỳ) | FR-01, BR-01 | :248 | AC-23 | Mua tiếp sau tháng ưu đãi → Đổi kỳ | FR-03, BR-13, Mẫu 20 | :268 |
| AC-04 | Nâng sau hết hạn (Gói trước) | FR-01, BR-14, Mẫu 4 | :249 | AC-25 | Chưa thanh toán / thất bại | FR-07 | :269 |
| AC-05 | Gia hạn sau hết hạn (không phải Nâng) | FR-02, BR-14, Mẫu 5 | :250 | AC-26 | QR hết hạn rồi chuyển tiền | FR-07 | :270 |
| AC-06 | Đổi kỳ sau hết hạn | FR-03, BR-01, Mẫu 7 | :251 | AC-27 | Chuyển khoản sai nội dung | FR-08, BR-02 | :271 |
| AC-07 | Hạ gói sau hết hạn | FR-04, BR-01, Mẫu 9 | :252 | AC-28 | Nội bộ làm hộ → không tin | FR-09 | :272 |
| AC-08 | Mua thêm người dùng | FR-06, BR-05/06, Mẫu 10 | :253 | AC-29 | Người mua là nhân viên (tin mua ≠ tin Hết hạn) | BR-07, FR-05 | :273 |
| AC-09 | Mua thêm cả hai | FR-06, Mẫu 12 | :254 | AC-30 | Callback lặp → 1 tin | BR-02, NFR-03 | :274 |
| AC-10 | Đổi kỳ kèm tăng người dùng | FR-03, BR-01, Mẫu 8 | :255 | AC-31 | Job chạy lại → không thêm tin | BR-02, BR-15, NFR-03 | :275 |
| AC-11 | Kỳ ưu đãi lần đầu | BR-13, Mẫu 13 | :256 | AC-32 | Gửi lỗi (webhook xoá/Mattermost không phản hồi) | FR-12, BR-09, NFR-02/06 | :276 |
| AC-12 | Kỳ 6 + 1 tháng | BR-13, Mẫu 14 | :257 | AC-33 | Che SĐT +84 | BR-07 | :277 |
| AC-13 | Hết hạn đúng ngày | FR-05, BR-15, Mẫu 15 | :258 | AC-34 | Che email Google (không dòng SĐT) | BR-07 | :278 |
| AC-14 | Về Miễn phí → không tin | FR-11, BR-15 | :259 | AC-35 | Ghi đúng môi trường, tách channel | BR-10 | :279 |
| AC-15 | Quá hạn trước ngày tính năng chạy | BR-15 | :260 | AC-36 | Quyền xem channel Private | BR-10, PRE-01 | :280 |
| AC-16 | Mua lại trước giờ Job | BR-15, FR-05 | :261 | AC-37 | Đúng Company đang mua (2 Company) | BR-12 | :281 |
| AC-17 | Nội bộ gia hạn hộ trước giờ Job | FR-09, BR-15 | :262 | AC-38 | Company trong tin Hết hạn | BR-12, FR-05 | :282 |
| AC-18 | Gói tặng mã ưu đãi → tin Hết hạn Nguồn gói | FR-10, BR-03/04 | :263 | AC-39 | Format Company 2 dòng thụt lề | BR-12 | :283 |
| AC-19 | Mua sau gói tặng → Nâng Miễn phí → Cá nhân | BR-14, FR-01 | :264 | | | | |
| AC-20 | Gói nội bộ đặt hết hạn, không dòng Kỳ | FR-09, BR-03/04, Mẫu 17 | :265 | | | | |

**Độ phủ AC:** mọi FR có ≥ 1 AC (FR-08: AC-27; FR-11: AC-14; FR-12: AC-32). Mọi BR có AC **trừ BR-05, BR-06 (chỉ qua AC-08), BR-08, BR-09 (qua AC-32), BR-11 (cấu hình cứng, kiểm gián tiếp)**.

### 2.4 Quy tắc có trong BR/bảng nhưng không có AC riêng (nhóm A, Trace ghi BR — quy ước Hồng)

- **BR-03 ma trận (BND:195-207):** từng ô loại × dòng (Gói trước "Có nếu gói gần nhất đã hết hạn" cho Nâng/Gia hạn/Đổi kỳ, "Có" cho Hạ gói, "Không" cho Mua thêm/Hết hạn; Người dùng/Dung lượng "cũ → mới nếu đổi (tăng hoặc giảm)" cho Gia hạn; "Số tiền: Không" cho Hết hạn; "Nguồn gói" chỉ Hết hạn; dòng Liên hệ người mua vs chủ workspace; thứ tự dòng; không dòng trống/"—").
- **BR-01 từng hàng điều kiện** (Nâng/Hạ không phụ thuộc kỳ; Đổi kỳ không xét khi gói gần nhất là nội bộ đặt; Mua thêm "và/hoặc").
- **BR-04** (định dạng Gói trước + "(nội bộ đặt)"), **BR-05** (chấm nghìn, "đ"), **BR-06** (dd/MM/yyyy), **BR-08** (dd/MM/yyyy HH:mm:ss "(VN)", GMT+7), **BR-12** (name giữ nguyên, không che, companyId không ngoặc kép).
- **BR-15** từng gạch: giờ 08:00, lấy gói hết hạn "ngày hôm trước", bỏ Company đang có gói còn hạn bất kể ai kích hoạt, không chạy bù.
- **FR-09 / FR-10** vế "khi hết hạn → tin Hết hạn có Nguồn gói" (AC-18, AC-20 chỉ ví dụ), **FR-08** (thời gian = lúc nội bộ kích hoạt).
- **NFR-01 / NFR-02 / NFR-04** (gửi ngay, tách luồng, Job nhiều Company) — chỉ quan sát được gián tiếp.

## 3. Test-risk assessment (B2–B3, `wiki/RISK_LANES.md` § Lanes — QA)

| Flag QA | Châm? | Lý do |
|---|---|---|
| `data-integrity` | **Có (flag), không châm hard gate — điểm biên** | Tin hiển thị **số tiền, ngày hết hạn, gói cũ→mới, số người dùng/dung lượng** cho Sale/CS ra quyết định chăm sóc; bot chỉ **đọc + gửi**, không ghi tiền/số dư/migration (BND:110) nên theo chữ gate ("sai lệch dữ liệu tiền… không rollback được") **không châm**. Nhưng NFR-02 + DoD-05 yêu cầu bot **không làm hỏng** luồng thanh toán/kích hoạt (đây mới là rủi ro dữ liệu thật) → thiết kế regression luồng mua gói. Xem §9 mục 2 |
| `security-test` | **Có — đề xuất coi là hard gate** | Dữ liệu cá nhân (SĐT/email) phải che đúng (BR-07), channel **Private** chỉ thành viên xem (BR-10, AC-36), log không ghi SĐT/email đầy đủ (NFR-06), webhook/token không trong mã nguồn (NFR-05). Mục tiêu 1.1 (BND:20) "Bảo vệ dữ liệu cá nhân của khách" → cần test **rò rỉ PII** (đúng chữ gate "cần test rò rỉ") dù không đổi permission/auth của sản phẩm. Điểm biên, xem §9 mục 1 |
| `regression-scope` | **Có** | Hook vào luồng chính đã ship: Bảng giá → thanh toán → callback → kích hoạt gói → hết hạn gói (BND:66, :651); bot tách luồng, lỗi bot không được làm hỏng luồng |
| `cross-service-e2e` | **Có — hard gate** | Flow xuyên Web Gopany (FE) → BE → **Cổng thanh toán (callback)** → **Mattermost (hệ ngoài)** và Job hằng ngày; contract nhiều bên (BND:122-176); 4 môi trường. Verify E2E bắt buộc (DoD-03/04: "cả 4 môi trường đều gửi được tin") |
| `multi-tenant-isolation` | **Có (flag), không châm hard gate — điểm biên** | BR-12/AC-37: tin phải đúng **Company đang thao tác** (tài khoản thuộc 2 Company không được lấy nhầm Company mặc định). Là đúng-sai định danh Company trong tin nội bộ, không phải cô lập dữ liệu giữa tenant cho người dùng cuối; channel chỉ nội bộ Gopany. Vẫn bắt buộc nhóm case riêng (AC-37, AC-38, AC-39) |
| `flaky-risk` | **Có** | Job 08:00 theo giờ; "hết hạn hôm trước"; callback lặp; async gửi tin; thứ tự "mua lại trước giờ Job" (AC-16/17); Mattermost/webhook phụ thuộc mạng; biên 23:59 → 00:00 |
| `no-ac-source` | Không | Đủ FR/BR/AC |

**Số flag (ngoài no-ac-source): 6** (`data-integrity`, `security-test`, `regression-scope`, `cross-service-e2e`, `multi-tenant-isolation`, `flaky-risk`) ≥ 4 → **high-risk theo số đếm**. **Hard gate châm chắc: `cross-service-e2e`; đề xuất châm thêm `security-test`** (§9 mục 1); `data-integrity` và `multi-tenant-isolation` giữ ở mức flag. Không có claim FEAT → không có mâu thuẫn claim ↔ nội dung.

**Lane = `high-risk`** → status `high-risk-pending-confirmation` (parent DỪNG xin Hồng xác nhận scope; theo quyết định 30/10 + 17/12 gate high-risk chọn tiếp Phase 2–3 shift-left, case phụ thuộc Q ghi `Chờ Q-nn`).

### Test depth (B4)
High-risk: Happy / Edge / Error **đủ AC (38 AC, bỏ AC-24) + BR-01…BR-15 + FR-01…FR-12 + 20 Mẫu** + nhóm **security (lời, không payload)** + **exploratory** (charter) + **regression** (luồng mua gói còn đúng như trước; thiết kế sẵn để automate — chưa cấu hình → chỉ design) + confirm scope với Hồng.
**a11y: KHÔNG áp dụng** (feature không có UI mới, BND:290; kênh đích là Mattermost) — lệch mặc định high-risk, đề xuất bỏ (§9 mục 3).

### Recommended test types (B5)
- `acceptance` — luôn (38 AC + BR không AC).
- `system` — stateful theo thời gian: gói trước đó (trả phí / tặng / nội bộ đặt) × thay đổi → loại tin; Job × trạng thái Company.
- `e2e` — `cross-service-e2e`: mua gói trên web (sandbox/QR) → callback → kích hoạt → tin trong Mattermost; Job 08:00 → tin Hết hạn; 4 môi trường.
- `regression` — `regression-scope` + high-risk: luồng Bảng giá / thanh toán / kích hoạt / hết hạn gói không đổi khi bot bật, và khi bot lỗi (AC-32).
- `exploratory` — high-risk + `flaky-risk`: tên Company lạ, Markdown render dấu \*, 2 giao dịch gần nhau, biên 23:59 → 00:00, callback lặp trong lúc Job chạy.
- `perf-smoke` — NFR-04 (nhiều Company hết hạn cùng ngày), NFR-02 (không làm chậm thanh toán); chỉ smoke, không ngưỡng ms.
- Không recommend: `a11y` (không UI); unit/integration/contract (của dev).

### Suggested skills (B6)
`qa-test-design` (decision-table cho BR-01 × BR-14 × kỳ × số lượng; state-transition theo thời gian; boundary 23:59/00:00, 15 phút QR) · `qa-test-types` · `qa-api-test` (callback lặp, webhook lỗi — mô tả bằng lời) · `qa-e2e-playwright` (chỉ khi cấu hình automation; luồng web mua gói) · `qa-test-data` (Company theo trạng thái gói/thời gian, người mua theo cách đăng ký, tài khoản 2 Company) · `qa-defect` · `qa-exit-criteria`. **Không nạp `qa-testcase-mobile`** (brief §5).

## 4. Câu hỏi cần BA/Dev (Q-01…Q-21; Q-22…Q-27 bổ sung sau gộp, bảng ngay dưới)

Phân loại: **Chặn cục bộ** = một nhóm case chưa khẳng định được → viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". **Không chặn** = xử lý bằng giả định GA hoặc nhóm B ĐO & GHI. **Không có Q chặn toàn cục** (Q-11 tên gói xử lý bằng GA-02 + xác nhận môi trường).

| Q | Câu hỏi | Căn cứ | Chặn? | Case ảnh hưởng (ước) | Xử lý tạm |
|---|---|---|---|---|---|
| Q-01 | **Mốc hết hạn:** "Hết hạn dd/MM/yyyy" = còn dùng hết ngày đó (23:59:59) hay hết từ 00:00? Gói còn/hết hạn tại biên ngày quyết định "Gói trước", Nâng/Gia hạn vs Mua thêm, Job "hết hạn hôm trước" | BND:204, :235, :261, :526 (Mẫu 13 Hết hạn 21/01/2027) vs :639, :641 (Mẫu 20 mua tiếp 21/01/2027 11:02, **không** Gói trước) vs :573-574 (Mẫu 16 Hết hạn 20/01, Job 21/01) | Không chặn | ~6 | GA-01 (hết ngày; Mẫu 20 làm chuẩn) |
| **Q-02** | **Gói nội bộ đặt Doanh nghiệp còn hạn, khách mua lại DN số lượng lớn hơn:** BR-01 #5 Mua thêm đòi "cùng kỳ", nhưng gói nội bộ **không có kỳ** (BND:33); #6 Gia hạn "cùng gói với gói nội bộ đặt (không xét kỳ)". Ra Mua thêm hay Gia hạn? Số lượng nhỏ hơn thì sao? | BND:189-190, :33, :64 | **Chặn cục bộ** | ~3 | Chỉ khẳng định ca gói nội bộ đã **hết hạn** (AC-21, Mẫu 18); ca còn hạn `Chờ Q-02`, không tính phủ |
| Q-03 | **FR-01 "Company chưa từng có gói trả phí"** (BND:91) vs định nghĩa/BR-14 coi **gói nội bộ đặt** là gói gần nhất (BND:32, :233, AC-21 :266). Company chỉ từng có gói nội bộ đặt (hết hạn), khách mua lần đầu: so với gói nội bộ (Nâng/Hạ/Gia hạn) hay "Miễn phí → X"? | BND:91, :186, :32, :233 | Không chặn | ~3 | GA-03 (theo BR-14 + AC-21) |
| **Q-04** | **Nội bộ gia hạn hộ / đổi gói / "tặng gói" (FR-09)** vs "gói nội bộ đặt" (BND:33) vs "gói tặng từ mã ưu đãi": gói **khách mua rồi nội bộ gia hạn hộ/đổi** khi hết hạn thì tin Hết hạn có "Nguồn gói: Nội bộ đặt" không? có dòng Kỳ không? Nội bộ "tặng gói" thuộc nhóm nào? BR-04 chỉ có 2 giá trị Nguồn gói | BND:99, :33, :209, :236, :200 | **Chặn cục bộ** | ~4 | Khẳng định riêng ca "nội bộ đặt gói trực tiếp" (AC-20) và "mã ưu đãi" (AC-18); ca gia hạn hộ/đổi/tặng khi hết hạn `Chờ Q-04` |
| Q-05 | **Số tiền** có gồm VAT / giảm giá đối tác / dòng "Thanh toán lần đầu" không? APP-002 tóm tắt có VAT và dòng Thanh toán lần đầu (BR-05 "thực trả") | BND:210 · APP002:115, :175 | Không chặn | ~5 | GA-05 (= Tổng thanh toán của đơn, đối chiếu màn thanh toán/đơn) |
| Q-06 | **Kỳ trong tin Hết hạn** của gói trả phí kỳ ưu đãi ("1 tháng (ưu đãi lần đầu)", "6 tháng + 1 tháng ưu đãi"): hiện đủ chuỗi hay ẩn? BR-03 chỉ ẩn Kỳ cho gói tặng mã/nội bộ đặt. Chú ý v1.3 từng coi tháng ưu đãi như gói tặng, v1.4 bỏ | BND:200, :232, :676 vs :678 | Không chặn | ~2 | GA-06 (hiện đủ chuỗi theo BR-13) |
| Q-07 | **Hạ gói khi gói cũ còn hạn:** FR-04 giới hạn "sau khi gói cũ hết hạn" nhưng BR-01 #3 không giới hạn; hệ thống có chặn mua gói thấp hơn khi còn hạn không? Nếu mua được thì tin ra sao (Gói trước có "hết hạn" tương lai?) | BND:94, :187, :199, :62 | Không chặn | ~1 | Nhóm B ĐO & GHI (không khẳng định ngoài chữ BR) |
| Q-08 | **Mua thêm "và/hoặc lớn hơn"** (BR-01 #5): tăng người dùng nhưng **giảm** dung lượng cùng đơn (hệ thống cho không?); DN còn hạn, cùng kỳ, số lượng **bằng nhau** → Gia hạn? | BND:189, :190, :64 | Không chặn | ~2 | GA-10 (chỉ tăng; ca bằng nhau → Gia hạn theo #6) + ĐO & GHI |
| Q-09 | **Nâng gói / Đổi kỳ giữa kỳ có trừ phần tiền còn lại gói cũ không?** BR-05 chỉ nêu Mua thêm; Mẫu 2 (9.767.800) = Mẫu 5 (cùng giá Đội nhóm 12 tháng) gợi ý **không trừ**; Mẫu 8 giữa kỳ | BND:210, :332, :384, :438 | Không chặn | ~2 | Expected "số tiền = số tiền thực trả của đơn" (GA-05), không so giá bảng |
| Q-10 | **Markdown Mattermost:** chuỗi 7 dấu \* (SĐT che) và 3 dấu \* (email) có bị render thành đậm/nghiêng và mất dấu không? Mẫu tin để trong code fence nên chưa rõ tin thật gửi dạng nào | BND:213-214, :304, :318 | Không chặn | ~14 (mọi case che) | GA-08 |
| Q-11 | **Tên gói:** BND dùng Miễn phí / Cá nhân / Đội nhóm / Doanh nghiệp ("trên màn Bảng giá", BND:29) trong khi spec app 12/12 dùng **Cơ bản / Mở rộng / Tùy chỉnh** và admin tạo gói tự do (xem §6). Môi trường test hiển thị bộ tên nào? Gói tạo mới xếp "cao/thấp" theo gì? | BND:29, :209 · APP002:332, :335 · case ADM-003.md (56 chỗ "Cơ bản") | Không chặn (cần Hồng xác nhận môi trường) | mọi case | GA-02 |
| Q-12 | **Kỳ do admin tự khai** (ADM-002: 1–12 tháng, mặc định "Tháng", "Năm") vs BR-13 chỉ 4 giá trị: kỳ khác (3 tháng, tên kỳ tuỳ ý) hiện thế nào? | BND:232 · ADM002:39, :376 | Không chặn | 0 (ngoài phạm vi) | Chỉ kiểm 4 giá trị BR-13; báo BA |
| Q-13 | **Kỳ cũ → mới khi kỳ cũ là kỳ ưu đãi "6 tháng + 1 tháng ưu đãi"** (so như 6 tháng, BR-13): mua 12 tháng → "6 tháng + 1 tháng ưu đãi → 12 tháng" hay "6 tháng → 12 tháng"? (chỉ AC-23 có ví dụ "1 tháng (ưu đãi lần đầu) → 6 tháng") | BND:232, :200, :268 | Không chặn | ~1 | ĐO & GHI |
| Q-14 | **SĐT/email ngoài mẫu:** SĐT quốc tế không +84 / dưới 3 số; email không có "@"/ký tự đầu đặc biệt; tài khoản đăng ký bằng Email nhưng có thêm SĐT; người mua đổi SĐT/email sau đăng ký | BND:212-214 | Không chặn | ~4 | GA-09 (chỉ SĐT VN đầu 0/+84; còn lại ĐO & GHI) |
| **Q-15** | **"Ngày tính năng chạy"** (BR-15 :238, AC-15): mốc cụ thể mỗi môi trường? Dev cung cấp cách dựng Company hết hạn trước mốc (trên môi trường đã chạy lâu) | BND:238, :260 | **Chặn cục bộ (hẹp — sửa 23/12 theo brief OUTLINE-2312 §6 mục 2)** | ~1 | GA-12 đã duyệt → case AC-15 chính **khẳng định** (Dev đặt mốc; thiếu → Blocked môi trường, không Chờ). Chỉ còn **1 case biên** "hết hạn đúng ngày T−1 có thuộc 'trước ngày tính năng chạy' không" → `Chờ Q-15` (TP §5.2 mục 2) |
| Q-16 | **Idempotent sau gửi lỗi:** giao dịch/ngày hết hạn đã **gửi lỗi** (không có tin), sau đó callback lặp / Job chạy lại có gửi bù không? BR-09 "không gửi lại" vs BR-02 "tối đa 1 tin" | BND:111, :192, :216, :274-276 | Không chặn | ~2 | Nhóm B ĐO & GHI |
| Q-17 | **Tên Company đặc biệt** (dấu ngoặc kép, xuống dòng, ký tự Markdown, emoji, rất dài, tiếng Việt có dấu): escape trong dòng `"name": "…"` thế nào? | BND:224-231 | Không chặn | ~3 | Nhóm B ĐO & GHI (mô tả bằng lời) |
| Q-18 | **Mã ưu đãi tặng gói khi đăng ký:** tạo ở đâu, ai cấp, thời hạn (AC-18: 30 ngày)? **Không có spec** trong `dac-ta/` (grep "mã ưu đãi tặng/tặng gói" chỉ ra gói điểm GOni, không liên quan); khác ADM-009 "ưu đãi đăng ký lần đầu" (1 tháng **có trả tiền**) — dễ nhầm thuật ngữ | BND:39, :60, :100, :263-264 · ADM009:41 | Không chặn (Blocked môi trường nếu thiếu mã/hook) | ~5 | Dev/QA lead cấp mã; thiếu → Blocked môi trường |
| **Q-19** | **"6 tháng + 1 tháng ưu đãi":** ai được hưởng và số tiền? APP-002 chỉ có khi **đăng ký qua đối tác** (kỳ 6/12 + dòng Thanh toán lần đầu +28.000 ví dụ, giảm % đối tác không áp vào dòng này), còn không qua đối tác thì công tắc chọn **một** trong 1 tháng ưu đãi / 6 / 12 tháng. BND AC-12 không nêu điều kiện; Mẫu 14 Số tiền 336.000 = **đúng giá kỳ 6 tháng** của Mẫu 7 (không cộng tháng ưu đãi, không giảm) | BND:30, :232, :257, :541, :384 · APP002:49, :116, :175, :207 | **Chặn cục bộ** | ~2 (AC-12, Mẫu 14) | Vế loại tin/Kỳ/Hết hạn +7 tháng khẳng định; vế **Số tiền** và điều kiện đăng ký qua đối tác `Chờ Q-19` |
| Q-20 | **Mua thêm "kỳ tính lại từ ngày mua"** (BR-06/FR-06, v1.2 bỏ "giữ nguyên ngày hết hạn", BND:662) vs ADM-004 Quy tắc 10 "hạn dùng giữ nguyên ngày hết kỳ" (điểm GOni mua thêm người dùng). Hai hạn khác chủ thể (gói vs điểm) hay mâu thuẫn? | BND:96, :211, :662 · ADM004:319 | Không chặn | 0 (chỉ báo chéo) | Không viết case ADM; báo BA |
| Q-21 | **Gia hạn / Mua lại khi gói còn hạn** (cùng gói cùng kỳ, không phải DN): ngày hết hạn mới cộng dồn hay tính từ ngày mua? BND chỉ có Mẫu sau hết hạn; ADM-004 Quy tắc 08 nói "gia hạn sớm" có khái niệm | BND:92, :190, :211 · ADM004:317 | Không chặn | ~2 | Expected "ngày hết hạn = ngày hệ thống hiển thị cho gói sau kích hoạt" (không tự tính) |

**Bổ sung sau Phase 3 + gộp (23/12/2026) — Q-22…Q-27** (Q mới do writer 4 part phát sinh; mã tạm Q-P1-01, Q-P2-01/02, Q-P3-01, Q-P4-01/02 → chính thức theo `wiki/qa/test-cases/_parts-NR-BOT-NOTI-DOI-GOI/ID-MAP.md` §2). Case = ID gộp trong `wiki/qa/test-cases/NR-BOT-NOTI-DOI-GOI.md`:

| Q | Câu hỏi | Căn cứ | Chặn? | Case ảnh hưởng | Xử lý tạm |
|---|---|---|---|---|---|
| Q-22 | **Gói tặng từ mã ưu đãi còn hạn + khách mua gói trả phí:** có cho mua ngay không; ngày hết hạn gói mới cộng dồn phần ngày tặng còn lại hay tính từ ngày mua (BND chỉ nói gói tặng không tính cho loại tin) | BND:32, :233 | Không chặn | `[BNDG_008]` (A tham chiếu) | Loại tin khẳng định (Nâng gói "Miễn phí → Cá nhân"); ngày hết hạn = ngày hệ thống hiển thị, ghi Actual |
| Q-23 | **Gói hết hạn hôm trước, có người mở workspace trước giờ Job (đã về Miễn phí):** Job 08:00 có gửi tin Hết hạn không; Miễn phí có tính là "gói còn hạn" của BR-15 gạch 2 không | BND:101, :236-237, :259 | Không chặn | `[BNDG_126]` (B) | Nhóm B ĐO & GHI |
| Q-24 | **Chuyển tiền sau khi QR hết hạn, nội bộ kiểm tiền rồi kích hoạt đúng đơn đó:** áp FR-07 (không tin) hay FR-08 (gửi như khách tự mua); công cụ nội bộ có cho kích hoạt đơn đã hết hạn QR không | BND:97-98, :270-271 | Không chặn | `[BNDG_127]` (B) | Nhóm B ĐO & GHI |
| Q-25 | **Kích hoạt ngày 29 / 30 / 31 mà tháng đích không có ngày đó:** hạn là cuối tháng đích hay tràn sang tháng sau (BR-06 chỉ có ví dụ ngày 15) | BND:211 | Không chặn | `[BNDG_132]` (B) | Nhóm B ĐO & GHI; T chọn ngày 01–28 |
| Q-26 | **"Company mặc định" của tài khoản (BR-12) là gì:** workspace tự mở khi đăng nhập, mở gần nhất hay cài đặt riêng — cần để dựng AC-37 | BND:224, :281 | Không chặn | `[BNDG_105]`, `[BNDG_106]` (A tham chiếu) | Case dùng "workspace tự mở khi đăng nhập", ghi cách đặt thực tế ở Data |
| Q-27 | **Log lỗi gửi tin Hết hạn (FR-12) ghi "ID tài khoản" của ai** khi Job gửi — chủ workspace? | BND:102 | Không chặn | `[BNDG_112]` (A tham chiếu) | Expected chỉ khẳng định có trường, giá trị ghi Actual; gửi BA / Dev |

**Tổng: 27 Q — 4 chặn cục bộ (Q-02, Q-04, Q-15, Q-19), 23 không chặn, 0 chặn toàn cục** (21 Q ban đầu: 4 chặn / 17 không chặn; Q-22…Q-27 đều không chặn). Case thực `Chờ Q-nn` sau Phase 3 = 10: Q-02 `[BNDG_036]`–`[BNDG_038]`, Q-04 `[BNDG_060]`–`[BNDG_063]`, Q-15 `[BNDG_054]`, Q-19 `[BNDG_011]`, `[BNDG_012]`. Q-13 có case ĐO & GHI `[BNDG_131]`.

## 5. Giả định (GA-01…GA-14) — **ĐÃ DUYỆT 23/12/2026** (Hồng, brief OUTLINE-2312 §6 mục 2; ban đầu là đề xuất chờ gate)

| GA | Giả định | Dùng cho |
|---|---|---|
| **GA-01** | "Hết hạn dd/MM/yyyy" = gói dùng được hết ngày đó (đến 23:59:59 VN); mua trong ngày hết hạn = gói còn hạn (không Gói trước, Mẫu 20); từ 00:00 ngày kế = đã hết hạn (AC-16); Job 08:00 lấy gói có ngày hết hạn = hôm qua | Q-01; BR-01/14/15, AC-13, AC-16 |
| **GA-02** | Tên gói trong tin = tên hiển thị trên màn Bảng giá **tại môi trường test** (BR-04); Expected viết theo 4 tên BND (Miễn phí / Cá nhân / Đội nhóm / Doanh nghiệp); nếu môi trường hiển thị bộ tên khác thì ghi Actual, không đổi Expected; thứ tự thấp → cao theo BND:29 | Q-11; BR-01, BR-04 |
| **GA-03** | Gói nội bộ đặt tính như gói trả phí gần nhất cho BR-01 (AC-21, BR-14), kể cả khi FR-01 viết "chưa từng có gói trả phí"; Company chỉ có gói tặng mã ưu đãi (hoặc chưa từng) = Miễn phí (AC-19) | Q-03; FR-01, BR-14 |
| **GA-04** | Khi định nghĩa "Gói trả phí gần nhất" (BND:32) và BR-14 (BND:233) khác chữ, **BR-14 là bản hiệu lực**; "gói cuối cùng Company đã dùng" = gói cuối cùng trước khi hết hạn, dù workspace đã về Miễn phí hay chưa | BR-14 |
| **GA-05** | Số tiền kỳ vọng = **tổng khách thực trả của đơn** (đối chiếu đơn / màn thanh toán, gồm VAT nếu màn đó gồm), không tính từ bảng giá cố định; định dạng chấm nghìn + " đ" | Q-05, Q-09; BR-05 |
| **GA-06** | Tin Hết hạn gói trả phí hiện Kỳ đủ chuỗi theo BR-13 (kể cả "1 tháng (ưu đãi lần đầu)", "6 tháng + 1 tháng ưu đãi"); chỉ gói tặng mã ưu đãi và gói nội bộ đặt **ẩn** Kỳ | Q-06; BR-03 |
| **GA-07** | Tin Hết hạn gói Doanh nghiệp hiện Người dùng/Dung lượng = giá trị của gói vừa hết hạn (BND không có mẫu minh hoạ) | BR-03 (:201-202) |
| **GA-08** | Kiểm nội dung tin trên **văn bản gốc** (Sửa/Copy text) + quan sát hiển thị; nếu Mattermost render Markdown làm mất/đổi dấu \* thì ghi Actual, không tự coi là lỗi bot | Q-10; BR-07 |
| **GA-09** | Chỉ khẳng định che với SĐT Việt Nam (đầu 0 hoặc +84, ≥ 10 số) và email đủ dạng `local@domain`; ca khác ĐO & GHI | Q-14; BR-07 |
| **GA-10** | Hệ thống không cho giảm người dùng/dung lượng khi gói còn hạn (BND:64) → không viết case giảm khi còn hạn; sau hết hạn thì Gia hạn kèm "cũ → mới" (AC-22) | Q-08; BR-01, BR-03 |
| **GA-11** | Mỗi môi trường (Dev / Staging / PreProduction / Production) chạy **1 lần** trong Round (AC-35); môi trường không truy cập được = Blocked môi trường theo từng môi trường, không Chờ Q | BR-10, AC-35 |
| **GA-12** | "Ngày tính năng chạy" = ngày triển khai Job trên môi trường đang test; Dev đặt mốc / seed Company hết hạn trước mốc; thiếu → Blocked môi trường | Q-15; BR-15, AC-15 |
| **GA-13** | Không assert ms: "gửi ngay" = tin xuất hiện trong cửa sổ quan sát 1 phút sau khi gói có hiệu lực; tin Hết hạn trong 08:00–08:05 (Mẫu 15 08:00:05); Thời gian trong tin so với thời điểm kích hoạt lấy từ đơn/lịch sử gói ± 1 phút | NFR-01, BR-08 |
| **GA-14** | Mẫu tin 1…20 là ví dụ: Expected so format / thứ tự dòng / nhãn / quy tắc, không so đúng số tiền, companyId, tên Company mẫu (brief §2); seed Company/người mua đặt tên cụ thể ngay trong TP | Mẫu 1-20, BR-12 |

## 6. Rà mâu thuẫn nội bộ tài liệu

Mỗi mâu thuẫn → Q hoặc GA. Mục "Khớp" ghi để planner không tạo case dư.

| # | Mâu thuẫn / điểm lệch | Dòng BND | Xử lý |
|---|---|---|---|
| M-01 | **BR-01 #5 Mua thêm yêu cầu "cùng kỳ"** nhưng gói nội bộ đặt không có kỳ; #6 Gia hạn lại viết riêng "cùng gói với gói nội bộ đặt (không xét kỳ)" → DN nội bộ đặt còn hạn + mua lớn hơn: #5 hay #6? | :189-190, :33 | **Q-02** (chặn cục bộ) |
| M-02 | **FR-01 "chưa từng có gói trả phí"** vs định nghĩa/BR-14 gói nội bộ đặt cũng là gói gần nhất (AC-21) | :91, :32, :233, :266 | Q-03 → GA-03 |
| M-03 | **Định nghĩa "Gói trả phí gần nhất" (:32) khác chữ BR-14 (:233):** :32 "gói cuối cùng Company đã dùng" + câu "chưa từng có gói được tính thì coi như Miễn phí"; BR-14 "gói cuối cùng trước khi hết hạn, dù workspace đã về Miễn phí hay chưa" + 2 ví dụ | :32, :233 | GA-04 (BR-14 hiệu lực) |
| M-04 | **BR-01 thứ tự xét vs FR:** FR-02 "DN mua lại số lượng ít hơn hoặc nhiều hơn" (Gia hạn) vs FR-06 + BR-01 #5 (DN còn hạn + lớn hơn = Mua thêm): phân biệt duy nhất = còn hạn hay đã hết hạn → phụ thuộc mốc hết hạn; FR-03 "kể cả DN đổi số lượng" khớp #4 trước #5 (AC-10) | :92-93, :96, :189-190 | Q-01 → GA-01; Khớp phần còn lại |
| M-05 | **FR-04 "sau khi gói cũ hết hạn"** vs BR-01 #3 "gói mới thấp hơn (không phụ thuộc kỳ)" không nêu điều kiện hết hạn; Out-of-scope nói chưa có chức năng tự hạ gói giữa kỳ | :94, :187, :62 | Q-07 (ĐO & GHI) |
| M-06 | **BR-03 dòng Kỳ của tin Hết hạn:** ẩn khi gói tặng mã/nội bộ đặt (khớp Mẫu 16, 17, AC-20); nhưng **AC-13 chỉ ghi "Kỳ"** (không giá trị) và chỉ **Mẫu 15** (Đội nhóm 12 tháng) minh hoạ; không mẫu cho Kỳ ưu đãi ("1 tháng…", "6+1") và không mẫu Hết hạn Doanh nghiệp (Người dùng/Dung lượng) | :200, :258, :547-560, :565-590 | Q-06 → GA-06, GA-07 |
| M-07 | **Nguồn gói chỉ 2 giá trị** ("Mã ưu đãi", "Nội bộ đặt") nhưng FR-09 liệt kê thêm "đổi gói, gia hạn hộ, tặng gói, thêm số lượng hộ" — không nói gói đã bị nội bộ thay/gia hạn hộ khi hết hạn gắn Nguồn gói/Kỳ gì | :99, :205, :209, :236 | **Q-04** (chặn cục bộ) |
| M-08 | **Mốc ngày hết hạn:** Mẫu 13 Hết hạn 21/01/2027 và Mẫu 20 mua tiếp **21/01/2027 11:02** không có Gói trước (còn hạn) ↔ AC-16 mua 22/06 07:00 khi hết hạn 21/06 (đã hết) ↔ Mẫu 16 Hết hạn 20/01, Job 21/01; chưa có câu chốt giờ | :526, :639-641, :261, :571-574 | Q-01 → GA-01 |
| M-09 | **BR-06 / BR-03 ngày hết hạn "Mua thêm tính lại từ ngày mua"** (v1.2 đổi, BND:662) vs Gia hạn khi còn hạn: không nói cộng dồn hay từ ngày mua | :211, :204, :662 | Q-21 |
| M-10 | **BR-05 "số tiền thực trả… trừ phần còn lại" chỉ nhắc Mua thêm**; Mẫu 2 (nâng giữa kỳ) giá bằng Mẫu 5 (gia hạn đầy đủ) → suy ra không trừ; Mẫu 8 (đổi kỳ giữa kỳ) không rõ | :210, :332, :384, :438 | Q-09 → GA-05 |
| M-11 | **Mẫu 14 "6 tháng + 1 tháng ưu đãi" Số tiền 336.000 = giá 6 tháng thuần (= Mẫu 7)**, trong khi APP-002 cộng thêm dòng Thanh toán lần đầu (tháng ưu đãi có trả tiền) và chỉ có khi đăng ký qua đối tác | :541, :420, :30, :232 · APP002:49, :175 | **Q-19** (chặn cục bộ) |
| M-12 | **Giá tối thiểu tháng ưu đãi 1.000đ (Change Log v1.4):** lý do bỏ AC-24 "admin bắt giá ưu đãi tối thiểu 1.000đ, hệ thống không cho mua đơn 0đ". Khớp ADM-009 (giá ưu đãi ≥ 1.000đ); **nhưng** đơn 0đ vẫn có thể xảy ra ở chỗ khác (gói tặng mã không qua đơn — đúng ý BND; đơn qua đối tác bỏ dòng Thanh toán lần đầu và giảm %?). Đây là dòng Change Log, không phải thân → không tạo case "đơn 0đ"; AC-11/Mẫu 13 (19.000 đ) khớp | :678, :256, :525 · ADM009:120, :196 | Ghi nhận; không case; báo chéo (§7) |
| M-13 | **Tên gói BND ≠ tên gói spec app 12/12** (Cá nhân/Đội nhóm/Doanh nghiệp vs Cơ bản/Mở rộng/Tùy chỉnh); BND tuyên bố "4 gói trên màn Bảng giá, xếp thấp → cao" | :29, :209 · APP002:332, :335 | Q-11 → GA-02 |
| M-14 | **Tên thuật ngữ gần nhau:** "mã ưu đãi tặng gói" (gói free, không qua đơn) vs "ưu đãi lần đầu / tháng ưu đãi" (1 tháng có trả tiền) vs "nội bộ tặng gói" (FR-09) — dễ nhầm khi dựng seed | :39, :30, :99-100, :676-678 | Q-04, Q-18; planner đặt tên seed riêng |
| M-15 | **Sequence diagram "Related BR" thiếu BR-03…BR-06, BR-08, BR-11, BR-13** | :119 | Cosmetic, không case |
| M-16 | **BR-01 bảng liệt kê "Hết hạn" ở hàng 1 trong bảng so gói** nhưng điều kiện là Job, không phải so gói → thứ tự "xét từ trên xuống" không có ý nghĩa với hàng 1 | :181, :185 | Ghi nhận, không case |
| M-17 | **BR-15 "bỏ qua Company đang có gói còn hạn"** vs AC-16/17 (khách / nội bộ gia hạn trước giờ Job): khớp; vế "không có tin gia hạn" ở AC-17 khớp FR-09 | :236, :261-262, :99 | Khớp |
| M-18 | **NT-01…NT-06 ↔ Mẫu 1…20:** 6+4+3+1+3+3 = 20, mọi mẫu được dẫn đúng một lần; tiêu đề NT khớp BR-01 | :297-302, :183-190 | Khớp |
| M-19 | **BR-03 ma trận ↔ 20 Mẫu:** thứ tự dòng, dòng Gói trước (Mẫu 3, 8, 10-14, 20 không có vì gói còn hạn/chưa từng có gói), Kỳ cũ → mới chỉ ở Đổi kỳ (Mẫu 7, 8, 20), Người dùng/Dung lượng "cũ → mới" (Mẫu 8, 10-12, 19) — **không phát hiện lệch** | :195-207 | Khớp (planner dùng làm bảng đối chiếu) |
| M-20 | **Che thông tin ↔ BNDK:** quy tắc SĐT (7 dấu \*, giữ 3 số) và email (1 ký tự + 3 dấu \*) **khớp** BNDK:152-153; ví dụ khác nhau (`abc123xyz@` vs `abc123@`); nhãn khác (BND "…người mua/chủ workspace" vs BNDK "Số điện thoại"/"Email"); tên channel khác ("Khách thay đổi gói" vs "Khách đăng ký mới", BND:221 vs BNDK:160) | :212-214, :221 · BNDK:152-153, :160, :215 | Khớp; AC-35 "không xuất hiện ở channel khách đăng ký mới" cần channel đó có thật trên môi trường |

## 7. Ảnh hưởng chéo (rà chéo theo brief §3)

Chỉ báo, **không sửa** tài liệu / case khác. Đã đọc/grep: BNDK, `dac-ta/APP/APP - 002`, `ADM - 002`, `ADM - 004`, `ADM - 009`, `wiki/qa/test-cases/ADM-002.md`, `ADM-003.md`, `ADM-004.md` (grep tên gói, kỳ, "Mua thêm").

| # | Chỗ | `file:dòng` | BNDG lật / phụ thuộc |
|---|---|---|---|
| 1 | **Tên gói** | `APP002:332, :335` ("Cơ bản", "Mở rộng", "Tùy chỉnh"); `ADM009:84`; case `ADM-003.md` (56 chỗ "Cơ bản"), `ADM-004.md` (11 chỗ), **0 chỗ** "Cá nhân/Đội nhóm/Doanh nghiệp" trong `dac-ta/` và 3 file case | BND:29, :209 dùng bộ tên khác → Q-11 / GA-02. Nếu môi trường test dùng chung với ADM-003/004, việc tạo/sửa gói ở các feature đó **đổi Bảng giá** → seed BNDG có thể lệch |
| 2 | **"6 tháng + 1 tháng ưu đãi" & số tiền** | `APP002:49, :116, :175, :207, :346` (qua đối tác; dòng Thanh toán lần đầu; "hết hạn = thanh toán + 7 tháng") | BND:257 "Hết hạn sau 7 tháng" **khớp** APP002:346; Số tiền Mẫu 14 (BND:541) lệch cách tính APP002:175 → Q-19, Q-05 |
| 3 | **Ưu đãi chỉ dùng một lần** | `APP002:204, :211` (Quy tắc 01, 08: thanh toán xong → ưu đãi "Đã dùng"); `ADM009:197` | Mỗi case dùng kỳ ưu đãi (AC-11, 12, 23; Mẫu 13, 14, 20) tiêu hao **một Company mới** — planner không dùng lại Company |
| 4 | **Giá ưu đãi tối thiểu 1.000đ** | `ADM009:120, :196, :346` | Khớp BND:678; APP-002 không có câu "không cho đơn 0đ" (grep "đơn 0" không có) → không case "đơn 0đ" (M-12) |
| 5 | **Kỳ thanh toán tự khai** | `ADM002:39, :376, :437` (1–12 tháng; mặc định "Tháng", "Năm"); `Case ADM-002.md:364, :522, :631` | BR-13 chỉ 4 giá trị → Q-12; nếu admin thêm kỳ mới, định dạng "Kỳ" trong tin chưa được định nghĩa |
| 6 | **Mua thêm người dùng: hạn dùng** | `ADM004:319` (Quy tắc 10: cộng điểm, hạn giữ nguyên ngày hết kỳ); `Case ADM-004.md:129` (AC15), `:597` (P4 mua thêm/bớt người dùng) | BND:96, :211 (kỳ tính lại từ ngày mua) → Q-20. Seed "mua thêm người dùng" của ADM-004 và BNDG nên dùng **Company riêng** (cùng thao tác, hai kỳ vọng) |
| 7 | **Gia hạn sớm** | `ADM004:317` (Quy tắc 08) | Q-21 (ngày hết hạn khi gia hạn lúc còn hạn) |
| 8 | **Mã ưu đãi tặng gói** | grep `tailieu/` + `dac-ta/`: không có spec (chỉ "gói tặng" của điểm GOni: `docs/02-THUAT-NGU-VIET-TAT.md:41`, `06-MO-HINH-DU-LIEU.dbml:130` — không liên quan) | Q-18; AC-18/19, FR-10 phụ thuộc hook/mã do Dev cấp |
| 9 | **BNDK (khách mới đăng ký)** | `BNDK:152-153` (quy tắc che), `:156-160` (channel chung, tên channel riêng) | Khớp BND:212-214, :217-221; BNDK chưa có case, Hồng chưa chọn chạy. Nếu chạy sau: seed che (SĐT/email) dùng chung được; AC-35 "không vào channel đăng ký mới" cần kiểm channel BNDK |
| 10 | **Case ADM-002/003/004** | — | **Không bị lật** (đã đọc grep, không có logic thông báo Mattermost); chỉ liên quan seed dùng chung (mục 1, 6) |

## 8. Điều kiện cần Dev / môi trường hỗ trợ → dự kiến **Blocked môi trường** (không phải Chờ Q)

| # | Điều kiện | Dùng cho | Nếu thiếu |
|---|---|---|---|
| E-01 | **Hook/seeder đổi ngày hết hạn gói** (hoặc chỉnh đồng hồ hệ thống) để dựng "hết hạn hôm trước", "hết hạn 21/12 mua 23/12", Company quá hạn trước ngày tính năng chạy | AC-04…07, 13, 15, 16, 21, 22, 23; BR-14, BR-15 | Blocked môi trường (≈ 35-45 case) |
| E-02 | **Chạy Job Hết hạn thủ công + chạy lại** (không chờ 08:00 thật) | AC-13, 15, 16, 17, 20, 31, 38; BR-15 | Blocked môi trường; chỉ còn quan sát tự nhiên 08:00 |
| E-03 | **Giả callback cổng thanh toán lặp** cho cùng giao dịch | AC-30; NFR-03 | Blocked |
| E-04 | **Tắt / xoá webhook** rồi khôi phục (hoặc Mattermost không phản hồi) | AC-32; FR-12; BR-09 | Blocked |
| E-05 | **Quyền đọc log server** (hoặc Dev trích log) | AC-32; FR-12; NFR-06 | Blocked (vế log) |
| E-06 | **Sandbox thanh toán / QR 15 phút** (hay tiền thật ở môi trường nào — TP chốt); chuyển tiền sau QR hết hạn | mọi case mua gói; AC-25, 26 | Blocked cho môi trường không có sandbox |
| E-07 | **Công cụ nội bộ:** đặt gói nội bộ cho Company, tạo/đổi/gia hạn hộ/tặng gói, **kích hoạt đơn khách đã tạo khi chuyển khoản sai nội dung** | AC-17, 20, 21, 27, 28; FR-08, FR-09 | Blocked |
| E-08 | **Mã ưu đãi tặng gói** (ví dụ Cá nhân 30 ngày) + cách tạo workspace bằng mã | AC-18, 19; FR-10 | Blocked (Q-18) |
| E-09 | **Tài khoản Mattermost** thành viên channel **và** không thành viên; quyền xem danh sách channel Private | AC-36; BR-10 | Blocked |
| E-10 | **Truy cập cả 4 môi trường** (Dev/Staging/PreProduction/Production) + đọc channel chung; Production chỉ thao tác an toàn (GA-11) | AC-35; DoD-03 | Blocked theo từng môi trường |
| E-11 | **Dữ liệu người dùng:** người mua đăng ký bằng SĐT / Email / Google / Apple (ẩn email), chủ workspace ≠ người mua (nhân viên), tài khoản thuộc 2 Company | BR-07, AC-29, 33, 34, 37 | Blocked (từng dạng) |
| E-12 | **Nhiều Company hết hạn cùng ngày** (vd ≥ 20-50) + Company có tên đặc biệt | NFR-04; Q-17 | Perf-smoke / ĐO & GHI |
| E-13 | **Cấu hình cứng / webhook không trong mã nguồn** (kiểm repo/config) | NFR-05, BR-11 | Ngoài black-box (nhóm B hoặc bỏ) |
| E-14 | **Gói Doanh nghiệp chọn người dùng + dung lượng** và bảng giá 4 gói hiển thị trên môi trường | AC-02, 08, 09, 10, 22 | Blocked nếu môi trường không có (Q-11) |

*(23/12, TP §3.2: planner bổ sung **E-15** chương trình ưu đãi lần đầu ADM-009 bật trên Staging, **E-16** link/mã đối tác cho "6 tháng + 1 tháng ưu đãi", **E-17** xem văn bản gốc tin + tìm kiếm trong channel.)*

Ước **Blocked môi trường ≈ 50-70 / 170 case** (phần lớn AC theo thời gian + Job + gói nội bộ + callback/webhook); phần chạy được không cần hook: mua gói thật qua sandbox (Nâng gói, Đổi kỳ ưu đãi trong ngày), che SĐT/email, môi trường, Company, format.

## 9. Ước lượng số case và chia part

| Nhóm | Trace | Ước case |
|---|---|---|
| **Loại tin giao dịch** — 17 Mẫu (1-14, 18-20) mỗi mẫu 1 happy; BR-01 thứ tự/biên (Nâng không phụ thuộc kỳ, Hạ, Đổi kỳ ≠ Nâng, Mua thêm vs Gia hạn, DN cùng đơn đổi số lượng); BR-14 gói gần nhất (hết hạn chưa/đã về Miễn phí, gói tặng không tính, nội bộ đặt tính); FR-08 | FR-01…04, FR-06, FR-08; BR-01, BR-13, BR-14; AC-01…12, 19, 21…23, 27 | 50-55 (P1) |
| **Hết hạn (Job) + không gửi** — 3 mẫu Hết hạn; mua lại / nội bộ gia hạn hộ trước Job; quá hạn trước ngày chạy; không chạy bù; chạy lại; về Miễn phí; không đổi trạng thái workspace; FR-07 ×4; FR-09 ×5; FR-10 | FR-05, 07, 09, 10, 11; BR-02, BR-15; AC-13…18, 20, 25…28, 31 (AC-38 → P4, sửa 23/12: tránh trùng P2/P4, TP §7) | 40-46 (P2) |
| **Nội dung tin + che liên hệ** — ma trận BR-03 loại × dòng, thứ tự dòng, không dòng trống; BR-04 Gói trước/Nguồn gói; BR-05 số tiền; BR-06 ngày; BR-08 thời gian VN; BR-07 che SĐT/email, đúng 1 dòng liên hệ, người mua vs chủ workspace | BR-03…BR-08; AC-29, 33, 34; NT-01…06 | 36-42 (P3) |
| **Channel/môi trường/Company/lỗi/NFR** — BR-10 (4 môi trường, Private, tách channel), BR-12 (2 Company, format, tên đặc biệt), FR-12 + log, idempotent, tách luồng, perf-smoke, regression luồng mua gói, exploratory | BR-09, 10, 11, 12; AC-30, 32, 35…39; NFR-01…06; DoD-05 | 32-38 (P4) |

**Tổng ước: 158-181 case (điểm giữa ~170)**, gồm ~10 case `Chờ Q` (Q-02 ×3, Q-04 ×4, Q-15 ×1, Q-19 ×2 — Q-15 từ ×2 còn ×1 sau khi GA-12 duyệt, sửa 23/12), ~50-70 case dự kiến Blocked môi trường (§8), ~25-30 case nhóm B (security ngoài chữ BR, exploratory, regression, perf-smoke, ĐO & GHI).

**Chia part: CÓ — 4 part** (trần ~45-55/part): P1 loại tin giao dịch · P2 Hết hạn Job + không gửi · P3 nội dung + che liên hệ · P4 channel/môi trường/Company/lỗi/NFR/regression/exploratory. Đường dẫn part: `wiki/qa/test-cases/_parts-NR-BOT-NOTI-DOI-GOI/NR-BOT-NOTI-DOI-GOI-P<n>.md`.

## 10. Kết quả phân loại (output cho parent)

```yaml
status: high-risk-pending-confirmation
featureId: "NR-BOT-NOTI-DOI-GOI"
lane: high-risk
flags: [data-integrity, security-test, regression-scope, cross-service-e2e, multi-tenant-isolation, flaky-risk]
hardGatesTriggered: [cross-service-e2e, security-test]   # security-test là đề xuất (điểm biên, Hồng quyết); data-integrity + multi-tenant-isolation giữ ở mức flag
testDepth: "Happy/Edge/Error đủ 38 AC (bỏ AC-24) + BR-01…15 + FR-01…12 + 20 Mẫu + security (lời) + exploratory + regression + confirm scope; KHÔNG a11y (không UI mới)"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-api-test, qa-e2e-playwright, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Hook vào luồng mua gói/thanh toán đã ship, xuyên Web → BE → cổng thanh toán (callback) → Mattermost (hệ ngoài) + Job 08:00, 4 môi trường (cross-service-e2e = hard gate). Che SĐT/email + channel Private (security-test, đề xuất gate). 6 flag ≥ 4 → high-risk. Phần lớn case cần hook/Job/gói nội bộ/callback/webhook/log của Dev → Blocked môi trường."
nextAction:
  - "high-risk-pending-confirmation → parent DỪNG, hỏi Hồng: lane + hard gate (§11), duyệt GA-01…GA-14, bỏ a11y, gửi 21 Q (4 chặn cục bộ), xác nhận môi trường/hook Dev"
  - "Sau xác nhận → qa-test-planner (Phase 2) dùng mã FR/BR/AC/NT/Mẫu/NFR-01…06/PRE/DoD + GA đã duyệt; mã case BNDG, 4 part"
```

## 11. Điểm cần Hồng quyết

1. **Lane `high-risk` + hard gate:** châm chắc `cross-service-e2e`; **`security-test` có coi là hard gate không?** Theo chữ RISK_LANES ("đổi permission / cross-tenant / auth") thì không châm, nhưng feature chính là bảo vệ PII (che SĐT/email, channel Private, log không PII — BND:20, :114, :217). Dù gate hay không, lane vẫn `high-risk` vì 6 flag. Đề xuất: **giữ gate** (như tiền lệ Z05/TKBL).
2. **`data-integrity` và `multi-tenant-isolation` chỉ flag, không gate?** (bot chỉ đọc + gửi; Company đúng/sai là định danh trong tin nội bộ). Nếu Hồng muốn gate data-integrity, phạm vi regression luồng thanh toán (DoD-05) sẽ rộng hơn.
3. **Bỏ a11y** (không UI mới) — lệch mặc định high-risk; đề xuất bỏ.
4. **Duyệt GA-01…GA-14** (đặc biệt GA-01 mốc hết hạn, GA-02 tên gói theo môi trường, GA-03 gói nội bộ đặt như gói trả phí, GA-05 số tiền = thực trả).
5. **Gửi BA/Dev song song:** 4 Q chặn cục bộ (Q-02, Q-04, Q-15, Q-19) + Q-11 (tên gói) + Q-20 (mua thêm: ADM-004:319) + Q-18 (mã ưu đãi tặng gói).
6. **Môi trường/Dev:** Dev có cấp hook E-01…E-08 trước khi chạy Round không? Sandbox thanh toán hay tiền thật ở môi trường nào? Production có được thao tác không (GA-11)? Phạm vi môi trường chạy thật (cả 4 hay Dev/Staging).
7. **Môi trường test dùng chung với ADM-003/004** (đổi Bảng giá) hay tách?

## 12. Lịch sử

- 23/12/2026 tạo intake (Phase 1, qa-intake-classifier), run OUTLINE-2312.
- 23/12/2026 (qa-test-planner, Phase 2) sửa nhỏ sau quyết định Hồng (brief OUTLINE-2312 §6): (1) Q-15 §4 → chặn cục bộ hẹp, ~1 case biên (AC-15 chính dùng GA-12); (2) §9 bỏ AC-38 khỏi P2 (P4 sở hữu); (3) §9 số Chờ ~10 (Q-15 ×1); (4) §8 ghi E-15…E-17 bổ sung; (5) frontmatter status → lane đã xác nhận. Không đổi nội dung khác.
- 23/12/2026 (qa-test-planner, sau review loop 0 PASS 94 — Hồng chọn sửa hết, m-7): §5 tiêu đề GA-01…GA-14 "CHƯA DUYỆT" → **ĐÃ DUYỆT 23/12** theo brief §6. Không đổi nội dung GA.
- 23/12/2026 (qa-test-planner, đồng bộ sau gộp Phase 3): §4 thêm Q-22…Q-27 (6 Q mới của part, ID gộp ở cột case) + tổng 27 Q (4 chặn cục bộ, 23 không chặn); ghi 10 case `Chờ` thực. Không có ID case theo part trong INTAKE nên không phải đổi tham chiếu khác. §9 (ước 170 / Chờ 10) giữ nguyên làm ước ban đầu; số thực 143 (A 123 / B 20) ở TP §7.1.
