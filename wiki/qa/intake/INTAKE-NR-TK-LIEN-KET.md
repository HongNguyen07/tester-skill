---
featureId: NR-TK-LIEN-KET
caseCode: TKLK
title: "[Zalo Chat] Tìm kiếm, lọc và cuộn danh sách tài khoản liên kết"
sourceDoc: "tailieu/outline-2026-12-17/[NR] [Zalo Chat] Tìm kiếm, lọc và cuộn danh sách tài khoản liên kết.md (New Request ZC-020, 14/11/2026, BA Nguyễn Thị Phương Thảo, Status Approved, Priority Low, updatedAt 14/12/2026; đọc đủ dòng 1-92, trích ZLK:<dòng>)"
specDependencies: "tailieu/G001-lien-ket-tai-khoan-zalo.md · tailieu/G002 - Chia sẻ tài khoản Zalo cho Staff.md · tailieu/G031 - Đồng bộ hội thoại sau khi liên kết tài khoản.md · tailieu/G034 - Phân công hội thoại hàng loạt.md · tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung hiển thị chức vụ khi phân quyền và phân công nhân sự.md (Z10)"
uiReference: "— (không có ảnh / Figma)"
createdBy: QA
createdAt: 2026-12-17
phase: "1 — intake & classification (metadata đồng bộ 18/12 sau Phase 3/8: design xong, review 94 pass)"
status: ok
lane: normal
caseFile: "wiki/qa/test-cases/NR-TK-LIEN-KET.md (file chính: 102 case — nhóm A [TKLK_001]–[TKLK_086] = 86, nhóm B [TKLK_087]–[TKLK_102] = 16; Chờ 14 (A 6 · B 8); part cũ ở _parts-NR-TK-LIEN-KET/, bảng ID cũ → mới ở ID-MAP.md)"
testPlan: "wiki/qa/test-plans/TP-NR-TK-LIEN-KET.md"
review: "wiki/qa/reviews/REVIEW-NR-TK-LIEN-KET.md (94 pass)"
---

# INTAKE — NR-TK-LIEN-KET Tìm kiếm, lọc và cuộn danh sách tài khoản liên kết

> Phase 1 (qa-intake-classifier), run /qa-orchestrator 17/12/2026, dòng Z12 của `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`.
> **Quy ước trích dẫn:** `ZLK:<dòng>` = dòng trong file NR nguồn (Outline, 92 dòng). `G001:` / `G002:` / `G031:` / `G034:` = dòng trong file cùng mã ở `tailieu/` (tên file tiếng Việt có thể lệch Unicode, tra bằng glob). `ZCV:` = file Z10 (chức vụ khi phân quyền) trong `tailieu/outline-2026-12-17/`.
> **Quy ước project (brief §1, §4):** không có FEAT spine, không có `.project-config.yml` → config inline: discipline = qa (black-box), nền tảng **web desktop** (CRM Zalo Chat), automation chưa cấu hình → Phase 4/5 bỏ qua, featureId = `NR-TK-LIEN-KET`, mã case 4 chữ = `TKLK`. Không claim, không tick FEAT §4.4.
> **Ghi chú nguồn:** Outline có 2 trang trùng nội dung, Hồng đã kiểm giống hệt, dùng 1 bản.

## 1. Nguồn và AC-source (B1)

- **AC-source = NR**, đủ dùng. Tài liệu **tự đánh mã**: Request `NR-01`, `NR-02`, `CR-01` (ZLK:44-46); Business Rules `BR-01…BR-07` (ZLK:52-58); Notification `NOTI-01…NOTI-05` (ZLK:66-70); Acceptance Criteria `AC-01…AC-11` dạng Given/When/Then (ZLK:76-86). **11/11 AC testable, có dữ liệu mẫu cụ thể** (số điện thoại `+84912345678`, tên `Ban Hang`, 10/11 tài khoản, lưới 5 cột). **Không `blocked-no-ac`.**
- Status **Approved**, Priority **Low**, ID **ZC-020**, Change Log **trống** (ZLK:5-8, :88-92). Không có ảnh / Figma.
- **Vị trí:** Chăm sóc khách hàng → Thiết lập hội thoại → tab **Liên kết tài khoản** (ZLK:13). **Web desktop** (suy từ lưới 5 cột, thanh cuộn dọc, thay đổi chiều cao cửa sổ; G001 cũng ghi desktop only — G002:194).
- **In Scope (ZLK:29-32):** tìm kiếm theo tên + SĐT · lọc trạng thái kết nối áp đồng thời với tìm kiếm · thanh cuộn dọc trong vùng thẻ · hiển thị kết quả / thông báo trong vùng danh sách.
- **Out of Scope (ZLK:36-38) — KHÔNG viết case:** tra cứu tài khoản Zalo ngoài danh sách liên kết · tùy chọn sắp xếp · quyền và thao tác quản lý tài khoản. Các thao tác **Thêm liên kết / Chọn nhân viên / Kết nối lại / Ngắt kết nối / Xóa liên kết** "áp dụng theo logic hiện tại" → chỉ verify **tương tác với danh sách** (BR-06, AC-09, AC-10), không verify bản thân thao tác.

## 2. Bảng ánh xạ mã ↔ dòng nguồn

Tài liệu đã có mã → **giữ nguyên mã gốc**, không gán mã mới. Trace trong case dùng đúng các mã dưới. Lưu ý: `NR-01 / NR-02 / CR-01` là mã **Request** (khác BR); Trace ghi nguyên văn `NR-01`, `NR-02`, `CR-01`.

