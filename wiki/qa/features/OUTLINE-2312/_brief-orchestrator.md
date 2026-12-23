# Brief orchestrator — run 23/12/2026: Bot noti khách thay đổi gói (Mattermost)

Brief chung cho mọi sub-agent của run /qa-orchestrator này. Đọc hết trước khi làm.

**Run này nối tiếp OUTLINE-1712 / OUTLINE-2112.** Đọc thêm `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` và **áp nguyên**
§3 (quy tắc đọc tài liệu), §4 (quy ước test case), §5 (danh sách CẤM đọc / nạp), §6 (đầu ra theo phase), §8 (bài học + quyết định
đã chốt). §1 (project config) áp trừ dòng "Nền tảng" — xem §1 dưới. Bảng feature §2 và gate §7 của brief đó KHÔNG áp.

## 1. Bối cảnh

Hồng quét toàn collection Outline "Gopany Space Home" ngày 23/12/2026 và chọn chạy **1 tài liệu**:
"[NR] Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost" — 2. Product Management › 2.2. PRDs › CMS Document,
Status Approved, v1.4 (22/12), BA Đỗ Văn An. Chưa có test case nào trong repo.

- **Nền tảng:** tính năng phía hệ thống (backend + Job hằng ngày) gửi tin vào channel **Mattermost** Private "Thông báo - Khách thay đổi gói",
  cả 4 môi trường Dev / Staging / PreProduction / Production. Kiểm black-box: thao tác mua gói trên web Gopany (màn Bảng giá / thanh toán)
  → quan sát tin trong channel Mattermost; Job Hết hạn → quan sát tin lúc 08:00 (VN). Không có UI mới trên Gopany (mục 10 Messages).
- Không có FEAT spine, automation chưa cấu hình → chỉ design (Phase 1–3, 8–10).

## 2. Feature của run

Nguồn tải 23/12 vào `tailieu/outline-2026-12-23/` (dòng 1 = comment nguồn + updatedAt, dòng 2 trống, nội dung từ dòng 3).
Trích nguồn bằng `<Tiền tố>:<dòng file>`.

| Feature id | Mã case | Tiền tố | File nguồn | Ghi chú |
|---|---|---|---|---|
| NR-BOT-NOTI-DOI-GOI | BNDG | `BND:` | `[NR] Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost.md` | 678 dòng; FR-01…FR-12, BR-01…BR-15, AC-01…AC-39 (**không có AC-24** — bỏ ở v1.4, không tạo case / không gán lại số), NT-01…NT-06, Mẫu 1…20 |

**Tài liệu tham chiếu (chỉ đọc, KHÔNG viết case cho nó):** `tailieu/outline-2026-12-23/[NR] Bot noti - Thông báo khách hàng mới đăng ký tài khoản Gopany về Mattermost.md`
(tiền tố `BNDK:`) — BR-07 dẫn quy tắc che SĐT/email "giống NR Khách hàng mới đăng ký"; dùng để rà mâu thuẫn che thông tin và
tách channel (BR-10: không gửi vào channel khách đăng ký mới). Tài liệu này chưa có case, Hồng chưa chọn chạy.

Lưu ý đọc tài liệu:
- Change Log có phần gạch ngang (v1.3) = bản cũ, không viết case cho nó. Bảng Change Log chỉ để hiểu, căn cứ là thân tài liệu.
- Out of Scope (BND:55–66) → không viết case khẳng định hành vi mới; chỉ được viết case **âm** khi FR/AC nói rõ "không gửi tin"
  (FR-07, FR-09, FR-10, FR-11, AC-25…AC-28, AC-14…AC-17).
- Mẫu tin (BND:306–642) là ví dụ (giá, companyId, tên Company là ví dụ) — Expected so format / thứ tự dòng / nhãn / quy tắc, không so
  đúng số tiền ví dụ. Số tiền kỳ vọng phải tính từ dữ liệu test (giá màn Bảng giá tại môi trường) hoặc ghi "khớp số tiền thực trả của
  giao dịch (đối chiếu đơn)".

## 3. Rà chéo gợi ý (bổ sung §3 brief OUTLINE-1712)

- Gói / kỳ / ưu đãi lần đầu / thanh toán: `tailieu/Gopany-App (2)/Gopany-App/dac-ta/` — APP-002 Thanh toán lần đầu (bản local v1.6; Outline
  đã v1.8, Hồng chọn để sau), ADM-002 Kỳ thanh toán, ADM-009 Ưu đãi đăng ký lần đầu; case `wiki/qa/test-cases/ADM-002.md`, `ADM-003.md`,
  `ADM-004.md` (gói, kỳ, giá). Tìm mâu thuẫn: tên gói (Miễn phí / Cá nhân / Đội nhóm / Doanh nghiệp), danh sách kỳ, "1 tháng ưu đãi",
  "6 tháng + 1 tháng", giá tối thiểu ưu đãi 1.000đ (BND:678), mua thêm người dùng/dung lượng Doanh nghiệp, trừ tiền còn lại.
- Mã ưu đãi tặng gói khi đăng ký ↔ tài liệu AFF / ADM-009 (nếu có định nghĩa khác).
- Chỉ báo ảnh hưởng chéo (file:dòng), **không sửa case của feature khác**.

