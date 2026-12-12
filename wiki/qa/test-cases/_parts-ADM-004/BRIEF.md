# Brief chung cho writer Phase 3 — ADM-004 Cấp điểm GOni theo gói (run /qa-orchestrator 12/12/2026, đợt 2)

> File điều phối của orchestrator, không phải test case. Mỗi writer đọc file này + dòng part của mình trong bảng mục 3 + `TP-ADM-004.md` mục 1.3 và 3.2. **Viết tiếng Việt.**

## 1. Nguồn (chỉ đọc đúng các file này)

| Nguồn | Đường dẫn | Ghi chú |
|---|---|---|
| Brief orchestrator | `wiki/qa/features/ADM/_brief-orchestrator.md` | §3 quy tắc đọc, §4 quy ước case, §5 danh sách cấm, §7 symlink, §8 quyết định Hồng |
| Đặc tả (tiền tố trích `A004:`) | `wiki/qa/features/ADM/_src/A004.md` | **Đọc qua symlink ASCII này, KHÔNG đọc theo đường dẫn tiếng Việt trong `tailieu/`** (tên file lưu Unicode NFD → Read báo không tồn tại). Số dòng giống hệt file gốc → trích `A004:<dòng>` |
| Intake | `wiki/qa/intake/INTAKE-ADM-004.md` | Đ-01…Đ-22 (§4.1), vênh V-01…V-10 (§4.2), ảnh hưởng chéo X-01…X-08 (§4.3), môi trường (§5), black-box vs Dev (§6), regression R1–R7 (§7), Q-01…Q-20 (§8), GA-01…GA-16 (§9) |
| Plan | `wiki/qa/test-plans/TP-ADM-004.md` | mục 0 (quyết định Hồng), 1.3 (**bảng AC01…AC36 + ma trận chủ**), 1.4 (GA), **3.2 (BẢNG SEED ĐẦY ĐỦ + công cụ CT-* + mốc T\*)**, 4 (Entry / Exit) |
| Template + rule | `wiki/qa/test-cases/_template.md` + skill `qa-test-case-writing` (`qa-test-case-writing/skill.md` trong repo hoặc bản plugin) | 15 cột, nhóm A / B, Trace bắt buộc mỗi case, Expected theo bước |
| docs dùng chung (chỉ khi cần, trích `DOCnn:`) | `wiki/qa/features/ADM/_src/00-CHUAN-CHUNG.md … 08-CAU-HOI-CHO-DUYET.md` | Chỉ `05` (RB04–RB06), `07` (PU-01), `08` (CH-ADM-035…056). Nếu không mở được, **dùng số dòng đã có trong INTAKE** |
| Nguồn BA / dev | `_src/nguon/*.md` | **Không cần mở**: INTAKE đã trích (`NG-CD`, `NG-KC`, `NG-PH`) |
| ADM-002 / ADM-003 đã design xong | `wiki/qa/test-cases/ADM-002.md`, `ADM-003.md` | **Chỉ tham chiếu / grep khi cần biết ranh giới; KHÔNG đọc toàn bộ, KHÔNG lặp case** |

Mục 12 (`A004:575-582`) = **ngoài phạm vi → KHÔNG viết case**. Mục 8D / 9 = N/A (không contract API, không mã lỗi kỹ thuật — CH-CHUNG-002 chưa chốt). Phần 🔴 gạch ngang = đã bỏ, không viết case. Ba câu ⏳ (CH-ADM-054 / 055 / 056) → viết theo đề xuất BA, ghi "theo đề xuất ⏳" + Q.

**Số dòng spec dùng để trích (đã đối chiếu file):** Luồng chính `:107-113`; luồng phụ 1a `:117-122`, 1b `:123-127`, 1c `:128-132`, 1d `:133-137`, 1e `:138-145`, 1f `:146-155`, 3a `:156-159`; ngoại lệ trong luồng `:163-195`; Luồng phụ 01–06 `:224`, `:233-236`, `:246-247`, `:257-258`, `:268-269`, `:279-280`; **Ngoại lệ 01–08 `:288-295`**; **Quy tắc 01–10 `:305`, `:306`, `:307`, `:313`, `:314`, `:315`, `:316`, `:317`, `:318`, `:319`** (QT01–QT03, QT04–QT10); **Quy tắc 11–15 `:325-329`**; trạng thái `:341-345`; 8A `:368-377`; 8B `:385-394`; 8C `:404-407`; 10B `:441-449`; 10C `:453-455`; 10D / toast `:461-470`; 10E `:476-478`; 10H `:484-491`; PU-01 `:499-511`; AC01–AC36 `:518-524`, `:527-530`, `:533-535`, `:538-539`, `:542-547`, `:550-551`, `:554-555`, `:558-564`, `:567-569`; mục 15 `:609-613`; mục 16 `:621-626`.

