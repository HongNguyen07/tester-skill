# Brief chung cho writer Phase 3 — ADM-002 Kỳ thanh toán (run /qa-orchestrator 12/12/2026)

> File điều phối của orchestrator, không phải test case. Mỗi writer đọc file này + phạm vi part trong prompt. Nguồn quy ước: `wiki/qa/features/ADM/_brief-orchestrator.md` §4, §5, §7, §8.

## 1. Nguồn (chỉ đọc đúng các file này — đường dẫn ASCII, KHÔNG đọc theo đường dẫn tiếng Việt trong `tailieu/`)

- **Đặc tả:** `wiki/qa/features/ADM/_src/A002.md` (v1.1, 718 dòng; trích `A002:<dòng>`). Cấu trúc: Luồng chính `:84-228`, Luồng phụ 01–05 `:250-307`, Ngoại lệ NL01–NL18 `:315-332`, Quy tắc QT01–QT18 `:342-376`, trạng thái §7 `:384-389`, dữ liệu §8 `:405-466`, 10A–10I `:482-580`, toast TB-01…09 `:546-554`, tiêu chí nghiệm thu `:586-661`, Ngoài phạm vi `:665-674`.
- **Intake:** `wiki/qa/intake/INTAKE-ADM-002.md` — **mã AC01…AC53 nằm ở §2.3 (dùng đúng mã này)**, QT §2.1, NL + toast §2.2, vế không AC §2.4, Đ-01…Đ-25 §4, ảnh hưởng chéo §4.3, K0–K8 + R0–R7 §5, regression R1–R9 §7, Q-01…Q-24 §8, GA-01…GA-13 §9.
- **Plan:** `wiki/qa/test-plans/TP-ADM-002.md` — mục 0 (quyết định Hồng), **1.3 (bảng part + sở hữu AC / QT / NL / toast)**, 1.4 (GA + điều kiện), 1.5 (kỹ thuật theo part), 3.2 (dữ liệu K0–K8, R0–R7).
- **Template + rule:** `wiki/qa/test-cases/_template.md` + rule `qa-test-case-writing/skill.md` (trong repo, chữ thường) — bảng **15 cột** (`Test Case ID | Purpose | Category | Trace BR | Precondition | Steps | Data | Expected Result | Round 1 | Round 2 | Round 3 | Error Code | Note | Date | Tester`), nhóm A / nhóm B, Trace BR bắt buộc mỗi case. Kỹ thuật: `qa-test-design/skill.md` nếu cần.
- **docs dùng chung (chỉ khi part cần, chỉ phần liên quan):** `wiki/qa/features/ADM/_src/01-CACH-DOC-DAC-TA.md` (legend, mẫu màn danh sách), `02` (thuật ngữ: Kỳ thanh toán ≠ Chu kỳ; Đang dùng / Ngừng dùng ≠ Đang bán / Ngừng bán), `05` (ma trận ràng buộc RB01–RB03), `07` (thông báo), `08` (sổ câu hỏi CH-…). Trích `DOCnn:<dòng>`.
- **Prototype:** `wiki/qa/features/ADM/_src/prototype-ADM-002.html` + ảnh `_src/anh/01…05-*.jpg` (Read mở được ảnh) — chỉ để đối chiếu chữ / hành vi; không có file thiết kế → **không assert màu / khoảng cách / bố cục**.
- **Nguồn trả lời BA** (chỉ khi cần đối chiếu): `wiki/qa/features/ADM/_src/nguon/*.md` (Trả lời câu hỏi Kỳ thanh toán, Phiếu hỏi dev ADM-002, Kiểm chứng Gopany Admin). `Reverse-Goi-dich-vu-REPORT.html` = ADM-001 (chưa có spec) — chỉ P8 được đọc, chỉ để hiểu ngữ cảnh.
- **P9 (và chỉ P9)** được grep `wiki/qa/test-cases/GONI-US3.md` / `GONI-US4.md` + `tailieu/[GONI] US3/US4` chỉ phần điểm GOni / hạn mức nếu cần — intake đã kết luận không ảnh hưởng.

## 2. Quy ước viết (Hồng đã chốt)

