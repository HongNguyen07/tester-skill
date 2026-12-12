---
featureId: ADM-003
caseCode: DGGD
citePrefix: "A003:"
title: "[ADM-003] Điểm GOni của gói dịch vụ (Gopany Admin web + trang chọn gói app.gopany.com/plan)"
sourceDoc: "tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 003 - Điểm GOni của gói dịch vụ - thanhnt - 12-12-2026.md (v1.2, Status 'Chờ dev', 559 dòng; 16 Quy tắc, 11 Ngoại lệ, 4 TB, 1 thông báo đẩy PU-01, 39 tiêu chí nghiệm thu dạng checkbox ở mục 11 (A003:443-499), mục 14 'không còn câu hỏi nghiệp vụ mở'; mục 8D / 9 = N/A)"
supportingDocs: "docs/01, 05 (RB04), 07 (PU-01), 08 (CH-ADM-016…034) · Nguồn/: Trả lời câu hỏi Điểm GOni, Kiểm chứng Điểm GOni trên app và admin, Phiếu hỏi dev ADM-002 và ADM-003 / ADM-002 đến ADM-004"
uiReference: "KHÔNG có file thiết kế (A003:34, :355-359 'Chưa có'); form / danh sách / chi tiết lấy theo bản dev Gopany Admin; thẻ gói app lấy theo app.gopany.com/plan ngày 12/12/2026 (Nguồn/Kiểm chứng:7). Có mô tả chữ 'Màn hình:' trong từng bước + chữ nguyên văn lỗi / toast / hộp thoại."
createdBy: QA
createdAt: 2026-12-12
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30, shift-left) nếu còn hiệu lực -> tiếp Phase 2–3
lane: high-risk
---

# INTAKE — ADM-003 Điểm GOni của gói dịch vụ

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case. Brief chung: `wiki/qa/features/ADM/_brief-orchestrator.md`.
> **Quy ước trích dẫn:** `A003:<dòng>` = file đặc tả ADM-003 (v1.2). `A004:` / `A002:` / `A005:` = đặc tả cùng thư mục `dac-ta/ADM/`. `DOCnn:<dòng>` = `docs/nn-*.md` (`DOC05` ma trận ràng buộc, `DOC07` ma trận thông báo, `DOC08` sổ câu hỏi). `NGUON-TL:` = `Nguồn/… Trả lời câu hỏi Điểm GOni`, `NGUON-KC:` = `Nguồn/… Kiểm chứng Điểm GOni trên app và admin`, `NGUON-PHD:` = `Nguồn/… Phiếu hỏi dev - ADM-002 và ADM-003`. `US3:` / `US4:` = `tailieu/[GONI] US3…` / `US4…`; `US7:` / `US8:` = story EPIC-SĐT trong `tailieu/Signup] … ChatGoni-export.markdown/`. `GNDL:` = `wiki/qa/test-cases/GONI-US4.md`.
> **Mã nhãn AC (QA tự đặt):** spec mục 11 chỉ có checkbox không số → QA đánh nhãn theo nhóm để truy vết: `TG1-4` (Tạo gói, `A003:443-446`) · `DL1-4` (Dữ liệu, `:449-452`) · `SD1-10` (Sửa điểm, `:455-464`) · `NK1` (Nhật ký, `:467`) · `TC1-4` (Trang chọn gói, `:470-473`) · `PQ1-2` (Phân quyền, `:476-477`) · `PV1` (Phạm vi dữ liệu, `:480`) · `TB1-10` (Thông báo, `:483-492`) · `DB1` (Dữ liệu ban đầu, `:495`) · `EC1-2` (Edge, `:498-499`) = **39 AC** (đếm lại trên file; đề bài ghi "~41"). Nhãn chỉ để đọc nhanh — **writer dùng `A003:<dòng>` làm chuẩn trích nguồn**; đừng nhầm nhãn AC `TBn` với toast `TB-0n`.
> **Quy tắc đọc đã áp (brief §3):** chỉ phần hiện hành (chữ thường và phần mới); phần bị gạch bỏ trong spec (Quy tắc 03 "không tự nhân", Quy tắc 05 "cộng dồn qua các lần mua", Quy tắc 06 "mỗi lượt 1 điểm / ADM-004 sở hữu", Quy tắc 07 "đúng Điểm GOni mới", Quy tắc 13 bản cũ) = đã bỏ, **không viết case**. Thân spec **không còn dấu chờ dev** (chỉ còn 4 câu kỹ thuật Mở ở `DOC08:48-51` → CH-ADM-031…034, xử lý bằng "theo đề xuất" + Q). Mục 8D / 9 N/A → không có contract API; mã lỗi kỹ thuật (CH-CHUNG-002) chưa chốt → cột Error Code để trống. Thành công **không toast** (PC-SP-01; bản dev hiện còn toast → kỳ vọng đúng spec là không có).
> **Quy ước project (như các intake trước):** không FEAT spine, không `.project-config.yml` → config inline; automation chưa cấu hình → Phase 4/5 bỏ qua, chỉ design; không `qa-testcase-mobile`; XSS / injection mô tả bằng lời; không bịa mã lỗi BE.
> **Về ký hiệu "Đ-nn":** theo đề bài run này, **Đ-nn = điểm đã rõ** (spec / Nguồn nói rõ, viết case được ngay, không hỏi lại). Khác `INTAKE-GONI-US4` (Đ = điểm vênh). Chỗ spec vênh nhau ghi ở §5 "Mâu thuẫn / vênh gửi BA" và gắn Q.

## 1. Nguồn và AC-source (B1)

- **AC-source = có, dùng được → KHÔNG `blocked-no-ac`.** Mục 11 `A003:443-499` có 39 tiêu chí nghiệm thu đo được (số liệu cụ thể, chữ lỗi nguyên văn) + mục 6 Quy tắc 01-16 (`:260-298`) + mục 5 Ngoại lệ 01-11 (`:244-256`) + mục 10I PU-01 (`:420-436`) + Luồng chính / phụ có "Màn hình:" (`:98-238`).
- **Tình trạng spec:** v1.2, Status "Chờ dev", Dev assignee "Chưa giao" (`:27,31`); thuần nghiệp vụ (CH-CHUNG-003); **không có file thiết kế** (`:34`, `:355-359`, `:559`); mục 14 "không còn câu hỏi nghiệp vụ mở" (`:533`). Còn 4 câu kỹ thuật dev **Mở**: CH-ADM-031 (giới hạn lưu 32 bit đề xuất 2.147.483.647), CH-ADM-032 (API / xác nhận 409), CH-ADM-033 (đặt lại 1 giao dịch + chuông / đẩy chạy nền), CH-ADM-034 (app đọc gói cùng nguồn với admin) (`DOC08:48-51`, `NGUON-PHD:15-18`).
- **Đọc được đủ:** spec (lần đầu bị cắt 3 dòng dài `:14`, `:40`, `:289` — đã đọc lại phần cần: `:14` changelog v1.1, `:40` tổng quan, `:289` ghi chú "Quy tắc 07 và Quy tắc 05 căng nhau"; riêng `:14` và `:275` chỉ đọc được phần đầu dòng), docs 05 / 07 / 08, 3 file Nguồn liên quan, ADM-004 (phần dẫn ADM-003), GONI US3 / US4 / US7 / US8 (phần hạn mức). **Không đọc được / không có:** file thiết kế; bản dev đang chạy (chỉ có kết quả quan sát `NGUON-KC`); mô hình dữ liệu (8D N/A); dữ liệu số dư DN thật. Ghi chú kỹ thuật: tên file spec có dấu tiếng Việt không mở được bằng đường dẫn trực tiếp ở phiên này (lệch chuẩn Unicode), phải đọc qua tìm kiếm nội dung — số dòng `:nnn` vẫn đúng theo file.
- **Quy tắc / vế không có AC riêng (→ nhóm A theo brief §4, Expected khẳng định đúng chữ spec, Trace ghi "Quy tắc nn"):** Quy tắc 04 (mọi loại gói — chỉ TC4 phủ Tùy chỉnh), Quy tắc 09 (định nghĩa "đang dùng gói" — SD7, SD8 phủ gián tiếp), Quy tắc 10 (atomic — SD9 chỉ phủ lỗi giữa chừng; EC1 / EC2 phủ nhấp đúp / 356 DN), Quy tắc 11 vế "Sửa Gói dịch vụ" / dòng gói nguồn, Quy tắc 14 vế "Danh sách dòng phụ", Quy tắc 16 vế "ô chặn ký tự" (DL2 phủ một phần), **PU-01 vế "Hết hiệu lực khi…"** (`:434`), **Ngoại lệ 01** (Huỷ / Esc / ×), **Ngoại lệ 11** (lỗi tải app `:256`), **Ngoại lệ 02 phía sửa / đặt lại** (AC TB2 `:484` chỉ phủ phía Tạo gói), **Ngoại lệ 07 phía tạo** (AC chỉ có lỗi giữa chừng phía đặt lại — SD9), **Ngoại lệ 08 phía tạo** (5b; PQ2 chỉ phủ phía xác nhận), **Ngoại lệ 10** (chỉ TB3 `:485`), quy tắc "gói Ngừng bán vẫn áp Quy tắc 07" (`:304`), "xoá gói bị chặn khi còn DN dùng" (`:330`).

## 2. Trục truy vết

### 2.1 Quy tắc (trục chính) — 16

| QT | Nội dung rút gọn | Dòng | AC / Ngoại lệ phủ | Ghi chú |
|---|---|---|---|---|
| 01 | Điểm GOni / người dùng bắt buộc mọi gói, số nguyên ≥ 0, không trần nghiệp vụ | `:266` | TG1, DL1-4; NL03, 04 | DL3 theo đề xuất CH-ADM-031 |
| 02 | Điểm = 0: mua gói không được cộng; DN số dư 0 không dùng được Goni | `:267` | TG2 (một phần) | vế "không dùng được Goni" thuộc ADM-006 (ngoài phạm vi) |
| 03 | Điểm = trọn một kỳ và mỗi người dùng; workspace nhận Điểm × số người dùng; không tự nhân / chia | `:268` | TC1, TC4 | phần "workspace nhận…" thuộc ADM-004 |
| 04 | Mọi loại gói (Miễn phí, Cơ bản, Mở rộng, Tùy chỉnh) là số cố định | `:269` | TC4 (Tùy chỉnh) | **không AC riêng** cho Miễn phí / Cơ bản |
| 05 | (6B) cấp điểm khi mua — thuộc ADM-004 | `:275` | — | tham chiếu, KHÔNG case |
| 06 | (6B) trừ điểm theo tác vụ — thuộc ADM-005 / ADM-006; hạn mức phiên 5 giờ giữ nguyên, chạy song song | `:276` | — | tham chiếu, KHÔNG case (xem §8) |
| 07 | Sửa điểm gói có ≥ 1 DN dùng: số dư theo gói mọi DN đang dùng bị **thay** = Điểm mới × số người dùng đã mua; hạn giữ; điểm mua lẻ không đổi (RB04) | `:282` | SD3-SD7, SD10 | lõi data-integrity |
| 08 | Chỉ đặt lại khi điểm thật sự đổi; sửa trường khác / lưu đúng số cũ: không hộp thoại, không đụng số dư | `:283` | SD1, SD2 | |
| 09 | "DN đang dùng gói" = gói hiện tại là gói này + còn hạn (không giới hạn luôn còn hạn); danh sách lấy lại lúc bấm xác nhận, số trên hộp thoại là số lúc mở | `:284` | SD7, SD8 | định nghĩa; vế "số lúc mở / lúc xác nhận" chỉ SD8 phủ |
| 10 | Lưu gói + đặt lại mọi DN cùng thành công hoặc cùng không | `:285` | SD9, EC1, EC2 | SD9 cần fault-injection |
| 11 | Nhật ký: "Tạo / Sửa Gói dịch vụ" (điểm trước / sau) + mỗi DN 1 dòng "Đặt lại điểm GOni" (số dư trước / sau, "Gói dịch vụ #<mã>", người, thời gian) | `:286` | TG4, NK1 | quan hệ với "giao dịch điểm" ADM-004 → Q-04 |
| 12 | Chủ mỗi DN số dư đổi nhận chuông + đẩy PU-01; trước = sau thì không gửi | `:287` | TB4-TB10, PV1 | |
| 13 | Trang chọn gói: dòng ĐẦU "<số> điểm GOni / người dùng" + dòng phụ Tổng cho gói nhiều người; 0 điểm ẩn; hiện ngay sau khi lưu | `:295` | TG3, TC1-TC4 | "ngay" ↔ mục 15 "1 phút" → Q-09 |
| 14 | Admin: Điểm GOni hiện ở thẻ Lưới, dòng Danh sách, cột Bảng, nhóm Giới hạn chi tiết, form | `:296` | TG1, TG2 | Danh sách không AC |
| 15 | Phát hành: 8 gói có sẵn = 0; chỉ bật trừ điểm (ADM-006) sau khi mọi gói Đang bán > 0 | `:297` | DB1 | vế "bật trừ" thuộc ADM-006 |
| 16 | Không trần nghiệp vụ; chỉ từ chối số vượt giới hạn lưu; ô chặn ký tự không phải chữ số | `:298` | DL2-DL4 | CH-ADM-031 (Mở) |

### 2.2 Ngoại lệ 01-11 và toast

