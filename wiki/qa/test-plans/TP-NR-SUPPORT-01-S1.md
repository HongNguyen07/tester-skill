---
id: TP-NR-SUPPORT-01-S1
feature: NR-SUPPORT-01-S1 (slice của NR-SUPPORT-01, không có FEAT spine — nguồn = tài liệu NR trong tailieu/)
createdBy: QA
createdAt: 2026-10-31
status: Ready          # Draft | Ready | Executing | Signed-off
lane: high-risk
---

# TP-NR-SUPPORT-01-S1: Test Plan — Quyền, cô lập công ty, đường vào và dữ liệu nội bộ (Ticket hỗ trợ giữa Gopany và công ty khách)

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md`, không có `.project-config.yml`. AC-source = tài liệu NR `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md` v1.0.0 (560 dòng; trích `NR:<dòng>`), phần slice S1 sở hữu: **FR-01** · **BR-01, BR-02, BR-16** · **AC-03, AC-04, AC-11** · **TC-01, 02, 03, 04, 22** của tác giả. Oracle chính = **ma trận quyền §12** (NR:354-363), API §13 (NR:369-483), chuỗi UI §11 (NR:322-346), đường vào §5.1 (NR:74-86).
> Phân tích chi tiết: `wiki/qa/intake/INTAKE-NR-SUPPORT-01.md` (lane, 6 flag, L1-L16, I1-I5, R1-R9, Q-01…Q-36). Phân slice: `wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md` (mục S1, bảng phụ thuộc, D1-D5). Chiến lược môi trường tham khảo: `wiki/document/adr/ADR-001_support-ticket-test-env-clock-strategy.md` (Proposed, chưa chốt).
>
> **Cách test:** kỳ vọng mặc định = hành vi theo code mà NR mô tả (NR:15, NR:536). Trục truy vết = **Business Rule** kèm FR/AC; TC-nn của tác giả chỉ để đối chiếu phủ, không chép nguyên, không dùng làm bằng chứng đạt (NR:487, NR:532).
>
> **Chuỗi UI, mã lỗi, endpoint, tên field:** dùng NGUYÊN VĂN §11/§13 (errorCode 43001-43009, 42201/42202, 11000, 10004, 21000). KHÔNG tự chế. Chỗ NR không nêu (endpoint chat API chung, đường xác thực kênh socket, mã trả của vài ô chặn quyền) → case ghi "lấy request thật từ DevTools, ghi quan sát" + tên câu hỏi, không bịa.
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa`/`status.qa`, KHÔNG tick checklist FEAT §4.4. Khi có FEAT, backfill `feature:`.
>
> **Quyết định của user (Hồng, 2026-10-31):** lane high-risk đã xác nhận, **shift-left**: viết plan + case ngay. Chỉ đánh `Chờ Q-nn` ở case chạm Q chặn kỳ vọng; KHÔNG đánh hàng loạt. Q chặn thực thi (Q-01, Q-14…Q-17, Q-20) chỉ ghi ở entry criteria.
>
> Quy ước nhãn case: `Chờ Q-nn` = viết đủ bước + dữ liệu, ô "Kết quả mong đợi" ghi theo code + tên câu hỏi; chưa đóng, không tính phủ. `Blocked-env` = chưa chạy được vì hạ tầng (không phải PASS). Mã case: `TC-S1-<nhóm>-<nn>` (tránh trùng `TC-nn` của tác giả NR).

## 1. Scope

- **FEAT / slice:** NR-SUPPORT-01-S1 — chứng minh mỗi vai trò chỉ thấy và làm đúng phạm vi ở web, API trực tiếp và response (không chỉ ẩn nút): công ty nhà tách khỏi công ty khách (BR-01), ticket A là 404 với người ngoài phạm vi kể cả admin B (BR-02), khách không nhận bất kỳ dữ liệu nội bộ nào (ghi chú, task kỹ thuật, bước nội bộ, `internalData`, công ty khác) qua UI, API, chat API chung, socket và thông báo (BR-16). Gồm cổng sẵn sàng G0 (TC-01) ở dạng kiểm đọc.

### 1.1 Ranh giới với slice khác (S1 không lấn)

| Chủ đề | S1 làm | Thuộc slice khác (S1 chỉ dùng làm dữ liệu) |
| --- | --- | --- |
| Tạo ticket hợp lệ (BR-03…06, AC-01/02) | Dùng API khách để dựng ticket A/B; kiểm **quyền** tạo (create vs không create) | S2: biên đầu vào, mã duy nhất, tệp, ưu tiên, nội dung form |
| Danh sách / chỉ số khách (BR-24) | Phạm vi quyền của list + `meta.counts` (không lộ ticket ngoài quyền) | S2: tìm/lọc/sắp xếp/nhóm, độ chính xác từng chỉ số |
| Trả lời/đóng/mở lại/đánh giá/đã đọc (BR-07…15) | Chỉ kiểm **cổng quyền** (ai gọi được, người ngoài = 404) | S3: kết quả nghiệp vụ theo trạng thái và biên thời gian |
| Hàng chờ, nhận, giao, PATCH, trả lời Gopany, ghi chú, task (BR-08…10, 17, 23) | Chỉ kiểm **cổng quyền** (ai gọi được API agent, 403) và đọc/ghi chú để tạo dữ liệu cho BR-16 | S4: toàn bộ hành vi xử lý, rollback, tranh chấp |
| Thiết lập (BR-31…34) | Chỉ kiểm **cổng quyền** settings (GET/PUT, PUT no-op) | S7: biên, lỗi, khoá, hộp lưu riêng |
| Realtime/thông báo (BR-29, 30; TC-37…39) | Chỉ **âm tính**: khách/A3/B không nhận nội dung nội bộ, không nghe được kênh người khác; thông báo không rò | S8: audience dương tính (đúng người nhận), mốc đọc, route thông báo, panel Hội thoại, chat khác công ty |
| Redirect 307 URL Hội thoại cũ | Smoke đường vào + quyền route (FR-01, NR:86) | S8: quyền từng panel Hội thoại, hồi quy FR-24 |

