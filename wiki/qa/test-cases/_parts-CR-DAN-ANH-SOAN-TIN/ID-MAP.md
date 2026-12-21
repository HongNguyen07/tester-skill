# ID-MAP — CR-DAN-ANH-SOAN-TIN: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 18/12/2026 (qa-test-case-writer), run OUTLINE-1712 đợt 3, Z03. File gộp: `wiki/qa/test-cases/CR-DAN-ANH-SOAN-TIN.md`. File part `CR-DAN-ANH-SOAN-TIN-P1…P6.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part, cột "ID cũ" ghi không ngoặc để không nhầm với ID file gộp). Thứ tự đánh lại: nhóm A P1 → P6, rồi nhóm B P1 → P6, liên tục `[DAAN_001]`…`[DAAN_201]`. Mọi tham chiếu chéo ID trong Steps / Expected / Note (kể cả dạng "P2 [DAAN_132]", "thuộc P3", "E2E-8 thuộc P4") đã đổi sang ID mới.

Tổng: 201 dòng part (P1 28 A + 8 B; P2 29 A + 5 B; P3 30 A + 7 B; P4 26 A + 8 B; P5 25 A + 6 B; P6 9 A + 20 B) → **201 case (nhóm A 147, nhóm B 54)**, Chờ 11. Bỏ do trùng: **0**. Chuyển nhóm: **0**. Case mới: **0** (mọi BR / AC / mục §4.2, §5.3, §5.4, §6.1–§6.6, §8 đều đã có case nhóm A khẳng định — không có vế thiếu case để thêm).