## 4. Điểm cần chú ý khi thiết kế (orchestrator ghi nhận, intake xác nhận)

- **Dựng dữ liệu:** nhiều AC cần trạng thái gói theo thời gian (hết hạn ngày hôm trước, gói nội bộ đặt, gói tặng từ mã ưu đãi, Company quá
  hạn trước ngày tính năng chạy, Job chạy lại, callback lặp, webhook lỗi). Phần lớn cần hook/seeder của Dev (chỉnh ngày hết hạn, chạy Job
  thủ công, giả callback, tắt webhook) → TP liệt kê rõ "cần Dev hỗ trợ"; thiếu → Blocked môi trường (không phải Chờ Q).
- **Thanh toán thật:** cổng thanh toán / QR 15 phút — TP chốt sandbox hay tiền thật ở môi trường nào; thiếu → Blocked.
- **Log server** (FR-12, NFR "log không ghi SĐT/email đầy đủ"): QA cần quyền đọc log; thiếu → Blocked.
- **Bảo mật / riêng tư:** che SĐT/email, channel Private (AC-36), webhook/token không nằm trong mã nguồn (NFR — chỉ kiểm được gián tiếp,
  đưa nhóm B hoặc ngoài phạm vi black-box).
- **Đa môi trường:** AC-35 4 môi trường → mỗi môi trường 1 lần trong Round (không nhân bản toàn bộ case).
- **Idempotent:** AC-30 callback lặp, AC-31 Job chạy lại, NFR "mỗi Company mỗi ngày hết hạn tối đa 1 tin".

## 5. Đầu ra

Như §6 brief OUTLINE-1712: `wiki/qa/intake/INTAKE-NR-BOT-NOTI-DOI-GOI.md`, `wiki/qa/test-plans/TP-NR-BOT-NOTI-DOI-GOI.md`,
`wiki/qa/test-cases/NR-BOT-NOTI-DOI-GOI.md` (part nếu lớn: `wiki/qa/test-cases/_parts-NR-BOT-NOTI-DOI-GOI/NR-BOT-NOTI-DOI-GOI-P<n>.md`),
`wiki/qa/reviews/REVIEW-NR-BOT-NOTI-DOI-GOI.md`. Ghi chú điều phối: `wiki/qa/features/OUTLINE-2312/_notes.md` (chỉ orchestrator ghi).
Script tạm: thư mục con riêng `/tmp/claude-1001/s/010774706121/scratchpad/<việc>_BNDG/`.

## 6. Quyết định của Hồng (run này)

### Sau Phase 1 (23/12/2026) — ĐÃ CHỐT

1. **Gate:** shift-left → Phase 2–3 ngay. Lane high-risk; hard gate **cross-service-e2e + security-test** (che SĐT/email, channel
   Private, log không PII). `data-integrity`, `multi-tenant-isolation` chỉ là flag. **Bỏ a11y** (không có UI mới, BND:290).
   Case phụ thuộc Q chặn cục bộ (Q-02, Q-04, Q-15, Q-19) → `Chờ Q-nn` + Note "KHÔNG tính phủ"; các Q này + Q-11, Q-18, Q-20 gửi BA.
2. **GA:** duyệt hết GA-01…GA-14 của INTAKE-NR-BOT-NOTI-DOI-GOI. Case dựa GA ghi `GA-nn` ở Trace. Q liên quan vẫn gửi BA.
   Lưu ý: GA-12 đã duyệt nhưng Q-15 vẫn ghi chặn trong intake — planner thống nhất (GA-12 đã duyệt → case AC-15 dùng GA-12, không Chờ;
   chỉ để Chờ nếu GA-12 không đủ để dựng Expected) và ghi rõ trong TP.
3. **Môi trường:** toàn bộ case chạy trên **Staging** (sandbox thanh toán). AC-35: mỗi môi trường (Dev, Staging, PreProduction,
   Production) **1 case** kiểm dòng "🌐 Môi trường" + đúng channel; Production chỉ quan sát khi có giao dịch thật / Dev hỗ trợ,
   thiếu → Blocked môi trường. Thiếu hook/công cụ E-01…E-14 → Blocked môi trường (không phải Chờ Q).
4. **Seed:** Company / tài khoản riêng cho BNDG, không dùng chung với seed ADM-003/004 (tránh lệch Bảng giá); kỳ ưu đãi dùng một
   lần → mỗi case kỳ ưu đãi dùng Company mới (TP đặt tên cụ thể).

### Sau review loop 0 (23/12/2026) — ĐÃ CHỐT

5. **Sửa hết, chưa commit:** M-1 theo phương án (a) — thêm Expected bước 2 của [BNDG_048] ghi gói hiển thị khi mở workspace, giữ ID, KHÔNG thêm case [144]; BR-14 vế "chưa về Miễn phí" vẫn ghi phủ một phần nếu (a) không đủ chứng minh. M-2: thêm khuôn [ĐỐI-CHỨNG-GD] vào quy ước chung + áp cho [064][065][067][068][070]–[073]. Sửa các minor m-1…m-10 theo REVIEW (m-1: giữ quy ước "KHÔNG tính phủ" ở Note nhóm B cho đồng bộ). Sau đó re-review rút gọn.
