---
id: TP-NR-TK-LIEN-KET
feature: NR-TK-LIEN-KET   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-17
status: Approved (design xong, review 94 pass 18/12)          # Draft | Ready | Executing | Signed-off
lane: normal
caseCode: TKLK
sourcePrefix: ZLK:
---

# TP-NR-TK-LIEN-KET: Test Plan — Tìm kiếm, lọc và cuộn danh sách tài khoản liên kết (Zalo Chat)

> Test plan cho feature Z12 (ZC-020). Nguồn AC/BR = `wiki/qa/intake/INTAKE-NR-TK-LIEN-KET.md` §2 (bảng ánh xạ mã ↔ dòng nguồn; tài liệu tự đánh mã nên **giữ nguyên mã gốc**) + tài liệu gốc `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Tìm kiếm, lọc và cuộn danh sách tài khoản liên kết.md` (92 dòng, updatedAt 2026-12-14, Approved; trích nguồn `ZLK:<dòng>`).
> Brief chung: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (quy ước §4, danh sách cấm §5, quyết định Hồng §7, bài học §8).
> Test-DESIGN chạy shift-left. **Hồng đã duyệt toàn bộ GA-01…GA-09** của intake (17/12) → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định. Case phụ thuộc Q: viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ".
> **Đồng bộ sau Phase 3 / 8 (18/12):** file case đã gộp `wiki/qa/test-cases/NR-TK-LIEN-KET.md` — **102 case** (nhóm A `[TKLK_001]`–`[TKLK_086]` = 86, nhóm B `[TKLK_087]`–`[TKLK_102]` = 16), **Chờ 14** (A 6 · B 8); review `wiki/qa/reviews/REVIEW-NR-TK-LIEN-KET.md` 94 pass. Mọi ID case trong TP này là **ID file gộp** (ID part cũ → ID mới: `_parts-NR-TK-LIEN-KET/ID-MAP.md`). Điểm còn chờ Hồng / BA chốt mà không có mã Q: cách đọc "không phân biệt dấu" (§3.4, §5.2).

## 1. Scope

- **FEAT:** Không có FEAT spine — `NR-TK-LIEN-KET (Z12)` — tại tab **Liên kết tài khoản** (Chăm sóc khách hàng → Thiết lập hội thoại → Liên kết tài khoản, `ZLK:13`, Q-15) bổ sung thanh **Tìm kiếm tài khoản** (tên + SĐT, real time), dropdown trạng thái (Tất cả / Đang hoạt động / Ngắt kết nối), thay phân trang bằng vùng cuộn dọc riêng (tối đa 2 hàng thẻ) với tiêu đề + tìm kiếm + lọc + **Thêm liên kết** luôn hiển thị.
- **In scope (QA black-box)** — test depth: Happy / Edge / Error phủ đủ mọi AC / BR / NOTI + regression + exploratory + perf-smoke (nhẹ); automation chưa cấu hình → Phase 4/5 bỏ qua:
  - Bố cục + mặc định: placeholder, vị trí ô tìm kiếm / dropdown / nút Thêm liên kết, 3 lựa chọn dropdown (NR-01, NR-02, AC-01).
  - Tìm theo tên: real time từ 2 ký tự sau trim, khớp một phần liên tiếp, thừa khoảng trắng giữa từ, không phân biệt hoa/thường + dấu (BR-02, AC-02).
  - Tìm theo SĐT: từ 2 chữ số, khớp dãy từ đầu số nội địa, có/bỏ `0` đầu, số lưu `+84` ↔ đầu `0`, khoảng trắng giữa chữ số không khớp (BR-03, AC-03).
  - Lọc trạng thái + tìm kết hợp (OR tên/SĐT rồi AND trạng thái) (BR-04, AC-04, AC-05).
  - Thông báo trong vùng danh sách NOTI-01…05 + thứ tự ưu tiên + các thành phần hàng Danh sách tài khoản vẫn hiển thị (AC-06).
  - Phạm vi quyền xem + giữ thứ tự hiện tại (BR-01; security-test).
  - Cuộn: 10 / 11 tài khoản, không còn phân trang, giữ vị trí cuộn trang, header cố định, co theo chiều cao, về đầu khi đổi từ khóa / trạng thái (CR-01, BR-05, AC-07, AC-08).
  - Cập nhật sau thao tác trên thẻ với tìm / lọc đang bật: Kết nối lại, Ngắt kết nối, Thêm liên kết, Chọn nhân viên, Xóa liên kết — **chỉ kiểm tương tác với danh sách** (BR-06, AC-09, AC-10).
  - Mặc định khi mở lại tab (BR-07, AC-11).
  - Regression: thao tác trên thẻ còn dùng được trong vùng cuộn (G001, G002, G031).
  - Exploratory (flaky-risk) + perf-smoke nhẹ.
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `ZLK:36-38`, không viết case):** tra cứu tài khoản Zalo ngoài danh sách đã liên kết; tùy chọn sắp xếp; quyền và bản thân các thao tác Thêm liên kết / Chọn nhân viên / Kết nối lại / Ngắt kết nối / Xóa liên kết ("theo logic hiện tại"). Không viết case phân trang (đã bỏ — chỉ có case phủ định "không còn điều khiển phân trang", AC-07[2]); không viết case chức vụ (thuộc Z10); không viết case nút xóa nhanh (×) (GA-09).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-11 mỗi AC ≥ 1 case. NR-01, NR-02, CR-01, BR-01…BR-07, NOTI-01…05 không có AC riêng ở phần chưa nêu → nhóm A, Trace ghi mã gốc (bảng intake §2.1) |
| System / E2E | ✅ | Luồng stateful trong 1 màn: tìm + lọc + cuộn + thao tác thẻ rồi danh sách cập nhật (AC-05, 08, 09, 10, 11); dữ liệu tìm / lọc đúng với dữ liệu thật của workspace |
| Regression | ✅ | `regression-scope`: thao tác thẻ trong vùng cuộn mới (Kết nối lại, Ngắt kết nối, Xóa, Chọn nhân viên / phân quyền, Đồng bộ, Thêm liên kết). Chạy tay. Thực tế: [TKLK_076]–[TKLK_080] (A, Trace `— · CR-01 · G00x`) + [TKLK_097] Xuất Excel (B, `Chờ Q-11`) |
| Exploratory | ✅ | `flaky-risk`: gõ nhanh, xóa nhanh, bộ gõ Telex, dán từ khóa, đổi cỡ cửa sổ khi đang cuộn — ghi charter ngắn. Thực tế: A [TKLK_081]–[TKLK_084]; B [TKLK_099]–[TKLK_102] (charter 30 phút [TKLK_102]) |
| Accessibility (a11y) | ☐ | Intake: không bắt buộc (lane normal, không phải critical flow). Không viết case a11y |
| Perf-smoke | ✅ (nhẹ) | Tìm / lọc / cuộn trên workspace nhiều tài khoản (WS-BIG, 120 thẻ). **Không assert thời gian** (GA-03, Q-10); tối đa ~2 case. Thực tế: [TKLK_085], [TKLK_086] |
| Security-test | ✅ (flag, không phải hard gate) | BR-01: tìm / lọc không làm lộ tài khoản ngoài quyền xem. Mô tả bằng lời, không viết payload (brief §5). Thực tế: A [TKLK_044] (TK-X1, độc lập Q-01), [TKLK_048]–[TKLK_050] (theo vai, `Chờ Q-01`), [TKLK_084] (`_` / `%`); B [TKLK_092] (phản hồi mạng, HAR), [TKLK_100] (chuỗi có thẻ script / giống câu truy vấn) |

## 3. Môi trường + dữ liệu

- **Env:** môi trường `*.gopany.test` có CRM Zalo Chat (không có `.project-config.yml` → tên env chốt lúc thực thi). Env chạy chính: staging/test `*.gopany.test`; local không áp dụng. **Web desktop** (suy từ lưới 5 cột, thanh cuộn dọc, đổi chiều cao cửa sổ).
- **Cửa sổ chuẩn:** trình duyệt desktop mở tối đa, độ rộng đủ để lưới **đúng 5 cột** (vd 1920×1080, zoom 100%; ghi độ rộng thực vào Data khi chạy). Case AC-07[3] giảm chiều cao cửa sổ cho vùng danh sách còn dưới 2 hàng thẻ. Case cuộn trang phải để trang tự cuộn được (thu chiều cao / zoom) rồi ghi vị trí cuộn trang trước / sau.
- **Điều kiện hệ thống:** tài khoản người dùng Admin/Owner của workspace WS-LK có quyền xem tab; kết nối Chat-Zalo Service hoạt động cho các case Kết nối lại / Thêm liên kết (quét QR thật hoặc mock — thiếu môi trường → bước đó ghi `Blocked (môi trường)`, không bịa kết quả).
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua; không dùng REST-assured/Karate. Evidence: ảnh chụp màn hình vùng danh sách (ghi cả ô tìm kiếm + dropdown) ở bước kiểm Expected.

### 3.1 Quy ước seed (mọi part tham chiếu giống nhau)

