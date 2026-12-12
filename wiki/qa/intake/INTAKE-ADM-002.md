---
featureId: ADM-002
caseCode: KYTT
title: "[ADM-002] Kỳ thanh toán (Gopany Admin web › Gói & thanh toán › Kỳ thanh toán)"
sourceDoc: "tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 002 - Kỳ thanh toán - thanhnt - 12-12-2026.md (v1.1, 12/12/2026, Status 'Chờ dev', Dev chưa giao; 718 dòng; 18 Quy tắc, 18 Ngoại lệ, 9 toast TB-01…09, 53 tiêu chí nghiệm thu mục 11; mục 14 không còn câu hỏi nghiệp vụ mở; 8D / 9 = N/A)"
specDependencies: "docs/00–08 (đọc phần ADM-002) · Nguồn/ Trả lời câu hỏi Kỳ thanh toán · Phiếu hỏi dev ADM-002 (và bản 'ADM-002 và ADM-003') · Kiểm chứng Gopany Admin · Reverse Gói dịch vụ REPORT (ADM-001, chỉ ngữ cảnh) · so rà chéo ADM-003 / ADM-004 / ADM-005"
uiReference: "Prototype HTML tailieu/Gopany-App/Gopany-App/prototype/ADM-002 - Kỳ thanh toán - prototype.html (đã đối chiếu bằng grep chữ / hành vi). 5 ảnh prototype/anh/*.jpg CHƯA xem được (công cụ đọc báo 'không tồn tại' do tên file tiếng Việt khác chuẩn Unicode) — kiểm bố cục / màu dựa vào mô tả chữ spec + HTML. Chưa có file thiết kế (A002:33, :486)"
outline: "chưa có đường dẫn"
createdBy: QA
createdAt: 2026-12-12
updatedBy: QA
updatedAt: 2026-12-12
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực → tiếp Phase 2–3 shift-left
lane: high-risk
---

# INTAKE — ADM-002 Kỳ thanh toán (Gopany Admin web)

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case. Mọi nhận định bám `wiki/RISK_LANES.md:165-182` (§ Lanes — QA).
> **Quy ước trích dẫn:** `A002:<dòng>` = file đặc tả ADM-002 (QT nn ở dòng 342–376: QT01 :342 · QT02 :343 · QT03 :344 · QT04 :345 · QT05 :346 · QT06 :347 · QT07 :348 · QT08 :354 · QT09 :355 · QT10 :356 · QT11 :357 · QT12 :358 · QT13 :359 · QT14 :367 · QT15 :368 · QT16 :369 · QT17 :370 · QT18 :376; Ngoại lệ NL01–NL18 ở dòng 315–332; toast TB-01…TB-09 ở dòng 546–554; tiêu chí nghiệm thu mục 11 ở dòng 586–661; Luồng chính :84–228; Luồng phụ 01–05 :250–307). `A003:` / `A004:` / `A005:` = đặc tả ADM-003/004/005 cùng thư mục. `DOCnn:<dòng>` = `docs/nn-*.md` (08 = sổ câu hỏi CH-…). `NG-TL:` = `Nguồn/…Trả lời câu hỏi Kỳ thanh toán - thanhnt.md`; `NG-PH:` = `Nguồn/…Phiếu hỏi dev - ADM-002.md`; `NG-KC:` = `Nguồn/…Kiểm chứng Gopany Admin - thanhnt.md`; `RPT:` = `Nguồn/…Reverse Gói dịch vụ - REPORT.html` (ADM-001). **Mã AC:** mục 11 của spec KHÔNG đánh số → QA gán `AC01…AC53` theo thứ tự dòng (bảng §2.3) để truy vết; số này là mã của QA, không phải của BA.
> **Quy ước project đã áp dụng (như các INTAKE khác):** (1) Không FEAT spine, không `.project-config.yml` → config inline (brief `wiki/qa/features/ADM/_brief-orchestrator.md`); featureId = `ADM-002`, mã case = `KYTT`, tiền tố trích `A002:`; không claim, không tick FEAT §4.4. (2) Spec thuần nghiệp vụ (8D, 9 = N/A, CH-CHUNG-003) → **không có contract API / mã lỗi kỹ thuật** (CH-CHUNG-002 mở); QA không bịa. (3) PC-SP-01: thao tác thành công KHÔNG hiện toast (A002:100, :126, :135, :140, :539, :575, :647) — bản dev Gói dịch vụ còn toast thì kỳ vọng đúng spec vẫn là không có. (4) Không có đoạn 🔴 / ⏳ trong chính spec ADM-002; các ⏳ nằm ở `docs/08` (CH-ADM-013/014/015 + CH-CHUNG-002, loại Kỹ thuật, "Mở"). (5) Case phụ thuộc Q chưa chốt → Expected `Chờ Q-nn` (Note "KHÔNG tính phủ"); Q chặn rộng → GA minh bạch, không `Chờ` hàng loạt. (6) Không nạp `qa-testcase-mobile`; case bảo mật mô tả bằng lời, KHÔNG viết payload nguyên dạng. (7) Cột Error Code để trống. (8) Không đọc danh sách CẤM của brief mục 5.

## 1. Nguồn và AC-source (B1)

### 1.1 AC-source — KHÔNG `blocked-no-ac`

- **AC-source = ADM-002**: 18 Quy tắc (`A002:342-376`), 18 Ngoại lệ (`A002:315-332`) + 9 toast (`A002:546-554`), Luồng chính + 5 Luồng phụ (`A002:84-307`), tiêu chí nghiệm thu mục 11 (**53 mục** — brief ghi "~56", đếm thực tế theo từng checkbox = 53, `A002:587-661`), 10B–10H (bảng cột, form, phản hồi, quyền, điều không được làm). Chữ hiển thị nằm nguyên văn trong dấu "…" → đủ suy ra kỳ vọng.
- **Tình trạng spec:** v1.1, `Status: Chờ dev`, `Dev assignee: Chưa giao`, `Sprint: Chưa xếp` (`A002:26-30`) → **bản dev `admin.gopany.test` hiện CHƯA có màn Kỳ thanh toán** (NG-KC chỉ quan sát Gói dịch vụ cũ). Chỉ có prototype HTML + 5 ảnh để duyệt luồng (`A002:33`, `:718`). Chưa có file thiết kế → không kiểm được màu / khoảng cách theo design, chỉ kiểm chữ + hành vi. **Thiết kế case trên spec; thực thi `Blocked (Chờ build)`** (Q-01, GA-01).
- **Mục 12 Ngoài phạm vi → không viết case:** đổi form Gói dịch vụ (ô Chu kỳ → ô Kỳ thanh toán, nhãn giá, lọc gói theo kỳ) thuộc ADM-001 chưa có spec (`A002:669`); app khách hiển thị gói theo kỳ mới / gia hạn theo số tháng (`A002:670`); kỳ theo ngày/tuần, kỳ > 12 tháng; kéo thả; khôi phục kỳ đã xoá; giá riêng theo kỳ (`A002:671-674`). **Nhưng** 6 tiêu chí có điểm chạm ADM-001 / app khách (AC05, AC20, AC23, AC24, AC26, AC50) phải viết theo chữ spec và ghi precondition "form Gói đã đổi / seed gói gắn kỳ" (Q-01, Q-09).
- **Quy tắc không có AC riêng (case ghi Trace "Quy tắc nn", nhóm A, Expected khẳng định đúng chữ spec):** **QT03** (chọn từ ô 1–12, không gõ tay — chỉ gián tiếp qua AC03, AC09), **QT07** (Trạng thái mặc định Đang dùng — bước 4 `A002:95`, không AC). **Quy tắc có vế không AC:** QT01 (trim đầu cuối, giữ nguyên hoa thường), QT09 (không có bản ghi "Không giới hạn" — chỉ AC50 phủ Free để trống), QT10 (dòng phụ hộp thoại "Hiện sau giá gói: 168.000 đ / <Tên>" cập nhật khi gõ `A002:521`), QT13 (đếm cả Đang bán lẫn Ngừng bán — AC20 chỉ gián tiếp), QT14 (6 kiểu sắp xếp ngoài "Số tháng giảm", phân trang 12/trang, chân trang "1–n / N kỳ thanh toán", chia sẻ đường dẫn `A002:261`), QT15 ("Thêm/Sửa/Xoá đều cần thêm Xem"; "hệ thống kiểm quyền ở mọi API"), QT16 (đối tượng "Kỳ thanh toán #<mã>", chỉ ghi trường đổi — AC40 phủ), QT17 (không thùng rác), 10C (Esc / × đóng, bấm ra ngoài KHÔNG đóng, Enter = nút chính, kiểm khi rời ô, ô Tên chọn sẵn toàn bộ chữ khi Sửa `A002:282`), Luồng phụ 02 (Sao chép link, Mở toàn trang, Đóng), NL02/NL12 "ghi nhật ký lỗi hệ thống" (log kỹ thuật).
- **Ghi ngày đọc 12/12/2026 trong plan** (spec v1.1 cùng ngày; có thể đổi khi dev trả lời CH-ADM-013/014/015).

### 1.2 Tài liệu liên quan đã đọc (chỉ phần dẫn)

| Tài liệu | Dùng để |
|---|---|
| `docs/08` (`DOC08:15-32`) | CH-ADM-001…012 + CH-CHUNG-001 **Đã trả lời** (nghiệp vụ, khớp spec — Đ-19); **CH-ADM-013, 014, 015 + CH-CHUNG-002 = "Mở", loại Kỹ thuật, người trả lời = dev** (⏳ chưa trả lời, cột Trả lời của phiếu trống: `NG-PH:10-13`) |
| `docs/05` (`DOC05:22`, `:28-29`, `:33`) | RB01 chặn xoá kỳ khi còn ≥ 1 gói (Đang bán / Ngừng bán); RB02 chặn sửa Số tháng khi còn gói; RB03 trùng Tên / Số tháng, quá 12 kỳ. Ghi chú `DOC05:29` còn ghi "(409)" dù spec thuần nghiệp vụ |
| `docs/04` (`DOC04:9-10`) | Kỳ thanh toán tối đa 12 bản ghi; Gói dịch vụ có trường mới `Kỳ thanh toán` thay `Chu kỳ` |
| `docs/07` (`DOC07:10`) | ADM-002: 9 toast, **không có thông báo đẩy** (khớp `A002:580`) |
| `docs/01` §8 (`DOC01:131-135`) | Quy ước chung: đăng nhập SSO, vai trò, kiểm quyền mọi thao tác, toast chỉ cho lỗi 8 giây, Nhật ký hoạt động loại *Thay đổi dữ liệu* |
| `docs/02` (`DOC02:22-24`) | Thuật ngữ: Kỳ thanh toán ≠ Chu kỳ (trường cũ), Đang dùng / Ngừng dùng ≠ Đang bán / Ngừng bán |
| `NG-TL` (CH-ADM-001…012, CH-CHUNG-001) | Trả lời nguyên văn của thanhnt — đối chiếu từng QT |
| `NG-KC:8-9` | Bản dev: vai trò (Admin, PO, Tester) + quyền có mã nhóm theo phân hệ; Nhật ký hoạt động có **hai loại** *Yêu cầu ghi* và *Thay đổi dữ liệu* (xem Đ-14) |
| `RPT` (ADM-001, hiện trạng) | Form gói hiện: Chu kỳ Theo tháng / Theo năm / Không chu kỳ, **mặc định Theo tháng** (`RPT:256`); lọc danh sách gói Mọi chu kỳ / Theo tháng / Theo năm (`RPT:207`, `:211`); Free = null (`RPT:259`) — xem §4.4 |
| Prototype HTML | Đối chiếu: nút "+ Thêm kỳ" khoá + tooltip "Đã đủ 12 kỳ, mỗi số tháng một kỳ." (`prototype:218`), số tháng đã dùng mờ kèm tên kỳ (`:251`), bộ đếm n/50, n/255 (`:266`), dòng phụ "Hiện sau giá gói" (`:266`), toast 8 giây tối đa 5 (`:207`), "Mỗi trang" 12 / 24 (`:172`) |
| Wiki `GONI-US3/US4`, `tailieu/[GONI] US3/US4` | Grep "kỳ thanh toán / billing / gói dịch vụ" → **0 kết quả**; "kỳ" ở ChatGoni là khung 5 giờ, khác nghĩa → không ảnh hưởng |

## 2. Trục truy vết

### 2.1 Quy tắc nghiệp vụ (trục chính) — 18

| QT | Nội dung rút gọn | Dòng | AC phủ trực tiếp |
|---|---|---|---|
| QT01 | Tên bắt buộc 1–50 ký tự sau trim đầu/cuối; lưu đúng hoa thường | `A002:342` | AC06, AC08, AC52 (vế trim / giữ chữ không AC) |
| QT02 | Không trùng tên; so sánh sau trim, không phân biệt hoa thường; áp cho mọi kỳ kể cả Ngừng dùng | `A002:343` | AC07 |
| QT03 | Số tháng bắt buộc, chọn 1–12 trong ô chọn, không gõ tay | `A002:344` | **không AC** (AC03, AC09 gián tiếp) |
| QT04 | Không trùng Số tháng kể cả Ngừng dùng → tối đa 12 kỳ; đủ 12 thì khoá "Thêm kỳ" | `A002:345` | AC03, AC04, AC10 |
| QT05 | Thứ tự ≥ 1 số nguyên, được trùng; mặc định = max + 1 (rỗng → 1); cùng thứ tự xếp Tên A→Z | `A002:346` | AC02, AC11, AC12 |
| QT06 | Mô tả ≤ 255; rỗng lưu rỗng, hiển thị "—" | `A002:347` | AC13, AC53 |
| QT07 | Trạng thái mặc định khi thêm = Đang dùng | `A002:348` | **không AC** (bước 4 `A002:95`) |
| QT08 | Ô Kỳ trong form Gói chỉ liệt kê kỳ Đang dùng theo QT05; gói gắn kỳ nay Ngừng dùng giữ kỳ, sửa gói hiện "(Ngừng dùng)" và chỉ đổi sang kỳ Đang dùng | `A002:354` | AC05, AC26 (ADM-001) |
| QT09 | Gói để trống ô Kỳ = không giới hạn thời gian; không có bản ghi "Không giới hạn" | `A002:355` | AC50 (một phần) |
| QT10 | Nhãn sau giá = "/ " + Tên kỳ nguyên chữ ("168.000 đ / Theo quý"); gói không kỳ không có nhãn | `A002:356` | AC23 |
| QT11 | Gói trỏ tới kỳ, không chép tên: đổi Tên kỳ → nhãn giá mọi gói đổi ngay, kể cả app khách | `A002:357` | AC23 |
| QT12 | Kỳ có Số gói đang dùng > 0: 🚫 không xoá (RB01), 🔒 không đổi Số tháng (RB02); Tên / Trạng thái / Thứ tự / Mô tả vẫn sửa | `A002:358` | AC24, AC25, AC30, AC32, AC33, AC46 |
| QT13 | Số gói đang dùng đếm mọi gói gắn kỳ, cả Đang bán lẫn Ngừng bán; tính lại mỗi lần đọc | `A002:359` | AC20 (gián tiếp) |
| QT14 | Danh sách: tìm theo tên, lọc Trạng thái, 6 kiểu sắp xếp, 3 kiểu xem, phân trang 12 / trang; tìm-lọc-sắp xếp trên đường dẫn, kiểu xem lưu ở trình duyệt | `A002:367` | AC14–AC19 |
| QT15 | 4 quyền (Xem / Thêm / Sửa / Xoá); Thêm/Sửa/Xoá đều cần thêm Xem; kiểm quyền ở mọi API | `A002:368` | AC34–AC38, AC42 |
| QT16 | Mọi thêm / sửa / xoá / chuyển trạng thái ghi Nhật ký hoạt động *Thay đổi dữ liệu*: hành động, người, thời gian, "Kỳ thanh toán #<mã>", bảng Trường · Trước · Sau (chỉ trường đổi; tạo: cột Sau đủ; xoá: cột Trước đủ) | `A002:369` | AC27, AC31, AC39–AC41 |
| QT17 | Xoá hẳn, không khôi phục; chỉ xoá khi Số gói đang dùng = 0 | `A002:370` | AC29 |
| QT18 | Phát hành tạo sẵn 2 kỳ Tháng (1, thứ tự 1, Đang dùng) và Năm (12, thứ tự 2, Đang dùng); gói chu kỳ tháng → Tháng, năm → Năm, không chu kỳ → để trống | `A002:376` | AC50 |

