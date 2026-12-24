# ID-MAP — APP-004 Ghi nhận link giới thiệu (GNLK): part → file gộp

> Gộp 4 part `APP-004-P1.md` … `APP-004-P4.md` (thư mục này, giữ nguyên không sửa) thành `wiki/qa/test-cases/APP-004.md` ngày 2026-12-24. Sinh bằng script `/tmp/claude-1001/s/010774706121/scratchpad/merge_GNLK/idmap.py` (cùng bảng map với `maps.py` dùng khi dựng file gộp). Quy tắc: nhóm A đánh số liên tục P1A → P2A → P3A → P4A = [GNLK_001]…[GNLK_135], nhóm B P1B → P4B = [GNLK_136]…[GNLK_169]; mọi tham chiếu chéo trong case đã đổi sang ID mới.

> **Đổi số lần 2 (2026-12-24, sau review loop 0 — `wiki/qa/reviews/REVIEW-APP-004.md` m-6, Hồng chốt):** [GNLK_127] gộp (TK-01) chuyển **nhóm B** thành [GNLK_135]; [GNLK_128]–[GNLK_135] gộp lùi một số thành [GNLK_127]–[GNLK_134]; [GNLK_001]–[GNLK_126] và [GNLK_136]–[GNLK_169] giữ nguyên. Cột "ID gộp" và mọi ID ở §1 "Case có sửa ngoài đánh số" / §2–§4 là **ID gộp lần 1**; ID đang dùng trong `APP-004.md` = cột "ID hiện hành" (§1) hoặc bảng §1b. Sinh bằng `/tmp/claude-1001/s/010774706121/scratchpad/fix_GNLK/idmap.py`.

## 1. Case: ID part → ID gộp

Tóm tắt dải: P1A [GNLK_001]–[GNLK_040] giữ nguyên · P2A 101–140 → 041–080 · P3A 201–232 → 081–112 · P4A 301–323 → 113–135 · P1B 041–048 → 136–143 · P2B 141–147 → 144–150 · P3B 233–239 → 151–157 · P4B 324–335 → 158–169.

