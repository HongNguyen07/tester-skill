# Brief chung cho writer Phase 3 — ADM-005 Cấu hình điểm GOni theo tác vụ (run /qa-orchestrator 12/12/2026, đợt 2)

> File điều phối của orchestrator, không phải test case. Mỗi writer đọc file này + dòng part của mình trong bảng mục 3 + `TP-ADM-005.md` mục 1.3 và 3.2. **Viết tiếng Việt.** Mã case `CHTV`, tiền tố trích `A005:`.

## 1. Nguồn (chỉ đọc đúng các file này)

| Nguồn | Đường dẫn | Ghi chú |
|---|---|---|
| Brief orchestrator | `wiki/qa/features/ADM/_brief-orchestrator.md` | §3 quy tắc đọc, §4 quy ước case, §5 danh sách cấm, §7 symlink, §8 quyết định Hồng |
| Đặc tả (tiền tố `A005:`) | `wiki/qa/features/ADM/_src/A005.md` | **Đọc qua symlink ASCII này, KHÔNG đọc theo đường dẫn tiếng Việt trong `tailieu/`** (tên file lưu Unicode NFD → Read báo không tồn tại). Số dòng giống hệt file gốc → trích `A005:<dòng>`. Spec ngắn (482 dòng) — **đọc hết** |
| Intake | `wiki/qa/intake/INTAKE-ADM-005.md` | Đ-01…Đ-24 (cuối file), vế không AC (§2.3), ảnh hưởng chéo (§4), môi trường (§5), regression (§7), Q-01…Q-22 (§8), GA-01…GA-13 (§9), rủi ro (§10) |
| Plan | `wiki/qa/test-plans/TP-ADM-005.md` | mục 0 (quyết định Hồng), 1.3 (**bảng AC01…AC31 + ma trận chủ**), 1.4 (GA), **3.2 (BẢNG SEED ĐẦY ĐỦ)**, 4 (Entry / Exit) |
| Template + rule | `wiki/qa/test-cases/_template.md` + skill `qa-test-case-writing` (`qa-test-case-writing/skill.md` trong repo hoặc bản plugin) | 15 cột, nhóm A / B, Trace bắt buộc mỗi case, Expected theo bước |
| docs dùng chung (chỉ khi cần, trích `DOCnn:`) | `wiki/qa/features/ADM/_src/00-CHUAN-CHUNG.md … 08-CAU-HOI-CHO-DUYET.md` | Chỉ `01` (mục 8 quy ước chung, toast), `05` (ma trận CRUD / quyền), `07` (ma trận thông báo), `08` (CH-ADM-057…067). Không mở được → dùng số dòng đã có trong INTAKE |
| Nguồn BA | `_src/nguon/2026-12-12-Tra-loi-cau-hoi-Cau-hinh-iem-theo-tac-vu-thanhnt.md` | Chỉ khi cần căn cứ CH-ADM-057…067 (INTAKE đã trích) |

**Spec thuần nghiệp vụ:** mục 8D / 9 = N/A, **không có contract API**, mã lỗi kỹ thuật chưa chốt (CH-CHUNG-002) — chủ đích, không bịa. Spec **không có đoạn 🔴 / ⏳** → mọi chữ trong thân là hiện hành. **Ngoài phạm vi (KHÔNG viết case):** `A005:430-438` (giá mỗi điểm = ADM-007; logic trừ điểm / chặn hết điểm / bảng điểm trang Goni = ADM-006; thêm loại tác vụ; số điểm khác nhau theo gói; hẹn ngày áp dụng). **PC-SP-01:** thao tác thành công KHÔNG hiện toast (`A005:107`, `:340`, `:367`) — bản dev còn toast thì kỳ vọng đúng spec vẫn là không có.

## 2. Quyết định Hồng 12/12/2026 (TP mục 0)

1. **Shift-left Phase 2–3:** case phụ thuộc Q chặn → viết **đủ bước + dữ liệu**, Expected ghi `Chờ Q-nn` (kèm phần chắc chắn nếu có), Note "KHÔNG tính phủ". Q chặn rộng (Q-01…Q-06, Q-09…Q-12, Q-14, Q-20, Q-21) đã có **GA** → áp có điều kiện, **KHÔNG `Chờ` hàng loạt** — case tính phủ, Expected khẳng định theo GA.
2. **3 hard gate:** `data-integrity`, `security-test`, `cross-service-e2e`. Case nhóm A thuộc gate ghi `Gate: <tên>` ở Note. `multi-tenant-isolation` **không bật** (cấu hình toàn hệ thống).
3. **Duyệt hết GA-01…GA-13:** case dùng GA ghi `GA-nn` ở **cột Trace BR (sau BR / AC)** + điều kiện áp **một dòng** ở Note (nguồn: TP 1.4 / INTAKE §9). Expected viết như kết quả khẳng định; nhóm A nếu vế gốc có nguồn spec.
4. **Mã AC = AC01…AC31** (TP 1.3). Trace ghi `AC<nn>` (có thể kèm nhãn), kèm `Quy tắc nn` / `Ngoại lệ nn` / `TB-0n` / `GA-nn`. Nguồn trích ở Note: `A005:<dòng> "trích ngắn"`.

