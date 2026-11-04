---
id: TP-EPIC-SDT-US12
feature: EPIC-SDT-US12 (không có FEAT spine — nguồn = US12 Outline Sprint 2 - Team Mobile, cập nhật 24/10/2026 + spec phụ thuộc EPIC-SĐT final 19/10 trong tailieu/)
caseCode: TMKG
createdBy: QA
createdAt: 2026-11-04
status: Ready          # Draft | Ready | Executing | Signed-off — Ready = design xong, CHƯA có build để chạy
lane: high-risk
platforms: [Android, iOS]
---

# TP-EPIC-SDT-US12: Test Plan — [EPIC Đăng ký/đăng nhập] US12 – Tạo mật khẩu lần đầu cho tài khoản Google (app mobile Gopany, Android + iOS)

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md` và không có `.project-config.yml` → config inline. AC-source =
> - `tailieu/[EPIC Đăng ký-đăng nhập] US12 - Tạo mật khẩu lần đầu cho tài khoản Google.md` (84 dòng, Outline 24/10/2026, **không** version / BA / trạng thái / nền tảng; trích `US12:<dòng>`): Scope §3 (US12:13-27), bảng màn 00 / 01 / 02 / 03 / 03a §5 (US12:40-44), **8 BR** §6 (US12:50-57), **13 AC** §7 (US12:63-75). §8 Open Questions trống (US12:77), §9 lịch sử trống (US12:79-83).
> - Ảnh: `wiki/qa/features/EPIC-SDT-US12/user-flow.png` (UF — Entry A trực tiếp / Entry B từ đổi SĐT) · `wiki/qa/features/EPIC-SDT-US12/wireframe.png` (WF:00 / 01 / 02 / 03 / 03a, khung iPhone).
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-EPIC-SDT-US12.md` — nguồn §1, BR §2.1, AC → BR §2.2, quy tắc không có AC §2.3, flag / lane §3, Đ-01…Đ-18 §4, môi trường + ma trận tài khoản G0–G9 §5, black-box vs cần Dev §6, hồi quy R1–R9 §7, Q-01…Q-16 §8, GA-01…GA-10 §9, RK-01…RK-12 §10. Plan này **không chép lại**, chỉ trỏ.
> - Spec phụ thuộc (EPIC-SĐT final 19/10, export (2)): Epic (`EPIC-SDT:`), US5 (`US5:`), US9 (`US9:`), US3 (`US3:`), US4 (`US4:`), US1 / US6, Bảng nội dung thông báo (`TB:`); câu đã chốt ở US4 / US9 (`US4-AS`, `US9-AS`) — **không hỏi lại** (INTAKE §1.3). Figma giao diện thật Gopany v1.1 = **nguồn không kiểm được** trong phiên.
>
> **Cách test (đã chốt):** file US12 trong `tailieu/` là bản hiện hành duy nhất; story khác chưa sửa theo US12 (US5 BR5 / AC18a, US9 BR6, Epic §3) = **spec chưa cập nhật** → GA / Q, không "thiếu file". Trục truy vết = **BR01…BR08**; AC01…AC13 gắn BR theo INTAKE §2.2. Quy tắc chỉ có ở BR / §3 / §5 mà không có AC (INTAKE §2.3: **BR08** không AC, BR01 "trạng thái thực tế", **bất biến bảo mật ngược của BR02**, BR03 vế loại trừ, BR06 vế "chưa đổi SĐT", nút Hủy / "‹" màn 03, icon mắt) → Trace theo BR hoặc `§5`, case thuộc **nhóm B (QA bổ sung)**.
>
> **Chuỗi UI:** dùng NGUYÊN VĂN US12: mục *"Tạo mật khẩu"* / *"Đổi mật khẩu"*; popup 02 *"Bạn chưa có mật khẩu"* + *"Vui lòng tạo mật khẩu để tiếp tục đổi số điện thoại."* + *"Hủy"* / *"Tạo mật khẩu"* (US12:42); màn 03 tiêu đề *"Tạo mật khẩu"*, ô *"Mật khẩu mới"* / *"Xác nhận mật khẩu mới"*, nút *"Hủy"* / *"Xác nhận"* (US12:43, GA-01); banner *"Tạo mật khẩu thành công."* (US12:44); lỗi AC12 *"Mật khẩu phải có 8-16 ký tự, bao gồm chữ hoa, chữ thường, số và ký tự đặc biệt."* (US12:74); lỗi AC13 *"Mật khẩu xác nhận không khớp."* (US12:75) — theo GA-06, câu khác cùng nghĩa (`TB` / US1 / US4) = bug câu chữ mức thấp + Note. Thông báo dùng chung Epic: *"Không có kết nối mạng. Vui lòng kiểm tra và thử lại."* (EPIC-SDT:125), *"Đã xảy ra lỗi. Vui lòng thử lại sau."* (EPIC-SDT:126), quy ước "chưa nhập đủ → nút mờ; đang gửi → loading, không gửi trùng" (EPIC-SDT:128).
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa` / `status.qa`, **KHÔNG tick FEAT §4.4**. Khi BA/orchestrator tạo FEAT → backfill `feature:` và tick row "Test plan".
>
> **Quyết định của Hồng sau gate high-risk (thường trực 2026-10-30, áp 2026-11-04):** tiếp Phase 2–3 shift-left, **không thu hẹp phạm vi**. Q MỘT PHẦN chỉ `Chờ` ở **phần chưa suy ra được** (Q-02, Q-03, Q-04, Q-16) → viết đủ bước + dữ liệu, Expected ghi `Chờ Q-nn`, **không tính phủ**. Q ảnh hưởng rộng (Q-01, Q-05, Q-06, Q-07, Q-09, Q-10, Q-12, Q-14) → **GA**, không Chờ. **Q-07 phần biên** (khoảng trắng / chữ có dấu / 64 ký tự — Epic #2 + US4 Q-31) = **oos** → GA-06 ĐO & GHI, không chờ BA. **Q-13** (công cụ Dev) chặn **thực thi**, không chặn thiết kế: case viết đủ, khi chạy chưa có công cụ → `Blocked (Chờ Q-13)`.
>
> Quy ước nhãn case: `Chờ Q-nn` = case viết đủ bước + dữ liệu, Expected ghi "theo US12 + giả định tạm (nếu có) + tên câu hỏi"; chưa đóng, **không tính vào AC coverage**. Case dùng giả định GA-xx ghi câu điều kiện ở cột Note. `ĐO & GHI` = quan sát và ghi, không Pass/Fail.

## 1. Scope

- **FEAT:** EPIC-SDT-US12 — tài khoản Google **chưa có mật khẩu** thấy mục *Tạo mật khẩu* thay *Đổi mật khẩu* ở menu Tài khoản (00); bấm bút đổi SĐT trên Thông tin tài khoản (01) → popup 02 *Bạn chưa có mật khẩu* (Hủy / Tạo mật khẩu); cả hai lối dùng **cùng** màn 03 chỉ có *Mật khẩu mới* + *Xác nhận mật khẩu mới* (không mật khẩu hiện tại), kiểm theo chính sách hiện có; thành công → banner *Tạo mật khẩu thành công.* **tại 03**, lối đổi SĐT sau đó về 01, lối trực tiếp kết thúc; từ đó tài khoản là "đã có mật khẩu": hiện *Đổi mật khẩu* (yêu cầu mật khẩu hiện tại) và đăng nhập được bằng email + mật khẩu (US12:3-5, :15-20, :50-57).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, regression, exploratory, a11y, perf-smoke (chỉ ĐO & GHI), security-test (black-box), trên **Android và iOS** (thiết bị thật); web Chrome chỉ để **đối chiếu** (BR08, GA-08). Gồm:

- **BR01…BR08** (US12:50-57), **AC01…AC13** (US12:63-75), bảng màn §5 (US12:40-44), UF (state-transition: menu 00 / bút 01 → [popup 02] → 03 rỗng → nhập dở (nút tắt) → lỗi → hợp lệ → đang gửi → 03a → {kết thúc · 01}), WF (chữ, nút, icon mắt, "‹").
- Quy tắc không có AC riêng (INTAKE §2.3): **BR08** đăng nhập email + MK (mở rộng SĐT + MK, Google vẫn vào — GA-07); **BR01 "trạng thái thực tế"** (G2 đặt MK qua US4, G4 email gộp Google → *Đổi*); **BR03 vế loại trừ** (thêm SĐT lần đầu không popup — có AC08); **BR06 vế cuối** (về 01 SĐT giữ số cũ, tự bấm bút lại → 09 với MK vừa tạo — GA-04); **Hủy / "‹" / Back / vuốt ở 03** (GA-03); icon mắt.
- **Bất biến bảo mật** (hard gate `security-test`, **GA-02**): tài khoản **đã có** mật khẩu không có đường nào bị thay mật khẩu mà không qua mật khẩu hiện tại — 2 thiết bị cùng mở 03, US4 đặt MK trong lúc app mở 03, Xác nhận lần 2 ở 03a, Back về 03, kill / khôi phục app, route / deep link, gọi thẳng API (nếu có contract) — nhóm **N6** (mục 1.5-f).
- **E2E đa hệ** (`cross-service-e2e`): app ↔ BE ↔ Keycloak ↔ Google IdP — tạo trên app → đăng nhập email / SĐT + MK trên thiết bị khác và web, Google vẫn vào, đổi SĐT bằng MK vừa tạo (US5 AC12–AC17).
- **Hồi quy** R1–R9 (nhóm **R**, mục 1.6); **exploratory + perf-smoke** (nhóm **X**, mục 2).

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — đồng bộ credential Keycloak, cờ "đã có MK" ở BE, idempotency của API tạo MK, thu hồi phiên phía server. QA **không lặp lại**; chỉ kiểm hệ quả quan sát được (menu Tạo / Đổi, đăng nhập được / không, phiên thiết bị khác) — với công cụ Dev ở Q-13.
- **US12 §3 "Out of Scope"** (US12:24-27): đổi chính sách mật khẩu (chỉ kiểm chính sách **hiện có** — BR07 / GA-06); luồng Quên mật khẩu (chỉ hồi quy R5 + dùng để dựng G2); OTP và các bước khác của đổi SĐT (chỉ E2E nối tiếp ở N4 + hồi quy R2); luồng Đổi mật khẩu cho tài khoản đã có MK (chỉ so **baseline** R3 — Q-11).
- **Biên chính sách đang treo** (Q-07 phần oos → GA-06): khoảng trắng đầu / giữa / cuối, chữ có dấu, ô toàn khoảng trắng, nới lên 64 ký tự → **ĐO & GHI**, không Pass/Fail.
- **Web Gopany:** không viết case chức năng web cho Tạo mật khẩu (GA-08); chỉ đăng nhập đối chiếu BR08 / R8 và quan sát web hiển thị Tạo / Đổi (ĐO & GHI).
- **Rủi ro sản phẩm "không xác thực lại / không thông báo bảo mật"** (Đ-18, Q-15, RK-05): test theo US12 (không OTP), **không** biến thành Pass/Fail; ghi để PO quyết.
- **Tài khoản chưa MK không phải Google** (được mời, dữ liệu cũ — Q-12 → GA-09): chỉ dùng tài khoản tạo bằng Google; case viết theo "trạng thái thực tế" để bổ sung sau.
- **MOBILE_CHUNG MB_01–MB_32** (`qa-testcase-mobile/skill.md` §6): tham chiếu, không viết lại (R9).

### 1.3 Nhóm test (chiến lược thiết kế)

Mỗi BR/AC thuộc **đúng một** nhóm chính; tham chiếu chéo ghi ở cột "Ghi chú" / mục 1.5. Số case là **ước lượng** (qa-test-case-writer chốt). Hành vi hai nền tảng **giống nhau** ở phần lớn US12 → **một case chạy trên cả iOS và Android** (Note ghi "chạy 2 nền tảng"); **tách dòng theo nền tảng** chỉ khi hành vi / thao tác khác (Back hệ thống Android ↔ vuốt cạnh iOS, Strong Password iOS ↔ Google Password Manager, VoiceOver ↔ TalkBack, đăng nhập Google iOS chỉ tài khoản đã có). `Chờ` = số case ước lượng ở trạng thái `Chờ Q-nn`. Cột **TK** = số **tài khoản Google tươi chưa MK** bị tiêu mỗi vòng (mỗi lần tạo thành công = 1 tài khoản "cháy" vĩnh viễn — mục 3.2).

> **Đặt tên nhóm (chốt từ HB-027, đúng TP-EPIC-WS-US1 / TP-G034 / TP-CRNR):** nhóm chức năng **N1…N7**; **R = hồi quy** (R1–R9); **X = exploratory + perf-smoke**.

| Nhóm | Tên | BR | AC | Kỹ thuật thiết kế | Q / GA liên quan | Ước lượng (≈ Chờ) | TK |
|---|---|---|---|---|---|---|---|
| **N1** | Hiển thị mục *Tạo* / *Đổi mật khẩu* theo trạng thái mật khẩu | BR01 | 01, 07, 10 | **Decision table** tài khoản G0–G9 × thời điểm (ngay sau tạo / sau kill / sau đăng nhập lại / đổi workspace) × nền tảng (mục 1.5-a); âm tính "không có cả hai mục"; vị trí mục thứ 2 menu 00 | Q-02 (a) (phần thiết bị khác → N6), Q-06 (b), Q-10 → GA-08, Q-11, Q-12 → GA-09 | ~12 (≈0) | 0 (dòng G3 chạy trên tài khoản N4 vừa tạo) |
| **N2** | Popup 02 trong luồng đổi SĐT, Hủy, thêm SĐT lần đầu | BR03 | 02, 03, 08 | **Điều kiện tiên quyết** bút SĐT hiện (GA-05); EP tài khoản bấm bút {G1 chưa MK, G2 / G5 / G9 có MK}; state popup (mở → Hủy / Tạo mật khẩu / Back / chạm ngoài); thêm SĐT lần đầu G0 không popup (mục 1.5-b) | **Q-05 → GA-04**, **Q-06 → GA-05**, Q-12 → GA-09 | ~12 (≈0) | 0 (AC08 biến G0 → G1, dùng tiếp cho N4) |
| **N3** | Màn 03: hiển thị, thoát, trạng thái nút, validation, lỗi gửi | BR02, BR04, BR07 | 04, 05, 11, 12, 13 | So sánh màn 03 từ **hai lối** (BR04); **state** nút Xác nhận (AC11); **boundary** độ dài 7 / 8 / 16 / 17; **EP** thiếu từng loại ký tự; khớp / không khớp; thoát GA-03; mạng / lỗi hệ thống / double-tap; biên oos ĐO & GHI (mục 1.5-c) | Q-01 → GA-03, Q-07 → GA-06 (oos), Q-14 → GA-01, **Q-16**, Q-13 (fault-injection) | ~32 (≈1) | 4 (double-tap ×2, mất mạng → gửi lại thành công ×1, response rớt ×1) |
| **N4** | Thành công 03a + điều hướng theo lối vào, tiếp tục đổi SĐT | BR06 | 06, 09 | **Happy path** 2 lối × 2 nền tảng (ghép MK biên 8 / 16 hợp lệ); thứ tự "banner trước, rồi 01" (video); SĐT giữ số cũ; **E2E** bút lại → 09 với MK vừa tạo → OTP → số mới (GA-04) (mục 1.5-d) | **Q-04**, Q-05 → GA-04, Q-06 → GA-05 | ~12 (≈2) | 5 (trực tiếp ×2, đổi SĐT ×2, G6 ×1) |
| **N5** | Sau khi tạo: Đổi mật khẩu đòi MK hiện tại, đăng nhập email / SĐT + MK, Google, phiên | BR05, BR08 | — (vế "luồng đổi MK hiện có" của AC06 / AC10 viết ở đây) | **E2E** đăng xuất → đăng nhập email + MK / SĐT + MK (Android, iOS, web) + Google; Đổi mật khẩu theo **baseline** (Q-11); phiên thiết bị hiện tại / khác / web; tài khoản đang khóa (mục 1.5-e) | **Q-03**, Q-08, Q-09 → GA-07, Q-10 → GA-08, Q-11 | ~11 (≈2) | 1 (G7) |
| **N6** | **Security hard gate** — không đường nào thay MK của tài khoản đã có MK; trạng thái lấy từ server | — (BR01 + BR02 vế ngược + BR05, nhóm B) | — | **Ma trận bề mặt × tài khoản** S1–S11 (mục 1.5-f): 2 thiết bị, US4 xen ngang, 03a Xác nhận lần 2, Back về 03, kill trong loading, khôi phục route, deep link, API; mọi ca assert **BẤT-BIẾN-MK** | **Q-02 → GA-02**, Q-03, **Q-13** (#3, #4, #5), Q-16, Q-15 (rủi ro) | ~15 (≈3) | 5 (S2 ×2, S4 ×1, S7 ×2) |
| **N7** | Nền tảng & a11y | — (§5, WF) | — | Bảng hành vi × {Android 3 nút, Android cử chỉ, iOS} ở 02 / 03 / 03a; bàn phím (Next / Done, che nút màn nhỏ); autofill Strong Password / Google Password Manager; dán; chụp / ghi màn hình; xoay, cỡ chữ lớn, dark mode; **a11y** VoiceOver / TalkBack (mục 1.5-g). MOBILE_CHUNG tham chiếu | Q-01 → GA-03, **Q-18 → GA-11**, **Q-19**, **Q-20**, EPIC-WS-US1 Q-27 (dark mode / xoay — trả lời dùng chung app) | ~12 (≈0) | 3 (a11y banner lối đổi SĐT ×2, autofill ×1) |
| **R** | Hồi quy R1–R9 | — | — | Mục 1.6; R1 / R2 / R3 / R4 chạy lại sau mỗi lần Dev sửa | Q-06, Q-11, Q-13 (#9) | ~14 (≈0) | 0 (+ dựng G2 bền 1 lần — mục 3.2) |
| **X** | Exploratory / perf-smoke | — | — | Charter X1–X10 + PS-01…PS-03 (mục 2, ĐO & GHI) | Q-04 (a), Q-13 (#9), Q-16, GA-12 | ~10 charter + 3 PS (không đếm AC) | ~3 |

**Tổng ước lượng ≈ 120 case (khoảng 105–135) + ~10 charter X + 3 PS, trong đó ≈ 8 `Chờ`** (N3 1 + N4 2 + N5 2 + N6 3). Chờ theo Q: Q-02 ≈ 3, Q-03 ≈ 2, Q-04 ≈ 2, Q-16 ≈ 1. **Case cần công cụ Dev (Q-13) ≈ 7** (response rớt / 5xx ≈ 2, route / deep link ≈ 1, API ≈ 1, rút ngắn khóa G7 ≈ 1, xem trạng thái MK / phiên phía server làm bằng chứng S2 / S4 ≈ 2) — viết đủ, **không** tính vào Chờ, khi chạy chưa có công cụ → `Blocked (Chờ Q-13)`. **Tài khoản Google tươi ≈ 21 / vòng (gộp tối đa ≈ 16)** (mục 3.2).

**Đếm cấu trúc:** 8 BR = N1 1 (BR01) + N2 1 (BR03) + N3 3 (BR02, BR04, BR07) + N4 1 (BR06) + N5 2 (BR05, BR08) = **8**. 13 AC = N1 3 (AC01, 07, 10) + N2 3 (AC02, 03, 08) + N3 5 (AC04, 05, 11, 12, 13) + N4 2 (AC06, 09) = **13**. Ghi chú đếm: **AC07** đếm ở N1 (vế "hiển thị Đổi mật khẩu"); vế "thực hiện đổi SĐT → giữ luồng, không popup" viết ở N2 (P6). **AC10** đếm ở N1 (vế hiển thị); vế "áp dụng luồng đổi MK hiện có" viết ở N5 (E5, so baseline Q-11). **AC06** đếm ở N4; vế cuối "hiển thị lại → Đổi mật khẩu" chạy ở N1 D6 trên cùng tài khoản. **AC04** đếm ở N3 (cả hai lối); thao tác bấm *Tạo mật khẩu* trên popup nằm ở N2 P5. **BR02** đếm ở N3 (màn 03 + nút Xác nhận + không MK hiện tại); vế "mục chức năng *Tạo mật khẩu*" kiểm ở N1. **BR05** đếm ở N5; vế "chuyển trạng thái" hiển thị kiểm ở N1 D6 / D7. **N6** không có AC / BR riêng — mọi case Trace `BR01, BR02, BR05` nhóm B (bất biến suy ra, GA-02). **BR08 không có AC** → phủ bằng N5 E1–E4 (nhóm B, Blocking).

### 1.4 Giả định minh bạch (theo quyết định thường trực 2026-10-30)

GA-01…GA-10 giữ nguyên INTAKE §9 (không chép lại câu chữ, chỉ nêu phạm vi + điều kiện số phủ). **GA-11, GA-12 là giả định mới của plan.**

| GA | Từ Q | Giả định áp trong plan + case (rút gọn) | Điều kiện số phủ |
|---|---|---|---|
| **GA-01** | Q-14 | Nút thực hiện màn 03 = *"Xác nhận"* (BR02, AC04, §5, WF, UF) | N3 hiển thị, mọi case bấm nút ở N3 / N4 / N6 (đổi chữ, không đổi luồng) |
| **GA-02** | Q-02 | **BẤT-BIẾN-MK**: tài khoản đã có MK không bị thay MK qua bất kỳ đường "tạo" nào — MK đang có vẫn đăng nhập được, chuỗi vừa nhập **không** đăng nhập được, menu là *Đổi mật khẩu*. Vi phạm = **Critical bảo mật**. Thông báo / màn đích `Chờ Q-02` | **Toàn bộ N6**; N3 response rớt (Q-16) |
| **GA-03** | Q-01 | Hủy = "‹" = Back Android = vuốt iOS ở 03: không tạo, không hỏi xác nhận, về màn đã mở 03 (lối 00 → menu Tài khoản; lối 02 → 01, popup đóng); mở lại 03 → hai ô trống | N3 nhóm thoát, N7 bảng điều hướng |
| **GA-04** | Q-05 | Popup 02 bật **khi bấm bút SĐT trên 01**, không mở 09; Hủy → ở lại 01; sau tạo về 01, SĐT giữ số cũ; người dùng **tự bấm bút lại** → 09 có ô MK hiện tại → MK vừa tạo → OTP | N2 P1–P5, N4 H3 / H6 / H7, AC02 / AC03 / AC09 |
| **GA-05** | Q-06 | US12 **thay** US5 BR5 + AC18a cho đổi SĐT: bút SĐT hiện với mọi tài khoản có SĐT; Google chưa MK → popup 02; Google đã có MK → 09. Build còn ẩn bút → **bug chặn** lối đổi SĐT, không tự đổi Expected | **Toàn bộ lối đổi SĐT**: N2 P0–P6, N4 H3–H7, N7 a11y popup / banner, AC02 / AC03 / AC09 |
| **GA-06** | Q-07 (biên **oos**) | Quy định = US4 Q-26: 8–16 ký tự, đủ chữ hoa, chữ thường, số, ký tự đặc biệt; Expected = **nguyên văn** AC12 / AC13; "chưa nhập đủ" = ít nhất 1 ô rỗng (cả hai ô ≥ 1 ký tự → nút bật). Biên khoảng trắng / chữ có dấu / toàn khoảng trắng / > 16 lên 64 → **ĐO & GHI** | N3 AC11 / AC12 / AC13 / biên oos |
| **GA-07** | Q-09 | BR08 assert **email + MK** (mọi tài khoản) và **SĐT + MK** (tài khoản có SĐT — US3 BR2) trên Android, iOS, web; **Google vẫn đăng nhập được** (US9 BR6) | N5 E1–E4, N4 H6 (đăng nhập số mới + MK) |
| **GA-08** | Q-10 | Phạm vi nghiệm thu = Android + iOS; web chỉ đối chiếu đăng nhập (BR08) và ĐO & GHI hiển thị Tạo / Đổi trên web | N1 D12, N5 E2, R8 |
| **GA-09** | Q-12 | "Chưa có MK" chỉ dùng tài khoản **tạo bằng Google** (G0, G1, G6, G7, G8) | N1, N2, N3, N4 |
| **GA-10** | (automation) | Regression **manual** trên thiết bị thật; đánh dấu `Automation candidate` cho ca ổn định; không code automation tới khi có stack mobile | R, mục 3.4 |
| **GA-11** *(mới)* | Q-18 | a11y: VoiceOver / TalkBack **đọc được nhãn** popup 02 (tiêu đề, nội dung, 2 nút), 2 ô (kèm "bắt buộc"), icon mắt (kèm trạng thái), nút Xác nhận tắt ("đã tắt" / "dimmed"), lỗi dưới ô, banner 03a **trước** khi chuyển về 01; vi phạm = finding mức **Usability**, **không chặn sign-off** cho tới khi Q-18 chốt | N7 phần a11y (không tính AC) |
| **GA-12** *(mới, không cần Q — US12 không có yêu cầu hiệu năng)* | — | Perf-smoke chỉ **ĐO & GHI**: thời gian Xác nhận → banner, thời lượng banner trước khi về 01, thời gian hiển thị mục Tạo / Đổi khi mở menu; **không Fail** theo ngưỡng | X PS-01…PS-03 |

Nếu BA/Dev trả lời khác một giả định → rà lại toàn bộ case đã tính phủ thuộc các nhóm ở cột phải, vai test data và số liệu **trước** sign-off.

### 1.5 Thiết kế theo nhóm

**(a) N1 — Decision table mục Tạo / Đổi (BR01 US12:50, AC01 US12:63, AC07 US12:69, AC10 US12:72; §5 màn 00 US12:40; §3 US12:20).** Điều kiện: C1 trạng thái MK phía server {chưa · đã qua US12 · đã qua US4 · có từ đăng ký} · C2 cách đăng nhập hiện tại {Google · email + MK · SĐT + MK} · C3 thời điểm mở menu {lần đầu · ngay sau tạo không đăng xuất · sau kill app · sau đăng xuất / đăng nhập lại · sau đổi workspace}. Kỳ vọng = mục ở **vị trí thứ 2** menu 00 (WF:00) là *Tạo mật khẩu* **hoặc** *Đổi mật khẩu* — **không bao giờ cả hai, không bao giờ thiếu cả hai**; bấm → đích.

| # | Tài khoản | C1 | C3 | Kỳ vọng | Nguồn | Ghi chú |
|---|---|---|---|---|---|---|
| D1 | G0 | chưa | lần đầu | *Tạo mật khẩu*; bấm → màn 03 (N3) | AC01, US12:40 | 2 nền tảng (iOS: Google đăng nhập tài khoản đã tạo trên Android / Web — US9:59) |
| D2 | G1 | chưa | lần đầu | Như D1 | AC01 | |
| D3 | G6 (Google Workspace) | chưa | lần đầu | Như D1 | AC01, GA-09 | Chỉ khi có tenant test (Q-17) |
| D4 | G7 (đang khóa MK) | chưa | lần đầu | Như D1 (khóa không đổi hiển thị) | BR01 | Dev rút ngắn khóa (Q-13 #7) |
| D5 | G2 (Google, MK qua US4) | đã qua US4 | lần đầu | *Đổi mật khẩu*; bấm → luồng Đổi **như baseline** | BR01 "thực tế" (nhóm B), Đ-11 | Baseline Q-11 |
| D6 | G3 | đã qua US12 | **ngay sau tạo**, không đăng xuất | *Đổi mật khẩu* | AC06 vế cuối, AC10 | Chạy trên tài khoản N4 vừa tạo |
| D7 | G3 | đã qua US12 | sau kill app; sau đăng xuất → đăng nhập lại (Google / email + MK) | *Đổi mật khẩu* | BR05, US12:20 | |
| D8 | G4 (email gộp Google) | có từ đăng ký | đăng nhập bằng **Google** | *Đổi mật khẩu* | BR01 (nhóm B), US9:57 | |
| D9 | G5 (SĐT có MK) | có từ đăng ký | lần đầu | *Đổi mật khẩu* | AC07 | |
| D10 | G9 (form cũ) | có | lần đầu | *Đổi mật khẩu* | AC07 | |
| D11 | G3 | đã qua US12 | đổi sang workspace khác rồi mở Tài khoản | *Đổi mật khẩu* (MK cấp tài khoản) | BR01 | ĐO & GHI phần đa workspace (không flag multi-tenant) |
| D12 | G0 / G3 trên **web** | — | — | Web hiển thị Tạo / Đổi ra sao → **ĐO & GHI** | GA-08 | Không Pass/Fail |

Âm tính mọi dòng: không có đồng thời *Tạo* và *Đổi*; các mục khác của menu không đổi (R1). Hiển thị **ngay** trên thiết bị khác khi trạng thái đổi nơi khác → N6 S11 (Q-02 a).

**(b) N2 — Popup 02 & thêm SĐT lần đầu (BR03 US12:52, AC02 US12:64, AC03 US12:65, AC08 US12:70; §5 01 / 02 US12:41-42; WF:01 → 02; GA-04, GA-05).**
- **P0 tiên quyết (smoke, chạy đầu tiên trên build):** G1 mở 01 → dòng SĐT "Đã xác thực" có **bút sửa** (GA-05). Không có → log bug chặn (RK-04), đánh `Blocked` P1–P5 + N4 H3–H7; vẫn chạy lối trực tiếp.
- **P1** G1 bấm bút → popup 02 trên nền 01 làm mờ: icon "!", tiêu đề / nội dung / 2 nút **nguyên văn** (AC02); **không** mở màn 09.
- **P2** Hủy → popup đóng, **ở lại 01**, SĐT không đổi; mở menu 00 vẫn *Tạo mật khẩu*; đăng nhập email + MK bất kỳ vẫn sai (`US3:78`) ⇒ không tạo (AC03).
- **P3** Hủy rồi bấm bút lại n lần → popup lại mỗi lần, không cộng dồn / không lỗi.
- **P4** Popup đang mở: Back hệ thống Android (3 nút / cử chỉ), chạm ngoài popup, vuốt iOS → **ĐO & GHI** (không đặc tả; nhóm B); bất biến: không tạo, không mở 09.
- **P5** Bấm *Tạo mật khẩu* → màn 03 (assert đích ở N3 AC04 lối 02).
- **P6** G2 / G5 / G9 bấm bút → **màn 09** có ô MK hiện tại như hiện tại, **không** popup (AC07 vế đổi SĐT; BR03 âm tính).
- **P7** G0 (chưa SĐT) bấm *Thêm số điện thoại* → màn chỉ ô SĐT → OTP → thêm thành công; **không** popup, **không** yêu cầu MK (AC08, `US5:63`, `US5:88`). Tài khoản thành **G1** → dùng tiếp cho N4 lối đổi SĐT (tiết kiệm).
- **P8** G0 thêm SĐT, bỏ ngang (Back) giữa chừng → không popup; quay lại 01 SĐT vẫn trống.
- Dòng email Google không có bút (R2).

**(c) N3 — Màn 03 (BR02 US12:51, BR04 US12:53, BR07 US12:56, AC04 US12:66, AC05 US12:67, AC11 US12:73, AC12 US12:74, AC13 US12:75; §5 03 US12:43; WF:03; GA-01, GA-03, GA-06).** Dùng tài khoản **dùng lại** G0r / G1r cho mọi case **không** gửi dữ liệu hợp lệ.
- **Hiển thị (AC04, BR02, BR04):** từ lối 00 và lối 02 → **cùng** màn: tiêu đề *Tạo mật khẩu*, "‹", 2 ô có nhãn + `*`, icon khoá, icon mắt, helper (chữ thực tế ĐO & GHI — Đ-08), nút *Hủy* / *Xác nhận* (GA-01); **không** có ô / nhãn *Mật khẩu hiện tại*; hai ô rỗng, ẩn ký tự mặc định. 1 case / lối.
- **Icon mắt:** bấm → hiện ký tự, bấm lại → ẩn; mỗi ô độc lập; giá trị giữ nguyên khi đổi chế độ.
- **AC11 state nút (GA-06):** cả 2 rỗng → tắt · chỉ ô 1 → tắt · chỉ ô 2 → tắt · cả 2 ≥ 1 ký tự (kể cả không hợp lệ) → bật · xoá hết 1 ô → tắt lại. Không hiện thông báo chữ khi nút tắt (EPIC-SDT:128).
- **Boundary độ dài** (chuỗi đủ 4 loại ký tự, 2 ô khớp): **7** → lỗi AC12 dưới ô *Mật khẩu mới* · **8** / **16** → hợp lệ (**tạo thật** ở N4, không chạy trên tài khoản dùng lại) · **17** → lỗi AC12. Gõ quá 16: ô chặn nhập hay cho nhập rồi báo lỗi → ĐO & GHI.
- **EP thiếu loại** (10 ký tự, khớp): thiếu chữ hoa · thiếu chữ thường · thiếu số · thiếu ký tự đặc biệt → lỗi AC12 **và** không tạo (menu vẫn *Tạo*). Nếu FE cho qua nhưng BE từ chối với câu khác (helper WF:03 "chữ cái" — RK-06) → bug, Note ghi câu thực tế.
- **Không khớp (AC13):** lệch 1 ký tự cuối; lệch hoa / thường → lỗi *"Mật khẩu xác nhận không khớp."* dưới ô *Xác nhận mật khẩu mới*; MK mới hợp lệ + xác nhận rỗng → nút tắt (AC11). MK mới **không hợp lệ** + không khớp → AC12 phải hiện; AC13 có hiện cùng lúc → ĐO & GHI.
- **Sửa lỗi:** sửa ô về hợp lệ / khớp → lỗi tương ứng biến mất (không gửi). Lỗi hiện khi gõ / rời ô / bấm Xác nhận → ĐO & GHI (Q-07 c).
- **AC05 "không ghi nhận thành công":** sau mỗi lần bị lỗi → ở lại 03, không banner; menu vẫn *Tạo*.
- **Biên oos (GA-06, ĐO & GHI):** `Gopany @12` (khoảng trắng giữa), ` Gopany@12`, `Gopany@12 ` (đầu / cuối), `Gópany@12` (có dấu), 8 khoảng trắng, emoji, chuỗi 64 ký tự. Ghi: nút bật?, câu lỗi?, có tạo được không (nếu tạo được → **tiêu TK**, chỉ thử 1 chuỗi / vòng trên tài khoản tươi, ghi vào X).
- **Thoát (GA-03):** Hủy · "‹" · Back Android (3 nút + cử chỉ) · vuốt cạnh iOS — × lối 00 (→ menu Tài khoản) và lối 02 (→ 01, popup **không** tự mở lại); đã nhập dữ liệu → không hỏi xác nhận; mở lại 03 → ô trống; menu vẫn *Tạo*. Hủy khi đang loading → ĐO & GHI (Q-01 d).
- **Gửi & mạng (BR07, EPIC-SDT:125-128):** (i) tắt mạng → bấm Xác nhận → *"Không có kết nối mạng. Vui lòng kiểm tra và thử lại."*, ở lại 03, chưa tạo (menu *Tạo*); bật mạng → bấm lại → thành công, **đúng 1** lần tạo (MB_16 pattern) — **tiêu 1 TK**; (ii) đang gửi → nút loading, double-tap / bấm liên tục → chỉ 1 request, 1 banner (video; **tiêu TK** mỗi nền tảng); (iii) BE 5xx (Dev fault-injection Q-13) → *"Đã xảy ra lỗi. Vui lòng thử lại sau."*, chưa tạo; (iv) **response rớt** sau khi BE đã tạo → app báo gì, thử lại thì sao → `Chờ Q-16`, BẤT-BIẾN-MK tính phủ (MK lần 1 đăng nhập được, lần thử lại không ghi đè) — Dev #3 / proxy.

**(d) N4 — Thành công 03a & điều hướng (BR06 US12:55, AC06 US12:68, AC09 US12:71; §5 03a US12:44; WF:03a; UF).** Mọi ca **tiêu 1 TK**; quay **video** từ lúc bấm Xác nhận.
- **H1 lối trực tiếp** (G0; Android dùng MK-8, iOS dùng MK-16 — đổi chéo ở vòng 2): Xác nhận → loading → banner *"Tạo mật khẩu thành công."* **trên màn 03** (AC06); **không** điều hướng sang 01 (BR06 "không áp dụng điều hướng này"); thiết bị vẫn đăng nhập. 1 case / nền tảng.
- **H2 lối trực tiếp — màn đích** sau banner (ở lại 03 / về menu 00 / về workspace; ✕ banner làm gì; ô còn giá trị) → `Chờ Q-04 (b)`. Chú thích WF "cả hai cách … về màn 01" trái BR06 (Đ-03): nếu build về 01 → ghi Note, **không** Fail tới khi Q-04 chốt.
- **H3 lối đổi SĐT** (G1 dựng từ N2 P7): Xác nhận → banner tại 03 **trước**, **sau đó** mới ở 01 (AC09 — không được về 01 rồi mới hiện banner); 01 đúng tài khoản, **SĐT giữ số cũ** + "Đã xác thực" (BR06 vế cuối); thiết bị vẫn đăng nhập. 1 case / nền tảng.
- **H4** thời lượng banner, tự chuyển hay sau ✕ → **ĐO & GHI** (Q-04 a → PS-02).
- **H5** trong lúc banner hiển thị: hai ô / Hủy / Xác nhận có khoá / ẩn; Back hệ thống làm gì → `Chờ Q-04 (c)`. Bấm Xác nhận lần 2 → N6 S5 (bất biến tính phủ ở đó).
- **H6 E2E tiếp đổi SĐT (GA-04, nối US5 AC12–AC17):** ở 01 bấm bút lại → **không** popup 02, mở 09 có ô MK hiện tại → nhập MK vừa tạo + SĐT mới → OTP → đổi thành công → đăng xuất → đăng nhập **SĐT mới + MK** (GA-07). 1 case / nền tảng, cùng tài khoản H3.
- **H7** ở 09 nhập **sai** MK hiện tại → lỗi như US5 AC14 (`US5:96`) (1 case, cùng tài khoản H3 trước H6).
- **H8** G6 Google Workspace lối trực tiếp (1 nền tảng) — chỉ khi có tenant (Q-17).
- Sau mỗi H1 / H3: chạy ngay **N1 D6** (menu *Đổi*) trên cùng tài khoản rồi chuyển sang N5 / N6 S5–S6.

**(e) N5 — Sau khi tạo (BR05 US12:54, BR08 US12:57; vế cuối AC06 / AC10; GA-07, GA-08).** Chạy trên tài khoản G3 từ N4 (không tiêu thêm).
- **E1** đăng xuất → đăng nhập **email + MK vừa tạo** trên Android và iOS → vào đúng tài khoản, đúng workspace (BR08). 1 case / nền tảng.
- **E2** **web** Chrome: email + MK → vào được (GA-08).
- **E3** tài khoản có SĐT (G3 từ lối đổi SĐT): đăng nhập **SĐT + MK** (GA-07, US3 BR2 `US3:54`).
- **E4** đăng xuất → **Google** vẫn đăng nhập đúng tài khoản (US9 BR6 `US9:61`); trạng thái vẫn *Đổi*.
- **E5 Đổi mật khẩu (BR05, AC10 vế luồng):** bấm *Đổi mật khẩu* → màn / luồng **giống baseline** (Q-11; native hay web ghi rõ) có ô **mật khẩu hiện tại**; nhập MK vừa tạo đúng + MK mới → đổi thành công → đăng nhập bằng MK mới, MK cũ hết hiệu lực; nhập sai MK hiện tại → lỗi như baseline.
- **E6** phiên **thiết bị hiện tại** sau tạo: vẫn đăng nhập (đã assert ở H1 / H3 — AC09 ngầm định); nếu bị đá ra → bug (RK-03), Note Q-03.
- **E7** phiên **thiết bị khác** (app 2 đang đăng nhập Google) và **web** sau khi tạo: giữ hay bị đăng xuất ở lần gọi API kế tiếp → `Chờ Q-03` (2 case: app, web). Chạy chung tài khoản với N6 S2.
- **E8** G7 (Google chưa MK đang bị khóa đăng nhập MK) tạo MK → đăng nhập email + MK ngay → **ĐO & GHI** (Q-08); cần Dev rút ngắn khóa (Q-13 #7).
- Khóa 5 lần với MK mới + Google vẫn vào trong thời gian khóa → R4; Quên MK sau khi đã tạo → R5.

**(f) N6 — Security hard gate (BR01 US12:50, BR02 vế "không MK hiện tại" US12:51, BR05 US12:54 — nhóm B; GA-02).** Mọi ca kết thúc bằng kiểm **BẤT-BIẾN-MK**: (1) MK đang có đăng nhập được (email + MK, trên thiết bị / web khác); (2) chuỗi vừa nhập trong ca **không** đăng nhập được; (3) menu là *Đổi mật khẩu* sau khi mở lại; (4) nếu Dev có (Q-13 #3) — trạng thái MK / thời điểm đổi credential phía server không đổi. Mỗi ca dùng **chuỗi MK khác nhau** cho từng thiết bị (MK-A / MK-B).

| # | Bề mặt | Tài khoản | Kỳ vọng tính phủ | `Chờ` | Công cụ / TK |
|---|---|---|---|---|---|
| S1 | Menu / bút SĐT của tài khoản đã có MK | G2, G3, G4, G5, G9 | Không mục *Tạo*, không popup 02 — **đã phủ** ở N1 D5–D10, N2 P6 | — | — |
| S2 | **2 thiết bị**: B mở sẵn 03 (lối 00) và nhập MK-B; A tạo xong MK-A; B bấm Xác nhận | G8 (A Android, B iOS; đảo vai ở case 2) | **Không ghi đè**: BẤT-BIẾN-MK với MK-A; MK-B không đăng nhập được | Thông báo / đích của B `Chờ Q-02 (b)` | 2 TK; quan sát phiên B / web cho N5 E7 |
| S3 | B đang để menu 00 hiện *Tạo mật khẩu* (mở trước khi A tạo) → bấm | G8 (cùng S2, trước khi B Xác nhận) | Nếu mở được 03 và Xác nhận → BẤT-BIẾN-MK | Có mở được 03 hay bị chặn / menu tự đổi `Chờ Q-02 (a)` | 0 |
| S4 | App đang mở 03 (G0); trên **web** dùng **Quên mật khẩu** (US4) đặt MK-W; quay lại app bấm Xác nhận MK-B | G0 | BẤT-BIẾN-MK với MK-W; MK-B không đăng nhập được; app có thể bị đăng xuất theo US4 (`US4:62`) — ghi | Thông báo nếu app còn phiên `Chờ Q-02 (b)` (gộp ca S2) | 1 TK |
| S5 | **03a**: sau banner (lối trực tiếp, nếu còn ở 03 — WF:03a) sửa 2 ô thành chuỗi khác → bấm Xác nhận lần 2 | G3 (từ N4 H1) | Nút khoá / ẩn → pass (ghi); bấm được → BẤT-BIẾN-MK với MK lần 1 | — | 0, 2 nền tảng |
| S6 | Lối đổi SĐT: về 01 → Back / vuốt → có quay lại 03 không; nếu có → Xác nhận chuỗi khác | G3 (từ N4 H3) | Không quay lại được 03 với nút gửi dùng được, **hoặc** BẤT-BIẾN-MK | — | 0, 2 nền tảng |
| S7 | **Kill app trong lúc loading** sau bấm Xác nhận → mở lại → vào lại 03 (nếu menu còn *Tạo*) → Xác nhận chuỗi khác | G0 | Trạng thái nhất quán: nếu lần 1 đã ghi nhận → menu *Đổi*, chuỗi 2 không ghi đè (BẤT-BIẾN-MK); nếu chưa → tạo bình thường, chỉ 1 MK có hiệu lực | — | 1 TK / nền tảng = 2 |
| S8 | Nền / kill ở 03 **chưa** bấm; Android "Don't keep activities" khôi phục màn | G0r | Không tạo; mở lại → ô trống hoặc khôi phục (ĐO & GHI); không có trạng thái "đã tạo" giả | — | 0 |
| S9 | **Route / deep link** mở thẳng màn Tạo khi tài khoản **đã có** MK | G3 | Không mở được màn Tạo **hoặc** Xác nhận bị từ chối + BẤT-BIẾN-MK | — | Dev xác nhận có route (Q-13 #5); không có route → NA, ghi lý do |
| S10 | **Gọi thẳng API tạo MK** (phát lại request thật từ HAR) bằng token tài khoản đã có MK | G3 | Không đổi MK (BẤT-BIẾN-MK); mã / dạng lỗi **không assert** | — | Chỉ khi Dev công bố / xác nhận request (Q-13 #4, #5) → chưa có = `Blocked`, **không** Chờ; `qa-api-test` |
| S11 | **Trạng thái từ server, không cache**: G8 đăng nhập 2 máy; A tạo; B (a) đóng / mở lại menu 00 không kill, (b) kill app → mở menu | G8 (cùng S2) | (b) *Đổi mật khẩu* — tính phủ; (a) | (a) `Chờ Q-02 (a)` | 0 |

Bằng chứng: video / screenshot cả 2 thiết bị kèm đồng hồ, lần đăng nhập thử MK-A / MK-B (thành công / thất bại), trạng thái MK + danh sách phiên phía server trước / sau (Q-13 #3), HAR cho S10. Không bịa endpoint. **Rủi ro sản phẩm không OTP / không thông báo bảo mật** (Q-15, RK-05) — **không** case Pass/Fail, ghi ở báo cáo.

**(g) N7 — Nền tảng & a11y (§5, WF; MOBILE_CHUNG tham chiếu).**
- **Bảng điều hướng × {Android 3 nút, Android cử chỉ, iOS}** tại popup 02 (P4), màn 03 (GA-03, cả 2 lối), 03a (H5), 01 sau khi về (S6): mỗi ô ghi đích thực tế; mâu thuẫn GA-03 → bug.
- **Bàn phím:** Next ở ô 1 chuyển sang ô 2; Done / Return ở ô 2 có gửi không → ĐO & GHI; bàn phím **không che** Hủy / Xác nhận trên iPhone SE / Android ≤ 5.5" hoặc cuộn tới được; chạm ngoài ẩn bàn phím.
- **Autofill / quản lý mật khẩu (Q-20):** iOS gợi ý *Strong Password* ở ô *Mật khẩu mới* — chấp nhận gợi ý (thường > 16 ký tự, có "-") → **AC12 phải hiện** nếu vượt quy định (tính phủ AC12 biến thể); Google Password Manager tự điền / đề nghị lưu sau khi tạo → ĐO & GHI (nếu gợi ý hợp lệ và tạo thành công → tiêu 1 TK). Dán vào 2 ô → được phép? ĐO & GHI.
- **Bảo mật hiển thị (Q-19):** chụp / ghi màn hình ở 03, app switcher che nội dung → ĐO & GHI (quyết định cách lấy evidence — mục 3.4).
- **Xoay** giữ giá trị + lỗi; **cỡ chữ lớn nhất** không vỡ helper / 2 nút ngang / popup 02; **dark mode** nếu app hỗ trợ (EPIC-WS-US1 Q-27 dùng chung) — tương phản nút Hủy hồng, lỗi đỏ.
- **a11y (GA-11):** VoiceOver / TalkBack — popup 02 nhận focus, đọc tiêu đề + nội dung + 2 nút; 2 ô có nhãn + "bắt buộc"; icon mắt có nhãn + trạng thái; nút Xác nhận tắt đọc "đã tắt"; lỗi dưới ô được đọc khi xuất hiện; **banner 03a được đọc trước khi chuyển về 01** (AC09 — tiêu 1 TK / nền tảng); thứ tự focus; vùng chạm ≥ 44 pt / 48 dp (ĐO & GHI).
- **Không viết lại** MB_01–MB_32 (thiết bị / OS / quyền / push / nền-foreground / nâng cấp) — mạng chung đã ở N3.

### 1.6 Ma trận hồi quy (nhóm R)

Nội dung chi tiết R1–R9 ở INTAKE §7; bảng dưới chỉ định ưu tiên + cách chạy.

| Mã | Nội dung | Spec đối chiếu | Ưu tiên | Ghi chú |
|---|---|---|---|---|
| **R1** | Menu Tài khoản (US5 màn 07 / WF:00): các mục khác không đổi nhãn / thứ tự so với **app hiện tại**; tài khoản có MK vẫn *Đổi mật khẩu* cùng vị trí | `US5:48`, WF:00, Đ-17 | Blocking | So ảnh chụp build trước US12 |
| **R2** | Thông tin tài khoản + đổi / thêm SĐT (US5): G5 / G9 bút → 09, sai MK `US5:96`; G0 *Thêm số điện thoại* → OTP; dòng email Google không bút | `US5:52`, `:63-64`, `:88`, `:94-96`, `:109` | Blocking | AC18a (Q-06): bút Google đã có MK hiện (GA-05) |
| **R3** | **Đổi mật khẩu hiện có** cho tài khoản có MK (G5 / G9): giống **baseline** | Không tài liệu — Q-11 | Blocking | Chụp baseline trên build trước US12 (Entry #6) |
| **R4** | Đăng nhập US3: G0 nhập email + MK bất kỳ → *"Email/số điện thoại hoặc mật khẩu không đúng."*; sau tạo vào được; sai 5 lần với MK mới → khóa; trong khóa Google vẫn vào | `US3:56`, `:58`, `:78` | Blocking | Chạy **cuối** trên 1 tài khoản G3 (khóa làm hỏng tài khoản cho ca khác) |
| **R5** | Quên mật khẩu US4 với email Google: vẫn chạy, đăng xuất mọi thiết bị; sau US4 menu *Đổi* (BR01); US4 trên G3 (đã tạo qua US12) vẫn đặt lại được | `US4:62`, `:64`, `:100` | Cao | Dựng G2 bền bằng chính ca này |
| **R6** | Đăng nhập Google US9 trước / sau tạo: đúng tài khoản, đúng workspace; iOS chỉ tài khoản đã có; G4 không bị chuyển "chưa MK" | `US9:57`, `:59`, `:61` | Cao | |
| **R7** | ChatGoni / hạn mức US7: tạo MK không đổi hạn mức / Pro; thêm SĐT vẫn mở hạn mức cao | EPIC-SĐT US7 | Thấp | ĐO trên tài khoản N4 |
| **R8** | Web: email + MK / SĐT + MK sau khi tạo trên mobile; Đổi mật khẩu trên web (nếu có) yêu cầu MK vừa tạo | GA-08 | Cao | `Automation candidate` (Playwright web) |
| **R9** | MOBILE_CHUNG (MB): nền / foreground, xoay, cỡ chữ, dark mode, nâng cấp từ bản cũ giữ đăng nhập — **tham chiếu** | `qa-testcase-mobile/skill.md` §6 | Thấp | Chạy bộ MB của build |

Chạy lại **R1, R2, R3, R4** sau **mọi** lần Dev sửa. Ứng viên `wiki/qa/regression-suite/` khi ổn định (GA-10: manual).

## 2. Test types áp dụng

Intake: `lane = high-risk`; flags `security-test` (**hard gate**), `regression-scope`, `cross-service-e2e` (flag, không châm gate — không có contract), `flaky-risk`. `testDepth` = Happy + Edge + Error đủ BR01…BR08 + AC01…AC13 + vế không AC × 2 nền tảng × 2 lối vào + security black-box + exploratory + a11y + regression.

| Type | Có? | Ghi chú |
|---|---|---|
| Acceptance (theo AC) | ✅ | Mỗi AC ≥ 1 case **không Chờ**, chạy trên **cả iOS và Android**; AC liên quan màn 03 (AC04, AC05, AC11–AC13) chạy ở **cả 2 lối** (BR04); nhóm N1–N4 |
| System / E2E | ✅ | **System:** decision table N1, state-transition màn 03 (N3 → N4), boundary / EP mật khẩu N3 trên thiết bị thật. **E2E** (`cross-service-e2e`): app → BE → Keycloak → đăng nhập email / SĐT + MK trên thiết bị khác + web, Google vẫn vào (N5); lối đổi SĐT → 09 với MK vừa tạo → OTP → số mới (N4 H6). Không Playwright cho app native |
| Security (black-box) | ✅ | Hard gate `security-test`: N6 S1–S11 — BẤT-BIẾN-MK qua 2 thiết bị / US4 xen ngang / 03a / Back / kill / route / API; S9 / S10 cần Dev (Q-13) → `Blocked`, không Chờ; "Chặn UI nhưng gọi API" (`qa-testcase-mobile` §5) |
| Regression | ✅ | `regression-scope`: R1–R9 (mục 1.6); R1–R4 sau mỗi lần sửa; manual (GA-10) |
| Exploratory | ✅ | high-risk + `flaky-risk`. Charter X: **X1** mất mạng / đổi Wi-Fi ↔ 4G đúng lúc Xác nhận; **X2** xuống nền / cuộc gọi / kill ở 03 và 03a; **X3** bấm Xác nhận liên tục + Hủy cùng lúc; **X4** 2 thiết bị khác nền tảng thao tác xen kẽ (popup 02 ở B khi A vừa tạo); **X5** đổi workspace rồi mở Tài khoản / bút SĐT; **X6** autofill, password manager, bàn phím bên thứ ba, dán; **X7** **app bản cũ (chưa US12) với BE mới**: Google chưa MK thấy gì ở menu / bút SĐT (Q-13 #9, RK-11); **X8** nâng cấp app từ bản cũ khi đang đăng nhập Google chưa MK; **X9** VoiceOver / TalkBack qua toàn luồng 2 lối; **X10** chuỗi mật khẩu lạ (zero-width, RTL, ký tự toàn chiều rộng) — ĐO & GHI |
| Accessibility (a11y) | ✅ | N7 mục 1.5-g: VoiceOver / TalkBack kiểm tay (không axe — app native); mức nghiệm thu theo **Q-18 / GA-11** (finding Usability, không chặn) |
| Perf-smoke | ✅ | **ĐO & GHI, không assert** (GA-12): **PS-01** thời gian Xác nhận → banner (đo từ video của **mọi** ca tạo thành công trong vòng, ~16–21 mẫu, tách nền tảng × mạng); **PS-02** thời lượng banner trước khi về 01 (lối đổi SĐT, Q-04 a); **PS-03** thời gian mở menu 00 đến khi mục Tạo / Đổi hiện đúng (≥ 10 lần / nền tảng, không tiêu TK). Ghi thiết bị, build, mạng |
| API (REST-assured / Karate) | ☐ (có điều kiện) | Chỉ khi Dev công bố contract API tạo MK (Q-13 #5) → N6 S10 (`qa-api-test`); manual S10 phát lại request thật. Không bịa endpoint |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env (config inline):** local / staging / uat. **Chạy chính = staging** (BE chung web + mobile, Keycloak test, Dev xem được trạng thái MK / phiên và gắn fault-injection — Q-13); **uat** smoke N1 D1 / D5, N2 P0–P2, N4 H1 / H3, N5 E1, N6 S2 + R1–R4 trước go-live; **local** không dùng (app native).
- **Build:** iOS qua **TestFlight**, Android qua **Google Play Internal testing** / APK — có US12, feature flag (nếu có) bật (Q-13 #8). Ghi `model – OS – App v__` + build / commit + "US12 Outline 24/10/2026" trong mọi run; file US12 đổi (chưa có version — RK-10) → rà plan + case trước khi chạy.
- **Thiết bị thật** (DoD EPIC-SĐT EPIC-SDT:201: 2 iOS + 2 Android; `qa-testcase-mobile` §6):
  - iOS: 1 máy iOS mới nhất + 1 máy **thấp nhất app hỗ trợ** (Q-13 #8), ưu tiên **iPhone SE** (bàn phím che 2 nút). Bật iCloud Keychain để thử Strong Password (N7). Vuốt cạnh = quay lại.
  - Android: 1 máy mới nhất + 1 máy thấp nhất; **1 máy điều hướng 3 nút + 1 máy cử chỉ**; Google Password Manager bật trên 1 máy.
  - Emulator / simulator chỉ rà chữ / layout; **không** là bằng chứng cho N4 (thứ tự banner → 01), N6, N5.
- **Web Gopany** (Chrome, desktop): đăng nhập email + MK / SĐT + MK (N5 E2, R8), Quên mật khẩu US4 (dựng G2, N6 S4, R5), quan sát phiên web (N5 E7).
- **Công cụ mạng:** Charles / Proxyman (chặn / delay response cho N3 response rớt, lấy HAR cho N6 S10), iOS Network Link Conditioner, tắt mạng thiết bị. Đồng bộ đồng hồ 2 thiết bị cho N6 S2.
- **Quản lý tài khoản Google trên máy:** mỗi máy chỉ đăng nhập **một** tài khoản Google test tại một thời điểm; gỡ tài khoản khỏi máy sau ca (tránh account picker chọn nhầm — RP-06). Ghi email Google trong evidence.
- **Chưa có thông tin:** phiên bản app, ngày build, OS thấp nhất, feature flag (Q-13 #8). Chặn **thực thi**, không chặn viết case.

### 3.2 Chiến lược dữ liệu test

> Tên tạm do QA đặt (dùng trong case); tài khoản thật điền khi được cấp (Q-17). **Không** dùng tài khoản production. **Hệ quả cốt lõi (RK-01): mỗi lần tạo MK thành công biến G0 / G1 thành G3 vĩnh viễn** (không có chức năng xoá MK) → tài khoản Google chưa MK dùng **một lần** cho case tạo thành công; mỗi tài khoản là **một Gmail thật** (alias `+n` **không** tạo tài khoản Google mới → không dùng được), tạo trên **Android / Web** (iOS chỉ đăng nhập Google tài khoản đã có — `US9:59`).

**Tài khoản bền (dựng 1 lần, dùng lại mọi vòng — không bao giờ gửi MK hợp lệ trên G0r / G1r):**

| ID | Trạng thái | Dùng để |
|---|---|---|
| **G0r-i / G0r-a** | Google chưa MK, chưa SĐT (1 cho iOS, 1 cho Android) | N1 D1, N3 (hiển thị lối 00, icon mắt, AC11, AC12, AC13, thoát, biên oos không tạo được), N6 S8, N7, PS-03 |
| **G1r-i / G1r-a** | Google chưa MK, **có SĐT** | N1 D2, N2 P0–P5, N3 lối 02 (hiển thị, thoát), N7 popup |
| **G2** | Google đã đặt MK qua US4 (dựng bằng R5) | N1 D5, N2 P6, R5 |
| **G4** | Đăng ký email (US6) có MK, sau đó đăng nhập Google cùng email | N1 D8, R6 |
| **G5 / G9** | SĐT có MK / form cũ có MK | N1 D9 / D10, N2 P6, R2, R3 |
| **G6r** | Google Workspace chưa MK (nếu có tenant — Q-17) | N1 D3 |

**Lỡ tạo thành công trên G0r / G1r** (do build cho qua dữ liệu lỗi) → ghi bug, tài khoản thành G3, thay bằng tài khoản tươi; ghi vào Lịch sử dữ liệu của run.

**Tài khoản tươi (tiêu hao) — ước số / vòng (tạo thành công):**

| Nhóm | Ca tạo thành công | Loại | TK |
|---|---|---|---|
| N4 | H1 trực tiếp ×2 nền tảng (G0), H3 + H6 + H7 đổi SĐT ×2 (G1), H8 G6 ×1 | G0 / G1 / G6 | 5 |
| N3 | Double-tap ×2 nền tảng, mất mạng → gửi lại ×1, response rớt ×1 (Dev / proxy) | G0 | 4 |
| N5 | E8 G7 ×1 (E1–E5 chạy trên G3 của N4) | G7 | 1 |
| N6 | S2 ×2 (G8), S4 ×1, S7 ×2 | G8 / G0 | 5 |
| N7 | a11y banner lối đổi SĐT ×2 (G1), autofill hợp lệ ×1 | G1 / G0 | 3 |
| X | X1 / X2 / X6 (khi dẫn tới tạo) | G0 | ~3 |
| **Tổng vòng 1** | | | **≈ 21 (gộp tối đa ≈ 16** — ghép double-tap vào H1, autofill vào X6, bỏ H8 nếu không có tenant) |
| Vòng 2 (retest Blocking + Fail) | | | ≈ 8–10 |

→ **Không có công cụ reset (Q-13 #1): ≈ 30 Gmail tươi cho 2 vòng** + 9 tài khoản bền. **G1 dựng từ G0 bằng N2 P7** (AC08 thêm SĐT lần đầu — vừa là case vừa là bước dựng): ≈ 4–5 G1 / vòng → cần **≈ 6–8 SĐT Zalo** / vòng (1 SĐT / 1 tài khoản EPIC-SDT:80; OTP 5 mã / 24 giờ / SĐT; H6 cần thêm SĐT mới, SĐT cũ được giải phóng sau đổi — `US5:64`). Tạo Gmail cần xác minh SĐT phía Google và có thể bị Google chặn tạo hàng loạt → **chuẩn bị trước vòng ≥ 3 ngày** (Q-17, RP-01).

**Thứ tự chạy để tiết kiệm tài khoản:**
1. **Đợt A (không tiêu TK):** N2 P0 smoke bút SĐT → N1 D1–D5, D8–D10; N2 P1–P6, P8; N3 (mọi case không tạo); N6 S8; N7 UI / a11y không tạo; PS-03; R1 / R2 / R3 baseline.
2. **Đợt B (tiêu TK, mỗi ca tạo xong chạy tiếp trên cùng tài khoản):** N2 P7 (G0 → G1) → N4 H1 / H3 (+ H7 → H6) → **cùng tài khoản**: N1 D6 / D7 / D11 / D12, N5 E1–E5, N6 S5 / S6 / S9, R5 (US4 trên G3), R6, R7, R8; **R4 khóa 5 lần chạy cuối cùng**.
3. **Đợt C (tiêu TK + 2 thiết bị / proxy):** N6 S2 + S3 + S11 + N5 E7 (cùng G8), N6 S4, S7; N3 double-tap, mất mạng → gửi lại; N7 a11y banner.
4. **Đợt D (Dev — Q-13):** N3 response rớt / 5xx, N6 S9 / S10, N5 E8 (G7), bằng chứng trạng thái MK / phiên phía server; thiếu → `Blocked (Chờ Q-13)`.
5. **Đợt E:** X charter, PS-01 / PS-02 tổng hợp từ video, R9.

**Dữ liệu mật khẩu (GA-06; chuỗi cố định ghi trong file case):**

| Ký hiệu | Chuỗi | Dùng |
|---|---|---|
| **MK-7** | `Gopa@1a` (7, đủ 4 loại) | AC12 biên dưới |
| **MK-8** | `Gopa@12a` (8) | Hợp lệ biên dưới — H1 Android |
| **MK-10** | `Gopany@123` (10) | Hợp lệ chuẩn — H3, S-ca |
| **MK-16** | `Gopany@123456789` (16) | Hợp lệ biên trên — H1 iOS |
| **MK-17** | `Gopany@1234567890` (17) | AC12 biên trên |
| **MK-NOUP / NOLO / NODIG / NOSPC** | `gopany@123` / `GOPANY@123` / `Gopany@abc` / `Gopany1234` | AC12 thiếu từng loại |
| **XN-LECH1 / XN-HOA** | `Gopany@124` / `gopany@123` (so với MK-10) | AC13 |
| **MK-OOS** | `Gopany @12`, ` Gopany@12`, `Gopany@12 `, `Gópany@12`, 8 khoảng trắng, `Gopany@12😀`, chuỗi 64 ký tự | ĐO & GHI (GA-06) |
| **MK-A / MK-B / MK-W** | `GopanyA@123` / `GopanyB@456` / `GopanyW@789` | N6: chuỗi riêng mỗi thiết bị / web để biết MK nào có hiệu lực |

Mỗi tài khoản tươi ghi MK đã đặt vào cột Data + Note "→ G3" (dùng lại cho đợt B). Không ghi MK tài khoản bền vào wiki chung ngoài bảng tài khoản test của team.

**Ký hiệu dữ liệu dùng trong test case:**

| Ký hiệu | Nghĩa |
|---|---|
| **G0r / G1r** (+ `-i` / `-a`) | Tài khoản **dùng lại**, không bao giờ tạo MK thành công; hậu tố nền tảng |
| **G0-n / G1-n / G7-n / G8-n** | Tài khoản tươi thứ n của loại đó; dùng **một lần**; sau case ghi "→ G3" |
| **G2 / G4 / G5 / G9 / G6r** | Tài khoản bền theo INTAKE §5 |
| **A / B** | Thiết bị 1 / 2 cùng tài khoản (G8): mặc định A = Android, B = iOS; đảo ở case 2 |
| **BẤT-BIẾN-MK** | Kiểm 4 điểm mục 1.5-f |
| **SĐT-n** | SĐT Zalo test thứ n (theo dõi hạn mức OTP 5 / 24 giờ) |

### 3.3 Cô lập tenant / quyền

Không có flag `multi-tenant-isolation` (mật khẩu ở cấp **tài khoản**, không theo workspace — INTAKE §3) → **không** chiến lược tenant riêng. Chỉ ĐO & GHI N1 D11 (tạo ở workspace A, sang workspace B vẫn *Đổi*). Cô lập **giữa tài khoản** đảm bảo bằng: mỗi tester có lô Gmail riêng, không dùng chung tài khoản / SĐT giữa tester, mỗi máy một tài khoản Google tại một thời điểm.

### 3.4 Automation + phân công Phase 3

- **Stack mobile native: chưa có** (GA-10). Vòng này **manual** toàn bộ; đánh dấu `Automation candidate`: N1 decision table (theo tài khoản bền), N3 AC11 / AC12 / AC13 (G0r — không tiêu TK), N2 P1–P3 popup — để dùng khi có Appium / Maestro / Detox.
- **Playwright** chỉ cho **R8 web** (đăng nhập email / SĐT + MK sau khi tạo) — candidate, không bắt buộc Phase 4.
- **REST-assured / Karate:** N6 S10 **chỉ khi** Dev công bố contract (Q-13 #5).
- **Flaky:** N6 S2 / S3 / S11 lặp ≥ 2 lần nếu kết quả khác nhau (mỗi lần tiêu 1 TK — chỉ lặp khi Fail); N4 H3 thứ tự banner → 01 xác nhận bằng **video** (không bằng ảnh tĩnh); không assert theo giây; không retry mù.
- `reportEvidence: true`: mọi run lưu screenshot / video (2 thiết bị khi liên quan), HAR cho S10, kết quả đăng nhập thử MK; ghi `model – OS – App v__`, build, email Google, MK đã đặt (ký hiệu), mạng, mốc giờ. **Màn 03 có thể chặn chụp / ghi màn hình** (Q-19) → dùng máy thứ hai quay màn hình thiết bị, ghi Note "evidence quay ngoài".
- **Phase 3 — số writer:** ước lượng ≈ 120 case (≤ 130) → **1 writer** (`qa-test-case-writer`), một file `wiki/qa/test-cases/EPIC-SDT-US12.md`, mã case `TMKG`, **không** tách `_parts/`. Thứ tự viết: N1 → N2 → N3 → N4 → N5 → N6 → N7 → R → X. Nếu khi viết vượt ≈ 150 case → báo parent trước khi tách.

### 3.5 Phụ thuộc Dev / PM / BA phải có trước khi **chạy** (gom từ INTAKE §6)

| # | Phụ thuộc | Ai | Để chạy được | Ảnh hưởng nếu thiếu |
|---|---|---|---|---|
| 1 | **Reset tài khoản Google về "chưa có MK"** (xoá credential Keycloak + cờ BE) **hoặc** seed ≥ 20 tài khoản Google chưa MK | Dev (Q-13 #1) | Vòng 2, giảm số Gmail | ≈ 30 Gmail tươi / 2 vòng, dựng tay (Q-17) |
| 2 | Gỡ SĐT khỏi tài khoản test / reset bộ đếm OTP theo SĐT | Dev (Q-13 #2) | Tái dùng SĐT Zalo cho G1, H6 | ≈ 6–8 SĐT / vòng |
| 3 | **Nơi xem trạng thái MK + danh sách phiên** của tài khoản phía server / Keycloak | Dev (Q-13 #3) | BẤT-BIẾN-MK điểm (4), N5 E7 | Chỉ kiểm qua đăng nhập thử MK — vẫn đủ cho hard gate nhưng yếu hơn |
| 4 | **Hành vi + mã lỗi khi "tạo MK" cho tài khoản đã có MK** | Dev + BA (Q-13 #4, Q-02) | N6 thông báo / đích (`Chờ Q-02`) | ≈ 3 Chờ |
| 5 | **Contract API tạo MK + route / deep link** màn Tạo | Dev (Q-13 #5) | N6 S9, S10 | S9 / S10 `Blocked`; hard gate phủ bằng S2–S7 + S11 — user chấp nhận "chưa kiểm tầng API" |
| 6 | Cơ chế **thu hồi phiên** khi tạo MK (có dùng API đặt lại MK của US4?) | Dev + BA (Q-13 #6, Q-03) | N5 E6 / E7 | `Chờ Q-03` ≈ 2 |
| 7 | **Rút ngắn mốc khóa 15 phút** / reset bộ đếm | Dev (Q-13 #7) | N1 D4, N5 E8, R4 | E8 `Blocked`; R4 chờ đủ 15 phút |
| 8 | **Build Android + iOS có US12**, phiên bản, feature flag, **OS thấp nhất** | Dev (Q-13 #8) | Mọi thực thi | — |
| 9 | App **bản cũ** (chưa US12) để chụp baseline + chạy với BE mới | Dev (Q-13 #9, Q-11) | R1, R3 baseline; X7 / X8 | So theo ảnh / mô tả, Note "không có baseline" |
| 10 | **Fault-injection / delay response** API tạo MK (response rớt sau khi BE đã ghi) | Dev (Q-13, Q-16) | N3 response rớt, 5xx | Proxy chỉ bổ trợ; `Blocked` phần 5xx |
| 11 | **Xác nhận bút SĐT hiện cho Google** (gỡ US5 AC18a) + cập nhật US5 BR5 / AC18a, Epic §3 | BA Chình / PdM Hường (Q-06) | Toàn bộ lối đổi SĐT | AC02 / AC03 / AC09 **không phủ được** → chặn sign-off |
| 12 | Trả lời **Q-04** (03a + đích lối trực tiếp), **Q-01** (Hủy / "‹"), **Q-05** (điểm bật popup), **Q-07** (câu chữ) | BA / Design | Đóng Chờ / xác nhận GA-03 / 04 / 06 | Giữ GA; Chờ Q-04 ≈ 2 |
| 13 | **Lô Gmail tươi + Google Workspace tenant** | QA lead / PO (Q-17) | Mọi case tạo thành công | Chỉ chạy được đợt A |
| 14 | Điền version / BA / trạng thái / nền tảng US12, gắn vào Epic | BA (Đ-16) | Ghi run đúng phiên bản | RK-10 |

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa` (be.done + fe.done); US12 không có API contract. Entry thực tế:

1. **Build + env:** Dev báo xong US12 trên **staging** (BE + Keycloak + iOS TestFlight + Android Internal); ghi build / commit + "US12 Outline 24/10/2026" vào mọi run. US12 đổi → rà plan + case.
2. **Smoke tiên quyết (N2 P0):** G1 thấy **bút sửa SĐT** trên 01. Không có → log bug chặn, chạy mọi thứ trừ lối đổi SĐT, báo BA (Q-06).
3. **Thiết bị:** ≥ 2 iOS (1 mới + 1 thấp nhất / SE) + ≥ 2 Android (3 nút + cử chỉ) thật; proxy cài được chứng chỉ trên thiết bị; web Chrome.
4. **Dữ liệu mục 3.2:** 9 tài khoản bền (G0r ×2, G1r ×2, G2, G4, G5, G9, G6r nếu có) + **≥ 16 Gmail tươi chưa MK** cho vòng 1 + ≈ 6–8 SĐT Zalo (Q-17).
5. **Theo đợt:**
   - **Đợt A** (N1 tài khoản bền, N2 P1–P6 / P8, N3 không tạo, N6 S8, N7 UI / a11y, R1–R3): build + tài khoản bền → chạy ngay (với GA-01…GA-09).
   - **Đợt B / C** (N2 P7, N4, N5 E1–E6, N6 S2–S7 / S11, N3 mạng, N7 a11y banner): tài khoản tươi + 2 thiết bị + proxy → chạy ngay.
   - **Đợt D** (N3 response rớt / 5xx, N6 S9 / S10, N5 E8): sau khi có công cụ Dev #3 / #5 / #7 / #10; trước đó `Blocked (Chờ Q-13)`.
   - Case `Chờ Q-02 / 03 / 04 / 16`: chạy khi có trả lời; **không chờ** để chạy case đã rõ.