| ID gộp | ID hiện hành (đổi số lần 2, 24/12) | ID part | Part | Nhóm | Category | Purpose |
| --- | --- | --- | --- | --- | --- | --- |
| [GNLK_001] | [GNLK_001] | [GNLK_001] | P1 | A | Positive | Mở link R-01 (chiến dịch đang chạy) trên trình duyệt sạch, chưa đăng nhập → banner người mời + ô mã tự điền khóa; Lượt mở +1, Chờ đăng ký +1 |
| [GNLK_002] | [GNLK_002] | [GNLK_002] | P1 | A | UI | Ô Mã giới thiệu tự điền từ link không gõ thêm, không dán đè được — giá trị giữ nguyên mã của link |
| [GNLK_003] | [GNLK_003] | [GNLK_003] | P1 | A | UI | Đang điền form đăng ký ngay trong lần mở link (nhập SĐT, chuyển tab Email) → ô mã vẫn tự điền và khóa, banner vẫn hiện |
| [GNLK_004] | [GNLK_004] | [GNLK_004] | P1 | A | Positive | Cùng trình duyệt mở link R-01 ba lần → Lượt mở link +3 (không lọc trùng), Chờ đăng ký chỉ +1 |
| [GNLK_005] | [GNLK_005] | [GNLK_005] | P1 | A | Positive | Lượt bấm link R-01 (thành viên đối tác N = 7) có hạn = thời điểm bấm + 168 giờ và mang chiến dịch đối tác, không phải chiến dịch mặc định |
| [GNLK_006] | [GNLK_006] | [GNLK_006] | P1 | A | Edge case | N = 1 (biên dưới có hạn): tạo xong khi lượt 23 giờ 59 phút tuổi → gắn; khi lượt 24 giờ 01 phút tuổi → không gắn |
| [GNLK_007] | [GNLK_007] | [GNLK_007] | P1 | A | Positive | Người giới thiệu thuộc chiến dịch đối tác N = 90 (R-04) → lượt hạn 90 ngày, không theo N = 30 của chiến dịch mặc định |
| [GNLK_008] | [GNLK_008] | [GNLK_008] | P1 | A | Edge case | N = 180 (biên trên): hạn = bấm + 4.320 giờ; tạo xong ở tuổi lượt 179 ngày 23:59 → gắn, 180 ngày 00:01 → không gắn |
| [GNLK_009] | [GNLK_009] | [GNLK_009] | P1 | A | Edge case | AC-08 — chiến dịch mặc định không giới hạn ngày kết thúc, N = 30: tạo xong ở tuổi lượt 29 ngày 23:59 → gắn; 30 ngày 00:01 → trang không banner, không gắn |
| [GNLK_010] | [GNLK_010] | [GNLK_010] | P1 | A | Positive | Chiến dịch đối tác có ngày kết thúc KT-A (R-15) → hạn lượt vẫn = bấm + 168 giờ, không lấy theo ngày kết thúc |
| [GNLK_011] | [GNLK_011] | [GNLK_011] | P1 | A | Positive | Chiến dịch của R-08 đã tắt: khách mở link cũ vẫn thấy banner + ô mã khóa, Lượt mở +1, lượt bấm ghi theo chiến dịch đã tắt |
| [GNLK_012] | [GNLK_012] | [GNLK_012] | P1 | A | Positive | Chiến dịch của R-10 hết hạn (ngày kết thúc T−3): link cũ vẫn ghi lượt, N = 7 lấy theo chiến dịch đã hết hạn đó |
| [GNLK_013] | [GNLK_013] | [GNLK_013] | P1 | A | Positive | R-12 bị gỡ khỏi chiến dịch đối tác → lượt bấm mới sau đó áp chiến dịch mặc định, hạn theo N = 30 |
| [GNLK_014] | [GNLK_014] | [GNLK_014] | P1 | A | Negative | Link có mã không tồn tại → trang không banner, ô mã trống gõ được, không báo lỗi, không ghi lượt, Lượt mở không đổi |
| [GNLK_015] | [GNLK_015] | [GNLK_015] | P1 | A | Negative | Link của người giới thiệu bị khóa (R-13) → không banner, ô mã trống, không ghi gì cho R-13 |
| [GNLK_016] | [GNLK_016] | [GNLK_016] | P1 | A | Negative | Đang giữ lượt còn hạn của R-01, mở link mã sai → lượt R-01 giữ nguyên; tạo xong tài khoản vẫn gắn R-01 |
| [GNLK_017] | [GNLK_017] | [GNLK_017] | P1 | A | Negative | Đang giữ lượt còn hạn của R-01, mở link của người giới thiệu bị khóa (R-13) → lượt R-01 không bị thay |
| [GNLK_018] | [GNLK_018] | [GNLK_018] | P1 | A | Negative | Trình duyệt đang đăng nhập Gopany mở link R-01 → vào thẳng ứng dụng, không ghi lượt bấm, Lượt mở không đổi |
| [GNLK_019] | [GNLK_019] | [GNLK_019] | P1 | A | Negative | Gửi link R-01 qua Zalo, Zalo tự tạo ảnh xem trước → Lượt mở, Chờ đăng ký không đổi tới khi người thật bấm |
| [GNLK_020] | [GNLK_020] | [GNLK_020] | P1 | A | Negative | Dán link R-01 vào Messenger / Facebook tạo ảnh xem trước → không ghi lượt bấm, không cộng Lượt mở, Chờ đăng ký |
| [GNLK_021] | [GNLK_021] | [GNLK_021] | P1 | A | Negative | Bot / trình thu thập trang (Dev giả lập theo E-06) mở link R-01 nhiều lần → không ghi lượt, không cộng số |
| [GNLK_022] | [GNLK_022] | [GNLK_022] | P1 | A | Negative | Hệ thống không ghi được lượt bấm (Dev giả lỗi) → trang vẫn có banner và ô mã tự điền cho lần mở này; có dòng nhật ký lỗi hệ thống |
| [GNLK_023] | [GNLK_023] | [GNLK_023] | P1 | A | Negative | Không ghi được lượt bấm, khách rời trang rồi mở lại trang đăng ký → không còn nhớ; tạo xong không gắn R-01 |
| [GNLK_024] | [GNLK_024] | [GNLK_024] | P1 | A | Positive | Không ghi được lượt bấm, khách đăng ký ngay trong lần mở đó → được gắn theo mã trên link; nguồn và quyền lợi chờ Q-03 |
| [GNLK_025] | [GNLK_025] | [GNLK_025] | P1 | A | Edge case | Lần mở link mà hệ thống không ghi được lượt bấm có cộng Lượt mở link không — chờ Q-03 |
| [GNLK_026] | [GNLK_026] | [GNLK_026] | P1 | A | Edge case | Đang giữ lượt R-02, mở link R-01 lúc hệ thống không ghi được lượt → lượt R-02 bị thay hay giữ nguyên — chờ Q-03 |
| [GNLK_027] | [GNLK_027] | [GNLK_027] | P1 | A | Positive | AC-02 — bấm link (N = 7), đóng hẳn trình duyệt, mở thẳng trang đăng ký → không banner, ô mã trống gõ được; lượt vẫn dùng để gắn |
| [GNLK_028] | [GNLK_028] | [GNLK_028] | P1 | A | Positive | Bấm link R-01 chiều ngày T, tắt máy qua đêm, sáng T+1 mở lại → lượt còn, tạo xong vẫn gắn Quay lại sau |
| [GNLK_029] | [GNLK_029] | [GNLK_029] | P1 | A | Positive | Mã được ghi trước khi khách sang Google: bấm "Đăng nhập bằng Google" rồi bỏ dở, lần mở sau tạo xong vẫn gắn |
| [GNLK_030] | [GNLK_030] | [GNLK_030] | P1 | A | Positive | Khách bấm "Gửi mã xác thực" rồi đóng trang trước khi nhập mã → lần mở sau vẫn gắn theo lượt đã ghi |
| [GNLK_031] | [GNLK_031] | [GNLK_031] | P1 | A | Negative | Bấm link trong cửa sổ ẩn danh rồi đóng cửa sổ → mất lượt: tạo xong ở cửa sổ ẩn danh mới không gắn |
| [GNLK_032] | [GNLK_032] | [GNLK_032] | P1 | A | Negative | Bấm link rồi xoá dữ liệu trang của Gopany trên trình duyệt → mất lượt: mở lại trang đăng ký, tạo xong không gắn |
| [GNLK_033] | [GNLK_033] | [GNLK_033] | P1 | A | Positive | Trình duyệt chặn lưu dữ liệu trang: đăng ký ngay trong lần mở link → vẫn gắn R-01, nguồn Qua link |
| [GNLK_034] | [GNLK_034] | [GNLK_034] | P1 | A | Negative | Trình duyệt chặn lưu dữ liệu trang: rời trang rồi mở lại trang đăng ký → tạo xong không gắn |
| [GNLK_035] | [GNLK_035] | [GNLK_035] | P1 | A | Positive | Firefox giữ lượt bấm qua đóng hẳn / mở lại trình duyệt → tạo xong gắn Quay lại sau |
| [GNLK_036] | [GNLK_036] | [GNLK_036] | P1 | A | Positive | Safari macOS giữ lượt bấm qua đóng hẳn / mở lại trình duyệt → tạo xong gắn Quay lại sau |
| [GNLK_037] | [GNLK_037] | [GNLK_037] | P1 | A | Negative | Lượt bấm nhớ theo từng trình duyệt: bấm ở BR-1, tạo xong ở BR-2 (chưa từng bấm) → không gắn |
| [GNLK_038] | [GNLK_038] | [GNLK_038] | P1 | A | UI | Ô mã tự điền: đặt con trỏ trong ô rồi bấm Backspace / Delete — mã có bị xoá không (chờ Q-01) |
| [GNLK_039] | [GNLK_039] | [GNLK_039] | P1 | A | UI | Ô mã tự điền: bôi đen rồi Cắt (Ctrl+X / chuột phải) hoặc bấm biểu tượng xoá nếu có — chờ Q-01 |
| [GNLK_040] | [GNLK_040] | [GNLK_040] | P1 | A | Edge case | Nếu ô mã tự điền xoá được: trạng thái ô sau khi xoá và tài khoản tạo xong được gắn theo gì — chờ Q-01 |
| [GNLK_041] | [GNLK_041] | [GNLK_101] | P2 | A | Positive | Bấm link R-01 rồi đăng ký ngay bằng SĐT (gửi mã, nhập mã xác thực) → gắn R-01, nguồn Qua link |
| [GNLK_042] | [GNLK_042] | [GNLK_102] | P2 | A | Positive | Bấm link R-01, đăng ký bằng email, mở hộp thư ở tab khác lấy mã rồi quay về xác thực → vẫn gắn, nguồn Qua link |
| [GNLK_043] | [GNLK_043] | [GNLK_103] | P2 | A | Positive | Bấm link R-01, bấm Đăng nhập bằng Google (lần đầu) rồi quay về → gắn R-01, nguồn Qua link |
| [GNLK_044] | [GNLK_044] | [GNLK_104] | P2 | A | Positive | Bấm link R-01, bấm Đăng nhập bằng Apple (lần đầu, email ẩn) rồi quay về → gắn R-01, nguồn Qua link |
| [GNLK_045] | [GNLK_045] | [GNLK_105] | P2 | A | Positive | Bấm link R-01, thoát hẳn trình duyệt, mở lại trang đăng ký không qua link, đăng ký SĐT trong hạn → gắn R-01, nguồn Quay lại sau |
| [GNLK_046] | [GNLK_046] | [GNLK_106] | P2 | A | Positive | Lượt R-01 còn hạn, quay lại trang đăng ký ở tab mới và đăng nhập Google lần đầu → gắn R-01, nguồn Quay lại sau (mốc = Google lần đầu xong) |
| [GNLK_047] | [GNLK_047] | [GNLK_107] | P2 | A | Edge case | [BIÊN] Quay lại sau, xác thực xong lúc H − 1 phút (trước hạn) → gắn R-01, nguồn Quay lại sau |
| [GNLK_048] | [GNLK_048] | [GNLK_108] | P2 | A | Negative | [BIÊN] Quay lại sau, xác thực xong lúc H + 1 phút (sau hạn) → tài khoản vẫn tạo, không gắn, không có câu báo |
| [GNLK_049] | [GNLK_049] | [GNLK_109] | P2 | A | Negative | [BIÊN] Mở trang đăng ký lúc H − 2 phút nhưng xác thực xong lúc H + 1 phút → không gắn, không báo (mốc là lúc xác thực xong) |
| [GNLK_050] | [GNLK_050] | [GNLK_110] | P2 | A | Edge case | [BIÊN] Bấm Đăng nhập bằng Google lúc H − 2 phút, hoàn tất Google lần đầu lúc H + 1 phút → không gắn (mốc = Google lần đầu xong) |
| [GNLK_051] | [GNLK_051] | [GNLK_111] | P2 | A | Edge case | [BIÊN] N = 1: lùi lượt R-06 còn 20 phút tới hạn, xác thực xong lúc H' − 1 phút → gắn, nguồn Quay lại sau |
| [GNLK_052] | [GNLK_052] | [GNLK_112] | P2 | A | Negative | [BIÊN] N = 1: lượt R-06 đã lùi, xác thực xong lúc H' + 1 phút → không gắn, lượt Hết hiệu lực |
| [GNLK_053] | [GNLK_053] | [GNLK_113] | P2 | A | Edge case | [BIÊN] N = 180: lùi lượt R-07 179 ngày 23 giờ 40 phút, xác thực xong lúc H' − 1 phút → gắn, nguồn Quay lại sau |
| [GNLK_054] | [GNLK_054] | [GNLK_114] | P2 | A | Negative | [BIÊN] N = 180: lượt R-07 đã lùi, xác thực xong lúc H' + 1 phút → không gắn, lượt Hết hiệu lực |
| [GNLK_055] | [GNLK_055] | [GNLK_115] | P2 | A | Negative | Bấm link R-01 trên BR-1 nhưng đăng ký ở trình duyệt khác (BR-2, không có lượt) → không gắn; lượt BR-1 vẫn Còn hạn và vẫn gắn được sau đó |
| [GNLK_056] | [GNLK_056] | [GNLK_116] | P2 | A | Negative | Bấm link R-14 (S1), Dev khóa R-14 (S2), khách quay lại đăng ký trong hạn → không gắn, không báo; lượt Hết hiệu lực |
| [GNLK_057] | [GNLK_057] | [GNLK_117] | P2 | A | Edge case | Người giới thiệu bị khóa ngay giữa lúc khách đăng ký Qua link (sau Gửi mã, trước xác thực) → không gắn, lượt Hết hiệu lực |
| [GNLK_058] | [GNLK_058] | [GNLK_118] | P2 | A | Positive | Bấm link R-01 rồi link R-02 cùng trình duyệt, quay lại đăng ký trong hạn → gắn R-02; lượt R-01 Bị thay thế; Chờ R-01 −1, R-02 +1 |
| [GNLK_059] | [GNLK_059] | [GNLK_119] | P2 | A | Edge case | Bấm lại link R-01 vào "ngày thứ 6" (N = 7) → hạn tính lại từ lần bấm mới, Chờ R-01 không đổi; đăng ký sau hạn cũ vẫn gắn |
| [GNLK_060] | [GNLK_060] | [GNLK_120] | P2 | A | Positive | Đang giữ lượt R-01, quay lại trang đăng ký tự nhập mã R-02 → gắn R-02, nguồn Nhập mã; lượt R-01 Bị thay thế |
| [GNLK_061] | [GNLK_061] | [GNLK_121] | P2 | A | Positive | Đang giữ lượt R-01, quay lại tự nhập đúng mã R-01 → gắn R-01 theo lượt, nguồn Quay lại sau (không phải Nhập mã) |
| [GNLK_062] | [GNLK_062] | [GNLK_122] | P2 | A | Edge case | Đang giữ lượt R-01, gõ mã R-02 vào ô rồi xoá trước khi đăng ký → lượt R-01 không bị thay, vẫn gắn R-01 nguồn Quay lại sau |
| [GNLK_063] | [GNLK_063] | [GNLK_123] | P2 | A | Positive | Trình duyệt không có lượt, khách tự nhập mã R-02 rồi đăng ký → gắn R-02, nguồn Nhập mã; Lượt mở và Chờ không đổi |
| [GNLK_064] | [GNLK_064] | [GNLK_124] | P2 | A | Edge case | Lượt R-01 đã quá hạn, trang đăng ký trống, khách tự nhập mã R-01 → gắn R-01 nguồn Nhập mã (không phải Quay lại sau) |
| [GNLK_065] | [GNLK_065] | [GNLK_125] | P2 | A | Edge case | Khách tự nhập mã của người giới thiệu đang bị khóa (R-13) rồi đăng ký → có gắn theo mã tự nhập không (Chờ Q-12) |
| [GNLK_066] | [GNLK_066] | [GNLK_126] | P2 | A | Positive | N = 0: bấm link R-05 rồi đăng ký ngay → gắn R-05, nguồn Qua link; Chờ đăng ký R-05 không đổi suốt luồng |
| [GNLK_067] | [GNLK_067] | [GNLK_127] | P2 | A | Negative | N = 0: bấm link R-05, đóng trang, mở lại trang đăng ký rồi đăng ký → không gắn, không báo; Chờ R-05 không đổi |
| [GNLK_068] | [GNLK_068] | [GNLK_128] | P2 | A | Positive | N = 0: bấm link R-05, đi Đăng nhập bằng Google rồi quay về → vẫn gắn, nguồn Qua link |
| [GNLK_069] | [GNLK_069] | [GNLK_129] | P2 | A | Positive | N = 0: bấm link R-05, đi Đăng nhập bằng Apple rồi quay về → vẫn gắn, nguồn Qua link |
| [GNLK_070] | [GNLK_070] | [GNLK_130] | P2 | A | Edge case | Đang giữ lượt R-01 (N = 7), bấm link R-05 (N = 0) → Chờ R-01 −1, Chờ R-05 không cộng; đăng ký ngay gắn R-05 Qua link |
| [GNLK_071] | [GNLK_071] | [GNLK_131] | P2 | A | Edge case | Đang trong lần mở từ link R-05 (N = 0), bấm link R-01 → Chờ R-01 +1, Chờ R-05 không trừ; đăng ký ngay gắn R-01 Qua link |
| [GNLK_072] | [GNLK_072] | [GNLK_132] | P2 | A | Edge case | N = 0: bấm link R-05, tải lại trang đăng ký (F5) rồi đăng ký → có còn gắn không (Chờ Q-16) |
| [GNLK_073] | [GNLK_073] | [GNLK_133] | P2 | A | Edge case | N = 0: bấm link R-05, mở tab mới cùng địa chỉ trang đăng ký, đóng tab gốc rồi đăng ký ở tab mới → có gắn không (Chờ Q-16) |
| [GNLK_074] | [GNLK_074] | [GNLK_134] | P2 | A | Edge case | N = 0: bấm link R-05, chuyển tab Email ↔ Số điện thoại trên trang đăng ký rồi đăng ký bằng email → có gắn không (Chờ Q-16) |
| [GNLK_075] | [GNLK_075] | [GNLK_135] | P2 | A | Negative | Bấm link R-01 rồi nhập SĐT đã có tài khoản (EX-01) → theo luồng đăng nhập, không gắn R-01 |
| [GNLK_076] | [GNLK_076] | [GNLK_136] | P2 | A | Negative | Bấm link R-01 rồi nhập email đã có tài khoản (EX-02) → theo luồng đăng nhập, không gắn R-01 |
| [GNLK_077] | [GNLK_077] | [GNLK_137] | P2 | A | Negative | Bấm link R-01 rồi Đăng nhập bằng Google đã có tài khoản (EX-03) → vào thẳng tài khoản cũ, không gắn R-01 |
| [GNLK_078] | [GNLK_078] | [GNLK_138] | P2 | A | Negative | Bấm link R-01 rồi Đăng nhập bằng Apple đã có tài khoản (EX-04) → vào thẳng tài khoản cũ, không gắn R-01 |
| [GNLK_079] | [GNLK_079] | [GNLK_139] | P2 | A | Security | Tài khoản vừa gắn R-01 (Qua link), sau đó mở link R-02 và đăng nhập lại cùng SĐT qua trang đăng ký → vẫn gắn R-01, R-02 không cộng |
| [GNLK_080] | [GNLK_080] | [GNLK_140] | P2 | A | Positive | Tạo xong và được gắn (Quay lại sau) → không toast; R-02 thấy Đã đăng ký +1 đúng nguồn, Chờ đăng ký −1 |
| [GNLK_081] | [GNLK_081] | [GNLK_201] | P3 | A | Positive | Khách qua link R-01 khi chiến dịch của lượt đang chạy → tài khoản có quyền lợi, trang chọn gói có giảm giá giới thiệu |
| [GNLK_082] | [GNLK_082] | [GNLK_202] | P3 | A | Edge case | Quay lại sau, xác thực xong lúc H − 1 phút, chiến dịch của lượt vẫn chạy → có quyền lợi (vế quyền lợi của AC-03) |
| [GNLK_083] | [GNLK_083] | [GNLK_203] | P3 | A | Negative | Lượt của chiến dịch mặc định N = 30 còn hạn, quản trị viên thay mặc định mới N = 7, khách quay lại ngày thứ 20 → gắn để theo dõi, không quyền lợi, hạn lượt không đổi |
| [GNLK_084] | [GNLK_084] | [GNLK_204] | P3 | A | Negative | Bấm link khi chiến dịch đối tác còn chạy, chiến dịch hết hạn trước lúc khách quay lại đăng ký trong hạn → gắn, không quyền lợi |
| [GNLK_085] | [GNLK_085] | [GNLK_205] | P3 | A | Negative | Mở link cũ của R-08 (chiến dịch đối tác đã tắt từ trước) rồi đăng ký ngay → vẫn gắn để theo dõi, không quyền lợi, số liệu của R-08 vẫn cộng |
| [GNLK_086] | [GNLK_086] | [GNLK_206] | P3 | A | Negative | R-12 bị gỡ khỏi chiến dịch đối tác sau khi khách bấm link, khách quay lại đăng ký trong hạn → gắn theo chiến dịch của lượt, không quyền lợi |
| [GNLK_087] | [GNLK_087] | [GNLK_207] | P3 | A | Negative | Chiến dịch của lượt còn chạy lúc bấm nhưng bị tắt trước lúc khách quay lại đăng ký → gắn, không quyền lợi, khách không thấy gì khác (nhánh 7a) |
| [GNLK_088] | [GNLK_088] | [GNLK_208] | P3 | A | Edge case | Tài khoản gắn có quyền lợi lúc chiến dịch còn chạy giữ nguyên cờ Có sau khi chiến dịch bị tắt và sau Job (xét một lần lúc tạo xong) |
| [GNLK_089] | [GNLK_089] | [GNLK_209] | P3 | A | Negative | Tạo xong và được gắn — có hay không có quyền lợi — khách đều không thấy câu báo nào |
| [GNLK_090] | [GNLK_090] | [GNLK_210] | P3 | A | Edge case | Khách không có lượt bấm tự nhập mã của R-08 (chiến dịch đã tắt) → quyền lợi theo cơ chế nhập mã hiện có chưa chốt |
| [GNLK_091] | [GNLK_091] | [GNLK_211] | P3 | A | Edge case | Khách không có lượt bấm tự nhập mã của R-11 sau khi chiến dịch đối tác hết hạn → quyền lợi theo cơ chế nhập mã hiện có chưa chốt |
| [GNLK_092] | [GNLK_092] | [GNLK_212] | P3 | A | Positive | Chiến dịch đối tác của R-15 có ngày kết thúc KT-A → nhãn "Đang diễn ra · Kết thúc ‹KT-A›" cạnh nhãn trạng thái, theo chiến dịch áp chứ không theo mặc định |
| [GNLK_093] | [GNLK_093] | [GNLK_213] | P3 | A | Positive | Chiến dịch không giới hạn ngày kết thúc (đối tác của R-01, mặc định của R-03) → "Đang diễn ra · Không giới hạn" |
| [GNLK_094] | [GNLK_094] | [GNLK_214] | P3 | A | Positive | Chiến dịch của R-08 đã tắt ngày T−1 → "Đã kết thúc ‹T−1›", năm thẻ vẫn hiện số, không có Link / Mã để chia sẻ |
| [GNLK_095] | [GNLK_095] | [GNLK_215] | P3 | A | Positive | Chiến dịch của R-10 hết hạn ngày T−3 (chưa bị tắt) → "Đã kết thúc ‹T−3›", số liệu vẫn hiện, không có Link / Mã |
| [GNLK_096] | [GNLK_096] | [GNLK_216] | P3 | A | Edge case | Máy người giới thiệu đặt múi giờ khác GMT+7 → nhãn hạn vẫn hiện đúng ngày theo giờ Việt Nam |
| [GNLK_097] | [GNLK_097] | [GNLK_217] | P3 | A | Edge case | Chiến dịch có cả ngày tắt và ngày kết thúc → nhãn "Đã kết thúc" lấy ngày tới trước |
| [GNLK_098] | [GNLK_098] | [GNLK_218] | P3 | A | Positive | Một trình duyệt mở link 3 lần, trình duyệt khác mở 1 lần, chưa ai đăng ký → Lượt mở link 4, Chờ đăng ký 2 (người giới thiệu sạch R-21) |
| [GNLK_099] | [GNLK_099] | [GNLK_219] | P3 | A | Edge case | Một trong hai trình duyệt của AC-31 quá hạn, sau Job → Chờ đăng ký 1, Lượt mở link vẫn 4; Job chạy lại không trừ lần hai |
| [GNLK_100] | [GNLK_100] | [GNLK_220] | P3 | A | Positive | 3 người đăng ký ngay qua link, 2 người quay lại sau, 1 người tự nhập mã → Đã đăng ký 6 và dòng "Qua link 3 · Quay lại sau 2 · Nhập mã 1" (người giới thiệu sạch R-22) |
| [GNLK_101] | [GNLK_101] | [GNLK_221] | P3 | A | Edge case | Lượt bấm của chiến dịch N = 0 không đếm vào Chờ đăng ký (người giới thiệu sạch R-24), Lượt mở link vẫn cộng |
| [GNLK_102] | [GNLK_102] | [GNLK_222] | P3 | A | Edge case | Chờ đăng ký là số ước tính: lượt của cửa sổ ẩn danh đã đóng và trình duyệt đã xoá dữ liệu vẫn được đếm tới hết hạn |
| [GNLK_103] | [GNLK_103] | [GNLK_223] | P3 | A | Positive | Số liệu lấy mới mỗi lần mở màn Giới thiệu bạn bè |
| [GNLK_104] | [GNLK_104] | [GNLK_224] | P3 | A | Positive | Người giới thiệu chưa có ai mở link → mọi thẻ hiện 0, dòng nguồn "Qua link 0 · Quay lại sau 0 · Nhập mã 0" (người giới thiệu sạch R-23) |
| [GNLK_105] | [GNLK_105] | [GNLK_225] | P3 | A | UI | Hàng năm thẻ đúng thứ tự, thẻ mới "Chờ đăng ký" đứng ngay sau "Lượt mở link", thẻ Đã đăng ký có dòng nguồn |
| [GNLK_106] | [GNLK_106] | [GNLK_226] | P3 | A | UI | Rê chuột lên biểu tượng gợi ý của ba thẻ → tooltip đúng nguyên văn câu 10D |
| [GNLK_107] | [GNLK_107] | [GNLK_227] | P3 | A | UI | Đang tải màn Giới thiệu bạn bè → thẻ chiến dịch và hàng thẻ số liệu hiện khung xương, tải xong mới hiện nhãn hạn và số |
| [GNLK_108] | [GNLK_108] | [GNLK_228] | P3 | A | Negative | Giới thiệu bạn bè không tải được số liệu → hàng thẻ được thay bằng câu lỗi đúng chữ và nút Thử lại |
| [GNLK_109] | [GNLK_109] | [GNLK_229] | P3 | A | Positive | Lỗi tải đã hết, bấm Thử lại → màn tải lại và hiện đủ năm thẻ số liệu, không cần tải lại trang |
| [GNLK_110] | [GNLK_110] | [GNLK_230] | P3 | A | Edge case | Bấm Thử lại khi lỗi tải vẫn còn → màn lại hiện câu lỗi và nút Thử lại, không hiện số |
| [GNLK_111] | [GNLK_111] | [GNLK_231] | P3 | A | Positive | Người giới thiệu bị khóa khi lượt còn hạn → sau Job lượt chuyển Hết hiệu lực dù chưa tới hạn |
| [GNLK_112] | [GNLK_112] | [GNLK_232] | P3 | A | Negative | Chiến dịch đã tắt / đã hết hạn không làm Job chuyển lượt Còn hạn sang Hết hiệu lực; lượt đó vẫn được đếm Chờ đăng ký |
| [GNLK_113] | [GNLK_113] | [GNLK_301] | P4 | A | Security | A và B mở màn cùng lúc, lượt bấm vào link A chỉ đổi số của A, lượt bấm vào link B chỉ đổi số của B |
| [GNLK_114] | [GNLK_114] | [GNLK_302] | P4 | A | Security | A thử các đường xem số của B (đổi định danh trên đường dẫn, mở link B khi đang đăng nhập, gửi lại yêu cầu tải số liệu đã sửa) vẫn không thấy số của B |
| [GNLK_115] | [GNLK_115] | [GNLK_303] | P4 | A | Security | A đăng xuất rồi B đăng nhập trên cùng trình duyệt: Back / mở lại đường dẫn cũ không hiện số của A, B chỉ thấy số của B |
| [GNLK_116] | [GNLK_116] | [GNLK_304] | P4 | A | Security | Phản hồi mạng và DOM màn Giới thiệu bạn bè của A không chứa mã, tên, công ty của B |
| [GNLK_117] | [GNLK_117] | [GNLK_305] | P4 | A | Security | Đồng nghiệp cùng công ty với A cũng là người giới thiệu: mỗi người chỉ thấy số của chính mình, không gộp theo công ty |
| [GNLK_118] | [GNLK_118] | [GNLK_306] | P4 | A | Security | Hai người chưa đăng ký đã nhập SĐT / email ở trang đăng ký: màn Giới thiệu bạn bè của A chỉ tăng số đếm, không hiện SĐT, email, IP, trình duyệt |
| [GNLK_119] | [GNLK_119] | [GNLK_307] | P4 | A | Security | Phản hồi mạng và DOM màn Giới thiệu bạn bè không chứa SĐT, email, IP, chuỗi trình duyệt của người chưa đăng ký |
| [GNLK_120] | [GNLK_120] | [GNLK_308] | P4 | A | Negative | Gửi thẳng yêu cầu gắn R-01 cho tài khoản đã có EX-01 (chưa có người giới thiệu) bị từ chối, tài khoản không đổi, có dòng nhật ký |
| [GNLK_121] | [GNLK_121] | [GNLK_309] | P4 | A | Negative | Tài khoản đã gắn R-01 nhận yêu cầu gắn trực tiếp sang R-02 bị từ chối, vẫn thuộc R-01, số của R-01 và R-02 không đổi |
| [GNLK_122] | [GNLK_122] | [GNLK_310] | P4 | A | Negative | Đang tạo tài khoản mới qua link R-01 thì gửi thẳng yêu cầu gắn R-01 cho tài khoản khác (EX-02) kèm thông tin lượt bấm: EX-02 bị từ chối, chỉ tài khoản vừa tạo được gắn |
| [GNLK_123] | [GNLK_123] | [GNLK_311] | P4 | A | Negative | Tài khoản đã gắn R-01 đăng xuất, mở link R-02 rồi "đăng ký" lại bằng chính SĐT đó: đi luồng đăng nhập, vẫn thuộc R-01, Đã đăng ký của R-02 không đổi |
| [GNLK_124] | [GNLK_124] | [GNLK_312] | P4 | A | Positive | Trình duyệt chưa có phiên nào mở link R-01 thì trang đăng ký hiện ngay, không đòi đăng nhập hay quyền nào |
| [GNLK_125] | [GNLK_125] | [GNLK_313] | P4 | A | Security | Chưa đăng nhập mở thẳng đường dẫn Giới thiệu bạn bè thì về trang đăng nhập, không lộ số liệu; đăng nhập R-01 xong mới thấy số của A |
| [GNLK_126] | [GNLK_126] | [GNLK_314] | P4 | A | Negative | Có lượt bấm và lượt chờ mới thì người giới thiệu không nhận thông báo đẩy nào; số liệu chỉ thấy khi mở Giới thiệu bạn bè |
| [GNLK_127] | [GNLK_135] **→ nhóm B** | [GNLK_315] | P4 | A | Positive | APP-004 trên Dev phát hành cùng bản với ADM-010 và không sau APP-002 |
| [GNLK_128] | [GNLK_127] (lùi 1) | [GNLK_316] | P4 | A | Positive | Chiến dịch cũ CD-01 (30 ngày) và CB-DD01 (90 ngày) giữ N sau triển khai; lượt bấm mới tính hạn đúng N đó |
| [GNLK_129] | [GNLK_128] (lùi 1) | [GNLK_317] | P4 | A | Positive | Tài khoản gắn trước bản sửa vẫn vào tổng Đã đăng ký nhưng không hiện ở dòng nguồn; tài khoản mới gắn sau đó cộng cả tổng lẫn nguồn |
| [GNLK_130] | [GNLK_129] (lùi 1) | [GNLK_318] | P4 | A | Edge case | Lượt bấm ghi trước bản sửa còn trên trình duyệt: hạn tính theo N lúc bấm, quay lại đăng ký trong hạn có được gắn không |
| [GNLK_131] | [GNLK_130] (lùi 1) | [GNLK_319] | P4 | A | Edge case | Dev quay lại bản cũ rồi triển khai lại: lượt bấm Còn hạn đã ghi vẫn giữ nguyên và vẫn dùng để gắn |
| [GNLK_132] | [GNLK_131] (lùi 1) | [GNLK_320] | P4 | A | UI | Lần đầu mở link chỉ có thông báo cookie hiện có của Gopany, không có thông báo riêng về ghi nhận link; Giới thiệu bạn bè không có thông báo giới thiệu tính năng mới |
| [GNLK_133] | [GNLK_132] (lùi 1) | [GNLK_321] | P4 | A | Positive | Hệ thống ghi sự kiện theo dõi cho lượt bấm, lượt Bị thay thế (kèm lý do) và lần gắn |
| [GNLK_134] | [GNLK_133] (lùi 1) | [GNLK_322] | P4 | A | Positive | Hệ thống ghi sự kiện lượt Hết hiệu lực (kèm lý do) và lần mở bị bỏ qua vì máy tự động |
| [GNLK_135] | [GNLK_134] (lùi 1) | [GNLK_323] | P4 | A | Positive | Lượt bấm mới chỉ đổi Lượt mở link và Chờ đăng ký; Hợp lệ, Lượt reset còn lại, phần thưởng / hoa hồng, link và mã, Bạn bè đã mời giữ nguyên |
| [GNLK_136] | [GNLK_136] | [GNLK_041] | P1 | B | Edge case | Lượt bấm giữ ≥ 8 ngày thật trên Safari macOS và Firefox (bấm ở S-PRE T−8, không mở lại tới S5) — trình duyệt có tự xoá sớm không |
| [GNLK_137] | [GNLK_137] | [GNLK_042] | P1 | B | Edge case | Edge và trình duyệt web trên điện thoại (Safari iOS / Chrome Android) giữ lượt bấm qua đóng / mở lại |
| [GNLK_138] | [GNLK_138] | [GNLK_043] | P1 | B | Edge case | Người thật bấm link R-01 trong Zalo, link mở bằng trình duyệt trong app Zalo (webview) → có bị coi là máy tự động không |
| [GNLK_139] | [GNLK_139] | [GNLK_044] | P1 | B | Edge case | Máy tự động mở link có mã sai (hai nhánh 2e và 2c giao nhau) — hệ thống kiểm nhánh nào trước, có ghi gì không |
| [GNLK_140] | [GNLK_140] | [GNLK_045] | P1 | B | Security | Banner trên trang đăng ký công khai chỉ lộ tên, công ty, mã của người giới thiệu — không lộ SĐT / email của họ (cả trên màn và trong mã trang / Network) |
| [GNLK_141] | [GNLK_141] | [GNLK_046] | P1 | B | Edge case | Người giới thiệu chưa từng thuộc chiến dịch nào (R-16): có link để chia sẻ không, nếu có thì mở link có ghi lượt và hạn lấy theo đâu |
| [GNLK_142] | [GNLK_142] | [GNLK_047] | P1 | B | Edge case | Trình duyệt từng đăng nhập tài khoản có sẵn (nay đã đăng xuất) mở link R-01 — có ghi lượt bấm không |
| [GNLK_143] | [GNLK_143] | [GNLK_048] | P1 | B | Edge case | Mã trên link viết thường (khác hoa / thường so với mã thật) — được coi là mã đúng hay mã sai |
| [GNLK_144] | [GNLK_144] | [GNLK_141] | P2 | B | Edge case | Người giới thiệu bị khóa rồi mở khóa khi khách còn trong hạn: lượt chuyển Hết hiệu lực lúc nào, mở khóa có hồi lượt, khách đăng ký sau có gắn |
| [GNLK_145] | [GNLK_145] | [GNLK_142] | P2 | B | Edge case | N = 0: bấm link R-05, sang trang Đăng nhập rồi bấm Back của trình duyệt về trang đăng ký và đăng ký → ghi có gắn không |
| [GNLK_146] | [GNLK_146] | [GNLK_143] | P2 | B | Edge case | Không có lượt, tự gõ mã R-02 rồi bấm Đăng nhập bằng Google lần đầu → ghi mã tự gõ có được giữ qua bước Google không |
| [GNLK_147] | [GNLK_147] | [GNLK_144] | P2 | B | Edge case | Đang giữ lượt R-01, gõ một mã không tồn tại vào ô Mã giới thiệu rồi đăng ký → ghi phản hồi của ô và tài khoản gắn ai |
| [GNLK_148] | [GNLK_148] | [GNLK_145] | P2 | B | Edge case | [BIÊN] Xác thực xong đúng phút hạn H (Tx trong phút H) → ghi có gắn hay không |
| [GNLK_149] | [GNLK_149] | [GNLK_146] | P2 | B | Edge case | Tab mở từ link R-01 vẫn còn, khách mở tab khác cùng trình duyệt vào trang đăng ký (không qua link) và đăng ký → ghi nguồn Qua link hay Quay lại sau |
| [GNLK_150] | [GNLK_150] | [GNLK_147] | P2 | B | Edge case | Trình duyệt chưa đăng nhập bấm link R-01, rồi đăng nhập tài khoản đã có (EX-01) qua trang đăng ký và đăng xuất → ghi số phận lượt bấm và việc gắn cho tài khoản mới tạo sau đó |
| [GNLK_151] | [GNLK_151] | [GNLK_233] | P3 | B | Edge case | Lượt đã quá hạn nhưng Job chưa chạy → Chờ đăng ký hiện bao nhiêu, lượt ở trạng thái nào |
| [GNLK_152] | [GNLK_152] | [GNLK_234] | P3 | B | Edge case | Chiến dịch có ngày kết thúc đúng hôm nay → nhãn hạn và quyền lợi của tài khoản tạo xong trong ngày |
| [GNLK_153] | [GNLK_153] | [GNLK_235] | P3 | B | Edge case | Người giới thiệu bị khóa: lượt chuyển Hết hiệu lực tức thời hay chờ Job; mở khóa lại thì lượt và Chờ đăng ký ra sao |
| [GNLK_154] | [GNLK_154] | [GNLK_236] | P3 | B | Edge case | Người giới thiệu chưa từng thuộc chiến dịch nào → màn Giới thiệu bạn bè hiện gì |
| [GNLK_155] | [GNLK_155] | [GNLK_237] | P3 | B | Edge case | Tài khoản đã gắn có quyền lợi, chiến dịch tắt sau đó → trang chọn gói còn giảm giá giới thiệu cho đơn mua lần đầu không |
| [GNLK_156] | [GNLK_156] | [GNLK_238] | P3 | B | Edge case | Người giới thiệu đã bị gỡ khỏi chiến dịch đối tác, khách mới bấm link (áp chiến dịch mặc định) rồi đăng ký → có quyền lợi không |
| [GNLK_157] | [GNLK_157] | [GNLK_239] | P3 | B | Edge case | Lỗi tải cả phần chiến dịch lẫn số liệu → màn hiện gì, Thử lại khôi phục được phần nào |
| [GNLK_158] | [GNLK_158] | [GNLK_324] | P4 | B | UI | Biểu tượng gợi ý của 3 thẻ dùng được bằng bàn phím và trình đọc màn hình |
| [GNLK_159] | [GNLK_159] | [GNLK_325] | P4 | B | UI | Ô Mã giới thiệu tự điền và khóa nhận biết được là "chỉ đọc" không chỉ nhờ màu xám |
| [GNLK_160] | [GNLK_160] | [GNLK_326] | P4 | B | UI | Nhãn hạn "Đang diễn ra" / "Đã kết thúc" và dải lỗi tải phân biệt được không chỉ nhờ màu xanh / xám / đỏ |
| [GNLK_161] | [GNLK_161] | [GNLK_327] | P4 | B | UI | Dải lỗi "Không tải được số liệu giới thiệu" được trình đọc màn hình báo và nút Thử lại dùng được bằng bàn phím |
| [GNLK_162] | [GNLK_162] | [GNLK_328] | P4 | B | Performance | Đo thời gian từ lúc mở link tới khi trang đăng ký hiện ô Mã giới thiệu tự điền |
| [GNLK_163] | [GNLK_163] | [GNLK_329] | P4 | B | Performance | Đo thời gian mở màn Giới thiệu bạn bè tới khi hiện đủ hạn chiến dịch và 5 thẻ |
| [GNLK_164] | [GNLK_164] | [GNLK_330] | P4 | B | Security | Dò mã: link mã sai và link của người giới thiệu bị khóa có phân biệt được ở tầng mạng không |
| [GNLK_165] | [GNLK_165] | [GNLK_331] | P4 | B | Security | Tên hiển thị / công ty người giới thiệu có ký tự lạ, chuỗi giống thẻ, rất dài: banner có vỡ hoặc thực thi nội dung không |
| [GNLK_166] | [GNLK_166] | [GNLK_332] | P4 | B | Edge case | Tài khoản mới tạo chưa tới 7 ngày, chưa có người giới thiệu: gửi thẳng yêu cầu gắn bị từ chối hay được nhận qua cơ chế nhập mã hiện có |
| [GNLK_167] | [GNLK_167] | [GNLK_333] | P4 | B | Edge case | Hai tab cùng trình duyệt mở link A rồi link B gần nhau, đăng ký ở tab A còn banner A: gắn ai, nguồn gì |
| [GNLK_168] | [GNLK_168] | [GNLK_334] | P4 | B | Edge case | Biến thể link: mã đổi chữ hoa / thường, thêm dấu gạch chéo cuối, thêm tham số sau mã, ký tự mã hoá trên đường dẫn |
| [GNLK_169] | [GNLK_169] | [GNLK_335] | P4 | B | Positive | Đăng ký và đăng nhập 4 phương thức không qua link vẫn như bản trước khi bật APP-004 |

