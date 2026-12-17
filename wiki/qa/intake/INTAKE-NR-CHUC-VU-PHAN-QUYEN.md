---
featureId: NR-CHUC-VU-PHAN-QUYEN
title: Bổ sung hiển thị chức vụ khi phân quyền và phân công nhân sự (Zalo Chat)
sourceDoc: tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung hiển thị chức vụ khi phân quyền và phân công nhân sự.md (53 dòng, updatedAt 2026-12-16, Status Approved, BA Nguyễn Thị Phương Thảo, Date 10/11/2026, Priority Medium)
createdBy: QA (qa-intake-classifier)
createdAt: 2026-12-17
phase: 1 — intake & classification (CHƯA có plan / case)
status: confirmed — Hồng chốt shift-left 17/12
lane: high-risk
caseCode: CVPQ
---

# INTAKE — NR-CHUC-VU-PHAN-QUYEN (Z10)

> Phase 1. CHƯA viết plan / case. Trích nguồn bằng tiền tố `ZCV:<dòng>` = dòng trong file nguồn ở trên (53 dòng).
> Tiền tố rà chéo: `G002:` `G003:` `G034:` `CR005:` = file trong `tailieu/` (G002 - Chia sẻ tài khoản Zalo cho Staff.md; G003 - Chat.md; G034 - Phân công hội thoại hàng loạt.md; CR-005 - Staff có quyền assign được unassign (2).md). `TC-G034:` / `TC-CR005:` = `wiki/qa/test-cases/G034.md`, `CR-005.md`.
> Quy ước đã áp dụng (brief OUTLINE-1712): không có FEAT spine, không có `.project-config.yml`; bản Outline 17/12 là bản hiệu lực; Out of scope không viết case; automation chưa cấu hình, Phase 4/5 bỏ qua.

## 1. Verify AC/US (B1)

**OK, không `blocked-no-ac`.** Tài liệu có 4 AC dạng Given/When/Then đánh mã sẵn (`ZCV:44-47`, AC-01…AC-04), 1 dòng New Request NR-01 (`ZCV:33`) và §4 "Hiển thị và cập nhật chức vụ" (`ZCV:37-38`) có 2 quy tắc không có mã. Không có ảnh đính kèm cho tài liệu này (`anh/Z10-*` không tồn tại), không có Figma — cấu trúc UI phải dựa vào chữ tài liệu + spec cũ (xem Q-04).

Tài liệu chưa điền Change Log (`ZCV:51-53` để trống), mục ID ở `ZCV:5` để trống → không có version trước để so delta.

## 2. Phạm vi hiện hành

In Scope (`ZCV:21`): hiển thị **chức vụ dưới tên nhân viên** tại 3 khu vực trong Zalo Chat:
1. Popup **Phân quyền nhân sự** (tab **Liên kết tài khoản**) — danh sách đã chọn + danh sách có thể chọn.
2. Màn gán nhân sự trong từng hội thoại — danh sách chọn + khu vực người đang phụ trách.
3. Tab **Phân công hội thoại** hàng loạt — danh sách **Nhân sự** (kể cả mục có badge số hội thoại đang phụ trách).

Out of Scope (`ZCV:25-27`) — không viết case: tạo/sửa chức vụ từ Zalo Chat; hiển thị đơn vị trực thuộc / kiêm nhiệm; tìm kiếm, lọc, sắp xếp nhân sự theo chức vụ / phòng ban / trạng thái / loại nhân sự.

Nội dung gạch ngang (bản cũ): không có.

## 3. Bảng ánh xạ mã ↔ dòng nguồn

Tài liệu chỉ đánh mã NR-01 và AC-01…AC-04. Các quy tắc còn lại intake gán `BR-nn` theo thứ tự xuất hiện; planner/writer dùng đúng mã này.

