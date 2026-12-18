---
featureId: CRNR-BO-LOC-HOI-THOAI
caseCode: BLHT
title: "[Zalo Chat] Bổ sung bộ lọc hội thoại cá nhân và điều chỉnh hành vi lọc danh sách hội thoại"
sourceDoc: "tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung bộ lọc hội thoại cá nhân và điều chỉnh hành vi lọc danh sách hội thoại.md (CR-NR, ID ZC-022, Mingi - Khách hàng, 16/11/2026, Priority High, Status Approved, BA Nguyễn Thị Phương Thảo; Outline updatedAt 2026-12-14; tải 17/12/2026; đọc đủ 93 dòng, trích ZBL:<dòng>)"
uiReference: "tailieu/outline-2026-12-17/anh/Z05-bo-loc-1.png (hiện trạng: ô Tìm kiếm + icon lọc thẻ; hàng tab Tất cả/Chưa đọc/Nhóm/Người lạ + icon Nhắc hẹn, Tạo nhóm) · anh/Z05-bo-loc-2.png (bố cục mới: Tìm kiếm + Nhắc hẹn + Tạo nhóm; hàng dưới dropdown 'Tất cả ▾' + nút 'Phân loại ▾'; menu 5 mục, tick ở Tất cả)"
createdBy: QA (qa-intake-classifier)
createdAt: 2026-12-17
phase: "1 — intake & classification"
status: ok
lane: normal
---

# INTAKE — CRNR-BO-LOC-HOI-THOAI (BLHT) Bộ lọc Cá nhân + giữ hội thoại đang mở khi lọc

> Phase 1 (qa-intake-classifier). Run 17/12/2026, dòng Z05 trong `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`.
> **Quy ước trích dẫn:** `ZBL:<dòng>` = dòng trong file CR-NR nguồn. `G020:` = `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md`. `G003:` = `tailieu/G003 - Chat.md`. `G004:` = `tailieu/G004 - Quản lý thẻ.md`. `TD0929:` = `tailieu/thay-doi-28-29-09.html` (bản tin thay đổi 28–29/09, KHÔNG phải spec; chỉ làm căn cứ hiểu hành vi đang chạy). `G017:` = `tailieu/G017 - Tìm kiếm hợp nhất (2).md`. `G019:` = `tailieu/G019 - Update Nhắc hẹn (1).md`.
> **Config inline (theo brief §1):** không có FEAT spine / `.project-config.yml`; disciplines = [qa] black-box, web desktop (Zalo Chat, `*.gopany.test`), automation chưa cấu hình → chỉ design; không tick FEAT §4.4.

## 1. Nguồn và AC-source (B1)

- **AC-source = CR-NR**: có mã đầy đủ **CR-01, NR-01, CR-02** (§4, ZBL:46-48), **BR-01…BR-09** (§5, ZBL:54-62), **AC-01…AC-21** dạng Given/When/Then (§6, ZBL:68-88). Bổ trợ bởi §1-§3 (ZBL:13-40) và 2 ảnh UI. **Không `blocked-no-ac`.**
- Tài liệu **tự đánh mã** → intake giữ nguyên mã gốc, chỉ **gán thêm** `BR-10…BR-12` cho 3 quy tắc không nằm trong bảng BR (xem §2.2). Planner / writer dùng đúng các mã này.
- Status **Approved**; Change Log (§7, ZBL:90-93) **trống** (chưa có version). Đây là bản hiệu lực (Outline updatedAt 14/12/2026).
- **Phạm vi:** khu vực danh sách hội thoại trên Zalo Chat **web desktop** (ZBL:29).
- **Ngoài phạm vi (ZBL:38-40):** chọn đồng thời nhiều mục trong dropdown lọc nhanh · cơ chế tìm kiếm theo bộ lọc danh sách · bổ sung quyền truy cập hội thoại. Không viết case xác nhận chức năng ngoài phạm vi, chỉ viết case phủ định "không cho chọn nhiều mục" (ZBL:55 BR-02 "mỗi lần chỉ áp dụng một mục").
- **Giữ nguyên (ZBL:34), chỉ cần regression, không rà sâu:** nghiệp vụ Nhắc hẹn và Tạo nhóm; điều kiện lọc của Tất cả / Chưa đọc / Nhóm / Người lạ / tài khoản Zalo / thẻ; thời điểm cập nhật danh sách Chưa đọc; logic tìm kiếm; quyền truy cập hội thoại.

| Spec liên quan | Có trong `tailieu/`? | Dùng để |
|---|---|---|
| G020 | Có (Draft v1.0, 07/08/2026) | Popup Phân loại (tài khoản + thẻ, multi-select thẻ OR, Xóa lọc), AND giữa các lớp lọc, E03 empty state, E04 tài khoản DELETED, folder thẻ hàng 2 |
| G003 | Có | Danh sách hội thoại 20/lần, infinite scroll (G003:66-67), placeholder khung giữa (G003:64), tab Chưa đọc cập nhật sau khi chuyển tab (G003:407) |
| TD0929 | Có | Hành vi đang chạy của tab Người lạ (TD0929:98-108) |
| G004 | Có | Thẻ là dữ liệu dùng chung; entry cũ "Phân loại → Quản lý thẻ" đã bị G020 BR13 bỏ |
| G017, G019 | Có | Tìm kiếm mở hội thoại (BR-09) · Nhắc hẹn click mở hội thoại (BR-11) |

## 2. Trục truy vết

### 2.1 Bảng ánh xạ mã ↔ dòng nguồn

**Request (§4):**

