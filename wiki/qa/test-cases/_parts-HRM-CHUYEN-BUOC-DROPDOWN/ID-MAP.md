# ID-MAP — HRM-CHUYEN-BUOC-DROPDOWN: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 17/12/2026 (qa-test-case-writer). File gộp: `wiki/qa/test-cases/HRM-CHUYEN-BUOC-DROPDOWN.md`. File part giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → nhóm A P2 → nhóm B P1 → nhóm B P2, liên tục `[CBDD_001]`…`[CBDD_088]`. Mọi tham chiếu chéo ID trong Steps / Precondition / Note / ma trận đã đổi theo số mới.

Tổng: 88 dòng part (P1 40 = 37 A + 3 B; P2 48 = 37 A + 11 B) → 88 case (nhóm A 74, nhóm B 14). Bỏ do trùng: 0. Chuyển nhóm: 0. Case mới: 0.

> **Cập nhật 17/12 sau REVIEW 91.33:** cột "ID mới" ở các bảng dưới là ID ngay sau bước gộp (88 case). Với nhóm B (075–088) ID hiện hành đã đổi, xem mục **"Đổi số sau review 17/12"** ở cuối file; nhóm A 001–074 giữ nguyên.

## Rà trùng

Tiêu chí bỏ: cùng mục đích + cùng bước (cùng dạng mở, cùng vai, cùng dữ liệu, cùng Expected). Đã so độ giống Steps + Expected mọi cặp case bằng script (difflib); các cặp ≥ 0,6 và các cặp khác part gần nhau về chủ đề đều là biến thể có lý do riêng → giữ cả.

| Cặp (ID cũ) | ID mới | Quyết định | Lý do |
| --- | --- | --- | --- |
| P1 CBDD_030 ↔ P2 CBDD_071 (Sidebar, chọn CB-SIMPLE) | [CBDD_030] ↔ [CBDD_038] | Giữ cả hai | Khác mục đích: 030 kiểm AC-07 (giữ dạng Sidebar + tab "Tổng quan", một ô của ma trận 3 dạng × 3 tab); 038 kiểm AC-05 / BR-04.4 (chuyển ngay, danh sách đóng, có thông báo kết quả) |
| P1 CBDD_031 / CBDD_032 ↔ P2 CBDD_075 / CBDD_076 (Modal / Toàn màn hình + CB-SIMPLE) | [CBDD_031], [CBDD_032] ↔ [CBDD_042], [CBDD_043] | Giữ cả hai | 031 / 032 kiểm giữ dạng + tab; 042 / 043 kiểm thẻ sang cột mới sau khi đóng chi tiết (GA-11b) |
| P1 CBDD_014 ↔ P2 CBDD_099 (phím ↑↓ làm nổi dòng) | [CBDD_014] ↔ [CBDD_066] | Giữ cả hai | 014 = hiển thị làm nổi khi rê chuột / ↑↓ (BR-02, UI HCB:112); 066 = luồng chỉ bàn phím Tab → Enter → ↑↓ → Enter chọn (BR-05 / AC-08) |
| P1 CBDD_023 / CBDD_024 ↔ P2 CBDD_088 / CBDD_087 (chuyển bước thiếu yêu cầu) | [CBDD_023], [CBDD_024] ↔ [CBDD_055], [CBDD_054] | Giữ cả hai | P1 kiểm vế "vẫn hiện trong danh sách" (BR-03 / HCB:69); P2 kiểm vế "chọn → hộp Chưa thể …, giữ bước" (BR-04.2 / AC-11) — đúng ranh giới TP mục 6 |
| P2 CBDD_079 / CBDD_080 ↔ P2 CBDD_101 (đóng dropdown) | [CBDD_046], [CBDD_047] ↔ [CBDD_068] | Giữ cả ba | 046 bấm ra ngoài, 047 mở bằng chuột + Esc (BR-04 đóng dropdown); 068 mở bằng bàn phím + Esc, kiểm focus quay về dropdown (BR-05 / AC-08) |
| (script ≥ 0,6) P1 CBDD_034 / 035 / 036, CBDD_030 / 031 / 032; P2 CBDD_074 / 075 / 076 | [CBDD_034]–[CBDD_036], [CBDD_030]–[CBDD_032], [CBDD_041]–[CBDD_043] | Giữ | Cùng khung, khác dạng mở (Sidebar / Modal / Toàn màn hình) — AC-07 / AC-09 yêu cầu kiểm từng dạng |
| (script ≥ 0,6) P1 CBDD_028 ↔ CBDD_029 | [CBDD_028] ↔ [CBDD_029] | Giữ | Khác vai: U-PART (thiếu quyền một chuyển bước) vs U-NONE (chỉ xem) |
| (script ≥ 0,6) P2 CBDD_115 ↔ CBDD_116 | [CBDD_085] ↔ [CBDD_086] | Giữ | Khác nguyên nhân: không thuộc nhóm được bấm vs không có chuyển bước tới cột |

