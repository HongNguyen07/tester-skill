---
featureId: NR-SUPPORT-01
title: Ticket hỗ trợ giữa Gopany và công ty khách (New Request, v1.0.0)
sourceDoc: tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md (560 dòng; New Request v1.0.0 ngày 31/10/2026; tác giả Codex, viết từ code hrm-api + gopany-operation-fe-v2)
specHienHanh: không có (tính năng mới). Chỉ liên quan nhẹ G022 (Trung tâm thông báo), G027 (Thông báo đẩy)
initiative: wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md
createdBy: QA
createdAt: 2026-10-31
updatedBy: QA
updatedAt: 2026-10-31
confirmedBy: Hồng (QA)
confirmedAt: 2026-10-31
phase: Phase 2–3 theo slice (S1, S2, S4 đang chạy); intake mức PARENT, 8 slice chia trong INIT-001
status: high-risk-confirmed
lane: high-risk
---

# INTAKE — NR-SUPPORT-01 Ticket hỗ trợ Gopany và công ty khách

> Phase 1 (qa-intake-classifier), mức PARENT. Chỉ phân loại; plan / case / slice nằm ở file khác. Initiative chia slice: `wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md`.
> Quy ước trích dẫn: `NR:<dòng>` = dòng trong file nguồn (front matter). FR-nn, BR-nn, AC-nn, TC-nn, §nn là mã của chính tài liệu NR.
> **Quy ước project đã áp dụng:** (1) không có `wiki/features/FEAT-*.md` và không có `.project-config.yml`: AC-source = tài liệu NR (FR / BR / AC / TC / §12 / §13 / §15), không trả `blocked-no-ac`; (2) `tailieu/` là bản duy nhất; (3) trục truy vết = Business Rule (kèm FR / AC); (4) không bịa mã lỗi, endpoint, chuỗi UI: chỉ dùng cái tài liệu nêu (§11, §13); (5) shift-left: high-risk vẫn đi tiếp Phase 2–3, case phụ thuộc câu hỏi mở ghi `Chờ Q-nn`; Q chặn toàn cục thì dùng giả định minh bạch, không `Chờ` hàng loạt.
> **Khác các CR Zalo Chat trước:** tài liệu do Codex viết từ code (không phải BA), nên có sẵn errorCode, endpoint, chuỗi UI, 40 TC và 13 điểm mở §15 đã có người chốt + hạn. "Kỳ vọng theo code" là điểm xuất phát (NR:15, NR:536), không phải bản duyệt của BA.

## 1. Nguồn và AC-source (B1)

| Hạng mục | Số lượng | Vị trí |
|---|---|---|
| Functional Requirement | **24** (FR-01 … FR-24) | NR:137-160 |
| Business Rule | **34**: 9.1 = BR-01…17 (quyền, dữ liệu, vòng đời); 9.3 = BR-18…30 (SLA, lịch, Goni, thông báo, realtime); 9.4 = BR-31…34 (thiết lập) | NR:208-224, 268-280, 288-291 |
| Bảng bước / loại / SLA mặc định (§9.2, bảng SLA) | 7 bước, 6 loại, 4 mức ưu tiên | NR:232-262 |
| Acceptance Criteria Given/When/Then | **16** (AC-01 … AC-16) | NR:301-316 |
| Test case của tác giả | **40** (TC-01 … TC-40), ưu tiên Cao/Trung bình | NR:491-530 |
| Ma trận quyền §12 | 8 vai trò × 6 nhóm quyền | NR:354-363 |
| API §13 | 9 endpoint khách + 12 agent + 3 nhóm thiết lập; bảng errorCode 14 dòng | NR:389-467 |
| Chuỗi UI §11 | 23 khoá | NR:324-346 |
| UI §5 | 7 màn hình / đường dẫn + mô tả hành vi | NR:76-129 |
| Điểm mở §15 | **13** (mỗi điểm có người chốt + hạn) | NR:539-551 |

**Kết luận B1: đủ AC-source, không `blocked-no-ac`.** Trục trace = BR (34), gắn FR / AC / TC.

### 1.1 Chất lượng AC-source: AC quá gộp, một số BR không có AC

AC dùng được (Given/When/Then, có errorCode, có số), nhưng **16 AC phủ 34 BR bằng cách gộp**, QA không thể coi "16 AC pass" là phủ đủ. Bảng BR → AC / TC (cột cuối là nơi phải bù):

| BR | AC phủ | TC tác giả | Nhận xét |
|---|---|---|---|
| BR-01 | AC-04 | TC-02, TC-03 | Đủ |
| BR-02 | AC-03 | TC-04 | Đủ; 404 cho người ngoài phạm vi |
| BR-03 (bộ đếm mã, có khoá, duy nhất) | **không** | TC-05 (chỉ "mã duy nhất") | **Thiếu AC.** Không có ca song song / khoá; phụ thuộc MySQL (Q-17) |
| BR-04, BR-05 | AC-02 | TC-06, TC-07 | AC-02 gộp "form thiếu / API sai kiểu / giới hạn" |
| BR-06 (ưu tiên, ngoại lệ bỏ priority) | **không** | TC-08 | **Thiếu AC.** TC-08 tự nêu ngoại lệ |
| BR-07 (closed/canceled theo mã, resolved) | AC-09 (một phần) | TC-16 | Gộp |
| BR-08 | AC-05 | TC-17 | Đủ (race: Q-17) |
| BR-09 (sửa mọi ticket; đổi loại không kiểm lại; không chốt cấm khi đã đóng) | **không riêng** | TC-19 | **Thiếu AC.** Nhiều hành vi "theo code" cần BA xác nhận (Q-12, Q-23) |
| BR-10 | AC-06, AC-08 | TC-18, TC-20 | Đủ |
| BR-11 | AC-07 | TC-12 | Đủ; ngoại lệ chỉ `TransitionDeniedException` |
| BR-12 (clientId 24 giờ) | **không** | TC-11 | **Thiếu AC.** Web sinh ID mới mỗi lần (Q-24) |
| BR-13, BR-14 | AC-09 (**gộp 4 trạng thái × 3 hành động**) | TC-13, TC-14 | AC-09 quá gộp: cần tách theo trạng thái |
| BR-15 | AC-10 | TC-15 | Đủ |
| BR-16 (không lộ nội bộ; chat API chung) | AC-11 (**gộp UI + API + realtime**) | TC-22, TC-40 | Gộp 3 bề mặt: tách thành 3 case |
| BR-17 | AC-11 (một phần) | TC-23 | Thiếu AC cho nối task, nối lặp, task sai phạm vi |
| BR-18…BR-22 | AC-12 (**gộp 5 BR**) | TC-24…TC-29 | AC-12 quá gộp. Bù: TC-24…TC-29 có số cụ thể (QA đã kiểm lại số học, xem §3.3) |
| BR-23 (hàng chờ, sort, tab count) | **không** | TC-16 | Thiếu AC |
| BR-24 (4 chỉ số khách, KPI 500 ticket) | **không** | TC-09, TC-29 | Thiếu AC |
| BR-25, BR-26 | AC-13 (gộp tự đóng + nhắc + đồng bộ) | TC-30, TC-31 | Gộp; không AC riêng cho BR-26 |
| BR-27, BR-28 | AC-14 | TC-32, TC-33 | Đủ; nhánh Goni đến muộn không có (Q-11) |
| BR-29 (thông báo HRM) | **không riêng** (AC-16 chỉ "mở đúng route") | TC-39 | **Thiếu AC** cho bảng người nhận |
| BR-30 (realtime) | AC-16 (**gộp tin + thông báo + mốc đọc**) | TC-37, TC-38 | Gộp |
| BR-31…BR-34 | AC-15 (**gộp 4 BR thiết lập**) | TC-34…TC-36 | AC-15 quá gộp |

**FR không có AC riêng:** FR-08 (mốc đọc), FR-09 (hàng chờ), FR-10 (tạo thay), FR-14 / FR-15 (ghi chú, task), FR-17 (gợi ý), FR-24 (tải / rỗng / lỗi). **Chưa có TC cho:** `GET support/agent/companies`, kiểu xem Bảng, nhóm thu gọn Đã đóng/Đã huỷ ở phía agent, badge hai menu (60 s), sao chép liên kết, `support/meta` khi `enabled=false` ở API ngoài TC-02, bộ messages EN, a11y, trạng thái tải / rỗng từng màn, gói `custom`/`free`/`basic`/`expand` từng loại, lỗi 43001, 43008, giới hạn 200 ứng viên / lượt (BR-25), 500 ticket cho KPI.

### 1.2 Cách dùng 40 TC của tác giả

- **Gợi ý và đối chiếu phủ, không thay test design của QA.** Không chép nguyên; QA vẫn thiết kế theo BR bằng kỹ thuật (biên, bảng quyết định vai × trạng thái, state-transition vòng đời, pairwise cho thiết lập).
- Mỗi case QA phải trace được BR + AC; TC-nn chỉ ghi như "đối chiếu" trong cột Trace. Case nào chỉ có TC-nn mà không có BR / AC thì không sinh.
- TC của tác giả tự nhận "chưa đánh dấu đạt" (NR:487). Báo cáo lịch sử của dev không được dùng làm bằng chứng đạt (NR:532).
- Số liệu SLA của TC-24…TC-28 là **dữ liệu có kiểm soát**, dùng được làm oracle sau khi QA kiểm lại số học (§3.3 đã kiểm: khớp).
- Các TC có "ghi nhận câu xác nhận chưa đúng nhánh Huỷ" (TC-13), "extra chưa hiện" (TC-40): đó là kỳ vọng theo code, xem §3.