| NL | Tại bước | Chữ nguyên văn / hành vi | AC | Dòng |
|---|---|---|---|---|
| 01 | 3a · 1a3a | Huỷ / Esc / × → đóng, không lưu, không hỏi lại | — (không AC) | `:246`, `:159-161`, `:135-137` |
| 02 | 3b · 1a5a3a · 1a5c | Mất kết nối → TB-01; hộp thoại giữ dữ liệu | TB2 (phía tạo) | `:247`, `:162-164`, `:144-146`, `:150-151` |
| 03 | 4a · 1a4a | "Điểm GOni không được để trống." | DL1 | `:248` |
| 04 | 4b · 1a4a | "Điểm GOni không hợp lệ. Vui lòng nhập số nguyên từ 0." | DL2 | `:249` |
| 05 | 4c · 1a4a | "Điểm GOni vượt giới hạn hệ thống. Vui lòng nhập số nhỏ hơn." | DL3 | `:250` |
| 06 | 4d · 1a4a | Trường khác sai theo quy tắc form hiện có (4 câu ở `:175`) | — | `:251` |
| 07 | 5a · 1a5a3a · 1a5c | Lỗi hệ thống → TB-02; gói + số dư không đổi | SD9 (phía đặt lại) | `:252` |
| 08 | 5b · 1a5d | Mất quyền khi hộp thoại mở → TB-03; mọi hộp thoại đóng | PQ2 (phía xác nhận) | `:253`, `:153-155` |
| 09 | 1a5a2a | Huỷ / Esc hộp thoại xác nhận → quay lại hộp thoại sửa, giữ dữ liệu | SD6 (Huỷ; Esc không có AC) | `:254`, `:141-143` |
| 10 | 1a5b | Gói bị xoá khi đang sửa → TB-04; hộp thoại + chi tiết đóng; danh sách tải lại | TB3 | `:255`, `:147-149` |
| 11 | 1b1a | App không tải được gói: "Không tải được danh sách gói." + **Thử lại** | — (không AC) | `:256`, `:156-158` |

Toast `TB-01…TB-04` (mức Lỗi, tự tắt 8 giây): `:394-397`.

### 2.3 AC → Quy tắc (39 AC)

| Nhãn | Dòng | Kịch bản rút gọn | QT / NL | Ghi chú |
|---|---|---|---|---|
| TG1 | `:443` | Tạo gói "Cơ bản" 1000 → thẻ "1.000 điểm GOni / người", cột Bảng "1.000", chi tiết "1.000 điểm / người / kỳ"; mở lại sửa thấy 1.000 | QT01, 13, 14 | |
| TG2 | `:444` | Tạo gói 0 → lưu được; thẻ admin "0 điểm GOni"; app không có dòng điểm | QT02, 13, 14 | |
| TG3 | `:445` | Tạo gói Đang bán 1.000 → /plan (đúng kỳ) thấy dòng đầu ngay | QT13 | CH-ADM-034, Q-09 |
| TG4 | `:446` | Nhật ký "Tạo Gói dịch vụ", bảng Thay đổi có Điểm GOni ở cột Sau | QT11 | |
| DL1 | `:449` | Trống → "Điểm GOni không được để trống.", không lưu | QT01; NL03 | |
| DL2 | `:450` | Ô không nhận "-" và "."; dán "-5" / "1.5" → "…không hợp lệ…" | QT01, 16; NL04 | **vênh**: "ô không nhận" ↔ "dán → báo lỗi" → Q-20 |
| DL3 | `:451` | Nhập 2147483648 (đề xuất) → "…vượt giới hạn hệ thống…" | QT16; NL05 | CH-ADM-031 (Mở) |
| DL4 | `:452` | Nhập 100000000 → lưu được; app "100.000.000 điểm GOni / người dùng" | QT01, 16, 13 | |
| SD1 | `:455` | Gói 0 DN, sửa 1.000→2.000: lưu ngay, không hộp thoại, không dòng "Đặt lại điểm GOni" | QT08 | |
| SD2 | `:456` | Gói 5 DN, chỉ sửa Tên: lưu ngay, không hộp thoại, số dư không đổi | QT08 | |
| SD3 | `:457` | Gói 5 DN, sửa 1.000→2.000: hộp thoại "Cập nhật điểm GOni cho 5 doanh nghiệp?" | QT07, 09 | chữ ở `:121` |
| SD4 | `:458` | Xác nhận: A (3 người, còn 700) = 6.000; B (1 người, còn 300) = 2.000; hạn không đổi; dòng phụ "Đã đặt lại số dư cho 5 doanh nghiệp lúc …" | QT07 | **vênh ví dụ `:223`** → Q-19 |
| SD5 | `:459` | Sửa 1.000→500: A = 1.500, B = 500; mua lẻ không đổi | QT07 | |
| SD6 | `:460` | Huỷ hộp thoại xác nhận: hộp thoại sửa vẫn mở với 2.000; gói vẫn 1.000; số dư không đổi | NL09 | |
| SD7 | `:461` | C đổi sang gói khác, D gói hết hạn: không đổi | QT09 | |
| SD8 | `:462` | E mua gói trong lúc hộp thoại xác nhận mở: sau xác nhận E = 2.000; nhật ký 6 DN | QT09 | Q-06 |
| SD9 | `:463` | Lỗi hệ thống ở DN thứ 3: TB-02; gói vẫn 1.000; cả 5 DN giữ số dư cũ | QT10; NL07 | cần fault-injection → Q-08 |
| SD10 | `:464` | Gói có DN dùng: không có cách nào đổi điểm mà bỏ qua hộp thoại | QT07; 10H | cần API / Dev → Q-07 |
| NK1 | `:467` | 1 dòng "Sửa Gói dịch vụ" (1.000→2.000) + 5 dòng "Đặt lại điểm GOni" (trước / sau từng DN, "Gói dịch vụ #<mã>") | QT11 | Q-04 |
| TC1 | `:470` | Mở rộng tháng 1.000 / năm 12.000 (3 người): Hàng tháng "1.000 …" + "Tổng 3.000 điểm dùng chung"; Hàng năm "12.000 …" + "Tổng 36.000 …" | QT03, 13 | |
| TC2 | `:471` | Dòng điểm là dòng đầu, trước "3 người dùng" | QT13 | |
| TC3 | `:472` | Gói Ngừng bán có điểm → không hiện trên trang chọn gói | QT13; `:304` | |
| TC4 | `:473` | Tùy chỉnh 5.000/người: "5.000 …"; đổi số người dùng 4→6: "Tổng 20.000"→"Tổng 30.000"; đổi dung lượng không đổi điểm | QT03, 04, 13 | |
| PQ1 | `:476` | Vai trò không có "Quản lý gói dịch vụ": không mở màn, không tạo / sửa, không đặt lại | 10E | |
| PQ2 | `:477` | Gỡ quyền khi hộp thoại xác nhận mở, bấm xác nhận → TB-03, không đổi gì | NL08 | |
| PV1 | `:480` | Đặt lại chỉ chạm DN dùng đúng gói; chủ DN chỉ nhận PU-01 của DN mình | QT09, 12 | |
| TB1 | `:483` | Mọi lần lưu thành công: không toast | PC-SP-01; 10D | |
| TB2 | `:484` | Ngắt mạng → Tạo gói: TB-01 "Không lưu được gói · Không thể kết nối. Vui lòng thử lại.", 8 giây, dữ liệu còn | NL02 | |
| TB3 | `:485` | Gói bị xoá khi sửa → TB-04, danh sách tải lại | NL10 | |
| TB4 | `:486` | Chủ A không mở app: đẩy "Điểm GOni đã được cập nhật" · "Số dư điểm GOni của ‹A› hiện là 2.000 điểm." + 1 mục chuông; bấm → /goni | QT12; PU-01 | Q-03, Q-14 |
| TB5 | `:487` | Chủ A đang mở app: chỉ chuông, không đẩy; âm chuông theo cấu hình | PU-01 | |
| TB6 | `:488` | Chủ A đã tắt đẩy loại này: chỉ chuông | PU-01 | |
| TB7 | `:489` | Chủ A chưa cấp quyền thông báo trình duyệt / thiết bị: chỉ chuông | PU-01 | |
| TB8 | `:490` | DN số dư trước đúng 2.000 → không PU-01 | QT12 | |
| TB9 | `:491` | Hai lần đặt lại trong 5 phút (2.000 rồi 3.000): chủ thấy 1 đẩy "… hiện là 3.000 điểm." | PU-01 (Gộp) | Q-13 |
| TB10 | `:492` | Đặt lại lúc 23:00 → đẩy gửi ngay | PU-01 | |
| DB1 | `:495` | Sau phát hành: 8 gói = 0; /plan không có dòng điểm; số dư DN không bị đặt lại khi chạy migration | QT15 | |
| EC1 | `:498` | Bấm "Cập nhật cho N doanh nghiệp" 2 lần liên tiếp: 1 lần đặt lại, 1 bộ nhật ký | QT10 | |
| EC2 | `:499` | Sửa điểm gói Free (356 DN): xong trong thời gian mục 15; không nửa vời | QT10; mục 15 | Q-21 |

**Độ phủ Quy tắc ← AC:** QT01 (DL1-4, TG1) · QT02 (TG2) · QT03 (TC1, TC4) · QT04 (TC4 — thiếu) · QT07 (SD3-SD7, SD10) · QT08 (SD1, SD2) · QT09 (SD7, SD8) · QT10 (SD9, EC1, EC2) · QT11 (TG4, NK1) · QT12 (TB4-TB10, PV1) · QT13 (TG3, TC1-TC4) · QT14 (TG1, TG2 — Danh sách thiếu) · QT15 (DB1) · QT16 (DL2-DL4). **Không AC:** QT05, QT06 (6B, ngoài phạm vi viết case).

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `data-integrity` | **Có — HARD GATE** | Khớp đúng rubric "số dư": sửa điểm gói **ghi đè số dư điểm của mọi DN đang dùng gói** bằng Điểm × số người dùng, cả tăng lẫn giảm, bất kể đã dùng (`A003:282`, `:223`, `:329`) — **không hoàn tác, số cũ chỉ còn trong Nhật ký** (`:329`, `:514`); bắt buộc cùng thành công / cùng không (`:285`, SD9); công thức nhân (tràn số → Q-02); phạm vi "đang dùng gói" (`:284`); không đụng điểm mua lẻ; không đặt lại khi chỉ sửa trường khác (`:283`); nhấp đúp = 1 lần (EC1); gói Free 356 DN (EC2). RB04 (`DOC05:30`) |
| `security-test` | **Có (flag; không châm hard gate)** | Quyền "Quản lý gói dịch vụ" và hệ thống tự kiểm quyền ở mọi thao tác ghi kể cả đặt lại (`:406`, PQ1-PQ2); mất quyền giữa chừng (NL08); không bypass hộp thoại xác nhận (SD10). Spec **không đổi permission / auth** (dùng quyền hiện có `:403`) → không châm gate theo nghĩa chặt (`RISK_LANES:180`); nếu Hồng đọc rộng (đặt lại số dư hàng loạt chỉ qua quyền này) thì nâng thành gate |
| `regression-scope` | **Có** | Đụng luồng đã ship: màn Gói dịch vụ (tạo / sửa / xoá / danh sách / chi tiết), trang chọn gói app.gopany.com/plan, chuông + thông báo đẩy, nhật ký hoạt động, Tổng quan › Phân bố gói (`NGUON-KC:12`); chặn xoá gói khi còn DN dùng (`:330`) |
| `cross-service-e2e` | **Có — đề xuất HARD GATE** | Luồng xuyên: Gopany Admin (admin-api) → số dư DN (ADM-004) → trang chọn gói app (crm-api, nguồn dữ liệu chưa xác nhận CH-ADM-034) → chuông + thông báo đẩy → trang /goni (`:333`, `:526-527`, `NGUON-PHD:18`). Nghiệm thu chính là E2E admin→app→thông báo (TG3, TB4-TB7). Không có contract API (8D / 9 N/A). Hồng quyết giữ gate hay hạ về flag (không đổi lane) |
| `multi-tenant-isolation` | **Có — HARD GATE (diễn giải)** | Spec tự có mục "Phạm vi dữ liệu (thay cho Multi-tenant Isolation)" (`:479-480`): đặt lại **chỉ** chạm DN dùng đúng gói; chủ DN **chỉ** nhận PU-01 của DN mình; DN đã đổi gói / hết hạn không đổi (SD7). Cô lập DN là điều kiện đúng-sai của feature |
| `flaky-risk` | **Có** | Async: chuông / đẩy chạy sau khi lưu (`:544`, CH-ADM-033), gộp thông báo trong 5 phút (`:431`), "thấy số mới trong vòng 1 phút" (`:543`), thời gian đặt lại vài giây (`:543`), race: DN mua / hết hạn trong lúc hộp thoại mở (SD8), nhấp đúp (EC1), 2 admin cùng sửa (Q-06), quyền thông báo trình duyệt (TB7) |
| `no-ac-source` | Không | §1 |

Số flag (ngoài `no-ac-source`): **6** (`data-integrity`, `security-test`, `regression-scope`, `cross-service-e2e`, `multi-tenant-isolation`, `flaky-risk`) → **≥ 4 → lane high-risk, không phụ thuộc hard gate**. Hard gate đề xuất: **3** (`data-integrity` theo nghĩa chặt; `cross-service-e2e` và `multi-tenant-isolation` theo diễn giải — ghi rõ ở bảng). **Ghi chú trung thực:** đọc chặt rubric thì chỉ `data-integrity` là gate rõ ràng; lane vẫn high-risk vì ≥ 4 flag. **Cần Hồng xác nhận:** (a) giữ 3 gate hay hạ 2 gate diễn giải về flag; (b) `security-test` có nâng thành gate không.

**Gate high-risk:** parent áp quyết định thường trực của Hồng (2026-10-30, shift-left) nếu còn hiệu lực → tiếp Phase 2–3, case chờ Q ghi `Chờ Q-nn`, Q chặn rộng → GA; nếu không → DỪNG hỏi scope trước khi qa-test-planner.