## 3. Bảng part (mỗi part một writer, một file)

**ID `[CHTV_NNN]` trong đúng dải của part, gán tuần tự từ đầu dải, chừa trống phần dư. Trần 55 case / part — vượt → dừng, báo orchestrator, KHÔNG tự đổi dải ID / không tự tách part.** Sau gộp orchestrator đánh liên tục + `ID-MAP.md`.

| Part | Tên | Dải ID part | Ước | AC chủ | Quy tắc chủ | Ngoại lệ (theo bước) · toast · luồng | Q / GA liên quan | File đầu ra |
|---|---|---|---|---|---|---|---|---|
| **P1** | Hiển thị + quy đổi tiền + dữ liệu ban đầu + lỗi tải | `CHTV_001–070` | 38–46 | AC01, AC02, AC03, AC04, AC28, AC29, AC31 | QT01 (+ 8B), QT04, QT07 | NL02 (2c) · nhánh 2b · bước 2 | Q-02 → GA-02; Q-09 → GA-07; Q-10 → GA-08; Q-21 → GA-13; Q-13; Q-16; Q-19 | `ADM-005-P1.md` |
| **P2** | Sửa và lưu + validation số điểm + nguyên tử | `CHTV_071–140` | 42–50 | AC05, AC06, AC12, AC13, AC14, AC15 | QT02, QT11 (nguyên tử + nút tắt khi không đổi), 10C | NL03, NL04, NL05 (5a–5c) · bước 3, 4–7 | Q-03 → GA-03; Q-04 → GA-04; Q-10 → GA-08; Q-11(d) → GA-09; Q-17 | `ADM-005-P2.md` |
| **P3** | Huỷ / rời trang + Nhật ký + Lưu đôi + mất mạng | `CHTV_141–210` | 38–46 | AC10, AC16, AC17, AC18, AC25 (vế Huỷ), AC26, AC30 | QT10, QT12 | NL07 (6b) · **TB-02** · nhánh 3a, 3b (Luồng phụ 02) | Q-05 → GA-05 (Lưu đôi); Q-11 → GA-09; Q-12 → GA-10; Q-15; Q-16 | `ADM-005-P3.md` |
| **P4** | Cùng sửa + Phân quyền R0–R5 + mất quyền | `CHTV_211–280` | 40–50 | AC19, AC20, AC21, AC22, AC23, AC24 | QT08, QT09 | NL01 (1a), NL06 (6a), NL08 (6c) · **TB-01, TB-03** · Luồng phụ 01 / nhánh 2a | Q-05 → GA-05; Q-06 → GA-06; Q-12 → GA-10; Q-13; Q-15; Q-22 | `ADM-005-P4.md` |
| **P5** | Áp dụng ngay / trừ điểm / không bù / khách (E2E chờ ADM-006) | `CHTV_281–350` | 26–34 | AC07, AC08, AC09, AC11, AC27 | QT03, QT05, QT06, 8C | — | Q-01 → GA-01; Q-14 → GA-11; Q-18; Q-07 / Q-08 (ghi nhận, tối đa 1 case) | `ADM-005-P5.md` |
| **P6** | Hồi quy R1-R8 + a11y + exploratory + perf-smoke + E2E gộp (gate) | `CHTV_351–420` | 26–34 | (không sở hữu AC) | (không sở hữu Quy tắc) | — | Q-20 → GA-12; Q-13; Q-15; Q-16; mọi GA (đối chiếu) | `ADM-005-P6.md` |

Đủ 31 AC (7 + 6 + 7 + 6 + 5 + 0). **AC25 tách vế:** vế "Huỷ thay đổi → không toast" = P3; vế "Lưu thành công → không toast" đã nằm trong AC06 (P2 ghi `AC25 (liên quan)`). Chi tiết kịch bản từng AC: **TP-ADM-005 mục 1.3 (bảng AC)**; ma trận Quy tắc / Ngoại lệ / toast / luồng: TP 1.3 bảng thứ hai. **Mục tách theo bước / vế: part nào chủ vế nào đã ghi ở bảng — chỉ viết và tính phủ vế của mình; vế của part khác chỉ ghi Trace `(liên quan)`, không viết lại, không tham chiếu theo ID của part khác.**

