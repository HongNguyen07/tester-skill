---
id: TP-CR-THONG-BAO-CHAT
feature: CR-THONG-BAO-CHAT (không có FEAT spine — nguồn = tailieu/chat-notification-telegram-doc.md, tài liệu kỹ thuật & vận hành do Dev viết, mã tác vụ 260910002_305)
caseCode: TBCH
createdBy: QA
createdAt: 2026-11-13
updatedAt: 2026-11-14
status: Draft          # Draft | Ready | Executing | Signed-off — Draft = plan + 167 case đã viết, đang loop-back sau review loop 0 (83/100); CHƯA có build để chạy (Q-02)
lane: high-risk
platforms: [Web Chrome desktop (>= 2 profile tách biệt + thiết bị phụ)]
---

# TP-CR-THONG-BAO-CHAT: Test Plan — Thông báo chat nội bộ kiểu Telegram (Workflow chat web: dm / group / channel / support)

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md` và không có `.project-config.yml` → config inline. AC-source = `tailieu/chat-notification-telegram-doc.md` (194 dòng; trích `TBCH-DOC:<dòng>`): §1 ba quy tắc + bảng hành vi theo `kind` (TBCH-DOC:14-32), §2 sequence (TBCH-DOC:36-81), §5 sáu giá trị `reason` (TBCH-DOC:137-146), **§6 chín kịch bản nghiệm thu = đóng vai trò AC** (TBCH-DOC:173-183), §7 rollback (TBCH-DOC:187-194).
>
> **Điều kiện GA-01 — đọc trước khi đọc số liệu:** tài liệu nguồn là **mô tả kỹ thuật của Dev**, không phải spec BA (không BR / AC, không version, không người phụ trách BA). Vì vậy **"Pass" trong plan này = "đúng như tài liệu Dev mô tả"**, **chưa** khẳng định đúng nghiệp vụ cho tới khi **Q-01** được BA / PO trả lời. Mọi số phủ ở plan này có điều kiện GA-01. Khi BA / PO chốt khác → đổi Expected, không đổi luồng case.
>
> **Phân tích chi tiết:** `wiki/qa/intake/INTAKE-CR-THONG-BAO-CHAT.md` (nguồn §1, trục R-01…R-15 §2, flag / lane §3, ảnh hưởng chéo §4, Đ-01…Đ-06 §5, môi trường + ma trận dữ liệu §6, black-box vs cần Dev §7, hồi quy §8, Q-01…Q-18 §9, GA-01…GA-07 §10, RK-01…RK-10 §11). Plan này **không chép lại**, chỉ trỏ và dùng **nguyên mã R / Q / GA / Đ của intake, không đánh số lại**.
>
> **Quy ước trích dẫn:** `TBCH-DOC:` = tài liệu nguồn; `INTAKE:` = intake trên; `INTAKE-SUP:` = `wiki/qa/intake/INTAKE-NR-SUPPORT-01.md`; `§6#n` = kịch bản số n của TBCH-DOC §6 (TBCH-DOC:175-183).
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa` / `status.qa`, **KHÔNG tick FEAT §4.4**, không sửa file nào ngoài plan này. Khi BA / orchestrator tạo FEAT → backfill `feature:` và tick row "Test plan".
>
> **Quyết định đã có (Hồng, thường trực 2026-10-30, áp 2026-11-13) — không hỏi lại:** gate high-risk chọn tiếp Phase 2–3 shift-left; **không thu hẹp phạm vi** — R-08…R-15 (task, phạm vi sự kiện, payload / Service Worker, `no_device`, chuông, log, env / rollback, queue / retry) vẫn nằm trong plan; phần gray-box tách thành **nhóm riêng có điều kiện môi trường** (GA-05, Q-03, Q-15). Case phụ thuộc Q chặn một nhóm → Phase 3 vẫn viết đủ bước, Expected ghi `Chờ Q-nn`, **không tính vào độ phủ**; Q chặn toàn cục → dùng GA. **Execution gate:** chưa chạy được cho tới khi **Q-02** (build BE + FE lên môi trường test) rõ.
>
> **Quy ước nhãn case:** `Chờ Q-nn` = viết đủ bước + dữ liệu, Expected "theo tài liệu + giả định tạm + tên câu hỏi", không tính phủ. `ĐO & GHI` = quan sát và ghi, không Pass / Fail. `Blocked-env` = viết đủ, thực thi cần quyền / công cụ môi trường (GA-05), không Pass khi chưa chạy.

## 1. Scope

- **FEAT:** CR-THONG-BAO-CHAT — chat nội bộ Workflow trên web (BE `hrm-api`, FE `gopany-operation-fe-v2`) đổi cách thông báo tin nhắn theo kiểu Telegram: đang mở đúng hội thoại → không đẩy; hội thoại khác / tab khác / đóng trình duyệt → đẩy (bỏ lọc presence cho `dm`, `group`, `channel`); nhiều tin liên tiếp trong một hội thoại → thông báo sau thay thế thông báo trước (`tag = chat-conv-{id}`); cửa sổ gom 8s (`dm` / `group` / `channel`), 120s (`support`, giữ mention-only + presence); `channel` đổi từ mention-only sang mọi thành viên trừ người gửi; `task` loại khỏi luồng này; rollback bằng biến môi trường (TBCH-DOC:14-32, :113-121, :189-194).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, security-test (black-box), regression, exploratory, perf-smoke (chỉ ĐO & GHI), trên **Chrome desktop thật** (GA-04), hai profile tách biệt A (gửi) / B (nhận) (TBCH-DOC:171). Gồm:

- **R-01…R-15** (INTAKE §2.1) + **9 kịch bản §6** (INTAKE §2.2) × bốn `kind` (`dm` / `group` / `channel` / `support`, thêm `task`) × trạng thái người nhận (mục 1.3).
- **Bất biến "người gửi không nhận"** (INTAKE §2.3, **nhóm A — R-05**): người gửi không nhận thông báo của chính mình, kể cả trên tab / thiết bị khác — căn cứ TBCH-DOC:24-26 (dm "Người còn lại trong hội thoại"; group / channel "Mọi thành viên trừ người gửi"), vi phạm = Fail. Case nhóm A: `[TBCH_19]` (dm), `[TBCH_20]` (channel); group hiện chỉ có `[TBCH_101]` ở nhóm B (ĐO & GHI) — phân nhóm từng case theo file test case. *(Đính chính 2026-11-14, SF-5: bản trước xếp bất biến này ở nhóm B.)*
- **Bất biến suy ra** (INTAKE §2.3, nhóm B): người không phải thành viên không nhận; người đã rời / bị gỡ trong cửa sổ không nhận nội dung (Q-10).
- **Security black-box** (flag `security-test` — hard gate QA, mục 5): audience, rò preview, mute, liên công ty (Q-17).
- **E2E đa tầng** (`cross-service-e2e` — hard gate QA, mục 5): FE gửi tin → BE → Redis / worker → FCM (ngoài) → Service Worker → thẻ thông báo; hợp đồng `notification.tag` BE ↔ SW (TBCH-DOC:106).
- **Hồi quy** HQ-1…HQ-8 (mục 1.6), exploratory + perf-smoke (nhóm X, mục 2).
- **Nhóm gray-box có điều kiện môi trường** (R-13, R-14, R-15 và phần quan sát nội bộ của vài R khác — mục 1.4): viết đủ, chạy khi Q-03 / Q-15 / Q-16 có quyền / công cụ.

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — `ChatNotificationTest`, `PerfexNotificationSyncEndpointTest`, `WorkflowQueueContractTest` (TBCH-DOC:100: cửa sổ 8s / 120s, kênh báo mọi thành viên, `support` mention-only, khóa gom, bỏ presence, contract queue Horizon). QA **không lặp lại**; chỉ kiểm hệ quả người dùng nhìn thấy trên trình duyệt (black-box) và quan sát log / queue khi được cấp quyền (gray-box).
- **Ngoài phạm vi tài liệu** (INTAKE §1.2): app mobile Gopany, email / SMS, Safari / Firefox / Edge, cấu hình người dùng chi tiết (Q-18 hỏi lại) → ĐO & GHI, không Pass / Fail (GA-04).
- **Zalo Chat / CRM** (G027 / G028 / G029 / G003 / G032–G034, CR-CUM-ANH, NR-DA-XEM-TIN-GUI, CR-LICH-SU-NHOM): khác sản phẩm — chỉ canh hồi quy qua Service Worker dùng chung (HQ-1, HQ-6); **không suy BR của chúng sang TBCH** (INTAKE §4).
- **Không bật a11y — ngoại lệ có chủ ý** so với quy tắc "high-risk có UI bắt buộc a11y": feature không có UI do Gopany dựng; giao diện duy nhất là thông báo của trình duyệt / hệ điều hành và chuông trong web (INTAKE §3.1). Chỉ ĐO & GHI văn bản tiêu đề / nội dung popup (Q-05).
- **Rủi ro sản phẩm do Dev tự đặt quy tắc** (Q-01, Q-08: channel gửi cho mọi thành viên; Đ-01…Đ-06): test theo tài liệu, không biến thành Pass / Fail về "đúng nghiệp vụ"; ghi ở báo cáo để BA / PO quyết.
- **Sửa file của feature khác** (NR-SUPPORT-01 …): plan chỉ ghi phạm vi hồi quy (mục 1.6), không sửa.

### 1.3 Ma trận R × loại test × `kind` × trạng thái người nhận

**Bảng 1 — mỗi R áp dụng loại test nào, trên `kind` nào, ở trạng thái người nhận nào.** Ký hiệu `kind`: **dm / grp / ch / sup / task**. Ký hiệu trạng thái người nhận (định nghĩa ở Bảng 2): **S1** đúng hội thoại · **S2** cùng hội thoại nhưng tab nền / mất focus · **S3** hội thoại khác · **S4** màn / tab Gopany khác · **S5** đóng hẳn trình duyệt · **S6** mute · **S7** không có thiết bị. Loại test: **AC** acceptance · **SY** system · **E2E** · **SEC** security-test · **RG** regression · **EX** exploratory · **PS** perf-smoke · **GB** gray-box (cần quyền môi trường).

| R | Hạng mục (INTAKE §2.1) | Loại test chính | `kind` | Trạng thái người nhận | §6# |
|---|---|---|---|---|---|
| R-01 | Đang mở đúng hội thoại → không đẩy | AC, SY, EX (race `/read`), GB (log `already_read`) | dm, grp, ch, sup | S1, S2 (ĐO & GHI), + đọc ở thiết bị khác (Đ-02) | #2 |
| R-02 | Hội thoại khác / tab khác / đóng → có đẩy | AC, SY, E2E, PS, EX (DND, chạy nền, quyền) | dm, grp, ch | S3, S4, S5 | #1, #3 |
| R-03 | Gom liên tiếp → thẻ sau thay thẻ trước | AC, E2E, PS, EX | dm, grp, ch | S3 / S5 (không mở hội thoại) | #4, #8 |
| R-04 | Cửa sổ theo cặp (hội thoại, người nhận) | SY (biên 7 / 8 / 9s; 119 / 121s), AC, PS | dm, grp, ch (8s); sup (120s) | S3, S5 | #4, #9 |
| R-05 | Đối tượng nhận dm / group / channel | AC, SEC | dm, grp, ch | S3, S5 + vai: người gửi, thành viên khác, người ngoài (U-X), người đã rời (U-Y), liên công ty (U-Z) | #6, #7 |
| R-06 | `support` giữ nguyên | AC, SY (online / offline — Đ-05), RG | sup | S1, S3, S4, S5 × có / không @mention / giao tin | #9 |
| R-07 | Tắt tiếng | AC, SEC, EX (bật mute giữa cửa sổ) | dm, grp, ch, sup | S6 (+ S3 / S5 để chứng minh mute là nguyên nhân) | #5 |
| R-08 | `task` loại khỏi luồng chat digest | AC, RG, GB (log `task_conversation`) | task | S3, S5 | — |
| R-09 | Phạm vi sự kiện — hành vi cũ giữ nguyên | RG (so baseline bản trước CR) | Omnichannel, thông báo hệ thống / tác vụ (không phải `kind`) | S3, S4, S5 (online bị lọc presence) | — |
| R-10 | Payload FCM + Service Worker (`tag`, `renotify`) | E2E, AC (tag), RG (SW dùng chung), EX | dm, grp, ch, sup + push không phải chat | S3, S5 | #1, #4 |
| R-11 | Không có thiết bị nhận → không gửi | AC, SY, GB (log `no_device`) | dm, grp, ch, sup | S7 | — |
| R-12 | Chuông + bản ghi thông báo | AC, E2E, RG, GB (`PUSH_TYPE_WORKFLOW=false`) | dm, grp, ch, sup | S1 (đã đọc → không bản ghi?), S3, S5 | — |
| R-13 | Log `chat.notify.skipped` (6 `reason`) | GB | task (`task_conversation`), sup (`channel_not_addressed`), mọi kind (`muted`, `window_open`, `already_read`, `no_device`) | S1, S6, S7 | #2, #5 |
| R-14 | Env + rollback | GB (đổi `.env` + reload worker), SY, RG | dm, grp, ch (cửa sổ); sup (`DIGEST_WINDOW`); mọi push Workflow (`PUSH_TYPE_WORKFLOW`) | S3, S5 | — |
| R-15 | Queue / worker / retry | AC (thẻ gọn §6#8), GB (`llen`, retry — **hai cơ chế**: job gom `tries=2` / `backoff=5` TBCH-DOC:94 và `scheduleRetry` của job push TBCH-DOC:97; lỗi FCM có thể đi vào cơ chế thứ hai → case retry chỉ khẳng định "thông báo không bị mất", cơ chế / thời điểm chờ Q-32), PS, EX | grp (nhóm 10 người), ch (kênh lớn) | S3, S5 + 7 thành viên không thiết bị | #8 |

**Bảng 2 — Decision table `kind` × trạng thái người nhận (Expected suy từ TBCH-DOC §1 + §5 + §6; ô `M` = ĐO & GHI, `W` = `Chờ Q-nn`).** Người nhận luôn là thành viên ≠ người gửi, không mute, có thiết bị, trừ khi cột nói khác.

| Trạng thái người nhận | dm | group | channel (tin thường, không @mention) | support (**có** @mention / giao tin) | support (**không** @mention) | task |
|---|---|---|---|---|---|---|
| **S1** đúng hội thoại (tab hiển thị + focus, giữ >= 6s — GA-07) | Không popup; log `already_read` (§6#2) | Như dm | Như dm | Không popup; `already_read` | Không popup; `channel_not_addressed` | Không đi digest (`task_conversation`) |
| **S2** cùng hội thoại, tab nền / mất focus | M (GA-07, Q-07 b) | M | M | M | `channel_not_addressed` | — |
| **S3** hội thoại khác, cùng tab Gopany | Popup sau ~8–10s (§6#3) | Popup ~8–10s (§6#6) | Popup ~8–10s (§6#7) | Người nhận online: **M — Đ-05** (presence giữ → có thể `no_device`, `W` Q-12); sau 120s | Không popup | Theo luật bình luận tác vụ (ngoài digest) — M |
| **S4** màn / tab Gopany khác | Popup ~8–10s | Popup ~8–10s | Popup ~8–10s | M (Đ-05) | Không popup | M |
| **S5** đóng hẳn trình duyệt (§6#1) | Popup ~8–10s (OS phụ thuộc Chrome chạy nền — GA-04, ĐO & GHI) | Như dm | Như dm | Offline: popup sau **120s** (§6#9) | Không popup | M |
| **S6** mute (`muted = 1`, GA-06) | Không popup; log `muted` (§6#5) | Như dm | Như dm | Không popup (GA-06) | Không popup | — |
| **S7** không có thiết bị push | Không gửi; log `no_device` | Như dm | Như dm | Như dm | — | — |
| Người gửi (mọi tab / thiết bị) | Không nhận | Không nhận | Không nhận | Không nhận | — | — |
| Người ngoài hội thoại (U-X) | Không nhận | Không nhận | Không nhận | Không nhận | Không nhận | Không nhận |
| Người đã rời / bị gỡ trong cửa sổ (U-Y) | Bất biến: không nhận nội dung (Q-10) | Như dm | Như dm | Như dm | — | — |

Thời gian "~8–10s" áp theo GA-03 + GA-08 (mục 3.5). Mỗi case ghi **trạng thái người nhận + `kind` + giây gửi tin + giá trị cửa sổ thực** (Q-02 c).

### 1.4 Nhóm test và ước lượng case theo R

**Cách đếm:** mỗi case thuộc **đúng một** R chính (R phụ ghi ở cột Trace). **Nhóm A (theo yêu cầu)** = case bám trực tiếp một kịch bản §6, một quy tắc §1, một giá trị `reason` §5 hoặc một giá trị cấu hình §7 mà tài liệu nêu rõ. **Nhóm B (QA bổ sung)** = biên, bất biến suy ra (trừ bất biến "người gửi không nhận" — nhóm A, mục 1.1), security, trạng thái người nhận không có kịch bản, exploratory chuyển thành case, hồi quy. Số là **ước lượng** (qa-test-case-writer chốt). Cột **Chờ** = ước lượng case `Chờ Q-nn` (không tính phủ). Cột **GB** = ước lượng case cần quyền / công cụ môi trường (`Blocked-env` khi thiếu).

| R | Hạng mục | A | B | Tổng | Chờ | GB | Q chặn (case `Chờ Q-nn` / `Blocked-env`) |
|---|---|---|---|---|---|---|---|
| R-01 | Đang mở đúng hội thoại → không đẩy | 4 | 8 | **12** | 0 | 0 | Q-07 / GA-07 (biên: ĐO & GHI); bước kiểm log là bước phụ — Q-03 |
| R-02 | Hội thoại khác / tab khác / đóng → đẩy | 4 | 14 | **18** | 0 | 0 | Q-18 / GA-04 (đóng hẳn, quyền Notification: ĐO & GHI); Q-13 d (toast hay OS popup) |
| R-03 | Gom → thẻ sau thay thẻ trước | 3 | 5 | **8** | 3 | 0 | Q-04 (số lần nảy, 2 case); Q-05 (nội dung thẻ sau, 1 case) |
| R-04 | Cửa sổ theo cặp 8s / 120s | 4 | 9 | **13** | 0 | 0 | Q-14 / GA-03 (ngưỡng trễ); Q-02 c (giá trị cửa sổ thực) |
| R-05 | Đối tượng dm / group / channel | 4 | 13 | **17** | 0 | 0 | Q-08 (quy mô, @mention: ĐO & GHI); Q-10 (bất biến, không Chờ); Q-17 (U-Z) |
| R-06 | `support` giữ nguyên | 3 | 7 | **10** | 1 | 0 | Q-12 a (cùng luồng NR-SUPPORT-01?, 1 case); Đ-05 (online: theo TBCH-DOC:27, ghi trạng thái) |
| R-07 | Tắt tiếng | 1 | 8 | **9** | 0 | 0 | Q-09 / GA-06 (c: ĐO & GHI) |
| R-08 | `task` loại khỏi digest | 2 | 3 | **5** | 0 | 0 | luật bình luận tác vụ không có trong tài liệu → chỉ assert "không đi digest 8s", phần còn lại ĐO & GHI |
| R-09 | Phạm vi sự kiện giữ nguyên | 3 | 4 | **7** | 0 | 0 | Q-02 b (**cần bản trước CR** để baseline); Q-11 |
| R-10 | Payload FCM + Service Worker | 2 | 10 | **12** | 7 | 0 | Q-05 (nội dung popup, 4 case); Q-06 (bấm thông báo, 3 case); Q-11 (SW dùng chung, không Chờ — so baseline). **Đính chính 2026-11-14:** ước lượng A = 2 tự mâu thuẫn với Chờ = 7 (Chờ là tập con của A). Theo quy ước, case `Chờ Q-05` / `Chờ Q-06` nằm ở nhóm A kèm phần chắc chắn (`tag`, có thẻ); số cũ giữ nguyên để so, số thực ở bảng "Thực tế Phase 3" (A 11 / B 4) |
| R-11 | Không có thiết bị → không gửi | 1 | 4 | **5** | 0 | 0 | Q-03 (bước kiểm log `no_device`) |
| R-12 | Chuông + bản ghi thông báo | 2 | 7 | **9** | 6 | 1 | Q-13 (thời điểm / tab / toast / `already_read`, 5 case); Q-12 d (chuông support, 1 case); Q-15 (`PUSH_TYPE_WORKFLOW=false`, 1 case GB) |
| R-13 | Log `chat.notify.skipped` | 6 | 4 | **10** | 0 | 10 | Q-03 / GA-05 (toàn nhóm `Blocked-env`); Đ-04 (container nào) |
| R-14 | Env + rollback | 3 | 6 | **9** | 3 | 9 | Q-15 (Chờ: Đ-03 "đảo hành vi trước CR" 2 case + hiệu lực sau reload 1 case; toàn nhóm cần Dev / DevOps đổi `.env`) |
| R-15 | Queue / worker / retry | 3 | 5 | **8** | 0 | 7 | Q-03 (`llen`); Q-16 (fault-injection FCM) — chỉ §6#8 phần "thẻ gọn" là black-box |
| **Cộng R-01…R-15** | | **45** | **107** | **152** | **20** | **27** | |
| HQ (hồi quy bổ sung, không trùng R) | HQ-4 đối chiếu NR-SUPPORT-01 (2), HQ-6 SW đăng ký / token / quyền (2), HQ-8 nhắn tin bình thường không chậm / `/read` vẫn chạy (3) | 0 | 7 | **7** | 2 | 0 | Q-12 (2 case HQ-4) |
| **Tổng** | | **45** | **114** | **≈ 159** (khoảng 140–175) | **≈ 22** | **≈ 27** | + ~10 charter X + 4 PS (không đếm) |

#### Thực tế Phase 3 (cập nhật 2026-11-14) — so với ước lượng ở trên

Ba writer đã viết xong (file ghép `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md`, mục 5.3). **Tổng thực tế = 167 case = A 60 / B 107** (ước lượng ≈ 159 = A 45 / B 114; nằm trong khoảng 140–175 đã dự báo, chênh +8 tổng, +15 ở nhóm A, −7 ở nhóm B). Số ước lượng cũ **giữ nguyên** ở bảng trên để thấy chênh. Cột GB lấy từ mục "Thống kê" cuối từng part: đếm **mọi case có quyền / công cụ môi trường dính vào**, gồm cả case chỉ có **một bước** cần quyền (log, `llen`) — rộng hơn cách đếm của ước lượng (toàn case `Blocked-env`).

| Part | R / HQ | Ước lượng A / B / Σ | **Thực tế A / B / Σ** | Chênh Σ | Chờ (A) | GB | Ghi chú |
|---|---|---|---|---|---|---|---|
| P1 | R-01 | 4 / 8 / 12 | **4 / 8 / 12** | 0 | 0 | 4 | GB = bước log `already_read` |
| P1 | R-02 | 4 / 14 / 18 | **4 / 14 / 18** | 0 | 0 | 0 | |
| P1 | R-03 | 3 / 5 / 8 | **4 / 5 / 9** | +1 | **3** (Q-04 ×2, Q-05 ×1) | 0 | |
| P1 | R-04 | 4 / 9 / 13 | **4 / 10 / 14** | +1 | 0 | 2 | GB = bước log `window_open`. Biên **7s / 9s** nằm nhóm A (xem ghi chú dưới bảng) |
| | **Cộng P1** | 15 / 36 / 51 | **16 / 37 / 53** | +2 | **3** | **6** | |
| P2 | R-05 | 4 / 13 / 17 | **4 / 13 / 17** | 0 | 0 | 1 | GB = bước `llen` ở một case kênh lớn (nhóm B) |
| P2 | R-06 | 3 / 7 / 10 | **3 / 7 / 10** | 0 | **1** (Q-12) | 2 | GB = bước log |
| P2 | R-07 | 1 / 8 / 9 | **1 / 8 / 9** | 0 | 0 | 1 | GB = bước log `muted` |
| P2 | R-08 | 2 / 3 / 5 | **2 / 3 / 5** | 0 | 0 | 1 | GB = log `task_conversation` (toàn case) |
| P2 | R-09 | 3 / 4 / 7 | **3 / 4 / 7** | 0 | 0 | 0 | Một số bước cần bản trước CR (Q-02 b), không tính GB |
| P2 | R-12 | 2 / 7 / 9 | **3 / 7 / 10** | +1 | **1** (Q-12 + Q-13, cùng một case `[TBCH_32]`) | 1 | GB = `PUSH_TYPE_WORKFLOW=false` (toàn case, Q-15) |
| | **Cộng P2** | 15 / 42 / 57 | **16 / 42 / 58** | +1 | **2** | **6** | |
| P3 | R-10 | 2 / 10 / 12 | **11 / 4 / 15** | +3 | **7** (Q-05 ×4, Q-06 ×3) | 0 | Chờ nằm ở nhóm A kèm phần chắc chắn (`tag`, có thẻ) — sửa mâu thuẫn A = 2 vs Chờ = 7 của ước lượng |
| P3 | R-11 | 1 / 4 / 5 | **1 / 4 / 5** | 0 | 0 | 4 | Bước log ở case A; ba case B dựng "không có thiết bị" |
| P3 | R-13 | 6 / 4 / 10 | **6 / 4 / 10** | 0 | 0 | 10 | Toàn nhóm `Blocked-env` khi thiếu quyền log |
| P3 | R-14 | 3 / 6 / 9 | **7 / 4 / 11** | +2 | **3** (Q-15) | 11 | Toàn nhóm cần Dev / DevOps đổi `.env` |
| P3 | R-15 | 3 / 5 / 8 | **3 / 5 / 8** | 0 | 0 | 7 | Một case black-box (thẻ gọn §6#8); còn lại `llen` / retry / `overflow` |
| P3 | HQ-4 | 0 / 2 / 2 | **0 / 2 / 2** | 0 | 0 (chỉ đo; Q-12 ghi ở Note) | 0 | Nhóm B, ĐO & GHI |
| P3 | HQ-6 | 0 / 2 / 2 | **0 / 2 / 2** | 0 | 0 | 0 | Nhóm B |
| P3 | HQ-8 | 0 / 3 / 3 | **0 / 3 / 3** | 0 | 0 | 1 | Nhóm B; GB = bước `llen` ở một case tải nhóm 10 |
| | **Cộng P3** | 15 / 36 / 51 | **28 / 28 / 56** | +5 | **10** | **33** | |
| | **TỔNG** | **45 / 114 / ≈ 159** | **60 / 107 / 167** | **+8** | **15** (3 + 2 + 10) | **45** | 31 case toàn bộ cần quyền (`Blocked-env`) + 14 case chỉ một bước |

**Ghi chú đọc bảng thực tế:**

- **Chờ nhóm A = 15** (3 + 2 + 10), phân theo câu hỏi: Q-04 ×2, Q-05 ×5, Q-06 ×3, Q-12 ×2, Q-13 ×1, Q-15 ×3 — `[TBCH_32]` Chờ đồng thời Q-12 và Q-13 nên đếm một lần trong 15 (chi tiết mục 5.2). Ước lượng cũ ≈ 22 vì còn gồm 5 case chuông Q-13 và 2 case HQ-4: **các case còn lại** về chuông (Q-13 / Q-29) được xếp **nhóm B "ĐO & GHI + Cần chốt"**, hai case HQ-4 ở nhóm B chỉ đo → **không** tính là `Chờ` nhóm A. *(Đính chính 2026-11-14, SF-10: bản trước ghi Q-13 không có case Chờ nhóm A.)*
- **R-04 — biên 7s / 9s ở nhóm A**, biên 8s và support 119s / 121s ở nhóm B. Lý do: mục 3.4 coi "mốc 7 phải **gộp**, mốc 9 phải **tách**" là Pass / Fail; mốc 8 (đúng biên) hai kết quả đều hợp lệ nên chỉ ĐO & GHI. Support 119s / 121s là biên QA bổ sung (nhóm B); mỗi case > 10 phút (mục 3.4, lưu ý thực thi).
- **Gray-box 45 ≠ 27:** ước lượng 27 chỉ đếm case `Blocked-env` toàn phần; thực tế 31 case toàn phần + 14 case có một bước cần quyền. Case chỉ một bước vẫn chạy phần popup (black-box) — chỉ bước log / `llen` ghi `Blocked-env` (GA-05).
- **Số liệu "Cách đọc số phủ" bên dưới (≈ 159 / ≈ 132 / ≈ 113 / ≈ 27 / ≈ 20) là số ước lượng**, giữ để so; số **thực tế** (đếm lại từ file test case 2026-11-14) ghi ngay cạnh từng dòng — khi báo cáo độ phủ dùng số thực tế.

**Cách đọc số phủ trung thực (GA-01 + GA-05):**

- **Quy ước hai mức "tính phủ" (thêm 2026-11-14):** **phủ thiết kế** = case nhóm A **không `Chờ`**, đã viết đủ bước và Expected chấm được, **gồm cả case gray-box đã viết đủ** — đây là con số "case tính phủ" ở mục Thống kê của file test case và là số review design dùng. **Phủ thực thi** = case phủ thiết kế **đã chạy, có evidence**; case hoặc bước gray-box thiếu quyền ghi `Blocked-env` — **không phải Pass, không tính phủ thực thi** (GA-05). Exit ở mục 4.2 tính theo phủ thực thi. Case `Chờ Q-nn` và nhóm B (`ĐO & GHI`) không tính ở cả hai mức. Ở mục 1.4, 3.3, 4.2, cụm "không tính phủ" đi với `Blocked-env` nghĩa là **không tính phủ thực thi**.
- **10/15 mã R có ít nhất một kịch bản §6** (đếm từ cột §6# của Bảng 1; cùng tập mã với INTAKE §2.2): R-01, R-02, R-03, R-04, R-05, R-06, R-07, R-10 (#1, #4), R-13 (#2, #5), R-15 (#8). **5/15 không có kịch bản nào:** R-08, R-09, R-11, R-12, R-14 — chỉ có quy tắc / bảng (INTAKE §2.3) → case của chúng là nhóm A "theo giá trị tài liệu" hoặc nhóm B. Trong 10 mã có kịch bản, R-10, R-13, R-15 chỉ được §6 nêu một vế (INTAKE §2.3). *(Đính chính 2026-11-14, SF-9: bản trước ghi 7/15, bỏ sót R-10, R-13, R-15.)*
- *Ước lượng:* black-box **chạy được ngay khi có build** ≈ 159 − 27 (gray-box) = **≈ 132**; trong đó `Chờ` ≈ 19 (20 + 2 − 3 trùng R-14) → **≈ 113 case black-box tính vào độ phủ**. **Thực tế:** tổng **167 = A 60 / B 107**; trừ 31 case gray-box cả case (A 17 / B 14) còn **136 case có phần black-box chạy được khi có build** (A 43 / B 93; 14 case trong đó có một bước gray-box: A 9 / B 5). `Chờ` nhóm A = **15** → **phủ thiết kế nhóm A = 45** = **23** black-box thuần + **8** có một bước gray-box + **14** gray-box cả case. Khi có build nhưng chưa có quyền gray-box: phủ thực thi tối đa **31** case nhóm A (23 + 8; riêng bước log của 8 case ghi `Blocked-env`). Số "≈ 113" gộp cả nhóm B; theo quy ước của file test case, nhóm B không tính phủ.
- *Ước lượng:* **≈ 27 case gray-box** = `Blocked-env` tới khi Q-03 (log / `llen`), Q-15 (đổi env), Q-16 (FCM lỗi) có quyền; **không tính phủ thực thi** và không Pass khi chưa chạy. **Thực tế:** gray-box **45** = A 26 (17 cả case + 9 một bước) / B 19 (14 cả case + 5 một bước). 14 case gray-box cả case nằm trong phủ thiết kế nhóm A: R-08 ×1, R-12 ×1, R-13 ×6, R-14 ×4, R-15 ×2 → thiếu quyền thì **phủ thực thi của R-13 và R-14 = 0**; R-11 cũng chưa được chứng minh, vì hành vi `no_device` chỉ quan sát được ở bước log (gray-box) của case nhóm A duy nhất — ghi rõ ở báo cáo.
- Kịch bản §6 có **phần gray-box nằm trong bước** (§6#2 và #5 yêu cầu `reason`; §6#8 yêu cầu `llen`): case vẫn chạy phần popup có / không (black-box, tính phủ); phần `reason` / `llen` ghi `Blocked-env` ở bước đó (GA-05).
- *Ước lượng:* ĐO & GHI (không Pass / Fail) ≈ 20 case (GA-07 biên, Q-08 quy mô, Q-09 c, Q-14 trễ, Q-17, Q-18, thời điểm chuông, v.v.): chạy nhưng **không tính phủ**. **Thực tế:** 107 / 107 case nhóm B có `ĐO & GHI`; nhóm A: 0.

### 1.5 Giả định minh bạch

GA-01…GA-07 giữ nguyên INTAKE §10 (không chép lại câu chữ, chỉ nêu phạm vi + điều kiện số phủ). **GA-08…GA-11 là giả định mới của plan** (cho flaky / dữ liệu / automation).

| GA | Từ Q | Giả định áp trong plan + case (rút gọn) | Điều kiện số phủ |
|---|---|---|---|
| **GA-01** | Q-01 | `TBCH-DOC` §1 + §2 + §5 + §6 = yêu cầu hiệu lực để test đối chiếu; **Pass = đúng như tài liệu Dev mô tả**, không khẳng định đúng nghiệp vụ | **Toàn bộ** |
| **GA-02** | Q-04 | "Không xếp chồng" = **số thẻ của một hội thoại <= 1** (`registration.getNotifications()` lọc `tag = chat-conv-{id}` / Notification Center) tại mọi thời điểm; số lần nảy / âm thanh = ĐO & GHI, `Chờ Q-04`; §6#4 không assert "đúng 1 popup" | R-03, R-15 phần thẻ gọn |
| **GA-03** | Q-14 | Đến trong ~8–10s là đạt; **sớm hơn 8s = Fail**; trễ hơn 10s = ĐO & GHI, defect Thấp nếu lặp; `llen` về 0 trong 10s sau khi ngừng nhắn = đạt | R-02, R-04, R-05 (timing), R-15 |
| **GA-04** | Q-18 | Phạm vi nghiệm thu = **Chrome desktop**, hai profile tách biệt, HTTPS, quyền Notification đã cấp; trình duyệt khác, mobile, "đóng hẳn" theo OS = ĐO & GHI | R-02 S5, matrix thiết bị |
| **GA-05** | Q-03 | Chưa có quyền gray-box → phần `reason` log và `llen` ghi `Blocked-env`; popup có / không vẫn chạy; regression E2E đánh dấu `Automation candidate` (Playwright), chưa viết mã | **Nhóm GB (ước lượng 27; thực tế 45 case có bước / toàn case cần quyền — mục 1.4)**, bước log trong R-01 / R-07 / R-11 |
| **GA-06** | Q-09 | Mute chặn **mọi** tin kể cả @mention (TBCH-DOC:143 không ghi ngoại lệ); bật mute giữa cửa sổ = ĐO & GHI | R-07 |
| **GA-07** | Q-07 | "Đang mở đúng hội thoại" = tab hiển thị + cửa sổ focus + hội thoại đang chọn, giữ >= 6s; tab nền / mất focus / thiết bị khác = ĐO & GHI | R-01 |
| **GA-08** *(mới)* | — | **Cách đo và dung sai:** `t0` = lúc response gửi tin của A trả về (hoặc `createdAt` hiển thị); `t1` = lúc thẻ xuất hiện ở B; hai profile **cùng một máy** (cùng đồng hồ). Dung sai đo **±0.5s**: "sớm" chỉ tính khi `t1 − t0 < W − 0.5` (W = cửa sổ thực, mặc định 8s). Nếu W khác 8 (Q-02 c) thì ngưỡng "đạt" = `W` đến `W + 2` | R-02, R-04, R-05, R-06 (W = 120) |
| **GA-09** *(mới)* | — | **Case âm tính ("không popup") quan sát >= 30s** sau khi gửi (không phải 10s; job + FCM + OS có thể trễ), lặp >= 3 lần, **xoá thẻ cũ trước mỗi lần** để không nhầm thẻ tồn đọng; **bất kỳ popup nào trong cửa sổ quan sát = Fail** (không "đa số") | R-01, R-05, R-06, R-07, R-08, R-11 |
| **GA-10** *(mới)* | — | **Cách ly cửa sổ:** key `chat:notify:window:{convId}:{staffId}` còn sống tới W + job + dư → giữa hai case cùng cặp (hội thoại, người nhận) chờ **>= 15s** (support **>= 135s**) hoặc dùng hội thoại khác; con trỏ đã đọc của B được dọn bằng cách B mở và đọc hết hội thoại trước mỗi case | Mọi case timing |
| **GA-11** *(mới)* | Q-20 | **Automation chỉ assert phần quan sát được trong trang:** `registration.getNotifications()` (tag, số thẻ, thời điểm); **popup OS, "đóng hẳn trình duyệt", DND, Chrome chạy nền KHÔNG tự động hoá được** → thủ công, có video + đồng hồ | mục 3.4 |

Nếu BA / Dev trả lời khác một giả định → rà lại toàn bộ case đã tính phủ thuộc cột phải, vai test data và số liệu **trước** sign-off.

### 1.6 Phạm vi hồi quy (HQ)

> **Đặt tên:** intake §8 gọi hồi quy là "R1…R8" (trùng chữ R với trục R-01…R-15). Plan đặt lại là **HQ-1…HQ-8** để không lẫn; ánh xạ 1-1 với intake §8 (R1 → HQ-1 …).

Chỉ ghi **phạm vi**; **không sửa file của feature khác**. Mọi HQ so với **baseline bản trước CR** (Q-02 b) — không có baseline → Note "không có baseline", chỉ so với mô tả TBCH-DOC:29-32.

| Mã | Phạm vi hồi quy | Spec / nguồn đối chiếu | Ưu tiên | Ghi chú |
|---|---|---|---|---|
| **HQ-1** | **Push Zalo / Facebook (Omnichannel)** vẫn như trước build: không bỏ presence, không `chat-conv-{id}`, không cửa sổ 8s; tag / `renotify` của SW mới không lan sang | TBCH-DOC:29, :32; G027 chỉ là tham chiếu Zalo (INTAKE X1) | Blocking | Q-11 (SW dùng chung), Q-02 b. Case ở R-09 |
| **HQ-2** | **Thông báo hệ thống / tác vụ khác** (ví dụ giao việc): tức thì, `workflow-{notificationId}`, giữ presence, không nảy lại do `renotify` | TBCH-DOC:29 | Blocking | Q-11. Case ở R-09 |
| **HQ-3** | **Bình luận tác vụ (`kind=task`)**: không đi digest chat, log `task_conversation`, khóa `workflow-{id}`, giữ presence | TBCH-DOC:28, :141 | Cao | Case ở R-08 |
| **HQ-4** | **`support`** giữ nguyên: 120s, mention / giao tin, giữ presence — **và đối chiếu NR-SUPPORT-01** (cùng nền Workflow, `kind=support`): case **`[SUP1_44]`, `[SUP1_45]`, `[SUP1_48]`** (`wiki/qa/test-cases/NR-SUPPORT-01-S1.md:75-79`; **đính chính 2026-11-14 theo đọc lại file:** `[SUP1_44]` và `[SUP1_48]` chỉ lọc **frame WebSocket** (không mở Trung tâm thông báo); chỉ `[SUP1_45]` mở Trung tâm thông báo, và là **khẳng định phủ định** — "không có thông báo nào của ghi chú") và **Q-19 của INTAKE-SUP** (`INTAKE-SUP:217`, "thông báo đẩy có áp cho SUPPORT không") | TBCH-DOC:27, :142, :183; NR12:156 (FR-20), NR12:279 (BR-29); INTAKE §4 X5 | Cao | **Nguy cơ thật = xanh giả ở `[SUP1_45]`:** nếu bản ghi chuông chỉ lưu lúc `deliver()` (TBCH-DOC:67-69) thì với support có độ trễ D = 120s, Trung tâm thông báo vẫn rỗng ở thời điểm `[SUP1_45]` mở (ngay sau khi gửi) → assert "không có thông báo" **Pass vì chưa kịp có bản ghi**, không phải vì ghi chú không sinh thông báo; bản ghi xuất hiện muộn hơn sẽ lọt qua. `[SUP1_44]` / `[SUP1_48]` chỉ đo frame WebSocket nên không dính thời điểm lưu bản ghi chuông. **Không chạy lại `[SUP1_45]` (và không sửa 3 case SUP1) cho tới khi Dev trả lời Q-12 d / Q-13.** Hai case HQ-4 của plan này chỉ **đo và ghi** thời điểm bản ghi chuông cho support để làm bằng chứng cho Dev / BA |
| **HQ-5** | **Chuông và Trung tâm thông báo web:** vẫn nhận bản ghi + WebSocket; `PUSH_TYPE_WORKFLOW=false` không làm mất chuông | TBCH-DOC:67-69, :194 | Cao | Case ở R-12 |
| **HQ-6** | **Service Worker dùng chung:** đăng ký, token FCM, quyền Notification, bấm vào thông báo mở đúng đích sau khi đổi cách đọc `tag`; thông báo cũ không còn dựa vào `payload.collapseKey` | TBCH-DOC:106-107 | Blocking | Q-11. Chạy lại sau **mọi** lần Dev build lại SW (`pnpm build:sw`) |
| **HQ-7** | **Queue / worker:** các queue Workflow khác (`realtime`, `goni-agent`, `task-bulk`, `automation`, …) vẫn được tiêu thụ sau khi thêm supervisor `local`; `automation` giữ `tries=1`, `timeout=85` | TBCH-DOC:99, :125 | Trung bình | Gray-box (Q-03). Case ở R-15 |
| **HQ-8** | **Nhắn tin bình thường:** gửi / nhận tin trong chat nội bộ không chậm vì job gom; FE đánh dấu đã đọc sau 1–6s vẫn chạy | TBCH-DOC:16 | Cao | 3 case HQ bổ sung |

Chạy lại **HQ-1, HQ-2, HQ-6** sau mỗi lần Dev sửa / build lại SW hoặc `PushAudienceResolver` / `WorkflowPushContentBuilder`. Ứng viên `wiki/qa/regression-suite/` khi ổn định (GA-05, GA-11: manual + Playwright candidate).

## 2. Test types áp dụng

Intake: `lane = high-risk`; flags `flaky-risk`, `regression-scope`, `cross-service-e2e`, `security-test` — hai mã sau là **hard gate QA** theo `wiki/RISK_LANES.md:180-181` (chi tiết mục 5). Mức chạm: `cross-service-e2e` — một codebase `hrm-api`, contract queue đã có test Dev, phần QA verify là hợp đồng `notification.tag` BE ↔ FCM ↔ Service Worker bằng E2E; `security-test` — audience + rò preview, thêm case negative bắt buộc nếu Dev xác nhận Q-10 "không kiểm lại quyền lúc `deliver`", bật thêm `multi-tenant-isolation` nếu Dev xác nhận Q-17 "cache key / token không tách công ty". **2 hard gate** (đính chính 2026-11-14; bản trước ghi 0). `testDepth` = Happy + Edge + Error đủ R-01…R-15 + 9 kịch bản §6 × bốn `kind` × trạng thái người nhận × cửa sổ (8s, 120s) + security black-box + exploratory + regression.

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | 9 kịch bản §6 + quy tắc R-01…R-07 trên Chrome thật, hai profile A / B (TBCH-DOC:171). Mỗi kịch bản §6 >= 1 case **không Chờ**. Kịch bản §6 là AC-source (không phải spec BA — GA-01) |
| System / E2E | ✅ | **System:** decision table Bảng 2 (`kind` × trạng thái người nhận × mute × @mention × thiết bị); state-transition người nhận (đóng / tab nền / hội thoại khác / đúng hội thoại); biên thời gian quanh 8s (tin ở giây 7, 8, 9) và 120s (support: 119 / 121s). **E2E** (`cross-service-e2e`): FE → BE → Redis / worker → FCM → Service Worker → thẻ; `tag = chat-conv-{id}` thay thẻ; bấm thông báo (Q-06); tắt `PUSH_TYPE_WORKFLOW` chuông vẫn chạy |
| Security (black-box) | ✅ | Flag `security-test`: người ngoài (U-X), người gửi, người đã rời / bị gỡ trong cửa sổ (U-Y, Q-10), người mute, liên công ty (U-Z, Q-17) không nhận; preview không lộ cho người sai; log không chứa nội dung tin (R-13 B). **Bất biến vi phạm = bug cao** |
| Regression | ✅ | `regression-scope`: HQ-1…HQ-8 (mục 1.6); HQ-1 / HQ-2 / HQ-6 sau mỗi lần sửa; so baseline bản trước CR |
| Exploratory | ✅ | high-risk + `flaky-risk`. Charter X (ĐO & GHI): **X1** mạng chậm làm `/read` trễ > 8s (TBCH-DOC:192; Chrome DevTools throttling / chặn request); **X2** đổi tab, thu nhỏ cửa sổ, khóa màn hình; **X3** hai tab cùng tài khoản; **X4** hai thiết bị / profile cùng tài khoản (B2); **X5** Do Not Disturb / Focus Assist; **X6** token FCM bị ghi đè giữa profile (TBCH-DOC:171); **X7** tin gửi đúng ranh giới cửa sổ (giây 7.8–8.2); **X8** tin xoá / thu hồi / sửa trong cửa sổ (Q-10 b); **X9** tin ảnh / file / emoji / @mention trong group và channel (Q-05 c); **X10** spam kênh lớn / nhiều người gửi cùng lúc (Q-08 b) |
| Accessibility (a11y) | ☐ **không bật — ngoại lệ có chủ ý** | Không có UI do Gopany dựng; thông báo là thành phần OS / trình duyệt (mục 1.2). Chỉ ĐO & GHI chữ tiêu đề / nội dung popup (Q-05) |
| Perf-smoke | ✅ | **ĐO & GHI, không assert** (trừ ngưỡng "sớm" GA-03): **PS-01** thời gian gửi → popup (§6#1, #3, #6, #7; mọi case timing — số mẫu >= 3 / case); **PS-02** số lần nảy + số thẻ tại mọi thời điểm trong §6#4 (Q-04); **PS-03** `llen('queues:task-notifications')` về 0 sau §6#8 (TBCH-DOC:164, :182; gray-box); **PS-04** thời điểm bản ghi chuông xuất hiện (8s / 120s — Q-13 a). Không thay perf test chuyên sâu |
| API (REST-assured / Karate) | ☐ (có điều kiện) | Chỉ khi Dev cấp endpoint gửi tin / `POST /chat/conversations/{id}/read` để điều khiển thời gian (Q-02, Q-03). Không bịa endpoint |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** (TBCH-DOC:100) — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env (config inline):** local / staging / uat. **Chưa rõ môi trường nào có đủ build** (Q-02): BE `2e79b11d8` (nhánh `cr/260910002_305/chientv`, MR mới ở dạng "new", TBCH-DOC:4-7) và FE `eff1e92d0` (commit local, SW phải build lại `pnpm build:sw`, TBCH-DOC:8, :107). **Chạy chính = môi trường test Dev chỉ định** (staging / dev) có cả hai commit, HTTPS (bắt buộc cho Service Worker), Firebase project **tách khỏi production** (tránh đẩy push tới người thật), worker + Redis chạy. **Local** chỉ dùng nếu Dev cấp docker: lệnh gray-box của tài liệu viết cho `worker` trên local (TBCH-DOC:153, :162), dễ cấp quyền nhất. **uat** smoke R-02 / R-03 / R-05 / R-07 + HQ-1, HQ-2, HQ-6 trước go-live.
- **Phải đọc / ghi ở đầu mỗi vòng (Q-02 c):** giá trị thực `CHAT_NOTIFY_FAST_WINDOW`, `CHAT_NOTIFY_DIGEST_WINDOW`, `PUSH_TYPE_WORKFLOW` trên môi trường test (tài liệu chỉ có mặc định 8 / 120, TBCH-DOC:117, :120). Mọi ngưỡng thời gian trong case tính theo giá trị **thực** (GA-08).
- **Bản trước CR (baseline):** build / môi trường cũ song song để chụp baseline HQ-1, HQ-2, HQ-3, R-09 (Q-02 b). Không có → Note, không Pass / Fail theo baseline.
- **Máy + trình duyệt (TBCH-DOC:171, INTAKE §6):** Chrome desktop >= 2 profile tách biệt (A gửi, B nhận), quyền Notification cấp cho từng profile; thêm profile C, profile X (người ngoài), profile B2 (thiết bị thứ hai của B). **Hai profile cùng một máy** (cùng đồng hồ — GA-08). Tắt Do Not Disturb / Focus Assist khi chạy case chính; chỉ bật ở charter X5. Ghi `Chrome version – OS – build FE / BE – giá trị W`.
- **"Đóng hẳn trình duyệt" (§6#1, TBCH-DOC:175):** kết quả phụ thuộc OS và cài đặt Chrome "tiếp tục chạy ứng dụng nền khi đóng Chrome" → chạy cả hai trạng thái, **ĐO & GHI** (GA-04, Q-18 b); không Fail nếu popup không đến khi Chrome không chạy nền.
- **Ràng buộc người gửi khi "đóng hẳn" (bổ sung 2026-11-14):** hai profile của **cùng một bản Chrome dùng chung tiến trình**. Thoát Chrome để "đóng hẳn" người nhận B sẽ đóng luôn cả người gửi A; ngược lại nếu chỉ đóng cửa sổ của B mà A còn mở thì tiến trình Chrome vẫn sống nhờ A → không còn là "đóng hẳn" và kết quả popup bị nhiễu. Do đó **người gửi A phải chạy ở kênh Chrome khác (Beta / Canary) trên cùng máy, hoặc ở máy khác** (máy khác → ghi chênh lệch đồng hồ, GA-08). Yêu cầu hai profile tách biệt ở TBCH-DOC:171; ràng buộc tiến trình chung là kiến thức về Chrome của QA, không nằm trong tài liệu nguồn. Thêm vào phụ thuộc mục 3.6 (#14).
- **Chưa có thông tin:** URL, tài khoản, Firebase project, giá trị env, OS; chặn **thực thi**, không chặn viết case (Q-02).

### 3.2 Chiến lược dữ liệu test

> Tên tạm do QA đặt (dùng trong case); tài khoản thật điền khi Dev cấp (Q-02, Q-19). **Không** dùng tài khoản / hội thoại production. **Lưu ý về nguồn profile:** yêu cầu "hai profile Chrome tách biệt" nằm ở **TBCH-DOC:171** (khối TIP §6), không phải TBCH-DOC:162-163 (đó là lệnh `llen`).

**Tài khoản + profile (mỗi profile Chrome đăng nhập đúng một tài khoản — tránh Service Worker / token FCM ghi đè, TBCH-DOC:171):**

| Mã | Dữ liệu | Profile | Dùng cho |
|---|---|---|---|
| **U-A** | Nhân sự gửi | P-A | Người gửi mọi kịch bản; "trừ người gửi". **Case S5 "đóng hẳn trình duyệt": P-A chạy ở kênh Chrome khác (Beta / Canary) hoặc máy khác**, không cùng bản Chrome với P-B (mục 3.1) |
| **U-B** | Nhân sự nhận chính | P-B | Người nhận chính (mọi trạng thái S1…S7) |
| **U-C** | Thành viên thứ ba | P-C | group / channel; người gửi thứ hai; dùng làm **U-Y** (bị gỡ trong cửa sổ) sau khi seed |
| **U-B2** | Cùng tài khoản U-B trên profile / thiết bị thứ hai | P-B2 | Đa thiết bị (R-02, X4); hai tab cùng tài khoản (X3) |
| **U-X** | Nhân sự **không** thuộc nhóm / kênh | P-X | Security: người ngoài không nhận (R-05) |
| **U-Y** | Nhân sự đã rời / bị gỡ **trong** cửa sổ | (U-C đổi vai) | Q-10 |
| **U-Z** | Nhân sự công ty khác (nếu có) | P-Z | Q-17 (ĐO & GHI); không có → bỏ, ghi rủi ro |
| **U-M1…U-M7** | **7 tài khoản thành viên không đăng ký thiết bị** (chỉ nằm trong nhóm 10 người) | không cần profile | §6#8: tải 9 cặp (hội thoại, người nhận) mà chỉ cần 3–4 profile thật; đồng thời kiểm `no_device` ở quy mô (R-11) |

**Hội thoại cần dựng sẵn (seed hoặc tạo tay — Q-19):**

| Mã | Dữ liệu | Dùng cho |
|---|---|---|
| **CV-dm** | Nhiều cặp: A–B, A–C, B–C (đủ cặp để tránh dùng lại cặp còn cửa sổ — GA-10) | §6#1–#5 |
| **CV-group** | Nhóm A, B, C (3 người) | §6#6 |
| **CV-group10** | Nhóm 10 người = A, B, C + U-M1…U-M7 | §6#8 (R-15, R-03) |
| **CV-channel-proj / CV-channel-gen** | Kênh dự án và kênh chung có A, B, C và **không** có U-X; thêm 1 kênh lớn (>= 30 thành viên) nếu Dev seed được | §6#7, R-05, Q-08 |
| **CV-support** | Hội thoại ticket hỗ trợ (`kind=support`), B là người được giao / có thể @mention; thêm 1 hội thoại có người không được giao | §6#9, R-06, Q-12 |
| **CV-task** | Hội thoại bình luận tác vụ (`kind=task`) | R-08 |
| **CV-mute-dm / -grp / -ch / -sup** | Hội thoại B đã mute, mỗi `kind` một cái | §6#5, R-07 |
| **OMNI** | Hội thoại Zalo / Facebook với người nhận có push | HQ-1, R-09 |
| **SYS** | Sự kiện thông báo hệ thống / tác vụ khác (ví dụ giao việc cho B) | HQ-2, R-09 |

**Quy tắc dữ liệu:**

1. **Cách ly cửa sổ (GA-10):** dùng hội thoại mới hoặc dọn con trỏ đã đọc (B mở đọc hết) trước mỗi case; cùng cặp chờ >= 15s (support >= 135s). Hạn chế đã biết: nhân sự đã mở hội thoại ở case trước làm lệch con trỏ đã đọc (INTAKE §6).
2. **Xoá thẻ thông báo cũ** (Notification Center + `getNotifications()` của B) trước **mỗi lần lặp** — tránh thẻ tồn đọng làm đỏ / xanh nhầm (GA-09).
3. **Nội dung tin test có nhãn duy nhất** (`TBCH-<mã case>-<số lần>-<giây>`) để khớp thẻ với tin và để Dev truy log theo tin.
4. **Tenant isolation:** flag `multi-tenant-isolation` **không** bật (INTAKE §3, `watch`). Cache key `chat:notify:window:{convId}:{staffId}` không chứa công ty (TBCH-DOC:54); ID hội thoại / nhân sự có duy nhất toàn hệ thống không? → Q-17. **Chiến lược tạm:** toàn bộ dữ liệu cùng một công ty; **1 case ĐO & GHI** với U-Z (nhân sự công ty khác, nếu Dev cấp) để xem hội thoại cùng ID / cùng trình duyệt có lộ preview không; bật flag `multi-tenant-isolation` (hard gate QA, `wiki/RISK_LANES.md:180-181`) + case negative cross-tenant bắt buộc nếu Dev xác nhận Q-17 (một người nhiều công ty cùng token).
5. **Tài khoản thật không ghi mật khẩu vào wiki chung** — chỉ bảng tài khoản test của team.

### 3.3 Điều kiện gray-box (GA-05, Q-03, Q-15, Q-16)

Quan sát nội bộ **không phải black-box** — QA không mặc định có quyền. Gom lại để Dev / DevOps cấp một lần:

| Nhóm | Cần gì | R | Mặc định khi thiếu |
|---|---|---|---|
| Log `chat.notify.skipped` | `docker exec <worker / workflow-worker / worker-v2> grep -a 'chat.notify.skipped' storage/logs/laravel.log` hoặc Horizon / log tập trung; biết `reason` nào ghi ở container nào (Đ-04). **Cấu hình múi giờ hai container khác nhau** (TBCH-DOC:128: `WORKFLOW_APP_TIMEZONE=Asia/Ho_Chi_Minh` cho `workflow-worker`, "tách biệt với `worker-v2` chạy `UTC`"); tài liệu không nói giờ trong dòng log ghi theo múi giờ nào → **nếu log ghi theo múi giờ ứng dụng** thì lọc log theo giờ gửi tin phải **quy đổi múi giờ** trước khi so, tránh kết luận "không có log" do lệch giờ (suy luận QA; xác nhận cùng Q-03 b) | R-13 + bước log của R-01 / R-07 / R-08 / R-11 / R-06 | `Blocked-env`; assert popup có / không vẫn chạy |
| Backlog queue | `Redis::llen('queues:task-notifications')` qua `php artisan tinker` (TBCH-DOC:162). **(a) Container:** lệnh của tài liệu dùng container `worker`, chỉ có ở **local** (TBCH-DOC:127); dev / staging / preprod / prod dùng `workflow-worker` (TBCH-DOC:128) → đổi tên container khi chạy ngoài local (Q-35). **(b) Giới hạn có thể có của `llen` — suy luận QA, tài liệu không nói, chờ Q-35:** job gom được dispatch với `delay = ttl` (TBCH-DOC:58); theo cách hàng đợi Redis của Laravel thường lưu job trì hoãn ở một khóa riêng, `llen` có thể **không đếm** job gom còn delay. Nếu Dev xác nhận đúng vậy thì "về 0" của §6#8 (TBCH-DOC:164, :182) dễ **pass tầm thường** (đang trống chỉ vì job còn delay). Trong lúc chờ Q-35: giữ Expected "`llen` về 0" theo tài liệu và đo **kèm thời điểm popup cuối** của kịch bản (t = giây thẻ cuối cùng xuất hiện + W) để đọc kết quả thận trọng — `llen` về 0 trước mốc đó chưa đủ để kết luận mọi job đã chạy | R-15, PS-03 | `Blocked-env`; chỉ black-box "thẻ gọn" |
| Đổi env + reload worker | `.env` (`CHAT_NOTIFY_FAST_WINDOW`, `CHAT_NOTIFY_DIGEST_WINDOW`, `PUSH_TYPE_WORKFLOW`) + reload worker; biết có phải xoá config cache; khóa cửa sổ cũ với TTL cũ (Q-15 b) | R-14, R-12 (`PUSH_TYPE_WORKFLOW`) | **Cần Dev / DevOps đổi** — QA không tự đổi; `Blocked-env` |
| Fault-injection FCM | Làm FCM lỗi tạm thời: đổi credential / chặn mạng worker (Q-16) | R-15 (retry). **Hai cơ chế trong tài liệu:** job gom `tries=2` / `backoff=5` (TBCH-DOC:94) và `scheduleRetry` của job push (TBCH-DOC:97); lỗi FCM có thể đi vào cơ chế thứ hai → case retry **chỉ khẳng định "thông báo không bị mất"**; cơ chế / thời điểm chờ **Q-32** (không assert `backoff = 5`) | `Blocked-env`, ĐO & GHI |
| Truy vấn bảng `notifications` | Xem thời điểm lưu bản ghi chuông (Q-13) | R-12 | Chỉ quan sát chuông trên UI |
| Build trước CR | Bản cũ để baseline (Q-02 b) | R-09, HQ-1…HQ-4 | Note "không có baseline" |

Thiếu "Log" → toàn bộ **R-13 (10 case)** không tính **phủ thực thi**. Thiếu "Đổi env" → toàn bộ **R-14 (11 case thực tế; ước lượng ban đầu 9)** không tính **phủ thực thi**. Các case nhóm A không `Chờ` trong hai nhóm này vẫn thuộc phủ thiết kế (quy ước hai mức ở mục 1.4).

### 3.4 Chiến lược chống flaky (flag `flaky-risk`)

**Nguồn flaky đã biết:** (i) cửa sổ 8s / 120s + job delay + queue + FCM + OS ("~8–10s", TBCH-DOC:175-181); (ii) **đua** giữa FE đánh dấu đã đọc sau 1–6s (`POST /read`) và job 8s (TBCH-DOC:16, :192); (iii) `Cache::add` theo cặp (hội thoại, người nhận) làm trạng thái còn sót giữa các case; (iv) retry có thể cộng dồn trễ (Đ-06) — job gom `tries=2` / `backoff=5` (TBCH-DOC:94) hoặc `scheduleRetry` của job push (TBCH-DOC:97), chưa rõ cái nào chạy khi FCM lỗi (Q-32); (v) Service Worker / token FCM ghi đè giữa profile (TBCH-DOC:171); (vi) Do Not Disturb, Chrome chạy nền, thẻ tồn đọng.

**1. Cách đo (GA-08).**
- Mốc `t0` = lúc response gửi tin của A trả về (hoặc `createdAt` của tin), `t1` = lúc thẻ xuất hiện ở B; hai profile **cùng một máy** nên cùng đồng hồ, không cần đồng bộ NTP giữa máy.
- **Thủ công:** quay video màn hình có đồng hồ hệ thống nhìn thấy; ghi **giây gửi** và **giây nhận** (làm tròn 0.1s) vào cột Actual; không đo bằng đồng hồ tay.
- **Candidate Playwright:** polling `registration.getNotifications({tag})` mỗi **250ms** tới timeout 30s (hoặc 150s cho support), ghi `t1 − t0` vào artifact; **không** dùng `sleep` cố định để assert.
- Ghi kèm giá trị cửa sổ thực `W` (Q-02 c) và số lần lặp.
- **Đếm "số lần hiển thị" (khác số thẻ ở GA-02) — dùng cho biên 7s / 9s (bổ sung 2026-11-14).** Một lần hiển thị = một lần Service Worker gọi `showNotification` cho một `tag`. Hai cách quan sát: (a) **video popup nảy lại** (có đồng hồ hệ thống); (b) `timestamp` của thẻ `tag = chat-conv-{id}` **đổi** khi gọi lại `registration.getNotifications({tag})` (số thẻ vẫn là 1 nên chỉ `timestamp` phân biệt được đợt đẩy mới). Số thẻ trả lời "có xếp chồng không" (GA-02), số lần hiển thị trả lời "có hai job tách hay một job gộp" — mốc 7 phải ra **1** lần hiển thị, mốc 9 phải ra **2**.

**2. Dung sai (theo GA-03 + GA-08).** Đạt: `W ≤ t1 − t0 ≤ W + 2` (mặc định 8–10s); **sớm** `t1 − t0 < W − 0.5` = nghi Fail → chạy thêm 3 lần, lặp lại = **Fail** (vi phạm cửa sổ); **trễ** `> W + 2` = ĐO & GHI, defect Thấp nếu lặp (không Fail cứng tới khi Q-14 chốt). Support: `W = 120`, dung sai tương ứng `120–122s`.

**3. Số lần lặp theo loại case.**

| Loại case | Lặp | Quy tắc kết luận |
|---|---|---|
| Dương tính timing (§6#1, #3, #6, #7 — "có popup ~8–10s") | **3** | 3/3 đạt → Pass. 2/3 → chạy thêm 3: >= 5/6 → Pass + Note tỉ lệ (**flaky**); ngược lại Fail. <= 1/3 → Fail |
| Âm tính ("không popup": §6#2, #5, R-05 người ngoài / người gửi, R-06 không @mention, R-08, R-11) | **3**, mỗi lần quan sát **>= 30s** | **Bất kỳ popup = Fail** (GA-09); xoá thẻ cũ trước mỗi lần |
| Biên cửa sổ (tin ở giây 7 / 8 / 9 sau tin đầu) | **5 mỗi mốc** | Ghi tỉ lệ "gộp / tách thành hai job" **bằng số lần hiển thị** (mục 1, không bằng số thẻ); mốc 7 phải **gộp** (1 lần hiển thị), mốc 9 phải **tách** (2 lần) — hai mốc này là Pass / Fail (nhóm A); mốc 8 (đúng biên) = ĐO & GHI (hai kết quả đều hợp lệ, nhóm B). Lần lệch quá dung sai thời gian gửi bị **loại**, không tính vào 5 lần (mục 8) |
| Đua `/read` vs job 8s (B mở hội thoại ở giây 0 / 3 / 7 sau khi tin tới; `/read` bị throttle > 8s — X1) | **5** | ĐO & GHI tỉ lệ có / không popup; **không** Pass / Fail (Q-07, GA-07). Chỉ "mở và giữ >= 6s ngay từ trước khi gửi → không popup" là case Pass / Fail (§6#2) |
| Support 120s (§6#9) | **2** (+3 nếu hai lần khác nhau) | Mỗi lần >= 2.5 phút; ghi thời gian |
| §6#8 nhóm 10 người 1 phút | **2** | Thẻ <= 1 / hội thoại tại mọi thời điểm (GA-02); `llen` về 0 (GB) |
| Gray-box tất định (R-13, R-14, R-15 `llen`) | **1** (+1 nếu Fail) | Đọc log / `llen` ngay sau trigger |
| Hồi quy HQ (so baseline) | **2** mỗi bên (cũ / mới) | Khác baseline ở cả hai lần → Fail / nghi ngờ; một lần → ghi flaky |

**4. Preflight P0 (chạy đầu mỗi phiên, trước mọi case):** A gửi dm tới B (B đang ở màn khác, quyền Notification đã cấp) → thẻ xuất hiện trong <= 30s. **Không đến → mọi case của phiên đó `Blocked (env)`, không Fail** (có thể do token FCM / quyền / SW chưa đăng ký, DND, FCM project lỗi). Kiểm thêm: mỗi profile `Notification.permission = granted`, service worker `activated`, đúng một tài khoản đăng nhập.

**5. Cách ly và vệ sinh:** hội thoại mới / cooldown (GA-10); xoá thẻ trước mỗi lần lặp; **không** đăng nhập hai tài khoản trên cùng profile; ghi `Chrome version – OS – build – W`; tắt VPN / proxy không cần thiết; DND / Focus Assist tắt.

**6. Không retry mù.** Playwright spec timing đặt `retries: 0` (retry tự động che flaky); mọi lần lặp là **lặp có chủ đích** theo bảng trên và **đều ghi vào kết quả**; không xoá lần Fail để chọn lần Pass. Spec lưu `t1 − t0` thành artifact số liệu (PS-01).

**7. Song song hợp lệ:** các case có **cặp (hội thoại, người nhận) khác nhau** chạy song song được (key cửa sổ độc lập, TBCH-DOC:54), giúp rút thời gian các case 120s; **không** chạy song song hai case cùng người nhận trong cùng profile nhận (thẻ lẫn nhau).

**8. Lưu ý thực thi (bổ sung 2026-11-14).**
- **Thời lượng:** case support 119s / 121s mỗi case **> 10 phút** (cooldown ≥ 135s giữa các lần, lặp nhiều lần, quan sát ≥ 30s sau mốc D) → xếp lịch riêng hoặc chạy song song theo cặp (hội thoại, người nhận) khác nhau (mục 7).
- **Thứ tự phiên:** case "quyền Notification bị chặn" (đổi `Notification.permission` của profile nhận) **làm hỏng preflight P0** của các case sau → chạy **cuối phiên**, rồi cấp lại quyền và chạy lại preflight P0 trước phiên kế tiếp.
- **Không có endpoint gửi tin (Q-02, Q-03; phụ thuộc #8 mục 3.6):** biên 7s / 8s / 9s phải gửi tay nên **kém chính xác — chấp nhận ±0.5s theo đồng hồ video**; lần gửi lệch hơn ±0.5s so với mốc dự định bị **loại và ghi lại** (không xoá khỏi kết quả, mục 6), làm bù cho đủ 5 lần.

### 3.5 Automation + candidate Playwright

- **Stack (theo config inline):** Playwright (`e2eWeb`) cho E2E web; REST-assured (`apiBe`) / Karate (`apiAlt`) chỉ khi Dev cấp endpoint (Q-02, Q-03). `reportEvidence: true`: mọi run lưu screenshot / video / trace, số liệu `t1 − t0`, log `chat.notify.skipped` trích, giá trị `W`.
- **Chỉ nêu ứng viên, không viết code ở Phase 2 (GA-05, GA-11):**

| Mã | Ứng viên | Cách quan sát | Giới hạn |
|---|---|---|---|
| **AUTO-01** | Popup có / không theo `kind` × S3 / S4 / S6 / người ngoài / người gửi | Persistent context (>= 2 profile), `grantPermissions(['notifications'])`, poll `getNotifications()` | Cần FCM thật + headed Chrome; không đủ cho OS popup |
| **AUTO-02** | Đo `t1 − t0` (PS-01) cho dm / group / channel | Poll 250ms, ghi artifact | Là **thu thập số liệu**, chỉ assert ngưỡng "sớm" (GA-03) |
| **AUTO-03** | Số thẻ <= 1 theo `tag = chat-conv-{id}` sau 5 tin / 10s (GA-02) và sau nhóm 10 người (R-03, R-15) | `getNotifications({tag})` theo thời gian | Số lần nảy không đếm được → ĐO & GHI (Q-04) |
| **AUTO-04** | `tag` đúng `chat-conv-{id}`; hai hội thoại có hai tag khác nhau, không thay nhau (R-10) | `getNotifications()` | Nội dung popup `Chờ Q-05` |
| **AUTO-05** | Âm tính: mute, người ngoài, người gửi, `task`, support không @mention (quan sát 30s) | Poll 30s, xoá thẻ trước | Phụ thuộc preflight P0 |
| **AUTO-06** | Hồi quy HQ-1 / HQ-2: push Omnichannel / hệ thống không có `tag = chat-conv-*` và không `renotify` | Đọc `tag` của thẻ | Cần baseline (Q-02 b) |
| **AUTO-07** | Support 120s (đêm / nightly) | Poll 150s | Chậm; chỉ chạy lịch |

- **KHÔNG tự động hoá được (thủ công, có video + đồng hồ):** "đóng hẳn trình duyệt" (§6#1), popup OS, DND / Focus Assist, Chrome chạy nền, thứ tự âm thanh / nảy, bấm vào thông báo OS. Page đã đóng thì `getNotifications()` không gọi được.
- **Nhóm gray-box** (R-13, R-14, R-15) không phải ứng viên Playwright; nếu Dev cấp endpoint log / Horizon thì cân nhắc `qa-api-test` sau.

### 3.6 Phụ thuộc Dev / DevOps / BA phải có trước khi **chạy** (gom từ INTAKE §7 + plan)

| # | Phụ thuộc | Ai | Để chạy được | Ảnh hưởng nếu thiếu |
|---|---|---|---|---|
| 1 | **Môi trường test có BE `2e79b11d8` + FE `eff1e92d0` (đã `pnpm build:sw`), URL, Firebase project tách production, tài khoản test** | Dev (Q-02) | Mọi thực thi | **Execution gate** — chưa chạy được |
| 2 | **Bản trước CR** chạy song song để chụp baseline | Dev (Q-02 b) | HQ-1…HQ-4, R-09 | Note "không có baseline" |
| 3 | Giá trị thực `CHAT_NOTIFY_FAST_WINDOW` / `DIGEST_WINDOW` / `PUSH_TYPE_WORKFLOW` trên môi trường test | Dev (Q-02 c) | Ngưỡng thời gian mọi case | Giả định 8 / 120 / true, ghi Note |
| 4 | Quyền đọc log container + `llen`, hoặc công cụ thay thế (Horizon, log tập trung); mỗi `reason` ghi container nào | Dev / DevOps (Q-03, Đ-04) | R-13, R-15, bước log | **GB `Blocked-env`: ước lượng 27, thực tế 45 case (31 toàn case + 14 một bước) — mục 1.4** |
| 5 | Cách đổi env + reload worker; QA được làm hay Dev làm | Dev / DevOps (Q-15) | R-14, R-12 `PUSH_TYPE_WORKFLOW` | R-14 `Blocked-env` |
| 6 | Cách làm FCM lỗi tạm thời trên môi trường test | Dev (Q-16) | R-15 retry | `Blocked-env` |
| 7 | **Seed hội thoại theo `kind`** + 7 tài khoản thành viên không thiết bị + cách dọn con trỏ đã đọc / reset hội thoại | Dev (Q-19, câu mới của plan) | §6#8, mọi case cần hội thoại mới (GA-10) | Tạo tay; số cặp dm hạn chế → thời gian chờ cooldown tăng |
| 8 | Endpoint gửi tin + `POST /chat/conversations/{id}/read` (nếu muốn điều khiển timing bằng API) | Dev (Q-02, Q-03) | Biên giây 7 / 8 / 9 chính xác, AUTO | Thao tác tay — biên kém chính xác (±1s) |
| 9 | Định nghĩa `seenFloor`, điều kiện FE gửi `/read` (tab hiển thị? focus?) | Dev (Q-07) | R-01 biên | GA-07, ĐO & GHI |
| 10 | Nội dung push, hành vi bấm thông báo, loại tin kích hoạt | BA / Dev (Q-05, Q-06) | R-10 case `Chờ` | Chép nội dung thực tế vào Note |
| 11 | Support vs NR-SUPPORT-01 cùng luồng không; bản ghi chuông support lưu lúc nào | Dev / BA (Q-12, Q-13) | HQ-4, R-06 / R-12 `Chờ` | Chưa chạy lại `[SUP1_45]` (xanh giả nếu bản ghi chuông chỉ lưu sau D — mục 1.6 HQ-4); `[SUP1_44]` / `[SUP1_48]` chỉ đo frame WebSocket |
| 12 | Quyết định tài liệu Dev có là yêu cầu nghiệm thu, ticket 260910002_305 có AC | BA / PO (Q-01) | Chuyển "Pass theo tài liệu" → "Pass theo yêu cầu" | GA-01 giữ |
| 13 | Thiết bị phụ cho B (B2) + máy cho "đóng hẳn trình duyệt" theo OS cần nghiệm thu | QA lead / Dev (Q-18) | R-02 đa thiết bị, S5 | ĐO & GHI theo OS có sẵn |
| 14 | **Người gửi A ở kênh Chrome khác (Beta / Canary) hoặc máy khác** cho case S5 "đóng hẳn trình duyệt" — hai profile cùng một bản Chrome dùng chung tiến trình, thoát Chrome của B đóng luôn A (mục 3.1; TBCH-DOC:171, :175) | QA lead / Dev (cài thêm kênh Chrome hoặc cấp máy phụ) | R-02 S5, R-03 / R-05 S5 | Không dựng được S5 đúng nghĩa → ĐO & GHI với "đóng hết cửa sổ B, A còn sống" và ghi rõ không phải "đóng hẳn" |

### 3.7 Câu hỏi MỚI phát sinh ở plan (đánh tiếp từ Q-18)

#### Q-19 — Ai seed **hội thoại theo `kind`**, **nhóm 10 người có 7 thành viên không có thiết bị**, **>= 3 cặp dm** và cách **dọn con trỏ đã đọc** của B giữa các case?   [CHẶN thực thi một phần — Dev]
- **Vì sao:** cửa sổ gom theo cặp (hội thoại, người nhận) làm dữ liệu "cháy" tạm thời (key TTL W); con trỏ đã đọc của B bị lệch nếu B mở hội thoại ở case trước (INTAKE §6). §6#8 cần "nhóm 10 người nhắn liên tục trong 1 phút" mà QA chỉ có 3–4 profile thật.
- **Hỏi:** (a) Dev seed được CV-dm (>= 3 cặp), CV-group, CV-group10 (7 thành viên không thiết bị), CV-channel (không có U-X, thêm 1 kênh lớn), CV-support, CV-task, CV-mute, CV-mute theo `kind` không? (b) Có công cụ / endpoint reset con trỏ đã đọc hoặc xoá lịch sử hội thoại không? (c) Có endpoint gửi tin để 7 thành viên "nhắn" trong §6#8 không?
- **Ảnh hưởng:** mọi case timing + §6#8. **QA tạm:** tạo tay; dùng hội thoại mới mỗi lượt; §6#8 chỉ có 2–3 người gửi thật.

#### Q-20 — Môi trường test có cho **Playwright dùng Chrome thật (persistent profile) + FCM thật** không, và FCM project test có tách khỏi production không?   [KHÔNG CHẶN — Dev]
- **Vì sao:** push FCM thật chỉ chạy trên Chrome thật có token đăng ký; Playwright Chromium mặc định / headless không nhận được push thật. Dùng chung FCM project với production có thể đẩy thông báo test tới người thật.
- **Hỏi:** (a) FCM project dùng cho môi trường test là project nào, tách production không? (b) Có chạy được Playwright `channel: 'chrome'` + `launchPersistentContext` trên môi trường test không?
- **QA tạm:** thủ công toàn bộ; AUTO-01…AUTO-07 chỉ là candidate (GA-11).

**Đề xuất bổ sung vào Q-13 (không đánh số mới):** thêm ý **(e)** — khi tab Gopany đang **hiển thị (foreground)** ở hội thoại khác (§6#3), thông báo đến từ **Service Worker** (OS popup có `tag` / `renotify`) hay từ **handler `onMessage` trong trang** (toast trong app)? Với FCM Web, hai đường này tách nhau và thay đổi chỉ ở SW (TBCH-DOC:106-107) không tác động đường foreground. Nếu Dev xác nhận đường foreground tách biệt thì Expected §6#3 "popup" phải ghi rõ hình thức; case R-02 S3 / S4 ghi hình thức thực tế (OS / in-app) vào Note và **không Fail theo hình thức** tới khi Q-13 d / e chốt.

#### Q-21…Q-35 — câu hỏi phát sinh ở Phase 3 (cập nhật 2026-11-14)

Q-21…Q-29 là số chính thức gán cho câu hỏi của P1 / P2 (các part còn ghi tạm `Q-P1-nn` / `Q-P2-nn` cho tới khi ghép); Q-30…Q-35 là câu hỏi của P3. **Intake §9 dừng ở Q-18** (Q-19, Q-20 ở trên) nên chi tiết Q-21…Q-35 (lý do, tình huống, ảnh hưởng) nằm ở **file test case** `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md` (phần câu hỏi / Note từng case; bản part gốc ở `wiki/qa/_backup/CR-THONG-BAO-CHAT_2026-11-14_parts/`), không chép lại ở đây. Bảng dưới là tóm tắt để gửi Dev / BA.

| Q | Người trả lời | Mức | Nội dung (một dòng) | R bị ảnh hưởng |
|---|---|---|---|---|
| **Q-21** | Dev | Theo file test case | Định nghĩa online / presence toàn cục | R-02, R-06, R-08, R-09 |
| **Q-22** | Dev | Theo file test case | Mốc 0 của cửa sổ gom | R-04 |
| **Q-23** | Dev / BA | Theo file test case | Thẻ tự đóng khi tin đã đọc | R-01, R-03 |
| **Q-24** | Dev / BA | **Chặn thực thi 2 case** | Thao tác gỡ / rời nhóm-kênh (cách dựng người đã rời) | R-05 |
| **Q-25** | Dev | Security (theo file test case) | Support: @mention người ngoài hội thoại | R-06 |
| **Q-26** | BA / Dev | Theo file test case | Luật thông báo cho `task` | R-08 |
| **Q-27** | Dev | Theo file test case | Mute theo tài khoản hay theo thiết bị | R-07 |
| **Q-28** | Dev | **Chặn thực thi 2 case** (+ 1 case nhóm B của R-14 ghi `Chờ` ở Note) | Cách dựng sự kiện Omnichannel trên môi trường test | R-09 (và R-14) |
| **Q-29** | BA / Dev | Theo file test case | Bản ghi chuông của digest | R-12 |
| **Q-30** | Dev | Không chặn | Dòng log `chat.notify.skipped` ngoài `reason` còn trường nào; dạng văn bản hay JSON | R-13 |
| **Q-31** | Dev | Không chặn | "Thiết bị push đang bật" nghĩa là gì (khi nào token có / mất) — để dựng người nhận không thiết bị | R-11 |
| **Q-32** | Dev | Không chặn | Khi FCM lỗi, retry nào chạy: job gom `tries=2 / backoff=5` hay `scheduleRetry` của job push; có lưu bản ghi chuông lần hai không | R-15 |
| **Q-33** | Dev | **Chặn thực thi 1 case** | Ngưỡng lô tràn `overflow` và cách dựng trên môi trường test | R-15 |
| **Q-34** | Dev / FE | Không chặn | Vòng đời cập nhật Service Worker sau deploy FE (thẻ xếp chồng khi còn SW cũ) | R-10 |
| **Q-35** | Dev | Không chặn | `llen` có đếm job gom còn delay không (QA suy luận là có thể không — tài liệu không nói); nếu không thì tên khóa job trì hoãn là gì; container dùng ở dev / staging | R-15 |

Ưu tiên gửi Dev / BA: Q-24, Q-28, Q-33 (chặn thực thi một số case) trước. Cột "Mức" ghi "Theo file test case" ở những Q mà plan chưa có mức chặn riêng — không suy đoán thêm.

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa` (be.done + fe.done); tài liệu không có contract API. Entry thực tế:

