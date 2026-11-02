# INIT-001: QA — Ticket hỗ trợ giữa Gopany và công ty khách (NR-SUPPORT-01)

| Thuộc tính | Giá trị |
|---|---|
| **Initiative ID** | `INIT-001` |
| **Status** | `Planning` |
| **Priority** | `P1-High` |
| **Owner service(s)** | Feature `NR-SUPPORT-01` (không có `FEAT-*` trong wiki; id lấy từ tài liệu). Module: Hỗ trợ / Chăm sóc khách hàng / Cài đặt / Workflow / Thông báo / Goni |
| **Started** | `2026-10-31` |
| **Target completion** | _(chưa chốt — phụ thuộc §15 mục 1 và ADR-001)_ |
| **Source spec/ticket** | `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md` v1.0.0 (31/10/2026). Trích dẫn `NR:<dòng>` |

> Trạng thái nguồn (NR:8, NR:539): đã merge `dev` 31/10 (hrm-api MR !4975, FE MR !3320), đã migration + `support:install` trên Test (công ty nhà id 38), **chưa nghiệm thu**. Không suy "đã merge" thành "đã nghiệm thu".
> AC-source = chính tài liệu NR: 24 FR (NR:137–160), 34 BR (NR:206–291), 16 AC (NR:299–316), 40 TC của Codex (NR:489–530), ma trận quyền §12, API §13, điểm mở §15. Không có FEAT để claim; không đụng `owners.qa` / `status.qa`.

---

## Goal

Chứng minh tính năng Ticket hỗ trợ không rò dữ liệu giữa các công ty, vòng đời ticket và SLA đúng quy tắc, thiết lập không làm hỏng ticket đang chạy trước khi nghiệm thu NR-SUPPORT-01. Ghi riêng mọi chỗ code lệch tài liệu/thiết kế theo §15 để BA/Dev chốt.

---

## Affected product docs (QA artifact sẽ sinh)

- [ ] `wiki/qa/test-plans/TP-NR-SUPPORT-01-S<n>.md` (mỗi slice 1 plan)
- [ ] `wiki/qa/test-cases/NR-SUPPORT-01-S<n>.md`
- [ ] `wiki/qa/regression-suite/` — sau nghiệm thu (hồi quy menu/Hội thoại ở S8)
- [ ] `wiki/QA_COVERAGE_MATRIX.md` (qa-wiki-logger cập nhật)

---

## Candidate QA slices

Quy ước lane: gợi ý sơ bộ theo `wiki/RISK_LANES.md` § Lanes — QA; qa-intake-classifier chốt khi slice vào pipeline. Số case là ước lượng thô (Happy/Edge/Error theo từng bước Steps, đo theo cỡ file case trước đó), chưa phải cam kết.

| Slice | Tên | Type | Lane gợi ý | Flag QA | Loại test chính | Ước lượng case | Story packet | Trạng thái |
|---|---|---|---|---|---|---|---|---|
| `NR-SUPPORT-01-S1` | Quyền, cô lập công ty, đường vào và dữ liệu nội bộ | Acceptance | high-risk | security-test, multi-tenant-isolation | acceptance, API, exploratory | 35 | — | design done, review 94 pass (55 case) |
| `NR-SUPPORT-01-S2` | Phía khách: tạo ticket, danh sách, chỉ số, chi tiết | Acceptance | normal | (data-integrity nhẹ: mã ticket duy nhất) | acceptance, API, a11y | 45 | — | design done, review 94 pass (142 case) |
| `NR-SUPPORT-01-S3` | Phía khách: trả lời, đóng, mở lại, đánh giá, đã đọc | Acceptance | normal | flaky-risk (biên thời gian) | acceptance, API | 50 | — | chưa bắt đầu |
| `NR-SUPPORT-01-S4` | Phía Gopany: hàng chờ, tạo thay, nhận, giao, trả lời, ghi chú, task kỹ thuật | Acceptance | high-risk | security-test, data-integrity (rollback + tranh chấp) | acceptance, API, E2E | 50 | — | design done, review 94 pass (102 case) |
| `NR-SUPPORT-01-S5` | SLA, lịch làm việc, gói, ưu tiên | Acceptance | high-risk | data-integrity (hạn SLA), flaky-risk | API, acceptance (đồng hồ thử) | 40 | — | chưa bắt đầu |
| `NR-SUPPORT-01-S6` | Scheduler và Goni: tự đóng, nhắc, đồng bộ bước, trả lời/gợi ý | E2E | high-risk | cross-service-e2e, flaky-risk | E2E, API | 25 | — | chưa bắt đầu |
| `NR-SUPPORT-01-S7` | Thiết lập Ticket (quy trình, loại, SLA, gói, lịch, đánh giá, Goni) | Acceptance | high-risk | data-integrity (cấu hình đang dùng), security-test (settings) | acceptance, API, a11y | 35 | — | chưa bắt đầu |
| `NR-SUPPORT-01-S8` | Realtime, thông báo, hồi quy Hội thoại và lỗi | E2E / Regression | high-risk | cross-service-e2e, multi-tenant-isolation, flaky-risk, regression-scope | E2E, regression, exploratory | 25 | — | chưa bắt đầu |

