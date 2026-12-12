---
featureId: ADM-005
caseCode: CHTV
title: "[ADM-005] Cấu hình điểm GOni theo tác vụ (Gopany Admin web › Cấu hình hệ thống › Điểm GOni theo tác vụ)"
sourceDoc: "tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 005 - Cấu hình điểm GOni theo tác vụ - thanhnt - 12-12-2026.md (v1.0, In Review, 12/12/2026; 12 Quy tắc, 8 Ngoại lệ, 3 toast TB-01..03, 31 tiêu chí nghiệm thu ở mục 11; mục 14 không còn câu hỏi nghiệp vụ mở; 482 dòng)"
specDependencies: "ADM-007 (giá mỗi điểm — chưa có spec) · ADM-006 (trừ điểm khi dùng Goni — chưa có spec) · ADM-004 (lịch sử điểm dòng 'Dùng Goni' — Chờ dev) · ADM-003 (Quy tắc 06 / 15) · docs/00–08 · Nguồn/ 'Trả lời câu hỏi Cấu hình điểm theo tác vụ' · GONI US3 / US4 + EPIC-SĐT US7 / US8 (chỉ phần hạn mức, mục 4)"
uiReference: "KHÔNG có Figma / wireframe (A005:32, :303-311 'Chưa có'); bố cục theo trang Cấu hình hệ thống › Trừ tài nguyên của bản dev (không đọc được từ phiên này) + mô tả chữ ở A005:100. Sơ đồ BPMN: dac-ta/ADM/so-do/ADM - 005/ (3 luồng: chính, phụ 01 chỉ xem, phụ 02 huỷ / rời trang)"
outline: "chưa có đường dẫn"
createdBy: QA
createdAt: 2026-12-12
updatedBy: QA
updatedAt: 2026-12-12
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực → tiếp Phase 2–3 shift-left
lane: high-risk
---

# INTAKE — ADM-005 Cấu hình điểm GOni theo tác vụ (Gopany Admin web)

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case.
> **Quy ước trích dẫn:** `A005:<dòng>` = file đặc tả ADM-005 ở `tailieu/Gopany-App/Gopany-App/dac-ta/ADM/` (Luồng chính dòng 98–107; Luồng phụ 111–132; Ngoại lệ 136–159, bảng 206–213; Quy tắc 01–04 dòng 223–226, 05–07 dòng 232–234, 08–12 dòng 240–244; dữ liệu 258–263 / 267–276 / 282–284; UI 317–323, 329–332, 338–349, 355–358, 362–367; **Tiêu chí nghiệm thu 378–426**; Ngoài phạm vi 434–438; Phụ thuộc 446–450; Hiệu năng 464–468; Triển khai 476–482). `A003:` / `A004:` = ADM-003 / ADM-004 cùng thư mục. `DOCnn:<dòng>` = `docs/nn-….md`. `US3:` / `US4:` = `tailieu/[GONI] US3…md` / `US4…md`. `US7:` / `US8:` = story EPIC-SĐT trong thư mục export (2). `INTAKE-US4:<dòng>` = `wiki/qa/intake/INTAKE-GONI-US4.md`. Tiền tố trích trong case: `A005:`.
> **AC không đánh số trong spec** → intake đánh **AC01–AC31 theo thứ tự xuất hiện ở mục 11** (bảng §2.2) để trace; writer dùng đúng mã này.
> **Quy ước project đã áp dụng:** (1) Không FEAT spine, không `.project-config.yml` → config inline theo `wiki/qa/features/ADM/_brief-orchestrator.md`; featureId = `ADM-005`, mã case = `CHTV`; không claim, không tick FEAT §4.4. (2) Spec thuần nghiệp vụ: mục 8D / 9 = N/A, **không có contract API**, mã lỗi kỹ thuật chưa chốt (CH-CHUNG-002, `DOC08:16`) — đây là chủ đích (A005:34), không phải thiếu sót. (3) PC-SP-01: thành công **không toast** (A005:107, :340, :367; `DOC01:134`) — bản dev còn toast thì kỳ vọng đúng spec vẫn là không có. (4) 🔴 gạch ngang = đã bỏ: ADM-005 không có đoạn 🔴 / ⏳ nào trong thân (chỉ chú giải ở A005:5) → mọi chữ trong spec là hiện hành. (5) Q chặn một nhóm case → Expected `Chờ Q-nn`; Q chặn rộng → giả định minh bạch GA-nn (§9), không tự chốt thay BA. (6) Không nạp `qa-testcase-mobile`; case bảo mật mô tả bằng lời, không viết chuỗi payload nguyên dạng. (7) Không bịa mã lỗi (cột Error Code để trống).

## 1. Nguồn và AC-source (B1)

### 1.1 AC-source

- **AC-source = ADM-005**: 12 Quy tắc (QT01–QT12) + Luồng chính / phụ / Ngoại lệ + mục 11 "Tiêu chí nghiệm thu" (31 mục dạng điều kiện → kết quả, có chữ hiển thị nguyên văn trong dấu "…"). Đủ để suy ra kỳ vọng → **không `blocked-no-ac`**.
- **Lệch so với brief chung:** brief ghi "mục 14 câu hỏi" và "~33 tiêu chí"; thực tế **mục 14 = "Không còn câu hỏi nghiệp vụ mở"** (A005:456) và mục 11 có **31** tiêu chí (Hiển thị 4 · Sửa và lưu 7 · Dữ liệu 4 · Huỷ và rời trang 3 · Cùng sửa 2 · Phân quyền 3 · Phạm vi dữ liệu 1 · Thông báo 4 · Dữ liệu ban đầu 1 · Edge 2). Toàn bộ CH-ADM-057…067 đã "Đã trả lời" (`DOC08:74-84`); **không có câu ⏳ riêng cho ADM-005** và **không có phiếu hỏi dev cho ADM-005** (phiếu chỉ gồm "ADM-002 đến ADM-004") → câu kỹ thuật của ADM-005 (giới hạn lưu, cơ chế phát hiện cùng sửa, kiểm quyền ở API) **chưa từng được hỏi dev** → Q-22. Câu kỹ thuật mở có liên quan: CH-CHUNG-002 (mã lỗi, `DOC08:16`), CH-ADM-031 (giới hạn kỹ thuật của số điểm, ADM-003, `DOC08:48`), CH-ADM-034 (nguồn dữ liệu app ↔ admin, `DOC08:51`).
- **Tình trạng spec:** In Review (A005:29), v1.0 bản nháp từ câu trả lời + bản dev ngày 12/12/2026 (A005:13); **Dev assignee chưa giao** (A005:25); **không có thiết kế** (A005:32, :303-311). Hộp thoại "Bỏ thay đổi chưa lưu?" là **đề xuất của BA** (A005:244, "đề xuất của BA theo cách màn cấu hình thường làm") — dễ đổi khi duyệt.
- **Tài liệu không có / không đọc được:** Figma; trang Cấu hình hệ thống › Trừ tài nguyên của bản dev (chỉ có mô tả chữ ở `Nguồn/…Trả lời câu hỏi Cấu hình điểm theo tác vụ…:6`); **ADM-006 và ADM-007 chưa có spec** (A005:434-435, :446-447). Tên file trong `Nguồn/` và thư mục tiếng Việt dùng dạng Unicode tách dấu → công cụ tìm kiếm theo tên có thể trượt; không ảnh hưởng nội dung.
- **Quy tắc không có tiêu chí riêng (case trace "Quy tắc nn", nhóm A, Expected khẳng định đúng chữ spec — brief §4):** QT01 vế "không thêm / bỏ / đổi tên" chỉ có AC04 (không có nút) — thiếu case "mở đường dẫn / thao tác thêm tác vụ không được"; **QT03** (bài đăng / báo giá trừ đúng số điểm; kết quả lỗi không trừ — thuộc ADM-006); **QT04** vế "làm tròn tới đồng" và "dấu chấm nghìn"; **QT06** vế "trang Goni của khách luôn hiện bảng mới nhất" (thuộc ADM-006); **QT08** vế "phải có kèm quyền Xem", "không dùng chung quyền cấu hình hệ thống khác", "hệ thống vẫn tự chặn mọi thao tác lưu thiếu quyền" (A005:358); **QT10** vế nhật ký cho lần truy cập / thao tác bị từ chối và lỗi hệ thống (A005:206-207, :212-213); **QT11** vế "bấm Lưu khi không có gì đổi: nút tắt"; **QT12** vế Esc (A005:130) và đóng tab / F5 (A005:198); mục 8B "không có giá trị mặc định / không cho bỏ" (A005:276); mục 8C "đổi cấu hình không làm đổi lịch sử đã trừ" (A005:283 — phủ bởi AC09); mục 15 hiệu năng "gần như tức thì" (không số). **Không QT nào hoàn toàn không có AC**: QT01 (AC04), QT02 (AC11–AC15), QT03 (AC07, AC11), QT04 (AC02, AC03), QT05 (AC07–AC09), QT06 (AC25–AC27), QT07 (AC29), QT08 (AC21–AC23), QT09 (AC19, AC20), QT10 (AC10), QT11 (AC12, AC30), QT12 (AC16–AC18).

### 1.2 Spec liên quan đã đọc (chỉ phần dẫn)

| Spec | Có? | Dùng để |
|---|---|---|
| docs/00–08 | Có | Legend, thuật ngữ "Tác vụ Goni / Điểm GOni theo tác vụ" (`DOC02:37-38`), dữ liệu dùng chung (`DOC04:14-15`), ma trận CRUD / quyền (`DOC05:18,20,36`), mô hình dữ liệu (`DOC06:82-94`), ma trận thông báo: 3 toast, 0 push (`DOC07:13`), quy ước chung Admin (`DOC01:101,132-137`), sổ câu hỏi (`DOC08:74-84`) |
| `Nguồn/…Trả lời câu hỏi Cấu hình điểm theo tác vụ…` | Có | Căn cứ CH-ADM-057…067 (dòng 14–24); mô tả trang Trừ tài nguyên của bản dev (dòng 6) |
| ADM-003 / ADM-004 | Có (chỉ grep ADM-005 / ADM-006 / ADM-007) | §4 Ảnh hưởng chéo |
| GONI US3 / US4, EPIC-SĐT US7 / US8, `INTAKE-GONI-US4.md` | Có (chỉ phần hạn mức) | §4 Ảnh hưởng chéo |
| ADM-006, ADM-007, Figma, bản dev đang chạy | **Không** | Gap → Q-01, Q-02 |

## 2. Trục truy vết

### 2.1 Quy tắc (trục chính) — 12 quy tắc + 8 ngoại lệ + 3 toast

| Mã | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| QT01 | Danh sách | Cố định 4 tác vụ: Chat (mỗi câu trả lời), Bài đăng (mỗi bài), Báo giá (mỗi báo giá), Ảnh (mỗi ảnh); không thêm / bỏ / đổi tên | A005:223 |
| QT02 | Số điểm | Bắt buộc, **nguyên ≥ 0**, không trần nghiệp vụ; chỉ từ chối số vượt giới hạn lưu được; **0 = miễn phí** | A005:224 |
| QT03 | Trừ theo từng kết quả | 4 ảnh = 4 × số điểm Ảnh; 1 câu chat = đúng số điểm Chat; kết quả lỗi không trừ (thuộc ADM-006) | A005:225 |
| QT04 | Quy đổi tiền | Số điểm × giá mỗi điểm (ADM-007), làm tròn tới đồng, dấu chấm nghìn "≈ 2.000 ₫"; 0 → "Miễn phí"; chưa có giá → ẩn số tiền, đầu trang ghi lý do | A005:226 |
| QT05 | Áp dụng | Lưu là áp dụng **ngay** cho kết quả tạo sau lúc lưu; kết quả đang tạo dở tính theo số lúc bắt đầu; **không trừ bù, không hoàn** | A005:232 |
| QT06 | Khách | Đổi số điểm **không** gửi chuông / push; trang Goni của khách luôn hiện bảng mới nhất (ADM-006) | A005:233 |
| QT07 | Ban đầu | Khi phát hành cả 4 tác vụ = **1** (giữ "mỗi lượt Goni 1 điểm"); QTV chỉnh trước khi bật trừ điểm (ADM-006) | A005:234 |
| QT08 | Quyền | 2 quyền mới nhóm "Gói và thanh toán": **Xem điểm GOni theo tác vụ**; **Cấu hình điểm GOni** (phải kèm Xem); không dùng chung quyền cấu hình hệ thống khác | A005:240 |
| QT09 | Cùng sửa | Lưu chỉ thành công khi chưa ai lưu kể từ lúc trang mở; đã có người lưu → báo, **không đè** | A005:241 |
| QT10 | Nhật ký | Mỗi lần lưu 1 dòng "Sửa Điểm GOni theo tác vụ"; bảng Thay đổi mỗi tác vụ đổi 1 dòng Trường · Trước · Sau ("Ảnh — 10 → 15"); tác vụ không đổi không ghi | A005:242 |
| QT11 | Nguyên tử | 4 dòng lưu **cùng một lần**: 1 dòng sai → không dòng nào lưu; Lưu khi không đổi: nút tắt | A005:243 |
| QT12 | Rời trang | Rời trang khi còn số chưa lưu → hỏi xác nhận (đề xuất BA) | A005:244 |
| NL01–NL08 | Ngoại lệ | 01 không quyền Xem · 02 không tải được · 03 ô trống · 04 âm / thập phân / không phải số · 05 vượt giới hạn · 06 người khác đã lưu (TB-01) · 07 mất mạng / lỗi hệ thống (TB-02) · 08 mất quyền Cấu hình khi đang sửa (TB-03) | A005:206-213 |
| TB-01..03 | Toast | TB-01 Cảnh báo, nút **Tải lại**, **không tự tắt**; TB-02 / TB-03 Lỗi, tự tắt **8 giây**, không nút | A005:347-349 |