1. **Execution gate — Q-02:** Dev báo xong và cấp **môi trường test có build BE `2e79b11d8` + FE `eff1e92d0`** (đã build lại SW), URL, Firebase project, tài khoản. **Chưa có → không chạy**, chỉ thiết kế (Phase 2–3 shift-left). Ghi build / commit + ngày đọc `TBCH-DOC` (2026-11-13) vào mọi run; tài liệu đổi (RK-10) → rà plan + case trước khi chạy.
2. **Preflight P0 (mục 3.4):** thẻ dm đến B trong <= 30s. Không đạt → `Blocked (env)`.
3. **Dữ liệu mục 3.2:** profile P-A, P-B, P-C, P-X, P-B2 (+ P-Z nếu có); các hội thoại CV-*; ghi giá trị `W` thực và `PUSH_TYPE_WORKFLOW` (Q-02 c).
4. **Theo nhóm:**
   - **Black-box** (R-01…R-12 phần popup, HQ-1, HQ-2, HQ-3, HQ-6, HQ-8): build + profile + hội thoại → chạy ngay (với GA-01…GA-04, GA-06…GA-11).
   - **Gray-box** (R-13, R-14, R-15 phần `llen` / retry, bước log): sau khi Dev cấp quyền / công cụ (#4, #5, #6 mục 3.6); trước đó `Blocked-env`.
   - **Case `Chờ Q-nn`:** chạy khi có trả lời; **không chờ** để chạy case đã rõ.
5. **Baseline** HQ-1 / HQ-2 / HQ-3 / R-09 chụp trên **bản trước CR** (#2 mục 3.6).
6. Dev / BA đã nhận Q-01…Q-35 + Đ-01…Đ-06 (ưu tiên **Q-01, Q-02, Q-03, Q-04, Q-05, Q-12, Q-11**; thêm Q-24, Q-28, Q-33 là câu chặn thực thi một số case).

### 4.2 Exit (sign-off)

- **Độ phủ R: mỗi R-01…R-15 có >= 1 case KHÔNG `Chờ`, đã thực thi, có evidence**; 9 kịch bản §6 mỗi kịch bản >= 1 case không Chờ (phần popup có / không). Case `Chờ Q-nn` và `Blocked-env` **không tính phủ thực thi** (quy ước hai mức ở mục 1.4); sign-off cần mọi `Chờ` đã đóng và thực thi, hoặc user ghi nhận loại / hoãn rõ ràng ("oos" khi phụ thuộc open question chưa chốt).
- **Phần gray-box (R-13, R-14, R-15 `llen` / retry, bước log §6#2 / #5 / #8):** chạy xong, **hoặc** user ghi nhận "chưa kiểm — thiếu quyền môi trường" trước sign-off (có điều kiện GA-05). Báo cáo ghi riêng độ phủ black-box và độ phủ gray-box.
- **Điều kiện GA-01 phải ghi trong báo cáo sign-off:** "Pass = đúng như tài liệu Dev mô tả". Khi **Q-01** chưa trả lời, sign-off chỉ là **sign-off kỹ thuật theo tài liệu Dev**, không phải nghiệm thu nghiệp vụ.
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: R-01 (§6#2), R-02 (§6#1, #3), R-03 (thẻ <= 1), R-04 biên 7 / 9, R-05 (§6#6, #7, **toàn bộ bất biến người ngoài / người gửi**), R-06 (§6#9), R-07 (§6#5), R-08, R-09, HQ-1, HQ-2, HQ-6.
- **Security:** mọi case bất biến (người ngoài, người gửi, người đã rời, preview) **pass**; 0 vi phạm; Q-10 / Q-17 trả lời hoặc user chấp nhận rủi ro RK-05; nếu Dev xác nhận Q-10 / Q-17 theo hướng xấu → bổ sung case negative bắt buộc (Q-10) và bật thêm `multi-tenant-isolation` (Q-17) **trước** sign-off — `security-test` đã là hard gate (mục 5).
- **Flaky:** mọi case dương tính timing đã lặp đủ số lần mục 3.4; case "flaky" (2/3) có tỉ lệ ghi; **không** có Pass chỉ vì một lần may mắn; preflight P0 pass ở mọi phiên.
- **Review (qa-reviewer) đạt ngưỡng `wiki/SCORING.md`:** total >= 85/100, không must-fix / block, ⑤ Contradiction = 5, không finding thiếu evidence; nếu không → `loop-back`.
- **Điều kiện giả định:** toàn bộ GA-01; timing GA-03 / GA-08; âm tính GA-09; cách ly GA-10; "đang mở" GA-07; mute GA-06; phạm vi trình duyệt GA-04. BA / Dev trả lời khác → rà lại case, dữ liệu **trước** sign-off.
- **Q chặn:** Q-02 đã đóng; Q-03 / Q-15 / Q-16 đã có quyền hoặc user ghi nhận phần không chạy được; Q-04, Q-05, Q-06, Q-12, Q-13, Q-15 đã đóng hoặc user chốt (case `Chờ` nhóm A thực tế = 15; ước lượng ban đầu ≈ 22); Q-24, Q-28, Q-33 đã đóng hoặc user ghi nhận các case bị chặn thực thi.
- **Perf-smoke:** PS-01…PS-04 đã ghi số (không assert ngoài ngưỡng "sớm").
- **Evidence đầy đủ** cho mọi case pass (video có đồng hồ / screenshot / `getNotifications()` dump / log trích; `Chrome version – OS – build FE / BE – W – profile`; giây gửi / nhận; nhãn tin; số lần lặp).

## 5. Rủi ro / lane

- **Lane:** `high-risk` (INTAKE §3; 4 flag, **2 hard gate**; gate áp quyết định thường trực của Hồng 2026-10-30 → tiếp Phase 2–3 shift-left, `high-risk-confirmed`).
- **Flags:** `flaky-risk`, `regression-scope`, `cross-service-e2e` (**hard gate**), `security-test` (**hard gate**). Không `data-integrity`, không `multi-tenant-isolation` (`watch`, Q-17).
- **Hard gates chạm: `security-test`, `cross-service-e2e`** — theo `wiki/RISK_LANES.md:180-181` ("Hard gate QA (auto high-risk): `data-integrity`, `security-test`, `cross-service-e2e`, `multi-tenant-isolation`"): flag đã bật thuộc danh sách này thì là hard gate; RISK_LANES không có trạng thái "flag bật mà không là hard gate". *(Đính chính 2026-11-14: bản trước ghi "không có"; lane và 4 flag không đổi.)*
  - `security-test` (định nghĩa flag, `RISK_LANES.md:173`: "auth/permission/tenant-scope — cần test phân quyền + rò rỉ"): feature đổi quy tắc ai nhận nội dung tin và cần test rò rỉ; tài liệu không viết thay đổi cơ chế đăng nhập / mã quyền / tenant-scope → phạm vi gate = audience + rò preview. Ảnh hưởng đã có trong plan: nhóm Security black-box (mục 2), bất biến audience là Blocking (mục 4.2).
  - `cross-service-e2e` (định nghĩa flag, `RISK_LANES.md:175`: "flow xuyên nhiều BE service (contract nhiều bên)"): hợp đồng `notification.tag` BE ↔ FCM ↔ Service Worker; một codebase `hrm-api` nên không có contract API nhiều service để kiểm. Ảnh hưởng đã có trong plan: E2E bắt buộc in-scope (mục 2). Nếu cho rằng một codebase + FCM chưa phải "nhiều BE service" thì cách ghi đúng là tắt flag ở intake (lane vẫn high-risk nhờ `security-test`) — cần Hồng / parent quyết.
  - **Theo dõi (watch):** Dev xác nhận Q-10 (không kiểm lại quyền lúc `deliver()`) → thêm case negative bắt buộc trước sign-off; Dev xác nhận Q-17 (cache key / token không tách công ty) → bật thêm `multi-tenant-isolation` (hard gate thứ ba) và plan **phải cập nhật** (case negative cross-tenant bắt buộc + chiến lược tenant isolation đầy đủ).

### 5.1 Ảnh hưởng tới test focus

- **`flaky-risk` →** mục 3.4: đo bằng `t1 − t0` có dung sai, lặp theo loại, âm tính >= 30s, preflight P0, cách ly cửa sổ, không retry mù; khai báo giá trị `W` thực.
- **`regression-scope` →** HQ-1…HQ-8; HQ-1 / HQ-2 / HQ-6 sau mỗi build SW; so baseline bản trước CR; đối chiếu NR-SUPPORT-01 (HQ-4) — **không chạy lại / không sửa `[SUP1_45]`** (case duy nhất mở Trung tâm thông báo, khẳng định phủ định → xanh giả nếu bản ghi chuông chỉ lưu sau D; `[SUP1_44]` / `[SUP1_48]` chỉ kiểm frame WebSocket — mục 1.6) trước khi Dev trả lời Q-12 d / Q-13.
- **`cross-service-e2e` →** chuỗi FE → BE → Redis / worker → FCM → SW → thẻ; hợp đồng `notification.tag` BE ↔ SW (nơi lỗi cũ: `payload.collapseKey` không tồn tại ở cấp ngoài, TBCH-DOC:106) kiểm bằng E2E trình duyệt thật.
- **`security-test` →** audience (người ngoài, người gửi, người đã rời, mute, U-Z) + preview + log không lộ nội dung; **channel đổi sang mọi thành viên** (TBCH-DOC:26) là chỗ audience mở rộng → ưu tiên Blocking.
- **Tài liệu Dev, không phải spec BA (RK-01) →** GA-01; Pass = đúng như đã code; báo cáo ghi rõ.

### 5.2 Q / giả định ảnh hưởng nhóm nào

| Q / GA | Mức | Nhóm / case ảnh hưởng | Cách xử lý trong plan |
|---|---|---|---|
| **Q-01 → GA-01** | CHẶN toàn cục | Mọi Expected | Giả định; báo cáo ghi "Pass theo tài liệu Dev" |
| **Q-02** | CHẶN thực thi | Mọi case; baseline R-09, HQ | Thiết kế bình thường; thực thi `Blocked (Chờ Q-02)` — **execution gate** |
| **Q-03 → GA-05** | MỘT PHẦN | **R-13 (10), R-15 (7), bước log** | `Blocked-env`: thực tế 45 case có bước / toàn case cần quyền (ước lượng ≈ 27 — mục 1.4); popup có / không vẫn chạy |
| **Q-04 → GA-02** | CHẶN nhóm R-03 | R-03 (**2** case nảy) | Assert số thẻ <= 1; số lần nảy `Chờ Q-04` |
| **Q-05** | CHẶN nhóm nội dung | R-03 (**1**), R-10 (**4**) = **5** | Assert có / không popup; nội dung `Chờ Q-05`, chép thực tế |
| **Q-06** | MỘT PHẦN | R-10 (**3** bấm thông báo) | `Chờ Q-06`; ĐO & GHI đích |
| **Q-07 → GA-07** | MỘT PHẦN | R-01 biên | ĐO & GHI |
| **Q-08** | MỘT PHẦN | R-05 channel (quy mô, @mention) | Theo TBCH-DOC:26; quy mô ĐO & GHI |
| **Q-09 → GA-06** | MỘT PHẦN | R-07 | GA-06; ca (c) ĐO & GHI |
| **Q-10** | MỘT PHẦN, bảo mật | R-05 (U-Y) | Case bất biến không Chờ; vi phạm = bug cao; nếu xác nhận → thêm case negative bắt buộc (hard gate `security-test`, mục 5) |
| **Q-11** | MỘT PHẦN | R-09, R-10, HQ-1, HQ-2, HQ-6 | So baseline |
| **Q-12** | MỘT PHẦN | R-06 (**1**), R-12 (**1**) = **2** `Chờ` nhóm A; HQ-4 (2 case, **nhóm B chỉ đo**, ghi `Chờ Q-12` ở Note — không tính `Chờ` nhóm A) | `Chờ Q-12`; Đ-05 ghi trạng thái online |
| **Q-13** | MỘT PHẦN | R-12 (các case về chuông): **1 case (`[TBCH_32]`) Chờ cùng Q-12** — đếm một lần trong 15 case `Chờ` nhóm A; các case chuông còn lại ở nhóm B | `[TBCH_32]`: `Chờ Q-12` / `Chờ Q-13`; các case còn lại xếp **nhóm B "ĐO & GHI + Cần chốt"** (cùng Q-29), không tính `Chờ` nhóm A; + đề xuất ý (e) mục 3.7 |
| **Q-14 → GA-03** | KHÔNG CHẶN | R-02, R-04, R-15 | Ngưỡng GA-03 + GA-08 |
| **Q-15** | MỘT PHẦN | R-14 (**3** `Chờ` nhóm A; 11 case GB), R-12 (1 case GB) | `Blocked-env (Chờ Q-15)` |
| **Q-16** | KHÔNG CHẶN | R-15 retry | `Blocked-env`; ĐO & GHI |
| **Q-17** | KHÔNG CHẶN (watch) | R-05 U-Z | 1 case ĐO & GHI nếu có U-Z; bật `multi-tenant-isolation` (hard gate) nếu xác nhận |
| **Q-18 → GA-04** | KHÔNG CHẶN | R-02 S5 | Chrome desktop; còn lại ĐO & GHI |
| **Q-19** *(mới)* | CHẶN thực thi một phần | Mọi case cần hội thoại mới; §6#8 | Mục 3.7 |
| **Q-20** *(mới)* | KHÔNG CHẶN | Automation | Thủ công; candidate |
| **Q-21…Q-35** *(mới, Phase 3)* | Xem bảng mục 3.7 | R-02…R-15 theo từng Q; chặn thực thi: Q-24 (2 case R-05), Q-28 (2 case R-09), Q-33 (1 case R-15) | Mục 3.7; các Q còn lại không chặn thực thi |
| GA-08 / GA-09 / GA-10 / GA-11 *(mới)* | — | Flaky + automation | Mục 1.5, 3.4, 3.5 |

**Tổng `Chờ Q-nn` nhóm A theo thực tế Phase 3 = 15:** Q-04 ×2 · Q-05 ×5 · Q-06 ×3 · Q-12 ×2 · Q-13 ×1 · Q-15 ×3 — `[TBCH_32]` Chờ đồng thời Q-12 và Q-13, đếm một lần (2 + 5 + 3 + 2 + 3 = 15; khớp mục 1.4 và file test case). Các case Q-13 / Q-29 khác về chuông và 2 case HQ-4 ở nhóm B không tính vào 15.

Q gửi BA / Dev song song; trả lời sau → qa-test-case-writer cập nhật case `Chờ` → đóng + tính phủ.

### 5.3 Phase 3 — số writer và ranh giới chia

**Kết quả thực tế (2026-11-14):** cả 3 part đã được viết (P1 = 53, P2 = 58, P3 = 56 case; tổng **167 = A 60 / B 107**, số theo từng R ở mục 1.4 "Thực tế Phase 3"). Ba part đã **ghép thành** `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md`, **ID đánh lại liên tục 01–167**; các part gốc và bảng ánh xạ ID cũ → mới (id-map) lưu ở `wiki/qa/_backup/CR-THONG-BAO-CHAT_2026-11-14_parts/`. Vì ID đã đổi, plan này **không trích ID case tạm của part**, chỉ trỏ theo R / HQ và tên file; riêng các đính chính loop-back 2026-11-14 (mục 1.1, 1.4, 5.2) trích ID chính thức sau ghép (`[TBCH_19]`, `[TBCH_20]`, `[TBCH_32]`, `[TBCH_101]`). Dải ID dự phòng (P1 `01…`, P2 `101…`, P3 `201…`) ở đoạn dưới chỉ còn là lịch sử kế hoạch. Đoạn dưới giữ nguyên là **kế hoạch ban đầu**.

**Ước lượng ≈ 159 case (khoảng 140–175) > ngưỡng 150 → khuyến nghị CHIA 3 phần** (mỗi phần ≈ 50–57 case, không phần nào > ≈ 60). Ranh giới chia theo R (một R không bị tách giữa hai phần):

| Phần | File part | R trong phần | Ước lượng | Chủ đề | Nhận định |
|---|---|---|---|---|---|
| **P1** | `wiki/qa/_backup/CR-THONG-BAO-CHAT_2026-11-14_parts/CR-THONG-BAO-CHAT-P1.md` | **R-01, R-02, R-03, R-04** | 12 + 18 + 8 + 13 = **51** | Lõi thời gian `dm` / `group` / `channel`: đúng hội thoại, hội thoại khác / đóng, gom + thẻ thay thế, cửa sổ 8s / 120s + biên | Nặng về flaky; cùng bộ hội thoại và cùng quy tắc cách ly (GA-10) → để một writer nắm chặt dung sai GA-03 / GA-08 |
| **P2** | `wiki/qa/_backup/CR-THONG-BAO-CHAT_2026-11-14_parts/CR-THONG-BAO-CHAT-P2.md` | **R-05, R-06, R-07, R-08, R-09, R-12** | 17 + 10 + 9 + 5 + 7 + 9 = **57** | Ai nhận / không nhận (audience + security), `support`, mute, `task`, phạm vi sự kiện (Omnichannel / hệ thống), chuông | Cùng ma trận "kind × vai người nhận"; chuông (R-12) gần R-09 (hồi quy thông báo hệ thống) |
| **P3** | `wiki/qa/_backup/CR-THONG-BAO-CHAT_2026-11-14_parts/CR-THONG-BAO-CHAT-P3.md` | **R-10, R-11, R-13, R-14, R-15 + HQ bổ sung (HQ-4, HQ-6, HQ-8)** | 12 + 5 + 10 + 9 + 8 + 7 = **51** | Payload / SW / bấm thông báo, `no_device`, **toàn bộ gray-box** (log, env, queue / retry), hồi quy bổ sung | Gom mọi case `Blocked-env` và mọi `Chờ Q-05 / Q-06` vào một chỗ; **viết sau P1 + P2** để R-13 / HQ trỏ đúng ID case ở P1 / P2 |

- **Ghép thành một file cuối:** `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md` (mã case `TBCH`); part viết theo mẫu `_parts/EPIC-WS-US1-P1…P3.md`, sau khi ghép đã chuyển sang `wiki/qa/_backup/CR-THONG-BAO-CHAT_2026-11-14_parts/` (kèm `id-map.md`) — `wiki/qa/test-cases/_parts/` không còn part của TBCH. Dải ID dự phòng để không trùng khi ghép: P1 `TBCH_01…`, P2 `TBCH_101…`, P3 `TBCH_201…` (orchestrator quyết có đánh số lại khi ghép hay giữ).
- **Thứ tự:** P1 và P2 song song được; P3 sau (cần ID để làm Trace chéo ở R-13 / R-14 / HQ).
- **Mỗi writer nhận:** plan này (mục 1.3 Bảng 1 + Bảng 2, mục 1.5 GA, mục 3.4 flaky), INTAKE, TBCH-DOC. Case ghi rõ: `kind`, trạng thái người nhận (S1…S7), giây gửi, giá trị `W`, số lần lặp, nhãn tin; nhóm A / B; `Chờ` / `Blocked-env` / ĐO & GHI theo mục 1.4.
- **Nếu 1 writer duy nhất:** không khuyến nghị (≈ 159 case vượt ngưỡng 150 của plan trước, và lõi flaky / security / gray-box cần ba cách viết khác nhau); nếu vẫn dùng 1 writer thì theo thứ tự P1 → P2 → P3 và báo parent khi vượt ≈ 175.

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md` (Phase 3; mã case `TBCH`; 167 case, ID 01–167; ghép từ 3 part, part gốc + id-map ở `wiki/qa/_backup/CR-THONG-BAO-CHAT_2026-11-14_parts/`)
- Test runs: `wiki/qa/test-runs/CR-THONG-BAO-CHAT_*.md`
- Intake: `wiki/qa/intake/INTAKE-CR-THONG-BAO-CHAT.md`
- AC-source: `tailieu/chat-notification-telegram-doc.md` (tài liệu kỹ thuật của Dev — GA-01)
- Liên quan (chỉ hồi quy, không sửa): `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md` (NR-SUPPORT-01) · `wiki/qa/intake/INTAKE-NR-SUPPORT-01.md` (Q-19 tại dòng 217) · `wiki/qa/test-cases/NR-SUPPORT-01-S1.md` (`[SUP1_44]`, `[SUP1_45]`, `[SUP1_48]`, dòng 75-79)
- Khác phạm vi (Zalo CRM): G027 / G028 / G029 / G003 — chỉ ghi nhận
- Nguồn không kiểm được: ticket 260910002_305 và yêu cầu BA; hành vi trước CR; mã nguồn BE / FE (chỉ có link `file:///home/tuong-chien/...` cục bộ của Dev)
- FEAT: **chưa tồn tại** — khi BA / orchestrator tạo `wiki/features/FEAT-<NNN>.md`, backfill `feature:` và tick row "Test plan".

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-14 | QA (qa-test-planner) | Loop-back sau review loop 0 (83/100, `wiki/qa/reviews/REVIEW-CR-THONG-BAO-CHAT.md`). **SF-9:** §1.4 sửa "7/15" thành 10/15 mã R có kịch bản §6 (R-01…R-07, R-10, R-13, R-15; không có: R-08, R-09, R-11, R-12, R-14). **SF-10:** §1.4, §5.2 — Q-13 có 1 case `[TBCH_32]` Chờ cùng Q-12 (tổng Chờ nhóm A vẫn 15). **SF-5:** §1.1, §1.4 — bất biến "người gửi không nhận trên tab / thiết bị khác" thuộc nhóm A (R-05, TBCH-DOC:24-26). **Nit hard gate:** §1.1, §2, §3.2, §4.2, §5, §5.2 khai `security-test`, `cross-service-e2e` là hard gate theo `wiki/RISK_LANES.md:180-181` (bản trước: 0 hard gate); lane và 4 flag không đổi. **§5.3:** đường dẫn part trỏ sang `wiki/qa/_backup/CR-THONG-BAO-CHAT_2026-11-14_parts/`. **Câu chữ suy luận (§3.3, §3.7):** bỏ "lệch 7 giờ" (TBCH-DOC:128 chỉ nói cấu hình múi giờ khác nhau); "`llen` không đếm job delay" ghi là suy luận QA, chờ Q-35. **Quy ước tính phủ (§1.4, §3.3, §4.2):** tách phủ thiết kế / phủ thực thi; thêm số thực tế cạnh số ước lượng (167 = A 60 / B 107; Chờ nhóm A 15; phủ thiết kế nhóm A 45 = 23 + 8 + 14; gray-box 45 = A 26 / B 19; ĐO & GHI 107 case nhóm B). Không đổi lane, không đánh số lại R / Q / GA / Đ / HQ. |
| 2026-11-14 | QA (qa-test-planner) | Đính chính / bổ sung sau Phase 3 (3 writer): (1) §1.4 thêm bảng "Thực tế Phase 3" 167 case = A 60 / B 107, Chờ nhóm A = 15, gray-box 45, giữ ước lượng cũ; sửa mâu thuẫn R-10 (A = 2 vs Chờ = 7); ghi biên 7s / 9s ở nhóm A. (2) §3.1 / §3.2 / §3.6 #14: người gửi "đóng hẳn trình duyệt" chạy ở kênh Chrome khác hoặc máy khác. (3) §3.4: cách đếm số lần hiển thị (video / `timestamp`), lưu ý thực thi (support > 10 phút, quyền Notification chạy cuối phiên, ±0.5s khi gửi tay). (4) §3.3: container `worker` chỉ có ở local, `llen` không đếm job delay (Q-35), log khác múi giờ. (5) R-15 retry hai cơ chế, chỉ khẳng định không mất thông báo (Q-32). (6) §1.6 HQ-4 đính chính: chỉ `[SUP1_45]` mở Trung tâm thông báo, rủi ro là xanh giả. (7) §3.7 / §5.2: thêm Q-21…Q-35, cập nhật `Chờ Q-nn` theo thực tế. (8) §5.3: kết quả ghép file `CR-THONG-BAO-CHAT.md`, ID 01–167. Không đổi mã R / Q / GA / Đ / HQ. |
| 2026-11-13 | QA (qa-test-planner) | Tạo test plan lần đầu (Phase 2) từ INTAKE-CR-THONG-BAO-CHAT. Điều kiện GA-01 (Pass = đúng như tài liệu Dev mô tả). Scope black-box R-01…R-15 + 9 kịch bản §6 + bất biến suy ra; out-of-scope dev-owned / Zalo CRM / a11y (ngoại lệ có chủ ý). Ma trận R × loại test × `kind` × trạng thái người nhận (Bảng 1) + decision table `kind` × S1…S7 (Bảng 2). Ước lượng ≈ 159 case (A 45 / B 114; Chờ ≈ 22; gray-box ≈ 27) → khuyến nghị 3 writer (P1 R-01…R-04, P2 R-05…R-09 + R-12, P3 R-10, R-11, R-13…R-15 + HQ). Chiến lược chống flaky (đo, dung sai, số lần lặp, preflight P0). Chiến lược dữ liệu + môi trường (profile P-A/B/C/X/B2, hội thoại CV-*, điều kiện gray-box). Phạm vi hồi quy HQ-1…HQ-8 (kèm NR-SUPPORT-01: `[SUP1_44]`, `[SUP1_45]`, `[SUP1_48]`, Q-19 INTAKE-SUP — chỉ ghi phạm vi). Candidate Playwright AUTO-01…AUTO-07 (không code). GA-08…GA-11 mới; Q-19, Q-20 mới; đề xuất ý (e) cho Q-13. Entry gate Q-02. Không có FEAT → không tick §4.4. status Draft. |