**Test depth:** Happy / Edge / Error đủ 14 Quy tắc hiện hành + 39 AC + vế không AC (§1) + 11 Ngoại lệ + PU-01 (**viết đủ nhiều trạng thái**: đang xem / không xem / tắt / chưa cấp quyền / trùng số dư / gộp 5 phút / chủ nhiều DN) + **data-integrity** (công thức × số người dùng, tăng / giảm / bằng, atomic, phạm vi DN, không hộp thoại bypass, race) + **E2E admin → app → thông báo** + **phân quyền + cô lập DN** + regression màn Gói dịch vụ / trang chọn gói + a11y (admin form / hộp thoại xác nhận / thẻ app) + exploratory + perf-smoke (đặt lại 356 DN; số mới ≤ 1 phút) + automation regression: **chưa cấu hình → chỉ đánh dấu candidate** (GA-13).

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | 39 AC + Ngoại lệ + PU-01 |
| `system` | Stateful: hộp thoại sửa → xác nhận → lưu; gói × DN × số người dùng × số dư | Decision table (điểm đổi? × có DN dùng? → hộp thoại / không; DN: gói này còn hạn / hết hạn / gói khác / mua giữa chừng); biên: Điểm 0 / 1 / 2.147.483.647 / 2.147.483.648 / 100.000.000; số người dùng 1 / 3 / nhiều; tăng / giảm / bằng; Hàng tháng / Hàng năm; 0 / 1 / 5 / 356 DN |
| `e2e` | Admin web ↔ app web ↔ chuông + đẩy ↔ /goni | Lưu gói → /plan (≤ 1 phút) → đặt lại → số dư → chuông + đẩy → bấm → /goni; hộp thoại ↔ dữ liệu thật |
| `security-test` (black-box, trong `system`) | Flag security | Vai trò thiếu quyền (UI); gỡ quyền giữa chừng; DN A không nhận thông báo DN B; (API / bypass xác nhận chỉ khi Dev cấp contract — Q-07) |
| `regression` | `regression-scope` + high-risk | R1-R6 (§11) |
| `exploratory` | high-risk + `flaky-risk` | 2 admin cùng sửa; sửa điểm + đổi trạng thái / kỳ cùng lúc; DN mua gói đúng lúc xác nhận; nhấp đúp / F5 giữa chừng; ngắt mạng sau khi xác nhận; dán chuỗi lạ vào ô điểm; 2 lần đặt lại sát nhau |
| `a11y` | UI mới, high-risk có UI | Ô Điểm GOni có nhãn + lỗi gắn với ô; hộp thoại xác nhận focus / Esc / nút đỏ không chỉ dựa màu; dòng "Tổng …" trên thẻ app; toast đọc được; bàn phím |
| `perf-smoke` | async + hàng loạt | **ĐO & GHI** (GA-13): đặt lại 356 DN (Free) "vài giây"; /plan thấy số mới ≤ 1 phút; chuông / đẩy độ trễ |

### 3.2 Skill downstream nên load

`qa-test-design` (decision table điểm × DN, boundary, equivalence) · `qa-test-types` · `qa-test-data` (seed DN × gói × số người dùng, số dư, mua lẻ, khoản chờ; tài khoản chủ DN; 2 vai trò) · `qa-test-case-writing` (template, Trace theo Quy tắc / AC) · `qa-defect` · `qa-exit-criteria`. Tuỳ chọn: `qa-e2e-playwright` (web — chỉ dùng cho thiết kế a11y axe / E2E; **automation chưa cấu hình → không viết code**) · `qa-api-test` **chỉ khi** Dev cấp contract (bypass xác nhận, mã lỗi — Q-07). **Không** `qa-testcase-mobile`.

## 4. Điểm đã rõ (Đ-nn) — viết case được ngay, không hỏi lại

| # | Điểm đã rõ | Nguồn |
|---|---|---|
| Đ-01 | Điểm GOni / người dùng: bắt buộc mọi gói, số nguyên ≥ 0, không trần nghiệp vụ; chỉ từ chối số vượt giới hạn lưu (số cụ thể theo đề xuất, CH-ADM-031 còn Mở) | `A003:266`, `:298`; `NGUON-TL:11,14` |
| Đ-02 | 0 điểm: mua không được cộng; thẻ admin hiện "0 điểm GOni"; app **không** có dòng điểm | `A003:267`, `:368`, `:444`; `NGUON-TL:15` |
| Đ-03 | Điểm là của **trọn một kỳ** và **mỗi người dùng**; gói tháng và gói năm là 2 gói với 2 số riêng (1.000 / 12.000), không nhân hay chia theo tháng | `A003:268`, `:235`, `:470`; `NGUON-TL:14`; `DOC08:61,65` |
| Đ-04 | Áp dụng mọi loại gói; Tùy chỉnh là số cố định như gói khác (khách chưa tự chọn điểm) | `A003:269`, `:238` |
| Đ-05 | Chỉ đặt lại khi **Điểm thật sự đổi** và gói có ≥ 1 DN dùng; sửa trường khác / lưu đúng số cũ / 0 DN → lưu ngay, không hộp thoại, không đụng số dư, không dòng "Đặt lại điểm GOni" | `A003:283`, `:115`, `:212`, `:455-456` |
| Đ-06 | Đặt lại = **thay** số dư theo gói = Điểm mới × số người dùng DN đã mua, cả tăng lẫn giảm, bất kể đã dùng; hạn dùng giữ nguyên (hết kỳ hiện tại); điểm mua lẻ không đổi. Ví dụ: A (3 người, còn 700): 1.000→2.000 = 6.000; 1.000→500 = 1.500; B (1 người, còn 300) = 2.000 / 500 | `A003:282`, `:223`, `:458-459`; `NGUON-TL:13` |
| Đ-07 | "DN đang dùng gói" = gói hiện tại là gói này + còn hạn (không giới hạn thời gian luôn còn hạn); DN đã đổi gói / gói hết hạn không gia hạn → số dư không đổi; danh sách lấy lại **lúc bấm xác nhận**, số trên hộp thoại là số lúc mở; DN mua trong lúc hộp thoại mở vẫn được xử lý | `A003:284`, `:225`, `:213`, `:461-462` |
| Đ-08 | Lưu gói + đặt lại mọi DN **cùng thành công hoặc cùng không**; lỗi giữa chừng → TB-02, gói và số dư mọi DN giữ nguyên; không lưu gói trước rồi đặt lại bước riêng | `A003:285`, `:412`, `:463`, `:252` |
| Đ-09 | Hộp thoại xác nhận (khi đổi điểm + ≥ 1 DN): tiêu đề "Cập nhật điểm GOni cho N doanh nghiệp?", nội dung nguyên văn (đặt lại theo X điểm / người dùng; "Thao tác không hoàn tác được."), nút **Huỷ** và **Cập nhật cho N doanh nghiệp** (đỏ); Huỷ / Esc → quay lại hộp thoại sửa giữ dữ liệu; không có đường nào đổi điểm mà bỏ qua xác nhận | `A003:121`, `:141-143`, `:254`, `:387`, `:411`, `:460`, `:464` |
| Đ-10 | Hộp thoại sửa: dưới ô điểm "Gói đang có N doanh nghiệp dùng. Đổi số điểm sẽ đặt lại số dư điểm GOni của các doanh nghiệp này." / 0 DN: "Chưa có doanh nghiệp nào dùng gói."; ghi chú đầu hộp thêm câu "Đổi Điểm GOni sẽ đặt lại số dư điểm của doanh nghiệp đang dùng gói."; hộp thoại tạo có dòng phụ "Điểm cho mỗi người dùng trong cả kỳ. Mua gói được cộng Điểm GOni × số người dùng, dùng chung cả workspace, hết hạn cùng gói." | `A003:112`, `:378-380`, `:100` |
| Đ-11 | Nhật ký hoạt động: "Tạo Gói dịch vụ" / "Sửa Gói dịch vụ" có Điểm trước / sau; mỗi DN đặt lại 1 dòng "Đặt lại điểm GOni" (số dư trước, số dư sau, nguồn "Gói dịch vụ #<mã>", người thực hiện, thời gian); dòng còn sau khi gói bị xoá | `A003:286`, `:331`, `:467`, `:446` |
| Đ-12 | PU-01 "Điểm GOni đã được cập nhật": gửi chủ từng DN có số dư đổi; **trước = sau thì không gửi**; đang xem app: chuông, không đẩy; không xem: đẩy + chuông; nội dung "Số dư điểm GOni của ‹Tên DN› hiện là ‹số điểm› điểm."; gộp trong 5 phút (giữ bản mới nhất); bấm mở /goni (app đang mở thì chuyển về trang Goni, không mở thêm cửa sổ); tắt được đẩy, chuông còn; gửi ngay cả ngoài giờ (23:00); âm chuông theo cấu hình sẵn có | `A003:287`, `:424-436`, `:486-492`; `NGUON-TL:18-22` |
| Đ-13 | Thành công (tạo / sửa / đặt lại) **không hiện toast**; lỗi dùng toast mức Lỗi `TB-01…TB-04` (chữ nguyên văn, 8 giây) | `A003:388-389`, `:394-397`, `:483` |
| Đ-14 | 3 lỗi tại chỗ dưới ô điểm (trống / không hợp lệ / vượt giới hạn) + 4 lỗi trường khác của form (nguyên văn); lỗi → hộp thoại giữ dữ liệu, quay lại bước 3 | `A003:165-176`, `:248-251` |
| Đ-15 | Huỷ / Esc / × hộp thoại tạo hoặc sửa: đóng, không lưu, không hỏi lại; số dư DN giữ nguyên | `A003:135-137`, `:159-161`, `:246` |
| Đ-16 | Hiển thị admin: thẻ Lưới chân thẻ "1.000 điểm GOni" sau người dùng / GB (0 → "0 điểm GOni"); Danh sách dòng phụ "· 1.000 điểm GOni"; cột Bảng "Điểm GOni" sau Dung lượng ("1.000"; 0 hiện "0"); chi tiết nhóm Giới hạn "Điểm GOni / người dùng: 1.000 điểm / người / kỳ" + dòng phụ "Đã đặt lại số dư cho N doanh nghiệp lúc HH:MM dd/MM/yyyy" nếu có; form: 4 ô cùng hàng (Số người dùng · Dung lượng · **Điểm GOni** · Thứ tự hiển thị), ô số nguyên chỉ nhận chữ số, dấu chấm nghìn khi rời ô, gợi ý "VD: 1000" | `A003:296`, `:365-370`, `:376`, `:100` |
| Đ-17 | Trang chọn gói app: chỉ gói **Đang bán** theo kỳ đang chọn (Hàng tháng / Hàng năm); gói > 0 điểm có dòng **đầu tiên** "<số> điểm GOni / người dùng"; gói > 1 người có dòng phụ "Tổng <Điểm × người> điểm dùng chung"; Tùy chỉnh tổng tính lại khi đổi số người dùng; định dạng VN dấu chấm nghìn, không rút gọn ("1K"); đổi dung lượng không đổi điểm; gói Ngừng bán không hiện | `A003:129-130`, `:235-238`, `:295`, `:414`, `:470-473` |
| Đ-18 | Lỗi tải danh sách gói trên app: vùng thẻ hiện "Không tải được danh sách gói." + nút **Thử lại** (Ngoại lệ 11, không AC) | `A003:156-158`, `:256`, `:390` |
| Đ-19 | Phân quyền: chỉ "Quản lý gói dịch vụ" (quyền hiện có, không thêm quyền mới); không có → không mở được màn Gói dịch vụ; gỡ quyền khi hộp thoại mở → TB-03 "Không thực hiện được thao tác · Không có quyền thực hiện. Vui lòng liên hệ quản trị viên.", mọi hộp thoại đóng, không đổi gì; hệ thống tự kiểm quyền ở mọi thao tác ghi; dòng điểm trên /plan không cần quyền | `A003:403-406`, `:153-155`, `:253`, `:396`, `:476-477` |
| Đ-20 | Phạm vi dữ liệu: đặt lại chỉ chạm DN dùng **đúng** gói sửa; chủ DN chỉ nhận PU-01 của DN mình; gói Ngừng bán vẫn áp Quy tắc 07 cho DN đang dùng; xoá gói vẫn bị chặn khi còn DN dùng; không hoàn tác (số cũ chỉ tra ở Nhật ký) | `A003:304`, `:330`, `:329`, `:514`, `:480` |
| Đ-21 | Gói bị xoá khi đang sửa → TB-04 "Không lưu được gói · Gói không còn tồn tại. Vui lòng tải lại danh sách.", hộp thoại + chi tiết đóng, danh sách tải lại | `A003:147-149`, `:255`, `:397`, `:485` |
| Đ-22 | Dữ liệu ban đầu: khi phát hành 8 gói có sẵn = 0; không tạo, không đặt lại số dư DN nào; thứ tự phát hành: trường điểm trước, bật trừ điểm (ADM-006) sau khi mọi gói Đang bán > 0; quay lại bản cũ: ẩn ô + dòng hiển thị, giữ số đã nhập | `A003:297`, `:495`, `:553-557` |
| Đ-23 | Hiệu năng: mỗi lần đặt lại thêm 1 dòng nhật ký / DN; đặt lại vài trăm DN "vài giây", admin không phải chờ lâu; trang chọn gói thấy số mới trong vòng 1 phút; chuông + đẩy gửi sau khi lưu xong; nhấp đúp = 1 lần | `A003:541-545`, `:498-499` |
| Đ-24 | Ngoài phạm vi (KHÔNG viết case): cấp điểm khi mua / gia hạn / mua thêm người / hết hạn / Free 30 ngày / đổi gói tay / điều chỉnh tay (ADM-004); điểm theo tác vụ (ADM-005); trừ điểm / chặn hết điểm / chuông 20% / số dư ở trang Goni (ADM-006); điểm mua lẻ (ADM-007); gói Enterprise; toàn màn ADM-001; **hoàn tác một lần đặt lại** | `A003:507-514` |
| Đ-25 | Căn cứ dev: app.gopany.com/plan hiện chưa có khái niệm điểm; hạn mức ChatGoni theo **tài khoản, không theo gói** (phiên 5 giờ, 30 / 3 câu); quyền `plans.manage`; Phân bố gói đếm DN đang hoạt động (Free 356) | `NGUON-KC:7-13` |
| Đ-26 | Nhật ký là nơi duy nhất còn số dư cũ sau đặt lại; Quy tắc 07 và Quy tắc 05 "căng nhau" được BA **ghi nhận có chủ đích**, lớp giảm thiểu = hộp thoại + nhật ký + thông báo (không phải bug) | `A003:289`, `NGUON-TL:13` |

## 5. Mâu thuẫn / vênh gửi BA (không phải Q thường)

