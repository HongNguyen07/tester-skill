# ID-MAP — HRM-TIM-KIEM-NHAN-SU: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 17/12/2026 (qa-test-case-writer). File gộp: `wiki/qa/test-cases/HRM-TIM-KIEM-NHAN-SU.md`. File part `HRM-TIM-KIEM-NHAN-SU-P1…P4.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P2 → P3 → P4, rồi nhóm B P3 → P4, liên tục `[TKNS_001]`…`[TKNS_127]`. **Sau review 17/12:** thêm 3 case nhóm A `[TKNS_107]`–`[TKNS_109]`, nhóm B đổi số `[TKNS_107]`…`[TKNS_127]` → `[TKNS_110]`…`[TKNS_130]`; cột "ID mới" và mọi bảng dưới đây đã ghi **số hiện hành** (xem mục "Đổi số sau review 17/12" ở cuối). Mọi tham chiếu chéo ID trong Expected / Note (kể cả dạng "case 148", "kiểm ở P2") đã đổi sang ID mới.

Tổng: 127 dòng part (P1 32 A; P2 30 A; P3 31 A + 1 B; P4 13 A + 20 B) → 127 case (nhóm A 106, nhóm B 21). Bỏ do trùng: **0**. Chuyển nhóm: 0. Case mới: 0. Sau review 17/12: 130 case (nhóm A 109, nhóm B 21), case mới 3, chuyển nhóm 0, bỏ 0.

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | TKNS_001 | [TKNS_001] | Từ khóa trùng tên chính tìm ra hồ sơ qua trường họ tên |
| P1 | A | TKNS_002 | [TKNS_002] | Tiền tố địa chỉ email tìm ra hồ sơ qua trường email |
| P1 | A | TKNS_003 | [TKNS_003] | Tiền tố mã nhân sự tìm ra hồ sơ qua trường mã |
| P1 | A | TKNS_004 | [TKNS_004] | Từ trong chức vụ tìm ra hồ sơ qua trường chức vụ |
| P1 | A | TKNS_005 | [TKNS_005] | Từ trong phòng ban tìm ra hồ sơ qua trường phòng ban |
| P1 | A | TKNS_006 | [TKNS_006] | Khoảng trắng thừa ở đầu và cuối từ khóa không đổi kết quả |
| P1 | A | TKNS_007 | [TKNS_007] | Nhiều khoảng trắng liên tiếp giữa các từ được gộp thành một |
| P1 | A | TKNS_008 | [TKNS_008] | Hoa/thường trong từ khóa không đổi kết quả (tên có dấu và mã nhân sự) |
| P1 | A | TKNS_009 | [TKNS_009] | Từ khóa có dấu, không dấu và khác dấu cho cùng tập hồ sơ khớp |
| P1 | A | TKNS_010 | [TKNS_010] | Chữ đ/Đ được xem như d khi tìm |
| P1 | A | TKNS_011 | [TKNS_011] | Khoảng trắng thừa, hoa/thường và không dấu cùng lúc trong từ khóa nhiều từ |
| P1 | A | TKNS_012 | [TKNS_012] | Kết quả vẫn hiển thị tên có dấu dù tìm bằng từ khóa không dấu |
| P1 | A | TKNS_013 | [TKNS_013] | Mỗi từ nằm giữa họ và tên chính đều là tên đệm và đều khớp được |
| P1 | A | TKNS_014 | [TKNS_014] | Tên hai từ gồm họ và tên chính: tìm theo họ và tìm theo tên chính |
| P1 | A | TKNS_015 | [TKNS_015] | Tên một từ chỉ có tên chính, không bị coi là họ |
| P1 | A | TKNS_016 | [TKNS_016] | Tên hiển thị là email được xét như email, đứng sau Lê Anh Tú khi tìm "an" |
| P1 | A | TKNS_017 | [TKNS_017] | Hồ sơ tên trống vẫn tìm ra được qua email và mã nhân sự |
| P1 | A | TKNS_018 | [TKNS_018] | Hai hồ sơ trùng họ tên vẫn hiện thành hai dòng riêng |
| P1 | A | TKNS_019 | [TKNS_019] | Hồ sơ hiển thị email dùng cả địa chỉ email làm khóa A–Z |
| P1 | A | TKNS_020 | [TKNS_020] | Ví dụ "An": mức 1 đến mức 5 xếp đúng thứ tự, mỗi hồ sơ một lần, "an" giữa từ không khớp |
| P1 | A | TKNS_021 | [TKNS_021] | Ví dụ "Yến": tên chính trùng đứng trước Yến ở tên đệm, hồ sơ chỉ có họ/email chứa "yen" bị loại |
| P1 | A | TKNS_022 | [TKNS_022] | Ví dụ "nv00": mã nhân sự khớp tiền tố, xếp theo A–Z tên chính chứ không theo mã |
| P1 | A | TKNS_023 | [TKNS_023] | Ví dụ "Kế toán": hồ sơ chỉ khớp chức vụ hoặc phòng ban xếp theo A–Z tên chính, mỗi người một dòng |
| P1 | A | TKNS_024 | [TKNS_024] | Ví dụ "Kế toán": hồ sơ có họ tên khớp cụm (nhóm 1) đứng trước hồ sơ chỉ khớp chức vụ/phòng ban (nhóm 3) |
| P1 | A | TKNS_025 | [TKNS_025] | Tiền tố không dấu: tên chính bắt đầu bằng từ khóa là mức 2, tên đệm bắt đầu bằng từ khóa là mức 4 |
| P1 | A | TKNS_026 | [TKNS_026] | Họ trùng từ khóa là mức 3, họ bắt đầu bằng từ khóa là mức 4; họ khác dấu không khớp |
| P1 | A | TKNS_027 | [TKNS_027] | Từ khóa trùng tên chính đứng trước hồ sơ chỉ khớp chức vụ/phòng ban; người khớp hai trường chỉ hiện một dòng |
| P1 | A | TKNS_028 | [TKNS_028] | Hồ sơ khớp cả họ tên và email chỉ hiện một dòng và giữ mức họ tên |
| P1 | A | TKNS_029 | [TKNS_029] | Từ khóa nằm giữa từ không khớp họ tên, chức vụ hay email |
| P1 | A | TKNS_030 | [TKNS_030] | Mã nhân sự và email chỉ khớp khi bắt đầu bằng từ khóa, không khớp giữa chuỗi |
| P1 | A | TKNS_031 | [TKNS_031] | Chức vụ khớp ở đầu từ khi từ khóa chưa đủ nguyên từ |
| P1 | A | TKNS_032 | [TKNS_032] | Nhân sự có nhiều chức vụ/phòng ban khớp khi một giá trị khớp, hiện một lần |
| P2 | A | TKNS_071 | [TKNS_033] | Từ khóa "Hải y": Hải Yên đứng trước Hải Yến (cụm cuối tên), Hải Yến Nhi (cụm giữa) xếp sau |
| P2 | A | TKNS_072 | [TKNS_034] | Từ khóa "Hải y" không trả Hải Minh Yến vì các từ không liền nhau |
| P2 | A | TKNS_073 | [TKNS_035] | Ba từ khóa liền nhau, từ cuối chỉ gõ tiền tố "Y" → chỉ trả Hải Minh Yến |
| P2 | A | TKNS_074 | [TKNS_036] | Cụm chỉ nằm trước từ cuối ("Hải Minh") vẫn được trả vì thuộc nhóm 2 |
| P2 | A | TKNS_075 | [TKNS_037] | Từ khóa "Hải Yến": Nguyễn Thị Hải Yến đứng trước Trần Hải Yến Nhi theo vị trí cụm |
| P2 | A | TKNS_076 | [TKNS_038] | Từ khóa đảo thứ tự ("Yến Hải") không khớp Hải Yến |
| P2 | A | TKNS_077 | [TKNS_039] | Từ trước từ cuối chỉ là tiền tố ("Ha Yen") không khớp vì phải nguyên từ |
| P2 | A | TKNS_078 | [TKNS_040] | Từ đầu của cụm bắt đầu giữa từ ("ai Yến" nằm trong "Hải Yến") không khớp |
| P2 | A | TKNS_079 | [TKNS_041] | Từ cuối của cụm nằm giữa từ ("Hải en") không khớp Hải Yên/Yến |
| P2 | A | TKNS_080 | [TKNS_042] | Cụm "Phòng Kế" chỉ khớp phòng ban → nhóm 3, hồ sơ khác phòng không có |
| P2 | A | TKNS_081 | [TKNS_043] | Chức vụ nhiều từ ("Chuyên viên kế toán") khớp cụm trong chức vụ dài hơn |
| P2 | A | TKNS_082 | [TKNS_044] | Chức vụ nhiều từ, từ cuối chỉ gõ tiền tố ("Kế toán v") → chỉ Kế toán viên |
| P2 | A | TKNS_083 | [TKNS_045] | Từ khóa "Yến": thứ tự toàn bộ 7 hồ sơ theo mức → đúng dấu → A–Z |
| P2 | A | TKNS_084 | [TKNS_046] | Cùng mức, cùng đúng dấu, cùng họ và tên chính → so cả cụm tên đệm |
| P2 | A | TKNS_085 | [TKNS_047] | Đúng dấu được xét trước A–Z: Nguyễn Thị Hải Yến (Yến) đứng trước Lê Hải Yên (Yên) |
| P2 | A | TKNS_086 | [TKNS_048] | Đúng dấu không đẩy hồ sơ mức thấp lên trước hồ sơ mức cao: Yên (mức 1) trước Yến Nhi (mức 3) |
| P2 | A | TKNS_087 | [TKNS_049] | Từ khóa không dấu "yen": bỏ bước đúng dấu, xếp A–Z theo tên chính (Yên trước Yến) |
| P2 | A | TKNS_088 | [TKNS_050] | Đúng dấu không phân biệt hoa/thường: "YẾN" và "yến" cho cùng thứ tự với "Yến" |
| P2 | A | TKNS_089 | [TKNS_051] | Khớp đầu từ chỉ so phần tiền tố đã gõ: "Yế" ưu tiên Yến, sau đó Yên, rồi cụm đệm |
| P2 | A | TKNS_090 | [TKNS_052] | Nhiều từ, cùng nhóm cụm cuối: "Hải Yến" đúng dấu đứng trước "Hải Yên" khác dấu |
| P2 | A | TKNS_091 | [TKNS_053] | Cụm cuối tên vẫn đứng trước cụm giữa tên dù hồ sơ cụm giữa đúng dấu còn hồ sơ cụm cuối khác dấu |
| P2 | A | TKNS_092 | [TKNS_054] | Từ khóa "Văn" (đệm): xếp A–Z theo tên chính (An, Anh, Đạt, Hùng), cùng tên chính xếp theo họ |
| P2 | A | TKNS_093 | [TKNS_055] | Từ khóa "Đạt": thứ tự đầy đủ tên chính → họ → tên đệm trên 7 hồ sơ cùng tên chính |
| P2 | A | TKNS_094 | [TKNS_056] | Thành phần trống đứng trước: tên một từ (họ trống) trước mọi họ, đệm trống trước đệm có nội dung |
| P2 | A | TKNS_095 | [TKNS_057] | So họ trước tên đệm: Lê Minh Đạt (đệm có nội dung) vẫn đứng trước Phạm Đạt (đệm trống) |
| P2 | A | TKNS_096 | [TKNS_058] | Hai hồ sơ trùng họ, đệm, tên chính: hồ sơ có ID nhỏ hơn đứng trước |
| P2 | A | TKNS_097 | [TKNS_059] | Cùng từ khóa tìm lặp lại nhiều lần và sau tải lại trang cho thứ tự y hệt |
| P2 | A | TKNS_098 | [TKNS_060] | "Đạt": nhóm họ tên (mức 1) đứng trước nhóm email/tên trống (mức 5); thứ tự SD-37 so với hai hồ sơ email chờ chốt |
| P2 | A | TKNS_099 | [TKNS_061] | Từ khóa trộn dấu "Hai Yến" (đầu không dấu, cuối có dấu): tập khớp và nhóm cụm chắc chắn, thứ tự đúng dấu chờ chốt |
| P2 | A | TKNS_100 | [TKNS_062] | Từ khóa "Hải Yên": hồ sơ đúng dấu ở từ đầu nhưng sai dấu từ cuối (Hải Yến) — cách tính đúng dấu từng phần chờ chốt |
| P3 | A | TKNS_141 | [TKNS_063] | Từ khóa "An" cho cùng thứ tự ở Nghỉ phép nhân sự và Danh sách nhân sự |
| P3 | A | TKNS_142 | [TKNS_064] | Từ khóa "Yến" (đúng dấu + khác dấu + cụm giữa tên) cho cùng thứ tự ở hai màn |
| P3 | A | TKNS_143 | [TKNS_065] | Mỗi màn chỉ trả hồ sơ thuộc tập hợp lệ của chính màn đó khi tìm "Linh" |
| P3 | A | TKNS_144 | [TKNS_066] | Ghi nhận giao diện tìm nhân sự của màn Nghỉ phép nhân sự cho BA chốt |
| P3 | A | TKNS_145 | [TKNS_067] | Xóa từ khóa ở Nghỉ phép nhân sự trả danh sách về trạng thái trước khi tìm |
| P3 | A | TKNS_146 | [TKNS_068] | Ranking toàn bộ trước phân trang ở Nghỉ phép nhân sự với "Nam" (45 hồ sơ) |
| P3 | A | TKNS_147 | [TKNS_069] | Quyền xem hẹp của TK-HEP được giữ ở Nghỉ phép nhân sự khi tìm "Linh" |
| P3 | A | TKNS_148 | [TKNS_070] | Tìm "Linh" không làm hiện hồ sơ Nghỉ việc đang bị baseline ẩn |
| P3 | A | TKNS_149 | [TKNS_071] | Bộ lọc trạng thái Nghỉ việc kết hợp từ khóa "Linh" |
| P3 | A | TKNS_150 | [TKNS_072] | Bộ lọc Phòng ban thu hẹp kết quả "Linh" và được bỏ ra thì kết quả trở lại |
| P3 | A | TKNS_151 | [TKNS_073] | Bộ lọc áp trước phân trang: "Nam" lọc P. Công nghệ cho trang 1 đủ dòng, tổng 21 |
| P3 | A | TKNS_152 | [TKNS_074] | TK-HEP tìm "Linh" ở Danh sách nhân sự không thấy hồ sơ ngoài phạm vi, kể cả khi gõ đúng tên |
| P3 | A | TKNS_153 | [TKNS_075] | Tổng số và số trang của TK-HEP khi tìm "Nam" chỉ tính hồ sơ trong phạm vi |
| P3 | A | TKNS_154 | [TKNS_076] | Tài khoản không có quyền vào màn không thấy hồ sơ nhân sự qua ô tìm |
| P3 | A | TKNS_155 | [TKNS_077] | Đối chiếu kết quả "Linh" của TK-QL và TK-HCNS với baseline từng vai |
| P3 | A | TKNS_156 | [TKNS_078] | Ba hồ sơ mức 1 đang ở trang cuối lên đầu trang 1 khi gõ "Nam" |
| P3 | A | TKNS_157 | [TKNS_079] | Nối các trang của "Nam" ra đủ 45 hồ sơ đúng thứ tự, không lặp, không thiếu |
| P3 | A | TKNS_158 | [TKNS_080] | Đổi từ khóa khi đang ở trang 3 đưa về trang 1 |
| P3 | A | TKNS_159 | [TKNS_081] | Đổi số dòng mỗi trang khi đang ở trang 3 đưa về trang 1 |
| P3 | A | TKNS_160 | [TKNS_082] | Đổi bộ lọc khi đang ở trang 3 đưa về trang 1 và tổng tính lại |
| P3 | A | TKNS_161 | [TKNS_083] | Có từ khóa thì "Phù hợp nhất" trở thành kiểu sắp xếp đang áp dụng |
| P3 | A | TKNS_162 | [TKNS_084] | Có từ khóa thì các lựa chọn sắp xếp khác bị tạm khóa |
| P3 | A | TKNS_163 | [TKNS_085] | Chế độ Bảng: bấm tiêu đề cột khi đang có từ khóa |
| P3 | A | TKNS_164 | [TKNS_086] | Xóa từ khóa khôi phục sắp xếp đã chọn trước đó và giữ bộ lọc |
| P3 | A | TKNS_165 | [TKNS_087] | Ô tìm chỉ có khoảng trắng được coi như không có từ khóa |
| P3 | A | TKNS_166 | [TKNS_088] | Đổi bộ lọc giữa chừng khi đang có từ khóa rồi xóa từ khóa: lựa chọn sắp xếp khôi phục |
| P3 | A | TKNS_167 | [TKNS_089] | Ô tìm kiếm có mặt và tìm được ở cả ba chế độ xem |
| P3 | A | TKNS_168 | [TKNS_090] | Đổi chế độ xem giữ từ khóa, bộ lọc, "Phù hợp nhất" và thứ tự kết quả |
| P3 | A | TKNS_169 | [TKNS_091] | Đổi chế độ xem không làm đảo thứ tự hai hồ sơ trùng hết "Lê Văn Đạt" |
| P3 | A | TKNS_170 | [TKNS_092] | Đổi chế độ xem khi đang ở trang 3: trang hiển thị sau khi đổi |
| P3 | A | TKNS_171 | [TKNS_093] | Giữ cách hiển thị hồ sơ và cập nhật số lượng, phân trang khi có từ khóa rồi xóa |
| P4 | A | TKNS_211 | [TKNS_094] | Từ khóa không khớp hồ sơ nào → hiện thông báo rỗng, xóa từ khóa thì trở lại danh sách |
| P4 | A | TKNS_212 | [TKNS_095] | Thông báo rỗng hiện đủ ở cả ba chế độ Lưới / Danh sách / Bảng và từ khóa được giữ khi đổi chế độ |
| P4 | A | TKNS_213 | [TKNS_096] | Từ khóa có kết quả nhưng bộ lọc loại hết → hiện thông báo rỗng, giữ từ khóa và bộ lọc |
| P4 | A | TKNS_214 | [TKNS_097] | Màn Nghỉ phép nhân sự: tìm nhân sự không khớp → thông báo rỗng |
| P4 | A | TKNS_215 | [TKNS_098] | Gõ "An" rồi đổi nhanh sang "Yến", phản hồi "An" về muộn không ghi đè kết quả "Yến" |
| P4 | A | TKNS_216 | [TKNS_099] | Từ khóa mới nhất trả rỗng, phản hồi cũ (có kết quả) về muộn không ghi đè thông báo rỗng |
| P4 | A | TKNS_217 | [TKNS_100] | Phản hồi cũ trả rỗng về muộn không ghi đè danh sách kết quả của từ khóa mới |
| P4 | A | TKNS_218 | [TKNS_101] | Gõ "An" rồi xóa hết ký tự ngay, phản hồi "An" về muộn không làm danh sách quay lại kết quả tìm |
| P4 | A | TKNS_219 | [TKNS_102] | Phản hồi LỖI của từ khóa cũ về muộn không hiện báo lỗi đè lên kết quả thành công của từ khóa mới |
| P4 | A | TKNS_220 | [TKNS_103] | Từ khóa mới nhất bị lỗi, phản hồi thành công của từ khóa cũ về muộn không che mất báo lỗi |
| P4 | A | TKNS_221 | [TKNS_104] | Màn Nghỉ phép nhân sự: gõ nhanh "An" → "Yến", phản hồi cũ không ghi đè và thứ tự giống Danh sách nhân sự |
| P4 | A | TKNS_222 | [TKNS_105] | Lỗi tải khi tìm → giữ từ khóa + bộ lọc, báo lỗi, thử lại ra đúng kết quả |
| P4 | A | TKNS_223 | [TKNS_106] | Màn Nghỉ phép nhân sự: lỗi tải khi tìm → giữ từ khóa, báo lỗi, cho thử lại |
| P3 | B | TKNS_172 | [TKNS_110] | Từ khóa và "Phù hợp nhất" có rò sang màn khác hoặc còn sau khi tải lại trang không |
| P4 | B | TKNS_224 | [TKNS_111] | Từ khóa là ký tự phần trăm không bị hiểu thành ký tự thay thế rồi trả cả danh sách |
| P4 | B | TKNS_225 | [TKNS_112] | Từ khóa là ký tự gạch dưới không bị hiểu thành ký tự thay thế một ký tự |
| P4 | B | TKNS_226 | [TKNS_113] | Từ khóa có dấu gạch chéo ngược không gây lỗi và không khớp sai |
| P4 | B | TKNS_227 | [TKNS_114] | Từ khóa chứa thẻ script được hiển thị như văn bản, không thực thi |
| P4 | B | TKNS_228 | [TKNS_115] | Từ khóa có dấu nháy đơn / nháy kép không gây lỗi truy vấn |
| P4 | B | TKNS_229 | [TKNS_116] | Từ khóa 1 ký tự: hệ thống có tìm không và xếp hạng ra sao |
| P4 | B | TKNS_230 | [TKNS_117] | Từ khóa rất dài không làm treo hoặc lỗi màn hình |
| P4 | B | TKNS_231 | [TKNS_118] | Từ khóa "Yến" dạng tổ hợp Unicode cho cùng kết quả với dạng dựng sẵn |
| P4 | B | TKNS_232 | [TKNS_119] | Khoảng trắng không ngắt (nbsp) giữa hai từ có được gộp như khoảng trắng thường |
| P4 | B | TKNS_233 | [TKNS_120] | Dấu gạch nối trong tên: từ khóa có dấu gạch có khớp tên "A-B" không |
| P4 | B | TKNS_234 | [TKNS_121] | Tên hồ sơ lưu có khoảng trắng thừa: tìm bằng từ khóa đã chuẩn hóa có khớp không |
| P4 | B | TKNS_235 | [TKNS_122] | Regression Danh sách nhân sự khi không có từ khóa: bộ lọc, sắp xếp, số dòng/trang, phân trang, tổng số |
| P4 | B | TKNS_236 | [TKNS_123] | Regression Danh sách nhân sự khi không có từ khóa: đổi giữa Lưới / Danh sách / Bảng giữ tổng và thứ tự, Bảng sắp xếp theo cột |
| P4 | B | TKNS_237 | [TKNS_124] | Regression màn Nghỉ phép nhân sự khi không có từ khóa: bộ lọc, sắp xếp, phân trang, tổng số |
| P4 | B | TKNS_238 | [TKNS_125] | Smoke màn Nghỉ phép nhân sự: các chức năng ngoài tìm nhân sự vẫn hoạt động |
| P4 | B | TKNS_239 | [TKNS_126] | Exploratory (charter): gõ nhanh và đổi điều kiện khi request cũ chưa về |
| P4 | B | TKNS_240 | [TKNS_127] | Exploratory (charter): từ khóa lạ trên seed — viết tắt, thiếu dấu, ngược thứ tự, nhiều trường cùng khớp |
| P4 | B | TKNS_241 | [TKNS_128] | Khi lỗi lúc đổi trang: vùng danh sách và trang hiện tại, thử lại quay về trang mấy |
| P4 | B | TKNS_242 | [TKNS_129] | Perf-smoke: thời gian ra kết quả của từ khóa một từ, nhiều từ và rỗng khi xếp hạng toàn bộ trước phân trang |
| P4 | B | TKNS_243 | [TKNS_130] | Perf-smoke: gõ liên tục từng ký tự, đếm số request và thời gian tới kết quả cuối |

