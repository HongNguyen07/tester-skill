# Brief chung cho writer Phase 3 — ADM-003 Điểm GOni của gói dịch vụ (run /qa-orchestrator 12/12/2026)

> File điều phối của orchestrator, không phải test case. Mỗi writer đọc file này + dòng part của mình trong bảng mục 3 + `TP-ADM-003.md` mục 1.3. **Viết tiếng Việt.**

## 1. Nguồn (chỉ đọc đúng các file này)

| Nguồn | Đường dẫn | Ghi chú |
|---|---|---|
| Brief orchestrator | `wiki/qa/features/ADM/_brief-orchestrator.md` | §3 quy tắc đọc, §4 quy ước case, §5 danh sách cấm, §7 symlink, §8 quyết định Hồng |
| Đặc tả (tiền tố trích `A003:`) | `wiki/qa/features/ADM/_src/A003.md` | **Đọc qua symlink ASCII này, KHÔNG đọc theo đường dẫn tiếng Việt trong `tailieu/`** (tên file lưu Unicode NFD → Read báo không tồn tại). Số dòng giống hệt file gốc → trích `A003:<dòng>` |
| Intake | `wiki/qa/intake/INTAKE-ADM-003.md` | Đ-01…Đ-26 (§4), vênh gửi BA (§5), Q-01…Q-22 (§6), GA-01…GA-15 (§7), ảnh hưởng chéo (§8), môi trường (§9), regression (§11) |
| Plan | `wiki/qa/test-plans/TP-ADM-003.md` | mục 0 (quyết định Hồng), 1.3 (**bảng AC01…AC39 + ma trận chủ**), 1.4 (GA), 3.2 (seed + tenant isolation), 4 (Entry / Exit) |
| Template + rule | `wiki/qa/test-cases/_template.md` + skill `qa-test-case-writing` (`qa-test-case-writing/skill.md` trong repo hoặc bản plugin) | 15 cột, nhóm A / B, Trace bắt buộc mỗi case, Expected theo bước |
| docs dùng chung (chỉ khi cần, trích `DOCnn:`) | `wiki/qa/features/ADM/_src/00-CHUAN-CHUNG.md … 08-CAU-HOI-CHO-DUYET.md` (tên ASCII theo brief orchestrator §7; chưa xác minh từng tên) | Chỉ `05` (RB04), `07` (PU-01), `08` (CH-ADM-016…034). Nếu không mở được, **dùng số dòng đã có trong INTAKE** (không cần mở) |
| Nguồn BA / dev | `_src/nguon/*.md` | **Không cần mở**: INTAKE đã trích (`NGUON-TL`, `NGUON-KC`, `NGUON-PHD`) |

Mục 6B (Quy tắc 05, 06) và mục 12 (`A003:503-514`) = **tham chiếu / ngoài phạm vi → KHÔNG viết case**. Phần 🔴 gạch ngang = đã bỏ (QT05 "cộng dồn", QT06 "mỗi lượt 1 điểm", QT07 "đúng Điểm GOni mới"): không viết case cho nó. **ĐÍNH CHÍNH (loop 1, SF-1 REVIEW-ADM-003):** bản trước ghi nhầm QT03 "không tự nhân, chia theo tháng" là bản cũ. `A003:268` (Quy tắc 03) KHÔNG gạch ngang — "Không tự nhân, chia theo tháng" là nội dung **hiện hành** (lặp lại ở `A003:235`, `A003:413`) → GIỮ case 368–370, không bỏ.

## 2. Quyết định Hồng 12/12/2026 (TP mục 0)