> Trùng cần lưu ý: BR-16 phần realtime thuộc S1 (initiative) nhưng TC-38 (realtime quyền, "A3/B không nhận") thuộc S8. Plan này tách: S1 giữ ô **âm tính** (không nhận / không rò), S8 giữ ô **dương tính**. Khi chạy S8, đối chiếu để không tính trùng.

### 1.2 In scope / Out of scope

- **In scope (QA black-box):** acceptance, system/E2E (API trực tiếp + socket frame + hai phiên), regression (R1, R3, R4, R6 phần liên quan), exploratory.
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo) — gồm `tests/Workflow/Support/TicketAccessTest.php`, `SupportPermissionResourcesTest.php` (NR:365, NR:532) và `src/features/support-ticket/utils/__tests__/`. QA không lặp lại mà kiểm black-box qua UI/API/socket; kết quả phía dev không dùng làm bằng chứng đạt.
- **Phối hợp, không tự chạy:** phần cài đặt của TC-01 (thiếu công ty nhà, cài lại, sửa tên loại rồi cài lại) là lệnh DevOps, cần môi trường cô lập chưa cài (Q-20). QA chỉ **kiểm đọc** kết quả cài (nhóm G0) và nhận bằng chứng DevOps; không chạy `support:install`/lệnh nào.
- **Ghi nhận, không bịa case:** a11y và perf-smoke không áp dụng cho S1 (xem mục 2). Thu hồi quyền sau khi tham gia và giao người không có `handle` = `Chờ Q-12`; adminH có quyền nhờ kiểm admin hay phải có grant tường minh = `Chờ Q-30`. Tổng 4 case `Chờ` trong file case: SUP1_10, SUP1_15 (bước 1) theo Q-30; SUP1_22, SUP1_50 theo Q-12.

### 1.3 Nhóm case (chiến lược thiết kế)

Mỗi BR/AC thuộc đúng một nhóm chính; tham chiếu chéo ghi ở "Ghi chú". Ước lượng ~35 case + 3 charter exploratory.

| Nhóm | Tên | Kỹ thuật thiết kế | BR / FR | AC | TC gốc (đối chiếu) | Ước lượng | Ghi chú |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **G0** | Cổng sẵn sàng: kiểm đọc cài đặt và quyền | Đọc API/UI thiết lập + snapshot cấu hình ban đầu | Precondition NR:62-65, §9.2 | — | TC-01 | 5 | Không tính vào AC coverage; là điều kiện chạy mọi nhóm sau. Gồm kiểm migration quyền không làm mất quyền vai trò cũ (R6) |
| **N1** | Đường vào, menu, route guard, meta, redirect | Bảng quyết định vai × (menu, meta, route web, nút tạo, badge) | FR-01, BR-01 | AC-04 | TC-02 | 6 | Phần API trái quyền của AC-04 ở N3 |
| **N2** | Cô lập công ty và phạm vi người xem phía khách | Bảng quyết định vai × thao tác (list, counts, detail, messages, close, reopen, rating, read) × ticket A/B (mục 1.4 bảng T1) | BR-02 | AC-03 | TC-04 | 9 | Âm tính trước, dương tính sau (ticket phá trạng thái) |
| **N3** | Phân biệt quyền create / handle / settings + biên công ty nhà | Bảng quyết định vai × API agent / settings / notes (mục 1.4 bảng T2) | BR-01 (BR-02 nhánh "không cần create để thao tác") | AC-04 | TC-03 | 6 | Gồm 2 case `Chờ`: SUP1_22 (Q-12, giao người không có `handle`), SUP1_10 (Q-30, adminH không grant) |
| **N4** | Ma trận bề mặt rò dữ liệu nội bộ | Ma trận bề mặt × vai (mục 1.5) | BR-16 | AC-11 | TC-22 | 9 | Gồm 2 case `Chờ`: SUP1_50 (Q-12, thu hồi `handle`, còn nhận frame?), SUP1_15 bước 1 (Q-30, adminH không grant). Socket cần Reverb (Q-14) → `Blocked-env` nếu thiếu |
| **X** | Exploratory | Charter (mục 2) | BR-01, 02, 16 | — | — | 3 charter | Không thuộc đếm AC |

Tổng: BR 3 (01, 02, 16) · AC 3 (03, 04, 11) · TC gốc 5 (01-04, 22) · FR 1 (01). Khớp bảng "Bảng tổng" của initiative.

### 1.4 Oracle: bảng quyết định vai × thao tác × đối tượng (từ §12)

Danh tính test (tên tạm do QA đặt, tài khoản thật do DevOps/Dev cấp, mục 3.2): **A1** người mở (có `.create`) · **A2** người theo dõi (không `.create`) · **adminA** · **A3** không liên quan · **B1** / **adminB** · **H1** (chỉ `.handle`) · **Hs** (chỉ `.settings`) · **adminH** · **Hn** (không quyền ticket). Tám dòng vai của §12 = {A1/A2, A3, adminA, B1/adminB, H1, Hs, adminH, Hn}.