Quy tắc rút gọn: P1 `001–032` giữ số; P2 `071–100` → `033–062` (trừ 38); P3 `141–171` → `063–093` (trừ 78), P3 `172` → `107` (sau review: `110`); P4 `211–223` → `094–106` (trừ 117), P4 `224–243` → `108–127` (trừ 116; sau review: `111–130`).

## Rà trùng

Tiêu chí bỏ: cùng mục đích + cùng bước (cùng từ khóa, cùng màn/vai, cùng Expected). Đã so độ giống Steps + Data + Expected mọi cặp case bằng script (difflib, ngưỡng 0,6); các cặp ≥ 0,6 và các cặp khác part cùng từ khóa đều là biến thể có lý do riêng (khác BR chính / khác vế / khác màn) → **giữ cả, bỏ 0**.

| Cặp (part, ID cũ) | ID mới | Quyết định | Lý do |
| --- | --- | --- | --- |
| P1 021 ↔ P2 083 | [TKNS_021] ↔ [TKNS_045] | Giữ cả | Cùng từ khóa "Yến", cùng bước. 021 = BR-03 tập khớp + mức + ví dụ HTK:132 (verdict trực tiếp của ví dụ tài liệu, không phụ thuộc hồ sơ seed ngoài ví dụ); 083 = BR-05 thứ tự đầy đủ 7 hồ sơ theo mức → đúng dấu → A–Z |
| P2 083 / 084 / 085 / 086 | [TKNS_045], [TKNS_046], [TKNS_047], [TKNS_048] | Giữ cả | Cùng lượt tìm "Yến"; mỗi case kiểm một quy tắc riêng (thứ tự đầy đủ / so cụm đệm / đúng dấu trước A–Z / đúng dấu không vượt mức) — Fail chỉ đúng quy tắc hỏng; có thể chạy chung một lượt tìm |
| P1 015 ↔ P2 094 | [TKNS_015] ↔ [TKNS_056] | Giữ cả | Cùng quan sát "Đạt" đứng đầu. 015 = BR-02 HTK:61 tên một từ chỉ có tên chính (không bị coi là họ); 094 = BR-05 HTK:108 thành phần trống đứng trước, thêm vế đệm trống "Lê Đạt" trước "Lê Minh Đạt" |
| P1 014 ↔ P2 093 | [TKNS_014] ↔ [TKNS_055] | Giữ cả | 014 = BR-02 tên hai từ (bước 2 tìm theo họ "Phạm" — chỉ 014 có); 093 = thứ tự đầy đủ 7 hồ sơ "Đạt" |
| P1 008 ↔ P2 088 | [TKNS_008] ↔ [TKNS_050] | Giữ cả | Hoa/thường với "Yến". 008 = BR-01 chuẩn hóa (so với chính kết quả "Yến", kèm NV00/nv00); 088 = BR-05 HTK:106 ưu tiên đúng dấu không phân biệt hoa/thường, so với thứ tự tuyệt đối |
| P1 016 ↔ P1 020 | [TKNS_016] ↔ [TKNS_020] | Giữ cả | 016 = AC-05 (từ khóa thường "an" đúng chữ AC-05 + tìm email đầy đủ); 020 = AC-01 ví dụ "An" mức 1→5 |
| P1 007 ↔ P2 075 / 090 / 091 | [TKNS_007] ↔ [TKNS_037], [TKNS_052], [TKNS_053] | Giữ cả | Cùng "Hải Yến". 007 = BR-01 gộp khoảng trắng (so 1 vs 5 khoảng trắng); 075 = AC-07 vị trí cụm; 090 = đúng dấu trong nhóm 1 (HTK:137); 091 = cụm cuối thắng đúng dấu (HTK:110) |
| P1 018 ↔ P2 096 | [TKNS_018] ↔ [TKNS_058] | Giữ cả | Hai "Lê Văn Đạt": 018 = BR-02 HTK:64 giữ bản ghi riêng; 096 = BR-05 tie-break ID tăng dần |
| P2 093 ↔ P2 097 ↔ P3 169 | [TKNS_055] ↔ [TKNS_059] ↔ [TKNS_091] | Giữ cả | "Đạt": thứ tự / ổn định qua lặp lại + tải lại (AC-09) / giữ thứ tự khi đổi chế độ xem (BR-06 HTK:119) |
| P1 020 ↔ P3 141; P2 083 ↔ P3 142 | [TKNS_020] ↔ [TKNS_063]; [TKNS_045] ↔ [TKNS_064] | Giữ cả | Cùng từ khóa; P3 thêm bước so với màn Nghỉ phép (AC-11) |
| P3 143 ↔ P3 148 | [TKNS_065] ↔ [TKNS_070] | Giữ cả | "Linh" theo baseline: 143 = hai màn; 148 = trạng thái Nghỉ việc ở Danh sách nhân sự |
| P3 147 ↔ P3 152 | [TKNS_069] ↔ [TKNS_074] | Giữ cả | TK-HEP: Nghỉ phép vs Danh sách nhân sự (152 thêm bước gõ đúng tên hồ sơ ngoài phạm vi) |
| P4 215 ↔ 221; P4 222 ↔ 223 | [TKNS_098] ↔ [TKNS_104]; [TKNS_105] ↔ [TKNS_106] | Giữ cả | Cùng kịch bản gõ nhanh / lỗi ở hai màn (AC-11 + AC-14) |
| P1 029 ↔ P4 211 | [TKNS_029] ↔ [TKNS_094] | Giữ cả | Đều ra trạng thái rỗng: 029 = BR-03 chỉ khớp đầu từ ("uyên"); 211 = BR-07 thông báo rỗng + xóa từ khóa |
| P1 023 ↔ P1 027 | [TKNS_023] ↔ [TKNS_027] | Giữ cả | "Kế toán" (cụm, N3) vs "Toán" (một từ, tên chính trùng mức 1) |
| P3 156 ↔ P4 242 | [TKNS_078] ↔ [TKNS_129] | Giữ cả | AC-10 (nhóm A) vs perf-smoke đo thời gian (nhóm B) |
| (script ≥ 0,6) P1 001–005; P4 224–226; P2 072–079 | [TKNS_001]–[TKNS_005]; [TKNS_111]–[TKNS_113]; [TKNS_034]–[TKNS_041] | Giữ cả | Cùng khung bước, khác trường / ký tự / quy tắc BR-04 → biến thể có lý do riêng |

