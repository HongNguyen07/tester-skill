---
id: TP-ADM-004
feature: ADM-004 (không có FEAT spine — nguồn = đặc tả ADM-004 v1.1 trong tailieu/Gopany-App/ + INTAKE-ADM-004)
caseCode: CDGG
createdBy: QA
createdAt: 2026-12-12
status: Ready          # Draft | Ready | Executing | Signed-off — Ready: design review pass 91 (`wiki/qa/reviews/REVIEW-ADM-004.md`, loop 0) + đã dọn should-fix 12/12/2026 (358 case: A 270 / B 88, ADM-004.md); GA-17…GA-29: Hồng 2026-12-12 duyệt GA-17/18/19/20/22/23/24/26/27/28/29, GA-21/25 (đổi kỳ vọng) chờ BA; chưa thực thi (chưa có build, CT-* — Q-05)
lane: high-risk
platforms: [Gopany Admin web (admin.gopany.test, desktop), app khách (Chrome + thiết bị di động) chỉ để nhận PU-01 và bấm mở trang Goni]
parts: [P1, P2, P3, P4, P5, P6, P7, P8, P9]
---

# TP-ADM-004: Test Plan — [ADM-004] Cấp điểm GOni theo gói

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md`, không có `.project-config.yml` → config inline (`wiki/qa/features/ADM/_brief-orchestrator.md` §1; discipline QA black-box; **automation = chưa cấu hình**, chỉ đánh dấu candidate). AC-source =
> - Đặc tả `ADM - 004 - Cấp điểm GOni theo gói - thanhnt - 12-12-2026.md` (v1.1, Status "Chờ dev", Dev "Chưa giao", 626 dòng; đọc qua `wiki/qa/features/ADM/_src/A004.md`, trích `A004:<dòng>`): Luồng chính + luồng phụ 1a–1f, 3a, ngoại lệ `:105-195`; Luồng phụ 01–06 `:216-280`; Ngoại lệ 01–08 `:288-295`; **Quy tắc 01–15** `:305-329` (Quy tắc nn ở dòng 304+nn cho nn ≤ 10; QT11–15 ở `:325-329`); Trạng thái `:339-358`; Dữ liệu 8A–8C `:366-407`; UI 10A–10I `:425-511`; **36 tiêu chí nghiệm thu** mục 11 `:518-569`; Ngoài phạm vi `:575-582`; Hiệu năng `:607-613`; Triển khai `:619-626`. Mục 8D / 9 = N/A (không contract API); **không có thiết kế** (`A004:427-433`).
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-ADM-004.md` — Quy tắc §2.1, AC §2.2, vế không AC §2.3 (N1–N13), flag / lane §3, Đ-01…Đ-22 §4.1, vênh V-01…V-10 §4.2, ảnh hưởng chéo X-01…X-08 §4.3, môi trường / ma trận workspace §5, black-box vs cần Dev §6, hồi quy R1–R7 §7, **Q-01…Q-20 §8**, **GA-01…GA-16 §9**, rủi ro §10. Plan này **không chép lại**, chỉ trỏ (`INTAKE §n`).
> - **Mã AC:** spec mục 11 là checkbox không số → plan dùng **AC01…AC36 theo đúng thứ tự dòng `A004:518-569`** do intake gán (bảng ở mục 1.3). **Case Trace theo `AC<nn>`; nguồn trích vẫn là `A004:<dòng>`.** Đừng nhầm `TB-01…03` (toast) với nhãn nào khác.
>
> **Vì chưa có FEAT:** bỏ bước verify `owners.qa` / `status.qa`, KHÔNG tick FEAT §4.4; không git (parent lo).

## 0. Quyết định của Hồng (12/12/2026, sau Phase 1) — áp dụng cho plan + Phase 3

1. **Gate high-risk → shift-left Phase 2–3**: viết plan + case theo spec hiện hành; case phụ thuộc Q chặn viết đủ bước + dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ"; Q gửi BA song song; không thu hẹp phạm vi. Q chặn rộng (Q-01…Q-10) đã có GA → case **tính phủ có điều kiện** (điều kiện ghi ở Note), **không `Chờ` hàng loạt**.
2. **Giữ 4 hard gate:** `data-integrity` + `security-test` + `cross-service-e2e` + `multi-tenant-isolation` (ADM-004 chạm cả 4). **Sign-off cần qua cả 4** (mục 4.2).
3. **Chia đợt:** đợt 1 = ADM-002 + ADM-003 (đã design xong, review 91 pass); **đợt 2 = ADM-004 + ADM-005** (dừng báo Hồng giữa đợt).
4. **Duyệt hết GA-01…GA-16** của INTAKE §9 — áp có điều kiện; case dùng GA ghi `GA-nn` ở cột Trace (sau BR / AC) + điều kiện ở Note; Expected viết như kết quả khẳng định (nhóm A nếu vế gốc có nguồn spec). BA / Dev trả lời khác một GA → rà lại các case thuộc nhóm ở mục 1.4 **trước** sign-off.
5. **Mã AC = AC01…AC36** (mục 1.3).

## 1. Scope

- **FEAT:** ADM-004 — hệ thống **tự cấp / hết hạn / đặt lại / cộng điểm GOni theo gói** cho **workspace** (số dư dùng chung, theo sự kiện thanh toán QR đã xác nhận và theo thời gian: mua gói, gia hạn sớm → khoản Chờ hiệu lực, hết kỳ → rơi về Miễn phí, Miễn phí đặt lại mỗi 30 ngày, thêm người dùng giữa kỳ); quản trị viên Gopany Admin **xem mục Điểm GOni + Lịch sử giao dịch**, **Điều chỉnh tay** (Cộng / Trừ, lý do bắt buộc) kèm PU-01 cho chủ doanh nghiệp, và **ô "Cộng Điểm GOni của gói"** trong hộp thoại Đổi gói; 2 quyền mới (A004:87-195, :216-280, :305-329).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, regression, exploratory, a11y, perf-smoke (**ĐO & GHI**), security (black-box qua UI, trong system). Gồm:

- **15 Quy tắc**, **6 luồng phụ + 3a**, **8 Ngoại lệ**, **36 AC** (AC01…AC36), **bảng trạng thái khoản điểm** (Hiệu lực · Chờ hiệu lực · Hết hạn, mục 7), **10 loại giao dịch + nhãn** (8B), **mục Điểm GOni + bảng Lịch sử** (10B), **hộp thoại Điều chỉnh** (10C), **quyền 10E**, **10H (8 điều không được làm)**, **PU-01** (10I), **toast TB-01…TB-03**, mục 15 (thời gian chạy tác vụ định kỳ), mục 16 (backfill / rollback). Test depth theo INTAKE §3: Happy / Edge / Error đủ trục trên + **thời gian** (giả lập ngày: biên 00:00, +30 ngày, tháng ngắn, gói năm) + **idempotency / atomic** + **phân quyền 5 vai trò** + **multi-tenant A / B** + **thông báo 4 trạng thái chủ DN** + migration backfill + regression R1–R7 + a11y + exploratory + perf-smoke.
- **Vế không có AC (→ nhóm A, Trace "Quy tắc nn" / "Ngoại lệ nn")** — INTAKE §2.3: QT01 (không đụng điểm mua lẻ, mỗi luồng 1 vế), QT03, QT07 (đặt ≠ cộng dồn), QT12 vế lý do ≤ 255 + hạn giữ nguyên, QT14 (giao dịch bất biến, đủ trường, Nhật ký), QT15, 10B, 10C, mục 15, mục 16, 10H (8 điều ở `A004:484-491` → mỗi điều ≥ 1 case phủ định; intake N12 ghi "9 điều" là đếm nhầm), NL06 vế nút ẩn + Nhật ký *Yêu cầu ghi* (N13), 3a vế gia hạn / đổi gói bật ô với gói 0 điểm (N9 → nhóm B nếu Expected chỉ suy ra).
- **Hard gate `data-integrity`:** số dư điểm = tài sản khách đã trả tiền, **RB05 "không lấy lại được"** (`DOC05:31`): (1) công thức Điểm / người × **số người dùng đã mua** (QT02), (2) cấp = **đặt**, không cộng dồn (QT07), (3) hết hạn đúng lúc, về 0, không sang kỳ / gói sau (QT04), (4) cấp một lần theo mã đơn + atomic với kích hoạt gói (QT06), (5) không âm (QT12 / RB06), (6) `Số dư sau` từng dòng giao dịch khớp cộng dồn, giao dịch bất biến (QT14), (7) backfill khi phát hành (mục 16). **Mọi sai số dư = Critical.**
- **Hard gate `security-test` (black-box qua UI):** 2 quyền mới × 3 phần tử (mục Điểm GOni / nút Điều chỉnh / ô Cộng điểm — 10E), kiểm quyền ở mọi thao tác (QT15), thu hồi quyền khi hộp thoại mở (NL06), lý do chứa thẻ markup / ký tự đặc biệt hiển thị như chữ thường ở lịch sử + push (**mô tả bằng lời, không payload**), không có đường UI sửa / xoá giao dịch. Gọi trực tiếp API khi UI ẩn nút = `Chờ Q-13` (cần contract Dev, CH-ADM-056 ⏳).
- **Hard gate `cross-service-e2e`:** thanh toán QR (xác nhận → kích hoạt gói → cấp điểm, cùng giao dịch) ↔ tác vụ định kỳ (hết kỳ, Free 30 ngày) ↔ Gopany Admin (mục Điểm GOni) ↔ PU-01 đến app khách ↔ bấm mở trang Goni. **≥ 1 case Pass E2E đủ chuỗi** (mục 4.2).
- **Hard gate `multi-tenant-isolation` (diễn giải — A004:553 "Phạm vi dữ liệu thay cho Multi-tenant Isolation"):** số dư thuộc **workspace**; điều chỉnh / đổi gói / cấp điểm chỉ đổi đúng workspace; chủ workspace khác không nhận PU-01; lịch sử không lẫn (AC25, AC26).
- **Hồi quy** R1–R7 (INTAKE §7), **exploratory + a11y + perf-smoke** (P9).

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — API cấp điểm, transaction + khoá theo mã đơn, tác vụ định kỳ, gộp thông báo 5 phút, kiểm quyền tầng ghi. QA chỉ kiểm hệ quả quan sát được qua UI (+ công cụ Dev ở mục 3.2 (g)).
- **A004 mục 12 `:575-582` (KHÔNG viết case):** điểm mua lẻ (**ADM-007**); số điểm mỗi tác vụ (**ADM-005**); trừ điểm khi dùng / chặn khi hết điểm / chuông 20% / **hiện số dư ở trang Goni** (**ADM-006**); luồng thanh toán QR (không có spec — QA chỉ dùng sự kiện giả lập CT-PAY); gói Enterprise tự chọn điểm; hoàn điểm khi hoàn tiền / huỷ gói. **Chỉ ghi nhận:** dòng "Dùng Goni" (ADM-006 sinh), nhãn ‹Loại tác vụ› (ADM-005) — kiểm hiển thị nếu có seed, không kiểm cơ chế trừ.
- **ADM-003 (đặt lại số dư khi sửa điểm gói):** case của ADM-003 (358 case, `ADM-003.md`). ADM-004 chỉ kiểm **hiện hữu của kết quả đó ở mục Điểm GOni** (nhãn "Cập nhật điểm gói", AC36, Free không đổi mốc) — thuộc P8, không lặp case DGGD.
- **ADM-002 (kỳ 1–12 tháng):** 429 case (`ADM-002.md`). ADM-004 chỉ dùng kỳ làm dữ liệu (hạn dùng = hết kỳ); R4 hồi quy ở P9.
- **Đánh giá bố cục / màu / khoảng cách** — không có thiết kế (`A004:431`): assert chữ nguyên văn + hành vi; "màu xanh / đỏ" kiểm bằng quan sát + ký hiệu +/− (GA-12).
- **Tải đa vùng**, kênh đẩy mobile native ngoài app khách (ghi nhận).
- **Chạy automation:** chưa cấu hình — Phase 4/5 bỏ qua; ca ổn định ghi `Automation candidate`.

### 1.3 Chia part cho qa-test-case-writer (Phase 3)

**9 part, 9 writer, mỗi part một file** `wiki/qa/test-cases/_parts-ADM-004/ADM-004-P<n>.md`; brief chi tiết cho writer ở `wiki/qa/test-cases/_parts-ADM-004/BRIEF.md`. INTAKE §11.1 gợi ý 8 part nhưng ước lượng **P2 50–60, P4 50–60, P5 55–65 vượt trần 55**; plan **dồn lại để mỗi part ≤ 55**: (a) tách "Thêm người + Đổi gói tay" khỏi "Free"; (b) gom toàn bộ toast / PU-01 / "không thông báo" về P7; (c) tách P8 cũ thành **P8 (xuyên nhóm chức năng)** và **P9 (hồi quy + a11y + exploratory + perf-smoke + E2E gộp)**. Ước tính **≈ 390–470 case** (điểm giữa ≈ 440; intake 380–440). **Trần cứng mỗi part = 55 case**; vượt → dừng, báo orchestrator, không tự đổi dải ID.

**Dải ID (mã theo part, không chồng; mỗi dải 70 số, trần 55 → dư ~15; ID gán tuần tự từ đầu dải):**

| Part | Tên | Dải ID | Ước số case | Thực tế (A + B, sau gộp) | Trần | File |
|---|---|---|---|---|---|---|
| **P1** | Cấp khi mua (luồng chính): công thức, đặt không cộng dồn, Hết hạn điểm cũ, gói 0 điểm, đơn chờ, gói năm, nâng / hạ cấp | `CDGG_001 – CDGG_070` | 46–55 | **25 + 7 = 32** | 55 | `ADM-004-P1.md` |
| **P2** | Idempotent + atomic + gia hạn sớm (khoản chờ) + hết hạn + trạng thái khoản điểm | `CDGG_071 – CDGG_140` | 46–55 | **28 + 7 = 35** | 55 | `ADM-004-P2.md` |
| **P3** | Gói Miễn phí (vào gói, đặt lại 30 ngày, rơi về Free) + phát hành / backfill / rollback | `CDGG_141 – CDGG_210` | 40–50 | **16 + 4 = 20** | 55 | `ADM-004-P3.md` |
| **P4** | Mua thêm / bớt người dùng + Đổi gói tay (ô "Cộng Điểm GOni của gói") | `CDGG_211 – CDGG_280` | 46–55 | **30 + 7 = 37** (29 từ part + [CDGG_247] thêm sau review, SF-6) | 55 | `ADM-004-P4.md` |
| **P5** | Điều chỉnh tay (hộp thoại, validation, giao dịch, Nhật ký, bấm đôi) | `CDGG_281 – CDGG_350` | 46–55 | **36 + 11 = 47** | 55 | `ADM-004-P5.md` |
| **P6** | Mục Điểm GOni + Lịch sử giao dịch (10B) + quyền (10E, QT15) + giao dịch bất biến (QT14) | `CDGG_351 – CDGG_420` | 44–55 | **41 + 13 = 54** | 55 | `ADM-004-P6.md` |
| **P7** | Thông báo: PU-01 + toast TB-01…03 + "không thông báo" (QT13) | `CDGG_421 – CDGG_490` | 44–55 | **36 + 8 = 44** (part 38; loại 424, 450 trùng) | 55 | `ADM-004-P7.md` |
| **P8** | Xuyên nhóm: multi-tenant, race, khoản chờ × sự kiện (Q-04), giao ADM-003 / ADM-005, mua lẻ, security đặc thù | `CDGG_491 – CDGG_560` | 42–55 | **41 + 9 = 50** | 55 | `ADM-004-P8.md` |
| **P9** | Hồi quy R1–R7 + a11y + exploratory + perf-smoke + E2E gộp (gate) | `CDGG_561 – CDGG_630` | 34–46 | **17 + 22 = 39** (part 18; loại 568 trùng) | 55 | `ADM-004-P9.md` |
| **Tổng** | | | **≈ 390–470** | **270 + 88 = 358** (9 part viết 360; loại 3 trùng hẳn; +1 case sau review — `_parts-ADM-004/ID-MAP.md`) | | `ADM-004.md` |

