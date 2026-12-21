# Brief orchestrator — 16 tài liệu Outline chưa có test case (run 17/12/2026)

Brief chung cho mọi sub-agent của run /qa-orchestrator này. Đọc hết trước khi làm.

## 1. Project config (inline — repo không có `.project-config.yml`, không có FEAT spine)

| Khoá | Giá trị |
|---|---|
| wikiPath | `wiki` |
| discipline | qa (black-box) |
| Nền tảng | Gopany web: HRM (module Dự án / Nhân sự) và CRM Zalo Chat (`*.gopany.test`) |
| automation | chưa cấu hình → Phase 4/5 bỏ qua, chỉ design |
| FEAT §4.4 | không có FEAT → không tick |
| Ngôn ngữ đầu ra | tiếng Việt |

## 2. Feature của run

Nguồn: Outline `docs.gopany.tech`, trang "[HRM]_Công việc" (H*) và "Zalo Chat" (Z*), tải về ngày 17/12/2026 vào
`tailieu/outline-2026-12-17/` (dòng 1 mỗi file = comment nguồn + updatedAt; nội dung từ dòng 3). Ảnh đính kèm ở
`tailieu/outline-2026-12-17/anh/` (Read mở được). Trích nguồn trong test case bằng tiền tố `<Tiền tố>:<dòng>`.

| # | Feature id | Mã case | Tiền tố | File nguồn (trong `tailieu/outline-2026-12-17/`) | Dòng |
|---|---|---|---|---|---|
| H1 | HRM-CHUYEN-BUOC-DROPDOWN | CBDD | `HCB:` | `[HRM][Dự án][CR]_Chuyển bước tác vụ bằng dropdown.md` | 143 |
| H2 | HRM-MO-TAC-VU-3-DANG | MTVD | `HMT:` | `[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md` | 128 |
| H3 | HRM-TIM-KIEM-NHAN-SU | TKNS | `HTK:` | `[HRM]_Tối ưu tìm kiếm Danh sách Nhân sự.md` | 198 |
| Z08 | CRNR-DINH-DANG-SOAN-TIN | DDST | `ZDD:` | `[CR-NR] [Zalo Chat] Bổ sung công cụ định dạng và mở rộng khu vực soạn tin.md` | 145 |
| Z09 | CR-TIN-GHIM-LIEN-KET | TGLK | `ZTG:` | `[CR] [Zalo Chat] Mở liên kết và thông báo sao chép trong popup tin ghim.md` | 79 |
| Z10 | NR-CHUC-VU-PHAN-QUYEN | CVPQ | `ZCV:` | `[NR] [Zalo Chat] Bổ sung hiển thị chức vụ khi phân quyền và phân công nhân sự.md` | 52 |
| Z13 | CR-DUNG-LUONG-GUI-TEP | DLGT | `ZDL:` | `[CR] [Zalo Chat] Tăng giới hạn dung lượng tại popup Gửi tập tin.md` | 79 |
| Z05 | CRNR-BO-LOC-HOI-THOAI | BLHT | `ZBL:` | `[CR-NR] [Zalo Chat] Bổ sung bộ lọc hội thoại cá nhân và điều chỉnh hành vi lọc danh sách hội thoại.md` (ảnh `anh/Z05-*.png`) | 92 |
| Z11 | NR-XEM-TRUOC-FILE | XTFL | `ZXT:` | `[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại.md` | 309 |
| Z12 | NR-TK-LIEN-KET | TKLK | `ZLK:` | `[NR] [Zalo Chat] Tìm kiếm, lọc và cuộn danh sách tài khoản liên kết.md` | 91 |
| Z06 | NR-TIM-NHOM-CHUNG | TNCH | `ZTN:` | `[NR] [Zalo Chat] Bổ sung tìm kiếm nhóm chung theo tên thành viên.md` (ảnh `anh/Z06-*.png`) | 142 |
| Z07 | CRNR-PHO-NHOM | PHNH | `ZPN:` | `[CR-NR] [Zalo Chat] Bổ sung vai trò phó nhóm.md` | 288 |
| Z04 | CR-KHONG-GIAN-HIEN-THI | KGHT | `ZKG:` | `[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat.md` (ảnh `anh/Z04-*.png`) | 115 |
| Z03 | CR-DAN-ANH-SOAN-TIN | DAAN | `ZDA:` | `[CR] [Zalo Chat] Điều chỉnh hành vi dán ảnh trực tiếp tại khu vực soạn tin.md` | 272 |
| Z02 | NR-NGUOI-GUI-TEN-FILE | NGTF | `ZNG:` | `[NR-CR] [Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại.md` | 133 |
| Z01 | CR-RESPONSIVE-HOI-THOAI | RPHT | `ZRP:` | `[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại.md` | 167 |