### 2.2 Tiêu chí nghiệm thu → Quy tắc / Ngoại lệ (AC01–AC31, đánh số theo thứ tự mục 11)

| AC | Dòng | Kịch bản | Trace | Ghi chú |
|---|---|---|---|---|
| AC01 | 378 | Mở trang → 4 dòng đúng thứ tự, đơn vị, số điểm; "Cập nhật lần cuối … bởi …" đúng lần lưu gần nhất | QT01, 8A | Q-10 (chưa lưu lần nào) |
| AC02 | 379 | Giá 200 ₫, Ảnh 10 → "≈ 2.000 ₫"; Chat 0 → "Miễn phí" | QT04 | **Q-02** (đặt giá ở đâu), Q-09 |
| AC03 | 380 | Chưa có giá → không có cột quy đổi + câu đầu trang | QT04, NL (2b) | Q-02, Q-13 |
| AC04 | 381 | Không có nút thêm / bỏ / đổi tên | QT01 | |
| AC05 | 384 | Sửa Ảnh 10 → 15 → "≈ 3.000 ₫", "Đã sửa", nút Lưu bật | QT04, bước 3 | Q-02 |
| AC06 | 385 | Lưu → không toast; "Đã sửa" mất; "Cập nhật lần cuối" đổi; nút tắt | bước 7, PC-SP-01 | Q-10 |
| AC07 | 386 | Sau lưu, khách tạo 2 ảnh → trừ 30 (2 × 15) | QT03, QT05 | **Q-01** (ADM-006) |
| AC08 | 387 | Ảnh đang tạo dở lúc lưu (bắt đầu khi còn 10) → trừ 10 / ảnh | QT05 | **Q-01, Q-14** |
| AC09 | 388 | Ảnh tạo trước lưu → lịch sử vẫn ghi 10, không trừ bù | QT05, 8C | Q-01 |
| AC10 | 389 | Nhật ký "Sửa Điểm GOni theo tác vụ", chỉ dòng "Ảnh — 10 → 15" | QT10 | Q-12 |
| AC11 | 390 | Chat 1 → 0, lưu → khách chat không bị trừ | QT02, QT03 | **Q-01**; Q-07 |
| AC12 | 393 | Xoá trống ô Bài đăng + sửa đúng Ảnh → Lưu → "Số điểm không được để trống.", không dòng nào lưu | NL03, QT11 | Q-04 |
| AC13 | 394 | Ô không nhận dấu trừ / thập phân; dán "-5" hoặc "1.5" → "Số điểm không hợp lệ. Vui lòng nhập số nguyên từ 0." | NL04, 10C | **Q-04** |
| AC14 | 395 | Số rất lớn → "Số điểm vượt giới hạn hệ thống. Vui lòng nhập số nhỏ hơn." | NL05, QT02 | **Q-03** |
| AC15 | 396 | Nhập 100000 → lưu được | QT02 | Q-03 |
| AC16 | 399 | Sửa 2 dòng → Huỷ thay đổi → về số đã lưu, không hỏi lại | bước 3a, QT12 | Q-05(c) |
| AC17 | 400 | Sửa 1 dòng → bấm mục khác ở thanh bên → hộp thoại "Bỏ thay đổi chưa lưu?"; **Ở lại** / **Bỏ thay đổi** | bước 3b, QT12 | Q-11 |
| AC18 | 401 | Sửa rồi đóng tab → trình duyệt hỏi xác nhận | A005:198 | Q-11 |
| AC19 | 404 | A, B cùng mở; B lưu Ảnh 15; A sửa Chat 2 rồi lưu → TB-01 (có Tải lại, không tự tắt); Chat vẫn 1, Ảnh vẫn 15 | QT09, NL06 | **Q-05** |
| AC20 | 405 | A bấm Tải lại → Ảnh 15, Chat 1, hết "Đã sửa" | TB-01 | Q-05 |
| AC21 | 408 | Không quyền Xem → không có mục ở thanh bên; mở đường dẫn → "Không có quyền truy cập" | QT08, NL01 | Q-06 |
| AC22 | 409 | Có Xem, không Cấu hình → ô khoá, không nút, dòng "Bạn chỉ có quyền xem cấu hình này." | QT08, 2a | Q-06, Q-13 |
| AC23 | 410 | Gỡ quyền Cấu hình khi đang sửa, bấm Lưu → TB-03, chuyển chỉ xem, số không đổi | QT08, NL08 | **Q-06** |
| AC24 | 413 | Cấu hình như nhau cho mọi workspace; tài khoản không có vai trò quản trị không xem / sửa được | docs/01:133 | Q-06 |
| AC25 | 416 | Lưu thành công, Huỷ thay đổi → không toast | PC-SP-01 | |
| AC26 | 417 | Mất mạng khi Lưu → TB-02, tự tắt 8 giây, số đang sửa còn nguyên | NL07, TB-02 | Q-15, Q-16 |
| AC27 | 418 | Đổi số điểm → không chủ doanh nghiệp nào nhận chuông / push | QT06 | Q-18 (cần app khách) |
| AC28 | 419 | Không tải được trang → "Không tải được cấu hình điểm GOni." + Thử lại | NL02 | Q-16 |
| AC29 | 422 | Sau phát hành: 4 tác vụ đều 1; Nhật ký chưa có dòng của trang này | QT07 | **Q-21** (môi trường sạch) |
| AC30 | 425 | Bấm Lưu hai lần liên tiếp → 1 lần lưu, 1 dòng nhật ký | QT11 | Q-05 |
| AC31 | 426 | Đổi giá ở ADM-007 khi trang mở → tải lại thấy tiền mới, số điểm không đổi | QT04, 8C | **Q-02** |

### 2.3 Quy tắc / luồng có trong spec nhưng không có AC riêng (case nhóm A, Trace "Quy tắc nn" / "Ngoại lệ nn")

| Vế | Nguồn | Case dự kiến |
|---|---|---|
| Không thêm tác vụ qua thao tác nào khác (mở trực tiếp đường dẫn lạ) | QT01, A005:362 | 1–2 |
| Mỗi ô lỗi riêng khi nhiều ô sai cùng lúc; lỗi tại chỗ mất khi Huỷ (A005:121) | bước 5, 3a1 | 3–4 |
| Bài đăng / Báo giá trừ đúng số điểm (chỉ Ảnh và Chat có ví dụ) | QT03 | 2 (Q-01) |
| Kết quả lỗi không trừ (thuộc ADM-006) | QT03 | 1 (Q-01) |
| Esc đóng hộp thoại = Ở lại | A005:130-132 | 1 |
| 0 điểm → "Miễn phí" cập nhật ngay khi gõ; số tiền đổi ngay khi gõ | bước 3, QT04 | 2–3 |
| Nhật ký ghi lần truy cập / thao tác bị từ chối (NL01, NL08); nhật ký lỗi hệ thống (NL02, NL07) | A005:206-207, :212-213 | 2 (+ ghi nhận không black-box) |
| Người chỉ có quyền Xem vẫn thấy tiền quy đổi và "Cập nhật lần cuối" | A005:188 | 1 |
| Hệ thống chặn lưu thiếu quyền dù UI ẩn nút | A005:358 | 1–2 (Q-06) |
| Hiệu năng "mở và lưu gần như tức thì" (không số) | A005:466 | 1 smoke (GA-12) |

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `data-integrity` | **Có — HARD GATE** | Số điểm cấu hình quyết định **tiền khách trả** (A005:240 "số điểm quyết định tiền khách trả"); áp dụng ngay cho kết quả kế tiếp, **không trừ bù / không hoàn** (QT05, A005:365) → cấu hình sai đã áp dụng thì điểm đã trừ **không lấy lại được**; lưu **nguyên tử** 4 dòng (QT11); lịch sử đã trừ phải **lưu cứng** (A005:283); chống đè khi cùng sửa (QT09); Nhật ký Trước · Sau đúng (QT10). Khớp hard gate "sai lệch dữ liệu tiền / số dư … không rollback được" |
| `security-test` | **Có — HARD GATE** | Thêm **2 quyền mới** (đổi permission, A005:240, :449) + hệ thống phải tự chặn lưu thiếu quyền dù UI ẩn nút (A005:358; `DOC01:132`) + quyền bị thu hồi khi đang sửa (NL08) + không quyền Xem thì không thấy mục / trang (NL01) + không dùng chung quyền cấu hình hệ thống cũ. Cần test phân quyền + rò rỉ |
| `cross-service-e2e` | **Có — HARD GATE (một phần phụ thuộc ADM-006 / ADM-007)** | Nghiệm thu chính của feature xuyên **Admin → dịch vụ trừ điểm Goni (ADM-006) → app khách (trang Goni, số dư, lịch sử điểm "Dùng Goni" ADM-004:394) + giá mỗi điểm (ADM-007) + Nhật ký hoạt động** (A005:88, :386-390, :418; sơ đồ A005:50-62). Không có contract API trong tài liệu, nhưng AC07–AC09, AC11, AC27, AC31 chỉ verify được qua E2E nhiều bên. Ghi trung thực: ADM-006 / ADM-007 chưa có spec → phần E2E **chặn thực thi** (Q-01, Q-02) chứ không chặn thiết kế |
| `regression-scope` | **Có (nhẹ)** | Thêm mục vào thanh bên Cấu hình hệ thống (dưới Trừ tài nguyên, A005:302, :479); thêm 2 quyền vào danh sách quyền nhóm "Gói và thanh toán" (cùng ADM-002 / ADM-004); thêm dòng Nhật ký hoạt động; khi ADM-006 bật sẽ đổi cách trừ "mỗi lượt 1 điểm" cũ đã ship (A005:234, `A003:276`) |
| `flaky-risk` | **Có** | Cùng sửa 2 người (thứ tự lưu), nhấp đúp Lưu (AC30), kết quả đang tạo dở lúc lưu (AC08, thời điểm), toast tự tắt 8 giây (TB-02 / TB-03) vs không tự tắt (TB-01), mất mạng giữa chừng, "Cập nhật lần cuối" theo giờ thật |
| `multi-tenant-isolation` | **Không (ghi chú)** | Spec nói rõ cấu hình **toàn hệ thống**, không chia theo workspace (AC24 A005:413; `DOC01:133`); "Phạm vi dữ liệu" thay cho Multi-tenant Isolation. Ràng buộc còn lại (tài khoản không có vai trò quản trị không xem / sửa) gộp ở `security-test`. Nếu sau này số điểm khác nhau theo gói / workspace (đang **ngoài phạm vi**, A005:437) → bật |
| `no-ac-source` | Không | §1.1 |

Số flag (ngoài `no-ac-source`): **5** (`data-integrity`, `security-test`, `cross-service-e2e`, `regression-scope`, `flaky-risk`) → **≥ 4 → lane high-risk**, **kể cả không tính hard gate**. Hard gate châm: **3** (`data-integrity`, `security-test`, `cross-service-e2e`). **Ghi chú trung thực:** feature rất nhỏ về UI (1 trang, 4 ô số, 3 toast, 1 hộp thoại) nhưng rủi ro nằm ở **hệ quả tiền** và **quyền**, không ở độ phức tạp màn hình; nếu Hồng muốn đọc chặt rubric thì `cross-service-e2e` có thể hạ về flag (chưa có contract, ADM-006 chưa viết) — **lane vẫn high-risk** vì ≥ 4 flag. **Cần Hồng xác nhận:** giữ 3 gate hay hạ `cross-service-e2e`.

**Gate high-risk:** parent áp quyết định thường trực của Hồng (2026-10-30, shift-left) nếu còn hiệu lực → tiếp Phase 2–3, case chờ Q ghi `Chờ Q-nn`, Q chặn rộng → GA, không `Chờ` hàng loạt; nếu không → DỪNG hỏi scope trước khi qa-test-planner.