| Mã | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| NR-01 | Thanh tìm kiếm | Placeholder **Tìm kiếm tài khoản**, nằm trên hàng **Danh sách tài khoản**, bên **trái** dropdown trạng thái. Nhập tên + SĐT. Kết quả real time trong vùng danh sách bên dưới | ZLK:44 |
| NR-02 | Dropdown trạng thái | Giữa thanh tìm kiếm và nút **Thêm liên kết**. 3 lựa chọn: **Tất cả** (mặc định) / **Đang hoạt động** / **Ngắt kết nối**. Danh sách cập nhật theo trạng thái + từ khóa hiện tại | ZLK:45 |
| CR-01 | Cuộn thay phân trang | Bỏ phân trang, cuộn dọc riêng trong vùng danh sách; cuộn chỉ di chuyển thẻ, giữ vị trí cuộn trang; tối đa 2 hàng thẻ; thanh cuộn khi vượt chiều cao; tiêu đề + ô tìm kiếm + bộ lọc + nút Thêm liên kết luôn hiển thị | ZLK:46 |
| BR-01 | Phạm vi tìm kiếm / lọc | Toàn bộ tài khoản user **có quyền xem** tại tab; kết quả **giữ thứ tự hiện tại** | ZLK:52 |
| BR-02 | Tìm theo tên | Real time từ **2 ký tự** sau trim; khớp **một phần liên tiếp** trong tên đã lưu; nhập thừa khoảng trắng giữa các từ vẫn khớp; không phân biệt hoa/thường và dấu tiếng Việt | ZLK:53 |
| BR-03 | Tìm theo SĐT | Trim; real time từ **2 chữ số**; khớp **dãy chữ số liên tiếp từ đầu** số ở định dạng nội địa; có/bỏ số `0` đầu cho cùng kết quả; số lưu `+84` đối chiếu theo đầu `0`; **khoảng trắng giữa các chữ số → không khớp theo SĐT** | ZLK:54 |
| BR-04 | Điều kiện lọc | Tất cả = mọi trạng thái; Đang hoạt động / Ngắt kết nối = đúng trạng thái; ô tìm kiếm trống sau trim → chỉ áp bộ lọc; tìm + lọc = khớp **tên HOẶC SĐT** đồng thời thỏa trạng thái | ZLK:55 |
| BR-05 | Điều kiện cuộn | Tối đa 2 hàng, co theo chiều cao khả dụng; thanh cuộn chỉ khi nội dung vượt chiều cao thực tế; đổi từ khóa / trạng thái → về đầu + cập nhật thanh cuộn | ZLK:56 |
| BR-06 | Cập nhật sau thao tác | Sau thao tác trên tài khoản: giữ từ khóa + trạng thái lọc; áp điều kiện trên dữ liệu mới nhất trong phạm vi quyền xem | ZLK:57 |
| BR-07 | Mặc định khi mở lại tab | Rời tab rồi mở lại: ô tìm kiếm trống, dropdown **Tất cả**, vùng danh sách về vị trí cuộn mặc định | ZLK:58 |
| NOTI-01 | Từ khóa còn 1 ký tự (sau trim) | **Nhập từ 2 ký tự để tìm kiếm**; ưu tiên hơn các thông báo khác (ZLK:62) | ZLK:62, :66 |
| NOTI-02 | Danh sách tài khoản trống | **Không có tài khoản hợp lệ** | ZLK:67 |
| NOTI-03 | Tìm kiếm không kết quả | **Không có tài khoản hợp lệ** | ZLK:68 |
| NOTI-04 | Lọc trạng thái không kết quả | **Không có tài khoản hợp lệ** | ZLK:69 |
| NOTI-05 | Tìm + lọc không kết quả | **Không có tài khoản hợp lệ** | ZLK:70 |
| AC-01 | Mở danh sách | Tiêu đề + Thêm liên kết hiển thị; ô tìm kiếm trống, dropdown Tất cả; thẻ trong vùng bên dưới | ZLK:76 |
| AC-02 | Tìm theo tên | [1] một phần tên, chữ hoa không dấu, thừa khoảng trắng đầu/cuối → thẻ A hiện real time; [2] nhiều khoảng trắng giữa hai từ → A vẫn hiện (A nằm ngoài vùng đang nhìn thấy) | ZLK:77 |
| AC-03 | Tìm theo SĐT | A lưu `+84912345678`. [1] `0912345678` [2] `0912` [3] `912345678` → hiện; [4] `0912 345678` → **không hiện** | ZLK:78 |
| AC-04 | Lọc trạng thái | Tìm kiếm trống; A hoạt động, B ngắt kết nối. [1] Tất cả → A,B [2] Đang hoạt động → A [3] Ngắt kết nối → B | ZLK:79 |
| AC-05 | Tìm + lọc | A (hoạt động), B (ngắt kết nối) cùng tên chứa `Ban Hang`; C ngắt kết nối, tên/SĐT không khớp. [1] `ban hang` + Ngắt kết nối → B [2] chuyển Tất cả giữ từ khóa → A,B [3] về Ngắt kết nối + xóa từ khóa → B,C | ZLK:80 |
| AC-06 | Thông báo trong vùng danh sách | [1] 1 ký tự → NOTI-01 [2] tìm + lọc không khớp → NOTI-03/04/05 [3] chưa có tài khoản trong phạm vi quyền xem → NOTI-02; các thành phần hàng **Danh sách tài khoản** vẫn hiển thị | ZLK:81 |
| AC-07 | Cuộn theo chiều cao | Lưới 5 cột. [1] 10 tài khoản → 2 hàng vừa vùng, không thanh cuộn [2] 11 tài khoản + cuộn → có thanh cuộn, vị trí cuộn trang giữ nguyên, 4 thành phần luôn hiển thị, **không có điều khiển phân trang** [3] giảm chiều cao cửa sổ → vùng co, cuộn khi vượt | ZLK:82 |
| AC-08 | Đổi điều kiện khi đã cuộn | Đang cuộn trong danh sách dài → đổi từ khóa / dropdown còn 1 thẻ → về đầu, hiện thẻ khớp, ẩn thanh cuộn | ZLK:83 |
| AC-09 | Cập nhật sau đổi trạng thái | Từ khóa + lọc Ngắt kết nối, A là kết quả duy nhất → Kết nối lại A thành công → ô tìm kiếm / dropdown giữ; A rời kết quả; hiện **Không có tài khoản hợp lệ** | ZLK:84 |
| AC-10 | Cập nhật sau thao tác thẻ | Đang tìm / lọc. [1] Thêm liên kết [2] Lưu Chọn nhân viên [3] Xóa liên kết → từ khóa + lọc giữ; thẻ mới hiện nếu thuộc quyền xem và khớp; thẻ hiển thị theo dữ liệu mới; thẻ đã xóa rời danh sách | ZLK:85 |
| AC-11 | Mặc định khi mở lại tab | Đã nhập từ khóa, chọn trạng thái khác Tất cả, đã cuộn → rời tab rồi mở lại → trống / Tất cả / vị trí cuộn mặc định | ZLK:86 |

