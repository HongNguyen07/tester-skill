# ID-MAP — NR-BOT-NOTI-DOI-GOI: part → file gộp

Bảng đổi ID khi gộp 4 part (`NR-BOT-NOTI-DOI-GOI-P1…P4.md`, giữ nguyên làm nguồn) thành `wiki/qa/test-cases/NR-BOT-NOTI-DOI-GOI.md` (2026-12-23). Quy tắc: nhóm A của P1 → P4 đánh liên tục trước, rồi nhóm B P1 → P4; giữ nguyên thứ tự và nội dung case, chỉ đổi ID và mọi tham chiếu ID (kể cả tham chiếu chéo giữa part), mã Q tạm, và tên Company trùng (mục 3).

## 1. Case

| ID gộp | ID part | Part | Nhóm | Category | Purpose |
| --- | --- | --- | --- | --- | --- |
| [BNDG_001] | [BNDG_001] | P1 | A | Positive | Company chưa từng trả phí mua Cá nhân 6 tháng → đúng 1 tin Nâng gói "Miễn phí → Cá nhân", không dòng Gói trước / Người dùng / Dung lượng |
| [BNDG_002] | [BNDG_002] | P1 | A | Positive | Đang dùng Đội nhóm còn hạn, mua Doanh nghiệp 12 tháng 4 người dùng 60 GB → Nâng gói "Đội nhóm → Doanh nghiệp" có dòng Người dùng / Dung lượng, không Gói trước |
| [BNDG_003] | [BNDG_003] | P1 | A | Positive | Đang dùng Cá nhân 6 tháng còn hạn, mua Đội nhóm 12 tháng → tin Nâng gói (không phải Đổi kỳ), Kỳ chỉ ghi "12 tháng" |
| [BNDG_004] | [BNDG_004] | P1 | A | Edge case | Nâng gói kèm kỳ ngắn hơn (Cá nhân 12 tháng còn hạn → Đội nhóm 6 tháng) vẫn là Nâng gói, Kỳ chỉ ghi kỳ mới |
| [BNDG_005] | [BNDG_005] | P1 | A | Positive | Cá nhân 6 tháng đã hết hạn và về Miễn phí, mua Đội nhóm 12 tháng → Nâng gói "Cá nhân → Đội nhóm" (so với gói trả phí gần nhất) kèm dòng Gói trước |
| [BNDG_006] | [BNDG_006] | P1 | A | Positive | Company chỉ từng có gói nội bộ đặt Cá nhân (đã hết hạn), khách tự mua Đội nhóm → Nâng gói "Cá nhân → Đội nhóm", Gói trước có "(nội bộ đặt)" |
| [BNDG_007] | [BNDG_007] | P1 | A | Positive | Gói tặng từ mã ưu đãi đã hết hạn, Company chưa từng trả phí, mua Cá nhân 6 tháng → Nâng gói "Miễn phí → Cá nhân", không Gói trước |
| [BNDG_008] | [BNDG_008] | P1 | A | Edge case | Gói tặng từ mã ưu đãi còn hạn, khách mua Cá nhân 6 tháng → vẫn là Nâng gói "Miễn phí → Cá nhân" (gói tặng đang dùng không tính) |
| [BNDG_009] | [BNDG_009] | P1 | A | Positive | Company chưa từng trả phí mua Cá nhân "1 tháng (ưu đãi lần đầu)" → Nâng gói, Kỳ "1 tháng (ưu đãi lần đầu)", hết hạn sau 1 tháng |
| [BNDG_010] | [BNDG_010] | P1 | A | Positive | Company chưa từng trả phí (đăng ký qua đối tác) mua Đội nhóm "6 tháng + 1 tháng ưu đãi" → Nâng gói, Kỳ "6 tháng + 1 tháng ưu đãi", hết hạn sau 7 tháng |
| [BNDG_011] | [BNDG_011] | P1 | A | Positive | Giá trị dòng Số tiền của tin Nâng gói kỳ "6 tháng + 1 tháng ưu đãi" (chỉ đọc lại giao dịch C-16) |
| [BNDG_012] | [BNDG_012] | P1 | A | Edge case | Khách **không** đăng ký qua đối tác thử mua Đội nhóm "6 tháng + 1 tháng ưu đãi" |
| [BNDG_013] | [BNDG_013] | P1 | A | Positive | Đội nhóm 12 tháng đã hết hạn và về Miễn phí, mua lại Đội nhóm 12 tháng → Gia hạn kèm Gói trước, không phải "Nâng gói: Miễn phí → Đội nhóm" |
| [BNDG_014] | [BNDG_014] | P1 | A | Positive | Doanh nghiệp 12 tháng 4 người dùng 60 GB đã hết hạn, mua lại đúng cấu hình (người mua đăng ký Apple ẩn email) → Gia hạn, Người dùng / Dung lượng một giá trị |
| [BNDG_015] | [BNDG_015] | P1 | A | Positive | Doanh nghiệp 12 tháng 6 người dùng đã hết hạn, mua lại 4 người dùng → Gia hạn, "Người dùng: 6 → 4" |
| [BNDG_016] | [BNDG_016] | P1 | A | Edge case | Doanh nghiệp đã hết hạn, mua lại cùng kỳ với **nhiều** người dùng hơn → Gia hạn "Người dùng: 4 → 6", không phải Mua thêm |
| [BNDG_017] | [BNDG_017] | P1 | A | Positive | Gói nội bộ đặt Đội nhóm đã hết hạn, khách tự mua Đội nhóm 12 tháng → Gia hạn, "⏳ Gói trước: Đội nhóm (nội bộ đặt), hết hạn …" |
| [BNDG_018] | [BNDG_018] | P1 | A | Edge case | Gói nội bộ đặt Đội nhóm đã hết hạn, khách mua Đội nhóm **6 tháng** → vẫn Gia hạn (không xét Đổi kỳ vì gói nội bộ không có kỳ), Kỳ một giá trị |
| [BNDG_019] | [BNDG_019] | P1 | A | Edge case | Gói nội bộ đặt Doanh nghiệp đã hết hạn, khách mua Doanh nghiệp 12 tháng với nhiều người dùng hơn → Gia hạn "Người dùng: 4 → 6", Gói trước "(nội bộ đặt)" |
| [BNDG_020] | [BNDG_020] | P1 | A | Positive | Đội nhóm 12 tháng còn hạn, khách mua lại Đội nhóm 12 tháng → Gia hạn, không có dòng Gói trước |
| [BNDG_021] | [BNDG_021] | P1 | A | Edge case | Mua lại Đội nhóm 12 tháng **đúng ngày hết hạn** (gói vẫn còn hạn tới hết ngày) → Gia hạn, không có dòng Gói trước |
| [BNDG_022] | [BNDG_022] | P1 | A | Edge case | Doanh nghiệp còn hạn, mua lại cùng kỳ với **bằng** số người dùng / dung lượng → Gia hạn (không đủ điều kiện "lớn hơn" của Mua thêm) |
| [BNDG_023] | [BNDG_023] | P1 | A | Edge case | Đang dùng Đội nhóm "6 tháng + 1 tháng ưu đãi", mua Đội nhóm 6 tháng → Gia hạn (6 + 1 so như kỳ 6 tháng), không phải Đổi kỳ |
| [BNDG_024] | [BNDG_024] | P1 | A | Positive | Đội nhóm 12 tháng đã hết hạn, mua lại Đội nhóm 6 tháng → Đổi kỳ "12 tháng → 6 tháng" kèm Gói trước |
| [BNDG_025] | [BNDG_025] | P1 | A | Positive | Doanh nghiệp 6 tháng còn hạn, mua Doanh nghiệp 12 tháng kèm tăng người dùng cùng đơn → Đổi kỳ (không phải Mua thêm), "6 tháng → 12 tháng", "Người dùng: 4 → 6" |
| [BNDG_026] | [BNDG_026] | P1 | A | Positive | Đang dùng Cá nhân "1 tháng (ưu đãi lần đầu)", mua Cá nhân 6 tháng → Đổi kỳ "1 tháng (ưu đãi lần đầu) → 6 tháng", không Gói trước |
| [BNDG_027] | [BNDG_027] | P1 | A | Edge case | Đang dùng Cá nhân "1 tháng (ưu đãi lần đầu)", mua Cá nhân **12 tháng** → Đổi kỳ "1 tháng (ưu đãi lần đầu) → 12 tháng" |
| [BNDG_028] | [BNDG_028] | P1 | A | Positive | Cá nhân "1 tháng (ưu đãi lần đầu)" đã hết hạn và về Miễn phí, mua Cá nhân 6 tháng → Đổi kỳ kèm "⏳ Gói trước: Cá nhân, hết hạn …" |
| [BNDG_029] | [BNDG_029] | P1 | A | Positive | Đội nhóm 12 tháng đã hết hạn, mua Cá nhân 6 tháng → Hạ gói "Đội nhóm → Cá nhân" kèm Gói trước, không phải "Nâng gói: Miễn phí → Cá nhân" |
| [BNDG_030] | [BNDG_030] | P1 | A | Edge case | Đội nhóm 12 tháng đã hết hạn, mua Cá nhân **cùng kỳ 12 tháng** → vẫn Hạ gói (không phụ thuộc kỳ), Kỳ "12 tháng" |
| [BNDG_031] | [BNDG_031] | P1 | A | Positive | Gói nội bộ đặt Đội nhóm đã hết hạn, khách mua Cá nhân 6 tháng → Hạ gói, "⏳ Gói trước: Đội nhóm (nội bộ đặt), hết hạn …" |
| [BNDG_032] | [BNDG_032] | P1 | A | Edge case | Lịch sử Cá nhân → Đội nhóm, cả hai đã hết hạn; mua Cá nhân 6 tháng → so với gói **cuối cùng** (Đội nhóm) → Hạ gói, Gói trước là Đội nhóm |
| [BNDG_033] | [BNDG_033] | P1 | A | Positive | Doanh nghiệp 12 tháng còn hạn, mua lại cùng kỳ với 6 người dùng → Mua thêm "Người dùng: 4 → 6", hết hạn tính lại từ ngày mua, Số tiền đã trừ phần còn lại |
| [BNDG_034] | [BNDG_034] | P1 | A | Positive | Doanh nghiệp 12 tháng còn hạn, mua lại cùng kỳ với 100 GB → Mua thêm, "Dung lượng: 60 GB → 100 GB", Người dùng một giá trị |
| [BNDG_035] | [BNDG_035] | P1 | A | Positive | Doanh nghiệp 12 tháng còn hạn, mua lại cùng kỳ với 6 người dùng và 100 GB → Mua thêm, cả hai dòng "cũ → mới" |
| [BNDG_036] | [BNDG_036] | P1 | A | Edge case | Gói nội bộ đặt Doanh nghiệp **còn hạn**, khách mua Doanh nghiệp 12 tháng với **nhiều** người dùng hơn |
| [BNDG_037] | [BNDG_037] | P1 | A | Edge case | Gói nội bộ đặt Doanh nghiệp **còn hạn**, khách mua Doanh nghiệp 12 tháng với **ít** người dùng và dung lượng hơn |
| [BNDG_038] | [BNDG_038] | P1 | A | Edge case | Gói nội bộ đặt Doanh nghiệp **còn hạn**, khách mua Doanh nghiệp 12 tháng với **bằng** số người dùng / dung lượng |
| [BNDG_039] | [BNDG_039] | P1 | A | Positive | Khách chuyển khoản sai nội dung, nội bộ kích hoạt đúng đơn sau ≥ 10 phút → đúng 1 tin Nâng gói như khách tự mua, liên hệ người tạo đơn, thời gian là lúc kích hoạt |
| [BNDG_040] | [BNDG_040] | P1 | A | Positive | Nhân viên tạo đơn gia hạn Đội nhóm sau hết hạn, chuyển khoản sai nội dung, nội bộ kích hoạt → loại tin vẫn xét theo BR-01 (Gia hạn + Gói trước), liên hệ của nhân viên tạo đơn |
| [BNDG_041] | [BNDG_101] | P2 | A | Positive | Gói Đội nhóm 12 tháng hết hạn hôm trước, không ai mở workspace → Job tự nhiên 08:00 gửi đúng 1 tin "⌛ GÓI HẾT HẠN" theo Mẫu 15, trạng thái workspace không đổi |
| [BNDG_042] | [BNDG_102] | P2 | A | Positive | Gói Cá nhân 6 tháng của chủ đăng ký Email hết hạn → Job thủ công gửi 1 tin Hết hạn, liên hệ là dòng "📧 Email chủ workspace" đã che |
| [BNDG_043] | [BNDG_103] | P2 | A | Positive | Gói Doanh nghiệp hết hạn → tin Hết hạn có Người dùng / Dung lượng của gói vừa hết, không Số tiền; Job không khóa thành viên |
| [BNDG_044] | [BNDG_104] | P2 | A | Edge case | Gói Cá nhân kỳ "1 tháng (ưu đãi lần đầu)" hết hạn → tin Hết hạn hiện dòng Kỳ đủ chuỗi ưu đãi |
| [BNDG_045] | [BNDG_105] | P2 | A | Edge case | Gói Đội nhóm kỳ "6 tháng + 1 tháng ưu đãi" hết hạn → tin Hết hạn hiện dòng Kỳ đủ chuỗi "6 tháng + 1 tháng ưu đãi" |
| [BNDG_046] | [BNDG_106] | P2 | A | Positive | Tạo workspace bằng mã ưu đãi tặng gói: lúc tặng không có tin; gói tặng hết hạn → tin Hết hạn có "🎁 Nguồn gói: Mã ưu đãi", không dòng Kỳ |
| [BNDG_047] | [BNDG_107] | P2 | A | Positive | Nội bộ đặt gói Đội nhóm trực tiếp: lúc đặt không có tin; gói nội bộ đặt hết hạn → tin Hết hạn có "🎁 Nguồn gói: Nội bộ đặt", không dòng Kỳ |
| [BNDG_048] | [BNDG_108] | P2 | A | Edge case | Gói hết hạn hôm trước, khách mua lại trước 08:00 → chỉ có tin Gia hạn của giao dịch, Job 08:00 không gửi tin Hết hạn |
| [BNDG_049] | [BNDG_109] | P2 | A | Negative | Gói hết hạn hôm trước, nội bộ gia hạn hộ trước 08:00 → không có tin gia hạn lúc thao tác và Job không gửi tin Hết hạn |
| [BNDG_050] | [BNDG_110] | P2 | A | Negative | Gói trả phí hết hạn hôm trước, nội bộ đặt gói trực tiếp trước khi Job chạy → Job bỏ qua Company, không có tin nào |
| [BNDG_051] | [BNDG_111] | P2 | A | Edge case | Gói hết hạn đúng ngày Job chạy (hạn = hôm nay) → Job ngày T không gửi; Job ngày T+1 gửi 1 tin "Hết hạn: {T}" |
| [BNDG_052] | [BNDG_112] | P2 | A | Negative | Company có ngày hết hạn đã qua mà Job ngày đó bị lỡ → Job các ngày sau không chạy bù, không có tin |
| [BNDG_053] | [BNDG_113] | P2 | A | Negative | Company đã quá hạn từ trước ngày tính năng chạy → lần chạy Job đầu tiên không gửi tin cho Company đó (không dồn tin cũ) |
| [BNDG_054] | [BNDG_114] | P2 | A | Edge case | Biên mốc: Company hết hạn đúng ngày ngay trước "ngày tính năng chạy" ({T−1} với mốc {T}) → lần chạy đầu có gửi tin Hết hạn hay không |
| [BNDG_055] | [BNDG_115] | P2 | A | Negative | Job thủ công chạy lại lần 2 trong cùng ngày → Company đã có tin Hết hạn không nhận thêm tin |
| [BNDG_056] | [BNDG_116] | P2 | A | Edge case | Company đã nhận tin từ Job tự nhiên 08:00, sau đó Job được chạy thủ công thêm trong ngày → vẫn chỉ 1 tin Hết hạn |
| [BNDG_057] | [BNDG_117] | P2 | A | Negative | Ngày kế tiếp Job tự nhiên chạy lại → không gửi lại tin Hết hạn cho Company đã nhận tin hôm trước cùng ngày hết hạn |
| [BNDG_058] | [BNDG_118] | P2 | A | Positive | Hai Company hết hạn cùng ngày → Job gửi 2 tin riêng, mỗi tin đúng một Company, không gom |
| [BNDG_059] | [BNDG_119] | P2 | A | Negative | Đã có tin Hết hạn, chủ mở workspace → workspace về Miễn phí như hiện tại, không có tin mới (kể cả khi Job chạy lại) |
| [BNDG_060] | [BNDG_120] | P2 | A | Edge case | Gói khách tự mua được nội bộ gia hạn hộ, sau đó hết hạn → tin Hết hạn: dòng Kỳ và Nguồn gói chưa xác định |
| [BNDG_061] | [BNDG_121] | P2 | A | Edge case | Gói Cá nhân khách mua bị nội bộ đổi sang Đội nhóm, sau đó hết hạn → tin Hết hạn ghi gói Đội nhóm; dòng Kỳ và Nguồn gói chưa xác định |
| [BNDG_062] | [BNDG_122] | P2 | A | Edge case | Company Miễn phí được nội bộ "tặng gói" Cá nhân, sau đó hết hạn → tin Hết hạn ghi gói Cá nhân; Nguồn gói và Kỳ chưa xác định |
| [BNDG_063] | [BNDG_123] | P2 | A | Edge case | Gói Doanh nghiệp khách mua được nội bộ thêm người dùng hộ, sau đó hết hạn → tin Hết hạn ghi số lượng sau khi thêm; Kỳ và Nguồn gói chưa xác định |
| [BNDG_064] | [BNDG_124] | P2 | A | Negative | Khách bấm "Nâng cấp" rồi đóng trang thanh toán, không thanh toán → không có tin, kể cả sau khi mã QR hết hạn |
| [BNDG_065] | [BNDG_125] | P2 | A | Negative | Thanh toán thất bại → không có tin, gói không đổi |
| [BNDG_066] | [BNDG_126] | P2 | A | Edge case | Thanh toán thất bại rồi khách thanh toán lại thành công → chỉ 1 tin Nâng gói, Thời gian theo lần thành công |
| [BNDG_067] | [BNDG_127] | P2 | A | Negative | Khách bỏ dở giữa chừng (tạo 2 đơn liên tiếp rồi đăng xuất, không thanh toán) → không có tin cho đơn nào |
| [BNDG_068] | [BNDG_128] | P2 | A | Negative | Khách chuyển tiền sau khi mã QR (hạn 15 phút) đã hết hạn → không có tin cho đơn đó |
| [BNDG_069] | [BNDG_129] | P2 | A | Edge case | Biên mã QR: khách chuyển tiền ở phút thứ 14 (QR còn hạn) → giao dịch có hiệu lực, có đúng 1 tin Nâng gói |
| [BNDG_070] | [BNDG_130] | P2 | A | Negative | Nội bộ tạo đơn mới thay khách và kích hoạt → gói có hiệu lực nhưng không có tin |
| [BNDG_071] | [BNDG_131] | P2 | A | Negative | Nội bộ đổi gói trực tiếp cho Company (Cá nhân → Đội nhóm) → gói mới có hiệu lực nhưng không có tin |
| [BNDG_072] | [BNDG_132] | P2 | A | Negative | Nội bộ thêm người dùng hộ cho gói Doanh nghiệp còn hạn → số lượng mới có hiệu lực nhưng không có tin |
| [BNDG_073] | [BNDG_133] | P2 | A | Negative | Nội bộ tặng gói Cá nhân cho Company Miễn phí → gói tặng có hiệu lực nhưng không có tin |
| [BNDG_074] | [BNDG_201] | P3 | A | Positive | Tin Nâng gói lần đầu Miễn phí → Đội nhóm có đúng 11 dòng theo thứ tự BR-03, không có Gói trước / Người dùng / Dung lượng |
| [BNDG_075] | [BNDG_202] | P3 | A | Positive | Tin Nâng gói lên Doanh nghiệp sau khi gói cũ hết hạn hiện đủ dòng nhiều nhất (Gói trước + Người dùng + Dung lượng) đúng thứ tự |
| [BNDG_076] | [BNDG_203] | P3 | A | Positive | Tin Gia hạn Doanh nghiệp sau hết hạn, số lượng không đổi: Gói 1 tên, Người dùng / Dung lượng 1 giá trị, có Gói trước |
| [BNDG_077] | [BNDG_204] | P3 | A | Positive | Gia hạn Doanh nghiệp sau hết hạn với dung lượng lớn hơn: dòng Dung lượng "cũ → mới", Người dùng giữ 1 giá trị |
| [BNDG_078] | [BNDG_205] | P3 | A | Positive | Gia hạn Đội nhóm khi gói gần nhất còn hạn: không có dòng Gói trước, không Người dùng / Dung lượng, Hết hạn = ngày hệ thống hiển thị |
| [BNDG_079] | [BNDG_206] | P3 | A | Positive | Tin Đổi kỳ Doanh nghiệp 6 → 12 tháng sau hết hạn: chỉ dòng Kỳ có "cũ → mới", có Gói trước |
| [BNDG_080] | [BNDG_207] | P3 | A | Positive | Đổi kỳ Doanh nghiệp kèm tăng dung lượng trong cùng đơn: cả Kỳ và Dung lượng ghi "cũ → mới" |
| [BNDG_081] | [BNDG_208] | P3 | A | Positive | Tin Hạ gói Doanh nghiệp → Đội nhóm: có Gói trước, không có dòng Người dùng / Dung lượng dù gói cũ là Doanh nghiệp |
| [BNDG_082] | [BNDG_209] | P3 | A | Positive | Tin Mua thêm cả người dùng và dung lượng: không Gói trước, hai dòng "cũ → mới", Hết hạn tính lại từ ngày mua, Số tiền = tổng đơn đã trừ phần còn lại |
| [BNDG_083] | [BNDG_210] | P3 | A | Positive | Tin Hết hạn gói trả phí: 10 dòng, liên hệ chủ workspace, không Gói trước / Người dùng / Số tiền / Nguồn gói, Thời gian = lúc Job gửi |
| [BNDG_084] | [BNDG_211] | P3 | A | Positive | Số tiền ≥ 1.000.000 đ hiển thị bằng Tổng thanh toán của đơn, chấm ngăn mỗi nhóm nghìn, hậu tố " đ" |
| [BNDG_085] | [BNDG_212] | P3 | A | Edge case | Số tiền nhỏ (< 1.000.000 đ) của kỳ "1 tháng (ưu đãi lần đầu)" vẫn đúng định dạng VNĐ một dấu chấm |
| [BNDG_086] | [BNDG_213] | P3 | A | Positive | Ngày hết hạn sau mua Cá nhân 6 tháng = ngày kích hoạt + 6 tháng, viết dd/MM/yyyy có số 0 đứng trước |
| [BNDG_087] | [BNDG_214] | P3 | A | Positive | Thời gian trong tin là lúc gói kích hoạt (không phải lúc tạo đơn), giờ VN 24 giờ kèm "(VN)" |
| [BNDG_088] | [BNDG_215] | P3 | A | Edge case | Kích hoạt sát nửa đêm: ngày và giờ trong dòng Thời gian theo giờ VN, không lùi về ngày trước theo UTC |
| [BNDG_089] | [BNDG_216] | P3 | A | Security | Người mua là nhân viên đăng ký Email: tin mua hiện Email người mua đã che; tin Hết hạn sau đó hiện SĐT chủ workspace đã che |
| [BNDG_090] | [BNDG_217] | P3 | A | Security | Người mua đăng ký SĐT dạng +84: dòng SĐT người mua đổi về đầu 0 rồi che còn 7 dấu `*` + 3 số cuối |
| [BNDG_091] | [BNDG_218] | P3 | A | Security | Tin Hết hạn với chủ workspace đăng ký SĐT +84: dòng "Số điện thoại chủ workspace" che đúng như tin giao dịch |
| [BNDG_092] | [BNDG_219] | P3 | A | Security | Người mua đăng ký Google: chỉ dòng Email người mua che còn ký tự đầu + 3 dấu `*`, không có dòng SĐT |
| [BNDG_093] | [BNDG_220] | P3 | A | Security | Tin Hết hạn với chủ workspace đăng ký Google: dòng "Email chủ workspace" che đúng, không dòng SĐT |
| [BNDG_094] | [BNDG_221] | P3 | A | Security | Người mua đăng ký Apple ẩn email: dòng Email người mua che theo địa chỉ relay Apple cấp, không có dòng SĐT |
| [BNDG_095] | [BNDG_222] | P3 | A | Security | Tin Hết hạn với chủ workspace đăng ký Apple ẩn email: dòng "Email chủ workspace" che theo relay |
| [BNDG_096] | [BNDG_223] | P3 | A | Security | Tài khoản đăng ký Email có thêm SĐT trong hồ sơ: tin chỉ hiện đúng 1 dòng Email (theo cách đăng ký), không hiện SĐT |
| [BNDG_097] | [BNDG_224] | P3 | A | Edge case | Email chỉ 1 ký tự trước @ vẫn che thành ký tự đó + đúng 3 dấu `*` |
| [BNDG_098] | [BNDG_301] | P4 | A | Positive | Giao dịch trên Staging → tin vào channel chung, dòng đầu "🌐 Môi trường: Staging", không lọt channel khách đăng ký mới |
| [BNDG_099] | [BNDG_302] | P4 | A | Positive | Giao dịch trên Dev → tin vào cùng channel chung, dòng đầu "🌐 Môi trường: Dev" |
| [BNDG_100] | [BNDG_303] | P4 | A | Positive | Giao dịch trên PreProduction → dòng đầu đúng chữ "🌐 Môi trường: PreProduction" |
| [BNDG_101] | [BNDG_304] | P4 | A | Positive | Production (chỉ quan sát) → tin có dòng đầu "🌐 Môi trường: Production", cùng channel chung, không lọt channel đăng ký mới |
| [BNDG_102] | [BNDG_305] | P4 | A | Security | Người không phải thành viên không thấy / không mở / không tìm thấy channel và không nhận thông báo, trong khi thành viên nhận cùng tin |
| [BNDG_103] | [BNDG_306] | P4 | A | Security | Thành viên bị gỡ khỏi channel → không còn thấy channel và không nhận thông báo tin mới |
| [BNDG_104] | [BNDG_307] | P4 | A | Security | Quét cuối Round: không tin thay đổi gói nào ở channel khách đăng ký mới và không tin đăng ký mới nào ở channel thay đổi gói |
| [BNDG_105] | [BNDG_308] | P4 | A | Positive | Tài khoản thuộc 2 Company, đang ở workspace không mặc định mua gói → tin lấy đúng Company đang thao tác |
| [BNDG_106] | [BNDG_309] | P4 | A | Edge case | Đảo vai: Company mặc định là C-86, chuyển sang C-85 mua gói → tin lấy C-85, không lấy C-86 |
| [BNDG_107] | [BNDG_310] | P4 | A | Positive | Job gửi tin Hết hạn cho Company có gói hết hạn, không phải Company chủ đang mở |
| [BNDG_108] | [BNDG_311] | P4 | A | Positive | Khối Company đúng format 2 dòng thụt lề, companyId là số, tên tiếng Việt có dấu giữ nguyên không che |
| [BNDG_109] | [BNDG_312] | P4 | A | Negative | Webhook bị tắt → khách vẫn nâng gói thành công, không thấy lỗi, không có tin, không gửi lại sau khôi phục, log đủ trường |
| [BNDG_110] | [BNDG_313] | P4 | A | Negative | Mattermost không phản hồi → khách đi tiếp ngay, không chờ kết quả gửi tin, gói vẫn kích hoạt, log lý do |
| [BNDG_111] | [BNDG_314] | P4 | A | Security | Log lỗi gửi tin không chứa SĐT / email đầy đủ của người mua và chủ workspace |
| [BNDG_112] | [BNDG_315] | P4 | A | Negative | Job Hết hạn gặp lỗi gửi → Job vẫn chạy xong, không tin, không đổi trạng thái workspace, log đủ trường không PII |
| [BNDG_113] | [BNDG_316] | P4 | A | Edge case | Cổng thanh toán gọi lại thêm 2 lần cho cùng giao dịch → channel vẫn chỉ 1 tin |
| [BNDG_114] | [BNDG_317] | P4 | A | Edge case | Hai callback thành công đến đồng thời cho cùng giao dịch → gói kích hoạt, chỉ 1 tin |
| [BNDG_115] | [BNDG_318] | P4 | A | Performance | Tin giao dịch xuất hiện trong 1 phút sau khi gói kích hoạt, Thời gian trong tin khớp lúc kích hoạt ± 1 phút |
| [BNDG_116] | [BNDG_319] | P4 | A | Edge case | Hai khách ở 2 Company thanh toán cách nhau vài giây → 2 tin riêng, mỗi tin đúng Company và đúng người mua |
| [BNDG_117] | [BNDG_320] | P4 | A | Edge case | Cùng Company có 2 thay đổi liên tiếp (Nâng lên Cá nhân rồi lên Đội nhóm) → 2 tin riêng theo thứ tự, không gom |
| [BNDG_118] | [BNDG_321] | P4 | A | Performance | 25 Company hết hạn cùng ngày → Job chạy xong, đủ 25 tin riêng đúng Company, web Gopany vẫn dùng được trong lúc Job chạy |
| [BNDG_119] | [BNDG_322] | P4 | A | Positive | Job tự nhiên 08:00 trên Dev, Staging, PreProduction (và Production khi quan sát được) gửi tin Hết hạn với đúng dòng Môi trường, không đổi trạng thái workspace |
| [BNDG_120] | [BNDG_323] | P4 | A | Positive | Luồng Bảng giá → thanh toán → kích hoạt không có bước / thông báo mới khi bot bật, gói vẫn kích hoạt |
| [BNDG_121] | [BNDG_324] | P4 | A | Positive | Gói Doanh nghiệp có 4 thành viên hết hạn → Job chỉ gửi tin; khi chủ mở workspace mới về Miễn phí và khóa nhân sự như hiện tại, không có tin thêm |
| [BNDG_122] | [BNDG_325] | P4 | A | Security | Quét cuối Round: channel không chứa SĐT đầy đủ (dạng 0… hay +84…) của bất kỳ tài khoản seed nào |
| [BNDG_123] | [BNDG_326] | P4 | A | Security | Quét cuối Round: channel không chứa email đầy đủ / phần trước @; tin Hết hạn chỉ mang liên hệ chủ workspace, không lộ liên hệ nhân viên người mua |
| [BNDG_124] | [BNDG_041] | P1 | B | Edge case | Khách mua gói thấp hơn khi gói hiện tại **còn hạn** (Đội nhóm còn hạn → Cá nhân 6 tháng): hệ thống có cho mua không, tin ra sao |
| [BNDG_125] | [BNDG_042] | P1 | B | Edge case | Doanh nghiệp còn hạn, đặt đơn cùng kỳ **tăng** người dùng nhưng **giảm** dung lượng: hệ thống có cho không, tin ra sao |
| [BNDG_126] | [BNDG_134] | P2 | B | Edge case | Gói hết hạn hôm trước nhưng chủ mở workspace (về Miễn phí) **trước** khi Job chạy → Job có gửi tin Hết hạn hay không |
| [BNDG_127] | [BNDG_135] | P2 | B | Edge case | Tiền chuyển sau khi QR hết hạn, nội bộ kiểm tra rồi kích hoạt đúng đơn đó → có tin hay không |
| [BNDG_128] | [BNDG_136] | P2 | B | Edge case | Charter: khách mua lại đúng lúc Job Hết hạn đang chạy → số tin, loại tin và thứ tự |
| [BNDG_129] | [BNDG_225] | P3 | B | Edge case | SĐT quốc tế không phải +84 (+65) được che thế nào trong dòng SĐT người mua |
| [BNDG_130] | [BNDG_226] | P3 | B | UI | Mattermost render Markdown có làm mất / đổi dấu `*` trong SĐT và email đã che không |
| [BNDG_131] | [BNDG_227] | P3 | B | Edge case | Đổi kỳ từ "6 tháng + 1 tháng ưu đãi" sang 12 tháng: dòng Kỳ ghi vế cũ là chuỗi đầy đủ hay "6 tháng" |
| [BNDG_132] | [BNDG_228] | P3 | B | Edge case | Kích hoạt ngày 29–31 mà tháng đích không có ngày đó: ngày hết hạn hệ thống tính và hiện trong tin |
| [BNDG_133] | [BNDG_327] | P4 | B | Performance | Đo thời gian từ "thanh toán thành công" tới màn sau thanh toán khi bot bình thường và khi Mattermost chậm |
| [BNDG_134] | [BNDG_328] | P4 | B | Performance | Đo thời gian Job gửi 25 tin và thời gian tải màn Bảng giá trong / ngoài lúc Job chạy |
| [BNDG_135] | [BNDG_329] | P4 | B | Security | Phía trình duyệt không lộ URL webhook, token, tên channel hay lý do lỗi gửi tin, kể cả khi gửi lỗi |
| [BNDG_136] | [BNDG_330] | P4 | B | Edge case | Kiểm gián tiếp cấu hình cứng: trang quản trị không có mục cấu hình bot, giờ Job ổn định qua 2 ngày |
| [BNDG_137] | [BNDG_331] | P4 | B | Edge case | Chạy lại Job cùng ngày sau khi khôi phục webhook: có gửi bù tin Hết hạn đã gửi lỗi không |
| [BNDG_138] | [BNDG_332] | P4 | B | Edge case | Giao dịch đã gửi tin lỗi, sau khôi phục cổng thanh toán gọi lại: có gửi bù tin không |
| [BNDG_139] | [BNDG_333] | P4 | B | Security | Tên Company có cặp dấu ngoặc kép bên trong: dòng `"name"` có bị vỡ cấu trúc khối Company không |
| [BNDG_140] | [BNDG_334] | P4 | B | UI | Tên Company chứa dấu sao và dấu gạch dưới: Markdown có làm đổi hiển thị tên hoặc dòng khác không |
| [BNDG_141] | [BNDG_335] | P4 | B | UI | Tên Company rất dài (120 ký tự) và tên có emoji: tin hiển thị tên thế nào |
| [BNDG_142] | [BNDG_336] | P4 | B | Edge case | Đơn tạo trước nửa đêm, kích hoạt sau nửa đêm: ngày trong Thời gian và Hết hạn lấy theo lúc nào |
| [BNDG_143] | [BNDG_337] | P4 | B | Edge case | Khách mua lại đúng lúc Job chạy và cổng thanh toán gọi lại lặp: số tin, loại tin, thứ tự |

