---
id: TP-ADM-005
feature: ADM-005 (không có FEAT spine — nguồn = đặc tả ADM-005 v1.0 trong tailieu/Gopany-App/ + INTAKE-ADM-005)
caseCode: CHTV
createdBy: QA
createdAt: 2026-12-12
status: Ready          # Draft | Ready | Executing | Signed-off — Ready: design review pass 94 (`wiki/qa/reviews/REVIEW-ADM-005.md`, loop 0 = 89 loop-back → loop 1 = 94 pass, 0 must-fix) — 272 case (A 187 / B 85, ADM-005.md); GA mới GA-14, GA-15, GA-16 đã duyệt (Hồng 2026-12-12; quy ước thực thi, không đổi kỳ vọng); chưa thực thi (chưa có build; ADM-006 / C7 chặn AC07–AC09, AC11)
lane: high-risk
platforms: [Gopany Admin web (desktop) — admin.gopany.test, app khách Gopany (chỉ để kiểm trừ điểm / không nhận chuông-đẩy)]
parts: [P1, P2, P3, P4, P5, P6]
---

# TP-ADM-005: Test Plan — [ADM-005] Cấu hình điểm GOni theo tác vụ

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md`, không có `.project-config.yml` → config inline (`wiki/qa/features/ADM/_brief-orchestrator.md` §1; discipline QA black-box; **automation = chưa cấu hình**, chỉ đánh dấu candidate). AC-source =
> - Đặc tả `ADM - 005 - Cấu hình điểm GOni theo tác vụ - thanhnt - 12-12-2026.md` (v1.0, In Review, Dev "Chưa giao", 482 dòng; đọc qua `wiki/qa/features/ADM/_src/A005.md`, trích `A005:<dòng>`): Luồng chính `:98-107`, Luồng phụ `:111-132`, Ngoại lệ 01-08 `:136-159` + bảng `:206-213`, **Quy tắc 01-12** `:223-226`, `:232-234`, `:240-244`, dữ liệu `:258-284`, UI `:317-367`, **31 tiêu chí nghiệm thu mục 11 `:378-426`**, Hiệu năng `:464-468`, Triển khai `:476-482`. Mục 8D / 9 = N/A (không contract API, mã lỗi kỹ thuật chưa chốt — chủ đích). Không có file thiết kế (`:32`, `:303-311`). Spec **không có đoạn 🔴 / ⏳** → mọi chữ trong thân là hiện hành.
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-ADM-005.md` — Quy tắc / Ngoại lệ §2.1, AC §2.2, vế không AC §2.3, flag / lane §3, ảnh hưởng chéo §4 (X-01…X-18), môi trường §5, black-box vs cần Dev §6, hồi quy R1-R8 §7, **Q-01…Q-22 §8**, **GA-01…GA-13 §9**, rủi ro RK-1…RK-8 §10, Đ-01…Đ-24 (cuối file). Plan này **không chép lại**, chỉ trỏ (`INTAKE §n`).
> - **Mã AC:** spec mục 11 là checkbox không số → dùng **AC01…AC31 theo đúng thứ tự dòng `A005:378-426`** (bảng ở mục 1.3). **Case Trace theo `AC<nn>`; nguồn trích vẫn là `A005:<dòng>`.** Đừng nhầm toast `TB-0n` với mã khác.
>
> **Vì chưa có FEAT:** bỏ bước verify `owners.qa` / `status.qa`, KHÔNG tick FEAT §4.4; không git (parent lo). Khi có FEAT → backfill `feature:`.

## 0. Quyết định của Hồng (12/12/2026, sau Phase 1) — áp dụng cho plan + Phase 3

1. **Gate high-risk → shift-left Phase 2–3**: viết plan + case theo spec hiện hành; case phụ thuộc Q chặn viết đủ bước + dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ"; Q gửi BA song song; không thu hẹp phạm vi. Q chặn rộng (Q-01…Q-06, Q-09…Q-12, Q-14, Q-20, Q-21) đã có GA → case **tính phủ có điều kiện** (điều kiện ghi ở Note), **không `Chờ` hàng loạt**.
2. **Giữ 3 hard gate:** `data-integrity` + `security-test` + `cross-service-e2e` (phần E2E phụ thuộc ADM-006 / ADM-007 chặn **sign-off**, không chặn design). `multi-tenant-isolation` **không bật** (spec: cấu hình toàn hệ thống — AC24).
3. **Chia đợt:** đợt 1 = ADM-002 + ADM-003 (xong, review 91 pass); **đợt 2 = ADM-004 + ADM-005** (plan này).
4. **Duyệt hết GA-01…GA-13** của INTAKE §9 — áp có điều kiện; case dùng GA ghi `GA-nn` ở cột Trace (sau BR / AC) + điều kiện ở Note; Expected viết như kết quả khẳng định (nhóm A nếu vế gốc có nguồn spec). BA / Dev trả lời khác một GA → rà lại các case thuộc nhóm ở mục 1.4 **trước** sign-off.
5. **Mã AC = AC01…AC31** (mục 1.3).

## 1. Scope

- **FEAT:** ADM-005 — quản trị viên Gopany Admin đặt **số điểm GOni trừ cho từng loại tác vụ Goni** trên trang **Cấu hình hệ thống › Điểm GOni theo tác vụ** (4 dòng cố định Chat · Bài đăng · Báo giá · Ảnh; số nguyên ≥ 0; 0 = miễn phí), thấy **số tiền quy đổi** (số điểm × giá mỗi điểm của ADM-007), lưu **một lần cả 4 dòng**, **áp dụng ngay** cho kết quả tạo sau lúc lưu, **không trừ bù / không hoàn**, không đè khi hai người cùng sửa, kèm 2 quyền mới (Xem / Cấu hình), Nhật ký hoạt động Trước · Sau, 3 toast TB-01…TB-03, hộp thoại "Bỏ thay đổi chưa lưu?" (đề xuất BA). Số điểm này **quyết định tiền khách trả** (A005:240).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, regression, exploratory, a11y, perf-smoke (**ĐO & GHI**), security (black-box qua UI, trong system). Gồm:

- **12 Quy tắc** (QT01…QT12), **8 Ngoại lệ** (NL01…NL08, tách theo bước — mục 1.3), **31 AC** (AC01…AC31), **3 toast** (TB-01, TB-02, TB-03), Luồng chính + Luồng phụ 01 (chỉ xem) + Luồng phụ 02 (Huỷ / rời trang) + nhánh 2b (chưa có giá), hộp thoại rời trang, Nhật ký hoạt động, Phân quyền (2 quyền mới), Dữ liệu ban đầu / phát hành, mục thanh bên mới. Test depth theo INTAKE §3: Happy / Edge / Error đủ trục trên + **biên số điểm** (0 / 1 / 100000 / sát trần / trần + 1; trống; âm; thập phân; chữ; dán) + **quy đổi tiền** (có giá / chưa có giá / 0 → Miễn phí / đổi giá khi mở) + **nguyên tử + cùng sửa + Lưu đôi** + **ma trận quyền R0–R5** + **áp dụng ngay / không bù** (E2E, chờ ADM-006) + regression + a11y + exploratory + perf-smoke.
- **Vế không có AC riêng (→ nhóm A, Trace "Quy tắc nn" / "Ngoại lệ nn")** — INTAKE §1.1 / §2.3: QT01 vế mở đường dẫn lạ / thao tác thêm tác vụ; QT03 vế Bài đăng / Báo giá + kết quả lỗi không trừ; QT04 vế làm tròn, dấu chấm nghìn, 0 → "Miễn phí" cập nhật ngay khi gõ; QT06 vế trang Goni khách; QT08 vế quyền phải kèm Xem, không dùng chung quyền cấu hình hệ thống cũ, hệ thống chặn lưu thiếu quyền dù UI ẩn (`A005:358`); QT10 vế Nhật ký từ chối (NL01, NL08); QT11 vế nút tắt khi không đổi; QT12 vế Esc (`A005:130`) và đóng tab / F5 (`A005:198`); mục 8B "không cho bỏ / không giá trị mặc định" (`A005:276`); mục 8C "đổi cấu hình không đổi lịch sử đã trừ" (`A005:283`); `A005:188` người chỉ xem vẫn thấy quy đổi + Cập nhật lần cuối; mục 10C dấu chấm nghìn khi rời ô; mục 10H "Không".
- **Hard gate `data-integrity`:** (1) số điểm cấu hình quyết định **tiền khách trả**, áp dụng ngay, **không hoàn** (QT05) → cấu hình sai đã áp dụng thì điểm đã trừ không lấy lại được; (2) **lưu nguyên tử 4 dòng** (QT11): 1 dòng sai → không dòng nào lưu; Lưu đôi = 1 lần + 1 dòng Nhật ký (AC30); (3) **không đè** khi cùng sửa (QT09); (4) lịch sử đã trừ **lưu cứng** (`A005:283`) — đổi cấu hình không đổi lịch sử / số dư; (5) Nhật ký Trước · Sau đúng, tác vụ không đổi không ghi (QT10); (6) **không bao giờ lưu số sai / cắt âm thầm** (âm, thập phân, vượt giới hạn) — Critical.
- **Hard gate `security-test` (black-box qua UI):** 2 quyền mới + ma trận R0–R5 (GA-06); quyền Cấu hình phải kèm Xem; quyền cấu hình hệ thống **cũ** không đủ; mở đường dẫn thẳng; **mất quyền giữa chừng (TB-03)**; hệ thống tự chặn lưu thiếu quyền dù UI ẩn (kiểm qua UI bằng AC23; gọi API trực tiếp `Chờ Q-06 / Q-22` — chỉ khi Dev cấp endpoint, không bịa); dán chuỗi lạ vào ô (mô tả bằng lời, không payload).
- **Hard gate `cross-service-e2e`:** Admin lưu → **dịch vụ trừ điểm Goni (ADM-006)** → số dư + lịch sử điểm "Dùng Goni" (ADM-004) → trang Goni khách + không chuông / push + Nhật ký; giá từ ADM-007. **≥ 1 case Pass E2E đủ chuỗi** (mục 4.2). ADM-006 / ADM-007 chưa có spec → phần E2E **chặn thực thi / sign-off**, không chặn thiết kế.
- **Hồi quy** R1-R8 (INTAKE §7), **exploratory + a11y + perf-smoke** (P6).

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — API lưu cấu hình, cơ chế phát hiện "đã có người lưu" (QT09), kiểm quyền ở API, giới hạn kiểu số (Q-03), transaction nguyên tử, cache đồng bộ sang app, định dạng lịch sử điểm. QA chỉ kiểm hệ quả quan sát được qua UI (+ công cụ Dev ở mục 3.4).
- **A005 mục 12 `:430-438` (KHÔNG viết case):** giá mỗi điểm — nơi cấu hình (**ADM-007**, chưa có spec); trừ điểm khi dùng / lượt lỗi không trừ / chặn hết điểm / **bảng điểm theo tác vụ ở trang Goni** (**ADM-006**, chưa có spec) — ADM-005 chỉ kiểm **hệ quả của cấu hình** (số trừ đúng số lưu, không bù) khi có cơ chế trừ (GA-01), không kiểm logic ADM-006; thêm loại tác vụ mới; số điểm khác nhau theo gói; hẹn ngày áp dụng.
- **Lịch Goni (US4) / hạn mức 5 giờ / tác vụ "giọng nói"** (Q-07, Q-08): ghi nhận chéo, chuyển BA — tối đa **1** case `Chờ Q-07` (P5), không tính phủ.
- **Cách hiển thị số dư và lịch sử điểm ở ADM-004:** chỉ **đọc** để đối chiếu; case của ADM-004 do run ADM-004 viết — không lặp.
- **Đánh giá bố cục / màu / khoảng cách** — không có thiết kế: assert chữ nguyên văn + hành vi; "viền" / "màu" kiểm bằng quan sát, ghi nhận (GA-12 / Q-20).
- **Nhật ký lỗi hệ thống (NL02, NL07)** = log kỹ thuật, không black-box → không case, ghi nhận (GA-10).
- **Chạy automation:** chưa cấu hình — Phase 4/5 bỏ qua (GA-12).

