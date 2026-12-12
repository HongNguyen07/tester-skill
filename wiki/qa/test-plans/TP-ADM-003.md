---
id: TP-ADM-003
feature: ADM-003 (không có FEAT spine — nguồn = đặc tả ADM-003 v1.2 trong tailieu/Gopany-App/ + INTAKE-ADM-003)
caseCode: DGGD
createdBy: QA
createdAt: 2026-12-12
status: Ready          # Draft | Ready | Executing | Signed-off — Ready: design review 91/100 pass (loop 1, REVIEW-ADM-003.md); case Phase 3 đã gộp (358 case, ADM-003.md); chưa thực thi; GA mới Phase 3: GA-17 đã duyệt (Hồng 2026-12-12), GA-16 chờ BA ([DGGD_297] KHÔNG tính phủ)
lane: high-risk
platforms: [Gopany Admin web (desktop), app.gopany.com/plan (desktop + 1 viewport hẹp), thông báo trình duyệt / chuông của chủ DN]
parts: [P1, P2, P3, P4, P5, P6, P7, P8]
---

# TP-ADM-003: Test Plan — [ADM-003] Điểm GOni của gói dịch vụ

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md`, không có `.project-config.yml` → config inline (`wiki/qa/features/ADM/_brief-orchestrator.md` §1; discipline QA black-box; **automation = chưa cấu hình**, chỉ đánh dấu candidate). AC-source =
> - Đặc tả `ADM - 003 - Điểm GOni của gói dịch vụ - thanhnt - 12-12-2026.md` (v1.2, Status "Chờ dev", Dev "Chưa giao", 559 dòng; đọc qua `wiki/qa/features/ADM/_src/A003.md`, trích `A003:<dòng>`): Luồng chính / phụ `:92-238`, Ngoại lệ 01-11 `:244-256`, **Quy tắc 01-16** `:260-298` (QT05, QT06 = 6B, chỉ tham chiếu ADM-004 / ADM-006), PU-01 `:420-436`, **39 tiêu chí nghiệm thu** mục 11 `:440-499`, Hiệu năng `:537-545`, Triển khai `:549-557`. Mục 8D / 9 = N/A (không contract API); không có file thiết kế (`:34`, `:355-359`).
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-ADM-003.md` — Quy tắc §2.1, Ngoại lệ §2.2, AC §2.3, flag / lane §3, Đ-01…Đ-26 §4, vênh gửi BA §5, **Q-01…Q-22 §6**, **GA-01…GA-15 §7**, ảnh hưởng chéo §8, môi trường §9, black-box vs cần Dev §10, hồi quy R1-R6 §11, rủi ro RK-01…RK-10 §12. Plan này **không chép lại**, chỉ trỏ (`INTAKE §n`).
> - **Mã AC:** spec mục 11 là checkbox không số → plan đánh **AC01…AC39 theo đúng thứ tự dòng `A003:443-499`** (bảng ở mục 1.3). Nhãn nhóm của intake (TG/DL/SD/NK/TC/PQ/PV/TB/DB/EC) đi kèm trong ngoặc. **Case Trace theo `AC<nn>`; nguồn trích vẫn là `A003:<dòng>`.** Đừng nhầm nhãn AC `TBn` với toast `TB-0n`.
>
> **Vì chưa có FEAT:** bỏ bước verify `owners.qa` / `status.qa`, KHÔNG tick FEAT §4.4; không git (parent lo). Khi có FEAT → backfill `feature:`.

## 0. Quyết định của Hồng (12/12/2026, sau Phase 1) — áp dụng cho plan + Phase 3

1. **Gate high-risk → shift-left Phase 2–3**: viết plan + case theo spec hiện hành; case phụ thuộc Q chặn viết đủ bước + dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ"; Q gửi BA song song; không thu hẹp phạm vi. Q chặn rộng (Q-01…Q-10) đã có GA → case **tính phủ có điều kiện** (điều kiện ghi ở Note), **không `Chờ` hàng loạt**.
2. **Giữ 3 hard gate:** `data-integrity` + `cross-service-e2e` + `multi-tenant-isolation` (`security-test` = flag, không châm gate). **Sign-off cần qua cả 3** (mục 4.2).
3. **Chia đợt:** đợt 1 = ADM-002 + ADM-003; đợt 2 = ADM-004 + ADM-005 (dừng báo Hồng giữa đợt).
4. **Duyệt hết GA-01…GA-15** của INTAKE §7 — áp có điều kiện; case dùng GA ghi `GA-nn` ở cột Trace (sau BR / AC) + điều kiện ở Note; Expected viết như kết quả khẳng định (nhóm A nếu vế gốc có nguồn spec). BA / Dev trả lời khác một GA → rà lại các case thuộc nhóm ở mục 1.4 **trước** sign-off.
5. **Mã AC = AC01…AC39** (mục 1.3).

## 1. Scope

- **FEAT:** ADM-003 — quản trị viên Gopany Admin cấu hình **Điểm GOni / người dùng** cho từng gói dịch vụ (tạo / sửa, số nguyên ≥ 0, mọi loại gói); **sửa điểm gói đang có ≥ 1 doanh nghiệp dùng → hộp thoại xác nhận rồi ĐẶT LẠI (ghi đè, không hoàn tác) số dư điểm theo gói của mọi DN đang dùng gói = Điểm mới × số người dùng đã mua**, trong một giao dịch, kèm Nhật ký hoạt động + chuông / đẩy PU-01 cho chủ từng DN; **trang chọn gói app.gopany.com/plan** hiện dòng đầu "<số> điểm GOni / người dùng" (+ dòng phụ "Tổng … điểm dùng chung") (A003:38-76, :98-238, :266-298).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, regression, exploratory, a11y, perf-smoke (**ĐO & GHI**), security (black-box qua UI, trong system). Gồm:

- **14 Quy tắc hiện hành** (01-04, 07-16), **11 Ngoại lệ** (tách theo bước — mục 1.3), **39 AC** (AC01…AC39), **PU-01** (chuông + đẩy, 5+ trạng thái chủ DN), **toast TB-01…TB-04**, hộp thoại tạo / sửa / xác nhận, 5 nơi hiển thị Điểm GOni ở admin, trang chọn gói app, Nhật ký hoạt động, Phân quyền, Dữ liệu ban đầu / phát hành. Test depth theo INTAKE §3: Happy / Edge / Error đủ trục trên + data-integrity (công thức × số người dùng, tăng / giảm / bằng, atomic, phạm vi DN, không bypass xác nhận, race) + E2E admin → số dư → /plan → chuông / đẩy → /goni + cô lập DN + regression R1-R6 + a11y + exploratory + perf-smoke.
- **Vế không có AC (→ nhóm A, Trace "Quy tắc nn" / "Ngoại lệ nn")** — INTAKE §1: QT04 (Miễn phí / Cơ bản), QT09, QT10, QT11 vế Sửa / dòng gói nguồn, QT14 vế Danh sách, QT16 vế ô chặn ký tự, PU-01 vế "Hết hiệu lực khi…" (A003:434), NL01, NL11, NL02 / NL07 / NL08 phía còn lại, NL10 (chỉ TB3), "gói Ngừng bán vẫn áp QT07" (A003:304), "xoá gói bị chặn khi còn DN dùng" (A003:330).
- **Hard gate `data-integrity`:** (1) số dư mỗi DN sau đặt lại = Điểm mới × số người dùng đã mua (A003:282), tăng lẫn giảm, hạn giữ nguyên, điểm mua lẻ không đổi; (2) **cùng thành công hoặc cùng không** (QT10, SD9), nhấp đúp = 1 lần (EC1), gói Free 356 DN (EC2); (3) đặt lại **chỉ** khi điểm thật sự đổi (QT08); (4) bất biến GA-06: sau mọi thao tác đồng thời, số dư mọi DN đang dùng gói = Điểm gói hiện tại × số người dùng đã mua; (5) tràn số dư / giới hạn lưu (GA-02): **không bao giờ lưu số sai / cắt âm thầm** (Critical). Không hoàn tác — số cũ chỉ còn trong Nhật ký (A003:329).
- **Hard gate `cross-service-e2e`:** Gopany Admin → số dư DN (ADM-004) → trang chọn gói app (CH-ADM-034) → chuông + đẩy → /goni (A003:333, :526-527). **≥ 1 case Pass E2E đủ chuỗi** (mục 4.2).
- **Hard gate `multi-tenant-isolation` (diễn giải — A003:479-480 "Phạm vi dữ liệu thay cho Multi-tenant Isolation"):** đặt lại **chỉ** chạm DN dùng **đúng** gói; DN đã đổi gói / hết hạn không đổi; chủ DN **chỉ** nhận PU-01 của DN mình; DN ở workspace khác (gói khác) không bị đụng, không nhận thông báo.
- **Flag `security-test` (không gate):** quyền "Quản lý gói dịch vụ", mất quyền giữa chừng (TB-03), không có đường bỏ qua hộp thoại xác nhận qua UI; gọi trực tiếp API = `Chờ Q-07`.
- **Hồi quy** R1-R6 (INTAKE §11), **exploratory + a11y + perf-smoke** (P8).

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — API sửa gói / đặt lại, transaction, công thức, giới hạn lưu 32 bit, gửi chuông / đẩy nền, cache nguồn đọc của /plan (CH-ADM-031…034). QA chỉ kiểm hệ quả quan sát được qua UI (+ công cụ Dev ở mục 3.4).
- **A003 mục 12 `:503-514` (KHÔNG viết case):** cấp điểm khi mua / gia hạn / mua thêm người / hết hạn / Free 30 ngày / đổi gói tay / điều chỉnh tay (**ADM-004**); điểm theo tác vụ (**ADM-005**); trừ điểm / chặn hết điểm / chuông 20% / số dư ở trang Goni (**ADM-006**); điểm mua lẻ (**ADM-007**); gói Enterprise; toàn màn ADM-001; **hoàn tác một lần đặt lại**. **Mục 6B (Quy tắc 05, 06) chỉ là tham chiếu** — không case. Vế QT02 "DN số dư 0 không dùng được Goni" và vế QT15 "bật trừ điểm sau khi mọi gói Đang bán > 0" thuộc ADM-006 → chỉ ghi nhận, không kiểm.
- **Cách hiển thị số dư DN ở màn Khách hàng › Doanh nghiệp** (ADM-004): chỉ **đọc** số dư để đối chiếu (E5); case số dư / giao dịch điểm của ADM-004 do run đợt 2 viết — không lặp (Q-04).
- **Đánh giá bố cục / màu / khoảng cách** — không có thiết kế (GA-15): assert chữ nguyên văn + hành vi; "nút đỏ" kiểm bằng quan sát, ghi nhận.
- **Tải / cache đa vùng**, kênh đẩy mobile native (GA-10: chỉ Web Push + chuông trong app).
- **Chạy automation:** chưa cấu hình — Phase 4/5 bỏ qua (GA-13).