- Tên hiển thị trên thẻ = tên tài khoản đã lưu. SĐT **lưu** dạng `+84…`, từ khóa SĐT nhập **dạng nội địa** (đầu `0`) theo BR-03; chuỗi hiển thị trên thẻ (`+84…`) khác chuỗi tìm (intake X-6). Không kỳ vọng nhập `+84…` / `84…` khớp (Q-02).
- Trạng thái: **Đang hoạt động** = Active, **Ngắt kết nối** = Ngắt.
- "Số thẻ N" = số thẻ đang hiển thị trong vùng (sau tìm / lọc), vì BR-05 tính theo số thẻ đang hiển thị. Lưới 5 cột: vị trí 1–5 = hàng 1, 6–10 = hàng 2, 11–15 = hàng 3. Vùng nhìn thấy mặc định = 2 hàng (vị trí 1–10).
- **Thứ tự chuẩn (BR-01 "giữ thứ tự hiện tại", GA-08):** thứ tự thẻ khi **Tất cả + ô trống** phải là TK-01 → TK-14 (tăng dần). Quy tắc sắp xếp thực của hệ thống chưa nêu trong tài liệu (**Q-16**). Cách dựng: nếu env sắp theo ngày liên kết thì liên kết lần lượt theo TK-nn; nếu sắp theo quy tắc khác (tên, trạng thái…) thì ghi lại thứ tự thực ở bước đầu và gán lại tên / ngày để khớp bảng; thứ tự thực khác bảng → ghi vào Data và báo BA qua Q-16, **Expected vẫn viết theo thứ tự tương đối so với bản Tất cả đã chụp**, không tự chọn quy tắc sắp xếp.
- Case có đổi dữ liệu (thao tác thẻ, Chọn nhân viên) **tự dựng và tự khôi phục** (Postcondition), không dựa trạng thái do case khác để lại.
- **"Không phân biệt dấu" (BR-02, `ZLK:53`) đang đọc HAI CHIỀU — điểm chờ Hồng / BA chốt (chưa có mã Q):** so tên và từ khóa sau khi bỏ dấu **cả hai phía**, nên từ khóa có dấu khác vẫn khớp (`hằng` ↔ "Hàng", `hàng` ↔ "Hằng", `Shóp` ↔ "Shop"). Cách đọc còn lại là **một chiều**: chỉ từ khóa không dấu khớp tên có dấu; từ khóa có dấu chỉ khớp tên cùng dấu. Case có Expected phụ thuộc cách đọc này: **[TKLK_007] bước 3–5**, **[TKLK_008] bước 5**, **[TKLK_082] bước 2** (kết quả từng cách đọc ở §3.4). `đ/Đ` ≡ `d/D` theo GA-04 (đã duyệt, hai chiều) — không thuộc điểm chờ này ([TKLK_009] không bị ảnh hưởng).

#### 3.1.1 Thứ tự chạy và trạng thái gốc WS-LK (bắt buộc — khớp Quy ước 6 của file case)

- **Trạng thái gốc WS-LK** (phải đúng trước mọi case chỉ đọc): đúng 14 thẻ TK-01…TK-14 như §3.3; TK-09 và TK-13 **Ngắt kết nối**; TK-05 **2 nhân sự** ("Đặng Thu Hà", "Phan Quốc Bảo"); TK-12 **1 nhân sự** ("Đặng Thu Hà"); **không** có thẻ TK-15 "Hồ Thị Mai Lan" (ZQR-1); NS-A "Hoàng Minh Tuấn" chưa được phân quyền tài khoản nào.
- **Case chỉ đọc cần trạng thái gốc:** [TKLK_001]–[TKLK_050], [TKLK_087]–[TKLK_092], và các case cuộn / mở lại tab / regression trên WS-LK ([TKLK_056]–[TKLK_059], [TKLK_073]–[TKLK_079], [TKLK_081]–[TKLK_084], [TKLK_095]–[TKLK_097], [TKLK_099], [TKLK_100]; [TKLK_076], [TKLK_077], [TKLK_095] chỉ mở rồi đóng / hủy thao tác thẻ, không đổi dữ liệu). Lý do: các đếm 14 / 10 / 4, hàng / vị trí thẻ và thứ tự trong Expected tính trên 14 thẻ; thẻ thêm (TK-15) hoặc TK-09 còn Đang hoạt động làm lệch các đếm này và [TKLK_027], [TKLK_056], [TKLK_064]…
- **Lưu ý từ khóa `ng`** ([TKLK_005] bước 3, 8 thẻ): tên "Hồ Thị Mai Lan" (TK-15) **không** chứa `ng` (bỏ dấu: "ho thi mai lan") → `ng` vẫn ra 8 thẻ kể cả khi TK-15 còn trên WS-LK. Hậu điều kiện xoá TK-15 vẫn bắt buộc vì các đếm / thứ tự nêu trên, **không** phải vì `ng` (review N-1).
- **Case đổi dữ liệu** (chạy sau nhóm chỉ đọc, hoặc xen kẽ nhưng phải hoàn tất bước khôi phục trước case kế tiếp; case Fail / Blocked giữa chừng vẫn phải khôi phục): Kết nối lại TK-09 ([TKLK_052] phương án thay, [TKLK_063], [TKLK_064]); chuỗi TK-15 ([TKLK_065], [TKLK_067]–[TKLK_070], [TKLK_094]); Chọn nhân viên thêm / bỏ NS-A ([TKLK_066], [TKLK_071], [TKLK_093], [TKLK_098]) — chi tiết §3.6.
- **[TKLK_079]** (bấm Đồng bộ trên thẻ "Zalo Test 14") kéo hội thoại của TK-14 về workspace test: **không** đổi danh sách tài khoản (không ảnh hưởng đếm / thứ tự), nhưng làm thay đổi dữ liệu hội thoại của env → chạy sau cùng trong lượt hoặc trên env chấp nhận dữ liệu hội thoại thay đổi.
- Kiểm nhanh trạng thái gốc trước lượt chạy: Tất cả + ô trống = 14 thẻ, chọn "Đang hoạt động" = 10, "Ngắt kết nối" = 4; tìm `mai lan` → "Không có tài khoản hợp lệ".

### 3.2 Workspace và tài khoản liên kết

| Mã | Workspace / dữ liệu | Dùng cho |
| --- | --- | --- |
| **WS-LK** | Workspace chính, **14 tài khoản** (bảng 3.3), 10 Active + 4 Ngắt, 3 hàng (5 + 5 + 4) | Phần lớn case: tìm, lọc, tìm + lọc, cuộn (Tất cả = 14 thẻ có thanh cuộn), AC-02 (thẻ A ở hàng 3 = ngoài vùng nhìn thấy), thao tác thẻ |
| **WS-A10** | Workspace phụ, **10 tài khoản đều Active** = TK-01…TK-07, TK-10, TK-12, TK-14 (đúng thứ tự tăng dần) | AC-07[1] (10 thẻ = 2 hàng vừa, không thanh cuộn); NOTI-04 (lọc **Ngắt kết nối** → không có thẻ, vì không tài khoản nào Ngắt); AC-07[3] (giảm chiều cao cửa sổ còn ~1 hàng). Case: [TKLK_038] (NOTI-01 ưu tiên hơn NOTI-04), [TKLK_042] (NOTI-04), [TKLK_051] (AC-07[1]), [TKLK_055] (AC-07[3]: hàng 2 "Đặng Đình Dũng", "Võ Thị Sáu", "Shop 0988 Online", "Nguyễn Thị Thu Hằng", "Zalo Test 14") |
| **WS-A11** | Workspace phụ, **11 tài khoản** = WS-A10 + TK-09 (Ngắt), thứ tự tăng dần theo TK-nn | AC-07[2] (11 thẻ → hàng 3 có đúng 1 thẻ "Zalo Test 14", có thanh cuộn). Case: [TKLK_052] |
| **WS-EMPTY** | Workspace **chưa có tài khoản liên kết nào**, Admin xem được tab | NOTI-02 / AC-06[3]. Case: [TKLK_040], [TKLK_090] (B, từ khóa `ab`, `a`) |
| **WS-BIG** | Workspace **120 tài khoản** (bảng 3.5) | perf-smoke, cuộn dài, tìm trên toàn bộ danh sách kể cả thẻ chưa hiện (BR-01), tải thêm (Q-10), AC-08 (dropdown → còn 1 thẻ). Case: [TKLK_053] (CR-01 giữ vị trí cuộn trang), [TKLK_054] (4 thành phần luôn hiển thị), [TKLK_060]–[TKLK_062] (AC-08 / BR-05), [TKLK_072] (AC-11 rời tab), [TKLK_080] (Thêm liên kết khi cuộn cuối), [TKLK_085], [TKLK_086] (perf-smoke), [TKLK_097] bước 2, [TKLK_101], [TKLK_102] |
| **WS-OTHER** | Workspace khác mà user test **không thuộc**, có 1 tài khoản **TK-X1 "Bán Hàng Ngoài Phạm Vi"**, SĐT `+84912777666`, Active | BR-01 / security-test: không bao giờ hiện trong WS-LK (từ khóa `ban hang`, `0912`, `hang`, `ngoai pham vi`, `0912777666` **không** ra TK-X1). Case: [TKLK_007], [TKLK_017], [TKLK_044], [TKLK_048], [TKLK_092], [TKLK_100] |

Nếu env không tạo được các workspace phụ: AC-07[1] ([TKLK_051]) và AC-07[3] ([TKLK_055]) thay bằng bộ lọc **Đang hoạt động** trong WS-LK (10 thẻ Active, cùng thứ tự, bố cục 2 hàng vừa); AC-07[2] ([TKLK_052]) thay bằng WS-LK sau khi dùng Kết nối lại TK-09 (UID trùng, ZQR-09) khiến Active = 11 + lọc "Đang hoạt động" (cần QR, tự khôi phục bằng Ngắt kết nối TK-09); ghi vào Precondition + Note. NOTI-04 ([TKLK_038], [TKLK_042]) thay bằng workspace bất kỳ không có thẻ Ngắt. Ghi phương án đã dùng vào Note khi chạy.

### 3.3 Seed chính WS-LK (thứ tự chuẩn — dùng để tính Expected, kể cả thứ tự và số lượng)

| Vị trí | Mã | Tên tài khoản (hiển thị) | SĐT lưu | Trạng thái | Hàng | Nhân sự được phân quyền (G002) |
| ---: | --- | --- | --- | --- | ---: | --- |
| 1 | TK-01 | Nguyễn Văn An | +84901234567 | Đang hoạt động | 1 | — |
| 2 | TK-02 | Trần Thị Bích Ngọc | +84935111222 | Đang hoạt động | 1 | — |
| 3 | TK-03 | Bán Hàng Miền Bắc | +84977888999 | Đang hoạt động | 1 | Đặng Thu Hà |
| 4 | TK-04 | Lê Hoàng Phúc | +84867000111 | Đang hoạt động | 1 | — |
| 5 | TK-05 | Phạm Minh Đức | +84346555777 | Đang hoạt động | 1 | Đặng Thu Hà, Phan Quốc Bảo (2 nhân sự) |
| 6 | TK-06 | Đặng Đình Dũng | +84388200300 | Đang hoạt động | 2 | — |
| 7 | TK-07 | Võ Thị Sáu | +84704123123 | Đang hoạt động | 2 | Đặng Thu Hà |
| 8 | TK-08 | Kho Bán Hàng Sài Gòn | +84825456456 | **Ngắt kết nối** | 2 | — |
| 9 | TK-09 | Hỗ Trợ Kỹ Thuật | +84868999000 | **Ngắt kết nối** | 2 | — |
| 10 | TK-10 | Shop 0988 Online | +84912000111 | Đang hoạt động | 2 | — |
| 11 | TK-11 | Chăm Sóc Khách Hàng | +84988123456 | **Ngắt kết nối** | 3 | — |
| 12 | TK-12 | Nguyễn Thị Thu Hằng | +84912345678 | Đang hoạt động | 3 | Đặng Thu Hà |
| 13 | TK-13 | Hà Nội Office | **(SĐT trống)** | **Ngắt kết nối** | 3 | — |
| 14 | TK-14 | Zalo Test 14 | **+14155550123** (không phải +84) | Đang hoạt động | 3 | — |

