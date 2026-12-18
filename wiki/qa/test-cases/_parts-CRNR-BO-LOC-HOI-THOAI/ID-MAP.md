# ID-MAP — CRNR-BO-LOC-HOI-THOAI: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator (run OUTLINE-1712 đợt 2) ngày 18/12/2026 (qa-test-case-writer). File gộp: `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md`. File part `CRNR-BO-LOC-HOI-THOAI-P1…P4.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P2 → P3 → P4, rồi nhóm B P1 → P2 → P3 → P4, liên tục `[BLHT_001]`…`[BLHT_160]`. Mọi tham chiếu chéo ID trong Steps / Expected / Note (kể cả dạng "thuộc P2", "(P3)", "case của part khác") đã đổi sang ID mới; mọi mã Q tạm đã đổi sang Q chính thức.

Tổng: 161 dòng part (P1 23 A + 13 B; P2 35 A + 6 B; P3 28 A + 9 B; P4 32 A + 15 B) → **160 case** (nhóm A 118, nhóm B 42). Bỏ do trùng: **1**. Chuyển nhóm: **0**. Case mới: **0** (rà intake §2.1–§2.2: mọi BR / AC / vế BR không AC đều đã có case nhóm A — không thêm case).

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | BLHT_001 | [BLHT_001] | Bố cục mới: Nhắc hẹn rồi Tạo nhóm bên phải ô Tìm kiếm; dropdown lọc nhanh và nút Phân loại ở hàng dưới |
| P1 | A | BLHT_002 | [BLHT_002] | Hàng tab cũ và icon lọc thẻ cạnh ô Tìm kiếm không còn sau khi đổi bố cục |
| P1 | A | BLHT_003 | [BLHT_003] | Bấm "Phân loại" mở popup lọc tài khoản Zalo và thẻ hiện tại, giữ lựa chọn khi mở lại |
| P1 | A | BLHT_004 | [BLHT_004] | AC-01: menu 5 mục đúng thứ tự, tick mục đang chọn; chọn Cá nhân rồi Nhóm chỉ áp dụng Nhóm |
| P1 | A | BLHT_005 | [BLHT_005] | Lần đầu dùng sau khi triển khai, dropdown mặc định "Tất cả" và danh sách gồm cả nhóm lẫn 1:1 |
| P1 | A | BLHT_006 | [BLHT_006] | Dropdown hiển thị đúng tên và menu tick đúng mục vừa chọn với cả 5 mục |
| P1 | A | BLHT_007 | [BLHT_007] | Bấm lại đúng mục đang chọn: menu đóng, giữ nguyên mục và kết quả |
| P1 | A | BLHT_008 | [BLHT_008] | Chọn lại "Tất cả" bỏ điều kiện lọc nhanh, danh sách có lại nhóm, tài khoản trong Phân loại giữ nguyên |
| P1 | A | BLHT_009 | [BLHT_009] | Chọn mục mới thay thế mục cũ: Chưa đọc → Cá nhân không giao, không cộng hai điều kiện |
| P1 | A | BLHT_010 | [BLHT_010] | Giữ Ctrl / Shift khi chọn vẫn chỉ áp dụng một mục (không chọn đồng thời nhiều mục) |
| P1 | A | BLHT_011 | [BLHT_011] | Cá nhân của Lan Anh gồm đúng các hội thoại 1:1, không nhóm, không My Documents |
| P1 | A | BLHT_012 | [BLHT_012] | Cá nhân gồm cả hội thoại chưa đọc lẫn đã đọc, số chưa đọc giữ như ở Tất cả |
| P1 | A | BLHT_013 | [BLHT_013] | Cá nhân khi không chọn tài khoản cụ thể: 1:1 của mọi tài khoản, không nhóm, không My Documents |
| P1 | A | BLHT_014 | [BLHT_014] | Nhóm và My Documents vừa có tin mới nhất vẫn không lọt vào Cá nhân |
| P1 | A | BLHT_015 | [BLHT_015] | Hội thoại 1:1 với tài khoản OA có thuộc Cá nhân hay không |
| P1 | A | BLHT_016 | [BLHT_016] | AC-02: Cá nhân của nhân viên chỉ gồm 1:1 trong quyền, loại nhóm, My Documents và 1:1 ngoài quyền |
| P1 | A | BLHT_017 | [BLHT_017] | Cá nhân của nhân viên trong từng tài khoản không lộ 1:1 gán người khác hoặc chưa gán |
| P1 | A | BLHT_018 | [BLHT_018] | Đổi lần lượt 5 mục lọc nhanh, nhân viên chỉ thấy hội thoại trong quyền ở mọi mục |
| P1 | A | BLHT_019 | [BLHT_019] | Cá nhân kèm thẻ VIP của nhân viên không lộ hội thoại VIP ngoài quyền |
| P1 | A | BLHT_020 | [BLHT_020] | AC-19: người chưa kết bạn có trong cả Cá nhân và Người lạ, bạn bè chỉ có trong Cá nhân |
| P1 | A | BLHT_021 | [BLHT_021] | Người chưa kết bạn đã từng trả lời vẫn thuộc Cá nhân nhưng không nằm trong Người lạ |
| P1 | A | BLHT_022 | [BLHT_022] | Người chưa kết bạn chưa từng trả lời: có trong Cá nhân; có trong Tất cả / Chưa đọc hay không chờ BA |
| P1 | A | BLHT_023 | [BLHT_023] | Mục Người lạ trong dropdown còn chia "Tin nhắn từ người lạ" / "Tài khoản OA" không, OA nằm ở đâu |
| P2 | A | BLHT_101 | [BLHT_024] | Cá nhân + Lan Anh + VIP chỉ ra 1:1 khớp cả hai điều kiện; chọn lại Tất cả ra thêm nhóm khớp và giữ Phân loại |
| P2 | A | BLHT_102 | [BLHT_025] | Đổi lần lượt Cá nhân → Nhóm → Chưa đọc → Người lạ vẫn giữ tài khoản Lan Anh và thẻ VIP |
| P2 | A | BLHT_103 | [BLHT_026] | Đang chọn Cá nhân, đổi tài khoản Minh Anh → Hải Vy → Bích Giang: dropdown giữ Cá nhân, danh sách chỉ còn 1:1 của tài khoản mới |
| P2 | A | BLHT_104 | [BLHT_027] | Đang chọn Cá nhân + Minh Anh, chọn VIP, đổi sang Đối tác rồi bỏ hết thẻ: danh sách thu hẹp và mở lại đúng, dropdown giữ Cá nhân |
| P2 | A | BLHT_105 | [BLHT_028] | Cá nhân + Lan Anh + hai thẻ VIP, Đối tác: ra 1:1 mang bất kỳ thẻ nào, hội thoại mang cả hai thẻ chỉ một dòng |
| P2 | A | BLHT_106 | [BLHT_029] | Chọn lại Tất cả khi Phân loại chỉ có tài khoản Minh Anh: bỏ điều kiện Cá nhân, giữ tài khoản, nhóm hiện lại |
| P2 | A | BLHT_107 | [BLHT_030] | Lan Anh không thẻ: so Cá nhân với Tất cả khi có người chưa kết bạn chưa từng trả lời (Tạ Minh Khôi) |
| P2 | A | BLHT_108 | [BLHT_031] | Chưa đọc kết hợp tài khoản Minh Anh rồi Hải Vy chỉ ra hội thoại chưa đọc của đúng tài khoản đó (hồi quy G003 AF01) |
| P2 | A | BLHT_109 | [BLHT_032] | Chưa đọc + Lan Anh: ra hội thoại chưa đọc của Lan Anh, phần người chưa kết bạn chưa từng trả lời chờ Q-01 |
| P2 | A | BLHT_110 | [BLHT_033] | Xóa lọc khi đang Cá nhân + thẻ VIP (tài khoản "Tất cả tài khoản"): bỏ hết thẻ, giữ Cá nhân |
| P2 | A | BLHT_111 | [BLHT_034] | Xóa lọc khi đang Nhóm + hai thẻ VIP, Đối tác: bỏ cả hai thẻ một lần, giữ Nhóm, ra đủ nhóm của mọi tài khoản |
| P2 | A | BLHT_112 | [BLHT_035] | Xóa lọc khi đang Cá nhân + Lan Anh + VIP: thẻ bỏ, giữ Cá nhân; tài khoản và danh sách sau Xóa lọc chờ Q-03 |
| P2 | A | BLHT_113 | [BLHT_036] | Chỉ lọc tài khoản Minh Anh (không thẻ) khi đang Nhóm: nút Xóa lọc có hiển thị không và bấm thì tài khoản ra sao — chờ Q-03 |
| P2 | A | BLHT_114 | [BLHT_037] | Cá nhân + Bích Giang có ghim: 1:1 ghim đứng đầu, nhóm ghim không xuất hiện, mọi dòng tải thêm đều là 1:1 |
| P2 | A | BLHT_115 | [BLHT_038] | Cá nhân + Bích Giang: mỗi lần tải đủ 20 hội thoại 1:1 khớp (lọc trước khi tải từng phần), không có lần tải thiếu do nhóm bị loại |
| P2 | A | BLHT_116 | [BLHT_039] | Nhóm + Bích Giang (15 nhóm, ít hơn một lần tải): hiển thị đủ 15 nhóm ngay lần đầu, cuộn không tải thêm dòng ngoài điều kiện |
| P2 | A | BLHT_117 | [BLHT_040] | Cá nhân + Bích Giang + VIP: tải thêm chỉ ra 1:1 mang VIP (Khách BG 001–045), không có 046–055 |
| P2 | A | BLHT_118 | [BLHT_041] | Tất cả + Bích Giang (hồi quy): 1:1 và nhóm xen kẽ theo tin cuối, tải hết đủ 55 khách + 15 nhóm không trùng |
| P2 | A | BLHT_119 | [BLHT_042] | Lan Anh có ghim 1:1 và ghim nhóm: Cá nhân chỉ ưu tiên 1:1 ghim, Nhóm chỉ ưu tiên nhóm ghim |
| P2 | A | BLHT_120 | [BLHT_043] | Hội thoại đang ghim nhưng không khớp thẻ hoặc tài khoản đang lọc không xuất hiện ở Cá nhân / Nhóm |
| P2 | A | BLHT_121 | [BLHT_044] | Tất cả + Lan Anh + VIP có ghim: cả 1:1 ghim và nhóm ghim khớp đều được ưu tiên lên đầu |
| P2 | A | BLHT_122 | [BLHT_045] | Chưa đọc + Lan Anh + VIP có ghim: nhóm ghim chưa đọc đứng đầu, 1:1 ghim đã đọc không xuất hiện |
| P2 | A | BLHT_123 | [BLHT_046] | Ghim 1:1 vốn nằm ở lần tải thứ 3 (Khách BG 050): đứng đầu ngay lần tải đầu của Cá nhân và không lặp lại khi tải tới vị trí cũ |
| P2 | A | BLHT_124 | [BLHT_047] | SEC-5: Ngô Thu Hà tải thêm Cá nhân Bích Giang: mọi lần tải chỉ ra hội thoại gán cho mình (001–030), lần cuối không lộ 031+ |
| P2 | A | BLHT_125 | [BLHT_048] | SEC-6: Ngô Thu Hà lọc Cá nhân + Bích Giang + VIP: "Khách BG 031–045" cùng mang VIP vẫn không xuất hiện ở bất kỳ lần tải nào |
| P2 | A | BLHT_126 | [BLHT_049] | Ngô Thu Hà chọn Cá nhân với "Tất cả tài khoản": 36 hội thoại 1:1 trong quyền qua 2 lần tải, không lộ hội thoại Hải Vy hay gán người khác |
| P2 | A | BLHT_127 | [BLHT_050] | Ngô Thu Hà ở Nhóm và Tất cả của Bích Giang: chỉ nhóm / hội thoại được gán, tải thêm không lộ phần gán Hoàng Minh Đức |
| P2 | A | BLHT_128 | [BLHT_051] | Đang lọc Cá nhân + Lan Anh + VIP: tin mới của nhóm không đưa nhóm vào danh sách, tin mới 1:1 cập nhật dòng theo thứ tự |
| P2 | A | BLHT_129 | [BLHT_052] | Tin mới của 1:1 đang ở cuối danh sách Cá nhân (Phạm Quốc Bảo) đưa dòng đó lên đầu |
| P2 | A | BLHT_130 | [BLHT_053] | Tin mới của 1:1 không mang VIP hoặc thuộc tài khoản khác không làm dòng đó xuất hiện trong Cá nhân + Lan Anh + VIP |
| P2 | A | BLHT_131 | [BLHT_054] | Cá nhân không lọc tài khoản / thẻ: tin mới của nhóm không đưa nhóm vào; chuyển Tất cả thấy nhóm lên đầu với tin mới |
| P2 | A | BLHT_132 | [BLHT_055] | Tin mới từ người chưa kết bạn (Hồ Thanh Tùng) khi đang Cá nhân + Lan Anh đưa dòng đó lên đầu |
| P2 | A | BLHT_133 | [BLHT_056] | Người chưa kết bạn nhắn lần đầu cho Lan Anh khi đang Cá nhân: hội thoại 1:1 mới xuất hiện ở đầu danh sách |
| P2 | A | BLHT_134 | [BLHT_057] | Cá nhân + Lan Anh + VIP có 1:1 ghim: tin mới của 1:1 khác không vượt lên trên dòng ghim |
| P2 | A | BLHT_135 | [BLHT_058] | Tin mới của 1:1 chưa được tải (Khách BG 050 ở lần tải thứ 3) đưa dòng lên đầu Cá nhân và không lặp lại khi tải tiếp |
| P3 | A | BLHT_201 | [BLHT_059] | Đang mở nhóm có nháp, tệp, vị trí đọc rồi chọn Cá nhân → danh sách đổi, khung chat giữ nguyên nhóm |
| P3 | A | BLHT_202 | [BLHT_060] | Sau khi lọc loại nhóm đang mở, vẫn gõ tiếp nháp, gỡ/đính lại tệp và cuộn đọc tiếp trong nhóm đó |
| P3 | A | BLHT_203 | [BLHT_061] | Gửi nháp và tệp sau khi lọc → tin vào đúng nhóm đang mở, không vào hội thoại đầu danh sách |
| P3 | A | BLHT_204 | [BLHT_062] | Đang mở My Documents rồi chọn Cá nhân, Nhóm → khung chat giữ My Documents dù không thuộc kết quả |
| P3 | A | BLHT_205 | [BLHT_063] | Đang mở nhóm không có thẻ, chọn rồi bỏ thẻ Đối tác → danh sách đổi theo thẻ, khung chat giữ nhóm |
| P3 | A | BLHT_206 | [BLHT_064] | Đang mở nhóm, lọc VIP + Cá nhân rồi Xóa lọc → thẻ bỏ, dropdown giữ Cá nhân, khung chat giữ nhóm |
| P3 | A | BLHT_207 | [BLHT_065] | Đang mở hội thoại 1:1, chọn Nhóm khi chỉ có một nhóm chưa đọc → chỉ hiện nhóm đó, khung chat và chưa đọc giữ nguyên |
| P3 | A | BLHT_208 | [BLHT_066] | Đang mở 1:1, lần lượt chọn Chưa đọc, Người lạ, Cá nhân (hai lần), Nhóm, Tất cả → không lần nào tự chuyển hội thoại |
| P3 | A | BLHT_209 | [BLHT_067] | Đang mở 1:1, lọc đến kết quả rỗng ở mục Nhóm → chỉ danh sách hiện trạng thái rỗng, khung chat giữ nguyên |
| P3 | A | BLHT_210 | [BLHT_068] | Đổi tài khoản Lan Anh → Minh Anh → Lan Anh khi đang mở hội thoại của Lan Anh → khung chat giữ, dòng quay lại |
| P3 | A | BLHT_211 | [BLHT_069] | Đang lọc Cá nhân và mở nhóm của Lan Anh, đổi sang Hải Vy rồi Tất cả tài khoản → danh sách theo tài khoản, khung chat giữ nhóm |
| P3 | A | BLHT_212 | [BLHT_070] | Đang mở 1:1 của Lan Anh, lọc Minh Anh + VIP còn đúng một hội thoại chưa đọc → không tự chuyển, hội thoại đó vẫn chưa đọc |
| P3 | A | BLHT_213 | [BLHT_071] | Chọn VIP, bỏ VIP, chọn lại VIP rồi Xóa lọc khi đang mở 1:1 không có VIP → khung chat giữ ở cả ba bước |
| P3 | A | BLHT_214 | [BLHT_072] | Đang mở 1:1 mang VIP + Đối tác, bật/tắt lần lượt Khách mới và Đối tác → dòng ra/vào danh sách, khung chat giữ |
| P3 | A | BLHT_215 | [BLHT_073] | Xóa lọc khi đang lọc Lan Anh + VIP và mở 1:1: tài khoản trong Phân loại sau Xóa lọc |
| P3 | A | BLHT_216 | [BLHT_074] | Chưa chọn hội thoại, chọn Cá nhân khi dòng đầu là nhóm chưa đọc → không tự mở hội thoại nào, chưa đọc giữ nguyên |
| P3 | A | BLHT_217 | [BLHT_075] | Chưa chọn hội thoại, lần lượt chọn Chưa đọc, Nhóm, Người lạ → không mở hội thoại đầu tiên như hành vi cũ |
| P3 | A | BLHT_218 | [BLHT_076] | Chưa chọn hội thoại, Cá nhân chỉ còn một hội thoại chưa đọc → không tự mở, vẫn chưa đọc |
| P3 | A | BLHT_219 | [BLHT_077] | Chưa chọn hội thoại, lọc đến kết quả rỗng ở Chưa đọc rồi bỏ thẻ → khung chat giữ trạng thái chưa chọn |
| P3 | A | BLHT_220 | [BLHT_078] | Chưa chọn hội thoại, chọn Lan Anh, chọn VIP, bỏ VIP, Xóa lọc → cả bốn bước giữ trạng thái chưa chọn và chưa đọc |
| P3 | A | BLHT_221 | [BLHT_079] | Chưa chọn hội thoại, Xóa lọc khi đang lọc Lan Anh + VIP: tài khoản trong Phân loại sau Xóa lọc |
| P3 | A | BLHT_222 | [BLHT_080] | Chưa chọn hội thoại, đang lọc Nhóm đổi tài khoản sang Minh Anh còn một nhóm chưa đọc → không tự mở |
| P3 | A | BLHT_223 | [BLHT_081] | Lọc ra/vào các hội thoại chưa đọc ở phiên 1 không làm chúng thành đã đọc khi xem ở phiên 2 |
| P3 | A | BLHT_224 | [BLHT_082] | Chưa chọn hội thoại, sau khi lọc Cá nhân click một dòng → mở đúng hội thoại đó, bộ lọc giữ |
| P3 | A | BLHT_225 | [BLHT_083] | Đang lọc Cá nhân, khung chat mở nhóm ngoài kết quả, click dòng 1:1 → mở hội thoại đó, bộ lọc giữ; lọc tiếp vẫn giữ hội thoại mới |
| P3 | A | BLHT_226 | [BLHT_084] | Nhân viên chỉ có quyền một phần lọc khi đang mở hội thoại → khung chat giữ, danh sách chỉ có hội thoại trong quyền |
| P3 | A | BLHT_227 | [BLHT_085] | Đang đọc tin cũ nhất (đã tải thêm lịch sử) khi lọc → giữ vị trí, không nhảy về tin mới nhất |
| P3 | A | BLHT_228 | [BLHT_086] | Chuỗi 8 thao tác lọc hỗn hợp khi đang mở 1:1 → nháp, tệp, vị trí đọc giữ đến cuối chuỗi |
| P4 | A | BLHT_301 | [BLHT_087] | Đổi mục dropdown khi danh sách đang cuộn sâu → danh sách hiển thị lại từ đầu |
| P4 | A | BLHT_302 | [BLHT_088] | Đổi tài khoản / chọn thẻ / bỏ thẻ trong Phân loại khi đang cuộn sâu → danh sách về đầu |
| P4 | A | BLHT_303 | [BLHT_089] | Chọn Cá nhân rồi Nhóm khi Cá nhân chưa tải xong → kết quả Cá nhân đến muộn không ghi đè danh sách Nhóm |
| P4 | A | BLHT_304 | [BLHT_090] | Đổi lọc liên tiếp sang Nhóm có kết quả rỗng → trạng thái rỗng chỉ hiện sau khi Nhóm tải xong, Cá nhân đến muộn không ghi đè |
| P4 | A | BLHT_305 | [BLHT_091] | Chọn thẻ rồi đổi mục dropdown khi kết quả thẻ chưa về → chỉ hiển thị kết quả của tổ hợp điều kiện cuối |
| P4 | A | BLHT_306 | [BLHT_092] | Chữ rỗng của Cá nhân chỉ hiện khi kết quả Cá nhân đã tải xong |
| P4 | A | BLHT_307 | [BLHT_093] | Cá nhân rỗng khi đang mở nhóm → chữ rỗng ở danh sách, khung chat giữ nhóm cùng bản nháp, tệp, vị trí đọc |
| P4 | A | BLHT_308 | [BLHT_094] | Cá nhân rỗng khi chưa chọn hội thoại → chữ rỗng ở danh sách, khung giữa vẫn chưa chọn |
| P4 | A | BLHT_309 | [BLHT_095] | Đang ở Cá nhân, đổi thẻ làm kết quả rỗng rồi thêm thẻ để có lại kết quả |
| P4 | A | BLHT_310 | [BLHT_096] | Rời trạng thái rỗng của Cá nhân bằng dropdown rồi quay lại |
| P4 | A | BLHT_311 | [BLHT_097] | Hội thoại 1:1 duy nhất khớp điều kiện nằm ngoài quyền → U-NV thấy chữ rỗng, không thấy hội thoại đó |
| P4 | A | BLHT_312 | [BLHT_098] | Trạng thái rỗng của Nhóm / Chưa đọc / Người lạ / Tất cả giữ chữ như trước CR, không dùng chữ của Cá nhân |
| P4 | A | BLHT_313 | [BLHT_099] | Tự gỡ thẻ VIP của hội thoại đang mở khi đang lọc VIP → dòng biến mất, khung chat giữ nguyên |
| P4 | A | BLHT_314 | [BLHT_100] | Phiên khác gỡ thẻ VIP của hội thoại đang mở khi đang lọc Cá nhân + VIP → dòng biến mất, khung chat giữ |
| P4 | A | BLHT_315 | [BLHT_101] | Đọc hội thoại trong mục Chưa đọc → thời điểm hội thoại rời danh sách theo logic hiện tại, khung chat giữ |
| P4 | A | BLHT_316 | [BLHT_102] | Mất quyền (gỡ gán) hội thoại 1:1 đang mở đã bị lọc ra khỏi danh sách |
| P4 | A | BLHT_317 | [BLHT_103] | Mất quyền do bị gỡ phân quyền tài khoản Zalo khi đang mở hội thoại 1:1 đã bị lọc ra |
| P4 | A | BLHT_318 | [BLHT_104] | Mất quyền một hội thoại không mở → hội thoại đó không còn ở mọi mục lọc kể cả sau tải lại, khung chat đang mở giữ nguyên |
| P4 | A | BLHT_319 | [BLHT_105] | Mở nhóm từ kết quả tìm kiếm khi đang lọc Cá nhân, thoát tìm kiếm về lại danh sách Cá nhân |
| P4 | A | BLHT_320 | [BLHT_106] | Mở kết quả nhóm Tin nhắn thuộc nhóm ngoài bộ lọc → nhảy tới đúng tin, giữ bộ lọc |
| P4 | A | BLHT_321 | [BLHT_107] | Kết quả tìm kiếm không bị giới hạn bởi tài khoản và thẻ đang lọc trong Phân loại |
| P4 | A | BLHT_322 | [BLHT_108] | Tìm và mở hội thoại khi danh sách Cá nhân đang rỗng, thoát tìm kiếm thì trạng thái rỗng hiện lại |
| P4 | A | BLHT_323 | [BLHT_109] | Tìm kiếm rồi thoát mà không chọn kết quả khi chưa mở hội thoại → không tự mở, danh sách theo bộ lọc |
| P4 | A | BLHT_324 | [BLHT_110] | Mở hội thoại ngoài bộ lọc từ Nhắc hẹn → danh sách trái giữ bộ lọc đang chọn |
| P4 | A | BLHT_325 | [BLHT_111] | Nghiệp vụ popup Nhắc hẹn giữ như trước CR khi mở từ vị trí mới, đóng popup không đổi bộ lọc |
| P4 | A | BLHT_326 | [BLHT_112] | Tạo nhóm khi đang lọc Cá nhân → nhóm mới mở ở khung chat, danh sách vẫn là kết quả Cá nhân |
| P4 | A | BLHT_327 | [BLHT_113] | Tạo nhóm khi đang lọc Nhóm + VIP → nhóm mới không thẻ không vào danh sách tới khi bỏ thẻ |
| P4 | A | BLHT_328 | [BLHT_114] | Tải lại trang khi đang lọc Cá nhân + Lan Anh + VIP → giữ cả 3 giá trị và đúng danh sách |
| P4 | A | BLHT_329 | [BLHT_115] | Tải lại trang khi đang lọc Nhóm + Minh Anh không thẻ → giữ giá trị và danh sách |
| P4 | A | BLHT_330 | [BLHT_116] | Tải lại trang khi đang chọn nhiều thẻ → giữ cả hai thẻ và đúng kết quả OR |
| P4 | A | BLHT_331 | [BLHT_117] | Tải lại trang khi kết quả Cá nhân rỗng → vẫn giữ giá trị lọc và chữ rỗng |
| P4 | A | BLHT_332 | [BLHT_118] | Đã chọn lại Tất cả và bỏ thẻ rồi tải lại → giữ giá trị hiện tại, không khôi phục giá trị lọc cũ |
| P1 | B | BLHT_024 | [BLHT_119] | Phím Esc khi menu lọc nhanh đang mở |
| P1 | B | BLHT_025 | [BLHT_120] | Click ra ngoài khi menu lọc nhanh đang mở |
| P1 | B | BLHT_026 | [BLHT_121] | Bấm lại dropdown khi menu đang mở |
| P1 | B | BLHT_027 | [BLHT_122] | Điều khiển dropdown lọc nhanh hoàn toàn bằng bàn phím |
| P1 | B | BLHT_028 | [BLHT_123] | Nhãn truy cập và trạng thái chọn của dropdown, nút Phân loại, icon Nhắc hẹn / Tạo nhóm |
| P1 | B | BLHT_029 | [BLHT_124] | Mở và đóng popup Phân loại bằng bàn phím |
| P1 | B | BLHT_030 | [BLHT_125] | Tooltip khi rê chuột lên icon Nhắc hẹn, Tạo nhóm và nút Phân loại |
| P1 | B | BLHT_031 | [BLHT_126] | Đổi mục có nhãn dài ngắn khác nhau: nút Phân loại không bị đẩy lệch, không chồng chữ |
| P1 | B | BLHT_032 | [BLHT_127] | Nút Phân loại thể hiện trạng thái đang lọc tài khoản / thẻ như thế nào |
| P1 | B | BLHT_033 | [BLHT_128] | Số chưa đọc của Chưa đọc / Người lạ có còn hiển thị trong dropdown mới |
| P1 | B | BLHT_034 | [BLHT_129] | Bấm lại mục đang chọn khi đã cuộn sâu: danh sách có tải lại / về đầu không |
| P1 | B | BLHT_035 | [BLHT_130] | Ô chọn tài khoản trong Phân loại của nhân viên không liệt kê tài khoản ngoài quyền |
| P1 | B | BLHT_036 | [BLHT_131] | Dữ liệu trả về cho danh sách đã lọc không chứa hội thoại ngoài quyền (không chỉ ẩn trên giao diện) |
| P2 | B | BLHT_136 | [BLHT_132] | SEC-7: tin mới realtime từ 1:1 ngoài quyền (gán người khác, tài khoản Hải Vy) không làm dòng đó hiện ra với Ngô Thu Hà |
| P2 | B | BLHT_137 | [BLHT_133] | SEC-7: tin mới realtime trong nhóm ngoài quyền (Nhóm Dự án Alpha) không làm nhóm hiện ra ở Nhóm / Tất cả của Ngô Thu Hà |
| P2 | B | BLHT_138 | [BLHT_134] | Tin mới của một 1:1 đến đúng lúc đang tải thêm ở Cá nhân + Bích Giang: không trùng dòng, không mất dòng |
| P2 | B | BLHT_139 | [BLHT_135] | Perf-smoke tải thêm ở Cá nhân + Bích Giang: đo thời gian từng lần tải, danh sách không treo, khung chat vẫn gõ được |
| P2 | B | BLHT_140 | [BLHT_136] | Cuộn nhanh liên tục tới đáy ở Cá nhân với "Tất cả tài khoản" (70 hội thoại, 4 lần tải): không trùng / thiếu dòng do request chồng |
| P2 | B | BLHT_141 | [BLHT_137] | Ghim rồi bỏ ghim một 1:1 ngay trong danh sách Cá nhân đang lọc: lọc giữ nguyên, vị trí dòng theo ưu tiên ghim |
| P3 | B | BLHT_229 | [BLHT_138] | Đóng menu dropdown / popup Phân loại bằng Esc hoặc click vào khung chat: nháp và tệp không bị huỷ, không mở hội thoại |
| P3 | B | BLHT_230 | [BLHT_139] | Dòng hội thoại đang mở có được tô chọn khi xuất hiện lại sau lọc, và không tô nhầm dòng đầu |
| P3 | B | BLHT_231 | [BLHT_140] | Gõ phím ngay sau khi chọn mục lọc / thẻ: ký tự đi vào đâu, nháp gốc có bị thay không |
| P3 | B | BLHT_232 | [BLHT_141] | Đổi lọc trong lúc tin có tệp lớn đang gửi → tiến trình gửi không bị huỷ, tệp vào đúng hội thoại |
| P3 | B | BLHT_233 | [BLHT_142] | Sau khi lọc, click hội thoại khác rồi quay lại: nháp và tệp của hội thoại cũ còn hay mất (so với không lọc) |
| P3 | B | BLHT_234 | [BLHT_143] | Đổi lọc không tải lại lịch sử tin của hội thoại đang mở (quan sát Network) |
| P3 | B | BLHT_235 | [BLHT_144] | Lọc ra/vào hội thoại chưa đọc không gửi trạng thái "đã xem" về Zalo của người gửi |
| P3 | B | BLHT_236 | [BLHT_145] | Gõ nháp rồi đổi lọc dồn dập ngay lập tức (10 lần, tài khoản dữ liệu lớn) → nháp không mất ký tự, khung chat không đổi |
| P3 | B | BLHT_237 | [BLHT_146] | Đang trả lời (trích dẫn) một tin khi lọc → khung trích dẫn trên ô soạn tin còn hay mất |
| P4 | B | BLHT_333 | [BLHT_147] | Tìm kiếm của U-NV theo tên hội thoại ngoài quyền không trả hội thoại đó khi đang lọc Cá nhân |
| P4 | B | BLHT_334 | [BLHT_148] | Tải lại trang khi đang lọc tài khoản vừa bị thu quyền → không hiện hội thoại của tài khoản đó |
| P4 | B | BLHT_335 | [BLHT_149] | Đổi người dùng trên cùng trình duyệt → người sau không thấy danh sách lọc của người trước |
| P4 | B | BLHT_336 | [BLHT_150] | U-NV mở hội thoại từ Nhắc hẹn ngoài bộ lọc → danh sách trái không lộ thêm hội thoại ngoài quyền |
| P4 | B | BLHT_337 | [BLHT_151] | Thẻ đang lọc bị xoá ở phiên khác khi đang mở hội thoại mang thẻ đó |
| P4 | B | BLHT_338 | [BLHT_152] | Trạng thái đang tải khi đổi lọc trên dữ liệu lớn |
| P4 | B | BLHT_340 | [BLHT_153] | Đổi dropdown hoặc Phân loại khi đang hiển thị kết quả tìm kiếm |
| P4 | B | BLHT_341 | [BLHT_154] | Đo thời gian đổi lọc trên tài khoản dữ liệu lớn, khung chat vẫn gõ được |
| P4 | B | BLHT_342 | [BLHT_155] | EX-1: đổi dropdown + thẻ + tài khoản dồn dập khi đang cuộn sâu và đang mở hội thoại |
| P4 | B | BLHT_343 | [BLHT_156] | EX-2: cuộn tải thêm tới trang 3 rồi đổi lọc giữa chừng, quay lại điều kiện cũ |
| P4 | B | BLHT_344 | [BLHT_157] | EX-3: tin mới đến lúc đang đổi lọc / đang mở dropdown (nhóm, 1:1, ngoài quyền) |
| P4 | B | BLHT_345 | [BLHT_158] | EX-4: đổi gán / thẻ / quyền / bật tắt tài khoản từ phiên 2 trong lúc phiên 1 đang lọc và đang mở hội thoại |
| P4 | B | BLHT_346 | [BLHT_159] | EX-5: đóng mở dropdown bằng chuột, bàn phím, click ra ngoài khi popup Phân loại đang mở |
| P4 | B | BLHT_347 | [BLHT_160] | EX-6: tải lại, mở 2 tab, đăng nhập lại khi đang lọc |

