---
id: TP-GONI-US3
feature: GONI-US3 (không có FEAT spine — nguồn = US3 Goni DRAFT 16/11/2026 trong tailieu/ + spec phụ thuộc EPIC-SĐT final 19/10)
caseCode: GNLS
createdBy: QA
createdAt: 2026-11-17
status: Ready          # Draft | Ready | Executing | Signed-off — Ready = Phase 3 xong (367 case, loop 1 xong 17/11/2026), chờ re-review; CHƯA có build để chạy
lane: high-risk
platforms: [Android, iOS]
parts: [P1, P2, P3, P4, P5, P6, P7]
---

# TP-GONI-US3: Test Plan — [GONI] US3 Lịch sử trò chuyện và Cài đặt Goni (app mobile Gopany, React Native, Android + iOS)

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md` và không có `.project-config.yml` → config inline (discipline QA; automation = **manual**, chưa có stack mobile native). AC-source =
> - `tailieu/[GONI] US3 - Lịch sử trò chuyện và Cài đặt Goni.md` (163 dòng, **DRAFT – chờ review**, 16/11/2026, đọc ngày **17/11/2026**; trích `US3:<dòng>`): Scope §3 (US3:22-35), User flow §4 (US3:39-43), bảng màn E1–E10 §5 (US3:49-58), **14 BR** §6 (US3:64-77), **44 AC** §7 (US3:86-136), Dependencies §8 (US3:140-144), **6 Open Question chưa có kết quả** §9 (US3:150-155). Cột "Mã lỗi BE" trống; Phụ trách chưa gán.
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-GONI-US3.md` — nguồn §1, BR §2.1, AC → BR §2.2, quy tắc không có AC §2.3, flag / lane §3, Đ-01…Đ-14 §4, môi trường + ma trận T0–T9 §5, black-box vs cần Dev §6, hồi quy R1–R8 §7, Q-01…Q-47 §8 (Q-30…Q-47 phát sinh ở Phase 3), GA-01…GA-22 §9 (GA-17…GA-22 phát sinh ở Phase 3), RK-01…RK-12 §10. Plan này **không chép lại**, chỉ trỏ (`INTAKE §n`).
> - Spec phụ thuộc đã đọc: US7 Hạn mức ChatGoni (final 19/10: BR1, BR2, BR5, BR6, BR9, AC8, AC19) · US8 Admin hạn mức (Daft: BR1–BR3, §8). **Không có trong `tailieu/`** (= chưa có tài liệu → GA / Q, không bịa): Goni US1 (B0 / B1, tiêu đề tự đặt BR15), Goni US4 (Lịch đã đặt), hàng F (chia sẻ + "Link đã chia sẻ"), Figma E1–E10, wireframe artifact claude.ai `3rCNMUEwiCTNz6eDRNz1D6` (không đọc được từ phiên) → **không kiểm được bố cục / màu / khoảng cách**, chỉ kiểm chữ trong dấu "…" của AC + hành vi (GA-13).
>
> **Cách test (đã chốt):** file US3 trong `tailieu/` là bản hiện hành duy nhất; BR / AC có thể đổi khi BA chốt OQ1–OQ6 → rà lại plan + case trước khi chạy (RP-02). Trục truy vết = **BR1…BR14**; AC1…AC44 gắn BR theo INTAKE §2.2. Quy tắc chỉ có ở BR / §3 / §5 mà không có AC (INTAKE §2.3: **BR1** đồng bộ đa thiết bị + chưa gửi thì không lưu, **BR13** thông báo, BR8 vế "không ảnh hưởng hạn mức / xác thực SĐT", BR7 vế ảnh Goni / ảnh đã lưu máy, dòng "Link đã chia sẻ" E9) → Trace theo BR, case thuộc **nhóm B (QA bổ sung)**.
>
> **Chuỗi UI:** assert **nguyên văn trong dấu "…" của AC** (vd "Cuộc trò chuyện mới", "Lịch đã đặt", "Bỏ ghim", "Hạn mức 5 giờ · đã dùng 0%"); chữ không có trong AC / bảng §5 → ĐO & GHI. Bố cục / màu / biểu tượng không assert (GA-13).
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa` / `status.qa`, **KHÔNG tick FEAT §4.4** (bỏ qua vì không có spine). Khi BA / orchestrator tạo FEAT → backfill `feature:` và tick row "Test plan".

## 0. Quyết định của Hồng (17/11/2026) — áp dụng cho plan + Phase 3

1. **Gate high-risk → shift-left Phase 2–3 ngay**, không thu hẹp phạm vi. Case phụ thuộc Q chặn **vẫn viết đủ bước + dữ liệu**, Expected ghi `Chờ Q-nn` (kèm "theo US3 + giả định tạm nếu có + tên câu hỏi"), **không tính vào AC coverage**; câu hỏi gửi BA **song song**. Quy ước tách GA / Chờ: Q chặn **rộng** (Q-01…Q-06) → **GA** (case tính phủ, ghi điều kiện ở cột Note), **không Chờ hàng loạt**; `Chờ` chỉ cho **phần GA không suy ra được** (bảng mục 1.4: Q-12, Q-14 (d)(f), Q-15, Q-17 hiển thị, Q-18 ngoài AC43, Q-24, Q-25). Q chặn **thực thi** (Q-25, Q-26, Q-27) không chặn thiết kế → case viết đủ, khi chạy chưa có điều kiện → `Blocked (Chờ Q-nn)`.
2. **Giữ CẢ 2 hard gate:** `data-integrity` (xoá vĩnh viễn + cascade link / lịch / ảnh, nguyên tử) và `security-test` (ranh giới tài khoản, link bị thu hồi, cache sau đổi tài khoản). **Sign-off cần qua cả 2** (mục 4.2).
3. **Duyệt CẢ 16 GA (GA-01…GA-16)** như INTAKE §9 — áp **có điều kiện**, điều kiện ghi ở mục 1.4. BA / Dev trả lời khác một GA → rà lại toàn bộ case thuộc nhóm ở cột phải **trước** sign-off.
4. **Cập nhật sau Phase 3 (Hồng 17/11/2026):** (a) **chuyển case "Bất biến" lên nhóm A** (tính phủ, tính vào hard gate): cascade xoá một / toàn bộ (BR7 / BR8 + GA-10), xoá toàn bộ không ảnh hưởng tài khoản khác (GA-12), hiển thị an toàn kết quả tìm (GA-12); (b) **vế phụ BR7 / BR8 / BR13 có chữ trong spec lên nhóm A** (loop 1, review MF-1): ảnh Goni bị xoá, ảnh đã lưu máy còn, không thùng rác, hạn mức + xác thực SĐT giữ nguyên sau xoá toàn bộ, 2 công tắc thông báo (nhãn, độc lập, quyền); phần không suy ra được giữ `Chờ Q-nn` hoặc nhóm B (ảnh / tệp người dùng gửi, nơi lưu công tắc, push); (c) **duyệt GA-17…GA-22** (phát sinh ở Phase 3, mục 1.4); ngưỡng 1 phút của GA-21 vẫn gửi BA xác nhận qua Q-39; (d) bỏ các ca trùng P2 / P7 và P4 / P7 theo quyết định gộp (giữ bản P7 cho hiển thị an toàn, giữ bản P4 cho link ẩn danh + xoá toàn bộ tài khoản khác).

## 1. Scope

- **FEAT:** GONI-US3 — người dùng Gopany mở **menu trái** của Goni (nút menu hoặc vuốt cạnh trái) để xem lịch sử trò chuyện theo nhóm ngày + mục "Đã ghim" (tối đa 5), **tìm** theo tiêu đề + nội dung (không dấu, ≥ 2 ký tự, 300ms), **nhấn giữ / "…" trên header** để đổi tên, ghim, chia sẻ, **xoá vĩnh viễn** (kéo theo link, lịch, ảnh Goni tạo), xem số liệu cuộc trò chuyện (E7); từ menu vào **Cài đặt Goni** (2 công tắc thông báo, hạn mức, số điện thoại, link đã chia sẻ, xoá toàn bộ lịch sử) và bảng **Hạn mức của bạn** (chat %, ảnh / giọng nói theo lượt) (US3:3, :11-14, :22-30, :64-77).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, regression, exploratory, a11y, perf-smoke (**ĐO & GHI**), **security-test** (black-box, hard gate), trên **Android và iOS** (thiết bị thật), có **ca 2 thiết bị cùng tài khoản** (BR1). Gồm:

- **BR1…BR14** (US3:64-77), **AC1…AC44** (US3:86-136), bảng màn E1–E10 §5, user flow §4 (E1 → E2 / E3 → E4 / E5 · E6 · E7 · E9 · E10), test depth theo INTAKE §3: Happy / Edge / Error **× 2 nền tảng** + security black-box + data-integrity xoá + đa thiết bị + exploratory + a11y + regression.
- **Vế không có AC** (INTAKE §2.3): BR1 (tự lưu từ câu đầu, chưa gửi thì không lưu, đồng bộ), BR13 (2 công tắc, quyền hệ thống Android 13+ / ≤ 12 / iOS), BR8 vế phụ (hạn mức đã dùng + xác thực SĐT giữ nguyên), BR7 vế phụ (ảnh Goni bị xoá; ảnh đã lưu về máy còn), E9 "Link đã chia sẻ" (chỉ kiểm mở đúng đích — GA-13).
- **Hard gate `data-integrity` (diễn giải mở rộng — Hồng giữ):** xoá một / toàn bộ là **tất cả hoặc không gì cả** (GA-10) — cuộc trò chuyện + tin + link chia sẻ + lịch đã đặt + ảnh Goni cùng sạch; xoá lỗi → cả bốn còn nguyên; xoá toàn bộ không đổi hạn mức đã dùng / xác thực SĐT; đồng bộ + thứ tự + phân trang không mất / nhân đôi dòng. Mất một phần = **Critical (data-integrity)**.
- **Hard gate `security-test` (diễn giải — Hồng giữ):** bất biến **GA-12** — (1) mỗi tài khoản chỉ thấy / tìm / ghim / đổi tên / xoá cuộc trò chuyện **của mình**; (2) đăng xuất / đổi tài khoản → danh sách (kể cả offline) **không còn dữ liệu tài khoản cũ**; (3) link thu hồi sau xoá **không lộ nội dung** (kiểm bằng trình duyệt ẩn danh); (4) tiêu đề / trích đoạn / từ khoá in đậm do người dùng và Goni sinh ra hiển thị **an toàn** (như chữ thường, không thực thi, không vỡ bố cục; mô tả bằng lời, không dùng chuỗi payload). Vi phạm = **Critical bảo mật**.
- **E2E đa hệ** (`cross-service-e2e`, flag không châm gate): app ↔ BE ↔ link chia sẻ (hàng F) ↔ lịch (US4) ↔ kho ảnh Goni ↔ hạn mức (US7 / US8) ↔ push.
- **Hồi quy** R1–R8 (INTAKE §7), **exploratory + a11y + perf-smoke** (P7).

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — API danh sách phân trang, tìm kiếm toàn văn không dấu, ghim / đổi tên / xoá / xoá tất cả, số liệu cuộc trò chuyện, hạn mức 3 loại (US3:140); cơ chế cascade phía server, đồng bộ, chỉ mục tìm, push. QA **không lặp lại**; chỉ kiểm hệ quả quan sát được (UI, trình duyệt ẩn danh, trang Lịch đã đặt, "Ảnh và tệp", máy thứ hai) — với công cụ Dev ở Q-27.
- **US3 §3 "Ngoài phạm vi"** (US3:34-35): lưu trữ (archive), thư mục, nhãn · xuất cuộc trò chuyện ra tệp · **khôi phục sau khi xoá** (không có thùng rác — chỉ kiểm "không khôi phục được" như BR7) · **luồng chia sẻ và quản lý link (hàng F)** (chỉ kiểm mở đúng đích AC24 + link thu hồi sau xoá) · **trang Lịch đã đặt (US4)** (chỉ kiểm mở đúng trang / lọc đúng cuộc trò chuyện AC8, AC40 + lịch bị xoá theo BR7) · **cách tính hạn mức (US7 Epic SĐT)** (chỉ kiểm **hiển thị** % / lượt / giờ làm mới; cách đếm = hồi quy R5).
- **Nội dung bên trong US1 / US4 / hàng F** (chưa có tài liệu — GA-13): hành vi hỏi đáp, đặt lịch, chia sẻ → `Chờ Q-25`; chỉ kiểm điểm giao với US3.
- **Layout / màu / biểu tượng chi tiết** (Q-26): ĐO & GHI theo build thật, không Pass / Fail theo wireframe.
- **Số lượt ảnh / giọng nói cụ thể** (Q-03, Đ-10): đọc từ môi trường test và ghi lại, không Pass / Fail theo con số (GA-03).
- **Luồng xác thực SĐT bên trong (US7 popup 17 / màn 18)**: chỉ kiểm nút ở E10 "mở đúng đích" (Q-14 d); luồng OTP là hồi quy R5.
- **MOBILE_CHUNG (`qa-testcase-mobile`):** không nạp (danh sách cấm của phiên); mục chung (nền / foreground, xoay, cỡ chữ, dark mode, nâng cấp giữ dữ liệu) viết gọn inline ở P7 R8.
- **Web Gopany:** không có chức năng web trong US3 (chỉ trình duyệt ẩn danh để mở link đã thu hồi).

### 1.3 Chia part cho qa-test-case-writer (Phase 3)

> **Số thật sau Phase 3 + gộp + loop 1 (17/11/2026):** **367 case** = **nhóm A 233** (`GNLS_001`–`GNLS_233`) + **nhóm B 134** (`GNLS_234`–`GNLS_367`, trong đó 14 dòng charter X1–X10 + PS-01…PS-04 ở cuối). File gộp `wiki/qa/test-cases/GONI-US3.md`. **Part không còn dải ID riêng:** cột "Dải ID gợi ý" và con số ước ban đầu dưới đây là **kế hoạch lúc viết plan**; ID hiện hành đánh liên tục toàn file, ánh xạ ID part cũ → ID cuối ở `wiki/qa/test-cases/_parts-GONI-US3/ID-MAP.md`. Bảng thực tế ngay dưới bảng kế hoạch.

Ước ban đầu **≈ 315 case (khoảng 285–350)** + ~10 charter exploratory + 4 PS (không đếm AC) → **chia 7 part, 7 writer** (mỗi part một file riêng, **gộp sau**; cỡ part ≈ 25–60 case). Hành vi hai nền tảng **giống nhau** ở phần lớn US3 → **một case chạy cả Android và iOS** (Note ghi "chạy 2 nền tảng"; Evidence ghi cả hai); **tách dòng theo nền tảng** chỉ khi thao tác / hành vi khác (Back hệ thống Android ↔ vuốt cạnh iOS, vuốt cạnh trái cử chỉ Android, quyền thông báo Android 13+ / ≤ 12 ↔ iOS, rung nhấn giữ Android ↔ haptic iOS, VoiceOver ↔ TalkBack). Cột `Chờ` = số case ước lượng ở trạng thái `Chờ Q-nn` (không tính phủ).

| Part | Tên | Phạm vi AC / BR (writer sở hữu) | Ước số case (≈ Chờ) — kế hoạch | Dải ID gợi ý (kế hoạch, **không còn hiệu lực sau gộp**) | Dữ liệu chính | Q / GA liên quan |
|---|---|---|---|---|---|---|
| **P1** | Menu E1: mở / đóng, nhóm ngày, thứ tự, tiêu đề dài, phân trang, offline, E6 | **AC1–AC10, AC36**; **BR1** (vế tự lưu / chưa gửi không lưu), **BR2**, **BR3**, **BR9**, **BR10** | 50–60 (≈ 3) | **GNLS_001 – GNLS_099** | T0, T1, T2 (đổi giờ máy / seed) | Q-05 → GA-05 (AC7), Q-07 → GA-07, Q-09 → GA-08, Q-10 / Q-11 → GA-09, Q-21 (ĐO & GHI), Q-22 → GA-12 (AC10), Q-25 → GA-13 (AC8), GA-15 (PS) |
| **P2** | Tìm kiếm E2 / E8 | **AC11–AC18**; **BR6** | 35–45 (≈ 4) | **GNLS_100 – GNLS_199** | T3, T2, T1 | Q-02 → **GA-02**, Q-20 (ĐO & GHI), Q-22 / Q-24 (AC18), Q-10 (e), GA-12 (4: hiển thị an toàn) |
| **P3** | Nhấn giữ E3 + ghim + đổi tên E4 | **AC19–AC30**; **BR4**, **BR5** (+ vế BR2 / BR3 trong AC23, AC28) | 45–55 (≈ 4) | **GNLS_200 – GNLS_299** | T2 (ghim 4 / 5 / 6), T1, T3 | Q-08 → GA-08, Q-09 → GA-08, Q-11 → GA-09, Q-19 → GA-11, Q-24 (AC21 / AC30), Q-25 → GA-13 (AC24 chia sẻ), Q-10 (e) (AC19) |
| **P4** | Xoá một, xoá toàn bộ, cascade, nguyên tử — **hard gate data-integrity** | **AC31–AC35, AC43**; **BR7**, **BR8** (gồm vế phụ: ảnh, hạn mức + xác thực SĐT giữ nguyên) | 40–50 (≈ 8) | **GNLS_300 – GNLS_399** | T4 (**dùng 1 lần**), T5 / T6 (BR8), T0 (sau xoá) | Q-04 → **GA-04**, Q-05 → GA-05, Q-17 / Q-18 → **GA-10** (+ Chờ), Q-24, Q-25 → GA-13, Q-27 (fault-injection, xem BE) |
| **P5** | "…" trên header E7 | **AC37–AC41**; **BR14** (+ BR7 vế AC40; BR4 / BR5 / BR7 qua AC41) | 25–35 (≈ 5) | **GNLS_400 – GNLS_499** | T2, T4 | Q-06 → **GA-06**, Q-12 (ĐO & GHI + Chờ), Q-23, Q-04 (AC40), Q-25 → GA-13 (AC40) |
| **P6** | Cài đặt E9 + hạn mức E10 / thanh E1 + thông báo | **AC42, AC44**; **BR11**, **BR12**, **BR13** (không AC) | 40–50 (≈ 6) | **GNLS_500 – GNLS_599** | T5, T6, T7, T9 (+ T0 cho "chưa có khung") | Q-03 → **GA-03**, Q-13 → GA-03, Q-14 (+ Chờ d, f), Q-15 (+ Chờ), Q-16 (ĐO & GHI), Q-27 (hạn mức nhỏ / cấu hình ảnh-giọng / push) |
| **P7** | Xuyên nhóm: **security (hard gate)**, 2 thiết bị / đồng bộ, regression R1–R8, a11y, exploratory, perf-smoke | **BR1** (vế đồng bộ), GA-12 (4 bất biến), GA-01, R1–R8, a11y GA-16, X charter, PS | 45–55 (≈ 3) + ~10 charter + 4 PS | **GNLS_600 – GNLS_699** | T8 (+ T2 / T4 / T6) | Q-01 → **GA-01**, Q-22 / Q-28 → **GA-12**, Q-21, Q-29 → GA-16, GA-14 (candidate), GA-15 |

**Kế hoạch ban đầu: tổng ≈ 315 case, trong đó ≈ 33 `Chờ`.**

**Kết quả thực tế (nguồn: `wiki/qa/test-cases/GONI-US3.md` mục Thống kê + `ID-MAP.md`; số case theo part gốc, đã trừ 6 dòng trùng gộp vào case giữ lại, tính cả 19 case chuyển B → A và 2 case mới loop 1):**

| Part | Tổng case | Nhóm A | Nhóm B | ID cuối sau gộp — nhóm A | ID cuối sau gộp — nhóm B |
|---|---:|---:|---:|---|---|
| P1 Menu E1 | 60 | 39 | 21 | GNLS_001–039 | GNLS_234–254 |
| P2 Tìm kiếm | 43 | 28 | 15 | GNLS_040–067 | GNLS_255–269 |
| P3 Nhấn giữ / ghim / đổi tên | 56 | 45 | 11 | GNLS_068–112 | GNLS_270–280 |
| P4 Xoá (data-integrity) | 52 | 43 | 9 | GNLS_113–155 | GNLS_281–289 (gồm 2 case mới loop 1: GNLS_288, 289 — Q-38 chạm ngoài / Back hộp thoại xoá) |
| P5 E7 | 43 | 27 | 16 | GNLS_156–182 | GNLS_290–305 |
| P6 Cài đặt / hạn mức / thông báo | 48 | 26 | 22 | GNLS_183–208 | GNLS_306–327 |
| P7 Xuyên nhóm (security, sync, R, a11y, exploratory, PS) | 65 (51 case + 14 charter / PS) | 25 | 40 | GNLS_209–233 | GNLS_328–367 (charter X1–X10 + PS-01…PS-04 = GNLS_354–367) |
| **Tổng** | **367** | **233** | **134** | GNLS_001–233 | GNLS_234–367 |

- **`Chờ` thực tế (nhóm A):** **10 case Chờ toàn phần** (không tính phủ: GNLS_011, 088, 111, 112, 170, 174, 177, 182, 196, 215) + **31 case Chờ một phần** (phần kiểm được vẫn tính phủ); nhóm B có 18 case có dòng `Chờ Q-nn` (nhóm B không tính phủ). (Không so trực tiếp với ≈ 33 của kế hoạch: số thực tế tách "Chờ toàn phần" và "Chờ một phần".)
- **Phủ:** AC **44/44** (≥ 1 case nhóm A không Chờ toàn phần). BR **14/14 có case**: 11 BR phủ đủ, **BR1, BR5, BR13 phủ một phần** — BR1 (vế "chưa gửi thì không lưu" + đồng bộ đa thiết bị chỉ ở nhóm B, Q-46 chặn nhóm đồng bộ), BR5 (vế "BE không tự đặt lại tên đã đổi" chỉ có ca Chờ Q-25), BR13 (cách "chỉ cách vào Cài đặt máy" Chờ Q-15 b; Android ≤ 12 Chờ Q-45; lưu / quyền bị tắt / push ở nhóm B).
- **Vượt trần dự kiến:** P1 (60) chạm trần; P7 (65, trong đó 14 dòng charter / PS; 51 case thuần) vượt trần 55 của kế hoạch. Không còn dải ID per-part nên quy tắc "không tự đổi dải ID" ở đoạn quy ước dưới chỉ còn nghĩa lịch sử.
- **Đếm cấu trúc kế hoạch:** AC = P1 11 (AC1–AC10, AC36) + P2 8 + P3 12 + P4 6 (AC31–AC35, AC43) + P5 5 (AC37–AC41) + P6 2 (AC42, AC44) + P7 0 = **44 ✓**. BR: BR1 (P1 + P7), BR2 / BR3 / BR9 / BR10 (P1), BR4 / BR5 (P3), BR6 (P2), BR7 / BR8 (P4), BR14 (P5), BR11 / BR12 / BR13 (P6) = **14 ✓**; BR1 và BR13 không có AC → Trace theo BR (kế hoạch: nhóm B; thực tế sau 17/11: vế có chữ trong spec đã lên nhóm A — mục 0 #4).

**Quy tắc sở hữu để không trùng / sót giữa part:**
- **Mỗi AC thuộc đúng một part** (cột phạm vi). Case xuyên part Trace theo AC / BR, **không tham chiếu theo ID của part khác** (ID chỉ ổn định sau gộp).
- **AC41** (E7 "như AC21–AC35", Đ-02) → **P5** chỉ viết **điểm vào từ E7** (≥ 1 case mỗi hành động: Đổi tên / Ghim / Chia sẻ / Xoá; xoá cuộc đang mở **luôn** rơi AC34) và so khác biệt với E3; kiểm kết quả sâu (nhóm ngày, cascade) **không lặp** — Note trỏ "sâu ở P3 (AC21–AC30) / P4 (AC31–AC35)".
- **AC40** (lọc lịch đã đặt) → P5 (đích + lọc); lịch **bị xoá** theo BR7 → P4.
- **AC43** (xoá toàn bộ) → **P4** (hộp thoại, xoá, màn trống, hạn mức + SĐT giữ nguyên); P6 chỉ tới E9 và kiểm hiển thị dòng.
- **AC44 / BR11 / BR12** → P6; **vế "hạn mức không đổi sau xoá toàn bộ"** assert ở P4 (cùng bộ dữ liệu), P6 cung cấp tài khoản T5 / T6 / T9.
- **Đồng bộ đa thiết bị (BR1 vế sync, GA-01)** và **security GA-12** → **P7 duy nhất** (P1–P6 chỉ ghi Note "xem P7" nếu có điểm giao). **E2E cascade** nằm ở P4 (data-integrity), không lặp ở P7; P7 chỉ thêm ca **link thu hồi bằng kênh ẩn danh** + **xoá chéo giữa 2 máy**.
- **Q-09 tách đôi:** AC3 / AC9 (cuộc đang mở ngoài trang đầu, tải thêm) → P1; "Đã ghim" có nằm trong phân trang, xoá hết ghim → nhóm ẩn → P3.
- **Q-10 (e)** (định dạng ngày ở E2 / E3 / E7): mỗi part ghi định dạng thực tế ở Note (ĐO & GHI), lấy "Hôm nay" / "Hôm qua" nếu có làm Expected.

**Quy ước Q tạm cho part (writer áp):**
- Dùng **Q-01…Q-29 đã có trong INTAKE §8**, không đánh lại số, không hỏi lại. Case tính phủ nhờ GA: cột Note ghi `GA-nn: <điều kiện một dòng>`. Case `Chờ`: Expected `Chờ Q-nn` + giả định tạm nếu có.
- **Q mới do writer đề xuất** (không trùng Q-01…Q-29) ghi `Q-P<n>-nn` (vd `Q-P3-01`) ở cuối file part, mỗi Q nêu: trích dòng spec, hỏi gì, ảnh hưởng case nào, **QA tạm**, mức chặn (CHẶN NHÓM / MỘT PHẦN / KHÔNG CHẶN). **GA mới** ghi `GA-P<n>-nn`, cần parent duyệt trước khi tính phủ. Parent gộp part xong mới đánh số chính thức (Q-30+, GA-17+). **Đã thực hiện 17/11/2026:** Q-30…Q-47 (18 Q; Q-P4-02 + Q-P7-01 gộp thành Q-39) và GA-17…GA-22 — ánh xạ mã tạm → chính thức ở `ID-MAP.md` mục "Mã Q / GA tạm → chính thức"; chi tiết Q ở INTAKE §8, GA ở INTAKE §9.
- `ĐO & GHI` = quan sát và ghi, không Pass / Fail. Mỗi case dùng dữ liệu **phá huỷ** ghi rõ "dùng 1 lần" ở cột Data và thứ tự chạy (mục 3.2).
- Mỗi part file đầu có khối thiết bị inline `model – OS – App v__` (không nạp `qa-testcase-mobile`); cấm viết payload XSS / injection nguyên dạng — mô tả bằng lời (vd "tiêu đề chứa dấu nhỏ hơn / lớn hơn bao quanh chữ như thẻ markup").
- Thứ tự viết gợi ý: P1, P2, P3, P4, P5, P6 **song song được**; **P7 viết sau hoặc cùng** (tham chiếu theo AC / BR). Part vượt trần (P1 > 60, P7 > 55, part khác > 60) → **báo parent trước khi tách**, không tự đổi dải ID. Dải ID chỉ **gán số tuần tự từ đầu dải**, chừa trống phần dư (không đánh lại khi gộp). Đường dẫn file part: do parent chốt (gợi ý `wiki/qa/test-cases/_parts/GONI-US3_P<n>.md`, file gộp `wiki/qa/test-cases/GONI-US3.md`).

### 1.4 Giả định minh bạch GA-01…GA-22 (Hồng duyệt 17/11/2026 — áp có điều kiện; GA-01…GA-16 lúc lập plan, GA-17…GA-22 sau Phase 3)

Câu chữ đầy đủ ở INTAKE §9; bảng nêu **điều kiện áp** và nhóm bị ảnh hưởng nếu BA / Dev trả lời khác.

| GA | Từ Q | Giả định (rút gọn) | Điều kiện áp / số phủ | Part |
|---|---|---|---|---|
| **GA-01** | Q-01 | BE là nguồn sự thật; máy khác thấy thay đổi **khi mở lại menu / mở lại app**, không kỳ vọng realtime; độ trễ **ĐO & GHI**, không Fail theo ngưỡng; sau làm mới 2 máy **nhất quán**; thao tác trên cuộc đã xoá ở máy khác không crash / không tạo dòng ma (câu thông báo `Chờ Q-24`); đổi tên đồng thời: bản lưu sau thắng (ĐO) | Chỉ khi BA không chốt realtime; chốt realtime → thêm case độ trễ, đổi Expected | P7 (+ P3, P4 điểm giao) |
| **GA-02** | Q-02 | Tìm cả tiêu đề **và** nội dung như BR6 / AC13 / AC15; case nội dung gắn `Phụ thuộc Q-02` | BE chốt chỉ tiêu đề → case nội dung (AC13, trích đoạn AC12, cuộn AC15) chuyển **NA, không Fail** | P2 |
| **GA-03** | Q-03, Q-13, Q-14 | Chat theo US7 (khung 5 giờ, 3 / 30 câu, dùng hạn mức nhỏ); **3 thanh dùng chung một khung + một giờ làm mới**; số Y ảnh / giọng **đọc từ môi trường và ghi lại**, không Pass / Fail theo con số; cam từ **≥ 80%**, **100% = đen** (AC44; US7 ghi "đỏ" → Note, lỗi nhẹ); áp cho cả 3 thanh E10 + thanh E1 | Khung riêng / cách đếm khác → viết lại case E10 phần ảnh / giọng; không cấu hình được ảnh / giọng (Q-27) → ĐO & GHI | P6 |
| **GA-04** | Q-04 | Xoá cuộc trò chuyện có lịch → **xoá luôn lịch** (BR7 / AC32); cảnh báo AC32 chỉ khi lịch **chưa chạy / đang bật** (đã chạy xong → ĐO & GHI); kiểm ở trang Lịch đã đặt | BA chọn phương án 2 → đổi AC32 / AC33 / AC40 / AC43 | P4, P5 |
| **GA-05** | Q-05 | **B0 = B1 = "màn Goni trống chưa có cuộc trò chuyện"**; sau xoá cuộc đang mở / xoá toàn bộ → màn trống đó, menu đóng, không còn nội dung đã xoá; bàn phím mở hay không **ĐO & GHI**; từ E9 xoá toàn bộ → thoát Cài đặt về màn trống | US1 chốt B0 ≠ B1 → đổi Expected AC7 / AC34 / AC43 | P1, P4 |
| **GA-06** | Q-06 | AC38, AC39 **trong phạm vi bản đầu** (có AC); gắn `Phụ thuộc Q-06` | OQ5 loại → NA; AC37 còn 5 mục (4 nếu không có lịch) | P5 |
| **GA-07** | Q-07 | **Không** giới hạn số cuộc trò chuyện, **không** tự xoá; test 29 / 30 / 31 / 65 / 100+; hiệu năng ĐO & GHI | OQ3 có giới hạn / tự xoá → thêm case cảnh báo + cascade link / lịch | P1 |
| **GA-08** | Q-08, Q-09 | Ghim tối đa **5**, **BE enforce** (ghim thứ 6 từ máy thứ hai / API nếu có); "Đã ghim" hiện đủ cuộc ghim **kể cả cũ hơn trang đầu** (thực tế chỉ hiện sau khi cuộn → finding Medium, không tự đổi Expected); nhóm "Đã ghim" ẩn khi không còn ghim | OQ6 đổi số → đổi chữ AC22 + biên 4 / 5 / 6 | P3, P1 |
| **GA-09** | Q-10, Q-11 | Hôm nay = cùng ngày lịch theo **giờ máy**; Hôm qua = liền trước; "7 ngày trước" = 2–7 ngày; "30 ngày trước" = 8–30 ngày; cũ hơn → theo tháng (thêm năm khi khác năm); nhóm tính theo **thời điểm tin mới nhất**; ca biên **mơ hồ** (7 / 8, 30 / 31) → **ĐO & GHI** (Note ghi cả hai cách đọc), chỉ Pass / Fail ca không mơ hồ; đổi tên / ghim / bỏ ghim **không** đổi "tin mới nhất"; định dạng ngày hiển thị → ĐO & GHI | BA chốt ranh giới → đổi Expected ca biên | P1, P3, P2 |
| **GA-10** | Q-17, Q-18 | Xoá là **tất cả hoặc không gì cả** quan sát qua hành vi: thành công → cuộc **không còn** ở menu, tìm kiếm, máy khác, link (không mở được nội dung), lịch gắn, ảnh Goni; lỗi (AC35) → dòng còn **và** link mở được **và** lịch còn **và** ảnh còn; **mất một phần = Critical (data-integrity)**; xoá toàn bộ: hạn mức đã dùng + xác thực SĐT **giữ nguyên**; hiển thị link sau xoá / ảnh-tệp người dùng gửi `Chờ Q-17`; xoá toàn bộ lỗi / loading `Chờ Q-18` | Fault-injection cần Dev (Q-27); chưa có → `Blocked (Chờ Q-27)` ca lỗi giữa chừng | P4 (+ P7) |
| **GA-11** | Q-19 | "60 ký tự" đếm theo **ký tự người dùng thấy** (emoji, chữ có dấu = 1); biên 0 / 1 / 59 / 60 / 61; tên cũ > 60, trùng tên, xuống dòng → ĐO & GHI; cho trùng tên | FE đếm theo đơn vị mã hoá → bug Low + Note | P3 |
| **GA-12** | Q-22, Q-28 | **Bất biến bảo mật** (4 điểm mục 1.1); cuộc trò chuyện theo **tài khoản**, đổi workspace → ĐO & GHI; thông báo / điều hướng khi bị từ chối `Chờ Q-24`; cache không còn dữ liệu tài khoản cũ kể cả offline | Không cần BA; vi phạm = Critical bảo mật | P7 (+ P1 AC10, P2 hiển thị) |
| **GA-13** | Q-12, Q-25, Q-26 | US1 / US4 / hàng F chưa có tài liệu → chỉ kiểm "**mở đúng đích + đúng cuộc trò chuyện**", bên trong `Chờ Q-25`; chữ UI = nguyên văn trong "…" của AC; bố cục / màu / khoảng / biểu tượng **không** assert (ĐO & GHI); E7 điểm chưa rõ (Q-12) ĐO & GHI | Có Figma / tài liệu → bổ sung assert | P1, P3, P4, P5, P6 |
| **GA-14** | (automation) | Regression **manual** trên thiết bị thật; đánh dấu `Automation candidate` (nhóm ngày, ghim 5, đổi tên biên, tìm 1 / 2 ký tự); không code automation tới khi có stack mobile | Có Appium / Maestro / Detox mới xét | P7, mục 3.4 |
| **GA-15** | (perf-smoke) | US3 không có yêu cầu hiệu năng → **ĐO & GHI** thời gian mở menu (30 / 100+), tải trang tiếp, kết quả tìm, xoá toàn bộ; không Fail theo ngưỡng | — | P1 / P2 / P4 số liệu, P7 tổng hợp |
| **GA-16** | Q-29 | a11y: VoiceOver / TalkBack đọc được nhãn menu, dòng (kèm "đã ghim"), bảng nhấn giữ (kèm hành động thay thế), hộp thoại, thanh hạn mức (kèm %, không chỉ dựa màu), công tắc (kèm trạng thái); vi phạm = finding **Usability**, **không chặn sign-off** tới khi Q-29 chốt | Q-29 chốt → nâng mức | P7 (không tính AC) |
| **GA-17** | Q-38 | "Huỷ" ở hộp thoại xoá một (E5) và xoá toàn bộ = **đóng hộp thoại, không đổi dữ liệu, không hiện thông báo**; xoá toàn bộ khởi từ E9 thì **ở lại trang Cài đặt Goni** | Q-38; chạm ngoài / Back chỉ ở nhóm B (ĐO & GHI). BA chốt khác → đổi Expected case Huỷ; phủ AC31 / AC43 vẫn đủ nhờ case xoá chính | P4 |
| **GA-18** | Q-41 (phụ thuộc Q-06) | "Tìm trong cuộc trò chuyện" (AC38) **áp cùng cách khớp của BR6 cho cả hai phía** (tin người dùng + tin Goni); ngưỡng ký tự, độ trễ ĐO & GHI (nhóm B); chỉ assert khi gõ đúng chữ có dấu, chữ thường, cả cụm | Q-41 (a), AC38 còn trong phạm vi (Q-06). BA chốt chỉ tìm một phía / ngưỡng khác → đổi dữ liệu tìm trong cuộc + Expected 2 case; AC38 vẫn có 1 case phủ độc lập | P5 |
| **GA-19** | Q-03, Q-14 (a) | Hết khung 5 giờ mà **chưa có câu chat mới** = "chưa có khung nào đang chạy" → E1 hiện "Hạn mức 5 giờ · đã dùng 0%", **không hiện giờ làm mới** (suy từ US7 BR1 + BR11) | Q-14 (a). BA chốt khác (vẫn hiện giờ cũ / 100%) → đổi Expected 2 case | P6 |
| **GA-20** | Q-14 (d), Q-16 | E10 **có nút xác thực ⇔ tài khoản chưa xác thực SĐT** (suy từ vế phủ định BR12 + US7 BR6; SĐT cũ chưa xác thực = chưa xác thực) | BA chốt khác → đổi Expected 2 case (có / không nút) | P6 |
| **GA-21** | Q-39 | Link chia sẻ đã thu hồi phải ngừng lộ nội dung **không muộn hơn lần mở lại sau 1 phút kể từ thông báo "Đã xoá cuộc trò chuyện"**; còn lộ ở lần mở sau ≥ 1 phút = **Critical bảo mật**; chỉ lộ ở lần mở ngay sau xoá rồi hết = finding **Medium**, ghi độ trễ; ảnh Goni qua địa chỉ trực tiếp ĐO & GHI. Kiểm bằng tab ẩn danh **mới**, ghi giờ thử | Q-39 chưa trả lời; **ngưỡng 1 phút vẫn gửi BA / BE xác nhận qua Q-39**. Chốt ngưỡng khác → đổi Expected các ca link ẩn danh P4 / P7 | P4, P7 |
| **GA-22** | (liên quan Q-20) | Ký tự `%`, `_`, dấu nháy, dấu nhỏ hơn gõ vào ô tìm là **ký tự thường**: không trả toàn bộ danh sách, không lỗi, không treo | BE chưa chốt hỗ trợ ký tự đại diện. BE chốt hỗ trợ → đổi Expected bước 1–3 của ca gõ ký tự đặc biệt (P7) | P7 (P2 hiển thị) |

*GA-17…GA-22 phát sinh ở Phase 3 (mã tạm `GA-P4-01`, `GA-P5-01`, `GA-P6-01`, `GA-P6-02`, `GA-P7-01`, `GA-P7-02`), **Hồng duyệt 17/11/2026**; câu chữ đầy đủ + ID case ở INTAKE §9. Tổng **22 GA**.*

**Phần `Chờ` (GA không suy ra được), ước số:** Q-15 (E9 + BR13: mặc định công tắc, từ chối quyền, push thật, dòng "Số điện thoại" / "Link đã chia sẻ" bấm đi đâu) ≈ 9 · Q-17 (hiển thị link sau xoá, ảnh / tệp người dùng gửi) ≈ 4 · Q-18 (xoá toàn bộ loading / lỗi / máy khác đang mở) ≈ 4 · Q-24 (câu thông báo mất mạng / cuộc không còn / hết phiên / không quyền) ≈ 6 · Q-25 (bên trong US1 / US4 / hàng F) ≈ 4 · Q-12 (E7 vs E3) ≈ 3 · Q-14 (d)(f) ≈ 3. **ĐO & GHI** (không tính Chờ): Q-10 (ca biên), Q-16, Q-19 (một phần), Q-20, Q-21, Q-23, độ trễ sync, bàn phím sau xoá.

### 1.5 Kỹ thuật thiết kế theo part (hướng dẫn writer — không phải test case)

- **P1:** bảng **biên phân trang** 29 / 30 / 31 / 61 cuộc; **biên nhóm ngày** (hôm nay, hôm qua, 2, 7, 8, 29, 30, 31 ngày, đầu tháng, tháng trước, **năm trước** ghi năm) × 2 chiều hiển thị (T1); nhóm rỗng không hiện; thứ tự "tin mới nhất" (mở xem không gửi thì không đổi); AC3 dòng nền xám + cuộc ngoài trang đầu (GA-08, Q-09 c); state-transition menu {đóng, mở, đóng bằng vùng tối / vuốt trái / Back Android × 3 nút + cử chỉ + iOS}; bàn phím hạ khi mở menu; BR1 vế chưa gửi câu nào → không có dòng mới; AC10 offline (cache + dòng cảnh báo, lần đầu không cache `ĐO & GHI` Q-22 a). Ca **đổi giờ máy qua nửa đêm khi menu mở** chỉ làm exploratory ở P7.
- **P2:** **EP + biên từ khoá** 0 / 1 / 2 ký tự, debounce 300ms (gõ nhanh, xoá nhanh); EP khớp {tiêu đề, nội dung, cả hai, không khớp E8}; **thứ tự** tiêu đề trước nội dung, mỗi nhóm mới trước; **tìm không dấu ↔ có dấu**, hoa / thường, "đ / Đ", NFC / NFD (T3); "N kết quả cho …" + từ khoá in đậm (kể cả khớp không dấu); bấm kết quả → mở + cuộn tới tin khớp (nhiều chỗ khớp / tin xa → ĐO & GHI Q-20 g); X → danh sách đầy đủ; offline (AC18). Hiển thị an toàn của trích đoạn / tiêu đề chứa ký tự đặc biệt (GA-12 điểm 4) — **mô tả bằng lời**.
- **P3:** **decision table trạng thái dòng** (ghim / thường × đang mở / không × có lịch / không) cho bảng E3; **state-transition** ghim → bỏ ghim → về đúng nhóm ngày (AC23); **biên ghim 4 / 5 / 6** (ghim thứ 6 ở máy này + từ máy thứ hai nếu BE enforce); toast, biểu tượng ghim, thứ tự "Đã ghim" theo thời điểm ghim; nhấn giữ → rung + bảng (ngày + tiêu đề ≤ 2 dòng, 4 mục); **biên tên** 0 / 1 / 59 / 60 / 61, chỉ khoảng trắng, không đổi, dán dài, emoji, có dấu; Lưu mờ / sáng; Huỷ / chạm ngoài; **lỗi lưu** (giữ chữ — AC30, Q-24); đổi tên không đổi thứ tự (AC28); BE không đặt lại tên đã đổi (BR5, cần US1 → Chờ Q-25); chia sẻ (AC24) chỉ mở đúng đích.
- **P4 (data-integrity):** **decision table cascade** {đang mở / không × có lịch chưa chạy / lịch đã chạy / không lịch × có link / không × có ảnh Goni / không × ảnh đã lưu về máy}: kỳ vọng từng vế **quan sát được** (menu, tìm kiếm, máy thứ hai, trình duyệt ẩn danh, trang Lịch đã đặt, "Ảnh và tệp"); hộp thoại E5 + câu cảnh báo, thêm câu khi có lịch (AC32); xoá cuộc đang mở → màn trống (AC34, GA-05); xoá lỗi (AC35: dòng còn **và** link / lịch / ảnh còn — fault-injection Q-27); xoá toàn bộ (AC43): hộp thoại, Huỷ, xoá, màn trống, **hạn mức % + "Số điện thoại" vẫn đã xác thực**, tài khoản trống bấm xoá (Q-18 e); xoá khi Goni đang trả lời (Q-17 d); thoát app giữa lúc xoá toàn bộ nhiều dữ liệu (ĐO & GHI). **Mỗi ca phá huỷ dùng dữ liệu 1 lần**, ghi rõ trong Data + Precondition.
- **P5:** E7 từ header: tiêu đề + số liệu (tin 2 phía, ảnh / tệp gồm người dùng gửi + Goni tạo — BR14, Q-23) + số mục (7 → 6 khi không có lịch; OQ5 → GA-06); AC38 thanh tìm / tô nền / "1/5" / mũi tên; AC39 lưới + danh sách (màn riêng chưa vẽ → ĐO & GHI chi tiết); AC40 lọc đúng cuộc trò chuyện, ẩn mục khi không có lịch; AC41 **điểm vào** 4 hành động từ E7 (xem quy tắc sở hữu); "…" ở màn trống chưa gửi câu nào (Q-12 d → ĐO & GHI).
- **P6:** **EP trạng thái hạn mức** T0 / T5 / T6 / T9 (0%, 79%, 80%, 99%, 100% chat; lượt ảnh / giọng gần hết): màu cam từ ≥ 80%, đen ở 100% (GA-03; dark mode ĐO & GHI), thanh E1 vs E10, "Hạn mức 5 giờ · đã dùng 0%" không hiện giờ làm mới khi chưa có khung (BR11), E10 khi chưa có khung `ĐO & GHI` (Q-14 a); xác thực SĐT giữa khung → E1 / E10 cập nhật (cần US7 BR9); đã xác thực → **không có nút xác thực** (BR12, US7 AC8); nút xác thực mở đúng đích (Q-14 d); AC42 3 nhóm + dòng "Số điện thoại" (T6 số che, T5 "Chưa xác thực", T7 SĐT cũ chưa xác thực — ĐO & GHI Q-16); **BR13** 2 công tắc độc lập: mặc định, bật → xin quyền (Android 13+ / ≤ 12 / iOS tách dòng), từ chối quyền → chỉ cách vào Cài đặt máy, quyền bị tắt sau khi bật, push thật "Kết quả của lịch đã đặt" / "Hạn mức mở lại" (Dev kích — Q-27); `Chờ Q-15` phần ngoài BR13.
- **P7:** (a) **Security GA-12** ma trận bề mặt × tài khoản (T8): liệt kê / tìm toàn văn / thao tác (ghim, đổi tên, xoá) / mở từ thông báo-link; đăng xuất A → đăng nhập B cùng máy (cả offline); link thu hồi bằng **trình duyệt ẩn danh không đăng nhập**; thao tác theo id của người khác qua API chỉ khi Dev cấp contract (`qa-api-test`, `Blocked` nếu chưa — không bịa endpoint); (b) **Đa thiết bị GA-01**: ghim / đổi tên / xoá / xoá toàn bộ / thứ tự / hạn mức giữa Android và iOS cùng tài khoản; xoá cuộc đang mở ở máy kia; ghim thứ 6 song song; đổi tên đồng thời; (c) **Hồi quy R1–R8** (INTAKE §7); (d) **a11y** GA-16 (kiểm tay VoiceOver / TalkBack, không axe); (e) **Exploratory** charter X1–X10 (mục 2); (f) **PS-01…PS-04** ĐO & GHI.

## 2. Test types áp dụng

Intake: `lane = high-risk`; flags `data-integrity` (**hard gate**), `security-test` (**hard gate**), `regression-scope`, `cross-service-e2e` (flag, không châm gate — không có contract), `flaky-risk`. `testDepth` = Happy + Edge + Error đủ BR1…BR14 + AC1…AC44 + vế không AC × 2 nền tảng + security black-box + data-integrity xoá + đa thiết bị + exploratory + a11y + regression (INTAKE §3).

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | Mỗi AC ≥ 1 case **không Chờ**, chạy **cả Android và iOS**; AC1–AC44 ở P1–P6; case phụ thuộc GA ghi điều kiện ở Note |
| System / E2E | ✅ | **System:** biên phân trang / nhóm ngày / ghim / tên / từ khoá (P1–P3), decision table trạng thái dòng (P3), decision table cascade xoá (P4), state-transition menu / ghim, EP hạn mức (P6). **E2E** (`cross-service-e2e`): xoá → link ẩn danh / lịch / "Ảnh và tệp"; xoá toàn bộ → 3 loại sạch + hạn mức giữ; xác thực SĐT giữa khung → E1 / E10; push. Thiết bị thật; **không** Playwright (app native) |
| Security (black-box) | ✅ | **Hard gate** `security-test`: P7 ma trận GA-12 (tài khoản A / B, tìm kiếm không rò, cache sau đăng xuất / offline, link thu hồi, hiển thị an toàn, API theo id nếu có contract) |
| Data-integrity | ✅ | **Hard gate** `data-integrity`: P4 + điểm giao P7 (xoá chéo 2 máy, link thu hồi); GA-10; fault-injection / xem BE cần Dev (Q-27) |
| Regression | ✅ | `regression-scope` (menu là điều hướng duy nhất của Goni): R1–R8 ở P7; R1 / R2 / R3 / R5 chạy lại sau **mỗi** lần Dev sửa; manual (GA-14) |
| Exploratory | ✅ | high-risk + `flaky-risk`. Charter: **X1** vuốt cạnh trái xung đột Back (Android cử chỉ / iOS); **X2** mất mạng giữa ghim / đổi tên / xoá / tải thêm / tìm; **X3** máy B xoá cuộc đang mở / đang gõ / Goni đang trả lời ở máy A; **X4** đổi giờ máy qua nửa đêm khi menu mở (nhóm ngày); **X5** xoay màn + menu; **X6** cỡ chữ lớn nhất, dark mode với thanh "đen ở 100%"; **X7** gõ tìm nhanh rồi xoá nhanh, nhấn giữ + kéo; **X8** xoá toàn bộ khi nhiều dữ liệu (thời gian, thoát app giữa chừng); **X9** nâng cấp từ bản cũ giữ dữ liệu / app bản cũ với BE mới; **X10** tiêu đề / nội dung lạ (emoji, dấu tổ hợp, rất dài, ký tự đặc biệt — mô tả bằng lời) — ĐO & GHI |
| Accessibility (a11y) | ✅ | VoiceOver / TalkBack kiểm tay (không axe — app native): GA-16, finding Usability, **không chặn sign-off** tới khi Q-29 chốt |
| Perf-smoke | ✅ | **ĐO & GHI, không assert** (GA-15): **PS-01** mở menu 30 / 100+ cuộc; **PS-02** tải trang tiếp; **PS-03** thời gian ra kết quả tìm (debounce 300ms + trả); **PS-04** xoá toàn bộ nhiều dữ liệu. Ghi thiết bị, build, mạng |
| API (REST-assured / Karate) | ☐ (có điều kiện) | Chỉ khi Dev cấp contract API (danh sách / tìm / ghim / đổi tên / xoá / xoá tất cả) → P7 IDOR theo id + P3 ghim thứ 6 (`qa-api-test`). **Không** bịa endpoint |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env (config inline):** local / staging / uat. **Chạy chính = staging** (BE + hạn mức + push + hàng F + US4 chung; Dev seed / xem được dữ liệu sau xoá — Q-27); **uat** smoke P1 (AC1–AC9), P2 (AC11–AC17), P3 (ghim / đổi tên), P4 (AC33, AC43), P6 (AC44) + R1–R3 trước go-live; **local** không dùng (app native).
- **Build:** iOS qua **TestFlight**, Android qua **Google Play Internal testing** / APK — có US3 **cùng lúc** US1 + US4 + hàng F (Q-25 d), feature flag (nếu có) bật. Ghi `model – OS – App v__` + build / commit + "US3 DRAFT 16/11/2026 (đọc 17/11)" trong mọi run; file US3 đổi → rà plan + case trước khi chạy.
- **Thiết bị thật:**
  - iOS: 1 máy mới nhất + 1 máy **thấp nhất app hỗ trợ** (hỏi Dev) + 1 máy **màn nhỏ** (menu 320px che gần hết màn).
  - Android: 1 máy mới nhất + 1 máy thấp nhất; **1 máy điều hướng 3 nút + 1 máy cử chỉ** (Back ở menu, vuốt cạnh trái); **Android 13+ và ≤ 12** cho quyền thông báo (BR13).
  - **2 thiết bị cùng tài khoản (1 Android + 1 iOS)** cho BR1, ghim song song, xoá chéo (P7); đồng bộ đồng hồ 2 máy.
  - Emulator / simulator chỉ rà chữ / layout; **không** là bằng chứng cho P4 (cascade), P7 (security, sync), P6 (push, quyền).
- **Trình duyệt ẩn danh** (Chrome / Safari, không đăng nhập) để mở link chia sẻ đã thu hồi (cần hàng F có build).
- **Công cụ:** proxy / throttle (Charles / Proxyman, Network Link Conditioner) cho mất mạng khi ghim / đổi tên / xoá / tải thêm / tìm; **đổi giờ máy / múi giờ** cho nhóm ngày (hoặc Dev seed timestamp — ưu tiên, Q-27); bật / tắt quyền thông báo cấp OS.
- **Chưa có thông tin:** phiên bản app, ngày build, OS thấp nhất, feature flag, đường dẫn Outline (Q-27). Chặn **thực thi**, không chặn viết case.

### 3.2 Chiến lược dữ liệu test

> Tên tạm do QA đặt (dùng trong case); tài khoản thật điền khi được cấp (Q-27). **Không** dùng tài khoản production. **Hệ quả cốt lõi (RK-01):** xoá một / toàn bộ là **vĩnh viễn, không khôi phục** → case phá huỷ **không lặp được** trên cùng dữ liệu → mỗi case ghi "dùng 1 lần" + cần **cơ chế seed lại**; ca ghim / đổi tên hoàn tác được (bỏ ghim, đổi lại) nhưng ghi trạng thái đầu / cuối.

**Ma trận tài khoản / dữ liệu** (mở rộng INTAKE §5 — mã T0–T9 giữ nguyên):

| Mã | Trạng thái | Dùng cho (part) | Tính chất | Chuẩn bị |
|---|---|---|---|---|
| **T0** | Tài khoản **chưa có cuộc trò chuyện** | P1 (E6 AC36, BR1 chưa gửi không lưu), P4 (sau xoá toàn bộ), P6 (chưa có khung) | Bền (trạng thái tự trở lại khi xoá sạch) | Tài khoản mới |
| **T1** | **3–6 cuộc** rải đúng biên ngày: hôm nay, hôm qua, 2, 7, 8, 29, 30, 31 ngày trước, đầu tháng, tháng trước, **năm trước** | P1 (BR2, BR3), P3 (AC23), P2 | Bền nếu không xoá; **phụ thuộc ngày chạy** → ghi ngày + giờ máy trong Precondition | Seed timestamp (Q-27) hoặc đổi giờ máy |
| **T2** | **> 30 cuộc** (65 và 100+) trải nhiều tháng, có ghim 4 / 5; có cuộc cũ hơn trang đầu; cuộc đã ghim cũ | P1 (AC3, AC9, BR9), P3 (AC22), P5, PS | Bền; ca ghim hoàn tác sau khi chạy | Seed hàng loạt |
| **T3** | Dữ liệu **tiếng Việt**: "quảng cáo" / "quang cao" / "QUẢNG CÁO", từ có đ / Đ ("Đà Nẵng" / "da nang"), dấu dựng sẵn và tổ hợp (NFC / NFD), từ 2 ký tự, từ ở giữa tin / ở tiêu đề / cả hai, từ khoá không có ở cuộc nào ("hoá đơn"), tiêu đề chứa ký tự đặc biệt / emoji / ký tự giống thẻ markup (**mô tả bằng lời**, không chép payload) | P2, P3 (đổi tên), P7 (hiển thị an toàn) | Bền | Seed nội dung tin |
| **T4** | Bộ **dữ liệu xoá**: cuộc A (lịch **chưa chạy** + link đang hoạt động + ảnh Goni tạo + ảnh / tệp người dùng gửi), B (lịch **đã chạy**), C (không lịch / link / ảnh), D (cuộc **đang mở**), E (đã ghim) — **mỗi bộ dùng 1 lần** | P4, P5 (xoá từ E7, lọc lịch), P7 (link ẩn danh, xoá chéo) | **Tiêu hao** (RK-01) | Cần US4 + hàng F + tạo ảnh có build; Dev seed lại (Q-27) |
| **T5** | **Chưa xác thực SĐT** (3 câu / khung) | P6 (nút xác thực, xác thực giữa khung), P4 (hạn mức giữ sau xoá toàn bộ) | Bền; xác thực giữa khung làm tài khoản thành T6 (dùng 1 lần cho ca này) | Hạn mức nhỏ (Q-27) |
| **T6** | **Đã xác thực SĐT** (30 câu / khung) | P6 (không nút, số che), P4 (BR8 vế phụ) | Bền | |
| **T7** | Có **SĐT cũ chưa xác thực** (form cũ) | P6 AC42 (Đ-12) | Bền | Dev seed |
| **T8** | **Tài khoản thứ hai (B)** + máy thứ hai (không chia sẻ gì với T4 / T2) | P7 ranh giới tài khoản, cache sau đăng xuất, BR1 | Bền | |
| **T9** | Hạn mức chat **79 / 80 / 99 / 100%** + ảnh / giọng **gần hết lượt** | P6 (AC44, màu thanh) | Tiêu hao theo khung (làm mới sau 5 giờ hoặc Dev reset) | Rút ngắn khung + hạn mức nhỏ + cấu hình ảnh / giọng (Q-03, Q-27) |

**Nhân bản theo nền tảng:** T2, T4, T5 / T6 cần **một bản cho Android và một bản cho iOS** (hoặc luân phiên có seed lại) để 2 tester / 2 máy chạy song song không đạp dữ liệu nhau. T8 + máy thứ hai dùng chung cho P7.

**Ước lượng tiêu hao (writer / executor chốt):** ca phá huỷ ≈ 45–60 lần chạy (P4 ≈ 30–35, P5 ≈ 6–8, P7 ≈ 8–10, X3 / X8) → cần **≥ 60 cuộc trò chuyện loại A–E mới / vòng** hoặc cơ chế **reset / seed lại** (Q-27 #8); không có reset → chỉ chạy được đợt A–B (≈ 65% case).

**Thứ tự chạy (phá huỷ chạy cuối):**
1. **Đợt A (chỉ đọc, không đổi dữ liệu):** P1 (AC1–AC10, AC36), P2, P5 hiển thị (AC37–AC40 chưa bấm hành động), P6 hiển thị (AC42, AC44 trên T5 / T6 / T9), P7 a11y + hiển thị an toàn + cache offline, PS-01…PS-03.
2. **Đợt B (đổi nhẹ, hoàn tác được):** P3 (ghim, đổi tên — ghi trạng thái đầu / cuối), P6 BR13 công tắc, P7 sync 2 máy (ghim / đổi tên / thứ tự), ghim thứ 6 song song.
3. **Đợt C (phá huỷ — dữ liệu 1 lần, seed lại giữa các case):** P4 (AC31–AC35 trước, **AC43 xoá toàn bộ cuối cùng**), P5 xoá từ E7, P7 link ẩn danh sau xoá + xoá chéo + X3; sau mỗi ca ghi "T4-n đã dùng".
4. **Đợt D (cần Dev — Q-27):** P4 xoá lỗi giữa chừng + xem BE sau xoá, P3 ghim thứ 6 qua API, P6 hạn mức nhỏ + cấu hình ảnh / giọng + push, P7 IDOR / contract API; thiếu → `Blocked (Chờ Q-27)`.
5. **Đợt E:** exploratory X1–X10, PS-04, hồi quy R1–R8 cuối (R1 / R2 / R3 / R5 cũng chạy lại sau mỗi lần sửa).

**Dữ liệu cố định cho writer (ký hiệu):**

| Ký hiệu | Nội dung | Dùng |
|---|---|---|
| **TEN-0 / TEN-1 / TEN-59 / TEN-60 / TEN-61** | Tên đổi có độ dài 0 (rỗng), 1, 59, 60, 61 ký tự nhìn thấy (chuỗi chữ Việt có dấu + 1 biến thể có emoji) | P3 AC26–AC27 (GA-11) |
| **TEN-SPACE** | Chỉ khoảng trắng; **TEN-SAME** = giữ nguyên tên cũ; **TEN-LONG-OLD** = tên BE đặt > 60 | P3 AC26, Q-19 (ĐO & GHI) |
| **KW-1 / KW-2 / KW-NOACCENT / KW-UPPER / KW-DD / KW-NONE** | 1 ký tự · 2 ký tự · "quang cao" · "QUẢNG CÁO" · từ có đ / Đ · "hoá đơn" (không có) | P2 AC11–AC17 |
| **DAY-0 / 1 / 2 / 7 / 8 / 29 / 30 / 31 / M-1 / Y-1** | Cuộc có tin mới nhất cách hôm nay 0, 1, 2, 7, 8, 29, 30, 31 ngày; đầu tháng; năm trước | P1 BR3, GA-09 (ca 7 / 8, 30 / 31 mơ hồ → ĐO & GHI) |
| **PIN-4 / PIN-5 / PIN-6** | Tài khoản đang có 4 / 5 ghim; thử ghim thứ 5 / 6 | P3 AC22 |
| **ACC-A / ACC-B** | Hai tài khoản test độc lập (T2 / T4 của A, T8 = B) | P7 |

### 3.3 Cô lập tài khoản / quyền (security-test — không phải tenant)

Không có flag `multi-tenant-isolation` (spec theo **tài khoản**, không theo tenant / workspace — INTAKE §3; Q-28 chưa chốt) → **không** chiến lược tenant riêng; nếu Goni hoá ra theo workspace → bật flag + bổ sung ca đổi workspace (hiện **ĐO & GHI**). Cô lập **giữa tài khoản** là hard gate `security-test`, bảo đảm bằng: mỗi tester có lô tài khoản riêng; T8 không chung dữ liệu / link / lịch với T4; mỗi máy một tài khoản tại một thời điểm, đăng xuất trước khi đổi; **negative cross-account bắt buộc** (P7): B không thấy / tìm ra / thao tác (ghim, đổi tên, xoá) cuộc trò chuyện của A; tìm kiếm của B không trả từ khoá của A; đăng xuất A → đăng nhập B cùng máy → danh sách (kể cả offline) không còn dữ liệu A; link chia sẻ của A đã thu hồi → ẩn danh không thấy nội dung.

### 3.4 Automation + phân công Phase 3

- **Stack mobile native: chưa có** → **manual** toàn bộ (GA-14); đánh dấu `Automation candidate`: nhóm ngày (P1), ghim biên 4 / 5 / 6 (P3), đổi tên biên (P3), tìm 1 / 2 ký tự + debounce (P2), E6 (P1).
- **Playwright:** không dùng (không có UI web); chỉ trình duyệt ẩn danh bằng tay. **REST-assured / Karate:** có điều kiện, chỉ khi Dev cấp contract (IDOR theo id, ghim thứ 6) — không bịa endpoint.
- **Flaky:** debounce 300ms / đồng bộ / nhóm ngày qua nửa đêm / khung 5 giờ → **không assert theo giây**, không retry mù; ca sync lặp ≥ 2 lần nếu kết quả khác nhau (chỉ khi Fail, vì ca phá huỷ tiêu dữ liệu); ghi mốc giờ máy vào Precondition; thứ tự "đóng menu → mở màn" xác nhận bằng **video**.
- `reportEvidence: true`: mọi run lưu screenshot / video (**2 thiết bị** khi liên quan; ca nhấn giữ / sync / xoá quay video), ảnh trình duyệt ẩn danh trước / sau xoá, ảnh trang Lịch đã đặt / "Ảnh và tệp" trước / sau, HAR / log khi có contract; ghi `model – OS – App v__`, build, tài khoản + mã T, mạng, mốc giờ máy, dữ liệu đã tiêu.
- **Phase 3 — số writer:** 7 writer (P1…P7, mục 1.3), mỗi part một file riêng, gộp sau; kế hoạch ≈ 315 case, **thực tế 367 case (A 233 + B 134)** sau gộp + loop 1 — xem mục 1.3. Writer **không** nạp `qa-testcase-mobile` hay case cũ có payload (giảm lỗi 403); khối thiết bị ghi inline. Part vượt trần → báo parent.

### 3.5 Phụ thuộc Dev / PM / BA phải có trước khi **chạy** (gom từ INTAKE §6, Q-25 / Q-26 / Q-27)

| # | Phụ thuộc | Ai | Để chạy được | Ảnh hưởng nếu thiếu |
|---|---|---|---|---|
| 1 | **Build Android + iOS có US3 + US1 + US4 + hàng F cùng lúc**, phiên bản, feature flag, OS thấp nhất | Dev (Q-25 d, Q-27 #6) | Mọi thực thi; AC8, AC15, AC24, AC32–AC33, AC40, E9 "Link đã chia sẻ", E2E cascade | AC liên quan `Blocked (Chờ Q-25)` / chỉ kiểm điểm giao |
| 2 | **Seed hàng loạt** cuộc trò chuyện + timestamp tuỳ ý + tài khoản T0–T9 (mỗi nền tảng) | Dev (Q-27 #1) | P1, P2, P3, nhóm ngày, phân trang | Chỉ chạy được ca ít dữ liệu; nhóm ngày tạm đổi giờ máy |
| 3 | **Reset / seed lại** sau case xoá | Dev (Q-27 #8) | P4, P5 xoá, P7 sau xoá | Chỉ chạy được ≈ 65% (đợt A–B); ca phá huỷ ≤ số bộ T4 có sẵn |
| 4 | **Rút ngắn khung 5 giờ**, hạn mức nhỏ, **thêm cấu hình lượt ảnh / giọng** (US8 chưa có) | Dev (Q-03, Q-27 #2) | P6 AC44 (cam 80%, đen 100%), "còn X / Y lượt" | Phần ảnh / giọng ĐO & GHI; chat vẫn test được theo US7 |
| 5 | **Xem trạng thái BE sau xoá** (cuộc, tin, link, lịch, ảnh, tệp user gửi, chỉ mục tìm) + **fault-injection** cascade giữa chừng | Dev (Q-27 #3, Q-17) | P4 hard gate (xoá lỗi AC35, nguyên tử) | Kiểm qua UI + ẩn danh + máy thứ hai (yếu hơn); AC35 phần giữa chừng `Blocked`; **user chấp nhận trước sign-off** |
| 6 | **Contract API + mã lỗi BE** (danh sách / tìm / ghim / đổi tên / xoá / xoá tất cả) | Dev (Q-24, Q-27 #4) | P7 IDOR theo id, ghim thứ 6, câu lỗi (Q-24) | Hard gate phủ bằng UI + 2 tài khoản; tầng API `Blocked`, user chấp nhận |
| 7 | **Cơ chế đồng bộ đa thiết bị** (realtime / poll / khi mở menu) | Dev (Q-01, Q-27 #5) | P7 sync; kiểm GA-01 | Giữ GA-01; ĐO & GHI |
| 8 | **Kích push thử** "Kết quả của lịch đã đặt" / "Hạn mức mở lại" | Dev (Q-15, Q-27 #7) | P6 BR13 phần push | `Blocked`; chỉ kiểm công tắc + quyền |
| 9 | **Figma / wireframe E1–E10** (ảnh) | Design (Q-26) | Assert bố cục / màu (hiện ĐO & GHI) | GA-13; không chặn sign-off chức năng |
| 10 | Trả lời **Q-01, Q-02, Q-03, Q-04, Q-05, Q-06** (chặn nhóm lớn) | BA / BE / Hường | Đóng GA-01…GA-06 | Giữ GA; rà lại case trước sign-off |
| 11 | Điền Phụ trách, chốt OQ1–OQ6, version US3 (DRAFT) | BA / PM | Ghi run đúng phiên bản | RP-02 |

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa` dạng `be.done + fe.done`; US3 không có contract API trong tài liệu. Entry thực tế (theo quyết định của Hồng: **gate thực thi = BE + FE done; Q-25 / Q-26 / Q-27 chặn thực thi**):

