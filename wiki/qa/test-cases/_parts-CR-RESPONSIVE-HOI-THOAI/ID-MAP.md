# ID-MAP — CR-RESPONSIVE-HOI-THOAI: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 18/12/2026 (run OUTLINE-1712 đợt 3, qa-test-case-writer). File gộp: `wiki/qa/test-cases/CR-RESPONSIVE-HOI-THOAI.md`. File part `CR-RESPONSIVE-HOI-THOAI-P1…P7.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P2 → P3 → P4 → P5 → P6 → P7, rồi nhóm B P1 → P2 → P4 → P6 → P7 (P3, P5 không có nhóm B); trong mỗi part giữ thứ tự dòng của file part. Mọi tham chiếu chéo `[RPHT_nnn]` trong Steps / Expected / Note / Precondition / group row đã đổi sang ID mới; chữ "Pn" (tên part) trong case đổi thành "khối Pn" — bảng khối → dải ID ở mục "Quy ước dữ liệu và điều kiện chung" của file gộp.

> **Sau review loop 0 (18/12):** mọi ID mới trong file này đã cập nhật theo bảng dịch ở mục "Sửa sau review loop 0" (cuối file); câu "Tổng" ngay dưới giữ số liệu lúc gộp.

Tổng: 213 dòng part (P1 20 A + 1 B; P2 37 A + 1 B; P3 41 A; P4 25 A + 2 B; P5 31 A; P6 24 A + 3 B; P7 2 A + 26 B) → **213 case (nhóm A 180, nhóm B 33)**. Bỏ do trùng: **0**. Chuyển nhóm: **0**. Case mới: **0**. Case `Chờ` = 18 (part: 2 + 3 + 6 + 1 + 4 + 2 + 0 = 18, khớp).