**Test depth:** Happy / Edge / Error đủ QT01–QT12 + NL01–NL08 + AC01–AC31 + vế không AC (§2.3) + **biên số điểm** (0 / 1 / 100000 / sát trần / trần + 1; trống; âm; thập phân; không phải số; dán) + **quy đổi tiền** (giá có / không / đổi khi đang mở) + **nguyên tử + cùng sửa** + **ma trận quyền** (không / chỉ Xem / Xem + Cấu hình / mất quyền giữa chừng) + **áp dụng ngay / không bù** (E2E chờ ADM-006) + exploratory + a11y + automation regression (**chưa cấu hình automation → Phase 4/5 bỏ qua; chỉ đánh dấu candidate**, GA-12).

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC01–AC31 |
| `system` | Stateful 1 trang: bình thường ↔ đã sửa ↔ lưu / huỷ / rời trang; chỉ xem; lỗi tải; TB-01 / 02 / 03 | State-transition (Đã sửa × Lưu / Huỷ / Rời trang / Tải lại / Mất quyền / Mất mạng); decision table (quyền × có giá × ô hợp lệ → hiển thị / nút); boundary: 0, 1, 100000, trần ± 1, ô trống, âm, thập phân, chữ, dán; pairwise 4 tác vụ × {đổi / không đổi} × {hợp lệ / sai} (ít nhất: 1 sai + 3 đúng → không lưu dòng nào) |
| `e2e` | `cross-service-e2e` | Admin lưu → khách tạo Ảnh / Chat / Bài đăng / Báo giá → số dư trừ đúng, lịch sử điểm ghi đúng số lúc bắt đầu, trang Goni khách hiện bảng mới, không chuông / push — **Chờ ADM-006 / môi trường (Q-01, GA-01)** |
| `security-test` (black-box) | Hard gate | Ma trận vai trò R0–R4 (GA-06); mất quyền giữa chừng; quyền "Cấu hình hệ thống" cũ không đủ; mở đường dẫn thẳng; API trực tiếp **chỉ khi** Dev cấp endpoint (spec N/A) |
| `regression` | `regression-scope` + high-risk | §7 |
| `exploratory` | high-risk + `flaky-risk` | Hai tab cùng người; Lưu đôi + mất mạng đúng lúc; sửa → đổi quyền ở tab khác → Lưu; Back / đổi URL / đăng xuất giữa lúc có thay đổi; dán nhiều dạng số; tăng / giảm zoom, thu nhỏ cửa sổ; bấm Tải lại khi đang offline |
| `a11y` | UI web mới, high-risk có UI | Ô số có nhãn đọc được (tên tác vụ + đơn vị + "điểm"); "Đã sửa" không chỉ bằng màu; lỗi tại chỗ gắn với ô (đọc được); hộp thoại giữ focus, Esc = Ở lại, trả focus; TB-01 (không tự tắt) đọc được và tới được bằng bàn phím; thứ tự Tab ô → Huỷ → Lưu; nút khoá / tắt có trạng thái đọc được |
| `perf-smoke` | `flaky-risk` async | **ĐO & GHI** (GA-12): thời gian mở trang và lưu (spec chỉ ghi "gần như tức thì", không số) |

### 3.2 Skill downstream nên load

`qa-test-design` (boundary số điểm, state-transition trang, decision table quyền, pairwise) · `qa-test-types` · `qa-test-data` (vai trò R0–R4, seed giá, số dư, môi trường sạch) · `qa-e2e-playwright` (**chỉ** cho a11y kiểu axe + luồng Admin web; automation chưa cấu hình → không dựng test) · `qa-test-case-writing` (template, Trace theo QT / AC) · `qa-defect` · `qa-exit-criteria`. `qa-api-test` **chỉ khi** Dev cấp endpoint kiểm quyền / lưu (Q-06, Q-22). **Không đề xuất `qa-testcase-mobile`** (danh sách cấm của phiên; web).

## 4. Ảnh hưởng chéo (rà chéo theo brief §3)

> Chỉ nêu, **KHÔNG sửa** file feature khác. Mốc đọc 12/12/2026.

### 4.1 Với ADM-003 / ADM-004 (cùng run) và docs

| # | Nơi | Dòng | Nội dung | Ảnh hưởng |
|---|---|---|---|---|
| X-01 | `A003` Quy tắc 06 | `ADM - 003 … .md:276` | 🔴 "mỗi lượt Goni trừ 1 điểm" → 🟢 "mỗi tác vụ Goni có kết quả trừ số điểm cấu hình cho loại tác vụ đó (ADM-005); lượt lỗi không trừ; **hạn mức phiên 5 giờ giữ nguyên và chạy song song**"; "ADM-006 sở hữu" | Là **nguồn của vế trừ điểm** ADM-005 QT03. Logic cũ (CH-ADM-017: 1 điểm / lượt) đã bị lật bởi CH-ADM-037 (`DOC08:34`, `:54`); ADM-005 QT07 giữ giá trị ban đầu 1 để khớp mô hình cũ — **nhất quán**. Hai cơ chế giới hạn (điểm + hạn mức 5 giờ) cùng tồn tại → Q-07 |
| X-02 | `A003` mục Ngoài phạm vi / Phụ thuộc | `:508`, `:509`, `:510` | Ghi "`ADM-005` … **chưa có spec**" | **Lệch thời điểm**: `DOC00:36` đã xếp ADM-005 = In Review. Writer ADM-003 đừng viết case "ADM-005 chưa tồn tại"; báo BA cập nhật |
| X-03 | `A003` Quy tắc 15 / Triển khai | `:297`, `:553` | Khi phát hành mọi gói có Điểm GOni = 0; **chỉ bật trừ điểm (ADM-006) sau khi mọi gói Đang bán đã > 0** | ADM-005 QT07 chỉ nói "QTV chỉnh số điểm tác vụ trước khi bật trừ" (A005:234, :476). **Điều kiện bật trừ gồm cả hai** (điểm gói > 0 và điểm tác vụ đã chỉnh) nhưng không spec nào ghi gộp → đưa vào Q-01 |
| X-04 | `A004` bảng loại giao dịch | `ADM - 004 … .md:394` | Dòng "Dùng Goni · ‹Loại tác vụ› · nguồn ADM-006" | Nhãn ‹Loại tác vụ› = bộ 8B (Chat / Bài đăng / Báo giá / Ảnh, A005:267-274); số điểm đã trừ **lưu cứng** (A005:283). Writer ADM-004 / ADM-005 phối hợp case lịch sử điểm; chỉ verify được khi ADM-006 bật (Q-01) |
| X-05 | `A004` Ngoài phạm vi / Phụ thuộc / Triển khai | `:578`, `:579`, `:592`, `:593`, `:621` | Ghi "ADM-005 … chưa có spec"; ADM-004 bật cùng ADM-006 | Cùng lệch như X-02; ADM-005 §13 ghi ADM-004 "Chờ dev" (A005:448) |
| X-06 | `DOC05` ma trận CRUD | `DOC05:18`, `:20`, `:36` | ADM-005 sở hữu duy nhất "Điểm GOni theo tác vụ"; quyền mới Xem / Cấu hình; ADM-006 khi viết phải ghi lại RB04, RB05 | ADM-005 **không** đụng số dư (— ở hàng Số dư / Giao dịch). Đổi cấu hình **không** đặt lại số dư (khác ADM-003 RB04) → case âm tính "đổi cấu hình không làm đổi số dư / lịch sử" |
| X-07 | `A002` Quy tắc 15 | `ADM - 002 … .md:368` | "Thêm / Sửa / Xoá đều cần có thêm quyền Xem" | **Cùng mẫu** quyền với QT08 (Cấu hình cần kèm Xem) → writer dùng chung ma trận R0–R4 (GA-06) |
| X-08 | `DOC07` | `DOC07:13` | ADM-005: 3 toast, **không có** thông báo đẩy | AC27 (không chuông / push cho khách) là kiểm âm tính |

### 4.2 ADM-006 (backlog — chưa có spec)

`DOC00:37` (Chưa viết — backlog); `DOC05:36`; `A005:435` ("Trừ điểm khi dùng, lượt lỗi không trừ, chặn khi hết điểm, hiện bảng điểm theo tác vụ ở trang Goni" = ADM-006); `A005:447` ("chưa có thì cấu hình **chưa có tác dụng**"); `A005:476-478` ("phát hành trước hoặc cùng ADM-006; **trước khi ADM-006 bật, cấu hình chỉ để chuẩn bị, chưa trừ điểm của khách**"). **Hệ quả cho QA:** AC07, AC08, AC09, AC11, AC27 (phần khách) và post-condition A005:88 **không kiểm được** nếu ADM-006 chưa bật; ngược lại A005:478 nói rõ trước đó cấu hình "chưa trừ điểm" — nghĩa là **kỳ vọng AC07 chỉ đúng sau khi ADM-006 bật** (Q-01 / GA-01). Việc "chặn khi hết điểm" (số dư không đủ N × số điểm) và thứ tự trừ điểm gói / điểm mua lẻ nằm ở ADM-006, **không** ở ADM-005 (`DOC05:36`).

### 4.3 ADM-007 (backlog — giá mỗi điểm)

`DOC00:38`; `DOC04:15` (ADM-005 là nơi đọc "Giá mỗi điểm GOni"); `A005:434`, `:446`; thông báo A005:117 trỏ tới "Điểm GOni mua lẻ" (mục chưa có). **Hệ quả:** không có chỗ cấu hình giá → các case quy đổi tiền (AC02, AC05, AC31, mọi "≈ … ₫") cần **seed của Dev** (Q-02 / GA-02); nhánh "chưa có giá" (AC03) là trạng thái **duy nhất** tự nhiên của bản dev hiện tại (A005:117, `Nguồn/…:9` "Chưa có trang nào cấu hình số điểm theo tác vụ Goni").

### 4.4 GONI US3 / US4 và EPIC-SĐT US7 / US8 (chỉ phần điểm / hạn mức)

| # | Nơi | Dòng | Nội dung | Ảnh hưởng / vênh |
|---|---|---|---|---|
| X-09 | `tailieu/[GONI] US4 - Đặt lịch cho Goni.md` BR9 | `US4:74` | Mỗi lần chạy lịch (đúng giờ, Chạy ngay, Chạy bù) tính **1 câu hạn mức** theo US7 BR2, chế độ Tức thì | Hai mô hình **song song**: hạn mức (câu / 5 giờ, US7) vs điểm (ADM-003 / 005). US4 **không nhắc điểm** (grep "điểm GOni" = 0 dòng trong US3 / US4). **Lần chạy lịch có trừ điểm "Chat" không?** → **Q-07** (chéo, trọng yếu) |
| X-10 | US4 BR10 / AC48 / AC49 | `US4:75`, `:146-147` | Hết **hạn mức** lúc đến giờ → không chạy, không bù; thẻ + push | Không có nhánh "hết **điểm**" lúc đến giờ (ADM-006) → Q-07 |
| X-11 | US4 BR11 | `US4:76` | Hệ thống lỗi: thử lại 3 lần / 15 phút, **không tính hạn mức** | Khớp QT03 "kết quả lỗi không trừ" (ADM-005) — cần cùng quy tắc cho điểm |
| X-12 | US4 AC30 / AC31 / AC43 | `US4:125-126`, `:140` | "Chạy ngay" / đến giờ → Goni trả lời, "tính 1 câu hạn mức" | Mỗi câu trả lời Chat = N điểm (ADM-005 QT03) nếu lịch thuộc "Chat" → Q-07 |
| X-13 | US4 OQ6 | `US4:168` | Tài khoản chưa xác thực 3 câu / 5 giờ: lịch có hạn mức riêng không | Cùng họ "giới hạn song song"; chưa chốt → không ảnh hưởng ADM-005 trực tiếp |
| X-14 | `[GONI] US3` | `US3:14`, `:142`, `:153` | "Ba loại hạn mức (chat theo %, **ảnh và giọng nói** theo lượt)"; "cần bổ sung cấu hình số lượt ảnh và giọng nói" ở US8; OQ4 lượt ảnh / giọng nói có chung khung 5 giờ | ADM-005 QT01 chốt **4 tác vụ, không có "giọng nói"**; bộ đếm theo **lượt** ở app vs theo **điểm** ở admin → Q-08 (chéo) |
| X-15 | US3 BR11 | `US3:74` | Thanh hạn mức cuối menu: % chat + giờ làm mới (US7 BR5) | Thanh hạn mức **không** hiện điểm; ADM-006 sẽ hiện số dư ở trang Goni (A004:425) — hai chỉ báo cùng màn → Q-07 |
| X-16 | EPIC-SĐT US7 | `US7:58-63`, `:67` | BR1 khung 5 giờ; BR2 1 câu = 1 tin người dùng được trả lời thành công; BR3 / BR4 mặc định 3 / 30 câu, **Pro tính chung**; BR10 BE tính và chặn, API trực tiếp cũng bị từ chối | Mẫu so sánh cho "BE chặn dù UI" (QT08) và "câu lỗi không tính" (QT03). ADM-005 Chat **một giá cho mọi chế độ** (không tách Pro / Tức thì; ADM-005 §8B chỉ 4 giá trị) |
| X-17 | EPIC-SĐT US8 | `US8:17`, `:41` (theo `INTAKE-US4:38`) | US8 Admin hạn mức: chỉ 3 giá trị cho chat; "cấu hình theo từng chế độ" ngoài phạm vi | Trang Admin hạn mức (US8) và trang Admin điểm (ADM-005) là **hai nơi cấu hình khác nhau** cho hai cơ chế — dễ nhầm; không ghép |
| X-18 | `wiki/qa/test-cases/GONI-US3.md`, `GONI-US4.md` | (grep) | **0 dòng** nhắc "điểm GOni" / "ADM-00x"; 67 dòng (US3) và 190 dòng (US4) nhắc "hạn mức" | **Chưa case nào bị đổi bởi ADM-005.** Khi ADM-006 có spec, cần xem lại case GNDL về AC30 / AC31 / AC43 / AC48 / AC49 và case thanh hạn mức GNLS (thêm "điểm"); `INTAKE-US4:143`, `:583` (GA-02 chỉ tính hạn mức). **KHÔNG sửa trong run này** |

## 5. Môi trường và dữ liệu test cần có