### 1.3 Chia part cho qa-test-case-writer (Phase 3)

**8 part, 8 writer, mỗi part một file** `wiki/qa/test-cases/_parts-ADM-003/ADM-003-P<n>.md`; brief chi tiết cho writer ở `wiki/qa/test-cases/_parts-ADM-003/BRIEF.md`. INTAKE §13.1 gợi ý 7 part; plan **tách P7 cũ thành P7 (phân quyền + phát hành + chéo ADM-002) và P8 (hồi quy + a11y + exploratory + perf + E2E gộp)** để mỗi part ≤ ~55 case (P7 cũ ước 35–45 nhưng thực chất gom ≥ 6 nhóm việc, dễ vượt 55). Ước tính ban đầu **≈ 330–385 case** (intake 290–365 cho 7 part). **Số thực tế sau Phase 3 + gộp (đếm bằng script, ADM-003.md mục Thống kê): 358 case = 261 nhóm A + 97 nhóm B** (365 case ở 8 part, loại 7 case trùng hẳn — `_parts-ADM-003/ID-MAP.md`); cột "Thực tế sau gộp" của bảng dưới là số sau gộp. **Trần cứng mỗi part = 55 case**; vượt → dừng, báo orchestrator, không tự đổi dải ID.

**Dải ID (mã theo part, không chồng; mỗi dải 70 số, trần 55 → dư ~15).** Sau gộp ID **giữ nguyên, không đánh lại** (ID cũ = ID mới `[DGGD_NNN]`; số trống trong dải là phần dư; 7 ID bị loại ghi ở `ID-MAP.md`):

| Part | Tên | Dải ID part (trước gộp) | Ước số case | Thực tế sau gộp (A + B = tổng) | Trần | File |
|---|---|---|---|---|---|---|
| **P1** | Tạo gói + validation ô Điểm GOni + toast phía tạo | `DGGD_001 – DGGD_070` | 48–55 | 45 + 8 = 53 | 55 | `ADM-003-P1.md` |
| **P2** | Sửa điểm KHÔNG đặt lại + hộp thoại sửa + hộp thoại xác nhận (chữ / nút / Huỷ) + hiển thị admin (Danh sách…) | `DGGD_071 – DGGD_140` | 45–52 | 40 + 8 = 48 | 55 | `ADM-003-P2.md` |
| **P3** | Đặt lại số dư: công thức + phạm vi DN + cô lập (multi-tenant) | `DGGD_141 – DGGD_210` | 48–55 | 32 + 12 = 44 | 55 | `ADM-003-P3.md` |
| **P4** | Đặt lại số dư: atomic + nhật ký + đồng thời + hiệu năng + bypass | `DGGD_211 – DGGD_280` | 42–50 | 33 + 12 = 45 | 55 | `ADM-003-P4.md` |
| **P5** | PU-01 chuông + đẩy (trạng thái chủ DN, trùng số dư, gộp 5 phút, 23:00, nhiều DN, cô lập chủ DN) | `DGGD_281 – DGGD_350` | 42–50 | 30 + 16 = 46 | 55 | `ADM-003-P5.md` |
| **P6** | Trang chọn gói app (/plan) + E2E admin → app | `DGGD_351 – DGGD_420` | 42–50 | 36 + 8 = 44 | 55 | `ADM-003-P6.md` |
| **P7** | Phân quyền + mất quyền giữa chừng + dữ liệu ban đầu / phát hành + chéo ADM-002 | `DGGD_421 – DGGD_490` | 32–40 | 23 + 9 = 32 | 55 | `ADM-003-P7.md` |
| **P8** | Hồi quy R1-R6 + a11y + exploratory + perf-smoke + E2E gộp đủ chuỗi (gate) | `DGGD_491 – DGGD_560` | 40–48 | 22 + 24 = 46 | 55 | `ADM-003-P8.md` |
| **Tổng** | | | ≈ 330–385 | **261 + 97 = 358** | | `ADM-003.md` |

**Bảng AC (AC01…AC39 = thứ tự `A003:443-499`) → part chủ (mỗi AC đúng 1 part — 9 + 5 + 5 + 5 + 7 + 5 + 3 + 0 = 39 ✓):**

| AC | Nhãn | Dòng | Kịch bản rút gọn | Part chủ |
|---|---|---|---|---|
| AC01 | TG1 | `:443` | Tạo "Cơ bản" 1000 → thẻ Lưới / cột Bảng / chi tiết; mở lại sửa thấy 1.000 | **P1** |
| AC02 | TG2 | `:444` | Tạo gói 0 → lưu được; thẻ admin "0 điểm GOni"; app không có dòng điểm | **P1** |
| AC03 | TG3 | `:445` | Gói Đang bán 1.000 → /plan (đúng kỳ) thấy dòng đầu "ngay" (GA-08) | **P6** |
| AC04 | TG4 | `:446` | Nhật ký "Tạo Gói dịch vụ", Điểm GOni ở cột Sau | **P1** |
| AC05 | DL1 | `:449` | Trống → "Điểm GOni không được để trống." | **P1** |
| AC06 | DL2 | `:450` | "-" / "." không nhập được; dán "-5" / "1.5" (GA-12 hai cách đọc) | **P1** |
| AC07 | DL3 | `:451` | 2147483648 → "…vượt giới hạn hệ thống…" (GA-02) | **P1** |
| AC08 | DL4 | `:452` | 100000000 → lưu được; app "100.000.000 điểm GOni / người dùng" (gồm bước kiểm /plan) | **P1** |
| AC09 | SD1 | `:455` | Gói 0 DN, 1.000→2.000: lưu ngay, không hộp thoại, không dòng "Đặt lại điểm GOni" | **P2** |
| AC10 | SD2 | `:456` | Gói 5 DN, chỉ sửa Tên: lưu ngay, không hộp thoại, số dư không đổi | **P2** |
| AC11 | SD3 | `:457` | Gói 5 DN, 1.000→2.000: hộp thoại "Cập nhật điểm GOni cho 5 doanh nghiệp?" (chữ `:121`) | **P2** |
| AC12 | SD4 | `:458` | Xác nhận: A (3 người, 700) = 6.000; B (1 người, 300) = 2.000; hạn không đổi; dòng phụ "Đã đặt lại số dư cho 5 doanh nghiệp lúc …" (GA-14) | **P3** |
| AC13 | SD5 | `:459` | 1.000→500: A = 1.500, B = 500; mua lẻ không đổi | **P3** |
| AC14 | SD6 | `:460` | Huỷ hộp thoại xác nhận: hộp thoại sửa vẫn mở với 2.000; gói vẫn 1.000; số dư không đổi | **P2** |
| AC15 | SD7 | `:461` | C đổi gói khác, D gói hết hạn: không đổi | **P3** |
| AC16 | SD8 | `:462` | E mua gói trong lúc hộp thoại xác nhận mở: sau xác nhận E = 2.000; nhật ký 6 DN | **P3** |
| AC17 | SD9 | `:463` | Lỗi hệ thống ở DN thứ 3: TB-02; gói vẫn 1.000; cả 5 DN giữ số dư cũ (fault-injection — Q-08) | **P4** |
| AC18 | SD10 | `:464` | Không cách nào đổi điểm mà bỏ qua hộp thoại xác nhận (qua UI; API `Chờ Q-07`) | **P4** |
| AC19 | NK1 | `:467` | 1 dòng "Sửa Gói dịch vụ" + 5 dòng "Đặt lại điểm GOni" (trước / sau, "Gói dịch vụ #<mã>") | **P4** |
| AC20 | TC1 | `:470` | Mở rộng tháng 1.000 / năm 12.000 (3 người): dòng + "Tổng 3.000 / 36.000 điểm dùng chung" | **P6** |
| AC21 | TC2 | `:471` | Dòng điểm là dòng đầu, trước "3 người dùng" | **P6** |
| AC22 | TC3 | `:472` | Gói Ngừng bán có điểm → không hiện trên /plan | **P6** |
| AC23 | TC4 | `:473` | Tùy chỉnh 5.000/người: "5.000 …"; đổi người dùng 4→6: "Tổng 20.000"→"Tổng 30.000"; đổi dung lượng không đổi điểm | **P6** |
| AC24 | PQ1 | `:476` | Vai trò không có "Quản lý gói dịch vụ": không mở màn, không tạo / sửa / đặt lại | **P7** |
| AC25 | PQ2 | `:477` | Gỡ quyền khi hộp thoại xác nhận mở → TB-03, không đổi gì | **P7** |
| AC26 | PV1 | `:480` | Đặt lại chỉ chạm DN dùng đúng gói; chủ DN chỉ nhận PU-01 của DN mình | **P3** |
| AC27 | TB1 | `:483` | Mọi lần lưu thành công: không toast (P1 giữ AC; sửa / đặt lại chỉ nhắc ở Expected của case mình, Trace "AC27 (liên quan)", không tính phủ) | **P1** |
| AC28 | TB2 | `:484` | Ngắt mạng → Tạo gói: TB-01 "Không lưu được gói · Không thể kết nối. Vui lòng thử lại.", 8 giây, dữ liệu còn | **P1** |
| AC29 | TB3 | `:485` | Gói bị xoá khi sửa → TB-04, danh sách tải lại | **P2** |
| AC30 | TB4 | `:486` | Chủ A không mở app: đẩy "Điểm GOni đã được cập nhật" · "Số dư điểm GOni của ‹A› hiện là 2.000 điểm." + 1 mục chuông; bấm → /goni | **P5** |
| AC31 | TB5 | `:487` | Chủ A đang mở app: chỉ chuông, không đẩy; âm chuông theo cấu hình | **P5** |
| AC32 | TB6 | `:488` | Chủ A đã tắt đẩy loại này: chỉ chuông | **P5** |
| AC33 | TB7 | `:489` | Chủ A chưa cấp quyền thông báo trình duyệt / thiết bị: chỉ chuông | **P5** |
| AC34 | TB8 | `:490` | DN số dư trước đúng 2.000 → không PU-01 | **P5** |
| AC35 | TB9 | `:491` | Hai lần đặt lại trong 5 phút (2.000 rồi 3.000): chủ thấy 1 đẩy "… hiện là 3.000 điểm." (Gộp) | **P5** |
| AC36 | TB10 | `:492` | Đặt lại lúc 23:00 → đẩy gửi ngay | **P5** |
| AC37 | DB1 | `:495` | Sau phát hành: 8 gói = 0; /plan không dòng điểm; số dư DN không bị đặt lại khi migration | **P7** |
| AC38 | EC1 | `:498` | Bấm "Cập nhật cho N doanh nghiệp" 2 lần liên tiếp: 1 lần đặt lại, 1 bộ nhật ký | **P4** |
| AC39 | EC2 | `:499` | Sửa điểm gói Free (356 DN): xong trong thời gian mục 15; không nửa vời | **P4** |