### 1b. Đổi số lần 2 (24/12, sau review loop 0)

| ID gộp (lần 1) | ID hiện hành | Nhóm | Lý do |
| --- | --- | --- | --- |
| [GNLK_127] | **[GNLK_135]** | A → **B** | TK-01 thứ tự phát hành là sự kiện quy trình, bước 2 kiểm ô ADM-010 (ngoài phạm vi), bước 3 trùng [GNLK_005] — chuyển nhóm B, Trace "TK-01 (liên quan)", Expected ĐO & GHI, "KHÔNG tính phủ" (review m-6) |
| [GNLK_128] | [GNLK_127] | A | Lùi một số do [GNLK_127] chuyển nhóm B (nội dung giữ; [GNLK_127] mới = [GNLK_128] cũ có thêm E-03 ở "Chặn thực thi" — review m-8) |
| [GNLK_129] | [GNLK_128] | A | Lùi một số do [GNLK_127] chuyển nhóm B |
| [GNLK_130] | [GNLK_129] | A | Lùi một số do [GNLK_127] chuyển nhóm B |
| [GNLK_131] | [GNLK_130] | A | Lùi một số do [GNLK_127] chuyển nhóm B |
| [GNLK_132] | [GNLK_131] | A | Lùi một số do [GNLK_127] chuyển nhóm B |
| [GNLK_133] | [GNLK_132] | A | Lùi một số do [GNLK_127] chuyển nhóm B |
| [GNLK_134] | [GNLK_133] | A | Lùi một số do [GNLK_127] chuyển nhóm B |
| [GNLK_135] | [GNLK_134] | A | Lùi một số do [GNLK_127] chuyển nhóm B |
| [GNLK_136]–[GNLK_169] | giữ nguyên | B | — |