## 2. Baseline

**Tính năng MỚI, không có spec hiện hành, không có "trước / sau CR".** Baseline = hành vi theo code do NR ghi (NR:15: "nguồn thực thi được ưu tiên hơn plan, báo cáo và thiết kế"; HEAD đọc BE `356490091`, FE `6cfe98d9c` không chắc là bản đang chạy trên dev). Hệ quả:

- Không có "spec chưa cập nhật" để chuyển thành câu hỏi BA theo kiểu CR. Thay vào đó mọi **lệch giữa code và plan / thiết kế / báo cáo** thành câu hỏi (§3, §7).
- Phiên bản chạy trên Test chưa xác nhận (Q-01): không biết commit nào đang chạy, nên kỳ vọng theo code là có điều kiện.
- Chạm nhẹ spec khác (QA ghi để regression, không sửa spec): **G022** Trung tâm thông báo (khung 4 tab Cửa hàng / Công việc / Hội thoại / Hệ thống, G022:37) và **G027** Thông báo đẩy. NR nói thông báo SUPPORT nằm trong tab **Tất cả**, chưa có tab SUPPORT (NR:481, NR:551); G022 không mô tả tab "Tất cả" trong đoạn đã đọc (Q-19).

## 3. Lệch giữa code và plan / thiết kế / báo cáo (NR đã nêu) = kỳ vọng theo code + câu hỏi BA

QA **ghi nhận** các hành vi này như kỳ vọng theo code (case dùng hành vi hiện tại làm oracle, ghi `Chờ Q-nn` ở phần kết quả mong muốn), đồng thời đây là câu hỏi cho BA / Dev.

| # | Lệch | Kỳ vọng theo code | Còn mở | Dòng | Q |
|---|---|---|---|---|---|
| L1 | Giới hạn tệp: thiết kế 20 MB mỗi tệp; code web 10 tệp, ảnh ≤ 2 MiB, tệp khác ≤ 5 MiB, tổng ≤ 15 MiB; API nhận ≤ 20 media; chuỗi UI nói "2 MB / 5 MB" | Dùng giới hạn code, **không** dùng 20 MB | Mong muốn của BA; chuỗi UI MB vs MiB | NR:96, 330, 545 | Q-07 |
| L2 | Tiêu đề: web 191, API 3–255; form web chỉ kiểm rỗng nên 1–2 ký tự lên backend rồi bị 422 | Web chặn nhập > 191; API 255 nhận, 256 bị 422; 1–2 ký tự bị 422 từ API | Thống nhất 191 / 255; kiểm min 3 ở web | NR:94, 545 | Q-07 |
| L3 | Ô tìm hàng chờ ghi "Tìm mã, tiêu đề, công ty" nhưng `q` chỉ tìm mã / tiêu đề | Tìm theo tên công ty bằng `q` không ra; phải dùng bộ lọc công ty | Sửa chữ hay sửa tìm | NR:108, 546 | Q-08 |
| L4 | Tạo thay: ưu tiên lấy từ meta phiên nhà (không theo công ty vừa chọn); web không có tệp / follower, ẩn loại cần tệp; API rộng hơn | Theo code; đổi Khẩn cấp được sau khi tạo | Bổ sung UI hay giữ giới hạn | NR:110, 546 | Q-08 |
| L5 | `extra` có trong API nhưng hai màn chi tiết không hiện | Người xử lý không thấy đường dẫn màn lỗi / ảnh chụp khách nhập | Bắt buộc nhập nhưng không đọc được | NR:104, 548 | Q-10 |
| L6 | `hasMoreMessages` không tải tiếp (BE tối đa 200 tin / lần) | Ticket > 200 tin chỉ thấy phần đã trả, không có nút tải thêm | Cách đọc lịch sử cũ | NR:548, TC-40 | Q-10 |
| L7 | Hộp xác nhận đóng nói "có thể mở lại" nhưng đóng ở bước chưa kết thúc thành `canceled` và không mở lại được | Câu chung (NR:339) hiện cả ở nhánh Huỷ | Sửa câu / tách hộp | NR:220, 339, 540 | Q-02 |
| L8 | `canReply` vẫn true ở `resolved` hết hạn: còn ô soạn, gửi bị 43004; ô gửi phía agent còn ở closed/canceled, gửi bị 43002 | Ô soạn hiện, gửi bị lỗi | Ẩn ô hay giữ | NR:459-460, 540 | Q-02 |
| L9 | "0 ngày = tắt" (UI) vs code: `reopenDays=0` đặt hạn đúng lúc resolved; `editDays=0` giữ cửa sổ tới đúng `ratedAt`; không có nhánh chặn riêng khi bằng hạn; đổi cấu hình không xoá hạn ticket cũ | Theo BR-14: mở lại được khi hiện tại "không sau" hạn, nên tại đúng hạn mở được | Kỳ vọng tại biên bằng hạn; tác động ticket cũ | NR:127, 221, 289, 541 | Q-03 |
| L10 | Thiết kế có công tắc "Chỉ nhân viên được phân công xem hội thoại"; code chỉ giữ các panel hiện có | Không có công tắc | Có đưa vào không | NR:551 | Q-13 |
| L11 | Báo cáo web cũ nói HTML thành chữ thường; code gửi / hiển thị HTML đã lọc | Theo code (rich editor); không dùng báo cáo cũ | — | NR:549 | Q-11 |
| L12 | Thiết kế cột Goni có bài hướng dẫn theo nội dung; code chỉ hiện lời giới thiệu theo loại, không kiểm `connected` ở form tạo | Theo code | — | NR:94, 549 | Q-11 |
| L13 | Báo cáo web ban đầu "chưa làm tạo thay"; code đã có | Theo code | — | NR:546 | Q-08 |
| L14 | Plan nói "hỏi đánh giá khi đóng"; handler mở đánh giá từ `resolved` / `closed` | Theo handler (BR-15) | Đóng sớm → canceled, không mở đánh giá | NR:222, 540 | Q-02 |
| L15 | Ghi chú "app chưa hỗ trợ SUPPORT" (backend ban đầu) vs web hiện có định tuyến | Theo web hiện tại; chưa có tab SUPPORT | — | NR:481, 551 | Q-13, Q-19 |
| L16 | Kỳ vọng 403 cho thiếu quyền: tài liệu ghi "403 / 21000 thông thường" mơ hồ | Thiếu quyền → 403 | errorCode chính xác | NR:453 | Q-18 |

Thêm các **hành vi theo code đáng chú ý** (không phải lệch nhưng dễ bị coi là lỗi): bước `closed` không cho người xử lý chọn (NR:114); mọi người H có `.handle` sửa mọi ticket, kể cả đã đóng (BR-09); đổi loại không kiểm lại ô bắt buộc loại mới (BR-09); API tạo trả HTTP 200 (NR:373); KPI "phản hồi đầu" không trừ thời gian dừng (BR-24); không có cập nhật hàng loạt hạn ticket cũ khi đổi thiết lập (BR-21, §15.5).

### 3.1 Cách ghi vào case

- Case chứa hành vi L1–L16: cột kết quả mong đợi = hành vi theo code + dòng "Chờ Q-nn: BA chốt có sửa không". Nếu BA sửa, case đổi kỳ vọng; nếu giữ, bỏ `Chờ`.
- Đối chiếu bắt buộc với **kỳ vọng thực** khi chạy: lệch khỏi code mới là bug; lệch khỏi thiết kế nhưng đúng code ghi nhận là "ghi nhận theo §15", không mở defect Critical.

### 3.2 Điểm tài liệu mâu thuẫn nội bộ (QA phát hiện)