## Bỏ do trùng

| Part | Nhóm | ID cũ | Trùng với | Lý do |
| --- | --- | --- | --- | --- |
| P4 | B | BLHT_339 | P1 BLHT_034 → [BLHT_129] | Trùng thật: cùng thao tác (chọn lại đúng mục "Cá nhân" đang chọn khi danh sách Bích Giang đã cuộn sâu), cùng kỳ vọng ĐO & GHI (danh sách về đầu / tải lại hay giữ vị trí), cùng câu hỏi (Q tạm số 01 của P1 = số 01 của P4 → Q-13). Giữ bản P1 vì đo thêm hiệu ứng đang tải / gọi lại dữ liệu; phần "menu có đóng không" của bản P4 đã được khẳng định ở nhóm A [BLHT_007]. Note [BLHT_129] ghi "case trùng nghĩa của part P4 đã bỏ khi gộp" |

Chồng lấn một phần — **giữ cả hai**, không bỏ (mỗi case có trọng tâm riêng):

- [BLHT_007] (A, khẳng định menu đóng + giữ mục + giữ kết quả, danh sách ngắn Minh Anh) ↔ [BLHT_129] (B, ĐO & GHI vị trí cuộn / tải lại trên dữ liệu lớn).
- [BLHT_119]–[BLHT_121], [BLHT_124] (B, Esc / click ngoài / bấm lại / bàn phím popup — từng hành vi riêng) ↔ [BLHT_159] (charter EX-5 phối hợp chuột + bàn phím + click ngoài khi popup Phân loại đang mở) ↔ [BLHT_138] (Esc / click khung chat, trọng tâm là nháp và tệp không mất).
- [BLHT_089]–[BLHT_091] (A, AC-15 / BR-06 với giữ phản hồi theo request) ↔ [BLHT_155] (charter EX-1 dồn dập, chạy thay khi chưa dựng được công cụ) ↔ [BLHT_145] (B, nháp không mất khi đổi lọc dồn dập).
- [BLHT_018] (A, SEC-3 đổi 5 mục lọc với dữ liệu nhỏ) ↔ [BLHT_050] (A, Nhóm / Tất cả Bích Giang qua các lần tải thêm).
- [BLHT_114]–[BLHT_118] (A, F5 cùng tab theo GA-04) ↔ [BLHT_149] (B, SEC-11 đổi người dùng) ↔ [BLHT_160] (charter EX-6: 2 tab, đăng nhập lại).
- [BLHT_135], [BLHT_136] (perf-smoke tải thêm) ↔ [BLHT_154] (perf-smoke đổi lọc): khác thao tác đo.