### 1.3 Chia part cho qa-test-case-writer (Phase 3)

**6 part, 6 writer, mỗi part một file** `wiki/qa/test-cases/_parts-ADM-005/ADM-005-P<n>.md`; brief chi tiết cho writer ở `wiki/qa/test-cases/_parts-ADM-005/BRIEF.md`. INTAKE §11.1 gợi ý 4 part (P2 55–65, P3 50–60, P4 50–60 — **vượt trần 55**); plan **tách P4 cũ thành P4 (cùng sửa + phân quyền) và P5 (áp dụng / trừ điểm / khách — E2E chờ ADM-006) + P6 (hồi quy + a11y + exploratory + perf-smoke + E2E gộp)**, và tách P2 / P3 cũ lại theo trục "sửa + validation" vs "Huỷ / rời trang + Nhật ký + toast lỗi" để mỗi part ≤ 55. Tách riêng P5 còn để **gom toàn bộ case chặn thực thi vì ADM-006** vào một file (dễ lập lịch). **Ước ≈ 210–260 case** (INTAKE 190–230 cho 4 part; chênh do chia 6 part, tách a11y / exploratory / E2E gộp khỏi phân quyền, và bảng biên số điểm). **Trần cứng mỗi part = 55 case**; vượt → dừng, báo orchestrator, không tự đổi dải ID.

**Dải ID (mã theo part, không chồng; mỗi dải 70 số, trần 55 → dư ~15). ID trong part giữ nguyên sau gộp.**

| Part | Tên | Dải ID part | Ước số case | Thực tế sau gộp (A + B = tổng) | Trần | File |
|---|---|---|---|---|---|---|
| **P1** | Hiển thị + quy đổi tiền + dữ liệu ban đầu + lỗi tải trang | `CHTV_001 – CHTV_070` | 38–46 | 31 + 11 = 42 (loại [CHTV_033]) | 55 | `ADM-005-P1.md` |
| **P2** | Sửa và lưu + validation số điểm + nguyên tử (QT11) | `CHTV_071 – CHTV_140` | 42–50 | 34 + 17 = 51 | 55 | `ADM-005-P2.md` |
| **P3** | Huỷ / rời trang + Nhật ký + Lưu đôi + mất mạng (TB-02) | `CHTV_141 – CHTV_210` | 38–46 | 38 + 14 = 52 | 55 | `ADM-005-P3.md` |
| **P4** | Cùng sửa (TB-01) + Phân quyền R0–R5 + mất quyền (TB-03) | `CHTV_211 – CHTV_280` | 40–50 | 38 + 13 = 51 | 55 | `ADM-005-P4.md` |
| **P5** | Áp dụng ngay / trừ điểm / không bù / khách (E2E chờ ADM-006) | `CHTV_281 – CHTV_350` | 26–34 | 31 + 6 = 37 | 55 | `ADM-005-P5.md` |
| **P6** | Hồi quy R1-R8 + a11y + exploratory + perf-smoke + E2E gộp (gate) | `CHTV_351 – CHTV_420` | 26–34 | 15 + 24 = 39 | 55 | `ADM-005-P6.md` |
| **Tổng** | | | **≈ 210–260** | **187 + 85 = 272** (273 viết, loại 1 trùng; ID giữ nguyên dải part — `ID-MAP.md`) | | `ADM-005.md` (đã gộp) |

**Bảng AC (AC01…AC31 = thứ tự `A005:378-426`) → part chủ (mỗi AC đúng 1 part — 7 + 6 + 7 + 6 + 5 + 0 = 31 ✓):**

| AC | Dòng | Kịch bản rút gọn | Trace chính | Part chủ |
|---|---|---|---|---|
| AC01 | `:378` | Mở trang → 4 dòng đúng thứ tự, đơn vị, số điểm; "Cập nhật lần cuối … bởi …" đúng lần lưu gần nhất | QT01, 8A | **P1** |
| AC02 | `:379` | Giá 200 ₫, Ảnh 10 → "≈ 2.000 ₫"; Chat 0 → "Miễn phí" | QT04, GA-02 | **P1** |
| AC03 | `:380` | Chưa có giá → không có cột quy đổi + câu đầu trang nguyên văn | QT04, nhánh 2b, GA-02 | **P1** |
| AC04 | `:381` | Không có nút thêm / bỏ / đổi tên tác vụ | QT01 | **P1** |
| AC05 | `:384` | Sửa Ảnh 10 → 15 → "≈ 3.000 ₫", "Đã sửa", nút Lưu bật | QT04, bước 3 | **P2** |
| AC06 | `:385` | Lưu → không toast; "Đã sửa" mất; "Cập nhật lần cuối" đổi; nút tắt | bước 7, PC-SP-01, GA-08 | **P2** |
| AC07 | `:386` | Sau lưu, khách tạo 2 ảnh → trừ 30 (2 × 15) | QT03, QT05, GA-01 | **P5** |
| AC08 | `:387` | Ảnh đang tạo dở lúc lưu (bắt đầu khi còn 10) → trừ 10 / ảnh | QT05, GA-11 | **P5** |
| AC09 | `:388` | Ảnh tạo trước lưu → lịch sử vẫn ghi 10, không trừ bù | QT05, 8C, GA-01 | **P5** |
| AC10 | `:389` | Nhật ký "Sửa Điểm GOni theo tác vụ", chỉ dòng "Ảnh — 10 → 15" | QT10, GA-10 | **P3** |
| AC11 | `:390` | Chat 1 → 0, lưu → khách chat không bị trừ | QT02, QT03, GA-01 | **P5** |
| AC12 | `:393` | Xoá trống Bài đăng + sửa đúng Ảnh → Lưu → "Số điểm không được để trống.", không dòng nào lưu | NL03, QT11 | **P2** |
| AC13 | `:394` | Ô không nhận dấu trừ / thập phân; dán "-5" / "1.5" → "Số điểm không hợp lệ. Vui lòng nhập số nguyên từ 0." | NL04, 10C, GA-04 | **P2** |
| AC14 | `:395` | Số rất lớn → "Số điểm vượt giới hạn hệ thống. Vui lòng nhập số nhỏ hơn." | NL05, QT02, GA-03 | **P2** |
| AC15 | `:396` | Nhập 100000 → lưu được | QT02 | **P2** |
| AC16 | `:399` | Sửa 2 dòng → Huỷ thay đổi → về số đã lưu, không hỏi lại | bước 3a, QT12 | **P3** |
| AC17 | `:400` | Sửa 1 dòng → bấm mục khác ở thanh bên → hộp thoại "Bỏ thay đổi chưa lưu?"; Ở lại / Bỏ thay đổi | bước 3b, QT12, GA-09 | **P3** |
| AC18 | `:401` | Sửa rồi đóng tab → trình duyệt hỏi xác nhận | `A005:198`, GA-09 | **P3** |
| AC19 | `:404` | A, B cùng mở; B lưu Ảnh 15; A sửa Chat 2 rồi lưu → TB-01 (nút Tải lại, không tự tắt); Chat vẫn 1, Ảnh vẫn 15 | QT09, NL06, GA-05 | **P4** |
| AC20 | `:405` | A bấm Tải lại → Ảnh 15, Chat 1, hết "Đã sửa" | TB-01, GA-05 | **P4** |
| AC21 | `:408` | Không quyền Xem → không có mục ở thanh bên; mở đường dẫn → "Không có quyền truy cập" | QT08, NL01, GA-06 | **P4** |
| AC22 | `:409` | Có Xem, không Cấu hình → ô khoá, không nút, dòng "Bạn chỉ có quyền xem cấu hình này." | QT08, nhánh 2a, GA-06 | **P4** |
| AC23 | `:410` | Gỡ quyền Cấu hình khi đang sửa, bấm Lưu → TB-03, chuyển chỉ xem, số không đổi | QT08, NL08, GA-06 | **P4** |
| AC24 | `:413` | Cấu hình như nhau cho mọi workspace; tài khoản không có vai trò quản trị không xem / sửa được | `DOC01:133` | **P4** |
| AC25 | `:416` | Lưu thành công, Huỷ thay đổi → không toast | PC-SP-01 | **P3** (vế Huỷ; vế Lưu đã nằm trong AC06 — P2 ghi `AC25 (liên quan)`) |
| AC26 | `:417` | Mất mạng khi Lưu → TB-02, tự tắt 8 giây, số đang sửa còn nguyên | NL07, TB-02 | **P3** |
| AC27 | `:418` | Đổi số điểm → không chủ doanh nghiệp nào nhận chuông / push | QT06, GA-01 | **P5** |
| AC28 | `:419` | Không tải được trang → "Không tải được cấu hình điểm GOni." + Thử lại | NL02 | **P1** |
| AC29 | `:422` | Sau phát hành: 4 tác vụ đều 1; Nhật ký chưa có dòng của trang này | QT07, GA-13 | **P1** |
| AC30 | `:425` | Bấm Lưu hai lần liên tiếp → 1 lần lưu, 1 dòng nhật ký | QT11, GA-05 | **P3** |
| AC31 | `:426` | Đổi giá ở ADM-007 khi trang mở → tải lại thấy tiền mới, số điểm không đổi | QT04, 8C, GA-02 | **P1** |