Quy tắc rút gọn: nhóm A P1 `001–028` giữ số; P2 `101–129` → `029–057` (trừ 72); P3 `201–230` → `058–087` (trừ 143); P4 `301–326` → `088–113` (trừ 213); P5 `401–425` → `114–138` (trừ 287); P6 `501–509` → `139–147` (trừ 362). Nhóm B P1 `029–036` → `148–155` (+119); P2 `130–134` → `156–160` (+26); P3 `231–237` → `161–167` (trừ 70); P4 `327–334` → `168–175` (trừ 159); P5 `426–431` → `176–181` (trừ 250); P6 `510–529` → `182–201` (trừ 328).

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | DAAN_001 | [DAAN_001] | Ctrl+V một file ảnh tại ô soạn tin hội thoại cá nhân → thumbnail tại khu vực soạn tin, không popup Gửi Media, chưa gửi |
| P1 | A | DAAN_002 | [DAAN_002] | Ctrl+V ảnh chụp màn hình (bitmap trong clipboard) tại ô soạn tin hội thoại nhóm → thumbnail, không popup, chưa gửi |
| P1 | A | DAAN_003 | [DAAN_003] | Ctrl+V tiếp: ảnh mới thêm vào cuối danh sách, không thay ảnh đã có, số lượng ảnh cập nhật theo mỗi lần thêm |
| P1 | A | DAAN_004 | [DAAN_004] | Dán cùng một file ảnh hai lần → hai thumbnail riêng, không loại trùng |
| P1 | A | DAAN_005 | [DAAN_005] | Ảnh A đã lưu mô tả, dán tiếp B rồi C → thứ tự A, B, C; A giữ mô tả, B và C chưa có mô tả, chưa gửi |
| P1 | A | DAAN_006 | [DAAN_006] | Dán ảnh JPG dọc, JPG ngang, JPG vuông và PNG → đều vào danh sách đúng thứ tự, không báo lỗi |
| P1 | A | DAAN_007 | [DAAN_007] | Dán ảnh khi ô soạn đã có chữ (con trỏ ở cuối và ở giữa đoạn) → chữ giữ nguyên, ảnh xuống khu vực đính kèm |
| P1 | A | DAAN_008 | [DAAN_008] | Ctrl+V văn bản tại ô soạn → chèn chữ theo logic hiện tại, không popup Gửi Media, không thêm ảnh (cả khi đã có ảnh đính kèm) |
| P1 | A | DAAN_009 | [DAAN_009] | Khu vực ảnh đính kèm ẩn khi chưa dán; sau khi dán hiện bên dưới ô soạn với số lượng ảnh, thumbnail và nút chữ Xóa tất cả |
| P1 | A | DAAN_010 | [DAAN_010] | Nhiều ảnh vượt chiều rộng → thumbnail vẫn một hàng, khu vực cuộn ngang được tới ảnh cuối |
| P1 | A | DAAN_011 | [DAAN_011] | Icon chỉnh sửa và icon Xóa chỉ hiện khi hover đúng thumbnail, vẫn hiện khi con trỏ nằm trên icon, ẩn khi rời thumbnail |
| P1 | A | DAAN_012 | [DAAN_012] | Tooltip icon chỉnh sửa của ảnh chưa có mô tả là "Thêm mô tả", tooltip icon Xóa là "Xóa ảnh" |
| P1 | A | DAAN_013 | [DAAN_013] | Xóa ảnh giữa B trong A, B, C có mô tả → còn A, C đúng mô tả và thứ tự, 2 ảnh, giữ nội dung soạn, không mở modal |
| P1 | A | DAAN_014 | [DAAN_014] | Xóa một ảnh khi đang trả lời trong nhóm, ô soạn có chữ và mention → nội dung, mention, trạng thái trả lời giữ nguyên, không tự gửi |
| P1 | A | DAAN_015 | [DAAN_015] | Xóa ảnh cuối rồi ảnh đầu → ảnh còn lại giữ thứ tự; ảnh dán sau đó vào cuối danh sách |
| P1 | A | DAAN_016 | [DAAN_016] | Kéo thumbnail C đến trước A → thứ tự vẫn A, B, C, mô tả giữ đúng ảnh; gửi đi theo thứ tự A, B, C (cả phía Zalo) |
| P1 | A | DAAN_017 | [DAAN_017] | Xóa tất cả khi đang trả lời trong nhóm có chữ và mention → xóa hết ảnh + mô tả, ẩn khu vực, giữ nội dung, mention, trả lời; dán lại không còn mô tả cũ |
| P1 | A | DAAN_018 | [DAAN_018] | Ô soạn trống, xóa ảnh cuối cùng (icon Xóa) hoặc Xóa tất cả → ẩn khu vực ảnh, Enter / Gửi không tạo tin rỗng |
| P1 | A | DAAN_019 | [DAAN_019] | Đã có 25 ảnh qua 25 lần dán, dán thêm ảnh thứ 26 → chặn, thông báo giữa màn hình, giữ 25 ảnh; Xóa tất cả rồi dán lại được |
| P1 | A | DAAN_020 | [DAAN_020] | 25 ảnh có mô tả + nội dung soạn, dán thêm ảnh → chặn, giữ đúng mô tả và nội dung, không tự gửi |
| P1 | A | DAAN_021 | [DAAN_021] | Bị chặn ở ảnh 26 → xóa 1 ảnh còn 24, dán ảnh khác về 25 rồi gửi → đủ 25 ảnh đúng mô tả, nội dung soạn không mất / không trùng (cả phía Zalo) |
| P1 | A | DAAN_022 | [DAAN_022] | Từ 25 ảnh xóa 2 ảnh → dán lại được đúng 2 ảnh, ảnh dán thứ 3 bị chặn |
| P1 | A | DAAN_023 | [DAAN_023] | Gửi đúng 25 ảnh (3 ảnh có mô tả) kèm nội dung soạn → cho phép gửi, đủ 25 ảnh đúng thứ tự và mô tả, nội dung là tin riêng trước ảnh (cả phía Zalo) |
| P1 | A | DAAN_024 | [DAAN_024] | Gửi 25 ảnh mỗi ảnh 4.700.000 byte (tổng 117.500.000 byte) → cho phép gửi hay bị chặn theo tổng dung lượng |
| P1 | A | DAAN_025 | [DAAN_025] | Ảnh 4.700.000 byte (dưới giới hạn 5 MB từng ảnh) dán và gửi được như ảnh thường |
| P1 | A | DAAN_026 | [DAAN_026] | Đang có ảnh hợp lệ + nội dung, dán ảnh vượt 5 MB → bản nháp hợp lệ giữ nguyên, ảnh vượt dung lượng không được gửi |
| P1 | A | DAAN_027 | [DAAN_027] | Ảnh vượt 5 MB: bị từ chối lúc dán hay vào danh sách rồi chặn lúc gửi, thông báo, có chiếm chỗ trong 25 ảnh |
| P1 | A | DAAN_028 | [DAAN_028] | Dán ảnh GIF, WebP, SVG, BMP, HEIC khi đang có nháp hợp lệ → định dạng nào được nhận / báo lỗi; nháp hợp lệ giữ nguyên |
| P2 | A | DAAN_101 | [DAAN_029] | Click icon chỉnh sửa của ảnh B mở modal đúng B; ảnh đã có mô tả hiện nội dung đã lưu, ảnh chưa có để trống |
| P2 | A | DAAN_102 | [DAAN_030] | Click thẳng thumbnail (vùng ảnh hoặc dải mô tả, ngoài hai icon) mở modal của đúng ảnh đó |
| P2 | A | DAAN_103 | [DAAN_031] | Modal Nhập mô tả có đủ thành phần: tiêu đề, ảnh xem trước, danh sách ảnh đánh dấu ảnh đang chọn, placeholder, Lưu disable |
| P2 | A | DAAN_104 | [DAAN_032] | Ô soạn đang có chữ, mở modal ảnh chưa có mô tả: trường mô tả trống, không mang nội dung ô soạn sang; Lưu xong ô soạn vẫn nguyên |
| P2 | A | DAAN_105 | [DAAN_033] | Danh sách dài phải cuộn ngang: click thumbnail ảnh cuối mở modal đúng ảnh đó, danh sách trong modal đánh dấu đúng vị trí |
| P2 | A | DAAN_106 | [DAAN_034] | Ảnh đã có mô tả: mở bằng icon chỉnh sửa thấy nội dung đã lưu, sửa rồi Lưu cập nhật thumbnail và nội dung mở lại |
| P2 | A | DAAN_107 | [DAAN_035] | Cùng một file ảnh dán hai lần: mô tả chỉ gắn vào đúng bản ảnh được chọn, bản kia không bị nhận theo |
| P2 | A | DAAN_108 | [DAAN_036] | Sửa mô tả A, chuyển sang B sửa, quay lại A vẫn thấy nội dung vừa sửa; Lưu đúng A và B, C giữ nguyên |
| P2 | A | DAAN_109 | [DAAN_037] | Chuyển ảnh bằng nút trước / sau giữ tạm nội dung từng ảnh; đang đứng ở ảnh trống vẫn Lưu được thay đổi của ảnh khác |
| P2 | A | DAAN_110 | [DAAN_038] | Nút chuyển ảnh không chuyển khi không có ảnh trước (ảnh đầu), ảnh sau (ảnh cuối) hoặc khi chỉ có 1 ảnh |
| P2 | A | DAAN_111 | [DAAN_039] | Enter trong trường mô tả chỉ xuống dòng, không gửi tin, không đóng modal; Lưu giữ đủ hai dòng |
| P2 | A | DAAN_112 | [DAAN_040] | Gõ `@` + tên trong trường mô tả (hội thoại nhóm) không mở danh sách thành viên, không tạo mention, kể cả tên khớp thành viên |
| P2 | A | DAAN_113 | [DAAN_041] | Thay mô tả đã lưu bằng toàn khoảng trắng / xuống dòng rồi Lưu: coi là trống, gỡ mô tả, không lưu mô tả rỗng |
| P2 | A | DAAN_114 | [DAAN_042] | Nhập tới đúng 2000 bytes (1999 + 1 ký tự gõ) rồi Lưu: lưu đủ 2000 bytes vào đúng ảnh |
| P2 | A | DAAN_115 | [DAAN_043] | Trường đã đủ 2000 bytes: gõ, Enter, dán, chèn giữa đều không thêm ký tự; xóa 1 byte thì nhận lại đúng 1 ký tự |
| P2 | A | DAAN_116 | [DAAN_044] | Dán chuỗi dài hơn 2000 bytes vào trường trống chỉ nhận đúng 2000 bytes đầu |
| P2 | A | DAAN_117 | [DAAN_045] | Trường còn 5 byte, dán 12 byte: chỉ nhận 5 byte đầu, phần dư bị bỏ |
| P2 | A | DAAN_118 | [DAAN_046] | Giới hạn 2000 bytes tính riêng từng ảnh: ảnh A đủ 2000 bytes, ảnh B vẫn nhập được, ảnh C giữ nguyên |
| P2 | A | DAAN_119 | [DAAN_047] | Dán 1100 ký tự "ệ" (đa byte) vào trường trống: số ký tự được nhận phụ thuộc cách đếm bytes |
| P2 | A | DAAN_120 | [DAAN_048] | Trường còn 1 byte: xuống dòng và ký tự có dấu "ệ" có được nhận không |
| P2 | A | DAAN_121 | [DAAN_049] | Lưu mô tả mới cho ảnh chưa có mô tả: modal đóng, thumbnail hiện dải, ảnh khác giữ nguyên, không có gửi |
| P2 | A | DAAN_122 | [DAAN_050] | Nút Lưu disable khi ảnh chưa có mô tả chưa nhập gì (dù ảnh khác đã có mô tả lưu), enable ngay khi nhập ký tự đầu |
| P2 | A | DAAN_123 | [DAAN_051] | Xóa hết mô tả đã lưu rồi Lưu: gỡ mô tả, thumbnail mất dải, mở lại trường trống, ảnh khác giữ nguyên |
| P2 | A | DAAN_124 | [DAAN_052] | Một lần Lưu áp dụng cùng lúc thêm mới (A), sửa (B), gỡ (C) trong cùng lần mở modal; ảnh không chỉnh giữ nguyên |
| P2 | A | DAAN_125 | [DAAN_053] | Tooltip icon chỉnh sửa đổi "Thêm mô tả" → "Chỉnh sửa mô tả" sau khi Lưu mô tả, trở lại "Thêm mô tả" sau khi gỡ |
| P2 | A | DAAN_126 | [DAAN_054] | Mô tả 8 ký tự hiện đủ, 9 ký tự hiện 8 ký tự đầu + "…"; mở lại modal vẫn đủ 9 ký tự |
| P2 | A | DAAN_127 | [DAAN_055] | Rút gọn dải đếm theo ký tự với chữ có dấu nhiều byte: 8 ký tự có dấu hiện đủ, 10 ký tự hiện 8 ký tự đầu + "…" |
| P2 | A | DAAN_128 | [DAAN_056] | Gửi ảnh có mô tả 9 ký tự: tin đã gửi phía Gopany và phía Zalo dùng mô tả đầy đủ, không rút gọn như thumbnail |
| P2 | A | DAAN_129 | [DAAN_057] | Thumbnail có mô tả có dải nền tối ở cạnh dưới với chữ sáng; thumbnail chưa có mô tả không có dải (kể cả dải rỗng) |
| P3 | A | DAAN_201 | [DAAN_058] | Nhập mô tả mới chưa lưu rồi bấm Hủy → mở popup Huỷ mô tả, modal vẫn mở phía sau, nội dung chưa bị bỏ |
| P3 | A | DAAN_202 | [DAAN_059] | Sửa mô tả đã lưu thành nội dung khác rồi click vùng tối ngoài ảnh → mở popup Huỷ mô tả |
| P3 | A | DAAN_203 | [DAAN_060] | Hai ảnh cùng có mô tả chưa lưu, bấm icon đóng modal → mở popup, nội dung của cả hai ảnh chưa bị bỏ |
| P3 | A | DAAN_204 | [DAAN_061] | Mô tả mới chưa lưu, nhấn Esc → mở popup Huỷ mô tả, modal vẫn mở |
| P3 | A | DAAN_205 | [DAAN_062] | Gỡ mô tả đã lưu của A + nhập mô tả mới cho B → vẫn mở popup; Huỷ mô tả thì A giữ mô tả cũ, B không có mô tả |
| P3 | A | DAAN_206 | [DAAN_063] | Chỉnh A và B chưa lưu → Huỷ mô tả: bỏ cả hai thay đổi, đóng popup và modal, giữ mô tả đã lưu, ảnh, ô soạn, không gửi |
| P3 | A | DAAN_207 | [DAAN_064] | Nhóm, đang trả lời, ô soạn có mention: Huỷ mô tả giữ nguyên mention, nội dung và trạng thái trả lời, không gửi |
| P3 | A | DAAN_208 | [DAAN_065] | Bấm Quay lại: chỉ đóng popup, giữ nội dung đang chỉnh của từng ảnh; Lưu sau đó lưu đúng các nội dung đó |
| P3 | A | DAAN_209 | [DAAN_066] | Bấm icon Đóng của popup: chỉ đóng popup, giữ nội dung; sau đó xóa hết mô tả vừa nhập thì Hủy đóng modal không popup |
| P3 | A | DAAN_210 | [DAAN_067] | Nhấn Esc khi popup mở: chỉ đóng popup, modal và nội dung đang chỉnh của từng ảnh giữ nguyên |
| P3 | A | DAAN_211 | [DAAN_068] | Mô tả dài 2000 bytes và mô tả nhiều dòng đi qua popup → Quay lại vẫn còn đủ, không mất ký tự / xuống dòng |
| P3 | A | DAAN_212 | [DAAN_069] | Ảnh chưa có mô tả, chưa nhập gì: cả 4 cách đóng (Hủy, vùng tối, icon đóng, Esc) đều đóng modal không popup, giữ ảnh và ô soạn |
| P3 | A | DAAN_213 | [DAAN_070] | Mở modal ở ảnh chưa có mô tả, chuyển xem ảnh đã có mô tả nhưng không sửa → Hủy đóng ngay, không popup |
| P3 | A | DAAN_214 | [DAAN_071] | Nhập rồi xóa hết mô tả: nút Lưu disable; Hủy và vùng tối đều đóng ngay, không popup, giữ ảnh |
| P3 | A | DAAN_215 | [DAAN_072] | Hai ảnh đều nhập rồi xóa hết (chuyển bằng nút chuyển ảnh): Lưu disable, Esc đóng không popup |
| P3 | A | DAAN_216 | [DAAN_073] | Sửa mô tả đã lưu rồi đưa về đúng giá trị đã lưu → Hủy / vùng tối đóng không popup, mô tả giữ nguyên |
| P3 | A | DAAN_217 | [DAAN_074] | Chỉ xóa hết mô tả đã lưu của A, ảnh B nhập rồi xóa hết → Hủy không popup, A giữ mô tả đã lưu |
| P3 | A | DAAN_218 | [DAAN_075] | Xóa hết mô tả đã lưu rồi Hủy / vùng tối → đóng không popup, không áp dụng gỡ, mô tả cũ giữ nguyên |
| P3 | A | DAAN_219 | [DAAN_076] | Xóa hết mô tả đã lưu rồi đóng bằng Esc / icon đóng modal → không popup, mô tả cũ giữ nguyên |
| P3 | A | DAAN_220 | [DAAN_077] | Mô tả chỉ gồm khoảng trắng / xuống dòng: Lưu disable, Hủy / vùng tối đóng không popup, không tạo mô tả rỗng |
| P3 | A | DAAN_221 | [DAAN_078] | Thay mô tả đã lưu bằng chuỗi chỉ khoảng trắng → coi là xóa hết, Hủy đóng không popup, mô tả cũ giữ nguyên |
| P3 | A | DAAN_222 | [DAAN_079] | A có mô tả mới chưa lưu, đang đứng ở B trống: Hủy và vùng tối vẫn mở popup; Lưu vẫn lưu được mô tả của A |
| P3 | A | DAAN_223 | [DAAN_080] | Chuyển ảnh bằng nút chuyển ảnh sang ảnh trống, rồi Esc / icon đóng modal → vẫn mở popup vì ảnh đầu còn mô tả vừa nhập |
| P3 | A | DAAN_224 | [DAAN_081] | Modal chưa có thay đổi: click trường nhập, ảnh đang chọn, thumbnail, nút chuyển ảnh không bị tính là click vùng tối, modal không đóng |
| P3 | A | DAAN_225 | [DAAN_082] | Có mô tả chưa lưu: click trường nhập, ảnh đang chọn, thumbnail, nút chuyển ảnh không mở popup Huỷ mô tả, nội dung giữ nguyên |
| P3 | A | DAAN_226 | [DAAN_083] | Popup đang mở: click vùng ảnh, thumbnail, nút Lưu của modal phía sau → không chuyển ảnh, không lưu, không đóng modal, popup vẫn hiện |
| P3 | A | DAAN_227 | [DAAN_084] | Popup đang mở, nhấn Esc: chỉ đóng popup, không đóng modal, không gửi tin, không thoát khỏi hội thoại |
| P3 | A | DAAN_228 | [DAAN_085] | Popup đang mở: click lên vị trí nút Gửi và danh sách hội thoại phía sau lớp tối → không gửi tin, không chuyển hội thoại |
| P3 | A | DAAN_229 | [DAAN_086] | Popup Huỷ mô tả: tiêu đề, nội dung xác nhận nguyên văn, đủ 3 điều khiển, hiện giữa màn hình phía trên modal |
| P3 | A | DAAN_230 | [DAAN_087] | Modal mở có vùng tối phủ ngoài ảnh và nút Hủy; đóng modal thì vùng tối biến mất |
| P4 | A | DAAN_301 | [DAAN_088] | Đang trả lời trong nhóm, ô soạn có chữ + mention: dán ảnh rồi mở Modal Nhập mô tả và Lưu → nội dung, mention, tin đang trả lời giữ nguyên, không tự gửi |
| P4 | A | DAAN_302 | [DAAN_089] | Đang trả lời trong nhóm, ô soạn có chữ + mention: hủy chỉnh sửa mô tả (xác nhận Huỷ mô tả, và Hủy khi chưa nhập) → nội dung, mention, trả lời, mô tả đã lưu giữ nguyên, không tự gửi |
| P4 | A | DAAN_303 | [DAAN_090] | Bản nháp (nội dung, ảnh, mô tả đã lưu) thuộc đúng hội thoại: chuyển A → B không mang sang, quay lại A thấy đúng nháp của A, B giữ nháp riêng |
| P4 | A | DAAN_304 | [DAAN_091] | Bản nháp thuộc đúng tài khoản Zalo: nháp của H-K (TK P-A) không xuất hiện ở H-KB cùng khách "Vũ Kim Ngân" nhưng thuộc TK P-B |
| P4 | A | DAAN_305 | [DAAN_092] | Bản nháp nhóm có @mention, ảnh, mô tả: chuyển sang nhóm khác không mang theo; quay lại mention vẫn là mention, ảnh và mô tả đúng |
| P4 | A | DAAN_306 | [DAAN_093] | Gửi một ảnh không mô tả, ô soạn trống → chỉ gửi ảnh, không tạo tin văn bản rỗng (cả phía Zalo) |
| P4 | A | DAAN_307 | [DAAN_094] | Gửi một ảnh không mô tả kèm nội dung soạn → ảnh và nội dung trong cùng một tin, không có tin văn bản riêng (cả phía Zalo) |
| P4 | A | DAAN_308 | [DAAN_095] | Nhóm: dán một ảnh rồi chọn @mention, gửi kèm nội dung → cùng một tin, mention giữ đúng thành viên và chức năng (thông báo nhắc tên phía Zalo) |
| P4 | A | DAAN_309 | [DAAN_096] | Gửi một ảnh có mô tả, ô soạn trống → mô tả hiển thị bên dưới ảnh trong cùng khung, không có tin văn bản riêng (cả phía Zalo) |
| P4 | A | DAAN_310 | [DAAN_097] | Gửi một ảnh có mô tả kèm nội dung soạn → nội dung là tin riêng trước ảnh, ảnh giữ đúng mô tả (cả phía Zalo) |
| P4 | A | DAAN_311 | [DAAN_098] | Từ 2 ảnh xoá còn 1 và gỡ mô tả ảnh còn lại, gửi kèm nội dung → áp quy tắc "một ảnh không mô tả": ảnh và nội dung cùng một tin (cả phía Zalo) |
| P4 | A | DAAN_312 | [DAAN_099] | Gửi nhiều ảnh chưa có mô tả, ô soạn trống → chỉ gửi cụm ảnh, không dải mô tả, không tin văn bản (cả phía Zalo) |
| P4 | A | DAAN_313 | [DAAN_100] | Gửi nhiều ảnh chưa có mô tả kèm nội dung → nội dung là tin riêng trước cụm, không lặp trên từng ảnh (cả phía Zalo) |
| P4 | A | DAAN_314 | [DAAN_101] | Gửi nhiều ảnh, chỉ A và C có mô tả, ô soạn trống → cụm một khung, mô tả trên dải tối đúng A và C, B không có dải rỗng (cả phía Zalo) |
| P4 | A | DAAN_315 | [DAAN_102] | Gửi nhiều ảnh, chỉ A và C có mô tả, kèm nội dung → nội dung là tin riêng trước cụm, không gán vào ảnh B chưa có mô tả (cả phía Zalo) |
| P4 | A | DAAN_316 | [DAAN_103] | Gửi nhiều ảnh đều có mô tả riêng, ô soạn trống → từng ảnh hiển thị đúng mô tả của nó (cả phía Zalo) |
| P4 | A | DAAN_317 | [DAAN_104] | Gửi nhiều ảnh đều có mô tả kèm nội dung → nội dung là tin riêng trước cụm, từng ảnh vẫn giữ đúng mô tả (cả phía Zalo) |
| P4 | A | DAAN_318 | [DAAN_105] | Biên "nhiều ảnh" = 2 ảnh không mô tả kèm nội dung → nội dung là tin riêng trước cụm, không đi cùng ảnh như trường hợp một ảnh (cả phía Zalo) |
| P4 | A | DAAN_319 | [DAAN_106] | Tin cụm vừa gửi (nội dung trước + mô tả từng ảnh) hiển thị giống nhau ở phiên Gopany thứ hai và sau khi tải lại trang |
| P4 | A | DAAN_320 | [DAAN_107] | Gửi đúng 25 ảnh (ô soạn trống) → cách hiển thị cụm 25 ảnh ở Gopany và app Zalo |
| P4 | A | DAAN_321 | [DAAN_108] | Nhóm: gửi 3 ảnh kèm nội dung có 2 mention → nội dung có mention gửi một lần trước cụm, mỗi người được nhắc nhận đúng một thông báo (cả phía Zalo) |
| P4 | A | DAAN_322 | [DAAN_109] | Nhóm: mô tả ảnh chứa chữ "@Hà Thu Trang" gửi đi vẫn là chữ thường, không thành mention, người có tên không nhận thông báo nhắc tên (cả phía Zalo) |
| P4 | A | DAAN_323 | [DAAN_110] | Click một ảnh đã gửi từ luồng Ctrl+V → mở đúng ảnh trong trình xem; zoom, xoay, tải xuống, chuyển ảnh như ảnh gửi theo luồng cũ |
| P4 | A | DAAN_324 | [DAAN_111] | Click ảnh giữa trong cụm đã gửi → trình xem mở đúng ảnh đó; chuyển trước / sau theo đúng thứ tự trong cụm |
| P4 | A | DAAN_325 | [DAAN_112] | Nhấn Enter tại ô soạn với một ảnh không mô tả + nội dung → gửi cả ảnh và nội dung trong cùng một tin, không chỉ gửi chữ (cả phía Zalo) |
| P4 | A | DAAN_326 | [DAAN_113] | Nhấn Enter tại ô soạn với 3 ảnh (A, C có mô tả) + nội dung → nội dung tin riêng trước cụm, ảnh giữ đúng mô tả (cả phía Zalo) |
| P5 | A | DAAN_401 | [DAAN_114] | Đang trả lời TG-K1 (cá nhân), ô soạn có ND-1, 1 ảnh không mô tả → tin trả lời (trích dẫn + ND-1) riêng trước ảnh, ND-1 không ghép vào ảnh; gửi xong trạng thái trả lời kết thúc |
| P5 | A | DAAN_402 | [DAAN_115] | Đang trả lời TG-K1, ND-1 + 1 ảnh có mô tả → tin trả lời trước ảnh, ảnh kèm đúng mô tả bên dưới, mô tả không thay nội dung trả lời |
| P5 | A | DAAN_403 | [DAAN_116] | Đang trả lời TG-K1, ND-1 + 3 ảnh (A, C có mô tả, B không) → tin trả lời trước các ảnh, mô tả đúng ảnh, B không có dải, trích dẫn và ND-1 không gắn vào ảnh nào |
| P5 | A | DAAN_404 | [DAAN_117] | Nhóm: trả lời TG-M1, ô soạn có mention tự động + chữ + @Lý Gia Bảo, 3 ảnh → tin trả lời có hai mention đúng một lần trước các ảnh, mention không nhân theo số ảnh |
| P5 | A | DAAN_405 | [DAAN_118] | Trả lời tin ảnh TG-ẢNH, ND-1 + 1 ảnh không mô tả → tin trả lời (trích dẫn tin ảnh) trước ảnh mới, ảnh mới là tin riêng, không lẫn với ảnh được trích dẫn |
| P5 | A | DAAN_406 | [DAAN_119] | Nhóm: trả lời TG-M1, ô soạn chỉ còn mention tự động, 1 ảnh không mô tả → vẫn gửi tin trả lời có mention trước ảnh, ô soạn không bị coi là trống |
| P5 | A | DAAN_407 | [DAAN_120] | Nhóm: chỉ mention tự động + 3 ảnh (A, C có mô tả) → tin trả lời có mention một lần trước các ảnh, mô tả đúng ảnh, mention không lặp trên ảnh |
| P5 | A | DAAN_408 | [DAAN_121] | Cá nhân: đang trả lời TG-K1, ô soạn trống, 1 ảnh không mô tả → chỉ gửi ảnh, không tạo tin trả lời rỗng, không gắn trích dẫn vào ảnh |
| P5 | A | DAAN_409 | [DAAN_122] | Cá nhân: đang trả lời, ô soạn trống, 1 ảnh có mô tả → chỉ gửi ảnh kèm mô tả, mô tả không được dùng làm nội dung trả lời |
| P5 | A | DAAN_410 | [DAAN_123] | Cá nhân: đang trả lời, ô soạn trống, 3 ảnh (A, C có mô tả) → chỉ gửi các ảnh với đúng mô tả, không tin trả lời, không trích dẫn trên ảnh nào |
| P5 | A | DAAN_411 | [DAAN_124] | Nhóm: trả lời TG-M1 rồi xóa mention tự động, ô soạn trống, 1 ảnh không mô tả → chỉ gửi ảnh, không tin trả lời rỗng, không trích dẫn trên ảnh |
| P5 | A | DAAN_412 | [DAAN_125] | Nhóm: đã xóa mention tự động, ô soạn trống, 3 ảnh (A, C có mô tả) → chỉ gửi các ảnh với đúng mô tả, không tin trả lời rỗng |
| P5 | A | DAAN_413 | [DAAN_126] | Đóng vùng trả lời rồi gửi ND-1 + 1 ảnh không mô tả → không tin trả lời; ND-1 đi cùng ảnh trong một tin như gửi thông thường |
| P5 | A | DAAN_414 | [DAAN_127] | Đóng vùng trả lời rồi gửi ND-1 + 1 ảnh có mô tả → không tin trả lời; ND-1 là tin riêng trước ảnh, ảnh kèm mô tả |
| P5 | A | DAAN_415 | [DAAN_128] | Đóng vùng trả lời rồi gửi ND-1 + 3 ảnh (A, C có mô tả) → không tin trả lời; ND-1 là tin riêng trước các ảnh |
| P5 | A | DAAN_416 | [DAAN_129] | Gửi thông thường ND-30 (2969 ký tự) + 1 ảnh có mô tả → nội dung tự tách 2 tin (DONG 01–20, DONG 21–30) đúng thứ tự, rồi mới tới ảnh kèm mô tả |
| P5 | A | DAAN_417 | [DAAN_130] | Gửi thông thường ND-30 + 3 ảnh (A, C có mô tả) → 2 tin văn bản tách đúng chỗ đứng trước các ảnh, mô tả đúng ảnh |
| P5 | A | DAAN_418 | [DAAN_131] | Biên mốc tách: ND-20 (1979 ký tự ≤ 2000) + 3 ảnh → nội dung đi thành đúng 1 tin văn bản (không tách) trước các ảnh |
| P5 | A | DAAN_419 | [DAAN_132] | Đang trả lời TG-K1 với ND-30 + 1 ảnh không mô tả → nội dung trả lời tự tách 2 tin đứng trước ảnh, ảnh là tin riêng không kèm nội dung, trích dẫn không nằm trên ảnh |
| P5 | A | DAAN_420 | [DAAN_133] | Gửi thông thường 1 ảnh không mô tả + ND-30 (> 2.000 ký tự) → nội dung đi cùng ảnh, thành tin riêng rồi tách, bị cắt hay bị chặn |
| P5 | A | DAAN_421 | [DAAN_134] | Gửi thông thường 1 ảnh không mô tả + ND-20 (1979 ký tự, dưới mốc tách) → nội dung dài có đi cùng ảnh trong một tin không |
| P5 | A | DAAN_422 | [DAAN_135] | Tin riêng ND-1 đã gửi thành công, ảnh có mô tả gửi lỗi do mất mạng → Retry chỉ gửi lại ảnh, không gửi trùng ND-1, ảnh giữ đúng mô tả |
| P5 | A | DAAN_423 | [DAAN_136] | Nhóm: tin trả lời có mention và ảnh có mô tả cùng gửi lỗi (Offline) → Retry từng phần: tin trả lời giữ mention, ảnh giữ mô tả, không phần nào bị gửi trùng |
| P5 | A | DAAN_424 | [DAAN_137] | Tin riêng ND-1 đã gửi, các ảnh trong cụm gửi lỗi do mất mạng → hiển thị lỗi trong cụm, nút Retry và gửi lại về đúng vị trí |
| P5 | A | DAAN_425 | [DAAN_138] | Chỉ một ảnh (B) trong cụm 3 ảnh gửi lỗi, ND-1 và A, C thành công → Retry chỉ gửi lại B, không trùng phần đã thành công, B về đúng vị trí |
| P6 | A | DAAN_501 | [DAAN_139] | Bấm icon Gửi hình ảnh trong nhóm vẫn mở popup Gửi Media, trường Ghi chú vẫn không mở danh sách @mention, ảnh gửi theo luồng popup, không đi qua khu vực ảnh đính kèm |
| P6 | A | DAAN_502 | [DAAN_140] | Luồng icon Gửi hình ảnh chọn 6 ảnh nhỏ và 6 ảnh 4.700.000 byte: popup còn chặn theo "tối đa 5 ảnh" / tổng 25 MB của G003 hay không |
| P6 | A | DAAN_503 | [DAAN_141] | Ctrl+V đường dẫn (kể cả đường dẫn kết thúc .jpg) khi đã có 2 ảnh đính kèm → chèn chữ vào ô soạn, không popup, không thêm ảnh |
| P6 | A | DAAN_504 | [DAAN_142] | Ctrl+V đoạn văn bản có định dạng copy từ trang web (chỉ chữ) khi đang có ảnh đính kèm → chữ vào ô soạn, không popup, không thêm ảnh |
| P6 | A | DAAN_505 | [DAAN_143] | Trả lời tin trong nhóm không kèm ảnh: mention tự động người gửi tin gốc, gửi tin trả lời có trích dẫn + mention + chữ như hiện tại, khu vực ảnh không xuất hiện |
| P6 | A | DAAN_506 | [DAAN_144] | Đang trả lời tin cá nhân, dán 2 ảnh rồi Xóa tất cả, gửi → chỉ 1 tin trả lời văn bản (trích dẫn + nội dung), không gửi ảnh, không tin rỗng |
| P6 | A | DAAN_507 | [DAAN_145] | Ảnh đã gửi từ luồng dán mở trong trình xem khi hội thoại còn nháp ảnh + mô tả + chữ → Esc chỉ đóng trình xem, ở lại đoạn chat, nháp giữ nguyên |
| P6 | A | DAAN_508 | [DAAN_146] | Tin ảnh có ghi chú gửi qua popup Gửi Media trước khi triển khai vẫn đúng ảnh và đúng ghi chú sau khi triển khai, cả phía Gopany và phía Zalo |
| P6 | A | DAAN_509 | [DAAN_147] | Thu hẹp cửa sổ từ 1366 px xuống 1024 px rồi mở lại khi có 12 ảnh đính kèm → thumbnail vẫn một hàng, cuộn ngang được tới ảnh cuối, đủ số lượng và thứ tự |
| P1 | B | DAAN_029 | [DAAN_148] | Một lần Ctrl+V chứa nhiều file ảnh (10 + 10 + 5) rồi thêm 1 → số ảnh được nhận, thứ tự, thông báo |
| P1 | B | DAAN_030 | [DAAN_149] | Còn 2 chỗ trống (23 ảnh) mà một lần dán 3 file → nhận 0, 2 hay 3 ảnh, có thông báo không |
| P1 | B | DAAN_031 | [DAAN_150] | Clipboard có cả ảnh và chữ (sao chép từ trang web / Word) → dán vào ô soạn nhận gì |
| P1 | B | DAAN_032 | [DAAN_151] | Vị trí con trỏ trong ô soạn sau khi dán ảnh lúc con trỏ đứng giữa đoạn chữ |
| P1 | B | DAAN_033 | [DAAN_152] | Ô soạn chỉ có khoảng trắng / xuống dòng, xóa ảnh cuối rồi Enter → có gửi tin nào không |
| P1 | B | DAAN_034 | [DAAN_153] | Ctrl+V ảnh khi focus không ở ô soạn tin (đã click vào khung tin nhắn) → ảnh có vào khu vực đính kèm không |
| P1 | B | DAAN_035 | [DAAN_154] | Thông báo giới hạn 25 ảnh: tự tắt hay phải đóng, thời gian hiển thị, dán lại có hiện lại |
| P1 | B | DAAN_036 | [DAAN_155] | Dán ảnh PNG 1 × 1 pixel → thumbnail hiển thị và gửi được không |
| P2 | B | DAAN_130 | [DAAN_156] | Ghi nhận dải 8 ký tự với mô tả có khoảng trắng giữa, nhiều dòng, khoảng trắng đầu |
| P2 | B | DAAN_131 | [DAAN_157] | Ghi nhận nút chuyển ảnh ở ảnh đầu / cuối và khi chỉ 1 ảnh là ẩn hay disable; chữ số lượng khi n = 1 |
| P2 | B | DAAN_132 | [DAAN_158] | Ghi nhận trạng thái nút Lưu khi mở ảnh đã có mô tả chưa sửa, và khi sửa rồi đưa về đúng giá trị đã lưu |
| P2 | B | DAAN_133 | [DAAN_159] | Ghi nhận có bộ đếm hoặc phản hồi (thông báo, đổi màu) khi trường mô tả gần / chạm giới hạn 2000 bytes |
| P2 | B | DAAN_134 | [DAAN_160] | Ghi nhận cách thumbnail và ảnh xem trước trong modal hiển thị ảnh dọc, ngang, vuông và ảnh 1×1 |
| P3 | B | DAAN_231 | [DAAN_161] | Ghi nhận Esc đóng Modal Nhập mô tả (và Esc mở popup) có lan xuống hội thoại, thoát về danh sách đoạn chat không |
| P3 | B | DAAN_232 | [DAAN_162] | Ghi nhận bôi chọn chữ trong trường mô tả rồi nhả chuột trên vùng tối có bị tính là click vùng tối không |
| P3 | B | DAAN_233 | [DAAN_163] | Ghi nhận focus khi Modal Nhập mô tả mở và thứ tự Tab có bị giữ trong modal không |
| P3 | B | DAAN_234 | [DAAN_164] | Ghi nhận thao tác popup Huỷ mô tả hoàn toàn bằng bàn phím: focus mặc định, Tab vòng, Enter / Space trên nút |
| P3 | B | DAAN_235 | [DAAN_165] | Ghi nhận focus trả về đâu sau khi đóng popup (Quay lại) và sau khi đóng modal |
| P3 | B | DAAN_236 | [DAAN_166] | Ghi nhận icon chỉnh sửa / Xóa (chỉ hiện khi hover) có dùng được bằng bàn phím không |
| P3 | B | DAAN_237 | [DAAN_167] | Ghi nhận tên truy cập / vai trò của modal, popup và các icon (DevTools Accessibility hoặc axe) |
| P4 | B | DAAN_327 | [DAAN_168] | Ghi nhận cụm 3 ảnh phía Zalo là một tin nhiều ảnh hay mỗi ảnh một tin |
| P4 | B | DAAN_328 | [DAAN_169] | Ghi nhận khu vực ảnh đính kèm, mô tả và ô soạn sau khi gửi thành công |
| P4 | B | DAAN_329 | [DAAN_170] | Ghi nhận mô tả dài 2000 bytes của một ảnh hiển thị sau gửi ở Gopany và app Zalo |
| P4 | B | DAAN_330 | [DAAN_171] | Ghi nhận mô tả dài và mô tả nhiều dòng hiển thị trên dải tối của ảnh trong cụm sau gửi |
| P4 | B | DAAN_331 | [DAAN_172] | Ghi nhận hai nhân viên dùng chung một TK Zalo có thấy bản nháp ảnh của nhau không |
| P4 | B | DAAN_332 | [DAAN_173] | Ghi nhận bản nháp ảnh sau khi tải lại trang (ngoài phạm vi tài liệu) |
| P4 | B | DAAN_333 | [DAAN_174] | Ghi nhận nhấn Enter ngay sau khi Lưu mô tả (modal vừa đóng, chưa click lại ô soạn) có gửi không và gửi gì |
| P4 | B | DAAN_334 | [DAAN_175] | Ghi nhận nhấn Enter ngay khi ảnh lớn vừa dán chưa tải xong (mạng chậm) |
| P5 | B | DAAN_426 | [DAAN_176] | Ghi nhận khu vực ảnh, ô soạn và nháp sau khi gửi thành công (đang trả lời, ND-1 + 3 ảnh có mô tả) |
| P5 | B | DAAN_427 | [DAAN_177] | Ghi nhận ảnh gửi lỗi nằm ở đâu (khung chat chờ Retry hay quay lại khu vực đính kèm) và nháp khi chuyển hội thoại rồi quay lại |
| P5 | B | DAAN_428 | [DAAN_178] | Ghi nhận nhóm: xóa mention tự động, ô soạn chỉ còn khoảng trắng / xuống dòng + 1 ảnh → có tạo tin trả lời rỗng không |
| P5 | B | DAAN_429 | [DAAN_179] | Ghi nhận nhóm: trả lời TG-M1 với mention tự động + ND-30 + 1 ảnh có mô tả → trích dẫn và mention nằm ở phần tách nào, M1 nhận mấy thông báo |
| P5 | B | DAAN_430 | [DAAN_180] | Ghi nhận đổi tin được trả lời (TG-K1 → TG-ẢNH) sau khi đã dán ảnh và gõ nội dung → trích dẫn, ảnh, nội dung có giữ và gửi đi trích dẫn tin nào |
| P5 | B | DAAN_431 | [DAAN_181] | Ghi nhận tin gốc TG-K2 bị K thu hồi trong lúc đang soạn trả lời có ảnh → vùng trả lời, ảnh, nội dung và kết quả gửi |
| P6 | B | DAAN_510 | [DAAN_182] | Đang có 2 ảnh dán (1 có mô tả) + chữ trong ô soạn, bấm icon Gửi hình ảnh gửi ảnh khác qua popup → popup có mang ảnh dán theo không, Ghi chú hiển thị thế nào, nháp dán còn không |
| P6 | B | DAAN_511 | [DAAN_183] | Gửi 1 ảnh không mô tả kèm nội dung có link → nội dung đi cùng ảnh; card xem trước link (G015) có hiện khi soạn và trong tin ảnh không |
| P6 | B | DAAN_512 | [DAAN_184] | Có nháp ảnh + mô tả + chữ, không mở modal, nhấn Esc (focus trong ô soạn và ngoài ô soạn) → có thoát về danh sách đoạn chat không; mở lại thì nháp ảnh còn không |
| P6 | B | DAAN_513 | [DAAN_185] | Khu vực soạn tin mở rộng (Z08) khi có 3 ảnh đính kèm: khu vực ảnh nằm ở đâu, còn thấy thumbnail / số lượng / Xóa tất cả, có che nút Gửi; thu gọn và ẩn thanh định dạng có giữ ảnh |
| P6 | B | DAAN_514 | [DAAN_186] | Nội dung soạn có chữ in đậm (Z08) gửi kèm 1 ảnh không mô tả và kèm 1 ảnh có mô tả → định dạng có được giữ khi "đi cùng ảnh" và khi thành tin riêng |
| P6 | B | DAAN_515 | [DAAN_187] | Ctrl+Z / Ctrl+Y ngay sau khi dán ảnh vào ô soạn đang có chữ → hoàn tác gỡ ảnh, hoàn tác chữ hay không làm gì; làm lại có nhân đôi ảnh |
| P6 | B | DAAN_516 | [DAAN_188] | Thu hẹp cửa sổ còn 900 px khi đang trả lời + có chữ + 5 ảnh đính kèm, mở modal và popup Huỷ mô tả ở chiều rộng hẹp → bố cục, thao tác được, nháp và trạng thái trả lời giữ |
| P6 | B | DAAN_517 | [DAAN_189] | Ctrl+V ảnh trong nhóm chỉ trưởng / phó được nhắn tin khi tài khoản là thành viên thường → ảnh bị bỏ qua, báo lỗi hay vào khu vực đính kèm; không có tin nào được gửi |
| P6 | B | DAAN_518 | [DAAN_190] | Đang ở trường Mô tả trong Modal Nhập mô tả, Ctrl+V một file ảnh / ảnh chụp màn hình → trường mô tả nhận gì, ảnh có được thêm vào danh sách không |
| P6 | B | DAAN_519 | [DAAN_191] | Charter EX-1: Esc liên tục, Tab / Shift+Tab, click xuyên lớp giữa modal, popup Huỷ mô tả và hội thoại → không kẹt lớp, không đóng nhầm, nháp đúng sau cùng |
| P6 | B | DAAN_520 | [DAAN_192] | Charter EX-2: nhấn Gửi hai lần thật nhanh (Enter + click Gửi) với nội dung + 3 ảnh có mô tả → có gửi trùng, mất mô tả, tạo tin rỗng không |
| P6 | B | DAAN_521 | [DAAN_193] | Charter EX-3: Ctrl+V tệp không phải ảnh (PDF, video, âm thanh) và lẫn ảnh + PDF khi đang có nháp → hệ thống làm gì, nháp có giữ |
| P6 | B | DAAN_522 | [DAAN_194] | Charter EX-5: 25 ảnh, nhập mô tả cho 5 ảnh bằng chuyển nhanh thumbnail / nút chuyển, mở đóng modal dồn dập, Huỷ mô tả giữa chừng → mô tả không lẫn ảnh |
| P6 | B | DAAN_523 | [DAAN_195] | PS-1: dán liên tiếp 25 ảnh rồi chuyển qua cả 25 ảnh trong modal → ghi thời gian hiện thumbnail, thời gian chuyển ảnh, UI có treo |
| P6 | B | DAAN_524 | [DAAN_196] | PS-3: dán 5 ảnh 4.700.000 byte → ghi thời gian hiện thumbnail và ảnh xem trước trong modal |
| P6 | B | DAAN_525 | [DAAN_197] | PS-2: gửi 25 ảnh không mô tả, ô soạn trống → ghi thời gian tới khi đủ 25 ảnh ở Gopany và phía Zalo, UI vẫn gõ / cuộn được |
| P6 | B | DAAN_526 | [DAAN_198] | Mô tả ảnh là chuỗi có thẻ script → hiển thị dạng chữ ở thumbnail, modal, tin đã gửi (Gopany + Zalo), không thực thi |
| P6 | B | DAAN_527 | [DAAN_199] | Mô tả có ký tự đặc biệt HTML và cú pháp markdown, mô tả là thẻ ảnh HTML → hiển thị nguyên văn, không bị hiểu thành định dạng / thẻ, đúng ảnh trong cụm |
| P6 | B | DAAN_528 | [DAAN_200] | Tài khoản Zalo bị ngắt kết nối khi hội thoại đang có nháp ảnh: cảnh báo, nháp còn không, dán thêm / gửi được không, kết nối lại thì nháp ra sao |
| P6 | B | DAAN_529 | [DAAN_201] | Charter EX-4: gửi 25 ảnh + nội dung rồi chuyển ngay sang hội thoại khác → ảnh có tiếp tục đến đúng hội thoại gốc, hội thoại mới không nhận nháp / ảnh |

