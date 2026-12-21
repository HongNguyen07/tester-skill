# ID-MAP — NR-XEM-TRUOC-FILE: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator OUTLINE-1712 đợt 2, ngày 18/12/2026 (qa-test-case-writer). File gộp: `wiki/qa/test-cases/NR-XEM-TRUOC-FILE.md`. File part `NR-XEM-TRUOC-FILE-P1…P7.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P7, rồi nhóm B P1 → P7, giữ thứ tự dòng trong part.

> **Đổi số 18/12 (quyết định Hồng sau đợt 2):** thêm 5 case nhóm A `[XTFL_265]`–`[XTFL_269]` và 1 case nhóm B `[XTFL_315]` cho seed FX33–FX41; nhóm B cũ dịch +5. Mọi ID `[XTFL_nnn]` trong file này **đã đổi sang số hiện hành** (bảng ID, bỏ do trùng, chồng một phần, sửa nội dung khi gộp), **trừ dòng "Tổng" ngay dưới** (giữ số lúc gộp: B 45 = `[XTFL_265]`–`[XTFL_309]` cũ). Bảng đổi số: mục "Case thêm sau quyết định Hồng 18/12" cuối file.

> **Đổi số 21/12 (v1.0.1, quyết định Hồng — brief `wiki/qa/features/OUTLINE-2112/_brief-orchestrator.md` §5):** thêm 8 case nhóm A `[XTFL_270]`–`[XTFL_277]` (A.9) và 5 case nhóm B `[XTFL_324]`–`[XTFL_328]` (B.9) cho BR-32 mới / AC-49; nhóm B cũ dịch **+8**. Mọi `[XTFL_nnn]` nhóm B trong các mục "Bỏ do trùng", "Bảng ID", "Q tạm → Q chính thức", "Sửa nội dung khi gộp" **đã đổi sang số hiện hành 21/12**; dòng "Tổng" và toàn bộ mục "Case thêm sau quyết định Hồng 18/12" giữ số của thời điểm đó (cột "ID mới" của bảng +5 = số 18/12, tra tiếp bảng +8 ở mục cuối file). ID part (không ngoặc vuông, vd `XTFL_050`) không đổi.

Tổng: 313 dòng part (P1 49 A + 3 B; P2 30 A + 4 B; P3 48 A + 6 B; P4 40 A + 8 B; P5 45 A + 5 B; P6 41 A + 7 B; P7 13 A + 14 B) → **309 case** (nhóm A 264 `[XTFL_001]`–`[XTFL_264]`, nhóm B 45 `[XTFL_265]`–`[XTFL_309]`). **Bỏ do trùng: 4** (A 2, B 2). Chuyển nhóm: 0. Case mới: 0 (không phát hiện vế BR / AC nào thiếu case nhóm A mà có dữ liệu để viết — các lỗ còn lại do thiếu seed, ghi ở mục "Dữ liệu case đang dùng nhưng chưa có ở TP" của file gộp).

## Bỏ do trùng

| Part · ID cũ | Nhóm | Trùng với | Xử lý |
| --- | --- | --- | --- |
| P6 · XTFL_509 | A | P3 XTFL_227 → [XTFL_106] | Bước 2 của 509 (click nền tối ngoài F7.png ở mức 1) trùng bước 4 của 227. Nhánh riêng (mức 0,5) **gộp vào [XTFL_106]** thành bước 5; Trace 227 thêm UI55-1 |
| P7 · XTFL_605 | A | P1 XTFL_045…049 → [XTFL_045]–[XTFL_049] | 605 chỉ hover tại Panel Tài liệu / ghim / trích dẫn / tìm kiếm / dòng danh sách + hover thẻ khung chat; P1 đã có đúng các bước hover đó (kèm click) và hover thẻ khung chat ở [XTFL_001]. Note của 605 tự ghi "nếu P1 đã có hover cùng vị trí → gộp". Regression R5 trỏ về [XTFL_045]–[XTFL_049]; bỏ group row "R5" của P7; seed `F1_R5.pdf` không còn cần |
| P4 · XTFL_346 | B | P5 XTFL_450 → [XTFL_302] | Cùng tệp FX27.pdf, cùng mục tiêu (PDF hành động tự chạy, BR-27 liên quan). Bước "so host với F1.pdf" của 346 **gộp vào [XTFL_302]** (bước 7) |
| P7 · XTFL_622 | B | P5 XTFL_450 → [XTFL_302] | Cùng FX27.pdf. Bước "cuộn qua tất cả trang, click vùng hành động" của 622 **gộp vào [XTFL_302]** (bước 3). Vế domain giữ `Chờ Q-20` |

