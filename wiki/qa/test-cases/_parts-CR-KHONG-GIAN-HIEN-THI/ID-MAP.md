# ID-MAP — CR-KHONG-GIAN-HIEN-THI: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 18/12/2026 (qa-test-case-writer), run OUTLINE-1712 đợt 3. File gộp: `wiki/qa/test-cases/CR-KHONG-GIAN-HIEN-THI.md`. File part `CR-KHONG-GIAN-HIEN-THI-P1.md`, `CR-KHONG-GIAN-HIEN-THI-P2.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P2, rồi nhóm B P1 → P2, liên tục `[KGHT_001]`…`[KGHT_066]`. Mọi tham chiếu chéo ID trong Precondition / Expected / Note (kể cả dạng "(P2)", "ở P1", "khác P1", "[KGHT_1xx]") đã đổi sang ID mới.

Tổng: 66 dòng part (P1 28 A + 3 B; P2 27 A + 8 B) → 66 case (nhóm A 55, nhóm B 11). Bỏ do trùng: **0**. Chuyển nhóm: **0**. Case mới: **0** (rà vế BR/AC: mọi vế có case nhóm A khẳng định, trừ vế chờ Q-01 / Q-02 — không phải thiếu case). Case `Chờ`: 7 (A 5 · B 2).

Quy tắc rút gọn: P1 A `001–028` giữ số; P2 A `101–127` → `029–055` (trừ 72); P1 B `029–031` → `056–058` (cộng 27); P2 B `128–135` → `059–066` (trừ 69).