## Rà trùng / chồng lấn

Tiêu chí bỏ: cùng mục đích + cùng bước + cùng Expected chính. Đã so độ giống Steps + Data + Expected mọi cặp case khác part bằng script (difflib, ngưỡng 0,55; cao nhất 0,74 = @@309 ↔ @@409) và đối chiếu từng cặp gần trùng các part tự báo (notes Z03 P1–P6). Mọi cặp là biến thể có lý do riêng (khác BR chính / khác điều kiện / khác vế) → **giữ cả, bỏ 0**.

| Cặp (part, ID cũ) | ID mới | Quyết định | Lý do |
| --- | --- | --- | --- |
| P1 005 ↔ P2 (modal) | [DAAN_005] | Giữ | [DAAN_005] chỉ dùng LƯU-MT để dựng dữ liệu AC-02; hành vi modal kiểm ở [DAAN_029]–[DAAN_057] |
| P1 004 ↔ P2 107 | [DAAN_004] ↔ [DAAN_035] | Giữ | Cùng dán ảnh trùng: [DAAN_004] BR-01 (thêm cuối, 2 thumbnail); [DAAN_035] BR-04 (mô tả riêng từng bản trùng) |
| P1 008 ↔ P6 503, 504 | [DAAN_008] ↔ [DAAN_141], [DAAN_142] | Giữ | [DAAN_008] là case AC-24 duy nhất (văn bản thuần); [DAAN_141] / [DAAN_142] chỉ hồi quy X-R3 (link / văn bản định dạng khi có ảnh) |
| P1 010 ↔ P6 509 | [DAAN_010] ↔ [DAAN_147] | Giữ | Cuộn ngang ở chiều rộng cố định vs resize động X-R9 |
| P1 012 ↔ P2 125 | [DAAN_012] ↔ [DAAN_053] | Giữ | Tooltip trạng thái ban đầu vs chuyển tooltip theo Lưu / gỡ |
| P1 014, 017 ↔ P4 301, 302 ↔ P3 207 | [DAAN_014], [DAAN_017] ↔ [DAAN_088], [DAAN_089] ↔ [DAAN_064] | Giữ | Cùng giữ nội dung / mention / trả lời: xóa ảnh / Xóa tất cả (BR-16/17) vs Lưu / hủy mô tả (AC-03) vs nhánh popup Huỷ mô tả (BR-13) |
| P1 017 ↔ P6 506 | [DAAN_017] ↔ [DAAN_144] | Giữ | [DAAN_017] Xóa tất cả trong nhóm, không gửi; [DAAN_144] gửi tin trả lời văn bản sau khi bỏ hết ảnh (cá nhân) |
| P1 021, 023 ↔ P4 312–317 | [DAAN_021], [DAAN_023] ↔ [DAAN_099]–[DAAN_104] | Giữ | 25 ảnh (BR-03 / AC-25 / AC-28) vs §5.3 3 ảnh (BR-20) — khác dữ liệu, khác BR chính |
| P1 023 ↔ P4 320 ↔ P6 525 | [DAAN_023] ↔ [DAAN_107] ↔ [DAAN_197] | Giữ | [DAAN_023] khẳng định đủ 25 ảnh / thứ tự / mô tả (E2E-5); [DAAN_107] chỉ phần hiển thị cụm 25 ảnh Chờ Q-01; [DAAN_197] chỉ đo thời gian (PS-2) |
| P1 034 ↔ P6 518 | [DAAN_153] ↔ [DAAN_190] | Giữ | Focus ngoài ô soạn (Q-20) vs trong trường Mô tả của modal (Q-09 iii) |
| P2 109 ↔ P3 222, 223 | [DAAN_037] ↔ [DAAN_079], [DAAN_080] | Giữ | [DAAN_037] chuyển bằng nút + Lưu khi đứng ở ảnh trống; [DAAN_079] / [DAAN_080] popup khi Hủy lúc B trống (AC-15) |
| P2 113 ↔ P3 220 | [DAAN_041] ↔ [DAAN_077] | Giữ | Mô tả đã lưu → chỉ khoảng trắng → Lưu gỡ (BR-09) vs ảnh chưa mô tả, đóng không popup (AC-17) |
| P2 128 ↔ P4 309 | [DAAN_056] ↔ [DAAN_096] | Giữ | Mô tả 9 ký tự không rút gọn khi gửi (AC-07) vs §5.3 hàng 3 `MT-A-01` |
| P2 112 ↔ P4 322 | [DAAN_040] ↔ [DAAN_109] | Giữ | `@` trong modal (AC-18) vs mô tả chứa `@` sau khi gửi (BR-07 vế sau gửi) |
| P2 132 ↔ P3 216 | [DAAN_158] ↔ [DAAN_073] | Giữ | [DAAN_158] ĐO nút Lưu (Q-21); [DAAN_073] khẳng định đóng không popup khi về đúng giá trị đã lưu (BR-11) |
| P3 206 ↔ P4 302 | [DAAN_063] ↔ [DAAN_089] | Giữ | AC-11 popup + bỏ chỉnh sửa nhiều ảnh vs AC-03 vế giữ nội dung / mention / trả lời |
| P3 231 ↔ P6 512, 519 | [DAAN_161] ↔ [DAAN_184], [DAAN_191] | Giữ | Esc trong modal (Q-13) vs Esc trong chat không modal vs charter EX-1 dồn dập |
| P4 303 ↔ P6 529 | [DAAN_090] ↔ [DAAN_201] | Giữ | AC-23 chuyển hội thoại khi chưa gửi vs EX-4 chuyển hội thoại giữa lúc đang gửi 25 ảnh |
| P4 307, 310, 315 ↔ P5 413–415 | [DAAN_094], [DAAN_097], [DAAN_102] ↔ [DAAN_126]–[DAAN_128] | Giữ | Kết quả giống §5.3 hàng 2 / 4 / 8 nhưng AC-42 đi từ trạng thái trả lời rồi chủ động đóng |
| P4 309, 310, 315, 317 ↔ P5 402, 403, 409, 410 | [DAAN_096] ↔ [DAAN_122] (difflib 0,74, cao nhất)… | Giữ | Gửi thông thường (BR-20) vs đang trả lời (BR-21) — khác BR chính, khác Expected (trích dẫn) |
| P4 321 ↔ P5 404 | [DAAN_108] ↔ [DAAN_117] | Giữ | Mention nhóm không trả lời (AC-37) vs đang trả lời + mention tự động + mention thứ hai (AC-38) |
| P4 323 ↔ P6 507 | [DAAN_110] ↔ [DAAN_145] | Giữ | AC-44 trình xem ảnh (= X-R6) vs Esc khi lightbox mở và có nháp (X-R7) |
| P4 328 ↔ P5 426, 427 | [DAAN_169] ↔ [DAAN_176], [DAAN_177] | Giữ | Cùng ĐO Q-18: gửi thông thường vs gửi khi trả lời / lỗi một phần |
| P5 405, 406, 407 ↔ P6 505 | [DAAN_119], [DAAN_120] ↔ [DAAN_143] | Giữ | AC-39 có ảnh vs X-R4 trả lời không ảnh (nền đối chứng) |
| P5 403, 407, 424 ↔ CUMA_66, 67, 68 | [DAAN_116], [DAAN_120], [DAAN_137] | Giữ (không sửa CUMA) | Trùng kịch bản với `CR-CUM-ANH.md:118-120`; DAAN là nguồn chính hành vi gửi (intake §11, TP §9 mục 4) — Note ghi "tham chiếu, không tính trùng" |
| (cùng part P3) | [DAAN_058] ↔ [DAAN_059] ↔ [DAAN_061]; [DAAN_075] ↔ [DAAN_076] (review SF-2, Expected giống ~0,95) | Giữ (chưa chốt) | AC-10[1][2][3] tách theo trigger đóng modal (H Hủy / V vùng tối / E Esc) và dữ liệu (mô tả mới vs sửa mô tả đã lưu); [075] H+V vs [076] E+X. Review đề xuất gộp [059] + [061] vào [058], [076] vào [075] (như AC-13 gộp ở [069]). Orchestrator 18/12 giữ tách, không đổi ID (planner đang dùng) — gộp hay giữ: **CẦN Hồng quyết (chưa chốt)**. Note từng case đã ghi vế phân biệt |