**Quy tắc / Ngoại lệ / toast / luồng / mục dữ liệu → part chủ (mỗi mục đúng 1 part; mục tách theo bước / vế ghi rõ từng vế đúng 1 part):**

| Mục | Part chủ | Ghi chú phạm vi |
|---|---|---|
| **QT01** (4 tác vụ cố định, không thêm / bỏ / đổi tên) | P1 | AC04 + mở đường dẫn lạ + tên tác vụ không sửa được; **8B** "không cho bỏ / không giá trị mặc định" cũng P1; vị trí mục thanh bên "ngay dưới Trừ tài nguyên" (`A005:302`) = P1 (xem trang) |
| **QT02** (bắt buộc, nguyên ≥ 0, không trần nghiệp vụ, 0 = miễn phí) | P2 | Biên 0 / 1 / 100000; vế "0 = không trừ" ở khách = P5 (AC11) |
| **QT03** (trừ theo từng kết quả; lỗi không trừ) | P5 | Chat / Bài đăng / Báo giá / Ảnh × số; kết quả lỗi không trừ `Chờ Q-01` |
| **QT04** (quy đổi tiền) | P1 | Có giá / chưa có giá / 0 → "Miễn phí" / ngay khi gõ / dấu chấm nghìn / làm tròn; **vế cột quy đổi khi đang SỬA ở AC05 = P2** chỉ ghi Trace |
| **QT05** (áp dụng ngay, đang tạo dở, không bù) | P5 | |
| **QT06** (không chuông / push khách) | P5 | AC27; vế "trang Goni khách hiện bảng mới nhất" = ADM-006 → `Chờ Q-01 / Q-18` |
| **QT07** (ban đầu = 1) | P1 | AC29; vế "chưa trừ trước khi ADM-006 bật" (`A005:478`) = P5 |
| **QT08** (2 quyền mới, Cấu hình kèm Xem, không dùng chung quyền cũ) | P4 | |
| **QT09** (cùng sửa không đè) | P4 | |
| **QT10** (Nhật ký 1 dòng + bảng Thay đổi) | P3 | vế Nhật ký **từ chối** (NL01 / NL08) = P4 |
| **QT11** (nguyên tử; Lưu khi không đổi: nút tắt) | P2 | nguyên tử + nút tắt khi không đổi; **Lưu đôi (AC30) = P3** |
| **QT12** (rời trang hỏi xác nhận) | P3 | Esc, đóng tab / F5, Back / URL / logo / Đăng xuất (GA-09) |
| **Ngoại lệ 01** (không quyền Xem) | P4 | vế Nhật ký truy cập bị từ chối — P4 (GA-10, "nếu xem được") |
| **Ngoại lệ 02** (không tải được cấu hình) | P1 | Nhật ký lỗi hệ thống = không black-box, không case |
| **Ngoại lệ 03 / 04 / 05** (trống / không hợp lệ / vượt giới hạn) | P2 | |
| **Ngoại lệ 06** (người khác đã lưu → TB-01) | P4 | |
| **Ngoại lệ 07** (mất mạng / lỗi hệ thống khi Lưu → TB-02) | P3 | |
| **Ngoại lệ 08** (mất quyền Cấu hình → TB-03) | P4 | vế Nhật ký thao tác bị từ chối — P4 |
| **TB-01** | P4 | Cảnh báo, nút Tải lại, không tự tắt |
| **TB-02** | P3 | Lỗi, 8 giây, không nút, giữ số đang sửa |
| **TB-03** | P4 | Lỗi, 8 giây, chuyển chỉ xem |
| **Luồng chính bước 2 / 3 / 4–7** | bước 2 → P1; bước 3 ("Đã sửa", nút bật) + 4–7 → P2 | |
| **Luồng phụ 01 / nhánh 2a** (chỉ xem; vẫn thấy quy đổi + Cập nhật lần cuối `A005:188`) | P4 | |
| **Nhánh 2b** (chưa có giá) | P1 | |
| **Luồng phụ 02: 3a (Huỷ)** / **3b (rời trang)** | P3 | lỗi tại chỗ mất khi Huỷ (`A005:121`) = P3; nhiều ô cùng lỗi = P2 |
| **8A "Cập nhật lần cuối"** | khi mở trang (AC01, trước lần lưu đầu — GA-08 ĐO & GHI) **P1**; sau lưu (AC06) **P2** | |
| **8C** (đổi cấu hình không đổi lịch sử đã trừ / số dư) | P5 | |
| **10C** (ô chỉ nhận chữ số, dấu chấm nghìn khi rời ô) | P2 | Ghi chú cuối trang `A005:332` = P1 |
| **10H** "Không lưu từng dòng riêng" P2 · "Không đè" P4 · "Không trừ bù" P5 · "Không chuông" P5 · "Không toast" P2 (Lưu) + P3 (Huỷ) | | |
| **Hiệu năng mục 15** | P6 | ĐO & GHI (không số — GA-12); "kết quả ngay sau lưu đã trừ theo số mới" = P5 |
| **Triển khai mục 16** (thanh bên có thêm mục; quay lại bản cũ giữ số đã cấu hình; không báo khách) | thanh bên P1; không báo khách P5; quay lại bản cũ P6 (cần Dev — ghi nhận) | |
| **Hồi quy R1-R8, a11y, exploratory, E2E gộp** | P6 | Part khác chỉ ghi Note điểm giao |
| **Q-07 (lịch Goni × điểm)** | P5 | tối đa 1 case `Chờ Q-07`, KHÔNG tính phủ |

**Quy tắc sở hữu:** một part giữ — viết + tính phủ; part khác chỉ ghi Trace (`<mã> (liên quan)`), **không viết lại, không tham chiếu theo ID của part khác** (ID chỉ ổn định sau gộp). Dữ liệu seed dùng chung (mục 3.2), mỗi part tự seed lại; **mọi mã seed phải có trong bảng 3.2** — cần mã mới thì ghi vào mục "Q / GA / seed mới đề xuất" của part để orchestrator merge bổ sung vào plan.

**Part chịu hard gate / flag · dữ liệu · Q-GA liên quan (writer part nào đọc dòng của mình):**

| Part | Gate / flag | Dữ liệu chính (mục 3.2) | Q / GA liên quan |
|---|---|---|---|
| **P1** | `data-integrity` (hiển thị số đúng), `regression-scope` (thanh bên) | A1, A3; CFG-BD / CFG-STD / CFG-C0; GIA-200 / GIA-0 / GIA-500 / GIA-BO / GIA-LE; ENV-SACH; C2 (chặn request tải) | Q-02 → **GA-02**, Q-09 → **GA-07**, Q-10 → **GA-08**, Q-21 → **GA-13**, Q-16, Q-13, Q-19 |
| **P2** | **`data-integrity` (lõi)**, `security-test` (chuỗi lạ — lời) | A1; CFG-STD / CFG-A15 / CFG-100K / CFG-MAX; bảng giá trị nhập GT-* | Q-03 → **GA-03**, Q-04 → **GA-04**, Q-10 → GA-08, Q-11(d) → GA-09, Q-17 |
| **P3** | **`data-integrity` (lõi)**, `flaky-risk` | A1, A2 (phiên 2), A8 (xem Nhật ký); CFG-STD / CFG-A15; C1 (offline); 2 phiên | Q-05 → **GA-05** (Lưu đôi), Q-11 → **GA-09**, Q-12 → **GA-10**, Q-15, Q-16 |
| **P4** | **`security-test` (lõi)**, **`data-integrity`** (không đè), `flaky-risk` | A1…A8; VT-*; WS-A / WS-B / WS-C (AC24); 2 phiên / 2 tab; C8 (quản lý Vai trò) | Q-05 → **GA-05**, Q-06 → **GA-06**, Q-12 → GA-10, Q-13, Q-15, Q-22 |
| **P5** | **`cross-service-e2e`**, **`data-integrity`** (không bù), `flaky-risk` | A1; DN-A / DN-B / DN-C + chủ; KQ-*; GIA-200; C5 (tác vụ ảnh chậm), C7 (xem số dư / lịch sử điểm) | Q-01 → **GA-01**, Q-14 → **GA-11**, Q-18, Q-07, Q-08 (ghi nhận) |
| **P6** | **`cross-service-e2e` (ca gộp)**, `regression-scope`, `flaky-risk`, a11y, perf | mọi seed; 2 trình duyệt; axe / bàn phím; C10 | Q-20 → **GA-12**, Q-13, Q-15, Q-16, mọi GA (đối chiếu) |