1. **Ví dụ Luồng phụ 02 ↔ AC SD4:** `A003:223` "doanh nghiệp B mua Tùy chỉnh… không thuộc gói này" ↔ `A003:458` "B (gói 1 người, còn 300) còn 2.000" (B thuộc gói sửa). QA dùng AC SD4 làm chuẩn (GA-14); xin BA sửa ví dụ. → Q-19.
2. **DL2 ↔ Quy tắc 16:** `A003:450` "ô không nhận dấu trừ và dấu thập phân; **dán** '-5' / '1.5' → lỗi 'không hợp lệ'" ↔ `A003:298` "ô nhập chặn ký tự không phải chữ số". Nếu ô chặn → dán "-5" thành "5" (không lỗi); nếu giữ chuỗi → báo lỗi. → Q-20.
3. **"Hiện ngay" ↔ "trong vòng 1 phút":** `A003:295`, `:445`, `:116` ("ngay… không cần chờ") ↔ `A003:543` ("thấy số mới trong vòng 1 phút") + `A003:527` "Cần xác nhận" (CH-ADM-034 Mở). → Q-09.
4. **Ghi đè số dư ↔ tách điểm theo gói / mua lẻ / điều chỉnh tay / khoản chờ:** `A003:282` ("số dư theo gói", mua lẻ không đổi) ↔ nội dung PU-01 "Số dư điểm GOni… hiện là ‹số điểm›" (`:430`) không phân loại; ADM-004 có khoản chờ hiệu lực (`A004:317`, `:569`) và điều chỉnh tay (`A004:326`). → Q-03.
5. **Nhật ký hoạt động ↔ "giao dịch điểm" ADM-004:** `A003:286` chỉ nói Nhật ký hoạt động; `DOC05:16` ghi ADM-003 "C (Đặt lại theo gói)" ở hàng "Giao dịch điểm GOni" và `A004:393` có loại giao dịch "Đặt lại theo gói" nguồn "ADM-003 Luồng phụ 02". → Q-04.

## 6. Câu hỏi làm rõ (Q-nn)

Nhãn: **TRỌNG YẾU** = chặn / làm sai kỳ vọng ≥ 1 nhóm AC lớn hoặc chạm data-integrity / cô lập DN (QA tạm bằng GA, case ghi điều kiện); **không trọng yếu** = QA có cách xử lý tạm / ĐO & GHI. Người trả lời ghi cuối tiêu đề.

### Trọng yếu (10)

### Q-01 — "Số người dùng của gói DN đã mua": nguồn dữ liệu, mua thêm / bớt giữa kỳ, số người dùng = 0   [TRỌNG YẾU → GA-01 — BA, Dev]
- **Trích:** `A003:282`, `:123`, `:223`, `:458`, `:236`; `A004:306` (QT02 số người dùng của gói đã mua, "không phải số thành viên"), `:319` (QT10 mua thêm giữa kỳ cộng thêm; bớt người dùng không trừ điểm); `A003:175` (số người dùng ≥ 0).
- **Hỏi:** (a) Công thức đặt lại dùng số người dùng **hiện tại** của DN (sau mua thêm / bớt) hay số lúc mua? DN mua thêm 2 người giữa kỳ rồi admin sửa điểm → số dư = Điểm × (gốc + 2)? (b) Gói có "Số người dùng" cố định (Mở rộng 3) nhưng AC SD4 có DN "gói 1 người" → DN có thể mua số người khác gói mặc định? (c) Gói **Số người dùng = 0** (form cho phép "từ 0") là "không có người" hay "không giới hạn": đặt lại ra 0 điểm hay lỗi? thẻ app có dòng Tổng không?
- **Ảnh hưởng:** SD4, SD5, SD8, TC1, TC4, NK1 ≈ 18-25 case. **QA tạm:** GA-01.

### Q-02 — Tràn số: số dư = Điểm × số người dùng có thể vượt giới hạn lưu; giới hạn "Điểm" 2.147.483.647 chỉ áp cho Điểm / người   [TRỌNG YẾU → GA-02 — Dev, BA]
- **Trích:** `A003:171-172`, `:298`, `:451`; CH-ADM-031 (Mở) (`DOC08:48`, `NGUON-PHD:15`); `A003:282`.
- **Hỏi:** (a) Điểm = 2.147.483.647 × 3 người vượt 32 bit: hệ thống chặn ở đâu (khi nhập Điểm? khi bấm xác nhận?), thông báo gì, gói + số dư có nguyên vẹn (Quy tắc 10) không? (b) Số dư tối đa cho workspace? (c) Giới hạn cuối cùng Dev chốt (kiểu số, tối đa) — nếu không phải 32 bit thì DL3 đổi số.
- **Ảnh hưởng:** DL3, DL4, SD4, EC2 + 4-6 case biên. **QA tạm:** GA-02 (assert theo đề xuất cho nhập; tràn số dư ĐO & GHI + bất biến "không lưu số sai âm thầm").

### Q-03 — Phạm vi ghi đè: điểm mua lẻ, điều chỉnh tay (ADM-004), khoản chờ hiệu lực; "số dư hiện là N" trong PU-01 là số nào; "trước = sau" so sánh số nào   [TRỌNG YẾU → GA-03 — BA]
- **Trích:** `A003:282`, `:224`, `:430`, `:223`; `A004:317` (QT08 gia hạn sớm: khoản chờ), `:326` (QT12 điều chỉnh tay), `:569` (AC khoản chờ không bị đặt lại); `A003:510` (ADM-007 chưa spec).
- **Hỏi:** (a) Đặt lại có xoá phần **admin đã điều chỉnh tay** (cộng / trừ) không (bất kể đã dùng → có)? (b) Khoản chờ hiệu lực của gia hạn sớm: DN này có tính "đang dùng gói" và có nhận PU-01 không? (c) "Số dư" ở PU-01 và điều kiện "trước = sau" là số dư **theo gói** hay **tổng (gồm mua lẻ)**? (d) Bảng Nhật ký "số dư trước / sau" cũng theo gói hay tổng?
- **Ảnh hưởng:** SD4, SD5, TB4, TB8, NK1 + 6-8 case. **QA tạm:** GA-03.

### Q-04 — Nhật ký: chỉ "Nhật ký hoạt động" hay còn ghi "giao dịch điểm" của ADM-004 cho mỗi DN?   [TRỌNG YẾU → GA-04 — BA]
- **Trích:** `A003:286`, `:123`, `:331`; `DOC05:16`, `:36`; `A004:328` (QT14 giao dịch không sửa không xoá), `:393`, `:405`.
- **Hỏi:** (a) Mỗi DN bị đặt lại có **thêm** 1 giao dịch loại "Đặt lại theo gói" (số dư sau, hạn, nguồn "Gói dịch vụ #mã") hiện ở màn DN (ADM-004) ngoài dòng Nhật ký hoạt động? (b) Hai nơi cùng số liệu — nguồn sự thật nào nếu lệch? (c) Case giao dịch điểm thuộc ADM-003 hay ADM-004 (tránh trùng)?
- **Ảnh hưởng:** NK1, SD4 + 4-6 case. **QA tạm:** GA-04.

### Q-05 — Phụ thuộc ADM-004 & môi trường: build test đã có số dư DN chưa; xem số dư DN bằng gì; nhánh "ADM-003 phát hành trước ADM-004"   [TRỌNG YẾU → GA-05 — Dev, PM]
- **Trích:** `A003:555` ("phát hành ADM-003 trước ADM-004 thì hộp thoại xác nhận phải ẩn và không đặt lại gì"), `:522`, `:553`; `A004:622` (cấp số dư hiện có sau khi nhập điểm cho mọi gói Đang bán), `:27`; CH-ADM-056 (API số dư + lịch sử giao dịch, `Nguồn/Phiếu hỏi dev ADM-002 đến ADM-004:24`).
- **Hỏi:** (a) Môi trường QA có ADM-004 (số dư) chưa? (b) Cách xem **số dư DN** trước / sau (màn Khách hàng › Doanh nghiệp quyền "Xem điểm GOni", API, query DB)? (c) Nhánh ADM-003-only: cách bật / test (cờ nào) và kỳ vọng "ẩn hộp thoại, không đặt lại gì"? (d) Seed ≥ 5 DN × số người dùng khác nhau × số dư (700 / 300 …), 1 DN đã đổi gói, 1 hết hạn, chủ DN nhận được thông báo.
- **Ảnh hưởng:** toàn Luồng phụ 02 (SD3-SD10, NK1, TB4-TB10, PV1) ≈ 40-55 case thực thi; thiết kế viết được. **QA tạm:** GA-05.

### Q-06 — Đồng thời: 2 admin cùng sửa điểm một gói; DN mua / hết hạn / đổi gói sau khi hộp thoại mở; sửa điểm lúc job cấp điểm chạy   [TRỌNG YẾU → GA-06 — Dev, BA]
- **Trích:** `A003:284`, `:213`, `:462`, `:498`; `A004:318` (job Free 30 ngày) và CH-ADM-055 (`Nguồn/Phiếu hỏi dev ADM-002 đến ADM-004:23`).
- **Hỏi:** (a) Hai admin cùng sửa 1.000→2.000 và 1.000→3.000: ai thắng, admin còn lại thấy gì (spec chỉ có "gói bị xoá" NL10)? Số dư cuối của mọi DN phải = Điểm gói cuối × số người dùng? (b) Sửa điểm khi DN đang được cấp điểm (mua thanh toán QR vừa xác nhận / job Free): số dư cuối là số nào? (c) Admin B mở hộp thoại, A đã đổi điểm: hộp thoại xác nhận của B có số cũ?
- **Ảnh hưởng:** SD8, EC1 + 6-8 case (exploratory + data-integrity). **QA tạm:** GA-06 (bất biến sau cùng).

### Q-07 — CH-ADM-032 (Mở): xác nhận đặt lại ở tầng API (thiếu cờ xác nhận → 409?) và mã lỗi (CH-CHUNG-002)   [TRỌNG YẾU (security / data-integrity) → GA-07 — Dev]
- **Trích:** `A003:464`, `:411`; `DOC08:49`, `NGUON-PHD:16`; `NGUON-PHD:11` (CH-CHUNG-002 mã HTTP / lỗi chưa xác nhận).
- **Hỏi:** (a) Dev cấp cách gọi trực tiếp (API / công cụ) để QA kiểm SD10 "không cách nào bỏ qua xác nhận"? (b) Gọi sửa điểm trực tiếp không xác nhận trả gì, số dư có đổi không? (c) Mã lỗi / thông báo khi thiếu quyền, gói không tồn tại, dữ liệu sai (để trống cột Error Code tới khi chốt).
- **Ảnh hưởng:** SD10, PQ1-PQ2 (API), NL08, NL10 ≈ 6-8 case. **QA tạm:** GA-07 (kiểm qua UI; API = `Chờ Q-07`).

### Q-08 — CH-ADM-033 (Mở): đặt lại nhiều DN cùng giao dịch, chuông + đẩy chạy nền; lỗi giữa chừng — môi trường giả lập & thông báo   [TRỌNG YẾU → GA-07 — Dev]
- **Trích:** `A003:463`, `:285`, `:544`; `DOC08:50`, `NGUON-PHD:17`.
- **Hỏi:** (a) Cơ chế ép lỗi ở DN thứ k (fault-injection) cho SD9? (b) Lỗi → có gửi chuông / đẩy cho DN đã "xử lý" trước đó? (c) Giao dịch đã commit nhưng gửi chuông / đẩy lỗi (nền): thử lại hay mất? (d) Gói 356 DN: thời gian tối đa chấp nhận (Q-21)?
- **Ảnh hưởng:** SD9, EC2, TB4-TB10 ≈ 8-10 case thực thi. **QA tạm:** GA-07.

### Q-09 — CH-ADM-034 (Mở): app đọc gói cùng nguồn admin? "hiện ngay" hay "trong 1 phút"   [TRỌNG YẾU → GA-08 — Dev, BA]
- **Trích:** `A003:295`, `:445`, `:543`, `:527`, `:116`; `DOC08:51`, `NGUON-PHD:18`.
- **Hỏi:** (a) Cùng nguồn (không cache riêng)? (b) Ngưỡng chấp nhận: ngay (0 giây) hay ≤ 1 phút, có CDN / cache trình duyệt? (c) Hiển thị cho khách đang mở sẵn /plan: cần tải lại?
- **Ảnh hưởng:** TG3, TC1-TC4, DL4 ≈ 8-10 case. **QA tạm:** GA-08.

### Q-10 — "DN đang dùng gói" có gồm DN bị khoá / ngừng hoạt động / chưa có chủ hoạt động?   [TRỌNG YẾU → GA-09 — BA, Dev]
- **Trích:** `A003:284` ("còn hạn" — không nói trạng thái DN); `NGUON-KC:12` (Phân bố gói đếm DN **đang hoạt động**); `A003:112`, `:123`.
- **Hỏi:** (a) Số "N" trên hộp thoại = đếm theo Phân bố gói (DN đang hoạt động)? (b) DN bị khoá / tạm ngưng có bị đặt lại số dư và nhận PU-01 không? (c) Số N ở hộp thoại sửa và nút "Cập nhật cho N" cùng một công thức?
- **Ảnh hưởng:** SD3, SD7, PV1 + 4-6 case. **QA tạm:** GA-09.

### Không trọng yếu (12)

### Q-11 — Biên 2.147.483.647 (hợp lệ?) và hiển thị "2.147.483.647 điểm GOni / người dùng"   [không trọng yếu — Dev; theo đề xuất CH-ADM-031]
- **Trích:** `A003:451`, `:171`. **Hỏi:** đúng bằng giới hạn có lưu được và hiện trên app / admin không? **Ảnh hưởng:** 2-3 case biên. **QA tạm:** GA-02.

### Q-12 — Hiển thị khi Điểm = 0 ngoài thẻ Lưới: Danh sách dòng phụ, chi tiết "0 điểm / người / kỳ", cột Bảng; gói không giới hạn thời gian (Free) có "/ kỳ"?   [không trọng yếu — BA]
- **Trích:** `A003:368-370`, `:365`. **Ảnh hưởng:** 3-4 case. **QA tạm:** GA-11.