| Mã | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| CR-01 | Gom lọc nhanh thành dropdown + bố cục đầu danh sách | Dropdown 5 mục theo thứ tự Tất cả · Chưa đọc · Cá nhân · Nhóm · Người lạ; chỉ chọn một, mặc định Tất cả; click mở menu, click mục = áp dụng + đóng menu; menu đánh dấu mục đang chọn; chọn lại Tất cả = bỏ lọc nhanh. Nhắc hẹn rồi Tạo nhóm (trái → phải) ở bên phải ô Tìm kiếm. Icon lọc thẻ → nút **Phân loại ▾** bên phải dropdown, hàng dưới ô Tìm kiếm; click mở popup lọc hiện tại | ZBL:46 (+ :21, :32, ảnh 2) |
| NR-01 | Bộ lọc Cá nhân | Hội thoại 1:1 giữa tài khoản Zalo liên kết và một người dùng Zalo khác, trong phạm vi quyền xem; gồm đã đọc / chưa đọc / bạn bè / người chưa kết bạn; không nhóm, không My Documents; đồng thời khớp tài khoản + thẻ; chọn lại Tất cả = cả cá nhân và nhóm khớp điều kiện | ZBL:47 |
| CR-02 | Lọc chỉ cập nhật danh sách bên trái | Đang mở hội thoại: giữ đúng hội thoại, nội dung soạn, tệp đính kèm, vị trí đọc (kể cả khi bị loại khỏi kết quả). Chưa chọn: giữ "Chưa có đoạn hội thoại nào được chọn". Kết quả rỗng: chỉ rỗng ở danh sách trái, khung chat giữ nguyên. Không tự mở / không tự chuyển hội thoại, kể cả còn một kết quả. Click dòng = mở đúng hội thoại theo luồng hiện tại. Áp dụng cho: chọn mục dropdown, đổi tài khoản, chọn thẻ, bỏ thẻ, xóa lọc | ZBL:48 |

**Business Rules (§5):**

| Mã | Hạng mục | Dòng |
|---|---|---|
| BR-01 | Phạm vi Cá nhân | ZBL:54 |
| BR-02 | Chọn bộ lọc nhanh (một mục / lần; Người lạ ⊂ Cá nhân khi đáp ứng điều kiện hiện tại của Người lạ) | ZBL:55 |
| BR-03 | Kết hợp với Phân loại (AND mục lọc nhanh + tài khoản + thẻ; đổi mục giữ tài khoản/thẻ; Tất cả bỏ điều kiện nhanh, giữ Phân loại; Xóa lọc theo logic hiện tại) | ZBL:56 |
| BR-04 | Ghim, sắp xếp, tải thêm | ZBL:57 |
| BR-05 | Tin nhắn mới khi đang chọn Cá nhân | ZBL:58 |
| BR-06 | Đổi điều kiện lọc và trạng thái danh sách (về đầu; chỉ kết quả của điều kiện mới nhất; chữ rỗng "Không có hội thoại cá nhân phù hợp.") | ZBL:59 |
| BR-07 | Giữ hội thoại đang mở khi lọc (gồm "thao tác lọc không đánh dấu đã đọc") | ZBL:60 |
| BR-08 | Cập nhật dữ liệu và quyền truy cập | ZBL:61 |
| BR-09 | Tìm kiếm độc lập với lọc | ZBL:62 |
| **BR-10** (intake gán) | Bố cục khu vực đầu danh sách + hành vi dropdown/nút Phân loại (từ CR-01; không có dòng BR riêng) | ZBL:46, ZBL:21, ZBL:32, ảnh Z05-bo-loc-2 |
| **BR-11** (intake gán) | Nhắc hẹn / Tạo nhóm giữ nguyên nghiệp vụ; hội thoại mở từ Nhắc hẹn / Tạo nhóm nằm ngoài bộ lọc → danh sách trái tiếp tục áp dụng bộ lọc đang chọn | ZBL:34 |
| **BR-12** (intake gán) | Tải lại trang giữ các giá trị lọc đang áp dụng | ZBL:34 (+ AC-21 ZBL:88) |

**Acceptance Criteria (§6) → BR/CR:**

| AC | Kịch bản | BR/CR chính | Dòng |
|---|---|---|---|
| AC-01 | Chọn mục lọc nhanh (menu 5 mục, tick, đóng menu, đổi Cá nhân → Nhóm) | CR-01, BR-02, BR-10 | ZBL:68 |
| AC-02 | Xác định kết quả Cá nhân (bạn bè đã đọc, người lạ chưa đọc; loại nhóm, My Documents, 1:1 không quyền) | BR-01 | ZBL:69 |
| AC-03 | Kết hợp tài khoản + thẻ, quay về Tất cả | BR-03 | ZBL:70 |
| AC-04 | Ghim và tải thêm | BR-04 | ZBL:71 |
| AC-05 | Nhận tin khi đang lọc Cá nhân | BR-05 | ZBL:72 |
| AC-06 | Đang mở nhóm B rồi lọc Cá nhân (giữ soạn, tệp, vị trí đọc) | BR-07, CR-02 | ZBL:73 |
| AC-07 | Đang mở 1:1 rồi lọc Nhóm (nhóm chưa đọc giữ chưa đọc) | BR-07 | ZBL:74 |
| AC-08 | Đổi tài khoản khi đang mở hội thoại (Lan Anh → Minh Anh → Lan Anh) | BR-07, BR-03 | ZBL:75 |
| AC-09 | Chọn thẻ / bỏ thẻ / Xóa lọc khi đang mở hội thoại | BR-07, BR-03 | ZBL:76 |
| AC-10 | Cá nhân rỗng khi đang mở chat | BR-06, BR-07 | ZBL:77 |
| AC-11 | Chưa chọn hội thoại, nhiều kết quả | BR-07 | ZBL:78 |
| AC-12 | Chưa chọn hội thoại, một kết quả | BR-07 | ZBL:79 |
| AC-13 | Chưa chọn hội thoại, không kết quả | BR-06, BR-07 | ZBL:80 |
| AC-14 | Lọc bằng Phân loại khi chưa chọn hội thoại (4 bước) | BR-07 | ZBL:81 |
| AC-15 | Đổi lọc liên tiếp khi đang tải (Cá nhân → Nhóm; kết quả muộn không ghi đè) | BR-06 | ZBL:82 |
| AC-16 | Dữ liệu lọc thay đổi khi đang mở hội thoại (gỡ thẻ VIP) | BR-08 | ZBL:83 |
| AC-17 | Mất quyền xem hội thoại đang mở | BR-08 | ZBL:84 |
| AC-18 | Mở kết quả tìm kiếm ngoài bộ lọc | BR-09 | ZBL:85 |
| AC-19 | Hội thoại với người chưa kết bạn (Cá nhân gồm cả A, B; Người lạ chỉ B) | BR-01, BR-02 | ZBL:86 |
| AC-20 | Chủ động mở hội thoại sau khi lọc | BR-07, CR-02 | ZBL:87 |
| AC-21 | Giữ giá trị lọc khi tải lại trang | BR-12 | ZBL:88 |

