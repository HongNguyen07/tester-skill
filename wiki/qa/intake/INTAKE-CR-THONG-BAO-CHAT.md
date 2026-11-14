---
featureId: CR-THONG-BAO-CHAT
caseCode: TBCH
title: "Thông báo chat nội bộ kiểu Telegram (Workflow chat web: dm / group / channel / support) — mã tác vụ 260910002_305"
sourceDoc: "tailieu/chat-notification-telegram-doc.md (194 dòng; tài liệu kỹ thuật & vận hành do Dev viết, KHÔNG phải spec BA; không có mã BR/AC, không version, không người phụ trách BA, không trạng thái; nhánh BE `cr/260910002_305/chientv` chưa merge, FE commit local `eff1e92d0`)"
specDependencies: "Không có spec BA cho feature. Cùng nền Workflow (hrm-api + gopany-operation-fe-v2) với tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md (NR-SUPPORT-01, kind=support). G027 / G028 / G029 / G003 là spec Zalo Chat (CRM) — khác sản phẩm, chỉ ghi nhận hồi quy (§4)."
uiReference: "Không có ảnh / Figma. Giao diện duy nhất là thông báo trình duyệt / hệ điều hành (Web Push qua Service Worker) và chuông thông báo trong web — không có màn mới do Gopany dựng."
createdBy: QA
createdAt: 2026-11-13
updatedBy: QA
updatedAt: 2026-11-14
phase: "Phase 1 — intake & classification; bổ sung 2026-11-14 sau Phase 2–3 (plan + test case 167 case); đính chính 2026-11-14 ở vòng loop-back sau review loop 0 (83/100)"
totalQuestions: 35
status: high-risk-confirmed
confirmedAt: 2026-10-30
confirmedBy: Hồng (quyết định thường trực 2026-10-30 — gate high-risk chọn tiếp Phase 2–3 shift-left; parent xác nhận lại nếu không muốn áp dụng cho feature này)
lane: high-risk
---

# INTAKE — CR Thông báo chat nội bộ kiểu Telegram (web)

> Phase 1 (qa-intake-classifier). Bổ sung 2026-11-14 sau Phase 2–3: đã có plan `wiki/qa/test-plans/TP-CR-THONG-BAO-CHAT.md` và test case `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md` (167 case). File này vẫn chỉ là intake, không chứa plan / case.
> **Quy ước trích dẫn:** `TBCH-DOC:<dòng>` = `tailieu/chat-notification-telegram-doc.md`. `HQ-1…HQ-8` = hồi quy (§8, ánh xạ 1-1 với plan §1.6), khác trục quy tắc `R-01…R-15`. `G027:` / `G028:` / `G029:` / `G003:` = file cùng mã trong `tailieu/`. `NR12:<dòng>` = `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md`. `INTAKE-SUP:<dòng>` = `wiki/qa/intake/INTAKE-NR-SUPPORT-01.md`. `§6#n` = kịch bản số n trong bảng QA Checklist (`TBCH-DOC:175-183`).
> **Quy ước project đã áp dụng (giống `INTAKE-CR-LICH-SU-NHOM.md`, `INTAKE-EPIC-SDT-US12.md`):** (1) Không FEAT spine, không `.project-config.yml` → config inline; featureId = `CR-THONG-BAO-CHAT`, mã case 4 chữ = `TBCH`; không claim, không tick FEAT §4.4. (2) File trong `tailieu/` là bản hiện hành duy nhất; điều được dẫn mà không có (spec BA, hành vi trước CR) = spec chưa cập nhật → ghi thành Q-xx, không báo "thiếu file". (3) Trục truy vết = mã quy tắc **R-01…R-15** do QA đặt (§2), mỗi mã có trích dòng; dùng làm cột Trace BR ở Phase 3. (4) Q chặn một nhóm case → Expected ghi `Chờ Q-nn`; Q chặn toàn cục → giả định minh bạch GA-xx (§9). (5) Gate high-risk: áp quyết định thường trực của Hồng (2026-10-30) → tiếp Phase 2–3, `high-risk-confirmed`. (6) Rà chéo chỉ trong In Scope; phần tài liệu ghi "giữ nguyên" không rà.

## 1. Nguồn và AC-source (B1)

### 1.1 Quyết định `blocked-no-ac`: KHÔNG chặn

- Tài liệu là **mô tả kỹ thuật & vận hành do Dev viết**, không có mã BR / AC, không Given/When/Then. Tuy vậy có **đủ nguồn kỳ vọng kiểm chứng được**:
  - §1 ba quy tắc nghiệp vụ (`TBCH-DOC:16-18`) + bảng hành vi theo `kind` (`TBCH-DOC:22-29`) + ghi chú phạm vi `CHAT_MESSAGE_CREATED` (`TBCH-DOC:32`).
  - §2 sequence — thứ tự lọc và điểm thoát (`TBCH-DOC:52-80`).
  - §5 bảng 6 giá trị `reason` của log `chat.notify.skipped` (`TBCH-DOC:139-146`).
  - §6 chín kịch bản nghiệm thu, mỗi kịch bản có "Kết quả kỳ vọng" đo được (`TBCH-DOC:175-183`) — đóng vai trò AC.
  - §7 rollback bằng biến môi trường (`TBCH-DOC:189-194`).
- Kết luận: **status ≠ `blocked-no-ac`**. Không bịa AC ngoài các nguồn trên. Rủi ro còn lại: tài liệu mô tả điều **đã code**, không chứng minh đó là điều **BA/PO yêu cầu** → Q-01, GA-01 (test đối chiếu "đúng như tài liệu Dev mô tả", không khẳng định đúng nghiệp vụ).
- Những gì tài liệu **không nói** (nội dung push, bấm vào thông báo, định nghĩa "đang mở hội thoại", bản ghi chuông…) → Q-xx, không tự suy.
- Không có version / tên người phụ trách BA / trạng thái / ảnh. Nhánh BE mới có link "merge_requests/new" (`TBCH-DOC:7`) và FE là "commit local" (`TBCH-DOC:8`) → **chưa chắc đã có build để test** (Q-02).

### 1.2 Sản phẩm và phạm vi

- Sản phẩm: **chat nội bộ Workflow trên web** — BE `hrm-api` (module `src/Workflow`), FE `gopany-operation-fe-v2`; push qua FCM WebPush + Service Worker `firebase-messaging-sw` (`TBCH-DOC:3-8`, `:49-50`, `:106-107`). **Khác** Zalo Chat / Omnichannel của CRM (`TBCH-DOC:32`).
- **In scope:** sự kiện `CHAT_MESSAGE_CREATED` cho `dm`, `group`, `channel` (cửa sổ 8s, bỏ presence, khóa gom) và `support` (giữ 120s, mention / giao tin, giữ presence); loại trừ `task`; rollback bằng env; log `chat.notify.skipped`.
- **Không đổi (chỉ hồi quy, theo `TBCH-DOC:32`):** OmnichannelChat (Zalo / Facebook), thông báo hệ thống / tác vụ khác, bình luận tác vụ `kind=task` (`TBCH-DOC:28-29`).
- **Ngoài phạm vi (tài liệu không đề cập):** app mobile Gopany, email / SMS, Safari / Firefox, cấu hình người dùng chi tiết. Q-18 hỏi lại phạm vi trình duyệt / OS.
- Test tự động của Dev: `ChatNotificationTest`, `PerfexNotificationSyncEndpointTest`, `WorkflowQueueContractTest` (`TBCH-DOC:100`) — cửa sổ 8s / 120s, kênh báo mọi thành viên, support mention-only, khóa gom, bỏ presence, contract queue Horizon. **QA không lặp lại unit / integration / contract**; chỉ kiểm hành vi người dùng nhìn thấy trên trình duyệt (black-box) và quan sát log / queue khi được cấp quyền (gray-box, Q-03).

## 2. Trục truy vết (QA tự đặt, 15 mã)

### 2.1 Quy tắc R-xx

| Mã | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| R-01 | Đang mở đúng hội thoại → không đẩy | FE tự đánh dấu đã đọc sau 1–6s (`POST /chat/conversations/{id}/read`); job sau 8s thấy đã đọc hết → bỏ qua, log `already_read` | `TBCH-DOC:16`, `:65-66`, `:145`, `:176` |
| R-02 | Hội thoại khác / tab khác / đóng trình duyệt → có đẩy | Bỏ lọc presence toàn cục cho push chat `dm`, `group`, `channel` (`ignorePresence = true`) | `TBCH-DOC:17`, `:24-26`, `:70-71`, `:96`, `:98`, `:175`, `:177` |
| R-03 | Gom liên tiếp → thông báo sau thay thế thông báo trước | Cùng hội thoại: không xếp chồng thẻ trong Notification Center; SW `showNotification(tag, renotify=true)` | `TBCH-DOC:18`, `:76-78`, `:106`, `:178`, `:182` |
| R-04 | Cửa sổ gom theo cặp (hội thoại, người nhận) | `Cache::add("chat:notify:window:{convId}:{staffId}")`: `fast_window` 8s cho dm / group / channel, `digest_window` 120s cho support; đang mở cửa sổ → tin mới gộp, log `window_open`; delay job = TTL | `TBCH-DOC:24-27`, `:54-59`, `:61-63`, `:91-93`, `:115-121`, `:144` |
| R-05 | Đối tượng nhận dm / group / channel | dm = người còn lại; group = mọi thành viên trừ người gửi; **channel đổi từ chỉ @mention/giao tin → mọi thành viên trừ người gửi** | `TBCH-DOC:24-26`, `:93`, `:180-181` |
| R-06 | `support` giữ nguyên | Chỉ người được @mention / giao tin; cửa sổ 120s; giữ lọc presence; không mention → log `channel_not_addressed` | `TBCH-DOC:27`, `:142`, `:183` |
| R-07 | Tắt tiếng | Người nhận `muted = 1` → không báo, log `muted` (kiểm lúc `schedule()`) | `TBCH-DOC:53`, `:143`, `:179` |
| R-08 | `task` loại khỏi luồng chat digest | `kind = task` → log `task_conversation`; đi luồng bình luận tác vụ, khóa gom `workflow-{notificationId}`, giữ presence | `TBCH-DOC:28`, `:53`, `:141` |
| R-09 | Phạm vi sự kiện — hành vi cũ giữ nguyên | Cờ bỏ presence + khóa `chat-conv-{id}` **chỉ** cho `CHAT_MESSAGE_CREATED`; OmnichannelChat và thông báo hệ thống / tác vụ khác không đổi (tức thì, `workflow-{notificationId}`, giữ presence) | `TBCH-DOC:29`, `:32`, `:95` |
| R-10 | Payload FCM và Service Worker | `collapseKey` / `notification.tag = chat-conv-{conversationId}`; SW đọc `payload.notification?.tag`, `renotify = Boolean(tag)` | `TBCH-DOC:75-78`, `:95`, `:106-107` |
| R-11 | Không có thiết bị nhận | Danh sách thiết bị rỗng → không gửi, log `no_device` | `TBCH-DOC:72-73`, `:97`, `:146` |
| R-12 | Chuông trong web + bản ghi thông báo | Còn tin chưa đọc → lưu bảng `notifications` + phát WebSocket chuông; tắt push Workflow khẩn cấp thì chuông vẫn chạy | `TBCH-DOC:67-69`, `:194` |
| R-13 | Quan sát vận hành — log `chat.notify.skipped` | 6 giá trị `reason`: `task_conversation`, `channel_not_addressed`, `muted`, `window_open`, `already_read`, `no_device`; lệnh đọc log qua `docker exec` | `TBCH-DOC:137-146`, `:150-158` |
| R-14 | Cấu hình môi trường và rollback | `CHAT_NOTIFY_FAST_WINDOW` (8), `CHAT_NOTIFY_DIGEST_WINDOW` (120); đặt 120 / 12 / 15 / 20; `PUSH_TYPE_WORKFLOW=false` | `TBCH-DOC:91-92`, `:113-121`, `:189-194` |
| R-15 | Hạ tầng queue / worker và độ tin cậy job | Queue `task-notifications` về 0 trong vài giây; consumer theo môi trường (Horizon local / `workflow-worker`); job `tries=2`, `backoff=5` | `TBCH-DOC:94`, `:99`, `:123-131`, `:160-164`, `:182`, `:193` |