1. **Shift-left Phase 2–3:** case phụ thuộc Q chặn → viết **đủ bước + dữ liệu**, Expected ghi `Chờ Q-nn` (kèm phần chắc chắn nếu có), Note "KHÔNG tính phủ". Q chặn toàn cục / rộng (Q-01…Q-10) → áp **GA** có điều kiện, **KHÔNG `Chờ` hàng loạt** — case tính phủ, Expected khẳng định theo GA.
2. **3 hard gate:** `data-integrity`, `cross-service-e2e`, `multi-tenant-isolation` (`security-test` = flag). Case nhóm A thuộc gate ghi `Gate: <tên>` ở Note.
3. **Duyệt hết GA-01…GA-15:** case dùng GA ghi `GA-nn` ở **cột Trace (sau BR / AC)** + điều kiện áp **một dòng** ở Note (nguồn điều kiện: TP 1.4 / INTAKE §7). Expected viết như kết quả khẳng định; nhóm A nếu vế gốc có nguồn spec.
4. **Mã AC = AC01…AC39** (TP 1.3). Trace ghi `AC<nn>` (có thể kèm nhãn intake trong ngoặc: `AC12 (SD4)`), kèm `Quy tắc nn` / `Ngoại lệ nn` / `PU-01` / `TB-0n` / `GA-nn`. Nguồn trích ở Note: `A003:<dòng> "trích ngắn"`.

## 3. Bảng part (mỗi part một writer, một file)

**ID `[DGGD_NNN]` trong đúng dải của part, gán tuần tự từ đầu dải, chừa trống phần dư. Trần 55 case / part — vượt → dừng, báo orchestrator, KHÔNG tự đổi dải ID / không tự tách part.** Sau gộp orchestrator đánh liên tục `[DGGD_NNN]` + `ID-MAP.md`.

| Part | Tên | Dải ID part | Ước | AC chủ | Quy tắc chủ | Ngoại lệ (theo bước) · PU / toast | Q / GA liên quan | File đầu ra |
|---|---|---|---|---|---|---|---|---|
| **P1** | Tạo gói + validation ô Điểm GOni + toast phía tạo | `DGGD_001–070` | 48–55 | AC01, AC02, AC04, AC05, AC06, AC07, AC08, AC27, AC28 | QT01, QT02 (vế thẻ 0 / app không dòng), QT16, QT11 vế "Tạo Gói dịch vụ", QT14 vế Lưới / Bảng / chi tiết sau tạo + form tạo | NL01 (3a), NL02 (3b), NL03–06 (4a–4d), NL07 (5a) · **TB-01, TB-02** | Q-02 / Q-11 → GA-02; Q-20 → GA-12; Q-01(c); GA-04 (AC04); GA-15 | `ADM-003-P1.md` |
| **P2** | Sửa điểm KHÔNG đặt lại + hộp thoại sửa + hộp thoại xác nhận (chữ / nút / Huỷ) + Danh sách | `DGGD_071–140` | 45–52 | AC09, AC10, AC11, AC14, AC29 | QT08, QT14 vế Danh sách + 3 kiểu xem × giá trị + form sửa, QT09 vế chữ "Gói đang có N doanh nghiệp dùng" | NL01 (1a3a), NL02 (1a5c), NL03–06 (1a4a), NL07 (1a5c), NL09, NL10 · **TB-04**; hộp thoại xác nhận (chữ nguyên văn) | Q-10(c); Q-12 → GA-11; GA-14; GA-15 | `ADM-003-P2.md` |
| **P3** | Đặt lại số dư: công thức + phạm vi DN + cô lập | `DGGD_141–210` | 48–55 | AC12, AC13, AC15, AC16, AC26 | QT07, QT09 vế cách đếm / lấy lại lúc xác nhận; Ngừng bán vẫn áp QT07 (`A003:304`); xoá gói bị chặn khi còn DN dùng (`A003:330`); dòng phụ "Đã đặt lại số dư cho N…" | (không NL riêng) · PV1 vế PU-01 chỉ DN đúng | Q-01 → GA-01; Q-02 → GA-02; Q-03 → GA-03; Q-05 → GA-05; Q-06 → GA-06; Q-10 → GA-09; Q-16; Q-18 → GA-11; Q-19 → GA-14 | `ADM-003-P3.md` |
| **P4** | Đặt lại số dư: atomic + nhật ký + đồng thời + hiệu năng + bypass | `DGGD_211–280` | 42–50 | AC17, AC18, AC19, AC38, AC39 | QT10, QT11 vế "Sửa Gói dịch vụ" + "Đặt lại điểm GOni" | NL02 (1a5a3a), NL07 (1a5a3a) | Q-04 → GA-04; Q-05; Q-06 → GA-06; Q-07, Q-08 → GA-07; Q-16; Q-21 → GA-13 | `ADM-003-P4.md` |
| **P5** | PU-01 chuông + đẩy | `DGGD_281–350` | 42–50 | AC30, AC31, AC32, AC33, AC34, AC35, AC36 | QT12 | **PU-01** (nội dung, gộp, "Hết hiệu lực khi…", bấm mở /goni) | Q-03 → GA-03; Q-13, Q-14, Q-15 → GA-10; Q-05 | `ADM-003-P5.md` |
| **P6** | Trang chọn gói app (/plan) + E2E admin → app | `DGGD_351–420` | 42–50 | AC03, AC20, AC21, AC22, AC23 | QT03, QT04, QT13 | NL11 | Q-09 → GA-08; Q-01(c); Q-22 → GA-13; GA-15 | `ADM-003-P6.md` |
| **P7** | Phân quyền + mất quyền giữa chừng + dữ liệu ban đầu / phát hành + chéo ADM-002 | `DGGD_421–490` | 32–40 | AC24, AC25, AC37 | QT15 | NL08 (5b + 1a5d) · **TB-03** | Q-05 → GA-05 (nhánh `A003:555`); Q-07, Q-17 → GA-07; GA-15 | `ADM-003-P7.md` |
| **P8** | Hồi quy R1–R6 + a11y + exploratory + perf-smoke + E2E gộp (gate) | `DGGD_491–560` | 40–48 | (không sở hữu AC) | (không sở hữu Quy tắc) | — | Q-21 / Q-22 → GA-13; GA-08; GA-15; mọi GA (đối chiếu) | `ADM-003-P8.md` |