### 1.4 Giả định minh bạch GA-01…GA-16 (GA-01…GA-13 Hồng duyệt 12/12/2026 — áp có điều kiện; GA-14…GA-16 Hồng duyệt 2026-12-12)

Câu chữ đầy đủ + điều kiện áp ở **INTAKE §9** (không chép lại). Bảng sau chỉ nêu **nhóm case ảnh hưởng nếu BA / Dev trả lời khác**:

| GA | Từ Q | Nội dung rút gọn | Part ảnh hưởng |
|---|---|---|---|
| GA-01 | Q-01 | Case trừ điểm viết đúng chữ mục 11, giả định môi trường có cơ chế trừ đọc cấu hình + QA xem được số dư / lịch sử "Dùng Goni"; chưa có → `Blocked` (không Fail / NA), "KHÔNG tính phủ cho tới khi ADM-006 bật" (= Note case "Blocked / phủ có điều kiện GA-01": tính phủ thiết kế, chưa tính phủ thực thi / sign-off cho tới khi có ADM-006 + C7 và Pass) | P5, P6 |
| GA-02 | Q-02 | Dev seed giá 200 ₫ + trạng thái "chưa có giá"; không có màn cấu hình giá; AC31 = Dev seed lại giá khi trang mở; giá lẻ / giá 0 / giá bị bỏ → ĐO & GHI | P1, P6 |
| GA-03 | Q-03 | Trần = 2.147.483.647 (đề xuất CH-ADM-031 ⏳); biên 647 lưu được / 648 lỗi NL05; AC15 100000 lưu được; sát trần hiển thị quy đổi ĐO & GHI | P1, P2 |
| GA-04 | Q-04 | Gõ bàn phím: chỉ chữ số; **dán** "-5" / "1.5" → giữ chuỗi, báo lỗi **khi bấm Lưu**; mọi lỗi NL03–05 assert khi Lưu; lỗi sớm hơn → ĐO & GHI; dán "1.000" / số 0 đầu / khoảng trắng / nhiều dòng → ĐO & GHI | P2 |
| GA-05 | Q-05 | "Người khác đã lưu" = một lần lưu thành công bất kỳ (kể cả cùng email, tab / trình duyệt khác) sau lúc mở trang; sau TB-01 Lưu lại → vẫn TB-01; Huỷ sau TB-01 → ĐO & GHI; Lưu đôi = 1 lần + 1 dòng, TB-01 giả → finding; TB-01 còn sau 30 giây | P3 (AC30), P4 |
| GA-06 | Q-06 | Ma trận R0–R5: R0 / R5 không mục, mở URL → "Không có quyền truy cập"; R1 chỉ xem; R2 sửa; R3 chỉ Cấu hình → ĐO & GHI; R4 quyền cũ không vào được; mất quyền Xem giữa chừng → ĐO & GHI; kiểm quyền API chỉ khi Dev cấp endpoint | P4, P6 |
| GA-07 | Q-09 | Giá 200 ₫ số nguyên → không làm tròn; mẫu "≈ N ₫"; 0 → "Miễn phí"; giá lẻ / giá 0 / ô trống khi gõ → ĐO & GHI; số tiền lớn: không cắt chữ số | P1 |
| GA-08 | Q-10 | Sau lưu "Cập nhật lần cuối" khớp `HH:mm dd/MM/yyyy` + email người lưu, giờ ≈ giờ lưu ±1 phút; trước lần lưu đầu → ĐO & GHI | P1, P2 |
| GA-09 | Q-11 | Bấm mục khác thanh bên → hộp thoại (AC17); Esc = Ở lại; đóng tab / F5 → hộp thoại trình duyệt (chữ không assert); Back / URL / logo / breadcrumb / Đăng xuất, bấm nền / nút X → ĐO & GHI; gõ lại đúng số đã lưu → "Đã sửa" mất, nút tắt, rời không hỏi | P2 (vế Đã sửa), P3 |
| GA-10 | Q-12 | Nhật ký: 1 dòng "Sửa Điểm GOni theo tác vụ", bảng Thay đổi đúng tác vụ đổi "<Tác vụ> — a → b"; Đối tượng + định dạng số nghìn → ĐO & GHI; Nhật ký từ chối assert nếu xem được; Nhật ký lỗi hệ thống không black-box | P3, P4 |
| GA-11 | Q-14 | "Đang tạo dở" = yêu cầu đã được dịch vụ nhận trước lúc lưu; cả lần tạo (vd 4 ảnh) theo số lúc bắt đầu lần tạo; cần Dev giữ tác vụ; không có → `Blocked` | P5 |
| GA-12 | Q-20 | Chrome mới nhất + 1 trình duyệt thứ hai (Firefox hoặc Safari) cho smoke; a11y = checklist cơ bản, finding Low / Medium không chặn; hiệu năng "tức thì" ĐO & GHI; automation chỉ đánh dấu candidate | P6 (+ mọi part Automation candidate) |
| GA-13 | Q-21 | AC29 chạy **đầu tiên, một lần** trên môi trường sạch (Dev reset); mọi case sửa chạy sau; không có môi trường sạch → `Blocked` | P1 |
| GA-14 *(đã duyệt 12/12)* | — (Phase 3) | Quy ước thực thi: cửa sổ quan sát "không chuông / đẩy" = 10 phút sau lần lưu cuối + mở lại danh sách chuông (A005:233, :418) — case A 306, 307, 308, 365 (bước 7): phủ có điều kiện | P5, P6 |
| GA-15 *(đã duyệt 12/12)* | Q-35 | Quy ước thực thi: lịch sử "Dùng Goni" ghi riêng hoặc gộp theo ngày đều đạt; đối chiếu bằng số dư trước / sau + tổng "Dùng Goni" đúng loại tăng đúng N; nhãn tác vụ phải có (A004:394) — 24 case A (248, 281–310, 358, 360, 365): phủ có điều kiện | P4 (248), P5, P6 |
| GA-16 *(đã duyệt 12/12)* | Q-34 | Quy ước thực thi: đổi quyền giữa phiên → tải lại trước, chưa thấy quyền mới thì đăng xuất / đăng nhập lại, ghi bước thấy quyền mới; kỳ vọng nghiệp vụ không đổi; thời điểm thật ĐO & GHI ở 258 — case A 237, 242, 243: phủ có điều kiện | P4 |

**Phần `Chờ` (không suy ra được), ước:** Q-01 phần ADM-006 chưa chốt (kết quả lỗi không trừ, trang Goni khách số mới) ≈ 3 (P5) · Q-07 (lịch Goni) ≈ 1 (P5) · Q-06(e) API kiểm quyền ≈ 1–2 (P4) · Q-13 (hai thông báo cùng lúc) ≈ 1–2 (P4 / P1) · còn lại **ĐO & GHI** (không `Chờ`). Tổng `Chờ` toàn phần ≈ 6–9 (≈ 3%).

## 2. Test types áp dụng