| Mục | Nội dung | Ghi chú |
|---|---|---|
| Trình duyệt / nền tảng | Web máy tính (`DOC01:137`): Chrome ổn định mới nhất (chính) + 1 trình duyệt thứ hai cho smoke (GA-12) | Hộp thoại đóng tab / F5 là hộp thoại **của trình duyệt** (A005:198) — khác nhau giữa trình duyệt, chữ không assert |
| Tài khoản / vai trò | **R0** không quyền mới · **R1** chỉ Xem điểm GOni theo tác vụ · **R2** Xem + Cấu hình · **R3** chỉ Cấu hình (không Xem — cố tình, GA-06) · **R4** có quyền "Cấu hình hệ thống" cũ (vd cho Trừ tài nguyên) nhưng không có 2 quyền mới · **R5** tài khoản không có vai trò quản trị | Dev phải gán 2 quyền mới cho vai trò test (A005:449 "chưa gán thì không ai vào được trang") |
| Cùng sửa | 2 người dùng (A, B) hoặc 2 trình duyệt / 2 tab; đồng hồ giữa 2 phiên | AC19–AC20 |
| Dữ liệu số điểm | Mốc: **1/1/1/1** (ban đầu), **Chat 1 · Bài đăng 5 · Báo giá 5 · Ảnh 10** (khớp ví dụ A005:100), **Ảnh 15** (AC05–AC07), Chat 0 (AC02, AC11), 100000 (AC15), sát trần (GA-03) | Case ghi đè dữ liệu → **đặt lại số liệu sau mỗi case** (Dev reset hoặc lưu lại đúng số) |
| Giá mỗi điểm | **Có giá 200 ₫** (seed) và **không có giá** (hai trạng thái) | Seed bởi Dev (Q-02 / GA-02); không có UI cấu hình |
| Khách thử | Workspace test có **số dư điểm đủ** (≥ 100) để tạo 2 ảnh = 30 điểm; tạo được Chat / Bài đăng / Báo giá / Ảnh | Chỉ khi ADM-006 / bản dev tương đương có trừ điểm (Q-01) |
| Môi trường sạch | **Một lần** cho AC29 (4 tác vụ = 1, Nhật ký chưa có dòng) — chạy **đầu tiên**, trước mọi case sửa | GA-13 |
| Giả lập lỗi | Ngắt mạng (offline / throttle) khi Lưu và khi tải; chặn request tải (AC28) | Dùng công cụ trình duyệt |
| Kết quả "đang tạo dở" | Tác vụ tạo ảnh **chậm / giữ được** để lưu ở giữa (AC08) | **Dev hỗ trợ** (GA-11) |
| Nhật ký | Truy cập Nhật ký hoạt động (loại Thay đổi dữ liệu) để đối chiếu Trước · Sau, người, giờ | Quyền xem nhật ký cho QA |

## 6. Black-box được vs cần Dev hỗ trợ

| Việc | Black-box? | Ghi chú |
|---|---|---|
| Hiển thị, quy đổi tiền khi gõ, "Đã sửa", nút bật / tắt, lỗi tại chỗ, hộp thoại, TB-01 / 02 / 03, chỉ xem, ẩn mục | Có (UI) | Cần seed giá cho quy đổi |
| Cùng sửa (2 tab / 2 người) | Có | Cần 2 phiên |
| Nhật ký Trước · Sau | Có | Qua màn Nhật ký |
| Gỡ quyền khi đang sửa (AC23) | Có | 2 phiên: người quản vai trò + người đang sửa |
| Trừ điểm đúng số lúc bắt đầu, không bù, lịch sử lưu cứng | **Cần Dev / ADM-006** | Xem số dư / lịch sử điểm của workspace test (Q-01) |
| Kết quả đang tạo dở lúc lưu | **Cần Dev** | Giữ / làm chậm tác vụ (GA-11) |
| Giới hạn hệ thống lưu được (trần) | Có, **nhưng cần con số** | Q-03 |
| Kiểm quyền ở API / lưu trực tiếp không qua UI | **Cần Dev** cấp endpoint hoặc ghi nhận "không black-box" | Q-06 / Q-22 |
| Nhật ký lỗi hệ thống (NL02, NL07) | **Không** (log kỹ thuật) | Ghi nhận, không tính phủ |
| Khách không nhận chuông / push khi đổi số | Cần app khách + tài khoản khách | AC27 |
| Môi trường sạch (AC29) | **Cần Dev** reset | Một lần |

## 7. Regression cần canh

| # | Vùng | Vì sao |
|---|---|---|
| R1 | Trang **Cấu hình hệ thống › Trừ tài nguyên** (cùng nhóm; ADM-005 cố ý khác: **không** có nút Thêm loại, A005:362) | Cùng thanh bên và mẫu nút Huỷ thay đổi / Lưu |
| R2 | Thanh bên Cấu hình hệ thống: thêm 1 mục, đặt **ngay dưới Trừ tài nguyên** (A005:302) | Thứ tự / ẩn theo quyền |
| R3 | Màn **Vai trò quản trị**: danh sách quyền nhóm "Gói và thanh toán" có thêm 2 quyền (cùng ADM-002 4 quyền, ADM-004 2 quyền); các vai trò sẵn có không tự có quyền mới | Cấp quyền sai = lộ cấu hình |
| R4 | **Nhật ký hoạt động**: hiển thị dòng mới, lọc theo loại, bảng Thay đổi không hỏng với số lớn | |
| R5 | Goni khách (chat / ảnh / bài đăng / báo giá) và cách trừ cũ "mỗi lượt 1 điểm" khi ADM-006 bật | A005:234 |
| R6 | Trang Goni của khách (bảng điểm theo tác vụ, số dư) — khi ADM-006 có | A005:233 |
| R7 | ADM-003 (Điểm gói) và ADM-004 (lịch sử điểm "Dùng Goni") | X-01, X-04 |
| R8 | Toast chung: thành công **không** toast; lỗi toast 8 giây (`DOC01:134`) | PC-SP-01 |

## 8. Câu hỏi làm rõ (Q-xx)

Nhãn: **CHẶN NHÓM → GA** = chặn ≥ 1 nhóm AC, QA tạm bằng GA (case ghi điều kiện, không `Chờ` hàng loạt); **CHẶN THỰC THI** = viết được, chưa chạy được; **MỘT PHẦN** = viết phần suy ra từ spec, phần còn lại `Chờ Q-nn` hoặc ĐO & GHI; **KHÔNG CHẶN** = QA có cách xử lý tạm. **Trọng yếu (T)** = ảnh hưởng tiền / quyền / ≥ 1 nhóm AC; **không trọng yếu (K)**. Người trả lời ghi cuối tiêu đề. **Không Q nào chặn toàn bộ feature** (đủ QT + AC). Không có Q nào là câu ⏳ của BA (spec không có ⏳); câu kỹ thuật chưa hỏi dev → Q-22.

### Q-01 (T) — Trừ điểm thực tế phụ thuộc ADM-006 (chưa viết): kiểm AC07 / AC08 / AC09 / AC11 bằng gì; điều kiện "bật trừ"?   [CHẶN THỰC THI nhóm "áp dụng / trừ" → GA-01 — BA, Dev]
- **Trích:** A005:386-390, :88, :232, :435, :447, :476-478; X-03 (A003:297); `DOC05:36`.
- **Vấn đề:** ADM-006 chưa có spec, spec ADM-005 nói "trước khi ADM-006 bật, cấu hình chỉ để chuẩn bị, **chưa trừ điểm của khách**" (A005:478) nhưng 4 tiêu chí nghiệm thu yêu cầu **kiểm số điểm bị trừ**. Chưa rõ: (a) bản dev hiện có cơ chế trừ nào đọc cấu hình không; (b) xem số dư / lịch sử điểm "Dùng Goni" (A004:394) ở đâu; (c) điều kiện bật trừ gồm "mọi gói Đang bán Điểm GOni > 0" (A003:297) **và** "đã chỉnh điểm tác vụ" — spec nào sở hữu cổng bật.
- **Đề xuất:** GA-01.

### Q-02 (T) — Giá mỗi điểm GOni (ADM-007 chưa viết): đặt giá ở đâu để test quy đổi tiền?   [CHẶN THỰC THI nhóm "quy đổi" → GA-02 — BA, Dev]
- **Trích:** A005:99-100, :115-117, :226, :379-380, :384, :426, :434, :446; `DOC04:15`; `Nguồn/…:9`.
- **Vấn đề:** Không có màn cấu hình giá; AC02 / AC05 / AC31 cần giá 200 ₫ và trạng thái "chưa có giá". Câu "…khi có giá ở **Điểm GOni mua lẻ**" (A005:117) trỏ tới mục chưa có (có phải liên kết không).
- **Đề xuất:** GA-02 (Dev seed).

### Q-03 (T) — "Giới hạn hệ thống lưu được" (QT02 / NL05 / AC14) là bao nhiêu?   [MỘT PHẦN → GA-03 — Dev, BA]
- **Trích:** A005:148-150, :210, :224, :395-396; `DOC08:48` (CH-ADM-031 đề xuất "số nguyên không âm 32 bit, tối đa 2.147.483.647" cho Điểm GOni của gói — **mở**), `DOC08:16` (CH-CHUNG-002).
- **Vấn đề:** Spec ADM-005 không nêu số và **không ghi ⏳**; không có phiếu dev cho ADM-005. Biên "sát trần / trần + 1" không xác định được; cũng chưa rõ số tiền quy đổi hiển thị ra sao với số rất lớn (tràn UI, định dạng).
- **Đề xuất:** GA-03 (dùng đề xuất CH-ADM-031 làm số tạm, ghi "theo đề xuất ⏳").

### Q-04 (T) — Nhập liệu: ô "chỉ nhận chữ số" nhưng dán "-5" / "1.5" vẫn báo lỗi — lọc ký tự hay giữ và báo khi Lưu? Dấu chấm nghìn?   [CHẶN NHÓM "Dữ liệu" → GA-04 — BA, FE]
- **Trích:** A005:142-147, :209, :329, :393-395; NL03, NL04.
- **Vấn đề:** 10C ghi "ô số nguyên, chỉ nhận chữ số, hiện dấu chấm nghìn khi rời ô" (A005:329) nhưng AC13 dán "-5" hoặc "1.5" → **thông báo lỗi** (A005:394): nếu ô lọc bỏ ký tự thì không thể có lỗi; nếu giữ thì "không nhận" nghĩa là gì. Lỗi hiện **khi gõ / rời ô / khi bấm Lưu** (NL03–05 đặt ở bước 5 = sau Lưu). Dán "1.000" (dấu chấm nghìn VN) là 1000 hay thập phân? Số có số 0 đầu ("007"), khoảng trắng, "1e3", chữ, dán nhiều dòng; ô trống trong lúc gõ thì tiền quy đổi hiển thị gì.
- **Đề xuất:** GA-04.

### Q-05 (T) — Cùng sửa (QT09): định nghĩa "người khác đã lưu", Lưu lại sau TB-01, Huỷ sau TB-01, Lưu đôi?   [CHẶN NHÓM "Cùng sửa" → GA-05 — BA, Dev]
- **Trích:** A005:151-153, :241, :347, :404-405, :425; A005:120 (3a1).
- **Vấn đề:** (a) "Đã có người lưu" gồm **cùng một tài khoản ở tab / trình duyệt khác** không; (b) sau TB-01 A **không** bấm Tải lại mà sửa tiếp và bấm Lưu lần nữa → TB-01 lại hay chặn nút; (c) **Huỷ thay đổi** sau TB-01 đưa về "số đã lưu" nào — số lúc mở trang hay số mới trên máy chủ; (d) AC30 bấm Lưu hai lần: lần 2 có sinh TB-01 giả (vì phiên bản đã đổi bởi chính lần 1) hay bị bỏ qua; (e) B lưu rồi A chỉ **không đổi gì** thì không có xung đột; (f) TB-01 có đóng bằng tay được không.
- **Đề xuất:** GA-05.

### Q-06 (T) — Quyền: tổ hợp, mặc định, mất quyền Xem, kiểm quyền không qua UI   [CHẶN NHÓM "Phân quyền" một phần → GA-06 — BA, Dev]
- **Trích:** A005:136-138, :157-159, :240, :355-358, :408-413, :449; `DOC01:132`.
- **Vấn đề:** (a) Vai trò có **Cấu hình mà không có Xem** (QT08 cấm) — màn Vai trò có chặn khi gán, hay gán được và vào trang ra sao; (b) vai trò Admin sẵn có sau phát hành **đã có** 2 quyền mới chưa; (c) quyền cấu hình hệ thống **cũ** (vd Trừ tài nguyên) có vào được trang mới không (QT08 nói không); (d) **mất quyền Xem** (không chỉ Cấu hình) khi đang mở trang rồi Lưu / Tải lại → hành vi; (e) "hệ thống vẫn tự chặn mọi thao tác lưu thiếu quyền" (A005:358) — black-box kiểm bằng cách nào (Dev cấp endpoint / công cụ) ; (f) NL01 / NL08 "Nhật ký ghi lần truy cập / thao tác bị từ chối" — thấy ở đâu.
- **Đề xuất:** GA-06.

### Q-07 (T, chéo) — Điểm theo tác vụ và lần chạy lịch Goni (US4) / hạn mức 5 giờ: trừ thế nào; hết điểm lúc đến giờ?   [KHÔNG CHẶN ADM-005 → ghi nhận chéo, chuyển BA — BA, Hường]
- **Trích:** X-01, X-09…X-12, X-15 (`A003:276`; `US4:74-76`, `:125-126`, `:140`, `:146-147`; `US3:74`); A005:225.
- **Vấn đề:** (a) Lần chạy lịch (BE tạo câu trả lời, không phải người dùng gửi tin) có trừ **điểm Chat** không; "Chạy ngay", "Chạy bù ngay", "Chạy lại"; (b) lịch tạo kết quả **loại nào** (Chat / Bài đăng / Báo giá / Ảnh); (c) **hết điểm** lúc đến giờ: US4 chỉ có nhánh hết **hạn mức** (BR10) — thẻ / push / chạy bù thế nào; (d) hai cơ chế chạy song song (A003:276): thứ tự kiểm (hạn mức trước hay điểm trước), thông báo hết khi cả hai; (e) lần chạy lỗi sau 3 lần thử (US4 BR11) không trừ điểm — khớp QT03?; (f) Chat **một giá cho mọi chế độ** (Tức thì / Pro) — đúng ý?
- **Ảnh hưởng ADM-005:** không đổi kỳ vọng trang cấu hình; ảnh hưởng case E2E chéo (đánh `Chờ Q-07` nếu viết).

