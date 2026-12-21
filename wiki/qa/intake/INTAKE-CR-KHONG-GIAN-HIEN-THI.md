---
featureId: CR-KHONG-GIAN-HIEN-THI
caseCode: KGHT
title: "[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat"
sourceDoc: "tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat.md (Outline updatedAt 2026-10-27, Approved, Priority Medium, Requested by AVZ - khách hàng 19/10/2026, BA Nguyễn Thị Phương Thảo, ID N/A, 115 dòng, Change Log rỗng) · ảnh tailieu/outline-2026-12-17/anh/Z04-khong-gian.png"
specDependencies: "tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại.md (ZRP, Approved, Z01 của cùng run) · tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md (nhắc màn/tiêu đề 'Quản lý tin nhắn')"
createdBy: QA
createdAt: 2026-12-17
phase: 1 — intake & classification (CHƯA có plan / case)
status: ok
lane: normal
---

# INTAKE — CR-KHONG-GIAN-HIEN-THI Tối ưu không gian hiển thị giao diện Zalo Chat

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case. Run OUTLINE-1712, dòng Z04.
> **Quy ước trích dẫn:** `ZKG:<dòng>` = dòng trong `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat.md`. `ZRP:` = file responsive (Z01) cùng thư mục. `G020:` = `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md`. Mã `BR-xx` / `AC-xx` / `CR-01` không tiền tố là của ZKG (tài liệu **đã tự đánh mã**, không cần gán mã mới).
> **Quy ước project (brief `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`):** không FEAT spine, không `.project-config.yml` → config inline (wikiPath=`wiki`, discipline QA black-box, design-only, automation chưa cấu hình → Phase 4/5 bỏ qua). Bản tải 17/12 là bản hiệu lực. Mã case 4 chữ = `KGHT`. Không claim, không tick FEAT §4.4.

## 1. Nguồn và AC-source (B1)

- **AC-source = ZKG**: §4 Change Details CR-01 (ZKG:57), §6 BR-01…BR-09 (ZKG:79-87), §7 AC-01…AC-11 dạng Given/When/Then (ZKG:95-105), §3 In/Out scope (ZKG:35-51), §8 Data Migration (ZKG:111). Đủ để suy ra kỳ vọng. **Không `blocked-no-ac`.**
- Phiếu: Status **Approved**, Priority **Medium**, Date 19/10/2026, ID N/A (ZKG:5-10). Change Log rỗng (ZKG:115-116) → chưa có lần sửa sau.
- **Bản cũ so delta** `tailieu/[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat (1).md`: so từng dòng §1, §2, §3, §5, BR-01…BR-09 (dòng 79-87) và AC-01…AC-11 (dòng 95-105) → **nội dung giống từng chữ**; chỉ khác định dạng (dấu nháy cong, bullet `-`/`*`) và ảnh nhúng (bản cũ nhúng base64, bản mới là attachment). **Không có delta nghiệp vụ.** Không có logic cũ bị lật.
- **Bản chất CR:** thay đổi **bố cục FE desktop** tại Chăm sóc khách hàng → Hội thoại: ẩn top bar + right sidebar + khung Goni/AI Assistance, bỏ tiêu đề "Quản lý tin nhắn" và hành vi hover làm co khung; Zalo Chat chiếm phần không gian giải phóng. **Giữ nguyên** nghiệp vụ, chức năng chat, phân quyền, dữ liệu (ZKG:20, :44, :111). Không có BE/dữ liệu/migration.
- **Phạm vi (ZKG:37-44):** bố cục desktop tại Hội thoại; áp dụng ở các trạng thái chưa chọn hội thoại / danh sách rỗng / cá nhân / nhóm / chuyển giữa các hội thoại; mở bằng điều hướng, URL trực tiếp, tải lại; hiện lại hai thanh khi rời (kể cả mục khác trong CSKH); thanh điều hướng trái và sidebar Thông tin hội thoại giữ logic hiện tại.
- **Ngoài phạm vi (ZKG:48-51) — KHÔNG viết case:** giao diện mobile; bố cục/hover ở các mục khác trong builder; nút ẩn/hiện hoặc hover để bật lại top bar/right sidebar trong Hội thoại; vị trí truy cập thay thế cho chức năng trên hai thanh bị ẩn (đổi workspace, Hướng dẫn nhanh, ngôn ngữ, thông báo, tài khoản, Goni/AI, nút hỗ trợ).
- **Ảnh `Z04-khong-gian.png`:** ảnh màn Hội thoại **trạng thái chưa chọn hội thoại**, khung đỏ đánh dấu **vùng bị ẩn** = top bar (chọn workspace `cloudyy`, Hướng dẫn nhanh, ngôn ngữ VN, chuông có badge 8, avatar) và right sidebar (icon Goni/AI phía trên, nút hỗ trợ `?` phía dưới). Thanh điều hướng trái (9 icon, dung lượng 0.22 GB) và danh sách hội thoại **không** bị đánh dấu → giữ. **Không phải mockup đích**: không có ảnh bố cục sau thay đổi, không có số đo (xem Q-03 / GA-02).
- Thành phần (ZKG:67-71): top bar, right sidebar, khung Goni/AI Assistance, tiêu đề trang "Quản lý tin nhắn" (chỉ hiện khi hover top bar), thành phần trong Zalo Chat (danh sách hội thoại, đầu hội thoại, nội dung chat, vùng soạn tin, sidebar Thông tin hội thoại).