| # | Điểm | Vị trí |
|---|---|---|
| I1 | TC-02 nói "API tạo bị 403" cho người H; §13.4 cho 403 là "thiếu quyền" nhưng errorCode "21000 thông thường" không rõ; BR-01 nói "công ty nhà không tạo qua API khách". Chưa rõ 403 do thiếu `.create` hay do là công ty nhà | NR:208, 453, 492 |
| I2 | §12 hàng "Người H không quyền ticket" ghi "Không qua API ticket" không nêu mã trả | NR:363 |
| I3 | BR-18 "một ngày = 480 phút" trong khi khung làm việc mặc định là 570 phút / ngày; phần UI cài đặt cho đổi thời hạn theo "ngày" (NR:124) → kỳ vọng khi nhập "1 ngày" chưa nêu rõ (480 phút) | NR:124, 268 |
| I4 | NR:15 nói HEAD đọc "không khẳng định là merge commit"; NR:8 nói MR !4975 / !3320 đã merge dev | NR:8, 15 |
| I5 | `support/meta` trả "enabled=false, không 403" cho công ty nhà (NR:391) nhưng TC-02 "trang không cho dùng / tạo; API tạo bị 403" | NR:391, 492 |
| I6 | §12 hàng "Quản trị H" ghi có quyền xử lý và thiết lập "theo kiểm tra admin" (NR:362) trong khi NR:56 nói quản trị công ty nhà "có quyền xử lý và thiết lập theo kiểm tra admin; không dùng luồng tạo ticket phía khách"; không rõ quyền đến từ vai trò admin hay từ grant `support_ticket.handle` / `.settings` tường minh | NR:56, 362 |
| I7 | BR-10 cho Gopany gửi tin "khi ticket chưa kết thúc" (NR:217) còn BR-07 nói `resolved` "vẫn cho một số thao tác" (NR:214) và 43002 chỉ nêu "đã đóng/huỷ" (NR:457); không rõ Gopany gửi tin ở `resolved` được hay không. Bảng tác nhân §9.2 nêu tác nhân **vào** từng bước nhưng không nêu cạnh **ra khỏi** `resolved` cho Gopany (NR:238) | NR:214, 217, 238, 457 |
| I8 | BR-13 nói người xử lý mặc định được Huỷ (NR:220) nhưng §5.4 chỉ nêu hai nút nhanh **Chuyển đội kỹ thuật** và **Đã xử lý**, không nêu nút Huỷ (NR:114) | NR:114, 220 |

### 3.3 QA kiểm lại số học các TC SLA (oracle)

Lịch mặc định 08:00–17:30, T2–T6 (570 phút / ngày làm việc), mỗi "ngày" cam kết = 480 phút, 30/10/2026 = thứ Sáu. Medium = 480 / 2.400 phút.
- TC-24: T6 09:00 → phản hồi 17:00 ngày 30/10 (khớp); xử lý: còn T6 510 + T2, T3, T4 (570 mỗi ngày) → còn 180 → T5 05/11 11:00 (khớp). T7 10:00 → phản hồi T2 02/11 16:00 (khớp).
- TC-25: nghỉ 02–03/11 → 09/11 11:00 (khớp). TC-26: hệ số 0,5 → 240 phút → 13:00; 24/7 hệ số 1: 40 giờ liền → 01:00 CN 01/11 (khớp).
- TC-27: dừng lúc 10:00 đã dùng 60 → còn 2.340; chạy lại T2 09:00 → T6 06/11 10:00 (khớp). TC-28: 25% của 4.800 = 1.200 → "dưới 25%" nên 1.200 = ok, 1.199 = soon (khớp BR-22); cam kết 100: 60 ok, 59 soon (khớp).
- Kết luận: số liệu TC-24…TC-28 nhất quán với BR-18…BR-22. Dùng làm oracle, vẫn cần QA tự thiết kế thêm biên (đúng 17:30, đúng 08:00, qua nửa đêm, ngày lễ trùng cuối tuần).

## 4. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bằng chứng) |
|---|---|---|
| `security-test` | **Có — HARD GATE** | 8 vai trò × quyền `support_ticket.create / handle / settings` (§12, NR:354-363); khách không được xem ticket người khác (BR-02), ghi chú / `links` / `taskId` / `internalData` không lộ khách (BR-16, AC-11); `.handle` / `.settings` chỉ có hiệu lực ở công ty nhà, kể cả admin khách không vượt (BR-01); API vẫn kiểm lại khi web ẩn nút (NR:86); HTML nhập vào phải được lọc (NFR NR:165, TC-10) |
| `multi-tenant-isolation` | **Có — HARD GATE** | Ticket thuộc `customer_company_id`; ticket A là 404 với B kể cả admin B (AC-03, §12, TC-04); media / follower / người mở phải cùng công ty (BR-05); realtime audience theo công ty (BR-30, kênh `workflow.user.{uid}`, NR:476); chat loại khác giữ kiểm cùng công ty (NR:164, TC-40) |
| `data-integrity` | **Có (flag); hard gate tạm** | Bộ đếm mã ticket có khoá + cột unique (BR-03); `transaction` / rollback khi lỗi chuyển bước (BR-10, BR-20, NFR NR:166); migration quyền + migration workflow + `support:install` phải idempotent, giữ cấu hình đã sửa (NR:62-63, TC-01); SLA tính giờ làm việc / gói / dừng-chạy (BR-18…22) sai là hỏng cam kết. **Không có tiền / tồn kho**; hard gate này dựa vào migration + counter + rollback, là gate yếu nhất của NR. Hạ lại flag nếu Dev xác nhận migration có rollback và install idempotent đã được kiểm (Q-01) |
| `cross-service-e2e` | **Có — HARD GATE (tạm, theo Q-14/Q-04)** | hrm-api Workflow ↔ FE (gopany-operation-fe-v2) ↔ HRM notification ↔ realtime Reverb ↔ Goni worker (`goni-agent`) ↔ scheduler (`support:process-tickets` mỗi giờ) (NR:66, BR-25, BR-27, BR-29, BR-30). Phần lớn nằm trong cùng một BE app, nhưng có ít nhất 3 thành phần ngoài request-response (Reverb, queue Goni, scheduler) |
| `regression-scope` | **Có** | Chuyển thiết lập Hội thoại vào Cài đặt + redirect 307 (NR:86, FR-24), chat API chung (BR-16, `ChatMessageRepository`), module Công việc (dự án "Hỗ trợ khách hàng", `/browse/[code]`), Trung tâm thông báo (G022), Workflow rules, menu / route |
| `flaky-risk` | **Có** | SLA phụ thuộc đồng hồ (cần đồng hồ thử, Q-15); scheduler chạy mỗi giờ (BR-25); gom sự kiện chat 600 ms; badge hỏi lại 60 s; cache gợi ý Goni 10 phút (BR-28); tranh chấp nhận ticket đồng thời (TC-17); `clientId` 24 giờ (BR-12); realtime phụ thuộc socket |
| `no-ac-source` | Không | §1 |

Số flag (ngoài no-ac-source): **6**; hard gate: **4** (security-test, multi-tenant-isolation chắc chắn; data-integrity, cross-service-e2e tạm). → **lane high-risk** (căn: hard gate; số flag ≥ 4). Dù hạ hai gate tạm, lane vẫn high-risk nhờ security + multi-tenant.

**Test depth:** Happy / Edge / Error đủ mọi BR và AC + **exploratory + a11y + automation regression + confirm scope với user**. User đã quyết định shift-left: tiếp tục Phase 2–3, câu hỏi mở ghi `Chờ Q-nn`.

**Recommended test types:** `acceptance`, `system` (vòng đời ticket stateful trong hrm-api: tạo → nhận → chờ → resolved → đóng / mở lại), `e2e` (khách A ↔ Gopany H qua UI + realtime + thông báo), `regression`, `exploratory` (đồng hồ, race nhận ticket, phiên song song, đổi cấu hình khi ticket đang chạy), `a11y` (form tạo, trình soạn rich text, hộp xác nhận, hàng chờ, bảng thiết lập; bắt buộc vì có UI + high-risk), `perf-smoke` (ticket > 200 tin, danh sách perPage 100, KPI 500 ticket, scheduler 200 ứng viên / lượt; NR không có chỉ tiêu hiệu năng, NR:168). Unit / integration / contract (kể cả bộ `tests/Workflow/Support/*` của dev) thuộc dev, QA không lặp lại.

**Skills:** `qa-test-design` (bảng quyết định vai × trạng thái × hành động; state-transition vòng đời; biên giờ làm việc), `qa-test-types`, `qa-e2e-playwright` (hai phiên khách / Gopany, a11y), `qa-api-test` (kiểm quyền server, 404 vs 403, rò rỉ qua list / notes / chat, errorCode), `qa-test-data` (công ty A/B/H, 8 tài khoản, ticket theo bước, gói, lịch nghỉ, đồng hồ thử), `qa-defect`, `qa-exit-criteria`.

## 5. Điều kiện dữ liệu / môi trường

Trạng thái đã biết (NR:8, 62-70, 539): dev đã merge vào `dev` 31/10; migration + `support:install` đã chạy trên môi trường Test; công ty nhà là GOPANY COMPANY LIMITED (id 38); **chưa nghiệm thu, chưa chạy ca kiểm thử trên Test**; báo cáo BE chưa kiểm MySQL, Reverb, Goni thật; báo cáo web chưa ghép backend thật.

