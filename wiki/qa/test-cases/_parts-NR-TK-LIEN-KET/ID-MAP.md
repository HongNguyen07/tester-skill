# ID-MAP — NR-TK-LIEN-KET: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 18/12/2026 (qa-test-case-writer), run OUTLINE-1712 đợt 2. File gộp: `wiki/qa/test-cases/NR-TK-LIEN-KET.md`. File part `NR-TK-LIEN-KET-P1…P3.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P2 → P3, rồi nhóm B P1 → P2 → P3, liên tục `[TKLK_001]`…`[TKLK_102]`. Mọi tham chiếu chéo ID trong Steps / Expected / Note đã đổi sang ID mới.

Tổng: 102 dòng part (P1 26 A + 3 B; P2 24 A + 3 B; P3 36 A + 10 B) → **102 case (nhóm A 86, nhóm B 16)**. Bỏ do trùng: **0**. Chuyển nhóm: **0**. Case mới: **0**.

Quy tắc rút gọn: nhóm A — P1 `001–026` giữ số; P2 `101–124` → `027–050` (trừ 74); P3 `201–236` → `051–086` (trừ 150). Nhóm B — P1 `027–029` → `087–089` (cộng 60); P2 `125–127` → `090–092` (trừ 35); P3 `237–246` → `093–102` (trừ 144).

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | TKLK_001 | [TKLK_001] | Mở tab Liên kết tài khoản: tiêu đề, nút Thêm liên kết, ô tìm trống, dropdown Tất cả, thẻ ở vùng bên dưới |
| P1 | A | TKLK_002 | [TKLK_002] | Ô tìm kiếm có placeholder đúng chữ "Tìm kiếm tài khoản", nằm trên hàng Danh sách tài khoản, bên trái dropdown lọc |
| P1 | A | TKLK_003 | [TKLK_003] | Dropdown lọc trạng thái nằm giữa ô tìm kiếm và nút Thêm liên kết |
| P1 | A | TKLK_004 | [TKLK_004] | Dropdown lọc có đúng 3 lựa chọn theo thứ tự tài liệu, mặc định Tất cả |
| P1 | A | TKLK_005 | [TKLK_005] | Kết quả tự cập nhật theo từng lần thêm / xoá ký tự, không cần Enter |
| P1 | A | TKLK_006 | [TKLK_006] | Một phần tên nhiều từ có dấu, nhập chữ hoa không dấu kèm khoảng trắng đầu/cuối và nhiều khoảng trắng giữa: thẻ ngoài vùng nhìn thấy hiện ra |
| P1 | A | TKLK_007 | [TKLK_007] | Không phân biệt dấu (kể cả dấu khác nhau) và hoa/thường: hang / hàng / hằng / HẰNG cho cùng 4 thẻ |
| P1 | A | TKLK_008 | [TKLK_008] | Tên không dấu khớp từ khóa khác hoa/thường hoặc có thêm dấu |
| P1 | A | TKLK_009 | [TKLK_009] | Chữ đ/Đ trong tên và từ khóa được so như d/D |
| P1 | A | TKLK_010 | [TKLK_010] | Từ khóa là một phần liên tiếp giữa từ, vắt qua hai từ, hoặc trùng đủ tên đều khớp |
| P1 | A | TKLK_011 | [TKLK_011] | Các từ có trong tên nhưng không liền nhau / đảo thứ tự, hoặc chuỗi không có trong tên nào → không có kết quả |
| P1 | A | TKLK_012 | [TKLK_012] | Từ khóa chỉ gồm ký tự đặc biệt được so như ký tự thường: không có kết quả, không lỗi, tìm tiếp được |
| P1 | A | TKLK_013 | [TKLK_013] | Ranh giới số ký tự tên: 1 ký tự hiện hướng dẫn, 2 và 3 ký tự hiện kết quả |
| P1 | A | TKLK_014 | [TKLK_014] | Đếm ký tự sau khi bỏ khoảng trắng đầu/cuối: 1 ký tự giữa khoảng trắng vẫn là 1, 2 ký tự giữa khoảng trắng vẫn tìm |
| P1 | A | TKLK_015 | [TKLK_015] | Tài khoản không có số điện thoại vẫn tìm được theo tên |
| P1 | A | TKLK_016 | [TKLK_016] | Từ khóa toàn chữ số vẫn khớp tên tài khoản có chữ số (không chỉ tìm theo SĐT) |
| P1 | A | TKLK_017 | [TKLK_017] | Số lưu +84: nhập đủ số có 0, đầu số, bỏ 0 → hiện; có khoảng trắng giữa chữ số → không hiện |
| P1 | A | TKLK_018 | [TKLK_018] | Nhập có hay bỏ số 0 đầu cho cùng kết quả |
| P1 | A | TKLK_019 | [TKLK_019] | Ranh giới số chữ số: 1 chữ số hiện hướng dẫn, 2 chữ số hiện kết quả |
| P1 | A | TKLK_020 | [TKLK_020] | Từ khóa `09` (2 chữ số, có số 0 đầu): tính là 2 chữ số hay tương đương `9` |
| P1 | A | TKLK_021 | [TKLK_021] | Dãy số chỉ nằm giữa hoặc cuối số điện thoại → không khớp (chỉ khớp từ đầu số) |
| P1 | A | TKLK_022 | [TKLK_022] | Từ khóa chữ số khớp tên của thẻ này hoặc SĐT của thẻ khác đều hiện; dãy giữa số không kéo thẻ vào |
| P1 | A | TKLK_023 | [TKLK_023] | Tìm theo SĐT trả cả thẻ Ngắt kết nối và bỏ qua tài khoản không có SĐT |
| P1 | A | TKLK_024 | [TKLK_024] | Bỏ khoảng trắng đầu/cuối của từ khóa SĐT trước khi tìm và đếm chữ số |
| P1 | A | TKLK_025 | [TKLK_025] | Khoảng trắng hoặc dấu phân cách giữa các chữ số → không khớp, hệ thống không tự gộp thành số liền |
| P1 | A | TKLK_026 | [TKLK_026] | Từ khóa dài hơn số đã lưu không khớp dù phần đầu trùng |
| P2 | A | TKLK_101 | [TKLK_027] | Lọc trạng thái khi ô tìm kiếm trống: Tất cả có cả A và B, mỗi trạng thái chỉ có thẻ đúng trạng thái |
| P2 | A | TKLK_102 | [TKLK_028] | Chuyển thẳng giữa hai trạng thái không qua Tất cả: danh sách thay hẳn, không sót thẻ của lựa chọn trước |
| P2 | A | TKLK_103 | [TKLK_029] | Ô tìm kiếm chỉ có khoảng trắng: danh sách chỉ áp bộ lọc trạng thái, không hiện thông báo nào |
| P2 | A | TKLK_104 | [TKLK_030] | AC-05: từ khóa "ban hang" kết hợp Ngắt kết nối, chuyển Tất cả giữ từ khóa, rồi xóa từ khóa giữ lọc |
| P2 | A | TKLK_105 | [TKLK_031] | Chọn lọc trước rồi nhập / đổi từ khóa: dropdown giữ nguyên, kết quả luôn theo cả hai điều kiện |
| P2 | A | TKLK_106 | [TKLK_032] | Một từ khóa khớp tên ở thẻ này và khớp SĐT ở thẻ kia: cả hai vào kết quả, rồi lọc tách đúng theo trạng thái |
| P2 | A | TKLK_107 | [TKLK_033] | Từ khóa chỉ khớp SĐT kết hợp lọc: thẻ khớp tách theo trạng thái, thẻ cùng trạng thái không có SĐT không lọt vào |
| P2 | A | TKLK_108 | [TKLK_034] | Từ khóa tên không dấu khớp 4 thẻ thuộc cả hai trạng thái: lọc chia đúng 2 và 2 |
| P2 | A | TKLK_109 | [TKLK_035] | Thẻ không có SĐT vẫn ra theo tên khi kết hợp lọc; lọc sai trạng thái thì không có kết quả |
| P2 | A | TKLK_110 | [TKLK_036] | Từ khóa 1 ký tự (kể cả có khoảng trắng đầu / cuối): vùng danh sách chỉ hiện hướng dẫn đúng chữ, hàng tiêu đề vẫn hiển thị |
| P2 | A | TKLK_111 | [TKLK_037] | Đang lọc Ngắt kết nối, gõ 1 ký tự: hướng dẫn nhập được ưu tiên; gõ thêm ký tự thứ hai thì áp lại cả hai điều kiện |
| P2 | A | TKLK_112 | [TKLK_038] | Lọc không có kết quả đang hiện thông báo, gõ 1 ký tự: hướng dẫn nhập thay chỗ, xóa ký tự thì thông báo lọc quay lại |
| P2 | A | TKLK_113 | [TKLK_039] | Xóa lùi từ khóa còn 1 ký tự: thẻ đang hiện biến mất, chỉ còn hướng dẫn; xóa hết thì danh sách đầy đủ trở lại |
| P2 | A | TKLK_114 | [TKLK_040] | Workspace chưa có tài khoản liên kết: vùng danh sách hiện "Không có tài khoản hợp lệ", hàng tiêu đề vẫn đủ |
| P2 | A | TKLK_115 | [TKLK_041] | Từ khóa không khớp tài khoản nào: hiện "Không có tài khoản hợp lệ"; xóa từ khóa thì danh sách trở lại |
| P2 | A | TKLK_116 | [TKLK_042] | Lọc trạng thái không có tài khoản nào: hiện "Không có tài khoản hợp lệ"; chọn trạng thái có tài khoản thì thẻ hiện lại |
| P2 | A | TKLK_117 | [TKLK_043] | Từ khóa có kết quả nhưng không thẻ nào thỏa trạng thái đang lọc: hiện "Không có tài khoản hợp lệ" |
| P2 | A | TKLK_118 | [TKLK_044] | Tài khoản Zalo của workspace khác có tên / SĐT khớp từ khóa không bao giờ xuất hiện trong kết quả |
| P2 | A | TKLK_119 | [TKLK_045] | Lọc và tìm áp trên toàn bộ danh sách, kể cả thẻ ở hàng 3 chưa cuộn tới |
| P2 | A | TKLK_120 | [TKLK_046] | Lọc theo trạng thái giữ nguyên thứ tự tương đối của danh sách Tất cả |
| P2 | A | TKLK_121 | [TKLK_047] | Tìm và tìm + lọc giữ thứ tự tương đối, không sắp lại theo tên, theo trường khớp hay đưa trạng thái lên trước |
| P2 | A | TKLK_122 | [TKLK_048] | Staff có quyền "Quản lý tài khoản Zalo": tập thẻ theo vai chờ BA, kết quả tìm / lọc không vượt ra ngoài tập thẻ đó |
| P2 | A | TKLK_123 | [TKLK_049] | Staff chỉ được phân quyền một số tài khoản: tìm theo tên / SĐT / lọc không lộ thẻ ngoài tập được thấy |
| P2 | A | TKLK_124 | [TKLK_050] | Staff mở được tab nhưng chưa được phân tài khoản nào: vùng danh sách trống theo AC-06[3], tìm / lọc không lộ thẻ |
| P3 | A | TKLK_201 | [TKLK_051] | WS-A10 có 10 tài khoản: 2 hàng thẻ vừa vùng danh sách, không có thanh cuộn dọc |
| P3 | A | TKLK_202 | [TKLK_052] | WS-A11 có 11 tài khoản: có thanh cuộn dọc, cuộn xuống thấy hàng 3 chỉ 1 thẻ, không còn điều khiển phân trang |
| P3 | A | TKLK_203 | [TKLK_053] | Cuộn trong vùng danh sách chỉ di chuyển thẻ, vị trí cuộn của trang giữ nguyên |
| P3 | A | TKLK_204 | [TKLK_054] | Tiêu đề, ô tìm kiếm, dropdown lọc và nút Thêm liên kết luôn hiển thị khi cuộn danh sách dài tới cuối rồi về đầu |
| P3 | A | TKLK_205 | [TKLK_055] | Giảm chiều cao cửa sổ còn dưới 2 hàng thẻ: vùng danh sách co lại và có thanh cuộn; trả chiều cao thì thanh cuộn ẩn |
| P3 | A | TKLK_206 | [TKLK_056] | Đổi dropdown lọc: thanh cuộn hiện với 14 thẻ, ẩn với 10 thẻ và 4 thẻ, hiện lại khi về Tất cả |
| P3 | A | TKLK_207 | [TKLK_057] | Màn hình cao đủ chỗ cho 3 hàng: vùng danh sách vẫn chỉ hiển thị tối đa 2 hàng thẻ |
| P3 | A | TKLK_208 | [TKLK_058] | Cuộn tiếp khi vùng danh sách đã ở cuối / ở đầu: trang có cuộn theo hay không |
| P3 | A | TKLK_209 | [TKLK_059] | Đang cuộn ở cuối danh sách, nhập từ khóa còn 1 thẻ: danh sách về đầu, ẩn thanh cuộn |
| P3 | A | TKLK_210 | [TKLK_060] | Đang cuộn giữa danh sách dài, đổi dropdown lọc còn 1 thẻ: danh sách về đầu, ẩn thanh cuộn |
| P3 | A | TKLK_211 | [TKLK_061] | Đổi dropdown lọc khi đang ở cuối danh sách, kết quả vẫn dài: danh sách về đầu, thanh cuộn vẫn hiển thị |
| P3 | A | TKLK_212 | [TKLK_062] | Sửa từ khóa khi đang cuộn: 99 thẻ về đầu và giữ thanh cuộn, đúng 10 thẻ thì ẩn thanh cuộn |
| P3 | A | TKLK_213 | [TKLK_063] | Đang tìm "ky thuat" + lọc Ngắt kết nối, Kết nối lại TK-09 thành công: giữ điều kiện, TK-09 rời kết quả, hiện thông báo |
| P3 | A | TKLK_214 | [TKLK_064] | Chỉ lọc Ngắt kết nối (ô trống), Kết nối lại TK-09: TK-09 rời danh sách, 3 thẻ còn lại giữ thứ tự |
| P3 | A | TKLK_215 | [TKLK_065] | Đang tìm "mai lan" (Tất cả), Thêm liên kết thành công: thẻ mới khớp điều kiện xuất hiện, giữ điều kiện |
| P3 | A | TKLK_216 | [TKLK_066] | Đang tìm "pham" + lọc Đang hoạt động, Lưu thay đổi tại Chọn nhân viên của TK-05: giữ điều kiện, thẻ hiển thị số nhân sự mới |
| P3 | A | TKLK_217 | [TKLK_067] | Đang tìm "mai lan" + lọc Ngắt kết nối, Xóa liên kết thành công: giữ điều kiện, thẻ đã xóa rời danh sách |
| P3 | A | TKLK_218 | [TKLK_068] | Đang tìm "mai lan" + lọc Ngắt kết nối, Thêm liên kết thành công: thẻ mới Đang hoạt động không khớp nên không xuất hiện |
| P3 | A | TKLK_219 | [TKLK_069] | Đang tìm "mai lan" + lọc Đang hoạt động, Ngắt kết nối thẻ đó: giữ điều kiện, thẻ rời kết quả |
| P3 | A | TKLK_220 | [TKLK_070] | Đang tìm "ha noi" + lọc Ngắt kết nối, Kết nối lại TK-13 bằng Zalo UID khác: TK-13 ở lại kết quả, bản ghi mới không vào |
| P3 | A | TKLK_221 | [TKLK_071] | Staff tự bỏ phân quyền của mình tại Chọn nhân viên khi đang tìm: thẻ còn hay rời danh sách theo quyền xem |
| P3 | A | TKLK_222 | [TKLK_072] | Đã tìm, lọc khác Tất cả và cuộn, rời sang tab Phân công hội thoại rồi mở lại: về mặc định |
| P3 | A | TKLK_223 | [TKLK_073] | Đã tìm "hang" + lọc Ngắt kết nối, sang menu khác rồi quay lại tab: về mặc định |
| P3 | A | TKLK_224 | [TKLK_074] | Đã tìm "ban hang" + lọc Đang hoạt động, tải lại trang (F5): về mặc định |
| P3 | A | TKLK_225 | [TKLK_075] | Chỉ cuộn xuống cuối (không tìm, không lọc), rời tab rồi mở lại: vùng danh sách về vị trí cuộn mặc định |
| P3 | A | TKLK_226 | [TKLK_076] | Thẻ Ngắt kết nối ở hàng 3 (phải cuộn mới thấy) vẫn có và mở được Kết nối lại, Xóa |
| P3 | A | TKLK_227 | [TKLK_077] | Dropdown trạng thái của thẻ ở hàng 3 mở đủ lựa chọn trong vùng cuộn, chọn Ngắt kết nối hiện xác nhận |
| P3 | A | TKLK_228 | [TKLK_078] | Thẻ ở hàng 3 vẫn hiển thị số nhân sự và mở được popup phân quyền; thẻ Ngắt kết nối báo toast |
| P3 | A | TKLK_229 | [TKLK_079] | Nút Đồng bộ ở thẻ hàng 3: bật với thẻ Đang hoạt động, không bật với thẻ Ngắt kết nối |
| P3 | A | TKLK_230 | [TKLK_080] | Đang cuộn ở cuối danh sách dài vẫn bấm được Thêm liên kết và mở modal QR |
| P3 | A | TKLK_231 | [TKLK_081] | Gõ nhanh, xóa nhanh rồi gõ từ khóa khác: kết quả ổn định khớp từ khóa cuối, không còn thẻ của từ khóa trước |
| P3 | A | TKLK_232 | [TKLK_082] | Gõ "Hằng" bằng bộ gõ Telex: kết quả sau khi gõ xong giống từ khóa không dấu "hang" |
| P3 | A | TKLK_233 | [TKLK_083] | Đổi dropdown lọc liên tục khi đang có từ khóa: kết quả cuối khớp lựa chọn cuối và từ khóa |
| P3 | A | TKLK_234 | [TKLK_084] | Ký tự "_" và "%" kiểu ký tự đại diện ("__", "h_ng", "%hang") được so như ký tự thường, không khớp "hang" |
| P3 | A | TKLK_235 | [TKLK_085] | WS-BIG 120 tài khoản: cuộn trong vùng danh sách xem được tới thẻ cuối, không có phân trang |
| P3 | A | TKLK_236 | [TKLK_086] | WS-BIG: tìm và lọc trên toàn bộ 120 tài khoản ngay khi mở tab, kể cả thẻ chưa hiển thị |
| P1 | B | TKLK_027 | [TKLK_087] | Từ khóa tiếng Việt dạng Unicode tổ hợp (dán từ nguồn khác) có cho cùng kết quả như dạng dựng sẵn |
| P1 | B | TKLK_028 | [TKLK_088] | Nhập SĐT kèm tiền tố quốc gia (+84, 84, 0084) |
| P1 | B | TKLK_029 | [TKLK_089] | Tìm theo SĐT của tài khoản có số quốc tế (không phải +84) |
| P2 | B | TKLK_125 | [TKLK_090] | Workspace chưa có tài khoản: ô tìm kiếm và dropdown lọc có còn thao tác được không |
| P2 | B | TKLK_126 | [TKLK_091] | Đang hiện thông báo trong vùng danh sách: nút Thêm liên kết và dropdown lọc có còn thao tác được không |
| P2 | B | TKLK_127 | [TKLK_092] | Phản hồi mạng khi tìm / lọc không chứa dữ liệu tài khoản của workspace khác |
| P3 | B | TKLK_237 | [TKLK_093] | Lưu Chọn nhân viên ở thẻ hàng 3 khi đang cuộn cuối: vùng danh sách giữ vị trí cuộn hay về đầu |
| P3 | B | TKLK_238 | [TKLK_094] | Thêm liên kết khi đang cuộn ở cuối danh sách Tất cả: thẻ mới nằm ở vị trí nào, vị trí cuộn ra sao |
| P3 | B | TKLK_239 | [TKLK_095] | Đóng / hủy thao tác trên thẻ khi đang tìm + lọc: điều kiện và danh sách có giữ nguyên không |
| P3 | B | TKLK_240 | [TKLK_096] | Chuyển sang tab trình duyệt khác rồi quay lại, mở URL ở tab trình duyệt mới: điều kiện giữ hay về mặc định |
| P3 | B | TKLK_241 | [TKLK_097] | Nút Xuất Excel (nếu còn): luôn hiển thị khi cuộn không, xuất theo danh sách đang tìm / lọc hay toàn bộ |
| P3 | B | TKLK_242 | [TKLK_098] | Phiên khác đổi Chọn nhân viên của thẻ đang hiển thị: danh sách của phiên đang tìm / lọc có tự cập nhật không |
| P3 | B | TKLK_243 | [TKLK_099] | Dán từ khóa rất dài hoặc nhiều dòng vào ô tìm kiếm |
| P3 | B | TKLK_244 | [TKLK_100] | Từ khóa là chuỗi có thẻ script hoặc chuỗi giống câu truy vấn: không thực thi, không mở rộng phạm vi kết quả |
| P3 | B | TKLK_245 | [TKLK_101] | Đổi độ rộng / chiều cao cửa sổ khi đang cuộn giữa danh sách dài: số cột, số hàng, vị trí cuộn |
| P3 | B | TKLK_246 | [TKLK_102] | Charter khám phá 30 phút: gõ, đổi lọc, cuộn và thao tác thẻ đan xen trên danh sách dài |