**Quy tắc / Ngoại lệ / PU-01 / toast → part chủ (mỗi mục đúng 1 part; mục tách theo bước / vế ghi rõ từng vế đúng 1 part):**

| Mục | Part chủ | Ghi chú phạm vi |
|---|---|---|
| **Quy tắc 01** (bắt buộc, số nguyên ≥ 0, mọi gói) | P1 | Tạo gói mọi loại; biên 0 / 1 / lớn; âm / thập phân / chữ |
| **Quy tắc 02** (điểm 0) | P1 | Vế "thẻ admin 0 điểm GOni, /plan không dòng điểm"; vế "mua không được cộng" = ADM-004, "không dùng được Goni" = ADM-006 → không case |
| **Quy tắc 03** (điểm theo trọn kỳ × mỗi người dùng; không tự nhân / chia) | P6 | Hàng tháng / Hàng năm là 2 gói 2 số riêng; vế "workspace nhận …" = ADM-004. **`A003:268` là quy tắc HIỆN HÀNH (không gạch)** — "Không tự nhân, chia theo tháng" còn hiệu lực (chỉ vế "và cho mỗi người dùng" là phần 🟢 mới thêm); câu BRIEF writer dòng 17 coi đây là "bản cũ đã bỏ" là sai, bỏ qua |
| **Quy tắc 04** (mọi loại gói là số cố định) | P6 | Miễn phí, Cơ bản, Mở rộng, Tùy chỉnh hiển thị /plan (AC23 chỉ phủ Tùy chỉnh) |
| **Quy tắc 05, 06** (6B) | — | Tham chiếu ADM-004 / 006 — **không case** |
| **Quy tắc 07** (đặt lại = thay số dư) | P3 | Công thức, tăng / giảm / bằng, hạn giữ, mua lẻ, Ngừng bán, 0 điểm, số người dùng |
| **Quy tắc 08** (chỉ đặt lại khi điểm đổi) | P2 | Sửa trường khác, lưu đúng số cũ, 0 DN |
| **Quy tắc 09** ("đang dùng gói"; N lúc mở ↔ lúc xác nhận) | P3 | Vế chữ "Gói đang có N doanh nghiệp dùng" trên hộp thoại sửa = P2 (hiển thị); vế **cách đếm N + danh sách lấy lại lúc xác nhận** = P3 |
| **Quy tắc 10** (atomic) | P4 | SD9, EC1, EC2, lỗi giữa chừng, kill kết nối |
| **Quy tắc 11** (Nhật ký) | P4 vế "Sửa Gói dịch vụ" + "Đặt lại điểm GOni"; **P1 vế "Tạo Gói dịch vụ"** (AC04) | Giao dịch điểm ADM-004 = `Chờ Q-04` (P4) |
| **Quy tắc 12** (chuông + đẩy cho chủ DN; trước = sau không gửi) | P5 | PV1 vế "chủ DN chỉ nhận PU-01 của DN mình" = P3 (AC26) |
| **Quy tắc 13** (/plan: dòng đầu, Tổng, 0 ẩn, hiện ngay) | P6 | |
| **Quy tắc 14** (5 nơi hiển thị admin) | P1 vế Lưới / Bảng / chi tiết **vừa tạo** (AC01 / AC02) + form tạo (4 ô cùng hàng, dấu chấm nghìn, gợi ý "VD: 1000"); **P2 vế Danh sách (dòng phụ) + 3 kiểu xem × giá trị 0 / lớn + form sửa** | P1 không viết ma trận 3 kiểu; P2 không lặp case tạo |
| **Quy tắc 15** (phát hành 8 gói = 0) | P7 | Vế "bật trừ điểm ADM-006" → không kiểm |
| **Quy tắc 16** (không trần nghiệp vụ; chỉ chặn vượt giới hạn lưu; ô chặn ký tự không phải chữ số) | P1 | Tràn **số dư** (Điểm × người dùng) = ĐO & GHI ở P3 (GA-02) |
| **Ngoại lệ 01** (Huỷ / Esc / ×) | bước 3a (hộp thoại tạo) **P1**; bước 1a3a (hộp thoại sửa) **P2** | |
| **Ngoại lệ 02** (mất kết nối → TB-01) | 3b **P1**; 1a5c (lưu không đặt lại) **P2**; 1a5a3a (sau xác nhận) **P4** | |
| **Ngoại lệ 03-06** (lỗi tại chỗ: trống / không hợp lệ / vượt giới hạn / trường khác) | 4a-4d **P1**; 1a4a (sửa) **P2** (1 case đại diện mỗi lỗi + giữ dữ liệu) | |
| **Ngoại lệ 07** (lỗi hệ thống → TB-02) | 5a **P1**; 1a5c **P2**; 1a5a3a **P4** | |
| **Ngoại lệ 08** (mất quyền giữa chừng → TB-03) | 5b + 1a5d **P7** | Tạo, sửa, xác nhận; Nhật ký "Yêu cầu ghi bị từ chối" `Chờ Q-17` |
| **Ngoại lệ 09** (Huỷ / Esc hộp thoại xác nhận) | P2 | AC14 là Huỷ; Esc không có AC → nhóm A theo Quy tắc / NL09 |
| **Ngoại lệ 10** (gói bị xoá khi sửa → TB-04) | P2 | AC29 |
| **Ngoại lệ 11** (app không tải được gói → "Không tải được danh sách gói." + Thử lại) | P6 | |
| **PU-01** (nội dung, 4 trạng thái nhận, gộp, "Hết hiệu lực khi…", bấm mở /goni) | P5 | AC30-AC36 |
| **TB-01** (mất kết nối) / **TB-02** (lỗi hệ thống) — chữ nguyên văn, mức Lỗi, tự tắt 8 giây | P1 | Các điểm kích hoạt khác (P2 / P4) chỉ Trace, không lặp kiểm định dạng toast |
| **TB-03** (mất quyền) | P7 | |
| **TB-04** (gói không còn tồn tại) | P2 | |
| **Hộp thoại xác nhận** (chữ nguyên văn, nút Huỷ / Cập nhật cho N DN đỏ) | P2 | Hành vi sau xác nhận = P3 / P4 |
| **Nhật ký — dòng phụ "Đã đặt lại số dư cho N doanh nghiệp lúc HH:MM dd/MM/yyyy"** | P3 | N = DN thật (GA-11 / Q-18) |
| **Hiệu năng mục 15** | 356 DN "vài giây" **P4** (AC39); /plan ≤ 1 phút **P6** (AC03); độ trễ chuông / đẩy ĐO & GHI **P5**; phần còn lại **P8** perf-smoke | |
| **Hồi quy R1-R6, a11y, exploratory, E2E gộp** | P8 | Part khác chỉ ghi Note điểm giao |
| **Rà chéo ADM-002 / 004** (INTAKE §8) | đổi kỳ gói không đổi điểm + không kích hoạt đặt lại **P7**; khoản chờ hiệu lực / điều chỉnh tay (Q-03) **P3**; Free 30 ngày reset (Q-16) **P4** | |

**Quy tắc sở hữu:** một part giữ — viết + tính phủ; part khác chỉ ghi Trace, **không viết lại, không tham chiếu theo ID của part khác** (ID chỉ ổn định sau gộp). Dữ liệu seed dùng chung (mục 3.2), mỗi part tự seed lại.

**Part chịu hard gate / flag · dữ liệu · Q-GA liên quan (writer part nào đọc dòng của mình):**