Hệ quả phủ: TK-01 không còn case nhóm A (chỉ nhóm B [GNLK_135]) → ma trận "Chưa phủ nhóm A" thêm TK-01; acCoverage không đổi (TK-01 không phải AC).

### Case có sửa ngoài đánh số (không đổi nội dung kiểm thử)

| ID gộp (ID part) | Sửa |
| --- | --- |
| [GNLK_131] (P4 [GNLK_319]) | Ghi hook đề xuất **E-16** ở Precondition và Note (part gốc ghi "chưa có trong bảng E-xx TP §3.2" / "chưa có mã E-xx — orchestrator bổ sung") |
| [GNLK_011], [GNLK_012] (P1, cùng số) | Thêm Note "❓ Cần chốt: Q-25" — ảnh hưởng chéo từ Q-P3-01: nếu áp lại N = 30 cho lượt bị thay thế thì H = Tb + 720 giờ |
| [GNLK_118], [GNLK_119], [GNLK_123], [GNLK_113], [GNLK_114], [GNLK_117], [GNLK_128], [GNLK_134], [GNLK_162] (P4 306, 307, 311, 301, 302, 305, 316, 322, 328) · [GNLK_137] (P1 042) · [GNLK_083], [GNLK_101], [GNLK_102] (P3 203, 221, 222) | Thêm Note "Lịch (file gộp): …" ghi slot / thứ tự chạy sau khi xử lý xung đột trình duyệt (xem APP-004.md mục "Xung đột lịch đã xử lý khi gộp") |