## Rà trùng

Tiêu chí bỏ: cùng mục đích + cùng bước (cùng từ khóa, cùng workspace / vai, cùng Expected). Đã so độ giống Steps + Data + Expected mọi cặp bằng script (difflib, ngưỡng 0,55): các cặp điểm cao (0,55–0,84) đều là case cùng khung bước "nhập từ khóa → chờ ổn định" nhưng khác từ khóa / khác vế BR (vd [TKLK_015] ↔ [TKLK_016], [TKLK_008] ↔ [TKLK_018]) → không trùng. Notes orchestrator (`_notes-dot2-gop.md` Z12) không nêu cặp trùng nào. Rà thêm các cặp khác part cùng từ khóa / cùng thao tác → **giữ cả, bỏ 0**:

| Cặp (part, ID cũ) | ID mới | Quyết định | Lý do |
| --- | --- | --- | --- |
| P1 011 ↔ P2 115 | [TKLK_011] ↔ [TKLK_041] | Giữ cả | Cùng từ khóa `zzz` → "Không có tài khoản hợp lệ". 011 = BR-02 khớp liên tiếp (không liền / đảo thứ tự, `zzz` chỉ là dữ liệu phụ); 115 = NOTI-03 / AC-06[2]: hàng Danh sách tài khoản vẫn hiển thị + xóa từ khóa thì danh sách trở lại |
| P1 013, 014 ↔ P2 110, 113 | [TKLK_013] ↔ [TKLK_014] ↔ [TKLK_036] ↔ [TKLK_039] | Giữ cả | Đều 1 ký tự → NOTI-01. 013/014 = BR-02 ranh giới 1/2/3 ký tự và đếm sau trim; 110 = NOTI-01 vị trí trong vùng danh sách + hàng tiêu đề còn hiển thị; 113 = xóa lùi về 1 ký tự rồi về trống. TP §7 đã tách góc nhìn, không lặp ranh giới |
| P1 007 ↔ P2 108 ↔ P2 121 ↔ P3 233 | [TKLK_007] ↔ [TKLK_034] ↔ [TKLK_047] ↔ [TKLK_083] | Giữ cả | Cùng từ khóa `hang` (4 thẻ). 007 = BR-02 dấu / hoa-thường (4 biến thể từ khóa); 108 = BR-04 lọc chia 2/2; 121 = BR-01 thứ tự tương đối (bẫy A–Z); 233 = flaky đổi dropdown liên tục |
| P1 007 (c) ↔ P3 232 | [TKLK_007] ↔ [TKLK_082] | Giữ cả | `hằng`: 007 dán / gõ dựng sẵn; 232 gõ bằng bộ gõ Telex từng phím (flaky-risk, GA-03) — khác đường nhập |
| P2 101 ↔ P2 102 ↔ P2 120 ↔ P3 206 | [TKLK_027] ↔ [TKLK_028] ↔ [TKLK_046] ↔ [TKLK_056] | Giữ cả | Cùng đổi dropdown khi ô trống. 101 = AC-04 đếm + trạng thái từng thẻ; 102 = chuyển thẳng giữa hai trạng thái không sót thẻ; 120 = BR-01 thứ tự tương đối; 206 = BR-05 thanh cuộn hiện / ẩn theo số thẻ |
| P2 117 ↔ P3 209 | [TKLK_043] ↔ [TKLK_059] | Giữ cả | Cùng `kho`. 117 = NOTI-05 (kết hợp "Đang hoạt động"); 209 = AC-08 về đầu + ẩn thanh cuộn khi đang cuộn cuối |
| P1 012 ↔ P3 234 | [TKLK_012] ↔ [TKLK_084] | Giữ cả | Ký tự đặc biệt: 012 `@@` `..` `%%` (GA-05); 234 `_` / `%` kiểu ký tự đại diện, kèm lọc (security-test) — P3 đã ghi "không lặp" |
| P1 005 ↔ P3 231 | [TKLK_005] ↔ [TKLK_081] | Giữ cả | Real time: 005 gõ / xóa từng ký tự, kiểm từng mốc; 231 gõ nhanh liên tục rồi xóa nhanh, chỉ kiểm kết quả ổn định cuối (flaky-risk) |
| P1 017 ↔ P2 118 | [TKLK_017] ↔ [TKLK_044] | Giữ cả | `0912`: 017 = AC-03 (4 từ khóa SĐT); 118 = BR-01 security TK-X1 không lộ với 4 từ khóa tên / SĐT + lọc |
| P3 213 ↔ P3 214 | [TKLK_063] ↔ [TKLK_064] | Giữ cả | Kết nối lại TK-09: 213 = AC-09 đúng dữ liệu AC (từ khóa + lọc, NOTI-05); 214 = chỉ lọc, 3 thẻ còn lại giữ thứ tự (GA-08) |
| P3 215 ↔ P3 218 | [TKLK_065] ↔ [TKLK_068] | Giữ cả | Thêm liên kết ZQR-1: 215 thẻ mới khớp → xuất hiện; 218 thẻ mới không khớp lọc → không xuất hiện (vế phủ định của AC-10[1]) |
| P3 222 ↔ P3 223 ↔ P3 224 ↔ P3 225 | [TKLK_072] ↔ [TKLK_073] ↔ [TKLK_074] ↔ [TKLK_075] | Giữ cả | BR-07 / AC-11 theo từng kiểu rời tab của GA-06 (tab con, menu khác, F5) và từng điều kiện đã đặt (225 chỉ cuộn) |
| P2 122 ↔ P2 123 ↔ P2 124 | [TKLK_048] ↔ [TKLK_049] ↔ [TKLK_050] | Giữ cả | Ba vai Staff khác nhau (NS-A, NS-B, NS-D) — cùng chờ Q-01 phần tập thẻ theo vai |
| P3 216 ↔ P3 237 ↔ P3 242 | [TKLK_066] ↔ [TKLK_093] ↔ [TKLK_098] | Giữ cả | Chọn nhân viên: 216 = AC-10[2] (khẳng định giữ điều kiện + số nhân sự mới); 237 = vị trí cuộn sau lưu (Chờ Q-08, B); 242 = thay đổi từ phiên khác (Chờ Q-20, B) |