| Part | Gate / flag | Dữ liệu chính (mục 3.2) | Q / GA liên quan |
|---|---|---|---|
| **P1** | `data-integrity` (biên lưu, GA-02), `regression-scope` (form) | A1, P-CB, P-TC…, mọi loại gói; E7 (offline) | Q-02 / Q-11 → **GA-02**, Q-20 → **GA-12**, Q-01(c) (Số người dùng = 0 ở form), GA-15 |
| **P2** | `regression-scope` (màn Gói, form sửa), `data-integrity` (QT08 không đụng số dư) | P-MR-T (5 DN), P-0DN, P-0D; A1, A3 (xoá chéo) | Q-10(c) (N hộp thoại), Q-12 → **GA-11**, GA-15, GA-14 |
| **P3** | **`data-integrity` (lõi)**, **`multi-tenant-isolation` (lõi)** | DN-A, DN-B, DN-N1…N3, DN-C / D / E / X, biến thể thay DN-N1 (DN-F, G, L, R, S1, S2), DN-H, DN-K (mục 3.2), E5 | Q-01 → **GA-01**, Q-02 → GA-02, Q-03 → **GA-03**, Q-05 → **GA-05**, Q-06 → GA-06 (AC16), Q-10 → **GA-09**, Q-16, Q-18 → GA-11, Q-19 → **GA-14** |
| **P4** | **`data-integrity` (lõi)**, `flaky-risk`, `security-test` (bypass UI) | P-MR-T + 5 DN, P-FREE (356 DN), 2 phiên admin (A1, A3), E7 | Q-04 → **GA-04**, Q-05, Q-06 → **GA-06**, Q-07 / Q-08 → **GA-07**, Q-16, Q-21 → **GA-13** |
| **P5** | **`cross-service-e2e`**, **`multi-tenant-isolation`**, `flaky-risk` | E6 (5 trạng thái chủ DN), DN-A / DN-B / DN-F / DN-M / DN-X / DN-N, E8 (23:00, 5 phút) | Q-03 → GA-03 ("số dư" trong PU-01), Q-13 / Q-14 / Q-15 → **GA-10**, Q-05 |
| **P6** | **`cross-service-e2e`**, `regression-scope` (/plan), `flaky-risk` (độ trễ) | P-MR-T / P-MR-N / P-TC / P-FREE / P-NB / P-0D, 2 trình duyệt, viewport hẹp | Q-09 → **GA-08**, Q-01(c) (Tổng khi Số người dùng = 0), Q-22 → GA-13, GA-15 |
| **P7** | `security-test`, `regression-scope` | A1 / A2 / A3, vai trò chỉ-xem (Q-17), môi trường chưa có ADM-004 | Q-05 → **GA-05** (nhánh ADM-003-only `A003:555`), Q-07 / Q-17 → **GA-07**, GA-15 |
| **P8** | **`cross-service-e2e` (ca gộp)**, `regression-scope`, `flaky-risk`, perf / a11y | mọi seed; 2 trình duyệt; axe / bàn phím | Q-21 / Q-22 → **GA-13**, GA-15, Q-09 → GA-08, mọi GA (đối chiếu) |

### 1.4 Giả định minh bạch GA-01…GA-15 (Hồng duyệt 12/12/2026 — áp có điều kiện)

Câu chữ đầy đủ + điều kiện áp ở **INTAKE §7** (không chép lại). Bảng sau chỉ nêu **nhóm case ảnh hưởng nếu BA / Dev trả lời khác**:

| GA | Từ Q | Nội dung rút gọn | Part ảnh hưởng |
|---|---|---|---|
| GA-01 | Q-01 | "Số người dùng của gói DN đã mua" = số người dùng gói hiện tại (A = 3, B = 1); mua thêm / bớt giữa kỳ, Số người dùng = 0: ĐO & GHI | P1 (form), P3, P6 (Tổng) |
| GA-02 | Q-02, Q-11 | Nhập Điểm: 2.147.483.647 hợp lệ, 2.147.483.648 → lỗi (theo đề xuất CH-ADM-031); tràn số dư ĐO & GHI; bất biến không lưu số sai | P1, P3, P4 |
| GA-03 | Q-03 | Số dư **theo gói** bị thay; mua lẻ không đổi (cần seed, không có → NA); PU-01 "hiện là" = số theo gói; điều chỉnh tay / khoản chờ = `Chờ Q-03` | P3, P5 |
| GA-04 | Q-04 | Assert Nhật ký hoạt động (1 + N dòng); "giao dịch điểm" ADM-004 ĐO & GHI / `Chờ Q-04` | P1 (AC04), P4 |
| GA-05 | Q-05 | Môi trường = bản có ADM-004; build chỉ ADM-003 → Luồng phụ 02 `Blocked (Chờ Q-05)`; assert nhánh `A003:555` chỉ nếu có cờ | P3, P4, P5, P7 |
| GA-06 | Q-06 | Bất biến sau thao tác đồng thời: số dư mọi DN đang dùng gói = Điểm gói hiện tại × số người dùng đã mua; ai thắng ĐO & GHI | P3 (AC16), P4 |
| GA-07 | Q-07, Q-08, Q-17 | SD10 kiểm qua UI; API trực tiếp `Chờ Q-07`; SD9 cần fault-injection (`Blocked Chờ Q-08`), Expected giữ nguyên spec; không assert mã lỗi | P4, P7 |
| GA-08 | Q-09 | "Hiện ngay" kiểm bằng tải lại /plan: ≤ 1 phút = Pass kèm ghi độ trễ; > 1 phút = Fail | P6, P8 |
| GA-09 | Q-10 | "Đang dùng gói" = đếm theo Phân bố gói (DN đang hoạt động); DN khoá / ngừng ĐO & GHI | P2 (N), P3 |
| GA-10 | Q-13, Q-14, Q-15 | Thông báo qua Web Push + chuông trong app; gộp 5 phút assert đúng 1 đẩy số mới nhất; số mục chuông khi gộp, chủ nhiều DN: ĐO & GHI | P5 |
| GA-11 | Q-12, Q-18 | Điểm 0 hiển thị mẫu "0 điểm GOni" cho Danh sách; dòng phụ "Đã đặt lại…": N = số DN thật; múi giờ ĐO & GHI | P2, P3 |
| GA-12 | Q-20 | DL2 chấp nhận **cả hai cách đọc** (ô lọc ký tự hoặc báo "không hợp lệ"); không Pass nếu lưu số âm / thập phân | P1 |
| GA-13 | Q-21, Q-22 | Automation chưa cấu hình → manual + `Automation candidate`; hiệu năng ĐO & GHI (≤ 10 giây chỉ ghi nhận); Chrome mới nhất + 1 trình duyệt khác; /plan desktop + 1 viewport hẹp | P4, P6, P8 |
| GA-14 | Q-19 | Dùng ví dụ AC12 / AC13 (A: 3 người còn 700; B: 1 người còn 300, cùng gói sửa) làm dữ liệu chuẩn; ví dụ `A003:223` không dùng | P2, P3, P4, P5 |
| GA-15 | Q-22 | UI assert chữ nguyên văn + hành vi; không assert bố cục / màu / khoảng cách; "nút đỏ" quan sát | mọi part có màn |

**Phần `Chờ` (GA không suy ra được), ước:** Q-03 (ghi đè điều chỉnh tay / khoản chờ) ≈ 4 (P3) · Q-04 (giao dịch điểm) ≈ 2 (P4) · Q-07 (API bypass) ≈ 3 (P4 / P7) · Q-08 (fault-injection thực thi — `Blocked`, không `Chờ`) · Q-10 (DN khoá) ≈ 2 (P3) · Q-17 (Nhật ký từ chối) ≈ 2 (P7) · còn lại **ĐO & GHI** (không `Chờ`): tràn số dư, độ trễ /plan, chuông khi gộp, chủ nhiều DN, múi giờ dòng phụ, hiệu năng 356 DN. Tổng `Chờ` ≈ 13–20 (≈ 5%). **Thực tế sau Phase 3 (358 case):** Chờ toàn phần 8 (nhóm A 1 + nhóm B 7) · Chờ một phần 11 (nhóm A) · chờ duyệt GA mới (GA-16 / GA-17) 14 case nhóm A — chi tiết ở ADM-003.md mục Thống kê.

## 2. Test types áp dụng