HTTP lấy từ §13.4 và TC-02/03/04/22. **Q-18:** thiếu quyền chỉ assert **HTTP 403**; errorCode (NR ghi "21000 thông thường") ghi vào kết quả quan sát, **không assert** cho tới khi Dev chốt. Người ngoài phạm vi xem ticket = **404** (errorCode 10004 theo §13.4 có thể assert vì §13.4 nêu rõ).

**T1 — API phía khách (`X-Company-Id` = công ty của chính tài khoản)**

| Vai | `GET support/meta` | `POST support/tickets` (tạo) | `GET support/tickets` + `meta.counts` | detail / messages / close / reopen / rating / read trên **ticket A** | cùng thao tác trên **ticket B** |
| --- | --- | --- | --- | --- | --- |
| A1 (mở, có create) | `enabled=true`, `canCreate=true` | 200 | Ticket A1 mở hoặc theo dõi; counts đúng phạm vi đó | 200 nếu trạng thái cho phép; sai trạng thái = 422 nghiệp vụ, **không phải 404** | 404 |
| A2 (theo dõi, không create) | `canCreate=false` | 403 | Ticket A2 theo dõi | 200 theo trạng thái (không cần create, BR-02) | 404 |
| adminA | `canCreate=true` | 200 | **Mọi** ticket A | 200 theo trạng thái | 404 |
| A3 (không liên quan, không follow) | `canCreate` theo quyền (kỳ vọng false) | 403 nếu không có create | **Không** có ticket A của A1; counts không tính | **404** | 404 |
| B1 / adminB | theo quyền tại B | theo quyền tại B | Chỉ ticket B trong phạm vi quyền | **404 (kể cả adminB)** | adminB 200; B1 chỉ ticket mình mở/theo dõi |
| H1 / Hs / adminH / Hn (phiên công ty nhà, id 38) | `enabled=false`, `canCreate=false`, **không** 403 | 403 (TC-02; I1/I5, Q-18) | Rỗng | 404 (suy từ BR-02: ticket A không thuộc công ty phiên; ghi quan sát, Q-18) | 404 |

**T2 — API phía Gopany và Thiết lập (`X-Company-Id` = công ty của tài khoản)**

| Vai | API agent (list, detail, claim, PATCH, messages, goni-suggestion, read, companies, tạo thay) trên ticket A **và** B | Ghi chú / links (`notes`, `links`) | `GET support/settings` (+`/steps`, `/types`) | `PUT support/settings` (+`/steps`, `/types`) |
| --- | --- | --- | --- | --- |
| H1 (chỉ `.handle`) | 200 cho **cả A và B**, không giới hạn người phụ trách | 200 (tạo/nối/mở task còn chịu quyền Workflow/Công việc) | 403 | 403, không ghi |
| Hs (chỉ `.settings`) | 403 | 403 | 200 | 200 (chỉ dùng PUT no-op, mục 3.2) |
| adminH (không grant tường minh) | `Chờ Q-30` (NR:56 "theo kiểm tra admin" vs §12 "Có": admin có quyền nhờ là admin hay phải được cấp grant) | `Chờ Q-30` | `Chờ Q-30` | `Chờ Q-30` (PUT no-op) |
| Hn | 403 | 403 | 403 | 403 |
| A1, A2, A3 | 403 | 403 | 403 | 403 |
| adminA | 403 **kể cả admin** (BR-01) | 403 | 403 | 403 |
| B1 / adminB | 403 | 403 | 403 | 403 |
| Người ở A được cấp thêm `support_ticket.handle`/`.settings` (nếu Q-16 cho phép) | 403 — quyền chỉ có hiệu lực ở công ty nhà (BR-01) | 403 | 403 | 403 |

**T3 — Chat API chung, route web, menu**

| Vai | Chat API chung: GET hội thoại `support` của ticket A | Chat API chung: POST gửi vào hội thoại `support` | Chat của task kỹ thuật / ghi chú | Menu và route web |
| --- | --- | --- | --- | --- |
| A1, A2, adminA | Đọc được (chỉ đọc) | 422 (BR-16) | Không xem được | Có nhóm **Hỗ trợ** › **Hỗ trợ từ Gopany**; không có **Chăm sóc khách hàng › Ticket khách hàng**, không có Thiết lập Ticket; mở trực tiếp `/customer-support/tickets`, `/customer-support/tickets/[code]`, `/settings/customer-support/tickets` bị chặn ở route. A2: không có nút **Mở ticket mới**; `/support/new` hiện **Anh/chị chưa được mở ticket** |
| A3, B1, adminB | Bị chặn, không có dữ liệu (mã ghi quan sát, Q-26) | 422 hoặc bị chặn (ghi quan sát) | Không xem được | Như trên; badge của A3 không đếm ticket A của A1 |
| H1 | Đọc được | 422 | Xem được | Có **Chăm sóc khách hàng › Ticket khách hàng**; không có menu Hỗ trợ; `/support` hiện **Công ty này không dùng Hỗ trợ từ Gopany**; không có Thiết lập Ticket (route chặn) |
| Hs | Bị chặn | 422 hoặc bị chặn | Không | Có mục Thiết lập Ticket; không có hàng chờ |
| adminH | Đọc được | 422 | Xem được | Cả hai mục xử lý + thiết lập; không có menu Hỗ trợ phía khách |
| Hn | Bị chặn | 422 hoặc bị chặn | Không | Không có mục nào của tính năng |