**Bảng AC (AC01…AC36 = thứ tự `A004:518-569`) → part chủ (mỗi AC đúng 1 part — 5 + 5 + 3 + 4 + 5 + 2 + 8 + 4 + 0 = 36 ✓):**

| AC | Dòng | Kịch bản rút gọn | Quy tắc / luồng | Part chủ | Q / GA |
|---|---|---|---|---|---|
| AC01 | `:518` | Mở rộng tháng 3 người (1.000/người), thanh toán 10:00 12/12/2026 → 3.000, hạn 11/01/2027; "Mua gói Mở rộng" +3.000 | QT02, 05, 07 | **P1** | GA-01 |
| AC02 | `:519` | Tạo đơn chưa thanh toán → số dư không đổi | QT05, 10H-1 | **P1** | |
| AC03 | `:520` | Gói năm 12.000/người, 1 người → 12.000 ngay, hạn hết năm | QT05 | **P1** | GA-01 |
| AC04 | `:521` | Free còn 50, mua Cơ bản 1.000 → "Hết hạn" −50 rồi "Mua gói" +1.000 → 1.000 | QT04, 07 | **P1** | GA-15 |
| AC05 | `:522` | Gói 0 điểm → số dư 0, "Mua gói" 0 điểm; mua lẻ còn nguyên | QT01, 3a | **P1** | Q-15 → GA-12 |
| AC06 | `:523` | Sự kiện xác nhận cùng đơn gửi 2 lần → 1 giao dịch "Mua gói" | QT06, NL08 | **P2** | GA-10, GA-16 |
| AC07 | `:524` | Lỗi ghi điểm (giả lập) → gói không kích hoạt; thử lại thành công thì có cả hai | QT06, NL01 | **P2** | GA-16 (⏳ CH-ADM-054) |
| AC08 | `:527` | Kỳ hết 12/01, còn 800; gia hạn 05/01 → tới 12/01 vẫn 800; 13/01 00:00 → "Hết hạn" −800, "Gia hạn" +3.000, hạn 12/02 | QT08, LP01 | **P2** | GA-01, GA-02, GA-05 |
| AC09 | `:528` | Kỳ hết không gia hạn → "Hết hạn" toàn bộ, rơi về Free, "Điểm gói Miễn phí" +200 | QT04, LP02 | **P2** | GA-02, GA-06 |
| AC10 | `:529` | Gói năm còn 5.000 lúc hết năm → về 0, không chuyển sang gói sau | QT04 | **P2** | GA-02 |
| AC11 | `:530` | Không chuông / push nào khi cấp, gia hạn, hết hạn | QT13 | **P7** | |
| AC12 | `:533` | Tạo workspace 10/12/2026 (Free 200/người, 1 người) → 200, hạn 09/01/2027 | QT09, LP03 | **P3** | GA-06 |
| AC13 | `:534` | Còn 50 tới 09/01/2027 → đặt lại 200 (không phải 250), hạn 08/02/2027 | QT09 | **P3** | GA-06 |
| AC14 | `:535` | Rơi về Free ngày 13/01 → chu kỳ từ 13/01, đặt lại kế tiếp 12/02 | QT09 | **P3** | GA-06 |
| AC15 | `:538` | Tùy chỉnh 5.000/người, 4 người, còn 2.000; thêm 2 người khi còn 15/30 ngày → 12.000, hạn không đổi | QT10, LP04 | **P4** | GA-05 |
| AC16 | `:539` | Bớt 1 người → số dư không đổi | QT10 | **P4** | |
| AC17 | `:542` | Đổi gói tay sang Mở rộng 3 người, ô **tắt** → gói đổi, số dư + hạn giữ nguyên, không giao dịch điểm | QT11, LP05 | **P4** | GA-03 |
| AC18 | `:543` | Đổi gói tay, bật ô → xem trước "… đặt thành 3.000 điểm, hết hạn ngày …"; lưu → "Hết hạn" điểm cũ, "Đổi gói Mở rộng (quản trị viên)" +3.000 | QT11 | **P4** | GA-04 |
| AC19 | `:544` | Điều chỉnh Cộng 500, lý do "Bù lỗi" → +500, hạn không đổi; lịch sử "Điều chỉnh: Bù lỗi" +500 kèm email QTV; Nhật ký có dòng | QT12, 14, LP06 | **P5** | Q-16 (đo & ghi) |
| AC20 | `:545` | Trừ 5.000 khi số dư 1.200 → "Số điểm trừ vượt số dư hiện có (1.200). Vui lòng nhập số nhỏ hơn." | QT12, NL07 | **P5** | GA-08 |
| AC21 | `:546` | Lý do trống → "Lý do không được để trống." | NL05 | **P5** | |
| AC22 | `:547` | Số điểm 0 hoặc 1.5 → "Số điểm không hợp lệ. Vui lòng nhập số nguyên từ 1." | NL04 | **P5** | Q-11 |
| AC23 | `:550` | Không quyền **Xem** → không thấy mục Điểm GOni | QT15, 10E | **P6** | GA-09 |
| AC24 | `:551` | Có Xem, không **Điều chỉnh** → không thấy nút Điều chỉnh, không thấy ô Cộng điểm khi đổi gói | QT15, 10E | **P6** | GA-09 |
| AC25 | `:554` | Điều chỉnh workspace A không đổi số dư B; chủ B không nhận PU-01 | QT03, multi-tenant | **P8** | |
| AC26 | `:555` | Mọi thành viên workspace A thấy cùng một số dư (trang Goni — ADM-006) | QT03 | **P8** | GA-11 (phần app `Chờ ADM-006`) |
| AC27 | `:558` | Điều chỉnh thành công → không toast; chủ không mở app nhận đẩy "Điểm GOni đã được điều chỉnh" · "‹Tên›: +500 điểm. Số dư hiện là 3.500 điểm." + chuông; bấm mở app.gopany.com/goni | QT13, PU-01 | **P7** | GA-13, GA-11 |
| AC28 | `:559` | Chủ đang mở app → chỉ chuông; âm thanh theo cấu hình | PU-01 | **P7** | |
| AC29 | `:560` | Đã tắt push loại này, hoặc chưa cấp quyền thông báo → chỉ chuông | PU-01 | **P7** | Q-12 (công tắc ở đâu) |
| AC30 | `:561` | Hai lần điều chỉnh +500, −200 trong 5 phút → một thông báo "+300 điểm. Số dư hiện là …" | PU-01 gộp | **P7** | GA-07 |
| AC31 | `:562` | Lỗi hệ thống khi điều chỉnh → toast TB-02, tự tắt 8 giây, dữ liệu còn nguyên | NL03 | **P7** | |
| AC32 | `:563` | Lỗi hệ thống khi đổi gói → toast TB-01 | NL03 | **P7** | |
| AC33 | `:564` | Mất quyền khi hộp thoại mở → toast TB-03, hộp thoại đóng | NL06 | **P7** | Q-19(d) |
| AC34 | `:567` | Bấm **Điều chỉnh** hai lần liên tiếp → một giao dịch | idempotency | **P5** | Q-19(e) |
| AC35 | `:568` | Goni trừ điểm đúng lúc QTV trừ tay → không âm; lần trừ tay thiếu số dư bị Ngoại lệ 07 | QT12, RB06 | **P8** | GA-10 (cần ADM-006 / CT-SEED) |
| AC36 | `:569` | Sửa Điểm GOni của gói (ADM-003) khi workspace có khoản chờ → khoản chờ giữ số cấp lúc thanh toán, không bị đặt lại | QT08 × RB04 | **P8** | GA-05 |

**Quy tắc / Ngoại lệ / luồng / 10x → part chủ (mỗi mục đúng 1 part; mục tách theo vế ghi rõ từng vế đúng 1 part):**

| Mục | Part chủ | Ghi chú phạm vi |
|---|---|---|
| **Quy tắc 01** (không đụng điểm mua lẻ) | Theo luồng: mua / 3a **P1** (AC05) · hết hạn **P2** · Free đặt lại **P3** · thêm người + đổi gói tay **P4** · điều chỉnh **P5** | Mỗi vế 1 case; cần seed mua lẻ (CT-SEED, ADM-007 chưa có spec) — không có → Round `NA`. Tổng hợp chuỗi 1 DN = P8 (10H-7) |
| **Quy tắc 02** (Điểm/người × số người dùng ĐÃ MUA, không phải thành viên đang có) | P1 | Ví dụ 3 × 1.000, 5 × 5.000; DN-MUA4, DN-MUA5 |
| **Quy tắc 03** (số dư thuộc workspace, thành viên dùng chung) | P8 | Vế hiển thị ở Admin; vế trang Goni = `Chờ ADM-006` (GA-11) |
| **Quy tắc 04** (hết hạn đúng lúc kỳ kết thúc / bị thay gói) | P2 vế hết kỳ + "không chuyển sang kỳ / gói sau"; **P1** vế "bị thay bằng gói khác" qua mua (AC04, V-07); **P4** vế đổi gói tay bật ô | V-01 / Q-03 → GA-03: đổi gói tay ô tắt giữ nguyên (P4) |
| **Quy tắc 05** (cấp một lần, ngay khi thanh toán xác nhận; không cấp lúc tạo đơn) | P1 | AC01–AC03; 10H-1 |
| **Quy tắc 06** (atomic + một lần theo mã đơn) | P2 | AC06, AC07, NL01, NL08; mỗi loại đơn (mua / gia hạn / thêm người) có mã đơn riêng |
| **Quy tắc 07** (đặt ≠ cộng dồn) | P1 (mua); P4 (ngoại lệ thêm người = cộng) | |
| **Quy tắc 08** (gia hạn sớm → Chờ hiệu lực) | P2 | AC08; tổ hợp khoản chờ × sự kiện khác = P8 (Q-04) |
| **Quy tắc 09** (Free: đặt lại mỗi 30 ngày) | P3 | AC12–AC14 |
| **Quy tắc 10** (thêm người cộng đủ; bớt không trừ) | P4 | AC15, AC16; 10H-4 |
| **Quy tắc 11** (ô "Cộng Điểm GOni của gói") | P4 | AC17, AC18; quyền thấy ô = P6 (AC24) |
| **Quy tắc 12** (điều chỉnh: Cộng / Trừ, nguyên ≥ 1, lý do ≤ 255, chỉ điểm theo gói, hạn giữ, không âm) | P5 | AC19–AC22, AC34; lý do 254 / 255 / 256 |
| **Quy tắc 13** (chỉ điều chỉnh tay gửi PU-01; mọi luồng khác không thông báo) | P7 | AC11, AC27–AC30; 10H-8 |
| **Quy tắc 14** (giao dịch: đủ trường, không sửa / xoá; Nhật ký) | **P6** vế giao dịch (đủ trường, `Số dư sau` khớp cộng dồn, không UI sửa / xoá, nguồn); **P5** vế Nhật ký của điều chỉnh (AC19); **P4** vế Nhật ký của đổi gói tay (đo & ghi Q-16) | |
| **Quy tắc 15** (2 quyền mới, kiểm ở mọi thao tác) | P6 | AC23, AC24, 10E; gọi thẳng khi UI ẩn = `Chờ Q-13` |
| **Trạng thái (mục 7)** | P2 các dòng "→ Chờ hiệu lực", "Chờ → Hiệu lực", "Hiệu lực → Hết hạn (hết kỳ / thay gói / 30 ngày)"; dòng "Hiệu lực → Hiệu lực" thuộc part của sự kiện (P4 thêm người, P5 điều chỉnh, P8 đặt lại theo gói ADM-003, trừ khi dùng = `Chờ ADM-006`) | |
| **Luồng chính 1–6** | P1 | |
| **LP01 / LP02** | P2 | |
| **LP03** | P3 | |
| **LP04 / LP05** | P4 | |
| **LP06** | P5 | |
| **3a** (Điểm/người = 0) | P1 nhánh mua (AC05); nhánh gia hạn **P2**, đổi gói bật ô **P4** (N9 → nhóm B nếu Expected chỉ suy ra; vế số dư 0 + "Hết hạn" + hạn của nhánh đổi gói có chữ `A004:143` "cấp điểm như bước 3–5" → [CDGG_247] nhóm A, GA-29 đã duyệt 12/12) | |
| **Ngoại lệ 01** (5a lỗi ghi điểm) | P2 | AC07 |
| **Ngoại lệ 02** (Huỷ / Esc / ×) | 1e3a hộp thoại Đổi gói **P4**; 1f3a hộp thoại Điều chỉnh **P5** | |
| **Ngoại lệ 03** (lỗi hệ thống / mất kết nối) | P7 (TB-01, TB-02; AC31, AC32); P4 / P5 chỉ ghi Trace | |
| **Ngoại lệ 04 / 05 / 07** | P5 | AC22, AC21, AC20 |
| **Ngoại lệ 06** (mất quyền) | **P7** vế toast TB-03 + hộp thoại đóng (AC33); **P6** vế nút ẩn + Nhật ký *Yêu cầu ghi* (N13, Q-16 / Q-13) | |
| **Ngoại lệ 08** (sự kiện lần 2) | P2 | AC06 |
| **8B nhãn giao dịch** (10 loại) | Mỗi loại ở part sinh ra nó: Mua gói **P1**; Gia hạn / Hết hạn **P2**; Điểm gói Miễn phí / Đặt lại gói Miễn phí **P3**; Thêm ‹n› người dùng / Đổi gói ‹Tên› (quản trị viên) **P4**; Điều chỉnh: ‹lý do› **P5**; Cập nhật điểm gói + ‹Loại tác vụ› (Dùng Goni) **P8** | P6 kiểm **bố cục bảng**, không lặp nhãn |
| **10B bảng lịch sử** (6 cột, sort, filter, 20 dòng, màu, rỗng, lỗi tải) | P6 | DN-LON, DN-TRONG |
| **10C hộp thoại** | Hộp thoại Điều chỉnh **P5**; ô trong Đổi gói **P4** | |
| **10D** (không toast thành công) | P7 vế bảng tổng; mỗi part ghi "không hiện toast" ở Expected bước lưu của mình | PC-SP-01 / GA-13 |
| **10H** (8 điều cấm; intake ghi "9") | 1 → P1 · 2 → P2 · 3 → P1 · 4 → P4 · 5 → P2 · 6 → P6 · 7 → P8 · 8 → P7 | Mỗi điều ≥ 1 case phủ định |
| **PU-01 (10I)** | P7 | AC27–AC30 |
| **Mục 15** (hiệu năng / thời gian) | Dung sai tác vụ định kỳ + dồn 00:00: P2 (hết kỳ), P3 (Free); độ trễ "số dư cùng lúc màn thanh toán" + mở lịch sử nhiều dòng: **P9 perf-smoke** (ĐO & GHI) | GA-02 |
| **Mục 16** (backfill, rollback) | P3 | GA-14 |
| **Ảnh hưởng chéo X-02 (ADM-003) / X-03 (ADM-005)** | P8 | |
| **Hồi quy R1–R7, a11y, exploratory, E2E gộp** | P9 | Part khác chỉ ghi Note điểm giao |