Intake: lane `high-risk`; 6 flag; hard gate `data-integrity` + `cross-service-e2e` + `multi-tenant-isolation`; testDepth sâu (INTAKE §3).

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC01…AC39 mỗi AC ≥ 1 case **không Chờ toàn phần**; Quy tắc 14 + Ngoại lệ 11 (theo bước) + PU-01 ≥ 1 case; vế không AC → nhóm A, Trace theo Quy tắc / Ngoại lệ (P1–P7) |
| System / E2E | ✅ | **System:** decision table {điểm đổi? × có DN dùng?} → hộp thoại / không (P2); DN × gói × số người dùng × số dư: tăng / giảm / bằng, C / D / E (P3); atomic / đồng thời (P4); trạng thái chủ DN × kênh (P5); kỳ × loại gói × số người dùng ở /plan (P6). Biên: Điểm 0 / 1 / 2.147.483.647 / 2.147.483.648 / 100.000.000; số người dùng 1 / 3 / nhiều; 0 / 1 / 5 / 356 DN. **E2E** (`cross-service-e2e`, hard gate): sửa điểm → xác nhận → số dư DN → /plan → chuông + đẩy → /goni (P5 / P6 + ca gộp P8). Admin web: Playwright chỉ để **thiết kế** (không viết code — GA-13) |
| Security (black-box, trong System) | ✅ | Flag: vai trò thiếu quyền, gỡ quyền giữa chừng (P7); không bypass xác nhận qua UI (P4); chủ DN này không nhận thông báo DN khác (P3 / P5). API: chỉ khi Dev cấp contract (Q-07) — **không bịa endpoint** |
| Data-integrity | ✅ | **Hard gate:** P3 / P4 lõi; P1 (biên lưu), P2 (QT08) |
| Regression | ✅ | `regression-scope`: R1-R6 ở P8 (INTAKE §11); manual, `Automation candidate` (GA-13) |
| Exploratory | ✅ | P8 charter (tối đa ~8): 2 admin cùng sửa điểm một gói; sửa điểm + đổi trạng thái / kỳ cùng lúc; DN mua gói đúng lúc xác nhận; nhấp đúp / F5 giữa chừng; ngắt mạng sau khi xác nhận; dán chuỗi lạ vào ô điểm (mô tả bằng lời); 2 lần đặt lại sát nhau; giảm điểm DN đã dùng gần hết / tăng điểm DN đã dùng hết (RK-09) |
| Accessibility (a11y) | ✅ | P8: ô Điểm GOni có nhãn + lỗi gắn với ô; hộp thoại xác nhận focus / Esc / nút đỏ không chỉ dựa màu; dòng "Tổng …" trên thẻ app; toast đọc được; bàn phím. Kiểm tay + extension (axe) — không code; finding **Usability**, không chặn sign-off tới khi Q-22 chốt |
| Perf-smoke | ✅ | **ĐO & GHI, không assert** (GA-13), trừ **/plan ≤ 1 phút** (GA-08). Đặt lại 356 DN (P4), /plan thấy số mới (P6), chuông / đẩy (P5), P8 các phép đo còn lại. Ghi trình duyệt, build, mạng |
| API (REST-assured / Karate) | ☐ (có điều kiện) | Chỉ khi Dev cấp contract (bypass xác nhận, mã lỗi — Q-07). **Chưa cấu hình** (`projectConfig.qa.automation` = null) |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env:** project chưa khai báo local / staging / uat (config inline). **Chạy chính = môi trường test có Gopany Admin (`admin.gopany.test`) + app.gopany.com/plan đọc dữ liệu từ Admin test + chuông / Web Push** (INTAKE E1-E2). **Chưa có thông tin:** URL / build ADM-003, bản có ADM-004 hay không (Q-05), hệ UAT. Chặn **thực thi**, không chặn viết case.
- **Build:** Dev "Chưa giao" (A003:31) → chưa có build. Mỗi run ghi build / commit + "ADM-003 v1.2 (12/12/2026)". Spec đổi → rà plan + case trước khi chạy.
- **Trình duyệt:** admin desktop Chrome mới nhất + 1 trình duyệt khác; /plan desktop + 1 viewport hẹp (GA-13, Q-22). 2 phiên song song (2 admin; admin + chủ DN).
- **Công cụ:** DevTools offline (TB-01 / AC28); đổi giờ máy / seed giờ 23:00 (AC36); đồng hồ đo độ trễ (AC03 / GA-08); xem số dư DN (E5); fault-injection do Dev (E7).

### 3.2 Chiến lược dữ liệu test

> Nguồn mã E1-E8 = INTAKE §9. Ký hiệu P-/DN- do plan đặt (dùng nguyên trong case). Tài khoản / số liệu thật điền khi được cấp. **Không** dùng dữ liệu production. **Hệ quả (RK-01, RK-02):** đặt lại số dư **ghi đè, không hoàn tác** → mỗi case đặt lại **tiêu hao** dữ liệu (số dư đã đổi) → Precondition ghi "reset seed trước khi chạy" + ghi số dư trước / sau; cần cơ chế seed lại (Q-05).

**Gói (P-):**

| Mã | Nội dung | Dùng cho |
|---|---|---|
| P-CB | Gói "Cơ bản" mới tạo, 1.000 điểm (AC01) | P1 |
| P-0D | Gói 0 điểm (AC02), Đang bán. **Biến thể P3 DGGD_146:** P-0D có 2 DN dùng = DN-A0 + DN-B0 (mục 3.2 (e)) | P1, P2, P3, P6, P8 |
| P-MR-T | "Mở rộng" Hàng tháng, 1.000 điểm / người, 3 người, Đang bán, **đúng 5 DN dùng** = DN-A, DN-B, DN-N1, DN-N2, DN-N3 (seed chuẩn, mục dưới) | P2, P3, P4, P5, P6 |
| P-MR-N | "Mở rộng" Hàng năm, 12.000 điểm, 3 người (gói riêng với P-MR-T); P3 DGGD_169 có **DN-Y** dùng gói này (mục 3.2 (e)) | P3 (169), P6 (AC20), P8 |
| P-TC | "Tùy chỉnh" 5.000 điểm / người (AC23: 4 → 6 người) | P6 |
| P-FREE | Gói Miễn phí không giới hạn thời gian, **356 DN** (hoặc cỡ tương đương, Q-21), Điểm 100 ở P4; P3 DGGD_181 có **DN-FR** (mục 3.2 (e)) | P2, P3, P4, P6, P7, P8 |
| P-NB | Gói **Ngừng bán** có điểm, còn DN đang dùng (A003:304). Biến thể: P3 DGGD_156 = **DN-A' + DN-B'**; P5 DGGD_310 = **DN-B2**; P6 DGGD_361 = gói "TEST-NGUNG-BAN" (mục 3.2 (e)) | P3, P5, P6 (AC22) |
| P-0DN | Gói có điểm, **0 DN dùng** (AC09) | P2 |
| P-8DEF | 8 gói có sẵn khi phát hành = 0 điểm (AC37) | P7 |
| P-1DN | Gói Đang bán, Điểm 1.000, **đúng 1 DN dùng = DN-P1** (1 người, còn 300). Dùng để kiểm N = 1 (chữ hộp thoại "…1 doanh nghiệp", dòng phụ N = 1, biên 2.147.483.647 × 1 người) | P2 (DGGD_115), P3 (DGGD_149, DGGD_158) |
| P-0U | Gói Đang bán, **Số người dùng = 0**, Điểm 1.000, có 1 DN dùng (số dư theo gói biết trước, ghi trước khi chạy). Q-01(c) / GA-01: kết quả đặt lại **ĐO & GHI**, không assert. Khác "TEST-0NGUOI" (gói tạo mới, 0 DN, P6 DGGD_391) | P3 (DGGD_175) |
| P-DEL | Gói thử Đang bán, Điểm 1.000. **(i) 0 DN dùng** (xoá được, A003:330) — 2 phiên admin A1 + A3, A3 xoá chéo khi A1 đang sửa (AC29 / NL10). **(ii) P4 DGGD_236 (case tiêu hao):** có 1 DN (3 người, còn 700 — case không đặt mã DN), đặt lại 1.000 → 2.000 (700 → 6.000), rồi chuyển DN sang gói khác + xoá gói; cần Dev / ADM-004 hỗ trợ chuyển gói (Blocked khi chạy nếu thiếu, Q-05) | P2 (DGGD_106, DGGD_117), P4 (DGGD_236) |
| "QA …" | Gói **tạo mới trong từng case** ở P1, 0 DN; tên + ô nhập nằm ở cột Data (vd "QA 0 điểm", "QA biên 647", "QA Nhật ký", "QA 100M", "QA vượt 648") — không phải seed dùng chung | P1 (DGGD_001…053) |
| "TEST-…" | Gói **tạo mới / seed riêng cho /plan** (không dùng chung với P-*); đa số **0 DN** (sửa không hiện hộp thoại xác nhận). Chi tiết từng tên ở mục 3.2 (e), bảng "TEST-…" | P6 (DGGD_351…392) |

**Quy ước tên (thống nhất với ADM-003.md):** **A1 / A2 / A3 / A4 = tài khoản ADMIN** (quản trị viên Gopany Admin). **Chủ doanh nghiệp** viết "chủ DN-A", "chủ DN-B"… (tài khoản / profile trình duyệt riêng) — **không** dùng "chủ A1" (dễ nhầm với admin A1). **DN-N** (không có chủ hoạt động — Q-15) **khác** DN-N1…DN-N3 (3 DN nền của seed P-MR-T); tên trong case giữ nguyên, KHÔNG đổi — tài liệu đọc kỹ "DN-N" trơn vs "DN-N1…N3".

**Doanh nghiệp (DN-) — mọi số theo GA-14.** Nguồn đối chiếu: ADM-003.md mục "Dữ liệu test và thứ tự chạy" (đã grep xác minh từng DN với case dùng nó).

**(a) Seed chuẩn P-MR-T — đúng 5 DN dùng (áp mọi case đặt lại):**

| Mã | Gói / số người dùng / số dư theo gói | Dùng cho |
|---|---|---|
| DN-A | P-MR-T, **3 người, còn 700** (chủ DN-A) | 1.000→2.000 = **6.000**; →500 = **1.500**; PU-01 |
| DN-B | P-MR-T, **1 người, còn 300** (chủ DN-B) | →2.000 = **2.000**; →500 = **500** |
| DN-N1, DN-N2, DN-N3 | **3 DN nền** của P-MR-T, số người dùng + số dư ghi sẵn khi seed, mỗi DN khác nhau | Đủ 5 DN cho nút "Cập nhật cho 5 doanh nghiệp". DN-N2 đổi sang gói Tùy chỉnh giữa chừng (P3 167); DN-N3 hết hạn giữa chừng (P3 166) |

**(b) DN NGOÀI seed 5 DN — case thêm vào để kiểm phạm vi / đồng thời / cô lập:**