## 2. Trục truy vết

### 2.1 Business Rule (trục chính) — 9

| BR | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| BR-01 | Ẩn hai thanh tại Hội thoại | Desktop, CSKH → Hội thoại: ẩn toàn bộ top bar + right sidebar; mục khác trong builder giữ hai thanh theo logic hiện tại | ZKG:79 |
| BR-02 | Goni/AI đang mở | Từ mục khác vào Hội thoại khi khung Goni/AI đang mở → ẩn cả right sidebar và khung trợ lý; Zalo Chat mở rộng vào phần rộng cũ; trạng thái mở/đóng trợ lý ở mục khác kế thừa logic hiện tại | ZKG:80 |
| BR-03 | Dùng phần giải phóng | Zalo Chat dùng chiều cao từ top bar + chiều rộng từ right sidebar | ZKG:81 |
| BR-04 | Phân bổ chiều cao/rộng | Chiều cao tăng → cả danh sách hội thoại và nội dung chat; chiều rộng tăng → vùng nội dung hội thoại; chiều rộng danh sách bên trái kế thừa logic hiện tại | ZKG:82 |
| BR-05 | Bỏ tiêu đề + hover | Bỏ tiêu đề "Quản lý tin nhắn" và phần không gian của nó; hover vào/ra vùng phía trên không hiện lại top bar/tiêu đề; khung Zalo Chat giữ vị trí + kích thước (cửa sổ không đổi) | ZKG:83 |
| BR-06 | Áp dụng suốt thời gian ở Hội thoại | Kể cả chưa chọn hội thoại và danh sách rỗng; chọn cá nhân / nhóm / chuyển hội thoại không làm hai thanh, Goni/AI, tiêu đề xuất hiện lại | ZKG:84 |
| BR-07 | URL trực tiếp + tải lại | Cùng bố cục như khi vào qua thanh điều hướng | ZKG:85 |
| BR-08 | Rời và quay lại | Rời Hội thoại (kể cả sang mục khác trong CSKH): hai thanh hiện lại theo màn hình đích; quay lại: tiếp tục ẩn, Zalo Chat dùng phần giải phóng | ZKG:86 |
| BR-09 | Thanh điều hướng trái | Tiếp tục hiển thị và hoạt động theo logic hiện tại | ZKG:87 |

### 2.2 Acceptance Criteria → BR — 11 AC (24 vế [n])