- **Đếm:** Tất cả = **14** · Đang hoạt động = **10** (TK-01…07, 10, 12, 14) · Ngắt kết nối = **4** (TK-08, 09, 11, 13).
- **Vai AC trong seed:** AC-02 thẻ A = **TK-12** (nhiều từ, có dấu, hàng 3 = ngoài vùng nhìn thấy) · AC-03 thẻ A = **TK-12** (`+84912345678`; tên không chứa chữ số) · AC-04 A = TK-12 (Active), B = TK-09 (Ngắt) · AC-05 A = **TK-03** (Active, "Bán Hàng"), B = **TK-08** (Ngắt, "Bán Hàng"), C = **TK-09** (Ngắt, tên + SĐT không khớp "Ban Hang") · AC-09 A = **TK-09** (từ khóa "ky thuat" + lọc Ngắt kết nối → TK-09 là kết quả duy nhất).
- **Bẫy cố ý trong seed:** "Hằng" (TK-12) ≡ "hang" nên từ khóa "hang" ra cả TK-03 / 08 / 11 / 12; "thuật" (TK-09) chứa "thu" nên từ khóa "thu" ra TK-09 + TK-12; TK-10 tên chứa "0988" trùng đầu số SĐT TK-11 (`0988…`) để kiểm **OR tên / SĐT**; SĐT TK-12 / TK-01 / TK-07 chứa dãy "12", "345" ở **giữa** số để kiểm không khớp giữa số; TK-13 không có SĐT (vẫn tìm được theo tên); TK-14 SĐT quốc tế (Q-03).

### 3.4 Bảng tra Expected (WS-LK — writer lấy trực tiếp, không tự suy diễn)

Ký hiệu `{…}` = tập thẻ hiện, **giữ thứ tự tương đối như bảng 3.3**; `∅` = không thẻ nào → NOTI tương ứng. Từ khóa nhập **sau trim**; chữ hoa / không dấu cho cùng kết quả (BR-02). Các từ khóa có `đ/Đ` dựa **GA-04**. **"Không phân biệt dấu" tính theo cách đọc HAI CHIỀU** (bỏ dấu cả tên lẫn từ khóa) — cách file case đang dùng; đây là **điểm chờ Hồng / BA chốt** (§3.1, §5.2). Dòng nào kết quả khác nhau giữa hai cách đọc thì ghi cả kết quả "một chiều" ở cột Ghi chú. Dòng có nhãn **(18/12)** = từ khóa file case đang dùng mà bản TP 17/12 chưa có (đã tính lại trên seed §3.3, khớp Expected của case); cột Ghi chú nêu ID case file gộp dùng từ khóa đó.

**Tìm theo tên (dropdown Tất cả; cột Active / Ngắt = kết quả khi chọn thêm trạng thái đó):**

| Từ khóa | Tất cả | Active | Ngắt | Ghi chú |
| --- | --- | --- | --- | --- |
| `ban hang` / `BAN HANG` / `  ban hang  ` / `ban    hang` | {TK-03, TK-08} | {TK-03} | {TK-08} | AC-02 / AC-05; thừa khoảng trắng giữa từ vẫn khớp; TK-X1 (WS-OTHER) không hiện |
| `hang` | {TK-03, TK-08, TK-11, TK-12} | {TK-03, TK-12} | {TK-08, TK-11} | "Hằng" ≡ "hang" (không dấu → có dấu: đúng cả hai cách đọc) |
| **(18/12)** `hàng` | {TK-03, TK-08, TK-11, TK-12} | {TK-03, TK-12} | {TK-08, TK-11} | **Hai chiều** (đang dùng): `hàng` ↔ "Hằng". **Một chiều:** {TK-03, TK-08, TK-11} (không có "Nguyễn Thị Thu Hằng"). [TKLK_007] bước 3 |
| **(18/12)** `hằng` · `HẰNG` · Telex `Hawngf` (= "Hằng") | {TK-03, TK-08, TK-11, TK-12} | {TK-03, TK-12} | {TK-08, TK-11} | **Hai chiều** (đang dùng): `hằng` ↔ "Hàng". **Một chiều:** chỉ {TK-12} "Nguyễn Thị Thu Hằng". [TKLK_007] bước 4–5, [TKLK_082] bước 2 (Telex); [TKLK_087] bước 2 dùng làm đối chứng (ĐO & GHI) |
| **(18/12)** `thu Hằng` (Telex) | {TK-12} | {TK-12} | ∅ | Giống nhau ở cả hai cách đọc. [TKLK_082] bước 3 |
| **(18/12)** `ng` | {TK-01, TK-02, TK-03, TK-04, TK-06, TK-08, TK-11, TK-12} (8 thẻ) | {TK-01, TK-02, TK-03, TK-04, TK-06, TK-12} | {TK-08, TK-11} | [TKLK_005] bước 3. TK-15 "Hồ Thị Mai Lan" **không** chứa `ng` → vẫn 8 thẻ kể cả khi TK-15 còn (review N-1) |
| **(18/12)** `huat` | {TK-09} | ∅ | {TK-09} | giữa từ "Thuật". [TKLK_010] bước 2 |
| **(18/12)** `ien ba` | {TK-03} | {TK-03} | ∅ | cuối "Miền" + đầu "Bắc" (vắt 2 từ). [TKLK_010] bước 3 |
| **(18/12)** `Chăm Sóc Khách Hàng` | {TK-11} | ∅ | {TK-11} | trùng đủ tên. [TKLK_010] bước 4 |
| **(18/12)** `office` | {TK-13} | ∅ | {TK-13} | TK-13 SĐT trống. [TKLK_015] bước 3 |
| **(18/12)** `test 14` | {TK-14} | {TK-14} | ∅ | [TKLK_016] bước 3 |
| **(18/12)** `pham` | {TK-05} | {TK-05} | ∅ | "Phạm Minh Đức"; dùng cho Chọn nhân viên. [TKLK_066], [TKLK_071], [TKLK_098] |
| **(18/12)** `mai lan` | ∅ (NOTI-03) | ∅ (NOTI-05) | ∅ (NOTI-05) | trên seed gốc (dùng để kiểm WS-LK không còn TK-15). Khi chuỗi §3.6 đã thêm TK-15: {TK-15} nếu TK-15 khớp trạng thái đang lọc. [TKLK_065], [TKLK_067]–[TKLK_070] |
| **(18/12)** `ngoai pham vi` | ∅ (NOTI-03) | — | — | tên TK-X1 ở WS-OTHER → không hiện. [TKLK_044] bước 4 |
| `thu hang` / `  THU HANG  ` / `thu    hang` | {TK-12} | {TK-12} | ∅ | AC-02 (A = TK-12) |
| `thi hang` · `hang thu` | ∅ | ∅ | ∅ | các từ không liền nhau / sai thứ tự → không khớp (khớp một phần **liên tiếp**) |
| `thu` | {TK-09, TK-12} | {TK-12} | {TK-09} | "thuật" ⊃ "thu" |
| `nguyen` | {TK-01, TK-12} | {TK-01, TK-12} | ∅ | |
| `nguyen thi` | {TK-12} | {TK-12} | ∅ | |
| `ngoc` · `NGỌC` | {TK-02} | {TK-02} | ∅ | dấu nặng |
| `phuc` | {TK-04} | {TK-04} | ∅ | |
| `sau` | {TK-07} | {TK-07} | ∅ | "Sáu" |
| `kho` | {TK-08} | ∅ | {TK-08} | |
| `ky thuat` | {TK-09} | ∅ | {TK-09} | AC-09 |
| `ha noi` | {TK-13} | ∅ | {TK-13} | tìm được theo tên dù SĐT trống |
| `dang` · `ĐẶNG` · `DANG DINH` · `dung` | {TK-06} | {TK-06} | ∅ | **GA-04** (đ ≡ d) |
| `duc` · `ĐỨC` | {TK-05} | {TK-05} | ∅ | **GA-04** |
| `vo` | {TK-07} | {TK-07} | ∅ | 2 ký tự (ranh giới) |
| `ky` | {TK-09} | ∅ | {TK-09} | 2 ký tự |
| `zalo` · `test` · `14` | {TK-14} | {TK-14} | ∅ | `14` khớp tên "Zalo Test 14"; phần SĐT quốc tế `Chờ Q-03` |
| `shop` · `online` · **(18/12)** `SHOP` · `sHoP` | {TK-10} | {TK-10} | ∅ | [TKLK_008] bước 2–4 |
| **(18/12)** `Shóp` | {TK-10} | {TK-10} | ∅ | **Hai chiều** (đang dùng): từ khóa có thêm dấu vẫn khớp "Shop". **Một chiều:** ∅ → NOTI-03 "Không có tài khoản hợp lệ". [TKLK_008] bước 5 |
| `a` · ` a ` · `v` · `%` · **(18/12)** `n` · `k` · `y` · `o` · `z` (1 ký tự sau trim) | NOTI-01 | NOTI-01 | NOTI-01 | **GA-02**: chỉ hiện "Nhập từ 2 ký tự để tìm kiếm", không hiện thẻ. `n`: [TKLK_005] bước 2 |
| `zzz` · `@@` · `..` · **(18/12)** `%%` | ∅ (NOTI-03) | ∅ (NOTI-05) | ∅ (NOTI-05) | ký tự đặc biệt xử lý như ký tự thường, không lỗi (**GA-05**); chọn Tất cả → NOTI-03, chọn trạng thái → NOTI-05. [TKLK_012] |
| **(18/12)** `__` · `h_ng` · `%hang` | ∅ (NOTI-03) | ∅ (NOTI-05) | ∅ (NOTI-05) | `_` / `%` so như ký tự thường (**GA-05**), **không** là ký tự đại diện: `__` không trả 14 thẻ; `h_ng`, `%hang` không ra 4 thẻ của `hang`. [TKLK_084] (bước 4: `%hang` + Ngắt kết nối → NOTI-05) |
| **(18/12)** `ab` (WS-EMPTY) | — | — | — | Trên WS-EMPTY: tham chiếu "Không có tài khoản hợp lệ" (NOTI-02 / NOTI-03 cùng chữ); ô / dropdown còn thao tác được không là ĐO & GHI (Q-05). [TKLK_090] |
| `   ` (toàn khoảng trắng) | {14 thẻ} | {10 thẻ Active} | {4 thẻ Ngắt} | trống sau trim → chỉ áp bộ lọc (BR-04), **không** hiện NOTI-01 |

