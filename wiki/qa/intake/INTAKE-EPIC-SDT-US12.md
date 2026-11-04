---
featureId: EPIC-SDT-US12
caseCode: TMKG
title: "[EPIC Đăng ký/đăng nhập] US12 – Tạo mật khẩu lần đầu cho tài khoản Google (app mobile Gopany, Android + iOS)"
sourceDoc: "tailieu/[EPIC Đăng ký-đăng nhập] US12 - Tạo mật khẩu lần đầu cho tài khoản Google.md (Outline Sprint 2 - Team Mobile, cập nhật 24/10/2026; 84 dòng; KHÔNG ghi version / BA / trạng thái; §8 Open Questions trống, §9 Lịch sử trống)"
specDependencies: "EPIC-SĐT bản final 19/10 (export (2)): 00 [EPIC][Login/Signup] … .md · US5 Thông tin tài khoản · US9 Google · US3 Đăng nhập · US4 Quên mật khẩu · US1 / US6 (quy định mật khẩu) · Bảng nội dung thông báo.md (thư mục Chình - US6) · tiền lệ QA wiki/qa/features/EPIC-SDT-US4, EPIC-SDT-US9 (câu đã chốt)"
uiReference: "wiki/qa/features/EPIC-SDT-US12/user-flow.png (1024×1536, Entry A / Entry B) · wiki/qa/features/EPIC-SDT-US12/wireframe.png (2048×768, 5 khung 00 / 01 / 02 / 03 / 03a) · Figma giao diện thật Gopany v1.1 trang 'Mobile app' — KHÔNG kiểm được trong phiên (Figma MCP chưa xác thực)"
outline: "Sprint 2 - Team Mobile (cập nhật 24/10/2026) — đường dẫn tài liệu Outline chưa có"
createdBy: QA
createdAt: 2026-11-04
updatedBy: QA
updatedAt: 2026-11-04
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-confirmed
confirmedAt: 2026-11-04
confirmedBy: Hồng (quyết định thường trực 2026-10-30)
lane: high-risk
---