| AC | Hạng mục | Vế Given/When | Trace BR | Dòng |
|---|---|---|---|---|
| AC-01 | Chưa mở hội thoại | [1] chưa chọn hội thoại · [2] danh sách rỗng | BR-06, BR-01 | ZKG:95 |
| AC-02 | Cá nhân và nhóm | [1] mở hội thoại cá nhân · [2] mở hội thoại nhóm (xem + trao đổi tin theo logic hiện tại) | BR-06, BR-01 | ZKG:96 |
| AC-03 | Dùng phần không gian giải phóng | Cùng kích thước cửa sổ: thêm chiều cao (top bar + tiêu đề), thêm chiều rộng (right sidebar); danh sách rộng kế thừa | BR-03, BR-04, BR-05 | ZKG:97 |
| AC-04 | Vào Hội thoại khi Goni/AI đang mở | Từ mục khác (Goni/AI đang mở) → Hội thoại: ẩn top bar + right sidebar + khung Goni/AI; Zalo Chat mở rộng | BR-02 | ZKG:98 |
| AC-05 | Bỏ hover co khung | Hover vào, di chuyển trong, ra khỏi vùng top bar cũ (cửa sổ không đổi) | BR-05 | ZKG:99 |
| AC-06 | Chuyển giữa các hội thoại | Lần lượt cá nhân / nhóm khác | BR-06 | ZKG:100 |
| AC-07 | URL trực tiếp, tải lại | [1] URL trực tiếp · [2] tải lại; hội thoại đang chọn kế thừa logic hiện tại | BR-07 | ZKG:101 |
| AC-08 | Rời và quay lại | [1] sang mục khác trong CSKH · [2] sang khu vực khác trong builder · [3] quay lại Hội thoại; trạng thái mở/đóng Goni ngoài Hội thoại kế thừa | BR-08, BR-02 | ZKG:102 |
| AC-09 | Sidebar Thông tin hội thoại | Mở rồi đóng sidebar; top bar + right sidebar vẫn ẩn | BR-04, BR-01 (không có BR riêng — vế "giữ logic hiện tại" ở ZKG:44, :71) | ZKG:103 |
| AC-10 | Back/Forward | Back/Forward giữa Hội thoại và mục khác: đích = Hội thoại → bố cục mới; đích khác → hiện lại hai thanh | BR-08, BR-07, BR-01 (không có BR riêng cho Back/Forward) | ZKG:104 |
| AC-11 | Resize cửa sổ desktop | Đổi chiều cao + chiều rộng (cả trước và sau đều desktop): Zalo Chat co giãn; hai thanh + Goni + tiêu đề vẫn ẩn | BR-01, BR-03, BR-05 (không có BR riêng cho resize) | ZKG:105 |

**BR không có AC riêng** (→ nhóm A, Expected khẳng định đúng chữ, Trace ghi BR): BR-09 (thanh điều hướng trái hiển thị + hoạt động — chỉ ở ZKG:87 và ZKG:57 bullet cuối); phần "mục khác trong builder tiếp tục hiển thị hai thanh" của BR-01 (chỉ đối chiếu qua AC-08 [1][2] ở chiều ngược lại); phần "Trạng thái mở/đóng trợ lý ở mục khác kế thừa" của BR-02 (AC-08 câu cuối); phần "chiều rộng danh sách hội thoại kế thừa logic hiện tại" của BR-04 (AC-03 có nhắc).

### 2.3 Bảng ánh xạ mã ↔ dòng nguồn

Tài liệu **đã đánh mã** đầy đủ (CR-01, BR-01…BR-09, AC-01…AC-11) → dùng nguyên mã; **không gán mã mới**. Ánh xạ mã ↔ dòng: CR-01 = ZKG:57; BR-01…BR-09 = ZKG:79…87 (liên tục, dòng = 78 + số BR); AC-01…AC-11 = ZKG:95…105 (dòng = 94 + số AC). Ngoài trục: Expectation ZKG:26-29, In scope ZKG:37-44, Out scope ZKG:48-51, thành phần ZKG:67-71.

## 3. Risk assessment (B2–B3, theo `wiki/RISK_LANES.md` § Lanes — QA)

| Flag QA | Có? | Lý do |
|---|---|---|
| `data-integrity` | không | Không tính tiền/tồn/số dư/migration; Data Migration "không yêu cầu" (ZKG:111) |
| `security-test` | không | Phân quyền giữ nguyên (ZKG:44); AC chỉ xét user "có quyền truy cập" — không đổi auth/permission/tenant-scope |
| `regression-scope` | **có** | Đụng **vỏ giao diện dùng chung** (top bar + right sidebar + khung Goni/AI) và toàn bộ màn Hội thoại — luồng chính đã ship của Zalo Chat; cần regression các mục khác giữ hai thanh (BR-01, BR-08) và chức năng chat không đổi |
| `cross-service-e2e` | không | Chỉ FE, không xuyên BE service |
| `multi-tenant-isolation` | không | Không liên quan cô lập dữ liệu |
| `flaky-risk` | **có** | Hover (rê chuột vào/ra), resize cửa sổ, điều hướng Back/Forward, tải lại — phụ thuộc thời điểm render/animation; dễ nháy hai thanh thoáng qua (Q-06) |
| `no-ac-source` | không | AC-01…AC-11 testable |

- **Số flag (ngoài no-ac-source): 2** (`regression-scope`, `flaky-risk`). **Hard gate: 0.**
- **Lane = `normal`** (2–3 flag, không gate). **Không phải high-risk** → status `ok`, không cần parent dừng xác nhận scope.
- Không có mâu thuẫn flag giữa claim và nội dung (không có FEAT claim; nội dung thực chỉ là bố cục FE).
- **Test depth:** Happy / Edge / Error phủ **đủ mọi AC** (AC-01…AC-11 và từng vế [n]) + BR-09. Lane normal chưa bắt buộc exploratory/automation, nhưng do `flaky-risk` nên **khuyến nghị 1 phiên exploratory ngắn** (hover/resize/điều hướng nhanh) — là ghi chú cho planner, không đổi lane.

