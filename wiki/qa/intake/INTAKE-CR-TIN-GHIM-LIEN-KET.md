---
featureId: CR-TIN-GHIM-LIEN-KET
caseCode: TGLK
title: "[Zalo Chat] Mở liên kết và thông báo sao chép trong popup tin ghim"
sourceDoc: "tailieu/outline-2026-12-17/[CR] [Zalo Chat] Mở liên kết và thông báo sao chép trong popup tin ghim.md (Change Request, Date 13/11/2026, BA Nguyễn Thị Phương Thảo, Status Approved, Priority Medium, ID trống; updatedAt Outline 2026-12-16T06:18Z; 80 dòng, nội dung từ dòng 3; Change Log §9 trống)"
specDependencies: "tailieu/[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (1).md (popup Tin nhắn) · tailieu/G036 - Giao diện khung hội thoại.md · tailieu/G015 - Hiển thị Thumbnail khi gửi kèm Link.md · tailieu/G014 - Ghim tin nhắn (2).md · tailieu/G003 - Chat.md"
createdBy: QA
createdAt: 2026-12-17
phase: 1 — intake & classification (CHƯA có plan / case)
status: ok
lane: normal
---

# INTAKE — CR-TIN-GHIM-LIEN-KET Mở liên kết và thông báo sao chép trong popup tin ghim

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case.
> **Quy ước trích dẫn:** `ZTG:<dòng>` = dòng trong file CR nguồn (nội dung từ dòng 3). `CRLS:<dòng>` = `[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (1).md` trong `tailieu/`. `CRLS_nnn` = mã case trong `wiki/qa/test-cases/CR-LICH-SU-NHOM.md` (trích `CRLS-TC:<dòng>`). `G036:`, `G015:`, `G014:`, `G003:` = dòng trong file cùng mã ở `tailieu/`. `ZXT:` = `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại.md`.
> **Quy ước project (brief run 17/12):** không có `.project-config.yml`, không có FEAT spine → config inline, featureId = `CR-TIN-GHIM-LIEN-KET`, mã case `TGLK`; không claim, không tick FEAT §4.4. Automation chưa cấu hình → Phase 4/5 bỏ qua. Tài liệu trong `tailieu/` là bản duy nhất; thiếu quy tắc = chưa cập nhật. Q đánh số từ Q-01, GA từ GA-01.

## 1. Nguồn và AC-source (B1)

- **AC-source = CR §4 Change Details (CR-01, CR-02: ZTG:41-42), §5 Business Rules BR-01…BR-04 (ZTG:48-51), §6 Toast TOAST-01/02 (ZTG:57-58), §7 Acceptance Criteria AC-01…AC-08 dạng Given/When/Then (ZTG:64-71), §8 Data Migration (ZTG:75).** Đủ testable. **Không `blocked-no-ac`.**
- Tài liệu **đã đánh mã** BR-01…BR-04, AC-01…AC-08, TOAST-01/02, CR-01/02 → giữ nguyên mã gốc. Hai mục **không có mã** (Data Migration ZTG:75; ràng buộc "giữ nguyên logic" ZTG:30, 34-35) → QA gán **BR-05**, **BR-06** (§2.1).
- **Phạm vi In (ZTG:26-30):** nhận diện, hiển thị, mở URL trong popup **Tin nhắn** của tin ghim, cho tin bình thường / thu hồi / xóa; toast theo kết quả sao chép qua icon **Sao chép**; giữ nguyên logic popup (mở, đóng, hiển thị theo trạng thái tin, thao tác sao chép).
- **Ngoài phạm vi (ZTG:32-35):** điều kiện mở popup, điều hướng đến tin trong khung chat, quyền xem lịch sử nhóm; nội dung được sao chép và trạng thái khả dụng của icon **Sao chép**.
- **Popup "Tin nhắn" là popup của CR lịch sử nhóm** (CRLS:86-97: tiêu đề **Tin nhắn**, "Từ {tên}", nội dung, icon copy, X, nút Đóng), chỉ mở khi thành viên **không có quyền xem tin nhắn trước thời điểm tham gia** click ghim trước mốc (CRLS:81). Không phải popup danh sách "Tin nhắn đã ghim" của G014 (G014:186). Môi trường test phải dựng theo kịch bản CRLS (GA-01).
- Không có ảnh UI đính kèm. Không có mục Exception / State machine / API contract.