# INTAKE — EPIC-SDT-US12 Tạo mật khẩu lần đầu cho tài khoản Google (Android + iOS)

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case.
> **Quy ước trích dẫn:** `US12:<dòng>` = file US12 trong `tailieu/`. `US5:` / `US9:` / `US3:` / `US4:` / `US1:` / `US6:` = các story EPIC-SĐT trong thư mục export (2). `EPIC-SDT:<dòng>` = file `00 [EPIC][Login%2FSignup] … ChatGoni.md` (export (2)). `TB:<dòng>` = `Chình - [EPIC-SĐT] US6 …/Bảng nội dung thông báo.md`. `UF` = `user-flow.png`; `WF:<màn>` = khung 00 / 01 / 02 / 03 / 03a trong `wireframe.png`. `US4-AS` / `US9-AS` = `wiki/qa/features/EPIC-SDT-US{4,9}/02-alignment-summary.md` (câu QA đã được BA / PdM trả lời).
> **Quy ước project đã áp dụng (giống `INTAKE-EPIC-WS-US1.md`):** (1) Không FEAT spine, không `.project-config.yml` → config inline; featureId = `EPIC-SDT-US12`, mã case 4 chữ = `TMKG`; không claim, không tick FEAT §4.4. BR01–BR08 + AC01–AC13 là AC-source → không `blocked-no-ac`. (2) File trong `tailieu/` là bản **hiện hành**; nội dung được dẫn mà không có (luồng "Đổi mật khẩu hiện có", "xử lý lỗi hiện có") hoặc story khác chưa sửa theo US12 (US5 AC18a / BR5, US9 BR6, Epic §3 / §9) = **spec chưa cập nhật** → Đ-xx / Q-xx, không "thiếu file". (3) Trục truy vết: BR01…BR08, kèm bảng AC01…AC13 → BR. (4) Q chặn một nhóm case → Expected ghi `Chờ Q-nn`; Q chặn toàn cục → giả định minh bạch GA-xx (§9). **Quy ước "oos":** phần phụ thuộc open question Epic chưa chốt (Epic #2 vế "nới tối đa 64 ký tự" + biên khoảng trắng / chữ có dấu đang treo ở US4 Q-31) → đóng theo phạm vi bằng GA, không chờ BA. Q đánh số Q-01… riêng của US12. Không hỏi lại điều đã chốt ở US4 / US9 (§1.3). (5) Gate high-risk: Hồng chốt thường trực 2026-10-30 → tiếp Phase 2–3 shift-left, `high-risk-confirmed`, không dừng hỏi.

## 1. Nguồn và AC-source (B1)

### 1.1 AC-source

- **AC-source = US12**: §6 Business Rules BR01–BR08 (`US12:50-57`), §7 Acceptance Criteria AC01–AC13 dạng tình huống → kết quả (`US12:63-75`), bổ trợ bởi §3 Scope (`US12:15-27`), §5 bảng màn 00 / 01 / 02 / 03 / 03a (`US12:40-44`). Đủ để suy ra kỳ vọng. **Không `blocked-no-ac`.**
- Tài liệu **không có** version, BA phụ trách, trạng thái (Draft / READY), nền tảng, mã lỗi BE; §8 Open Questions trống (`US12:77`); §9 Lịch sử thay đổi trống (`US12:79-83`). Story **không có trong danh sách story của Epic** (`EPIC-SDT:42-51` chỉ US1–US7, US9) và tiêu đề dùng "[EPIC Đăng ký/đăng nhập]" thay vì "[EPIC-SĐT]" → Đ-16.
- **Ảnh** (đã tách về `wiki/qa/features/EPIC-SDT-US12/`):
  - `user-flow.png`: **Entry A** "Mở phần Tài khoản" → "Đã có mật khẩu?" Có → "Hiển thị Đổi mật khẩu" → "Thực hiện luồng đổi mật khẩu hiện tại"; Chưa có → "Hiển thị Tạo mật khẩu" → "Chọn Tạo mật khẩu" → 03. **Entry B** "01 · Thông tin tài khoản" → "Chọn Đổi số điện thoại (tại bước cần mật khẩu)" → "Đã có mật khẩu?" Có → "Tiếp tục luồng đổi số điện thoại hiện tại"; Chưa có → "02 · Thông báo: Bạn chưa có mật khẩu" → Lựa chọn: Hủy → "Đóng thông báo, **Ở lại màn 01**"; Tạo mật khẩu → 03. **Chung:** "03 · Tạo mật khẩu" → "Nhập mật khẩu mới và xác nhận mật khẩu" → "**Nhấn Xác nhận**" → "Tạo mật khẩu thành công?" Không → "Hiển thị lỗi theo xử lý hiện có" (vòng lại ô nhập); Có → "Thông báo 'Tạo mật khẩu thành công.' NGAY TẠI MÀN 03" → "Truy cập từ Đổi số điện thoại?" Không → "Kết thúc luồng Tạo mật khẩu trực tiếp"; Có → "Điều hướng về màn 01 – Thông tin tài khoản" → "Kết thúc". Chú thích: thêm SĐT lần đầu không yêu cầu mật khẩu (giữ OTP hiện có); tài khoản đã có mật khẩu giữ Đổi mật khẩu hiện tại. **UF không vẽ nút Hủy / quay lại của màn 03.**
  - `wireframe.png` (5 khung, khung iPhone; 00 là ảnh chụp app thật — status bar 10:07):
    - **WF:00 Tài khoản** — bottom sheet trên màn workspace "Team Vận hành…": Thông tin tài khoản · **Tạo mật khẩu** (khung xanh) · Cài đặt thông báo · Thoát workspace · Điều khoản và Chính sách bảo mật · Đăng xuất (đỏ) · Xóa tài khoản (đỏ).
    - **WF:01 Thông tin tài khoản** — "‹", avatar "NA", "Nguyễn Văn A"; dòng họ tên (bút); dòng **0912 345 678 "Đã xác thực" + bút sửa (khoanh tròn)**; dòng nguyenvana@congty.com "Đã xác thực" (không bút). Mũi tên "Chưa có mật khẩu" → 02 ⇒ popup bật **ngay khi bấm bút sửa SĐT trên 01**.
    - **WF:02** — popup trên nền 01 làm mờ: icon "!" cam, "**Bạn chưa có mật khẩu**", "**Vui lòng tạo mật khẩu để tiếp tục đổi số điện thoại.**", nút **Hủy** (xám) / **Tạo mật khẩu** (xanh).
    - **WF:03 Tạo mật khẩu** — "‹" trên header, tiêu đề "**Tạo mật khẩu**", ô "**Mật khẩu mới** \*" và "**Xác nhận mật khẩu mới** \*" (icon khoá, icon mắt ẩn/hiện), helper "ⓘ Mật khẩu 8–16 ký tự, gồm chữ cái, số và ký tự đặc biệt", nút **Hủy** (hồng) / **Xác nhận** (xanh). Không có ô Mật khẩu hiện tại.
    - **WF:03a** — cùng màn 03, banner xanh "✓ **Tạo mật khẩu thành công.**" có nút **✕**; hai ô **vẫn còn giá trị**, nút Hủy / Xác nhận **vẫn hiện và trông bấm được**.
    - Chú thích dưới: "Truy cập trực tiếp: Màn 00 → Màn 03" · "Sau khi hiển thị thông báo thành công tại màn 03 → Quay về màn 01" · "**Cả hai cách truy cập đều thông báo thành công tại màn 03 trước khi về màn 01.**" (Đ-03).
  - **Đối chiếu chữ §5 ↔ ảnh:** tiêu đề / nội dung popup 02, tiêu đề 03, tên 2 ô, câu thành công 03a, nút "Hủy / Tạo mật khẩu" (02), "Hủy / Xác nhận" (03) **khớp** `US12:42-44`. Lệch: helper mật khẩu WF:03 (Đ-08), chú thích "cả hai cách … về màn 01" (Đ-03), nút "‹" và ✕ không có trong chữ (Đ-02, Đ-04), menu WF:00 khác US5 màn 07 (Đ-17).
  - **Figma giao diện thật** (Gopany v1.1, trang "Mobile app"): **không kiểm được Figma** trong phiên (MCP chưa xác thực). Không tính là thiếu nguồn.

### 1.2 Spec liên quan

| Spec | Trong `tailieu/`? | Dùng để |
|---|---|---|
| US5 Thông tin tài khoản | Có | Menu 07 có "Đổi mật khẩu" (`US5:48`); màn 01 = màn 08 / 08b (`US5:49-50`); **đổi SĐT = màn 09 (đổi) có ô mật khẩu hiện tại + SĐT mới trên cùng một màn** (`US5:52`, BR4 `US5:64`, AC12 `US5:94`, AC14 sai mật khẩu `US5:96`); thêm SĐT lần đầu không hỏi mật khẩu, "dùng được cho tài khoản Google chưa có mật khẩu" (BR3 `US5:63`, AC7 `US5:88`); **BR5 "Google chưa có mật khẩu muốn đổi SĐT phải đặt mật khẩu trước qua Quên mật khẩu (US4)"** (`US5:65`); **AC18 cũ bị gạch, AC18a "Ẩn nút đổi số điện thoại đối với tài khoản google (đổi SĐT cho tài khoản Google sẽ thực hiện ở task khác)"** (`US5:100-101`); AC11 "đăng nhập được bằng SĐT + mật khẩu hiện tại (nếu có)" (`US5:92`); "Đổi mật khẩu khi đang đăng nhập (giữ như hiện tại)" ngoài phạm vi (`US5:31`); BE đồng bộ Keycloak (`US5:119`) |
| US9 Google | Có | Tài khoản tạo bằng Google **không có mật khẩu**, đặt qua Quên mật khẩu, đặt xong vẫn dùng Google (BR6 `US9:61`, AC12 `US9:85`); email Google trùng tài khoản có sẵn → **đăng nhập vào tài khoản đó** (BR2 `US9:57`) ⇒ "tài khoản dùng Google" có thể đã có mật khẩu; **iOS: Google chỉ đăng nhập tài khoản đã có** (BR4 `US9:59`) ⇒ tài khoản Google test phải tạo trên Android / Web; khóa mật khẩu không chặn Google (BR8 `US9:63`) |
| US3 Đăng nhập | Có | Tài khoản có email + SĐT đăng nhập được bằng **cả hai, cùng một mật khẩu** (BR2 `US3:54`, AC7 `US3:76`, `EPIC-SDT:85`); khóa 5 lần / 15 phút, đặt lại mật khẩu qua US4 gỡ khóa (BR4 `US3:56`); Google chưa đặt mật khẩu nhập email + mật khẩu → báo như sai thông tin, có đếm (BR6 `US3:58`, AC9 `US3:78`) |
| US4 Quên mật khẩu | Có (đối chiếu, ngoài phạm vi US12 `US12:25`) | Đường **thứ hai** để tài khoản Google có mật khẩu (BR6 `US4:64`, AC22 `US4:100`); sau khi đặt: **đăng xuất mọi thiết bị kể cả thiết bị đang dùng**, gỡ khóa (BR4 `US4:62`, AC16 `US4:92`, `EPIC-SDT:103`); "Đổi mật khẩu khi đang đăng nhập (giữ như hiện tại)" ngoài phạm vi (`US4:34`) |
| US1 / US6 + Epic §6 | Có | Quy định mật khẩu trong tài liệu: "8–16 ký tự, có chữ, có số, có ký tự đặc biệt, không khoảng trắng, không dấu tiếng Việt … *(chờ Chiến xác nhận chữ hoa + chữ thường)*" (`US1:58`, `US6:59`, `EPIC-SDT:101`, Epic open question #2 `EPIC-SDT:161`); thông báo lỗi `US1:90-91`, `US4:89-90`, `US6:92-93`; quy ước chung: chưa nhập đủ → nút mờ, đang gửi → loading không gửi trùng, mất mạng / lỗi hệ thống (`EPIC-SDT:125-128`) |
| Bảng nội dung thông báo (`TB`) | Có | Màn mật khẩu: chưa nhập đủ hai ô → vô hiệu hóa nút (`TB:23`, `TB:32`, `TB:54`); "Mật khẩu phải có từ 8–16 ký tự, bao gồm chữ hoa, chữ thường, số và ký tự đặc biệt" (`TB:24`, `TB:33`, `TB:55`); không khớp: "Mật khẩu không khớp vui lòng nhập lại" (`TB:25`) / "Mật khẩu xác nhận không khớp. Vui lòng nhập lại." (`TB:56`) |
| Luồng **Đổi mật khẩu hiện có** | **Không có tài liệu** (US5 / US4 chỉ ghi "giữ như hiện tại") | AC07 / AC10 / BR05 dẫn "luồng hiện có" → baseline phải **ĐO & GHI** trên build hiện tại (Q-11) |
| Rule mobile `qa-testcase-mobile/skill.md` | Có | Khối thiết bị `model – OS – App v__`; MOBILE_CHUNG MB_01–MB_32 chỉ tham chiếu |

### 1.3 Đã chốt ở US4 / US9 — tái dùng, KHÔNG hỏi lại

- **Quy định mật khẩu** = 8–16 ký tự, **bao gồm chữ hoa, chữ thường, số và ký tự đặc biệt** — US4 Q-26 trả lời theo Figma (PdM Hường 2026-10-16, `US4-AS` dòng Q-26 và mục 4 dòng 19). Tài liệu US1 / US4 / US6 / Epic §6 **chưa cập nhật** (Đ-08). Biên khoảng trắng / chữ có dấu / ô toàn khoảng trắng còn **mở** ở US4 Q-31 (Hồng giả định cấm khoảng trắng) → US12 dùng lại, không hỏi riêng (GA-06).
- **Tài khoản Google đặt được mật khẩu qua Quên mật khẩu** — US4 Q-04 (a) đã xác nhận; US9 BR6 / Epic #11 chưa sửa chữ (`US9-AS` Q-06).
- **"Đăng xuất mọi thiết bị" của US4** = mọi phiên (app + web, "Lưu đăng nhập", phiên Google), thiết bị khác về màn đăng nhập ở **lần gọi API kế tiếp** — US4 Q-05 đã xác nhận. Chỉ áp cho Quên mật khẩu; US12 chưa nói (Q-03).
- **Khóa mật khẩu không chặn Google** — US3 BR4 bản final (`US3:56`), US9 BR8 (`US9:63`).

## 2. Trục truy vết

### 2.1 Business Rule (trục chính) — 8

| BR | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| BR01 | Hiển thị theo trạng thái | Tạo / Đổi mật khẩu dựa trên **trạng thái mật khẩu thực tế** của tài khoản; Google đã tạo mật khẩu vẫn dùng Đổi | `US12:50` |
| BR02 | Màn Tạo | Google chưa có mật khẩu: "Tạo mật khẩu" ở mục chức năng + tiêu đề; nút **Xác nhận**; không nhập / xác thực Mật khẩu hiện tại | `US12:51` |
| BR03 | Thông báo trong đổi SĐT | Đổi SĐT cần mật khẩu + chưa có mật khẩu → thông báo có nút điều hướng trực tiếp; **không** áp cho thêm SĐT lần đầu | `US12:52` |
| BR04 | Một chức năng, hai lối vào | Cùng màn Tạo mật khẩu cho truy cập trực tiếp từ Tài khoản và từ thông báo đổi SĐT | `US12:53` |
| BR05 | Chuyển trạng thái | Tạo xong → đã có mật khẩu; lần sau hiện Đổi mật khẩu và yêu cầu mật khẩu hiện tại theo luồng hiện có | `US12:54` |
| BR06 | Sau thành công | Thông báo **tại màn 03** cho cả hai lối; **chỉ** lối đổi SĐT điều hướng về 01 sau thông báo; trực tiếp → kết thúc luồng; tạo mật khẩu ≠ đã đổi SĐT | `US12:55` |
| BR07 | Giữ chính sách | Chính sách mật khẩu, kiểm tra trường, xử lý lỗi giữ logic hiện có ngoài điều chỉnh US12 | `US12:56` |
| BR08 | Đăng nhập | Tạo xong đăng nhập được bằng **email + mật khẩu** | `US12:57` |

### 2.2 Acceptance Criteria → BR

| AC | Kịch bản | Dòng | BR | Ghi chú |
|---|---|---|---|---|
| AC01 | Google chưa có mật khẩu mở phần tài khoản → mục **Tạo mật khẩu** thay **Đổi mật khẩu** | `US12:63` | BR01, BR02 | WF:00 |
| AC02 | Chưa có mật khẩu, đổi SĐT tới bước cần mật khẩu → "Bạn chưa có mật khẩu" + nội dung + **Hủy / Tạo mật khẩu** | `US12:64` | BR03 | Điểm bật popup → Đ-05, Q-05; US5 AC18a ẩn bút → Đ-10 |
| AC03 | Hủy tại thông báo → đóng, ở lại màn trước đó, không tạo | `US12:65` | BR03 | UF: "ở lại màn 01" |
| AC04 | Chọn Tạo mật khẩu (thông báo) hoặc mục Tạo mật khẩu (Tài khoản) → màn Tạo mật khẩu: 2 ô + nút **Xác nhận**, không Mật khẩu hiện tại | `US12:66` | BR02, BR04 | Nhãn nút → Đ-01 |
| AC05 | Gửi thông tin → kiểm theo chính sách hiện có; không hợp lệ → lỗi, không ghi nhận thành công | `US12:67` | BR07 | |
| AC06 | Thành công → "Tạo mật khẩu thành công." tại 03 cả hai lối; từ đổi SĐT → về 01; trực tiếp → kết thúc; hiển thị lại Tài khoản → Đổi mật khẩu | `US12:68` | BR06, BR05 | "Kết thúc" về đâu → Đ-03 |
| AC07 | Đã có mật khẩu: Đổi mật khẩu / đổi SĐT → giữ luồng hiện tại, không thông báo tạo lần đầu | `US12:69` | BR01, BR05 | Luồng hiện có không có tài liệu → Q-11 |
| AC08 | Chưa có mật khẩu thêm SĐT lần đầu → không bắt tạo mật khẩu; tiếp tục thêm SĐT + OTP hiện có | `US12:70` | BR03 | `US5:63`, `US5:88` |
| AC09 | Thành công từ đổi SĐT → thấy thông báo tại 03 **trước** khi chuyển về 01 | `US12:71` | BR06 | Thời lượng / tự chuyển hay bấm ✕ → Q-04 |
| AC10 | Hiển thị lại Tài khoản sau khi đã tạo → Đổi mật khẩu; luồng đổi mật khẩu hiện có | `US12:72` | BR01, BR05 | Trùng vế cuối AC06 |
| AC11 | Màn 03 chưa nhập đủ thông tin hai ô → vô hiệu hóa nút xác nhận | `US12:73` | BR07, BR02 | "Đủ" = mỗi ô ≥1 ký tự (`TB:23`, `US4:88`) → GA-06 |
| AC12 | Mật khẩu không hợp lệ → lỗi dưới ô Mật khẩu mới "Mật khẩu phải có 8-16 ký tự, bao gồm chữ hoa, chữ thường, số và ký tự đặc biệt." | `US12:74` | BR07 | 4 bản câu chữ → Đ-08 |
| AC13 | Không khớp → lỗi dưới ô Xác nhận "Mật khẩu xác nhận không khớp." | `US12:75` | BR07 | 3 bản câu chữ → Đ-09 |

**Độ phủ BR ← AC:** BR01 (AC01, 07, 10) · BR02 (AC01, 04, 11) · BR03 (AC02, 03, 08) · BR04 (AC04) · BR05 (AC06, 07, 10) · BR06 (AC06, 09) · BR07 (AC05, 11, 12, 13) · **BR08 (không có AC)**. **7/8 BR có ≥1 AC.**

### 2.3 Quy tắc có trong BR / §3 / §5 nhưng không có AC riêng (case ghi Trace theo BR hoặc mục)

- **BR08** đăng nhập email + mật khẩu sau khi tạo — không AC; mở rộng SĐT + mật khẩu theo US3 BR2 (GA-07); Google vẫn đăng nhập được (US9 BR6).
- **BR01 "trạng thái thực tế"**: tài khoản Google đã có mật khẩu bằng **US4** (không qua US12) → Đổi; tài khoản email / SĐT **gộp Google** (US9 BR2) → Đổi; trạng thái phải theo server, không theo cache máy (thiết bị 2, web) → Q-02.
- **BR02 vế "không phải xác thực Mật khẩu hiện tại"** ⇒ bất biến bảo mật ngược: tài khoản **đã có** mật khẩu không có đường nào vào màn Tạo / đặt mật khẩu mà không qua mật khẩu hiện tại (UI cũ, thiết bị 2, Back về 03a, khôi phục app, deep link nếu có, gọi API) → GA-02, Q-02.
- **BR03 vế loại trừ**: thêm SĐT lần đầu không hiện popup — có AC08; thêm **email** (`US5:66` cần mật khẩu hiện tại) không áp vì tài khoản Google luôn có email.
- **BR06 vế cuối** "tạo mật khẩu ≠ đã đổi SĐT": về 01 SĐT **giữ nguyên số cũ**; bấm bút lại → màn 09 có ô mật khẩu hiện tại, nhập mật khẩu vừa tạo → gửi OTP được (E2E nối US5 AC12–AC17).
- **§5 màn 03 nút Hủy** (`US12:43`, WF:03) và **"‹" trên header** (WF:03): không có BR / AC / UF → Q-01.
- **§3 "Sau khi tạo thành công, hiển thị Đổi mật khẩu cho lần truy cập tiếp theo"** (`US12:20`) — có AC10; cần kiểm cả **ngay lập tức** (không đăng xuất / đăng nhập lại) và sau khi kill app.
- **WF:03 icon mắt ẩn / hiện** trên hai ô — không có chữ; xử như các màn mật khẩu khác ("nút Hiện" `US1:48`, `US4:52`).

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `security-test` | **Có — HARD GATE** | Feature **cấp credential đăng nhập** (mật khẩu) cho tài khoản **mà không cần mật khẩu hiện tại, OTP hay xác thực lại** (BR02 `US12:51`, AC04 `US12:66`) — chỉ dựa vào phiên đang mở; quyền vào màn Tạo phụ thuộc **trạng thái mật khẩu phía server** (BR01 `US12:50`). Nếu server không chặn "tạo" khi đã có mật khẩu → **đường vòng đổi mật khẩu không cần mật khẩu cũ** (chiếm tài khoản). Sau khi tạo mở thêm lối đăng nhập email / SĐT + mật khẩu (BR08) và luồng **đổi SĐT** (thay định danh đăng nhập, `US5:64`). Phiên các thiết bị khác không được đặc tả (Q-03) trong khi luồng tương tự US4 đăng xuất mọi thiết bị (`US4:62`). Auth flow → hard gate theo `RISK_LANES:180` |
| `regression-scope` | **Có** | Đụng luồng vừa ship / đang ship: menu Tài khoản (`US5:48`), **đổi SĐT US5** (bút sửa đang bị ẩn với Google theo AC18a `US5:101` → nay phải hiện), thêm SĐT lần đầu (AC08), **Đổi mật khẩu hiện có** (không có tài liệu), đăng nhập US3 (Google chưa mật khẩu nhập mật khẩu → sai; khóa 5 lần), Quên mật khẩu US4 với email Google (AC22 `US4:100`), đăng nhập Google US9; BE dùng chung web + mobile, release riêng (`EPIC-SDT:180`) |
| `cross-service-e2e` | **Có — flag, không châm hard gate** | Credential nằm ở **Keycloak**, trạng thái "đã có mật khẩu" + đổi SĐT ở BE app, phiên Google qua IdP Google (`US5:119` đồng bộ Keycloak, `US4:106`, Epic #1 Keycloak chưa chốt `EPIC-SDT:160`). BR01 / BR08 đúng-sai phụ thuộc hai bên đồng bộ. Không có contract API nào trong tài liệu → không châm hard gate; verify bằng E2E (tạo trên app → đăng nhập email / SĐT + mật khẩu trên thiết bị khác / web) |
| `flaky-risk` | **Có** | AC09: thông báo tại 03 **rồi mới** tự chuyển về 01 — phụ thuộc thời lượng banner; trạng thái mật khẩu giữa 2 thiết bị / cache; thu hồi phiên "ở lần gọi API kế tiếp" (nếu áp như US4); mất mạng lúc bấm Xác nhận (request tới BE nhưng response rớt → thử lại gặp "đã có mật khẩu"); khóa 15 phút (US3) |
| `data-integrity` | Không (ghi chú) | Không tiền / tồn / số dư / migration. Việc **không đảo ngược** được trạng thái "đã có mật khẩu" làm **tiêu tài khoản test** (RK-01), không phải hỏng dữ liệu nghiệp vụ |
| `multi-tenant-isolation` | Không | Mật khẩu ở cấp **tài khoản**, không theo workspace; WF:00 mở từ một workspace nhưng không có quy tắc cô lập. Chỉ ĐO: tạo ở workspace A, chuyển workspace B vẫn thấy Đổi mật khẩu |
| `no-ac-source` | Không | §1 |

Số flag (ngoài `no-ac-source`): **4** (`security-test`, `regression-scope`, `cross-service-e2e`, `flaky-risk`); hard gate: **1** (`security-test`). → **lane high-risk** (≥4 flag **và** có hard gate).

**Gate high-risk:** áp quyết định thường trực của Hồng (2026-10-30) → tiếp Phase 2–3 shift-left, `status: high-risk-confirmed`, không dừng hỏi.

**Test depth:** Happy / Edge / Error phủ đủ BR01–BR08 + AC01–AC13 + vế không có AC (§2.3) **× 2 nền tảng × 2 lối vào** (trực tiếp / từ đổi SĐT) + **security black-box** (ma trận trạng thái mật khẩu × đường vào) + **exploratory + a11y + automation regression** (mobile native chưa có stack → regression manual, đánh dấu candidate — GA-10).

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC01–AC13 trên iOS và Android, mỗi AC liên quan màn 03 chạy ở **cả hai lối vào** (BR04) |
| `system` | State-transition tài khoản: **chưa có MK → (Tạo) → đã có MK**; màn 03: rỗng → nhập dở (nút tắt) → lỗi → hợp lệ → đang gửi → 03a → {01 · kết thúc} | Bảng quyết định: trạng thái MK (chưa / đã qua US12 / đã qua US4 / tài khoản email-SĐT gộp Google) × có / chưa SĐT × lối vào (00 / bút SĐT / thêm SĐT) × nền tảng; biên mật khẩu 7 / 8 / 16 / 17 ký tự, thiếu từng loại ký tự, không khớp, khớp sau sửa |
| `e2e` | App ↔ BE ↔ Keycloak ↔ Google IdP | Tạo trên app → đăng xuất → đăng nhập **email + MK** và **SĐT + MK** (Android, iOS, web) → vẫn đăng nhập Google; tạo từ lối đổi SĐT → về 01 → bấm bút → 09 nhập MK vừa tạo → OTP số mới → số mới đăng nhập được (US5 AC17); sau tạo, Đổi mật khẩu yêu cầu MK vừa tạo (BR05) |
| `security-test` (black-box) | Hard gate | (1) Tài khoản đã có MK (G2, G3, G4) không thấy Tạo ở mọi lối; (2) **2 thiết bị**: A tạo xong, B (menu / màn 03 đang mở từ trước) bấm Xác nhận → server từ chối, MK của A còn hiệu lực, MK B nhập không đăng nhập được; (3) Back hệ thống / vuốt về 03a rồi Xác nhận lần 2 → không ghi đè; (4) kill app ở 03 → mở lại; (5) deep link / khôi phục route vào màn Tạo khi đã có MK (hỏi Dev route); (6) phiên các thiết bị khác sau khi tạo (Q-03); (7) tài khoản bị khóa đăng nhập mật khẩu (Q-08); (8) gọi thẳng API tạo khi đã có MK nếu Dev cấp contract (`qa-api-test`) |
| `regression` | `regression-scope` + high-risk | §7 R1–R9 |
| `exploratory` | high-risk + `flaky-risk` | Mất mạng / chuyển mạng khi bấm Xác nhận; xuống nền / kill ở 03 và 03a; xoay màn hình; bàn phím che nút Hủy / Xác nhận màn nhỏ; **gợi ý "Strong Password" của iOS / trình quản lý mật khẩu Android** tự điền (có thể > 16 ký tự, không đạt quy định); dán mật khẩu; bấm Xác nhận liên tục; bấm ✕ banner rồi thao tác; đổi workspace rồi mở Tài khoản; đăng nhập 2 thiết bị khác nền tảng |
| `a11y` | UI mới, high-risk có UI | VoiceOver / TalkBack: popup 02 nhận focus, đọc tiêu đề + nội dung + 2 nút; ô mật khẩu có nhãn "Mật khẩu mới" / "Xác nhận mật khẩu mới", dấu \* bắt buộc; icon mắt có nhãn và trạng thái; nút Xác nhận tắt đọc "đã tắt"; lỗi dưới ô được đọc khi xuất hiện; **banner 03a được đọc trước khi tự chuyển về 01** (AC09); cỡ chữ lớn nhất không vỡ helper / 2 nút ngang; tương phản nút Hủy hồng |
| `perf-smoke` | Không bật riêng | Chỉ ĐO & GHI thời lượng banner 03a trước khi chuyển (AC09) và thời gian từ Xác nhận → 03a |

### 3.2 Skill downstream nên load

`qa-test-design` (decision table trạng thái MK × lối vào, state-transition, boundary mật khẩu) · `qa-test-types` · `qa-test-data` (ma trận tài khoản Google, tài khoản "cháy" sau mỗi lần tạo — §5) · `qa-testcase-mobile` (khối thiết bị, MOBILE_CHUNG tham chiếu, Expected theo bước) · `qa-test-case-writing` (template 15 cột, Trace BR) · `qa-defect` · `qa-exit-criteria` · `qa-api-test` **chỉ khi** Dev cấp contract API tạo mật khẩu (Q-13). Không `qa-e2e-playwright` (app native; phần web chỉ đăng nhập đối chiếu).

## 4. Điểm vênh (Đ-xx)

### 4.1 Nội bộ US12 (chữ ↔ chữ, chữ ↔ ảnh)

| # | Điểm vênh | Chỗ A | Chỗ B | Câu |
|---|---|---|---|---|
| Đ-01 | **Nhãn nút thực hiện ở màn 03**: §3 "nút thực hiện là **Tạo mật khẩu**" | `US12:15` | BR02 "nút thực hiện là **Xác nhận**" (`US12:51`), AC04 (`US12:66`), §5 màn 03 "Hủy / Xác nhận" (`US12:43`), WF:03, UF "Nhấn Xác nhận" — 4 nguồn chọn "Xác nhận" | Q-14 → GA-01 |
| Đ-02 | **Nút Hủy và "‹" ở màn 03 không có hành vi**: §5 có Hủy, WF:03 có thêm "‹" header | `US12:43`, WF:03 | Không BR / AC / UF nào nói Hủy / "‹" / Back hệ thống / vuốt iOS về đâu ở **mỗi lối vào** (từ 00 → về menu hay màn workspace? từ popup 02 → về 01 hay lại popup?), dữ liệu đã nhập bị bỏ, có hỏi xác nhận không | Q-01 → GA-03 |
| Đ-03 | **"Kết thúc luồng tạo mật khẩu trực tiếp" không nói về màn nào** | §5 03a (`US12:44`), BR06 (`US12:55`), AC06 (`US12:68`), UF | Ở lại 03 (banner + ô còn giá trị, WF:03a), tự đóng 03 về menu 00 / màn workspace, hay chờ bấm ✕? **Chú thích WF** "Cả hai cách truy cập đều thông báo thành công tại màn 03 **trước khi về màn 01**" ⇒ đọc được là lối trực tiếp **cũng** về 01 — **trái** BR06 "Truy cập trực tiếp … không áp dụng điều hướng này" | Q-04 → Chờ Q-04 (màn đích lối trực tiếp) |
| Đ-04 | **Trạng thái 03a vẫn cho thao tác**: WF:03a banner có ✕, hai ô còn giá trị, Hủy / Xác nhận vẫn hiện | WF:03a | AC09 "thấy thông báo … trước khi hệ thống chuyển về 01" (`US12:71`) — không nói thời lượng, tự chuyển hay sau ✕, nút có bị khoá trong lúc banner không. Bấm **Xác nhận lần 2** lúc tài khoản đã có MK = đúng ca bảo mật GA-02 | Q-04, Q-02 |
| Đ-05 | **Điểm bật popup 02**: AC02 "đến **bước cần mật khẩu**"; UF "Chọn Đổi số điện thoại (tại bước cần mật khẩu)" | `US12:64`, UF | WF:01→02 popup bật trên nền 01 **ngay khi bấm bút sửa SĐT**; US5 màn 09 (đổi) đặt ô mật khẩu hiện tại **cùng màn** với SĐT mới (`US5:52`) ⇒ "bước cần mật khẩu" = bấm bút (trước khi mở 09)? AC03 "ở lại **màn trước đó**" = 01 (UF) chỉ đúng nếu popup bật trên 01 | Q-05 → GA-04 |
| Đ-06 | **"Tiếp tục đổi số điện thoại sau khi tạo"**: US "để tạo mật khẩu **và tiếp tục xác nhận đổi số điện thoại**"; §3 "tiếp tục đổi số điện thoại sau khi tạo thành công" | `US12:9`, `US12:18` | BR06 / AC06 / UF: về **01** rồi "Kết thúc" — không tự mở 09; BR06 "tạo mật khẩu thành công chưa đồng nghĩa đã đổi SĐT" (`US12:55`) ⇒ người dùng tự bấm bút lại | Q-05 → GA-04 |
| Đ-07 | **Phạm vi tài khoản**: tiêu đề, US, BR02, AC01 nói "**tài khoản Google** chưa có mật khẩu" | `US12:9`, `:51`, `:63` | BR01 "trạng thái mật khẩu thực tế", BR03 / AC02 / AC08 nói "tài khoản chưa có mật khẩu" (không giới hạn Google) (`US12:50`, `:52`, `:64`, `:70`). Theo Epic chỉ tài khoản tạo bằng Google không có MK (US1 BR5, US6 BR5 bắt tạo MK; form cũ có MK `EPIC-SDT:27`) — nhưng tài khoản **được mời** / dữ liệu cũ thì chưa rõ (US9-AS Q-02) | Q-12 → GA-09 |
| Đ-08 | **Câu lỗi + quy định mật khẩu có 4 bản**: AC12 "Mật khẩu phải có **8-16** ký tự, bao gồm **chữ hoa, chữ thường**, số và ký tự đặc biệt." | `US12:74` | (a) `TB:24/33/55` "… có **từ 8–16** ký tự, bao gồm chữ hoa, chữ thường, số và ký tự đặc biệt" (khớp quy định đã chốt US4 Q-26); (b) US1 / US4 / US6 "… **gồm chữ, số** và ký tự đặc biệt, **không có khoảng trắng hoặc dấu tiếng Việt**." (`US1:90`, `US4:89`, `US6:92`) — **spec chưa cập nhật** theo Q-26; Epic §6 + open question #2 vẫn "chờ Chiến" (`EPIC-SDT:101`, `:161`); (c) **helper WF:03** "Mật khẩu 8–16 ký tự, gồm **chữ cái**, số và ký tự đặc biệt" — **không** đòi hoa / thường ⇒ FE có thể kiểm theo helper | Q-07 → GA-06 (phần biên oos) |
| Đ-09 | **Câu lỗi không khớp có 3 bản**: AC13 "Mật khẩu xác nhận không khớp." | `US12:75` | `TB:25` "Mật khẩu không khớp vui lòng nhập lại"; `TB:56`, `US1:91`, `US4:90` "Mật khẩu xác nhận không khớp. Vui lòng nhập lại." (US4 Q-27 còn mở: lấy tài liệu hay Figma). BR07 "giữ xử lý lỗi hiện có" ⇒ không rõ bản nào là "hiện có" | Q-07 → GA-06 |

### 4.2 Giữa US12 và tài liệu liên quan

| # | Điểm vênh | US12 | Tài liệu kia | Câu |
|---|---|---|---|---|
| Đ-10 | **US5 chưa cập nhật theo US12 — điều kiện tiên quyết của popup 02.** US12: Google chưa MK bấm đổi SĐT → popup 02 → Tạo mật khẩu | `US12:17-18`, BR03, AC02 | US5 **BR5** "phải đặt mật khẩu trước qua Quên mật khẩu (US4)" (`US5:65`); **AC18a** "**Ẩn nút đổi số điện thoại đối với tài khoản google** (… sẽ thực hiện ở task khác)" (`US5:101`); §8 phụ thuộc US4 (`US5:117`); Epic §5 "Design còn cần bổ sung: trạng thái tài khoản Google chưa có mật khẩu bấm đổi SĐT (US5)" (`EPIC-SDT:74`). Nếu AC18a đã được làm → **bút sửa SĐT bị ẩn → popup 02 không bao giờ hiện**. AC18a còn đọc được là ẩn với **mọi** tài khoản Google (kể cả đã có MK) — trái AC07 | Q-06 → GA-05 |
| Đ-11 | **Đường thứ hai để có mật khẩu**: US12 không nhắc Quên mật khẩu; ngoài phạm vi "thay đổi luồng Quên mật khẩu" | `US12:25` | US9 BR6 / AC12, US4 BR6 / AC22, Epic "Đã chốt: tài khoản Google đặt mật khẩu qua Quên mật khẩu" (`EPIC-SDT:147`, `:168`) — **vẫn hiệu lực** ⇒ tài khoản Google đặt MK qua US4 phải hiện **Đổi** (BR01). Epic / US9 chưa nhắc US12 → spec chưa cập nhật | (không hỏi — test theo BR01; ghi R5) |
| Đ-12 | **Phiên đăng nhập sau khi tạo mật khẩu**: US12 không nói gì; AC06 / AC09 ngầm định **thiết bị hiện tại vẫn đăng nhập** (hiện banner rồi về 01) | `US12:68`, `:71` | US4: đặt mật khẩu → **đăng xuất mọi thiết bị kể cả thiết bị đang dùng**, không tự đăng nhập (`US4:62`, `US4:92`, `EPIC-SDT:103`; US4 Q-05). Đổi mật khẩu hiện có: không có tài liệu. Nếu BE dùng lại API đặt lại MK của US4 → thiết bị hiện tại bị đá ra, AC09 hỏng; nếu không thu hồi → phiên Google ở máy khác / web giữ nguyên | Q-03 → Chờ Q-03 (thiết bị khác) |
| Đ-13 | **BR08 chỉ nói email + mật khẩu** | `US12:57` | US3 BR2 / AC7 + Epic §6: tài khoản có email **và** SĐT đăng nhập được bằng **cả hai, cùng một mật khẩu** (`US3:54`, `US3:76`, `EPIC-SDT:85`); US5 AC11 "đăng nhập được bằng SĐT + mật khẩu hiện tại (nếu có)" (`US5:92`); US9 BR6 "đặt xong vẫn dùng Google như cũ" (`US9:61`) | Q-09 → GA-07 |
| Đ-14 | **Tạm khóa đăng nhập mật khẩu**: US12 không nói | — | Google chưa MK nhập email + MK bị đếm sai (US3 AC9 `US3:78`, "kể cả tài khoản Google chưa đặt mật khẩu"), 5 lần → khóa 15 phút (`US3:56`); **chỉ US4 gỡ khóa** (`US3:56`, `US3:82`). Tạo qua US12 trong lúc bị khóa → BR08 đăng nhập ngay được không? | Q-08 |
| Đ-15 | **"Luồng Đổi mật khẩu hiện có" không có tài liệu** | AC07, AC10, BR05 (`US12:69`, `:72`, `:54`) | US5 / US4 chỉ ghi "Đổi mật khẩu khi đang đăng nhập (giữ như hiện tại)" (`US5:31`, `US4:34`); Epic: "trên mobile, đăng nhập và quên mật khẩu đang mở trang web" (`EPIC-SDT:28`) — Đổi mật khẩu hiện có là màn native hay web? | Q-11 |
| Đ-16 | **Story chưa gắn vào Epic**: US12 không có trong bảng story Epic (`EPIC-SDT:42-51`); tiêu đề "[EPIC Đăng ký/đăng nhập]"; không version / BA / trạng thái / nền tảng; §8, §9 trống | `US12` toàn file | Mọi story EPIC-SĐT có dòng Tóm tắt (Nền tảng, Màn, Số AC, Trạng thái) và Phụ trách (vd `US5:3-5`) | Q-10 (nền tảng) · ghi phụ thuộc BA §6 |
| Đ-17 | **Menu WF:00 khác màn 07 US5**: WF:00 không có nhãn "Mới" ở Thông tin tài khoản, "Điều khoản và **Chính sách bảo mật**", **Đăng xuất trước Xóa tài khoản** | WF:00 | US5 màn 07: "Thông tin tài khoản … nhãn 'Mới' · Đổi mật khẩu · Cài đặt thông báo · Thoát workspace · Điều khoản và chính sách · Xóa tài khoản · Đăng xuất" (`US5:48`). WF:00 là ảnh chụp app → coi là hiện trạng; US12 chỉ assert mục Tạo / Đổi mật khẩu ở **vị trí thứ 2** | (không hỏi — regression theo app hiện tại) |
| Đ-18 | **Không xác thực lại khi tạo mật khẩu**: màn 03 chỉ cần phiên đang mở | BR02, AC04 | US4 đặt mật khẩu cần OTP email / Zalo + giới hạn 10 phút (`US4:64-65`); Epic bỏ email thông báo bảo mật (`EPIC-SDT:136`) ⇒ người cầm máy đang đăng nhập đặt được MK rồi đăng nhập nơi khác bằng email + MK, chủ tài khoản không được báo. Không phải lỗi tài liệu — **rủi ro sản phẩm** cần PO ghi nhận | Q-15 (không chặn) |

## 5. Môi trường và dữ liệu test cần có

**Thiết bị thật** (DoD EPIC-SĐT `EPIC-SDT:201`: 2 iOS + 2 Android; `qa-testcase-mobile`):
- iOS: 1 máy iOS mới nhất + 1 máy iOS thấp nhất app hỗ trợ (hỏi Dev); 1 máy màn nhỏ (iPhone SE) cho bàn phím che 2 nút. Build TestFlight có US12. Kiểm **gợi ý Strong Password / iCloud Keychain** ở ô "Mật khẩu mới".
- Android: 1 máy mới nhất + 1 máy thấp nhất; **1 máy điều hướng 3 nút + 1 máy cử chỉ** (Back hệ thống ở 02 / 03 / 03a). Build APK / internal track. Kiểm Google Password Manager tự điền.
- Khối thông tin: `model – OS – App v__` (chưa biết phiên bản app → để trống).
- **Web Gopany** (Chrome) để đối chiếu BR08: đăng nhập email + MK / SĐT + MK sau khi tạo trên mobile; xem phiên web có bị thu hồi (Q-03).
- Proxy / throttle (Charles / Proxyman; iOS Network Link Conditioner) cho mất mạng khi bấm Xác nhận, response rớt.
- **Chụp baseline** màn / luồng **Đổi mật khẩu hiện có** và đổi SĐT trên **build trước US12** (Q-11) để làm regression.

**Ma trận tài khoản** (mỗi tài khoản = 1 dòng trong Data; tài khoản Google phải **tạo trên Android / Web** vì iOS chỉ đăng nhập tài khoản đã có `US9:59`):

| Mã | Trạng thái | Dùng cho | Chuẩn bị | Tiêu hao |
|---|---|---|---|---|
| G0 | Tạo bằng Google, **chưa MK, chưa SĐT** | AC01, AC04 lối trực tiếp, AC05, AC11–AC13, AC06 trực tiếp, AC10, BR08 (email + MK); AC08 thêm SĐT lần đầu không popup | Gmail test mới → "Tiếp tục với Google" trên Android / Web | **1 tài khoản / lần tạo thành công** |
| G1 | Tạo bằng Google, **chưa MK, đã có SĐT** (thêm qua US5 AC7–AC11 hoặc ChatGoni US7) | AC02, AC03, AC04 từ popup, AC06 / AC09 lối đổi SĐT, E2E 09 với MK vừa tạo, BR08 SĐT + MK | G0 + 1 SĐT Zalo (1 SĐT 1 tài khoản `EPIC-SDT:80`; OTP 5 mã / 24 giờ `EPIC-SDT:110`) | 1 tài khoản + 1 SĐT (SĐT được giải phóng nếu chạy hết đổi SĐT `US5:64`) |
| G2 | Tạo bằng Google, **đã đặt MK qua Quên mật khẩu (US4)** | BR01 "trạng thái thực tế": hiện **Đổi**; AC07 (bút SĐT → 09); không popup | G0 → US4 với email Google | Không tiêu thêm |
| G3 | Google đã tạo MK **qua US12** | AC10, BR05 (Đổi yêu cầu MK vừa tạo), security: không vào lại được màn Tạo | Kết quả của G0 / G1 sau happy-path | — |
| G4 | Đăng ký **email (US6)** có MK, sau đó đăng nhập Google cùng email (gộp `US9:57`) | BR01: Đổi mật khẩu dù đăng nhập bằng Google | Gmail đăng ký email trên Android / Web rồi bấm Google | — |
| G5 | Đăng ký **SĐT (US1)** có MK (+ email nếu có) | AC07 đổi SĐT bình thường (regression), menu Đổi | | — |
| G6 | Google **Workspace** (tên miền công ty, như `nguyenvana@congty.com` WF:01) chưa MK | Như G0 / G1 với email không phải gmail.com (US9-AS Q-12) | Nếu có tenant Google Workspace test | 1 |
| G7 | Google chưa MK, **bị khóa đăng nhập mật khẩu** (nhập email + MK sai 5 lần) | Q-08: tạo MK khi đang khóa → đăng nhập ngay? | Rút ngắn mốc 15 phút (`EPIC-SDT:151`) | 1 |
| G8 | G0 / G1 đăng nhập **2 thiết bị** (A Android, B iOS) + **web** cùng lúc | Q-02 (B còn hiện Tạo / màn 03 mở sẵn → Xác nhận sau khi A đã tạo), Q-03 (phiên B / web sau khi A tạo) | | 1 / lần |
| G9 | Tài khoản cũ (form cũ) có MK | Regression AC07, menu Đổi | Có sẵn trên env | — |

**Hệ quả quan trọng:** mỗi lần tạo **thành công** biến G0 / G1 thành G3 và **không có chức năng nào xoá mật khẩu** → mỗi case kết thúc bằng tạo thành công cần **một tài khoản Google tươi**. Ước tính 1 vòng: lối trực tiếp (2 nền tảng) + lối đổi SĐT (2) + E2E đổi SĐT bằng MK vừa tạo (2) + BR08 email / SĐT (gộp vào trên) + 2 thiết bị (2–3) + Back / 03a Xác nhận lần 2 (2) + mất mạng response rớt (2) + khóa (1) + a11y (2) ⇒ **≥ 16–20 tài khoản Google chưa MK** (mỗi cái là một Gmail thật — tạo Gmail cần xác minh SĐT phía Google) + ~8–10 SĐT Zalo cho G1. Vòng 2 / regression cần bộ mới → **cần Dev reset trạng thái "chưa có mật khẩu"** (Q-13). Không dùng chung tài khoản giữa tester.

**Dữ liệu mật khẩu** (theo quy định US4 Q-26): hợp lệ `Gopany@123` (10), biên `Gopan@1a` (8), 16 ký tự `Gopany@123456789`[:16]; 7 ký tự, 17 ký tự; thiếu chữ hoa / thiếu chữ thường / thiếu số / thiếu ký tự đặc biệt (mỗi loại 1 chuỗi); chỉ khoảng trắng; có khoảng trắng giữa `Gopany @12`, đầu / cuối; chữ có dấu `Gópany@12` (biên theo GA-06); emoji; xác nhận lệch 1 ký tự / lệch hoa-thường; mật khẩu Strong Password iOS (> 16 ký tự, có "-").

## 6. Black-box được vs cần Dev hỗ trợ

| Nhóm | Black-box trên thiết bị thật | Cần Dev hỗ trợ |
|---|---|---|
| Menu Tạo / Đổi theo trạng thái (BR01, AC01, AC07, AC10) | G0–G5, G9 | Nơi xem trạng thái "đã có MK" phía server / Keycloak để đối chiếu |
| Popup 02, Hủy, điều hướng (BR03, AC02, AC03, AC08) | G0, G1 | Xác nhận US5 AC18a đã gỡ / bút SĐT hiện cho Google (Q-06) |
| Màn 03: hiển thị, nút tắt, validate (BR02, BR07, AC04, AC05, AC11–AC13) | Tất cả (theo GA-06) | Quy định FE và BE có kiểm giống nhau không (helper WF:03 khác) |
| Thành công, 03a, về 01 / kết thúc (BR06, AC06, AC09) | Tất cả | — |
| E2E sau tạo: email / SĐT + MK, Google, đổi SĐT bằng MK mới, Đổi mật khẩu (BR05, BR08) | Tất cả (thiết bị + web) | — |
| Bất biến bảo mật: không tạo / ghi đè khi đã có MK (GA-02) | G8 2 thiết bị; Back về 03a; kill / khôi phục app | **Route / deep link** màn Tạo (có không); **contract API** tạo MK để gọi thẳng khi đã có MK; log request |
| Phiên thiết bị khác sau khi tạo (Q-03) | G8 quan sát | Xác nhận hành vi thu hồi phiên; log Keycloak session |
| Khóa đăng nhập (Q-08) | G7 | Rút ngắn 15 phút; reset bộ đếm |
| Mất mạng / response rớt (AC05, BR07) | Cắt mạng trước khi gửi | Fault-injection / delay response để tái lập "đã tạo nhưng app báo lỗi" |
| Tái dùng tài khoản | — | **Công cụ reset trạng thái "chưa có mật khẩu"** cho tài khoản Google (xoá credential Keycloak + cờ BE) hoặc seed hàng loạt; gỡ SĐT để tái dùng số Zalo |

**Yêu cầu Dev (gom lại):** (1) **reset tài khoản Google về "chưa có mật khẩu"** (xoá credential + cờ), hoặc seed sẵn ≥ 20 tài khoản Google chưa MK; (2) gỡ SĐT khỏi tài khoản test / reset bộ đếm OTP theo SĐT (`EPIC-SDT:152`); (3) nơi xem trạng thái MK + danh sách phiên của tài khoản phía server; (4) hành vi server khi gọi "tạo MK" cho tài khoản đã có MK (mã lỗi, thông báo); (5) contract API tạo MK + route / deep link màn Tạo (nếu có); (6) cơ chế thu hồi phiên khi tạo MK (có dùng chung API đặt lại MK của US4 không); (7) rút ngắn mốc khóa 15 phút; (8) build Android + iOS có US12, phiên bản, có feature flag không; OS thấp nhất; (9) app **bản cũ** (chưa US12) chạy với BE mới hiển thị gì cho Google chưa MK (`EPIC-SDT:180` BE deploy trước). Thiếu (1) → vòng 2 cần bộ Gmail mới; thiếu (4)(5) → ca bảo mật chỉ kiểm qua UI.

## 7. Regression cần canh

- **R1 Menu Tài khoản (US5 màn 07 / WF:00):** các mục khác không đổi thứ tự / nhãn so với app hiện tại; tài khoản có MK (G2, G4, G5, G9) vẫn "Đổi mật khẩu" ở cùng vị trí.
- **R2 Thông tin tài khoản + đổi / thêm SĐT (US5):** G5 / G9 bấm bút → 09 có ô mật khẩu hiện tại (AC12–AC17 US5), sai MK báo `US5:96`; G0 "Thêm số điện thoại" → màn chỉ ô SĐT, OTP (AC7–AC11 US5); dòng email Google không có bút (`US5:109`).
- **R3 Đổi mật khẩu hiện có:** so với baseline đã chụp (Q-11) — tài khoản có MK, đổi MK, sai MK hiện tại.
- **R4 Đăng nhập US3:** trước khi tạo, G0 nhập email + MK bất kỳ → "Email/số điện thoại hoặc mật khẩu không đúng." (`US3:78`); sau khi tạo → vào được; khóa 5 lần áp với MK mới; trong thời gian khóa Google vẫn vào (`US3:56`).
- **R5 Quên mật khẩu US4 với email Google:** vẫn chạy (AC22 `US4:100`), đăng xuất mọi thiết bị như cũ; sau US4 menu hiện **Đổi** (BR01).
- **R6 Đăng nhập Google US9:** trước / sau khi tạo MK đều vào đúng tài khoản, đúng workspace; iOS chỉ đăng nhập tài khoản đã có; email Google trùng tài khoản email (G4) không bị đổi sang trạng thái "chưa MK".
- **R7 ChatGoni / hạn mức US7:** tạo MK không đổi hạn mức / Pro; thêm SĐT ở US5 vẫn mở hạn mức cao.
- **R8 Web:** đăng nhập email + MK / SĐT + MK trên web sau khi tạo trên mobile; Đổi mật khẩu trên web (nếu có) yêu cầu MK vừa tạo.
- **R9 MOBILE_CHUNG (MB):** nền / foreground, xoay, cỡ chữ, dark mode, nâng cấp từ bản cũ giữ đăng nhập — tham chiếu, không viết lại.

## 8. Câu hỏi làm rõ (Q-xx)

Nhãn: **CHẶN** = chưa viết / chưa thực thi được nhóm case → Expected `Chờ Q-nn`; **MỘT PHẦN** = viết được phần suy ra từ US12, phần còn lại `Chờ Q-nn` hoặc GA; **KHÔNG CHẶN** = QA có cách xử lý tạm. **oos** = phụ thuộc open question Epic chưa chốt → đóng bằng GA, không chờ BA. Người trả lời ghi cuối tiêu đề.

### Q-01 — Nút **Hủy** và **"‹"** ở màn 03 làm gì ở mỗi lối vào?   [MỘT PHẦN — BA / Design → GA-03]
- **Trích:** §5 màn 03 "nút Hủy / Xác nhận" (`US12:43`); WF:03 có "‹"; UF không vẽ nhánh Hủy. Đ-02.
- **Hỏi:** (a) Lối trực tiếp (từ 00): Hủy / "‹" / Back hệ thống / vuốt iOS về menu Tài khoản (sheet 00 mở lại) hay màn workspace đã mở menu? (b) Lối từ popup 02: về 01 (popup đóng) hay về 01 **kèm popup 02** mở lại? (c) Đã nhập dữ liệu → có hỏi "Bỏ thay đổi?" không; mở lại 03 thì ô trống? (d) Hủy / "‹" có bị khoá khi đang gửi (loading) không?
- **Ảnh hưởng:** nhóm case thoát màn 03 (×2 lối × 2 nền tảng). **QA tạm:** GA-03.

### Q-02 — Server xử lý thế nào khi "tạo mật khẩu" cho tài khoản **đã có** mật khẩu; trạng thái mật khẩu được lấy lúc nào?   [MỘT PHẦN — BA + Dev Chiến; bảo mật]
- **Trích:** BR01 "trạng thái mật khẩu thực tế" (`US12:50`); BR02 không cần MK hiện tại (`US12:51`); BR05 lần sau yêu cầu MK hiện tại (`US12:54`); WF:03a nút Xác nhận còn bấm được; Đ-04.
- **Hỏi:** (a) App lấy trạng thái MK **mỗi lần mở** menu Tài khoản / bấm bút SĐT (gọi server) hay cache lúc đăng nhập? (b) Thiết bị B đang mở màn 03 (hoặc menu còn "Tạo mật khẩu") trong khi thiết bị A / web vừa tạo MK, hoặc tài khoản vừa đặt MK qua US4 → B bấm Xác nhận: server **từ chối** (thông báo nguyên văn? B được chuyển đi đâu? menu đổi sang "Đổi mật khẩu"?) hay **ghi đè**? (c) Ở 03a bấm Xác nhận lần 2 / Back về 03 bấm lại → như (b)? (d) App có route / deep link mở thẳng màn Tạo không; nếu có, tài khoản đã có MK mở route đó thấy gì?
- **Ảnh hưởng:** nhóm security (§3.1). **QA tạm:** GA-02 assert **bất biến** (không ghi đè, MK cũ còn hiệu lực, MK nhập ở B không đăng nhập được); thông báo / điều hướng `Chờ Q-02`.

### Q-03 — Sau khi tạo mật khẩu, **phiên các thiết bị khác** (app khác, web, phiên Google, "Lưu đăng nhập") và **thiết bị hiện tại** ra sao?   [MỘT PHẦN — BA + Dev Chiến; bảo mật]
- **Trích:** US12 không nói; AC06 / AC09 ngầm định thiết bị hiện tại vẫn đăng nhập (`US12:68`, `:71`); US4 đặt MK → đăng xuất mọi thiết bị kể cả thiết bị đang dùng (`US4:62`, US4 Q-05); Epic #1 Keycloak "đăng xuất mọi phiên" chưa chốt (`EPIC-SDT:160`). Đ-12.
- **Hỏi:** (a) Thiết bị đang tạo giữ phiên (theo AC09)? (b) Thiết bị khác / web: giữ phiên hay bị đăng xuất ở lần gọi API kế tiếp như US4? (c) Đổi mật khẩu hiện có xử lý phiên thế nào — US12 có theo đó không?
- **Ảnh hưởng:** case G8 thiết bị khác → `Chờ Q-03`; thiết bị hiện tại assert theo AC09.

### Q-04 — Trạng thái **03a**: banner hiện bao lâu, tự chuyển hay chờ ✕; lối **trực tiếp** "kết thúc luồng" về màn nào?   [MỘT PHẦN — BA / Design]
- **Trích:** §5 03a (`US12:44`), BR06 (`US12:55`), AC06 (`US12:68`), AC09 (`US12:71`); WF:03a banner có ✕, ô còn giá trị, nút còn hiện; chú thích WF "cả hai cách … trước khi về màn 01". Đ-03, Đ-04.
- **Hỏi:** (a) Lối đổi SĐT: banner hiện bao nhiêu giây rồi **tự** về 01, hay về 01 khi bấm ✕ / sau khi banner tắt? 01 có thông báo gì không? (b) Lối trực tiếp: sau banner ở lại 03, tự đóng 03 về menu 00, hay về màn workspace? Chú thích WF "về màn 01" có áp cho lối trực tiếp không (trái BR06)? (c) Trong lúc banner hiện: ô và nút Hủy / Xác nhận có khoá / ẩn không; Back hệ thống làm gì? (d) Ô mật khẩu có được xoá trắng sau khi thành công?
- **Ảnh hưởng:** màn đích lối trực tiếp → `Chờ Q-04`; lối đổi SĐT assert "thấy banner trước, rồi ở 01" (AC09), thời lượng ĐO & GHI.

### Q-05 — Popup 02 bật **ở đâu** (bấm bút sửa SĐT trên 01, hay trong màn 09 "Sửa số điện thoại"); sau khi về 01, "tiếp tục đổi SĐT" nghĩa là gì?   [MỘT PHẦN — BA → GA-04]
- **Trích:** AC02 "đến bước cần mật khẩu" (`US12:64`); UF "Chọn Đổi số điện thoại (tại bước cần mật khẩu)"; WF:01→02; US5 màn 09 đặt ô MK hiện tại cùng màn SĐT mới (`US5:52`); US `US12:9`, §3 `US12:18` vs BR06 `US12:55`. Đ-05, Đ-06.
- **Hỏi:** (a) Popup bật ngay khi bấm bút SĐT trên 01 (WF), không mở 09? (b) AC03 "màn trước đó" = 01? (c) Về 01 sau khi tạo: người dùng **tự bấm bút lại** → mở 09 bình thường (nhập MK vừa tạo) — hay app tự mở 09? 01 có gợi ý tiếp tục không?
- **Ảnh hưởng:** case AC02, AC03, AC06 / AC09 lối đổi SĐT, E2E đổi SĐT. **QA tạm:** GA-04.

### Q-06 — US12 có **thay** US5 BR5 + AC18a không? Bút sửa SĐT hiện với tài khoản Google nào?   [MỘT PHẦN — BA Chình / PdM Hường → GA-05]
- **Trích:** US5 BR5 "đặt MK trước qua Quên mật khẩu" (`US5:65`); AC18a "Ẩn nút đổi số điện thoại đối với tài khoản google (… task khác)" (`US5:101`); `EPIC-SDT:74`. Đ-10.
- **Hỏi:** (a) US12 là "task khác" của AC18a → bút sửa SĐT **hiện lại** cho tài khoản Google có SĐT? (b) AC18a hiện áp cho **mọi** tài khoản Google hay chỉ chưa MK — Google **đã có MK** (G2) bấm bút → 09 bình thường (AC07)? (c) Nhờ cập nhật US5 BR5 / AC18a / §8 và Epic §3 (thêm US12), Epic "Đã chốt" (`EPIC-SDT:168`).
- **Ảnh hưởng:** **điều kiện tiên quyết** của toàn bộ lối đổi SĐT (AC02, AC03, AC09). **QA tạm:** GA-05.

### Q-07 — Bộ đôi câu lỗi và helper trên màn 03 lấy theo bản nào?   [KHÔNG CHẶN — BA / Design; phần biên **oos** → GA-06]
- **Trích:** AC12 (`US12:74`), AC13 (`US12:75`); `TB:24-25`, `TB:55-56`; `US1:90-91`, `US4:89-90`; helper WF:03 "gồm chữ cái"; Đ-08, Đ-09. Quy định đã chốt ở US4 Q-26 (không hỏi lại).
- **Hỏi:** (a) Câu nguyên văn AC12 / AC13 của US12 (không có "từ", gạch "-", "Mật khẩu xác nhận không khớp." không có "Vui lòng nhập lại.") là chuẩn, hay dùng câu chung của các màn mật khẩu khác? (b) Helper WF:03 "gồm chữ cái, số và ký tự đặc biệt" sửa thành "chữ hoa, chữ thường, …"? Helper có chuyển đỏ khi lỗi (như US1 `US1:90`) hay lỗi là dòng riêng? (c) Lỗi hiện khi gõ / rời ô hay khi bấm Xác nhận?
- **oos:** khoảng trắng / chữ có dấu / ô toàn khoảng trắng (US4 Q-31 chưa trả lời) và "nới tối đa 64 ký tự" (Epic open question #2 `EPIC-SDT:161`) → GA-06, không chờ.

### Q-08 — Tài khoản Google chưa MK **đang bị khóa đăng nhập mật khẩu** (sai 5 lần) tạo MK qua US12 → đăng nhập email + MK ngay được không; bộ đếm có reset?   [KHÔNG CHẶN — BA + Dev]
- **Trích:** `US3:56`, `US3:78`, `US3:82`; Đ-14.
- **Ảnh hưởng:** 1–2 case G7 → ĐO & GHI (không pass / fail) tới khi có trả lời.

### Q-09 — BR08 chỉ ghi email + MK: tài khoản Google **có SĐT** sau khi tạo đăng nhập **SĐT + MK** được không; Google vẫn đăng nhập được?   [KHÔNG CHẶN — BA → GA-07]
- **Trích:** `US12:57`; `US3:54`, `US3:76`, `EPIC-SDT:85`; `US5:92`; `US9:61`. Đ-13.

### Q-10 — Nền tảng của US12: chỉ Android + iOS, hay cả Web? Tạo trên mobile thì web hiển thị Tạo / Đổi theo trạng thái mới?   [KHÔNG CHẶN — BA / PdM → GA-08]
- **Trích:** US12 không có dòng nền tảng; tài liệu thuộc "Sprint 2 - Team Mobile"; US5 áp Android, iOS, Web (`US5:3`). Đ-16.

### Q-11 — Luồng **Đổi mật khẩu hiện có** là gì (màn native hay web; trường; thông báo; phiên)? Có tài liệu / Figma không?   [KHÔNG CHẶN — BA / Design; QA chụp baseline]
- **Trích:** AC07, AC10, BR05 "luồng hiện có" (`US12:69`, `:72`, `:54`); `US5:31`, `US4:34`; `EPIC-SDT:28`. Đ-15.
- **Ảnh hưởng:** Expected AC07 / AC10 / BR05 = "giống baseline đã chụp"; nếu baseline mở web thì ghi rõ.

### Q-12 — "Tài khoản chưa có mật khẩu" chỉ là tài khoản tạo bằng Google? Có loại khác (được mời, dữ liệu cũ, tài khoản admin tạo) không — nếu có, có thấy Tạo mật khẩu / popup 02 không?   [KHÔNG CHẶN — BA + Dev → GA-09]
- **Trích:** `US12:50-52`, `:64`, `:70` vs tiêu đề / BR02 / AC01; US9-AS Q-02. Đ-07.

### Q-13 — Công cụ và thông tin Dev cho thực thi   [CHẶN thực thi (không chặn thiết kế) — Dev Chiến / FE Hiếu]
- **Hỏi:** §6 "Yêu cầu Dev" (1)–(9): reset "chưa có MK" / seed tài khoản Google; gỡ SĐT + reset OTP; xem trạng thái MK + phiên phía server; hành vi + mã lỗi khi tạo MK cho tài khoản đã có MK; contract API + route / deep link; thu hồi phiên; rút ngắn khóa; build + feature flag + OS thấp nhất; app bản cũ với BE mới.

### Q-14 — Nút thực hiện màn 03 là "Xác nhận" (BR02, AC04, §5, WF, UF) hay "Tạo mật khẩu" (§3)?   [KHÔNG CHẶN — BA → GA-01]
- **Trích:** `US12:15` vs `US12:43`, `:51`, `:66`. Đ-01. Nhờ sửa §3.

### Q-15 — Tạo mật khẩu **không xác thực lại** (OTP / Google) và **không thông báo bảo mật**: PO có chấp nhận rủi ro "người cầm máy đang đăng nhập đặt MK rồi đăng nhập nơi khác"?   [KHÔNG CHẶN — PO / PdM Hường; ghi rủi ro]
- **Trích:** BR02 (`US12:51`), AC04; US4 cần OTP (`US4:64-65`); bỏ email bảo mật (`EPIC-SDT:136`). Đ-18.
- **Ảnh hưởng:** không đổi case (test theo US12); ghi RK-05 để PO quyết.

### Q-16 — Mất mạng / lỗi hệ thống khi bấm Xác nhận; request **đã tới** BE nhưng response rớt → app báo gì, thử lại thì sao (lúc này tài khoản đã có MK)?   [MỘT PHẦN — BA + Dev]
- **Trích:** BR07 "xử lý lỗi hiện có" (`US12:56`); `EPIC-SDT:125-128` (loading, không gửi trùng, câu mất mạng / lỗi hệ thống); US4 AC21 tương tự (`US4:99`); US4-AS mục 4 dòng 15 (ca response rớt còn mở ở US4).
- **Ảnh hưởng:** case mất mạng trước khi gửi assert theo Epic §6; ca response rớt `Chờ Q-16` (gắn Q-02 b).

### Q-17 — Ai cấp **≈ 16–21 tài khoản Google tươi chưa MK / vòng** (≈ 30 cho 2 vòng nếu không có reset Q-13 #1), có tenant **Google Workspace** test cho G6 không, cấp bao nhiêu SĐT Zalo?   [CHẶN thực thi (không chặn thiết kế) — QA lead / PO / Dev]
- **Trích:** RK-01; `US9:59` (iOS không đăng ký Google được → tạo trên Android / Web); OTP 5 mã / 24 giờ; mỗi lần tạo MK thành công làm tài khoản "cháy" vĩnh viễn; alias `+n` không tạo tài khoản Google mới.
- **Hỏi:** (a) Team có lô Gmail test sẵn / ngân sách SĐT để tạo Gmail không? (b) Dev seed được tài khoản Google chưa MK trực tiếp trên BE + Keycloak (gắn Google ID test) thay cho tạo tay không? (c) Có tenant Google Workspace test không — nếu không, bỏ G6 và ghi rủi ro? (d) Bao nhiêu SĐT Zalo test cho G1?
- **Ảnh hưởng:** mọi case tạo thành công ở N2, N3, N4, N5, N6, N7, X; N1 phần G6. Thiếu → chỉ chạy được đợt không tiêu tài khoản. Case viết đủ, khi chạy chưa có tài khoản → `Blocked (Chờ Q-17)`.
- **Nguồn:** phát sinh ở plan (`TP-EPIC-SDT-US12.md` §5.3).

### Q-18 — Mức nghiệm thu a11y (VoiceOver / TalkBack) cho popup 02 và màn 03?   [KHÔNG CHẶN — BA / QA lead → GA-11]
- **Trích:** US12 không có yêu cầu a11y; §3.1 đưa a11y vào in-scope; banner 03a tự chuyển màn có thể không kịp đọc (AC09). Cùng loại EPIC-WS-US1 Q-25 — có trả lời chung cho app thì dùng lại.
- **Hỏi:** Nhãn trình đọc màn hình cho popup / ô / icon mắt / nút tắt / lỗi / banner có là tiêu chí nghiệm thu không; vi phạm mức nào là defect chặn?
- **Ảnh hưởng:** N7 phần a11y. **QA tạm:** GA-11.
- **Nguồn:** phát sinh ở plan (`TP-EPIC-SDT-US12.md` §5.3).

### Q-19 — Màn 03 (và các màn mật khẩu hiện có) có **chặn chụp / ghi màn hình** và **che nội dung ở app switcher** không?   [KHÔNG CHẶN — Dev]
- **Trích:** BR07 "giữ logic hiện có" (`US12:56`); Android `FLAG_SECURE` cho screenshot / recording màn đen.
- **Hỏi:** (a) Màn 03 / màn Đổi mật khẩu hiện có chặn chụp màn hình không (Android / iOS)? (b) App switcher có che nội dung không? (c) Nếu chặn — QA có build debug bỏ chặn để lấy evidence không?
- **Ảnh hưởng:** N7; cách lấy evidence ở mọi nhóm có màn 03 (N3, N4, N6). **QA tạm:** ĐO & GHI; evidence quay bằng máy thứ hai khi bị chặn.
- **Nguồn:** phát sinh ở plan (`TP-EPIC-SDT-US12.md` §5.3).

### Q-20 — Ô *Mật khẩu mới* có khai báo **autofill / Strong Password** (iOS `passwordrules`, Android autofill hint) đúng quy định 8–16 không; có cho **dán** vào 2 ô không?   [KHÔNG CHẶN — Dev / Design]
- **Trích:** AC12 (`US12:74`); iOS mặc định gợi ý mật khẩu mạnh > 16 ký tự có "-" → lỗi AC12 ngay; quy tắc dán chưa có ở US12 / Epic.
- **Hỏi:** (a) App có giới hạn gợi ý theo quy định (độ dài, loại ký tự) không? (b) Cho dán vào ô *Mật khẩu mới* / *Xác nhận mật khẩu mới* không? (c) Sau khi tạo có đề nghị lưu vào trình quản lý mật khẩu không?
- **Ảnh hưởng:** N7 autofill / dán, X. **QA tạm:** chuỗi gợi ý vượt quy định → assert AC12 (tính phủ); phần còn lại ĐO & GHI.
- **Nguồn:** phát sinh ở plan (`TP-EPIC-SDT-US12.md` §5.3).

### Q-21 — Hai ô mật khẩu màn 03 có **giới hạn nhập 16 ký tự** (chặn gõ / cắt khi dán) không, hay cho nhập rồi báo lỗi AC12?   [KHÔNG CHẶN — BA / Dev]
- **Trích:** AC12 (`US12:74`); GA-06 (biên > 16 lên 64 là oos). Nếu ô cắt về 16 thì chuỗi 17 ký tự được dán sẽ thành mật khẩu hợp lệ ngoài ý người dùng.
- **Ảnh hưởng:** N3 biên độ dài AC12 (cách chạy: ô cắt về 16 → dừng trước "Xác nhận" để không làm tài khoản bền "cháy"), N7 dán. **QA tạm:** ĐO & GHI.
- **Nguồn:** phát sinh ở test case (`EPIC-SDT-US12.md` mục "Q mới đề xuất").

### Q-22 — Lỗi AC12 / AC13 dưới ô có **tự mất** khi người dùng sửa ô về hợp lệ / khớp (trước khi bấm "Xác nhận" lại), hay chỉ cập nhật khi bấm lại?   [KHÔNG CHẶN — BA / Design]
- **Trích:** AC12, AC13 (`US12:74-75`); gắn Q-07 (c) "lỗi hiện khi nào".
- **Ảnh hưởng:** N3 validation. **QA tạm:** ĐO & GHI.
- **Nguồn:** phát sinh ở test case (`EPIC-SDT-US12.md` mục "Q mới đề xuất").

### Q-23 — Popup 02 "Bạn chưa có mật khẩu" đang mở: **Back hệ thống Android**, **chạm vùng tối ngoài popup**, **vuốt cạnh iOS** → đóng như "Hủy" hay không phản ứng?   [KHÔNG CHẶN — BA / Design]
- **Trích:** AC03 (`US12:65`) chỉ nói nút Hủy; UF / WF:02 không vẽ Back / chạm ngoài.
- **Ảnh hưởng:** N2 popup, N7 hành vi theo nền tảng. **QA tạm:** ĐO & GHI; assert bất biến không tạo MK, không mở màn khác.
- **Nguồn:** phát sinh ở test case (`EPIC-SDT-US12.md` mục "Q mới đề xuất").

### Q-24 — Icon mắt trên hai ô màn 03 (chỉ có ở WF:03): mỗi ô ẩn / hiện **độc lập** hay bật cả hai; mặc định ẩn?   [KHÔNG CHẶN — Design]
- **Trích:** WF:03 có icon mắt; §5 màn 03 (`US12:43`) không nhắc.
- **Ảnh hưởng:** N3 hiển thị màn 03, N7. **QA tạm:** ĐO & GHI.
- **Nguồn:** phát sinh ở test case (`EPIC-SDT-US12.md` mục "Q mới đề xuất").

### Q-25 — **Web** đã có đăng nhập email / SĐT + mật khẩu (US3) và Quên mật khẩu (US4) chưa?   [KHÔNG CHẶN — BA / Dev]
- **Trích:** `EPIC-SDT:180` "Mobile và web **release riêng**: BE deploy trước (API version, v2 chạy song song v1) → app Android + iOS (cần Apple/Google duyệt) → **web làm sau qua cùng API**." Plan / case đang dùng web làm kênh kiểm: đăng nhập đối chiếu BR08 (GA-07, GA-08), quan sát phiên web (Q-03), Quên mật khẩu trên web để dựng tài khoản G2 / ca US4 xen ngang (GA-02), R5, R8.
- **Hỏi:** (a) Trên môi trường test, web đã có đăng nhập **email + MK** và **SĐT + MK** theo US3 chưa? (b) Web đã có **Quên mật khẩu** theo US4 (kể cả với email Google) chưa? (c) Nếu chưa — dự kiến khi nào web lên cùng API?
- **Ảnh hưởng:** nhóm N5 (đăng nhập đối chiếu sau khi tạo, phiên web), N6 (Quên mật khẩu trên web xen ngang), R (R5, R8). **QA tạm:** Kênh kiểm dùng **máy app thứ hai đã đăng xuất**; case chỉ chạy được trên web ghi **NA** kèm lý do tới khi web có US3 / US4.
- **Nguồn:** phát sinh ở test case (review iter 1, `EPIC-SDT-US12.md` mục "Q mới đề xuất").

## 9. Giả định minh bạch đề xuất (cho Q ảnh hưởng toàn cục / rộng)

Mỗi case dùng giả định ghi câu điều kiện ở cột Note.

- **GA-01 (Q-14):** nút thực hiện màn 03 = **"Xác nhận"** (4 / 5 nguồn). Nếu BA chốt "Tạo mật khẩu" → đổi chữ trong Expected, không đổi luồng.
- **GA-02 (Q-02) — bất biến bảo mật:** tài khoản **đã có** mật khẩu (bất kể qua US12, US4 hay đăng ký email / SĐT) **không thể** có mật khẩu bị thay mà không qua mật khẩu hiện tại: mọi lần "tạo" từ UI cũ / thiết bị 2 / 03a / Back / route đều **không** làm đổi mật khẩu — mật khẩu đang có vẫn đăng nhập được, chuỗi vừa nhập **không** đăng nhập được, menu chuyển sang "Đổi mật khẩu". Căn cứ: BR01 + BR05 (`US12:50`, `:54`). Thông báo / màn đích `Chờ Q-02`. Vi phạm bất biến = bug Critical bảo mật.
- **GA-03 (Q-01):** Hủy = "‹" = Back hệ thống Android = vuốt cạnh iOS: rời màn 03 **không tạo** mật khẩu, không hỏi xác nhận, về **màn đã mở 03** — lối trực tiếp: menu Tài khoản (00); lối đổi SĐT: màn 01 (popup đã đóng). Mở lại 03 → hai ô trống. Nếu BA chốt khác → đổi Expected nhóm Hủy.
- **GA-04 (Q-05):** popup 02 bật **khi bấm bút sửa SĐT trên 01** (WF:01→02), không mở 09; Hủy → ở lại 01 (UF). Sau khi tạo thành công từ lối này: banner tại 03 → về 01, **SĐT giữ số cũ**; người dùng **tự bấm bút lại** → mở 09 "Sửa số điện thoại" có ô mật khẩu hiện tại (`US5:52`) → nhập MK vừa tạo → gửi OTP được.
- **GA-05 (Q-06):** US12 **thay** US5 BR5 và AC18a cho phần đổi SĐT: bút sửa SĐT hiện với **mọi** tài khoản có SĐT; Google chưa MK → popup 02; Google đã có MK → 09 như AC07. Nếu build còn ẩn bút theo AC18a → log bug chặn nhóm lối đổi SĐT (không tự đổi Expected).
- **GA-06 (Q-07; phần biên oos):** quy định = US4 Q-26 (8–16 ký tự, có đủ chữ hoa, chữ thường, số, ký tự đặc biệt). Expected câu lỗi = **nguyên văn US12 AC12 / AC13** (AC-source của story); hiện câu khác cùng nghĩa (`TB` / US1) → bug câu chữ mức thấp, Note ghi bản khác. "Chưa nhập đủ hai ô" = ít nhất một ô **rỗng** (`TB:23`, `US4:88`): cả hai ô ≥1 ký tự → nút bật, sai thì báo lỗi. **oos (Epic #2 + US4 Q-31):** khoảng trắng giữa / đầu / cuối, chữ có dấu, ô toàn khoảng trắng, > 16 lên 64 → **ĐO & GHI**, không pass / fail; theo giả định Hồng ở US4 (cấm khoảng trắng) chỉ ghi Note.
- **GA-07 (Q-09):** BR08 assert **email + MK** (mọi tài khoản) và **SĐT + MK** (tài khoản có SĐT — US3 BR2), trên Android, iOS, web; **đăng nhập Google vẫn thành công** (US9 BR6).
- **GA-08 (Q-10):** phạm vi nghiệm thu = **Android + iOS**. Web chỉ dùng đối chiếu đăng nhập (BR08) và hiển thị Tạo / Đổi trên web (nếu có) → ĐO & GHI.
- **GA-09 (Q-12):** dữ liệu "chưa có MK" chỉ dùng **tài khoản tạo bằng Google** (G0, G1, G6–G8). Nếu Dev xác nhận có loại khác → bổ sung case theo BR01 / BR03 (đã viết theo "trạng thái thực tế").
- **GA-10 (automation — như EPIC-WS-US1 Q-21, chưa trả lời):** regression **manual** trên thiết bị thật; đánh dấu `Automation candidate` cho ca ổn định (menu Tạo / Đổi theo trạng thái, validate màn 03, popup 02). Không viết code automation tới khi có stack mobile.
- **GA-11 (Q-18; phát sinh ở plan):** a11y — VoiceOver / TalkBack **đọc được nhãn** popup 02 (tiêu đề, nội dung, 2 nút), 2 ô (kèm "bắt buộc"), icon mắt (kèm trạng thái), nút Xác nhận tắt ("đã tắt" / "dimmed"), lỗi dưới ô, banner 03a **trước** khi chuyển về 01. Vi phạm = finding mức **Usability**, **không chặn sign-off** tới khi Q-18 chốt. Áp: N7 phần a11y.
- **GA-12 (không cần Q — US12 không có yêu cầu hiệu năng; phát sinh ở plan):** perf-smoke chỉ **ĐO & GHI** — thời gian Xác nhận → banner, thời lượng banner trước khi về 01, thời gian hiển thị mục Tạo / Đổi khi mở menu; **không Fail** theo ngưỡng. Áp: X.

## 10. Rủi ro

| # | Rủi ro | Mức | Ứng phó |
|---|---|---|---|
| RK-01 | **Tài khoản Google test "cháy"** sau mỗi lần tạo thành công (không có chức năng xoá MK); mỗi tài khoản là 1 Gmail thật; G1 còn tiêu SĐT Zalo + quota OTP 5 / 24 giờ | Cao | Ma trận §5; Dev reset (Q-13); mỗi case ghi rõ tài khoản dùng 1 lần; lối đổi SĐT chạy hết tới đổi số để giải phóng SĐT cũ (`US5:64`) |
| RK-02 | **Ghi đè mật khẩu không cần MK hiện tại** (server chỉ dựa vào UI; 2 thiết bị / 03a / Back / route) → chiếm tài khoản | Cao | GA-02 bất biến; G8; xin contract API (Q-13) để gọi thẳng |
| RK-03 | **Phiên không xác định sau khi tạo**: dùng lại API US4 → thiết bị hiện tại bị đá (AC09 hỏng); hoặc không thu hồi phiên khác | Cao | Q-03; case G8 quan sát cả thiết bị hiện tại và khác |
| RK-04 | **US5 AC18a đã triển khai (ẩn bút SĐT với Google)** → popup 02 không bao giờ hiện; hoặc ẩn cả Google đã có MK (trái AC07) | Cao | Q-06 gửi sớm; GA-05; smoke kiểm bút SĐT đầu tiên trên build |
| RK-05 | **Không xác thực lại + không thông báo bảo mật** khi tạo MK → người cầm máy mở khóa thêm lối đăng nhập | Trung bình | Q-15 cho PO quyết; không biến thành pass / fail |
| RK-06 | **Quy định / câu lỗi lệch 4 nguồn** (AC12, TB, US1 / US4 / US6, helper WF:03) → FE kiểm theo helper "chữ cái", BE theo hoa / thường → nút bật nhưng BE từ chối | Trung bình | GA-06; case "chỉ thiếu chữ hoa" / "chỉ thiếu chữ thường" để lộ lệch FE / BE |
| RK-07 | **Trạng thái MK cache** → menu sai Tạo / Đổi trên thiết bị 2 / sau US4 | Trung bình | Q-02 (a); case mở lại menu sau khi đổi trạng thái ở nơi khác |
| RK-08 | **03a**: banner + tự chuyển phụ thuộc thời gian; nút còn bấm được → double submit | Trung bình | Q-04; ĐO thời lượng; ca bấm Xác nhận lần 2 thuộc GA-02 |
| RK-09 | **Không có tài liệu Đổi mật khẩu hiện có** → không có chuẩn regression AC07 / AC10 | Trung bình | Q-11; chụp baseline trên build trước US12 |
| RK-10 | **Spec chưa hoàn thiện** (không version / BA / trạng thái / nền tảng, §8 §9 trống, Epic chưa nhận US12) → BR / AC có thể đổi | Trung bình | Ghi ngày đọc (24/10) trong plan; rà lại khi file đổi |
| RK-11 | **Release BE trước app** (`EPIC-SDT:180`): app bản cũ + BE mới với Google chưa MK; app mới + BE cũ | Thấp–TB | Q-13 (9); smoke app bản cũ |
| RK-12 | **iOS chỉ đăng nhập Google tài khoản đã có** → mọi tài khoản Google test phải tạo trên Android / Web trước | Thấp | Ghi Precondition; tạo lô tài khoản trước vòng test |

## 11. Viết được ngay (không chờ BA)

- **Menu Tạo / Đổi theo trạng thái (bảng quyết định BR01):** G0 / G1 → Tạo (AC01); G2 (qua US4), G4 (email gộp Google), G5, G9 → Đổi (AC07); G3 ngay sau tạo không đăng xuất → Đổi (AC06 vế cuối, AC10); sau kill app / đăng nhập lại → Đổi.
- **Lối trực tiếp:** 00 → 03 (AC04): tiêu đề, 2 ô, không ô MK hiện tại, nút Xác nhận (GA-01), icon mắt; nút tắt khi thiếu ô (AC11, GA-06); validate AC12 / AC13 (biên 7 / 8 / 16 / 17, thiếu từng loại ký tự, không khớp); thành công → banner "Tạo mật khẩu thành công." tại 03; màn đích `Chờ Q-04`.
- **Lối đổi SĐT:** G1 bấm bút → popup 02 nguyên văn (AC02, GA-04, GA-05); Hủy → ở lại 01, không tạo (AC03); Tạo mật khẩu → 03 cùng màn (BR04); thành công → banner trước rồi về 01 (AC09), SĐT giữ nguyên (BR06); bấm bút lại → 09 với MK vừa tạo → OTP → số mới (E2E US5 AC17).
- **Thêm SĐT lần đầu (AC08):** G0 "Thêm số điện thoại" → màn chỉ ô SĐT, OTP, không popup, không bắt tạo MK; sau đó trở thành G1.
- **Thoát màn 03** theo GA-03 (Hủy, "‹", Back, vuốt) × 2 lối.
- **BR08 / BR05 E2E:** đăng xuất → email + MK, SĐT + MK (GA-07), web; Google vẫn vào; Đổi mật khẩu yêu cầu MK vừa tạo; khóa 5 lần áp với MK mới.
- **Bảo mật (GA-02):** 2 thiết bị, 03a Xác nhận lần 2, Back về 03, kill / khôi phục app — assert bất biến; thông báo `Chờ Q-02`.
- **Mất mạng trước khi gửi:** loading, không gửi trùng, câu "Không có kết nối mạng. Vui lòng kiểm tra và thử lại." (`EPIC-SDT:125`), ở lại 03, chưa tạo (AC05, BR07); ca response rớt `Chờ Q-16`.
- **Regression** R1–R9; **a11y** VoiceOver / TalkBack theo §3.1; **exploratory** charter theo §3.1 (Strong Password iOS, autofill, xoay, nền).
- **Viết bước, Expected `Chờ`:** Q-02 (thông báo / điều hướng khi bị từ chối), Q-03 (phiên thiết bị khác), Q-04 (màn đích lối trực tiếp), Q-16 (response rớt). **ĐO & GHI:** Q-08 (khóa), biên oos GA-06, thời lượng banner.
- **Viết đủ, thực thi cần Dev (Q-13):** reset tài khoản cho vòng 2, gọi thẳng API, route / deep link, fault-injection response rớt.

## 12. Kết quả intake (output block)

```yaml
status: high-risk-confirmed   # quyết định thường trực của Hồng 2026-10-30, áp 2026-11-04
featureId: "EPIC-SDT-US12"
caseCode: "TMKG"
lane: high-risk
flags: [security-test, regression-scope, cross-service-e2e, flaky-risk]
hardGatesTriggered: [security-test]
testDepth: "Happy/Edge/Error đủ BR01..BR08 + AC01..AC13 + vế không có AC (§2.3) × 2 nền tảng × 2 lối vào (trực tiếp / từ đổi SĐT) + security black-box (trạng thái MK × đường vào, 2 thiết bị) + exploratory + a11y + automation regression (mobile native chưa có stack → manual, đánh dấu candidate — GA-10)"
recommendedTestTypes: [acceptance, system, e2e, security-test, regression, exploratory, a11y]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-testcase-mobile, qa-test-case-writing, qa-defect, qa-exit-criteria]
optionalSkills: [qa-api-test]   # chỉ khi Dev cấp contract API tạo mật khẩu (Q-13)
traceAxes: "BR01..BR08 (trục chính; BR08 không có AC) · AC01..AC13 -> BR (§2.2) · §5 bảng màn 00/01/02/03/03a cho chữ / nút · UF cho state-transition"
sources:
  acSource: "tailieu/[EPIC Đăng ký-đăng nhập] US12 - Tạo mật khẩu lần đầu cho tài khoản Google.md"
  images: ["wiki/qa/features/EPIC-SDT-US12/user-flow.png", "wiki/qa/features/EPIC-SDT-US12/wireframe.png"]
  related: ["EPIC-SĐT final 19/10: Epic, US5, US9, US3, US4, US1, US6 (export (2))", "Bảng nội dung thông báo.md", "wiki/qa/features/EPIC-SDT-US4/02-alignment-summary.md (Q-04, Q-05, Q-26, Q-31)", "wiki/qa/features/EPIC-SDT-US9/02-alignment-summary.md", "qa-testcase-mobile/skill.md"]
  unverifiable: ["Figma giao diện thật Gopany v1.1 trang Mobile app (MCP chưa xác thực trong phiên)", "Luồng Đổi mật khẩu hiện có (không có tài liệu — chụp baseline)"]
platforms: ["Android (≥2 máy, 3 nút + cử chỉ)", "iOS (≥2 máy, TestFlight, có máy màn nhỏ)", "Web Chrome — chỉ đối chiếu đăng nhập BR08"]
testAccountsMatrix: "G0 (Google chưa MK, chưa SĐT), G1 (Google chưa MK, có SĐT), G2 (Google đặt MK qua US4), G3 (đã tạo qua US12), G4 (email gộp Google), G5 (SĐT có MK), G6 (Google Workspace), G7 (đang khóa MK), G8 (2 thiết bị + web), G9 (form cũ) — mỗi lần tạo thành công tiêu 1 Gmail thật (+1 SĐT Zalo với G1); ước ≥16–20 tài khoản/vòng; tài khoản Google phải tạo trên Android/Web"
devDependencies: ["reset tài khoản Google về chưa có MK hoặc seed ≥20 tài khoản", "gỡ SĐT + reset OTP để tái dùng số", "xem trạng thái MK + phiên phía server/Keycloak", "hành vi + mã lỗi khi tạo MK cho tài khoản đã có MK", "contract API tạo MK + route/deep link màn Tạo", "cơ chế thu hồi phiên khi tạo MK", "rút ngắn khóa 15 phút", "build Android+iOS có US12, feature flag, OS thấp nhất", "app bản cũ với BE mới"]
pmBaDependencies: ["điền version/BA/trạng thái/nền tảng US12, gắn US12 vào Epic §3", "cập nhật US5 BR5/AC18a (Q-06) và US9 BR6/Epic 'Đã chốt'", "hành vi Hủy/‹ màn 03 (Q-01), 03a + màn đích lối trực tiếp (Q-04), điểm bật popup (Q-05)", "phiên sau khi tạo (Q-03)", "câu chữ AC12/AC13/helper (Q-07)", "tài liệu/Figma Đổi mật khẩu hiện có (Q-11)", "PO chấp nhận rủi ro không xác thực lại (Q-15)", "web đã có đăng nhập US3 / Quên mật khẩu US4 chưa (Q-25)"]
discrepancies: 18   # Đ-01..Đ-09 nội bộ US12 / chữ↔ảnh, Đ-10..Đ-18 với tài liệu khác
questions:
  total: 25   # Q-01..Q-16 intake; Q-17..Q-20 phát sinh ở plan; Q-21..Q-25 phát sinh ở test case (Q-25 ở review iter 1)
  blockingExecution: [Q-13, Q-17]
  partial: [Q-01, Q-02, Q-03, Q-04, Q-05, Q-06, Q-16]
  oos: [Q-07]   # chỉ phần biên khoảng trắng/chữ có dấu/64 ký tự — Epic open question #2 + US4 Q-31
  nonBlocking: [Q-07, Q-08, Q-09, Q-10, Q-11, Q-12, Q-14, Q-15, Q-18, Q-19, Q-20, Q-21, Q-22, Q-23, Q-24, Q-25]
  chờTrongCase: [Q-02, Q-03, Q-04, Q-16]
assumptions: [GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-07, GA-08, GA-09, GA-10, GA-11, GA-12]   # GA-11, GA-12 phát sinh ở plan
reason: "US12 cấp mật khẩu đăng nhập mà không cần mật khẩu hiện tại / OTP, quyền vào màn Tạo phụ thuộc trạng thái mật khẩu phía server, phiên thiết bị khác không được đặc tả → hard gate security-test; thêm regression-scope (menu Tài khoản, đổi/thêm SĐT US5 đang ẩn bút với Google theo AC18a, Đổi mật khẩu hiện có, US3/US4/US9), cross-service-e2e (Keycloak + BE app + Google IdP, không contract → không châm gate), flaky-risk (banner 03a rồi tự chuyển, 2 thiết bị, mất mạng) → 4 flag + 1 hard gate, lane high-risk. Hồng đã chốt thường trực → tiếp Phase 2."
nextAction:
  - "Parent gọi qa-test-planner (Phase 2) với intake này; plan nêu rõ ma trận tài khoản Google dùng 1 lần, 2 nền tảng × 2 lối vào, GA-01..GA-10, bất biến bảo mật GA-02, yêu cầu Dev §6."
  - "Gửi BA/PM bảng Đ-xx + Q-xx, ưu tiên Q-06 (US5 AC18a — điều kiện tiên quyết lối đổi SĐT), Q-02, Q-03 (bảo mật), Q-04, Q-13, Q-17 (tài khoản Google tươi); không chờ phần oos của Q-07."
```

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-11-04 | QA (qa-intake-classifier) | Tạo intake từ US12 (Outline 24/10/2026) + user-flow.png + wireframe.png + EPIC-SĐT final 19/10 (Epic, US1/US3/US4/US5/US6/US9, Bảng nội dung thông báo) + câu đã chốt ở US4/US9. Figma giao diện thật không kiểm được (MCP chưa xác thực). Lane high-risk (4 flag, 1 hard gate security-test), 18 Đ, 16 Q (1 chặn thực thi, 7 một phần, 1 oos một phần), 10 GA. |
| 2026-11-04 | QA (qa-intake-classifier) | Bổ sung Q-17…Q-20 + GA-11, GA-12 (phát sinh ở plan `TP-EPIC-SDT-US12.md` §5.3 / §1.4) và Q-21…Q-24 (phát sinh ở test case `EPIC-SDT-US12.md`). Tổng 24 Q (2 chặn thực thi: Q-13, Q-17; 7 một phần; 1 oos một phần), 12 GA. Không sửa plan / test case. |
| 2026-11-04 | QA (qa-intake-classifier) | Bổ sung Q-25 (KHÔNG CHẶN — BA / Dev; phát sinh ở test case, review iter 1): web đã có đăng nhập US3 / Quên mật khẩu US4 chưa (`EPIC-SDT:180` web làm sau app); tạm dùng máy app thứ hai đã đăng xuất làm Kênh kiểm, case chỉ chạy trên web ghi NA. **Tổng 25 Q** (2 chặn thực thi; 7 một phần; 1 oos một phần), 12 GA. Không sửa plan / test case. |