## 4. Test types và skills (B5–B6)

| Test type | Có? | Ghi chú |
|---|---|---|
| `acceptance` | **có** | Luôn — AC-01…AC-11 |
| `system` | **có** | Luồng nhiều bước có trạng thái: vào → chọn/chuyển hội thoại → rời → quay lại → Back/Forward; Goni mở trước khi vào |
| `regression` | **có** | `regression-scope`: mục khác trong builder vẫn hiện hai thanh; chức năng chat (gửi/nhận, popup, trình xem ảnh, sidebar Thông tin) không đổi; thanh điều hướng trái |
| `exploratory` | **có** | `flaky-risk`: rê chuột nhanh/chậm, resize kéo liên tục, mở nhiều tab, điều hướng nhanh liên tiếp |
| `a11y` | **có (nhẹ)** | UI + chạm màn Hội thoại: thành phần bị ẩn không còn nhận focus bàn phím (Tab không rơi vào top bar/right sidebar ẩn) — nhóm B, chỉ đo được |
| `e2e` | không | Không xuyên nhiều BE service, không luồng FE↔BE mới |
| `perf-smoke` | không | Không batch/read-heavy mới |

**Skills gợi ý cho downstream:** `qa-test-design` (state-transition cho điều hướng vào/ra/Back-Forward; equivalence cho trạng thái Hội thoại; boundary cho cỡ cửa sổ), `qa-test-types` (a11y + exploratory), `qa-defect`, `qa-exit-criteria`. Không cần `qa-api-test`, `qa-test-data` (không dữ liệu nghiệp vụ mới; chỉ cần fixture tài khoản có/không hội thoại), `qa-e2e-playwright` (automation chưa cấu hình → bỏ). Không nạp `qa-testcase-mobile` (brief §5; CR này desktop).

## 5. Câu hỏi cho BA (đánh số riêng feature)

Q chặn **nhóm** case → case vẫn viết đủ bước/dữ liệu, Expected ghi `Chờ Q-nn`, Note "KHÔNG tính phủ". **Không có Q chặn toàn cục.**

| Q | Chặn? | Câu hỏi | Căn cứ | Case bị ảnh hưởng |
|---|---|---|---|---|
| Q-01 | **Chặn nhóm** | "Desktop" trong CR này xác định thế nào: dưới chiều rộng cửa sổ bao nhiêu thì builder coi là mobile (và CR không áp dụng)? ZRP dùng ngưỡng 880 / 1220 px cho desktop và vẫn hỗ trợ trang < 880 px (ZRP:46-48, :64-65). Khi cửa sổ desktop thu rất nhỏ (AC-11), Hội thoại vẫn ẩn hai thanh hay builder chuyển sang bố cục khác? | ZKG:48, :105 ("kích thước trước và sau đều thuộc giao diện desktop" nhưng không nêu ngưỡng); ZRP:44-48 | AC-11 phần thu nhỏ sát/dưới ngưỡng (khoảng 3–4 case) |
| Q-02 | **Chặn nhóm** | Khung Goni/AI đang mở ở mục A → vào Hội thoại (ẩn) → rời sang mục B (hoặc quay về A): khung Goni/AI **có tự mở lại** không? "Trạng thái mở/đóng kế thừa logic hiện tại" (ZKG:80, :102): hiện tại trạng thái được lưu theo mục hay toàn cục, có lưu qua tải lại trang không? | ZKG:80, :102 (câu cuối AC-08) | AC-08 [2][3] kết hợp Goni mở, BR-02 vế trạng thái sau khi rời (khoảng 3 case) |
| Q-03 | Không chặn | Có số đo / mockup đích không (khoảng cách mép trên cửa sổ tới khung chat, padding, vùng chat có sát mép phải cửa sổ không)? AC-03 yêu cầu đối chiếu "trước và sau với cùng kích thước cửa sổ" — môi trường test có bản tham chiếu trước thay đổi không? Ảnh Z04 chỉ đánh dấu vùng ẩn. | ZKG:97; ảnh Z04 | AC-03 — dùng GA-02 (so sánh tương đối, không đo pixel) |
| Q-04 | Không chặn | Tên và đường dẫn cụ thể: (a) URL mục Hội thoại; (b) danh sách "các mục khác trong Chăm sóc khách hàng" và "khu vực khác trong builder" hiện có (để chọn dữ liệu đích khi rời/Back-Forward). Mục nào có Goni/AI mở được từ right sidebar? | ZKG:43, :102 (không nêu tên mục) | AC-07, AC-08, AC-10 — GA-05 (lấy từ môi trường test khi thực thi) |
| Q-05 | Không chặn | User **không có quyền** Hội thoại truy cập thẳng URL, hoặc chưa đăng nhập: màn hình đích (từ chối quyền / chuyển hướng / đăng nhập) có hiện top bar + right sidebar theo màn hình đích không (BR-08 nói "theo màn hình đích")? Các AC đều chỉ xét user có quyền. | ZKG:95, :101 ("có quyền truy cập"), :86 | 1–2 case nhóm B biên quyền |
| Q-06 | Không chặn | Khi vào Hội thoại / tải lại / Back-Forward, có chấp nhận top bar hoặc right sidebar **nháy hiện thoáng qua** rồi ẩn trong lúc tải không? Tiêu chí "không hiển thị" xét tại thời điểm nào (sau khi trang tải ổn định)? | ZKG:85, :104 | AC-07, AC-10 — dùng GA-03 |
| Q-07 | Không chặn | AC-09 "sidebar Thông tin hội thoại mở/đóng theo logic hiện tại": "hiện tại" là trước hay **sau** CR responsive (ZRP: sidebar ≥ 1220 px / drawer < 1220 px, cố định chiều rộng)? Ngưỡng 880 / 1220 tính theo chiều rộng cửa sổ hay vùng nội dung (right sidebar ẩn có làm ngưỡng dịch không)? | ZKG:103; ZRP:48, :65 | AC-09, AC-11 — dùng GA-04 |
| Q-08 | Không chặn | Khi top bar + right sidebar ẩn, các thành phần nổi do hệ thống sinh ra (toast/thông báo, popup Hướng dẫn nhanh tự bật, dropdown) có hiển thị bình thường ở vị trí cũ không, và có bị che/cắt ở mép trên cửa sổ không? User muốn đổi workspace/đăng xuất phải rời Hội thoại — BA xác nhận đây là chủ ý (ZKG:51 loại trừ vị trí thay thế)? | ZKG:51, :67-68 | 1–2 case nhóm B (hiển thị popup sát mép), không Chờ |