1. **BE done + FE done (Android + iOS):** Dev báo xong US3 trên **staging** (BE + iOS TestFlight + Android Internal); ghi build / commit + "US3 DRAFT 16/11/2026" vào mọi run. US3 đổi → rà plan + case.
2. **Q-25 đóng điều kiện thực thi:** build có US1 + US4 + hàng F cùng US3 (hoặc user ghi nhận chạy phần chỉ kiểm điểm giao).
3. **Q-26:** có Figma / ảnh E1–E10, **hoặc** user chấp nhận chạy chức năng với bố cục / màu ĐO & GHI (GA-13).
4. **Q-27 (tối thiểu để bắt đầu):** seed tài khoản T0–T9 + dữ liệu mục 3.2; công cụ #2 (seed) sẵn sàng; #3 (reset) và #4 / #5 / #6 / #8 theo **đợt** (mục 3.2) — thiếu → `Blocked (Chờ Q-27)` đúng ca, không chặn ca khác.
5. **Thiết bị:** ≥ 2 iOS (1 mới + 1 thấp nhất / màn nhỏ) + ≥ 2 Android (3 nút + cử chỉ; Android 13+ và ≤ 12) thật; **2 thiết bị cùng tài khoản**; proxy cài được trên thiết bị; trình duyệt ẩn danh.
6. **Theo đợt:** Đợt A / B chạy ngay khi có build + seed (với GA-01…GA-22); Đợt C khi có reset / seed lại; Đợt D sau khi có công cụ Dev; ca `Chờ Q-nn` chạy khi có trả lời — **không chờ** để chạy case đã rõ.
7. Dev / BA / PM đã nhận Q-01…Q-29 + Đ-01…Đ-14 (ưu tiên **Q-01, Q-02, Q-03, Q-04, Q-05, Q-17, Q-18, Q-25, Q-26, Q-27**) — **gửi song song, không chờ để viết case** (quyết định 1).