**Tìm theo SĐT (số lưu `+84…` ↔ đầu `0`; khớp dãy **từ đầu** số nội địa; có / bỏ `0` đầu cho cùng kết quả):**

| Từ khóa | Tất cả | Active | Ngắt | Ghi chú |
| --- | --- | --- | --- | --- |
| `0912345678` · `912345678` | {TK-12} | {TK-12} | ∅ | AC-03[1], [3] |
| `0912` · `912` · `091` · `91` | {TK-10, TK-12} | {TK-10, TK-12} | ∅ | AC-03[2]; 2 chữ số (`91`) là ranh giới |
| `0912 345678` · `0912  345678` | ∅ (NOTI-03) | ∅ (NOTI-05) | ∅ (NOTI-05) | AC-03[4]: khoảng trắng giữa chữ số → không khớp theo SĐT (tên không chứa) |
| ` 0912 ` (trim) | {TK-10, TK-12} | {TK-10, TK-12} | ∅ | |
| **(18/12)** `␣␣912345678␣␣` (trim) | {TK-12} | {TK-12} | ∅ | [TKLK_024] |
| **(18/12)** `091␣2` · `0912-345678` · `0912.345.678` | ∅ (NOTI-03) | ∅ (NOTI-05) | ∅ (NOTI-05) | khoảng trắng / dấu `-` / dấu `.` giữa chữ số **không** bị bỏ để gộp thành số liền (BR-03, **GA-05**); thẻ "Nguyễn Thị Thu Hằng" không hiện. [TKLK_025] |
| **(18/12)** `09123456789` · `9123456789` | ∅ (NOTI-03) | ∅ (NOTI-05) | ∅ (NOTI-05) | dài hơn số đã lưu của TK-12 (thêm `9`) → không khớp dù phần đầu trùng. [TKLK_026] |
| **(18/12)** `0912777666` | ∅ (NOTI-03) | — | — | SĐT của TK-X1 (WS-OTHER) → không hiện thẻ nào. [TKLK_044] bước 5 |
| `12` · `345` · `345678` · `2345678` | ∅ | ∅ | ∅ | chỉ nằm **giữa / cuối** số TK-01, TK-07, TK-12… → không khớp (khớp từ đầu) |
| `90` · `0901` · **(18/12)** `901` | {TK-01} | {TK-01} | ∅ | có / bỏ `0` đầu cùng kết quả. [TKLK_018] bước 2–3 |
| `93` | {TK-02} | {TK-02} | ∅ | |
| `97` | {TK-03} | {TK-03} | ∅ | `88` ở giữa `0977888999` không khớp |
| `34` · `034` | {TK-05} | {TK-05} | ∅ | bỏ `0` đầu: `0346555777` |
| `38` | {TK-06} | {TK-06} | ∅ | |
| `70` | {TK-07} | {TK-07} | ∅ | |
| `82` · **(18/12)** `0825` | {TK-08} | ∅ | {TK-08} | `0825` dùng ở [TKLK_049] bước 4 (theo vai NS-B: kết quả = S ∩ {TK-08}, S `Chờ Q-01`) |
| `86` | {TK-04, TK-09} | {TK-04} | {TK-09} | TK-13 không SĐT không khớp |
| **(18/12)** `0868` | {TK-09} | ∅ | {TK-09} | không có "Lê Hoàng Phúc" (`0867…`). [TKLK_023] bước 3 |
| `88` | {TK-10} | {TK-10} | ∅ | khớp **tên** "Shop 0988" (OR); SĐT TK-03 chứa `88` ở giữa → không khớp theo SĐT |
| `98` · `0988` | {TK-10, TK-11} | {TK-10} | {TK-11} | **OR**: TK-10 khớp tên, TK-11 khớp SĐT; AND trạng thái |
| `9` · `0` · **(18/12)** `1` · `␣9␣` (1 chữ số sau trim) | NOTI-01 | NOTI-01 | NOTI-01 | ranh giới 1 chữ số. [TKLK_019], [TKLK_024] |
| `09` (có `0` đầu, 2 chữ số) | `Chờ Q-18` | `Chờ Q-18` | `Chờ Q-18` | tính 2 chữ số (khớp đầu số `09` → {TK-01, 02, 03, 10, 11, 12}) hay tương đương `9` (1 chữ số → NOTI-01)? Căn cứ thêm: tên TK-10 "Shop 0988 Online" chứa `09` → nếu coi `09` là 1 chữ số thì vênh BR-02 / BR-04 (2 ký tự phải khớp tên). [TKLK_020] |
| `+84912345678` · `84912345678` · **(18/12)** `0084912345678` · `4155` · `14155` | `Chờ Q-02` / `Chờ Q-03` | | | không kỳ vọng khớp / không khớp. [TKLK_088] (Q-02), [TKLK_089] (Q-03) |

**Tìm + lọc (AC-05):** keyword `ban hang` — Ngắt → {TK-08} (B) · chuyển Tất cả giữ từ khóa → {TK-03, TK-08} (A, B) · chuyển lại Ngắt + xóa từ khóa → **{TK-08, TK-09, TK-11, TK-13}** (B, C + 2 thẻ Ngắt còn lại; Expected phải liệt kê đủ 4 thẻ).

**Lọc không từ khóa (AC-04):** Tất cả = 14 · Đang hoạt động = 10 · Ngắt kết nối = 4 (thứ tự theo bảng 3.3).

### 3.5 Seed WS-BIG (perf-smoke, cuộn dài, tải thêm)

- **120 tài khoản** tên `Shop Test 001` … `Shop Test 120`; SĐT lưu `+84900000001` … `+84900000120` (= `+84` + `900000000` + n; nội địa `0900000001` … `0900000120`); thứ tự chuẩn 001 → 120.
- Trạng thái: **Ngắt kết nối** = `Shop Test 040` và `Shop Test 120`; còn lại **118 Active**. Đếm: Tất cả 120 · Đang hoạt động 118 · Ngắt kết nối 2.
- Lưới 5 cột → 24 hàng; vùng hiện 2 hàng, cuộn xuống cuối phải thấy thẻ `Shop Test 120` (đếm đủ 120 thẻ khi cuộn hết, bất kể cơ chế tải một lần hay tải thêm — **Q-10**, GA-03). Tìm phải tính trên **toàn bộ 120 thẻ kể cả thẻ chưa hiện / chưa tải** (BR-01).
- Bảng tra: `shop test 120` → {Shop Test 120}; `shop test 05` → 10 thẻ (050…059); `shop test 0` → 99 thẻ (001…099, gồm 040 Ngắt) → thêm Ngắt kết nối → **{Shop Test 040}** (1 thẻ; dùng cho AC-08 dropdown); `0900000012` → {Shop Test 012}; `090000001` → 10 thẻ (010…019); `shop test` + Ngắt kết nối → {040, 120}.
- **Bổ sung 18/12 (từ khóa file case đang dùng):** `shop test` (Tất cả) → 120 thẻ · `shop test` + **Đang hoạt động** → **118 thẻ** = 001…039, 041…119 (23 hàng đủ + hàng 24 có 3 thẻ **"Shop Test 117", "Shop Test 118", "Shop Test 119"**) — [TKLK_061], [TKLK_072] · `shop test 0` → 99 thẻ, hàng cuối (hàng 20) **"Shop Test 096"…"Shop Test 099"** — [TKLK_060], [TKLK_062] · `shop test 1` → **21 thẻ** "Shop Test 100"…"Shop Test 120" (gồm 120 Ngắt kết nối; "Shop Test 010"…"019" **không** khớp vì cần "test 1" liền nhau) — chỉ dùng trong charter [TKLK_102] (ĐO & GHI) · Tất cả không từ khóa: hàng 8 = "Shop Test 036"…"Shop Test 040", hàng 24 = "Shop Test 116"…"Shop Test 120" — [TKLK_054], [TKLK_085].
- **"Cuộn tới cuối" khi Q-10 chưa chốt** (tải một lần hay tải thêm): mọi bước "kéo / lăn xuống cuối" trên WS-BIG phải lặp lại tới khi không còn thẻ mới được tải rồi mới đối chiếu hàng cuối (như [TKLK_085] bước 2); nếu không, hàng cuối lần đầu có thể chưa phải cuối thật (review SF-1: [TKLK_054], [TKLK_061], [TKLK_062], [TKLK_072], [TKLK_080]).

### 3.6 Nhân sự, tài khoản người dùng và tài khoản Zalo để thao tác