**Gợi ý nội dung part** (không phải danh sách case):

- **P1:** trang mở từ thanh bên (mục "Điểm GOni theo tác vụ" **ngay dưới Trừ tài nguyên**, `A005:302`); 4 dòng đúng thứ tự Chat · Bài đăng · Báo giá · Ảnh + đơn vị "mỗi câu trả lời / mỗi bài / mỗi báo giá / mỗi ảnh" (`A005:267-274`) + số điểm (CFG-STD) + mô tả đầu trang **nguyên văn** (`A005:100`) + ghi chú cuối trang (`A005:332`) + nút Huỷ thay đổi / Lưu **tắt**; "Cập nhật lần cuối" đúng lần lưu gần nhất (chạy **sau** AC29; trước lần lưu đầu → ĐO & GHI, GA-08); không có nút thêm / bỏ / đổi tên, tên tác vụ không sửa được, mở đường dẫn lạ không thêm được tác vụ (QT01, AC04, 8B); quy đổi (GIA-200: Chat 1 → "≈ 200 ₫", 5 → "≈ 1.000 ₫", Ảnh 10 → "≈ 2.000 ₫"; 0 → "Miễn phí"; quy đổi đổi **ngay khi gõ**; dấu chấm nghìn; số lớn không cắt chữ số; giá lẻ / giá 0 / giá bị bỏ / ô trống khi gõ → ĐO & GHI — GA-07); **chưa có giá** (GIA-0): không cột quy đổi + câu đầu trang nguyên văn (`A005:117`), vẫn sửa / lưu được (AC03, nhánh 2b); AC31 đổi giá khi trang mở (GIA-200 → GIA-500) → tải lại thấy tiền mới, số điểm không đổi; **AC29** môi trường sạch (ENV-SACH): 4 tác vụ = 1, Nhật ký chưa có dòng — chạy **đầu tiên, một lần**; lỗi tải trang (C2 / C1): "Không tải được cấu hình điểm GOni." + **Thử lại** → quay bước 2 (AC28); Nhật ký lỗi hệ thống không black-box → không case.
- **P2:** bước 3 (sửa Ảnh 10 → 15 → "≈ 3.000 ₫", "Đã sửa" chỉ dòng đó, nút Lưu + Huỷ thay đổi bật; gõ lại đúng số đã lưu → "Đã sửa" mất, nút tắt — GA-09 vế này); Lưu thành công (AC06: không toast, "Đã sửa" mất, "Cập nhật lần cuối" đổi theo mẫu `HH:mm dd/MM/yyyy` + email người lưu, nút tắt, tải lại trang số đã lưu còn — GA-08); **nguyên tử** (AC12: xoá trống Bài đăng + sửa đúng Ảnh → "Số điểm không được để trống.", không dòng nào lưu kể cả Ảnh; pairwise 1 sai + 3 đúng; nhiều ô sai cùng lúc → lỗi riêng từng ô; lỗi tại chỗ mất khi gõ lại; 10H không lưu từng dòng riêng lẻ); QT11 "bấm Lưu khi không có gì đổi: nút tắt"; **biên số điểm** theo bảng GT-*: 0 / 1 / 99999 / 100000 (AC15 lưu được) / 100001 / 2.147.483.647 (lưu được) / 2.147.483.648 (NL05 "Số điểm vượt giới hạn hệ thống. Vui lòng nhập số nhỏ hơn.") / số rất lớn (AC14); trống / khoảng trắng; âm / thập phân / chữ — gõ bàn phím (ô chỉ nhận chữ số) và **dán** (AC13: giữ chuỗi dán + báo lỗi **khi bấm Lưu** — GA-04; dán "1.000" / "007" / "1e3" / nhiều dòng → ĐO & GHI); dấu chấm nghìn khi rời ô (10C); đặt cả 4 = 0 (CFG-0ALL, Q-17 ghi nhận); chuỗi lạ (GT-SCRIPT, **lời**) không lưu / không chạy.
- **P3:** **Huỷ thay đổi** (AC16: sửa 2 dòng → Huỷ → về số đã lưu, không hỏi lại, "Đã sửa" + lỗi tại chỗ mất, nút tắt; AC25 vế Huỷ: không toast); **rời trang** (AC17: bấm mục khác ở thanh bên → hộp thoại "Bỏ thay đổi chưa lưu?" + "Số điểm bạn vừa sửa chưa được lưu." + **Ở lại** / **Bỏ thay đổi**; Ở lại giữ số đang sửa; Esc = Ở lại; Bỏ thay đổi → rời đúng đích đã bấm, không lưu, quay lại thấy số đã lưu; không thay đổi → không hỏi; gõ lại đúng số đã lưu → không hỏi; AC18 đóng tab / F5 → hộp thoại **của trình duyệt** (chữ không assert); Back / đổi URL / logo / breadcrumb / Đăng xuất / bấm nền / nút X → **ĐO & GHI**, GA-09; Note "theo đề xuất BA" — QT12 là đề xuất BA, `A005:244`); **Nhật ký** (AC10 / QT10: 1 dòng "Sửa Điểm GOni theo tác vụ" chỉ "Ảnh — 10 → 15"; 3 trong 4 tác vụ đổi → đúng 3 dòng bảng Thay đổi; tác vụ không đổi không ghi; mỗi lần lưu 1 dòng; người + giờ ≈; lưu thất bại / 1 dòng sai không ghi dòng; Trước · Sau lưu cứng; Đối tượng + định dạng số nghìn → ĐO & GHI — GA-10); **Lưu đôi** (AC30: 1 lần lưu + 1 dòng; TB-01 giả → finding, GA-05); **mất mạng khi Lưu** (AC26 / NL07 / TB-02: "Không lưu được cấu hình · Lỗi hệ thống. Vui lòng thử lại sau." mức Lỗi, tự tắt 8 giây, không nút, số đang sửa còn nguyên, số đang áp dụng không đổi; bật mạng + Lưu lại thành công — quay bước 4; Nhật ký lỗi hệ thống không black-box).
- **P4:** **cùng sửa** (AC19: phiên 1 = A1, phiên 2 = A2 cùng mở; A2 lưu Ảnh 15; A1 sửa Chat 2 → Lưu → TB-01 nguyên văn "Không lưu được cấu hình · Cấu hình đã được người khác thay đổi. Vui lòng tải lại." mức Cảnh báo, nút **Tải lại**, **không tự tắt** (còn sau 30 giây), Chat vẫn 1, Ảnh vẫn 15, số đang sửa giữ trên trang; AC20: Tải lại → Ảnh 15, Chat 1, hết "Đã sửa"; GA-05: cùng một tài khoản 2 tab cũng là "người khác"; sau TB-01 Lưu lại → vẫn TB-01; Huỷ sau TB-01 → ĐO & GHI; A1 không đổi gì thì không xung đột; không đè số của A2; Nhật ký chỉ có dòng của A2); **phân quyền** (ma trận R0–R5 theo TP 3.2(a): AC21 R0 / R5 không mục ở thanh bên, mở đường dẫn → "Không có quyền truy cập"; AC22 R1 → ô khoá, không nút Huỷ thay đổi / Lưu, dòng "Bạn chỉ có quyền xem cấu hình này.", vẫn thấy quy đổi + "Cập nhật lần cuối" (`A005:188`); R2 sửa / lưu; R3 → ĐO & GHI; R4 quyền cấu hình hệ thống **cũ** không vào được trang mới; 2 quyền mới đúng tên + nhóm "Gói và thanh toán", Cấu hình phải kèm Xem; VT-ADMIN-CU có quyền mới chưa → ĐO & GHI; **AC23** gỡ quyền Cấu hình bằng A8 khi A1 đang sửa → Lưu → TB-03 nguyên văn "Không thực hiện được thao tác · Không có quyền thực hiện. Vui lòng liên hệ quản trị viên." mức Lỗi, 8 giây, trang chuyển chỉ xem với số đang áp dụng, số không đổi; mất quyền Xem giữa chừng → ĐO & GHI; hệ thống chặn lưu thiếu quyền dù UI ẩn — kiểm qua AC23, API trực tiếp `Chờ Q-06 / Q-22`; Nhật ký truy cập / thao tác bị từ chối (NL01, NL08) assert **nếu xem được** — GA-10; AC24 cấu hình như nhau cho mọi workspace + A7 không xem / không sửa). Thông báo đầu trang + chỉ xem + chưa có giá cùng lúc → `Chờ Q-13` (kiểm từng thông báo riêng).
- **P5:** E2E trừ điểm — **chặn thực thi nếu chưa có ADM-006 / bản dev tương đương (GA-01 → `Blocked`, KHÔNG Fail / NA)**: AC07 (CFG-A15, khách tạo KQ-ANH-2 → trừ 30); QT03 từng loại (KQ-CHAT-1 = số điểm Chat; KQ-BAI-1; KQ-BG-1; KQ-ANH-4 = 4 × Ảnh; KQ-LOI không trừ `Chờ Q-01`); AC08 KQ-ANH-CHAM (trừ 10 / ảnh, cả lần tạo theo số lúc bắt đầu — GA-11, cần C5); AC09 KQ-ANH-TRUOC (lịch sử vẫn ghi 10, không bù, không hoàn; đổi cấu hình không đổi số dư / lịch sử — 8C); AC11 (CFG-C0: Chat 0 → khách chat không bị trừ; tác vụ khác vẫn trừ); QT05 áp dụng ngay cho kết quả sau lúc lưu (độ trễ ĐO & GHI — Q-18); QT07 vế "trước khi ADM-006 bật chưa trừ" (`A005:478`); **AC27** đổi số điểm → chủ DN-A / DN-B / DN-C không nhận chuông / push (profile riêng, thông báo = Cho phép); số điểm như nhau ở WS-A / WS-B / WS-C (gói khác nhau); trang Goni khách hiện số mới = ADM-006 → `Chờ Q-01 / Q-18`; Q-07 (lần chạy lịch Goni có trừ điểm Chat không) tối đa **1** case `Chờ Q-07`, KHÔNG tính phủ. Cần C5 / C7; case tiêu hao → ghi số dư + lịch sử trước / sau.
- **P6:** **R1** trang Trừ tài nguyên (cùng thanh bên, có nút Thêm loại — ADM-005 cố ý không có, `A005:362`) · **R2** thanh bên Cấu hình hệ thống (thêm 1 mục, đặt ngay dưới Trừ tài nguyên; thứ tự / ẩn theo quyền) · **R3** màn Vai trò quản trị (quyền cũ còn nguyên; quyền ADM-002 / ADM-004 vẫn hoạt động; vai trò sẵn có không tự có quyền mới — vế quyền mới thuộc P4) · **R4** Nhật ký hoạt động (dòng mới, lọc theo loại, bảng Thay đổi không hỏng với số lớn) · **R5** Goni khách (cách trừ cũ "mỗi lượt 1 điểm" khi ADM-006 bật) · **R6** trang Goni khách (khi ADM-006 có) · **R7** ADM-003 / ADM-004 (điểm gói; lịch sử "Dùng Goni") · **R8** toast chung (thành công không toast; lỗi 8 giây); quay lại bản cũ (ẩn mục, giữ số đã cấu hình — cần Dev, ghi nhận); trình duyệt thứ hai smoke (GA-12); **a11y** (nhãn ô, "Đã sửa" không chỉ bằng màu, lỗi gắn với ô, hộp thoại focus / Esc / trả focus, TB-01 bằng bàn phím, thứ tự Tab ô → Huỷ thay đổi → Lưu, nút khoá / tắt đọc được; finding Low / Medium); **exploratory** charter (ghi rõ trong Purpose, tối đa ~8): 2 tab cùng một tài khoản; Lưu đôi + mất mạng đúng lúc; sửa → đổi quyền ở tab khác → Lưu; Back / đổi URL / Đăng xuất giữa lúc có thay đổi (không lặp case P3); dán nhiều dạng số (lời); thu / phóng cửa sổ; Tải lại khi đang offline; sửa nhanh nhiều ô rồi Huỷ / Lưu; **perf-smoke** ĐO & GHI (mở trang, lưu — không ngưỡng, GA-12); **E2E gộp 1 ca đại diện** (gate `cross-service-e2e`): A1 lưu CFG-A15 (GIA-200) → khách DN-A tạo KQ-ANH-2 → số dư −30 + lịch sử "Dùng Goni" (C7) → Nhật ký (C9, A8) → chủ DN-A không nhận chuông / push → trang Goni khách hiện số mới (chờ ADM-006). Mọi case nhóm B của P6 ghi `Loại: QA bổ sung`.