Cần dựng (NR:67-68, mục 4.6):
- **Công ty:** H (id 38, công ty nhà, `workflow_rules` bật), A, B (công ty khách; có gói / không gói, gói có `allowUrgent` hay không). Chưa rõ Test có sẵn A/B không (Q-16).
- **Tài khoản (dùng tên vai trò, không dữ liệu cá nhân):** quản trị A, A1 (người mở, có create), A2 (người theo dõi, không create), A3 (không liên quan), người B kể cả quản trị B, H1 và H2 (có handle), người H chỉ settings, người H không quyền ticket, quản trị H (thêm một tài khoản quản trị H **không có grant `support_ticket.*` tường minh** để kiểm Q-30). Cần cách cấp `support_ticket.*` và làm mới quyền phiên (NR:65, Q-16).
- **Ticket:** theo từng bước (new, in_progress, waiting_customer, escalated, resolved, closed, canceled), có / không có phụ trách, đủ 4 mức ưu tiên, 6 loại, tệp đính kèm thử, task kỹ thuật cùng / khác công ty, ticket > 200 tin, có `extra`, lịch nghỉ, gói có / không ghi đè.
- **Thời gian:** đồng hồ thử hoặc dữ liệu dựng sẵn trong môi trường cô lập (NR:68); mốc theo Asia/Saigon (code `Asia/Ho_Chi_Minh`, UTC+07:00). Không dùng múi giờ máy Tester suy hạn SLA (NR:167).
- **Dịch vụ phụ:** scheduler workflow (`support:process-tickets`), worker `goni-agent`, `GONI_AGENT_ENABLED` + Goni tham gia dự án của công ty nhà, Reverb / socket (NR:66, Q-14). Không có thì các AC-13, AC-14, AC-16 chỉ thực thi được phần API / dữ liệu dựng sẵn.
- **Dữ liệu đã dùng:** Test là môi trường dùng chung (Q-20): ghi lại cấu hình SLA / gói / giờ làm việc ban đầu trước khi test, khôi phục sau test; chụp trạng thái trước / sau `support:install` chạy lại.
- **Công cụ quan sát:** DevTools Network (WebSocket frame, GET tải lại), truy vấn DB hoặc API để đọc `dueAt`, `sla_paused_at`, `first_responded_at`, bộ đếm mã.

## 6. Regression cần canh

- **R1 Menu / route / quyền route:** nhóm menu **Hỗ trợ** (`/support`) chỉ cho công ty khách; **Chăm sóc khách hàng › Ticket khách hàng** (`/customer-support/tickets`) chỉ có handle; `/settings/customer-support/tickets` chỉ có settings; badge hai phía; route bị chặn (`protected-routes`, `use-nav-items`, `with-support-menu`).
- **R2 Cài đặt › Hội thoại:** các panel liên kết tài khoản, thẻ, tin nhắn mẫu, tài khoản ngân hàng ở `/settings/customer-support/conversations` giữ đúng quyền từng phần; URL cũ `/customer-support/setting` và đường con chuyển hướng 307 (NR:86, FR-24).
- **R3 Chat API chung:** hội thoại `support` chỉ đọc qua API chung, gửi qua đường đó bị 422 (BR-16); channel / DM / Zalo / Omnichannel khác công ty không bị nới quyền; resource khách dùng danh sách trường cho phép (NR:164, TC-40).
- **R4 Module Công việc (task):** dự án **Hỗ trợ khách hàng** (key `CSKH-`) xuất hiện trong Công việc; task tạo / nối từ ticket (BR-17) mở được qua `/browse/[code]` theo quyền task; task kỹ thuật hoàn tất không tự đổi ticket; không ảnh hưởng dự án khác; nhân viên công ty khách không thấy task / chat task (AC-11, TC-22).
- **R5 Trung tâm thông báo + thông báo đẩy (G022, G027):** thông báo `module=SUPPORT` hiện đúng tab, đúng người, mở đúng route; thông báo cũ (Nhắc hẹn, Mất kết nối Zalo) không đổi (Q-19).
- **R6 Workflow rules:** `workflow_rules` không tự bật (TC-01); chuyển bước vẫn chịu quy tắc Workflow / `TaskTransitionService`; `support:install` chỉ chạm dự án hỗ trợ, đặt dự án về `custom`, không đụng workflow khác; migration quyền không làm mất quyền vai trò cũ.
- **R7 Realtime chung:** kênh `workflow.user.{uid}` và `ChatMessageCreated / Updated / Deleted` dùng cho chat khác không bị ticket làm lệch; ticket không làm các màn chat khác tải lại thừa.
- **R8 Scheduler / queue:** `support:process-tickets` không làm chậm hoặc đổi các job lịch hiện có (`routes/console.php`).
- **R9 Đồng bộ nhân viên / UID:** lỗi 43008 (tài khoản chưa đồng bộ UID) khi tạo task; không ảnh hưởng đồng bộ nhân viên hiện có.

## 7. Câu hỏi mở (Q-01…Q-37)

Nhãn: **CHẶN KỲ VỌNG** = chưa viết được kỳ vọng cho nhóm case nêu; **CHẶN THỰC THI** = viết được kỳ vọng (theo code) nhưng chưa chạy được; **MỘT PHẦN** = viết được phần suy ra từ code, phần mong muốn chờ; **KHÔNG CHẶN** = QA có cách xử lý tạm. Q-01…Q-13 = 13 điểm §15 (giữ người chốt + hạn); Q-14… = QA phát hiện thêm.

### Từ §15 của tài liệu

| Q | Nội dung | Người chốt | Hạn | Loại chặn | Case ảnh hưởng |
|---|---|---|---|---|---|
| Q-01 (§15.1, NR:539) | Bằng chứng triển khai và tích hợp: phiên bản (commit) đang chạy trên Test, migration / `support:install` / quyền / công tắc `workflow_rules`, scheduler, worker, kết quả ca tranh chấp / realtime / model. Không suy "đã merge" = "đã nghiệm thu" | Tester và DevOps, phối hợp Dev BE/FE | Trước nghiệm thu dev | **CHẶN THỰC THI** (toàn bộ) | Tất cả; kỳ vọng theo code có điều kiện phiên bản |
| Q-02 (§15.2, NR:540) | Đóng / mở lại / đánh giá: đóng sớm → canceled không mở lại; câu xác nhận nói "có thể mở lại"; `canReply` true ở resolved hết hạn; ô gửi agent còn ở closed/canceled. Chốt sửa câu / nút (L7, L8, L14) | BA và Dev FE/BE | Trước chốt nghiệm thu vòng đời | **MỘT PHẦN** (viết kỳ vọng theo code, `Chờ Q-02` phần câu / nút) | AC-09, AC-10, TC-13, TC-14 |
| Q-03 (§15.3, NR:541) | Tắt cửa sổ thời gian: UI "0 = tắt" vs code (hạn tại đúng thời điểm); biên bằng hạn; tác động ticket cũ (L9) | BA và Dev BE | Trước nghiệm thu ca biên thời gian | **MỘT PHẦN** (biên theo BR-14: bằng hạn vẫn mở được; mong muốn chờ) | TC-14, TC-15, TC-34 |
| Q-04 (§15.4, NR:542) | Realtime chưa bao phủ mọi cập nhật: không có sự kiện riêng cho đổi bước / giao người / ưu tiên / đánh giá; notes dùng cache + hội thoại khác; badge 60 s. Chốt phạm vi nghiệm thu realtime | BA, Dev FE/BE và Tester | Trước nghiệm thu realtime | **MỘT PHẦN + CHẶN THỰC THI** (Reverb) | AC-16, TC-37, TC-38 |
| Q-05 (§15.5, NR:543) | Thiết lập trên ticket đang tồn tại: không tính lại hàng loạt `dueAt` / mốc dừng; đổi clock bước không cập nhật `sla_paused_at` ngay; `plan_type` chụp lúc tạo nhưng thông tin công ty theo gói hiện tại. Chính sách áp dụng cấu hình / gói mới | BA và Dev BE | Trước cho phép đổi SLA trên môi trường dùng chung | **CHẶN KỲ VỌNG** (phần "ticket đang tồn tại" của BR-21, TC-26, TC-34) | AC-12, AC-15, TC-26, TC-34 |
| Q-06 (§15.6, NR:544) | Quy ước ngày (480) vs khung 570 phút; `elapsedMinutes` / KPI không trừ thời gian dừng; lỗi đọc lịch nghỉ HRM chỉ ghi log. Xác nhận quy ước và cách diễn đạt | BA, Dev BE và DevOps | Trước nghiệm thu SLA | **MỘT PHẦN** (số học TC-24…TC-28 đã khớp, §3.3; cách diễn đạt KPI chờ) | AC-12, TC-24…TC-29 |
| Q-07 (§15.7, NR:545) | Giới hạn form: 20 MB (thiết kế) vs 2/5/15 MiB (code); tiêu đề 191 vs 255, thiếu min 3; ô file Ảnh chụp chỉ kiểm có media, không kiểm kiểu ảnh (L1, L2) | BA và Dev FE/BE | Trước chốt ca dữ liệu biên | **MỘT PHẦN** (kỳ vọng theo code) | TC-06, TC-07 |
| Q-08 (§15.8, NR:546) | Tạo thay khách và hàng chờ: web ẩn loại cần tệp, không chọn follower, ưu tiên theo meta phiên nhà; ô tìm hứa tìm công ty; xem resolved/closed/canceled chỉ qua `status` API (L3, L4, L13) | BA và Dev FE | Trước nghiệm thu thao tác Gopany | **MỘT PHẦN** | AC-05, TC-16, TC-21 |
| Q-09 (§15.9, NR:547) | Phạm vi sửa quy trình: API thêm / bỏ bước không bị ràng buộc, web chỉ sửa bước có sẵn; `options.allowed` chỉ kiểm tác nhân bước đích; API ticket chưa nhận input transition. Cấu hình hỗ trợ được phép | BA và Dev BE/FE | Trước bàn giao Thiết lập | **CHẶN KỲ VỌNG** (nhánh API thêm bước mới, bước đường vào từ mọi bước) | BR-33, TC-20, TC-36 |
| Q-10 (§15.10, NR:548) | Lịch sử dài (200 tin, không tải tiếp) và ô bổ sung `extra` không hiện; đổi loại không yêu cầu điền lại (L5, L6) | BA và Dev FE/BE | Trước nghiệm thu ticket dài và loại Báo lỗi | **MỘT PHẦN** (đây là khả năng người xử lý không đọc được thông tin bắt buộc nhập: có thể thành defect Major) | TC-40, TC-06 |
| Q-11 (§15.11, NR:549) | Nội dung định dạng và Goni: job Goni chưa có chốt bỏ đăng khi ticket đã đóng hoặc người xử lý đã trả lời trước khi job xong; kết quả đến muộn | BA, Dev Goni/BE/FE và Tester | Trước bật Goni cho khách | **CHẶN KỲ VỌNG** (nhánh Goni đến muộn) + **CHẶN THỰC THI** (worker) | AC-14, TC-32, TC-33 |
| Q-12 (§15.12, NR:550) | Quyền người thao tác và người được giao: khách có quyền xem đều sửa đánh giá chung; mọi H có handle sửa mọi ticket kể cả đã đóng; giao người chỉ kiểm UID thuộc H, chưa bắt buộc có handle; audience realtime suy từ dữ liệu, không hỏi lại handle. Hành vi giao người không quyền + thu hồi quyền sau khi tham gia | BA và Dev BE | Trước nghiệm thu phân quyền | **CHẶN KỲ VỌNG** (giao người không quyền; thu hồi quyền → còn nhận realtime không) | TC-03, TC-17, TC-19, TC-38 (security) |
| Q-13 (§15.13, NR:551) | Phần Hội thoại và thông báo: công tắc "Chỉ nhân viên được phân công xem hội thoại" không có; thông báo SUPPORT có định tuyến web, chưa có tab riêng; admin khách không tự nhận thông báo HRM (L10, L15) | BA và Dev FE | Trước nghiệm thu hồi quy menu / thông báo | **KHÔNG CHẶN** (ghi nhận theo code) | TC-39, R2, R5 |