| Part | Nhóm A (ID cũ → mới) | Nhóm B (ID cũ → mới) |
| --- | --- | --- |
| P1 | RPHT_001–020 → [RPHT_001]–[RPHT_020] | RPHT_021 → [RPHT_184] |
| P2 | RPHT_101–137 → [RPHT_021]–[RPHT_057] | RPHT_138 → [RPHT_185] |
| P3 | RPHT_204–241 → [RPHT_058]–[RPHT_098] | — |
| P4 | RPHT_301–325 → [RPHT_099]–[RPHT_123] | RPHT_326–327 → [RPHT_186]–[RPHT_187] |
| P5 | RPHT_401–431 → [RPHT_124]–[RPHT_154] | — |
| P6 | RPHT_501–524 → [RPHT_155]–[RPHT_178] | RPHT_525–527 → [RPHT_188]–[RPHT_190] |
| P7 | RPHT_601–602 → [RPHT_179]–[RPHT_180]; RPHT_619–621 → [RPHT_181]–[RPHT_183] (từ nhóm B, review loop 0) | RPHT_603–618 → [RPHT_191]–[RPHT_206]; RPHT_622–628 → [RPHT_207]–[RPHT_213] |

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | RPHT_001 | [RPHT_001] | Trang `>= 1220` (1920 / 1221 / 1220) đang mở "Nguyễn Thị Lan": danh sách hội thoại cạnh nội dung chat, không có icon quay lại |
| P1 | A | RPHT_002 | [RPHT_002] | Thu hẹp 880 → 879 khi đang mở "Nguyễn Thị Lan": ẩn danh sách, nội dung chat mở rộng vào phần của danh sách, icon quay lại trước tên; tiếp tục thu hẹp 600 / 390 vẫn giữ bố cục này |
| P1 | A | RPHT_003 | [RPHT_003] | Đang chỉ hiện nội dung chat ở 700, mở rộng 879 → 880 → 1220 → 1920: danh sách hiển thị lại cạnh nội dung chat cùng hội thoại, icon quay lại biến mất từ 880 |
| P1 | A | RPHT_004 | [RPHT_004] | Cuộc hội thoại nhóm áp cùng bố cục: 1920 → 879 chỉ còn nội dung chat nhóm + icon quay lại trước tên nhóm; 880 danh sách hiện lại |
| P1 | A | RPHT_005 | [RPHT_005] | Khoảng `>= 880` và `< 1220` (1219 / 1000 / 881 / 880): danh sách vẫn cạnh nội dung chat, không có icon quay lại, kể cả tại biên 880 |
| P1 | A | RPHT_006 | [RPHT_006] | Resize thẳng qua nhiều khoảng (1920 → 700 → 1920 → 390 → 1500, một lần nhập): bố cục theo kích thước cuối, không cần dừng tại 1220 / 880 |
| P1 | A | RPHT_007 | [RPHT_007] | Ngưỡng 880 tính theo chiều rộng viewport (gồm thanh điều hướng Gopany, không gồm khung / công cụ trình duyệt), không theo chiều rộng khu vực hội thoại |
| P1 | A | RPHT_008 | [RPHT_008] | Chưa chọn hội thoại ở `>= 880` (1920 / 1220 / 1219 / 1000 / 880): danh sách cạnh vùng thông báo chưa chọn hội thoại |
| P1 | A | RPHT_009 | [RPHT_009] | Chưa chọn hội thoại, thu hẹp 1000 → 880 → 879 → 700 → 500 → 390: vùng thông báo ẩn, danh sách giãn theo trang; thời gian / badge / trạng thái không bị cắt, che |
| P1 | A | RPHT_010 | [RPHT_010] | Chưa chọn hội thoại, mở rộng từ 390 và qua lại 879 ↔ 880 nhiều lần: `< 880` chỉ danh sách, `>= 880` danh sách cạnh vùng thông báo; không tự mở hội thoại, không có icon quay lại |
| P1 | A | RPHT_011 | [RPHT_011] | Ở 879 chỉ hiện danh sách, chọn "Nguyễn Thị Lan" → chỉ nội dung chat + icon quay lại trước tên; click icon → chuyển sang danh sách giãn toàn khu vực |
| P1 | A | RPHT_012 | [RPHT_012] | Sau khi quay lại danh sách từ "Nguyễn Thị Lan", chọn hội thoại khác "Khách RP 060" ở cuối danh sách → hiện đúng nội dung chat hội thoại mới + icon quay lại; mở rộng 880 hiện danh sách cạnh hội thoại mới |
| P1 | A | RPHT_013 | [RPHT_013] | Chuỗi S-K với hội thoại sâu "Đỗ Thanh Tùng": quay lại danh sách, thu hẹp 390 rồi mở rộng 880 → danh sách cạnh nội dung chat hội thoại vẫn được chọn; thu hẹp lại 700 → chỉ nội dung chat + icon; quay lại rồi mở thẳng 1500 |
| P1 | A | RPHT_014 | [RPHT_014] | Đóng cuộc hội thoại khi trang `< 880` (chỉ còn nội dung chat), rồi mở rộng 880 / 1920: danh sách cạnh vùng thông báo, không tự mở lại hội thoại đã đóng |
| P1 | A | RPHT_015 | [RPHT_015] | Đóng cuộc hội thoại khi trang `>= 880`, thu hẹp `< 880` rồi mở rộng lại: chỉ danh sách ở `< 880`, danh sách cạnh vùng thông báo ở `>= 880`, không tự mở lại |
| P1 | A | RPHT_016 | [RPHT_016] | Vào Chăm sóc khách hàng → Hội thoại khi "Nguyễn Thị Lan" đang được chọn, trang `>= 880` (1920 / 1000 / 880): danh sách cạnh nội dung chat của hội thoại đó |
| P1 | A | RPHT_017 | [RPHT_017] | Vào khu vực Hội thoại khi "Nguyễn Thị Lan" đang được chọn, trang `< 880` (879 / 600 / 390): chỉ nội dung chat + icon quay lại, danh sách ẩn |
| P1 | A | RPHT_018 | [RPHT_018] | Vào khu vực Hội thoại khi chưa chọn hội thoại, trang `>= 880` (1920 / 1000 / 880): danh sách cạnh vùng thông báo chưa chọn hội thoại |
| P1 | A | RPHT_019 | [RPHT_019] | Vào khu vực Hội thoại khi chưa chọn hội thoại, trang `< 880` (879 / 600 / 390): chỉ danh sách giãn toàn khu vực, vùng thông báo ẩn, không có icon quay lại |
| P1 | A | RPHT_020 | [RPHT_020] | Đã quay lại danh sách (hội thoại vẫn được chọn) ở 700, rời sang mục khác rồi vào lại Hội thoại: áp bố cục "đang chọn hội thoại" — chỉ nội dung chat + icon quay lại; mở rộng 880 hiện danh sách cạnh nội dung chat |
| P2 | A | RPHT_101 | [RPHT_021] | Mở thanh ở 1400 px → thanh hiển thị dạng sidebar bên phải, cạnh nội dung chat, chat dùng phần chiều rộng còn lại |
| P2 | A | RPHT_102 | [RPHT_022] | Mở thanh ở 1000 px → drawer lớp trên mở từ bên phải, bố cục chat phía sau giữ nguyên, danh sách vẫn hiện |
| P2 | A | RPHT_103 | [RPHT_023] | Hội thoại nhóm theo cùng quy tắc: sidebar ở 1400 px, drawer ở 1000 px |
| P2 | A | RPHT_104 | [RPHT_024] | Biên 1220 px: mở thanh vẫn là sidebar (không phải drawer) |
| P2 | A | RPHT_105 | [RPHT_025] | Biên 1219 px: mở thanh là drawer, bố cục chat phía sau giữ nguyên |
| P2 | A | RPHT_106 | [RPHT_026] | Biên 880 px (danh sách còn cạnh chat, vùng chat hẹp nhất): mở thanh là drawer, danh sách vẫn hiện |
| P2 | A | RPHT_107 | [RPHT_027] | Biên 879 px (chỉ còn nội dung chat): mở thanh là drawer, tên hội thoại và icon quay lại phía sau giữ nguyên vị trí |
| P2 | A | RPHT_108 | [RPHT_028] | Sidebar ở 1400 px: đóng / mở lại 3 lần, chiều rộng luôn bằng mức nhỏ nhất hiện tại |
| P2 | A | RPHT_109 | [RPHT_029] | Drawer ở 1000 px và 700 px: đóng bằng icon / backdrop rồi mở lại, chiều rộng luôn bằng mức nhỏ nhất hiện tại |
| P2 | A | RPHT_110 | [RPHT_030] | Sidebar ở 1400 px: hover đường biên không có con trỏ / dấu hiệu resize, kéo ngang không đổi chiều rộng, icon đóng và chức năng thanh vẫn dùng được |
| P2 | A | RPHT_111 | [RPHT_031] | Drawer ở 1000 px: hover đường biên không có con trỏ / dấu hiệu resize, kéo ngang không đổi chiều rộng, icon đóng và chức năng thanh vẫn dùng được |
| P2 | A | RPHT_112 | [RPHT_032] | Sidebar mở ở 1920 px rồi thu hẹp còn 1600 / 1220 px: chiều rộng thanh không co giãn theo chiều rộng trang |
| P2 | A | RPHT_113 | [RPHT_033] | Chặn kéo resize ở biên 1220 (sidebar), 1219 (drawer) và dưới 880 px (drawer) |
| P2 | A | RPHT_114 | [RPHT_034] | Đóng sidebar ở 1920 px bằng icon đóng: chat mở rộng vào đúng phần diện tích của sidebar |
| P2 | A | RPHT_115 | [RPHT_035] | Đóng drawer ở 1000 px bằng icon đóng: bố cục và vị trí cuộn chat phía sau giữ nguyên |
| P2 | A | RPHT_116 | [RPHT_036] | Đóng drawer ở 700 px (dưới 880) bằng icon đóng: chat, icon quay lại và vị trí cuộn giữ nguyên |
| P2 | A | RPHT_117 | [RPHT_037] | Đóng drawer ở 1000 px bằng click backdrop (khoảng trống trong chat): bố cục và vị trí cuộn chat giữ nguyên |
| P2 | A | RPHT_118 | [RPHT_038] | Đóng drawer ở 700 px bằng click backdrop: chat, icon quay lại và vị trí cuộn giữ nguyên |
| P2 | A | RPHT_119 | [RPHT_039] | Biên 1220 px: đóng sidebar bằng icon đóng, chat mở rộng vào phần của sidebar |
| P2 | A | RPHT_120 | [RPHT_040] | Đóng drawer bằng icon ở 1000 px rồi resize qua mọi khoảng: thanh không tự mở lại |
| P2 | A | RPHT_121 | [RPHT_041] | Đóng drawer bằng click backdrop ở 700 px rồi mở rộng dần lên 1600 px: thanh không tự mở lại |
| P2 | A | RPHT_122 | [RPHT_042] | Sidebar ở biên 1220 px: click vùng trống, click tin, click ô soạn tin đều không đóng thanh |
| P2 | A | RPHT_123 | [RPHT_043] | Sidebar ở 1400 px: click liên kết / ảnh trong chat thì chat xử lý theo chức năng hiện tại, thanh không đóng |
| P2 | A | RPHT_124 | [RPHT_044] | Drawer ở 1000 px: click backdrop đúng lên liên kết trong tin → chỉ đóng drawer, không mở liên kết |
| P2 | A | RPHT_125 | [RPHT_045] | Drawer ở 1000 px: click backdrop lên ảnh và lên thẻ file → chỉ đóng drawer, không mở trình xem, không tải file |
| P2 | A | RPHT_126 | [RPHT_046] | Drawer ở 1000 px: click backdrop lên ô soạn tin và icon đính kèm → chỉ đóng drawer, ô soạn tin không nhận focus, không mở hộp chọn tệp |
| P2 | A | RPHT_127 | [RPHT_047] | Drawer ở 700 px (dưới 880): click backdrop lên ảnh dọc và liên kết → chỉ đóng drawer |
| P2 | A | RPHT_128 | [RPHT_048] | Drawer ở 1000 px: click lên danh sách hội thoại (đang hiện cạnh chat) khi drawer mở |
| P2 | A | RPHT_129 | [RPHT_049] | Drawer mở (1000 px và 700 px): click lên thanh điều hướng trái của Gopany |
| P2 | A | RPHT_130 | [RPHT_050] | Sidebar ở 1400 px: popup Thông tin tài khoản mở từ Sidebar Thành viên nhận thao tác trước, đóng bằng icon X không đóng thanh |
| P2 | A | RPHT_131 | [RPHT_051] | Drawer ở 1000 px: popup nhận thao tác trước, đóng bằng icon X → drawer vẫn hiển thị và vẫn chặn cuộn nền |
| P2 | A | RPHT_132 | [RPHT_052] | Sidebar ở 1400 px: đóng popup bằng click overlay ngay trên avatar người gửi trong chat → popup đóng, thanh giữ, avatar không bị kích hoạt |
| P2 | A | RPHT_133 | [RPHT_053] | Drawer ở 1000 px: đóng popup bằng click overlay trên vùng chat (vùng backdrop của drawer) → chỉ popup đóng, drawer không bị đóng theo, avatar không bị kích hoạt |
| P2 | A | RPHT_134 | [RPHT_054] | Drawer ở 700 px (dưới 880): đóng popup bằng phím Esc → drawer vẫn hiển thị, chat không bị kích hoạt |
| P2 | A | RPHT_135 | [RPHT_055] | Drawer ở 1000 px: hủy popup con Đặt tên gợi nhớ rồi đóng popup Thông tin tài khoản → drawer vẫn hiển thị, vẫn chặn cuộn |
| P2 | A | RPHT_136 | [RPHT_056] | Drawer ở 1000 px: backdrop trong suốt — vùng chat và danh sách ngoài drawer giữ nguyên màu, không tối, không mờ |
| P2 | A | RPHT_137 | [RPHT_057] | Drawer ở 700 px (dưới 880): phần chat còn nhìn thấy bên trái drawer giữ nguyên màu và độ rõ |
| P3 | A | RPHT_204 | [RPHT_058] | Thu hẹp từ 1400 qua 1221 / 1220 sidebar vẫn hiện; xuống 1219 / 1000 / 880 thanh tự ẩn, không thành drawer (chuỗi S-A) |
| P3 | A | RPHT_205 | [RPHT_059] | Kéo cửa sổ trình duyệt thật (không dùng Responsive) qua ngưỡng 1220: sidebar tự ẩn rồi tự hiện lại |
| P3 | A | RPHT_206 | [RPHT_060] | Hội thoại nhóm: sidebar tự ẩn ở 1100, mở lại thành drawer giữ bố cục chat, mở rộng 1300 thành sidebar |
| P3 | A | RPHT_181 | [RPHT_061] | Resize trong khoảng ≥ 1220 (1600 ↔ 1220 ↔ 1920) không làm sidebar tự ẩn |
| P3 | A | RPHT_182 | [RPHT_062] | Thu hẹp thẳng từ 1500 xuống đúng 1219, rồi từ 1500 xuống đúng 880 (không dừng ở ngưỡng): thanh ẩn, danh sách cạnh chat |
| P3 | A | RPHT_183 | [RPHT_063] | Thanh ẩn do resize ở 1000, mở lại thành drawer, chiều rộng chat không đổi; resize 900 / 881 drawer vẫn mở (chuỗi S-B phần 1) |
| P3 | A | RPHT_207 | [RPHT_064] | Mở drawer ở biên trên 1219, resize xuống 880 rồi lên lại 1219 và 1000: drawer không tự đóng, không thành sidebar |
| P3 | A | RPHT_208 | [RPHT_065] | Thanh ẩn do resize ở đúng 880 (biên dưới), mở lại thành drawer; resize 1100 rồi về 880 drawer không tự đóng |
| P3 | A | RPHT_209 | [RPHT_066] | Drawer mở ở 1000: thu hẹp đến 880 vẫn mở; xuống 879 drawer và danh sách cùng tự ẩn, chat giãn, hiện icon quay lại (chuỗi S-B phần 2) |
| P3 | A | RPHT_210 | [RPHT_067] | Drawer mở ở 1100, thu hẹp thẳng xuống 600 (bỏ qua 880): drawer và danh sách cùng tự ẩn |
| P3 | A | RPHT_211 | [RPHT_068] | Sau khi drawer tự ẩn ở < 880, tiếp tục thu hẹp đến 390 rồi mở rộng trong < 880 đến 879: thanh không tự hiện lại |
| P3 | A | RPHT_212 | [RPHT_069] | Thanh ẩn ở 879, mở lại thành drawer giữ bố cục chat; thu hẹp 600, 390 drawer không tự đóng (chuỗi S-C) |
| P3 | A | RPHT_213 | [RPHT_070] | Drawer mở lại ở < 880, thu hẹp tiếp đến 600 rồi đóng bằng icon đóng |
| P3 | A | RPHT_214 | [RPHT_071] | Drawer mở lại ở < 880, thu hẹp tiếp đến 500 rồi đóng bằng click backdrop trên vùng chat |
| P3 | A | RPHT_215 | [RPHT_072] | Drawer mở ở 600, mở rộng trong khoảng < 880 (600 → 879 → 650): drawer không tự đóng, danh sách vẫn ẩn |
| P3 | A | RPHT_216 | [RPHT_073] | Thanh ẩn do resize ở 700: mở rộng 880 / 1000 / 1219 vẫn ẩn, không thành drawer; 1220 tự hiện sidebar (chuỗi S-D) |
| P3 | A | RPHT_217 | [RPHT_074] | Thanh ẩn do resize khi đang là drawer (mở ở 1000, thu hẹp 700): mở rộng 1100 vẫn ẩn, 1300 tự hiện sidebar |
| P3 | A | RPHT_218 | [RPHT_075] | Sau khi mở rộng từ < 880 lên 1000 (thanh vẫn ẩn), user mở lại → drawer; thu hẹp 879 → drawer và danh sách cùng ẩn |
| P3 | A | RPHT_219 | [RPHT_076] | Dao động 879 ↔ 880 khi thanh đang ẩn do resize: danh sách ẩn / hiện theo ngưỡng, thanh luôn ẩn |
| P3 | A | RPHT_220 | [RPHT_077] | Drawer mở ở 1000: 1219 vẫn drawer, 1220 thành sidebar cùng chiều rộng; thu hẹp 1219 tự ẩn; 1400 tự hiện sidebar (chuỗi S-E) |
| P3 | A | RPHT_221 | [RPHT_078] | Drawer mở ở 600 (< 880), mở rộng thẳng lên 1500: thành sidebar cùng chiều rộng, danh sách hiện lại |
| P3 | A | RPHT_222 | [RPHT_079] | AC-18 [1]: thanh chưa từng mở (vào hội thoại ở 1000) — mở rộng 1220 / 1600, thu hẹp 700 rồi 1600: không tự mở |
| P3 | A | RPHT_223 | [RPHT_080] | AC-18 [2]: sidebar mở ở 1400, bị ẩn do thu hẹp 1000, mở rộng 1400 tự hiện lại sidebar |
| P3 | A | RPHT_224 | [RPHT_081] | AC-18 [3]: đóng sidebar bằng icon đóng ở 1400 — thu hẹp 1000 / 700 rồi mở rộng 1400: không tự mở lại |
| P3 | A | RPHT_225 | [RPHT_082] | AC-18 [3]: drawer (mở lại sau khi ẩn ở 1000) đóng bằng icon đóng — mở rộng 1400, thu hẹp 700, mở rộng 1400: không tự mở lại |
| P3 | A | RPHT_226 | [RPHT_083] | AC-18 [3]: đóng drawer bằng click backdrop cũng tính là chủ động đóng — mở rộng 1400 / 1600 không tự mở lại |
| P3 | A | RPHT_227 | [RPHT_084] | AC-18 [4]: đóng rồi mở lại sidebar ở 1400, bị ẩn do thu hẹp 1000 — mở rộng 1400 tự hiện sidebar |
| P3 | A | RPHT_228 | [RPHT_085] | AC-18 [4]: đóng ở 1400, mở lại dạng drawer ở 1000, bị ẩn ở 700 — mở rộng 1400 tự hiện sidebar |
| P3 | A | RPHT_229 | [RPHT_086] | Vào hội thoại lần đầu ở 1920 không thao tác thanh: trạng thái mặc định của thanh và hành vi khi thu hẹp 1000 rồi mở rộng 1920 |
| P3 | A | RPHT_230 | [RPHT_087] | Sidebar đang mở ở hội thoại HT-01 (1400), chọn hội thoại nhóm HT-08: thanh giữ mở hay đóng; thu hẹp 1000 rồi mở rộng 1400 |
| P3 | A | RPHT_231 | [RPHT_088] | Thanh ở HT-01 bị ẩn do resize ở 1000, chọn HT-08 rồi mở rộng 1400: sidebar có tự hiện cho HT-08 không |
| P3 | A | RPHT_232 | [RPHT_089] | Đã chủ động đóng thanh ở HT-01 (1400), chọn HT-08: cờ "đã chủ động đóng" có áp cho HT-08 không |
| P3 | A | RPHT_233 | [RPHT_090] | Tải lại trang (F5) khi sidebar đang mở ở 1400 và khi thanh đang ẩn do resize ở 1000: trạng thái thanh sau tải lại |
| P3 | A | RPHT_234 | [RPHT_091] | Thanh HT-01 ẩn do resize ở 1000, chuyển sang HT-08 rồi chọn lại HT-01, mở rộng 1400: sidebar có tự hiện lại cho HT-01 không |
| P3 | A | RPHT_235 | [RPHT_092] | AC-20 [1]: sidebar mở ở 1500, thu hẹp thẳng xuống 700: danh sách và thanh cùng tự ẩn, chỉ còn chat + icon quay lại (chuỗi S-F) |
| P3 | A | RPHT_236 | [RPHT_093] | AC-20 [2]: sau khi thu hẹp thẳng xuống 700, mở lại drawer, mở rộng 1000 drawer vẫn mở, thu hẹp lại 700 cùng tự ẩn (chuỗi S-G) |
| P3 | A | RPHT_237 | [RPHT_094] | Sidebar mở ở 1500, thu hẹp thẳng 390 rồi mở rộng thẳng 1500: sidebar tự hiện lại, danh sách hiện lại (chuỗi S-H phần 1) |
| P3 | A | RPHT_238 | [RPHT_095] | Resize lặp nhiều lần giữa 1500 và các khoảng 1000 / 700: mỗi lần thu hẹp thanh tự ẩn, mỗi lần mở rộng ≥ 1220 sidebar tự hiện (chuỗi S-H phần 2) |
| P3 | A | RPHT_239 | [RPHT_096] | Drawer mở ở 1000 → mở rộng 1500 thành sidebar → thu hẹp thẳng 700 cùng ẩn → mở rộng thẳng 1500 sidebar tự hiện |
| P3 | A | RPHT_240 | [RPHT_097] | Resize thẳng chạm đúng biên: 1500 → 879 cùng ẩn; 879 → 1220 sidebar tự hiện |
| P3 | A | RPHT_241 | [RPHT_098] | Dao động quanh ngưỡng 1220 ↔ 1219 ba lần: ẩn ở 1219, tự hiện sidebar ở 1220 mỗi lần |
| P4 | A | RPHT_301 | [RPHT_099] | Drawer ở 1000 px: lăn chuột trên backdrop (vùng chat) không làm cuộn chat, trang; drawer không đóng; lăn trên danh sách hội thoại chờ Q-05 |
| P4 | A | RPHT_302 | [RPHT_100] | Drawer ở 1000 px: cuộn nội dung drawer đến cuối / đầu rồi tiếp tục cuộn cùng chiều chỉ tác động drawer, chat và danh sách không cuộn theo |
| P4 | A | RPHT_303 | [RPHT_101] | Drawer mở lại ở 700 px (dưới 880, chỉ còn chat): lăn chuột trên backdrop và cuộn drawer quá đầu / cuối đều không làm cuộn chat |
| P4 | A | RPHT_304 | [RPHT_102] | Biên 1219 và 880: drawer vẫn chặn cuộn chat khi lăn chuột trên backdrop |
| P4 | A | RPHT_305 | [RPHT_103] | Drawer có nội dung ngắn (không có phần để cuộn): lăn chuột trong drawer không làm cuộn chat phía sau |
| P4 | A | RPHT_306 | [RPHT_104] | Drawer vẫn mở khi resize (1000 → 900 → 1219; mở ở 700 rồi mở rộng 1000): chặn cuộn chat được duy trì ở mọi kích thước |
| P4 | A | RPHT_307 | [RPHT_105] | Drawer đang mở: phím cuộn (PageDown, mũi tên, End, PageUp, Home) không làm cuộn nội dung chat phía sau |
| P4 | A | RPHT_308 | [RPHT_106] | Drawer đang mở: lăn chuột trên thanh điều hướng trái của Gopany |
| P4 | A | RPHT_309 | [RPHT_107] | Đóng drawer bằng icon đóng ở 1000 px: chat cuộn lại được, không nhảy về tin mới nhất |
| P4 | A | RPHT_310 | [RPHT_108] | Đóng drawer bằng click backdrop ở 1000 px: chat cuộn lại được, không nhảy về tin mới nhất |
| P4 | A | RPHT_311 | [RPHT_109] | Thu hẹp từ 1000 xuống 700 làm drawer tự ẩn: chat cuộn lại được, không nhảy về tin mới nhất |
| P4 | A | RPHT_312 | [RPHT_110] | Mở rộng từ 1000 lên 1400 làm drawer chuyển sang sidebar: chat cuộn lại được, không nhảy về tin mới nhất |
| P4 | A | RPHT_313 | [RPHT_111] | Biên 880 → 879 (drawer tự ẩn) và 1219 → 1220 (drawer thành sidebar): chat cuộn lại được ngay tại ngưỡng |
| P4 | A | RPHT_314 | [RPHT_112] | Drawer ở 700 px (dưới 880) đóng bằng icon đóng rồi bằng click backdrop: chat cuộn lại được sau mỗi lần đóng |
| P4 | A | RPHT_315 | [RPHT_113] | Ở 1400 px (danh sách cạnh chat): kéo biên danh sách thay đổi chiều rộng theo thao tác, dừng ở giới hạn; chat và thao tác gửi không bị đẩy / che |
| P4 | A | RPHT_316 | [RPHT_114] | Biên 880 px (chat hẹp nhất khi còn danh sách): kéo danh sách hết cỡ vẫn không đẩy chat / thao tác gửi ra ngoài, chat vẫn đọc được |
| P4 | A | RPHT_317 | [RPHT_115] | Ở 1220 px có sidebar Thông tin hội thoại: kéo danh sách hết cỡ không đẩy chat, thao tác gửi và sidebar ra ngoài; sidebar giữ chiều rộng |
| P4 | A | RPHT_318 | [RPHT_116] | Ở 1400 px chưa chọn hội thoại (danh sách cạnh vùng thông báo): kéo biên danh sách thay đổi chiều rộng theo thao tác |
| P4 | A | RPHT_319 | [RPHT_117] | Ở 700 px chưa chọn hội thoại (danh sách giãn toàn khu vực): hover biên không có con trỏ / dấu hiệu resize, kéo không đổi chiều rộng |
| P4 | A | RPHT_320 | [RPHT_118] | Ở 700 px sau khi bấm icon quay lại (hội thoại vẫn được chọn, chỉ hiện danh sách): kéo resize danh sách vẫn bị chặn |
| P4 | A | RPHT_321 | [RPHT_119] | Biên 879 và cận dưới 390 px: kéo resize danh sách bị chặn, danh sách luôn bằng khu vực hội thoại |
| P4 | A | RPHT_322 | [RPHT_120] | Từ 700 px (đã quay lại danh sách, kéo bị chặn) mở rộng lên 1000 px: danh sách cạnh chat hội thoại đã chọn, biên có con trỏ resize và kéo được trở lại |
| P4 | A | RPHT_323 | [RPHT_121] | Từ 700 px chưa chọn hội thoại mở rộng lên 1000 px: vùng thông báo hiện cạnh danh sách, kéo resize danh sách hoạt động lại |
| P4 | A | RPHT_324 | [RPHT_122] | Qua lại ngưỡng 879 ↔ 880: kéo resize danh sách bật lại ở 880, bị chặn lại khi về 879 |
| P4 | A | RPHT_325 | [RPHT_123] | Danh sách đã kéo rộng hết cỡ ở 1400 px rồi thu hẹp trang xuống 1000 và 880: chat và thao tác gửi vẫn không bị đẩy ra ngoài / che |
| P5 | A | RPHT_401 | [RPHT_124] | Danh sách cạnh nội dung chat (1920 / 1220 / 880): tên và xem trước dài nằm một dòng, có "…" khi bị cắt, không che thời gian / badge / trạng thái / thao tác bên cạnh |
| P5 | A | RPHT_402 | [RPHT_125] | Danh sách giãn toàn khu vực khi chưa chọn hội thoại (879 / 600 / 390): tên và xem trước dài một dòng, kết thúc "…" ở 390, không che thời gian / badge |
| P5 | A | RPHT_403 | [RPHT_126] | Tên dài ở đầu nội dung chat khi < 880 (879 / 600 / 390): một dòng, "…", không che icon quay lại và các icon thao tác đầu hội thoại |
| P5 | A | RPHT_404 | [RPHT_127] | Tên dài ở đầu nội dung chat khi ≥ 880 (sidebar mở ở 1220, thanh đóng ở 880): một dòng, "…", không che thao tác đầu hội thoại, không có icon quay lại |
| P5 | A | RPHT_405 | [RPHT_128] | Kéo danh sách hẹp hết mức cho phép ở 1400: tên / xem trước dài bị truncate "…" một dòng, thời gian / badge / trạng thái không bị che; đối chứng `An` không có "…" |
| P5 | A | RPHT_406 | [RPHT_129] | Truncate chỉ là phần hiển thị: thu hẹp xuống 390 rồi mở rộng lại 1920, tên đầu chat và dòng danh sách hiển thị lại đúng như trước, dữ liệu gốc không đổi |
| P5 | A | RPHT_407 | [RPHT_130] | Tên / xem trước ngắn (`An` / `OK`) không bị thêm "…" ở mọi chiều rộng (1920 / 880 / 390) |
| P5 | A | RPHT_408 | [RPHT_131] | Thanh đóng, thu hẹp 1920 → 390: chiều rộng chat đổi theo bố cục, tin văn bản dài `TXT-DAI` xuống dòng theo chiều rộng chat, đọc đủ, không bị cắt "…" |
| P5 | A | RPHT_409 | [RPHT_132] | Thanh đóng, thu hẹp 1920 → 390: ảnh ngang và ảnh dọc giữ đúng tỷ lệ, không bị đẩy ra ngoài vùng chat |
| P5 | A | RPHT_410 | [RPHT_133] | Thanh đóng, thu hẹp 1920 → 390: thẻ file tên dài `FILE-DAI` nằm trong chiều rộng chat, không chen lấn / che tin kề, thao tác trên thẻ không bị đẩy ra ngoài |
| P5 | A | RPHT_411 | [RPHT_134] | Thanh đóng, đang trả lời `TL-05`, thu hẹp 1920 → 390: vùng trả lời, khu vực soạn tin và nút gửi nằm trong chiều rộng chat, không chồng nhau |
| P5 | A | RPHT_412 | [RPHT_135] | Nội dung soạn dài 20 dòng ở 879 và 390: khu vực soạn tin dùng cơ chế cuộn riêng, nút gửi và vùng tin nhắn vẫn dùng được |
| P5 | A | RPHT_413 | [RPHT_136] | Chuỗi liền 90 ký tự không khoảng trắng `TXT-LIEN` ở 1920 / 879 / 390: không tràn ra ngoài vùng chat, không che tin kề, không vỡ layout |
| P5 | A | RPHT_414 | [RPHT_137] | Hội thoại dài 120 tin ở 879 và 390: vùng tin nhắn cuộn trong khu vực của nó từ `LMC-001` đến `LMC-120`, icon quay lại và nút gửi không mất |
| P5 | A | RPHT_415 | [RPHT_138] | Sidebar đang mở, thu hẹp 1920 → 1600 → 1220: nội dung chat dùng phần chiều rộng còn lại, tin / ảnh / file / vùng trả lời / soạn tin / nút gửi không bị sidebar che, không chồng nhau |
| P5 | A | RPHT_416 | [RPHT_139] | Thanh đóng, W 1400, giảm chiều cao 900 → 500: chat và danh sách cuộn được, khu vực soạn tin và nút gửi vẫn dùng được |
| P5 | A | RPHT_417 | [RPHT_140] | Thanh đóng, W 700, chiều cao 500: chat cuộn được, nút gửi dùng được, icon quay lại dùng được, danh sách cuộn được sau khi quay lại |
| P5 | A | RPHT_418 | [RPHT_141] | Sidebar mở, W 1400, chiều cao 500: chat, danh sách và nội dung sidebar cuộn được, nút gửi dùng được, icon đóng dùng được |
| P5 | A | RPHT_419 | [RPHT_142] | Drawer mở ở W 1000, chiều cao 500: nội dung drawer cuộn được, nội dung phía sau không cuộn theo, icon đóng dùng được |
| P5 | A | RPHT_420 | [RPHT_143] | Drawer mở ở W 700 (< 880), chiều cao 500: nội dung drawer cuộn được, nội dung chat phía sau không cuộn theo, icon đóng dùng được |
| P5 | A | RPHT_421 | [RPHT_144] | Chỉ giảm chiều cao (giữ chiều rộng) không làm đổi bố cục: sidebar không tự ẩn ở 1400, drawer không tự đóng ở 1000, bố cục < 880 giữ ở 700 |
| P5 | A | RPHT_422 | [RPHT_145] | Zoom 125%, thanh đóng: đổi chiều rộng thiết bị 1920 → 1525 → 1500 → 1100 → 1000 (CSS 1536 / 1220 / 1200 / 880 / 800), bố cục theo chiều rộng CSS, nội dung không bị cắt / chen / che |
| P5 | A | RPHT_423 | [RPHT_146] | Zoom 150%, thanh đóng: đổi chiều rộng thiết bị 1920 → 1830 → 1320 → 1200 → 1500 (CSS 1280 / 1220 / 880 / 800 / 1000), bố cục theo chiều rộng CSS, nội dung không bị cắt / chen / che |
| P5 | A | RPHT_424 | [RPHT_147] | Zoom 125%, sidebar mở: chiều rộng thiết bị 1920 → 1525 → 1500 → 1920 (CSS 1536 / 1220 / 1200 / 1536), sidebar giữ ở 1220, tự ẩn ở 1200, tự hiện lại ở 1536 |
| P5 | A | RPHT_425 | [RPHT_148] | Zoom 150%, sidebar mở: chiều rộng thiết bị 1920 → 1830 → 1800 → 1200 → 1920 (CSS 1280 / 1220 / 1200 / 800 / 1280), sidebar giữ, tự ẩn, ẩn cùng danh sách, tự hiện lại |
| P5 | A | RPHT_426 | [RPHT_149] | Giữ chiều rộng thiết bị 1500, chỉ đổi zoom 100% → 125% → 150% → 100% (CSS 1500 / 1200 / 1000 / 1500): sidebar tự ẩn khi zoom làm trang < 1220, tự hiện lại khi về 100% |
| P5 | A | RPHT_427 | [RPHT_150] | Thanh đóng, giữ chiều rộng thiết bị 1200, chỉ đổi zoom 100% → 125% → 150% → 100% (CSS 1200 / 960 / 800 / 1200): qua ngưỡng 880 thì danh sách ẩn + icon quay lại, về 100% thì danh sách hiện lại |
| P5 | A | RPHT_428 | [RPHT_151] | Mốc lẻ quanh 1220 khi zoom (125%: 1524 → 1219,2; 150%: 1829 → 1219,33), sidebar đang mở: thanh tự ẩn hay giữ sidebar |
| P5 | A | RPHT_429 | [RPHT_152] | Mốc lẻ quanh 880 khi zoom (125%: 1099 → 879,2; 150%: 1319 → 879,33), thanh đóng: danh sách ẩn + icon quay lại hay giữ danh sách cạnh chat |
| P5 | A | RPHT_430 | [RPHT_153] | Mức zoom ngoài 100–150% trên màn 1920 (90% / 110% / 175% / 200% / 250% / 300%), thanh đóng: có thuộc phạm vi hỗ trợ và bố cục theo chiều rộng CSS không |
| P5 | A | RPHT_431 | [RPHT_154] | Chưa chọn hội thoại, Width 1300 đổi zoom 100% → 125% → 150% (CSS 1300 / 1040 / 866,67): qua 880 thì vùng thông báo ẩn, danh sách hội thoại giãn toàn khu vực |
| P6 | A | RPHT_501 | [RPHT_155] | Ở 700 px quay lại danh sách từ hội thoại sâu `Đỗ Thanh Tùng` đang soạn dở: danh sách về đúng vị trí cuộn trước khi mở, hội thoại vẫn được chọn; chọn lại thấy đủ nội dung soạn, ảnh, tệp, trả lời |
| P6 | A | RPHT_502 | [RPHT_156] | Biên 879 px, danh sách cuộn tới tận cuối: quay lại vẫn ở cuối danh sách, không về đầu |
| P6 | A | RPHT_503 | [RPHT_157] | Quay lại sau lần mở thứ hai: danh sách về vị trí cuộn trước khi mở hội thoại vừa xem (`Phan Thị Thu Thảo`), không về vị trí của lần trước |
| P6 | A | RPHT_504 | [RPHT_158] | Thao tác quay lại không đổi thứ tự danh sách: hội thoại vừa mở không nhảy lên đầu, các dòng giữ nguyên thứ tự |
| P6 | A | RPHT_505 | [RPHT_159] | Cuộn danh sách ở 1000 px rồi mở `Đỗ Thanh Tùng`, thu hẹp 700 và quay lại: danh sách về vị trí cuộn trước khi mở (cuộn lúc danh sách còn cạnh chat) |
| P6 | A | RPHT_506 | [RPHT_160] | Mở `Đỗ Thanh Tùng` ở 1000 px rồi cuộn danh sách thêm xuống, thu hẹp 700 và quay lại: danh sách về vị trí lúc mở hay vị trí cuộn cuối |
| P6 | A | RPHT_507 | [RPHT_161] | Mở `Đỗ Thanh Tùng` ở 1000 px rồi cuộn danh sách lên tận đầu, thu hẹp 700 và quay lại: danh sách ở đầu (vị trí user cuộn) hay về vị trí lúc mở |
| P6 | A | RPHT_508 | [RPHT_162] | Danh sách đang hiện toàn khu vực sau khi quay lại: resize 390 / 600 / 879 rồi 880 không làm mất vị trí cuộn danh sách |
| P6 | A | RPHT_509 | [RPHT_163] | Đang ở cuối `Lê Minh Châu` có soạn dở: resize 1400 → 1000 → 880 → 879 → 390 → 1920 không mất nội dung soạn / đính kèm / trả lời, không tự gửi, không đổi hội thoại, không tải lại trang |
| P6 | A | RPHT_510 | [RPHT_164] | Sidebar đang mở bị tự ẩn khi thu hẹp 1000 / 700 rồi tự hiện lại ở 1400: soạn dở và tin mới nhất vẫn giữ |
| P6 | A | RPHT_511 | [RPHT_165] | Ở 1400 px user đóng rồi mở lại sidebar khi đang ở cuối và soạn dở: nội dung soạn, đính kèm, trả lời giữ nguyên, vẫn thấy tin mới nhất |
| P6 | A | RPHT_512 | [RPHT_166] | Drawer ở 1000 px và 700 px: mở / đóng bằng icon và bằng click backdrop khi đang ở cuối và soạn dở — không mất nội dung soạn, vẫn thấy tin mới nhất |
| P6 | A | RPHT_513 | [RPHT_167] | Ở 700 px đang ở cuối `Lê Minh Châu` có soạn dở: quay lại danh sách rồi chọn lại cùng hội thoại vẫn thấy tin mới nhất và đủ nội dung soạn |
| P6 | A | RPHT_514 | [RPHT_168] | Chuyển qua lại danh sách ↔ chat nhiều lần, có resize lúc chỉ hiện danh sách (390 / 879) rồi mở rộng 880: nội dung soạn của `Đỗ Thanh Tùng` giữ nguyên ở mọi lần |
| P6 | A | RPHT_515 | [RPHT_169] | Đã cuộn lên đọc tin dài `VMK-30`: resize từng nấc 1920 → 390 và nhảy thẳng 390 ↔ 1920 làm tin xuống dòng lại, phần đang đọc vẫn trong vùng nhìn |
| P6 | A | RPHT_516 | [RPHT_170] | Sidebar tự ẩn ở 1000 / 700 và tự hiện lại ở 1400 khi đang đọc `VMK-30` (chiều rộng chat đổi theo): phần đang đọc vẫn trong vùng nhìn |
| P6 | A | RPHT_517 | [RPHT_171] | Ở 1400 px user mở rồi đóng sidebar khi đang đọc `VMK-30` (chat hẹp lại / rộng ra, tin xuống dòng lại): phần đang đọc vẫn trong vùng nhìn |
| P6 | A | RPHT_518 | [RPHT_172] | Đang đọc `LMC-060`, mở / đóng drawer (icon và click backdrop) ở 1000 px và 700 px: vị trí cuộn chat phía sau không đổi |
| P6 | A | RPHT_519 | [RPHT_173] | Ở 700 px đang đọc `LMC-060`: quay lại danh sách rồi chọn lại `Lê Minh Châu` hiển thị lại phần đang đọc, không về tin mới nhất |
| P6 | A | RPHT_520 | [RPHT_174] | Quay lại danh sách ở 600 px khi đang đọc `VMK-30`, resize 879 rồi chọn lại (chat hiện ở chiều rộng khác, tin xuống dòng lại): phần đang đọc vẫn hiển thị |
| P6 | A | RPHT_521 | [RPHT_175] | Quay lại danh sách ở 700 px khi đang đọc `LMC-060`, mở rộng đúng 880: danh sách cạnh chat, phần đang đọc vẫn trong vùng nhìn, không có icon quay lại |
| P6 | A | RPHT_522 | [RPHT_176] | Quay lại danh sách ở 600 px khi đang đọc `VMK-30`, mở rộng thẳng 1920 (tin xuống dòng lại, chat rộng nhất): phần đang đọc vẫn trong vùng nhìn |
| P6 | A | RPHT_523 | [RPHT_177] | Đang ở cuối `Lê Minh Châu` có soạn dở, quay lại danh sách ở 700 px rồi mở rộng 1000: vẫn thấy tin mới nhất, nội dung soạn giữ nguyên |
| P6 | A | RPHT_524 | [RPHT_178] | Ở 1400 px đang đọc `LMC-060`, chọn `Phan Thị Thu Thảo` rồi chọn lại `Lê Minh Châu`: mở ở tin mới nhất (G036 BR26), BR-18 không áp cho luồng này |
| P7 | A | RPHT_601 | [RPHT_179] | Mở / đóng thanh Thông tin hội thoại (sidebar ở 1400, drawer ở 1000, đóng bằng icon và backdrop) không làm đổi vị trí cuộn của danh sách hội thoại đang hiển thị cạnh chat |
| P7 | A | RPHT_602 | [RPHT_180] | Resize trong khoảng `>= 880` và qua 879 rồi về 880 khi danh sách cạnh chat không làm đổi vị trí cuộn danh sách |
| P1 | B | RPHT_021 | [RPHT_184] | Đo hệ thống có giữ hội thoại đang chọn khi rời khu vực, F5, mở tab mới, phiên ẩn danh mới — làm căn cứ dựng Given AC-23 / AC-24 |
| P2 | B | RPHT_138 | [RPHT_185] | Ở 390 px, drawer giữ chiều rộng cố định có vừa khu vực hội thoại, còn vùng backdrop để click không |
| P4 | B | RPHT_326 | [RPHT_186] | Đo giới hạn kéo resize danh sách (nhỏ nhất / lớn nhất) ở 1920, 1400, 1000, 880 px |
| P4 | B | RPHT_327 | [RPHT_187] | Chiều rộng danh sách đã kéo có được giữ sau khi qua dưới 880 rồi mở rộng lại, sau F5 và ở phiên mới không |
| P6 | B | RPHT_525 | [RPHT_188] | Soạn dở ở `Đỗ Thanh Tùng`, quay lại, chọn `Phan Thị Thu Thảo` rồi chọn lại `Đỗ Thanh Tùng` (ở 700 px): nội dung soạn của `Đỗ Thanh Tùng` còn hay mất |
| P6 | B | RPHT_526 | [RPHT_189] | Đang đọc `LMC-060` ở 700 px, quay lại, chọn `Phan Thị Thu Thảo`, quay lại rồi chọn lại `Lê Minh Châu`: vị trí đọc giữ hay về tin mới nhất |
| P6 | B | RPHT_527 | [RPHT_190] | Cuộn lên rất ít (tin `LMC-120` chỉ còn hiện một phần) rồi resize 1400 → 700 và quay lại / chọn lại: hệ thống coi là "đang ở cuối" hay "đang đọc" |
| P7 | B | RPHT_603 | [RPHT_191] | Phím Esc khi drawer (1000, 700) hoặc sidebar (1400) đang mở có đóng thanh Thông tin hội thoại không |
| P7 | B | RPHT_604 | [RPHT_192] | Mở / đóng drawer bằng bàn phím: nút mở và icon đóng tới được bằng Tab, focus có vào drawer và trả về nút mở khi đóng |
| P7 | B | RPHT_605 | [RPHT_193] | Icon quay lại, nút mở thanh, icon đóng thanh có tên truy cập / tooltip, và có bản tiếng Anh khi đổi ngôn ngữ |
| P7 | B | RPHT_606 | [RPHT_194] | Phím Tab không đưa focus vào phần tử đang ẩn: thanh Thông tin bị ẩn do resize (1000) và danh sách hội thoại bị ẩn (700) |
| P7 | B | RPHT_607 | [RPHT_195] | Khi drawer mở, Tab / Enter / gõ phím có đi ra sau backdrop và kích hoạt liên kết, thẻ file, ô soạn tin phía sau không |
| P7 | B | RPHT_608 | [RPHT_196] | Charter: kéo cửa sổ trình duyệt thật liên tục 1600 → nhỏ nhất → 1600 khi sidebar mở, đang đọc tin giữa hội thoại và có nội dung soạn dở |
| P7 | B | RPHT_609 | [RPHT_197] | Charter: quét chiều rộng nhanh liên tục qua ngưỡng (giữ phím trong ô Width) khi sidebar mở và khi drawer mở |
| P7 | B | RPHT_610 | [RPHT_198] | Charter: đổi zoom khi drawer đang mở và có nội dung soạn dở, rồi kết hợp zoom + đổi chiều rộng làm drawer chuyển sang sidebar |
| P7 | B | RPHT_611 | [RPHT_199] | Charter: đổi chiều rộng khi popup Thông tin tài khoản (mở từ Sidebar Thành viên) đang mở phía trên thanh |
| P7 | B | RPHT_612 | [RPHT_200] | Charter: bấm mở drawer trong lúc nội dung chat còn đang cuộn quán tính, và quan sát hiệu ứng mở / đóng drawer |
| P7 | B | RPHT_613 | [RPHT_201] | Firefox: drawer chặn cuộn nội dung phía sau (lăn trên backdrop, trên danh sách, cuộn drawer quá đầu / cuối, vuốt touchpad) |
| P7 | B | RPHT_614 | [RPHT_202] | Firefox: biên 1220 / 1219 / 880 / 879 — sidebar tự ẩn, drawer, ẩn cùng danh sách, icon quay lại, hiện lại sidebar |
| P7 | B | RPHT_615 | [RPHT_203] | Ở `< 880`: nút Back / Forward của trình duyệt sau khi chọn hội thoại và bấm icon quay lại đưa về đâu, URL có đổi không |
| P7 | B | RPHT_616 | [RPHT_204] | Ở 1000: Back sau khi chuyển A → B, và Back khi drawer đang mở — chuyển hội thoại, đóng drawer hay rời trang |
| P7 | B | RPHT_617 | [RPHT_205] | Ở 700: từ khoá tìm kiếm và bộ lọc có được giữ sau khi chọn hội thoại rồi bấm icon quay lại, và khi mở rộng lên 1000 |
| P7 | B | RPHT_618 | [RPHT_206] | Ở 700 sau khi quay lại danh sách (hội thoại vẫn được chọn, chat ẩn): tin mới đến hội thoại đó — badge, xem trước, thứ tự, vị trí cuộn danh sách, tin hiện khi chọn lại |
| P7 | A (từ B — review loop 0) | RPHT_619 | [RPHT_181] | Sidebar Thành viên ở 1400 theo quy tắc sidebar (GA-04): chiều rộng cố định, chặn kéo, tự ẩn ở 1000, tự hiện lại ở 1400, đóng bằng icon đóng |
| P7 | A (từ B — review loop 0) | RPHT_620 | [RPHT_182] | Sidebar Thành viên khi thanh ở dạng drawer (1000, 700): giữ drawer, chặn cuộn danh sách, chuyển sidebar ở 1220, tự ẩn, không tự đóng khi thu hẹp trong `< 880`, đóng bằng backdrop |
| P7 | A (từ B — review loop 0) | RPHT_621 | [RPHT_183] | Sidebar Nhóm chung mở từ chip Nhóm chung (lối mở khác) theo quy tắc drawer / sidebar / tự ẩn, và "Nhắn tin" từ popup Thông tin nhóm ở 1400 giữ sidebar |
| P7 | B | RPHT_622 | [RPHT_207] | Trình xem ảnh mở từ nội dung chat khi sidebar đang mở, rồi thu hẹp 1000 / 700 trong lúc trình xem còn mở |
| P7 | B | RPHT_623 | [RPHT_208] | Trình xem ảnh mở từ mục Ảnh/Video bên trong drawer (1000, 700): tầng hiển thị, có kích hoạt chat phía dưới không, drawer còn và còn chặn cuộn sau khi đóng |
| P7 | B | RPHT_624 | [RPHT_209] | Cách hiển thị chuỗi 90 ký tự liền `TXT-LIEN` ở 1920 / 879 / 390: ngắt giữa chuỗi, cuộn ngang trong tin hay cắt; đọc được đủ không |
| P7 | B | RPHT_625 | [RPHT_210] | Khu vực soạn tin đang mở rộng (Z08) khi qua ngưỡng 880, ở 390, chiều cao 500, khi mở drawer và khi quay lại danh sách rồi chọn lại |
| P7 | B | RPHT_626 | [RPHT_211] | G036 BR28 sau Z01: ở 1600 / 1000 / 640 / 390 trang và khung chat không có thanh cuộn ngang, thẻ tệp / link / ảnh co theo khung |
| P7 | B | RPHT_627 | [RPHT_212] | Dòng xem trước dạng "Tên người gửi: tên file dài" (Z02) khi thu hẹp từ 1920 đến 390: một dòng, "…", không che thời gian / badge |
| P7 | B | RPHT_628 | [RPHT_213] | Ô tìm kiếm, nút / menu bộ lọc ở đầu danh sách khi danh sách hẹp nhất (880, kéo hẹp) và khi giãn toàn khu vực (700, 390) |

