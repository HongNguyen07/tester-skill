# ID-MAP — NR-TIM-NHOM-CHUNG: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator OUTLINE-1712 đợt 2 (dòng Z06), ngày 18/12/2026 (qa-test-case-writer). File gộp: `wiki/qa/test-cases/NR-TIM-NHOM-CHUNG.md`. File part `NR-TIM-NHOM-CHUNG-P1…P6.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P2 → P3 → P4 → P5 → P6, rồi nhóm B P1 → P6, liên tục `[TNCH_001]`…`[TNCH_219]`. **Lưu ý 18/12 (sau quyết định Hồng):** file chính đã thêm 4 case nhóm A [TNCH_181]–[TNCH_184] và 1 case nhóm B [TNCH_224]; nhóm B đổi số +4 → cột "ID mới" của dòng nhóm B ở các bảng dưới là **số trước khi đổi**, tra số hiện hành ở mục cuối "Case thêm sau quyết định Hồng 18/12". Mọi tham chiếu chéo ID trong Steps / Expected / Note (kể cả dạng "thuộc P1", "part P3", "ở P5") đã đổi sang ID mới; tham chiếu tới case bị bỏ trỏ sang case giữ lại.

Tổng: 226 dòng part (P1 32 A + 8 B; P2 26 A + 4 B; P3 36 A + 4 B; P4 28 A + 5 B; P5 26 A + 6 B; P6 37 A + 14 B) → **219 case** (nhóm A 180, nhóm B 39). Bỏ do trùng: **7** (A 5, B 2). Chuyển nhóm: 0. Case mới: 0. Case chuyển sang `Chờ Q-17` khi gộp: 1 ([TNCH_158]).

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | TNCH_001 | [TNCH_001] | Từ khoá chữ hoa không dấu, thừa khoảng trắng đầu / cuối / giữa cho cùng kết quả như gõ chuẩn |
| P1 | A | TNCH_002 | [TNCH_002] | Chữ thường không dấu, chữ hoa có dấu và dấu khác tên đã lưu vẫn khớp cùng thành viên |
| P1 | A | TNCH_003 | [TNCH_003] | Chữ `đ` được coi như `d` khi tìm không dấu |
| P1 | A | TNCH_004 | [TNCH_004] | Từ khoá còn 1 ký tự sau trim thì chưa tìm; gõ thêm 1 ký tự thì hiện dòng nhóm với tên đầy đủ |
| P1 | A | TNCH_005 | [TNCH_005] | Từ khoá chỉ gồm khoảng trắng hoặc còn 1 ký tự sau chuẩn hoá không trả về dòng nhóm |
| P1 | A | TNCH_006 | [TNCH_006] | Từ khoá 2 chữ số vẫn tìm theo tên thành viên có chứa số |
| P1 | A | TNCH_007 | [TNCH_007] | Một cụm chữ chung trả về hai nhóm được phân công kèm tên đầy đủ, không có nhóm ngoài phạm vi |
| P1 | A | TNCH_008 | [TNCH_008] | Tên đầy đủ chỉ giữ dòng nhóm có thành viên khớp đúng tên đó |
| P1 | A | TNCH_009 | [TNCH_009] | Nhân sự gõ đúng tên thành viên của nhóm ngoài phạm vi không thấy nhóm đó; Admin thấy (đối chứng) |
| P1 | A | TNCH_010 | [TNCH_010] | Một phần tên gồm nhiều từ liên tiếp hoặc phần đầu của một từ vẫn khớp, nhãn hiện tên đầy đủ |
| P1 | A | TNCH_011 | [TNCH_011] | Mục Liên hệ vẫn hiện nhóm chung khi không có liên hệ cá nhân và tên nhóm không khớp từ khoá |
| P1 | A | TNCH_012 | [TNCH_012] | Từ khoá là chuỗi nằm giữa từ: có khớp tên thành viên hay không |
| P1 | A | TNCH_013 | [TNCH_013] | Từ khoá gồm các từ của tên nhưng không liên tiếp hoặc đảo thứ tự |
| P1 | A | TNCH_014 | [TNCH_014] | Thành viên đã có tên gợi nhớ: tìm theo tên gợi nhớ ra nhóm, nhãn hiện tên gợi nhớ |
| P1 | A | TNCH_015 | [TNCH_015] | Thành viên đã có tên gợi nhớ: tìm theo tên Zalo gốc không ra nhóm |
| P1 | A | TNCH_016 | [TNCH_016] | Thành viên chưa kết bạn, chưa nhắn, chưa có hội thoại cá nhân vẫn tìm ra nhóm chung |
| P1 | A | TNCH_017 | [TNCH_017] | Cùng nhóm, thành viên có tên gợi nhớ trên A và chưa có trên B: mỗi tên chỉ ra chip của nguồn đang hiển thị tên đó |
| P1 | A | TNCH_018 | [TNCH_018] | Đặt tên gợi nhớ qua giao diện rồi tìm: lần tìm sau theo tên gợi nhớ mới, tên Zalo gốc không còn được tìm |
| P1 | A | TNCH_019 | [TNCH_019] | Admin dùng cùng quy tắc tên đang hiển thị: tên gợi nhớ ra nhóm, tên Zalo gốc không ra |
| P1 | A | TNCH_020 | [TNCH_020] | Admin dùng cùng quy tắc chuẩn hoá từ khoá (hoa, không dấu, khoảng trắng thừa) |
| P1 | A | TNCH_021 | [TNCH_021] | Thành viên khớp duy nhất rời nhóm: lần tìm sau không còn dòng nhóm, tham gia lại thì hiện lại |
| P1 | A | TNCH_022 | [TNCH_022] | Thành viên rời nhóm rồi tìm lại cùng từ khoá trong vòng 30 giây |
| P1 | A | TNCH_023 | [TNCH_023] | Thành viên đổi tên: lần tìm sau tên cũ không ra, tên mới ra và nhãn hiện tên mới |
| P1 | A | TNCH_024 | [TNCH_024] | Thành viên đổi tên rồi tìm lại tên cũ trong vòng 30 giây |
| P1 | A | TNCH_025 | [TNCH_025] | Tìm theo tên liên hệ cá nhân trên nhiều tài khoản: vẫn hiện từng dòng theo tài khoản nguồn, không thêm dòng nhóm |
| P1 | A | TNCH_026 | [TNCH_026] | Tra cứu số điện thoại giữ hành vi hiện tại và không thêm dòng nhóm chung |
| P1 | A | TNCH_027 | [TNCH_027] | Không tìm nhóm chung theo số điện thoại của thành viên (tên thì có, số thì không) |
| P1 | A | TNCH_028 | [TNCH_028] | Một nhóm khớp ở cả ba mục: Liên hệ có dòng nhóm chung, Hội thoại và Tin nhắn vẫn có kết quả riêng |
| P1 | A | TNCH_029 | [TNCH_029] | Đổi từ khoá khi kết quả cũ đang tải: phản hồi muộn của từ khoá cũ không thay kết quả mới |
| P1 | A | TNCH_030 | [TNCH_030] | Đổi sang từ khoá không khớp hoặc còn 1 ký tự khi kết quả cũ đang tải: không hiện lại kết quả cũ |
| P1 | A | TNCH_031 | [TNCH_031] | Danh bạ nhóm và khu vực quản lý nhóm không có danh sách Nhóm chung theo tên thành viên mới |
| P1 | A | TNCH_032 | [TNCH_032] | Mở từng tài khoản nguồn từ dòng nhóm gộp: hội thoại, lịch sử, phân công của mỗi nguồn vẫn tách riêng |
| P2 | A | TNCH_101 | [TNCH_033] | Nhóm đã giải tán (G09) không trả về; nhóm đối chứng G16 có cùng thành viên vẫn trả về |
| P2 | A | TNCH_102 | [TNCH_034] | Nhóm mà tài khoản nguồn đã rời (G10) không trả về; nhóm đối chứng G16 vẫn trả về |
| P2 | A | TNCH_103 | [TNCH_035] | Nhóm Zalo chưa có hội thoại trên Gopany (G11) không trả về; chỉ G16 xuất hiện |
| P2 | A | TNCH_104 | [TNCH_036] | Nhóm mà người khớp tên đã rời (G13) không trả về cho nhân sự; chỉ G16 xuất hiện |
| P2 | A | TNCH_105 | [TNCH_037] | Người khớp tên là chính tài khoản nguồn (ZA-03 trong G12) thì nguồn đó không được đưa vào dòng nhóm |
| P2 | A | TNCH_106 | [TNCH_038] | Nhân sự chỉ thấy nhóm được phân công cho mình (G22); nhóm chưa phân công, người khác phụ trách, phân công cho người mất quyền đều không hiện và không được đếm |
| P2 | A | TNCH_107 | [TNCH_039] | Nhân sự có quyền phân công hội thoại nhưng không được phân công (NS2) không thấy nhóm chung nào |
| P2 | A | TNCH_108 | [TNCH_040] | Nhân sự có quyền xem hội thoại chưa gán (NS3) không thấy G19 ở Liên hệ, nhưng mục Hội thoại vẫn giữ kết quả theo tên hội thoại |
| P2 | A | TNCH_109 | [TNCH_041] | NS3 mở G19 từ mục Hội thoại không làm G19 thành nhóm trong phạm vi: tìm lại vẫn không có dòng nhóm, G19 vẫn chưa phân công |
| P2 | A | TNCH_110 | [TNCH_042] | Nhân sự được phân công nhưng đã mất quyền xem (NS4 với G21) không thấy G21; đối chứng Admin vẫn thấy G21 |
| P2 | A | TNCH_111 | [TNCH_043] | Đổi người dùng trên cùng trình duyệt trong vòng 30 giây: nhân sự sau (NS2) không nhận lại kết quả nhóm chung của nhân sự trước (NS1) |
| P2 | A | TNCH_112 | [TNCH_044] | Phân công thêm G19 cho NS1 thì lần tìm sau có G19; gỡ phân công thì G19 biến mất (tự dựng và tự khôi phục) |
| P2 | A | TNCH_113 | [TNCH_045] | Gỡ phân công G22 khỏi NS1 thì lần tìm sau không còn dòng nhóm; phân công lại thì dòng trở lại (tự dựng và tự khôi phục) |
| P2 | A | TNCH_114 | Bỏ do trùng → giữ [TNCH_009] | Từ khoá chỉ khớp nhóm ngoài phạm vi (G04, NS5 phụ trách) thì nhân sự không thấy dòng nhóm nào; đối chứng Admin thấy G04 |
| P2 | A | TNCH_115 | [TNCH_046] | Cùng nhóm Zalo khớp trên ZA-01 (NS1) và ZA-04 (NS5): nhân sự chỉ thấy 1 dòng với chip ZA-01, không tính nguồn ZA-04 |
| P2 | A | TNCH_116 | [TNCH_047] | Bấm dòng G18 của nhân sự mở thẳng hội thoại ZA-01, không mở popover và không cho chọn nguồn ZA-04 ngoài phạm vi |
| P2 | A | TNCH_117 | [TNCH_048] | Dòng gộp G23 co lại khi lần lượt gỡ phân công nguồn ZA-04 rồi ZA-02: chip, "+N", popover chỉ còn nguồn trong phạm vi; còn 1 nguồn thì mở trực tiếp |
| P2 | A | TNCH_118 | [TNCH_049] | Gỡ phân công nguồn đứng đầu (G23@ZA-01): dòng gộp lấy tên nhóm từ nguồn đứng đầu còn lại (ZA-02), chỉ còn chip ZA-02, ZA-04 |
| P2 | A | TNCH_119 | [TNCH_050] | Nhân sự mất quyền xem một nguồn của dòng gộp (thu hồi chia sẻ ZA-04): nguồn đó bị loại khỏi chip, "+N" và popover |
| P2 | A | TNCH_120 | [TNCH_051] | Cùng thành viên mang tên khác nhau trên ZA-01 và ZA-03 (G05): từ khoá chỉ khớp tên trên ZA-01 thì dòng chỉ có chip ZA-01 |
| P2 | A | TNCH_121 | [TNCH_052] | Cùng thành viên mang tên khác nhau theo nguồn (G05): từ khoá chỉ khớp tên trên ZA-03 thì dòng chỉ có chip ZA-03 |
| P2 | A | TNCH_122 | [TNCH_053] | Cùng nhóm Zalo, cùng tên thành viên trên 3 nguồn trong phạm vi (G23): gộp thành 1 dòng, 2 chip và "+1", popover đủ 3 nguồn theo thứ tự liên kết |
| P2 | A | TNCH_123 | [TNCH_054] | Mỗi nguồn trên dòng gộp G23 gắn đúng hội thoại của nguồn đó (kể cả nguồn ngắt kết nối ZA-02) |
| P2 | A | TNCH_124 | [TNCH_055] | Hai hội thoại cùng tên nhóm, cùng ảnh, cùng tên thành viên nhưng chưa xác nhận cùng nhóm Zalo (G85A, G85B): hiển thị 2 dòng riêng, đếm riêng |
| P2 | A | TNCH_125 | [TNCH_056] | Hai dòng riêng "Nhóm TNCH-85" mỗi dòng mở thẳng hội thoại của nguồn tương ứng, không gộp nguồn vào popover |
| P2 | A | TNCH_126 | [TNCH_057] | Cùng nhóm Zalo, từ khoá khớp hai tên hiển thị khác nhau trên hai nguồn (G86): không gộp, hiển thị 2 dòng riêng theo tên khớp |
| P3 | A | TNCH_201 | [TNCH_058] | Owner workspace được coi như Admin: thấy nhóm chưa phân công và nhóm người khác phụ trách, mở trực tiếp không tự phân công |
| P3 | A | TNCH_202 | [TNCH_059] | Quy tắc chuẩn hoá từ khoá (trim, gộp khoảng trắng, hoa/thường, không dấu, ngưỡng 2 ký tự) áp dụng y hệt khi Admin tìm |
| P3 | A | TNCH_203 | Bỏ do trùng → giữ [TNCH_019] | Admin cũng chỉ tìm theo tên đang hiển thị: tên Zalo gốc của thành viên đã có tên gợi nhớ không trả nhóm |
| P3 | A | TNCH_204 | [TNCH_060] | Tài khoản Zalo là trưởng nhóm không biến nhân sự thành Admin: nhóm do người khác phụ trách vẫn không hiện |
| P3 | A | TNCH_205 | [TNCH_061] | Nhân sự được nâng lên Admin giữa phiên: lần tìm sau theo phạm vi Admin và mở được nhóm người khác phụ trách |
| P3 | A | TNCH_206 | [TNCH_062] | Admin không thấy nhóm có giải tán dù xem được mọi hội thoại workspace; nhóm control G16 vẫn hiện |
| P3 | A | TNCH_207 | [TNCH_063] | Admin không thấy nhóm có nguồn đã rời dù xem được mọi hội thoại workspace; nhóm control G16 vẫn hiện |
| P3 | A | TNCH_208 | [TNCH_064] | Admin không thấy nhóm có chưa có hội thoại dù xem được mọi hội thoại workspace; nhóm control G16 vẫn hiện |
| P3 | A | TNCH_209 | [TNCH_065] | Admin không thấy nhóm có người khớp đã rời dù xem được mọi hội thoại workspace; nhóm control G16 vẫn hiện |
| P3 | A | TNCH_210 | [TNCH_066] | Admin: người khớp tên là chính tài khoản nguồn thì hội thoại của nguồn đó không được trả về |
| P3 | A | TNCH_211 | [TNCH_067] | Admin thấy cả nhóm chưa phân công, nhóm nhân sự khác phụ trách và nhóm nhân sự mất quyền xem |
| P3 | A | TNCH_212 | [TNCH_068] | Admin: cùng nhóm, cùng tên trên nguồn NS1 phụ trách và nguồn người khác phụ trách được gộp một dòng đủ 2 nguồn |
| P3 | A | TNCH_213 | [TNCH_069] | Admin: nguồn D cùng nhóm nhưng tên thành viên không khớp không được thêm vào dòng gộp dù Admin phụ trách D |
| P3 | A | TNCH_214 | [TNCH_070] | Admin thuộc hai workspace chỉ thấy nhóm chung của workspace đang thao tác (WS-TNCH), tổng không đếm workspace kia |
| P3 | A | TNCH_215 | [TNCH_071] | Chuyển sang workspace khác: Admin chỉ thấy và mở nhóm của WS-KHAC, quay lại WS-TNCH không còn nhóm của WS-KHAC |
| P3 | A | TNCH_216 | [TNCH_072] | Admin mở trực tiếp nhóm chưa phân công từ kết quả, hội thoại vẫn chưa phân công sau khi mở |
| P3 | A | TNCH_217 | [TNCH_073] | Admin mở trực tiếp nhóm do nhân sự khác phụ trách, phân công của người đó giữ nguyên |
| P3 | A | TNCH_218 | [TNCH_074] | Admin chọn lần lượt nguồn người khác phụ trách và nguồn chưa phân công trong popover dòng gộp, mở đúng hội thoại không cần phân công |
| P3 | A | TNCH_219 | [TNCH_075] | Admin chọn nguồn ngắt kết nối do người khác phụ trách: mở lịch sử, có cảnh báo, ô soạn tin vô hiệu, không tự chuyển nguồn |
| P3 | A | TNCH_220 | [TNCH_076] | Admin bị gỡ phân công sau khi kết quả hiển thị vẫn mở trực tiếp được hội thoại, không bị tự phân công lại |
| P3 | A | TNCH_221 | [TNCH_077] | Admin bị gỡ phân công khi popover đang mở vẫn chọn được nguồn đó, không tự chuyển nguồn, không tự phân công lại |
| P3 | A | TNCH_222 | [TNCH_078] | Sau khi Admin bị gỡ phân công, lần tìm tiếp theo (từ khoá khác) đưa dòng nhóm sang phần nhóm còn lại |
| P3 | A | TNCH_223 | [TNCH_079] | Gõ lại cùng từ khoá trong 30 giây sau khi Admin bị gỡ phân công: thứ tự mới hay kết quả ghi nhớ cũ |
| P3 | A | TNCH_224 | [TNCH_080] | User là Admin khi nhận kết quả, bị đổi thành nhân sự trước khi bấm: không mở hội thoại, không tự chuyển nguồn |
| P3 | A | TNCH_225 | [TNCH_081] | Vai trò đổi thành nhân sự khi popover đang mở: chọn nguồn nào cũng không mở, không tự chuyển nguồn |
| P3 | A | TNCH_226 | [TNCH_082] | Sau khi bị đổi thành nhân sự (chỉ được chia sẻ tài khoản, không phân công), lần tìm tiếp theo không trả các hội thoại đó |
| P3 | A | TNCH_227 | [TNCH_083] | Gõ lại cùng từ khoá trong 30 giây sau khi bị đổi thành nhân sự: còn hay không còn kết quả Admin cũ |
| P3 | A | TNCH_228 | [TNCH_084] | Bị đổi thành nhân sự nhưng vẫn được phân công và có quyền xem: mở được hội thoại của mình, không mở được hội thoại người khác |
| P3 | A | TNCH_229 | [TNCH_085] | API tìm kiếm bằng phiên NS1 chỉ trả nhóm trong phạm vi, không lộ tên, định danh hay số lượng nhóm ngoài phạm vi |
| P3 | A | TNCH_230 | [TNCH_086] | API tìm kiếm bằng phiên nhân sự có quyền phân công (NS2) và có quyền xem hội thoại chưa gán (NS3) không trả dòng nhóm chung nào |
| P3 | A | TNCH_231 | [TNCH_087] | Nhân sự đã mất quyền xem tài khoản nguồn: API tìm kiếm không trả nhóm, gửi lại request mở hội thoại bị từ chối |
| P3 | A | TNCH_232 | [TNCH_088] | Gửi lại request mở hội thoại ngoài phạm vi bằng phiên NS1 bị từ chối, phân công không đổi |
| P3 | A | TNCH_233 | [TNCH_089] | API tìm kiếm của NS1 trả dòng gộp chỉ có nguồn trong phạm vi, không kèm định danh hội thoại của nguồn bị loại |
| P3 | A | TNCH_234 | [TNCH_090] | Sau khi bị đổi Admin thành nhân sự, API tìm kiếm và mở hội thoại kiểm theo vai trò mới ở phía máy chủ |
| P3 | A | TNCH_235 | [TNCH_091] | Nhân sự không thuộc WS-KHAC gửi lại request tìm kiếm với định danh WS-KHAC không nhận được dữ liệu của WS-KHAC |
| P3 | A | TNCH_236 | [TNCH_092] | Kết quả tìm kiếm của Admin không lọt sang nhân sự đăng nhập kế tiếp trên cùng trình duyệt trong 30 giây |
| P4 | A | TNCH_301 | [TNCH_093] | Dòng gộp 3 nguồn lấy tên và ảnh nhóm từ hội thoại của nguồn đứng đầu, nhãn là tên thành viên đã khớp |
| P4 | A | TNCH_302 | [TNCH_094] | Dòng 3 nguồn: 2 chip đầu theo thứ tự liên kết, nguồn ngắt kết nối đứng trước vẫn giữ chỗ, kèm +1 |
| P4 | A | TNCH_303 | [TNCH_095] | +N bằng số nguồn còn lại sau 2 chip (5 nguồn → +3, 8 nguồn → +6); hai dòng cùng nguồn đầu giữ thứ tự hội thoại hiện tại |
| P4 | A | TNCH_304 | [TNCH_096] | Biên số nguồn trên dòng: 1 nguồn và 2 nguồn không có +N, 3 nguồn bắt đầu có +1 |
| P4 | A | TNCH_305 | [TNCH_097] | Chữ trên chip của tài khoản nguồn tên dài (ZA-01 24 ký tự, ZA-06 26 ký tự) theo cách rút gọn chip hiện hành |
| P4 | A | TNCH_306 | Bỏ do trùng → giữ [TNCH_028] | Giữ thứ tự mục Liên hệ → Hội thoại → Tin nhắn; cùng một nhóm vẫn có ở Hội thoại và Tin nhắn khi đã có ở Liên hệ |
| P4 | A | TNCH_307 | [TNCH_098] | Mục Hội thoại và Tin nhắn giữ tối đa 5 dòng xem trước trong khi Liên hệ hiển thị tới 10 dòng |
| P4 | A | TNCH_308 | [TNCH_099] | Nhân sự: liên hệ cá nhân trước, dòng nhóm xếp theo nguồn đầu (ZA-01 trước ZA-03) dù nhóm sau có tin mới hơn |
| P4 | A | TNCH_309 | [TNCH_100] | Admin: 10 dòng xem trước gồm 2 cá nhân, 4 nhóm Admin phụ trách rồi 4 nhóm còn lại mới nhất (ưu tiên áp dụng trước khi cắt 10 dòng) |
| P4 | A | TNCH_310 | [TNCH_101] | Admin: Xem tất cả hiển thị đủ 14 dòng cùng thứ tự với xem trước; tìm lại sau khi tải lại trang vẫn cùng thứ tự |
| P4 | A | TNCH_311 | [TNCH_102] | Admin: dòng gộp có một nguồn Admin phụ trách thuộc phần ưu tiên và xếp theo tin mới nhất của nguồn khác trong dòng |
| P4 | A | TNCH_312 | [TNCH_103] | Admin không phụ trách nhóm nào: dòng gộp dùng thời điểm mới nhất của dòng; hai dòng trùng thời điểm theo thứ tự nguồn đầu |
| P4 | A | TNCH_313 | [TNCH_104] | Admin: nguồn bị loại do tên không khớp không làm dòng được ưu tiên và không đổi thời điểm sắp xếp |
| P4 | A | TNCH_314 | [TNCH_105] | Admin không phụ trách nhóm nào: các dòng nhóm xếp mới nhất trước, áp dụng cả xem trước và Xem tất cả |
| P4 | A | TNCH_315 | [TNCH_106] | Owner workspace tìm cùng từ khoá được xếp như Admin không phụ trách nhóm nào |
| P4 | A | TNCH_316 | [TNCH_107] | Admin: dòng trùng thời điểm theo nguồn đầu rồi thứ tự hội thoại hiện tại; dòng chưa có tin xếp sau, theo nguồn đầu |
| P4 | A | TNCH_317 | [TNCH_108] | Admin có phụ trách hội thoại khác nhưng không phụ trách nhóm nào trong kết quả: phần ưu tiên rỗng, thứ tự như Admin không phụ trách |
| P4 | A | TNCH_318 | [TNCH_109] | Admin vừa được phân công một hội thoại trong kết quả: lần tìm sau dòng đó chuyển lên phần ưu tiên |
| P4 | A | TNCH_319 | [TNCH_110] | Hội thoại phân công cho Admin cùng một người khác: dòng có tính là Admin phụ trách để ưu tiên không |
| P4 | A | TNCH_320 | [TNCH_111] | Tổng số mục Liên hệ đếm mỗi dòng gộp một lần, cộng cả dòng không nằm trong xem trước |
| P4 | A | TNCH_321 | [TNCH_112] | Hơn 10 liên hệ cá nhân: xem trước chỉ gồm 10 liên hệ cá nhân, dòng nhóm chỉ có trong Xem tất cả |
| P4 | A | TNCH_322 | [TNCH_113] | Xem tất cả hiển thị đủ 15 dòng, 3 dòng nhóm sau toàn bộ liên hệ cá nhân, xếp theo nguồn đầu |
| P4 | A | TNCH_323 | [TNCH_114] | 7 liên hệ cá nhân + 5 nhóm: xem trước 7 cá nhân rồi 3 nhóm đầu; Xem tất cả đủ 12 dòng |
| P4 | A | TNCH_324 | [TNCH_115] | Đúng 10 dòng (7 cá nhân + 3 nhóm): hiển thị đủ, không có Xem tất cả |
| P4 | A | TNCH_325 | [TNCH_116] | Xem tất cả hiển thị kết quả của từ khoá hiện tại sau khi đổi từ khoá |
| P4 | A | TNCH_326 | [TNCH_117] | Nhãn Thành viên với tên đúng 20 ký tự (có dấu, khoảng trắng, dấu chấm) hiển thị đủ, không có dấu ba chấm |
| P4 | A | TNCH_327 | [TNCH_118] | Tên thành viên hơn 20 ký tự: nhãn rút gọn 20 ký tự + dấu ba chấm, vẫn tìm được bằng phần sau ký tự 20 và bằng tên đầy đủ |
| P4 | A | TNCH_328 | Bỏ do trùng → giữ [TNCH_177] | Popover Chọn tài khoản: tên tài khoản nguồn đúng 20 ký tự hiển thị đủ, hơn 20 ký tự rút gọn 20 ký tự + dấu ba chấm |
| P5 | A | TNCH_401 | [TNCH_119] | Dòng nhóm 1 nguồn đang hoạt động: click mở thẳng hội thoại của nguồn đó, không hiện popover |
| P5 | A | TNCH_402 | [TNCH_120] | Ngắt kết nối nguồn duy nhất rồi click lại từ kết quả: vẫn mở thẳng, xem lịch sử, có cảnh báo, ô soạn tin bị khoá |
| P5 | A | TNCH_403 | [TNCH_121] | Nguồn duy nhất đã ngắt kết nối vẫn được xét khi tìm lại, dòng nhóm vẫn mở thẳng ở chế độ xem lịch sử |
| P5 | A | TNCH_404 | Bỏ do trùng → giữ [TNCH_047] | Nhóm có 2 hội thoại nhưng nhân sự chỉ có phạm vi trên 1 nguồn: dòng 1 chip, click mở thẳng nguồn đó |
| P5 | A | TNCH_405 | [TNCH_122] | Dòng nhóm 1 nguồn nằm ngoài 10 dòng xem trước: click trong Xem tất cả cũng mở thẳng hội thoại |
| P5 | A | TNCH_406 | [TNCH_123] | Gỡ phân công một nguồn của dòng 2 nguồn rồi tìm lại: dòng còn 1 chip, click mở thẳng nguồn còn lại |
| P5 | A | TNCH_407 | [TNCH_124] | Dòng nhóm 2 nguồn (1 ngắt kết nối, 1 hoạt động): 2 chip không +N, click mở popover thay vì mở hội thoại |
| P5 | A | TNCH_408 | [TNCH_125] | Chọn lần lượt từng nguồn trong popover: nguồn hoạt động mở chat bình thường, nguồn ngắt kết nối mở lịch sử có cảnh báo |
| P5 | A | TNCH_409 | [TNCH_126] | Dòng gộp 3 nguồn có tên hội thoại khác nhau: chọn nguồn nào mở đúng hội thoại của nguồn đó, phân công không đổi |
| P5 | A | TNCH_410 | [TNCH_127] | Dòng nhóm có 2 nguồn đều ngắt kết nối: vẫn hiện, popover không tự mở hội thoại, chọn nguồn nào xem lịch sử nguồn đó |
| P5 | A | TNCH_411 | [TNCH_128] | Tài khoản vừa chuyển Ngắt kết nối khi popover đang mở: click vẫn mở đúng hội thoại ở chế độ xem lịch sử |
| P5 | A | TNCH_412 | [TNCH_129] | Tài khoản vừa kết nối lại khi popover đang mở: click mở hội thoại theo trạng thái hiện tại, ô soạn tin dùng được |
| P5 | A | TNCH_413 | [TNCH_130] | Popover giữ thứ tự liên kết: nguồn ngắt kết nối đứng trước nguồn hoạt động không bị đổi chỗ |
| P5 | A | TNCH_414 | [TNCH_131] | Popover 8 nguồn: hai nguồn ngắt kết nối giữ đúng vị trí 2 và 6 theo thứ tự liên kết |
| P5 | A | TNCH_415 | [TNCH_132] | Đổi trạng thái kết nối rồi mở lại popover: vị trí nguồn không đổi, chỉ màu chấm đổi theo trạng thái |
| P5 | A | TNCH_416 | [TNCH_133] | Chip của nguồn có tên dài trên dòng nhóm rút gọn theo quy tắc chip hiện hành |
| P5 | A | TNCH_417 | [TNCH_134] | Nhân sự còn phân công và quyền xem: mở được cả hai hội thoại, phân công giữ nguyên |
| P5 | A | TNCH_418 | [TNCH_135] | Hội thoại bị gỡ phân công sau khi kết quả đã hiển thị: nhân sự click không mở, không chuyển sang hội thoại khác |
| P5 | A | TNCH_419 | [TNCH_136] | Hội thoại chuyển cho nhân sự khác phụ trách sau khi kết quả hiển thị: người tìm không mở được, phân công không bị đổi |
| P5 | A | TNCH_420 | [TNCH_137] | Nhân sự mất quyền xem tài khoản nguồn sau khi kết quả hiển thị: không mở hội thoại của nguồn đó |
| P5 | A | TNCH_421 | [TNCH_138] | Trong popover, nguồn vừa bị gỡ phân công không mở được và không tự chuyển sang nguồn còn lại |
| P5 | A | TNCH_422 | [TNCH_139] | Trong popover, nguồn mà nhân sự vừa mất quyền xem không mở được và không tự chuyển sang nguồn khác |
| P5 | A | TNCH_423 | [TNCH_140] | Mất quyền xem rồi tài khoản ngắt kết nối: chế độ xem lịch sử không mở hộ hội thoại ngoài quyền |
| P5 | A | TNCH_424 | [TNCH_141] | Gỡ phân công rồi gán lại trước khi click: quyền xét tại thời điểm mở nên vẫn mở được |
| P5 | A | TNCH_425 | [TNCH_142] | Nhân sự được nâng thành Admin sau khi có kết quả: hội thoại đã bị gỡ phân công vẫn mở được, không tự phân công |
| P5 | A | TNCH_426 | [TNCH_143] | Tìm lại cùng từ khoá trong 30 giây sau khi bị gỡ phân công: dòng nhóm đã mất quyền còn hiện hay không |
| P6 | A | TNCH_501 | [TNCH_144] | Mở popover dòng nhóm 8 nguồn: ô tìm trống, đủ 8 tài khoản theo thứ tự liên kết, vùng nhìn 5 dòng có thanh cuộn, SĐT dưới tên |
| P6 | A | TNCH_502 | [TNCH_145] | Dòng nhóm có đúng 5 nguồn: popover hiển thị đủ 5 dòng, không có thanh cuộn |
| P6 | A | TNCH_503 | [TNCH_146] | Popover trên 5 nguồn: cuộn giữ tiêu đề và ô tìm cố định, click tài khoản thứ 6 mở đúng hội thoại của nguồn đó |
| P6 | A | TNCH_504 | [TNCH_147] | Cuộn tới cuối danh sách: vẫn tối đa 5 dòng nhìn thấy, tài khoản cuối (ZA-08 đang hoạt động) mở đúng hội thoại |
| P6 | A | TNCH_505 | [TNCH_148] | Mở lại popover: ô tìm về trống và danh sách là toàn bộ nguồn của đúng dòng nhóm đang chọn |
| P6 | A | TNCH_506 | [TNCH_149] | Thanh cuộn theo danh sách hiện tại sau khi lọc: 6 kết quả có thanh cuộn, 3 kết quả không có |
| P6 | A | TNCH_507 | [TNCH_150] | Tìm tên nguồn bằng chữ hoa không dấu, có khoảng trắng đầu/cuối, gồm phần bị ẩn sau "…": khớp ngay, không cần Enter |
| P6 | A | TNCH_508 | [TNCH_151] | Thêm khoảng trắng giữa hai từ khác với tên đã lưu: không gộp khoảng trắng để tạo kết quả khớp |
| P6 | A | TNCH_509 | [TNCH_152] | Nhập toàn bộ tên đã lưu (dài hơn phần hiển thị) của tài khoản ngắt kết nối: khớp đúng tài khoản đó |
| P6 | A | TNCH_510 | [TNCH_153] | Từ khoá là đoạn liên tiếp nằm giữa từ: khớp mọi tên chứa đoạn đó, theo thứ tự liên kết |
| P6 | A | TNCH_511 | [TNCH_154] | Tìm tên nguồn không phân biệt chữ hoa, chữ thường và dấu: ba cách gõ cho cùng kết quả |
| P6 | A | TNCH_512 | [TNCH_155] | Kết quả lọc giữ thứ tự liên kết và không loại hay đẩy xuống tài khoản ngắt kết nối |
| P6 | A | TNCH_513 | [TNCH_156] | Chữ "đ" trong tên nguồn khớp khi gõ "d" không dấu và khi gõ "Đ" hoa |
| P6 | A | TNCH_514 | [TNCH_157] | Chỉ tìm trong nguồn của dòng nhóm đang chọn: tên hoặc số của tài khoản ngoài dòng nhóm không ra kết quả |
| P6 | A | TNCH_515 | [TNCH_158] | Admin: nguồn bị loại khỏi dòng gộp do tên không khớp cũng không tìm được trong popover, kể cả theo SĐT |
| P6 | A | TNCH_516 | [TNCH_159] | Tìm đoạn chữ số có khoảng trắng đầu/cuối: chỉ ra hai tài khoản thuộc dòng nhóm (kể cả tài khoản ngắt kết nối), tài khoản ngoài dòng không xuất hiện |
| P6 | A | TNCH_517 | [TNCH_160] | Chèn khoảng trắng giữa các chữ số ở vị trí số đã lưu không có: không bỏ khoảng trắng để tạo kết quả khớp |
| P6 | A | TNCH_518 | [TNCH_161] | Nhập dãy chữ số sau số 0 đầu, không gõ số 0: khớp đúng tài khoản, SĐT vẫn hiển thị đầy đủ |
| P6 | A | TNCH_519 | [TNCH_162] | Nhập đúng toàn bộ SĐT đã lưu: chỉ ra tài khoản có số đó |
| P6 | A | TNCH_520 | [TNCH_163] | Nhập SĐT dạng mã quốc gia: hệ thống không tự quy đổi sang đầu số nội địa |
| P6 | A | TNCH_521 | [TNCH_164] | Nhập SĐT có ký tự phân cách không có trong số đã lưu: hệ thống giữ nguyên ký tự phân cách, không khớp |
| P6 | A | TNCH_522 | [TNCH_165] | Từ khoá đúng 2 chữ số khớp đầu SĐT: ra mọi tài khoản có số chứa đoạn đó, tài khoản chưa có SĐT không xuất hiện |
| P6 | A | TNCH_523 | [TNCH_166] | Tài khoản chưa có SĐT vẫn tìm được theo tên và không hiển thị dòng SĐT |
| P6 | A | TNCH_524 | [TNCH_167] | Từ khoá số khớp cả tên và SĐT của cùng một tài khoản: tài khoản chỉ hiển thị một lần |
| P6 | A | TNCH_525 | [TNCH_168] | Từ khoá còn 1 ký tự sau khi trim: hiện gợi ý nhập từ 2 ký tự, không lọc |
| P6 | A | TNCH_526 | [TNCH_169] | Từ khoá từ 2 ký tự không khớp tài khoản nào: hiện "Không tìm thấy tài khoản" |
| P6 | A | TNCH_527 | [TNCH_170] | Xoá từ khoá, rồi nhập toàn khoảng trắng: khôi phục toàn bộ danh sách theo thứ tự liên kết, vùng nhìn 5 dòng có thanh cuộn |
| P6 | A | TNCH_528 | [TNCH_171] | Xoá từ 2 ký tự xuống 1 ký tự rồi gõ lại: trạng thái chuyển qua lại giữa kết quả lọc và gợi ý 2 ký tự |
| P6 | A | TNCH_529 | [TNCH_172] | Thu hẹp còn một tài khoản ngắt kết nối nằm sau dòng thứ 5: popover giữ mở, không tự mở hội thoại; click mở đúng lịch sử |
| P6 | A | TNCH_530 | [TNCH_173] | Thu hẹp còn một tài khoản đang hoạt động: popover vẫn giữ mở chờ click, không tự mở hội thoại |
| P6 | A | TNCH_531 | [TNCH_174] | Đổi từ khoá khi danh sách đang cuộn: danh sách trở về đầu |
| P6 | A | TNCH_532 | [TNCH_175] | Từ khoá gồm ký tự đặc biệt không bị hiểu là ký tự đại diện: hiện "Không tìm thấy tài khoản" |
| P6 | A | TNCH_533 | [TNCH_176] | Popover có tiêu đề, ô tìm ngay dưới tiêu đề với placeholder, mỗi dòng có ảnh, tên, SĐT và chấm trạng thái |
| P6 | A | TNCH_534 | [TNCH_177] | Tên tài khoản nguồn trong popover hiển thị một dòng, tối đa 20 ký tự, vượt thì rút gọn kèm "…" |
| P6 | A | TNCH_535 | [TNCH_178] | Chấm trạng thái: xanh = Đang hoạt động, đỏ = Ngắt kết nối, cùng kích thước, không nhãn chữ, không tooltip khi hover |
| P6 | A | TNCH_536 | [TNCH_179] | Đóng popover bằng Esc và bằng click ra ngoài: không mở hội thoại nào của dòng nhóm |
| P6 | A | TNCH_537 | [TNCH_180] | Tên nguồn dài trên chip dòng nhóm và trong popover: popover rút gọn 20 ký tự, chữ trên chip theo quy tắc chưa có trong tài liệu |
| P1 | B | TNCH_033 | [TNCH_181] | Gõ liên tục từng ký tự: Dev xác nhận không phát sinh lượt gọi Hub theo từng lần nhập |
| P1 | B | TNCH_034 | [TNCH_182] | Khoảng trắng đặc biệt (NBSP, tab, khoảng trắng toàn độ rộng) giữa các từ |
| P1 | B | TNCH_035 | [TNCH_183] | Từ khoá tiếng Việt dạng tổ hợp (NFD) dán từ nguồn khác |
| P1 | B | TNCH_036 | Bỏ do trùng → giữ [TNCH_194] | Ký tự có thể bị hiểu là ký tự đại diện không làm lộ hàng loạt dòng nhóm |
| P1 | B | TNCH_037 | [TNCH_184] | Từ khoá chứa thẻ HTML / thẻ script không được thực thi |
| P1 | B | TNCH_038 | [TNCH_185] | Từ khoá rất dài không làm treo trang |
| P1 | B | TNCH_039 | [TNCH_186] | Popup Nhóm chung của Thông tin tài khoản giữ nguyên sau khi có tìm nhóm chung theo tên |
| P1 | B | TNCH_040 | [TNCH_187] | Đổi tên nhóm bằng đổi tên nhanh: lần tìm sau dòng nhóm chung hiện tên mới |
| P2 | B | TNCH_127 | [TNCH_188] | Gõ, xoá, gõ lại nhanh từ khoá: không có khung hình nào lộ nhóm ngoài phạm vi của nhân sự |
| P2 | B | TNCH_128 | [TNCH_189] | Quan sát phản hồi mạng của lần tìm kiếm phía nhân sự: dữ liệu nhóm ngoài phạm vi có bị gửi về trình duyệt không |
| P2 | B | TNCH_129 | [TNCH_190] | Kết quả đang hiển thị khi nhân sự vừa bị gỡ phân công: dòng nhóm có tự biến mất mà không cần tìm lại không |
| P2 | B | TNCH_130 | [TNCH_191] | Tìm theo tên tài khoản nguồn ZA-03: ghi nhận các dòng nhóm xuất hiện qua nguồn khác nơi ZA-03 là thành viên |
| P3 | B | TNCH_237 | [TNCH_192] | Admin đổi workspace rồi gõ lại cùng từ khoá trong 30 giây: kết quả có lẫn workspace trước không |
| P3 | B | TNCH_238 | [TNCH_193] | Hội thoại đang mở khi user bị đổi từ Admin thành nhân sự: còn xem và gửi tin được không |
| P3 | B | TNCH_239 | Bỏ do trùng → giữ [TNCH_184] | Từ khoá chứa chuỗi có thẻ script ở ô tìm kiếm không thực thi mã và không làm vỡ mục Liên hệ |
| P3 | B | TNCH_240 | [TNCH_194] | Từ khoá chứa ký tự đại diện truy vấn hoặc dấu nháy không làm lộ nhóm ngoài phạm vi của nhân sự |
| P4 | B | TNCH_329 | [TNCH_195] | Dòng nhóm trong màn Xem tất cả: hiển thị và hành vi click có giống phần xem trước |
| P4 | B | TNCH_330 | [TNCH_196] | Hover nhãn Thành viên bị rút gọn: có tooltip tên đầy đủ hay không |
| P4 | B | TNCH_331 | [TNCH_197] | Phần khớp từ khoá trong nhãn Thành viên có được bôi đậm như các dòng kết quả hiện tại |
| P4 | B | TNCH_332 | [TNCH_198] | Cửa sổ hẹp: dòng nhóm có nhãn dài, 2 chip và +N không chồng lấn |
| P4 | B | TNCH_333 | [TNCH_199] | Xem tất cả 14 dòng của Admin: có phân trang không, thứ tự nối tiếp giữa các trang |
| P5 | B | TNCH_427 | [TNCH_200] | Chấm trạng thái trong popover đang mở có đổi ngay khi tài khoản ngắt kết nối không |
| P5 | B | TNCH_428 | [TNCH_201] | Sau khi chọn tài khoản hoặc mở thẳng dòng nhóm: popover, từ khoá và danh sách kết quả còn hay đóng |
| P5 | B | TNCH_429 | [TNCH_202] | Mở bị chặn do mất phân công: ghi lại thông báo hệ thống hiển thị (nếu có) và kết quả có tự làm mới không |
| P5 | B | TNCH_430 | [TNCH_203] | Chip tài khoản nguồn trên dòng nhóm có thể hiện trạng thái kết nối hay không |
| P5 | B | TNCH_431 | [TNCH_204] | Mở lại popover (không tìm lại) sau khi một nguồn mất phân công: nguồn đó còn trong danh sách không |
| P5 | B | TNCH_432 | [TNCH_205] | Click liên tiếp thật nhanh vào hai tài khoản trong popover: chỉ mở một hội thoại, không nháy qua nguồn khác |
| P6 | B | TNCH_538 | [TNCH_206] | Bàn phím: vị trí focus khi popover vừa mở và thứ tự Tab trong popover |
| P6 | B | TNCH_539 | [TNCH_207] | Bàn phím: chọn tài khoản trong popover và mở hội thoại không dùng chuột |
| P6 | B | TNCH_540 | [TNCH_208] | Đóng popover bằng Esc: focus trả về đâu |
| P6 | B | TNCH_541 | [TNCH_209] | Trình đọc màn hình và người mù màu: trạng thái kết nối chỉ phân biệt bằng màu chấm |
| P6 | B | TNCH_542 | [TNCH_210] | Cửa sổ thấp hoặc zoom 200%: popover còn giữ vùng 5 dòng, tiêu đề và ô tìm cố định |
| P6 | B | TNCH_543 | [TNCH_211] | Từ khoá 1 ký tự: danh sách tài khoản bên dưới gợi ý 2 ký tự bị ẩn hay vẫn hiện đủ |
| P6 | B | TNCH_544 | [TNCH_212] | Chuỗi có thẻ script / thẻ HTML trong ô tìm popover hiển thị như văn bản, không thực thi |
| P6 | B | TNCH_545 | [TNCH_213] | Dán từ khoá rất dài (300 ký tự) vào ô tìm popover |
| P6 | B | TNCH_546 | [TNCH_214] | Dán (Ctrl+V) từ khoá thay vì gõ: danh sách lọc ngay sau khi dán |
| P6 | B | TNCH_547 | [TNCH_215] | Perf-smoke: gõ nhanh và xoá liên tục trong popover 8 nguồn |
| P6 | B | TNCH_548 | [TNCH_216] | Perf-smoke: số request mạng phát sinh khi gõ trong ô tìm popover |
| P6 | B | TNCH_549 | [TNCH_217] | Perf-smoke: thời gian hiển thị mục Liên hệ và Xem tất cả với bộ kết quả nhóm lớn nhất của seed |
| P6 | B | TNCH_550 | [TNCH_218] | Charter X1: gõ liên tục với mạng chậm ở ô tìm chính, mở popover, rồi đổi từ khoá ô tìm chính khi popover đang mở |
| P6 | B | TNCH_551 | [TNCH_219] | Charter X2: thay đổi trạng thái kết nối ở phiên khác khi popover đang mở và đang lọc |

