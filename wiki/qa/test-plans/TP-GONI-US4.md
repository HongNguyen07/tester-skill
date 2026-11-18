---
id: TP-GONI-US4
feature: GONI-US4 (không có FEAT spine — nguồn = US4 Goni DRAFT 16/11/2026 trong tailieu/ + spec phụ thuộc EPIC-SĐT final 19/10 + US3 Goni DRAFT 16/11)
caseCode: GNDL
createdBy: QA
createdAt: 2026-11-17
status: Ready          # Draft | Ready | Executing | Signed-off — Ready = test design xong (Phase 3: 486 case đã gộp + review 89/100 pass + sửa review 18/11); CHƯA thực thi (chưa có build / môi trường Q-18) → chưa Executing
lane: high-risk
platforms: [Android, iOS]
parts: [P1, P2, P3, P4, P5, P6, P7, P8]
---

# TP-GONI-US4: Test Plan — [GONI] US4 Đặt lịch cho Goni (app mobile Gopany, React Native, Android + iOS)

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md` và không có `.project-config.yml` → config inline (discipline QA; automation = **manual**, chưa có stack mobile native). AC-source =
> - `tailieu/[GONI] US4 - Đặt lịch cho Goni.md` (177 dòng, **DRAFT – chờ review**, 16/11/2026, đọc ngày **17/11/2026**; trích `US4:<dòng>`): Scope §3 (US4:21-35), User flow §4 + "Ghi chú QA" (US4:41-42), bảng màn G1–G13 §5 (US4:48-60), **18 BR** §6 (US4:66-83, BR n ở dòng 65+n), **50 AC** §7 (US4:92-148), Dependencies §8 (US4:152-157), **8 Open Question chưa có kết quả** §9 (US4:163-170). Cột "Mã lỗi BE" trống; Phụ trách chưa gán; "Số lịch tối đa 5" ghi "số tạm" (US4:73), BR17 ghi "đề xuất" (US4:82).
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-GONI-US4.md` — nguồn §1, BR §2.1, AC → BR §2.2, quy tắc không AC §2.3, flag / lane §3, Đ-01…Đ-28 §4, môi trường + ma trận T0–T13 §5, black-box vs cần Dev §6, hồi quy R1–R8 §7, Q-01…Q-32 §8, GA-01…GA-18 §9, RK-01…RK-13 §10, gợi ý chia part §11.1. Plan này **không chép lại**, chỉ trỏ (`INTAKE §n`).
> - Spec phụ thuộc đã đọc (chỉ phần intake dẫn): US7 Hạn mức ChatGoni (final 19/10: BR1, BR2, BR4, AC7–AC9, màn 16) · US8 Admin hạn mức (Daft) · US3 Goni (DRAFT 16/11: BR1, BR7, BR8, BR13, AC8, AC32, AC40, AC43). **Không có trong `tailieu/`** (= chưa có tài liệu → GA / Q, không bịa): Goni US1 (thẻ lựa chọn giờ, tên cuộc trò chuyện), Figma G1–G13, wireframe artifact claude.ai `3rCNMUEwiCTNz6eDRNz1D6` (không đọc được từ phiên), bảng "Lịch mới", màn "Tuỳ chỉnh…" + hộp thoại "Bỏ thay đổi?" (OQ8), nội dung 4 mẫu gợi ý (OQ7) → **không kiểm được bố cục / màu / khoảng cách**, chỉ kiểm chữ trong dấu "…" của AC + hành vi (GA-16).
>
> **Cách test (đã chốt):** file US4 trong `tailieu/` là bản hiện hành duy nhất; BR / AC có thể đổi khi BA chốt OQ1–OQ8 → rà lại plan + case trước khi chạy (RP-02). Trục truy vết = **BR1…BR18**; AC1…AC50 gắn BR theo INTAKE §2.2. **BR6 (múi giờ UTC+7), BR11 (thử lại), BR17 (tự tạm dừng) không có AC nào** và nhiều BR có vế không AC (INTAKE §2.3) → Trace theo BR. Theo tiền lệ US3 (mục 0 #4 của TP-GONI-US3): vế **có chữ trong spec** (BR6, BR11, BR17, push BR12, thẻ BR13, tóm tắt 100 ký tự…) vào **nhóm A (tính phủ)**; phần không suy ra được từ chữ → nhóm B (QA bổ sung, ĐO & GHI) hoặc `Chờ Q-nn`.
>
> **Chuỗi UI:** assert **nguyên văn trong dấu "…" của AC** (vd "Đã đặt lịch", "Bật thông báo…", "Xoá lịch này?", "Đã tạm dừng lịch", "Kết quả theo lịch đã sẵn sàng"); chữ không có trong AC / bảng §5 (vd dòng giải thích AC39, thẻ lỗi BR11, định dạng ngày) → ĐO & GHI. Bố cục / màu / biểu tượng không assert (GA-16).
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa` / `status.qa`, **KHÔNG tick FEAT §4.4**. Khi BA / orchestrator tạo FEAT → backfill `feature:` và tick row "Test plan".

## 0. Quyết định của Hồng (17/11/2026) — áp dụng cho plan + Phase 3

1. **Gate high-risk → tiếp Phase 2–3 shift-left**, không thu hẹp phạm vi. Case phụ thuộc Q chặn **nhóm** vẫn viết **đủ bước + dữ liệu**, Expected ghi `Chờ Q-nn` (kèm "theo US4 + giả định tạm nếu có + tên câu hỏi"), **không tính vào AC coverage**; câu hỏi gửi BA **song song**. Q chặn **rộng** (Q-01…Q-07) → áp **GA có điều kiện** (case tính phủ, điều kiện ghi ở cột Note), **KHÔNG `Chờ` hàng loạt**. `Chờ` chỉ cho **phần GA không suy ra được** (mục 1.4, bảng "Phần Chờ"). Case "đến giờ" cần môi trường rút ngắn chu kỳ chưa có → **Result `Blocked (Chờ Q-18)` lúc chạy, không đổi Expected** (Q-18 chặn **thực thi**, không chặn thiết kế).
2. **Giữ 3 hard gate:** `data-integrity` (diễn giải: hạn mức = số dư tiêu hao theo chi phí thật, chạy trùng, giới hạn 5 lịch, cascade xoá), `security-test` (diễn giải: deep link / push / API lịch theo id / push sau đăng xuất / màn khoá), `cross-service-e2e` (gate **mới** so với US3 — nghiệm thu chính là E2E scheduler → LLM → hạn mức → chat → FCM → deep link). **Sign-off cần qua cả 3** (mục 4.2).
3. **Duyệt CẢ 18 GA (GA-01…GA-18)** như INTAKE §9 — áp **có điều kiện**, điều kiện ở mục 1.4; case dùng GA ghi điều kiện ở cột Note. BA / Dev trả lời khác một GA → rà lại toàn bộ case thuộc nhóm ở cột phải **trước** sign-off.
4. **Chia Phase 3 thành 8 part chạy song song** theo INTAKE §11.1 (mục 1.3): P1 đặt lịch bằng lời + thẻ quyền + giới hạn 5 lịch (AC1–9) · P2 chip + bảng sửa G3 + công tắc thông báo (AC10–22) · P3 kiểu lặp G7 + múi giờ + lần tới (AC23–28 + phần thời gian AC16–18) · P4 menu "…" (AC29–36) · P5 trang Lịch đã đặt G4 / G10 + mẫu gợi ý + "+ Lịch mới" (AC37–42) · P6 đến giờ + push + deep link (AC43–47) · P7 ngoại lệ (AC48–50, BR10, BR11, BR17) · P8 xuyên nhóm. Tổng ước **380–460 case** *(ước lúc lập plan; thực tế sau Phase 3 = **486 case**, xem mục 1.3)*.

### Quyết định bổ sung sau Phase 3 (17/11/2026 — bước gộp) và sửa review (18/11/2026)

**17/11/2026 — Hồng duyệt khi gộp 8 part** (BRIEF `_parts-GONI-US4/BRIEF.md` mục "Bước gộp"):

5. **Duyệt cả 14 GA phát sinh ở bước viết part → đánh số chính thức GA-19…GA-32**, áp có điều kiện, tính phủ có điều kiện (điều kiện ở Note case; bảng ở mục 1.4). **Q mới của writer đánh số chính thức Q-33…Q-61** (29 câu; mã tạm `Q-P<n>-nn` → bảng đổi mã ở `ID-MAP.md`; ảnh hưởng ở mục 5.2).
6. **Hồi quy R1 / R2 / R3 / R5 (US1 / US7 / US3 / đăng nhập) giữ nhóm A, blocking** như mục 4.2.
7. **P8 thêm 3 case** (nhóm A): (a) đặt lịch bằng lời và "+ Lịch mới" cùng lúc khi còn đúng 1 chỗ (giới hạn 5 lịch, `data-integrity`); (b) lịch tạo từ trang Lịch đã đặt rồi xoá cuộc trò chuyện BE tạo cho nó (cascade, `data-integrity`); (c) cuộc trò chuyện đã ghim nhận kết quả lịch (liên quan Q-11(b) US3).
8. **Gộp theo quy tắc sở hữu mục 1.3, không bỏ case:** chỉ bỏ case trùng hẳn (cùng màn / dữ liệu / Expected) — rà 5 nhóm cặp, **0 case bỏ do trùng**, 0 chuyển nhóm. Đánh số liên tục `[GNDL_NNN]` + `ID-MAP.md` (như US3). Không sửa file US3.

**18/11/2026 — Hồng duyệt sửa theo `wiki/qa/reviews/REVIEW-GONI-US4.md` (89/100, pass):**

9. **Sửa hết must-fix / should-fix** (MF-1, SF-1…SF-8 + nit; riêng plan = SF-6 = cập nhật plan này sau gộp).
10. **Thêm 3 case Edge nhóm A** bổ sung sau review (SF-4): **[GNDL_484]** (AC3 — giờ sát nửa đêm / sang tháng, GA-06) · **[GNDL_485]** (AC29 — menu "…" khi đổi trạng thái hai chiều trên dòng G4) · **[GNDL_486]** (AC38 — mốc ngày khác múi giờ / sắp xếp cùng mốc, GA-06). ID không đánh lại (nằm cuối mục A1 / A4 / A5, không tăng dần trong mục).
## 1. Scope

- **FEAT:** GONI-US4 — người dùng Gopany **đặt lịch cho Goni bằng lời** ngay trong hội thoại (hoặc từ trang Lịch đã đặt): Goni tự chạy câu hỏi đúng giờ **UTC+7**, gửi kết quả vào cuộc trò chuyện và báo qua thông báo đẩy; trong chat chỉ có **chip lịch**, bấm chip mở **bảng Sửa lịch** (tên 1–60, nội dung 1–1.000, kiểu lặp 6 loại, ngày, giờ bước 5 phút, công tắc thông báo); menu "…" (Chạy ngay · Mở cuộc trò chuyện · Tạm dừng / Chạy tiếp · Thông báo · Xoá lịch); **trang Lịch đã đặt** (3 tab, mẫu gợi ý, "+ Lịch mới"); giới hạn **5 lịch Đang hoạt động**; mỗi lần chạy = 1 câu hạn mức (US4:3, :11-13, :21-30, :66-83).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, regression, exploratory, a11y, perf-smoke (**ĐO & GHI**), **security-test** (black-box, hard gate), trên **Android và iOS** (thiết bị thật), có ca **2 thiết bị cùng tài khoản** và ca **máy múi giờ khác UTC+7**. Gồm:

- **BR1…BR18** (US4:66-83), **AC1…AC50** (US4:92-148), bảng màn G1–G13 §5, user flow §4 (+ "Ghi chú QA" US4:41-42). Test depth theo INTAKE §3: Happy / Edge / Error **× 2 nền tảng** + thời gian + hạn mức + push / deep link × 3 trạng thái quyền OS + security black-box + data-integrity + đa thiết bị + exploratory + a11y + regression.
- **Vế không có AC** (INTAKE §2.3): **BR6**, **BR11**, **BR17**; BR7 vế hai lần chạy cách ≥ 1 giờ; BR9 vế "chạy lỗi không tính" + "câu G1 tính 1 câu" (xung đột AC9 — GA-02); BR12 vế phủ định (chưa cấp quyền → không push) + cắt tóm tắt 100 ký tự; BR13 vế "tối đa 1 lần / lịch, không hiện lại sau khi đã cấp quyền"; BR4 vế "lịch lặp không tự hoàn thành"; BR15 vế "kết quả cũ không đổi, hiệu lực từ lần chạy kế"; BR18 vế "BE tính, app không tự tính".
- **Hard gate `data-integrity`:** (1) hạn mức: mỗi lần chạy thành công = đúng 1 câu; chạy lỗi = 0; không tính trùng khi retry / chạy bù / nhấp đúp "Chạy ngay" / 2 máy / kill app; câu đặt lịch G1 theo GA-02; (2) **một giờ hẹn = đúng 1 lần chạy, 1 kết quả** (GA-13); (3) **không vượt 5 lịch Đang hoạt động** kể cả race 2 máy (GA-04, GA-15); trạng thái lịch đúng sau Tạm dừng / Chạy tiếp / Xoá; (4) **cascade xoá với US3**: xoá cuộc trò chuyện / xoá toàn bộ → lịch gắn biến mất khỏi G4 và ngừng chạy (GA-09). Tính hạn mức trùng / sai = **Critical (data-integrity)** — không hoàn lại được.
- **Hard gate `security-test`:** bất biến **GA-12** — (1) push / deep link chỉ mở cuộc của **tài khoản đang đăng nhập**, tài khoản khác không lộ nội dung; (2) thao tác lịch theo id của người khác bị từ chối (UI; API nếu Dev cấp contract), "Chạy ngay" không tiêu hao hạn mức người khác; (3) sau đăng xuất / đổi tài khoản máy **không nhận push tài khoản cũ**; (4) tên lịch / nội dung / tóm tắt hiển thị **an toàn** (như chữ thường, không thực thi, không vỡ bố cục; mô tả bằng lời, không dùng chuỗi payload); (5) tóm tắt trên màn khoá — ghi nhận (privacy). Vi phạm (1)–(4) = **Critical bảo mật**.
- **Hard gate `cross-service-e2e`:** luồng cốt lõi AC43–AC49 chạy xuyên **bộ chạy lịch BE (UTC+7, hàng đợi, retry) → tài khoản ChatGPT dùng chung → tính hạn mức (US7) → kho cuộc trò chuyện (US3) → Firebase push → deep link vào app** (US4:152-153). Cần **≥ 1 case pass E2E đủ chuỗi** trên mỗi nền tảng (mục 4.2).
- **Hồi quy** R1–R8 (INTAKE §7), **exploratory + a11y + perf-smoke** (P8).

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — API tạo / sửa / tạm dừng / xoá / chạy ngay, bộ chạy lịch, hàng đợi + retry, tính "lần tới", nhận biết yêu cầu đặt lịch, tính hạn mức, idempotency, cơ chế FCM (US4:152-153). QA **không lặp lại**; chỉ kiểm hệ quả quan sát được (UI, % hạn mức trước / sau, trang Lịch đã đặt, máy thứ hai, push thật) — với công cụ Dev ở mục 3.5.
- **US4 §3 "Ngoài phạm vi"** (US4:34-35): lịch tạo ảnh / có tệp đính kèm · gửi kết quả qua email / Zalo · chia sẻ lịch · lịch chạy theo sự kiện · **trang Admin cấu hình con số** (số lịch tối đa, số lần thử lại — Q-17 chưa có chỗ chỉnh; test với mặc định 5 / 3, không test đổi cấu hình).
- **Nội dung bên trong US1 / US3 / US7 / US8 / hàng F** (chưa có / thuộc story khác — GA-16): hành vi hỏi đáp, thẻ lựa chọn giờ (chỉ kiểm chữ + 5 lựa chọn, bên trong `Chờ Q-27`), cách đặt tên cuộc trò chuyện, **cách đếm hạn mức của US7** (chỉ đối chiếu % trước / sau — hồi quy R2), cấu hình hạn mức của Admin. **Các case US3 đã có** (`wiki/qa/test-cases/GONI-US3.md`: cascade xoá, E7, E9) **không viết lại** — P8 chỉ viết phía "lịch" (mục 1.3 quy tắc sở hữu).
- **Đánh giá chất lượng nhận hiểu ngôn ngữ tự do (OQ1):** chỉ kiểm bằng **bộ câu mẫu cố định** (GA-01); câu lạ → ĐO & GHI.
- **Layout / màu / biểu tượng chi tiết** (Q-30): ĐO & GHI theo build thật (chip xanh / xám, nhãn xanh lá, thẻ cam G11 không Pass / Fail theo wireframe).
- **Tải nhiều lịch cùng giờ** (OQ2 — vd 08:00 sáng thứ Hai): chỉ ĐO & GHI **khi Dev cho tải**; không là tiêu chí Pass / Fail.
- **MOBILE_CHUNG (`qa-testcase-mobile`):** không nạp (danh sách cấm của phiên); mục chung (nền / foreground, xoay, cỡ chữ, dark mode, nâng cấp giữ dữ liệu, kill app) viết gọn inline ở P8 R8.
- **Web Gopany:** không có chức năng web trong US4.

### 1.3 Chia part cho qa-test-case-writer (Phase 3)

**Thực tế sau Phase 3 + sửa review 18/11: 486 case** = nhóm A 345 + nhóm B 141 (gồm 14 dòng charter X1–X10 / PS-01…PS-04 ở B8); kế hoạch ban đầu ước 380–460 (tiền lệ US3 367 case). **8 part, 8 writer** (mỗi part một file riêng, đã **gộp** vào `wiki/qa/test-cases/GONI-US4.md`). Hành vi hai nền tảng **giống nhau** ở phần lớn US4 → **một case chạy cả Android và iOS** (Note ghi "chạy 2 nền tảng"; Evidence ghi cả hai); **tách dòng theo nền tảng** chỉ khi thao tác / hành vi khác (quyền thông báo Android 13+ / ≤ 12 ↔ iOS, Back hệ thống Android ↔ vuốt cạnh iOS, bánh xe giờ / lịch ngày của máy, push màn khoá, VoiceOver ↔ TalkBack). Cột `Chờ` = số case ước lượng ở trạng thái `Chờ Q-nn` (không tính phủ); **`Blocked (Chờ Q-18)` lúc chạy KHÔNG tính vào cột Chờ** (Expected đã đủ).

**Bảng part (phạm vi sở hữu · dải ID · trần) — lưu ý: cột "Dải ID kế hoạch" và "Ước số case" là kế hoạch lúc lập plan, đánh theo ID của FILE PART = ID TRƯỚC GỘP; ID hiện hành trong file hợp nhất ở bảng "Sau gộp" bên dưới:**

| Part | Tên | Phạm vi AC / BR **sở hữu** (writer viết + tính phủ) | Ước ban đầu số case (≈ Chờ) | Dải ID part **trước gộp (kế hoạch)** | Trần |
|---|---|---|---|---|---|
| **P1** | Đặt lịch bằng lời G1 / G2 + thẻ quyền thông báo + giới hạn 5 lịch khi đặt | **AC1–AC9**; **BR1(a)**, BR2 (tên BE tự đặt, AC5), BR7 vế "≥ 5 phút" ở câu nói (AC4), **BR8** (đặt bằng lời khi đủ 5), BR9 vế câu G1, **BR13** (thẻ trong hội thoại AC6–AC8) | 50–60 (≈ 5) | **GNDL_001 – GNDL_070** | 65 |
| **P2** | Chip lịch + bảng Sửa lịch G3 + công tắc thông báo trong bảng | **AC10–AC22**; **BR14** (chip, ngày tương đối), **BR15** (sửa, hiệu lực lần chạy kế, kết quả cũ không đổi), BR2 (độ dài tên / nội dung AC14–AC15), BR12 + **BR13 (công tắc G3, AC19)**, AC16 / AC17 / AC18 phần **UI bảng** (xem quy tắc), AC20 (lưu → "lần tới" cập nhật), AC21 "Bỏ thay đổi?", AC22 lỗi lưu | 55–65 (≈ 6) | **GNDL_071 – GNDL_150** | 70 |
| **P3** | Kiểu lặp G7 + múi giờ + lần tới (biên ngày / tháng / giờ) | **AC23–AC28**; **BR5**, **BR6 (không AC)**, **BR7** (biên 4 / 5 / 6 phút; **vế hai lần chạy cách ≥ 1 giờ**), **BR18** (giá trị "lần tới" do BE tính, app không tự tính); **ca biên thời gian / múi giờ của AC16–AC18** (Trace chéo, không tính phủ thay P2) | 50–60 (≈ 4) | **GNDL_151 – GNDL_225** | 65 |
| **P4** | Menu "…": Chạy ngay / Tạm dừng / Chạy tiếp / Xoá lịch | **AC29–AC36**; **BR4** (chuyển Đang hoạt động ↔ Đã tạm dừng), **BR8** (Chạy tiếp khi đủ 5, AC33–AC34), **BR9** (Chạy ngay còn / hết hạn mức, AC30–AC31), **BR16 (thao tác xoá lịch**, AC35–AC36) | 45–55 (≈ 6) | **GNDL_226 – GNDL_290** | 60 |
| **P5** | Trang Lịch đã đặt G4 / G10 + mẫu gợi ý + "+ Lịch mới" + lịch tạo từ G4 | **AC37–AC42**; **BR1(b)**, **BR3** (BE tạo cuộc trò chuyện mang tên lịch), BR4 (tab), BR8 (AC42 "+ Lịch mới" khi đủ 5), BR18 (hiển thị dòng "lần tới" + sắp xếp), Đ-24 / Đ-26 phía US4 (GA-10, GA-11) | 40–50 (≈ 5) | **GNDL_291 – GNDL_350** | 55 |
| **P6** | Đến giờ: chạy lịch, kết quả vào chat, push, deep link, đang mở cuộc trò chuyện, lịch không lặp hoàn thành | **AC43–AC47**; BR3 (kết quả vào cuộc đã gắn), **BR9** (đến giờ tính 1 câu), **BR12** (push: điều kiện, tiêu đề, tóm tắt ≤ 100 ký tự, vế phủ định), **BR13** (quyền → không push), BR4 (AC47 hoàn thành; lịch lặp không tự hoàn thành), BR14 (chip "Sửa lịch" / "Tạm dừng lịch" trong kết quả) | 50–60 (≈ 4) | **GNDL_351 – GNDL_420** | 65 |
| **P7** | Ngoại lệ: hết hạn mức lúc đến giờ G11, chạy bù / bỏ qua, lịch tạm dừng G13, lỗi hệ thống, tự tạm dừng | **AC48–AC50**; **BR10**, **BR11 (không AC)**, **BR17 (không AC)**, BR9 (Chạy bù = 1 câu; chạy lỗi không tính), BR4 / BR14 (AC50 chip xám G13) | 45–55 (≈ 8) | **GNDL_421 – GNDL_485** | 60 |
| **P8** | Xuyên nhóm: bảo mật (GA-12), đếm hạn mức + không chạy trùng, cascade xoá với US3, đa thiết bị, E2E, regression, a11y, exploratory, perf-smoke | Không sở hữu AC; sở hữu **bất biến xuyên part** (quy tắc dưới), **R1–R8**, GA-17 a11y, charter X, PS | 45–55 + ~10 charter + 4 PS (≈ 4) | **GNDL_486 – GNDL_570** (charter / PS cuối dải: 551–570) | 75 |

**Part chịu flag / hard gate · dữ liệu · Q-GA liên quan:**

| Part | Flag / hard gate part chịu | Dữ liệu chính (mục 3.2) | Q / GA liên quan |
|---|---|---|---|
| **P1** | `data-integrity` (AC9: không tạo + không tính hạn mức — Đ-01), `flaky-risk` (nhận biết câu), quyền OS | T0, T1, T2, T3, T4, T8; bộ câu mẫu CAU-* | Q-01 → **GA-01**, Q-02 → **GA-02**, Q-04 → GA-04, Q-06 → GA-06 (AC4), Q-13 (+ Chờ), Q-27 (+ Chờ), Q-10 (thẻ ở đường G4 → P5) |
| **P2** | `regression-scope` (chip / bảng); hiển thị an toàn → P8 | T3, T5, T6, T8, T12 (đối chứng UTC+7) | Q-06 → GA-06 (AC16–18), Q-07 → **GA-07** (AC19), Q-13, Q-20 (AC21), Q-25 (BR14 / BR15 vs AC12), Q-31 (AC22), GA-16 |
| **P3** | `flaky-risk` (giờ thật, nửa đêm, biên tháng); `data-integrity` (lần tới đúng) | T5, T6, T12; DAY / MON / N-* | Q-06 → **GA-06**, Q-21 → **GA-14**, Q-20 (AC26), Q-18 (BR7 vế ≥ 1 giờ cần rút ngắn) |
| **P4** | **`data-integrity`** (Chạy ngay tính 1 câu, nhấp đúp, trạng thái, xoá); `security-test` (điểm giao → P8) | T1, T2, T3, T4, T5, T7 | Q-02 → GA-02, Q-14 (+ Chờ), Q-07 → GA-07 (mục "Thông báo"), Q-22, Q-08 → GA-08 (Chạy tiếp lịch không lặp đã qua giờ) |
| **P5** | `data-integrity` (đủ 5, cuộc BE tạo), `regression-scope` (menu US3) | T0, T3, T4, T5 | Q-19 (+ Chờ), Q-10 → **GA-10**, Q-11 → **GA-11**, Q-04 → GA-04, Q-22, Q-08 |
| **P6** | **`cross-service-e2e`** (lõi), **`data-integrity`**, **`security-test`** (điểm giao AC45 chưa đăng nhập), `flaky-risk` | T0 + T2, T7, T8, T12, T13; môi trường rút ngắn | Q-15 → **GA-13**, Q-07 → GA-07, Q-12 → **GA-12**, Q-23, Q-28 → GA-15 (nhóm đa máy → P8), Q-18 (`Blocked`) |
| **P7** | **`cross-service-e2e`**, **`data-integrity`** (không tính khi lỗi / bỏ qua; không chạy bù tự động), `flaky-risk` | T1, T2, T7, T11 | Q-05 → GA-05, Q-08 → **GA-08**, Q-24, Q-03 → **GA-03**, Q-16 (+ Chờ), Q-18 (`Blocked`), Q-17 |
| **P8** | **`security-test`** (lõi), **`data-integrity`** (bất biến), **`cross-service-e2e`**, `regression-scope`, `flaky-risk` | T9 + T10, T13, T2, T4; mọi T cho regression | Q-12 / Q-29 → **GA-12**, Q-02 / Q-15 → **GA-02 / GA-13**, Q-09 → **GA-09**, Q-28 → **GA-15**, GA-17, GA-18, Q-31 |

**Kế hoạch ban đầu (đã thay bằng số thực tế bên dưới):** ≈ 420 case (380–460), ≈ 42 `Chờ`, ≈ 60–70 case "đến giờ" `Blocked (Chờ Q-18)`.

**Sau gộp — ID hiện hành trong `wiki/qa/test-cases/GONI-US4.md` (đối chiếu `wiki/qa/test-cases/_parts-GONI-US4/ID-MAP.md`; ID part cũ chỉ có nghĩa trong file part, **không dùng** ID part cũ để trỏ case):**

Mã case `[GNDL_NNN]` 3 chữ số, đánh liên tục toàn file theo thứ tự mục A1…A8 rồi B1…B8; mục A của part Pn = **An**, mục B của part Pn = **Bn**. Part vào file hợp nhất 483 dòng (P1 60 · P2 68 · P3 64 · P4 54 · P5 50 · P6 55 · P7 57 · P8 75, gồm 3 case P8 Hồng duyệt thêm); sau review 18/11 thêm 3 case ⇒ **486**.

| Part | Mục nhóm A (QA tính phủ) → dải ID hiện hành | Mục nhóm B (QA bổ sung) → dải ID hiện hành | Số case (A + B) |
|---|---|---|---|
| **P1** | **A1** [GNDL_001]–[GNDL_041] + [GNDL_484] | **B1** [GNDL_343]–[GNDL_361] | 42 + 19 = 61 |
| **P2** | **A2** [GNDL_042]–[GNDL_097] | **B2** [GNDL_362]–[GNDL_373] | 56 + 12 = 68 |
| **P3** | **A3** [GNDL_098]–[GNDL_149] | **B3** [GNDL_374]–[GNDL_385] | 52 + 12 = 64 |
| **P4** | **A4** [GNDL_150]–[GNDL_190] + [GNDL_485] | **B4** [GNDL_386]–[GNDL_398] | 42 + 13 = 55 |
| **P5** | **A5** [GNDL_191]–[GNDL_225] + [GNDL_486] | **B5** [GNDL_399]–[GNDL_413] | 36 + 15 = 51 |
| **P6** | **A6** [GNDL_226]–[GNDL_266] | **B6** [GNDL_414]–[GNDL_427] | 41 + 14 = 55 |
| **P7** | **A7** [GNDL_267]–[GNDL_301] | **B7** [GNDL_428]–[GNDL_449] | 35 + 22 = 57 |
| **P8** | **A8** [GNDL_302]–[GNDL_342] | **B8** [GNDL_450]–[GNDL_483] (charter X1–X10 + PS-01…PS-04 cuối mục) | 41 + 34 = 75 |
| **Tổng** | **345** ([GNDL_001]–[GNDL_342] + [GNDL_484]–[GNDL_486]) | **141** ([GNDL_343]–[GNDL_483]) | **486** |

**Thống kê thực tế** (mục Thống kê của `GONI-US4.md`, đếm lại 18/11/2026) thay cho ước lượng ở trên:

- **486 case:** nhóm A 345 / nhóm B 141. AC 50 / 50 và BR 18 / 18 có ≥ 1 case nhóm A không Chờ toàn phần.
- **`Chờ`:** **29 case Chờ toàn phần** (kỳ vọng chính `Chờ Q-nn`, không tính phủ — nhóm A) + **25 case Chờ một phần** (phần kiểm được vẫn tính phủ) — thay "≈ 42 `Chờ`".
- **Nhắc Q-18** (cần môi trường rút ngắn chu kỳ / seed / kích push; chưa có → `Blocked (Chờ Q-18)` lúc chạy, không phải `Chờ`, không đổi Expected): **171 case** (nhóm A 114 + nhóm B 57) — thay "≈ 60–70".
- **Hard gate nhóm A** (Note ghi gate): `data-integrity` **78** · `security-test` **13** · `cross-service-e2e` **28** (nhóm B ghi nhận, không tính gate: 6 / 3 / 0).

**Quy tắc sở hữu để không trùng / sót giữa part** (BR / hành vi nằm ở nhiều part: **một part giữ — viết + tính phủ; part khác chỉ ghi Trace, không viết lại, không tham chiếu theo ID của part khác** vì ID chỉ ổn định sau gộp):

- **Mỗi AC thuộc đúng một part** (cột phạm vi: P1 9 + P2 13 + P3 6 + P4 8 + P5 6 + P6 5 + P7 3 = **50 ✓**). Ngoại lệ có kiểm soát duy nhất: **AC16–AC18** (xem dưới).
- **BR9 hạn mức (tính câu)** — đếm theo **đường kích hoạt**: **P1** giữ câu đặt bằng lời G1 (AC9 "không tính hạn mức" — Đ-01 / GA-02; AC2 / AC4 ĐO & GHI có tính không); **P4** giữ **Chạy ngay** (AC30 còn hạn mức = 1 câu; AC31 hết hạn mức = không chạy, không tính; nhấp đúp trên **một máy**); **P6** giữ **đến giờ đúng hẹn** (AC43 = 1 câu); **P7** giữ **Chạy bù ngay** (AC49 = 1 câu) và **chạy lỗi không tính / Chạy lại thành công = 1 câu** (BR11); **P8** giữ **bất biến xuyên đường** "một lần hẹn = một lần chạy = một câu" (retry 3 lần, 2 worker / nhanh nhấp, 2 máy cùng "Chạy ngay", kill app giữa lúc chạy, Chạy bù + lần kế sát nhau). Các part P1 / P4 / P6 / P7 chỉ so **% hạn mức trước / sau của đúng 1 lần thao tác**, không viết tổ hợp nhiều đường (đó là P8).
- **BR13 quyền thông báo** — **P1** giữ thẻ "Bật thông báo…" trong hội thoại (AC6–AC8: 3 trạng thái × Android 13+ / ≤ 12 / iOS, BR13 "tối đa 1 lần / lịch"); **P2** giữ **công tắc "Thông báo khi có kết quả" ở G3** (AC19: bật khi chưa quyền → xin quyền; từ chối → tắt + dòng hướng dẫn); **P6** giữ **push thật** (BR12 vế "chưa cấp quyền → không gửi, kết quả vẫn ở cuộc trò chuyện"); **P4** chỉ kiểm mục "Thông báo" ở menu "…" **có mặt** (hành vi `Chờ Q-07` / GA-07); **P5** thẻ quyền ở đường tạo từ G4 → ĐO & GHI (GA-10). Decision table **{quyền OS × công tắc lịch × công tắc toàn cục US3 × đang mở cuộc trò chuyện → có push không}** thuộc **P6** (GA-07 quy tắc AND).
- **BR16 xoá** — **P4** giữ **thao tác xoá lịch** (menu "…" → hộp thoại "Xoá lịch này?" → "Đã xoá lịch"; AC35–AC36); **P2** giữ **chip đã xoá** (AC11: gạch ngang, "Lịch đã xoá", không bấm); **P8** giữ **cascade với US3** (xoá cuộc trò chuyện / xoá toàn bộ lịch sử → lịch gắn biến mất khỏi G4 ở **mọi tab**, ngừng chạy; lịch đang chạy lúc xoá; push đã gửi trước khi xoá — GA-09). P8 **chỉ viết phía lịch**, không lặp case phía US3 (hộp thoại AC32 / AC33 US3, màn trống).
- **AC16–AC18 ngày giờ** — **P2 giữ AC (tính phủ)**: ô Ngày → lịch của máy không chọn ngày đã qua (AC16), ô Giờ → bánh xe bước 5 phút 24 giờ (AC17), ngày + giờ dưới 5 phút → dòng lỗi + nút tích mờ (AC18) — **một ca đại diện mỗi AC trên máy UTC+7**; **P3 giữ biên thời gian / múi giờ**: 4 / 5 / 6 phút, hôm nay / ngày mai, nửa đêm, giờ 23:55 / 00:00, **máy UTC+9 / UTC−5 (T12)** so với giờ chạy thực, BR6 — Trace "AC16–AC18 (biên)", **không tính phủ thay P2**. P2 **không** viết múi giờ khác / biên 4–5–6 phút; P3 **không** viết lại UI bảng.
- **BR18 lần tới** — **P3 giữ giá trị** (BE tính theo kiểu lặp + giờ; đổi giờ máy / múi giờ → không đổi; tháng thiếu ngày, năm nhuận, T6); **P2 / P4 / P5** chỉ assert "lần tới **cập nhật / không còn tự tính ở app**" như hiển thị (AC20, AC33, AC37), **không assert giá trị biên**.
- **BR12 push** — **P6 giữ** điều kiện gửi, tiêu đề "Kết quả theo lịch đã sẵn sàng", tóm tắt ≤ 100 ký tự + "Chạm để xem." (99 / 100 / 101), AC44 ≤ 1 phút, AC46 không push khi đang mở; **P7 giữ chữ push của AC48** ("chưa chạy được vì hết hạn mức") **và push BR17** (nguyên văn); **P2** chỉ công tắc. Quan hệ công tắc cấp lịch ↔ US3 BR13 (Đ-25) → decision table ở P6, P7 chỉ ghi "xem decision table" trong Note.
- **BR7** — **P1** câu nói giờ đã qua / < 5 phút (AC4: không tạo + câu trả lời nguyên văn); **P2** dòng lỗi bảng (AC18); **P3** biên + vế **hai lần chạy cách ≥ 1 giờ** (chỉ kiểm bằng Chạy ngay / Chạy bù sát giờ hẹn hoặc môi trường rút ngắn — Đ-04, Q-18).
- **BR8 giới hạn 5** — mỗi AC ở part của nó (P1 AC9, P4 AC33–AC34, P5 AC42); **P8 giữ bất biến "không vượt 5" khi race 2 máy** + BE enforce (GA-04, GA-15). Dữ liệu T3 / T4 dùng chung, mỗi part tự seed lại.
- **BR3 gắn cuộc trò chuyện** — **P1** lịch tạo trong hội thoại gắn cuộc đang mở; **P5** lịch tạo từ G4 → BE tạo cuộc trò chuyện mang tên lịch (thời điểm xuất hiện ở menu US3, đồng bộ tên — ĐO & GHI, GA-10); **P6** kết quả vào cuộc đã gắn + cuộc lên đầu danh sách (AC43; US3 BR2).
- **BR4 trạng thái** — chuyển do thao tác (Tạm dừng / Chạy tiếp) **P4**; hiển thị theo tab **P5**; hoàn thành sau chạy **P6** (AC47); lịch tạm dừng khi đến giờ **P7** (AC50). **Lịch lỡ giờ (Đ-03 / GA-08)** → ĐO & GHI ở P7 (không assert trạng thái / tab / lần tới), P4 / P5 chỉ trace.
- **BR14 chip** — **P2** chip trong hội thoại (AC10–AC12, ngày tương đối; assert ví dụ nguyên văn BR14); **P6** chip trong kết quả sau chạy; **P7** chip xám G13 (AC50).
- **BR15 sửa lịch** — **P2 giữ** (hiệu lực từ lần chạy kế; **kết quả cũ không đổi** vs AC12 "mọi chip cập nhật" — Đ-11 → ĐO & GHI + finding); sửa đúng lúc đến giờ → exploratory **P8**.
- **Giao với US3 (Đ-26):** "Lịch đã đặt của cuộc trò chuyện này" (US3 AC40) **thuộc US3** (đã có case); **P5 chỉ ĐO & GHI phía G4** (trang có nhận chế độ đã lọc, "+ Lịch mới" khi đang lọc gắn cuộc nào — GA-11) 2–3 case, không lặp case US3.
- **Deep link / push (AC45)** — **P6** giữ chức năng: mở đúng cuộc trò chuyện + cuộn tới kết quả; app tắt hẳn / nền / foreground; **chưa đăng nhập → đăng nhập xong mới vào**. **P8 giữ phần bảo mật** (tài khoản khác đang đăng nhập; cuộc / lịch đã xoá sau khi push gửi; push sau đăng xuất; tóm tắt trên màn khoá — GA-12). P6 ghi Note "bảo mật xem P8".
- **Hiển thị an toàn (GA-12 (4))** — **P8 duy nhất** (chip, G4, bảng sửa, thẻ, tóm tắt push × tên / nội dung chứa ký tự đặc biệt, thẻ markup — **mô tả bằng lời**). P2 chỉ biên độ dài; P5 / P6 không lặp.
- **Đa thiết bị (GA-15)** — **P8 duy nhất** (push tới máy nào, tạo lịch thứ 5 / 6 song song, sửa chéo, xoá chéo, "đang mở" ở máy B — Q-23, Q-28). Nếu INTAKE-US3 Q-46 (phiên đơn) → nhóm `Blocked`.
- **E2E / regression / a11y / exploratory / perf-smoke** — **P8**; part khác chỉ ghi Note điểm giao nếu có. **E2E lõi AC43–AC49** vẫn do P6 / P7 viết ở dạng AC (đủ chuỗi); P8 viết **E2E xuyên cascade / xuyên tài khoản / xuyên máy** và **ca gộp đủ chuỗi cho gate `cross-service-e2e`** (1 ca đại diện, tham chiếu theo AC / BR, không theo ID).

**Quy ước Q tạm cho part (writer áp):**
- *(Đã thực hiện ở Phase 3; Q / GA mới đã đánh số chính thức Q-33…Q-61, GA-19…GA-32 — mục 0, 1.4, 5.2.)* Dùng **Q-01…Q-32 đã có trong INTAKE §8**, không đánh lại số, không hỏi lại. Case tính phủ nhờ GA: cột Note ghi `GA-nn: <điều kiện một dòng>`. Case `Chờ`: Expected `Chờ Q-nn` + giả định tạm nếu có.
- **Q mới do writer đề xuất** ghi `Q-P<n>-nn` (vd `Q-P6-01`) ở cuối file part, mỗi Q nêu: trích dòng spec, hỏi gì, ảnh hưởng case nào, **QA tạm**, mức chặn (CHẶN NHÓM / MỘT PHẦN / KHÔNG CHẶN). **GA mới** ghi `GA-P<n>-nn`, cần parent (và Hồng) duyệt trước khi tính phủ. Parent gộp part xong mới đánh số chính thức (Q-33+, GA-19+) và lập `ID-MAP.md` (như US3).
- `ĐO & GHI` = quan sát và ghi, không Pass / Fail. Mỗi case dùng dữ liệu **tiêu hao** (chạy lịch / hết hạn mức / xoá) ghi rõ "dùng 1 lần" ở cột Data + giờ đặt máy ở Precondition (mục 3.2).
- Mỗi part file đầu có khối thiết bị inline `model – OS – App v__` (không nạp `qa-testcase-mobile`); cấm viết payload XSS / injection nguyên dạng — mô tả bằng lời (vd "tên lịch chứa dấu nhỏ hơn / lớn hơn bao quanh chữ như thẻ markup").
- **Dải ID là kế hoạch lúc viết plan**: gán số tuần tự từ đầu dải, chừa trống phần dư; **sau gộp** parent đánh liên tục toàn file `wiki/qa/test-cases/GONI-US4.md` + `ID-MAP.md` (tiền lệ US3). Part vượt trần → **báo parent trước khi tách**, không tự đổi dải ID.
- Thứ tự viết gợi ý: **P1…P7 song song được**; **P8 viết cùng hoặc sau** (tham chiếu theo AC / BR). Đường dẫn file part: do parent chốt (gợi ý `wiki/qa/test-cases/_parts-GONI-US4/GONI-US4_P<n>.md`, file gộp `wiki/qa/test-cases/GONI-US4.md`).
- **Phân nhóm** (tiền lệ US3): **A** = có chữ / số liệu trong spec (tính phủ, tính vào hard gate), **B** = QA bổ sung (ĐO & GHI, không tính phủ). Bất biến GA-02 / GA-09 / GA-12 / GA-13 + vế BR có chữ (BR6, BR11, BR17, push BR12, thẻ BR13) → **nhóm A**.

### 1.4 Giả định minh bạch GA-01…GA-32 (Hồng duyệt 17/11/2026 — áp có điều kiện)

GA-01…GA-18: câu chữ đầy đủ ở INTAKE §9 (Hồng duyệt trước Phase 3). **GA-19…GA-32** do writer đề xuất ở bước viết part (mã tạm `GA-P<n>-nn`), **Hồng duyệt 17/11/2026 khi gộp** → đánh số chính thức, bảng riêng ngay dưới bảng GA-01…GA-18. Bảng nêu **điều kiện áp** và nhóm ảnh hưởng nếu BA / Dev trả lời khác. **Case dùng GA ghi điều kiện ở cột Note**; danh sách case áp từng GA ở bảng "Giả định minh bạch GA-01…GA-32" của `wiki/qa/test-cases/GONI-US4.md`.

| GA | Từ Q | Giả định (rút gọn) | Điều kiện áp / nếu BA-Dev trả lời khác | Part |
|---|---|---|---|---|
| **GA-01** | Q-01 / OQ1 | BE **nhận biết được** yêu cầu đặt lịch bằng lời như AC1–AC9; kiểm bằng **bộ câu mẫu cố định**, không đánh giá ngôn ngữ tự do (câu lạ ĐO & GHI) | OQ1 chưa trả lời. BE chốt **chưa làm** → AC1–AC9 → **NA (không Fail)**; AC6–AC8 chỉ kiểm qua đường G4 nếu Q-10 cho; AC41 là đường tạo duy nhất | P1 (+ P8 R1) |
| **GA-02** | Q-02 / OQ3 | Lịch chạy **chế độ Tức thì**, hạn mức **chung khung chat**; mỗi lần chạy **thành công** = **1 câu**, lỗi = 0, "Chạy lại" thành công = 1; câu G1 tính 1 câu (BR9) **trừ nhánh AC9 — theo chữ AC9 "không tính"**; AC2 / AC4: ĐO & GHI có tính không; lần chạy đầu khi chưa có khung → mở khung mới (ĐO & GHI). **Bất biến: không bao giờ 2 câu cho 1 lần chạy (Critical data-integrity)** | OQ3 + Q-02; Hường chốt khác → đổi Expected AC9 / AC30 / AC43 / AC49 | P1, P4, P6, P7, P8 |
| **GA-03** | Q-03 / OQ4 | **BR17 trong phạm vi bản đầu theo nguyên văn**: "5 lần liên tiếp" = 5 lần chạy theo lịch (không tính Chạy ngay / Chạy bù) kể từ lần cuối người dùng mở cuộc trò chuyện của lịch; "mở kết quả" = vào cuộc của lịch bằng bất kỳ đường nào; push nguyên văn BR17; Chạy tiếp reset bộ đếm (ĐO & GHI) | OQ4 chưa chốt. Hường **bỏ BR17** → case BR17 **NA (không Fail)**; định nghĩa khác → đổi Expected | P7 |
| **GA-04** | Q-04 / OQ5 | Số lịch tối đa **5 cho mọi tài khoản** (T1 và T2 cùng 5); BE enforce; lịch lỡ giờ ĐO & GHI có tính slot | OQ5. Chưa xác thực ít hơn → đổi AC9 / AC34 / AC42 cho nhóm T1 (số **đọc từ môi trường**, không cứng) | P1, P4, P5, P8 |
| **GA-05** | Q-05 / OQ6 | Lịch **dùng chung hạn mức chat**; không hạn mức riêng; E10 (US3) không thêm thanh; rủi ro T1 (3 câu) bị lịch chiếm hết ghi nhận, không Fail; G11 **không** có nút "Xác thực số điện thoại" (theo chữ AC48) — ĐO & GHI | OQ6. Hạn mức riêng → viết lại case hạn mức (AC30 / AC31 / AC43 / AC48 / AC49 + E10 US3) | P4, P6, P7 |
| **GA-06** | Q-06 | **Mọi giờ của lịch (nhập, hiển thị, "lần tới", so sánh "đã qua" / "5 phút") theo UTC+7** (BR6); bánh xe giờ / lịch ngày của máy chỉ là bộ chọn. **Bất biến: giờ chạy thực không đổi khi đổi múi giờ / giờ máy**; "lần tới" không đổi theo giờ máy. Máy UTC+7 (đối chiếu) assert đầy đủ; máy múi giờ khác: hiển thị lệch → ĐO & GHI + finding | Q-06. BA chốt hiển thị theo giờ máy → đổi Expected AC16–AC18, AC37, AC48, chip | P1 (AC4), P2, P3 |
| **GA-07** | Q-07 | Push kết quả gửi khi **công tắc lịch bật AND công tắc toàn cục "Kết quả của lịch đã đặt" (US3 BR13) bật AND quyền OS** (AND — bảo thủ); mặc định công tắc lịch **bật**; mục "Thông báo" ở menu "…": chỉ assert **có mặt**, hành vi ĐO & GHI / `Chờ Q-07`; push AC48 / BR17: assert gửi khi quyền OS có, công tắc áp dụng ĐO & GHI | Q-07. BA chốt OR / một công tắc → đổi Expected AC44 + case US3 BR13 liên quan | P2, P4, P6, P7 |
| **GA-08** | Q-08 | **Không assert trạng thái / tab / lần tới / slot của lịch sau khi lỡ giờ** (hết hạn mức, tạm dừng qua giờ, lỗi) — ĐO & GHI. Assert bất biến: **không tự chạy bù** (BR10); thẻ G11 đủ 2 nút; "Bỏ qua lần này" → dòng "Đã bỏ qua lần chạy T2 08:00"; "Chạy bù ngay" còn hạn mức → chạy như AC43 + 1 câu | Q-08. BA chốt → thêm Expected trạng thái | P4, P5, P7 |
| **GA-09** | Q-09 (điều chỉnh GA-04 US3) | Xoá cuộc trò chuyện / xoá toàn bộ → **xoá mọi lịch gắn, mọi trạng thái** (BR16 + US3 BR7 / BR8, phương án 1); cảnh báo AC32 US3 khi có ≥ 1 lịch Đang hoạt động hoặc Đã tạm dừng; lịch Đã hoàn thành ĐO & GHI; lịch đang chạy lúc xoá: không crash, không tạo lại cuộc, không tính hạn mức sau khi cuộc đã xoá (ĐO & GHI nếu tính) | OQ2 US3 chưa chốt. Phương án 2 (giữ lịch) → đổi AC32 / AC33 / AC40 / AC43 (US3) + BR16 (US4) | P8 (+ P4 điểm giao) |
| **GA-10** | Q-10 | Lịch tạo từ G4 → **BE tạo cuộc trò chuyện mang tên lịch**, lịch gắn đúng 1 cuộc, kết quả vào đó (BR3); thời điểm cuộc xuất hiện ở menu US3 + thẻ quyền ở đường này **ĐO & GHI**; sau "lưu": assert "bảng đóng + trang G4 cập nhật" (như AC20), thông báo nổi ĐO & GHI | Q-10 | P5 |
| **GA-11** | Q-11 | "Lịch đã đặt của cuộc trò chuyện này" (US3 AC40): assert **trang chỉ chứa lịch gắn cuộc đó**; "cuộc có lịch" = ≥ 1 lịch ở bất kỳ tab; cách hiện bộ lọc / Back ĐO & GHI | Q-11; điều chỉnh INTAKE-US3 Q-43 / GA-13 | P5 (ĐO & GHI) |
| **GA-12** | Q-12, Q-29 | **Bất biến bảo mật** (5 điểm mục 1.1); cuộc / lịch đã xoá khi bấm push: không crash, không lộ; chữ thông báo `Chờ Q-12` / ĐO & GHI; tóm tắt trên màn khoá — finding mức Cao nếu không có cách ẩn | **Không cần BA**; vi phạm (1)–(4) = Critical bảo mật | P8 (+ P6 điểm giao) |
| **GA-13** | Q-15 / OQ2 | BE **chạy nền được** khi không mở app; dung sai giờ chạy **ĐO & GHI**; assert AC44 ≤ 1 phút sau khi có kết quả (nguyên văn); **bất biến: mỗi giờ hẹn = đúng 1 lần chạy, 1 kết quả, 1 câu** (trùng = Critical data-integrity); tải nhiều lịch cùng giờ chỉ ĐO & GHI khi Dev cho tải | OQ2 chưa trả lời | P6, P8 |
| **GA-14** | Q-21 | Lần chạy đầu = lần khớp đầu tiên ≥ Ngày bắt đầu + Giờ và ≥ hiện tại + 5 phút; Hằng tuần mặc định thứ của Ngày bắt đầu; ca **mơ hồ** (Ngày bắt đầu không thuộc thứ chọn; ngày 31 sau tháng 30 ngày; 29/02) → ĐO & GHI ghi cả hai cách đọc, chỉ Pass / Fail ca không mơ hồ | Q-21 | P3 |
| **GA-15** | Q-28 | Đa thiết bị theo **GA-01 của US3** (BE là nguồn sự thật, máy khác thấy khi mở lại màn); bất biến: không crash, **không vượt 5 lịch**, không chạy trùng, không mất lịch khi sửa chéo; push tới máy nào ĐO & GHI | Nếu INTAKE-US3 Q-46 (phiên đơn) → nhóm `Blocked` | P8 |
| **GA-16** | Q-30, Q-27, Q-19 | Chữ UI **nguyên văn trong "…" của AC / bảng §5**; bố cục / màu / biểu tượng **không** assert; AC2 thẻ lựa chọn + mẫu gợi ý chỉ kiểm chữ + số lượng, bên trong `Chờ Q-27` / `Chờ Q-19`; bảng "Lịch mới" kiểm theo AC41 "cùng dạng G3" | Có Figma / tài liệu → bổ sung assert | P1, P2, P5 (mọi part có màn) |
| **GA-17** | Q-32 | a11y: VoiceOver / TalkBack đọc được chip (kèm trạng thái), bảng sửa, công tắc (kèm trạng thái), 7 nút thứ (kèm "đã chọn"), thẻ G11 / G12 (kèm nút), hộp thoại. Vi phạm = finding **Usability**, **không chặn sign-off** tới khi Q-32 chốt | Q-32 chốt → nâng mức | P8 (không tính AC) |
| **GA-18** | Q-18 | Regression **manual** trên thiết bị thật; đánh dấu `Automation candidate` (kiểu lặp, biên tên / nội dung, 4 / 5 / 6 lịch, ngày tương đối); hiệu năng **ĐO & GHI** (trừ AC44 ≤ 1 phút); mọi case "đến giờ" dùng cơ chế rút ngắn Dev cấp, chưa có → `Blocked (Chờ Q-18)`, **không đổi Expected** | Có Appium / Maestro / Detox mới xét automation | P8, mục 3.4 |

**GA-19…GA-32 (phát sinh ở bước viết part; Hồng duyệt 17/11/2026 khi gộp — tính phủ có điều kiện, điều kiện ở Note case; "Part" = part phát sinh / nhóm case ảnh hưởng):**

| GA | Từ Q | Giả định (rút gọn) | Điều kiện áp / nếu BA-Dev trả lời khác | Part |
|---|---|---|---|---|
| **GA-19** | Q-13(c) | Android ≤ 12 **mặc định bật** thông báo; "máy chưa cấp quyền" = người dùng đã tắt thông báo của app trong Cài đặt máy → thẻ AC6 hiện; thông báo đang bật → không thẻ (AC8) | BA chốt Android ≤ 12 luôn coi là đã cấp → case liên quan đổi / NA | P1 |
| **GA-20** | Q-02 | "Tính 1 câu hạn mức" đo bằng **chênh lệch thanh hạn mức US7 trước / sau** (T1: 1/3 khung); không assert con số % | Dev cho xem số câu thực ở BE → đối chiếu trực tiếp | P1 |
| **GA-21** | Q-20 | Hộp thoại "Bỏ thay đổi?": "Tiếp tục sửa" = đóng hộp thoại, ở lại bảng với giá trị đang sửa; "Bỏ" = đóng bảng, không lưu, lịch giữ giá trị đã lưu (suy từ chữ nút) | BA / Design chốt khác → đổi Expected 2 case | P2 |
| **GA-22** | Q-42 | Biên "5 phút" kiểm bằng **nấc giờ**: nấc cách 3 phút 01 giây – 4 phút (GIO-4) = dưới 5 phút → lỗi; 6 phút 01 giây – 7 phút (GIO-6) = hợp lệ; đúng 5 phút 00 giây không assert | BA / FE chốt ngưỡng khác (làm tròn phút) → đổi Expected 2 case | P3 |
| **GA-23** | Q-14(c) | **Nhấp đúp "Chạy ngay"** trên một máy = 1 lần chạy: chỉ 1 kết quả, đúng 1 câu (suy từ GA-02) | BA / Dev chốt nhấp đúp = 2 lần hợp lệ → Expected 2 kết quả / 2 câu | P4 |
| **GA-24** | Q-14 | Mục "Mở cuộc trò chuyện" chỉ mở cuộc đã gắn với lịch (BR3): không tính hạn mức, không đổi lịch; chỉ "Chạy ngay" tính hạn mức | BA chốt khác → đổi Expected 2 case | P4 |
| **GA-25** | Q-47 | Tab "Đã tạm dừng" trống hiện đúng câu **"Chưa có lịch nào đã tạm dừng"** (theo mẫu 2 tab còn lại) | BA đổi câu → đổi Expected | P5 |
| **GA-26** | Q-48 | "Tạm dừng từ [ngày]" = ngày bấm Tạm dừng (hoặc ngày tự tạm dừng BR17); "Đã chạy [ngày giờ]" = thời điểm lần chạy; "sắp mới trước" theo chính mốc đó; định dạng không assert | BA chốt mốc khác → đổi Expected thứ tự | P5 |
| **GA-27** | Q-13, BR12 | **Không gửi bù push** khi quyền được bật sau: lần chạy trước khi cấp quyền không có push; sau khi cấp chỉ push cho lần chạy sau | BA / BE chốt gửi bù → đổi Expected bước 5 | P6 |
| **GA-28** | Q-52 | **"Chạm để xem." không tính** vào giới hạn 100 ký tự của tóm tắt push | BA chốt 100 gồm cả "Chạm để xem." → đổi Expected 3 case | P6 |
| **GA-29** | Q-57 | "Thử lại tối đa 3 lần" = tối đa **3 lần thử lại sau lần chạy đầu lỗi** (tổng tối đa 4 lần gọi), trong 15 phút từ giờ hẹn; kiểm bằng log BE (Q-18 #3) | BA / BE chốt tổng 3 lần gọi → đổi Expected biên | P7 |
| **GA-30** | Q-55 | Nhãn thời gian trong thẻ G11 ("T2 08:00") **dùng cùng quy tắc chip BR14**, bằng nhãn chip của cùng lần chạy | BA chốt định dạng khác → đổi Expected phần "Lịch … chưa chạy được" | P7 |
| **GA-31** | Q-61 | Mở rộng GA-12 (2): người mở **link chia sẻ** (không đăng nhập) không sửa / tạm dừng / chạy ngay / xoá được lịch của chủ cuộc, không tiêu hao hạn mức của chủ; thao tác được = Critical | Hàng F không hiện chip lịch trong link → case NA, không Fail | P8 |
| **GA-32** | Q-59 | Cách đo bất biến: **Δ = số kết quả thành công × 1 câu** đo bằng thanh % với hạn mức nhỏ của Dev, bổ sung số câu Dev đọc khi thanh làm tròn; chạy lỗi = 0; một giờ hẹn ≤ 1 kết quả (dạng đo được của GA-02 / GA-13) | Dev không cho đọc số câu → chỉ kiểm mức "số kết quả" + thanh %, ghi "chưa kiểm tầng BE" | P8 |

**Phần `Chờ` (GA không suy ra được), ước số:** Q-13 (quyền OS: bấm "Bật" khi OS không hỏi lại, Android ≤ 12, đã từ chối × lịch kế tiếp) ≈ 8 · Q-14 (màn hết hạn mức từ G4, bảng đang sửa + "Chạy ngay", "Chạy ngay" lịch tạm dừng / hoàn thành, "Mở cuộc trò chuyện" lịch chưa chạy) ≈ 6 · Q-16 (BR11 khoảng cách retry, chữ thẻ lỗi, push khi lỗi) ≈ 6 · Q-31 (câu thông báo lỗi ngoài AC22) ≈ 5 · Q-07 (hành vi mục "Thông báo", loại push) ≈ 4 · Q-19 (nội dung 4 mẫu, mặc định "Lịch mới") ≈ 3 · Q-27 (thẻ lựa chọn giờ US1) ≈ 3 · Q-10 (thẻ quyền / màn sau lưu ở đường G4) ≈ 3 · Q-12 (chữ thông báo khi cuộc / lịch đã xoá) ≈ 3 · Q-24 (HH:MM, "5 giờ" động) ≈ 1. **ĐO & GHI** (không tính Chờ): múi giờ máy khác (GA-06), lịch lỡ (GA-08), biên mơ hồ kiểu lặp (GA-14), dung sai giờ chạy (GA-13), Q-20, Q-22, Q-23, Q-25, Q-26, hiệu năng, bố cục / màu.

### 1.5 Kỹ thuật thiết kế theo part (hướng dẫn writer — không phải test case)

- **P1:** **bộ câu mẫu cố định** (đủ việc + giờ + lặp / thiếu giờ / không nói lặp / giờ đã qua / dưới 5 phút / câu thường không phải đặt lịch — R1) trên T0 / T3 / T4; decision table {đủ việc · có giờ · giờ hợp lệ · đủ 5 lịch · quyền OS → kết quả: tạo lịch + chip + thẻ quyền / hỏi lại giờ / báo giờ khác / thẻ G12}; biên **4 / 5 / 6 lịch**; AC5 tên ≤ 60; AC1 câu xác nhận nguyên văn (định dạng giờ "8:00" vs "08:00" → ĐO & GHI, Đ-17); thẻ quyền × Android 13+ / ≤ 12 / iOS × đã cấp / chưa cấp / đã từ chối; thẻ "tối đa 1 lần / lịch"; so **% hạn mức trước / sau** (câu G1, AC2, AC4, AC9 — GA-02).
- **P2:** chip (hoạt động xanh bấm được, tạm dừng xám bấm được, đã xoá gạch ngang không bấm) × ví dụ ngày tương đối nguyên văn BR14; bảng G3: trượt từ dưới, điền sẵn, nút tích mờ khi chưa đổi; **biên tên 0 / 1 / 59 / 60 / 61**, **nội dung 0 / 1 / 999 / 1.000 / 1.001** (GA-11 style: ký tự người dùng thấy), chỉ khoảng trắng, xuống dòng; 2 câu lỗi; "Bỏ thay đổi?" ("Tiếp tục sửa" / "Bỏ") × X / Back / chạm ngoài (ĐO & GHI OQ8); lưu → "Đã lưu lịch" + chip + trang cập nhật; lỗi lưu giữ giá trị; **sửa rồi so kết quả cũ** (BR15 vs AC12); công tắc G3 × quyền × từ chối.
- **P3:** 6 kiểu lặp (dấu tích, tóm tắt "Hằng tuần · T2, T5"); Hằng tuần 7 nút ≥ 1 thứ; **Hằng tháng 28 / 29 / 30 / 31 + năm nhuận + ghi chú AC25**; Tuỳ chỉnh N **0 / 1 / 30 / 31** × ngày / tuần (OQ8 ĐO & GHI); "Không lặp lại" → nhãn "Ngày"; pairwise {kiểu lặp × ngày bắt đầu × giờ}; **máy UTC+7 / UTC+9 / UTC−5 × gần nửa đêm hai múi giờ** (máy còn "hôm qua", VN đã "hôm nay"); biên giờ 23:55 / 00:00; 4 / 5 / 6 phút; BR18 đổi giờ máy → "lần tới" không đổi. Ca "đến giờ" của vế BR7 ≥ 1 giờ → `Blocked (Chờ Q-18)`.
- **P4:** menu 5 mục + ghi chú × **tab / trạng thái lịch** (Đang hoạt động / Đã tạm dừng / Đã hoàn thành — Đ-14, ĐO & GHI phần ngoài AC); state-transition {Đang hoạt động ⇄ Đã tạm dừng → Xoá}; Chạy ngay còn / hết hạn mức (T1 / T2 / T7), **nhấp đúp trên 1 máy**, "đóng bảng, mở cuộc trò chuyện, lịch không đổi"; Chạy tiếp khi **< 5 / = 5**; hộp thoại "Xoá lịch này?" × Huỷ / Xoá; sau xoá chip theo AC11.
- **P5:** 3 tab + mặc định + sắp xếp (hoạt động theo lần tới gần nhất; tạm dừng / hoàn thành mới trước); dòng "lần tới", "Tạm dừng từ [ngày]", "Đã chạy [ngày giờ]"; tab trống + câu + Mẫu gợi ý (T0); "có đúng 4 mẫu + điền sẵn 4 trường" (nội dung `Chờ Q-19`); "+ Lịch mới" khi **4 / 5 lịch**; lưu từ "Lịch mới" → BE tạo cuộc trò chuyện mang tên lịch (menu US3 ĐO & GHI); bấm dòng ở tab hoàn thành (Q-22 ĐO & GHI).
- **P6:** *(cần môi trường rút ngắn)* đến giờ còn hạn mức: chip + trả lời + chip "Sửa lịch" / "Tạm dừng lịch" + **+1 câu** + cuộc lên đầu danh sách (US3 BR2); push **tiêu đề / tóm tắt 99 / 100 / 101 ký tự / "Chạm để xem."** / ≤ 1 phút; **decision table** quyền × công tắc lịch × công tắc US3 × đang mở (AC46); bấm push: app tắt / nền / foreground, cuộn tới kết quả, chưa đăng nhập; lịch không lặp → tab Đã hoàn thành, lịch lặp không tự hoàn thành; dung sai giờ ĐO & GHI.
- **P7:** *(cần môi trường + fault-injection)* hết hạn mức đúng lúc đến giờ (T7): chip + thẻ G11 + 2 nút + push, **không tự bù**, lần kế của lịch lặp không bị ảnh hưởng; "Chạy bù ngay" (còn hạn mức, +1 câu) / "Bỏ qua lần này" (dòng nguyên văn); lịch tạm dừng khi đến giờ → không chạy, G13 chip xám + "Chạy tiếp lịch"; **BR11**: lỗi BE → thử lại tối đa 3 lần / 15 phút → thẻ lỗi + "Chạy lại", **không tính hạn mức**, "Chạy lại" thành công = 1 câu; **BR17**: **4 vs 5 lần** không mở kết quả (T11), mở xen kẽ → về 0, push nguyên văn, Chạy ngay / Chạy bù không tính (GA-03).
- **P8:** (a) **Security GA-12** ma trận bề mặt × tài khoản (T9): push / deep link khi đang đăng nhập B; cuộc / lịch đã xoá sau khi push gửi; app tắt / chưa đăng nhập đăng nhập sai tài khoản; đăng xuất A → không push A (kiểm bằng Dev kích push thử); tóm tắt trên màn khoá (hiện / ẩn); **hiển thị an toàn** tên lịch / nội dung / tóm tắt; thao tác lịch theo id người khác — API chỉ khi Dev cấp contract (`Blocked` nếu chưa, không bịa endpoint); (b) **Bất biến hạn mức GA-02 / GA-13**: 1 lần hẹn = 1 lần chạy = 1 câu qua retry / 2 máy bấm "Chạy ngay" / kill app / Chạy bù sát lần kế; (c) **Cascade US3 (GA-09)** phía lịch (T10); (d) **Đa thiết bị GA-15**; (e) **E2E gộp đủ chuỗi** (gate `cross-service-e2e`); (f) **Hồi quy R1–R8** (INTAKE §7); (g) **a11y** GA-17; (h) **Exploratory** charter (mục 2); (i) **PS-01…PS-04** ĐO & GHI.

## 2. Test types áp dụng

Intake: `lane = high-risk`; flags `data-integrity` (**hard gate**), `security-test` (**hard gate**), `cross-service-e2e` (**hard gate — mới so với US3**), `regression-scope`, `flaky-risk`. `testDepth` = Happy + Edge + Error đủ BR1…BR18 + AC1…AC50 + vế không AC × 2 nền tảng + thời gian + hạn mức + push / deep link × 3 trạng thái quyền + security black-box + data-integrity + đa thiết bị + exploratory + a11y + regression (INTAKE §3).

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | Mỗi AC ≥ 1 case **không Chờ toàn phần**, chạy **cả Android và iOS**; AC1–AC50 ở P1–P7; case dùng GA ghi điều kiện ở Note; BR6 / BR11 / BR17 Trace theo BR |
| System / E2E | ✅ | **System:** state-transition vòng đời lịch (P4 / P5 / P7), decision table đặt lịch (P1) và push (P6), biên tên / nội dung / giờ / tháng / N / số lịch / tóm tắt / số lần không xem (P1–P3, P6, P7), pairwise kiểu lặp (P3). **E2E** (`cross-service-e2e`, hard gate): đặt lịch rút ngắn chu kỳ → đến giờ → kết quả vào chat + % hạn mức +1 + push + bấm push mở đúng đích (P6); hết hạn mức → G11 + push (P7); lỗi BE → retry → thẻ lỗi (P7); xoá cuộc trò chuyện → lịch biến mất, không chạy nữa (P8). Thiết bị thật; **không** Playwright (app native) |
| Security (black-box) | ✅ | **Hard gate** `security-test`: P8 ma trận GA-12 (tài khoản A / B, deep link, push sau đăng xuất, màn khoá, hiển thị an toàn, API theo id nếu có contract) |
| Data-integrity | ✅ | **Hard gate** `data-integrity`: bất biến hạn mức (GA-02 / GA-13), không vượt 5 lịch (GA-04), cascade xoá (GA-09); P4 / P6 / P7 / P8; fault-injection + xem BE cần Dev |
| Regression | ✅ | `regression-scope`: R1–R8 ở P8 (US1 hỏi đáp, hạn mức US7, menu / xoá US3, push Firebase hiện có, đăng nhập); R1 / R2 / R3 / R5 chạy lại sau **mỗi** lần Dev sửa; manual (GA-18) |
| Exploratory | ✅ | high-risk + `flaky-risk`. Charter: **X1** đổi giờ máy / múi giờ giữa lúc đang đặt lịch; **X2** sửa lịch đúng lúc đến giờ / đang chạy; **X3** "Chạy ngay" nhấp đúp / 2 máy / tạm dừng đúng giờ hẹn; **X4** đặt nhiều lịch cùng giờ; **X5** ngắt mạng giữa lưu / xoá / chạy ngay; **X6** kill app khi lịch chạy, bấm push nhiều lần; **X7** đủ 5 lịch từ 2 máy cùng lúc; **X8** dark mode + cỡ chữ lớn nhất + xoay màn với chip / thẻ / bảng sửa; **X9** nhập câu tự nhiên nhiều dạng (OQ1 — ĐO & GHI); **X10** nâng cấp từ bản cũ giữ lịch / app bản cũ với BE mới — ĐO & GHI |
| Accessibility (a11y) | ✅ | VoiceOver / TalkBack kiểm tay (không axe — app native): GA-17, finding Usability, **không chặn sign-off** tới khi Q-32 chốt; chip đọc trạng thái (không chỉ dựa màu xanh / xám / gạch ngang), nút "Xoá lịch" đỏ không chỉ dựa màu |
| Perf-smoke | ✅ | **ĐO & GHI, không assert** (GA-18; ngoại lệ **AC44 ≤ 1 phút**): **PS-01** độ trễ từ giờ hẹn đến kết quả vào chat; **PS-02** từ có kết quả đến push; **PS-03** mở trang G4 với 5 hoạt động + nhiều hoàn thành; **PS-04** nhiều lịch cùng giờ (chỉ khi Dev cho tải — OQ2). Ghi thiết bị, build, mạng |
| API (REST-assured / Karate) | ☐ (có điều kiện) | Chỉ khi Dev cấp contract API lịch (tạo / sửa / tạm dừng / xoá / chạy ngay; idempotency; mã lỗi BE) → P8 IDOR theo id + "Chạy ngay" cross-account + chạy trùng (`qa-api-test`). **Không** bịa endpoint |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env (config inline):** local / staging / uat. **Chạy chính = staging** (BE bộ chạy lịch + hạn mức + push Firebase + US1 / US3 chung; Dev seed / kích chạy / xem được dữ liệu BE — mục 3.5); **uat** smoke P1 (AC1–AC9), P2 (AC10–AC22 chính), P4 (AC30, AC32–AC36), P5 (AC37, AC41), P6 (AC43–AC45), P7 (AC48–AC49) + R1–R3 trước go-live; **local** không dùng (app native).
- **Build:** iOS qua **TestFlight**, Android qua **Google Play Internal testing** / APK — có US4 **cùng lúc** US1 + US3 + hàng F, feature flag (nếu có) bật. Ghi `model – OS – App v__` + build / commit + "US4 DRAFT 16/11/2026 (đọc 17/11)" trong mọi run; file US4 đổi → rà plan + case trước khi chạy.
- **Thiết bị thật:**
  - iOS: 1 máy mới nhất + 1 máy **thấp nhất app hỗ trợ** (hỏi Dev) + 1 máy **màn nhỏ**.
  - Android: 1 máy mới nhất + 1 máy thấp nhất; **1 máy điều hướng 3 nút + 1 máy cử chỉ**; **Android 13+ và ≤ 12** cho quyền thông báo (BR13).
  - **2 thiết bị cùng tài khoản (1 Android + 1 iOS)** cho đa thiết bị (P8); đồng bộ đồng hồ 2 máy.
  - **Máy / cài đặt múi giờ khác**: UTC+7 (đối chứng), UTC+9, UTC−5 (T12) cho BR6.
  - Emulator / simulator chỉ rà chữ / layout; **không** là bằng chứng cho P6 / P7 (push, quyền), P8 (security, sync), P3 (múi giờ máy thật), P4 (hạn mức).
- **Công cụ:** proxy / throttle (Charles / Proxyman, Network Link Conditioner) cho mất mạng khi lưu / xoá / chạy ngay; **đổi giờ máy / múi giờ** (hoặc Dev seed — ưu tiên); bật / tắt / reset quyền thông báo cấp OS; **màn khoá** hiện / ẩn nội dung thông báo; cách đo thời gian (đồng hồ hai máy) cho AC44 và PS.
- **Chưa có thông tin:** phiên bản app, ngày build, OS thấp nhất, feature flag, đường dẫn Outline, cách rút ngắn chu kỳ (Q-18). Chặn **thực thi**, không chặn viết case.

### 3.2 Chiến lược dữ liệu test

> Mã T0–T13 lấy **nguyên từ INTAKE §5**; tên tạm do QA đặt (dùng trong case); tài khoản thật điền khi được cấp (Q-18). **Không** dùng tài khoản production. **Hệ quả cốt lõi (RK-01, RK-06):** ca "đến giờ", hết hạn mức, tự tạm dừng, xoá cascade **tiêu hao** (lịch chạy xong, hạn mức đã tính, cuộc bị xoá) → **không lặp được** trên cùng dữ liệu → mỗi case ghi "dùng 1 lần", giờ đặt máy ở Precondition, và cần **cơ chế seed / reset** (Q-18). Ca tạo / sửa / tạm dừng hoàn tác được (xoá lịch) nhưng ghi trạng thái đầu / cuối.

**Ma trận tài khoản / dữ liệu:**

| Mã | Trạng thái | Dùng cho (part) | Tính chất | Chuẩn bị |
|---|---|---|---|---|
| **T0** | Tài khoản **chưa có lịch, chưa có cuộc trò chuyện**, đã cấp quyền thông báo | P1 (AC1), P5 (AC37 trống, AC39 3 tab trống + Mẫu gợi ý, AC41) | Bền (trở lại khi xoá sạch) | Tài khoản mới |
| **T1** | **Chưa xác thực SĐT** (3 câu / khung), hạn mức nhỏ | P1 (AC2 / AC4 / AC9 tính câu), P4 (AC31), P7 (AC48), OQ5 / OQ6 | Tiêu hao theo khung | Hạn mức nhỏ (Q-18) |
| **T2** | **Đã xác thực SĐT** (30 câu / khung), hạn mức nhỏ | P4 (AC30), P6 (AC43), P7 (AC49, G11 không nút) | Tiêu hao theo khung | Hạn mức nhỏ |
| **T3** | **4 lịch Đang hoạt động** (biên đủ 5 khi thêm) | P1 (AC9), P4, P5 (AC42), P8 (BR8) | Hoàn tác được | Seed |
| **T4** | **5 lịch Đang hoạt động + 1 Đã tạm dừng** | P1 (AC9), P4 (AC34 Chạy tiếp bị chặn), P5 (AC42), G12 | Hoàn tác được | Seed |
| **T5** | Đủ **3 tab**, đủ 6 kiểu lặp, nhiều lịch hoàn thành | P2, P3, P5 (AC37–AC40, sắp xếp), Q-22 | Bền nếu không chạy thêm | Seed + chạy rút ngắn |
| **T6** | Lịch ở **biên thời gian**: Hằng tháng 29 / 30 / 31, qua 29/02, Tuỳ chỉnh N = 1 / 30, qua nửa đêm, giờ 23:55 / 00:00, ngày bắt đầu không thuộc thứ chọn | P3 (BR5, BR18, Đ-18), P2 | **Phụ thuộc ngày chạy** → ghi ngày + giờ máy | Seed ngày hoặc đổi giờ máy / BE |
| **T7** | Hạn mức **79 / 80 / 99 / 100%** và **hết đúng lúc đến giờ** | P4 (AC31), P6, P7 (AC48, AC49, BR10) | Tiêu hao theo khung (làm mới sau 5 giờ hoặc Dev reset) | Hạn mức nhỏ + rút ngắn khung |
| **T8** | Ma trận **quyền thông báo**: đã cấp / chưa cấp / đã từ chối × Android 13+ / ≤ 12 / iOS | P1 (AC6–AC8), P2 (AC19), P6 (AC44) | Reset quyền giữa case | Máy thật |
| **T9** | **Tài khoản thứ hai (B)** + máy thứ hai (không chung dữ liệu với T4 / T10) | P8 (security, đa thiết bị) | Bền | |
| **T10** | Cuộc trò chuyện **có lịch + link chia sẻ + ảnh** (giao với US3) | P8 (cascade BR16 / US3 BR7 / BR8), P2 (AC11) | **Tiêu hao — dùng 1 lần** | Cần US3 + hàng F có build; Dev seed lại |
| **T11** | Lịch lặp đã **chạy 4 / 5 lần chưa mở kết quả** | P7 (BR17) | Tiêu hao | Chạy rút ngắn hoặc Dev seed (Q-18) |
| **T12** | Máy **múi giờ khác** (UTC+9, UTC−5) cùng tài khoản | P3 (BR6), P2 (AC16–AC18 đối chiếu), chip ngày tương đối | Máy / cài đặt | Máy / cài đặt |
| **T13** | Trạng thái **deep link**: push đã gửi rồi xoá lịch / cuộc, app tắt, chưa đăng nhập, tài khoản khác | P6 (AC45), P8 (security) | Tiêu hao | Dev kích push thử |

**Nhân bản theo nền tảng:** T1, T2, T3, T4, T7, T10, T11 cần **một bản cho Android và một bản cho iOS** (hoặc luân phiên có seed lại) để 2 tester / 2 máy chạy song song không đạp dữ liệu nhau. T9 + máy thứ hai dùng chung cho P8; T12 là cài đặt máy, dùng chung.

**Ước lượng tiêu hao (writer / executor chốt):** ca chạy lịch / hết hạn mức / xoá cascade ≈ **60–80 lần chạy** dùng 1 lần (P6 ≈ 25, P7 ≈ 30, P8 ≈ 15, cộng X2 / X3 / X6) → cần **≥ 80 lịch / cuộc / khung hạn mức mới mỗi vòng** hoặc cơ chế **reset / seed lại**; không có reset → chỉ chạy được đợt A–B (≈ 50% case).

**Thứ tự chạy (tiêu hao chạy cuối):**
1. **Đợt A (hiển thị, không phụ thuộc giờ / hạn mức):** P2 (bảng, kiểu lặp UI), P3 UI, P4 hiển thị menu, P5 hiển thị, P8 a11y + hiển thị an toàn.
2. **Đợt B (tạo / sửa / tạm dừng / xoá lịch — hoàn tác được):** P1, P2 lưu, P4, P5 đủ 5, quyền thông báo (T8, reset quyền giữa case).
3. **Đợt C (cần Dev Q-18 — rút ngắn chu kỳ / hạn mức nhỏ / kích push):** P6, P7 (G11, G13, BR11, BR17), P3 "lần tới" biên + múi giờ + BR7 vế ≥ 1 giờ, PS-01…PS-03; mỗi ca ghi "dữ liệu T7 / T11 đã dùng".
4. **Đợt D (tiêu hao + security + đa máy):** P8 bất biến hạn mức / chạy trùng, cascade (T10, **xoá chạy cuối**), security (T9, T13), đa thiết bị.
5. **Đợt E:** exploratory X1–X10, PS-04, hồi quy R1–R8 cuối (R1 / R2 / R3 / R5 cũng chạy lại sau mỗi lần sửa).

**Dữ liệu cố định cho writer (ký hiệu):**

| Ký hiệu | Nội dung | Dùng |
|---|---|---|
| **CAU-OK / CAU-NOGIO / CAU-NOLAP / CAU-QUAKHU / CAU-5PHUT / CAU-THUONG** | Bộ câu mẫu cố định (tiếng Việt): đủ việc + giờ + kiểu lặp · thiếu giờ · không nói kiểu lặp · giờ đã qua · giờ cách < 5 phút · câu thường không phải đặt lịch | P1 (GA-01), P8 R1 |
| **TEN-0 / 1 / 59 / 60 / 61**, **ND-0 / 1 / 999 / 1000 / 1001**, **TEN-SPACE** | Tên 1–60 và nội dung 1–1.000 ở các biên (ký tự nhìn thấy; có biến thể chữ Việt có dấu + emoji) | P2 AC14–AC15, P1 AC5 |
| **TEN-SPECIAL** | Tên / nội dung có ký tự đặc biệt, emoji, ký tự giống thẻ markup (**mô tả bằng lời**, không chép payload) | P8 hiển thị an toàn |
| **GIO-4 / 5 / 6** | Giờ lịch cách hiện tại 4 / 5 / 6 phút (theo UTC+7); **GIO-2345 / GIO-0000** giờ sát nửa đêm | P3, P1 AC4, P2 AC18 |
| **MON-28 / 29 / 30 / 31 + LEAP** | Hằng tháng theo ngày 28 / 29 / 30 / 31, qua 29/02 năm nhuận và không nhuận | P3 AC25 |
| **N-0 / 1 / 30 / 31**, **WK-1 / WK-7** | Tuỳ chỉnh N ở biên; Hằng tuần chọn 1 thứ / 7 thứ / bỏ hết thứ | P3 AC24, AC26 |
| **LICH-4 / 5 / 6** | Tài khoản đang có 4 / 5 lịch Đang hoạt động; thử thêm lịch thứ 5 / 6 | P1 AC9, P4 AC34, P5 AC42, P8 |
| **TOM-99 / 100 / 101** | Kết quả lịch có tóm tắt 99 / 100 / 101 ký tự (cần cách sinh kết quả cố định — Dev) | P6 BR12 |
| **TZ-7 / TZ-9 / TZ-m5** | Máy ở UTC+7 / UTC+9 / UTC−5 (T12) | P3 BR6 |
| **ACC-A / ACC-B** | Hai tài khoản test độc lập (T2 / T4 / T10 của A, T9 = B) | P8 |

### 3.3 Cô lập tài khoản / quyền (security-test — không phải tenant)

Không có flag `multi-tenant-isolation` (spec theo **tài khoản**, không theo tenant / workspace — INTAKE §3; nếu lịch hoá ra theo workspace → bật flag + Q-29, bổ sung ca đổi workspace — hiện **ĐO & GHI**) → **không** chiến lược tenant riêng. Cô lập **giữa tài khoản** là hard gate `security-test`, bảo đảm bằng: mỗi tester có lô tài khoản riêng; T9 không chung lịch / cuộc / link với T4 / T10; mỗi máy một tài khoản tại một thời điểm, đăng xuất trước khi đổi; **negative cross-account bắt buộc** (P8): B không mở được cuộc / lịch của A qua push / deep link, không thao tác lịch của A (UI; API nếu có contract), "Chạy ngay" của B không tiêu hao hạn mức A; đăng xuất A → không nhận push A; push của A bấm khi B đăng nhập → không lộ nội dung A; lịch của A tiếp tục chạy / tiêu hao khi A đăng xuất / bị khoá (Q-29 — ĐO & GHI).

### 3.4 Automation + phân công Phase 3

- **Stack mobile native: chưa có** → **manual** toàn bộ (GA-18); đánh dấu `Automation candidate`: biên tên / nội dung (P2), 6 kiểu lặp + tóm tắt (P3), 4 / 5 / 6 lịch (P1 / P4 / P5), ngày tương đối chip (P2).
- **Playwright:** không dùng (không có UI web). **REST-assured / Karate:** có điều kiện, chỉ khi Dev cấp contract (IDOR theo id, chạy trùng, "Chạy ngay") — không bịa endpoint.
- **Flaky:** giờ thật, đến giờ hẹn, retry 3 lần / 15 phút, push "≤ 1 phút", nửa đêm, múi giờ máy, quyền OS → **không assert theo giây** (trừ AC44 nguyên văn), không retry mù; ca tiêu hao lặp ≥ 2 lần chỉ khi Fail; ghi mốc giờ máy + giờ BE vào Precondition; thứ tự màn / push xác nhận bằng **video**.
- `reportEvidence: true`: mọi run lưu screenshot / video (**2 thiết bị** khi liên quan; ca đến giờ / push / deep link / xoá quay video), ảnh **% hạn mức trước / sau**, ảnh push (cả màn khoá), log chạy / hàng đợi khi Dev cấp; ghi `model – OS – App v__`, build, tài khoản + mã T, mạng, mốc giờ máy, dữ liệu đã tiêu.
- **Phase 3 — số writer:** 8 writer (P1…P8, mục 1.3), mỗi part một file riêng, đã gộp; kết quả **486 case** (ước ban đầu 380–460). Writer **không** nạp `qa-testcase-mobile` hay case cũ có payload (giảm lỗi 403); khối thiết bị ghi inline; không viết chuỗi payload nguyên dạng.

### 3.5 Phụ thuộc Dev / PM / BA phải có trước khi **chạy** (gom từ INTAKE §6, Q-15 / Q-16 / Q-17 / Q-18 / Q-30)

| # | Phụ thuộc | Ai | Để chạy được | Ảnh hưởng nếu thiếu |
|---|---|---|---|---|
| 1 | **Rút ngắn chu kỳ lặp** (vd mỗi 2 phút) + **khung hạn mức** + cờ vượt BR7 / BR2 (giờ bước 5 phút, ≥ 5 phút, ≥ 1 giờ) — Đ-04 | Dev (Q-18 #1) | **Mọi** case "đến giờ": P6, P7, P3 ("lần tới" thực chạy, BR7 vế ≥ 1 giờ), P8 bất biến chạy trùng, E2E | `Blocked (Chờ Q-18)`: **171 case nhắc Q-18** (A 114 + B 57; không phải toàn bộ cần #1 — gồm cả seed / kích push); **gate `cross-service-e2e` không qua** |
| 2 | **Hạn mức nhỏ**, tài khoản T0–T13 mỗi nền tảng, seed lịch (T3 / T4 / T5 / T6), seed bộ đếm BR17 (T11), **reset** sau case tiêu hao | Dev (Q-18 #2) | P1, P4, P5, P7; mọi ca "dùng 1 lần" | Chỉ chạy được đợt A–B (≈ 50%) |
| 3 | **Kích chạy lịch + kích push thử + xem log hàng đợi / retry** | Dev (Q-18 #3) | P6 (push, deep link), P7, P8 | `Blocked`; chỉ kiểm công tắc + quyền |
| 4 | **Fault-injection lỗi BE** + ép **hết hạn mức đúng lúc đến giờ** | Dev (Q-16 f, Q-18 #4) | P7 (BR11, AC48) | BR11 / AC48 `Blocked (Chờ Q-18)`; `Chờ Q-16` phần chi tiết |
| 5 | **Xem trạng thái dữ liệu BE** (lịch, cuộc gắn, hạn mức đã tính, push token) | Dev (Q-18 #5) | P8 (chạy trùng, cascade, push sau đăng xuất) | Kiểm qua UI + % hạn mức + máy 2 (yếu hơn); **user chấp nhận trước sign-off** |
| 6 | **Contract API lịch + mã lỗi BE + idempotency** | Dev (Q-18 #6, Q-31) | P8 IDOR theo id, "Chạy ngay" cross-account, chạy trùng | Hard gate phủ bằng UI + 2 tài khoản; tầng API `Blocked`, user chấp nhận |
| 7 | **Cấu hình số lịch tối đa / số lần thử lại** (Admin chưa có — Đ-02, Q-17) | Dev / BA | Test biên khác 5 / 3 | Test với mặc định 5 / 3; không test đổi cấu hình |
| 8 | **Build Android + iOS có US1 + US3 + US4 + hàng F cùng lúc**, phiên bản, feature flag, OS thấp nhất | Dev | Mọi thực thi; AC2 (thẻ US1), cascade US3, link chia sẻ trong T10 | AC liên quan `Blocked` / chỉ kiểm điểm giao |
| 9 | **Cách sinh kết quả lịch cố định** (để có TOM-99 / 100 / 101) và **bộ câu mẫu được BE nhận biết** (OQ1) | Dev / BE (Q-01) | P1 (GA-01), P6 (BR12) | P1 ĐO & GHI; TOM-* ĐO & GHI |
| 10 | **Figma G1–G13 / wireframe / bảng "Lịch mới"** (ảnh) | Design (Q-30) | Assert bố cục / màu (hiện ĐO & GHI) | GA-16; không chặn sign-off chức năng |
| 11 | Trả lời **Q-01…Q-07** (chặn nhóm lớn) | BA / BE / Hường | Đóng GA-01…GA-07 | Giữ GA; rà lại case trước sign-off |
| 12 | Điền Phụ trách, chốt OQ1–OQ8, version US4 (DRAFT) | BA / PM | Ghi run đúng phiên bản | RP-02 |

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa` dạng `be.done + fe.done`; US4 không có contract API trong tài liệu. Entry thực tế (theo quyết định của Hồng: **gate thực thi = BE + FE done; Q-18 / Q-30 chặn thực thi**):

1. **BE done + FE done (Android + iOS):** Dev báo xong US4 trên **staging** (BE bộ chạy lịch + hạn mức + push, iOS TestFlight + Android Internal); ghi build / commit + "US4 DRAFT 16/11/2026" vào mọi run. US4 đổi → rà plan + case.
2. **Build có US1 + US3 + hàng F** cùng US4 (hoặc user ghi nhận chạy phần chỉ kiểm điểm giao) — phụ thuộc #8.
3. **Q-30:** có Figma / ảnh G1–G13, **hoặc** user chấp nhận chạy chức năng với bố cục / màu ĐO & GHI (GA-16).
4. **Q-18 (tối thiểu để bắt đầu đợt C):** phụ thuộc #1 (rút ngắn chu kỳ + khung hạn mức + cờ vượt BR7) + #2 (hạn mức nhỏ, seed, reset) + #3 (kích chạy / push). Đợt A / B chạy được **không cần** #1; thiếu → `Blocked (Chờ Q-18)` đúng ca, không chặn ca khác.
5. **Thiết bị:** ≥ 2 iOS (1 mới + 1 thấp nhất / màn nhỏ) + ≥ 2 Android (3 nút + cử chỉ; Android 13+ và ≤ 12) thật; **2 thiết bị cùng tài khoản**; máy đổi được múi giờ; proxy cài được; đọc được màn khoá.
6. **Theo đợt:** A / B chạy ngay khi có build + seed (với GA-01…GA-18); C khi có môi trường Dev; D khi có reset + kích push + (tuỳ chọn) contract API; ca `Chờ Q-nn` chạy khi có trả lời — **không chờ** để chạy case đã rõ.
7. Dev / BA / PM đã nhận Q-01…Q-61 (Q-33…Q-61 phát sinh khi viết part, đã vào INTAKE §8 + mục "Câu hỏi cần chốt" của file case) + Đ-01…Đ-28 (ưu tiên **Q-01, Q-02, Q-06, Q-07, Q-08, Q-09, Q-10, Q-12, Q-17, Q-18, Q-30**) — **gửi song song, không chờ để viết case** (quyết định 1).

### 4.2 Exit (sign-off)

Exit lấy theo mặc định `projectConfig.qa.exitCriteria` (config inline không khai báo riêng): **acCoverage 100 · passRateBlocking 100 · openCriticalDefects 0**.

- **AC coverage = 50/50 AC có ≥ 1 case KHÔNG `Chờ` toàn phần, đã thực thi, có evidence, trên cả Android và iOS** (trừ phần `Chờ` có điều kiện — nêu bên dưới); **BR coverage = 18/18 có case** (BR6 / BR11 / BR17 theo BR, không có AC). Case `Chờ Q-nn` **không tính phủ**; case dùng GA tính phủ **có điều kiện**. Mỗi AC phải có ≥ 1 case không Chờ — AC nào chỉ viết được case `Chờ` → writer báo parent (không đẩy sang Chờ im lặng). Sign-off cần mọi `Chờ` đã đóng + thực thi, hoặc user ghi nhận loại / hoãn rõ ràng (quy ước "oos" khi phụ thuộc open question chưa chốt). **Case `Blocked (Chờ Q-18)` không tính phủ**: AC43–AC50 phải có ≥ 1 case đã chạy được (cần phụ thuộc #1), nếu không → coverage chưa đạt, **không thể sign-off nếu không có ghi nhận rõ ràng của user**.
- **Hard gate `data-integrity` (Hồng giữ):** mọi case nhóm A của bất biến hạn mức (GA-02 / GA-13), không vượt 5 lịch (GA-04), cascade xoá (GA-09), "không tính khi lỗi / bỏ qua" **pass** trên **cả 2 nền tảng**; **0 vi phạm** "tính 2 câu cho 1 lần chạy / chạy trùng một giờ hẹn / vượt 5 lịch / mất một phần khi cascade". Phần giữa chừng / xem BE chưa chạy được (phụ thuộc #5) → ghi "chưa kiểm tầng BE" và **user chấp nhận** trước sign-off.
- **Hard gate `security-test` (Hồng giữ):** mọi case P8 security nhóm A **pass** — GA-12 (1)–(4) **0 vi phạm** (deep link / push tài khoản khác, thao tác lịch người khác, push sau đăng xuất, hiển thị an toàn); (5) màn khoá ghi nhận (privacy). Tầng API (IDOR) chưa chạy được (phụ thuộc #6) → ghi "chưa kiểm tầng API" và **user chấp nhận** trước sign-off.
- **Hard gate `cross-service-e2e` (Hồng giữ):** ≥ 1 case **E2E đủ chuỗi** (đặt lịch → đến giờ → kết quả vào chat + hạn mức +1 + push + bấm push mở đúng cuộc) **pass trên mỗi nền tảng**, cộng ca hết hạn mức G11 + push (AC48) và lỗi BE → thẻ lỗi (BR11) đã chạy. **Cần môi trường rút ngắn (phụ thuộc #1)** — **không có môi trường thì gate không qua** (xem điểm Hồng cần quyết ở báo cáo bàn giao).
- **Sign-off yêu cầu qua cả 3 gate.**
- **Review (qa-reviewer) đạt ngưỡng `wiki/SCORING.md`:** total ≥ 85/100 (tiền lệ cùng cỡ 91–95), không must-fix / block, ⑤ Contradiction = 5, không finding thiếu evidence; nếu không → `loop-back`. **Kết quả:** `REVIEW-GONI-US4` = **89/100, gate pass** (⑤ = 5); must-fix MF-1 + should-fix SF-1…SF-8 đã sửa 18/11.
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: P1 AC1, AC4, AC6, AC9; P2 AC10, AC12, AC14, AC15, AC18, AC19, AC20, AC22; P3 AC24, AC25, AC26 (ca không mơ hồ), BR6 bất biến; P4 AC30, AC31, AC33, AC34, AC35, AC36; P5 AC37, AC41, AC42; P6 AC43, AC44, AC45; P7 AC48, AC49, BR11, BR17 (nếu giữ); P8 toàn bộ bất biến + security + cascade; R1, R2, R3, R5.
- **Điều kiện giả định:** P1 **GA-01 / GA-02 / GA-04 / GA-06**; P2 **GA-06 / GA-07 / GA-16**; P3 **GA-06 / GA-14**; P4 **GA-02 / GA-07 / GA-08**; P5 **GA-04 / GA-10 / GA-11**; P6 **GA-07 / GA-12 / GA-13**; P7 **GA-03 / GA-05 / GA-08**; P8 **GA-02 / GA-09 / GA-12 / GA-13 / GA-15**. BA / Dev trả lời khác → rà lại case + dữ liệu **trước** sign-off. **GA-19…GA-32** (mục 1.4) cùng điều kiện: part phát sinh ghi ở cột "Part", rà lại nhóm case trong bảng GA của file case trước sign-off.
- **Q chặn:** **Q-01…Q-07** (chặn nhóm lớn) đã đóng **hoặc** user ghi nhận rủi ro dùng GA khi sign-off; **Q-18** (môi trường) đã đáp ứng **hoặc** user ghi nhận phần "đến giờ" chưa chạy được (và hiểu hệ quả gate `cross-service-e2e`); Q-15 / Q-16 / Q-17 / Q-30 đã đáp ứng điều kiện thực thi hoặc user ghi nhận phần không chạy được; Q-08 / Q-09 / Q-10 / Q-11 / Q-12 / Q-13 / Q-14 / Q-19 / Q-21 / Q-27 / Q-28 / Q-29 đã đóng hoặc user ghi nhận loại (`oos`).
- **Perf / a11y:** PS-01…PS-04 đã ghi số (GA-18); AC44 ≤ 1 phút **assert**; a11y finding Usability ghi nhận, không chặn (GA-17) cho tới khi Q-32 chốt.
- **Evidence đầy đủ** cho mọi case pass (screenshot / video 2 thiết bị / ảnh % hạn mức trước-sau / ảnh push + màn khoá; `model – OS – App v__`, build, tài khoản + mã T, mạng, mốc giờ máy, dữ liệu đã tiêu).

## 5. Rủi ro / lane

- **Lane:** `high-risk` (INTAKE §3; **5 flag ≥ 4** → high-risk dù hard gate đọc chặt hay rộng; **3 hard gate theo diễn giải — Hồng giữ cả ba** 17/11/2026 → tiếp Phase 2–3 shift-left).
- **Flags:** `data-integrity` (**hard gate**), `security-test` (**hard gate**), `cross-service-e2e` (**hard gate**), `regression-scope`, `flaky-risk`. Không `multi-tenant-isolation` (theo tài khoản — Q-29), không `no-ac-source`.
- **Hard gates chạm:**
  - `data-integrity` — hạn mức = "số dư" tiêu hao theo chi phí thật tài khoản ChatGPT dùng chung (US4:13): đếm sai / tính trùng / chạy trùng **không hoàn lại**; giới hạn 5 lịch + trạng thái; cascade xoá với US3 không rollback (RK-01, RK-03, RK-08, RK-11).
  - `security-test` — deep link / push mở cuộc trò chuyện (US4:142, :153), API lịch theo id, push sau đăng xuất, tóm tắt hiện trên màn khoá, lịch tiếp tục chạy khi tài khoản đăng xuất / khoá (RK-02).
  - `cross-service-e2e` — lõi AC43–AC49 xuyên bộ chạy lịch BE → ChatGPT chung → hạn mức → kho cuộc trò chuyện → FCM → deep link; **không verify được nếu chỉ UI** (RK-06).

### 5.1 Ảnh hưởng tới test focus

- **`data-integrity` →** mọi part có đường tính hạn mức đều **so % trước / sau của đúng 1 thao tác**; P8 viết bất biến "1 lần hẹn = 1 lần chạy = 1 câu" xuyên đường; đủ 5 lịch assert cả UI lẫn BE enforce (race 2 máy); cascade quan sát **mọi nơi** (G4 mọi tab, menu, máy thứ hai, link, "Ảnh và tệp" phía US3); dữ liệu 1 lần + seed lại.
- **`security-test` →** P8 ma trận bề mặt × tài khoản; **không** chỉ tin ẩn / hiện trên UI — thử đường không qua màn chat (push của A khi B đăng nhập, deep link khi chưa đăng nhập, cuộc / lịch đã xoá, màn khoá, API nếu có contract).
- **`cross-service-e2e` →** P6 / P7 viết AC43–AC49 **đủ chuỗi** (không dừng ở UI); P8 viết ca gộp đủ chuỗi cho gate; mỗi ca E2E ghi **mốc giờ hẹn → mốc kết quả → mốc push** + % hạn mức.
- **`regression-scope` →** R1–R8 ở P8; R1 (câu thường không bị nhận nhầm là đặt lịch — **không có bước xác nhận**), R2 (lịch không đổi cách đếm câu chat thường), R3 (menu / xoá / thứ tự lịch sử US3), R5 (đăng nhập / đăng xuất) sau **mỗi** lần sửa.
- **`flaky-risk` →** giờ thật, hàng đợi, retry, push, race 2 máy, nửa đêm, múi giờ, quyền OS: **không assert theo giây** (trừ AC44), ghi mốc giờ, video cho thứ tự, ĐO & GHI độ trễ.

### 5.2 Q / giả định ảnh hưởng part nào (Q-01…Q-32 xem INTAKE §8, không chép lại; Q-33…Q-61 ở bảng bổ sung cuối mục)

| Q | Mức | Part | Cách xử lý trong plan |
|---|---|---|---|
| Q-01 → GA-01 | CHẶN NHÓM LỚN | P1 (+ P8 R1) | GA; bộ câu mẫu cố định; BE chốt chưa làm → NA |
| Q-02 → GA-02 | CHẶN NHÓM LỚN | P1, P4, P6, P7, P8 | GA; AC9 theo chữ; AC2 / AC4 ĐO & GHI; bất biến không 2 câu |
| Q-03 → GA-03 | CHẶN NHÓM | P7 | GA; BR17 theo nguyên văn; bỏ → NA |
| Q-04 → GA-04 | CHẶN NHÓM | P1, P4, P5, P8 | 5 mọi tài khoản; đọc số từ môi trường |
| Q-05 → GA-05 | CHẶN NHÓM | P4, P6, P7 | Dùng chung hạn mức chat; không nút xác thực ở G11 |
| Q-06 → GA-06 | CHẶN NHÓM | P1, P2, P3 | UTC+7 là bất biến; máy khác ĐO & GHI |
| Q-07 → GA-07 | CHẶN NHÓM | P2, P4, P6, P7 | Quy tắc AND; "Thông báo" ở menu "…" chỉ có mặt + `Chờ` |
| Q-08 → GA-08 | MỘT PHẦN | P4, P5, P7 | Lịch lỡ ĐO & GHI; bất biến không tự bù |
| Q-09 → GA-09 | MỘT PHẦN | P8 | Xoá mọi lịch mọi trạng thái; cảnh báo cho hoạt động / tạm dừng |
| Q-10 → GA-10 | MỘT PHẦN | P5 | Cuộc BE tạo; thời điểm ở menu + thẻ quyền ĐO & GHI + `Chờ` |
| Q-11 → GA-11 | MỘT PHẦN | P5 | ĐO & GHI phía G4 |
| Q-12 → GA-12 | MỘT PHẦN | P8 (+ P6) | Bất biến bảo mật; chữ thông báo `Chờ Q-12` |
| Q-13 | MỘT PHẦN | P1, P2 | Assert chữ AC; hành vi OS ĐO & GHI theo OS; `Chờ` ≈ 8 |
| Q-14 | MỘT PHẦN | P4 | ĐO & GHI + bất biến (không chạy trùng); `Chờ` ≈ 6 |
| Q-15 → GA-13 | CHẶN THỰC THI | P6, P8 | Dung sai ĐO & GHI; bất biến 1 lần hẹn = 1 chạy |
| Q-16 | CHẶN THỰC THI một phần | P7 | Viết bước; Expected ngoài BR11 `Chờ Q-16` |
| Q-17 | CHẶN THỰC THI | P1, P4, P5, P7 | Test mặc định 5 / 3, không test đổi cấu hình |
| **Q-18 → GA-18** | **CHẶN THỰC THI** | **P3, P6, P7, P8** | Viết đủ; chưa có → `Blocked (Chờ Q-18)`, không đổi Expected |
| Q-19 | MỘT PHẦN | P5 | Assert 4 dòng + điền sẵn; nội dung `Chờ Q-19` |
| Q-20 | KHÔNG CHẶN | P2, P3 | AC21 chữ; AC26 ĐO & GHI |
| Q-21 → GA-14 | MỘT PHẦN | P3 | Ca mơ hồ ĐO & GHI |
| Q-22, Q-23, Q-24, Q-25, Q-26, Q-31 | KHÔNG CHẶN | P2, P4, P5, P6, P7 | ĐO & GHI / assert nguyên văn AC |
| Q-27 | CHẶN THỰC THI một phần | P1 | Chữ + 5 lựa chọn; hành vi `Chờ Q-27` |
| Q-28 → GA-15 | MỘT PHẦN | P8 | Bất biến; `Blocked` nếu phiên đơn (US3 Q-46) |
| Q-29 | MỘT PHẦN | P8 | Bất biến GA-12 (3); còn lại ĐO & GHI |
| Q-30 → GA-16 | CHẶN THỰC THI UI chi tiết | mọi part có màn | Chữ trong "…" + hành vi; bố cục ĐO & GHI |
| Q-32 → GA-17 | KHÔNG CHẶN | P8 | Finding Usability, không chặn |

**Q-33…Q-61 (phát sinh khi viết part, đánh số chính thức 17/11 khi gộp; "Part" = part phát sinh → mục case ở file hợp nhất; nội dung đầy đủ + "QA tạm" ở mục "Câu hỏi cần chốt" của `GONI-US4.md`):**

| Q | Mức | Part → mục | Ảnh hưởng (ngắn) |
|---|---|---|---|
| Q-33 | KHÔNG CHẶN | P1 → A1 / B1 | Giờ nói không chia hết 5 phút: giờ hiển thị `Chờ`, assert khi ≥ 6 phút |
| Q-34 | KHÔNG CHẶN | P1 → A1 | Định dạng giờ / ngày câu xác nhận AC1: assert cụm chữ cố định |
| Q-35 | KHÔNG CHẶN | P1 → B1 | Lịch lặp giờ hôm nay vừa qua: ĐO & GHI theo GA-14 |
| Q-36 | KHÔNG CHẶN | P1 → A1 | Thứ tự xử lý giờ trước / đủ 5 lịch trước theo flow `US4:42` |
| Q-37 | MỘT PHẦN | P1 → A1 | Thẻ quyền cho lịch thứ 2: chỉ assert ≤ 1 thẻ / lịch |
| Q-38 | MỘT PHẦN | P2 → A2 | Tên / nội dung chỉ khoảng trắng: `Chờ` |
| Q-39 | KHÔNG CHẶN | P2 → B2 | Chip lịch Đã hoàn thành: ĐO & GHI |
| Q-40 | MỘT PHẦN | P3 → A3 | Bỏ chọn thứ cuối (AC24): chỉ assert còn ≥ 1 thứ |
| Q-41 | MỘT PHẦN | P3 → A3 (+ A8) | BR7 vế ≥ 1 giờ với Chạy ngay / Chạy bù: chỉ assert mỗi lần chạy = 1 câu |
| Q-42 | KHÔNG CHẶN | P3 → A3 / B3 | Biên "5 phút" theo giây / phút: GA-22, nấc giờ |
| Q-43 | MỘT PHẦN | P4 → A4 | Trạng thái sau "Chạy ngay" lịch Không lặp: `Chờ` |
| Q-44 | MỘT PHẦN | P4 → A4 / B4 | Kết quả "Chạy ngay" có chip / push không: `Chờ` ở A, ĐO & GHI ở B |
| Q-45 | KHÔNG CHẶN | P4 → B4 | Chạy tiếp khi lần kế < 5 phút: ĐO & GHI |
| Q-46 | KHÔNG CHẶN | P4 → B4 | "Huỷ" ở hộp thoại xoá / sau chặn AC34 quay về đâu: ĐO & GHI |
| Q-47 | KHÔNG CHẶN | P5 → A5 | Chữ dòng giải thích AC39 + câu tab "Đã tạm dừng": GA-25 |
| Q-48 | KHÔNG CHẶN | P5 → A5 / B5 | Mốc "Tạm dừng từ" / "Đã chạy" + sắp xếp: GA-26 |
| Q-49 | MỘT PHẦN (data-integrity) | P5 → B5 | Bấm mẫu khi đủ 5: ĐO & GHI + bất biến không vượt 5 |
| Q-50 | KHÔNG CHẶN | P5 → B5 | Mục "Mẫu gợi ý" hiện ở tab nào: ĐO & GHI |
| Q-51 | MỘT PHẦN | P6 → A6 | Ngày giờ trong chip ở kết quả (BR14, G6): chỉ assert "· [tên lịch]" |
| Q-52 | MỘT PHẦN | P6 → A6 / B6 | Cách đếm / cắt tóm tắt push 100 ký tự: GA-28 |
| Q-53 | MỘT PHẦN | P6 → A6 | Push khi foreground ở màn khác: ĐO & GHI |
| Q-54 | KHÔNG CHẶN | P6 → B6 | Chip "Sửa lịch" / "Tạm dừng lịch" trong kết quả: ĐO & GHI |
| Q-55 | KHÔNG CHẶN | P7 → A7 / B7 | Nhãn "[T2 08:00]" thẻ G11: GA-30 |
| Q-56 | MỘT PHẦN | P7 → A7 | "[lần tới]" của lịch tạm dừng (AC50): `Chờ` |
| Q-57 | MỘT PHẦN | P7 → A7 | "Thử lại tối đa 3 lần" tính thế nào (BR11): GA-29 |
| Q-58 | KHÔNG CHẶN | P7 → A7 / B7 | Làm rõ Q-03: "mở cuộc" có là "mở kết quả" (BR17): GA-03 |
| Q-59 | CHẶN THỰC THI một phần | P8 → A8 | Độ phân giải thanh hạn mức / số câu BE: GA-32; không có → "chưa kiểm tầng BE" |
| Q-60 | KHÔNG CHẶN | P8 → A8 | "Chạy ngay" 2 máy ≤ 1 giây / "Chạy lại" 2 máy: assert Δ = số kết quả |
| Q-61 | KHÔNG CHẶN | P8 → B8 | Chip lịch trong link chia sẻ: GA-31 |

Q gửi BA / Dev / PM song song; trả lời sau → writer cập nhật case `Chờ` → đóng + tính phủ.

### 5.3 Rủi ro riêng của plan (RK-01…RK-13 xem INTAKE §10)

| # | Rủi ro | Mức | Giảm thiểu |
|---|---|---|---|
| RP-01 | **Chưa có môi trường rút ngắn chu kỳ + hạn mức nhỏ + kích push + fault-injection** → 171 case nhắc Q-18 (gồm các case "đến giờ") không chạy được; **gate `cross-service-e2e` không qua** | Cao | Q-18 gửi sớm; đợt A–B chạy trước; `Blocked (Chờ Q-18)` không đổi Expected; Hồng biết trước hệ quả với gate |
| RP-02 | **Spec DRAFT** (8 OQ chưa trả lời, Figma chưa có, mã lỗi trống, "5" tạm, BR17 đề xuất) → BR / AC / chữ đổi sau khi viết 8 part | Cao | GA có điều kiện (mục 1.4); ghi ngày đọc 17/11; rà lại khi file đổi; chữ UI dẫn nguyên văn "…" |
| RP-03 | **8 writer song song → lệch quy ước** (GA, Chờ / Blocked / ĐO & GHI, trùng BR9 / BR13 / BR16 / AC16–18) | Trung bình–Cao | Quy tắc sở hữu mục 1.3; parent rà chéo khi gộp (đếm AC 50, BR 18, ID không trùng, không tính phủ hai lần) trước review |
| RP-04 | **Hạn mức tiêu hao theo chi phí thật** (khung 5 giờ làm mới chậm; tài khoản T1 chỉ 3 câu) → vòng chạy kéo dài, ca tiêu hao không lặp | Cao | T7 + hạn mức nhỏ (#2); nhân bản theo nền tảng; ghi "T7 / T11 đã dùng"; không chạy ca tiêu hao song song trên cùng tài khoản |
| RP-05 | **Hard gate chỉ phủ qua UI** nếu không xem được BE / không có contract (chạy trùng, IDOR, push token sau đăng xuất) | Trung bình–Cao | So % trước-sau + máy 2 + push thật; tầng BE / API `Blocked`, **user chấp nhận ở exit** |
| RP-06 | **Thời gian / múi giờ** (UTC+7 vs máy, nửa đêm, biên tháng, năm nhuận) khó seed → flaky | Cao | GA-06 / GA-14; T6 / T12; Dev seed hoặc đổi giờ máy; ghi mốc giờ; ca mơ hồ ĐO & GHI |
| RP-07 | **Quyền thông báo OS 3 trạng thái × 3 hệ** khó tái lập (iOS chỉ hỏi 1 lần; Android 13+ từ chối 2 lần) | Trung bình–Cao | T8; reset quyền (cài lại app / xoá dữ liệu) giữa case; ĐO & GHI theo OS |
| RP-08 | **Cascade với US3 chưa chốt** (OQ2 US3, vòng BR7 ↔ BR16) → case US3 / US4 có thể mâu thuẫn; trùng case P8 với US3 | Trung bình–Cao | GA-09; quy tắc P8 chỉ phía lịch; rà `GONI-US3.md` khi gộp; INTAKE §4.4 |
| RP-09 | **Đa thiết bị / phiên đơn** (INTAKE-US3 Q-46) chưa rõ → nhóm 2 máy chặn | Trung bình | GA-15; `Blocked` nếu phiên đơn; ĐO & GHI |
| RP-10 | **Evidence ca đến giờ / push / màn khoá** (khó quay, phụ thuộc giờ) | Trung bình | Quay video từ lúc đặt lịch; ghi mốc giờ hai máy; ảnh % hạn mức trước-sau bắt buộc |
| RP-11 | **BR6 / BR11 / BR17 không AC** → Pass / Fail dựa diễn giải BR | Trung bình | Trace theo BR, nhóm A chỉ cho phần có chữ; GA-03, GA-06; Q-16 |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/GONI-US4.md` (Phase 3 xong; mã case `GNDL`; **486 case**, 8 part P1…P8 đã gộp; file part + `BRIEF.md` + ID-MAP ở `wiki/qa/test-cases/_parts-GONI-US4/`, ID-MAP `wiki/qa/test-cases/_parts-GONI-US4/ID-MAP.md` = đối chiếu ID part cũ → ID hiện hành)
- Review: `wiki/qa/reviews/REVIEW-GONI-US4.md` (89/100, pass; sửa 18/11)
- Test runs: `wiki/qa/test-runs/GONI-US4_*.md`
- Intake: `wiki/qa/intake/INTAKE-GONI-US4.md`
- AC-source: `tailieu/[GONI] US4 - Đặt lịch cho Goni.md`
- Tiền lệ / điểm giao: `wiki/qa/test-plans/TP-GONI-US3.md`, `wiki/qa/intake/INTAKE-GONI-US3.md`, `wiki/qa/test-cases/GONI-US3.md`
- Spec phụ thuộc: EPIC-SĐT final 19/10 (export (2)) — US7 (BR1, BR2, BR4, AC7–AC9, màn 16), US8 (Daft)
- Nguồn không kiểm được: Goni US1 · Figma G1–G13 · wireframe artifact claude.ai `3rCNMUEwiCTNz6eDRNz1D6` · bảng "Lịch mới" · màn "Tuỳ chỉnh…" / "Bỏ thay đổi?" · mã lỗi BE (cột trống)
- FEAT: **chưa tồn tại** — khi BA / orchestrator tạo `wiki/features/FEAT-<NNN>.md`, backfill `feature:` và tick row 4.4 "Test plan" (**không tick** lần này vì không có spine).

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-17 | QA (qa-test-planner) | Tạo test plan lần đầu (Phase 2) từ INTAKE-GONI-US4 + quyết định của Hồng 17/11/2026 (shift-left, giữ 3 hard gate data-integrity + security-test + cross-service-e2e, duyệt 18 GA có điều kiện, chia 8 part): scope black-box BR1…BR18 / AC1…AC50 / G1–G13 + vế không AC (BR6, BR11, BR17 …); out-of-scope dev-owned + §3 ngoài phạm vi + nội dung US1 / hàng F + layout / màu + tải đồng giờ; bảng 8 part (phạm vi sở hữu, dải ID 001–570, trần, flag / gate / dữ liệu / Q-GA) + quy tắc sở hữu chống trùng (BR9, BR13, BR16, AC16–18, BR18, BR12, BR7, BR8, BR3, BR4, BR14, BR15, deep link, hiển thị an toàn, đa thiết bị); GA-01…GA-18 kèm điều kiện áp; ma trận T0–T13 + đợt chạy A–E + ký hiệu dữ liệu; 12 phụ thuộc Dev / BA chặn thực thi; entry / exit (AC 50/50, BR 18/18, qua cả 3 hard gate, user chấp nhận phần BE / API `Blocked`, SCORING ≥ 85); RP-01…RP-11. Không có FEAT → bỏ verify claim, không tick §4.4. status Draft. |
| 2026-11-18 | QA (qa-test-planner) | Cập nhật plan sau Phase 3 + sửa review (REVIEW-GONI-US4 **SF-6**): **status Draft → Ready** (test design xong, review 89/100 pass, chưa thực thi). Mục 0: thêm quyết định Hồng 17/11 sau Phase 3 (duyệt GA-19…32, Q-33…61 đánh số chính thức, R1/R2/R3/R5 nhóm A blocking, P8 thêm 3 case, gộp theo quy tắc sở hữu 0 case bỏ) và 18/11 (sửa hết must/should-fix, thêm 3 case Edge [GNDL_484]–[GNDL_486]). Mục 1.3: ghi rõ dải ID part là **ID trước gộp**, thêm bảng ID hiện hành sau gộp (A1…A8 / B1…B8, 486 case) trỏ `ID-MAP.md`; thay ước lượng bằng số thực tế (486 = A 345 / B 141; Chờ toàn phần 29, một phần 25; 171 case nhắc Q-18; hard gate A data-integrity 78 · security-test 13 · cross-service-e2e 28). Mục 1.4: thêm GA-19…GA-32. Mục 5.2: thêm Q-33…Q-61 (part / ảnh hưởng). Cập nhật 3.4, 3.5 #1, 4.1 #7, 4.2 (kết quả review, GA-19…32), RP-01, mục 6. Không sửa test case / intake / review |
| 2026-11-18 | QA (qa-test-planner) | Sửa finding loop 1 `REVIEW-GONI-US4` (94/100, pass) **L1-5**: mục nguồn (dòng 16) spec US4 178 → **177 dòng** (`wc -l`, có newline cuối). Không đổi số case / scope |