## 2. Trục truy vết

### 2.1 Business Rule (trục chính) — 6 (4 gốc + 2 QA gán)

| BR | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| BR-01 | Nhận diện và hiển thị URL | Nhận diện từng URL trong **nội dung đang hiển thị** của popup: `http://`, `https://`, địa chỉ viết ngắn như `www.example.com`, `zalo.me/g/…`. Mỗi URL = 1 liên kết có **màu và gạch chân**. Văn bản và dấu câu ngoài URL giữ nguyên | ZTG:48 |
| BR-02 | Mở liên kết | Click → trình duyệt mở đúng địa chỉ trong **tab mới**, đủ đường dẫn, tham số, phần sau `#` | ZTG:49 |
| BR-03 | Trạng thái popup sau khi mở liên kết | Popup vẫn mở trên tab Zalo Chat, **giữ vị trí cuộn** tại lúc click | ZTG:50 |
| BR-04 | Thông báo kết quả sao chép | Sau khi có kết quả ghi bộ nhớ tạm → toast tương ứng (TOAST-01 thành công / TOAST-02 thất bại); popup vẫn mở | ZTG:51, :57-58 |
| BR-05 *(QA gán)* | Data Migration | Áp dụng nhận diện/mở liên kết cho cả tin ghim **trước** và **sau** triển khai; mở lại popup tin ghim cũ → URL bấm được ngay theo cùng quy tắc | ZTG:75 |
| BR-06 *(QA gán)* | Giữ nguyên logic hiện tại | Không đổi: điều kiện mở/đóng popup, hiển thị theo trạng thái tin, nội dung được sao chép, trạng thái khả dụng icon Sao chép, điều hướng, quyền xem lịch sử | ZTG:30, :34-35 |

Mã CR-01 (ZTG:41) ↔ BR-01/02/03; CR-02 (ZTG:42) ↔ BR-04.

### 2.2 Toast (bảng §6)

| ID | Điều kiện | Tiêu đề | Nội dung | Dòng |
|---|---|---|---|---|
| TOAST-01 | Ghi bộ nhớ tạm thành công | **Thành công** | **Đã sao chép vào bộ nhớ tạm** | ZTG:57 |
| TOAST-02 | Ghi bộ nhớ tạm thất bại | **Thất bại** | **Không thể sao chép nội dung. Vui lòng thử lại.** | ZTG:58 |

### 2.3 AC → BR

| AC | Kịch bản | BR | Dòng |
|---|---|---|---|
| AC-01 | Tin văn bản nhiều URL (`http://`, `https://`, viết ngắn) + dấu câu sau URL; click từng liên kết | BR-01, BR-02 | ZTG:64 |
| AC-02 | Mở URL có đường dẫn + tham số, quay lại tab Zalo Chat: popup còn mở đúng vị trí cuộn | BR-02, BR-03 | ZTG:65 |
| AC-03 | URL trong mô tả của tin ảnh | BR-01, BR-02 | ZTG:66 |
| AC-04 | Nội dung không URL: hiển thị văn bản | BR-01 | ZTG:67 |
| AC-05 | URL trong tin đã thu hồi | BR-01, BR-02 | ZTG:68 |
| AC-06 | URL trong tin đã xóa | BR-01, BR-02 | ZTG:69 |
| AC-07 | Sao chép thành công: TOAST-01 khi popup mở; dán ra đủ văn bản, URL, xuống dòng | BR-04 (+ BR-06 nội dung copy không đổi) | ZTG:70 |
| AC-08 | Sao chép thất bại (trình duyệt từ chối): TOAST-02, popup vẫn mở để thử lại | BR-04 | ZTG:71 |

Không có AC riêng cho: BR-05 (Data Migration), phần phụ BR-01 (màu + gạch chân từng URL ngoài AC-01), BR-06. Theo quy ước Hồng: quy tắc có trong BR/bảng mà không có AC riêng → **nhóm A**, Expected khẳng định đúng chữ tài liệu, Trace ghi BR.

## 3. Test-risk assessment (B2-B3, theo RISK_LANES.md § Lanes — QA)