1. **Quy tắc đọc đặc tả:** chỉ 🟢 và chữ thường là hiện hành; 🔴 gạch ngang đã bỏ — không viết case. *(Ngoài phạm vi)* và mục 12 → không viết case. 8D / 9 = N/A → **không có contract API, không bịa endpoint, không bịa mã lỗi** (cột Error Code để trống; mã lỗi kỳ vọng nếu có nằm trong Expected). Tài liệu trong `tailieu/` là bản duy nhất; thiếu quy tắc = chưa cập nhật, không phải thiếu file.
2. **PC-SP-01:** thao tác thành công KHÔNG hiện toast (AC43). Bản dev Gói dịch vụ còn toast → kỳ vọng đúng spec vẫn là **không toast**.
3. **Nhóm A / nhóm B:** Quy tắc nằm ở mục 6 / bảng quy tắc mà **không có AC riêng** (QT03, QT07, và vế không AC của INTAKE §2.4) → **nhóm A**, Expected khẳng định **đúng chữ spec**, Trace ghi `Quy tắc nn`. **Nhóm B** chỉ cho phần phụ thuộc Q chưa chốt hoặc chỉ đo được (ĐO & GHI). Nhóm A **không** dùng "ĐO & GHI".
4. **Expected Result đánh số theo bước của Steps** — mỗi dòng bắt đầu bằng số bước (`1) …`, `2) …`).
5. **Case phụ thuộc Q chưa chốt:** viết đủ bước + dữ liệu, Expected ghi `Chờ Q-nn` (kèm "theo spec + giả định tạm + tên câu hỏi"), Note ghi **"KHÔNG tính phủ"**. **Q chặn toàn cục (Q-01…Q-09) → áp GA có điều kiện** (case tính phủ, điều kiện ở cột Note), **không đánh `Chờ` hàng loạt**. `Chờ` chỉ cho phần GA không suy ra được (rollback / idempotent migration `Chờ Q-07`; …).
6. **GA đã duyệt hết (GA-01…GA-13):** case dựa trên GA ghi thêm `GA-nn` ở cột **Trace BR** (sau QT / AC); Expected viết theo GA như **kết quả khẳng định** (nhóm A nếu vế gốc có nguồn spec). Điều kiện áp GA ghi ở Note ("áp GA-nn: …; BA/Dev trả lời khác → rà lại").
7. **Chưa có build:** viết bình thường theo spec + prototype; Note ghi "cần build ADM-002" (case phụ thuộc form Gói / app khách ghi Precondition **"form Gói đã đổi sang ô Kỳ; gói gắn kỳ bằng seed"**). Result lúc chạy sẽ là `Blocked (Chờ build)` — **không đổi Expected**, không gán Pass / Fail.
8. **Chuỗi UI:** assert **nguyên văn trong dấu "…"** của spec (lỗi tại chỗ `A002:206-221`, toast `A002:546-554`, hộp thoại `A002:131`, `:176`, tooltip `:197`, ghi chú đầu hộp thoại `:528`, "Chưa có gói dịch vụ nào dùng kỳ này." `:271`, "Kỳ thanh toán không tồn tại hoặc đã bị xoá." `:155`…). Chữ không có trong spec → nhóm B, ĐO & GHI. Không assert màu / khoảng cách / bố cục.
9. **Trace BR bắt buộc mỗi case:** ghi `ACnn` (mã intake) + `QTnn` / `NLnn` / `TB-nn` / `10C` / `LP0n` / `§7`… + `GA-nn` nếu áp. Case thuộc **vế** của AC / QT mà part khác làm chủ → **không viết** (chỉ trace, mục "ma trận" liệt kê "vế do Pm giữ").
10. **Hard gate:** case nhóm A của `data-integrity` hoặc `security-test` ghi gate ở Note (`gate: data-integrity` / `gate: security-test`). Sai = Critical (data-integrity: gói mồ côi / sai hạn / mất chu kỳ / 2 kỳ cùng Số tháng; security: thao tác thiếu quyền thành công / lộ dữ liệu / markup thực thi).
11. **Dữ liệu dùng 1 lần:** case tạo / xoá / race / migration / mất quyền ghi rõ mã dữ liệu (K0–K8, R0–R7, P2) + **cách seed / reset** trong Precondition. Dữ liệu K7 / K8 không dùng chung giữa part (mỗi part tự seed).
12. **Race 2 phiên (P2 = admin B):** ghi phiên A / B + thứ tự thao tác; không assert theo mili giây (debounce 300 ms, toast 8 giây) — assert "sau khi dừng gõ", "toast còn hiện". Cần video cho thứ tự.
13. **Automation chưa cấu hình:** đánh dấu `Automation candidate` ở Note cho ca ổn định (validation Tên / Mô tả / Thứ tự, 6 kiểu sắp xếp + lọc + tìm, ma trận quyền R0–R6); **không** viết code automation.
14. **ID case:** `[KYTT_NNN]` (3 chữ số) **trong đúng dải ID của part** (bảng §3). Không dùng ID ngoài dải; **không tham chiếu ID của part khác** (ID chỉ ổn định sau gộp). Vượt **trần** số case của part → **dừng, báo orchestrator**. Dải đã chừa dư — không cần đánh số liên tục sát nhau; bắt đầu từ số đầu dải, tăng dần theo mục A1…, B1…
15. **Case bảo mật (XSS / injection / markup):** mô tả **bằng lời** ("chuỗi có thẻ script", "chuỗi có ký hiệu mở thẻ HTML") — **KHÔNG viết payload nguyên dạng**.
16. **Từ khoá dễ nhầm:** "Kỳ thanh toán" ≠ "Chu kỳ" (trường cũ của gói); "Đang dùng / Ngừng dùng" (trạng thái kỳ) ≠ "Đang bán / Ngừng bán" (trạng thái gói); "kỳ" ở ChatGoni (khung 5 giờ) khác nghĩa.
17. **Thông báo đẩy:** không có (9 toast, 0 push — `A002:580`). Không viết case push (trừ 1 case khẳng định "không có" ở P7).
18. **Quy ước chung khác:** tiếng Việt cho prose, English cho thuật ngữ kỹ thuật; không sửa file của part khác / feature khác; **không git**.

