# Brief orchestrator — run 24/12/2026: APP-004 Ghi nhận link giới thiệu (AFF)

Brief chung cho mọi sub-agent của run /qa-orchestrator này. Đọc hết trước khi làm.

**Run này nối tiếp OUTLINE-1712 / 2112 / 2312.** Đọc thêm `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` và **áp nguyên**
§3 (quy tắc đọc tài liệu), §4 (quy ước test case), §5 (danh sách CẤM đọc / nạp), §6 (đầu ra theo phase), §8 (bài học + quyết định
đã chốt). Vì APP-004 thuộc kho đặc tả Gopany-App, áp thêm §3 "Quy tắc đọc đặc tả" của `wiki/qa/features/ADM/_brief-orchestrator.md`
(🔴/🟢/⏳, mục 8D/9 = N/A, không toast khi thành công). Bài học run OUTLINE-2312: HB-079…HB-081 trong `wiki/HARNESS_BACKLOG.md`
(case "không có …" cần đối chứng; tính năng cần chỉnh thời gian / hook Dev → bảng E-xx từ TP).

## 1. Bối cảnh

Hồng chọn chạy **APP-004 "Ghi nhận link giới thiệu"** — Outline "Gopany Space Home › 2. Product Management › 2.2. PRDs ›
AFF - Giới thiệu bạn bè › [APP-004] Ghi nhận link giới thiệu" (`/doc/app-004-ghi-nhan-link-gioi-thieu-UMJ6SZph0g`),
**v1.2 (22/12/2026), Status "Chờ dev"**, BA thanhnt, Priority P1. Chưa có test case. Bản Outline sinh từ kho đặc tả Gopany-App
(`dac-ta/APP/APP - 004 - … - 22-12-2026.md`) — bản đó KHÔNG có ở local (`tailieu/Gopany-App (2)` chỉ tới 12/12) → **bản Outline tải
24/12 là bản duy nhất**.

- **Nền tảng:** Gopany web app (`app-dev.gopany.site`): trang đăng ký (mở từ link giới thiệu / mở thẳng), màn **Giới thiệu bạn bè**
  của người giới thiệu. Điều kiện dựng: chiến dịch giới thiệu + Thời gian ghi nhận link N (0–180 ngày) đặt ở Gopany Admin
  (`admin.gopany.test`) theo ADM-010 — **ADM-010 không thuộc phạm vi viết case run này** (chỉ dùng để dựng tiền điều kiện).
- Không có FEAT spine, automation chưa cấu hình → chỉ design (Phase 1–3, 8–10).

## 2. Feature của run

Nguồn tải 24/12 vào `tailieu/outline-2026-12-24/` (dòng 1 = comment nguồn + updatedAt, dòng 2 trống, nội dung từ dòng 3).

| Feature id | Mã case | Tiền tố | File nguồn | Ghi chú |
|---|---|---|---|---|
| APP-004 | GNLK | `P004:` | `[APP-004] Ghi nhận link giới thiệu.md` | 610 dòng; Quy tắc 01…18, Ngoại lệ (mục 5), Luồng chính/phụ (mục 3–4), Trạng thái lượt bấm (mục 7), 10A–10I UI, AC mục 11 (không đánh số → intake gán mã), 14 ảnh `anh/APP004-nn-dongNNN.png` (sơ đồ + màn DK-01…04, GT-01…05; tên file chứa số dòng chèn ảnh) |

**Tham chiếu chỉ đọc (KHÔNG viết case):**
- `tailieu/outline-2026-12-24/[ADM-010] Thời gian ghi nhận link.md` (`A010:`) — N 0–180, bắt buộc, cách đặt ở admin; dùng để dựng chiến dịch.
- `tailieu/outline-2026-12-24/[APP-002] Thanh toán lần đầu.md` (`P002:`, Outline **v1.8 Draft**) — giảm giá giới thiệu chỉ cho tài khoản
  đã gắn **có quyền lợi**; v1.8 thay "90 ngày cố định" bằng Thời gian ghi nhận link của chiến dịch. APP-002 đang /qa-flow riêng
  (`wiki/qa/features/APP-002/`, dừng ở S4b trên v1.6, Hồng chọn để sau) → **không sửa gì ở APP-002**, chỉ báo ảnh hưởng chéo.