## Mã Q tạm → chính thức

Nối tiếp số Q lớn nhất đã dùng (intake Q-17; TP §5.5 Q-18, Q-19). Không có cặp Q tạm trùng nghĩa giữa các part (Q-20 focus ngoài ô soạn ≠ Q-09 (iii) trường Mô tả ≠ Q-30 loại tệp; Q-21 nút Lưu ≠ Q-22 khoảng trắng; Q-24 click ngoài popup ≠ Q-25 nhả chuột trên vùng tối) → không gộp. Cả 12 Q không chặn (case ĐO & GHI nhóm B hoặc ghi chú ở case A, không có `Chờ`).

| Mã tạm | Mã chính thức | Nội dung rút gọn | Case (ID mới) |
| --- | --- | --- | --- |
| Q-P1-01 | Q-20 | Ctrl+V ảnh khi focus ngoài ô soạn tin (khung tin / ô tìm kiếm) | [DAAN_153] |
| Q-P2-01 | Q-21 | Nút Lưu khi ảnh đã có mô tả chưa sửa / sửa về giá trị đã lưu | [DAAN_158]; liên quan [DAAN_073] |
| Q-P2-02 | Q-22 | Cắt khoảng trắng đầu / cuối mô tả khi Lưu / gửi | [DAAN_156] |
| Q-P3-01 | Q-23 | Icon đóng Modal Nhập mô tả không có trong §6.2 | [DAAN_060], [DAAN_069], [DAAN_076], [DAAN_080], [DAAN_167] |
| Q-P3-02 | Q-24 | Click ra ngoài popup Huỷ mô tả | [DAAN_085] |
| Q-P3-03 | Q-25 | Nhấn trong trường, nhả trên vùng tối | [DAAN_162] |
| Q-P4-01 | Q-26 | Focus sau Lưu / đóng modal, Enter ngay có gửi | [DAAN_174] |
| Q-P4-02 | Q-27 | Gửi / Enter khi ảnh chưa tải xong | [DAAN_175] |
| Q-P5-01 | Q-28 | Tin trả lời dài bị tách: trích dẫn / mention ở phần nào | [DAAN_179]; liên quan [DAAN_132] |
| Q-P5-02 | Q-29 | Đổi tin được trả lời / tin gốc thu hồi khi soạn trả lời có ảnh | [DAAN_180], [DAAN_181] |
| Q-P6-01 | Q-30 | Ctrl+V tệp không phải ảnh / lẫn ảnh + tệp | [DAAN_193] |
| Q-P6-02 | Q-31 | URL + 1 ảnh không mô tả → card xem trước G015 | [DAAN_183] |