### 2.2 Kịch bản §6 → R

| §6# | Kịch bản (rút gọn) | R | Dòng |
|---|---|---|---|
| 1 | B đóng hẳn trình duyệt, A gửi dm → B nhận popup sau ~8–10s | R-02, R-04, R-10 | `TBCH-DOC:175` |
| 2 | B mở đúng hội thoại (tab hiển thị) → không popup; log `already_read` | R-01, R-13 | `TBCH-DOC:176` |
| 3 | B ở hội thoại khác / màn khác → có popup sau ~8–10s | R-02 | `TBCH-DOC:177` |
| 4 | A gửi 5 tin trong 10s, B không mở → tối đa 1 popup, thẻ sau thay thẻ trước | R-03, R-04, R-10 | `TBCH-DOC:178` |
| 5 | B mute → không popup; log `muted` | R-07, R-13 | `TBCH-DOC:179` |
| 6 | group: C gửi, B không mở nhóm → popup ~8–10s | R-02, R-05 | `TBCH-DOC:180` |
| 7 | channel: tin thường (không @mention), B không mở kênh → popup ~8–10s | R-05, R-02 | `TBCH-DOC:181` |
| 8 | Nhóm 10 người nhắn liên tục 1 phút → thẻ thay gọn; `llen` về 0 | R-03, R-15 | `TBCH-DOC:182` |
| 9 | support: không @mention vs có @mention → giữ 120s, chỉ báo người được @mention / giao tin | R-06, R-04 | `TBCH-DOC:183` |

### 2.3 Quy tắc có trong tài liệu nhưng §6 không có kịch bản (case ghi Trace theo R)

- **Không có kịch bản §6 nào (5 mã):** **R-08** (`task`), **R-09** (Omnichannel / hệ thống không đổi), **R-11** (`no_device`), **R-12** (chuông), **R-14** (rollback).
- **Có kịch bản §6 nhưng chỉ một vế (3 mã):** **R-15** — §6#8 chỉ nêu `llen` về 0 (`TBCH-DOC:182`); retry `tries=2` / `backoff=5` (`TBCH-DOC:94`) không có kịch bản. **R-13** — §6#2 và #5 chỉ nêu `already_read`, `muted` (`TBCH-DOC:176`, `:179`); bốn `reason` còn lại `task_conversation`, `channel_not_addressed`, `window_open`, `no_device` (`TBCH-DOC:141-142`, `:144`, `:146`) chỉ được liệt kê ở §5. **R-10** — §6#1 và #4 chỉ nêu hệ quả nhìn thấy (có popup, thẻ sau thay thẻ trước; `TBCH-DOC:175`, `:178`), không kịch bản nào nêu giá trị `tag` / `renotify`.
- **Bất biến "người gửi không nhận thông báo của chính mình, kể cả trên tab / thiết bị khác của người gửi" — nhóm A (R-05):** căn cứ `TBCH-DOC:24-26` (dm "Người còn lại trong hội thoại"; group và channel "Mọi thành viên trừ người gửi") — đối tượng nhận tính theo người, nên vi phạm là Fail. Case nhóm A: `[TBCH_19]` (dm), `[TBCH_20]` (channel); group hiện chỉ có `[TBCH_101]` ở nhóm B (ĐO & GHI) — phân nhóm từng case theo file test case. *(Đính chính 2026-11-14, SF-5: bản trước gộp bất biến này vào nhóm B.)*
- **Bất biến suy ra, nhóm B:** người không phải thành viên không nhận (tài liệu chỉ nói ai nhận, không viết vế phủ định cho người ngoài); người đã rời / bị gỡ trong cửa sổ không nhận nội dung (Q-10).
- **Độ phủ R ← §6 (đếm lại từ bảng §2.2):** **10/15 mã R có ít nhất một kịch bản §6** — R-01 (#2), R-02 (#1, #3, #6, #7), R-03 (#4, #8), R-04 (#1, #4, #9), R-05 (#6, #7), R-06 (#9), R-07 (#5), R-10 (#1, #4), R-13 (#2, #5), R-15 (#8). **5/15 không có kịch bản nào** — R-08, R-09, R-11, R-12, R-14. *(Đính chính 2026-11-14, SF-9: bản trước ghi 7/15, bỏ sót R-10, R-13, R-15.)*

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám tài liệu) |
|---|---|---|
| `flaky-risk` | **Có** | Toàn bộ kỳ vọng phụ thuộc **thời gian và bất đồng bộ**: cửa sổ 8s / 120s (`TBCH-DOC:54-59`), job delay + queue + FCM + OS ("~8–10 giây", `:175-181`), FE đánh dấu đã đọc 1–6s chạy đua với job 8s (`:16`, `:192`), `Cache::add` theo cặp (hội thoại, người nhận), `tries=2` / `backoff=5` (`:94`), SW giữa hai profile Chrome có thể ghi đè token (`:171`) |
| `regression-scope` | **Có** | Cùng đường ống push dùng chung với mọi thông báo Workflow: `SendWorkflowPushNotificationJob`, `PushAudienceResolver`, `WorkflowPushContentBuilder`, **Service Worker dùng chung** (đổi cách đọc `tag`, `renotify`, `:97-98`, `:106`), Horizon supervisor mới (`:99`); phải giữ nguyên Omnichannel (Zalo / Facebook), `task`, thông báo hệ thống (`:32`), `support` (`:27`), chuông web |
| `cross-service-e2e` | **Có — hard gate QA** (`wiki/RISK_LANES.md:180-181`) | Luồng xuyên BE (`ChatNotificationService` → Redis queue / worker → `PerfexNotificationSyncService` → `SendWorkflowPushNotificationJob`) → **FCM (dịch vụ ngoài)** → **Service Worker FE** (`:52-80`); hợp đồng `notification.tag` BE ↔ SW là đúng chỗ lỗi cũ (`payload.collapseKey` không tồn tại ở cấp ngoài, `:106`). Khớp định nghĩa flag ở `RISK_LANES.md:175` "flow xuyên nhiều BE service (contract nhiều bên)" theo nghĩa: hợp đồng ba bên BE ↔ FCM ↔ Service Worker; phía BE chạy qua nhiều tiến trình tách rời (queue Redis, container `workflow-worker`; log của luồng được tìm ở cả `workflow-worker` và `worker-v2`, `:125-128`, `:155-157`). **Mức chạm:** chỉ một codebase BE `hrm-api`, tài liệu không viết contract API giữa nhiều service (contract queue đã có test Dev `WorkflowQueueContractTest`, `:100`) → phần QA phải verify là hợp đồng `tag` bằng E2E trình duyệt thật. **Đính chính 2026-11-14:** bản trước ghi "flag, không châm hard gate"; RISK_LANES không có trạng thái "flag bật mà không là hard gate" cho mã này. Nếu cho rằng một codebase + FCM chưa phải "nhiều BE service" thì cách ghi đúng là **tắt flag** (còn 3 flag + hard gate `security-test`, lane vẫn high-risk) — cần Hồng / parent quyết, bản này giữ flag như Phase 1 |
| `security-test` | **Có — hard gate QA** (`wiki/RISK_LANES.md:180-181`) | Tài liệu định nghĩa **ai nhận nội dung tin** theo `kind` và **mở rộng audience của `channel`** (mention-only → mọi thành viên trừ người gửi, `:26`), đồng thời **bỏ lọc presence** (`:24-26`). Push mang trích nội dung tin ra khỏi web (OS notification, FCM) nên phải test **rò rỉ**: người không phải thành viên, người đã rời / bị gỡ trong cửa sổ 8s / 120s (kiểm quyền chỉ ở `schedule()`, `deliver()` chỉ kiểm tin chưa đọc, `:53`, `:63-68` — Q-10), người gửi, liên công ty (Q-17). Khớp định nghĩa flag ở `RISK_LANES.md:173` "auth/permission/tenant-scope — cần test phân quyền + rò rỉ" ở vế **quy tắc ai được nhận nội dung + cần test rò rỉ**. **Mức chạm:** tài liệu không viết thay đổi nào về cơ chế đăng nhập / mã quyền / tenant-scope → phạm vi gate = audience + rò preview (black-box). Dev xác nhận Q-10 (không kiểm lại quyền lúc `deliver`) → thêm case negative bắt buộc, vi phạm chặn sign-off; Dev xác nhận Q-17 (cache key / token không tách công ty) → bật thêm `multi-tenant-isolation` (hard gate thứ ba). **Đính chính 2026-11-14:** bản trước ghi "flag, không châm hard gate; nâng lên hard gate nếu Q-10 / Q-17 xác nhận" |
| `data-integrity` | Không | Không tiền / tồn / số dư / migration. Bản ghi `notifications` + con trỏ đã đọc là trạng thái hiển thị, không phải dữ liệu nghiệp vụ |
| `multi-tenant-isolation` | Không (ghi chú, `watch`) | Tài liệu không có quy tắc cô lập tenant; cache key `chat:notify:window:{convId}:{staffId}` không chứa công ty (`:54`) nhưng ID hội thoại / nhân sự có thể đã duy nhất toàn hệ thống. API Workflow cùng nền có `X-Company-Id` (`NR12:371`) → Q-17 (không chặn), nâng nếu Dev xác nhận một người có nhiều công ty cùng trình duyệt / cùng token |
| `no-ac-source` | Không | §1.1 |

Số flag (ngoài `no-ac-source`): **4** (`flaky-risk`, `regression-scope`, `cross-service-e2e`, `security-test`); hard gate: **2** (`security-test`, `cross-service-e2e`) — theo `wiki/RISK_LANES.md:180-181`: "Hard gate QA (auto high-risk): `data-integrity`, `security-test`, `cross-service-e2e`, `multi-tenant-isolation`", flag đã bật thuộc danh sách này thì là hard gate. → **lane high-risk** (≥ 4 flag và có hard gate). *(Đính chính 2026-11-14: bản trước ghi 0 hard gate; lane và danh sách flag không đổi.)*

**Gate high-risk:** áp quyết định thường trực của Hồng (2026-10-30) → tiếp Phase 2–3 shift-left, `status: high-risk-confirmed`. Nếu parent không muốn áp quyết định thường trực cho feature này thì đổi thành `high-risk-pending-confirmation` và dừng hỏi user.