| Flag | Có? | Lý do |
|---|---|---|
| `data-integrity` | Không | Không chạm tiền/tồn/số dư/migration dữ liệu. §8 "Data Migration" chỉ là áp dụng hiển thị cho tin ghim cũ, không biến đổi/ghi dữ liệu |
| `security-test` | Không | Không đổi permission/auth/tenant-scope; quyền xem lịch sử nhóm ngoài phạm vi (ZTG:34). Ghi chú: URL do người dùng nhập mở ra liên kết có thể bấm → QA dò an toàn liên kết (scheme lạ, tab opener, nội dung chứa thẻ) như case nhóm B, **không** tính flag vì không phải quyền/phân quyền |
| `regression-scope` | **Có** | Sửa popup **Tin nhắn** đã có (CRLS) và hành vi sao chép; cần rà lại mở/đóng/cuộn/copy của popup (ZTG:30) |
| `cross-service-e2e` | Không | Chỉ FE hiển thị + clipboard trình duyệt; không xuyên service |
| `multi-tenant-isolation` | Không | Không liên quan cô lập tenant |
| `flaky-risk` | **Có** | Kết quả ghi bộ nhớ tạm bất đồng bộ + phụ thuộc quyền trình duyệt (AC-08); toast hiện/ẩn theo thời gian; chuyển tab mới rồi quay lại |
| `no-ac-source` | Không | AC đủ (§1) |

**Số flag = 2 (regression-scope, flaky-risk); hard gate = 0 → lane `normal`.** Không có hard gate nào chạm → không cần dừng xin xác nhận (status `ok`).
Cờ contradiction: không có (tài liệu không tự nhận lane). Có **điểm vênh tài liệu** với CRLS (Đ-01, §6).

## 4. Test depth + loại test + skills (B4-B6)

- **Test depth:** Happy / Edge / Error phủ đủ mọi AC (AC-01…AC-08) và BR-01…BR-06.
- **recommendedTestTypes:**
  - `acceptance` (luôn)
  - `system` — luồng nhiều bước trong popup (cuộn → click liên kết → sang tab mới → quay lại; copy → toast → thử lại)
  - `regression` — popup CRLS (đóng bằng X / Đóng / lớp phủ / Esc, cuộn, copy, thao tác không kích hoạt màn phía sau) sau khi liên kết hoá nội dung
  - `exploratory` — theo `flaky-risk`: quyền clipboard bị chặn, bấm Sao chép dồn dập, toast chồng, URL biên / dấu câu biên (chờ Q-01, Q-02)
  - `a11y` (nhẹ) — liên kết không chỉ phân biệt bằng màu (có gạch chân), tiêu cự bàn phím trên liên kết, nhãn đọc màn hình của icon Sao chép / toast
  - **Không** `e2e` (không xuyên service/FE-BE nhiều bên), **không** `perf-smoke`; unit/integration/contract là của dev.
- **suggestedSkills:** `qa-test-design` (equivalence/boundary cho nhận diện URL), `qa-test-types`, `qa-test-data` (fixture tin ghim: văn bản nhiều URL, ảnh có mô tả chứa URL, đã thu hồi, đã xóa, tin ghim cũ, 120 dòng), `qa-defect`, `qa-exit-criteria`. Không cần `qa-api-test`; `qa-e2e-playwright` chỉ khi sau này tự động hoá (chưa cấu hình).

## 5. Câu hỏi cho BA (Q) — 8 câu, **2 chặn nhóm, 0 chặn toàn cục**