**Độ phủ:** 16 / 18 QT có ≥ 1 AC (QT03, QT07 không); các vế không AC liệt kê ở §1.1 + §2.4.

### 2.2 Ngoại lệ (18) và toast (9)

| NL | Tại bước | Kịch bản | Toast / UI | AC phủ |
|---|---|---|---|---|
| NL01 | 1a | Thiếu quyền Xem | Trang "Không có quyền truy cập"; mục ẩn ở sidebar | AC34 |
| NL02 | 2f | Không tải được danh sách | "Không tải được danh sách kỳ thanh toán." + **Thử lại**; ô tìm / lọc giữ | AC19 |
| NL03 | 3a | Đủ 12 kỳ | Nút khoá + tooltip | AC04 |
| NL04 | 5a · 2d3a · 2e3a | Huỷ / Esc / × (hoặc ra ngoài hộp thoại xác nhận) | Đóng, không lưu, không hỏi lại | — (Đ-02) |
| NL05 | 5b · 2d5b · 2e4c | Mất kết nối khi lưu / xoá | TB-01 (thêm, sửa) / TB-08 (xoá) | AC44 |
| NL06–NL11 | 6a–6f · 2d4a | Tên trống / trùng; chưa chọn số tháng; số tháng trùng; thứ tự sai; quá 50 / 255 | Lỗi tại chỗ (chữ nguyên văn `A002:206-221`) | AC06–AC13 |
| NL12 | 7a · 2d5b · 2e4c · 2e2a11a | Lỗi hệ thống | TB-02 / TB-08 / TB-09 | AC45, AC47, AC48 |
| NL13 | 7b · 2d5c · 2e4d | Mất quyền Thêm / Sửa / Xoá khi hộp thoại mở | TB-03; hộp thoại đóng; nút ẩn | AC38 |
| NL14 | 2e2a | Xoá kỳ có ≥ 1 gói | Hộp thoại chặn (N gói; nút Đóng / Chuyển sang Ngừng dùng) | AC30, AC32 |
| NL15 | 2c2a · 2d5a · 2e4b | Kỳ không còn tồn tại | Chi tiết "…không tồn tại hoặc đã bị xoá." / TB-05 / TB-07 | AC22, AC28, AC49 |
| NL16 | 2d4b | Đổi số tháng đúng lúc kỳ vừa có gói | TB-04; Số tháng về cũ + khoá | AC46 |
| NL17 | 2e4a | Kỳ vừa có gói trong lúc hộp thoại xoá mở | TB-06; hộp thoại đóng; Số gói cập nhật | AC33 |
| NL18 | 2b2a | Tìm / lọc không ra | "Không có kỳ phù hợp" + **Xoá bộ lọc** | AC18 |

**Nhánh KHÔNG có ngoại lệ trong spec (xem Đ-04, Q-08):** thao tác "Chuyển sang Ngừng dùng" (2e2a1) chỉ có nhánh lỗi hệ thống (2e2a11a) — thiếu mất quyền Sửa lúc bấm, kỳ đã bị xoá, số gói vừa về 0, mất kết nối riêng; phiên đăng nhập hết hạn giữa chừng; thu hồi quyền **Xem** khi đang ở màn.

### 2.3 Tiêu chí nghiệm thu (mục 11) → QT / NL — mã `AC01…AC53` do QA gán

| AC | Kịch bản rút gọn | Dòng | QT / NL |
|---|---|---|---|
| AC01 | Thêm "Quý", 3 tháng, Đang dùng, mô tả trống → đóng, thẻ "Quý · 3 tháng", đếm +1, mở bảng chi tiết | :587 | luồng chính 1–8; QT01, 03, 07 (Đ-06) |
| AC02 | Thứ tự điền sẵn: 1,2,2,7 → 8; chưa có kỳ → 1 | :588 | QT05 |
| AC03 | Có kỳ 1 và 12 tháng → "1 tháng — Tháng", "12 tháng — Năm" mờ, không chọn | :589 | QT04; 8B |
| AC04 | Đủ 12 kỳ → "+ Thêm kỳ" khoá, tooltip | :590 | NL03, QT04 |
| AC05 | Thêm kỳ Đang dùng → thấy trong form tạo Gói theo thứ tự; Ngừng dùng → không | :591 | QT08 (ADM-001) |
| AC06 | Tên chỉ khoảng trắng → "Tên kỳ không được để trống." | :594 | QT01, NL06 |
| AC07 | Có "Quý", thêm "quý " → "Tên kỳ đã tồn tại. Vui lòng nhập tên khác." | :595 | QT02, NL07 |
| AC08 | Gõ 51 ký tự → dừng 50, "50/50"; dán 51 → "Tên kỳ quá 50 ký tự. Vui lòng rút gọn." | :596 | QT01, NL11 (Q-03) |
| AC09 | Không chọn Số tháng → "Số tháng chưa chọn. Vui lòng chọn từ 1 đến 12." | :597 | QT03, NL08 |
| AC10 | 2 admin cùng thêm kỳ 6 tháng, người lưu sau → "Số tháng đã có kỳ khác…"; chỉ 1 kỳ 6 tháng | :598 | QT04, NL09 (Q-02, Q-04) |
| AC11 | Thứ tự 0, −1, 1.5, trống → "Thứ tự không hợp lệ. Vui lòng nhập số nguyên từ 1." | :599 | QT05, NL10 |
| AC12 | Cùng thứ tự 2, "Quý" và "Nửa năm" → "Nửa năm" đứng trước | :600 | QT05 |
| AC13 | Mô tả dừng 255; dán 256 → báo quá độ dài, không lưu | :601 | QT06, NL11 |
| AC14 | Gõ "quy" → chỉ "Quý"; tải lại vẫn giữ | :604 | QT14 (Đ-08) |
| AC15 | Lọc Ngừng dùng → chip "Ngừng dùng ×"; **Xoá tất cả** → đủ danh sách | :605 | QT14 |
| AC16 | Sắp xếp "Số tháng giảm dần" → 12, 6, 3, 1 | :606 | QT14 |
| AC17 | Chọn kiểu Bảng, tải lại → vẫn Bảng | :607 | QT14 |
| AC18 | Tìm "xyz" → "Không có kỳ phù hợp" + **Xoá bộ lọc** | :608 | NL18 |
| AC19 | Lỗi hệ thống khi tải → "Không tải được danh sách kỳ thanh toán." + **Thử lại** | :609 | NL02 |
| AC20 | Bấm "Tháng" có 5 gói → bảng chi tiết 5 dòng gói; bấm dòng mở chi tiết gói | :612 | luồng phụ 02; QT13 |
| AC21 | **Mở toàn trang** → trang chi tiết riêng, **Về danh sách** | :613 | 2c3 |
| AC22 | Mở đường dẫn kỳ đã xoá → "Kỳ thanh toán không tồn tại hoặc đã bị xoá." + **Về danh sách** | :614 | NL15 |
| AC23 | Sửa Tên "Quý" → "Theo quý" → mọi nơi đổi; gói hiện "168.000 đ / Theo quý" trên app khách | :617 | QT10, QT11 (Q-09) |
| AC24 | Kỳ 5 gói → Số tháng khoá + chú thích "Kỳ đang được 5 gói dịch vụ sử dụng nên không đổi được số tháng." | :618 | QT12, 2d2 |
| AC25 | Kỳ chưa có gói → đổi Số tháng 3 → 4 lưu được | :619 | QT12 |
| AC26 | Chuyển kỳ có gói sang Ngừng dùng → lưu; gói cũ giữ kỳ; form tạo gói không còn; form sửa gói cũ hiện "<Tên> (Ngừng dùng)" | :620 | QT08, QT12 |
| AC27 | **Lưu kỳ** khi không đổi gì → đóng, không nhật ký mới | :621 | LP03 `A002:286`, QT16 |
| AC28 | Người khác xoá kỳ khi mình đang sửa → TB-05, đóng, tải lại danh sách | :622 | NL15 |
| AC29 | Kỳ 0 gói → hộp thoại xác nhận → xoá; mở lại đường dẫn → không tồn tại | :625 | LP04; QT17 |
| AC30 | Kỳ 5 gói → hộp thoại chặn "Kỳ đang được 5 gói…"; không có nút xoá | :626 | NL14, QT12 |
| AC31 | Chuyển Ngừng dùng ở hộp thoại chặn → đóng; nhật ký "Sửa Kỳ thanh toán" Đang dùng → Ngừng dùng | :627 | LP05; QT16 |
| AC32 | Kỳ đã Ngừng dùng có gói → hộp thoại chặn chỉ **Đóng** | :628 | NL14 |
| AC33 | Hộp xoá mở, người khác gắn kỳ vào gói, bấm xoá → TB-06; kỳ còn | :629 | NL17 |
| AC34 | Không có Xem → ẩn mục; mở đường dẫn → "Không có quyền truy cập" | :632 | NL01, QT15 |
| AC35 | Xem, không Thêm → không thấy "+ Thêm kỳ" | :633 | QT15, 10E |
| AC36 | Xem, không Sửa → không thấy "Sửa kỳ"; hộp chặn chỉ Đóng | :634 | QT15, 10E |
| AC37 | Xem, không Xoá → không thấy "Xoá" | :635 | QT15, 10E |
| AC38 | Gỡ quyền update khi hộp Sửa mở, bấm Lưu → TB-03, đóng | :636 | NL13 |
| AC39 | Thêm kỳ → nhật ký "Tạo Kỳ thanh toán", "Kỳ thanh toán #<mã>", cột Sau đủ 5 trường | :639 | QT16 |
| AC40 | Sửa Tên + Thứ tự → "Sửa Kỳ thanh toán", bảng Thay đổi đúng 2 dòng Trước / Sau | :640 | QT16 |
| AC41 | Xoá kỳ → "Xoá Kỳ thanh toán", cột Trước đủ 5 trường; dòng nhật ký còn sau xoá | :641 | QT16; 8C `A002:465` |
| AC42 | Cấu hình toàn hệ thống: tài khoản SSO không vai trò quản trị không xem / sửa được | :644 | QT15, 10E; `A002:643` |
| AC43 | Thêm / sửa / xoá / chuyển Ngừng dùng thành công → **không** toast | :647 | PC-SP-01, 10D |
| AC44 | Ngắt mạng, bấm Thêm kỳ → TB-01 (Lỗi, 8 giây, dữ liệu còn) | :648 | NL05 |
| AC45 | Lỗi hệ thống khi thêm → TB-02, hộp thoại giữ dữ liệu | :649 | NL12 |
| AC46 | Đổi Số tháng đúng lúc kỳ vừa có gói → TB-04, Số tháng về cũ + khoá | :650 | NL16 |
| AC47 | Lỗi hệ thống khi xoá → TB-08, kỳ còn | :651 | NL12 |
| AC48 | Lỗi hệ thống khi Chuyển Ngừng dùng → TB-09, hộp chặn còn | :652 | NL12 |
| AC49 | Xoá kỳ đã bị người khác xoá → TB-07, tải lại | :653 | NL15 |
| AC50 | Sau phát hành: Tháng (1, thứ tự 1) + Năm (12, thứ tự 2) Đang dùng; gói tháng→Tháng, năm→Năm, Free→trống; tổng khớp trước phát hành | :656 | QT18, QT09 |
| AC51 | Bấm **Thêm kỳ** hai lần liên tiếp → chỉ tạo 1 kỳ | :659 | 10C (khoá nút khi gửi) |
| AC52 | Tên "Quý ⭐" → lưu được, "tính đúng 6 ký tự" | :660 | QT01 (**Đ-01 / Q-03**) |
| AC53 | Mô tả trống → chi tiết "—" | :661 | QT06 |

### 2.4 Vế không có AC (viết đủ, nhóm A theo chữ spec; nhóm B chỉ phần phụ thuộc Q)

- **Hộp thoại Thêm / Sửa (10C `A002:527-531`):** thứ tự ô; ghi chú đầu hộp thoại "Gói dịch vụ chọn kỳ từ danh mục này. Kỳ Ngừng dùng không hiện khi tạo hoặc sửa gói."; con trỏ ở ô Tên; ô Tên chọn sẵn toàn bộ chữ khi Sửa; kiểm khi rời ô; nút chính khoá lúc gửi; **bấm ra ngoài KHÔNG đóng**, Esc / × đóng; Enter trong ô một dòng = nút chính; gợi ý "VD: Tháng, Quý, Năm"; dòng phụ "Hiện sau giá gói: 168.000 đ / <Tên>" cập nhật khi gõ; hint "Gói đang dùng kỳ này giữ nguyên; kỳ không hiện khi tạo hoặc sửa gói khác." khi chọn Ngừng dùng ở kỳ có gói (`A002:121`).
- **Danh sách (LP01):** tìm so khớp một phần Tên, không phân biệt hoa thường và dấu, debounce 300 ms; "Đang lọc:" + chip + **Xoá tất cả**; chân trang "1–n / N kỳ thanh toán"; 3 kiểu xem (thẻ Lưới 3 cột: Tên đậm · "<số tháng> tháng · Thứ tự <n>" · Mô tả một dòng · "<n> gói đang dùng" + chấm trạng thái; Danh sách; Bảng 7 cột `A002:500-508`); skeleton khi tải; rê chuột; mở lại đường dẫn → đúng kết quả (`A002:261`); trạng thái trống 2a "Chưa có kỳ thanh toán nào" + **+ Thêm kỳ**.
- **Chi tiết (LP02 `A002:271-272`):** bảng bên phải: tiêu đề tên kỳ, "Kỳ #<mã> · <số tháng> tháng", nhóm Thông tin kỳ (Trạng thái, Số tháng, Thứ tự, Mô tả, Ngày tạo, Cập nhật lần cuối), nhóm Gói đang dùng kỳ này (Tên gói · chấm Đang bán / Ngừng bán; rỗng: "Chưa có gói dịch vụ nào dùng kỳ này."), nút Sao chép link / Mở toàn trang / Đóng; chân bảng **Xoá**, **Sửa kỳ**; trang riêng có breadcrumb "Gói & thanh toán › Kỳ thanh toán › Chi tiết kỳ".
- **State machine (§7 `A002:384-389`):** Đang dùng ↔ Ngừng dùng (chỉ qua Sửa); Thêm kỳ chọn Ngừng dùng ngay; kỳ Ngừng dùng → Đang dùng "có lại trong ô chọn của form gói" (không AC); xoá từ cả 2 trạng thái.
- **Dữ liệu:** Ngày tạo / Cập nhật lần cuối `hh:mm dd/mm/yyyy` giờ Việt Nam (`A002:419-420`); Bảng cột Ngày tạo `dd/mm/yyyy` (`A002:508`); "Cập nhật lần cuối đổi mỗi lần lưu có thay đổi".
- **Nhật ký (8C `A002:465-466`):** người thực hiện lưu **email lúc ghi**; xoá kỳ thì dòng nhật ký giữ nguyên giá trị trước / sau cứng.
- **10H "Điều không được làm" (`A002:570-576`):** không gõ tay số tháng / số ngoài 1–12; không đổi Số tháng kỳ có gói từ bất kỳ đâu; không có bản ghi "Không giới hạn"; không chép tên kỳ vào gói; không viết thường hoá / thêm chữ vào nhãn; không toast thành công; không xoá mềm / thùng rác.
- **Hiệu năng (`A002:698-705`):** tối đa 12 kỳ; "Danh sách, chi tiết mở gần như tức thì; form gói luôn thấy danh sách kỳ mới nhất" — định tính (GA-12).

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `data-integrity` | **Có — HARD GATE** | (1) **Migration dữ liệu ban đầu QT18** (`A002:376`, `:686`, `:713`): gói cũ chu kỳ tháng/năm phải gắn đúng kỳ Tháng/Năm, gói không chu kỳ để trống, tổng khớp; "thiếu thì gói cũ mất chu kỳ" → sai nhãn giá / hạn gói đang bán. Rubric RISK_LANES nêu đích danh "migration"; rollback chỉ có chữ "gói vẫn giữ được chu kỳ cũ trong một đợt chạy ổn định" (`A002:716`), không có cách kiểm → xem Q-07. (2) **Ràng buộc toàn vẹn RB01 / RB02** (`DOC05:28-29`): không xoá kỳ / đổi Số tháng khi còn gói trỏ tới — vì đổi độ dài kỳ "làm sai giá và hạn của gói đang bán" (`A002:358`); kiểm lại tại thời điểm lưu (race NL16, NL17). (3) Duy nhất Tên / Số tháng khi hai người lưu cùng lúc — dựa vào UNIQUE ở DB là **CH-ADM-015 ⏳ dev chưa trả lời** (`DOC08:32`). (4) **Xoá hẳn không khôi phục** (QT17) — chỉ an toàn nếu chặn đúng. (5) Nhật ký trước / sau lưu cứng, còn sau xoá. Sai = gói trỏ kỳ mồ côi / sai hạn, không hoàn lại |
| `security-test` | **Có — HARD GATE** | Feature **thêm 4 quyền mới** (Xem / Thêm / Sửa / Xoá kỳ thanh toán, `A002:368`, `:685`) vào mô hình vai trò + "hệ thống kiểm quyền ở **mọi API**" + "ẩn nút chỉ để tiện" (`A002:566`) → phải test đủ ma trận quyền (UI ẩn + mở thẳng đường dẫn + API trực tiếp nếu có contract), thu hồi quyền giữa chừng (NL13), tài khoản SSO không vai trò quản trị (AC42), tên kỳ do admin nhập hiển thị ở **app khách** (rủi ro chữ độc / markup — mô tả bằng lời). Đúng rubric "đổi permission" |
| `regression-scope` | **Có** | Phát hành cùng đợt với đổi form Gói dịch vụ (ADM-001), danh sách gói, nhãn giá app khách ("/ tháng" → "/ Tháng", `A002:714`), vai trò quản trị (thêm quyền), Nhật ký hoạt động, sidebar; luồng gói / thanh toán đã ship (`A002:712-715`) |
| `cross-service-e2e` | **Có — chỉ FLAG (không châm gate)** | AC23 / AC05 / AC24 / AC26 xuyên: Admin màn Kỳ thanh toán → form Gói dịch vụ (ADM-001) → app khách (`app.gopany.com/plan` đọc gói từ nguồn khác Admin: CH-ADM-034 ⏳ của ADM-003 hỏi chung nguồn). Spec **không có contract** (8D/9 N/A), ADM-001 và app khách chưa có spec, nghiệm thu chính của ADM-002 vẫn ở màn Admin → hạ về flag. Hồng có thể nâng thành gate nếu coi "kỳ → nhãn giá app khách ngay" là nghiệm thu chính |
| `flaky-risk` | **Có** | Race 2 phiên: AC10 (cùng thêm), AC28 (xoá khi đang sửa), AC33 / NL16 (gắn gói lúc đang xoá / đổi Số tháng), debounce tìm 300 ms, toast tự tắt 8 giây, "Đang gửi" khoá nút |
| `multi-tenant-isolation` | **Không** | Spec ghi rõ "cấu hình toàn hệ thống, không chia theo doanh nghiệp" (`A002:644`); cô lập tài khoản gộp vào `security-test` (AC42) |
| `no-ac-source` | Không | §1.1 |