## Bỏ do trùng

| Case bỏ (part) | Case giữ (ID mới) | Lý do |
| --- | --- | --- |
| P1 TNCH_036 (B) | [TNCH_194] (P3 TNCH_240) | Cùng NS1, cùng ký tự đại diện `%%` / `__` ở ô tìm chính, cùng ĐO & GHI. Case giữ rộng hơn (thêm dấu nháy, đối chiếu dòng ngoài phạm vi NS1); thêm bước 4 `%a%` từ case bỏ |
| P3 TNCH_239 (B) | [TNCH_184] (P1 TNCH_037) | Cùng NS1, cùng chuỗi có thẻ script ở ô tìm chính. Case giữ có thêm vector thẻ ảnh; thêm bước 4 đối chứng `Hải Đăng` → "Nhóm TNCH-22" + Evidence console log từ case bỏ |
| P3 TNCH_203 (A) | [TNCH_019] (P1 TNCH_019) | Giống hệt: ADM1, `Bếp Trưởng` ra "Nhóm TNCH-07" / `Thảo Vy` không ra; cùng BR-02 · BR-16 (· OOS-01) |
| P4 TNCH_306 (A) | [TNCH_028] (P1 TNCH_028) | Cùng NS1, `Gấm`, G97 "Nhóm Gấm Thêu": thứ tự Liên hệ → Hội thoại → Tin nhắn, nhóm vẫn có ở Hội thoại / Tin nhắn (AC-27); case giữ trace BR-19 · AC-27 · BR-08 |
| P4 TNCH_328 (A) | [TNCH_177] (P6 TNCH_534) | Cùng popover G96 `Thục Đan`: ZA-01 / ZA-06 rút gọn 20 ký tự + "…", ZA-07 đúng 20 ký tự đủ tên (AC-15 vế tên nguồn). Case giữ thêm ZA-02 (19 ký tự) + cùng cỡ chữ; Note sửa thành vế tên nguồn của AC-15 |
| P5 TNCH_404 (A) | [TNCH_047] (P2 TNCH_116) | Cùng NS1, `Tố Như`, G18: dòng 1 chip ZA-01, bấm mở thẳng hội thoại ZA-01, không popover, không G18@ZA-04 (AC-08 · BR-17); chip "chỉ ZA-01" còn ở [TNCH_046] |
| P2 TNCH_114 (A) | [TNCH_009] (P1 TNCH_009) | Cùng NS1 + ADM1 đối chứng, `Trúc Linh` / `Tô Trúc Linh` chỉ khớp G04 ngoài phạm vi (AC-25, security-test). Case giữ có cả tên đầy đủ, một phần tên và tổng số |