**Quy tắc sở hữu:** một part giữ — viết + tính phủ; part khác chỉ ghi Trace, **không viết lại, không tham chiếu theo ID của part khác** (ID chỉ ổn định sau gộp). Dữ liệu seed dùng chung (mục 3.2): mỗi part chỉ dùng **mã seed có trong bảng**; cần mã mới → ghi ở mục "Seed mới đề xuất" cuối file part, orchestrator merge vào plan.

**Part chịu hard gate / flag · dữ liệu · Q-GA liên quan (writer part nào đọc dòng của mình):**

| Part | Gate / flag | Dữ liệu chính (mục 3.2) | Q / GA liên quan |
|---|---|---|---|
| **P1** | **`data-integrity` (lõi)**, `cross-service-e2e`, `flaky-risk` | DN-MUA1…MUA7, DN-MOI, G-MR-T / G-CB / G-NAM / G-TC / G-0D, CT-PAY | Q-01 → **GA-01**, Q-10 → **GA-15**, Q-05 → **GA-10**, Q-15 → GA-12 |
| **P2** | **`data-integrity` (lõi)**, `cross-service-e2e`, `flaky-risk` | DN-GH1…GH2, DN-HET1…HET7, DN-ID1…ID3, DN-AT1…AT2, CT-PAY / CT-CLOCK / CT-JOB / CT-FAULT / CT-VIEW | Q-01 → GA-01, Q-04 → **GA-05**, Q-05 → GA-10, Q-06 → **GA-02**, Q-07 → **GA-16**, Q-10 → GA-15 |
| **P3** | **`data-integrity`**, `cross-service-e2e`, `flaky-risk` | DN-FREE0…FREE6, DN-BF1…BF5, CT-CLOCK / CT-JOB / CT-REL | Q-05 → GA-10, Q-06 → GA-02, Q-08 → **GA-06**, Q-09 → **GA-14** |
| **P4** | **`data-integrity`**, `security-test` (ô Cộng điểm), `regression-scope` (hộp thoại Đổi gói) | DN-TC1…TC5, DN-DG1…DG7, A1 / A2 / A4 | Q-02 → **GA-04**, Q-03 → **GA-03**, Q-04 → GA-05, Q-13 → GA-09, GA-13 |
| **P5** | **`data-integrity`**, `security-test` | DN-DC1…DC10, A1 | Q-11 → **GA-08**, Q-16, Q-19, GA-13 |
| **P6** | **`security-test` (lõi)**, `regression-scope` | DN-QUY1…QUY2, DN-LON / LON20 / LON21 / TRONG, A1…A6 | Q-13 → **GA-09**, Q-14, Q-15 → **GA-12**, Q-16 |
| **P7** | **`cross-service-e2e`**, **`multi-tenant-isolation`**, `flaky-risk` | DN-TB1…TB4, DN-GOP1…GOP4, DN-ER1…ER2, DN-NT1…NT5, DN-OW1, chủ DN-… (OWN-1…4) | Q-12 → **GA-07**, Q-17 → **GA-11**, GA-13, Q-19 |
| **P8** | **`multi-tenant-isolation` (lõi)**, `data-integrity`, `security-test` | DN-WA, DN-WB, DN-CHO1…CHO7, DN-RB1…RB4, DN-RC, DN-ML1, G-RB, A1 / A7 | Q-04 → GA-05, Q-12 → GA-07, Q-17 → GA-11, Q-05 → GA-10 |
| **P9** | **`cross-service-e2e` (ca gộp)**, `regression-scope`, `flaky-risk`, perf / a11y | DN-E2E1…E2E2, DN-R1…R5, DN-BIG, DN-EX1…EX4, mọi seed đọc-chỉ; 2 trình duyệt; axe / bàn phím | Q-06 → GA-02, GA-10, GA-12, GA-13, Q-18 (ghi nhận) |

### 1.4 Giả định minh bạch GA-01…GA-16 (Hồng duyệt 12/12/2026 — áp có điều kiện)

Câu chữ đầy đủ + điều kiện áp ở **INTAKE §9** (không chép lại). Bảng sau chỉ nêu **nhóm case ảnh hưởng nếu BA / Dev trả lời khác**:

| GA | Từ Q | Nội dung rút gọn | Part ảnh hưởng |
|---|---|---|---|
| GA-01 | Q-01 | Ví dụ số trong spec = oracle ngày hết kỳ (kỳ n tháng từ D hết ngày D + n tháng − 1; hết hạn thực 00:00 ngày kế); biên tháng ngắn / năm nhuận / giờ cuối ngày `Chờ Q-01` | P1, P2, P4 (xem trước AC18) |
| GA-02 | Q-06 | Dung sai tác vụ định kỳ ≤ 5 phút, assert ở mốc + 6 phút; hiệu năng đo & ghi | P2, P3, P9 |
| GA-03 | Q-03 | Đổi gói tay ô **tắt** giữ nguyên số dư + hạn (QT11 / AC17 thắng QT04) | P4 (+ P2 vế QT04) |
| GA-04 | Q-02 | Đổi gói tay ô **bật**: số người / kỳ theo giá trị xem trước; Free / số người tự nhập `Chờ Q-02` | P4 |
| GA-05 | Q-04 | Khoản **Chờ hiệu lực** quan sát qua dòng "Gia hạn" + CT-VIEW; tổ hợp = `Chờ Q-04` | P2 (AC08), P4 (AC15), P8 (AC36 + tổ hợp) |
| GA-06 | Q-08 | Free: assert số dư + hạn (AC12–14); số / loại giao dịch đo & ghi; số người dùng gói Free = giá trị hiển thị | P2 (AC09 rơi về Free), P3 |
| GA-07 | Q-12 | PU-01 ADM-003 vs ADM-004 độc lập; gộp = cửa sổ 5 phút theo workspace; tổng 0 / đổi chủ / công tắc `Chờ Q-12` | P7, P8 |
| GA-08 | Q-11 | Trừ **đúng bằng** số dư hợp lệ (số dư 0); trần / định dạng số / lý do 256 `Chờ Q-11` | P5 |
| GA-09 | Q-13 | Hai quyền độc lập; thiếu Xem → không thấy mục → không điều chỉnh; ô Cộng điểm cần "Đổi gói + Điều chỉnh" | P4, P6 |
| GA-10 | Q-05 | Có công cụ CT-*; chưa có → `Blocked (Chờ Q-05)`, không đổi Expected | P1, P2, P3, P4, P8, P9 |
| GA-11 | Q-17 | Phía app chỉ kiểm PU-01 + bấm mở trang Goni; "số dư hiện ở trang Goni" `Chờ ADM-006` | P7, P8 |
| GA-12 | Q-15 | Lịch sử: assert nhãn + dấu + màu + thứ tự mới nhất; 0 điểm / cùng thời điểm đo & ghi | P1 (AC05), P6, P9 |
| GA-13 | — | PC-SP-01: thành công không toast; bản dev còn toast → defect, không đổi kỳ vọng | P4, P5, P7 |
| GA-14 | Q-09 | Migration: số dư = Điểm × số người đã mua, hạn = hết kỳ; Free 30 ngày từ ngày phát hành; loại giao dịch backfill / rollback `Chờ Q-09` | P3 |
| GA-15 | Q-10 | Nâng / hạ cấp khi gói trả phí còn hạn = luồng chính; race 00:00 assert số dư cuối | P1, P2 |
| GA-16 | Q-07 | Atomic + idempotent theo spec; số lần thử lại `Chờ Q-07` | P2 |

**GA / Q mới phát sinh ở Phase 3:** mã tạm `Q-P<n>-nn` / `GA-P<n>-nn` ở cuối file part; orchestrator đánh số chính thức khi gộp (**tiếp từ Q-21, GA-17**). GA mới làm đổi kỳ vọng → case Note "KHÔNG tính phủ (chờ duyệt GA-…)"; GA mới chỉ là quy ước thực thi → "phủ có điều kiện". **Quyết định Hồng 2026-12-12 (GA-17…GA-29):** **đã duyệt** 11 GA quy ước thực thi / đọc chữ spec (GA-17, 18, 19, 20, 22, 23, 24, 26, 27, 28, 29 — không đổi Expected, case vẫn phủ có điều kiện); **chờ BA** GA-21 và GA-25 (đổi kỳ vọng — [CDGG_372] KHÔNG tính phủ, [CDGG_523] Chờ một phần). Bảng GA + case phụ thuộc: `ADM-004.md` mục "GA mới từ Phase 3", INTAKE §9.

**Phần `Chờ` (GA không suy ra được), ước:** Q-01 biên ngày (tháng ngắn / năm nhuận / giờ cuối ngày) ≈ 5 (P1 / P2) · Q-02 (đổi sang Free, số người tự nhập, đổi sang chính gói) ≈ 3 (P4) · Q-04 tổ hợp khoản chờ ≈ 7 (P8) · Q-06(b)(c)(d) ≈ 3 (P2 / P3) · Q-08(a)(c) ≈ 2 (P3) · Q-09 (a)(b)(d)(e) ≈ 4 (P3) · Q-11 (trần, định dạng, lý do 256) ≈ 5 (P5) · Q-12(a)(c)(d) ≈ 4 (P7) · Q-13(b)(c) ≈ 3 (P6) · `Chờ ADM-006` ≈ 4 (P6 / P8). **Tổng `Chờ` ≈ 40 (≈ 9%)**; còn lại **ĐO & GHI** (không `Chờ`): tần suất job, giao dịch 0 điểm, thứ tự cùng thời điểm, Nhật ký, PU-01 chéo ADM-003, hiệu năng.

## 2. Test types áp dụng

Intake: lane `high-risk`; 6 flag; hard gate `data-integrity` + `security-test` + `cross-service-e2e` + `multi-tenant-isolation`; testDepth sâu (INTAKE §3).

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC01…AC36 mỗi AC ≥ 1 case nhóm A **không Chờ toàn phần**; 15 Quy tắc + 6 luồng phụ + 3a + 8 Ngoại lệ (theo bước / vế) + PU-01 + TB-01…03 + 10H ≥ 1 case; vế không AC → nhóm A, Trace theo Quy tắc / Ngoại lệ (P1–P8) |
| System / E2E | ✅ | **System:** state-transition khoản điểm (3 trạng thái × sự kiện, mục 7) (P2 / P8); decision table {ô Cộng điểm × quyền × gói mới} (P4 / P6); boundary: số điểm 0 / 1 / 1,5 / lớn, lý do 254 / 255 / 256, Điểm/người 0 / 1, số người 1 / n, kỳ 1 / 12 tháng, +30 ngày Free (10/12 → 09/01 → 08/02), gộp 5 phút (4:59 / 5:00 / 5:01), trang 20 / 21 dòng. **E2E** (`cross-service-e2e`, hard gate): thanh toán → kích hoạt → cấp điểm → mục Điểm GOni (P1 / P9); tác vụ định kỳ → hết hạn → Free (P2 / P3 / P9); điều chỉnh → PU-01 → app → /goni (P7 / P9). Cần CT-* (Q-05). Admin web: Playwright chỉ để **thiết kế** (không viết code) |
| Security (black-box, trong System — **hard gate**) | ✅ | 6 vai trò × (mục Điểm GOni / nút Điều chỉnh / ô Cộng điểm) (P6); thu hồi quyền giữa chừng (P7 toast + P6 nút ẩn / Nhật ký); lý do chứa thẻ markup / ký tự đặc biệt (mô tả bằng lời) hiển thị như chữ ở lịch sử + push (P8); không có UI sửa / xoá giao dịch (P6). API / contract: chỉ khi Dev cấp (Q-13) — **không bịa endpoint** |
| Data-integrity | ✅ | **Hard gate:** P1 / P2 / P3 lõi (cấp, hết hạn, Free, backfill); P4 / P5 (cộng, điều chỉnh); P6 (`Số dư sau` khớp); P8 (khoản chờ × sự kiện, race) |
| Multi-tenant | ✅ | **Hard gate:** P8 lõi (A / B), P7 (PU-01 chỉ tới chủ đúng workspace) |
| Regression | ✅ | `regression-scope`: R1–R7 ở P9 (INTAKE §7); manual, `Automation candidate` |
| Exploratory | ✅ | P9 charter (tối đa ~8): bấm đôi / hai tab / **phiên 1 + phiên 2** cùng điều chỉnh; đổi vai trò giữa chừng; mua gói sát 00:00; sự kiện thanh toán lặp / đồng thời; điều chỉnh liên tục để gộp thông báo; lịch sử lớn |
| Accessibility (a11y) | ✅ | P9: hộp thoại Điều chỉnh / Đổi gói (focus, Esc, nút Cộng / Trừ có nhãn, lỗi tại chỗ gắn với ô, bộ đếm), "+3.000" xanh / "−800" đỏ không chỉ dựa màu, bảng lịch sử, toast đọc được, bàn phím. Kiểm tay + extension (axe) — finding **Usability**, không chặn sign-off |
| Perf-smoke | ✅ | **ĐO & GHI, không assert ngưỡng ở nhóm A** (GA-02): số dư xuất hiện cùng lúc màn thanh toán thành công, độ trễ tác vụ định kỳ sau mốc, mở lịch sử ~20.000 dòng, độ trễ PU-01 (P9; P2 / P3 / P7 chỉ ghi nhận). Ghi trình duyệt, build, mạng |
| API (REST-assured / Karate) | ☐ (có điều kiện) | Chỉ khi Dev cấp contract (gọi ghi khi UI ẩn nút, mã lỗi — Q-13). **Chưa cấu hình** (`projectConfig.qa.automation` = null) |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env:** project chưa khai báo local / staging / uat (config inline). **Chạy chính = Gopany Admin `admin.gopany.test`** (web desktop, đăng nhập Gopany SSO) + **app khách** (chủ DN, chỉ nhận PU-01 / bấm mở app.gopany.com/goni; **không** kiểm số dư ở app — GA-11) + **công cụ giả lập CT-*** (mục 3.2 (g)). **Chưa có thông tin:** URL / build, UAT (INTAKE §5). Chặn **thực thi**, không chặn viết case.
- **Build:** Dev "Chưa giao" (`A004:26`, `:30`) → chưa có build. Mỗi run ghi build / commit + "ADM-004 v1.1 (12/12/2026)". Spec đổi → rà plan + case trước khi chạy.
- **Trình duyệt:** admin Chrome mới nhất + 1 trình duyệt khác cho case hiển thị; chủ DN dùng **profile trình duyệt riêng** cho từng DN (tránh lẫn phiên / quyền thông báo). 2 phiên song song = "phiên 1 / phiên 2" (2 tài khoản admin hoặc admin + chủ DN).
- **Múi giờ + định dạng:** UTC+7, `dd/mm/yyyy hh:mm` (`DOC01:108`); số có dấu chấm nghìn.
- **Điều kiện thực thi phụ thuộc ADM-002 / ADM-003:** xem mục 4.1.