## Mã Q tạm → chính thức

| Mã tạm | Mã chính thức | Case (ID mới) |
| --- | --- | --- |
| Q-P1-01 | Q-14 | [TKNS_010], [TKNS_017], [TKNS_018] |
| Q-P2-01 | Q-15 | [TKNS_023], [TKNS_027] (vế Hương/Huyền, `Chờ Q-15` thêm khi gộp); sau review 17/12 thêm [TKNS_068], [TKNS_075], [TKNS_079], [TKNS_080], [TKNS_082] (vế họ Dương so với Đào/Đinh/Đỗ) |
| Q-P3-01 | Q-16 | [TKNS_110] |
| Q-P3-02 | Q-17 | [TKNS_071], [TKNS_072], [TKNS_073], [TKNS_081], [TKNS_082], [TKNS_086], [TKNS_087], [TKNS_088], [TKNS_090] (lúc gộp); sau review 17/12 danh sách đồng bộ ở bảng Câu hỏi Q-17 của file case (20 case) |
| Q-P4-01 | Q-18 | [TKNS_121] |
| Q-P4-02 | Q-19 | [TKNS_128] |
| Q-P4-03 | Q-20 | [TKNS_126] |
| Q-P4-04 | Q-21 | [TKNS_102], [TKNS_103] |