## Lỗ phủ / case mới

Rà 26 mã (NR-01, NR-02, CR-01, BR-01…BR-07, NOTI-01…NOTI-05, AC-01…AC-11) và các vế BR không có AC riêng ở intake §2.1 (placeholder, vị trí, 3 lựa chọn + thứ tự, ranh giới 2 ký tự / 2 chữ số, khớp liên tiếp, khớp từ đầu số, OR tên / SĐT rồi AND trạng thái, ô toàn khoảng trắng, ưu tiên NOTI-01, không còn phân trang, giữ vị trí cuộn trang, tối đa 2 hàng, về đầu khi đổi riêng từ khóa / riêng trạng thái, Ngắt kết nối và Kết nối lại UID khác theo GA-07, từng kiểu rời tab GA-06): mỗi vế có ≥ 1 case nhóm A khẳng định → **không thêm case**. Vế còn chờ: theo vai (Q-01), biên vùng cuộn (Q-07), `09` (Q-18) — đã có case `Chờ`.

## Mã Q tạm → chính thức

Số Q lớn nhất trước khi gộp: intake Q-15, TP §5.2 bổ sung Q-16…Q-18 → Q mới nối từ **Q-19**. P1, P2 không có Q tạm. Hai Q tạm của P3 không trùng nghĩa Q cũ (Q-08 = vị trí cuộn / thẻ mới; Q-15 = đường dẫn menu) → giữ 2 số riêng.