### 2.1 Độ phủ BR ← AC và quy tắc không có AC riêng (case nhóm A, Trace ghi BR / NOTI)

| BR / NOTI | AC phủ | Phần chưa có AC riêng → vẫn nhóm A, Expected đúng chữ tài liệu |
|---|---|---|
| NR-01 | AC-01, 02, 03 | Placeholder đúng chữ **Tìm kiếm tài khoản**; vị trí bên trái dropdown; không cần Enter (real time) |
| NR-02 | AC-01, 04, 05 | Đủ 3 lựa chọn đúng chữ + thứ tự; vị trí giữa ô tìm kiếm và nút Thêm liên kết |
| CR-01 | AC-07, 08 | — |
| BR-01 | AC-02 ("nằm ngoài vùng đang nhìn thấy"), AC-10 | **Giữ thứ tự hiện tại**; không lộ tài khoản ngoài quyền xem (Chờ Q-01) |
| BR-02 | AC-02 | Ranh giới **2 ký tự** (1 → NOTI-01, 2 → tìm, 3); trim; khớp liên tiếp (không khớp tên khi các từ không liền nhau); không phân biệt hoa/thường tách riêng với dấu |
| BR-03 | AC-03 | Ranh giới **2 chữ số**; trim; khớp **từ đầu** (không khớp giữa/cuối số); số lưu `+84` ↔ đầu `0`; từ khóa lẫn khoảng trắng giữa chữ số |
| BR-04 | AC-04, 05 | Từ khóa trống / toàn khoảng trắng → chỉ lọc; **OR** tên/SĐT rồi **AND** trạng thái (case: từ khóa khớp SĐT nhưng không khớp tên) |
| BR-05 | AC-07, 08 | Thanh cuộn chỉ khi vượt chiều cao; cập nhật thanh cuộn theo số thẻ; về đầu khi đổi từ khóa **hoặc** trạng thái (từng cái riêng) |
| BR-06 | AC-09, 10 | Thao tác **Ngắt kết nối** (không có AC), **Kết nối lại** UID khác (G001:139, GA-07) |
| BR-07 | AC-11 | Mở lại nhiều kiểu "rời tab" (Q-09 / GA-06) |
| NOTI-01 | AC-06[1] | Ưu tiên hơn NOTI-03/04/05 khi đang 1 ký tự |
| NOTI-02…05 | AC-06[2], [3] | Từng loại thông báo riêng (danh sách trống / tìm / lọc / tìm + lọc) |

## 3. Risk Assessment (B2-B4)

- **Lane:** `normal`
- **Flags (3):** `security-test`, `regression-scope`, `flaky-risk`
- **Hard gates triggered:** none
- **Status:** `ok` (không cần DỪNG xin xác nhận scope)

| Flag QA | Chạm? | Lý do |
|---|---|---|
| `data-integrity` | Không | Không tính tiền / tồn / số dư / migration. Thay đổi chỉ là cách hiển thị danh sách |
| `security-test` | **Có** | BR-01: tìm kiếm / lọc "trên toàn bộ tài khoản user có quyền xem" → phải test tìm kiếm không làm lộ tài khoản ngoài quyền (ZLK:52, :57). **Không phải hard gate**: NR không đổi permission / cross-tenant rule / auth flow (ZLK:38 "không bổ sung quyền") |
| `regression-scope` | **Có** | Bỏ phân trang trên màn đã ship (G001), đổi bố cục thành vùng cuộn riêng; mọi thao tác trên thẻ (Thêm liên kết, Chọn nhân viên, Kết nối lại, Ngắt kết nối, Xóa, Đồng bộ G031, icon phân quyền G002) phải còn dùng được trong vùng cuộn |
| `cross-service-e2e` | Không | Danh sách + lọc nằm trong 1 màn. Kết nối lại / thêm liên kết đi qua QR của Chat-Zalo Service (G001:49) nhưng là logic hiện tại, ngoài scope; chỉ là **phụ thuộc dữ liệu test** ở AC-09, AC-10[1] (xem §7.3) |
| `multi-tenant-isolation` | Không | Phạm vi theo workspace + quyền xem của user, không đổi quy tắc cô lập tenant |
| `flaky-risk` | **Có** | Tìm kiếm real time (gõ nhanh, xóa nhanh, gõ Telex), thanh cuộn phụ thuộc chiều cao cửa sổ / số cột, thao tác bất đồng bộ cập nhật danh sách (BR-06) |
| `no-ac-source` | Không | 11 AC đủ dùng |