## 4. Quy ước viết (từ brief orchestrator §4, §5, §7, §8 — Hồng đã chốt)

- **15 cột** theo `_template.md`: `Test Case ID | Purpose | Category | Trace BR | Precondition | Steps | Data | Expected Result | Round 1 | Round 2 | Round 3 | Error Code | Note | Date | Tester`. Round 1–3 = `Todo`.
- **Trace BR bắt buộc mỗi case** — định dạng `AC<nn> · Quy tắc nn · Ngoại lệ nn · TB-0n · GA-nn` (chỉ liệt kê cái case thật sự verify; "liên quan" ghi trong ngoặc: `AC25 (liên quan)`). Case nhóm B: `N/A — QA bổ sung` hoặc `<mã> (liên quan)`.
- **Nhóm A (tính phủ)** = có chữ / số trong spec: AC, Quy tắc không có AC riêng, Ngoại lệ, bất biến GA đã duyệt. **Quy tắc có trong mục 6 mà không có AC riêng → nhóm A, Expected khẳng định đúng chữ spec, Trace ghi "Quy tắc nn".** **Nhóm B (QA bổ sung)** chỉ cho phần phụ thuộc Q hoặc chỉ ĐO & GHI. Nhóm A **không** dùng `ĐO & GHI` ở kỳ vọng chính.
- **Expected Result đánh số theo bước của Steps** — mỗi dòng bắt đầu bằng số bước; bước không có gì kiểm thì bỏ số.
- **Chuỗi UI:** assert **nguyên văn** (trong dấu "…" của spec): mô tả đầu trang (`A005:100`), 3 lỗi tại chỗ (`A005:143`, `:146`, `:149`), câu chưa có giá (`A005:117`), "Bạn chỉ có quyền xem cấu hình này." (`A005:113`), hộp thoại rời trang (`A005:125`), "Không tải được cấu hình điểm GOni." + **Thử lại** (`A005:140`), TB-01 / TB-02 / TB-03 (`A005:347-349`), ghi chú cuối trang (`A005:332`), nhãn "Đã sửa", "Miễn phí", nút **Huỷ thay đổi** / **Lưu** / **Ở lại** / **Bỏ thay đổi** / **Tải lại**. Chữ ngoài spec → chỉ nhóm B / `ĐO & GHI`.
- **Case phụ thuộc Q chưa chốt:** viết đủ bước / dữ liệu; Expected = phần chắc chắn + `Chờ Q-nn: <phần chưa nói>`; Note ghi "KHÔNG tính phủ". Case dựa GA: Trace có `GA-nn`, Note ghi điều kiện áp một dòng.
- **Cột Error Code để trống**; mã lỗi kỹ thuật chưa chốt → không bịa; chữ toast / lỗi hiển thị nằm trong Expected.
- **Case ghi cấu hình = tiêu hao:** Precondition ghi "đặt lại CFG-STD trước khi chạy" (và sau khi chạy); cột Data ghi bộ CFG-* / giá trị GT-* dùng. Case trừ điểm (P5) tiêu hao số dư: Expected ghi **số dư cụ thể trước / sau**; Evidence: ảnh số dư + lịch sử điểm.
- **Case cần Dev / môi trường:** viết Expected đầy đủ; Note ghi "cần ADM-006 (Q-01)" / "cần Dev seed giá (GA-02)" / "cần C5 giữ tác vụ ảnh (GA-11)" / "cần ENV-SACH (GA-13)" — lúc chạy chưa có thì Result `Blocked`, không đổi Expected.
- **Note** (4 dòng theo template): `Ưu tiên: P1/P2/P3` · `Loại: Happy / Edge / Error / Security / Data-integrity / …` · `Nguồn: A005:<dòng> "trích ngắn"` · `Evidence: screenshot` + (nếu có) `Gate: data-integrity|security-test|cross-service-e2e` + `GA-nn: <điều kiện>` + `Automation candidate` (ca ổn định, GA-12) + `Chờ Q-nn` / `KHÔNG tính phủ`.
- **Một case một mục đích**; không gộp nhiều kết luận. Mỗi AC ≥ 1 case nhóm A không Chờ toàn phần.
- **Quy ước tên (TP 3.2):** **A1 / A2 / A3… = tài khoản admin**; chủ doanh nghiệp viết "chủ DN-A", "chủ DN-B", "chủ DN-C" (không "chủ A1"); đa phiên ghi **"phiên 1 / phiên 2"** (nêu tài khoản mỗi phiên). **Chỉ dùng mã seed có trong TP 3.2** (A1…A8, VT-*, CFG-*, GIA-*, GT-*, DN-A/B/C, WS-*, GOI-*, KQ-*, ENV-*, C1…C10) — cần mã mới thì ghi vào mục "Q / GA / seed mới đề xuất" của part.
- **Nền tảng:** Gopany Admin web desktop (`admin.gopany.test`; Chrome mới nhất; 1 trình duyệt khác cho smoke ở P6); app khách chỉ ở P5 / P6. Đầu file part ghi khối `trình duyệt – OS – Admin build __ / App build __`.
- **Cấm đọc / nạp** (brief orchestrator §5): skill `qa-testcase-mobile` (**KHÔNG nạp**); `wiki/qa/test-cases/ZALO-OTP-2.md`, `G032.md`, `NR-SUPPORT-01-S2.md`, mọi `_parts/EPIC-WS-US1-*.md`, `TP-G032.md`, `TP-EPIC-WS-US1.md`, `INTAKE-G032.md`, toàn bộ `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`, **part của writer khác**, và `wiki/qa/test-cases/GONI-US3.md` / `GONI-US4.md` (chỉ orchestrator rà chéo). Case bảo mật (XSS / injection) mô tả bằng lời ("chuỗi có thẻ script / dấu ngoặc nhọn"), **KHÔNG viết payload nguyên dạng**.
- Không sửa file của feature khác; không git; không tự tạo `ADM-005.md` gộp.

