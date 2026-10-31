---
id: TP-NR-SUPPORT-01-S2
feature: NR-SUPPORT-01-S2 (slice của NR-SUPPORT-01, không có FEAT spine — nguồn = tài liệu NR trong tailieu/)
createdBy: QA
createdAt: 2026-10-31
status: Ready          # Draft | Ready | Executing | Signed-off
lane: high-risk        # kế thừa parent NR-SUPPORT-01 (user Hồng xác nhận gate 31/10, shift-left); initiative gợi ý normal cho riêng S2
---

# TP-NR-SUPPORT-01-S2: Test Plan — Phía khách: tạo ticket, danh sách, chỉ số, chi tiết (Ticket hỗ trợ Gopany ↔ công ty khách)

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md`. AC-source = tài liệu NR `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md` (560 dòng; trích `NR:<dòng>`, mã FR/BR/AC/TC/§ là của chính tài liệu). Trục trace = **Business Rule**, kèm FR/AC/TC gốc (TC gốc chỉ là cột "đối chiếu", không thay test design).
> - Slice thuộc `wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md` (S2). Phân tích parent: `wiki/qa/intake/INTAKE-NR-SUPPORT-01.md` (Q-01…Q-37, lệch L1–L16, mâu thuẫn I1–I5).
> - **Quy ước project đã áp dụng:** (1) bỏ verify claim `owners.qa`/`status.qa`, KHÔNG tick FEAT §4.4 (không có FEAT); (2) không bịa mã lỗi / endpoint / chuỗi UI: chỉ dùng §11, §13 (`POST/GET support/tickets`, `GET support/meta`; 422/11000, 404/10004, 43001…), §12; chỗ tài liệu không nêu → ghi "quan sát" + tên câu hỏi, không tự suy; (3) kỳ vọng mặc định = **hành vi theo code mà NR mô tả** (NR:15, NR:536); "mong muốn sửa" mới là câu hỏi `Chờ Q-nn`; (4) shift-left: KHÔNG đánh `Chờ` hàng loạt — chỉ ở case chạm phần "mong muốn" của L-nn hoặc nhánh CHẶN KỲ VỌNG.
> - **Không lấn slice khác:** quyền xem / cô lập công ty / 404-403 / dữ liệu nội bộ (S1: FR-01, BR-01/02/16, AC-03/04/11); trả lời, đóng, mở lại, đánh giá, đã đọc (S3); hàng chờ, tạo thay, nhận, giao (S4); số học SLA, lịch, gói (S5); Goni tự trả lời (S6); cấu hình Thiết lập (S7); realtime, thông báo (S8). S2 chỉ **dùng** tài khoản / cấu hình do các slice đó chứng minh; không lặp ma trận quyền.

## 1. Scope

- **FEAT:** NR-SUPPORT-01-S2 — khách có quyền tạo mở ticket đúng mã / trạng thái / tin đầu / SLA / follower / tệp; kiểm biên đầu vào web vs API; danh sách (tìm, lọc, sắp xếp, phân trang, 4 chỉ số, 2 kiểu xem, nhóm thu gọn) và chi tiết phía khách hiển thị đúng.
- **In scope (QA black-box):** acceptance, system/E2E (luồng tạo → danh sách → chi tiết, hai lớp web + API), regression, exploratory, a11y, perf-smoke (nhẹ).
- **Out of scope (dev sở hữu):** unit / integration / contract — kể cả `tests/Workflow/Support/*` và `src/features/support-ticket/utils/__tests__/` (NR:532). Không viết lại bộ test của dev.
- **Ngoài phạm vi sản phẩm (NR:44, ghi để không bịa case):** không có xoá ticket, sửa tiêu đề / nội dung sau tạo, quản lý follower sau tạo, tải tiếp lịch sử; mobile, email ngoài phạm vi.

### 1.1 Sở hữu trace của S2 (đúng một chủ sở hữu, theo INIT-001)

| Mã | Nội dung (NR) | Nhóm case chính |
|---|---|---|
| FR-02 | Khách có quyền tạo mở ticket với loại, tiêu đề, mô tả, ưu tiên, ô bắt buộc, tệp, follower hợp lệ (NR:138) | G1, G2, G3, G4 |
| FR-03 | Ticket mới có mã riêng, tác vụ dự án hỗ trợ, hội thoại, tin đầu; không nhận follower / media khác công ty (NR:139) | G1, G3 |
| FR-04 | Danh sách khách: tìm, lọc, sắp xếp, phân trang, chỉ số cùng phạm vi quyền (NR:140) | G5 |
| FR-05 | Chi tiết khách: hội thoại, hoạt động công khai, thuộc tính, thời gian hỗ trợ (NR:141) | G6 |
| BR-03 | Mã từ bộ đếm có khoá, cột mã duy nhất, tiền tố `HT-`, đếm khởi tạo 1000 (NR:210) | G1 |
| BR-04 | Tiêu đề API 3–255; mô tả ≤10.000; `extra` ≤20 giá trị × ≤2.000 ký tự; ô bắt buộc theo loại (NR:211) | G2 |
| BR-05 | Tối đa 20 media, 20 follower; UID chuỗi số; follower cùng công ty; không lưu người mở lặp; media cùng công ty (NR:212) | G3 |
| BR-06 | Ưu tiên: `customerSelectable`, `urgent` theo gói, bỏ priority → mặc định loại (NR:213) | G4 |
| BR-24 | Chỉ số khách + trung bình phản hồi 500 ticket / 30 ngày (NR:274) | G5 |
| AC-01 | Tạo đủ dữ liệu → mã, "Đã tiếp nhận", tin mô tả, follower, hai hạn SLA, mở chi tiết (NR:301) | G1 |
| AC-02 | Thiếu dữ liệu / sai kiểu / giới hạn → không tạo dở, web báo lỗi, API 422 theo trường, sửa gửi lại được (NR:302) — **vế "tạo"**; vế "trả lời" nằm ở S3 | G2, G3 |
| TC (đối chiếu) | TC-05 → G1 · TC-06 → G2 · TC-07 → G3 · TC-08 → G4 · TC-09 → G5 · TC-40 (phần `extra`) → G6 | — |

**Dùng nhưng không sở hữu:** §9.2 (6 loại + ô bắt buộc), §9.3 (bảng ưu tiên — số học thuộc S5), §5.2 / §5.3, §11 (`new.*`, `customer.*`), §13.1–13.2, 43001, 422/11000.

### 1.2 Nhóm case (chiến lược thiết kế)

Số case: initiative ước ~45; plan ban đầu ước ~54 + 3 a11y; **thực tế file case có 142 case (mã `SUP2`; nhóm A 128 / nhóm B 14)** vì bảng biên được tách từng biến thể (NR:487: mỗi biến thể ghi kết quả riêng). Cột "Ước" dưới đây là ước lượng ban đầu, số thật ở file case.

| Nhóm | Tên | Kỹ thuật | BR / AC / FR | Ước | Ghi chú |
|---|---|---|---|---|---|
| **G1** | Tạo ticket luồng chính + mã ticket | Happy path hai lớp (web, API); state sau tạo; unique / tăng dần; tải song song | BR-03 · AC-01 · FR-02/03 · TC-05 | 6 | Mã đầu **không** giả định `HT-1001` (NR:210); API trả **HTTP 200** (NR:373); Goni tắt để tách phép kiểm |
| **G2** | Biên đầu vào BR-04 (tiêu đề, mô tả, extra, ô bắt buộc) | Boundary value + equivalence, data-driven; web vs API (L2) | BR-04 · AC-02 (vế tạo) · FR-02 · TC-06 | 13 | Bảng biên mục 1.3 |
| **G3** | Tệp, follower, media BR-05 | Boundary (±1 byte) + equivalence; cùng công ty | BR-05 · AC-02 · FR-03 · TC-07 | 10 | Web 10 / 2 / 5 / 15 MiB; API 20 / 20 (L1) |
| **G4** | Ưu tiên theo loại × gói BR-06 | **Decision table** loại × gói × priority gửi | BR-06 · TC-08 | 7 | Mục 1.4; biến thể cấu hình cần môi trường cô lập (Q-20) |
| **G5** | Danh sách + chỉ số BR-24 | Oracle bộ seed cố định; boundary tháng / 30 ngày / 500; pagination; filter × sort | BR-24 · FR-04 · TC-09 | 12 | Mục 1.5 (oracle), bảng biên mục 1.3 |
| **G6** | Chi tiết khách | Bảng trường hiển thị × trạng thái; negative (không có control sửa) | FR-05 · §5.3 · TC-40 (`extra`) | 6 | `extra` chưa hiện = kỳ vọng theo code (L5) |
| **X** | a11y / exploratory / perf-smoke | Charter (mục 2) | — | 3 a11y + charter | Không tính đếm AC |

Kiểm đếm trace: BR 5/5 (03, 04, 05, 06, 24) · AC 2/2 (01, 02) · FR 4/4 (02, 03, 04, 05) · TC gốc 5/5 (05–09).

### 1.3 Bảng biên cụ thể (boundary value + equivalence)

Quy ước: **V** = hợp lệ, **I** = không hợp lệ. Cột kỳ vọng = theo code/NR. Ô "(quan sát)" = NR không nêu, ghi nhận, KHÔNG đóng PASS/FAIL (xem Q-29). Độ dài tiêu đề **tính cả tiền tố cô lập** (mục 3.3): chuỗi biên dựng bằng tiền tố + ký tự đệm cho đủ chính xác tổng.

**(a) Tiêu đề — kiểm từng lớp (BR-04, L2, NR:94, NR:496)**

| Giá trị (ký tự) | Lớp | Kỳ vọng theo code | Ghi |
|---|---|---|---|
| 0 (rỗng) | Web | Web kiểm rỗng → báo lỗi, không gửi (`new.errors.field` cho ô chữ; riêng tiêu đề: thông báo thiếu theo web, chuỗi quan sát) | AC-02 |
| 1, 2 | Web | **Web không chặn**; gửi lên backend rồi 422 (lỗi theo trường) — web hiện lỗi, giữ dữ liệu | L2; **Chờ Q-07** chỉ cho phần "mong muốn: web chặn min 3" |
| 1 | API | 422/11000 | |
| 2 | API | 422/11000 (I, biên dưới −1) | |
| 3 | API / Web | V (biên dưới) | |
| 4 | API | V (biên dưới +1) | |
| 190 | Web | V | |
| 191 | Web | V (biên trên web) | |
| 192 | Web | Web **chặn nhập**; dán 192 → chỉ còn 191 (hoặc không nhận) — quan sát cách cắt | L2 |
| 254, 255 | API | V (255 = biên trên API); web **không** tạo được 192–255 | Lệch lớp web/API ghi nhận |
| 256 | API | 422/11000 (I) | |
| 255 ký tự có dấu tiếng Việt (đếm ký tự, không đếm byte) | API | V — tài liệu nói "ký tự" | Emoji / ký tự ngoài BMP → (quan sát) |
| `"   "` (toàn khoảng trắng), tiêu đề có khoảng trắng đầu/cuối | Web, API | (quan sát) Q-29 | Không bịa kỳ vọng trim |

**(b) Mô tả, extra (BR-04)**

| Trường | Giá trị | Kỳ vọng |
|---|---|---|
| `description` | rỗng / thiếu | I: 422 (mô tả bắt buộc) |
| | 1 ký tự | V |
| | 10.000 ký tự | V (biên trên) |
| | 10.001 ký tự | I: 422/11000 |
| | 10.000 / 10.001 **nội dung chữ + thẻ HTML** | **đếm gì (HTML hay chữ)? (quan sát)** — Q-28; bộ đo: gửi API chuỗi `<p>` + 9.996 chữ + `</p>` = 10.003 tổng vs 9.996 chữ |
| `extra[key]` mỗi giá trị | 0 (rỗng với ô bắt buộc) | I: 422 `extra.duong_dan_man_loi` (bug) |
| | 2.000 | V |
| | 2.001 | I: 422 |
| `extra` số giá trị | 20 | V |
| | 21 | I: 422 (BR-04 "tối đa 20") |
| `extra` khoá ngoài loại hiện tại | 1 khoá lạ | Không lưu (BR-04 "chỉ ô chữ của loại hiện tại được lưu"); kiểm GET chi tiết `extra` không chứa khoá lạ |
| ô tệp bắt buộc (`anh_chup`, bug) | 0 media | I: 422 `attachments` (web: `new.errors.attachments`) |
| | 1 media **không phải ảnh** (PDF) | Tạo được theo code (chỉ kiểm có media) — **Chờ Q-07** phần mong muốn |
| | 1 ảnh hợp lệ | V |

**(c) Tệp trên web (BR-05, NR:96, L1) — 1 MiB = 1.048.576 byte**

| Biến | Giá trị | Kỳ vọng |
|---|---|---|
| Số tệp | 9, 10 | V |
| | 11 (chọn một lượt) | Web chỉ nhận số vừa chỗ còn lại (tệp thứ 11 bị bỏ) — quan sát thông báo |
| | chọn thêm khi đã đủ 10 | Không nhận thêm |
| Ảnh (mỗi tệp) | 2.097.151 byte (2 MiB − 1) | V |
| | 2.097.152 byte (đúng 2 MiB) | V ("tối đa") |
| | 2.097.153 byte (+1) | Loại / báo lỗi dung lượng |
| | **2.000.000 và 2.000.001 byte** (2 MB thập phân) | Nhận cả hai (ngưỡng thực = 2 MiB; kiểm nhãn "2 MB" `new.fileLimits` không làm ngưỡng thấp hơn) — **Chờ Q-07** (nhãn MB vs MiB) |
| Tệp khác ảnh (mỗi tệp) | 5.242.879 / 5.242.880 | V |
| | 5.242.881 | Loại |
| Tổng | 3 tệp × 5.242.880 = 15.728.640 (đúng 15 MiB) | V |
| | 15.728.639 (5 MiB, 5 MiB, 5 MiB − 1) | V |
| | 15.728.641 (3 × 5 MiB + 1 tệp 1 byte) | Tệp làm vượt tổng bị loại / báo lỗi — quan sát tệp nào bị loại |
| Đuôi tệp | `.exe`/đuôi không thuộc danh sách cho phép | Web loại (NR:497 "loại dữ liệu sai đuôi"); danh sách đuôi cho phép (quan sát) — Q-29 |
| Ngưỡng thiết kế 20 MB / tệp | tệp 6 MiB, 20 MB | **Không dùng làm kỳ vọng** (NR:96): tệp > 5 MiB bị loại; ghi nhận thiết kế 20 MB — **Chờ Q-07** |

**(d) API: media, follower (BR-05)**

| Biến | Giá trị | Kỳ vọng |
|---|---|---|
| `attachments` (mã media của A) | 0, 1, 19, 20 | V |
| | 21 | I: 422/11000 (`attachments`) |
| `followerIds` (UID cùng công ty A, ≠ người mở) | 0, 1, 19, 20 | V |
| | 21 | I: 422/11000 |
| Người mở nằm trong `followerIds` | [A1, A2] khi A1 mở | `followers` chỉ còn A2 (không lưu người mở lặp) |
| UID trùng lặp trong danh sách | [A2, A2] | (quan sát; Q-29) — NR không nêu; ghi số dòng follower thực tế. Case SUP2_63 là **Chờ toàn phần** (không tính phủ) |
| Follower ở công ty B / UID không tồn tại / staff ID nội bộ thay vì UID | 1 giá trị | I: 422; không tạo ticket, không tạo dòng follower |
| Media thuộc công ty B (hoặc người dùng khác công ty) | 1 mã | I: 422; không tạo ticket |
| UID dạng số (không phải chuỗi) | 1 giá trị | (quan sát) — BR-05 "UID dạng chuỗi số hoặc giá trị tương ứng" |

**(e) Danh sách / phân trang (FR-04, NR:392)**

| Biến | Giá trị | Kỳ vọng |
|---|---|---|
| `perPage` | thiếu | 20 |
| | 1 | V; `lastPage = total` |
| | 100 | V |
| | 0, 101 | (quan sát: 422 hoặc kẹp giá trị; **không** 500) — Q-29 |
| `page` | 1, `lastPage` | V |
| | `lastPage + 1` | (quan sát; Q-29) — NR không nêu; không 500 |
| | 0, −1 (`page ≤ 0`) | (quan sát; Q-29) — 422 hoặc kẹp về 1; không 500 |
| `q` | 100 ký tự | V |
| | 101 ký tự | (quan sát: từ chối theo validate) — NR:392 "tối đa 100" |
| `sort` | `updated` (mặc định) / `created` / `priority` / `sla` | `sla` xử lý như `updated` phía khách (NR:392) |
| `status` | 6 mã nhóm khách (mục 1.5) / mã lạ | mã lạ (quan sát) — Q-29 |

### 1.4 Decision table BR-06 — loại × gói × priority gửi

Mặc định loại (NR:244-251): bug **high**, howto **low**, account **medium**, billing **medium**, feature **low**, data **high**. Gói: **G-no** (không có ghi đè), **G-U** (ghi đè, `allowUrgent=true`), **G-N** (ghi đè, `allowUrgent=false`).

| # | Điều kiện (priority gửi) | Gói | Kỳ vọng | Lớp | Nguồn |
|---|---|---|---|---|---|
| D1 | bỏ hẳn `priority` — lặp 6 loại | mọi gói | Lưu = mặc định loại (high/low/medium/medium/low/high) | API (data-driven 6 dòng) | BR-06, TC-08 |
| D2 | `priority` ∈ {high, medium, low} (selectable) | mọi gói | Lưu đúng mức gửi | API | BR-06 |
| D3 | `priority=urgent` | G-no, G-N | 422 (urgent trái quyền); không tạo ticket | API | TC-08 |
| D4 | `priority=urgent` | G-U | V; lưu urgent | API | BR-06 |
| D5 | `priority` không tồn tại (vd `critical`) | mọi gói | 422/11000 | API | AC-02 |
| D6 | `priority` có `customerSelectable=false` (mức không phải urgent, cần cấu hình) | mọi gói | 422 | API — cần môi trường cô lập (Q-20) | BR-06 |
| D7 | bỏ `priority`, loại có mặc định **không** customerSelectable | mọi gói | V — mặc định loại được chấp nhận (ngoại lệ BR-06); phân biệt với D6 (có gửi priority) | API — cần cấu hình cô lập | BR-06, Q-25 (chỉ ghi nhận ý định, **không Chờ**) |
| W1 | Web: `meta.priorities[].selectable` | G-no, G-N → không có urgent; G-U → có urgent | Danh sách lựa chọn trên form khớp meta | Web + `GET support/meta` | §13.1 |
| W2 | Web: mở form lần đầu | — | Loại đầu tiên (theo thứ tự meta) được chọn; ưu tiên = mặc định loại đó | Web | NR:92 |
| W3 | Web: đổi loại bug → howto → account | — | Ưu tiên = mặc định loại mới nếu nằm trong danh sách chọn được; nếu không → giữ mức hiện tại hợp lệ, hoặc mức đầu tiên | Web | NR:92 |

Ghi: D6/D7/W3 nhánh "mặc định không nằm trong danh sách chọn được" cần đổi cấu hình loại / ưu tiên (S7 sở hữu việc đổi) → chạy ở môi trường cô lập hoặc khôi phục cấu hình sau case (Q-20). Chưa có môi trường đó thì case giữ trạng thái "Blocked (môi trường)", không phải `Chờ Q`.

### 1.5 Oracle chỉ số BR-24 (bộ seed cố định)

Chỉ số tính trên **tập người xem có quyền xem** (không theo filter / page). Để oracle tuyệt đối không bị đồng nghiệp / slice khác làm nhiễu trên Test dùng chung, dùng tài khoản riêng: **A4** (đếm), **A5** (KPI nhỏ), **A6** (KPI 500 mẫu) — nhân viên công ty A, có `create`, chỉ dùng cho S2; người dùng thường chỉ thấy ticket mình mở / theo dõi (BR-02) nên tập xem = đúng bộ seed. Admin A (toàn công ty) dùng **delta** (đếm trước / sau), không assert tuyệt đối.

Seed A4 (rating đang bật; "M" = tháng chạy, "M−1" = tháng trước; `resolved_at` chỉnh qua seed/Dev, Q-15):

| ID | Bước nội bộ → nhóm khách | Ưu tiên | `resolved_at` | Đánh giá |
|---|---|---|---|---|
| S-01 | new → `received` | medium | — | — |
| S-02 | in_progress | high | — | — |
| S-03 | escalated → `in_progress` | urgent | — | — |
| S-04 | waiting_customer | low | — | — |
| S-05 | waiting_customer | high | — | — |
| S-06 | resolved | medium | M (đầu tháng +1 phút) | chưa |
| S-07 | resolved | low | M−1 (cuối tháng 23:59) | đã chấm |
| S-08 | closed | high | M (giữa tháng) | chưa |
| S-09 | closed | urgent | M | đã chấm |
| S-10 | canceled | medium | — | — |
| S-11 | closed | low | M−1 | chưa |
| S-12 | canceled | low | — | — |
| S-13 | in_progress (đã resolved trong M rồi A4 mở lại; BR-14 xoá `resolved_at`) | medium | — (đã xoá) | — |

**Kết quả mong đợi (A4):** tổng ticket = 13.

| Chỉ số | Giá trị | Cách tính |
|---|---|---|
| Đang mở | **6** | S-01…S-05 + S-13 (loại resolved/closed/canceled) |
| Cần anh/chị phản hồi | **2** | S-04, S-05 (`waiting_customer`); cũng là giá trị badge menu (NR:78) |
| Đã xử lý tháng này | **3** | S-06, S-08, S-09 (`resolved_at` ∈ M); S-07, S-11 thuộc M−1; S-13 đã bị xoá mốc |
| Chờ đánh giá (`pendingRating`) | **3** | S-06, S-08, S-11 (resolved/closed, chưa chấm, đánh giá bật); **đánh giá tắt → 0** |
| Ưu tiên cao | **5 hoặc 3** | (high/urgent) trên toàn bộ = S-02, S-03, S-05, S-08, S-09 = 5; chỉ trong tập đang mở = 3. **BR-24 không nêu phạm vi → Chờ Q-27**; ghi cả hai giá trị quan sát |
| Nhóm lọc `status` | received 1 · in_progress 3 (gồm escalated, S-13) · waiting_customer 2 · resolved 2 · closed 3 · canceled 2 (=13) | TC-09 "in_progress gồm escalated" |
| Phân trang | `perPage=5` → `lastPage=3`; `perPage=13` → 1; `perPage=1` → 13; `page=4,perPage=5` → rỗng, `total=13` | |

Biên tháng: thêm ticket có `resolved_at` = **00:00:00 ngày 1 của M** (tính M) và **23:59:59 ngày cuối M−1** (tính M−1); múi giờ tính theo Asia/Saigon (NR:167) — ghi ngày chạy, không chạy xuyên nửa đêm cuối tháng (hôm nay 31/10: số "tháng này" đổi sau 00:00 01/11).

**KPI phản hồi đầu tiên** (trung bình phút làm việc tạo → phản hồi đầu của người xử lý; tối đa 500 ticket mới nhất, tạo trong 30 ngày, đã có phản hồi; không trừ thời gian dừng):

| Bộ | Dữ liệu | Kỳ vọng |
|---|---|---|
| K-set (A5) | K-01 60 phút; K-02 120; K-03 180 (cùng trong giờ làm việc) | trung bình **120** |
| + K-04 | tạo 31 ngày trước, 600 phút | không tính (ngoài 30 ngày) → vẫn 120 |
| + K-05 | trong 30 ngày, chưa phản hồi | không tính |
| + K-06 | trong 30 ngày, chỉ có tin Goni | không tính (Goni không ghi `first_responded_at`) |
| + K-07 | tạo T6 16:30, phản hồi T2 08:30 kế (ví dụ T6 23/10/2026 → T2 26/10/2026) | 90 phút làm việc (60 + 30), **không** phải 64 giờ treo tường → trung bình bộ 4 mẫu = **112,5** (hiển thị làm tròn thế nào: quan sát) |
| Biên 30 ngày | ticket tạo 30 ngày − 1 phút / 30 ngày + 1 phút | trong / ngoài cửa sổ (cần chỉnh `created_at` hoặc đồng hồ thử, Q-15) |
| 500 mẫu (A6) | 501 ticket đã phản hồi trong 30 ngày: 500 mới nhất = 60 phút, ticket thứ 501 (cũ nhất) = 6.000 | trung bình **60** (không phải ≈71,9) |
| Không mẫu | tài khoản chưa có phản hồi | hiện **Chưa có** (theo TC-09; khoá chuỗi không nằm §11 — quan sát) |

### 1.6 Ma trận web vs API — kỳ vọng từng lớp (L-nn)

| Mặt | Web (FE) | API (BE) | L / Q | Cách ghi trong case |
|---|---|---|---|---|
| Tiêu đề | chặn nhập > 191; chỉ kiểm rỗng | 3–255 | L2 / Q-07 | Case riêng từng lớp; web 1–2 → 422 từ API, **không** coi là lỗi web; mong muốn min-3-web = Chờ Q-07 |
| Số / dung lượng tệp | 10 tệp; ảnh 2 MiB; khác 5 MiB; tổng 15 MiB | ≤20 media | L1 / Q-07 | Không dùng 20 MB thiết kế; Chờ Q-07 cho nhãn MB vs MiB và mong muốn 20 MB |
| Ô tệp bắt buộc | kiểm có tệp | kiểm có media, không kiểm kiểu ảnh | Q-07 | Tạo được với PDF ở `anh_chup`; Chờ Q-07 mong muốn |
| Ưu tiên | danh sách từ `meta` | theo BR-06 (rộng hơn khi bỏ priority) | Q-25 | Hai lớp riêng; không Chờ |
| `extra` | nhập ở form | trả `extra[{key,label,value}]` | L5 / Q-10 | API có, UI chi tiết **không** hiện = theo code; Chờ Q-10 mong muốn |
| Cột Goni ở form | hiện lời giới thiệu theo loại; không gợi ý theo nội dung nhập; không kiểm `connected` | — | L12 / Q-11 | Theo code; Chờ Q-11 mong muốn |
| HTML | rich editor, gửi / hiển thị HTML đã lọc | lọc phía server | L11 | Theo code; không dùng báo cáo cũ "chữ thường" |
| Mã ticket | hiển thị `HT-<số>` | cấp từ bộ đếm | — | Assert định dạng + duy nhất, không assert giá trị cụ thể |

### 1.7 Phân biệt "Chờ" (shift-left, không hàng loạt)

Case có kỳ vọng theo code rõ ràng **vẫn tính phủ** phần theo code; dòng `Chờ Q-nn` chỉ ghi phần "mong muốn", không tính phủ phần đó. Chỉ case không có kỳ vọng theo code (Q-27) mới không tính phủ.

| Case thuộc | Phần đánh `Chờ` | Q |
|---|---|---|
| G2: tiêu đề 1–2 ký tự trên web | web chặn min 3? | Q-07 |
| G2: `anh_chup` nhận PDF | bắt buộc là ảnh? | Q-07 |
| G3: tệp > 5 MiB / 20 MB thiết kế; nhãn "2 MB / 5 MB" | giới hạn 20 MB hay MiB code; chữ MB vs MiB | Q-07 |
| G6: `extra` không hiện ở chi tiết | có hiện ở chi tiết? (người xử lý không đọc được thông tin bắt buộc nhập — có thể Major) | Q-10 |
| G1/G2: cột Goni ở form | gợi ý theo nội dung nhập | Q-11 |
| G5: "Ưu tiên cao", "Chờ đánh giá" trên UI; phạm vi "ưu tiên cao" | UI hiển thị 4 hay 6; đếm toàn bộ hay đang mở | Q-27 (mới) |

Q-05, Q-09, Q-12 **không chạm S2** (Q-05: cấu hình trên ticket đang tồn tại — S5/S7; Q-09: sửa quy trình — S7; Q-12: quyền giao người / sửa đánh giá — S3/S4). Không đánh `Chờ` các Q này ở S2.

## 2. Test types áp dụng

`testDepth`: kế thừa **deep** của parent cho BR-03…06, BR-24; **standard** cho chi tiết (G6). Hard gate chạm nhẹ: `multi-tenant-isolation` (BR-05 cùng công ty; chỉ số theo phạm vi — ma trận chính ở S1), `data-integrity` (mã duy nhất, không tạo dở — AC-02), `security-test` (HTML lọc, urgent trái quyền — API là chốt chặn thật vì web chỉ kiểm phía client).

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01 (G1), AC-02 vế tạo (G2, G3); mỗi BR-03/04/05/06/24 ≥ 1 case Happy + Edge + Error; bảng biên mục 1.3, decision table 1.4, oracle 1.5 làm nguồn. Case theo từng bước Steps (Expected theo bước, memory 15/10) |
| System / E2E | ✅ | (1) Luồng tạo → chuyển chi tiết theo mã → hiện ở danh sách + chỉ số tăng → A2 / admin A xem được; (2) hai lớp web + API cho cùng dữ liệu (so khớp response với UI); (3) Goni tắt để tách (không phải cross-service). Không đủ điều kiện `cross-service-e2e` ở S2 |
| Regression | ✅ | Bộ smoke S2 (G1 happy, G2 biên chính, G4 D1–D4, G5 oracle) chạy lại sau mỗi lần Dev sửa; ứng viên `wiki/qa/regression-suite/` sau nghiệm thu; hồi quy menu / Hội thoại thuộc S8 |
| Exploratory | ✅ | Charter: (1) bấm gửi 2 lần nhanh / thử lại sau lỗi mạng (không có chống trùng tạo ticket — ghi nhận số ticket tạo ra); (2) đổi loại giữa chừng khi đã điền ô bổ sung / chọn tệp — dữ liệu ô cũ có bị gửi? (BR-04 chỉ lưu ô của loại hiện tại); (3) tệp tải lên trước, rồi tạo lỗi 422 → media mồ côi? (NR:92 tải trước); (4) ký tự đặc biệt trong `q` (`%`, `_`, dấu nháy), `q` không phân biệt hoa thường? (quan sát); (5) tiêu đề 255 ký tự không ngắt dòng làm vỡ layout danh sách / bảng / chi tiết; (6) HTML trong tiêu đề (`<b>`) hiển thị như chữ; (7) gõ mã task (vd `CSKH-12`) vào mô tả không thành thẻ / liên kết (NR:165); (8) tạo ticket khi hai phiên cùng người dùng; (9) ranh giới nửa đêm đầu / cuối tháng với "Đã xử lý tháng này" |
| Accessibility (a11y) | ✅ | 3 case: (a) form tạo (nhãn ô, thông báo lỗi liên kết với ô — `aria-describedby`/live region, thứ tự Tab, rich editor có nhãn, chọn tệp bằng bàn phím); (b) danh sách + bảng + nhóm thu gọn (mở/đóng bằng bàn phím, trạng thái expanded, 4 chỉ số có nhãn đọc được); (c) chi tiết (tab **Trao đổi** / **Hoạt động**, sao chép liên kết). axe qua Playwright; mức theo parent high-risk; NR không nêu a11y (Q-21 KHÔNG CHẶN) → không bịa tiêu chí ngoài chuẩn chung |
| Perf-smoke | ✅ | Nhẹ: danh sách `perPage=100`, KPI trên 500 ticket (A6), tải trang khi 501 ticket. NR:168 chưa có chỉ tiêu → **ghi mốc đo, không assert ngưỡng** (Q-22) |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env thực tế:** chỉ có **Test** dùng chung (công ty nhà H id 38) — không có local / staging / uat. Chạy chính = Test; đã merge 31/10 nhưng **chưa nghiệm thu, chưa chạy ca nào** (NR:8, NR:539) → Q-01 (commit nào đang chạy) là điều kiện của mọi kỳ vọng theo code.
- **Khoá so sánh:** ghi commit BE / FE (Q-01) và ngày chạy vào mỗi run.
- **Dịch vụ phụ:** S2 **không cần** scheduler / worker Goni / Reverb. Goni cần ở trạng thái **tắt hoặc chưa kết nối** (NR:TC-05) — loại `howto` mặc định Goni bật (NR:247): xác nhận qua Q-14 / Q-20, KHÔNG tự đổi cấu hình trên Test dùng chung.
- **Chưa biết:** URL Test, tài khoản thật, cách cấp quyền (Q-16), cơ chế seed ngày / `resolved_at` / `created_at` (Q-15) → chặn **thực thi** một số case, không chặn viết case.

### 3.2 Bộ dữ liệu

Tên tạm do QA đặt; tài khoản thật điền khi Dev / DevOps cấp. Dùng tên vai trò và dữ liệu thử, không thông tin cá nhân (NR:67).

| ID | Vai | Dùng ở |
|---|---|---|
| A1 | Nhân viên A, có `support_ticket.create`, người mở | G1–G4, G6 |
| A2 | Nhân viên A, người theo dõi, **không** có create | G1 (follower), G5 (phạm vi), G6 |
| admin A | Quản trị công ty A | G1, G5 (delta), G6 |
| A4 / A5 / A6 | Nhân viên A có create, chỉ dùng cho oracle chỉ số (đếm / KPI nhỏ / KPI 500) | G5 |
| A7 | Nhân viên A có create, **chưa có ticket nào** (người xem chưa có dữ liệu) | G5 (trạng thái rỗng `customer.emptyTitle`, KPI "Chưa có") |
| ≥ 22 nhân viên A đã đồng bộ UID (không cần đăng nhập) | Danh sách follower 19 / 20 / 21 (+ người mở và dự phòng 1) cho case 21 follower | G3 |
| B1 | Nhân viên B, có create (công ty B có gói **G-U** `allowUrgent=true`) | G3 (media / UID B), G4 |
| (tuỳ chọn) công ty thứ ba hoặc đổi gói A trong môi trường cô lập | Gói **G-N** `allowUrgent=false` (D3) | G4 |
| A3 | Nhân viên A không liên quan | chỉ dùng để xác nhận list không lộ (đối chiếu S1; không lặp ma trận) |

- **Công ty:** A = không ghi đè gói (**G-no**); B = gói có `allowUrgent` (**G-U**); gói **G-N** chưa chắc có (Q-16). `plan_type` chụp lúc tạo (S5/Q-05, không kiểm ở S2).
- **Loại:** `bug` (cần `duong_dan_man_loi` + `anh_chup`), `howto`, `account`, `billing`, `feature`, `data` đang bật.
- **Chuỗi biên:** tiêu đề 0 / 1 / 2 / 3 / 4 / 190 / 191 / 192 / 254 / 255 / 256; mô tả 0 / 1 / 10.000 / 10.001 (+ biến thể HTML); `extra` 2.000 / 2.001 và 20 / 21 giá trị; `q` 100 / 101. Sinh bằng script (không gõ tay), kèm tiền tố cô lập khi đủ chỗ.
- **Tệp:** ảnh 2.097.151 / 2.097.152 / 2.097.153 byte, 2.000.000 / 2.000.001 byte; tệp khác 5.242.879 / 5.242.880 / 5.242.881; bộ tổng 15.728.639 / 15.728.640 / 15.728.641; bộ 9 / 10 / 11 tệp nhỏ; PDF cho ô ảnh; tệp đuôi không cho phép; media đã tải lên của A và của B (mã media cho API 19 / 20 / 21). Tệp sinh bằng script đúng byte; thêm bộ **ảnh / PDF thật** cho manual.
- **Ticket seed:** S-01…S-13 (A4), K-set (A5), 501 ticket (A6) — mục 1.5; dựng bằng API khách + hành động Gopany (S4 nhẹ) cho trạng thái, chỉnh ngày bằng seed / Dev (Q-15). Thêm 1 ticket có `extra` đủ ô (bug) cho G6; 1 ticket > 200 tin (ghi nhận, giao S8).

### 3.3 Cô lập trên Test dùng chung (Q-20)

- **Không xoá được ticket** (NR:44) → dữ liệu tạo ra tồn tại vĩnh viễn trên Test và hiện trong hàng chờ Gopany. Hạn chế: chỉ dùng công ty A / B thử; giữ **sổ ghi mã ticket (ledger)** mỗi run: mã, người mở, case, thời điểm.
- **Tiền tố tiêu đề riêng:** `QAS2-<yyMMdd>-<caseId>-<nội dung>`. Tổng độ dài tính cả tiền tố nên chuỗi biên dựng bằng tiền tố + ký tự đệm cho đủ chính xác (vd tiêu đề 191 = tiền tố + đệm đến 191). Tiêu đề ngắn (1–4 ký tự) **không đủ chỗ** cho tiền tố → nhận diện bằng ledger + người mở A1 + thời điểm.
- **Chỉ số:** dùng A4/A5/A6 (mục 1.5); admin A chỉ assert **delta**; không assert tổng tuyệt đối trên tập chung của công ty.
- **Đổi cấu hình** (tắt Goni, mặc định loại không chọn được, tắt đánh giá để kiểm `pendingRating = 0`): chạy ở môi trường cô lập hoặc ghi cấu hình ban đầu và khôi phục sau case (S7 / D5 của INIT-001); chưa được phép → case "Blocked (môi trường)".
- **Múi giờ:** mọi mốc theo Asia/Saigon (UTC+07:00); không dùng múi giờ máy Tester (NR:167).

### 3.4 Automation

- **REST-assured (`apiBe`) / Karate (`apiAlt`):** biên API (tiêu đề / mô tả / extra / media / follower — data-driven theo mục 1.3 a, b, d); decision table D1–D7; oracle chỉ số + KPI + phân trang / lọc / sắp xếp (1.3 e, 1.5); mã ticket duy nhất + tải song song (cần MySQL thật, Q-17); shape response khách (có `description`, `extra`, `followers`, `sla`, `canReply`… theo §13.1; không có trường nội bộ — kiểm sâu ở S1).
- **Playwright (`e2eWeb`):** form tạo (cap 191, ô bắt buộc theo loại, đổi loại → ưu tiên, chọn tệp bằng `setInputFiles` với bộ tệp sinh byte-exact, thông báo lỗi `new.errors.*`), danh sách (4 chỉ số, 2 kiểu xem, nhóm thu gọn, tìm / lọc / sắp xếp / phân trang), chi tiết; axe cho a11y. `reportEvidence: true`: trace + screenshot mỗi run.
- **Manual:** tệp thật (ảnh chụp thật > 2 MiB, tài liệu thật > 5 MiB, kéo-thả, chọn nhiều tệp qua hộp thoại hệ điều hành), cảm nhận hiển thị tiêu đề 255 ký tự, exploratory, dựng / kiểm seed ngày với Dev.
- Vòng Phase 2–3: lập kế hoạch + case; automation chỉ xác nhận ứng viên.
- **Evidence:** mỗi case ghi commit BE/FE (Q-01), user / công ty, mã ticket (ledger), request/response API (HAR hoặc log, **không** đưa token — NR:371), ảnh chụp UI; biên ghi kết quả **từng giá trị**.

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa`; entry thực tế (contract = §13 NR đã có):

1. **Q-16** đã có câu trả lời: cấp `support_ticket.create` cho A1 / admin A / A4–A7 / B1, dựng A và B (gói G-no / G-U), ≥ 22 nhân viên A đã đồng bộ UID, quyền phiên đã làm mới.
2. **Q-01** có đáp án: commit BE (!4975) / FE (!3320) đang chạy trên Test; migration + `support:install` + `workflow_rules` đã xác nhận.
3. **S1 xong phần tài khoản / quyền** (A1, A2, admin A, A3, B đúng quyền; công ty nhà không có menu khách) — S2 dựa vào đó, không lặp.
4. **Theo nhóm:** G5 (oracle chỉ số, KPI) thêm **Q-15** (cách seed `resolved_at` / `created_at`, đồng hồ thử); G1 case tải song song thêm **Q-17** (MySQL thật); G4 D6/D7/W3 và case đổi cấu hình thêm **Q-20** (cô lập / khôi phục); case "Goni tắt" cần xác nhận Goni tắt / chưa nối (Q-14, Q-20). Các case còn lại không chờ.
5. Test-DESIGN (plan / case) **không chờ** các mục trên (shift-left, đã được user xác nhận); chỉ **execute** chịu entry.

### 4.2 Exit (sign-off) — từ config inline

- **AC coverage = 100%:** AC-01 và AC-02 (vế tạo) mỗi cái ≥ 1 case; **BR-03, BR-04, BR-05, BR-06, BR-24** mỗi BR ≥ 1 case; FR-02…05 có case. AC-02 chỉ coi **đóng hẳn** khi S3 phủ vế "trả lời" (xem 5.4).
- **Mọi giá trị trong bảng biên mục 1.3 / 1.5 có kết quả riêng** (không gộp thành một PASS, NR:487); ô "(quan sát)" ghi giá trị quan sát và đẩy lên Q-29.
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: G1–G4, G5 phần đếm đúng (đang mở, cần phản hồi, tháng này, `pendingRating`, KPI). Lệch khỏi **code** mới là bug; lệch khỏi thiết kế nhưng đúng code → ghi nhận theo §15, không mở defect Critical.
- **Evidence đầy đủ** cho mọi case pass.
- **Không PASS khi chưa chạy hạ tầng thật:** case tải song song (Q-17) và seed ngày (Q-15) ghi rõ môi trường đã dùng.
- **Bổ sung theo intake (§9.9):** mọi L liên quan S2 (L1, L2, L5, L6 phần chi tiết, L11, L12) được ghi nhận riêng; không dùng kết quả TC của tác giả hay báo cáo dev làm bằng chứng đạt.
- Case `Chờ` (mục 1.7) chỉ loại **phần mong muốn** khỏi điều kiện phủ; sign-off cần các `Chờ` đó được BA trả lời hoặc user ghi nhận loại / hoãn ("oos").

## 5. Rủi ro / lane

- **Lane:** `high-risk` (kế thừa INTAKE-NR-SUPPORT-01; user Hồng xác nhận gate 31/10, shift-left). INIT-001 gợi ý `normal` cho riêng S2 (flag nhẹ `data-integrity`); plan giữ high-risk để không hạ lane giữa parent.
- **Hard gates chạm (S2, mức nhẹ):** `data-integrity` (mã duy nhất, bộ đếm có khoá, không tạo dở khi 422 — BR-03, AC-02); `multi-tenant-isolation` (follower / media cùng công ty, chỉ số theo phạm vi — kiểm tại điểm tạo / danh sách; ma trận 404/403 ở S1); `security-test` (lọc HTML, urgent trái quyền, API là chốt chặn khi web chỉ kiểm client). **Không chạm:** `cross-service-e2e` (Goni / Reverb / scheduler thuộc S6 / S8).

### 5.1 Ảnh hưởng tới test focus

- **`data-integrity` →** G1: unique + tăng dần + song song; sau 422 không để lại ticket / tin dở, mã kế tiếp hợp lệ (có / không nhảy số: quan sát); tạo trong transaction (NFR NR:166).
- **`security-test` →** G2/G4: payload độc hại trong mô tả, urgent trái quyền chỉ chặn được ở API (kiểm bằng gọi trực tiếp, không chỉ ẩn ở UI).
- **`multi-tenant-isolation` →** G3: media / UID của B bị từ chối khi A1 tạo; G5: counts / list của A4 không lẫn ticket A khác hay B.
- **Dữ liệu tích luỹ:** không xoá được ticket → mỗi lần chạy lại thêm dữ liệu; ledger + tiền tố + tài khoản oracle riêng.

### 5.2 Câu hỏi chặn / đã gắn Chờ

Xem mục 1.7. Môi trường: Q-01, Q-15, Q-16, Q-17, Q-20 (chặn thực thi, không chặn viết case).

### 5.3 Câu hỏi mới từ S2 (số chính thức Q-27, Q-28, Q-29, Q-37 theo intake)

| Mã tạm | Câu hỏi | Người chốt đề xuất | Loại chặn | Case |
|---|---|---|---|---|
| **Q-27** | BR-24 có 5 số đếm (đang mở, **ưu tiên cao**, cần phản hồi, đã xử lý tháng này, **chờ đánh giá**) + KPI = 6 chỉ số, nhưng UI §5.2 chỉ nêu 4 (Đang mở, Cần anh/chị phản hồi, Đã xử lý tháng này, Phản hồi đầu tiên). UI có hiển thị "ưu tiên cao" và "chờ đánh giá" không, hay chỉ API trả? "Ưu tiên cao" đếm trên toàn bộ ticket hay chỉ ticket đang mở (5 hay 3 theo bộ seed)? | BA + Dev FE | **MỘT PHẦN** (đếm API assert khoá `pendingRating`; "ưu tiên cao" ghi cả hai giá trị; hiển thị UI Chờ) | G5 |
| **Q-28** | Giới hạn mô tả 10.000 ký tự tính trên chuỗi HTML gửi API (gồm thẻ) hay trên chữ hiển thị? Web có chặn nhập mô tả không? | Dev BE/FE | MỘT PHẦN (đo hành vi, ghi quan sát) | G2 |
| **Q-29** | Giá trị ngoài biên NR không nêu: `perPage` 0 / 101, `page` ≤ 0 và `lastPage + 1`, `q` 101 ký tự, `status` / `sort` lạ, tiêu đề toàn khoảng trắng / trim, đuôi tệp được phép, chiều sắp xếp `priority`, UID trùng trong `followerIds` (SUP2_63 Chờ toàn phần), khoá `meta.counts` cụ thể. Owner: **BA** (chỉ giá trị ngoài biên) | BA | KHÔNG CHẶN (ghi quan sát, không đóng PASS/FAIL) | G2, G3, G5 |
| **Q-37** | Chuỗi UI NR không nêu (vd "Chưa có" ở KPI không mẫu, thông báo lỗi tiêu đề rỗng, trạng thái rỗng khi lọc không ra) và định dạng hiển thị KPI trung bình (làm tròn, đơn vị phút / giờ) | Dev FE + BA | KHÔNG CHẶN (lấy theo quan sát, không coi là chuỗi chuẩn) | G5, G2 |

### 5.4 Mâu thuẫn / thiếu phát hiện khi lập plan

1. **AC-02 gộp "tạo hoặc trả lời" (NR:302)** nhưng INIT-001 giao AC-02 cho S2, còn "trả lời" (TC-10) ở S3 → S2 chỉ phủ vế tạo; AC-02 chỉ đóng sau khi S3 phủ vế trả lời. Coverage matrix cần ghi AC-02 là "chia hai slice".
2. **BR-24 (6 chỉ số) vs §5.2 (4 chỉ số)** — và INIT-001 ghi "5 chỉ số": 5 số đếm + 1 KPI = 6. "Ưu tiên cao" không nêu phạm vi (Q-27).
3. **"Chưa có" (KPI không mẫu)** chỉ có ở TC-09, không nằm trong bảng chuỗi §11 → chuỗi UI lấy theo quan sát, không coi là chuỗi chuẩn.
4. **Nhãn MB vs MiB** (`new.fileLimits`: "Ảnh tối đa 2 MB, tài liệu tối đa 5 MB") trong khi ngưỡng code là MiB → thêm biên 2.000.000 / 2.000.001 byte để nhận biết đơn vị thực.
5. **TC-08 yêu cầu "mặc định loại không cho chọn"** — chỉ dựng được bằng đổi cấu hình (S7) trên môi trường cô lập; trên Test dùng chung bị Q-20 chặn.
6. **TC-05 "Goni tắt"** nhưng `howto` mặc định Goni bật (NR:247) → cần xác nhận Goni tắt / chưa nối (Q-14, Q-20); trên Test dùng chung không tự đổi.
7. **AC-01 "công ty khách đã được bật dùng ticket"** không có định nghĩa (intake mâu thuẫn mục 2): chỉ biết công ty nhà → `enabled=false`; Given của G1 dùng `GET support/meta` của A trả `enabled=true`, `canCreate=true` làm điều kiện, không suy cấu hình bật/tắt theo công ty.
8. **Tạo thành công trả HTTP 200** (NR:373) chứ không 201 — dễ bị coi là lỗi; assert theo tài liệu.
9. **Mô tả 10.000 ký tự đo gì** (Q-28); **tải tệp trước, tạo ticket sau** (NR:92): tạo lỗi 422 sau khi tệp đã tải → media mồ côi chưa được nêu (exploratory).
10. **Không có TC gốc cho:** tải song song cấp mã (BR-03), 2 kiểu xem Bảng / Danh sách, nhóm thu gọn, ghép nhãn trạng thái `escalated → Đang xử lý` trong lọc, `q` chỉ tìm mã / tiêu đề (không tìm mô tả, không tìm công ty), a11y — case lấy từ BR / §5.2 (intake mục 1.1).

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/NR-SUPPORT-01-S2.md` (Phase 3 — đã có, 142 case mã `SUP2`; review vòng 1 86 loop-back → vòng 2 94 PASS; nhóm A: Chờ 35 case (11 toàn phần: SUP2_33, 34, 39, 40, 63, 64, 103, 104, 107, 108, 119; 24 một phần), tính phủ 117)
- Test runs: `wiki/qa/test-runs/NR-SUPPORT-01-S2_*.md`
- Initiative: `wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md` (slice S2)
- Intake: `wiki/qa/intake/INTAKE-NR-SUPPORT-01.md` (Q-01…Q-37, L1–L16, I1–I5)
- ADR môi trường / đồng hồ: `wiki/document/adr/ADR-001_support-ticket-test-env-clock-strategy.md` (Proposed)
- Tài liệu NR: `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md`
- FEAT: **không tồn tại** (NR-SUPPORT-01 không có `FEAT-*`); không tick checklist §4.4.

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-10-31 | QA | Tạo test plan lần đầu (Phase 2) cho slice S2 của NR-SUPPORT-01: scope FR-02…05 · BR-03/04/05/06/24 · AC-01/02 · TC-05…09; 6 nhóm G1–G6 (~54 case + 3 a11y); bảng biên (tiêu đề / mô tả / extra / tệp / media / follower / phân trang), decision table BR-06 loại × gói × priority, oracle chỉ số BR-24 (seed S-01…S-13, K-set, 501 mẫu), ma trận web vs API (L1, L2, L5, L11, L12); chiến lược cô lập trên Test dùng chung (tiền tố, ledger, tài khoản oracle A4–A6); Chờ chỉ ở phần "mong muốn" (Q-07, Q-10, Q-11, Q-27); đề xuất 3 câu hỏi mới (sau đánh số chính thức Q-27/Q-28/Q-29); 10 điểm mâu thuẫn / thiếu. Không có FEAT nên bỏ verify claim và tick FEAT §4.4. |
| 2026-10-31 | QA | Sửa theo review vòng 1 (86, loop-back): `page = lastPage+1` và `page ≤ 0` thành "quan sát (Q-29)"; follower trùng A2 giữ "quan sát", SUP2_63 Chờ toàn phần; đánh số chính thức Q-27 / Q-28 / Q-29 (Q-29 owner BA), thêm Q-37 (chuỗi UI NR không nêu + định dạng KPI); số case thực tế 142 (A 128 / B 14, mã SUP2); thêm tài khoản A7 và "≥ 22 nhân viên A"; §6 cập nhật file case + review. |
| 2026-10-31 | QA | Review vòng 2 PASS 94/100: status Draft → Ready; §6 ghi review vòng 1 86 loop-back → vòng 2 94 PASS; nhóm A Chờ 35 (11 toàn phần: SUP2_33, 34, 39, 40, 63, 64, 103, 104, 107, 108, 119; 24 một phần), tính phủ 117; Q-37 owner Dev FE + BA. |