Trạng thái cập nhật 2026-10-31 (qa-wiki-logger): chỉ thiết kế (plan + case), chưa execute. Thực tế S1+S2+S4 = 299 case (ước lượng thô 130). Chi tiết: `wiki/QA_COVERAGE_MATRIX.md` footnote ⁵.

Tổng ước lượng ~305 case. 8 slice, trong ngưỡng 5–8. Perf-smoke: NR:168 nói chưa có chỉ tiêu hiệu năng, nên không lập slice perf; chỉ ghi quan sát (600 ms gom sự kiện, badge 60 s) ở S8.

### Chi tiết từng slice

#### S1 — Quyền, cô lập công ty, đường vào và dữ liệu nội bộ
- **Mục tiêu black-box:** mỗi vai trò chỉ thấy/làm đúng phạm vi ở cả web, API trực tiếp và response (không chỉ ẩn nút); khách không nhận bất kỳ dữ liệu nội bộ nào. Gồm cổng sẵn sàng G0 (TC-01) ở dạng kiểm đọc (7 bước, 6 loại, 4 ưu tiên, `workflow_rules`).
- **Sở hữu:** FR-01 · BR-01, BR-02, BR-16 · AC-03, AC-04, AC-11 · TC-01, 02, 03, 04, 22.
- **Liên quan (không sở hữu):** §12 toàn bộ (8 dòng vai trò) là ma trận oracle của slice; §13.4 (403/21000, 404/10004); §5.1 (menu, 307 redirect); BR-06/BR-09 xem S2/S4.
- **Dữ liệu:** H (id 38), A, B; admin A, A1 (create), A2 (theo dõi, không create), A3 (không liên quan); H1 (handle), H1' chỉ settings, người H không quyền; admin H; ticket A có ghi chú + task + sự kiện internal; ticket B.
- **Phụ thuộc:** G0 (môi trường + migration quyền + dữ liệu H/A/B). Cần tạo ticket mẫu bằng API (không cần S2 xong). Muốn xem "sự kiện socket khách" thì cần Reverb (phần nhỏ, ghi nhận, không chặn).
- **§15 chặn:** #1 (xác nhận bản chạy, quyền đã làm mới); #12 (giao người không có `handle`, thu hồi quyền sau khi tham gia — chỉ phần xác nhận hành vi, không chặn phần còn lại); #13 (tab thông báo/công tắc Hội thoại không phải của slice này).
- **Vì sao đứng đầu:** rủi ro cao nhất (rò dữ liệu liên công ty), ít phụ thuộc hạ tầng, và các slice sau cần tài khoản/quyền đã chứng minh đúng.