### 4.1 BÀI HỌC ĐỢT 1 (ADM-002 + ADM-003, review 91 pass) — BẮT BUỘC

Các lỗi lặp ở cả 2 feature đợt 1; reviewer sẽ soi từng điểm:

1. **Case dựa GA-nn phải ghi `GA-nn` ở cột Trace BR — kể cả khi GA chỉ được nhắc ở Note.** Thiếu mã GA ở Trace = lỗi truy vết (đã lặp ở cả 2 feature đợt 1). Rà lại cột Trace sau khi viết xong part.
2. **Nhãn giả định đúng mã:** GA **đã duyệt** (GA-01…GA-13 trong INTAKE §9) ≠ GA **mới**. GA / Q mới phát sinh trong lúc viết dùng **mã tạm `GA-P<n>-nn` / `Q-P<n>-nn`** (n = số part); orchestrator đánh số chính thức khi gộp (**Q-23+**, **GA-14+** — tiếp theo số cuối của INTAKE-ADM-005 là Q-22 và GA-13). Không dùng mã GA đã duyệt cho giả định mới, không tự đánh GA-14.
   - Case dựa GA **mới** mà làm **đổi kỳ vọng** → Note ghi **"KHÔNG tính phủ (chờ duyệt GA-P<n>-nn)"**.
   - GA mới chỉ là **quy ước thực thi** (cách chạy, không đổi kỳ vọng) → ghi rõ **"phủ có điều kiện"** (điều kiện nêu một dòng).