## 2. Quyết định Hồng 12/12/2026 (TP mục 0)

1. **Shift-left Phase 2–3:** case phụ thuộc Q chặn → viết **đủ bước + dữ liệu**, Expected ghi `Chờ Q-nn` (kèm phần chắc chắn nếu có), Note "KHÔNG tính phủ". Q chặn toàn cục / rộng (Q-01…Q-10) → áp **GA** có điều kiện, **KHÔNG `Chờ` hàng loạt** — case tính phủ, Expected khẳng định theo GA.
2. **4 hard gate:** `data-integrity`, `security-test`, `cross-service-e2e`, `multi-tenant-isolation`. Case nhóm A thuộc gate ghi `Gate: <tên>` ở Note.
3. **Duyệt hết GA-01…GA-16:** case dùng GA ghi `GA-nn` ở **cột Trace (sau BR / AC)** + điều kiện áp **một dòng** ở Note. Expected viết như kết quả khẳng định; nhóm A nếu vế gốc có nguồn spec.
4. **Mã AC = AC01…AC36** (TP 1.3). Trace ghi `AC<nn>` (có thể kèm dòng: `AC08 (A004:527)`), kèm `Quy tắc nn` / `Ngoại lệ nn` / `LP0n` / `PU-01` / `TB-0n` / `GA-nn`. Nguồn trích ở Note: `A004:<dòng> "trích"`.

## 3. Bảng part (mỗi part một writer, một file)

**ID `[CDGG_NNN]` trong đúng dải của part, gán tuần tự từ đầu dải, chừa trống phần dư. Trần 55 case / part — vượt → dừng, báo orchestrator, KHÔNG tự đổi dải ID / không tự tách part.** Sau gộp orchestrator đánh liên tục `[CDGG_NNN]` + `ID-MAP.md`.

| Part | Tên | Dải ID | Ước | AC chủ | Quy tắc / luồng / Ngoại lệ chủ | Q / GA liên quan | File đầu ra |
|---|---|---|---|---|---|---|---|
| **P1** | Cấp khi mua | `CDGG_001–070` | 46–55 | AC01, AC02, AC03, AC04, AC05 | QT02, QT05, QT07 (mua), QT04 vế "bị thay bằng gói khác" qua mua, QT01 vế mua / 3a; Luồng chính 1–6; 3a nhánh mua; 10H-1, 10H-3; nhãn "Mua gói" | Q-01 → GA-01; Q-10 → GA-15; Q-05 → GA-10; Q-15 → GA-12 | `ADM-004-P1.md` |
| **P2** | Idempotent + atomic + gia hạn + hết hạn + trạng thái | `CDGG_071–140` | 46–55 | AC06, AC07, AC08, AC09, AC10 | QT04 (hết kỳ), QT06, QT08, QT01 vế hết hạn; LP01, LP02; NL01, NL08; 3a nhánh gia hạn; mục 7 (dòng → Chờ / Chờ → Hiệu lực / → Hết hạn); 10H-2, 10H-5; nhãn "Gia hạn", "Hết hạn"; mục 15 job + dồn 00:00 | Q-01 → GA-01; Q-04 → GA-05; Q-06 → GA-02; Q-07 → GA-16; Q-10 → GA-15 (V-08 race); GA-10 | `ADM-004-P2.md` |
| **P3** | Gói Miễn phí + phát hành / backfill | `CDGG_141–210` | 40–50 | AC12, AC13, AC14 | QT09, QT01 vế Free; LP03; mục 16 (backfill, rollback); nhãn "Điểm gói Miễn phí", "Đặt lại điểm gói Miễn phí" | Q-06 → GA-02; Q-08 → GA-06; Q-09 → GA-14; GA-10 | `ADM-004-P3.md` |
| **P4** | Mua thêm / bớt người + Đổi gói tay | `CDGG_211–280` | 46–55 | AC15, AC16, AC17, AC18 | QT10, QT11, QT07 ngoại lệ (cộng), QT04 vế đổi gói bật ô, QT01 vế thêm người / đổi gói; LP04, LP05; NL02 (1e3a); 3a nhánh đổi gói; 10C vế ô trong Đổi gói; 10H-4; QT14 vế Nhật ký đổi gói tay; nhãn "Thêm ‹n› người dùng", "Đổi gói ‹Tên› (quản trị viên)" | Q-02 → GA-04; Q-03 → GA-03; Q-04 → GA-05; Q-13 → GA-09; GA-13 | `ADM-004-P4.md` |
| **P5** | Điều chỉnh tay | `CDGG_281–350` | 46–55 | AC19, AC20, AC21, AC22, AC34 | QT12, QT01 vế điều chỉnh, QT14 vế Nhật ký điều chỉnh; LP06; NL02 (1f3a), NL04, NL05, NL07; 10C vế hộp thoại Điều chỉnh (N3, N7); nhãn "Điều chỉnh: ‹lý do›" | Q-11 → GA-08; Q-16; Q-19; GA-13 | `ADM-004-P5.md` |
| **P6** | Mục Điểm GOni + Lịch sử + quyền + giao dịch bất biến | `CDGG_351–420` | 44–55 | AC23, AC24 | QT14 vế giao dịch (đủ trường, `Số dư sau`, không sửa / xoá), QT15, 10B, 10E (N8), NL06 vế nút ẩn + Nhật ký *Yêu cầu ghi* (N13); 8A; 10H-6 | Q-13 → GA-09; Q-14; Q-15 → GA-12; Q-16 | `ADM-004-P6.md` |
| **P7** | Thông báo: PU-01 + toast + không thông báo | `CDGG_421–490` | 44–55 | AC11, AC27, AC28, AC29, AC30, AC31, AC32, AC33 | QT13; PU-01 (10I); NL03 (TB-01, TB-02); NL06 vế toast TB-03 + hộp thoại đóng; 10D; 10H-8 | Q-12 → GA-07; Q-17 → GA-11; GA-13; Q-19 | `ADM-004-P7.md` |
| **P8** | Xuyên nhóm | `CDGG_491–560` | 42–55 | AC25, AC26, AC35, AC36 | QT03; tổ hợp khoản chờ × sự kiện (Q-04); X-02 (ADM-003 → nhãn "Cập nhật điểm gói", Free không đổi mốc, PU-01 không gộp chéo); X-03 (nhãn "Dùng Goni"); 10H-7 (mua lẻ chuỗi); security đặc thù (lý do có thẻ markup) | Q-04 → GA-05; Q-12 → GA-07; Q-17 → GA-11; GA-10 | `ADM-004-P8.md` |
| **P9** | Hồi quy + a11y + exploratory + perf-smoke + E2E gộp | `CDGG_561–630` | 34–46 | (không sở hữu AC) | R1–R7; a11y; exploratory charter; perf-smoke (ĐO & GHI); E2E gộp (gate); ghi nhận X-04…X-06 (Q-18) | Q-06 → GA-02; GA-10; GA-12; GA-13 | `ADM-004-P9.md` |