#### S2 — Phía khách: tạo ticket, danh sách, chỉ số, chi tiết
- **Mục tiêu:** tạo ticket đúng mã/trạng thái/tin đầu/SLA/follower/tệp; kiểm biên đầu vào web vs API; danh sách, tìm/lọc/sắp xếp/nhóm, chỉ số theo phạm vi quyền; chi tiết hiển thị đúng.
- **Sở hữu:** FR-02, 03, 04, 05 · BR-03, 04, 05, 06, 24 · AC-01, AC-02 · TC-05, 06, 07, 08, 09.
- **Liên quan:** §9.2 (6 loại + ô bắt buộc), §9.3 (bảng ưu tiên), §5.2/5.3, §11 (chuỗi `new.*`, `customer.*`), §13.2 (`support/meta`, `GET/POST support/tickets`), 422/11000, 43001.
- **Dữ liệu:** A1 (create), A2, admin A; media A/B (ảnh >2 MiB, file >5 MiB, tổng >15 MiB, 10/11 tệp, 20/21 media); UID A2/B; loại bug/howto; 2 gói (có/không `allowUrgent`); bộ ticket đủ trạng thái, trong/ngoài 30 ngày, có `resolved_at` tháng này.
- **Phụ thuộc:** S1 (tài khoản/quyền đúng). Ticket mẫu nhiều trạng thái dựng bằng API agent (S4 nhẹ) hoặc seed. Goni tắt để tách phép kiểm.
- **§15 chặn:** #7 (giới hạn form 191/255, 2/5/15 MiB, ảnh không bắt buộc kiểu ảnh — cần chốt kỳ vọng biên); #10 (`extra` không hiện trên UI, phần chi tiết); #11 (cột Goni ở form tạo).
- **Vùng mơ hồ cần hỏi:** BR-24 liệt kê 5 chỉ số, UI §5.2 chỉ có 4 (xem mục "Mâu thuẫn" bên dưới).

#### S3 — Phía khách: trả lời, đóng, mở lại, đánh giá, đã đọc
- **Mục tiêu:** trả lời (chữ/tệp/cả hai, lọc HTML, chống trùng `clientId`), chuyển bước khi khách nhắn, ngoại lệ BR-11, hai nhánh đóng (closed vs canceled), mở lại và biên hạn, đánh giá chung và hạn sửa, mốc đọc riêng từng người.
- **Sở hữu:** FR-06, 07, 08 · BR-07, 11, 12, 13, 14, 15 · AC-07, AC-09, AC-10 · TC-10, 11, 12, 13, 14, 15.
- **Liên quan:** §8 sơ đồ, §9.2 (bảng bước), §11 (`customerDetail.*`), §13.2 (message/close/reopen/rating/read), 43002–43006, 11000.
- **Dữ liệu:** ticket ở từng bước (new, in_progress, waiting_customer, resolved còn/hết hạn, closed, canceled); `reopenDays=7`, `editDays=7`; A1/A2/admin A; H1 để đưa ticket về bước cần.
- **Phụ thuộc:** S1; S2 (luồng tạo đã sạch) hoặc seed bằng API; cần **đồng hồ thử hoặc dữ liệu dựng sẵn** cho biên `reopen_until` và `editDays` (TC-14, 15) — ADR-001. Ca BR-11 cần Workflow rule chặn chuyển bước (cấu hình thử trên môi trường cô lập).
- **§15 chặn:** #2 (xác nhận câu/nút lệch nhánh Huỷ, `canReply` ở resolved hết hạn); #3 (0 ngày: kỳ vọng biên bằng hạn); #7 (không); #12 (mọi khách xem được đều sửa đánh giá chung).
- **Ghi chú:** TC-13 "câu xác nhận chưa đúng nhánh Huỷ" là điểm ghi nhận (finding đã biết), không tính là FAIL ngay.