### Q-13 — Gộp PU-01: cửa sổ 5 phút tính từ đâu; chuông gộp hay 2 mục; "thời điểm gửi" (đẩy chờ để gộp?); gộp với PU-01 của ADM-004 (điều chỉnh tay)   [không trọng yếu — BA]
- **Trích:** `A003:431`, `:434`, `:491`; `A004:327`, `:511`; `DOC07:19-20`, `:31-32`. **Hỏi:** (a) 2 lần đặt lại trong 5 phút: chuông 1 hay 2 mục? (b) Lần 1 gửi ngay rồi lần 2 thay thế, hay lần 1 chờ? (c) Đặt lại (ADM-003) và điều chỉnh tay (ADM-004) cùng DN trong 5 phút có gộp? **Ảnh hưởng:** TB9 + 3-4 case. **QA tạm:** GA-10.

### Q-14 — Kênh thông báo đẩy và đích: trình duyệt (Web Push) hay app mobile; chủ DN đăng nhập DN khác / chưa đăng nhập khi bấm; chuông ở đâu   [không trọng yếu — BA, Dev]
- **Trích:** `A003:433`, `:489`, `:486-487`. **Hỏi:** (a) Kênh cần phủ; (b) bấm đẩy khi đang ở workspace khác → chuyển DN "đó"? (c) Chủ 2 DN cùng gói nhận 2 thông báo riêng? **Ảnh hưởng:** TB4-TB7 + 5-6 case. **QA tạm:** GA-10.

### Q-15 — Người nhận khi DN không có chủ hoạt động / chủ bị khoá / đã xoá   [không trọng yếu — BA]
- **Trích:** `A003:287`, `:425`. **Ảnh hưởng:** 2-3 case. **QA tạm:** ĐO & GHI.

### Q-16 — Gói không giới hạn thời gian (Free): "hạn giữ nguyên" là hạn chu kỳ 30 ngày của ADM-004; sửa điểm Free đúng lúc job đặt lại 30 ngày   [không trọng yếu — BA, Dev]
- **Trích:** `A003:223`, `:284`; `A004:318`; `A002:355` (QT09 kỳ trống = không giới hạn). **Ảnh hưởng:** 2-3 case. **QA tạm:** ĐO & GHI (gắn Q-06).

### Q-17 — Nhật ký "Yêu cầu ghi bị từ chối" khi mất quyền (NL08) xem ở đâu; vai trò chỉ-xem tồn tại không   [không trọng yếu — BA, Dev]
- **Trích:** `A003:253`, `:403`, `:406`. **Ảnh hưởng:** 2-3 case. **QA tạm:** GA-07.

### Q-18 — Dòng phụ "Đã đặt lại số dư cho N doanh nghiệp lúc HH:MM dd/MM/yyyy": N = số thật (6 ở SD8) hay số lúc mở (5); múi giờ; sửa sau (0 DN, không dòng "Đặt lại") thì dòng cũ còn hay mất   [không trọng yếu — BA]
- **Trích:** `A003:126`, `:316`, `:370`, `:455`, `:462`. **Ảnh hưởng:** 3-4 case. **QA tạm:** GA-11.

### Q-19 — Ví dụ `A003:223` (B mua Tùy chỉnh) vênh `A003:458` (B gói 1 người)   [không trọng yếu — BA]
- Xem §5 điểm 1. **QA tạm:** GA-14.

### Q-20 — Dán "-5" / "1.5" vào ô điểm: ô lọc ký tự hay báo lỗi "không hợp lệ"   [không trọng yếu — BA, FE]
- **Trích:** `A003:450`, `:298`, `:376`. **Ảnh hưởng:** 3-4 case (DL2). **QA tạm:** GA-12 (2 cách đọc).

### Q-21 — Ngưỡng "vài giây" cho đặt lại vài trăm DN (356 DN Free) và dữ liệu 356 DN cho test   [không trọng yếu — Dev]
- **Trích:** `A003:543`, `:499`, `NGUON-KC:12`. **QA tạm:** GA-13 (ĐO & GHI).

### Q-22 — Trình duyệt / kích thước cần phủ (admin desktop; /plan desktop + mobile web?) và mức nghiệm thu a11y; chưa có thiết kế (nút đỏ, màu, khoảng cách)   [không trọng yếu — BA, Design, QA lead]
- **Trích:** `A003:34`, `:355-359`, `:559`, `:121`. **QA tạm:** GA-13, GA-15.

**Tổng:** 22 Q — **10 trọng yếu** (Q-01…Q-10), **12 không trọng yếu** (Q-11…Q-22). Q liên quan 4 câu Dev còn Mở (`DOC08:48-51`): Q-02 / Q-11 (CH-ADM-031), Q-07 (CH-ADM-032), Q-08 (CH-ADM-033), Q-09 (CH-ADM-034). **Không Q nào chặn toàn bộ feature** (có đủ AC); rộng nhất: Q-05 (môi trường / ADM-004) và Q-01 (công thức).

### Q-23…Q-58 — mới từ Phase 3 (test design, gộp 12/12/2026)

Mã tạm của part → mã chính thức: `wiki/qa/test-cases/_parts-ADM-003/ID-MAP.md`. Mức chặn: KHÔNG CHẶN = case assert phần chắc chắn; MỘT PHẦN / TOÀN PHẦN = case ghi `Chờ Q-nn`.

- **Q-23** (mới từ Phase 3; mã tạm Q-P1-01) — Ô Điểm GOni chỉ có khoảng trắng: ô không nhận, coi là trống hay "không hợp lệ"? **Trích:** `A003:166`, `:168`, `:298`. **Case:** [DGGD_046]. **Chặn:** KHÔNG CHẶN.
- **Q-24** (mới từ Phase 3; mã tạm Q-P1-02 + Q-P2-06) — Nhiều trường cùng sai (form tạo / sửa): hiện đồng thời mọi lỗi tại chỗ hay từng lỗi theo thứ tự? **Trích:** `A003:102`, `:138-139`, `:165-176`, `:248-251`. **Case:** [DGGD_036], [DGGD_116]. **Chặn:** MỘT PHẦN (036).
- **Q-25** (mới từ Phase 3; mã tạm Q-P1-03 + Q-P2-03 + Q-P8-01) — Chân thẻ Lưới admin: "1.000 điểm GOni" hay "1.000 điểm GOni / người"? (case assert phần chung "N điểm GOni", hậu tố ghi nhận) **Trích:** `A003:105`, `:443` ↔ `:368`. **Case:** [DGGD_002], [DGGD_107], [DGGD_109], [DGGD_111], [DGGD_496]. **Chặn:** KHÔNG CHẶN.
- **Q-26** (mới từ Phase 3; mã tạm Q-P1-04) — Ô Điểm GOni có giới hạn số chữ số gõ được (maxlength)? Nhập 20 chữ số: cắt bớt hay báo "vượt giới hạn"? **Trích:** `A003:298`, `:376`. **Case:** [DGGD_027]. **Chặn:** KHÔNG CHẶN.
- **Q-27** (mới từ Phase 3; mã tạm Q-P2-01) — Câu nội dung hộp thoại xác nhận chuẩn: "…đặt lại theo X điểm / người dùng…" (`:121`) hay "…đặt thành X điểm…" (`:457`)? Case dùng `:121` **Trích:** `A003:121` ↔ `:457`. **Case:** [DGGD_086], [DGGD_088], [DGGD_089], [DGGD_090], [DGGD_091], [DGGD_094]. **Chặn:** KHÔNG CHẶN (đổi Expected 086, 088–091, 094 nếu BA chọn `:457`).
- **Q-28** (mới từ Phase 3; mã tạm Q-P2-02) — Sửa Tên + Điểm cùng lúc: nội dung hộp thoại xác nhận nêu tên gói cũ hay mới? **Trích:** `A003:115`, `:121`. **Case:** [DGGD_091]. **Chặn:** MỘT PHẦN (091).
- **Q-29** (mới từ Phase 3; mã tạm Q-P2-04) — Câu "Đổi Điểm GOni sẽ đặt lại số dư điểm của doanh nghiệp đang dùng gói." hiện ở hộp thoại Tạo / Sửa / cả hai; ẩn khi gói 0 DN? **Trích:** `A003:380`. **Case:** [DGGD_113]. **Chặn:** KHÔNG CHẶN.
- **Q-30** (mới từ Phase 3; mã tạm Q-P2-05) — NL10 (gói bị xoá khi đang sửa) chỉ xảy ra với gói 0 DN (xoá bị chặn khi còn DN)? Cách / điều kiện xoá gói ở màn Gói dịch vụ (ADM-001 chưa spec) **Trích:** `A003:330` ↔ `:147-149`. **Case:** [DGGD_106]. **Chặn:** KHÔNG CHẶN.
- **Q-31** (mới từ Phase 3; mã tạm Q-P3-01) — Xoá gói còn DN dùng: thông báo chặn hiện gì (chữ, mức, bước nào)? **Trích:** `A003:330`. **Case:** [DGGD_157]. **Chặn:** MỘT PHẦN (157).
- **Q-32** (mới từ Phase 3; mã tạm Q-P3-02) — DN có số dư trước = số mới (DN-F) có được đếm vào N của dòng phụ "Đã đặt lại số dư cho N doanh nghiệp"? **Trích:** `A003:224`, `:126`. **Case:** [DGGD_148]. **Chặn:** KHÔNG CHẶN.
- **Q-33** (mới từ Phase 3; mã tạm Q-P3-03) — DN có gói hết hạn đúng trong ngày hôm nay (chưa qua giờ hết hạn) có tính "còn hạn"? **Trích:** `A003:284`. **Case:** [DGGD_182]. **Chặn:** KHÔNG CHẶN.
- **Q-34** (mới từ Phase 3; mã tạm Q-P3-04) — DN đổi sang gói khác trong lúc hộp thoại xác nhận mở: không đặt lại, N giảm (suy từ Quy tắc 09)? (liên quan Q-06(b)) **Trích:** `A003:284`, `:462`. **Case:** [DGGD_167]. **Chặn:** KHÔNG CHẶN.
- **Q-35** (mới từ Phase 3; mã tạm Q-P4-01) — Đặt lại thất bại (TB-01 / TB-02): Nhật ký hoạt động có ghi dòng nào? "Nhật ký lỗi hệ thống" ở NL07 là log kỹ thuật hay Nhật ký hoạt động? **Trích:** `A003:252`, `:285`, `:463`. **Case:** [DGGD_211], [DGGD_216], [DGGD_217]. **Chặn:** KHÔNG CHẶN (nhãn `[giả định Q-35]`).
- **Q-36** (mới từ Phase 3; mã tạm Q-P4-02) — Lỗi riêng ở bước ghi Nhật ký khi đặt lại → rollback toàn bộ hay vẫn lưu? Nhật ký có thuộc "cùng thành công hoặc cùng không"? **Trích:** `A003:123`, `:285`. **Case:** [DGGD_247]. **Chặn:** KHÔNG CHẶN.
- **Q-37** (mới từ Phase 3; mã tạm Q-P4-03) — Lúc đặt lại (nhất là 356 DN), nút "Cập nhật cho N doanh nghiệp" có trạng thái chờ / vô hiệu, báo tiến độ? **Trích:** `A003:543`, `:498`. **Case:** [DGGD_255]. **Chặn:** KHÔNG CHẶN.
- **Q-38** (mới từ Phase 3; mã tạm Q-P4-04) — Hộp thoại xác nhận: nút nào focus mặc định, Enter kích hoạt nút nào? (đề xuất focus "Huỷ") **Trích:** `A003:121`, `:387`, `:411`. **Case:** [DGGD_250]. **Chặn:** KHÔNG CHẶN.
- **Q-39** (mới từ Phase 3; mã tạm Q-P4-05) — Dòng Nhật ký của gói đã xoá hiển thị nguồn "Gói dịch vụ #<mã>" thế nào? **Trích:** `A003:331`, `:286`. **Case:** [DGGD_236]. **Chặn:** MỘT PHẦN (236).
- **Q-40** (mới từ Phase 3; mã tạm Q-P5-02) — "Bấm vào mở … Trang Goni" áp cả mục chuông trong app hay chỉ thông báo đẩy? **Trích:** `A003:433`. **Case:** [DGGD_284]. **Chặn:** KHÔNG CHẶN.
- **Q-41** (mới từ Phase 3; mã tạm Q-P5-03) — "23:00" / "ngoài giờ làm việc" theo múi giờ nào; "gửi ngay" tối đa bao lâu? **Trích:** `A003:436`, `:492`. **Case:** [DGGD_298], [DGGD_299], [DGGD_323]. **Chặn:** KHÔNG CHẶN.
- **Q-42** (mới từ Phase 3; mã tạm Q-P5-04) — "Đang xem ứng dụng" = tab phía trước? Tab nền / thu nhỏ, nhiều tab / thiết bị tính thế nào? **Trích:** `A003:427-428`. **Case:** [DGGD_324]. **Chặn:** KHÔNG CHẶN (phía trước assert, phần còn lại ĐO & GHI).
- **Q-43** (mới từ Phase 3; mã tạm Q-P5-05) — Định dạng ‹số điểm› trong PU-01 (dấu chấm nghìn, ≥ 7 chữ số, số dư mới = 0)? **Trích:** `A003:430`. **Case:** [DGGD_301], [DGGD_327]. **Chặn:** KHÔNG CHẶN.
- **Q-44** (mới từ Phase 3; mã tạm Q-P5-06) — Cài đặt tắt / bật đẩy "loại này" và âm thanh thông báo nằm ở đâu trên app (tên mục, tên loại)? **Trích:** `A003:435`. **Case:** [DGGD_287], [DGGD_325]. **Chặn:** KHÔNG CHẶN.
- **Q-45** (mới từ Phase 3; mã tạm Q-P6-01) — Gói Miễn phí / không giới hạn thời gian hiện ở kỳ Hàng tháng, Hàng năm hay cả hai trên /plan; dòng điểm có "/ kỳ"? **Trích:** `A003:129`, `:269`; `A002:355`. **Case:** [DGGD_371], [DGGD_395]. **Chặn:** KHÔNG CHẶN.
- **Q-46** (mới từ Phase 3; mã tạm Q-P6-02) — Ô số người dùng thẻ Tùy chỉnh: min / max; nhập 0 / quá lớn thì "Tổng" ra sao? **Trích:** `A003:236`. **Case:** [DGGD_390]. **Chặn:** KHÔNG CHẶN.
- **Q-47** (mới từ Phase 3; mã tạm Q-P6-03) — Gói chỉ 1 người dùng (kể cả Tùy chỉnh chọn 1) không có dòng "Tổng" — hiểu đúng chữ? **Trích:** `A003:236`. **Case:** [DGGD_367]. **Chặn:** KHÔNG CHẶN (case assert theo chữ spec).
- **Q-48** (mới từ Phase 3; mã tạm Q-P6-04) — Đã tải /plan rồi đổi kỳ: app tải lại (có thể gặp NL11) hay dùng dữ liệu đã tải? **Trích:** `A003:233`, `:256`. **Case:** [DGGD_394]. **Chặn:** KHÔNG CHẶN.
- **Q-49** (mới từ Phase 3; mã tạm Q-P7-01) — Admin không có quyền vào màn Gói dịch vụ (menu / đường dẫn): ẩn menu, trang báo không quyền hay chuyển trang? **Trích:** `A003:403`, `:476`. **Case:** [DGGD_422], [DGGD_423]. **Chặn:** KHÔNG CHẶN.
- **Q-50** (mới từ Phase 3; mã tạm Q-P7-02) — Nhánh ADM-003 phát hành trước ADM-004: vẫn lưu Điểm mới? dòng phụ "Gói đang có N…" còn hiện? Nhật ký có "Sửa Gói dịch vụ"? (bổ sung Q-05(c)) **Trích:** `A003:555`. **Case:** [DGGD_437]. **Chặn:** MỘT PHẦN (437, nhãn `[giả định Q-50]`).
- **Q-51** (mới từ Phase 3; mã tạm Q-P7-03) — Thu hồi quyền có hiệu lực ngay ở lần ghi kế tiếp; cấp lại có hiệu lực ngay hay phải tải lại / đăng nhập lại; Huỷ / Esc sau khi mất quyền có TB-03? **Trích:** `A003:153-155`, `:253`, `:406`. **Case:** [DGGD_431], [DGGD_446], [DGGD_447], [DGGD_449]. **Chặn:** KHÔNG CHẶN.
- **Q-52** (mới từ Phase 3; mã tạm Q-P7-04) — Gói đổi kỳ Tháng → Năm mà Điểm giữ 1.000: đúng ý BA hay cần cảnh báo admin (điểm nay là điểm cả năm)? **Trích:** `A003:524`, `:235`. **Case:** [DGGD_443]. **Chặn:** KHÔNG CHẶN.
- **Q-53** (mới từ Phase 3; mã tạm Q-P7-05) — Quay lại bản cũ: "dòng hiển thị" gồm những nơi nào; ô trong form ẩn hoàn toàn; số điểm giữ cho cả gói có DN? **Trích:** `A003:557`. **Case:** [DGGD_438]. **Chặn:** MỘT PHẦN (438).
- **Q-54** (mới từ Phase 3; mã tạm Q-P8-03) — Hộp thoại xác nhận có cần cảnh báo khi số dư DN đổi ngược chiều đổi điểm (giảm điểm nhưng số dư tăng)? **Trích:** `A003:289`, `:282`. **Case:** [DGGD_530], [DGGD_531]. **Chặn:** KHÔNG CHẶN.
- **Q-55** (mới từ Phase 3; mã tạm Q-P8-04) — Đổi Loại gói trong form: ô Điểm GOni đã nhập giữ hay reset; loại nào ẩn / khoá ô? **Trích:** `A003:269`, `:376`. **Case:** [DGGD_537]. **Chặn:** KHÔNG CHẶN.
- **Q-56** (mới từ Phase 3; mã tạm Q-P8-05) — Phiên SSO hết hạn khi hộp thoại xác nhận đang mở: phản hồi thế nào (toast, Nhật ký từ chối)? **Trích:** `A003:253`, `:153-155`. **Case:** [DGGD_532]. **Chặn:** KHÔNG CHẶN.
- **Q-57** (mới từ Phase 3; mã tạm Q-P8-06) — Dòng Nhật ký "Tạo / Sửa Gói dịch vụ" ghi trước ADM-003 (không có trường Điểm GOni) hiển thị thế nào? **Trích:** `A003:446`, `:331`. **Case:** [DGGD_538]. **Chặn:** KHÔNG CHẶN.
- **Q-58** (mới từ Phase 3; mã tạm Q-P8-07) — Phân bố gói đếm theo từng gói (tháng / năm là 2 gói) hay gộp theo tên / loại; N trên hộp thoại cùng cách đếm? (liên quan Q-10) **Trích:** `A003:284`. **Case:** [DGGD_073], [DGGD_512]. **Chặn:** MỘT PHẦN (073, 512 ghi nhận chênh).
- **Q-19 mở rộng** (mới từ Phase 3; mã tạm Q-P8-02): ví dụ AC30 `A003:486` ghi A "2.000" vênh A 3 người = 6.000. Vẫn GA-14.
- **Q-P5-01 đóng, không đánh số:** `A003:224` đã trả lời (DN số dư trước = sau vẫn ghi Nhật ký).

