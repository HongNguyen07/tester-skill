# ID-MAP — NR-TIM-TK-BO-LOC: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 21/12/2026 (qa-test-case-writer), run OUTLINE-2112, N2. File gộp: `wiki/qa/test-cases/NR-TIM-TK-BO-LOC.md`. File part `NR-TIM-TK-BO-LOC-P1.md`, `NR-TIM-TK-BO-LOC-P2.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P2, rồi nhóm B P1 → P2, liên tục `[TKBL_001]`…`[TKBL_090]`. Mọi tham chiếu chéo ID trong Precondition / Steps / Data / Expected / Note (kể cả dạng "(P2)", "thuộc P2", "ở P1", "trong part", "[TKBL_1xx]") đã đổi sang ID mới.

Tổng: 90 dòng part (P1 37 A + 2 B; P2 35 A + 16 B) → 90 case (nhóm A 72, nhóm B 18). Bỏ do trùng: **0**. Chuyển nhóm: **0**. Case mới: **0**. Case `Chờ`: 8 (A 8 · B 0).

Quy tắc rút gọn: P1 A `001–037` giữ số; P2 A `101–135` → `038–072` (trừ 63); P1 B `038–039` → `073–074` (cộng 35); P2 B `136–151` → `075–090` (trừ 61).

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | TKBL_001 | [TKBL_001] | Ô "Tìm kiếm tài khoản" nằm đầu danh sách xổ xuống, phía trên "Tất cả tài khoản", có icon tìm kiếm + placeholder đúng chữ |
| P1 | A | TKBL_002 | [TKBL_002] | Ô tìm mặc định trống, không bắt buộc: chọn ngay một tài khoản mà không cần nhập từ khóa |
| P1 | A | TKBL_003 | [TKBL_003] | "Demo A" (kết nối) đứng trước "Demo B" (ngắt) cả trước và sau khi tìm `demo`; chấm xanh / đỏ; "Tất cả tài khoản" không chấm |
| P1 | A | TKBL_004 | [TKBL_004] | Danh sách đầy đủ: mỗi dòng trong 16 tài khoản có đúng một chấm theo trạng thái (12 xanh, 4 đỏ), "Tất cả tài khoản" không chấm |
| P1 | A | TKBL_005 | [TKBL_005] | Kết quả tìm vẫn có chấm theo trạng thái; tài khoản ngắt kết nối đứng trước tài khoản kết nối vẫn giữ thứ tự |
| P1 | A | TKBL_006 | [TKBL_006] | Chấm đổi theo trạng thái liên kết thật: "Demo C" ngắt kết nối → chấm đỏ, vẫn có trong danh sách; kết nối lại → chấm xanh |
| P1 | A | TKBL_007 | [TKBL_007] | Chấm căn phải thẳng một cột giữa tên ngắn và tên dài, không đè lên tên |
| P1 | A | TKBL_008 | [TKBL_008] | Mở bộ chọn khi đang lọc "Demo A" rồi cuộn tới cuối: ô tìm trống, "Tất cả tài khoản" đứng đầu, Demo A được đánh dấu, xem đủ 16 tài khoản |
| P1 | A | TKBL_009 | [TKBL_009] | Mở bộ chọn khi đang áp dụng "Tất cả tài khoản": dòng này đứng đầu và được đánh dấu; đủ 16 tài khoản gồm cả tài khoản ngắt kết nối (bản chụp thứ tự gốc) |
| P1 | A | TKBL_010 | [TKBL_010] | Tìm theo tên một tài khoản ngắt kết nối không chứa chữ "Demo": ra đúng "Kho Hà Nội" chấm đỏ |
| P1 | A | TKBL_011 | [TKBL_011] | Đóng cả popup Phân loại khi ô tìm đang có từ khóa, mở lại: ô tìm trống, danh sách đầy đủ, giá trị đang áp dụng được đánh dấu |
| P1 | A | TKBL_012 | [TKBL_012] | Danh sách 100 tài khoản: tìm `100` / `bulk 1` khi chưa cuộn vẫn ra "Demo Bulk 100" ở cuối danh sách |
| P1 | A | TKBL_013 | [TKBL_013] | Từ ô trống chỉ nhập khoảng trắng: "Tất cả tài khoản" vẫn hiển thị, đủ 16 tài khoản, không hiện NOTI-01 |
| P1 | A | TKBL_014 | [TKBL_014] | Ngay khi nhập ký tự đầu, "Tất cả tài khoản" ẩn và chỉ còn NOTI-01; nhập tới 2 ký tự thì NOTI-01 thay bằng kết quả, không cần Enter |
| P1 | A | TKBL_015 | [TKBL_015] | Tìm `MIEN   b@a` khi chưa cuộn tới "Demo Miền Bắc": ra đúng tài khoản đó, "Tất cả tài khoản" ẩn |
| P1 | A | TKBL_016 | [TKBL_016] | Khoảng trắng và ký tự đặc biệt ở đầu / cuối từ khóa bị bỏ: `␣␣demo c␣␣`, `(demo c)!` đều ra "Demo C" |
| P1 | A | TKBL_017 | [TKBL_017] | Nhiều khoảng trắng liên tiếp giữa các từ được gộp thành một: `demo   a` ra "Demo A" và "Demo An" |
| P1 | A | TKBL_018 | [TKBL_018] | Không phân biệt hoa-thường và dấu cùng chiều: `MIỀN BẮC`, `Miền Bắc`, `mien bac` đều ra "Demo Miền Bắc" |
| P1 | A | TKBL_019 | [TKBL_019] | Không phân biệt dấu hai chiều: `hang`, `hằng`, `HẰNG`, `hàng` đều ra cùng 3 tài khoản |
| P1 | A | TKBL_020 | [TKBL_020] | `đ` tương đương `d`: `duc`, `ĐỨC`, `đức` đều ra "Demo Đức" |
| P1 | A | TKBL_021 | [TKBL_021] | Khớp ở đầu tên (`cua hang`), ở giữa vắt qua hai từ (`ien ba`), ở cuối tên (`bac`, `phat`) |
| P1 | A | TKBL_022 | [TKBL_022] | Gộp khoảng trắng không xóa khoảng trắng: `de mo`, `de   mo` không khớp "Demo …" |
| P1 | A | TKBL_023 | [TKBL_023] | Đảo thứ tự từ không khớp: `bac mien` không ra "Demo Miền Bắc" |
| P1 | A | TKBL_024 | [TKBL_024] | Các từ không liền nhau không khớp: `demo bac` (thiếu "Miền") không ra "Demo Miền Bắc" |
| P1 | A | TKBL_025 | [TKBL_025] | Cụm 2 ký tự nằm trong từ khác cũng khớp: `tu` / `tú` ra cả "Demo Tú" và "Cửa Hàng Tuấn Phát"; `tuan` chỉ ra "Cửa Hàng Tuấn Phát" |
| P1 | A | TKBL_026 | [TKBL_026] | Tên có dấu câu ("Demo Sa-Pa") vẫn tìm được bằng phần chữ không vắt qua dấu câu: `pa`, `sa` |
| P1 | A | TKBL_027 | [TKBL_027] | Ký tự đặc biệt đứng riêng giữa hai từ `MIEN @ BAC`: sau khi bỏ `@` có gộp lại khoảng trắng để khớp "Demo Miền Bắc" không |
| P1 | A | TKBL_028 | [TKBL_028] | Dấu câu trong tên tài khoản ("Demo Sa-Pa") có bị bỏ khi so khớp không: `sapa`, `sa-pa`, `sa pa` |
| P1 | A | TKBL_029 | [TKBL_029] | Từ khóa viết liền không khoảng trắng `demoan` có khớp "Demo An" không |
| P1 | A | TKBL_030 | [TKBL_030] | AC-03[4]: nhập `an` (đủ 2 ký tự) hiện các tài khoản khớp gồm "Demo An", ẩn "Tất cả tài khoản" |
| P1 | A | TKBL_031 | [TKBL_031] | AC-03[1]: nhập `a` (1 ký tự) chỉ hiện "Không có tài khoản hợp lệ" dưới ô tìm, ẩn "Tất cả tài khoản" |
| P1 | A | TKBL_032 | [TKBL_032] | AC-03[2][3]: ký tự đặc biệt không tính vào ngưỡng — `a@`, `@@` chỉ hiện "Không có tài khoản hợp lệ" |
| P1 | A | TKBL_033 | [TKBL_033] | Khoảng trắng hai đầu không tính vào ngưỡng: `␣a␣` chỉ hiện "Không có tài khoản hợp lệ" |
| P1 | A | TKBL_034 | [TKBL_034] | Chữ số tính vào ngưỡng: `2` chưa đủ; `24` và `4h` đủ và ra "Demo 24h" |
| P1 | A | TKBL_035 | [TKBL_035] | Hai ký tự chữ cách nhau bởi khoảng trắng đủ ngưỡng: `a n` ra "Kho Hà Nội" (khớp vắt qua hai từ "Hà Nội") |
| P1 | A | TKBL_036 | [TKBL_036] | Xóa bớt từ đủ ngưỡng về dưới ngưỡng: `an` → `a` thì kết quả biến mất, chỉ còn NOTI-01, không cần Enter |
| P1 | A | TKBL_037 | [TKBL_037] | Dấu câu giữa hai chữ `a.n`: không tính vào ngưỡng (có kết quả), tập kết quả phụ thuộc cách bỏ dấu câu |
| P2 | A | TKBL_101 | [TKBL_038] | Từ khóa đủ ngưỡng không khớp tài khoản nào → chỉ hiện "Không có tài khoản hợp lệ" dưới ô tìm |
| P2 | A | TKBL_102 | [TKBL_039] | Xóa hết từ khóa (chọn hết + Delete) khi đang có kết quả → khôi phục "Tất cả tài khoản" và đủ 16 tài khoản đúng thứ tự ban đầu |
| P2 | A | TKBL_103 | [TKBL_040] | Xóa lùi từng ký tự từ trạng thái "Không có tài khoản hợp lệ" → thông báo giữ tới khi ô trống, ô trống thì danh sách khôi phục ngay |
| P2 | A | TKBL_104 | [TKBL_041] | Thay từ khóa không khớp bằng toàn khoảng trắng → hiện lại "Tất cả tài khoản" và đủ danh sách, không còn thông báo |
| P2 | A | TKBL_105 | [TKBL_042] | Sửa từ khóa thu hẹp rồi nới rộng lại → kết quả luôn theo từ khóa mới nhất và giữ thứ tự hiện tại |
| P2 | A | TKBL_106 | [TKBL_043] | Từ khóa đang không khớp được sửa thành khớp → thông báo biến mất, hiện dòng tài khoản khớp |
| P2 | A | TKBL_107 | [TKBL_044] | Nhập `an` rồi đổi ngay thành `tu`, sau đó xóa hết → chỉ thấy kết quả `tu`, rồi đủ danh sách; kết quả cũ không ghi đè |
| P2 | A | TKBL_108 | [TKBL_045] | Giữ phản hồi của `an` tới sau khi `tu` (rồi ô trống) đã hiển thị → thả ra, danh sách không bị kết quả `an` ghi đè |
| P2 | A | TKBL_109 | [TKBL_046] | Danh sách 100 tài khoản: đổi từ khóa và xóa hết khi đang cuộn giữa danh sách → tập kết quả đúng, vị trí cuộn chờ BA |
| P2 | A | TKBL_110 | [TKBL_047] | Đang lọc Demo A + thẻ VIP, tìm để chỉ còn Demo B rồi bấm ra ngoài → bộ lọc vẫn Demo A + VIP; mở lại thì ô tìm trống, đủ danh sách, đánh dấu Demo A |
| P2 | A | TKBL_111 | [TKBL_048] | Bấm ra hẳn ngoài popup (vào khung chat) khi bộ chọn đang hiện "Không có tài khoản hợp lệ" → đóng bộ chọn, giữ bộ lọc cũ; mở lại không còn từ khóa |
| P2 | A | TKBL_112 | [TKBL_049] | Kết quả chỉ còn một tài khoản → bộ chọn vẫn mở và chờ, không tự chọn; bấm dòng đó mới áp dụng lọc |
| P2 | A | TKBL_113 | [TKBL_050] | Gõ, sửa, xóa từ khóa liên tiếp khi đang lọc Demo B + VIP → chỉ danh sách trong bộ chọn đổi, bộ lọc hội thoại không đổi |
| P2 | A | TKBL_114 | [TKBL_051] | Đang lọc thẻ VIP trên tất cả tài khoản, tìm `demo b` và chọn "Demo B" (ngắt kết nối) → bộ chọn đóng, hiện "Demo B", lọc theo Demo B + VIP |
| P2 | A | TKBL_115 | [TKBL_052] | Từ Demo B + VIP, mở lại bộ chọn, gõ rồi xóa từ khóa và chọn "Tất cả tài khoản" → hiện "Tất cả tài khoản", lọc VIP trên tất cả tài khoản |
| P2 | A | TKBL_116 | [TKBL_053] | Đổi từ Demo A sang Demo Tú bằng tìm `tu` khi thẻ dùng chung VIP đang chọn → thẻ VIP tiếp tục áp dụng cho tài khoản mới |
| P2 | A | TKBL_117 | [TKBL_054] | Đang chọn hai thẻ VIP + Khách mới, đổi Demo A → Demo C qua tìm `demo c` → cả hai thẻ tiếp tục áp dụng |
| P2 | A | TKBL_118 | [TKBL_055] | Đang mở hội thoại Khách A1 có nháp, tìm và chọn Demo B → danh sách hội thoại theo Demo B, khung chat vẫn giữ Khách A1 và nháp |
| P2 | A | TKBL_119 | [TKBL_056] | Chọn Demo B qua tìm, mở lại gõ dở `tu` rồi tải lại trang → bộ lọc giữ Demo B + VIP; mở bộ chọn thì ô tìm trống, đánh dấu Demo B |
| P2 | A | TKBL_120 | [TKBL_057] | Đang lọc Demo A + "Thẻ riêng Demo A", chọn "Tất cả tài khoản" → hiện hội thoại mang thẻ đó trên tất cả tài khoản |
| P2 | A | TKBL_121 | [TKBL_058] | Đang lọc Demo A + "Thẻ riêng Demo A", tìm và chọn Demo Tú (không có thẻ đó) → thẻ riêng còn áp dụng, bị bỏ hay bị ẩn: chờ BA |
| P2 | A | TKBL_122 | [TKBL_059] | Đang lọc Demo A + VIP + "Thẻ riêng Demo A", tìm và chọn Demo B → VIP tiếp tục áp dụng; trạng thái thẻ riêng chờ BA |
| P2 | A | TKBL_123 | [TKBL_060] | Từ khóa ô "Tìm thẻ…" không áp vào bộ chọn tài khoản; từ khóa ô tìm tài khoản không đổi ô "Tìm thẻ…", danh sách thẻ và thẻ đang chọn |
| P2 | A | TKBL_124 | [TKBL_061] | SEC-1: nhân viên mở bộ chọn chỉ thấy 13 tài khoản trong quyền, không có tên hay chấm của 3 tài khoản ngoài quyền |
| P2 | A | TKBL_125 | [TKBL_062] | SEC-2: nhân viên nhập đúng tên tài khoản ngoài quyền → chỉ "Không có tài khoản hợp lệ", không lộ dòng nào |
| P2 | A | TKBL_126 | [TKBL_063] | SEC-3: nhân viên nhập từ khóa khớp cả tài khoản trong và ngoài quyền → chỉ hiện dòng trong quyền, đếm đúng |
| P2 | A | TKBL_127 | [TKBL_064] | SEC-4: phản hồi mạng của danh sách / tìm kiếm tài khoản cho nhân viên không chứa tài khoản ngoài quyền (không chỉ ẩn ở giao diện) |
| P2 | A | TKBL_128 | [TKBL_065] | SEC-5: nhân viên gửi lại request lọc hội thoại đã thay mã tài khoản bằng tài khoản ngoài quyền → không nhận hội thoại của tài khoản đó |
| P2 | A | TKBL_129 | [TKBL_066] | SEC-6: tài khoản "Demo Ngoài Workspace" của workspace khác không có trong bộ chọn hay kết quả tìm của WS-TB |
| P2 | A | TKBL_130 | [TKBL_067] | SEC-7: đổi từ quản trị sang nhân viên trong cùng tab → bộ chọn không giữ từ khóa của user trước, danh sách theo quyền user mới |
| P2 | A | TKBL_131 | [TKBL_068] | SEC-8: thu quyền một tài khoản của nhân viên ở phiên khác → sau khi tải lại, tài khoản đó biến mất khỏi bộ chọn và kết quả tìm; cấp lại thì hiện lại |
| P2 | A | TKBL_132 | [TKBL_069] | SEC-9: đối chiếu trên seed Z05 — nhân viên Z05 tìm `hai vy` (tài khoản ngoài quyền) không ra kết quả, quản trị vẫn thấy |
| P2 | A | TKBL_133 | [TKBL_070] | Nhân viên đang lọc VIP, tìm `demo mien` và chọn Demo Miền Bắc rồi về Tất cả tài khoản → danh sách hội thoại không lộ hội thoại của tài khoản ngoài quyền |
| P2 | A | TKBL_134 | [TKBL_071] | Nhập số điện thoại của tài khoản "Demo A" vào ô tìm → không ra "Demo A" (không tìm theo SĐT) |
| P2 | A | TKBL_135 | [TKBL_072] | Bộ chọn không có control lọc theo trạng thái kết nối; nhập chữ trạng thái vào ô tìm không lọc theo trạng thái |
| P1 | B | TKBL_038 | [TKBL_073] | Chữ ngoài Latin, emoji, chữ số full-width có được tính là "chữ, số" cho ngưỡng và so khớp không |
| P1 | B | TKBL_039 | [TKBL_074] | Ô Tài khoản (giá trị đang chọn, khi danh sách đóng) có hiện chấm trạng thái không |
| P2 | B | TKBL_136 | [TKBL_075] | Dùng bàn phím mở bộ chọn, di chuyển giữa các dòng và chọn tài khoản có được không |
| P2 | B | TKBL_137 | [TKBL_076] | Nhấn Esc khi bộ chọn đang mở và có từ khóa: đóng bộ chọn hay không, giữ giá trị cũ, popup Phân loại ra sao |
| P2 | B | TKBL_138 | [TKBL_077] | Chấm trạng thái có chỉ phân biệt bằng màu: tooltip, tên truy cập, mô phỏng mù màu |
| P2 | B | TKBL_139 | [TKBL_078] | Ô tìm có tên truy cập và "Không có tài khoản hợp lệ" có được trình đọc màn hình thông báo |
| P2 | B | TKBL_140 | [TKBL_079] | Charter 30 phút: gõ / xóa dồn dập, gõ Telex / VNI, dán, đổi tab giữa chừng trong ô tìm |
| P2 | B | TKBL_141 | [TKBL_080] | Dán chuỗi rất dài và chuỗi có xuống dòng vào ô tìm |
| P2 | B | TKBL_142 | [TKBL_081] | Trạng thái kết nối của "Demo C" đổi khi bộ chọn đang mở ở phiên khác: chấm cập nhật ngay hay chỉ ở lần mở sau |
| P2 | B | TKBL_143 | [TKBL_082] | Tài khoản ở trạng thái trung gian (đang kết nối lại, cần đăng nhập lại, lỗi phiên) hiện chấm gì |
| P2 | B | TKBL_144 | [TKBL_083] | Tài khoản bị xóa liên kết (DELETED) khi đang được dùng làm bộ lọc: còn trong bộ chọn / kết quả tìm không, bộ lọc ra sao |
| P2 | B | TKBL_145 | [TKBL_084] | Khi đang tìm, dòng tài khoản đang áp dụng có còn được đánh dấu; chọn lại đúng tài khoản đang áp dụng thì sao |
| P2 | B | TKBL_146 | [TKBL_085] | Hai tài khoản trùng tên hiển thị "Demo C": kết quả tìm hiện thế nào, phân biệt và đánh dấu ra sao |
| P2 | B | TKBL_147 | [TKBL_086] | Bấm vào ô chọn thẻ trong popup khi danh sách xổ xuống tài khoản đang mở: chỉ đóng bộ chọn hay đồng thời chọn thẻ |
| P2 | B | TKBL_148 | [TKBL_087] | Thu quyền đúng tài khoản nhân viên đang dùng làm bộ lọc: ô Tài khoản, danh sách hội thoại và bộ chọn sau khi tải lại |
| P2 | B | TKBL_149 | [TKBL_088] | Bấm "Xóa lọc" sau khi chọn tài khoản qua tìm kiếm + thẻ VIP: thẻ, tài khoản và đánh dấu trong bộ chọn ra sao |
| P2 | B | TKBL_150 | [TKBL_089] | Gõ real time trên danh sách 100 tài khoản: thời gian tới khi kết quả ổn định, giật / treo |
| P2 | B | TKBL_151 | [TKBL_090] | Mở / đóng bộ chọn 10 lần và cuộn nhanh tới "Demo Bulk 100" trên danh sách 100 tài khoản |