### Q-08 (K, chéo) — Tác vụ ngoài 4 loại (giọng nói, ảnh theo lượt ở US3) có trừ điểm không?   [KHÔNG CHẶN — BA]
- **Trích:** `US3:14`, `:142`, `:153` (X-14); A005:223, :436 ("tác vụ mới có trong đợt sau").
- **Vấn đề:** App có hạn mức theo **lượt** cho ảnh và giọng nói; ADM-005 chỉ có 4 tác vụ, không "giọng nói". Giọng nói không trừ điểm hay chưa tính?
- **Đề xuất:** không viết case; ghi nhận.

### Q-09 (K) — Làm tròn tiền, giá 0, số tiền rất lớn, ô trống khi tính quy đổi   [MỘT PHẦN → GA-07 — BA]
- **Trích:** A005:226, :262, :282, :320, :379.
- **Vấn đề:** "làm tròn tới đồng" kiểu nào (giá lẻ — ADM-007 chưa có); giá = 0 hiển thị "≈ 0 ₫" hay "Miễn phí" (A005:282 "chưa có **hoặc bị bỏ** giá thì ẩn"); số tiền hàng tỷ định dạng / tràn; ô trống hay không hợp lệ đang gõ thì cột quy đổi hiển thị gì.

### Q-10 (K) — "Cập nhật lần cuối": khi chưa lưu lần nào; múi giờ; định dạng; email   [MỘT PHẦN → GA-08 — BA]
- **Trích:** A005:100, :263, :378, :385, :422; `DOC06:92-93` (Cập nhật lần cuối "not null").
- **Vấn đề:** Dòng hiển thị gì trước lần lưu đầu (AC29: Nhật ký trống) — "—", ngày phát hành, hay email hệ thống; "08:30 12/12/2026" theo múi giờ nào; sau lưu lấy giờ máy chủ hay trình duyệt; email dài có cắt không.

### Q-11 (K) — Rời trang: các đường rời và hộp thoại   [MỘT PHẦN → GA-09 — BA, FE]
- **Trích:** A005:123-132, :196-198, :244, :339, :400-401.
- **Vấn đề:** (a) ngoài "bấm mục khác ở thanh bên" và đóng tab: nút Back / Forward, gõ URL khác, bấm logo / breadcrumb / liên kết khác, **Đăng xuất**, tải lại (F5) — cùng hộp thoại hay hộp thoại trình duyệt; (b) hộp thoại: Esc = Ở lại (A005:130), còn **bấm nền ngoài** / nút X; focus; (c) "Bỏ thay đổi" tới đúng đích đã bấm; (d) sửa rồi **gõ lại về đúng số đã lưu** → "Đã sửa" mất, nút tắt, rời trang không hỏi (suy từ A005:102, :331) — xác nhận.

### Q-12 (K) — Nhật ký: Đối tượng, định dạng số, nhật ký từ chối / lỗi hệ thống   [MỘT PHẦN → GA-10 — BA, Dev]
- **Trích:** A005:206-207, :212-213, :242, :284, :389; `DOC06:96-103`; `DOC01:135`.
- **Vấn đề:** cột Đối tượng ("<tên> #<mã>") của cấu hình không có mã — ghi gì; số trong Trước · Sau có dấu chấm nghìn không ("100.000" hay "100000"); tác vụ đổi nhiều (3 trong 4) → đúng 3 dòng; dòng nhật ký cho lần truy cập bị từ chối (NL01) và thao tác bị từ chối (NL08) nằm loại nào, QA xem được không; "nhật ký lỗi hệ thống" (NL02, NL07) là log kỹ thuật (không black-box).

### Q-13 (K) — Thông báo đầu trang / ghi chú cuối trang khi nhiều điều kiện cùng lúc   [KHÔNG CHẶN — BA, FE]
- **Trích:** A005:100, :113, :117, :332, :356.
- **Vấn đề:** Chỉ xem **và** chưa có giá cùng lúc: hiện cả hai dòng, thứ tự; ghi chú cuối trang "Đặt 0 để tác vụ miễn phí…" có hiện ở chế độ chỉ xem không; mô tả đầu trang "Lưu là áp dụng ngay…" có hiện ở chế độ chỉ xem không.
- **Xử lý tạm:** kiểm từng thông báo riêng; case kết hợp `Chờ Q-13`.

### Q-14 (T) — "Kết quả đang tạo dở" (QT05 / AC08): mốc "bắt đầu tạo" và lần tạo nhiều ảnh   [CHẶN THỰC THI một phần → GA-11 — BA, Dev]
- **Trích:** A005:232, :387, :283.
- **Vấn đề:** "Bắt đầu tạo" = lúc người dùng gửi yêu cầu hay lúc dịch vụ nhận; **1 lần tạo 4 ảnh**, lưu ở giữa: cả 4 theo số lúc bắt đầu lần tạo hay từng ảnh theo số lúc ảnh đó bắt đầu; tác vụ nằm trong hàng đợi lúc lưu thì tính số cũ hay mới. Black-box cần Dev giữ / làm chậm tác vụ.

### Q-15 (K) — Toast TB-01 / TB-02 / TB-03: chi tiết hành vi   [KHÔNG CHẶN — BA, FE]
- **Trích:** A005:152, :155, :158, :347-349, :404.
- **Vấn đề:** TB-01 "không tự tắt": có nút đóng không; nhiều toast chồng nhau; toast + lỗi tại chỗ cùng lúc; "Tải lại" khi đang offline; TB-02 xuất hiện lặp khi bấm Lưu nhiều lần; vị trí / thứ tự chồng.

### Q-16 (K) — Phiên đăng nhập SSO hết hạn / đăng xuất nơi khác / Thử lại thất bại lặp lại   [KHÔNG CHẶN — BA, Dev]
- **Trích:** A005:139-141, :154-156, :207, :323, :417, :419; `DOC01:131`.
- **Vấn đề:** Phiên hết hạn khi đang sửa rồi Lưu: số đang sửa còn không / chuyển trang đăng nhập; "Thử lại" ở lỗi tải thất bại nhiều lần; mất mạng đúng lúc đang chờ phản hồi Lưu (lưu đã thành công mà báo lỗi?) — kết quả mơ hồ.

### Q-17 (K) — Lưu không có bước xác nhận dù "số điểm quyết định tiền khách trả"   [KHÔNG CHẶN — BA]
- **Trích:** A005:103-107, :240; so `A003` (hộp thoại xác nhận khi sửa điểm gói — `DOC05:30`).
- **Vấn đề:** Cho phép đặt **cả 4 = 0**, hoặc tăng vọt (1 → 100000) mà không cảnh báo / xác nhận — chủ ý? Ghi nhận rủi ro `data-integrity`; không tự thêm kỳ vọng.

### Q-18 (K) — Đồng bộ sang app khách và độ trễ ("trang Goni của khách hiện số mới")   [CHẶN THỰC THI một phần — BA, Dev]
- **Trích:** A005:88, :233, :418, :466; `DOC08:51` (CH-ADM-034 cùng vấn đề cho ADM-003 — mở).
- **Vấn đề:** Bao lâu sau khi lưu thì app khách thấy số mới (cache); "kết quả tạo ra **ngay sau khi lưu** đã trừ theo số mới" (A005:466) — độ trễ chấp nhận được; thuộc ADM-006.

### Q-19 (K) — Nhãn tên tác vụ không thống nhất giữa nguồn trả lời và spec   [KHÔNG CHẶN → dùng spec — BA]
- **Trích:** A005:271-274 (Chat / Bài đăng / Báo giá / Ảnh); `DOC08:74` (CH-ADM-057 "Tạo bài đăng, Tạo báo giá, Tạo ảnh"); `Nguồn/…:14`; A004:394.
- **Vấn đề:** Spec 8B và 10B dùng "Bài đăng / Báo giá / Ảnh"; câu trả lời gốc ghi "Tạo bài đăng …". **Dùng nhãn của spec (8B)**; lịch sử điểm (ADM-004) hiển thị nhãn nào chưa rõ.

### Q-20 (K) — Trình duyệt hỗ trợ, độ phân giải, a11y, hiệu năng: mức nghiệm thu   [KHÔNG CHẶN → GA-12 — BA, QA lead]
- **Trích:** `DOC01:137`; A005:464-468 (không số); không có mục a11y.
- **Vấn đề:** Spec không có chuẩn trình duyệt / a11y / ngưỡng thời gian.

### Q-21 (K) — Dữ liệu ban đầu (AC29): môi trường sạch   [CHẶN THỰC THI → GA-13 — Dev]
- **Trích:** A005:84, :234, :422, :477.
- **Vấn đề:** AC29 chỉ đúng **trước lần lưu đầu tiên**; bản dev có thể đã có dữ liệu. Cần môi trường sạch / reset một lần.

### Q-22 (K) — Câu hỏi kỹ thuật cho ADM-005 chưa có phiếu dev   [KHÔNG CHẶN — Hồng / BA tạo phiếu, Dev]
- **Trích:** A005:34, :456; phiếu dev chỉ có "ADM-002 đến ADM-004" (`Nguồn/`); `DOC08:16`, `:48`.
- **Nội dung gợi ý cho phiếu:** giới hạn kiểu số (Q-03); cơ chế phát hiện "đã có người lưu" (Q-05); kiểm quyền ở mọi API + mã lỗi (Q-06); độ trễ đồng bộ app (Q-18); môi trường test (seed giá, reset, giữ tác vụ chậm).

### Q-23…Q-40 — mới từ Phase 3 (test design, gộp 12/12/2026)

Mã tạm của part (`Q-P<n>-nn`) → mã chính thức: `wiki/qa/test-cases/_parts-ADM-005/ID-MAP.md`. Case liên quan: mục "Câu hỏi cần chốt" của `wiki/qa/test-cases/ADM-005.md`. Không Q mới nào chặn toàn feature.