**Đếm:** 3 flag (không tính `no-ac-source`), 0 hard gate → bảng B3: 2–3 flag → **normal**. Không có mâu thuẫn giữa FEAT claim và nội dung thực (không có FEAT claim).

**Test depth (B4):** Happy / Edge / Error phủ **đủ mọi AC / BR / NOTI**. Không bắt buộc a11y / automation regression (lane normal).

**Recommended test types (B5):**

| Test type | Bật? | Lý do |
|---|---|---|
| `acceptance` | Có | Luôn; AC-01…AC-11 |
| `system` | Có | Luồng stateful nhiều bước trong 1 màn: tìm + lọc + cuộn + thao tác thẻ rồi danh sách cập nhật (AC-05, 08, 09, 10, 11) |
| `e2e` | Có (UI) | Luồng UI FE↔BE: kết quả tìm / lọc đúng theo dữ liệu thật, cập nhật sau Kết nối lại / Xóa / Thêm |
| `regression` | Có | `regression-scope`: thao tác thẻ + tab Liên kết tài khoản trong vùng cuộn mới |
| `exploratory` | Có | `flaky-risk`: gõ nhanh / xóa nhanh / Telex / dán / đổi cỡ cửa sổ khi đang cuộn |
| `perf-smoke` | Có (nhẹ) | Real time trên danh sách nhiều tài khoản (không còn phân trang); chỉ smoke, không ngưỡng cụ thể (Q-10) |
| `a11y` | Không bắt buộc | Lane normal, không phải critical flow; thao tác bàn phím ô tìm kiếm / dropdown có thể gom vào exploratory nếu Hồng muốn |

**Suggested skills (B6):** `qa-test-design` (boundary 1/2/3 ký tự + chữ số, equivalence tên/SĐT, decision-table tìm × lọc, state-transition sau thao tác thẻ), `qa-test-types`, `qa-test-data` (fixture ≥ 11 tài khoản, SĐT `+84`, trạng thái, tên có dấu / nhiều từ), `qa-defect`, `qa-exit-criteria`. Không cần `qa-e2e-playwright` / `qa-api-test` (chưa cấu hình automation; không có contract nhiều service).

## 4. Ảnh hưởng chéo (rà chéo theo brief §3)

Đã grep `tailieu/` (trừ `12-new-request-*`, `luong-dong-bo-gopany.html`) và `wiki/qa/test-cases/` (trừ danh sách cấm) với các từ khóa: Liên kết tài khoản, Danh sách tài khoản, Thêm liên kết, Chọn nhân viên, Kết nối lại, phân trang.

### 4.1 Logic cũ bị tài liệu mới lật / vênh

| # | Điểm | Tài liệu cũ | Tài liệu mới | Hệ quả |
|---|---|---|---|---|
| X-1 | Bố cục danh sách | G001:9A "Bảng danh sách hiển thị tất cả tài khoản", trạng thái là **dropdown inline tại mỗi row** (`G001:208`, `:220-226`); G002:197-201 "mỗi **dòng** tài khoản" | ZLK:46 danh sách là **thẻ** trong lưới 5 cột, bỏ phân trang | Cách gọi "dòng / bảng" ở G001/G002 đã cũ. QA dùng "thẻ". Dropdown trạng thái **trong thẻ** (đổi trạng thái / Ngắt kết nối) khác dropdown **lọc** ở header — case phải nói rõ "dropdown lọc ở hàng Danh sách tài khoản" |
| X-2 | Nút góc trên phải | `G001:206` có **Xuất Excel**, Liên kết từ xa (out of scope), Thêm liên kết | ZLK:23, :46 chỉ nêu tiêu đề + tìm kiếm + lọc + Thêm liên kết luôn hiển thị | Chưa rõ Xuất Excel còn / ở đâu / xuất theo danh sách đã lọc hay toàn bộ → **Q-11** |
| X-3 | Đường dẫn màn hình | `G001:32,47` "Chat - Zalo > Thiết lập > Tài khoản Zalo"; `G002:34,49`; `G031:35,162` "Cài đặt tin nhắn → tab Liên kết tài khoản" | ZLK:13 "Chăm sóc khách hàng → Thiết lập hội thoại → Liên kết tài khoản" (khớp `G034:40, :213, :221`) | Cùng một màn, tên menu khác nhau giữa các spec. Case dùng đường dẫn của ZLK:13, xác nhận trên môi trường → **Q-15** |
| X-4 | Phân trang | Bản cũ có phân trang (ZLK:46 "Current Behavior") | Bỏ hoàn toàn (AC-07[2]: không có điều khiển phân trang) | Không viết case cho phân trang; viết case phủ định "không còn điều khiển phân trang" |
| X-5 | Kết nối lại UID khác | `G001:97, :139` (BR07) UID khác → **tạo bản ghi mới Đang hoạt động, bản cũ giữ Ngắt kết nối** | AC-09 chỉ nêu trường hợp A "rời khỏi kết quả" (UID trùng) | Với bộ lọc Ngắt kết nối đang bật, UID khác làm **bản cũ vẫn ở lại** kết quả + bản mới không vào → bổ sung case nhóm A theo BR-06 + G001 BR07 (GA-07) |
| X-6 | Hiển thị SĐT | `G001:195` SĐT hiển thị `+84xxxxxxxxx` | BR-03 tìm theo **định dạng nội địa** (đầu `0`) | Chuỗi hiển thị trên thẻ (`+84…`) khác chuỗi tìm (`0…`). Case phải ghi rõ dữ liệu `+84…` và từ khóa nội địa; **không** kỳ vọng nhập `+84` khớp (Q-02) |

### 4.2 Phụ thuộc chéo (thao tác trên thẻ phải còn dùng được trong vùng cuộn)