## Rà trùng

Đối chiếu theo `wiki/qa/features/OUTLINE-1712/_notes-dot3-gop.md` (mục Z01) và mục "Điểm báo lại orchestrator" của từng part. **Không có cặp trùng thật** (cùng trạng thái dựng + cùng thao tác + cùng kỳ vọng chấm) → bỏ 0. Các cặp chồng một phần giữ cả hai, ghi "Chồng một phần" ở Note của case (ID mới):

| Cặp (ID mới, ID part) | Phần chồng | Khác nhau → lý do giữ |
| --- | --- | --- |
| [RPHT_036] (P2 116), [RPHT_038] (P2 118), [RPHT_047] (P2 127) ↔ [RPHT_070] (P3 213), [RPHT_071] (P3 214) | Đóng drawer ở `< 880` bằng icon / backdrop (vế đóng AC-06) | P3 là chủ sở hữu vế đóng AC-06 (drawer mở lại ở `< 880` rồi thu hẹp tiếp mới đóng); P2 mở drawer thẳng ở 700 và chấm AC-13 (bố cục + tin đầu vùng nhìn T1 = T0 trên HT-07 cuộn được) / BR-11 (click lên ảnh, liên kết). Theo ghi chú orchestrator: vế đóng AC-06 `< 880` → P3; P2 giữ đóng ở 880–1220 ([RPHT_035], [RPHT_037]) — ba case P2 ở 700 giữ vì chấm AC-13 / BR-11, không chấm AC-06 (AC-06 trong Trace chỉ là mã phụ; ma trận AC-06 ghi phủ chính bằng [RPHT_069]–[RPHT_071]) |
| [RPHT_035]–[RPHT_038] (P2 115–118) ↔ [RPHT_172] (P6 518) | Vị trí cuộn chat khi đóng drawer | AC-13 nói nguyên văn "bố cục và vị trí cuộn của chat phía sau giữ nguyên" → P2 kiểm tin đầu vùng nhìn (HT-07); P6 kiểm BR-18 vế 3 / AC-28 [2] "phần đang đọc" (HT-05, `LMC-060`, cả 1000 và 700). TP §7 giao vị trí đọc cho P6; P2 giữ đúng chữ AC-13 — xem mục sửa TP |
| [RPHT_107], [RPHT_108], [RPHT_112] (P4 309, 310, 314) ↔ [RPHT_035]–[RPHT_038] (P2), [RPHT_070], [RPHT_071] (P3) | Bước "drawer đóng, vị trí cuộn giữ nguyên" | P4 chỉ dùng làm mốc trước khi kiểm chat cuộn lại được, không nhảy về tin mới nhất (AC-19 / BR-12) |
| [RPHT_040] (P2 120) ↔ [RPHT_082] (P3 225) | Đóng drawer bằng icon ở 1000 rồi resize → không tự mở lại | P3: drawer mở lại sau khi sidebar bị ẩn do resize (AC-18 [3]); P2: drawer mở thẳng ở 1000, đi qua biên 1219 / 1220 (BR-10 vế 3) |
| [RPHT_041] (P2 121) ↔ [RPHT_083] (P3 226) | Đóng drawer bằng backdrop rồi mở rộng → không tự mở lại | P2 đóng ở 700 (`< 880`) rồi đi qua 880–1219; P3 đóng ở 1000 (AC-18 [3]) |
| [RPHT_006] (P1 006) ↔ [RPHT_092]–[RPHT_098] (P3 235–241) | Resize thẳng qua nhiều khoảng | P1 thanh đóng, chấm bố cục danh sách / chat; P3 thanh mở, chấm máy trạng thái thanh |
| [RPHT_092]–[RPHT_098] (P3) ↔ [RPHT_163], [RPHT_169] (P6 509, 515) | Chuỗi resize thẳng | P6 chấm nội dung soạn / vị trí đọc, không chấm trạng thái thanh |
| [RPHT_125] (P5 402) ↔ [RPHT_009] (P1 009) | Danh sách giãn khi chưa chọn hội thoại | P1 chấm thời gian / badge / trạng thái (AC-07); P5 chấm "…" + một dòng (AC-25) |
| [RPHT_128] (P5 405) ↔ khối P4 BR-14 | Kéo danh sách | P5 chỉ dùng kéo để tạo "không đủ không gian" cho truncate |
| [RPHT_142], [RPHT_143] (P5 419, 420) ↔ [RPHT_099]–[RPHT_106] (P4) | Drawer mở ở chiều cao thấp, nội dung phía sau không cuộn theo | P5 chấm AC-30 [3] (nội dung drawer cuộn được, icon đóng dùng được ở H = 500); P4 chấm AC-15 / BR-12 (chặn cuộn chat, danh sách, trang ở mọi điểm lăn chuột) |
| [RPHT_199], [RPHT_200], [RPHT_201], [RPHT_202], [RPHT_207], [RPHT_209] (P7 611, 612, 613, 614, 622, 624) ↔ [RPHT_050]–[RPHT_056], [RPHT_099]–[RPHT_101], khối P3, [RPHT_043], [RPHT_136] | Nhóm B lặp một phần kỳ vọng nhóm A | Đã ghi trong file P7: popup lúc resize, hiệu ứng, trình duyệt khác, viewer khi drawer, cách ngắt chuỗi liền — điều kiện khác nhóm A |