Số flag (ngoài `no-ac-source`): **5** (`data-integrity`, `security-test`, `regression-scope`, `cross-service-e2e`, `flaky-risk`) → **≥ 4 → lane high-risk, không phụ thuộc hard gate**. Hard gate: **2** (`data-integrity`, `security-test`) — cả hai bám trực tiếp chữ rubric (migration; đổi permission), không cần diễn giải mở rộng như GONI-US4. **Cần Hồng xác nhận:** (a) giữ `data-integrity` là gate vì migration QT18 + RB01/RB02 (rubric "không rollback được": spec có nhắc quay lại bản cũ nhưng không nói cách) — đề xuất giữ; (b) `cross-service-e2e` giữ ở mức flag; (c) phạm vi thực thi: chỉ design tới khi có build (Q-01).

**Gate high-risk:** parent áp quyết định thường trực của Hồng (2026-10-30, shift-left) nếu còn hiệu lực → tiếp Phase 2–3, case chờ Q ghi `Chờ Q-nn`, Q chặn rộng → GA; nếu không → DỪNG hỏi scope trước khi qa-test-planner.

**Test depth:** Happy / Edge / Error đủ QT01–QT18 + NL01–NL18 + AC01–AC53 + vế không AC (§2.4) + **ma trận quyền** (R0–R6) + **race 2 phiên** + **migration trên bản sao dữ liệu** + **tích hợp form Gói / app khách (có điều kiện build)** + **bảo mật black-box** + exploratory + a11y + regression (thủ công, đánh dấu candidate; automation chưa cấu hình → Phase 4/5 bỏ qua).

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC01–AC53 + QT / NL nhóm A |
| `system` | Stateful (Đang dùng ↔ Ngừng dùng ↔ xoá) + ràng buộc theo gói | State-transition kỳ × Số gói (0 / ≥ 1) × quyền (Sửa / không); biên: Tên 0 / 1 / 49 / 50 / 51, Mô tả 254 / 255 / 256, Thứ tự 0 / 1 / lớn, kỳ 11 / 12 (nút khoá) / xoá 1 → mở lại, gói 0 / 1 / N; decision table quyền {Xem, Thêm, Sửa, Xoá} × nút / đường dẫn; pairwise tìm × lọc × sắp xếp × kiểu xem |
| `e2e` | Admin kỳ → form Gói → app khách | AC05, AC23, AC24, AC26, AC50 (có điều kiện build ADM-001 / app khách — Q-01, Q-09); mở link chi tiết giữa 2 trình duyệt |
| `security-test` (black-box) | Hard gate | (1) 4 quyền × tổ hợp; mở thẳng đường dẫn khi thiếu quyền; (2) thao tác thiếu quyền qua API nếu Dev cấp contract (Q-06); (3) thu hồi quyền giữa chừng; (4) tài khoản SSO không vai trò quản trị; (5) tên / mô tả có ký tự đặc biệt hay thẻ markup (mô tả bằng lời) hiển thị như chữ thường ở danh sách / chi tiết / nhật ký / form Gói / nhãn giá (GA-11) |
| `regression` | `regression-scope` + high-risk | §7 R1–R8 |
| `exploratory` | high-risk + `flaky-risk` | Cùng sửa cùng một kỳ 2 phiên; cùng xoá; xoá-trong-lúc-gắn-gói; đổi Số tháng lúc gắn gói; phiên SSO hết hạn khi lưu; back / forward / F5 khi hộp thoại mở; nhiều tab; dán nội dung dài / nhiều dòng / ký tự lạ; Enter lặp; zoom 125–150 %; đổi vai trò khi đang mở màn |
| `a11y` | UI web mới, high-risk có UI | Hộp thoại nhận / trả focus, Esc, nhãn ô + lỗi gắn với ô (không chỉ viền đỏ), chấm Đang dùng / Ngừng dùng có chữ, nút khoá có tooltip đọc được bằng bàn phím, ô chọn Số tháng mờ đọc "đã có kỳ …", toast đọc được, thao tác hoàn toàn bằng bàn phím, tương phản (GA-12) |
| `perf-smoke` | **Không đề xuất** | Tối đa 12 kỳ, "mức dùng rất thấp, không hàng loạt, không việc tự chạy" (`A002:698-705`); chỉ ĐO & GHI thời gian mở danh sách / skeleton khi tình cờ gặp (GA-12) |

### 3.2 Skill downstream nên load

`qa-test-design` (state-transition, decision table quyền, boundary, pairwise) · `qa-test-types` · `qa-test-data` (ma trận §5, seed gói gắn kỳ, vai trò test, bản sao dữ liệu migration) · `qa-test-case-writing` (template, Trace theo QT / AC) · `qa-defect` · `qa-exit-criteria`. `qa-api-test` **chỉ khi** Dev cấp contract API kỳ (kiểm quyền "ở mọi API", RB01 / RB02 bypass, race UNIQUE; Q-06). `qa-e2e-playwright` **chỉ để thiết kế** a11y / e2e web (không chạy automation — chưa cấu hình). **Không** `qa-testcase-mobile` (cấm + web).

## 4. Điểm vênh / điểm đã rõ (Đ-xx)

Quy ước: `[Vênh]` = hai chỗ trong tài liệu nói khác nhau; `[Gap]` = tài liệu không nói, ảnh hưởng kỳ vọng; `[Đã rõ]` = đã có nguồn xác nhận (không cần hỏi); `[Ghi nhận]` = không đổi kỳ vọng nhưng cần biết.

### 4.1 Nội bộ ADM-002

| # | Loại | Nội dung | Chỗ A | Chỗ B | Câu |
|---|---|---|---|---|---|
| Đ-01 | Vênh | **AC52 "Quý ⭐" tính đúng 6 ký tự** nhưng nhìn thấy 5 ký tự (Q-u-ý-dấu cách-⭐); 6 chỉ đúng nếu ⭐ có ký tự chọn kiểu ẩn đi kèm hoặc "ý" ở dạng tổ hợp. Ảnh hưởng cách đếm biên 50 / 255 và bộ đếm "n/50" | `A002:660` | `A002:342`, `:596`, `:601` | Q-03 → GA-03 |
| Đ-02 | Vênh | Bấm **ra ngoài** hộp thoại: 10C "Thêm / Sửa **không** đóng; Esc, × đóng" ↔ NL04 / 2e3a "Huỷ, Esc, × **hoặc ra ngoài** hộp thoại xác nhận" (xác nhận xoá: ra ngoài = đóng). Hộp thoại **chặn xoá** không nói Esc / ngoài | `A002:530` | `A002:318`, `:181` | Q-16 |
| Đ-03 | Vênh | Mất kết nối: thêm / sửa → TB-01 "**Không thể kết nối.** Vui lòng thử lại."; xoá và chuyển Ngừng dùng → "**Lỗi hệ thống.**" (TB-08 / TB-09 dùng chung cho mất kết nối + lỗi hệ thống) | `A002:202-203`, `:546` | `A002:190-191`, `:178-179`, `:553-554`, `:319` | Q-08 |
| Đ-04 | Gap | "Chuyển sang Ngừng dùng" (2e2a1): chỉ có nhánh lỗi hệ thống (2e2a11a). Thiếu: mất quyền Sửa lúc bấm (TB-03 chỉ nêu cho thêm / sửa / xoá), kỳ đã bị xoá (NL15 chỉ 2c2a / 2d5a / 2e4b), số gói vừa về 0 khi hộp chặn đang mở (còn cần chuyển?) | `A002:137-141`, `:305-307` | `A002:178-180`, `:327`, `:329` | Q-08 → GA-08 |
| Đ-05 | Vênh nhẹ | Số gói = 0: Bảng hiện "—" ↔ ví dụ "0" và thẻ "<n> gói đang dùng" | `A002:507` | `A002:52-53`, `:510-511` | Q-11 |
| Đ-06 | Vênh nhẹ | AC01 "thẻ 'Quý · 3 tháng'" ↔ thẻ Lưới 10B: Tên đậm + dòng phụ "<số tháng> tháng · Thứ tự <n>" → kỳ vọng thẻ theo 10B, AC01 là cách nói tắt | `A002:587` | `A002:510` | — (theo 10B) |
| Đ-07 | Vênh | Sắp xếp: BA chỉ trả lời "sắp xếp theo thứ tự hiển thị" (CH-ADM-011) ↔ spec 6 kiểu; cột Bảng ghi "Sort ✅" (Tên, Số tháng, Thứ tự, Ngày tạo) nhưng không nói bấm tiêu đề cột có sắp xếp không | `DOC08:28`, `NG-TL:17` | `A002:367`, `:441-450`, `:502-508` | Q-13 |
| Đ-08 | Vênh | Tìm "không phân biệt hoa thường **và dấu**" ("quy" ra "Quý") ↔ trùng tên chỉ "không phân biệt hoa thường" → "Quy" và "Quý" có là hai tên khác nhau (cho phép)? CH-ADM-015 (UNIQUE, collation) ⏳ | `A002:258` | `A002:343`, `:595`; `DOC08:32` | Q-04 → GA-04 |
| Đ-09 | Vênh hệ thống | Phân trang **12 kỳ / trang** × tối đa **12 kỳ** → không bao giờ có trang 2; ô "Mỗi trang" có giá trị khác chưa nêu | `A002:367`, `:512` | `A002:345`, `:700` | Q-14 |
| Đ-10 | Gap | Sửa Tên chỉ đổi hoa / thường của chính kỳ ("quý" → "Quý", mục đích sửa chính tả `A002:357`, `:361`) — QT02 "áp dụng cho mọi kỳ": có loại trừ chính nó không; Số tháng của chính kỳ có chọn lại được không (10C chỉ nói "kỳ khác": mờ) | `A002:343`, `:522` | `A002:357` | Q-19 → GA-10 |
| Đ-11 | Gap | **Cùng sửa một kỳ** (2 admin): spec chỉ có race với xoá (NL15), gắn gói (NL16 / NL17), số tháng (NL09); không nói ghi đè / chặn xung đột / cột "Trước" của nhật ký lấy lúc mở hay lúc lưu | `A002:598`, `:622`, `:629`, `:650` | `A002:369` | Q-02 → GA-02 |
| Đ-12 | Ghi nhận | Hai định dạng ngày: Chi tiết `hh:mm dd/mm/yyyy` giờ VN ↔ Bảng `dd/mm/yyyy`; máy khách ở múi giờ khác thì sao | `A002:419`, `:508` | — | Q-21 |
| Đ-13 | Gap | 4 quyền mới "Cần thêm" (`A002:685`) — spec không nói vai trò nào (Admin / PO / Tester, `NG-KC:8`) được gán sẵn khi phát hành; "Thêm / Sửa / Xoá cần thêm Xem" ↔ vẫn kiểm ở mọi API | `A002:368`, `:685` | `DOC01:131-132` | Q-05, Q-06 |
| Đ-14 | Gap | NL13: nhật ký ghi "*Yêu cầu ghi* bị từ chối" ↔ QT16 chỉ nói loại *Thay đổi dữ liệu*; bản dev có **hai loại** (mỗi thao tác ghi thành công có kèm dòng *Yêu cầu ghi* không?) | `A002:327` | `A002:369`; `NG-KC:9` | Q-17 |
| Đ-15 | Ghi nhận | NL02 / NL12 "ghi nhật ký lỗi hệ thống" là **log kỹ thuật**, không phải Nhật ký hoạt động trên UI → black-box không kiểm được | `A002:316`, `:326` | — | cần Dev (§6) |
| Đ-16 | Ghi nhận | Kiểu xem lưu **ở trình duyệt**, không theo tài khoản: đổi tài khoản cùng trình duyệt giữ kiểu xem của người trước | `A002:260` | — | ĐO & GHI |
| Đ-17 | Ghi nhận | Lỗi chính tả: dấu ")" thừa trong Pre-condition và ngoại lệ 1a ("…Thêm kỳ thanh toán)", "…Xem kỳ thanh toán)") — không ảnh hưởng case, báo BA sửa văn bản | `A002:74`, `:145` | — | gửi BA |
| Đ-18 | Gap | Dòng đếm "4 kỳ thanh toán" (bước 2) là tổng hay số khớp khi đang lọc; chip có cho từ khoá tìm không; thêm kỳ khi đang lọc mà kỳ mới không khớp → còn hiện / giữ bộ lọc / bảng chi tiết? | `A002:92`, `:110` | `A002:99-100` | Q-11, Q-12 |
| Đ-19 | Ghi nhận | Sao chép link / "đường dẫn đã sao chép của một kỳ" mở **bảng chi tiết trên danh sách hay trang chi tiết**; phản hồi sau khi sao chép (PC-SP-01 cấm toast thành công); mở link khi chưa đăng nhập SSO | `A002:269`, `:272` | — | Q-15 |