### 3.2 Chiến lược dữ liệu test — BẢNG SEED ĐẦY ĐỦ

> **Quy ước tên (thống nhất ADM-002 / 003):** **A1…A8 = tài khoản ADMIN** (quản trị viên Gopany Admin; bộ tài khoản của ADM-004 là bộ **riêng**, không đồng nhất A1…A4 của ADM-003). **Chủ doanh nghiệp** viết "chủ DN-MUA1", "chủ DN-TB2"… (tài khoản app riêng) — **không** dùng "chủ A1" (dễ nhầm admin). Đa phiên ghi **"phiên 1 / phiên 2"**, kèm tài khoản trong ngoặc. **Writer chỉ được dùng mã seed có trong các bảng dưới**; cần mã mới → ghi ở cuối part mục "Seed mới đề xuất" (mã tạm `S-P<n>-nn`), orchestrator merge bổ sung. **Không** dùng dữ liệu production.
>
> **Hệ quả (R-ro-1, R-ro-2):** hầu hết case **tiêu hao** (số dư / khoản chờ / mốc thời gian đã đổi, giao dịch ghi mãi không xoá — QT14) → mỗi case ghi "**dùng 1 lần**" ở Data + Precondition "reset seed (DN-…: gói, số người, số dư, hạn)" + ghi số dư trước / sau. Cột "Dùng" dưới: **1L** = dùng 1 lần (tiêu hao), **CĐ** = chỉ đọc (dùng lại được), **NH** = tiêu hao nhẹ (cộng / trừ nhỏ, ghi số dư trước mỗi lần).
>
> **Prefix tên gói thật = `CDGG-`** (vd `CDGG-MR-T`): tách khỏi gói của ADM-003 (`P-MR-T`…) để các case "đặt lại số dư" của ADM-003 không làm hỏng seed ADM-004 (và ngược lại). **Không sửa Điểm GOni / người dùng của gói G-* trong lúc chạy ADM-004**, ngoại lệ gói `G-RB` (P8) và `G-FREE` ở case X-02(c) (chạy cuối, reset sau).

**(a) Kỳ (ADM-002 — dữ liệu, không kiểm) và mốc thời gian chuẩn:**

| Mã | Nội dung |
|---|---|
| K-1T | Kỳ 1 tháng (Hàng tháng). Hạn dùng = ngày hết kỳ (GA-01) |
| K-12T | Kỳ 12 tháng (Hàng năm) |
| **T0** | 10:00 12/12/2026 — AC01 (thanh toán), AC18 (ngày đổi gói; hộp thoại xem trước "… hết hạn ngày 12/01/2027") |
| **T-GH** | 05/01/2027 — gia hạn sớm (AC08) |
| **T-HK** | 13/01/2027 00:00 — kỳ cũ (hạn 12/01/2027) hết, kỳ mới bắt đầu; **assert ở T-HK + 6 phút** (GA-02); biên trước: 12/01/2027 23:59 |
| **T-F1** | 09/01/2027 — Free tạo 10/12/2026 đặt lại lần 1 (hạn 08/02/2027) |
| **T-F2** | 12/02/2027 — Free rơi về 13/01/2027 đặt lại lần 1 |
| **T-NS** | Biên tháng ngắn / năm nhuận (kỳ bắt đầu 31/01, 29/02/2028): **chỉ viết bước, `Chờ Q-01`** — ngày cụ thể do Dev / CT-CLOCK cấp, không bịa oracle |
| **13/12/2026** (mới từ Phase 3) | Ngày giả lập (CT-CLOCK) cho **case đổi gói tay ô bật của P4** — [CDGG_223], [CDGG_225]–[CDGG_227], [CDGG_229]–[CDGG_231], [CDGG_247] (+ [CDGG_233]–[CDGG_235] Chờ Q-02) — **thay T0** để hạn xem trước khớp ví dụ `A004:141` "… hết hạn ngày 12/01/2027" (kỳ 1 tháng từ 13/12/2026 hết 12/01/2027 — GA-01). Nhãn `[giả định Q-02: theo A004:141]`. AC18 ở bảng 1.3 ghi "ngày đổi gói T0" → theo mốc này khi chạy |
| **T-SK** (mới từ Phase 3) | 10:00 14/01/2027 — gia hạn **sau** khi kỳ đã hết (T-HK + 6 phút đã qua, workspace đã rơi về Free) — [CDGG_086] (nhãn `Chờ Q-25`) |

**(b) Gói dịch vụ (G-) — tên thật `CDGG-<mã>`; Điểm GOni / người dùng đã nhập (ADM-003) trước khi chạy:**

| Mã | Loại · kỳ · trạng thái | Điểm / người | Số người dùng của gói | Dùng cho |
|---|---|---|---|---|
| G-FREE | Miễn phí · không kỳ (chu kỳ điểm 30 ngày) · Đang bán | 200 | 1 (ví dụ spec; Q-08(a)) | P1…P3, P8 |
| G-CB | Cơ bản · K-1T · Đang bán | 1.000 | 1 | P1 (AC04), P4, P5 |
| G-MR-T | Mở rộng · K-1T · Đang bán | 1.000 | 3 | P1…P8 (gói chuẩn) |
| G-NAM | Mở rộng năm · K-12T · Đang bán | 12.000 | 1 | P1 (AC03), P2 (AC10) |
| G-TC | Tùy chỉnh · K-1T · Đang bán | 5.000 | theo đơn (4 / 5 người — Q-20(a)) | P1 (QT02), P4 (AC15, AC16) |
| G-0D | Cơ bản · K-1T · Đang bán · **Điểm = 0** | 0 | 3 | P1 (AC05), P2 / P4 (3a) |
| G-RB | Mở rộng · K-1T · Đang bán · **gói riêng cho kiểm đặt lại ADM-003 (X-02, AC36)**; được phép sửa Điểm 1.000 → 2.000 | 1.000 | 3 | P8 |
| G-BF0 | Cơ bản · K-1T · Đang bán · **Điểm = 0 lúc backfill**, nhập sau (V-06, Q-09(c)) | 0 | 1 | P3 |

**Tên gói thật dùng trong case** (= `CDGG-` + phần sau `G-`; đối chiếu bằng script 12/12/2026): G-FREE → `CDGG-FREE` · G-CB → `CDGG-CB` · G-MR-T → `CDGG-MR-T` · G-NAM → `CDGG-NAM` · G-TC → `CDGG-TC` · G-0D → `CDGG-0D` · G-RB → `CDGG-RB` · G-BF0 → `CDGG-BF0`. Nhãn giao dịch so theo tên thật này (Q-21).

**(c) Tài khoản admin (A) — 3 quyền: Xem điểm GOni của doanh nghiệp (X) · Điều chỉnh điểm GOni (Đ) · Đổi gói doanh nghiệp (G):**

| Mã | Quyền | Mã intake | Dùng cho |
|---|---|---|---|
| A1 | X + Đ + G (đủ) | W-ROLE-1 | mọi case thao tác; P4, P5, P6, P7, P8 |
| A2 | X + G, **không Đ** | W-ROLE-4 | AC24 (ô Cộng điểm ẩn, đổi gói không đụng điểm), P4, P6, P9 R2 |
| A3 | chỉ X (không Đ, không G) | W-ROLE-2 | AC24 (nút Điều chỉnh ẩn), P6 |
| A4 | Đ + G, **không X** | (Q-13(a), GA-09) | mục Điểm GOni ẩn; ô Cộng điểm vẫn hiện (10E `A004:478`); P4, P6 |
| A5 | chỉ Đ (không X, không G) | W-ROLE-3 | P6 (không thấy mục → không điều chỉnh được) |
| A6 | không quyền nào trong 3 | W-ROLE-5 | AC23, P6 |
| A7 | X + Đ + G (đủ), **tài khoản thứ hai** | — | "phiên 2" (A1 = phiên 1): 2 QTV cùng điều chỉnh, Goni trừ đồng thời; **bị thu hồi quyền** ở NL06 (P7 / P6) |
| A8 | **quản lý vai trò** (đổi quyền của A7) | — | thu hồi / cấp lại quyền giữa chừng (NL06); R6 (hiện 2 quyền mới ở Vai trò quản trị) |
| **A9** (mới từ Phase 3) | = A1 (X + Đ + G) **+ quyền "Quản lý gói dịch vụ" (ADM-003) + quyền quản lý Kỳ thanh toán (ADM-002)**; có thể là chính A1 nếu Dev gán thêm | — | P8 X-02 / AC36 sửa Điểm gói G-RB: [CDGG_512]–[CDGG_518] (+ [CDGG_534]–[CDGG_536] nhóm B); P9 R3 / R4: [CDGG_567], [CDGG_569] |

**(d) Doanh nghiệp / workspace (DN-) — trạng thái TRƯỚC khi chạy case.** "Chủ" = tài khoản app của chủ workspace (chỉ kiểm thông báo khi case ghi rõ). Số dư = số dư **điểm theo gói**; "+ mua lẻ" = điểm mua lẻ (ADM-007 chưa có spec → CT-SEED, không có → Round `NA`).

*(d1) P1 — Cấp khi mua:*

| Mã | Gói hiện tại · người dùng · thành viên | Số dư · hạn | Trạng thái / ghi chú | Dùng | Case |
|---|---|---|---|---|---|
| DN-MUA1 | Free · 1 · — | **0** · — (đã dùng hết) | chủ có; còn 0 nên **không ghi Hết hạn** (Đ-03) | 1L | AC01: CT-PAY T0 mua G-MR-T 3 người → 3.000, hạn 11/01/2027, "Mua gói Mở rộng" +3.000 |
| DN-MUA2 | Free · 1 | **50** · 09/01/2027 | chủ có | 1L | AC04 / QT04 / QT07: mua G-CB → "Hết hạn" −50, "Mua gói" +1.000 → 1.000 |
| DN-MUA3 | Free · 1 | 0 · — | chủ có | 1L | AC03: mua G-NAM (1 người) → 12.000, hạn hết năm |
| DN-MUA4 | Free · 1 | 0 · — | chủ có | 1L | QT02: mua G-TC **5 người** → 5 × 5.000 = 25.000 |
| DN-MUA5 | Free · 1 · **5 thành viên đang có** | 0 · — | chủ có + 4 thành viên | 1L | QT02 / 10H-3: mua G-MR-T (đã mua **3 người**) → 3.000 (không 5.000) |
| DN-MUA6 | Free · 1 | **100** · 09/01/2027 · **+ mua lẻ 500** (CT-SEED) | chủ có | 1L | AC05 / 3a / QT01: mua G-0D → "Hết hạn" −100, "Mua gói" 0 điểm, số dư 0, mua lẻ 500 còn nguyên |
| DN-MUA7 | **G-CB** · 1 | **600** · 20/12/2026 (gói trả phí **còn hạn**) | chủ có | 1L | V-07 / GA-15: mua G-MR-T giữa kỳ → "Hết hạn" −600, "Mua gói" +3.000 |
| DN-MOI | Free · 1 | **200** · 09/01/2027 (tạo 10/12/2026) | có **đơn G-MR-T 3 người ở trạng thái chờ thanh toán** (chưa xác nhận); chủ có | 1L | AC02 / 10H-1: số dư vẫn 200, không giao dịch mới |

*(d2) P2 — Idempotent, atomic, gia hạn, hết hạn:*