| Q | Mức | Câu hỏi | Chặn / ảnh hưởng |
|---|---|---|---|
| Q-01 | **Chặn nhóm** | Phạm vi "địa chỉ web viết ngắn" (ZTG:48) chỉ nêu ví dụ `www.example.com`, `zalo.me/g/…`. Domain trần không `www` (`example.com`, `cand.vn`), URL viết hoa/thường lẫn lộn (`HTTPS://`), địa chỉ email, IP/`localhost`, scheme khác (`ftp://`, `mailto:`, `javascript:`) có thành liên kết không? Quy tắc nhận diện này có thống nhất với G015 BR01 (G015:142 — chỉ `http://`/`https://`, `cand.vn` trần không phải link; G015:207) không? | Case biên nhận diện (domain trần, scheme lạ, hoa/thường, email) → `Chờ Q-01`, không tính phủ. Case 4 dạng chính của AC-01 không bị chặn |
| Q-02 | **Chặn nhóm** | Ranh giới cuối URL: dấu câu `. , ; : ! ?`, ngoặc `)` `]`, dấu nháy, `…` đứng sát URL thì tách khỏi URL hay thuộc URL? (AC-01 chỉ nói "có dấu câu đứng sau một URL", ZTG:64, không nêu dấu nào.) URL nằm trong ngoặc/trích dẫn? Ký tự `?`, `#`, `&`, `%` ở giữa/cuối? | Case dấu câu ngoài `.`/`,` đứng sau URL, URL trong ngoặc → `Chờ Q-02`. Case AC-01 với dấu `.` hoặc `,` giữ theo GA-07 |
| Q-03 | Không chặn | URL rất dài / không có khoảng trắng để xuống dòng: ngắt dòng, cắt, hay tràn ngang? Văn bản hiển thị của liên kết giữ nguyên chữ người gửi (không rút gọn, không thêm `https://`)? | Nhóm B, ĐO & GHI |
| Q-04 | Không chặn | "Nội dung đang hiển thị" (ZTG:48) gồm những vùng nào? Chỉ nội dung/mô tả tin, hay cả **tên tệp** (tin tệp, vd `www.abc.com.pdf`), **"Từ {Tên người gửi}"** chứa URL, mô tả của **video**, tin **chuyển tiếp**? AC-03 chỉ nêu mô tả ảnh | Nhóm B, ĐO & GHI. Mô tả video suy theo BR-01 (GA-08) |
| Q-05 | Không chặn | Ngoài click chuột trái: Ctrl/Cmd + click, chuột giữa, chuột phải ("Mở trong tab mới", "Sao chép địa chỉ liên kết"), Tab + Enter có được hỗ trợ/đúng kỳ vọng? Tab mới mở có tách khỏi tab Zalo Chat (không cho trang đích điều khiển tab gốc) không? | Nhóm B, ĐO & GHI |
| Q-06 | Không chặn | "Toast theo mẫu hiện tại của hệ thống" (ZTG:42): popup chưa có toast nên "mẫu hiện tại" lấy ở đâu (vd toast G003:213 "Đã chuyển tiếp", G003:273 E09)? Vị trí hiển thị, thời lượng tự ẩn, có nút đóng không, toast nằm **trên** lớp phủ popup (nhìn thấy được khi popup mở)? Bấm Sao chép nhiều lần liên tiếp: toast thay thế, xếp chồng hay bỏ qua? Toast còn hiển thị khi user đóng popup ngay sau đó? | Case kiểm **chữ** toast = nhóm A (TOAST-01/02 nguyên văn). Vị trí/thời lượng/dồn dập = nhóm B, ĐO & GHI |
| Q-07 | Không chặn | BR-04 không giới hạn loại tin: toast có hiện cho **mọi** loại tin có icon Sao chép enabled (văn bản, ảnh/video có mô tả, tệp — sao chép tên tệp, tin thu hồi/xóa còn nội dung) không? Click icon Sao chép khi đang **disabled** (ảnh/video không text) có toast không (ZTG:35 giữ nguyên trạng thái khả dụng)? | Đang áp GA-05; nhóm B nếu BA khác |
| Q-08 | Không chặn | **Vênh tài liệu (Đ-01):** CRLS BR-09 (CRLS:57) ghi phản hồi sao chép thành công/thất bại "kế thừa logic hiện tại", còn CR này (ZTG:15, :42) nói popup **chưa có toast**. Xác nhận CR này là bản hiệu lực và CRLS BR-09 cần cập nhật; case `CRLS_158` (CRLS-TC:218, đo phản hồi hiện tại) và Q-14 của CRLS (CRLS-TC:251) coi như được trả lời phần chuỗi toast? | Không ảnh hưởng viết case TGLK (theo CR này). Đầu việc cập nhật CRLS (§6) |

## 6. Ảnh hưởng chéo (rà chéo theo brief §3)