### 4.2 Điểm đã rõ nhờ nguồn (không cần hỏi)

| # | Nội dung | Nguồn |
|---|---|---|
| Đ-20 | **Nghiệp vụ đã chốt khớp spec:** CH-ADM-001…012 và CH-CHUNG-001 đều "Đã trả lời" và đã được phản ánh đúng vào QT01–QT18 (đối chiếu từng dòng: CH-ADM-009 "Thứ tự = cuối danh sách" ≈ QT05 "max + 1", ví dụ 1,2,2,7 → 8 ở AC02) → không có chỗ BA trả lời mà spec lệch | `DOC08:15-29`, `NG-TL:7-19` |
| Đ-21 | **Thành công không toast** (PC-SP-01); lỗi không gắn ô → toast mức Lỗi, tiêu đề + mô tả, tự tắt **8 giây**, mẫu "[Vấn đề]. Vui lòng [hành động]."; bản dev Gói dịch vụ đang hiện toast xanh — không làm theo | `DOC08:15`, `DOC01:134`, `A002:575` |
| Đ-22 | **Không multi-tenant**: Kỳ thanh toán là cấu hình toàn hệ thống → flag `multi-tenant-isolation` không bật; thay bằng AC42 | `A002:643-644` |
| Đ-23 | **Không thông báo đẩy** (9 toast, 0 push) | `A002:580`, `DOC07:10` |
| Đ-24 | **⏳ chỉ ở docs/08, loại Kỹ thuật**: CH-ADM-013 (đường dẫn / tên trường API), CH-ADM-014 (422 / 409 / 404), CH-ADM-015 (UNIQUE DB), CH-CHUNG-002 (mã HTTP) — phiếu hỏi dev (`NG-PH:10-13`) cột Trả lời trống; spec không chứa API / mã → **không assert mã lỗi** (GA-06) | `DOC08:16`, `:30-32`; `NG-PH` |
| Đ-25 | Quyền xem / thêm / sửa / xoá, kiểm quyền mọi thao tác, đổi vai trò hiệu lực ở thao tác kế tiếp | `DOC01:131-132`, `A002:368` |

## 4.3 Ảnh hưởng chéo (rà chéo ADM-001 / 003 / 004 / 005 + docs/05 + GONI)

| Đối tượng | Điểm chạm (file:dòng) | Ảnh hưởng tới ADM-002 / case |
|---|---|---|
| **ADM-001 Gói dịch vụ** (chưa có spec; chỉ `RPT` mô tả hiện trạng) | Form gói hiện: Chu kỳ Theo tháng / Theo năm / Không chu kỳ, **mặc định Theo tháng**, `billing_cycle` month / year / null (`RPT:256`, `:259`); danh sách gói lọc Chu kỳ "Mọi chu kỳ / Theo tháng / Theo năm" (`RPT:207`, `:211`), "Không chu kỳ" chưa lọc được (`RPT:219`); cột Chu kỳ ở Bảng (`RPT:205`). ADM-002: ô Kỳ thay Chu kỳ (`A002:669`, `DOC04:10`), phát hành cùng lúc (`A002:712`) | AC05, AC20, AC23, AC24, AC26, AC50 + QT08–QT11 **chỉ chạy được khi form Gói đã đổi** (Q-01). **Điểm ADM-001 phải chốt (ghi nhận, ngoài phạm vi):** mặc định ô Kỳ khi tạo gói mới là gì (hiện mặc định "Theo tháng" ↔ QT09 để trống = không giới hạn); lọc gói theo kỳ; sửa gói đổi kỳ giữa Tháng / Năm có đổi hạn gói đã bán không (QT11 chỉ nói "độ dài kỳ không đổi nên doanh nghiệp đã mua không bị ảnh hưởng" `A002:357`). Gửi BA ADM-001 |
| **ADM-003 Điểm GOni của gói** | `A003:524` (phụ thuộc chiều ngược: "Điểm GOni tính cho trọn kỳ; **gói đổi kỳ không tự đổi điểm**"); `A003:129`, `:233`, `:235`, `:470` (app khách có nút **Hàng tháng / Hàng năm**, thẻ Hàng năm hiện điểm gói năm); `A003:268` QT03 "gói tháng / gói năm" | **Vênh chéo (Đ):** ADM-002 cho kỳ 1–12 tháng tuỳ ý + nhãn "/ <Tên kỳ>" (QT10) trong khi app khách theo ADM-003 chỉ có hai nút Hàng tháng / Hàng năm → kỳ Quý (3) / Nửa năm (6) hiện ở đâu, nút nào? App khách ngoài phạm vi ADM-002 (`A002:670`) → Q-09 / GA-09. Case ADM-003 (nhãn / toggle app khách, điểm theo kỳ) bị ảnh hưởng nếu có kỳ ngoài Tháng / Năm |
| **ADM-004 Cấp điểm theo gói** | `A004:39`, `:206` (hạn dùng theo kỳ), `:313` QT04 (điểm hết hạn đúng thời điểm kỳ của gói kết thúc), `:314` QT05 (gói năm cấp đủ cả năm), `:520`, `:529` | QT12 của ADM-002 (khoá Số tháng khi có gói) là điều kiện để **hạn điểm theo kỳ không bị đổi ngầm**; chuyển kỳ sang Ngừng dùng (QT08) không đổi kỳ / hạn của gói đang gắn → điểm không đổi. Gia hạn theo số tháng của kỳ thuộc app khách (`A002:670`). Case hết hạn điểm của ADM-004 với kỳ ≠ 1 / 12 tháng nên chờ ADM-002 build |
| **ADM-005 Điểm theo tác vụ** | Không tham chiếu kỳ thanh toán (grep 0). Dùng chung quy ước Nhật ký (`A005:242` QT10 ↔ CH-ADM-008) và mô hình quyền | Không ảnh hưởng chức năng; chia sẻ hạ tầng quyền / nhật ký → regression R4, R5 |
| **docs/05** | `DOC05:22` (R ở ADM-001 là gói lưu lâu dài mã kỳ → sinh RB01, RB02), `:28-29` (RB01, RB02), `:33` (RB03), `:35` (form gói phải: chỉ chọn kỳ Đang dùng, giữ kỳ Ngừng dùng của gói cũ, để trống = không giới hạn) | Ma trận ràng buộc khớp QT12 / QT02 / QT04; `DOC05:29` còn "(409)" — mã kỹ thuật, không assert |
| **GONI US3 / US4** | Grep "kỳ thanh toán / billing / gói dịch vụ" ở `tailieu/[GONI] US3-US4` và `wiki/qa/test-cases/GONI-US3.md`, `GONI-US4.md` → 0 kết quả | Không ảnh hưởng. Lưu ý chữ "kỳ" của ChatGoni = khung 5 giờ, khác nghĩa — writer tránh nhầm |

## 5. Môi trường và dữ liệu test cần có

**Ghi chú môi trường:**
- **Chưa có build** (Chờ dev, `A002:26-30`) → Phase 3 viết case theo spec + prototype; thực thi `Blocked (Chờ build)`. Khi có build cần: màn Kỳ thanh toán + form Gói dịch vụ đã đổi (ADM-001) + app khách đọc nhãn mới (Q-01).
- **Trình duyệt:** Chrome mới nhất desktop ≥ 1280 px (web máy tính, `A002:485`); Firefox / Edge / Safari ĐO & GHI (GA-12).
- **Hai phiên admin song song** (A / B, hai trình duyệt / hồ sơ) cho race: AC10, AC28, AC33, NL16, cùng sửa (Q-02).
- **Giả lập lỗi:** ngắt mạng (DevTools offline) cho TB-01; lỗi hệ thống (TB-02, TB-08, TB-09, NL02) cần Dev cấp cơ chế (mock / fault-injection) — Prototype có công tắc `sim()` chỉ để duyệt luồng.
- **Vai trò test** tạo thủ công ở Quản trị admin › Vai trò quản trị (không dựa gán mặc định — GA-05).
- **Dữ liệu migration:** bản sao dữ liệu gói thật-like (gói tháng / năm / Free, Đang bán / Ngừng bán), **không chạy trên dữ liệu thật** (GA-07).

**Ma trận dữ liệu kỳ** (case tạo / xoá / race tiêu dữ liệu → seed lại, ghi dùng 1 lần):

| Mã | Trạng thái | Dùng cho |
|---|---|---|
| K0 | Sau phát hành: đúng 2 kỳ Tháng (1, thứ tự 1) + Năm (12, thứ tự 2), Đang dùng | AC50, QT18, AC03, AC14–AC17 cơ bản |
| K1 | Tháng gắn **5 gói** (có cả Đang bán + Ngừng bán), Năm gắn 3, Quý 0 gói, Nửa năm Ngừng dùng 0 gói (đúng ví dụ `A002:49-54`) | AC20, AC24, AC26, AC30–AC33, QT13 |
| K2 | Kỳ **Ngừng dùng có gói** | AC32 (chỉ nút Đóng), AC26 chiều ngược |
| K3 | **11 kỳ** (còn 1 số tháng trống) và **12 kỳ** | AC04, QT04, xoá 1 → mở lại nút |
| K4 | Thứ tự **1, 2, 2, 7** (+ "Quý" và "Nửa năm" cùng thứ tự 2) | AC02, AC12 |
| K5 | **Danh sách trống** (không kỳ nào; seed gỡ hết gói rồi xoá) | 2a, AC02 "chưa có kỳ → 1" |
| K6 | Kỳ có Tên 50 ký tự, Mô tả 255 ký tự, tên có ký tự đặc biệt / emoji | AC08, AC13, AC52, GA-11 |
| K7 | Kỳ 0 gói dùng 1 lần cho xoá | AC29, AC41, AC49 |
| K8 | Gói thật-like cho migration: month / year / null, Đang bán / Ngừng bán | AC50 |

**Vai trò / tài khoản:**

| Mã | Quyền | Dùng cho |
|---|---|---|
| R0 | Tài khoản SSO **không có vai trò quản trị** | AC42, đăng nhập bị từ chối |
| R1 | Chỉ **Xem** | AC35–AC37 (ẩn Thêm / Sửa / Xoá) |
| R2 | Xem + **Thêm** | AC35 chiều có |
| R3 | Xem + **Sửa** | AC36, hộp chặn có nút Chuyển, AC38 |
| R4 | Xem + **Xoá** (không Sửa) | AC37 chiều có; hộp chặn chỉ Đóng |
| R5 | Đủ 4 quyền | luồng đầy đủ |
| R6 | **Sửa / Thêm / Xoá không có Xem** | NL01 (không vào được dù có quyền ghi) |
| R7 | Đổi vai trò / gỡ quyền khi phiên đang mở | NL13, AC38, Q-05, Q-20 |
| P2 | Phiên thứ hai (admin B) | race AC10, AC28, AC33, NL16, cùng sửa |

**Hệ quả:** ca race, xoá, migration, mất quyền giữa chừng không lặp được trên cùng dữ liệu → mỗi case ghi rõ dữ liệu dùng 1 lần và cách reset trong Precondition; cần cơ chế seed / reset (Q-01).

## 6. Black-box được vs cần Dev hỗ trợ

| Nhóm | Black-box trên trình duyệt | Cần Dev hỗ trợ |
|---|---|---|
| Danh sách, tìm / lọc / sắp xếp / kiểu xem (AC14–AC19) | K0 / K1 / K3 / K4 | Lỗi tải (NL02 / AC19) cần cơ chế giả lập |
| Thêm kỳ + validation (AC01–AC13, AC51–AC53) | K0 / K3 / K4 / K6 | Race UNIQUE (AC10, CH-ADM-015 ⏳) |
| Chi tiết / Sửa / Xoá / Chuyển Ngừng dùng (AC20–AC33) | K1 / K2 / K7 | Gói gắn kỳ (seed hoặc form Gói đã đổi); race 2 phiên; lỗi hệ thống (TB-02, 08, 09) |
| Quyền (AC34–AC38, AC42) | R0–R7 | **Gán quyền mới cho vai trò**, contract API để kiểm "mọi API" (CH-ADM-013/014 ⏳; Q-05, Q-06) |
| Nhật ký (AC39–AC41) | Màn Nhật ký hoạt động | Dòng *Yêu cầu ghi* / log lỗi kỹ thuật (Đ-14, Đ-15) |
| Migration (AC50, QT18) | So số gói trước / sau trên bản sao | Script / bản sao dữ liệu, truy vấn DB, rollback (Q-07) |
| Tích hợp form Gói / app khách (AC05, AC23, AC24, AC26) | Có build ADM-001 + app khách | Build đủ cả 3, nhãn mới; nguồn dữ liệu app khách (CH-ADM-034 ⏳ ADM-003) |

**Yêu cầu Dev (gom lại):** (1) build có màn Kỳ thanh toán + form Gói đã đổi + app khách; (2) seed / reset kỳ + gói theo K0–K8; (3) gán 4 quyền mới cho vai trò test hoặc xác nhận gán mặc định; (4) cơ chế giả lập lỗi hệ thống / mất kết nối cho TB-02, 08, 09, NL02; (5) contract API kỳ + mã lỗi (CH-ADM-013 / 014 / CH-CHUNG-002) nếu muốn kiểm quyền ở mọi API; (6) xác nhận UNIQUE chống race + collation (CH-ADM-015); (7) bản sao dữ liệu + script migration + cách rollback; (8) xem dữ liệu BE / nhật ký kỹ thuật khi cần.

## 7. Regression cần canh

- **R1 Form Gói dịch vụ tạo / sửa (ADM-001):** ô Kỳ thay Chu kỳ, mặc định, "(Ngừng dùng)" khi sửa, để trống = không giới hạn; lưu gói không mất kỳ.
- **R2 Danh sách gói:** cột / lọc theo kỳ, nhãn giá "/ <Tên kỳ>", gói Free không nhãn, gói Ngừng bán vẫn đếm vào kỳ.
- **R3 App khách `/plan`:** nhãn giá đổi từ "/ tháng", "/ năm" sang "/ Tháng", "/ Năm" (`A002:714`); toggle Hàng tháng / Hàng năm (ADM-003); gói đang bán không vỡ khi kỳ Ngừng dùng / đổi tên.
- **R4 Vai trò quản trị:** thêm 4 quyền không làm mất / đổi quyền cũ (`plans.manage`, `payment_plans.manage`, …, `NG-KC:8`); gán / gỡ có hiệu lực ngay ở thao tác kế tiếp.
- **R5 Nhật ký hoạt động:** bộ lọc / chi tiết "Thay đổi" cho đối tượng mới không phá đối tượng cũ.
- **R6 Sidebar Gói & thanh toán:** mục Kỳ thanh toán ngay dưới Gói dịch vụ; ẩn đúng khi thiếu Xem.
- **R7 Đăng nhập SSO:** tài khoản không vai trò quản trị vẫn bị từ chối + ghi lại.
- **R8 Thanh toán QR / kích hoạt gói / gia hạn (ADM-004):** hạn gói / hạn điểm tính theo Số tháng của kỳ; gói gắn Tháng / Năm sau migration vẫn kích hoạt đúng.
- **R9 Quy ước toast:** các màn Gói dịch vụ cũ vẫn hiện toast thành công (không sửa ở phạm vi này) — chỉ ghi nhận, không Fail ADM-002.

## 8. Câu hỏi làm rõ (Q-xx)

Nhãn: **TRỌNG YẾU** = ảnh hưởng nhiều case / kỳ vọng / thực thi, cần chốt trước sign-off; **KHÔNG TRỌNG YẾU** = QA có cách xử lý tạm (GA hoặc ĐO & GHI). `⏳` = đã có Q kỹ thuật chờ dev ở `docs/08`. Người trả lời ghi cuối tiêu đề. **Không Q nào chặn toàn bộ feature** (có đủ AC / QT); Q-01 là rộng nhất (thực thi).

### Q trọng yếu