## Mã Q tạm → chính thức

| Mã tạm | Mã chính thức | Case (ID mới) |
| --- | --- | --- |
| Q-P1-01 | Q-18 | [CBDD_028], [CBDD_029] |
| Q-P1-02 | Q-19 | [CBDD_091] (nhóm B, thêm sau review 17/12; lúc gộp: chưa có case) |
| Q-P2-01 | Q-20 | [CBDD_090] (lúc gộp: [CBDD_088]) |
| Q-P2-02 | Q-21 | [CBDD_054], [CBDD_055], [CBDD_056], [CBDD_059] |

Q-18…Q-21 đã ghi vào cuối `wiki/qa/intake/INTAKE-HRM-CHUYEN-BUOC-DROPDOWN.md` (mục "Q bổ sung từ Phase 3 (17/12)").

## Bảng ánh xạ ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | CBDD_001 | [CBDD_001] | Bước có 7 chuyển bước chỉ còn một dropdown, ba tab hiện ngay dưới |
| P1 | A | CBDD_002 | [CBDD_002] | Nút dropdown có viền gồm biểu tượng loại bước, tên bước, mũi tên ▾ |
| P1 | A | CBDD_003 | [CBDD_003] | Mã tác vụ, sao chép link, chọn dạng mở, đóng nằm cùng một hàng với dropdown |
| P1 | A | CBDD_004 | [CBDD_004] | Đầu chi tiết cùng cấu trúc, không còn nút cũ ở cả ba dạng mở |
| P1 | A | CBDD_005 | [CBDD_005] | Hai tác vụ ở hai bước khác loại hiện biểu tượng loại bước khác nhau, khớp cột Kanban |
| P1 | A | CBDD_006 | [CBDD_006] | Mở dropdown ở "PO BA Tiếp nhận" liệt kê đủ 7 chuyển bước đi ra, không thêm bước khác |
| P1 | A | CBDD_007 | [CBDD_007] | Thứ tự các dòng trong dropdown theo thứ tự cấu hình workflow |
| P1 | A | CBDD_008 | [CBDD_008] | Mỗi dòng có nhãn bước đích, biểu tượng và màu theo loại bước, nhất quán với Kanban |
| P1 | A | CBDD_009 | [CBDD_009] | Chuyển bước cấu hình từ "Bất kỳ bước nào" có trong danh sách ở bước khác |
| P1 | A | CBDD_010 | [CBDD_010] | Dự án chưa cấu hình chuyển bước hiện "Chuyển sang <tên bước>" cho mọi bước khác bước hiện tại |
| P1 | A | CBDD_011 | [CBDD_011] | Dự án chưa cấu hình: thứ tự danh sách theo thứ tự bước trái sang phải trên Kanban |
| P1 | A | CBDD_012 | [CBDD_012] | Danh sách dài cuộn bên trong dropdown, không đẩy nội dung chi tiết |
| P1 | A | CBDD_013 | [CBDD_013] | Dropdown mở đè lên nội dung, không đẩy nội dung xuống |
| P1 | A | CBDD_014 | [CBDD_014] | Rê chuột hoặc phím ↑↓ thì dòng được làm nổi |
| P1 | A | CBDD_015 | [CBDD_015] | Bước cuối không còn chuyển bước: dropdown vẫn mở được, hiện "Không có bước để chuyển" |
| P1 | A | CBDD_016 | [CBDD_016] | Bước hiện tại không có trong danh sách dù có chuyển bước "Bất kỳ bước nào" tới chính nó |
| P1 | A | CBDD_017 | [CBDD_017] | Hai chuyển bước cùng tới một bước: dòng hiện thêm tên chuyển bước trước nhãn, phân biệt được |
| P1 | A | CBDD_018 | [CBDD_018] | Danh sách đổi theo bước hiện tại của từng tác vụ |
| P1 | A | CBDD_019 | [CBDD_019] | Dự án chưa cấu hình: tác vụ ở bước đầu và bước cuối đều thấy mọi bước khác |
| P1 | A | CBDD_020 | [CBDD_020] | Dự án chưa cấu hình: mọi vai thấy cùng danh sách đủ |
| P1 | A | CBDD_021 | [CBDD_021] | Thành viên không có chuyển bước nào được phép: dropdown vẫn mở được, hiện "Không có bước để chuyển" |
| P1 | A | CBDD_022 | [CBDD_022] | U-ALL thấy đủ chuyển bước giới hạn theo nhóm (đối chứng với U-PART) |
| P1 | A | CBDD_023 | [CBDD_023] | Chuyển bước cài yêu cầu "phải có người thực hiện" vẫn hiện dù tác vụ chưa có người |
| P1 | A | CBDD_024 | [CBDD_024] | Chuyển bước cài yêu cầu "checklist phải xong" vẫn hiện khi checklist chưa xong |
| P1 | A | CBDD_025 | [CBDD_025] | U-PART không thấy chuyển bước giới hạn nhóm, không có dòng mờ |
| P1 | A | CBDD_026 | [CBDD_026] | U-PART ở Modal và Toàn màn hình cũng không thấy chuyển bước ngoài quyền |
| P1 | A | CBDD_027 | [CBDD_027] | Duyệt danh sách bằng phím ↑↓, focus không dừng ở chuyển bước ngoài quyền |
| P1 | A | CBDD_028 | [CBDD_028] | Gọi chuyển bước ngoài quyền bằng API trực tiếp với U-PART bị từ chối, tác vụ giữ nguyên bước |
| P1 | A | CBDD_029 | [CBDD_029] | Gọi chuyển bước bằng API trực tiếp với U-NONE (chỉ xem) bị từ chối, tác vụ giữ nguyên bước |
| P1 | A | CBDD_030 | [CBDD_030] | Sidebar: mở dropdown, chọn chuyển bước CB-SIMPLE chuyển ngay, giữ Sidebar và tab "Tổng quan" |
| P1 | A | CBDD_031 | [CBDD_031] | Modal: mở dropdown, chọn chuyển bước CB-SIMPLE chuyển ngay, giữ Modal và tab "Checklist" |
| P1 | A | CBDD_032 | [CBDD_032] | Toàn màn hình: mở dropdown, chọn chuyển bước CB-SIMPLE chuyển ngay, giữ Toàn màn hình và tab "Bình luận" |
| P1 | A | CBDD_033 | [CBDD_033] | Cùng tác vụ, danh sách trong dropdown giống hệt ở ba dạng mở |
| P1 | A | CBDD_034 | [CBDD_034] | Laptop 1366×768, Sidebar: ba tab không bị đẩy khuất bởi khu vực chuyển bước |
| P1 | A | CBDD_035 | [CBDD_035] | Laptop 1366×768, Modal: ba tab không bị đẩy khuất |
| P1 | A | CBDD_036 | [CBDD_036] | Laptop 1366×768, Toàn màn hình: ba tab không bị đẩy khuất |
| P1 | A | CBDD_037 | [CBDD_037] | Laptop 1440×900: ba dạng mở đều không bị đẩy khuất |
| P2 | A | CBDD_071 | [CBDD_038] | Chọn chuyển bước không cài yêu cầu / câu hỏi → tác vụ chuyển ngay, không hộp / form |
| P2 | A | CBDD_072 | [CBDD_039] | Thông báo kết quả khi chuyển bước thành công: dạng, nguyên văn, thời gian hiện |
| P2 | A | CBDD_073 | [CBDD_040] | Lịch sử ghi đủ người chọn, tên chuyển bước, bước cũ → bước mới khi chuyển ngay |
| P2 | A | CBDD_074 | [CBDD_041] | Sau chuyển bước ở Sidebar, thẻ tác vụ sang cột mới trên Kanban ngay |
| P2 | A | CBDD_075 | [CBDD_042] | Chuyển bước ở Modal: đóng chi tiết rồi thấy thẻ ở cột mới trên Kanban |
| P2 | A | CBDD_076 | [CBDD_043] | Chuyển bước ở Toàn màn hình: đóng chi tiết rồi thấy thẻ ở cột mới trên Kanban |
| P2 | A | CBDD_077 | [CBDD_044] | Sau chuyển bước, nút dropdown đổi tên + biểu tượng + màu của loại bước mới, danh sách mở lại không có bước mới |
| P2 | A | CBDD_078 | [CBDD_045] | Chuyển bước có yêu cầu "checklist phải xong" khi checklist đã xong → chuyển ngay |
| P2 | A | CBDD_079 | [CBDD_046] | Mở dropdown rồi bấm ra ngoài → danh sách đóng, không chuyển bước |
| P2 | A | CBDD_080 | [CBDD_047] | Mở dropdown bằng chuột rồi nhấn Esc → danh sách đóng, không chuyển bước |
| P2 | A | CBDD_081 | [CBDD_048] | Nhập dở bình luận rồi chuyển bước → nội dung nhập dở, tab và dạng mở không đổi |
| P2 | A | CBDD_082 | [CBDD_049] | Chuyển bước qua form hỏi thêm ở Modal → dạng mở và tab đang xem (Checklist) không đổi |
| P2 | A | CBDD_083 | [CBDD_050] | Chuyển bước CB-AUTO → tự động hoá gắn với chuyển bước chạy như hiện tại |
| P2 | A | CBDD_084 | [CBDD_051] | Chuyển sang bước đích có quy tắc "Tác vụ vào bước" → quy tắc chạy |
| P2 | A | CBDD_085 | [CBDD_052] | Quyền chuyển bước bị thu hồi sau khi mở dropdown → chọn thì báo không chuyển được, tác vụ giữ nguyên bước |
| P2 | A | CBDD_086 | [CBDD_053] | Sau báo "không chuyển được" do thu hồi quyền, mở lại dropdown: danh sách làm mới hay giữ nguyên |
| P2 | A | CBDD_087 | [CBDD_054] | Chọn chuyển bước yêu cầu "checklist phải xong" khi checklist chưa xong → hộp "Chưa thể …", giữ bước |
| P2 | A | CBDD_088 | [CBDD_055] | Chọn chuyển bước yêu cầu "phải có người thực hiện" khi tác vụ chưa có người → hộp "Chưa thể …" |
| P2 | A | CBDD_089 | [CBDD_056] | Chuyển bước thiếu yêu cầu và có câu hỏi thêm → chỉ hiện hộp "Chưa thể", không mở form |
| P2 | A | CBDD_090 | [CBDD_057] | Chuyển bước có cả yêu cầu và câu hỏi, tác vụ đã đáp ứng yêu cầu → không hộp "Chưa thể", mở form |
| P2 | A | CBDD_091 | [CBDD_058] | Chọn chuyển bước có câu hỏi thêm → form mở, tác vụ chưa chuyển |
| P2 | A | CBDD_092 | [CBDD_059] | Hủy form hỏi thêm → giữ nguyên bước |
| P2 | A | CBDD_093 | [CBDD_060] | Xác nhận form khi để trống ô bắt buộc → không chuyển bước |
| P2 | A | CBDD_094 | [CBDD_061] | Điền đủ cả ô bắt buộc và ô không bắt buộc rồi xác nhận → chuyển, lịch sử ghi đủ 4 trường kèm câu trả lời |
| P2 | A | CBDD_095 | [CBDD_062] | Chỉ điền ô bắt buộc, bỏ trống ô không bắt buộc → vẫn chuyển được |
| P2 | A | CBDD_096 | [CBDD_063] | Kéo thẻ sang bước đích của chuyển bước không cài yêu cầu / câu hỏi cho kết quả giống chọn trong dropdown |
| P2 | A | CBDD_097 | [CBDD_064] | Kéo thẻ khi thiếu yêu cầu cho kết quả giống chọn trong dropdown: hộp "Chưa thể …", giữ cột |
| P2 | A | CBDD_098 | [CBDD_065] | Kéo thẻ sang bước có câu hỏi thêm cho kết quả giống chọn trong dropdown: form, hủy, xác nhận |
| P2 | A | CBDD_099 | [CBDD_066] | Mở, di chuyển, chọn chuyển bước chỉ bằng bàn phím |
| P2 | A | CBDD_100 | [CBDD_067] | Mở dropdown bằng phím Space |
| P2 | A | CBDD_101 | [CBDD_068] | Nhấn Esc khi danh sách đang mở → đóng và trả focus về dropdown |
| P2 | A | CBDD_102 | [CBDD_069] | Esc trong dạng Modal → đóng danh sách, focus về dropdown trong Modal |
| P2 | A | CBDD_103 | [CBDD_070] | Tên accessible của dropdown là "Chuyển bước, bước hiện tại: <tên bước>" |
| P2 | A | CBDD_104 | [CBDD_071] | Sau chuyển bước, tên accessible cập nhật theo bước mới |
| P2 | A | CBDD_105 | [CBDD_072] | Nhập dở bình luận → chuyển bước → đổi dạng sang Modal: nội dung còn nguyên |
| P2 | A | CBDD_106 | [CBDD_073] | Nhập dở bình luận → đổi dạng sang Toàn màn hình → chuyển bước: nội dung còn nguyên |
| P2 | A | CBDD_107 | [CBDD_074] | Chuyển bước rồi đóng chi tiết, mở tác vụ khác và tải lại trang → vẫn đúng dạng mở đã lưu |
| P1 | B | CBDD_038 | [CBDD_075] | Tên bước hiện tại rất dài: đầu chi tiết còn gọn một hàng không |
| P1 | B | CBDD_039 | [CBDD_076] | Nhãn bước đích và tên chuyển bước dài trong dòng trùng đích: dòng vẫn đọc phân biệt được không |
| P1 | B | CBDD_040 | [CBDD_077] | Modal + danh sách dài: dropdown có bị cắt bởi khung Modal không |
| P2 | B | CBDD_108 | [CBDD_078] | Dropdown đang mở với danh sách cũ trong khi tác vụ đã bị người khác chuyển bước, rồi chọn |
| P2 | B | CBDD_109 | [CBDD_079] | Bấm chọn một chuyển bước hai lần liên tiếp |
| P2 | B | CBDD_110 | [CBDD_080] | Hai người chuyển cùng một tác vụ gần như cùng lúc sang hai bước khác nhau |
| P2 | B | CBDD_111 | [CBDD_081] | Mở lại dropdown khi yêu cầu chuyển bước đang xử lý (mạng chậm) |
| P2 | B | CBDD_112 | [CBDD_082] | Điều hướng ↑ / ↓ ở đầu / cuối danh sách và phím Home / End |
| P2 | B | CBDD_113 | [CBDD_083] | Nhấn Tab khi danh sách đang mở và bấm ra ngoài: focus đi về đâu |
| P2 | B | CBDD_114 | [CBDD_084] | Nhãn từng dòng trong danh sách và thông báo kết quả có được trình đọc màn hình nhận (live region) |
| P2 | B | CBDD_115 | [CBDD_085] | Kéo thẻ sang cột của chuyển bước mà người dùng không thuộc nhóm được bấm |
| P2 | B | CBDD_116 | [CBDD_086] | Kéo thẻ sang cột mà bước hiện tại không có chuyển bước tới |
| P2 | B | CBDD_117 | [CBDD_087] | Quét axe vùng đầu chi tiết và dropdown đang mở ở 3 dạng mở |
| P2 | B | CBDD_118 | [CBDD_088] | Quyền bị thu hồi sau khi form hỏi thêm đã mở, trước khi xác nhận |