| Spec | Chi tiết | Cách xử lý ở test |
|---|---|---|
| G001 | Thao tác trên thẻ: Kết nối lại, Ngắt kết nối, Xóa (`G001:198`, `:220-227`, BR03-BR04 `:140-141`) | Case regression: các nút vẫn hiện / bấm được ở thẻ nằm ngoài vùng nhìn thấy ban đầu sau khi cuộn; nút Kết nối lại / Xóa chỉ ở thẻ Ngắt kết nối |
| G002 | Icon phân quyền + "N nhân sự" trên mỗi thẻ (`G002:200-201`); popup lọc Tất cả / Đã phân quyền / Chưa phân quyền (`G002:53`) | **Khác** dropdown lọc ở ZLK (popup khác); case regression mở popup từ thẻ đã cuộn tới; AC-10[2] "Lưu thay đổi tại Chọn nhân viên" |
| G031 | Nút **Đồng bộ** trên card tài khoản CONNECTED (`G031:35`, `:162`) | Regression: nút Đồng bộ hiện / bật đúng trong thẻ Đang hoạt động sau khi lọc / cuộn |
| Z10 (`ZCV:44`) | AC-01 popup **Phân quyền nhân sự** tại cùng tab Liên kết tài khoản hiển thị chức vụ dưới tên nhân viên | Cùng tab, khác tính năng (run này có feature riêng Z10). Không trùng với TKLK; chỉ cần regression popup mở được từ thẻ trong vùng cuộn. Không viết case chức vụ ở TKLK |
| G034 | Tab **Phân công hội thoại** nằm ngay sau tab Liên kết tài khoản (`G034:221`, `:308`); tab "Liên kết tài khoản" nằm trong Thiết lập hội thoại | Case BR-07 dùng tab này làm "tab khác" để rời / quay lại |

### 4.3 Case hiện có bị ảnh hưởng

- `wiki/qa/test-cases/G034.md` (dòng 28, 29, 32, 33): chỉ nhắc **tên và thứ tự tab** "Liên kết tài khoản" (PCHL tab thứ 2 / thứ tự tab) — **không đụng nội dung** màn Liên kết tài khoản → **không bị ảnh hưởng**. Dòng 45 (danh sách chọn tài khoản chỉ liệt kê tài khoản được chia sẻ) thuộc tab Phân công hội thoại, không phải tab này.
- Không có file test case nào hiện có cho G001 / G002 / G031 trong `wiki/qa/test-cases/` (đã glob `G00*`, không có) → **không có case cũ cần sửa**.
- `wiki/qa/test-cases/_parts/EPIC-WS-US1-P3.md` khớp 1 lần từ khóa khi đếm; file thuộc **danh sách CẤM đọc (brief §5)** nên **không mở**, không đánh giá ảnh hưởng. Nếu Hồng muốn rà, cần làm riêng.
- G032/ZALO-OTP-2/NR-SUPPORT-01-S2 thuộc danh sách cấm → không rà.

## 5. Câu hỏi cần BA (Q) — 15 câu: 1 chặn cục bộ, 14 không chặn, 0 chặn toàn cục

Phân loại: **Chặn cục bộ** = case liên quan viết đủ bước / dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". **Không chặn** = dùng GA-nn (§6), case ghi GA ở Trace; câu hỏi chỉ để BA xác nhận.