#### Q-01 — Có build / môi trường test nào có màn Kỳ thanh toán, form Gói đã đổi và app khách đọc kỳ chưa?   [TRỌNG YẾU — CHẶN THỰC THI (không chặn thiết kế) → GA-01 — Dev, PM]
Spec `Chờ dev`, Dev chưa giao, Sprint chưa xếp (`A002:26-30`); bản dev `admin.gopany.test` chưa có màn (`NG-KC` chỉ quan sát Gói dịch vụ cũ); ADM-001 chưa có spec và phát hành cùng đợt (`A002:682`, `:712`). Cần: build ở đâu / khi nào, form Gói đã đổi chưa (nếu chưa, gói gắn kỳ seed bằng cách nào), app khách đọc nhãn mới chưa, cách seed / reset K0–K8. Ảnh hưởng: AC05, AC20, AC23, AC24, AC26, AC29–AC33, AC46, AC50 và mọi case chạy.

#### Q-02 — Hai admin cùng sửa **một** kỳ: ghi đè hay báo xung đột? "Trước" của nhật ký lấy lúc nào?   [TRỌNG YẾU → GA-02 — BA, Dev]
Spec có race thêm (AC10), xoá khi sửa (AC28), gắn gói (AC33, AC46) nhưng không có "cùng sửa" (Đ-11). Cần: người lưu sau ghi đè không báo (last-write-wins) hay báo "đã bị người khác sửa"? Cột Trước của nhật ký = giá trị lúc mở hộp thoại hay lúc lưu? Hai người cùng sửa **khác trường** có mất thay đổi của người đầu không? (data-integrity.)

#### Q-03 — Cách đếm ký tự: AC52 "Quý ⭐" = 6 nhưng nhìn thấy 5; emoji / ký tự tổ hợp / xuống dòng tính thế nào cho biên 50 / 255 và bộ đếm "n/50"?   [TRỌNG YẾU → GA-03 — BA, Dev]
`A002:660` ↔ `A002:342`, `:596`, `:601` (Đ-01). Cần chốt đơn vị đếm (ký tự nhìn thấy / điểm mã Unicode / đơn vị UTF-16), xuống dòng trong Mô tả tính 1 hay 2, ký tự chọn kiểu ẩn của emoji. Ảnh hưởng AC08, AC13, AC52, bộ đếm và case biên 49 / 50 / 51, 254 / 255 / 256.

#### Q-04 — So trùng tên: "Quy" và "Quý" có coi là trùng không; khoảng trắng giữa chữ; chuẩn hoá Unicode; UNIQUE ở DB dùng collation nào (CH-ADM-015 ⏳)?   [TRỌNG YẾU → GA-04 — BA, Dev]
QT02 chỉ nói trim + không phân biệt hoa thường (`A002:343`); tìm kiếm lại "không phân biệt dấu" (`A002:258`); CH-ADM-015 hỏi dev UNIQUE case-insensitive (`DOC08:32`, `NG-PH:13`, chưa trả lời) (Đ-08). Ảnh hưởng AC07, AC10, AC14 và case trùng tên có dấu / khoảng trắng giữa / full-width.

#### Q-05 — 4 quyền mới được gán sẵn cho vai trò nào khi phát hành; thu hồi quyền **Xem** khi đang ở màn thì sao?   [TRỌNG YẾU (hard gate security) → GA-05 — BA, Dev]
`A002:685` ("Chưa có quyền thì không ai vào được màn (trừ khi gán)"); vai trò hiện có Admin / PO / Tester (`NG-KC:8`). Cần: gán mặc định (Admin có đủ 4?), Tester / PO thấy gì sau phát hành. Và NL13 chỉ nói mất quyền Thêm / Sửa / Xoá khi hộp thoại mở — **thu hồi quyền Xem** (đang xem danh sách / chi tiết, hoặc F5 sau khi gỡ) → trang "Không có quyền truy cập" ngay? (Đ-13).

#### Q-06 — Kiểm quyền / ràng buộc "ở mọi API": QA có contract API để kiểm không; thao tác thiếu quyền qua API trả gì (CH-ADM-013 / 014, CH-CHUNG-002 ⏳)?   [TRỌNG YẾU (security + data-integrity) → GA-06 — Dev]
Spec thuần nghiệp vụ nên không có đường dẫn / mã lỗi (`A002:470`, `:476`); phiếu dev còn trống (`NG-PH:10-13`). Black-box UI không đủ cho "ẩn nút chỉ để tiện; hệ thống tự chặn" (`A002:566`) và bypass RB01 / RB02 qua API. Cần: contract (Postman / Swagger) hoặc xác nhận QA kiểm bằng cách mở thẳng đường dẫn + đổi vai trò. Mã lỗi không assert tới khi dev trả lời.

#### Q-07 — Migration QT18: ai chạy, trên dữ liệu nào, kiểm rollback ("quay lại bản cũ") thế nào, gói có chu kỳ lạ, Mô tả 2 kỳ có sẵn?   [TRỌNG YẾU (hard gate data-integrity) → GA-07 — Dev, BA]
`A002:376`, `:686`, `:713`, `:716` (QT18). Cần: có bản sao dữ liệu thật-like để đối chiếu không; gói Ngừng bán / ẩn cũng gắn kỳ; chạy lại (idempotent) có tạo trùng Tháng / Năm không; "gói vẫn giữ chu kỳ cũ trong một đợt chạy ổn định" nghĩa là cột cũ còn nguyên và QA kiểm được không; Mô tả của Tháng / Năm có sẵn là gì (ví dụ `A002:51`, `:54` chỉ minh hoạ).

#### Q-08 — Nhánh thiếu của "Chuyển sang Ngừng dùng" (2e2a1): mất quyền Sửa lúc bấm, kỳ đã bị xoá, số gói vừa về 0, mất kết nối?   [TRỌNG YẾU → GA-08 — BA]
Đ-03 / Đ-04: spec chỉ có lỗi hệ thống (TB-09, "Lỗi hệ thống" cho cả mất kết nối), thiếu toast / hành vi cho các nhánh còn lại; thêm / sửa dùng TB-01 "Không thể kết nối" còn xoá / chuyển lại dùng "Lỗi hệ thống". Cần: dùng TB-03 / TB-05 / TB-07 hay toast mới; hộp chặn đóng hay giữ; khi gói đã gỡ hết giữa chừng thì Chuyển có còn cần.

#### Q-09 — Điểm chạm ADM-001 / ADM-003 / app khách: AC23 kiểm đến mức nào; kỳ 3 / 6 tháng hiện ở đâu khi app khách chỉ có Hàng tháng / Hàng năm; mặc định ô Kỳ khi tạo gói mới?   [TRỌNG YẾU → GA-09 — BA (ADM-001, ADM-003)]
`A002:617`, `:669-670` ↔ `A003:129`, `:233`, `:235`, `:470`; `RPT:256` mặc định "Theo tháng" ↔ QT09 để trống = không giới hạn (§4.3). Cần BA ADM-001 / ADM-003 chốt hiển thị app khách cho kỳ ngoài Tháng / Năm.

### Q không trọng yếu

| Q | Câu hỏi | Mức / xử lý tạm | Người |
|---|---|---|---|
| Q-10 | **Thứ tự hiển thị**: trần trên (số rất lớn, ví dụ vượt 32 bit)? chấp nhận "+3", " 3 ", "03", "1e2", chữ? ô số bước 1 (`A002:524`) | KHÔNG TRỌNG YẾU — assert theo QT05 (≥ 1 nguyên); trần ĐO & GHI (GA-11) | BA, Dev |
| Q-11 | **Hiển thị số gói / đếm**: Bảng "—" vs "0 gói đang dùng"; dòng đếm "N kỳ thanh toán" là tổng hay số khớp khi lọc; chip cho từ khoá tìm? (Đ-05, Đ-18) | KHÔNG TRỌNG YẾU — ĐO & GHI phần mơ hồ (GA-11) | BA |
| Q-12 | **Thêm kỳ khi đang tìm / lọc** mà kỳ mới không khớp: còn hiện? bộ lọc bị xoá? bảng chi tiết có mở? (`A002:99-100`) | KHÔNG TRỌNG YẾU — assert bảng chi tiết kỳ vừa thêm mở (theo bước 8), phần còn lại ĐO & GHI | BA |
| Q-13 | **Cột Bảng "Sort ✅"** (`A002:502-508`): bấm tiêu đề cột sắp xếp (và đảo chiều)? "Thứ tự giảm", "Tên" có đồng bộ menu Sắp xếp? (Đ-07) | KHÔNG TRỌNG YẾU — kiểm 6 kiểu qua menu (QT14); bấm tiêu đề ĐO & GHI | BA, Design |
| Q-14 | **"Mỗi trang"** (`A002:512`): giá trị nào (prototype 12 / 24); 12 kỳ/trang × tối đa 12 → trang 2 không bao giờ có (Đ-09) | KHÔNG TRỌNG YẾU — chỉ assert 12 / trang + chân trang "1–n / N kỳ thanh toán" | BA |
| Q-15 | **Sao chép link / link chi tiết** (Đ-19): đích (bảng chi tiết hay trang riêng), phản hồi sau khi sao chép (PC-SP-01 cấm toast), mở link khi chưa đăng nhập SSO → quay lại đích? thiếu quyền Xem? | KHÔNG TRỌNG YẾU — assert mở link ra đúng kỳ / NL15; phần còn lại ĐO & GHI | BA, Dev |
| Q-16 | **Bấm ra ngoài / Esc** ở hộp thoại xác nhận xoá và hộp thoại chặn (Đ-02) | KHÔNG TRỌNG YẾU — theo NL04 cho xác nhận xoá; hộp chặn ĐO & GHI | BA |
| Q-17 | **Nhật ký**: hiển thị giá trị (Trạng thái "Đang dùng" hay mã; Mô tả trống "—" hay rỗng; Số tháng "3" hay "3 tháng"); mỗi thao tác có thêm dòng *Yêu cầu ghi*; định dạng "bị từ chối" (Đ-14) | KHÔNG TRỌNG YẾU — assert hành động, đối tượng #mã, Trường · Trước · Sau; định dạng giá trị ĐO & GHI | BA, Dev |
| Q-18 | **Khoảng trắng / Mô tả**: "khoảng trắng" gồm tab / NBSP / ký tự vô hình? Mô tả toàn khoảng trắng → "—"? Mô tả nhiều dòng hiển thị xuống dòng ở chi tiết, cắt "…" một dòng ở thẻ / Bảng | KHÔNG TRỌNG YẾU — assert dấu cách thường; còn lại ĐO & GHI (GA-04) | BA |
| Q-19 | **Sửa Tên chỉ đổi hoa / thường của chính kỳ**; Số tháng của chính kỳ có chọn lại được (Đ-10) | KHÔNG TRỌNG YẾU → GA-10 | BA |
| Q-20 | **Phiên SSO hết hạn / đăng xuất giữa lúc lưu** và **mất quyền Xem giữa chừng**: hành vi (không có ngoại lệ) | KHÔNG TRỌNG YẾU — exploratory, ĐO & GHI | Dev |
| Q-21 | **Ngày giờ**: hai định dạng (Đ-12) và máy khách ở múi giờ khác UTC+7 | KHÔNG TRỌNG YẾU — assert giờ VN `hh:mm dd/mm/yyyy` ở chi tiết; máy khác múi giờ ĐO & GHI | BA |
| Q-22 | **Trình duyệt / độ phân giải / a11y mức nghiệm thu** (web máy tính, "theo màn Gói dịch vụ" `A002:485`) | KHÔNG TRỌNG YẾU → GA-12 | BA, QA lead |
| Q-23 | **Số gói đang dùng**: phạm vi đếm (gói đã xoá / ẩn); bảng chi tiết đang mở có tự cập nhật khi gói khác gắn thêm hay chỉ khi thao tác (NL16, NL17 chỉ nêu lúc lưu / xoá) (QT13 "tính lại mỗi lần đọc") | KHÔNG TRỌNG YẾU — assert khi mở lại / sau thao tác | BA, Dev |
| Q-24 | **Nhóm "Gói đang dùng kỳ này"**: thứ tự dòng, giới hạn hiển thị / cuộn khi nhiều gói, gói đã bị xoá | KHÔNG TRỌNG YẾU — assert 5 dòng (AC20); số lớn ĐO & GHI | BA, Design |

**Tổng: 24 Q — 9 trọng yếu (Q-01…Q-09), 15 không trọng yếu (Q-10…Q-24).** Q kỹ thuật ⏳ chưa trả lời ở `docs/08` (CH-ADM-013, 014, 015, CH-CHUNG-002) đã gộp vào Q-04, Q-06; không tạo Q riêng.

### Q mới từ Phase 3 (Q-25…Q-62) — **mới từ Phase 3**, gộp 12/12/2026

Phát sinh khi viết case (mã tạm `Q-P<n>-nn` của 9 part, bảng đổi mã: `wiki/qa/test-cases/_parts-ADM-002/ID-MAP.md`). Đã gộp câu trùng ý: Q-P2-02 + Q-P3-05 → Q-29; Q-P4-02 + Q-P5-02 → Q-38; Q-P4-03 + Q-P7-05 → Q-39; Q-P6-01 + Q-P9-01 → Q-45; Q-P5-05 nhập vào Q-02. Không Q nào chặn toàn bộ feature; Q-50 chặn thực thi 1 case. Case liên quan: `wiki/qa/test-cases/ADM-002.md` mục "Câu hỏi cần chốt".