Tổng **8 Q: 2 chặn nhóm (Q-01, Q-02), 6 không chặn, 0 chặn toàn cục.**

## 6. Giả định đề xuất (GA)

| GA | Giả định | Dùng cho |
|---|---|---|
| GA-01 | "Desktop" = trình duyệt trên máy tính; cỡ chính để kiểm: 1920×1080, 1440×900, 1280×720 (đều ≥ 1220 px). Cỡ hẹp hơn (880–1220, < 880) kiểm theo ZRP nhưng Expected "hai thanh vẫn ẩn" ghi `Chờ Q-01`. Thiết bị di động / trình duyệt di động **không** kiểm (out of scope ZKG:48) | AC-11, mọi case có cỡ cửa sổ |
| GA-02 | Kiểm "không gian tăng" bằng **so sánh tương đối** cùng cửa sổ: khung Zalo Chat bắt đầu từ mép trên vùng hiển thị (không còn dải top bar, không còn khoảng trống dành cho tiêu đề), mép phải khung chat kéo tới sát mép phải cửa sổ (không còn dải right sidebar); đối chứng bằng một mục khác cùng cỡ cửa sổ (còn hai thanh) hoặc vùng khung đỏ ở ảnh Z04. Không đo pixel | AC-03, BR-03, BR-04 |
| GA-03 | Trạng thái "ẩn/hiện" xét **sau khi trang tải xong và ổn định** (mạng rảnh, không còn chuyển động); nháy thoáng qua trong lúc tải không tính lỗi nhưng ghi Note nếu quan sát được | AC-07, AC-10, BR-07 |
| GA-04 | "Sidebar Thông tin hội thoại theo logic hiện tại" = hành vi của bản build đang test. Case AC-09 chỉ khẳng định: mở/đóng được, vùng chat điều chỉnh, top bar + right sidebar vẫn ẩn — **không** khẳng định dạng sidebar hay drawer, không khẳng định ngưỡng px (thuộc Z01/ZRP) | AC-09 |
| GA-05 | "Mục khác trong CSKH" và "khu vực khác trong builder" = mục hiện có tại thời điểm test (Q-04); chọn tối thiểu 1 mục khác trong CSKH và 2 khu vực builder khác nhau (vd khu vực có Goni/AI mở được) | AC-08, AC-10, BR-01, BR-08 |
| GA-06 | Bố cục độc lập vai trò (ZKG:44 giữ nguyên phân quyền): kiểm với ít nhất 1 tài khoản Admin và 1 Staff ở các case đại diện (vào Hội thoại, rời/quay lại); không nhân bản toàn bộ case theo vai trò | AC-01, AC-08 |

