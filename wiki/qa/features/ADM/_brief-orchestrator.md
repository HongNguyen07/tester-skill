# Brief orchestrator — Gopany Admin ADM-002…ADM-005 (run 12/12/2026)

Brief chung cho mọi sub-agent của run /qa-orchestrator này. Đọc hết trước khi làm.

## 1. Project config (inline — repo không có `.project-config.yml`, không có FEAT spine)

| Khoá | Giá trị |
|---|---|
| wikiPath | `wiki` |
| discipline | qa (black-box) |
| Nền tảng | Gopany Admin web (`admin.gopany.test`, công cụ quản trị nội bộ). Riêng ADM-003 Luồng phụ 03 và phần cộng/hiển thị điểm ở ADM-004 có hiển thị phía app khách (trang chọn gói) |
| automation | chưa cấu hình → Phase 4/5 bỏ qua, chỉ design |
| FEAT §4.4 | không có FEAT → không tick |
| Ngôn ngữ đầu ra | tiếng Việt |

## 2. Feature của run

Mỗi đặc tả = 1 feature riêng, id giữ nguyên mã spec. Trích nguồn trong test case bằng tiền tố ở cột "Tiền tố".

| Feature id | Mã case | Tiền tố trích | Đặc tả (bản duy nhất) |
|---|---|---|---|
| ADM-002 | KYTT | `A002:` | `tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 002 - Kỳ thanh toán - thanhnt - 12-12-2026.md` |
| ADM-003 | DGGD | `A003:` | `tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 003 - Điểm GOni của gói dịch vụ - thanhnt - 12-12-2026.md` |
| ADM-004 | CDGG | `A004:` | `tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 004 - Cấp điểm GOni theo gói - thanhnt - 12-12-2026.md` |
| ADM-005 | CHTV | `A005:` | `tailieu/Gopany-App/Gopany-App/dac-ta/ADM/ADM - 005 - Cấu hình điểm GOni theo tác vụ - thanhnt - 12-12-2026.md` |

Tài liệu dùng chung (đọc phần liên quan, trích `DOCnn:`): `tailieu/Gopany-App/Gopany-App/docs/00…08` — đặc biệt `01-CACH-DOC-DAC-TA.md` (legend 🔴/🟢/⏳, mẫu màn danh sách mục 8), `02` thuật ngữ, `05` ma trận ràng buộc, `07` ma trận thông báo, `08` sổ câu hỏi (CH-…).
Căn cứ trả lời: `tailieu/Gopany-App/Gopany-App/Nguồn/*.md` (câu trả lời BA, phiếu hỏi dev, kiểm chứng bản dev đang chạy). `Nguồn/… Reverse Gói dịch vụ - REPORT.html` = mô tả ADM-001 Gói dịch vụ (chưa có đặc tả) — chỉ đọc để hiểu ngữ cảnh.
Prototype ADM-002: `tailieu/Gopany-App/Gopany-App/prototype/` (HTML + 5 ảnh `anh/*.jpg`). Sơ đồ: `dac-ta/ADM/so-do/ADM - 00n/README.md`. Bỏ qua thư mục `__MACOSX/`.

## 3. Quy tắc đọc đặc tả

- Chỉ phần 🟢 và chữ thường là hiện hành; 🔴 gạch ngang = đã bỏ, không viết case cho nó.
- ⏳ = chờ dev trả lời (Kỹ thuật), BA đã ghi đề xuất → viết theo đề xuất BA, ghi rõ "theo đề xuất ⏳" và Q nếu kết quả phụ thuộc.
- *(Ngoài phạm vi)* và mục 12 → không viết case. Mục 8D, 9 = N/A (spec thuần nghiệp vụ) → không có contract API; mã lỗi kỹ thuật (CH-CHUNG-002) chưa chốt.
- PC-SP-01: thao tác thành công KHÔNG hiện toast (bản dev hiện tại còn toast → kỳ vọng đúng spec là không có).
- Tài liệu trong `tailieu/` là bản duy nhất; thiếu quy tắc = chưa cập nhật, không phải thiếu file.
- **Rà chéo**: so mỗi đặc tả với 3 đặc tả còn lại + `docs/05` + `tailieu/[GONI] US3…md`, `tailieu/[GONI] US4…md`, `wiki/qa/test-cases/GONI-US3.md`/`GONI-US4.md` (chỉ grep phần điểm GOni/hạn mức) để tìm logic bị lật, phụ thuộc chéo, case bị ảnh hưởng — ghi mục "Ảnh hưởng chéo" kèm `file:dòng`. Chỉ verify trong In Scope.

## 4. Quy ước test case (Hồng đã chốt ở các run trước)

- Template + rule: skill `qa-test-case-writing` (đường dẫn repo `qa-test-case-writing/skill.md` hoặc bản plugin) — 15 cột, Trace BR bắt buộc mỗi case, nhóm A (requirement) / nhóm B (QA bổ sung).
- Expected Result đánh số theo bước của Steps (mỗi dòng bắt đầu bằng số bước).
- Quy tắc có trong mục 6 / bảng quy tắc mà không có AC riêng → **nhóm A**, Expected khẳng định đúng chữ spec, Trace ghi "Quy tắc nn". Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được.
- Case phụ thuộc câu hỏi chưa chốt: viết đủ bước/dữ liệu, Expected ghi `Chờ Q-nn`, Note ghi "KHÔNG tính phủ". Q chặn toàn cục → giả định minh bạch, không đánh Chờ hàng loạt.
- Cột Error Code để trống; mã lỗi kỳ vọng (nếu có) nằm trong Expected.
- ID case: `[<MÃ>_<NNN>]`, vd `[KYTT_001]`.