### QA phát hiện thêm

| Q | Nội dung | Người chốt đề xuất | Loại chặn | Đề xuất QA |
|---|---|---|---|---|
| **Q-14** | **Môi trường Test có sẵn scheduler workflow (`support:process-tickets` mỗi giờ), worker `goni-agent`, `GONI_AGENT_ENABLED` + Goni tham gia dự án công ty nhà, dịch vụ realtime (Reverb) chưa?** NR:66 yêu cầu, NR:539 nói báo cáo chưa kiểm | DevOps + Dev BE | **CHẶN THỰC THI** AC-13, AC-14, AC-16, TC-30…TC-33, TC-37, TC-38 | DevOps xác nhận từng thành phần (bật / tắt, log). Nếu thiếu: DevOps cho chạy tay `support:process-tickets` + xem log để QA chạy được phần lịch; Goni chạy ở môi trường được kiểm soát |
| **Q-15** | **Đồng hồ thử (time travel) có không?** Cách đặt "bây giờ" để kiểm hạn SLA, `reopen_until`, tự đóng 3 ngày, nhắc 2 ngày, `editDays`. NR:68 chỉ nói "dùng đồng hồ kiểm thử hoặc dữ liệu dựng sẵn" mà không nêu cơ chế | Dev BE + DevOps | **CHẶN THỰC THI** TC-14, TC-24…TC-31, AC-12, AC-13 | Dev nêu cơ chế (clock mock ở môi trường, hay sửa trực tiếp `step_changed_at` / `due_at` / `reopen_until` trong DB). Không đợi thật nhiều ngày. Không dựa múi giờ máy Tester (NR:167) |
| **Q-16** | **Cấp quyền `support_ticket.create / handle / settings` thế nào và dựng A/B/H, tài khoản theo mục 4.6?** Test có sẵn công ty khách A/B (chỉ biết công ty nhà id 38)? Cách đặt `plan_type` của công ty khách, nhân viên đã đồng bộ UID chưa, cách làm mới quyền phiên | DevOps + Dev BE | **CHẶN THỰC THI** toàn bộ (cô lập, quyền) | Dev / DevOps cấp dữ liệu hoặc cho QA script / quy trình; QA ghi rõ vai nào thuộc công ty nào, quyền nào |
| **Q-17** | **Có chạy trên MySQL thật không** (báo cáo BE ghi chưa kiểm MySQL, NR:539)? Cách dựng hai phiên song song cho tranh chấp nhận ticket (TC-17) và cấp mã ticket song song (BR-03: bộ đếm có khoá, cột unique) | Dev BE + DevOps | **CHẶN THỰC THI** TC-17, BR-03, `data-integrity` | Dev nêu cách tạo tải song song (hai phiên API hoặc script nhỏ); kết quả tranh chấp ghi riêng theo TC-17 |
| **Q-18** | **errorCode chính xác khi thiếu quyền**: NR:453 ghi "403 / 21000 thông thường". Với người H không quyền, người H chỉ `.settings` gọi API agent, admin khách gọi agent / settings: 403 nào, `errorCode` nào? Công ty nhà gọi API tạo khách: 403 hay 43009? (I1, I2, I5) | Dev BE | **MỘT PHẦN** (assert HTTP 403, errorCode chờ) | Assert theo HTTP status; ghi errorCode quan sát vào kết quả khám phá cho tới khi Dev chốt |
| **Q-19** | **Thông báo SUPPORT nằm tab "Tất cả"** (NR:481): G022 mô tả 4 tab (Cửa hàng / Công việc / Hội thoại / Hệ thống) và không có tab "Tất cả" trong đoạn QA đọc. Badge tab, "Đọc tất cả", thông báo đẩy G027 (web + mobile) có áp cho SUPPORT không? | BA + Dev FE | **MỘT PHẦN** | Test theo code (tab Tất cả, mở đúng route). Ghi nhận phần đẩy G027 chưa có kỳ vọng. NR:44 nói mobile ngoài phạm vi |
| **Q-20** | **Test là môi trường dùng chung?** Được đổi cấu hình SLA / gói / giờ làm việc (ảnh hưởng người khác), tạo ticket rác, chạy lại `support:install`, reset dữ liệu sau khi test? Dùng công ty nhà id 38 thật hay công ty thử? | DevOps + Dev BE | **CHẶN THỰC THI** (Thiết lập, TC-01, TC-34…TC-36; §15.5 nói "trước khi cho phép đổi SLA trên môi trường dùng chung") | DevOps cho quy tắc + cách khôi phục; QA ghi cấu hình ban đầu trước khi sửa |
| **Q-21** | **Phạm vi ngôn ngữ và a11y / responsive:** có kiểm bộ messages EN (NR:320 nói cùng tập khoá) không? NR không nêu a11y và responsive (mobile ngoài phạm vi) | BA | **KHÔNG CHẶN** | QA tạm kiểm VN là chính, EN smoke (khoá có đủ); a11y theo mức high-risk (focus, nhãn, Esc hộp xác nhận, rich editor) |
| **Q-22** | **Hiệu năng / giới hạn lô:** không có chỉ tiêu (NR:168). Giới hạn 200 ứng viên / lượt scheduler, 200 tin / lần, KPI 500 ticket, `perPage` 100: hành vi khi vượt (ticket thứ 201 xử lý ở lượt sau?) | Dev BE | **KHÔNG CHẶN** | perf-smoke với ngưỡng tạm; assert "hội tụ sau N lượt", không assert thời gian |
| **Q-23** | **BR-09: không có chốt cấm PATCH / ghi chú / nối task khi ticket đã đóng; đổi loại không kiểm ô bắt buộc loại mới** (ví dụ đổi từ Báo lỗi sang loại khác rồi ngược lại, ô bắt buộc mất). Có phải mong muốn? | BA + Dev BE | **MỘT PHẦN** (kỳ vọng theo code) | Ghi nhận theo code; hỏi BA có coi là lỗ hổng nghiệp vụ không (liên hệ Q-12) |
| **Q-24** | **BR-12: web sinh `clientId` mới mỗi lần gọi hàm gửi**, nên bấm gửi lại sau lỗi mạng có thể tạo tin trùng; tạo ticket lặp (double submit) chưa có chống trùng nào được nêu. Có chấp nhận? | BA + Dev FE | **MỘT PHẦN** (API chống trùng theo `clientId` rõ; UI web theo code) | Tách hai lớp: API (cùng `clientId` không trùng) và web (double-click / thử lại: ghi nhận hành vi) |
| **Q-25** | **BR-06: khi API bỏ hẳn ưu tiên, mặc định của loại được chấp nhận dù `customerSelectable=false`; tạo thay khách không bị giới hạn ưu tiên như khách, nhưng web hẹp hơn API.** Đây có phải ý định hay lỗ hổng cho khách đạt ưu tiên cao qua API? | BA + Dev BE | **MỘT PHẦN** (security: khách chọn `urgent` trái quyền bị 422 theo TC-08) | Test cả hai nhánh (có priority trái quyền → 422; bỏ priority → mặc định loại). Ghi nhận theo code |
| **Q-26** | **NR §13 không nêu endpoint chat API chung** (đường "gửi qua chat API chung bị 422", BR-16, NR:223), **đường xác thực kênh socket `workflow.user.{uid}`** (NR:476 chỉ nêu tên kênh và phương thức private) và **mã trả (HTTP / errorCode) của các ô chặn quyền ở chat API chung và chat task** (NR:512 TC-22 chỉ nói "chat task không xem được"). Hiện QA phải lấy request thật từ DevTools. Nguồn: planner S1 | Dev BE + Dev FE | **MỘT PHẦN** (chỉ chặn assert errorCode; không chặn kỳ vọng HTTP: gửi qua chat chung bị 422, người ngoài phạm vi không đọc được) | Lấy URL / header / mã trả từ DevTools khi chạy, ghi vào kết quả khám phá; assert theo HTTP status; Dev cung cấp danh sách endpoint chat chung + chat task + đường auth kênh `private-workflow.user.{uid}` và errorCode tương ứng (liên hệ Q-18, R3, R7) |
| **Q-27** | **BR-24 tính 6 chỉ số (5 số đếm + KPI trung bình phản hồi) nhưng UI §5.2 chỉ nêu 4** (**Đang mở**, **Cần anh/chị phản hồi**, **Đã xử lý tháng này**, **Phản hồi đầu tiên**; NR:90, NR:274). Chỉ số "ưu tiên cao" (`high/urgent`) và "chờ đánh giá" (`resolved/closed`, chưa chấm, đánh giá bật) có hiển thị trên UI khách không? "Ưu tiên cao" đếm trên **toàn bộ ticket có quyền xem** hay **chỉ ticket đang mở**? BR-24 không nói rõ. Nguồn: planner S2 | BA + Dev FE | **MỘT PHẦN** (chặn oracle hai chỉ số này; 4 chỉ số hiển thị viết được theo BR-24 / TC-09) | Test 4 chỉ số có trên UI theo BR-24; hai chỉ số còn lại chỉ kiểm qua `meta.counts` của API (NR:373) và ghi quan sát (đếm cả ticket đã đóng hay không), không đóng PASS / FAIL cho tới khi BA chốt |
| **Q-28** | **BR-04: giới hạn mô tả / tin trả lời 10.000 ký tự đếm theo HTML thô hay theo chữ hiển thị?** Nội dung dùng rich editor (HTML đã lọc, NR:94, 165) nên thẻ HTML (`<p>`, `<strong>`, danh sách) làm số ký tự lệch với chữ người dùng thấy; không rõ đếm trước hay sau khi lọc HTML (BR-04 NR:211, BR-05, §13.2 NR:395) | Dev BE | **MỘT PHẦN** (chặn biên 10.000 / 10.001 của mô tả và tin; các giới hạn khác không ảnh hưởng) | Dựng biên bằng nội dung chữ thuần (không thẻ) cho cả hai cách đếm; ghi quan sát với nội dung có định dạng ở ngay biên; chưa đóng PASS / FAIL phần có thẻ HTML cho tới khi Dev chốt cách đếm (liên hệ TC-06, TC-10) |
| **Q-29** | **Các giá trị ngoài biên mà NR không nêu kỳ vọng** (ví dụ `perPage` 0 và 101 khi NR chỉ nêu 1–100 và mặc định 20 / 30, NR:392, 421; `q` 101 ký tự khi NR nêu tối đa 100, NR:392; `page` lớn hơn `lastPage` khi NR chỉ nêu `meta.lastPage`, NR:383; tệp **2.000.000 byte** so với **2.097.152 byte** (2 MiB) khi chuỗi UI ghi "2 MB", NR:96, 330): QA chỉ ghi quan sát (mã trả, thông báo, có cắt / chặn / bỏ qua), **không đóng PASS / FAIL** cho các giá trị này. **Phạm vi Q-29 chỉ là giá trị ngoài biên**; chuỗi UI / nhãn / định dạng hiển thị mà NR không nêu thuộc Q-37, không gộp vào đây. BA xác nhận cách xử lý (chặn, cắt, hoặc chấp nhận) và cách diễn đạt MB / MiB. Nguồn: planner S2 | BA (owner) | **KHÔNG CHẶN** | Ghi quan sát vào kết quả khám phá (cột "Quan sát", không phải pass / fail) cho tới khi BA trả lời; không mở defect cho các giá trị này; liên hệ Q-07 (MB / MiB) |
| **Q-30** | **Quản trị H có quyền agent / settings nhờ là admin hay vẫn cần grant `support_ticket.handle` / `.settings` tường minh?** §12 hàng "Quản trị H" ghi có quyền xử lý và thiết lập "theo kiểm tra admin" (NR:362), NR:56 nói quản trị công ty nhà "có quyền xử lý và thiết lập theo kiểm tra admin; không dùng luồng tạo ticket phía khách". Không rõ "kiểm tra admin" là vai trò admin tự thân hay phải có grant; không rõ admin H không grant gọi API agent / settings trả gì (I6). Nguồn: writer S1 | Dev BE + BA | **MỘT PHẦN** (chặn kỳ vọng dòng "Quản trị H" của bảng quyết định S1; các dòng vai trò khác không ảnh hưởng) | Dựng một tài khoản quản trị H **không có grant `support_ticket.*`** (Q-16) và một tài khoản quản trị H có grant; gọi API agent / settings + mở route web; ghi quan sát (HTTP status, truy cập được hay không); dòng "Quản trị H" trong bảng quyết định ghi `Chờ Q-30` cho tới khi Dev / BA chốt, không đóng PASS / FAIL (liên hệ Q-12, Q-18) |
| **Q-31** | **Cạnh chuyển bước của Gopany ra khỏi `resolved`:** NR không nêu Gopany được chuyển ticket từ `resolved` về bước nào (`in_progress`, `escalated`, `waiting_customer`?) ngoài việc khách trả lời / mở lại (BR-11, BR-14, NR:218, 221). Bảng §9.2 chỉ nêu tác nhân **vào** bước (`in_progress` / `escalated` / `waiting_customer`: Gopany), không nêu cạnh **ra khỏi** `resolved` (NR:234-240, I7); `options.allowed` chỉ kiểm tác nhân bước đích, không bảo đảm Workflow cho chuyển (§15.9, NR:547). Nguồn: slice S4 | BA + Dev BE | **MỘT PHẦN** (chặn bảng state-transition của cạnh `resolved → in_progress / escalated / waiting_customer` do Gopany) | Viết state-transition cho các cạnh có trong NR (khách trả lời / mở lại, tự đóng, đóng); các cạnh Gopany ra khỏi `resolved` ghi quan sát (PATCH `step` → HTTP / errorCode 42201 / 42202 / 43003 hay thành công), không đóng PASS / FAIL cho tới khi chốt (liên hệ Q-09, Q-32) |
| **Q-32** | **Gopany gửi tin khi ticket ở `resolved`: được không, có đổi bước không?** BR-10 cho người xử lý gửi tin "khi ticket chưa kết thúc" (NR:217); BR-07 nói `closed` / `canceled` là bước kết thúc, `resolved` "vẫn cho một số thao tác" nhưng bị loại khỏi hàng chờ đang mở (NR:214); 43002 chỉ nêu "đã đóng / huỷ" (NR:457). `resolved` có tính là "chưa kết thúc" không; nếu gửi được thì ticket giữ `resolved` hay về `in_progress`, hạn mở lại (`reopen_until`) có đổi không (I7). Nguồn: slice S4 | BA + Dev BE | **MỘT PHẦN** (chặn kỳ vọng case "Gopany gửi tin ở `resolved`"; các trạng thái khác viết được theo BR-10) | Theo BR-07 / BR-10 đọc sát: `resolved` không phải bước kết thúc, nên kỳ vọng tạm "gửi được" và ghi quan sát bước sau khi gửi, `reopen_until`, `first_responded_at`; gắn `Chờ Q-32` ở phần bước sau gửi (liên hệ L8, Q-02, Q-31) |
| **Q-33** | **Gopany có nút Huỷ trên web hay chỉ Huỷ qua PATCH `step=canceled`?** BR-13 nói người xử lý "mặc định được Huỷ" (NR:220) và bước `canceled` vào bởi "Khách hoặc Gopany" (NR:240), nhưng §5.4 chỉ nêu hai nút nhanh **Chuyển đội kỹ thuật** và **Đã xử lý** theo lựa chọn bước được backend cho phép (NR:114, I8). Huỷ có nằm trong ô đổi bước ở cột phải không; có hộp xác nhận không; chuỗi UI nào. Nguồn: slice S4 | BA + Dev FE | **MỘT PHẦN** (API: PATCH `step=canceled` viết được theo BR-13; UI: chặn kỳ vọng sự hiện diện và câu chữ của nút Huỷ) | Test API PATCH `step=canceled` theo BR-13; trên web mở ô đổi bước phía agent, ghi quan sát có / không lựa chọn Huỷ (theo `options.steps` backend trả), không đóng PASS / FAIL phần nút Huỷ riêng; không bịa chuỗi UI (liên hệ TC-19, Q-08) |
| **Q-34** | **Tab "Chưa nhận" gồm những ticket nào?** NR:108 nêu tab **Chưa nhận** và "Hàng chưa có người có nút **Nhận**"; BR-08 / §13.3 mô tả `unassigned` (NR:215, 421) nhưng không nói rõ tab gồm chỉ ticket `new` chưa giao hay mọi ticket đang mở chưa có phụ trách, kể cả `in_progress` sau khi PATCH `assigneeId=null` (bỏ giao, BR-09 NR:216). Ảnh hưởng `tabCounts.unassigned` (NR:383, BR-23 NR:273) và badge menu Gopany "số ticket chưa nhận" (NR:81). Nguồn: slice S4 | Dev BE | **MỘT PHẦN** (chặn oracle `tabCounts.unassigned` và badge sau khi bỏ giao ticket đã `in_progress`; ticket `new` chưa giao viết được) | Dựng hai nhóm: `new` chưa giao và `in_progress` đã bỏ giao (`assigneeId=null`); đọc `tabCounts` + tab + badge; ghi quan sát; assert chắc chắn chỉ với `new` chưa giao (liên hệ TC-16, TC-17) |
| **Q-35** | **PATCH `step=new` từ bước khác bị từ chối với mã nào?** §9.2 ghi tác nhân vào bước `new` là "Hệ thống đặt lúc tạo" (NR:234), nên Gopany chuyển về `new` theo suy luận phải bị từ chối, nhưng NR không nêu mã trả (43003 "tác nhân không được chuyển vào bước", NR:458, hay 42201 / 42202 của Workflow, NR:465). Nguồn: slice S4 | Dev BE | **KHÔNG CHẶN** (QA ghi quan sát) | Gọi PATCH `step=new` từ `in_progress` / `waiting_customer` / `resolved`; ghi HTTP + errorCode quan sát; assert chắc chắn chỉ "không đổi bước, không ghi dở" (BR-10 / AC-08), không assert errorCode cho tới khi Dev chốt (liên hệ Q-18, Q-31) |
| **Q-36** | **Tranh chấp `claim` × trả lời tự nhận cùng lúc (QA mở rộng):** BR-08 (nhận: người đầu thành phụ trách, người sau 43007, NR:215) và BR-10 (gửi tin khi chưa có phụ trách thì tự nhận, NR:217) cùng gán phụ trách. Hai người H cùng lúc, một người bấm Nhận, một người gửi tin trả lời trên ticket chưa giao: ai thắng, người thua nhận 43007 hay tin vẫn lưu, `first_responded_at` ghi cho ai, ticket về `in_progress` một lần hay hai. TC-17 chỉ kiểm claim × claim (NR:507). Nguồn: slice S4 | Dev BE | **KHÔNG CHẶN** (QA mở rộng; phụ thuộc Q-17 để dựng song song) | Exploratory khi có Q-17: hai phiên H1 / H2 song song, kiểu claim × reply; ghi quan sát (người phụ trách cuối, mã trả, số tin, `first_responded_at`, số sự kiện gán); không đóng PASS / FAIL, chỉ mở defect nếu dữ liệu không nhất quán (hai phụ trách, tin mất, sự kiện gán trùng) |
| **Q-37** | **Chuỗi UI và định dạng hiển thị mà NR §11 không nêu:** (a) thông báo khi **tiêu đề rỗng** ở form tạo (form web có kiểm rỗng nhưng §11 không có khoá cho câu này, NR:94, 324-346); (b) thông báo khi **tệp bị loại do vượt giới hạn** (§11 chỉ có `new.fileLimits` là dòng hướng dẫn, không có câu báo lỗi lúc loại, NR:96, 330); (c) **trạng thái rỗng khi có bộ lọc / tìm kiếm** (§11 chỉ có `customer.emptyTitle` cho "rỗng, không có bộ lọc", NR:324); (d) nhãn **"Chưa có"** của KPI "Phản hồi đầu tiên" khi không có mẫu, chỉ xuất hiện ở TC-09 (NR:499); (e) **định dạng hiển thị** KPI / chỉ số trên danh sách khách (đơn vị phút / giờ, làm tròn, dấu phân cách, số 0). Nguồn: slice S2 | Dev FE + BA | **KHÔNG CHẶN** | QA **chép nhãn / định dạng thực tế** từ UI khi chạy vào kết quả khám phá (cột "Quan sát"), **không đóng PASS / FAIL** cho các chuỗi và định dạng này cho tới khi có chuỗi chuẩn từ BA / Dev FE; không bịa chuỗi vào case kỳ vọng (liên hệ Q-27, Q-29 chỉ giá trị ngoài biên, TC-09, TC-06, TC-07) |