## 2. Câu hỏi tạm → Q mới

| Q tạm (part) | Q mới | Ghi chú |
| --- | --- | --- |
| Q-P1-01 | Q-19 | **Gộp** với Q-P4-02 — cùng một câu hỏi |
| Q-P4-02 | Q-19 | **Gộp** vào Q-19 (cùng câu với Q-P1-01) |
| Q-P1-02 | Q-20 |  |
| Q-P2-01 | Q-21 |  |
| Q-P2-02 | Q-22 |  |
| Q-P2-03 | Q-23 |  |
| Q-P2-04 | Q-24 |  |
| Q-P3-01 | Q-25 | Ảnh hưởng 6 case ❓ ở P3 và hệ quả chéo lên P1 [GNLK_011]/[GNLK_012] (N lượt R-08/R-10 thành 30) |
| Q-P4-01 | Q-26 |  |

Nội dung, căn cứ dòng, case bị ảnh hưởng và mặc định đang áp của Q-19…Q-26: xem APP-004.md mục "Chi tiết Q mới (Q-19…Q-26)". Q-01…Q-18 giữ nguyên số INTAKE.

## 3. Định danh NEW-* → định danh mới

Giá trị: NEW-Snnn = `0913100nnn`, NEW-Ennn = `gnlk.new.nnn@testmail.gopany.test`, NEW-Gnn = `gnlk.gg.nn@gmail.com`, NEW-Ann = Apple ID thứ nn của kho TP §3.4. Chuỗi SĐT / email / Google trong Data đã đổi theo cùng bảng.