Intake: lane `high-risk`; 5 flag; hard gate `data-integrity` + `security-test` + `cross-service-e2e`; testDepth sâu (INTAKE §3).

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC01…AC31 mỗi AC ≥ 1 case **không Chờ toàn phần**; QT01…QT12 + NL01…NL08 (theo bước) + TB-01…TB-03 ≥ 1 case; vế không AC → nhóm A, Trace theo Quy tắc / Ngoại lệ (P1–P5) |
| System / E2E | ✅ | **System:** state-transition trang (bình thường ↔ Đã sửa ↔ Lưu / Huỷ / Rời trang / Tải lại / Mất quyền / Mất mạng — P2, P3, P4); decision table {quyền × có giá × ô hợp lệ → hiển thị / nút} (P1, P4); biên số điểm 0 / 1 / 100000 / 2.147.483.647 / 2.147.483.648 / rất lớn; trống, âm, thập phân, chữ, dán (P2); pairwise 4 tác vụ × {đổi / không đổi} × {hợp lệ / sai} (ít nhất 1 sai + 3 đúng → không lưu dòng nào — P2). **E2E** (`cross-service-e2e`, hard gate): Admin lưu → khách tạo Ảnh / Chat / Bài đăng / Báo giá → số dư + lịch sử điểm → không chuông / push (P5 + ca gộp P6). Admin web: Playwright chỉ để **thiết kế** (không viết code — GA-12) |
| Security (black-box, trong System) | ✅ | Hard gate: ma trận R0–R5, mất quyền giữa chừng, quyền cũ không đủ, mở URL thẳng, Cấu hình phải kèm Xem (P4); chuỗi lạ vào ô — mô tả bằng lời (P2, P6). API: chỉ khi Dev cấp endpoint (Q-06 / Q-22) — **không bịa endpoint, không payload** |
| Data-integrity | ✅ | **Hard gate:** P2 (nguyên tử, biên), P3 (Lưu đôi, Nhật ký, mất mạng), P4 (không đè), P5 (không bù, lịch sử lưu cứng) |
| Regression | ✅ | `regression-scope`: R1-R8 ở P6 (INTAKE §7); manual, `Automation candidate` (GA-12) |
| Exploratory | ✅ | P6 charter (tối đa ~8, ghi trong Purpose): 2 tab cùng một tài khoản; Lưu đôi + mất mạng đúng lúc; sửa → đổi quyền ở tab khác → Lưu; Back / đổi URL / Đăng xuất giữa lúc có thay đổi; dán nhiều dạng số (mô tả bằng lời); thu / phóng cửa sổ; Tải lại khi đang offline; sửa nhanh nhiều ô rồi Huỷ / Lưu |
| Accessibility (a11y) | ✅ | P6: ô số có nhãn đọc được (tên tác vụ + đơn vị + "điểm"); "Đã sửa" không chỉ bằng màu; lỗi tại chỗ gắn với ô; hộp thoại giữ focus, Esc = Ở lại, trả focus; TB-01 (không tự tắt) đọc được + tới được bằng bàn phím; thứ tự Tab ô → Huỷ thay đổi → Lưu; nút khoá / tắt có trạng thái đọc được. Kiểm tay + extension (axe) — không code; finding Low / Medium, không chặn sign-off (GA-12) |
| Perf-smoke | ✅ | **ĐO & GHI, không assert** (spec chỉ "gần như tức thì", `A005:466`): thời gian mở trang, thời gian lưu (P6); độ trễ "kết quả ngay sau lưu đã trừ số mới" (P5, Q-18). Ghi trình duyệt, build, mạng |
| API (REST-assured / Karate) | ☐ (có điều kiện) | Chỉ khi Dev cấp contract kiểm quyền / lưu (Q-06, Q-22). **Chưa cấu hình** (`projectConfig.qa.automation` = null) |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env:** project chưa khai báo local / staging / uat (config inline). **Chạy chính = môi trường test có Gopany Admin `admin.gopany.test` (Cấu hình hệ thống › Điểm GOni theo tác vụ) + app khách đọc cấu hình từ Admin test** (INTAKE §5). **Chưa có thông tin:** URL / build ADM-005 (Dev "Chưa giao", A005:25), bản có ADM-004 / ADM-006 / ADM-007 hay không (Q-01, Q-02). Chặn **thực thi**, không chặn viết case.
- **Build:** mỗi run ghi build / commit + "ADM-005 v1.0 (12/12/2026)". Spec đổi → rà plan + case trước khi chạy.
- **Trình duyệt:** admin desktop **Chrome ổn định mới nhất** (chính) + 1 trình duyệt thứ hai (Firefox hoặc Safari) cho smoke (GA-12). Đa phiên = **"phiên 1 / phiên 2"** (2 profile hoặc 2 tab; ghi rõ tài khoản mỗi phiên). Hộp thoại đóng tab / F5 là hộp thoại **của trình duyệt** (`A005:198`): chữ không assert.
- **Công cụ:** C1 DevTools offline / throttle (TB-02, mất mạng); C2 chặn request tải trang (AC28); C3 2 profile / 2 tab; C4 Dev reset môi trường sạch (AC29); C5 Dev giữ / làm chậm tác vụ tạo ảnh (AC08); C6 Dev seed / đổi giá mỗi điểm (GA-02); C7 xem số dư + lịch sử điểm của workspace test (ADM-004 / ADM-006); C8 màn Vai trò quản trị (gỡ / cấp quyền giữa chừng); C9 Nhật ký hoạt động (loại Thay đổi dữ liệu); C10 đồng hồ đo thời gian + đối chiếu giờ máy.

### 3.2 Chiến lược dữ liệu test — BẢNG SEED ĐẦY ĐỦ

> **Writer chỉ được dùng mã seed có trong bảng dưới.** Cần mã mới → ghi vào mục "Q / GA / seed mới đề xuất" của part để orchestrator merge bổ sung vào plan. Số liệu / email thật điền khi được cấp. **Không** dùng dữ liệu production. Ký hiệu do plan đặt (dùng nguyên trong case).
>
> **Quy ước tên:** **A1, A2, A3… = tài khoản ADMIN** (Gopany Admin, đăng nhập Gopany SSO). Trong spec `A` / `B` ở AC19–AC20 = **A1 (phiên 1)** / **A2 (phiên 2)**. **Chủ doanh nghiệp** viết "chủ DN-A", "chủ DN-B", "chủ DN-C" (tài khoản / profile trình duyệt riêng) — **không** dùng "chủ A1". **DN-A / DN-B / DN-C trong plan này chỉ có nghĩa theo bảng dưới** (khác DN-A / DN-B của ADM-003). Đa phiên ghi **"phiên 1 / phiên 2"**.
>
> **Hệ quả (RK-01):** cấu hình **ghi đè, áp dụng ngay, không hoàn** → mọi case ghi cấu hình là **case tiêu hao**: Precondition ghi "đặt lại CFG-STD trước khi chạy"; kết thúc đặt lại CFG-STD; case trừ điểm (P5) tiêu hao số dư → ghi số dư trước / sau.

**(a) Tài khoản admin và vai trò:**

| Mã | Vai trò seed (tên vai trò) | Quyền (nhóm "Gói và thanh toán" + khác) | Ma trận | Trạng thái | Dùng cho |
|---|---|---|---|---|---|
| **A1** | VT-XEM-CH | **Xem điểm GOni theo tác vụ** + **Cấu hình điểm GOni** | R2 | hoạt động; tài khoản chính, "phiên 1" | P1…P6 (sửa / lưu) |
| **A2** | VT-XEM-CH (cùng vai trò, **email khác A1**) | Xem + Cấu hình | R2 | hoạt động; "phiên 2" (người thứ hai — kiểm "bởi <email người lưu>", cùng sửa) | P3, P4, P6 |
| **A3** | VT-XEM | chỉ **Xem điểm GOni theo tác vụ** | R1 | hoạt động | P1 (xem), P4 (chỉ xem) |
| **A4** | VT-KHONG-QUYEN-MOI | vai trò quản trị **không** có 2 quyền mới (vd chỉ "Quản lý gói dịch vụ") | R0 | hoạt động | P4 |
| **A5** | VT-CH-KHONG-XEM | chỉ **Cấu hình điểm GOni**, **không** Xem (cố tình — QT08 cấm; GA-06 ĐO & GHI nếu Vai trò cho gán) | R3 | hoạt động; có thể không tạo được | P4 |
| **A6** | VT-CAUHINH-CU | chỉ quyền cấu hình hệ thống **cũ** (vd cho Trừ tài nguyên), không 2 quyền mới | R4 | hoạt động | P4, P6 (R1 Trừ tài nguyên) |
| **A7** | (không vai trò quản trị) | tài khoản SSO **chưa gán vai trò quản trị** | R5 | hoạt động | P4 (AC24) |
| **A8** | VT-QL-VAITRO | quyền sửa **Vai trò quản trị** (gỡ / cấp 2 quyền mới cho VT-XEM-CH, VT-XEM giữa chừng) + quyền xem **Nhật ký hoạt động** (loại Thay đổi dữ liệu) | — | hoạt động; **không** dùng để sửa cấu hình điểm | P3 (đối chiếu Nhật ký), P4 (AC23, R3), P6 |
| **VT-ADMIN-CU** | vai trò **Admin** sẵn có từ trước phát hành | kiểm sau phát hành đã có 2 quyền mới chưa (GA-06 ĐO & GHI) | — | có sẵn | P4 |

**(b) Cấu hình số điểm (bộ giá trị "đặt về / kỳ vọng") — mỗi bộ là 4 giá trị theo thứ tự Chat · Bài đăng · Báo giá · Ảnh:**

| Mã | Chat · Bài đăng · Báo giá · Ảnh | Dùng cho |
|---|---|---|
| **CFG-BD** | 1 · 1 · 1 · 1 | Trạng thái khi phát hành (QT07, AC29) — chỉ xuất hiện **một lần** trên ENV-SACH |
| **CFG-STD** | 1 · 5 · 5 · 10 | **Mốc chuẩn** (khớp `A005:100`); đặt lại trước / sau mọi case ghi |
| **CFG-A15** | 1 · 5 · 5 · 15 | AC05–AC07, AC19–AC20 (B lưu Ảnh 15), AC10 |
| **CFG-C0** | 0 · 5 · 5 · 10 | AC02 (Chat 0 → "Miễn phí"), AC11 |
| **CFG-C2** | 2 · 5 · 5 · 10 | AC19 (A sửa Chat 2) |
| **CFG-100K** | 1 · 5 · 5 · 100000 (hoặc ô nào = 100000) | AC15 |
| **CFG-MAX** | một ô = 2.147.483.647 | GA-03 (biên lưu được) |
| **CFG-0ALL** | 0 · 0 · 0 · 0 | QT02 (đặt cả 4 = 0, Q-17 ghi nhận — không tự thêm kỳ vọng cảnh báo) |

**(c) Giá mỗi điểm GOni (ADM-007 chưa có spec — Dev seed, GA-02):**

| Mã | Giá | Dùng cho |
|---|---|---|
| **GIA-200** | 200 ₫ / điểm | AC02, AC05 (Ảnh 10 → "≈ 2.000 ₫", 15 → "≈ 3.000 ₫"; Chat 1 → "≈ 200 ₫"; 5 → "≈ 1.000 ₫") |
| **GIA-0** | **chưa có giá** (trạng thái tự nhiên của bản dev hiện tại) | AC03, nhánh 2b — chạy **trước** khi seed GIA-200 |
| **GIA-500** | 500 ₫ / điểm (Dev đổi từ GIA-200 khi trang đang mở) | AC31 (Ảnh 10 → "≈ 5.000 ₫" sau tải lại; số điểm không đổi) |
| **GIA-BO** | giá đã có rồi **bị bỏ** (`A005:282` "chưa có hoặc bị bỏ giá") | ĐO & GHI (nhánh cột quy đổi ẩn) — chỉ nếu Dev làm được |
| **GIA-LE** | giá lẻ (vd 150,5 ₫ / điểm) | ĐO & GHI (làm tròn tới đồng — Q-09 / GA-07) — chỉ nếu Dev seed được |