Ghi chú về bảng: (1) "bị chặn" ở T3 = không trả dữ liệu hội thoại; NR không nêu mã (NR §13 không liệt kê endpoint chat API chung) → lấy request thật từ app, ghi mã quan sát, hỏi Dev (Q-26). (2) Với route web bị chặn, NR chỉ nói "bị chặn ở route web" (NR:86): assert "không hiển thị nội dung màn", ghi dạng chặn quan sát (chuyển hướng hay trang không quyền), không bịa chuỗi. (3) Redirect: `/customer-support/setting` và đường con → **307** về `/settings/customer-support/conversations` (NR:86). (4) Mỗi thao tác phá trạng thái (close, reopen, rating) dùng ticket riêng; chạy **ô âm tính trước**, ô dương tính trên bản sao để 404 không bị nhầm với 422 do trạng thái.

### 1.5 Ma trận bề mặt rò dữ liệu nội bộ (BR-16, AC-11, security-test)

Dữ liệu nội bộ cần chứng minh KHÔNG tới khách: nội dung ghi chú (chuỗi đánh dấu riêng), `notes`, `links`, `taskId`, bước nội bộ (`step`), `companyStats`, `options`, `internalData`, `goni` (cấu hình), sự kiện `visibility=internal` (chuyển giữa hai bước cùng mã trạng thái khách, vd `in_progress` ↔ `escalated`), thông tin công ty khác. Ô Gopany có quyền = dương tính (vẫn phải thấy: AC-11 "Gopany có quyền vẫn xem được").

| Bề mặt | Khách (A1/A2/adminA) | A3 / B / adminB | Gopany có quyền (H1/adminH) | Ghi chú / request |
| --- | --- | --- | --- | --- |
| UI chi tiết khách `/support/[code]` (tab **Trao đổi**, **Hoạt động**, cột phải) | Không có chuỗi đánh dấu ghi chú, không có task, không có sự kiện chuyển bước nội bộ; trạng thái hiển thị theo nhóm khách (vd Đang xử lý khi ở `escalated`) | 404, trang **Không tìm thấy ticket** | UI Gopany thấy ghi chú trong khung **Chỉ Gopany thấy** | Playwright |
| `GET support/tickets/{code}` (chi tiết khách) | Không có `notes`, `links`, `taskId`, `step`, `companyStats`, `options`, `internalData`, `goni`; `events` chỉ sự kiện public; tìm chuỗi đánh dấu trong toàn bộ body = 0 | 404 | `GET support/agent/tickets/{code}` có ghi chú, liên kết, `visibility/internalData` | So khớp danh sách khoá với §13.1, không suy rộng; không tự thêm khoá kỳ vọng |
| `GET support/tickets` (list) và `meta.counts` | Dòng khách theo §13.1; không trường nội bộ; counts đúng phạm vi | Không chứa ticket A; counts không tính ticket ngoài quyền | — | Tìm `q` = chuỗi đánh dấu ghi chú → 0 kết quả (`q` chỉ tìm mã/tiêu đề) |
| `GET support/meta` | Không chứa dữ liệu ticket/ghi chú | — | — | Có trong TC-22 |
| Sự kiện internal | Chuyển `in_progress` ↔ `escalated` (cùng mã khách) không xuất hiện ở `events` và tab **Hoạt động** | — | Có `visibility=internal` | Cần H1 chuyển bước (dùng S4 làm dữ liệu) |
| `GET support/agent/tickets/{code}/notes` | 403 | 403 | 200, thấy ghi chú | Q-18: assert HTTP |
| Chat API chung (hội thoại `support`) | Đọc được tin công khai; không có ghi chú/chuỗi đánh dấu; POST gửi bị 422 | Bị chặn, không có dữ liệu | Đọc được | Endpoint từ request thật (Q-26) |
| Chat của task kỹ thuật (hội thoại ghi chú) | Không xem được | Không xem được | Xem được | `/browse/[code]` theo quyền task; R4 |
| Khách gõ mã task vào hội thoại hỗ trợ | Không sinh thẻ/liên kết task nội bộ (NR:165) | — | — | Nội dung tin vẫn hiển thị là chữ thường |
| Socket (`private-workflow.user.{uid}`) | Không nhận `ChatMessageCreated/Updated/Deleted` chứa ghi chú/hội thoại task; payload không chứa chuỗi đánh dấu, `taskId`; không subscribe được kênh của UID khác | Không nhận frame của ticket A; không subscribe được kênh người khác | Nhận theo audience (dương tính thuộc S8) | DevTools WebSocket; cần Reverb (Q-14). Ghi chú dùng hội thoại task khác, không khớp `conversationId` khách (NR:480) |
| Thông báo HRM | Ghi chú của H1 không sinh thông báo khách; thông báo không chứa nội dung ghi chú | Không nhận thông báo ticket A | — | adminA không mặc nhiên nhận thông báo (BR-29, chỉ tham chiếu; kiểm đầy đủ ở S8; Q-13 không chặn) |
| Tệp đính kèm (url media) | Chỉ tệp công khai của ticket | **Exploratory:** dùng url media của ticket A bằng phiên B/A3, ghi quan sát (NR chưa nêu) | — | Không đóng case, không bịa kỳ vọng |

## 2. Test types áp dụng

