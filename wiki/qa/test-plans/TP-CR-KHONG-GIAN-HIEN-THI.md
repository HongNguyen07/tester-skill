---
id: TP-CR-KHONG-GIAN-HIEN-THI
feature: CR-KHONG-GIAN-HIEN-THI   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-18
status: Draft          # Draft | Ready | Executing | Signed-off
lane: normal
caseCode: KGHT
sourcePrefix: ZKG:
---

# TP-CR-KHONG-GIAN-HIEN-THI: Test Plan — Tối ưu không gian hiển thị giao diện Zalo Chat (Z04)

> Test plan cho feature Z04 (run OUTLINE-1712, đợt 3). Nguồn AC/BR = `wiki/qa/intake/INTAKE-CR-KHONG-GIAN-HIEN-THI.md` §2 (tài liệu **tự đánh mã** CR-01, BR-01…BR-09, AC-01…AC-11 → **giữ nguyên mã gốc**, không gán mã mới) + tài liệu gốc `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat.md` (115 dòng, updatedAt 2026-10-27, Approved, Medium; trích nguồn `ZKG:<dòng>`) + ảnh `tailieu/outline-2026-12-17/anh/Z04-khong-gian.png`.
> Brief chung: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (quy ước §4, danh sách cấm §5, quyết định Hồng §7, bài học §8, quyết định sau đợt 2).
> Test-DESIGN chạy shift-left. **Hồng đã duyệt toàn bộ GA-01…GA-06 của intake (17/12)** → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định. **Plan này không thêm GA mới** (xem §5.3). Case phụ thuộc Q chặn: viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ".
> Ảnh Z04 là ảnh màn **trước thay đổi** ở trạng thái chưa chọn hội thoại, khung đỏ đánh dấu **vùng bị ẩn** (top bar: chọn workspace, Hướng dẫn nhanh, ngôn ngữ, chuông, avatar; right sidebar: icon Goni/AI phía trên, nút hỗ trợ phía dưới). **Không phải mockup đích** (không có ảnh sau thay đổi, không có số đo) → mọi kiểm "không gian tăng" là so sánh **tương đối** (GA-02).

## 1. Scope

- **FEAT:** Không có FEAT spine — `CR-KHONG-GIAN-HIEN-THI (Z04)` — tại **Chăm sóc khách hàng → Hội thoại** trên **desktop**: ẩn toàn bộ top bar + right sidebar + khung Goni/AI Assistance, bỏ tiêu đề "Quản lý tin nhắn" và hành vi hover làm co khung; Zalo Chat dùng phần không gian giải phóng. Giữ nguyên nghiệp vụ, chức năng chat, phân quyền, dữ liệu (`ZKG:20`, `:44`, `:111`).
- **In scope (QA black-box)** — test depth: Happy / Edge / Error phủ đủ AC-01…AC-11 và từng vế `[n]` + BR-09 + regression + 1 phiên exploratory ngắn (do `flaky-risk`); automation chưa cấu hình → Phase 4/5 bỏ qua:
  - Ẩn top bar + right sidebar theo **từng thành phần** ở các trạng thái chưa chọn / danh sách rỗng / cá nhân / nhóm; các mục khác vẫn hiện hai thanh (BR-01, AC-01, AC-02).
  - Goni/AI đang mở trước khi vào Hội thoại → ẩn cả right sidebar + khung trợ lý, Zalo Chat mở rộng (BR-02, AC-04).
  - Zalo Chat dùng thêm chiều cao + chiều rộng; danh sách hội thoại và nội dung chat cùng dùng thêm chiều cao; chiều rộng danh sách kế thừa (BR-03, BR-04, AC-03).
  - Bỏ tiêu đề "Quản lý tin nhắn" + không gian của nó; hover vào / trong / ra vùng phía trên không làm hiện lại top bar / tiêu đề, khung giữ nguyên vị trí + kích thước (BR-05, AC-05).
  - Bố cục duy trì suốt thời gian ở Hội thoại: chọn / chuyển hội thoại cá nhân ↔ nhóm (BR-06, AC-06).
  - Truy cập trực tiếp bằng URL + tải lại trang (BR-07, AC-07).
  - Rời Hội thoại (mục khác trong CSKH, khu vực khác trong builder) + quay lại + Back/Forward (BR-08, AC-08, AC-10).
  - Thanh điều hướng trái vẫn hiển thị + hoạt động (BR-09, **không có AC riêng** → nhóm A).
  - Sidebar Thông tin hội thoại mở / đóng — chỉ khẳng định "hai thanh Gopany vẫn ẩn" (AC-09, GA-04).
  - Resize cửa sổ desktop — chỉ khẳng định "Zalo Chat co giãn, hai thanh + Goni + tiêu đề vẫn ẩn" (AC-11).
  - Regression: chức năng chat, popup / trình xem ảnh, G036 smoke trong bố cục mới; a11y nhẹ (nhóm B).
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `ZKG:48-51`, KHÔNG viết case):** giao diện **mobile**; bố cục / hover ở các mục khác trong builder; nút ẩn/hiện hoặc hover để bật lại top bar / right sidebar trong Hội thoại (**phân biệt:** đây là **tính năng bật lại** — ngoài phạm vi; còn case hover dải right sidebar cũ `[KGHT_012]` chỉ kiểm **"không bật lại"** theo BR-01 "ẩn toàn bộ" — nằm trong phạm vi, §7.1 P1-d, Trace chỉ BR-01); **vị trí truy cập thay thế** cho chức năng trên hai thanh bị ẩn (đổi workspace, Hướng dẫn nhanh, ngôn ngữ, thông báo, tài khoản, Goni/AI, nút hỗ trợ) — case chỉ khẳng định các thành phần đó **không hiển thị** trong Hội thoại, không viết case "truy cập thay thế". Không viết case hành vi sidebar-vs-drawer / ngưỡng 880 / 1220 px / kéo resize danh sách / giữ vị trí cuộn (thuộc **Z01 RPHT**, §7.3).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-11 mỗi AC (và mỗi vế `[n]`) ≥ 1 case không `Chờ`. BR-09, vế "mục khác vẫn hiện hai thanh" của BR-01, vế "trạng thái Goni kế thừa" của BR-02, vế "chiều rộng danh sách kế thừa" của BR-04 **không có AC riêng** → nhóm A, Trace ghi BR (ưu tiên cách đo không phụ thuộc Q) |
| System | ✅ | Luồng nhiều bước có trạng thái: Goni mở ở mục khác → vào Hội thoại → chọn / chuyển hội thoại → rời → quay lại → Back / Forward; URL trực tiếp / tải lại |
| E2E | ☐ | Intake: không xuyên nhiều BE service, không luồng FE↔BE mới. Gửi / nhận tin chỉ làm dữ liệu cho AC-02 / AC-06 (hai Zalo đối tác thật hoặc mock) |
| Regression | ✅ | `regression-scope`: các mục khác vẫn hiện hai thanh (BR-01 vế 2, BR-08); chức năng chat (gửi / nhận, popup, trình xem ảnh, sidebar Thông tin) không đổi; thanh điều hướng trái; G036 smoke (nhóm B). Chạy tay |
| Exploratory | ✅ | `flaky-risk`: hover nhanh / chậm, kéo resize liên tục, nhiều tab, điều hướng nhanh, zoom trình duyệt — **1 charter 30 phút** + 1 case ĐO & GHI nháy hai thanh lúc tải (Q-06 / GA-03) |
| Accessibility (a11y) | ✅ (nhẹ, ≤ 3 case, nhóm B) | Thành phần bị ẩn không nhận focus bàn phím; tiêu đề "Quản lý tin nhắn" không còn trong cây truy cập; thứ tự focus thanh trái → danh sách. Tài liệu không có AC a11y → chỉ ĐO & GHI / hiển thị, không khẳng định ngoài chữ BR |
| Perf-smoke | ☐ | Intake: không batch / read-heavy mới. Không đặt ngưỡng thời gian (tài liệu không có). Hiện tượng "nháy hai thanh lúc tải" xử lý ở exploratory + Q-06, không phải perf |
| Security-test | ☐ | Không đổi auth / permission / tenant (`ZKG:44`). Chỉ 1 case nhóm B biên quyền (Q-05, `Chờ`) |
| Cross-service-e2e | ☐ | Không chạm (FE thuần) |

## 3. Môi trường + dữ liệu

- **Env:** môi trường `*.gopany.test` có CRM Zalo Chat (không có `.project-config.yml` → tên env chốt lúc thực thi). Env chạy chính: staging/test `*.gopany.test`; local không áp dụng. **Chỉ trình duyệt desktop (Chrome)**; thiết bị / trình duyệt di động không kiểm (GA-01, `ZKG:48`). Build phải **đã có CR Z04** (và nên cùng đợt với Z01 RPHT — hai CR chạy trên cùng build, xem §7.3).
- **Điều kiện chung mọi case:** zoom 100% (trừ case zoom), cửa sổ theo §3.2, tài khoản đã đăng nhập, **chờ trang tải xong và ổn định** trước khi đối chiếu (GA-03).
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua; không dùng Playwright / REST-assured / Karate. **Evidence:** ảnh chụp **toàn cửa sổ** (thấy cả mép trên + mép phải viewport) ở bước kiểm Expected; video có đồng hồ cho hover / resize / điều hướng / tải lại; số đo DevTools (§3.4) dán vào Data.
- Đây là CR bố cục FE: **không có tìm kiếm / khớp chuỗi trong phạm vi KGHT** (ô Tìm kiếm danh sách hội thoại thuộc G017 / Z05) → không áp bước kiểm trùng chuỗi seed kiểu Z06; tuy vậy tên seed §3.3 được chọn không trùng nhau và không chứa tên tài khoản nguồn "Zalo Chăm Sóc KG".

