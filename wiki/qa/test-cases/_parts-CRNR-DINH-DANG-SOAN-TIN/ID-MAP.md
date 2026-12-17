# ID-MAP — CRNR-DINH-DANG-SOAN-TIN: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 17/12/2026 (qa-test-case-writer). File gộp: `wiki/qa/test-cases/CRNR-DINH-DANG-SOAN-TIN.md`. File part giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P2 → P3, rồi nhóm B P1 → P2 → P3, liên tục `[DDST_001]`…`[DDST_120]`. Mọi tham chiếu chéo ID trong Precondition / Data / Note / ma trận đã đổi theo số mới.

Tổng: 120 dòng part (P1 42 = 32 A + 10 B; P2 38 = 28 A + 10 B; P3 40 = 29 A + 11 B) → 120 case (nhóm A 89, nhóm B 31). Bỏ do trùng: 0. Chuyển nhóm: 0. Case mới: 0.

## Rà trùng

Tiêu chí bỏ: cùng mục đích + cùng bước (cùng kênh thao tác, cùng dữ liệu, cùng Expected). Đã so độ giống Steps / Purpose / Expected mọi cặp case bằng script (difflib, 7.140 cặp); cặp ≥ 0,6 đều nằm trong cùng part và là vế / kênh khác nhau; cặp khác part giống nhất chỉ đạt tổng 1,52 / 3. Không cặp nào trùng → giữ cả.

| Cặp (ID cũ, độ giống Steps) | ID mới | Quyết định | Lý do |
| --- | --- | --- | --- |
| P1 DDST_036 ↔ DDST_037 (0,95) | [DDST_093] ↔ [DDST_094] | Giữ cả hai | Khác nguyên nhân vô hiệu hóa vùng soạn: quyền gửi "chỉ trưởng và phó nhóm" vs đã rời nhóm / mất kết nối (Q-12 hỏi cả hai) |
| P3 DDST_148 ↔ DDST_149 (0,92) | [DDST_088] ↔ [DDST_089] | Giữ cả hai | Enter (xuống đoạn) vs Shift+Enter (xuống dòng) — hai hành vi "giữ nguyên" khác nhau ở ZDD:36 |
| P2 DDST_077 ↔ DDST_078 (0,91) | [DDST_049] ↔ [DDST_050] | Giữ cả hai | AC-23 vế [1] (mục dấu đầu dòng, Lớn) vs vế [2] (mục đánh số, Nhỏ) |
| P1 DDST_011/012, 013/014, 024/025, 027/028 (0,79–0,85) | [DDST_011] ↔ [DDST_012] | Giữ | Cặp vế khác kênh (icon A vs Ctrl+Shift+X) của AC-19 / AC-02 / AC-05 / AC-06 — TP §7 quy tắc 5 bắt buộc tách |
| P2 DDST_074/075/076/079 (0,67–0,80) | [DDST_047] ↔ [DDST_051] | Giữ | Vế [2][3][4] của AC-22 và case vùng chọn nhiều cỡ (BR-07) — dữ liệu / cỡ chọn khác nhau |
| P3 DDST_126 ↔ DDST_130 (0,72) | [DDST_066] ↔ [DDST_070] | Giữ cả hai | AC-13 vế [1] Tăng vs vế [2] Xóa |
| P3 DDST_125 ↔ DDST_131; DDST_127 ↔ DDST_142 (0,70–0,71) | [DDST_065] ↔ [DDST_071] | Giữ | Khác hàng bảng §7 / BR-12: mức 5 bấm Tăng vs mức 0 bấm Xóa; Xóa từ mức 5 (AC-12[2]) vs Xóa từ mức 4 + Hoàn tác / Làm lại (AC-18) |
| Khác part: P1 DDST_033 ↔ P2 DDST_097 (gần nhất khác part, tổng 1,52/3) | [DDST_090] ↔ [DDST_108] | Giữ cả hai | Cùng biên "bản nháp rỗng" nhưng khác công cụ: Mở rộng vs Xóa tất cả định dạng |
| Khác part: P1 DDST_003 / DDST_005 ↔ P2 DDST_065 | [DDST_003] ↔ [DDST_037] | Giữ cả hai | 003 / 005 kiểm hành vi Thu gọn (AC-01[2], chiều cao, thanh vẫn hiện); 065 kiểm tooltip theo trạng thái (AC-07) |
| Khác part: P1 DDST_041 ↔ P3 DDST_159 (exploratory) | [DDST_098] ↔ [DDST_119] | Giữ cả hai | Charter khác: 041 = đổi trạng thái giao diện + resize, kiểm vị trí chèn / vùng bôi đen (BR-05/15); 159 = đan xen Hoàn tác / Làm lại với đổi giao diện (BR-13/14) |
| Khác part: P1 DDST_042 ↔ P2 DDST_090 ↔ P3 DDST_160 (a11y) | [DDST_099] ↔ [DDST_101] | Giữ cả ba | Khác đối tượng: nút Mở rộng / Thu gọn (042); icon Gạch ngang / Cỡ chữ + tooltip khi focus (090); nút vô hiệu hóa thụt lề / Hoàn tác / Làm lại (160) |
| Khác part: P2 DDST_089 ↔ P3 DDST_160 (tooltip nút vô hiệu hóa) | [DDST_100] ↔ [DDST_120] | Giữ cả hai | Chồng một phần: 089 chỉ hỏi tooltip khi hover nút vô hiệu hóa (Q-16, Chờ); 160 là a11y (focus, trạng thái trợ năng, Enter/Space) — bước 5 của 160 có ghi nhận tooltip, đã thêm Note "Liên quan: Q-16" ở 160 |
| Khác part: P3 DDST_136 ↔ DDST_138; P1 DDST_013–016 | [DDST_076] ↔ [DDST_078] | Giữ | 136 = AC-21 (dán + bật thanh + Mở rộng / Thu gọn, Hoàn tác lần dán); 138 = BR-13 ẩn/hiện bằng cả hai kênh không tạo bước (Hoàn tác lùi In đậm); 013–016 kiểm hiện/ẩn thanh, không kiểm lịch sử |