## Chồng lấn một phần — giữ cả

| Cặp (ID mới) | Lý do giữ |
| --- | --- |
| [TNCH_054] ↔ [TNCH_126] | Cùng dòng gộp G23 `Bảo Thy`: [TNCH_054] = BR-06 mỗi nguồn gắn đúng hội thoại (ZA-04, ZA-01, ZA-02); [TNCH_126] = BR-17 / BR-11 thêm kiểm panel Assign trước / sau (mở không đổi phân công) |
| [TNCH_096] ↔ [TNCH_124] | `Thái Hà` G81: [TNCH_096] = BVA số chip 1 / 2 / 3 nguồn (BR-07); [TNCH_124] = AC-19 click mở popover thay vì hội thoại |
| [TNCH_131] ↔ [TNCH_144] | Popover G96 8 nguồn: [TNCH_131] = AC-16 chấm xanh / đỏ, nguồn ngắt kết nối giữ vị trí; [TNCH_144] = BR-12 ô tìm trống, vùng 5 dòng + thanh cuộn, SĐT |
| [TNCH_020] ↔ [TNCH_059] | Admin dùng chung BR-01: dữ liệu khác (`KIEU OANH` / `Trúc`, `PHAN TRUC`, ngưỡng 1 ký tự) |
| [TNCH_061] ↔ [TNCH_142] | Nhân sự → Admin: [TNCH_061] = lần tìm sau theo phạm vi Admin; [TNCH_142] = click kết quả đang hiển thị (AC-22) |
| [TNCH_043] ↔ [TNCH_092] | Đổi user trên cùng trình duyệt: NS1 → NS2 (nhân sự) vs Admin → nhân sự (rò phạm vi Admin) |
| [TNCH_085] ↔ [TNCH_189] | API tìm kiếm phiên NS1: nhóm A gửi lại request; nhóm B quan sát phản hồi mạng của chính UI |
| [TNCH_132] ↔ [TNCH_200]; [TNCH_179] ↔ [TNCH_208] | Nhóm A khẳng định theo GA-11 / BR-18; nhóm B đo hành vi chưa đặc tả (real time, focus) |
| [TNCH_012] ↔ [TNCH_153] | Khớp giữa từ: ô tìm chính (BR-01, chờ Q-18) vs ô tìm popover (BR-13 "một phần liên tiếp", đã khẳng định) |