**(d) Giá trị nhập vào ô số điểm (bộ biên) — writer có thể ghi nguyên giá trị trong cột Data:**

| Mã | Giá trị | Dùng cho |
|---|---|---|
| GT-0 / GT-1 | `0` / `1` | QT02 biên; 0 → "Miễn phí" |
| GT-99999 / GT-100000 / GT-100001 | `99999` / `100000` / `100001` | AC15 (100000 lưu được), lân cận |
| GT-MAX / GT-MAX1 | `2147483647` / `2147483648` | GA-03 (lưu được / "Số điểm vượt giới hạn hệ thống…") |
| GT-RAT-LON | số 20 chữ số `99999999999999999999` | AC14 / NL05 (không phụ thuộc trần chính xác) |
| GT-DAI | chuỗi 300 chữ số | ĐO & GHI (tràn UI) |
| GT-TRONG / GT-KHOANG | rỗng / chỉ khoảng trắng | NL03 (AC12); khoảng trắng → ĐO & GHI nếu không rõ |
| GT-AM5 / GT-TP15 / GT-CHU | `-5` / `1.5` / `abc` | NL04 (AC13); dán — GA-04 |
| GT-PHAY / GT-CONG | `1,5` / `+5` | NL04 biến thể — ĐO & GHI |
| GT-1000 (dán) / GT-007 / GT-1E3 | `1.000` / `007` / `1e3` | ĐO & GHI (GA-04) |
| GT-NHIEUDONG | dán 2 dòng (`5` xuống dòng `6`) | ĐO & GHI |
| GT-SCRIPT | chuỗi có thẻ script / dấu ngoặc nhọn — **mô tả bằng lời, KHÔNG viết payload** | security (P2, P6) |

**(e) Workspace / gói / doanh nghiệp / chủ DN (khách thử — chỉ khi ADM-006 hoặc bản dev tương đương có trừ điểm, Q-01):**

| Mã | Workspace | Gói | Trạng thái / số liệu | Chủ / tài khoản | Dùng cho |
|---|---|---|---|---|---|
| **DN-A** | WS-A | GOI-MR (Mở rộng, Hàng tháng, 3 người, Đang bán) | số dư điểm theo gói **1.000**, điểm mua lẻ 0 (ADM-007 chưa có); đủ để tạo 2 ảnh = 30 | **chủ DN-A**: tài khoản app riêng, profile Chrome riêng, quyền thông báo trình duyệt = Cho phép | P5 (AC07–AC11, AC27), P6 (E2E gộp), P4 (AC24) |
| **DN-B** | WS-B | GOI-FREE (Miễn phí, 1 người) | số dư **200** | **chủ DN-B** (tài khoản / profile riêng, thông báo = Cho phép) | P5 (AC24: cùng số điểm khác gói; AC27: chủ DN-B không nhận), P4 |
| **DN-C** | WS-C | GOI-TC (Tùy chỉnh, 5 người) | số dư **500** | **chủ DN-C** (tài khoản / profile riêng) | P5 (3 workspace cùng số điểm), P4 (AC24) |
| **GOI-MR / GOI-FREE / GOI-TC** | — | gói nền của DN-A / DN-B / DN-C | Điểm GOni của gói (ADM-003) không là điều kiện của ADM-005 | — | chỉ để chứng minh số điểm tác vụ **không** khác nhau theo gói (`A005:437` ngoài phạm vi) |

**(f) Kết quả Goni dùng cho case trừ điểm (khách tạo qua app — chờ ADM-006 / Q-01):**

| Mã | Mô tả | Kỳ vọng trừ (CFG-A15, ví dụ) | Dùng cho |
|---|---|---|---|
| **KQ-CHAT-1** | 1 câu trả lời Chat | = số điểm Chat | AC11, QT03 |
| **KQ-BAI-1** | 1 bài đăng | = số điểm Bài đăng | QT03 |
| **KQ-BG-1** | 1 báo giá | = số điểm Báo giá | QT03 |
| **KQ-ANH-2** | 1 lần tạo 2 ảnh | 2 × số điểm Ảnh (CFG-A15: **30**) | AC07 |
| **KQ-ANH-4** | 1 lần tạo 4 ảnh | 4 × số điểm Ảnh | QT03, GA-11 |
| **KQ-ANH-TRUOC** | 1 ảnh tạo **trước** lúc lưu (Ảnh = 10) | lịch sử ghi **10**, không bù | AC09 |
| **KQ-ANH-CHAM** | ảnh **đang tạo dở** lúc lưu (Dev giữ / làm chậm tác vụ, C5; bắt đầu khi Ảnh = 10) | trừ **10** / ảnh | AC08, GA-11 |
| **KQ-LOI** | kết quả tạo **lỗi** (Dev ép lỗi) | không trừ | QT03 — `Chờ Q-01` |

**(g) Môi trường / điều kiện:**

| Mã | Nội dung | Dùng cho |
|---|---|---|
| **ENV-SACH** | Môi trường sạch (Dev reset): 4 tác vụ = **CFG-BD**, Nhật ký chưa có dòng "Sửa Điểm GOni theo tác vụ"; **chạy đầu tiên, một lần** (GA-13) | AC29 (P1) — mọi case ghi chạy **sau** |
| **ENV-GIA** | Giá seed GIA-200 hoặc GIA-0 (hai trạng thái) | P1, P6 |
| **ENV-OFFLINE** | Ngắt mạng bằng C1 khi Lưu / Tải lại | P3 (AC26), P1 (AC28 qua C2) |

**(h) Seed / công cụ bổ sung từ Phase 3 (merge khi gộp 12/12/2026 — mã tạm của part → mã dưới, xem `_parts-ADM-005/ID-MAP.md`):**

| Mã | Loại | Nội dung | Dùng cho |
|---|---|---|---|
| **A9** / **VT-CAUHINH-CU-MOI** | Admin | Đúng quyền như VT-CAUHINH-CU **+** 2 quyền mới ("Xem điểm GOni theo tác vụ", "Cấu hình điểm GOni") — so thanh bên với A6 | [CHTV_354] |
| **A10** / **VT-DIEM-DN** | Admin | Chỉ 2 quyền ADM-004 ("Xem điểm GOni của doanh nghiệp", "Điều chỉnh điểm GOni") + quyền xem danh sách doanh nghiệp (nếu bản dev tách), **không** có 2 quyền ADM-005 | [CHTV_356] |
| **A11** / **VT-XEM-CH-2** | Admin (tuỳ chọn) | Tài khoản R2 riêng, vai trò bản sao của VT-XEM-CH — gỡ / cấp quyền ở case mất quyền mà không ảnh hưởng A1 / A2 khi chạy song song; chưa có → dùng A1 + VT-XEM-CH, trả quyền ngay sau case | P4 (mất quyền) |
| **VT-XEM-CH-TTN** | Vai trò | VT-XEM-CH có thêm ít nhất một quyền xem mục khác ở thanh bên (đề xuất: **Trừ tài nguyên**, cùng nhóm Cấu hình hệ thống) để có đích "bấm mục khác ở thanh bên"; thanh bên A1 đã có mục khác thì dùng mục đó và ghi tên | [CHTV_147]–[CHTV_158], [CHTV_184]–[CHTV_186] |
| **URL-CHTV** | Dữ liệu (tuỳ chọn) | Đường dẫn cố định của trang Cấu hình hệ thống › Điểm GOni theo tác vụ trên `admin.gopany.test` (tạm lấy từ thanh địa chỉ phiên A1, ghi vào Evidence) | P4 (mở thẳng đường dẫn) |
| **CFG-3D** | Cấu hình | Chat 2 · Bài đăng 6 · Báo giá 5 · Ảnh 15 (3 trong 4 tác vụ đổi so CFG-STD) | [CHTV_166], [CHTV_172] |
| **CFG-KHAC** | Cấu hình | Chat 2 · Bài đăng 3 · Báo giá 4 · Ảnh 6 (4 số khác nhau — phát hiện ánh xạ nhầm tác vụ) | [CHTV_291] |
| **CFG-1ALL** | Cấu hình | 1 · 1 · 1 · 1 **đặt bằng Lưu** sau phát hành (khác CFG-BD chỉ là trạng thái ENV-SACH một lần) | [CHTV_358], [CHTV_368] |
| **GIA-0D** | Giá | Giá **0 ₫ / điểm** (Dev seed qua C6) — khác GIA-0 "chưa có giá" | [CHTV_035] |
| **GT-SQL** | Giá trị nhập | Chuỗi kiểu chèn câu truy vấn = số "10" nối dấu nháy đơn, dấu chấm phẩy và một từ khoá câu lệnh cơ sở dữ liệu — **mô tả bằng lời, KHÔNG ghi payload** | [CHTV_099] |
| **GT-KHOANG15** | Giá trị nhập | `" 15 "` (một khoảng trắng + 15 + một khoảng trắng) | [CHTV_110] |
| **GT-SO-LA** | Giá trị nhập | "Số lạ" mô tả bằng lời: chữ số toàn chiều rộng, chữ số Ả Rập-Ấn, số kèm khoảng trắng không ngắt, số kèm emoji | [CHTV_386] |
| **KQ-ANH-CHAM** (làm rõ) | Kết quả | = **1 lần tạo 2 ảnh**, bắt đầu khi Ảnh = 10 (Dev giữ bằng C5) | [CHTV_293], [CHTV_295] |
| **KQ-ANH-CHAM-15** | Kết quả | 1 lần tạo 2 ảnh **bắt đầu khi Ảnh = 15**, Dev giữ bằng C5, A1 giảm về 10 giữa chừng | [CHTV_296] |
| **KQ-CHAT-CHAM** | Kết quả | 1 câu trả lời Chat đang được tạo lúc lưu — Dev giữ tác vụ trả lời Chat (mở rộng C5 cho Chat) | [CHTV_297] |
| **KQ-ANH-HANGDOI** | Kết quả | Yêu cầu tạo 2 ảnh còn trong hàng đợi, **dịch vụ chưa nhận** lúc lưu (Dev giữ hàng đợi) | [CHTV_314] |
| **KQ-ANH-4-LOI1** | Kết quả | 1 lần tạo 4 ảnh, Dev ép **1 ảnh lỗi** | [CHTV_315] |
| **KQ-LICH** | Kết quả | 1 lần chạy lịch Goni (GONI US4, **Chạy ngay**) loại trả lời chat ở WS-A | [CHTV_316] |
| **ENV-CHUA-TRU** | Môi trường | Có ADM-005 nhưng **chưa bật ADM-006** (chưa có cơ chế trừ đọc cấu hình) — có thể là bản dev hiện tại | [CHTV_311] |
| **BL-TRUOC** | Baseline | Ảnh / ghi chép hành vi bản **trước** ADM-005: trang Trừ tài nguyên (sửa, Huỷ, Lưu, Thêm loại, toast), trang Goni khách | [CHTV_366], [CHTV_369], [CHTV_371] |
| **C11** | Công cụ (Dev) | Quay lại bản trước ADM-005 rồi triển khai lại trên môi trường test riêng | [CHTV_361] |
| **C12** | Công cụ (Dev) — **dự phòng, hiện không case nào dùng** | Đặt lại số dư WS-A 1.000 · WS-B 200 · WS-C 500 trước case tiêu hao (thay cho tính lại theo số dư thực tế S) | Không case nào dùng (REVIEW-ADM-005 N-2): case trừ điểm P5 và [CHTV_248] ghi số dư trước / sau rồi tính theo số dư thực tế. Giữ mã để dùng nếu số dư lệch quá nhiều giữa các case tiêu hao |
| **C13** | Công cụ (Dev) | Ép **lỗi hệ thống** khi lưu cấu hình điểm GOni (mạng vẫn có, máy chủ trả lỗi) — C1 chỉ giả lập mất mạng | [CHTV_178] |