## Sửa nội dung khi gộp (ngoài đổi ID / mã Q)

- **[BLHT_036]** (P2 113): bước 2 `Chờ Q-03: nút "Xóa lọc" có hiển thị khi chỉ chọn tài khoản không` → `Chờ Q-19` (Q-03 của intake chỉ hỏi tài khoản sau Xóa lọc; câu hỏi nút hiển thị là Q tạm số 01 của P3 → Q-19). Purpose thêm "Q-19"; Note `❓ Cần chốt: Q-03, Q-19`, "KHÔNG tính phủ (bước 2 chờ Q-19, bước 3 chờ Q-03)". Case vẫn Chờ, không đổi số case Chờ.
- **Trace đưa BR lên trước AC** (skill §3.1 "ghi mã BR trước"), không đổi mã: [BLHT_089] `AC-15 · BR-06 · GA-06` → `BR-06 · AC-15 · GA-06`; [BLHT_090] `AC-15 · BR-06 · GA-03 · GA-06` → `BR-06 · AC-15 · GA-03 · GA-06`; [BLHT_093] `AC-10 · BR-06 · BR-07 · GA-06` → `BR-06 · BR-07 · AC-10 · GA-06`; [BLHT_094] `AC-13 · BR-06 · BR-07` → `BR-06 · BR-07 · AC-13`; [BLHT_099] `AC-16 · BR-08 · GA-06` → `BR-08 · AC-16 · GA-06`; [BLHT_100] `AC-16 · BR-08` → `BR-08 · AC-16`; [BLHT_102] `AC-17 · BR-08` → `BR-08 · AC-17`; [BLHT_103] `AC-17 · BR-08` → `BR-08 · AC-17`; [BLHT_105] `AC-18 · BR-09` → `BR-09 · AC-18`; [BLHT_114] `AC-21 · BR-12 · GA-04` → `BR-12 · AC-21 · GA-04`.
- Tham chiếu part trong Note đổi sang ID mới: [BLHT_003] "Q-03 thuộc P2/P3" → "phần tài khoản sau Xóa lọc chờ Q-03, xem [BLHT_035], [BLHT_073], [BLHT_079]"; [BLHT_008] "(AC-03[2]) thuộc P2" → "kiểm ở [BLHT_024]"; [BLHT_012] "thuộc BR-07 (P3)" → "kiểm ở [BLHT_081]"; [BLHT_013] "thuộc P2 (BR-04)" → "thuộc BR-04 (kiểm ở [BLHT_038], [BLHT_049])"; [BLHT_014] "case của part khác so thứ tự…" → "các case khác có thứ tự chứa "Nhóm Đối tác Hải Vy" (vd [BLHT_034], [BLHT_063])…"; [BLHT_019] "(SEC-6) thuộc P2" → "kiểm ở [BLHT_048]".
- [BLHT_129] (P1 034): Note thêm dòng "Gộp: case trùng nghĩa của part P4 đã bỏ khi gộp (xem ID-MAP)".
- Tên dữ liệu "Nhóm Thử Lọc P3" / "Nhóm Thử Lọc P3B" ([BLHT_061], [BLHT_141]) là tên nhóm tạo khi chạy — giữ nguyên, không phải tham chiếu part.