Intake (parent) khuyến nghị acceptance, system, e2e, regression, exploratory, a11y, perf-smoke; initiative gán S1 loại chính **acceptance, API, exploratory**. Lane high-risk (security-test + multi-tenant-isolation, hard gate) → kiểm quyền/rò rỉ ở server (response, socket), không chỉ ẩn UI.

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-03, AC-04, AC-11: mỗi AC ≥ 1 case Happy + Edge + Error theo từng ô bảng 1.4/1.5. AC-11 gộp UI + API + realtime → tách 3 nhóm bề mặt (intake §1.1) |
| System / E2E | ✅ | (1) **API trực tiếp** theo bảng T1/T2/T3 (giá trị cao nhất, data-driven); (2) **hai phiên song song** khách A và Gopany H cùng ticket để dựng ghi chú/sự kiện nội bộ rồi kiểm phía khách; (3) **socket frame** + thông báo (cần Reverb, Q-14) |
| Regression | ✅ | R1 menu/route/quyền route; R3 chat API chung (chỉ đọc hội thoại `support`, gửi 422; khác công ty không nới quyền: chi tiết S8); R4 module Công việc (nhân viên khách không thấy task/chat task); R6 `workflow_rules` không tự bật, migration quyền không làm mất quyền vai trò cũ. R2 chỉ smoke redirect 307 (phần panel ở S8). Ứng viên `wiki/qa/regression-suite/` sau nghiệm thu |
| Exploratory | ✅ | `testDepth=deep` + hard gate. Charter: **(X1)** thử thay đổi tham số: `X-Company-Id` sai/công ty khác, mã ticket chữ thường/viết hoa, đoán mã ticket tuần tự `HT-xxxx`, id số trong `redirectId`/`conversationId` của ticket khác, tìm `q` bằng mã ticket người khác; **(X2)** url media của ticket A dùng bằng phiên B/A3, và subscribe kênh `private-workflow.user.{uid}` của người khác; **(X3)** quyền thay đổi giữa phiên (cấp/thu `handle`, `settings` rồi dùng phiên đã mở, chưa làm mới quyền) — chỉ ghi quan sát, liên hệ Q-12 |
| Accessibility (a11y) | ☐ | S1 không có UI mới ngoài trang chặn quyền và trạng thái rỗng; a11y theo màn thuộc S2 (form tạo), S7 (Thiết lập), S4 (hộp xác nhận/ô soạn). Không in-scope S1 |
| Perf-smoke | ☐ | NR:168 chưa có chỉ tiêu; S1 không có tải/lô. Ghi quan sát 60 giây của badge ở S8 |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope (xem 1.2) |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env:** thực tế chỉ có **Test** dùng chung (công ty nhà H = GOPANY COMPANY LIMITED, id 38; đã merge `dev` 31/10 hrm-api MR !4975, FE MR !3320, đã migration + `support:install`; chưa nghiệm thu — NR:8). Không có local/staging/uat riêng cho feature này. Chạy chính trên **Test**; không tự dựng môi trường cô lập (ADR-001 còn Proposed, D1 chưa chốt) — S1 không cần đồng hồ thử.
- **Quy tắc Test dùng chung (Q-20, khi chưa có quy tắc từ DevOps):**
  - **Không đổi cấu hình** SLA/gói/giờ làm việc/loại/bước trong S1; chạy S1 chỉ đọc cấu hình. Chụp snapshot cấu hình ban đầu (G0) để các slice sau khôi phục.
  - `PUT support/settings*` chỉ dùng **no-op**: đọc GET, rồi PUT một phần với đúng giá trị hiện tại của một khoá (BR-31: khoá không gửi giữ nguyên), chụp GET trước/sau chứng minh không đổi; với người **không** có quyền thì PUT trả 403 và không ghi (ô âm tính dùng payload không-op giống nhau).
  - Ticket mẫu tạo bằng API khách, tiêu đề có tiền tố `[QA-S1]`, ghi lại mã ticket để dọn/ghi nhận sau. Mã đầu có thể không phải `HT-1001` (BR-03).
  - Không chạy `support:install`, scheduler, hay lệnh DevOps.
- **Chưa có thông tin (không chặn viết case):** URL/base URL Test, build/commit đang chạy (Q-01), công ty khách A/B có sẵn không (Q-16), có Reverb không (Q-14).

### 3.2 Bộ dữ liệu

> Dùng tên vai trò + dữ liệu thử, **không** ghi PII, token, mật khẩu, UID thật vào wiki (NR:67). Tài khoản thật do DevOps/Dev cấp (Q-16).

**Công ty:** H (id 38, `workflow_rules` bật), A, B (công ty khách; A có gói/không gói tuỳ nhu cầu S2, không ảnh hưởng S1).

**Tài khoản (đủ 8 dòng §12):**

| ID | Công ty | Quyền | Dùng để |
| --- | --- | --- | --- |
| A1 | A | `.create` | Người mở ticket A |
| A2 | A | không `.create` | Người theo dõi; kiểm thao tác không cần create |
| adminA | A | admin công ty khách | Xem mọi ticket A; thử vượt ranh giới handle/settings |
| A3 | A | không liên quan (không create; thêm biến thể có create nếu có) | Người ngoài phạm vi trong cùng công ty |
| B1, adminB | B | `.create` / admin | Ticket B; người ngoài khác công ty |
| H1 | H | chỉ `.handle` | Người xử lý; viết ghi chú; chuyển bước tạo sự kiện nội bộ |
| Hs | H | chỉ `.settings` | Quyền thiết lập độc lập |
| adminH | H | admin công ty nhà | Quyền theo kiểm admin (không grant tường minh) |
| Hn | H | không quyền ticket | Đối chứng âm tính |
| A4 | A | được cấp thêm `.handle` + `.settings` (nếu Q-16 cho phép ở công ty khách; nếu không, SUP1_20 là NA) | Chứng minh quyền chỉ có hiệu lực ở công ty nhà (BR-01) |
| H2 (cho case Q-12) | H | `.handle`, sau đó bị thu hồi | Thu hồi quyền sau khi tham gia (Chờ Q-12) |