Đủ 39 AC (9 + 5 + 5 + 5 + 7 + 5 + 3 + 0). Chi tiết kịch bản từng AC: **TP-ADM-003 mục 1.3 (bảng AC)**; ma trận Quy tắc / Ngoại lệ / toast: TP 1.3 bảng thứ hai. **Mục tách theo bước / vế: part nào chủ vế nào đã ghi ở bảng trên — chỉ viết và tính phủ vế của mình; vế của part khác chỉ ghi Trace, không viết lại, không tham chiếu theo ID của part khác.**

**Gợi ý nội dung part** (không phải danh sách case):

- **P1:** hộp thoại tạo (ô Điểm GOni cùng hàng với Số người dùng · Dung lượng · Thứ tự hiển thị, gợi ý "VD: 1000", dòng phụ `A003:100`); tạo gói mọi loại với 1.000 / 0 (AC01, AC02) + đối chiếu 3 nơi (thẻ Lưới, cột Bảng, nhóm Giới hạn) + mở lại sửa thấy số; Nhật ký "Tạo Gói dịch vụ" cột Sau (AC04); biên Điểm **0 / 1 / 100.000.000 / 2.147.483.647 / 2.147.483.648 / số rất lớn** (GA-02: biên 647 hợp lệ, 648 lỗi — theo đề xuất CH-ADM-031); trống / chỉ khoảng trắng / xoá sau khi nhập; "-" / "." không nhập được, dán "-5" / "1.5" / chữ (**GA-12 hai cách đọc** — Expected ghi cả hai, không Pass nếu lưu số âm / thập phân); dấu chấm nghìn khi rời ô; 4 lỗi trường khác nguyên văn (`A003:175`) + lỗi trường khác xảy ra cùng lỗi điểm; ngắt mạng (TB-01 nguyên văn, mức Lỗi, tự tắt 8 giây, dữ liệu còn); lỗi hệ thống TB-02; Huỷ / Esc / × không lưu không hỏi lại; thành công **không toast** (PC-SP-01; bản dev còn toast → kỳ vọng đúng spec là không có). AC08: tạo 100.000.000 rồi kiểm /plan "100.000.000 điểm GOni / người dùng" (gói Đang bán).
- **P2:** hộp thoại sửa điền sẵn Điểm + dòng phụ "Gói đang có N doanh nghiệp dùng…" / "Chưa có doanh nghiệp nào dùng gói." + ghi chú đầu hộp (`A003:112`, `:378-380`); decision table {điểm đổi? × ≥ 1 DN dùng?}: 0 DN → lưu ngay (AC09), chỉ sửa Tên (AC10), lưu đúng số cũ, sửa điểm + trường khác cùng lúc; hộp thoại xác nhận **chữ nguyên văn** (tiêu đề, nội dung "…đặt lại theo X điểm / người dùng. Thao tác không hoàn tác được.", nút Huỷ + "Cập nhật cho N doanh nghiệp" đỏ — quan sát, GA-15) (AC11); Huỷ / Esc → quay lại hộp thoại sửa giữ dữ liệu, gói + số dư không đổi (AC14, NL09); gói bị xoá khi sửa (AC29, NL10, TB-04 nguyên văn; cần A3 xoá chéo); lỗi tại chỗ phía sửa (1a4a) + TB-01 / TB-02 khi lưu không cần đặt lại (1a5c); Danh sách dòng phụ "· 1.000 điểm GOni", 0 điểm, số lớn, đổi 3 kiểu Lưới / Danh sách / Bảng (GA-11).
- **P3:** công thức trên dữ liệu chuẩn GA-14 (A: 3 người còn 700; B: 1 người còn 300; cùng gói P-MR-T): 1.000→2.000 (A = 6.000, B = 2.000), 1.000→500 (A = 1.500, B = 500), **bằng** (không đặt lại), →0, 0→>0, số người dùng 1 / 3 / nhiều; hạn dùng giữ nguyên; mua lẻ không đổi (DN-G; không có → NA); **C / D không đổi**, E mua trong lúc hộp thoại mở (AC16 + N trên hộp thoại là số lúc mở, danh sách lấy lại lúc xác nhận); gói Ngừng bán (P-NB); chặn xoá gói khi còn DN dùng; gói tháng vs gói năm là 2 gói; dòng phụ "Đã đặt lại số dư cho N doanh nghiệp lúc HH:MM dd/MM/yyyy" (N = số DN thật, GA-11); **cô lập multi-tenant (AC26)**: DN-X workspace khác + so số dư **trước / sau từng DN** + chủ DN-X không nhận PU-01; Chờ Q-03 (ghi đè điều chỉnh tay — seed DN có điều chỉnh tay nếu có; khoản chờ DN-H), Chờ Q-10 (DN-K khoá); ĐO & GHI: số người dùng sau mua thêm / bớt (Q-01a), tràn số dư (GA-02).
- **P4:** SD9 (lỗi ở DN thứ 3 → TB-02, gói vẫn 1.000, cả 5 DN giữ số dư cũ, **không có dòng nhật ký "Đặt lại điểm GOni" nửa vời**; cần fault-injection → Result `Blocked (Chờ Q-08)`, Expected giữ nguyên); mất kết nối sau xác nhận (NL02 1a5a3a); AC18 qua UI (không có cách bỏ hộp thoại: Enter, nhấp "Lưu gói" khi hộp thoại xác nhận mở, F5, nút Back trình duyệt, mở 2 tab; API trực tiếp `Chờ Q-07`); AC19 Nhật ký 1 + N dòng (cột trước / sau từng DN, "Gói dịch vụ #<mã>", người, thời gian; dòng còn sau khi gói bị xoá nếu xoá được); giao dịch điểm ADM-004 `Chờ Q-04`; AC38 nhấp đúp = 1 lần đặt lại + 1 bộ nhật ký; AC39 gói Free 356 DN xong "vài giây", đúng số mọi DN, không nửa vời (ĐO & GHI thời gian — GA-13); đồng thời Q-06: 2 admin cùng sửa (A1 + A3) → bất biến GA-06, DN mua / hết hạn lúc đặt lại, job Free (Q-16) ĐO & GHI.
- **P5:** PU-01 nguyên văn tiêu đề "Điểm GOni đã được cập nhật" + "Số dư điểm GOni của ‹Tên DN› hiện là ‹số điểm› điểm."; 5 trạng thái chủ DN (đang xem / không xem / tắt đẩy loại này / chưa cấp quyền / đăng nhập DN khác); số mục chuông + âm chuông; bấm → /goni (app đang mở: chuyển về trang Goni, không mở thêm cửa sổ); **trước = sau không gửi** (DN-F; vẫn có dòng nhật ký) + tăng / giảm cùng gói; gộp 5 phút (hai lần đặt lại, 1 đẩy "… hiện là 3.000"; số mục chuông ĐO & GHI); 23:00 gửi ngay (đổi giờ máy / seed); "Hết hiệu lực khi…" (`A003:434`); chủ nhiều DN (DN-M) / DN không có chủ (DN-N) ĐO & GHI; **cô lập: chủ DN chỉ nhận PU-01 của DN mình** (tên + số đúng DN); kênh = Web Push + chuông (GA-10), kênh mobile ĐO & GHI; độ trễ chuông / đẩy ĐO & GHI. Thông báo đẩy phụ thuộc quyền trình duyệt → flaky: ghi rõ cách reset quyền.
- **P6:** dòng đầu "<số> điểm GOni / người dùng" + dòng phụ "Tổng … điểm dùng chung" (gói > 1 người); Hàng tháng 1.000 / Hàng năm 12.000 (gói riêng, 36.000 tổng với 3 người) (AC20); dòng điểm đứng **trước** "N người dùng" (AC21); gói Ngừng bán không hiện (AC22); Tùy chỉnh 5.000/người: đổi người dùng 4→6 → Tổng 20.000→30.000, đổi dung lượng không đổi điểm (AC23); 0 điểm ẩn dòng; định dạng VN dấu chấm nghìn không rút gọn ("1.200.000", không "1K"); loại gói Miễn phí / Cơ bản (QT04); **AC03 E2E: sửa / tạo ở Admin → tải lại /plan: ≤ 1 phút Pass kèm ghi độ trễ; > 1 phút Fail (GA-08)**; /plan đang mở sẵn có cần tải lại ĐO & GHI; lỗi tải "Không tải được danh sách gói." + Thử lại (NL11); desktop + 1 viewport hẹp. Gate `cross-service-e2e`: có ≥ 1 case Admin → /plan đủ chuỗi.
- **P7:** vai trò **không có** "Quản lý gói dịch vụ" (A2): không mở màn Gói dịch vụ, không thấy nút Tạo / Sửa, truy cập đường dẫn trực tiếp bị chặn, không tạo / sửa / đặt lại (AC24); gỡ quyền khi hộp thoại tạo / sửa / xác nhận mở → TB-03 nguyên văn, mọi hộp thoại đóng, không đổi gói / số dư (AC25, NL08 tạo + sửa + xác nhận); Nhật ký "Yêu cầu ghi bị từ chối" `Chờ Q-17`; dòng điểm trên /plan không cần quyền; dữ liệu ban đầu: 8 gói = 0, /plan không dòng điểm, **số dư DN không bị đặt lại khi migration** (AC37, QT15 — cần Dev chạy migration); quay lại bản cũ (ẩn ô + dòng, giữ số đã nhập — `A003:553-557`); nhánh ADM-003-only (`A003:555`: hộp thoại xác nhận ẩn, không đặt lại — chỉ khi Dev có cờ, GA-05); chéo ADM-002: đổi kỳ của gói không đổi Điểm + không kích hoạt đặt lại (QT08); Chạy `security-test` ở mức black-box qua UI.
- **P8:** **R1** màn Gói dịch vụ (tạo / sửa / xoá không đổi điểm; chặn xoá khi còn DN dùng — chỉ regression, không viết lại case P3) · **R2** 3 kiểu Lưới / Danh sách / Bảng không vỡ (cột Điểm GOni sau Dung lượng) · **R3** form gói: hàng 4 ô, validation cũ (Giá, Khuyến mãi, Kỳ…) · **R4** /plan thẻ gói / thứ tự tính năng / nút Hàng tháng / Hàng năm / gói Tùy chỉnh tính giá · **R5** chuông + đẩy hiện có (loại khác không bị ảnh hưởng) · **R6** Nhật ký hoạt động các dòng cũ + Tổng quan › Phân bố gói khớp N ở hộp thoại; **a11y** (nhãn ô, lỗi gắn với ô, focus + Esc hộp thoại xác nhận, nút đỏ không chỉ dựa màu, dòng "Tổng …", toast, bàn phím; finding Usability); **exploratory** charter (ghi rõ trong Purpose): 2 admin cùng sửa, sửa điểm + đổi trạng thái / kỳ cùng lúc, DN mua đúng lúc xác nhận, nhấp đúp / F5, ngắt mạng sau xác nhận, dán chuỗi lạ (mô tả bằng lời), 2 lần đặt lại sát nhau, giảm điểm DN đã dùng gần hết / tăng điểm DN đã dùng hết; **perf-smoke** ĐO & GHI (phần không thuộc P4 / P5 / P6); **E2E gộp 1 ca đại diện** (gate `cross-service-e2e`): Admin sửa điểm + xác nhận → số dư DN-A (E5) → /plan ≤ 1 phút → chuông + đẩy chủ A1 → bấm → /goni. Mọi case nhóm B của P8 ghi `Loại: QA bổ sung`.