Đủ 36 AC (5 + 5 + 3 + 4 + 5 + 2 + 8 + 4 + 0). Chi tiết kịch bản từng AC: **TP-ADM-004 mục 1.3 (bảng AC)**; ma trận Quy tắc / Ngoại lệ / 8B / 10x: TP 1.3 bảng thứ hai. **Mục tách theo bước / vế: part nào chủ vế nào đã ghi ở bảng trên — chỉ viết và tính phủ vế của mình; vế của part khác chỉ ghi Trace, không viết lại, không tham chiếu theo ID của part khác.**

**Gợi ý nội dung part** (không phải danh sách case):

- **P1:** công thức Điểm/người × số người dùng **đã mua** (3 × 1.000, 5 × 5.000; DN-MUA5 có 5 thành viên nhưng mua 3 → 3.000); cấp **đặt** không cộng dồn (DN-MUA2: "Hết hạn" −50 rồi "Mua gói" +1.000); số cũ = 0 không ghi "Hết hạn" (DN-MUA1); gói năm (AC03); 0 điểm (AC05: "Mua gói" 0 điểm, mua lẻ còn nguyên); đơn chờ thanh toán không cấp (AC02 / 10H-1); nâng / hạ cấp giữa kỳ (DN-MUA7); mục Điểm GOni hiện số dư + hạn + giao dịch sau khi mua (nhãn "Mua gói ‹Tên gói›"); không toast / chuông (chỉ ghi Trace — kiểm ở P7). Hạn theo GA-01 (11/01/2027).
- **P2:** AC06 gửi 2 lần / 2 sự kiện đồng thời (1 giao dịch "Mua gói"); đơn khác mã đều được cấp (DN-ID3); AC07 + lỗi giữa bước Hết hạn và Mua gói (DN-AT2) — `Blocked (Chờ Q-05)` khi thiếu CT-FAULT, Expected giữ nguyên; gia hạn sớm: 05/01 → 800 giữ tới 12/01 23:59, T-HK + 6 phút "Hết hạn" −800 + "Gia hạn" +3.000, hạn 12/02/2027 (DN-GH1, DN-GH3); gia hạn sau khi kỳ hết (DN-GH2); hết kỳ không gia hạn (DN-HET1), gói năm (DN-HET2), còn 0 (DN-HET7), dồn nhiều kỳ cùng ngày (DN-HET4…6); race 00:02 (DN-HET3 — assert số dư cuối, loại giao dịch đo & ghi, GA-15); mục 7 state-transition; 10H-2, 10H-5. Dung sai job theo GA-02 (nhóm A assert ở T-HK + 6 phút, **không** ngưỡng khác).
- **P3:** vào Free (AC12), đặt lại 30 ngày không cộng dồn (AC13: 50 → 200, hạn 08/02/2027), rơi về Free (AC14: 13/01 → 12/02), Free còn 0 / còn đủ, +30 ngày từ ngày vào gói, tác vụ định kỳ ngừng (Q-06(b) `Chờ`); **số / loại giao dịch lúc đặt lại = đo & ghi (GA-06)**; mục 16: backfill (DN-BF1 → 3.000; DN-BF2 → 200 + chu kỳ 30 ngày từ ngày phát hành) kiểm trên môi trường CT-REL; rollback "ngừng cấp + ngừng hết hạn, giữ lịch sử" ; DN-BF3…5 `Chờ Q-09`.
- **P4:** thêm người (AC15: +10.000 → 12.000, hạn không đổi, "Thêm 2 người dùng"; còn 29/30 và 1/30 ngày vẫn cộng đủ), bớt người (AC16), Điểm/người = 0; đổi gói tay: ô **mặc định tắt**, hiện chỉ khi người bấm có "Đổi gói doanh nghiệp" + "Điều chỉnh điểm GOni", ô tắt (AC17: giữ 400 + hạn, không giao dịch điểm — **[giả định Q-03: theo A004:268, :325, :542]**), ô bật (AC18: xem trước "Số dư điểm theo gói sẽ được đặt thành 3.000 điểm, hết hạn ngày 12/01/2027." → lưu: "Hết hạn" −400, "Đổi gói Mở rộng (quản trị viên)" +3.000), Huỷ / Esc / × không đổi gì, không toast, đổi sang Free / chính gói / số người tự nhập `Chờ Q-02`, tới hạn cũ hết hạn như thường (DN-DG8), ô ẩn với A2 (DN-DG7).
- **P5:** hộp thoại Điều chỉnh: mặc định **Cộng**, Số điểm **chỉ nhận chữ số**, Lý do nhiều dòng + bộ đếm 255, dòng xem trước "Số dư sau điều chỉnh: …", **không đóng khi bấm ra ngoài**, Huỷ / Esc / ×; AC19 (+500 "Bù lỗi": hạn không đổi, lịch sử "Điều chỉnh: Bù lỗi" +500 kèm email QTV, Nhật ký có dòng — chữ Nhật ký = đo & ghi Q-16, không toast); AC20 / AC21 / AC22 chữ lỗi nguyên văn tại chỗ + giữ dữ liệu; biên số điểm 0 / 1 / 1,5 / chữ / rất dài; lý do 254 / 255 / 256 (256 `Chờ Q-19(a)`); Trừ đúng bằng số dư (GA-08); chỉ tác động điểm theo gói, mua lẻ giữ (DN-DC5); AC34 bấm đôi; Ngoại lệ 07 khi số dư đổi lúc hộp thoại mở (DN-DC9).
- **P6:** mục Điểm GOni 4 trường (Số dư điểm theo gói · Hạn dùng · Gói · Số người dùng); 10B: 6 cột, sort Thời gian (mặc định mới nhất trên cùng), filter khoảng ngày + Loại nhiều lựa chọn, 20 dòng / trang (DN-LON / LON20 / LON21), "+3.000" xanh / "−800" đỏ **+ dấu**, rỗng "Chưa có giao dịch điểm nào." (DN-TRONG), lỗi "Không tải được lịch sử điểm." + **Thử lại** (DN-LOI); giao dịch đủ trường (loại, ± điểm, số dư sau, hạn, nguồn, lý do, thời gian), `Số dư sau` khớp cộng dồn, không UI sửa / xoá; quyền: ma trận A1…A6 × {mục, nút Điều chỉnh, ô Cộng điểm}; đổi vai trò có hiệu lực ở thao tác kế; NL06 vế nút ẩn + Nhật ký *Yêu cầu ghi* (`Chờ Q-13` cho chữ / contract). Không có thiết kế → chỉ kiểm chữ + hành vi.
- **P7:** PU-01 nguyên văn tiêu đề "Điểm GOni đã được điều chỉnh" + "‹Tên DN›: +500 điểm. Số dư hiện là 3.500 điểm."; 4 trạng thái chủ (DN-TB1…TB4); chuông + âm; bấm mở app.gopany.com/goni; gộp 5 phút (AC30: +500, −200 → "+300 điểm. Số dư hiện là 3.300 điểm."), biên 4:59 / 5:01; +500/−500 `Chờ Q-12(a)`; gửi cả ngoài giờ; toast TB-01 (DN-ER1) / TB-02 (DN-ER2) nguyên văn, mức Lỗi, tự tắt 8 giây, hộp thoại giữ dữ liệu; TB-03 khi mất quyền (A8 thu hồi A7), hộp thoại đóng; **AC11 + QT13: mua / gia hạn / hết hạn / Free / thêm người / đổi gói tay KHÔNG chuông, đẩy, toast** (DN-NT1…NT5); thành công không toast (GA-13). Chủ nhiều DN / bị khoá = `Chờ Q-12(c)`. Phía app chỉ PU-01 + bấm mở trang Goni (GA-11).
- **P8:** AC25 (DN-WA vs DN-WB: số dư / giao dịch / Nhật ký DN-WB giữ nguyên, chủ DN-WB không nhận PU-01); AC26 (Admin: 1 số dư theo workspace; phía app `Chờ ADM-006`); AC35 (DN-RC; Blocked nếu thiếu CT-SEED); **tổ hợp khoản chờ × sự kiện** (DN-CHO1…7, mỗi tổ hợp viết bước, Expected `Chờ Q-04`, "KHÔNG tính phủ"); AC36 + X-02 (DN-RB1…RB4: số dư đặt lại, nhãn "Cập nhật điểm gói CDGG-RB", khoản chờ giữ 3.000, Free giữ mốc, PU-01 không gộp chéo); nhãn "Dùng Goni" ‹Loại tác vụ› (DN-LON); 10H-7 chuỗi mua lẻ (DN-ML1); security: lý do chứa thẻ markup (mô tả bằng lời) hiển thị như chữ ở lịch sử + push.
- **P9:** **R1** hạn mức ChatGoni không đổi (DN-R1) · **R2** hộp thoại Đổi gói cũ (A2, DN-R2) · **R3** ADM-003 (trang chọn gói, đặt lại ghi vào lịch sử, tạo gói / sửa trường khác không đụng số dư — dùng G-RB) · **R4** ADM-002 (kỳ đang dùng khoá Số tháng) · **R5** luồng thanh toán (DN-R5) · **R6** Nhật ký + Vai trò quản trị hiện 2 quyền mới, vai trò hiện có không mất quyền (A8) · **R7** chi tiết doanh nghiệp còn nguyên (DN-QUY1); **a11y** (focus / Esc hộp thoại, nhãn Cộng / Trừ, lỗi tại chỗ gắn ô, bộ đếm, màu xanh / đỏ + dấu, bảng, toast, bàn phím — finding Usability); **exploratory** charter (ghi rõ trong Purpose; DN-EX1…4): bấm đôi / 2 tab, **phiên 1 (A1) + phiên 2 (A7)** cùng điều chỉnh, đổi vai trò giữa chừng, mua sát 00:00, sự kiện thanh toán lặp / đồng thời, điều chỉnh liên tục để gộp; **perf-smoke ĐO & GHI** (số dư cùng lúc màn thanh toán thành công, độ trễ job sau mốc, mở lịch sử DN-BIG, độ trễ PU-01) — nhóm B, không ngưỡng; **E2E gộp** (DN-E2E1, DN-E2E2; gate `cross-service-e2e`); ghi nhận Q-18 (X-04…X-06). Mọi case nhóm B của P9 ghi `Loại: QA bổ sung`.