Không thêm case mới: rà ma trận các part, mọi BR / AC / quy tắc §2.3 intake đã có ≥ 1 case nhóm A khẳng định, trừ AC-11 (chỉ có `Chờ Q-02`, đúng chính sách D1). Vế §4.1 "cuộn danh sách cạnh chat" đã được P7 bổ sung ([RPHT_179], [RPHT_180]).

## Mã Q tạm → chính thức

Số Q lớn nhất đã dùng trước bước gộp: Q-19 (intake Q-01…Q-16, TP §5.2 Q-17…Q-19). Không có cặp Q tạm trùng nghĩa với nhau hay với Q-01…Q-19 (Q-21 gần Q-18, Q-22 gần Q-07, Q-23 gần Q-14 — khác câu hỏi, gửi BA cùng nhau).

| Mã tạm | Mã chính thức | Nội dung rút gọn | Case (ID mới) | Mức |
| --- | --- | --- | --- | --- |
| Q-P2-01 | Q-20 | Drawer chiều rộng cố định W0 ở trang hẹp 390 px: tràn / co, còn backdrop, icon đóng trong vùng nhìn | [RPHT_185] (Chờ) | Chặn 1 case nhóm B |
| Q-P5-01 | Q-21 | BR-15 "các trường hiển thị một dòng tương ứng" gồm trường nào; tên file dài trong thẻ file cắt hay xuống dòng | [RPHT_133] | Không chặn (gửi cùng Q-18) |
| Q-P6-01 | Q-22 | A → B → A: nội dung soạn / đính kèm / trả lời của A có giữ | [RPHT_188] | Không chặn (gửi cùng Q-07) |
| Q-P7-01 | Q-23 | Sidebar Thành viên / Nhóm chung hiện lại sau ẩn do resize / mở lại: nội dung cuối hay Sidebar Thông tin | [RPHT_181], [RPHT_182], [RPHT_199] | Không chặn (gửi cùng Q-14) |
| Q-P7-02 | Q-24 | Soạn tin mở rộng (Z08) qua ngưỡng 880; quay lại rồi chọn lại có là "rời hội thoại" (`ZDD:22`, `ZDD:87`) | [RPHT_210] | Không chặn (gửi BA chung Z08 / Z01) |