## 7. Ảnh hưởng chéo (rà chéo brief §3)

Đã grep `tailieu/` (bản gốc + `outline-2026-12-17/`) và `wiki/qa/test-cases/`, `wiki/qa/features/G036/` (trừ danh sách cấm brief §5).

| # | Nơi | file:dòng | Ảnh hưởng |
|---|---|---|---|
| X-1 | Z01 responsive (cùng run, mã RPHT) | `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại.md:44-52, :58, :64-65` | **Phụ thuộc chéo.** ZRP định nghĩa bố cục Zalo Chat theo cỡ trang: < 880 px ẩn danh sách/ẩn nội dung; sidebar Thông tin ≥ 1220 px, drawer < 1220 px. Out of scope của ZRP (ZRP:58): "không thay đổi cơ chế ẩn, hiện top bar và các thanh điều hướng chung" → hai CR **không chồng nhau** về top bar, nhưng AC-09 / AC-11 của ZKG chạm cùng sidebar Thông tin + resize. Tránh nhân đôi case: KGHT chỉ khẳng định "hai thanh vẫn ẩn" khi resize/mở sidebar; hành vi sidebar/drawer/ngưỡng thuộc RPHT (Q-07, GA-04). Kiểm lại khi viết RPHT: cỡ ngưỡng tính theo cửa sổ hay vùng nội dung |
| X-2 | G020 Bộ lọc hội thoại & Folder thẻ (spec cũ) | `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md:19, :48, :65, :220, :223` | Spec G020 gọi màn là "Quản lý tin nhắn" và vẽ bố cục lọc "dưới tiêu đề Quản lý tin nhắn" (:220-223). ZKG bỏ tiêu đề này (BR-05) → mô tả G020 **chưa cập nhật** (không phải thiếu file; đúng quy tắc "spec thiếu = chưa cập nhật"). Case G020/Z05 (BLHT) không nên khẳng định tiêu đề "Quản lý tin nhắn" hiển thị. Báo Hồng để dùng ZKG làm nguồn đúng cho bố cục |
| X-3 | Case hiện có trong `wiki/qa/test-cases/` | grep `top bar\|right sidebar\|AI Assistance\|Goni/AI` → 0 kết quả; grep "Quản lý tin nhắn" (loại "…mẫu") → 0 kết quả | **Không case hiện hữu nào bị ZKG lật.** Lưu ý false-positive: `wiki/qa/test-cases/Z-02.md:87, :94, :96` nhắc "Quản lý tin nhắn mẫu" (popup Tin nhắn mẫu) — khác tiêu đề trang, **không liên quan** |
| X-4 | G036 Giao diện khung hội thoại | `wiki/qa/features/G036/04-testcases.md` (các dòng Layout: 12, 41, 118-121, 190, 220, 233-235); grep `top bar\|right sidebar\|AI Assistance` → 0 kết quả | Không mâu thuẫn. G036 là bố cục **bên trong** khung hội thoại; ZKG chỉ đổi phần bao ngoài (BR-04, ZKG:71 "thành phần bên trong Zalo Chat tiếp tục theo logic hiện tại"). Case G036 giữ nguyên hiệu lực; có thể dùng làm regression smoke (nhóm B) |
| X-5 | Các feature Zalo Chat khác cùng run (Z05 lọc, Z08 soạn tin, Z11 xem trước file, Z02 người gửi…) | `tailieu/outline-2026-12-17/` — grep `Quản lý tin nhắn\|top bar\|Goni/AI` chỉ khớp ZKG và ZRP | Không feature nào khác nhắc top bar/right sidebar/Goni → không phụ thuộc chéo thêm. Mọi popup/modal/trình xem ảnh của các feature đó hiển thị trong bố cục mới (không còn dải top bar) — chỉ là regression hiển thị (nhóm B), không thêm kỳ vọng |
| X-6 | Bản cũ ZKG `(1).md` | `tailieu/[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat (1).md:79-87, :95-105` | Giống từng chữ bản 17/12 → không delta nghiệp vụ (xem §1) |

## 8. Ước lượng case và chia part

Ước lượng theo trục BR + AC (design-only, black-box):