6. **Baseline** Đổi mật khẩu hiện có + menu Tài khoản + đổi SĐT đã chụp trên **build trước US12** (Q-11, phụ thuộc #9).
7. Dev / BA / PM đã nhận Q-01…Q-20 + Đ-01…Đ-18 (ưu tiên **Q-06, Q-02, Q-03, Q-04, Q-13, Q-17**).

### 4.2 Exit (sign-off)

- **AC coverage = 13/13 AC có ≥ 1 case KHÔNG `Chờ`, đã thực thi, có evidence, trên cả iOS và Android; BR coverage = 8/8** (BR08 qua N5 E1–E4 nhóm B). AC04 / AC05 / AC11–AC13 có case ở **cả 2 lối**. Case `Chờ Q-nn` không tính phủ. Sign-off cần mọi `Chờ` đã đóng và thực thi, hoặc user ghi nhận loại / hoãn rõ ràng ("oos" khi phụ thuộc open question chưa chốt).
- **Lối đổi SĐT (AC02, AC03, AC09)** phụ thuộc **GA-05** (bút SĐT hiện): build còn ẩn bút → **không đạt exit** trừ khi user ghi nhận hoãn lối này.
- **Hard gate `security-test`:** mọi case N6 không `Chờ` **pass** — BẤT-BIẾN-MK giữ ở S2–S7, S11 (b); 0 vi phạm. S9 / S10 chưa chạy được (Q-13 #5) → ghi rõ "chưa kiểm tầng API / route" và **user chấp nhận** trước sign-off. Mọi số phủ N6 có điều kiện GA-02. Q-03 (phiên thiết bị khác) đã đóng hoặc user chấp nhận rủi ro RK-03.
- **Review (qa-reviewer) đạt ngưỡng `wiki/SCORING.md`:** total ≥ 85/100, không must-fix / block (critical / high), ⑤ Contradiction = 5, không finding thiếu evidence; nếu không → `loop-back`.
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: N1 D1–D10, N2 P0–P2 / P6 / P7, N3 (hiển thị 2 lối, AC11, AC12, AC13, thoát), N4 H1 / H3 / H6, N5 E1–E5, N6 toàn bộ không Chờ, R1–R4.
- **Điều kiện giả định:** N3 có điều kiện **GA-01 / GA-03 / GA-06**; lối đổi SĐT **GA-04 / GA-05**; N5 **GA-07 / GA-08**; N6 **GA-02**; N1 / N2 **GA-09**. BA / Dev trả lời khác → rà lại case, dữ liệu **trước** sign-off.
- **Q chặn:** Q-13 có công cụ #3 / #10 hoặc user ghi nhận phần không chạy được; Q-17 đã cấp đủ tài khoản; Q-02 / Q-03 / Q-04 / Q-16 đã đóng hoặc user chốt.
- **Perf / a11y:** PS-01…PS-03 đã ghi số (GA-12); a11y finding mức Usability ghi nhận, không chặn (GA-11) cho tới khi Q-18 chốt.
- **Evidence đầy đủ** cho mọi case pass (screenshot / video / HAR; `model – OS – App v__`, build, email Google, ký hiệu MK, mạng, mốc giờ; video cho H3 / S2 / double-tap).

## 5. Rủi ro / lane

- **Lane:** `high-risk` (INTAKE §3; 4 flag + 1 hard gate; gate áp quyết định thường trực của Hồng 2026-10-30 → tiếp Phase 2–3 shift-left).
- **Flags:** `security-test` (**hard gate**), `regression-scope`, `cross-service-e2e` (flag, không châm gate), `flaky-risk`. Không `data-integrity`, không `multi-tenant-isolation` (INTAKE §3).
- **Hard gates chạm:** `security-test` — feature cấp credential đăng nhập **không cần MK hiện tại / OTP** (BR02), quyền vào màn Tạo phụ thuộc trạng thái MK phía server (BR01); server không chặn "tạo" khi đã có MK = đường vòng đổi MK không cần MK cũ (RK-02).

### 5.1 Ảnh hưởng tới test focus

- **`security-test` →** N6 S1–S11 + BẤT-BIẾN-MK ở mọi ca; ẩn mục ở client **không đủ** — phải thử đường không qua menu (2 thiết bị, US4 xen ngang, 03a, Back, kill, route, API); phiên sau khi tạo (N5 E6 / E7).
- **`cross-service-e2e` →** N5 E1–E4 đăng nhập trên thiết bị khác + web ngay sau tạo (đồng bộ Keycloak); N4 H6 đổi SĐT bằng MK vừa tạo; R5 / R6 Google + US4.
- **`regression-scope` →** nhóm R; R1–R4 sau mỗi lần sửa; BE deploy trước app (EPIC-SDT:180) → X7 app bản cũ + BE mới.
- **`flaky-risk` →** banner 03a rồi tự chuyển: assert **thứ tự** bằng video, thời lượng ĐO & GHI; 2 thiết bị: đồng bộ đồng hồ, chuỗi MK riêng mỗi máy; response rớt chỉ bằng công cụ Dev; không assert theo giây.
- **Tài khoản "cháy" (RK-01) →** thứ tự đợt A–E, dồn tối đa ca vào tài khoản vừa tạo, tài khoản bền cho validation.

### 5.2 Q / giả định ảnh hưởng nhóm nào (Q-01…Q-16 xem INTAKE §8, không chép lại)

| Q / GA | Mức | Nhóm ảnh hưởng | Cách xử lý trong plan |
|---|---|---|---|
| Q-01 → GA-03 | MỘT PHẦN | N3 thoát, N7 bảng điều hướng | Giả định; (d) Hủy khi loading ĐO & GHI |
| **Q-02 → GA-02** | MỘT PHẦN, bảo mật | **N6** (S2, S3, S4, S11), N3 response rớt | BẤT-BIẾN-MK tính phủ; thông báo / đích / cache `Chờ Q-02` ≈ 3 |
| **Q-03** | MỘT PHẦN, bảo mật | N5 E6 / E7 | Thiết bị hiện tại assert theo AC09; thiết bị khác + web `Chờ Q-03` ≈ 2 |
| **Q-04** | MỘT PHẦN | N4 H2, H4, H5; X PS-02 | Lối đổi SĐT "banner trước rồi 01" tính phủ; đích lối trực tiếp + trạng thái ô / nút `Chờ Q-04` ≈ 2; thời lượng ĐO & GHI |
| Q-05 → GA-04 | MỘT PHẦN | N2 P1–P5, N4 H3 / H6 / H7 | Giả định |
| **Q-06 → GA-05** | MỘT PHẦN, **điều kiện tiên quyết** | N2, N4 lối đổi SĐT, N7, R2 | Smoke P0; bút ẩn → bug chặn, không đổi Expected |
| Q-07 → GA-06 (biên **oos**) | KHÔNG CHẶN | N3 AC12 / AC13 / biên | Câu nguyên văn US12; biên ĐO & GHI |
| Q-08 | KHÔNG CHẶN | N5 E8, N1 D4 | ĐO & GHI |
| Q-09 → GA-07 | KHÔNG CHẶN | N5 E1–E4, N4 H6 | Giả định |
| Q-10 → GA-08 | KHÔNG CHẶN | N1 D12, N5 E2, R8 | Web chỉ đối chiếu |
| Q-11 | KHÔNG CHẶN | N1 D5, N5 E5, R3 | Expected = "giống baseline đã chụp" |
| Q-12 → GA-09 | KHÔNG CHẶN | N1, N2 | Chỉ tài khoản Google |
| **Q-13** | **CHẶN thực thi** | N3 (response rớt / 5xx), N5 E8, N6 S9 / S10 + bằng chứng server, vòng 2 (reset) | Case viết đủ (≈ 7), không `Chờ`; chưa có công cụ → `Blocked (Chờ Q-13)` |
| Q-14 → GA-01 | KHÔNG CHẶN | N3, N4, N6 | Nhãn "Xác nhận" |
| Q-15 | KHÔNG CHẶN (rủi ro PO) | — | Không đổi case; ghi RK-05 trong báo cáo |
| **Q-16** | MỘT PHẦN | N3 response rớt, X1 | Bất biến tính phủ; app báo gì / thử lại `Chờ Q-16` ≈ 1 |
| **Q-17** *(mới)* | **CHẶN thực thi** | Mọi case tạo thành công (N2 P7, N3, N4, N5 E8, N6, N7, X), N1 D3 | Mục 5.3 |
| **Q-18 → GA-11** *(mới)* | KHÔNG CHẶN | N7 a11y | Finding Usability |
| **Q-19** *(mới)* | KHÔNG CHẶN | N7, evidence mọi nhóm có màn 03 | ĐO & GHI; evidence quay ngoài nếu bị chặn |
| **Q-20** *(mới)* | KHÔNG CHẶN | N7 autofill, X6 | AC12 với chuỗi gợi ý tính phủ; còn lại ĐO & GHI |
| GA-10 | — | R, mục 3.4 | Manual; candidate |
| GA-12 *(mới)* | — | X PS-01…PS-03 | ĐO & GHI |

Q gửi BA / Dev / PM song song; trả lời sau → qa-test-case-writer cập nhật case `Chờ` → đóng + tính phủ.

### 5.3 Câu hỏi MỚI phát sinh ở plan (đánh tiếp từ Q-17)

#### Q-17 — Ai cấp **≈ 16–21 tài khoản Google tươi chưa MK / vòng** (≈ 30 cho 2 vòng nếu không có reset Q-13 #1), có tenant **Google Workspace** test cho G6 không, và cấp bao nhiêu SĐT Zalo?   [CHẶN thực thi — QA lead / PO / Dev]
- **Vì sao:** mỗi lần tạo MK thành công làm tài khoản "cháy" vĩnh viễn (RK-01); tài khoản Google = một Gmail thật — alias `+n` không tạo tài khoản Google mới; tạo Gmail cần xác minh SĐT và có thể bị Google chặn tạo hàng loạt; iOS không đăng ký Google được (`US9:59`) → phải tạo trên Android / Web; G1 tiêu SĐT Zalo (OTP 5 mã / 24 giờ).
- **Hỏi:** (a) Team có lô Gmail test sẵn / ngân sách SĐT để tạo Gmail không? (b) Dev seed được tài khoản Google chưa MK trực tiếp trên BE + Keycloak (gắn với Google ID test) thay cho tạo tay không? (c) Có tenant Google Workspace (tên miền công ty) test không — nếu không, bỏ G6 (D3, H8) và ghi rủi ro? (d) Bao nhiêu SĐT Zalo test cho G1 / H6?
- **Ảnh hưởng:** mọi case tạo thành công. Thiếu → chỉ chạy được đợt A (≈ 55 case không tiêu TK).

#### Q-18 — Mức nghiệm thu a11y (VoiceOver / TalkBack) cho popup 02 và màn 03?   [KHÔNG CHẶN — BA / QA lead]
- **Vì sao:** US12 không có yêu cầu a11y; intake đưa a11y vào in-scope (high-risk có UI); màn mật khẩu cần nhãn ô, trạng thái icon mắt, lỗi được đọc; banner 03a tự chuyển màn có thể không kịp đọc (AC09). Không có axe cho app native. Cùng loại với EPIC-WS-US1 Q-25 — nếu đã có trả lời chung cho app thì dùng lại.
- **Hỏi:** Nhãn trình đọc màn hình cho popup / ô / icon mắt / nút tắt / lỗi / banner có là tiêu chí nghiệm thu không; vi phạm mức nào là defect chặn?
- **QA tạm:** GA-11 — finding mức Usability, không chặn sign-off.

#### Q-19 — Màn 03 (và các màn mật khẩu hiện có) có **chặn chụp / ghi màn hình** và **che nội dung ở app switcher** không?   [KHÔNG CHẶN — Dev]
- **Vì sao:** ảnh hưởng cách lấy evidence (screenshot / screen recording có thể ra màn đen trên Android `FLAG_SECURE`); đồng thời là hành vi bảo mật cần biết để không log nhầm bug / bỏ sót bug (màn Đổi mật khẩu hiện có làm gì thì màn Tạo nên giống — BR07 "giữ logic hiện có").
- **Hỏi:** (a) Màn 03 / màn Đổi mật khẩu hiện có có chặn chụp màn hình không (Android / iOS)? (b) App switcher có che nội dung không? (c) Nếu chặn — QA có build debug bỏ chặn để lấy evidence không?
- **QA tạm:** ĐO & GHI ở N7; evidence quay bằng máy thứ hai khi bị chặn.

#### Q-20 — Ô *Mật khẩu mới* có khai báo cho **autofill / Strong Password** (iOS `passwordrules`, Android autofill hint) đúng quy định 8–16 không; có cho **dán** vào 2 ô không?   [KHÔNG CHẶN — Dev / Design]
- **Vì sao:** iOS mặc định gợi ý mật khẩu mạnh dài > 16 ký tự có "-" → người dùng chấp nhận gợi ý sẽ gặp lỗi AC12 ngay (trải nghiệm xấu, dễ bị báo bug); Google Password Manager có thể đề nghị lưu MK; quy tắc dán chưa có ở US12 / Epic.
- **Hỏi:** (a) App có giới hạn gợi ý theo quy định (độ dài, loại ký tự) không? (b) Cho dán vào ô *Mật khẩu mới* / *Xác nhận mật khẩu mới* không? (c) Sau khi tạo có đề nghị lưu vào trình quản lý mật khẩu không?
- **QA tạm:** chuỗi gợi ý vượt quy định → assert AC12 (tính phủ); phần còn lại ĐO & GHI.

### 5.4 Rủi ro riêng của plan (RK-01…RK-12 xem INTAKE §10)

| # | Rủi ro | Mức | Giảm thiểu |
|---|---|---|---|
| RP-01 | **Không đủ Gmail tươi** (tạo Gmail cần SĐT, Google chặn tạo hàng loạt) → đợt B–D không chạy được đúng hạn | Cao | Q-17 gửi sớm; chuẩn bị ≥ 3 ngày trước vòng; ưu tiên Dev seed / reset (Q-13 #1); gộp tối đa ≈ 16 / vòng |
| RP-02 | **Tài khoản bền G0r / G1r "cháy"** do build cho qua dữ liệu lỗi (FE / BE lệch quy định — RK-06) | Trung bình | Chỉ dùng chuỗi **lỗi rõ ràng** trên tài khoản bền; ca biên 8 / 16 hợp lệ và biên oos chạy trên tài khoản tươi; dự phòng 2 tài khoản bền mỗi loại |
| RP-03 | **Bút SĐT còn ẩn (US5 AC18a)** → 3 AC (AC02, AC03, AC09) + E2E đổi SĐT không chạy được | Cao | P0 smoke đầu tiên; Q-06 ưu tiên số 1; exit ghi rõ |
| RP-04 | **Hard gate chỉ phủ qua UI** nếu không có route / contract API (S9 / S10) | Trung bình | S2–S7, S11 black-box đủ chứng minh "server không ghi đè"; S9 / S10 `Blocked`, user chấp nhận ở exit |
| RP-05 | **Lối trực tiếp "kết thúc luồng" chưa rõ + chú thích WF trái BR06** → Dev làm "về 01" cho cả hai lối | Trung bình | H2 `Chờ Q-04`; không Fail trước khi chốt; H1 chỉ assert phần chắc chắn (banner tại 03, không về 01 **trước** banner) |
| RP-06 | **Google account picker / nhiều tài khoản Google trên máy** → đăng nhập nhầm tài khoản, tạo MK cho tài khoản sai | Trung bình | Một tài khoản Google / máy / lúc; gỡ sau ca; evidence ghi email |
| RP-07 | **Spec chưa version** (RK-10), Epic chưa nhận US12 → BR / AC đổi sau khi viết case | Trung bình | Chuỗi UI tập trung ở header plan; rà khi file đổi; ghi "Outline 24/10/2026" trong run |
| RP-08 | **Evidence màn 03 bị chặn chụp** (Q-19) → case pass thiếu evidence, bị reviewer trừ điểm | Thấp | Quay bằng máy thứ hai; Note "evidence quay ngoài" |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/EPIC-SDT-US12.md` (Phase 3; mã case `TMKG`; **1 writer**, một file)
- Test runs: `wiki/qa/test-runs/EPIC-SDT-US12_*.md`
- Intake: `wiki/qa/intake/INTAKE-EPIC-SDT-US12.md`
- AC-source: `tailieu/[EPIC Đăng ký-đăng nhập] US12 - Tạo mật khẩu lần đầu cho tài khoản Google.md`
- Ảnh: `wiki/qa/features/EPIC-SDT-US12/user-flow.png` · `wiki/qa/features/EPIC-SDT-US12/wireframe.png`
- Spec phụ thuộc: EPIC-SĐT final 19/10 (export (2)) — Epic, US5, US9, US3, US4, US1, US6, Bảng nội dung thông báo · `wiki/qa/features/EPIC-SDT-US4/02-alignment-summary.md` · `wiki/qa/features/EPIC-SDT-US9/02-alignment-summary.md` · `qa-testcase-mobile/skill.md` (MOBILE_CHUNG MB_01–MB_32)
- Nguồn không kiểm được: Figma giao diện thật Gopany v1.1 trang "Mobile app" · luồng Đổi mật khẩu hiện có (không tài liệu — baseline)
- FEAT: **chưa tồn tại** — khi BA/orchestrator tạo `wiki/features/FEAT-<NNN>.md`, backfill `feature:` và tick row "Test plan".

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-04 | QA (qa-test-planner) | Tạo test plan lần đầu (Phase 2) từ INTAKE-EPIC-SDT-US12: scope black-box BR01…BR08 / AC01…AC13 / §5 / UF / WF + quy tắc không có AC (BR08, bất biến BR02 ngược, BR06 vế cuối, Hủy / "‹"); out-of-scope US12:24-27 + dev-owned + biên oos GA-06; 7 nhóm N1–N7 (đặt tên theo HB-027: R = hồi quy R1–R9, X = exploratory / perf-smoke); kỹ thuật: decision table G0–G9 × thời điểm (D1–D12), popup 02 + smoke bút SĐT P0, boundary 7 / 8 / 16 / 17 + EP thiếu loại + khớp / không khớp + state nút, happy path 2 lối × 2 nền tảng + E2E 09, ma trận security S1–S11 với BẤT-BIẾN-MK, bảng nền tảng + a11y; ước lượng ≈ 120 case (≈ 8 Chờ, ≈ 7 cần công cụ Dev) + 10 charter + 3 PS → **1 writer**; giả định GA-01…GA-10 + GA-11 / GA-12 mới; 4 Q mới Q-17…Q-20; dữ liệu: 9 tài khoản bền, ≈ 21 Gmail tươi / vòng (gộp ≈ 16), ≈ 30 cho 2 vòng không reset, 6–8 SĐT Zalo / vòng, thứ tự đợt A–E; phụ thuộc #1–#14; entry / exit (13/13 AC không Chờ cả 2 nền tảng, BR 8/8, N6 pass, lối đổi SĐT phụ thuộc GA-05, S9 / S10 user chấp nhận nếu Blocked, SCORING ≥ 85). Không có FEAT → bỏ verify claim, không tick §4.4. status Ready. |