| Mã | Gói · người dùng | Số dư · hạn | Trạng thái / ghi chú | Dùng | Case |
|---|---|---|---|---|---|
| DN-GH1 | G-MR-T · 3 | **800** · 12/01/2027 | = W-MR; chuỗi: gia hạn T-GH → khoản chờ 3.000 → 12/01 vẫn 800 → T-HK +6 phút "Hết hạn" −800, "Gia hạn" +3.000, hạn 12/02/2027 | 1L | AC08 / LP01 / QT08 |
| DN-GH2 | Free · 1 (**đã rơi về Free** sau T-HK + 6 phút, từ G-MR-T hạn 12/01/2027) | **200** · 12/02/2027 | chủ có | 1L | Đ-09: gia hạn **sau** khi kỳ hết đi như luồng chính (CT-PAY mua G-MR-T 3 người: điểm Free hết hạn, cấp điểm gói mua) |
| DN-GH3 | G-MR-T · 3 | **800** · 12/01/2027 | = DN-GH1 clone, kiểm **biên 12/01/2027 23:59 vẫn 800** sau khi gia hạn | 1L | AC08 biên trước mốc |
| DN-HET1 | G-MR-T · 3 | **800** · 12/01/2027 | **không** gia hạn | 1L | AC09 / LP02: T-HK +6 phút → "Hết hạn" −800, rơi Free, "Điểm gói Miễn phí" +200 |
| DN-HET2 | **G-NAM** · 1 | **5.000** · hết năm (kỳ 13/01/2026 – 12/01/2027) | = W-NAM | 1L | AC10: về 0, không chuyển sang gói sau |
| DN-HET3 | G-MR-T · 3 | 800 · 12/01/2027, đồng hồ **13/01/2027 00:02, job chưa chạy** | = W-HET | 1L | V-08 / Q-06: thanh toán gia hạn lúc 00:02 (race); số dư hiển thị trong khoảng trễ — đo & ghi |
| DN-HET4 · DN-HET5 · DN-HET6 | G-MR-T · 3 | **800 · 1.500 · 3.000** · cùng hạn 12/01/2027 | 3 workspace hết cùng ngày | 1L | mục 15 dồn 00:00: cả 3 hết hạn đúng, không sót |
| DN-HET7 | G-MR-T · 3 | **0** · 12/01/2027 | | 1L | hết kỳ khi còn 0: có ghi "Hết hạn" 0 không (đo & ghi, Đ-03) |
| DN-ID1 | Free · 1 | 0 · — | đơn G-MR-T 3 người, mã đơn do CT-PAY cấp | 1L | AC06: sự kiện xác nhận 2 lần → 1 giao dịch "Mua gói" |
| DN-ID2 | Free · 1 | 0 · — | như DN-ID1 | 1L | AC06 biến thể **2 sự kiện đồng thời** cùng mã đơn |
| DN-ID3 | **G-TC** · 4 | 2.000 · hạn kỳ | | 1L | QT06: 2 đơn thêm người **mã đơn khác nhau** đều được cấp (mỗi đơn 1 lần) |
| DN-AT1 | Free · 1 | 0 · — | CT-FAULT: lỗi ghi điểm khi mua G-MR-T | 1L | AC07 / NL01: gói không kích hoạt (vẫn Free); thử lại → có đủ gói + điểm |
| DN-AT2 | G-CB · 1 | 600 · 20/12/2026 | CT-FAULT: lỗi **sau** bước ghi "Hết hạn", **trước** "Mua gói" | 1L | QT06 atomic: cả "Hết hạn" cũng không ghi; số dư vẫn 600 |

*(d3) P3 — Free + backfill:*

| Mã | Gói · người dùng | Số dư · hạn | Trạng thái / ghi chú | Dùng | Case |
|---|---|---|---|---|---|
| DN-FREE0 | (tạo mới ngày 10/12/2026) | — | workspace mới (CT-SEED / tạo qua app) | 1L | AC12: Free 200 × 1 → 200, hạn 09/01/2027 |
| DN-FREE1 | Free · 1 | **50** · 09/01/2027 (tạo 10/12/2026) | = W-FREE | 1L | AC13: T-F1 → đặt lại 200 (không 250), hạn 08/02/2027 |
| DN-FREE2 | G-MR-T · 3 | 800 · 12/01/2027 | = W-FREE2; không gia hạn | 1L | AC14: rơi về Free 13/01 → chu kỳ từ 13/01; hạn 12/02/2027; đặt lại kế tiếp T-F2 |
| DN-FREE3 | Free · 1 | **0** · 09/01/2027 | | 1L | đặt lại khi đã dùng hết → 200 |
| DN-FREE4 | Free · 1 | **200** · 09/01/2027 | đúng bằng mức | 1L | đặt lại khi còn đủ: số dư 200, giao dịch có / không = đo & ghi (Q-08(b)) |
| DN-FREE5 | Free · 1 | tạo 31/01/2027 | | 1L | +30 ngày kể từ ngày vào gói (không phụ thuộc độ dài tháng) — biên T-NS `Chờ Q-01` nếu cần ngày hết cụ thể |
| DN-FREE6 | Free · 1 | 50 · 09/01/2027 | **tác vụ định kỳ ngừng** nhiều ngày (CT-JOB) | 1L | Q-06(b): bù đủ hay chỉ 1 chu kỳ — `Chờ Q-06` |
| DN-BF1 | (dữ liệu **trước phát hành**) G-MR-T · đã mua 3 người, còn hạn | chưa có số dư | môi trường CT-REL | 1L | mục 16 / GA-14: backfill → 3.000, hạn = ngày hết kỳ |
| DN-BF2 | Free · 1 | chưa có số dư | môi trường CT-REL | 1L | backfill → 200, chu kỳ 30 ngày từ ngày phát hành |
| DN-BF3 | gói trả phí **đã hết hạn** | chưa có số dư | | 1L | Q-09(d) `Chờ` |
| DN-BF4 | G-BF0 · 1 (Điểm 0 lúc backfill) | chưa có số dư | nhập Điểm sau → ADM-003 RB04 đặt lại | 1L | V-06 / Q-09(c) `Chờ` |
| DN-BF5 | workspace **không có đơn** | chưa có số dư | | 1L | Q-09(b)(d) `Chờ` |

*(d4) P4 — Thêm người, Đổi gói tay:*

| Mã | Gói · người dùng | Số dư · hạn | Trạng thái / ghi chú | Dùng | Case |
|---|---|---|---|---|---|
| DN-TC1 | G-TC · 4 | **2.000** · kỳ **còn 15/30 ngày** | = W-TC | 1L | AC15: thêm 2 người → +10.000 → 12.000, hạn không đổi, "Thêm 2 người dùng" |
| DN-TC2 | G-TC · 4 | 2.000 · còn 15/30 ngày | | 1L | AC16: bớt 1 người → số dư không đổi, không giao dịch |
| DN-TC3 | G-TC · 4 | 2.000 · **còn 29/30 ngày** | | 1L | 10H-4: thêm 1 người → +5.000 đủ (không chia theo ngày) |
| DN-TC4 | G-TC · 4 | 2.000 · **còn 1/30 ngày** | | 1L | như DN-TC3, biên cuối kỳ |
| DN-TC5 | G-0D · 3 | **0** · hạn kỳ | | 1L | thêm 2 người với Điểm/người 0 → +0 (3a nhánh thêm người; N9) |
| DN-DG1 | G-CB · 1 | **400** · 20/12/2026 | | 1L | AC17 / GA-03: Đổi gói tay sang G-MR-T 3 người, **ô tắt** → 400 + hạn 20/12/2026 giữ nguyên, không giao dịch điểm |
| DN-DG2 | G-CB · 1 | **400** · 20/12/2026 | ngày giả lập T0 | 1L | AC18 / GA-04: bật ô → xem trước "…đặt thành 3.000 điểm, hết hạn ngày 12/01/2027." → lưu: "Hết hạn" −400, "Đổi gói Mở rộng (quản trị viên)" +3.000 |
| DN-DG3 | Free · 1 | **50** · 09/01/2027 | | 1L | bật ô: Free → trả phí (Hết hạn −50 + Đổi gói) |
| DN-DG4 | G-MR-T · 3 | 800 · 12/01/2027 | | 1L | bật ô sang **G-FREE** — `Chờ Q-02` (QT11 hay QT09) |
| DN-DG5 | G-MR-T · 3 | 800 · 12/01/2027 | | 1L | bật ô, đổi sang **chính gói đang dùng** — `Chờ Q-02` |
| DN-DG6 | G-CB · 1 | 400 · 20/12/2026 | | 1L | bật ô sang **G-0D** → "Hết hạn" −400, "Đổi gói … (quản trị viên)" 0 điểm (3a; N9) — [CDGG_241] (B, đo & ghi) và [CDGG_247] (A, CT-CLOCK 13/12/2026); reset seed giữa hai case |
| DN-DG7 | G-CB · 1 | 400 · 20/12/2026 | người bấm = A2 (không Đ) | 1L | AC24 / 10E: ô ẩn, đổi gói không đụng điểm |
| DN-DG8 | G-CB · 1 | **400** · 20/12/2026 (đổi tay ô tắt rồi CT-CLOCK tới hạn 20/12/2026) | | 1L | GA-03 vế "tới hạn dùng cũ thì hết hạn như thường" (job + 6 phút) |

*(d5) P5 — Điều chỉnh tay (tất cả G-MR-T · 3 người trừ ghi khác):*

| Mã | Số dư · hạn | Trạng thái / ghi chú | Dùng | Case |
|---|---|---|---|---|
| DN-DC1 | **3.000** · 12/01/2027 | chủ có | 1L | AC19: Cộng 500, lý do "Bù lỗi" → 3.500, hạn giữ; lịch sử "Điều chỉnh: Bù lỗi" +500 kèm email QTV; Nhật ký có dòng |
| DN-DC2 | **1.200** · 12/01/2027 | | 1L | AC20 / NL07: Trừ 5.000 → "Số điểm trừ vượt số dư hiện có (1.200). Vui lòng nhập số nhỏ hơn." |
| DN-DC3 | **0** · 12/01/2027 | | 1L | Trừ 1 khi số dư 0 → lỗi (0); Cộng 1 → 1 |
| DN-DC4 | **500** · 12/01/2027 | | 1L | GA-08: Trừ 500 (đúng bằng số dư) → 0 |
| DN-DC5 | **3.000** · 12/01/2027 · **+ mua lẻ 700** (CT-SEED) | | 1L | QT12 / QT01: chỉ đụng điểm theo gói; mua lẻ giữ 700 |
| DN-DC6 | **2.147.483.600** · 12/01/2027 | số dư sát trần lưu trữ (Q-11(a)) | 1L | Cộng vượt trần — `Chờ Q-11` |
| DN-DC7 | Free · 1 · **50** · 09/01/2027 | | 1L | điều chỉnh trên gói Free: hạn giữ 09/01/2027 |
| DN-DC8 | **3.000** · 12/01/2027 | | NH | lý do **254 / 255 / 256** ký tự (mỗi lần Cộng 1 điểm; ghi số dư trước) |
| DN-DC9 | **1.200** · 12/01/2027 | CT-SEED giả lập "Dùng Goni" −500 khi hộp thoại đang mở (ADM-006 chưa có) | 1L | NL07: Trừ 1.000 → thông báo "(700)"; dòng xem trước cập nhật; Blocked nếu không có CT-SEED |
| DN-DC10 | **3.000** · 12/01/2027 | chủ có | 1L | AC34: bấm **Điều chỉnh** 2 lần liên tiếp → 1 giao dịch (Cộng 500) |

*(d6) P6 — Mục Điểm GOni, lịch sử, quyền:*

| Mã | Mô tả | Dùng | Case |
|---|---|---|---|
| DN-QUY1 | G-MR-T · 3 · số dư **3.000** · hạn 12/01/2027 · chủ có (**chỉ đọc**) | CĐ | AC23 / AC24 / 10E: 6 tài khoản A1…A6 × (mục / nút / ô) |
| DN-QUY2 | như DN-QUY1 | 1L | NL06 vế nút ẩn + Nhật ký *Yêu cầu ghi*: A8 thu hồi quyền của A7 khi hộp thoại mở |
| DN-LON | (= W-LON) **≥ 45 giao dịch** (trang 1 = 20, trang 2 = 20, trang 3 ≥ 5), **đủ 10 loại**, trải ≥ 5 ngày khác nhau (05/12/2026 – 12/01/2027, UTC+7), `Số dư sau` khớp cộng dồn; chứa dòng "Dùng Goni" (nhãn ‹Loại tác vụ›: Chat / Bài đăng / Báo giá / Ảnh) và "Cập nhật điểm gói" do CT-SEED | CĐ | 10B: cột, sort Thời gian, filter khoảng ngày + Loại (nhiều lựa chọn), phân trang 20, màu xanh / đỏ + dấu +/−; QT14 bất biến; 10H-6 |
| DN-LON20 | đúng **20** giao dịch | CĐ | biên trang (không có trang 2) |
| DN-LON21 | đúng **21** giao dịch | CĐ | biên trang (trang 2 có 1 dòng) |
| DN-TRONG | (= W-TRONG) **chưa có giao dịch nào**, số dư 0 | CĐ | 10B rỗng: "Chưa có giao dịch điểm nào." |
| DN-LOI | dùng lại DN-LON + CT-FAULT lỗi tải lịch sử | CĐ | 10B lỗi: "Không tải được lịch sử điểm." + Thử lại |

*(d7) P7 — Thông báo (tất cả G-MR-T · 3 người · số dư **3.000** · hạn 12/01/2027 trừ ghi khác):*

| Mã | Trạng thái chủ DN (OWN) | Dùng | Case |
|---|---|---|---|
| DN-TB1 | **OWN-1:** chủ đăng nhập app trên profile riêng, quyền thông báo = **Cho phép**, push loại này **bật**, **đóng mọi tab app** | 1L | AC27: A1 Cộng 500 (lý do "Bù lỗi") → đẩy "Điểm GOni đã được điều chỉnh" · "‹Tên DN-TB1›: +500 điểm. Số dư hiện là 3.500 điểm." + chuông; bấm → app.gopany.com/goni; admin không toast |
| DN-TB2 | **OWN-2:** chủ **đang mở app** (tab đang xem) | 1L | AC28: chỉ chuông, không đẩy; âm thanh theo cấu hình |
| DN-TB3 | **OWN-3:** chủ đã **tắt push loại này** (chuông còn) | 1L | AC29: chỉ chuông |
| DN-TB4 | **OWN-4:** chủ **chưa cấp quyền thông báo** (mặc định hoặc Chặn) | 1L | AC29: chỉ chuông |
| DN-GOP1 | OWN-1 | 1L | AC30: +500 rồi −200 trong 5 phút → 1 thông báo "+300 điểm. Số dư hiện là 3.300 điểm." |
| DN-GOP2 | OWN-1 | 1L | biên gộp: 2 lần điều chỉnh cách **4:59** |
| DN-GOP3 | OWN-1 | 1L | biên gộp: 2 lần điều chỉnh cách **5:01** (không gộp — theo GA-07; cách tính cửa sổ cố định / trượt `Chờ Q-12(b)`) |
| DN-GOP4 | OWN-1 | 1L | +500 rồi −500 (tổng 0) trong 5 phút — `Chờ Q-12(a)` |
| DN-ER1 | chủ có | 1L | AC32 / TB-01: CT-FAULT lỗi hệ thống khi **Đổi gói** (G-CB → G-MR-T); gói + số dư không đổi; hộp thoại giữ lựa chọn |
| DN-ER2 | chủ có | 1L | AC31 / TB-02: CT-FAULT lỗi hệ thống khi **Điều chỉnh**; tự tắt 8 giây; dữ liệu giữ |
| DN-NT1 | OWN-1, Free · 1 · 0 | 1L | AC11 / 10H-8: **mua gói** (CT-PAY) → không chuông / push |
| DN-NT2 | OWN-1, G-MR-T · 800 · 12/01/2027 | 1L | AC11: **gia hạn** rồi T-HK → không chuông / push |
| DN-NT3 | OWN-1, Free · 1 · 50 · 09/01/2027 | 1L | AC11: **Free đặt lại** (T-F1) → không chuông / push |
| DN-NT4 | OWN-1, G-TC · 4 · 2.000 | 1L | QT13: **thêm người dùng** → không chuông / push |
| DN-NT5 | OWN-1, G-CB · 1 · 400 | 1L | QT13: **đổi gói tay** bật ô → không chuông / push, không toast |
| DN-OW1 | chủ có **tài khoản bị khoá** / có 2 chủ (Q-12(c)) | 1L | PU-01 gửi cho ai — `Chờ Q-12` |