**Độ phủ:** 12 BR (9 gốc + 3 gán) · 21 AC · 3 Request. Mọi BR gốc BR-01…BR-09 có ≥ 1 AC. BR-10 chỉ có AC-01 phủ một phần; BR-11 **không có AC**; BR-12 có AC-21.

### 2.2 Quy tắc có trong tài liệu nhưng không có AC riêng (case nhóm A, Trace ghi BR)

Theo quy ước Hồng chốt (brief §4): vế BR không có AC → nhóm A, Expected khẳng định đúng chữ tài liệu.

- **Bố cục** (BR-10): Nhắc hẹn rồi Tạo nhóm bên phải ô Tìm kiếm, thứ tự trái → phải; dropdown ở hàng dưới ô Tìm kiếm; nút Phân loại kèm mũi tên bên phải dropdown; không còn hàng tab cũ; không còn icon lọc thẻ cạnh ô Tìm kiếm (ZBL:46, ảnh 2).
- **Hành vi dropdown** (BR-10): mặc định Tất cả; click mở menu; click mục áp dụng + đóng menu; menu đánh dấu mục đang chọn; click Phân loại mở popup lọc hiện tại (ZBL:46).
- **Chọn lại Tất cả bỏ điều kiện lọc nhanh** (ZBL:46, BR-03) — AC-03[2] chỉ phủ phần tài khoản + thẻ.
- **Tất cả / Chưa đọc / Nhóm / Người lạ giữ điều kiện lọc hiện tại** (BR-02, ZBL:34): chỉ AC-01, AC-19 đụng tới → cần case regression riêng cho Chưa đọc, Nhóm, Người lạ (GA-01).
- **Thời điểm cập nhật danh sách Chưa đọc giữ theo logic hiện tại** (BR-08, ZBL:34, ZBL:61; G003:407).
- **Trạng thái rỗng của các mục hiện có giữ nội dung hiện tại** (BR-06, ZBL:59) — GA-03.
- **Thao tác lọc không đánh dấu hội thoại là đã đọc** (BR-07, ZBL:60): AC-07/11/12/14 chỉ phủ một phần (dòng chưa đọc trong danh sách), cần thêm case khi lọc ra/vào hội thoại đang chưa đọc.
- **Nhắc hẹn / Tạo nhóm** (BR-11, ZBL:34): không có AC.
- **Phân loại**: lọc thẻ theo G020 (multi-select OR) — CR chỉ dùng ví dụ một thẻ; kết hợp nhiều thẻ + mục nhanh là nhóm A theo BR-03 "điều kiện thẻ đang áp dụng" (xem Ảnh hưởng chéo §6).

## 3. Test-risk assessment (B2–B3)

| Flag (RISK_LANES.md § Lanes — QA) | Châm? | Lý do |
|---|---|---|
| `data-integrity` | Không | Chỉ đọc/lọc danh sách, không tính tiền / tồn / migration |
| `security-test` | **Có (flag, không phải gate)** | "Trong phạm vi hội thoại user có quyền xem" (BR-01, BR-04, AC-02, AC-17): Cá nhân và mọi mục lọc không được lộ hội thoại ngoài quyền, kể cả khi tải thêm / phân trang. Tài liệu **không đổi permission**, chỉ áp dụng quyền hiện có (ZBL:40: "Không bổ sung quyền truy cập") |
| `regression-scope` | **Có** | Sửa lại luồng chính danh sách hội thoại: bố cục đầu danh sách, thay hàng tab bằng dropdown, đổi hành vi tự mở hội thoại khi lọc; chạm tìm kiếm, Nhắc hẹn, Tạo nhóm, ghim, tải thêm, Chưa đọc |
| `cross-service-e2e` | Không | Một module Zalo Chat web, một API danh sách hội thoại |
| `multi-tenant-isolation` | Không | Không có yêu cầu tenant mới; "quyền xem" ở mức user trong cùng workspace |
| `flaky-risk` | **Có** | Race đổi lọc liên tiếp khi đang tải (AC-15, BR-06), tải thêm theo trang (AC-04), tin mới realtime (AC-05, AC-16), cập nhật dữ liệu khi đang mở (BR-08) |
| `no-ac-source` | Không | Có đủ BR/AC |

**Số flag (ngoài no-ac-source): 3** (`security-test`, `regression-scope`, `flaky-risk`).
**Hard gate QA (4): không châm.** Lý do chính: `security-test` chỉ thành hard gate khi "đổi permission / cross-tenant rule / auth flow"; CR này khẳng định giữ nguyên quyền truy cập (ZBL:34, :40). Phần rò rỉ quyền vẫn được phủ ở depth normal (AC-02, AC-17, BR-04).
**Lane = `normal`** (2–3 flag, không hard gate).