Đã grep `tailieu/` + `wiki/qa/test-cases/` (trừ danh sách cấm). Không đọc file cấm.

| # | Nơi | Phát hiện | Hệ quả |
|---|---|---|---|
| X-01 | `CRLS:57` (BR-09) vs `ZTG:15,42` | **Vênh logic:** CRLS để "thành công/thất bại kế thừa logic hiện tại"; CR này nói popup chưa có toast và thêm TOAST-01/02 | CR này (mới hơn, Approved) hiệu lực. Câu hỏi Q-08. CRLS chưa cập nhật |
| X-02 | `wiki/qa/test-cases/CR-LICH-SU-NHOM.md:218` (`CRLS_158`) | Case ĐO & GHI phản hồi sao chép thành công/thất bại, trỏ Q-14 | Nay có kỳ vọng xác định (TOAST-01/02). Đề xuất cập nhật `CRLS_158` + đóng Q-14 phần chuỗi toast (`CR-LICH-SU-NHOM.md:251`) — **không sửa trong run này**, ghi vào hàng đợi cho qa-wiki-logger |
| X-03 | `CR-LICH-SU-NHOM.md:108-117` (`CRLS_70`…`CRLS_78`, copy theo loại tin) và `:199` (`CRLS_139`, mất mạng + copy) | Expected hiện chỉ kiểm nội dung dán ra, không nói toast; `CRLS_139` ghi "phản hồi nào" | Sau CR này mỗi lần copy thành công sẽ có toast; `CRLS_139` (mất mạng) nên đối chiếu TOAST-02 chỉ khi ghi clipboard thất bại. Rà khi thực thi regression |
| X-04 | `CRLS:55-58` (BR-07, BR-08, BR-10) và `CRLS:93-97` | Popup: tin xóa/thu hồi giữ trạng thái, thao tác trong popup **không kích hoạt màn phía sau**, đóng bằng X/Đóng/lớp phủ/Esc giữ vị trí cuộn và nội dung đang soạn | BR-03 + BR-06 phải đối chiếu: click liên kết không đóng popup, không điều hướng đến tin ghim, không đổi nội dung soạn. Case regression TGLK |
| X-05 | `CRLS:81` (§5.2) | Điều kiện duy nhất mở popup: thành viên không có quyền xem tin cũ + ghim trước mốc | Fixture TGLK dựng theo kịch bản này (GA-01); không viết lại case điều kiện mở (ngoài phạm vi, ZTG:34) |
| X-06 | `G036:153` (BR20) | Tin đã thu hồi/xoá **giữ nội dung** (khác Zalo) | Nền cho AC-05/06: tin thu hồi/xóa vẫn có URL để click (GA-06) |
| X-07 | `G015:142` (BR01), `G015:207` | Nhận diện URL khi soạn tin (preview card): chỉ `http://`/`https://`, `cand.vn` trần không là link | Khác bề mặt nhưng khác quy tắc nhận diện so với ZTG:48 (`www.`, `zalo.me/g/…`) → Q-01. Không tự suy ra thống nhất |
| X-08 | `G014:186`, `G003:477-479` | Popup G014 là danh sách "Tin nhắn đã ghim" (chọn/bỏ ghim/thay thế), **khác** popup "Tin nhắn". G014 không có quy tắc URL hay sao chép (grep không khớp) | Tránh nhầm popup khi viết case; G014 không bị CR này đổi |
| X-09 | `ZXT:40` | Xem trước file không hỗ trợ ở popup tin ghim | Nhất quán với CRLS BR-10 (click tệp không mở/tải); case TGLK với tin tệp không kỳ vọng xem trước |
| X-10 | `G003:213`, `G003:273` | Mẫu toast hiện có ("Đã chuyển tiếp", lỗi chuyển tiếp thất bại) | Tham chiếu để ĐO vị trí/thời lượng toast (Q-06), không dùng làm chuỗi cho TGLK |

Không tìm thấy logic cũ bị lật ngoài X-01; không có case TGLK nào đã tồn tại (grep `TGLK`, `ZTG` không khớp).

## 7. Giả định đề xuất (GA)