## Rà phụ thuộc Q-17 (GA-13 chưa duyệt)

- AC-40 ([TNCH_104], P4 TNCH_313, G29 "Ông Vĩnh Khang" / "Khang Béo"): vế nguồn B không khớp tên dựa trên cùng thành viên mang tên khác nhau theo nguồn → **đã là `Chờ Q-17`** từ part, giữ nguyên; AC-40 chưa phủ.
- AC-37 nguồn D ([TNCH_069]): `Chờ Q-17` từ part, giữ nguyên.
- **[TNCH_158] (P6 TNCH_515, G24 "Khiêm Buôn Sỉ")**: bước 3–5 (không có ZA-01 trong popover, tìm "Trần Gia" / "900000" không ra ZA-01) dựa trên cùng seed G24 tên khác nhau theo nguồn như AC-37 nguồn D → **chuyển `Chờ Q-17`** khi gộp, Note thêm "KHÔNG tính phủ (vế 3–5)"; bước 1–2 đổi "click dòng Nhóm TNCH-24 A" thành "click dòng nhóm có nhãn Thành viên: Lăng Gia Khiêm" (tên dòng phụ thuộc nguồn đứng đầu). Vế BR-13 "chỉ tìm trong nguồn của dòng" vẫn phủ ở [TNCH_157].
- [TNCH_074] (AC-37 chọn nguồn B / C) không khẳng định vắng ZA-01 → giữ nhóm A.
- AC-34: chỉ có [TNCH_017] `Chờ Q-17` → **chưa phủ** (ghi ở ma trận AC và bảng Câu hỏi cần chốt của file gộp). AC-03 ([TNCH_051], [TNCH_052]) và AC-12 ([TNCH_057]) cũng chỉ có case Chờ.