> **Cập nhật sau review loop 0 (18/12/2026, qa-test-case-writer):** chèn 1 case mới nhóm A `[KGHT_050]` (AC-09 Edge, SF-6 của `wiki/qa/reviews/REVIEW-CR-KHONG-GIAN-HIEN-THI.md`) ngay sau case AC-09 cuối; mọi case từ `[KGHT_050]` cũ trở đi dịch +1 (`[KGHT_050]`…`[KGHT_066]` cũ → `[KGHT_051]`…`[KGHT_067]`). Từ mục **Bảng ID** trở xuống, cột / tham chiếu ID mới và nhãn tin (`KGHT-063-1` → `KGHT-064-1`, `KGHT-064-1` → `KGHT-065-1`) đã đổi theo số mới; hai đoạn đầu (Tổng, Quy tắc rút gọn) giữ số lúc gộp. Tổng hiện tại: 67 case (nhóm A 56 `[KGHT_001]`–`[KGHT_056]`, nhóm B 11 `[KGHT_057]`–`[KGHT_067]`), Chờ 7.

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | KGHT_001 | [KGHT_001] | Mở Hội thoại khi chưa chọn hội thoại: trạng thái chưa chọn theo logic hiện tại, hai thanh + Goni + tiêu đề không hiển thị, Zalo Chat lấp phần giải phóng |
| P1 | A | KGHT_002 | [KGHT_002] | Từng thành phần của top bar (chọn workspace, Hướng dẫn nhanh, ngôn ngữ, chuông, avatar) không hiển thị trong Hội thoại |
| P1 | A | KGHT_003 | [KGHT_003] | Từng thành phần của right sidebar (icon Goni/AI, nút hỗ trợ) không hiển thị, cả khi chưa chọn và khi đang mở hội thoại |
| P1 | A | KGHT_004 | [KGHT_004] | Danh sách hội thoại rỗng: trạng thái rỗng theo logic hiện tại và cùng bố cục ẩn hai thanh |
| P1 | A | KGHT_005 | [KGHT_005] | Tài khoản Staff có quyền Hội thoại thấy cùng bố cục ẩn hai thanh như Admin |
| P1 | A | KGHT_006 | [KGHT_006] | Ở cỡ W2 và W3 (vẫn ≥ 1220), vào Hội thoại khi chưa chọn vẫn ẩn hai thanh + Goni + tiêu đề |
| P1 | A | KGHT_007 | [KGHT_007] | Mở hội thoại cá nhân, xem + gửi + nhận tin: bố cục mới giữ nguyên, chat theo logic hiện tại |
| P1 | A | KGHT_008 | [KGHT_008] | Mở hội thoại nhóm, xem + gửi + nhận tin: bố cục mới giữ nguyên, chat theo logic hiện tại |
| P1 | A | KGHT_009 | [KGHT_009] | Mục khác trong Chăm sóc khách hàng (Thiết lập hội thoại) vẫn hiện đủ top bar và right sidebar; lấy số đo đối chứng |
| P1 | A | KGHT_010 | [KGHT_010] | Trang chủ (khu vực khác trong builder) vẫn hiện đủ top bar và right sidebar |
| P1 | A | KGHT_011 | [KGHT_011] | Module Dự án vẫn hiện hai thanh và mở / đóng được khung Goni/AI từ right sidebar như hiện tại |
| P1 | A | KGHT_012 | [KGHT_012] | Rê chuột dọc dải right sidebar cũ trong Hội thoại không làm icon Goni/AI, nút hỗ trợ hiện lại |
| P1 | A | KGHT_013 | [KGHT_013] | Goni/AI đang mở ở module Dự án → vào Hội thoại: ẩn right sidebar + khung trợ lý, vùng nội dung mở rộng vào phần đó |
| P1 | A | KGHT_014 | [KGHT_014] | Goni/AI đang mở ở mục khác trong Chăm sóc khách hàng (Thiết lập hội thoại) → vào Hội thoại: ẩn cả right sidebar và khung trợ lý |
| P1 | A | KGHT_015 | [KGHT_015] | Ở cỡ W3 (khung Goni chiếm tỉ lệ lớn nhất), vào Hội thoại khi Goni đang mở: khung trợ lý không còn che / chiếm vùng chat |
| P1 | A | KGHT_016 | [KGHT_016] | Khung Zalo Chat bắt đầu cao hơn vùng nội dung của mục còn top bar: dùng chiều cao của top bar + phần tiêu đề bị bỏ |
| P1 | A | KGHT_017 | [KGHT_017] | Vùng nội dung hội thoại kéo sát mép phải: dùng chiều rộng của right sidebar bị ẩn |
| P1 | A | KGHT_018 | [KGHT_018] | Danh sách hội thoại dùng thêm chiều cao: khối danh sách cao hơn vùng nội dung của mục còn top bar |
| P1 | A | KGHT_019 | [KGHT_019] | Nội dung chat dùng thêm chiều cao: khối hội thoại (đầu hội thoại → vùng soạn tin) cao hơn vùng nội dung của mục còn top bar |
| P1 | A | KGHT_020 | [KGHT_020] | Chiều rộng danh sách và vùng nội dung giống nhau dù Goni/AI mở hay đóng trước khi vào: phần rộng của khung trợ lý thuộc vùng nội dung, danh sách giữ chiều rộng |
| P1 | A | KGHT_021 | [KGHT_021] | Ở cỡ W2 và W3, Zalo Chat vẫn dùng thêm chiều cao và chiều rộng so với mục còn hai thanh cùng cỡ |
| P1 | A | KGHT_022 | [KGHT_022] | Rê chuột vào 5 điểm của vùng phía trên (nơi chọn workspace, giữa, Hướng dẫn nhanh, chuông, avatar từng nằm) khi chưa chọn hội thoại: không hiện lại top bar / tiêu đề, khung giữ nguyên |
| P1 | A | KGHT_023 | [KGHT_023] | Đang mở hội thoại cá nhân, quét chuột chậm ngang toàn bộ vùng phía trên (qua đầu hội thoại): không hiện tiêu đề, khung không co |
| P1 | A | KGHT_024 | [KGHT_024] | Rê chuột lên mép trên viewport (y = 0), ra khỏi trang qua cạnh trên rồi vào lại: không hiện lại top bar / tiêu đề |
| P1 | A | KGHT_025 | [KGHT_025] | Đã vào Hội thoại lúc Goni/AI đang mở: rê chuột vùng phía trên và dải phải không làm hiện lại top bar, right sidebar, khung trợ lý, tiêu đề |
| P1 | A | KGHT_026 | [KGHT_026] | Đang soạn dở tin trong hội thoại nhóm, rê chuột qua vùng phía trên: khung không co, nội dung đang soạn còn nguyên |
| P1 | A | KGHT_027 | [KGHT_027] | Thanh điều hướng trái trong Hội thoại hiển thị đủ icon + chỉ số dung lượng như ở mục khác, không bị cắt / chồng ở W1–W3 |
| P1 | A | KGHT_028 | [KGHT_028] | Thanh điều hướng trái hoạt động khi đang ở Hội thoại: bấm mục đang chọn, sang Trang chủ, vào lại Hội thoại, mở rộng / thu gọn thanh |
| P2 | A | KGHT_101 | [KGHT_029] | Chuyển liên tiếp 7 hội thoại xen kẽ cá nhân / nhóm không làm hai thanh, khung Goni/AI, tiêu đề xuất hiện lại và giữ nguyên khung Zalo Chat |
| P2 | A | KGHT_102 | [KGHT_030] | Khung Goni/AI đã mở ở mục khác trước khi vào Hội thoại không xuất hiện lại khi chuyển giữa hội thoại cá nhân và nhóm |
| P2 | A | KGHT_103 | [KGHT_031] | Tin mới đến hội thoại cá nhân và nhóm khác trong lúc đang mở một hội thoại không làm hai thanh xuất hiện lại, cả khi chuyển sang hội thoại vừa nhận tin |
| P2 | A | KGHT_104 | [KGHT_032] | Cuộn nội dung chat dài, cuộn danh sách và chọn hội thoại ở vùng đã cuộn không làm hai thanh xuất hiện lại, khung Zalo Chat không bị đẩy |
| P2 | A | KGHT_105 | [KGHT_033] | Mở đường dẫn mục Hội thoại trực tiếp (tab mới, và dán vào tab đang ở Trang chủ) cho cùng bố cục như khi vào qua thanh điều hướng |
| P2 | A | KGHT_106 | [KGHT_034] | Tải lại trang (F5) tại Hội thoại khi chưa chọn hội thoại, kể cả F5 liên tiếp khi trang chưa ổn định, vẫn giữ bố cục mới |
| P2 | A | KGHT_107 | [KGHT_035] | Tải lại trang khi đang mở hội thoại cá nhân giữ bố cục mới; hội thoại đang chọn hiển thị theo logic hiện tại |
| P2 | A | KGHT_108 | [KGHT_036] | Tải cứng bỏ bộ nhớ đệm (Ctrl+Shift+R) khi đang mở hội thoại nhóm vẫn giữ bố cục mới |
| P2 | A | KGHT_109 | [KGHT_037] | Mở đường dẫn Hội thoại sau khi khung Goni/AI đã mở ở phiên tab trước: Hội thoại vẫn ẩn Goni; trạng thái Goni khi rời sang mục đã mở nó |
| P2 | A | KGHT_110 | [KGHT_038] | Rời Hội thoại (đang mở hội thoại cá nhân) sang Thiết lập hội thoại — mục khác trong Chăm sóc khách hàng: top bar và right sidebar hiển thị lại theo màn đích |
| P2 | A | KGHT_111 | [KGHT_039] | Rời Hội thoại (chưa chọn hội thoại) sang Trang chủ — khu vực khác trong builder: top bar và right sidebar hiển thị lại theo màn đích |
| P2 | A | KGHT_112 | [KGHT_040] | Rời Hội thoại (đang mở hội thoại nhóm) sang module Dự án: hai thanh hiển thị lại và icon Goni/AI trên right sidebar mở / đóng được khung trợ lý |
| P2 | A | KGHT_113 | [KGHT_041] | Quay lại Hội thoại từ Thiết lập hội thoại: hai thanh, Goni/AI, tiêu đề lại ẩn và Zalo Chat dùng lại phần không gian giải phóng |
| P2 | A | KGHT_114 | [KGHT_042] | Quay lại Hội thoại từ module Dự án rồi chọn hội thoại khác: bố cục mới vẫn áp dụng sau khi quay lại |
| P2 | A | KGHT_115 | [KGHT_043] | Staff đi vòng Hội thoại ↔ 3 mục khác 3 lần liên tiếp: mỗi lần ở Hội thoại ẩn hai thanh, mỗi lần ở mục khác hiện lại |
| P2 | A | KGHT_116 | [KGHT_044] | Khung Goni/AI mở ở module Dự án → vào Hội thoại → quay về module Dự án: hai thanh hiện lại; trạng thái khung Goni/AI theo logic hiện tại |
| P2 | A | KGHT_117 | [KGHT_045] | Khung Goni/AI mở ở module Dự án → vào Hội thoại → rời sang Thiết lập hội thoại rồi sang module Dự án: trạng thái khung Goni/AI ở từng mục |
| P2 | A | KGHT_118 | [KGHT_046] | Back / Forward giữa Thiết lập hội thoại và Hội thoại: đích Hội thoại áp dụng bố cục mới, đích Thiết lập hội thoại hiện lại hai thanh |
| P2 | A | KGHT_119 | [KGHT_047] | Chuỗi Hội thoại → Thiết lập hội thoại → Trang chủ rồi Back, Back, Forward, Forward: mỗi đích hiển thị đúng bố cục của nó |
| P2 | A | KGHT_120 | [KGHT_048] | Mở rồi đóng sidebar Thông tin hội thoại ở hội thoại cá nhân: sidebar mở / đóng, top bar và right sidebar Gopany vẫn ẩn |
| P2 | A | KGHT_121 | [KGHT_049] | Mở rồi đóng sidebar Thông tin hội thoại ở hội thoại nhóm: sidebar mở / đóng, top bar và right sidebar Gopany vẫn ẩn |
| Mới sau review loop 0 | A | — | [KGHT_050] | Mở sidebar Thông tin hội thoại rồi chuyển sang hội thoại khác (cá nhân → nhóm → cá nhân) khi sidebar còn mở: top bar và right sidebar Gopany vẫn ẩn |
| P2 | A | KGHT_122 | [KGHT_051] | Giảm rồi tăng lại chỉ chiều cao cửa sổ: khung Zalo Chat co giãn theo chiều cao, hai thanh + Goni/AI + tiêu đề vẫn ẩn |
| P2 | A | KGHT_123 | [KGHT_052] | Giảm rồi tăng lại chỉ chiều rộng cửa sổ: vùng nội dung hội thoại vẫn kéo tới sát mép phải, hai thanh + Goni/AI + tiêu đề vẫn ẩn |
| P2 | A | KGHT_124 | [KGHT_053] | Đổi đồng thời chiều cao và chiều rộng qua các cỡ W2, W3 tới biên W4 1220×800 rồi về W1: hai thanh + Goni/AI + tiêu đề vẫn ẩn ở mọi cỡ |
| P2 | A | KGHT_125 | [KGHT_054] | Đổi kích thước cửa sổ khi khung Goni/AI đã mở trước khi vào Hội thoại: khung Goni/AI không xuất hiện lại sau resize |
| P2 | A | KGHT_126 | [KGHT_055] | Thu cửa sổ xuống 1100×800 (dưới 1220, trên 880): hai thanh + Goni/AI + tiêu đề có tiếp tục ẩn |
| P2 | A | KGHT_127 | [KGHT_056] | Thu cửa sổ xuống 860×700 (dưới 880): hai thanh + Goni/AI + tiêu đề có tiếp tục ẩn |
| P1 | B | KGHT_029 | [KGHT_057] | Toast / thông báo hệ thống bật lên khi đang ở Hội thoại: vị trí và có bị cắt ở mép trên không |
| P1 | B | KGHT_030 | [KGHT_058] | Dropdown / popup mở sát mép trên trong Hội thoại (nút lọc cạnh ô Tìm kiếm, popup "Nhắn tin", menu ở đầu hội thoại) hiển thị đủ, không bị cắt |
| P1 | B | KGHT_031 | [KGHT_059] | Vị trí tuyệt đối thanh điều hướng trái khi top bar ẩn: kéo lên sát mép trên hay giữ chỗ cũ |
| P2 | B | KGHT_128 | [KGHT_060] | Top bar / right sidebar có hiện thoáng qua rồi mới ẩn khi vào, tải lại, Back / Forward tới Hội thoại |
| P2 | B | KGHT_129 | [KGHT_061] | Phím Tab / Shift+Tab không đưa focus vào thành phần đã ẩn của top bar và right sidebar |
| P2 | B | KGHT_130 | [KGHT_062] | Cây truy cập (accessibility tree) ở Hội thoại không còn tiêu đề "Quản lý tin nhắn" và các nút của hai thanh đã ẩn |
| P2 | B | KGHT_131 | [KGHT_063] | Thứ tự focus bàn phím đi từ thanh điều hướng trái sang danh sách hội thoại rồi vùng chat |
| P2 | B | KGHT_132 | [KGHT_064] | Trình xem ảnh toàn màn hình và menu thao tác của tin nằm sát mép trên vùng chat hiển thị đủ, không bị cắt khi top bar đã ẩn |
| P2 | B | KGHT_133 | [KGHT_065] | Smoke G036: danh sách và khung chat không tràn ngang trong bố cục mới với tin rất dài ở W1 và biên W4 |
| P2 | B | KGHT_134 | [KGHT_066] | User không có quyền mục Hội thoại, và người chưa đăng nhập, mở thẳng đường dẫn Hội thoại: màn đích có hiện hai thanh, có lộ danh sách hội thoại |
| P2 | B | KGHT_135 | [KGHT_067] | Charter exploratory 30 phút: hover nhanh / chậm, kéo cửa sổ liên tục, nhiều tab, Back / Forward dồn dập, zoom trình duyệt |