| GA | Giả định | Dùng cho |
|---|---|---|
| GA-01 | Popup "Tin nhắn" dựng theo kịch bản CRLS: nhóm, toggle "Thành viên mới xem được tin gửi gần đây" = OFF, thành viên B vào nhóm sau khi tin ghim được gửi, B click tin ghim trước mốc tham gia. Điều kiện mở không phải đối tượng test (ZTG:34) | Mọi case (điều kiện đầu) |
| GA-02 | Nhận diện kỳ vọng **đúng bốn dạng BR-01 nêu**: `http://…`, `https://…`, `www.…`, `zalo.me/g/…`. Dạng khác (domain trần, scheme lạ, email, hoa/thường) → nhóm B / `Chờ Q-01` | Case biên nhận diện |
| GA-03 | "Trình duyệt từ chối ghi vào bộ nhớ tạm" (AC-08) giả lập bằng chặn quyền clipboard của trang trong cài đặt trình duyệt; khôi phục quyền → thử lại thành công | AC-08 + thử lại |
| GA-04 | Case toast kiểm **tiêu đề + nội dung nguyên văn** TOAST-01/02; vị trí/thời lượng/hiệu ứng chỉ ĐO & GHI (Q-06) | Case toast |
| GA-05 | Toast hiện cho mọi loại tin có icon Sao chép enabled; icon disabled không tạo toast vì trạng thái khả dụng không đổi (ZTG:35) | Case toast theo loại tin |
| GA-06 | Tin thu hồi/xóa còn hiển thị nội dung có URL (G036:153) nên click liên kết được như tin thường | AC-05, AC-06 |
| GA-07 | Với dấu câu thông thường `.` hoặc `,` đứng ngay sau URL, dấu câu nằm ngoài URL (AC-01, ZTG:64) | AC-01 và biên dấu câu cơ bản |
| GA-08 | Mô tả của tin **video** chứa URL xử lý như mô tả tin ảnh (AC-03) theo BR-01 "nội dung đang hiển thị" | Case video |

## 8. Ước lượng case và chia part

| Nhóm | Phạm vi | Ước số case |
|---|---|---|
| BR-01 nhận diện/hiển thị (4 dạng URL, màu + gạch chân, nhiều URL, dấu câu, không URL, biên Q-01/02/03) | AC-01, AC-04 | 14 |
| BR-02 mở liên kết (từng dạng, đường dẫn + tham số + `#`, tab mới, tiếng Việt/mã hóa, Ctrl+click/giữa/phải, bàn phím, tab opener) | AC-01, AC-02 | 10 |
| BR-03 trạng thái popup (giữ vị trí cuộn, popup còn mở, click liên tiếp nhiều liên kết, quay lại tab, không kích hoạt màn phía sau) | AC-02 | 5 |
| Loại tin (ảnh/video có mô tả, tin thu hồi, tin xóa, tin tệp/tên tệp, chuyển tiếp, "Từ {tên}") | AC-03, AC-05, AC-06 | 8 |
| BR-05 Data Migration (tin ghim cũ vs mới cùng quy tắc) | §8 | 3 |
| BR-04 toast (TOAST-01/02 nguyên văn, popup còn mở, dán đủ nội dung gồm URL + xuống dòng, thử lại sau thất bại, theo loại tin, icon disabled, click dồn dập, đóng popup khi toast hiện, vị trí/thời lượng) | AC-07, AC-08 | 14 |
| BR-06 không đổi nội dung copy / trạng thái icon / regression đóng-mở-cuộn popup | ZTG:30, :35 | 7 |
| Nhóm B: an toàn liên kết, a11y nhẹ, exploratory | — | 6 |
| **Tổng ước** | | **≈ 65-70** |

**Cần chia part: có** (vượt trần ~55 case/part). Đề xuất 2 part theo cùng mã `TGLK`:
- **P1 (≈ 40):** liên kết — BR-01, BR-02, BR-03, loại tin, BR-05 (AC-01…AC-06).
- **P2 (≈ 28):** toast sao chép + BR-06/regression + nhóm B (AC-07, AC-08).

**Thực tế (đồng bộ 17/12): 69 case = A 46 (`[TGLK_001]`–`[TGLK_046]`) + B 23 (`[TGLK_047]`–`[TGLK_069]`); `Chờ Q-nn` = 7 (nhóm B, [TGLK_047]–[TGLK_053]).**