> **Điểm biên cần Hồng biết:** nếu Hồng coi "Cá nhân/tải thêm không được lộ hội thoại ngoài quyền" là đủ để châm hard gate `security-test` thì lane lên `high-risk` (thêm exploratory + a11y + automation regression + confirm scope). Intake **không nâng** vì không có thay đổi permission trong tài liệu; nếu nâng thì chỉ cần Hồng nói.
> **Không có contradiction** claim ↔ nội dung thực (không có FEAT claim).

### Test depth (B4)

**Happy / Edge / Error phủ đủ mọi AC** (lane normal). Bổ sung theo flag: một nhóm exploratory ngắn cho race AC-15 và tải thêm (flaky-risk), một nhóm a11y cho dropdown (Q-08).

### Recommended test types (B5)

- `acceptance` — luôn (21 AC + BR không AC).
- `system` — nhiều bước, stateful (lọc → mở → đổi lọc → tải lại; giữ soạn / tệp / vị trí đọc).
- `e2e` — UI flow FE ↔ BE (kết quả đúng với dữ liệu hội thoại thật, quyền, tin mới realtime).
- `regression` — `regression-scope` (Tất cả / Chưa đọc / Nhóm / Người lạ, tìm kiếm, ghim, Nhắc hẹn, Tạo nhóm).
- `exploratory` — `flaky-risk` (đổi lọc dồn dập, cuộn + lọc, tin đến lúc đang đổi lọc).
- `a11y` — có UI, dropdown menu + nút Phân loại là critical flow (điều khiển bàn phím, tick mục, focus) — một nhóm nhỏ, phụ thuộc Q-08.
- `perf-smoke` — `flaky-risk` do async: đổi lọc liên tiếp, tải thêm nhiều trang; chỉ smoke.
- Không recommend unit / integration / contract (của dev).

### Suggested skills (B6)

`qa-test-design` (boundary / decision-table / state-transition cho tổ hợp mục lọc × tài khoản × thẻ × hội thoại mở) · `qa-test-types` · `qa-e2e-playwright` (UI flow, a11y, race) · `qa-api-test` (rò rỉ quyền ở API danh sách / tải thêm) · `qa-test-data` (nhiều tài khoản Zalo, thẻ, hội thoại 1:1 / nhóm / My Documents / người lạ, nhân sự chỉ assign một phần tài khoản) · `qa-defect` · `qa-exit-criteria`. **Không nạp `qa-testcase-mobile`** (brief §5).

## 4. Câu hỏi cần BA (Q-01…)

Phân loại: **Chặn** = làm một nhóm case chưa khẳng định được → case viết đủ bước, Expected ghi `Chờ Q-nn`, Note "KHÔNG tính phủ". **Không chặn** = xử lý bằng giả định GA hoặc giữ nguyên hành vi hiện tại. Không Q nào chặn toàn cục.

| Q | Câu hỏi | Căn cứ | Chặn? | Case bị ảnh hưởng | Xử lý tạm |
|---|---|---|---|---|---|
| **Q-01** | **Hội thoại 1:1 với người chưa kết bạn mà mình chưa từng trả lời** có nằm trong **Tất cả** không? Bản tin thay đổi 28–29/09 ghi: loại này chỉ nằm ở tab Người lạ, Tất cả và Chưa đọc "chỉ còn danh sách chính" (TD0929:107). Nhưng BR-01 / AC-02 / AC-19 đưa mọi hội thoại 1:1 với người chưa kết bạn vào **Cá nhân**, và BR-02 / NR-01 / AC-03[2] nói chọn lại Tất cả là "cá nhân + nhóm đáp ứng điều kiện". Vậy khi chọn Cá nhân, danh sách có nhiều hơn Tất cả không (Cá nhân ⊄ Tất cả)? Người lạ đã trả lời / đã kết bạn chuyển về "danh sách chính" (TD0929:108) thì thuộc Cá nhân và Tất cả? | ZBL:47, :54-55, :69, :70, :86 · TD0929:98-108 | **Chặn** (nhóm: so sánh Tất cả ↔ Cá nhân với dữ liệu người lạ chưa trả lời; AC-03[2], AC-19) | ~6-8 case | GA-01: kiểm Tất cả/Cá nhân bằng dữ liệu không có người lạ chưa trả lời; phần người lạ chưa trả lời `Chờ Q-01` |
| **Q-02** | **Tài khoản OA / doanh nghiệp** (TD0929:106 "Tài khoản OA", mục con của tab Người lạ cũ): hội thoại 1:1 với OA có thuộc **Cá nhân** không (BR-01 chỉ nói "một người dùng Zalo khác")? Và dropdown **Người lạ** mới còn chia 2 mục con "Tin nhắn từ người lạ" / "Tài khoản OA" không? | ZBL:54 · TD0929:106 | **Chặn** (nhóm OA) | ~3 case | `Chờ Q-02`, không tính phủ |
| **Q-03** | **Xóa lọc** trong Phân loại ("theo logic hiện tại", ZBL:56) có reset **tài khoản Zalo** về "Tất cả tài khoản" không, và có đụng tới dropdown lọc nhanh không? G020:93 nói Xóa lọc "bỏ tất cả → trở về mặc định"; G020:178 (BR04) nói Xóa lọc "bỏ toàn bộ thẻ đang chọn". AC-09[3] chỉ ghi "cập nhật theo kết quả xóa lọc hiện tại". | ZBL:56, :76, :81 · G020:89, :93, :178 | **Chặn** (nhóm nhỏ: bước Xóa lọc của AC-09[3], AC-14[4]) | ~4 case | GA-02: Xóa lọc = bỏ toàn bộ thẻ, giữ dropdown lọc nhanh; phần tài khoản `Chờ Q-03` |
| **Q-04** | **Mất quyền xem hội thoại đang mở** (AC-17, BR-08): "luồng mất quyền hiện tại" cụ thể là gì (đóng khung chat về placeholder? thông báo? giữ soạn/tệp?) — tài liệu này không mô tả, cần để viết Expected đo được. | ZBL:61, :84 | **Chặn** (AC-17) | ~2 case | `Chờ Q-04` |
| Q-05 | **Trạng thái rỗng / đang tải** của Tất cả / Chưa đọc / Nhóm / Người lạ ("áp dụng nội dung hiện tại", ZBL:59) có chữ cụ thể là gì? Có hiển thị trạng thái đang tải khi đổi lọc không (BR-06 chỉ nói "khi đã tải xong")? | ZBL:59 · G020:157 (E03 "Không có hội thoại nào") | Không chặn | ~4 case | GA-03 |
| Q-06 | **Tải lại trang** (AC-21): giá trị lọc lưu ở đâu (theo user / trình duyệt / tab / URL)? Mở 2 tab, đăng xuất rồi đăng nhập lại thì sao? Sau tải lại, hội thoại đang mở có được giữ không (AC-21 chỉ nói dropdown, Phân loại, danh sách)? | ZBL:34, :88 | Không chặn | ~3 case | GA-04 |
| Q-07 | **Spec cũ chưa cập nhật** (xin BA xác nhận): (a) hàng **folder thẻ** (G020 BR05 / BR10, UC-05) còn tồn tại không và nằm ở đâu — ảnh 2 không có hàng folder; (b) nút **Kết bạn** cạnh ô Tìm kiếm (G003:398, G007:51, CR-001:101) — ảnh 1 và 2 đều không có; (c) G003:410 còn ghi "Icons bên dưới tab: Cá nhân \| Nhóm"; (d) chữ khung giữa khi chưa chọn: G003:64 "Vui lòng chọn đoạn chat" ↔ ZBL:23 "Chưa có đoạn hội thoại nào được chọn". | ZBL:23, :46 · G020:44, :135, :183-184 · G003:64, :398, :410 | Không chặn | ~3 case (chỉ phần tài liệu mới) | Dùng chữ ZBL:23; không viết case folder / Kết bạn |
| Q-08 | **Tương tác dropdown**: Esc / click ra ngoài có đóng menu không; điều khiển bằng bàn phím (Tab, mũi tên, Enter) và focus? Icon Nhắc hẹn / Tạo nhóm có tooltip không (ZBL:46 chỉ nhắc icon lọc cũ "không có tooltip")? | ZBL:46 | Không chặn | ~6 case nhóm B | GA-05 |
| Q-09 | **Tài khoản hoặc thẻ đang lọc bị xóa liên kết / xóa** khi đang mở hội thoại: G020 E04 "tự bỏ lọc, về mặc định" — khung chat đang mở giữ nguyên theo BR-07? | G020:158 · ZBL:60 | Không chặn | ~2 case | Chỉ nhóm B, không tính phủ |
| Q-10 | **Môi trường test** (hỏi Dev): dựng được độ trễ / thứ tự phản hồi API danh sách để tái hiện AC-15 ("kết quả Cá nhân trả về sau kết quả Nhóm") không (throttle, mock, breakpoint)? Page size tải thêm là 20 (G003:66-67) đúng không? | ZBL:82 · G003:66-67 | Không chặn | ~4 case | GA-06 |