- **Q-23** (K, mới từ Phase 3; mã tạm Q-P1-01) — Giá **bị bỏ** (đã có rồi bỏ): có hiện câu "Chưa có giá mỗi điểm GOni. …" như khi chưa có giá không; ẩn cả cột Quy đổi hay chỉ trống số tiền? **Trích:** A005:282, :226. **Case:** [CHTV_023] (chỉ assert "không có số tiền"), [CHTV_036]. **Chặn:** KHÔNG CHẶN.
- **Q-24** (K, mới từ Phase 3; mã tạm Q-P1-02) — Chưa có giá **và** số điểm 0: dòng đó có hiện "Miễn phí" hay cột ẩn hoàn toàn? **Trích:** A005:226, :320. **Case:** [CHTV_037]. **Chặn:** KHÔNG CHẶN.
- **Q-25** (K, mới từ Phase 3; mã tạm Q-P1-03) — Mở đường dẫn lạ ghép từ đường dẫn trang (đuôi / tham số lạ) hiện màn gì? **Trích:** A005:362. **Case:** [CHTV_014] (chỉ assert "không thêm được tác vụ"). **Chặn:** KHÔNG CHẶN.
- **Q-26** (K, mới từ Phase 3; mã tạm Q-P1-04) — Khi lỗi tải cấu hình: mô tả đầu trang / bảng / nút Huỷ thay đổi · Lưu còn hiện không; có ngăn sửa + Lưu trên dữ liệu không tải được không? **Trích:** A005:140, :343. **Case:** [CHTV_041]. **Chặn:** KHÔNG CHẶN.
- **Q-27** (K, mới từ Phase 3; mã tạm Q-P1-05) — Trang đang mở khi giá đổi: giữ tiền theo giá cũ tới khi tải lại (kể cả khi gõ số mới) hay tự cập nhật? **Trích:** A005:426. **Case:** [CHTV_038]. **Chặn:** KHÔNG CHẶN.
- **Q-28** (K, mới từ Phase 3; mã tạm Q-P2-01) — Phím Enter trong ô số có kích hoạt Lưu không; nếu có, có cần chặn (lưu nhầm = áp dụng ngay, không hoàn)? **Trích:** A005:103, :232. **Case:** [CHTV_119]. **Chặn:** KHÔNG CHẶN.
- **Q-29** (K, mới từ Phase 3; mã tạm Q-P2-02) — Ô số có nút / phím mũi tên tăng giảm, nhận con lăn chuột không; ở 0 bấm xuống có ra số âm không? **Trích:** A005:329, :224. **Case:** [CHTV_116]. **Chặn:** KHÔNG CHẶN.
- **Q-30** (K, mới từ Phase 3; mã tạm Q-P2-03 + Q-P3-01 gộp) — Ô **trống** hoặc chuỗi không phải số có tính là "khác số đã lưu" / "còn số chưa lưu" không: có nhãn "Đã sửa", nút Lưu bật, rời trang có hỏi xác nhận? **Trích:** A005:102, :331, :244. **Case:** [CHTV_091] (một phần — Lưu tắt khi chỉ có ô trống thì bước 3 Blocked), [CHTV_143] (tương tự, bước 2), [CHTV_120], [CHTV_186]. **Chặn:** MỘT PHẦN.
- **Q-31** (K, mới từ Phase 3; mã tạm Q-P2-04) — Bấm vào ô đang hiện "100.000" để sửa: ô hiện có dấu chấm không; gõ thêm chữ số thì số được hiểu thế nào? **Trích:** A005:329. **Case:** [CHTV_117]. **Chặn:** KHÔNG CHẶN.
- **Q-32** (K, mới từ Phase 3; mã tạm Q-P3-02) — Nhiều tác vụ cùng đổi: các dòng bảng Thay đổi của Nhật ký xếp theo thứ tự nào? **Trích:** A005:242. **Case:** [CHTV_166], [CHTV_172]. **Chặn:** KHÔNG CHẶN (không assert thứ tự).
- **Q-33** (K, mới từ Phase 3; mã tạm Q-P4-01) — Bấm Lưu khi cùng lúc có nhiều điều kiện lỗi (ô sai NL03–05, người khác đã lưu NL06, mất quyền NL08): báo cái nào, thứ tự nào; TB-01 hay TB-03 hay cả hai; trang chuyển chỉ xem hay giữ số đang sửa? **Trích:** A005:104-105, :151-152, :157-158. **Case:** [CHTV_251], [CHTV_252]. **Chặn:** KHÔNG CHẶN (bất biến chắc chắn: không lưu gì).
- **Q-34** (K, mới từ Phase 3; mã tạm Q-P4-02) — Đổi quyền ở Vai trò quản trị có hiệu lực ở giao diện người đang đăng nhập khi nào (lần tải trang kế tiếp / phải đăng nhập lại / hết phiên)? **Trích:** A005:157-158, :355-356, :449. **Case:** [CHTV_237], [CHTV_242], [CHTV_243] (→ **GA-16**, đã duyệt 12/12: tải lại trước, chưa thấy quyền mới thì đăng xuất / đăng nhập lại — quy ước thực thi, không đổi kỳ vọng), [CHTV_258]. **Chặn:** KHÔNG CHẶN.
- **Q-35** (T, mới từ Phase 3; mã tạm Q-P5-01 + Q-P6-03 gộp) — Lịch sử điểm "Dùng Goni": một lần tạo nhiều ảnh / nhiều câu trả lời ghi 1 dòng tổng, mỗi kết quả 1 dòng hay gộp theo ngày (theo loại tác vụ?); QA đối chiếu số điểm từng lần tạo ở đâu? **Trích:** A005:225, :283; A004:394. **Case:** nhóm A [CHTV_248], [CHTV_281], [CHTV_282], [CHTV_283], [CHTV_286], [CHTV_287], [CHTV_288], [CHTV_289], [CHTV_290], [CHTV_291], [CHTV_293], [CHTV_294], [CHTV_295], [CHTV_296], [CHTV_297], [CHTV_298], [CHTV_299], [CHTV_300], [CHTV_303], [CHTV_305], [CHTV_310], [CHTV_358], [CHTV_360], [CHTV_365] (GA-15: số dư trước / sau + tổng "Dùng Goni" đúng loại tăng đúng N, số dòng không assert), nhóm B [CHTV_368]. **Chặn:** MỘT PHẦN → GA-15.
- **Q-36** (K, mới từ Phase 3; mã tạm Q-P5-02) — Kết quả của tác vụ 0 điểm có ghi dòng "Dùng Goni" 0 điểm trong lịch sử không? **Trích:** A005:224, :390. **Case:** [CHTV_302] (+ [CHTV_303], [CHTV_304]). **Chặn:** KHÔNG CHẶN.
- **Q-37** (K, mới từ Phase 3; mã tạm Q-P5-03) — Gói Miễn phí có được dùng Goni tạo ảnh / bài đăng / báo giá không (hạn mức theo gói)? **Trích:** TP 3.2(e); A005:413. **Case:** [CHTV_310] (không được → thay KQ-ANH-2 bằng KQ-CHAT-1 + CFG-C2). **Chặn:** KHÔNG CHẶN.
- **Q-38** (T, mới từ Phase 3; mã tạm Q-P6-01) — **Mâu thuẫn spec:** A005:234 "…cả bốn tác vụ có số điểm 1 — giữ đúng cách tính cũ "mỗi lượt Goni 1 điểm"" ↔ A005:225 "…một lần tạo 4 ảnh trừ 4 × số điểm của Ảnh": với cấu hình ban đầu 1 · 1 · 1 · 1, một lượt tạo nhiều ảnh trừ theo số ảnh hay 1 điểm / lượt; cách tính với ảnh có đổi ngay khi ADM-006 bật dù số vẫn 1 — cần báo nội bộ / chỉnh số Ảnh trước khi bật? QA chọn A005:225, nhãn `[giả định Q-38: theo A005:225]`. **Case:** [CHTV_368] (Chờ toàn phần); [CHTV_358] không ảnh hưởng. **Chặn:** KHÔNG CHẶN (gửi BA cùng nhóm "Mâu thuẫn spec").
- **Q-39** (K, mới từ Phase 3; mã tạm Q-P6-02) — Quay lại bản cũ: mở thẳng đường dẫn trang ra gì; nếu ADM-006 đã bật thì trừ theo số đã cấu hình hay về 1 điểm / lượt; 2 quyền mới còn trong vai trò không? **Trích:** A005:480. **Case:** [CHTV_361]. **Chặn:** KHÔNG CHẶN.
- **Q-40** (K, mới từ Phase 3; mã tạm Q-P6-04; liên quan Q-15) — Toast lỗi TB-02 / TB-03 tự tắt 8 giây có tạm dừng khi rê chuột / focus không; có vùng đọc cho trình đọc màn hình không? **Trích:** A005:348-349; DOC01:134. **Case:** [CHTV_380]. **Chặn:** KHÔNG CHẶN.

**Tổng sau Phase 3:** 40 Q (22 gốc + 18 mới Q-23…Q-40).

### Mâu thuẫn spec gửi BA (không phải Q thường)

1. **Ô "chỉ nhận chữ số" vs AC13 báo lỗi khi dán "-5" / "1.5"** (A005:329 vs :394) — cần chốt hành vi (Q-04).
2. **Thông báo "…giá ở Điểm GOni mua lẻ"** (A005:117) trỏ mục chưa tồn tại; **ADM-003 / ADM-004 vẫn ghi "ADM-005 chưa có spec"** (`A003:508`, `A004:578`) trong khi ADM-005 In Review (`DOC00:36`).
3. **Điều kiện bật trừ điểm** rải ở 3 nơi (A003:297 · A005:234, :476 · A004:621) không có nơi sở hữu duy nhất (Q-01).
4. **"Chưa trừ điểm của khách" trước ADM-006 (A005:478) vs 4 tiêu chí nghiệm thu kiểm số điểm bị trừ** (A005:386-390) — AC07–AC11 chỉ kiểm được sau khi ADM-006 bật (Q-01).

## 9. Giả định minh bạch đề xuất (GA-01…GA-13 Hồng duyệt 12/12; GA-14, GA-15, GA-16 Hồng duyệt 2026-12-12)

Mỗi case dùng giả định ghi câu điều kiện ở cột Note. **GA không thay quyết định của BA** — chỉ để Phase 3 viết được; BA / Dev chốt khác thì đổi Expected nhóm tương ứng.

- **GA-01 (Q-01):** Viết case trừ điểm (AC07, AC08, AC09, AC11, QT03 bài đăng / báo giá, post-condition A005:88) **đúng chữ mục 11**, giả định môi trường test có cơ chế trừ điểm đọc cấu hình (ADM-006 hoặc bản dev tương đương) và QA xem được số dư + lịch sử điểm "Dùng Goni" của workspace test. **Bất biến assert:** điểm trừ = số kết quả × số điểm **lưu lúc bắt đầu tạo**; kết quả tạo trước lưu **không** đổi / không bù / không hoàn; số dư không đổi khi chỉ đổi cấu hình. Nếu môi trường chưa có → case đánh **Block (không Fail / NA)**, Note "KHÔNG tính phủ cho tới khi ADM-006 bật" (loop 1: Note case ghi "Blocked" / "phủ có điều kiện GA-01" = cùng nghĩa với "KHÔNG tính phủ cho tới khi ADM-006 bật": tính vào phủ thiết kế, chưa tính phủ thực thi / sign-off cho tới khi có ADM-006 + C7 và case Pass). Điều kiện bật trừ gồm cả điểm gói > 0 và điểm tác vụ đã chỉnh (X-03) — chỉ ghi nhận.
- **GA-02 (Q-02):** Dev **seed** giá mỗi điểm = **200 ₫** (khớp AC02) và có trạng thái **"chưa có giá"**; không giả định có màn cấu hình giá; case AC31 dùng thao tác đổi giá của Dev (seed lại) khi trang đang mở. Giá lẻ / giá 0 → ĐO & GHI (Q-09). Mặc định nhánh "chưa có giá" (AC03) kiểm trước khi seed.
- **GA-03 (Q-03):** Giới hạn lưu = **2.147.483.647** theo đề xuất CH-ADM-031 (⏳ chưa chốt, cùng hệ ADM); biên **2.147.483.647** (lưu được) / **2.147.483.648** (NL05). AC15 100000 **lưu được** (assert). Số sát trần: hiển thị cột quy đổi **ĐO & GHI**. Case ghi "theo đề xuất ⏳"; Dev chốt khác → đổi Expected biên.
- **GA-04 (Q-04):** Gõ bằng bàn phím: ô **chỉ nhận chữ số**; **dán** chuỗi có dấu trừ / dấu chấm → **giữ nguyên chuỗi dán và báo "Số điểm không hợp lệ. Vui lòng nhập số nguyên từ 0." khi bấm Lưu** (theo chữ AC13, NL04 ở bước 5); mọi lỗi (NL03–05) assert **khi bấm Lưu**; thời điểm hiện lỗi sớm hơn (rời ô / đang gõ) → ĐO & GHI. Dán "1.000", số 0 đầu, khoảng trắng, nhiều dòng → **ĐO & GHI**, không Pass / Fail. Không dòng nào lưu khi có ≥ 1 lỗi (QT11).
- **GA-05 (Q-05):** "Người khác đã lưu" = **một lần lưu thành công bất kỳ** (khác tab / trình duyệt / người, kể cả cùng email) sau lúc trang mở; sau TB-01, bấm Lưu lại (chưa Tải lại) → **vẫn TB-01, không lưu**; **Huỷ thay đổi** sau TB-01 → ĐO & GHI (số lúc mở trang hay số mới); **Lưu đôi (AC30):** assert đúng **1 lần lưu + 1 dòng nhật ký**, TB-01 giả → ghi finding (Medium) chứ không đổi Expected; TB-01 không tự tắt (assert sau 30 giây còn).
- **GA-06 (Q-06):** Ma trận vai trò R0–R5 (§5). Assert: R0 / R5 không mục, mở đường dẫn → "Không có quyền truy cập"; R1 → ô khoá, không nút, dòng "Bạn chỉ có quyền xem cấu hình này.", vẫn thấy quy đổi + Cập nhật lần cuối; R2 → sửa / lưu; **R3 (chỉ Cấu hình, không Xem)** → ĐO & GHI (QT08 cấm; nếu Vai trò cho gán thì finding); **R4** (quyền cũ) → không vào được trang mới (QT08). Gỡ quyền Cấu hình giữa chừng (AC23): assert TB-03 + chỉ xem + số không đổi; **mất quyền Xem giữa chừng** → ĐO & GHI. Kiểm quyền ở API: **chỉ khi Dev cấp endpoint**, nếu không ghi nhận "không black-box được" và dựa vào AC23 (gỡ quyền sau khi mở trang). Dev gán 2 quyền mới cho vai trò test trước.
- **GA-07 (Q-09):** Quy đổi dùng giá **200 ₫ (số nguyên)** nên không có làm tròn; số tiền hiển thị đúng mẫu "≈ N ₫" dấu chấm nghìn, 0 → "Miễn phí"; giá lẻ / giá 0 / ô trống khi gõ → **ĐO & GHI**; số tiền lớn: assert không cắt cụt chữ số, bố cục không vỡ (nếu vỡ → finding).
- **GA-08 (Q-10):** Sau lưu assert "Cập nhật lần cuối" **khớp mẫu** `HH:mm dd/MM/yyyy` (A005:100) + **email của người vừa lưu**, giờ ≈ giờ lưu (±1 phút, múi giờ hiển thị chung của Admin); **trước lần lưu đầu** → ĐO & GHI nội dung dòng.
- **GA-09 (Q-11):** Assert: bấm mục khác ở thanh bên → hộp thoại (AC17); **Esc = Ở lại** (A005:130); đóng tab / F5 → hộp thoại **của trình duyệt** (chữ không assert, AC18). Back / đổi URL / logo / breadcrumb / Đăng xuất → **ĐO & GHI** (khuyến nghị cùng hộp thoại); bấm nền ngoài / nút X → ĐO & GHI; sửa rồi gõ lại đúng số đã lưu → assert "Đã sửa" mất, nút tắt, rời trang không hỏi (suy từ A005:102, :331).
- **GA-10 (Q-12):** Assert nhật ký: **1 dòng** hành động "Sửa Điểm GOni theo tác vụ", người = email, thời gian ≈, bảng Thay đổi **đúng các tác vụ đổi** theo mẫu "<Tác vụ> — a → b" (AC10); tác vụ không đổi không có dòng; Đối tượng và định dạng số nghìn → **ĐO & GHI**; NL01 / NL08 "nhật ký từ chối": assert **nếu xem được** ở Nhật ký (kiểm quyền người xem), nếu không ghi nhận; NL02 / NL07 "nhật ký lỗi hệ thống" = **không black-box**, không tính phủ.
- **GA-11 (Q-14):** "Đang tạo dở" = yêu cầu đã được dịch vụ nhận **trước** thời điểm lưu; **cả lần tạo (vd 4 ảnh) theo số lúc bắt đầu lần tạo**; kiểm cần Dev giữ / làm chậm tác vụ tạo ảnh; nếu không có → case **Block**, ghi nhận rủi ro; kiểm đối chiếu qua lịch sử điểm (GA-01).
- **GA-12 (Q-20):** Trình duyệt **Chrome ổn định mới nhất** (chính) + 1 trình duyệt thứ hai cho smoke (Firefox hoặc Safari); a11y = checklist cơ bản (§3.1) **không có chuẩn nghiệm thu chính thức** → finding mức Low / Medium, không chặn; hiệu năng "tức thì" không ngưỡng → perf-smoke **ĐO & GHI** (thời gian mở / lưu), không Pass / Fail; **automation regression** chỉ đánh dấu candidate (chưa cấu hình automation).
- **GA-13 (Q-21):** AC29 chạy **đầu tiên, một lần** trên môi trường sạch (Dev reset); sau khi đã lưu 1 lần không kiểm lại; mọi case sửa chạy sau AC29; nếu không có môi trường sạch → AC29 **Block**.