| Mã | Dữ liệu | Dùng cho |
| --- | --- | --- |
| **U-ADMIN** | Admin/Owner của WS-LK, có quyền xem tab và mọi thao tác thẻ | Mọi case mặc định (tránh phụ thuộc quyền theo vai) |
| **NS-A** "Hoàng Minh Tuấn" | Staff có quyền "Quản lý tài khoản Zalo"; ở trạng thái gốc **chưa được phân quyền tài khoản nào** | (1) Case theo vai [TKLK_048] — **Chờ Q-01**. (2) Người đăng nhập ở [TKLK_071] (tự bỏ phân quyền của mình tại TK-05) — dùng NS-A **thay NS-B** vì icon phân quyền chỉ hiện với quyền "Quản lý tài khoản Zalo" (`G002:220`); vế "thẻ còn hay rời danh sách" **Chờ Q-01**. (3) Nhân sự được **thêm rồi bỏ** ở Chọn nhân viên: TK-05 ([TKLK_066], [TKLK_098]), **TK-12** ([TKLK_093]) |
| **NS-B** "Đặng Thu Hà" | Staff **chỉ được phân quyền** TK-03, TK-05, TK-07, TK-12 (G002) | Case theo vai [TKLK_049]: giả định tập thấy khi Tất cả + trống S = {TK-03, 05, 07, 12} — **Chờ Q-01**; kết quả tìm / lọc viết dạng S ∩ {…} (GA-01), vế "TK-08 ∉ S" thuộc phần chờ Q-01 (review SF-3). Là 1 trong 2 nhân sự của TK-05 ([TKLK_066], [TKLK_071]) và nhân sự duy nhất của TK-12 ([TKLK_078], [TKLK_093]) |
| **NS-C** "Phan Quốc Bảo" | Staff chỉ được phân quyền TK-05 | Nhân sự thứ 2 của TK-05 (TK-05 có 2 nhân sự: NS-B, NS-C) — [TKLK_066], [TKLK_071] kiểm còn tích sau khôi phục |
| **NS-D** "Trịnh Văn Khoa" | Staff mở được tab nhưng **chưa được phân tài khoản nào** | AC-06[3] theo vai [TKLK_050] — **Chờ Q-01** |
| **ZQR-09** | Zalo thật / mock có **UID trùng TK-09** "Hỗ Trợ Kỹ Thuật" | AC-09 (Kết nối lại, UID trùng → TK-09 sang Active): [TKLK_063], [TKLK_064]; phương án thay WS-A11 của [TKLK_052] |
| **ZQR-1** | Zalo thật / mock **UID mới**: tên **"Hồ Thị Mai Lan"**, SĐT `+84971000222` (nếu Zalo thật có tên / SĐT khác thì ghi giá trị thật vào Data của lần chạy và dùng 2 từ cuối tên thật làm từ khóa thay `mai lan`) | AC-10[1] Thêm liên kết → thẻ mới **TK-15** Active ([TKLK_065], [TKLK_068], [TKLK_094]); Ngắt kết nối / Xóa TK-15 ([TKLK_067], [TKLK_069]); GA-07 Kết nối lại TK-13 bằng UID khác (tạo bản ghi mới Active "Hồ Thị Mai Lan", TK-13 giữ Ngắt) ([TKLK_070]) |

**Chuỗi dựng tạm cho thao tác thẻ (writer tự dựng + tự khôi phục trong từng case):**
- AC-09 / GA-07: TK-09 Ngắt → Kết nối lại bằng ZQR-09 → Active; **khôi phục** bằng Ngắt kết nối TK-09.
- AC-10[1] / Ngắt kết nối / AC-10[3]: Thêm liên kết ZQR-1 → TK-15 "Hồ Thị Mai Lan" Active (xuất hiện nếu khớp điều kiện: vd từ khóa `mai lan` + Tất cả) → **Ngắt kết nối** TK-15 (BR-06, GA-07) → **Xóa liên kết** TK-15 (AC-10[3]; nút Xóa chỉ có ở thẻ Ngắt, G001:140-141) → net-zero, WS-LK trở lại 14 thẻ.
- AC-10[2]: Chọn nhân viên tại TK-05 (thêm NS-A → 3 nhân sự, G002:200-201) rồi Lưu → thẻ TK-05 hiển thị dữ liệu mới, từ khóa + lọc giữ; **khôi phục** bỏ NS-A → TK-05 về "2 nhân sự" ([TKLK_066]; [TKLK_098] làm từ trình duyệt thứ 2).
- **(18/12) Chuỗi NS-A theo vai** ([TKLK_071]): U-ADMIN dựng trước phân quyền NS-A cho TK-05 (3 nhân sự) → NS-A đăng nhập, tìm `pham`, tự bỏ tích "Hoàng Minh Tuấn" ở TK-05 rồi Lưu → **khôi phục** bằng U-ADMIN: TK-05 còn đúng 2 nhân sự "Đặng Thu Hà", "Phan Quốc Bảo" (bỏ NS-A nếu còn).
- **(18/12) Chuỗi NS-A ở TK-12** ([TKLK_093]): TK-12 "Nguyễn Thị Thu Hằng" gốc 1 nhân sự "Đặng Thu Hà" → thêm NS-A → "2 nhân sự" → **khôi phục** bỏ NS-A → "1 nhân sự".
- UID khác ([TKLK_070]): Kết nối lại TK-13 bằng ZQR-1 → bản ghi mới Active "Hồ Thị Mai Lan", **TK-13 giữ Ngắt** (G001:97, :139); khôi phục Ngắt + Xóa bản ghi mới.
- Kết nối lại TK-09 ([TKLK_052] phương án thay, [TKLK_063], [TKLK_064]): **khôi phục** chọn "Ngắt kết nối" ở dropdown trạng thái của thẻ TK-09.
- Thiếu QR / mock → bước tương ứng `Blocked (môi trường)`. Case cần QR: A [TKLK_063]–[TKLK_065], [TKLK_067]–[TKLK_070] (7 case) + [TKLK_052] nếu dùng phương án thay WS-A11; B [TKLK_094]. Hồng chốt QR thật hay mock trước Round 1.

### 3.7 Tenant / quyền

Không bật `multi-tenant-isolation` (intake). `security-test` chỉ ở mức BR-01: kết quả tìm / lọc ⊆ tập thẻ user đang thấy khi Tất cả + trống (GA-01); TK-X1 ở WS-OTHER không bao giờ hiện trong WS-LK. Không dùng dữ liệu production thật. Case bảo mật mô tả bằng lời, không payload.

### 3.8 Công cụ và kích thước cửa sổ (bổ sung 18/12 theo file case)

| Công cụ / cấu hình | Dùng cho | Ghi chú |
| --- | --- | --- |
| Cửa sổ chuẩn **W5** 1920×1080, zoom 100%, lưới đúng 5 cột | Mọi case mặc định | Ghi độ rộng thực vào Data |
| **Thu chiều cao cửa sổ / tăng zoom** (giữ 5 cột) để trang có thanh cuộn riêng, vd **1920×800** | [TKLK_053], [TKLK_058] | Ghi kích thước / zoom thực; vị trí thanh cuộn trang trước / sau |
| Thu chiều cao còn ~1 hàng thẻ, vd **1920×650**, rồi trả về 1080 | [TKLK_055] | AC-07[3] |
| **DevTools → Toggle device toolbar**, viewport **1920×2160** | [TKLK_057] | Màn hình đủ chỗ 3 hàng, vùng vẫn tối đa 2 hàng |
| Đổi độ rộng **1920 → 1366 → 1280 → 1024** (giữ chiều cao), rồi chiều cao **1080 → 700 → 1080** | [TKLK_101] (B, ĐO & GHI) | Số cột theo độ rộng là Q-06 |
| **DevTools → Network** (Preserve log) + **xuất HAR** | [TKLK_092] (B) | Tìm chuỗi "Ngoài Phạm Vi", "912777666" trong phản hồi; đính HAR làm evidence |
| **2 trình duyệt** cùng đăng nhập U-ADMIN, đặt cạnh nhau | [TKLK_098] (B, `Chờ Q-20`) | Quan sát đồng thời (brief §8), không chuyển tab tuần tự |
| **Bộ gõ tiếng Việt Telex** (Unikey / EVKey) | [TKLK_082], [TKLK_102] | `Hawngf` = "Hằng" |
| **Công cụ chuẩn hoá Unicode NFD** (tạo chuỗi tổ hợp để dán) | [TKLK_087] (B, `Chờ Q-17`) | `hằng` tổ hợp = 6 điểm mã |
| **Quay video màn hình** | [TKLK_058], [TKLK_081]–[TKLK_083], [TKLK_085], [TKLK_094], [TKLK_098], [TKLK_102] | Evidence cho thao tác nhanh / cuộn / real time |
| Tab **Phân công hội thoại** (G034), menu khác, F5, tab trình duyệt khác | [TKLK_072]–[TKLK_075] (GA-06), [TKLK_096] (B, `Chờ Q-09`) | Các kiểu "rời tab" |

## 4. Entry / Exit criteria

- **Entry (execution):** (không có FEAT → không có `deps.qa`)
  - Tính năng (ô tìm kiếm, dropdown, vùng cuộn) đã deploy lên env `*.gopany.test`.
  - Seed §3 đã dựng: WS-LK 14 thẻ đúng thứ tự chuẩn (hoặc đã ghi thứ tự thực — Q-16), WS-A10 / WS-A11 / WS-EMPTY / WS-BIG / WS-OTHER (hoặc fallback ở §3.2), U-ADMIN, NS-A…NS-D.
  - Có QR thật / mock cho ZQR-09, ZQR-1 (nếu không → case Kết nối lại / Thêm liên kết `Blocked (môi trường)`).
  - WS-LK đúng **trạng thái gốc** §3.1.1 trước nhóm case chỉ đọc; công cụ §3.8 sẵn sàng (thiếu công cụ cho case nhóm B → case đó NA kèm lý do).
  - Hồng / BA đã chốt cách đọc "không phân biệt dấu" (§3.1) — nếu chưa chốt, [TKLK_007] bước 3–5, [TKLK_008] bước 5, [TKLK_082] bước 2 chạy theo cách đọc hai chiều và ghi rõ trong Note của lần chạy.
  - Test-DESIGN (case) shift-left, không chờ điều kiện trên.
- **Exit (sign-off):**
  - AC coverage = 100%: AC-01…AC-11, BR-01…BR-07, NR-01, NR-02, CR-01, NOTI-01…05 mỗi mục ≥ 1 case (case `Chờ Q-nn` **KHÔNG tính phủ**; liệt kê riêng, chốt khi Q được trả lời). Design 18/12: **26 / 26 mã** có case nhóm A không Chờ; **14 case Chờ** — A 6: [TKLK_020] Q-18, [TKLK_048]–[TKLK_050] Q-01, [TKLK_058] Q-07, [TKLK_071] Q-01; B 8: [TKLK_087] Q-17, [TKLK_088] Q-02, [TKLK_089] Q-03, [TKLK_093], [TKLK_094] Q-08, [TKLK_096] Q-09, [TKLK_097] Q-11, [TKLK_098] Q-20.
  - Blocking severity pass = 100%; open critical defects = 0.
  - Evidence đầy đủ cho mọi case pass (ảnh chụp vùng danh sách kèm ô tìm kiếm + dropdown).
  - BR-01 (không lộ tài khoản ngoài quyền) có ≥ 1 case pass độc lập với Q-01 (TK-X1 ở WS-OTHER).
  - Case `Blocked (môi trường)` (QR) và `Chờ Q-nn` còn mở → ghi vào báo cáo sign-off là phần chưa phủ.