**Test depth:** Happy / Edge / Error phủ đủ R-01…R-15 + 9 kịch bản §6 × bốn `kind` (dm / group / channel / support) + ma trận trạng thái người nhận (đóng trình duyệt / tab khác / hội thoại khác / đúng hội thoại / tab nền / mute) × cửa sổ (8s, 120s) + security black-box (audience) + exploratory + regression tự động (Playwright candidate — GA-05) + confirm scope.

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | 9 kịch bản §6 và các quy tắc R-01…R-07 chạy trên Chrome thật, hai profile A / B (`TBCH-DOC:171`) |
| `system` | State-transition của người nhận × hội thoại: đóng trình duyệt / tab nền / hội thoại khác / đúng hội thoại; mute bật / tắt; cửa sổ mở / hết; thẻ thông báo hiện / bị thay | Bảng quyết định: `kind` × trạng thái người nhận × mute × có / không @mention × thiết bị; biên thời gian quanh 8s (tin ở giây 7, 8, 9) và quanh 120s (support) |
| `e2e` | FE ↔ BE ↔ Redis / worker ↔ FCM ↔ Service Worker | Gửi tin → popup thật; `tag = chat-conv-{id}` thay thẻ; bấm thông báo mở đúng đích (Q-06); tắt `PUSH_TYPE_WORKFLOW` thì chuông vẫn chạy |
| `security-test` (black-box) | Flag `security-test` | Người không phải thành viên, người gửi, người đã rời trong cửa sổ, người đã bị gỡ khỏi kênh, người mute không nhận; nội dung preview không lộ cho người sai; liên công ty (Q-17) |
| `regression` | `regression-scope` + high-risk | §8 HQ-1…HQ-8 |
| `exploratory` | high-risk + `flaky-risk` | Mạng chậm làm `/read` trễ > 8s (`TBCH-DOC:192`); đổi tab / thu nhỏ cửa sổ / khóa màn hình; hai tab cùng tài khoản; hai thiết bị cùng tài khoản; chế độ Do Not Disturb / Focus Assist; token FCM bị ghi đè giữa profile; tin gửi đúng ranh giới cửa sổ; tin xóa / thu hồi / chỉnh sửa trong cửa sổ; tin ảnh / file / emoji / @mention trong group và channel; spam kênh lớn |
| `perf-smoke` | `flaky-risk` do async timing + `data` queue | ĐO & GHI: thời gian gửi → popup (§6#1, #3, #6, #7), số lần nảy và số thẻ trong §6#4, `llen('queues:task-notifications')` về 0 sau §6#8 (`TBCH-DOC:164`, `:182`) |
| `a11y` | **Không bật** | Không có UI do Gopany dựng; thông báo là thành phần OS / trình duyệt. Ngoại lệ có chủ ý so với quy tắc "bắt buộc ở high-risk có UI"; chỉ ĐO & GHI văn bản tiêu đề / nội dung popup (Q-05) |

### 3.2 Skill downstream nên load

`qa-test-design` (bảng quyết định `kind` × trạng thái người nhận, biên thời gian, state-transition) · `qa-test-types` · `qa-test-data` (người dùng A / B / C, hội thoại mỗi `kind`, hội thoại mute, nhóm 10 người, hai profile Chrome) · `qa-test-case-writing` (template 15 cột, Trace = R-xx) · `qa-e2e-playwright` (candidate: Playwright cấp quyền Notification, đọc `registration.getNotifications()` để assert thẻ / `tag`) · `qa-defect` · `qa-exit-criteria` · `qa-api-test` **chỉ khi** Dev cấp endpoint gửi tin / `POST /chat/conversations/{id}/read` để điều khiển thời gian (Q-02, Q-03). Không dùng `qa-testcase-mobile` (feature web).

## 4. Ảnh hưởng chéo (rà trong In Scope)

**Bước 0 — xác định sản phẩm của các spec trùng thuật ngữ:** G027 / G028 / G029 / G003 đều thuộc module **Chat / Chăm sóc khách hàng — Zalo** (tài khoản Zalo, hội thoại Zalo; `G027:7`, `G028:7`, `G029:7`, `G003:6`), Owner BA Trân, trạng thái Draft (G003 Final). Feature này là **chat nội bộ Workflow** (`TBCH-DOC:3-8`, `:32`). → **khác sản phẩm / phạm vi**: chỉ ghi nhận và canh hồi quy, **không suy BR của chúng sang TBCH**.

| # | Tài liệu | Quan hệ | Trích | Hệ quả |
|---|---|---|---|---|
| X1 | G027 Thông báo đẩy (Web & Mobile) — Zalo | Cùng cơ chế web push + FCM + SW dùng chung nhưng khác luồng. G027 quy định: toast khi mở tab, thông báo trình duyệt khi tab nền (`G027:43-44`); gộp ~5 phút "N tin mới" (`G027:71`, `:89`); không báo trùng nhiều thiết bị (`G027:89`); mute có ngoại lệ @mention (`G027:88`) | `TBCH-DOC:32` "Omnichannel giữ nguyên" | **Hồi quy R-09 / R-10**: sau build mới, push Zalo vẫn gộp theo G027, không bị `renotify` / `tag` của TBCH tác động (Q-11). **Không** áp "gộp 5 phút" hay "mute không chặn @mention" cho TBCH. Không có logic cũ bị lật; không Q của G027 được TBCH trả lời |
| X2 | G028 Tắt / Bật thông báo hội thoại — Zalo | G028 mute có hẹn giờ, per-user (`G028:43`, `:81-86`) | TBCH `muted = 1` (`TBCH-DOC:143`) | Nguồn spec mute của chat nội bộ không có trong `tailieu/` → Q-09 (mute có hẹn giờ không; áp @mention không). Case `wiki/qa/test-cases/G028_TESTCASES.md` **không bị ảnh hưởng** (Zalo) |
| X3 | G029 Đếm tin nhắn chưa đọc — Zalo | G029 chỉ đếm tin inbound của khách, loại tin hệ thống (`G029:91`), tổng 4 cấp (`G029:94`) | TBCH truy vấn "tin chưa đọc `> lastReadMessageId` & `> seenFloor`" (`TBCH-DOC:64`) | Khác mô hình; `seenFloor` chưa định nghĩa → Q-07. Không suy BR02 / BR04 của G029 sang TBCH |
| X4 | G003 Chat — Zalo | Chữ "Telegram" ở `G003:124`, `:267` là **kênh cảnh báo vận hành nội bộ** khi gửi tin Zalo lỗi, **không liên quan** tên "kiểu Telegram" (hành vi thông báo giống app Telegram) của feature này | `TBCH-DOC:14` | Chỉ ghi để tránh nhầm; không ảnh hưởng |
| X5 | **NR-SUPPORT-01** (ticket hỗ trợ) — **cùng nền Workflow**, `kind=support` | NR12:19-20, `:23` cùng hrm-api `src/Workflow` + gopany-operation-fe-v2. NR12 FR-20 "thông báo hỗ trợ đến đúng nhóm người nhận" (`NR12:156`); BR-29: người mở / theo dõi, phụ trách, người được giao nhận **tùy sự kiện**, admin không mặc nhiên nhận (`NR12:279`); thông báo `module=SUPPORT` nằm tab "Tất cả" (`NR12:481`); mobile ngoài phạm vi (`NR12:44`) | `TBCH-DOC:27`, `:142`, `:183`: support = chỉ @mention / giao tin, 120s, giữ presence | **Có thể mâu thuẫn hoặc trùng luồng**: BR-29 (sự kiện HRM) và `CHAT_MESSAGE_CREATED` support digest có phải hai luồng khác nhau không → Q-12. TBCH trả lời **một phần** `INTAKE-SUP:217` Q-19 ("thông báo đẩy có áp cho SUPPORT không"): nếu tin trong ticket là `kind=support` thì push web có, mention / giao tin, 120s, giữ presence — **chưa xác nhận**. **Case bị ảnh hưởng** (`wiki/qa/test-cases/NR-SUPPORT-01-S1.md:75-79`): `[SUP1_45]` (mở Trung tâm thông báo, mọi kỳ vọng là phủ định "không có thông báo mới"): nếu bản ghi chuông support chỉ lưu lúc `deliver()` (`TBCH-DOC:67-69`, trễ tới 120s), case có thể **xanh giả** vì quan sát trước khi bản ghi xuất hiện. `[SUP1_44]`, `[SUP1_48]` chỉ kiểm frame WebSocket chat (không mở chuông), ảnh hưởng nếu có chỉ là frame chuông đến muộn ngoài cửa sổ 10s (suy luận, chưa có xác nhận của Dev). Cần Dev xác nhận (Q-12 d, Q-13, Q-29) trước khi chạy lại NR-SUPPORT-01. Gợi ý cho owner NR-SUPPORT-01: kiểm phủ định ở `[SUP1_45]` nên quan sát ≥ D + 30s (D = cửa sổ gom của support, mặc định 120s) |
| X6 | Các case Zalo khác (`CR-CUM-ANH`, `NR-DA-XEM-TIN-GUI`, `G032`–`G034`, `CR-LICH-SU-NHOM`) | Có nhắc "thông báo" nhưng thuộc Zalo Chat | — | Không bị ảnh hưởng trực tiếp; chỉ chạm hồi quy qua Service Worker dùng chung (Q-11) |

**Kết luận:** (1) Không có logic cũ trong `tailieu/` bị TBCH lật. (2) Không có Q đang mở nào được TBCH trả lời trọn vẹn; `INTAKE-SUP:217` Q-19 được trả lời một phần. (3) Case đã viết bị ảnh hưởng tiềm ẩn: `[SUP1_45]` (có thể xanh giả); `[SUP1_44]`, `[SUP1_48]` chỉ kiểm frame WebSocket, ảnh hưởng nếu có là frame chuông đến muộn (phụ thuộc Q-12, Q-13, Q-29). (4) Chưa tìm thấy spec BA hay test case nào khác của chat nội bộ Workflow (dm / group / channel) trong `tailieu/` hay `wiki/qa/`.

## 5. Điểm vênh (Đ-xx) — nội bộ tài liệu

| # | Điểm vênh | Chỗ A | Chỗ B | Câu |
|---|---|---|---|---|
| Đ-01 | **§6#4 "tối đa 1 popup" mâu thuẫn với cơ chế cửa sổ + `renotify`**: 5 tin trong 10s, tin sau giây 8 mở cửa sổ mới → push thứ hai | `TBCH-DOC:178` "Tối đa 1 popup, thông báo đợt sau tự thay thế thông báo trước (không xếp chồng nhiều thẻ)" | Cửa sổ 8s (`:24-26`, `:54-59`), `renotify = true` (`:78`, `:106`) ⇒ thẻ thứ hai thay thẻ đầu nhưng **vẫn nảy lại / âm thanh**; tài liệu dùng cả "popup" lẫn "thẻ" | Q-04 → GA-02 |
| Đ-02 | **"Đang mở đúng hội thoại" có ba cách mô tả** | Quy tắc 1 của §1: "đang mở đúng hội thoại" (`:16`); §6#2: "tab đang hiển thị" (`:176`) | §2: `already_read` khi người nhận "đã đọc hết (đang mở hội thoại)" (`:65-66`, `:145`) — thực chất điều kiện là **con trỏ đã đọc** (`lastReadMessageId`, `seenFloor`, `:64`), có thể đạt do đọc ở thiết bị khác. FE đánh dấu đã đọc sau 1–6s không nằm trong danh sách thay đổi (`:106-107`) | Q-07 → GA-07 |
| Đ-03 | **Rollback "về gom 2 phút" không phải rollback hành vi trước CR** | `TBCH-DOC:191` đặt `CHAT_NOTIFY_FAST_WINDOW=120` "quay về gom 2 phút" | Bỏ presence (`:24-26`, `:98`) và channel-mọi-thành-viên (`:26`, `:93`) vẫn giữ nguyên, không có cờ nào ở §4.1 / §7 tắt chúng; khóa gom `chat-conv-{id}` + `renotify` cũng không đổi | Q-15 |
| Đ-04 | **Log không thống nhất mức / hàm / nơi ghi** | §5: "mọi trường hợp … ghi log sự kiện thống nhất" (`:137`); §3.1: `SafeLog::info` tại 5 điểm thoát (`:93`) | `no_device` dùng `Log::info` (`:73`) chứ không phải `SafeLog::info` (`:56`, `:66`); §5 lệnh grep ở **hai** container `workflow-worker` và `worker-v2` (`:156-157`) mà không nói reason nào nằm ở đâu | Q-03 |
| Đ-05 | **support + presence: kịch bản §6#9 không nêu trạng thái online của người nhận** | `TBCH-DOC:183` chỉ nói "chỉ thông báo cho người được @mention / giao tin" | `support` giữ `ignorePresence = false` (`:27`, `:146`): người @mention đang **online** có thể bị lọc → log `no_device`, không push. Kết quả §6#9 phụ thuộc người nhận online hay offline | Q-12, Q-21 |
| Đ-06 | **Sai khác thời gian chờ có thể cộng dồn** | "~8–10 giây" (`:175`, `:177`, `:180-181`) | Job retry `backoff = 5s`, `tries = 2` (`:94`); queue + FCM; mặc định môi trường test chưa biết (`:117`) | Q-14 → GA-03 |

## 6. Môi trường và dữ liệu test cần có

**Môi trường:** môi trường test có **cả hai** commit — BE `2e79b11d8` (hoặc nhánh đã merge) và FE `eff1e92d0` đã build lại SW (`pnpm build:sw`, `TBCH-DOC:107`) — chưa rõ có không (Q-02). Cần **bản trước CR** (build / môi trường cũ) để chụp baseline hồi quy (R-09). HTTPS (bắt buộc cho Service Worker), Firebase project hoạt động, hạ tầng worker + Redis chạy.

**Lưu ý container / múi giờ:** lệnh `llen` ở `TBCH-DOC:162` dùng container `worker`, chỉ có ở `local` (`TBCH-DOC:127`); dev / staging / preprod / prod dùng `workflow-worker` (Q-35). Cấu hình múi giờ hai container khác nhau (`TBCH-DOC:128`: `WORKFLOW_APP_TIMEZONE=Asia/Ho_Chi_Minh` cho `workflow-worker`, "tách biệt với `worker-v2` chạy `UTC`"). Tài liệu không nói giờ trong dòng log ghi theo múi giờ nào → **nếu log ghi theo múi giờ ứng dụng** thì khi đối chiếu giờ gửi với giờ log phải quy đổi múi giờ (suy luận QA; xác nhận cùng Q-03 b).

**Trình duyệt / máy** (theo `TBCH-DOC:171`): Chrome desktop ≥ 2 profile tách biệt (A gửi, B nhận), quyền Notification đã cấp; thêm profile thứ ba (C) và một thiết bị / profile thứ hai cho B (đa thiết bị). Kiểm chế độ Do Not Disturb / Focus Assist, "đóng hẳn trình duyệt" (kết quả §6#1 phụ thuộc OS: Chrome có chạy nền hay không — QA ĐO, Q-18).

**Ma trận dữ liệu:**

| Mã | Dữ liệu | Dùng cho |
|---|---|---|
| U-A, U-B, U-C | Ba nhân sự cùng công ty; A gửi, B nhận, C là thành viên thứ ba | Mọi kịch bản; "trừ người gửi" |
| U-X | Nhân sự không thuộc nhóm / kênh | Security: người ngoài không nhận |
| U-Y | Nhân sự đã rời / bị gỡ khỏi nhóm / kênh **trong** cửa sổ | Q-10 |
| U-Z | Nhân sự công ty khác (nếu có) | Q-17 |
| CV-dm | Hội thoại riêng A–B | §6#1–#5 |
| CV-group | Nhóm A, B, C (+ nhóm 10 người cho §6#8) | §6#6, #8 |
| CV-channel-proj / CV-channel-gen | Kênh dự án và kênh chung (nhiều thành viên) | §6#7, Q-08 |
| CV-support | Hội thoại ticket hỗ trợ (`kind=support`), có người được giao | §6#9, Q-12 |
| CV-task | Hội thoại bình luận tác vụ (`kind=task`) | R-08 |
| CV-mute | Hội thoại B đã mute | §6#5, Q-09 |
| OMNI | Hội thoại Zalo / Facebook (Omnichannel) với người nhận có push | R-09 hồi quy |
| SYS | Thông báo hệ thống / tác vụ khác (ví dụ giao việc) | R-09 hồi quy |

Mỗi case ghi rõ trạng thái người nhận (đóng trình duyệt / tab nền / hội thoại khác / đúng hội thoại) và giây gửi tin. Hạn chế: một nhân sự đã mở hội thoại trong lúc test trước sẽ làm lệch con trỏ đã đọc — mỗi case nên dùng hội thoại mới hoặc dọn trước.

## 7. Black-box được vs cần Dev / quyền môi trường

| Nhóm | Black-box trên Chrome thật | Cần Dev / quyền môi trường |
|---|---|---|
| Popup có / không, thời gian, thẻ thay thế (R-01…R-07, R-10) | Quan sát popup, Notification Center, `registration.getNotifications()` (Playwright) | Build FE + BE đúng commit (Q-02) |
| Audience và rò rỉ (R-05, R-06, R-07) | Nhiều tài khoản nhìn popup / chuông | Danh sách thành viên kênh, hội thoại seed |
| **Log `chat.notify.skipped` (R-13)** — kịch bản §6#2, #5 yêu cầu `reason` | — | **Gray-box:** `docker exec worker / workflow-worker / worker-v2 … grep` (`TBCH-DOC:153-157`) cần quyền môi trường; không mặc định QA có (Q-03). Phương án thay thế: Dev cấp log / Horizon / công cụ xem |
| **Backlog queue `llen` (R-15)** — kịch bản §6#8 | — | **Gray-box:** `Redis::llen` qua `php artisan tinker` (`TBCH-DOC:162`) cần quyền (Q-03). Lệnh trong tài liệu dùng container `worker`, chỉ có ở `local` (`TBCH-DOC:127`); dev / staging / preprod / prod dùng `workflow-worker` — xem "Lưu ý container / múi giờ" ở §6 và Q-35 |
| Rollback env (R-14) | Đổi hành vi quan sát được sau reload | **Cần Dev / DevOps** đổi `.env` + reload worker (`TBCH-DOC:191-194`); QA không tự đổi (Q-15) |
| Retry `tries=2` / FCM lỗi (R-15) | — | Fault-injection: tắt FCM / đổi credential trên môi trường test (Q-16) |
| Chuông, bản ghi `notifications` (R-12) | Xem chuông / Trung tâm thông báo | Truy vấn bảng nếu muốn kiểm thời điểm lưu (Q-13) |

**Yêu cầu Dev (gom lại):** (1) môi trường test có build BE + FE đúng commit, URL, FCM project; (2) quyền đọc log container và `llen` hoặc cấp công cụ thay thế; (3) endpoint gửi tin và `POST /chat/conversations/{id}/read` (nếu muốn điều khiển timing bằng API); (4) giá trị thực `CHAT_NOTIFY_FAST_WINDOW` / `DIGEST_WINDOW` / `PUSH_TYPE_WORKFLOW` trên môi trường test; (5) cách đổi env + reload worker; (6) hội thoại seed theo `kind`; (7) định nghĩa `seenFloor`; (8) bản trước CR để chụp baseline. Thiếu (2) → phần `reason` và `llen` ghi `Blocked-env`, chỉ black-box.

## 8. Regression cần canh

> Ký hiệu hồi quy HQ-1…HQ-8 (trước ghi R1…R8, trùng trục R-01…R-15); ánh xạ 1-1 với `TP-CR-THONG-BAO-CHAT.md` §1.6.

- **HQ-1 Omnichannel (Zalo / Facebook):** push và chuông vẫn như trước build (không bỏ presence, không `chat-conv-{id}`, không cửa sổ 8s) (`TBCH-DOC:32`); so với baseline bản trước CR (G027 chỉ là tham chiếu Zalo).
- **HQ-2 Thông báo hệ thống / tác vụ khác:** giữ tức thì, `workflow-{notificationId}`, presence (`TBCH-DOC:29`); không bị `renotify` do SW mới (Q-11).
- **HQ-3 Bình luận tác vụ (`kind=task`):** không đi digest chat, log `task_conversation` (`TBCH-DOC:28`, `:141`).
- **HQ-4 `support`:** 120s, mention / giao tin, presence giữ (`TBCH-DOC:27`); khớp NR-SUPPORT-01 BR-29 (`NR12:279`) và các case `[SUP1_44]`, `[SUP1_45]`, `[SUP1_48]` (Q-12; mức ảnh hưởng từng case xem §4 X5 — nguy cơ chính là xanh giả ở `[SUP1_45]`).
- **HQ-5 Chuông và Trung tâm thông báo web:** vẫn nhận bản ghi, WebSocket; `PUSH_TYPE_WORKFLOW=false` không làm mất chuông (`TBCH-DOC:194`).
- **HQ-6 Service Worker:** đăng ký, token FCM, quyền Notification, bấm vào thông báo mở đúng đích sau khi đổi cách đọc `tag` (`TBCH-DOC:106`); thông báo cũ không còn dựa vào `payload.collapseKey`.
- **HQ-7 Queue / worker:** các queue Workflow khác (`realtime`, `goni-agent`, `task-bulk`, `automation`, …, `TBCH-DOC:125`) vẫn được tiêu thụ sau khi thêm supervisor `local`; `automation` giữ `tries=1`, `timeout=85` (`TBCH-DOC:99`).
- **HQ-8 Nhắn tin bình thường:** gửi / nhận tin trong chat nội bộ không bị chậm vì job gom; FE đánh dấu đã đọc sau 1–6s vẫn chạy (`TBCH-DOC:16`).

## 9. Câu hỏi làm rõ (Q-xx)

Nhãn: **CHẶN toàn cục** = ảnh hưởng mọi case → cần GA; **CHẶN thực thi** = thiết kế được, chưa chạy được; **MỘT PHẦN** = viết được phần suy ra từ tài liệu, phần còn lại `Chờ Q-nn`; **KHÔNG CHẶN** = QA có cách xử lý tạm. Người nhận ghi cuối tiêu đề.

### Q-01 — Tài liệu Dev có là yêu cầu nghiệm thu, hay có spec / ticket BA? Ai chốt "kiểu Telegram"?   [CHẶN toàn cục — BA / PO → GA-01]
- **Trích:** `TBCH-DOC:1-8` (tài liệu kỹ thuật & vận hành, mã tác vụ 260910002_305, không có người phụ trách BA / trạng thái); `:14-18` ba quy tắc; `:173-183` QA checklist do Dev viết.
- **Hỏi:** (a) Ticket 260910002_305 có mô tả yêu cầu / AC của BA không (QA không truy cập được)? (b) Ba quy tắc §1 và 9 kịch bản §6 có phải điều BA / PO muốn, hay chỉ là mô tả cách Dev code? (c) Có điểm nào "kiểu Telegram" mà tài liệu chưa nói (ví dụ nút trả lời nhanh trong thông báo, nhóm thông báo theo hội thoại, tắt âm)?
- **Ảnh hưởng:** mọi Expected. **QA tạm:** GA-01.

### Q-02 — Môi trường nào có đủ build BE + FE của tác vụ này; có bản trước CR để chụp baseline không?   [CHẶN thực thi (không chặn thiết kế) — Dev]
- **Trích:** BE: nhánh `cr/260910002_305/chientv`, Merge Request ở dạng "new" (`TBCH-DOC:4-7`); FE: "Commit local" (`TBCH-DOC:8`); SW phải build lại (`TBCH-DOC:107`).
- **Hỏi:** (a) Nhánh BE / FE đã merge vào `dev` / staging chưa; URL, Firebase project, tài khoản test? (b) Có môi trường chạy **bản trước CR** song song để đối chiếu (R-09, hồi quy)? (c) `CHAT_NOTIFY_FAST_WINDOW`, `CHAT_NOTIFY_DIGEST_WINDOW`, `PUSH_TYPE_WORKFLOW` hiện đặt bao nhiêu trên môi trường test (`TBCH-DOC:117`, `:120`, `:194`)?
- **Ảnh hưởng:** thực thi mọi case. **QA tạm:** thiết kế bình thường; thực thi `Blocked (Chờ Q-02)`. Chưa có GA.

### Q-03 — QA có quyền đọc log container và `Redis::llen` không; log nằm container nào?   [MỘT PHẦN — Dev / DevOps → GA-05]
- **Trích:** `TBCH-DOC:150-164` (lệnh `docker exec worker | workflow-worker | worker-v2 …`, `tinker`); §6#2, #5, #8 yêu cầu `reason` / `llen` (`:176`, `:179`, `:182`); Đ-04 (`Log::info` vs `SafeLog::info`).
- **Hỏi:** (a) QA được cấp quyền `docker exec` / tinker trên môi trường test, hay Dev cấp phương án khác (Horizon dashboard, log tập trung)? (b) Mỗi `reason` ghi ở container nào (`workflow-worker` hay `worker-v2`)? (c) `no_device` ghi bằng `Log::info` thay `SafeLog::info` có làm log nằm kênh khác / mức khác không?
- **Ảnh hưởng:** R-13, phần `reason` của §6#2, #5; `llen` §6#8, R-15. **QA tạm:** GA-05 — assert popup có / không (black-box); `reason` và `llen` ghi `Blocked-env` tới khi có quyền.

### Q-04 — §6#4 "tối đa 1 popup": đếm popup (nảy lên / âm thanh) hay đếm thẻ trong Notification Center?   [CHẶN nhóm R-03 — BA / Dev → GA-02]
- **Trích:** Đ-01; `TBCH-DOC:18`, `:76-78`, `:106`, `:178`, `:182`.
- **Hỏi:** (a) A gửi 5 tin trong 10s: tin ở giây 0 mở cửa sổ đến giây 8; tin sau giây 8 mở cửa sổ mới ⇒ có **hai** lần đẩy, thẻ thứ hai thay thẻ thứ nhất và `renotify=true` làm nó nảy lại. Đó là hành vi đúng? (b) "Tối đa 1 popup" nghĩa là gì chính xác (tối đa 1 thẻ cuối cùng hay 1 lần nảy)? (c) Thẻ thứ hai chứa nội dung gì (tin cuối, tổng "N tin mới", tin đầu — xem Q-05)?
- **Ảnh hưởng:** case R-03 / R-04 liên tục; §6#4, #8. **QA tạm:** GA-02 — assert **số thẻ ≤ 1 cho mỗi hội thoại** tại mọi thời điểm; số lần nảy / âm thanh `Chờ Q-04`.

### Q-05 — Nội dung push là gì (tiêu đề, nội dung, người gửi, preview, "N tin mới"); loại tin nào kích hoạt?   [CHẶN nhóm nội dung R-10 — BA / Dev]
- **Trích:** `TBCH-DOC:62-63` (`deliver(convId, recipientStaffId, firstMessageId)`), `:75` (`build(..., event, redirectId)`), `:93` — không mô tả nội dung thông báo; không nói loại tin kích hoạt.
- **Hỏi:** (a) Tiêu đề / nội dung / ảnh đại diện của popup: tên hội thoại, tên người gửi (group / channel), trích nội dung (cắt bao nhiêu ký tự, HTML, emoji)? (b) Gom nhiều tin trong cửa sổ: popup hiển thị tin đầu (`firstMessageId`), tin cuối hay "N tin mới"? (c) Tin ảnh / file / sticker / tin hệ thống (thêm thành viên…) / tin sửa / thu hồi có kích hoạt push không?
- **Ảnh hưởng:** case nội dung popup của mọi `kind`. **QA tạm:** assert có / không popup; nội dung `Chờ Q-05`, chép nội dung thực tế vào Note.

### Q-06 — Bấm vào thông báo: mở đâu, có đánh dấu đã đọc không?   [MỘT PHẦN — BA / Dev]
- **Trích:** `TBCH-DOC:70` (`redirectId = convId`) — tài liệu không có kịch bản "bấm thông báo".
- **Hỏi:** (a) Bấm popup mở đúng hội thoại `{convId}` trong tab đã có hay tab mới / focus tab cũ? (b) Hội thoại support / channel / group mở tại tin nào (đầu thông báo / cuối)? (c) Tự đánh dấu đã đọc không?
- **Ảnh hưởng:** E2E R-10. **QA tạm:** ĐO & GHI đích khi bấm; không Pass / Fail.

### Q-07 — "Đang mở đúng hội thoại" là điều kiện gì; `seenFloor` là gì; FE đánh dấu đã đọc 1–6s có sẵn hay mới?   [MỘT PHẦN — Dev → GA-07]
- **Trích:** Đ-02; `TBCH-DOC:16`, `:64-66`, `:145`, `:176`, `:192`; FE chỉ liệt kê thay đổi SW (`:106-107`).
- **Hỏi:** (a) Điều kiện FE gửi `POST /read`: tab hiển thị? cửa sổ focus? hội thoại đang chọn? sau chính xác bao lâu (1–6s tính từ đâu)? (b) Tab đang ở **nền** nhưng đang chọn hội thoại, hoặc cửa sổ hiển thị nhưng không focus: có đẩy không? (c) `seenFloor` và `lastReadMessageId` là gì; `already_read` có xảy ra khi đọc ở thiết bị / tab khác? (d) Đánh dấu đã đọc có sẵn từ trước CR không (không nằm trong danh sách thay đổi)?
- **Ảnh hưởng:** R-01 (biên). **QA tạm:** GA-07 — "đang mở" = tab hiển thị + cửa sổ focus + hội thoại đang chọn; các trạng thái khác ĐO & GHI.

### Q-08 — `channel`: thành viên là ai, quy mô tối đa, và @mention còn ý nghĩa gì khi mọi người đều được báo?   [MỘT PHẦN — BA / PO]
- **Trích:** `TBCH-DOC:26` "Kênh dự án / chung … Chỉ @mention/giao tin → Mọi thành viên trừ người gửi"; `:181`; rollback "thông báo kênh/nhóm quá dồn dập" (`:191`).
- **Hỏi:** (a) "Thành viên" của kênh chung = mọi nhân sự công ty hay chỉ người đã tham gia / ghim kênh? (b) Có giới hạn quy mô (kênh hàng trăm người → push hàng loạt)? (c) @mention trong channel có phân biệt gì (nội dung, ưu tiên, mute) so với tin thường?
- **Ảnh hưởng:** R-05 channel, security (audience), perf. **QA tạm:** theo `TBCH-DOC:26`: mọi thành viên (theo danh sách kênh hiển thị trong web) trừ người gửi; quy mô lớn ĐO & GHI.

### Q-09 — Tắt tiếng chat nội bộ: có hẹn giờ không; áp cả @mention không; điều gì xảy ra nếu bật mute trong lúc cửa sổ đang mở?   [MỘT PHẦN — BA / Dev → GA-06]
- **Trích:** `TBCH-DOC:53`, `:143` (`muted = 1`, kiểm ở `schedule()`); `:63-68` (`deliver()` không kiểm mute); X2 (G028 là spec Zalo, không suy sang).
- **Hỏi:** (a) Mute của hội thoại nội bộ có hẹn giờ / vô thời hạn như G028 không, spec mute nằm ở đâu? (b) Mute có chặn cả @mention / giao tin không (G027:88 là ngoại lệ **của Zalo**)? (c) B bật mute **sau** khi cửa sổ đã mở (giây 3) nhưng **trước** giây 8: vẫn đẩy?
- **Ảnh hưởng:** R-07. **QA tạm:** GA-06 — mute chặn mọi tin kể cả @mention (`TBCH-DOC:143` không ghi ngoại lệ); ca (c) ĐO & GHI.

### Q-10 — Người nhận thay đổi trạng thái trong cửa sổ 8s / 120s: rời nhóm, bị gỡ khỏi kênh, tin bị xóa / thu hồi / sửa; `deliver()` có kiểm lại quyền?   [MỘT PHẦN — Dev; bảo mật]
- **Trích:** `TBCH-DOC:53` (lọc đối tượng, muted lúc `schedule()`), `:63-68` (`deliver()` chỉ truy vấn tin chưa đọc), `:54` (job gom theo cặp convId, staffId).
- **Hỏi:** (a) Khi job chạy, có kiểm lại người nhận còn là thành viên / còn quyền xem? (b) Tin đã xóa / thu hồi / sửa trong cửa sổ: popup hiển thị tin cũ hay không báo? (c) Nhân sự bị vô hiệu hóa / đăng xuất trong cửa sổ?
- **Ảnh hưởng:** security (rò preview), case U-Y. **QA tạm:** viết case, assert bất biến "người không còn quyền không nhận nội dung"; vi phạm = bug cao. Nếu Dev xác nhận không kiểm lại → thêm case negative bắt buộc và coi là chặn sign-off (hard gate `security-test` đã khai ở §3).

### Q-11 — Service Worker dùng chung: các push khác (Omnichannel, tác vụ, nhắc hẹn, support) có `notification.tag` không; `renotify` có lan sang chúng?   [MỘT PHẦN — Dev]
- **Trích:** `TBCH-DOC:106` (SW đọc `payload.notification?.tag`, `renotify = Boolean(tag)` thay cho `payload.collapseKey` "không tồn tại ở cấp ngoài"); `:32`, `:29`, `:95` (`workflow-{notificationId}` giữ nguyên).
- **Hỏi:** (a) Trước CR, SW không đặt `tag` nào (vì `collapseKey` không tồn tại ở cấp ngoài) — nay các push **không phải chat** có `notification.tag` (ví dụ `workflow-{id}`) khiến SW đặt `tag` + `renotify` cho chúng không? (b) Nếu có, "hoàn toàn giữ nguyên" (`:32`) còn đúng? (c) Push Zalo / Omnichannel đi qua cùng SW và token?
- **Ảnh hưởng:** R-09, R-10, hồi quy HQ-1…HQ-3, HQ-6. **QA tạm:** so với baseline bản trước CR (Q-02); lệch = log nghi ngờ, chờ trả lời.

### Q-12 — `support`: có cùng luồng với thông báo ticket của NR-SUPPORT-01 không; "giao tin" nghĩa là gì; người @mention đang online có nhận push?   [MỘT PHẦN — Dev / BA → liên quan INTAKE-SUP Q-19]
- **Trích:** `TBCH-DOC:27`, `:142`, `:146`, `:183`; Đ-05; `NR12:156` (FR-20), `NR12:279` (BR-29), `NR12:481`; `INTAKE-SUP:217` (Q-19); `NR-SUPPORT-01-S1.md:75-79` (`[SUP1_44]`, `[SUP1_45]`, `[SUP1_48]`).
- **Hỏi:** (a) Tin nhắn trong hội thoại ticket (`kind=support`) đi qua `CHAT_MESSAGE_CREATED` → digest 120s, hay thông báo ticket của NR-SUPPORT-01 là luồng sự kiện khác (người mở / theo dõi / phụ trách / người được giao)? Cả hai cùng phát? (b) "@mention hoặc giao tin" — "giao tin" là gì (assign ticket / assign message)? (c) Presence giữ nguyên: người được @mention đang online (bất kỳ nơi nào) có nhận push? (định nghĩa "online" hỏi riêng ở Q-21) (d) Bản ghi chuông của support có độ trễ 120s do chỉ lưu lúc `deliver()` (ảnh hưởng `[SUP1_44]` / `[SUP1_45]` / `[SUP1_48]`; mức ảnh hưởng từng case xem §4 X5)?
- **Ảnh hưởng:** R-06, §6#9, hồi quy HQ-4; case NR-SUPPORT-01. **QA tạm:** theo `TBCH-DOC:27`; ghi trạng thái online / offline của người nhận trong mỗi case; ca (a), (d) `Chờ Q-12`.

### Q-13 — Chuông / Trung tâm thông báo cho tin chat: lưu lúc nào, nằm tab nào; khi đang mở tab Gopany thì nhận toast trong trang hay thông báo OS (qua Service Worker)?   [MỘT PHẦN — Dev / BA]
- **Trích:** `TBCH-DOC:67-69` (lưu `notifications` + WebSocket chỉ khi còn tin chưa đọc — sau cửa sổ), `:65-66` (đã đọc thì thoát, không lưu), `:194`; `NR12:481` (support nằm tab "Tất cả"); `INTAKE-SUP:217` (G022 4 tab, Zalo).
- **Hỏi:** (a) Bản ghi chuông / số chuông chỉ xuất hiện **sau** 8s / 120s (so với trước CR là 120s cho mọi kind)? (b) Hội thoại đã đọc kịp (`already_read`) sẽ không có bản ghi chuông nào, đúng ý? (c) Tin chat nằm ở tab nào của Trung tâm thông báo? (d) Khi tab Gopany đang mở nhưng ở hội thoại khác, FE có toast riêng ngoài OS popup (kịch bản §6#3 nói "popup")? (e) Khi tab Gopany đang hiển thị (ở hội thoại khác / màn khác, §6#3), thông báo đến từ Service Worker (popup OS, có `tag` / `renotify`) hay từ handler `onMessage` trong trang (toast)? Thay đổi FE chỉ nằm ở Service Worker (`TBCH-DOC:106-107`), nên đường foreground có thể không bị tác động. Nếu hai đường tách nhau thì Expected §6#3 "popup" phải ghi rõ hình thức.
- **Ảnh hưởng:** R-12; R-02 (§6#3, hình thức thông báo khi tab đang hiển thị). **QA tạm:** ĐO & GHI thời điểm bản ghi chuông, tab hiển thị; không Pass / Fail. ĐO & GHI hình thức thông báo (OS / in-app); không Fail theo hình thức tới khi (d)/(e) chốt. Số bản ghi chuông khi gom nhiều tin: xem Q-29.

### Q-14 — Ngưỡng thời gian pass / fail của "~8–10 giây" và "nhanh chóng / vài giây"?   [KHÔNG CHẶN — Dev / BA → GA-03]
- **Trích:** Đ-06; `TBCH-DOC:94`, `:164`, `:175`, `:177`, `:180-182`.
- **Hỏi:** (a) Cận trên chấp nhận được (10s? 15s?) khi có queue + FCM + `backoff=5`? (b) §6#8 "`llen` nhanh chóng về 0" và `:164` "vài giây" — mấy giây? (c) Giá trị `CHAT_NOTIFY_FAST_WINDOW` thực trên môi trường test (Q-02).
- **Ảnh hưởng:** §6#1, #3, #6, #7, #8; perf-smoke. **QA tạm:** GA-03.

### Q-15 — Rollback: có cách đảo bỏ presence và channel-mọi-thành-viên không; QA có được đổi env và reload worker?   [MỘT PHẦN — Dev / DevOps]
- **Trích:** Đ-03; `TBCH-DOC:187-194`, `:113-121`.
- **Hỏi:** (a) `CHAT_NOTIFY_FAST_WINDOW=120` chỉ đổi cửa sổ — bỏ presence và channel-mọi-thành-viên vẫn bật; có cờ tắt hai thay đổi này không? (b) Đổi env có hiệu lực ngay khi reload worker hay phải xoá config cache; khóa cửa sổ đã tồn tại với TTL cũ thì sao? (c) QA có được đổi `.env` và reload worker trên môi trường test, hay Dev thực hiện? (d) `PUSH_TYPE_WORKFLOW=false` tắt cả push chat và push tác vụ (chuông vẫn chạy)?
- **Ảnh hưởng:** R-14. **QA tạm:** viết case rollback; thực thi `Blocked-env (Chờ Q-15)` nếu không có quyền; kỳ vọng "đảo hành vi trước CR" `Chờ Q-15`.

### Q-16 — Retry job (`tries=2`, `backoff=5`): push đã gửi nhưng job lỗi → có gửi lặp; QA tạo lỗi FCM bằng cách nào?   [KHÔNG CHẶN — Dev]
- **Trích:** `TBCH-DOC:94`, `:97`.
- **Hỏi:** (a) Job chạy lại có idempotent (cùng `tag` thay thẻ, nhưng `renotify` nảy lại)? (b) Môi trường test có cách làm FCM lỗi tạm thời (đổi credential, chặn mạng worker)?
- **Ảnh hưởng:** R-15. **QA tạm:** case `Blocked-env`; ĐO & GHI. Retry nào chạy (job gom hay `scheduleRetry` của job push) và bản ghi chuông lần hai: hỏi riêng ở Q-32.

### Q-17 — Đa công ty: cache key / token / push có tách theo công ty không; một người thuộc nhiều công ty cùng trình duyệt?   [KHÔNG CHẶN — Dev]
- **Trích:** `TBCH-DOC:54` (key `chat:notify:window:{convId}:{staffId}` không có công ty); `NR12:371` (Workflow API dùng `X-Company-Id`).
- **Hỏi:** (a) ID hội thoại và `staffId` có duy nhất toàn hệ thống? (b) Người dùng ở hai công ty trên cùng profile Chrome: một token FCM chung, push của công ty khác hiển thị thế nào? (c) Preview có thể lộ sang công ty khác?
- **Ảnh hưởng:** security / multi-tenant (`watch`). **QA tạm:** case U-Z nếu có dữ liệu; ĐO & GHI.

### Q-18 — Phạm vi trình duyệt / OS / quyền Notification cần nghiệm thu; "đóng hẳn trình duyệt" mong đợi thế nào?   [KHÔNG CHẶN — BA / Dev → GA-04]
- **Trích:** `TBCH-DOC:171` (Chrome, hai profile, quyền Notification); §6#1 `:175` (đóng hẳn trình duyệt vẫn nhận).
- **Hỏi:** (a) Chỉ Chrome desktop (Windows / macOS) hay cả Edge / Firefox / Safari / Chrome Android? (b) §6#1 áp cho OS nào (trình duyệt có chạy nền), kỳ vọng khi trình duyệt không chạy nền? (c) Quyền Notification bị từ chối / chưa hỏi: hành vi? (d) Có yêu cầu mobile app Gopany không (tài liệu chỉ web)?
- **Ảnh hưởng:** §6#1, matrix thiết bị. **QA tạm:** GA-04.

> **Q-19…Q-35 — bổ sung 2026-11-14 (phát sinh ở Phase 2–3).** Nguồn: Q-19, Q-20 từ plan `TP-CR-THONG-BAO-CHAT.md` §3.7; Q-21…Q-29 từ mục "Q tạm" của part P1 / P2; Q-30…Q-35 từ mục "Q mới (P3)" của part P3. Case liên quan của từng câu: xem `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md` § Câu hỏi cần chốt.

### Q-19 — Ai seed hội thoại theo `kind`, ≥ 3 cặp dm, nhóm 10 người có 7 thành viên không thiết bị (§6#8); cách dọn con trỏ đã đọc giữa các case?   [CHẶN thực thi một phần — Dev → GA-10]
- **Trích:** `TBCH-DOC:54` (cửa sổ theo cặp `(convId, staffId)`), `:64` (con trỏ đã đọc), `:182` (§6#8 nhóm 10 người); plan §3.7.
- **Hỏi:** (a) Dev seed được CV-dm (≥ 3 cặp), CV-group, CV-group10 (7 thành viên không thiết bị), CV-channel, CV-support, CV-task, CV-mute không? (b) Có công cụ reset con trỏ đã đọc / xoá lịch sử hội thoại không? (c) Có endpoint gửi tin để 7 thành viên "nhắn" trong §6#8 không?
- **Ảnh hưởng:** mọi case timing; §6#8 (R-15). **QA tạm:** tạo tay; hội thoại mới mỗi lượt; §6#8 chỉ 2–3 người gửi thật.

### Q-20 — Playwright dùng Chrome thật + FCM thật có chạy được trên môi trường test không; FCM project test có tách production không?   [KHÔNG CHẶN — Dev → GA-11]
- **Trích:** `TBCH-DOC:49-50` (FCM, Service Worker), `:171` (hai profile Chrome, token FCM); plan §3.7.
- **Hỏi:** (a) FCM project của môi trường test là project nào, tách production không? (b) Playwright `channel:'chrome'` + `launchPersistentContext` chạy được trên môi trường test không?
- **Ảnh hưởng:** automation candidate; nếu dùng chung FCM project với production thì thông báo test có thể tới người thật. **QA tạm:** thủ công toàn bộ; AUTO chỉ là candidate (GA-11).

### Q-21 — "Online" / presence toàn cục được định nghĩa thế nào?   [MỘT PHẦN — Dev → mở rộng Q-12 (c), Đ-05]
- **Trích:** `TBCH-DOC:17`, `:22`, `:24-27`, `:29`, `:98`, `:146`.
- **Hỏi:** (a) WebSocket còn mở có tính là online? (b) Tab Gopany ở nền có tính là online? (c) Không hoạt động bao lâu thì chuyển offline? (d) Đang gõ / thao tác ở hội thoại khác có tính là online?
- **Ảnh hưởng:** dựng trạng thái online / offline cho `support` (R-06), `task` (R-08), thông báo hệ thống (R-09). **QA tạm:** "đóng hết tab Gopany" = offline, "tab Gopany mở ở màn khác" = online; ghi Note.

### Q-22 — Mốc 0 của cửa sổ gom tính từ đâu?   [KHÔNG CHẶN — Dev → GA-08]
- **Trích:** `TBCH-DOC:52-59`, `:61-63`.
- **Hỏi:** Mốc 0 là lúc tin được tạo (`createdAt`), lúc `schedule()` chạy, hay lúc dispatch job?
- **Ảnh hưởng:** biên 7,8–8,2s (R-04) và ngưỡng "sớm" của GA-08. **QA tạm:** GA-08 (mốc đo và dung sai ±0,5s theo plan §1.5).

### Q-23 — Thẻ thông báo đang hiện có tự đóng khi người nhận mở đúng hội thoại / đọc hết không?   [KHÔNG CHẶN — Dev / BA]
- **Trích:** `TBCH-DOC:18`, `:76-78`, `:106-107` (tài liệu chỉ nói thay thẻ theo `tag`, không nói đóng thẻ khi đã đọc).
- **Hỏi:** Thẻ đang hiện có tự đóng khi người nhận mở đúng hội thoại / đọc hết (kiểu Telegram) không?
- **Ảnh hưởng:** quy trình dọn thẻ giữa các case (GA-09). **QA tạm:** ĐO & GHI; xoá thẻ cũ bằng tay trước mỗi lượt.

### Q-24 — Chat nội bộ có thao tác gỡ thành viên / tự rời nhóm-kênh không; ai được làm; kênh chung có cho rời không?   [CHẶN thực thi — Dev / BA]
- **Trích:** `TBCH-DOC:26`, `:53`, `:63-68`.
- **Hỏi:** (a) Có thao tác "gỡ thành viên khỏi nhóm / kênh" và "tự rời nhóm / kênh" trên giao diện không? (b) Ai được thao tác? (c) Kênh chung có cho rời không? (d) Nếu không có thao tác UI, Dev gỡ bằng công cụ được không?
- **Ảnh hưởng:** dựng người không còn quyền trong cửa sổ (U-Y; security, Q-10). **QA tạm:** viết đủ bước; không có thao tác UI thì nhờ Dev gỡ bằng công cụ, thiếu → `Blocked`.

### Q-25 — `support`: @mention người ngoài hội thoại, tự mention; `schedule()` có kiểm người được mention là thành viên không?   [KHÔNG CHẶN (security) — Dev]
- **Trích:** `TBCH-DOC:27`, `:53`, `:142`.
- **Hỏi:** (a) Có @mention được nhân sự không thuộc hội thoại `support` không? (b) Người gửi @mention chính mình có nhận không? (c) `schedule()` có kiểm người được @mention là thành viên hội thoại không?
- **Ảnh hưởng:** R-06, security (audience). **QA tạm:** ĐO & GHI; nếu người ngoài hội thoại nhận được nội dung → defect Cao, chặn sign-off (hard gate `security-test` đã khai ở §3).

### Q-26 — Luật thông báo bình luận tác vụ (`kind=task`): ai nhận, tức thì hay gom, có push web không?   [MỘT PHẦN — BA / Dev]
- **Trích:** `TBCH-DOC:28` ("Theo luật bình luận tác vụ (bỏ qua luồng chat digest)"), `:141`.
- **Hỏi:** (a) Ai nhận thông báo bình luận tác vụ? (b) Tức thì hay gom? (c) Có push web không, hình thức thẻ thế nào?
- **Ảnh hưởng:** R-08, hồi quy HQ-3. **QA tạm:** chỉ assert "không đi digest chat"; phần còn lại ĐO & GHI.

### Q-27 — Tắt tiếng lưu theo tài khoản hay theo thiết bị / trình duyệt?   [KHÔNG CHẶN — Dev]
- **Trích:** `TBCH-DOC:143` (`muted = 1` thuộc người nhận, không nói phạm vi).
- **Hỏi:** Mute áp cho mọi thiết bị của tài khoản hay chỉ thiết bị / trình duyệt đã bật?
- **Ảnh hưởng:** R-07 (đa thiết bị). **QA tạm:** ĐO & GHI.

### Q-28 — Dựng sự kiện Omnichannel trên môi trường test bằng cách nào, ai nhận push; có bản trước CR để chụp baseline không?   [CHẶN thực thi — Dev → liên quan Q-02 (b)]
- **Trích:** `TBCH-DOC:29`, `:32`.
- **Hỏi:** (a) Dựng sự kiện Omnichannel (tin khách Zalo / Facebook) trên môi trường test bằng cách nào? (b) Ai nhận push của hội thoại đó (nhân viên được gán hay mọi người)? (c) Có bản trước CR chạy song song để chụp baseline không (Q-02 b)?
- **Ảnh hưởng:** R-09, hồi quy HQ-1. **QA tạm:** viết đủ bước; thiếu → `Blocked`.

### Q-29 — Nhiều tin trong một cửa sổ: một bản ghi chuông digest hay mỗi tin một bản ghi; nội dung bản ghi?   [KHÔNG CHẶN — BA / Dev → bổ sung Q-13, Q-05 (b)]
- **Trích:** `TBCH-DOC:62-63`, `:67-69`.
- **Hỏi:** (a) Nhiều tin trong cùng cửa sổ tạo một bản ghi chuông hay mỗi tin một bản ghi? (b) Nội dung bản ghi nói tin đầu (`firstMessageId`), tin cuối hay "N tin mới"?
- **Ảnh hưởng:** R-12; NR-SUPPORT-01 (§4 X5). **QA tạm:** ĐO & GHI.

### Q-30 — Dòng log `chat.notify.skipped` ngoài `reason` còn trường nào; văn bản hay JSON; `SafeLog` che gì?   [KHÔNG CHẶN — Dev]
- **Trích:** `TBCH-DOC:56`, `:66`, `:73`, `:137` (tài liệu chỉ nói "kèm trường `reason`").
- **Hỏi:** (a) Ngoài `reason` còn ghi trường nào (hội thoại, người nhận, tin, `kind`)? (b) Dạng văn bản hay JSON? (c) `SafeLog` che dữ liệu nào?
- **Ảnh hưởng:** R-13. **QA tạm:** nhóm A chỉ assert sự kiện + `reason` + giờ; trường còn lại `Chờ Q-30`. "Log không chứa nội dung tin" là bất biến QA tự suy (tài liệu không nói, ý (c) chưa có trả lời) → chỉ kiểm ở nhóm B (ĐO & GHI), không là tiêu chí Pass / Fail của nhóm A (theo MF-1 của review 2026-11-14).

### Q-31 — "Thiết bị push đang bật" nghĩa là gì?   [KHÔNG CHẶN — Dev]
- **Trích:** `TBCH-DOC:72-74`, `:146`.
- **Hỏi:** (a) Token đăng ký khi nào (đăng nhập, cấp quyền Notification)? (b) Đăng xuất / thu hồi quyền / token hết hạn có xoá token, làm danh sách thiết bị rỗng không? (c) Một tài khoản nhiều profile là nhiều token?
- **Ảnh hưởng:** R-11; cách dựng "người nhận không có thiết bị" (kể cả 7 thành viên của §6#8, Q-19). **QA tạm:** ĐO & GHI; xác nhận cách dựng với Dev trước khi chạy case `no_device`.

### Q-32 — Khi FCM lỗi, retry nào chạy; job gom chạy lại có lưu bản ghi chuông lần hai không?   [KHÔNG CHẶN — Dev → mở rộng Q-16]
- **Trích:** `TBCH-DOC:94` (job gom `tries=2`, `backoff=5`), `:97` (`scheduleRetry` của job push).
- **Hỏi:** (a) Khi FCM lỗi tạm thời, retry nào chạy: job gom `SendChatDigestNotificationJob` hay `scheduleRetry` của `SendWorkflowPushNotificationJob`? (b) Số lần, khoảng cách? (c) Job gom chạy lại có làm `deliver()` lưu bản ghi chuông lần hai không?
- **Ảnh hưởng:** R-15, R-12. **QA tạm:** thời điểm / cơ chế `Chờ Q-32`; phần "thông báo không bị mất" vẫn assert.

### Q-33 — Ngưỡng lô tràn (`overflow`) của job push là bao nhiêu; dựng trên môi trường test bằng cách nào?   [CHẶN thực thi — Dev]
- **Trích:** `TBCH-DOC:97` (`event`, `redirectId`, `ignorePresence` được chuyển xuống lô tràn; không nêu ngưỡng).
- **Hỏi:** (a) Ngưỡng số thiết bị mỗi lô là bao nhiêu? (b) Dựng trên môi trường test bằng cách nào (đổi cấu hình, seed thiết bị)?
- **Ảnh hưởng:** R-15 (case lô tràn). **QA tạm:** viết đủ bước; thiếu → `Blocked-env`.

### Q-34 — Service Worker cập nhật thế nào sau khi deploy FE?   [KHÔNG CHẶN — Dev / FE]
- **Trích:** `TBCH-DOC:106-107`.
- **Hỏi:** (a) Có `skipWaiting` / `clients.claim` không; cập nhật khi điều hướng hay sau 24 giờ? (b) Người đang mở web còn Service Worker cũ trong bao lâu? (c) Khi đó thẻ có xếp chồng (lỗi cũ `payload.collapseKey`) không?
- **Ảnh hưởng:** R-10, hồi quy HQ-6. **QA tạm:** `Blocked-env` nếu không giữ được profile có Service Worker cũ.

### Q-35 — `llen('queues:task-notifications')` có đếm job gom đang `delay` không; dev / staging chạy lệnh ở container nào?   [KHÔNG CHẶN — Dev]
- **Trích:** `TBCH-DOC:58` (job gom dispatch với `delay = ttl`), `:127-131`, `:162-164`.
- **Hỏi:** (a) `Redis::llen('queues:task-notifications')` có đếm cả job gom đang `delay` không? Nếu không thì "về 0" chưa chứng minh mọi job đã chạy — khi đó tên khoá chứa job trì hoãn là gì và đọc số job còn chờ bằng cách nào? (Đây là suy luận của QA về cách hàng đợi Redis của Laravel lưu job trì hoãn; tài liệu không nói, cần Dev xác nhận.) (b) Lệnh ở `TBCH-DOC:162` dùng container `worker`, chỉ có ở `local` (`TBCH-DOC:127`); trên dev / staging chạy ở container nào?
- **Ảnh hưởng:** R-15, §6#8, GA-03 (`llen` về 0); lưu ý container ở §6. **QA tạm:** giữ Expected "`llen` về 0" theo tài liệu, không đổi kết luận khi chưa trả lời; ghi container thực dùng vào Note.

## 10. Giả định minh bạch đề xuất (GA-xx)

Mỗi case dùng giả định ghi câu điều kiện ở cột Note.

- **GA-01 (Q-01):** `TBCH-DOC` §1 + §2 + §5 + §6 = **yêu cầu hiệu lực để test đối chiếu**; kết quả "Pass" nghĩa là *đúng như tài liệu Dev mô tả*, không khẳng định đúng nghiệp vụ. Khi BA / PO chốt khác → đổi Expected, không đổi luồng case.
- **GA-02 (Q-04):** Kiểm "không xếp chồng" bằng **số thẻ thông báo của một hội thoại ≤ 1** (Notification Center / `registration.getNotifications()` lọc `tag = chat-conv-{id}`) tại mọi thời điểm. **Số lần nảy / âm thanh** khi thẻ bị thay: ĐO & GHI, `Chờ Q-04`. §6#4 không assert "đúng 1 popup" tới khi chốt.
- **GA-03 (Q-14):** Push chat dm / group / channel đến trong khoảng ~8–10s kể từ khi gửi là đạt theo §6; **đến sớm hơn 8s** = Fail (vi phạm cửa sổ); **trễ hơn 10s** = ĐO & GHI, mở defect mức Thấp nếu lặp lại; không Fail cứng tới khi Q-14 chốt. `llen` về 0 trong 10s sau khi ngừng nhắn = đạt, trễ hơn ĐO & GHI.
- **GA-04 (Q-18):** Phạm vi nghiệm thu = **Chrome desktop**, hai profile tách biệt, HTTPS, quyền Notification đã cấp (`TBCH-DOC:171`). Trình duyệt khác, mobile, "đóng hẳn trình duyệt" theo OS: ĐO & GHI.
- **GA-05 (Q-03):** Khi chưa có quyền gray-box, phần kiểm `reason` log và `llen` ghi `Blocked-env`; case vẫn viết đủ; phần popup có / không vẫn chạy được. Regression E2E đánh dấu `Automation candidate` (Playwright), chưa viết mã.
- **GA-06 (Q-09):** Mute (`muted = 1`) chặn **mọi** tin của hội thoại kể cả @mention (`TBCH-DOC:143` không ghi ngoại lệ); ca bật mute giữa cửa sổ ĐO & GHI.
- **GA-07 (Q-07):** "Đang mở đúng hội thoại" = tab hiển thị + cửa sổ focus + hội thoại đang chọn, giữ ≥ 6s (`TBCH-DOC:16`, `:176`); tab nền / mất focus / mở ở thiết bị khác: ĐO & GHI, không Pass / Fail.
- **GA-08…GA-11 (plan `TP-CR-THONG-BAO-CHAT.md` §1.5, giả định phát sinh ở Phase 2):** GA-08 cách đo và dung sai ±0,5s (liên quan Q-22); GA-09 âm tính quan sát ≥ 30s, lặp ≥ 3 lần; GA-10 cách ly cửa sổ giữa các case (liên quan Q-19); GA-11 automation chỉ assert phần quan sát được trong trang (liên quan Q-20). Chi tiết ở plan.

## 11. Rủi ro

| # | Rủi ro | Mức | Ứng phó |
|---|---|---|---|
| RK-01 | **Test đối chiếu với tài liệu Dev**, không có yêu cầu BA — Pass chỉ chứng minh "đúng như đã code" | Cao | Q-01, GA-01; ghi rõ trong plan / báo cáo |
| RK-02 | **Chưa có build để test** (MR mới tạo, FE commit local) | Cao | Q-02; thiết kế trước, thực thi `Blocked` |
| RK-03 | **Flaky do thời gian**: cửa sổ 8s, job + FCM + OS, FE `/read` chạy đua, Chrome Do Not Disturb, token FCM bị ghi đè giữa profile | Cao | GA-03; ghi giây gửi / nhận mỗi lần; lặp ≥ 3 lần; hai profile tách biệt (`TBCH-DOC:171`) |
| RK-04 | **Gray-box**: `reason` và `llen` cần quyền môi trường | Trung bình | Q-03, GA-05; Dev cấp công cụ |
| RK-05 | **Rò preview** cho người đã rời / không còn quyền / công ty khác | Cao | Q-10, Q-17; case U-X / U-Y / U-Z; hard gate `security-test` (§3) — Dev xác nhận Q-10 → case negative bắt buộc; Q-17 → bật thêm `multi-tenant-isolation` |
| RK-06 | **Spam kênh lớn**: channel đổi sang mọi thành viên (`TBCH-DOC:26`, `:191`) | Trung bình | Q-08; ĐO & GHI quy mô |
| RK-07 | **Service Worker dùng chung** lan hành vi `tag` / `renotify` sang push khác | Trung bình | Q-11; so baseline bản trước CR |
| RK-08 | **Rollback không hoàn toàn** (`FAST_WINDOW=120` không đảo presence / channel) | Trung bình | Q-15, Đ-03 |
| RK-09 | **Đụng NR-SUPPORT-01** (cùng nền, `kind=support`) — có thể **xanh giả** ở `[SUP1_45]` (kiểm phủ định ở Trung tâm thông báo trước khi bản ghi chuông support xuất hiện, trễ tới 120s); `[SUP1_44]`, `[SUP1_48]` chỉ kiểm frame WebSocket, ảnh hưởng nếu có là frame chuông đến muộn | Trung bình | Q-12 (d), Q-13, Q-29; Dev xác nhận trước khi chạy lại NR-SUPPORT-01; `[SUP1_45]` nên quan sát ≥ D + 30s (§4 X5) |
| RK-10 | **Spec chưa hoàn thiện** (không version / BA / AC; thay đổi nhánh chưa merge) → tài liệu có thể đổi | Trung bình | Ghi ngày đọc (2026-11-13); rà lại khi file đổi |

## 12. Viết được ngay (không chờ BA / Dev)

- **R-01…R-03, R-05 (dm / group), R-07:** §6#1–#6 (popup có / không, thẻ thay thế bằng số thẻ GA-02), trạng thái người nhận × `kind`, người gửi không nhận, mute (GA-06).
- **R-04 biên cửa sổ:** tin ở giây 7 / 8 / 9 sau tin đầu (hai job hay một); nhiều người gửi vào cùng người nhận (một cửa sổ cho cặp `(convId, staffId)`); hai người nhận khác nhau trong cùng hội thoại có cửa sổ độc lập (`TBCH-DOC:54`).
- **R-05 channel:** §6#7 (tin thường, không @mention, B không mở kênh); người nhận khác của kênh; người ngoài kênh không nhận (security).
- **R-06 support:** không @mention → không đẩy (`channel_not_addressed`); có @mention → 120s; ghi trạng thái online của người nhận (Đ-05).
- **R-08, R-09, HQ-2 / HQ-3 hồi quy:** `task` không đi digest; Omnichannel / thông báo hệ thống đúng như baseline (cần Q-02).
- **R-10:** `tag = chat-conv-{id}` qua `registration.getNotifications()`; thẻ khác hội thoại không thay nhau.
- **R-11:** người nhận không có thiết bị push → không popup (log `no_device` nếu có quyền).
- **R-12:** chuông có bản ghi sau khi đẩy; `PUSH_TYPE_WORKFLOW=false` → chuông vẫn chạy (cần quyền env, Q-15).
- **Viết bước, Expected `Chờ`:** Q-04 (số lần nảy), Q-05 (nội dung push), Q-06 (bấm thông báo), Q-12 (support + NR-SUPPORT-01), Q-13 (chuông), Q-15 (rollback). **ĐO & GHI:** Q-07 (tab nền / mất focus), Q-08 (quy mô), Q-09 (c), Q-14 (độ trễ), Q-17, Q-18.
- **Viết đủ, thực thi cần Dev:** gray-box `reason` / `llen` (Q-03), fault-injection FCM (Q-16), đổi env rollback (Q-15), bản trước CR (Q-02).

## 13. Kết quả intake (output block)

```yaml
status: high-risk-confirmed   # quyết định thường trực của Hồng 2026-10-30, áp 2026-11-13; parent có thể đổi sang high-risk-pending-confirmation
featureId: "CR-THONG-BAO-CHAT"
caseCode: "TBCH"
lane: high-risk
flags: [flaky-risk, regression-scope, cross-service-e2e, security-test]
hardGatesTriggered: [security-test, cross-service-e2e]   # wiki/RISK_LANES.md:180-181 — flag bật thuộc danh sách hard gate QA (đính chính 2026-11-14, bản trước ghi []). watch: multi-tenant-isolation (bật nếu Q-17 xác nhận); Q-10 xác nhận → case negative bắt buộc
testDepth: "Happy/Edge/Error đủ R-01..R-15 + 9 kịch bản §6 × 4 kind (dm/group/channel/support) × trạng thái người nhận × cửa sổ 8s/120s + security black-box (audience) + exploratory + regression tự động (Playwright candidate) + confirm scope"
recommendedTestTypes: [acceptance, system, e2e, security-test, regression, exploratory, perf-smoke]
notRecommended: [a11y]   # không có UI do Gopany dựng; ngoại lệ có chủ ý so với quy tắc high-risk có UI
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-test-case-writing, qa-e2e-playwright, qa-defect, qa-exit-criteria]
optionalSkills: [qa-api-test]   # chỉ khi Dev cấp endpoint gửi tin / read
traceAxes: "R-01..R-15 (QA tự đặt, có trích dòng TBCH-DOC) · §6#1-#9 -> R (§2.2) · §5 reason log cho R-13"
sources:
  acSource: "tailieu/chat-notification-telegram-doc.md (tài liệu kỹ thuật Dev; không có BR/AC; §1, §2, §5, §6, §7 là nguồn kỳ vọng)"
  related: ["tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md (NR-SUPPORT-01, kind=support)", "wiki/qa/intake/INTAKE-NR-SUPPORT-01.md (Q-19)", "wiki/qa/test-cases/NR-SUPPORT-01-S1.md ([SUP1_44], [SUP1_45], [SUP1_48])"]
  khacPhamVi: ["G027", "G028", "G029", "G003 (Zalo Chat CRM) — chỉ hồi quy, không suy BR"]
  unverifiable: ["Ticket 260910002_305 và yêu cầu BA (QA không truy cập)", "Hành vi trước CR (không có tài liệu, cần bản cũ)", "Nội dung push / bấm thông báo (tài liệu không mô tả)", "Mã nguồn BE / FE (chỉ có link file:///home/tuong-chien/... cục bộ của Dev)"]
platforms: ["Web Chrome desktop (≥2 profile tách biệt + thiết bị phụ)"]
devDependencies: ["môi trường test có build BE+FE đúng commit + bản trước CR", "quyền docker exec / tinker hoặc công cụ thay thế", "endpoint gửi tin + /read", "giá trị env thực và cách đổi + reload worker", "hội thoại seed theo kind", "định nghĩa seenFloor", "fault-injection FCM", "Q-19: seed ≥ 3 cặp dm + nhóm 10 người có 7 thành viên không thiết bị, công cụ reset con trỏ đã đọc, endpoint gửi tin cho §6#8", "Q-24: thao tác hoặc công cụ gỡ thành viên / rời nhóm-kênh để dựng U-Y", "Q-28: cách dựng sự kiện Omnichannel (tin khách Zalo / Facebook) trên môi trường test + ai nhận push", "Q-33: ngưỡng lô tràn (overflow) của job push + cách dựng trên môi trường test"]
discrepancies: 6   # Đ-01..Đ-06 nội bộ tài liệu
questions:
  total: 35   # Q-01..Q-18 (Phase 1) + Q-19..Q-35 (bổ sung 2026-11-14 sau Phase 2–3)
  blockingGlobal: [Q-01]   # 1
  blockingExecution: [Q-02, Q-19, Q-24, Q-28, Q-33]   # 5 (Q-19: chặn thực thi một phần)
  blockingGroup: [Q-04, Q-05]   # 2
  partial: [Q-03, Q-06, Q-07, Q-08, Q-09, Q-10, Q-11, Q-12, Q-13, Q-15, Q-21, Q-26]   # 12
  nonBlocking: [Q-14, Q-16, Q-17, Q-18, Q-20, Q-22, Q-23, Q-25, Q-27, Q-29, Q-30, Q-31, Q-32, Q-34, Q-35]   # 15
  chờTrongCase: [Q-04, Q-05, Q-06, Q-12, Q-13, Q-15]   # thực tế Phase 3 (đếm lại 2026-11-14): 15 case Chờ nhóm A — Q-04 ×2, Q-05 ×5, Q-06 ×3, Q-12 ×2, Q-13 ×1 ([TBCH_32], Chờ cùng Q-12, đếm một lần), Q-15 ×3; chi tiết ở file test case § Câu hỏi cần chốt
assumptions: [GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-07, GA-08, GA-09, GA-10, GA-11]   # GA-08..GA-11 định nghĩa ở plan §1.5
crossImpact: "Không logic cũ bị lật. G027/G028/G029/G003 là Zalo CRM, khác sản phẩm. NR-SUPPORT-01 (cùng nền Workflow, kind=support): TBCH trả lời một phần INTAKE-SUP Q-19; có thể xanh giả ở [SUP1_45] (kiểm phủ định ở Trung tâm thông báo trước khi bản ghi chuông support xuất hiện, trễ tới 120s nếu chỉ lưu lúc deliver()); [SUP1_44]/[SUP1_48] chỉ kiểm frame WebSocket, ảnh hưởng nếu có là frame chuông đến muộn (Q-12 d, Q-13, Q-29)."
reason: "Thông báo chat nội bộ phụ thuộc thời gian + bất đồng bộ (cửa sổ 8s/120s, queue, FCM, OS notification, FE /read chạy đua) → flaky-risk; dùng chung đường ống push và Service Worker với mọi thông báo Workflow và phải giữ nguyên Omnichannel/task/hệ thống/support → regression-scope; luồng BE → Redis/worker → FCM ngoài → Service Worker → cross-service-e2e; mở rộng audience channel + bỏ presence + push mang nội dung ra ngoài web → security-test. 4 flag, 2 hard gate (security-test, cross-service-e2e — wiki/RISK_LANES.md:180-181; tài liệu không viết thay đổi auth/permission/tenant nên phạm vi gate security là audience + rò preview; Q-10 xác nhận → case negative bắt buộc, Q-17 xác nhận → bật thêm multi-tenant-isolation) → high-risk. Tài liệu là mô tả kỹ thuật của Dev nhưng đủ kỳ vọng đo được (§1, §6) nên không blocked-no-ac."
nextAction:
  - "Trạng thái 2026-11-14: Phase 2 (plan TP-CR-THONG-BAO-CHAT.md) và Phase 3 (167 case = A 60 / B 107, GA-01..GA-11, Q-01..Q-35) đã xong; qa-reviewer design loop 0 = 83/100 → loop-back (wiki/qa/reviews/REVIEW-CR-THONG-BAO-CHAT.md). Đang sửa: file test case (MF-1, MF-2 và các SF của writer) song song với plan + intake (SF-5, SF-9, SF-10, khai hard gate, câu chữ suy luận)."
  - "Sau khi sửa xong: parent gọi qa-reviewer re-review loop 1 (ngưỡng total >= 85, không must-fix); chưa commit."
  - "Gửi Dev / BA bảng Đ-xx + Q-01..Q-35, ưu tiên Q-01 (yêu cầu BA), Q-02 (build + bản cũ), Q-04, Q-05, Q-03 (quyền log), Q-12 (support vs NR-SUPPORT-01), Q-11 (SW dùng chung); thêm Q-19, Q-24, Q-28, Q-33 (chặn thực thi một số case)."
  - "Execution gate: chưa chạy cho tới khi Q-02 (build BE + FE trên môi trường test) rõ."
```

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-11-13 | QA (qa-intake-classifier) | Tạo intake từ `tailieu/chat-notification-telegram-doc.md` (194 dòng, tài liệu kỹ thuật Dev). Không `blocked-no-ac` (§1, §6 đủ kỳ vọng đo được; Q-01 hỏi nguồn yêu cầu). Trục truy vết R-01…R-15. Lane high-risk (4 flag: flaky-risk, regression-scope, cross-service-e2e, security-test; 0 hard gate). Rà chéo: G027 / G028 / G029 / G003 khác sản phẩm (Zalo CRM); NR-SUPPORT-01 cùng nền Workflow, case `[SUP1_44]`, `[SUP1_45]`, `[SUP1_48]` bị ảnh hưởng tiềm ẩn. 6 Đ, 18 Q (1 chặn toàn cục, 1 chặn thực thi, 2 chặn nhóm, 10 một phần, 4 không chặn), 7 GA. Không sửa plan / case / spec. |
| 2026-11-14 | QA (qa-intake-classifier) | Đính chính / bổ sung sau Phase 2–3: R1…R8 → HQ-1…HQ-8 (hết trùng R-xx); Q-13 thêm ý (e); thêm Q-19…Q-35 (17 câu: Q-19, Q-20 từ plan §3.7; Q-21…Q-29 từ Q tạm P1 / P2; Q-30…Q-35 từ P3), tổng 35 Q; ghi GA-08…GA-11 (tham chiếu plan §1.5); chỉnh mô tả ảnh hưởng NR-SUPPORT-01 (xanh giả ở `[SUP1_45]`); ghi chú container `worker` / `workflow-worker` và múi giờ. Không đổi lane / flag, không đánh số lại R / Q / GA / Đ. |
| 2026-11-14 | QA (qa-intake-classifier) | Loop-back sau review loop 0 (83/100, `wiki/qa/reviews/REVIEW-CR-THONG-BAO-CHAT.md`). **SF-9:** §2.3 đếm lại từ bảng §2.2 — 10/15 mã R có kịch bản §6 (R-01…R-07, R-10, R-13, R-15), 5/15 không có (R-08, R-09, R-11, R-12, R-14); bản trước ghi 7/15. **SF-5:** bất biến "người gửi không nhận trên tab / thiết bị khác" chuyển sang nhóm A (R-05, căn cứ `TBCH-DOC:24-26`); người ngoài / người đã rời vẫn nhóm B. **SF-10:** chú thích `chờTrongCase` ghi số thực tế (Q-13 ×1 = `[TBCH_32]`, Chờ cùng Q-12). **Nit hard gate:** §3, RK-05, Q-10, Q-25 và yaml §13 khai `security-test`, `cross-service-e2e` là hard gate theo `wiki/RISK_LANES.md:180-181` (bản trước: 0 hard gate); lane và 4 flag không đổi. **Câu chữ suy luận:** §6 bỏ "lệch 7 giờ" — `TBCH-DOC:128` chỉ nói cấu hình múi giờ khác nhau; Q-30 "QA tạm" bỏ vế assert "log không chứa nội dung tin" ở nhóm A (khớp MF-1). **yaml §13:** `nextAction` theo trạng thái thật; `devDependencies` thêm phụ thuộc của Q-19, Q-24, Q-28, Q-33. Không đổi lane, không đánh số lại R / Q / GA / Đ / HQ. |