## 4. Quy ước viết (từ brief orchestrator §4, §5, §7, §8 — Hồng đã chốt)

- **15 cột** theo `_template.md`: `Test Case ID | Purpose | Category | Trace BR | Precondition | Steps | Data | Expected Result | Round 1 | Round 2 | Round 3 | Error Code | Note | Date | Tester`. Round 1–3 = `Todo`.
- **Trace BR bắt buộc mỗi case** — định dạng `AC<nn> · Quy tắc nn · LP0n · Ngoại lệ nn · GA-nn` (chỉ liệt kê cái case thật sự verify; "liên quan" ghi trong ngoặc: `AC27 (liên quan)`). Case nhóm B: `N/A — QA bổ sung` hoặc `<mã> (liên quan)`.
- **Nhóm A (tính phủ)** = có chữ / số trong spec: AC, Quy tắc không có AC riêng, Ngoại lệ, PU-01 vế không AC, 10H, bất biến GA đã duyệt. **Quy tắc có trong mục 6 mà không có AC riêng → nhóm A, Expected khẳng định đúng chữ spec, Trace ghi "Quy tắc nn".** **Nhóm B (QA bổ sung)** chỉ cho phần phụ thuộc Q hoặc chỉ ĐO & GHI. Nhóm A **không** dùng `ĐO & GHI` ở kỳ vọng chính.
- **Expected Result đánh số theo bước của Steps** — mỗi dòng bắt đầu bằng số bước; bước không có gì kiểm thì bỏ số.
- **Chuỗi UI:** assert **nguyên văn** (trong dấu "…" của spec): lỗi Ngoại lệ 04 / 05 / 07 (`A004:291`, `:292`, `:294`), toast TB-01…03 (`A004:468-470`), xem trước Đổi gói (`:141`) và Điều chỉnh (`:148`), PU-01 (`:504-505`), rỗng / lỗi tải 10B (`:448-449`), nhãn 8B (`:385-394`). Chữ ngoài spec → chỉ nhóm B / `ĐO & GHI`.
- **Case phụ thuộc Q chưa chốt:** viết đủ bước / dữ liệu; Expected = phần chắc chắn + `Chờ Q-nn: <phần chưa nói>`; Note ghi "KHÔNG tính phủ". Case dựa GA: Trace có `GA-nn`, Note ghi điều kiện áp một dòng.
- **Cột Error Code để trống**; mã lỗi kỹ thuật chưa chốt (CH-CHUNG-002) → không bịa; chữ toast / lỗi hiển thị nằm trong Expected.
- **Thành công KHÔNG toast** (PC-SP-01, GA-13): mọi Expected bước lưu thành công (đổi gói, điều chỉnh) ghi "không hiện toast"; bản dev hiện còn toast → kỳ vọng đúng spec là không có.
- **Case tiêu hao** (số dư / giao dịch ghi mãi, không hoàn tác): cột Data ghi "dùng 1 lần"; Precondition ghi "reset seed (DN-…: gói, số người, số dư, hạn); ghi số dư trước"; Expected ghi **số dư cụ thể** + dòng giao dịch (loại, ± điểm, số dư sau, hạn, nguồn); Evidence: ảnh mục Điểm GOni + lịch sử trước / sau.
- **Case cần công cụ Dev:** viết Expected đầy đủ; Note ghi "cần CT-PAY / CT-CLOCK / CT-JOB / CT-FAULT / CT-VIEW / CT-SEED / CT-REL (Q-05)" — lúc chạy chưa có thì Result `Blocked`, không đổi Expected.
- **Note** (4 dòng theo template): `Ưu tiên: P1/P2/P3` · `Loại: Happy / Edge / Error / Security / Data-integrity / …` · `Nguồn: A004:<dòng> "trích"` · `Evidence: screenshot` + (nếu có) `Gate: data-integrity|security-test|cross-service-e2e|multi-tenant-isolation` + `GA-nn: <điều kiện>` + `Automation candidate` + `Chờ Q-nn` / `KHÔNG tính phủ`.
- **Một case một mục đích**; không gộp nhiều kết luận. Mỗi AC ≥ 1 case nhóm A không Chờ toàn phần.
- **Nền tảng:** Gopany Admin web desktop (Chrome mới nhất; 1 trình duyệt khác cho case hiển thị); chủ DN trên app khách (chỉ PU-01 + mở trang Goni). Đầu file part ghi khối `trình duyệt – OS – Admin build __ / App build __`.
- **Cấm đọc / nạp** (brief §5): skill `qa-testcase-mobile`; `wiki/qa/test-cases/ZALO-OTP-2.md`, `G032.md`, `NR-SUPPORT-01-S2.md`, mọi `_parts/EPIC-WS-US1-*.md`, `TP-G032.md`, `TP-EPIC-WS-US1.md`, `INTAKE-G032.md`, toàn bộ `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`, và **part của writer khác**. Không đọc `wiki/qa/test-cases/GONI-US3.md` / `GONI-US4.md` (chỉ orchestrator rà chéo). Case bảo mật (XSS / injection) mô tả bằng lời ("chuỗi có thẻ script / dấu ngoặc nhọn"), **KHÔNG viết payload nguyên dạng**.
- Không sửa file của feature khác; không git; không tự tạo `ADM-004.md` gộp.