| Mã | Nội dung (sát chữ nguồn) | Dòng nguồn | Ghi chú |
|---|---|---|---|
| NR-01 | Bổ sung chức vụ ngay dưới tên nhân viên tại 3 khu vực (Current: chỉ hiển thị tên) | ZCV:33 | Mã gốc BA; tách thành BR-01…BR-04 |
| BR-01 | Chức vụ hiển thị **ngay dưới tên** nhân viên (bố cục tên → chức vụ), áp dụng cho mọi khu vực trong phạm vi | ZCV:33 (vế "ngay dưới tên"), ZCV:21 | Quy tắc chung |
| BR-02 | Popup **Phân quyền nhân sự**: hiển thị chức vụ ở **cả danh sách đã chọn lẫn danh sách có thể chọn** | ZCV:33, ZCV:21, ZCV:44 | Trace AC-01 |
| BR-03 | Màn gán nhân sự trong hội thoại: hiển thị chức vụ ở **danh sách chọn** và **khu vực người đang phụ trách** | ZCV:33, ZCV:45 | Trace AC-02 |
| BR-04 | Tab **Phân công hội thoại** hàng loạt: hiển thị chức vụ trong danh sách **Nhân sự**, kể cả mục có badge số hội thoại đang phụ trách | ZCV:33, ZCV:46 | Trace AC-03 |
| BR-05 | Dùng **ID nhân viên** để xác định nhân viên và lấy **chức vụ hiện tại** của người đó trên Gopany | ZCV:37 (vế 1) | Quy tắc §4, không có mã gốc |
| BR-06 | Áp dụng cả với nhân viên **đã được phân quyền / phân công trước khi triển khai** tính năng | ZCV:37 (vế 2), ZCV:44-46 (Given) | Quy tắc §4; AC-01/02/03 có Given "từ trước" |
| BR-07 | Sau khi **lưu thành công** thay đổi chức vụ trên Gopany, chức vụ được cập nhật **real time** tại **tất cả khu vực đang hiển thị** nhân viên đó trong phạm vi yêu cầu | ZCV:38, ZCV:47 | Trace AC-04; AC-04 thêm: không cần tải lại trang / mở lại popup |
| AC-01 | Hiển thị chức vụ khi phân quyền tài khoản Zalo | ZCV:44 | Mã gốc BA |
| AC-02 | Hiển thị chức vụ khi gán nhân sự trong hội thoại | ZCV:45 | Mã gốc BA |
| AC-03 | Hiển thị chức vụ khi phân công hàng loạt | ZCV:46 | Mã gốc BA |
| AC-04 | Cập nhật chức vụ real time (3 khu vực đang mở cùng lúc) | ZCV:47 | Mã gốc BA |
| OOS-1…3 | Không tạo/sửa chức vụ từ Zalo Chat · không hiển thị đơn vị / kiêm nhiệm · không tìm/lọc/sắp xếp theo chức vụ… | ZCV:25-27 | Không viết case |

Tổng: **7 BR** (gán), **4 AC** (mã gốc), 1 NR (mã gốc). Quy tắc có trong BR/§4 mà không có AC riêng (BR-01, BR-05, BR-06) → **nhóm A**, Expected khẳng định đúng chữ tài liệu, Trace ghi BR.

## 4. Chấm risk (B2/B3) — RISK_LANES § Lanes — QA

| Flag / Gate | Kết luận | Lý do (kèm dòng) |
|---|---|---|
| `cross-service-e2e` | **CÓ — hard gate** | Chức vụ nằm ở Gopany (module Nhân sự), Zalo Chat lấy theo ID nhân viên (`ZCV:37`); AC-04 yêu cầu đổi chức vụ ở Gopany rồi thấy ngay ở Zalo Chat (`ZCV:38`, `ZCV:47`). Contract hai bên phải verify E2E (đổi ở HRM → hiển thị ở 3 khu vực Zalo Chat). |
| `regression-scope` | CÓ | Chạm 3 màn đã ship: popup phân quyền (G002:51-58, :203-212), panel Assign trong hội thoại (G003:191-197), tab Phân công hàng loạt (G034:226-256). Cần regression chọn/tick/lưu/tìm theo tên không vỡ khi thêm dòng chức vụ. |
| `flaky-risk` | CÓ | Real time (BR-07) phụ thuộc async/socket/thời điểm; 3 màn đang mở cùng lúc, thứ tự sự kiện. |
| `data-integrity` | Không | Chỉ hiển thị, không ghi dữ liệu; chức vụ đổi ở Gopany (ngoài phạm vi Zalo Chat, `ZCV:25`). |
| `security-test` | Không (theo dõi Q-11) | Không đổi quyền / auth / tenant rule. Nhưng chức vụ là thông tin HR hiện cho cả nhân sự không có quyền module Nhân sự — tài liệu không nói giới hạn. Nếu BA trả lời có giới hạn theo quyền → bật flag, nâng hard gate. |
| `multi-tenant-isolation` | Không | Tài liệu không nêu cô lập workspace; tra theo ID nhân viên trong workspace. Case nhóm B nhẹ: không hiện chức vụ của người ngoài workspace (xem Q-11 / GA-09). |
| `no-ac-source` | Không | Xem §1. |