### Tổng

**37 câu.** CHẶN THỰC THI (môi trường / dữ liệu): Q-01, Q-14, Q-15, Q-16, Q-17, Q-20 (+ Q-04, Q-11 một phần). CHẶN KỲ VỌNG: Q-05, Q-09, Q-11, Q-12 (nhánh nêu). MỘT PHẦN: Q-02, Q-03, Q-04, Q-06, Q-07, Q-08, Q-10, Q-18, Q-19, Q-23, Q-24, Q-25, Q-26, Q-27, Q-28, Q-30, Q-31, Q-32, Q-33, Q-34. KHÔNG CHẶN: Q-13, Q-21, Q-22, Q-29, Q-35, Q-36, Q-37.

**Chốt khi lập kế hoạch (shift-left):** không có Q chặn toàn cục về kỳ vọng nghiệp vụ (khác CR-LICH-SU-NHOM với Q-01/Q-02): kỳ vọng theo code đủ để viết hầu hết case. Vì vậy **không đánh `Chờ Q-nn` hàng loạt**; chỉ đánh ở case chạm nhánh CHẶN KỲ VỌNG (Q-05, Q-09, Q-11, Q-12) và ở phần "mong muốn" của L1–L16. Nhóm CHẶN THỰC THI là rủi ro lịch, ghi vào plan (lập lịch chờ DevOps), không phải lý do bỏ case.