## Sửa nội dung khi gộp (ngoài đổi ID / mã Q)

- [TKNS_023], [TKNS_027] (P1 023, 027): vế thứ tự "Mai Thu Hương" / "Ngô Thanh Huyền" → `Chờ Q-15` + Note "KHÔNG tính phủ vế thứ tự Hương/Huyền"; phần còn lại giữ khẳng định; Trace bỏ GA-03, thêm BR-05 (GA-03 chưa nói rõ cách so u/ư — xem mục Quy ước điểm 8 của file gộp).
- [TKNS_122], [TKNS_123], [TKNS_124] (P4 235–237): Trace thêm GA-06 (Note nhắc "baseline theo GA-06"); [TKNS_120] (P4 233): Trace thêm GA-01 (Expected nhắc GA-01).
- [TKNS_081], [TKNS_087] (P3 159, 165): Note thêm giả định Q-17 (P3 đã liệt kê hai case này trong Q-P3-02 nhưng Note chưa ghi).
- Tham chiếu "kiểm ở P2/P4", "part P1/P2", "case 141, 142 / 148 / 155" trong Expected/Note đổi sang ID mới; [TKNS_025] Expected "kiểm ở P2" → "không kiểm ở case này (BR-05, xem [TKNS_051])"; [TKNS_028] Note "kiểm ở P2" → "không kiểm ở case này" (P2 không có case thứ tự mức 4 của `th`).