## Sửa nội dung khi gộp (ngoài đổi ID / mã Q)

- Tham chiếu "thuộc P6", "P3 sở hữu", "case nhóm B ở P7", "Phân biệt P4", "P2 [RPHT_128]"… → "khối Pn" (kèm dải ID khi cần) hoặc bỏ tiền tố part trước ID; "TP §7 P3" và "Z04 part P1" giữ (tên part của TP / feature khác).
- Nhãn quy ước P2 trùng tên với điểm chờ Hồng quyết TP §5.3 (D1…D5) → đổi: "quy ước D2" → "quy ước W0"; "quy ước D3" / "đề xuất P2 D3" → "seed bổ sung SB-P2"; "quy ước D4" → "quy ước PU". "D1…D5" trong file gộp chỉ còn nghĩa TP §5.3.
- "(quy ước part)" ở Precondition → "(Quy ước dữ liệu)".
- [RPHT_210] (P7 625): trích nguồn `ZDD:21` → `ZDD:22` (dòng "Quay lại hội thoại đang soạn … rời hội thoại" của file Z08 bản 17/12 là dòng 22; dòng 21 là "Tiếp tục tại vị trí đang chỉnh sửa"), Note thêm `ZDD:87` (BR-04 Z08).
- Note thêm dòng "Chồng một phần" (trước `Evidence:`): [RPHT_035]–[RPHT_038], [RPHT_040], [RPHT_041], [RPHT_047], [RPHT_070], [RPHT_071], [RPHT_107], [RPHT_108], [RPHT_112], [RPHT_172].
- Note thêm "Q liên quan": [RPHT_188] Q-22 (part P6 liệt kê Q-P6-01 cho case này nhưng Note chưa ghi); [RPHT_199] thêm Q-23 (part P7 liệt kê Q-P7-01 cho [RPHT_611] bước 5 nhưng Note chưa ghi).
- Nhóm B khối P6 thêm 1 group row (part P6 không có group row nhóm B).
- Quy ước dữ liệu 7 part gộp thành một mục (R0, Đặt W / H, C0, C1, MT, MT-W, ĐT, W0, đo / đối chiếu, ĐCL, Đ1D, ĐTL, ĐG, Z, seed, seed bổ sung, thứ tự chạy) — không đổi nội dung thủ tục; khác biệt giữa part được ghi rõ theo khối (vd cách dựng "chưa chọn hội thoại": khối P1 / P4 / P5 → Blocked, khối P6 / P7 → bấm icon quay lại).