*(d8) P8 — Xuyên nhóm:*

| Mã | Gói · người dùng · thành viên | Số dư · hạn | Trạng thái / ghi chú | Dùng | Case |
|---|---|---|---|---|---|
| DN-WA | G-MR-T · 3 · **3 thành viên** (TV1…TV3; TV2 = thành viên không phải chủ, dùng riêng ở [CDGG_427], [CDGG_507]) | **3.000** · 12/01/2027 | workspace A; chủ DN-WA **tài khoản riêng** | 1L | AC25 / AC26: A1 điều chỉnh DN-WA; Admin: mọi thành viên cùng 1 số dư; trang Goni phía app `Chờ ADM-006` |
| DN-WB | G-MR-T · 3 · 1 chủ | **2.000** · 12/01/2027 | workspace B (đối chứng); chủ DN-WB tài khoản + profile riêng | CĐ | AC25: số dư giữ 2.000, không giao dịch mới; chủ DN-WB không nhận PU-01 |
| DN-RC | G-MR-T · 3 | **1.000** · 12/01/2027 | CT-SEED "Dùng Goni" đồng thời | 1L | AC35: Goni trừ đúng lúc QTV trừ tay — không âm; lần thiếu số dư → NL07; Blocked nếu thiếu ADM-006 / CT-SEED |
| DN-CHO1 | G-MR-T · 3 | **800** · 12/01/2027 + **khoản chờ 3.000 từ 13/01/2027** (đã gia hạn sớm T-GH) | = W-CHO | 1L | Q-04(a): gia hạn **lần 2** |
| DN-CHO2 | như DN-CHO1 | | | 1L | Q-04(b): **mua thêm** người dùng |
| DN-CHO3 | như DN-CHO1 | | | 1L | Q-04(b): **bớt** người dùng |
| DN-CHO4 | như DN-CHO1 | | | 1L | Q-04(b): **mua gói khác** |
| DN-CHO5 | như DN-CHO1 | | | 1L | Q-04(b): **đổi gói tay** bật ô |
| DN-CHO6 | như DN-CHO1 | | | 1L | Q-04(b): **điều chỉnh tay** (hạn "kỳ hiện tại") |
| DN-CHO7 | như DN-CHO1 nhưng gói đã **đổi gói tay** trước tới ngày kỳ mới | | | 1L | Q-04(c) |
| DN-RB1 | **G-RB** · 3 | **800** · 12/01/2027 + **khoản chờ 3.000 từ 13/01/2027** | | 1L | **AC36:** ADM-003 sửa Điểm G-RB 1.000 → 2.000 → số dư 800 → 6.000 (RB04); khoản chờ **giữ 3.000** (📌) — quan sát qua T-HK dòng "Gia hạn" +3.000 + CT-VIEW |
| DN-RB2 | **G-RB** · 3 | **700** · 12/01/2027 | | 1L | X-02: đặt lại → 6.000; mục Điểm GOni hiện dòng "Cập nhật điểm gói CDGG-RB"; hạn giữ |
| DN-RB3 | **G-FREE** · 1 | **50** · hạn chu kỳ **còn 12 ngày** | **chạy cuối, reset G-FREE sau** | 1L | X-02(c): sửa Điểm Free (ADM-003) → số dư đặt lại, **mốc 30 ngày không đổi** (đo & ghi nếu spec không nói) |
| DN-RB4 | **G-RB** · 1 | **300** · 12/01/2027 · chủ OWN-1 | | 1L | X-02(e) / GA-07: sửa Điểm G-RB (PU-01 của ADM-003) rồi A1 điều chỉnh +500 trong 5 phút — **không gộp chéo**, đo & ghi |
| DN-ML1 | G-MR-T · 3 | **3.000** · 12/01/2027 **+ mua lẻ 700** (CT-SEED) | | 1L | 10H-7: chuỗi mua → điều chỉnh → hết hạn trên 1 DN; mua lẻ **giữ 700** suốt chuỗi; không có CT-SEED → Round `NA` |

*(d9) P9 — Hồi quy, a11y, exploratory, perf, E2E gộp:*

| Mã | Mô tả | Dùng | Case |
|---|---|---|---|
| DN-E2E1 | Free · 1 · 0, **OWN-1** (chủ DN-E2E1: Chrome profile riêng, Cho phép, đóng app) | 1L | **E2E gộp (gate `cross-service-e2e`):** CT-PAY mua G-MR-T 3 người → 3.000 ở mục Điểm GOni (A1) → A1 Cộng 500 → chủ nhận đẩy + chuông "… Số dư hiện là 3.500 điểm." → bấm → app.gopany.com/goni |
| DN-E2E2 | G-MR-T · 3 · 800 · 12/01/2027, chủ OWN-1 | 1L | E2E gộp 2: T-HK → "Hết hạn" −800 → rơi Free "Điểm gói Miễn phí" +200 → không chuông / push |
| DN-R1 | workspace có hạn mức ChatGoni (khung 5 giờ, 3/30 câu — tính theo tài khoản, `NG-KC:9`) | 1L | R1: mua / hết hạn / điều chỉnh không làm đổi hạn mức, %, màn hết hạn mức |
| DN-R2 | G-CB · 1 · 400, A2 | 1L | R2: Đổi gói hiện có (chọn gói / kỳ / số người, lưu, Huỷ, Esc, lỗi) không đổi khi người bấm không có Đ |
| DN-R5 | Free · 1 · 0 | 1L | R5: mua / gia hạn / thêm người vẫn kích hoạt gói; không toast / chuông ngoài PU-01 |
| DN-BIG | **~20.000 dòng giao dịch** (CT-SEED; mục 15) | CĐ | perf-smoke: mở lịch sử (ĐO & GHI, không ngưỡng) |
| DN-EX1 · DN-EX2 · DN-EX3 · DN-EX4 | G-MR-T · 3 · 3.000 · 12/01/2027 (4 clone) | 1L | exploratory: bấm đôi / 2 tab; phiên 1 (A1) + phiên 2 (A7) cùng điều chỉnh; đổi vai trò giữa chừng; mua sát 00:00 |

R3 (ADM-003: trang chọn gói hiện điểm; sửa điểm đặt lại; tạo gói / sửa trường khác không đụng số dư — dùng G-RB, DN-RB2), R4 (ADM-002: kỳ K-1T đang dùng khoá Số tháng — dùng G-MR-T), R6 (A8: Vai trò quản trị hiện 2 quyền mới, vai trò Admin / PO / Tester không mất quyền; Nhật ký cũ không đổi), R7 (chi tiết doanh nghiệp: các mục / nút cũ còn nguyên khi thêm mục Điểm GOni; ẩn mục khi thiếu X không hỏng bố cục — dùng **DN-QUY1**) **không cần seed mới**.

**(e) Tài khoản chủ DN (OWN) — 4 trạng thái thông báo:** OWN-1 không xem app + Cho phép + push bật · OWN-2 đang mở app · OWN-3 đã tắt push loại này · OWN-4 chưa cấp quyền. Mỗi chủ DN-TB1…TB4, DN-GOP*, DN-NT*, DN-E2E*, DN-RB4 là **tài khoản + profile Chrome riêng**; reset quyền thông báo giữa case (thông báo đẩy phụ thuộc quyền trình duyệt → flaky).

**(f) Điều kiện đầu vào ADM-003 / ADM-005 dùng trong seed:** mọi gói G-* đã nhập **Điểm GOni / người dùng** (`A003:297`: gói cũ mặc định 0). Nhãn ‹Loại tác vụ› ở DN-LON lấy từ bộ Tác vụ Goni của ADM-005 (chỉ hiển thị).

**(g) Công cụ giả lập (Q-05, GA-10 — Dev cấp, chặn THỰC THI không chặn design):**

| Mã | Công cụ | Dùng cho |
|---|---|---|
| CT-PAY | Phát sự kiện "thanh toán xác nhận, gói kích hoạt": đơn **mới / gia hạn (sớm / sau hết kỳ) / thêm người dùng**; mã đơn tuỳ chọn; **gửi lặp** cùng mã đơn; **đồng thời 2 sự kiện** | P1, P2, P4, P7, P9 |
| CT-CLOCK | Giả lập ngày giờ BE (T0, T-GH, T-HK, T-F1, T-F2, 12/01 23:59, 13/01 00:02, 23:00, +30 ngày, T-NS) | P2, P3, P4, P7, P9 |
| CT-JOB | Kích **tác vụ định kỳ** (hết kỳ + chu kỳ Free) theo yêu cầu + cho biết **tần suất thật** (⏳ CH-ADM-055) + ngừng job nhiều ngày | P2, P3 |
| CT-FAULT | **Fault-injection:** lỗi ghi điểm (sau thanh toán; giữa bước Hết hạn và Mua gói), lỗi hệ thống khi **Đổi gói** / **Điều chỉnh** / tải lịch sử; **thu hồi quyền** khi hộp thoại mở (qua A8) | P2, P6, P7 |
| CT-VIEW | **Xem dữ liệu BE:** bảng số dư (khoản **Chờ hiệu lực**, ngày bắt đầu chờ, ngày vào Free), bảng giao dịch (từng dòng), Nhật ký hoạt động (cả *Yêu cầu ghi* bị từ chối) | P2, P3, P6, P8 |
| CT-SEED | Seed điểm mua lẻ (ADM-007), giao dịch "Dùng Goni" (ADM-006), "Cập nhật điểm gói"; seed / reset mọi DN-* ở bảng (d); trạng thái thông báo của chủ DN | mọi part |
| CT-REL | Môi trường "trước phát hành" + script backfill / rollback (mục 16) | P3 |

**(h) Seed bổ sung từ Phase 3 (gộp 12/12/2026)** — writer đề xuất ở mục "Seed mới đề xuất" cuối file part (mã tạm `S-P<n>-nn`), orchestrator đổi sang mã chính thức; trong `ADM-004.md` không còn mã tạm (bảng đổi mã: `_parts-ADM-004/ID-MAP.md`). 1L = dùng 1 lần (reset seed trước case), CĐ = chỉ đọc, NH = tiêu hao nhẹ (ghi số dư trước, reset sau).