Đếm flag (ngoài no-ac-source): **3** (cross-service-e2e, regression-scope, flaky-risk); hard gate: **1** (`cross-service-e2e`).

**Lane: high-risk** (theo luật "có ≥ 1 hard gate"). Lưu ý để Hồng cân nhắc: theo số flag thì feature này chỉ ở **normal** (2–3 flag) và bản thân nó thuần hiển thị; high-risk đến từ duy nhất hard gate `cross-service-e2e`. Đề xuất khi xác nhận scope: giữ độ sâu Happy/Edge/Error đủ AC + **E2E HRM→Zalo Chat cho AC-04** + regression 3 màn + exploratory cho real time; a11y ở mức kiểm tra thứ tự đọc/độ tương phản dòng chức vụ (không làm bộ a11y đầy đủ); không dựng automation vì chưa cấu hình.

## 5. Test depth và test types (B4/B5)

**Test depth:** Normal (Happy / Edge / Error phủ đủ AC-01…AC-04) **+ exploratory + a11y (mức nhẹ) + regression**; automation regression **bỏ qua** (chưa cấu hình, brief §1). Confirm scope với Hồng trước Phase 2 (parent dừng ở gate).

| Test type | Bật? | Lý do |
|---|---|---|
| acceptance | Có | Luôn có (AC-01…AC-04) |
| system | Có | Stateful: đã chọn ↔ có thể chọn, đang phụ trách ↔ chưa gán, đổi chức vụ giữa chừng |
| e2e | Có | `cross-service-e2e`: đổi chức vụ trên Gopany → thấy ở 3 khu vực Zalo Chat (AC-04) |
| regression | Có | `regression-scope` + high-risk: G002 popup, G003 panel Assign, G034 tab |
| exploratory | Có | high-risk + `flaky-risk`: đổi chức vụ khi popup đang dở thao tác, nhiều phiên, đổi liên tiếp |
| a11y | Có (nhẹ) | Có UI, high-risk: dòng chức vụ dưới tên (độ tương phản, cắt chữ, đọc bằng screen reader theo thứ tự tên → chức vụ) |
| perf-smoke | Có (nhẹ) | `flaky-risk` do async: độ trễ real time; danh sách nhân sự dài (ví dụ 200+ người) không lag khi thêm dòng chức vụ |

Không đề xuất unit/integration/contract (white-box, thuộc Dev).

## 6. Skills gợi ý (B6)

`qa-test-design` · `qa-test-types` · `qa-e2e-playwright` (E2E HRM→Zalo Chat; a11y/visual — chỉ để thiết kế bước, chưa cấu hình automation) · `qa-api-test` (chỉ khi cần kiểm response ID→chức vụ, tuỳ Hồng) · `qa-test-data` (bộ nhân viên: có/không chức vụ, chức vụ dài, trùng tên khác ID, nhân viên phân quyền/phân công từ trước) · `qa-defect` · `qa-exit-criteria`. Không nạp `qa-testcase-mobile`.

## 7. Câu hỏi cho BA (Q-01…Q-12)

Quy ước: **Chặn (cục bộ)** = không suy ra Expected từ tài liệu, case liên quan viết đủ bước nhưng Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". **Không chặn** = đã có giả định GA, case viết theo GA. **Không có Q nào chặn toàn cục** → không đánh Chờ hàng loạt.

