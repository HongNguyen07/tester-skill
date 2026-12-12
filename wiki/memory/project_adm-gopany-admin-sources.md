---
name: ADM Gopany Admin nguồn spec + trạng thái design (ADM-002…ADM-005)
description: 4 đặc tả Gopany Admin web 12/12/2026 (thanhnt) đọc qua symlink ASCII wiki/qa/features/ADM/_src/; mã case KYTT / DGGD / CDGG / CHTV, tiền tố trích A002: / A003: / A004: / A005:; đợt 1 xong = ADM-002 (429 case, review 91) + ADM-003 (358 case, review 91), đợt 2 (ADM-004, ADM-005) chưa chạy; GA chưa duyệt; chưa commit, không FEAT
type: project
discipline: QA
created: 2026-12-12
lastVerified: 2026-12-12
---

Gopany Admin = công cụ quản trị nội bộ (web `admin.gopany.test`, Chrome desktop >= 1280 px). Run `/qa-orchestrator` 12/12/2026 cho 4 đặc tả ADM-002…ADM-005 của thanhnt; mỗi đặc tả = 1 feature, id giữ nguyên mã spec. **Không FEAT spine, không `.project-config.yml`** (config inline ở `wiki/qa/features/ADM/_brief-orchestrator.md`); automation chưa cấu hình → chỉ design.

**Nguồn:** `tailieu/Gopany-App/Gopany-App/` — `dac-ta/ADM/ADM - 00n - … - thanhnt - 12-12-2026.md`, `docs/00…08` (trích `DOCnn:`; `01` cách đọc đặc tả, `05` ma trận ràng buộc, `07` ma trận thông báo PU-01, `08` sổ câu hỏi CH-…), `Nguồn/*.md` (câu trả lời BA, phiếu hỏi dev, kiểm chứng bản dev), `prototype/` (HTML + 5 ảnh, chỉ ADM-002), `dac-ta/ADM/so-do/`. `Nguồn/… Reverse Gói dịch vụ - REPORT.html` (trích `RPT:`) = mô tả ADM-001 Gói dịch vụ (chưa có đặc tả) — chỉ ngữ cảnh. Bỏ `__MACOSX/`. Spec không đánh số AC → mã AC01… do QA gán ở INTAKE (ADM-002 AC01…AC53, ADM-003 AC01…AC39).

**Đường dẫn đọc được:** tên file trong `tailieu/Gopany-App` là Unicode NFD (zip macOS) → Read theo tên tiếng Việt báo không tồn tại. Dùng symlink ASCII `wiki/qa/features/ADM/_src/`: `A002.md`…`A005.md` (số dòng giống file gốc → trích `A00n:dòng`), `00-CHUAN-CHUNG.md`…`08-CAU-HOI-CHO-DUYET.md`, `nguon/*.md`, `prototype-ADM-002.html`, `anh/01…05-*.jpg`, `so-do-A00n/README.md`. Glob không liệt kê qua symlink, Read mở được (HB-051).

| Feature | Mã case | Tiền tố trích | Trạng thái 2026-12-12 |
|---|---|---|---|
| ADM-002 Kỳ thanh toán (v1.1, Chờ dev) | KYTT `[KYTT_nnn]` | `A002:` | design xong: 429 case (A 322 / B 107), review 86 → 91 pass, hard gate data-integrity + security-test |
| ADM-003 Điểm GOni của gói dịch vụ (v1.2, Chờ dev) | DGGD `[DGGD_nnn]` | `A003:` | design xong: 358 case (A 261 / B 97), review 89 → 91 pass, hard gate data-integrity + cross-service-e2e + multi-tenant-isolation |
| ADM-004 Cấp điểm GOni theo gói | CDGG | `A004:` | đợt 2, chưa chạy (hard gate đề xuất: cả 4) |
| ADM-005 Cấu hình điểm GOni theo tác vụ | CHTV | `A005:` | đợt 2, chưa chạy (hard gate đề xuất: data-integrity + security-test + cross-service-e2e) |

