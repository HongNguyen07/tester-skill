# REVIEW-CR-DAN-ANH-SOAN-TIN (DAAN, Z03) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-CR-DAN-ANH-SOAN-TIN.md` + `wiki/qa/test-cases/CR-DAN-ANH-SOAN-TIN.md` (201 case = A 147 / B 54, mã DAAN, gộp từ 6 part, ID-MAP `wiki/qa/test-cases/_parts-CR-DAN-ANH-SOAN-TIN/ID-MAP.md`) + `wiki/qa/intake/INTAKE-CR-DAN-ANH-SOAN-TIN.md` (gồm mục "Q bổ sung từ Phase 3" Q-18…Q-31, `:333-352`). Nguồn: `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Điều chỉnh hành vi dán ảnh trực tiếp tại khu vực soạn tin.md` (273 dòng kể cả Change Log v1.0.2, tiền tố `ZDA:`).
- Mode: design · shift-left · loopIteration 0 · lane **high-risk**, hard gate `cross-service-e2e` (E2E-1…8) · reviewer: qa-reviewer · 2026-12-18 · read-only (không sửa case / TP / intake). Chuẩn chấm: brief `OUTLINE-1712/_brief-orchestrator.md` §4–§8, `wiki/SCORING.md` (kể cả quy tắc acCoverage 18/12), skill `qa-test-case-writing`. 12 mục "Planner TP" đã biết (ID-MAP `:289-303`) chỉ ghi nhận, không trừ điểm; mặc định đang áp / điểm Hồng quyết (GA-09 chưa duyệt, [090] AC-23, [181] tin gốc thu hồi, ranh giới 5 MB IMG-S47/S53, UI "theo thiết kế" Chờ Figma / CX review, Z08 chỉ ĐO & GHI, giữ AC-38/39/43 dù trùng CUMA_66–68, ND-20/30 phụ thuộc `TC-CR004-56`) không tính lỗi.
- Kết quả: **gate pass, total 94.00** (headline = đếm nghiêm, không AC nào bị loại khỏi mẫu số); 0 critical / high; **0 must-fix**; 4 should-fix; 12 nit.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 147/147 case A trace mã gốc có thật (CR-01/02, BR-01…22, AC-01…46, §4.2/§5.4/§6.x/§8); 3 case không có BR/AC ([140] §4.2, [146] §8, [147] §6.1) đúng skill §3; 0 no-such-ac; 0 out-of-spec đáng kể; GA dùng chỉ GA-01…08 đã duyệt, GA-09 = 0 chỗ (cả Trace / Expected / Note)
    attribution: 5      # ② 219 trích "…" gắn `ZDA:<dòng>` đối chiếu cat -n nguồn: khớp nguyên văn / lành tính (21 chênh = gạch ngang 1.580→2000, ghép ô bảng, rút gọn); 197/197 nhãn `ZDA:N (AC|BR-nn)` đúng dòng; G003 / G008 / G009 / G002 / CR-004 / CRCA / ZDD / ZRP / ESC trích khớp; mọi finding dưới đây gắn file:dòng
    contradiction: 5    # ⑤ 0 Expected trái nguồn; vế mơ hồ đều Chờ Q + KHÔNG tính phủ (A) hoặc ĐO & GHI (B); số / chuỗi tự tính lại (SB-*, ND-20 = 1979, ND-30 = 2969 → 1979 + 989, 666 / 1000 / 1100 ký tự "ệ", 25 → 24 → 25 ảnh) 0 lệch
    subtotal: 15
  quality:
    acCoverage: 5       # headline 46/46 AC, 22/22 BR, CR-01/02, §4.2, §5.3, §5.4, §6.1–§6.6, §8 có >= 1 case nhóm A KHÔNG Chờ. AC bị loại khỏi mẫu số: KHÔNG CÓ (mọi AC đều có case A không Chờ) -> đếm nghiêm cũng 46/46 = 100%
    caseCompleteness: 4 # Happy / Edge / Error đủ ở phần lớn AC; mỏng Edge: AC-08 (chỉ [036] + [037]), AC-33 ([097]), AC-45 (Enter, chưa Enter khi không còn gì để gửi); AC-30…36 không có Error riêng (lỗi gửi nằm ở AC-43). Trừ 1 vì cụm gần trùng SF-2
    defectQuality: n/a      # design
    automationStability: n/a  # chưa cấu hình automation
  total: 94.00          # 40*(15/15) + 60*(4.5/5) = 40.0 + 54.0
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # SF-1 cần Hồng chốt trước khi chạy thực thi; không cần loop-back
```

Ghi chú gate: không critical / high; ⑤ = 5; không finding thiếu evidence; total >= 85 → pass theo SCORING. **Hai số acCoverage (SCORING mục acCoverage):** headline = 100%, đếm nghiêm = 100% — trùng nhau, không lệch phía ngưỡng 85. Danh sách AC được loại khỏi mẫu số: không có (AC có vế Chờ vẫn còn case A khẳng định: AC-25 [023]; AC-29 [025][026]; AC-31 [094][095][098]; AC-43 [135][136]; AC-09 [042]–[046]).

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 201 hàng `[DAAN_nnn]` (001–201 liên tục, không trùng; A 001–147, B 148–201), 15 ô mỗi hàng; Round 1/2/3 = `Todo` 201/201, Error Code / Date / Tester trống 201/201; Expected bắt đầu bằng số bước và số đó có trong Steps (0 lệch); 0 "ĐO & GHI" ở nhóm A; 54/54 nhóm B có ĐO & GHI + "Ưu tiên" + "Loại: QA bổ sung" + "Lý do thêm"; 147/147 nhóm A có `Evidence:`; tham chiếu `[DAAN_nnn]` chéo: 0 trỏ hỏng |
| Thống kê (`:330-344`) | Khớp thực đếm: A Positive 84 / Negative 17 / Edge 36 / UI 10; B Negative 3 / Edge 35 / UI 10 (a11y 5) / Security 3 / Performance 3; Chờ A = 11 ([024][027][028][047][048][107][133][134][137][138][140]), Chờ B = 0; GA trong Trace: GA-01 ×1, GA-02 ×7, GA-03 ×21, GA-04 ×3, GA-05 ×8, GA-06 ×2, GA-07 ×3, GA-08 ×7 (A) khớp; quan sát phía Zalo: A 59 / B 19 (Note `e2e`) khớp |
| Ma trận BR / AC (`:346-440`) | Dựng lại từ cột Trace: 0 lệch ở mọi dòng BR / AC (2 "lệch" giả do chuỗi `ESC AC-02/03` của [145]) |
| Chờ ↔ "KHÔNG tính phủ" | 11/11 case A Chờ có `❓` + "KHÔNG tính phủ" + đủ bước / dữ liệu; Q chặn nhóm Q-01 ×1, Q-02 ×2, Q-03 ×2, Q-04 ×2, Q-05 ×2, Q-10 ×2 (xem SF-1 cho Q-10); không Q nào Chờ hàng loạt (11/147) |
| GA ↔ Trace | Script: mọi `GA-nn` nhắc ở Steps / Expected / Note đều có ở Trace (0 thiếu — lỗi hay gặp nhất đợt 1). GA-09: 0 chỗ. Đã quét Expected nhóm A: không có khẳng định trạng thái khu vực ảnh / ô soạn **sau gửi** (chỉ "trạng thái trả lời kết thúc" có chữ `ZDA:134` ở [114][119][121][143][144]) |
| Biên | 25 / 26 ảnh: [019] [020] [021] [022] (23 → 24 → 25 → chặn) [023]; 5 MB: IMG-S47 [024][025] / IMG-S53 [026][027]; 2000 bytes: SB-1999 [042], 2000 [043], 2001 [044], 2500 [044], 1995 + 12 byte [045], mỗi ảnh riêng [046], đa byte / xuống dòng Chờ Q-05 [047][048]; 8 / 9 ký tự thumbnail [054][055]; tách 2000: ND-20 = 1979 [131], ND-30 = 2969 [129][130][132] (chuỗi tách tại xuống dòng khớp CR-004 §1.4; mốc đúng 2000 / 2001 dựa smoke `TC-CR004-56`, nit N-10) |
| E2E-1…8 (`:441-456`) | Đủ 8 mục, mọi case trong bảng có quan sát hai phía trong Expected (Gopany + app Zalo): E2E-1 [093][094][096][097][099]–[104]; E2E-2 [095][108] (M1 / M2); E2E-3 [114]–[128]; E2E-4 [129]–[132] (+ [133][134] Chờ Q-04); E2E-5 [023] (+ [107] Chờ Q-01); E2E-6 [135][136] (+ [137][138] Chờ Q-10); E2E-7 [101]–[104]; E2E-8 [168] (B, ĐO & GHI số tin). [138] viết "ở cả hai phía" thay vì "Zalo" nhưng đủ. Sign-off: E2E-5 và E2E-6 còn vế Chờ (ghi cho executor) |
| Payload | 0 payload: [198] (thẻ script) và [199] (HTML / markdown) mô tả bằng lời, chuỗi nằm ở file nội bộ `MT-XSS.txt` / `MT-HTML.txt` (brief §5) |
| Số đã bị gạch | Không case nào viết cho "25 MB tổng" / "1.580 bytes": 1 chỗ nhắc "tổng 25 MB của G003" ở [140] (Chờ Q-02, hồi quy popup icon, không phải luồng dán) |
| Q ↔ case | Bảng Q-01…Q-31 (`:298-328`) khớp Note từng case; Q-19…Q-31 khớp 100% danh sách ID với intake `:339-352`; Q-18 ở intake không liệt kê ID (chấp nhận được) |

### Truy vết AC (nhóm A, không tính case Chờ)

| AC | Case | Lớp |
| --- | --- | --- |
| AC-01, 02 | [001]–[006] | Happy, Edge ([004] trùng file, [006] 4 loại ảnh); Error "dán không phải ảnh" ở B [193] (Q-30) |
| AC-03 | [088][089] | Happy (Lưu / Hủy); [064] nhánh popup |
| AC-04, 05, 06 | [029][030][033] · [049] · [050][031][032] | Happy, Edge ([033] dải cuộn) |
| AC-07 | [054][055][056] | Happy, Edge (đa byte có dấu), gửi |
| AC-08 | [036][037][052] | Happy, Edge (nút chuyển) — mỏng Edge |
| AC-09 | [042]–[046] (ASCII) · [047][048] Chờ Q-05 | Happy, Edge, Negative |
| AC-10…17 | [058]–[062] · [063][064] · [065]–[068] · [069][070] · [071][072] · [079][080] · [051][075][076] · [077][078] | Happy, Edge, Negative đủ |
| AC-18 | [039][040] | Happy, Negative |
| AC-19…22 | [013]–[018] | Happy, Edge, Negative |
| AC-23 | [090][091][092] | Happy, Edge (khác TK Zalo) — [090] chờ Hồng |
| AC-24 | [008][141][142] | Happy |
| AC-25…28 | [023] (+ [107] Chờ Q-01, [024] Chờ Q-02) · [019]–[022] | Happy, Edge, Negative |
| AC-29 | [025][026] · [027][028] Chờ Q-03 | Phủ một phần (đúng ma trận) |
| AC-30…36 | [093]–[104], biên [105] | Happy, Edge; không có Error riêng (lỗi gửi ở AC-43) |
| AC-37 | [108] | Happy (E2E-2) |
| AC-38…42 | [114]–[128] | Happy, Edge ([118] tin gốc là ảnh) |
| AC-43 | [135][136] · [137][138] Chờ Q-10 | Negative |
| AC-44, 45, 46 | [110][111] · [112][113] · [083]–[085] | Happy, Negative |

## 3. Ghi nhận các điểm orchestrator nêu

**(a) 201 vs ~261 "do gộp" — kiểm có sót vế không.** Không phải gộp: ID-MAP (`:5`) ghi bỏ 0 / chuyển 0 / mới 0; chênh do mỗi writer viết ít hơn ước của TP (P1 36 vs ~49, P2 34 vs ~52, P3 37 vs ~43, P4 34 vs ~50, P5 31 vs ~41, P6 29 vs ~26). Đối chiếu từng vế TP §7 với ma trận: không sót — mỗi BR / AC / mục §6.x / §8 / X-R / EX / PS / a11y ≤ 5 / perf ≤ 3 / security nhẹ đều có case; các vế "gộp vào case chức năng" (§6.2, §6.4 trong [031][033][057]; Q-05 gộp SB-1999 + xuống dòng vào [048]; thiếu MT-VN-SP đã chuyển sang [156]) đều giữ đủ Expected. Chỉ có hai vế mỏng, không phải sót: BR-03 vế "khi gửi kiểm ≤ 25" không dựng được qua UI (ma trận đã ghi "Phủ một phần"); AC-29 vế định dạng Chờ Q-03.

**(b) Trùng lặp (part gộp 0 bỏ — kiểm lại).** ID-MAP `:215-245` kết luận "mọi cặp có lý do riêng". Chạy lại difflib trên Expected + Steps (ngưỡng Expected ≥ 0,65): ≥ 30 cặp, phần lớn là biến thể có lý do (AC-34[2] / 35[2] / 36[2] = §5.3 hàng 6 / 8 / 10; [001] ↔ [002] file vs bitmap + cá nhân vs nhóm; [094] ↔ [112] click Gửi vs Enter; [123] ↔ [125] cá nhân vs nhóm). Còn một cụm tách theo "trigger" nhưng Expected gần như giống nhau → SF-2.

**(c) Seed + thứ tự chạy khả thi.** Seed cụ thể (không placeholder); 25-ảnh đủ IMG-01…30; ND-20 / ND-30 chuẩn bị file; TG-K2 gửi mới mỗi Round ([181]); ca ngắt kết nối [200] và EX-4 [201] cuối vòng; E2E cần K + M1 (và M2 cho [108][117]; K2 chỉ web) — khớp TP §5.1 + planner item #11. Việc phụ thuộc môi trường (ghi nhận, không trừ): [138] công cụ tiêm lỗi 1 ảnh (Dev), [200] TK quản trị workspace (planner item #4), [146] bản build trước CR, [095][108][109] M1 / M2 tắt-bật thông báo nhóm trên app Zalo, [106][172] hồ sơ Chrome NS-B.

**(d) Điểm Hồng quyết đã nêu** — [090] AC-23 (file `:141`, `:520`), [181] (`:261`, `:521`), GA-09 (`:519`): đúng là "CẦN Hồng quyết (chưa chốt)", không tự quyết; không tính lỗi.

## 4. Must-fix

Không có.

## 5. Should-fix

| # | Mức | Case · dòng | Vấn đề | Đề xuất (builder: qa-test-case-writer / qa-test-planner) |
| --- | --- | --- | --- | --- |
| SF-1 | medium (`missing evidence` về mức Q) | [DAAN_137] `:200`, [DAAN_138] `:201` (E2E-6); bảng Q `:307`; TP `:293`, `:346`, `:353`; intake `:197`, `:211`, `:220` | Hai case Chờ **Q-10**, nhưng intake §8 xếp Q-10 là **"Không chặn"** (`INTAKE:211`; tổng "5 chặn nhóm Q-01…Q-05, 12 không chặn" `INTAKE:220`; định nghĩa `INTAKE:197`: *chặn nhóm* = Chờ, *không chặn* = Expected theo chữ hoặc ĐO & GHI). TP tự mâu thuẫn: `TP:346` "giữ nguyên số và mức của intake (5 chặn nhóm)" nhưng `TP:293`, `:353` thêm Q-10 vào chặn nhóm; bảng Q của case ghi "Chặn nhóm … Mở (intake 17/12)" `:307` trong khi intake không ghi vậy. Q-10 trở thành Q chặn thứ 6 mà không có quyết định | Hồng chọn một: (a) nâng Q-10 thành chặn nhóm — sửa intake §8 `:211`, `:220` (6 chặn nhóm), TP `:346`, và bỏ chữ "(intake 17/12)" ở `:307`; hoặc (b) giữ intake — chuyển vế "lỗi trong cụm" của [137][138] sang ĐO & GHI (nhóm B, Note "KHÔNG tính phủ"), phần ảnh đơn đã khẳng định ở [135][136]. Không đổi acCoverage; E2E-6 vẫn phủ bởi [135][136] |
| SF-2 | low | [DAAN_058] `:101` ↔ [059] `:102` ↔ [061] `:104`; [075] `:121` ↔ [076] `:122`; ([074] `:120` ↔ [078] `:124`) | AC-10[1][2][3] tách 3 case chỉ khác thao tác đóng (Hủy / vùng tối / Esc), Expected giống ~0,95; trong khi AC-13 (cùng 4 cách đóng) được gộp vào 1 case [069] `:115`. [075] / [076] cùng tình huống "xóa hết mô tả đã lưu rồi đóng", chỉ khác Hủy+vùng tối vs Esc+icon. Brief §4 "không độn case"; ID-MAP "bỏ 0" chưa phản ánh cụm này | Gộp [059] + [061] vào [058] (3 vòng mở modal → nhập → đóng bằng Hủy / vùng tối / Esc, Expected theo bước như [069]); gộp [076] vào [075]; giữ [060] (2 ảnh, icon đóng) và [074] / [078] (khác điều kiện). Giảm 3 case, không mất vế AC-10[1][2][3]. Nếu Hồng muốn giữ tách theo trigger vì lớp overlay nhiều lớp, ghi lý do vào ID-MAP "Rà trùng" |
| SF-3 | low | Esc: [DAAN_061] `:104` b3–4, [069] `:115` b5–6, [072] `:118` b4–5, [076] `:122` b2–3, [080] `:127` | Các case A dùng Esc để đóng Modal rồi **khẳng định tiếp** trên cùng hội thoại (thumbnail IMG-10 còn, ô soạn vẫn ND-1, IMG-01 còn dải `MT-A-01`). Hiện trạng `ESC:7` thoát đoạn chat khi nhấn Esc (chỉ lightbox được sửa, `ESC:27` "không có lightbox giữ logic hiện tại") và Q-13 (`:310`) chưa chốt: nếu Esc thoát đoạn chat, bước quan sát sau đó fail oan hoặc đọc nhầm màn. Quy ước 15 (`:512`) mới nói "không khẳng định có thoát hay không", nhưng Steps chưa hướng dẫn xử lý | Thêm vào Steps sau mỗi bước Esc: "nếu hệ thống thoát về danh sách đoạn chat → ghi Actual, mở lại H-K (cùng phiên, GA-07) rồi mới quan sát"; Expected giữ nguyên (vế chỉ khẳng định modal / popup). Nhóm B [161] giữ ĐO |
| SF-4 | low | Quy ước 8 `:505` | Câu "Case modal / popup ([DAAN_029]–[DAAN_167]) không gửi tin (trừ [DAAN_056]) → lặp lại được" sai khoảng: [093]–[138] và [143]–[145] (A), [152] [155] [164]… (B) đều gửi thật, không khôi phục được; đoạn trên cùng mục lại liệt kê đúng. Executor đọc câu cuối có thể chạy lặp case gửi thật | Sửa thành "[DAAN_029]–[DAAN_092] (trừ [DAAN_056]) và [DAAN_156]–[DAAN_167] không gửi tin → lặp lại được"; ghi rõ [152] [155] chỉ gửi khi bước Enter / Gửi chạy |

## 6. Nit

| # | Vị trí | Nội dung |
| --- | --- | --- |
| N-1 | [021] `:55`, [023] `:57` Trace | Expected khẳng định "ND-1 là tin riêng trước ảnh" (BR-20 `ZDA:97`, đã trích ở Note) nhưng Trace chỉ AC-28 · BR-03 · BR-16 / AC-25 · BR-03 · BR-01 → thêm BR-20 vào Trace |
| N-2 | [138] `:201` Note | Trích gắn `ZDA:258` (AC-43) "Chỉ thử lại phần lỗi … không làm sai mô tả của ảnh": nửa sau là BR-22 `ZDA:99`, AC-43 ghi "Giữ đúng ảnh, mô tả và thông tin mention". [033] `:69` trích "modal của ảnh tương ứng" là rút gọn từ `ZDA:82` "Modal Nhập mô tả của ảnh tương ứng". Không đổi nghĩa |
| N-3 | [151] `:226`, [155] `:230`, [160] `:236` Note | Thiếu chữ "KHÔNG tính phủ" (51/54 case B có; Quy ước 18 `:515` đã nói toàn bộ nhóm B không tính phủ) |
| N-4 | [064] `:108` | Chuỗi gõ `[DAAN] P3 giu mention ` mang nhãn part cũ (đã giải thích ở ID-MAP `:271`). Đổi thành `[DAAN] giu mention` để executor khỏi hiểu nhầm |
| N-5 | [118] `:175` b2 | Khẳng định vùng trả lời (preview trong ô soạn) hiện nhãn "[Hình ảnh]"; `G009:233` BR05 chỉ nói quote trong khung chat, `G009:96` (preview) không nêu nhãn → giữ khẳng định ở b4 (khung chat), b2 chuyển ĐO & GHI |
| N-6 | [139] `:203`, [140] `:204` | Nhóm A cho luồng icon Gửi hình ảnh = ngoài phạm vi `ZDA:58` (brief §3 "Out of scope → không viết case"; TP chấp nhận "chỉ hồi quy vẫn popup"). [139] giữ được; [140] kiểm số liệu cũ của G003 (5 ảnh × 5 MB, 25 MB) toàn Chờ Q-02, không phải hành vi CR → cân nhắc chuyển sang B (ĐO & GHI, Q-02) |
| N-7 | [106] `:159` b3–4 | Phiên NS-B + F5 kiểm hiển thị cụm "không tách" sau tải lại: ngoài chữ `ZDA:196-198`, suy từ CRCA. Giữ, nhưng ghi ở Note "mở rộng theo §6.5 / CRCA:65" hoặc chuyển bước F5 sang B |
| N-8 | Bảng Q `:301` (Q-04) ↔ [134] `:196` | [134] (ND-20 = 1979 ≤ 2000) Chờ Q-04 dựa vào vế "hoặc > trần caption ảnh" (`INTAKE:205`) nhưng bảng Q của case rút gọn còn "> 2.000 ký tự" → thêm vế trần caption vào dòng Q-04 để [134] không bị đọc là Chờ nhầm |
| N-9 | [095] `:147`, [108] `:162` | Expected "M1 / M2 nhận thông báo nhắc tên, kể cả đang tắt thông báo nhóm" lấy từ `G008:228`, `G008:304` (push của Gopany cho người dùng Gopany; D2-2 Hồng đã khớp) nhưng người nhận là app Zalo native → thêm Note kiểu [143] "nếu hành vi khác → ghi nhận, báo BA, không kết luận fail" |
| N-10 | [129] `:191`, [130] `:192`, [132] `:194` | "tin 1 kết thúc ở DONG 20 (1979 ký tự)": tin 1 có hay không dấu xuống dòng cuối (1979 vs 1980) tuỳ cách hub cắt; mốc đúng 2000 / 2001 ký tự chỉ nằm ở smoke `CR-004.md:150`. Ghi chú "±1 ký tự xuống dòng cuối: chấp nhận" ở Expected b5 |
| N-11 | [010] `:40` | Expected "15 ảnh" có nhánh "thay bằng N nếu chưa vượt chiều rộng" — Expected phụ thuộc kích thước thumbnail (chưa có Figma). Dùng cách thu hẹp cửa sổ như [033] `:69` / [147] `:216` cho nhất quán |
| N-12 | TP (ngoài 12 mục planner đã biết) | §3 Công cụ `:52` thiếu **Notepad++** (Quy ước 3 "Đếm byte" dùng, 15 chỗ) và Console `window.innerWidth` ([147] b3); §3.3(d) `:155` **ND-5** không case nào dùng (xoá hoặc ghi "dự phòng"); `TP:346` mâu thuẫn `TP:293` / `:353` về Q-10 (SF-1) |

## 7. Ảnh hưởng chéo (đã ghi ở TP §8 / intake §11, đồng ý, không bổ sung)

`CR-CUM-ANH.md` CUMA_66–68 trùng kịch bản AC-38 / 39 / 43 (DAAN giữ, Note "tham chiếu, không tính trùng" ở [116][120][137]); `CRNR-DINH-DANG-SOAN-TIN` loại trừ khu vực ảnh → giao thoa chỉ ĐO & GHI ([185]–[187], Q-17); `CR-004` `TC-CR004-56` là Entry của ND-20 / ND-30; `G003:94`, `:268-269`, `:301` (25 MB, 5 ảnh) chưa cập nhật theo ZDA (Q-02); `G036:314` OOS01. Không sửa case cũ (brief §7).

## 8. Kết luận

Bám nguồn rất tốt: trace thật 147/147, trích dẫn đúng dòng và chữ, Expected tự tính lại 0 lệch, Chờ / GA / GA-09 xử lý đúng quy ước, biên 25 ảnh / 5 MB / 2000 bytes / ND-20 / ND-30 đủ, E2E-1…8 có quan sát hai phía, thống kê và 2 ma trận khớp thực đếm, 0 payload. Không có lỗi chặn gate. Cần Hồng chốt SF-1 (Q-10 có phải "chặn nhóm" không) trước khi chạy thực thi; SF-2 (gộp 3 case AC-10 / [075][076]), SF-3 (Esc có thoát đoạn chat), SF-4 (Quy ước 8) và nit vá cơ học bằng qa-test-case-writer; N-12 + 12 mục đã biết giao planner. Sau đó qa-wiki-logger ghi nhận, không cần re-review đầy đủ. Khi ghi `QA_COVERAGE_MATRIX.md`: cột "AC phủ %" theo số nghiêm = 100% (46/46); Chờ 11 case (Q-01 ×1, Q-02 ×2, Q-03 ×2, Q-04 ×2, Q-05 ×2, Q-10 ×2).

## Re-review loop 1 (18/12)

- Mode: design · shift-left · loopIteration 1 · re-review rút gọn · lane high-risk (hard gate `cross-service-e2e`) · reviewer: qa-reviewer · read-only (không sửa case / TP / intake / ID-MAP). Phạm vi: xác minh 4 SF + 12 N của loop 0 đã đóng đúng; phần mở rộng ngoài yêu cầu của writer ([DAAN_064] SF-3; [DAAN_109] [DAAN_117] [DAAN_119] [DAAN_120] [DAAN_136] N-9); Quy ước 8 mới ↔ Steps thực ↔ TP §3.5; TP (mọi `[DAAN_nnn]`, E2E-1…8, §5.2 Chờ = 11, Q-10, D2-2, §5.3). Điểm mặc định của orchestrator (SF-1 Q-10 không chặn toàn cục / chặn cục bộ [137][138]; SF-2 giữ tách; [140] giữ A; GA-09 chưa duyệt; [090]; [181]) là "CẦN Hồng quyết (chưa chốt)" — không tính lỗi.
- Kết quả: **gate pass, total 94.00** (headline = đếm nghiêm = 46/46 AC, không AC nào bị loại khỏi mẫu số); 0 critical / high; **0 must-fix**; 3 should-fix mới (SF-5, SF-6, SF-7 — đều sửa cơ học / nhãn, không đổi Expected nhóm A); 2 nit mới.

### 1. Trạng thái từng mục loop 0

| Mục | Trạng thái | Xác minh trên disk |
| --- | --- | --- |
| SF-1 (Q-10) | Đã đóng (theo mặc định orchestrator) | Q-10 nhất quán ở mọi dòng: intake `:211` "Không chặn", `:220` "5 chặn nhóm"; bảng Q của case `:307` ("Không chặn (intake) · chặn cục bộ [137][138] · CẦN Hồng quyết"); Note [DAAN_138] `:201`; mục "Điểm cần Hồng quyết" mục 5; TP `:289`, `:314`, `:340`, `:390`, `:411`, `:446`, `:484`. TP `:346` cũ ("giữ mức intake") không còn mâu thuẫn. Chờ Q-10 = 2 đúng ở Thống kê / TP §5.2 / ID-MAP |
| SF-2 (cụm AC-10) | Đã đóng (mặc định giữ tách) | [058] `:101`, [059] `:102`, [061] `:104`, [075] `:121`, [076] `:122` có dòng "Rà trùng (review SF-2)" nêu vế phân biệt (trigger H / V / E, dữ liệu) và "CẦN Hồng quyết (chưa chốt)"; TP §5.3 mục 5 khớp; không đổi ID / số case |
| SF-3 (Esc) | Đã đóng, có 1 lỗi nhỏ ở [064] (SF-6) | Steps [061] `:104` b3, [064] `:108` b6, [069] `:115` b5, [072] `:118` b4, [076] `:122` b2, [080] `:127` b3 đều có nhánh "nếu hệ thống thoát đoạn chat (Q-13, `ESC:7`): ghi Actual, mở lại … cùng phiên rồi quan sát tiếp"; Expected chỉ khẳng định vế modal / popup; Quy ước 15 `:512`, TP §5.2 `:315` liệt kê đúng 6 case |
| SF-4 (Quy ước 8) | Đã đóng | Script dựng lại từ Steps (201 case): hai tập "gửi thật" / "không gửi" của Quy ước 8 `:505` không giao nhau, hợp = 1…201, 0 thiếu; 0 case "không gửi" có bước click Gửi (các "nhấn Enter" ở [039][041][043][048][068][077][164][166] là Enter trong trường mô tả / điều hướng modal; [085] chỉ gửi nếu Fail đã ghi); 0 case "gửi thật" thiếu bước gửi ([056], [139], [140], [182] gửi qua nút / popup). TP §3.5 mục 2–3 (`:236-237`) khớp từng khoảng với Quy ước 8 |
| N-1 | Đã đóng | [021] `:55` Trace `AC-28 · BR-03 · BR-16 · BR-20`; [023] `:57` thêm BR-20; ma trận BR-20 khớp (script) |
| N-2 | Đã đóng | [138] `:201` Note tách `ZDA:258` (AC-43) và `ZDA:99` (BR-22); [033] `:69` Note `ZDA:82` "Modal Nhập mô tả của ảnh tương ứng" |
| N-3 | Đã đóng | [151] `:226`, [155] `:230`, [160] `:236` có "KHÔNG tính phủ"; script: 54/54 nhóm B có |
| N-4 | Đã đóng | [064] `:108` chuỗi `[DAAN] giu mention ` (TP `:170` khớp) |
| N-5 | Đã đóng | [118] `:175` b2 chuyển "không khẳng định nhãn, ghi Actual" (`G009:96`); nhãn "[Hình ảnh]" chỉ ở b4 (khung chat, `G009:233`) |
| N-6 | Mặc định giữ ([140] nhóm A) | Note [140] + "Điểm cần Hồng quyết" mục 7 + TP §5.3 mục 6 — chờ Hồng, không tính lỗi |
| N-7 | Đã đóng | [106] `:159` Note "mở rộng theo §6.5 `ZDA:196-198` / `CRCA:65` — không phải chữ riêng của ZDA" |
| N-8 | Đã đóng | Bảng Q dòng Q-04 `:301` thêm vế "> trần caption ảnh (`INTAKE:205`) — vì vậy [134] ND-20 = 1979 ≤ 2000 vẫn Chờ" |
| N-9 | Đóng ở Expected, còn lệch ở Note — xem SF-5 | [095] `:147`, [108] `:162`, [109] `:163`: Expected không còn khẳng định thông báo; Steps + Precondition có điều kiện quan sát (M1 tắt thông báo nhóm ở [095][109]; M1 / M2 ở màn danh sách ở [108]); Quy ước 16 `:513` |
| N-10 | Đã đóng | [129] `:191` b5, [130] `:192` b4, [132] `:194` b6: "±1 do dấu xuống dòng cuối tin 1 theo cách hub cắt — chấp nhận" |
| N-11 | Đóng một phần — xem N-13 | [010] `:40` đổi Precondition "cửa sổ 1366 × 768", bỏ nhánh "thay bằng N" |
| N-12 | Đã đóng | TP `:53` có Notepad++ + Console `window.innerWidth`; `:157` ND-5 "Dự phòng, chưa dùng"; Q-10 thống nhất (SF-1) |

### 2. Phần mở rộng của writer — đúng chữ nguồn, không mất vế AC

- **[DAAN_064]** (BR-13 · BR-02 · GA-05): Note trích `ZDA:90` (BR-13 "Giữ … nội dung soạn, @mention và trạng thái trả lời tin nhắn. Không gửi ảnh") và `ZDA:79` (BR-02) khớp nguyên văn (đã đọc lại `:79`, `:90`). Esc → popup theo `ZDA:89` (BR-12 "nhấn Esc … mở popup"). Expected b6–b8 khẳng định popup, đóng cả hai, tag mention + trích dẫn TG-M1 + icon X còn, không tin mới — đủ vế BR-13. Thêm nhánh Esc không đổi Expected. Lỗi nhỏ: SF-6.
- **Vế thông báo nhắc tên (hỏi riêng):** tài liệu nguồn Z03 **không có** dòng nào nói người được nhắc nhận thông báo (grep `ZDA:` "thông báo / nhắc tên" chỉ ra `:80` BR-03 gạch ngang — không liên quan mention); vế này chỉ nằm ở `G008:228`, `G008:304` (browser push của Gopany) và cách hiểu D2-2. AC-31 (`ZDA:246`), AC-37 (`ZDA:252`), BR-19 (`ZDA:96`), AC-32 (`ZDA:247`) chỉ cần "giữ đúng thành viên + chức năng mention, không nhân bản theo số ảnh, mô tả không tạo mention". Các vế đó còn đủ: [095] b5–b6 (tag highlight Gopany + dạng mention app Zalo của M1, một tin, không tin văn bản riêng), [108] b4–b5 (mention đúng 1 lần, không ảnh nào mang mention, hai thiết bị M1 / M2), [109] b4–b5 (chữ thường ở cả hai phía — vế "không tạo mention"), [117] b5, [119] b4, [120] b4, [136] b6–b7. Vế thông báo vẫn còn **ở dạng hợp lệ**: là bước quan sát + "ghi Actual" trong Steps nhóm A của [095] b5, [108] b4, [109] b4 (không khẳng định, không nằm trong ĐO & GHI nhóm B vì tài liệu không có chữ nguồn), kèm điều kiện thiết bị ở Precondition / TP §5.1 `:302`. Việc bỏ khẳng định "nhận thông báo kể cả khi tắt" khỏi Expected là **đúng chữ nguồn** (người nhận là app Zalo, không phải người dùng Gopany) — nhưng nó thu hẹp D2-2 mà Hồng đã khớp trong debate → SF-7 (điểm Hồng xác nhận) và lệch Note → SF-5.
- **[DAAN_109]** (BR-07 · BR-19 · AC-32): mô tả `@Hà Thu Trang xem mo ta` (tự đếm 23 ký tự) khớp "(tự đặt, 23 ký tự)"; Expected b4–b5 chữ thường ở cả hai phía bám `ZDA:84` (BR-07) và `ZDA:35`; không mất vế nào.
- **[DAAN_117] [DAAN_119] [DAAN_120] [DAAN_136]:** Expected không đổi hướng so với loại AC-38 / AC-39 / AC-43 (`ZDA:253`, `:254`, `:258`, `ZDA:98`, `:96`); chỉ phần Note thông báo thay đổi — xem SF-5.

### 3. Quy ước 8 mới và TP

- **Quy ước 8 ↔ Steps thực ↔ TP §3.5:** khớp (xem dòng SF-4 ở mục 1). Chú thích arithmetic TP `:236` "64 + 12 = 76 hàng" = 64 hàng [029]–[092] (gồm [056]) + 12 hàng [156]–[167], trong đó chỉ [056] gửi thật → 75 case không gửi — nhất quán với câu "trừ [DAAN_056]".
- **`[DAAN_nnn]` trong TP:** 135 ID phân biệt (307 lượt nhắc), 0 ID ngoài 1…201; đối chiếu từng lượt với tiêu đề case thật (script in tiêu đề cạnh ngữ cảnh): đúng nghĩa ở §3 Công cụ / Seed / §3.3 / §3.5 / §4 / §5.1 / §5.2 / §5.3 / §5.4 / §5.5 / §7 / §8 / §9; 6 hàng "`DAAN_101`–`DAAN_599`" ở §7 cột "Dải ID dành riêng (lịch sử)" là ID part cũ, đã gắn nhãn lịch sử và có cột "ID thực" kèm theo. Hai chỗ stale nhỏ — N-13.
- **E2E-1…8:** TP `:350-357` ↔ file case `:441-456` khớp ID cả 8 hàng (E2E-1 hàng 1–10 = [093][094][096][097][099]–[104], [095] ở E2E-2, [098] không thuộc bảng — là case biến thể ghi ở mục "Case khác có quan sát phía Zalo"); mọi case trong bảng đã được loop 0 xác nhận quan sát hai phía. Chỉ lệch cột "Người quan sát" ở E2E-6 (N-14).
- **§5.2 Chờ = 11:** Q-01 ×1 [107] · Q-02 ×2 [024][140] · Q-03 ×2 [027][028] · Q-04 ×2 [133][134] · Q-05 ×2 [047][048] · Q-10 ×2 [137][138] = 11; script từ case: Chờ A = [24, 27, 28, 47, 48, 107, 133, 134, 137, 138, 140], Chờ B = 0 — khớp TP `:314`, `:411`, `:446`, ID-MAP `:299` và Thống kê.
- **D2-2 ↔ case đã sửa:** Expected của 7 case ([095][108][109][117][119][120][136]) không khẳng định thông báo; TP `:246` + `:302` + `:351` đồng bộ với [095][108][109]. Lệch ở Note: SF-5.
- **§5.3 ĐÃ CHỐT / mặc định / CẦN Hồng quyết:** tách đúng ba nhóm; GA-09, [090], [181], SF-1 (Q-10), SF-2, [140] nằm ở "CẦN Hồng quyết (chưa chốt) — không biến thành quyết định" và mỗi mục nêu mặc định đang áp + có thể đảo; không điểm nào bị viết thành quyết định. Ngoại lệ: dòng "ĐÃ CHỐT (Hồng): cách hiểu D2-1…D2-3, D4-1" (`:331`) gộp luôn D2-2 bản đã sửa 18/12 (SF-7).
- **Máy:** `chk.py` → `rows 201, lientuc True, dup [], cho 11`, `err []`. Tự kiểm thêm: Thống kê khớp (A Positive 84 / Edge 36 / Negative 17 / UI 10; B Edge 35 / UI 10 / Security 3 / Negative 3 / Performance 3; GA-01…08 = 1 / 7 / 21 / 3 / 8 / 2 / 3 / 7; `e2e` A 59 / B 19); ma trận BR / AC dựng lại từ Trace = 0 lệch (2 "lệch" giả do chuỗi `ESC AC-02/03` ở [145], như loop 0); GA-09 = 0 chỗ; 0 "ĐO & GHI" ở nhóm A; 147/147 nhóm A có `Evidence:`; 54/54 nhóm B có "KHÔNG tính phủ"; 0 payload.

### 4. Score (loop 1)

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 147/147 case A trace mã gốc thật; phần mở rộng ([064], [109], [117][119][120][136]) bám ZDA:79/84/90/96/98/246/247/252/253/254/258; bỏ khẳng định "nhận thông báo" ở app Zalo là đúng chữ nguồn (không bịa requirement)
    attribution: 5      # ② mọi finding gắn file:dòng + verify on disk; trích ZDA đã đọc lại ở các dòng nêu
    contradiction: 5    # ⑤ 0 Expected trái nguồn; Q-10 / D2-2 / E2E / số Chờ nhất quán giữa case - TP - ID-MAP - intake. Lệch Note [117][119][136] (SF-5) chỉ ở phần Note, không đảo Expected
    subtotal: 15
  quality:
    acCoverage: 5       # headline = đếm nghiêm = 46/46 AC; AC bị loại khỏi mẫu số: KHÔNG CÓ
    caseCompleteness: 4 # như loop 0 (mỏng Edge AC-08, AC-33, AC-45; AC-30…36 không Error riêng)
    defectQuality: n/a
    automationStability: n/a
  total: 94.00          # 40*(15/15) + 60*(4.5/5)
  totalStrict: 94.00    # trùng headline
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # SF-5…SF-7 + N-13, N-14 vá cơ học bằng qa-test-case-writer / qa-test-planner, không cần re-review
```