## Đổi số sau review 17/12

Vá MF/SF theo `wiki/qa/reviews/REVIEW-HRM-TIM-KIEM-NHAN-SU.md` (gate pass 91.33). MF-2 thêm 3 case nhóm A có điều kiện seed, đặt cuối nhóm A (không chen vào giữa để giữ số nhóm A cũ); nhóm B dời +3. Không case nào bị bỏ hoặc chuyển nhóm. Tham chiếu chéo trong file case (Expected, Note, bảng Q, Quy ước, ma trận, mục seed) và các bảng ở trên đã đổi sang số mới; mục Lịch sử của file case giữ số tại thời điểm ghi.

| ID trước review | ID sau review | Ghi chú |
| --- | --- | --- |
| — | [TKNS_107] | Mới — A, BR-02 HTK:64 hai hồ sơ cùng tên hiển thị email (SD-ĐX7/8, chờ duyệt; vế thứ tự khi email lưu khác Chờ Q-06(a)) |
| — | [TKNS_108] | Mới — A, BR-04 HTK:100 một người khớp nhiều vị trí → vị trí tốt nhất (SD-ĐX2…ĐX4, chờ duyệt) |
| — | [TKNS_109] | Mới — A, BR-05 HTK:107 một phần khớp đúng dấu là đủ; từ khóa không dấu bỏ qua đúng dấu (SD-ĐX5/ĐX6, chờ duyệt) |
| [TKNS_107] | [TKNS_110] | B, dời +3 |
| [TKNS_108] | [TKNS_111] | B, dời +3 |
| [TKNS_109] | [TKNS_112] | B, dời +3 |
| [TKNS_110] | [TKNS_113] | B, dời +3 |
| [TKNS_111] | [TKNS_114] | B, dời +3 |
| [TKNS_112] | [TKNS_115] | B, dời +3 |
| [TKNS_113] | [TKNS_116] | B, dời +3 |
| [TKNS_114] | [TKNS_117] | B, dời +3 |
| [TKNS_115] | [TKNS_118] | B, dời +3 |
| [TKNS_116] | [TKNS_119] | B, dời +3 |
| [TKNS_117] | [TKNS_120] | B, dời +3 |
| [TKNS_118] | [TKNS_121] | B, dời +3 |
| [TKNS_119] | [TKNS_122] | B, dời +3 |
| [TKNS_120] | [TKNS_123] | B, dời +3 |
| [TKNS_121] | [TKNS_124] | B, dời +3 |
| [TKNS_122] | [TKNS_125] | B, dời +3 |
| [TKNS_123] | [TKNS_126] | B, dời +3 |
| [TKNS_124] | [TKNS_127] | B, dời +3 |
| [TKNS_125] | [TKNS_128] | B, dời +3 |
| [TKNS_126] | [TKNS_129] | B, dời +3 |
| [TKNS_127] | [TKNS_130] | B, dời +3 |

Case giữ số nhưng sửa nội dung sau review: [TKNS_024] (SF-1), [TKNS_037], [TKNS_063], [TKNS_064] (SF-2), [TKNS_046]–[TKNS_048], [TKNS_056]–[TKNS_058], [TKNS_060] (SF-4), [TKNS_062] (SF-6), [TKNS_068], [TKNS_075], [TKNS_079], [TKNS_080], [TKNS_082] (MF-1, `Chờ Q-15` vế D/Đ), [TKNS_078], [TKNS_083], [TKNS_084], [TKNS_096], [TKNS_105], [TKNS_110], [TKNS_122], [TKNS_124], [TKNS_126] (SF-3 Note Q-17), [TKNS_094], [TKNS_096], [TKNS_097] (MF-3 Evidence), [TKNS_128], [TKNS_129] (SF-5).