- Tài liệu chung kho Gopany-App (bản 12/12, có thể cũ hơn APP-004): `wiki/qa/features/ADM/_src/01-CACH-DOC-DAC-TA.md`,
  `02-THUAT-NGU-VIET-TAT.md`, `05-MA-TRAN-RANG-BUOC.md`, `07-MA-TRAN-THONG-BAO.md` (`DOCnn:`). Câu trả lời CH-APP-035…060 và
  "Nguồn/2026-12-22 …" mà APP-004 dẫn **không có ở local** → không bịa nội dung; nếu cần thì thành Q.

Lưu ý đọc tài liệu:
- Changelog chỉ để hiểu; căn cứ là thân tài liệu (Quy tắc, Ngoại lệ, AC, 10D…).
- ⏳ CH-APP-044/045/046 (dev chưa trả lời: cách nhớ trên trình duyệt 180 ngày kể cả Safari, nhận biết máy tự động, tốc độ) →
  viết theo chữ đặc tả, phần phụ thuộc → Q / nhóm B, không chặn toàn cục.
- Mục 12 Ngoài phạm vi (hoa hồng, chống tự giới thiệu, nhập mã sau khi tạo tài khoản, báo cáo admin, link mở app di động…) → không viết case khẳng định.
- AC có ví dụ ngày giờ (01/12 10:00, N = 7…) — Expected tính từ seed/lịch của TP (cơ chế dựng thời gian), không chép cứng ngày ví dụ nếu môi trường không dựng được đúng ngày đó.

## 3. Rà chéo gợi ý (bổ sung §3 brief OUTLINE-1712)

- APP-002 (`tailieu/Gopany-App (2)/Gopany-App/dac-ta/APP/` bản v1.6 + bản Outline v1.8 `P002:`; `wiki/qa/features/APP-002/` intake/debate)
  — giảm giá giới thiệu, "90 ngày" vs N, điều kiện quyền lợi.
- ADM-009 Ưu đãi đăng ký lần đầu, ADM-010 (`A010:`), case `wiki/qa/test-cases/ADM-00*.md` nếu chạm chiến dịch giới thiệu.
- Case cũ về đăng ký / mã giới thiệu trên web: grep `mã giới thiệu`, `link giới thiệu`, `Giới thiệu bạn bè`, `referral` trong
  `wiki/qa/test-cases/` (trừ danh sách CẤM) — tìm logic cũ bị lật (vd: quay lại không qua link nay vẫn gắn; ô mã khoá).
- Chỉ báo ảnh hưởng chéo (file:dòng), **không sửa case của feature khác**.

## 4. Điểm cần chú ý khi thiết kế (orchestrator ghi nhận, intake xác nhận)

- **Thời gian:** hạn = thời điểm bấm + N × 24 giờ (N tới 180); biên phút (09:59 / 10:01), mốc là lúc xác thực xong. Cần cách dựng thời gian
  (Dev chỉnh thời điểm bấm / hạn lượt bấm, đặt N nhỏ, Job chuyển Hết hiệu lực) → bảng hỗ trợ Dev E-xx; thiếu → Blocked môi trường.
- **Trình duyệt:** nhớ lượt bấm theo trình duyệt (đóng/mở lại, tắt máy, ẩn danh, xoá dữ liệu trang, chặn lưu dữ liệu, Safari), qua bước
  Google / Apple / lấy mã xác thực; nhiều trình duyệt khác nhau để đếm Chờ đăng ký.
- **Máy tự động** (Quy tắc 17): preview link của Zalo/Facebook — cách nhận biết do dev chốt (⏳ CH-APP-044).
- **Đếm số liệu** Giới thiệu bạn bè: Lượt mở link, Chờ đăng ký, Đã đăng ký (Qua link · Quay lại sau · Nhập mã), hạn chiến dịch — Expected
  tính được từ seed; "Chờ đăng ký" là ước tính theo trình duyệt.
- **Quyền lợi** (Quy tắc 15) kiểm qua dấu hiệu quan sát được (giảm giá giới thiệu ở trang chọn gói APP-002) — APP-002 chưa build → phần
  đó có thể Blocked, ghi rõ.