3. **Không khẳng định ở nhóm A điều spec không nói:** việc spec không viết (vd Cập nhật lần cuối trước lần lưu đầu, múi giờ, định dạng số nghìn trong Nhật ký, hành vi Huỷ sau TB-01, dán "1.000", Back / đổi URL / Đăng xuất) → chuyển phần **ĐO & GHI** sang nhóm B. **Không dùng ngưỡng đo kiểu "≤ N giây" ở nhóm A** (spec chỉ ghi "gần như tức thì", không số — mọi phép đo thời gian là ĐO & GHI, nhóm B).
4. **Trích dẫn `A005:<dòng>` nguyên văn;** lược bớt thì dùng "…" (không tự diễn đạt lại trong dấu ngoặc kép).
5. **Data liệt kê đủ trường** — viết rõ 4 giá trị Chat · Bài đăng · Báo giá · Ảnh (hoặc mã CFG-*), giá (GIA-*), tài khoản (A1…A8), DN; **không viết "các trường khác hợp lệ"** / "giá trị khác giữ nguyên" chung chung.
6. **Hai câu spec mâu thuẫn → chọn một, gắn nhãn `[giả định Q-nn: theo A005:<dòng>]` ở MỌI case dùng câu đó.** Các cặp đã biết (INTAKE §8 "Mâu thuẫn spec"): (a) ô "chỉ nhận chữ số" (`A005:329`) vs dán "-5" / "1.5" báo lỗi (`A005:394`) → chọn theo `A005:394` + GA-04 (báo khi Lưu), nhãn `[giả định Q-04: theo A005:394]`; (b) "Lưu là áp dụng ngay" + AC07 trừ điểm (`A005:386`) vs "chưa trừ điểm trước khi ADM-006 bật" (`A005:478`) → chọn theo `A005:386` khi môi trường có cơ chế trừ, nhãn `[giả định Q-01: theo A005:386]`; (c) câu "…giá ở **Điểm GOni mua lẻ**" (`A005:117`) trỏ mục chưa tồn tại → assert đúng chữ, không kiểm liên kết (Q-02).
7. **Expected đánh số theo bước; Error Code để trống; security chỉ mô tả bằng lời, không payload thật; không nạp skill `qa-testcase-mobile`.**