## 3. Bảng part → dải ID → AC / Quy tắc / Ngoại lệ chủ → Q / GA → file đầu ra

Mỗi AC / Quy tắc / Ngoại lệ / toast có **đúng một part chủ** (viết + tính phủ). Part khác chỉ ghi Trace "vế" — nguồn chi tiết: `TP-ADM-002.md` mục 1.3.

| Part | Tên | Dải ID | Trần | Ước | AC chủ | Quy tắc chủ (QT) | Ngoại lệ / toast chủ | Phần spec khác |
|---|---|---|---|---|---|---|---|---|
| **P1** | Danh sách | KYTT_001–070 | 58 | 45–52 | AC14, AC15, AC16, AC17, AC18, AC19 | **QT14** | NL02, NL18 | Luồng chính bước 1–2 + 2a (trống); LP01; 8B (6 kiểu Sắp xếp, Trạng thái); 10B (Bảng 7 cột, thẻ Lưới, dòng Danh sách, phân trang, skeleton, rê chuột); Đ-16 (kiểu xem lưu trình duyệt) |
| **P2** | Thêm kỳ — luồng chính | KYTT_071–140 | 58 | 45–52 | AC01, AC02, AC03, AC04, AC10, AC51 | **QT04, QT07** | NL03, NL04 (hộp Thêm), NL09 | Luồng chính bước 3–8; 10C (hộp thoại Thêm: thứ tự ô, Esc / × / ra ngoài / Enter, khoá nút khi gửi, kiểm khi rời ô, ghi chú đầu, gợi ý, bộ đếm) |
| **P3** | Validation | KYTT_141–210 | 60 | 50–56 | AC06, AC07, AC08, AC09, AC11, AC12, AC13, AC52, AC53 | **QT01, QT02, QT03, QT05, QT06** | NL06, NL07, NL08, NL10, NL11 (cả chế độ Thêm và Sửa) | 10H "không gõ tay"; GA-10 (loại trừ chính kỳ khi Sửa) |
| **P4** | Xem chi tiết + Sửa kỳ | KYTT_211–280 | 58 | 48–55 | AC20, AC21, AC22, AC24, AC25, AC27, AC28, AC46 | **QT12 (vế khoá Số tháng + trường khác sửa được), QT13** | NL15 (chi tiết + sửa), NL16, **TB-04, TB-05** | LP02, LP03; §7 (Đang dùng ↔ Ngừng dùng qua Sửa); 8A (Ngày tạo / Cập nhật lần cuối); 10C vế hộp Sửa (tiêu đề "Sửa kỳ "<Tên>"", nút **Lưu kỳ**, ô Tên chọn sẵn); hint "Gói đang dùng kỳ này giữ nguyên…"; 10H "không đổi Số tháng" |
| **P5** | Xoá + Ngừng dùng | KYTT_281–350 | 58 | 45–52 | AC29, AC30, AC31, AC32, AC33, AC47, AC48, AC49 | **QT17, QT12 (vế chặn xoá: AC30, AC32, AC33)** | NL14, NL17, NL04 (hộp xác nhận xoá / hộp chặn, Q-16), vế NL05 xoá (TB-08), vế NL12 xoá / chuyển, vế NL15 xoá (TB-07), **TB-06, TB-07, TB-08, TB-09** | LP04, LP05; §7 (chuyển qua hộp chặn); 10D "xoá kỳ đang có gói → hộp thoại chặn"; nhánh thiếu GA-08 (nhóm B); xoá 1 trong 12 → nút Thêm mở lại; 10H "thùng rác" |
| **P6** | Quyền | KYTT_351–420 | 48 | 36–42 | AC34, AC35, AC36, AC37, AC38, AC42 | **QT15** | NL01, NL13, **TB-03** | 10A (vị trí sidebar); 10E (quyền × phần tử); "Thêm / Sửa / Xoá đều cần thêm Xem"; thu hồi Xem (GA-05); đổi vai trò (R7); API theo contract (nếu có) |
| **P7** | Nhật ký + toast chung | KYTT_421–490 | 48 | 36–42 | AC39, AC40, AC41, AC43, AC44, AC45 | **QT16** | NL05 (thêm, sửa), NL12 (thêm, sửa), **TB-01, TB-02**; chữ / mức Lỗi / 8 giây / tối đa 5 / mẫu "[Vấn đề]. Vui lòng [hành động]." của cả 9 toast (chỉ phần chung — trigger của TB-03…09 do part chủ) | 8C (người thực hiện = email lúc ghi, giữ sau xoá); 10D; 10H "không toast thành công"; 10I (không thông báo đẩy); dòng *Yêu cầu ghi* (Đ-14, Q-17) |
| **P8** | Tích hợp + migration | KYTT_491–560 | 55 | 42–50 | AC05, AC23, AC26, AC50 | **QT08, QT09, QT10, QT11, QT18** | — | Dòng phụ "Hiện sau giá gói" (QT10) trong hộp Thêm / Sửa; form Gói (ô Kỳ); nhãn giá danh sách gói + app khách; 10H "Không giới hạn", "chép tên", "viết thường hoá"; migration trên bản sao K8 |
| **P9** | Xuyên nhóm | KYTT_561–630 | 48 | 35–42 | (không AC) | — (bất biến xuyên nhóm) | — | Bảo mật hiển thị GA-11; a11y (GA-12); regression R1–R9; exploratory X1…X12; edge xuyên màn; trình duyệt / zoom / múi giờ ĐO & GHI; §15 hiệu năng; §13 phụ thuộc |