## 5. BÀI HỌC ĐỢT 1 (ADM-002 + ADM-003, review 91 pass) — BẮT BUỘC áp

1. **Ghi GA-nn ở cột Trace BR.** Case dựa GA-nn phải ghi `GA-nn` **ở cột Trace BR** (kể cả khi GA chỉ được nhắc ở Note, kể cả khi GA chỉ là điều kiện thực thi). Lỗi lặp lại ở cả hai feature đợt 1. Trước khi nộp part: grep `GA-` trong cột Note → mọi dòng có GA ở Note phải có GA đó ở Trace.
2. **Nhãn giả định đúng mã.** **GA đã duyệt (GA-01…GA-16)** ≠ **GA mới** do writer đề xuất. Q / GA phát sinh ở Phase 3 dùng **mã tạm `Q-P<n>-nn` / `GA-P<n>-nn`** (n = số part); orchestrator đánh số chính thức khi gộp (**tiếp theo số cuối trong INTAKE-ADM-004: Q-21…, GA-17…**). Không dùng số Q-21+/GA-17+ trong part, không gán mã tạm cho điều đã có Q / GA ở intake. Cách ghi Note:
   - Case dựa GA **mới** mà làm **đổi kỳ vọng** → Note: "KHÔNG tính phủ (chờ duyệt GA-P<n>-nn)".
   - GA mới **chỉ là quy ước thực thi** (cách chạy, mốc giả lập, nhãn) → Note: "phủ có điều kiện (GA-P<n>-nn)".