### GA mới (GA-14, GA-15 từ Phase 3; GA-16 từ loop 1) — Hồng duyệt 2026-12-12

Cả ba là **quy ước thực thi** (không đổi kỳ vọng). **Quyết định Hồng 2026-12-12: duyệt cả ba** → case nhóm A phụ thuộc vẫn phủ có điều kiện, Note ghi "phủ có điều kiện (GA-nn đã duyệt 12/12)"; mã tạm → chính thức: `wiki/qa/test-cases/_parts-ADM-005/ID-MAP.md`.

- **GA-14** (mới từ Phase 3; mã tạm GA-P5-01; quy ước thực thi): Cửa sổ quan sát "không nhận chuông / thông báo đẩy" = **10 phút** sau lần lưu cuối + mở lại danh sách chuông để kiểm mục mới (spec không nêu khung thời gian — A005:233, :366, :418). **Case:** [CHTV_306], [CHTV_307], [CHTV_308], [CHTV_365] bước 7 (A, phủ có điều kiện), [CHTV_317] (B). **Trạng thái:** **đã duyệt (Hồng 2026-12-12)**.
- **GA-15** (mới từ Phase 3; mã tạm GA-P6-01; từ Q-35; quy ước thực thi): Chấp nhận giao dịch "Dùng Goni" ghi riêng mỗi kết quả **hoặc** gộp theo ngày; khi gộp, assert bằng số dư trước / sau + tổng "Dùng Goni" của đúng loại tác vụ tăng đúng số kỳ vọng; nhãn tác vụ vẫn phải có (A004:394). **Case:** [CHTV_248], [CHTV_281], [CHTV_282], [CHTV_283], [CHTV_286], [CHTV_287], [CHTV_288], [CHTV_289], [CHTV_290], [CHTV_291], [CHTV_293], [CHTV_294], [CHTV_295], [CHTV_296], [CHTV_297], [CHTV_298], [CHTV_299], [CHTV_300], [CHTV_303], [CHTV_305], [CHTV_310], [CHTV_358], [CHTV_360], [CHTV_365] (A, 24 case, phủ có điều kiện), [CHTV_368] (B). **Trạng thái:** **đã duyệt (Hồng 2026-12-12)**.
- **GA-16** (mới từ loop 1 sau review 89 — REVIEW-ADM-005 MF-2; từ Q-34; quy ước thực thi): Case đổi quyền ở Vai trò quản trị rồi kiểm giao diện người đang đăng nhập: Tải lại trang (F5) trước; chưa thấy quyền mới → đăng xuất, đăng nhập lại rồi mở lại trang; ghi vào Evidence bước nào thấy quyền mới. Kỳ vọng nghiệp vụ giữ nguyên chữ spec; thời điểm hiệu lực thật ĐO & GHI ở [CHTV_258] (A005:157-158, :355-356, :449). **Case:** [CHTV_237], [CHTV_242], [CHTV_243] (A, phủ có điều kiện; không AC nào chỉ phủ nhờ GA-16), [CHTV_258] (B). **Trạng thái:** **đã duyệt (Hồng 2026-12-12)**.

## 10. Rủi ro

| # | Rủi ro | Mức | Giảm |
|---|---|---|---|
| RK-1 | Cấu hình sai áp dụng ngay → trừ sai tiền khách, **không hoàn** (QT05) — không có xác nhận khi Lưu (Q-17) | Critical (data-integrity) | Case biên + nguyên tử + nhật ký Trước · Sau; ghi nhận Q-17 |
| RK-2 | Hai người lưu → đè số (QT09) / TB-01 giả khi Lưu đôi | High | AC19–AC20, AC30, GA-05 |
| RK-3 | Thiếu quyền vẫn lưu được qua đường không qua UI (A005:358) | High (security) | GA-06, AC23; xin endpoint Dev |
| RK-4 | Quyền mới không gán đúng vai trò (A005:449) → không ai vào hoặc quá nhiều người vào | High | R3, ma trận R0–R5 |
| RK-5 | ADM-006 / ADM-007 chưa viết → AC07–AC11, AC27, AC31 không chạy được; nghiệm thu "đủ" nhưng E2E trống | High (phạm vi) | GA-01, GA-02; nêu rõ trong exit-criteria |
| RK-6 | Mâu thuẫn nhập liệu (Q-04) → khác nhau giữa FE và BE | Medium | GA-04, ĐO & GHI |
| RK-7 | Trần số điểm chưa chốt (Q-03) → lỗi tràn khi quy đổi / lưu | Medium | GA-03 |
| RK-8 | Spec đổi (In Review; hộp thoại rời trang là đề xuất BA; không thiết kế) | Medium | Note "theo đề xuất BA" ở case QT12 |

## 11. Viết được ngay (không chờ BA)

Hầu hết nhóm: hiển thị 4 dòng / đơn vị / thứ tự; Đã sửa + nút bật / tắt; lưu thành công không toast; lỗi ô trống / âm / thập phân / lớn (theo GA-03, GA-04); Huỷ thay đổi; hộp thoại rời trang + Ở lại / Bỏ thay đổi; TB-01 / TB-02 / TB-03 (chữ nguyên văn); chỉ xem / không quyền; Nhật ký Trước · Sau; Lưu nguyên tử; Lưu đôi. **Chờ Q (có điều kiện GA):** quy đổi tiền (Q-02), trừ điểm / E2E (Q-01, Q-14), biên trần (Q-03), nhập dán (Q-04), cùng sửa chi tiết (Q-05), quyền chi tiết (Q-06).

### 11.1 Ước lượng và gợi ý chia part cho writer

31 AC + 12 QT + 8 NL + 3 toast + vế không AC (§2.3), biên số điểm, ma trận quyền, cùng sửa, E2E chờ ADM-006, a11y, exploratory → ước **≈ 190–230 case** (tiền lệ: NR-DOI-TEN-NHANH 231 case; feature 1 trang nhưng nhiều biên + hard gate). Vượt ~150 → **nên chia 4 part** (mỗi part ≤ ~60 case, một writer / part, gộp sau):

| Part | Nội dung | Phủ | Ước |
|---|---|---|---|
| P1 | Hiển thị + quy đổi tiền + dữ liệu ban đầu: 4 dòng, đơn vị, thứ tự, không có nút thêm / bỏ, "Cập nhật lần cuối", quy đổi (có giá / chưa có giá / 0 → Miễn phí / đổi giá khi mở), dữ liệu ban đầu | AC01–AC04, AC29, AC31; QT01, QT04, QT07; NL02 (tải lỗi) | 40–50 |
| P2 | Sửa và lưu + validation + nguyên tử + Nhật ký: "Đã sửa", nút bật / tắt, Lưu không toast, biên số điểm, lỗi trống / âm / thập phân / lớn / dán, 1 dòng sai → không lưu, nhật ký Trước · Sau, Lưu đôi | AC05, AC06, AC10, AC12–AC15, AC30; QT02, QT10, QT11; NL03–NL05, NL07 | 55–65 |
| P3 | Huỷ / rời trang + cùng sửa + toast lỗi: Huỷ thay đổi, hộp thoại, Esc, đóng tab / F5, Back…, 2 người lưu, TB-01 / TB-02, Tải lại, mất mạng | AC16–AC20, AC25, AC26, AC28; QT09, QT12; NL06, NL07 | 50–60 |
| P4 | Phân quyền + áp dụng / trừ điểm (E2E chờ ADM-006) + xuyên nhóm: ma trận R0–R5, mất quyền giữa chừng, phạm vi toàn hệ thống, không thông báo khách, trừ điểm (AC07–AC09, AC11), regression R1–R8, a11y, exploratory, perf-smoke | AC07–AC09, AC11, AC21–AC24, AC27; QT03, QT05, QT06, QT08; NL01, NL08 | 50–60 |

Cấm writer nạp rule mobile / case cũ có payload (tránh 403); mã case `CHTV_001…` (khoảng theo part, tạm; đánh lại khi gộp); nguồn trích tiền tố `A005:`. Q mới phát sinh ở Phase 3 dùng mã tạm `Q-P<n>-nn` rồi đổi theo bảng gộp.

## 12. Kết quả intake (output block)

```yaml
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực
featureId: "ADM-005"
caseCode: "CHTV"
lane: high-risk
flags: [data-integrity, security-test, cross-service-e2e, regression-scope, flaky-risk]
hardGatesTriggered: [data-integrity, security-test, cross-service-e2e]   # cross-service-e2e: phần E2E phụ thuộc ADM-006/007 chưa có spec — Hồng quyết giữ hay hạ về flag; lane vẫn high-risk (5 flag >= 4)
testDepth: "Happy/Edge/Error đủ QT01..QT12 + NL01..NL08 + AC01..AC31 + vế không AC (§2.3) + biên số điểm + quy đổi tiền + nguyên tử/cùng sửa + ma trận quyền R0..R5 + áp dụng ngay/không bù (E2E chờ ADM-006) + exploratory + a11y + automation regression (chưa cấu hình → chỉ candidate; Phase 4/5 bỏ qua)"
recommendedTestTypes: [acceptance, system, e2e, security-test, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-test-case-writing, qa-e2e-playwright, qa-defect, qa-exit-criteria]
optionalSkills: [qa-api-test]   # chỉ khi Dev cấp endpoint kiểm quyền/lưu (Q-06, Q-22)
excludedSkills: [qa-testcase-mobile]   # danh sách cấm của phiên; feature là web
traceAxes: "QT01..QT12 + NL01..NL08 + TB-01..03 (trục chính) · AC01..AC31 (đánh số theo thứ tự mục 11) -> QT/NL (§2.2)"
sources:
  acSource: "tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 005 - Cấu hình điểm GOni theo tác vụ - thanhnt - 12-12-2026.md"
  related: ["docs/00..08 (DOC01:101,132-137; DOC02:37-38; DOC04:14-15; DOC05:18,20,36; DOC06:82-94; DOC07:13; DOC08:16,48,51,74-84)", "Nguồn/…Trả lời câu hỏi Cấu hình điểm theo tác vụ…", "ADM-003 (276, 297, 508-510, 553), ADM-004 (394, 578-579, 592-593, 621)", "GONI US3 (14, 74, 142, 153), US4 (74-76, 125-126, 140, 146-147, 168), EPIC-SĐT US7 (58-63, 67) / US8", "wiki/qa/intake/INTAKE-GONI-US4.md (143, 583)"]
  unverifiable: ["Figma / wireframe (chưa có)", "bản dev đang chạy (trang Trừ tài nguyên)", "ADM-006 trừ điểm (chưa có spec)", "ADM-007 giá mỗi điểm (chưa có spec)", "giới hạn hệ thống lưu được (Q-03)", "mã lỗi kỹ thuật (CH-CHUNG-002, N/A theo chủ đích)"]
platforms: ["Web máy tính — Chrome ổn định mới nhất (chính) + 1 trình duyệt thứ hai (smoke)"]
testAccountsMatrix: "R0 không quyền mới · R1 chỉ Xem · R2 Xem + Cấu hình · R3 chỉ Cấu hình (không Xem) · R4 quyền cấu hình hệ thống cũ · R5 không vai trò quản trị · A/B cùng sửa · khách thử có số dư ≥ 100 · môi trường sạch (AC29, một lần)"
devDependencies: ["seed giá mỗi điểm 200 ₫ + trạng thái chưa có giá (GA-02)", "gán 2 quyền mới cho vai trò test", "cơ chế trừ điểm + xem số dư/lịch sử điểm của workspace test (GA-01)", "giữ/làm chậm tác vụ tạo ảnh (GA-11)", "môi trường sạch/reset (GA-13)", "endpoint kiểm quyền/lưu (nếu có)", "xác nhận giới hạn lưu được (Q-03)"]
pmBaDependencies: ["trừ điểm thực tế + điều kiện bật trừ (Q-01)", "nơi đặt giá mỗi điểm (Q-02)", "giới hạn lưu được (Q-03)", "nhập liệu: lọc vs báo lỗi (Q-04)", "cùng sửa chi tiết (Q-05)", "quyền: tổ hợp / mặc định / mất Xem (Q-06)", "điểm × lịch Goni + hạn mức song song (Q-07)", "phiếu hỏi dev cho ADM-005 (Q-22)"]
discrepancies: 4   # §8 "Mâu thuẫn spec gửi BA": nhập liệu · tham chiếu ADM-007 / 'chưa có spec' lỗi thời · điều kiện bật trừ rải 3 nơi · 'chưa trừ' vs AC07–AC11
clearPoints: 24   # Đ-01..Đ-24 (xem bảng dưới)
questions:
  total: 40   # 22 gốc (Q-01…Q-22) + 18 mới từ Phase 3 (Q-23…Q-40, §8)
  important: [Q-01, Q-02, Q-03, Q-04, Q-05, Q-06, Q-07, Q-14]   # 8 trọng yếu (Q-07 chéo — không chặn ADM-005, chuyển BA)
  blockingGroup: [Q-04, Q-05, Q-06]   # đều mở khoá bằng GA-04..GA-06
  blockingExecution: [Q-01, Q-02, Q-14, Q-18, Q-21]
  partial: [Q-03, Q-09, Q-10, Q-11, Q-12]
  nonBlocking: [Q-07, Q-08, Q-13, Q-15, Q-16, Q-17, Q-19, Q-20, Q-22]
  blockingWholeFeature: []
assumptions: [GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-07, GA-08, GA-09, GA-10, GA-11, GA-12, GA-13, GA-14, GA-15, GA-16]   # GA-01…13 Hồng duyệt 12/12; GA-14, GA-15 (Phase 3), GA-16 (loop 1) đã duyệt (Hồng 2026-12-12) — quy ước thực thi
crossImpact: "ADM-003 276/297/508 · ADM-004 394/578/621 · ADM-006/007 backlog · GONI US3/US4 (không có 'điểm', chỉ hạn mức) — wiki/qa/test-cases/GONI-US3.md, GONI-US4.md: 0 dòng nhắc điểm GOni -> chưa case nào bị đổi; xem lại GNDL AC30/31/43/48/49 khi ADM-006 có spec"
estimate: "Thực tế 272 case (187 A / 85 B), chia 6 part theo TP-ADM-005 1.3 (P1 42 · P2 51 · P3 52 · P4 51 · P5 37 · P6 39). Ước ban đầu: 190–230 case; chia 4 part: P1 hiển thị+quy đổi 40–50 · P2 sửa/lưu/validation/nhật ký 55–65 · P3 huỷ/rời trang/cùng sửa/toast 50–60 · P4 phân quyền+trừ điểm E2E+xuyên nhóm 50–60"
reason: "Cấu hình số điểm mỗi tác vụ Goni quyết định tiền khách trả, áp dụng ngay và không hoàn → data-integrity; thêm 2 quyền mới + bắt buộc chặn lưu thiếu quyền → security-test; nghiệm thu chính xuyên Admin → trừ điểm Goni (ADM-006) → app khách / giá (ADM-007) → Nhật ký → cross-service-e2e (phần E2E chờ ADM-006/007); thêm regression-scope và flaky-risk (cùng sửa, Lưu đôi, đang tạo dở) → 5 flag, 3 hard gate, lane high-risk."
nextAction:
  - "Parent áp quyết định thường trực của Hồng (nếu còn hiệu lực) → qa-test-planner (Phase 2) với intake này; plan nêu rõ ma trận R0–R5, dữ liệu số điểm + seed giá, GA-01..GA-13, bất biến GA-01 (không bù / không hoàn) và GA-05 (không đè), yêu cầu Dev §6, chia 4 part. Nếu không còn → DỪNG, hỏi Hồng xác nhận scope + 3 hard gate (nhất là cross-service-e2e)."
  - "Gửi BA/PM: Q-01 (ADM-006), Q-02 (ADM-007), Q-03 (trần), Q-04 (nhập liệu), Q-05 (cùng sửa), Q-06 (quyền), Q-07 (điểm × lịch Goni / hạn mức song song), Q-14; gửi riêng 4 mâu thuẫn spec; đề nghị tạo phiếu hỏi dev cho ADM-005 (Q-22)."
  - "Báo chủ run ADM-003 / ADM-004: X-02, X-03, X-04, X-05 (tham chiếu 'ADM-005 chưa có spec' lỗi thời; điều kiện bật trừ; nhãn tác vụ ở lịch sử điểm). Báo chủ run GONI: X-09…X-15 (Q-07). KHÔNG sửa file feature khác trong run này."
```