Chồng một phần — **giữ**, ghi chú ở Note: [XTFL_249] ↔ [XTFL_107] (ảnh lỗi + thao tác khác vs Esc PDF lỗi); [XTFL_259] ↔ [XTFL_100] (thêm bước gửi thật + đối chiếu app Zalo); [XTFL_255] ↔ [XTFL_106] (đặt hai trình xem cạnh nhau, regression R4); [XTFL_262]–[XTFL_264] (Firefox) ↔ case Chrome tương ứng; [XTFL_303] ↔ [XTFL_298] (ảnh vs PDF, cùng GA-11).

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | XTFL_001 | [XTFL_001] | Hover thẻ PDF 2 MB đủ điều kiện hiện tooltip "Nhấn để xem trước" và con trỏ bàn tay trên cả vùng thẻ |
| P1 | A | XTFL_002 | [XTFL_002] | Hover thẻ Word, Excel, ảnh dạng file đủ điều kiện đều hiện tooltip xem trước |
| P1 | A | XTFL_003 | [XTFL_003] | Icon Tải xuống không thuộc vùng thẻ: hover icon không hiện tooltip "Nhấn để xem trước" |
| P1 | A | XTFL_004 | [XTFL_004] | Điều kiện xem trước xét theo đuôi và dung lượng, không mở bộ xem để thử: file hỏng / có mật khẩu vẫn hiện tooltip |
| P1 | A | XTFL_005 | [XTFL_005] | Link file đã hết hạn không làm mất tooltip: điều kiện không xét thời hạn link |
| P1 | A | XTFL_006 | [XTFL_006] | Tin file vừa đến real time (không tải lại trang) đủ điều kiện ngay khi hover |
| P1 | A | XTFL_007 | [XTFL_007] | File .pptx ngoài phạm vi: hover không tooltip, click tải về máy kèm TOAST-01 |
| P1 | A | XTFL_008 | [XTFL_008] | Ảnh .webp gửi dạng file ngoài phạm vi: hover không tooltip, click tải về máy kèm TOAST-01 |
| P1 | A | XTFL_009 | [XTFL_009] | Tên file không có đuôi không đủ điều kiện: không tooltip, click tải |
| P1 | A | XTFL_010 | [XTFL_010] | Đuôi cuối .zip dù tên có ".docx" ở giữa: không tooltip, click tải |
| P1 | A | XTFL_011 | [XTFL_011] | Word 97-2003 đuôi .doc đủ điều kiện: tooltip và mở Trình xem bằng bộ xem Microsoft |
| P1 | A | XTFL_012 | [XTFL_012] | Excel 97-2003 đuôi .xls đủ điều kiện: tooltip và mở Trình xem bằng bộ xem Microsoft |
| P1 | A | XTFL_013 | [XTFL_013] | Ảnh dạng file đuôi .jpeg đủ điều kiện: tooltip và mở Trình xem hiển thị ảnh |
| P1 | A | XTFL_014 | [XTFL_014] | Đuôi viết hoa .XLSX vẫn đủ điều kiện: tooltip và mở bằng bộ xem Microsoft |
| P1 | A | XTFL_015 | [XTFL_015] | Đuôi in hoa .PDF, .JPG và hoa-thường lẫn .Docx đều đủ điều kiện xem trước |
| P1 | A | XTFL_016 | [XTFL_016] | Tên file nhiều dấu chấm, đuôi cuối .pdf: đủ điều kiện xem trước |
| P1 | A | XTFL_017 | [XTFL_017] | PDF 18 MB vượt ngưỡng: hover không tooltip, click tải về máy kèm TOAST-01 |
| P1 | A | XTFL_018 | [XTFL_018] | F10.docx dung lượng đúng mốc (10.485.760 B) vẫn xem trước được |
| P1 | A | XTFL_019 | [XTFL_019] | F11.docx vượt mốc 1 byte (10.485.761 B): không xem trước, click tải về máy |
| P1 | A | XTFL_020 | [XTFL_020] | F12.xlsx dung lượng đúng mốc (5.242.880 B) vẫn xem trước được |
| P1 | A | XTFL_021 | [XTFL_021] | F13.xlsx vượt mốc 1 byte (5.242.881 B): không xem trước, click tải về máy |
| P1 | A | XTFL_022 | [XTFL_022] | F14.pdf dung lượng đúng mốc (10.485.760 B) vẫn xem trước được |
| P1 | A | XTFL_023 | [XTFL_023] | F15.pdf vượt mốc 1 byte (10.485.761 B): không xem trước, click tải về máy |
| P1 | A | XTFL_024 | [XTFL_024] | F16.jpg dung lượng đúng mốc (10.485.760 B) vẫn xem trước được |
| P1 | A | XTFL_025 | [XTFL_025] | F17.jpg vượt mốc 1 byte (10.485.761 B): không xem trước, click tải về máy |
| P1 | A | XTFL_026 | [XTFL_026] | Bốn loại file nhỏ hơn mốc 1 byte đều xem trước được (phân biệt cả cách tính MB nhị phân) |
| P1 | A | XTFL_027 | [XTFL_027] | Biên đuôi .doc: đúng 10 MB xem trước, 10 MB + 1 byte tải về máy |
| P1 | A | XTFL_028 | [XTFL_028] | Biên đuôi .xls: đúng 5 MB xem trước, 5 MB + 1 byte tải về máy |
| P1 | A | XTFL_029 | [XTFL_029] | Biên ảnh dạng file .png và .jpeg: đúng 10 MB xem trước, PNG 10 MB + 1 byte tải về máy |
| P1 | A | XTFL_030 | [XTFL_030] | Thẻ của tệp biên (đúng mốc và vượt 1 byte) hiển thị chuỗi dung lượng làm tròn thế nào |
| P1 | A | XTFL_031 | [XTFL_031] | Tin PDF không mang dung lượng: hover không tooltip, click tải về máy kèm TOAST-01 |
| P1 | A | XTFL_032 | [XTFL_032] | Tin PDF đang ở trạng thái Đang gửi: không tooltip, click không mở Trình xem file |
| P1 | A | XTFL_033 | [XTFL_033] | Tin PDF ở trạng thái Lỗi gửi: không tooltip, click không mở Trình xem file |
| P1 | A | XTFL_034 | [XTFL_034] | Icon Tải xuống trên thẻ Đang gửi / Lỗi gửi giữ hành vi hiện tại, không mở Trình xem file |
| P1 | A | XTFL_035 | [XTFL_035] | Tin chuyển từ Đang gửi sang Đã gửi (không tải lại trang) thì đủ điều kiện xem trước |
| P1 | A | XTFL_036 | [XTFL_036] | Click icon Tải xuống trên thẻ PDF đủ điều kiện: tải về máy kèm TOAST-01, Trình xem file không mở |
| P1 | A | XTFL_037 | [XTFL_037] | File đã tải về máy vẫn đủ điều kiện: click tên file mở Trình xem, không tải lại |
| P1 | A | XTFL_038 | [XTFL_038] | Icon Tải xuống trên mọi thẻ (Word, Excel, ảnh, file ngoài phạm vi, file vượt ngưỡng) đều tải kèm TOAST-01, không mở Trình xem |
| P1 | A | XTFL_039 | [XTFL_039] | Tin PDF do khách gửi trong hội thoại cá nhân và do thành viên gửi trong hội thoại nhóm đều xem trước được |
| P1 | A | XTFL_040 | [XTFL_040] | Tin PDF do nhân sự gửi từ Zalo Chat (chính user A và nhân sự khác) xem trước được |
| P1 | A | XTFL_041 | [XTFL_041] | Tin PDF do tài khoản Zalo đang liên kết gửi từ app Zalo xem trước được trên Zalo Chat |
| P1 | A | XTFL_042 | [XTFL_042] | Tin chuyển tiếp có file PDF xem trước được |
| P1 | A | XTFL_043 | [XTFL_043] | Tin PDF đã thu hồi vẫn hiện tooltip và mở Trình xem, thẻ giữ nhãn thu hồi |
| P1 | A | XTFL_044 | [XTFL_044] | Tin PDF đã xóa vẫn hiện tooltip và mở Trình xem, thẻ giữ cách hiển thị xóa |
| P1 | A | XTFL_045 | [XTFL_045] | Click F1.pdf tại mục Tài liệu của Panel Thông tin giữ hành vi hiện tại, không mở Trình xem file |
| P1 | A | XTFL_046 | [XTFL_046] | Click F1.pdf tại popup tin ghim giữ hành vi hiện tại, không mở Trình xem file |
| P1 | A | XTFL_047 | [XTFL_047] | Click phần trích dẫn F1.pdf trong tin trả lời giữ hành vi hiện tại, không mở Trình xem file |
| P1 | A | XTFL_048 | [XTFL_048] | Click dòng tin nhắn F1.pdf trên danh sách hội thoại không mở Trình xem file, không tải file |
| P1 | A | XTFL_049 | [XTFL_049] | Click kết quả tìm kiếm có F1.pdf giữ hành vi hiện tại, không mở Trình xem file |
| P2 | A | XTFL_101 | [XTFL_050] | Mở F8.pdf 9 MB: thẻ hiện icon đang tải, Trình xem mở với icon đang tải ở giữa, thanh công cụ PDF chỉ hiện sau khi trang 1 hiển thị |
| P2 | A | XTFL_102 | [XTFL_051] | Mở xem trước F1.pdf: Trình xem mở ngay tại CV-B, không mở tab mới, không tải file, không toast |
| P2 | A | XTFL_103 | [XTFL_052] | Icon đang tải trên thẻ cũng xuất hiện khi lấy file Word, Excel, ảnh dạng file rồi trở về icon loại file |
| P2 | A | XTFL_104 | [XTFL_053] | Lấy file mất 10 giây (dưới mốc 15 giây): icon đang tải suốt thời gian chờ, Trình xem mở khi lấy xong, không TOAST-02 |
| P2 | A | XTFL_105 | [XTFL_054] | Link file đã hết hạn khi click: không mở Trình xem, icon trở về, TOAST-02, tự tải theo logic tải hiện tại, không TOAST-01 |
| P2 | A | XTFL_106 | [XTFL_055] | File không còn trên Zalo khi click: không mở Trình xem, icon trở về, TOAST-02, tự tải theo logic tải hiện tại, không TOAST-01 |
| P2 | A | XTFL_107 | [XTFL_056] | Lỗi kết nối khi lấy file F1.pdf: không mở Trình xem, TOAST-02, tự tải F1.pdf về máy, không TOAST-01 |
| P2 | A | XTFL_108 | [XTFL_057] | Quá 15 giây chưa lấy được file: chỉ bỏ chờ khi quá mốc 15 giây, TOAST-02 + tự tải, file về muộn ở giây 40 không mở Trình xem |
| P2 | A | XTFL_109 | [XTFL_058] | Không lấy được file Word, Excel, ảnh dạng file: cả 3 loại đều không mở Trình xem, TOAST-02 và tự tải |
| P2 | A | XTFL_110 | [XTFL_059] | TOAST-02 hiển thị theo kiểu toast hiện tại: cùng vị trí, kiểu khung và cách tự ẩn như TOAST-01, chữ đúng nguyên văn |
| P2 | A | XTFL_111 | [XTFL_060] | Mất mạng khi click: không lấy được file và lượt tự tải cũng lỗi → TOAST-02 kèm toast lỗi tải hiện tại, không TOAST-01 |
| P2 | A | XTFL_112 | [XTFL_061] | Tin file đã thu hồi và file không còn trên Zalo: tooltip vẫn hiện, TOAST-02, lượt tự tải báo lỗi như tải file thu hồi hiện tại, không TOAST-01 |
| P2 | A | XTFL_113 | [XTFL_062] | Tin F18.pdf gửi trước thời điểm triển khai, lấy được file: có tooltip và mở Trình xem như tin mới |
| P2 | A | XTFL_114 | [XTFL_063] | Tin F18.pdf gửi trước thời điểm triển khai, link hết hạn khi click: vẫn có tooltip, không mở Trình xem, TOAST-02 và tự tải |
| P2 | A | XTFL_115 | [XTFL_064] | Tin file cũ xét điều kiện như tin mới: Word cũ ≤ 10 MB mở Trình xem, PDF cũ > 10 MB vẫn tải và hiện TOAST-01 |
| P2 | A | XTFL_116 | [XTFL_065] | Click tên file F5.docx 3 lần liên tiếp: chỉ một lượt lấy file, một Trình xem file, không tải file |
| P2 | A | XTFL_117 | [XTFL_066] | Click lại thẻ trong lúc đang lấy file (icon đang tải): không phát sinh lượt lấy file mới, Trình xem mở một lần đúng thời điểm của cú click đầu |
| P2 | A | XTFL_118 | [XTFL_067] | Click liên tục thẻ có link hết hạn: chỉ một TOAST-02 và một lượt tự tải, không tải trùng |
| P2 | A | XTFL_119 | [XTFL_068] | Đang lấy F8 thì click F5.docx: dừng lấy F8, icon F8 trở về, chỉ mở Trình xem hiển thị F5.docx |
| P2 | A | XTFL_120 | [XTFL_069] | File bị dừng lấy (F8 chậm quá 15 giây) không phát sinh TOAST-02 hay lượt tự tải về sau |
| P2 | A | XTFL_121 | [XTFL_070] | Đang lấy F8 thì click file khác không lấy được: dừng F8, chỉ file vừa click có TOAST-02 và được tự tải |
| P2 | A | XTFL_122 | [XTFL_071] | Đang lấy file thì click icon Tải xuống của chính thẻ đó: tải + TOAST-01, còn việc dừng lấy file và mở Trình xem chờ BA |
| P2 | A | XTFL_123 | [XTFL_072] | Đang lấy file thì click thẻ file không đủ điều kiện (F2.pptx): F2 tải + TOAST-01, số phận lượt lấy F8 chờ BA |
| P2 | A | XTFL_124 | [XTFL_073] | Đang lấy F8 thì chuyển sang hội thoại với C: chuyển hội thoại bình thường, lấy xong F8 cũng không mở Trình xem |
| P2 | A | XTFL_125 | [XTFL_074] | Chuyển sang CV-C rồi quay lại CV-B khi F8 chưa lấy xong: Trình xem vẫn không mở sau khi lấy xong |
| P2 | A | XTFL_126 | [XTFL_075] | Chuyển hội thoại khi đang lấy file chậm quá 15 giây: TOAST-02/tự tải có xảy ra không và icon khi quay lại — chờ BA |
| P2 | A | XTFL_127 | [XTFL_076] | Tài khoản Zalo T2 mất kết nối, lấy được file: tooltip vẫn hiện và mở Trình xem hiển thị F1_K2.pdf |
| P2 | A | XTFL_128 | [XTFL_077] | Tài khoản Zalo T2 mất kết nối, không lấy được file: tooltip vẫn hiện, không mở Trình xem, TOAST-02 và tự tải |
| P2 | A | XTFL_129 | [XTFL_078] | Tin chuyển tiếp có file không lấy được file của tin chuyển tiếp: tooltip vẫn hiện, TOAST-02 và tự tải như tin thường |
| P2 | A | XTFL_130 | [XTFL_079] | Link file của tin gốc hết hạn nhưng tin chuyển tiếp còn lấy được: vẫn mở Trình xem vì file lấy theo tin chuyển tiếp |
| P3 | A | XTFL_201 | [XTFL_080] | Trình xem phủ màn Hội thoại, vùng nội dung ở trên, thanh thông tin ở cạnh dưới đủ thành phần, Thông tin gửi đúng khuôn 3 phần |
| P3 | A | XTFL_202 | [XTFL_081] | Tin thành viên nhóm có tên gợi nhớ: thanh thông tin hiển thị avatar của C và tên gợi nhớ, không hiển thị tên Zalo |
| P3 | A | XTFL_203 | [XTFL_082] | Tin thành viên nhóm chưa có tên gợi nhớ: thanh thông tin hiển thị avatar của D và tên Zalo |
| P3 | A | XTFL_204 | [XTFL_083] | Tin nhân sự gửi từ Zalo Chat: thanh thông tin hiển thị avatar và tên của nhân sự gửi tin |
| P3 | A | XTFL_205 | [XTFL_084] | Tin tài khoản Zalo đang liên kết gửi từ app Zalo: thanh thông tin hiển thị avatar và tên Zalo của T1 |
| P3 | A | XTFL_206 | [XTFL_085] | Tên file vượt độ rộng tại thanh thông tin bị cắt "...", hover hiện tooltip tên đầy đủ kèm đuôi |
| P3 | A | XTFL_207 | [XTFL_086] | Tên file tiếng Việt có dấu, emoji, gạch dài hiển thị đầy đủ kèm đuôi như trên thẻ file |
| P3 | A | XTFL_208 | [XTFL_087] | Click avatar và tên file tại thanh thông tin không mở gì, không tải file |
| P3 | A | XTFL_209 | [XTFL_088] | Tin gửi trong ngày chạy hiển thị "Hôm nay lúc HH:mm" theo giờ gửi, không theo giờ mở |
| P3 | A | XTFL_210 | [XTFL_089] | Tin gửi ngày liền trước hiển thị "Hôm qua lúc HH:mm" |
| P3 | A | XTFL_211 | [XTFL_090] | Tin gửi trước ngày liền trước hiển thị "dd/MM/yyyy lúc HH:mm" |
| P3 | A | XTFL_212 | [XTFL_091] | Tin đồng bộ về sau khi tài khoản kết nối lại: thời gian là lúc gửi, không phải lúc đồng bộ |
| P3 | A | XTFL_213 | [XTFL_092] | Tin chuyển tiếp có file: người gửi, thời gian lấy theo tin chuyển tiếp, không theo tin gốc |
| P3 | A | XTFL_214 | [XTFL_093] | Đổi tên gợi nhớ người gửi khi Trình xem đang mở: thanh thông tin giữ tên lúc mở |
| P3 | A | XTFL_215 | [XTFL_094] | Đóng rồi mở lại Trình xem sau khi đổi tên gợi nhớ: thanh thông tin hiển thị tên mới |
| P3 | A | XTFL_216 | [XTFL_095] | Người gửi đổi avatar Zalo khi Trình xem đang mở: giữ avatar lúc mở, lần mở sau hiển thị avatar mới |
| P3 | A | XTFL_217 | [XTFL_096] | Người gửi chưa có tên gợi nhớ đổi tên Zalo khi Trình xem đang mở: giữ tên lúc mở, lần mở sau hiển thị tên mới |
| P3 | A | XTFL_218 | [XTFL_097] | Tải xuống tại Trình xem PDF: tooltip "Lưu về máy", tải file + TOAST-01, giữ trang 3 và mức 2 |
| P3 | A | XTFL_219 | [XTFL_098] | Tải xuống tại Trình xem Excel: Trình xem giữ sheet đang xem |
| P3 | A | XTFL_220 | [XTFL_099] | Tải xuống tại Trình xem ảnh: tải file gốc, giữ mức 2; tải xong vẫn xem trước được |
| P3 | A | XTFL_221 | [XTFL_100] | Icon Đóng: tooltip "Đóng", đóng PDF và giữ vị trí cuộn, nội dung đang soạn, trạng thái trả lời |
| P3 | A | XTFL_222 | [XTFL_101] | Esc với PDF: đóng Trình xem, giữ ba trạng thái hội thoại, không thoát về danh sách đoạn chat |
| P3 | A | XTFL_223 | [XTFL_102] | Esc với ảnh dạng file: đóng Trình xem, giữ ba trạng thái hội thoại, không thoát về danh sách đoạn chat |
| P3 | A | XTFL_224 | [XTFL_103] | Esc với Word: Trình xem không đóng, nội dung giữ nguyên, không thoát đoạn chat |
| P3 | A | XTFL_225 | [XTFL_104] | Esc với Excel khi đã chọn ô B5: Trình xem không đóng, nội dung giữ nguyên, không thoát đoạn chat |
| P3 | A | XTFL_226 | [XTFL_105] | Icon Đóng đóng được Word và Excel (loại không đóng bằng Esc), giữ nội dung đang soạn |
| P3 | A | XTFL_227 | [XTFL_106] | Click vùng trống trong Trình xem (nền ngoài trang PDF, nền ngoài ảnh ở mức 1 và mức 0,5) không đóng Trình xem |
| P3 | A | XTFL_228 | [XTFL_107] | Esc khi PDF đang hiển thị trạng thái lỗi: đóng Trình xem |
| P3 | A | XTFL_229 | [XTFL_108] | Esc khi PDF đang tải: đóng Trình xem, nội dung tải xong sau đó không làm Trình xem tự mở lại |
| P3 | A | XTFL_230 | [XTFL_109] | Esc khi ảnh dạng file đang tải: đóng Trình xem, ảnh tải xong không làm Trình xem tự mở lại |
| P3 | A | XTFL_231 | [XTFL_110] | Esc khi đang nhập ô số trang chưa Enter: đóng Trình xem, số trang đang nhập không được áp dụng |
| P3 | A | XTFL_232 | [XTFL_111] | Tải lại trang khi Trình xem đang mở: Trình xem đóng và không tự mở lại sau khi trang tải xong |
| P3 | A | XTFL_233 | [XTFL_112] | Back của trình duyệt khi Trình xem đang mở: Trình xem đóng theo trang |
| P3 | A | XTFL_234 | [XTFL_113] | Click thông báo trình duyệt của tin mới từ tab khác: quay về tab Zalo Chat, Trình xem đóng, chuyển sang hội thoại được click |
| P3 | A | XTFL_235 | [XTFL_114] | Click thông báo trình duyệt khi Trình xem Word đang mở (loại không đóng bằng Esc): Trình xem đóng, chuyển hội thoại |
| P3 | A | XTFL_236 | [XTFL_115] | Mở lại PDF sau khi đóng ở trang 5, mức 2: bắt đầu lại trang 1, mức 1 |
| P3 | A | XTFL_237 | [XTFL_116] | Mở lại Word và Excel: Word về trang đầu, Excel về sheet mặc định |
| P3 | A | XTFL_238 | [XTFL_117] | Mở lại ảnh dạng file sau khi đóng ở mức 3 đã kéo: bắt đầu lại mức 1, căn giữa |
| P3 | A | XTFL_239 | [XTFL_118] | Trình xem không có thao tác tin nhắn (trả lời, chuyển tiếp, ghim, thu hồi, xóa) và không có sửa, in, chia sẻ |
| P3 | A | XTFL_240 | [XTFL_119] | Tin bị thu hồi khi Trình xem đang mở: giữ nội dung, không đóng, không toast; tải xuống như thẻ; lần mở sau xét điều kiện lúc mở |
| P3 | A | XTFL_241 | [XTFL_120] | Tin bị xóa khi Trình xem đang mở: giữ nội dung, không đóng, không toast; tải xuống như thẻ |
| P3 | A | XTFL_242 | [XTFL_121] | User mất quyền xem hội thoại khi Trình xem đang mở: giữ nội dung, không đóng, không toast; tải xuống như thẻ |
| P3 | A | XTFL_243 | [XTFL_122] | Hội thoại được gỡ phân công khi Trình xem đang mở: giữ nội dung, không đóng, không toast; tải xuống như thẻ |
| P3 | A | XTFL_244 | [XTFL_123] | Tài khoản Zalo mất kết nối khi Trình xem đang mở: giữ nội dung, không đóng, không toast; tải xuống như thẻ |
| P3 | A | XTFL_245 | [XTFL_124] | Tài khoản Zalo bị hủy liên kết khi Trình xem đang mở: giữ nội dung, không đóng, không toast; tải xuống như thẻ |
| P3 | A | XTFL_246 | [XTFL_125] | Tin mới ở hội thoại khác khi Trình xem đang mở: Trình xem giữ nguyên, danh sách hội thoại cập nhật theo logic hiện tại |
| P3 | A | XTFL_247 | [XTFL_126] | Tin mới trong chính hội thoại đang mở Trình xem: Trình xem không đóng, tin mới có trong khung chat sau khi đóng |
| P3 | A | XTFL_248 | [XTFL_127] | Mở, xem, đóng Trình xem không đổi vị trí, phân công, trạng thái đọc của hội thoại và không phát sinh thông báo |
| P4 | A | XTFL_301 | [XTFL_128] | Click tên F5.docx: Trình xem file mở tại hội thoại, bộ xem Microsoft hiển thị trang đầu |
| P4 | A | XTFL_302 | [XTFL_129] | Click tên F6.xlsx: bộ xem Microsoft mở ở sheet mặc định S1 của file |
| P4 | A | XTFL_303 | [XTFL_130] | Word nhiều trang: cuộn dọc trong bộ xem Microsoft xem được đủ 8 trang |
| P4 | A | XTFL_304 | [XTFL_131] | Word giữ định dạng như file gốc: chữ đỏ đậm, bảng 3×3, ảnh nhúng, số trang chân trang |
| P4 | A | XTFL_305 | [XTFL_132] | File định dạng cũ FX01.doc và FX02.xls hiển thị bằng bộ xem Microsoft với nội dung đúng |
| P4 | A | XTFL_306 | [XTFL_133] | Excel chuyển từ S1 sang S2: hiển thị S2 giữ định dạng gốc, không có thao tác sửa/tải/in/chia sẻ |
| P4 | A | XTFL_307 | [XTFL_134] | Excel: click ô B5 rồi gõ ký tự chỉ xem được nội dung ô, nội dung không thay đổi |
| P4 | A | XTFL_308 | [XTFL_135] | Excel: cuộn ngang, dọc, chuyển tới S3; ô nền vàng và ô công thức hiển thị như file gốc |
| P4 | A | XTFL_309 | [XTFL_136] | E2E thật: khách gửi Word và Excel mới từ app Zalo, user xem trước được ngay qua bộ xem Microsoft |
| P4 | A | XTFL_310 | [XTFL_137] | Bộ xem Microsoft với Word: giao diện tiếng Việt, không có thao tác sửa, tải, in, chia sẻ |
| P4 | A | XTFL_311 | [XTFL_138] | Bộ xem Microsoft với Excel: giao diện tiếng Việt, không có thao tác sửa, tải, in, chia sẻ |
| P4 | A | XTFL_312 | [XTFL_139] | Trình duyệt đặt ngôn ngữ tiếng Anh: giao diện bộ xem Microsoft vẫn hiển thị tiếng Việt |
| P4 | A | XTFL_313 | [XTFL_140] | Excel đã chọn ô B5, giữ Ctrl và cuộn lên: chỉ nội dung phóng to, trình duyệt và Zalo Chat giữ nguyên |
| P4 | A | XTFL_314 | [XTFL_141] | Word giữ Ctrl và cuộn lên: chỉ nội dung F5.docx phóng to, trình duyệt và Zalo Chat giữ nguyên |
| P4 | A | XTFL_315 | [XTFL_142] | Ctrl và cuộn nhiều nấc lên rồi xuống trên Word, Excel: zoom trình duyệt vẫn 100% sau khi đóng |
| P4 | A | XTFL_316 | [XTFL_143] | Word bị hỏng F25.docx: Trình xem mở, bộ xem báo lỗi, không toast; Tải xuống và Đóng dùng được |
| P4 | A | XTFL_317 | [XTFL_144] | Excel có mật khẩu F26.xlsx: Trình xem mở, bộ xem báo lỗi, không toast; Tải xuống và Đóng dùng được |
| P4 | A | XTFL_318 | [XTFL_145] | Excel 3 MB vượt khả năng hiển thị F27.xlsx: Trình xem mở, bộ xem báo lỗi, không toast |
| P4 | A | XTFL_319 | [XTFL_146] | Tệp ảnh đổi đuôi thành FX22.docx: Trình xem mở, bộ xem báo lỗi, không toast |
| P4 | A | XTFL_320 | [XTFL_147] | Word có mật khẩu FX23.docx: Trình xem mở, bộ xem báo lỗi, không toast |
| P4 | A | XTFL_321 | [XTFL_148] | Đang xem Word thì máy mất kết nối, bộ xem không tải tiếp được: báo lỗi của bộ xem, Trình xem không tự đóng |
| P4 | A | XTFL_322 | [XTFL_149] | Đang xem Excel thì máy mất kết nối, chuyển sheet: báo lỗi của bộ xem, Trình xem không tự đóng |
| P4 | A | XTFL_323 | [XTFL_150] | Link truy cập file tạm của F5.docx gọi lại sau 6 phút không trả file |
| P4 | A | XTFL_324 | [XTFL_151] | Đóng rồi mở lại F5.docx sau 6 phút: hệ thống tạo link mới, Trình xem hiển thị F5.docx |
| P4 | A | XTFL_325 | [XTFL_152] | Mở F6.xlsx hai lần liên tiếp trong vòng 1 phút: mỗi lần mở có link tạm khác nhau |
| P4 | A | XTFL_326 | [XTFL_153] | Link tạm không chứa tên file và thông tin người gửi (Word của khách B, Excel nhân sự E gửi trong nhóm) |
| P4 | A | XTFL_327 | [XTFL_154] | Link tạm trỏ về Zalo Chat; bộ xem Microsoft không nhận link file gốc trên Zalo |
| P4 | A | XTFL_328 | [XTFL_155] | Gọi lại link tạm trong vòng 5 phút từ cửa sổ ngoài phiên đăng nhập: link dùng một lần hay nhiều lần |
| P4 | A | XTFL_329 | [XTFL_156] | Giữ Trình xem Word, Excel mở quá 5 phút rồi cuộn trang, chuyển sheet khi link tạm đã hết hiệu lực |
| P4 | A | XTFL_330 | [XTFL_157] | Link tạm do A2 tạo được gọi lại trong 5 phút sau khi A2 bị thu quyền xem hội thoại |
| P4 | A | XTFL_331 | [XTFL_158] | Mở PDF F1.pdf không phát sinh request tới bộ xem Microsoft; đối chứng Word có request tới bộ xem |
| P4 | A | XTFL_332 | [XTFL_159] | Mở ảnh dạng file F7.png không phát sinh request tới bộ xem Microsoft |
| P4 | A | XTFL_333 | [XTFL_160] | Danh sách tên miền nhận request khi mở PDF và ảnh dạng file — vế "hệ thống bên ngoài" |
| P4 | A | XTFL_334 | [XTFL_161] | Ba vai đều xem được CV-B (ADM, A, A2): ai tải được file thì xem trước được |
| P4 | A | XTFL_335 | [XTFL_162] | Nhân sự không có quyền xem hội thoại của T1 (U0) không thấy CV-B nên không có thẻ file để xem trước |
| P4 | A | XTFL_336 | [XTFL_163] | Nhóm chỉ đọc do T1 đã rời nhóm (N2): xem trước F5.docx bằng bộ xem Microsoft, nhóm giữ chỉ đọc |
| P4 | A | XTFL_337 | [XTFL_164] | Nhóm chỉ đọc do T1 bị xóa khỏi nhóm (N3): xem trước F5.docx, nhóm giữ chỉ đọc |
| P4 | A | XTFL_338 | [XTFL_165] | Nhóm chỉ đọc do nhóm đã giải tán (N4): xem trước F5.docx, nhóm giữ chỉ đọc |
| P4 | A | XTFL_339 | [XTFL_166] | A2 bị thu quyền xem CV-B khi thẻ F5.docx vẫn trên màn hình rồi click: không hiển thị nội dung file |
| P4 | A | XTFL_340 | [XTFL_167] | A2 bị gỡ phân công CV-B khi thẻ F1_MAT_QUYEN.pdf vẫn trên màn hình rồi click: không hiển thị nội dung file |
| P5 | A | XTFL_401 | [XTFL_168] | Click tên file F1.pdf mở Trình xem PDF ở trang 1, mức 1, đủ thanh công cụ, không tab mới/không tải/không toast |
| P5 | A | XTFL_402 | [XTFL_169] | Trong lúc PDF đang tải, vùng nội dung chỉ có icon đang tải ở giữa, thanh công cụ PDF chưa hiện |
| P5 | A | XTFL_403 | [XTFL_170] | PDF nhiều trang: trang xếp dọc căn giữa trên nền tối, nhãn "Trang" + "/ 20", thanh công cụ luôn hiện khi cuộn |
| P5 | A | XTFL_404 | [XTFL_171] | Tooltip ba icon thanh công cụ PDF đúng chữ và cả ba enable ở mức 1 |
| P5 | A | XTFL_405 | [XTFL_172] | Cuộn chuột không giữ Ctrl tới trang 4: ô số trang cập nhật theo trang, mức zoom giữ mức 1 |
| P5 | A | XTFL_406 | [XTFL_173] | Nhập 12 vào ô số trang rồi Enter: chuyển tới trang 12, giữ mức 1 |
| P5 | A | XTFL_407 | [XTFL_174] | Ở mức 2: cuộn chuột và nhập số trang hợp lệ đều giữ mức 2 |
| P5 | A | XTFL_408 | [XTFL_175] | Biên hợp lệ của ô số trang: nhập 20 (tổng số trang) và nhập 1 đều chuyển trang |
| P5 | A | XTFL_409 | [XTFL_176] | Nhập 0 rồi Enter: không chuyển trang, ô số trang trở về 4 |
| P5 | A | XTFL_410 | [XTFL_177] | Nhập số lớn hơn tổng số trang (25 và biên 21) rồi Enter: không chuyển trang |
| P5 | A | XTFL_411 | [XTFL_178] | Nhập chuỗi có ký tự không phải số ("abc", "12abc", "1e1") rồi Enter: không chuyển trang |
| P5 | A | XTFL_412 | [XTFL_179] | Xóa trống ô số trang rồi Enter: không chuyển trang, ô trở về 4 |
| P5 | A | XTFL_413 | [XTFL_180] | Nhập 12 rồi rời ô số trang (click ra ngoài / nhấn Tab) mà không Enter: không chuyển trang |
| P5 | A | XTFL_414 | [XTFL_181] | Số trang dạng thập phân, số âm, có khoảng trắng bị coi là không hợp lệ |
| P5 | A | XTFL_415 | [XTFL_182] | Số trang có số 0 đứng đầu ("012") được hiểu là trang 12 |
| P5 | A | XTFL_416 | [XTFL_183] | Chuỗi số rất dài (20 chữ số) rồi Enter: không chuyển trang, Trình xem không lỗi |
| P5 | A | XTFL_417 | [XTFL_184] | PDF chỉ 1 trang: hiển thị "Trang 1 / 1", nhập 1 giữ trang, nhập 2 bị từ chối |
| P5 | A | XTFL_418 | [XTFL_185] | PDF 300 trang: kéo thanh cuộn dọc tới trang 250, trang chưa tải hiện khung trống rồi hiện nội dung, không lỗi |
| P5 | A | XTFL_419 | [XTFL_186] | PDF 300 trang: nhập 300 (trang cuối) rồi Enter chuyển tới trang cuối, không lỗi |
| P5 | A | XTFL_420 | [XTFL_187] | Mức 1 với PDF trang 1 dọc: trang 1 trọn trong vùng nội dung, lớn nhất, giữ tỷ lệ |
| P5 | A | XTFL_421 | [XTFL_188] | Mức 1 với PDF trang 1 ngang: trang 1 trọn trong vùng nội dung, lớn nhất, giữ tỷ lệ |
| P5 | A | XTFL_422 | [XTFL_189] | Mức 1 với PDF có trang 2 lớn hơn trang 1: trang 1 trọn; trang 2 "cùng tỷ lệ" chờ chốt |
| P5 | A | XTFL_423 | [XTFL_190] | PDF có trang 2 khổ A3 ngang: có thanh cuộn ngang ở mức 1 hay không phụ thuộc cách hiểu "cùng tỷ lệ" |
| P5 | A | XTFL_424 | [XTFL_191] | Mức 1 ở trang 6, click Phóng to: sang mức 1,25, hai icon enable, giữ trang 6 |
| P5 | A | XTFL_425 | [XTFL_192] | Mức 3 ở trang 6, click Phóng to: sang mức 4, icon Phóng to disable, giữ trang 6 |
| P5 | A | XTFL_426 | [XTFL_193] | Mức 0,75 ở trang 6, click Thu nhỏ: sang mức 0,5, icon Thu nhỏ disable, giữ trang 6 |
| P5 | A | XTFL_427 | [XTFL_194] | Mức 2 ở trang 6, click Kính lúp: về mức 1, giữ trang 6 |
| P5 | A | XTFL_428 | [XTFL_195] | Click icon lần lượt đi đủ 8 mức theo đúng thứ tự, không hiển thị phần trăm zoom |
| P5 | A | XTFL_429 | [XTFL_196] | Kính lúp từ mức 0,5 ở trang 15: về mức 1, Thu nhỏ enable lại; click Kính lúp ở mức 1 vẫn giữ trang |
| P5 | A | XTFL_430 | [XTFL_197] | Click icon đang disable tại mức 4 / mức 0,5: mức zoom và vị trí đang xem giữ nguyên |
| P5 | A | XTFL_431 | [XTFL_198] | Ctrl + cuộn lên một nấc trên F1.pdf mức 1: chỉ nội dung sang 1,25; zoom trình duyệt, giao diện, hội thoại sau giữ nguyên |
| P5 | A | XTFL_432 | [XTFL_199] | Ctrl + cuộn: mỗi nấc chuyển đúng một mức, đi lên tới 4 và xuống tới 0,5, giữ trang 6 |
| P5 | A | XTFL_433 | [XTFL_200] | Ở mức 4: Ctrl + cuộn lên không đổi mức; click Thu nhỏ về mức 3, Phóng to enable lại |
| P5 | A | XTFL_434 | [XTFL_201] | Ở mức 0,5: Ctrl + cuộn xuống không đổi mức; click Phóng to lên 0,75, Thu nhỏ enable lại |
| P5 | A | XTFL_435 | [XTFL_202] | Double click trên trang PDF không đổi mức zoom (khác ảnh dạng file) |
| P5 | A | XTFL_436 | [XTFL_203] | Ở mức 3, trang rộng hơn vùng nội dung: giữ Shift + cuộn chuột để cuộn ngang, mức giữ 3 |
| P5 | A | XTFL_437 | [XTFL_204] | Ở mức 3: kéo thanh cuộn ngang và thanh cuộn dọc để xem phần bị khuất, mức giữ 3 |
| P5 | A | XTFL_438 | [XTFL_205] | Ở mức 3: giữ chuột trái trên trang kéo sang trái không làm vùng trang di chuyển |
| P5 | A | XTFL_439 | [XTFL_206] | Bôi đen một câu trên PDF có chữ rồi Ctrl + C: chữ được bôi đen và copy được |
| P5 | A | XTFL_440 | [XTFL_207] | PDF ảnh scan: kéo chuột trên trang không bôi đen được chữ nào |
| P5 | A | XTFL_441 | [XTFL_208] | Click link L trong PDF ở trang 2, mức 1,5: mở tab mới, Trình xem giữ trang 2 và mức 1,5 |
| P5 | A | XTFL_442 | [XTFL_209] | Ô nhập liệu có sẵn trong PDF chỉ hiển thị như nội dung trang, không nhập được |
| P5 | A | XTFL_443 | [XTFL_210] | Chuột phải trên trang PDF hiển thị menu mặc định của trình duyệt, Trình xem giữ trạng thái |
| P5 | A | XTFL_444 | [XTFL_211] | Cuộn quá cuối trang 20 và quá đầu trang 1 không làm hội thoại phía sau cuộn theo |
| P5 | A | XTFL_445 | [XTFL_212] | Cuộn chuột khi con trỏ trên thanh công cụ PDF / thanh thông tin file không làm hội thoại phía sau cuộn |
| P6 | A | XTFL_501 | [XTFL_213] | Mở ảnh dạng file F7.png: Trình xem mở tại hội thoại, ảnh mức 1 trọn vùng, thanh công cụ ảnh đủ 3 icon |
| P6 | A | XTFL_502 | [XTFL_214] | Ảnh dạng file đang tải: icon đang tải ở giữa, thanh công cụ ảnh chỉ hiện sau khi ảnh hiển thị |
| P6 | A | XTFL_503 | [XTFL_215] | Ảnh nhỏ hơn vùng nội dung (F24.png 320×200) hiển thị đúng kích thước gốc, không phóng cho vừa |
| P6 | A | XTFL_504 | [XTFL_216] | Ảnh dọc rất dài (FX30.png 800×6000) ở mức 1: vừa theo chiều cao, giữ tỷ lệ, căn giữa |
| P6 | A | XTFL_505 | [XTFL_217] | Ảnh pixel rất lớn (FX29.png 12000×8000) vẫn hiển thị trọn vừa vùng nội dung ở mức 1 |
| P6 | A | XTFL_506 | [XTFL_218] | Ảnh JPEG có EXIF xoay 90° (FX28.jpg) hiển thị theo chiều trình duyệt hiển thị, vừa vùng ở mức 1 |
| P6 | A | XTFL_507 | [XTFL_219] | Thanh công cụ ảnh: vị trí nổi giữa cạnh dưới và tooltip nguyên văn của 3 icon |
| P6 | A | XTFL_508 | [XTFL_220] | Chuột phải trên ảnh dạng file hiển thị menu mặc định của trình duyệt, hệ thống không chặn |
| P6 | A | XTFL_509 | — (bỏ do trùng → [XTFL_106]) | Click vùng nền tối ngoài ảnh dạng file không đóng Trình xem (khác trình xem ảnh thường) |
| P6 | A | XTFL_510 | [XTFL_221] | Double click tại chi tiết X ở mức 1 → mức 1,5, X giữ tại vị trí con trỏ |
| P6 | A | XTFL_511 | [XTFL_222] | Double click tại chi tiết Y khi ảnh ở mức 2 → về mức 1, Y giữ tại vị trí con trỏ |
| P6 | A | XTFL_512 | [XTFL_223] | Double click ở hai biên 0,5 và 4 đều đưa ảnh về mức 1 tại con trỏ, icon bị disable enable trở lại |
| P6 | A | XTFL_513 | [XTFL_224] | Cuộn chuột lên một nấc (không giữ Ctrl) tại chi tiết X → mức 1,25 tại con trỏ, hội thoại phía sau không cuộn |
| P6 | A | XTFL_514 | [XTFL_225] | Cuộn chuột trên vùng nền ngoài ảnh không đổi mức zoom, hội thoại phía sau không cuộn |
| P6 | A | XTFL_515 | [XTFL_226] | Giữ Ctrl và cuộn lên một nấc trên ảnh → mức 1,25 tại con trỏ; zoom trang trình duyệt và giao diện Zalo Chat giữ nguyên |
| P6 | A | XTFL_516 | [XTFL_227] | Giữ Ctrl và cuộn từng nấc xuống rồi lên trên ảnh: mỗi nấc chuyển đúng một mức tại vị trí con trỏ |
| P6 | A | XTFL_517 | [XTFL_228] | Giữ Ctrl và cuộn khi con trỏ trên nền ngoài ảnh (trong vùng nội dung): mức ảnh và zoom trình duyệt đều giữ nguyên |
| P6 | A | XTFL_518 | [XTFL_229] | Icon Phóng to / Thu nhỏ đổi một mức lấy tâm vùng nội dung làm điểm zoom (kể cả khi ảnh đã kéo lệch) |
| P6 | A | XTFL_519 | [XTFL_230] | Đi trọn 8 mức bằng icon: kích thước đúng n × mức 1, icon disable ở 0,5 / 4, không hiển thị phần trăm |
| P6 | A | XTFL_520 | [XTFL_231] | Cuộn chuột nhanh liên tục nhiều nấc: mỗi nấc một mức, dừng đúng ở 4 khi lên và 0,5 khi xuống |
| P6 | A | XTFL_521 | [XTFL_232] | Icon Kính lúp đưa ảnh về mức 1 căn giữa, từ mức 3 đã kéo lệch và từ mức 0,5 đã zoom lệch tâm |
| P6 | A | XTFL_522 | [XTFL_233] | Ảnh nhỏ F24.png phóng to vượt kích thước gốc: mức n bằng n lần kích thước mức 1 |
| P6 | A | XTFL_523 | [XTFL_234] | Về mức 1 bằng cuộn chuột tại điểm lệch tâm: vị trí ảnh (căn giữa hay giữ điểm dưới con trỏ) |
| P6 | A | XTFL_524 | [XTFL_235] | Tại mức 4: cuộn lên, Ctrl + cuộn lên, bấm Phóng to không đổi mức và vị trí; Thu nhỏ về 3 làm Phóng to enable lại |
| P6 | A | XTFL_525 | [XTFL_236] | Cuộn xuống tới 0,5 tại con trỏ; tại 0,5 cuộn xuống, Ctrl + cuộn xuống, bấm Thu nhỏ không đổi; cuộn lên về 0,75 |
| P6 | A | XTFL_526 | [XTFL_237] | Kéo ảnh ở mức 3 sang trái rồi thả: ảnh theo thao tác kéo, giữ vị trí vừa kéo và mức 3, Trình xem không đóng |
| P6 | A | XTFL_527 | [XTFL_238] | Kéo ảnh rồi thả chuột khi con trỏ đã ra khỏi ảnh, nằm trên thanh thông tin file: Trình xem không đóng, ảnh giữ vị trí |
| P6 | A | XTFL_528 | [XTFL_239] | Ảnh dài FX30.png ở mức 4 chỉ vượt vùng theo chiều dọc: kéo lên xem phần dưới bị khuất, thả giữ vị trí |
| P6 | A | XTFL_529 | [XTFL_240] | Thu nhỏ cửa sổ khi PDF ở mức 2: giữ mức 2, kích thước tính lại theo vùng nội dung mới |
| P6 | A | XTFL_530 | [XTFL_241] | Thu nhỏ cửa sổ khi ảnh ở mức 1: giữ mức 1, ảnh hiển thị trọn trong vùng nội dung mới, giữ tỷ lệ |
| P6 | A | XTFL_531 | [XTFL_242] | Đổi kích thước cửa sổ khi ảnh ở mức 2 rồi phóng to cửa sổ ở mức 1: mức giữ nguyên, mức 1 tính lại theo vùng mới |
| P6 | A | XTFL_532 | [XTFL_243] | PDF hỏng F28.pdf: mở Trình xem, hiển thị trạng thái lỗi đủ icon / tiêu đề / mô tả nguyên văn, ẩn thanh công cụ, không toast |
| P6 | A | XTFL_533 | [XTFL_244] | Tệp .docx đổi đuôi thành F29.pdf: Trình xem hiển thị trạng thái lỗi mục 5.6, không toast |
| P6 | A | XTFL_534 | [XTFL_245] | PDF có mật khẩu F30.pdf: không yêu cầu nhập mật khẩu, hiển thị trạng thái lỗi mục 5.6 |
| P6 | A | XTFL_535 | [XTFL_246] | Ảnh PNG dung lượng 0 byte F31.png: Trình xem hiển thị trạng thái lỗi, thanh công cụ ảnh không hiển thị |
| P6 | A | XTFL_536 | [XTFL_247] | Ảnh dạng file hỏng / đổi đuôi (FX24.jpg là PDF đổi đuôi, FX25.png hỏng): trạng thái lỗi mục 5.6 |
| P6 | A | XTFL_537 | [XTFL_248] | Trạng thái lỗi: icon Tải xuống vẫn dùng được, tải file gốc kèm TOAST-01, Trình xem giữ nguyên trạng thái lỗi |
| P6 | A | XTFL_538 | [XTFL_249] | Trạng thái lỗi ảnh: cuộn không cuộn nền, Ctrl + cuộn không zoom trình duyệt, click vùng trống không đóng, Esc và icon Đóng đóng được |
| P6 | A | XTFL_539 | [XTFL_250] | Mất kết nối khi PDF F13.pdf chưa tải xong các trang: hiển thị trạng thái lỗi mục 5.6, Trình xem không tự đóng |
| P6 | A | XTFL_540 | [XTFL_251] | Mất kết nối khi ảnh dạng file còn đang tải trong Trình xem: hiển thị trạng thái lỗi, Trình xem không tự đóng |
| P6 | A | XTFL_541 | [XTFL_252] | Mất kết nối khi nội dung đã hiển thị xong (ảnh F7.png, PDF F1.pdf đã cuộn hết): Trình xem không tự đóng, nội dung giữ hay báo lỗi |
| P7 | A | XTFL_601 | [XTFL_253] | Tin file đã thu hồi: tải bằng icon Tải xuống, mở rồi đóng Trình xem, thẻ vẫn giữ trạng thái thu hồi và tin trên Zalo vẫn là đã thu hồi |
| P7 | A | XTFL_602 | [XTFL_254] | Tin ảnh gửi qua mục ảnh vẫn mở trình xem ảnh hiện tại, không có tooltip xem trước; ảnh dạng file cùng hội thoại mới mở Trình xem file |
| P7 | A | XTFL_603 | [XTFL_255] | Click vùng tối đóng trình xem ảnh thường, còn click vùng trống không đóng Trình xem file của ảnh dạng file (Đ-03) |
| P7 | A | XTFL_604 | [XTFL_256] | Esc khi trình xem ảnh thường đang mở chỉ đóng lightbox, giữ đoạn chat; Esc với Trình xem file ảnh dạng file cũng chỉ đóng Trình xem |
| P7 | A | XTFL_605 | — (bỏ do trùng → [XTFL_045]–[XTFL_049]) | Hover file tại Panel Tài liệu, popup tin ghim, phần trích dẫn, kết quả tìm kiếm và dòng danh sách hội thoại không hiện tooltip "Nhấn để xem trước" |
| P7 | A | XTFL_606 | [XTFL_257] | Mở, xem, đóng Trình xem nhiều lần với tin file gửi đi không đổi avatar người đã xem và popup "Xem chi tiết", không phát sinh tin trên Zalo |
| P7 | A | XTFL_607 | [XTFL_258] | Tin file trong vùng xem trước của popup "Thông tin tin nhắn" (DXTG) không có tooltip và không mở Trình xem file |
| P7 | A | XTFL_608 | [XTFL_259] | Đóng Trình xem rồi gửi bản nháp đang trả lời: tin đi đúng là tin trả lời với nội dung đã soạn |
| P7 | A | XTFL_609 | [XTFL_260] | Esc khi không có lớp xem nào mở cho kết quả như trước, kể cả ngay sau khi Esc vừa đóng Trình xem PDF hoặc sau khi đóng Trình xem Word |
| P7 | A | XTFL_610 | [XTFL_261] | Gửi file qua popup Gửi tập tin vẫn ra thẻ file như hiện tại; sau khi gửi xong, file Word có tooltip xem trước, file PowerPoint không |
| P7 | A | XTFL_611 | [XTFL_262] | Firefox: hover có tooltip và click mở Trình xem cho Word, Excel, PDF, ảnh dạng file, không mở tab mới, không tải file |
| P7 | A | XTFL_612 | [XTFL_263] | Firefox: ô số trang, Phóng to/Kính lúp của PDF và Esc theo loại file |
| P7 | A | XTFL_613 | [XTFL_264] | Firefox: giữ Ctrl và cuộn chuột trong vùng nội dung chỉ đổi mức zoom nội dung, không đổi zoom trang Firefox |
| P1 | B | XTFL_050 | [XTFL_278] | Đo độ trễ xuất hiện, vị trí và lúc ẩn của tooltip "Nhấn để xem trước" |
| P1 | B | XTFL_051 | [XTFL_279] | Đo kiểu con trỏ khi hover thẻ không đủ điều kiện và thẻ Đang gửi |
| P1 | B | XTFL_052 | [XTFL_280] | Đo kết quả Ctrl + click, click chuột giữa và chuột phải trên vùng thẻ file đủ điều kiện |
| P2 | B | XTFL_131 | [XTFL_281] | Đo độ lệch thực tế giữa cú click và lúc TOAST-02 xuất hiện khi lấy file quá 15 giây, lặp 5 lần |
| P2 | B | XTFL_132 | [XTFL_282] | Nhấn Esc khi thẻ đang lấy file (Trình xem chưa mở): ghi nhận Esc có thoát đoạn chat không và Trình xem có mở sau đó không |
| P2 | B | XTFL_133 | [XTFL_283] | Tải lại trang khi thẻ đang lấy file chậm: ghi nhận sau khi tải lại có Trình xem, TOAST-02 hay lượt tự tải nào xuất hiện không |
| P2 | B | XTFL_134 | [XTFL_284] | Mạng mất rồi có lại trước mốc 15 giây trong lúc đang lấy file: ghi nhận báo lỗi ngay, chờ tiếp hay tự thử lại |
| P3 | B | XTFL_249 | [XTFL_285] | Ghi nhận vùng màn hình bị Trình xem che khi mở (danh sách hội thoại, panel Thông tin, header) |
| P3 | B | XTFL_250 | [XTFL_286] | Ghi nhận focus bàn phím khi mở / đóng Trình xem và thứ tự Tab trong thanh thông tin |
| P3 | B | XTFL_251 | [XTFL_287] | Ghi nhận hiển thị Thông tin gửi khi tên gợi nhớ người gửi rất dài |
| P3 | B | XTFL_252 | [XTFL_288] | Ghi nhận số lần tải khi click icon Tải xuống tại Trình xem 3 lần liên tiếp |
| P3 | B | XTFL_253 | [XTFL_289] | Ghi nhận request mạng khi mở, xem, đóng Trình xem so với vế "không gửi yêu cầu lên Zalo" |
| P3 | B | XTFL_254 | [XTFL_290] | Ghi nhận Back rồi Forward của trình duyệt sau khi Trình xem đóng theo trang |
| P4 | B | XTFL_341 | [XTFL_291] | Sửa một ký tự trong phần định danh của link tạm rồi gọi: không lấy được file nào; định danh không đoán được |
| P4 | B | XTFL_342 | [XTFL_292] | Link tạm không lộ trên thanh địa chỉ và lịch sử trình duyệt của user |
| P4 | B | XTFL_343 | [XTFL_293] | U0 dán địa chỉ hội thoại CV-B lấy từ phiên của A: không xem được thẻ file và Trình xem |
| P4 | B | XTFL_344 | [XTFL_294] | Tên file chứa ký tự đặc biệt của HTML hiển thị nguyên văn tại thẻ, thanh thông tin và tooltip |
| P4 | B | XTFL_345 | [XTFL_295] | Tệp HTML đổi đuôi thành FX26.png: Trình xem hiển thị trạng thái lỗi, nội dung tệp không được diễn giải |
| P4 | B | XTFL_346 | — (bỏ do trùng → [XTFL_302]) | PDF có hành động tự chạy khi mở FX27.pdf: Trình xem chỉ hiển thị trang, không phát sinh tab, hộp thoại hay request lạ |
| P4 | B | XTFL_347 | [XTFL_296] | Phím tắt in, lưu, sao chép khi focus trong bộ xem Word, Excel |
| P4 | B | XTFL_348 | [XTFL_297] | Máy user không truy cập được bộ xem Microsoft (mạng chặn): Trình xem Word hiển thị ra sao |
| P5 | B | XTFL_446 | [XTFL_298] | Ctrl + cuộn khi con trỏ trên thanh công cụ PDF / thanh thông tin: ghi nhận mức zoom nội dung và zoom trình duyệt |
| P5 | B | XTFL_447 | [XTFL_299] | Thu phóng không bằng chuột (Ctrl + "+"/"−"/"0", pinch trên touchpad) khi Trình xem PDF mở: ghi nhận đổi zoom nội dung hay zoom trình duyệt |
| P5 | B | XTFL_448 | [XTFL_300] | Phím điều hướng (PageDown, PageUp, Home, End, mũi tên, Space) trong vùng trang PDF: ghi nhận có chuyển trang / cuộn không |
| P5 | B | XTFL_449 | [XTFL_301] | Ô số trang khi nhiều trang cùng hiển thị (mức 0,5) và khi dừng ở ranh giới hai trang: ghi nhận số hiển thị |
| P5 | B | XTFL_450 | [XTFL_302] | PDF có hành động tự chạy khi mở (FX27.pdf, mô tả bằng lời): ghi nhận hộp thoại, tab mới, tải xuống, chuyển hướng và request mạng so với PDF thường |
| P6 | B | XTFL_542 | [XTFL_303] | Cuộn / Ctrl + cuộn khi con trỏ trên thanh thông tin file và thanh công cụ ảnh (ngoài vùng nội dung) |
| P6 | B | XTFL_543 | [XTFL_304] | Kéo ảnh khi ảnh không vượt vùng nội dung (F7.png mức 1, F24.png mức 1,25) |
| P6 | B | XTFL_544 | [XTFL_305] | Kéo ảnh mức 4 tới giới hạn: ảnh dừng ở mép vùng nội dung hay kéo được ra để lộ nền |
| P6 | B | XTFL_545 | [XTFL_306] | Double click trên vùng nền ngoài ảnh (mức 1 và mức 0,5) |
| P6 | B | XTFL_546 | [XTFL_307] | Hiệu năng mở và thao tác ảnh pixel rất lớn FX29.png (12000×8000) |
| P6 | B | XTFL_547 | [XTFL_308] | Nối mạng lại sau khi PDF đã báo lỗi do mất kết nối: trạng thái lỗi giữ hay tự tải tiếp |
| P6 | B | XTFL_548 | [XTFL_309] | Đổi kích thước cửa sổ khi ảnh đã kéo lệch ở mức 3 và khi PDF đang ở trang 6: vị trí ảnh, trang đang xem sau khi đổi |
| P7 | B | XTFL_614 | [XTFL_310] | Bàn phím: thẻ file đủ điều kiện có nhận focus, tooltip khi focus và Enter/Space có mở Trình xem không |
| P7 | B | XTFL_615 | [XTFL_311] | Tab trong Trình xem PDF: thứ tự focus, focus có lọt ra hội thoại phía sau không, Enter trên icon |
| P7 | B | XTFL_616 | [XTFL_312] | Screen reader đọc tên và trạng thái các icon, ô số trang và thanh thông tin của Trình xem PDF/ảnh |
| P7 | B | XTFL_617 | [XTFL_313] | Tương phản chữ và icon trên nền tối (thanh thông tin, thanh công cụ, trạng thái lỗi) và quét axe |
| P7 | B | XTFL_618 | [XTFL_314] | Zoom trình duyệt 200% trên cửa sổ 1366×768: thanh thông tin và thanh công cụ PDF còn đủ thành phần, không chồng, vẫn thao tác được |
| P7 | B | XTFL_619 | [XTFL_315] | Charter 20 phút: click nhanh xen kẽ nhiều thẻ khác loại, double/triple click, click thẻ rồi icon Tải xuống ngay khi đang lấy file |
| P7 | B | XTFL_620 | [XTFL_316] | Charter: hai tab cùng tài khoản và phiên nhân sự khác cùng mở Trình xem trên một hội thoại |
| P7 | B | XTFL_621 | [XTFL_317] | Charter: Trình xem file khi đang có lớp khác (Panel Thông tin, menu tin, popup Gửi tập tin) và phím tắt trình duyệt Ctrl+F, Ctrl+P, Ctrl+S, F11 |
| P7 | B | XTFL_622 | — (bỏ do trùng → [XTFL_302]) | PDF có hành động tự chạy khi mở (FX27): Trình xem không bật hộp thoại, tab mới hay điều hướng; request mạng chờ chốt tập domain |
| P7 | B | XTFL_623 | [XTFL_318] | Charter: đổi kích thước cửa sổ liên tục, phóng to/khôi phục cửa sổ khi ảnh đã kéo lệch và khi PDF ở mức 4 |
| P7 | B | XTFL_624 | [XTFL_319] | Charter mạng chậm (Slow 4G): đóng, mở lại, chuyển hội thoại, tải xuống ngay trong lúc file đang lấy hoặc đang hiển thị dần |
| P7 | B | XTFL_625 | [XTFL_320] | Thời gian mở Trình xem và hiển thị nội dung cho 4 loại file ở mốc dung lượng tối đa được xem trước |
| P7 | B | XTFL_626 | [XTFL_321] | PDF 300 trang: thời gian hiện trang 1, nhảy tới trang 250, cuộn hết file và bộ nhớ tab trước/sau |
| P7 | B | XTFL_627 | [XTFL_322] | Mở/đóng lặp 20 lần cùng file: thời gian, số request lấy file và bộ nhớ có tăng dần không |