Ngoài ra (nhắc lại từ đợt 1): thành công **không toast** (PC-SP-01) ghi tường minh ở mọi Expected bước Lưu / Huỷ; hộp thoại rời trang là **đề xuất BA** → Note "theo đề xuất BA".

## 5. Q mới / GA mới do writer đề xuất

- Dùng **Q-01…Q-22 và GA-01…GA-13 đã có**; không đánh lại số, không hỏi lại điều INTAKE đã hỏi.
- **Q mới** (spec chưa nói, không thuộc Q-01…Q-22) ghi **mã tạm `Q-P<n>-nn`** (vd `Q-P4-01`) ở cuối file part: trích dòng spec, hỏi gì, ảnh hưởng case nào, **QA tạm**, mức chặn (CHẶN NHÓM / MỘT PHẦN / KHÔNG CHẶN). **GA mới** (nếu cần) mã tạm `GA-P<n>-nn` — **chưa tính phủ** tới khi orchestrator / Hồng duyệt (xem bài học 2). **Seed mới** (mã ngoài TP 3.2) ghi cùng bảng, orchestrator merge vào TP.

## 6. Dữ liệu test

Bảng seed đầy đủ ở **TP-ADM-005 mục 3.2** (a)–(g): admin A1…A8 + vai trò VT-*; cấu hình CFG-BD / STD / A15 / C0 / C2 / 100K / MAX / 0ALL; giá GIA-200 / 0 / 500 / BO / LE; giá trị nhập GT-*; DN-A / DN-B / DN-C + chủ + WS-* + GOI-*; kết quả KQ-*; ENV-SACH / ENV-GIA / ENV-OFFLINE; công cụ C1…C10. Mỗi part tự seed lại (không giả định part khác đã chạy). Số chuẩn: CFG-STD = Chat 1 · Bài đăng 5 · Báo giá 5 · Ảnh 10 (khớp `A005:100`); giá 200 ₫ → Chat "≈ 200 ₫", Bài đăng / Báo giá "≈ 1.000 ₫", Ảnh "≈ 2.000 ₫"; Ảnh 15 → "≈ 3.000 ₫"; 2 ảnh × 15 = 30 điểm.

