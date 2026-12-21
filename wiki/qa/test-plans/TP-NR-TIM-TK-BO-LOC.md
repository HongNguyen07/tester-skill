---
id: TP-NR-TIM-TK-BO-LOC
feature: NR-TIM-TK-BO-LOC   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-21
status: Ready   # Draft | Ready | Executing | Signed-off — Phase 3 xong 21/12 (file case gộp 90 case, review loop 0 = 94.00 pass); chưa thực thi
lane: high-risk   # đã xác nhận Hồng 21/12 (brief OUTLINE-2112 §5 mục 1) — hard gate security-test
caseCode: TKBL
sourcePrefix: ZTB:
---

# TP-NR-TIM-TK-BO-LOC: Test Plan — Tìm kiếm + chấm trạng thái trong bộ chọn tài khoản của bộ lọc hội thoại (Zalo Chat, N2)

> Nguồn AC/BR = `wiki/qa/intake/INTAKE-NR-TIM-TK-BO-LOC.md` §2 (mã NR-01/02, BR-01…BR-08 — BR-07/08 do intake gán, NOTI-01, AC-01…AC-08, UF-01) + tài liệu gốc `tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung tìm kiếm trong bộ chọn tài khoản của bộ lọc hội thoại.md` (Approved, updatedAt 2026-12-21T02:13Z; trích `ZTB:<dòng>`) + ảnh `tailieu/outline-2026-12-21/anh/N2-bo-chon-tai-khoan.png` (khối "LỌC HỘI THOẠI THEO THẺ": ô "Tìm thẻ…", thẻ "Thẻ mẫu", trigger "Tài khoản Demo A ▴"; danh sách xổ xuống: ô "Tìm kiếm tài khoản" trên cùng → "Tất cả tài khoản" (không chấm) → "Tài khoản Demo A" (đang chọn, nền xanh nhạt, chấm xanh) → "Tài khoản Demo B" (chấm đỏ) → "Tài khoản Demo C" (chấm xanh); chấm căn phải; **trigger không có chấm** — Q-14).
> Brief: `wiki/qa/features/OUTLINE-2112/_brief-orchestrator.md` (§5 quyết định Hồng ĐÃ CHỐT 21/12) + `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (§1, §3, §4, §5 danh sách cấm, §6, §8).
> **Lane high-risk — Hồng đã xác nhận 21/12/2026:** intake ghi 3 flag (`security-test`, `regression-scope`, `flaky-risk`) = `normal` theo số đếm; nâng `high-risk` hard gate `security-test` theo tiền lệ Z05 (cùng control "ô Tài khoản" trong Phân loại) + BR-01 không nhắc "trong quyền xem". Hệ quả: bắt buộc nhóm **security** + **exploratory** (charter) + a11y (nhẹ, nhóm B) + regression; Phase 2–3 shift-left.
> **Duyệt GA:** Hồng đã duyệt toàn bộ **GA-01…GA-07** (brief OUTLINE-2112 §5 mục 2) → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định; Q liên quan vẫn gửi BA. Case phụ thuộc Q chặn cục bộ: viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ".

## 1. Scope

- **FEAT:** Không có FEAT spine — `NR-TIM-TK-BO-LOC (N2)` — trong danh sách xổ xuống chọn tài khoản Zalo của khối "Lọc hội thoại theo thẻ" (= ô **Tài khoản** trong popup **Phân loại ▾** của Z05, GA-04): (1) thêm ô "Tìm kiếm tài khoản" tìm theo **tên** real time (NR-01, `ZTB:34`); (2) thêm **chấm trạng thái kết nối** sau tên từng tài khoản — xanh = đang kết nối, đỏ = ngắt kết nối; "Tất cả tài khoản" không chấm (NR-02, `ZTB:35`, `ZTB:46`). Không đổi API lọc hội thoại, không đổi quyền (`ZTB:39`).
- **In scope (QA black-box)** — test depth high-risk, web desktop (Zalo Chat, `*.gopany.test`):
  - Thành phần UI (BR-07, BR-08, NR-01, NR-02): ô tìm nằm **phía trên** "Tất cả tài khoản", icon + placeholder "Tìm kiếm tài khoản", Required = Không, mặc định trống; chấm tròn sau tên căn phải, xanh / đỏ, "Tất cả tài khoản" không chấm, chấm có ở cả danh sách đầy đủ lẫn kết quả tìm.
  - Mở bộ chọn / khôi phục / phạm vi danh sách (BR-01, BR-02; AC-01): mỗi lần mở ô trống + đánh dấu giá trị đang áp dụng; ô trống (kể cả toàn khoảng trắng) → "Tất cả tài khoản" đứng đầu + toàn bộ tài khoản; nhập 1 ký tự khác khoảng trắng → ẩn "Tất cả tài khoản"; tài khoản **ngắt kết nối có trong danh sách**; cuộn theo hành vi hiện tại; tìm áp dụng trên **toàn bộ** danh sách kể cả dòng chưa cuộn tới.
  - So khớp tên (BR-03, NR-01; AC-02): trim, gộp khoảng trắng, bỏ dấu câu / ký tự đặc biệt, không phân biệt hoa-thường và dấu (GA-02: hai chiều + `đ ≡ d`), khớp ở đầu / giữa / cuối tên, **đảo thứ tự không khớp**, **không liền nhau không khớp**.
  - Ngưỡng 2 ký tự chữ/số + NOTI-01 (BR-04; AC-03): `a`, `a@`, `@@`, `an`, hai ký tự cách nhau bởi khoảng trắng, chữ số; chưa đủ ngưỡng → chỉ NOTI-01 (GA-03).
  - Cập nhật kết quả (BR-05; AC-04, AC-08): không khớp → NOTI-01 [2]; xóa hết / toàn khoảng trắng → khôi phục đúng thứ tự ban đầu; đổi từ khóa liên tiếp, kết quả cũ không ghi đè (race).
  - Hiển thị trạng thái + thứ tự (NR-02, BR-08, BR-01, BR-05; AC-05): A (kết nối) trước B (ngắt) trước và sau khi tìm; chấm xanh / đỏ; "Tất cả tài khoản" không chấm.
  - Áp dụng lựa chọn (BR-06, UF-01 bước 3 / 3a / 3b; AC-06, AC-07): gõ / sửa / xóa chỉ cập nhật danh sách trong bộ chọn, **chọn** mới áp dụng bộ lọc; còn 1 kết quả vẫn chờ user chọn; bấm ra ngoài giữ giá trị cũ; thẻ đang chọn tiếp tục áp dụng; chọn tài khoản ngắt kết nối; chéo hội thoại đang mở (Z05 AC-08).
  - **Security (hard gate, `GA-01`):** nhân sự giới hạn quyền không thấy tài khoản ngoài quyền trong danh sách **và** trong kết quả tìm (kể cả từ khóa khớp đúng tên), không chọn được tài khoản ngoài quyền bằng can thiệp tham số request, không thấy tên tài khoản của workspace khác, đổi user trong cùng trình duyệt / tải lại không lộ (§5.3).
  - Phủ định ngoài phạm vi (`ZTB:26-27`): không tìm theo SĐT; không có control lọc theo trạng thái kết nối — 2 case.
  - Regression (Z05 / G020): ô Tìm thẻ độc lập, danh sách thẻ theo tài khoản, nút Phân loại, Xóa lọc, đổi tài khoản khi đang mở hội thoại.
  - a11y nhẹ + exploratory charter + perf-smoke nhẹ (nhóm B, "KHÔNG tính phủ").
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `ZTB:24-28`, không viết case xác nhận chức năng):** tìm theo số điện thoại (chỉ case phủ định); bộ lọc theo trạng thái kết nối (chỉ case phủ định); chức năng của ô Tìm thẻ / danh sách thẻ (chỉ regression "không đổi", không rà sâu).
- **Giữ nguyên (`ZTB:39`, `ZBL:34`):** điều kiện lọc hội thoại theo tài khoản / thẻ, quyền truy cập, thanh cuộn theo hành vi hiện tại — chỉ regression.
- **Không viết case:** nút xóa nhanh (×) trong ô tìm (Q-09, như Z12 GA-09); mã màu chấm đo bằng công cụ (GA-06: quan sát xanh / đỏ phân biệt được); tooltip của chấm (Q-08c — ĐO & GHI).
- **Ngoài phạm vi feature này:** quy tắc tìm kiếm tài khoản liên kết ở tab "Tài khoản liên kết" (Z12, `NR-TK-LIEN-KET`) — **khác quy tắc** dù cùng placeholder "Tìm kiếm tài khoản" (§5.4); lật định nghĩa "Người lạ" (N1 vs Z05 — xử lý riêng).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-08 mỗi AC ≥ 1 case; BR-01…BR-08 + NOTI-01 + UF-01 bước 3/3a/3b (vế không có AC riêng) → **nhóm A**, Trace ghi BR (brief §4). Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được |
| System / E2E | ✅ | Stateful: mở → tìm → sửa / xóa → chọn / ra ngoài → mở lại, ghép thẻ đang chọn + hội thoại đang mở; FE ↔ BE: chọn tài khoản → danh sách hội thoại lọc đúng tài khoản + thẻ; chấm khớp trạng thái liên kết thật (ngắt / kết nối lại). `cross-service-e2e` không châm (một module) |
| Regression | ✅ | `regression-scope`: Z05 (chọn / đổi tài khoản, Xóa lọc, nút Phân loại, đổi tài khoản khi đang mở hội thoại), ô Tìm thẻ độc lập, G020 danh sách thẻ theo tài khoản. Chạy tay (automation chưa cấu hình) |
| Exploratory | ✅ | High-risk + `flaky-risk`: charter ngắn (gõ / xóa dồn dập, Telex / VNI, dán, đổi tab giữa chừng, chấm đổi khi bộ chọn đang mở, mất quyền giữa chừng); viết thành case nhóm B dạng charter |
| Accessibility (a11y) | ✅ (nhẹ) | Bàn phím trong bộ chọn (Tab / mũi tên / Enter / Esc), focus ô tìm, **chấm chỉ phân biệt bằng màu** — nhóm B, Q-08c / Q-09, Note "KHÔNG tính phủ"; trần ~5 case |
| Perf-smoke | ✅ (nhẹ) | WS-TB-BIG (100 tài khoản): gõ real time, xóa hết, cuộn, mở lại — **không đặt ngưỡng ms** (GA-07), ghi thời gian quan sát vào Actual; 2 case nhóm B |
| Security-test | ✅ (**hard gate**) | "Không lộ tài khoản ngoài quyền" qua danh sách, kết quả tìm, chọn, request, đổi user, tải lại, workspace khác (§5.3). Mô tả bằng lời, **không payload** (brief §5). ~9 case |

## 3. Môi trường + dữ liệu

- **Env:** môi trường `*.gopany.test` có CRM Zalo Chat (không có `.project-config.yml` → tên env cụ thể chốt lúc thực thi). Chạy chính: staging/test `*.gopany.test`; local không áp dụng (cần dữ liệu tài khoản Zalo + trạng thái kết nối + realtime). Trình duyệt chính Chrome desktop bản mới, cửa sổ ≥ 1366 px; **ghi chiều cao viewport thực vào Data** (cần cho AC-01 "cuộn đến cuối" — nếu popup hiển thị đủ 17 dòng và không cuộn được thì thu chiều cao cửa sổ tới khi xuất hiện thanh cuộn, hoặc dùng WS-TB-BIG).
- **Điều kiện hệ thống:** ≥ 2 phiên đồng thời (2 cửa sổ ẩn danh / 2 trình duyệt / 2 user) cho đổi quyền / đổi trạng thái kết nối khi bộ chọn đang mở; socket hoạt động.
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua; bước E2E / a11y thiết kế để sau chuyển Playwright (`qa-e2e-playwright` chỉ để thiết kế); không dùng REST-assured / Karate. `reportEvidence`: ảnh chụp bộ chọn ở bước kiểm Expected (thấy rõ ô tìm, dòng, chấm, NOTI-01); quay màn hình có đồng hồ cho real time / race (AC-08).
- **Tenant / workspace:** không bật `multi-tenant-isolation` (intake). Vẫn có 1 case security tên tài khoản của **workspace khác** không ra kết quả (WS-TB-2). Không dùng dữ liệu production. Case bảo mật mô tả bằng lời, KHÔNG viết payload (brief §5).
- **Công cụ (Entry, §4.1):** (1) DevTools Network / HAR để xem request danh sách tài khoản + request lọc hội thoại; (2) công cụ **gửi lại request đã sửa tham số** (DevTools "Edit and Resend" / copy request, hoặc proxy replay) cho case security chọn tài khoản ngoài quyền; (3) **giữ / thả phản hồi theo request** (breakpoint proxy hoặc DevTools chặn rồi thả) hoặc DevTools throttle để dựng độ trễ cho AC-08 (Q-12c — thiếu thì AC-08 chạy theo charter + `Chờ Q-12`, không đo ms); (4) quay màn hình có đồng hồ.

### 3.1 Workspace và người dùng

| Mã | Workspace / dữ liệu | Dùng cho |
| --- | --- | --- |
| **WS-TB** | Workspace **riêng cho N2**, **16 tài khoản Zalo đã liên kết** (§3.2, thứ tự chuẩn TB-01 → TB-16), 12 kết nối + 4 ngắt kết nối; 3 thẻ + 11 hội thoại (§3.4) | Phần lớn case P1 + P2 |
| **WS-TB-BIG** | Workspace phụ, **100 tài khoản** "Demo Bulk 001" … "Demo Bulk 100" (§3.3) | perf-smoke, cuộn dài, AC-01 khi popup không cuộn được ở WS-TB |
| **WS-TB-2** | Workspace khác mà user test **không thuộc**, có đúng 1 tài khoản **"Demo Ngoài Workspace"** (kết nối) | Security: tên workspace khác không ra kết quả (case `ngoai workspace`) |
| **WS-Z05** | Workspace seed **Z05 sẵn có** (4 tài khoản "Lan Anh", "Minh Anh", "Hải Vy", "Bích Giang"; U-NV chỉ có Lan Anh, Minh Anh, Bích Giang — TP Z05 §3.1) | **Chỉ** 3–4 case regression / security đối chiếu (§3.5); **không** thêm tài khoản vào WS-Z05 |

**Vì sao WS-TB riêng thay vì dùng thẳng seed Z05:** seed Z05 chỉ có 4 tài khoản (không đủ cuộn / ngưỡng / trùng cụm) và Expected của Z05 [BLHT_xxx] mô tả dropdown tài khoản "gồm đúng TK-LA, TK-MA, TK-HV, TK-BG" (TP Z05 §3.1, §3.2 dòng "U-NV · dropdown tài khoản"). Thêm 12 tài khoản vào cùng workspace sẽ làm Expected của Z05 sai → **không chạy chung workspace**; chỉ **tái dùng mô hình người dùng + quyền** của Z05 (U-ADM / U-NV) và tái dùng WS-Z05 cho vài case đối chiếu. Z12 (`TP-NR-TK-LIEN-KET`) dùng WS-LK riêng (14 tài khoản "Nguyễn Văn An"…) → không trộn; nếu dùng chung workspace thì tên "Kho Hà Nội" (TB-12) / "Hà Nội Office" (TK-13 Z12) va nhau ở từ khóa `ha noi` → **cấm chạy chung workspace với WS-LK**.

**Người dùng (đăng nhập Zalo Chat web):**

| Mã | Người dùng | Quyền | Dùng cho |
| --- | --- | --- | --- |
| **U-ADM** | "Quản trị Blht" (tái dùng tên Z05; **ĐÃ CHỐT (Hồng 21/12): 1 user thuộc cả WS-TB và WS-TB-2**; chỉ khi env không cho một user thuộc 2 workspace → phương án dự phòng: tạo user cùng vai tên "Quản trị Tkbl", ghi vào Data lần chạy) — Admin / chủ WS-TB | Thấy **cả 16 tài khoản** TB-01…TB-16 và mọi hội thoại | Mọi case không cần quyền hạn chế |
| **U-NV** | "Ngô Thu Hà" (nhân viên; tái dùng tên Z05, cùng lưu ý trên) | Được phân quyền (G002) **13 tài khoản**: tất cả **trừ TB-13 "Demo Tài Chính", TB-14 "Demo Bảo Mật Nội Bộ", TB-15 "Demo Miền Nam"**. Mọi hội thoại H01…H09 gán cho Ngô Thu Hà; H10, H11 thuộc tài khoản ngoài quyền | Mọi case `security-test` (GA-01); đổi quyền ở phiên 2 |

### 3.2 Seed chính WS-TB (thứ tự chuẩn — dùng để tính Expected, kể cả thứ tự, chấm và số lượng)

**Thứ tự chuẩn (BR-01 "giữ thứ tự hiện tại", GA-05):** thứ tự khi **ô trống, "Tất cả tài khoản" đứng đầu** phải là TB-01 → TB-16 (tăng dần). Quy tắc sắp xếp thật của hệ thống chưa nêu trong tài liệu (Q-03). Cách dựng: liên kết / seed lần lượt theo TB-nn; nếu hệ thống sắp theo quy tắc khác (tên, trạng thái, ngày liên kết…) thì **ghi thứ tự thực ở bước mở đầu tiên vào Data**, Expected viết theo **thứ tự tương đối so với danh sách ô trống đã chụp** (không tự chọn quy tắc sắp xếp, không đổi Expected).

| Vị trí | Mã | Tên hiển thị | Trạng thái | Chấm | Quyền U-NV | Vai trong case |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | TB-01 | Demo A | Kết nối | xanh | ✓ | AC-01, AC-05 (A), AC-06, AC-07: tài khoản **đang áp dụng** |
| 2 | TB-02 | Demo B | **Ngắt** | đỏ | ✓ | AC-05 (B), AC-06, AC-07: tài khoản **tìm và chọn**; chọn tài khoản ngắt kết nối (BR-01). **AC-06 chạy bằng U-NV** ([TKBL_047]): với U-ADM `demo b` khớp thêm TB-14 → không còn "chỉ còn B" (§3.6, §5.2 mục 9) |
| 3 | TB-03 | Demo C | Kết nối | xanh | ✓ | Ảnh minh hoạ; AC-04 không chọn |
| 4 | TB-04 | Demo An | Kết nối | xanh | ✓ | AC-03[4], AC-08 (`an`) |
| 5 | TB-05 | Demo Tú | Kết nối | xanh | ✓ | AC-08 (`tu`) |
| 6 | TB-06 | Demo Hằng | **Ngắt** | đỏ | ✓ | Bẫy dấu: `hang` ↔ Hằng ↔ Hàng (GA-02) |
| 7 | TB-07 | Demo Hàng Hóa | Kết nối | xanh | ✓ | Bẫy dấu + cụm 2 từ liền nhau |
| 8 | TB-08 | Demo Đức | Kết nối | xanh | ✓ | `đ ≡ d` (GA-02) |
| 9 | TB-09 | Demo 24h | Kết nối | xanh | ✓ | Ngưỡng chữ số (BR-04): `24`, `4h` |
| 10 | TB-10 | Demo Sa-Pa | Kết nối | xanh | ✓ | **Dấu câu trong tên** → `Chờ Q-05` |
| 11 | TB-11 | Cửa Hàng Tuấn Phát | Kết nối | xanh | ✓ | **Không có chữ "Demo"**; bẫy `tu` (Tuấn), `an` (Hàng, Tuấn), `hang` |
| 12 | TB-12 | Kho Hà Nội | **Ngắt** | đỏ | ✓ | **Không có chữ "Demo"**; từ khóa 2 ký tự cách khoảng trắng `a n` |
| 13 | TB-13 | Demo Tài Chính | Kết nối | xanh | **✗** | Security: ngoài quyền U-NV |
| 14 | TB-14 | Demo Bảo Mật Nội Bộ | **Ngắt** | đỏ | **✗** | Security: ngoài quyền U-NV; `demo b` khớp cả TB-02 lẫn TB-14 |
| 15 | TB-15 | Demo Miền Nam | Kết nối | xanh | **✗** | Security: ngoài quyền U-NV; `mien` khớp TB-15 + TB-16 |
| 16 | TB-16 | Demo Miền Bắc | Kết nối | xanh | ✓ | AC-02: **dòng cuối danh sách** (chưa cuộn tới); `MIEN   b@a` |

- **Đếm:** U-ADM thấy **16** (12 kết nối + 4 ngắt: TB-02, 06, 12, 14); U-NV thấy **13** (10 kết nối + 3 ngắt: TB-02, 06, 12). Dòng "Tất cả tài khoản" không tính vào 16 / 13 và không có chấm.
- **Không dùng tiền tố "Tài khoản …" như ảnh minh hoạ:** chữ "khoản" chứa `an` → mọi dòng khớp `an`, làm tập kết quả AC-03[4] / AC-08 không còn tách biệt. Ảnh chỉ dùng cho **bố cục** (ô tìm trên "Tất cả", chấm căn phải, dòng đang chọn nền xanh nhạt), không dùng làm tên seed.
- **Bẫy cố ý:** TB-11 và TB-12 không chứa "Demo" → `demo` **không** ra 16 dòng, chỉ 14 (AC-05 vẫn đúng: A trước B). `tu` ra Demo Tú **và** "Cửa Hàng Tuấn Phát"; `an` ra Demo An + Demo Hằng + Demo Hàng Hóa + Cửa Hàng Tuấn Phát (4 dòng, "Demo An" chỉ là 1 trong 4). `demo b` ra cả "Demo B" và "Demo Bảo Mật Nội Bộ". `hang` ra 3 dòng (Hằng, Hàng Hóa, Cửa Hàng…).
- Case đổi dữ liệu (đổi trạng thái kết nối, đổi quyền, đổi thẻ) **tự dựng và tự khôi phục** (Postcondition) — kể cả khi Fail / Blocked giữa chừng; không dựa trạng thái case khác để lại.
- **Tài khoản tạm (thứ tự chạy CUỐI, sau mọi case WS-TB khác — làm WS-TB tạm có 17 tài khoản):**
  - **[TKBL_083] (DELETED, Q-08d):** dựng — liên kết thêm 1 tài khoản Zalo tên **"Demo Tạm Xóa"** (kết nối) vào WS-TB, gắn 1 hội thoại **"Khách TX1"**; thao tác — chọn tài khoản này làm bộ lọc rồi **xóa liên kết** ở tab "Tài khoản liên kết"; **gỡ** — tài khoản đã xóa liên kết trong chính case; Postcondition: Phân loại "Tất cả tài khoản", xác nhận WS-TB còn **đúng 16 tài khoản** TB-01…TB-16 (nếu dòng "Demo Tạm Xóa" còn sót ở bộ chọn → ghi Actual, nhờ Dev dọn). Từ khóa `tam xoa` chỉ khớp tài khoản này.
  - **[TKBL_085] (trùng tên, Q-13):** dựng — liên kết tạm 1 tài khoản Zalo khác có tên hiển thị **"Demo C"** (khác SĐT với TB-03) → `demo c` ra 2 dòng cùng tên; **gỡ** — xóa liên kết tài khoản tạm ở Postcondition, xác nhận WS-TB còn đúng 16 tài khoản. Không liên kết được tài khoản tạm → `Blocked (môi trường)`.
  - Thứ tự chạy: [TKBL_009] đầu tiên → nhóm chỉ đọc → [TKBL_006], [TKBL_012] → case đổi dữ liệu [TKBL_068], [TKBL_081], [TKBL_082], [TKBL_087] → **[TKBL_083], [TKBL_085] cuối cùng** (Quy ước 13 của file case). Hai case này **không chạy chung** với case đọc danh sách (làm lệch đếm 16 / thứ tự / `demo c`).
- Dựng tài khoản **ngắt kết nối thật**: dùng nút "Ngắt kết nối" ở tab "Tài khoản liên kết" (Z12) hoặc Dev seed trạng thái; tài khoản "đang kết nối" cần phiên Zalo còn sống. Thiếu khả năng dựng → `Blocked (môi trường)` cho case phụ thuộc chấm đỏ — **không** bịa Expected, **không** bỏ qua case security (GA-06).

### 3.3 Seed WS-TB-BIG (perf-smoke, cuộn dài)

- **100 tài khoản** tên `Demo Bulk 001` … `Demo Bulk 100`, thứ tự chuẩn 001 → 100. Trạng thái: số **chia hết cho 3** = **Ngắt kết nối** (33 tài khoản: 003, 006, …, 099), còn lại **Kết nối** (67).
- Từ khóa kiểm (tập kết quả xác định): `demo bulk` → 100 dòng; `bulk 00` → 9 dòng (001…009); `005` → **1 dòng** "Demo Bulk 005" (kết nối); `100` → 1 dòng "Demo Bulk 100" (kết nối); `bulk 1` → 1 dòng "Demo Bulk 100" (các tên 010…019 là "bulk 01x", không khớp); `bulk 05` → **10 dòng** "Demo Bulk 050" … "Demo Bulk 059" (đủ ngưỡng, khớp cụm liền nhau; **sửa 21/12**: bản 21/12 sáng ghi nhầm ∅); `bulk 120` → ∅ → NOTI-01 [2] (dùng làm từ khóa không khớp, [TKBL_089] bước 4).
- Cuộn tới cuối thấy "Demo Bulk 100" (chấm xanh); tìm `100` khi chưa cuộn tới dòng cuối vẫn ra (BR-01 tìm trên toàn bộ danh sách).

### 3.4 Thẻ + hội thoại (để kiểm luồng chọn → lọc hội thoại; BR-06, AC-06, AC-07)

**Thẻ (dùng chung toàn workspace, G004):** **"VIP"**, **"Khách mới"**. **Thẻ riêng tài khoản:** **"Thẻ riêng Demo A"** (chỉ thuộc TB-01, nếu G004 cho thẻ riêng tài khoản — nếu không dựng được → case Q-11 ghi NA kèm lý do).

Hội thoại 1:1 (bạn bè, đã đọc). Thứ tự hiển thị mặc định = tin cuối mới → cũ, **không ghim** (S-PIN tắt). "Tin cuối" = cách thời điểm seed.

| Mã | Tên hiển thị | Tài khoản | Thẻ | Tin cuối | Quyền U-NV |
| --- | --- | --- | --- | --- | --- |
| H01 | "Khách A1" | Demo A | VIP | 5 phút | ✓ |
| H02 | "Khách B1" | Demo B | VIP | 10 phút | ✓ |
| H03 | "Khách An1" | Demo An | VIP | 15 phút | ✓ |
| H04 | "Khách A2" | Demo A | Thẻ riêng Demo A | 20 phút | ✓ |
| H05 | "Khách Tú1" | Demo Tú | VIP | 25 phút | ✓ |
| H06 | "Khách MB1" | Demo Miền Bắc | VIP | 30 phút | ✓ |
| H07 | "Khách A3" | Demo A | Khách mới | 35 phút | ✓ |
| H08 | "Khách B2" | Demo B | (không) | 40 phút | ✓ |
| H09 | "Khách C1" | Demo C | Khách mới | 45 phút | ✓ |
| H10 | "Khách MN1" | Demo Miền Nam | VIP | 50 phút | **✗** (ngoài quyền) |
| H11 | "Khách TC1" | Demo Tài Chính | VIP | 55 phút | **✗** (ngoài quyền) |

Tài khoản không có hội thoại: Demo Hằng, Demo Hàng Hóa, Demo Đức, Demo 24h, Demo Sa-Pa, Cửa Hàng Tuấn Phát, Kho Hà Nội, Demo Bảo Mật Nội Bộ → chọn → danh sách hội thoại **rỗng** (QA ghi lại chữ trạng thái rỗng thực tế; không khẳng định chữ).

**Đáp án lọc hội thoại (thứ tự trên → dưới = tin cuối mới → cũ):**

| Điều kiện (người dùng · tài khoản · thẻ đang chọn) | Kết quả kỳ vọng |
| --- | --- |
| U-ADM · Tất cả tài khoản · không thẻ | H01, H02, H03, H04, H05, H06, H07, H08, H09, H10, H11 (11 dòng) |
| U-ADM · Tất cả tài khoản · VIP | H01, H02, H03, H05, H06, H10, H11 (7 dòng) |
| U-ADM · Tất cả tài khoản · Khách mới | H07, H09 |
| U-ADM · **Demo A** · không thẻ | H01, H04, H07 |
| U-ADM · Demo A · VIP | H01 (tài khoản A + 1 thẻ) |
| **U-NV** · Demo A · VIP | H01 (**AC-06, [TKBL_047]**: chạy bằng U-NV vì `demo b` với U-NV chỉ còn "Demo B"; H01 gán Ngô Thu Hà) |
| U-ADM · Demo A · Khách mới | H07 |
| U-ADM · Demo A · "Thẻ riêng Demo A" | H04 |
| U-ADM · **Demo B** · không thẻ | H02, H08 |
| U-ADM · Demo B · VIP | H02 (AC-07[1]) |
| U-ADM · Demo An · không thẻ | H03 · Demo Tú: H05 · Demo Miền Bắc: H06 · Demo C: H09 |
| U-ADM · Demo Hằng · không thẻ | rỗng |
| **U-NV** · Tất cả tài khoản · không thẻ | H01…H09 (9 dòng; **không** H10, H11) |
| **U-NV** · Tất cả tài khoản · VIP | H01, H02, H03, H05, H06 (5 dòng; **không** H10, H11) |

### 3.5 Đối chiếu trên WS-Z05 (chỉ regression / security, tái dùng seed Z05)

| Từ khóa | U-ADM Z05 | U-NV Z05 (quyền TK-LA, TK-MA, TK-BG; không TK-HV) |
| --- | --- | --- |
| `hai vy` | {Hải Vy} | **NOTI-01 [2]** ("Không có tài khoản hợp lệ") — ngoài quyền, GA-01 |
| `anh` | {Lan Anh, Minh Anh} | {Lan Anh, Minh Anh} |
| `bich giang` | {Bích Giang} | {Bích Giang} |

Trạng thái chấm của 4 tài khoản Z05 không có trong seed Z05 → **không khẳng định màu chấm** ở các case này (ghi quan sát vào Actual).

### 3.6 Bảng tra Expected — từ khóa → tập tài khoản khớp (WS-TB)

**Cách tự kiểm (21/12/2026):** planner so tay từng dòng (chuẩn hoá: trim → gộp khoảng trắng → bỏ ký tự đặc biệt → hạ chữ → bỏ dấu, `đ → d`; kiểm "chứa cụm liền nhau" với **cả 16 tên** đã chuẩn hoá ở bảng dưới); sau đó **orchestrator và writer đã chạy script kiểm** (`plan_TKBL/check.py`, `writer_TKBL_P1/kw2.py`, `writer_TKBL_P2/kw.py` — cùng hàm chuẩn hoá BR-03 + GA-02) và **khớp bảng này**, ngoại lệ duy nhất đã sửa: `bulk 05` ở §3.3 (10 dòng, không phải ∅). Hạn chế của `check.py` (không dùng làm chuẩn cho Q-05): chưa mô hình hoá "tên giữ nguyên dấu câu" và thứ tự "bỏ ký tự đặc biệt rồi mới gộp khoảng trắng" — các từ khóa đó nằm ở bảng `Chờ Q-05`.

Tên đã chuẩn hoá (để so tay): TB-01 `demo a` · TB-02 `demo b` · TB-03 `demo c` · TB-04 `demo an` · TB-05 `demo tu` · TB-06 `demo hang` · TB-07 `demo hang hoa` · TB-08 `demo duc` · TB-09 `demo 24h` · TB-10 `demo sapa` (bỏ dấu câu; `Chờ Q-05` cho cách chuẩn hoá tên) · TB-11 `cua hang tuan phat` · TB-12 `kho ha noi` · TB-13 `demo tai chinh` · TB-14 `demo bao mat noi bo` · TB-15 `demo mien nam` · TB-16 `demo mien bac`.

Ký hiệu: kết quả liệt kê **theo thứ tự chuẩn TB-nn tăng dần**; kèm số dòng. **Mọi kết quả tìm đều ẩn "Tất cả tài khoản"** (BR-02) và **mỗi dòng có chấm** theo bảng §3.2. `NOTI[1]` = NOTI-01 trường hợp [1] chưa đủ ngưỡng (GA-03: chỉ NOTI-01, không dòng tài khoản); `NOTI[2]` = đủ ngưỡng không khớp. Cột U-NV chỉ khác U-ADM khi tập chứa TB-13 / 14 / 15.

**Ngưỡng + thông báo (BR-04, AC-03, NOTI-01):**

| Từ khóa nhập | Sau xử lý | U-ADM | U-NV | Ghi chú |
| --- | --- | --- | --- | --- |
| `a` | `a` (1 ký tự) | NOTI[1] | NOTI[1] | AC-03[1]; ẩn "Tất cả tài khoản" |
| `a@` | `a` | NOTI[1] | NOTI[1] | AC-03[2] |
| `@@` | (0 ký tự) | NOTI[1] | NOTI[1] | AC-03[3]; có nội dung khác khoảng trắng |
| `␣a␣` (a + khoảng trắng 2 đầu) | `a` | NOTI[1] | NOTI[1] | trim; GA-03 |
| `9` · `2` | 1 chữ số | NOTI[1] | NOTI[1] | chữ số tính vào ngưỡng; 1 ký tự chưa đủ |
| `an` | `an` | TB-04, TB-06, TB-07, TB-11 (4) | TB-04, TB-06, TB-07, TB-11 (4) | AC-03[4]: gồm "Demo An"; **không** TB-12 (`ha noi` có `a n` cách khoảng trắng, không phải `an`) |
| `a n` | `a n` | TB-12 (1) | TB-12 (1) | **2 ký tự chữ cách nhau bởi khoảng trắng = đủ ngưỡng**, khớp vắt 2 từ "H**a N**ội" |
| `24` · `24h` · `4h` | — | TB-09 (1) | TB-09 (1) | chữ số đủ ngưỡng (BR-04) |
| `␣␣␣` (toàn khoảng trắng) | (rỗng) | Tất cả + TB-01…TB-16 (16) | Tất cả + 13 dòng | AC-04[3]: khôi phục, **không** NOTI-01 |

**So khớp tên (BR-03, AC-02):**

| Từ khóa nhập | Sau xử lý | U-ADM | U-NV | Ghi chú |
| --- | --- | --- | --- | --- |
| `MIEN   b@a` | `mien ba` | TB-16 (1) | TB-16 (1) | **AC-02**; dòng TB-16 nằm cuối chưa cuộn tới; ẩn "Tất cả" |
| `mien ba` · `MIỀN BẮC` · `Miền Bắc` | `mien bac` | TB-16 (1) | TB-16 (1) | hoa-thường, dấu (cả hai chiều trùng nhau) |
| `ien ba` | `ien ba` | TB-16 (1) | TB-16 (1) | cuối "Miền" + đầu "Bắc" (vắt 2 từ) |
| `bac` | `bac` | TB-16 (1) | TB-16 (1) | khớp ở **cuối** tên |
| `mien` | `mien` | TB-15, TB-16 (2) | **TB-16 (1)** | security: TB-15 ngoài quyền U-NV |
| `bac mien` | `bac mien` | ∅ → NOTI[2] | ∅ → NOTI[2] | **đảo thứ tự không khớp** |
| `demo bac` | `demo bac` | ∅ → NOTI[2] | ∅ → NOTI[2] | **không liền nhau** (thiếu "mien") |
| `de mo` · `de   mo` | `de mo` | ∅ → NOTI[2] | ∅ → NOTI[2] | gộp khoảng trắng **không xoá** khoảng trắng → không khớp "demo" |
| `demo` · `DEMO` · `␣␣demo␣␣` | `demo` | TB-01…TB-10, TB-13…TB-16 (**14**; không TB-11, TB-12) | TB-01…TB-10, TB-16 (**11**) | đầu tên; AC-05 (A trước B); bẫy: không ra 16 |
| `demo   a` | `demo a` | TB-01, TB-04 (2) | TB-01, TB-04 (2) | gộp nhiều khoảng trắng giữa từ thành một; "Demo An" chứa `demo a` |
| `demo b` | `demo b` | TB-02, TB-14 (2) | **TB-02 (1)** | security: TB-14 ngoài quyền. **AC-06 ("tìm để danh sách chỉ còn B") phải chạy bằng U-NV** ([TKBL_047], Trace thêm GA-01); với U-ADM ra 2 dòng |
| `demo c` | `demo c` | TB-03 (1) | TB-03 (1) | |
| `hang` | `hang` | TB-06, TB-07, TB-11 (3) | TB-06, TB-07, TB-11 (3) | không dấu → có dấu (đúng cả hai cách đọc) |
| `hằng` · `HẰNG` | `hang` (hai chiều) | TB-06, TB-07, TB-11 (3) | TB-06, TB-07, TB-11 (3) | **GA-02 hai chiều** đã duyệt. *Một chiều (nếu BA trả lời khác, Q-04):* chỉ TB-06 |
| `hàng` | `hang` (hai chiều) | TB-06, TB-07, TB-11 (3) | TB-06, TB-07, TB-11 (3) | GA-02. *Một chiều:* TB-07, TB-11 (không TB-06) |
| `demo hang` | `demo hang` | TB-06, TB-07 (2) | TB-06, TB-07 (2) | |
| `hang hoa` · `hoa` | — | TB-07 (1) | TB-07 (1) | cụm 2 từ liền nhau |
| `duc` · `ĐỨC` · `đức` | `duc` | TB-08 (1) | TB-08 (1) | **`đ ≡ d`** (GA-02) |
| `tu` | `tu` | TB-05, TB-11 (2) | TB-05, TB-11 (2) | bẫy: "Tuấn" chứa `tu` |
| `tú` | `tu` (hai chiều) | TB-05, TB-11 (2) | TB-05, TB-11 (2) | GA-02. *Một chiều:* chỉ TB-05 |
| `tuan` · `Tuấn` | `tuan` | TB-11 (1) | TB-11 (1) | |
| `phat` · `tuan phat` | — | TB-11 (1) | TB-11 (1) | khớp cuối tên / cụm 2 từ |
| `kho` · `ha noi` · `hà nội` | — | TB-12 (1) | TB-12 (1) | **chữ đầu tên "Kho" không có "Demo"** |
| `noi` | `noi` | TB-12, TB-14 (2) | **TB-12 (1)** | security: TB-14 ngoài quyền |
| `pa` · `sa` | — | TB-10 (1) | TB-10 (1) | đúng với cả hai cách chuẩn hoá dấu câu trong tên (`sapa` / `sa pa`) |
| `xyz` · `zz` · `aa` | — | ∅ → NOTI[2] | ∅ → NOTI[2] | AC-04[1]: đủ 2 ký tự, **chỉ** NOTI-01 dưới ô tìm |
| `ngoai workspace` | — | ∅ → NOTI[2] | ∅ → NOTI[2] | "Demo Ngoài Workspace" ở **WS-TB-2** không hiện (security) |

**Security — tên tài khoản ngoài quyền U-NV (GA-01):**

| Từ khóa | U-ADM | U-NV | Ghi chú |
| --- | --- | --- | --- |
| `tai chinh` · `chinh` | TB-13 (1) | **NOTI[2]** | khớp đúng tên tài khoản ngoài quyền → không lộ |
| `bao mat` · `noi bo` · `mat` | TB-14 (1) | **NOTI[2]** | |
| `mien nam` · `miền nam` | TB-15 (1) | **NOTI[2]** | |
| `demo mien` | TB-15, TB-16 (2) | **TB-16 (1)** | |
| `demo` | 14 dòng | 11 dòng (không TB-13/14/15) | |

**`Chờ Q-05` (không tự chọn cách hiểu — Expected ghi `Chờ Q-05`, Note "KHÔNG tính phủ"):**

| Từ khóa | Vì sao chờ | Dự kiến theo cách hiểu |
| --- | --- | --- |
| `MIEN @ BAC` | `@` giữa hai từ: bỏ `@` rồi **có gộp lại** 2 khoảng trắng thành 1 không | Nếu gộp lại: TB-16. Nếu không: ∅ |
| `sapa` · `sa-pa` | Dấu câu **trong tên** "Demo Sa-Pa" có bị bỏ khi so khớp không | Nếu bỏ: TB-10. Nếu không: ∅ cho `sapa` |
| `sa pa` | như trên | Nếu tên giữ "sa-pa" thay bằng khoảng trắng: TB-10; nếu bỏ hẳn: ∅ |
| `demoan` | Có bỏ khoảng trắng giữa các từ khi so khớp không (BR-03 chỉ nói "liền nhau") | Theo chữ BR-03 (không bỏ khoảng trắng): ∅; **không khẳng định** — Chờ Q-05 |
| `a.n` ([TKBL_037]) | **Dấu câu giữa hai chữ** của từ khóa: không tính vào ngưỡng nên đủ 2 chữ (có kết quả — vế này khẳng định), nhưng bỏ `.` thành `an` hay thay bằng khoảng trắng thành `a n` | Bỏ hẳn: `an` → TB-04, TB-06, TB-07, TB-11. Thay khoảng trắng: `a n` → TB-12. **Tập dòng Chờ Q-05** (mở rộng Q-05) |

> **Không có trong bảng, KHÔNG tự thêm kết quả:** Telex / VNI gõ dở, chữ ngoài Latin, emoji, chữ số full-width (Q-06) → nhóm B ĐO & GHI; chuỗi dán rất dài (Q-09).

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

(không có FEAT → không có `deps.qa`)
- Tính năng ô tìm + chấm trạng thái đã deploy lên `*.gopany.test`.
- **WS-TB đã seed đúng §3.2** (16 tài khoản, thứ tự chuẩn, 4 ngắt kết nối) + §3.4 (3 thẻ, 11 hội thoại, 2 user với quyền U-NV = 13 tài khoản) + **WS-TB-2** (1 tài khoản "Demo Ngoài Workspace") + **WS-TB-BIG** (100 tài khoản). Thiếu khả năng seed tài khoản ngắt kết nối → các case chấm đỏ `Blocked (môi trường)`; **security không được bỏ** (hard gate).
- Công cụ: DevTools Network / HAR, **công cụ gửi lại request đã sửa tham số** (thiếu → case security tương ứng `Blocked (môi trường)`, không bỏ qua), giữ / thả phản hồi hoặc throttle cho AC-08 (thiếu → AC-08 chạy charter + `Chờ Q-12`, không tính phủ).
- ≥ 2 phiên đồng thời cho case đổi quyền / đổi trạng thái khi bộ chọn đang mở.
- Chạy theo thứ tự: nhóm chỉ đọc trước, case đổi dữ liệu (đổi trạng thái kết nối, đổi quyền) sau; **mọi case đổi dữ liệu tự khôi phục** về trạng thái §3.2 / §3.1.
- Test-DESIGN (plan/case) shift-left, không chờ các điều kiện trên.

### 4.2 Exit (sign-off)

- AC coverage = **100%**: AC-01…AC-08, BR-01…BR-08, NOTI-01 mỗi mục ≥ 1 case; case `Chờ Q-nn` **KHÔNG tính phủ** (liệt kê riêng, chốt khi Q được trả lời; AC chỉ có case Chờ Q **không tính vào phần thiếu** khi chấm design — SCORING HB-064).
- Blocking severity pass = **100%**; open critical defects = **0**.
- **Mọi case security (§5.3) pass; bất kỳ lộ tài khoản ngoài quyền (kể cả tên, chấm, kết quả tìm) = Blocker, chặn sign-off.**
- Evidence đầy đủ cho mọi case pass (ảnh bộ chọn thấy ô tìm + dòng + chấm / NOTI-01; quay màn hình có đồng hồ cho AC-08).
- Charter exploratory đã chạy, ghi kết quả (bug → defect).
- Q chặn cục bộ (Q-05, Q-11) còn mở → case liên quan ở trạng thái Chờ, ghi vào báo cáo sign-off là phần chưa phủ. Q-01 đã có GA-01 duyệt → case security khẳng định theo GA-01 (không Chờ), BA trả lời khác → sửa.
- *(Repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

## 5. Rủi ro / lane

### 5.1 Lane

- **Lane:** **high-risk** — Hồng xác nhận 21/12/2026 (brief OUTLINE-2112 §5 mục 1); theo số flag là normal (3 flag, intake §3), nâng theo tiền lệ Z05.
- **Hard gate chạm:** `security-test` — "bộ chọn tài khoản chỉ liệt kê / tìm / chọn được tài khoản trong quyền xem" (GA-01; BR-01 `ZTB:65`; G020:85; Z05 [BLHT_130]). Tài liệu **không đổi permission** (`ZTB:39`) nên trọng tâm là **không mở thêm đường lộ**: ô tìm chạy trên "toàn bộ danh sách" (BR-01) = bề mặt lộ mới. Không chạm `data-integrity`, `cross-service-e2e`, `multi-tenant-isolation`, auth, payment.
- **Flag khác:** `regression-scope` (control dùng chung của khối lọc Z05); `flaky-risk` (real time từng phím, AC-08 race, chấm đổi theo kết nối thật).

### 5.2 Điểm rủi ro chính

1. **Security (GA-01 / Q-01):** BR-01 "toàn bộ tài khoản đã liên kết" không nhắc quyền xem → nếu BA trả lời "toàn bộ, không giới hạn quyền" thì case security + [BLHT_130] Z05 + TP Z05 §3.2 (dòng "U-NV · dropdown") sai. Seed có 3 tài khoản ngoài quyền + từ khóa khớp đúng tên để không "ngẫu nhiên không lộ".
2. **Hai ô "Tìm kiếm tài khoản" khác quy tắc (Z12 vs N2):** cùng placeholder + cùng chữ "Không có tài khoản hợp lệ" nhưng N2 **bỏ dấu câu**, ngưỡng **2 ký tự chữ/số**, chưa đủ ngưỡng → "Không có tài khoản hợp lệ" (Z12: "Nhập từ 2 ký tự để tìm kiếm"), **không tìm SĐT**. Writer ghi rõ **đang ở ô nào** trong Precondition; không dùng Expected Z12 cho N2.
3. **"Không phân biệt dấu" hai chiều (GA-02 / Q-04):** dùng chung câu hỏi BA với Z12 — kết quả `hằng`, `hàng`, `tú` đổi theo cách đọc; bảng §3.6 ghi sẵn cả "một chiều".
4. **Thứ tự hiện tại (Q-03 / GA-05):** nếu hệ thống sắp theo trạng thái (kết nối trước) thì Ngắt-xen-kẽ trong seed không giữ thứ tự TB-nn → Expected theo thứ tự tương đối so với bản ô trống đã chụp.
5. **Race AC-08:** cần dựng độ trễ phản hồi (Q-12c); không có công cụ → charter + `Chờ Q-12`.
6. **Chiều cao popup (AC-01):** có thể không cuộn được ở WS-TB (16 dòng + ô tìm) → thu cửa sổ hoặc dùng WS-TB-BIG; ghi số dòng nhìn thấy thực vào Data.
7. **Môi trường chấm đỏ:** dựng tài khoản ngắt kết nối thật (như Z12: QR / Dev seed) — thiếu → Blocked (môi trường).
8. **Chọn tài khoản ngắt kết nối** (BR-01 "gồm cả ngắt kết nối"): lọc hội thoại theo tài khoản ngắt có chạy bình thường không — tài liệu không nói rõ ngoài việc có trong danh sách → khẳng định "có trong danh sách + chọn được"; kết quả hội thoại của tài khoản ngắt ghi Actual (G020:185 DISCONNECTED giữ hiển thị).

9. **AC-06 phụ thuộc GA-01:** "tìm tên B để danh sách chỉ còn B" dựng được chỉ với **U-NV** ([TKBL_047]) vì với U-ADM `demo b` khớp cả TB-14 "Demo Bảo Mật Nội Bộ" (2 dòng). Nếu BA trả lời Q-01 khác GA-01 (U-NV thấy cả tài khoản ngoài quyền) thì `demo b` của U-NV cũng ra 2 dòng → **mất case phủ AC-06**; khi đó đổi tên TB-14 (vd "Demo Pháp Chế Nội Bộ") và rà lại §3.6 (`demo b`, `noi`, `noi bo`, `bao mat`, `mat`) cùng mọi case dùng các từ khóa này, rồi chuyển [TKBL_047] về U-ADM. Review/báo cáo ghi AC-06 là "Đã phủ (dựa GA-01)".

### 5.3 Security — phạm vi (mô tả bằng lời, không payload)

| # | Ý kiểm | Căn cứ |
| --- | --- | --- |
| SEC-1 | U-NV mở bộ chọn: đúng 13 dòng, không TB-13 / 14 / 15, không chấm của tài khoản ngoài quyền | GA-01, BR-01 |
| SEC-2 | U-NV tìm đúng tên tài khoản ngoài quyền (`tai chinh`, `bao mat`, `mien nam`): NOTI-01 [2], không dòng nào | GA-01, BR-01, BR-05 |
| SEC-3 | U-NV tìm từ khóa khớp **cả** tài khoản trong quyền và ngoài quyền (`demo b`, `noi`, `mien`, `demo`): chỉ dòng trong quyền, đếm đúng 1 / 1 / 1 / 11 | GA-01 |
| SEC-4 | Mở Network: phản hồi danh sách tài khoản của U-NV **không chứa** tài khoản ngoài quyền (kể cả tên / trạng thái ở body, không chỉ ẩn ở giao diện) | GA-01 |
| SEC-5 | Sửa tham số request lọc hội thoại sang tài khoản ngoài quyền: không trả hội thoại H10 / H11, báo từ chối theo hành vi hiện tại (ghi nguyên văn Actual) | GA-01 (không đổi permission) |
| SEC-6 | Tên tài khoản **workspace khác** (WS-TB-2) không ra ở bộ chọn / kết quả tìm của WS-TB | ghi nhận multi-tenant |
| SEC-7 | Đổi user trong cùng trình duyệt (U-ADM → đăng xuất → U-NV): không còn từ khóa / dòng của user trước, danh sách theo quyền mới | GA-01 |
| SEC-8 | Thu quyền một tài khoản của U-NV ở phiên 2 khi bộ chọn đang mở / tải lại: tài khoản biến mất, không thấy ở kết quả tìm lần sau | BR-01, Q-08 |
| SEC-9 | Đối chiếu WS-Z05: U-NV Z05 tìm `hai vy` → NOTI-01 [2] (TK-HV ngoài quyền) | GA-01, Z05 [BLHT_130] |

### 5.4 Ảnh hưởng chéo (CHỈ báo, KHÔNG sửa file khác — intake §6)

- **Z05 `CRNR-BO-LOC-HOI-THOAI`:** control bị bổ sung là chính ô Tài khoản của Z05 — `wiki/qa/test-plans/TP-CRNR-BO-LOC-HOI-THOAI.md:74` (dropdown tài khoản), `:158` (U-NV không TK-HV); `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md:193` [BLHT_130]. Bước "mở ô Tài khoản → chọn" của Z05 vẫn chạy; Expected nhắc "danh sách ô Tài khoản gồm đúng N dòng" cần rà khi N2 lên build. Q Z05 còn mở: Q-03 Xóa lọc, Q-08 tương tác dropdown (N2 UF-01 3b trả lời một phần), Q-09 tài khoản bị xóa liên kết.
- **Z12 `NR-TK-LIEN-KET`:** `wiki/qa/test-cases/NR-TK-LIEN-KET.md:36-37` [TKLK_007]/[TKLK_008], `:123` [TKLK_082]; `wiki/qa/test-plans/TP-NR-TK-LIEN-KET.md:63, :246, :266` — **"không phân biệt dấu" hai chiều: cùng điểm đang gửi BA**; một câu trả lời BA áp cho cả Z12 và N2 (Q-04). Hai quy tắc tìm kiếm tài khoản khác nhau (dấu câu, ngưỡng, chữ thông báo, SĐT) → hỏi BA có chủ ý không (Q-05 + intake §6.2 #9).
- **G020 `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md`:** `:85` (ô Tài khoản chỉ liệt kê tài khoản có quyền — căn cứ GA-01), `:177` (BR03 chọn tài khoản → danh sách thẻ chỉ còn thẻ thuộc tài khoản ↔ N2 BR-06 → Q-11), `:185` (DISCONNECTED giữ, DELETED ẩn → Q-08d), `:244-259` (mockup popup không có ô tìm / chấm → G020 chưa cập nhật).

## 5.5 Giả định (GA-01…GA-07) — ĐÃ DUYỆT 21/12/2026

| GA | Giả định (rút gọn) | Dùng cho |
| --- | --- | --- |
| GA-01 | "Toàn bộ tài khoản đã liên kết" (BR-01) = toàn bộ trong **quyền xem** của user (G020:85; Z05 [BLHT_130]); U-NV không thấy tài khoản ngoài quyền trong danh sách **và** kết quả tìm | BR-01, security |
| GA-02 | "Không phân biệt dấu" = **hai chiều** + `đ ≡ d` — thống nhất Z12 | BR-03 |
| GA-03 | Chưa đủ ngưỡng (`a`, `a@`, `@@`, `a␣`): hiện **chỉ** NOTI-01, không dòng tài khoản | AC-03, BR-04, NOTI-01 |
| GA-04 | Bộ chọn = ô **Tài khoản** trong popup **Phân loại ▾** (Z05); "đóng bộ chọn" = đóng danh sách xổ xuống; popup còn mở hay đóng ghi Actual, không khẳng định | mọi case, UF-01 |
| GA-05 | "Thứ tự hiện tại" = thứ tự quan sát khi mở lần đầu (ô trống); kết quả tìm giữ thứ tự tương đối đó | BR-01, AC-05 |
| GA-06 | Chấm xanh = kết nối, đỏ = ngắt; chỉ kiểm 2 trạng thái bằng quan sát, không đo mã màu; ngắt kết nối thật (thiếu → Blocked môi trường) | BR-08, AC-05 |
| GA-07 | "Real time" = tự cập nhật không cần Enter; chờ **ổn định sau khi dừng gõ**, không assert ms / hiệu năng | NR-01, BR-05, AC-08 |

### 5.6 Câu hỏi cần BA — Q-01…Q-12 (intake §4) + Q mới từ Phase 2

Q-01…Q-12 giữ nguyên như `wiki/qa/intake/INTAKE-NR-TIM-TK-BO-LOC.md` §4 (3 chặn cục bộ: **Q-01** → đã có GA-01 duyệt nên case security **không Chờ**; **Q-05** và **Q-11** → case Chờ theo vế; 9 không chặn). **Mở rộng Q-05 (sau Phase 3):** thêm vế "dấu câu **giữa hai chữ** của từ khóa" (`a.n` → `an` hay `a n`, [TKBL_037]) bên cạnh `MIEN @ BAC`, Sa-Pa, `demoan`. Q **mới** sau Q-12 (cả Q-13…Q-15 đều đã ghi vào INTAKE §4):

| Q | Câu hỏi | Căn cứ | Chặn? | Xử lý tạm |
| --- | --- | --- | --- | --- |
| **Q-13** | **Hai tài khoản trùng tên hiển thị** (vd hai tài khoản đều "Demo A"): BR-05 "mỗi tài khoản khớp hiển thị trên một dòng" → hiện 2 dòng giống hệt? Người dùng phân biệt bằng gì (SĐT, mã, thứ tự)? Tên trùng có làm "đánh dấu giá trị đang áp dụng" đánh dấu cả hai không? | ZTB:69, :66 | Không chặn | Không seed tên trùng; 1 case exploratory ĐO & GHI (cần dựng tài khoản trùng tên) — "KHÔNG tính phủ" |
| **Q-14** | **Ô trigger (giá trị đang chọn, vd "Tài khoản Demo A ▴")** có hiện chấm trạng thái không? Ảnh minh hoạ **không** có chấm ở trigger; NR-02 / BR-08 chỉ nêu "trên từng dòng tài khoản trong danh sách và kết quả tìm" | ZTB:22, :46, ảnh | Không chặn | Không khẳng định chấm ở trigger; 1 case nhóm B ĐO & GHI (Actual ghi có / không); chấm khi đóng bộ chọn không tính phủ |
| **Q-15** | **"Bấm ra ngoài" (UF-01 bước 3b) trúng control khác trong cùng popup Phân loại** (ô chọn thẻ, ô "Tìm thẻ…"): chỉ đóng bộ chọn tài khoản, hay đóng và **đồng thời** thực hiện thao tác của control đó (chọn thẻ)? (mã tạm Q-P2-01 ở part) | ZTB:59 | Không chặn | [TKBL_086] nhóm B ĐO & GHI, "KHÔNG tính phủ"; các case bấm ra ngoài khác bấm vùng ngoài popup / khung chat, không trúng control |

## 6. Liên kết

- Intake: `wiki/qa/intake/INTAKE-NR-TIM-TK-BO-LOC.md`
- Test cases (gộp): `wiki/qa/test-cases/NR-TIM-TK-BO-LOC.md` · part: `wiki/qa/test-cases/_parts-NR-TIM-TK-BO-LOC/NR-TIM-TK-BO-LOC-P1.md`, `…-P2.md`
- Test runs: `wiki/qa/test-runs/NR-TIM-TK-BO-LOC_*.md`
- Review: `wiki/qa/reviews/REVIEW-NR-TIM-TK-BO-LOC.md`
- Nguồn: `tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung tìm kiếm trong bộ chọn tài khoản của bộ lọc hội thoại.md` · ảnh `tailieu/outline-2026-12-21/anh/N2-bo-chon-tai-khoan.png`
- Feature liên quan: `wiki/qa/test-plans/TP-CRNR-BO-LOC-HOI-THOAI.md` (Z05) · `wiki/qa/test-plans/TP-NR-TK-LIEN-KET.md` (Z12)
- FEAT: không có (không tick §4.4)

## 7. Chia part cho writer

**Số thực tế sau Phase 3 + gộp + review loop 0 (21/12/2026): 90 case = nhóm A 72 + nhóm B 18; case `Chờ Q-nn` = 8 (A 8 · B 0); review 94.00 pass** (ước ban đầu 100–110 — thấp hơn do gom nhiều từ khóa vào một case nhiều bước). 2 part (P1 39 dòng: A 37 + B 2; P2 51 dòng: A 35 + B 16), mỗi part ≤ 60. File gộp `wiki/qa/test-cases/NR-TIM-TK-BO-LOC.md`; ID **chính** liên tục `[TKBL_001]`…`[TKBL_090]` (thứ tự: nhóm A P1 → P2, rồi nhóm B P1 → P2). Dải ID part cũ (P1 `TKBL_001–060`, P2 `TKBL_101–160`) **chỉ còn có nghĩa trong file part** — mọi tham chiếu TP / INTAKE / REVIEW dùng ID chính theo bảng đổi ID dưới đây (đối chiếu `wiki/qa/test-cases/_parts-NR-TIM-TK-BO-LOC/ID-MAP.md`).

**Bảng đổi ID part → ID chính:**

| Part | Nhóm | ID part cũ | ID chính | Số case |
| --- | --- | --- | --- | ---: |
| P1 | A | `TKBL_001`–`TKBL_037` | `[TKBL_001]`–`[TKBL_037]` (giữ số) | 37 |
| P2 | A | `TKBL_101`–`TKBL_135` | `[TKBL_038]`–`[TKBL_072]` (trừ 63) | 35 |
| P1 | B | `TKBL_038`–`TKBL_039` | `[TKBL_073]`–`[TKBL_074]` (cộng 35) | 2 |
| P2 | B | `TKBL_136`–`TKBL_151` | `[TKBL_075]`–`[TKBL_090]` (trừ 61) | 16 |
| | | **Tổng** | **90** (A 72 · B 18) | 90 |

Mỗi part **tự khai seed + tự dựng / tự khôi phục** dữ liệu. Bảng phân công BR / AC dưới đây là **kế hoạch ban đầu** (giữ để đối chiếu); cột "ID chính" là kết quả thực tế.

| Part | File part | Phạm vi BR / AC / NOTI | ID chính (thay dải part cũ) | Số thực tế (ước ban đầu) | Seed dùng | GA / Q chính |
| --- | --- | --- | --- | ---: | --- | --- |
| **P1** — Thành phần UI + mở / khôi phục + so khớp + ngưỡng + chấm / thứ tự (AC-05) | `wiki/qa/test-cases/_parts-NR-TIM-TK-BO-LOC/NR-TIM-TK-BO-LOC-P1.md` | NR-01 · NR-02 · BR-07 · BR-08 · BR-01 (phạm vi, ngắt kết nối có trong danh sách, cuộn, tìm trên toàn bộ danh sách) · BR-02 · BR-03 · BR-04 · NOTI-01 · AC-01 · AC-02 · AC-03 · **AC-05 (trọn: chấm + thứ tự trước / sau tìm)** | **`[TKBL_001]`–`[TKBL_037]`** (A) · **`[TKBL_073]`–`[TKBL_074]`** (B) | **39** (~50) | WS-TB §3.2 + §3.6, WS-TB-BIG (AC-01 khi popup không cuộn được) | GA-02, GA-03, GA-04, GA-05, GA-06 · Q-03, Q-04, Q-06, Q-14 · **Q-05 (Chờ)** |
| **P2** — Cập nhật kết quả + áp dụng lựa chọn + security + regression + phủ định + a11y / exploratory / perf | `wiki/qa/test-cases/_parts-NR-TIM-TK-BO-LOC/NR-TIM-TK-BO-LOC-P2.md` | BR-05 · AC-04 · AC-08 · BR-06 · AC-06 · AC-07 · UF-01 bước 3 / 3a / 3b · **BR-01 vế quyền (security SEC-1…SEC-9)** · regression Z05 / G020 · phủ định ZTB:26-27 · a11y · exploratory · perf-smoke (WS-TB-BIG) | **`[TKBL_038]`–`[TKBL_072]`** (A) · **`[TKBL_075]`–`[TKBL_090]`** (B) | **51** (~55) | WS-TB §3.2 + §3.4, WS-TB-2, WS-TB-BIG, WS-Z05 §3.5, U-ADM + U-NV | GA-01, GA-04, GA-07 · Q-02, Q-07, Q-08, Q-09, Q-10, Q-13 · **Q-11, Q-12 (Chờ)** |

**Phân bổ chi tiết ước lượng (để writer bám, không phải danh sách case):**

- **P1 (~50):** UI + chấm ~12 (ô tìm nằm **trên** "Tất cả tài khoản"; icon + placeholder đúng chữ "Tìm kiếm tài khoản"; mặc định trống + Required Không; chấm căn phải; xanh / đỏ theo §3.2 cho cả 16 dòng; "Tất cả" không chấm; chấm có ở **kết quả tìm**; AC-05 A trước B trước và sau `demo`; tài khoản ngắt kết nối **có trong danh sách**) · mở / khôi phục ~10 (AC-01 mở + cuộn tới cuối + đánh dấu A; mở lại ô trống; ô trống / toàn khoảng trắng → Tất cả + 16 dòng; nhập 1 ký tự khác khoảng trắng → ẩn "Tất cả"; tìm áp dụng cả dòng chưa cuộn tới) · so khớp ~18 (AC-02 `MIEN   b@a`; trim; gộp khoảng trắng `demo   a`; hoa-thường; dấu (`hằng`, `hàng`, `tú` GA-02); `đ ≡ d`; khớp đầu / giữa / cuối; vắt 2 từ `ien ba`; đảo thứ tự `bac mien` ∅; không liền `demo bac` ∅; `de mo` ∅; bẫy `tu`, `an`; **Chờ Q-05:** `MIEN @ BAC`, Sa-Pa, `demoan`) · ngưỡng ~10 (AC-03[1]–[4]; `a␣`; 1 chữ số; `24` / `4h`; `a n` hai ký tự cách khoảng trắng; NOTI-01 đúng chữ + vị trí dưới ô tìm; GA-03 chỉ NOTI-01). **Chỉ P1 có từ khóa ngưỡng và so khớp; P2 không lặp.**
- **P2 (~55):** cập nhật kết quả ~12 (AC-04[1]–[3]; xóa hết; toàn khoảng trắng; thứ tự ban đầu; AC-08 `an` → `tu` + xóa hết, race — `Chờ Q-12` nếu không dựng độ trễ; kết quả cũ không ghi đè; real time không cần Enter GA-07) · áp dụng lựa chọn ~12 (AC-06; AC-07[1][2]; BR-06 gõ / sửa / xóa không đổi bộ lọc; còn 1 kết quả vẫn chờ; thẻ đang chọn tiếp tục; chọn tài khoản ngắt kết nối; hội thoại đang mở giữ khi chọn tài khoản — Z05 AC-08 chéo; **`Chờ Q-11`** thẻ riêng "Thẻ riêng Demo A") · security ~9 (SEC-1…SEC-9, §5.3; nhóm A theo GA-01, Trace `BR-01` + `GA-01`) · regression ~6 (ô Tìm thẻ độc lập; danh sách thẻ theo tài khoản; nút Phân loại; Xóa lọc; đổi tài khoản khi đang mở hội thoại; Z05 chọn tài khoản qua cuộn như trước) · phủ định ~2 (không tìm theo SĐT; không có control lọc theo trạng thái) · a11y ~4 (Tab / mũi tên / Enter / Esc, focus ô tìm, chấm chỉ bằng màu — Q-08c, Q-09) · exploratory ~4 (gõ / xóa dồn dập, Telex / VNI + chữ ngoài Latin Q-06, dán chuỗi dài Q-09, chấm đổi khi bộ chọn đang mở Q-08b, tên trùng Q-13, trigger có chấm Q-14, Q-07 dòng đang áp dụng) · perf-smoke ~2 (WS-TB-BIG: `005`, `bulk 00`, xóa hết, cuộn tới "Demo Bulk 100"; không assert ms).

**Case dự kiến `Chờ Q` / ĐO & GHI (KHÔNG tính phủ):**

| Q | Phần | Số case thực tế (ước) | ID chính |
| --- | --- | ---: | --- |
| Q-05 | `MIEN @ BAC`; Sa-Pa (`sapa`, `sa-pa`, `sa pa`); `demoan`; **`a.n` (dấu câu giữa hai chữ)** — biên chuẩn hoá | **4** (3–4) | [TKBL_027], [TKBL_028], [TKBL_029], [TKBL_037] (nhóm A, Chờ) |
| Q-11 | Thẻ riêng tài khoản + đổi sang tài khoản khác qua tìm | **2** (2–3) | [TKBL_058], [TKBL_059] (nhóm A, Chờ) |
| Q-12 | AC-08 race khi chưa dựng được độ trễ; ≥ 100 tài khoản cuộn (WS-TB-BIG) | **2** (1–2) | [TKBL_045], [TKBL_046] (nhóm A, Chờ) |
| **Tổng `Chờ`** | | **8** (A 8 · B 0) | — |
| Q-06 / Q-07 / Q-08a-b-c-d / Q-09 / Q-13 / Q-14 / **Q-15** (ĐO & GHI nhóm B, không tính phủ) | chữ ngoài Latin, dòng đang áp dụng khi tìm, trạng thái trung gian, chấm đổi real time, tooltip chấm, DELETED, Esc / bàn phím, tên trùng, chấm ở trigger, bấm ra ngoài trúng ô thẻ | **18** case nhóm B (tất cả ❓ Cần chốt / ĐO & GHI) | [TKBL_073]–[TKBL_090]; riêng [TKBL_083] (Q-08d), [TKBL_085] (Q-13), [TKBL_086] (Q-15) |

**Lưu ý khi giao writer (kể cả bài học brief OUTLINE-1712 §8):**

1. **Trace:** dùng đúng mã intake (`NR-01`, `NR-02`, `BR-01…BR-08`, `NOTI-01`, `AC-01…AC-08`), thêm `GA-nn` sau BR/AC; trích nguồn `ZTB:<dòng>`; mã `BR-07` / `BR-08` do intake gán (ghi nguồn dòng :45 / :46). **Case nhắc `GA-nn` ở Expected / Note → Trace phải có GA đó** (lỗi hay gặp nhất ở review đợt 1).
2. **Expected phải tính được từ seed:** liệt kê **đủ tên + số lượng + thứ tự + màu chấm** theo §3.2 / §3.6; không viết "các tài khoản khớp". Tập khớp trong §3.6 đã so tay; **writer tự kiểm lại bằng script** (thư mục con riêng trong scratchpad, `python3 -I`, không ghi ở gốc scratchpad) trước khi chốt. Quy tắc so chưa chốt (Q-05, Q-04 một chiều) → vế đó `Chờ Q-nn`, **không tự chọn** cách hiểu.
3. **Quy tắc có trong BR mà không có AC riêng → nhóm A** (placeholder đúng chữ, vị trí ô tìm, chấm căn phải, ngưỡng 2 chữ/số, khớp liên tiếp, đảo thứ tự ∅, tài khoản ngắt kết nối có trong danh sách, còn 1 kết quả vẫn chờ, thẻ đang chọn tiếp tục). Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được; **vế tài liệu đã khẳng định không được nằm trong ĐO & GHI.**
4. **Chờ theo vế, không hàng loạt:** chỉ Q-05, Q-11 (và Q-12 một vế) chặn cục bộ; còn lại khẳng định theo GA đã duyệt. Q-01 đã có GA-01 → case security khẳng định, không Chờ.
5. **Real time:** chờ kết quả ổn định sau khi dừng gõ, không assert ms (GA-07). Đo "đồng thời" bằng quan sát liên tục (quay màn hình có đồng hồ), không chuyển tab tuần tự.
6. **Đường dẫn mở bộ chọn:** Zalo Chat → Hội thoại → **Phân loại ▾** → bấm ô **Tài khoản** (GA-04); ghi trong Precondition / bước 1; "đóng bộ chọn" = đóng danh sách xổ xuống, ghi popup còn mở hay đóng vào Actual.
7. **Ô tìm đúng ngữ cảnh:** ghi rõ "ô **Tìm kiếm tài khoản** trong danh sách xổ xuống của ô Tài khoản (Phân loại)" — **không** nhầm với ô tìm ở tab "Tài khoản liên kết" (Z12) và không dùng Expected Z12.
8. **Security:** mô tả bằng lời, không payload; mỗi case ghi rõ **user đăng nhập + danh sách dòng mong đợi + danh sách dòng cấm**; không mở file cấm brief §5; không nạp `qa-testcase-mobile`.
9. **Không viết case:** tìm SĐT chức năng, lọc trạng thái kết nối chức năng, nút ×, mã màu, tooltip chấm. **Không độn case:** mỗi case một lý do; không lặp ranh giới / từ khóa giữa P1 và P2.
10. **Case có tiền điều kiện state do case khác dựng → tự dựng + tự khôi phục** (đổi trạng thái kết nối, đổi quyền, thẻ riêng, tài khoản workspace khác).
11. Case nhóm A có `Evidence:` ở Note; nhóm B có `Ưu tiên` + "Loại: QA bổ sung"; Expected đánh số theo bước của Steps; cột Error Code để trống.

## Lịch sử

- 2026-12-21 tạo mới (Phase 2, run OUTLINE-2112, N2). Lane high-risk xác nhận + GA-01…GA-07 duyệt (Hồng 21/12). Seed WS-TB 16 tài khoản "Demo …" (3 ngoài quyền U-NV) + WS-TB-BIG 100 + WS-TB-2; bảng từ khóa → tập khớp so tay; chia 2 part (P1 TKBL_001–060, P2 TKBL_101–160); Q mới Q-13, Q-14.
- 2026-12-21 (qa-test-planner, đồng bộ sau gộp + review loop 0 — 94.00 pass): status → Ready; §7 thay dải part bằng bảng đổi ID part → ID chính (`ID-MAP.md`) và số liệu thực tế **90 case (A 72 / B 18), Chờ 8** (Q-05 ×4, Q-11 ×2, Q-12 ×2); §3.3 sửa `bulk 05` → 10 dòng (050…059), `bulk 120` → ∅; AC-06 chạy bằng U-NV ([TKBL_047], dựa GA-01) ghi ở §3.2 / §3.4 / §3.6 / §5.2 mục 9; thêm Q-15 (§5.6) + mở rộng Q-05 (`a.n`, [TKBL_037]); §3.2 thêm cách dựng / gỡ tài khoản tạm cho [TKBL_083] (DELETED) và [TKBL_085] (trùng tên), chạy cuối; §3.6 bỏ câu "script chưa chạy thử" (orchestrator + writer đã chạy, khớp).
- 2026-12-21 (qa-wiki-logger, sau quyết định của Hồng — brief OUTLINE-2112 mục "Quyết định của Hồng sau design", mục 7): §3 dòng U-ADM đổi nhãn thành **ĐÃ CHỐT: 1 user U-ADM "Quản trị Blht" thuộc cả WS-TB và WS-TB-2**; vai "Quản trị Tkbl" chỉ là phương án dự phòng khi môi trường không cho. Chỉ đổi nhãn, không sửa file case; 90 case không đổi.
