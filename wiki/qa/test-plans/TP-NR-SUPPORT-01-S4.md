---
id: TP-NR-SUPPORT-01-S4
feature: NR-SUPPORT-01-S4 (slice của NR-SUPPORT-01, không có FEAT spine — nguồn = tài liệu NR trong tailieu/)
createdBy: QA
createdAt: 2026-10-31
status: Ready          # Draft | Ready | Executing | Signed-off
lane: high-risk
---

# TP-NR-SUPPORT-01-S4: Test Plan — Phía Gopany: hàng chờ, tạo thay, nhận, giao, đổi bước/loại/ưu tiên, trả lời, ghi chú, task kỹ thuật

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md` và không có `.project-config.yml` (config inline). AC-source = tài liệu NR `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md` v1.0.0 (560 dòng; trích `NR:<dòng>`), do Codex viết từ code, **chưa nghiệm thu**.
> - Slice S4 sở hữu (theo `INIT-001`): **FR-09…15** · **BR-08, 09, 10, 17, 23** · **AC-05, 06, 08** · **TC-16, 17, 18, 19, 20, 21, 23** (TC của tác giả chỉ để đối chiếu, không chép, không dùng làm bằng chứng đạt, NR:487, NR:532).
> - Liên quan, KHÔNG sở hữu: §9.2 bảng bước (NR:232-240) · §12 ma trận quyền (NR:354-363, S1) · §13.3 API agent (NR:419-432) · §13.4 errorCode (NR:450-465) · §11 chuỗi UI (`agent.emptyTitle`, `agentDetail.customerVisibleNotice`, `agentDetail.notes.onlyGopany`, `agentDetail.setWaiting`, `errors.actionFailed`, `composer.sendFailed`) · BR-13 vế Gopany "được Huỷ, không Đóng" (NR:220; BR-13 thuộc S3, vế Gopany kiểm ở đây).
> - Phân tích nền: `wiki/qa/intake/INTAKE-NR-SUPPORT-01.md` (AC gộp §1.1, lệch L1–L16 §3, mâu thuẫn I1–I5, Q-01…Q-25 §7; danh sách câu hỏi sau Phase 3 mở rộng thành **Q-01…Q-37**, xem 5.1); `wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md` (chia slice, dữ liệu, thứ tự); `wiki/document/adr/ADR-001_support-ticket-test-env-clock-strategy.md` (Proposed; đồng hồ thử).
>
> **Cách test:** kỳ vọng = **hành vi theo code mà NR mô tả** (NR:15, NR:536), không phải bản duyệt của BA. Trục truy vết = **Business Rule** (kèm FR / AC / TC gốc). Lệch giữa code và thiết kế (L1–L16) → case dùng hành vi hiện tại làm oracle, **phần "mong muốn" ghi `Chờ Q-nn`**, KHÔNG đánh FAIL, KHÔNG mở defect Critical (intake §3.1).
>
> **Chuỗi UI, mã lỗi, endpoint, tên field:** dùng NGUYÊN VĂN §11 / §13. Chỗ NR không nêu (vd errorCode của "UID sai công ty", mã lỗi cạnh `step=new`) → assert theo HTTP status + ghi errorCode quan sát, KHÔNG bịa mã.
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa` / `status.qa`; KHÔNG tick FEAT §4.4. Khi có FEAT thì backfill `feature:`.
>
> **Quyết định của user (Hồng) sau gate high-risk (2026-10-31):** shift-left; viết plan/case ngay; **chỉ `Chờ Q-nn` ở case chạm Q chặn kỳ vọng** (Q-09, Q-12; Q-05, Q-11 không chạm S4) và phần "mong muốn" của L; KHÔNG đánh `Chờ` hàng loạt. Nhãn `Chờ Q-nn` = case viết đủ bước + dữ liệu, ô "Kết quả mong đợi" ghi theo code + tên câu hỏi; chưa đóng, **không tính phủ**.

## 1. Scope

- **FEAT:** NR-SUPPORT-01-S4 — phía Gopany (công ty nhà H, người có `support_ticket.handle`) xem hàng chờ nhiều công ty, tạo ticket thay khách, nhận / giao / đổi bước-loại-ưu tiên, trả lời khách (kèm chuyển Chờ khách), ghi chú nội bộ và nối/tạo task kỹ thuật; thao tác ghi phải nguyên tử (rollback khi Workflow từ chối) và an toàn khi hai người nhận cùng lúc.

### 1.1 In scope (QA black-box)

| Nhóm | Nội dung | BR | FR | AC | TC gốc (đối chiếu) |
|---|---|---|---|---|---|
| **N1** | Hàng chờ: 5 tab + `tabCounts` + lọc công ty/loại/`q` + sort + nhóm bước + chip SLA (**chỉ đọc chip**) + nút **Nhận** + badge | BR-23 | FR-09 | — (NR không có AC riêng, bù bằng BR) | TC-16 |
| **N2** | Tạo thay khách (web + API): `support/agent/companies`, chọn người theo UID, công ty nhà `43009`, UID sai công ty | — (BR-05, BR-06 liên quan, S2 sở hữu) | FR-10 | — | TC-21 |
| **N3** | Nhận / giao: bảng quyết định trống / đã giao mình / đã giao người khác / đóng × H1 / H2 | BR-08 | FR-11 | AC-05 | TC-17 |
| **N3b** | Nhận đồng thời (2 phiên, ghi riêng, Q-17) | BR-08 | FR-11 | AC-05 | TC-17 |
| **N4** | PATCH `step` / `assigneeId` (null) / `priority` / `type`; UID sai; `step=closed`; không chặn khi đóng | BR-09 | FR-12 | — (thiếu AC, intake §1.1) | TC-19 |
| **N5** | Trả lời Gopany: tự nhận, `first_responded_at` một lần, `setWaiting`, ô soạn ở ticket đóng, `clientId` | BR-10 | FR-13 | AC-06 | TC-18 |
| **N6** | Workflow từ chối `42201/42202` + **transaction/rollback** (PATCH nhiều thuộc tính, messages + `setWaiting`) | BR-10, BR-09 | FR-12, FR-13 | AC-08 | TC-20 |
| **N7a** | Ghi chú nội bộ (FR-14): thêm/xem, không thành tin khách, chỉ Gopany thấy | BR-16 (S1 sở hữu; ở đây happy-path Gopany) | FR-14 | — | TC-22 (S1) |
| **N7b** | Task kỹ thuật: nối có sẵn / tạo mới / nối lặp / sai phạm vi / không tự chuyển `escalated` | BR-17 | FR-15 | — (AC-11 một phần, S1) | TC-23 |
| **N8** | **State-transition** bước × tác nhân Gopany × kết quả (§9.2 + BR-13 vế Gopany) | BR-09, BR-10, BR-13 (vế Gopany) | FR-12 | AC-05, AC-08 (giao) | TC-19, TC-20 |
| **X** | Exploratory / a11y smoke | — | — | — | — |