## Mã Q tạm → chính thức

| Mã tạm | Mã chính thức | Case (ID mới) |
| --- | --- | --- |
| Q-P1-01 | Q-13 | [DDST_096] |
| Q-P1-02 | Q-14 | [DDST_097] |
| Q-P2-01 | Q-15 | [DDST_107] |
| Q-P2-02 | Q-16 | [DDST_100] (liên quan [DDST_120] bước 5) |
| Q-P3-01 | Q-17 | [DDST_118] |

Q-13…Q-17 đã ghi vào cuối `wiki/qa/intake/INTAKE-CRNR-DINH-DANG-SOAN-TIN.md` (mục "Q bổ sung từ Phase 3 (17/12)").

## Bảng ánh xạ ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | DDST_001 | [DDST_001] | Bấm Mở rộng → vùng soạn chiếm khoảng 2/3 chiều cao khu vực hội thoại, nút đổi sang Thu gọn |
| P1 | A | DDST_002 | [DDST_002] | Mở rộng với nháp dài hơn cả vùng mở rộng → nội dung cuộn trong vùng nhập |
| P1 | A | DDST_003 | [DDST_003] | Bấm Thu gọn → vùng soạn về chiều cao thông thường, thanh định dạng vẫn hiện, nút đổi sang Mở rộng |
| P1 | A | DDST_004 | [DDST_004] | Tỷ lệ 2/3 tính theo chiều cao khu vực hội thoại ở hai chiều cao cửa sổ khác nhau |
| P1 | A | DDST_005 | [DDST_005] | Mở rộng / Thu gọn trong hội thoại nhóm |
| P1 | A | DDST_006 | [DDST_006] | Mở rộng → mép trên vùng soạn dịch lên, vùng tin nhắn giảm tương ứng, không chồng lấp |
| P1 | A | DDST_007 | [DDST_007] | Thu hẹp cửa sổ khi vùng soạn đang mở rộng → bố cục điều chỉnh, không chồng lấp |
| P1 | A | DDST_008 | [DDST_008] | Bấm Thu gọn tại kích thước cửa sổ vừa đổi → vùng tin nhắn tăng tương ứng, thanh định dạng vẫn hiện |
| P1 | A | DDST_009 | [DDST_009] | Đổi kích thước cửa sổ khi vùng soạn đang thu gọn (thu hẹp rồi phóng to) → bố cục điều chỉnh |
| P1 | A | DDST_010 | [DDST_010] | Nội dung vượt vùng nhập → cuộn trong vùng nhập, thanh định dạng vẫn thao tác được |
| P1 | A | DDST_011 | [DDST_011] | Thanh đang ẩn, bấm icon A → thanh hiện, vùng soạn vẫn thu gọn, vị trí chèn giữ |
| P1 | A | DDST_012 | [DDST_012] | Thanh đang ẩn, nhấn Ctrl+Shift+X trong vùng nhập → thanh hiện, vùng soạn vẫn thu gọn, vị trí chèn giữ |
| P1 | A | DDST_013 | [DDST_013] | Đang mở rộng, bấm icon A → thanh ẩn và vùng soạn thu gọn, giữ nháp; bấm icon A lần nữa → thanh hiện ở chiều cao thu gọn |
| P1 | A | DDST_014 | [DDST_014] | Đang mở rộng, nhấn Ctrl+Shift+X trong vùng nhập → thanh ẩn và vùng soạn thu gọn, giữ nháp; nhấn lại → thanh hiện ở chiều cao thu gọn |
| P1 | A | DDST_015 | [DDST_015] | Thanh đang hiện ở chiều cao thu gọn, bấm icon A → thanh ẩn, giữ nội dung và định dạng nháp |
| P1 | A | DDST_016 | [DDST_016] | Thanh đang hiện ở chiều cao thu gọn, nhấn Ctrl+Shift+X → thanh ẩn (cùng hành vi icon A) |
| P1 | A | DDST_017 | [DDST_017] | Con trỏ ở ô tìm kiếm, nhấn Ctrl+Shift+X → thanh định dạng và chiều cao vùng soạn không đổi |
| P1 | A | DDST_018 | [DDST_018] | Đang thao tác trong popup khác, nhấn Ctrl+Shift+X → thanh định dạng và chiều cao vùng soạn không đổi |
| P1 | A | DDST_019 | [DDST_019] | Thanh đang ẩn, con trỏ ở ô tìm kiếm, nhấn Ctrl+Shift+X → thanh vẫn ẩn |
| P1 | A | DDST_020 | [DDST_020] | Phím tắt có hiệu lực khi focus nằm trên thanh định dạng → thanh ẩn và vùng soạn thu gọn |
| P1 | A | DDST_021 | [DDST_021] | Mở rộng ở A, chuyển sang B rồi quay lại A → vùng soạn thu gọn, thanh còn hiện, nháp giữ nội dung và định dạng |
| P1 | A | DDST_022 | [DDST_022] | Cùng luồng chuyển hội thoại trong hội thoại nhóm |
| P1 | A | DDST_023 | [DDST_023] | Hai hội thoại cùng có nháp và cùng mở rộng → mỗi hội thoại giữ đúng nháp riêng, đều trở về thu gọn |
| P1 | A | DDST_024 | [DDST_024] | Dán nội dung dài, hiện thanh bằng icon A → vị trí chèn vẫn nhìn thấy, gõ tiếp ngay sau phần dán |
| P1 | A | DDST_025 | [DDST_025] | Dán nội dung dài, hiện thanh bằng Ctrl+Shift+X → vị trí chèn vẫn nhìn thấy, gõ tiếp ngay sau phần dán |
| P1 | A | DDST_026 | [DDST_026] | Dán nội dung dài, Mở rộng rồi Thu gọn → vị trí chèn nhìn thấy sau mỗi lần đổi chiều cao, gõ tiếp ngay sau phần dán |
| P1 | A | DDST_027 | [DDST_027] | Bôi đen cụm từ, hiện rồi ẩn thanh bằng icon A → vùng bôi đen được giữ |
| P1 | A | DDST_028 | [DDST_028] | Bôi đen cụm từ, hiện rồi ẩn thanh bằng Ctrl+Shift+X → vùng bôi đen được giữ |
| P1 | A | DDST_029 | [DDST_029] | Bôi đen cụm từ, Mở rộng rồi Thu gọn → vùng bôi đen được giữ |
| P1 | A | DDST_030 | [DDST_030] | Nháp dài hơn vùng thu gọn nhưng vừa vùng mở rộng → bấm Mở rộng hiển thị toàn bộ, vị trí chèn ở cuối |
| P1 | A | DDST_031 | [DDST_031] | Con trỏ ở giữa đoạn, Mở rộng rồi Thu gọn → vị trí giữa đoạn nhìn thấy, ký tự gõ vào đúng chỗ |
| P1 | A | DDST_032 | [DDST_032] | Đã chuyển con trỏ sang vị trí khác trước khi hiện/ẩn thanh (icon A và Ctrl+Shift+X) → giữ vị trí đang sửa đó |
| P2 | A | DDST_061 | [DDST_033] | 6 icon cũ hiển thị tooltip tiếng Việt, không còn tooltip tiếng Anh |
| P2 | A | DDST_062 | [DDST_034] | 3 icon công cụ chữ mới hiển thị tooltip đúng tên |
| P2 | A | DDST_063 | [DDST_035] | Icon Tăng thụt lề, Xóa thụt lề, Hoàn tác, Làm lại hiển thị tooltip đúng tên |
| P2 | A | DDST_064 | [DDST_036] | Icon A hiển thị tooltip "Định dạng văn bản" cả khi thanh đang hiện và đang ẩn |
| P2 | A | DDST_065 | [DDST_037] | Tooltip nút Mở rộng / Thu gọn đổi theo trạng thái hiện tại |
| P2 | A | DDST_066 | [DDST_038] | Bôi đen một cụm rồi bấm Gạch ngang chữ: chỉ cụm được chọn bị gạch ngang |
| P2 | A | DDST_067 | [DDST_039] | Bôi đen cụm đã gạch ngang rồi bấm lại Gạch ngang chữ: bỏ gạch ngang trên đúng cụm đó |
| P2 | A | DDST_068 | [DDST_040] | Chỉ đặt con trỏ rồi bấm Gạch ngang chữ: chữ gõ tiếp có gạch ngang |
| P2 | A | DDST_069 | [DDST_041] | Bấm Gạch ngang chữ lần nữa khi chỉ có con trỏ: chữ gõ tiếp không còn gạch ngang |
| P2 | A | DDST_070 | [DDST_042] | Popover Cỡ chữ hiển thị đúng 4 tên theo thứ tự, không hiển thị giá trị |
| P2 | A | DDST_071 | [DDST_043] | Chữ gõ ở định dạng mặc định có cỡ Trung bình 15 px |
| P2 | A | DDST_072 | [DDST_044] | Đặt con trỏ, chọn cỡ Nhỏ và bật Gạch ngang chữ rồi gõ: chỉ cụm gõ tiếp đổi |
| P2 | A | DDST_073 | [DDST_045] | Bôi đen cụm A chọn Rất lớn: chỉ A đổi sang 20 px |
| P2 | A | DDST_074 | [DDST_046] | Bôi đen cụm B chọn Nhỏ sau khi A đã Rất lớn: B đổi 13 px, A giữ 20 px |
| P2 | A | DDST_075 | [DDST_047] | Bôi đen lại cụm A chọn Lớn: A đổi 18 px, B giữ 13 px |
| P2 | A | DDST_076 | [DDST_048] | Giữ vùng chọn A và chọn Trung bình: A trở về 15 px, B giữ 13 px |
| P2 | A | DDST_077 | [DDST_049] | Đổi cỡ Lớn cho một cụm trong mục dấu đầu dòng: dấu đầu dòng và chữ ngoài vùng chọn giữ nguyên |
| P2 | A | DDST_078 | [DDST_050] | Đổi cỡ Nhỏ cho một cụm trong mục đánh số: số thứ tự và chữ ngoài vùng chọn giữ nguyên |
| P2 | A | DDST_079 | [DDST_051] | Vùng chọn đang có nhiều cỡ khác nhau, chọn Lớn: cả vùng chọn về 18 px |
| P2 | A | DDST_080 | [DDST_052] | Bôi đen xuyên đoạn định dạng, đoạn thụt lề và mục dấu đầu dòng rồi Xóa tất cả định dạng |
| P2 | A | DDST_081 | [DDST_053] | Bôi đen một cụm có đủ 4 kiểu chữ rồi Xóa tất cả định dạng: cụm mất 4 kiểu, chữ cùng đoạn giữ nguyên |
| P2 | A | DDST_082 | [DDST_054] | Bôi đen cụm cỡ Rất lớn có màu tùy chọn rồi Xóa tất cả định dạng: trả cỡ Trung bình và màu mặc định |
| P2 | A | DDST_083 | [DDST_055] | Bôi đen đúng một mục dấu đầu dòng và một mục đánh số rồi Xóa tất cả định dạng: mục thành đoạn văn thường |
| P2 | A | DDST_084 | [DDST_056] | Không bôi đen (chỉ đặt con trỏ) rồi Xóa tất cả định dạng: áp dụng toàn bộ bản nháp |
| P2 | A | DDST_085 | [DDST_057] | Bôi đen một phần chữ của đoạn thụt lề nhiều dòng rồi Xóa tất cả định dạng: cả đoạn về lề mặc định |
| P2 | A | DDST_086 | [DDST_058] | Bôi đen một cụm trong mục danh sách rồi Xóa tất cả định dạng: cụm mất định dạng, cả mục thành đoạn thường |
| P2 | A | DDST_087 | [DDST_059] | Vùng chọn kết thúc ngay đầu đoạn thứ 2 trong 3 đoạn thụt lề: chỉ 2 đoạn đầu về mức 0, đoạn 3 giữ nguyên |
| P2 | A | DDST_088 | [DDST_060] | Gạch ngang, Cỡ chữ, Xóa tất cả định dạng và tooltip hoạt động trong hội thoại nhóm |
| P3 | A | DDST_121 | [DDST_061] | Con trỏ trong đoạn nhiều dòng: Tăng thụt lề dịch cả 3 dòng của đúng đoạn đó, đoạn khác không đổi |
| P3 | A | DDST_122 | [DDST_062] | Bôi đen trải qua hai đoạn: cả hai đoạn cùng lên mức 1, đoạn ngoài vùng chọn không đổi |
| P3 | A | DDST_123 | [DDST_063] | Vùng chọn chỉ chạm một dòng của đoạn nhiều dòng: cả đoạn vẫn dịch cùng mức |
| P3 | A | DDST_124 | [DDST_064] | Tăng thụt lề năm lần liên tiếp: mỗi lần thêm 16 px, mức 5 = 80 px và nút Tăng bị vô hiệu hóa |
| P3 | A | DDST_125 | [DDST_065] | Đoạn đã ở mức 5: bấm Tăng thụt lề không dịch thêm, nút Xóa vẫn khả dụng |
| P3 | A | DDST_126 | [DDST_066] | Vùng chọn gồm đoạn mức 0, đoạn mức 5 và mục danh sách: Tăng thụt lề chỉ đổi đoạn mức 0, đoạn mức 5 và mục danh sách giữ nguyên |
| P3 | A | DDST_127 | [DDST_067] | Đoạn đang ở mức 5: Xóa thụt lề một lần về mức 0, nút Xóa vô hiệu hóa và nút Tăng khả dụng trở lại |
| P3 | A | DDST_128 | [DDST_068] | Xóa thụt lề từ mức 1, 2, 3: mỗi đoạn về mức 0 chỉ sau đúng một lần bấm |
| P3 | A | DDST_129 | [DDST_069] | Vùng chọn gồm nhiều đoạn ở các mức khác nhau: một lần Xóa thụt lề đưa tất cả về mức 0, giữ chữ và định dạng khác |
| P3 | A | DDST_130 | [DDST_070] | Vùng chọn gồm hai đoạn thụt lề và một mục danh sách: Xóa thụt lề đưa hai đoạn về mức 0, mục danh sách giữ cấu trúc |
| P3 | A | DDST_131 | [DDST_071] | Một đoạn ở mức 0: Xóa thụt lề vô hiệu hóa, Tăng thụt lề khả dụng, bấm Xóa không đổi gì |
| P3 | A | DDST_132 | [DDST_072] | Một đoạn ở mức 1 đến 4: cả hai nút thụt lề đều khả dụng ở từng mức |
| P3 | A | DDST_133 | [DDST_073] | Vùng chọn nhiều đoạn: trạng thái nút theo "ít nhất một đoạn dưới mức 5" và "ít nhất một đoạn trên mức 0" |
| P3 | A | DDST_134 | [DDST_074] | Con trỏ trong một mục dấu đầu dòng, rồi trong một mục đánh số: hai nút thụt lề đều vô hiệu hóa |
| P3 | A | DDST_135 | [DDST_075] | Bôi đen chỉ gồm các mục danh sách (cùng loại và qua cả hai loại): hai nút thụt lề vô hiệu hóa |
| P3 | A | DDST_136 | [DDST_076] | Dán văn bản rồi bật thanh, Mở rộng, Thu gọn: một lần Hoàn tác xóa toàn bộ lần dán, giao diện giữ theo thao tác gần nhất |
| P3 | A | DDST_137 | [DDST_077] | Dán hai lần liên tiếp: mỗi lần Hoàn tác chỉ lùi đúng một lần dán |
| P3 | A | DDST_138 | [DDST_078] | Ẩn / hiện thanh bằng Ctrl+Shift+X và bằng icon A không tạo bước: Hoàn tác lùi đúng bước định dạng cuối |
| P3 | A | DDST_139 | [DDST_079] | Tăng thụt lề một lần cho nhiều đoạn: một lần Hoàn tác trả từng đoạn về mức trước, chỉnh sửa mới làm nút Làm lại vô hiệu hóa |
| P3 | A | DDST_140 | [DDST_080] | Gõ liên tục rồi Hoàn tác: nút khả dụng và lùi được nội dung đến hết bước (không khẳng định số bước) |
| P3 | A | DDST_141 | [DDST_081] | Đổi cỡ rồi đổi màu: Hoàn tác hai lần lùi từng bước, Làm lại hai lần khôi phục từng bước |
| P3 | A | DDST_142 | [DDST_082] | Đoạn mức 4: Xóa thụt lề về mức 0, Hoàn tác trả về mức 4, Làm lại về mức 0 |
| P3 | A | DDST_143 | [DDST_083] | Hết bước: Hoàn tác và Làm lại tự vô hiệu hóa đúng lúc, nội dung quay lại đủ sau khi Làm lại hết |
| P3 | A | DDST_144 | [DDST_084] | Sau Hoàn tác rồi áp dụng một công cụ định dạng mới: nút Làm lại vô hiệu hóa, bước đã hoàn tác không khôi phục được |
| P3 | A | DDST_145 | [DDST_085] | Công cụ In đậm, In nghiêng, Gạch chân vẫn áp dụng đúng phần chữ bôi đen khi thanh có thêm công cụ mới |
| P3 | A | DDST_146 | [DDST_086] | Danh sách dấu đầu dòng và đánh số vẫn chuyển đoạn bôi đen thành mục khi thanh có thêm công cụ mới |
| P3 | A | DDST_147 | [DDST_087] | Màu chữ và Bỏ màu vẫn đổi và xóa màu phần chữ bôi đen như hiện tại |
| P3 | A | DDST_148 | [DDST_088] | Enter xuống đoạn mới và không gửi tin khi soạn |
| P3 | A | DDST_149 | [DDST_089] | Shift+Enter xuống dòng trong cùng đoạn và không gửi tin |
| P1 | B | DDST_033 | [DDST_090] | Bấm Mở rộng khi bản nháp đang rỗng |
| P1 | B | DDST_034 | [DDST_091] | Bấm Mở rộng / Thu gọn liên tiếp nhiều lần |
| P1 | B | DDST_035 | [DDST_092] | Mở rộng khi cửa sổ rất thấp |
| P1 | B | DDST_036 | [DDST_093] | Vùng soạn bị disable do quyền gửi hạn chế: icon A, Ctrl+Shift+X, Mở rộng |
| P1 | B | DDST_037 | [DDST_094] | Vùng soạn bị disable do đã rời nhóm: icon A, Ctrl+Shift+X, Mở rộng |
| P1 | B | DDST_038 | [DDST_095] | Rời hội thoại lúc thanh định dạng đang ẩn rồi quay lại |
| P1 | B | DDST_039 | [DDST_096] | Nhấn Ctrl+Shift+X khi popover Màu chữ của chính thanh định dạng đang mở |
| P1 | B | DDST_040 | [DDST_097] | Thay đổi kích thước cửa sổ khi đang mở rộng: tỷ lệ vùng soạn giữ 2/3 hay giữ chiều cao cũ |
| P1 | B | DDST_041 | [DDST_098] | Exploratory charter: đổi trạng thái giao diện liên tiếp xen kẽ resize cửa sổ |
| P1 | B | DDST_042 | [DDST_099] | Truy cập bàn phím nút Mở rộng / Thu gọn |
| P2 | B | DDST_089 | [DDST_100] | Hover icon đang bị vô hiệu hóa (Hoàn tác, Làm lại, Xóa thụt lề) có hiện tooltip không |
| P2 | B | DDST_090 | [DDST_101] | Đưa focus bàn phím vào các icon chữ bằng Tab, ghi nhận tooltip có hiện không |
| P2 | B | DDST_091 | [DDST_102] | Bấm Gạch ngang chữ trên vùng chọn một phần đã gạch ngang: bật hay bỏ |
| P2 | B | DDST_092 | [DDST_103] | Chữ vừa gạch ngang vừa gạch chân và in đậm hiển thị đủ cả ba kiểu |
| P2 | B | DDST_093 | [DDST_104] | Mở popover Cỡ chữ khi vùng chọn có nhiều cỡ, ghi nhận có đánh dấu cỡ hiện tại không |
| P2 | B | DDST_094 | [DDST_105] | Xóa tất cả định dạng với bản nháp có @mention (hội thoại nhóm) |
| P2 | B | DDST_095 | [DDST_106] | Xóa tất cả định dạng với bản nháp có link tự nhận và emoji |
| P2 | B | DDST_096 | [DDST_107] | Bấm Xóa tất cả định dạng khi con trỏ đang có trạng thái chờ gõ tiếp (gạch ngang, cỡ Lớn) |
| P2 | B | DDST_097 | [DDST_108] | Bấm Xóa tất cả định dạng khi bản nháp rỗng |
| P2 | B | DDST_098 | [DDST_109] | Charter: bôi đen xuyên danh sách, đoạn thụt lề và mục hỗn hợp rồi áp Gạch ngang, Cỡ chữ, Xóa tất cả định dạng |
| P3 | B | DDST_150 | [DDST_110] | Gửi tin có chữ gạch ngang và cỡ chữ Rất lớn: hội thoại Gopany và Zalo người nhận hiển thị thế nào |
| P3 | B | DDST_151 | [DDST_111] | Gửi tin có đoạn thụt lề: hội thoại Gopany và Zalo người nhận hiển thị thế nào |
| P3 | B | DDST_152 | [DDST_112] | Gửi tin dài trên 2.000 ký tự có đoạn thụt lề và chữ gạch ngang ở vùng điểm tách: định dạng trong các tin tách |
| P3 | B | DDST_153 | [DDST_113] | Nhấn Enter trong đoạn đang thụt lề: đoạn mới ở mức nào |
| P3 | B | DDST_154 | [DDST_114] | Tăng thụt lề khi con trỏ ở đoạn trống: nút và kết quả |
| P3 | B | DDST_155 | [DDST_115] | Rời hội thoại rồi quay lại: nút Hoàn tác và Làm lại còn lịch sử không |
| P3 | B | DDST_156 | [DDST_116] | Sau khi gửi tin: Hoàn tác có khôi phục nội dung vừa gửi không |
| P3 | B | DDST_157 | [DDST_117] | Ctrl+Z và Ctrl+Y có thay nút Hoàn tác / Làm lại không |
| P3 | B | DDST_158 | [DDST_118] | Vùng chọn gồm một đoạn ở mức 5 và một mục danh sách: trạng thái hai nút thụt lề |
| P3 | B | DDST_159 | [DDST_119] | Exploratory: chuỗi thao tác đan xen Hoàn tác / Làm lại với đổi trạng thái giao diện và resize cửa sổ |
| P3 | B | DDST_160 | [DDST_120] | a11y nhẹ: trạng thái vô hiệu hóa của nút Tăng / Xóa thụt lề, Hoàn tác, Làm lại với bàn phím và trợ năng |