| Mã | Gói / trạng thái | Dùng cho |
|---|---|---|
| DN-C | **đã đổi sang gói khác** (Tùy chỉnh, số dư biết trước vd 5.000); P4 257: DN-C dùng P-TC | AC15 / Quy tắc 09 (P3 160, 162): không đổi, không tính vào N, không PU-01 |
| DN-D | P-MR-T nhưng **gói hết hạn không gia hạn** | AC15 / Quy tắc 09 (P3 161, 162): không đổi, không tính vào N |
| DN-E | **chưa dùng**; mua P-MR-T 1 người **trong lúc hộp thoại xác nhận mở** → thành **DN thứ 6** | AC16 (P3 164, 165): sau xác nhận = 2.000 × 1 = 2.000; nút vẫn "…5 doanh nghiệp", dòng phụ + Nhật ký đếm 6 DN |
| **DN-X (multi-tenant)** | **workspace khác, gói Tùy chỉnh** (số dư biết trước vd 4.000), chủ DN-X tài khoản riêng | **AC26** (P3 168): số dư không đổi, không có dòng Nhật ký "Đặt lại điểm GOni" của DN-X, chủ DN-X **không** nhận PU-01 / không thấy số dư DN-A |

**(c) Biến thể "thay chỗ DN-N1"** (vẫn đúng 5 DN, nút "Cập nhật cho 5 doanh nghiệp"; DN-A, DN-B, DN-N2, DN-N3 giữ nguyên):

| Mã | Gói / trạng thái | Dùng cho |
|---|---|---|
| DN-F | P-MR-T, **1 người, số dư theo gói đã đúng bằng số mới** (2.000 khi sửa 1.000→2.000; P5 293: số dư đã 500 khi giảm 2.000→500) | P3 148 (số dư giữ 2.000); P4 231 (vẫn có dòng Nhật ký trước = sau); P5 292, 293 (AC34: chủ DN-F không nhận PU-01) |
| DN-G | P-MR-T, **1 người, số dư theo gói 300 + điểm mua lẻ 500** (P5 294: số theo gói đã = 2.000 + mua lẻ 500). Điểm mua lẻ = ADM-007 chưa có spec → seed nếu có, không có → Round NA | P3 152 (mua lẻ không đổi); P5 294, 302 (GA-03: PU-01 hiện số theo gói, không cộng mua lẻ). P3 154 cũng seed mua lẻ nhưng trên DN-A (400) / DN-B (200) |
| DN-R | **10 người**, còn 5.000 | P3 145: 2.000 × 10 = 20.000 |
| DN-S1 | **3 người, còn 2.900** | P3 155: giảm 1.000→500 → 1.500 (mất phần chênh, không giữ 2.900) |
| DN-S2 | **3 người, còn 0** | P3 150: đặt lại đầy 2.000 × 3 = 6.000 |
| DN-L | **30 người** | P3 176: tràn số dư 100.000.000 × 30 > 2.147.483.647 — ĐO & GHI cơ chế chặn (GA-02) |

**(d) DN khác (ngoài seed, theo trạng thái / vai trò):**

| Mã | Gói / trạng thái | Dùng cho |
|---|---|---|
| DN-H | thêm vào P-MR-T: **khoản chờ hiệu lực** (gia hạn sớm, ADM-004 `A004:317, :569`) | `Chờ Q-03` (P3 178, P5 318) |
| DN-K | DN **bị khoá / ngừng hoạt động** (1 người) | `Chờ Q-10` / ĐO & GHI (P3 179, 180) |
| DN-M1 + DN-M2 (gọi chung DN-M) | **một chủ ("chủ M") sở hữu 2 DN** cùng gói | AC30 / Q-14: 2 thông báo riêng? ĐO & GHI (P5 314) |
| DN-N | DN dùng gói, **không có chủ hoạt động** / chủ bị khoá (khác DN-N1…N3) | Q-15 ĐO & GHI (P5 317) |

**(e) DN / gói bổ sung do từng case tự seed (loop 1, MF-3 REVIEW-ADM-003 — đối chiếu từng mã với dòng case trong `ADM-003.md`; ID = `DGGD_nnn`):** các DN này **ngoài** seed 5 DN của P-MR-T (trừ khi ghi khác); mỗi case đặt lại vẫn là case tiêu hao → reset seed + ghi số dư trước / sau. "Vai trò" = vai trò của DN trong case; case không nêu chủ DN thì **không** kiểm thông báo.

| Mã | Gói / trạng thái / số người dùng / số dư theo gói | Vai trò | Case dùng (kết quả kỳ vọng chính) |
|---|---|---|---|
| DN-A0 | Gói **P-0D** (Điểm 0, Đang bán); **3 người**, số dư theo gói **0** | DN đang dùng gói điểm 0 (QT07, Điểm 0 → 1.000) | DGGD_146 (cùng DN-B0): sửa 0 → 1.000, nút "Cập nhật cho 2 doanh nghiệp"; sau xác nhận DN-A0 = **3.000** |
| DN-B0 | Gói **P-0D**; **1 người**, số dư theo gói **0** | như DN-A0 | DGGD_146: DN-B0 = **1.000** |
| DN-A' | Gói **P-NB** (Ngừng bán, 1.000 điểm / người); **3 người, còn 700** | DN đang dùng gói Ngừng bán (A003:304 — vẫn áp QT07) | DGGD_156: sửa 1.000 → 2.000, nút "…2 doanh nghiệp"; DN-A' = **6.000** |
| DN-B' | Gói **P-NB**; **1 người, còn 300** | như DN-A' | DGGD_156: DN-B' = **2.000** |
| DN-B2 | Gói **P-NB** (Ngừng bán, 1.000 điểm / người); **1 người, còn 300**; **có chủ** ("chủ DN-B2": profile Chrome riêng, quyền thông báo = Cho phép, đóng mọi tab app) | DN nhận PU-01; **khác** DN-B (seed P-MR-T) | DGGD_310: sửa 1.000 → 2.000; DN-B2 300 → **2.000**; chủ nhận đẩy "Số dư điểm GOni của ‹Tên DN-B2› hiện là 2.000 điểm." + 1 mục chuông |
| DN-FR | Gói **P-FREE** (không giới hạn thời gian; Điểm đổi vd 100 → 300); **1 người, còn 50**; hạn chu kỳ 30 ngày **còn 12 ngày** | DN dùng gói Free (hạn = chu kỳ 30 ngày của ADM-004) | DGGD_181 (nhóm B, Q-16): số dư = Điểm mới × 1; hạn chu kỳ giữ nguyên hay tính lại = **ĐO & GHI**; cần ADM-004 (Q-05) + seed Free nhỏ (Q-21) |
| DN-P1 | Gói **P-1DN** (Điểm 1.000, Đang bán); **1 người, còn 300**; là DN **duy nhất** của gói | DN đang dùng, N = 1 | DGGD_149: 1.000 → 2.000, nút "Cập nhật cho 1 doanh nghiệp", DN-P1 = **2.000**, dòng phụ "…1 doanh nghiệp…" (GA-11). DGGD_158: nhập 2147483647 → DN-P1 = **2.147.483.647** (GA-02). **Hai case cùng tiêu hao DN-P1 → reset seed giữa 2 case** |
| DN-T | **1 trong 5 DN** của P-MR-T (1.000 điểm / người); **hạn gói = hôm nay (ngày cuối), chưa qua giờ hết hạn**; số người dùng + số dư ghi trước khi chạy (case không ấn định) | DN biên "còn hạn" (Q-33 / GA-09) | DGGD_182 (nhóm B): sửa 1.000 → 2.000; N ở nút có tính DN-T không, số dư DN-T bị đặt lại hay giữ = **ĐO & GHI** |
| DN-Y | Gói **P-MR-N** (Hàng năm, 12.000 điểm, 3 người); số dư theo gói biết trước (vd **36.000**) | DN gói **khác** (Hàng năm) — kiểm cô lập, KHÔNG bị đặt lại khi sửa P-MR-T | DGGD_169 (multi-tenant + data-integrity): sửa P-MR-T 1.000 → 2.000, nút "…5 doanh nghiệp" (không tính DN-Y); DN-Y **y nguyên** + Điểm P-MR-N vẫn 12.000 |
| DN-Y1 | Gói **P-MR-T** (1.000 điểm / người); **1 người, còn 300** | DN bị đặt lại; **cùng chủ Y** với DN-Y2 | DGGD_315 (nhóm B, Q-14(b)): 300 → **2.000** |
| DN-Y2 | Gói **khác** (không bị đặt lại) | DN **không** bị đặt lại; **chủ Y** đăng nhập app và đang chọn DN-Y2, tab thu nhỏ | DGGD_315: DN-Y2 không đổi; nội dung đẩy / chuông nêu DN-Y1 hay DN-Y2, bấm đẩy mở /goni của DN nào = **ĐO & GHI** |

**Bảng "TEST-…" (P6, `/plan`) — gói tạo mới theo cột Data của case; "0 DN" ⇒ sửa điểm không hiện hộp thoại xác nhận (QT08 / AC09):**