## 8. Viết được ngay (không chờ BA)

- Quyền, cô lập, 404 / 403, menu / route (BR-01, BR-02, BR-05, BR-16; AC-03, AC-04, AC-11; TC-02…TC-04, TC-22) — viết theo ma trận §12 (dòng "Quản trị H" chờ Q-30).
- Vòng đời khách: tạo, trả lời, đóng, mở lại, đánh giá (BR-04…BR-15) với kỳ vọng theo code + `Chờ Q-02/Q-03` ở phần mong muốn.
- Nhận / giao / trả lời / chuyển bước phía Gopany (BR-08, BR-10, BR-11; AC-05…AC-08; TC-17…TC-20), trừ nhánh Q-12 và các cạnh / nút nêu ở Q-31, Q-32, Q-33, Q-35.
- SLA (BR-18…BR-22; AC-12; TC-24…TC-29): số học đã kiểm (§3.3); chạy cần Q-15.
- Thiết lập: biên và lỗi (BR-31, BR-32, BR-34; TC-34…TC-36), trừ nhánh Q-05, Q-09.
- Regression R1…R9.
- **Không viết (chờ):** kỳ vọng "ticket đang tồn tại khi đổi cấu hình" (Q-05), API thêm bước mới (Q-09), Goni đến muộn (Q-11), giao người không quyền / thu hồi quyền (Q-12).

## 9. Khuyến nghị cho qa-test-planner (từng slice)

Slice do qa-initiative-builder chia; dưới đây theo vùng rủi ro, planner áp vào slice tương ứng.