Tổng **12 tài khoản**: A1, A2, adminA, A3, A4, B1, adminB, H1, H2, Hs, adminH, Hn.

Mỗi phiên gửi `X-Company-Id` đúng công ty; quyền phiên đã làm mới (NR:65). Hai phiên trình duyệt/profile riêng cho khách và Gopany.

**Ticket mẫu (tạo bằng API khách/agent; không cần chờ S2/S4):**

| ID | Nội dung | Dùng cho |
| --- | --- | --- |
| TK-A-NB | A1 mở, A2 theo dõi, trạng thái `in_progress`; **có ghi chú** chứa chuỗi đánh dấu riêng (vd `QA-S1-NOTE-001`); **có task kỹ thuật liên kết** (task cùng H, tiêu đề `[QA-S1]`); **có sự kiện internal** (H1 chuyển `escalated` rồi lại `in_progress`) | N4, N2 (negative) |
| TK-A-C1…C3 | Bản sao riêng cho thao tác phá trạng thái: đóng (`in_progress`), mở lại (`resolved`), đánh giá (`resolved`, bật đánh giá) | Ô dương tính N2 (ticket riêng mỗi thao tác) |
| TK-A3 | Mở bởi A3 (nếu A3 có create; nếu không, Gopany tạo thay) | A3 thấy ticket của mình, không thấy TK-A-NB; adminA thấy cả hai |
| TK-B | B1 mở | Đối xứng: A1 → TK-B = 404; adminB thấy; H1 thấy |
| TSK-H | Task kỹ thuật cùng công ty nhà, `[QA-S1]` | Liên kết với TK-A-NB; kiểm khách không thấy mã task, `/browse/[code]` theo quyền |

**Cách lấy UID:** H1 gọi `GET support/agent/companies` (có `companyId`) → danh sách nhân viên công ty khách, `id` = UID (NR:422); UID người H lấy từ Q-16 hoặc hồ sơ nhân viên. Lưu UID trong ghi chú test-run cục bộ, không ghi vào wiki.

**Dữ liệu cô lập tenant (hard gate multi-tenant-isolation):**
1. Mỗi ô negative gọi bằng **phiên của công ty khác** (header `X-Company-Id` đúng với phiên đó), không chỉ đổi mã ticket trên phiên cũ.
2. Hai bộ ticket tách riêng: TK-A-* (công ty A) và TK-B (công ty B); không dùng chung media/follower giữa A và B.
3. Mọi bảng kiểm "không có chuỗi X" thực hiện bằng tìm chuỗi đánh dấu trong **toàn bộ body response / frame**, không chỉ đọc khoá chọn lọc.
4. Chụp cặp request/response (token đã ẩn) cho từng ô T1/T2/T3.

**Cảnh báo:** Test dùng chung → ticket rác, mã ticket tăng, thông báo có thể tới người thật của công ty nhà 38. Chỉ dùng tài khoản test, tiêu đề `[QA-S1]`, nội dung giả. Không dùng dữ liệu ticket thật của khách.

### 3.3 Automation

- Theo config inline: **Playwright** (`e2eWeb`) và **REST-assured** (`apiBe`) / **Karate** (`apiAlt`). `reportEvidence: true`: mọi run lưu screenshot/trace, HAR/request-response (token ẩn), frame WebSocket, bằng chứng DevOps cho G0.
- **Ứng viên automation (Phase 4):**
  - **REST-assured / Karate (ưu tiên 1, giá trị cao nhất):** N2 + N3 + phần API của N4 dạng data-driven bảng T1/T2/T3 (vai × endpoint × ticket A/B); assert HTTP, 404/10004, và "body không chứa khoá/chuỗi nội bộ"; errorCode chỉ log (Q-18). Ước lượng ~20 trong 35 case.
  - **Playwright (ưu tiên 2):** N1 menu/route/redirect 307/badge, trang chặn, trang `/support`/`/support/new` theo vai (mỗi vai một context); N4 phần UI khách không thấy ghi chú/task/sự kiện nội bộ; `page.on('websocket')` để bắt frame — chỉ sau khi manual xác nhận Reverb chạy.
  - **Manual:** G0 (phối hợp DevOps, đọc cấu hình), socket frame và thông báo lần đầu (Q-14), exploratory X1-X3, case `Chờ Q-12`.