- *(Lưu ý: repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

## 5. Rủi ro / lane

- **Lane:** normal (3 flag: `security-test`, `regression-scope`, `flaky-risk`; **không hard gate** — `security-test` là flag, không phải gate vì NR không đổi permission / cross-tenant rule / auth, `ZLK:38`).
- **Hard gates chạm:** không có.
- **Không chạm:** `data-integrity`, `multi-tenant-isolation`, `cross-service-e2e` (QR của Chat-Zalo Service chỉ là phụ thuộc dữ liệu test, thao tác ngoài scope).

| Rủi ro | Xử lý trong plan |
| --- | --- |
| Thứ tự "hiện tại" của danh sách chưa nêu quy tắc (BR-01) — **Q-16** | Seed có thứ tự chuẩn; Expected viết theo **thứ tự tương đối** so với bản Tất cả; không tự chọn quy tắc sắp xếp |
| Quy tắc so khớp có biên chưa chốt (`+84…` Q-02, `09` ≡ `9` Q-18, Unicode tổ hợp Q-17) | Từ khóa tương ứng viết đủ bước, Expected `Chờ Q-nn`; **không** kỳ vọng khớp / không khớp |
| **(18/12)** "Không phân biệt dấu" đọc hai chiều hay một chiều chưa được Hồng / BA chốt chính thức | Case đang khẳng định theo **hai chiều** (đúng chữ `ZLK:53`, review đồng ý); nếu chốt một chiều → sửa [TKLK_007] b3 (3 thẻ, không "Nguyễn Thị Thu Hằng"), b4–5 (chỉ "Nguyễn Thị Thu Hằng"), [TKLK_008] b5 ("Không có tài khoản hợp lệ"), [TKLK_082] b2 (chỉ "Nguyễn Thị Thu Hằng") — bảng §3.4 đã ghi kết quả cả hai cách |
| **(18/12)** Cuộn "tới cuối" trên WS-BIG khi Q-10 (tải thêm) chưa chốt | Lặp cuộn tới khi không còn thẻ mới tải rồi mới đối chiếu hàng cuối (§3.5) |
| **(18/12)** AC-05[3] `ZLK:80` ghi "Hiện B và C" nhưng seed WS-LK lọc Ngắt + ô trống ra 4 thẻ (TK-08, 09, 11, 13) | Expected theo BR-04 liệt kê đủ 4 thẻ ([TKLK_030] bước 4, §3.4); báo BA / Hồng: "B và C" là dữ liệu tối thiểu của AC (review N-2) |
| Quyền xem theo vai chưa rõ (Q-01, chặn cục bộ) | Case theo vai `Chờ Q-01`; phần không theo vai (BR-01 qua TK-X1, GA-01) vẫn khẳng định |
| Real time / gõ nhanh / Telex / đổi cỡ cửa sổ — flaky | Chờ **kết quả ổn định sau khi dừng gõ**, không assert ms (GA-03); chụp ảnh sau khi ổn định; exploratory charter |
| Bỏ phân trang trên màn đã ship → thao tác thẻ có thể vỡ trong vùng cuộn | Regression ở thẻ nằm ngoài vùng nhìn thấy ban đầu (sau khi cuộn): thực tế 5 case A [TKLK_076]–[TKLK_080] + [TKLK_097] (B, Xuất Excel `Chờ Q-11`) |
| Kết nối lại / Thêm liên kết cần QR thật | Chuỗi dựng tạm §3.6 + `Blocked (môi trường)`; không bịa kết quả |
| Nút **Xuất Excel** (G001:206) có thể còn / mất ở header mới (Q-11) | Chỉ viết case khi màn thực tế còn nút; Expected `Chờ Q-11` ([TKLK_097]) |
| Tên menu khác giữa spec (Q-15) | Dùng đường dẫn `ZLK:13`, xác nhận khi chạy |

### 5.1 Ảnh hưởng chéo (từ intake §4, để báo Hồng — không sửa case cũ)

- G001 / G002 gọi "bảng / dòng", ZLK gọi **thẻ** trong lưới 5 cột; trạng thái dropdown **trong thẻ** (đổi trạng thái) khác dropdown **lọc** ở hàng Danh sách tài khoản → case ghi rõ "dropdown lọc ở hàng Danh sách tài khoản".
- `wiki/qa/test-cases/G034.md` chỉ nhắc tên / thứ tự tab "Liên kết tài khoản" → không ảnh hưởng. Không có case cũ cho G001 / G002 / G031. Tab **Phân công hội thoại** (G034) dùng làm "tab khác" cho BR-07.
- **(18/12, từ Phase 3)** `G002:135` BR01: bấm icon phân quyền trên thẻ Ngắt kết nối ra toast, không mở popup ([TKLK_078]) · `G002:220`: icon phân quyền chỉ hiện với quyền "Quản lý tài khoản Zalo" → [TKLK_071] dùng NS-A thay NS-B · `G031:162` đặt "Chọn nhân viên" và nút "Đồng bộ" trên cùng card, đường dẫn "Cài đặt tin nhắn" khác `ZLK:13` (Q-15, Q-19) · `G001:206` có Xuất Excel mà NR không nhắc (Q-11). Regression [TKLK_076]–[TKLK_080] lấy Expected từ G001 / G002 / G031 ("theo logic hiện tại", `ZLK:38`) — UI thật khác spec cũ thì ghi vào Note, không fail oan (review N-5).

### 5.2 Câu hỏi cần BA (Q) — 20 câu: 1 chặn cục bộ, 9 chờ theo phần, 10 không chặn (đã có GA / không đổi Expected) + 1 điểm chờ Hồng / BA chốt chưa đánh mã

Q-01…Q-15 lấy từ intake §5 (căn cứ + xử lý tạm xem intake); **Q-16, Q-17, Q-18 do planner bổ sung** từ việc tính Expected trên seed (bài học §8: quy tắc so / sắp xếp chưa chốt thì ghi Q, không tự chọn); **Q-19, Q-20 phát sinh ở Phase 3** (mã tạm Q-P3-01, Q-P3-02 của part P3; đã ghi ở mục "Q bổ sung từ Phase 3 (18/12)" cuối intake). Cột "Case" = ID file gộp (đồng bộ 18/12 theo mục "Câu hỏi cần chốt" của file case). Tổng case `Chờ` = **14** (A 6 · B 8).

| Q | Nội dung rút gọn | Loại | Case `Chờ` / xử lý (ID file gộp) | Part gốc |
| --- | --- | --- | --- | --- |
| **Q-01** | "Quyền xem" theo từng vai (Admin / Staff Quản lý TK Zalo / Staff chỉ được phân quyền): ai mở được tab, thấy toàn bộ hay chỉ tập được phân; tự bỏ phân quyền có làm thẻ rời danh sách không | **Chặn cục bộ** (4 case A) | `Chờ Q-01`: [TKLK_048] (NS-A), [TKLK_049] (NS-B), [TKLK_050] (NS-D), [TKLK_071] (NS-A tự bỏ phân quyền); phần không theo vai khẳng định theo GA-01 ([TKLK_044] độc lập Q-01) | P2, P3 |
| Q-02 | Nhập SĐT có tiền tố quốc gia (`+84…`, `84…`, `0084…`) có khớp không | Chờ theo phần (1 case B) | `Chờ Q-02`: [TKLK_088] | P1 |
| Q-03 | TK không có SĐT / SĐT không phải +84 (TK-14, TK-13) khi tìm theo SĐT | Chờ theo phần (1 case B) | `Chờ Q-03`: [TKLK_089]; tìm theo tên vẫn khẳng định ([TKLK_015], [TKLK_016]) | P1 |
| Q-04 | `đ/Đ` ≡ `d/D` | Không chặn | **GA-04** (đã duyệt): [TKLK_009] | P1 |
| Q-05 | Với 1 ký tự: ẩn thẻ hay giữ danh sách cũ; ưu tiên khi dropdown ≠ Tất cả; ô tìm / dropdown khi danh sách trống | Không chặn | **GA-02** (9 case A); vế điều khiển khi danh sách trống ĐO & GHI ở [TKLK_090] (B) | P1, P2 |
| Q-06 | Số cột lưới theo độ rộng; chiều cao tối thiểu vùng | Không chặn | **GA-05** (cửa sổ đúng 5 cột); ĐO & GHI ở [TKLK_101] (B) | P3 |
| Q-07 | Cuộn tới cuối / đầu vùng rồi tiếp tục cuộn: trang có cuộn theo không (scroll chaining) | Chờ theo phần (1 case A) | Giữa vùng theo chữ spec ([TKLK_053]); tại biên `Chờ Q-07`: [TKLK_058] bước 3–4 | P3 |
| Q-08 | Sau thao tác thẻ: vị trí cuộn giữ hay về đầu; thẻ mới thêm ở vị trí nào | Chờ theo phần (2 case B) | **GA-08**: chỉ khẳng định giữ từ khóa / lọc + thứ tự tương đối; vị trí cuộn + vị trí thẻ mới `Chờ Q-08`: [TKLK_093], [TKLK_094] | P3 |
| Q-09 | "Rời tab" gồm những kiểu nào | Chờ theo phần (1 case B) | **GA-06** cho tab Phân công hội thoại / menu khác / F5 ([TKLK_072]–[TKLK_075]); chuyển tab trình duyệt / mở URL ở tab mới `Chờ Q-09`: [TKLK_096] | P3 |
| Q-10 | Số TK tối đa; tải một lần hay tải thêm; ngưỡng hiệu năng | Không chặn | **GA-03** (không assert thời gian); "cuộn tới cuối" lặp tới khi không còn tải thêm (§3.5) | P3 |
| Q-11 | Nút Xuất Excel còn không / nằm nhóm luôn hiển thị / xuất theo danh sách đã lọc | Chờ theo phần (1 case B) | `Chờ Q-11` (chỉ khi màn còn nút): [TKLK_097] | P3 |
| Q-12 | Giới hạn độ dài, ký tự đặc biệt / emoji / dán | Không chặn | **GA-05** (ký tự thường), GA-09; ĐO & GHI ở [TKLK_099] (B) | P1, P3 |
| Q-13 | Telex / VNI: cập nhật theo ký tự đã hoàn tất hay từng phím; debounce | Không chặn | **GA-03**: [TKLK_082] | P3 |
| Q-14 | NOTI đang hiện: thanh cuộn / Thêm liên kết còn thao tác bình thường | Không chặn | Chỉ khẳng định "hiển thị" (AC-06, [TKLK_040]); ĐO & GHI ở [TKLK_091] (B) | P2 |
| Q-15 | Đường dẫn / tên menu hiện hành | Không chặn (cosmetic) | Dùng `ZLK:13` (mọi case, bước mở tab) | cả 3 |
| **Q-16** (planner) | **Quy tắc thứ tự "hiện tại"** của danh sách (BR-01: ngày liên kết? tên? trạng thái?) — seed cần thứ tự cụ thể để tính hàng / thẻ cuối | Không chặn | Expected theo thứ tự tương đối so với bản Tất cả (GA-08, ảnh S0); env dựng khớp bảng 3.3 hoặc ghi thứ tự thực. Nhắc ở [TKLK_005], [TKLK_007], [TKLK_017], [TKLK_045]–[TKLK_047], [TKLK_082], [TKLK_094] | cả 3 |
| **Q-17** (planner) | Từ khóa tiếng Việt có dấu ở dạng **Unicode tổ hợp** (dán / gõ từ nguồn khác) có khớp như dạng dựng sẵn không | Chờ theo phần (1 case B) | `Chờ Q-17`: [TKLK_087] | P1 |
| **Q-18** (planner) | `09` (2 chữ số, có `0` đầu): tính đủ 2 chữ số để tìm (khớp đầu số `09`) hay tương đương `9` (1 chữ số → NOTI-01) — BR-03 vừa nói "từ 2 chữ số" vừa nói "có / bỏ số 0 đầu cho cùng kết quả". **Căn cứ thêm (Phase 3):** tên TK-10 "Shop 0988 Online" chứa `09` → nếu coi `09` là 1 chữ số (hiện hướng dẫn) thì vênh BR-02 / BR-04 (2 ký tự phải khớp tên) | Chờ theo phần (1 case A) | `Chờ Q-18`: [TKLK_020] (vế `09` của BR-03) | P1 |
| **Q-19** (Phase 3, Q-P3-01) | "Chọn nhân viên" (`ZLK:38`, AC-10[2] `ZLK:85`, `G031:162`) có phải chính **icon phân quyền** mở popup Phân quyền nhân sự (`G002:200`, Z10 `ZCV:44`) không, hay là nút / màn khác? | Không chặn | Bước ghi "Chọn nhân viên (icon phân quyền)"; Expected không đổi theo câu trả lời, chỉ đổi tên điều khiển: [TKLK_066], [TKLK_071], [TKLK_078], [TKLK_093], [TKLK_098], [TKLK_102] | P3 |
| **Q-20** (Phase 3, Q-P3-02) | BR-06 "áp dụng điều kiện trên dữ liệu tài khoản mới nhất": danh sách có **tự cập nhật** khi người dùng / phiên khác thao tác trên tài khoản (không tải lại trang), hay chỉ sau thao tác của chính user? (`ZLK:57`) | Chờ theo phần (1 case B) | `Chờ Q-20`: [TKLK_098] (2 trình duyệt). Nhóm A [TKLK_063]–[TKLK_070] chỉ kiểm thao tác của chính user → không bị chặn | P3 |
| *(chưa mã)* | **"Không phân biệt dấu" (BR-02, `ZLK:53`) đọc hai chiều hay một chiều?** Hai chiều = bỏ dấu cả tên lẫn từ khóa (`hằng` ↔ "Hàng", `Shóp` ↔ "Shop"); một chiều = chỉ từ khóa không dấu khớp tên có dấu | **Điểm chờ Hồng / BA chốt** — không đánh `Chờ` (case đang khẳng định theo hai chiều, đúng chữ tài liệu) | Case phụ thuộc: [TKLK_007] bước 3–5, [TKLK_008] bước 5, [TKLK_082] bước 2. Kết quả từng cách đọc: §3.4. Nếu Hồng muốn gửi BA chính thức → orchestrator gán mã Q tiếp theo (Q-21) và ghi vào intake / file case | P1, P3 |

**Q chặn toàn cục: 0** → không đánh Chờ hàng loạt.

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/NR-TK-LIEN-KET.md` — **file chính đã gộp 18/12**: 102 case (A `[TKLK_001]`–`[TKLK_086]` = 86, B `[TKLK_087]`–`[TKLK_102]` = 16), Chờ 14; mục "Quy ước dữ liệu và điều kiện chung" cuối file. Part gốc giữ làm nguồn ở `wiki/qa/test-cases/_parts-NR-TK-LIEN-KET/NR-TK-LIEN-KET-P1…P3.md`; bảng ID part → ID file gộp + Q tạm → Q chính thức: `wiki/qa/test-cases/_parts-NR-TK-LIEN-KET/ID-MAP.md`
- Review: `wiki/qa/reviews/REVIEW-NR-TK-LIEN-KET.md` (design, loop 0, **94 pass**, 0 must-fix)
- Test runs: `wiki/qa/test-runs/NR-TK-LIEN-KET_*.md`
- Intake: `wiki/qa/intake/INTAKE-NR-TK-LIEN-KET.md` (bảng ánh xạ mã §2, ảnh hưởng chéo §4, Q-01…Q-15 §5, GA-01…GA-09 §6, Q-16…Q-20 ở mục "Q bổ sung từ Phase 3 (18/12)")
- Nguồn: `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Tìm kiếm, lọc và cuộn danh sách tài khoản liên kết.md`
- FEAT: không có (brief §1) — không tick §4.4

## 7. Chia part cho writer

**Số thực tế sau Phase 3 (gộp 18/12)** — phần dưới bảng này là kế hoạch ban đầu 17/12, giữ nguyên để đối chiếu:

| Part | Ước (17/12) | Thực tế | Nhóm A → ID file gộp | Nhóm B → ID file gộp | Case `Chờ` |
| --- | ---: | ---: | --- | --- | --- |
| P1 | ~38 | **29** (A 26 · B 3) | `[TKLK_001]`–`[TKLK_026]` (giữ số) | `[TKLK_087]`–`[TKLK_089]` | 4: [TKLK_020] Q-18 (A); [TKLK_087] Q-17, [TKLK_088] Q-02, [TKLK_089] Q-03 (B) |
| P2 | ~30 | **27** (A 24 · B 3) | `[TKLK_027]`–`[TKLK_050]` (gốc 101–124) | `[TKLK_090]`–`[TKLK_092]` (gốc 125–127) | 3: [TKLK_048]–[TKLK_050] Q-01 (A) |
| P3 | ~45 | **46** (A 36 · B 10) | `[TKLK_051]`–`[TKLK_086]` (gốc 201–236) | `[TKLK_093]`–`[TKLK_102]` (gốc 237–246) | 7: [TKLK_058] Q-07, [TKLK_071] Q-01 (A); [TKLK_093], [TKLK_094] Q-08, [TKLK_096] Q-09, [TKLK_097] Q-11, [TKLK_098] Q-20 (B) |
| **Tổng** | **~113** (A ~95 · B ~18 · Chờ ~20) | **102** (A 86 · B 16) | 86 | 16 | **14** (A 6 · B 8) |

Bỏ trùng 0, chuyển nhóm 0, case mới khi gộp 0. Thấp hơn ước ~11 case chủ yếu ở P1 (bố cục / tên / SĐT gom nhiều từ khóa vào một case nhiều bước) và P2; P3 sát ước. Case cần QR: 7 A + 1 B (§3.6). Mã tài liệu có case nhóm A không Chờ: 26 / 26.

Tổng ước **~113 case** (khoảng 105–125; nhóm A ~95 / nhóm B ~18; `Chờ` ~20) → vượt trần ~55 case/part → **3 part**, mỗi part ~30–45 case, chia theo cụm độc lập; mỗi part **tự khai seed + tự dựng / tự khôi phục** dữ liệu (không phụ thuộc state do part khác để lại; P1 / P2 chỉ đọc, P3 có đổi dữ liệu nhưng khôi phục net-zero). Mỗi part trần ~55 case; **dải ID chừa khoảng trống để mở rộng, không chồng nhau**; số liên tục từ đầu dải, không nhảy cóc; orchestrator renumber thành `TKLK_001…` liên tục khi gộp (ghi `ID-MAP.md` như đợt 1).

| Part | Đường dẫn part | Phạm vi BR / AC / NOTI | Dải ID dành riêng | Số ước | Seed dùng | Q / GA chính |
| --- | --- | --- | --- | ---: | --- | --- |
| **P1** — Bố cục + Tìm theo tên + Tìm theo SĐT | `wiki/qa/test-cases/_parts-NR-TK-LIEN-KET/NR-TK-LIEN-KET-P1.md` | NR-01 · NR-02 · AC-01 (bố cục, mặc định) · BR-02 · AC-02 (tên) · BR-03 · AC-03 (SĐT) | `TKLK_001`–`TKLK_059` | ~38 | WS-LK + bảng tra §3.4, WS-OTHER (TK-X1 vắng mặt) | GA-02, GA-03, GA-04, GA-05 · Q-02, Q-03, Q-17, Q-18 (`Chờ`), Q-12, Q-15, Q-16 |
| **P2** — Lọc + Tìm + lọc + Thông báo + Phạm vi quyền xem / thứ tự | `wiki/qa/test-cases/_parts-NR-TK-LIEN-KET/NR-TK-LIEN-KET-P2.md` | BR-04 · AC-04 · AC-05 · NOTI-01…05 · AC-06 · BR-01 | `TKLK_101`–`TKLK_159` | ~30 | WS-LK, WS-A10 (NOTI-04), WS-EMPTY (NOTI-02), WS-OTHER, NS-A…NS-D | GA-01, GA-02, GA-08 · **Q-01 (Chờ)**, Q-05, Q-14, Q-16 |
| **P3** — Cuộn + Cập nhật sau thao tác + Mở lại tab + Regression + Exploratory + Perf | `wiki/qa/test-cases/_parts-NR-TK-LIEN-KET/NR-TK-LIEN-KET-P3.md` | CR-01 · BR-05 · AC-07 · AC-08 · BR-06 · AC-09 · AC-10 · BR-07 · AC-11 · regression thao tác thẻ · exploratory · perf-smoke | `TKLK_201`–`TKLK_259` | ~45 | WS-LK, WS-A10, WS-A11, WS-BIG, ZQR-09, ZQR-1, §3.6 | GA-03, GA-05, GA-06, GA-07, GA-08 · Q-07, Q-08, Q-11 (`Chờ`), Q-06, Q-09, Q-10, Q-13 |

**Phân bổ chi tiết ước lượng (để writer bám, không phải danh sách case):**

- **P1 (~38):** bố cục + mặc định ~7 (placeholder đúng chữ **Tìm kiếm tài khoản**; ô tìm nằm trên hàng Danh sách tài khoản, bên trái dropdown; dropdown giữa ô tìm và nút Thêm liên kết; 3 lựa chọn đúng chữ + thứ tự, mặc định Tất cả; không cần Enter) · tên ~16 (hoa/thường, dấu, `đ` GA-04, trim, thừa khoảng trắng giữa từ, khớp liên tiếp / không liền → ∅, ranh giới **1 / 2 / 3** ký tự, không khớp, ký tự đặc biệt GA-05, Unicode tổ hợp `Chờ Q-17`) · SĐT ~15 (AC-03[1]–[4], ranh giới 1 / 2 chữ số, có / bỏ `0`, khớp từ đầu vs giữa / cuối, khoảng trắng giữa chữ số, trim, `+84…` `Chờ Q-02`, TK không SĐT / quốc tế `Chờ Q-03`, `09` `Chờ Q-18`, OR với tên "0988").
- **P2 (~30):** lọc ~6 (AC-04[1]–[3] + đếm 14 / 10 / 4 + thứ tự giữ nguyên) · tìm + lọc ~9 (AC-05[1]–[3], OR tên / SĐT rồi AND trạng thái với `0988`, `86`, `hang`; từ khóa toàn khoảng trắng → chỉ lọc) · thông báo ~10 (NOTI-01 đúng chữ + vị trí trong vùng danh sách + ưu tiên hơn NOTI-03/04/05 khi dropdown ≠ Tất cả GA-02; NOTI-02 WS-EMPTY; NOTI-03; NOTI-04 WS-A10 lọc Ngắt; NOTI-05; hàng Danh sách tài khoản vẫn hiển thị) · quyền xem + thứ tự ~5 (TK-X1 không lộ — nhóm A theo GA-01; giữ thứ tự tương đối khi tìm / lọc GA-08; theo vai NS-A / NS-B / NS-D `Chờ Q-01`). **Không lặp** ranh giới 1 ký tự của BR-02 / BR-03 (thuộc P1) — P2 chỉ lấy NOTI-01 ở góc chữ / vị trí / ưu tiên.
- **P3 (~45):** cuộn ~16 (AC-07[1] WS-A10 10 thẻ không thanh cuộn · [2] WS-A11 11 thẻ có thanh cuộn, vị trí cuộn trang giữ nguyên, 4 thành phần luôn hiển thị, không có điều khiển phân trang · [3] giảm chiều cao cửa sổ · thanh cuộn chỉ khi vượt (WS-LK lọc Active = 10 → không thanh cuộn; Tất cả = 14 → có) · cuộn tới biên `Chờ Q-07` · AC-08 từ khóa → 1 thẻ (WS-LK `kho`) và dropdown → 1 thẻ (WS-BIG `shop test 0` + Ngắt) · về đầu khi đổi **từ khóa** và khi đổi **trạng thái** riêng · cập nhật thanh cuộn theo số thẻ) · cập nhật sau thao tác ~11 (AC-09 TK-09; Kết nối lại UID khác GA-07; Ngắt kết nối GA-07; AC-10[1] thẻ mới khớp / không khớp điều kiện; AC-10[2]; AC-10[3]; vị trí cuộn / vị trí thẻ mới `Chờ Q-08`) · mở lại tab ~5 (AC-11 đầy đủ điều kiện; từng kiểu rời tab GA-06: tab Phân công hội thoại, menu khác, F5; từng điều kiện đã đặt riêng) · regression ~6 (Kết nối lại / Xóa chỉ ở thẻ Ngắt; Ngắt kết nối + Đồng bộ G031 ở thẻ Active; icon phân quyền G002 mở được từ thẻ hàng 3 sau khi cuộn; Thêm liên kết còn bấm được; Xuất Excel `Chờ Q-11`) · exploratory ~5 (gõ nhanh / xóa nhanh; Telex GA-03; dán từ khóa dài / ký tự đặc biệt GA-05; đổi cỡ cửa sổ khi đang cuộn; chuyển dropdown liên tục) · perf-smoke ~2 (WS-BIG: tìm `shop test 05` / `0900000012`, lọc, cuộn tới cuối thấy `Shop Test 120`, tìm thẻ chưa hiện `shop test 120` — **không assert thời gian**).

**Lưu ý khi giao writer (kể cả bài học brief §8):**

1. **Trace:** dùng đúng mã gốc (`NR-01`, `NR-02`, `CR-01`, `BR-01…BR-07`, `NOTI-01…05`, `AC-01…AC-11`), thêm `GA-nn` sau BR/AC; trích nguồn `ZLK:<dòng>`. Mã `NR-01 / NR-02 / CR-01` là mã **Request** (khác BR) — ghi nguyên văn.
2. **Tự kiểm trước khi trả (lỗi hay gặp nhất ở review đợt 1):** case nhắc `GA-nn` ở Expected / Note → Trace **phải có** GA đó; vế tài liệu đã khẳng định (đủ chữ BR / AC / NOTI) **không** được đẩy vào ĐO & GHI nhóm B; mỗi case nhóm A có `Evidence:` ở Note; nhóm B có `Ưu tiên` + "Loại: QA bổ sung"; Expected đánh số theo bước của Steps; cột Error Code để trống.
3. **Quy tắc có trong BR mà không có AC riêng → nhóm A** (vd placeholder đúng chữ, ranh giới 2 ký tự / 2 chữ số, khớp liên tiếp, khớp từ đầu số, OR tên/SĐT, ưu tiên NOTI-01, "không còn điều khiển phân trang"). Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được.
4. **Expected phải tính được từ seed:** liệt kê **đủ tên + số lượng + thứ tự** thẻ từ bảng 3.3 / 3.4 / 3.5; không viết "các thẻ khớp". Quy tắc so / sắp xếp chưa chốt (Q-02, Q-16, Q-17, Q-18…) → vế đó `Chờ Q-nn`, **không tự chọn** cách hiểu (bài học H3 Q-15).
5. **Chờ theo phần, không hàng loạt:** chỉ Q-01 chặn cục bộ; Q-02, 03, 07, 08, 11, 17, 18 chỉ làm `Chờ` đúng vế phụ thuộc, Note "KHÔNG tính phủ". Phần còn lại viết khẳng định theo GA đã duyệt (ghi GA ở Trace).
6. **Real time:** chờ kết quả **ổn định sau khi dừng gõ**, không assert ms (GA-03). Không có ngưỡng "≤ N giây" trong NR nên không áp bài học đo đồng thời nhiều khu vực.
7. **Dùng đúng mã seed** (TK-01…TK-14, WS-*, NS-*, ZQR-*) và tên cụ thể ngay trong Data; ghi rõ "dropdown **lọc** ở hàng Danh sách tài khoản" (khác dropdown trạng thái trong thẻ).
8. **Case có đổi dữ liệu tự dựng + tự khôi phục** (Precondition / Postcondition), theo chuỗi dựng §3.6; bước cần QR không có môi trường → `Blocked (môi trường)`, không bịa kết quả.
9. **Cuộn:** ghi độ rộng cửa sổ thực để lưới đúng 5 cột; "vị trí cuộn trang giữ nguyên" cần trang tự cuộn được (ghi vị trí trước / sau); đếm "N thẻ" theo số thẻ hiển thị.
10. **Không viết case cho OOS** (`ZLK:36-38`), không viết case phân trang, nút (×), a11y, chức vụ (Z10). **Không độn case:** mỗi case một lý do riêng; không lặp ranh giới giữa P1 / P2.
11. **Case bảo mật** (BR-01): mô tả bằng lời, không payload. **Danh sách cấm brief §5** vẫn áp dụng (không nạp `qa-testcase-mobile`; không đọc file cấm).
12. Part phải tự kiểm bằng script tạm ở **thư mục con riêng** trong scratchpad (`/tmp/claude-1001/s/010774706121/scratchpad/<việc>_TKLK/`), không ghi ở gốc.

## Lịch sử
- 2026-12-17 tạo mới (Phase 2, run OUTLINE-1712 đợt 2). Duyệt hết GA-01…GA-09 của intake; bổ sung Q-16 (thứ tự hiện tại), Q-17 (Unicode tổ hợp), Q-18 (`09` ≡ `9`).
- 2026-12-18 (qa-test-planner, đồng bộ sau Phase 3 / 8 — `_notes-dot2-gop.md` mục "Sau gộp — Z12", review N-1 / N-6): status → Approved (design xong, review 94 pass); mọi tham chiếu case đổi sang ID file gộp (102 case, A 86 / B 16, Chờ 14). §3.1 ghi "không phân biệt dấu" đang đọc **hai chiều** — **điểm chờ Hồng / BA chốt** (chưa mã Q; case phụ thuộc [TKLK_007] b3–5, [TKLK_008] b5, [TKLK_082] b2) + thêm §3.1.1 thứ tự chạy / trạng thái gốc WS-LK (TK-05 2 nhân sự, TK-12 1 nhân sự, không TK-15; `ng` vẫn 8 thẻ khi có TK-15; [TKLK_079] kéo hội thoại TK-14). §3.2 ghi case dùng từng workspace (WS-A10 cho [TKLK_038], [TKLK_055]; WS-BIG cho [TKLK_053], [TKLK_054], [TKLK_072]…). §3.4 thêm từ khóa case đang dùng (nhãn "(18/12)", kèm kết quả một chiều ở dòng phụ thuộc cách đọc dấu). §3.5 thêm `shop test` / `shop test 1` / hàng cuối + quy tắc "cuộn tới cuối" khi Q-10 chưa chốt (review SF-1). §3.6 NS-A cho [TKLK_071] (thay NS-B, `G002:220`), chuỗi NS-A ở TK-12 ([TKLK_093]), case dùng ZQR-09 / ZQR-1. Thêm §3.8 công cụ. §4 Entry / Exit thêm trạng thái gốc, công cụ, danh sách 14 case Chờ. §5 thêm rủi ro cách đọc dấu, cuộn cuối WS-BIG, AC-05[3] (review N-2); §5.1 ảnh hưởng chéo từ Phase 3; §5.2 thêm Q-19, Q-20 (20 câu), căn cứ TK-10 cho Q-18, case ID thực tế. §6 trỏ file gộp + ID-MAP + review. §7 thêm bảng số thực tế (giữ kế hoạch ban đầu).