| Q | Câu hỏi | Căn cứ | Mức | GA liên quan |
|---|---|---|---|---|
| Q-01 | Nhân viên **chưa có chức vụ / chức vụ trống** thì dòng dưới tên hiển thị gì (ẩn dòng, hiện "—", hiện "Chưa có chức vụ")? Chiều cao hàng có đổi không? Cũng áp dụng khi chức vụ vừa bị **xoá/gỡ** ở Gopany lúc đang mở màn. | ZCV:33, ZCV:44-47 chỉ nói "chức vụ hiện tại", không nói trường hợp trống | **Chặn (cục bộ)** | — |
| Q-02 | Chức vụ **dài** (ví dụ 60-100 ký tự) hoặc khung hẹp: xuống dòng, cắt "…", hay tooltip? Giới hạn độ dài? Tính cả responsive (Z01) | Không có đặc tả hiển thị | Không chặn | GA-03 |
| Q-03 | Nhân viên có **nhiều chức vụ / chức vụ chính + kiêm nhiệm**: hiển thị chức vụ nào (OOS nói không hiển thị kiêm nhiệm)? | ZCV:26 | Không chặn | GA-04 |
| Q-04 | **Cấu trúc popup Phân quyền nhân sự hiện hành** là gì? Tài liệu nói "danh sách đã chọn" và "danh sách có thể chọn" (2 danh sách, ZCV:33, ZCV:44), còn G002 mô tả **1 danh sách** + checkbox + 3 tab lọc Tất cả/Đã phân quyền/Chưa phân quyền (G002:51-53, :207). Tương tự "khu vực người đang phụ trách" trong màn gán (ZCV:45) không có trong G003:194-196 (chỉ ô tìm + checkbox). Có ảnh/Figma bản hiện hành không? | Lệch mô tả giữa ZCV và G002/G003; không có ảnh | **Chặn (cục bộ)** — chỉ cho bước thao tác/vị trí; Expected "có chức vụ dưới tên" vẫn viết theo chữ AC | GA-02 |
| Q-05 | "Nhân viên **đủ điều kiện để gán**" (ZCV:45, ZCV:46) là điều kiện nào (đang hoạt động, được chia sẻ TK Zalo đó, có quyền…)? CR này có đổi điều kiện không? | ZCV:45-46 | Không chặn | GA-05 |
| Q-06 | Nhân viên đã **nghỉ việc / ngừng hoạt động / bị khoá** nhưng còn trong danh sách đã phân quyền/phân công: hiển thị chức vụ cuối, chức vụ trống, hay ẩn? (OOS nói không lọc theo trạng thái nhân sự, ZCV:27) | ZCV:27, ZCV:37 | Không chặn | GA-06 |
| Q-07 | "**Real time**": ngưỡng chấp nhận (vài giây?) và phạm vi: chỉ phiên của chính người đổi, hay **mọi phiên của mọi người** đang mở màn trong workspace? Mất kết nối socket rồi nối lại thì có đồng bộ lại? | ZCV:38, ZCV:47; G034:187 (BR13 realtime phân công, "không cần tải lại") | Không chặn | GA-07 |
| Q-08 | Khi real time đến lúc popup/màn gán/tab hàng loạt đang có **thao tác chưa lưu** (đã tick/bỏ tick, đang gõ ô tìm, đã chọn hội thoại): chỉ đổi chữ chức vụ, hay có reset lựa chọn / mất focus? | ZCV:47 ("ngay trên màn đang mở") | Không chặn | GA-08 |
| Q-09 | Tab hàng loạt: (a) **badge số hội thoại đang phụ trách** (ZCV:46) có phải chính là nhãn "có ở n/N" / "có ở cả N" của G034 (G034:236-237, :254) không, hay thành phần mới? (b) Cột trái "người đang phụ trách" dưới mỗi hội thoại (G034:253) có hiện chức vụ không — AC-03 chỉ nói danh sách **Nhân sự** | ZCV:46 vs G034:254 | Không chặn | GA-10 |
| Q-10 | **Lỗi lấy chức vụ** (service Gopany chậm/lỗi/timeout): hiển thị gì, tên + thao tác chọn/lưu còn dùng được không, có thông báo lỗi không? | ZCV:37 (lấy theo ID từ Gopany) | **Chặn (cục bộ)** — Expected lỗi | GA-11 |
| Q-11 | Chức vụ là thông tin HR: nhân sự **không có quyền** module Nhân sự vẫn thấy chức vụ của người khác ở 3 khu vực? Có giới hạn theo quyền / phòng ban không? (nếu có → bật flag `security-test`) | ZCV:37; tài liệu không nói | Không chặn | GA-09 |
| Q-12 | Trên Gopany, **đổi chức vụ ở màn nào, ai có quyền** (HCNS? Admin?) để dựng E2E AC-04; có đổi chức vụ hàng loạt (import) không và có tính "lưu thành công" cho real time không? | ZCV:38, ZCV:47 | Không chặn (Hồng/Dev trả lời đường đi, không cần BA) | GA-07 |