### 3.1 Workspace, người dùng, tài khoản Zalo

| Mã | Dữ liệu | Dùng cho |
| --- | --- | --- |
| **WS-KG** | Workspace chính "KGHT Chính", có tài khoản Zalo liên kết **TK-KG1 "Zalo Chăm Sóc KG"** (Active) và đúng **14 hội thoại** HT-01…HT-14 (bảng §3.3) | Phần lớn case |
| **WS-RONG** | Workspace "KGHT Rỗng": có TK-KG1' liên kết nhưng **0 hội thoại** (danh sách rỗng) | AC-01[2] |
| **U-ADMIN** "Trần Quốc Khánh" | Admin/Owner của WS-KG và WS-RONG, có quyền mục Hội thoại | Mọi case mặc định |
| **U-STAFF** "Lê Thu Trang" | Staff có quyền mục Hội thoại, được phân quyền TK-KG1, **và có quyền vào M-A (Thiết lập hội thoại) và M-C (module Dự án)** (cùng M-B — Trang chủ, mọi user vào được). Nếu env không cấp được quyền M-A / M-C cho Staff → dùng mục Staff truy cập được, ghi tên thực vào Data (case [KGHT_043], [KGHT_005]) | GA-06: các case đại diện (chưa chọn, rời / quay lại) — [KGHT_005], [KGHT_043] |
| **U-NOPERM** "Phạm Gia Huy" | Staff **không có quyền** mục Hội thoại | Q-05 (1 case B, `Chờ`) |
| **P-01** "Nguyễn Thị Mai", **P-02** "Trần Văn Hùng" | 2 Zalo đối tác thật / mock đang chat với TK-KG1 (= HT-01, HT-02); cùng là thành viên nhóm HT-11 | Gửi / nhận tin ở AC-02, AC-06. Thiếu đối tác → bước **nhận** tin `Blocked (môi trường)`, phần ẩn hai thanh vẫn chấm |

### 3.2 Cỡ cửa sổ (mọi giá trị là kích thước **viewport** trình duyệt, ghi giá trị thực vào Data)

| Mã | Kích thước | Dùng cho | Chờ? |
| --- | --- | --- | --- |
| **W1** | 1920×1080 | Cỡ mặc định mọi case | không |
| **W2** | 1440×900 | Ma trận cỡ; hover; AC-11 | không |
| **W3** | 1280×720 | Ma trận cỡ; Goni mở (khung Goni rộng); AC-11 | không |
| **W4** | 1220×800 | Biên desktop thấp nhất nằm trong dải `>= 1220` (GA-01) | không |
| **W5** | 1100×800 | AC-11 phần thu nhỏ sát dưới 1220 | **Chờ Q-01** |
| **W6** | 860×700 | AC-11 phần thu nhỏ dưới 880 | **Chờ Q-01** |
| **W1-cao** | 1920×700 | AC-11 giảm chiều cao | không |
| **W7** | 1440×1080 | AC-11 chỉ đổi chiều rộng (`[KGHT_052]`); vẫn `>= 1220` | không |
| **W8** | 1280×1080 | AC-11 chỉ đổi chiều rộng (`[KGHT_052]`); vẫn `>= 1220` | không |

Đổi kích thước bằng kéo cạnh cửa sổ hoặc DevTools → Toggle device toolbar → Responsive (ghi cách dựng). **DevTools phải tách cửa sổ (undock) hoặc dùng Responsive đặt đúng cỡ W** để DevTools không chiếm chỗ làm viewport nhỏ hơn W1…W8; mở DevTools **trước** bước đo đầu tiên của case và giữ nguyên tới hết case. **Kiểm viewport bằng `innerWidth × innerHeight`** ở Console (ghi vào Data). Dải `880–1219` và `< 880` chỉ để quan sát bố cục Zalo Chat với **Expected "hai thanh vẫn ẩn" ghi `Chờ Q-01`** (GA-01, intake Q-01); hành vi bên trong (danh sách / chat / sidebar Thông tin) ở các cỡ đó thuộc RPHT, KGHT **không** khẳng định.

### 3.3 Seed hội thoại WS-KG (tên cụ thể; **không có Expected nào dựa vào vị trí / thứ tự hội thoại**)

Gửi tin làm hội thoại nhảy lên đầu danh sách → mọi bước chọn hội thoại **theo tên** (cuộn danh sách nếu cần), Expected không nêu "hội thoại thứ N".

| Mã | Tên hội thoại | Loại | Ghi chú |
| --- | --- | --- | --- |
| HT-01 | Nguyễn Thị Mai | Cá nhân | Đối tác P-01; gửi / nhận tin test |
| HT-02 | Trần Văn Hùng | Cá nhân | Đối tác P-02; gửi / nhận tin test |
| HT-03 | Lê Minh Châu | Cá nhân | Chỉ để chuyển hội thoại |
| HT-04 | Phạm Thu Hương | Cá nhân | Chỉ để chuyển hội thoại |
| HT-05 | Đỗ Quang Vinh | Cá nhân | Chỉ để chuyển hội thoại |
| HT-06 | Vũ Hải Yến | Cá nhân | Chỉ để chuyển hội thoại |
| HT-07 | Hoàng Gia Bảo | Cá nhân | Chỉ để chuyển hội thoại |
| HT-08 | Bùi Ngọc Lan | Cá nhân | Chỉ để chuyển hội thoại |
| HT-09 | Đặng Tuấn Kiệt | Cá nhân | Chỉ để chuyển hội thoại |
| HT-10 | Ngô Thanh Tâm | Cá nhân | Chỉ để chuyển hội thoại |
| HT-11 | Nhóm Chăm Sóc VIP | Nhóm | 5 thành viên gồm TK-KG1, P-01, P-02; gửi / nhận tin test |
| HT-12 | Nhóm Kho Miền Nam | Nhóm | Chỉ để chuyển hội thoại |
| HT-13 | Nhóm Dự Án Alpha | Nhóm | Chỉ để chuyển hội thoại |
| HT-14 | Dương Khánh Linh | Cá nhân | Có **≥ 60 tin** (nội dung chat phải cuộn được ở mọi cỡ W1–W4) |

- **Danh sách phải cuộn được ở W1** (14 dòng cao hơn viewport) → so sánh chiều cao danh sách / nội dung chat có ý nghĩa.
- **Nhãn tin gửi:** `KGHT-<số case file gộp>-<số thứ tự>` (vd `KGHT-007-1`; đánh theo ID **file gộp**, không theo ID part); **chỉ gửi vào HT-01, HT-02, HT-11**. Tin đã gửi **không khôi phục được** nhưng Expected không đếm tin nên không ảnh hưởng case khác.

### 3.4 Mục điều hướng đối chứng + thành phần cần đối chiếu + số đo

**Mục đối chứng** (tên thực ghi vào Data, Q-04; nếu khác thì thay 1-1, Expected không đổi). Quy tắc chọn seed: chỉ chọn mục mà **hiện tại đang hiển thị cả top bar lẫn right sidebar** (BR-01 vế 2).

| Mã | Mục | Loại (BR-08) | Ghi chú |
| --- | --- | --- | --- |
| **M-A** | Chăm sóc khách hàng → **Thiết lập hội thoại** | Mục khác trong CSKH (AC-08[1]) | Cũng là mục **đối chứng đo** H_top, W_rs |
| **M-B** | **Trang chủ** (icon nhà đầu thanh điều hướng trái) | Khu vực khác trong builder (AC-08[2]) | |
| **M-C** | Module **Dự án** (HRM) | Khu vực khác trong builder (AC-08[2]) | Dùng làm nơi **mở khung Goni/AI** (click icon Goni ở right sidebar); mục nào mở được Goni là Q-04 — nếu M-C không mở được, thay bằng mục khác mở được và ghi Data |

**Bảng tra Expected — trạng thái hiển thị theo màn (writer lấy trực tiếp, không tự suy diễn; "hiện" xét sau khi trang tải xong, GA-03):**