| Mã tạm | Mã chính thức | Case (ID mới) |
| --- | --- | --- |
| Q-P3-01 | Q-19 | Note: [TKLK_066], [TKLK_078]; bước "Chọn nhân viên (icon phân quyền)": [TKLK_066], [TKLK_071], [TKLK_078], [TKLK_093], [TKLK_098], [TKLK_102] — không chặn |
| Q-P3-02 | Q-20 | [TKLK_098] (`Chờ Q-20`, nhóm B, KHÔNG tính phủ) |

## Sửa nội dung khi gộp (ngoài đổi ID / mã Q)

- [TKLK_082] (P3 232): Expected khẳng định "4 thẻ theo thứ tự …" nhưng Trace thiếu GA-08 → Trace thêm `GA-08`, Note thêm "GA-08: thứ tự tương đối so với bản Tất cả (Q-16)".
- [TKLK_065], [TKLK_067], [TKLK_068], [TKLK_069], [TKLK_070], [TKLK_094] (P3): Note hậu điều kiện "trước khi chạy P1 / P2 (từ khóa `ng` của P1 …)" → "trước khi chạy các case chỉ đọc trên WS-LK (vd [TKLK_005] từ khóa `ng` …)".
- [TKLK_084] (P3 234): Note "Không lặp [TKLK_012] của P1" → "Không lặp [TKLK_012]".
- Nhóm B: thêm 2 group row cho phần gốc P2 ([TKLK_090]–[TKLK_092]) và P3 ([TKLK_093]–[TKLK_102]); P1 đã có group row.
- Quy ước dữ liệu của 3 part gộp thành 12 điểm ở cuối file gộp (bỏ lặp); ký hiệu `␣`, S0, P-LK, W5, dropdown lọc / dropdown trạng thái của thẻ đưa lên đầu file.