## Q tạm → Q chính thức

Intake có Q-01…Q-10, TP §8 thêm Q-11, Q-12 → số chính thức mới bắt đầu từ **Q-13** (tránh trùng Q của TP). Q trùng nghĩa giữa các part gộp một số.

| Q tạm | Q chính thức | Case (ID mới) |
| --- | --- | --- |
| Q-P1-01 | Q-13 | [BLHT_007], [BLHT_129] (trùng nghĩa với Q-P4-01) |
| Q-P4-01 | Q-13 | case P4 339 đã bỏ do trùng → [BLHT_129] |
| Q-P1-02 | Q-14 | [BLHT_128] |
| Q-P1-03 | Q-15 | [BLHT_127] |
| Q-P2-01 | Q-16 | [BLHT_051]–[BLHT_058]; nhóm B [BLHT_132], [BLHT_133] |
| Q-P2-02 | Q-17 | [BLHT_056] |
| Q-P2-03 | Q-18 | [BLHT_037], [BLHT_046] |
| Q-P3-01 | Q-19 | [BLHT_078]; [BLHT_036] bước 2 (đổi từ Chờ Q-03 khi gộp) |
| Q-P3-02 | Q-20 | [BLHT_139] |
| Q-P3-03 | Q-21 | [BLHT_146] |
| Q-P4-02 | Q-22 | [BLHT_100], [BLHT_104], [BLHT_158] |
| Q-P4-03 | Q-23 | [BLHT_153] |

## Case thêm sau review (18/12)

Sửa theo `wiki/qa/reviews/REVIEW-CRNR-BO-LOC-HOI-THOAI.md` SF-3 (qa-test-case-writer, 18/12/2026). Case mới lấy số kế tiếp, không có trong file part, không đổi ID case cũ. File gộp nay **161 case** (nhóm A 118, nhóm B 43).

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| — (thêm sau review, SF-3) | B | — | [BLHT_161] | Sửa tham số tài khoản / trang của request danh sách và tải thêm sang giá trị ngoài quyền rồi gửi lại không trả hội thoại ngoài quyền (security-test, SEC-13 — TP §5.3 chưa có, planner bổ sung) |