## Mã Q tạm → chính thức

Số chính thức nối tiếp Q-20 (Q lớn nhất của intake §4 + TP §5.1). Nội dung đầy đủ: intake mục "Q bổ sung từ Phase 3 (18/12)".

| Mã tạm | Mã chính thức | Case (ID mới) |
| --- | --- | --- |
| Q-P1-01 | Q-21 | [TNCH_013] (Chờ) |
| Q-P2-01 (Q chung P1 / P2 / P3) | Q-22 | [TNCH_012], [TNCH_066] (Chờ); [TNCH_004], [TNCH_037], [TNCH_191] (tham chiếu) |
| Q-P2-02 | Q-23 | [TNCH_190] |
| Q-P3-01 | Q-24 | [TNCH_061], [TNCH_080], [TNCH_193], [TNCH_142] (Note thêm khi gộp) |
| Q-P3-02 | Q-25 | [TNCH_087], [TNCH_088], [TNCH_090] |
| Q-P3-03 | Q-26 | [TNCH_192] |
| Q-P4-01 | Q-27 | [TNCH_195] |
| Q-P4-02 | Q-28 | [TNCH_103], [TNCH_107] |
| Q-P5-01 | Q-29 | [TNCH_201] |
| Q-P5-02 | Q-30 | [TNCH_203] |
| Q-P5-03 | Q-31 | [TNCH_204] |
| Q-P6-01 | Q-32 | [TNCH_168], [TNCH_211] |
| Q-P6-02 | Q-33 | [TNCH_210] |
| Q-P6-03 | Q-34 | [TNCH_178], [TNCH_209] |
| Q-P6-04 | Q-35 | [TNCH_218] |