## 5. Danh sách CẤM đọc / nạp (tránh lỗi 403 Cloudflare do payload)

Không nạp skill `qa-testcase-mobile`. Không đọc: `wiki/qa/test-cases/ZALO-OTP-2.md`, `G032.md`, `NR-SUPPORT-01-S2.md`, `wiki/qa/test-cases/_parts/EPIC-WS-US1-*.md`, `TP-G032.md`, `TP-EPIC-WS-US1.md`, `INTAKE-G032.md`, `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`. Case bảo mật (XSS/injection) mô tả bằng lời ("chuỗi có thẻ script"), KHÔNG viết payload nguyên dạng.

## 6. Đầu ra theo phase

| Phase | Agent | File |
|---|---|---|
| 1 | qa-intake-classifier | `wiki/qa/intake/INTAKE-<id>.md` |
| 2 | qa-test-planner | `wiki/qa/test-plans/TP-<id>.md` |
| 3 | qa-test-case-writer | `wiki/qa/test-cases/<id>.md` |
| 8 | qa-reviewer | `wiki/qa/reviews/REVIEW-<id>.md` + 1 dòng `wiki/quality-trend.md` |

Không sửa file của feature khác. Không git commit/push.

## 7. Đường dẫn đọc được (symlink ASCII) — DÙNG CÁI NÀY

Tên file trong `tailieu/Gopany-App` lưu dạng Unicode NFD (nén từ macOS) → Read theo đường dẫn tiếng Việt báo không tồn tại. Đã tạo symlink tên ASCII ở `wiki/qa/features/ADM/_src/`:
- Đặc tả: `_src/A002.md`, `_src/A003.md`, `_src/A004.md`, `_src/A005.md` (số dòng giống hệt file gốc → trích `A00n:dòng` như cũ).
- docs: `_src/00-CHUAN-CHUNG.md` … `_src/08-CAU-HOI-CHO-DUYET.md`, `_src/06-MO-HINH-DU-LIEU.dbml`.
- Nguồn: `_src/nguon/*.md` (+ `Reverse-Goi-dich-vu-REPORT.html`).
- Prototype ADM-002: `_src/prototype-ADM-002.html`, ảnh `_src/anh/01…05-*.jpg` (Read mở được ảnh).
- Sơ đồ: `_src/so-do-A00n/README.md`.

## 8. Quyết định của Hồng (12/12/2026, sau Phase 1)

1. Gate high-risk → **shift-left Phase 2–3**: viết plan + case theo spec hiện hành; case phụ thuộc Q chặn viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ"; Q gửi BA song song. Không thu hẹp phạm vi.
2. Chia đợt: **đợt 1 = ADM-002 + ADM-003**, đợt 2 = ADM-004 + ADM-005 (dừng báo Hồng giữa đợt).
3. **Giữ hard gate theo đề xuất intake**: ADM-002 data-integrity + security-test; ADM-003 data-integrity + cross-service-e2e + multi-tenant-isolation; ADM-004 cả 4; ADM-005 data-integrity + security-test + cross-service-e2e. Phần chờ ADM-006/ADM-001 chặn sign-off, không chặn design.
4. **Duyệt hết GA** của 4 intake. Case dựa trên GA ghi thêm `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định (nhóm A nếu vế gốc có nguồn spec).
5. Mã AC: dùng đúng mã AC01… do intake gán (spec không đánh số).

Lưu ý: Glob không liệt kê qua symlink, nhưng **Read mở được** — dùng đúng tên dưới đây:
- `wiki/qa/features/ADM/_src/nguon/2026-12-12-Kiem-chung-Gopany-Admin-thanhnt.md`
- `wiki/qa/features/ADM/_src/nguon/2026-12-12-Kiem-chung-iem-GOni-tren-app-va-admin-thanhnt.md`
- `wiki/qa/features/ADM/_src/nguon/2026-12-12-Phieu-hoi-dev-ADM-002-en-ADM-004.md`
- `wiki/qa/features/ADM/_src/nguon/2026-12-12-Phieu-hoi-dev-ADM-002.md`
- `wiki/qa/features/ADM/_src/nguon/2026-12-12-Phieu-hoi-dev-ADM-002-va-ADM-003.md`
- `wiki/qa/features/ADM/_src/nguon/2026-12-12-Reverse-Goi-dich-vu-REPORT.html`
- `wiki/qa/features/ADM/_src/nguon/2026-12-12-Tra-loi-cau-hoi-Cap-iem-GOni-thanhnt.md`
- `wiki/qa/features/ADM/_src/nguon/2026-12-12-Tra-loi-cau-hoi-Cau-hinh-iem-theo-tac-vu-thanhnt.md`
- `wiki/qa/features/ADM/_src/nguon/2026-12-12-Tra-loi-cau-hoi-iem-GOni-thanhnt.md`
- `wiki/qa/features/ADM/_src/nguon/2026-12-12-Tra-loi-cau-hoi-Ky-thanh-toan-thanhnt.md`
- `wiki/qa/features/ADM/_src/anh/01-Danh-sach-ky-Luoi.jpg`
- `wiki/qa/features/ADM/_src/anh/02-Them-ky-loi-trung-ten-va-chua-chon-so-thang.jpg`
- `wiki/qa/features/ADM/_src/anh/03-Them-ky-thanh-cong-bang-chi-tiet.jpg`
- `wiki/qa/features/ADM/_src/anh/04-Xoa-ky-ang-dung-hop-thoai-chan.jpg`
- `wiki/qa/features/ADM/_src/anh/05-Sua-ky-ang-dung-khoa-so-thang.jpg`