## Sửa nội dung khi gộp (ngoài đổi ID / mã Q)

- Tham chiếu dạng "thuộc P2 / ở P3 / (P4)" trong Note đổi sang ID cụ thể: [DAAN_003], [DAAN_098] (Q-14 → ĐO ở [DAAN_157]); [DAAN_012] (→ [DAAN_053]); [DAAN_016], [DAAN_021] (→ [DAAN_107] Chờ, [DAAN_168] ĐO); [DAAN_023] (→ [DAAN_107]); [DAAN_029] (→ [DAAN_069]); [DAAN_037] (→ [DAAN_079], [DAAN_080]); [DAAN_041] (→ [DAAN_077]); [DAAN_050] (→ [DAAN_071]); [DAAN_051] (→ [DAAN_075]); [DAAN_053] (→ [DAAN_012]); [DAAN_064] (→ [DAAN_088], [DAAN_089]); [DAAN_075] (→ [DAAN_051]); [DAAN_089] (→ [DAAN_058]–[DAAN_061], [DAAN_063], [DAAN_069]); [DAAN_094] (→ [DAAN_133], [DAAN_134]); [DAAN_169] (→ [DAAN_176], [DAAN_177]); [DAAN_143] (→ [DAAN_119], [DAAN_120], [DAAN_124], [DAAN_125]); [DAAN_145] (→ [DAAN_110], [DAAN_111]); [DAAN_183] (→ [DAAN_094], [DAAN_095]); [DAAN_191], [DAAN_194] (→ dải case modal nhóm A); 10 case P5 "E2E-8 thuộc P4" → "E2E-8 là [DAAN_168]"; [DAAN_008] "P6 không lặp" → [DAAN_141], [DAAN_142]; [DAAN_110] "P6 không có case riêng" → "không có case hồi quy riêng"; [DAAN_118], [DAAN_181] "TP §7 P5 giao" → "TP §7 giao"; [DAAN_141], [DAAN_144] bỏ nhãn part; tiền tố "Pn " trước ID ([DAAN_…]) bỏ.
- [DAAN_107]: câu "Viết ở P4 theo TP §7 (… P1 không viết)" → "Case AC-25 … duy nhất của feature; TP §4 dòng AC-25 và §5.3 E2E-5 cần trỏ về case này (planner sửa TP)".
- [DAAN_090] (AC-23) và [DAAN_181] (tin gốc thu hồi): Note thêm **CẦN Hồng quyết (chưa chốt)** — nội dung Expected giữ nguyên như part, không tự quyết.
- Chuỗi dữ liệu `[DAAN] P3 giu mention ` (Steps / Expected của [DAAN_064]) là chuỗi gõ — 18/12 đổi thành `[DAAN] giu mention ` theo review N-4 (tránh hiểu nhầm nhãn part).
- Không đổi Expected / Trace / Category / nhóm của case nào. GA-09 không xuất hiện ở case nào (đã kiểm).