Tổng: **12 Q** (3 chặn cục bộ: Q-01, Q-04, Q-10; 9 không chặn; **0 chặn toàn cục**).

## 8. Giả định đề xuất (GA)

Chỉ áp dụng cho phần Q không chặn; case dựa GA ghi `GA-nn` ở cột Trace sau BR/AC.

| GA | Giả định | Phụ thuộc | Nhóm case |
|---|---|---|---|
| GA-01 | Dòng chức vụ là text một dòng nằm **ngay dưới tên** (tên ở trên, chức vụ nhỏ/màu nhạt hơn), không thay tên; tên nhân viên vẫn hiển thị như trước | BR-01 | A (khẳng định đúng "ngay dưới tên") |
| GA-02 | Popup Phân quyền nhân sự gồm **hai nhóm** (đã chọn / có thể chọn) theo đúng chữ AC-01; bước thao tác viết theo chữ AC, không bám 3 tab lọc của G002 cho tới khi Q-04 trả lời | Q-04 | A cho Expected chức vụ; bước ghi "theo UI hiện hành" |
| GA-03 | Chức vụ dài: cắt 1 dòng bằng "…" và không vỡ layout / không đẩy mất checkbox, badge; xem đầy đủ qua tooltip hoặc không xem được — **chỉ kiểm không vỡ layout** | Q-02 | B |
| GA-04 | Mỗi nhân viên chỉ hiển thị **một** chức vụ (chức vụ hiện tại chính trên Gopany); dữ liệu test dùng 1 chức vụ/người | Q-03, ZCV:26 | A (bám OOS) |
| GA-05 | Điều kiện "đủ điều kiện để gán" giữ nguyên như hiện hành (G003 panel Assign, G034 cột nhân sự); CR này chỉ thêm dòng chức vụ, không đổi danh sách ai xuất hiện | Q-05 | A |
| GA-06 | Nhân viên không còn hoạt động vẫn xuất hiện theo logic hiện hành; nếu xuất hiện thì hiển thị chức vụ hiện tại (không ẩn dòng) | Q-06 | B |
| GA-07 | Real time = trong **≤ 5 giây** quan sát ở **mọi phiên đang mở** trong workspace (không chỉ phiên người đổi); đổi nhiều lần liên tiếp → hiển thị giá trị cuối; tải lại trang luôn ra chức vụ hiện tại. Ngưỡng 5 giây là đề xuất QA (đo được), cần BA xác nhận | Q-07, Q-12 | B (ngưỡng) / A (không cần tải lại) |
| GA-08 | Cập nhật real time **chỉ đổi chữ chức vụ**, giữ nguyên trạng thái tick, ô tìm, hội thoại đã chọn, scroll, focus | Q-08 | B |
| GA-09 | Chức vụ hiện cho mọi người dùng mở được các màn này, không phân biệt quyền module Nhân sự; không hiện chức vụ của nhân viên ngoài workspace | Q-11 | B |
| GA-10 | Badge số hội thoại = nhãn "có ở n/N" / "có ở cả N" của G034; dòng chức vụ nằm dưới tên, **không bị badge che hay đẩy xuống**; cột trái (người đang phụ trách dưới hội thoại) **giữ nguyên như G034**, không thêm chức vụ (đúng chữ AC-03 chỉ nói danh sách Nhân sự) | Q-09 | A (đúng chữ AC-03) / B |
| GA-11 | Lỗi lấy chức vụ: tên vẫn hiển thị, dòng chức vụ trống/ẩn, thao tác chọn/lưu **không bị chặn**; không popup lỗi mới | Q-10 | B (đang Chờ Q-10 cho Expected lỗi) |