**Quyết định của Hồng (12/12/2026):** (1) gate high-risk → shift-left Phase 2–3; Q chặn rộng xử lý bằng GA (case tính phủ, điều kiện ở Note), `Chờ Q-nn` chỉ cho phần GA không suy ra được; Q gửi BA song song. (2) Chia đợt: đợt 1 = ADM-002 + ADM-003, đợt 2 = ADM-004 + ADM-005 (dừng báo Hồng giữa đợt). (3) Giữ hard gate theo đề xuất intake (bảng trên); phần chờ ADM-006 / ADM-001 chặn sign-off, không chặn design. (4) Duyệt GA-01…GA-13 (ADM-002) và GA-01…GA-15 (ADM-003); case dựa GA ghi `GA-nn` ở cột Trace. (5) Dùng đúng mã AC do intake gán.

**Trạng thái đợt 1** (design-only, chưa execute): ADM-002 — 53/53 AC, QT 18/18, NL 18/18, TB 9/9; 4 case A "KHÔNG tính phủ" toàn phần ([KYTT_030], [373], [498], [528]) + 13 case A một vế chưa tính phủ (GA-20 / GA-21); Q-01…Q-62 đang mở (trọng yếu Q-01…Q-09); GA-14…GA-29 **chưa duyệt**; thực thi `Blocked (Chờ build)` (Q-01). ADM-003 — 39/39 AC, Quy tắc 14/14; 1 case A `Chờ` toàn phần + 11 một phần + 14 chờ GA-16 / GA-17; Q-01…Q-58 đang mở; chặn thực thi Q-05 (cần ADM-004), Q-08 (fault-injection), seed 356 DN. quality-trend đã có 4 dòng reviewer (không append thêm). Hàng matrix: footnote ¹⁶ (ADM-002), ¹⁷ (ADM-003). **Chưa commit, chưa push.** Artifact: `wiki/qa/intake/INTAKE-ADM-00n.md`, `wiki/qa/test-plans/TP-ADM-00n.md` (Ready), `wiki/qa/test-cases/ADM-00n.md` (gộp từ `_parts-ADM-00n/`, ID-MAP.md), `wiki/qa/reviews/REVIEW-ADM-00n.md`.

**Why:** spec thuần nghiệp vụ (mục 8D / 9 = N/A → không contract API, không mã lỗi kỹ thuật CH-CHUNG-002, cột Error Code để trống); PC-SP-01: thao tác thành công KHÔNG hiện toast (bản dev còn toast → kỳ vọng đúng spec là không có); chỉ phần 🟢 / chữ thường là hiện hành, 🔴 gạch ngang = đã bỏ, ⏳ = chờ dev (viết theo đề xuất BA). Run lộ friction harness: HB-051 (NFD), HB-052 (GA ↔ Trace), HB-053 (writer thiếu Bash), HB-054 (GA 2 loại → báo "phủ có điều kiện").
**How to apply:** BA / Dev trả lời khác GA → rà nhóm case ở bảng GA trong file case, tính lại Thống kê + ma trận + hàng matrix. Hồng duyệt GA mới: GA "đổi kỳ vọng" duyệt từng cái (GA-21 ADM-002 riêng), GA "quy ước" duyệt lô. Mọi trích `[KYTT_n]` / `[DGGD_n]` ngoài file case dùng ID chính thức (ID theo dải part, khoảng trống là chủ ý). Rà chéo khi viết ADM-004 / ADM-005: `A002`, `A003`, `docs/05`, `tailieu/[GONI] US3…`, `US4…` + `GONI-US3.md` / `GONI-US4.md` (chỉ grep phần điểm GOni / hạn mức); ADM-004 / ADM-005 phụ thuộc [KYTT_586] (hạn điểm = ngày hết hạn kỳ, `A004:95`, `:111`) và số dư ADM-003 (Q-05). **Danh sách cấm đọc / nạp** (HB-034, brief §5): không nạp `qa-testcase-mobile`; không đọc `ZALO-OTP-2.md`, `G032.md`, `NR-SUPPORT-01-S2.md`, `_parts/EPIC-WS-US1-*.md`, `TP-G032.md`, `TP-EPIC-WS-US1.md`, `INTAKE-G032.md`, `wiki/qa/_backup/`, `tailieu/12-new-request-*`, `tailieu/luong-dong-bo-gopany.html`; case bảo mật mô tả bằng lời, không viết payload nguyên dạng.