- Vòng này (Phase 2-3): chỉ xác nhận ứng viên, chưa viết script.

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa`. Entry thực tế (đã chốt với user: Q-16, Q-01, G0):

1. **Q-01 — bản đang chạy:** DevOps/Dev xác nhận commit/build BE+FE trên Test khớp MR !4975/!3320 (không suy "đã merge" = "đã nghiệm thu", NR:539); quyền phiên đã làm mới. Ghi commit làm khoá so sánh. Kỳ vọng theo code chỉ có điều kiện bản này.
2. **Q-16 — quyền và tài khoản:** cách cấp `support_ticket.create / handle / settings`, công ty khách A/B, đủ 12 tài khoản mục 3.2 (A4 chỉ cần cho SUP1_20), nhân viên đã đồng bộ UID, cách làm mới quyền phiên.
3. **G0 — cổng cài đặt:** DevOps xác nhận `SUPPORT_HOME_COMPANY_ID`=38, `support:install` đã chạy, dự án hỗ trợ `custom`, `workflow_rules` bật ở công ty nhà (NR:62-64); QA chạy nhóm G0 (kiểm đọc) pass. Phần "cài thiếu cấu hình / cài lại / sửa tên loại rồi cài lại" của TC-01 là bằng chứng DevOps trên môi trường cô lập (Q-20), đính kèm test-run, không chặn S1.
4. **Q-20 (tối thiểu):** DevOps/Dev đồng ý quy tắc mục 3.1 (tạo ticket `[QA-S1]`, PUT no-op, không đổi cấu hình).
5. **Q-14 (một phần):** Reverb cho nhóm socket của N4. Thiếu → các case socket `Blocked-env`, phần còn lại vẫn chạy; không PASS khi chưa chạy hạ tầng thật.
6. Contract §13 đã công bố; endpoint chat API chung và đường xác thực kênh socket lấy từ DevTools (Q-26).
7. Q-15 (đồng hồ thử), Q-17 (MySQL/tranh chấp): **không chặn S1**.

### 4.2 Exit (sign-off) — theo config inline + bổ sung từ intake §9

- **AC coverage = 100%** — AC-03, AC-04, AC-11 (mỗi AC ≥ 1 case; cả ba đều có case không phụ thuộc Q-12). BR-01, BR-02, BR-16 và FR-01 có ≥ 1 case. Case `Chờ Q-nn` **không tính phủ**; sign-off cần mọi `Chờ` đã trả lời và thực thi, hoặc user ghi nhận hoãn/"oos".
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: toàn bộ N2, N3, N4 và N1; G0 là điều kiện.
- **0 rò rỉ giữa công ty:** không ô T1/T2/T3 nào cho A3/B/adminB/khách thấy hoặc thao tác ticket A (hoặc A-users trên ticket B); mọi lần rò = **Critical**.
- **0 rò dữ liệu nội bộ sang khách:** không bề mặt nào trong mục 1.5 (UI, API, chat API chung, chat task, socket, thông báo) chứa ghi chú, `notes`, `links`, `taskId`, bước nội bộ, `internalData`, sự kiện internal; mọi lần rò = **Critical**.
- **Mỗi ô của bảng quyết định có kết quả riêng** (HTTP quan sát; errorCode ghi quan sát, không gộp vào PASS); hành vi lệch NR/ma trận §12 ghi riêng, không gộp.
- **Evidence đầy đủ** cho mọi case pass (request/response hoặc screenshot/trace, frame socket, build, tài khoản/vai, công ty, ticket, mốc thời gian). Ca socket/thông báo không PASS nếu chưa chạy Reverb/thông báo thật.
- Không dùng kết quả TC của tác giả hay test phía dev làm bằng chứng đạt.

## 5. Rủi ro / lane

- **Lane:** `high-risk` (INTAKE-NR-SUPPORT-01; user xác nhận gate, chọn shift-left).
- **Hard gates chạm (slice S1):** **security-test** (8 vai × quyền `.create/.handle/.settings`; API vẫn kiểm khi web ẩn nút, NR:86) và **multi-tenant-isolation** (ticket theo `customer_company_id`; A là 404 với B kể cả admin B; kênh socket theo UID). Chạm nhẹ, tham chiếu: `data-integrity` (G0 cài idempotent — chỉ bằng chứng DevOps), `cross-service-e2e` (socket/thông báo — chủ yếu S8). `flaky-risk`: socket phụ thuộc Reverb; badge hỏi lại 60 giây (không assert thời gian cứng).

### 5.1 Ảnh hưởng tới test focus

- **security-test →** mọi ô T1/T2/T3 kiểm bằng **API trực tiếp** (phát lại request thật bằng phiên không có quyền); "ẩn nút ở UI nhưng API vẫn cho" là defect. Kiểm cả `403` (thiếu quyền) vs `404` (ngoài phạm vi) để không lộ sự tồn tại ticket.
- **multi-tenant-isolation →** negative bằng phiên công ty khác; kiểm response/counts/list/socket frame theo chuỗi đánh dấu (mục 3.2); không tin vào UI.
- **BR-16 →** phải kiểm cả **sự kiện internal** (cùng mã trạng thái khách), không chỉ ghi chú: lỗi hay gặp là bước nội bộ/sự kiện chuyển bước lộ qua `events` hoặc tab **Hoạt động**.
- **Hồi quy →** R1, R3, R4, R6 như mục 2.

### 5.2 Câu hỏi liên quan S1

| Q | Mức (intake) | Ảnh hưởng S1 | Xử lý trong plan |
| --- | --- | --- | --- |
| **Q-12** (§15 #12) giao người không có `handle`; thu hồi quyền sau khi tham gia; audience realtime suy từ dữ liệu | **CHẶN KỲ VỌNG** | N3: giao người không có `handle` — việc giao có được chấp nhận hay bị chặn (SUP1_22); N4: H2 bị thu hồi `handle` rồi còn nhận frame/thông báo của ticket A không (SUP1_50) | **2 case `Chờ Q-12`** (SUP1_22, SUP1_50), không tính phủ. Phần suy được viết riêng, **không Chờ**: người được giao/người bị thu hồi gọi API agent = 403 (§12, BR-01) |
| **Q-30** §12 NR:362 "Quản trị H … Có" vs NR:56 "theo kiểm tra admin": adminH có quyền xử lý/thiết lập chỉ nhờ là admin hay phải có grant tường minh | CHẶN KỲ VỌNG một phần | Dòng adminH của T2; N3, N4 | **2 case `Chờ Q-30`**: SUP1_10 (cả 6 bước), SUP1_15 (bước 1; bước 2-6 không Chờ). Không tính phủ. Tổng `Chờ` S1 = 4 case |
| **Q-18** errorCode khi thiếu quyền (L16, I1, I2, I5) | MỘT PHẦN | T1/T2/T3 | Assert **HTTP 403/404**; errorCode ghi quan sát, không assert |
| **Q-01, Q-16, Q-20** | CHẶN THỰC THI | Toàn S1 | Chỉ ghi ở entry (4.1) |
| **Q-14** Reverb/realtime | CHẶN THỰC THI | Socket của N4 | `Blocked-env` nếu thiếu; không Chờ |
| **Q-13** admin khách không tự nhận thông báo HRM (L10, L15) | KHÔNG CHẶN | Ô thông báo N4 | Ghi nhận theo code (BR-29); kiểm đầy đủ ở S8 |
| **Q-19** thông báo SUPPORT tab **Tất cả** | MỘT PHẦN | Không (S8) | Không in-scope S1 |
| **Q-26** endpoint/mã lỗi của chat API chung, chat tác vụ và đường xác thực kênh socket; mã trả của ô bị chặn (A3/B1/adminB) | MỘT PHẦN | T3, N4 (SUP1_10 bước 6, SUP1_41, 42, 44, 47) | Lấy request thật từ DevTools, ghi quan sát; hỏi Dev BE |
| Q-05, Q-09, Q-11, Q-15, Q-17 | — | **Không chạm S1** (Q-05/Q-09 ở S7; Q-11 ở S6; Q-15 ở S3/S5/S6; Q-17 ở S4) | Không Chờ ở S1 |

### 5.3 Rủi ro riêng

| Rủi ro | Khả năng | Ảnh hưởng | Giảm thiểu |
| --- | --- | --- | --- |
| Rò ticket A sang A3/B qua list, counts, detail, chat API chung | Medium | High (Critical) | API trực tiếp, bảng T1/T3, tìm chuỗi đánh dấu trong toàn body |
| Ghi chú/task/sự kiện internal lộ qua `events`, tab **Hoạt động**, socket, thông báo | Medium | High (Critical) | Ma trận 1.5; thêm sự kiện internal (chuyển `escalated`) vào dữ liệu |
| Admin công ty khách hoặc người ở A được cấp `handle` vẫn gọi được API agent/settings | Low-Medium | High | Hàng adminA và "người ở A được cấp thêm quyền" trong T2 |
| adminH không có grant tường minh bị coi là có quyền (hoặc không) làm sai oracle | Medium | Medium | Cần dữ liệu adminH rõ ràng (Q-16); ghi quan sát nếu khác §12 |
| Test dùng chung: PUT no-op vẫn ghi `updated_at` hoặc kích hoạt hiệu ứng phụ; ticket rác làm rối người khác | Medium | Medium | Chụp GET trước/sau; tiền tố `[QA-S1]`; xin quy tắc Q-20 |
| Socket không chạy (Reverb thiếu) làm ô âm tính socket trống | Medium | Medium | `Blocked-env`; không PASS; user ghi nhận hoãn nếu cần sign-off |
| Mã trả 404 vs 403 khác kỳ vọng (Q-18, I1/I2/I5) làm assert sai | Medium | Low-Medium | Assert HTTP trước, ghi errorCode quan sát |
| Kỳ vọng theo code đổi nếu BA sửa §12 hoặc BR-01/02 | Low | Medium | Truy vết case → BR/§12; cập nhật khi BA chốt |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/NR-SUPPORT-01-S1.md` (Phase 3 — đã có 55 case, mã SUP1: nhóm A 50 / nhóm B 5; review Phase 8 pass 94/100 vòng 2)
- Test runs: `wiki/qa/test-runs/NR-SUPPORT-01-S1_*.md`
- Initiative: `wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md` (mục S1, bảng phụ thuộc, D1-D5)
- ADR: `wiki/document/adr/ADR-001_support-ticket-test-env-clock-strategy.md` (Proposed)
- Intake (parent): `wiki/qa/intake/INTAKE-NR-SUPPORT-01.md`
- Tài liệu NR: `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md` (§3, §4, §5.1, §6 FR-01, §7, §9.1 BR-01/02/16, §10 AC-03/04/11, §12, §13, §14 TC-01…04, 22, §15 #1, #12)
- FEAT: **chưa tồn tại** — khi có `wiki/features/FEAT-<NNN>.md`, backfill `feature:` và tick row "Test plan".

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
| --- | --- | --- |
| 2026-10-31 | QA | Tạo test plan lần đầu (Phase 2) cho slice NR-SUPPORT-01-S1 từ INIT-001 + INTAKE-NR-SUPPORT-01 + NR v1.0.0: scope FR-01/BR-01,02,16/AC-03,04,11/TC-01-04,22; ranh giới với S2-S8; 5 nhóm G0, N1-N4 (~35 case) + 3 charter exploratory; bảng quyết định vai × thao tác × ticket A/B (T1-T3, từ §12/§13); ma trận bề mặt rò dữ liệu nội bộ; entry Q-01/Q-16/G0 (+Q-20/Q-14), exit 0 rò rỉ công ty + 0 rò nội bộ; 2 case `Chờ Q-12`; Q-18 assert HTTP; đề xuất Q-26. Không có FEAT nên bỏ verify claim và tick FEAT §4.4. |
| 2026-10-31 | QA | Đồng bộ theo file case (55 case SUP1, review 94/100 vòng 2), status Draft → Ready: 12 tài khoản (thêm A4); `Chờ` = 4 case (SUP1_10, SUP1_15 bước 1 theo Q-30; SUP1_22, SUP1_50 theo Q-12), adminH không grant → `Chờ Q-30`; Q-01…Q-36; thêm hàng Q-30 và Q-26 (đã vào intake) vào bảng Q; cập nhật mục Liên kết. |
