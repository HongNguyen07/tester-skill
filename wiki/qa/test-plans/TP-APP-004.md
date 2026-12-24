---
id: TP-APP-004
feature: APP-004   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-24
status: Draft   # Draft | Ready | Executing | Signed-off — Phase 2 xong 24/12; chờ Phase 3
lane: high-risk   # Hồng xác nhận 24/12 (brief OUTLINE-2412 §6) — hard gate security-test + cross-service-e2e + data-integrity
caseCode: GNLK
sourcePrefix: P004:
---

# TP-APP-004: Test Plan — Ghi nhận link giới thiệu (referral link tracking & attribution)

> Nguồn AC/QT = `wiki/qa/intake/INTAKE-APP-004.md` §2 (QT-01…18, NL-01…12 [NL-06…10 chuyển ADM-010], AC-01…38 do intake gán theo thứ tự mục 11, B-x bước, TT-01…04, UI-01…09 + UI-10C, PQ-01…03, KL-01…11, TP-01, HN-01…03, TK-01…05, PRE/POST/QH) + tài liệu gốc `tailieu/outline-2026-12-24/[APP-004] Ghi nhận link giới thiệu.md` (Outline v1.2 22/12/2026, Status Chờ dev, 610 dòng, trích `P004:<dòng>`). Tham chiếu chỉ đọc: `[ADM-010]` (`A010:`, chỉ để dựng N), `[APP-002]` v1.8 (`P002:`, giảm giá giới thiệu).
> Brief: `wiki/qa/features/OUTLINE-2412/_brief-orchestrator.md` (§6 quyết định Hồng ĐÃ CHỐT 24/12) + `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (§3, §4, §5 danh sách CẤM, §6, §8) + `wiki/qa/features/ADM/_brief-orchestrator.md` §3 (🔴/🟢/⏳, mục 8D/9 = N/A, không toast khi thành công) + HB-079…HB-081.
> **Quyết định Hồng 24/12 (áp nguyên):** (1) shift-left Phase 2–3; lane high-risk; hard gate **security-test + cross-service-e2e + data-integrity**, `multi-tenant-isolation` chỉ flag; **có a11y, tối đa 4 case nhóm B** (GA-13); case phụ thuộc Q chặn cục bộ (Q-01, Q-03, Q-12, Q-16) → `Chờ Q-nn`, Note "KHÔNG tính phủ"; Q Dev chưa trả lời (Q-08/09/10/15) → viết theo chữ đặc tả; mọi Q (gồm Q-18 chéo APP-002) gửi BA. (2) **Duyệt GA-01…GA-14**; case dựa GA ghi `GA-nn` ở Trace; **GA-03 thay Q-02, GA-07 thống nhất với Q-12** (§5.2 mục 2–3, §8). (3) **Hook Dev viết luôn**, TP liệt kê E-01…E-15 để Dev xác nhận song song; case ghi "Chặn thực thi: E-xx (thiếu → Blocked môi trường)". (4) **Seed riêng GNLK**, không dùng chung seed ADM-00x; Expected tính từ seed + lịch §3.3 (GA-01).
> **Không có contract** (mục 8D, 9 = N/A, `P004:337`, `:344`): quan sát = giao diện web (trang đăng ký, Giới thiệu bạn bè) + công cụ đọc Dev cấp (E-14). **Không toast khi thành công** (`P004:260`, `:386`); **không thông báo đẩy** (`P004:418`).

## 1. Scope

- **FEAT:** Không có FEAT spine — `APP-004` — khi khách chưa có tài khoản mở link giới thiệu, hệ thống **ghi lượt bấm** (nhớ trên trình duyệt tới hạn = bấm + N × 24 giờ, N = 0…180 đặt ở chiến dịch theo ADM-010), khi khách **tạo xong tài khoản** thì **gắn người giới thiệu + chiến dịch + nguồn đăng ký** (Qua link · Quay lại sau · Nhập mã) và xét **quyền lợi** một lần (tách khỏi ghi vết); người giới thiệu xem **Lượt mở link / Chờ đăng ký / Đã đăng ký theo nguồn / hạn chiến dịch** ở màn Giới thiệu bạn bè.
- **In scope (QA black-box)** — web app (`app-dev.gopany.site`): trang đăng ký, Giới thiệu bạn bè; Gopany Admin (`admin.gopany.test`) chỉ để dựng chiến dịch / N / khóa người giới thiệu:
  - **P1 — Ghi lượt bấm + nhớ trình duyệt + trang đăng ký:** QT-01, 02 (hạn), 03 (chiến dịch áp), 04 (nhớ; phần banner / ô mã khi quay lại), 07, 08 (ô mã), 09 (đã đăng nhập), 11, 17, 18; NL-01, 02, 03, 12; AC-01, 02, 07, 08, 13, 14, 17, 20, 25 (vế ghi); B-1…B-5, B-1a, B-2b…2e, B-5b; UI-10C; KL-03…06, 10; HN-02 (độ bền, Safari / 180 ngày); PRE-01…04, POST-01; QH-03.
  - **P2 — Gắn + nguồn + thay thế + Nhập mã + N = 0 + biên hạn:** QT-05, 06, 08 (Nhập mã), 09 (đã có TK), 14, 16; NL-04, 05; AC-03 (vế gắn / nguồn), 04, 05, 06, 09, 10, 11, 12, 15, 16, 18, 19, 21; B-6, B-7, B-8, B-2a1, B-3a, B-5a, B-6a, B-6b, B-7b; TT-01, 02, 04, 03 (phía gắn); UI-07, 08; KL-01, 07, 08; QH-04; POST-02; GA-03, GA-07.
  - **P3 — Quyền lợi + Giới thiệu bạn bè + Job:** QT-11 (số liệu), 12, 13, 15; NL-11; AC-03 (vế quyền lợi), 22…35, AC-25 (vế gắn / không quyền lợi); B-7a; LP2-1…LP2-2d; UI-01…06, UI-09; TT-03 (Job); HN-03; KL-02, 09; QH-01, 02, 05; POST-03.
  - **P4 — Bảo mật / phạm vi dữ liệu + hiệu năng + dữ liệu cũ + a11y + exploratory + regression:** AC-36, 37, 38; PQ-01…03; KL-11; TP-01 (không thông báo đẩy); HN-01; TK-01…05; security (§5.3); a11y (≤ 4, nhóm B); exploratory; perf-smoke; regression.
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo). Cookie / storage kỹ thuật (white-box) — chỉ quan sát hành vi qua giao diện.
- **Out of scope (theo tài liệu `P004:481-494`, không viết case khẳng định):** hoa hồng (tỷ lệ / xác nhận / chi trả), chống tự giới thiệu, thưởng lượt reset Goni & điều kiện "Hợp lệ", giảm giá giới thiệu khi thanh toán (APP-002 — **chỉ dùng làm dấu hiệu quan sát cờ quyền lợi**, GA-06), nhập mã tay **sau** khi đã tạo tài khoản (7 ngày), đặt Thời gian ghi nhận link ở Admin (ADM-010: Quy tắc 10, Ngoại lệ 06–10, TB-01…03, Luồng phụ 01 chỉ là con trỏ), tạm dừng / bật lại chiến dịch, báo cáo admin, link mở app di động, các ô khác của chiến dịch, bảng "Bạn bè đã mời".
- **Không viết case:** QT-10 (con trỏ ADM-010 — phủ gián tiếp qua seed N §3.5), NL-06…10, ADM-010 (chỉ dựng tiền điều kiện), mục 8D / 9 (N/A), phần ⏳ CH-APP-045 (chi tiết triển khai), nội dung / ADM của feature khác.
- **Ảnh hưởng chéo (chỉ báo, không sửa file khác):** INTAKE §7 — APP-002 v1.8 (`P002:281`, `:437` ↔ `P004:313` — Q-18), `wiki/qa/features/APP-002/` (phân tích trên v1.6, lệch ≈ +16 dòng); ADM-010 (`A010:36` cũng "Chờ dev"); không có case cũ nào về "mã giới thiệu / link giới thiệu / Giới thiệu bạn bè" trong `wiki/qa/test-cases/` (không có logic cũ bị lật).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | **AC-01…AC-38 (38 AC)** mỗi AC ≥ 1 case. QT / NL / TT / UI / KL không AC riêng (INTAKE §2.4: QT-18, QT-12 vế xoá dữ liệu, QT-13 vế "ngày nào tới trước", QT-16 vế TK gắn trước bản sửa, mục 7, 10H, 10E, 8C, 15, 16) → **nhóm A**, Trace ghi QT / NL / mã intake. Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được |
| System / E2E | ✅ (**hard gate `cross-service-e2e`**) | Stateful theo thời gian: lượt bấm (Còn hạn → Đã gắn / Hết hiệu lực / Bị thay thế) × N (0 / 1 / 7 / 30 / 90 / 180) × chiến dịch (mặc định / đối tác / không giới hạn / kết thúc / tắt / hết hạn / thay mới) × nguồn × trình duyệt. Chuỗi E2E: Gopany Admin (chiến dịch + N) → link → trang đăng ký → IdP Google / Apple + OTP Zalo / email → tạo xong → Giới thiệu bạn bè của người giới thiệu → (APP-002 giảm giá nếu build) + Job Hết hiệu lực |
| Regression | ✅ | `regression-scope`: đăng ký SĐT / email / Google / Apple không qua link, đăng nhập, nhập mã hiện có, Giới thiệu bạn bè (Hợp lệ, Lượt reset còn lại, Bạn bè đã mời "không đổi" `P004:361`) không đổi khi bật tính năng. Chạy tay (automation chưa cấu hình) — thực tế sau gộp: **nhóm A ×1 `[GNLK_134]` + nhóm B ×1 `[GNLK_169]`** (TP v1 ghi "nhóm B P4 ×2") |
| Exploratory | ✅ | High-risk + `flaky-risk`: 2 tab cùng trình duyệt bấm link A / B gần nhau; bấm đúng lúc Job; đổi N bằng cách thay chiến dịch khi lượt còn hạn; link có ký tự lạ; mở link bằng nhiều trình duyệt / webview. Case nhóm B dạng charter (P4) |
| Accessibility (a11y) | ✅ (**≤ 4 case nhóm B, GA-13**) | Ghi "Loại: QA bổ sung, a11y": (1) tooltip bằng bàn phím / trình đọc màn hình; (2) ô mã khóa nhận biết "chỉ đọc" không chỉ bằng màu; (3) nhãn hạn xanh / xám + dải lỗi đỏ không chỉ bằng màu; (4) dải lỗi + nút Thử lại focus được. **Không** thêm responsive / cỡ chữ / tiêu chuẩn WCAG ngoài đặc tả |
| Perf-smoke | ✅ (nhẹ, HN-01 ⏳) | Mở link → hiện ô mã; mở Giới thiệu bạn bè. **ĐO & GHI, không đặt ngưỡng** (CH-APP-046 chưa trả lời, Q-10); ghi thời gian quan sát vào Actual |
| Security-test | ✅ (**hard gate**) | AC-36/37/38, PQ-02/03, KL-11, enumeration mã (SEC-6), tên người giới thiệu có ký tự lạ (SEC-7). Mô tả bằng lời, **không payload** (brief §5) — §5.3 |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Chính: Dev** — `app-dev.gopany.site` (trang đăng ký, Giới thiệu bạn bè) + `admin.gopany.test` (Tăng trưởng › Chiến dịch giới thiệu: tạo / tắt chiến dịch, đặt N theo ADM-010). **ADM-010 cũng "Chờ dev"** (`A010:36`): nếu ô Thời gian ghi nhận link chưa có ở Admin → Dev đặt N trực tiếp (E-03). Mọi case chạy trên Dev; **không** thao tác Production (không có Production trong brief; tài khoản / PII khách thật không chép vào wiki / evidence).
- **Trình duyệt:** **Chrome mới nhất là chính** (nhiều profile, BR-1…BR-3, BR-8, BR-9, BR-12…14); Firefox (BR-5), Edge (BR-10, ĐO & GHI), Safari macOS (BR-6) / Safari iOS hoặc Chrome Android (BR-7), cửa sổ ẩn danh (BR-4), trình duyệt trong app Zalo / Messenger (BR-11) dùng **theo nhu cầu** của Quy tắc 04 (nhớ lượt bấm), 12 (đếm theo trình duyệt), 15 (độ bền, Safari) — bảng §3.6. Mọi trình duyệt chỉ truy cập **web** (link mở app di động ngoài phạm vi `P004:493`).
- **Tên miền link (Q-11 → GA-08):** chữ đặc tả `app.gopany.com/r/<mã>` ↔ ảnh `work.gopany.space/r/<mã>` ↔ môi trường `app-dev.gopany.site`. **Link lấy từ nút Sao chép ở màn Giới thiệu bạn bè của người giới thiệu**, không tự ghép; chỉ khẳng định đuôi `/r/<mã>`. Link phải mở được từ thiết bị ngoài mạng nội bộ cho case máy tự động (E-06).
- **OTP / IdP:** mã xác thực gửi qua Zalo (SĐT) hoặc email; Google / Apple đăng nhập lần đầu (E-08). Tiền thật **không dùng**; giảm giá APP-002 chỉ quan sát qua E-12.
- **Đồng hồ:** QA dùng đồng hồ chuẩn (NTP) hiển thị giây trên màn quay; Dev cho biết múi giờ server và độ lệch đồng hồ server ↔ máy QA (ghi SEED-LOG); mọi thời điểm so sánh theo **giờ Việt Nam (GMT+7)**, sai số cho phép **± 1 phút** (GA-01).
- **Tenant / cô lập:** `multi-tenant-isolation` chỉ flag — spec tự thay bằng "Phạm vi dữ liệu" (`P004:472`). **Đơn vị cô lập là người giới thiệu (tài khoản)**, không phải workspace: R-01 (A) và R-02 (B) thuộc hai công ty khác nhau, đăng nhập ở hai profile riêng (BR-13 / BR-14); số liệu tuyệt đối chỉ dùng người giới thiệu "sạch" R-21…R-24 (§3.4). Case cô lập A/B gộp vào nhóm security-test (AC-36/37). Không dùng dữ liệu khách thật.
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua (chỉ design; regression thiết kế sẵn để automate sau, Playwright nhiều trình duyệt khi cấu hình). `reportEvidence`: (1) ảnh màn trang đăng ký (banner, ô mã) + ảnh **trước / sau** màn Giới thiệu bạn bè (5 thẻ + dòng nguồn + nhãn hạn); (2) **quay màn hình có đồng hồ** cho mọi case biên phút (§3.3 [BIÊN]) và case qua đêm; (3) ảnh kết quả đọc bản ghi lượt bấm / tài khoản (E-14) và cờ quyền lợi (E-12); (4) ảnh Network / DOM (đã che) cho case bảo mật; (5) nhật ký (E-10) đã che cho AC-38.
- **Quy ước [SẠCH]:** trước mỗi case dùng BR-1, 2, 3, 5, 6, 7, 8, 10, 15 → xoá dữ liệu trang của `app-dev.gopany.site` (cookie + bộ nhớ), đóng hết tab của site, ghi vào SEED-LOG; BR-9, 12, 13, 14, 16, 17 giữ đăng nhập cả Round. **Ngoại lệ (đồng bộ file case gộp 24/12):** (a) **BR-3 không [SẠCH] / không dùng từ S4 tới hết `[GNLK_083]`** (BR-3 giữ lượt R-03 cho AC-23; S0a–S3 BR-3 vẫn dùng + [SẠCH] bình thường cho case P4); (b) **BR-5 / BR-6 không mở từ S-PRE tới S5** nếu có S-PRE (`[GNLK_136]`); (c) **BR-7 giữ lượt R-14 từ S1 tới S2a** (`[GNLK_056]`); (d) **H-08…H-14 chỉ [SẠCH] ở đầu case của chính nó** (§3.6); (e) BR-15 dùng **tuần tự** (một người giới thiệu tại một thời điểm), đăng xuất sau case. Case có tiền điều kiện state do case khác dựng → **tự dựng + tự khôi phục** (brief OUTLINE-1712 §8).

### 3.2 Bảng hỗ trợ Dev / môi trường E-01…E-16 (thiếu = `Blocked (môi trường)`, KHÔNG phải Chờ Q)

E-01…E-13 lấy từ INTAKE §8; **E-14, E-15 do planner bổ sung** (phát hiện khi dựng seed); **E-16 và "E-14 mở rộng" bổ sung 24/12 sau khi gộp case** (Phase 3). **★ = bắt buộc Dev xác nhận trước Round** (E-01, E-02, E-03, E-04, E-12); còn lại xác nhận song song với Phase 3. Trạng thái xác nhận ghi ở cột cuối khi Dev trả lời (hiện: **chưa xác nhận**, HB-081).

| # | Điều kiện Dev / môi trường | Phải làm được gì (đầu vào → đầu ra) | Dùng cho | Nếu thiếu | Dev xác nhận |
| --- | --- | --- | --- | --- | --- |
| **E-01 ★** | **Dựng thời gian:** Dev chỉnh **thời điểm bấm** hoặc **hạn** của lượt bấm đang giữ trên một trình duyệt (hoặc đồng hồ giả lập) | Đặt hạn = mốc `Hb` chỉ định (biên ± 1 phút, §3.3), lùi thời điểm bấm 1 ngày / 6 ngày 23 giờ / 7 ngày + 1 phút / 29 / 30 / 89 / 90 / 179 / 180 ngày; QA **đọc được** `thời điểm bấm` và `hạn` thực (E-14) | AC-02, 03, 04, 08, 10, 24; QT-02 biên; N = 1 / 90 / 180 biên; TT-03 | Blocked: mọi case hạn / biên; còn lại chỉ ca "bấm rồi đăng ký ngay" | ☐ |
| **E-02 ★** | **Kích Job** chuyển lượt quá hạn / lượt của người giới thiệu bị khóa → **Hết hiệu lực** thủ công; biết chu kỳ chạy tự nhiên (Q-04) | Kích Job không chờ; đọc giờ Job vừa chạy | AC-19, AC-32; HN-03; TT-03; QH-02 | Blocked; chỉ còn quan sát tự nhiên (ĐO & GHI chu kỳ) | ☐ |
| **E-03 ★** | **Đặt N** cho chiến dịch (0, 1, 7, 30, 90, 180) — ADM-010 chưa build → Dev đặt trực tiếp. **N chỉ đặt được khi chiến dịch chưa chạy** (`A010:190`) → mỗi N cần chiến dịch riêng (bảng CP §3.5) | Tạo / bật chiến dịch CP-N0…CP-N180 với N đúng | N = 0 (AC-15, 16), AC-07, AC-08, N biên | Blocked từng N; N = 7 / 30 có thể có sẵn | ☐ |
| **E-04 ★** | **Chiến dịch:** mặc định đang chạy (**chỉ một**, xác nhận) / đối tác có thành viên / tắt / **hết hạn** (đặt ngày kết thúc về quá khứ sau khi bật; **CP-EXP-A: đặt ngày kết thúc = T−3 ngay ở S0 (T−4)** sau khi sao chép link R-10 → tự hết hạn sau 23:59:59 T−3; **CP-OFF-A: Dev tắt 08:00 đầu S0f (T−1)** để ngày tắt vẫn là T−1) / không giới hạn / kết thúc `KT-A` / **gỡ người giới thiệu khỏi đối tác** / người giới thiệu **chưa từng thuộc chiến dịch** (R-16); xác nhận môi trường đã có chiến dịch **CD-01 (30)** và **CB-DD01 (90)** hay không | Dựng CP-* §3.5 và đổi trạng thái theo slot §3.3 | AC-07, 08, 23…26, 28…30; QT-03, 15; Q-13 | Blocked từng nhóm | ☐ |
| E-05 | **Khóa / mở khóa** người giới thiệu (trước khi bấm; giữa lúc đang đăng ký) + cho biết "khóa" = trạng thái nào ở Admin (Q-07) | R-13 khóa từ S0; R-14 khóa sau khi bấm | AC-13, AC-19; NL-01, NL-04 | Blocked | ☐ |
| E-06 | **Máy tự động:** giả lập preview Zalo / Facebook / Messenger / bot trên link; link mở được từ ngoài mạng nội bộ; tiêu chí nhận biết (Q-09) | Dev / QA lead chốt cách giả lập (GA-09) | AC-20; NL-12; KL-10; BR-11 | Blocked | ☐ |
| E-07 | **Nhiều trình duyệt / máy:** Chrome (nhiều profile), Firefox, Edge, **Safari macOS / iOS**, ẩn danh, chặn lưu dữ liệu, xoá dữ liệu trang, đóng / tắt máy qua đêm | BR-1…BR-14 (§3.6) có sẵn | AC-31, 32; QT-04, 12; HN-02 | Blocked: Safari, chặn lưu, qua đêm | ☐ |
| E-08 | **Đăng ký / đăng nhập:** OTP Zalo + email nhận được; Google, **Apple (web, email ẩn)** lần đầu; kho định danh **mới dùng 1 lần** (§3.4); SĐT / email / Google / Apple **đã có tài khoản**; **xoá / reset** tài khoản test + lượt bấm liên quan sau case | NEW-S/E/G/A, EX-01…04 | AC-05, 06, 16, 18; NL-05; mọi case tạo tài khoản | Blocked từng phương thức | ☐ |
| E-09 | **Giả lỗi không ghi được lượt bấm** (QT-18 / NL-02) + xem nhật ký lỗi hệ thống | Dev bật / tắt lỗi ghi | NL-02, QT-18; Q-03 | Blocked (cũng Chờ Q-03) | ☐ |
| E-10 | **Gửi thẳng yêu cầu gắn** người giới thiệu cho tài khoản đã có / tài khoản khác (công cụ gọi trực tiếp) + **xem nhật ký** (Q-14, GA-11) — mô tả bằng lời, không payload | Dev cấp công cụ + cách xem log | AC-38; PQ-02 | Blocked | ☐ |
| E-11 | **Giả lỗi tải số liệu** Giới thiệu bạn bè (chặn mạng / lỗi hệ thống) | Dev bật / tắt lỗi; hoặc QA chặn mạng ở DevTools nếu đủ (ghi rõ) | AC-35; NL-11; GT-04/05 | Blocked | ☐ |
| **E-12 ★** | **Đọc cờ "có quyền lợi"** của tài khoản đã gắn + chiến dịch có **% giảm > 0**; APP-002 giảm giá **chưa build** → kênh đọc do Dev cấp (màn / báo cáo / DB read-only); nếu APP-002 đã build thì quan sát **giảm giá giới thiệu ở trang chọn gói** (GA-06) | Có / Không cho từng tài khoản | AC-03 vế quyền lợi, AC-22…27; QT-15 | Blocked (không suy qua hoa hồng / thưởng reset — ngoài phạm vi) | ☐ |
| E-13 | **Dữ liệu cũ / số liệu seed:** CD-01 (30), CB-DD01 (90); ≥ 2 tài khoản **gắn trước bản sửa** (không nguồn) thuộc R-32; lượt bấm ghi trước bản sửa (Q-15); (tuỳ chọn) seed tài khoản để dựng 3-2-1 nhanh | R-30…R-32 (§3.4) | TK-02; AC-33 (nếu seed); QT-16 vế "tổng ≠ tổng nguồn" | Blocked | ☐ |
| **E-14** *(bổ sung)* | **Đọc bản ghi lượt bấm + tài khoản gắn** (chỉ đọc): thời điểm bấm, hạn, trạng thái (Còn hạn / Đã gắn / Hết hiệu lực / Bị thay thế), người giới thiệu, chiến dịch, nguồn, cờ quyền lợi, trình duyệt — vì **Bị thay thế / Hết hiệu lực / nguồn** chỉ gián tiếp thấy qua số đếm | QA đối chiếu Expected | hầu hết P1–P3; TT-01…04; KL-09; HN-03 | Blocked vế trạng thái (số đếm trên UI vẫn kiểm được) | ☐ |
| **E-15** *(bổ sung)* | **Thay chiến dịch mặc định giữa Round** (tắt N = 30, tạo mặc định mới N = 7) rồi **khôi phục** (tắt, tạo N = 30 mới — tắt không bật lại được) | S6 §3.3 | AC-23; KL-09; QT-03 "chiến dịch cuối cùng" | Blocked: AC-23, KL-09 | ☐ |
| **E-16** *(bổ sung 24/12, theo file case gộp)* | **Dev quay lại bản cũ rồi triển khai lại trên Dev** (TK-03: lượt bấm đã ghi phải giữ qua quay lại bản cũ) — chạy **cuối Round / Round riêng**, không song song case dùng R-01 | Dev rollback + redeploy, QA đọc lại lượt bấm (E-14) | TK-03 — `[GNLK_130]` | Blocked: `[GNLK_130]` (⏳ CH-APP-044) | **☐ cần Dev xác nhận** |
| **E-14 mở rộng** *(bổ sung 24/12)* | **Kênh đọc sự kiện theo dõi sau phát hành** (TK-05: lượt bấm, gắn, Hết hiệu lực / Bị thay thế kèm lý do, lượt bỏ qua do máy tự động) — nhật ký / bảng sự kiện chỉ đọc; **hoặc tách thành E riêng** nếu Dev cấp khác kênh E-14 | Dev cấp cách đọc | TK-05 — `[GNLK_132]`, `[GNLK_133]` | Blocked vế sự kiện (vế còn lại của case vẫn chấm) | **☐ cần Dev xác nhận** |

*Hook không mã E (ghi để Dev biết):* **Dev bắn thử 1 thông báo hệ thống tới chuông của người giới thiệu** cho đối chứng [ĐC-BÁO] của `[GNLK_126]` — thiếu → case `NA`. Bước [GÓI] (trang chọn gói) cần **APP-002 đã build**: `[GNLK_081]`, `[083]`, `[084]`, `[086]`, `[087]`, `[155]`.

**Số case thực theo E-xx (đồng bộ 24/12 với file case gộp `wiki/qa/test-cases/APP-004.md` mục Thống kê, 169 case — thay ước ≈ 130/194 của TP v1; INTAKE §8 chỉ ước ~55/190, bài học HB-081):** một case có thể cần nhiều E.

| E | Số case | E | Số case | E | Số case |
| --- | ---: | --- | ---: | --- | ---: |
| E-01 | 21 | E-07 | 8 | E-13 | 3 |
| E-02 | 15 | E-08 | **93** | E-14 | **121** (gồm vế mở rộng TK-05) |
| E-03 | **19** (A 17 / B 2 — B gồm `[GNLK_135]` TK-01, `[GNLK_145]`) | E-09 | 5 | E-15 | 1 |
| E-04 | 17 | E-10 | 5 | E-16 | 1 |
| E-05 | 9 | E-11 | 6 | | |
| E-06 | 6 | E-12 | 14 | | |

**Có ≥ 1 E-xx: 137 / 169 (A 109 / B 28) · cần hook ngoài E-08: 134 / 169 (A 107 / B 27) · cần hook ngoài E-08 và E-14: 95 / 169 (A 75 / B 20)** (số sau review loop 0, 24/12: A 134 / B 35). 32 case không có "Chặn thực thi" (chủ yếu case chữ đặc tả / UI không cần dựng). ★ E-01, E-02, E-03, E-04, E-12 vẫn bắt buộc Dev xác nhận trước Round; **E-14 (121 case) nên coi là bắt buộc thực tế** — thiếu thì phần lớn Expected trạng thái lượt / nguồn chỉ kiểm gián tiếp qua số đếm. Thiếu E-01 / E-03 / E-04 thì gần như toàn bộ P2 / P3 Blocked. **Chốt E-01…E-04, E-12 (và E-14, E-16 mở rộng) với Dev trước Round.**

### 3.3 Lịch dựng thời gian

**T = ngày thực thi Round** (ghi dd/MM/yyyy vào SEED-LOG; chọn **T có ngày trong tháng 01–28**). Mọi mốc viết `T−k` / `T+k`, Expected quy ra dd/MM/yyyy HH:mm từ T. `Tb` = **thời điểm hệ thống ghi lượt bấm** (đọc E-14, giờ VN); `H` = hạn thực của lượt (đọc E-14). **Không chép ngày ví dụ của AC (01/12, 08/12 09:59…) — GA-01**; Expected tính bằng công thức §3.8.

| Slot | Khung | Việc |
| --- | --- | --- |
| **S-PRE** *(tuỳ chọn, dài hạn)* | **T−8 chiều** và **T−1 sau 17:00** | (a) T−8: bấm link R-03 (mặc định N = 30) bằng **BR-6 Safari** và **BR-5 Firefox**, rồi để nguyên, **không mở lại** tới S5 — kiểm "giữ ≥ 8 ngày thật" (HN-02, Q-08; Safari có thể xoá sớm → ĐO & GHI); (b) T−1 **sau 17:00** (sau khi S0g xong vì S0g dùng BR-1): bấm link R-01 (N = 7) bằng BR-1 rồi **tắt máy qua đêm** — **tuỳ chọn, hiện không có case nào dùng** (qua đêm do `[GNLK_028]` làm ở S4 → S5); chỉ giữ nếu Hồng muốn thêm case (phải chạy xong trước S1 sáng T để không lẫn lượt BR-1). **S-PRE (T−8) cần Dev dựng trước: R-03 + link R-03 + chiến dịch mặc định N = 30 đang chạy** (S0 xếp ở T−4 sáng — sau S-PRE T−8; nếu Round có S-PRE thì phần dựng R-03 / CP-DEF / link R-03 phải xong **trước T−8**, không chờ S0). Thiếu S-PRE → case ngày thật ghi `Blocked (lịch)` / ĐO & GHI, không Chờ Q |
| **S0** *(dời từ T−1 chiều lên T−4 sáng theo review N-1, Hồng chốt 24/12)* | **T−4 08:00–12:00** (≈ 4 giờ, Dev + QA; không chạy case) | Dev xác nhận E-xx; dựng người giới thiệu R-xx, chiến dịch CP-*, thành viên đối tác (E-03, E-04); **R-08 / CP-OFF-A: bật ở S0, Dev tắt lúc 08:00 đầu S0f (T−1)** → ngày tắt vẫn = T−1; R-10 / CP-EXP-A: Dev đặt ngày kết thúc = T−3 ở S0 **sau khi QA sao chép link R-10** (tự hết hạn sau 23:59:59 T−3; case cần R-10 đã hết hạn chạy ở S0f); **khóa R-13**; dựng R-30…R-32 (E-13); ghi **GNLK-SEED-LOG** (§3.7) + giờ đồng hồ lệch. Chia tài khoản mới (NEW-*) và kiểm OTP |
| **S0a** *(tách S1 — review N-1)* | T−4 13:00–17:00 | **19 case** theo thứ tự: `[GNLK_001]` → `[002]` → `[003]` → `[004]` → `[005]` → `[007]` → `[010]` → `[014]` → `[015]` → `[016]` → `[017]` → `[018]` → `[019]` → `[020]` → `[021]` → `[022]` → `[023]` → `[024]` → `[025]`. Ước ≈ 3 giờ 15 phút. Mọi case [SẠCH] BR-1 / BR-2 đầu case; `[019]` → `[020]` (E-06); `[022]`–`[025]` Dev bật / tắt lỗi ghi lượt (E-09) từng case; **không dùng BR-3, BR-5, BR-6, BR-7, H-nn** |
| **S0b** | T−3 08:00–12:00 | **13 case:** `[GNLK_026]` → `[027]` → `[029]` → `[030]` → `[031]` → `[032]` → `[033]` → `[034]` → `[037]` → `[038]` → `[039]` → `[040]` → `[041]`. Ước ≈ 3 giờ 10 phút. `[026]` (E-09); `[033]` → `[034]` (BR-8); `[038]`, `[039]` → `[040]`; không dùng BR-5, BR-6, BR-7, H-nn |
| **S0c** | T−3 13:00–17:00 | **13 case:** `[GNLK_042]` → `[043]` → `[044]` → `[045]` → `[046]` → `[055]` → `[058]` → `[060]` → `[061]` → `[062]` → `[063]` → `[065]` → `[066]`. Ước ≈ 3 giờ 20 phút. Δ R-01 / R-02 / R-05 tuần tự (BR-15 một người giới thiệu tại một thời điểm); không dùng BR-5, BR-6, BR-7, H-nn |
| **S0d** | T−2 08:00–12:00 | **13 case:** `[GNLK_067]` → `[068]` → … → `[079]` (liên tục 067–079). Ước ≈ 3 giờ 20 phút. R-05 (N = 0) tuần tự; `[075]`–`[078]` cần EX-01…EX-04; không dùng BR-5, BR-6, BR-7, H-nn |
| **S0e** | T−2 13:00–17:00 | **20 case:** `[GNLK_080]` → `[103]` → `[104]` → `[105]` → `[106]` → `[107]` → `[108]` → `[109]` → `[110]` → `[113]` → `[114]` → `[115]` → `[116]` → `[131]` → `[117]` → `[120]` → `[121]` → `[122]` → `[123]` → `[124]`. Ước ≈ 3 giờ 15 phút. `[113]` → `[114]` → `[115]`; `[131]` **trước** `[117]` (R-33 "lần đầu mở màn"); `[120]` → `[121]` → `[122]` → `[123]`; `[104]` R-23 còn sạch; case P4 dùng BR-3 xong trước S4 |
| **S0f** | T−1 08:00–12:00 | **21 case:** `[GNLK_081]` → `[011]` → `[085]` → `[090]` → `[092]` → `[093]` → `[094]` → `[095]` → `[096]` → `[160]` → `[012]` → `[089]` → `[125]` → `[126]` → `[127]` → `[128]` → `[129]` → `[132]` → `[134]` → `[135]` → `[138]`. Ước ≈ 3 giờ 20 phút. **08:00 Dev tắt CP-OFF-A (ngày tắt = T−1, E-04)** rồi mới chạy; `[081]` đầu buổi ([ĐC-QL] của S0f = NEW-S071); `[011]`, `[085]` → `[094]`; `[092]` → `[096]`; `[012]`, `[089]`, `[095]` cần CP-EXP-A đã hết hạn (từ T−2); `[092]`, `[095]`, `[096]` trước `[097]` (S3); `[127]` BR-3 trước S4; `[093]`, `[127]` trước S6 |
| **S0g** | T−1 13:00–17:00 | **21 case:** `[GNLK_139]` → `[140]` → `[141]` → `[142]` → `[143]` → `[145]` → `[146]` → `[147]` → `[149]` → `[150]` → `[154]` → `[157]` → `[158]` → `[159]` → `[161]` → `[164]` → `[165]` → `[166]` → `[167]` → `[168]` → `[169]`. Ước ≈ 3 giờ 40 phút. Δ R-01 tuần tự; `[164]` R-13 còn khóa (khóa từ S0, mở ở S6); không dùng BR-5, BR-6, BR-7, H-nn; S-PRE (b) nếu Hồng giữ thì bấm BR-1 sau 17:00 |
| **S1** *(rút gọn theo review N-1)* | T 09:00–12:00 | **Chỉ phần bắt buộc xong trước S2a** (≈ 50 phút; không S-PRE ≈ 1 giờ 30 phút; còn lại là dự phòng, chạy bù case S0a…S0g trượt / Blocked nếu ràng buộc cho phép): `[GNLK_137]` (BR-10, BR-7) → bước 1–2 `[056]` (BR-7 bấm R-14, giữ tới S2a) → bước 1 `[111]` (H-14) → bước 1 `[084]` (H-11) → bước 1 `[086]` (H-12) → bước 1 `[087]` (H-09) → bước 1–2 `[088]` (BR-2, NEW-S079 khi CP-OFF-B còn chạy). **Không có S-PRE** thì thêm `[035]`, `[036]`, `[118]` → `[119]`. Bấm link R-09 (CP-OFF-B), R-11 (CP-EXP-B), R-12 (CP-N7G), R-14 để **giữ lượt chờ** tới S2a — mỗi lượt giữ ở **profile riêng H-nn** (§3.6), R-14 trên **BR-7** (`[GNLK_056]`); không mở link R-09 / R-11 / R-12 / R-14 bằng trình duyệt khác. **R-03 (AC-23) không bấm ở S1** — bấm ở **S4** (BR-3 tự do trong S0a–S3 cho case P4). **Sao chép link ở S0** (trước khi Dev đổi trạng thái): R-08, 09, 10, 11, 12, 13, 14, 14_b, 14_c, 15 — sau khi tắt / hết hạn / gỡ / khóa màn không còn Link / Mã (LP2-2d) |
| **S2a** | T 13:00–17:00 | *(S2 cũ tách đôi theo review M-1, Hồng chốt 24/12: 1 tester, 2 khung liền nhau — S2 cũ 23 case, 13 case biên ± phút ≈ 6–7,5 giờ tuần tự.)* **Sự kiện Dev (E-04) theo thứ tự:** (1) **lùi ngày kết thúc CP-EXP-B về T−1** (sau `[GNLK_152]` "ngày KT = hôm nay"); (2) **tắt CP-OFF-B**; (3) **gỡ R-12 khỏi CP-N7G**; (4) **khóa R-14** (ngay sau đó bước 1 của `[GNLK_153]`, **không Job** giữa khóa R-14 và bước 1 đó). **14 case S2a:** `[GNLK_013]`, `[047]`, `[051]`, `[053]`, `[054]`, `[057]`, `[059]`, `[064]`, `[082]`, `[091]`, `[151]`, `[152]`, `[155]`, `[156]` (5 case biên: `[047]`, `[051]`, `[053]`, `[054]`, `[082]`) + các bước S2a của `[056]`, `[084]`, `[086]`–`[088]`, `[111]`, `[153]`. `[GNLK_082]` chạy đầu S2a (NEW-S072 là [ĐC-QL] của S2a / S2b). Ước ≈ 3 giờ 55 phút; Dev trực liên tục |
| **S2b** | T 17:00–21:00 (liền sau S2a) | **9 case:** `[GNLK_006]`, `[008]`, `[009]`, `[048]`–`[050]`, `[052]`, `[144]`, `[148]` (**8 case biên**: `[006]`, `[008]`, `[009]`, `[048]`, `[049]`, `[050]`, `[052]`, `[148]`); `[GNLK_133]` (BR-3, E-01 / E-02 / E-06) chen khi BR-3 rảnh, **không chạy trong S2a**. BR-15 tuần tự R-06 → R-07 → R-03; [SẠCH] BR-1 / BR-2 trước mỗi lần đổi case giữ lượt. Ước ≈ 3 giờ 45 phút; Dev trực tới 21:00 |
| **S3** | **sau S2b — chốt T 21:00–22:30** | **Kích Job** (E-02): AC-19, AC-32, HN-03; **Chờ đăng ký sau Job** (GA-04); số liệu Giới thiệu bạn bè (AC-31…33, R-21 / R-22 / R-24). 8 case: `[GNLK_097]`–`[102]`, `[112]`, `[162]` (+ bước S3 của `[088]`, `[111]`, `[153]`, `[133]`). Thứ tự: `[112]` → `[097]`; chuỗi `[098]` → `[099]` → `[100]` liền; `[101]`, `[102]` sau `[100]` (dùng / [SẠCH] BR-1, BR-2) |
| **S4** | **sau S3 — chốt T 22:30** | Bấm link R-01 (BR-1) → **tắt máy / đóng trình duyệt qua đêm** (`[GNLK_028]`); bấm link R-03 trên **BR-3** (bước 1 của `[GNLK_083]`, AC-23) và **giữ BR-3 tới S6** (không dùng / không [SẠCH] BR-3 từ đây); không dùng BR-1 tới bước 3 của `[GNLK_028]` |
| **S5** | T+1 08:30 | Mở lại BR-1: lượt còn nguyên (QT-04, HN-02); kiểm **BR-5 / BR-6 từ S-PRE** (≥ 8 ngày) rồi `[GNLK_035]` (BR-5), `[GNLK_036]` (BR-6). **PII-4 dùng BR-5 (Firefox):** có S-PRE → `[GNLK_118]` → `[GNLK_119]` dời sang S5, sau `[GNLK_035]`; không có S-PRE → chạy ở S1 (**cách lịch gộp đang dùng, không tách profile Firefox riêng**) |
| **S6** | T+1 10:00–11:30 | **Mọi case cần mặc định N = 30 xong trước** (`[GNLK_007]`, `[009]`, `[013]`, `[093]`, `[117]`, `[127]`, `[136]`). **Thay chiến dịch mặc định** (E-15; bước 2–8 của `[GNLK_083]`): tắt N = 30, tạo mặc định mới N = 7 → **AC-23**, KL-09 (hạn lượt cũ không đổi, đọc E-14); **`[GNLK_163]` (perf-smoke) chạy xen lúc chờ Dev thay mặc định, trước bước reset NEW-\*** (Precondition cần số liệu 3-2-1 của R-22 do `[GNLK_100]` dựng ở S3; reset sẽ xoá số liệu này — lịch cũ xếp ở S1 là chạy trước điều kiện); rồi **khôi phục** (tắt, tạo `GNLK_MD30_R2` N = 30) và dọn: Dev reset tài khoản NEW-* và lượt bấm (E-08) |

**Tách S1 (review N-1, Hồng chốt 24/12: 1 tester):** S1 cũ xếp 122 case + bước S1 của 6 case ≈ 23 giờ thao tác trong 3 giờ — không khả thi. **120 case không phụ thuộc giờ trong ngày T chuyển sang 7 buổi S0a…S0g (T−4 chiều → T−1 chiều, mỗi buổi 4 giờ, tải ước ≈ 3 giờ 10 – 3 giờ 40 phút, đệm ≥ 20 phút)**; `[GNLK_163]` sang S6; S1 chỉ còn phần bắt buộc trước S2a. Mỗi case S0a…S0g tự [SẠCH] đầu case, **không giữ lượt sang buổi khác**; không dùng BR-5 / BR-6 (giữ lượt S-PRE), BR-7 và H-09 / H-11 / H-12 / H-14 (dành S1 → S2a / S3); lượt giữ qua slot (H-nn, BR-7: S1 → S2a / S3; BR-1: S4 → S5; BR-3: S4 → S6; BR-5 / BR-6: S-PRE → S5) **không đổi ngày** nên mọi Δ thời gian / hạn N = 1 / 7 / 30 giữ nguyên. Ước thời lượng = 3 phút chuẩn bị ([SẠCH], SEED-LOG, evidence) + 1 phút / bước + 5 phút / tài khoản tạo bằng OTP / email / Google / Apple + 4 phút nếu Dev giả lỗi / giả lập / gửi thẳng yêu cầu (E-06, E-09, E-10, E-11) — **là ước để chia buổi, không phải số đo**; tester ghi giờ thực vào SEED-LOG, buổi nào trượt quá 4 giờ thì chuyển case cuối buổi sang buổi kế (giữ ràng buộc thứ tự) hoặc phần dự phòng của S1. Tổng 120 case ≈ 23 giờ 05 phút / 7 buổi. **Round 1 tester dài thêm 3 ngày: T−4 sáng → T+1** (S-PRE T−8 tuỳ chọn). Nếu sau này có tester thứ hai (BR / định danh riêng) có thể gộp S0a…S0g còn ≈ 2 ngày — phải chia lại người giới thiệu đọc Δ để hai người không chạy song song cùng R-nn.

**Khuôn [BIÊN] (mỗi case biên phút; áp AC-03, AC-04, TM-xx §3.5):** (1) QA [SẠCH] BR-x, bấm link, ghi `Tb`; (2) Dev (E-01) đặt hạn **H = giờ hiện tại + 20 phút (tròn phút)**; QA đọc lại H (E-14); (3) QA mở trang đăng ký **không qua link**, nhập SĐT / email, bấm Gửi mã xác thực lúc **H − 4 phút** (OTP còn hiệu lực — OTP hết hạn trước thì gửi lại); (4) **Biên −1:** nhập mã và bấm xác thực xong lúc **H − 1 phút** → tạo xong **trước hạn**; **Biên +1:** xong lúc **H + 1 phút** → **sau hạn**; **AC-04:** mở trang đăng ký lúc **H − 2 phút**, xác thực xong lúc **H + 1 phút** (mốc = lúc xác thực xong, không phải lúc mở trang); (5) **đúng thời điểm H không khẳng định** (GA-01) — ĐO & GHI nếu cần; (6) quay màn hình có đồng hồ giây; **mỗi case một định danh mới riêng; người giới thiệu có thể dùng chung** vì Expected theo Δ và các case chạy tuần tự (R-01: `[GNLK_047]`–`[050]`; R-06: `[006]`, `[051]`, `[052]`; R-07: `[008]`, `[053]`, `[054]`); **case cặp ±1 (`[GNLK_006]`, `[008]`, `[009]`) dùng hai định danh** (hai cửa sổ [BIÊN] ≈ 55 phút), nửa −1 làm [ĐC-GẮN] cho nửa +1; **hai case biên chỉ chạy xen** (lệch nhau 5–10 phút) khi **khác trình duyệt giữ lượt** (BR-1 ↔ BR-2) **và khác người giới thiệu đọc Δ** (R-01 ở BR-13 ↔ R-03 / R-06 / R-07 ở BR-15); trong ≈ 15 phút chờ của một cửa sổ (từ lúc Dev đặt H tới H − 4 phút) làm bước ngắn bằng trình duyệt khác (H-nn, BR-4, BR-7, BR-12).

**Lịch S2a / S2b chi tiết (chép từ file case gộp, mục "Phân bổ S2a / S2b"; giờ là ước, thứ tự là bắt buộc):**

| Khung | Khối | Giờ (ước) | Việc | Ràng buộc giữ |
| --- | --- | --- | --- | --- |
| S2a | 1 | 13:00–13:10 | `[GNLK_152]` (BR-15 đăng nhập R-11, BR-2) | Trước sự kiện Dev (1) |
| S2a | 2 | 13:10–13:55 | `[082]` (BR-2, R-01) ‖ `[054]` (BR-1, R-07; bắt đầu sau 5 phút). Trong chờ: **sự kiện Dev (1)** | `[082]` đầu S2a (NEW-S072 = [ĐC-QL]); `[054]` [SẠCH] BR-2 rồi đối chứng sau khi `[082]` xong bước 4 |
| S2a | 3 | 13:55–15:05 | `[059]` (BR-2, Δ R-01, ≈ 70 phút). Trong ≈ 55 phút chờ bước 7: `[053]` (BR-1, R-07) → `[151]` (BR-1, R-02); `[084]` bước 3–7 (H-11); `[091]` (BR-4); **sự kiện Dev (2)** → `[087]` bước 3–7 (H-09), bước 3 của `[088]`, `[155]` | Cửa sổ Δ R-01 của `[059]`: không mở link R-01, không tạo tài khoản gắn R-01; **không kích Job** trong khối |
| S2a | 4 | 15:05–15:25 | **Sự kiện Dev (3)** → `[086]` bước 3–7 (H-12), `[013]` (BR-2), [SẠCH] BR-2, `[156]` (BR-2) | `[013]`, `[156]` sau sự kiện (3) |
| S2a | 5 | 15:25–15:45 | **Sự kiện Dev (4)** → **ngay** bước 1 của `[153]` (H-14) → `[056]` bước 4–8 (BR-7; đối chứng BR-2; Job ở bước 6) | Không Job giữa khóa R-14 và bước 1 của `[153]` |
| S2a | 6 | 15:45–16:25 | `[047]` (BR-1, R-01) ‖ `[051]` (BR-2, R-06; sau 5–10 phút) | Khác trình duyệt, khác người giới thiệu |
| S2a | 7 | 16:25–16:55 | `[064]` (BR-1, Δ R-01) → `[057]` (BR-1, R-14_b; đối chứng BR-2 Δ R-01; Job) | Tuần tự (cùng Δ R-01) |
| S2b | 1 | 17:00–17:45 | `[148]` (BR-1, R-01) ‖ `[052]` (BR-2, R-06; sau 5–10 phút) | Khác trình duyệt giữ lượt, khác người giới thiệu |
| S2b | 2 | 17:45–18:45 | `[006]` (R-06: cửa sổ 1 BR-1 → cửa sổ 2 BR-2); trong chờ cửa sổ 1: `[144]` (BR-2, R-14_c, Job); `[048]` (BR-1, R-01) xen khi `[006]` sang bước 6 | BR-15 chỉ một người giới thiệu tại một thời điểm |
| S2b | 3 | 18:45–19:45 | `[008]` (R-07) ‖ `[049]` (BR-1, R-01) | Như khối 2 |
| S2b | 4 | 19:45–20:45 | `[009]` (R-03, trước S6) ‖ `[050]` (BR-1, R-01, Google) | Như khối 2 |

**Chốt S3 / S4 (review M-1, 24/12):** **S3 dời sau S2b = T 21:00–22:30; S4 sau S3 = T 22:30**, vẫn qua đêm tới S5 (T+1 08:30). **Giờ Dev trực (cập nhật theo tách S1, review N-1 / N-3; đã được Hồng chấp nhận 24/12 cùng lịch Round T−4 → T+1, 1 tester — brief §6 mục 7):** **T−4, T−3, T−2, T−1: 08:00–17:00** (T−4: S0 dựng seed + S0a; mỗi ngày E-01, E-04, E-06, E-08, E-09, E-10, E-12, E-13, E-14; T−1 08:00 Dev tắt CP-OFF-A); **T: 09:00–12:00** (S1: E-07, E-08, E-14) **và 13:00–22:30 liên tục** (S2a → S3: E-01, E-02, E-04, E-05); **T+1: 08:30–11:30** (S5, S6). **Phương án dự phòng nếu Dev không trực tối (giữ là dự phòng, chưa được xác nhận — chỉ dùng khi Dev xác nhận trực sớm):** dời **S3 sang sáng T+1 (07:00–08:30) trước S5** — **lúc đó Dev phải trực sớm từ 07:00 (thay vì 08:30) và S3 cần Dev (E-02 kích Job)**; bốn ngày T−4…T−1 và S1 / S2a / S2b không đổi. Đã kiểm ràng buộc với lịch mới S0a…S0g: (a) lượt giữ ở H-09 / H-11 / H-12 / H-14 (N = 7) và hạn các case S3 không bị phá (chênh < 1 ngày); (b) S3 chỉ phụ thuộc sự kiện Dev của S2a (tắt CP-OFF-B, khóa R-14), không phụ thuộc case biên S2b; **nhưng** (c) `[GNLK_098]`–`[102]` [SẠCH] BR-1 / BR-2 và `[GNLK_133]` [SẠCH] BR-3 — **sẽ xoá lượt qua đêm của `[GNLK_028]` (BR-1) và lượt R-03 của `[GNLK_083]` (BR-3)** nếu S4 chạy trước S3. Vì vậy ở phương án dự phòng **`[GNLK_028]` bước 1–2 và `[GNLK_083]` bước 1 phải dời xuống sau S3 (sáng T+1 ≈ 09:00), qua đêm T+1 → T+2, S5 / S6 dời sang T+2** — **Round kéo dài thêm 1 ngày** (S-PRE R-03 N = 30 vẫn còn hạn: T−8 → T+2 = 10 ngày; Dev trực T+1 từ 07:00 tới ≈ 10:00 và T+2 08:30–11:30). Case S0a…S0g **không bị ảnh hưởng** (đã xong trước T; `[GNLK_092]`, `[095]`, `[096]` ở S0f vẫn trước `[097]` ở S3; `[127]` BR-3 ở S0f vẫn trước S4; CP-OFF-A tắt T−1, CP-EXP-A hết hạn T−3 không đổi; R-13 khóa từ S0 tới S6 không đổi). Phương án chính (S3 tối T) không kéo dài: tổng Round **T−4 sáng → T+1** (thêm 3 ngày so với lịch trước tách S1); phương án dự phòng **T−4 sáng → T+2**.

**Khuôn [QUA ĐÊM]:** bấm ở S4, **tắt máy / đóng trình duyệt thật** (không chỉ đóng tab), mở lại ở S5; Expected = lượt còn hạn (N ≥ 1) → trang đăng ký không banner, ô mã trống; N = 0 → mất.

### 3.4 Người giới thiệu và tài khoản (seed riêng GNLK)

Mật khẩu / OTP do QA lead giữ (không ghi vào wiki). **Mã giới thiệu** do môi trường cấp khi tạo — ghi vào **GNLK-SEED-LOG** (§3.7); Expected viết `‹mã của R-nn ở SEED-LOG›`. Tên hiển thị / công ty đặt cố định để Expected banner tính được (GA-14): **banner = "‹Tên hiển thị› mời bạn dùng Gopany ERP · ‹Công ty› · Mã ‹mã›"**, không so cứng "Trần Thu Linh / Minh An" của ảnh.

| Mã | Tên hiển thị | Công ty (banner) | Chiến dịch áp (CP) | N | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **R-01** | `GNLK Linh Tran` | `GNLK Cong Ty Minh An` | CP-N7 (đối tác) | 7 | Người giới thiệu **A** (chính): AC-01…06, 09, 10, 12; bảo mật **A** (AC-36); xem số ở BR-13 |
| **R-02** | `GNLK Minh Pham` | `GNLK Cong Ty Hoa Binh` | CP-N7 | 7 | **B**: link B (AC-09, 11, 14); mã tự nhập (AC-11); bảo mật **B**; xem số ở BR-14 |
| **R-03** | `GNLK Hung Le` | `GNLK Cong Ty Phu Cuong` | **CP-DEF** (mặc định, không thuộc đối tác) | 30 | AC-08 (không giới hạn, N = 30); AC-23, KL-09 (thay mặc định ở S6); S-PRE |
| **R-04** | `GNLK Doi Tac Chin Muoi` | `GNLK Cong Ty Dai Viet` | CP-N90 | 90 | AC-07 (đối tác N = 90, không theo mặc định) |
| **R-05** | `GNLK Khong Nho` | `GNLK Cong Ty Tan Phat` | CP-N0 | 0 | AC-15, 16 (N = 0); Q-16 |
| **R-06** | `GNLK Mot Ngay` | `GNLK Cong Ty An Khang` | CP-N1 | 1 | Biên 24 giờ |
| **R-07** | `GNLK Mot Tram Tam Muoi` | `GNLK Cong Ty Bao Long` | CP-N180 | 180 | Biên trên 180 ngày |
| **R-08** | `GNLK Da Tat` | `GNLK Cong Ty Song Da` | CP-OFF-A (bật ở S0 T−4, **Dev tắt 08:00 đầu S0f (T−1)** → ngày tắt T−1; case cần R-08 đã tắt chạy ở S0f) | 7 | AC-25 (link cũ vẫn ghi), AC-30 (nhãn "Đã kết thúc T−1", 5 thẻ vẫn hiện, không Link / Mã) |
| **R-09** | `GNLK Tat Sau Khi Bam` | `GNLK Cong Ty Tay Do` | CP-OFF-B (**tắt ở S2a, sau khi bấm**) | 7 | QT-15 "chiến dịch tắt sau khi bấm → gắn, không quyền lợi"; KL-02, QH-01 |
| **R-10** | `GNLK Het Han Truoc` | `GNLK Cong Ty Kim Long` | CP-EXP-A (ngày KT = T−3) | 7 | QT-01 "hết hạn vẫn ghi"; nhãn "Đã kết thúc T−3" |
| **R-11** | `GNLK Het Han Giua Chung` | `GNLK Cong Ty Viet Hung` | CP-EXP-B (KT lùi về **T−1 ở S2a**, sau khi bấm ở S1) | 7 | AC-24 (bấm trước hết hạn, đăng ký sau → gắn, không quyền lợi) |
| **R-12** | `GNLK Roi Doi Tac` | `GNLK Cong Ty Thanh Binh` | CP-N7G (đối tác; **gỡ ở S2a**) | 7 | AC-26 (người giới thiệu rời đối tác) |
| **R-13** | `GNLK Bi Khoa Truoc` | `GNLK Cong Ty Ngoc Lan` | CP-N7 — **khóa từ S0** | 7 | AC-13, NL-01 (không banner, không ghi) |
| **R-14** | `GNLK Khoa Giua Chung` | `GNLK Cong Ty Ha Tien` | CP-N7 — bấm S1, **khóa S2a** | 7 | AC-19, NL-04 (khóa trước lúc tạo xong); Q-07. Dùng chung P2 / P3: `[GNLK_056]` (giữ lượt ở **BR-7**) và `[GNLK_111]` (giữ lượt ở **H-14**), cùng một sự kiện khóa ở S2a; `[GNLK_153]` mở khóa ở S3 sau cả hai |
| **R-14_b**, **R-14_c** | `GNLK Khoa Giua Chung B`, `GNLK Khoa Giua Chung C` | `GNLK Cong Ty Ha Tien B`, `… C` (nếu tạo được; không thì dùng chung công ty R-14, ghi SEED-LOG) | CP-N7, **chưa khóa** | 7 | **Bản sao R-14** (R-14 chỉ dùng một lần cho AC-19): `[GNLK_057]`, `[GNLK_144]`; Dev **mở khóa sau case** |
| **R-33** | `GNLK Dong Nghiep Linh` | `GNLK Cong Ty Minh An` (**cùng workspace với R-01**, tài khoản thứ hai) | **không thuộc đối tác** → CP-DEF | 30 | Đồng nghiệp cùng workspace R-01: `[GNLK_117]`, `[GNLK_131]`; dùng **trước S6**; xem số ở **BR-16** |
| **R-15** | `GNLK Co Ngay Ket Thuc` | `GNLK Cong Ty Dong Xanh` | CP-N7K (KT = **KT-A**) | 7 | AC-28 (nhãn "Đang diễn ra · Kết thúc KT-A") |
| **R-16** | `GNLK Chua Co Chien Dich` | `GNLK Cong Ty Khoi Nghiep` | **chưa từng thuộc chiến dịch nào** (E-04) | — | Q-13 ĐO & GHI (Giới thiệu bạn bè hiện gì, link cũ có ghi không) |
| **R-17** | `GNLK Ten Ky Tu Dac Biet` *(tên có ký tự lạ / chuỗi giống thẻ — mô tả bằng lời, không payload)* | `GNLK Cong Ty "Ten Dai" Rat Dai …` *(tên dài, có dấu nháy)* | CP-N7 | 7 | Banner không vỡ / không thực thi nội dung (SEC-7, Q-17, ĐO & GHI) |
| **R-21** | `GNLK So Lieu Bon` | `GNLK Cong Ty So Mot` | CP-N7 | 7 | **Số tuyệt đối sạch:** AC-31 (Lượt mở 4, Chờ 2), AC-32 (một lượt quá hạn → Chờ 1, Lượt mở vẫn 4) — **chỉ dùng cho nhóm này** |
| **R-22** | `GNLK So Lieu Sau` | `GNLK Cong Ty So Hai` | CP-N7 | 7 | **Sạch:** AC-33 (3 Qua link · 2 Quay lại sau · 1 Nhập mã) — Expected §3.8 |
| **R-23** | `GNLK So Lieu Khong` | `GNLK Cong Ty So Ba` | CP-N7 | 7 | **Sạch:** LP2-2b (chưa ai mở → mọi thẻ = 0, "Qua link 0 · Quay lại sau 0 · Nhập mã 0") |
| **R-24** | `GNLK So Lieu N0` | `GNLK Cong Ty So Bon` | CP-N0 | 0 | **Sạch:** Chờ đăng ký **không đếm** N = 0 (GA-03, QT-12) |
| **R-30** | `GNLK Cu CBDD01` | `GNLK Cong Ty Cu Chin` | **CB-DD01** (legacy, N = 90) | 90 | TK-02 (giữ N đã đặt) — E-13 |
| **R-31** | `GNLK Cu CD01` | `GNLK Cong Ty Cu Ba` | **CD-01** (legacy, N = 30) | 30 | TK-02; nếu CD-01 chính là mặc định đang chạy thì **R-31 = R-03** |
| **R-32** | `GNLK Gan Truoc Ban Sua` | `GNLK Cong Ty Cu Hai` | CP-N7 | 7 | Có **≥ 2 tài khoản gắn trước bản sửa** (không nguồn) + 1 lượt bấm cũ (Q-15) — E-13; QT-16 "tổng ≠ tổng nguồn" |

**Quy ước số liệu:** mọi case kiểm số liệu ghi **3 số trước thao tác** (Lượt mở · Chờ đăng ký · Đã đăng ký + dòng nguồn) rồi so **Δ** (§3.8); **R-21…R-24 chỉ dùng cho case số tuyệt đối và tuyệt đối không dùng chung**. R-01 / R-02 dùng nhiều case → luôn Δ.

**Tài khoản đã có (cho AC-17, 18, NL-05; E-08):** **EX-01** SĐT `0913000001` · **EX-02** email `gnlk.exist.mail@testmail.gopany.test` · **EX-03** Google `gnlk.exist.gg@gmail.com` · **EX-04** Apple ID test (email ẩn — relay ghi SEED-LOG). EX-01 đăng nhập sẵn ở **BR-9**.

**Kho định danh mới — dùng 1 lần (E-08), mở rộng 24/12 theo file case gộp:** **NEW-S001…S101** SĐT `0913100001`…`0913100101` (nhận OTP Zalo; TP v1 chỉ 60 → **thiếu 41**; nay **100 dùng trong case + S091 dự phòng** cho [ĐC-QL] — dải S001…S101, review m-4) · **NEW-E001…E040** email `gnlk.new.001@testmail.gopany.test`…`040` (dùng 12; hộp thư QA đọc được) · **NEW-G01…G12** Google `gnlk.gg.01@gmail.com`…`12` (dùng 6; QA tạo, chưa từng vào Gopany) · **NEW-A01…A06** Apple ID test (dùng 3; email ẩn, relay ghi SEED-LOG). Mỗi case ghi định danh đã dùng vào SEED-LOG; Dev reset ở S6. **Dải cấp theo part (không chồng, thứ tự P1 → P4; bảng đổi từng định danh ở `_parts-APP-004/ID-MAP.md` §3):**

| Part | NEW-S | NEW-E | NEW-G | NEW-A |
| --- | --- | --- | --- | --- |
| P1 | S001…S026 (26) | E001…E005 (5) | — | — |
| P2 | S027…S070 (44) | E006…E010 (5) | G01…G05 (5) | A01…A02 (2) |
| P3 | S071…S091 (21; **S091 dự phòng** cho [ĐC-QL]) | E011 (1) | — | — |
| P4 | S092…S101 (10) | E012 (1) | G06 (1) | A03 (1) |
| **Tổng cần** | **100 dùng + S091 dự phòng** (dải S001…S101) | 12 | 6 | 3 |

Có chủ đích dùng lại: NEW-S001 / NEW-E001 gõ ở `[GNLK_003]` (không gửi mã; `[GNLK_014]` gõ lại SĐT S001, chỉ bấm gửi mã, không tạo tài khoản); **NEW-E001 sau đó dùng tạo tài khoản thật ở bước 7 của `[GNLK_023]`** (review m-5); NEW-S092 tạo ở `[GNLK_120]` rồi dùng lại ở `[GNLK_121]`, `[GNLK_123]`; NEW-S079 tạo ở `[GNLK_088]` rồi dùng ở `[GNLK_155]`. Môi trường không cấp đủ SĐT nhận OTP Zalo → QA lấy định danh chưa dùng kế tiếp, ghi SEED-LOG (Expected không phụ thuộc giá trị SĐT).

**Seed bổ sung ngoài bảng R / EX (đồng bộ file case gộp):** **ZL-GUI / ZL-NHAN** hai tài khoản Zalo test của QA (gửi / nhận link cho preview máy tự động — `[GNLK_019]`, `[GNLK_138]`) · **FB-GNLK** tài khoản Facebook test của QA (preview Facebook — `[GNLK_020]`) · **MA-SAI-1** = mã giới thiệu của R-01 đổi ký tự cuối, Dev xác nhận qua E-14 là mã **không tồn tại** (ghi SEED-LOG); **[LINK-SAI]** = link R-01 thay phần mã bằng MA-SAI-1 (`[GNLK_014]`, `[016]`, `[139]`, `[164]` dùng chung). **Mã Nhập mã:** mã giới thiệu của R-02 (AC-11) hoặc R-22 (AC-33).

**Mốc PII "người chưa đăng ký" (AC-37, KL-11):** **PII-1** SĐT `0913199001` (nhập vào trang đăng ký, bấm Gửi mã, **bỏ không nhập mã**) · **PII-2** email `gnlk.unreg.001@testmail.gopany.test` (tương tự) · **PII-3** địa chỉ IP của máy QA dùng cho lượt bấm (ghi SEED-LOG) · **PII-4** tên trình duyệt / profile của lượt bấm (Firefox `BR-5` và `GNLK-P2` `BR-2`). Dùng lượt bấm vào link R-01 để "người chưa đăng ký" tồn tại trong thẻ Chờ đăng ký; tìm các mốc này trong UI + Network / DOM của màn Giới thiệu bạn bè (GA-12).

### 3.5 Chiến dịch, N và quy ước dựng

**N chỉ đặt khi chiến dịch chưa chạy** → mỗi N một chiến dịch; **chiến dịch tắt không bật lại**; **chiến dịch mặc định chỉ một đang chạy** (E-04 xác nhận). Chiến dịch có **% giảm > 0** (E-12) cho mọi CP dùng với quyền lợi.

| Mã | Tên chiến dịch (Admin) | Loại | N | Ngày KT | Thành viên / trạng thái theo slot |
| --- | --- | --- | ---: | --- | --- |
| **CP-DEF** | `CD-01` nếu đang là mặc định N = 30; không thì `GNLK_MD30` | Mặc định | **30** | Không giới hạn | R-03 (và mọi người không thuộc đối tác); **thay ở S6** bằng `GNLK_MD07_MOI` (N = 7) rồi `GNLK_MD30_R2` (N = 30) |
| **CP-N7** | `GNLK_DT07` | Đối tác | **7** | Không giới hạn | R-01, 02, 13, 14, 17, 21, 22, 23, 32 |
| **CP-N0** | `GNLK_DT00` | Đối tác | **0** | Không giới hạn | R-05, R-24 |
| **CP-N1** | `GNLK_DT01` | Đối tác | **1** | Không giới hạn | R-06 |
| **CP-N90** | `GNLK_DT90` | Đối tác | **90** | Không giới hạn | R-04 |
| **CP-N180** | `GNLK_DT180` | Đối tác | **180** | Không giới hạn | R-07 |
| **CP-N7K** | `GNLK_DT07_KT` | Đối tác | 7 | **KT-A** = 31/01/2027 nếu T ≤ 20/01/2027, ngược lại T+40 (ghi SEED-LOG) | R-15 |
| **CP-OFF-A** | `GNLK_DT07_TATTRUOC` | Đối tác | 7 | — | R-08; bật ở S0 (T−4), **tắt 08:00 đầu S0f (T−1)** |
| **CP-OFF-B** | `GNLK_DT07_TATSAU` | Đối tác | 7 | — | R-09; **tắt ở S2a** (sau lượt bấm S1) |
| **CP-EXP-A** | `GNLK_DT07_HETHAN_A` | Đối tác | 7 | **T−3** (Dev đặt ở S0 (T−4), sau khi bật và sau khi QA sao chép link R-10; hết hạn sau 23:59:59 T−3, case cần R-10 đã hết hạn ở S0f) | R-10 |
| **CP-EXP-B** | `GNLK_DT07_HETHAN_B` | Đối tác | 7 | T+30 lúc dựng → **T−1 ở S2a** | R-11 |
| **CP-N7G** | `GNLK_DT07_GO` | Đối tác | 7 | Không giới hạn | R-12; **bị gỡ ở S2a** (sau lượt bấm S1) → áp lại mặc định |
| **CP-LEG1 / 2** | `CD-01` (30) / `CB-DD01` (90) | legacy | 30 / 90 | giữ nguyên | R-31 / R-30; **chỉ quan sát**, không sửa |

**Bảng N → hạn (kiểm với E-01, §3.3):**

| N | Người giới thiệu | Hạn H = `Tb` + | Còn hạn (biên −1) | Quá hạn (biên +1) |
| ---: | --- | --- | --- | --- |
| 0 | R-05, R-24 | không có hạn — **chỉ trong lần mở từ link** | đăng ký ngay / đi Google, Apple, lấy mã rồi quay về cùng lần mở | đóng trang rồi mở lại trang đăng ký (Q-16: F5 / tab mới / Back / đổi tab Email ↔ SĐT → `Chờ Q-16`) |
| 1 | R-06 | 24 giờ | lùi bấm 23 giờ 59 phút | lùi bấm 24 giờ 01 phút |
| 7 | R-01, 02, 13, 14, 21, 22 | 7 × 24 = 168 giờ | H − 1 phút (§3.3 [BIÊN]); lùi 6 ngày 23 giờ (AC-10: "ngày 6") | H + 1 phút; lùi 7 ngày 00 giờ 01 phút |
| 30 | R-03 | 30 × 24 = 720 giờ | lùi 29 ngày 23 giờ | lùi 30 ngày 00 giờ 01 phút (AC-08) |
| 90 | R-04 | 2.160 giờ | lùi 89 ngày 23 giờ | lùi 90 ngày 00 giờ 01 phút |
| 180 | R-07 | 4.320 giờ | lùi 179 ngày 23 giờ | lùi 180 ngày 00 giờ 01 phút |

### 3.6 Trình duyệt có tên (BR-n) và cách đăng ký

| Mã | Trình duyệt / profile | Cài đặt | Dùng cho |
| --- | --- | --- | --- |
| **BR-1** | Chrome profile `GNLK-P1` | Mặc định, cho lưu dữ liệu | Trình duyệt chính mọi luồng; qua đêm (S4 / S5) |
| **BR-2** | Chrome profile `GNLK-P2` | Mặc định | "Trình duyệt thứ hai" — đếm Chờ đăng ký (AC-31); PII-4 |
| **BR-3** | Chrome profile `GNLK-P3` | Mặc định | "Trình duyệt thứ ba". S0a–S3 dùng + [SẠCH] bình thường (case P4 `[GNLK_113]`, `[114]`, `[117]`, `[123]`, `[127]`, `[133]`); **từ S4 giữ lượt R-03 cho AC-23 (`[GNLK_083]`) → không dùng / không [SẠCH] tới S6** |
| **BR-4** | Chrome **ẩn danh** (mở mới mỗi case) | Cửa sổ ẩn danh | Ẩn danh đã đóng → mất lượt, nhưng Chờ vẫn đếm tới hết hạn (QT-12) |
| **BR-5** | Firefox mới nhất, profile `GNLK-FF` | Mặc định | Nhiều trình duyệt; S-PRE (giữ lượt R-03 tới S5); PII-4 (`[GNLK_118]`, `[119]` — dời sang S5 sau `[GNLK_035]` nếu có S-PRE, không thì S1) |
| **BR-6** | **Safari macOS** (E-07) | Mặc định | Độ bền Safari (HN-02, Q-08, ĐO & GHI) |
| **BR-7** | **Safari iOS** hoặc Chrome Android (E-07) | Mặc định | Web trên di động (không phải app). **Giữ lượt R-14 từ S1 tới S2a** (bước 1–2 → 3 của `[GNLK_056]`); `[GNLK_137]` (BR-7, BR-10) chạy **đầu S1 trước** `[GNLK_056]`; `[GNLK_162]` (perf) từ S3 |
| **BR-8** | Chrome profile `GNLK-NoStore` | **Chặn cookie / lưu dữ liệu trang** của `app-dev.gopany.site` | PRE-03: không cho lưu → chỉ gắn khi đăng ký ngay trong lần mở link; thông báo cookie (TK-04) |
| **BR-9** | Chrome profile `GNLK-Login` | **Đã đăng nhập EX-01** | AC-17 (mở link → vào thẳng app, Lượt mở không đổi) |
| **BR-10** | Edge mới nhất | Mặc định | ĐO & GHI (hỗ trợ trình duyệt) |
| **BR-11** | Trình duyệt trong app Zalo / Messenger (webview) (E-06) | — | Q-09 ĐO & GHI: người thật dùng webview có bị coi là máy tự động không |
| **BR-12** | Chrome profile `GNLK-Admin` | Đăng nhập `admin.gopany.test` | Dựng / đổi chiến dịch (nếu không dùng Dev) |
| **BR-13** | Chrome profile `GNLK-RefA` | **Đăng nhập R-01** cả Round | Xem Giới thiệu bạn bè của A; AC-36 |
| **BR-14** | Chrome profile `GNLK-RefB` | **Đăng nhập R-02** cả Round | Xem Giới thiệu bạn bè của B; AC-36 |
| **BR-15** *(bổ sung; hợp nhất BR-15 của P1 / P2 với BR-RX của P3)* | Chrome profile `GNLK-RefX` | Cho lưu dữ liệu; đăng nhập **lần lượt** người giới thiệu khác R-01 / R-02 (R-03…R-16, R-21…R-24), đăng xuất khi xong case; **chỉ dùng tuần tự** | Sao chép link + xem số của người giới thiệu khác (P1, P2, P3) |
| **BR-16** *(bổ sung)* | Chrome profile `GNLK-RefDN` | **Đăng nhập R-33** cả Round | Đồng nghiệp cùng workspace R-01: `[GNLK_117]`, `[GNLK_131]` |
| **BR-17** *(bổ sung)* | Chrome profile `GNLK-Ref32` | **Đăng nhập R-32** cả Round | Dữ liệu cũ / tài khoản gắn trước bản sửa: `[GNLK_128]`, `[GNLK_129]` |
| **H-08, H-09, H-10, H-11, H-12, H-14** *(bổ sung)* | 6 Chrome profile `GNLK-H08`, `GNLK-H09`, `GNLK-H10`, `GNLK-H11`, `GNLK-H12`, `GNLK-H14` | Cho lưu dữ liệu; **giữ lượt qua nhiều slot** cho R-08 / R-09 / R-10 / R-11 / R-12 / R-14; **chỉ [SẠCH] ở đầu case của chính nó**, không dùng cho case khác (một trình duyệt chỉ giữ một lượt mới nhất, `P004:331`; BR-1 / BR-5 / BR-6 / BR-3 đã giữ lượt S-PRE / qua đêm / AC-23) | `[GNLK_084]`, `[086]`, `[087]`, `[111]`, `[112]`, `[153]` |

**Cách đăng ký (4):** **SĐT + OTP** (NEW-S), **email + OTP** (NEW-E), **Đăng nhập bằng Google** (NEW-G), **Đăng nhập bằng Apple** (NEW-A; email ẩn). Mỗi nhóm "qua link / đi vòng" (AC-05, 06, 16) có **≥ 1 case cho từng phương thức** (SĐT, email, Google, Apple) khi E-08 đủ. "Tạo xong" = **bấm đăng ký + xác thực mã xong** (hoặc Google / Apple lần đầu xong).

### 3.7 GNLK-SEED-LOG

Mỗi lần dựng, QA ghi 1 dòng vào bảng **GNLK-SEED-LOG** (phần "Data lần chạy" của file test-run): `Mã (R-nn / CP-nn / NEW-* / BR-n) | tên thật (đúng §3.4–3.6) | mã giới thiệu (R) / ngày bật-tắt / KT (CP) | N | người tạo / giờ | độ lệch đồng hồ server ↔ máy QA | ghi chú`. **Mã giới thiệu không biết trước** — lấy ở màn Giới thiệu bạn bè (nút Sao chép / ô Mã) hoặc Dev (E-14); không lấy được → `Blocked (môi trường)`. Ghi thêm: T, `KT-A`, múi giờ server, IP máy QA (PII-3), định danh NEW-* đã dùng cho từng case.

### 3.8 Cách tính Expected (không chép ngày ví dụ của AC — GA-01)

Ký hiệu: **P** = người giới thiệu của lượt; **b** = trình duyệt; **LM** = Lượt mở link; **CD** = Chờ đăng ký; **ĐK** = Đã đăng ký (**QL** Qua link · **QS** Quay lại sau · **NM** Nhập mã). Đọc 3 số trước rồi cộng Δ.

1. **Hạn (QT-02):** `H = Tb + N × 24 giờ` (N lấy từ chiến dịch áp cho P **ngay lúc bấm**; **không** theo ngày kết thúc chiến dịch; **không** đổi khi chiến dịch đổi / kết thúc — KL-09). *Minh hoạ (không phải dữ liệu): Tb = 10/03 14:05, N = 7 → H = 17/03 14:05.* Đối chiếu với `hạn` đọc ở E-14, sai số ± 1 phút.
2. **Chiến dịch áp (QT-03):** thành viên đối tác → đối tác; không thì **mặc định đang chạy**; không có chiến dịch chạy → **chiến dịch cuối cùng người đó thuộc về** (chỉ lấy N + ghi vết); chưa từng thuộc → Q-13 ĐO & GHI. R-12 sau khi gỡ → mặc định (N = 30).
3. **Biến đổi số đếm theo sự kiện** (từng dòng là một Δ cần kiểm):

   | Sự kiện (b, P) | LM | CD | ĐK | Lượt bấm |
   | --- | --- | --- | --- | --- |
   | Bấm hợp lệ, b chưa có lượt Còn hạn, **N(P) ≥ 1** (TT-01) | P +1 | P +1 | — | mới: Còn hạn |
   | Bấm hợp lệ, **N(P) = 0** (GA-03) | P +1 | **không đổi** | — | mới (chỉ trong lần mở) |
   | Bấm lại cùng link của P (b đang giữ lượt Còn hạn của P) | +1 | không đổi | — | hạn tính lại từ lần bấm mới |
   | b đang giữ lượt P, bấm link hợp lệ của **Q** (B-2a1) | Q +1 | Q +1 (nếu N(Q) ≥ 1); **P −1** (nếu lượt cũ N(P) ≥ 1) | — | cũ → Bị thay thế |
   | Mở link **không ghi** (mã sai / người GT khóa, đã đăng nhập, máy tự động, đã có TK) — QT-07, 09, 17 | **không đổi** | không đổi | — | lượt đang giữ **giữ nguyên** |
   | **Tạo xong, đủ 3 điều kiện** (QT-06, TT-02) | — | P −1 (nếu N ≥ 1) | P +1; đúng một trong QL / QS +1 | Đã gắn |
   | Tạo xong, **thiếu điều kiện** (quá hạn; N = 0 không còn trong lần mở; P khóa) (NL-04) | — | P −1 (nếu N ≥ 1; có thể sau Job — GA-04) | **không đổi** | Hết hiệu lực |
   | Tạo xong bằng **mã tự nhập khác** mã lượt (B-5a, GA-07) | — | P −1 (nếu N ≥ 1) | **Q +1; NM +1** | cũ → Bị thay thế |
   | Tạo xong bằng **mã tự nhập, không có lượt** (B-6a, GA-07) | — | không đổi | Q +1; NM +1 (**không áp N**) | không có |
   | Tạo xong, tự nhập **đúng mã của lượt** (AC-12) | — | P −1 | P +1; **QS** (lần mở khác) hoặc QL (cùng lần mở) — **không NM** | Đã gắn |
   | Job: quá hạn / P khóa (HN-03, TT-03) | — | P −1 (N ≥ 1; **quan sát sau Job** — GA-04) | — | Hết hiệu lực |

   Lượt **N = 0 không đếm vào CD và không +/− khi chuyển trạng thái** (GA-03). **Tổng ĐK = QL + QS + NM + số TK gắn trước bản sửa** (QT-16; R-32).
4. **Nguồn đăng ký (QT-16):** **Qua link** = tạo xong trong **cùng lần mở từ link** (kể cả Google / Apple / lấy mã rồi quay về trang); **Quay lại sau** = tạo xong ở **lần mở khác** nhờ lượt còn hạn; **Nhập mã** = gắn theo mã khách tự nhập. QT-18 (không ghi được lượt, gắn theo mã trên link "như mã tự nhập"): nguồn **`Chờ Q-03`**.
5. **Quyền lợi (QT-15) — xét một lần lúc tạo xong:** **Có** ⇔ (1) chiến dịch **của lượt bấm** còn chạy (chưa tắt, chưa qua ngày KT) **và** (2) P vẫn thuộc chiến dịch đó. **Không** nếu chiến dịch của lượt đã tắt / hết hạn / P đã rời đối tác / chiến dịch tắt rồi thay bằng chiến dịch mới (lượt của chiến dịch cũ — kể cả khi P thuộc chiến dịch mới). Mã tự nhập: `Chờ Q-12` (vế quyền lợi). Quan sát: cờ ở E-12 + giảm giá giới thiệu ở trang chọn gói APP-002 (GA-06). **AC-03 vế "09:59 → có quyền lợi" giả định chiến dịch của lượt vẫn chạy** (GA-02): R-01 / CP-N7 không đổi giữa chừng.
6. **Nhãn hạn chiến dịch (QT-13, UI-01, GA-05):** chiến dịch đang chạy + có KT → "Đang diễn ra · Kết thúc dd/MM/yyyy" (ngày KT trong Admin, giờ VN; còn chạy **hết 23:59:59 ngày KT**); không KT → "Đang diễn ra · Không giới hạn"; đã tắt / hết hạn → "Đã kết thúc dd/MM/yyyy" với **ngày = ngày sớm hơn giữa ngày tắt và ngày KT**, 5 thẻ vẫn hiện, **không có Link / Mã chia sẻ** (LP2-2d). Ví dụ Expected: R-15 → "… Kết thúc ‹KT-A›"; R-08 → "Đã kết thúc ‹T−1›"; R-10 → "Đã kết thúc ‹T−3›"; R-11 sau S2a → "Đã kết thúc ‹T−1›". Ca "ngày KT đúng hôm nay" → ĐO & GHI (Q-05).
7. **Số liệu mới mỗi lần mở màn (GA-10):** Expected sau khi **tải lại / mở lại** Giới thiệu bạn bè; không kiểm real-time / push.
8. **Banner & ô mã (GA-14, QT-08, 10C):** lần mở từ link → banner "‹Tên hiển thị R-nn› mời bạn dùng Gopany ERP · ‹Công ty R-nn› · Mã ‹mã›"; ô Mã giới thiệu = mã đó, **khóa, dấu tích xanh, ghi chú "Tự điền từ link giới thiệu"**, không sửa được; lần mở khác / mã sai / khóa / hết hạn → **không banner, ô trống, gõ được**. **Vế "xoá được" → `Chờ Q-01`**.
9. **Tooltip (UI-04…06) đúng 100% câu 10D:** Lượt mở link "Số lần link được mở, tính cả mở lại." · Chờ đăng ký "Số trình duyệt đã mở link, còn trong thời gian ghi nhận và chưa đăng ký. Số ước tính theo trình duyệt." · Đã đăng ký "Qua link: đăng ký ngay khi mở link. Quay lại sau: mở link rồi tự quay lại đăng ký. Nhập mã: tự nhập mã giới thiệu."; thẻ **Chờ đăng ký đứng ngay sau Lượt mở link**; thứ tự 5 thẻ: Lượt mở link · Chờ đăng ký · Đã đăng ký · Hợp lệ · Lượt reset còn lại.
10. **Lỗi tải (NL-11):** thay hàng 5 thẻ bằng "Không tải được số liệu giới thiệu. Vui lòng bấm Thử lại." + nút **Thử lại** → bấm lại hiện số liệu; theo ảnh GT-05, Link / Mã chia sẻ và thẻ chiến dịch **vẫn hiện** (thông tin thêm của ảnh).
11. **Chuỗi văn bản (VN):** so chữ đúng có dấu theo spec; ví dụ minh hoạ trong ảnh (Trần Thu Linh, LINH24, 31/01/2027, "Qua link 3 · Quay lại sau 2 · Nhập mã 1") **chỉ là ví dụ**, Expected dùng seed §3.4–3.5. Ảnh GT-04 (khung xương) **ĐO & GHI**, không khẳng định "xám nhấp nháy" (M-14).

### 3.9 Khuôn đối chứng cho case "không ghi / không cộng / không gắn / không báo" (HB-080)

Mọi case có Expected **phủ định** phải có **đối chứng dương trong cùng điều kiện** (cùng người giới thiệu hoặc bản sao cùng loại chiến dịch, cùng cửa sổ thời gian, trình duyệt [SẠCH]) chứng minh cơ chế **đang chạy**; **không có đối chứng dương → kết quả `NA`** (không chấm Pass), ghi lý do vào Actual. Đối chứng đặt **trước hoặc sau** bước âm trong cùng case (ghi rõ thứ tự), đo Δ trước / sau.

| Khuôn | Áp cho | Đối chứng dương phải có |
| --- | --- | --- |
| **[ĐC-GHI]** | Không ghi lượt bấm / không cộng LM, CD: mã sai, người GT khóa (AC-13, 14, NL-01), đã đăng nhập (AC-17, B-1a), máy tự động (AC-20, NL-12, KL-10), đã có tài khoản mở link (QT-09), link không ghi (QT-07, 17) | Cùng người giới thiệu (hoặc bản sao cùng chiến dịch, **không** khóa), mở link **hợp lệ** bằng **trình duyệt [SẠCH] khác** (BR-2 / BR-3) ngay sau → **LM +1, CD +1** (N ≥ 1) — chứng minh bộ đếm đang sống. Với máy tự động: người thật mở **cùng link** sau đó → +1 |
| **[ĐC-GẮN]** | Không gắn: quá hạn, N = 0 đã đóng trang, khóa, đã có TK, Hết hiệu lực (AC-03 vế +1 phút, AC-04, AC-15 vế 2, AC-18, AC-19, NL-04, NL-05) | Một tài khoản mới (định danh NEW-* khác) **tạo xong trong hạn** với cùng cấu hình (cùng loại chiến dịch / N, trình duyệt khác) → **được gắn, ĐK +1** — chứng minh luồng gắn đang chạy |
| **[ĐC-BÁO]** | Không toast / không báo lỗi / không câu báo (QT-14, AC-21, AC-27, KL-08, UI-07, UI-08); **không thông báo đẩy** (TP-01) | Chứng minh có **sự kiện thật** xảy ra (E-14: không gắn / Hết hiệu lực / Đã gắn) **và** kênh báo đang sống: màn lỗi hiện có của ô mã (nhập mã sai tự gõ → báo "như hiện có") hoặc chuông thông báo của người giới thiệu nhận 1 thông báo hệ thống bất kỳ trong cùng phiên (Dev bắn thử). Thiếu → NA |
| **[ĐC-QUYỀN-LỢI]** | Không quyền lợi / không giảm giá (AC-23…26, QT-15, B-7a) | Tài khoản **cùng điều kiện nhưng chiến dịch còn chạy** (R-01) → **có quyền lợi** (E-12) trong cùng cửa sổ — chứng minh kênh đọc cờ đang sống |
| **[ĐC-PII]** | Không lộ tên / SĐT / IP / trình duyệt (AC-37, KL-11), A không thấy số của B (AC-36) | **Chuỗi đối chứng dương:** tên hiển thị / mã của **chính A** tìm thấy đúng trên màn và trong Network / DOM của A → công cụ tìm hoạt động; B cùng lúc có số khác |
| **[ĐC-JOB]** | Chờ đăng ký không đổi "trước khi Job chạy" (GA-04); Hết hiệu lực chỉ sau Job | Một lượt quá hạn **đã bị Job chuyển** (log E-02 hoặc E-14 = Hết hiệu lực) trong cùng cửa sổ |

### 3.10 Thứ tự chạy + dọn dẹp

S-PRE (nếu có) → **S0 (T−4 sáng) → S0a → S0b → S0c → S0d → S0e → S0f → S0g** (T−4 chiều → T−1 chiều) → **S1 (T 09:00–12:00)** → **S2a → S2b** → S3 (sau S2b, T 21:00–22:30) → S4 (sau S3, T 22:30) → S5 → S6 → **Cuối Round / Round riêng** (`[GNLK_130]`, E-16 quay lại bản cũ, không song song case dùng R-01). Lịch chi tiết từng case (120 case ở S0a…S0g, S1 rút gọn chỉ `[GNLK_137]` + bước S1 của 6 case, 14 case S2a, 9 case S2b, 8 case S3, case trải nhiều slot S1→S2a, S1→S2a→S3, S2a→S3, S2b–S3, S4→S5, S4→S6; phương án dự phòng S3 sáng T+1 kéo Round thêm 1 ngày — §3.3) và 9 xung đột lịch đã xử lý (gồm 2 xung đột phát hiện khi tách S1): `wiki/qa/test-cases/APP-004.md` mục "Thứ tự chạy hợp nhất". **Nhóm "mặc định N = 30" (R-03, AC-08, S-PRE) phải chạy trước S6** (S6 thay mặc định, sau đó mặc định = N = 7). Case đổi trạng thái chiến dịch / khóa **tự dựng + tự khôi phục** (CP-OFF-*, CP-EXP-*, CP-N7G dùng một lần; không dựng lại → thêm bản `_b` nếu cần chạy lại). **Teardown cuối Round:** Dev reset tài khoản NEW-* + lượt bấm (E-08); mở khóa R-13 / R-14; khôi phục mặc định N = 30 (E-15); chiến dịch GNLK_* giữ nguyên (đã chạy) hoặc tắt. Không để lượt bấm / tài khoản GNLK làm lệch số liệu người dùng khác.

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

(không có FEAT → không có `deps.qa`)
- APP-004 đã deploy lên `app-dev.gopany.site`, **cùng bản với ADM-010** (TK-01 `P004:540`); trang đăng ký + Giới thiệu bạn bè có phần mới (thẻ Chờ đăng ký, dòng nguồn, nhãn hạn); thông báo cookie hiện có hoạt động.
- **E-01…E-15 đã xác nhận** hoặc đã biết case nào Blocked (§3.2): ★ **E-01, E-02, E-03, E-04, E-12 bắt buộc xác nhận trước Round**; thiếu E-01 / E-03 / E-04 → phần lớn P2 / P3 `Blocked (môi trường)`; thiếu E-12 → AC-03 vế quyền lợi, AC-22…27 Blocked; thiếu E-10 → AC-38. **Security không được bỏ** (hard gate).
- Seed §3.4 + §3.5 + §3.6 dựng đúng (S0, **T−4 sáng**), **GNLK-SEED-LOG** đã ghi; **Dev có lịch trực** T−4…T−1 08:00–17:00, T 09:00–12:00 + 13:00–22:30, T+1 08:30–11:30 (§3.3; **Hồng đã chấp nhận lịch này 24/12**, Dev cần cam kết đúng giờ; phương án dự phòng S3 T+1 07:00 chỉ dùng khi Dev xác nhận); đồng hồ server ↔ máy QA lệch đã biết.
- Test-DESIGN (plan / case) shift-left, **không chờ** các điều kiện trên.

### 4.2 Exit (sign-off)

- AC coverage = **100%** trên **38 AC (AC-01…AC-38)**: mỗi AC ≥ 1 case; mỗi QT-01…18 (trừ QT-10 — con trỏ ADM-010, phủ gián tiếp), NL-01…05 / 11 / 12, TT-01…04, UI-01…10C, PQ-01…03, KL-01…11, TP-01 có ≥ 1 case (QT / NL / bảng không AC riêng → nhóm A). Case `Chờ Q-nn` **KHÔNG tính phủ**; AC chỉ có case Chờ Q **không tính vào phần thiếu** khi chấm design (SCORING HB-064). **AC-22…27 phụ thuộc APP-002 / E-12** — có case thiết kế; thực thi Blocked nếu chưa build, **ghi là phần chưa chạy ở sign-off**.
- Blocking severity pass = **100%**; open critical defects = **0**.
- **Mọi case security (§5.3) pass; bất kỳ rò rỉ số liệu của người giới thiệu khác (AC-36), lộ tên / SĐT / IP / trình duyệt người chưa đăng ký (AC-37), hoặc chấp nhận yêu cầu gắn cho tài khoản đã có (AC-38) = Blocker, chặn sign-off.** **Gắn sai / thiếu / dư** (gắn khi quá hạn, gắn cho tài khoản đã có, quyền lợi sai) = defect data-integrity mức cao (hard gate).
- Evidence đầy đủ cho mọi case pass (ảnh trước / sau màn Giới thiệu bạn bè; **quay màn hình có đồng hồ** cho case biên phút và qua đêm; ảnh đọc bản ghi E-14 / cờ E-12; ảnh Network / DOM đã che).
- **Case phủ định có đối chứng dương (§3.9); thiếu → `NA`, không Pass.**
- `Blocked (môi trường)` liệt kê riêng, ghi tên E-xx thiếu; case Blocked **không** coi là pass. Phần ⏳ Dev (Q-08 Safari / 180 ngày thật, Q-09 máy tự động, Q-10 tốc độ, Q-15 lượt cũ) ghi ĐO & GHI / Blocked, **không chặn sign-off nếu còn ghi rõ**.
- Charter exploratory đã chạy; 4 case a11y đã chạy (ghi kết quả; bug → defect).
- Q chặn cục bộ (Q-01, Q-03, Q-12, Q-16 + Q-15 hẹp) còn mở → case Chờ, ghi vào báo cáo sign-off là phần chưa phủ.
- *(Repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

## 5. Rủi ro / lane

### 5.1 Lane

- **Lane:** **high-risk** — 6 flag (`data-integrity`, `security-test`, `regression-scope`, `cross-service-e2e`, `multi-tenant-isolation`, `flaky-risk`); Hồng xác nhận 24/12/2026.
- **Hard gate chạm (3):** **`security-test`** (AC-36/37/38, trang công khai, enumeration mã); **`cross-service-e2e`** (Admin → App → IdP Google / Apple + OTP → Job → APP-002); **`data-integrity`** (gắn **một lần** lúc tạo xong, **không có đường sửa** trong phạm vi `P004:311,313,489`; cờ quyền lợi quyết định tiền hoa hồng / thưởng / giảm giá; tài khoản nhiều nhất một người giới thiệu → case "đăng ký lần hai / gắn lần hai không đổi" + tổng ĐK = Σ nguồn + TK trước bản sửa).
- **Flag khác:** `multi-tenant-isolation` chỉ flag (cô lập theo người giới thiệu, §3.1); `regression-scope` (hook vào đăng ký / đăng nhập / nhập mã hiện có); `flaky-risk` (hạn N × 24 giờ, biên phút, N tới 180 ngày, Job, "Chờ đăng ký" ước tính theo trình duyệt, nhiều trình duyệt) — dựng bằng E-01 / E-02, case biên theo khuôn [BIÊN].

### 5.2 Điểm rủi ro chính

1. **Hook là sống còn:** gần như mọi case biên / quá hạn / Job / quyền lợi cần E-01, E-02, E-12, và **mọi N cần chiến dịch riêng** (E-03, E-04). Chốt ★ E-01…E-04, E-12 với Dev trước Round (HB-081).
2. **Q-02 ↔ GA-03 (thống nhất theo brief §6 mục 2):** GA-03 đã **duyệt** → mọi case N = 0 / Chờ đăng ký của lượt N = 0 **khẳng định theo GA-03, Trace có `GA-03`, KHÔNG `Chờ Q-02`** (Chờ không đếm, không +/− ở Đã gắn / Hết hiệu lực / Bị thay thế). Q-02 **vẫn gửi BA**; nếu BA trả lời khác GA-03 thì sửa các case N = 0 (P2 cụm N = 0, P3 R-24).
3. **Q-12 ↔ GA-07 (thống nhất theo brief §6 mục 2):** GA-07 đã **duyệt** → tài khoản **Nhập mã**: nguồn Nhập mã, ĐK +1, **không áp N**, không chuyển trạng thái lượt (chỉ lượt đang giữ → Bị thay thế nếu khác mã) **khẳng định, Trace `GA-07`, không Chờ**. **Q-12 chỉ còn chặn phần hẹp:** (a) **quyền lợi** của tài khoản Nhập mã ("theo cơ chế nhập mã hiện có" — khi chiến dịch của người nhập mã tắt / hết hạn / người đó rời); (b) mã tự nhập **có kiểm** "mã còn đúng + người giới thiệu không khóa" như QT-06 hay không → các case vế này **`Chờ Q-12`**, Note "KHÔNG tính phủ" (dự kiến 3 case: P2 ×1, P3 ×2). Q-12 vẫn gửi BA.
4. **Q-01 (ô mã tự điền "xoá được" hay "không xoá"):** khẳng định phần không mâu thuẫn — khóa, dấu tích xanh, ghi chú, **không sửa được**; **vế xoá `Chờ Q-01`** (~3 case P1).
5. **Q-03 (QT-18 / NL-02 không ghi được lượt bấm):** khẳng định "vẫn mở trang có banner + ô mã", "rời trang không nhớ", nhật ký lỗi hệ thống; **nguồn / quyền lợi / lượt cũ / Lượt mở `Chờ Q-03`** (~3 case P1); dựng lỗi cần E-09.
6. **Q-16 (N = 0: F5, tab mới cùng URL, Back, đổi tab Email ↔ SĐT có tính là "đóng trang" không):** khẳng định 2 ca rõ (đăng ký ngay = gắn; đóng trang rồi mở lại = không); F5 / tab mới / Back / đổi tab **`Chờ Q-16`** (~3 case P2).
7. **Quyền lợi quan sát (GA-06):** APP-002 chưa build → cờ quyền lợi qua E-12; thiếu → `Blocked (môi trường)`, **không Chờ Q**. Q-18 (chiến dịch tắt **sau** khi đã gắn có quyền lợi, mua gói lần đầu còn giảm không) **ĐO & GHI nhóm B**, không khẳng định (chéo APP-002).
8. **Chờ đăng ký "ước tính theo trình duyệt" (QT-12) + Job (GA-04):** Expected **sau khi Dev kích Job**, không assert tức thì ở biên; xoá dữ liệu / đóng ẩn danh vẫn đếm tới hết hạn (QT-12 vế không AC → nhóm A).
9. **Safari / 180 ngày / nhận biết máy tự động / tốc độ (⏳ CH-APP-044/045/046):** viết theo chữ đặc tả; phần phụ thuộc dev → nhóm B ĐO & GHI hoặc Blocked (E-06, E-07), **không chặn toàn cục**.
10. **Nhiễu đếm số liệu:** R-01 / R-02 / R-03 dùng nhiều case → **luôn Δ**; số tuyệt đối chỉ ở R-21…R-24 (§3.4).
11. **Thứ tự kiểm 1a → 2e → 2c (ảnh 03):** chữ đặc tả không nói thứ tự; ca giao nhau (máy tự động + mã sai) ĐO & GHI (M-16).
12. **Round dài thêm 3 ngày (review N-1, 24/12) — đã được Hồng chấp nhận 24/12 (lịch T−4 → T+1, 1 tester, giờ Dev trực như §3.3):** 1 tester không chạy nổi 122 case trong S1 3 giờ → tách S0a…S0g; Round thực thi **T−4 sáng → T+1** (phương án dự phòng S3 sáng T+1: tới T+2), S-PRE T−8 tuỳ chọn. Rủi ro: **Dev phải có lịch trực** nhiều ngày (T−4…T−1 08:00–17:00; T 09:00–12:00 + 13:00–22:30; T+1 08:30–11:30); buổi trượt quá 4 giờ phải chuyển case sang buổi kế; seed dựng sớm hơn (S0 T−4) nên R-13 khóa, CP-OFF-A / CP-EXP-A, mặc định N = 30 phải đúng mốc tới tận T+1; ước thời lượng chỉ là ước, tester ghi giờ thực vào SEED-LOG. Thêm tester thứ hai chỉ khi chia lại R-nn đọc Δ để không chạy song song cùng người giới thiệu.
13. **Tiêu hao seed:** CP-OFF-*, CP-EXP-*, CP-N7G, mặc định N = 30 dùng một lần (§3.10); NEW-* dùng 1 lần — **cần 100 dùng + S091 dự phòng / 12 / 6 / 3 (S / E / G / A), dải S001…S101** theo file case gộp (§3.4; TP v1 chỉ 60 SĐT) — thiếu → thêm định danh, ghi SEED-LOG.

### 5.3 Security — phạm vi (mô tả bằng lời, không payload)

| # | Ý kiểm | Căn cứ | Part |
| --- | --- | --- | --- |
| SEC-1 | A (BR-13) chỉ thấy số của A; B (BR-14) số khác; **không có cách** (thử đổi định danh trên đường dẫn, mở màn của người khác, chuyển tài khoản không đăng xuất) xem số của B | AC-36, PQ-03, KL-11 | P4 |
| SEC-2 | Giới thiệu bạn bè **không lộ tên / SĐT / IP / trình duyệt** của người chưa đăng ký (mốc PII-1…4) ở UI **và** Network / DOM; chỉ số đếm — đối chứng [ĐC-PII] | AC-37, KL-11, GA-12 | P4 |
| SEC-3 | **Gửi thẳng yêu cầu gắn** người giới thiệu cho tài khoản đã có / tài khoản khác bị **từ chối**, tài khoản không đổi, có dòng nhật ký (E-10) | AC-38, PQ-02, KL-07, GA-11 | P4 |
| SEC-4 | Chưa đăng nhập vào Giới thiệu bạn bè → về trang đăng nhập; trang đăng ký công khai không cần quyền; đã đăng nhập mở link → vào thẳng app, không ghi | PQ-01, PQ-03, AC-17 | P1 / P4 |
| SEC-5 | Gắn **một lần, không sửa**: tài khoản đã gắn đăng ký / gắn lại không đổi người giới thiệu (data-integrity) | QT-06, QT-09, `P004:311` | P2 / P4 |
| SEC-6 | **Dò mã (enumeration):** mã sai ↔ mã của người bị khóa cho **cùng** phản hồi (không banner, ô trống, không báo lỗi) → không suy ra mã nào tồn tại / bị khóa — nhóm B | QT-07, NL-01, KL-04 | P4 |
| SEC-7 | Tên hiển thị / công ty có ký tự lạ (R-17, mô tả bằng lời) **không phá banner, không thực thi** nội dung — ĐO & GHI nhóm B | Q-17, GA-14 | P4 |
| SEC-8 | Banner chỉ lộ tên + công ty + mã của **người giới thiệu** (không lộ SĐT / email của họ); ĐO & GHI (10H chỉ cấm người **chưa đăng ký**) | Q-17 | P1 (B) |

## 6. Liên kết

- Intake: `wiki/qa/intake/INTAKE-APP-004.md`
- Test cases (gộp): `wiki/qa/test-cases/APP-004.md` · part: `wiki/qa/test-cases/_parts-APP-004/APP-004-P1.md` … `-P4.md` · bảng đổi ID part → gộp: `wiki/qa/test-cases/_parts-APP-004/ID-MAP.md`
- Test runs: `wiki/qa/test-runs/APP-004_*.md` (GNLK-SEED-LOG nằm ở "Data lần chạy")
- Review: `wiki/qa/reviews/REVIEW-APP-004.md`
- Nguồn: `tailieu/outline-2026-12-24/[APP-004] Ghi nhận link giới thiệu.md` · ảnh `tailieu/outline-2026-12-24/anh/APP004-01…14-dong*.png` · tham chiếu `[ADM-010] Thời gian ghi nhận link.md`, `[APP-002] Thanh toán lần đầu.md` (chỉ đọc)
- Feature liên quan: **không sửa** — `wiki/qa/features/APP-002/` (đang S4b trên v1.6; báo chéo Q-18), ADM-010 (chưa có case)
- Brief / ghi chú điều phối: `wiki/qa/features/OUTLINE-2412/_brief-orchestrator.md`, `_notes.md`
- FEAT: không có (không tick §4.4)

## 7. Chia part cho writer (kế hoạch Phase 2) và kết quả thực sau gộp

**Chia 4 part** (trần ~58/part), bám INTAKE §9 (≈ 190). Mỗi part **tự khai seed + tự dựng / tự khôi phục**; sau Phase 3 orchestrator đã gộp + đổi ID chính liên tục `[GNLK_001]…[GNLK_169]` và lập `wiki/qa/test-cases/_parts-APP-004/ID-MAP.md`. **Từ đây mọi tham chiếu case dùng ID gộp**; cột "Dải ID part" ở §7.2 chỉ là kế hoạch ban đầu (Phase 3 thực dùng ID part 001–048 / 101–147 / 201–239 / 301–335).

### 7.1 Kết quả thực so với ước (file case gộp `wiki/qa/test-cases/APP-004.md`, 24/12)

| Part | Chủ đề | Dải ID gộp A / B | Ước A / B (tổng) | **Thực A / B (tổng)** | Chờ Q (thực, ID gộp) |
| --- | --- | --- | ---: | ---: | --- |
| P1 | Ghi lượt bấm + nhớ trình duyệt + trang đăng ký | `[001]`–`[040]` / `[136]`–`[143]` | 49 / 9 (58) | **40 / 8 (48)** | 6: Q-01 `[038]`–`[040]` · Q-03 `[024]`–`[026]` |
| P2 | Gắn + nguồn + thay thế + Nhập mã + N = 0 + biên hạn | `[041]`–`[080]` / `[144]`–`[150]` | 40 / 14 (54) | **40 / 7 (47)** | 4: Q-16 `[072]`–`[074]` · Q-12 `[065]` |
| P3 | Quyền lợi + Giới thiệu bạn bè + Job | `[081]`–`[112]` / `[151]`–`[157]` | 38 / 14 (52) | **32 / 7 (39)** | 2: Q-12 `[090]`, `[091]` |
| P4 | Bảo mật + dữ liệu cũ / triển khai + hiệu năng + a11y + exploratory + regression | `[113]`–`[134]` / `[135]`, `[158]`–`[169]` | 18 / 12 (30) | **22 / 13 (35)** | 1: Q-15 `[129]` |
| **Tổng** | | A `[001]`–`[134]` / B `[135]`, `[136]`–`[169]` (liền `[135]`–`[169]`) | **145 / 49 (194)** | **134 / 35 (169)** | **13** (Q-01 ×3, Q-03 ×3, Q-12 ×3, Q-15 ×1, Q-16 ×3) — khớp ước |

**Lệch đã ghi (lý do):**
1. **169 thấp hơn ước 194 (−25; A −11, B −14):** writer **không độn** case (mỗi case một lý do, brief OUTLINE-1712 §8 và §7.3 lưu ý 10) và **gộp cặp biên −1 / +1 phút** thành một case khi cùng người giới thiệu / cùng cấu hình thay vì hai case; nhóm B giảm mạnh vì phần lớn vế đã khẳng định theo chữ đặc tả + GA nên lên nhóm A, chỉ còn phần phụ thuộc Q / chỉ đo được ở B (B = 35/169 ≈ 21% so với ước 25%; B tăng 1 do `[GNLK_135]` chuyển từ A sang B theo quyết định Hồng 24/12).
2. **P4 A tăng (22 so với 18):** nhóm A bảo mật / triển khai nhiều vế khẳng định theo chữ hơn ước (nhóm B P4 là 13 = a11y 4, perf 2, exploratory, regression, SEC-6 / SEC-7, Q-26, `[GNLK_135]` TK-01).
3. **Dải B nối liền A** (không còn B từ 061 / 161 / 261 / 341 như kế hoạch) — kết quả của việc gộp + đổi ID liên tục.
4. **TP §7 P3 xếp "LP2-1 khung xương ĐO & GHI"** → writer viết nhóm A `[GNLK_107]` (chỉ khẳng định chữ đặc tả + ảnh GT-04). **Regression** thực tế A ×1 `[GNLK_134]` + B ×1 `[GNLK_169]` (TP v1: B ×2).
5. **Phủ mã:** 118 đã phủ + 7 phủ một phần / 127 mã (trừ QT-10); **chưa phủ nhóm A: HN-01, TK-01.** HN-01 chỉ có perf-smoke B `[GNLK_162]`, `[163]` (ĐO & GHI, Q-10 ⏳). **TK-01 mất phủ nhóm A** vì case cũ `[127]` (khẳng định TK-01) đã chuyển sang nhóm B thành `[GNLK_135]` theo quyết định Hồng 24/12 (review m-6) — nay chỉ có B `[GNLK_135]`. QT-06 vế (2) "mã vẫn đúng" **phủ một phần** (Q-24 chưa dựng được). **8 case A có ❓ Cần chốt nhưng không Chờ** (viết theo TP / GA, tính phủ): `[011]`, `[012]`, `[085]`, `[089]`, `[094]`, `[095]`, `[097]`, `[112]` — do **Q-25** (§8).
6. **Seed / lịch phát sinh khi gộp** đã đồng bộ vào TP: §3.1, §3.2 (E-16, E-14 mở rộng, số case thực), §3.3 (S0 / S0a…S0g / S1 rút gọn / S4 / S5 / S6), §3.4 (R-14_b / _c, R-33, kho NEW-S 100 dùng + S091 dự phòng, S2a / S2b, S3 / S4 sau S2b), §3.6 (BR-15…17, H-nn).

### 7.2 Kế hoạch ban đầu (Phase 2, giữ để đối chiếu)

**Nhóm A dồn đầu dải, nhóm B dồn cuối dải** (kế hoạch: P1 B từ 061; P2 B từ 161; P3 B từ 261; P4 B từ 341).

| Part | File part | Dải ID part | Chủ đề | Mã truy vết **phải phủ** | Ước A / B (tổng) | Chờ Q | Hook (ước số case) |
| --- | --- | --- | --- | --- | ---: | --- | --- |
| **P1** | `…/_parts-APP-004/APP-004-P1.md` | **001–080** | **Ghi lượt bấm + nhớ trình duyệt + trang đăng ký** (ô mã, banner, link không hợp lệ, máy tự động, đã đăng nhập, không ghi được lượt, chiến dịch áp) | QT-01, 02 (hạn), 03, 04, 07, 08 (ô mã), 09 (đăng nhập), 11, 17, 18 · NL-01, 02, 03, 12 · AC-01, 02, 07, 08, 13, 14, 17, 20, 25 (vế ghi) · B-1, 1a, 2, 2b, 2c, 2d, 2e, 3, 4, 5, 5b · TT-01 · UI-10C · KL-03, 04, 05, 06, 10 · HN-02 · PRE-01…04, POST-01 · QH-03 · GA-01, 08, 09, 14 · Q-01, 03, 08, 09, 17 | **49 / 9 (58)** | **6**: Q-01 ×3 (vế xoá), Q-03 ×3 | ≈ 32: E-04, E-03, E-05, E-06, E-07, E-09, E-14 |
| **P2** | `…-P2.md` | **101–180** | **Gắn + nguồn + thay thế + Nhập mã + N = 0 + biên hạn + đã có TK** | QT-04 (N = 0), 05, 06, 08 (Nhập mã), 09 (đã có TK), 14, 16 · NL-04, 05 · AC-03 (vế gắn / nguồn), 04, 05, 06, 09, 10, 11, 12, 15, 16, 18, 19, 21 · B-6, 7, 8, 2a1, 3a, 5a, 6a, 6b, 7b · TT-01, 02, 03 (phía gắn), 04 · UI-07, 08 · KL-01, 07, 08 · QH-04 · POST-02 · GA-01, 03, 07 · Q-02 (→ GA-03), 12 (hẹp), 16, 07 | **40 / 14 (54)** | **4**: Q-16 ×3, Q-12 ×1 | ≈ 40: E-01, E-03, E-05, E-08, E-14 |
| **P3** | `…-P3.md` | **201–280** | **Quyền lợi + Giới thiệu bạn bè** (số liệu, hạn chiến dịch, 5 thẻ / tooltip / UI, lỗi Thử lại) **+ Job / Chờ đăng ký** | QT-11 (số liệu), 12, 13, 15 · NL-11 · AC-03 (vế quyền lợi), 22…35, AC-25 (vế gắn / không quyền lợi) · B-7a, LP2-1, 2, 3, 2a, 2b, 2c, 2d · UI-01…06, 09 · TT-03 (Job) · HN-03 · KL-02, 09 · QH-01, 02, 05 · POST-03 · GA-02, 04, 05, 06, 10 · Q-04, 05, 06, 07, 12 (quyền lợi), 13, 18 | **38 / 14 (52)** | **2**: Q-12 ×2 | ≈ 44: E-01, E-02, E-04, E-11, E-12, E-13, E-14 |
| **P4** | `…-P4.md` | **301–360** | **Phạm vi dữ liệu / bảo mật + dữ liệu cũ / triển khai + hiệu năng + a11y (≤ 4) + exploratory + regression** | AC-36, 37, 38 · PQ-01, 02, 03 · KL-11 · TP-01 · HN-01 · TK-01…05 · security SEC-1…8 · regression (đăng ký / đăng nhập / nhập mã / Giới thiệu bạn bè phần cũ) · exploratory · perf-smoke · a11y · GA-11, 12, 13 · Q-10, 14, 15 | **18 / 12 (30)** | **1**: Q-15 ×1 (lượt bấm cũ) | ≈ 16: E-10, E-13, E-07, E-14 |
| | | | **Tổng ước** | | **145 / 49 (194)** | **13** | **≈ 130 (≈ 67%)** |

**Cụm gợi ý trong từng part (để writer chia case; số là ước, không độn):**

- **P1 (58):** ghi lượt + banner + Lượt mở +1 (AC-01, QT-01, 11 không lọc trùng, PRE/POST) 8 · hạn N × 24h theo chiến dịch lúc bấm, không theo ngày KT (QT-02: N = 7 / 30 / 90 / 180; AC-07, 08) 8 · chiến dịch áp + tắt / hết hạn vẫn ghi (QT-03, B-2b, AC-25 vế ghi, R-08 / 10 / 16) 7 · link không hợp lệ + [ĐC-GHI] (AC-13, 14, NL-01, KL-04) 6 · đã đăng nhập (AC-17, B-1a) 2 · máy tự động (AC-20, NL-12, KL-10; BR-11 ĐO & GHI) 4 · không ghi được lượt (QT-18, NL-02; **Chờ Q-03 ×3**) 4 · nhớ trình duyệt (QT-04: đóng / mở, tắt máy qua đêm, ẩn danh, xoá dữ liệu, chặn lưu, Safari / Firefox / Edge, 180 ngày — HN-02, QH-03) 11 · ô mã + trang đăng ký DK-01…04 (QT-08, UI-10C, KL-05, KL-06; **Chờ Q-01 ×3**) 8.
- **P2 (54):** Qua link kể cả Google / Apple / OTP (AC-05, 06; 4 phương thức) 7 · Quay lại sau + biên [BIÊN] (AC-03 vế gắn, AC-04) 8 · quá hạn / Hết hiệu lực / khóa (AC-19, NL-04, TT-03) 6 · thay thế (AC-09, 10, 11, 12; B-2a1; "gõ mã B rồi bỏ" M-11) 8 · Nhập mã (GA-07; **Chờ Q-12 ×1**) 7 · N = 0 (AC-15, 16; GA-03; **Chờ Q-16 ×3**) 9 · đã có tài khoản (AC-18, NL-05, QT-09: SĐT / email / Google / Apple) 5 · không toast / không báo (AC-21, QT-14, KL-08, UI-07, 08, [ĐC-BÁO]) 4.
- **P3 (52):** quyền lợi (AC-22…27, QT-15, B-7a, KL-02; [ĐC-QUYỀN-LỢI]; **Chờ Q-12 ×2**; Q-18 B) 14 · nhãn hạn chiến dịch (AC-28…30, QT-13, UI-01) 7 · đếm số liệu (AC-31, 32, 33; QT-11, 12, 16; R-21 / 22 / 24) 10 · 5 thẻ + tooltip + dòng nguồn (AC-34, UI-02…06) 7 · lỗi tải Thử lại (AC-35, NL-11, UI-09, E-11) 4 · Job / Chờ sau Job (HN-03, TT-03, QH-02, [ĐC-JOB]) 6 · Luồng phụ 02 (khung xương ĐO & GHI, lấy mới mỗi lần, R-16 Q-13, R-23 → 0) 4.
- **P4 (30):** bảo mật AC-36 / 37 / 38 + SEC-4…8 11 · PQ + TP-01 (không thông báo đẩy, [ĐC-BÁO]) 3 · dữ liệu cũ / triển khai TK-01…05 (R-30…32; **Chờ Q-15 ×1**) 6 · perf-smoke HN-01 2 · **a11y 4** · exploratory 2 · regression 2.

**Lưu ý khi giao writer (kèm bài học brief OUTLINE-1712 §8 và HB-079…081):**

1. **Trace:** dùng đúng mã intake (`QT-nn`, `NL-nn`, `AC-nn`, `B-xx`, `TT-nn`, `UI-nn`, `PQ-nn`, `KL-nn`, `TP-01`, `HN-nn`, `TK-nn`, `POST/PRE/QH`), thêm `GA-nn` sau QT / AC; trích nguồn `P004:<dòng>`. **Case nhắc `GA-nn` ở Expected / Note → Trace phải có GA đó.** AC chia 2 part (AC-03, AC-25): mỗi part ghi vế mình phủ.
2. **Expected tính được từ seed:** dùng §3.8 (hạn, Δ số đếm, nguồn, quyền lợi, nhãn hạn, banner) + tên R-nn / CP / BR-n / NEW-* trong §3.4–3.6; **không** chép ngày ví dụ của AC; không "đúng format" chung chung; ảnh DK / GT chỉ là ví dụ (GA-14).
3. **Quy tắc có trong QT / bảng mà không có AC riêng → nhóm A**, Expected khẳng định đúng chữ tài liệu, Trace ghi QT. Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được; **vế đã khẳng định không nằm ở ĐO & GHI.**
4. **Chờ theo vế, không hàng loạt:** chỉ Q-01 (vế xoá), Q-03, Q-12 (vế quyền lợi / mã tự nhập kiểm), Q-16, Q-15 (lượt cũ). **Q-02 → GA-03 (không Chờ), Q-12 phần nguồn / N → GA-07 (không Chờ).** Case Chờ ghi `Chờ Q-nn`, Note "KHÔNG tính phủ".
5. **Case Blocked môi trường:** viết đủ bước / dữ liệu; "Chặn thực thi: E-xx (thiếu → Blocked môi trường)" ở Precondition + Note; không bịa Expected thay thế.
6. **Mỗi case ghi rõ:** người giới thiệu R-nn (tên + mã theo SEED-LOG), chiến dịch CP + N, trình duyệt BR-n [SẠCH], định danh NEW-* hoặc EX-*, slot (S-PRE…S6), mốc thời gian (`Tb`, `H`), **số trước → Δ → số sau**; **tự dựng + tự khôi phục**.
7. **Khuôn đối chứng §3.9 bắt buộc** cho mọi Expected phủ định ([ĐC-GHI], [ĐC-GẮN], [ĐC-BÁO], [ĐC-QUYỀN-LỢI], [ĐC-PII], [ĐC-JOB]); thiếu đối chứng → `NA`.
8. **Case biên phút theo khuôn [BIÊN] §3.3;** "đúng thời điểm hạn" không khẳng định (GA-01).
9. **Security (P4):** mô tả bằng lời, KHÔNG payload; ghi rõ tài khoản / trình duyệt + chuỗi PII-nn cần tìm / không được thấy; không đọc file CẤM (brief §5); không nạp `qa-testcase-mobile`.
10. **Không viết case:** QT-10, ADM-010, hoa hồng / chống tự giới thiệu / giảm giá (chỉ quan sát cờ) / nhập mã sau khi tạo tài khoản / tạm dừng chiến dịch / báo cáo admin / link app di động; **a11y tối đa 4** (nhóm B, "Loại: QA bổ sung, a11y"); không responsive / cỡ chữ. **Không độn case:** mỗi case một lý do; P3 không lặp lại việc chứng minh gắn / nguồn của P2 (chỉ số đếm / nhãn / UI).
11. Case nhóm A có `Evidence:` ở Note; nhóm B có `Ưu tiên` + "Loại: QA bổ sung"; Expected đánh số theo bước của Steps; cột Error Code để trống; ID `[GNLK_NNN]`.
12. **Trước khi trả part:** tự rà (a) mọi mã truy vết "phải phủ" có ≥ 1 case; (b) GA ở Expected / Note có ở Trace; (c) vế đã khẳng định không nằm ở nhóm B; (d) R / CP / BR / NEW dùng đúng tên §3.4–3.6; (e) script tạm ở thư mục con riêng `/tmp/claude-1001/s/010774706121/scratchpad/<việc>_GNLK/`.

## 8. Giả định GA-01…GA-14 (ĐÃ DUYỆT 24/12/2026) và câu hỏi Q-01…Q-26

| GA | Giả định (rút gọn) | Dùng cho |
| --- | --- | --- |
| GA-01 | Ví dụ ngày giờ trong AC chỉ minh hoạ; Expected tính từ seed / lịch §3.3; "trước hạn" = nhỏ hơn hạn; đúng thời điểm hạn không khẳng định; biên phút ± 1 | AC-03, 04, QT-02, 06 |
| GA-02 | AC-03 "09:59 → có quyền lợi" giả định chiến dịch của lượt vẫn chạy (QT-15 (1)) | AC-03, QT-15 |
| **GA-03** | Chờ đăng ký của lượt **N = 0 không đếm, không +/−**; −1 chỉ áp cho lượt đã đếm (N ≥ 1) — **thay Q-02, case không Chờ** | QT-12, TT-01…04, AC-15 / 16 |
| GA-04 | Quan sát Chờ đăng ký **sau khi Dev kích Job**; không assert tức thì ở biên | AC-32, HN-03 |
| GA-05 | Chiến dịch "Kết thúc dd/MM/yyyy" còn chạy hết ngày (23:59:59 VN); "Đã kết thúc" = ngày sớm hơn giữa tắt và KT | QT-13, AC-24, 30 |
| GA-06 | Quyền lợi quan sát qua giảm giá giới thiệu APP-002 / cờ E-12; thiếu = Blocked, không Chờ Q | AC-22…27, QT-15 |
| **GA-07** | Tài khoản **Nhập mã**: ĐK +1 nguồn Nhập mã, không áp N, không chuyển trạng thái lượt (trừ Bị thay thế) — **thống nhất với Q-12 (chỉ còn Chờ vế quyền lợi / kiểm mã)** | QT-08, 16, B-6a |
| GA-08 | Link lấy từ nút Sao chép; chỉ khẳng định đuôi `/r/<mã>` | Q-11 |
| GA-09 | Máy tự động giả lập theo cách Dev chốt (E-06); chưa chốt → chỉ "preview của app nhắn tin không làm đổi số" | QT-17, AC-20 |
| GA-10 | Số liệu lấy mới mỗi lần mở màn; Expected sau tải lại | LP2-2, AC-31…33 |
| GA-11 | Gửi thẳng yêu cầu gắn + xem nhật ký bằng công cụ Dev cấp (E-10), mô tả lời | AC-38, PQ-02 |
| GA-12 | Không lộ PII kiểm trên UI + Network / DOM + chéo A / B | AC-36, 37, KL-11 |
| GA-13 | a11y tối đa 4 case nhóm B | §2 |
| GA-14 | Banner Expected so hồ sơ seed (tên + công ty R-nn); ảnh DK là ví dụ | AC-01 |

### Câu hỏi cần BA / Dev — Q-01…Q-26 (INTAKE §4) và cách TP xử lý

| Nhóm | Q | Xử lý |
| --- | --- | --- |
| **Chờ (chặn cục bộ)** — **13 case (thực, ID gộp)** | Q-01 ×3 `[GNLK_038]`–`[040]` (P1), Q-03 ×3 `[024]`–`[026]` (P1), Q-16 ×3 `[072]`–`[074]` (P2), Q-12 ×3 `[065]` (P2), `[090]`, `[091]` (P3), Q-15 ×1 `[129]` (P4) | `Chờ Q-nn`, Note "KHÔNG tính phủ"; phần còn lại của case vẫn khẳng định |
| **GA đã duyệt (không Chờ)** | **Q-02 → GA-03**, **Q-12 phần nguồn / N → GA-07**, Q-04 → GA-04, Q-05 → GA-05, Q-11 → GA-08, Q-09 → GA-09, Q-14 → GA-11, Q-17 → GA-14 | Expected theo GA, Trace có `GA-nn`; Q vẫn gửi BA |
| **ĐO & GHI (nhóm B)** | Q-06 (mặc định / đối tác rời, chỉ khẳng định AC-26), Q-07 (mở khóa lại, tức thời hay Job), Q-13 (R-16), Q-17 (biên tên / công ty), **Q-18** (chéo APP-002; các bước [GÓI] trong case gắn nhãn `[phụ thuộc APP-002 Draft]`), Q-08 (Safari / 180 ngày thật), Q-10 (HN-01), Q-05 (ngày KT đúng hôm nay) | Nhóm B, "KHÔNG tính phủ"; không khẳng định thay BA / Dev |
| **Gửi Dev ⏳** | Q-08, 09, 10, 15 (CH-APP-044/046) | Viết theo chữ đặc tả; không chờ |
| **Q mới Q-19…Q-26 (Phase 3, gửi BA, không chặn)** | Xem bảng bên dưới (nguồn: `wiki/qa/test-cases/APP-004.md` mục "Câu hỏi cần chốt"; mã tạm Q-Px-nn → chính thức ở `ID-MAP.md` §2) | Không Chờ; mặc định đang áp ghi từng Q |

**Q mới Q-19…Q-26 (đúng như file case gộp):**

| Q | Câu hỏi | Case ảnh hưởng (ID gộp) | Mặc định đang áp / hệ quả |
| --- | --- | --- | --- |
| Q-19 | Người **đã có tài khoản nhưng chưa đăng nhập** trên trình duyệt (a: chưa từng đăng nhập; b: từng đăng nhập rồi đăng xuất) mở link — có ghi lượt bấm (Lượt mở +1, Chờ +1 "treo" tới hết hạn) không? QT-01 / PRE-02 chỉ đòi "chưa đăng nhập"; QT-09 nói TK đã có thì không ghi (`P004:247`, `:94`, `:255`) | `[GNLK_142]` (B vế b); `[GNLK_123]` (A — vế Lượt mở / Chờ của B ở bước 2 không khẳng định, ghi Actual) | Nhóm A không khẳng định vế ghi / không ghi; ĐO & GHI. Liên quan Q-23 |
| Q-20 | Mã trên link có **phân biệt hoa / thường** không (link bị đổi chữ thường khi chia sẻ = mã đúng hay sai — QT-07)? (`P004:253`) | `[GNLK_143]` (B) | ĐO & GHI; nhóm A dùng đúng link từ nút Sao chép (GA-08) |
| Q-21 | Mã khách **tự gõ** vào ô mã (không có lượt) có được giữ khi bấm Google / Apple rồi quay về không? Quy tắc 04 chỉ nói mã **từ link** (`P004:250`, `:254`) | `[GNLK_146]` (B) | ĐO & GHI; nhóm A Nhập mã chỉ dùng SĐT / email |
| Q-22 | Đang giữ lượt A, khách gõ mã **không tồn tại / không hợp lệ** vào ô trống: "kiểm như hiện có" chặn đăng ký hay bỏ qua mã và gắn theo lượt A (Quay lại sau)? (`P004:144`, `:254`) | `[GNLK_147]` (B) | ĐO & GHI |
| Q-23 | Trình duyệt chưa đăng nhập bấm link (lượt được ghi), rồi đăng nhập tài khoản **đã có** qua trang đăng ký: lượt còn Còn hạn / Hết hiệu lực / bị xoá? Chờ còn đếm? TK mới tạo sau đó trên cùng trình duyệt có gắn không? (`P004:255`, `:167`) | `[GNLK_150]` (B) | ĐO & GHI. Liên quan Q-19 |
| Q-24 | QT-06 điều kiện (2) "mã vẫn đúng": tình huống nào làm mã của lượt **hết đúng** giữa lúc bấm và lúc tạo xong (đổi mã? xoá tài khoản người giới thiệu?) và QA dựng thế nào? (`P004:252`) | — (chưa dựng được case) | QT-06 vế (2) **Phủ một phần** tới khi BA / Dev trả lời |
| **Q-25** | **Chiến dịch áp (Quy tắc 03) cho người là thành viên của chiến dịch đối tác đã tắt / hết hạn trong khi chiến dịch mặc định vẫn chạy:** là chiến dịch đối tác đó (nhãn "Đã kết thúc …", không Link / Mã, lượt bấm lấy N đối tác) hay chiến dịch mặc định đang chạy (nhãn "Đang diễn ra …", có Link / Mã, N mặc định)? (`P004:249`, `:462`, `:219`) | **6 case A ghi ❓ (P3):** `[GNLK_085]`, `[089]`, `[094]`, `[095]`, `[097]`, `[112]` **+ 2 case P1 (thêm ❓ khi gộp):** `[GNLK_011]`, `[012]` → **tổng 8 case A** | **Mặc định đang áp: viết theo TP §3.4–3.5 (đối tác đã tắt / hết hạn VẪN là chiến dịch áp), KHÔNG Chờ — Hồng chốt 24/12: giữ giả định, case ghi nhãn `[giả định Q-25]` ở Expected, 8 case vẫn tính phủ (review M-2).** **Nếu BA trả lời "mặc định":** (1) AC-30 / LP2-2d cần **seed mới** — chiến dịch mặc định bị tắt không có mặc định thay thế, hoặc người giới thiệu không thuộc đối tác nào khi mặc định tắt; (2) `[GNLK_011]`, `[012]`: lượt R-08 / R-10 lấy CP-DEF, **N = 30** (H = Tb + 720 giờ) thay N = 7; (3) 6 case P3 đổi nhãn hạn / Link-Mã / chiến dịch gắn → **sửa R-08 / R-10 §3.4 và nhãn Expected §3.8 mục 6** |
| Q-26 | PQ-02 "hệ thống từ chối mọi yêu cầu gắn cho tài khoản đã có" ↔ cơ chế giữ như hiện có "nhập mã tay sau khi tạo (trong 7 ngày)": TK mới tạo < 7 ngày chưa có người giới thiệu — yêu cầu gắn gửi thẳng bị từ chối hay được nhận qua cơ chế 7 ngày? Ranh giới? (`P004:397`, `:476`, `:489`) | `[GNLK_166]` (B); `[GNLK_120]`, `[122]` dùng EX-01 / EX-02 tạo **≥ 8 ngày** để không chạm | ĐO & GHI; nhóm A AC-38 dùng tài khoản ≥ 8 ngày |

*Lưu ý Q-25 ↔ TP:* §3.8 mục 2 viết "R-12 sau khi gỡ → mặc định" (khớp Q-25 vế người **rời** đối tác) nhưng ca người ở **đối tác đã tắt / hết hạn** (R-08, R-10) mặc định giả định "vẫn đối tác" — đây chính là điểm Q-25 hỏi; **chỉ ghi nhận, TP chưa đổi cách dựng** cho tới khi BA trả lời (Hồng 24/12: giữ giả định + nhãn `[giả định Q-25]`).

## Lịch sử

- 2026-12-24 tạo mới (Phase 2, run OUTLINE-2412). Lane high-risk, hard gate `security-test` + `cross-service-e2e` + `data-integrity`, có a11y ≤ 4 (nhóm B), GA-01…GA-14 duyệt, seed riêng GNLK (Hồng 24/12). Bảng hỗ trợ **E-01…E-15** (E-14, E-15 bổ sung; ★ E-01, 02, 03, 04, 12 bắt buộc xác nhận trước Round); seed: 24 người giới thiệu có tên (R-01…R-32), 12 chiến dịch (CP-*), 14 trình duyệt (BR-1…14), kho định danh mới NEW-S/E/G/A, tài khoản đã có EX-01…04, mốc PII; lịch dựng thời gian S-PRE…S6 + khuôn [BIÊN] / [QUA ĐÊM]; cách tính Expected (hạn, Δ số đếm, nguồn, quyền lợi, nhãn hạn); khuôn đối chứng §3.9 (HB-080); thống nhất **Q-02 ↔ GA-03** và **Q-12 ↔ GA-07** (§5.2 mục 2–3); chia 4 part (P1 001–080, P2 101–180, P3 201–280, P4 301–360), ước 194 case (A 145 / B 49), Chờ ≈ 13, ≈ 130 case cần hook.
- 2026-12-24 (qa-test-planner, đồng bộ sau gộp Phase 3) — file case gộp `[GNLK_001]`…`[GNLK_169]` (A 135 / B 34, Chờ 13). Làm đủ 8 việc trong mục "Việc cần planner cập nhật TP" của `wiki/qa/test-cases/APP-004.md`: (1) §3.4 / §3.6 thêm R-14_b, R-14_c, R-33, BR-15 (hợp nhất BR-RX), BR-16, BR-17, H-08…H-14, ZL-GUI / ZL-NHAN, FB-GNLK, MA-SAI-1 / [LINK-SAI], ghi BR-7 giữ lượt R-14 S1–S2; (2) §3.4 kho NEW-S ≥ S101 (E 12, G 6, A 3) + dải theo part; (3) §3.2 thêm E-16 và "E-14 mở rộng" (cần Dev xác nhận), ghi hook không mã (Dev bắn thử thông báo), thay ước hook bằng số case thực theo E-xx (E-14 121, E-08 93…; 137 / 169 có E, 95 / 169 ngoài E-08 và E-14); (4) §3.1 / §3.3 bỏ BR-3 khỏi [SẠCH] từ S4, R-03 bấm ở S4 (không phải S1); (5) PII-4 ↔ S-PRE cùng BR-5 → giữ lịch gộp (PII-4 dời S5 nếu có S-PRE), S-PRE (b) tuỳ chọn, không case nào dùng; (6) §7.1 số thực 169 (A 135 / B 34) thay ước 194, Chờ 13 theo ID gộp, ghi lý do lệch; (7) §8 thêm Q-19…Q-26 (Q-25 kèm 6 + 2 case ❓ và hệ quả); (8) INTAKE: sửa AC-38 Trace KL-10 → KL-07 (xác minh `P004:410` vs `:413`), yaml §10 → high-risk-confirmed, thêm dòng Lịch sử. Còn lệch TP ↔ file gộp: xem báo cáo.
- 2026-12-24 (qa-test-planner, sửa theo review loop 0 + quyết định Hồng 24/12) — file case nay A 134 `[001]`–`[134]` / B 35 `[135]`–`[169]`. (1) **M-1:** §3.3 tách S2 → **S2a (T 13:00–17:00) + S2b (T 17:00–21:00)** kèm bảng phân bổ; **S3 sau S2b (T 21:00–22:30), S4 sau S3 (T 22:30)**; phương án dự phòng nếu Dev không trực tối (S3 sang sáng T+1 trước S5, kéo `[028]` / `[083]` ra sau S3, Round +1 ngày); đổi "S2" → "S2a / S2b" ở §3.1, §3.4 (R-09, R-11, R-12, R-14), §3.5 (CP-OFF-B, CP-EXP-B, CP-N7G), §3.8, §3.10; (2) **m-1:** [BIÊN] mục (6) — người giới thiệu dùng chung theo Δ, case cặp ±1 dùng hai định danh; (3) **m-3:** S-PRE (T−8) cần Dev dựng trước R-03 + link + chiến dịch mặc định N = 30; (4) **m-4:** kho NEW-S 100 dùng + S091 dự phòng ([ĐC-QL]), dải S001…S101; (5) **m-5:** NEW-E001 gõ ở `[003]` rồi dùng ở `[023]` bước 7; (6) đổi ID cũ → mới (old `[128]`–`[135]` → `[127]`–`[134]`, old `[127]` → `[135]` nhóm B): §2 regression, §3.2 (E-16 `[130]`, E-14 mở rộng `[132]`, `[133]`, E-03 = 19, ≥ 1 E-xx 137 = A 109 / B 28), §3.3 S6, §3.4 R-33, §3.6 BR-3 / BR-16 / BR-17, §3.10, §7.1 (P4 22 / 13, tổng 134 / 35, Chờ Q-15 `[129]`, phủ 118 + 7 phủ một phần, chưa phủ nhóm A: HN-01, TK-01), §8 (Q-15 `[129]`; Q-25 giữ giả định + nhãn `[giả định Q-25]`; Q-18 nhãn `[phụ thuộc APP-002 Draft]`); (7) INTAKE §4 thêm Q-19…Q-26 + dòng lịch sử.
- 2026-12-24 (qa-test-planner, tách S1 theo review loop 1 — N-1, N-3, N-4; Hồng chốt: tách S1, 1 tester) — làm đủ mục "Việc cần planner" 15–17 của `wiki/qa/test-cases/APP-004.md`: (1) §3.3 **S0 dời T−1 chiều → T−4 08:00–12:00** (R-08 / CP-OFF-A bật ở S0, Dev tắt 08:00 đầu S0f T−1; CP-EXP-A KT = T−3 đặt ở S0); thêm **7 dòng S0a…S0g** (T−4 13–17; T−3, T−2, T−1 mỗi ngày 08–12 + 13–17; 120 case, thứ tự / ước thời lượng / ràng buộc chép từ file case); **S1 rút gọn** T 09:00–12:00 (`[137]` + bước S1 `[056]`, `[084]`, `[086]`–`[088]`, `[111]`; không S-PRE thêm `[035]`, `[036]`, `[118]`, `[119]`); `[163]` chạy ở S6; giờ Dev trực T−4…T−1 08:00–17:00 / T 09:00–12:00 + 13:00–22:30 / T+1 08:30–11:30; (2) sửa chữ slot ở §3.2 E-04, §3.4 R-08, §3.5 CP-OFF-A / CP-EXP-A, §3.6 BR-3 "S0a–S3", §3.10 thứ tự slot + "9 xung đột lịch", S-PRE (b) bấm sau 17:00 T−1, §4.1 entry (Dev lịch trực), §5.2 mục 12 rủi ro "Round dài thêm 3 ngày (T−4 → T+1)"; (3) kiểm lại phương án dự phòng S3 sáng T+1: vẫn đúng, nhưng **Dev phải trực sớm từ 07:00** (kế hoạch trực T+1 là 08:30), S0a…S0g không bị ảnh hưởng; dự phòng → Round T−4 → T+2; (4) N-4: ô E-03 bỏ dấu "+" ("B gồm `[135]` TK-01, `[145]`"); (5) INTAKE: Q-15 → chặn cục bộ (hẹp, ⏳ Dev), tổng "6 chặn cục bộ, 20 không chặn" (N-2).
- 2026-12-24 (qa-test-planner) — ghi nhận **Hồng xác nhận 24/12 (brief §6 mục 7): giữ lịch Round T−4 → T+1, 1 tester, giờ Dev trực như §3.3**; cập nhật §3.3 (đoạn giờ Dev trực), §4.1 Entry, §5.2 mục 12 thành "đã được Hồng chấp nhận". Phương án dự phòng S3 T+1 07:00 giữ là dự phòng, cần Dev xác nhận nếu dùng.