| Nhóm | Phạm vi | Ước case |
|---|---|---|
| BR-01 / AC-01 / AC-02 | Ẩn top bar + right sidebar theo từng thành phần (workspace, Hướng dẫn nhanh, ngôn ngữ, chuông, avatar, icon Goni/AI, nút hỗ trợ); các trạng thái chưa chọn / rỗng / cá nhân / nhóm; mục khác vẫn hiện hai thanh | 13–16 |
| BR-02 / AC-04 | Goni/AI mở trước khi vào (ẩn cả khung + sidebar, mở rộng chiều rộng), Goni đóng, vào từ mục khác nhau | 5–6 |
| BR-03 / BR-04 / AC-03 | Chiều cao danh sách + nội dung chat, chiều rộng vùng nội dung, danh sách kế thừa, vùng soạn tin, không còn khoảng trống tiêu đề | 6–8 |
| BR-05 / AC-05 | Hover vào/trong/ra vùng cũ; từng vị trí trên top bar cũ; rê nhanh/chậm; không tiêu đề; khung giữ vị trí + kích thước | 6–8 |
| BR-06 / AC-06 | Suốt thời gian ở Hội thoại: chọn cá nhân/nhóm, chuyển liên tiếp, gửi/nhận tin, đóng chọn lại | 5–6 |
| BR-07 / AC-07 | URL trực tiếp (chưa chọn / có hội thoại đang chọn), tải lại, tab mới | 4–5 |
| BR-08 / AC-08 / AC-10 | Rời sang mục khác CSKH, khu vực builder khác, quay lại, Back/Forward (đích Hội thoại / đích khác), Goni mở kết hợp | 8–10 |
| BR-09 | Thanh điều hướng trái hiển thị + điều hướng hoạt động | 2–3 |
| AC-09 | Sidebar Thông tin hội thoại mở/đóng, hai thanh vẫn ẩn | 3–4 |
| AC-11 | Resize cao/rộng (tăng, giảm, chéo), `Chờ Q-01` ở cỡ hẹp | 5–6 |
| Nhóm B | a11y focus (Tab không rơi vào thành phần ẩn), popup/trình xem ảnh sát mép trên, zoom trình duyệt, nhiều tab, quyền (Chờ Q-05) | 4–6 |
| **Tổng ước** | | **≈ 62 (khoảng 55–72)** |

- **Có chia part: có** (vượt trần ~55 case/part). Đề xuất **2 part**:
  - **P1 (≈ 32 case):** BR-01…BR-05, BR-09 + AC-01…AC-05 (ẩn hai thanh, Goni mở trước, không gian, hover, thanh điều hướng trái).
  - **P2 (≈ 30 case):** BR-06…BR-08 + AC-06…AC-11 (suốt thời gian ở Hội thoại, URL/tải lại, rời/quay lại/Back-Forward, sidebar Thông tin, resize) + nhóm B.
  - File ghi gộp hoặc tách tuỳ planner; nếu tách theo brief/quy ước run: `KGHT-P1`, `KGHT-P2`.
- Số case `Chờ Q` dự kiến: **≈ 6–8** (Q-01: 3–4, Q-02: 3, Q-05: 1–2), đều có Note "KHÔNG tính phủ". Case dựa GA ghi `GA-nn` ở cột Trace.

## 9. Điểm đáng chú ý

1. **Lane normal, không hard gate**: thay đổi chỉ là bố cục FE desktop, giữ nguyên nghiệp vụ/phân quyền/dữ liệu → parent **không phải dừng xin xác nhận**, đi tiếp Phase 2.
2. **Trục là visual/behavior toàn cục, khó đo định lượng**: spec nói "dùng thêm chiều cao/chiều rộng" nhưng không có số đo, ảnh Z04 chỉ đánh dấu vùng ẩn → kiểm bằng quan sát + so sánh tương đối (GA-02, Q-03).
3. **Hệ quả UX do BA chủ ý (out of scope)**: trong Hội thoại user không còn đổi workspace, xem chuông, đăng xuất, mở Goni/AI, bấm nút hỗ trợ; BA đã loại trừ vị trí thay thế (ZKG:51). Case chỉ khẳng định các thành phần đó **không hiển thị**, không viết case "truy cập thay thế".
4. **Q-01 và Q-02 chặn nhóm case**; 6 Q còn lại không chặn.
5. **Phụ thuộc chéo với Z01 (RPHT)** ở sidebar Thông tin hội thoại + resize — chia ranh giới rõ để khỏi nhân đôi (X-1).
6. **G020 còn nhắc tiêu đề "Quản lý tin nhắn"** → spec chưa cập nhật (X-2).

## 10. Return cho parent