Tóm tắt dải:

| Part | Nhóm | ID part | ID gộp | Số case |
| --- | --- | --- | --- | ---: |
| P1 | A | [BNDG_001]–[BNDG_040] | [BNDG_001]–[BNDG_040] | 40 |
| P2 | A | [BNDG_101]–[BNDG_133] | [BNDG_041]–[BNDG_073] | 33 |
| P3 | A | [BNDG_201]–[BNDG_224] | [BNDG_074]–[BNDG_097] | 24 |
| P4 | A | [BNDG_301]–[BNDG_326] | [BNDG_098]–[BNDG_123] | 26 |
| P1 | B | [BNDG_041]–[BNDG_042] | [BNDG_124]–[BNDG_125] | 2 |
| P2 | B | [BNDG_134]–[BNDG_136] | [BNDG_126]–[BNDG_128] | 3 |
| P3 | B | [BNDG_225]–[BNDG_228] | [BNDG_129]–[BNDG_132] | 4 |
| P4 | B | [BNDG_327]–[BNDG_337] | [BNDG_133]–[BNDG_143] | 11 |
| **Tổng** | | | [BNDG_001]–[BNDG_143] | **143** |

## 2. Câu hỏi tạm → Q chính thức

| Mã tạm (part) | Q chính thức | Case liên quan (ID gộp) |
| --- | --- | --- |
| Q-P1-01 | Q-22 | Nhóm A tham chiếu, không chặn (1): [BNDG_008] |
| Q-P2-01 | Q-23 | ĐO & GHI nhóm B (1): [BNDG_126] |
| Q-P2-02 | Q-24 | ĐO & GHI nhóm B (1): [BNDG_127] |
| Q-P3-01 | Q-25 | ĐO & GHI nhóm B (1): [BNDG_132] |
| Q-P4-01 | Q-26 | Nhóm A tham chiếu, không chặn (2): [BNDG_105], [BNDG_106] |
| Q-P4-02 | Q-27 | Nhóm A tham chiếu, không chặn (1): [BNDG_112] |

## 3. Company đổi tên khi gộp

| Part | Tên trong part | Tên trong file gộp | Lý do | Case (ID gộp) |
| --- | --- | --- | --- | --- |
| P3 | `C-16_b` `BNDG_16_SauSauThangCong1_b` | `C-16_c` `BNDG_16_SauSauThangCong1_c` | Trùng tên với `C-16_b` của P1 nhưng khác mục đích (P1: Gia hạn 6 + 1 so như 6 tháng; P3: Q-13 chuỗi Kỳ cũ khi đổi sang 12 tháng) — cần 2 workspace riêng, 2 link đối tác E-16 | [BNDG_131] |
| P1 | `C-16_b` `BNDG_16_SauSauThangCong1_b` | giữ nguyên | — | [BNDG_023] |