### Part P1

| Loại | Part gốc | File gộp |
| --- | --- | --- |
| S | NEW-S001 | NEW-S001 | (giữ nguyên)
| S | NEW-S002 | NEW-S002 | (giữ nguyên)
| S | NEW-S003 | NEW-S003 | (giữ nguyên)
| S | NEW-S004 | NEW-S004 | (giữ nguyên)
| S | NEW-S005 | NEW-S005 | (giữ nguyên)
| S | NEW-S006 | NEW-S006 | (giữ nguyên)
| S | NEW-S007 | NEW-S007 | (giữ nguyên)
| S | NEW-S008 | NEW-S008 | (giữ nguyên)
| S | NEW-S009 | NEW-S009 | (giữ nguyên)
| S | NEW-S010 | NEW-S010 | (giữ nguyên)
| S | NEW-S011 | NEW-S011 | (giữ nguyên)
| S | NEW-S012 | NEW-S012 | (giữ nguyên)
| S | NEW-S013 | NEW-S013 | (giữ nguyên)
| S | NEW-S014 | NEW-S014 | (giữ nguyên)
| S | NEW-S015 | NEW-S015 | (giữ nguyên)
| S | NEW-S016 | NEW-S016 | (giữ nguyên)
| S | NEW-S017 | NEW-S017 | (giữ nguyên)
| S | NEW-S018 | NEW-S018 | (giữ nguyên)
| S | NEW-S019 | NEW-S019 | (giữ nguyên)
| S | NEW-S020 | NEW-S020 | (giữ nguyên)
| S | NEW-S021 | NEW-S021 | (giữ nguyên)
| S | NEW-S022 | NEW-S022 | (giữ nguyên)
| S | NEW-S023 | NEW-S023 | (giữ nguyên)
| S | NEW-S024 | NEW-S024 | (giữ nguyên)
| S | NEW-S025 | NEW-S025 | (giữ nguyên)
| S | NEW-S026 | NEW-S026 | (giữ nguyên)
| E | NEW-E001 | NEW-E001 | (giữ nguyên)
| E | NEW-E002 | NEW-E002 | (giữ nguyên)
| E | NEW-E003 | NEW-E003 | (giữ nguyên)
| E | NEW-E004 | NEW-E004 | (giữ nguyên)
| E | NEW-E005 | NEW-E005 | (giữ nguyên)