Ghi chú nguồn:
- Bản tải từ Outline 17/12 là **bản hiệu lực**. Một số tài liệu có bản cũ hơn trong `tailieu/` (dán ảnh "(3).md", người gửi & tên file, không gian hiển thị "(1).md", responsive "(1) (1).md") — chỉ dùng để rà chéo/so delta, không dùng làm nguồn chính.
- Z03 và Z02 đã có phân tích /qa-flow cũ ở `wiki/qa/features/CR-DAN-ANH-SOAN-TIN/` và `wiki/qa/features/NR-NGUOI-GUI-TEN-FILE/` (01-requirement-analysis, 02-alignment gate closed, cau-hoi-gui-BA) — được đọc để tái dùng câu hỏi/cách hiểu, nhưng các file đó KHÔNG sửa; đầu ra orchestrator ghi theo §6.
- Outline escape ký tự markdown (`\[`, `\_`, `\*`) — đọc như ký tự thường.

## 3. Quy tắc đọc tài liệu

- Chỉ phần hiện hành; nội dung gạch ngang = bản cũ, không viết case cho nó.
- *(Ngoài phạm vi)* / Out of scope → không viết case.
- Tài liệu là bản duy nhất; thiếu quy tắc = chưa cập nhật, không phải thiếu file.
- Tài liệu không đánh mã BR/AC → intake gán mã (`BR-01…`, `AC-01…`) theo thứ tự xuất hiện, ghi bảng ánh xạ mã ↔ dòng nguồn; planner/writer dùng đúng mã đó.
- **Rà chéo**: grep `tailieu/` + `wiki/qa/test-cases/` (trừ danh sách cấm §5) tìm logic cũ bị tài liệu mới lật, phụ thuộc chéo, case hiện có bị ảnh hưởng — ghi mục "Ảnh hưởng chéo" kèm `file:dòng`. Liên quan gợi ý:
  - Z07 phó nhóm ↔ `G026_TESTCASES.md` (cài đặt nhóm), `G033.md`, `NR-THONG-TIN-TK-NHOM-CHUNG.md`, `NR-DOI-TEN-NHANH.md`.
  - Z06 tìm nhóm chung ↔ `NR-THONG-TIN-TK-NHOM-CHUNG.md` (tab nhóm chung).
  - Z05 bộ lọc ↔ `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md`.
  - Z11 xem trước file, Z13 dung lượng gửi tệp ↔ `CRNR-TRINH-XEM-ANH.md`, `CR-CUM-ANH.md`, `tailieu/[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md`.
  - Z09 tin ghim ↔ `tailieu/G014 - Ghim tin nhắn (2).md`. Z08 soạn tin ↔ `CR-004.md` (tách tin dài), Z03 dán ảnh.
  - Z10 chức vụ ↔ `G034.md` (phân công), `CR-005.md`, `CR-001.md`. Z12 tài khoản liên kết ↔ `tailieu/G001-lien-ket-tai-khoan-zalo.md`, `G002`.
  - Z01/Z04 giao diện ↔ `wiki/qa/features/G036/04-testcases.md`.
  - HRM: H1/H2 cùng module Dự án–Kanban — rà nhau và trang Outline "Thu gọn cột kanban" (đã có case của người khác, không có trong repo).
- Chỉ verify trong In Scope.

## 4. Quy ước test case (Hồng đã chốt ở các run trước)