Q-23 (danh sách đang hiển thị) và Q-31 (popover mở lại) gần nghĩa nhưng hỏi hai bề mặt khác nhau → giữ 2 số, ghi "liên quan".

## Sửa nội dung khi gộp (ngoài đổi ID / mã Q)

- [TNCH_184]: thêm bước 4 đối chứng `Hải Đăng`, Data, Expected bước 4, Evidence console log (từ P3 TNCH_239).
- [TNCH_194]: thêm bước 4 `%a%`, Data, Expected bước 4 (từ P1 TNCH_036).
- [TNCH_158]: chuyển `Chờ Q-17` (xem trên).
- [TNCH_177]: Note đổi "Phủ chính AC-15 … ở P4" → vế tên tài khoản nguồn của AC-15, vế nhãn ở [TNCH_117], [TNCH_118]; Loại thêm BVA 20 / > 20.
- [TNCH_142]: Note thêm `❓ Cần chốt: Q-24 (không chặn)` (bước 4 đã có nhánh "bắt đăng nhập lại → NA" nhưng chưa ghi Q).
- Tham chiếu part trong Note đổi sang ID: [TNCH_036] ("thuộc P1" → [TNCH_021]), [TNCH_045] và [TNCH_190] ("thuộc P5" → [TNCH_135]), [TNCH_189] ("thuộc P3" → [TNCH_085]–[TNCH_091]), [TNCH_068] ("part P2" → [TNCH_046]), [TNCH_109] ("part P3" → [TNCH_076]–[TNCH_079]), [TNCH_219] ("P5" → [TNCH_128]).