Case phụ thuộc Q: `Chờ Q-01` / `Chờ Q-02` (khoảng 6-8 case biên), còn lại Q không chặn → nhóm B ĐO & GHI. Không Q chặn toàn cục → không đánh Chờ hàng loạt.

## 9. Kết quả classification (trả parent)

```yaml
status: ok
featureId: "CR-TIN-GHIM-LIEN-KET"
lane: normal
flags: [regression-scope, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ AC (AC-01…AC-08, BR-01…BR-06)"
recommendedTestTypes: [acceptance, system, regression, exploratory, a11y]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-defect, qa-exit-criteria]
reason: "CR giao diện nhỏ (liên kết hoá URL + toast sao chép) trong popup Tin nhắn đã có; 2 flag (regression-scope vì sửa popup CRLS đã ship, flaky-risk vì clipboard bất đồng bộ + quyền trình duyệt), không chạm hard gate nào."
nextAction:
  - "ok → parent gọi qa-test-planner (Phase 2); chia 2 part; Q-01/Q-02 chặn nhóm biên nhận diện, Q-08 là vênh CRLS cần BA xác nhận"
```

## Q bổ sung từ Phase 3 (17/12)

> Thêm khi gộp test case (/qa-orchestrator, 17/12/2026). Phát sinh trong lúc viết case 2 part (mã tạm Q-P1-01, Q-P1-02, Q-P2-01, Q-P2-02). Không có Q chặn; ID case theo file gộp `wiki/qa/test-cases/CR-TIN-GHIM-LIEN-KET.md`.

| Q | Mức | Câu hỏi | Chặn / ảnh hưởng |
|---|---|---|---|
| Q-09 | Không chặn | Địa chỉ viết ngắn (`www.example.com`, `zalo.me/g/…`) khi click được mở với giao thức nào (`https` hay `http`)? Hệ thống có tự thêm giao thức để không bị hiểu là đường dẫn tương đối dưới tên miền Gopany không? (ZTG:48-49) | [TGLK_011], [TGLK_012] chỉ kiểm máy chủ + đường dẫn, không kiểm giao thức |
| Q-10 | Không chặn | "Có màu" của liên kết (ZTG:48) là màu nào (mã màu / design system), có trạng thái hover và đã truy cập (visited) không, độ tương phản tối thiểu? | [TGLK_001] chỉ kiểm màu khác văn bản thường + gạch chân; [TGLK_061] (a11y) ĐO & GHI |
| Q-11 | Không chặn | Dữ liệu ghi vào bộ nhớ tạm khi bấm **Sao chép** chỉ là văn bản thuần hay kèm định dạng liên kết khi dán vào trình soạn có định dạng? "Không thay đổi nội dung được sao chép" (ZTG:35) có bao gồm việc dán ra không mang định dạng liên kết không? | [TGLK_068] (nhóm B); nhóm A [TGLK_029], [TGLK_038], [TGLK_039] chỉ kiểm văn bản dán ra |
| Q-12 | Không chặn viết case | Cách giả lập tin cậy "trình duyệt từ chối ghi vào bộ nhớ tạm" (AC-08, GA-03): chặn quyền Bộ nhớ tạm trong cài đặt trang có tác dụng không (một số trình duyệt vẫn cho ghi khi có thao tác click)? Dev/BA cung cấp cách giả lập (trình duyệt, cờ, môi trường) được không? (hỏi Dev/BA) | Ảnh hưởng khả năng chạy [TGLK_030]→[TGLK_032] (AC-08, Expected vẫn khẳng định TOAST-02) và [TGLK_065] |

> Đã đối chiếu lại ID với file case chính sau đổi số review 17/12 (thêm [TGLK_046] nhóm A, nhóm B +1): Q-10 [TGLK_060] → [TGLK_061]; Q-11 [TGLK_067] → [TGLK_068]; Q-12 [TGLK_064] → [TGLK_065].

---

17/12 đồng bộ metadata sau Phase 3/8: thêm số case thực tế ở §8 (69 case = A 46 + B 23; Chờ 7 nhóm B); sửa ID case liên quan Q-10/Q-11/Q-12 theo ID hiện hành. Status giữ `ok` (lane normal).