### 5. Phát hiện mới

| # | Mức | Vị trí | Vấn đề | Đề xuất (builder) |
| --- | --- | --- | --- | --- |
| SF-5 | low | [DAAN_117] `:174`, [119] `:177`, [136] `:199` Note; [117] `:174`, [119] `:177`, [120] `:178`, [136] `:199` Steps; TP `:246`; Quy ước 16 `:513`; TP `:302` | (a) Ba Note còn chép nguyên cách hiểu cũ "Cách hiểu D2-2 / D2-3: mention còn là mention = tag highlight **+ người được nhắc nhận thông báo**", ngay trên dòng "Thông báo nhắc tên … chỉ ghi Actual, không khẳng định" → Note tự mâu thuẫn, executor có thể chấm Fail theo nửa trên. (b) Bốn Note [117][119][120][136] yêu cầu "ghi Actual" thông báo trên app Zalo của M1 / M2, nhưng Precondition đặt app M1 / M2 **đang mở sẵn trong nhóm** và Steps không có bước quan sát thông báo; Quy ước 16 và TP §5.1 `:302` chỉ nêu [095][108][109] cần thiết lập thiết bị — trong khi TP `:246` ghi D2-2 áp cho cả 7 case | qa-test-case-writer: bỏ cụm "+ người được nhắc nhận thông báo" ở 3 Note; với [117][119][120][136] bỏ dòng Note "Thông báo nhắc tên …" (giữ vế đó ở [095][108][109] nơi có Steps) hoặc thêm bước + điều kiện app ở màn danh sách và cập nhật Quy ước 16. qa-test-planner: TP `:246` ghi "áp cho [095][108][109]" cho khớp |
| SF-6 | low | [DAAN_064] `:108` Steps b6 | Case chạy ở **H-G** (nhóm, đang trả lời TG-M1) nhưng nhánh Esc ghi "mở lại **H-K** trong cùng phiên" (chép nguyên từ [061][069]…). TP `:315` đã ghi "mở lại H-K (hoặc H-G)". Thêm vào đó, nếu Esc thoát đoạn chat thì popup "Huỷ mô tả", vùng trả lời và nháp có thể mất → b7–b8 (bấm "Huỷ mô tả", so S-SOAN) không còn đối tượng | Sửa thành "mở lại H-G"; thêm "nếu popup / vùng trả lời / nháp không còn → ghi Actual, b7–b8 NA, báo Q-13, không kết luận fail" |
| SF-7 | medium (nhãn quyết định) | TP `:241` (tiêu đề §3.6 "Cách hiểu đã chốt … tái dùng, không đổi"), `:246` (D2-2 "Đã sửa 18/12 (coordinator)"), `:331` (§5.3 "ĐÃ CHỐT (Hồng): cách hiểu D2-1…D2-3, D4-1") | D2-2 gốc Hồng đã khớp trong debate gồm "người được nhắc nhận thông báo, kể cả tắt thông báo hội thoại" (G008:228). Bản 18/12 do coordinator thu hẹp (push của Gopany, phía app Zalo chỉ ghi Actual) — không có trong quyết định nào của Hồng ở brief §7 / §8. TP vẫn xếp D2-2 (bản đã sửa) vào "ĐÃ CHỐT (Hồng)" và tiêu đề §3.6 ghi "không đổi" → biến một thay đổi chưa được xác nhận thành quyết định đã chốt | qa-test-planner: tách D2-2 khỏi dòng ĐÃ CHỐT, đưa vào "Mặc định đang áp (Hồng chưa xác nhận)" hoặc "CẦN Hồng quyết"; sửa tiêu đề §3.6 thành "… (D2-2 đã thu hẹp 18/12, chờ Hồng xác nhận)". Không đổi acCoverage / Expected |
| N-13 | nit | [DAAN_010] `:40` Expected b2; Quy ước 1 `:490`; TP `:52`, `:176`; [033] `:69` | N-11 đóng một phần: [010] không còn nhánh "thay bằng N" nhưng Expected b2 vẫn khẳng định "các thumbnail cuối bị khuất ngoài chiều rộng" ở 1366 px (phụ thuộc kích thước thumbnail — chưa có Figma), Steps không có bước thu hẹp. Quy ước 1, TP `:52` ("thu hẹp nếu chưa vượt"), TP `:176` ("IMG-01…12 + thu hẹp cửa sổ → [033]") vẫn mô tả thu hẹp có điều kiện ở [010] / [033], nhưng cả hai Steps không có | Thêm bước thu hẹp tới 1024 px (như [147]) vào [010] / [033] hoặc sửa 3 chỗ mô tả cho khớp ("cuộn ngang nếu có"); b2 [010] viết "nếu 15 thumbnail vượt chiều rộng thì…" |
| N-14 | nit | TP `:355` (E2E-6) ↔ file case `:452` | Cột "Người quan sát": TP ghi "K", file case ghi "K, M1" ([136] quan sát M1) | TP sửa thành "K, M1" |