## Q tạm → Q chính thức

Số Q lớn nhất trong intake §8 là Q-19; Q-20 đã có ở TP §5.3 (planner) → Q mới bắt đầu từ Q-21. Không có Q tạm nào trùng nghĩa giữa các part (đã đối chiếu: Q-P5-02 bàn phím trong PDF ≠ Q-P7-02 bàn phím trên thẻ / focus trap; Q-P2-04(c) mạng chập chờn khi **đang lấy** ≠ Q-P6-01 mất mạng khi **đã hiển thị xong**; Q-P3-01 BR-39 ≠ Q-20 BR-27) → 19 Q tạm thành 19 Q chính thức.

| Q tạm | Q chính thức | Nội dung rút gọn |
| --- | --- | --- |
| Q-P1-01 | Q-21 | BR-01 (`ZXT:196`) nêu "kết quả tìm kiếm giữ nguyên hành vi hiện tại" nhưng AC-42 không có nhánh này: "kết quả tìm kiếm" là ô tìm trong hội thoại (G003:397) hay … |
| Q-P2-01 | Q-22 | BR-13 chỉ nêu click vùng thẻ file khác **đủ điều kiện** khi đang lấy file. Nếu đang lấy file mà user (a) click **icon Tải xuống** của chính thẻ đó / thẻ khác, (… |
| Q-P2-02 | Q-23 | BR-14: đang lấy file rồi chuyển hội thoại; nếu sau đó lượt lấy **thất bại / quá 15 giây** thì có TOAST-02 + tự tải (khi user đang ở hội thoại khác) không; quay … |
| Q-P2-03 | Q-24 | BR-11 "chờ tối đa 15 giây": sai số cho phép quanh mốc; mốc tính từ lúc nhả chuột? (`ZXT:206`) |
| Q-P2-04 | Q-25 | Sự kiện trong lúc đang lấy file (Trình xem chưa mở) chưa đặc tả: (a) Esc (có thoát đoạn chat / có coi như chuyển hội thoại theo BR-14); (b) tải lại trang / Back… |
| Q-P3-01 | Q-26 | BR-39 / AC-47 "không gửi yêu cầu lên Zalo" (`ZXT:234`, `ZXT:301`): (a) request lấy file từ máy chủ / CDN Zalo khi mở Trình xem có tính là "yêu cầu lên Zalo" khô… |
| Q-P3-02 | Q-27 | UI52-4 (`ZXT:97`): tên người gửi dài tại "Thông tin gửi" xử lý thế nào (truncate, tooltip, ưu tiên giữ thời gian / dung lượng)? Tài liệu chỉ có quy tắc truncate… |
| Q-P3-03 | Q-28 | BR-12 (`ZXT:207`) chỉ nói click liên tục "trên thẻ file". Click icon Tải xuống **tại Trình xem** nhiều lần liên tiếp có phát sinh nhiều lần tải / nhiều toast kh… |
| Q-P4-01 | Q-29 | BR-26 "link không chứa tên file" (`ZXT:221`): link có được chứa riêng đuôi tệp (".docx", ".xlsx") để bộ xem Microsoft nhận loại tệp không, hay đuôi cũng tính là… |
| Q-P4-02 | Q-30 | Máy user / mạng công ty không truy cập được bộ xem Microsoft (hoặc Microsoft sự cố): Trình xem Word / Excel hiển thị gì — mở Trình xem với vùng lỗi / trống, hay… |
| Q-P4-03 | Q-31 | Nhóm chỉ đọc do T1 bị xóa khỏi nhóm / nhóm giải tán (BR-05, `ZXT:200`): Zalo còn cho Gopany lấy file của tin cũ trong nhóm không? Nếu không, case rơi vào BR-10 … |
| Q-P5-01 | Q-32 | "Số trang đang xem" trên ô số trang (UI54-3, `ZXT:117`) khi nhiều trang cùng hiển thị (mức 0,5 / 0,75) hoặc dừng ở ranh giới hai trang: lấy trang trên cùng, tra… |
| Q-P5-02 | Q-33 | Thao tác không bằng chuột khi Trình xem PDF mở: Ctrl + "+" / "−" / "0", pinch touchpad đổi zoom nội dung (8 mức) hay zoom trình duyệt? PageUp / PageDown / Home … |
| Q-P5-03 | Q-34 | Thanh công cụ PDF "nổi ở giữa cạnh dưới vùng nội dung" (`ZXT:111`): ở mức 1, thanh công cụ có được che đáy trang 1 không; vùng nội dung để tính mức 1 (BR-28 "tr… |
| Q-P5-04 | Q-35 | Link **nội bộ** trong PDF (mục lục / link tới trang khác cùng file): click mở tab mới (theo chữ UI54-1 "mở link tại tab mới", `ZXT:115`) hay chuyển tới trang đí… |
| Q-P6-01 | Q-36 | Mất kết nối khi nội dung **đã hiển thị xong**: BR-35 (`ZXT:230`) nói "mất kết nối / bộ xem không tải tiếp được nội dung" thì PDF / ảnh hiển thị trạng thái lỗi 5… |
| Q-P6-02 | Q-37 | **Mâu thuẫn nội tại tài liệu — AC-33[2] / T63-3 / T63-4 với BR-29.** AC-33[2] (`ZXT:287`): double click tại chi tiết Y khi ảnh ở mức 2 → "ảnh chuyển về mức 1, c… |
| Q-P7-01 | Q-38 | Popup "Thông tin tin nhắn" của NR-DA-XEM-TIN-GUI có vùng xem trước hiển thị tin file như trong hội thoại. BR-01 nói xem trước "chỉ áp dụng cho thẻ file trong kh… |
| Q-P7-02 | Q-39 | Thẻ file đủ điều kiện có hỗ trợ bàn phím không: nhận focus, tooltip "Nhấn để xem trước" khi focus, Enter / Space mở Trình xem? Trình xem có giữ focus bên trong … |

## Sửa nội dung khi gộp (ngoài đổi ID / mã Q)

- [XTFL_106]: gộp nhánh mức 0,5 của P6 509 (Purpose, Trace + UI55-1, Steps bước 5, Expected bước 5, Note, Evidence).
- [XTFL_302]: gộp bước 3 (của P7 622) và bước 7 (của P4 346); Expected bước 7 `Chờ Q-20`, Note thêm "❓ Cần chốt: Q-20", "KHÔNG tính phủ"; bỏ chữ "GA-14" khỏi Expected — thay bằng "giả định planner đề xuất cho Q-20 chưa được duyệt — không assert".
- [XTFL_160]: Note "GA-14 chưa được Hồng duyệt → …" đổi thành "Giả định planner đề xuất cho Q-20 chưa được Hồng duyệt — không assert …" (case không dựa GA-14; Trace giữ BR-27).
- [XTFL_113] (P6 523): Note ghi rõ Q-37 là mâu thuẫn AC-33[2] / T63-3 / T63-4 với BR-29.
- [XTFL_249], [XTFL_259]: Note thêm ghi chú chồng một phần (giữ cả hai). [XTFL_259]: nhãn vị trí cuộn "P1" đổi thành "VT1" (tránh nhầm với tên part).
- Tham chiếu "P1…P7 / part P2 / ở P7" trong Note đổi sang ID mới: [XTFL_005], [XTFL_064], [XTFL_106], [XTFL_132], [XTFL_148], [XTFL_166], [XTFL_295], [XTFL_169], [XTFL_214], [XTFL_253], [XTFL_254], [XTFL_259], [XTFL_311], [XTFL_320]. Group row P6 "vế Word/Excel ở P4" → "[XTFL_148], [XTFL_149]".
- Mọi `[XTFL_nnn]` trong Steps / Expected / Note và mọi `Q-P<n>-nn` trong case đã đổi sang ID / mã Q mới (kiểm bằng script: không còn chuỗi `Q-P`, mọi ID tham chiếu ≤ 309).

## Case thêm sau quyết định Hồng 18/12

Brief `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` §8 "Quyết định của Hồng sau đợt 2": chỉ viết case mới cho seed mới (Z11 FX33–FX41), nối cuối từng nhóm; không gộp / sắp lại case cũ. Seed: `TP-NR-XEM-TRUOC-FILE` §3.3.2 (bổ sung 18/12). Tổng sau sửa: **315 case** (A 269 · B 46), Chờ 22 (A 20 · B 2).

### Case mới

| ID | Nhóm | Mục | Seed | Purpose (rút gọn) | Trace BR | Chờ |
| --- | --- | --- | --- | --- | --- | --- |
| [XTFL_265] | A | A.8 | FX36.gif, FX37.heic | Ảnh .gif / .heic dạng file ngoài phạm vi: không tooltip, click tải + TOAST-01 | BR-06 · T62-1 · OOS-NEG | — |
| [XTFL_266] | A | A.8 | FX38.txt, FX39.rar | .txt / .rar ngoài phạm vi: không tooltip, click tải + TOAST-01 | BR-06 · T62-1 · OOS-NEG | — |
| [XTFL_267] | A | A.8 | FX40.mp4, FX41.mp3 | Video / audio dạng file ngoài phạm vi: không tooltip, click tải + TOAST-01 | BR-06 · T62-1 · OOS-NEG | — |
| [XTFL_268] | A | A.8 | FX34.xlsx | PDF đổi đuôi .xlsx: đủ điều kiện, Trình xem mở, bộ xem Microsoft báo lỗi, không toast (Blocked Q-03 khi chạy) | BR-33 · BR-06 · T61-2 · GA-03 | — |
| [XTFL_269] | A | A.8 | FX33.pdf | Link nội bộ "Đi tới trang 4": tab mới hay chuyển trang | UI54-1 · AC-02[3] | Chờ Q-35 (KHÔNG tính phủ) |
| [XTFL_315] | B | B.8 | FX35.png | JPEG đổi đuôi .png: ĐO & GHI hiển thị ảnh hay trạng thái lỗi 5.6 | BR-34 (liên quan) · BR-29 (liên quan) | — |

Không bỏ đuôi nào vì trùng: rà [XTFL_001]–[XTFL_309] cũ — đuôi ngoài phạm vi chỉ có `.pptx` [XTFL_007], `.webp` [XTFL_008], `.zip` [XTFL_010]; đổi đuôi Excel và link nội bộ PDF chưa có case. Gộp hai tệp cùng lớp tương đương vào một case (ảnh / tệp thường / media) thay vì 6 case.

### Bảng đổi số nhóm B (cũ → mới, +5, giữ thứ tự)

| ID cũ (gộp 18/12) | ID mới | ID cũ (gộp 18/12) | ID mới | ID cũ (gộp 18/12) | ID mới |
| --- | --- | --- | --- | --- | --- |
| [XTFL_265] | [XTFL_270] | [XTFL_280] | [XTFL_285] | [XTFL_295] | [XTFL_300] |
| [XTFL_266] | [XTFL_271] | [XTFL_281] | [XTFL_286] | [XTFL_296] | [XTFL_301] |
| [XTFL_267] | [XTFL_272] | [XTFL_282] | [XTFL_287] | [XTFL_297] | [XTFL_302] |
| [XTFL_268] | [XTFL_273] | [XTFL_283] | [XTFL_288] | [XTFL_298] | [XTFL_303] |
| [XTFL_269] | [XTFL_274] | [XTFL_284] | [XTFL_289] | [XTFL_299] | [XTFL_304] |
| [XTFL_270] | [XTFL_275] | [XTFL_285] | [XTFL_290] | [XTFL_300] | [XTFL_305] |
| [XTFL_271] | [XTFL_276] | [XTFL_286] | [XTFL_291] | [XTFL_301] | [XTFL_306] |
| [XTFL_272] | [XTFL_277] | [XTFL_287] | [XTFL_292] | [XTFL_302] | [XTFL_307] |
| [XTFL_273] | [XTFL_278] | [XTFL_288] | [XTFL_293] | [XTFL_303] | [XTFL_308] |
| [XTFL_274] | [XTFL_279] | [XTFL_289] | [XTFL_294] | [XTFL_304] | [XTFL_309] |
| [XTFL_275] | [XTFL_280] | [XTFL_290] | [XTFL_295] | [XTFL_305] | [XTFL_310] |
| [XTFL_276] | [XTFL_281] | [XTFL_291] | [XTFL_296] | [XTFL_306] | [XTFL_311] |
| [XTFL_277] | [XTFL_282] | [XTFL_292] | [XTFL_297] | [XTFL_307] | [XTFL_312] |
| [XTFL_278] | [XTFL_283] | [XTFL_293] | [XTFL_298] | [XTFL_308] | [XTFL_313] |
| [XTFL_279] | [XTFL_284] | [XTFL_294] | [XTFL_299] | [XTFL_309] | [XTFL_314] |

Mục B.1–B.7 giữ nguyên: B.1 [XTFL_270]–[XTFL_272] · B.2 [XTFL_273]–[XTFL_276] · B.3 [XTFL_277]–[XTFL_282] · B.4 [XTFL_283]–[XTFL_289] · B.5 [XTFL_290]–[XTFL_294] · B.6 [XTFL_295]–[XTFL_301] · B.7 [XTFL_302]–[XTFL_314]; B.8 (mới) [XTFL_315].

**Còn trỏ số B cũ (writer không sửa theo phạm vi giao):** `TP-NR-XEM-TRUOC-FILE.md`, `INTAKE-NR-XEM-TRUOC-FILE.md`, `REVIEW-NR-XEM-TRUOC-FILE.md`, `wiki/QA_COVERAGE_MATRIX.md`, memory `project_outline-1712-sources.md` — tra bảng trên khi đọc; dòng Lịch sử cũ trong file case cũng giữ số cũ.

## 21/12 v1.0.1: nhóm B +8

Run /qa-orchestrator OUTLINE-2112, delta Z11 v1.0.1 (`tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung xem trước file trong hội thoại v1.0.1.md`, trích `ZXT1:`): BR-32 sửa (thu phóng trang trình duyệt), AC-49 mới. Hồng chốt 21/12: case A mới nối sau `[XTFL_269]`, nhóm B dịch +8, case B mới nối cuối nhóm B; không gộp / sắp lại case cũ. Kế hoạch: `TP-NR-XEM-TRUOC-FILE` mục "Cập nhật v1.0.1" V4–V6. Tổng sau cập nhật: **328 case** (A 277 · B 51), Chờ 27 (A 25 · B 2).

### Case mới (13)

| ID | Nhóm | Mục | Dữ liệu | Purpose (rút gọn) | Trace BR | Chờ |
| --- | --- | --- | --- | --- | --- | --- |
| [XTFL_270] | A | A.9 | F1.pdf | PDF: thu phóng trang 100 → 150 → 100 → 80%, [1]–[4] | BR-32 (mới) · AC-49[1]–[4] · GA-17 · GA-18 | Chờ Q-41 vế [1][3] (KHÔNG tính phủ) |
| [XTFL_271] | A | A.9 | F7.png | Ảnh lớn (mức 1 vừa vùng): cùng chuỗi | BR-32 (mới) · AC-49[1]–[4] · BR-29 · GA-17 · GA-18 | Chờ Q-41 vế [1][3] (KHÔNG tính phủ) |
| [XTFL_272] | A | A.9 | F24.png | Ảnh nhỏ (mức 1 = gốc): cùng chuỗi, khẳng định r = 1,5 / 1 / 0,8 | BR-32 (mới) · AC-49[1]–[4] · BR-29 · GA-17 · GA-18 | — |
| [XTFL_273] | A | A.9 | F5.docx | Word: cùng chuỗi, khung bộ xem Microsoft (Blocked Q-03 khi chạy) | AC-49[1]–[4] · BR-32 (mới) · GA-03 · GA-16 · GA-17 · GA-18 | Chờ Q-41(c) vế [1][3] (KHÔNG tính phủ) |
| [XTFL_274] | A | A.9 | F6.xlsx | Excel (ô B5 đã chọn): cùng chuỗi (Blocked Q-03 khi chạy) | AC-49[1]–[4] · BR-32 (mới) · GA-03 · GA-16 · GA-17 · GA-18 | Chờ Q-41(c) vế [1][3] (KHÔNG tính phủ) |
| [XTFL_275] | A | A.9 | F1.pdf (mức 2), F7.png (mức 3) | Mức zoom giữ khi đổi thu phóng trang (tỷ lệ hai mức liên tiếp + icon) | BR-32 (mới) · AC-49[4] · BR-30 · GA-17 | — |
| [XTFL_276] | A | A.9 | F1.pdf (mức 0,5), F7.png (mức 4) | Mức biên: icon disable giữ, mức giữ | BR-32 (mới) · BR-31 · AC-49[4] · GA-17 | — |
| [XTFL_277] | A | A.9 | F24.png, Firefox | Firefox smoke: phím Ctrl + "+" / "0" / "−", [1]–[4] | BR-32 (mới) · AC-49[1]–[4] · GA-17 | — |
| [XTFL_324] | B | B.9 | F1.pdf, F7.png | Đặt 150% / 80% trước khi mở: mức 1 tính theo đâu — ĐO & GHI | BR-32 (liên quan) · BR-28 · BR-29 · GA-17 | — |
| [XTFL_325] | B | B.9 | F1.pdf | Đóng / mở lại sau khi đổi thu phóng: trang đầu, mức 1, thu phóng không bị đổi — ĐO & GHI | BR-20 · BR-32 (liên quan) | — |
| [XTFL_326] | B | B.9 | F1.pdf (trang 6), F7.png (mức 3, kéo lệch) | Ô số trang / vị trí ảnh khi đổi thu phóng — ĐO & GHI | BR-32 (liên quan) · UI54-3 (liên quan) · GA-19 | — |
| [XTFL_327] | B | B.9 | F1.pdf, F7.png | Thu phóng cực biên 25% / 500% — ĐO & GHI | BR-32 (liên quan) · GA-17 | — |
| [XTFL_328] | B | B.9 | F8.pdf (đang tải), F28.pdf (lỗi 5.6) | Đổi thu phóng khi đang tải / trạng thái lỗi — ĐO & GHI | BR-32 (liên quan) · BR-34 · UI56 · GA-19 | — |

Case cũ sửa nội dung (không đổi số ngoài +8): [XTFL_240], [XTFL_241], [XTFL_242] (Trace AC-36 + GA-15; [XTFL_242] bước 4 `Chờ Q-40`), [XTFL_299] (cũ 291), [XTFL_309] (cũ 301), [XTFL_314] (cũ 306), [XTFL_318] (cũ 310) — chi tiết ở Lịch sử cập nhật của file case.

### Bảng đổi số nhóm B (cũ 18/12 → mới 21/12, +8, giữ thứ tự)

| ID cũ (18/12) | ID mới (21/12) | ID cũ (18/12) | ID mới (21/12) | ID cũ (18/12) | ID mới (21/12) |
| --- | --- | --- | --- | --- | --- |
| [XTFL_270] | [XTFL_278] | [XTFL_271] | [XTFL_279] | [XTFL_272] | [XTFL_280] |
| [XTFL_273] | [XTFL_281] | [XTFL_274] | [XTFL_282] | [XTFL_275] | [XTFL_283] |
| [XTFL_276] | [XTFL_284] | [XTFL_277] | [XTFL_285] | [XTFL_278] | [XTFL_286] |
| [XTFL_279] | [XTFL_287] | [XTFL_280] | [XTFL_288] | [XTFL_281] | [XTFL_289] |
| [XTFL_282] | [XTFL_290] | [XTFL_283] | [XTFL_291] | [XTFL_284] | [XTFL_292] |
| [XTFL_285] | [XTFL_293] | [XTFL_286] | [XTFL_294] | [XTFL_287] | [XTFL_295] |
| [XTFL_288] | [XTFL_296] | [XTFL_289] | [XTFL_297] | [XTFL_290] | [XTFL_298] |
| [XTFL_291] | [XTFL_299] | [XTFL_292] | [XTFL_300] | [XTFL_293] | [XTFL_301] |
| [XTFL_294] | [XTFL_302] | [XTFL_295] | [XTFL_303] | [XTFL_296] | [XTFL_304] |
| [XTFL_297] | [XTFL_305] | [XTFL_298] | [XTFL_306] | [XTFL_299] | [XTFL_307] |
| [XTFL_300] | [XTFL_308] | [XTFL_301] | [XTFL_309] | [XTFL_302] | [XTFL_310] |
| [XTFL_303] | [XTFL_311] | [XTFL_304] | [XTFL_312] | [XTFL_305] | [XTFL_313] |
| [XTFL_306] | [XTFL_314] | [XTFL_307] | [XTFL_315] | [XTFL_308] | [XTFL_316] |
| [XTFL_309] | [XTFL_317] | [XTFL_310] | [XTFL_318] | [XTFL_311] | [XTFL_319] |
| [XTFL_312] | [XTFL_320] | [XTFL_313] | [XTFL_321] | [XTFL_314] | [XTFL_322] |
| [XTFL_315] | [XTFL_323] |  |  |  |  |

Mục: B.1 [XTFL_278]–[XTFL_280] · B.2 [XTFL_281]–[XTFL_284] · B.3 [XTFL_285]–[XTFL_290] · B.4 [XTFL_291]–[XTFL_297] · B.5 [XTFL_298]–[XTFL_302] · B.6 [XTFL_303]–[XTFL_309] · B.7 [XTFL_310]–[XTFL_322] · B.8 [XTFL_323]; B.9 (mới) [XTFL_324]–[XTFL_328].

**Còn trỏ số B 18/12 (ngoài phạm vi writer):** `REVIEW-NR-XEM-TRUOC-FILE.md` (reviewer xử lý theo TP V7), `wiki/QA_COVERAGE_MATRIX.md`, memory — tra bảng trên. INTAKE / TP đã đổi sang số 21/12 (planner).