- **Bảo mật / phạm vi dữ liệu** (AC "Phạm vi dữ liệu"): A không xem được số của B; không lộ PII người chưa đăng ký; gửi thẳng yêu cầu gắn
  cho tài khoản đã có bị từ chối + nhật ký (black-box: chỉ mô tả bằng lời, không payload).
- **Dữ liệu cũ / triển khai** (mục 16): chiến dịch CD-01 (30 ngày), CB-DD01 (90 ngày), tài khoản gắn trước bản sửa không có nguồn.

## 5. Đầu ra

Như §6 brief OUTLINE-1712: `wiki/qa/intake/INTAKE-APP-004.md`, `wiki/qa/test-plans/TP-APP-004.md`, `wiki/qa/test-cases/APP-004.md`
(part nếu lớn: `wiki/qa/test-cases/_parts-APP-004/APP-004-P<n>.md` + `ID-MAP.md`), `wiki/qa/reviews/REVIEW-APP-004.md`.
Ghi chú điều phối: `wiki/qa/features/OUTLINE-2412/_notes.md` (chỉ orchestrator ghi).
Script tạm: thư mục con riêng `/tmp/claude-1001/s/010774706121/scratchpad/<việc>_GNLK/`.

## 6. Quyết định của Hồng (run này)

### Sau Phase 1 (24/12/2026) — ĐÃ CHỐT

1. **Gate:** shift-left → Phase 2–3 ngay. Lane high-risk; hard gate **security-test + cross-service-e2e + data-integrity**;
   `multi-tenant-isolation` chỉ là flag. **Có a11y**, tối đa 4 case nhóm B (GA-13).
   Case phụ thuộc Q chặn cục bộ (Q-01, Q-03, Q-12, Q-16) → `Chờ Q-nn` + Note "KHÔNG tính phủ". Q Dev chưa trả lời (Q-08/09/10/15)
   → viết theo chữ đặc tả. Tất cả Q (gồm Q-18 chéo APP-002) gửi BA.
2. **GA:** duyệt hết GA-01…GA-14 của INTAKE-APP-004. Case dựa GA ghi `GA-nn` ở Trace. **GA-03 đã duyệt → case N = 0 / Chờ đăng ký
   dùng GA-03, không Chờ Q-02** (Q-02 vẫn gửi BA). Tương tự GA-07 (Nhập mã không áp N) — planner thống nhất với Q-12 và ghi rõ trong TP.
3. **Hook Dev:** viết luôn; TP liệt kê E-01…E-13 để Dev xác nhận song song; case ghi "Chặn thực thi: E-xx (thiếu → Blocked môi trường)".
4. **Seed riêng GNLK** (người giới thiệu, chiến dịch, trình duyệt có tên cụ thể), không dùng chung seed ADM-00x; Expected tính từ seed + lịch
   dựng thời gian của TP (GA-01).
5. **Sau review loop 0 (94.00 pass, 24/12):** sửa hết M-1, M-2, m-1…m-13, chưa commit. **S2 tách S2a/S2b** (1 tester, 2 khung liền nhau).
   **Q-25 giữ giả định** (chiến dịch đối tác đã tắt/hết hạn vẫn là chiến dịch áp), 8 case vẫn tính phủ, thêm nhãn `[giả định Q-25]` ở Expected; Q-25 gửi BA.
   **[GNLK_127] chuyển nhóm B** (ô ADM-010 ngoài phạm vi, trùng [005]).
6. **Sau review loop 1 (94.00 pass, 24/12):** N-1 → **tách S1, 1 tester**: chỉ phần bấm giữ lượt cần cho S2a (R-09/11/12/14, [137], [056]…) chạy sáng T trước S2a; case S1 còn lại rải sang T−1/T−2 hoặc chạy xen lúc chờ (Round dài thêm ~1–2 ngày).
   Sửa luôn N-2, N-3, N-4; **không review lại** — writer/planner tự kiểm bằng script rồi sang qa-wiki-logger.
7. **Chốt run (24/12):** 1 commit cả run (không push); **Outline chưa đăng** (chờ BA trả lời Q); **giữ lịch Round T−4 → T+1**, 1 tester, giờ Dev trực như TP §3.3.