| Mã chính thức | Mã tạm | Mô tả (gói · người dùng · số dư · hạn · chủ) | Dùng | Case |
|---|---|---|---|---|
| DN-MUA8 | S-P1-01 | G-MR-T · 3 · **2.500** · 12/01/2027 (gói trả phí còn hạn tại T0) · chủ có | 1L | [CDGG_017] (hạ cấp Mở rộng → Cơ bản) |
| DN-MOI2 | S-P1-02 | G-MR-T · 3 · 800 · 12/01/2027 · có **đơn gia hạn** CDGG-MR-T 3 người chờ thanh toán | 1L | [CDGG_010] (10H-1) |
| DN-MOI3 | S-P1-03 | G-TC · 4 · 2.000 · kỳ còn 15/30 ngày · có **đơn thêm 2 người** chờ thanh toán | 1L | [CDGG_011] (10H-1) |
| DN-ID1b · DN-ID1c | S-P2-01 · S-P2-22 | clone DN-ID1 (Free · 1 · 0 · —) | 1L | [CDGG_072] · [CDGG_105] |
| DN-ID3b · DN-ID3c | S-P2-02 · S-P2-07 | clone DN-ID3 (G-TC · 4 · 2.000 · kỳ còn 15/30 ngày) | 1L | [CDGG_073] · [CDGG_081] |
| DN-GH1b · DN-GH1c · DN-GH1d · DN-GH1e · DN-GH1f · DN-GH1g | S-P2-03 · 06 · 08 · 12 · 20 · 21 | clone DN-GH1 (G-MR-T · 3 · 800 · 12/01/2027) | 1L | [CDGG_074] · [CDGG_080] · [CDGG_084] · [CDGG_090] · [CDGG_103] · [CDGG_104] |
| DN-AT1b · DN-AT1c | S-P2-04 · S-P2-05 | clone DN-AT1 (Free · 1 · 0 · —; CT-FAULT) | 1L | [CDGG_077] · [CDGG_082] |
| DN-GH4 | S-P2-09 | G-MR-T · 3 · **3.000 chưa dùng** · 12/01/2027; chưa có khoản chờ | 1L | [CDGG_089] |
| DN-HET2b | S-P2-10 | clone DN-HET2 (G-NAM · 1 · 5.000 · 12/01/2027, kỳ 13/01/2026 – 12/01/2027) | 1L | [CDGG_085] |
| DN-GH5 | S-P2-11 | clone DN-GH1 + **mua lẻ 500** (CT-SEED) | 1L | [CDGG_087] |
| DN-NS1 | S-P2-13 | Free · 1 · 0 · — ; Dev cấp theo mốc **T-NS** (mua ngày 31/01/2027) | 1L | [CDGG_091] (`Chờ Q-01`) |
| DN-HET8 | S-P2-14 | clone DN-HET1 + **mua lẻ 500** (CT-SEED) | 1L | [CDGG_093] |
| DN-HET9 | S-P2-15 | G-NAM · 1 · **12.000** · hạn 12/10/2027 (kỳ 13/10/2026 – 12/10/2027) — kiểm job không hết hạn nhầm | CĐ (reset sau khi đổi đồng hồ) | [CDGG_096] |
| DN-HET1b · DN-HET1c | S-P2-16 · S-P2-19 | clone DN-HET1 (G-MR-T · 3 · 800 · 12/01/2027, không gia hạn) | 1L | [CDGG_098] · [CDGG_102] |
| DN-GH6 | S-P2-17 | **G-0D** · 3 · 0 · 12/01/2027; chưa có khoản chờ (3a nhánh gia hạn) | 1L | [CDGG_100] (nhóm B) |
| DN-HET3b | S-P2-18 | clone DN-HET3 (đồng hồ 00:02 13/01/2027, job chưa chạy) | 1L | [CDGG_101] |
| T-SK | S-P2-23 | mốc — xem (a) | — | [CDGG_086] |
| DN-FREE7 | S-P3-01 | Free · 1 · 50 · 09/01/2027 (tạo 10:00 10/12/2026) · **mua lẻ 500** (CT-SEED) · chủ có | 1L | [CDGG_148] |
| DN-FREE8 | S-P3-02 | Free · **1 người dùng của gói · 3 thành viên** (chủ + 2) · tạo 10:00 10/12/2026 · 200 · 09/01/2027 | 1L | [CDGG_142] (Q-08(a)) |
| DN-FREE1b · DN-FREE1c | S-P3-03 · S-P3-06 | clone DN-FREE1 (Free · 1 · 50 · 09/01/2027, tạo 10:00 10/12/2026) | 1L | [CDGG_157] · [CDGG_158] (nhóm B) |
| DN-BF1b · DN-BF1c | S-P3-04 · S-P3-07 | DN-BF1 **sau backfill** trên CT-REL: G-MR-T · 3 · 3.000 · 12/01/2027 · có dòng lịch sử khởi tạo | 1L | [CDGG_156] (rollback) · [CDGG_159] (backfill lần hai) |
| DN-FREE9 | S-P3-05 | Free · 1 · 50 · hạn **18/01/2027** (tạo 10:00 19/12/2026 — chưa tới mốc 09/01/2027) | 1L | [CDGG_147] |
| DN-TC6 | S-P4-01 | G-TC · 4 · 5.000 / người · số dư **1.000** · kỳ còn 20/30 ngày · chủ có | 1L | [CDGG_214] |
| DN-DG9 | S-P4-02 | G-CB · 1 · 400 · 20/12/2026 · chủ có — **chỉ đọc** (mở / xem trước / Huỷ, không lưu) | CĐ | [CDGG_220], [CDGG_225]–[CDGG_228], [CDGG_237]–[CDGG_239] |
| DN-TC7 | S-P4-03 | G-TC · 4 · 5.000 / người · 2.000 + **mua lẻ 500** (CT-SEED) · kỳ còn 15/30 ngày | 1L | [CDGG_216] |
| DN-DG10 | S-P4-04 | G-CB · 1 · 400 · 20/12/2026 + **mua lẻ 500** (CT-SEED) · chủ có | 1L | [CDGG_232] |
| DN-DG11 | S-P4-05 | G-CB · 1 · **0** · 20/12/2026 · chủ có | 1L | [CDGG_231] |
| DN-DC1a · DN-DC1b · DN-DC1c | S-P5-01 (tuỳ chọn) | nhân bản DN-DC1 (G-MR-T · 3 · 3.000 · 12/01/2027 · chủ có); không có thì reset DN-DC1 giữa ba case | 1L mỗi bản | [CDGG_289]–[CDGG_291] |
| DN-LON (chi tiết) | S-P6-01 | **Giá trị tự đặt — cần Dev xác nhận khi seed.** Chỉ đọc, G-MR-T · 3 · chủ có: **45 giao dịch**, không hai dòng cùng phút, `Số dư sau` khớp cộng dồn (trừ dòng "đặt"). Theo ngày (UTC+7): 05/12/2026 = 9 · 10/12/2026 = 14 · 12/12/2026 = 10 · 05/01/2027 = 7 · 12/01/2027 = 5. Theo loại: Mua gói 4 · Gia hạn 3 · Hết hạn 7 · Điểm gói Miễn phí 2 · Đặt lại điểm gói Miễn phí 4 · Thêm ‹n› người dùng 3 · Đổi gói ‹Tên› (quản trị viên) 3 · Điều chỉnh: ‹lý do› 6 · Cập nhật điểm gói 2 · Dùng Goni 11 (Chat 4, Bài đăng 2, Báo giá 2, Ảnh 3; mỗi ngày mỗi loại tác vụ một dòng). Ngày 10/12/2026 (14 dòng): Hết hạn 3, Dùng Goni 4, Điều chỉnh 3, Thêm người dùng 2, Mua gói 1, Đổi gói 1. **Dòng neo:** R-MUA = 05/12/2026 08:00 "Mua gói CDGG-MR-T" +3.000, Số dư sau 3.000, Hạn dùng 04/01/2027, Nguồn "ORD-LON-001"; R-DC = 10/12/2026 14:30 "Điều chỉnh: Bù lỗi" +500, Số dư sau 3.500, Hạn 04/01/2027, Nguồn email A1; R-DG = 12/12/2026 10:30 "Đổi gói CDGG-MR-T (quản trị viên)" +3.000, Số dư sau 3.000, Hạn 11/01/2027, Nguồn email A1; R-HH = 12/01/2027 00:05 "Hết hạn" −800 | CĐ | [CDGG_367]–[CDGG_379], [CDGG_385]–[CDGG_388], [CDGG_392]–[CDGG_394], [CDGG_398]–[CDGG_400], [CDGG_404] |
| DN-0D | S-P6-02 | Chỉ đọc, G-0D · 3 · số dư 1 · hạn 11/01/2027: (a) 12/12/2026 10:00 "Hết hạn" −100 (Số dư sau 0) và "Mua gói CDGG-0D" 0 điểm (Số dư sau 0, Hạn 11/01/2027) **cùng thời điểm**; (b) một dòng "Điều chỉnh" +1, lý do 255 ký tự ("Bù lỗi hệ thống " lặp đủ 255, có một lần xuống dòng), Số dư sau 1 | CĐ | [CDGG_395]–[CDGG_397] |
| DN-IMM | S-P6-03 | G-MR-T · 3 · 3.000 · 12/01/2027 · chủ có; 5 dòng lịch sử mẫu do CT-SEED (Thời gian, Loại, Số điểm, Số dư sau, Hạn dùng, Nguồn ghi sẵn để so) | NH | [CDGG_391] |
| (quy ước A6 / A7 / A1) | S-P6-04 | A6 có quyền mở chi tiết doanh nghiệp sẵn có (không có X / Đ / G); A7 có vai trò gán riêng (thu hồi / cấp lại không ảnh hưởng tài khoản khác); A1 đọc được Nhật ký hoạt động | — | [CDGG_351], [CDGG_361], [CDGG_363]–[CDGG_365], [CDGG_403] |
| DN-ER1 (bổ sung) | S-P7-01 | G-CB · 1 · **400** · hạn **20/12/2026** · chủ có (d7 chưa ghi số dư / hạn) | 1L | [CDGG_442]–[CDGG_445], [CDGG_449] |
| DN-TQ1 | S-P7-02 | G-MR-T · 3 · 3.000 · 12/01/2027 · chủ có — dành cho A7 (X + Đ + G) bị A8 thu hồi quyền; sau case cấp lại quyền cho A7 | 1L | [CDGG_446]–[CDGG_448], [CDGG_466] |
| DN-ER2 (bổ sung) | S-P7-03 | chủ DN-ER2 ở **OWN-1** (tài khoản app + profile Chrome riêng, Cho phép, push bật, đã đóng app) | 1L | [CDGG_465] |
| OWN-WAB | S-P8-01 | không tạo DN mới: chủ DN-WA và chủ DN-WB ở **OWN-1** (mỗi chủ tài khoản + profile riêng); biến thể **OWN-2** cho chủ DN-WB ở [CDGG_501]; chủ DN-RB4 OWN-1 như (d8) | — | [CDGG_492], [CDGG_493], [CDGG_498], [CDGG_501], [CDGG_524] |
| DN-WC | S-P8-02 | G-MR-T · 3 · **2.500** · 12/01/2027 · chủ OWN-1 (tài khoản + profile riêng) | 1L | [CDGG_498]–[CDGG_500] |
| DN-QT03F · DN-QT03C · DN-QT03T (case gọi chung "bộ DN-QT03") | S-P8-03 | bộ 3 DN **chỉ đọc**, mỗi DN ≥ 2 thành viên: Free · 1 · 200 · 09/01/2027 / G-CB · 1 · 600 · 20/12/2026 / G-TC · 4 · 2.000 · hạn theo kỳ | CĐ | [CDGG_504] · [CDGG_505] · [CDGG_506] |
| A9 | S-P8-04 · S-P9-10 | xem (c) | — | [CDGG_512]–[CDGG_518], [CDGG_534]–[CDGG_536], [CDGG_567], [CDGG_569] |
| DN-R1a · DN-R1b · DN-R1c · DN-R1d | S-P9-01a…d | bản đủ trường của DN-R1, mỗi biến thể chủ OWN-1 riêng, đã xác thực số điện thoại (hạn mức chat 30 lượt / phiên 5 giờ): a = G-MR-T · 3 · 3.000 · 12/01/2027; b = G-MR-T · 3 · 800 · 12/01/2027 (không gia hạn); c = Free · 1 · 0 · —; d = Free · 1 · 50 · 09/01/2027 | 1L | [CDGG_561] (a) · [CDGG_562] (b) · [CDGG_563] (c) · [CDGG_600] (d) |
| DN-R5 (bổ sung) · DN-R5b | S-P9-02 | DN-R5 (Free · 1 · 0) có chủ OWN-1 riêng; DN-R5b = G-MR-T · 3 · 3.000 · 12/01/2027, chủ OWN-1 riêng | 1L | [CDGG_570] · [CDGG_571] |
| DN-P9N | S-P9-03 | G-MR-T · 3 · 3.000 · 12/01/2027 | NH | [CDGG_574], [CDGG_585], [CDGG_586] |
| DN-EX5 | S-P9-04 | Free · 1 · 0 · — (clone DN-ID1) | 1L | [CDGG_592] |
| DN-P9O | S-P9-05 | G-MR-T · 3 · 3.000 · 12/01/2027, chủ OWN-1 riêng (Cho phép, push bật) | NH | [CDGG_593], [CDGG_598], [CDGG_599] |
| DN-PF1 | S-P9-06 | Free · 1 · 0 · — (clone DN-MUA1) | 1L | [CDGG_595] |
| DN-PF2 | S-P9-07 | G-MR-T · 3 · 800 · 12/01/2027, không gia hạn (clone DN-HET1) | 1L | [CDGG_596] |
| DN-R3 | S-P9-08 | G-RB · 3 · 700 · 12/01/2027 (clone DN-RB2); reset Điểm G-RB = 1.000 trước và sau | 1L | [CDGG_567] |
| DN-R2 (bổ sung) | S-P9-09 | G-CB · 1 · 400 · hạn **20/12/2026** (d9 thiếu hạn), người bấm A2 | 1L | [CDGG_564], [CDGG_565] |

**Làm rõ dữ liệu seed có sẵn (từ P3 + P4, không phải seed mới):** (1) giờ tạo trong ngày của DN-FREE0 / DN-FREE1 / DN-FREE3 / DN-FREE4 / DN-FREE6 = **10:00 10/12/2026**, của DN-FREE5 = **10:00 31/01/2027** (cơ sở GA-17); (2) kỳ hiện tại của DN-BF1 và DN-BF4 hết **12/01/2027**, của DN-BF3 hết **05/12/2026**; (3) ngày phát hành giả lập R0 của CT-REL = **T0** (10:00 12/12/2026); (4) DN-BF1: **3 người đã mua** (case không dựa vào số thành viên); (5) DN-DG1, DN-DG2, DN-TC1, DN-TC2, DN-DG7, DN-DG8 dùng ở nhiều case → mỗi case ghi "reset seed" trước khi chạy; DN-DG2 và các case ô bật dùng mốc **13/12/2026** (mục (a)).

**Chiến lược tenant isolation (BẮT BUỘC — hard gate `multi-tenant-isolation`):** (1) số dư **tách theo workspace**: DN-WA (3.000) và DN-WB (2.000) cùng gói G-MR-T, **chủ khác nhau, tài khoản + profile riêng**, không dùng chung phiên; (2) **negative cross-tenant (AC25):** sau điều chỉnh DN-WA, đối chiếu **số dư + giao dịch + Nhật ký của từng DN trước / sau** — DN-WB giữ 2.000, không có dòng mới; chủ DN-WB **không** nhận chuông / đẩy nào; chủ DN-WA không thấy số dư / tên DN khác; (3) nội dung PU-01 mang **đúng tên + số dư của DN mình** (DN-TB1…, DN-GOP*); (4) sự kiện thanh toán (CT-PAY) gắn đúng workspace của mã đơn (DN-ID1 / DN-ID2 không ảnh hưởng DN-ID3); (5) tránh rò rỉ: không để phiên chủ DN-WA mở khi kiểm chủ DN-WB; seed lại sau mỗi case tiêu hao.

**Thứ tự chạy gợi ý (tiêu hao chạy cuối):** (A) chỉ-đọc / hiển thị / quyền: P6, P9 a11y + R7; (B) thao tác Admin có reset seed: P5, P4; (C) sự kiện thanh toán + thời gian: P1, P2, P3 (cần CT-*); (D) thông báo: P7; (E) xuyên nhóm: P8, rồi P9 E2E gộp + exploratory (cuối, kể cả case chạy lên `G-FREE` của DN-RB3).

### 3.3 Automation

`projectConfig.qa.automation` **chưa cấu hình** (không Playwright / REST-assured / Karate) → **Phase 4/5 bỏ qua**, chỉ design. Case ổn định (hộp thoại Điều chỉnh: validation + chữ lỗi, bảng lịch sử, quyền × phần tử) ghi `Automation candidate` ở Note. `reportEvidence`: mọi case Pass cần screenshot (+ ảnh mục Điểm GOni / lịch sử trước và sau cho case đổi số dư).

### 3.4 Cần Dev / phụ thuộc (INTAKE §6) — chặn thực thi, KHÔNG chặn design

CT-PAY · CT-CLOCK · CT-JOB (+ tần suất, ⏳ CH-ADM-055) · CT-FAULT (⏳ CH-ADM-054) · CT-VIEW · CT-SEED (mua lẻ, "Dùng Goni") · CT-REL · gán 2 quyền mới cho 6 tài khoản A1…A6 (+ A7, A8) · trả lời CH-ADM-054 / 055 / 056 · hộp thoại Đổi gói + mục Điểm GOni có trong build.

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