Tổng: 5 BR sở hữu (08, 09, 10, 17, 23) · 7 FR (09–15) · 3 AC (05, 06, 08) · 7 TC gốc. Mỗi BR/FR/AC thuộc đúng một nhóm chính; N8 là lát cắt ngang (kỹ thuật state-transition) tham chiếu BR đã có nhóm chính.

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract (vd `tests/Workflow/Support/*`, `src/features/support-ticket/utils/__tests__/`, NR:532). QA không lặp lại.
- **Không lấn slice khác:**
  - **S1:** quyền/rò rỉ (8 vai trò §12, 404 vs 403, khách không thấy ghi chú/task/`internalData` → TC-22). S4 chỉ kiểm happy-path Gopany của ghi chú/task + hai ô dùng ở cổng quyền: người gọi **không có `handle`** nhận 403 (smoke 1 case ở N3, errorCode chờ Q-18).
  - **S5:** oracle SLA (hạn, đồng hồ dừng/chạy, ngưỡng ok/soon/over/met/missed, KPI). S4 chỉ **đọc chip/`state`** và kiểm tab chứa đúng ticket theo chip; không tính hạn.
  - **S6:** Goni gợi ý/trả lời (`goni-suggestion`, **Dùng gợi ý**/**Bỏ qua**). Ticket dựng cho S4 để **Goni tắt**.
  - **S8:** realtime/thông báo HRM/badge hỏi lại 60 s (S4 chỉ kiểm badge "số ticket chưa nhận" đúng khi tải lại).
  - **S7:** thiết lập Ticket (PUT `settings/*`). S4 **không sửa Thiết lập** (Test dùng chung, Q-20). Ngoại lệ có kiểm soát: N6 case Q-09 (xem 3.4).
  - **S2/S3:** tạo ticket phía khách và vòng đời khách (S4 chỉ dùng chúng để dựng dữ liệu).
- **Ngoài phạm vi sản phẩm (NR:44):** mobile, email, nhập kênh khác, báo cáo thống kê riêng; không có xoá ticket, sửa tiêu đề sau tạo, quản lý follower sau tạo, tải tiếp lịch sử.

### 1.3 Nhóm case (chiến lược thiết kế)

Ước lượng ban đầu ~63 case (INIT ghi ~50). **Thực tế sau Phase 3: 102 case** (nhóm A 82 / nhóm B 20, mã `SUP4_nnn`; file `wiki/qa/test-cases/NR-SUPPORT-01-S4.md`). Vượt ước lượng vì tách biến thể (từng cạnh bước, từng ô bảng quyết định, từng nhánh rollback) và bù case từ BR cho BR-09/17/23 không có AC riêng (intake §1.1). Bảng bên dưới giữ ước lượng thiết kế ban đầu theo nhóm.

| Nhóm | Tên | Kỹ thuật | Ước lượng | Ghi chú |
|---|---|---|---|---|
| **N1** | Hàng chờ & `tabCounts` | Phân vùng tab × bộ lọc; oracle tabCounts (1.5); biên `perPage` | 9 | web vs API khác mặc định; có 1–2 case `Chờ Q-08` (phần mong muốn) |
| **N2** | Tạo thay khách | Phân vùng công ty/người; biên UID sai công ty | 7 | `43009`; phần "tệp/follower/ưu tiên theo công ty khách" `Chờ Q-08` |
| **N3** | Nhận / giao — decision table | Bảng quyết định (1.4) | 7 | AC-05 nằm ở đây |
| **N3b** | Nhận đồng thời | Concurrency 2 phiên, lặp ≥20 vòng | 3 | cần MySQL thật (Q-17) |
| **N4** | PATCH thuộc tính | Phân vùng giá trị + biên + không ghi dở | 9 | 1 case `Chờ Q-12` (giao người không `handle`) |
| **N5** | Trả lời Gopany | Bảng quyết định bước × `setWaiting` × phụ trách | 8 | AC-06; 1 case ghi nhận ô soạn ở ticket đóng (`Chờ Q-02` phần mong muốn) |
| **N6** | Workflow từ chối & rollback | Transaction/rollback (1.6) | 6 | AC-08; 1 case `Chờ Q-09` (API thêm bước mới) |
| **N7a** | Ghi chú nội bộ | Happy/Edge/Error | 3 | |
| **N7b** | Task kỹ thuật | Phân vùng phạm vi task | 6 | cần quyền module Công việc; 43008 |
| **N8** | State-transition bước | Bảng chuyển trạng thái (1.7) data-driven | 5 | API data-driven |
| **X** | Exploratory / a11y | Charter (mục 2) | — | không thuộc đếm AC |

### 1.4 Trục N3: decision table nhận / giao (BR-08, AC-05)

Điều kiện: bước hiện tại, phụ trách hiện tại, người gọi. Hành động: `POST support/agent/tickets/{code}/claim` (và `PATCH assigneeId` cho chuyển giao).

| # | Bước | Phụ trách | Người gọi | Kỳ vọng (theo BR-08, TC-17, §13.4) | Nguồn |
|---|---|---|---|---|---|
| D1 | `new` | trống | H1 | H1 thành phụ trách + người thực hiện tác vụ; `new` → `in_progress`; đúng **1** sự kiện gán | BR-08, AC-05[1] |
| D2 | `in_progress` / `waiting_customer` / `escalated` / `resolved` | trống | H1 | H1 thành phụ trách; **bước giữ nguyên** (chỉ `new` tự sang `in_progress`) | BR-08 |
| D3 | bất kỳ không đóng | H1 | H1 (nhận lại) | Thành công, **không tạo lần gán mới** (đếm sự kiện gán không tăng), bước giữ | BR-08, TC-17 |
| D4 | bất kỳ không đóng | H1 | H2 | **43007**; phụ trách vẫn H1; không ghi dở | BR-08, AC-05[2] |
| D5 | `closed` / `canceled` | trống | H1 hoặc H2 | **43002**; không gán | §13.4, TC-17 |
| D6 | `closed` / `canceled` | H1 | H1 (nhận lại) | 43002 theo định nghĩa mã (nhận ticket đóng); thứ tự kiểm 43002 vs "nhận lại" NR không nêu → **ghi quan sát** | §13.4 |
| D7 | `in_progress` | H1 | H2 qua `PATCH assigneeId=H2` | Chuyển giao thành công ("có thể chuyển giao qua cập nhật hợp lệ"); H2 thành phụ trách | AC-05[2], TC-17 |
| D8 | bất kỳ | — | người **không có `handle`** (smoke) | 403; không đổi ticket (errorCode `Chờ Q-18`; S1 sở hữu chi tiết) | BR-01, Q-18 |

### 1.5 Trục N1: oracle `tabCounts`

BR-23 (NR:273): số tab **tính sau lọc công ty/loại/từ khoá, trước lọc tab và phân trang**. Test không phụ thuộc dữ liệu có sẵn của Test dùng chung: **cô lập tập bằng `companyId=A` + `q=<marker>`** (marker nằm trong tiêu đề ticket QA tạo). Oracle suy từ chính tập ticket QA dựng:

| Phép kiểm | Kỳ vọng |
|---|---|
| Không `tab` (API) | mặc định `open`; web mặc định tab **Của tôi** (khác nhau, ghi cả hai) |
| Đổi `tab` (mine/unassigned/due_soon/overdue/open) với cùng bộ lọc | `tabCounts` **không đổi** khi đổi tab (trước lọc tab) |
| Đổi `page` / `perPage` | `tabCounts` không đổi (trước phân trang) |
| Đổi `companyId` / `type` / `q` | `tabCounts` **đổi** theo tập đã lọc |
| Tập đang mở | **không** gồm `resolved`, `closed`, `canceled`; Σ số ticket `new/in_progress/waiting_customer/escalated` dựng = `open` |
| `status=<mã bước>` (API) | bỏ lọc tab; lấy được `resolved/closed/canceled` |
| Tên khoá | chỉ biết chắc `tabCounts.dueSoon` (camelCase) vs query `due_soon` (NR:383); các khoá khác **quan sát, không đoán** |
| `due_soon` / `overdue` | tab chứa đúng ticket có chip `soon` / `over` của đồng hồ phản hồi-đầu→xử lý (BR-23). Dựng ticket cần SLA dựng sẵn / đồng hồ thử (ADR-001, Q-15); nếu chưa có → case ghi "chưa chạy được (hạ tầng)", **không PASS** |

### 1.6 Trục N6: transaction / rollback (data-integrity, AC-08, BR-10)

"Rollback đúng" = sau khi API trả 422 (42201/42202), **đọc lại chi tiết agent + events + danh sách** thấy **đúng trạng thái trước thao tác** (0 ghi dở).

| # | Thao tác | Trạng thái trước | Rule Workflow | Kỳ vọng sau lỗi | Kiểm "không ghi dở" |
|---|---|---|---|---|---|
| P1 | `PATCH {step, priority, type, assigneeId}` cùng lúc | ticket mở | chặn `step` đích | 422 `42201` (có `errors.transition`) hoặc `42202` theo nguyên nhân; | `priority`, `type`, `assigneeId` **không đổi**; không sự kiện mới; `updatedAt` không đổi |
| P2 | `POST messages {content, setWaiting:true}` | `new`, chưa giao, `first_responded_at` null | chặn bước `waiting_customer` | 422 | **không có tin mới** (số tin không đổi, khách không thấy), `first_responded_at` null, **không tự nhận** (phụ trách vẫn trống), bước vẫn `new`, không sự kiện |
| P3 | `POST messages {content}` (không `setWaiting`) | `new`, chưa giao | chặn `new`→`in_progress` | 422 (BR-10: chuyển bị chặn thì hoàn tác thao tác trả lời) | như P2 |
| P4 | Thử lại sau khi **bỏ rule**, **cùng `clientId`** với P2 | như P2 | không | Thành công, **tin được thêm đúng 1 lần** (clientId không bị "tiêu" bởi lần rollback); nếu API trả chi tiết hiện tại mà **không có tin** → defect | QA suy từ BR-10 + BR-12 (ghi nhãn "QA mở rộng") |
| P5 | Phân biệt **42201 vs 42202** theo nguyên nhân | — | (a) rule chặn thẳng; (b) rule cần input form | (a) 42201; (b) 42202. API ticket **không nhận input transition** (NR:426, §15 #9) → (b) có thể **không dựng được qua API**: ghi "không thực thi được", không PASS | rollback như P1 |
| P6 | Web: đổi một thuộc tính trong cột phải | ticket mở | chặn bước đích | báo tại chỗ (`errors.actionFailed` + mô tả lỗi API); giá trị hiển thị quay về giá trị cũ | web gửi riêng từng cập nhật (NR:114) → nhiều thuộc tính chỉ thử qua API |

Case thêm bước mới qua API (`PUT support/settings/steps`) rồi PATCH tới bước đó: **`Chờ Q-09`** (cấu hình được phép), chạy trên môi trường cô lập (3.4).

### 1.7 Trục N8: state-transition bước × Gopany

Tác nhân vào bước đích mặc định (§9.2) quyết định Gopany **được / không được** chuyển vào bước. Nguồn lỗi "không được chuyển vào bước" = **43003** (§13.4); chuyển còn chịu quy tắc Workflow → 42201/42202 (N6).

| Bước hiện tại → | `new` | `in_progress` | `waiting_customer` | `escalated` | `resolved` | `closed` | `canceled` |
|---|---|---|---|---|---|---|---|
| **Tác nhân vào bước (§9.2)** | Hệ thống | Gopany (+ khách) | Gopany | Gopany | Gopany | Khách/Hệ thống | **Khách hoặc Gopany** |
| Gopany PATCH `step` | từ chối (suy từ §9.2; assert 422, errorCode **quan sát**, không bịa) | được | được (SLA dừng) | được (khách vẫn thấy Đang xử lý) | được (SLA dừng) | **43003** (TC-19, BR-13 "không Đóng") | **được** (BR-13 "Gopany được Huỷ") |

Điểm kiểm theo hàng nguồn (mỗi cạnh = 1 dòng data-driven, API):

| Nguồn | Cạnh Gopany được | Cạnh Gopany bị từ chối | Ghi chú |
|---|---|---|---|
| `new` | `in_progress`, `waiting_customer`, `escalated`, `resolved`, `canceled` | `closed` (43003), `new` (cùng bước → không đổi, không sự kiện, TC-19) | `new`→`in_progress` cũng đến từ claim/reply (N3/N5) |
| `in_progress` | `waiting_customer`, `escalated`, `resolved`, `canceled` | `closed` (43003), `new` | |
| `waiting_customer` | `in_progress`, `escalated`, `resolved`, `canceled` | `closed` (43003) | |
| `escalated` | `in_progress`, `waiting_customer`, `resolved`, `canceled` | `closed` (43003) | |
| `resolved` | `in_progress`, `canceled` (suy từ BR-13) — **ghi quan sát** | `closed` (43003) | NR không liệt kê rõ cạnh ra khỏi `resolved` cho Gopany |
| `closed` / `canceled` | PATCH bước khác: **theo code không có chốt cấm PATCH** (BR-09) → ghi nhận; **không** kết luận PASS/FAIL cho tới khi Dev xác nhận | — | Q-23 (MỘT PHẦN, kỳ vọng theo code), §15 #12; không `Chờ` |

Mỗi cạnh được kiểm thêm: (a) sự kiện công khai/internal đúng (chuyển giữa `in_progress`↔`escalated` cùng mã khách thấy `in_progress` là sự kiện **internal**, BR-16); (b) **chip SLA đổi `state` đúng** khi vào bước dừng (`waiting_customer`, `resolved`) / chạy (`in_progress`, `escalated`) — **chỉ đọc chip, oracle S5**.

### 1.8 Ghi nhận theo code (kỳ vọng mặc định, không phải lỗi)

Dùng làm oracle, ghi riêng trong báo cáo (không gộp PASS): web hàng chờ mặc định tab **Của tôi**, API mặc định `open` (NR:108, NR:421) · ô tìm **Tìm mã, tiêu đề, công ty** nhưng `q` không tìm công ty (L3) · web không có bộ lọc `status` (L13/Q-08) · tạo thay trên web **không có tệp/follower**, **ẩn loại cần tệp** (bug), ưu tiên theo **meta phiên H** không theo công ty vừa chọn (L4) · bước `closed` không cho người xử lý chọn (NR:114) · **ô soạn Gopany còn ở ticket đóng/huỷ rồi 43002** (L8) · PATCH / ghi chú / nối task **không bị chặn khi ticket đóng** (BR-09, §15 #12) · đổi loại **không** tự đổi ưu tiên và không kiểm lại ô bắt buộc loại mới (BR-09, Q-23) · mọi H có `handle` xử lý mọi ticket, không giới hạn theo phụ trách (BR-09, §12) · API tạo trả HTTP 200 (NR:373) · nối task không tự chuyển `escalated`.

## 2. Test types áp dụng

Intake: `testDepth` = deep (lane high-risk); S4 chạm `security-test`, `data-integrity` (rollback + tranh chấp); `flaky-risk` (nhận đồng thời); `regression-scope` nhẹ (module Công việc, Workflow rules).

| Type | Có? | Ghi chú |
|---|---|---|
| Acceptance (theo AC) | ✅ | Mỗi BR/AC sở hữu ≥ 1 case Happy + Edge + Error: **AC-05** (N3, N3b), **AC-06** (N5), **AC-08** (N6); BR-09/17/23 không có AC riêng → bù case theo BR (intake §1.1). Phần `Chờ` không tính phủ |
| System / E2E | ✅ | (1) **API stateful** (N3, N4, N5, N6, N7, N8): claim → PATCH → messages → notes → links, đọc lại chi tiết/events; (2) **E2E web Playwright**: hàng chờ tab/nhóm/nút nhanh, **Nhận**, tạo thay, ô **Chuyển sang Chờ khách phản hồi**; (3) **2 phiên H1/H2** (concurrency, N3b); (4) rollback có rule Workflow (N6, **manual có cấu hình**). `cross-service-e2e` không là gate của S4 (nằm S6/S8) |
| Regression | ✅ | R4 module Công việc (dự án **Hỗ trợ khách hàng**, `/browse/[code]`, task nối/tạo không ảnh hưởng dự án khác), R6 Workflow rules (`workflow_rules` không tự bật; chuyển bước vẫn chịu `TaskTransitionService`), R9 UID/43008 (không ảnh hưởng đồng bộ nhân viên), R1 phần badge hàng chờ. Ứng viên `wiki/qa/regression-suite/` sau nghiệm thu |
| Exploratory | ✅ | Charter: (1) hai phiên H1/H2 thao tác dồn dập trên cùng ticket (claim × reply tự nhận × PATCH giao); (2) PATCH từ ticket đóng/huỷ sang bước khác (Q-23, ghi quan sát); (3) bỏ giao (`assigneeId=null`) rồi xem tab **Chưa nhận** (ticket `in_progress` không phụ trách có vào tab không — NR không nêu); (4) đổi công ty trong hộp tạo thay khi đã chọn người; (5) `Reply` ở bước `resolved` bởi Gopany (NR không nêu rõ); (6) spam **Nhận** / bấm gửi hai lần (clientId web sinh ID mới mỗi lần, Q-24) |
| Accessibility (a11y) | ✅ (smoke) | Intake yêu cầu a11y cho hàng chờ + hộp tạo thay: axe qua Playwright; Tab/Shift+Tab, Esc đóng hộp tạo thay, focus trả về nút **Tạo ticket thay khách**, nhãn nút **Nhận**/nút nhanh, ô chọn **Chuyển sang Chờ khách phản hồi** (checkbox có label), thông báo lỗi tại chỗ đọc được. NR không có yêu cầu a11y (Q-21) → mức smoke, không bịa chuẩn |
| Perf-smoke | ☐ | NR:168 chưa có chỉ tiêu hiệu năng; không lập. Chỉ **quan sát** `perPage=100` hàng chờ trong ca biên N1 (không assert thời gian). Ca 200 tin / KPI 500 ticket thuộc S8/S5 |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env (theo config inline):** môi trường thực tế duy nhất = **Test dùng chung** (công ty nhà H id 38 thật, Q-20). Không có staging/uat riêng cho slice này. Chạy chính = Test; local chỉ nếu Dev cấp (chưa có thông tin).
- **Chưa có thông tin:** URL Test, build đang chạy (Q-01: MR !4975 / !3320 hay HEAD khác), cách cấp quyền + làm mới phiên (Q-16), tài khoản H1/H2/A/B, cách bật rule Workflow (3.4), cách tạo tải song song (Q-17) → chặn **thực thi**, không chặn viết case.
- Ghi build/commit và thời điểm chạy trong mỗi run (Q-01).

### 3.2 Bộ dữ liệu

> Tên vai do QA đặt; tài khoản thật điền khi Dev/DevOps cấp (Q-16). Dùng tên vai trò + dữ liệu thử, không thông tin liên hệ cá nhân (NR:67).

**Vai:**

| ID | Vai | Dùng để |
|---|---|---|
| H1, H2 | Người H có `support_ticket.handle` (đã đồng bộ UID) | Nhận, giao, trả lời, concurrency (2 phiên riêng, profile/trình duyệt riêng) |
| adminH | Quản trị H, **có grant `support_ticket.handle` tường minh** (không dựa quyền admin ngầm; liên Q-30) | Đối chứng quyền xử lý theo admin |
| H-X | Người H **không có `handle`** (chỉ `.settings` hoặc không quyền) | D8 smoke 403; `Chờ Q-12` giao người không `handle` |
| A1 (create), A2 (theo dõi), adminA | Người công ty khách A | Dựng ticket qua API khách; UID người mở khi tạo thay; đối chứng khách không thấy ghi chú (S1) |
| B1 | Người công ty khách B | UID **sai công ty** khi tạo thay cho A; ticket B |

**Ticket (dựng bằng API khách `POST support/tickets`, rồi API agent đưa tới bước cần):**

- **Phủ 7 bước** (`new`, `in_progress`, `waiting_customer`, `escalated`, `resolved`, `closed`, `canceled`) × **có/không phụ trách** × **4 ưu tiên** (urgent/high/medium/low — urgent cần công ty/gói cho phép hoặc tạo thay/PATCH) × **loại** (≥ `bug`, `howto`, `account`; thêm `billing/feature/data` cho tab lọc loại). `closed` dựng bằng khách đóng ticket `resolved` (H không chuyển được sang `closed`, 43003); `canceled` dựng bằng Gopany PATCH hoặc khách đóng ticket chưa kết thúc. Ticket cho `SUP4_102` dựng bằng **PATCH `assigneeId`** (không qua claim).
- **Tập nền theo marker:** mọi ticket QA có **tiêu đề chứa marker** `QA-S4-<yyyymmdd>-<chữ cái run>` và thuộc công ty **A** (hoặc B cho tập đối chứng) để **cô lập tập cho oracle `tabCounts`** (1.5) khỏi ticket người khác trên Test.
- **Task** (module Công việc, dự án công ty nhà H): task cùng H (H1 có quyền xem), task H1 **không** có quyền xem, task thuộc công ty B/ngoài H, task đã xoá, task **của chính ticket**; dự án để tạo task mới (`projectId`); tài khoản **thiếu UID đồng bộ** (43008).
- **Media:** media công ty A (cho tạo thay bug), media B (sai công ty); media dùng bởi `messages`.
- **Phiên song song:** 2 phiên API (script) + 2 browser context.

**Quy tắc dữ liệu / dọn dẹp:** không có xoá ticket → dữ liệu QA **tồn tại vĩnh viễn** trên Test; bộ đếm mã tăng, **không reset**, mã ticket đầu có thể không phải `HT-1001` (BR-03). Ghi **mã ticket đã tạo** vào test run; không dùng chung ticket giữa case chạy song song (trừ case concurrency cố ý); ticket đã đi quá một bước không "un-do" được → **dựng ticket mới cho mỗi case thay đổi trạng thái** thay vì dùng lại.

**Cô lập (`multi-tenant-isolation`, S1 sở hữu chính):** S4 chỉ kiểm biên ở tạo thay và task — (1) UID thuộc B khi tạo thay cho A → 422; media B khi tạo thay A → bị chặn (BR-05); (2) task của B / ngoài H không nối vào ticket A (BR-17); (3) tập đối chứng B không lẫn vào `tabCounts` khi lọc `companyId=A`. Không dùng lại công ty/khách thật; chỉ công ty A/B thử.

### 3.3 Dữ liệu ca thời gian

Tab **Sắp quá hạn / Quá hạn** và chip SLA phụ thuộc đồng hồ: dùng ticket dựng sẵn / đồng hồ thử theo ADR-001 (Q-15). Chưa có → ca ghi "chưa chạy được", không PASS; không dùng giờ máy Tester suy hạn (NR:167). S4 không sửa gói/giờ làm việc/SLA mặc định (đó là S7/S5).

### 3.4 Cách bật Workflow rule chặn transition (cần Dev; AC-08 / N6)

`workflow_rules` bật ở công ty nhà là điều kiện §4.3 (NR:64); **cấu hình rule cụ thể chưa có thông tin**. Cần Dev cung cấp:

1. Cách tạo rule chặn: (a) **chặn chuyển vào `waiting_customer`**; (b) **chặn `new`→`in_progress`**; (c) (nếu có) **rule yêu cầu input** để dựng `42202` (API ticket không nhận input, §15 #9 — có thể không dựng được).
2. **Phạm vi rule:** vì Test **dùng chung** và dự án hỗ trợ chỉ có một, rule chặn phải **gắn điều kiện chỉ chạm ticket QA** (vd theo loại hoặc nhãn/tiêu đề marker) hoặc chạy trong khung giờ đã báo, **khôi phục ngay sau case**; không để rule chặn ảnh hưởng ticket người khác.
3. Cách **bỏ rule** để chạy P4 (thử lại) và xác nhận cấu hình khôi phục.
4. Case `Chờ Q-09` (thêm bước mới qua `PUT support/settings/steps`) là **ngoại lệ duy nhất** chạm cấu hình dùng chung: chỉ chạy ở môi trường cô lập/được DevOps cho phép; ghi cấu hình trước, khôi phục sau (Q-20).

Chưa có cách bật rule thì N6 chỉ chạy được phần không cần rule (validation, 43003); AC-08 chưa phủ → **không sign-off**.

### 3.5 Automation

- Theo config inline: **REST-assured** (`apiBe`) / **Karate** (`apiAlt`) cho API; **Playwright** (`e2eWeb`) cho web; axe cho a11y.
- **API (giá trị cao, errorCode rõ):** claim (N3 decision table data-driven; D1–D8), PATCH (N4; N8 bảng cạnh bước), messages (N5; `setWaiting`, clientId, 43002), notes (N7a), links (N7b), companies + tạo thay (N2), `GET agent/tickets` tab/status/sort/`tabCounts` (N1). Dựng ticket bằng helper; mỗi case ticket mới; đọc lại chi tiết + events để kiểm "không ghi dở".
- **Concurrency (N3b):** script 2 thread (REST-assured parallel / Karate parallel runner / barrier) bắn `claim` cùng lúc, **≥20 vòng** với ticket mới mỗi vòng, thống kê (đúng 1 thành công, còn lại 43007, assignee duy nhất, đúng 1 sự kiện gán). Chạy trên **MySQL thật** (Q-17). UI hai browser context chỉ minh hoạ, không đảm bảo đồng thời.
- **Playwright:** hàng chờ (mặc định tab **Của tôi**, đổi 5 tab, chip, nhóm theo bước, nút **Nhận**, nút nhanh **Chuyển đội kỹ thuật**/**Đã xử lý**), hộp tạo thay, ô **Chuyển sang Chờ khách phản hồi** mặc định, báo lỗi tại chỗ khi Workflow chặn (P6).
- **Manual:** rollback có rule Workflow (cần cấu hình, 3.4), concurrency nếu chưa có script, exploratory, quan sát badge hai menu.
- `reportEvidence: true`: mọi run lưu screenshot/trace Playwright; **request/response (HAR/log)** cho API; ghi build, user, ticket code, trạng thái trước/sau (đọc lại), thời điểm, số vòng concurrency. Không đưa token vào evidence (NR:371).
- Vòng này (Phase 2–3): chỉ viết kế hoạch + case; automation xác nhận ứng viên.

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa`. Entry thực tế:

1. **Q-16:** cấp `support_ticket.create/handle/settings`; dựng công ty A/B/H, H1/H2/adminH/H-X/A1/A2/adminA/B1; quyền phiên đã làm mới; nhân viên đã đồng bộ UID.
2. **Q-01:** xác nhận bản BE/FE đang chạy khớp MR !4975 / !3320; migration quyền + workflow + `support:install` xong; dự án `custom`; **`workflow_rules` bật ở công ty nhà** (§4.3).
3. **S1 xong phần tài khoản/quyền** (INIT: S4 chờ S1): tài khoản/quyền đã chứng minh đúng; tạo ticket mẫu bằng API khách (S2 nhẹ).
4. **Theo nhóm:**
   - **N3b:** + **Q-17** (MySQL thật) + cách tạo tải song song.
   - **N6:** + cách bật/bỏ rule Workflow (3.4) + khung giờ được phép trên Test dùng chung.
   - **N7b:** + quyền module Công việc cho H1 (xem/tạo task), dự án đích, tài khoản thiếu UID cho 43008.
   - **N1 `due_soon`/`overdue`/chip:** + đồng hồ thử / dữ liệu SLA dựng sẵn (Q-15, ADR-001).
5. Case `Chờ Q-nn` thực thi sau khi có trả lời; **không chờ** để thực thi case đã rõ.

### 4.2 Exit (sign-off) — theo config inline + bổ sung từ intake

- **AC coverage = 100%:** **AC-05, AC-06, AC-08** mỗi AC ≥ 1 case Happy + Edge + Error, **không `Chờ`** (AC-05 ở N3/N3b, AC-06 ở N5, AC-08 ở N6 P1–P5). **BR-08, 09, 10, 17, 23** mỗi BR ≥ 1 case; FR-09…15 có case. Case `Chờ Q-nn` **không tính phủ**; sign-off cần mọi `Chờ` đã trả lời và thực thi, hoặc user ghi nhận "oos".
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: N3/N3b (nhận + tranh chấp), N6 (rollback), N4 (UID phụ trách, 43003), N7b (phạm vi task), N8.
- **0 ghi dở sau rollback:** sau mọi 422 (42201/42202, 43003, 43007, 43002, 11000), đọc lại chi tiết/events/danh sách trùng trạng thái trước thao tác.
- **Tranh chấp nhận:** mọi vòng concurrency đúng 1 người thắng, 0 vòng có hai phụ trách / hai sự kiện gán; kết quả ghi **riêng theo TC-17** và đã chạy trên MySQL thật (nếu chưa → không PASS).
- **Ghi nhận §15** (#8, #9, #10, #12, #1) mỗi điểm có dòng riêng trong báo cáo (đạt kỳ vọng theo code / lệch cần BA chốt), **không gộp PASS**.
- **Evidence** đầy đủ cho mọi case pass; không dùng TC của tác giả/báo cáo dev làm bằng chứng đạt (NR:532).

## 5. Rủi ro / lane

- **Lane:** `high-risk` (INIT-001 gợi ý S4; intake parent xác nhận; user đã chọn shift-left).
- **Hard gates chạm:**
  - `data-integrity` — transaction/rollback (BR-10, AC-08, NFR NR:166), tranh chấp nhận đồng thời (BR-08), PATCH không ghi dở (BR-09).
  - `security-test` — `handle` không giới hạn theo phụ trách (BR-09), giao người không `handle` (Q-12), phạm vi task nối (BR-17), người gọi không `handle` bị 403, tạo thay UID/media đúng công ty.
  - Biên `multi-tenant-isolation` (tạo thay, task) — S1 sở hữu chính; không phải gate riêng của S4.
  - `flaky-risk` — concurrency; chạy lặp, thống kê, không assert "ngay".
  - `regression-scope` nhẹ — module Công việc, Workflow rules.
- **Ảnh hưởng tới test focus:** `data-integrity` → ưu tiên N6 + N3b + "đọc lại để kiểm 0 ghi dở" ở mọi case lỗi; `security-test` → N7b phạm vi + D8 + Q-12; ca thời gian chỉ chạy được khi có đồng hồ thử.

### 5.1 Q → `Chờ` ở S4

| Q | Loại (intake) | Case `Chờ` | Giả định / ghi nhận |
|---|---|---|---|
| **Q-09** API thêm bước mới / cấu hình được phép (BR-33, TC-20) | CHẶN KỲ VỌNG | **N6** 1 case: `PUT settings/steps` thêm bước (đường vào từ mọi bước) rồi PATCH tới bước đó | Viết bước + dữ liệu; kết quả mong đợi ghi "chờ BA quy định cấu hình hỗ trợ"; chạy cô lập |
| **Q-12** Giao người **không có `handle`** (TC-17, §15 #12) | CHẶN KỲ VỌNG (nhánh nêu) | **N4** 1 case: `PATCH assigneeId=<UID H-X>`; (thu hồi quyền sau khi tham gia là S1/S8) | Code: chỉ kiểm UID thuộc H (BR-09) → ghi quan sát (200 hay lỗi), không kết luận |
| **Q-08** Tạo thay/hàng chờ (L3, L4, L13) — phần **mong muốn** | MỘT PHẦN | **N1:** tìm công ty bằng `q`; lọc `status` trên web · **N2:** tệp/follower khi tạo thay; ưu tiên theo công ty khách | Kỳ vọng hiện tại theo code (không ra / không có / theo meta H) viết và **phủ**; "có nên bổ sung" `Chờ Q-08` |
| **Q-02** Ô gửi Gopany ở closed/canceled (L8) — phần **mong muốn** | MỘT PHẦN | **N5** 1 case: ô soạn còn ở ticket đóng/huỷ, gửi bị 43002 | Kỳ vọng theo code viết và phủ; "ẩn ô hay giữ" `Chờ Q-02` (mở rộng so với danh sách Hồng nêu, vì thuộc phần "mong muốn" của L8) |

**Câu hỏi bổ sung sau Phase 3 (danh sách chính thức Q-01…Q-37):**

| Q | Loại | Case / nội dung |
|---|---|---|
| **Q-28** | MỘT PHẦN | `SUP4_52`, `SUP4_65`, `SUP4_73` (có `Chờ Q-28`) |
| **Q-29** | KHÔNG CHẶN | `SUP4_97` |
| **Q-30** | Liên quan | adminH có grant `handle` tường minh (3.2) |
| **Q-31…Q-36** | Số chính thức cho 6 điểm §5.3: Q-31 cạnh ra khỏi `resolved`; Q-32 Gopany gửi tin ở `resolved`; Q-33 nút Huỷ trên web; Q-34 tab **Chưa nhận** sau bỏ giao; Q-35 `step=new`; Q-36 claim × reply đồng thời | ghi quan sát / bổ sung theo case tương ứng |

**Chờ Q nhóm A = 8 case:** `SUP4_12`, `SUP4_21` (Q-08) · `SUP4_44` (Q-12) · `SUP4_54` (Q-02) · `SUP4_62` (Q-09) · `SUP4_52`, `SUP4_65`, `SUP4_73` (Q-28).

**Ghi nhận, KHÔNG `Chờ`:** Q-23 (PATCH/ghi chú/nối task khi ticket đóng; đổi loại không kiểm lại ô bắt buộc), Q-10 (`extra` không hiện: dùng khi đọc `extra` ở chi tiết agent), Q-18 (errorCode thiếu quyền: assert HTTP 403, errorCode quan sát), Q-24 (clientId web), Q-25 (ưu tiên tạo thay không bị giới hạn như khách).
**Không chạm S4:** Q-05, Q-11, Q-03.

### 5.2 Rủi ro riêng

- **Môi trường dùng chung:** rule Workflow chặn có thể ảnh hưởng ticket người khác (3.4); ticket QA tồn tại vĩnh viễn; tập nền `tabCounts` của người khác lẫn vào oracle nếu không dùng marker + `companyId`.
- **Tranh chấp chưa từng kiểm trên MySQL** (§15 #1, Q-17): nếu Test chạy DB khác, kết quả concurrency không đáng tin → ghi rõ DB đã dùng.
- **AC-08 phụ thuộc cấu hình rule** mà chưa ai nêu cách bật: nút thắt thực thi lớn nhất của slice.
- **AC gộp / thiếu AC:** BR-09, BR-17, BR-23 không có AC riêng → rủi ro hiểu sai phạm vi; bù case theo BR, không dựa đếm AC.
- **Hành vi "theo code" có thể là lỗ hổng nghiệp vụ** (sửa/ghi chú/nối task ở ticket đóng, đổi loại mất ô bắt buộc, giao người không quyền): ghi nhận để BA chốt, không tự coi là PASS nghiệp vụ.

### 5.3 Mâu thuẫn / mơ hồ phát hiện khi lập plan S4 (cho BA/Dev)

> **Đã chuyển thành Q-31…Q-36** (xem 5.1) cho 6 điểm: cạnh ra khỏi `resolved` (1), Gopany gửi tin ở `resolved` (2), nút Huỷ trên web (3), tab **Chưa nhận** sau bỏ giao (5), `step=new` (7), claim × reply (9). Các điểm còn lại giữ làm ghi chú.

1. **Cạnh ra khỏi `resolved` cho Gopany** không được NR liệt kê (§9.2 chỉ nói tác nhân vào bước đích; BR-13 chỉ nêu Huỷ/Đóng); không rõ Gopany được `resolved`→`in_progress` hay `canceled`. N8 ghi quan sát.
2. **Phạm vi 43002 vs BR-10:** §13.4 nêu 43002 cho "nhận hoặc gửi thêm tin" ở closed/canceled; BR-10 nói "gửi tin khi ticket chưa kết thúc". Gopany gửi tin ở `resolved` không được nói rõ (không đổi bước? bị chặn?).
3. **Cách Gopany Huỷ trên web:** BR-13 nói người xử lý "mặc định được Huỷ", §5.4 chỉ nêu hai nút nhanh **Chuyển đội kỹ thuật**/**Đã xử lý** và "đổi bước" ở cột phải; NR không nói có lựa chọn **Huỷ** ở web hay chỉ qua `options.steps`.
4. **BR-23 "mặc định không nằm trong tập đang mở":** không rõ tập đang mở theo **mã bước** cố định hay theo cấu hình (thêm bước mới qua API: bước mới có nằm trong "đang mở" không) — liên Q-09.
5. **Tab "Chưa nhận" × bỏ giao:** BR-09 cho `assigneeId=null` ở ticket đã `in_progress`; NR không nói ticket `in_progress` không phụ trách có vào tab **Chưa nhận** (định nghĩa theo "chưa có người" hay theo bước `new`) và nút **Nhận** có hiện.
6. **TC-20 / §15 #9:** API ticket không có `input`/`transitionId` → 42202 (thiếu input) khó/không dựng được qua API; NR vẫn kỳ vọng "42201/42202 theo nguyên nhân". N6 P5 có thể "không thực thi được".
7. **`step=new`:** §9.2 nói `new` do hệ thống đặt; PATCH `step=new` của Gopany không có kỳ vọng/mã lỗi trong NR (có thể 43003 theo định nghĩa mã). Assert 422 + quan sát errorCode.
8. **Sai UID khi tạo thay / giao:** TC-21/TC-19 chỉ nêu "422", không errorCode (11000? 43009?). Ghi errorCode quan sát (Q-18 liên quan).
9. **Đồng thời claim × reply tự nhận:** BR-10 (tự nhận khi trả lời) tạo đường thứ hai gán phụ trách, TC-17 chỉ nêu hai phiên `claim` → bổ sung case đồng thời claim × reply (QA mở rộng, nguồn BR-08 + BR-10).
10. **Chuỗi UI MB/MiB, đường dẫn Thiết lập 2 kiểu:** thuộc S2/S7, không ảnh hưởng S4.

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/NR-SUPPORT-01-S4.md` (Phase 3 — đã có **102 case**, nhóm A 82 / nhóm B 20, mã `SUP4_nnn`; review vòng 1 86/100 loop-back → vòng 2 **94/100 PASS**)
- Test runs: `wiki/qa/test-runs/NR-SUPPORT-01-S4_*.md`
- Initiative: `wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md` (§ Chi tiết S4)
- Intake: `wiki/qa/intake/INTAKE-NR-SUPPORT-01.md` (Q-01…Q-25 gốc; Q-26…Q-37 bổ sung sau, tổng Q-01…Q-37; L1–L16, I1–I5, R1–R9)
- ADR: `wiki/document/adr/ADR-001_support-ticket-test-env-clock-strategy.md` (Proposed)
- Tài liệu NR: `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md`
- FEAT: **không tồn tại** — khi có `wiki/features/FEAT-<NNN>.md`, backfill `feature:` và tick row "Test plan".

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-10-31 | QA | Tạo test plan lần đầu (Phase 2) cho slice S4 từ INIT-001 + INTAKE-NR-SUPPORT-01 + NR v1.0.0: scope N1…N8 (BR-08/09/10/17/23, AC-05/06/08, FR-09…15, TC-16…21/23); decision table nhận/giao, oracle `tabCounts`, ma trận rollback, bảng state-transition bước × Gopany; automation API-first (REST-assured/Karate) + Playwright + manual (concurrency, Workflow rule); `Chờ` chỉ ở Q-09, Q-12, phần mong muốn Q-08/Q-02; entry theo Q-16/Q-01/S1/Workflow rules/Q-17; exit AC-05/06/08 100%, 0 ghi dở sau rollback, 0 critical. Không có FEAT nên bỏ verify claim và tick FEAT §4.4. |
| 2026-10-31 | QA | Đồng bộ theo file case đã review PASS 94/100 (vòng 2; vòng 1 86 loop-back): 102 case (A 82 / B 20, mã SUP4) thay ước lượng ~63; thêm Q-28/29/30 và số chính thức Q-31…Q-36 cho 6 điểm §5.3, tổng Q-01…Q-37; Chờ Q nhóm A = 8 case; adminH grant `handle` tường minh; `SUP4_102` dựng bằng PATCH `assigneeId`; status Draft → Ready. |