3. **Không khẳng định ở nhóm A điều spec không nói.** Điều chỉ suy ra / đo được (độ trễ, thứ tự cùng thời điểm, số dòng giao dịch khi Free đặt lại, số mục chuông khi gộp, chữ dòng Nhật ký, giao dịch 0 điểm hiện "+0" hay "0") → chuyển **ĐO & GHI sang nhóm B**. **Không dùng ngưỡng đo kiểu "≤ N giây / ≤ N phút" ở nhóm A** (ngoại lệ duy nhất: dung sai job ≤ 5 phút của **GA-02**, ghi ở Trace `GA-02`; assert ở T-HK + 6 phút).
4. **Trích dẫn `A004:<dòng>` nguyên văn.** Chữ trong dấu "…" phải đúng ký tự spec; **lược thì dùng "…"**, không viết lại / dịch / làm gọn. Số dòng theo mục 1 (dòng thật của file).
5. **Data liệt kê đủ trường.** Cột Data ghi từng giá trị: tài khoản admin (A1…A8), DN-…, gói, số người, số dư, hạn, lý do (nguyên văn), số điểm, ngày giả lập (T0 / T-HK…). **Cấm viết "các trường khác hợp lệ" / "dữ liệu hợp lệ".** Mã seed phải có trong TP 3.2; cần mã mới → mục "Seed mới đề xuất" (mã tạm `S-P<n>-nn`) ở cuối file part.
6. **Hai câu spec mâu thuẫn → chọn một, gắn nhãn ở MỌI case dùng câu đó.** Mẫu nhãn: `[giả định Q-nn: theo A004:<dòng>]`. Cặp đã biết: **V-01 / Q-03** — QT04 `A004:313` / `:345` ("bị thay bằng gói khác" hết hạn) ↔ QT11 / LP05 / AC17 `A004:268`, `:325`, `:542` (ô tắt giữ nguyên) → **chọn QT11 / AC17**: mọi case đổi gói tay (kể cả case P2 nêu QT04 vế "thay gói") ghi `[giả định Q-03: theo A004:268, :325, :542]` ở Expected + Trace `GA-03`. Các cặp khác (V-04 Free "Hết hạn" lúc đặt lại; V-05 hai PU-01) → `[giả định Q-08: theo A004:130, :534]` / `[giả định Q-12: theo A004:506]`.
7. **Expected đánh số theo bước; Error Code để trống; security chỉ mô tả bằng lời, không payload thật; không nạp skill `qa-testcase-mobile`.**
8. **Rà trước khi nộp:** mỗi AC / Quy tắc / Ngoại lệ / luồng thuộc part có ≥ 1 case nhóm A **không Chờ toàn phần** trong bảng ma trận cuối file; không đưa vào part điều thuộc part khác; không tham chiếu ID part khác; đếm số case ≤ 55.