#### S4 — Phía Gopany: hàng chờ, tạo thay, nhận, giao, trả lời, ghi chú, task kỹ thuật
- **Mục tiêu:** hàng chờ 5 tab + bộ lọc + SLA chip; tạo thay khách; nhận (kể cả tranh chấp); PATCH loại/ưu tiên/phụ trách/bước; trả lời + `setWaiting` + phản hồi đầu một lần; rollback khi Workflow từ chối; ghi chú; nối/tạo task kỹ thuật.
- **Sở hữu:** FR-09, 10, 11, 12, 13, 14, 15 · BR-08, 09, 10, 17, 23 · AC-05, AC-06, AC-08 · TC-16, 17, 18, 19, 20, 21, 23.
- **Liên quan:** §5.4, §9.2, §12 (cột "Hàng chờ / tạo thay / xử lý", "Ghi chú, task kỹ thuật"), §13.3 (đầy đủ), 43002/43003/43007/43008/43009, 42201/42202; TC-22 thuộc S1 (khách không thấy ghi chú) nhưng ghi chú happy-path của Gopany kiểm ở đây.
- **Dữ liệu:** H1, H2, admin H; công ty A/B + UID mỗi công ty; ticket new chưa giao, đã giao H1, closed; task cùng H, task B, task của chính ticket; tài khoản thiếu UID đồng bộ (43008); hai phiên riêng cho tranh chấp; transition bị chặn (cấu hình Workflow).
- **Phụ thuộc:** S1; tạo ticket qua API khách hoặc S2; **MySQL thật cho tranh chấp** (TC-17; §15 #1); quyền task trong module Công việc cho TC-23.
- **§15 chặn:** #8 (tạo thay/ô tìm công ty/status chỉ API); #9 (`options.allowed`, API chưa nhận input transition → TC-20 chỉ kiểm phần lỗi); #10 (đọc `extra`, 200 tin); #12 (giao người không có `handle`, sửa ticket đóng); #1 (tranh chấp MySQL).

#### S5 — SLA, lịch làm việc, gói, ưu tiên
- **Mục tiêu:** hạn phản hồi đầu/xử lý đúng theo lịch 08:00–17:30, ngày lễ H, nghỉ thêm, hệ số gói, 24/7; dừng/chạy lại; đổi ưu tiên; ngưỡng ok/soon/over/met/missed; Goni không hoàn tất phản hồi đầu; KPI trung bình phản hồi.
- **Sở hữu:** FR-18 · BR-18, 19, 20, 21, 22 · AC-12 · TC-24, 25, 26, 27, 28, 29.
- **Liên quan:** §9.3 (bảng ưu tiên 60/480, 240/960, 480/2400, 960/4800 phút), §13.1 (đồng hồ agent), BR-23/BR-24 (sở hữu S4/S2); TC-24…27 đã có số mẫu để đối chiếu (kiểm khớp lịch: thứ Sáu 30/10/2026 và 31/10/2026 là thứ Bảy).
- **Dữ liệu:** đồng hồ thử hoặc ticket dựng với `created_at`, `sla_paused_at`; gói hệ số 0,5 và 24/7; nghỉ lễ 02–03/11/2026 ở H / A / extraHolidays; tin Goni dựng sẵn (`kind=goni`) để kiểm TC-29.
- **Phụ thuộc:** S4 (hành vi trả lời/chờ khách); **đồng hồ thử/môi trường cô lập** (ADR-001); thay đổi cấu hình SLA phải làm ở môi trường không dùng chung (§15 #5).
- **§15 chặn:** #5 (đổi cấu hình/gói không tính lại ticket cũ; `plan_type` đã chụp); #6 (480 vs 570 phút, KPI không trừ thời gian dừng, lỗi đọc lịch HRM chỉ ghi log); #3 không.

#### S6 — Scheduler và Goni: tự đóng, nhắc, đồng bộ bước, trả lời/gợi ý
- **Mục tiêu:** `support:process-tickets` tự đóng/nhắc đúng ngưỡng, một lần mỗi chu kỳ, 0 = tắt; đồng bộ bước đổi ngoài luồng; Goni trả lời tự động theo loại; gợi ý Goni chỉ điền bản nháp; nhánh lỗi/rỗng không tạo nội dung giả.
- **Sở hữu:** FR-16, 17, 19 · BR-25, 26, 27, 28 · AC-13, AC-14 · TC-30, 31, 32, 33.
- **Liên quan:** §9.2 (Goni bật mặc định chỉ ở `howto`), §13.3 (`goni-suggestion`: `reason` = disabled / not_connected / no_suggestion), BR-29 (người nhận nhắc, sở hữu S8), §7 (lỗi Goni không làm hỏng ticket).
- **Dữ liệu:** ticket `waiting_customer` (`reminderDays=2`) và `resolved` (`autoCloseDays=3`) trước/đúng ngưỡng; ticket có bước đổi ngoài màn ticket; loại howto (bật Goni) và account (tắt); kết nối/hạn mức Goni kiểm soát được.
- **Phụ thuộc:** S3 (khách trả lời đưa ticket ra khỏi chờ), S7 (xác nhận cấu hình ngày tự đóng/nhắc), **scheduler workflow chạy, worker `goni-agent`, `GONI_AGENT_ENABLED`, Goni tham gia dự án công ty nhà**, đồng hồ thử; DevOps cho chạy tay lệnh (ADR-001). Nhóm ca Goni thật có thể tách thành "Goni thật" chạy sau.
- **§15 chặn:** #1 (Goni thật, worker, scheduler chưa kiểm); #11 (kết quả Goni đến muộn sau khi ticket đóng/đã trả lời — phải ghi nhận, chưa có kỳ vọng); #5 (không).

#### S7 — Thiết lập Ticket
- **Mục tiêu:** quyền thiết lập độc lập quyền xử lý; lưu bản nháp vs hộp lưu riêng (Quy trình, Loại); biên và lỗi BR-31–34; PUT một phần giữ khoá; không bỏ ưu tiên/bước/loại đang dùng; Goni chưa nối vẫn lưu.
- **Sở hữu:** FR-22, 23 · BR-31, 32, 33, 34 · AC-15 · TC-34, 35, 36.
- **Liên quan:** §5.5 (bảng giới hạn UI), §13.4 (`GET/PUT support/settings`, `/steps`, `/types`), §11 (`settings.*`), §12 (cột "Thiết lập Ticket" — oracle quyền, kiểm chéo S1/TC-03).
- **Dữ liệu:** H chỉ settings; H1 chỉ handle; ticket đang ở các bước/loại/ưu tiên để thử "không bỏ được"; payload API vượt giới hạn (0/525.601 phút, hệ số 0,09/10,01, giờ ngược, 201 ngày nghỉ, >30 bước, >50 loại, >10 ô).
- **Phụ thuộc:** S1; **ghi vào cấu hình dùng chung** → chạy sau S2–S5 hoặc trên môi trường cô lập và khôi phục cấu hình mặc định sau mỗi ca (ADR-001).
- **§15 chặn:** #9 (API thêm/bỏ bước khác UI — cần quy định cấu hình được hỗ trợ); #5 (thay đổi không tính lại ticket cũ); #3 (kỳ vọng 0 ngày — phần biên reopen/edit sở hữu S3, ở đây chỉ kiểm lưu).

#### S8 — Realtime, thông báo, hồi quy Hội thoại và lỗi
- **Mục tiêu:** đúng người nhận sự kiện tin trên kênh `private-workflow.user.{uid}`; không rò sang A3/B; làm mới chi tiết đúng `conversationId`; thông báo HRM đúng người nhận và mở đúng route; trạng thái tải/rỗng/lỗi/404; redirect 307 và quyền panel Hội thoại; chat khác công ty không bị nới quyền.
- **Sở hữu:** FR-20, 21, 24 · BR-29, 30 · AC-16 · TC-37, 38, 39, 40.
- **Liên quan:** §13.5 (6 mục realtime), §5.1 (307, menu), §11 (`customerDetail.notFoundTitle`, `agent.emptyTitle`, `errors.actionFailed`), BR-16 phần realtime (sở hữu S1).
- **Dữ liệu:** A1, A2, admin A, A3, B, H1, H2; hai phiên cùng ticket; thiếu `ticketCode`; H mất `handle`; ticket >200 tin; quyền Hội thoại khác nhau.
- **Phụ thuộc:** S2 + S4 (dữ liệu và luồng gửi tin); **dịch vụ realtime (Reverb) hoạt động**; thông báo HRM hoạt động. Quan sát frame WebSocket và GET tải lại; không dùng 600 ms/60 s làm cam kết.
- **§15 chặn:** #4 (phạm vi nghiệm thu realtime: chưa có sự kiện ticket riêng cho đổi bước/giao/ưu tiên/đánh giá); #13 (công tắc "Chỉ nhân viên được phân công xem hội thoại" và tab SUPPORT chưa làm); #10 (hasMoreMessages không tải tiếp); #1 (Reverb thật chưa kiểm).

---

## Bảng tổng: slice × FR × BR × AC × TC (mỗi mã đúng một chủ sở hữu)

| Slice | FR | BR | AC | TC |
|---|---|---|---|---|
| S1 | 01 | 01, 02, 16 | 03, 04, 11 | 01, 02, 03, 04, 22 |
| S2 | 02, 03, 04, 05 | 03, 04, 05, 06, 24 | 01, 02 | 05, 06, 07, 08, 09 |
| S3 | 06, 07, 08 | 07, 11, 12, 13, 14, 15 | 07, 09, 10 | 10, 11, 12, 13, 14, 15 |
| S4 | 09, 10, 11, 12, 13, 14, 15 | 08, 09, 10, 17, 23 | 05, 06, 08 | 16, 17, 18, 19, 20, 21, 23 |
| S5 | 18 | 18, 19, 20, 21, 22 | 12 | 24, 25, 26, 27, 28, 29 |
| S6 | 16, 17, 19 | 25, 26, 27, 28 | 13, 14 | 30, 31, 32, 33 |
| S7 | 22, 23 | 31, 32, 33, 34 | 15 | 34, 35, 36 |
| S8 | 20, 21, 24 | 29, 30 | 16 | 37, 38, 39, 40 |
| **Số lượng** | **24 / 24** | **34 / 34** | **16 / 16** | **40 / 40** |

Kiểm đếm: FR 1+4+3+7+1+3+2+3 = 24; BR 3+5+6+5+5+4+4+2 = 34; AC 3+2+3+3+1+2+1+1 = 16; TC 5+5+6+7+6+4+3+4 = 40.

Quy tắc chia phần dùng chung: FR-04/05 thuộc S2 (hành vi danh sách/chi tiết) còn mặt bảo mật của cùng response (AC-03, AC-11, BR-02, BR-16) thuộc S1. FR-24 thuộc S8 (trạng thái lỗi/rỗng + hồi quy Hội thoại); phần chặn route theo quyền thuộc FR-01/S1. BR-24 thuộc S2 (chỉ số danh sách), phần KPI trung bình ở S5 (TC-29) chỉ "liên quan".

---

## Dependency order

Cổng thực thi chung **G0** (mọi slice): bản BE/FE đang chạy khớp MR !4975/!3320; migration quyền + workflow; `SUPPORT_HOME_COMPANY_ID`; `support:install` xong, dự án `custom`; `workflow_rules` bật ở công ty nhà; tài khoản H/A/B đủ (§4 mục 6); quyền đã làm mới. Phần **thiết kế** (plan + case) làm được ngay cho cả 8 slice vì AC-source đã có (shift-left); chỉ **execute** mới chịu cổng dưới.

| Slice | Chờ slice nào | Chờ hạ tầng/tài nguyên |
|---|---|---|
| S1 | G0 | — (Reverb tùy chọn cho phần socket khách) |
| S2 | S1 | media thử, Goni tắt |
| S3 | S1, S2 | đồng hồ thử/dữ liệu dựng (biên thời gian), Workflow rule chặn thử |
| S4 | S1 (S2 nhẹ) | MySQL thật cho tranh chấp, quyền task |
| S5 | S4 | đồng hồ thử, môi trường cô lập (không dùng chung) |
| S6 | S3, S7 | scheduler, worker `goni-agent`, `GONI_AGENT_ENABLED`, Goni đã tham gia dự án, đồng hồ thử |
| S7 | S1 (chạy sau S2–S5) | cấu hình dùng chung → môi trường cô lập hoặc khôi phục mặc định |
| S8 | S2, S4 | Reverb/WebSocket, thông báo HRM |

### Thứ tự đề xuất

1. **S1** — rủi ro cao nhất, ít phụ thuộc, nền cho mọi slice.
2. **S2** — luồng chính tạo ticket + danh sách; sinh dữ liệu cho slice sau.
3. **S4** — luồng Gopany; thường lộ lỗi lớn (tranh chấp, rollback); cần để dựng trạng thái cho S3/S5.
4. **S3** — vòng đời phía khách (cần S4 để đưa ticket về bước chờ/đã xử lý).
5. **S5** — SLA (tính toán chính xác, cần S4 + đồng hồ thử).
6. **S7** — Thiết lập, chạy khi các slice dùng chung cấu hình đã xong hoặc trên môi trường cô lập.
7. **S6** — scheduler + Goni (phụ thuộc nhiều hạ tầng nhất; tách phần "Goni thật").
8. **S8** — realtime + thông báo + hồi quy; cần Reverb, và hồi quy Hội thoại nên chạy sau cùng của đợt.
Ghi chú: S6 và S8 có thể bắt đầu giai đoạn thiết kế song song với S1–S4, chỉ execute khi hạ tầng sẵn sàng.

---

## Validation shape (cross-story)

| Behavior ID | Mô tả | Layer | Status |
|---|---|---|---|
| `QA-INIT-001` | Vòng đời đầy đủ A1 tạo → H1 nhận/trả lời/chờ khách → A1 trả lời → H1 đã xử lý → A1 đánh giá/đóng; SLA đúng ở mỗi bước (S2→S4→S3→S5) | e2e | `🚧 planned` |
| `QA-INIT-002` | Ticket của A không rò sang A3/B ở list, detail, chat, notes, thông báo, realtime, dù thao tác Gopany ghi chú/task (S1→S4→S8) | e2e | `🚧 planned` |
| `QA-INIT-003` | Tự đóng/nhắc theo lịch, người đúng nhận thông báo và mở đúng route (S6→S8) | e2e | `🚧 planned` |
| `QA-INIT-004` | Đổi cấu hình Thiết lập → ticket mới theo cấu hình mới, ticket cũ không bị tính lại hàng loạt (S7→S5) | e2e | `🚧 planned` |

---

## Open decisions

- [ ] **D1:** Môi trường cô lập + đồng hồ thử cho S3 (biên), S5, S6, S7 — xem `ADR-001_support-ticket-test-env-clock-strategy.md` (Proposed).
- [ ] **D2:** Có chấp nhận "Goni thật" là nhóm ca tách riêng, không chặn nghiệm thu S1–S5, S7? (§15 #1, #11).
- [ ] **D3:** Phạm vi nghiệm thu realtime (§15 #4): chỉ tin hội thoại, hay yêu cầu thêm đổi bước/giao/ưu tiên.
- [ ] **D4:** Kỳ vọng ca biên chưa chốt: 0 ngày (§15 #3), giới hạn form (§15 #7), giao người không có `handle` (§15 #12). Ca liên quan viết "Chờ Q-nn", không viết kỳ vọng tự suy.
- [ ] **D5:** Thứ tự chạy trên Test dùng chung vs môi trường cô lập: S7 phải khôi phục cấu hình sau mỗi ca.

---

## QA impact

- **Automation gợi ý:** `apiBe` (rest-assured) / `apiAlt` (karate) cho ma trận quyền S1, biên S2/S3/S7, mã lỗi 43001–43009, 42201/42202; `e2eWeb` (Playwright) cho S2/S3/S4 luồng chính, S8 realtime. Không có `.project-config.yml` nên stack tự chọn khi slice vào pipeline.
- **Hard gate chạm:** security-test, multi-tenant-isolation (S1, S8), data-integrity (S4, S5, S7), cross-service-e2e (S6, S8).
- **Dev-owned (ngoài phạm vi QA):** unit/integration/contract — kể cả `tests/Workflow/Support/*` và `src/features/support-ticket/utils/__tests__/` (NR:532).
- **Ngoài phạm vi sản phẩm (NR:44):** mobile, email, nhập từ kênh khác, báo cáo thống kê riêng, khách hỗ trợ lẫn nhau, đổi nghiệp vụ Omnichannel; không có xoá ticket, sửa tiêu đề, quản lý follower sau tạo, tải tiếp lịch sử.

---

## Exit criteria

- [ ] Cả 8 slice `Done`: AC coverage 100% (16/16 AC), blocking pass 100%, 0 critical open
- [ ] 40/40 TC gốc có kết quả riêng cho từng biến thể (NR:487)
- [ ] 4 behavior `QA-INIT-001…004` `✅ covered`
- [ ] Mỗi điểm §15 có ghi nhận riêng (đạt kỳ vọng hiện tại theo code / lệch cần BA chốt), không gộp vào PASS
- [ ] Ca thời gian/scheduler/Goni/realtime ghi rõ môi trường và hạ tầng đã dùng (không PASS mà chưa chạy hạ tầng thật)
- [ ] Hồi quy menu/Hội thoại/thông báo xanh
- [ ] QA sign-off cho NR-SUPPORT-01 v1.0.0

---

## Risk register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Rò dữ liệu liên công ty qua API/realtime/chat | Medium | High | S1 chạy đầu, kiểm response + frame socket, không chỉ UI |
| Ca SLA/scheduler flaky hoặc không chạy được vì không có đồng hồ thử | High | High | ADR-001; dữ liệu dựng sẵn; DevOps cho chạy tay lệnh |
| Đổi cấu hình ở S7 làm hỏng dữ liệu của slice khác | Medium | High | Chạy S7 sau hoặc trên môi trường cô lập; khôi phục mặc định |
| Goni/Reverb/MySQL thật chưa từng kiểm (§15 #1) | High | Medium | Tách nhóm ca "hạ tầng thật"; ghi `Chờ` thay vì suy kết quả |
| Nhiều kỳ vọng chưa chốt (§15 #2,3,7,12) làm ca biên mơ hồ | High | Medium | Ghi `Chờ Q-nn`; không bịa kỳ vọng |
| Slice quá lớn (S3, S4 ~50 case) | Medium | Low | Nếu vượt ~10 AC-source trong plan thì tách theo ranh giới capability, không tách theo test type |

---

## Mâu thuẫn / thiếu trong tài liệu khi chia slice

1. **Chỉ số danh sách khách:** §5.2 (NR:90) liệt kê 4 chỉ số (Đang mở, Cần anh/chị phản hồi, Đã xử lý tháng này, Phản hồi đầu tiên); BR-24 (NR:274) tính thêm "ưu tiên cao" và "chờ đánh giá" và TC-09 nhắc `pendingRating`. Không rõ UI có hiển thị hai chỉ số sau hay chỉ API trả.
2. **"Đã được bật dùng ticket"** (AC-01) không có định nghĩa: không thấy cấu hình bật/tắt theo từng công ty khách, chỉ có công ty nhà → `enabled=false`.
3. **Tab "Sắp quá hạn" (FR-09)** chỉ có ngưỡng chip `soon` (BR-22); chưa nói rõ tab dùng đúng ngưỡng đó cho đồng hồ nào (phản hồi đầu hay xử lý).
4. **Thiếu TC cho:** PATCH/ghi chú/nối task trên ticket đã đóng (BR-09, §15 #12); tranh chấp mã ticket (BR-03); giới hạn 200 ứng viên mỗi lượt scheduler (BR-25); UID dạng chuỗi số vs staff ID nội bộ (BR-05); cửa sổ 24 giờ của `clientId` (BR-12, chỉ có biến thể "cùng ID"); a11y; hiệu năng (NR:168 nói chưa có chỉ tiêu). Slice nên bổ sung ca từ BR.
5. **Đường dẫn Thiết lập** viết hai kiểu: "Cài đặt › Chăm sóc khách hàng › Ticket" (NR:42) và "Cài đặt › Công ty › Chăm sóc khách hàng › Ticket" (NR:83).
6. **Lệch giữa kỳ vọng và hiện trạng đã tự nêu:** câu xác nhận đóng không đúng nhánh Huỷ (§15 #2); ô soạn Gopany còn ở ticket đóng rồi bị 43002; ô tìm "Tìm mã, tiêu đề, công ty" nhưng không tìm công ty (§15 #8). Đây là finding đã biết — QA ghi nhận, không đánh FAIL cho tới khi BA chốt.
7. **Đã kiểm khớp số học:** TC-24…27 (hạn SLA mẫu theo lịch 08:00–17:30, 30/10/2026 là thứ Sáu) cho kết quả khớp tính tay; không phát hiện lệch.
8. **Số đếm trong tài liệu khớp:** 24 FR, 34 BR, 16 AC, 40 TC (NR:559).

---

## Lịch sử

| Ngày | Action | By | Ghi chú |
|---|---|---|---|
| `2026-10-31` | Tạo initiative | qa-initiative-builder | Decompose từ NR-SUPPORT-01 v1.0.0; 8 slice; kèm ADR-001 (Proposed) |