## 4. Quy ước viết (từ brief orchestrator §4, §5, §7, §8 — Hồng đã chốt)

- **15 cột** theo `_template.md`: `Test Case ID | Purpose | Category | Trace BR | Precondition | Steps | Data | Expected Result | Round 1 | Round 2 | Round 3 | Error Code | Note | Date | Tester`. Round 1–3 = `Todo`.
- **Trace BR bắt buộc mỗi case** — định dạng `AC<nn> · Quy tắc nn · Ngoại lệ nn · GA-nn` (chỉ liệt kê cái case thật sự verify; "liên quan" ghi trong ngoặc: `AC27 (liên quan)`). Case nhóm B: `N/A — QA bổ sung` hoặc `<mã> (liên quan)`.
- **Nhóm A (tính phủ)** = có chữ / số trong spec: AC, Quy tắc không có AC riêng, Ngoại lệ, PU-01 vế không AC, bất biến GA đã duyệt. **Quy tắc có trong mục 6 mà không có AC riêng → nhóm A, Expected khẳng định đúng chữ spec, Trace ghi "Quy tắc nn".** **Nhóm B (QA bổ sung)** chỉ cho phần phụ thuộc Q hoặc chỉ ĐO & GHI. Nhóm A **không** dùng `ĐO & GHI` ở kỳ vọng chính.
- **Expected Result đánh số theo bước của Steps** — mỗi dòng bắt đầu bằng số bước; bước không có gì kiểm thì bỏ số (skill `qa-test-case-writing` §2).
- **Chuỗi UI:** assert **nguyên văn** (trong dấu "…" của spec): lỗi 3 + 4 câu (`A003:165-176`), hộp thoại xác nhận (`A003:121`), dòng phụ hộp thoại tạo / sửa (`A003:100`, `:112`), toast TB-01…TB-04 (`A003:394-397`), PU-01, thẻ /plan, "Không tải được danh sách gói." + "Thử lại". Chữ ngoài spec → chỉ nhóm B / `ĐO & GHI`.
- **Case phụ thuộc Q chưa chốt:** viết đủ bước / dữ liệu; Expected = phần chắc chắn + `Chờ Q-nn: <phần chưa nói>`; Note ghi "KHÔNG tính phủ". Case dựa GA: Trace có `GA-nn`, Note ghi điều kiện áp một dòng.
- **Cột Error Code để trống**; mã lỗi kỹ thuật chưa chốt (CH-CHUNG-002) → không bịa; chữ toast / lỗi hiển thị nằm trong Expected.
- **Thành công KHÔNG toast** (PC-SP-01): mọi Expected bước lưu / đặt lại thành công ghi "không hiện toast"; bản dev hiện còn toast → kỳ vọng đúng spec là không có.
- **Case tiêu hao** (đặt lại số dư — ghi đè, không hoàn tác): cột Data ghi "dùng 1 lần"; Precondition ghi "reset seed (số dư DN-A…); ghi số dư trước"; Expected ghi **số dư cụ thể từng DN**; Evidence: ảnh số dư trước / sau.
- **Case cần Dev / môi trường:** viết Expected đầy đủ; Note ghi "cần ADM-004 (Q-05)" / "cần fault-injection (Q-08)" / "cần seed 356 DN" — lúc chạy chưa có thì Result `Blocked`, không đổi Expected.
- **Note** (4 dòng theo template): `Ưu tiên: P1/P2/P3` · `Loại: Happy / Edge / Error / Security / Data-integrity / …` · `Nguồn: A003:<dòng> "trích ngắn"` · `Evidence: screenshot` + (nếu có) `Gate: data-integrity|cross-service-e2e|multi-tenant-isolation` + `GA-nn: <điều kiện>` + `Automation candidate` (ca ổn định, GA-13) + `Chờ Q-nn` / `KHÔNG tính phủ`.
- **Một case một mục đích**; không gộp nhiều kết luận. Mỗi AC ≥ 1 case nhóm A không Chờ toàn phần.
- **Nền tảng:** Gopany Admin web desktop (Chrome mới nhất; 1 trình duyệt khác cho case hiển thị); /plan desktop + 1 viewport hẹp. Đầu file part ghi khối `trình duyệt – OS – Admin build __ / App build __`.
- **Cấm đọc / nạp** (brief §5): skill `qa-testcase-mobile`; `wiki/qa/test-cases/ZALO-OTP-2.md`, `G032.md`, `NR-SUPPORT-01-S2.md`, mọi `_parts/EPIC-WS-US1-*.md`, `TP-G032.md`, `TP-EPIC-WS-US1.md`, `INTAKE-G032.md`, toàn bộ `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`, và **part của writer khác**. Case bảo mật (XSS / injection) mô tả bằng lời ("chuỗi có thẻ script / dấu ngoặc nhọn"), **KHÔNG viết payload nguyên dạng**. Không đọc `wiki/qa/test-cases/GONI-US3.md` / `GONI-US4.md` (chỉ orchestrator rà chéo).
- Không sửa file của feature khác; không git; không tự tạo `ADM-003.md` gộp.