## 7. Cấu trúc file part (CHỈ các phần sau — không viết khối thông tin đầu file / Manual test / lịch sử; orchestrator gộp sau)

```
# ADM-005 — Part P<n>: <tên part>

> Khối thiết bị: <trình duyệt – OS – Admin build __ / App build __>
> Căn cứ cách hiểu ngắn (3–6 dòng): phạm vi part, GA đã áp, Q chặn.

## A. Case theo requirement
(Nhóm theo mục: **AC<nn> — <tên>** / **Quy tắc nn — …** / **Ngoại lệ nn — …** / **TB-0n — …**; bảng 15 cột. Mục header = dòng in đậm đầu mỗi nhóm.)

## B. Case QA bổ sung / exploratory `[QA BỔ SUNG]`
(bảng 15 cột; không tính phủ)

## Ma trận Quy tắc / AC / Ngoại lệ → case của part
| Mục (AC / Quy tắc / Ngoại lệ / TB) | Case nhóm A | Case nhóm B | Ghi chú (Chờ Q / GA áp) |
(Chỉ liệt kê các mục SỞ HỮU của part ở bảng mục 3; mỗi mục ≥ 1 case nhóm A không Chờ toàn phần; mục chỉ có Chờ ghi rõ)

## Q / GA / seed mới đề xuất
| Mã tạm | Trích | Hỏi | Ảnh hưởng case | QA tạm | Mức chặn |

## Thống kê part
| Tổng case | Nhóm A | Nhóm B | Chờ toàn phần | Chờ một phần | Blocked khi chạy (cần ADM-006 / Dev seed / C5 / ENV-SACH) | Gate: data-integrity / security-test / cross-service-e2e |
```

## 8. Bước gộp (orchestrator, sau khi 6 part xong)

Đếm lại bằng grep, không trùng ID; rà cặp trùng cùng màn / dữ liệu / Expected (giữ bản của part sở hữu; giữ biến thể khác màn / điều kiện); đánh số liên tục `[CHTV_NNN]` vào `wiki/qa/test-cases/ADM-005.md` + `_parts-ADM-005/ID-MAP.md`; đánh số chính thức Q mới (**Q-23+**) / GA mới (**GA-14+**) và **soát cột Trace của mọi case dựa GA** (bài học 1); cập nhật mục thống kê + bảng AC → case (31 / 31 AC, 12 Quy tắc, Ngoại lệ theo bước, TB-01…TB-03); merge seed mới vào TP-ADM-005 mục 3.2; cập nhật `TP-ADM-005.md` (số case thực tế, status). Điểm cần rà trùng: P2 AC06 ↔ P3 AC25 (không toast Lưu vs Huỷ); P2 vế "Đã sửa mất khi gõ lại đúng số" ↔ P3 "rời trang không hỏi"; P3 AC30 Lưu đôi ↔ P4 cùng sửa (GA-05); P3 Nhật ký ↔ P4 Nhật ký từ chối; P4 AC23 ↔ P6 exploratory "đổi quyền ở tab khác"; P5 AC27 ↔ P6 E2E gộp; P3 Back / URL ↔ P6 exploratory; P1 AC02 ↔ P2 AC05 (quy đổi khi sửa).