| Q | Câu hỏi | Căn cứ | Loại | Ảnh hưởng case | Xử lý tạm |
|---|---|---|---|---|---|
| Q-01 | "Tài khoản user có quyền xem" tại tab **Liên kết tài khoản** gồm tập nào theo từng vai? Ai mở được tab (Admin/Owner, Staff có quyền "Quản lý tài khoản Zalo", Staff chỉ được phân quyền tài khoản)? Staff thấy toàn bộ hay chỉ tài khoản mình được phân? Kết quả tìm / lọc có nhất thiết ⊆ tập đó? | ZLK:52, :57, :76, :81[3], :85; G001:25-26, :260; G002:19, :150 | **Chặn cục bộ** | Case theo vai (phân quyền xem / không lộ tài khoản ngoài quyền) ~5 case | Case "tập kết quả ⊆ tập hiển thị khi không tìm / lọc" của chính user viết theo GA-01; case theo từng vai cụ thể `Chờ Q-01` |
| Q-02 | Nhập SĐT có tiền tố quốc gia (`+84912…`, `84912…`) hoặc `00` có khớp không? BR-03 chỉ nêu có / bỏ số `0` đầu | ZLK:54 | Không chặn | ~3 case | Không kỳ vọng khớp / không khớp, Expected `Chờ Q-02` (exploratory) |
| Q-03 | Tài khoản **không có SĐT** (profile Zalo trống), SĐT **không phải +84**, hoặc SĐT lưu sẵn dạng `0…` xử lý thế nào khi tìm theo SĐT? Có vẫn tìm được theo tên không? | ZLK:54; G001:195 | Không chặn | ~3 case | Tài khoản không SĐT vẫn tìm được theo tên (BR-04 "ít nhất một trong hai trường"); phần SĐT không +84 `Chờ Q-03` |
| Q-04 | Không phân biệt dấu có bao gồm `đ`/`Đ` ≡ `d`/`D` không? | ZLK:53 | Không chặn | ~2 case | GA-04 |
| Q-05 | Khi từ khóa còn 1 ký tự: vùng danh sách **chỉ hiện** hướng dẫn (ẩn thẻ) hay giữ danh sách cũ và hiện hướng dẫn? Hướng dẫn có ưu tiên cả khi dropdown khác Tất cả? Khi danh sách trống (NOTI-02), ô tìm kiếm / dropdown còn thao tác được hay bị vô hiệu? | ZLK:62, :66, :81 | Không chặn | ~4 case | GA-02 |
| Q-06 | Số cột lưới theo độ rộng cửa sổ (5 cột chỉ là dữ liệu AC-07)? Chiều cao tối thiểu của vùng (khi dưới 1 hàng thẻ)? Có hỗ trợ độ rộng nhỏ hơn? | ZLK:56, :82 | Không chặn | ~3 case | GA-05 |
| Q-07 | Khi đã cuộn tới cuối (hoặc đầu) vùng danh sách và tiếp tục cuộn, trang có cuộn theo không (scroll chaining)? | ZLK:46 "chỉ di chuyển các thẻ… giữ nguyên vị trí cuộn của trang" | Không chặn | ~2 case | Case giữa vùng theo chữ spec; case tại biên `Chờ Q-07` |
| Q-08 | Sau thao tác (Thêm liên kết / Xóa / Kết nối lại / Lưu Chọn nhân viên): **vị trí cuộn** giữ hay về đầu? Thẻ mới thêm xuất hiện ở vị trí nào (thứ tự hiện tại là gì)? | ZLK:52, :57, :85 | Không chặn | ~3 case | GA-08: chỉ khẳng định giữ từ khóa / lọc; vị trí cuộn và vị trí thẻ mới `Chờ Q-08` |
| Q-09 | "Rời tab" (BR-07) gồm những kiểu nào: chuyển tab con khác, sang menu khác rồi quay lại, tải lại trang (F5), đóng / mở tab trình duyệt? | ZLK:58, :86 | Không chặn | ~3 case | GA-06 |
| Q-10 | Số tài khoản tối đa một workspace; danh sách tải toàn bộ một lần hay tải thêm khi cuộn? Có ngưỡng hiệu năng cho real time? | ZLK:46, :52 | Không chặn | ~3 case (perf-smoke) | GA-03 (không đo ngưỡng); smoke với tập tài khoản lớn không assert thời gian |
| Q-11 | Nút **Xuất Excel** (G001:206) còn không? Có nằm trong nhóm luôn hiển thị khi cuộn không? Xuất theo danh sách đã tìm / lọc hay toàn bộ? | ZLK:23, :46; G001:206 | Không chặn | ~2 case | Chỉ thêm case khi màn thực tế còn nút; Expected `Chờ Q-11` |
| Q-12 | Ô tìm kiếm có giới hạn độ dài, ký tự đặc biệt / emoji / nội dung dán (paste)? Có nút xóa nhanh (×) không? | ZLK:44 | Không chặn | ~3 case | GA-05 / GA-09 |
| Q-13 | Gõ tiếng Việt có dấu bằng bộ gõ (Telex / VNI) — kết quả real time cập nhật theo từ khóa đã **hoàn tất** ký tự hay theo từng phím? Có debounce không? | ZLK:44, :53 | Không chặn | ~2 case (exploratory) | GA-03 |
| Q-14 | Vùng danh sách đang hiện NOTI (1 ký tự / không có tài khoản): thanh cuộn, nút Thêm liên kết còn hoạt động bình thường? (AC-06 chỉ nói "vẫn hiển thị") | ZLK:81 | Không chặn | ~1 case | Chỉ khẳng định "hiển thị" theo AC-06; không assert trạng thái bật / tắt |
| Q-15 | Đường dẫn và tên menu hiện hành của màn: ZLK:13 "Chăm sóc khách hàng → Thiết lập hội thoại → Liên kết tài khoản" hay G001 "Chat - Zalo > Thiết lập > Tài khoản Zalo" / G031 "Cài đặt tin nhắn"? | ZLK:13; G001:32; G031:35; G034:40 | Không chặn (cosmetic) | Mọi case (bước điều hướng) | Dùng đường dẫn ZLK:13 (khớp G034); xác nhận trên môi trường |

**Q chặn toàn cục: 0.** Không cần "giả định thay Chờ hàng loạt" ngoài các GA dưới.

## 6. Giả định đề xuất (GA)

| GA | Nội dung giả định | Thay cho | Case chịu ảnh hưởng |
|---|---|---|---|
| GA-01 | "Quyền xem" = đúng tập tài khoản user nhìn thấy ở tab **khi chưa tìm / lọc** (Tất cả + ô trống); tìm / lọc chỉ thu hẹp tập này, không bao giờ mở rộng. Không suy diễn quy tắc theo vai | Q-01 (phần không theo vai) | BR-01, AC-02, AC-10 |
| GA-02 | Từ khóa còn 1 ký tự: vùng danh sách hiện **chỉ** thông báo NOTI-01 (không hiện thẻ), áp cả khi dropdown ≠ Tất cả và ưu tiên hơn NOTI-03/04/05 (ZLK:62). Hàng Danh sách tài khoản vẫn hiển thị (AC-06) | Q-05 | NOTI-01, AC-06[1] |
| GA-03 | "Real time" = kết quả tự cập nhật theo nội dung ô tìm kiếm, không cần Enter / nút; test chờ kết quả **ổn định sau khi dừng gõ**, không assert số ms. Không assert hiệu năng | Q-10, Q-13 | NR-01, mọi case tìm kiếm, perf-smoke |
| GA-04 | Không phân biệt dấu gồm `đ`/`Đ` ≡ `d`/`D` | Q-04 | BR-02 |
| GA-05 | Ký tự đặc biệt trong từ khóa được xử lý như **ký tự thường** (khớp nguyên văn, không lỗi / không crash); số ký tự tính theo ký tự hiển thị sau trim; lưới 5 cột chỉ là điều kiện của AC-07, case cuộn dùng cửa sổ cho đúng 5 cột | Q-06, Q-12 | BR-02, BR-05 |
| GA-06 | "Rời tab" (BR-07) gồm: chuyển sang tab con khác trong Thiết lập hội thoại rồi quay lại; sang menu khác rồi quay lại; tải lại trang | Q-09 | BR-07, AC-11 |
| GA-07 | AC-09 áp dụng cho Kết nối lại **UID trùng** (bản ghi cũ chuyển Đang hoạt động). Kết nối lại **UID khác** theo G001 BR07 (bản mới Đang hoạt động, bản cũ giữ Ngắt kết nối) → kết quả danh sách sinh ra theo BR-06; Ngắt kết nối từ Đang hoạt động theo BR-06 | Bổ sung AC-09/10 cho thao tác không có AC | BR-06 |
| GA-08 | "Thứ tự hiện tại" (BR-01) = thứ tự thẻ khi **Tất cả + ô trống**; kết quả tìm / lọc giữ **thứ tự tương đối** như vậy. Vị trí cuộn sau thao tác BR-06 và vị trí thẻ mới thêm **không assert** (Q-08) | Q-08 | BR-01, BR-06 |
| GA-09 | Không có nút xóa nhanh (×) trong ô tìm kiếm (spec không nêu) → không viết case cho nút này | Q-12 | NR-01 |

