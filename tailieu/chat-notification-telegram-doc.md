# Tài liệu kỹ thuật & Vận hành: Thông báo chat kiểu Telegram

- **Mã tác vụ:** [260910002_305](https://work.gopany.space/browse/260910002_305)
- **Nhánh Backend (`hrm-api`):** `cr/260910002_305/chientv` (tách từ `origin/dev`)
  - Commit 1: `c6d58683c` — Bổ sung supervisor Horizon `local` cho các queue workflow
  - Commit 2: `2e79b11d8` — Cửa sổ thông báo 8 giây, khóa gom theo hội thoại, bỏ lọc presence toàn cục và ghi log điểm thoát
  - Merge Request: https://gitlab.gopany.tech/web/hrm-api/-/merge_requests/new?merge_request%5Bsource_branch%5D=cr%2F260910002_305%2Fchientv
- **Frontend (`gopany-operation-fe-v2`):** Commit local `eff1e92d0` (đọc đúng `payload.notification?.tag` trong Service Worker)

---

## 1. Mục tiêu & Quy tắc nghiệp vụ

Chuyển trải nghiệm thông báo tin nhắn chat nội bộ sang cơ chế phản hồi nhanh tương tự Telegram:

1. **Đang mở đúng hội thoại** → **Không đẩy thông báo** (FE tự đánh dấu đã đọc sau 1–6 giây qua `POST /chat/conversations/{id}/read`, job chạy sau 8 giây thấy đã đọc sẽ tự bỏ qua).
2. **Đang ở hội thoại khác, tab khác, hoặc đã đóng trình duyệt** → **Có đẩy thông báo** (bỏ bộ lọc presence toàn cục đối với push chat `dm`, `group`, `channel`).
3. **Nhiều tin nhắn liên tiếp trong cùng một hội thoại** → **Thông báo sau thay thế thông báo trước**, không xếp chồng trong Notification Center của trình duyệt/hệ điều hành.

### Bảng so sánh hành vi theo loại hội thoại

| Loại hội thoại (`kind`) | Đối tượng nhận | Cửa sổ gom (Trước → Sau) | Khóa gom FCM (`collapseKey` / `tag`) | Lọc Presence (chặn người đang online) |
|---|---|---|---|---|
| `dm` (Tin nhắn riêng) | Người còn lại trong hội thoại | `120s` → **`8s`** (`fast_window`) | `chat-conv-{conversationId}` | **Bỏ qua** (`ignorePresence = true`) |
| `group` (Nhóm chat) | Mọi thành viên trừ người gửi | `120s` → **`8s`** (`fast_window`) | `chat-conv-{conversationId}` | **Bỏ qua** (`ignorePresence = true`) |
| `channel` (Kênh dự án / chung) | Chỉ `@mention`/giao tin → **Mọi thành viên trừ người gửi** | `120s` → **`8s`** (`fast_window`) | `chat-conv-{conversationId}` | **Bỏ qua** (`ignorePresence = true`) |
| `support` (Ticket hỗ trợ) | Chỉ người được `@mention` hoặc giao tin (giữ nguyên) | Giữ nguyên **`120s`** (`digest_window`) | `chat-conv-{conversationId}` | Giữ nguyên (`ignorePresence = false`) |
| `task` (Bình luận tác vụ) | Theo luật bình luận tác vụ (bỏ qua luồng chat digest) | Không áp dụng | `workflow-{notificationId}` | Giữ nguyên (`ignorePresence = false`) |
| Thông báo hệ thống / tác vụ khác | Theo từng sự kiện | Tức thì | `workflow-{notificationId}` (giữ nguyên) | Giữ nguyên (`ignorePresence = false`) |

> [!IMPORTANT]
> Cờ bỏ lọc presence và khóa gom `chat-conv-{conversationId}` **chỉ kích hoạt cho sự kiện `CHAT_MESSAGE_CREATED`**. Luồng OmnichannelChat (Zalo/Facebook) và các thông báo hệ thống/tác vụ khác hoàn toàn giữ nguyên hành vi cũ.

---

## 2. Kiến trúc luồng xử lý End-to-End

```mermaid
sequenceDiagram
    autonumber
    participant Sender as Người gửi
    participant ChatSvc as ChatNotificationService
    participant Redis as Redis Cache & Queue
    participant DigestJob as SendChatDigestNotificationJob
    participant SyncSvc as PerfexNotificationSyncService
    participant PushJob as SendWorkflowPushNotificationJob
    participant Resolver as PushAudienceResolver
    participant Builder as WorkflowPushContentBuilder
    participant FCM as Firebase Cloud Messaging
    participant SW as firebase-messaging-sw.ts

    Sender->>ChatSvc: messageSent(messageId)
    ChatSvc->>ChatSvc: Lọc hội thoại (bỏ task, lọc đối tượng nhận, lọc muted)
    ChatSvc->>Redis: Cache::add("chat:notify:window:{convId}:{staffId}", ttl = 8s hoặc 120s)
    alt Cửa sổ đã mở (Cache::add = false)
        ChatSvc-->>ChatSvc: SafeLog::info("chat.notify.skipped", reason="window_open")
    else Mở cửa sổ mới (Cache::add = true)
        ChatSvc->>Redis: Dispatch SendChatDigestNotificationJob (delay = ttl, queue = task-notifications)
    end

    Note over Redis,DigestJob: Sau 8s (dm/group/channel) hoặc 120s (support)
    Redis->>DigestJob: Thực thi handle()
    DigestJob->>ChatSvc: deliver(convId, recipientStaffId, firstMessageId)
    ChatSvc->>ChatSvc: Truy vấn tin chưa đọc (> lastReadMessageId & > seenFloor)
    alt Người nhận đã đọc hết tin (đang mở hội thoại)
        ChatSvc-->>ChatSvc: SafeLog::info("chat.notify.skipped", reason="already_read")
    else Còn tin chưa đọc
        ChatSvc->>SyncSvc: syncChatMessageDigest (event = CHAT_MESSAGE_CREATED)
        SyncSvc->>SyncSvc: Lưu bảng notifications + phát WebSocket chuông
        SyncSvc->>PushJob: Dispatch (event, redirectId=convId, ignorePresence=true cho dm/group/channel)
        PushJob->>Resolver: resolve(..., ignorePresence)
        alt Không có thiết bị nhận push
            PushJob-->>PushJob: Log::info("chat.notify.skipped", reason="no_device")
        else Có thiết bị đăng ký
            PushJob->>Builder: build(..., event, redirectId) -> collapseKey = "chat-conv-{convId}"
            PushJob->>FCM: Gửi WebPush (notification.tag = "chat-conv-{convId}")
            FCM->>SW: Sự kiện push (payload.notification.tag)
            SW->>SW: showNotification(tag="chat-conv-{convId}", renotify=true)
        end
    end
```

---

## 3. Chi tiết thay đổi mã nguồn

### 3.1. Backend — `hrm-api`

| Thành phần | File | Nội dung thay đổi |
|---|---|---|
| Cấu hình cửa sổ gom | [chat.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/config/chat.php) | Tạo mới config `chat.notify.fast_window` (mặc định `8` giây) và `chat.notify.digest_window` (mặc định `120` giây) đọc từ biến môi trường. |
| Biến môi trường mẫu | [.env.example](file:///home/tuong-chien/Desktop/Product/hrm-api/docker/local/.env.example#L270-L272) | Thêm `CHAT_NOTIFY_FAST_WINDOW=8` và `CHAT_NOTIFY_DIGEST_WINDOW=120`. |
| Luồng gom & gửi thông báo chat | [ChatNotificationService.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/src/Workflow/Infrastructure/Chat/ChatNotificationService.php#L86-L209) | Thêm `KIND_CHANNEL` vào `notifiesEveryMessage()`; thay hằng `WINDOW_SECONDS` bằng `windowSeconds()` dùng chung 1 biến `$window` cho cả TTL `Cache::add` và `delay()`; ghi `SafeLog::info('chat.notify.skipped', ...)` tại 5 điểm thoát. |
| Job gom thông báo chat | [SendChatDigestNotificationJob.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/src/Workflow/Infrastructure/Chat/SendChatDigestNotificationJob.php#L25-L27) | Nâng `$tries = 2` và thêm `$backoff = 5` giây để tránh mất thông báo khi lỗi mạng thoáng qua. |
| Dựng payload FCM | [WorkflowPushContentBuilder.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/src/Core/Components/PushNotification/Shared/WorkflowPushContentBuilder.php#L10-L35) | Thêm tham số tuỳ chọn `?string $event = null, ?string $redirectId = null`; đặt `collapseKey = "chat-conv-{$redirectId}"` khi `$event === 'CHAT_MESSAGE_CREATED'`, giữ nguyên `"workflow-{$notificationId}"` cho loại khác. |
| Đồng bộ thông báo sang Push | [PerfexNotificationSyncService.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/src/Infrastructure/Notification/PerfexNotificationSyncService.php#L206-L224) | Tính `$ignorePresence` cho `CHAT_MESSAGE_CREATED` thuộc `['dm', 'group', 'channel']`; truyền `$event`, `$redirectId` và `$ignorePresence` sang `SendWorkflowPushNotificationJob`. |
| Job gửi Push Workflow | [SendWorkflowPushNotificationJob.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/app/Jobs/SendWorkflowPushNotificationJob.php#L35-L156) | Nhận `event`, `redirectId`, `ignorePresence`; chuyển tiếp đầy đủ xuống `PushAudienceResolver`, `WorkflowPushContentBuilder`, lô tràn (`overflow`) và lịch `scheduleRetry`; ghi log `no_device` khi danh sách thiết bị rỗng. |
| Lọc thiết bị nhận Push | [PushAudienceResolver.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/src/Infrastructure/PushNotification/Services/PushAudienceResolver.php#L36-L51) | Khi `ignorePresence = true`, bỏ bước `filterOfflineUids()` và khử trùng danh sách `recipientUids` qua `array_values(array_unique($recipientUids))`. |
| Horizon Supervisor (`local`) | [horizon.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/config/horizon.php#L777-L814) | Khai báo `supervisor-realtime`, `supervisor-workflow` (`processes: 2`, `minProcesses: 2`, `balance: false`) và `supervisor-automation` (`tries: 1`, `timeout: 85`) cho môi trường `local`. |
| Kiểm thử tự động | [ChatNotificationTest.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/tests/Workflow/Feature/ChatNotificationTest.php), [PerfexNotificationSyncEndpointTest.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/tests/Feature/PerfexNotificationSyncEndpointTest.php), [WorkflowQueueContractTest.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/tests/Workflow/Unit/WorkflowQueueContractTest.php) | Kiểm thử cửa sổ 8s/120s, kênh báo mọi thành viên, `support` giữ mention-only, khóa gom `chat-conv-{id}`, bỏ lọc presence theo loại hội thoại và contract queue của Horizon. |

### 3.2. Frontend — `gopany-operation-fe-v2`

| Thành phần | File | Nội dung thay đổi |
|---|---|---|
| Service Worker gốc (TypeScript) | [firebase-messaging-sw.ts](file:///home/tuong-chien/Desktop/Product/gopany-operation-fe-v2/source/src/firebase-messaging-sw.ts#L7-L33) | Cập nhật type `payload.notification.tag?: string`; đọc `tag: payload.notification?.tag \|\| undefined` và `renotify: Boolean(payload.notification?.tag)` thay vì `payload.collapseKey` không tồn tại ở cấp ngoài của FCM WebPush. |
| Bundle Service Worker chạy thật | [firebase-messaging-sw.js](file:///home/tuong-chien/Desktop/Product/gopany-operation-fe-v2/source/public/script/firebase-messaging-sw.js) | Sinh lại qua `pnpm build:sw`. |

---

## 4. Cấu hình Môi trường & Hạ tầng Worker

### 4.1. Biến môi trường mới (`hrm-api`)

```dotenv
# Cửa sổ gom thông báo nhanh (giây) cho hội thoại dm, group, channel (mặc định: 8)
CHAT_NOTIFY_FAST_WINDOW=8

# Cửa sổ gom thông báo gộp (giây) cho hội thoại support (mặc định: 120)
CHAT_NOTIFY_DIGEST_WINDOW=120
```

### 4.2. Cơ chế Queue Consumer theo môi trường

| Môi trường | Tiến trình tiêu thụ 8 queue Workflow (`realtime`, `task-notifications`, `goni-agent`, `project-activation`, `project-expiration`, `task-recurring`, `task-bulk`, `automation`) | Múi giờ (`timezone`) |
|---|---|---|
| **`local`** | Container `worker` (Laravel Horizon — khai báo trong `environments.local` của [horizon.php](file:///home/tuong-chien/Desktop/Product/hrm-api/source/config/horizon.php#L777-L814)) | Theo `.env` local |
| **`dev` / `staging` / `preprod` / `prod`** | Container tách riêng `workflow-worker` (7 queue) và `workflow-worker-automation` (`automation`, `--tries=1 --timeout=85`) trong `docker/*/docker-compose.yml` | `WORKFLOW_APP_TIMEZONE=Asia/Ho_Chi_Minh` (tách biệt với `worker-v2` chạy `UTC` của HRM) |

> [!NOTE]
> Trên các môi trường thực tế (`dev`/`staging`/`preprod`/`prod`), nếu lưu lượng nhóm chat/kênh lớn làm hàng đợi `queues:task-notifications` tăng, có thể tăng replica hoặc tách riêng worker cho `task-notifications` ở `workflow-worker` mà không cần bật queue workflow trong Horizon của `worker-v2`.

---

## 5. Quan sát vận hành (Observability) & Chẩn đoán sự cố

Mọi trường hợp luồng thông báo chat dừng sớm đều ghi log sự kiện thống nhất `chat.notify.skipped` kèm trường `reason`:

| Giá trị `reason` | Nơi ghi | Ý nghĩa |
|---|---|---|
| `task_conversation` | `ChatNotificationService::schedule()` | Hội thoại có `kind = task` (đi theo luồng thông báo bình luận tác vụ riêng). |
| `channel_not_addressed` | `ChatNotificationService::schedule()` | Hội thoại không thuộc nhóm báo mọi tin (ví dụ `support`) và không có ai được `@mention` hoặc giao tin. |
| `muted` | `ChatNotificationService::schedule()` | Người nhận đã tắt tiếng (`muted = 1`) hội thoại đó. |
| `window_open` | `ChatNotificationService::schedule()` | Đã có job gom đang chờ chạy cho cặp `(conversationId, staffId)` trong cửa sổ hiện tại; tin mới sẽ tự được gộp vào job đó. |
| `already_read` | `ChatNotificationService::deliver()` | Khi hết cửa sổ 8s/120s, người nhận đã đọc hết các tin mới (đang mở đúng hội thoại). |
| `no_device` | `SendWorkflowPushNotificationJob::handle()` | Người nhận không có thiết bị push đang bật (hoặc bị lọc bởi presence với các loại thông báo vẫn áp dụng presence). |

### Các lệnh kiểm tra nhanh

**1. Xem lý do thông báo bị bỏ qua trong log:**
```bash
# Trên local
docker exec worker grep -a 'chat.notify.skipped' storage/logs/laravel.log | tail -20

# Trên môi trường dev/staging/prod (workflow-worker + worker-v2)
docker exec workflow-worker grep -a 'chat.notify.skipped' storage/logs/laravel.log | tail -20
docker exec worker-v2 grep -a 'chat.notify.skipped' storage/logs/laravel.log | tail -20
```

**2. Kiểm tra độ trễ / tồn đọng hàng đợi `task-notifications`:**
```bash
docker exec worker php artisan tinker --execute="echo Redis::llen('queues:task-notifications');"
```
Con số này phải về `0` trong vài giây sau khi ngừng nhắn tin.

---

## 6. Kịch bản nghiệm thu (QA Checklist)

> [!TIP]
> Khi kiểm thử trên trình duyệt, luôn đăng nhập người gửi (A) và người nhận (B) ở **hai profile Chrome tách biệt** (hoặc 1 cửa sổ thường + 1 cửa sổ riêng biệt đã bật quyền Notification) để Service Worker và FCM token không ghi đè nhau.

| # | Kịch bản kiểm thử | Kết quả kỳ vọng |
|---|---|---|
| 1 | B đóng hẳn trình duyệt → A gửi tin nhắn riêng (`dm`) | Sau ~8–10 giây B nhận được popup thông báo. |
| 2 | B đang mở đúng hội thoại với A (tab đang hiển thị) → A gửi tin | **Không hiện popup**; log ghi `reason: already_read`. |
| 3 | B đang mở Gopany nhưng đứng ở **hội thoại khác** hoặc màn hình khác → A gửi tin | **Có hiện popup** sau ~8–10 giây. |
| 4 | A gửi liên tiếp 5 tin nhắn trong 10 giây khi B không mở hội thoại | Tối đa **1 popup**, thông báo đợt sau tự thay thế thông báo trước (không xếp chồng nhiều thẻ). |
| 5 | B đã tắt tiếng (`mute`) hội thoại → A gửi tin | **Không hiện popup**; log ghi `reason: muted`. |
| 6 | Hội thoại nhóm (`group`): C gửi tin khi B không mở nhóm đó | Sau ~8–10 giây B nhận được popup. |
| 7 | Kênh (`channel`): thành viên gửi tin thường (không `@mention`), B không mở kênh | Sau ~8–10 giây B nhận được popup. |
| 8 | Nhóm 10 người nhắn liên tục trong 1 phút | Popup tự thay thế gọn gàng theo hội thoại; `llen('queues:task-notifications')` nhanh chóng về `0`. |
| 9 | Hội thoại hỗ trợ (`support`): gửi tin không `@mention` vs có `@mention` | Giữ nguyên cửa sổ **120 giây** và chỉ thông báo cho người được `@mention` / giao tin. |

---

## 7. Hướng dẫn Rollback nhanh (không cần redeploy code)

| Tình huống phát sinh | Dấu hiệu nhận biết | Thao tác xử lý tức thì |
|---|---|---|
| Người dùng phản hồi thông báo kênh/nhóm quá dồn dập | Tỷ lệ tắt tiếng kênh tăng cao | Đặt `CHAT_NOTIFY_FAST_WINDOW=120` trong `.env` và reload worker — quay về gom 2 phút mà không cần sửa code/build lại image. |
| Người đang mở hội thoại thỉnh thoảng vẫn thấy popup | Mạng khách hàng chậm khiến API `/read` gửi trễ hơn 8 giây | Tăng `CHAT_NOTIFY_FAST_WINDOW=12` hoặc `15` trong `.env` và reload worker. |
| Tồn đọng hàng đợi `task-notifications` khi tải cao | `Redis::llen('queues:task-notifications')` tăng liên tục | Tăng số tiến trình của `workflow-worker` (hoặc `processes` của `supervisor-workflow` trên local), hoặc nâng tạm `CHAT_NOTIFY_FAST_WINDOW=20`. |
| Tắt khẩn cấp toàn bộ push loại Workflow | Sự cố từ phía FCM hoặc cấu hình chứng chỉ | Đặt `PUSH_TYPE_WORKFLOW=false` trong `.env` (chuông thông báo trong web vẫn hoạt động bình thường). |