| Màn / trạng thái | Top bar (5 thành phần: chọn workspace, Hướng dẫn nhanh, ngôn ngữ, chuông, avatar) | Right sidebar (icon Goni/AI, nút hỗ trợ) | Khung Goni/AI | Tiêu đề "Quản lý tin nhắn" | Thanh điều hướng trái (BR-09) | Zalo Chat |
| --- | --- | --- | --- | --- | --- | --- |
| **Hội thoại — chưa chọn** (WS-KG) | **ẩn** | **ẩn** | **ẩn** | **không có** (kể cả khi hover) | **hiện** + hoạt động | danh sách + vùng "chưa chọn hội thoại" theo logic hiện tại, dùng phần không gian giải phóng |
| **Hội thoại — danh sách rỗng** (WS-RONG) | ẩn | ẩn | ẩn | không có | hiện | trạng thái rỗng theo logic hiện tại, cùng bố cục |
| **Hội thoại — đang mở cá nhân** (vd HT-01) | ẩn | ẩn | ẩn | không có | hiện | xem + trao đổi tin theo logic hiện tại |
| **Hội thoại — đang mở nhóm** (vd HT-11) | ẩn | ẩn | ẩn | không có | hiện | như trên |
| **Hội thoại — vào khi Goni đang mở ở M-C** | ẩn | ẩn | **ẩn** | không có | hiện | mở rộng vào phần rộng của right sidebar + khung Goni |
| **M-A / M-B / M-C** (đích khi rời) | **hiện** | **hiện** | theo logic hiện tại (**Chờ Q-02** nếu Goni đã mở trước đó) | không có | hiện | không áp dụng |

**Số đo (ĐO & GHI, dán vào Data; không phải tiêu chí pass theo px — GA-02):** ghi tại M-A cùng cỡ cửa sổ: `H_top` = chiều cao top bar, `W_rs` = chiều rộng right sidebar. Tại Hội thoại ghi: `Y_top` = mép trên khung Zalo Chat, `X_right` = khoảng cách mép phải vùng nội dung hội thoại tới mép phải viewport, chiều cao vùng danh sách, chiều cao vùng nội dung chat. Cách đo: DevTools → Elements chọn phần tử → Console `$0.getBoundingClientRect()` (hoặc overlay Layout). DevTools tách cửa sổ / Responsive, kiểm `innerWidth × innerHeight` (§3.2).

**Số đo phụ + khái niệm dùng trong case** (định nghĩa gốc ở **Quy ước 8** của `wiki/qa/test-cases/CR-KHONG-GIAN-HIEN-THI.md`; ở đây chỉ chép định nghĩa, không chép đoạn lệnh — đều ĐO & GHI, **không** phải tiêu chí pass theo px, GA-02):

| Ký hiệu | Đo ở đâu | Định nghĩa |
| --- | --- | --- |
| `Y_ndA` | M-A, cùng cỡ cửa sổ | Mép trên vùng nội dung M-A (ngay dưới top bar) |
| `H_ndA` | M-A, cùng cỡ | Chiều cao vùng nội dung M-A |
| `X_rA` | M-A, cùng cỡ | Khoảng cách mép phải vùng nội dung M-A tới mép phải viewport |
| `X_rGoni` | M-C **khi khung Goni/AI mở** | Khoảng cách mép phải vùng nội dung M-C tới mép phải viewport (gồm right sidebar + khung Goni) |
| `R_ZC` | Hội thoại | Bộ 4 số Top / Left / Width / Height của khung Zalo Chat ngoài cùng (khối chứa danh sách hội thoại + vùng nội dung hội thoại, **không** gồm thanh điều hướng trái); `Y_top` = Top của `R_ZC` |
| `W_list` | Hội thoại | Chiều rộng khối danh sách hội thoại |
| `W_nd` | Hội thoại | Chiều rộng vùng nội dung hội thoại |
| **R0 / R1** (bộ mốc) | Hội thoại, cùng cỡ cửa sổ | Bộ số đo (`R_ZC` + `Y_top` + `X_right`) lấy làm mốc trong một case; "bằng R0" = cùng giá trị sau khi làm tròn tới px |
| **"Vùng phía trên"** (AC-05) | — | Dải từ mép trên viewport (y = 0) tới y = `H_top` đo tại M-A cùng cỡ |
| **Bộ ghi rect** | Case hover `[KGHT_012]`, `[KGHT_022]`–`[KGHT_026]` | Lệnh Console ghi định kỳ (250 ms) 4 số của khung Zalo Chat trong lúc rê chuột; "`R_ZC` không đổi" = mọi dòng log bằng giá trị trước khi rê. Lệnh cụ thể + lưu ý dùng biến gán trước thay cho `$0` trong callback: **xem Quy ước 8** (không chép lại ở TP) |

**Cách kiểm "không gian tăng" (GA-02, so sánh tương đối, cùng cỡ cửa sổ):**
- Chiều cao: `Y_top` tại Hội thoại **nhỏ hơn** mép trên vùng nội dung tại M-A; không còn dải trống phía trên khung; khung Zalo Chat bắt đầu từ mép trên vùng hiển thị.
- Chiều rộng: `X_right` tại Hội thoại **nhỏ hơn** khoảng cách tương ứng tại M-A; vùng nội dung hội thoại kéo tới sát mép phải, không còn dải right sidebar. *(Chữ "sát mép phải viewport" tuyệt đối áp ở 8 case (+ 2 vế `[KGHT_003]`, `[KGHT_051]`) — **ĐÃ CHỐT (Hồng 21/12): giữ tuyệt đối theo chữ GA-02, không nới**, xem §5.4(a).)*
- Đối chiếu thêm bằng vùng khung đỏ ở ảnh Z04 (đính ảnh Z04 vào Evidence). Tài liệu không có số đo / mockup đích (Q-03) → **không** assert "đúng N px".
- **Giữ nguyên vị trí + kích thước khi hover (BR-05, AC-05)** là so sánh **bằng** (tự đối chiếu trước / trong / sau): bộ 4 số `Top/Left/Width/Height` của khung Zalo Chat **không đổi** ở cả ba thời điểm, cửa sổ không đổi.

### 3.5 Công cụ

| Công cụ | Dùng cho | Ghi chú |
| --- | --- | --- |
| DevTools (Elements, Console `$0.getBoundingClientRect()`, Toggle device toolbar) | Số đo §3.4; dựng cỡ W1–W8 | **Tách cửa sổ (undock) hoặc dùng Responsive** (DevTools dock làm viewport nhỏ hơn W); mở trước bước đo đầu tiên; kiểm viewport bằng `innerWidth × innerHeight`; ghi cách dựng vào Data |
| Quay video màn hình có đồng hồ, độ phân giải đủ để thấy nháy | Hover, tải lại, Back/Forward, resize liên tục, charter exploratory | Case "nháy hai thanh lúc tải" (Q-06 / GA-03) quay ≥ 60 fps nếu có thể |
| 2 Zalo đối tác P-01, P-02 (điện thoại / Zalo web) | Nhận tin ở AC-02, AC-06 | Thiếu → `Blocked (môi trường)` đúng bước nhận |
| Chrome profile sạch (hoặc xóa localStorage / cookie của trang) | Mọi case Goni | Trạng thái Goni có thể được lưu (Q-02) |
| Bàn phím (Tab / Shift+Tab) + DevTools → Accessibility tree | 3 case a11y nhóm B | |

### 3.6 Thứ tự chạy và trạng thái gốc (case đổi state tự dựng + tự khôi phục)

Trạng thái gốc mỗi case: đăng nhập U-ADMIN (hoặc U-STAFF), WS-KG, W1, zoom 100%, **khung Goni đóng ở M-C**, chưa chọn hội thoại. Case làm đổi state phải **khôi phục ở Postcondition** (case Fail / Blocked giữa chừng vẫn phải khôi phục).

1. **Chỉ đọc / bố cục** (không đổi dữ liệu, không mở Goni): P1-a, P1-c, P1-d, P1-e; P2 phần hai thanh khi chọn hội thoại không gửi tin.
2. **Goni** (đổi state giao diện — có thể được lưu, Q-02): P1-b, P2-c case Goni, P2-b case Goni; **mỗi case tự mở Goni ở M-C và đóng lại ở cuối**.
3. **Gửi / nhận tin** (đổi dữ liệu hội thoại; chỉ HT-01, HT-02, HT-11): P1-a (AC-02), P2-a.
4. **Đổi cỡ cửa sổ / zoom**: P2 AC-11 + charter — **luôn trả về W1 / zoom 100%** ở Postcondition.
5. **Exploratory charter** chạy sau cùng.
- Case cần **đăng xuất / đổi workspace** (nằm trên top bar bị ẩn): phải **rời Hội thoại** sang M-A / M-B trước (xem §7.2 X-3, X-4). KGHT **có** case đăng xuất / đổi workspace giữa chừng: `[KGHT_004]` (đổi workspace WS-KG ↔ WS-RONG, làm ở M-A), `[KGHT_005]` (đăng xuất U-STAFF, đăng nhập lại U-ADMIN — làm ở M-B), `[KGHT_009]`–`[KGHT_011]` (bước 1 dựng phiên mới: đăng xuất / đăng nhập lại U-ADMIN ở M-B), `[KGHT_066]` (đăng xuất, đăng nhập U-NOPERM — làm ở M-A, Chờ Q-05). Các case này tự trả về trạng thái gốc ở bước cuối (Quy ước 13 của file case).

## 4. Entry / Exit criteria