Case dựa GA: ghi `GA-nn` ở cột Trace sau BR/AC (brief §4).

## 7. Ước lượng case và chia part (Phase 2)

### 7.1 Ước lượng

| Cụm | BR / AC | Ước số case |
|---|---|---|
| Bố cục + giá trị mặc định (placeholder, vị trí, 3 lựa chọn dropdown, tiêu đề, thẻ) | NR-01, NR-02, AC-01 | 7 |
| Tìm theo tên (hoa / thường, dấu, trim, thừa khoảng trắng giữa từ, khớp liên tiếp, ranh giới 1 / 2 / 3 ký tự, không khớp, ký tự đặc biệt, `đ`) | BR-02, AC-02 | 16 |
| Tìm theo SĐT (đầu số, có / bỏ `0`, `+84`, 2 chữ số, 1 chữ số, giữa số không khớp, khoảng trắng giữa số, trim, tiền tố +84 / không SĐT) | BR-03, AC-03 | 15 |
| Lọc trạng thái | BR-04, AC-04 | 6 |
| Tìm + lọc (OR tên / SĐT, AND trạng thái, đổi qua lại, xóa từ khóa) | BR-04, AC-05 | 9 |
| Thông báo trong vùng danh sách (NOTI-01…05, ưu tiên, các thành phần giữ hiển thị) | NOTI, AC-06 | 10 |
| Phạm vi quyền xem + thứ tự | BR-01 | 5 |
| Cuộn: 10 / 11 tài khoản, không phân trang, header cố định, giữ vị trí trang, co theo chiều cao, thanh cuộn đúng lúc, về đầu khi đổi điều kiện | CR-01, BR-05, AC-07, AC-08 | 16 |
| Cập nhật sau thao tác thẻ (Kết nối lại trùng / khác UID, Ngắt kết nối, Thêm liên kết, Chọn nhân viên, Xóa) với tìm / lọc đang bật | BR-06, AC-09, AC-10 | 11 |
| Mặc định khi mở lại tab (từng kiểu rời tab, từng điều kiện đã đặt) | BR-07, AC-11 | 5 |
| Regression thao tác thẻ trong vùng cuộn (Kết nối lại, Ngắt kết nối, Xóa, Chọn nhân viên / phân quyền, Đồng bộ, Thêm liên kết) | regression-scope | 6 |
| Exploratory / flaky (gõ nhanh, xóa nhanh, Telex, dán, đổi cỡ cửa sổ khi đang cuộn) | flaky-risk | 5 |
| Perf-smoke (nhiều tài khoản) | Q-10 | 2 |
| Nhóm B (QA bổ sung, ví dụ Chờ Q) | — | gồm trong các cụm trên |
| **Tổng ước lượng** | | **~113 case** (khoảng 105-125) |

Ước tỷ lệ: nhóm A ~ 95 / nhóm B ~ 18. Case `Chờ`: ~ 20 (Q-01, 02, 03, 07, 08, 11).

### 7.2 Có cần chia part không?

**Có** — vượt trần ~55 case/part. Đề xuất **3 part**, mỗi part ~35-40 case, chia theo cụm độc lập (không phụ thuộc dữ liệu giữa các part; mỗi part tự khai fixture):

| Part | Cụm | Ước |
|---|---|---|
| P1 | Bố cục + Tìm theo tên + Tìm theo SĐT | ~38 |
| P2 | Lọc + Tìm + lọc + Thông báo + Phạm vi quyền xem / thứ tự | ~30 |
| P3 | Cuộn + Cập nhật sau thao tác + Mở lại tab + Regression + Exploratory + Perf | ~45 |

ID case liên tục `[TKLK_001…]` qua các part; Trace dùng đúng mã ở §2.

### 7.3 Dữ liệu / môi trường cần cho Phase 2-3

- Workspace test có ≥ 12 tài khoản Zalo liên kết (đủ để thành 3 hàng ở lưới 5 cột), một số **Ngắt kết nối**, số +84 đủ để test tiền tố; tài khoản tên nhiều từ có dấu; tài khoản tên chứa `Ban Hang` (A hoạt động, B + C ngắt kết nối theo AC-05).
- **Kết nối lại** (AC-09, AC-10[1]) và **Thêm liên kết** cần quét QR thật qua Chat-Zalo Service (`G001:49-52`): cần tài khoản Zalo thật / mock — planner ghi vào Preconditions; thiếu môi trường → bước đó ghi `Blocked (môi trường)`, không bịa kết quả.
- Vai test: Admin/Owner + Staff có quyền "Quản lý tài khoản Zalo" + Staff chỉ được phân quyền (cho Q-01).