## Không thêm case mới

Vế BR / AC chưa có case nhóm A đều cần seed mới hoặc chờ Q: AC-03 / AC-12 / AC-34 / AC-40 / AC-37 nguồn D (Q-17), AC-11 (Q-05), BR-03 "TK Zalo đã huỷ liên kết" (chưa có seed), BR-06 / GA-04 nhiều thành viên khác tên cùng khớp (chưa có seed), BR-08 nhiều người phụ trách (Q-19). Không tự thêm seed ở file case → báo planner.

## Case thêm sau quyết định Hồng 18/12

> Brief `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` mục "Quyết định của Hồng sau đợt 2 (18/12)": chỉ viết case mới cho seed mới (TP §3.3 ZA-X9 / GX9; §3.5 D G110–G115; §3.6 T42–T45), nối cuối từng nhóm, không gộp / sắp lại case cũ. GP01…GP60 (T46) đã dùng ở case perf (số mới [TNCH_221]) → không thêm case. GA-13 / GA-14 chưa duyệt → không làm căn cứ Expected.

| ID | Nhóm | Seed / bảng TP | Trace BR | Chờ | Purpose |
| --- | --- | --- | --- | --- | --- |
| [TNCH_181] | A | G110, G111, G112, G96 · T42 | BR-08 · AC-40 · BR-04 · BR-03 | Chờ Q-22 (vế G110 / G96; KHÔNG tính phủ) | Admin: nguồn bị loại vì người khớp là chính tài khoản nguồn (G110@ZA-08) không làm dòng được ưu tiên và không đổi thời điểm sắp xếp |
| [TNCH_182] | A | G113 · T43 | BR-06 · GA-04 · BR-07 | — | Một nhóm có hai thành viên khác tên cùng khớp từ khoá (G113): hiển thị 2 dòng riêng, mỗi dòng một tên, không gộp |
| [TNCH_183] | A | ZA-X9 / GX9 (đã Xóa), G115 · T45 (ADM1) | BR-03 · BR-04 | — (Q-36 không chặn) | Admin không thấy nhóm của tài khoản Zalo đã ngắt kết nối rồi xoá khỏi workspace (GX9@ZA-X9); nhóm đối chứng G115 vẫn hiện |
| [TNCH_184] | A | ZA-X9 / GX9 (đã Xóa), G115 · T45 (NS1) | BR-03 · BR-04 | — (Q-36 không chặn) | Nhân sự từng phụ trách hội thoại của tài khoản Zalo đã xoá khỏi workspace không còn thấy nhóm đó khi tìm; nhóm đối chứng G115 vẫn hiện |
| [TNCH_224] | B | G114 · T44 | BR-06 (liên quan) · GA-04 | — (ĐO & GHI, Q-07 không chặn) | Hai người khác nhau trùng tên đầy đủ trong cùng một nhóm (G114): ghi nhận số dòng nhóm hiển thị |