## 5. Q mới / GA mới do writer đề xuất

- Dùng **Q-01…Q-22 và GA-01…GA-15 đã có**; không đánh lại số, không hỏi lại điều INTAKE đã hỏi.
- **Q mới** (spec chưa nói, không thuộc Q-01…Q-22) ghi **mã tạm `Q-P<n>-nn`** (vd `Q-P3-01`) ở cuối file part: trích dòng spec, hỏi gì, ảnh hưởng case nào, **QA tạm**, mức chặn (CHẶN NHÓM / MỘT PHẦN / KHÔNG CHẶN). **GA mới** (nếu cần) mã tạm `GA-P<n>-nn` — **chưa tính phủ** tới khi orchestrator / Hồng duyệt. Orchestrator đánh số chính thức khi gộp (Q-23+, GA-16+) và lập `ID-MAP.md`.

## 6. Dữ liệu test (ký hiệu — TP mục 3.2)

Gói: **P-CB, P-0D, P-MR-T, P-MR-N, P-TC, P-FREE, P-NB, P-0DN, P-8DEF**. DN: **DN-A** (3 người, còn 700; chủ A1) · **DN-B** (1 người, còn 300; B1) · **DN-C** (đã đổi gói khác) · **DN-D** (gói hết hạn) · **DN-E** (mua trong lúc hộp thoại mở) · **DN-F** (số dư đã = số mới) · **DN-G** (điểm mua lẻ) · **DN-H** (khoản chờ) · **DN-K** (bị khoá) · **DN-M** (một chủ 2 DN) · **DN-N** (không có chủ hoạt động) · **DN-X** (workspace khác, gói khác — **multi-tenant**). Admin: **A1** (có quyền) · **A2** (không quyền) · **A3** (có quyền, phiên thứ hai) · A4 (chỉ-xem, nếu có). Số chuẩn: Điểm 1.000→2.000: A = 6.000, B = 2.000; 1.000→500: A = 1.500, B = 500. Ví dụ `A003:223` (B mua Tùy chỉnh) **vênh** `A003:458` → dùng AC12 / AC13 (GA-14).
**Multi-tenant (hard gate):** mọi case đặt lại + thông báo đối chiếu **số dư / thông báo từng DN** — DN-C / DN-D / DN-X **không** đổi, chủ DN-X **không** nhận PU-01, nội dung PU-01 mang đúng tên + số DN mình; không dùng chung phiên giữa các chủ DN.