- **Test-DESIGN (plan + case) bắt đầu ngay** (shift-left — quyết định Hồng 12/12); chỉ **thực thi** chờ điều kiện dưới.
- **Build:** ADM-004 triển khai ở môi trường test (Dev "Chưa giao", Status "Chờ dev" — `A004:26`, `:30`); feature flag (nếu có) bật. **Chưa có thiết kế** → chỉ kiểm chữ + hành vi.
- **Phụ thuộc ADM-002 (KYTT, `ADM-002.md` — 429 case, Ready, chưa thực thi):** kỳ K-1T (1 tháng) và K-12T (12 tháng) tồn tại và gắn vào gói G-*; **kỳ đã có gói dùng khoá Số tháng, không xoá** (`A002:358`) nên ADM-004 **không** có case "đổi độ dài kỳ giữa chừng". Hạn dùng của điểm = số tháng của kỳ (X-01). App khách gia hạn theo số tháng của kỳ chưa có spec (`A002:670`) → chỉ qua CT-PAY.
- **Phụ thuộc ADM-003 (DGGD, `ADM-003.md` — 358 case, Ready, chưa thực thi):** (1) gói G-* đã nhập **Điểm GOni / người dùng** trước khi ADM-004 chạy (`A003:297`: gói cũ mặc định 0) — nhập bằng form tạo / sửa gói của ADM-003; (2) **bản có cả ADM-003 lẫn ADM-004** — nếu phát hành ADM-003 trước ADM-004, hộp thoại xác nhận bị ẩn và không đặt lại (`A003:555`) → P8 X-02 / AC36 `Blocked`; (3) **sửa Điểm gói đặt lại số dư mọi DN đang dùng gói** (`A003:282`, RB04) → seed ADM-004 dùng gói tiền tố `CDGG-` và **không sửa Điểm gói G-* khi chạy**; (4) ADM-003 đọc số dư DN qua mục Điểm GOni của ADM-004 (E5 của ADM-003) → **thứ tự chạy gợi ý:** ADM-003 P1 (tạo gói + nhập Điểm) → ADM-004 P6 smoke (mục Điểm GOni đọc được) → ADM-003 P3–P5 (đặt lại) → phần còn lại ADM-004. PU-01 của ADM-003 và ADM-004 là hai sự kiện độc lập (GA-07).
- **ADM-005 (CHTV, đợt 2 song song):** chỉ cấp bộ Tác vụ Goni để **hiển thị nhãn** "Dùng Goni" ở lịch sử; ADM-004 không kiểm cơ chế trừ.
- **ADM-006 / ADM-007 (chưa có spec):** **không** là điều kiện chạy; vế "số dư hiện ở trang Goni" (AC26, AC35, "lần tải kế tiếp") `Chờ ADM-006` và điểm mua lẻ chỉ qua CT-SEED → **chặn sign-off phần tham chiếu chéo**, không chặn design.
- **Luồng thanh toán QR (chưa có spec):** không có nơi phát sự kiện → **CT-PAY / CT-CLOCK / CT-JOB / CT-FAULT là điều kiện cứng** cho AC01–AC16 (≈ 150–170 case thực thi). Chưa có (Q-05 / GA-10) → các case đó `Blocked (Chờ Q-05)`, **không đổi Expected**; nhóm Admin thuần (P5, P6, phần P4 đổi gói tay) vẫn chạy được.
- **Dữ liệu / công cụ:** seed mục 3.2 (6 + 2 tài khoản admin, ≈ 106 DN, chủ DN 4 trạng thái thông báo, DN-LON, DN-BIG), CT-*, A1…A8 có 2 quyền mới.
- **3 câu Dev ⏳ còn Mở** (CH-ADM-054 / 055 / 056) trả lời **hoặc** GA-16 / GA-02 / GA-09 áp (không chặn chạy).

### 4.2 Exit (sign-off) — từ `projectConfig.qa.exitCriteria`

- **AC coverage = 100%:** AC01…AC36 mỗi AC ≥ 1 case nhóm A **không Chờ toàn phần**; 15 Quy tắc + 6 luồng phụ + 3a + 8 Ngoại lệ (theo bước / vế) + PU-01 + TB-01…03 + 10H ≥ 1 case. Case `Chờ` **không tính phủ**.
- **Blocking severity pass = 100%** (QT02 / 04 / 05 / 06 / 07 / 10 / 12 / 15, AC01–AC10, AC12–AC22, AC23–AC26, AC34–AC36 + case `Gate:`); **0 defect Critical mở**.
- **Evidence đầy đủ** cho mọi case Pass (screenshot; số dư + lịch sử trước / sau).
- **4 hard gate phải qua cả 4 (Hồng giữ 12/12):**
  - **`data-integrity`:** mọi case nhóm A ghi `Gate: data-integrity` Pass — công thức (AC01, AC03), đặt không cộng dồn (AC04), hết hạn + về 0 (AC09, AC10), một lần theo mã đơn (AC06), **atomic (AC07 — Pass thật cần CT-FAULT, `Blocked` ≠ Pass)**, Free đặt lại (AC13), thêm người (AC15), điều chỉnh không âm (AC20), bấm đôi (AC34), `Số dư sau` từng dòng khớp, migration (P3); **0 trường hợp số dư sai / lệch / cấp trùng** (Critical).
  - **`security-test`:** 6 vai trò × 3 phần tử Pass (AC23, AC24 + A4 / A5), thu hồi quyền giữa chừng (AC33 + N13), không có UI sửa / xoá giao dịch; **0 ô Cộng điểm / nút Điều chỉnh / mục Điểm GOni lộ cho người không có quyền**.
  - **`cross-service-e2e`:** **≥ 1 case Pass E2E đủ chuỗi** thanh toán (CT-PAY) → số dư ở mục Điểm GOni → điều chỉnh → PU-01 (chuông + đẩy) → bấm → /goni (P9 E2E gộp + P1 / P7); nhánh tác vụ định kỳ (hết kỳ → Free) ≥ 1 case Pass.
  - **`multi-tenant-isolation`:** AC25 + DN-WA / DN-WB Pass; **0 rò** số dư / thông báo giữa workspace.
- **Không còn `Blocked` ở case nhóm A hard gate** (Q-05 chưa có môi trường → không sign-off, chỉ báo "design xong"). Phần `Chờ ADM-006` chặn sign-off các vế tham chiếu chéo.
- **Phủ một phần phải chốt trước sign-off (sau review 12/12/2026):** AC26 chỉ phủ vế Admin ([CDGG_502], [CDGG_503], GA-11) — giữ "phủ một phần" tới khi ADM-006 có spec; mục 16 rollback ([CDGG_156], Chờ một phần Q-09(e)) và security-test lớp máy chủ ([CDGG_224], [CDGG_362], Chờ một phần Q-13(c)) — vế đúng chữ spec tính phủ, cần BA / Dev trả lời Q-09(e), Q-13(c). GA-17…GA-29: 11 GA quy ước đã duyệt 12/12 (case phủ có điều kiện — BA / Dev trả lời khác thì rà nhóm case phụ thuộc trước sign-off); GA-21, GA-25 (đổi kỳ vọng) chờ BA → [CDGG_372] và vế hiển thị của [CDGG_523] chưa tính phủ tới khi BA chốt.
- **BA / Dev trả lời khác một GA** → rà lại nhóm case ở mục 1.4 **trước** sign-off.

## 5. Rủi ro / lane

- **Lane:** **high-risk** (6 flag ≥ 4; không phụ thuộc cách diễn giải gate) — `wiki/RISK_LANES.md` § QA.
- **Hard gates chạm (4/4, Hồng giữ 12/12):** `data-integrity` (số dư điểm đã trả tiền, RB05, sổ giao dịch bất biến, backfill) · `security-test` (2 quyền mới, kiểm quyền mọi thao tác, NL06) · `cross-service-e2e` (thanh toán QR ↔ tác vụ định kỳ ↔ Admin ↔ PU-01 ↔ app) · `multi-tenant-isolation` (diễn giải theo A004:553). Flag thêm: `regression-scope`, `flaky-risk`.

| # | Rủi ro | Mức | Ứng phó trong plan |
|---|---|---|---|
| RK-01 | **Sai số dư không lấy lại được (RB05):** hết hạn nhầm, đặt thay vì cộng dồn, cấp trùng, trừ âm → khách mất quyền lợi đã trả tiền; sổ bất biến nên không "sửa lại" | Cao | P1 / P2 / P3 lõi; kiểm `Số dư sau` từng dòng (P6); số dư trước / sau (CT-VIEW) |
| RK-02 | **Phụ thuộc thời gian / async** (00:00, +30 ngày Free, gộp 5 phút, job "vài phút", dồn nhiều kỳ cùng ngày) — **không có CT-* thì phần lớn Happy path không chạy** | Cao | GA-10 / Q-05; assert ở mốc + 6 phút (GA-02); `Blocked (Chờ Q-05)`, không đổi Expected |
| RK-03 | **Đua thanh toán ↔ hết kỳ ↔ đặt lại ADM-003:** 3 nguồn cùng ghi số dư; khoản chờ chỉ có 1 slot (V-03) | Cao | P2 (V-08), P8 (Q-04 tổ hợp, AC36), GA-05 / GA-15 |
| RK-04 | **Quyền:** ô Cộng điểm lộ cho người không có quyền → cấp điểm trái phép; UI ẩn nhưng ghi vẫn được | Cao | P4 / P6 (6 vai trò); gọi thẳng `Chờ Q-13` (cần contract) |
| RK-05 | **Cô lập workspace:** điều chỉnh nhầm A thành B; PU-01 gửi nhầm chủ; sự kiện đơn gắn sai workspace | Cao | P8 (DN-WA / DN-WB) + P7 |
| RK-06 | **Thông báo:** PU-01 gộp sai, gửi cả khi tắt; **2 PU-01 trùng mã ADM-003 / ADM-004 chưa được PM duyệt** (`DOC07:31-32`) | Trung bình–Cao | P7; GA-07; flaky (quyền trình duyệt — mục 3.2 (e)) |
| RK-07 | **Spec hở vài chỗ quan trọng** (ngày hết kỳ V-02, khoản chờ V-03, Free V-04, backfill V-06): nhiều Expected phụ thuộc GA | Trung bình–Cao | GA-01 / 05 / 06 / 14; ~40 case `Chờ` ghi rõ "KHÔNG tính phủ" |
| RK-08 | **Phụ thuộc spec chưa viết** (thanh toán QR, ADM-006, ADM-007) → E2E không trọn vẹn; AC26 / AC35 / "Dùng Goni" đo gián tiếp | Trung bình | GA-11; CT-SEED; `Chờ ADM-006` chặn sign-off tham chiếu chéo |
| RK-09 | **Case tiêu hao (số dư / giao dịch đã ghi không xoá) + seed ≈ 106 DN** → sai thứ tự chạy làm hỏng dữ liệu | Trung bình | Quy ước "dùng 1 lần / reset seed" (3.2); bảng seed đầy đủ; thứ tự chạy gợi ý; prefix `CDGG-` tách ADM-003 |
| RK-10 | **Chưa có thiết kế**; bản dev còn toast thành công (PC-SP-01) | Trung bình | GA-13: kỳ vọng đúng spec = không toast; assert chữ + hành vi |
| RK-11 | **Mã tài khoản / quyền** do Dev gán (A1…A8) lệch với plan → case không chạy được | Trung bình | Mục 3.4; ghi mapping thực khi cấp |

## 6. Liên kết

- Intake: `wiki/qa/intake/INTAKE-ADM-004.md` · Brief orchestrator: `wiki/qa/features/ADM/_brief-orchestrator.md` · **Brief writer: `wiki/qa/test-cases/_parts-ADM-004/BRIEF.md`**
- Test cases: `wiki/qa/test-cases/ADM-004.md` (sẽ gộp từ 9 part) · part: `wiki/qa/test-cases/_parts-ADM-004/ADM-004-P<n>.md`
- Test runs: `wiki/qa/test-runs/ADM-004_*.md`
- Spec: `wiki/qa/features/ADM/_src/A004.md` (symlink ASCII → `tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 004 - …md`)
- Phụ thuộc: `wiki/qa/test-plans/TP-ADM-002.md` · `wiki/qa/test-plans/TP-ADM-003.md` · `wiki/qa/test-cases/ADM-002.md` · `wiki/qa/test-cases/ADM-003.md` (chỉ tham chiếu)
- FEAT: không có (bỏ qua row 4.4)

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-12-12 | QA (qa-test-planner) | Tạo TP-ADM-004 từ INTAKE-ADM-004 + đặc tả v1.1: **9 part** (dồn lại intake §11.1 để mỗi part ≤ 55; tách P8 cũ thành P8 + P9), 36 AC đánh mã AC01…AC36 → part chủ, ma trận Quy tắc / Ngoại lệ (theo bước / vế) / 8B / 10x, **bảng seed đầy đủ** (8 gói, 8 tài khoản admin A1…A8, ≈ 106 DN theo part, 7 công cụ CT-*, mốc thời gian T*), chiến lược tenant isolation, Entry / Exit (4 hard gate, phụ thuộc ADM-002 / 003 / 005 / 006 / 007), RK-01…RK-11, automation = chưa cấu hình. |
| 2026-12-12 | QA (qa-test-case-writer, bước gộp Phase 3) | Đồng bộ với `ADM-004.md` đã gộp: bảng 1.3 thêm cột số case thực tế theo part (tổng **357 = 269 A + 88 B**; 9 part viết 360, loại 3 trùng hẳn); 3.2 (a) thêm mốc **13/12/2026** (case ô bật P4, `[giả định Q-02: theo A004:141]`) + **T-SK**; (c) thêm **A9**; thêm **(h) seed bổ sung từ Phase 3** (đổi mã tạm S-P1-01…S-P9-10 → mã chính thức; chi tiết DN-LON = giá trị tự đặt, **cần Dev xác nhận**) + làm rõ seed có sẵn; đối chiếu bằng script: mọi mã seed / tài khoản / mốc mà case dùng đều có trong TP. `status` giữ **Draft** (chờ design review). |
| 2026-12-12 | QA (qa-test-case-writer, dọn should-fix sau design review 91) | `status` **Draft → Ready** (design review pass 91, `REVIEW-ADM-004.md` loop 0). Đồng bộ với `ADM-004.md` sau khi dọn SF-1…SF-6 + nit: bảng 1.3 P4 **30 + 7 = 37**, tổng **358 = 270 A + 88 B** ([CDGG_247] thêm sau review — đổi gói bật ô sang gói 0 điểm, GA-29 chờ duyệt); bảng 3a ghi [CDGG_247]; 3.2 (a) mốc 13/12/2026 thêm [CDGG_247]; 3.2 (b) liệt kê tên gói thật `CDGG-CB`, `CDGG-NAM`, `CDGG-TC`, `CDGG-FREE`, `CDGG-BF0` (+ `CDGG-MR-T`, `CDGG-0D`, `CDGG-RB`) (nit N-2); DN-WA ghi TV2; DN-DG6 ghi hai case dùng; 4.2 thêm mục "Phủ một phần phải chốt trước sign-off" (AC26, mục 16 rollback, security-test máy chủ). |
| 2026-12-12 | QA (qa-test-case-writer, ghi nhận quyết định duyệt GA) | Hồng 2026-12-12: **đã duyệt** 11 GA quy ước thực thi / đọc chữ spec (GA-17, 18, 19, 20, 22, 23, 24, 26, 27, 28, 29); **chờ BA** GA-21, GA-25 (đổi kỳ vọng — [CDGG_372] vẫn KHÔNG tính phủ, [CDGG_523] vẫn Chờ một phần). Cập nhật chú thích frontmatter `status` (giữ Ready), đoạn GA mới ở 1.4, dòng 3a ở 1.3 (GA-29), 4.2 (phủ một phần / GA mới). Không đổi phạm vi, part, seed, Entry / Exit. |