Nếu Q-01/Q-04/Q-10 vẫn chưa trả lời khi viết case: case liên quan ghi `Chờ Q-nn`, không giả định thêm.

## 9. Ảnh hưởng chéo (rà chéo theo brief §3)

Đã grep `tailieu/` (trừ `outline-2026-12-17/`) và `wiki/qa/test-cases/` (trừ danh sách cấm brief §5) với "chức vụ", "Phân quyền nhân sự", "Phân công hội thoại", "gán nhân sự", "người đang phụ trách", "real time".

**9.1. Logic cũ bị lật / lệch mô tả**

- **Không có logic cũ bị lật** — tài liệu chỉ **thêm** dòng chức vụ; không có quy tắc nào bị gạch.
- **Lệch cấu trúc UI (Q-04):** G002 mô tả popup phân quyền = 1 danh sách toàn bộ nhân sự + checkbox + tuỳ chọn "Hiển thị cuộc hội thoại chưa gắn nhân sự" + bộ lọc 3 tab (G002:51-58, :203-212), trong khi ZCV:33/ZCV:44 nói "danh sách đã chọn" + "danh sách có thể chọn". Panel Assign trong hội thoại ở G003:194-196 = ô tìm + checkbox nhân viên + Lưu, không có "khu vực người đang phụ trách" (ZCV:45). Cả hai có khả năng đã đổi UI sau bản spec trong `tailieu/` (spec chưa cập nhật, không phải thiếu file).
- **Panel Assign quyền:** CR005 (2):37 (BR15 mới) — Admin + nhân sự có quyền Quản lý tài khoản / Phân công khách hàng đều assign và unassign. G003:197 và G003:311 còn bản cũ "Admin only unassign". Chỉ ảnh hưởng điều kiện xuất hiện nút/panel, không ảnh hưởng chức vụ; case CVPQ nên dùng tài khoản Admin để tránh phụ thuộc điểm này.
- **G034 cột phải:** G034:254 nói nhãn "có ở n/N" (ô ▣) và "có ở cả N" (G034:236); tài liệu mới gọi "badge số hội thoại đang phụ trách" — có thể là cùng thành phần (Q-09).

**9.2. Phụ thuộc chéo**

| Với | Điểm chạm | Dòng |
|---|---|---|
| G002 (popup phân quyền) | Màn nền của AC-01; mở popup từ icon phân quyền tại dòng tài khoản, tab Liên kết tài khoản; quyền mở popup chỉ Admin + nhân sự có quyền | G002:49-61, :147-150, :193-216 |
| G003 UC-07 (panel Assign) | Màn nền của AC-02; icon Assign (người + dấu +) ở header conversation details | G003:191-197, :311, :682 |
| G034 (tab Phân công hàng loạt) | Màn nền của AC-03; cột phải Nhân sự, ô Tìm nhân sự, checkbox 3 trạng thái; BR13 realtime phân công | G034:226-256, :187 |
| CR-005 | Điều kiện hiển thị/hành vi assign-unassign; ảnh hưởng dữ liệu test ("người đang phụ trách") | CR005 (2):28-41 |
| Z02 NR-NGUOI-GUI-TEN-FILE, Z07 Phó nhóm | Cùng danh sách nhân sự/hiển thị tên nhân viên trên Zalo Chat; chưa thấy chồng chéo chức vụ — chỉ nhắc để planner đối chiếu khi Z07 thêm vai trò phó nhóm (vai trò nhóm ≠ chức vụ HR) | brief §2 |
| Z01 Responsive / Z04 Không gian hiển thị | Dòng chức vụ thêm chiều cao hàng ở khung hẹp/popup | Q-02 |