## 7. Cấu trúc file part (CHỈ các phần sau — không viết khối thông tin đầu file / Manual test / lịch sử; orchestrator gộp sau)

```
# ADM-003 — Part P<n>: <tên part>

> Khối thiết bị: <trình duyệt – OS – Admin build __ / App build __>
> Căn cứ cách hiểu ngắn (3–6 dòng): phạm vi part, GA đã áp, Q chặn.

## A. Case theo requirement
(Nhóm theo mục: **AC<nn> — <tên>** / **Quy tắc nn — …** / **Ngoại lệ nn — …** / **PU-01 — …**; bảng 15 cột. Mục header = dòng in đậm đầu mỗi nhóm.)

## B. Case QA bổ sung / exploratory `[QA BỔ SUNG]`
(bảng 15 cột; không tính phủ)

## Ma trận Quy tắc / AC / Ngoại lệ → case của part
| Mục (AC / Quy tắc / Ngoại lệ / PU / TB) | Case nhóm A | Case nhóm B | Ghi chú (Chờ Q / GA áp) |
(Chỉ liệt kê các mục SỞ HỮU của part ở bảng mục 3; mỗi mục ≥ 1 case nhóm A không Chờ toàn phần; mục chỉ có Chờ ghi rõ)

## Q / GA mới đề xuất
| Mã tạm | Trích | Hỏi | Ảnh hưởng case | QA tạm | Mức chặn |

## Thống kê part
| Tổng case | Nhóm A | Nhóm B | Chờ toàn phần | Chờ một phần | Blocked khi chạy (cần ADM-004 / fault-injection / seed) | Gate: data-integrity / cross-service-e2e / multi-tenant-isolation |
```

## 8. Bước gộp (orchestrator, sau khi 8 part xong)

Đếm lại bằng grep, không trùng ID; rà cặp trùng cùng màn / dữ liệu / Expected (giữ bản của part sở hữu; giữ biến thể khác màn / điều kiện); đánh số liên tục `[DGGD_NNN]` vào `wiki/qa/test-cases/ADM-003.md` + `_parts-ADM-003/ID-MAP.md`; đánh số chính thức Q mới / GA mới; cập nhật mục thống kê + bảng AC → case (39 / 39 AC, 14 Quy tắc, Ngoại lệ theo bước, PU-01, TB-01…TB-04); cập nhật `TP-ADM-003.md` (số case thực tế, status). Điểm cần rà trùng: P1 AC01 ↔ P2 QT14 (Lưới / Bảng); P2 hộp thoại xác nhận ↔ P3 AC12 (hành vi sau xác nhận); P3 AC26 vế PU-01 ↔ P5 (cô lập chủ DN); P4 AC19 ↔ P1 AC04 (nhật ký Tạo / Sửa); P6 AC03 ↔ P8 E2E gộp; P7 NL08 ↔ P2 / P4 điểm giao.