### Part P2

| Loại | Part gốc | File gộp |
| --- | --- | --- |
| S | NEW-S001 | NEW-S027 |
| S | NEW-S002 | NEW-S028 |
| S | NEW-S003 | NEW-S029 |
| S | NEW-S004 | NEW-S030 |
| S | NEW-S005 | NEW-S031 |
| S | NEW-S006 | NEW-S032 |
| S | NEW-S007 | NEW-S033 |
| S | NEW-S008 | NEW-S034 |
| S | NEW-S009 | NEW-S035 |
| S | NEW-S010 | NEW-S036 |
| S | NEW-S011 | NEW-S037 |
| S | NEW-S012 | NEW-S038 |
| S | NEW-S013 | NEW-S039 |
| S | NEW-S014 | NEW-S040 |
| S | NEW-S015 | NEW-S041 |
| S | NEW-S016 | NEW-S042 |
| S | NEW-S017 | NEW-S043 |
| S | NEW-S018 | NEW-S044 |
| S | NEW-S019 | NEW-S045 |
| S | NEW-S020 | NEW-S046 |
| S | NEW-S022 | NEW-S047 |
| S | NEW-S023 | NEW-S048 |
| S | NEW-S024 | NEW-S049 |
| S | NEW-S025 | NEW-S050 |
| S | NEW-S026 | NEW-S051 |
| S | NEW-S027 | NEW-S052 |
| S | NEW-S028 | NEW-S053 |
| S | NEW-S029 | NEW-S054 |
| S | NEW-S030 | NEW-S055 |
| S | NEW-S031 | NEW-S056 |
| S | NEW-S032 | NEW-S057 |
| S | NEW-S033 | NEW-S058 |
| S | NEW-S034 | NEW-S059 |
| S | NEW-S035 | NEW-S060 |
| S | NEW-S036 | NEW-S061 |
| S | NEW-S037 | NEW-S062 |
| S | NEW-S038 | NEW-S063 |
| S | NEW-S039 | NEW-S064 |
| S | NEW-S040 | NEW-S065 |
| S | NEW-S041 | NEW-S066 |
| S | NEW-S042 | NEW-S067 |
| S | NEW-S043 | NEW-S068 |
| S | NEW-S044 | NEW-S069 |
| S | NEW-S045 | NEW-S070 |
| E | NEW-E001 | NEW-E006 |
| E | NEW-E002 | NEW-E007 |
| E | NEW-E003 | NEW-E008 |
| E | NEW-E004 | NEW-E009 |
| E | NEW-E005 | NEW-E010 |
| G | NEW-G01 | NEW-G01 |
| G | NEW-G02 | NEW-G02 |
| G | NEW-G03 | NEW-G03 |
| G | NEW-G04 | NEW-G04 |
| G | NEW-G05 | NEW-G05 |
| A | NEW-A01 | NEW-A01 |
| A | NEW-A02 | NEW-A02 |