Không viết case riêng cho T42a (NS1 `Miền Nam`): vế khẳng định được (NS1 không thấy G110 / G111 / G112) cùng bản chất [TNCH_009]; vế dòng Nhóm TNCH-96 phụ thuộc Q-22(a). Q mới: **Q-36** (không chặn) — tài khoản Zalo "không còn liên kết" với workspace ứng với trạng thái nào của G001 (case dùng trạng thái đã Xóa); nối vào intake mục "Q bổ sung từ Phase 3".

### Đổi số nhóm B (cũ → mới)

Nội dung case giữ nguyên, chỉ đổi số; mọi tham chiếu trong file chính (bảng case, Câu hỏi cần chốt, Thống kê, ma trận, Quy ước dữ liệu, Ảnh hưởng chéo, danh sách hard gate) và bảng Q trong intake đã đổi. Dòng Lịch sử cập nhật cũ giữ số cũ. TP và REVIEW **không sửa** (còn số cũ, vd TP §3.6 T46 / §7 "[TNCH_217]" = [TNCH_221] hiện hành).

| ID cũ | ID mới | Purpose |
| --- | --- | --- |
| [TNCH_181] | [TNCH_185] | Gõ liên tục từng ký tự: Dev xác nhận không phát sinh lượt gọi Hub theo từng lần nhập |
| [TNCH_182] | [TNCH_186] | Khoảng trắng đặc biệt (NBSP, tab, khoảng trắng toàn độ rộng) giữa các từ |
| [TNCH_183] | [TNCH_187] | Từ khoá tiếng Việt dạng tổ hợp (NFD) dán từ nguồn khác |
| [TNCH_184] | [TNCH_188] | Từ khoá chứa thẻ HTML / thẻ script không được thực thi |
| [TNCH_185] | [TNCH_189] | Từ khoá rất dài không làm treo trang |
| [TNCH_186] | [TNCH_190] | Popup Nhóm chung của Thông tin tài khoản giữ nguyên sau khi có tìm nhóm chung theo tên |
| [TNCH_187] | [TNCH_191] | Đổi tên nhóm bằng đổi tên nhanh: lần tìm sau dòng nhóm chung hiện tên mới |
| [TNCH_188] | [TNCH_192] | Gõ, xoá, gõ lại nhanh từ khoá: không có khung hình nào lộ nhóm ngoài phạm vi của nhân sự |
| [TNCH_189] | [TNCH_193] | Quan sát phản hồi mạng của lần tìm kiếm phía nhân sự: dữ liệu nhóm ngoài phạm vi có bị gửi về trình duyệt không |
| [TNCH_190] | [TNCH_194] | Kết quả đang hiển thị khi nhân sự vừa bị gỡ phân công: dòng nhóm có tự biến mất mà không cần tìm lại không |
| [TNCH_191] | [TNCH_195] | Tìm theo tên tài khoản nguồn ZA-03: ghi nhận các dòng nhóm xuất hiện qua nguồn khác nơi ZA-03 là thành viên |
| [TNCH_192] | [TNCH_196] | Admin đổi workspace rồi gõ lại cùng từ khoá trong 30 giây: kết quả có lẫn workspace trước không |
| [TNCH_193] | [TNCH_197] | Hội thoại đang mở khi user bị đổi từ Admin thành nhân sự: còn xem và gửi tin được không |
| [TNCH_194] | [TNCH_198] | Từ khoá chứa ký tự đại diện truy vấn hoặc dấu nháy không làm lộ nhóm ngoài phạm vi của nhân sự |
| [TNCH_195] | [TNCH_199] | Dòng nhóm trong màn Xem tất cả: hiển thị và hành vi click có giống phần xem trước |
| [TNCH_196] | [TNCH_200] | Hover nhãn Thành viên bị rút gọn: có tooltip tên đầy đủ hay không |
| [TNCH_197] | [TNCH_201] | Phần khớp từ khoá trong nhãn Thành viên có được bôi đậm như các dòng kết quả hiện tại |
| [TNCH_198] | [TNCH_202] | Cửa sổ hẹp: dòng nhóm có nhãn dài, 2 chip và +N không chồng lấn |
| [TNCH_199] | [TNCH_203] | Xem tất cả 14 dòng của Admin: có phân trang không, thứ tự nối tiếp giữa các trang |
| [TNCH_200] | [TNCH_204] | Chấm trạng thái trong popover đang mở có đổi ngay khi tài khoản ngắt kết nối không |
| [TNCH_201] | [TNCH_205] | Sau khi chọn tài khoản hoặc mở thẳng dòng nhóm: popover, từ khoá và danh sách kết quả còn hay đóng |
| [TNCH_202] | [TNCH_206] | Mở bị chặn do mất phân công: ghi lại thông báo hệ thống hiển thị (nếu có) và kết quả có tự làm mới không |
| [TNCH_203] | [TNCH_207] | Chip tài khoản nguồn trên dòng nhóm có thể hiện trạng thái kết nối hay không |
| [TNCH_204] | [TNCH_208] | Mở lại popover (không tìm lại) sau khi một nguồn mất phân công: nguồn đó còn trong danh sách không |
| [TNCH_205] | [TNCH_209] | Click liên tiếp thật nhanh vào hai tài khoản trong popover: chỉ mở một hội thoại, không nháy qua nguồn khác |
| [TNCH_206] | [TNCH_210] | Bàn phím: vị trí focus khi popover vừa mở và thứ tự Tab trong popover |
| [TNCH_207] | [TNCH_211] | Bàn phím: chọn tài khoản trong popover và mở hội thoại không dùng chuột |
| [TNCH_208] | [TNCH_212] | Đóng popover bằng Esc: focus trả về đâu |
| [TNCH_209] | [TNCH_213] | Trình đọc màn hình và người mù màu: trạng thái kết nối chỉ phân biệt bằng màu chấm |
| [TNCH_210] | [TNCH_214] | Cửa sổ thấp hoặc zoom 200%: popover còn giữ vùng 5 dòng, tiêu đề và ô tìm cố định |
| [TNCH_211] | [TNCH_215] | Từ khoá 1 ký tự: danh sách tài khoản bên dưới gợi ý 2 ký tự bị ẩn hay vẫn hiện đủ |
| [TNCH_212] | [TNCH_216] | Chuỗi có thẻ script / thẻ HTML trong ô tìm popover hiển thị như văn bản, không thực thi |
| [TNCH_213] | [TNCH_217] | Dán từ khoá rất dài (300 ký tự) vào ô tìm popover |
| [TNCH_214] | [TNCH_218] | Dán (Ctrl+V) từ khoá thay vì gõ: danh sách lọc ngay sau khi dán |
| [TNCH_215] | [TNCH_219] | Perf-smoke: gõ nhanh và xoá liên tục trong popover 8 nguồn |
| [TNCH_216] | [TNCH_220] | Perf-smoke: số request mạng phát sinh khi gõ trong ô tìm popover |
| [TNCH_217] | [TNCH_221] | Perf-smoke: thời gian hiển thị mục Liên hệ và Xem tất cả với ~60 dòng nhóm cho một từ khoá (Admin 60 dòng, nhân sự 30 dòng) |
| [TNCH_218] | [TNCH_222] | Charter X1: gõ liên tục với mạng chậm ở ô tìm chính, mở popover, rồi đổi từ khoá ô tìm chính khi popover đang mở |
| [TNCH_219] | [TNCH_223] | Charter X2: thay đổi trạng thái kết nối ở phiên khác khi popover đang mở và đang lọc |