**Phạm vi dữ liệu / `multi-tenant-isolation` (không bật — ghi chú, AC24):** cấu hình ADM-005 là **toàn hệ thống**, không chia theo workspace. Kiểm: (1) số điểm tác vụ như nhau ở **WS-A / WS-B / WS-C** (gói khác nhau) — kết quả tạo ở mỗi workspace trừ cùng số điểm; (2) **A7** (không vai trò quản trị) không xem / không sửa được; (3) chủ DN-A / DN-B / DN-C **không** nhận chuông / push khi đổi số (AC27) — mỗi chủ DN dùng tài khoản / profile riêng, không dùng chung phiên giữa các chủ DN. Nếu sau này số điểm khác nhau theo gói / workspace (`A005:437`) → bật `multi-tenant-isolation`.

**Thứ tự chạy gợi ý (case tiêu hao chạy cuối):** (0) **AC29 trên ENV-SACH, một lần** → (A) không ghi cấu hình: P1 hiển thị (GIA-0 trước, rồi GIA-200), P4 quyền (R0–R5), P6 a11y / hồi quy hiển thị → (B) ghi cấu hình có đặt lại CFG-STD: P2, P3, P4 cùng sửa → (C) E2E trừ điểm (tiêu hao số dư): P5 → (D) E2E gộp + exploratory + perf: P6.

### 3.3 Automation

`projectConfig.qa.automation` **chưa cấu hình** (không Playwright / REST-assured / Karate) → **Phase 4/5 bỏ qua**, chỉ design. Case ổn định (biên số điểm, chữ lỗi, hộp thoại, quy đổi, ma trận quyền) ghi `Automation candidate` ở Note (GA-12). `reportEvidence`: mọi case Pass cần screenshot (+ ảnh số dư / lịch sử điểm trước / sau cho case trừ điểm).

### 3.4 Cần Dev / phụ thuộc (INTAKE §6) — chặn thực thi, KHÔNG chặn design

Seed giá mỗi điểm 200 ₫ + trạng thái chưa có giá (C6, GA-02) · gán 2 quyền mới cho vai trò test + vai trò VT-* (A005:449) · cơ chế trừ điểm + xem số dư / lịch sử điểm "Dùng Goni" (C7, GA-01) · giữ / làm chậm tác vụ tạo ảnh (C5, GA-11) · môi trường sạch / reset (C4, GA-13) · endpoint kiểm quyền / lưu (nếu có — Q-06, Q-22) · xác nhận giới hạn lưu được (Q-03).

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

- **Test-DESIGN (plan + case) bắt đầu ngay** (shift-left — quyết định Hồng 12/12); chỉ **thực thi** chờ điều kiện dưới.
- **Build:** ADM-005 triển khai ở môi trường test (Dev "Chưa giao", Status "In Review" — A005:25, :29); 2 quyền mới đã gán cho vai trò test (A005:449 "chưa gán thì không ai vào được trang"); ENV-SACH có (AC29 chạy trước).
- **Phụ thuộc spec khác — chỉ tham chiếu, không viết lại case của họ:**
  - **ADM-002 (Kỳ thanh toán):** không phụ thuộc chức năng; chung **màn Vai trò quản trị, nhóm "Gói và thanh toán"** và **mẫu quyền "Thêm / Sửa / Xoá cần kèm quyền Xem"** (`A002` Quy tắc 15, INTAKE §4 X-07) → ma trận R0–R5 dùng chung cách gán. Hồi quy R3 (quyền ADM-002 vẫn hoạt động) cần ADM-002 trong build, không thì ghi nhận.
  - **ADM-003 (Điểm GOni của gói):** Quy tắc 06 (trừ theo tác vụ, hạn mức 5 giờ chạy song song) và Quy tắc 15 (điều kiện bật trừ) là **nguồn vế trừ / điều kiện bật** (INTAKE §4 X-01, X-03); **không là điều kiện chạy ADM-005**; DN-A cần có số dư điểm (Dev seed hoặc cấp qua ADM-004).
  - **ADM-004 (Cấp điểm theo gói):** **điều kiện thực thi cứng cho AC07–AC09, AC11 (P5)** — cần **xem số dư + lịch sử điểm dòng "Dùng Goni"** (A004:394, nhãn tác vụ = bộ 8B; A005:448 "Chờ dev"). Thiếu → các case đó `Blocked (Chờ Q-01 / GA-01)`, không đổi Expected.
  - **ADM-006 (Trừ điểm khi dùng Goni) — chưa có spec:** AC07, AC08, AC09, AC11, AC27 (phần khách), QT03, QT05, QT06 (vế trang Goni) **không chạy được** nếu chưa bật; `A005:478` "trước khi ADM-006 bật, cấu hình chỉ để chuẩn bị, chưa trừ điểm" → **kỳ vọng trừ điểm chỉ đúng sau khi ADM-006 / bản dev tương đương bật** (GA-01). Chặn **sign-off** các vế đó.
  - **ADM-007 (Giá mỗi điểm) — chưa có spec:** quy đổi tiền (AC02, AC05, AC31) cần **seed của Dev** (GA-02).
- **Dữ liệu / công cụ:** seed mục 3.2 (A1…A8, VT-*, CFG-*, GIA-*, DN-A / B / C + chủ, KQ-*, ENV-SACH); C1…C10.
- **Dev còn Mở:** Q-03 (trần), Q-22 (phiếu hỏi dev ADM-005: cơ chế "đã có người lưu", kiểm quyền API, độ trễ đồng bộ) — trả lời **hoặc** GA-03 / GA-05 / GA-06 / Q-18 áp (không chặn chạy).

### 4.2 Exit (sign-off) — từ `projectConfig.qa.exitCriteria`

- **AC coverage = 100%:** AC01…AC31 mỗi AC ≥ 1 case nhóm A **không Chờ toàn phần**; QT01…QT12 + NL01…NL08 (theo bước) + TB-01…TB-03 ≥ 1 case. Case `Chờ` **không tính phủ**; case "KHÔNG tính phủ (chờ duyệt GA mới)" không tính. Hạng **"phủ có điều kiện (GA-14 / GA-15 / GA-16 đã duyệt 12/12)"** — quy ước thực thi, không đổi kỳ vọng, Hồng duyệt 2026-12-12: tính phủ (điều kiện áp ở Note); BA / Dev trả lời khác Q-34 / Q-35 → rà lại nhóm case ở 1.4. Bảng Thống kê `ADM-005.md` tách AC phủ đầy đủ (23 — AC27 chuyển sang đầy đủ khi GA-14 được duyệt) / có điều kiện (8: AC07–AC09, AC11 GA-01; AC02, AC03, AC31 GA-02; AC29 GA-13).
- **Blocking severity pass = 100%** (QT02, QT05, QT08, QT09, QT10, QT11, AC07–AC09, AC11–AC15, AC19–AC24, AC26, AC30 + case `Gate:`); **0 defect Critical mở**.
- **Evidence đầy đủ** cho mọi case Pass (screenshot; số dư / lịch sử điểm trước / sau cho case trừ điểm).
- **3 hard gate phải qua cả 3 (Hồng giữ 12/12):**
  - **`data-integrity`:** nguyên tử (AC12), biên 100000 / trần (AC14, AC15), Lưu đôi (AC30), cùng sửa không đè (AC19), Nhật ký Trước · Sau (AC10), áp dụng ngay / không bù (AC07–AC09) Pass; **0 trường hợp lưu số sai / nửa cấu hình**.
  - **`security-test`:** AC21–AC24 + case ma trận R0–R5 (R4 quyền cũ không vào được; R3 theo GA-06) Pass; **0 đường lưu thiếu quyền** qua UI.
  - **`cross-service-e2e`:** **≥ 1 case Pass E2E đủ chuỗi** — Admin lưu cấu hình (CFG-A15) → khách tạo 2 ảnh → số dư −30 + lịch sử "Dùng Goni" ghi đúng số → không chuông / push → trang Goni khách hiện số mới (ADM-006) (ca gộp P6 + P5). **ADM-006 / ADM-007 chưa có → `Blocked` ≠ Pass → gate này chưa sign-off được; báo "design xong".**
