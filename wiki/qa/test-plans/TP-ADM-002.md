---
id: TP-ADM-002
feature: ADM-002 (không có FEAT spine — nguồn = đặc tả ADM-002 v1.1 12/12/2026 trong tailieu/Gopany-App/Gopany-App/dac-ta/ADM/)
caseCode: KYTT
createdBy: QA
createdAt: 2026-12-12
status: Ready          # Draft | Ready | Executing | Signed-off — Ready: design review 91/100 pass (loop 1, REVIEW-ADM-002.md); case Phase 3 đã gộp (429 case: A 322 / B 107, ADM-002.md); chưa thực thi (chưa có build — Q-01); GA-14…GA-29: Hồng 2026-12-12 duyệt GA-17/18/19/23/24/26/27/28/29, GA-14/15/16/20/21/22/25 (đổi kỳ vọng) chờ BA
lane: high-risk
platforms: [Gopany Admin web — Chrome desktop >= 1280px]
parts: [P1, P2, P3, P4, P5, P6, P7, P8, P9]
---

# TP-ADM-002: Test Plan — [ADM-002] Kỳ thanh toán (Gopany Admin web › Gói & thanh toán › Kỳ thanh toán)

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md` và không có `.project-config.yml` → config inline (brief `wiki/qa/features/ADM/_brief-orchestrator.md`; discipline QA black-box; automation = **chưa cấu hình**). AC-source =
> - `wiki/qa/features/ADM/_src/A002.md` (= `tailieu/…/dac-ta/ADM/ADM - 002 - Kỳ thanh toán - thanhnt - 12-12-2026.md`, v1.1, 718 dòng, `Status: Chờ dev`, Dev chưa giao; đọc ngày **12/12/2026**; trích `A002:<dòng>`): Luồng chính `:84-228`, Luồng phụ 01–05 `:250-307`, **18 Ngoại lệ** `:315-332`, **18 Quy tắc** `:342-376`, trạng thái §7 `:384-389`, 10A–10H `:482-576`, **9 toast TB-01…09** `:546-554`, **53 tiêu chí nghiệm thu** mục 11 `:586-661`, Ngoài phạm vi mục 12 `:665-674`. Mục 8D / 9 = N/A (spec thuần nghiệp vụ) → **không có contract API, mã lỗi kỹ thuật chưa chốt** (CH-CHUNG-002).
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-ADM-002.md` — nguồn §1, Quy tắc §2.1 (QT01…QT18), Ngoại lệ + toast §2.2, **mã AC01…AC53** §2.3 (mã do QA gán theo thứ tự mục 11 — spec không đánh số), vế không AC §2.4, flag / lane §3, Đ-01…Đ-25 §4, ảnh hưởng chéo §4.3, môi trường + K0–K8 + R0–R7 §5, black-box vs cần Dev §6, hồi quy R1–R9 §7, Q-01…Q-24 §8, GA-01…GA-13 §9, RK-01…RK-10 §10. Plan này **không chép lại**, chỉ trỏ (`INTAKE §n`).
> - Tài liệu đã đọc (chỉ phần intake dẫn): `docs/01, 02, 04, 05, 07, 08` · `Nguồn/` Trả lời câu hỏi Kỳ thanh toán, Phiếu hỏi dev ADM-002, Kiểm chứng Gopany Admin, Reverse Gói dịch vụ (ADM-001, chỉ ngữ cảnh) · prototype HTML `_src/prototype-ADM-002.html` + 5 ảnh `_src/anh/*.jpg`. **Không có** file thiết kế → kiểm **chữ + hành vi**, không assert màu / khoảng cách / bố cục (GA-12).
>
> **Cách test:** đặc tả trong `tailieu/` là bản hiện hành duy nhất; v1.1 có thể đổi khi dev trả lời CH-ADM-013/014/015 → rà lại plan + case trước khi chạy. Trục truy vết = **Quy tắc QT01…QT18** + **Ngoại lệ NL01…NL18** + **AC01…AC53**. Quy tắc không có AC riêng (**QT03, QT07**) và các vế không AC (INTAKE §1.1, §2.4) → **nhóm A**, Trace "Quy tắc nn", Expected khẳng định đúng chữ spec. Nhóm B chỉ cho phần phụ thuộc Q chưa chốt hoặc chỉ đo được.
>
> **Chuỗi UI:** assert **nguyên văn trong dấu "…"** của spec (lỗi tại chỗ `A002:206-221`, toast `A002:546-554`, hộp thoại `A002:131`, `:176`, tooltip `:197`, ghi chú `:528`…). PC-SP-01: thao tác thành công **KHÔNG có toast** (bản dev Gói dịch vụ còn toast → không làm theo).
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa` / `status.qa`, **KHÔNG tick FEAT §4.4**.

## 0. Quyết định của Hồng (12/12/2026, sau Phase 1) — áp dụng cho plan + Phase 3

1. **Gate high-risk → shift-left Phase 2–3**, không thu hẹp phạm vi. Case phụ thuộc Q chặn **nhóm** viết **đủ bước + dữ liệu**, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ"; Q chặn **rộng** (Q-01…Q-09) → áp **GA có điều kiện** (case tính phủ, điều kiện ở cột Note), **KHÔNG `Chờ` hàng loạt**. Q gửi BA / Dev **song song**. Chưa có build → **Result `Blocked (Chờ build)` lúc chạy, không đổi Expected** (Q-01 chặn thực thi, không chặn thiết kế).
2. **Giữ 2 hard gate theo intake:** `data-integrity` (migration QT18 + RB01 / RB02 + xoá hẳn + duy nhất Tên / Số tháng + nhật ký trước / sau lưu cứng) và `security-test` (4 quyền mới kiểm ở mọi API + SSO không vai trò quản trị + hiển thị an toàn tên kỳ). `cross-service-e2e` **chỉ là flag** (không châm gate). Phần chờ ADM-001 / app khách **chặn sign-off, không chặn design**.
3. **Duyệt cả 13 GA (GA-01…GA-13)** của INTAKE §9 — áp có điều kiện (mục 1.4). Case dùng GA ghi thêm `GA-nn` ở cột Trace (sau QT / AC), Expected viết theo GA như kết quả khẳng định (nhóm A nếu vế gốc có nguồn spec).
4. **Mã AC dùng đúng AC01…AC53 của intake** (không đánh lại).
5. **Chia đợt (cả run ADM-002…005):** đợt 1 = ADM-002 + ADM-003; đợt 2 = ADM-004 + ADM-005 (dừng báo Hồng giữa đợt).

## 1. Scope

- **FEAT:** ADM-002 — danh mục **Kỳ thanh toán** của Gopany Admin (cấu hình toàn hệ thống, tối đa **12 kỳ**, mỗi **Số tháng 1–12** một kỳ): quản trị viên thêm / xem chi tiết / sửa / xoá / chuyển **Đang dùng ↔ Ngừng dùng** kỳ; danh sách có tìm / lọc / 6 kiểu sắp xếp / 3 kiểu xem / phân trang 12 kỳ; kỳ đang được ≥ 1 gói dùng thì **không xoá, không đổi Số tháng** (RB01, RB02); 4 quyền mới (Xem / Thêm / Sửa / Xoá); mọi thao tác ghi Nhật ký hoạt động; **phát hành tạo sẵn 2 kỳ Tháng (1) và Năm (12)** và gắn gói cũ theo chu kỳ (QT18); nhãn sau giá gói "/ <Tên kỳ>" (A002:7-8, :342-376, :587-661).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e (có điều kiện build ADM-001 + app khách), regression, exploratory, a11y, **security-test** (black-box, hard gate), **data-integrity** (hard gate), perf-smoke **chỉ ĐO & GHI** (không đề xuất — intake §3.1), trên **Gopany Admin web** (Chrome mới nhất desktop ≥ 1280 px; Firefox / Edge / Safari ĐO & GHI — GA-12), có **ca 2 phiên admin song song** (A / B) và **ca tài khoản theo vai trò R0–R7**. Gồm:

- **QT01…QT18** (`A002:342-376`), **NL01…NL18** (`A002:315-332`), **TB-01…TB-09** (`A002:546-554`), **AC01…AC53** (`A002:587-661`), Luồng chính bước 1–8 + Luồng phụ 01–05, 10B–10E, 10H, 10I (không thông báo đẩy), §7 state machine, §8A–8C dữ liệu. Test depth theo INTAKE §3: Happy / Edge / Error đủ + ma trận quyền + race 2 phiên + migration trên bản sao dữ liệu + tích hợp form Gói / app khách (có điều kiện build) + bảo mật black-box + exploratory + a11y + regression thủ công.
- **Vế không AC** (INTAKE §2.4): QT01 trim + giữ hoa thường · QT03 không gõ tay · QT07 mặc định Đang dùng · QT09 không có bản ghi "Không giới hạn" · QT10 dòng phụ "Hiện sau giá gói" · QT13 đếm cả Đang bán + Ngừng bán · QT14 6 kiểu sắp xếp + phân trang + chân trang + đường dẫn · QT15 "Thêm / Sửa / Xoá đều cần Xem" · QT16 đối tượng "Kỳ thanh toán #<mã>" + chỉ trường đổi · QT17 không thùng rác · 10C (Esc / × đóng, ra ngoài KHÔNG đóng, Enter, kiểm khi rời ô, ô Tên chọn sẵn khi Sửa) · Luồng phụ 02 (Sao chép link, Mở toàn trang, Đóng).
- **Hard gate `data-integrity`:** (1) **migration QT18** (`A002:376`, `:686`, `:713`): gói month → kỳ Tháng, year → kỳ Năm, không chu kỳ → để trống, **tổng gói khớp trước / sau** (kể cả Ngừng bán) — kiểm **trên bản sao dữ liệu**, không chạy trên dữ liệu thật (GA-07); (2) **RB01 / RB02**: không xoá kỳ / không đổi Số tháng khi còn gói, **kiểm lại lúc lưu** (race NL16, NL17); (3) **duy nhất Tên (QT02) / Số tháng (QT04)** kể cả khi 2 người lưu cùng lúc (AC10; CH-ADM-015 ⏳); (4) **xoá hẳn không khôi phục** (QT17) chỉ an toàn nếu chặn đúng; (5) nhật ký Trước / Sau lưu cứng, còn sau xoá (AC39–AC41). Sai = gói trỏ kỳ mồ côi / sai hạn, **không hoàn lại** → **Critical (data-integrity)**.
- **Hard gate `security-test`:** (1) ma trận **4 quyền × tổ hợp** (R0–R7): ẩn nút + mở thẳng đường dẫn + thao tác kế tiếp bị chặn; (2) **thu hồi quyền giữa chừng** (NL13, AC38; thu hồi Xem — GA-05); (3) **tài khoản SSO không vai trò quản trị** không xem / sửa được (AC42); (4) **kiểm quyền "ở mọi API"** — UI-only nếu Dev chưa cấp contract (GA-06; không assert mã HTTP); (5) **hiển thị an toàn** (GA-11): tên / mô tả có ký tự đặc biệt hoặc thẻ markup (mô tả **bằng lời**) hiển thị như chữ thường ở danh sách, chi tiết, nhật ký, form Gói, nhãn giá app khách — vi phạm = **Critical bảo mật**.
- **Flag `cross-service-e2e` (chỉ flag):** AC05, AC23, AC24, AC26, AC50 xuyên Admin → form Gói (ADM-001) → app khách `/plan` — **có điều kiện build** (Q-01, Q-09). Hồng có thể nâng thành gate nếu coi "đổi Tên kỳ → nhãn giá app khách ngay" là nghiệm thu chính.
- **Hồi quy** R1–R9 (INTAKE §7), **exploratory + a11y** (P9), perf-smoke ĐO & GHI (GA-12).

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — API kỳ (đường dẫn, DTO, 422 / 409 / 404), ràng buộc UNIQUE / collation DB, tính "Số gói đang dùng", script migration, ghi log lỗi hệ thống (log kỹ thuật NL02 / NL12 — Đ-15, black-box không kiểm). QA **không lặp lại**; chỉ kiểm hệ quả quan sát được (UI, nhật ký trên UI, form Gói, app khách, bản sao dữ liệu).
- **Mục 12 của spec (`A002:665-674`):** đổi form Gói dịch vụ (ô Chu kỳ → ô Kỳ thanh toán, nhãn giá, lọc gói theo kỳ — thuộc **ADM-001**, chưa có spec) · app khách hiển thị gói theo kỳ mới / gia hạn theo số tháng · kỳ theo ngày / tuần / > 12 tháng · kéo thả · khôi phục kỳ đã xoá · giá riêng theo kỳ. **Nhưng** 6 AC có điểm chạm (AC05, AC20, AC23, AC24, AC26, AC50) viết theo chữ spec với precondition "form Gói đã đổi / gói gắn kỳ bằng seed" (GA-01, GA-09).
- **Nội dung bên trong ADM-001 / ADM-003 / ADM-004 / ADM-005** (INTAKE §4.3): bố cục app khách, toggle Hàng tháng / Hàng năm (Q-09), hạn điểm theo kỳ, cách tính điểm — chỉ kiểm điểm giao của ADM-002 (nhãn "/ <Tên kỳ>", khoá Số tháng khi có gói).
- **Layout / màu / khoảng cách** (chưa có file thiết kế): ĐO & GHI theo prototype.
- **Mã lỗi kỹ thuật / mã HTTP:** không assert (CH-CHUNG-002 mở — GA-06).
- **perf-smoke chuyên sâu:** không (tối đa 12 kỳ, mức dùng rất thấp); chỉ ghi thời gian mở danh sách khi tình cờ gặp (GA-12).
- **`qa-testcase-mobile` + danh sách cấm của brief §5:** không nạp.

### 1.3 Chia part cho qa-test-case-writer (Phase 3)

**9 part, 9 writer** (mỗi part một file `wiki/qa/test-cases/_parts-ADM-002/ADM-002-P<n>.md`, sau đó orchestrator gộp vào `wiki/qa/test-cases/ADM-002.md`, đánh số liên tục + `ID-MAP.md`). **Chênh lệch so với đề xuất 8 part của INTAKE §11.1:** tách P6 "Quyền + Nhật ký + toast" (ước 50–60) thành **P6 Quyền** và **P7 Nhật ký + toast**, đẩy Tích hợp thành P8 và Xuyên nhóm thành P9 để **mọi part ≤ ~55 case**; mỗi AC / Quy tắc vẫn đúng 1 part chủ. Ước tổng **≈ 380–440 case** (điểm giữa ≈ 410; intake ước 340–400 cho 8 part, nâng nhẹ do thêm vế 10C / LP02 / state / ma trận quyền).

**Dải ID `[KYTT_NNN]` (mỗi part 70 số, cách nhau, KHÔNG chồng; trống dư để thêm case — vượt trần ~55 → dừng báo orchestrator; ID trước gộp chỉ có nghĩa trong file part, không dùng để trỏ case của part khác):**

| Part | Tên | Dải ID part (trước gộp) | Trần | Ước |
|---|---|---|---|---|
| **P1** | Danh sách: tìm / lọc / sắp xếp / 3 kiểu xem / phân trang / URL / trống – lỗi tải – skeleton / đếm | **KYTT_001 – 070** | 58 | 45–52 |
| **P2** | Thêm kỳ — luồng chính + hành vi hộp thoại + đủ 12 kỳ + race cùng thêm | **KYTT_071 – 140** | 58 | 45–52 |
| **P3** | Validation: Tên / Số tháng / Thứ tự / Mô tả (cả Thêm và Sửa) | **KYTT_141 – 210** | 60 | 50–56 |
| **P4** | Xem chi tiết + Sửa kỳ + khoá Số tháng + race sửa | **KYTT_211 – 280** | 58 | 48–55 |
| **P5** | Xoá + hộp chặn + Chuyển sang Ngừng dùng + toast TB-06…09 | **KYTT_281 – 350** | 58 | 45–52 |
| **P6** | Quyền: ma trận R0–R7, mất quyền giữa chừng, SSO không vai trò, sidebar | **KYTT_351 – 420** | 48 | 36–42 |
| **P7** | Nhật ký hoạt động + toast chung (TB-01 / 02, không toast thành công, thông báo đẩy) | **KYTT_421 – 490** | 48 | 36–42 |
| **P8** | Tích hợp form Gói / nhãn giá / app khách + migration QT18 | **KYTT_491 – 560** | 55 | 42–50 |
| **P9** | Xuyên nhóm: bảo mật hiển thị (GA-11), a11y, regression R1–R9, exploratory, edge, trình duyệt, ĐO & GHI | **KYTT_561 – 630** | 48 | 35–42 |
| **Tổng** | | | | **≈ 380–440** |

**Quy tắc sở hữu (mỗi AC / Quy tắc / Ngoại lệ / toast có đúng MỘT part chủ — chủ = viết + tính phủ; part khác chỉ ghi Trace / "vế", không viết lại, không tham chiếu theo ID part khác):**

**AC01…AC53 → part chủ (53 / 53 ✓):**

| Part | AC chủ | Số AC |
|---|---|---|
| P1 | AC14, AC15, AC16, AC17, AC18, AC19 | 6 |
| P2 | AC01, AC02, AC03, AC04, AC10, AC51 | 6 |
| P3 | AC06, AC07, AC08, AC09, AC11, AC12, AC13, AC52, AC53 | 9 |
| P4 | AC20, AC21, AC22, AC24, AC25, AC27, AC28, AC46 | 8 |
| P5 | AC29, AC30, AC31, AC32, AC33, AC47, AC48, AC49 | 8 |
| P6 | AC34, AC35, AC36, AC37, AC38, AC42 | 6 |
| P7 | AC39, AC40, AC41, AC43, AC44, AC45 | 6 |
| P8 | AC05, AC23, AC26, AC50 | 4 |
| P9 | (không sở hữu AC — sở hữu bất biến xuyên nhóm) | 0 |

**Quy tắc QT01…QT18 → part chủ (vế do part khác: chỉ Trace):**

| QT | Part chủ | Vế do part khác (chỉ trace) |
|---|---|---|
| QT01 Tên 1–50, trim, giữ hoa thường | **P3** | P4 (Sửa Tên giữ nguyên hoa thường ở chi tiết) |
| QT02 Không trùng tên | **P3** | P4 (ô Tên khi Sửa — GA-10 do P3 viết) |
| QT03 Số tháng chọn 1–12, không gõ tay | **P3** | P2 (ô chọn mờ — AC03) |
| QT04 Không trùng Số tháng, tối đa 12 kỳ, khoá nút | **P2** | P3 (NL09 tại chỗ); P5 (xoá 1 → mở lại nút) |
| QT05 Thứ tự ≥ 1, mặc định max + 1, cùng thứ tự xếp Tên A→Z | **P3** | P2 (AC02 điền sẵn); P1 (6 kiểu sắp xếp, tie-break) |
| QT06 Mô tả ≤ 255, rỗng → "—" | **P3** | P4 (hiển thị chi tiết); P1 (Bảng / thẻ cắt "…") |
| QT07 Mặc định Đang dùng | **P2** | — |
| QT08 Form Gói chỉ liệt kê kỳ Đang dùng; gói giữ kỳ Ngừng dùng "(Ngừng dùng)" | **P8** | P4 (AC26 trigger → P8 chủ), P5 (chuyển Ngừng dùng) |
| QT09 Để trống = không giới hạn; không có bản ghi "Không giới hạn" | **P8** | — |
| QT10 Nhãn "/ <Tên kỳ>" + dòng phụ "Hiện sau giá gói" | **P8** | P2 (dòng phụ nằm trong hộp thoại — P8 viết cả hai) |
| QT11 Gói trỏ kỳ, đổi Tên → nhãn đổi ngay | **P8** | P4 (Sửa Tên thấy ngay trên màn) |
| QT12 Kỳ có gói: 🚫 xoá, 🔒 Số tháng; Tên / Trạng thái / Thứ tự / Mô tả vẫn sửa | **P4** (vế khoá Số tháng + sửa trường khác) | **P5** (vế chặn xoá AC30, AC32, AC33) |
| QT13 Số gói đếm cả Đang bán + Ngừng bán | **P4** | P1 ("<n> gói đang dùng" ở thẻ / Bảng); P5 (N trong hộp chặn) |
| QT14 Tìm / lọc / 6 sắp xếp / 3 kiểu xem / phân trang / đường dẫn | **P1** | — |
| QT15 4 quyền; Thêm / Sửa / Xoá cần thêm Xem; kiểm quyền mọi API | **P6** | P5 (nút Chuyển / Xoá theo quyền — chỉ trace) |
| QT16 Nhật ký Thay đổi dữ liệu | **P7** | P4 (AC27 không đổi → không dòng mới — P4 chủ AC27), P5 (AC31 nhật ký chuyển Ngừng dùng) |
| QT17 Xoá hẳn, không thùng rác | **P5** | — |
| QT18 Dữ liệu ban đầu (2 kỳ + gắn gói theo chu kỳ) | **P8** | — |

**Ngoại lệ NL01…NL18 + toast TB-01…09 → part chủ (toast chủ = part chứa kịch bản kích hoạt; P7 giữ phần chung — 8 giây, tối đa 5, mức Lỗi, mẫu "[Vấn đề]. Vui lòng [hành động].", đóng tay):**

| NL | Part chủ | Vế part khác | Toast |
|---|---|---|---|
| NL01 thiếu quyền Xem | **P6** | — | — |
| NL02 lỗi tải danh sách | **P1** (AC19) | — | — |
| NL03 đủ 12 kỳ | **P2** | P5 (xoá 1 → nút mở lại) | — |
| NL04 Huỷ / Esc / × / ra ngoài | **P2** (hộp thoại Thêm) | P4 (hộp Sửa), P5 (hộp xác nhận xoá / hộp chặn — Q-16) | — |
| NL05 mất kết nối | **P7** (thêm, sửa — TB-01, AC44) | P5 (xoá — TB-08, AC47) | TB-01 → **P7** |
| NL06, NL07, NL08, NL10, NL11 | **P3** | P4 (chế độ Sửa — bước 2d4a, P3 viết) | — |
| NL09 Số tháng vừa bị dùng | **P2** (AC10 race) | P3 (không viết lại) | — |
| NL12 lỗi hệ thống | **P7** (thêm, sửa — TB-02, AC45) | P5 (xoá TB-08 AC47; chuyển TB-09 AC48) | TB-02 → **P7** |
| NL13 mất quyền giữa chừng | **P6** (AC38) | — | TB-03 → **P6** |
| NL14 xoá kỳ có gói | **P5** | — | — |
| NL15 kỳ không còn tồn tại | **P4** (chi tiết AC22; sửa AC28) | P5 (xoá — AC49) | TB-05 → **P4**; TB-07 → **P5** |
| NL16 đổi Số tháng lúc vừa có gói | **P4** (AC46) | — | TB-04 → **P4** |
| NL17 kỳ vừa có gói lúc hộp xoá mở | **P5** (AC33) | — | TB-06 → **P5** |
| NL18 tìm / lọc không ra | **P1** (AC18) | — | — |
| (không NL) TB-08 / TB-09 | **P5** (AC47, AC48) | P7 (chữ / mức chung) | TB-08, TB-09 → **P5** |

**Phần khác của spec → part chủ:** Luồng chính bước 1–2 (vào màn, đếm) **P1**; bước 3–8 **P2**; 2a trống **P1**; Luồng phụ 01 **P1**; LP02 (chi tiết, Sao chép link, Mở toàn trang) + LP03 (Sửa) **P4**; LP04 (Xoá) + LP05 (Chuyển Ngừng dùng) **P5**; §7 state machine: Đang dùng ↔ Ngừng dùng qua Sửa **P4**, qua hộp chặn **P5**; 8A ngày tạo / cập nhật (`hh:mm dd/mm/yyyy`, GMT+7) **P4**; 8B bộ giá trị Sắp xếp / Trạng thái **P1**; 8C người thực hiện lưu email + giữ sau xoá **P7**; 10A (vị trí sidebar "ngay dưới Gói dịch vụ") **P6**; 10B **P1**; 10C **P2** (hộp Sửa dùng chung: ô Tên chọn sẵn, nút **Lưu kỳ** — **P4**); 10D tình huống **P7** (toast) / **P1** (lỗi tải, trống); 10E **P6**; **10H** "điều không được làm": gõ tay → P3, đổi Số tháng → P4, "Không giới hạn" / chép tên / nhãn → P8, toast thành công → P7, thùng rác → P5; 10I (không thông báo đẩy) **P7**; §15 hiệu năng + §13 phụ thuộc + §16 triển khai **P9**; ghi chú Đ-16 (kiểu xem lưu ở trình duyệt, không theo tài khoản) **P1**.

**Part chịu hard gate / flag · dữ liệu · Q-GA liên quan:**

| Part | Gate / flag chịu | Dữ liệu chính (mục 3.2) | Q / GA liên quan |
|---|---|---|---|
| **P1** | `regression-scope`, `flaky-risk` (debounce 300 ms) | K0, K1, K3, K4, K5, K6 | Q-11 / Q-13 / Q-14 / Q-22 → GA-11, GA-12; Đ-05, Đ-07, Đ-09, Đ-16, Đ-18 |
| **P2** | **`data-integrity`** (duy nhất Số tháng, 12 kỳ), `flaky-risk` (AC10 race, AC51 nhấp đúp) | K0, K3, K4, K5; phiên P2 | Q-02 → GA-02 (bất biến AC10), Q-04 → GA-04, Q-12 / Q-16 → GA-11, Q-01 → GA-01, Q-06 → GA-06 |
| **P3** | **`data-integrity`** (duy nhất Tên), `security-test` (ký tự đặc biệt — chỉ nhập, hiển thị an toàn xem P9) | K0, K4, K6 | Q-03 → **GA-03**, Q-04 / Q-18 → **GA-04**, Q-19 → **GA-10**, Q-10 → GA-11; Đ-01, Đ-08, Đ-10 |
| **P4** | **`data-integrity`** (RB02, race AC46 / AC28), `flaky-risk` | K1, K2, K7; phiên P2 | Q-02 → GA-02 (cùng sửa → ĐO & GHI), Q-15 / Q-21 / Q-23 / Q-24 → GA-11, Q-19 → GA-10, Q-01 → GA-01, Q-09 → GA-09 (AC24 / chú thích) |
| **P5** | **`data-integrity`** (RB01, xoá hẳn, AC33 race), `flaky-risk` | K1, K2, K3, K7; phiên P2 | Q-08 → **GA-08**, Q-16 / Q-23 → GA-11, Q-06 → GA-06 (RB01 qua API), Q-01 → GA-01; Đ-02, Đ-03, Đ-04 |
| **P6** | **`security-test`** (lõi) | R0–R7, phiên đổi quyền | Q-05 → **GA-05**, Q-06 → **GA-06**, Q-20 → GA-11, Q-01 → GA-01; Đ-13 |
| **P7** | **`data-integrity`** (nhật ký Trước / Sau lưu cứng), `security-test` (từ chối không ghi dòng Thay đổi dữ liệu) | K0, K7, R5, R3, phiên P2 | Q-17 → GA-11, Q-08 → GA-08 (mất kết nối TB-01 vs TB-08 — Đ-03), Q-06 → GA-06; Đ-14, Đ-15 |
| **P8** | **`data-integrity`** (**migration** lõi), `cross-service-e2e` (flag), `regression-scope` | K8 (bản sao), K1, K2, form Gói đã đổi, app khách | Q-07 → **GA-07**, Q-09 → **GA-09**, Q-01 → **GA-01**, GA-11 (nhãn giá an toàn); ảnh hưởng chéo INTAKE §4.3 (ADM-001 / 003 / 004) |
| **P9** | **`security-test`** (hiển thị an toàn), `regression-scope`, `flaky-risk` | mọi K; R0–R7 | **GA-11**, **GA-12**, GA-02 (cùng sửa), GA-13, Q-20, Q-21, Q-22; RK-05, RK-08 |

### 1.4 Giả định minh bạch GA-01…GA-13 (Hồng duyệt 12/12/2026 — áp có điều kiện)

Nội dung đầy đủ: `INTAKE-ADM-002 §9`. Tóm tắt điều kiện áp + nhóm case bị ảnh hưởng nếu BA / Dev trả lời khác (rà lại **trước** sign-off):

| GA | Giả định (tóm) | Part bị ảnh hưởng |
|---|---|---|
| GA-01 (Q-01) | Thiết kế theo spec + prototype; thực thi `Blocked (Chờ build)`; case phụ thuộc form Gói / app khách ghi Precondition "form Gói đã đổi; gói gắn kỳ bằng seed" | tất cả, nhất là P2, P4, P5, P8 |
| GA-02 (Q-02) | Cùng sửa một kỳ = last-write-wins, ĐO & GHI; **bất biến assert:** không 2 kỳ cùng Số tháng / Tên (QT02), không đổi Số tháng khi có gói, nhật ký đủ dòng cho thao tác thành công | P2, P4, P9 |
| GA-03 (Q-03) | Đếm theo ký tự nhìn thấy; biên 49 / 50 / 51, 254 / 255 / 256 dùng chữ / số / dấu tiếng Việt dựng sẵn; emoji / tổ hợp / xuống dòng ĐO & GHI; AC52 assert "lưu được + hiển thị đúng", **không assert "6 ký tự"** (Đ-01) | P3 |
| GA-04 (Q-04, Q-18) | Theo chữ QT02: trim đầu cuối + không phân biệt hoa thường; "Quy" ≠ "Quý"; khoảng trắng giữa chữ giữ nguyên; "khoảng trắng" = dấu cách thường; ca dấu / Unicode ĐO & GHI | P2, P3 |
| GA-05 (Q-05) | Tester **tự tạo vai trò test** (R0–R6), không dựa gán mặc định; thu hồi quyền Xem: assert "thao tác kế tiếp bị chặn, không lộ dữ liệu", hiển thị ĐO & GHI | P6 |
| GA-06 (Q-06) | Kiểm quyền / RB01 / RB02 qua API **chỉ khi Dev cấp contract**; assert "bị từ chối, dữ liệu không đổi, không dòng Thay đổi dữ liệu mới"; qua UI assert TB-03; **không assert mã HTTP / mã lỗi** | P2, P5, P6, P7 |
| GA-07 (Q-07) | Migration trên **bản sao dữ liệu** (K8); AC50 assert đủ; rollback / chạy lại (idempotent) = `Chờ Q-07`, không tính phủ | P8 |
| GA-08 (Q-08) | Nhánh thiếu của Chuyển Ngừng dùng: mất quyền Sửa → TB-03 + đóng hộp chặn; kỳ đã xoá → TB-07 + tải lại; mất kết nối → TB-09; số gói về 0 giữa chừng → vẫn chuyển được (ĐO & GHI); ghi `[giả định GA-08]`, nhóm B, không tính phủ | P5, P7 |
| GA-09 (Q-09) | AC23 chỉ kiểm **nhãn "/ <Tên kỳ>" đúng chữ, đổi ngay** ở form Gói / danh sách gói / app khách (nếu có build); không kiểm toggle Hàng tháng / Hàng năm, kỳ ngoài Tháng / Năm, gia hạn | P8, P4 |
| GA-10 (Q-19) | Sửa Tên: so trùng **loại trừ chính kỳ đang sửa**; ô Số tháng cho chọn lại số của chính kỳ | P3 |
| GA-11 (Q-10…Q-17, Q-20, Q-21, Q-23, Q-24 + bất biến an toàn hiển thị) | Chỉ assert phần có chữ / số trong spec; phần mơ hồ ĐO & GHI. **Bất biến:** tên / mô tả có ký tự đặc biệt / thẻ markup (mô tả bằng lời) hiển thị **nguyên văn như chữ thường, không thực thi, không vỡ bố cục** ở danh sách, chi tiết, nhật ký, form Gói, nhãn giá app khách — vi phạm = **Critical bảo mật**; nội dung lưu y như nhập | P1–P9 (chủ: P9) |
| GA-12 (Q-22, hiệu năng, a11y, trình duyệt) | Chrome mới nhất desktop ≥ 1280 px là chuẩn assert; trình duyệt khác / zoom ĐO & GHI; a11y vi phạm = finding **Usability**, **không chặn sign-off** tới khi Q-22 chốt; hiệu năng ĐO & GHI | P9 |
| GA-13 | Regression **thủ công**; đánh dấu `Automation candidate`; không viết code automation | P9, mọi part (Note) |

**GA mới phát sinh ở Phase 3:** mã tạm `GA-P<n>-nn`; Q mới mã tạm `Q-P<n>-nn` → Hồng duyệt khi gộp, đánh số chính thức tiếp từ **GA-14 / Q-25**.

### 1.5 Kỹ thuật thiết kế theo part (hướng dẫn writer — không phải test case)

- **P1:** state / data K0–K6; **6 kiểu sắp xếp** (8B `A002:441-450`) × 3 kiểu xem; tie-break cùng Thứ tự → Tên A→Z (K4); pairwise {tìm × lọc Trạng thái × sắp xếp × kiểu xem}; tìm "quy" → "Quý" (không dấu), debounce 300 ms (không assert theo mili giây — chỉ "sau khi dừng gõ"); chip + **Xoá tất cả**; đường dẫn mở lại giữ tìm / lọc / sắp xếp; kiểu xem lưu trình duyệt; **phân trang 12 / trang** + chân trang "1–n / N kỳ thanh toán" (Đ-09, Q-14 ĐO & GHI phần mơ hồ); cột Bảng 7 cột + thẻ Lưới + dòng Danh sách (10B); skeleton; trạng thái trống 2a; lỗi tải + **Thử lại** (cần giả lập — Q-01).
- **P2:** luồng chính bước 3–8 (hộp thoại mặc định, **Thứ tự điền sẵn max + 1**, Trạng thái mặc định Đang dùng, thêm thành công → kỳ hiện đúng vị trí theo sắp xếp, đếm +1, bảng chi tiết mở); thêm với Ngừng dùng ngay; đủ **11 / 12** kỳ (nút khoá + tooltip "Đã đủ 12 kỳ, mỗi số tháng một kỳ."), Số tháng đã dùng mờ kèm tên kỳ; **10C**: thứ tự ô, con trỏ ở ô Tên, ghi chú đầu hộp thoại nguyên văn, gợi ý "VD: Tháng, Quý, Năm", bộ đếm, Esc / × đóng, **ra ngoài KHÔNG đóng**, Enter = nút chính, kiểm khi rời ô, **khoá nút khi gửi (AC51)**; **race AC10** 2 phiên (P2, dữ liệu dùng 1 lần); không toast thành công chỉ **tham chiếu** (chủ P7).
- **P3:** **decision table + boundary** từng ô: Tên {rỗng, chỉ khoảng trắng, 1, 49, 50, 51 (gõ → dừng 50, dán → báo), trim đầu cuối, trùng khác hoa thường, trùng có khoảng trắng đầu cuối, "Quy" vs "Quý" (GA-04), ký tự đặc biệt / emoji (GA-03)}; Số tháng {chưa chọn, 1–12, không gõ tay (QT03)}; Thứ tự {0, −1, 1.5, trống, 1, số lớn (Q-10 ĐO & GHI), trùng thứ tự được}; Mô tả {rỗng → "—", 254 / 255 / 256, nhiều dòng}; **chế độ Sửa** (cùng lỗi, ô Tên chọn sẵn — GA-10 loại trừ chính nó); AC52 "Quý ⭐" (GA-03); AC53; kiểm khi rời ô vs khi bấm nút chính; lỗi tại chỗ **mất khi gõ lại**.
- **P4:** bảng chi tiết (tiêu đề, "Kỳ #<mã> · <số tháng> tháng", Thông tin kỳ 6 dòng, Gói đang dùng kỳ này, nút Sao chép link / Mở toàn trang / Đóng, **Xoá**, **Sửa kỳ**), AC20 (K1 Tháng 5 gói, bấm dòng mở chi tiết gói — cần ADM-001); trang chi tiết riêng + breadcrumb + **Về danh sách**; link kỳ đã xoá (AC22); **sửa từng trường** (K7 chưa gói: đổi Số tháng 3 → 4 AC25; K1 có gói: khoá + chú thích AC24); đổi Tên / Trạng thái / Thứ tự / Mô tả khi có gói; hint "Gói đang dùng kỳ này giữ nguyên…" khi chọn Ngừng dùng; **Lưu kỳ không đổi (AC27)**; state-transition Đang dùng ↔ Ngừng dùng; **race** AC28 (P2 xoá khi P1 đang sửa), AC46 (gắn gói lúc đổi Số tháng — cần seed / form Gói); Ngày giờ `hh:mm dd/mm/yyyy` giờ VN, "Cập nhật lần cuối" đổi mỗi lần lưu có thay đổi.
- **P5:** hộp xác nhận xoá `Xoá kỳ thanh toán "<Tên>"?` + "Kỳ đã xoá không khôi phục được." × Huỷ / Esc / × / ra ngoài (NL04, Q-16); xoá K7 → mất khỏi danh sách, mở lại link → "không tồn tại" (AC29), **không thùng rác** (QT17); hộp chặn "Không xoá được kỳ "<Tên>"" N gói (AC30), nút theo **Trạng thái × quyền** (kỳ Đang dùng + Sửa → có **Chuyển sang Ngừng dùng**; kỳ Ngừng dùng có gói → chỉ **Đóng** AC32; không quyền Sửa → chỉ Đóng — trace P6); AC31 chuyển → nhật ký (trace); **race** AC33 (TB-06), AC49 (TB-07); lỗi hệ thống AC47 (TB-08), AC48 (TB-09) (cần giả lập); nhánh thiếu GA-08 (nhóm B); xoá 1 trong 12 → nút Thêm mở lại.
- **P6:** **decision table 4 quyền {Xem, Thêm, Sửa, Xoá} × {mục sidebar, mở thẳng đường dẫn, nút + Thêm kỳ, Sửa kỳ, Chuyển sang Ngừng dùng, Xoá}** trên R0–R6; QT15 "Thêm / Sửa / Xoá cần thêm Xem" (R6); AC34 (ẩn mục + "Không có quyền truy cập"), AC35–AC37, AC38 (gỡ quyền khi hộp Sửa mở → Lưu → TB-03, hộp đóng, nút ẩn); gỡ Thêm / Xoá khi hộp mở (NL13 vế); **thu hồi Xem** (GA-05); AC42 SSO không vai trò quản trị (R0); đổi vai trò → hiệu lực ở thao tác kế tiếp (R7); mục sidebar nằm dưới Gói dịch vụ (10A); API: **chỉ khi Dev cấp contract** (`Blocked` nếu chưa — không bịa endpoint).
- **P7:** Nhật ký **loại *Thay đổi dữ liệu*** cho thêm / sửa / xoá / chuyển Ngừng dùng: hành động ("Tạo / Sửa / Xoá Kỳ thanh toán"), người (email lúc ghi), thời gian, đối tượng "Kỳ thanh toán #<mã>", bảng **Trường · Trước · Sau** (tạo: Sau đủ 5 trường; sửa: chỉ trường đổi — AC40 đúng 2 dòng; xoá: Trước đủ 5 trường, còn sau xoá AC41); thao tác lỗi / từ chối / không đổi → **không dòng Thay đổi dữ liệu** (GA-06); dòng *Yêu cầu ghi* (Q-17 ĐO & GHI); toast chung: TB-01 (AC44, ngắt mạng, thêm + sửa), TB-02 (AC45, lỗi hệ thống, thêm + sửa — cần giả lập), chữ / mức Lỗi / **8 giây** / dữ liệu hộp thoại giữ nguyên, tối đa 5 toast (prototype `:207`), **AC43 không toast** khi thêm / sửa / xoá / chuyển Ngừng dùng thành công; 10I không thông báo đẩy.
- **P8:** **form Gói đã đổi** (ADM-001 — Precondition): ô Kỳ chỉ liệt kê kỳ **Đang dùng** theo thứ tự (AC05, QT08), kỳ Ngừng dùng không hiện; gói đang gắn kỳ nay Ngừng dùng giữ kỳ + sửa gói hiện "<Tên> (Ngừng dùng)" và chỉ đổi sang kỳ Đang dùng (AC26); để trống = không giới hạn, **không có bản ghi "Không giới hạn"** (QT09); nhãn "168.000 đ / Theo quý" (QT10 nguyên chữ Tên kỳ, không viết thường hoá, gói không kỳ không nhãn), đổi Tên → nhãn mọi gói đổi ngay kể cả app khách (AC23, QT11, GA-09 — chỉ nhãn); **dòng phụ "Hiện sau giá gói: 168.000 đ / <Tên>"** cập nhật khi gõ ở hộp thoại; **migration K8 trên bản sao** (AC50, QT18): Tháng (1, Thứ tự 1, Đang dùng) + Năm (12, Thứ tự 2, Đang dùng), month → Tháng, year → Năm, null → trống, **tổng khớp** gồm Ngừng bán / ẩn; Mô tả 2 kỳ có sẵn (Q-07); rollback + idempotent `Chờ Q-07`; app khách `/plan` đọc nhãn (nếu có build).
- **P9:** **bảo mật hiển thị (GA-11, hard gate)** ma trận {Tên, Mô tả} × {danh sách (3 kiểu), chi tiết, nhật ký, hộp thoại Sửa, form Gói, nhãn giá app khách} × {chuỗi có thẻ markup mô tả bằng lời, dấu nháy, ký tự điều khiển, chuỗi rất dài, nhiều dòng}; **a11y** (GA-12: focus vào / trả về hộp thoại, Esc, nhãn ô + lỗi gắn ô không chỉ viền đỏ, chấm Đang dùng / Ngừng dùng có chữ, nút khoá có tooltip đọc bằng bàn phím, ô Số tháng mờ đọc "đã có kỳ …", toast đọc được, thao tác bằng bàn phím, tương phản); **regression R1–R9** (INTAKE §7); **exploratory charter** X1 cùng sửa một kỳ 2 phiên (GA-02) · X2 cùng xoá · X3 xoá-trong-lúc-gắn-gói / đổi Số tháng-lúc-gắn-gói (tổng hợp P4 / P5) · X4 phiên SSO hết hạn khi lưu (Q-20) · X5 back / forward / F5 khi hộp thoại mở · X6 nhiều tab · X7 dán nội dung dài / nhiều dòng / ký tự lạ · X8 Enter lặp · X9 zoom 125–150 % · X10 đổi vai trò khi đang mở màn · X11 đổi tài khoản cùng trình duyệt giữ kiểu xem (Đ-16) · X12 múi giờ máy khác UTC+7 (Q-21); **trình duyệt Firefox / Edge / Safari ĐO & GHI** (GA-12); **PS** ĐO & GHI thời gian mở danh sách / chi tiết / skeleton (không assert ngưỡng).

## 2. Test types áp dụng

Intake: `lane = high-risk`; flag `data-integrity` (**hard gate**), `security-test` (**hard gate**), `regression-scope`, `cross-service-e2e` (flag), `flaky-risk`; không `multi-tenant-isolation` (cấu hình toàn hệ thống, `A002:644`), không `no-ac-source`. `testDepth` = Happy / Edge / Error đủ QT01…QT18 + NL01…NL18 + AC01…AC53 + vế không AC + ma trận quyền + race 2 phiên + migration + tích hợp (có điều kiện build) + bảo mật + exploratory + a11y + regression (INTAKE §3).

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | Mỗi AC ≥ 1 case **không `Chờ` toàn phần**; AC01…AC53 ở P1–P8 (mục 1.3); Quy tắc không AC (QT03, QT07) + vế không AC Trace "Quy tắc nn" nhóm A; case dùng GA ghi điều kiện ở Note |
| System / E2E | ✅ | **System:** state-transition kỳ {Đang dùng ↔ Ngừng dùng → xoá} × Số gói {0, ≥ 1} × quyền (P4 / P5 / P6); boundary Tên 0 / 1 / 49 / 50 / 51, Mô tả 254 / 255 / 256, Thứ tự 0 / 1 / lớn, kỳ 11 / 12, gói 0 / 1 / N (P2 / P3 / P5); decision table quyền (P6); pairwise tìm × lọc × sắp xếp × kiểu xem (P1); **race 2 phiên** (P2 / P4 / P5). **E2E (flag, có điều kiện build):** Admin kỳ → form Gói → app khách (AC05, AC23, AC24, AC26, AC50 — P8). **Không** Playwright chạy (automation chưa cấu hình) |
| Security (black-box) | ✅ | **Hard gate** `security-test`: ma trận quyền R0–R7 + thu hồi giữa chừng + SSO không vai trò (P6); nhật ký từ chối không ghi (P7); hiển thị an toàn GA-11 (P9); API theo contract **chỉ khi Dev cấp** |
| Data-integrity | ✅ | **Hard gate** `data-integrity`: migration QT18 (P8), RB01 / RB02 + race (P4 / P5), duy nhất Tên / Số tháng (P2 / P3), xoá hẳn (P5), nhật ký Trước / Sau (P7) |
| Regression | ✅ | `regression-scope`: R1–R9 ở P9 (form Gói ADM-001, danh sách gói, app khách, vai trò quản trị, nhật ký, sidebar, đăng nhập SSO, thanh toán / kích hoạt gói ADM-004, quy ước toast); thủ công (GA-13) |
| Exploratory | ✅ | high-risk + `flaky-risk`: charter X1…X12 (P9, mục 1.5) |
| Accessibility (a11y) | ✅ | UI web mới: kiểm tay + bàn phím + đọc màn hình (axe nếu có — **chưa cấu hình**); finding Usability, **không chặn sign-off** tới khi Q-22 chốt (GA-12) |
| Perf-smoke | ☐ (ĐO & GHI) | **Không đề xuất** (tối đa 12 kỳ, mức dùng rất thấp `A002:698-705`); chỉ ghi thời gian khi tình cờ gặp, không Fail theo ngưỡng (GA-12) |
| API (REST-assured / Karate) | ☐ (có điều kiện) | **Chỉ khi** Dev cấp contract API kỳ (CH-ADM-013 / 014 ⏳, Q-06): kiểm quyền "ở mọi API", bypass RB01 / RB02, race UNIQUE. **Không** bịa endpoint |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env:** `admin.gopany.test` (Gopany Admin, bản dev / test). **Chưa có màn Kỳ thanh toán** (`Status: Chờ dev`, Dev chưa giao, Sprint chưa xếp — `A002:26-30`); bản dev hiện chỉ có Gói dịch vụ cũ → **thiết kế trên spec + prototype; thực thi `Blocked (Chờ build)`** (Q-01, GA-01). Khi có build cần: màn Kỳ thanh toán + **form Gói đã đổi sang ô Kỳ (ADM-001)** + app khách `app.gopany.com/plan` đọc nhãn mới (cho P8). Môi trường chạy chính: staging / test của Admin; không chạy migration trên dữ liệu thật.
- **Trình duyệt:** Chrome mới nhất desktop ≥ 1280 px (assert); Firefox / Edge / Safari ĐO & GHI (GA-12). **Hai phiên admin song song** (A / B — hai hồ sơ / trình duyệt khác nhau) cho race: AC10, AC28, AC33, AC46, cùng sửa (GA-02).
- **Giả lập lỗi:** ngắt mạng (DevTools offline) cho TB-01 / mất kết nối; **lỗi hệ thống (TB-02, TB-08, TB-09, NL02)** cần Dev cấp cơ chế (mock / fault-injection) — công tắc `sim()` của prototype chỉ để duyệt luồng, không dùng làm bằng chứng.
- **Prototype:** `_src/prototype-ADM-002.html` + 5 ảnh `_src/anh/01…05-*.jpg` — dùng đối chiếu chữ / hành vi; không có file thiết kế.

### 3.2 Chiến lược dữ liệu test (INTAKE §5)

Ca tạo / xoá / race / migration / mất quyền **tiêu dữ liệu** → mỗi case ghi rõ dữ liệu **dùng 1 lần** + cách **seed / reset** trong Precondition (cần cơ chế seed — Q-01).

| Mã | Dữ liệu kỳ | Dùng cho (part) |
|---|---|---|
| K0 | Sau phát hành: đúng 2 kỳ Tháng (1, thứ tự 1) + Năm (12, thứ tự 2), Đang dùng | P1, P2, P3, P7, P8 (AC50 gốc), AC03 |
| K1 | Tháng gắn **5 gói** (cả Đang bán + Ngừng bán), Năm gắn 3, Quý 0 gói, Nửa năm Ngừng dùng 0 gói (đúng ví dụ `A002:49-54`) | P1, P4, P5, P8 (AC20, AC24, AC26, AC30–AC33, QT13) |
| K2 | Kỳ **Ngừng dùng có gói** | P5 (AC32), P8 (AC26 chiều ngược) |
| K3 | **11 kỳ** (còn 1 số tháng trống) và **12 kỳ** | P2 (AC04), P5 (xoá 1 → mở lại) |
| K4 | Thứ tự **1, 2, 2, 7** (+ "Quý" và "Nửa năm" cùng thứ tự 2) | P1, P2 (AC02), P3 (AC12) |
| K5 | **Danh sách trống** (seed gỡ hết gói rồi xoá) | P1 (2a), P2 (AC02 "chưa có kỳ → 1") |
| K6 | Kỳ Tên 50 ký tự, Mô tả 255 ký tự, tên có ký tự đặc biệt / emoji (mô tả bằng lời) | P3, P9 |
| K7 | Kỳ **0 gói dùng 1 lần** cho xoá | P4 (AC25), P5 (AC29, AC49), P7 (AC41) |
| K8 | **Bản sao dữ liệu gói thật-like**: month / year / null, Đang bán / Ngừng bán (không dữ liệu thật) | P8 (AC50) |

| Mã | Vai trò / tài khoản | Dùng cho (part) |
|---|---|---|
| R0 | SSO **không có vai trò quản trị** | P6 (AC42) |
| R1 | Chỉ **Xem** | P6 (AC35–AC37) |
| R2 | Xem + **Thêm** | P6 (AC35 chiều có) |
| R3 | Xem + **Sửa** | P5 (hộp chặn có nút Chuyển), P6 (AC36 / AC38) |
| R4 | Xem + **Xoá** (không Sửa) | P5 (hộp chặn chỉ Đóng), P6 (AC37 chiều có) |
| R5 | Đủ 4 quyền | luồng đầy đủ mọi part |
| R6 | Thêm / Sửa / Xoá **không có Xem** | P6 (NL01, QT15) |
| R7 | Đổi vai trò / gỡ quyền khi phiên đang mở | P6 (AC38, NL13, GA-05) |
| P2 | Phiên thứ hai (admin B) | race: P2 (AC10), P4 (AC28, AC46), P5 (AC33), P9 (cùng sửa) |

**Seed gói gắn kỳ:** khi form Gói (ADM-001) chưa đổi → Dev seed gói gắn kỳ trực tiếp (Q-01); case ghi Precondition "gói gắn kỳ bằng seed", không đổi Expected.

### 3.3 Cô lập dữ liệu / tài khoản (không multi-tenant)

Kỳ thanh toán là **cấu hình toàn hệ thống, không chia theo doanh nghiệp** (`A002:644`) → **không** chiến lược tenant; flag `multi-tenant-isolation` **không bật**. Cô lập thay bằng `security-test`: tài khoản SSO không vai trò quản trị không xem / sửa được (AC42); mỗi tester dùng lô vai trò test riêng (GA-05); **negative bắt buộc:** R0 không vào được dù biết đường dẫn, R6 có quyền ghi nhưng không có Xem vẫn bị chặn, thu hồi quyền giữa chừng chặn thao tác kế tiếp.

### 3.4 Automation + phân công Phase 3

- **Automation: chưa cấu hình** → Phase 4 / 5 **bỏ qua**, regression thủ công (GA-13). Chỉ **đánh dấu `Automation candidate`** (cột Note): validation Tên / Mô tả / Thứ tự (P3), 6 kiểu sắp xếp + lọc + tìm (P1), ma trận quyền R0–R6 (P6), thứ tự dòng K4 (P1 / P3). Khi có stack: Playwright (`e2eWeb`) cho E2E web + a11y (axe); REST-assured / Karate chỉ khi có contract API (`apiBe` / `apiAlt`). `reportEvidence: true` → mọi run lưu screenshot / video (ca race 2 phiên + thông báo toast 8 giây quay video).
- **Flaky:** debounce 300 ms, toast tự tắt 8 giây, "Đang gửi" khoá nút, race 2 phiên → **không assert theo mili giây** (chỉ "sau khi dừng gõ / trong khi toast còn hiện"), không retry mù; dữ liệu dùng 1 lần.
- **Phase 3 — 9 writer** (P1…P9), mỗi part một file riêng trong `wiki/qa/test-cases/_parts-ADM-002/` (mục 1.3 + BRIEF). Writer **không** nạp `qa-testcase-mobile` hay case cũ có payload; case bảo mật mô tả bằng lời.

### 3.5 Phụ thuộc Dev / BA / PM phải có trước khi **chạy** (INTAKE §6)

| # | Phụ thuộc | Ai | Ảnh hưởng nếu thiếu |
|---|---|---|---|
| 1 | **Build Admin có màn Kỳ thanh toán** + **form Gói đã đổi (ADM-001)** + **app khách đọc nhãn mới** (Q-01) | Dev, PM | Mọi thực thi `Blocked (Chờ build)`; P8 + AC05 / AC20 / AC23 / AC24 / AC26 / AC46 chặn sign-off |
| 2 | **Seed / reset** kỳ + gói theo K0–K8 | Dev | Ca dùng 1 lần không chạy lặp được |
| 3 | **Gán 4 quyền mới** cho vai trò test hoặc xác nhận gán mặc định (Q-05) | Dev, BA | P6 không dựng R0–R7 |
| 4 | **Cơ chế giả lập lỗi hệ thống / mất kết nối** (TB-02, TB-08, TB-09, NL02) | Dev | AC19, AC45, AC47, AC48 `Blocked` |
| 5 | **Contract API kỳ + mã lỗi** (CH-ADM-013 / 014 ⏳, CH-CHUNG-002) (Q-06) | Dev | Tầng API của `security-test` / RB01 / RB02 `Blocked`; hard gate phủ bằng UI + vai trò test, **user chấp nhận** |
| 6 | **UNIQUE chống race + collation** (CH-ADM-015 ⏳) (Q-04) | Dev | AC10 / trùng tên có dấu chạy theo GA-04, ghi finding nếu bản dev khác |
| 7 | **Bản sao dữ liệu + script migration + cách rollback** (Q-07) | Dev, BA | P8 migration `Blocked`; rollback / idempotent `Chờ Q-07` |
| 8 | **Xem dữ liệu BE / nhật ký kỹ thuật** khi cần | Dev | Kiểm UI yếu hơn; user chấp nhận trước sign-off |
| 9 | **BA ADM-001 / ADM-003** chốt hiển thị app khách cho kỳ ngoài Tháng / Năm + mặc định ô Kỳ (Q-09) | BA | AC23 chỉ kiểm nhãn (GA-09) |
| 10 | Dev trả lời **CH-ADM-013 / 014 / 015 + CH-CHUNG-002** | Dev | Spec v1.1 có thể đổi → rà lại plan |

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa` dạng `be.done + fe.done`; spec ADM-002 **không có contract API** (8D / 9 = N/A). Entry thực tế:

1. **BE done + FE done:** Dev báo xong ADM-002 trên môi trường test (màn Kỳ thanh toán + migration QT18 đã chạy trên bản sao); ghi build / commit + "ADM-002 v1.1 12/12/2026" vào mọi run. Spec đổi → rà plan + case.
2. **Điều kiện cho phần tích hợp (P8):** form Gói dịch vụ đã đổi sang ô Kỳ (**ADM-001** build) + app khách đọc nhãn mới — hoặc user ghi nhận chạy phần chỉ kiểm điểm giao (Q-01, Q-09).
3. **Dữ liệu + vai trò:** seed / reset K0–K8, vai trò R0–R7 tạo được, **4 quyền mới đã gán** (phụ thuộc #2, #3), 2 phiên admin song song; cơ chế giả lập lỗi (phụ thuộc #4) cho đợt lỗi hệ thống — thiếu → `Blocked` đúng ca, không chặn ca khác.
4. **Bản sao dữ liệu migration (K8)** sẵn sàng (phụ thuộc #7) trước khi chạy P8 migration.
5. **Hỏi đáp song song, không chờ để viết case:** Q-01…Q-24 (ưu tiên **Q-01, Q-02, Q-03, Q-04, Q-05, Q-06, Q-07, Q-08, Q-09**) + Đ-xx gửi BA / Dev (INTAKE §8, nextAction).
6. **Theo đợt:** đợt A (danh sách, thêm, validation, chi tiết / sửa / xoá không cần form Gói) chạy ngay khi có build + seed + vai trò; đợt B (quyền, nhật ký, toast, race) khi có vai trò + giả lập; đợt C (tích hợp + migration) khi có ADM-001 / app khách + bản sao dữ liệu; ca `Chờ Q-nn` chạy khi có trả lời — **không chờ** để chạy case đã rõ.

### 4.2 Exit (sign-off)

Exit lấy theo mặc định `projectConfig.qa.exitCriteria` (config inline không khai báo riêng): **acCoverage 100 · passRateBlocking 100 · openCriticalDefects 0**.

- **AC coverage = 53/53 AC có ≥ 1 case KHÔNG `Chờ` toàn phần, đã thực thi, có evidence**; **QT coverage = 18/18 có case** (QT03, QT07 theo Quy tắc, không AC); **NL 18/18 + TB-01…TB-09 9/9** có case. Case `Chờ Q-nn` **không tính phủ**; case dùng GA tính phủ **có điều kiện**. AC nào chỉ viết được case `Chờ` → writer **báo parent** (không đẩy sang Chờ im lặng). Case `Blocked (Chờ build)` **không tính phủ**: sign-off cần build + ghi nhận rõ ràng của user nếu thiếu.
- **Hard gate `data-integrity` (Hồng giữ):** mọi case nhóm A về **migration QT18** (AC50: Tháng 1 / Thứ tự 1, Năm 12 / Thứ tự 2, Đang dùng; month → Tháng, year → Năm, Free → trống; **tổng khớp**), **RB01 / RB02** (không xoá / không đổi Số tháng khi có gói, kể cả race AC33, AC46), **duy nhất Tên / Số tháng** (AC07, AC10), **xoá hẳn** (AC29), **nhật ký Trước / Sau** (AC39–AC41) **pass**; **0 vi phạm** "gói trỏ kỳ mồ côi / sai Số tháng / mất chu kỳ sau migration / 2 kỳ cùng Số tháng". Rollback / idempotent (`Chờ Q-07`) và tầng BE chưa kiểm được → ghi "chưa kiểm" và **user chấp nhận** trước sign-off.
- **Hard gate `security-test` (Hồng giữ):** mọi case nhóm A ma trận quyền R0–R7 (AC34–AC38, AC42, NL01, NL13) + hiển thị an toàn GA-11 **pass**; **0 vi phạm** "thao tác thiếu quyền thành công / lộ dữ liệu cho R0 / R6 / tên kỳ thực thi như markup". Tầng API ("kiểm quyền ở mọi API") chưa chạy được (phụ thuộc #5) → ghi "chưa kiểm tầng API" và **user chấp nhận** trước sign-off.
- **Flag `cross-service-e2e` (không châm gate):** ca AC23 / AC05 / AC26 chạy được khi có ADM-001 + app khách; thiếu → ghi nhận, không chặn sign-off ADM-002 nếu user chấp nhận (nâng gate nếu Hồng quyết).
- **Sign-off yêu cầu qua cả 2 gate.**
- **Review (qa-reviewer) đạt ngưỡng `wiki/SCORING.md`:** total ≥ 85/100 (tiền lệ cùng cỡ 89–95), không must-fix / block, ⑤ Contradiction = 5; nếu không → `loop-back`.
- **Blocking severity pass = 100%; open critical defects = 0.** **Blocking:** P1 AC14, AC15, AC18, AC19; P2 AC01, AC03, AC04, AC10, AC51; P3 AC06, AC07, AC08, AC09, AC11, AC13; P4 AC20, AC22, AC24, AC25, AC27, AC28, AC46; P5 AC29, AC30, AC31, AC32, AC33, AC47, AC48, AC49; P6 AC34–AC38, AC42; P7 AC39, AC40, AC41, AC43, AC44, AC45; P8 AC05, AC23, AC26, AC50; P9 bất biến GA-11 + R1, R4, R5, R7. **Critical:** vi phạm data-integrity / security như nêu trên.
- **Điều kiện giả định:** P2 **GA-02 / GA-04 / GA-06**; P3 **GA-03 / GA-04 / GA-10**; P4 **GA-02 / GA-09 / GA-10 / GA-11**; P5 **GA-06 / GA-08 / GA-11**; P6 **GA-05 / GA-06 / GA-11**; P7 **GA-06 / GA-08 / GA-11**; P8 **GA-01 / GA-07 / GA-09**; P9 **GA-02 / GA-11 / GA-12 / GA-13**; P1 **GA-11 / GA-12**. BA / Dev trả lời khác → rà lại case + dữ liệu **trước** sign-off.
- **Q chặn:** **Q-01** (build) đã đáp ứng **hoặc** user ghi nhận chưa chạy được; **Q-05 / Q-06 / Q-07** (hard gate) đã đóng **hoặc** user ghi nhận rủi ro dùng GA khi sign-off; Q-02 / Q-03 / Q-04 / Q-08 / Q-09 đã đóng hoặc user ghi nhận loại (`oos`); Q-10…Q-24 đã đóng hoặc ĐO & GHI được user chấp nhận.
- **a11y / hiệu năng:** finding Usability ghi nhận, không chặn (GA-12) tới khi Q-22 chốt; thời gian ĐO & GHI, không Fail theo ngưỡng.
- **Evidence đầy đủ** cho mọi case pass: screenshot / video (race 2 phiên, toast 8 giây), ảnh nhật ký Trước / Sau, ảnh số gói trước / sau migration (bản sao K8), vai trò + tài khoản + mã K, trình duyệt + phiên bản, build.

## 5. Rủi ro / lane

- **Lane:** `high-risk` (INTAKE §3; **5 flag ≥ 4** → high-risk không phụ thuộc hard gate; **2 hard gate — Hồng giữ** 12/12/2026 → tiếp Phase 2–3 shift-left).
- **Flags:** `data-integrity` (**hard gate**), `security-test` (**hard gate**), `regression-scope`, `cross-service-e2e` (flag), `flaky-risk`. Không `multi-tenant-isolation` (`A002:644`), không `no-ac-source`.
- **Hard gates chạm:**
  - `data-integrity` — migration QT18 + RB01 / RB02 + xoá hẳn: sai = sai nhãn giá / hạn gói đang bán, không hoàn lại (RK-01, RK-02, RK-04, RK-07).
  - `security-test` — thêm 4 quyền mới, "kiểm quyền ở mọi API", tên kỳ admin nhập hiện ở app khách (RK-03, RK-08).

### 5.1 Ảnh hưởng tới test focus

- **`data-integrity` →** P8 migration trên bản sao (so số gói trước / sau theo từng nhóm month / year / null × Đang bán / Ngừng bán); P4 / P5 kiểm RB01 / RB02 **tại thời điểm lưu** với 2 phiên (AC33, AC46); P2 / P3 duy nhất Tên / Số tháng; P5 xoá hẳn không thùng rác; P7 nhật ký giữ sau xoá; dữ liệu dùng 1 lần + seed lại.
- **`security-test` →** P6 decision table quyền × nút × đường dẫn; **không** chỉ tin ẩn / hiện nút — mở thẳng đường dẫn, thu hồi quyền giữa chừng, đổi vai trò (R7); P9 hiển thị an toàn mọi nơi tên kỳ xuất hiện; API chỉ khi có contract.
- **`regression-scope` →** R1–R9 ở P9; R1 (form Gói ô Kỳ thay Chu kỳ), R3 (nhãn "/ tháng" → "/ Tháng" app khách), R4 (4 quyền mới không làm mất quyền cũ), R5 (nhật ký đối tượng mới không phá đối tượng cũ) chạy lại sau **mỗi** lần Dev sửa.
- **`flaky-risk` →** race 2 phiên, debounce, toast 8 giây, khoá nút "Đang gửi": không assert theo mili giây, ghi mốc giờ, video cho thứ tự.

### 5.2 Rủi ro riêng của plan (RK-01…RK-10 xem INTAKE §10)

| # | Rủi ro | Ứng phó |
|---|---|---|
| RP-01 | **Spec v1.1 `Chờ dev`** có thể đổi khi dev trả lời CH-ADM-013 / 014 / 015 → case lệch | Ghi ngày đọc 12/12/2026 trong mọi run; rà plan + case khi spec đổi |
| RP-02 | **Chưa có build + ADM-001 chưa có spec** → phần lớn AC chỉ thiết kế được; AC05 / AC20 / AC23 / AC24 / AC26 / AC46 phụ thuộc form Gói | GA-01, Precondition "form Gói đã đổi / seed"; `Blocked (Chờ build)`; chặn sign-off, không chặn design |
| RP-03 | **Tách 9 part** → AC / QT có thể sót hoặc trùng giữa part | Bảng sở hữu mục 1.3 (mỗi AC / QT / NL / toast đúng 1 part chủ); bước gộp kiểm ma trận AC01…AC53 + QT01…QT18 + NL01…NL18 + TB-01…09 = 100% |
| RP-04 | Hai nguồn chữ lỗi khác nhau (Đ-03: TB-01 "Không thể kết nối" vs TB-08 / TB-09 "Lỗi hệ thống") dễ khiến writer gán sai | Assert đúng chữ từng toast theo `A002:546-554`; nhánh thiếu GA-08 nhóm B |
| RP-05 | Case dùng dữ liệu 1 lần (xoá, race, migration) chạy chồng giữa các part | Mỗi case ghi dữ liệu + cách reset; mỗi part tự seed lại; K7 / K8 không dùng chung giữa part |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/ADM-002.md` (sau gộp) · part: `wiki/qa/test-cases/_parts-ADM-002/ADM-002-P<n>.md` · brief writer: `wiki/qa/test-cases/_parts-ADM-002/BRIEF.md`
- Test runs: `wiki/qa/test-runs/ADM-002_*.md`
- Intake: `wiki/qa/intake/INTAKE-ADM-002.md` · brief run: `wiki/qa/features/ADM/_brief-orchestrator.md`
- Spec: `wiki/qa/features/ADM/_src/A002.md` (symlink tới `tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 002 - Kỳ thanh toán - thanhnt - 12-12-2026.md`)
- FEAT: không có (project không dùng FEAT spine)

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-12-12 | QA (qa-test-planner) | Tạo plan từ INTAKE-ADM-002 (lane high-risk, 2 hard gate data-integrity + security-test, 13 GA duyệt). Chia **9 part** (P6 Quyền / P7 Nhật ký + toast tách từ P6 của intake), dải ID KYTT_001–630, ước 380–440 case; phân công 53 AC + 18 QT + 18 NL + 9 toast mỗi mục đúng 1 part chủ. |
| 2026-12-12 | QA (loop 1 sau REVIEW-ADM-002) | Phase 3 đã gộp: thực tế **429 case** (nhóm A 322 / nhóm B 107; cập nhật từ 428 sau khi thêm [KYTT_619]); frontmatter `status` giữ Draft (case chưa thực thi, chờ duyệt GA-14…GA-29), chuyển Ready khi đóng loop 1. Chỉ đổi frontmatter + dòng này. |
| 2026-12-12 | QA (qa-wiki-logger, đóng loop 1 sau re-review 91/100 pass) | `status` Draft → **Ready** (design review 91/100 pass loop 1, `REVIEW-ADM-002.md`; chưa thực thi — chưa có build, Q-01; GA-14…GA-29 chưa duyệt, ghi ở `ADM-002.md` mục "GA mới chờ Hồng duyệt"). Chỉ đổi frontmatter + dòng này (đóng SF-3 của REVIEW-ADM-002). TP-ADM-003 đã Ready, không sửa. |
| 2026-12-12 | QA (qa-test-case-writer, ghi nhận quyết định duyệt GA) | Hồng 2026-12-12: **đã duyệt** 9 GA quy ước thực thi / phạm vi assert / dữ liệu (GA-17, 18, 19, 23, 24, 26, 27, 28, 29); **chờ BA** 7 GA đổi kỳ vọng (GA-14, 15, 16, 20, 21, 22, 25 — case / vế phụ thuộc vẫn KHÔNG tính phủ). Cập nhật chú thích frontmatter `status`; không đổi phạm vi, part, seed, Entry / Exit. |