- **Entry (execution):** (không có FEAT → không có `deps.qa`)
  - Build có CR Z04 đã deploy lên env `*.gopany.test`; truy cập được **CSKH → Hội thoại**.
  - Seed §3 đã dựng: WS-KG (14 hội thoại đúng §3.3, HT-14 ≥ 60 tin), WS-RONG, U-ADMIN, U-STAFF (**có quyền vào M-A và M-C** — kiểm trước; không có thì ghi mục thay thế vào Data), U-NOPERM, P-01 / P-02 (hoặc mock), mục M-A / M-B / M-C đã xác nhận hiển thị hai thanh và M-C mở được Goni (Q-04).
  - **File + chuỗi seed cho case nhóm B:** (1) file ảnh **`KGHT-064-1.png`** — PNG **1920×1080, < 1 MB**, đặt trên máy test (dùng cho `[KGHT_064]`; tự tạo bằng ảnh chụp màn hình hoặc xuất ảnh đơn giản từ công cụ chỉnh ảnh, kiểm dung lượng trước khi gửi; tên file trùng nhãn tin gửi của case); (2) **chuỗi 300 ký tự liền, không khoảng trắng** (dùng cho `[KGHT_065]`, gửi kèm nhãn `KGHT-065-1`): tạo bằng cách gõ / lặp một ký tự cho đủ 300 (vd Console trình duyệt `'a'.repeat(300)` rồi copy kết quả) và kiểm độ dài = 300; không cần ghi nội dung đầy đủ vào TP / case.
  - Công cụ §3.5 sẵn sàng (thiếu công cụ cho case nhóm B → case đó NA kèm lý do).
  - Ghi số đo đối chứng trước lượt chạy, từng cỡ W dùng trong case: tại **M-A** — `H_top`, `W_rs`, `Y_ndA`, `H_ndA`, `X_rA` (W1–W4, và W7 / W8 nếu chạy `[KGHT_052]`); tại **M-C khi khung Goni/AI mở** — `X_rGoni` (định nghĩa §3.4; Quy ước 8 file case).
  - Test-DESIGN (case) shift-left, không chờ điều kiện trên.
- **Exit (sign-off):**
  - AC coverage = 100%: AC-01…AC-11 (từng vế `[n]`) và BR-01…BR-09 mỗi mục ≥ 1 case **không `Chờ`** (case `Chờ Q-nn` **KHÔNG tính phủ**; liệt kê riêng, chốt khi Q được trả lời). Phần chưa phủ chắc chắn: BR-02 vế "trạng thái mở/đóng Goni ở mục khác kế thừa" (Q-02), AC-08 phần Goni sau khi rời (Q-02), AC-11 ở cỡ `< 1220` (Q-01), biên quyền (Q-05).
  - Blocking severity pass = 100%; open critical defects = 0.
  - Evidence đầy đủ cho mọi case pass (ảnh toàn cửa sổ + video với case hover / điều hướng / tải lại / resize).
  - Case `Blocked (môi trường)` (thiếu đối tác Zalo) và `Chờ Q-nn` còn mở (7 case: Q-02 ×3, Q-01 ×3, Q-05 ×1) → ghi vào báo cáo sign-off là phần chưa phủ.
  - Mục (a) §5.4 đã chốt (Hồng 21/12); 2 mục **chưa chốt** còn lại (b), (c) (đặc biệt (c) Q-01 desktop `< 880`) phải có quyết định của BA trước sign-off (Hồng 21/12: giữ mặc định, gửi BA).