P2 không dùng NEW-S021 ở part gốc nên dải bỏ qua số này.

### Part P3

| Loại | Part gốc | File gộp |
| --- | --- | --- |
| S | NEW-S040 | NEW-S071 |
| S | NEW-S041 | NEW-S072 |
| S | NEW-S042 | NEW-S073 |
| S | NEW-S043 | NEW-S074 |
| S | NEW-S044 | NEW-S075 |
| S | NEW-S045 | NEW-S076 |
| S | NEW-S046 | NEW-S077 |
| S | NEW-S047 | NEW-S078 |
| S | NEW-S048 | NEW-S079 |
| S | NEW-S049 | NEW-S080 |
| S | NEW-S050 | NEW-S081 |
| S | NEW-S051 | NEW-S082 |
| S | NEW-S052 | NEW-S083 |
| S | NEW-S053 | NEW-S084 |
| S | NEW-S054 | NEW-S085 |
| S | NEW-S055 | NEW-S086 |
| S | NEW-S056 | NEW-S087 |
| S | NEW-S057 | NEW-S088 |
| S | NEW-S058 | NEW-S089 |
| S | NEW-S059 | NEW-S090 |
| S | NEW-S060 | NEW-S091 |
| E | NEW-E036 | NEW-E011 |

### Part P4

| Loại | Part gốc | File gộp |
| --- | --- | --- |
| S | NEW-S051 | NEW-S092 |
| S | NEW-S052 | NEW-S093 |
| S | NEW-S053 | NEW-S094 |
| S | NEW-S054 | NEW-S095 |
| S | NEW-S055 | NEW-S096 |
| S | NEW-S056 | NEW-S097 |
| S | NEW-S057 | NEW-S098 |
| S | NEW-S058 | NEW-S099 |
| S | NEW-S059 | NEW-S100 |
| S | NEW-S060 | NEW-S101 |
| E | NEW-E040 | NEW-E012 |
| G | NEW-G12 | NEW-G06 |
| A | NEW-A06 | NEW-A03 |

Tổng cần: NEW-S 101 (kho TP §3.4 có 60 → thiếu 41), NEW-E 12, NEW-G 6, NEW-A 3. Dùng lại có chủ đích: NEW-E001 ([GNLK_003] chỉ gõ, [GNLK_023]); NEW-S079 ([GNLK_088] → [GNLK_155]); NEW-S092 ([GNLK_120] → [GNLK_121], [GNLK_123]).

## 4. Seed đổi tên

| Tên ở part gốc | Tên ở file gộp | Ghi chú |
| --- | --- | --- |
| BR-15 (P1, P2) · BR-RX (P3) | **BR-15** | Hợp nhất: cùng Chrome profile `GNLK-RefX`, cùng mục đích (đăng nhập tuần tự người giới thiệu khác R-01 / R-02 để sao chép link, xem số) |
| BR-P4-01 (P4) | **BR-16** | Chrome profile `GNLK-RefDN`, đăng nhập R-33 |
| BR-P4-02 (P4) | **BR-17** | Chrome profile `GNLK-Ref32`, đăng nhập R-32 |
| R-P4-01 (P4) | **R-33** | Tài khoản thứ hai cùng workspace của R-01 (CP-DEF) |
| H-08…H-14 (P3), R-14_b / R-14_c (P2), ZL-GUI / ZL-NHAN, FB-GNLK, MA-SAI-1 / [LINK-SAI] (P1) | giữ nguyên | Không trùng tên giữa các part |

Mô tả đầy đủ: APP-004.md mục "Seed bổ sung ngoài TP".