## 8. Điểm đáng báo Hồng

1. Lane **normal**, không hard gate → **không cần dừng xin xác nhận**, đi thẳng Phase 2.
2. Tài liệu đã đánh mã sẵn (NR-01/02, CR-01, BR-01…07, NOTI-01…05, AC-01…11) → dùng nguyên mã; không phải gán mã mới.
3. Chỉ **1 Q chặn cục bộ** (Q-01 "quyền xem theo vai"); 14 Q còn lại không chặn, đã có GA.
4. **Xuất Excel** (G001:206) có thể bị bỏ sót ở header mới (Q-11); G001/G002 gọi "bảng / dòng" đã lỗi thời so với "thẻ".
5. AC-09/AC-10 cần quét QR / Chat-Zalo thật hoặc mock → cần môi trường.
6. Case trong `_parts/EPIC-WS-US1-P3.md` khớp từ khóa nhưng thuộc danh sách CẤM → chưa rà.

## 9. Output return cho parent

```yaml
status: ok
featureId: "NR-TK-LIEN-KET"
lane: normal
flags: [security-test, regression-scope, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ AC"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Thay phân trang bằng vùng cuộn + thêm tìm kiếm / lọc trên màn đã ship; 3 flag (security-test phạm vi quyền xem, regression-scope thao tác thẻ, flaky-risk real time + cuộn), không hard gate vì NR không đổi quyền / dữ liệu."
nextAction:
  - "ok → parent gọi qa-test-planner (Phase 2), chia 3 part, ~113 case"
```

## Q bổ sung từ Phase 3 (18/12)

> Ghi ở bước gộp Phase 3 (qa-test-case-writer, run OUTLINE-1712 đợt 2). Case liên quan theo ID của **file case chính** `wiki/qa/test-cases/NR-TK-LIEN-KET.md` (102 case: nhóm A `[TKLK_001]`–`[TKLK_086]`, nhóm B `[TKLK_087]`–`[TKLK_102]`; bảng ID part → ID file chính và Q tạm → Q chính thức: `wiki/qa/test-cases/_parts-NR-TK-LIEN-KET/ID-MAP.md`). Q-16…Q-18 do planner thêm ở Phase 2 (`TP-NR-TK-LIEN-KET` §5.2) — chép vào đây để intake đủ dãy số; Q mới của Phase 3 bắt đầu từ Q-19. Không Q nào chặn toàn cục.

| Q | Mã tạm | Mức | Câu hỏi | Dòng | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-16 | — (TP §5.2) | Không chặn | Quy tắc thứ tự "hiện tại" của danh sách (ngày liên kết? tên? trạng thái?) — seed cần thứ tự cụ thể để tính hàng / thẻ cuối | ZLK:52 | Mọi case nêu thứ tự / hàng; Expected so theo thứ tự tương đối với bản Tất cả (GA-08). Vị trí thẻ mới thêm `Chờ Q-08, Q-16` ở [TKLK_094] (nhóm B) |
| Q-17 | — (TP §5.2) | Chặn 1 case nhóm B | Từ khóa tiếng Việt dạng Unicode tổ hợp (dán / gõ từ nguồn khác) có khớp như dạng dựng sẵn không | ZLK:53 | [TKLK_087] `Chờ Q-17`, KHÔNG tính phủ |
| Q-18 | — (TP §5.2) | Chặn 1 case nhóm A | `09` (2 chữ số có `0` đầu): tính đủ 2 chữ số (khớp đầu số `09` → TK-01, 02, 03, 10, 11, 12) hay tương đương `9` (1 chữ số → "Nhập từ 2 ký tự để tìm kiếm")? BR-03 vừa nói "từ 2 chữ số" vừa nói "có / bỏ số 0 đầu cho cùng kết quả". **Căn cứ thêm từ Phase 3:** tên "Shop 0988 Online" (TK-10) chứa `09` → nếu hệ thống coi `09` là 1 chữ số (hiện hướng dẫn) thì vênh BR-02 / BR-04 (2 ký tự phải khớp tên) | ZLK:53-55 | [TKLK_020] `Chờ Q-18`, KHÔNG tính phủ (vế `09` của BR-03) |
| Q-19 | Q-P3-01 | Không chặn | "Chọn nhân viên" (`ZLK:38`, AC-10[2] `ZLK:85`, `G031:162`) có phải chính icon phân quyền mở popup Phân quyền nhân sự (`G002:200`, Z10 `ZCV:44`) không, hay là nút / màn khác? | ZLK:38, :85; G031:162; G002:200 | [TKLK_066], [TKLK_071], [TKLK_078], [TKLK_093], [TKLK_098], [TKLK_102] — bước ghi "Chọn nhân viên (icon phân quyền)"; Expected không đổi theo câu trả lời, chỉ đổi tên điều khiển |
| Q-20 | Q-P3-02 | Chặn 1 case nhóm B | BR-06 "áp dụng điều kiện trên dữ liệu tài khoản mới nhất": danh sách có tự cập nhật khi người dùng / phiên khác thao tác trên tài khoản (không tải lại trang), hay chỉ sau thao tác của chính user? | ZLK:57 | [TKLK_098] `Chờ Q-20`, KHÔNG tính phủ. Nhóm A ([TKLK_063]–[TKLK_070]) chỉ kiểm thao tác của chính user → không bị chặn |

**Số case sau Phase 3:** 102 (nhóm A 86, nhóm B 16; ước intake ~113, A ~95 / B ~18). Case `Chờ` = 14 (A 6: Q-01 ×4, Q-07, Q-18; B 8: Q-02, Q-03, Q-08 ×2, Q-09, Q-11, Q-17, Q-20).