## Rà trùng

Tiêu chí bỏ: cùng mục đích + cùng bước + cùng Expected. Đối chiếu các cặp notes orchestrator nêu và cặp cùng luồng giữa hai part → đều là **chồng một phần** (khác BR / vế chấm) → **giữ cả, bỏ 0**; ghi chú chồng lấn vào Note case.

| Cặp (part, ID cũ) | ID mới | Quyết định | Lý do |
| --- | --- | --- | --- |
| P2 111 ↔ P1 028 (P1-e BR-09) | [KGHT_039] ↔ [KGHT_028] | Giữ cả (chồng một phần) | Cùng rời sang Trang chủ. 039 = AC-08 [2] chấm hai thanh hiện lại ở màn đích (ảnh đối chứng S-MB); 028 = BR-09 chấm thanh điều hướng trái hoạt động (bấm mục đang chọn, mở rộng / thu gọn), không chấm hai thanh ở đích. Note hai case đã ghi |
| P1 028 bước 4 ↔ P2 113 / 114 (AC-08 [3]) | [KGHT_028] ↔ [KGHT_041], [KGHT_042] | Giữ cả (chồng một phần) | 028 vào lại Hội thoại chỉ để chấm điều hướng hoạt động + bố cục khi vào; 041/042 chấm AC-08 [3] bằng số đo (`Y_top`, `X_right`, bằng R0) và chọn hội thoại sau khi quay lại. Note 028 đã ghi |
| P2 103 ↔ P1 007 / 008 (AC-02) | [KGHT_031] ↔ [KGHT_007], [KGHT_008] | Giữ cả | 007/008 = AC-02 gửi / nhận trong hội thoại đang mở; 031 = BR-06 tin đến **hội thoại khác** trong lúc đang mở một hội thoại rồi chuyển sang. Note 031 đã ghi |
| P2 132 ↔ P1 029 / 030 (P1-B) | [KGHT_064] ↔ [KGHT_057], [KGHT_058] | Giữ cả | Cùng nhóm B Q-08 "thành phần nổi sát mép trên", khác đối tượng: 057 toast, 058 dropdown lọc / popup "Nhắn tin" / menu đầu hội thoại, 064 trình xem ảnh toàn màn hình + menu thao tác của tin. Note 064 đã ghi |
| P1 002 / 003 ↔ P1 001 | [KGHT_002], [KGHT_003] ↔ [KGHT_001] | Giữ cả | 001 = AC-01 [1] bố cục tổng + trạng thái chưa chọn; 002 / 003 = từng thành phần top bar / right sidebar (003 thêm bước mở HT-03) |
| P1 006 ↔ P1 021 ↔ P2 124 | [KGHT_006] ↔ [KGHT_021] ↔ [KGHT_053] | Giữ cả | Cùng W2 / W3: 006 = AC-01 vào ở cỡ đó (chưa chọn); 021 = AC-03 số đo so M-A cùng cỡ; 053 = AC-11 đổi cỡ **khi đang ở** Hội thoại |
| P1 013 ↔ P2 102 ↔ P2 125 | [KGHT_013] ↔ [KGHT_030] ↔ [KGHT_054] | Giữ cả | Cùng Goni mở ở M-C rồi vào Hội thoại: 013 = AC-04 mở rộng (số đo); 030 = AC-06 chuyển hội thoại không làm Goni hiện lại; 054 = AC-11 resize không làm Goni hiện lại |
| P2 105 ↔ P2 109 | [KGHT_033] ↔ [KGHT_037] | Giữ cả | 033 = AC-07 [1] URL trực tiếp (khẳng định); 037 = URL sau khi Goni mở ở phiên trước, vế Goni ở M-C `Chờ Q-02` |
| P2 116 ↔ P2 117 | [KGHT_044] ↔ [KGHT_045] | Giữ cả | Cùng `Chờ Q-02`: 044 quay về đúng mục đã mở Goni; 045 sang mục khác rồi mới về — tách câu hỏi "lưu theo mục hay toàn cục" |

