# ID-MAP — NR-HOI-THOAI-NGUOI-LA: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 21/12/2026 (qa-test-case-writer), run OUTLINE-2112, N1. File gộp: `wiki/qa/test-cases/NR-HOI-THOAI-NGUOI-LA.md`. File part `NR-HOI-THOAI-NGUOI-LA-P1.md` … `-P4.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P2 → P3 → P4, rồi nhóm B P1 → P2 → P3 → P4, liên tục `[HTNL_001]`…`[HTNL_127]`. Mọi tham chiếu chéo ID trong Precondition / Steps / Data / Expected / Note (kể cả dạng "ở P2", "thuộc P3", "(P4)", "xem Ghi chú orchestrator") đã đổi sang ID mới.

Tổng: 127 dòng part (P1 23 A + 2 B; P2 36 A + 4 B; P3 25 A + 5 B; P4 28 A + 4 B) → 127 case (nhóm A 112, nhóm B 15). Bỏ do trùng: **0**. Chuyển nhóm: **0**. Case mới: **0**. Case `Chờ`: 8 (A 8 · B 0).

Quy tắc rút gọn: P1 A `001–023` giữ số; P2 A `101–136` → `024–059` (trừ 77); P3 A `201–225` → `060–084` (trừ 141); P4 A `301–328` → `085–112` (trừ 216); P1 B `024–025` → `113–114` (cộng 89); P2 B `137–140` → `115–118` (trừ 22); P3 B `226–230` → `119–123` (trừ 107); P4 B `329–332` → `124–127` (trừ 205).

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | HTNL_001 | [HTNL_001] | Hai bên chưa kết bạn → hiển thị, kể cả khi chỉ Shop đã gửi tin hoặc nhân sự đã trả lời; Người lạ Z1 có đúng 11 dòng |
| P1 | A | HTNL_002 | [HTNL_002] | Lời mời đang chờ (do Shop gửi hoặc do khách gửi) và lời mời đã thu hồi / đã từ chối → vẫn hiển thị |
| P1 | A | HTNL_003 | [HTNL_003] | Hai bên đã kết bạn → không hiển thị ở Người lạ (kể cả có thẻ VIP, đang ghim) nhưng vẫn ở Tất cả |
| P1 | A | HTNL_004 | [HTNL_004] | Hai bên đã xóa bạn → hiển thị, kể cả khi tin gần nhất gửi lúc còn là bạn; thời gian tin không bị làm mới |
| P1 | A | HTNL_005 | [HTNL_005] | Nhóm, My Documents, hội thoại nháp, OA và lời mời kèm lời chào không tạo dòng trong Người lạ |
| P1 | A | HTNL_006 | [HTNL_006] | Hội thoại OA có tin mới vẫn không vào Người lạ (OA ngoài phạm vi) |
| P1 | A | HTNL_007 | [HTNL_007] | Shop nhắn trước từ nháp: gửi thất bại chưa thêm dòng; gửi lại thành công thì có dòng dù khách chưa phản hồi |
| P1 | A | HTNL_008 | [HTNL_008] | Tin đầu tiên khách nhắn đến được đồng bộ → hội thoại xuất hiện ở Người lạ và Tất cả, không cần tải lại |
| P1 | A | HTNL_009 | [HTNL_009] | Chủ tài khoản nhắn trước từ app Zalo, tin được đồng bộ → hội thoại xuất hiện ở Người lạ và Tất cả |
| P1 | A | HTNL_010 | [HTNL_010] | Tin đầu tiên gửi từ app Zalo khi tài khoản mất kết nối chỉ được xét khi Gopany đồng bộ được tin |
| P1 | A | HTNL_011 | [HTNL_011] | Đọc tin rồi trả lời không làm hội thoại rời Người lạ; chưa đọc và tin gần nhất cập nhật như ở Tất cả |
| P1 | A | HTNL_012 | [HTNL_012] | Shop gửi lời mời rồi thu hồi → hội thoại vẫn hiển thị ở bước gửi, khách nhận và thu hồi |
| P1 | A | HTNL_013 | [HTNL_013] | Khách gửi lời mời rồi Shop từ chối → hội thoại vẫn hiển thị; không có thông báo riêng về Người lạ |
| P1 | A | HTNL_014 | [HTNL_014] | Chấp nhận lời mời trên Gopany khi đang mở hội thoại là dòng cuối → dòng rời, hiện trạng thái trống, khung chat giữ nháp và tệp |
| P1 | A | HTNL_015 | [HTNL_015] | Khách chấp nhận lời mời trên Zalo, Hub gửi sự kiện → dòng rời Người lạ tự động, khung chat giữ nháp và tệp |
| P1 | A | HTNL_016 | [HTNL_016] | Chấp nhận từ Danh bạ khi chưa mở hội thoại → dòng rời ngay, khung chat vẫn ở trạng thái chưa chọn |
| P1 | A | HTNL_017 | [HTNL_017] | Shop xóa bạn trên Gopany → hội thoại vào lại Người lạ đúng vị trí giữa dòng 10h và 8h, không cần tin mới, không đổi dữ liệu, không thông báo |
| P1 | A | HTNL_018 | [HTNL_018] | Khách xóa bạn trên Zalo, Gopany nhận sự kiện → hội thoại vào lại Người lạ giữa dòng 10h và 8h |
| P1 | A | HTNL_019 | [HTNL_019] | Chấp nhận lời mời thất bại → hội thoại giữ trong Người lạ theo quan hệ đã ghi nhận |
| P1 | A | HTNL_020 | [HTNL_020] | Xóa bạn thất bại → hội thoại vẫn ngoài Người lạ theo quan hệ đã ghi nhận |
| P1 | A | HTNL_021 | [HTNL_021] | Xóa bạn một hội thoại user đang ẩn → không vào Người lạ vì chưa đủ điều kiện hiển thị |
| P1 | A | HTNL_022 | [HTNL_022] | Hội thoại đang mở (mở từ Tất cả) vào lại Người lạ sau khi xóa bạn từ đầu hội thoại → dòng ở trạng thái đang chọn, user vẫn ở khung chat |
| P1 | A | HTNL_023 | [HTNL_023] | Hội thoại đang mở rời danh sách vẫn soạn và gửi được; khi xuất hiện lại là dòng đầu tiên → thay trạng thái trống, ở trạng thái đang chọn |
| P2 | A | HTNL_101 | [HTNL_024] | ADM (xem mọi hội thoại) chọn Người lạ · Z1 thấy đủ 11 hội thoại người lạ đúng thứ tự, hội thoại bạn bè cùng TK không có |
| P2 | A | HTNL_102 | [HTNL_025] | An (chỉ xem hội thoại gán mình) chọn Người lạ · Z1 chỉ thấy 3 hội thoại gán An chưa ẩn, không thấy hội thoại chưa gán / của Bình / đã ẩn |
| P2 | A | HTNL_103 | [HTNL_026] | An chọn Người lạ · Z2 rồi Z1 + Z2: chỉ hội thoại gán An của từng TK, gộp đúng thứ tự |
| P2 | A | HTNL_104 | [HTNL_027] | Bình (gán mình + chưa gán) chọn Người lạ · Z1 thấy đúng 7 dòng, không thấy hội thoại gán An; hội thoại chưa gán đã kết bạn vẫn bị loại |
| P2 | A | HTNL_105 | [HTNL_028] | Bình chọn Người lạ · Z2 rồi Z1 + Z2: không thấy K04 của An, gộp 10 dòng đúng thứ tự |
| P2 | A | HTNL_106 | [HTNL_029] | Cường có TK Z2 nhưng không có hội thoại Z2 nào trong quyền: Người lạ · Z2 hiện trạng thái trống dù Z2 có 4 người lạ ngoài quyền |
| P2 | A | HTNL_107 | [HTNL_030] | Người lạ không chọn TK chỉ gom hội thoại trong các TK được chia sẻ: Cường chỉ thấy CG21, Dũng chỉ thấy người lạ Z6 gán mình; Phân loại không liệt kê TK ngoài chia sẻ |
| P2 | A | HTNL_108 | [HTNL_031] | Cùng TK Z6, Dũng không thấy người lạ gán Cường (CG21) ở trang đầu lẫn sau tải thêm; ADM thấy cả hai |
| P2 | A | HTNL_109 | [HTNL_032] | Phản hồi API danh sách Người lạ của An chỉ chứa đúng tập An được xem, kể cả khi đổi TK, thêm thẻ hoặc bỏ Phân loại |
| P2 | A | HTNL_110 | [HTNL_033] | Cường gửi request danh sách Người lạ đổi sang TK không được chia sẻ (Z1, Z3) bị từ chối, không trả dữ liệu |
| P2 | A | HTNL_111 | [HTNL_034] | Cường trộn TK hợp lệ với TK không được chia sẻ (Z6 + Z3) trong request: chỉ nhận dữ liệu Z6 trong quyền |
| P2 | A | HTNL_112 | [HTNL_035] | Dũng gửi lại request tải thêm với trang / kích thước trang khác: server vẫn chỉ trả người lạ gán Dũng, không lộ CG21 hay hội thoại bạn bè |
| P2 | A | HTNL_113 | [HTNL_036] | Bình gửi request tải tin nhắn của hội thoại gán An (H02) bị từ chối, không lộ nội dung |
| P2 | A | HTNL_114 | [HTNL_037] | Kim Chi là bạn Z1, chưa bạn Z2: chọn Người lạ với cả hai TK chỉ có hội thoại Z2–Kim Chi, đúng vị trí |
| P2 | A | HTNL_115 | [HTNL_038] | AC-12[1] Phân loại riêng Z2: có H2 (K05, thẻ Mới), không có H1 (H33, Z1 thẻ VIP) |
| P2 | A | HTNL_116 | [HTNL_039] | AC-12[2] Phân loại riêng thẻ VIP (trên hai TK của AC): chỉ H1, không có hội thoại VIP đã kết bạn |
| P2 | A | HTNL_117 | [HTNL_040] | AC-12[3] Phân loại đồng thời Z2 và VIP: không hội thoại nào thỏa cả hai → trạng thái trống |
| P2 | A | HTNL_118 | [HTNL_041] | AC-12[4] Đang ở Z2 + VIP (trống), gắn VIP cho H2 → H2 tự xuất hiện; gỡ VIP → H2 rời, trống trở lại |
| P2 | A | HTNL_119 | [HTNL_042] | Cùng Phân loại Z1 + VIP: Bình thấy H33 (chưa gán), An thấy trạng thái trống — Phân loại không mở rộng quyền |
| P2 | A | HTNL_120 | [HTNL_043] | AC-15[1] Lan K chưa gán: Bình (có quyền xem chưa gán) thấy, An (không có) không thấy |
| P2 | A | HTNL_121 | [HTNL_044] | AC-15[2] Gán riêng Lan K cho An: Lan K tự vào danh sách An và tự rời danh sách Bình |
| P2 | A | HTNL_122 | [HTNL_045] | AC-15[3] Gỡ An để Lan K trở lại chưa gán: Lan K rời danh sách An, tự quay lại danh sách Bình |
| P2 | A | HTNL_123 | [HTNL_046] | Gỡ phân công Bình khỏi K02 khi Bình vẫn có quyền xem chưa gán: K02 không rời danh sách Bình, khung chat đang mở giữ nguyên |
| P2 | A | HTNL_124 | [HTNL_047] | Chuyển phân công H05 từ An sang Bình: H05 rời danh sách An và vào danh sách Bình đúng vị trí theo tin gần nhất |
| P2 | A | HTNL_125 | [HTNL_048] | An đang mở H08 trong Người lạ thì bị chuyển phân công (mất quyền xem): H08 rời danh sách, khung chat xử lý giống nghiệp vụ thu hồi quyền ở Tất cả |
| P2 | A | HTNL_126 | [HTNL_049] | Thu hồi quyền "xem hội thoại chưa gán" của Bình giữa chừng: các dòng chưa gán tự rời, chỉ còn hội thoại gán Bình; cấp lại thì trở về đủ |
| P2 | A | HTNL_127 | [HTNL_050] | Cấp quyền "xem hội thoại chưa gán" cho An: hội thoại chưa gán vào danh sách An, hội thoại gán Bình và H09 An đã ẩn vẫn không có |
| P2 | A | HTNL_128 | [HTNL_051] | Bỏ chia sẻ Z2 khỏi Bình giữa chừng: dòng Z2 tự rời Người lạ, dòng Z1 giữ thứ tự; request cũ với Z2 bị từ chối |
| P2 | A | HTNL_129 | [HTNL_052] | Chia sẻ thêm Z1 cho Cường (không hội thoại nào gán Cường, không quyền xem chưa gán): Người lạ · Z1 của Cường trống, không lộ 11 người lạ Z1 |
| P2 | A | HTNL_130 | [HTNL_053] | AC-14[1] An ẩn hội thoại Lan J đang mở: dòng rời danh sách An, khung chat đóng; Bình vẫn thấy Lan J |
| P2 | A | HTNL_131 | [HTNL_054] | AC-14[2] An tìm Lan J đang ẩn, mở lại rồi thoát tìm kiếm: Lan J hiện lại trong Người lạ của An |
| P2 | A | HTNL_132 | [HTNL_055] | AC-14[2] Lan J đang ẩn với An gửi tin mới từ app Zalo: hội thoại tự hiện lại trong Người lạ của An |
| P2 | A | HTNL_133 | [HTNL_056] | Hội thoại đang ẩn có tin mới nhưng không khớp Phân loại hiện tại của An: không xuất hiện ở Người lạ · Z1, xuất hiện khi đổi sang Z3 |
| P2 | A | HTNL_134 | [HTNL_057] | AC-14[3] An xoá lịch sử Lan J: An vẫn thấy dòng Lan J với preview trống; Bình không bị ảnh hưởng |
| P2 | A | HTNL_135 | [HTNL_058] | An ẩn H05 rồi bấm "Hoàn tác" trên toast: H05 rời rồi hiện lại đúng vị trí ở cả tab đang thao tác và tab thứ hai của An |
| P2 | A | HTNL_136 | [HTNL_059] | Bỏ ẩn H05 bằng tìm kiếm khi Phân loại hiện tại không khớp (Z1 + VIP): thoát tìm kiếm vẫn trống, chỉ hiện H05 khi Phân loại khớp |
| P3 | A | HTNL_201 | [HTNL_060] | Người chưa kết bạn duy nhất ở vị trí thứ 21 của Tất cả xuất hiện ngay ở trang đầu Người lạ |
| P3 | A | HTNL_202 | [HTNL_061] | Đổi Phân loại từ Z1 sang Z6 khi đang ở Người lạ: trang đầu đủ 20 dòng người lạ, tải thêm đúng 2 dòng còn lại |
| P3 | A | HTNL_203 | [HTNL_062] | 15 người lạ rải ở 15 trang khác nhau của Tất cả Z9 đều có trong Người lạ mà không cần tải Tất cả |
| P3 | A | HTNL_204 | [HTNL_063] | Tải thêm trang 2 của Người lạ chỉ trả hội thoại Dũng được xem, không lộ hội thoại người lạ của Cường cùng tài khoản Z6 |
| P3 | A | HTNL_205 | [HTNL_064] | Dòng vừa đủ điều kiện thuộc trang chưa tải chỉ xuất hiện khi Dũng tải tới đúng vị trí; vị trí cuộn và lựa chọn lọc được giữ |
| P3 | A | HTNL_206 | [HTNL_065] | Danh sách Người lạ đã tải hết: dòng vừa đủ điều kiện được thêm ngay ở cuối, không cần cuộn hay tải lại |
| P3 | A | HTNL_207 | [HTNL_066] | Còn trang chưa tải nhưng dòng mới thuộc phần đã tải → xuất hiện ngay đúng vị trí; tải thêm sau đó không lặp, không sót |
| P3 | A | HTNL_208 | [HTNL_067] | Dòng ở giữa phần đã tải rời Người lạ khi kết bạn: các dòng còn lại giữ thứ tự và vị trí cuộn; tải thêm không bỏ sót dòng |
| P3 | A | HTNL_209 | [HTNL_068] | Hội thoại thuộc trang chưa tải rời Người lạ: khi tải thêm không còn dòng đó, danh sách kết thúc đúng, không dòng trống / lặp |
| P3 | A | HTNL_210 | [HTNL_069] | Hội thoại đã ghim vừa đủ điều kiện Người lạ vào nhóm ghim ở đầu ngay, dù theo thời gian tin nó thuộc trang chưa tải |
| P3 | A | HTNL_211 | [HTNL_070] | Chỉ hội thoại ghim của khách chưa kết bạn nằm trong nhóm ghim của Người lạ, trước mọi dòng chưa ghim; ghim của bạn bè không xuất hiện |
| P3 | A | HTNL_212 | [HTNL_071] | Dòng chưa ghim của hai tài khoản xếp chung theo thời gian tin gần nhất; ghim của Z1 không xuất hiện khi chỉ chọn Z2 |
| P3 | A | HTNL_213 | [HTNL_072] | Ghim một dòng ngay trong Người lạ đưa dòng vào nhóm ghim; bỏ ghim trả dòng về đúng vị trí theo thời gian tin |
| P3 | A | HTNL_214 | [HTNL_073] | Ghim hội thoại xếp cuối (trang 2 theo thời gian) đưa nó lên đầu trang đầu Người lạ — sắp xếp áp dụng trước phân trang |
| P3 | A | HTNL_215 | [HTNL_074] | Mở hội thoại bạn bè từ tìm kiếm rồi thoát: danh sách trở về Người lạ cùng Phân loại cũ, hội thoại đó không được thêm vào |
| P3 | A | HTNL_216 | [HTNL_075] | Mở liên hệ chưa có hội thoại từ tìm kiếm khi đang ở Người lạ chỉ mở nháp, không thêm dòng vào Người lạ hay Tất cả |
| P3 | A | HTNL_217 | [HTNL_076] | Tìm kiếm khi đang ở Người lạ không trả hội thoại người lạ ngoài quyền xem (không được gán / tài khoản không chia sẻ) |
| P3 | A | HTNL_218 | [HTNL_077] | Tải lại trang giữ Người lạ, tài khoản Z1, thẻ VIP và chỉ hiện hội thoại khớp đồng thời cả ba |
| P3 | A | HTNL_219 | [HTNL_078] | Sau tải lại, Người lạ hiển thị theo dữ liệu hiện tại (thẻ vừa đổi ở phiên khác) |
| P3 | A | HTNL_220 | [HTNL_079] | Tải lại khi Người lạ đang trống theo Phân loại vẫn giữ lọc và trạng thái trống, không quay về Tất cả |
| P3 | A | HTNL_221 | [HTNL_080] | Danh sách Người lạ trống nhận dòng đầu tiên: thông báo trống được thay bằng dòng, khung chat giữ "Chưa có đoạn hội thoại nào được chọn" |
| P3 | A | HTNL_222 | [HTNL_081] | Phân loại chỉ có tài khoản không có hội thoại phù hợp: Người lạ hiện đúng chữ trống của mình, khác chữ trống của Cá nhân |
| P3 | A | HTNL_223 | [HTNL_082] | Hội thoại người lạ vẫn có ở Tất cả và Cá nhân với cùng tên, preview, thời gian, số chưa đọc; không thuộc Nhóm |
| P3 | A | HTNL_224 | [HTNL_083] | Đang mở hội thoại bạn bè rồi chọn Người lạ: chỉ danh sách đổi, khung chat giữ hội thoại và nháp; quay lại Tất cả dòng hiện lại |
| P3 | A | HTNL_225 | [HTNL_084] | Chọn Người lạ rồi chọn Nhóm trước khi tải xong: chỉ hiển thị kết quả Nhóm, kết quả Người lạ đến muộn không ghi đè |
| P4 | A | HTNL_301 | [HTNL_085] | Hội thoại chưa có quan hệ xác nhận (H30 chưa từng xác định, H31 chỉ có tên trong danh bạ) không vào Người lạ nhưng vẫn ở Tất cả theo quyền xem |
| P4 | A | HTNL_302 | [HTNL_086] | Đối chiếu tạm thời lỗi với cặp chưa từng có giá trị (H31): tiếp tục chờ; khi nguồn khả dụng hệ thống tự kiểm tra lại và H31 tự vào Người lạ |
| P4 | A | HTNL_303 | [HTNL_087] | Cặp chưa từng xác định quan hệ (H30) được xác định là đã kết bạn → vẫn không vào Người lạ, vẫn ở Tất cả |
| P4 | A | HTNL_304 | [HTNL_088] | Hội thoại mà Gopany ghi nhận TK khách đã bị xóa (H29) không hiển thị ở Người lạ, kể cả với user có quyền xem chưa gán |
| P4 | A | HTNL_305 | [HTNL_089] | Tra cứu thông tin Lan R lỗi tạm thời → giữ dòng; sau đó Gopany xác nhận TK Lan R đã bị xóa → bỏ dòng, danh sách về trạng thái trống |
| P4 | A | HTNL_306 | [HTNL_090] | Đối chiếu tạm thời lỗi với cặp đã xác nhận là bạn (H20) không làm H20 lọt vào Người lạ |
| P4 | A | HTNL_307 | [HTNL_091] | Thu hồi / gửi lại lời mời từ app Zalo của chủ Z4 và khách từ chối trên Zalo: hội thoại vẫn ở Người lạ, không nhân đôi |
| P4 | A | HTNL_308 | [HTNL_092] | Chủ Z3 xóa bạn Lan N từ app Zalo: hội thoại tự vào Người lạ khi Gopany ghi nhận thay đổi |
| P4 | A | HTNL_309 | [HTNL_093] | Z4 mất kết nối, Lan M chấp nhận trên Zalo: giữ dòng Lan M trong lúc mất kết nối; kết nối lại, đối chiếu xác nhận bạn bè → dòng tự rời |
| P4 | A | HTNL_310 | [HTNL_094] | Khách xóa bạn trong lúc Z4 mất kết nối: chưa vào Người lạ khi còn mất kết nối; kết nối lại thì đối chiếu đưa dòng vào, giữ thời gian tin |
| P4 | A | HTNL_311 | [HTNL_095] | Thời gian từ lúc Z4 kết nối lại tới khi danh sách Người lạ phản ánh kết quả đối chiếu nằm trong ngưỡng đã thống nhất |
| P4 | A | HTNL_312 | [HTNL_096] | Z5 mới liên kết: khi hai hội thoại sẵn sàng và quan hệ đã xác định, chỉ hội thoại với khách chưa kết bạn vào Người lạ |
| P4 | A | HTNL_313 | [HTNL_097] | Tin của Lan P đến khi chưa từng xác định quan hệ: có ở Tất cả, chưa ở Người lạ; khi server tự xác định "chưa kết bạn" dòng tự vào Người lạ không cần tìm / mở / tin mới |
| P4 | A | HTNL_314 | [HTNL_098] | Thời gian từ lúc server có kết quả quan hệ tới khi dòng Lan P xuất hiện ở Người lạ nằm trong ngưỡng "ngay khi có kết quả" |
| P4 | A | HTNL_315 | [HTNL_099] | Lan N xóa bạn từ điện thoại, Hub không gửi sự kiện: server tự đối chiếu và dòng Lan N tự xuất hiện theo thứ tự hiện tại, không cần reload |
| P4 | A | HTNL_316 | [HTNL_100] | Thời gian từ lúc khách xóa bạn tới khi dòng xuất hiện qua nhánh tự đối chiếu nằm trong thời gian tối đa đã thống nhất |
| P4 | A | HTNL_317 | [HTNL_101] | Kết quả đối chiếu cũ "chưa kết bạn" về sau khi Lan O vừa kết bạn và Hub đồng bộ lại tin + sự kiện: Lan O vẫn ngoài Người lạ, hội thoại không nhân đôi |
| P4 | A | HTNL_318 | [HTNL_102] | Kết quả đối chiếu cũ "đã kết bạn" (từ lúc còn là bạn) về muộn không kéo H08 đã xóa bạn ra khỏi Người lạ |
| P4 | A | HTNL_319 | [HTNL_103] | Khi H30 (chưa gán, Z1) được xác định "chưa kết bạn", dòng chỉ tự xuất hiện cho ADM và Bình; An, Cường không nhận dòng qua real time, tổng số hay API |
| P4 | A | HTNL_320 | [HTNL_104] | Kết quả đối chiếu / sự kiện quan hệ của H09 được đồng bộ lặp: ADM vẫn một dòng, An (đã ẩn H09) không thấy lại, Bình (không có quyền) không thấy |
| P4 | A | HTNL_321 | [HTNL_105] | Khi Z7 còn bị xóa liên kết, hội thoại lịch sử với Lan Q (chưa kết bạn) chưa được xét vào Người lạ |
| P4 | A | HTNL_322 | [HTNL_106] | Liên kết lại Z7, khôi phục xong trước rồi mới xác định quan hệ: khách mới vào Người lạ ngay khi đủ điều kiện; dòng lịch sử Lan Q chỉ xuất hiện khi cả hai việc xong |
| P4 | A | HTNL_323 | [HTNL_107] | Liên kết lại Z7, xác định quan hệ xong trước rồi mới khôi phục: dòng Lan Q chưa xuất hiện khi lịch sử chưa khôi phục xong, xuất hiện khi khôi phục hoàn tất |
| P4 | A | HTNL_324 | [HTNL_108] | Sau khi xử lý dữ liệu cũ của Z8: chỉ Lan Cũ (chưa kết bạn) vào Người lạ, không cần mở / tin mới; lịch sử, thẻ, ghim, phân công, số chưa đọc được giữ |
| P4 | A | HTNL_325 | [HTNL_109] | Job xử lý dữ liệu cũ không tạo hội thoại, không sửa lịch sử, không phát thông báo và không thêm trạng thái xử lý riêng |
| P4 | A | HTNL_326 | [HTNL_110] | Z8 mất kết nối khi job dữ liệu cũ chạy: cặp chưa có dữ liệu chờ xác định (chưa vào Người lạ); kết nối lại thì tự đối chiếu bổ sung và Lan Cũ tự vào |
| P4 | A | HTNL_327 | [HTNL_111] | Hội thoại cũ của cặp thiếu dữ liệu quan hệ trên server: được bổ sung nếu Hub cung cấp, còn lại thuộc "phạm vi chưa thể phân loại" và không vào Người lạ |
| P4 | A | HTNL_328 | [HTNL_112] | Hội thoại thuộc "phạm vi chưa thể phân loại" về sau có dữ liệu xác nhận "chưa kết bạn" thì tự vào Người lạ không cần tin mới |
| P1 | B | HTNL_024 | [HTNL_113] | Chấp nhận rồi xóa bạn liên tiếp trong vài giây: danh sách có nhấp nháy, nhân đôi hoặc kẹt trạng thái không |
| P1 | B | HTNL_025 | [HTNL_114] | Tải lại trang khi hội thoại đang mở đã rời Người lạ: khung chat, nháp có còn không |
| P2 | B | HTNL_137 | [HTNL_115] | TK đang được chọn trong Phân loại bị bỏ chia sẻ giữa chừng: Phân loại và danh sách Người lạ hiển thị gì |
| P2 | B | HTNL_138 | [HTNL_116] | Vị trí dòng hội thoại trong Người lạ sau khi user xoá lịch sử (không còn tin gần nhất hiển thị với user đó) |
| P2 | B | HTNL_139 | [HTNL_117] | Phản hồi API Người lạ của nhân sự có lộ thêm trường / tổng số liên quan hội thoại ngoài quyền so với API Tất cả không |
| P2 | B | HTNL_140 | [HTNL_118] | ADM đổi phân công Lan K liên tiếp nhanh (An → Bình → chưa gán → An): danh sách An / Bình có về đúng trạng thái cuối, không dòng trùng / dòng treo |
| P3 | B | HTNL_226 | [HTNL_119] | Mở Người lạ, tải thêm và đổi Phân loại có phát sinh lời gọi Hub theo từng dòng hội thoại không |
| P3 | B | HTNL_227 | [HTNL_120] | Thời gian mở Người lạ và đổi Phân loại khi server lọc 300 hội thoại |
| P3 | B | HTNL_228 | [HTNL_121] | Trình đọc màn hình đọc trạng thái trống "Chưa có hội thoại với người lạ" và thông báo khi danh sách có dòng |
| P3 | B | HTNL_229 | [HTNL_122] | Dùng bàn phím chọn Người lạ, di chuyển giữa các dòng; focus có giữ khi một dòng được chèn phía trên |
| P3 | B | HTNL_230 | [HTNL_123] | Trạng thái trống "Chưa có hội thoại với người lạ" có hiện thoáng trước khi kết quả Người lạ tải xong không |
| P4 | B | HTNL_329 | [HTNL_124] | Exploratory: đổi quan hệ Z4–Lan M nhanh liên tiếp trong khoảng 1 phút — trạng thái cuối của Người lạ có khớp quan hệ cuối, có nhân đôi / nháy dòng không |
| P4 | B | HTNL_330 | [HTNL_125] | Exploratory: kết nối Z4 chập chờn (ngắt / nối 3 lần liên tiếp) trong khi Lan M chấp nhận lời mời giữa chừng — dòng có ổn định, có đối chiếu đúng sau lần nối cuối |
| P4 | B | HTNL_331 | [HTNL_126] | Exploratory: cùng ADM mở 2 tab, một tab để nền khi H31 được xác nhận "chưa kết bạn" — tab nền có cập nhật khi quay lại không, hai tab có khớp nhau không |
| P4 | B | HTNL_332 | [HTNL_127] | Nhãn / chip "Người lạ" ở header khung chat của hội thoại thuộc Người lạ có khớp nguồn quan hệ của bộ lọc không (lời mời đang chờ, đã xóa bạn, đã kết bạn) |