| Q | Câu hỏi | Mức / xử lý tạm | Người | Nguồn |
|---|---|---|---|---|
| Q-25 | Nút "Xoá bộ lọc" (trạng thái "Không có kỳ phù hợp", `A002:152`) và "Xoá tất cả" (dải chip, `A002:110`) có xoá cả từ khoá ở ô "Tìm theo tên kỳ" hay chỉ bộ lọc Trạng thái? | Một phần (không chặn thực thi; bước 3–4 của [KYTT_030] Chờ) | BA | mới từ Phase 3 (mã tạm Q-P1-01) |
| Q-26 | Sắp xếp "Mới tạo trước" khi hai kỳ cùng Ngày tạo (cùng phút) xếp theo gì? (`A002:450` chỉ nói Ngày tạo giảm dần) | Không chặn | BA | mới từ Phase 3 (mã tạm Q-P1-02) |
| Q-27 | Danh sách trống (2a) / lỗi tải (2f): dòng đếm, ô tìm / lọc / sắp xếp, nút kiểu xem, "+ Thêm kỳ" còn hiện không? Ô tìm có cắt khoảng trắng đầu / cuối khi tìm không? | Không chặn (ĐO & GHI) | BA, Design | mới từ Phase 3 (mã tạm Q-P1-03) |
| Q-28 | Phím Enter trong ô Mô tả (nhiều dòng) của hộp Thêm / Sửa: xuống dòng hay bấm nút chính? (`A002:531` chỉ nói ô một dòng) | Không chặn (ĐO & GHI; đề xuất GA-15) | BA | mới từ Phase 3 (mã tạm Q-P2-01) |
| Q-29 | "Kiểm dữ liệu khi rời ô" (`A002:529`) áp cho những ô nào (Tên, Số tháng, Thứ tự, Mô tả); chỉ ô đã chạm hay cả ô chưa chạm (Tên rỗng chưa gõ, Tab qua có báo không); Số tháng chưa chọn mà rời ô có báo ngay không; lỗi mất khi nào | Không chặn (case chỉ assert ô Tên / Thứ tự đã chạm rồi rời ô) | BA, Design | mới từ Phase 3 (mã tạm Q-P2-02 + Q-P3-05 (gộp)) |
| Q-30 | Hai admin cùng thêm kỳ trùng Tên (kể cả khác hoa thường): người lưu sau thấy lỗi NL07 hay lỗi chung? UNIQUE Tên có kiểm ở DB không (CH-ADM-015 ⏳)? | Một phần (data-integrity; bất biến "không 2 kỳ trùng Tên" đã có ở GA-02; chữ báo đề xuất GA-16) | BA, Dev | mới từ Phase 3 (mã tạm Q-P2-03) |
| Q-31 | Phiên khác vừa thêm kỳ thứ 12 khi hộp Thêm / danh sách của mình chưa tải lại: nút "+ Thêm kỳ" và dòng đếm cập nhật lúc nào (tự cập nhật hay chỉ sau tải lại)? | Không chặn | BA, Dev | mới từ Phase 3 (mã tạm Q-P2-04) |
| Q-32 | Nhấn Esc khi ô Số tháng đang xổ danh sách chọn: đóng danh sách trước hay đóng cả hộp thoại (mất dữ liệu đã nhập)? | Không chặn | BA, Design | mới từ Phase 3 (mã tạm Q-P2-05) |
| Q-33 | Giới hạn "1–50 ký tự" của ô Tên tính trên chuỗi thô (kể cả dấu cách đầu / cuối) hay sau khi bỏ khoảng trắng? Ô có chặn gõ ở 50 ký tự thô không? | Không chặn | BA | mới từ Phase 3 (mã tạm Q-P3-01) |
| Q-34 | Sau khi dán chuỗi dài, ô bị cắt về giới hạn và hiện lỗi "quá N ký tự": bấm nút chính ngay có lưu bản đã cắt không, hay vẫn chặn tới khi sửa? (AC08 / AC13 "không lưu" ↔ 6f "phần thừa bị cắt") | Một phần ([KYTT_152], [KYTT_181] chỉ assert lỗi + cắt) | BA | mới từ Phase 3 (mã tạm Q-P3-02) |
| Q-35 | Ô Số tháng ở hộp Sửa có đường nào về "chưa chọn" không (để chạm NL08 ở chế độ Sửa)? Nếu không, NL08 chỉ áp cho hộp Thêm? | Không chặn — nhưng quyết định phủ NL08 vế Sửa (hiện chỉ nhóm B [KYTT_203]) | BA, Design | mới từ Phase 3 (mã tạm Q-P3-03) |
| Q-36 | Nhiều ô sai cùng lúc: hiện tất cả lỗi cùng lúc hay dừng ở lỗi đầu; con trỏ đặt ở đâu? | Không chặn | BA | mới từ Phase 3 (mã tạm Q-P3-04) |
| Q-37 | Nhóm "Thông tin kỳ" ở chi tiết: spec liệt kê 6 dòng, prototype có thêm "Nhãn sau giá gói: 168.000 đ / <Tên>"; "Cập nhật lần cuối" của kỳ vừa tạo (chưa sửa) = Ngày tạo hay rỗng? | Không chặn (GA-19 đã duyệt 12/12) | BA, Design | mới từ Phase 3 (mã tạm Q-P4-01) |
| Q-38 | Hành vi ở trang chi tiết riêng / màn chưa tải lại khi kỳ đã bị xoá ở phiên khác: sau TB-05 / TB-07 / TB-08 ở trang chi tiết riêng thì ở lại hay về danh sách; bảng chi tiết cũ còn mở bấm Sửa kỳ / Xoá có mở được hay chặn ngay (spec chỉ nêu lỗi lúc Lưu / lúc xác nhận xoá)? | Một phần (nhánh phụ; [KYTT_255], [KYTT_312] không bị ảnh hưởng) | BA, Dev | mới từ Phase 3 (mã tạm Q-P4-02 + Q-P5-02 (gộp)) |
| Q-39 | Thế nào là "có thay đổi" khi bấm Lưu kỳ: gõ lại đúng giá trị cũ, thêm khoảng trắng đầu / cuối rồi trim về như cũ, chỉ đổi hoa / thường Tên ("Quý" → "QUÝ") — có ghi dòng "Sửa Kỳ thanh toán" và đổi "Cập nhật lần cuối" không; Tên được trim trước khi lưu và ghi nhật ký không? | Không chặn (AC27 chỉ assert kịch bản không chạm ô nào — GA-18 đã duyệt 12/12) | BA | mới từ Phase 3 (mã tạm Q-P4-03 + Q-P7-05 (gộp)) |
| Q-40 | Chú thích khoá Số tháng khi số gói ≠ 5: đúng mẫu "Kỳ đang được <N> gói dịch vụ sử dụng nên không đổi được số tháng." với N thật? Sau TB-04 có hiện chú thích không? | Một phần (vế chữ chú thích của [KYTT_237], [KYTT_238], [KYTT_246] chờ GA-20) | BA, Design | mới từ Phase 3 (mã tạm Q-P4-04) |
| Q-41 | Hint "Gói đang dùng kỳ này giữ nguyên; kỳ không hiện khi tạo hoặc sửa gói khác." có hiện ở kỳ chưa có gói không, có ẩn khi chọn lại Đang dùng không? | Không chặn | BA, Design | mới từ Phase 3 (mã tạm Q-P4-05) |
| Q-42 | Hộp chặn của kỳ đã Ngừng dùng (AC32) vẫn ghi "Vui lòng chuyển kỳ sang Ngừng dùng." dù kỳ đã Ngừng dùng và không có nút chuyển — giữ chữ hay đổi? | Không chặn (case assert đúng chữ spec) | BA | mới từ Phase 3 (mã tạm Q-P5-01) |
| Q-43 | Xoá khi danh sách đang tìm / lọc: chip + bộ lọc còn không; xoá kỳ cuối cùng thì dòng đếm "0 kỳ thanh toán" hay ẩn? | Không chặn (ĐO & GHI) | BA | mới từ Phase 3 (mã tạm Q-P5-03) |
| Q-44 | Nút "Xoá kỳ thanh toán" và "Chuyển sang Ngừng dùng" có khoá khi đang gửi (như hộp Thêm / Sửa, 10C `A002:529`) không; bấm đúp thì kết quả mong đợi? | Một phần (bất biến nhật ký) | BA, Dev | mới từ Phase 3 (mã tạm Q-P5-04) |
| Q-45 | Tài khoản SSO không có vai trò quản trị (R0): bị từ chối ngay ở bước đăng nhập hay vào được khung Admin nhưng mọi màn bị chặn? Nguyên văn thông báo / trang từ chối là gì; "lần truy cập được ghi lại" (`DOC01:131`) ghi ở đâu (Nhật ký hoạt động hay log đăng nhập), định dạng? | Một phần (phần "không xem được dữ liệu" vẫn assert) | BA, Dev | mới từ Phase 3 (mã tạm Q-P6-01 + Q-P9-01 (gộp)) |
| Q-46 | Người đang mở hộp Thêm / Sửa / xác nhận xoá bị thu hồi quyền Xem nhưng còn quyền ghi: bấm nút chính thì TB-03 hay thông báo khác, hộp đóng hay giữ dữ liệu? (NL13 chỉ nêu mất Thêm / Sửa / Xoá) | Không chặn (ĐO & GHI; đề xuất GA-22) | BA, Dev | mới từ Phase 3 (mã tạm Q-P6-02) |
| Q-47 | Tên nhóm quyền ở Vai trò quản trị: "Gói và thanh toán" (`A002:368`) hay "Gói & thanh toán" (menu `A002:484`)? | Không chặn | BA | mới từ Phase 3 (mã tạm Q-P6-03) |
| Q-48 | Hệ thống đọc lại quyền ở mọi thao tác hay giữ theo phiên? Sau đổi vai trò / thu hồi quyền, giao diện (nút, mục sidebar) cập nhật lúc nào — ngay, hay chỉ sau tải lại / đăng nhập lại? (`DOC01:132` "hiệu lực ngay ở thao tác kế tiếp") | Không chặn (ĐO & GHI); hiệu lực chậm hơn F5 → rà lại [KYTT_372], [KYTT_374]–[KYTT_376] | Dev | mới từ Phase 3 (mã tạm Q-P6-04) |
| Q-49 | Tài khoản nào xem được màn Nhật ký hoạt động (quyền riêng hay thuộc vai trò Admin), màn có bộ lọc loại *Thay đổi dữ liệu* / *Yêu cầu ghi* không? | Không chặn (GA-23 đã duyệt 12/12) | BA, Dev | mới từ Phase 3 (mã tạm Q-P7-01) |
| Q-50 | "Xoá tài khoản quản trị" trên SSO có làm được ở môi trường test (xoá, vô hiệu hoá hay đổi email) để kiểm nhật ký giữ email lúc ghi? Cách làm? | Chặn thực thi 1 case | Dev | mới từ Phase 3 (mã tạm Q-P7-02) |
| Q-51 | Quy ước chung của Gopany Admin cho số toast hiện cùng lúc (prototype giới hạn 5, spec không nêu): giới hạn bao nhiêu, bỏ toast cũ hay mới? | Không chặn (ĐO & GHI) | BA | mới từ Phase 3 (mã tạm Q-P7-03) |
| Q-52 | Toast mức Lỗi có đóng tay được không, tạm dừng đếm khi rê chuột không, còn hiện khi đổi màn không; dấu hiệu nhận biết mức Lỗi khi chưa có file thiết kế? | Không chặn (ĐO & GHI) | BA, Design | mới từ Phase 3 (mã tạm Q-P7-04) |
| Q-53 | Form Gói (ADM-001): cách để trống ô Kỳ (bỏ chọn / lựa chọn rỗng) và giá trị mặc định ô Kỳ khi tạo gói mới (bản dev cũ mặc định "Theo tháng" ↔ QT09 để trống = không giới hạn) — tách phần mặc định từ Q-09 | Một phần (thực thi) | BA ADM-001 | mới từ Phase 3 (mã tạm Q-P8-01) |
| Q-54 | Nhãn "/ <Tên kỳ>" hiện ở những màn nào của Gói dịch vụ (Lưới / Danh sách / Bảng, bảng chi tiết, trang chi tiết); cột "Chu kỳ" cũ còn hay đổi tên? | Không chặn (GA-24 đã duyệt 12/12) | BA ADM-001 | mới từ Phase 3 (mã tạm Q-P8-02) |
| Q-55 | Dòng phụ "Hiện sau giá gói" khi Tên trống / chỉ khoảng trắng / có khoảng trắng đầu cuối: ẩn hay hiện, có cắt khoảng trắng không? | Không chặn | BA | mới từ Phase 3 (mã tạm Q-P8-03) |
| Q-56 | Ô Kỳ của form Tạo gói khi không còn kỳ Đang dùng nào: hiện gì, có tạo được gói không kỳ không? | Không chặn | BA ADM-001 | mới từ Phase 3 (mã tạm Q-P8-04) |
| Q-57 | Sửa gói đổi kỳ (vd Quý → Năm) có đổi hạn / giá / điểm của gói đã bán không (QT11 chỉ nói độ dài kỳ không đổi)? | Không chặn (ngoài phạm vi ADM-002, không assert) | BA ADM-001 | mới từ Phase 3 (mã tạm Q-P8-05) |
| Q-58 | Form Sửa gói có cho Lưu khi gói đang gắn kỳ Ngừng dùng và người dùng không đổi ô Kỳ không (QT08 chỉ nói "vẫn giữ kỳ đó")? | Một phần ([KYTT_498] KHÔNG tính phủ tới khi duyệt GA-25) | BA ADM-001, Dev | mới từ Phase 3 (mã tạm Q-P8-06) |
| Q-59 | Có chủ trương chặn / loại bỏ ký tự đặc biệt hoặc thẻ markup khi nhập Tên / Mô tả không? (GA-11 đang giả định lưu y như nhập, hiển thị như chữ) | Không chặn (GA-11 đã duyệt); BA trả lời khác → đổi Expected [KYTT_561]–[KYTT_574] | BA, Dev | mới từ Phase 3 (mã tạm Q-P9-02) |
| Q-60 | App khách: Tên kỳ rất dài (tới 50 ký tự, không dấu cách) cắt / xuống dòng / tràn ở thẻ gói thế nào? | Không chặn (ĐO & GHI) | BA ADM-001 / app khách | mới từ Phase 3 (mã tạm Q-P9-03) |
| Q-61 | Back / Forward / F5 khi hộp thoại có dữ liệu chưa lưu: có cảnh báo rời trang không, dữ liệu nhập có giữ không? | Không chặn (ĐO & GHI) | BA | mới từ Phase 3 (mã tạm Q-P9-04) |
| Q-62 | Tiêu chí nghiệm thu "không vỡ bố cục" của GA-11 (tràn khung, che nút, thanh cuộn ngang…): mức nào là Fail? ([KYTT_574] chỉ assert nút thao tác thấy và bấm được) | Không chặn | BA, Design | mới từ Phase 3 (mã tạm Q-P9-05) |

**Tổng sau Phase 3: 62 Q** — 24 từ Phase 1 + 38 mới từ Phase 3.

### Mâu thuẫn / gap spec gửi BA (không phải Q thường)

Đ-01 (AC52: "6 ký tự" ↔ 5 ký tự nhìn thấy), Đ-04 (nhánh thiếu của Chuyển Ngừng dùng), Đ-03 (hai kiểu toast mất kết nối), Đ-11 (cùng sửa), Đ-16 ADM-003 chéo (toggle Hàng tháng / Hàng năm ↔ kỳ tuỳ ý) và Đ-17 (dấu ")" thừa).

## 9. Giả định minh bạch đề xuất (GA — GA-01…13 và 9 GA Phase 3 đã duyệt; GA-14, 15, 16, 20, 21, 22, 25 chờ BA)

Mỗi case dùng giả định ghi câu điều kiện ở cột Note. **GA không thay quyết định của BA** — chỉ để Phase 3 viết được; BA / Dev chốt khác thì đổi Expected nhóm tương ứng.

- **GA-01 (Q-01):** Phase 3 **thiết kế** case theo spec + prototype; thực thi `Blocked (Chờ build)`. Case phụ thuộc form Gói / app khách ghi Precondition "form Gói đã đổi sang ô Kỳ; gói gắn kỳ bằng seed"; không đổi Expected. Chưa có build → không gán Pass / Fail.
- **GA-02 (Q-02):** cùng sửa một kỳ = **người lưu sau ghi đè (last-write-wins), không báo xung đột**; cột Trước của nhật ký = giá trị tại **thời điểm lưu** của người lưu sau; đây là ĐO & GHI (không Pass / Fail). **Bất biến assert:** không bao giờ có 2 kỳ cùng Số tháng / cùng Tên (so theo QT02), không đổi Số tháng khi có gói, nhật ký không thiếu dòng cho thao tác thành công. **Điều kiện áp:** Q-02.
- **GA-03 (Q-03):** đếm theo **ký tự nhìn thấy**; assert biên 49 / 50 / 51 và 254 / 255 / 256 bằng chữ / số / dấu tiếng Việt dựng sẵn (không emoji, không tổ hợp); emoji / ký tự tổ hợp / xuống dòng = ĐO & GHI. AC52: assert "lưu được + hiển thị đúng 'Quý ⭐' ở mọi nơi"; con số "6" ghi nhận Đ-01, **không assert**. **Điều kiện áp:** Q-03.
- **GA-04 (Q-04, Q-18):** theo đúng chữ QT02 — trim đầu cuối + không phân biệt hoa thường; "Quy" ≠ "Quý" (hai tên khác, cho phép); khoảng trắng giữa chữ giữ nguyên, không gộp; "khoảng trắng" = dấu cách thường. Ca dấu / Unicode / ký tự vô hình: ĐO & GHI + finding nếu bản dev coi trùng. **Điều kiện áp:** Q-04 + CH-ADM-015 chưa trả lời.
- **GA-05 (Q-05):** tester **tự tạo vai trò test** với tổ hợp quyền (R0–R6), không dựa gán mặc định; sau phát hành ghi nhận vai trò nào có sẵn quyền (ĐO & GHI); thu hồi quyền Xem khi đang ở màn: assert "thao tác kế tiếp bị chặn, không lộ dữ liệu", hành vi hiển thị ĐO & GHI (docs/01 "hiệu lực ở thao tác kế tiếp"). **Điều kiện áp:** Q-05.
- **GA-06 (Q-06):** kiểm quyền / RB01 / RB02 qua API **chỉ khi Dev cấp contract**; assert "bị từ chối, dữ liệu không đổi, không có dòng *Thay đổi dữ liệu* mới"; qua UI assert TB-03. **Không assert mã HTTP / mã lỗi** (CH-CHUNG-002 mở). **Điều kiện áp:** Q-06.
- **GA-07 (Q-07):** migration kiểm trên **bản sao dữ liệu** (K8): AC50 (Tháng 1 / thứ tự 1, Năm 12 / thứ tự 2, Đang dùng; month → Tháng, year → Năm, null → trống; tổng khớp, gồm gói Ngừng bán); rollback / "quay lại bản cũ" và chạy lại (idempotent) = `Chờ Q-07` / cần Dev, không tính phủ. Không chạy trên dữ liệu thật. **Điều kiện áp:** Q-07.
- **GA-08 (Q-08):** nhánh thiếu của Chuyển Ngừng dùng theo suy luận: mất quyền Sửa → TB-03 và hộp chặn đóng; kỳ đã xoá → TB-07 và tải lại danh sách; mất kết nối → TB-09 "Lỗi hệ thống" (như ngoại lệ 12); số gói về 0 giữa chừng → vẫn chuyển được (ĐO & GHI). Ghi `[giả định GA-08]` trong Expected, nhóm B, **không tính phủ**. **Điều kiện áp:** Q-08.
- **GA-09 (Q-09):** AC23 chỉ kiểm **nhãn giá "/ <Tên kỳ>" đúng chữ, đổi ngay** ở form Gói / danh sách gói / app khách (nếu có build); **không** kiểm bố cục, toggle Hàng tháng / Hàng năm, kỳ ngoài Tháng / Năm, gia hạn theo số tháng (ngoài phạm vi `A002:669-670`). **Điều kiện áp:** Q-09; BA ADM-001 / ADM-003 chốt khác → thêm case.
- **GA-10 (Q-19):** sửa Tên: so trùng **loại trừ chính kỳ đang sửa**; ô Số tháng cho chọn lại số của chính kỳ (số kỳ khác mờ, `A002:522`). Suy từ QT11 (sửa chính tả) + 10C. **Điều kiện áp:** Q-19.
- **GA-11 (Q-10, Q-11, Q-12, Q-13, Q-14, Q-15, Q-16, Q-17, Q-20, Q-21, Q-23, Q-24; bất biến an toàn hiển thị):** chỉ assert phần **có chữ / số trong spec**; phần mơ hồ ĐO & GHI. **Bất biến:** tên / mô tả có ký tự đặc biệt hoặc thẻ markup (mô tả bằng lời) hiển thị **nguyên văn như chữ thường, không thực thi, không vỡ bố cục** ở danh sách, chi tiết, nhật ký, form Gói, nhãn giá app khách — vi phạm = bug **Critical bảo mật**; nội dung lưu y như nhập (QT01, QT10).
- **GA-12 (Q-22, hiệu năng, a11y, trình duyệt):** Chrome mới nhất desktop ≥ 1280 px là chuẩn assert; trình duyệt khác / zoom / độ phân giải ĐO & GHI; a11y vi phạm = finding **Usability**, **không chặn sign-off** tới khi Q-22 chốt; hiệu năng ("gần như tức thì") ĐO & GHI, không Fail theo ngưỡng.
- **GA-13 (automation):** regression **thủ công**; đánh dấu `Automation candidate` cho ca ổn định (validation, sắp xếp, lọc, ma trận quyền). Không viết code automation (chưa cấu hình, Phase 4/5 bỏ qua).