## Q tạm → Q chính thức

| Q tạm (part) | Q chính thức | Nội dung rút gọn | Case liên quan (ID mới) |
| --- | --- | --- | --- |
| Q-P2-01 (P2) | Q-15 | "Bấm ra ngoài" (UF-01 bước 3b) trúng control khác trong cùng popup Phân loại (ô chọn thẻ, ô "Tìm thẻ…"): chỉ đóng bộ chọn tài khoản hay đồng thời thực hiện thao tác của control đó (`ZTB:59`) — không chặn | [TKBL_086] (nhóm B, ĐO & GHI) |

P1 không có Q tạm (đề nghị mở rộng nội dung Q-05 cho `a.n` — [TKBL_037] — ghi ở mục "Câu hỏi cần chốt" của file gộp, không tạo mã mới). Q-01…Q-14 giữ nguyên mã INTAKE / TP.

## Sửa nội dung khi gộp (ngoài đổi ID / mã Q)

- `TKBL_002` → [TKBL_002]: "lọc hội thoại sau khi chọn thuộc P2 (UF-01 bước 3, AC-07)" → "lọc hội thoại sau khi chọn thuộc [TKBL_049], [TKBL_051]–[TKBL_055], [TKBL_057] (UF-01 bước 3, AC-07)"
- `TKBL_006` → [TKBL_006]: "chấm đổi khi bộ chọn đang mở (Q-08b) thuộc P2" → "chấm đổi khi bộ chọn đang mở (Q-08b) ở [TKBL_081]"
- `TKBL_009` → [TKBL_009]: "(bản chụp GA-05 cho cả part)" → "(bản chụp GA-05 cho cả file)"
- `TKBL_009` → [TKBL_009]: "Chạy đầu tiên trong part (bản chụp thứ tự gốc)" → "Chạy đầu tiên trong file (bản chụp thứ tự gốc)"
- `TKBL_011` → [TKBL_011]: "Khác AC-06 (P2):" → "Khác AC-06 ([TKBL_047]):"
- `TKBL_013` → [TKBL_013]: "Khác AC-04[3] (P2):" → "Khác AC-04[3] ([TKBL_041]):"
- `TKBL_025` → [TKBL_025]: "là AC-08 (P2)" → "là AC-08 ([TKBL_044])"
- `TKBL_036` → [TKBL_036]: "Xóa hết từ khóa (AC-04[2]) và đổi từ khóa liên tiếp (AC-08) thuộc P2" → "Xóa hết từ khóa (AC-04[2]) ở [TKBL_039], [TKBL_040] và đổi từ khóa liên tiếp (AC-08) ở [TKBL_044]"
- `TKBL_118` → [TKBL_055]: "Nháp TKBL 119" → "Nháp TKBL 055" (×4)
- `TKBL_140` → [TKBL_079]: "(ký tự đang ghép — phạm vi P1)" → "(ký tự đang ghép — phạm vi [TKBL_073])"
- `TKBL_145` → [TKBL_084]: ""Demo An" — kiểm ở P1)" → ""Demo An" — kiểm ở [TKBL_017])"
- `TKBL_150` → [TKBL_089]: "lệch thì đối chiếu case BR-03 P1)" → "lệch thì đối chiếu case BR-03 [TKBL_012])"
- **Trạng thái xuất phát:** "Trạng thái gốc P1" (Precondition của [TKBL_001]–[TKBL_037], [TKBL_073], [TKBL_074] trừ [TKBL_012]) → **[GỐC]**, định nghĩa ở Quy ước 3 của file gộp (nguyên văn định nghĩa của P1); [S-ADM] / [S-NV] của P2 giữ nguyên, định nghĩa lại là "[GỐC] + điều kiện thêm".
- **Mã Q:** "Q-P2-01" → "Q-15" ở Note [TKBL_086] và group row "Exploratory (…)" của nhóm B.
- **Quy ước dữ liệu** của hai part gộp làm một (14 mục), bỏ lặp: seed, [GỐC] / [S-ADM] / [S-NV], [MỞ-BC] / ô tìm / bấm ra ngoài, GA-07 + "xóa hết ô tìm", [DS-*] / [KQ-DEMO-*] / [NOTI], thứ tự GA-05 (bản chụp ở [TKBL_009] dùng cho cả file, U-NV dùng bản chụp bỏ 3 tài khoản ngoài quyền), chấm GA-06, C-THAP, tập khớp (ghi ngoại lệ TP §3.3 `bulk 05`), danh sách hội thoại, tự dựng / khôi phục, thứ tự chạy, ngoài phạm vi.
- **Trace / Category / Steps / Expected:** không đổi (Trace giữ thứ tự mã như part, kể cả case ghi AC trước BR).