- Template + rule: skill `qa-test-case-writing` — 15 cột, Trace BR bắt buộc mỗi case, nhóm A (requirement) / nhóm B (QA bổ sung).
- Expected Result đánh số theo bước của Steps (mỗi dòng bắt đầu bằng số bước).
- Quy tắc có trong BR / bảng quy tắc mà không có AC riêng → **nhóm A**, Expected khẳng định đúng chữ tài liệu, Trace ghi BR. Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được.
- Case phụ thuộc câu hỏi chưa chốt: viết đủ bước/dữ liệu, Expected ghi `Chờ Q-nn`, Note ghi "KHÔNG tính phủ". Q chặn toàn cục → giả định minh bạch, không đánh Chờ hàng loạt.
- Case dựa trên giả định GA-nn → ghi `GA-nn` ở cột Trace (sau BR/AC).
- Cột Error Code để trống; mã lỗi kỳ vọng (nếu có) nằm trong Expected.
- ID case: `[<MÃ>_<NNN>]`, vd `[CBDD_001]`. Câu hỏi: `Q-01…` riêng từng feature.
- Không độn case: mỗi case phải có lý do riêng.

## 5. Danh sách CẤM đọc / nạp (tránh lỗi 403 Cloudflare do payload)

Không nạp skill `qa-testcase-mobile`. Không đọc: `wiki/qa/test-cases/ZALO-OTP-2.md`, `G032.md`, `NR-SUPPORT-01-S2.md`, `wiki/qa/test-cases/_parts/EPIC-WS-US1-*.md`, `TP-G032.md`, `TP-EPIC-WS-US1.md`, `INTAKE-G032.md`, `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`. Case bảo mật (XSS/injection) mô tả bằng lời ("chuỗi có thẻ script"), KHÔNG viết payload nguyên dạng.

## 6. Đầu ra theo phase

| Phase | Agent | File |
|---|---|---|
| 1 | qa-intake-classifier | `wiki/qa/intake/INTAKE-<id>.md` |
| 2 | qa-test-planner | `wiki/qa/test-plans/TP-<id>.md` |
| 3 | qa-test-case-writer | `wiki/qa/test-cases/<id>.md` |
| 8 | qa-reviewer | `wiki/qa/reviews/REVIEW-<id>.md` + 1 dòng `wiki/quality-trend.md` |

Không sửa file của feature khác. Không sửa file wiki dùng chung (MATRIX, HARNESS_BACKLOG, memory) trừ qa-wiki-logger. Không git commit/push.

## 7. Quyết định của Hồng

- 17/12: chạy lần lượt cả 16 tài liệu, HRM trước rồi Zalo theo ngày cập nhật mới nhất (thứ tự bảng §2).
- 17/12 sau Phase 1 (16 intake ở `wiki/qa/intake/INTAKE-<id>.md`):
  1. Gate high-risk → **shift-left Phase 2–3**, giữ hard gate theo intake. Case phụ thuộc Q chặn: viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". Q gửi BA song song. Không thu hẹp phạm vi.
  2. **Duyệt hết GA** của 16 intake. Case dựa trên GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như kết quả khẳng định.
  3. **Chia 3 đợt**, dừng báo Hồng giữa đợt: đợt 1 = H1, H2, H3, Z08, Z09, Z10, Z13; đợt 2 = Z05, Z11, Z12, Z06; đợt 3 = Z07, Z04, Z03, Z02, Z01.
  4. Điểm biên: **Z02 nâng high-risk** (hard gate cross-service-e2e: luồng app Zalo → Gopany); **Z05 nâng high-risk** (hard gate security-test: "Cá nhân"/tải thêm không lộ hội thoại ngoài quyền); **H2 thêm a11y** (tối đa 2 case nhóm B).
  5. Hard gate theo intake: H1 security-test; Z10 cross-service-e2e; Z11 security-test + cross-service-e2e; Z06 security-test; Z07 security-test + cross-service-e2e; Z03 cross-service-e2e; Z02 cross-service-e2e; Z05 security-test.
- Không sửa case của feature cũ bị ảnh hưởng (CR-004, CR-LICH-SU-NHOM, G026, G033, G036, NR-THONG-TIN-TK-NHOM-CHUNG…) — chỉ ghi "Ảnh hưởng chéo" để báo Hồng.
- 17/12 sau đợt 1 (558 case, 7 review pass):
  1. Commit đợt 1 thành 1 commit (main, chưa push; file wiki dùng chung chỉ stage dòng của đợt).
  2. Seed H3: **duyệt SD-ĐX1…ĐX6** vào seed chính thức; SD-ĐX7/8 chờ BA chốt Q-06(a).
  3. Giữ [DLGT_017], [DLGT_020], [TGLK_042] (không bỏ case gần trùng).
  4. Chạy tiếp đợt 2: Z05, Z11, Z12, Z06.