### GA mới từ Phase 3 (GA-14…GA-29) — **mới từ Phase 3; Hồng duyệt 9 GA ngày 2026-12-12, 7 GA "đổi kỳ vọng" chờ BA**

GA-01…GA-13 ở trên đã được Hồng duyệt 12/12/2026 (TP-ADM-002 mục 0). Các GA dưới đây do writer đề xuất ở Phase 3 (mã tạm `GA-P<n>-nn`), chính thức hoá số ở bước gộp. **Quyết định Hồng 2026-12-12:** duyệt 9 GA loại "quy ước thực thi / phạm vi assert / dữ liệu" (GA-17, 18, 19, 23, 24, 26, 27, 28, 29); giữ **chờ BA** 7 GA loại "đổi kỳ vọng" (GA-14, 15, 16, 20, 21, 22, 25). Loại **"Đổi kỳ vọng"** → case / vế phụ thuộc ghi "KHÔNG tính phủ (chờ duyệt GA-nn)" hoặc "vế … chưa tính phủ"; loại **"Quy ước thực thi / phạm vi / dữ liệu"** → không đổi Expected, case vẫn tính phủ có điều kiện.

| GA | Mã tạm | Q | Giả định | Loại | Case ảnh hưởng |
|---|---|---|---|---|---|
| GA-14 | GA-P1-01 | Q-25 | "Xoá bộ lọc" và "Xoá tất cả" xoá cả từ khoá tìm lẫn bộ lọc Trạng thái, đưa danh sách về đủ kỳ theo "Thứ tự hiển thị" (theo prototype `:322`) | Đổi kỳ vọng — **chờ BA** (Hồng giữ chờ 2026-12-12) | [KYTT_030] (đang `Chờ Q-25`, KHÔNG tính phủ; duyệt → đổi `Chờ` thành khẳng định) |
| GA-15 | GA-P2-01 | Q-28 | Enter trong ô Mô tả = xuống dòng, không gửi form | Đổi kỳ vọng — **chờ BA** (Hồng giữ chờ 2026-12-12) | [KYTT_128] (nhóm B) |
| GA-16 | GA-P2-02 | Q-30 | Race trùng Tên → người lưu sau nhận lỗi tại chỗ NL07 "Tên kỳ đã tồn tại. Vui lòng nhập tên khác."; bất biến không có 2 kỳ trùng Tên (đã có ở GA-02) | Đổi kỳ vọng — **chờ BA** (Hồng giữ chờ 2026-12-12) | [KYTT_123], [KYTT_202] (nhóm B) |
| GA-17 | GA-P4-01 | Q-01 | Khi chưa có form Gói đã đổi: Dev seed gắn / gỡ gói vào kỳ theo yêu cầu trong lúc phiên A đang mở hộp Sửa / bảng chi tiết; không có cơ chế này → case `Blocked` lúc chạy, không tính phủ khi sign-off | Quy ước thực thi (không đổi Expected) — **đã duyệt (Hồng 2026-12-12)** | [KYTT_217], [KYTT_238], [KYTT_256], [KYTT_257], [KYTT_258], [KYTT_276] |
| GA-18 | GA-P4-02 | Q-39 | AC27 chỉ assert kịch bản "mở Sửa, không chạm ô nào, bấm Lưu kỳ"; biến thể gõ lại / khoảng trắng / đổi hoa thường ĐO & GHI | Quy ước phạm vi assert (không đổi Expected) — **đã duyệt (Hồng 2026-12-12)** | [KYTT_247]; [KYTT_271], [KYTT_459] (nhóm B) |
| GA-19 | GA-P4-03 | Q-37 | Chi tiết kỳ chỉ assert 6 dòng "Thông tin kỳ" của spec; dòng khác của prototype ĐO & GHI | Quy ước phạm vi assert (không đổi Expected) — **đã duyệt (Hồng 2026-12-12)** | [KYTT_213]; [KYTT_269] (nhóm B) |
| GA-20 | GA-P4-04 | Q-40 | Chữ chú thích khoá Số tháng với số gói ≠ 5 lấy theo mẫu AC24, thay N bằng số gói thực tế | Đổi kỳ vọng (một vế) — **chờ BA** (Hồng giữ chờ 2026-12-12) | [KYTT_237], [KYTT_238], [KYTT_246] — vế chữ chú thích chưa tính phủ; vế khoá Số tháng tính phủ |
| GA-21 | GA-P5-01 + GA-P7-01 | Q-06, Q-17 | Mở rộng GA-06: thao tác không thành công (lỗi mạng, lỗi hệ thống, sai dữ liệu một ô, xoá / chuyển thất bại TB-06…TB-09) không ghi dòng *Thay đổi dữ liệu*; lần thử lại thành công chỉ ghi đúng 1 dòng (suy từ QT16 "mỗi lần thêm, sửa, xoá, chuyển trạng thái ghi") | Đổi kỳ vọng (một vế) — **chờ BA** (Hồng giữ chờ 2026-12-12) | [KYTT_308], [KYTT_310], [KYTT_312] (bước 5); [KYTT_439], [KYTT_440], [KYTT_442], [KYTT_443], [KYTT_444], [KYTT_445], [KYTT_575] (dòng nhật ký) — vế đó chưa tính phủ, phần còn lại tính phủ |
| GA-22 | GA-P6-01 | Q-46 | "Sửa kỳ" cần thêm quyền Xem (QT15) ⇒ quyền Xem bị thu hồi lúc hộp Sửa đang mở thì bấm "Lưu kỳ" không ghi được thay đổi; chữ / toast ĐO & GHI | Đổi kỳ vọng — **chờ BA** (Hồng giữ chờ 2026-12-12) | [KYTT_373] (KHÔNG tính phủ) |
| GA-23 | GA-P7-02 | Q-49 | Tài khoản test R5 xem được màn Nhật ký hoạt động và đọc được bảng Trường · Trước · Sau; không dựa gán quyền mặc định | Quy ước thực thi (không đổi Expected) — **đã duyệt (Hồng 2026-12-12)** | [KYTT_421]–[KYTT_434], [KYTT_439]–[KYTT_445], [KYTT_448]–[KYTT_450] |
| GA-24 | GA-P8-01 | Q-54 | Nhãn giá assert ở danh sách gói và app khách (nếu có build); các màn khác của Gói ĐO & GHI tới khi Q-54 chốt | Quy ước phạm vi assert (không đổi Expected) — **đã duyệt (Hồng 2026-12-12)** | [KYTT_507], [KYTT_526]; [KYTT_543] (nhóm B) |
| GA-25 | GA-P8-02 | Q-58 | Lưu gói khi giữ nguyên kỳ Ngừng dùng là hợp lệ (suy từ QT08 "vẫn giữ kỳ đó"); form chặn lưu → ghi bug và hỏi BA | Đổi kỳ vọng — **chờ BA** (Hồng giữ chờ 2026-12-12) | [KYTT_498] (KHÔNG tính phủ) |
| GA-26 | GA-P8-03 | Q-07 | Số liệu K8 (9 gói: 4 tháng, 3 năm, 2 không chu kỳ) chỉ minh hoạ; tester thay theo bản sao thật, assert theo quan hệ (kỳ Tháng = số gói chu kỳ tháng, kỳ Năm = số gói chu kỳ năm, tổng khớp) | Quy ước dữ liệu (không đổi Expected) — **đã duyệt (Hồng 2026-12-12)** | [KYTT_520]–[KYTT_529] |
| GA-27 | GA-P8-04 | Q-01, Q-09 | Tên nút / ô của form Gói theo bản dev hiện tại (`RPT:256-257`: "+ Tạo gói", "Sửa gói", "Lưu gói", "Tạo gói"; ô "Kỳ thanh toán"); ADM-001 đổi tên thì cập nhật Steps, không đổi Expected | Quy ước thực thi (không đổi Expected) — **đã duyệt (Hồng 2026-12-12)** | Mọi case dùng form Gói (part Tích hợp + R1, GA-11 form Gói) |
| GA-28 | GA-P9-01 | — | Cách kiểm "không thực thi" (GA-11): không hộp thoại cảnh báo của trình duyệt, Console không lỗi do chuỗi chèn, Inspect chỉ chứa văn bản | Quy ước thực thi (không đổi Expected) — **đã duyệt (Hồng 2026-12-12)** | [KYTT_561]–[KYTT_574] |
| GA-29 | GA-P9-02 | — | R8: kiểm bằng so với baseline cùng gói / cùng ngày mua (Tháng = 1 tháng, Năm = 12 tháng); công thức ngày thuộc ADM-004 | Quy ước thực thi (không đổi Expected) — **đã duyệt (Hồng 2026-12-12)** | [KYTT_586] (nhóm A, chỉ so baseline); [KYTT_619] (nhóm B, ĐO & GHI số tháng) |

## 10. Rủi ro

| # | Rủi ro | Mức | Ứng phó |
|---|---|---|---|
| RK-01 | **Migration sai** (gói cũ mất chu kỳ / gắn nhầm kỳ) → sai nhãn giá, hạn gói đang bán, không hoàn lại | Cao | GA-07; bản sao dữ liệu K8; AC50; Q-07 |
| RK-02 | **Race xoá / đổi Số tháng lúc vừa gắn gói** → gói trỏ kỳ đã xoá / sai độ dài kỳ (bỏ lọt RB01, RB02) | Cao | AC33, AC46 (2 phiên P2); kiểm lại lúc lưu; Q-06 |
| RK-03 | **Thiếu kiểm quyền ở API** (chỉ ẩn nút) → lộ thao tác Thêm / Sửa / Xoá cho vai trò không đủ quyền | Cao | R0–R7; GA-05, GA-06; Q-05, Q-06 |
| RK-04 | **Trùng Tên / Số tháng khi cùng lúc** nếu DB không có UNIQUE (CH-ADM-015 ⏳) hoặc collation khác chữ spec | Trung bình–Cao | AC10; GA-04; Q-04 |
| RK-05 | **Tên kỳ lệch nghĩa hiển thị ngay trên app khách** (đổi "Tháng" thành "Năm" mà số tháng vẫn 1; không có lớp chặn — đã được BA chấp nhận `A002:361`) | Trung bình | Ghi nhận, không Fail; AC23 |
| RK-06 | **Chưa có build** (Chờ dev) + phụ thuộc ADM-001 / app khách chưa có spec → phần lớn AC chỉ thiết kế được | Cao | GA-01; Q-01; `Blocked (Chờ build)` |
| RK-07 | **Xoá hẳn không khôi phục** (QT17) — nếu RB01 bị bỏ lọt thì mất dữ liệu | Trung bình | AC29–AC33; nhật ký còn sau xoá (AC41) |
| RK-08 | **Chữ độc / markup trong Tên kỳ** hiển thị ở app khách (public) | Trung bình | GA-11; case mô tả bằng lời |
| RK-09 | **Vênh chéo ADM-003 / app khách** (toggle Hàng tháng / Hàng năm ↔ kỳ tuỳ ý) | Trung bình | Q-09; GA-09; §4.3 |
| RK-10 | **Spec thiếu nhánh** (Chuyển Ngừng dùng, cùng sửa, mất quyền Xem) → Pass / Fail dựa diễn giải | Trung bình | GA-02, GA-05, GA-08; Q-02, Q-05, Q-08 |

## 11. Viết được ngay (không chờ BA)

- **Chữ nguyên văn trong spec:** toàn bộ lỗi tại chỗ (`A002:206-221`), 9 toast TB-01…TB-09 (chữ / mức / 8 giây / màn sau, `A002:546-554`), hộp thoại xác nhận xoá `"Xoá kỳ thanh toán "<Tên>"?"` + "Kỳ đã xoá không khôi phục được." (`A002:131`), hộp chặn xoá (`A002:176`), chú thích khoá Số tháng (`A002:121`), trạng thái trống / lỗi tải / không phù hợp (`A002:105`, `:149`, `:152`), tooltip đủ 12 kỳ (`A002:197`), ghi chú đầu hộp thoại (`A002:528`), "Chưa có gói dịch vụ nào dùng kỳ này." (`A002:271`), "Kỳ thanh toán không tồn tại hoặc đã bị xoá." (`A002:155`).
- **Thêm kỳ + validation (AC01–AC13, AC51–AC53):** hộp thoại mặc định, biên Tên / Mô tả / Thứ tự, Số tháng mờ, đủ 12 kỳ, khoá nút khi gửi.
- **Danh sách (AC14–AC19, LP01):** tìm / lọc / 6 sắp xếp / 3 kiểu xem / URL / chip / trống / lỗi tải.
- **Chi tiết / Sửa / Xoá / Chuyển Ngừng dùng (AC20–AC33):** theo chữ spec, K1 / K2 / K7.
- **Quyền (AC34–AC38, AC42) và Nhật ký (AC39–AC41):** R0–R7.
- **Quy tắc không AC (nhóm A):** QT03 (không gõ tay, chỉ 1–12), QT07 (mặc định Đang dùng), QT13 (đếm cả Đang bán + Ngừng bán), QT14 (phân trang, chân trang), QT17 (không thùng rác).
- **Viết bước, Expected `Chờ`:** Q-02 (cùng sửa — ĐO & GHI theo GA-02), Q-07 (rollback migration), Q-08 (nhánh thiếu — `[giả định GA-08]`).
- **Viết đủ, thực thi cần Dev / build (Q-01):** race 2 phiên, lỗi hệ thống (TB-02, 08, 09), migration, tích hợp form Gói / app khách.