**Tổng sau Phase 3:** 58 Q (22 gốc + 36 mới Q-23…Q-58).


## 7. Giả định minh bạch đề xuất (GA-nn) — GA-01…15 + GA-17 đã duyệt; GA-16 chờ BA

Mỗi case dùng GA ghi câu điều kiện ở cột Note, "KHÔNG tính phủ" nếu Expected dựa GA. **GA không thay quyết định của BA.**

- **GA-01 (Q-01):** "số người dùng của gói DN đã mua" = số người dùng của **gói hiện tại của DN** (seed DN A = 3, B = 1 như SD4); số mới sau mua thêm / bớt giữa kỳ: **ĐO & GHI** (Q-01(a)); gói Số người dùng = 0: **không assert** (ĐO & GHI). **Điều kiện áp:** Q-01 chưa trả lời.
- **GA-02 (Q-02, Q-11):** nhập Điểm: 2.147.483.647 hợp lệ, 2.147.483.648 lỗi "…vượt giới hạn hệ thống…" (**theo đề xuất CH-ADM-031**, DL3); tràn số dư (Điểm × người dùng) — ĐO & GHI; bất biến: không bao giờ lưu số dư sai / âm thầm cắt (Critical data-integrity). **Điều kiện áp:** CH-ADM-031 chưa trả lời.
- **GA-03 (Q-03):** assert theo chữ spec: số dư **theo gói** bị thay, **điểm mua lẻ không đổi** (cần seed mua lẻ; không có → NA); PU-01 "hiện là ‹số điểm›" = số dư theo gói sau đặt lại; ghi đè điều chỉnh tay / khoản chờ: nhóm B `Chờ Q-03`, không Pass / Fail.
- **GA-04 (Q-04):** assert **Nhật ký hoạt động** theo Quy tắc 11 (1 + N dòng); "giao dịch điểm" ADM-004: ĐO & GHI có / không; case giao dịch điểm = `Chờ Q-04`.
- **GA-05 (Q-05):** môi trường = **bản có ADM-004** (có số dư DN); xem số dư bằng màn DN ADM-004 hoặc truy vấn Dev cấp; nếu build chỉ có ADM-003 → Luồng phụ 02 = `Blocked (Chờ Q-05)` và chỉ assert nhánh `A003:555` ("hộp thoại ẩn, không đặt lại gì") nếu Dev có cờ. **Không đổi Expected.**
- **GA-06 (Q-06):** bất biến sau mọi thao tác đồng thời: **số dư mọi DN đang dùng gói = Điểm gói hiện tại × số người dùng đã mua**; không DN nào mang số khác (Quy tắc 10 mở rộng); thứ tự ai thắng ĐO & GHI.
- **GA-07 (Q-07, Q-08, Q-17):** kiểm SD10 **qua UI** (không có đường bỏ qua hộp thoại); gọi trực tiếp = `Chờ Q-07`; mã lỗi / HTTP không assert (cột Error Code trống); SD9 cần fault-injection Dev (`Blocked Chờ Q-08`), Expected giữ nguyên spec.
- **GA-08 (Q-09):** "hiện ngay" kiểm bằng tải lại /plan: **≤ 1 phút = Pass kèm ghi độ trễ; > 1 phút = Fail** (theo `A003:543`); ngay lập tức (0 giây) ĐO & GHI không Fail. **Điều kiện áp:** CH-ADM-034 chưa trả lời.
- **GA-09 (Q-10):** "đang dùng gói" = đếm theo **Phân bố gói** (DN đang hoạt động, `NGUON-KC:12`); DN khoá / ngừng: ĐO & GHI.
- **GA-10 (Q-13, Q-14, Q-15):** thông báo kiểm qua **trình duyệt (Web Push) + chuông trong app**; kênh mobile ĐO & GHI; gộp 5 phút assert đúng 1 **thông báo đẩy** nội dung số mới nhất (TB9); số mục chuông khi gộp: ĐO & GHI; chủ nhiều DN: ĐO & GHI.
- **GA-11 (Q-12, Q-18):** Điểm 0 hiển thị theo mẫu thẻ Lưới ("0 điểm GOni") cho Danh sách; chi tiết "0 điểm / người / kỳ": ĐO & GHI; dòng phụ đặt lại: N = số DN thật đã đặt lại (6 ở SD8), giờ theo giờ hiển thị của Admin; ĐO & GHI múi giờ.
- **GA-12 (Q-20):** DL2: chấp nhận **cả hai cách đọc** — ô không nhận ký tự (kết quả "5" / "15") hoặc báo "Điểm GOni không hợp lệ. Vui lòng nhập số nguyên từ 0."; không Pass nếu lưu số âm / thập phân.
- **GA-13 (Q-21, Q-22; automation + perf):** automation **chưa cấu hình** → regression manual, đánh dấu `Automation candidate` ca ổn định (biên điểm, hộp thoại, định dạng số, hiển thị thẻ); hiệu năng **ĐO & GHI** (đặt lại 356 DN; ngưỡng tạm "vài giây" ≤ 10 giây chỉ để ghi nhận, không Fail); trình duyệt: Chrome mới nhất + 1 trình duyệt khác; admin desktop; /plan desktop + 1 viewport hẹp (ĐO & GHI).
- **GA-14 (Q-19):** dùng **ví dụ AC SD4 / SD5** (A: 3 người còn 700; B: 1 người còn 300, cùng gói sửa) làm dữ liệu chuẩn; ví dụ `A003:223` ghi nhận mâu thuẫn, không dùng.
- **GA-15 (Q-22; không có thiết kế):** UI assert **chữ nguyên văn + hành vi**; bố cục / màu / khoảng cách không assert theo mockup; "nút đỏ" (Đ-09) kiểm bằng quan sát, ghi nhận nếu không đỏ.

### GA mới từ Phase 3 — Hồng quyết định 2026-12-12: GA-17 **đã duyệt**, GA-16 **chờ BA** (case phụ thuộc GA-16 vẫn ghi "KHÔNG tính phủ (chờ duyệt GA-16)")

- **GA-16** (mới từ Phase 3; mã tạm GA-P5-01) — **chờ BA** (Hồng giữ chờ 2026-12-12; [DGGD_297] vẫn KHÔNG tính phủ): Hai lần đặt lại cùng DN cách nhau rõ ràng hơn 5 phút (≥ 10 phút) → **không gộp**, mỗi lần 1 thông báo đẩy; mốc biên đúng 5 phút = ĐO & GHI (Q-13(a)) **Điều kiện áp:** Q-13 chưa trả lời. **Case:** [DGGD_297].
- **GA-17** (mới từ Phase 3; mã tạm GA-P8-01) — **đã duyệt (Hồng 2026-12-12)**; case phụ thuộc tính phủ: Hồi quy "giữ nguyên" = **khớp ảnh baseline** chụp ở bản trước ADM-003 (hoặc mô tả `Reverse-Goi-dich-vu-REPORT`); chỉ ô / dòng Điểm GOni được khác; chữ hộp thoại / thông báo cũ (xoá gói, chặn xoá, bộ lọc Nhật ký) so baseline **Điều kiện áp:** ADM-001 chưa có đặc tả (TP 4.1); phải chụp baseline **trước** khi cài bản có ADM-003 — không có baseline thì R1 chặn sign-off. **Case:** [DGGD_491], [DGGD_492], [DGGD_493], [DGGD_496], [DGGD_497], [DGGD_498], [DGGD_499], [DGGD_503], [DGGD_504], [DGGD_505], [DGGD_506], [DGGD_507], [DGGD_510] (và vế chữ thông báo chặn xoá của [DGGD_157]).


## 8. Ảnh hưởng chéo (rà chéo ADM-002 / 004 / 005, mục 6B, GONI US3 / US4 / US7 / US8) — kèm `file:dòng`

### 8.1 Với ADM-004 (Cấp điểm GOni theo gói — CDGG)