| Tên gói | Loại · chu kỳ · trạng thái · Số người dùng · Điểm | Số DN | Case |
|---|---|---|---|
| TEST-DIEM-1000 | Cơ bản · Hàng tháng · Đang bán · 1 người · 1000 (Giá niêm yết 100.000, Dung lượng 5 GB) | 0 (tạo trong case) | DGGD_351 (AC03, GA-08) |
| TEST-MR-NAM-12000 | Mở rộng · Hàng năm · Đang bán · 3 người · 12000 | 0 (tạo trong case) | DGGD_354 |
| TEST-NGUNG-BAN | (gói P-NB) Ngừng bán · điểm 1.000 | **còn DN đang dùng** | DGGD_361 (AC22) |
| TEST-THANG-DB | Mở rộng · Hàng tháng · Đang bán · 3 người · 1.000 | 0 | DGGD_363 (cặp với TEST-NAM-NB) |
| TEST-NAM-NB | Mở rộng · Hàng năm · **Ngừng bán** · 3 người · 12.000 | 0 | DGGD_363 |
| TEST-NAM-10000 | Mở rộng · Hàng năm · Đang bán · 3 người · 10000 | 0 (tạo trong case) | DGGD_368 (QT03: không nhân 12) |
| TEST-THANG-1000 / TEST-NAM-1000 | Hàng tháng / Hàng năm · Đang bán · 1 người · 1.000 (cùng điểm) | 0 | DGGD_369 |
| TEST-THANG-A / TEST-NAM-A | Hàng tháng · 1.000 · 3 người / Hàng năm · 12.000 · 3 người · Đang bán | 0 | DGGD_370 (sửa gói tháng không đổi gói năm) |
| TEST-VE-0 | Đang bán · 1 người · 1.000 → 0 | 0 | DGGD_375 |
| TEST-TU-0 | Đang bán · 1 người · 0 → 1.000 | 0 | DGGD_376 |
| TEST-1200000 | Cơ bản · Hàng tháng · Đang bán · 1 người · 1200000 | 0 (tạo trong case) | DGGD_377 |
| TEST-D1 / TEST-D999 / TEST-D1000 / TEST-D10000 | Hàng tháng · Đang bán · 1 người · điểm 1 / 999 / 1000 / 10000 | 0 | DGGD_378 |
| TEST-BIEN-MAX | Cơ bản · Hàng tháng · Đang bán · 1 người · 2147483647 | 0 (tạo trong case) | DGGD_379 (GA-02) |
| TEST-2NGUOI | Cơ bản · Hàng tháng · Đang bán · 2 người · 500 | 0 (tạo trong case) | DGGD_380 |
| TEST-10NGUOI | Mở rộng · Hàng tháng · Đang bán · 10 người · 1200000 | 0 (tạo trong case) | DGGD_381 |
| TEST-DOI-NGUOI | Hàng tháng · Đang bán · 1.000 · Số người dùng 3 → 5 | 0 | DGGD_382 |
| TEST-0D-3NGUOI | Đang bán · Điểm 0 · 3 người | 0 | DGGD_383 |
| TEST-0NGUOI | Cơ bản · Hàng tháng · Đang bán · **0 người** · 1000 | 0 (tạo trong case) | DGGD_391 (nhóm B, Q-01(c) — ĐO & GHI) |
| TEST-TRAN-TONG | Mở rộng · Hàng tháng · Đang bán · 3 người · 2147483647 | 0 (tạo trong case) | DGGD_392 (nhóm B, GA-02 — ĐO & GHI) |

**Chiến lược tenant isolation (BẮT BUỘC — hard gate `multi-tenant-isolation`):** (1) dữ liệu **tách theo workspace**: DN-A / DN-B (cùng gói) và DN-X (gói khác) trong workspace khác nhau, mỗi chủ DN đăng nhập **tài khoản riêng**; (2) **negative cross-tenant:** sau đặt lại, đối chiếu **số dư từng DN trước / sau** — chỉ DN trong gói thay đổi, DN-C / D / X giữ nguyên; chủ DN-X / DN-C **không** nhận chuông / đẩy nào; chủ DN-A **không** thấy "Số dư điểm GOni của ‹DN khác›"; (3) nội dung PU-01 mang **đúng tên + số của DN mình** (không lẫn DN khác); (4) chủ nhiều DN (DN-M): thông báo tên đúng từng DN; (5) tránh rò rỉ: không dùng chung tài khoản chủ DN giữa các case, không để phiên chủ DN-A mở khi kiểm chủ DN-B.

**Tài khoản admin:** A1 (có "Quản lý gói dịch vụ"), A2 (**không** có quyền — PQ1), A3 (có quyền, phiên thứ hai — race / xoá chéo AC29), A4 vai trò chỉ-xem nếu tồn tại (Q-17).
**Chủ DN — 5 trạng thái thông báo (E6):** đang xem app / không xem / đã tắt đẩy loại này / chưa cấp quyền thông báo trình duyệt / đăng nhập DN khác; kèm thiết bị nhận đẩy.
**Công cụ:** E5 (xem số dư DN — màn Khách hàng › Doanh nghiệp quyền "Xem điểm GOni", ADM-004) · E7 (fault-injection lỗi ở DN thứ 3 + offline) · E8 (giờ 23:00, cửa sổ 5 phút).

**Thứ tự chạy gợi ý (tiêu hao chạy cuối):** (A) hiển thị / validation không đụng số dư: P1, P2, P6 phần hiển thị, P7 phân quyền, P8 a11y; (B) đặt lại **một chiều có reset seed**: P3; (C) atomic / đồng thời / 356 DN: P4; (D) thông báo: P5; (E) E2E gộp + regression + exploratory: P8.

### 3.3 Automation

`projectConfig.qa.automation` **chưa cấu hình** (không Playwright / REST-assured / Karate) → **Phase 4/5 bỏ qua**, chỉ design. Case ổn định (biên Điểm 0 / 1 / lớn, hộp thoại xác nhận chữ, định dạng số, hiển thị thẻ, công thức tăng / giảm) ghi `Automation candidate` ở Note (GA-13). `reportEvidence`: mọi case Pass cần screenshot (+ ảnh số dư trước / sau cho case đặt lại).

### 3.4 Cần Dev / phụ thuộc (INTAKE §10) — chặn thực thi, KHÔNG chặn design

Xem số dư DN (ADM-004 — Q-05) · fault-injection lỗi ở DN thứ k (Q-08) · gọi trực tiếp bỏ xác nhận + mã lỗi (Q-07) · nguồn dữ liệu /plan (CH-ADM-034 — Q-09) · seed 356 DN + chủ DN + kênh đẩy (Q-14, Q-21) · giao dịch điểm (Q-04) · chạy migration (AC37) · giới hạn lưu (CH-ADM-031 — Q-02).

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

- **Test-DESIGN (plan + case) bắt đầu ngay** (shift-left — quyết định Hồng 12/12); chỉ **thực thi** chờ điều kiện dưới.
- **Build:** ADM-003 triển khai ở môi trường test (Dev "Chưa giao", Status "Chờ dev" — A003:27, :31); feature flag (nếu có) bật.
- **ADM-004** (số dư DN + cách xem số dư): có trong build + biết cách xem (Q-05 / GA-05) — **điều kiện cứng** cho toàn Luồng phụ 02 (AC11–AC19, AC26, AC30–AC36, ≈ 40–55 case thực thi). Chưa có → các case đó `Blocked (Chờ Q-05)`, không đổi Expected; chỉ chạy được nhánh ADM-003-only (`A003:555`) nếu Dev có cờ.
- **ADM-006** (trừ điểm / chặn hết điểm): **không** là điều kiện chạy ADM-003, nhưng vế QT02 ("DN số dư 0 không dùng được Goni") và QT15 ("bật trừ chỉ sau khi mọi gói Đang bán > 0") **chưa kiểm được** → ghi nhận; **chặn sign-off** phần tham chiếu chéo (không chặn design).
- **ADM-001** (màn Gói dịch vụ — chưa có đặc tả): regression R1 dựa REPORT.html + bản dev; chặn sign-off R1 nếu hành vi cũ không có chuẩn.
- **Dữ liệu / công cụ:** seed mục 3.2 (≥ 5 DN × số người dùng khác nhau, DN-X workspace khác, 5 trạng thái chủ DN, 356 DN Free); fault-injection (Q-08); tài khoản A1 / A2 / A3.
- **Điều kiện thực thi đã biết sau Phase 3 (chặn lúc CHẠY, không chặn design, không đổi Expected):**
  - **Q-05 / GA-05 — môi trường có ADM-004:** cần bản có ADM-004 để **xem số dư DN** (E5: Khách hàng › Doanh nghiệp, quyền "Xem điểm GOni"). Thiếu → toàn bộ case đặt lại số dư (hộp thoại xác nhận, P3, P4, P5, P7 case số dư, P8 case E5) = `Blocked (Chờ Q-05)`; không có số dư thì không đối chiếu được công thức / phạm vi / PU-01.
  - **Q-08 / GA-07 — cần Dev hỗ trợ fault-injection:** ép lỗi hệ thống ở DN thứ k (AC17 / TB-02 sau xác nhận, atomic) + offline sau xác nhận. Thiếu → các case atomic / lỗi giữa chừng `Blocked (Chờ Q-08)`; `Blocked` **không** = Pass, nên gate `data-integrity` chưa sign-off được (mục 4.2).
  - **GA-17 — chụp baseline UI TRƯỚC khi cài bản có ADM-003:** hồi quy R1 (màn Gói dịch vụ: tạo / sửa / xoá gói không đổi điểm vẫn như cũ, chặn xoá khi còn DN dùng — INTAKE §11; ADM-001 chưa có đặc tả) đối chiếu **ảnh baseline của bản trước ADM-003**. Phải chụp ảnh các màn / thao tác R1 **trước khi** Dev cài bản có ADM-003 — cài rồi thì không còn baseline. **Thiếu baseline → R1 không có chuẩn → chặn sign-off R1.** (GA-17 mới từ Phase 3 — **đã duyệt (Hồng 2026-12-12)**; case hồi quy R1–R4 + R6 phụ thuộc tính phủ, nhưng vẫn cần baseline lúc chạy.)
- **4 câu Dev còn Mở** (CH-ADM-031…034) trả lời **hoặc** GA-02 / GA-07 / GA-08 áp (không chặn chạy).

### 4.2 Exit (sign-off) — từ `projectConfig.qa.exitCriteria`