## 6. Dữ liệu test (ký hiệu — TP mục 3.2)

- **Gói:** G-FREE, G-CB, G-MR-T, G-NAM, G-TC, G-0D, G-RB, G-BF0 (tên thật `CDGG-<mã>`).
- **Admin:** A1 (X + Đ + G) · A2 (X + G) · A3 (chỉ X) · A4 (Đ + G, không X) · A5 (chỉ Đ) · A6 (không quyền) · A7 (đủ quyền, "phiên 2" / bị thu hồi) · A8 (quản lý vai trò). **Chủ DN** viết "chủ DN-TB1"… (không "chủ A1"). Đa phiên ghi "phiên 1 (A1) / phiên 2 (A7)".
- **DN:** bảng (d1)–(d9) TP 3.2 theo part; mỗi DN có trạng thái **trước** case, ghi "dùng 1 lần" / "chỉ đọc" / "tiêu hao nhẹ".
- **Công cụ:** CT-PAY, CT-CLOCK, CT-JOB, CT-FAULT, CT-VIEW, CT-SEED, CT-REL. **Mốc:** T0 (10:00 12/12/2026), T-GH (05/01/2027), T-HK (13/01/2027 00:00; assert +6 phút), T-F1 (09/01/2027), T-F2 (12/02/2027), T-NS (`Chờ Q-01`).
- **Số chuẩn theo spec:** AC01 3.000 / hạn 11/01/2027; AC04 50 → 1.000; AC08 800 → 3.000 / hạn 12/02/2027; AC09 +200; AC12 200 / hạn 09/01/2027; AC13 200 / hạn 08/02/2027; AC15 12.000; AC18 3.000 / hạn 12/01/2027; AC19 +500; AC20 (1.200); AC27 3.500; AC30 +300.
- **Multi-tenant (hard gate):** mọi case đổi số dư / thông báo đối chiếu **số dư + giao dịch + thông báo của DN khác** (DN-WB): không đổi, chủ DN-WB không nhận PU-01; nội dung PU-01 mang đúng tên + số DN mình; không dùng chung phiên giữa các chủ DN.