## Case E2E bắt buộc → ID mới

| # | ID part | ID file gộp |
| --- | --- | --- |
| E2E-1 | P4 306, 307, 309, 310, 312–317 | [DAAN_093], [DAAN_094], [DAAN_096], [DAAN_097], [DAAN_099]–[DAAN_104] |
| E2E-2 | P4 308, 321 | [DAAN_095], [DAAN_108] |
| E2E-3 | P5 401–415 | [DAAN_114]–[DAAN_128] |
| E2E-4 | P5 416–419 (+ 420, 421 Chờ Q-04) | [DAAN_129]–[DAAN_132] (+ [DAAN_133], [DAAN_134]) |
| E2E-5 | P1 023 (+ P4 320 phần hiển thị, Chờ Q-01) | [DAAN_023] (+ [DAAN_107]) |
| E2E-6 | P5 422, 423 (+ 424, 425 Chờ Q-10) | [DAAN_135], [DAAN_136] (+ [DAAN_137], [DAAN_138]) |
| E2E-7 | P4 314, 315 | [DAAN_101], [DAAN_102] |
| E2E-8 | P4 327 (B) | [DAAN_168] |

Case AC-25 "cụm 25 ảnh phía Zalo, Chờ Q-01" = P4 320 → **[DAAN_107]**.