## Đổi số sau review 17/12

Dọn SF sau `REVIEW-HRM-CHUYEN-BUOC-DROPDOWN.md` (91.33, 0 MF, 7 SF). Nhóm A 001–074 giữ nguyên; thêm 2 case nhóm A (075, 076) tách từ vế "giữ nguyên bước" của B cũ 085 / 086 (SF-1); nhóm B đổi số +2 và thêm 1 case mới (Q-19, SF-6a). Tổng 88 → 91 (A 74 → 76, B 14 → 15). Thứ tự: A trước, B sau, liên tục [CBDD_001]…[CBDD_091].

| Nhóm | ID sau gộp | ID hiện hành | Purpose | Ghi chú |
| --- | --- | --- | --- | --- |
| A | — | [CBDD_075] | Kéo thẻ sang cột của chuyển bước mà U-PART không thuộc nhóm được bấm → tác vụ giữ nguyên bước | Mới; Trace `BR-04 · AC-13 · GA-09`; tách từ vế "giữ nguyên bước / lịch sử không đổi" của B cũ 085 (SF-1) |
| A | — | [CBDD_076] | Kéo thẻ sang cột mà bước hiện tại không có chuyển bước tới → tác vụ giữ nguyên bước | Mới; Trace `BR-04 · AC-13 · GA-09`; tách từ B cũ 086 (SF-1) |
| B | [CBDD_075] | [CBDD_077] | Tên bước hiện tại rất dài: đầu chi tiết còn gọn một hàng không | Đổi số |
| B | [CBDD_076] | [CBDD_078] | Nhãn bước đích và tên chuyển bước dài trong dòng trùng đích | Đổi số |
| B | [CBDD_077] | [CBDD_079] | Modal + danh sách dài: dropdown có bị cắt bởi khung Modal không | Đổi số |
| B | [CBDD_078] | [CBDD_080] | Dropdown đang mở với danh sách cũ trong khi tác vụ đã bị người khác chuyển bước | Đổi số |
| B | [CBDD_079] | [CBDD_081] | Bấm chọn một chuyển bước hai lần liên tiếp | Đổi số |
| B | [CBDD_080] | [CBDD_082] | Hai người chuyển cùng một tác vụ gần như cùng lúc sang hai bước khác nhau | Đổi số |
| B | [CBDD_081] | [CBDD_083] | Mở lại dropdown khi yêu cầu chuyển bước đang xử lý (mạng chậm) | Đổi số |
| B | [CBDD_082] | [CBDD_084] | Điều hướng ↑ / ↓ ở đầu / cuối danh sách và phím Home / End | Đổi số |
| B | [CBDD_083] | [CBDD_085] | Nhấn Tab khi danh sách đang mở và bấm ra ngoài: focus đi về đâu | Đổi số |
| B | [CBDD_084] | [CBDD_086] | Nhãn từng dòng trong danh sách và thông báo kết quả có được trình đọc màn hình nhận | Đổi số |
| B | [CBDD_085] | [CBDD_087] | Kéo thẻ sang cột của chuyển bước mà người dùng không thuộc nhóm được bấm: chặn kéo hay thả rồi báo | Đổi số; chỉ còn ĐO & GHI (Chờ Q-15), vế "giữ nguyên bước" chuyển sang [CBDD_075] |
| B | [CBDD_086] | [CBDD_088] | Kéo thẻ sang cột mà bước hiện tại không có chuyển bước tới: chặn kéo hay thả rồi báo | Đổi số; chỉ còn ĐO & GHI (Chờ Q-15), vế "giữ nguyên bước" chuyển sang [CBDD_076] |
| B | [CBDD_087] | [CBDD_089] | Quét axe vùng đầu chi tiết và dropdown đang mở ở 3 dạng mở | Đổi số |
| B | [CBDD_088] | [CBDD_090] | Quyền bị thu hồi sau khi form hỏi thêm đã mở, trước khi xác nhận | Đổi số |
| B | — | [CBDD_091] | Người dùng thuộc nhiều nhóm (một nhóm được bấm, một nhóm không): chuyển bước giới hạn nhóm có hiện không | Mới; Trace `BR-03 (liên quan) · AC-04`; Chờ Q-19 (SF-6a); cần U-MULTI (xin Q-07) |

Tham chiếu chéo đã đổi theo số mới trong `HRM-CHUYEN-BUOC-DROPDOWN.md`: Precondition "Như [CBDD_078]" → "Như [CBDD_080]" ở [CBDD_081]–[CBDD_083]; bảng Câu hỏi cần chốt (Q-05, Q-07, Q-11, Q-13, Q-15, Q-16, Q-19, Q-20); Thống kê; ma trận BR → case (thêm dòng BR-04 dùng chung nghiệp vụ với kéo thả) và AC → case (AC-13 thêm [CBDD_075], [CBDD_076]); Quy ước dữ liệu; Lịch sử cập nhật.