```yaml
status: ok
featureId: "CR-KHONG-GIAN-HIEN-THI"
lane: normal
flags: [regression-scope, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ AC (AC-01…AC-11 + BR-09) + 1 phiên exploratory ngắn khuyến nghị do flaky-risk"
recommendedTestTypes: [acceptance, system, regression, exploratory, a11y]
suggestedSkills: [qa-test-design, qa-test-types, qa-defect, qa-exit-criteria]
reason: "CR chỉ đổi bố cục FE desktop (ẩn top bar/right sidebar/Goni, bỏ tiêu đề + hover), giữ nguyên nghiệp vụ/phân quyền/dữ liệu. 2 flag (regression-scope: vỏ giao diện dùng chung; flaky-risk: hover/resize/điều hướng), 0 hard gate → normal. BR-01…09 + AC-01…11 đã có mã sẵn, đủ testable."
nextAction:
  - "ok → parent gọi qa-test-planner (Phase 2); ước ≈ 62 case, chia 2 part (P1 BR-01…05+09, P2 BR-06…08+resize+nhóm B)"
  - "Q-01, Q-02 chặn nhóm (≈ 6–8 case ghi Chờ); 6 Q khác không chặn; 0 chặn toàn cục; 6 GA"
```

## Q bổ sung từ Phase 3 (18/12)

> Phát sinh khi viết test case (2 part), gán mã chính thức ở bước gộp. Case liên quan theo ID của **file case chính** `wiki/qa/test-cases/CR-KHONG-GIAN-HIEN-THI.md` (67 case: nhóm A `[KGHT_001]`–`[KGHT_056]`, nhóm B `[KGHT_057]`–`[KGHT_067]`; bảng ID part → ID file chính: `wiki/qa/test-cases/_parts-CR-KHONG-GIAN-HIEN-THI/ID-MAP.md`). Mục này chỉ thêm, không sửa §1–§10. Q-09, Q-10 do planner thêm ở TP §5.2 (Phase 2) — ghi lại ở đây để dãy số Q liên tục; Q mới của Phase 3 bắt đầu từ Q-11. Không có GA mới. **Tổng Q sau Phase 3 = 11**: chặn nhóm Q-01, Q-02; chặn 1 case nhóm B Q-05; còn lại không chặn.

| Q | Mã tạm | Mức | Câu hỏi | Dòng | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-09 | — (TP §5.2) | Không chặn | Thanh điều hướng trái khi top bar ẩn: kéo lên sát mép trên cửa sổ hay giữ vị trí cũ (chừa dải trống)? Nó thuộc "khung Zalo Chat" hay là thành phần Gopany riêng; AC-03 "thêm chiều cao" tính cho khung nào? | ZKG:87, :97; ảnh Z04 | [KGHT_059] (nhóm B, ĐO & GHI); [KGHT_027] chỉ khẳng định hiển thị đủ, không bị cắt / chồng |
| Q-10 | — (TP §5.2) | Không chặn | Chọn một hội thoại có đổi URL / tạo mục lịch sử trình duyệt không (AC-07 "hội thoại đang chọn", đích Back/Forward AC-10)? **Gửi BA chung Z01 RPHT Q-11** | ZKG:101, :104 | [KGHT_035] (vế hội thoại đang chọn chỉ ghi quan sát); [KGHT_046], [KGHT_047] dựng lịch sử bằng click điều hướng giữa mục |
| Q-11 | Q-P1-01 | Không chặn | BR-04 / AC-03 có hai vế: "phần chiều rộng tăng thêm dành cho vùng nội dung hội thoại" và "chiều rộng danh sách hội thoại kế thừa logic hiện tại". Nếu logic hiện tại tính chiều rộng danh sách theo tỉ lệ khung Zalo Chat (hoặc user kéo đổi được — Z01 RPHT), khi right sidebar ẩn danh sách có được rộng thêm không? Có cần so `W_list` trước / sau thay đổi cùng cỡ cửa sổ không (môi trường không có bản trước thay đổi — Q-03)? **Gửi BA cùng Q-03** | ZKG:82, :97 | [KGHT_017], [KGHT_020] — không chặn: hai case chỉ so tương đối trong bản mới (`W_list`, `W_nd` hai lần đo bằng nhau; `X_right` nhỏ hơn `X_rA`) |

**Số case sau Phase 3:** 67 (A 56 · B 11; ước intake ≈ 62, TP ≈ 68). Case `Chờ` = 7: Q-02 ×3 ([KGHT_037], [KGHT_044], [KGHT_045]), Q-01 ×3 ([KGHT_055], [KGHT_056] nhóm A; [KGHT_067] bước 5 zoom 200% nhóm B), Q-05 ×1 ([KGHT_066] nhóm B).