- **AC coverage = 100%:** AC01…AC39 mỗi AC ≥ 1 case nhóm A **không Chờ toàn phần**; 14 Quy tắc hiện hành + 11 Ngoại lệ (theo bước) + PU-01 + TB-01…TB-04 ≥ 1 case. Case `Chờ` **không tính phủ**.
- **Blocking severity pass = 100%** (Quy tắc 07 / 08 / 10 / 12, AC12–AC19, AC24–AC26, AC30–AC36, AC38–AC39 + case `Gate:`); **0 defect Critical mở**.
- **Evidence đầy đủ** cho mọi case Pass (screenshot; số dư trước / sau từng DN).
- **3 hard gate phải qua cả 3 (Hồng giữ 12/12):**
  - **`data-integrity`:** mọi case nhóm A ghi `Gate: data-integrity` Pass — công thức tăng / giảm / bằng (AC12, AC13), phạm vi (AC15, AC16), **atomic (AC17 — Pass thật cần fault-injection, `Blocked` ≠ Pass)**, nhấp đúp (AC38), 356 DN (AC39), không đặt lại khi chỉ sửa trường khác (AC09, AC10), bất biến GA-06 sau đồng thời; **0 trường hợp số dư sai / lệch / lưu nửa vời** (Critical).
  - **`cross-service-e2e`:** **≥ 1 case Pass E2E đủ chuỗi** admin (sửa điểm + xác nhận) → số dư DN (E5) → /plan hiện điểm mới ≤ 1 phút → chuông + đẩy PU-01 → bấm → /goni (case gộp P8 + P5 / P6).
  - **`multi-tenant-isolation`:** AC26 + case DN-X / DN-C / DN-D Pass; **0 rò** số dư / thông báo giữa DN.
- **Hồi quy R1 cần baseline UI (GA-17):** không có ảnh baseline chụp **trước khi** cài bản có ADM-003 → R1 không có chuẩn → **chặn sign-off hồi quy R1** (mục 4.1).
- **Không còn `Blocked` ở case nhóm A hard gate** (Q-05 / Q-08 chưa có môi trường → không sign-off, chỉ báo "design xong").
- **BA / Dev trả lời khác một GA** → rà lại nhóm case ở mục 1.4 **trước** sign-off. Phần chờ ADM-006 / ADM-001 chặn sign-off các vế tham chiếu chéo.

## 5. Rủi ro / lane

- **Lane:** **high-risk** (6 flag ≥ 4; không phụ thuộc hard gate) — `wiki/RISK_LANES.md` § QA.
- **Hard gates chạm (3, Hồng giữ 12/12):** `data-integrity` (đọc chặt rubric "số dư": ghi đè số dư DN, không hoàn tác) · `cross-service-e2e` (admin → số dư → /plan → chuông / đẩy → /goni; diễn giải) · `multi-tenant-isolation` (đặt lại chỉ đúng DN / chủ DN chỉ nhận của mình; diễn giải theo A003:479-480). Flag thêm: `security-test`, `regression-scope`, `flaky-risk`.

| # | Rủi ro | Mức | Ứng phó trong plan |
|---|---|---|---|
| RK-01 | **Ghi đè số dư sai** (công thức × người dùng, tràn số, sai phạm vi, đụng mua lẻ / khoản chờ) — không hoàn tác, chỉ còn Nhật ký | Cao | P3 lõi; GA-01 / 02 / 03 / 06; số dư trước-sau từng DN (E5) |
| RK-02 | **Đặt lại nửa vời** (lỗi giữa chừng, nhấp đúp, race 2 admin) | Cao | P4; GA-06 / 07; fault-injection (Q-08); P8 exploratory |
| RK-03 | **Bypass hộp thoại xác nhận** / thiếu kiểm quyền ở tầng ghi | Cao | AC18 (UI) P4; P7; API `Chờ Q-07` |
| RK-04 | **Rò thông báo giữa DN** / gộp sai DN | Cao | P3 (AC26) + P5; DN-X / DN-M |
| RK-05 | **/plan không khớp admin** (cache / nguồn khác) | Trung bình–Cao | P6; GA-08; Q-09 |
| RK-06 | **ADM-004 chưa có** (Q-05) → không chạy được Luồng phụ 02 / không xem số dư DN (E5) | Cao | Entry 4.1: môi trường PHẢI có ADM-004; `Blocked (Chờ Q-05)`; viết đủ case |
| RK-07 | **Chưa có thiết kế**; bản dev còn toast thành công | Trung bình | GA-15; PC-SP-01 → kỳ vọng đúng spec là không toast |
| RK-08 | **4 câu kỹ thuật còn Mở** (CH-ADM-031…034), mã lỗi chưa chốt | Trung bình | GA-02 / 07 / 08; Error Code trống |
| RK-09 | **QT07 vs QT05 "căng nhau"** (A003:289) — BA ghi nhận có chủ đích, không phải bug | Trung bình | P8 exploratory giảm điểm / tăng điểm |
| RK-10 | **Thông báo đẩy phụ thuộc quyền trình duyệt** (flaky) | Trung bình | P5; GA-10; E6 |
| RK-11 | **Mất baseline UI hồi quy R1** — Dev cài bản có ADM-003 trước khi QA chụp ảnh bản cũ (GA-17) → R1 không có chuẩn, chặn sign-off R1 | Trung bình–Cao | Mục 4.1: chụp baseline **trước** khi cài; ghi build bản trước; P8 R1 |
| RK-12 | **Thiếu fault-injection (Q-08)** → atomic AC17 không Pass được, `Blocked` ≠ Pass → gate `data-integrity` chưa sign-off | Cao | Mục 4.1: Dev hỗ trợ ép lỗi ở DN thứ k; P4; Entry cứng trước khi chạy |

## 6. Liên kết

- Intake: `wiki/qa/intake/INTAKE-ADM-003.md` · Brief orchestrator: `wiki/qa/features/ADM/_brief-orchestrator.md` · **Brief writer: `wiki/qa/test-cases/_parts-ADM-003/BRIEF.md`**
- Test cases: `wiki/qa/test-cases/ADM-003.md` (đã gộp: 358 case, A 261 / B 97) · ID-MAP: `wiki/qa/test-cases/_parts-ADM-003/ID-MAP.md` · part: `wiki/qa/test-cases/_parts-ADM-003/ADM-003-P<n>.md`
- Test runs: `wiki/qa/test-runs/ADM-003_*.md`
- Spec: `wiki/qa/features/ADM/_src/A003.md` (symlink ASCII → `tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 003 - …md`)
- FEAT: không có (bỏ qua row 4.4)

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-12-12 | QA (qa-test-planner) | Tạo TP-ADM-003 từ INTAKE-ADM-003 + đặc tả v1.2: 8 part (tách P7 intake thành P7 + P8), 39 AC đánh mã AC01…AC39, ma trận chủ Quy tắc / Ngoại lệ (theo bước) / PU-01 / toast, test data + chiến lược tenant isolation, Entry / Exit (3 hard gate, chờ ADM-004 / 006 / 001 / build), RK-01…RK-10, automation = chưa cấu hình. |
| 2026-12-12 | QA (qa-test-planner) | Đồng bộ với ADM-003.md đã gộp: số case thực tế 358 (A 261 / B 97, bảng part + thống kê Chờ); ID không đánh lại; sửa seed P-MR-T = đúng 5 DN (DN-A, DN-B, DN-N1…N3), liệt kê DN ngoài seed (C, D, E, X) + biến thể thay DN-N1 (F, G, L, R, S1, S2) + H, K, M, N; quy ước A1/A2/A3 = admin, "chủ DN-A…", phân biệt DN-N vs DN-N1…N3; đính chính Quy tắc 03 `A003:268` hiện hành (BRIEF dòng 17 sai); thêm điều kiện thực thi Q-05, Q-08, GA-17 (baseline UI trước khi cài, chặn R1) vào Entry / Exit / rủi ro (RK-11, RK-12). |
| 2026-12-12 | QA (qa-test-planner, loop 1 sau review 89 — MF-3) | Bổ sung TP §3.2 các mã seed case đang dùng mà plan thiếu: DN-A0, DN-B0, DN-A', DN-B', DN-B2, DN-FR, DN-P1, DN-T, DN-Y, DN-Y1, DN-Y2 (mục (e)); gói P-0U, P-1DN, P-DEL, nhóm "QA …" (bảng Gói); bảng "TEST-…" của P6 (19 dòng = 24 tên gói, mục (e); số "21" ghi trước đây là sai, sửa ở loop 1b); cập nhật cột "Dùng cho" của P-0D / P-MR-N / P-NB / P-FREE. Mỗi mã đối chiếu dòng case trong ADM-003.md; không sửa case. `status` giữ Draft, chú thích "design đã review 89 loop-back, đang sửa loop 1; chưa thực thi" (SF-9: chuyển Ready khi đóng loop). |
| 2026-12-12 | QA (qa-test-case-writer, loop 1b sau re-review 91/100 pass) | SF-L1-6: `status` Draft → **Ready** (design review 91/100 pass loop 1; chưa thực thi). SF-L1-5: sửa số gói "TEST-…" ở dòng lịch sử loop 1 thành 19 dòng = 24 tên (đếm lại bảng mục 3.2 (e)). Không đổi phạm vi, part, seed. |
| 2026-12-12 | QA (qa-test-case-writer, ghi nhận quyết định duyệt GA) | Hồng 2026-12-12: **GA-17 đã duyệt** (hồi quy "giữ nguyên" = khớp ảnh baseline bản trước ADM-003 → 13 case hồi quy tính phủ), **GA-16 chờ BA** ([DGGD_297] vẫn KHÔNG tính phủ). Cập nhật chú thích frontmatter `status` + ghi chú GA-17 ở mục dữ liệu / môi trường (baseline vẫn bắt buộc chụp trước khi cài). Không đổi phạm vi, part, seed, Entry / Exit. |