**Tổng: 10 Q — 4 chặn cục bộ (Q-01…Q-04), 6 không chặn; 0 chặn toàn cục.**

## 5. Giả định đề xuất (GA-01…GA-06)

Cần Hồng duyệt trước Phase 2–3.

| GA | Giả định | Dùng cho |
|---|---|---|
| **GA-01** | "Điều kiện lọc hiện tại" của Tất cả / Chưa đọc / Nhóm / Người lạ = hành vi đang chạy trước CR (spec G003, G020, TD0929). Case kiểm **Tất cả / Cá nhân** dùng dữ liệu **không có người lạ chưa từng trả lời**; phần người lạ chưa trả lời ghi `Chờ Q-01`. Case regression Chưa đọc / Nhóm / Người lạ khẳng định "giữ đúng như trước CR". | Q-01; BR-02; AC-03, AC-19 |
| **GA-02** | Xóa lọc = bỏ toàn bộ thẻ đang chọn (G020:178), **không** đổi dropdown lọc nhanh. Phần tài khoản Zalo sau Xóa lọc: `Chờ Q-03`. | Q-03; AC-09[3], AC-14[4] |
| **GA-03** | Chữ trạng thái rỗng của Tất cả / Chưa đọc / Nhóm / Người lạ = chữ đang chạy trên môi trường test: case ghi "đúng như trước CR" kèm chữ QA ghi lại khi chạy, không khẳng định chữ cụ thể. Chỉ "Không có hội thoại cá nhân phù hợp." (ZBL:59) là chữ chuẩn của tài liệu. | Q-05; BR-06 |
| **GA-04** | Tải lại trang = F5 trong cùng tab, cùng user, cùng trình duyệt; chỉ khẳng định các giá trị lọc (dropdown, tài khoản, thẻ, danh sách) đúng AC-21, **không** khẳng định hội thoại đang mở sau tải lại. | Q-06; BR-12 |
| **GA-05** | Case Esc / click ngoài / bàn phím / tooltip icon Nhắc hẹn–Tạo nhóm là **nhóm B** theo thông lệ menu dropdown, Note "KHÔNG tính phủ". | Q-08; BR-10 |
| **GA-06** | "Vị trí đọc" đo bằng tin đang hiển thị ở khung nhìn tại mốc đã đánh dấu (cuộn lên một đoạn trước khi lọc). "Hội thoại 1:1 user không có quyền xem" dựng bằng nhân sự chỉ được assign một phần tài khoản Zalo (G002). AC-15 chạy khi môi trường dựng được độ trễ phản hồi; nếu chưa thì đo bằng case exploratory và `Chờ Q-10`. | Q-10; AC-02, AC-06, AC-15 |

## 6. Ảnh hưởng chéo (rà chéo theo brief §3)