1. **Quyền / cô lập / menu (security + multi-tenant):** bảng quyết định vai (8) × thao tác × ticket A / B; luôn kiểm đủ bề mặt: list, counts, detail, messages, close, reopen, rating, read, notes, chat API chung, realtime (frame socket), thông báo. Dữ liệu: ít nhất A1, A2, A3, admin A, người B, H1, H2, người H chỉ settings, người H không quyền, admin H có và không có grant (Q-30). Assert 404 vs 403 theo Q-18.
2. **Vòng đời khách (system):** state-transition 7 bước × hành động khách (trả lời, đóng, mở lại, đánh giá) × còn / hết hạn. Biên `reopen_until` đúng giờ cần đồng hồ thử (Q-15). Tách AC-09 gộp thành case theo trạng thái.
3. **Hàng chờ / xử lý Gopany:** 5 tab, count trước tab sau lọc, sort SLA, tab mặc định web ≠ API, `status` mở ticket đã đóng; race nhận ticket hai phiên (Q-17); rollback khi Workflow chặn (AC-08: 42201 / 42202). State-transition phía Gopany: các cạnh ra khỏi `resolved`, nút Huỷ, `step=new`, tab "Chưa nhận" sau bỏ giao ghi quan sát theo Q-31…Q-35; claim × reply theo Q-36.
4. **SLA:** dựng bảng oracle từ §3.3 + biên (đúng 17:30, đúng 08:00, T7 / CN, ngày lễ H / A / extraHolidays, gói 24/7, hệ số làm tròn lên tối thiểu 1 phút, dừng khi đã quá hạn, đổi ưu tiên sau khi đã dùng phần thời gian). **Đồng hồ thử là điều kiện tiên quyết (Q-15):** nếu chưa có, lập kế hoạch dùng dữ liệu dựng sẵn + so oracle ở lớp API; không chờ thời gian thật. Mốc theo Asia/Saigon; không dùng giờ máy Tester.
5. **Thiết lập:** biên BR-31/32/34; 3 hộp lưu riêng vs lưu toàn trang (không hoàn tác khi Hủy); đổi cấu hình trên ticket đang chạy (chờ Q-05). **Môi trường dùng chung (Q-20):** ghi cấu hình ban đầu, khôi phục sau mỗi case Thiết lập.
6. **Scheduler / Goni / realtime / thông báo (cross-service-e2e, flaky):** phụ thuộc Q-14. Scheduler: chạy tay `support:process-tickets` (nếu DevOps cho phép), chạy lại để kiểm không nhắc lặp, `0` tắt. Goni: kiểm cả nhánh khả dụng / tắt / lỗi / không trả lời; không dựng nội dung giả. Realtime: chấp nhận giới hạn §15.4; assert "hội tụ trong khoảng chờ" thay vì thời gian cố định (600 ms / 60 s là cấu hình client, NR:168). Thông báo: bảng người nhận theo BR-29 (admin khách không tự nhận).
7. **Regression R1…R9** là automation ứng viên (`qa-e2e-playwright` cho hai phiên khách / Gopany + redirect 307; `qa-api-test` cho quyền / rò rỉ / errorCode).
8. **Dữ liệu:** tên vai trò + dữ liệu thử, không thông tin liên hệ cá nhân (NR:67); mã ticket đầu có thể không phải `HT-1001` (BR-03); tệp đính kèm thử đủ ảnh > 2 MiB, tệp > 5 MiB, tổng > 15 MiB, 11 tệp.
9. **Exit criteria** (config inline): AC coverage 100, pass rate blocking 100, open critical defects 0. Với NR này thêm: 0 rò rỉ dữ liệu giữa công ty A/B; 0 rò rỉ ghi chú / task / `internalData` sang khách; mọi lệch L1…L16 được ghi nhận rõ trong báo cáo với trạng thái `Chờ Q-nn`; không dùng kết quả TC của tác giả hay báo cáo dev làm bằng chứng đạt.

## 10. Kết quả intake (output block)

```yaml
status: high-risk-confirmed   # Hồng (QA) xác nhận gate 2026-10-31; trước đó high-risk-pending-confirmation
featureId: "NR-SUPPORT-01"
lane: high-risk
flags: [security-test, multi-tenant-isolation, data-integrity, cross-service-e2e, regression-scope, flaky-risk]
hardGatesTriggered: [security-test, multi-tenant-isolation, data-integrity, cross-service-e2e]   # data-integrity + cross-service-e2e tạm (xác nhận theo Q-01/Q-14/Q-17)
testDepth: "Happy/Edge/Error đủ BR/AC + exploratory + a11y + automation regression, confirm scope với user; shift-left (case chạm Q chặn ghi Chờ Q-nn)"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Ticket hỗ trợ đa công ty: khách A/B và Gopany nhà, 8 vai trò, ticket A phải 404 với B, ghi chú / task không lộ khách (security + multi-tenant, hard gate); SLA giờ làm việc + bộ đếm mã + install idempotent (data-integrity); hrm-api ↔ FE ↔ HRM notification ↔ Reverb ↔ Goni ↔ scheduler (cross-service-e2e). 34 BR / 16 AC / 40 TC đủ AC-source nhưng AC gộp, 8 BR không có AC riêng."
nextAction:
  - "Gate high-risk đã được Hồng (QA) xác nhận 2026-10-31, chọn shift-left: Phase 2-3 theo 8 slice trong wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md; đợt này làm S1, S2, S4 (đang chạy)"
  - "Ưu tiên môi trường: Q-14 (scheduler / worker Goni / Reverb), Q-15 (đồng hồ thử), Q-16 (cấp quyền + dựng A/B/H), Q-17 (MySQL + song song), Q-20 (Test dùng chung)"
  - "Ưu tiên BA/Dev: Q-05 (cấu hình trên ticket đang tồn tại), Q-12 (giao người không quyền / thu hồi quyền), Q-11 (Goni đến muộn), Q-09 (API thêm bước), Q-01 (phiên bản đang chạy)"
  - "Case ghi kỳ vọng theo code cho L1-L16; chỉ Chờ Q-nn ở nhánh chặn kỳ vọng (Q-05, Q-09, Q-11, Q-12)"
```

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-10-31 | QA (qa-intake-classifier) | Tạo intake mức PARENT cho NR-SUPPORT-01: xác nhận AC-source (24 FR, 34 BR, 16 AC, 40 TC, §12, §13, §11, §5, §15), đánh giá AC gộp / thiếu, cách dùng 40 TC của tác giả; baseline (tính năng mới); 16 lệch code vs plan / thiết kế (L1-L16) + 5 mâu thuẫn nội bộ + kiểm lại số học SLA; flag + lane high-risk (4 hard gate, 2 gate tạm); regression R1-R9; 25 câu hỏi (Q-01…Q-13 từ §15, Q-14…Q-25 QA thêm); khuyến nghị cho planner. |
| 2026-10-31 | QA (theo yêu cầu orchestrator) | Hồng (QA) xác nhận gate high-risk, chọn shift-left, chia 8 slice theo INIT-001, đợt này làm S1, S2, S4. Front matter: `status` → `high-risk-confirmed`, thêm `confirmedBy` / `confirmedAt`, `initiative` (link INIT-001), cập nhật `phase`. Cập nhật output block §10 (status + nextAction). Các mục khác giữ nguyên. |
| 2026-10-31 | QA (theo yêu cầu orchestrator, đề xuất của planner S1) | Thêm Q-26 (endpoint chat API chung, đường xác thực kênh socket `workflow.user.{uid}`, mã trả của ô chặn quyền chat chung / chat task; người chốt Dev BE/FE; MỘT PHẦN). Cập nhật tổng số câu 25 → 26. Các mục khác giữ nguyên. |
| 2026-10-31 | QA (theo yêu cầu orchestrator, đề xuất của planner S2) | Thêm Q-27 (chỉ số BR-24 so với 4 chỉ số UI §5.2; "ưu tiên cao" đếm toàn bộ hay ticket đang mở; BA + Dev FE; MỘT PHẦN), Q-28 (giới hạn 10.000 ký tự đếm HTML thô hay chữ hiển thị; Dev BE; MỘT PHẦN), Q-29 (giá trị ngoài biên NR không nêu: chỉ ghi quan sát, không đóng PASS / FAIL; BA; KHÔNG CHẶN). Cập nhật tổng số câu 26 → 29 (tiêu đề §7, dòng Tổng, danh sách MỘT PHẦN / KHÔNG CHẶN). Các mục khác giữ nguyên. |
| 2026-10-31 | QA (theo yêu cầu orchestrator, đề xuất của writer S1) | Thêm Q-30 (quản trị H có quyền agent / settings nhờ vai trò admin hay cần grant `support_ticket.handle` / `.settings` tường minh; NR:56 so với NR:362; Dev BE + BA; MỘT PHẦN, chặn dòng "Quản trị H" của bảng quyết định S1). Thêm I6 ở §3.2, thêm tài khoản quản trị H không grant vào §5, ghi chú Q-30 ở §8 và §9. Cập nhật tổng số câu 29 → 30 (tiêu đề §7, dòng Tổng, danh sách MỘT PHẦN). |
| 2026-10-31 | QA (theo yêu cầu orchestrator, đề xuất của slice S4) | Thêm Q-31…Q-36: Q-31 (cạnh Gopany ra khỏi `resolved`; BA + Dev BE; MỘT PHẦN), Q-32 (Gopany gửi tin ở `resolved`; BA + Dev BE; MỘT PHẦN), Q-33 (nút Huỷ phía Gopany trên web hay chỉ PATCH; BA + Dev FE; MỘT PHẦN), Q-34 (tab "Chưa nhận" sau `assigneeId=null`; Dev BE; MỘT PHẦN), Q-35 (PATCH `step=new` mã trả; Dev BE; KHÔNG CHẶN), Q-36 (claim × reply tự nhận đồng thời; Dev BE; KHÔNG CHẶN). Thêm I7, I8 ở §3.2, ghi chú ở §8 và §9. Cập nhật tổng số câu 30 → 36 (tiêu đề §7, dòng Tổng, danh sách MỘT PHẦN / KHÔNG CHẶN). |
| 2026-10-31 | QA (theo yêu cầu orchestrator, đề xuất của slice S2) | Thêm Q-37 (chuỗi UI / nhãn / định dạng hiển thị NR §11 không nêu: thông báo tiêu đề rỗng, thông báo tệp bị loại, trạng thái rỗng khi có bộ lọc, nhãn "Chưa có" của KPI, định dạng KPI / chỉ số danh sách khách; QA chép thực tế, không đóng PASS / FAIL; Dev FE + BA; KHÔNG CHẶN). Làm rõ Q-29: phạm vi chỉ là giá trị ngoài biên (thêm `page` > `lastPage`), owner BA. Cập nhật tổng số câu 36 → 37 (tiêu đề §7, dòng Tổng, danh sách KHÔNG CHẶN). |