**9.3. Case hiện có bị ảnh hưởng (chỉ dùng để chọn vùng regression, KHÔNG sửa)**

- `TC-G034` (`wiki/qa/test-cases/G034.md`, 212 case PCHL): các case assert hiển thị người đang phụ trách và danh sách nhân sự theo tên, ví dụ `G034.md:42` (PCHL_13), các case ô "Tìm nhân sự" `G034.md:31, :109, :278`. Sau khi có dòng chức vụ, Expected "tên" vẫn đúng; cần kiểm lại các case so khớp **text của hàng nhân sự** (nếu so cả khối hàng thì sẽ lệch).
- `TC-CR005` (`wiki/qa/test-cases/CR-005.md`): panel Assign, `CR-005.md:83, :128, :149, :154`.
- **Popup Phân quyền nhân sự không có case nào** trong `wiki/qa/test-cases/` (không có file test của G002; các lần nhắc "Phân quyền nhân sự" ở `NR-THONG-TIN-TK-NHOM-CHUNG.md`, `G033.md`… chỉ là điều kiện/tiền đề). → CVPQ phải tự dựng bước mở popup, không tái dùng được.
- Không có case nào trong repo kiểm "chức vụ" (grep `wiki/` chỉ khớp `INTAKE-EPIC-WS-US1.md` và brief, nội dung EPIC-WS khác phạm vi).

**9.4. Tài liệu `tailieu/` khác nhắc "chức vụ"**

`[EPIC-WS] Hiện trạng trên hệ thống.md:81, :103, :104` — chức vụ gắn với quyền workspace (module khác). Chỉ cho biết chức vụ là thuộc tính nhân sự trên Gopany; không tạo ràng buộc cho CR này.

## 10. Ước lượng số case và chia part

| Cụm | Ước lượng case | Ghi chú |
|---|---|---|
| BR-01/02 popup Phân quyền nhân sự (đã chọn + có thể chọn, người phân quyền từ trước) | 8-10 | AC-01 |
| BR-01/03 màn gán trong hội thoại (danh sách chọn + khu vực người đang phụ trách) | 8-10 | AC-02 |
| BR-01/04 tab hàng loạt (Nhân sự, badge, 3 trạng thái ☑ ▣ ☐) | 8-10 | AC-03 |
| BR-05/06 theo ID + dữ liệu trước triển khai (trùng tên khác ID, chức vụ khác nhau) | 4-6 | |
| BR-07 real time (3 khu vực, từng khu vực, mọi phiên, đổi liên tiếp, thao tác dở) | 8-10 | AC-04 + E2E |
| Biên / lỗi (trống Q-01, dài Q-02, lỗi Q-10, nghỉ việc Q-06) | 6-8 | nhiều case Chờ Q |
| Regression chọn/lưu/tìm không vỡ + a11y/perf nhẹ | 4-6 | |
| **Tổng** | **~46-60** | Trung bình ~52 |
| **Thực tế (đồng bộ 17/12)** | **52 case = A 36 (`[CVPQ_001]`–`[CVPQ_036]`) + B 16 (`[CVPQ_037]`–`[CVPQ_052]`); `Chờ Q-nn` = 7 (A 5 + B 2)** | Planner chia 2 part (P1 28 + P2 24), gộp lại 1 file chính |

**Chia part:** nên **1 file, 1 part** (≤ 55 case, dưới trần ~55/part). Nếu planner cho Q-09/Q-02 nở thêm và vượt 55 → tách 2 part: P1 = AC-01…AC-03 (hiển thị) + BR-05/06; P2 = AC-04 (real time/E2E) + biên + regression. Quyết định cuối ở Phase 2.

## 11. Ghi chú cho Phase 2