## Mã Q tạm → chính thức

Số Q lớn nhất trong intake là Q-08; TP §5.2 đã dùng Q-09, Q-10 (planner) → Q tạm nối tiếp từ **Q-11** để không trùng. P2 không có Q tạm. Không có hai Q tạm trùng nghĩa.

| Mã tạm | Mã chính thức | Nội dung (rút gọn) | Case (ID mới) |
| --- | --- | --- | --- |
| Q-P1-01 | Q-11 | BR-04 / AC-03: danh sách hội thoại có được rộng thêm khi right sidebar ẩn không (nếu chiều rộng danh sách theo tỉ lệ khung / kéo được); có cần so `W_list` trước / sau thay đổi — **gửi BA cùng Q-03** | [KGHT_017], [KGHT_020] (không chặn) |

## Sửa nội dung khi gộp (ngoài đổi ID / mã Q)

- **Tham chiếu chéo:** [KGHT_006], [KGHT_021] "(AC-11, P2)" → "[KGHT_051]–[KGHT_056]"; [KGHT_013], [KGHT_025] "Q-02 (P2)" → "Q-02 ([KGHT_044], [KGHT_045])"; [KGHT_028] "BR-08 (P2)" → "BR-08 / AC-08 [2] ([KGHT_039])" + ghi chú chồng một phần với [KGHT_041], [KGHT_042]; [KGHT_037] "BR-02 ở P1" → "BR-02 ở [KGHT_013]–[KGHT_015]"; [KGHT_064] "khác P1" → "khác [KGHT_057], [KGHT_058]"; [KGHT_027] "[KGHT_031]" → "[KGHT_059]"; P2 "[KGHT_129]" (quy ước) → "[KGHT_060]".
- **Ghi chú chồng lấn** thêm vào Note: [KGHT_031] (khác [KGHT_007], [KGHT_008]), [KGHT_039] (chồng một phần [KGHT_028]).
- **Nhãn tin gửi** theo ID gộp (quy ước `KGHT-<số case>-<thứ tự>`): `KGHT-103-1…4` → `KGHT-031-1…4`; `KGHT-132-1(.png)` → `KGHT-064-1(.png)`; `KGHT-133-1` → `KGHT-065-1`. Nhãn `KGHT-007-n`, `KGHT-008-n`, `KGHT-026` giữ nguyên (số không đổi).
- **Trạng thái gốc:** "Trạng thái gốc P1" (P1) và "[GỐC]" (P2) gộp thành một định nghĩa **[GỐC]** ở mục Quy ước 4 (thêm "Chrome profile sạch", "chưa chọn hội thoại" từ P1).
- **Trace:** sắp lại BR trước AC / CR, GA cuối (skill `qa-test-case-writing` §3.1) ở 43 case nhóm A; không đổi tập mã. [KGHT_055], [KGHT_056] Trace "AC-11 · GA-01" → "BR-01 · AC-11 · GA-01" (kỳ vọng chính "hai thanh có tiếp tục ẩn" là BR-01; intake §2.2 ánh xạ AC-11 → BR-01).
- **Quy ước dữ liệu** của hai part gộp làm một (16 mục), bỏ lặp; thêm ghi chú W cho 1440×1080 / 1280×1080 ([KGHT_052]) và số đo phụ chưa có ở TP §3.4.

## Dịch ID sau review loop 0 (18/12/2026)

| ID trước review loop 0 | ID hiện tại | Ghi chú |
| --- | --- | --- |
| — | [KGHT_050] | Mới — AC-09 Edge (SF-6) |
| [KGHT_050]–[KGHT_055] (A, AC-11) | [KGHT_051]–[KGHT_056] | +1 |
| [KGHT_056]–[KGHT_066] (B) | [KGHT_057]–[KGHT_067] | +1; nhãn tin `KGHT-063-1(.png)` → `KGHT-064-1(.png)`, `KGHT-064-1` → `KGHT-065-1` |
| [KGHT_001]–[KGHT_049] | không đổi | |