### Bảng Đ-nn — điểm đã rõ (spec chốt, không cần hỏi)

| Đ | Nội dung | Nguồn |
|---|---|---|
| Đ-01 | Danh sách **cố định 4 tác vụ**, thứ tự hiển thị Chat · Bài đăng · Báo giá · Ảnh; đơn vị "mỗi câu trả lời / mỗi bài / mỗi báo giá / mỗi ảnh"; không thêm / bỏ / đổi tên; nhãn dùng của spec (Q-19 chỉ ghi nhận) | A005:223, :267-276, :317, :381 |
| Đ-02 | Số điểm: **bắt buộc**, số nguyên ≥ 0, **0 = miễn phí**, **không trần nghiệp vụ** (100000 lưu được); chỉ từ chối số vượt giới hạn lưu được | A005:224, :261, :396 |
| Đ-03 | Số tiền quy đổi = số điểm × giá mỗi điểm, **không lưu**, tính động; làm tròn tới đồng, dấu chấm nghìn "≈ 2.000 ₫"; 0 → "Miễn phí" | A005:226, :262, :320, :379 |
| Đ-04 | Chưa có giá → **ẩn cột quy đổi**, đầu trang: "Chưa có giá mỗi điểm GOni. Số tiền quy đổi sẽ hiện khi có giá ở Điểm GOni mua lẻ."; vẫn sửa / lưu bình thường | A005:115-118, :380 |
| Đ-05 | Sửa số điểm → tiền đổi **ngay khi gõ**; dòng có số khác số đã lưu có nhãn "Đã sửa"; **Huỷ thay đổi** và **Lưu** bật; không thay đổi → hai nút tắt | A005:101-102, :331, :384 |
| Đ-06 | Lưu: kiểm **cả 4 dòng**, lưu **cùng một lần**; 1 dòng sai → **không dòng nào lưu** (kể cả dòng vừa sửa đúng) | A005:104-105, :243, :363, :393 |
| Đ-07 | Lưu thành công: "Đã sửa" mất; "Cập nhật lần cuối" đổi sang giờ vừa lưu + email người lưu; nút tắt; **không toast**; khách không nhận thông báo | A005:106-107, :340, :385, :416 |
| Đ-08 | Chữ lỗi tại chỗ nguyên văn: "Số điểm không được để trống." · "Số điểm không hợp lệ. Vui lòng nhập số nguyên từ 0." · "Số điểm vượt giới hạn hệ thống. Vui lòng nhập số nhỏ hơn." | A005:143, :146, :149, :208-210 |
| Đ-09 | **Áp dụng ngay** cho kết quả tạo sau lúc lưu; đang tạo dở tính theo số lúc bắt đầu; **không trừ bù, không hoàn**; lịch sử đã trừ **lưu cứng** | A005:232, :283, :365, :386-388 |
| Đ-10 | Trừ **theo từng kết quả** (4 ảnh = 4 × số điểm Ảnh; 1 câu Chat = đúng số điểm Chat); kết quả lỗi không trừ (ADM-006) | A005:225, :274 |
| Đ-11 | Đổi số điểm **không** gửi chuông / push cho khách; không có thông báo đẩy nào ở trang này | A005:233, :366, :371, :418; `DOC07:13` |
| Đ-12 | Giá trị ban đầu khi phát hành: cả 4 tác vụ = **1**; Nhật ký chưa có dòng nào của trang | A005:234, :422, :477 |
| Đ-13 | **Hai quyền mới** (nhóm "Gói và thanh toán"): Xem điểm GOni theo tác vụ; Cấu hình điểm GOni (kèm Xem); không dùng chung quyền cấu hình hệ thống khác | A005:240, :449 |
| Đ-14 | Không quyền Xem: mục ẩn ở thanh bên; mở đường dẫn → trang "Không có quyền truy cập" (+ nhật ký truy cập bị từ chối) | A005:136-138, :206, :355, :408 |
| Đ-15 | Có Xem, không Cấu hình: ô khoá, không nút Huỷ / Lưu, dòng "Bạn chỉ có quyền xem cấu hình này." dưới mô tả đầu trang; vẫn thấy quy đổi + Cập nhật lần cuối | A005:111-114, :188, :356, :409 |
| Đ-16 | Mất quyền Cấu hình khi đang sửa → Lưu → **TB-03** "Không thực hiện được thao tác · Không có quyền thực hiện. Vui lòng liên hệ quản trị viên." (tự tắt 8 giây); trang chuyển chỉ xem với số đang áp dụng | A005:157-159, :213, :349, :410 |
| Đ-17 | Cùng sửa: lưu chỉ thành công nếu chưa ai lưu từ lúc trang mở; người lưu sau → **TB-01** "Không lưu được cấu hình · Cấu hình đã được người khác thay đổi. Vui lòng tải lại." (Cảnh báo, nút **Tải lại**, **không tự tắt**), số đang sửa **giữ trên trang**, không lưu gì; **Tải lại** → số mới, bỏ số đang sửa | A005:151-153, :241, :347, :404-405 |
| Đ-18 | Mất mạng / lỗi hệ thống khi Lưu → **TB-02** "Không lưu được cấu hình · Lỗi hệ thống. Vui lòng thử lại sau." (Lỗi, 8 giây); số đang sửa giữ; số đang áp dụng không đổi | A005:154-156, :212, :348, :417 |
| Đ-19 | Không tải được cấu hình → "Không tải được cấu hình điểm GOni." + **Thử lại** (quay lại bước 2) | A005:139-141, :207, :323, :419 |
| Đ-20 | **Huỷ thay đổi**: mọi ô về số đã lưu, **không hỏi lại**; "Đã sửa" và lỗi tại chỗ mất; nút tắt; không toast | A005:119-122, :399 |
| Đ-21 | Rời trang khi còn thay đổi (bấm mục khác ở thanh bên): hộp thoại **"Bỏ thay đổi chưa lưu?"**, nội dung "Số điểm bạn vừa sửa chưa được lưu.", nút **Ở lại** / **Bỏ thay đổi**; Bỏ → rời trang không lưu; **Ở lại hoặc Esc** → đóng hộp thoại, giữ số đang sửa; đóng tab / tải lại → hộp thoại của trình duyệt | A005:123-132, :198, :400-401 |
| Đ-22 | Nhật ký: mỗi lần lưu **1 dòng** "Sửa Điểm GOni theo tác vụ"; bảng Thay đổi chỉ gồm tác vụ **đổi**, mẫu "Ảnh — 10 → 15"; tác vụ không đổi không ghi; Trước / Sau lưu cứng | A005:242, :284, :389 |
| Đ-23 | Phạm vi: cấu hình **toàn hệ thống** áp như nhau cho mọi workspace; tài khoản không có vai trò quản trị không xem / sửa; ẩn nút chỉ để tiện, hệ thống vẫn tự chặn | A005:358, :413; `DOC01:132-133` |
| Đ-24 | Ngoài phạm vi (không viết case): giá mỗi điểm (ADM-007), trừ điểm / chặn khi hết / bảng điểm ở trang Goni (ADM-006), thêm loại tác vụ, số điểm khác nhau theo gói, hẹn ngày áp dụng; **mục 14 không còn câu hỏi nghiệp vụ mở** | A005:434-438, :456 |

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-12-12 | QA (qa-intake-classifier) | Tạo intake từ ADM-005 v1.0 (In Review: 12 Quy tắc, 8 Ngoại lệ, 3 toast, 31 tiêu chí nghiệm thu) + docs/00–08 + Nguồn/ + rà chéo ADM-003 / ADM-004 / ADM-006 / ADM-007 / GONI US3-US4 / EPIC-SĐT US7-US8 (chỉ phần điểm / hạn mức). Lane high-risk (5 flag; 3 hard gate: data-integrity, security-test, cross-service-e2e), 24 Đ, 22 Q (8 trọng yếu), 13 GA, 4 mâu thuẫn spec. Ước 190–230 case, đề xuất 4 part. Lệch brief: mục 14 không còn câu hỏi (A005:456), 31 tiêu chí (không 33). |
| 2026-12-12 | QA (qa-test-case-writer, gộp Phase 3) | Thêm Q-23…Q-40 (§8, mới từ Phase 3; gộp Q-P2-03 + Q-P3-01 → Q-30, Q-P5-01 + Q-P6-03 → Q-35; Q-38 là mâu thuẫn spec A005:234 ↔ :225) và GA-14, GA-15 (§9, quy ước thực thi, chờ duyệt). Không sửa phần khác. |
| 2026-12-12 | QA (qa-test-case-writer, loop 1 sau review 89) | §9: thêm **GA-16** (Q-34, quy ước thực thi, chờ duyệt) + câu tương đương GA-01 ("Blocked / phủ có điều kiện" = "KHÔNG tính phủ cho tới khi ADM-006 bật"); GA-14 thêm [CHTV_365], GA-15 + Q-35 cập nhật 24 case nhóm A; Q-30 thêm [CHTV_143]; Q-34 trỏ GA-16. YAML §12: `questions.total` 40, `assumptions` thêm GA-14 / 15 / 16, `estimate` = 272 case / 6 part. |
| 2026-12-12 | QA (qa-test-case-writer) | Ghi nhận quyết định Hồng 2026-12-12: **đã duyệt** GA-14, GA-15, GA-16 (quy ước thực thi — không đổi kỳ vọng; case nhóm A vẫn phủ có điều kiện). Sửa tiêu đề §9, tiêu đề + đoạn dẫn mục GA mới, dòng **Trạng thái** của GA-14 / 15 / 16, Q-34 (GA-16 đã duyệt), chú thích YAML `assumptions`. |