Rà `tailieu/` và `wiki/qa/test-cases/` (trừ danh sách cấm brief §5). **Không tìm thấy test case hiện có nào của feature khác kiểm bố cục / bộ lọc danh sách hội thoại** (grep "Phân loại", "dropdown", "hàng tab", "Cá nhân … Nhóm" trong test-cases: các khớp ở CR-001 / NR-THONG-TIN-TK-NHOM-CHUNG chỉ là từ "Phân loại" nghĩa khác hoặc nhãn "Người lạ" ở header hội thoại, không phải bộ lọc danh sách).

| # | Tài liệu / case | `file:dòng` | Ảnh hưởng |
|---|---|---|---|
| 1 | **G020** popup Phân loại + hàng 3 lớp lọc | `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md:43, :84-93, :135, :182` | G020 BR08 liệt kê "tab hàng 1 (Tất cả/Chưa đọc/Nhóm)" là một lớp AND với thẻ và tài khoản → CR thay hàng tab bằng dropdown (có thêm Cá nhân), giữ AND (BR-03). Spec G020 chưa cập nhật (Q-07). |
| 2 | **G020 BR04** chọn nhiều thẻ (OR) | `G020:178` | AC của CR chỉ dùng một thẻ; tổ hợp mục nhanh × nhiều thẻ × tài khoản (AND giữa lớp, OR giữa thẻ) cần case nhóm A theo BR-03. |
| 3 | **G020 Xóa lọc "về mặc định"** | `G020:93, :89` | Vênh nhẹ với "Xóa lọc theo logic hiện tại" của BR-03 → Q-03, GA-02. |
| 4 | **G020 folder thẻ hàng 2** | `G020:44, :129-135, :179, :183-184` | Ảnh 2 không có hàng folder; vị trí sau bố cục mới chưa nêu → Q-07a. |
| 5 | **G020 E03** empty state thẻ | `G020:157` | Chữ "Không có hội thoại nào" có thể là chữ "trạng thái rỗng hiện tại" (BR-06) → Q-05, GA-03. |
| 6 | **G020 E04** tài khoản DELETED tự bỏ lọc | `G020:158, :185` | Giao với BR-07 khi đang mở hội thoại của tài khoản đó → Q-09. |
| 7 | **TD0929** tab Người lạ | `tailieu/thay-doi-28-29-09.html:98-108, :113` | Logic cũ bị lật / chưa rõ: Người lạ chưa trả lời nằm ngoài "danh sách chính" (Tất cả, Chưa đọc) nhưng CR đưa mọi 1:1 người lạ vào Cá nhân → **Q-01, GA-01**. Mục con OA → **Q-02**. Lưu ý hội thoại chỉ được phân loại sau "Gửi Gopany" (TD0929:113) — cần dữ liệu đã phân loại khi dựng case Người lạ. |
| 8 | **TD0929** Chưa đọc giữ vị trí khi vừa đọc | `TD0929:124, :132` | Liên quan BR-07/BR-08 ("thời điểm cập nhật danh sách Chưa đọc theo logic hiện tại") và G003:407. |
| 9 | **G003** màn 3 panel, placeholder, 20/lần | `tailieu/G003 - Chat.md:64-67` | Placeholder cũ "Vui lòng chọn đoạn chat" khác chữ CR "Chưa có đoạn hội thoại nào được chọn" → Q-07d. Page size 20 → số hội thoại 1:1 cần để kích tải thêm (AC-04) → Q-10. |
| 10 | **G003** tab và icon header | `G003:398-400, :404-410` | Spec cũ liệt kê Kết kết bạn / Add Group / Filter ở header, tab Tất cả / Chưa đọc, và "Icons bên dưới tab: Cá nhân \| Nhóm" → bị CR lật (bố cục) → Q-07. |
| 11 | **G003 AF01** filter tài khoản + Chưa đọc | `G003:224-228` | Cơ sở cho regression Chưa đọc × tài khoản. |
| 12 | **G004** entry cũ "Phân loại → Quản lý thẻ phân loại" | `tailieu/G004 - Quản lý thẻ.md:37, :57, :291-292` | Bị G020 BR13 (`G020:187`) bỏ trước đó; CR chỉ nói "popup lọc hiện tại" → dùng G020, không viết case "Quản lý thẻ" trong Phân loại. |
| 13 | **G007 UC-01 / CR-001** nút Kết bạn cạnh Tìm kiếm | `tailieu/CR-001 - Quyền kết bạn của nhân sự.md:101` · `G003:398` | Ảnh mới không có nút này → Q-07b. |
| 14 | **G017** tìm kiếm hợp nhất, mở kết quả | `tailieu/G017 - Tìm kiếm hợp nhất (2).md:91, :287` | Căn cứ "luồng tìm kiếm hiện tại" của BR-09 / AC-18 (mở hội thoại + nhảy tới tin). |
| 15 | **G019** Nhắc hẹn click → mở hội thoại | `tailieu/G019 - Update Nhắc hẹn (1).md:269` | Căn cứ BR-11 (hội thoại mở từ Nhắc hẹn ngoài bộ lọc). |
| 16 | **Cùng đợt Z06** tìm nhóm chung theo tên thành viên | `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung tìm kiếm nhóm chung theo tên thành viên.md:21, :75` | Dùng chung ô Tìm kiếm danh sách hội thoại — BR-09 "tìm kiếm độc lập với lọc" cần giữ khi có kết quả nhóm chung. |
| 17 | **Cùng đợt Z04** không gian hiển thị | `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat.md:27, :82` | Chiều rộng danh sách trái "kế thừa logic hiện tại"; bố cục đầu danh sách mới phải hiển thị đủ ở mọi cỡ cho phép (không viết case responsive ở đây — thuộc Z01/Z04). |
| 18 | **Cùng đợt Z11** xem trước file | `[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại.md:234` | "Không đẩy hội thoại lên đầu danh sách" — thứ tự hiển thị liên quan BR-04/BR-05 nếu có case tin mới. |
| 19 | **Test case hiện có** | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG.md` (nhãn "Người lạ" ở header hội thoại) | Không bị ảnh hưởng (header ≠ bộ lọc danh sách). Không có case hiện có cần sửa. |

**Logic cũ bị lật:** (1) hành vi cũ khi lọc: khung chat tự chuyển sang hội thoại đầu tiên thỏa lọc / tự mở hội thoại đầu tiên (ZBL:48 cột Current) → mới: không tự mở, không tự chuyển (CR-02, BR-07); (2) bố cục cũ hàng tab + icon (ZBL:46). **Phụ thuộc cần Q:** Q-01 (Tất cả vs người lạ), Q-03 (Xóa lọc).

## 7. Ước lượng số case và chia part

Ước lượng theo trục BR/AC, mỗi case có lý do riêng (không độn):

| Nhóm | BR / AC | Ước case |
|---|---|---|
| Bố cục + dropdown + nút Phân loại (CR-01, BR-10, AC-01) + a11y nhóm B | BR-10 | 22-26 |
| Phạm vi Cá nhân (BR-01, BR-02 Người lạ ⊂ Cá nhân, AC-02, AC-19; OA / người lạ `Chờ`) | BR-01, BR-02 | 18-22 |
| Kết hợp tài khoản × thẻ × mục nhanh, quay Tất cả, Xóa lọc (BR-03, AC-03) + regression Chưa đọc / Nhóm / Người lạ | BR-03, BR-02 | 24-30 |
| Ghim, tải thêm, tin mới (BR-04, BR-05, AC-04, AC-05) | BR-04, BR-05 | 14-18 |
| Giữ hội thoại đang mở: 5 nguồn kích hoạt × đang mở nhóm / 1:1 / chưa chọn, soạn / tệp / vị trí đọc / chưa đọc / một kết quả / rỗng / click mở (AC-06…09, 11, 12, 14, 20; BR-07) | BR-07 | 38-45 |
| Đổi lọc liên tiếp, trạng thái rỗng, về đầu (BR-06, AC-10, 13, 15) | BR-06 | 12-16 |
| Cập nhật dữ liệu / quyền (BR-08, AC-16, 17) | BR-08 | 6-8 |
| Tìm kiếm độc lập (BR-09, AC-18) | BR-09 | 7-9 |
| Nhắc hẹn / Tạo nhóm mở ngoài bộ lọc (BR-11) | BR-11 | 5-7 |
| Tải lại trang (BR-12, AC-21) | BR-12 | 6-8 |
| Phủ định ngoài phạm vi (không chọn nhiều mục) | — | 1-2 |

**Tổng ước: 155-190 case (điểm giữa ~170)** gồm ~12-15 case `Chờ Q` (Q-01…Q-04) và ~12 case nhóm B.

**Chia part: CÓ — 4 part (trần ~55/part, mỗi part ~40-48 case):**

| Part | Nội dung | Ước case |
|---|---|---|
| P1 | Bố cục + dropdown + nút Phân loại + a11y; phạm vi Cá nhân (BR-10, BR-01, BR-02; AC-01, 02, 19) | ~42 |
| P2 | Kết hợp với Phân loại, ghim / tải thêm, tin mới, regression các mục hiện có (BR-03, BR-04, BR-05; AC-03, 04, 05) | ~44 |
| P3 | Giữ hội thoại đang mở khi lọc (BR-07; AC-06…09, 11, 12, 14, 20) | ~44 |
| P4 | Đổi lọc liên tiếp / rỗng, cập nhật dữ liệu + quyền, tìm kiếm, Nhắc hẹn / Tạo nhóm, tải lại trang (BR-06, 08, 09, 11, 12; AC-10, 13, 15…18, 21) | ~44 |

## 8. Kết quả phân loại (output cho parent)

```yaml
status: ok
featureId: "CRNR-BO-LOC-HOI-THOAI"
lane: normal
flags: [security-test, regression-scope, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ AC (+ nhóm exploratory ngắn cho race AC-15 và a11y dropdown)"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Chỉ lọc/hiển thị danh sách, không đổi permission nên không châm hard gate; 3 flag: security-test (không lộ hội thoại ngoài quyền), regression-scope (đổi bố cục + hành vi tự mở hội thoại), flaky-risk (race đổi lọc, tải thêm, tin realtime). Điểm biên: nếu Hồng coi rò rỉ quyền là gate security-test thì lên high-risk."
nextAction:
  - "ok → parent gọi qa-test-planner (Phase 2), dùng mã BR-01…BR-12, AC-01…AC-21, CR-01/NR-01/CR-02, GA-01…GA-06; mã case BLHT, chia 4 part"
  - "Q-01…Q-04 gửi BA (chặn cục bộ); Q-05…Q-10 không chặn"
```

## Q bổ sung từ Phase 3 (18/12)

> Phát sinh khi viết test case (4 part), gán mã chính thức ở bước gộp 18/12/2026. Số nối tiếp Q-10 (intake) và Q-11, Q-12 (TP §8) → bắt đầu từ **Q-13**. Case liên quan theo ID của **file case chính** `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md` (160 case: nhóm A `[BLHT_001]`–`[BLHT_118]`, nhóm B `[BLHT_119]`–`[BLHT_160]`; bảng ID part → ID file chính và mã tạm → mã chính thức: `wiki/qa/test-cases/_parts-CRNR-BO-LOC-HOI-THOAI/ID-MAP.md`). Mục này chỉ thêm, không sửa §1–§8. Không có GA mới. **Tổng Q sau Phase 3 = 23** (10 intake + 2 TP + Q-13…Q-23): chặn cục bộ vẫn là Q-01…Q-04; trong Q mới chỉ Q-19 chặn 1 vế của một case vốn đã Chờ Q-03; còn lại không chặn.

| Q | Mã tạm | Mức | Câu hỏi | Dòng | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-13 | P1 số 01 + P4 số 01 (trùng nghĩa, gộp) | Không chặn | Bấm / chọn lại **đúng mục đang chọn** trong dropdown có tính là "điều kiện lọc thay đổi" không — danh sách có tải lại / đưa về đầu không? BR-06 chỉ nói đưa về đầu "khi điều kiện lọc thay đổi" | ZBL:59, :46 | [BLHT_007] khẳng định menu đóng + giữ mục + giữ kết quả; [BLHT_129] nhóm B ĐO & GHI vị trí cuộn / tải lại |
| Q-14 | P1 số 02 | Không chặn | Dropdown / menu mới có hiển thị **số chưa đọc** cạnh "Chưa đọc", "Người lạ" không? Tab Người lạ cũ có số chưa đọc riêng theo tài khoản đang lọc; ảnh bố cục mới không có số | ZBL:46 · TD0929:106 · ảnh Z05-bo-loc-2 | [BLHT_128] nhóm B ĐO & GHI |
| Q-15 | P1 số 03 | Không chặn | Nút **"Phân loại ▾"** thể hiện trạng thái đang lọc thế nào (chip thẻ, số điều kiện, tên tài khoản, đổi màu)? Nút "Xóa lọc" nằm ở đâu? Spec cũ hiện chip thẻ + Xóa lọc; CR và ảnh chỉ có trạng thái mặc định | ZBL:46 · G020:89, :266 | [BLHT_127] nhóm B ĐO & GHI |
| Q-16 | P2 số 01 | Không chặn | BR-05 / AC-05 không nêu **thời gian tối đa** từ lúc có tin mới tới lúc danh sách Cá nhân cập nhật (tin cuối + vị trí). Có ngưỡng nghiệm thu không? | ZBL:58, :72 | [BLHT_051]–[BLHT_058]; nhóm B [BLHT_132], [BLHT_133]. Expected chỉ khẳng định cập nhật không cần tải lại; thời gian đo ghi Actual, không tự đặt ngưỡng |
| Q-17 | P2 số 02 | Không chặn | Hội thoại 1:1 **mới phát sinh** (người chưa kết bạn nhắn lần đầu) có xuất hiện ngay trong Cá nhân không, hay chỉ sau khi tài khoản chạy "Gửi Gopany" ("hội thoại chỉ được phân loại sau khi tài khoản chạy Gửi Gopany")? | ZBL:54, :58 · TD0929:113 | [BLHT_056] viết theo ZBL:54 + ZBL:58 (xuất hiện ngay); BA trả lời khác thì sửa Precondition / Expected bước 2 |
| Q-18 | P2 số 03 (hỏi Dev) | Không chặn | Khi có hội thoại ghim khớp lọc, dòng ghim có tính vào 20 dòng của lần tải đầu không (ranh giới các lần tải)? | ZBL:57, :71 · G003:66-67 | [BLHT_037], [BLHT_046] chỉ khẳng định ghim ở đầu, tổng số dòng, không trùng; không khẳng định ranh giới lần tải |
| Q-19 | P3 số 01 | Chặn 1 vế ([BLHT_036] bước 2) | Nút **"Xóa lọc"** có hiển thị khi Phân loại chỉ còn điều kiện tài khoản (không chọn thẻ) không? (AC-14 bước [4] làm Xóa lọc sau khi đã bỏ VIP, chỉ còn tài khoản Lan Anh) | ZBL:81, :56 · G020:89 | [BLHT_036] bước 2 `Chờ Q-19` (case vốn đã Chờ Q-03 ở bước 3, không thêm case Chờ); [BLHT_078] ghi cách chạy cho cả hai trường hợp |
| Q-20 | P3 số 02 | Không chặn | Khi hội thoại đang mở xuất hiện lại trong danh sách sau lọc, dòng của nó có được đánh dấu đang chọn (tô nền) không; khi bị loại thì có dòng nào khác bị tô chọn không? | ZBL:48, :60 | [BLHT_139] nhóm B ĐO & GHI |
| Q-21 | P3 số 03 | Không chặn | "Nội dung đang soạn" (BR-07) có bao gồm trạng thái **đang trả lời / trích dẫn** một tin không? | ZBL:60 | [BLHT_146] nhóm B ĐO & GHI |
| Q-22 | P4 số 02 | Không chặn | Khi phiên / người dùng khác đổi thẻ, gán, phân quyền, danh sách bên trái của phiên đang mở cập nhật thế nào ("theo logic hiện tại"): đẩy realtime hay chỉ khi thao tác lại / tải lại? | ZBL:61, :83 | [BLHT_100], [BLHT_104] chờ "danh sách cập nhật theo logic hiện tại" rồi mới kiểm, ghi cách cập nhật vào Actual; charter [BLHT_158] |
| Q-23 | P4 số 03 | Không chặn | Khi đang hiển thị kết quả tìm kiếm, dropdown lọc nhanh và Phân loại có thao tác được không; nếu đổi thì kết quả tìm kiếm và danh sách sau khi thoát áp dụng điều kiện nào? | ZBL:62 | [BLHT_153] nhóm B ĐO & GHI |

**Case Chờ sau Phase 3:** 13 (nhóm A 11: Q-01 ×3, Q-02 ×2, Q-03 ×4 — [BLHT_036] thêm Q-19 —, Q-04 ×2; nhóm B 2: Q-06). Ước intake ~12-15 case Chờ, ~12 case nhóm B; thực tế nhóm B 42 (a11y / tương tác GA-05, hiển thị phụ, security SEC-2/7/8/10/11/12, biên dữ liệu, perf-smoke, charter EX-1…EX-6). Tổng 160 case (ước 155-190).