- *(Lưu ý: repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

## 5. Rủi ro / lane

- **Lane:** normal (2 flag: `regression-scope`, `flaky-risk`; **không hard gate**).
- **Hard gates chạm:** không có. Không chạm `data-integrity`, `security-test` (chỉ 1 case B biên quyền), `multi-tenant-isolation`, `cross-service-e2e`.

| Rủi ro | Xử lý trong plan |
| --- | --- |
| Không có bản "trước thay đổi" / số đo / mockup đích để đối chiếu AC-03 (Q-03) | GA-02: so tương đối với M-A cùng cỡ cửa sổ + ảnh Z04; ghi số đo vào Data, không fail theo px (§3.4) |
| Tên / đường dẫn các mục đích (M-A, M-B, M-C) chưa nêu trong tài liệu (Q-04, GA-05) | Seed ghi tên **giả định**, xác nhận khi chạy; quy tắc chọn mục (chỉ mục hiện hai thanh) |
| Khung Goni: trạng thái có được lưu giữa các lần vào / theo mục / qua tải lại không (Q-02) | Case Goni tự dựng + tự đóng, chạy profile sạch; vế kế thừa sau khi rời `Chờ Q-02`; **không** khẳng định Goni tự mở lại / không mở lại |
| "Desktop" kết thúc ở đâu (Q-01): ZRP vẫn hỗ trợ trang `< 880` | Case ở `>= 1220` khẳng định đầy đủ; `880–1219` / `< 880` ghi `Chờ Q-01` (2 case A `[KGHT_055]`, `[KGHT_056]` + bước zoom 200% của case B `[KGHT_067]`) — **không** đánh Chờ hàng loạt |
| Nháy hiện thoáng qua top bar / right sidebar lúc vào / tải lại / Back-Forward (Q-06) | GA-03: chỉ chấm trạng thái sau khi ổn định; 1 case B quay video để ghi nháy (nếu có) |
| Hover / resize / điều hướng nhanh là `flaky-risk` | Chờ ổn định trước khi đối chiếu; đo bằng 4 số rect trước / trong / sau; 1 charter exploratory |
| Chồng phạm vi với Z01 RPHT ở AC-09, AC-11 (sidebar Thông tin, resize) | Bảng ranh giới §7.3: KGHT chỉ khẳng định hai thanh vẫn ẩn + khung bám mép; không khẳng định sidebar / drawer / ngưỡng px |
| Gửi tin làm đổi thứ tự danh sách | Seed §3.3: không Expected nào dựa vào vị trí hội thoại; chọn theo tên |
| Thành phần nổi (toast, popup) bị che / cắt ở mép trên khi top bar ẩn (Q-08) | 2 case nhóm B ĐO & GHI; không khẳng định |

### 5.1 Hệ quả UX do BA chủ ý (không phải lỗi)

Trong Hội thoại user **không** đổi workspace, xem chuông, đổi ngôn ngữ, đăng xuất, mở Goni/AI, bấm nút hỗ trợ; BA đã loại trừ vị trí thay thế (`ZKG:51`). Case chỉ khẳng định các thành phần đó **không hiển thị**; thấy chúng ở Hội thoại mới là Fail.

### 5.2 Câu hỏi cần BA (Q) — 11 câu: 2 chặn nhóm, 9 không chặn, 0 chặn toàn cục

Q-01…Q-08 lấy từ intake §5 (căn cứ + xử lý tạm xem intake); **Q-09, Q-10 do planner bổ sung** từ việc dựng seed / Expected; **Q-11 do writer bổ sung ở Phase 3** (mã tạm Q-P1-01; nội dung đầy đủ ở intake mục "Q bổ sung từ Phase 3 (18/12)"). Cột "Xử lý / case" ghi **ID thực sau review** (file gộp 67 case; bảng dịch ID: `ID-MAP.md`).

| Q | Nội dung rút gọn | Mức | Xử lý / case `Chờ` |
| --- | --- | --- | --- |
| **Q-01** | "Desktop" kết thúc ở chiều rộng nào; cửa sổ thu rất nhỏ (AC-11) hai thanh vẫn ẩn hay đổi bố cục? ZRP dùng 880 / 1220 px | **Chặn nhóm** | `Chờ Q-01` ×3: 2 case A `[KGHT_055]` (W5 1100×800), `[KGHT_056]` (W6 860×700) + 1 bước (zoom 200%) của case B `[KGHT_067]`. Các cỡ W1–W4 (và W7, W8) khẳng định bình thường |
| **Q-02** | Goni đang mở ở mục A → vào Hội thoại → rời sang B / A: Goni có tự mở lại không; trạng thái lưu theo mục hay toàn cục, có qua tải lại không (`ZKG:80`, `:102`) | **Chặn nhóm** | `Chờ Q-02` ×3 case A: `[KGHT_037]` (AC-07 URL trực tiếp khi Goni đã mở ở phiên trước), `[KGHT_044]` (AC-08 Goni → quay về M-C), `[KGHT_045]` (AC-08 Goni → M-A rồi M-C). Vế "ẩn khi vào Hội thoại" khẳng định bình thường (P1-b) |
| Q-03 | Số đo / mockup đích; có bản tham chiếu trước thay đổi không | Không chặn | **GA-02** (so tương đối + ảnh Z04) |
| Q-04 | Tên / đường dẫn mục Hội thoại, "mục khác trong CSKH", "khu vực khác trong builder"; mục nào mở được Goni | Không chặn | **GA-05** (seed M-A / M-B / M-C §3.4, xác nhận khi chạy) |
| Q-05 | User không có quyền Hội thoại / chưa đăng nhập vào thẳng URL: màn đích có hiện hai thanh theo đích không | Không chặn | 1 case B `Chờ Q-05` (U-NOPERM): `[KGHT_066]` |
| Q-06 | Có chấp nhận nháy hiện thoáng qua hai thanh lúc tải; tiêu chí "không hiển thị" xét lúc nào | Không chặn | **GA-03**; 1 case B ĐO & GHI (quay video) |
| Q-07 | "Logic hiện tại" của sidebar Thông tin (AC-09) là trước hay sau CR responsive; ngưỡng tính theo cửa sổ hay vùng nội dung | Không chặn | **GA-04**; xem thêm Z01 Q-16 / GA-05; KGHT không khẳng định dạng sidebar / drawer / px |
| Q-08 | Toast / popup hệ thống khi hai thanh ẩn có hiện đúng vị trí, bị che / cắt mép trên không; user phải rời Hội thoại để đổi workspace / đăng xuất là chủ ý? | Không chặn | 2 case B ĐO & GHI ở P1, không Chờ |
| **Q-09** (planner) | **Thanh điều hướng trái** khi top bar ẩn: kéo lên sát mép trên cửa sổ hay giữ vị trí cũ (chừa dải trống)? Nó thuộc "khung Zalo Chat" hay là thành phần Gopany riêng? AC-03 "thêm chiều cao" tính cho khung nào? Ảnh Z04: thanh trái bắt đầu ngay dưới top bar, liền khối với danh sách | Không chặn | BR-09 chỉ khẳng định "hiển thị đủ 9 icon + dung lượng, không bị cắt / chồng, hoạt động"; **vị trí tuyệt đối** là 1 case B ĐO & GHI `[KGHT_059]`; `[KGHT_027]` chỉ khẳng định hiển thị đủ |
| **Q-10** (planner) | **Chọn một hội thoại** trong Hội thoại có đổi URL / tạo mục lịch sử trình duyệt không? (ảnh hưởng "hội thoại đang chọn kế thừa logic hiện tại" ở AC-07 và đích của Back/Forward ở AC-10). Z01 RPHT intake Q-11 cùng vấn đề (Back/Forward chat ↔ danh sách `< 880`) → **nên gửi BA chung** | Không chặn | Chuỗi lịch sử ở case AC-10 (`[KGHT_046]`, `[KGHT_047]`) **chỉ dựng bằng click điều hướng giữa mục**, không chọn hội thoại giữa chừng (tránh phụ thuộc Q-10); việc giữ hội thoại đang chọn sau tải lại (`[KGHT_035]`) chỉ ghi quan sát, Expected chỉ khẳng định bố cục — xem §5.4(b) |
| **Q-11** (writer, Phase 3) | BR-04 / AC-03: nếu logic hiện tại tính chiều rộng danh sách theo tỉ lệ khung Zalo Chat (hoặc kéo đổi được — Z01), khi right sidebar ẩn danh sách có rộng thêm không? Có cần so `W_list` trước / sau thay đổi cùng cỡ không (môi trường không có bản trước thay đổi — Q-03)? **Gửi BA cùng Q-03** | Không chặn | `[KGHT_017]`, `[KGHT_020]` chỉ so tương đối trong bản mới (`W_list`, `W_nd` hai lần đo bằng nhau; `X_right` nhỏ hơn `X_rA`), không Chờ |

**Q chặn toàn cục: 0** → không đánh Chờ hàng loạt. **Tổng case `Chờ` thực tế = 7** (A 5 · B 2): Q-02 ×3 (`[KGHT_037]`, `[KGHT_044]`, `[KGHT_045]`), Q-01 ×3 (`[KGHT_055]`, `[KGHT_056]`; `[KGHT_067]` bước 5), Q-05 ×1 (`[KGHT_066]`). *(Ước ban đầu 6 — chênh do bước zoom 200% của charter `[KGHT_067]` phụ thuộc Q-01.)*

### 5.3 Giả định (GA)

- **GA-01…GA-06: đã duyệt** (Hồng, 17/12) — dùng nguyên văn intake §6: GA-01 desktop + cỡ chính W1–W3 (+ W4 trong dải `>= 1220`); GA-02 so tương đối; GA-03 xét sau khi ổn định; GA-04 sidebar Thông tin theo bản build; GA-05 mục đích chọn lúc test; GA-06 Admin + Staff ở case đại diện.
- **GA mới: không đề xuất.** Các điểm phát sinh khi dựng seed (tiêu chí đo, thứ tự chạy, chuỗi lịch sử) đã giải bằng quy ước dựng seed / kỹ thuật kiểm ở §3 và bằng Q-09, Q-10 — không cần giả định mới làm căn cứ Expected.

### 5.4 Quyết định của Hồng — (a) ĐÃ CHỐT 21/12; (b), (c) chưa chốt

> **Cập nhật 21/12 (Hồng sau đợt 3):** (a) **ĐÃ CHỐT** — giữ tuyệt đối theo chữ GA-02, không nới. (b), (c): **Hồng 21/12: giữ mặc định, gửi BA** — "giữ mặc định" ≠ BA đã trả lời; nhãn vẫn **chưa chốt**, Q vẫn mở. Hiện trạng (b), (c) là cách file case đang viết *tạm*, không phải kết luận. Nguồn: `wiki/qa/reviews/REVIEW-CR-KHONG-GIAN-HIEN-THI.md` §8.

| # | Điểm cần chốt | Hiện trạng (chưa chốt) | Phương án | Ảnh hưởng |
| --- | --- | --- | --- | --- |
| (a) | **ĐÃ CHỐT (Hồng 21/12): giữ tuyệt đối theo chữ GA-02, không nới** (8 case + vế `[KGHT_003]`, `[KGHT_051]`; không sửa Expected). *Câu hỏi gốc:* **GA-02 "sát mép phải cửa sổ" tuyệt đối** có nới thành so tương đối không (review **SF-1**) | **8 case** đang khẳng định "sát mép phải viewport" tuyệt đối (số đã dịch theo ID-MAP sau review loop 0): `[KGHT_001]`, `[KGHT_013]`, `[KGHT_014]`, `[KGHT_015]`, `[KGHT_017]`, `[KGHT_020]`, `[KGHT_052]`, `[KGHT_053]`. Hai vế liên quan nếu Hồng muốn nới cả hai: `[KGHT_003]` (vế "mép phải không còn dải right sidebar") và `[KGHT_051]` (vế "mép dưới khung bám mép dưới viewport", chỉ đổi chiều cao). `[KGHT_018]`, `[KGHT_019]` **không còn** thuộc nhóm này (chỉ còn so mép dưới khối / `innerHeight` để đối chiếu, không có vế "sát mép phải"). Ảnh Z04 cho thấy khung ứng dụng có đệm cố định quanh viền → có thể Fail oan | **Giữ** chữ tuyệt đối của GA-02; hoặc **nới**: "không còn dải right sidebar + `X_right` nhỏ hơn `X_rA`, đệm còn lại (nếu có) ghi Data" (reviewer khuyến nghị nới, nhưng cần Hồng xác nhận vì "sát mép" là chữ của GA-02) | Sửa Expected 8 case (writer) nếu nới (+ vế `[KGHT_003]`, `[KGHT_051]` nếu nới cả hai); không đổi acCoverage |
| (b) | **AC-07 vế "hội thoại đang chọn"** (`[KGHT_035]`) giữ quan sát hay `Chờ Q-10` | `[KGHT_035]` Expected chỉ khẳng định bố cục; hội thoại đang chọn sau tải lại chỉ ghi quan sát (tài liệu chỉ nói "kế thừa logic hiện tại") | **Giữ quan sát** (reviewer khuyến nghị); hoặc đổi sang `Chờ Q-10` (Q-10 vẫn gửi BA chung Z01 Q-11) | Không đổi acCoverage (AC-07 vẫn có `[KGHT_033]`, `[KGHT_034]`, `[KGHT_036]`); đổi sang Chờ → tổng Chờ 8. **Hồng 21/12: giữ mặc định, gửi BA** (nhãn chưa chốt) |
| (c) | **Q-01: "desktop" có gồm `< 880` không** (cũng `880–1219`) | `[KGHT_055]`, `[KGHT_056]`, `[KGHT_067]` bước 5 giữ `Chờ Q-01`, không tính phủ | Chờ BA trả lời (Q chặn nhóm) | Không đổi điểm; **phải chốt trước sign-off** (Exit §4). **Hồng 21/12: giữ mặc định, gửi BA** (nhãn chưa chốt) |

### 5.5 Q gửi BA chung với Z01 RPHT

Q-10 (KGHT) cùng vấn đề Z01 Q-11 (Back/Forward / chọn hội thoại có đổi URL); Q-11 (KGHT) nên đi cùng Q-03. Chỉ ghi nhận — **không** đổi trạng thái Q, chưa có câu trả lời nào.

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/CR-KHONG-GIAN-HIEN-THI.md` (file gộp, 67 case `[KGHT_001]`–`[KGHT_067]`; part gốc `wiki/qa/test-cases/_parts-CR-KHONG-GIAN-HIEN-THI/CR-KHONG-GIAN-HIEN-THI-P1.md`, `…-P2.md`; bảng ID part → file gộp + dịch ID sau review: `wiki/qa/test-cases/_parts-CR-KHONG-GIAN-HIEN-THI/ID-MAP.md`)
- Review: `wiki/qa/reviews/REVIEW-CR-KHONG-GIAN-HIEN-THI.md` (loop 0, 18/12: total 91.33, gate pass)
- Test runs: `wiki/qa/test-runs/CR-KHONG-GIAN-HIEN-THI_*.md`
- Intake: `wiki/qa/intake/INTAKE-CR-KHONG-GIAN-HIEN-THI.md` (bảng mã §2, ảnh hưởng chéo §7, Q-01…Q-08 §5, GA-01…GA-06 §6)
- Nguồn: `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat.md` + `tailieu/outline-2026-12-17/anh/Z04-khong-gian.png`
- Liên quan cùng đợt: `wiki/qa/intake/INTAKE-CR-RESPONSIVE-HOI-THOAI.md` (Z01, chưa có TP) — ranh giới §7.3
- FEAT: không có (brief §1) — không tick §4.4

## 7. Chia part cho writer + ảnh hưởng chéo

**Số thực tế (thay cho ước ≈ 68 ban đầu):** P1 **31** case (A 28 · B 3) + P2 **35** case (A 27 · B 8) = **66** sau gộp; sau review loop 0 thêm 1 case Edge AC-09 (`[KGHT_050]`, SF-6) → **67** (A 56 · B 11 ≈ 16%; `Chờ` 7). Vẫn **2 part** (vượt trần ~55 case/part). Mỗi part **tự khai seed + tự dựng / tự khôi phục** trạng thái (P1 và P2 không dựa state do nhau để lại). Dải ID gốc của part (`KGHT_001…` / `KGHT_101…`) đã được orchestrator **renumber** liên tục khi gộp; **dải ID cuối cùng** theo bảng dịch ID trong `ID-MAP.md` (không dùng ID part).

| Part | Đường dẫn part | Phạm vi BR / AC | ID cuối cùng (file gộp) | Số thực | Seed dùng | Q / GA chính |
| --- | --- | --- | --- | ---: | --- | --- |
| **P1** — Ẩn hai thanh + Goni mở trước + không gian + hover + thanh điều hướng trái | `wiki/qa/test-cases/_parts-CR-KHONG-GIAN-HIEN-THI/CR-KHONG-GIAN-HIEN-THI-P1.md` | BR-01 · BR-02 (vế ẩn khi vào) · BR-03 · BR-04 · BR-05 · BR-09 · AC-01 · AC-02 · AC-03 · AC-04 · AC-05 | A `[KGHT_001]`–`[KGHT_028]` · B `[KGHT_057]`–`[KGHT_059]` | **31** (A 28 · B 3) | WS-KG, WS-RONG, HT-01/02/11/14, M-A/M-B/M-C, W1–W3, U-ADMIN, U-STAFF, P-01/P-02 | GA-01, 02, 05, 06 · Q-03, Q-04, Q-08, Q-09, Q-11 (không Chờ) |
| **P2** — Suốt thời gian ở Hội thoại + URL / tải lại + rời / quay lại / Back-Forward + sidebar Thông tin + resize + nhóm B (a11y, regression, exploratory) | `wiki/qa/test-cases/_parts-CR-KHONG-GIAN-HIEN-THI/CR-KHONG-GIAN-HIEN-THI-P2.md` | BR-06 · BR-07 · BR-08 · BR-02 (vế kế thừa, `Chờ`) · AC-06 · AC-07 · AC-08 · AC-09 · AC-10 · AC-11 | A `[KGHT_029]`–`[KGHT_056]` (gồm `[KGHT_050]` mới) · B `[KGHT_060]`–`[KGHT_067]` | **35** lúc gộp → **36** sau review (A 28 · B 8) | WS-KG, HT-01/02/03…14, M-A/M-B/M-C, W1–W8, U-ADMIN, U-STAFF, U-NOPERM, P-01/P-02 | GA-01, 03, 04, 05, 06 · **Q-01 (Chờ ×3), Q-02 (Chờ ×3), Q-05 (Chờ ×1)**, Q-06, Q-10 |

### 7.1 Phân bổ chi tiết ước lượng (để writer bám, không phải danh sách case)

> Ước lượng lúc lập plan (giữ làm lịch sử thiết kế); **số thực + ID** xem bảng trên và `ID-MAP.md`. Ngưỡng "≥" ở bảng phủ cuối mục đã chỉnh khớp thực tế sau review.

**P1 (~33):**
- **P1-a — BR-01 / AC-01 / AC-02 (~11):** AC-01[1] top bar 5 thành phần ẩn (từng thành phần: chọn workspace, Hướng dẫn nhanh, ngôn ngữ, chuông, avatar) · right sidebar 2 thành phần ẩn (icon Goni, nút hỗ trợ) + tiêu đề không có + không dải trống (đối chiếu khung đỏ ảnh Z04) · trạng thái "chưa chọn hội thoại" hiện theo logic hiện tại · AC-01[2] WS-RONG · AC-01 với U-STAFF (GA-06) · AC-02[1] cá nhân HT-01 (xem + gửi / nhận tin) · AC-02[2] nhóm HT-11 · BR-01 vế 2: M-A, M-B, M-C hiện đủ hai thanh (3 case, dùng làm đối chứng + ghi `H_top`, `W_rs`) · ma trận cỡ W1 / W2 / W3 (chưa chọn → hai thanh ẩn ở cả ba).
- **P1-b — BR-02 / AC-04 (~4):** Goni mở ở M-C → vào Hội thoại qua thanh điều hướng · Goni mở ở M-A (nếu M-A mở được Goni, Q-04; không thì NA kèm lý do) · chiều rộng vùng nội dung hội thoại **bằng nhau** dù Goni mở hay đóng trước khi vào (hai lần đo, cùng cỡ) · Goni mở ở W3 (khung Goni rộng nhất so với cửa sổ). Vế Goni sau khi rời → P2 (`Chờ Q-02`).
- **P1-c — BR-03 / BR-04 / AC-03 (~7):** `Y_top` nhỏ hơn M-A · `X_right` nhỏ hơn M-A · danh sách dùng thêm chiều cao · nội dung chat + vùng soạn tin dùng thêm chiều cao (HT-14) · chiều rộng danh sách **không đổi** khi right sidebar ẩn (so Goni mở / đóng — BR-04 vế kế thừa) · không còn dải trống tiêu đề (BR-05 vế "bỏ không gian") · lặp ở 3 cỡ W1–W3.
- **P1-d — BR-05 / AC-05 (~6):** hover 5 điểm (trái = chỗ chọn workspace, giữa, phải = Hướng dẫn nhanh / chuông / avatar) vào / trong / ra, khi chưa chọn · cùng 5 điểm khi đang mở HT-01 · rê lên mép trên viewport (y = 0), rời hẳn cửa sổ qua cạnh trên rồi vào lại · hover vùng right sidebar cũ (`[KGHT_012]`) — **kiểm "không bật lại" theo BR-01 "ẩn toàn bộ"** (icon Goni / nút hỗ trợ không hiện lại); **không phải tính năng hover** và không thuộc OOS "hover để bật lại" của §1 (`ZKG:50`); Trace chỉ BR-01 · hover khi Goni đã mở trước khi vào · hover khi đang gõ dở trong ô soạn tin HT-11 (nội dung + focus giữ nguyên). Mỗi case ghi bộ 4 số rect trước / trong / sau.
- **P1-e — BR-09 (~2):** thanh điều hướng trái hiển thị đủ icon + dung lượng, không bị cắt / chồng ở W1–W3 · điều hướng hoạt động: icon Hội thoại (đang chọn) không đổi bố cục, sang M-B rồi quay lại. **Nhóm A** (BR không có AC riêng).
- **P1-B (3, nhóm B):** toast / thông báo hệ thống khi hai thanh ẩn (Q-08, ĐO & GHI) · popup / modal trong Zalo Chat (vd popup "Nhắn tin", sidebar Thông tin) hiển thị đủ, không cắt ở mép trên (Q-08) · vị trí tuyệt đối thanh trái (Q-09, ĐO & GHI).

**P2 (~35):**
- **P2-a — BR-06 / AC-06 (~4):** chuyển lần lượt cá nhân → nhóm → cá nhân → nhóm khác (≥ 6 lần, chọn theo tên HT-03…HT-13) · như trên khi Goni đã mở trước khi vào (Goni / tiêu đề không hiện lại) · gửi + nhận tin (HT-01, HT-11) khi đang ở Hội thoại: hai thanh không hiện, bố cục không đổi · chọn hội thoại từ vùng danh sách đã cuộn xuống (HT-13).
- **P2-b — BR-07 / AC-07 (~5, + 1 B):** URL trực tiếp tới Hội thoại (tab mới, đã đăng nhập) khi chưa chọn · tải lại (F5) khi chưa chọn · tải lại khi đang mở HT-01 (Expected chỉ bố cục; hội thoại đang chọn là ĐO & GHI theo logic hiện tại) · tải cứng (Ctrl+Shift+R) khi đang mở nhóm HT-11 · URL trực tiếp sau khi Goni đã mở ở phiên trước (**`Chờ Q-02`**).
- **P2-c — BR-08 / AC-08 / AC-10 (~10):** AC-08[1] Hội thoại → M-A hiện đủ hai thanh · [2] → M-B · [2] → M-C · [3] quay lại từ M-A: hai thanh + Goni + tiêu đề ẩn, Zalo Chat dùng phần giải phóng · [3] quay lại từ M-C · vòng lặp Hội thoại → M-A → Hội thoại → M-B → Hội thoại → M-C → Hội thoại × 3 (U-STAFF, GA-06) · Goni mở ở M-C → Hội thoại → rời M-C (**`Chờ Q-02`**) · Goni mở ở M-C → Hội thoại → rời M-A (**`Chờ Q-02`**) · AC-10 Back rồi Forward giữa Hội thoại và M-A · AC-10 chuỗi Hội thoại → M-A → M-B rồi Back, Back, Forward, Forward (đích Hội thoại → bố cục mới; đích khác → hiện lại hai thanh).
- **P2-d — AC-09 (~2):** mở / đóng sidebar Thông tin hội thoại ở cá nhân HT-01 và nhóm HT-11 tại W1 (`>= 1220`) — chỉ khẳng định sidebar mở / đóng được, vùng chat điều chỉnh, hai thanh vẫn ẩn (GA-04).
- **P2-e — AC-11 (~6):** giảm chiều cao W1 → W1-cao → W1 · giảm chiều rộng W1 → W3 · đổi cả cao + rộng W1 → W4 (biên `>= 1220`) → W2 · W5 1100×800 (**`Chờ Q-01`**) · W6 860×700 (**`Chờ Q-01`**) · tăng lại về W1. Mỗi lần: Zalo Chat co giãn bám mép dưới + mép phải viewport, hai thanh + Goni + tiêu đề vẫn ẩn.
- **P2-B (8, nhóm B):** nháy hai thanh lúc vào / tải lại / Back-Forward (Q-06, quay video ĐO & GHI) · a11y ×3 (Tab / Shift+Tab không rơi vào thành phần ẩn; tiêu đề "Quản lý tin nhắn" + nút ẩn không có trong cây truy cập; thứ tự focus thanh trái → danh sách) · regression ×2 (chức năng chat gửi / nhận / trình xem ảnh toàn màn hình trong bố cục mới; G036 smoke: danh sách + khung chat không tràn ngang) · biên quyền U-NOPERM vào URL Hội thoại (**`Chờ Q-05`**) · **charter exploratory 30 phút** (hover nhanh / chậm, kéo cửa sổ liên tục, nhiều tab, Back/Forward nhanh, zoom 125% / 150% / 200% — zoom làm `innerWidth` dưới 1220 thì ghi `Chờ Q-01`).

**Bảng phủ AC / BR → part (kiểm Exit):**

| Mục | Part | Case không `Chờ` ≥ | Case thực (ID file gộp) | Ghi chú |
| --- | --- | ---: | --- | --- |
| AC-01 [1][2] | P1 | 6 | `[KGHT_001]`–`[KGHT_006]` | [2] `[KGHT_004]` dùng WS-RONG |
| AC-02 [1][2] | P1 | 2 | `[KGHT_007]`, `[KGHT_008]` | |
| AC-03 | P1 | 6 | `[KGHT_016]`–`[KGHT_021]` | GA-02; hạ từ 7 (review §7) |
| AC-04 | P1 | 3 | `[KGHT_013]`–`[KGHT_015]` | hạ từ 4 (review §7) |
| AC-05 | P1 | 5 | `[KGHT_022]`–`[KGHT_026]` | hạ từ 6; `[KGHT_012]` tính vào BR-01 (review §7) |
| AC-06 | P2 | 4 | `[KGHT_029]`–`[KGHT_032]` | |
| AC-07 [1][2] | P2 | 4 | `[KGHT_033]`–`[KGHT_036]` | + 1 `Chờ Q-02` (`[KGHT_037]`) |
| AC-08 [1][2][3] | P2 | 6 | `[KGHT_038]`–`[KGHT_043]` | + 2 `Chờ Q-02` (`[KGHT_044]`, `[KGHT_045]`) |
| AC-09 | P2 | 3 | `[KGHT_048]`–`[KGHT_050]` | GA-04; nâng từ 2 (thêm Edge `[KGHT_050]`, SF-6) |
| AC-10 | P2 | 2 | `[KGHT_046]`, `[KGHT_047]` | chuỗi dựng bằng click điều hướng (Q-10) |
| AC-11 | P2 | 4 | `[KGHT_051]`–`[KGHT_054]` | + 2 `Chờ Q-01` (`[KGHT_055]`, `[KGHT_056]`) |
| BR-01 vế 2 | P1 | 3 | `[KGHT_009]`–`[KGHT_011]` | M-A / M-B / M-C |
| BR-09 | P1 | 2 | `[KGHT_027]`, `[KGHT_028]` | nhóm A |

### 7.2 Ảnh hưởng chéo (brief §3) — CHỈ báo, không sửa file khác

Bổ sung / xác minh lại intake §7 bằng grep `wiki/qa/test-cases/` (loại danh sách cấm §5):

| # | Nơi | file:dòng | Ảnh hưởng | Đề nghị cho Hồng |
| --- | --- | --- | --- | --- |
| X-1 | **Z01 RPHT** (cùng đợt, chưa có TP) | `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại.md:58, :153-154` (AC-23, AC-24) · `wiki/qa/intake/INTAKE-CR-RESPONSIVE-HOI-THOAI.md:169` (X4), `:184` (GA-01), `:188` (GA-05), `:158` (Q-16) | Chồng ở AC-23 / AC-24 ≈ ZKG AC-01; AC-26 / AC-30 / AC-31 ≈ ZKG AC-11; ZRP:110 sidebar / drawer ≈ ZKG:103 (AC-09) | Dùng bảng ranh giới §7.3 khi lập TP Z01 để khỏi nhân đôi |
| X-2 | `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md:19, :48, :65, :220, :223` | Spec gọi màn là "Quản lý tin nhắn" và vẽ bố cục lọc "dưới tiêu đề Quản lý tin nhắn"; ZKG BR-05 bỏ tiêu đề → mô tả G020 **chưa cập nhật** (không phải thiếu file). `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md`: grep "Quản lý tin nhắn" = 0 → case Z05 không khẳng định tiêu đề | Không cần sửa case; báo BA cập nhật G020 |
| X-3 | `wiki/qa/test-cases/NR-TIM-NHOM-CHUNG.md:109` (**[TNCH_071]** bước 2) và `:266` (**[TNCH_196]** bước 2) | Bước "chọn workspace … tại bộ chọn workspace" khi đang ở Zalo Chat. **Bộ chọn workspace nằm trên top bar bị ẩn trong Hội thoại** (`ZKG:67`, ảnh Z04) → tester phải rời Hội thoại (M-A / M-B), đổi workspace, rồi vào lại. [TNCH_196] có ràng buộc "trong vòng 30 giây" → cần bấm giờ cả thao tác rời / vào. **[TNCH_070]** (`:108`) chọn workspace **trước** khi mở Zalo Chat → không ảnh hưởng | Expected không đổi, chỉ đổi cách thực thi; ghi PC khi chạy |
| X-4 | `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md:215` (bước đăng xuất U-ADM), `:228` (đăng xuất / đăng nhập lại), `:338` · `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md:170`, `:231` (đăng xuất giữa case) | Giả định nút đăng xuất ở menu avatar trên top bar (`ZKG:67` "tài khoản") → ẩn trong Hội thoại → phải rời Hội thoại sang mục khác để đăng xuất. `wiki/qa/test-cases/G034.md:34` (tab Phân công hội thoại thuộc Thiết lập hội thoại → vẫn có top bar) **không ảnh hưởng**; `G033.md:100` chưa rõ màn | Chỉ ảnh hưởng thao tác; Expected không đổi. Xác nhận vị trí đăng xuất với BA (Q-08) |
| X-5 | `wiki/qa/features/G036/04-testcases.md:12, :95-96` ([G036_53], [G036_54]), G036_141…145 | PC "khung chat rộng 1600 / 640 px": khung chat nay **rộng hơn** ở cùng cửa sổ vì right sidebar ẩn → cách dựng PC (kích thước khung) cần tính lại theo viewport − thanh trái − danh sách (− sidebar Thông tin). Nội dung G036 giữ hiệu lực (Z04 chỉ đổi phần bao ngoài, `ZKG:71`) | Không sửa; ghi PC khi chạy lại G036; dùng 1 case smoke nhóm B (P2) |
| X-6 | `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md:62, :71-73` ([TBCH_30]) | "Chuông trong web" nằm trên top bar → **không quan sát được khi đang đứng ở Hội thoại**. [TBCH_30] đặt B ở "màn khác" (S3) nên không ảnh hưởng; TBCH chủ yếu là Workflow chat web (không phải CSKH → Hội thoại) | Khả năng thấp — Hồng xác nhận Workflow chat không nằm trong CSKH → Hội thoại |
| X-7 | `wiki/qa/test-cases/G028_TESTCASES.md:90, :103-104` | "icon chuông panel phải" (G028) là chuông tắt thông báo hội thoại trong panel — **không phải** chuông trên top bar → false-positive, không ảnh hưởng | Không |
| X-8 | grep `Quản lý tin nhắn` (loại "…mẫu") trong `wiki/qa/test-cases/`: 0; `top bar|right sidebar|AI Assistance|Goni/AI`: 0 | Không case hiện hữu nào bị ZKG **lật** (khớp intake X-3) | Không |

### 7.3 Ranh giới KGHT ↔ RPHT (Z01) — để khỏi trùng phạm vi responsive

| Chủ đề | KGHT (Z04) khẳng định | RPHT (Z01) khẳng định — **KGHT không viết** |
| --- | --- | --- |
| Vào khu vực Hội thoại | Top bar / right sidebar / Goni / tiêu đề ẩn; Zalo Chat dùng phần giải phóng (AC-01, AC-02, AC-04) | Bố cục theo chiều rộng trang: `>= 880` danh sách + chat, `< 880` chỉ chat / chỉ danh sách + icon quay lại (AC-23, AC-24, BR-01, BR-02, BR-20) |
| Resize cửa sổ | Hai thanh + Goni + tiêu đề **vẫn ẩn**; khung Zalo Chat bám mép trên / phải / dưới viewport (AC-11) | Ngưỡng 880 / 1220 px, ẩn / hiện danh sách, tự ẩn thanh Thông tin, giữ vị trí cuộn / nội dung soạn (BR-02…BR-04, BR-07, BR-09, BR-13, BR-17, BR-18; AC-03…AC-11, AC-16…AC-20, AC-27, AC-28) |
| Sidebar Thông tin hội thoại | Mở / đóng được, **hai thanh Gopany vẫn ẩn** (AC-09, GA-04); chỉ kiểm ở `>= 1220` | Dạng sidebar vs drawer, chiều rộng cố định, chặn kéo resize, backdrop, chặn cuộn nền (BR-05, BR-06, BR-10…BR-12, BR-19) |
| Truncate, tin nhắn / soạn tin khi hẹp, zoom, giảm chiều cao | Không | AC-25, AC-26, AC-30, AC-31 |
| Top bar / thanh điều hướng chung | BR-01 / BR-05 / BR-09 là của KGHT | ZRP:58 loại trừ "cơ chế ẩn / hiện top bar" → khớp, không chồng |
| Back/Forward, URL, tải lại | AC-07, AC-10 (giữa Hội thoại và mục khác) | Q-11 của Z01 (Back/Forward chat ↔ danh sách ở `< 880`) — chung với Q-10 của KGHT |
| Vênh | ZKG:103 ("điều chỉnh vùng chat theo logic hiện tại") | **Z01 ưu tiên khi vênh** (Z01 GA-05): drawer `< 1220` giữ nguyên bố cục chat; KGHT chỉ kiểm ở `>= 1220` nên không mâu thuẫn |

### 7.4 Lưu ý khi giao writer (kể cả bài học brief §8)

1. **Trace:** đúng mã gốc `CR-01`, `BR-01…BR-09`, `AC-01…AC-11`, thêm `GA-nn` sau BR/AC; trích nguồn `ZKG:<dòng>`. BR-09 và các vế BR không có AC riêng → nhóm A (Expected khẳng định đúng chữ tài liệu, Trace ghi BR).
2. **Tự kiểm trước khi trả (lỗi hay gặp nhất ở review đợt 1):** case nhắc `GA-nn` ở Expected / Note → Trace **phải có** GA đó; vế tài liệu đã khẳng định **không** được đẩy vào ĐO & GHI nhóm B; mỗi case nhóm A có `Evidence:` ở Note; nhóm B có `Ưu tiên` + "Loại: QA bổ sung"; Expected đánh số theo bước của Steps; cột Error Code để trống.
3. **Expected phải tính được từ seed:** dùng **bảng tra §3.4** (màn × thành phần hiện / ẩn) và tên cụ thể HT-nn, M-A/B/C, W1–W6, U-*; không viết "các thành phần liên quan" hay "bố cục hợp lý". Không Expected nào dựa vào vị trí hội thoại trong danh sách.
4. **"Không gian tăng" = so sánh tương đối** (GA-02): nêu rõ "nhỏ hơn / bằng" và đối tượng so (M-A, cùng cỡ), kèm ảnh Z04; **không** assert số px. "Giữ nguyên khi hover" = bộ 4 số rect **bằng** nhau ba thời điểm.
5. **Chờ theo phần, không hàng loạt:** chỉ 7 case `Chờ` (Q-02 ×3, Q-01 ×3 gồm 1 bước zoom 200% ở nhóm B, Q-05 ×1), Note "KHÔNG tính phủ". Phần còn lại viết khẳng định theo GA đã duyệt. Không tự chọn cách hiểu Goni tự mở lại / không mở lại.
6. **Hai thanh ở mục đích:** M-A / M-B / M-C hiện hai thanh (§3.4); không viết case "Goni tự mở lại ở mục đích" nếu chưa có Q-02.
7. **Case Goni** tự mở ở M-C + tự đóng ở Postcondition, dùng profile sạch; case có cỡ cửa sổ khác W1 phải trả về W1 ở Postcondition.
8. **Quan sát hover / tải lại / điều hướng:** quay video, chờ **ổn định** trước khi đối chiếu (GA-03); nháy thoáng qua chỉ ghi Note, không Fail (trừ case B Q-06 chỉ ĐO & GHI).
9. **Không viết case cho OOS** (`ZKG:48-51`): mobile, mục khác trong builder, bật lại hai thanh, vị trí thay thế. **Không viết lại** hành vi Z01 (§7.3), G036, G020.
10. **Không độn case:** mỗi case một lý do riêng; không lặp 5 điểm hover ở cả hai trạng thái nếu một ma trận đủ; không lặp ma trận cỡ W1–W3 ở nhiều AC (chỉ AC-01 / AC-03 / AC-11 có biến thể cỡ).
11. **Case bảo mật** (biên quyền Q-05): mô tả bằng lời, không payload. **Danh sách cấm brief §5** vẫn áp dụng (không nạp `qa-testcase-mobile`; không đọc file cấm).
12. Part phải tự kiểm bằng script tạm ở **thư mục con riêng** trong scratchpad (`/tmp/claude-1001/s/010774706121/scratchpad/<việc>_KGHT/`), không ghi ở gốc.

## Lịch sử
- 2026-12-18 tạo mới (qa-test-planner, Phase 2, run OUTLINE-1712 đợt 3). Dùng nguyên GA-01…GA-06 đã duyệt; không đề xuất GA mới; bổ sung Q-09 (vị trí thanh điều hướng trái), Q-10 (chọn hội thoại có đổi URL / lịch sử, nên gửi chung Z01 Q-11). Ước ≈ 68 case, 2 part. Xác minh thêm ảnh hưởng chéo: [TNCH_071], [TNCH_196] (bộ chọn workspace), các bước đăng xuất ở CRNR-BO-LOC-HOI-THOAI / NR-DA-XEM-TIN-GUI, PC khung chat G036.
- 2026-12-18 đồng bộ sau Phase 3 + review loop 0 (qa-test-planner, run OUTLINE-1712 đợt 3): §3.4 thêm số đo phụ (`Y_ndA`, `H_ndA`, `X_rA`, `X_rGoni`, `R_ZC`, `W_list`, `W_nd`), bộ mốc R0/R1, "vùng phía trên", bộ ghi rect (trỏ Quy ước 8); §3.2 thêm W7 1440×1080, W8 1280×1080 (`[KGHT_052]`) + DevTools undock / Responsive + kiểm `innerWidth × innerHeight` (cũng §3.5); §3.1 / §4 Entry: U-STAFF vào được M-A, M-C; ghi `Y_ndA`, `H_ndA`, `X_rA`, `X_rGoni`; seed `KGHT-064-1.png` + chuỗi 300 ký tự; §3.6 sửa câu sai về đăng xuất (`[KGHT_004]`, `[KGHT_005]`, `[KGHT_009]`–`[KGHT_011]`, `[KGHT_066]`); §1 ↔ §7.1 P1-d thống nhất hover dải right sidebar cũ = "không bật lại" (BR-01); §5.2 thêm Q-11, Chờ 7 (Q-02 ×3, Q-01 ×3, Q-05 ×1), §7.4 mục 5 "7 case Chờ"; §7 số thực P1 31 + P2 35 = 66 → 67 sau review, dải ID cuối theo ID-MAP, ngưỡng AC-03 ≥ 6 / AC-04 ≥ 3 / AC-05 ≥ 5 / AC-09 ≥ 3; thêm §5.4 "CẦN Hồng quyết (chưa chốt)": (a) GA-02 "sát mép" tuyệt đối (SF-1), (b) AC-07 `[KGHT_035]`, (c) Q-01 desktop `< 880` — **cả 3 chưa chốt**, không đổi case / GA.
- 2026-12-18 SF-8 re-review: cập nhật §5.4(a) theo số case thực (8 case "sát mép phải viewport" `[KGHT_001]`, `[KGHT_013]`–`[KGHT_015]`, `[KGHT_017]`, `[KGHT_020]`, `[KGHT_052]`, `[KGHT_053]`; vế `[KGHT_003]`, `[KGHT_051]` nếu nới cả hai; `[KGHT_018]`, `[KGHT_019]` bỏ khỏi nhóm); nhãn "CẦN Hồng quyết (chưa chốt)" giữ nguyên, chưa chốt.
- 2026-12-21 ghi quyết định Hồng sau đợt 3 (qa-orchestrator): §5.4(a) + §3.4 chuyển "chưa chốt" → **ĐÃ CHỐT (Hồng 21/12): giữ tuyệt đối theo chữ GA-02, không nới** (8 case + vế `[KGHT_003]`, `[KGHT_051]`); §5.4(b), (c): ghi "Hồng 21/12: giữ mặc định, gửi BA", giữ nhãn chưa chốt (Q vẫn mở); §4 Exit đồng bộ (còn 2 mục chưa chốt). Không sửa case / intake / review; không git.