Kiểm tổng: AC chủ 6 + 6 + 9 + 8 + 8 + 6 + 6 + 4 + 0 = **53 ✓** (AC01…AC53, mỗi mã đúng 1 part). QT chủ: QT01–03 P3 · QT04 P2 · QT05–06 P3 · QT07 P2 · QT08–11 P8 · QT12 P4 (vế xoá P5) · QT13 P4 · QT14 P1 · QT15 P6 · QT16 P7 · QT17 P5 · QT18 P8 = **18 ✓**.

### 3.1 Q / GA / dữ liệu / hard gate liên quan từng part

| Part | Q liên quan | GA áp | Dữ liệu | Hard gate / flag |
|---|---|---|---|---|
| P1 | Q-11, Q-13, Q-14, Q-22; Đ-05, Đ-07, Đ-09, Đ-16, Đ-18 | GA-11, GA-12 | K0, K1, K3, K4, K5, K6 | `regression-scope`, `flaky-risk` |
| P2 | Q-01, Q-02, Q-04, Q-06, Q-12, Q-16 | GA-01, GA-02 (bất biến), GA-04, GA-06, GA-11 | K0, K3, K4, K5, phiên P2 | `data-integrity`, `flaky-risk` |
| P3 | Q-03, Q-04, Q-10, Q-18, Q-19; Đ-01, Đ-08, Đ-10 | GA-03, GA-04, GA-10, GA-11 | K0, K4, K6 | `data-integrity`, `security-test` (chỉ nhập; hiển thị → P9) |
| P4 | Q-01, Q-02, Q-09, Q-15, Q-19, Q-21, Q-23, Q-24; Đ-12 | GA-01, GA-02 (cùng sửa → ĐO & GHI), GA-09 (chú thích khoá), GA-10, GA-11 | K1, K2, K7, phiên P2 | `data-integrity`, `flaky-risk` |
| P5 | Q-01, Q-06, Q-08, Q-16, Q-23; Đ-02, Đ-03, Đ-04 | GA-01, GA-06, GA-08, GA-11 | K1, K2, K3, K7, phiên P2 | `data-integrity`, `flaky-risk` |
| P6 | Q-01, Q-05, Q-06, Q-20; Đ-13 | GA-01, GA-05, GA-06, GA-11 | R0–R7 | `security-test` |
| P7 | Q-06, Q-08, Q-17; Đ-03, Đ-14, Đ-15 | GA-06, GA-08, GA-11 | K0, K7, R3, R5, phiên P2 | `data-integrity`, `security-test` |
| P8 | Q-01, Q-07, Q-09; INTAKE §4.3 | GA-01, GA-07, GA-09, GA-11 | K0, K1, K2, K8, form Gói đã đổi, app khách | `data-integrity` (migration), `cross-service-e2e` (flag), `regression-scope` |
| P9 | Q-02, Q-20, Q-21, Q-22; RK-05, RK-08 | GA-02, GA-11, GA-12, GA-13 | mọi K, R0–R7 | `security-test`, `regression-scope`, `flaky-risk` |