### 6. Điểm cần Hồng quyết (chưa chốt — không trừ điểm; đã nằm ở TP §5.3 / file case "Điểm cần Hồng quyết")

1. **SF-1 Q-10:** (a) nâng chặn nhóm (intake §8 thành 6 chặn nhóm) hay (b) chuyển vế "lỗi trong cụm" [137][138] sang ĐO & GHI nhóm B. Mặc định đang áp: không chặn toàn cục, chặn cục bộ [137][138].
2. **SF-2:** gộp [058]/[059]/[061] và [075]/[076] (−3 case) hay giữ tách (mặc định giữ).
3. **[DAAN_140]:** giữ nhóm A hay chuyển B (ĐO & GHI, Q-02) — chuyển làm dịch ID cả dải sau.
4. **GA-09** (sau gửi khu vực ảnh ẩn / ô soạn trống): chưa duyệt, không dùng; **[DAAN_090]** (chữ ô soạn khi chuyển hội thoại — khẳng định theo `ZDA:238` hay tách ĐO); **[DAAN_181]** (tách vế G009:234 thu hồi tin gốc thành case A?).
5. **Mới (SF-7): xác nhận thu hẹp D2-2** — "nhận thông báo nhắc tên kể cả khi tắt thông báo nhóm" (G008:228 / :304) không áp cho người nhận dùng app Zalo, chỉ ghi Actual. Đồng ý → sửa nhãn TP; không đồng ý → khôi phục vế khẳng định (rủi ro: khẳng định hành vi của app Zalo, ngoài chữ ZDA).

### 7. Kết luận loop 1

4 SF + 12 N của loop 0 đã đóng đúng trên disk (SF-1, SF-2, [140] giữ theo mặc định chờ Hồng); Quy ước 8 mới khớp Steps và TP §3.5; TP khớp case (135 ID đúng nghĩa, E2E-1…8, Chờ = 11, Q-10 thống nhất). Phần mở rộng của writer ([064] SF-3; N-9 cho [109][117][119][120][136]) đúng chữ nguồn và không làm mất vế AC nào; vế thông báo nhắc tên còn ở dạng "ghi Actual" hợp lệ ở [095][108][109]. Còn 3 should-fix (SF-5 Note lệch, SF-6 [064] sai hội thoại khi Esc, SF-7 nhãn D2-2 trong TP) và 2 nit — vá cơ học bằng qa-test-case-writer / qa-test-planner, không cần re-review; không chặn gate. Khi qa-wiki-logger ghi `QA_COVERAGE_MATRIX.md`: "AC phủ %" theo số nghiêm = 100% (46/46); Chờ 11 case (Q-01 ×1, Q-02 ×2, Q-03 ×2, Q-04 ×2, Q-05 ×2, Q-10 ×2).