### 11.1 Gợi ý chia part cho writer

53 AC + 18 QT + 18 NL + 9 toast + vế không AC, × (validation biên, ma trận quyền, race, tích hợp) → ước **≈ 340–400 case** (điểm giữa ≈ 370; tiền lệ: GONI-US3 365 case, NR-DOI-TEN-NHANH 231 case, feature CRUD admin nhỏ hơn nhưng high-risk). **Nên chia 8 part** (mỗi part ≤ ~55 case, một writer / part, gộp sau):

| Part | Nội dung | Phủ | Ước |
|---|---|---|---|
| P1 | Danh sách: tìm / lọc / sắp xếp / 3 kiểu xem / phân trang / URL / trạng thái trống – lỗi tải – skeleton / đếm | AC14–AC19; QT14; NL02, NL18; Luồng phụ 01; 10B | 45–55 |
| P2 | Thêm kỳ — luồng chính: hộp thoại mặc định, thêm thành công (Đang dùng / Ngừng dùng), vị trí theo sắp xếp, đếm, bảng chi tiết, không toast, đủ 12 kỳ, hành vi hộp thoại (Huỷ / Esc / × / ngoài / Enter / khoá nút / blur) | AC01–AC04, AC51; QT04, QT05 (mặc định), QT07; NL03, NL04; 10C | 40–50 |
| P3 | Validation dữ liệu: Tên (trống / khoảng trắng / trim / trùng / 49-50-51 / emoji / ký tự đặc biệt), Số tháng, Thứ tự, Mô tả, dòng phụ "Hiện sau giá gói" | AC06–AC09, AC11–AC13, AC52, AC53; QT01–QT03, QT05, QT06; NL06–NL11 | 50–60 |
| P4 | Xem chi tiết + Sửa kỳ: bảng chi tiết, Gói đang dùng, Mở toàn trang, link kỳ đã xoá, sửa từng trường, khoá Số tháng, hint Ngừng dùng, Lưu không đổi, Ngừng dùng ↔ Đang dùng | AC20–AC28; QT11, QT12, QT13; NL15, NL16; Luồng phụ 02, 03 | 50–60 |
| P5 | Xoá + Chuyển sang Ngừng dùng + hộp chặn: xác nhận, xoá hẳn, chặn N gói, nút theo trạng thái / quyền, race TB-06 / 07 / 08 / 09 | AC29–AC33, AC47–AC49; QT12, QT13, QT17; NL14, NL17; Luồng phụ 04, 05 | 40–50 |
| P6 | Quyền + phạm vi dữ liệu + Nhật ký + toast: ma trận R0–R7, mất quyền giữa chừng, Trường · Trước · Sau, giữ sau xoá, loại *Yêu cầu ghi*, 9 toast (chữ / mức / 8 giây / không toast thành công) | AC34–AC43; AC44–AC46; QT15, QT16; NL01, NL13; 10D, 10E | 50–60 |
| P7 | Tích hợp & dữ liệu ban đầu: form Gói (QT08, QT09), nhãn giá (QT10, QT11), app khách, đếm gói, migration QT18, quyền mới, race ghép gói (AC10, AC28, AC33, NL16) | AC05, AC10, AC23, AC26, AC50; QT08–QT11, QT18 | 40–50 |
| P8 | Xuyên nhóm: bảo mật black-box (GA-11), a11y (GA-12), regression R1–R9, exploratory (cùng sửa, phiên hết hạn, back / forward, nhiều tab), Edge | AC42, AC51–AC53 | 35–45 |

Cấm writer nạp rule mobile / case cũ có payload (tránh 403); case bảo mật mô tả bằng lời. Mã case: `KYTT_001…` (khoảng theo part, tạm; đánh lại khi gộp). Q mới phát sinh ở Phase 3 dùng mã tạm `Q-P<n>-nn`, GA mới `GA-P<n>-nn`, rồi đổi theo bảng gộp.

## 12. Kết quả intake (output block)

```yaml
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực
featureId: "ADM-002"
caseCode: "KYTT"
lane: high-risk
flags: [data-integrity, security-test, regression-scope, cross-service-e2e, flaky-risk]
hardGatesTriggered: [data-integrity, security-test]   # data-integrity: migration QT18 + RB01/RB02 + xoá hẳn; security-test: thêm 4 quyền mới + kiểm quyền mọi API. cross-service-e2e chỉ flag (không contract, ADM-001 + app khách chưa có spec); multi-tenant KHÔNG bật (A002:644)
testDepth: "Happy/Edge/Error đủ QT01..QT18 + NL01..NL18 + AC01..AC53 + vế không AC (§2.4) + ma trận quyền R0..R7 + race 2 phiên + migration trên bản sao dữ liệu + tích hợp form Gói/app khách (có điều kiện build) + security black-box + exploratory + a11y + regression thủ công (automation chưa cấu hình)"
recommendedTestTypes: [acceptance, system, e2e, security-test, regression, exploratory, a11y]   # perf-smoke KHÔNG đề xuất (tối đa 12 kỳ, mức dùng rất thấp)
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-test-case-writing, qa-defect, qa-exit-criteria]
optionalSkills: [qa-api-test, qa-e2e-playwright]   # qa-api-test chỉ khi Dev cấp contract (Q-06); qa-e2e-playwright chỉ để thiết kế a11y/e2e, không chạy automation
excludedSkills: [qa-testcase-mobile]   # cấm theo brief + web
traceAxes: "QT01..QT18 (trục chính; QT03, QT07 không AC) · NL01..NL18 + TB-01..TB-09 · AC01..AC53 (mã QA gán theo thứ tự mục 11) -> QT/NL (§2.3)"
sources:
  acSource: "tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 002 - Kỳ thanh toán - thanhnt - 12-12-2026.md (v1.1)"
  related: ["docs/00-08 (DOC05:22-35, DOC08:15-32, DOC01:131-135, DOC04:9-10, DOC07:10)", "Nguồn/: Trả lời câu hỏi Kỳ thanh toán, Phiếu hỏi dev ADM-002 (và bản ADM-002 + ADM-003), Kiểm chứng Gopany Admin, Reverse Gói dịch vụ REPORT (ADM-001, ngữ cảnh)", "prototype/ADM-002 - Kỳ thanh toán - prototype.html"]
  unverifiable: ["5 ảnh prototype/anh/*.jpg (không mở được — tên file Unicode)", "file thiết kế (chưa có)", "build Admin có màn Kỳ thanh toán (Chờ dev)", "ADM-001 spec (chưa có)", "app khách đọc kỳ (spec chưa có)", "API / mã lỗi (CH-ADM-013/014, CH-CHUNG-002 chưa trả lời)", "UNIQUE chống race (CH-ADM-015 chưa trả lời)"]
platforms: ["Gopany Admin web (admin.gopany.test), Chrome mới nhất desktop >= 1280px", "2 phiên admin song song", "app khách app.gopany.com/plan (chỉ nhãn giá, có điều kiện build)"]
testAccountsMatrix: "R0 không vai trò quản trị, R1 Xem, R2 Xem+Thêm, R3 Xem+Sửa, R4 Xem+Xoá, R5 đủ 4 quyền, R6 Thêm/Sửa/Xoá không Xem, R7 đổi quyền khi phiên mở, P2 phiên thứ hai; dữ liệu K0..K8 (sau phát hành, Tháng 5 gói, kỳ Ngừng dùng có gói, 11/12 kỳ, thứ tự 1-2-2-7, danh sách trống, chuỗi biên, kỳ 0 gói dùng 1 lần, bản sao dữ liệu migration) — case race/xoá/migration dùng dữ liệu 1 lần"
devDependencies: ["build có màn Kỳ thanh toán + form Gói đã đổi + app khách", "seed/reset kỳ + gói (K0-K8)", "gán 4 quyền mới cho vai trò test / xác nhận gán mặc định", "cơ chế giả lập lỗi hệ thống / mất kết nối (TB-02, 08, 09, NL02)", "contract API kỳ + mã lỗi (CH-ADM-013/014, CH-CHUNG-002)", "xác nhận UNIQUE chống race + collation (CH-ADM-015)", "bản sao dữ liệu + script migration + cách rollback", "xem dữ liệu BE / nhật ký kỹ thuật"]
pmBaDependencies: ["cùng sửa một kỳ (Q-02)", "cách đếm ký tự AC52 (Q-03)", "trùng tên có dấu / Unicode (Q-04)", "gán quyền mặc định (Q-05)", "migration + rollback (Q-07)", "nhánh thiếu của Chuyển Ngừng dùng (Q-08)", "hiển thị app khách cho kỳ ngoài Tháng/Năm + mặc định ô Kỳ (Q-09, ADM-001/003)"]
discrepancies: 25   # Đ-01..Đ-19 vênh/gap/ghi nhận trong ADM-002 (+ chéo ở §4.3), Đ-20..Đ-25 đã rõ nhờ nguồn
contradictionsForBA: [Đ-01, Đ-03, Đ-04, Đ-11, "Đ-17 (dấu ) thừa)", "ADM-003 toggle Hàng tháng/Hàng năm <-> kỳ tuỳ ý (Q-09)"]
questions:
  total: 62   # Q-01…Q-62 (Q-01…Q-24 từ Phase 1; Q-25…Q-62 thêm ở Phase 3 — xem bảng Q trong test-cases/ADM-002.md)
  critical: [Q-01, Q-02, Q-03, Q-04, Q-05, Q-06, Q-07, Q-08, Q-09]   # trọng yếu
  nonCritical: [Q-10, Q-11, Q-12, Q-13, Q-14, Q-15, Q-16, Q-17, Q-18, Q-19, Q-20, Q-21, Q-22, Q-23, Q-24, "Q-25…Q-62 (mới từ Phase 3, không trọng yếu hoặc một phần — mức từng Q ở bảng Q trong test-cases/ADM-002.md)"]
  blockingExecution: [Q-01, Q-06, Q-07]   # không chặn thiết kế
  pendingDevTechnical: [CH-ADM-013, CH-ADM-014, CH-ADM-015, CH-CHUNG-002]   # ⏳ docs/08 — đã gộp vào Q-04, Q-06
  blockingWholeFeature: []   # không Q nào chặn toàn bộ feature
assumptions:   # GA-01…GA-29
  approved: [GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-07, GA-08, GA-09, GA-10, GA-11, GA-12, GA-13, GA-17, GA-18, GA-19, GA-23, GA-24, GA-26, GA-27, GA-28, GA-29]   # GA-01…13 Hồng duyệt 12/12/2026 sau Phase 1; GA-17/18/19/23/24/26/27/28/29 (quy ước thực thi / phạm vi assert / dữ liệu) đã duyệt (Hồng 2026-12-12)
  pendingApproval: [GA-14, GA-15, GA-16, GA-20, GA-21, GA-22, GA-25]   # chờ BA — loại "đổi kỳ vọng"; case / vế phụ thuộc vẫn KHÔNG tính phủ
crossImpact:
  ADM-001: "form Gói đổi ô Chu kỳ -> Kỳ (RPT:256, :259, :207, :211; A002:669, :712); AC05/20/23/24/26/50 chạy được khi form đã đổi; mặc định ô Kỳ + lọc gói theo kỳ + đổi kỳ của gói chưa có spec"
  ADM-003: "A003:524 (gói đổi kỳ không tự đổi điểm), A003:129/:233/:235/:470 (toggle Hàng tháng/Hàng năm) <-> kỳ tuỳ ý (Q-09)"
  ADM-004: "A004:313-314 (hạn điểm = kỳ của gói kết thúc), A004:39/:206; QT12 ADM-002 bảo vệ hạn điểm; gia hạn theo số tháng của kỳ ngoài phạm vi"
  ADM-005: "không tham chiếu kỳ; chung quy ước nhật ký (A005:242) + mô hình quyền"
  GONI: "không ảnh hưởng (grep 0)"
splitParts: "8 part (P1..P8), ước 340-400 case (điểm giữa ~370; P1 45-55, P2 40-50, P3 50-60, P4 50-60, P5 40-50, P6 50-60, P7 40-50, P8 35-45)"
reason: "ADM-002 khai danh mục Kỳ thanh toán dùng cho Gói dịch vụ: migration dữ liệu ban đầu (QT18) + ràng buộc RB01/RB02 (chặn xoá / đổi Số tháng khi còn gói, xoá hẳn không khôi phục) + 4 quyền mới kiểm ở mọi API -> hard gate data-integrity và security-test; thêm regression-scope (form Gói, nhãn giá app khách, vai trò, nhật ký), cross-service-e2e (Admin -> form Gói -> app khách, chỉ flag), flaky-risk (race 2 phiên) -> 5 flag, lane high-risk. Spec có đủ AC (53) + 18 QT nên không blocked-no-ac; nhưng 'Chờ dev' chưa có build, phụ thuộc ADM-001 chưa có spec -> thiết kế được, thực thi chờ build."
nextAction:
  - "Parent áp quyết định thường trực của Hồng (nếu còn hiệu lực) -> qa-test-planner (Phase 2) với intake này; plan nêu ma trận R0-R7 + K0-K8, dữ liệu dùng 1 lần, GA-01..GA-13, bất biến GA-02 / GA-11, yêu cầu Dev §6, chia 8 part. Nếu không còn -> DỪNG, hỏi Hồng xác nhận scope + 2 hard gate (data-integrity, security-test) và việc giữ cross-service-e2e ở mức flag."
  - "Gửi BA/PM bảng Đ-xx + Q-xx, ưu tiên Q-02 (cùng sửa), Q-03 (đếm ký tự AC52), Q-04 (trùng tên có dấu), Q-05 (gán quyền mặc định), Q-07 (migration + rollback), Q-08 (nhánh thiếu Chuyển Ngừng dùng), Q-09 (ADM-001 / ADM-003 / app khách); gửi Dev Q-01, Q-06, CH-ADM-013/014/015, CH-CHUNG-002."
  - "Báo chủ run ADM-001 / ADM-003 / ADM-004: §4.3 liệt kê điểm chạm; KHÔNG sửa file của feature khác trong run này."
```

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-12-12 | QA (qa-intake-classifier) | Tạo intake từ ADM-002 Kỳ thanh toán (v1.1, 12/12/2026: 18 Quy tắc, 18 Ngoại lệ, 9 toast, 53 tiêu chí nghiệm thu) + docs/00–08, Nguồn (Trả lời câu hỏi Kỳ thanh toán, Phiếu hỏi dev ADM-002, Kiểm chứng Gopany Admin, Reverse Gói dịch vụ), prototype HTML (5 ảnh chưa xem được). Lane high-risk (5 flag; 2 hard gate: data-integrity, security-test), 25 Đ, 24 Q (9 trọng yếu), 13 GA chờ Hồng duyệt. Rà chéo ADM-001 / 003 / 004 / 005 (§4.3). Đề xuất chia 8 part, ước 340–400 case. |
| 2026-12-12 | QA (qa-test-case-writer, gộp Phase 3) | Bổ sung §8 "Q mới từ Phase 3" Q-25…Q-62 (38 Q, gộp từ 43 mã tạm của 9 part) và §9 "GA mới từ Phase 3" GA-14…GA-29 (16 GA, chưa duyệt). Không sửa phần khác. File case gộp: `wiki/qa/test-cases/ADM-002.md` (428 case). |
| 2026-12-12 | QA (qa-test-case-writer) | Ghi nhận quyết định Hồng 2026-12-12: **đã duyệt** GA-17, 18, 19, 23, 24, 26, 27, 28, 29 (quy ước thực thi / phạm vi assert / dữ liệu — không đổi Expected); **chờ BA** GA-14, 15, 16, 20, 21, 22, 25 (đổi kỳ vọng — case / vế phụ thuộc vẫn KHÔNG tính phủ). Sửa tiêu đề + đoạn dẫn §9 "GA mới từ Phase 3", cột Loại bảng GA, 4 dòng Q (Q-37/39/49/54), YAML `assumptions`. |