## 8. Bài học đợt 1 (áp cho đợt 2–3)

- Script tạm: mỗi agent dùng **thư mục con riêng** trong scratchpad (`/tmp/claude-1001/s/010774706121/scratchpad/<việc>_<mã>/`), không ghi ở gốc (bị agent song song ghi đè).
- Writer viết part phải tự kiểm trước khi trả: case nhắc GA ở Expected/Note → Trace có GA đó (lỗi hay gặp nhất ở review đợt 1); vế tài liệu đã khẳng định không được nằm trong ĐO & GHI nhóm B; mỗi case nhóm A có `Evidence:` ở Note; nhóm B có `Ưu tiên` + "Loại: QA bổ sung".
- Thứ tự/sắp xếp/đếm kết quả: Expected phải tính được từ seed; nếu quy tắc so (vd chữ có dấu) chưa chốt thì vế đó `Chờ Q`, không tự chọn cách hiểu.
- Đo thời gian real time (≤ N giây) trên nhiều khu vực: quan sát đồng thời (cửa sổ cạnh nhau / quay màn hình có đồng hồ), không chuyển tab tuần tự.
- Case có tiền điều kiện state do case khác dựng → case tự dựng + tự khôi phục.
- Seed/tên nhân vật cần dùng ở Expected phải có tên cụ thể ngay trong TP (không để placeholder).

### Quyết định của Hồng sau đợt 2 (18/12) — ĐÃ CHỐT
- GA-13, GA-14 (Z06) và GA-14 (Z11): **chưa duyệt, gửi BA** → giữ case Chờ Q-17 / Q-20.
- Chấm review: AC chỉ có case Chờ Q **không tính vào phần thiếu** acCoverage khi chấm design (Z06 = 94) → ghi thành quy tắc trong SCORING (HB-064).
- Đổi mã case: **chỉ viết case mới** cho seed mới (Z11 FX33–FX41, Z06 T42–T46), nối cuối từng nhóm; KHÔNG gộp/sắp lại case cũ (Z05 SF-6/SF-9/N-2, Z11 [309]→[307] chỉ ghi trong TP).
- Commit: re-review rút gọn Z05 + Z06 (+ case mới Z11) → 1 commit cả đợt 2 (giữ 6 staged deletion NR-THONG-TIN, không push) → chạy đợt 3 (Z07, Z04, Z03, Z02, Z01).
- Còn chưa chốt (mặc định đang áp): AC-17 Z05 ghi "Phủ một phần"; "không phân biệt dấu" Z12 hiểu hai chiều (gửi BA); "huỷ liên kết = Xoá TK" Z06 (gửi BA); QR thật/mock Z12 (thiếu → Blocked môi trường).

### Quyết định của Hồng sau đợt 3 (21/12) — ĐÃ CHỐT
- Z03 D2-2: **giữ thu hẹp** — vế "người được nhắc tên nhận thông báo kể cả khi tắt" (G008:228/304, browser push Gopany) không áp phía app Zalo; chỉ ghi Actual ở [DAAN_095][108][109], khác → báo BA.
- Z04 SF-1: **giữ "sát mép phải cửa sổ" tuyệt đối** theo chữ GA-02 đã duyệt (8 case [KGHT_001][013][014][015][017][020][052][053] + vế [003][051]) — không nới.
- Các điểm còn lại đợt 3: **giữ mặc định đang áp, gửi BA** (Z01 D1–D6/ĐG; Z02 Q-01/HIS-9/mobile/thứ tự deploy; Z03 Q-10 chặn cục bộ, giữ tách cụm, [140] ở A, GA-09, [090], [181], 2 chỗ mở rộng của writer; Z07 GA-12/13 chưa duyệt, Q-21, SEC-11 phủ một phần, không thêm case Q-26, [195][196] ĐO & GHI, Blocked (Chờ Q-14) + MIG 1 lần/Round). "Giữ mặc định" ≠ BA đã trả lời: nhãn trong case/TP vẫn "mặc định đang áp", Q vẫn mở.
- Commit: 1 commit cả đợt 3 (giữ 6 staged deletion NR-THONG-TIN, không push).