## Việc planner cần sửa TP (writer KHÔNG sửa TP)

1. **§4 dòng AC-25 và §5.3 E2E-5:** TP tự mâu thuẫn (§4 / §5.3 đặt case "hiển thị cụm 25 ảnh phía Zalo, Chờ Q-01" ở P1, §7 đặt P4). Case đó = **[DAAN_107]** (duy nhất); E2E-5 = [DAAN_023] (khẳng định) + [DAAN_107] (Chờ Q-01). Ghi thêm: phía Gopany "một cụm, đủ 25 ô, đúng thứ tự" đã có ở `CRCA:65`, `CRCA:155` + [CUMA_14] → Q-01 gửi BA thu hẹp còn bố cục 25 ảnh + phía Zalo.
2. **§3.3 dữ liệu tự đặt** (chép từ mục Quy ước 7 của file gộp): `abc def`, ` [DAAN] xoa anh `, ` [DAAN] xoa tat ca `, `[DAAN] doan chu kem anh`, `X`; `Đườngphố` / `Đườngphốcổ` ([DAAN_055]), `@Trang` trong mô tả ([DAAN_040]), `␣␣MT-A-01` ([DAAN_156]), dải IMG-01…12 + thu hẹp cửa sổ ([DAAN_033]), `200-ABCDEQ`; ` [DAAN] giu noi dung `, ` [DAAN] huy chinh sua `, `[DAAN] ND-K2 nhap rieng`, `@Hà Thu Trang xem mo ta`; `[DAAN] P3 giu mention `; URL-1 / URL-2, PDF / MP4 / MP3, MT-01…MT-25, MT-10x, MT-11, MT-SPC, MT-XSS / MT-HTML (bằng lời), 9 chuỗi ô soạn của P6, phân ảnh IMG-04…15 cho case gửi.
3. **§3.1 / §3.3 seed P5:** AC-43 dùng **IMG-S47 + IMG-S47-01…03** (TP §4 chỉ ghi "ND-1 + A, B, C") để kịp cắt mạng ([DAAN_135]–[DAAN_138]); file **`ND-20.txt` / `ND-30.txt`** vào §3.3(d); **TG-K2 mới mỗi Round** (K gửi ở bước 1 của [DAAN_181] — thu hồi không khôi phục được).
4. **§3.1 tài khoản quản trị workspace** cho case Ngắt kết nối [DAAN_200] (`G002:142`, `:154` — NS-A là nhân sự được chia sẻ, không ngắt kết nối được). Thiếu → NA môi trường.
5. **§3.1 TG-CŨ cụ thể hoá** = IMG-09 + Ghi chú `[DAAN] TG-CU ghi chu truoc trien khai`, tạo trên bản build trước CR ([DAAN_146]).
6. **§4 dòng AC-03:** TP ghi ND-M; case [DAAN_088], [DAAN_089] (và [DAAN_014], [DAAN_017], [DAAN_064]) dùng `@Bảo` vì trả lời TG-M1 tự thêm mention M1 (GA-05) → tránh hai mention trùng người.
7. **§4 dòng AC-23:** TP ghi "chữ ô soạn khi chuyển hội thoại: ĐO (Q-11)" nhưng [DAAN_090] khẳng định theo `ZDA:238` — **chờ Hồng quyết**, sau đó sửa TP hoặc tách case.
8. **§5.2 / §7 số thực:** 201 case (A 147 · B 54; ước ~261), Chờ **11** (Q-01 ×1, Q-02 ×2, Q-03 ×2, Q-04 ×2, Q-05 ×2, Q-10 ×2; ước ~18 — Q-05 thực 2 vì gộp SB-1999 + xuống dòng / + `ệ` vào [DAAN_048], vế bộ đếm ĐO ở [DAAN_159]; Q-03 thực 2). Part thực: P1 36, P2 34, P3 37, P4 34, P5 31, P6 29. Dải ID part chỉ còn giá trị lịch sử → trỏ ID-MAP; §5.3 bảng E2E thay "Part" bằng ID file gộp (bảng ở mục 5 dưới).
9. **§5.5 Q mới:** Q-20…Q-31 (không chặn, nội dung ở bảng trên và intake mục "Q bổ sung từ Phase 3 (18/12)"); Q-18, Q-19 nay đã ghi vào intake. Gửi BA: Q-20 + Q-30 cùng Q-09; Q-21, Q-22 cùng Q-14; Q-23…Q-25 cùng Q-13; Q-26 cùng Q-15; Q-27 cùng Q-10; Q-28, Q-31 cùng Q-04; Q-29 cùng Q-07.
10. **§7 dòng P6 / X-R chồng:** X-R6 = AC-44 ([DAAN_110], [DAAN_111]) không có case riêng; seed **MT-VN-SP không dùng** (dải 8 ký tự có dấu cách đã ĐO ở [DAAN_156]); EX-3 thu hẹp còn tệp không phải ảnh ([DAAN_193]) vì ảnh + chữ / nhiều file / chụp màn hình đã có ở [DAAN_150] / [DAAN_148] / [DAAN_002]; P6 thực 29 (> ~26) do tách X-R3 link / định dạng ([DAAN_141], [DAAN_142]), thêm X-R4 gửi sau Xóa tất cả ([DAAN_144]), giao thoa link + ảnh ([DAAN_183]).
11. **§5.1 Entry bổ sung:** M1 / M2 có app Zalo tắt / bật được thông báo nhóm ([DAAN_095], [DAAN_108], [DAAN_109]); thiết bị Zalo cho M2 ([DAAN_117]); NS-B hồ sơ Chrome riêng ([DAAN_106], [DAAN_172]); bản build trước CR cho TG-CŨ ([DAAN_146]); công cụ Dev tiêm lỗi 1 ảnh ([DAAN_138], thiếu → Blocked Chờ Q-10).
12. **§3.5 thứ tự chạy:** [DAAN_107], [DAAN_175] sau các case §5.3; [DAAN_200], [DAAN_201] cuối vòng; [DAAN_181] tự gửi TG-K2 mới.

## Lịch sử

| Ngày | Ai | Thay đổi |
| --- | --- | --- |
| 2026-12-18 | QA (qa-test-case-writer, bước gộp) | Tạo ID-MAP: 201 case (A 147 · B 54), bỏ 0 / chuyển nhóm 0 / mới 0; Q tạm → Q-20…Q-31; bảng E2E-1…8; danh sách sửa TP cho planner |
| 2026-12-18 | QA (qa-test-case-writer) — sửa sau review loop 0 | Ghi nhận SF-2 vào "Rà trùng" (giữ tách, CẦN Hồng quyết); chuỗi [DAAN_064] đổi theo N-4. Không đổi ID / nhóm. Mục TP cần planner đồng bộ sau review: xem báo cáo writer 18/12 (SF-1 Q-10, SF-4, N-8, N-9 D2-2, N-12) |