| Điểm giao | ADM-003 | ADM-004 | Tác động |
|---|---|---|---|
| Nguồn "Điểm GOni / người dùng" | `A003:266`, `:268` | `A004:39`, `:91`, `:306` (QT02 điểm × số người dùng đã mua), `:590` | ADM-004 đọc lúc cấp; sửa điểm gói **không** đổi giao dịch cũ (`A004:405`) |
| Đặt lại số dư | `A003:282`, `:123` | `A004:316` (QT07 cấp = đặt số dư), `:344`, `:393` (loại "Đặt lại theo gói", nguồn ADM-003 LP02), `:405`, `:594` (RB04, RB05) | **Q-04**: giao dịch điểm do ai viết case; writer ADM-003 chỉ assert Nhật ký hoạt động, ADM-004 assert giao dịch |
| Khoản chờ hiệu lực (gia hạn sớm) | `A003:284` | `A004:317` (QT08), `:569` ("sửa Điểm GOni của gói khi workspace có khoản chờ → giữ số cấp lúc thanh toán, không bị đặt lại") | **Case chung:** ADM-004 đã có AC; ADM-003 chỉ đối chiếu (không tạo trùng) — Q-03(b). DN có khoản chờ **vẫn tính "đang dùng gói"** cho phần số dư hiện tại? |
| Gói Free reset mỗi 30 ngày | `A003:223`, `:225` | `A004:318` (QT09), `:622` (migration) | Sửa điểm Free (356 DN) đặt lại ngay, hạn 30 ngày giữ nguyên; lần reset kế dùng Điểm mới — **Q-16 / Q-06** |
| Mua thêm người dùng giữa kỳ | `A003:123` (× số người dùng đã mua) | `A004:319` (QT10 cộng thêm, bớt không trừ) | **Q-01(a)** công thức sau mua thêm |
| Điều chỉnh tay số dư | `A003:282` ("bất kể đã dùng") | `A004:326` (QT12), `:327` (QT13 chỉ điều chỉnh tay gửi PU-01) | **Q-03(a)** đặt lại ghi đè điều chỉnh tay; **Q-13** gộp PU-01 hai feature |
| Thông báo PU-01 | `A003:287`, `:420-436` | `A004:327`, `:511` ("giống ADM-003 PU-01"), `DOC07:26-27`, `:31-32` | Cùng mã PU-01, khác nguồn (`DOC07:31-32` "khác quy ước chung — PM, anh Thành duyệt"); Q-13 |
| Phát hành | `A003:555`, `:553-554` | `A004:27` (P1: ADM-003 LP02 cần số dư), `:622` | **Q-05**; thứ tự: trường điểm → nhập điểm cho mọi gói Đang bán → bật cấp / trừ |
| Mục 6B của ADM-003 | `A003:271-276` (QT05 cấp = ADM-004; QT06 trừ = ADM-006) | `A004:314` (QT05 cấp một lần khi QR xác nhận) | **Không viết case** ở ADM-003; tham chiếu chéo. QT05 của ADM-003 đã sửa (bỏ "cộng dồn") — case ADM-004 phải theo bản mới |

### 8.2 Với ADM-002 (Kỳ thanh toán — KYTT)

| Điểm giao | ADM-003 | ADM-002 / docs | Tác động |
|---|---|---|---|
| Điểm theo trọn kỳ; gói đổi kỳ không tự đổi điểm | `A003:524`, `:268`, `:235` | `DOC05:29` (RB02: chặn đổi Số tháng khi còn gói gắn kỳ) | 1 case chéo: đổi kỳ của gói (ở form gói ADM-001) → Điểm không đổi, **không** kích hoạt đặt lại (Quy tắc 08) |
| Gói không giới hạn thời gian "luôn còn hạn" | `A003:284` | `A002:355` (QT09: ô Kỳ trống = không giới hạn thời gian như Free), `DOC05:35` | DN Free tính "đang dùng gói" mọi lúc; case 356 DN |
| Nút Hàng tháng / Hàng năm trên /plan | `A003:129`, `:233` | Kỳ "Ngừng dùng" (`DOC05:35`): gói gắn kỳ ngừng dùng còn hiện / chọn được? | Chưa xác minh (thuộc ADM-001 / ADM-002); ghi nhận cho writer KYTT |

### 8.3 Với ADM-005 (Cấu hình điểm theo tác vụ — CHTV)

| Điểm giao | ADM-003 | ADM-005 | Tác động |
|---|---|---|---|
| Đơn vị "điểm" cho từng tác vụ | `A003:276` (QT06: tác vụ chat / bài đăng / báo giá / ảnh = ADM-005) | `A005:223` (QT01 4 tác vụ cố định), `:224` (QT02 số điểm ≥ 0), `:234` (QT07 mặc định 1 điểm), `:233` (QT06 đổi số điểm **không** gửi chuông / đẩy) | Không viết case ở ADM-003. Lưu ý PU-01 của ADM-003 **có** gửi, ADM-005 **không** gửi (khác loại thao tác) |
| "Điểm 0 = không dùng được Goni" | `A003:267` (QT02) | ADM-006 chưa spec (`A003:509`) | Vế "không dùng được Goni" **không kiểm** ở ADM-003 |

### 8.4 Với GONI US3 / US4 / US7 / US8 và EPIC-SĐT (chỉ phần điểm / hạn mức)

- **GONI US3 / US4 hiện chưa có khái niệm "điểm GOni"** (grep không có kết quả trong `US3` / `US4`; `wiki/qa/test-cases/GONI-US3.md` cũng không). Hạn mức hiện tại là **hạn mức phiên 5 giờ, theo tài khoản, không theo gói** (`NGUON-KC:8-9`): `US7:60-61` (3 câu / 30 câu mỗi 5 giờ; BR4 Pro tính chung hạn mức), `US7:62` (app chỉ hiện % + giờ làm mới), `US7:85` (đến giờ làm mới ô chat mở lại), `US8:41-42` (admin chỉ có 3 giá trị chat).
- **ADM-003 QT06 (`A003:276`):** hạn mức phiên 5 giờ giữ nguyên và **chạy song song** với điểm; số dư điểm là **theo workspace** (`A004:307`), hạn mức là **theo tài khoản** (`NGUON-KC:9`) → hai cơ chế chặn cùng tồn tại: hết điểm (ADM-006 chưa spec) và hết hạn mức (US7). Hệ quả cho case GONI **đã viết**:
  - `US3:58` (E10 "Hạn mức của bạn": 3 thanh Chat % / Tạo ảnh / Giọng nói, không có số dư điểm), `US3:74` (BR11 thanh hạn mức cuối menu), `US3:75` (BR12), `US3:76` (BR13 công tắc "Hạn mức mở lại"): sau khi ADM-006 bật, các màn hạn mức có thể phải thêm "số dư điểm" → case GNLS liên quan hạn mức cần rà lại (chưa tác động khi ADM-006 chưa spec).
  - `US4:74` (BR9 mỗi lần chạy lịch / Chạy ngay / Chạy bù = 1 câu theo US7 BR2), `US4:13`, `US4:75` (BR10 hết hạn mức lúc đến giờ), `US4:126` (AC31), `US4:146-147` (AC48-AC49): khi ADM-006 bật, mỗi lần chạy lịch cũng **trừ điểm theo tác vụ Chat** (`A005:225`) → "hết điểm" là nguyên nhân thứ hai của AC31 / AC48 (màn hết hạn mức theo US7 chỉ nói hạn mức). Case GNDL ảnh hưởng (ví dụ `GNDL:260` [GNDL_166], `GNDL:420-421` [GNDL_280-281], `GNDL:407` [GNDL_269], `GNDL:638-646` [GNDL_428-436]) — **chỉ ghi nhận**, không sửa; xử lý khi ADM-006 có spec.
  - `US7:60` mặc định "3 câu / 5 giờ" cho tài khoản chưa xác thực ↔ ADM-003 QT02 "DN số dư 0 không dùng được Goni": tài khoản chưa xác thực + DN có điểm > 0 → chặn bằng hạn mức nhưng không bằng điểm (US7 không nói) → **hỏi BA ở phase ADM-006**, không thuộc ADM-003.
- **Không có mâu thuẫn trực tiếp** giữa ADM-003 (cấu hình điểm theo gói) và US3 / US4 / US7 / US8 trong phạm vi ADM-003 (trường điểm + hiển thị trang chọn gói + đặt lại số dư). Các điểm trên là **phụ thuộc sau** (ADM-006).
- **Phần hạn mức / điểm trong `tailieu/*Signup] Đăng ký, đăng nhập bằng số điện thoại & hạn mức ChatGoni-export*`:** chỉ US7 / US8 như trên; US5 / US9 / US6 nhắc "hạn mức thấp / Pro" (`US9:60`, `US6:42`) không liên quan điểm GOni.

## 9. Môi trường và dữ liệu test cần có

| Mã | Cần | Dùng cho |
|---|---|---|
| E1 | Gopany Admin (admin.gopany.test) + tài khoản có quyền "Quản lý gói dịch vụ" (A1) + tài khoản **không** có quyền (A2) + tài khoản thứ hai có quyền (A3, cho race) | PQ1-PQ2, Q-06 |
| E2 | app.gopany.com/plan (đọc dữ liệu từ Gopany Admin test), 2 trình duyệt | TG3, TC1-TC4 |
| E3 | Seed gói: Cơ bản / Mở rộng (tháng + năm) / Tùy chỉnh / Free (356 DN) / gói Ngừng bán; 8 gói mặc định 0 | DB1, TC3, EC2 |
| E4 | Seed DN × gói: A (Mở rộng 3 người, còn 700), B (1 người, còn 300), C (đã đổi gói khác), D (gói hết hạn), E (mua gói trong lúc hộp thoại mở), DN có điểm mua lẻ, DN có khoản chờ hiệu lực, DN khoá, DN số dư trước = số mới | SD4-SD8, Q-03, Q-10 |
| E5 | Xem **số dư DN** (ADM-004 quyền "Xem điểm GOni") + Nhật ký hoạt động + (nếu có) giao dịch điểm | NK1, Q-04, Q-05 |
| E6 | Chủ DN test: 5 trạng thái (đang xem app / không xem / đã tắt đẩy loại này / chưa cấp quyền thông báo / đăng nhập DN khác), thiết bị nhận đẩy | TB4-TB10 |
| E7 | Fault-injection lỗi ở DN thứ 3; cờ ép "ngắt mạng" (DevTools offline) | SD9, TB2 |
| E8 | Đồng hồ / giờ 23:00 (hoặc đổi giờ máy test), gộp 5 phút | TB9, TB10 |

## 10. Black-box được vs cần Dev hỗ trợ

- **Black-box được (UI):** toàn bộ Luồng chính + phụ 01 + 03, hộp thoại xác nhận, lỗi tại chỗ, hiển thị 5 nơi admin, trang chọn gói, toast, phân quyền (vai trò thiếu quyền), gỡ quyền giữa chừng (2 phiên), đổi số người dùng Tùy chỉnh, nhật ký (xem trên admin).
- **Cần Dev / phụ thuộc ADM-004:** xem số dư DN (Q-05), fault-injection (Q-08), gọi trực tiếp bỏ xác nhận / mã lỗi (Q-07), nguồn dữ liệu /plan (Q-09), seed 356 DN + chủ DN + kênh đẩy (Q-14, Q-21), giao dịch điểm (Q-04), chạy migration kiểm DB1 (số dư không bị đặt lại).

## 11. Regression cần canh

R1 Màn Gói dịch vụ: tạo / sửa / xoá gói (không đổi điểm) vẫn như cũ; chặn xoá khi còn DN dùng. R2 Danh sách 3 kiểu Lưới / Danh sách / Bảng không vỡ khi thêm cột / dòng điểm (cột Điểm GOni sau Dung lượng). R3 Form gói: hàng 4 ô, các ô khác (Giá, Khuyến mãi, Kỳ…) giữ validation cũ (4d). R4 /plan: thẻ gói / thứ tự tính năng; gói 0 điểm không đổi; nút Hàng tháng / Hàng năm; gói Tùy chỉnh tính giá theo người dùng + dung lượng. R5 Chuông + đẩy hiện có (loại khác không bị ảnh hưởng, âm chuông). R6 Nhật ký hoạt động: các dòng cũ; Tổng quan › Phân bố gói (số khớp N ở hộp thoại).

## 12. Rủi ro

| # | Rủi ro | Mức | Ứng phó |
|---|---|---|---|
| RK-01 | **Ghi đè số dư sai** (công thức × người dùng, tràn số, DN sai phạm vi, DN mua lẻ / khoản chờ bị đụng) — không hoàn tác, chỉ còn Nhật ký | Cao | Đ-06 / 07 / 20; Q-01 / 02 / 03 / 10; GA-01 / 02 / 03 / 06; so số dư trước-sau từng DN |
| RK-02 | **Đặt lại nửa vời** (lỗi giữa chừng, nhấp đúp, race 2 admin) → gói một số điểm, DN mang số khác | Cao | Đ-08, Q-06 / 07 / 08; GA-06 / 07; exploratory |
| RK-03 | **Bypass hộp thoại xác nhận** (API / thao tác khác) hoặc thiếu kiểm quyền ở tầng ghi | Cao | Q-07, GA-07; PQ1-PQ2; contract Dev |
| RK-04 | **Rò thông báo giữa DN** (chủ DN này nhận số dư DN khác), gộp 5 phút sai DN | Cao | PV1, Đ-12, Đ-20; Q-13 / 14; 2 chủ DN × 2 DN |
| RK-05 | **Trang chọn gói không khớp admin** (cache / nguồn khác) → khách thấy điểm sai | Trung bình–Cao | Q-09, GA-08; TG3 |
| RK-06 | **Phụ thuộc ADM-004 chưa có** → không thực thi được Luồng phụ 02 / không xem được số dư | Cao | Q-05, GA-05; `Blocked (Chờ Q-05)`; viết đủ case |
| RK-07 | **Chưa có thiết kế** → không kiểm bố cục / màu; bản dev còn toast | Trung bình | GA-15; Đ-13 |
| RK-08 | **Spec chưa chốt kỹ thuật** (4 câu Mở CH-ADM-031…034; mã lỗi) → biên / chữ lỗi / hành vi có thể đổi | Trung bình | GA-02 / 07 / 08; Error Code trống |
| RK-09 | **Quy tắc 07 vs 05 "căng nhau"** (khiếu nại, lợi dụng) — BA ghi nhận có chủ đích | Trung bình | Đ-26; exploratory: giảm điểm với DN đã dùng gần hết / tăng điểm với DN đã dùng hết |
| RK-10 | **Thông báo đẩy phụ thuộc quyền / trình duyệt** (flaky) | Trung bình | GA-10; E6; ĐO & GHI |

## 13. Viết được ngay (không chờ BA)