Kỹ thuật thiết kế theo part: `TP-ADM-002.md` mục **1.5**. Part có điểm giao với ADM-001 / app khách (P4 AC24 / AC46, P8) ghi precondition form Gói đã đổi.

## 4. File đầu ra của part

`wiki/qa/test-cases/_parts-ADM-002/ADM-002-P<n>.md` — **chỉ** các phần sau (orchestrator gộp khối thông tin đầu file / lịch sử / thống kê chung sau):

1. **Căn cứ cách hiểu ngắn của part** (≤ 10 dòng): phạm vi, spec trích, giả định GA áp, phần "vế" do part khác giữ.
2. **Bảng nhóm A** (QA tính phủ) — bảng 15 cột theo template; mục A`n` (An = nhóm A của Pn); ID trong dải.
3. **Bảng nhóm B** (QA bổ sung / ĐO & GHI) — bảng 15 cột; mục B`n`.
4. **Ma trận BR → case của part:** mỗi AC / QT / NL / toast part chủ → danh sách ID case (cột "Case"), cột "Vế part khác giữ" nếu có. Phải có ≥ 1 case nhóm A **không Chờ toàn phần** cho mỗi AC chủ; AC nào chỉ viết được case `Chờ` → **báo orchestrator, không đẩy sang Chờ im lặng**.
5. **Q mới đề xuất** — mã tạm `Q-P<n>-nn` (câu hỏi, mức: không chặn / một phần / chặn thực thi, ảnh hưởng case nào, người trả lời); **GA mới** mã tạm `GA-P<n>-nn` (chưa tính phủ tới khi Hồng duyệt). Chính thức đánh số tiếp từ Q-25 / GA-14 ở bước gộp.
6. **Thống kê part:** tổng case, nhóm A / B, số case `Chờ` toàn phần / một phần, số case Note "cần build ADM-002", số case gate `data-integrity` / `security-test`, số case `Automation candidate`.

**Không** viết khối thông tin đầu file, không viết lịch sử cập nhật, không viết bảng Q / GA chính thức (orchestrator gộp).

## 5. Danh sách CẤM đọc / nạp (tránh 403 Cloudflare do payload)

Không nạp skill `qa-testcase-mobile`. Không đọc: `wiki/qa/test-cases/ZALO-OTP-2.md`, `G032.md`, `NR-SUPPORT-01-S2.md`, `wiki/qa/test-cases/_parts/EPIC-WS-US1-*.md`, `wiki/qa/test-plans/TP-G032.md`, `TP-EPIC-WS-US1.md`, `wiki/qa/intake/INTAKE-G032.md`, toàn bộ `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`, và **part của writer khác** (trong `_parts-ADM-002/` chỉ đọc BRIEF này + file part của chính mình). Không đọc `__MACOSX/`.

## 6. Việc orchestrator làm sau khi 9 part xong (ghi để writer biết)

Gộp theo quy tắc sở hữu §3 — chỉ bỏ case trùng hẳn (cùng màn / dữ liệu / Expected); đánh số liên tục `[KYTT_NNN]` + `ID-MAP.md`; đánh số chính thức Q-25… / GA-14… cho Q / GA mới; kiểm ma trận AC01…AC53 + QT01…QT18 + NL01…NL18 + TB-01…09 = 100% có case. **Không đánh số lại ID trong file part của bạn** — việc đó thuộc bước gộp.