- Dữ liệu cần: workspace có ≥ 1 tài khoản Zalo kết nối; nhân viên đã phân quyền/phân công **trước** khi bật tính năng (BR-06); ít nhất 2 nhân viên trùng tên khác ID khác chức vụ; nhân viên không chức vụ; chức vụ rất dài; ≥ 2 phiên (2 trình duyệt/2 người dùng) cho real time.
- E2E AC-04 cần 2 hệ: Gopany (Nhân sự — đổi chức vụ) và Zalo Chat; cả hai thuộc `*.gopany.test`.
- Nhóm A/B theo brief §4: BR-01, BR-05, BR-06 không có AC riêng → nhóm A. Phần ngưỡng 5 giây, độ dài, lỗi, quyền xem → nhóm B hoặc Chờ Q.
- Case bảo mật (nếu Q-11 bật): mô tả bằng lời, không viết payload.

## 12. Kết quả phân loại (YAML)

```yaml
status: confirmed — Hồng chốt shift-left 17/12   # trước đó: high-risk-pending-confirmation
featureId: "NR-CHUC-VU-PHAN-QUYEN"
lane: high-risk
flags: [cross-service-e2e, regression-scope, flaky-risk]
hardGatesTriggered: [cross-service-e2e]
testDepth: "Happy/Edge/Error đủ AC + exploratory + a11y (nhẹ) + regression; automation regression bỏ qua (chưa cấu hình); confirm scope với user"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Chức vụ lấy theo ID nhân viên từ Gopany và phải cập nhật real time sang 3 màn Zalo Chat (AC-04) nên chạm hard gate cross-service-e2e; thêm regression-scope (3 màn đã ship) và flaky-risk (real time). Theo số flag chỉ ở normal, high-risk do hard gate."
nextAction:
  - "high-risk-pending-confirmation → parent DỪNG, hỏi Hồng xác nhận scope (E2E HRM→Zalo Chat, regression 3 màn, mức a11y/perf nhẹ) trước khi qa-test-planner chạy"
```

## 13. Q bổ sung từ Phase 3 (17/12)

Phát sinh khi viết case (part P1, P2 của `/qa-orchestrator`), gán mã chính thức ở bước gộp. Chỉ thêm, không sửa §7. Case liên quan theo ID trong `wiki/qa/test-cases/NR-CHUC-VU-PHAN-QUYEN.md` (ánh xạ Q tạm ở `_parts-NR-CHUC-VU-PHAN-QUYEN/ID-MAP.md`).

| Q | Câu hỏi | Căn cứ | Mức | Case liên quan |
|---|---|---|---|---|
| Q-13 | Tab Phân công hội thoại hàng loạt khi **chưa chọn hội thoại nào** (cột Nhân sự bị khoá): danh sách Nhân sự có hiển thị chức vụ dưới tên không, hay chỉ hiện sau khi chọn hội thoại? (Q tạm Q-P1-01) | ZCV:46 ("User chọn các hội thoại"), G034:254 ("Khoá khi chưa chọn hội thoại nào") | **Chặn (cục bộ)** | [CVPQ_015] (Chờ) |
| Q-14 | Màn gán nhân sự của hội thoại **chưa gán ai**: "khu vực người đang phụ trách" ẩn hay hiện nhãn trống ("chưa gán")? (Q tạm Q-P1-02) | ZCV:45 | **Chặn (cục bộ)** | [CVPQ_010] (Chờ một phần) |
| Q-15 | AC-04 nói 3 khu vực "đang mở" cùng lúc: mở đồng thời cả 3 trong **cùng một tab trình duyệt** được không, hay phải ở **3 tab / cửa sổ riêng** (cùng tài khoản)? Case giả định 3 tab riêng. (Q tạm Q-P2-01) | ZCV:47 | Không chặn | [CVPQ_024] |

Tổng sau Phase 3: **15 Q** (5 chặn cục bộ: Q-01, Q-04, Q-10, Q-13, Q-14; 0 chặn toàn cục).

---

17/12 đồng bộ metadata sau Phase 3/8: status high-risk-pending-confirmation → confirmed (Hồng chốt shift-left 17/12); thêm số case thực tế ở §10 (52 case, Chờ 7); đối chiếu §13 với file case chính (Q-13 → [CVPQ_015], Q-14 → [CVPQ_010], Q-15 → [CVPQ_024] — khớp, không đổi). Dòng nextAction ở §12 là lịch sử của Phase 1, giữ nguyên.