- **Chữ nguyên văn:** toàn bộ lỗi dưới ô (3 + 4 câu), hộp thoại xác nhận (`:121`), dòng phụ hộp thoại sửa / tạo (`:112`, `:100`, `:380`), toast TB-01…TB-04, PU-01 (tiêu đề / nội dung), thẻ app "<số> điểm GOni / người dùng", "Tổng … điểm dùng chung", "Không tải được danh sách gói." + "Thử lại".
- **Form / validation (DL1-DL4, Đ-14, Đ-16):** trống, âm, thập phân, chữ, 0, 1, 100.000.000, biên theo GA-02, dấu chấm nghìn khi rời ô, 4 ô cùng hàng.
- **Sửa điểm (SD1-SD7, SD10 UI):** 0 DN / chỉ sửa Tên / đổi điểm có DN → hộp thoại; xác nhận tăng / giảm; Huỷ / Esc; C / D không đổi; mua lẻ không đổi (cần seed).
- **Hiển thị app (TC1-TC4):** tháng / năm, dòng đầu, Ngừng bán, Tùy chỉnh 4→6.
- **Thông báo (TB1-TB10):** 5 trạng thái chủ DN, trùng số dư, gộp 5 phút, 23:00 (cần seed + thiết bị).
- **Viết bước, Expected `Chờ`:** Q-03 (ghi đè điều chỉnh tay / khoản chờ), Q-04 (giao dịch điểm), Q-07 (bypass API), Q-08 (SD9 fault-injection thực thi), Q-10 (DN khoá). **ĐO & GHI:** tràn số dư (GA-02), độ trễ /plan (GA-08), chuông khi gộp (GA-10), hiệu năng (GA-13), múi giờ dòng phụ (GA-11).

### 13.1 Gợi ý chia part cho writer

39 AC + 14 Quy tắc hiện hành + 11 Ngoại lệ + PU-01 + vế không AC, nhân hộp thoại / vai trò / trạng thái thông báo, + exploratory / a11y / regression / E2E → ước **≈ 290–365 case** (tiền lệ: feature admin cỡ này 230–370 case) → **vượt ~150, nên chia 7 part** (mỗi part ≤ ~55 case, một writer / part, gộp sau):

| Part | Nội dung | Phủ | Ước |
|---|---|---|---|
| P1 | Tạo gói + validation ô Điểm GOni + toast + Huỷ / Esc / lỗi tạo | Luồng chính; QT01, 02, 16; NL01-06, 07 (tạo), 08 (tạo); TG1, TG2, TG4, DL1-DL4, TB1, TB2 | 55–65 |
| P2 | Sửa điểm **không** đặt lại + hiển thị admin 5 nơi + hộp thoại sửa (dòng phụ) + hộp thoại xác nhận (chữ / nút / Huỷ) | Luồng phụ 01; QT08, 14; NL09, 10; SD1-SD3, SD6; TB3; Đ-05, Đ-09, Đ-10, Đ-16, Đ-21 | 45–55 |
| P3 | Đặt lại số dư: **công thức + phạm vi DN** (tăng / giảm / bằng, số người dùng, mua lẻ, DN C / D / E, Free, Ngừng bán, cô lập) | Luồng phụ 02; QT07, 09; SD4, SD5, SD7, SD8, PV1; Đ-06, Đ-07, Đ-20 | 45–55 |
| P4 | Đặt lại số dư: **atomic + nhật ký + đồng thời + hiệu năng + bypass** | QT10, 11; SD9, SD10, NK1, EC1, EC2; Q-06 / 07 / 08 / 21 | 40–50 |
| P5 | PU-01 chuông + đẩy (5 trạng thái chủ DN, trùng số dư, gộp 5 phút, 23:00, bấm mở /goni, chủ nhiều DN, DN khác không nhận) | QT12; TB4-TB10; Đ-12 | 40–50 |
| P6 | Trang chọn gói app (Hàng tháng / Hàng năm, dòng đầu, Tổng, Tùy chỉnh, Ngừng bán, 0 điểm, định dạng số, lỗi tải, E2E admin→app ≤ 1 phút) | Luồng phụ 03; QT03, 04, 13; TG3, TC1-TC4; NL11; Đ-17, Đ-18 | 40–50 |
| P7 | Xuyên nhóm: phân quyền (PQ1-PQ2) + mất quyền giữa chừng, dữ liệu ban đầu / phát hành (DB1, QT15, nhánh ADM-004 chưa có), regression R1-R6, rà chéo ADM-002 / 004 (kỳ không đổi điểm, khoản chờ, Free 30 ngày), a11y, exploratory, perf-smoke | QT15; PQ1-PQ2, DB1; §8 | 35–45 |

Cấm writer nạp rule mobile / case cũ có payload (tránh 403); case bảo mật mô tả bằng lời. Mã case: `DGGD_001…` (ID giữ theo dải part, không đánh lại (xem ID-MAP)). Q mới phát sinh ở Phase 3 dùng mã tạm `Q-P<n>-nn` rồi đổi theo bảng gộp.

## 14. Kết quả intake (output block)

```yaml
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực
featureId: "ADM-003"
caseCode: "DGGD"
lane: high-risk
flags: [data-integrity, security-test, regression-scope, cross-service-e2e, multi-tenant-isolation, flaky-risk]
hardGatesTriggered: [data-integrity, cross-service-e2e, multi-tenant-isolation]   # data-integrity theo nghĩa chặt; 2 gate sau theo diễn giải (§3) — Hồng quyết giữ hay hạ về flag; lane không đổi
testDepth: "Happy/Edge/Error đủ 14 Quy tắc hiện hành + 39 AC + 11 Ngoại lệ + PU-01 + vế không AC + data-integrity (công thức, atomic, phạm vi DN, không bypass, race) + E2E admin->app->thông báo + phân quyền + cô lập DN + regression + a11y + exploratory + perf-smoke (ĐO&GHI) + automation chưa cấu hình (chỉ đánh dấu candidate)"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-test-case-writing, qa-defect, qa-exit-criteria]
optionalSkills: [qa-e2e-playwright, qa-api-test]   # api-test chỉ khi Dev cấp contract (Q-07); playwright chỉ để thiết kế a11y / E2E, không viết code
excludedSkills: [qa-testcase-mobile]
traceAxes: "Quy tắc 01-16 (QT05/06 tham chiếu, không case) · Ngoại lệ 01-11 · AC mục 11 nhãn TG/DL/SD/NK/TC/PQ/PV/TB/DB/EC (39) · PU-01 · TB-01..04"
sources:
  acSource: "tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 003 - Điểm GOni của gói dịch vụ - thanhnt - 12-12-2026.md"
  related: ["docs/05 (RB04)", "docs/07 (PU-01)", "docs/08 (CH-ADM-016..034)", "Nguồn/ Trả lời Điểm GOni, Kiểm chứng Điểm GOni, Phiếu hỏi dev", "ADM-002 / 004 / 005 (dẫn)", "GONI US3 / US4 / US7 / US8 (chỉ hạn mức)"]
  unverifiable: ["file thiết kế (chưa có)", "bản dev đang chạy (chỉ có quan sát Nguồn/Kiểm chứng)", "dữ liệu số dư DN thật", "contract API (8D / 9 N/A)", "mã lỗi (CH-CHUNG-002 chưa chốt)"]
platforms: ["Gopany Admin web (desktop)", "app.gopany.com/plan (desktop + 1 viewport hẹp)", "thông báo trình duyệt / thiết bị của chủ DN"]
devDependencies: ["số dư DN (ADM-004) có trong build + cách xem", "fault-injection lỗi ở DN thứ k", "cách gọi trực tiếp / mã lỗi (Q-07)", "nguồn dữ liệu /plan (CH-ADM-034)", "seed gói / DN / chủ DN / 356 DN Free", "kênh đẩy thử + 5 trạng thái chủ DN", "giới hạn lưu Điểm (CH-ADM-031)"]
pmBaDependencies: ["công thức số người dùng đã mua (Q-01)", "tràn số dư (Q-02)", "ghi đè mua lẻ / điều chỉnh tay / khoản chờ (Q-03)", "giao dịch điểm vs nhật ký (Q-04)", "thứ tự phát hành ADM-003 / 004 (Q-05)", "đồng thời (Q-06)", "DN khoá (Q-10)"]
discrepanciesForBA: ["ví dụ A003:223 vs AC A003:458", "DL2 vs QT16 (dán / chặn ký tự)", "ngay vs 1 phút (A003:295/445 vs :543)", "'số dư theo gói' vs PU-01 / điều chỉnh tay / khoản chờ", "nhật ký hoạt động vs giao dịch điểm ADM-004"]
knownRules: 16            # QT05, QT06 tham chiếu
ac: 39
exceptions: 11
clear: 26                 # Đ-01..Đ-26
questions:
  total: 58                 # Q-01..Q-58: Q-01..Q-22 (§6) + Q-23..Q-58 mới từ Phase 3 (đã gộp, xem `test-cases/ADM-003.md` mục "Câu hỏi cần chốt")
  important: [Q-01, Q-02, Q-03, Q-04, Q-05, Q-06, Q-07, Q-08, Q-09, Q-10]
  notImportant: [Q-11, Q-12, Q-13, Q-14, Q-15, Q-16, Q-17, Q-18, Q-19, Q-20, Q-21, Q-22, "Q-23..Q-58"]   # Q-23..Q-58 (36 câu) không chặn toàn cục; một số chỉ chặn một phần case ("MỘT PHẦN" trong bảng Q của file case)
  devOpenInDOC08: [CH-ADM-031, CH-ADM-032, CH-ADM-033, CH-ADM-034]   # DOC08:48-51 -> Q-02, Q-11, Q-07, Q-08, Q-09
  blockingWholeFeature: []
assumptions: [GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-07, GA-08, GA-09, GA-10, GA-11, GA-12, GA-13, GA-14, GA-15, GA-17]   # GA-01…15 đã duyệt (Hồng 12/12/2026, sau Phase 1); GA-17 (mới từ Phase 3) đã duyệt (Hồng 2026-12-12): hồi quy "giữ nguyên" = khớp ảnh baseline bản trước ADM-003 → R1-R4 + R6 hồi quy (13 case) + vế chữ của [DGGD_157] tính phủ
assumptionsPendingApproval: [GA-16]   # chờ BA (Hồng giữ chờ 2026-12-12); [DGGD_297] giữ nhóm A nhưng "KHÔNG tính phủ"
crossImpact:
  ADM-004: "Q-03/04/05/06/13/16; khoản chờ hiệu lực A004:569; giao dịch điểm A004:393; Free 30 ngày A004:318"
  ADM-002: "gói đổi kỳ không tự đổi điểm (A003:524); kỳ trống = không giới hạn (A002:355)"
  ADM-005: "QT06 trỏ ADM-005; đổi số điểm tác vụ không gửi thông báo (A005:233)"
  GONI: "US3/US4 chưa có khái niệm điểm; hạn mức theo tài khoản vs điểm theo workspace -> rà lại khi ADM-006 có spec (US4:126, :146-147; US3:58)"
splitParts: "8 part (P1..P8; P8 = hồi quy R1-R6 + a11y + exploratory + perf-smoke + E2E gộp). Kết quả thực tế sau gộp: 358 case (261 A / 97 B) — P1 53, P2 48, P3 44, P4 45, P5 46, P6 44, P7 32, P8 46; ID giữ nguyên dải part, không đánh lại (xem `test-cases/_parts-ADM-003/ID-MAP.md`)"
reason: "Sửa Điểm GOni của gói đặt lại (ghi đè, không hoàn tác) số dư điểm của mọi doanh nghiệp đang dùng gói trong một giao dịch, kèm nhật ký + thông báo — data-integrity (hard gate theo nghĩa chặt); nghiệm thu chính là E2E Admin -> trang chọn gói app -> chuông / đẩy (cross-service-e2e) và đặt lại chỉ chạm đúng DN / chủ DN chỉ nhận thông báo DN mình (multi-tenant-isolation, theo diễn giải; spec có hẳn mục thay cho Multi-tenant Isolation). Thêm security-test (quyền Quản lý gói dịch vụ), regression-scope (màn Gói dịch vụ, /plan, chuông / đẩy), flaky-risk (async, gộp 5 phút, race) -> 6 flag, high-risk dù hard gate đọc chặt hay rộng."
nextAction:
  - "Parent áp quyết định thường trực của Hồng (nếu còn hiệu lực) -> qa-test-planner (Phase 2) với intake này; plan nêu rõ ma trận seed §9, GA-01..GA-15, bất biến GA-06 (số dư = Điểm × số người dùng), yêu cầu Dev §10, chia 7 part. Nếu không còn -> DỪNG, hỏi Hồng xác nhận scope + diễn giải 3 hard gate (nhất là cross-service-e2e, multi-tenant-isolation) + duyệt GA."
  - "Gửi BA: §5 (5 vênh) + 10 Q trọng yếu (ưu tiên Q-05, Q-01, Q-03, Q-04); gửi Dev: Q-02, Q-07, Q-08, Q-09 (CH-ADM-031..034 vẫn Mở) + Q-05 (môi trường)."
  - "Báo run ADM-004 (CDGG): khoản chờ hiệu lực, giao dịch điểm 'Đặt lại theo gói', Free 30 ngày (§8.1). Báo run ADM-002: 1 case chéo đổi kỳ không đổi điểm. KHÔNG sửa file của feature khác."
```

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-12-12 | QA (qa-intake-classifier) | Tạo intake ADM-003 từ đặc tả v1.2 (16 Quy tắc, 11 Ngoại lệ, 39 AC checkbox, PU-01) + docs 05 / 07 / 08 + Nguồn/ + ADM-004 / 002 / 005 (phần dẫn) + GONI US3 / US4 / US7 / US8 (hạn mức). Lane high-risk (6 flag; 3 hard gate: data-integrity chặt, cross-service-e2e + multi-tenant-isolation theo diễn giải), 26 Đ, 22 Q (10 trọng yếu, 12 không), 15 GA, 5 vênh gửi BA. Đề xuất 7 part, ước 290-365 case. |
| 2026-12-12 | QA (qa-test-case-writer, gộp Phase 3) | Thêm Q-23…Q-58 (§6, mới từ Phase 3), mở rộng Q-19, đóng Q-P5-01 theo `A003:224`; thêm GA-16, GA-17 (§7, chờ Hồng duyệt). Không sửa phần khác. |
| 2026-12-12 | QA (qa-test-case-writer) | Ghi nhận quyết định Hồng 2026-12-12: **GA-17 đã duyệt** (hồi quy "giữ nguyên" = khớp ảnh baseline bản trước ADM-003 → 13 case hồi quy + vế chữ của [DGGD_157] tính phủ); **GA-16 chờ BA** ([DGGD_297] vẫn KHÔNG tính phủ). Sửa tiêu đề §7, mục "GA mới từ Phase 3", YAML `assumptions` (thêm GA-17) / `assumptionsPendingApproval` (còn GA-16). |