## 7. Cấu trúc file part (CHỈ các phần sau — không viết khối thông tin đầu file / Manual test / lịch sử; orchestrator gộp sau)

```
# ADM-004 — Part P<n>: <tên part>

> Khối thiết bị: <trình duyệt – OS – Admin build __ / App build __>
> Căn cứ cách hiểu ngắn (3–6 dòng): phạm vi part, GA đã áp, Q chặn.

## A. Case theo requirement
(Nhóm theo mục: **AC<nn> — <tên>** / **Quy tắc nn — …** / **LP0n — …** / **Ngoại lệ nn — …** / **PU-01 — …**; bảng 15 cột. Mục header = dòng in đậm đầu mỗi nhóm.)

## B. Case QA bổ sung / exploratory `[QA BỔ SUNG]`
(bảng 15 cột; không tính phủ)

## Ma trận Quy tắc / AC / Ngoại lệ → case của part
| Mục (AC / Quy tắc / LP / Ngoại lệ / PU / TB) | Case nhóm A | Case nhóm B | Ghi chú (Chờ Q / GA áp) |
(Chỉ liệt kê các mục SỞ HỮU của part ở bảng mục 3; mỗi mục ≥ 1 case nhóm A không Chờ toàn phần; mục chỉ có Chờ ghi rõ)

## Q / GA mới đề xuất
| Mã tạm (Q-P<n>-nn / GA-P<n>-nn) | Trích | Hỏi | Ảnh hưởng case | QA tạm | Mức chặn (CHẶN NHÓM / MỘT PHẦN / KHÔNG CHẶN) |

## Seed mới đề xuất
| Mã tạm (S-P<n>-nn) | Mô tả (gói · người dùng · số dư · hạn · chủ) | Dùng cho case | Lý do không dùng được seed có sẵn |

## Thống kê part
| Tổng case | Nhóm A | Nhóm B | Chờ toàn phần | Chờ một phần | Blocked khi chạy (cần CT-* / ADM-006) | Gate: data-integrity / security-test / cross-service-e2e / multi-tenant-isolation |
```

## 8. Bước gộp (orchestrator, sau khi 9 part xong)

Đếm lại bằng grep, không trùng ID; rà cặp trùng cùng màn / dữ liệu / Expected (giữ bản của part sở hữu; giữ biến thể khác màn / điều kiện); đánh số liên tục `[CDGG_NNN]` vào `wiki/qa/test-cases/ADM-004.md` + `_parts-ADM-004/ID-MAP.md`; **đánh số chính thức Q mới (Q-21+) / GA mới (GA-17+)** và thay mã tạm trong Trace / Note; merge "Seed mới đề xuất" vào `TP-ADM-004.md` mục 3.2; cập nhật mục thống kê + bảng AC → case (36 / 36 AC, 15 Quy tắc, LP01–06 + 3a, Ngoại lệ 01–08 theo bước / vế, PU-01, TB-01…03, 10H); cập nhật `TP-ADM-004.md` (số case thực tế, status). Điểm cần rà trùng: P1 AC04 nhãn ↔ P6 nhãn bảng; P2 AC09 ↔ P3 AC14 (rơi về Free); P4 AC18 ↔ P5 Nhật ký; P4 / P5 "không toast" ↔ P7 10D; P5 AC19 Nhật ký ↔ P6 QT14; P7 NL06 ↔ P6 N13; P8 AC25 ↔ P7 PU-01 cô lập chủ; P8 X-02 ↔ ADM-003 (không lặp case DGGD); P9 E2E gộp ↔ P1 / P7. Case có GA ở Note mà không có ở Trace → trả part sửa trước khi review.