## Q tạm → Q chính thức

| Q tạm (part) | Q chính thức | Nội dung rút gọn | Gộp vào Q cũ? |
| --- | --- | --- | --- |
| Q-P1-01 (P1) | **Q-17** | Điểm vào "xóa bạn từ đầu hội thoại" của AC-07 | Không — nội dung mới, không trùng Q-01…Q-16 |
| Q-P1-02 (P1) | **Q-18** | "Danh sách" khi gửi thất bại (AC-01) gồm cả Tất cả? | Không — nội dung mới, không trùng Q-01…Q-16 |
| Q-P2-01 (P2) | **Q-19** | Phân loại khi tài khoản đang chọn bị bỏ chia sẻ giữa chừng | Không — nội dung mới, không trùng Q-01…Q-16 |
| Q-P2-02 (P2) | **Q-20** | Dạng từ chối / mã lỗi API ngoài quyền | Không — nội dung mới, không trùng Q-01…Q-16 |
| Q-P3-01 (P3) | **Q-21** | "Giữ vị trí cuộn" khi chèn / rời phía trên khung nhìn | Không — nội dung mới, không trùng Q-01…Q-16 |
| Q-P3-02 (P3) | **Q-22** | Tìm liên hệ chưa có hội thoại theo tên hay SĐT (H27) | Không — nội dung mới, không trùng Q-01…Q-16 |
| Q-P4-01 (P4) | **Q-23** | Hội thoại TK khách đã bị xóa còn ở Tất cả? | Không — nội dung mới, không trùng Q-01…Q-16 |
| Q-P4-02 (P4) | **Q-24** | Tin đồng bộ lặp có làm hiện lại hội thoại đang ẩn? | Không — nội dung mới, không trùng Q-01…Q-16 |