- **Không còn `Blocked` ở case nhóm A hard gate** (ADM-006 / ADM-004 / C5 / C6 chưa có môi trường → không sign-off, chỉ báo "design xong").
- **BA / Dev trả lời khác một GA** → rà lại nhóm case ở mục 1.4 **trước** sign-off. Hộp thoại rời trang (QT12) là **đề xuất BA** (A005:244) — BA đổi thì rà P3.

## 5. Rủi ro / lane

- **Lane:** **high-risk** (5 flag ≥ 4; không phụ thuộc hard gate) — `wiki/RISK_LANES.md` § QA.
- **Hard gates chạm (3, Hồng giữ 12/12):** `data-integrity` (số điểm quyết định tiền khách trả, áp dụng ngay, không hoàn, lưu nguyên tử, không đè) · `security-test` (2 quyền mới + chặn lưu thiếu quyền dù UI ẩn + mất quyền giữa chừng) · `cross-service-e2e` (Admin → trừ điểm Goni → app khách / lịch sử điểm / Nhật ký; một phần chờ ADM-006 / ADM-007). Flag thêm: `regression-scope`, `flaky-risk`. `multi-tenant-isolation` **không bật** (AC24, cấu hình toàn hệ thống).

| # | Rủi ro | Mức | Ứng phó trong plan |
|---|---|---|---|
| RK-01 | **Cấu hình sai áp dụng ngay → trừ sai tiền khách, không hoàn** (QT05); Lưu không có xác nhận (Q-17) | Cao (Critical) | P2 biên + nguyên tử; P3 Nhật ký Trước · Sau; P5 không bù; Q-17 ghi nhận, không tự thêm kỳ vọng |
| RK-02 | **Hai người lưu → đè số / TB-01 giả khi Lưu đôi** (QT09, AC30) | Cao | P4 cùng sửa; P3 Lưu đôi; GA-05 |
| RK-03 | **Thiếu quyền vẫn lưu được qua đường không qua UI** (`A005:358`) | Cao (security) | P4 AC23 + R0–R5; API `Chờ Q-06 / Q-22`; xin endpoint Dev |
| RK-04 | **Quyền mới không gán đúng vai trò** (A005:449) → không ai vào được / quá nhiều người vào; vai trò Admin sẵn có tự có quyền? | Cao | P4 (VT-ADMIN-CU, GA-06(b)); R3 ở P6 |
| RK-05 | **ADM-006 / ADM-007 chưa có spec** → AC07–AC11, AC27, AC31 không chạy được; nghiệm thu "đủ" nhưng E2E trống | Cao (phạm vi) | P5 gom case chặn; GA-01 / GA-02; Entry 4.1; Exit 4.2 nêu rõ |
| RK-06 | **Mâu thuẫn nhập liệu** (ô "chỉ nhận chữ số" vs dán "-5" / "1.5" báo lỗi, `A005:329` vs `:394`) → FE / BE khác nhau | Trung bình | GA-04; ĐO & GHI |
| RK-07 | **Trần số điểm chưa chốt** (Q-03) → tràn khi lưu / quy đổi | Trung bình | GA-03 "theo đề xuất ⏳"; số lớn ĐO & GHI |
| RK-08 | **Spec đổi** (In Review; hộp thoại rời trang là đề xuất BA; không thiết kế) | Trung bình | Note "theo đề xuất BA" ở case QT12; GA-12 |
| RK-09 | **Bản dev còn toast thành công** (PC-SP-01) → case "không toast" Fail ngay bản dev | Trung bình | Kỳ vọng đúng spec = không toast; ghi defect nếu còn |
| RK-10 | **Flaky:** Lưu đôi, "đang tạo dở" (thời điểm), TB-02 / TB-03 tự tắt 8 giây vs TB-01 không tự tắt, cùng sửa thứ tự lưu, "Cập nhật lần cuối" theo giờ thật | Trung bình | P3 / P4 / P5; C5; chụp màn hình ngay; ghi giờ |
| RK-11 | **Case tiêu hao cấu hình** (ghi đè) → case sau lệch dữ liệu | Trung bình | Precondition "đặt lại CFG-STD"; thứ tự chạy 3.2 |

## 6. Liên kết

- Intake: `wiki/qa/intake/INTAKE-ADM-005.md` · Brief orchestrator: `wiki/qa/features/ADM/_brief-orchestrator.md` · **Brief writer: `wiki/qa/test-cases/_parts-ADM-005/BRIEF.md`**
- Test cases: `wiki/qa/test-cases/ADM-005.md` (orchestrator gộp sau Phase 3) · part: `wiki/qa/test-cases/_parts-ADM-005/ADM-005-P<n>.md` · ID-MAP: `wiki/qa/test-cases/_parts-ADM-005/ID-MAP.md`
- Test runs: `wiki/qa/test-runs/ADM-005_*.md`
- Spec: `wiki/qa/features/ADM/_src/A005.md` (symlink ASCII → `tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 005 - …md`) · Mẫu đợt 1: `wiki/qa/test-plans/TP-ADM-003.md`
- FEAT: không có (bỏ qua row 4.4)

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-12-12 | QA (qa-test-planner) | Tạo TP-ADM-005 từ INTAKE-ADM-005 + đặc tả v1.0: **6 part** (tách 4 part gợi ý của intake để ≤ 55 case / part), 31 AC đánh mã AC01…AC31, ma trận chủ Quy tắc / Ngoại lệ (theo bước) / toast / luồng, bảng seed đầy đủ (A1…A8, VT-*, CFG-*, GIA-*, GT-*, DN-A/B/C + chủ, KQ-*, ENV-*), Entry / Exit (3 hard gate, chờ ADM-006 / ADM-007 / ADM-004), tham chiếu phụ thuộc ADM-002 / 003 / 004, RK-01…RK-11, automation = chưa cấu hình. |
| 2026-12-12 | QA (qa-test-case-writer, gộp Phase 3) | Đồng bộ với `ADM-005.md` đã gộp: số case thực tế 272 (A 187 / B 85; 273 viết, loại [CHTV_033] trùng [CHTV_118]; ID giữ nguyên dải part) ở bảng part 1.3 + frontmatter; thêm 3.2(h) seed / công cụ mới từ Phase 3 (A9, A10, A11, VT-XEM-CH-TTN, URL-CHTV, CFG-3D, CFG-KHAC, CFG-1ALL, GIA-0D, GT-SQL, GT-KHOANG15, GT-SO-LA, KQ-ANH-CHAM làm rõ, KQ-ANH-CHAM-15, KQ-CHAT-CHAM, KQ-ANH-HANGDOI, KQ-ANH-4-LOI1, KQ-LICH, ENV-CHUA-TRU, BL-TRUOC, C11, C12, C13); đã đối chiếu mọi mã seed trong case đều có trong TP. |
| 2026-12-12 | QA (qa-test-case-writer, loop 1 sau review 89) | Theo REVIEW-ADM-005 SF-4(b) / SF-6: 1.4 thêm GA-14, GA-15, GA-16 (chờ duyệt) + câu tương đương GA-01; 4.2 thêm hạng "phủ có điều kiện (GA-14 / 15 / 16 chờ duyệt)" và số AC phủ đầy đủ / có điều kiện; frontmatter giữ `Draft` (orchestrator đổi `Ready` sau re-review). |
| 2026-12-12 | QA (qa-wiki-logger, Phase 9) | Re-review loop 1 đạt **94/100 `pass`** (`REVIEW-ADM-005.md` §L6; loop 0 = 89 loop-back) → frontmatter `status` Draft → **Ready**. Sửa nit N-2 (REVIEW §4, §L2, §L4-4): dòng **C12** ở 3.2 ghi "dự phòng, hiện không case nào dùng" (case trừ điểm P5 / [CHTV_248] ghi số dư trước / sau), không xoá mã. Không đổi phạm vi, part, Entry / Exit. |
| 2026-12-12 | QA (qa-test-case-writer, ghi nhận quyết định duyệt GA) | Hồng 2026-12-12: **đã duyệt** GA-14, GA-15, GA-16 (quy ước thực thi, không đổi kỳ vọng — case vẫn phủ có điều kiện). Cập nhật chú thích frontmatter `status` (giữ Ready), tiêu đề 1.4 + nhãn 3 dòng GA-14 / 15 / 16, 4.2 hạng "phủ có điều kiện" và số AC phủ đầy đủ / có điều kiện 22 / 9 → 23 / 8 (AC27 chỉ dựa GA-14). Không đổi phạm vi, part, seed, Entry / Exit. |