### 4.2 Exit (sign-off)

Exit lấy theo mặc định `projectConfig.qa.exitCriteria` (config inline không khai báo riêng): **acCoverage 100 · passRateBlocking 100 · openCriticalDefects 0**.

- **AC coverage = 44/44 AC có ≥ 1 case KHÔNG `Chờ`, đã thực thi, có evidence, trên cả Android và iOS; BR coverage = 14/14 có case** (thực tế sau Phase 3: 11 BR phủ đủ; **BR1, BR5, BR13 phủ một phần** — vế không AC / `Chờ` ghi rõ ở ma trận BR; sign-off cần user ghi nhận phần chưa phủ hoặc BA đóng Q-46 / Q-25 / Q-15 / Q-45). Case `Chờ Q-nn` **không tính phủ**; case dùng GA tính phủ **có điều kiện**. Mỗi AC phải có ≥ 1 case không Chờ — AC nào chỉ viết được case `Chờ` → writer báo parent (không đẩy sang Chờ im lặng). Sign-off cần mọi `Chờ` đã đóng + thực thi, hoặc user ghi nhận loại / hoãn rõ ràng (quy ước "oos" khi phụ thuộc open question chưa chốt).
- **Hard gate `data-integrity` (Hồng giữ):** mọi case P4 không `Chờ` (gồm ca Bất biến + vế phụ BR7 / BR8 đã lên nhóm A, mục 0 #4) + điểm giao P7 **pass** trên **cả 2 nền tảng**; GA-10 **0 vi phạm** (không có "mất một phần": cuộc / tin / link / lịch / ảnh cùng sạch khi xoá thành công, cùng còn khi xoá lỗi; hạn mức + xác thực SĐT giữ nguyên sau xoá toàn bộ). Phần nguyên tử giữa chừng / xem BE chưa chạy được (Q-27 #5) → ghi "chưa kiểm tầng BE" và **user chấp nhận** trước sign-off.
- **Hard gate `security-test` (Hồng giữ):** mọi case P7 security không `Chờ` **pass** — GA-12 4 bất biến **0 vi phạm** (ranh giới tài khoản, tìm kiếm không rò, cache sau đăng xuất / offline, link thu hồi không lộ nội dung, hiển thị an toàn). Tầng API (IDOR theo id) chưa chạy được (Q-27 #6) → ghi "chưa kiểm tầng API" và **user chấp nhận** trước sign-off. **Sign-off yêu cầu qua cả 2 gate.**
- **Review (qa-reviewer) đạt ngưỡng `wiki/SCORING.md`:** total ≥ 85/100 (tiền lệ cùng cỡ 91–95), không must-fix / block, ⑤ Contradiction = 5, không finding thiếu evidence; nếu không → `loop-back`.
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: P1 AC1, AC2, AC4, AC6, AC9, AC36 + AC10 (cache offline); P2 AC11, AC12, AC14, AC15, AC17; P3 AC20–AC23 (ghim 4 / 5 / 6), AC25–AC28; P4 **toàn bộ** không Chờ; P5 AC37, AC41; P6 AC44 (E1 / E10 hạn mức đúng, không nút khi đã xác thực), AC42; P7 security + sync không rò / không dòng ma; R1, R2, R3, R5.
- **Điều kiện giả định:** P1 **GA-05 / GA-07 / GA-08 / GA-09**; P2 **GA-02**; P3 **GA-08 / GA-09 / GA-11**; P4 **GA-04 / GA-05 / GA-10**; P5 **GA-04 / GA-06**; P6 **GA-03**; P7 **GA-01 / GA-12**. BA / Dev trả lời khác → rà lại case + dữ liệu **trước** sign-off.
- **Q chặn:** **Q-01, Q-02, Q-03, Q-04, Q-06** (nhóm lớn) đã đóng **hoặc** user ghi nhận rủi ro dùng GA khi sign-off; **Q-46** (đăng nhập đồng thời 2 máy — chặn nhóm đồng bộ 2 thiết bị) đã đóng hoặc user ghi nhận nhóm sync chưa kiểm được; **Q-39** (ngưỡng 1 phút của GA-21) đã BA / BE xác nhận hoặc user ghi nhận; Q-25 / Q-26 / Q-27 đã đáp ứng điều kiện thực thi hoặc user ghi nhận phần không chạy được; Q-15 / Q-17 / Q-18 / Q-24 đã đóng hoặc user ghi nhận loại.
- **Perf / a11y:** PS-01…PS-04 đã ghi số (GA-15); a11y finding Usability ghi nhận, không chặn (GA-16) cho tới khi Q-29 chốt.
- **Evidence đầy đủ** cho mọi case pass (screenshot / video 2 thiết bị / ảnh ẩn danh / ảnh trang liên quan trước-sau; `model – OS – App v__`, build, tài khoản + mã T, mạng, mốc giờ máy, dữ liệu đã tiêu).

## 5. Rủi ro / lane

- **Lane:** `high-risk` (INTAKE §3; **5 flag ≥ 4** → high-risk dù hard gate đọc chặt hay rộng; **2 hard gate theo diễn giải — Hồng giữ cả hai** 17/11/2026 → tiếp Phase 2–3 shift-left).
- **Flags:** `data-integrity` (**hard gate**), `security-test` (**hard gate**), `regression-scope`, `cross-service-e2e` (flag, không châm gate — không có contract), `flaky-risk`. Không `multi-tenant-isolation` (theo tài khoản — Q-28), không `no-ac-source`.
- **Hard gates chạm:**
  - `data-integrity` — xoá vĩnh viễn, không thùng rác, kéo theo 4 loại dữ liệu ở nhiều hệ (cuộc trò chuyện + tin, link hàng F, lịch US4, ảnh Goni); lỗi một phần không rollback được (BR7, BR8, RK-01); thêm đồng bộ đa thiết bị, thứ tự / phân trang, "không ảnh hưởng hạn mức".
  - `security-test` — dữ liệu theo tài khoản (liệt kê, tìm toàn văn, thao tác theo id, cache khi đổi tài khoản), link công khai phải thu hồi thật sau xoá, hiển thị an toàn nội dung người dùng / Goni sinh ra (RK-02, RK-03).

### 5.1 Ảnh hưởng tới test focus

- **`data-integrity` →** P4 decision table cascade + GA-10 ở **mọi** ca xoá; quan sát **mọi nơi** (menu, tìm, máy thứ hai, ẩn danh, Lịch đã đặt, Ảnh và tệp), không chỉ dòng biến mất; xoá lỗi → 4 loại cùng còn; dữ liệu 1 lần + seed lại; BE xác nhận khi Dev cấp.
- **`security-test` →** P7 ma trận bề mặt × tài khoản; **không** chỉ tin ẩn / hiện trên UI — thử đường không qua menu (máy B, link ẩn danh, cache offline, API nếu có contract).
- **`cross-service-e2e` →** E2E cascade (P4), xác thực SĐT giữa khung → E1 / E10 (P6), push (P6, Dev kích), lọc lịch (P5), tìm toàn văn (P2).
- **`regression-scope` →** menu trái là **điều hướng duy nhất** của Goni (không thanh dưới — US3:13): R1–R8 ở P7; R1 / R2 / R3 / R5 sau **mỗi** lần sửa.
- **`flaky-risk` →** debounce 300ms, sync không đặc tả độ trễ, nhóm ngày theo giờ máy qua nửa đêm, khung 5 giờ, phân trang cuộn, push, mất mạng giữa thao tác: **không assert theo giây**, ghi mốc giờ, video cho thứ tự / sync, ĐO & GHI độ trễ.

### 5.2 Q / giả định ảnh hưởng part nào (Q-01…Q-29 xem INTAKE §8, không chép lại)

| Q | Mức | Part | Cách xử lý trong plan |
|---|---|---|---|
| Q-01 → GA-01 | CHẶN NHÓM LỚN | P7 (+ P3, P4) | GA, ĐO & GHI độ trễ; ≈ 25–35 case 2 máy |
| Q-02 → GA-02 | CHẶN NHÓM LỚN | P2 | Giả định tìm cả nội dung; BE chốt khác → NA (không Fail) |
| Q-03 → GA-03 | CHẶN NHÓM LỚN | P6 | Chat theo US7; ảnh / giọng ĐO & GHI |
| Q-04 → GA-04 | CHẶN NHÓM LỚN | P4, P5 | Xoá luôn lịch; lịch đã chạy ĐO & GHI |
| Q-05 → GA-05 | MỘT PHẦN | P1, P4 | B0 = B1; bàn phím ĐO & GHI |
| Q-06 → GA-06 | CHẶN NHÓM | P5 | AC38 / AC39 trong bản đầu; OQ5 loại → NA |
| Q-07 → GA-07 | MỘT PHẦN | P1 | Không giới hạn; hiệu năng ĐO & GHI |
| Q-08, Q-09 → GA-08 | KHÔNG CHẶN / MỘT PHẦN | P3, P1 | Ghim 5, BE enforce; Đã ghim hiện đủ |
| Q-10, Q-11 → GA-09 | MỘT PHẦN | P1, P2, P3 | Ranh giới theo giả định; ca biên mơ hồ ĐO & GHI |
| Q-12 | MỘT PHẦN | P5 | ĐO & GHI + `Chờ` ≈ 3 |
| Q-13 → GA-03 | MỘT PHẦN | P6 | Cam ≥ 80%, đen 100%, Note nếu khác US7 |
| Q-14 | MỘT PHẦN | P6 | ĐO & GHI + `Chờ` (d)(f) ≈ 3 |
| Q-15 | MỘT PHẦN | P6 | Viết bước, Expected `Chờ Q-15` ≈ 9 |
| Q-16 | KHÔNG CHẶN | P6 | ĐO & GHI (T7) |
| Q-17, Q-18 → GA-10 | MỘT PHẦN | P4 | Bất biến GA-10 tính phủ; hiển thị link sau xoá / xoá toàn bộ lỗi `Chờ` ≈ 8 |
| Q-19 → GA-11 | KHÔNG CHẶN | P3 | Đếm ký tự thấy được |
| Q-20 | MỘT PHẦN | P2 | Pass / Fail ca không mơ hồ; còn lại ĐO & GHI |
| Q-21 | KHÔNG CHẶN | P1, P7 | ĐO & GHI + exploratory |
| Q-22, Q-28 → GA-12 | MỘT PHẦN | P1 (AC10), P7 | Bất biến bảo mật; cache assert |
| Q-23 | KHÔNG CHẶN | P5 | ĐO & GHI |
| Q-24 | KHÔNG CHẶN | P2, P3, P4, P7 | ĐO & GHI câu thông báo thật; `Chờ` ≈ 6 |
| **Q-25** | **CHẶN thực thi một phần** | P1, P3, P4, P5, P6 | GA-13: mở đúng đích; bên trong `Chờ` ≈ 4 |
| **Q-26** | **CHẶN thực thi UI chi tiết** | Mọi part có màn | GA-13: chữ trong "…" + hành vi; bố cục ĐO & GHI |
| **Q-27** | **CHẶN thực thi** | P3, P4, P6, P7 | Case viết đủ; chưa có điều kiện → `Blocked (Chờ Q-27)` |
| Q-29 → GA-16 | KHÔNG CHẶN | P7 | Finding Usability, không chặn |

Q gửi BA / Dev / PM song song; trả lời sau → writer cập nhật case `Chờ` → đóng + tính phủ. **Phase 3 phát sinh 18 Q mới Q-30…Q-47** (chi tiết INTAKE §8): phần lớn KHÔNG CHẶN (Q-30…Q-38, Q-40…Q-42, Q-44, Q-47); **MỘT PHẦN:** Q-39 (link thu hồi: độ trễ / ngưỡng, GA-21 — security / data-integrity, P4 + P7), Q-43 (khi nào coi là "không có lịch", P5), Q-45 (BR13 Android ≤ 12, P6); **CHẶN NHÓM: Q-46** (một tài khoản đăng nhập đồng thời Android + iOS được không / phiên đơn) → **chặn nhóm đồng bộ 2 thiết bị** (BR1 vế sync, P7 nhóm B GNLS_328–339). Q-46 là điều kiện thực thi cho cả nhóm sync; chưa trả lời → ca 2 thiết bị `Blocked (Chờ Q-46)` / ĐO & GHI. GA mới: GA-17…GA-22 (mục 1.4).

### 5.3 Rủi ro riêng của plan (RK-01…RK-12 xem INTAKE §10)

| # | Rủi ro | Mức | Giảm thiểu |
|---|---|---|---|
| RP-01 | **Thiếu cơ chế seed / reset** → ca phá huỷ (P4, P5, P7) không lặp được, chỉ chạy được ≈ 65% | Cao | Q-27 gửi sớm; đợt A–B chạy trước; ghi "T4-n đã dùng"; nhân bản T4 theo nền tảng; ưu tiên Dev seed (#2, #3) |
| RP-02 | **Spec DRAFT** (6 OQ chưa trả lời, Figma chưa có, mã lỗi trống) → BR / AC / chữ đổi sau khi viết 7 part | Cao | GA có điều kiện (mục 1.4); ghi ngày đọc 17/11; rà lại khi file đổi; chữ UI dẫn nguyên văn "…" một chỗ trong từng part |
| RP-03 | **7 writer song song → lệch quy ước** (GA, định dạng Chờ, ĐO & GHI, trùng AC) | Trung bình | Quy tắc sở hữu AC + Q tạm + dải ID (mục 1.3); parent rà chéo khi gộp (đếm AC 44, BR 14, ID không trùng) trước review |
| RP-04 | **Không cấu hình được lượt ảnh / giọng nói** (US8) → không test "còn X / Y lượt", cam 80%, 100% cho 2 thanh này | Trung bình | GA-03, chat vẫn test được; Q-03 / Q-27 #4; Hồng chấp nhận ĐO & GHI nếu Dev không cấp |
| RP-05 | **Hard gate chỉ phủ qua UI** nếu không xem được BE / không có contract (xoá nguyên tử, IDOR) | Trung bình–Cao | Quan sát đa điểm (menu, tìm, máy 2, ẩn danh, Lịch đã đặt, Ảnh và tệp); tầng BE / API `Blocked`, **user chấp nhận ở exit** |
| RP-06 | **Link chia sẻ thu hồi** chỉ kiểm được khi hàng F có build (chưa có tài liệu) | Cao | Q-25; R4 đối chứng (link hoạt động **trước** xoá); ảnh ẩn danh trước / sau |
| RP-07 | **Ngày chạy đổi nhóm ngày** (T1 phụ thuộc "hôm nay"; đổi giờ máy ảnh hưởng ca khác / push) | Trung bình | Ghi ngày + giờ máy trong Precondition; trả giờ máy sau ca; Dev seed timestamp (ưu tiên); ca biên mơ hồ ĐO & GHI |
| RP-08 | **2 máy khác nền tảng, đồng bộ đồng hồ, sync không đặc tả** → flaky | Trung bình–Cao | GA-01; đo độ trễ ĐO & GHI; lặp chỉ khi Fail; ghi mốc giờ từng máy |
| RP-09 | **Evidence ca xoá** (không khôi phục, không quay lại để chụp) | Trung bình | Chụp / quay **trước** khi xoá; ghi dữ liệu; bắt buộc ảnh trước-sau ở ẩn danh / Lịch / Ảnh và tệp |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/GONI-US3.md` (Phase 3; mã case `GNLS`; **7 part P1…P7**, file part theo parent chốt, gộp sau — gợi ý `wiki/qa/test-cases/_parts/GONI-US3_P<n>.md`)
- Test runs: `wiki/qa/test-runs/GONI-US3_*.md`
- Intake: `wiki/qa/intake/INTAKE-GONI-US3.md`
- AC-source: `tailieu/[GONI] US3 - Lịch sử trò chuyện và Cài đặt Goni.md`
- Spec phụ thuộc: EPIC-SĐT final 19/10 (export (2)) — US7 (BR1, BR2, BR5, BR6, BR9, AC8, AC19), US8 (Daft) · tham chiếu cấu trúc `wiki/qa/test-plans/TP-EPIC-SDT-US12.md`
- Nguồn không kiểm được: Goni US1 / US4 / hàng F · Figma E1–E10 · wireframe artifact claude.ai `3rCNMUEwiCTNz6eDRNz1D6` · mã lỗi BE (cột trống)
- FEAT: **chưa tồn tại** — khi BA / orchestrator tạo `wiki/features/FEAT-<NNN>.md`, backfill `feature:` và tick row 4.4 "Test plan" (**không tick** lần này vì không có spine).

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-17 | QA (qa-test-planner) | Tạo test plan lần đầu (Phase 2) từ INTAKE-GONI-US3 + quyết định của Hồng 17/11/2026 (shift-left, giữ 2 hard gate data-integrity + security-test, duyệt 16 GA có điều kiện): scope black-box BR1…BR14 / AC1…AC44 / E1–E10 + vế không AC (BR1, BR13, vế phụ BR7 / BR8, "Link đã chia sẻ"); out-of-scope dev-owned + §3 ngoài phạm vi + nội dung US1 / US4 / hàng F + layout / màu; bảng chia 7 part P1–P7 (phạm vi AC / BR, ≈ 315 case, ≈ 33 Chờ, dải ID 001–099 … 600–699, quy tắc sở hữu AC, quy ước Q tạm `Q-P<n>-nn`); GA-01…GA-16 kèm điều kiện áp; ma trận T0–T9 mở rộng (T4 bộ dữ liệu xoá tiêu hao, nhân bản theo nền tảng), thứ tự chạy đợt A–E (phá huỷ chạy cuối), ký hiệu dữ liệu; entry (BE + FE done, Q-25 / Q-26 / Q-27 chặn thực thi) / exit (AC 44/44, BR 14/14, qua cả 2 hard gate, S API / BE do user chấp nhận nếu Blocked, SCORING ≥ 85); RP-01…RP-09. Không có FEAT → bỏ verify claim, không tick §4.4. status Draft. |
| 2026-11-17 | QA (qa-test-planner) | Cập nhật sau Phase 3 + review loop 1 (SF-3): số thật **367 case** (A 233 / B 134; Chờ toàn phần 10, một phần 31; AC 44/44; BR 14/14 có case, BR1 / BR5 / BR13 một phần), part không còn dải ID riêng (ánh xạ `_parts-GONI-US3/ID-MAP.md`) + bảng thực tế theo part; thêm GA-17…GA-22 (Hồng duyệt), Q-30…Q-47 (Q-46 chặn nhóm đồng bộ 2 thiết bị); ghi quyết định Hồng: case Bất biến + vế phụ BR7 / BR8 / BR13 lên nhóm A; exit thêm Q-46 / Q-39. status Draft → Ready (chờ re-review). |