## Thay đổi chữ ngoài đổi số ID (theo ID cũ → ID mới)

- `HTNL_001` → [HTNL_001]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_002` → [HTNL_002]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_003` → [HTNL_003]: "chấm sâu ở P2 / P3" → "chấm sâu ở [HTNL_116] (AC-12[2]) / [HTNL_211] (AC-13)"; "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_116]→[HTNL_039], [HTNL_211]→[HTNL_070]
- `HTNL_004` → [HTNL_004]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_005` → [HTNL_005]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_006` → [HTNL_006]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_007` → [HTNL_007]: "Trạng thái gốc P…" → "[GỐC]" (×1); "Q-P1-02" → "Q-18" (×1)
- `HTNL_008` → [HTNL_008]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_009` → [HTNL_009]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_010` → [HTNL_010]: "chấm chính ở P4)" → "chấm chính ở [HTNL_309], [HTNL_310])"; "(xem Ghi chú orchestrator mục 2)" → "(xem mục "Lệch TP / INTAKE cần planner sửa" #1)"; "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_309]→[HTNL_093], [HTNL_310]→[HTNL_094]
- `HTNL_011` → [HTNL_011]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_012` → [HTNL_012]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_013` → [HTNL_013]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_014` → [HTNL_014]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_015` → [HTNL_015]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_016` → [HTNL_016]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_017` → [HTNL_017]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_018` → [HTNL_018]: "(AC-23, P4)" → "(AC-23, [HTNL_315], [HTNL_316])"; "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_315]→[HTNL_099], [HTNL_316]→[HTNL_100]
- `HTNL_019` → [HTNL_019]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_020` → [HTNL_020]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_021` → [HTNL_021]: "Vế bỏ ẩn (BR-10) chấm ở P2" → "Vế bỏ ẩn (BR-10) chấm ở [HTNL_131]–[HTNL_133], [HTNL_135], [HTNL_136]"; "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_131]→[HTNL_054], [HTNL_133]→[HTNL_056], [HTNL_135]→[HTNL_058], [HTNL_136]→[HTNL_059]
- `HTNL_022` → [HTNL_022]: "Vị trí dòng (BR-09) chấm ở P3" → "Vị trí dòng (BR-09) chấm ở [HTNL_211]–[HTNL_214]"; "Trạng thái gốc P…" → "[GỐC]" (×1); "Q-P1-01" → "Q-17" (×2); tham chiếu ID: [HTNL_211]→[HTNL_070], [HTNL_214]→[HTNL_073]
- `HTNL_023` → [HTNL_023]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_101` → [HTNL_024]: "cần seeder / hook (P4)" → "cần seeder / hook ([HTNL_301]–[HTNL_304])"; "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_301]→[HTNL_085], [HTNL_304]→[HTNL_088]
- `HTNL_102` → [HTNL_025]: "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_101]→[HTNL_024]
- `HTNL_103` → [HTNL_026]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_104` → [HTNL_027]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_105` → [HTNL_028]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_106` → [HTNL_029]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_107` → [HTNL_030]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_108` → [HTNL_031]: "Vị trí dòng mới / AC-08 thuộc P3" → "Vị trí dòng mới / AC-08 thuộc [HTNL_205], [HTNL_206]"; "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_205]→[HTNL_064], [HTNL_206]→[HTNL_065]
- `HTNL_109` → [HTNL_032]: "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_102]→[HTNL_025]
- `HTNL_110` → [HTNL_033]: "Trạng thái gốc P…" → "[GỐC]" (×1); "Q-P2-02" → "Q-20" (×1)
- `HTNL_111` → [HTNL_034]: "Trạng thái gốc P…" → "[GỐC]" (×1); "Q-P2-02" → "Q-20" (×1)
- `HTNL_112` → [HTNL_035]: "Tải thêm trên UI (vị trí dòng, AC-08) thuộc P3" → "Tải thêm trên UI (vị trí dòng, AC-08) thuộc [HTNL_204]–[HTNL_206]"; "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_204]→[HTNL_063], [HTNL_206]→[HTNL_065]
- `HTNL_113` → [HTNL_036]: "Trạng thái gốc P…" → "[GỐC]" (×1); "Q-P2-02" → "Q-20" (×1)
- `HTNL_114` → [HTNL_037]: "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_101]→[HTNL_024]
- `HTNL_115` → [HTNL_038]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_116` → [HTNL_039]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_117` → [HTNL_040]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_118` → [HTNL_041]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_119` → [HTNL_042]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_120` → [HTNL_043]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_121` → [HTNL_044]: tham chiếu ID: [HTNL_120]→[HTNL_043], [HTNL_122]→[HTNL_045]
- `HTNL_122` → [HTNL_045]: tham chiếu ID: [HTNL_121]→[HTNL_044]
- `HTNL_123` → [HTNL_046]: "Trạng thái gốc P…" → "[GỐC]" (×1); nhãn "HTNL-123" → "HTNL-046"; nhãn "HTNL-123" → "HTNL-046"
- `HTNL_124` → [HTNL_047]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_125` → [HTNL_048]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_126` → [HTNL_049]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_127` → [HTNL_050]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_128` → [HTNL_051]: "Trạng thái gốc P…" → "[GỐC]" (×1); "Q-P2-01" → "Q-19" (×1); tham chiếu ID: [HTNL_137]→[HTNL_115]
- `HTNL_129` → [HTNL_052]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_130` → [HTNL_053]: "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_131]→[HTNL_054]
- `HTNL_131` → [HTNL_054]: tham chiếu ID: [HTNL_130]→[HTNL_053]
- `HTNL_132` → [HTNL_055]: "Trạng thái gốc P…" → "[GỐC]" (×1); nhãn "HTNL-132" → "HTNL-055"; nhãn "HTNL-132" → "HTNL-055"; nhãn "HTNL-132" → "HTNL-055"
- `HTNL_133` → [HTNL_056]: "Trạng thái gốc P…" → "[GỐC]" (×1); nhãn "HTNL-133" → "HTNL-056"; nhãn "HTNL-133" → "HTNL-056"; nhãn "HTNL-133" → "HTNL-056"
- `HTNL_134` → [HTNL_057]: "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_138]→[HTNL_116]
- `HTNL_135` → [HTNL_058]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_136` → [HTNL_059]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_201` → [HTNL_060]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_202` → [HTNL_061]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_203` → [HTNL_062]: "Trạng thái gốc P…" → "[GỐC]" (×1); tham chiếu ID: [HTNL_227]→[HTNL_120]
- `HTNL_204` → [HTNL_063]: "Gọi API trực tiếp bằng phiên khác: thuộc P2, không lặp" → "Gọi API trực tiếp bằng phiên khác: thuộc [HTNL_109]–[HTNL_113], không lặp"; "Trạng thái gốc P…" → "[GỐC]" (×2); tham chiếu ID: [HTNL_109]→[HTNL_032], [HTNL_113]→[HTNL_036]
- `HTNL_205` → [HTNL_064]: "Trạng thái gốc P…" → "[GỐC]" (×2)
- `HTNL_206` → [HTNL_065]: tham chiếu ID: [HTNL_205]→[HTNL_064]
- `HTNL_207` → [HTNL_066]: "Trạng thái gốc P…" → "[GỐC]" (×2); "Q-P3-01" → "Q-21" (×1)
- `HTNL_208` → [HTNL_067]: "Trạng thái gốc P…" → "[GỐC]" (×2)
- `HTNL_209` → [HTNL_068]: "Trạng thái gốc P…" → "[GỐC]" (×2)
- `HTNL_210` → [HTNL_069]: "Trạng thái gốc P…" → "[GỐC]" (×2)
- `HTNL_211` → [HTNL_070]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_212` → [HTNL_071]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_213` → [HTNL_072]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_214` → [HTNL_073]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_215` → [HTNL_074]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_216` → [HTNL_075]: "Trạng thái gốc P…" → "[GỐC]" (×1); "Q-P3-02" → "Q-22" (×2)
- `HTNL_217` → [HTNL_076]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_218` → [HTNL_077]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_219` → [HTNL_078]: "thuộc P2 AC-12[4])" → "thuộc AC-12[4] [HTNL_118])"; "(H01 dùng ở P2)" → "(H01 dùng ở [HTNL_101]–[HTNL_108], [HTNL_115]–[HTNL_119])"; "Trạng thái gốc P…" → "[GỐC]" (×2); tham chiếu ID: [HTNL_118]→[HTNL_041], [HTNL_101]→[HTNL_024], [HTNL_108]→[HTNL_031], [HTNL_115]→[HTNL_038], [HTNL_119]→[HTNL_042]
- `HTNL_220` → [HTNL_079]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_221` → [HTNL_080]: "Trạng thái gốc P…" → "[GỐC]" (×2)
- `HTNL_222` → [HTNL_081]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_223` → [HTNL_082]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_224` → [HTNL_083]: "Trạng thái gốc P…" → "[GỐC]" (×1); nhãn "HTNL-224" → "HTNL-083"; nhãn "HTNL-224" → "HTNL-083"; nhãn "HTNL-224" → "HTNL-083"
- `HTNL_225` → [HTNL_084]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_302` → [HTNL_086]: tham chiếu ID: [HTNL_301]→[HTNL_085]
- `HTNL_304` → [HTNL_088]: "Q-P4-01" → "Q-23" (×1)
- `HTNL_307` → [HTNL_091]: tham chiếu ID: [HTNL_309]→[HTNL_093]
- `HTNL_308` → [HTNL_092]: tham chiếu ID: [HTNL_315]→[HTNL_099], [HTNL_316]→[HTNL_100]
- `HTNL_309` → [HTNL_093]: tham chiếu ID: [HTNL_310]→[HTNL_094], [HTNL_311]→[HTNL_095]
- `HTNL_310` → [HTNL_094]: tham chiếu ID: [HTNL_309]→[HTNL_093]
- `HTNL_311` → [HTNL_095]: tham chiếu ID: [HTNL_310]→[HTNL_094], [HTNL_309]→[HTNL_093]
- `HTNL_313` → [HTNL_097]: nhãn "HTNL-313" → "HTNL-097"; nhãn "HTNL-313" → "HTNL-097"; nhãn "HTNL-313" → "HTNL-097"; nhãn "HTNL-313" → "HTNL-097"; tham chiếu ID: [HTNL_314]→[HTNL_098]
- `HTNL_314` → [HTNL_098]: nhãn "HTNL-314" → "HTNL-098"; nhãn "HTNL-314" → "HTNL-098"; tham chiếu ID: [HTNL_313]→[HTNL_097]
- `HTNL_316` → [HTNL_100]: tham chiếu ID: [HTNL_315]→[HTNL_099]
- `HTNL_320` → [HTNL_104]: "Q-P4-02" → "Q-24" (×1)
- `HTNL_322` → [HTNL_106]: nhãn "HTNL-322" → "HTNL-106"; nhãn "HTNL-322" → "HTNL-106"; tham chiếu ID: [HTNL_321]→[HTNL_105], [HTNL_323]→[HTNL_107]
- `HTNL_323` → [HTNL_107]: tham chiếu ID: [HTNL_322]→[HTNL_106]
- `HTNL_325` → [HTNL_109]: tham chiếu ID: [HTNL_324]→[HTNL_108]
- `HTNL_328` → [HTNL_112]: tham chiếu ID: [HTNL_327]→[HTNL_111]
- `HTNL_024` → [HTNL_113]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_025` → [HTNL_114]: "(chấm ở P3, ở đây chỉ ghi)" → "(chấm ở [HTNL_218]–[HTNL_220], ở đây chỉ ghi)"; "Trạng thái gốc P…" → "[GỐC]" (×1); nhãn "HTNL-025" → "HTNL-114"; nhãn "HTNL-025" → "HTNL-114"; nhãn "HTNL-025" → "HTNL-114"; tham chiếu ID: [HTNL_218]→[HTNL_077], [HTNL_220]→[HTNL_079]
- `HTNL_137` → [HTNL_115]: "Trạng thái gốc P…" → "[GỐC]" (×1); "Q-P2-01" → "Q-19" (×1); tham chiếu ID: [HTNL_128]→[HTNL_051]
- `HTNL_138` → [HTNL_116]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_139` → [HTNL_117]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_140` → [HTNL_118]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_226` → [HTNL_119]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_227` → [HTNL_120]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_228` → [HTNL_121]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- `HTNL_229` → [HTNL_122]: "Trạng thái gốc P…" → "[GỐC]" (×2)
- `HTNL_230` → [HTNL_123]: "Trạng thái gốc P…" → "[GỐC]" (×1)
- **Trạng thái xuất phát:** "Trạng thái gốc P1", "Trạng thái gốc P2", "trạng thái gốc P3" (100 chỗ) → **[GỐC]**, định nghĩa ở Quy ước 3 của file gộp (hợp ba định nghĩa — cùng seed TP §3: ADM / Bình ghim H22, H23; An ẩn H09; Lan J, Lan K chưa gán; Chrome desktop ≥ 1220 px; Zalo Chat → Hội thoại, "Tất cả", Phân loại trống, chưa chọn hội thoại, ô tìm trống). P4 không có trạng thái gốc riêng — Precondition giữ nguyên.
- **Mã Q:** Q-P1-01…Q-P4-02 → Q-17…Q-24 (13 chỗ trong case).
- **Nhãn tin / nháp / tệp** `HTNL-<số>` / `htnl-<số>` đổi theo ID mới (22 chỗ; nhãn của P1 nhóm A giữ số vì ID không đổi).
- **Group row thêm mới (nhóm B):** P3 B và P4 B không có group row ở part → thêm "Hiệu năng (perf-smoke, không gọi Hub từng dòng), a11y, trạng thái trống của danh sách" và "Exploratory nguồn dữ liệu / kết nối, nhãn header \"Người lạ\" (Q-10)".
- **Quy ước dữ liệu** của 4 part gộp làm một (13 mục), bỏ lặp: quy ước đọc, seed (user, tài khoản, hội thoại tĩnh, Z6 / Z9, khách động), [GỐC], thao tác gọi tắt + kích thước trang, thao tác nghiệp vụ hiện tại + nhãn tin + thẻ cô lập, quan sát đồng thời GA-03, không thông báo riêng GA-10, đối chứng, danh sách chuẩn TP §3.6, security API (R-NL / R-NL2 / R-MSG), hook / seeder + mất kết nối, tự dựng / khôi phục, ngoài phạm vi. Thứ tự chạy chuỗi (Lan M, Lan N, Z7, Z8, hook H30 / H31 / H20 / H08 / H09) chuyển sang mục "Thứ tự chạy / khôi phục seed".
- **Trace / Category / Steps / Data / Expected:** không đổi ngoài các tham chiếu trên (Trace giữ thứ tự mã như part, kể cả case ghi AC trước BR).