## Sửa sau review loop 0 (18/12)

Theo `wiki/qa/reviews/REVIEW-CR-RESPONSIVE-HOI-THOAI.md` (PASS 91.33, 0 MF, 5 SF, 6 N). Sau sửa: **213 case = nhóm A 183, nhóm B 30** (B = 14,1%); case `Chờ` = 18 (A 17 · B 1): Q-02 ×2, Q-03 ×1, Q-04 ×5, Q-05 ×4 ([RPHT_099] chỉ bước 6–7), Q-06 ×3, Q-17 ×2, Q-20 ×1.

- SF-3: 3 case GA-04 chuyển nhóm B → cuối nhóm A (khối P7); nhóm B đánh lại số liên tục. Không bỏ / không thêm case.
- SF-1: [RPHT_154] bỏ `Chờ Q-06` (khẳng định). SF-2: [RPHT_099] bước 6–7 (vế lăn trên danh sách) → `Chờ Q-05`.
- SF-4, SF-5, N-1, N-2, N-5: sửa chữ trong case / quy ước, không đổi ID (chi tiết ở Lịch sử cập nhật của file case).

Bảng dịch ID (ID gộp loop 0 → ID sau review; ID không có trong bảng giữ nguyên):

| ID gộp (loop 0) | ID sau review | ID part | Nhóm |
| --- | --- | --- | --- |
| [RPHT_204] | [RPHT_181] | P7 619 | B → A |
| [RPHT_205] | [RPHT_182] | P7 620 | B → A |
| [RPHT_206] | [RPHT_183] | P7 621 | B → A |
| [RPHT_181] | [RPHT_184] | P1 021 | B |
| [RPHT_182] | [RPHT_185] | P2 138 | B |
| [RPHT_183] | [RPHT_186] | P4 326 | B |
| [RPHT_184] | [RPHT_187] | P4 327 | B |
| [RPHT_185] | [RPHT_188] | P6 525 | B |
| [RPHT_186] | [RPHT_189] | P6 526 | B |
| [RPHT_187] | [RPHT_190] | P6 527 | B |
| [RPHT_188] | [RPHT_191] | P7 603 | B |
| [RPHT_189] | [RPHT_192] | P7 604 | B |
| [RPHT_190] | [RPHT_193] | P7 605 | B |
| [RPHT_191] | [RPHT_194] | P7 606 | B |
| [RPHT_192] | [RPHT_195] | P7 607 | B |
| [RPHT_193] | [RPHT_196] | P7 608 | B |
| [RPHT_194] | [RPHT_197] | P7 609 | B |
| [RPHT_195] | [RPHT_198] | P7 610 | B |
| [RPHT_196] | [RPHT_199] | P7 611 | B |
| [RPHT_197] | [RPHT_200] | P7 612 | B |
| [RPHT_198] | [RPHT_201] | P7 613 | B |
| [RPHT_199] | [RPHT_202] | P7 614 | B |
| [RPHT_200] | [RPHT_203] | P7 615 | B |
| [RPHT_201] | [RPHT_204] | P7 616 | B |
| [RPHT_202] | [RPHT_205] | P7 617 | B |
| [RPHT_203] | [RPHT_206] | P7 618 | B |
| [RPHT_207]–[RPHT_213] | giữ nguyên | P7 622–628 | B |
