# ID-MAP — ADM-002: ID part → file gộp, Q / GA tạm → mã chính thức

> Bước gộp Phase 3 /qa-orchestrator ngày 12/12/2026 (qa-test-case-writer). File gộp: `wiki/qa/test-cases/ADM-002.md`. File part giữ nguyên làm nguồn. **ID không đánh lại**: mỗi case giữ đúng `[KYTT_NNN]` của part (dải part có khoảng trống, ví dụ 039–050 không dùng). Bảng nhóm A / nhóm B trong file gộp sắp theo ID.

Tổng: 430 dòng part → **428 case** (nhóm A 322, nhóm B 106). Bỏ do trùng: **2** ([KYTT_296], [KYTT_176]). Chuyển nhóm A ↔ B: **0**. Case mới: 0. Sau review loop 0 (sửa ở loop 1): thêm 1 case **[KYTT_619]** → **429 case** (nhóm A 322, nhóm B 107) — xem mục "Case mới sau bước gộp".

| Part | Tên | Nhóm A (dòng part) | Nhóm B (dòng part) | Bỏ do trùng | Vào file gộp |
| --- | --- | ---: | ---: | --- | ---: |
| P1 | Danh sách | 38 | 13 | — | 51 |
| P2 | Thêm kỳ | 37 | 9 | — | 46 |
| P3 | Validation | 43 | 13 | [KYTT_176] | 55 |
| P4 | Chi tiết + Sửa kỳ | 42 | 12 | — | 54 |
| P5 | Xoá + Chuyển Ngừng dùng | 32 | 15 | [KYTT_296] | 46 |
| P6 | Quyền | 35 | 7 | — | 42 |
| P7 | Nhật ký + toast chung | 31 | 11 | — | 42 |
| P8 | Tích hợp form Gói / app khách + migration | 39 | 8 | — | 47 |
| P9 | Xuyên nhóm | 27 | 18 | — | 45 |

## ID bị loại (trùng hẳn) → ID giữ lại

Quy tắc (orchestrator): chỉ loại khi trùng hẳn — cùng tiền điều kiện + bước + điều assert; khác góc kiểm thì giữ.

| ID bị loại | Part | ID giữ lại | Part | Lý do | Xử lý ở case giữ lại |
| --- | --- | --- | --- | --- | --- |
| [KYTT_296] | P5 Xoá | [KYTT_364] | P6 Quyền | Cùng R4 (Xem + Xoá, không Sửa) + K1 "Tháng" Đang dùng 5 gói; cùng bước mở chi tiết → Xoá → quan sát nút; cùng assert hộp chặn chỉ có "Đóng" (`A002:176`). Chính writer P5 / P6 đã ghi "trùng, giữ một". Giữ 364 vì AC36 thuộc part Quyền và 364 có thêm bước Đóng → kỳ còn nguyên | Thêm vào bước 4 assert "không có nút Xoá kỳ thanh toán" (của 296); Trace thêm NL14; Note ghi hấp thụ 296 |
| [KYTT_176] | P3 Validation | [KYTT_017] | P1 Danh sách | Cùng R5 + K4 (Thứ tự 1, 2, 2, 7) + kiểu Lưới + sắp xếp mặc định "Thứ tự hiển thị"; cùng assert thứ tự "Tháng, Nửa năm, Quý, Năm" (AC12). 176 nằm trọn trong 017 (017 thêm bước đổi sắp xếp rồi chọn lại) | Trace 017 thêm AC12 (đầu), ưu tiên P2 → P1, Nguồn thêm `A002:600`; Note ghi hấp thụ 176 |

## Cặp đã rà nhưng giữ cả hai (khác góc kiểm)

| Cặp | Quyết định | Lý do |
| --- | --- | --- |
| [KYTT_366] (P6) ↔ [KYTT_288] (P5) | Giữ cả hai | 366 = R4 thấy nút Xoá + hộp xác nhận (ma trận quyền AC37); 288 = R5 bấm Huỷ (NL04). Khác tài khoản, khác điều assert |
| [KYTT_364] ↔ [KYTT_292], [KYTT_291], [KYTT_303] (P5) | Giữ | 291 / 292 = R5 có nút Chuyển, mở từ bảng / trang chi tiết riêng; 303 = kỳ Ngừng dùng có gói (AC32). Khác quyền / dữ liệu / màn (độ giống script 0,61–0,65) |
| [KYTT_510], [KYTT_513] (P8) ↔ [KYTT_566], [KYTT_571]–[KYTT_573] (P9) | Giữ cả hai; Note 510 ghi giao nhau | 510 tạo kỳ + gói qua UI rồi đi xuyên form Gói → danh sách gói → app khách (QT10); 571–573 dùng seed KB1, kiểm từng màn (bất biến GA-11). 513 = dòng phụ "Hiện sau giá gói" ở hộp **Thêm** với ký hiệu mở thẻ; 566 = hộp **Sửa** với KB1 |
| [KYTT_562], [KYTT_563] (P9) ↔ [KYTT_024], [KYTT_025], [KYTT_219], [KYTT_220] (P1 / P4) | Giữ | 562 / 563 kiểm hiển thị an toàn chuỗi đặc biệt KB1 / KB2 ở Danh sách / Bảng / trang chi tiết riêng (GA-11); P1 / P4 kiểm bố cục và chữ với dữ liệu thường |
| [KYTT_587] (P9) ↔ [KYTT_023]–[KYTT_025] (P1), [KYTT_211], [KYTT_234] (P4), [KYTT_291] (P5) | Giữ | 587 là một lượt nhất quán "5 gói" xuyên 6 màn (QT13); các case kia kiểm từng màn riêng với điều assert riêng |
| [KYTT_143] (P3) ↔ [KYTT_105], [KYTT_106] (P2) | Giữ | 105 = rời ô Tên **trống chưa gõ**; 143 = gõ 3 dấu cách rồi rời ô (vế trim QT01); 106 = ô Thứ tự. Khác dữ liệu; câu hỏi chung gộp thành Q-29 |
| [KYTT_017] (P1) ↔ [KYTT_175] (P3) | Giữ | 175 = thêm kỳ mới trùng Thứ tự rồi xem vị trí (QT05 khi Thêm); 017 = dữ liệu K4 có sẵn |
| [KYTT_249]–[KYTT_253] (P4 hộp Sửa) ↔ [KYTT_100]–[KYTT_104], [KYTT_097]–[KYTT_099] (P2 hộp Thêm) | Giữ | Khác hộp thoại (10C vế hộp Sửa: tiêu đề, nút Lưu kỳ, ô Tên chọn sẵn) |
| [KYTT_123] (P2) ↔ [KYTT_202] (P3) | Giữ cả hai (nhóm B); Note hai chiều | Cùng race trùng Tên 2 phiên; 123 dùng "Quý" / "quý" (khác hoa thường), 202 dùng tên giống hệt. Câu hỏi chung Q-30, GA-16 |
| [KYTT_299] (P5) ↔ [KYTT_438] (P7) | Giữ; Note 438 | Cùng thao tác Chuyển sang Ngừng dùng ở hộp chặn; 299 assert trạng thái + nhật ký (AC31), 438 assert không toast ≥ 10 giây (AC43) |
| [KYTT_255] (P4) ↔ [KYTT_312] (P5) | Giữ | 255 = sửa kỳ đã bị xoá → TB-05 (AC28); 312 = xoá kỳ đã bị xoá → TB-07 (AC49) |
| [KYTT_163] (P3) ↔ [KYTT_242] (P4) | Giữ | 163 = đổi hoa thường Tên chính kỳ (GA-10); 242 = chuyển Trạng thái qua Sửa (§7) |

Ngoài các cặp orchestrator nêu, đã so độ giống (Precondition + Steps + Expected) giữa mọi cặp case khác part bằng script; mọi cặp ≥ 0,6 đã nằm trong bảng trên.

## Chuyển nhóm / giữ nhóm

- Không case nào chuyển A ↔ B. Kiểm bằng script: mọi case nhóm A trace ít nhất 1 mục có nguồn spec (AC / QT / NL / TB / LP / §7 / 8x / 10x / bước luồng); không case nhóm A nào chỉ trace GA mới hoặc có Expected "ĐO & GHI".
- [KYTT_311] (mất kết nối khi Chuyển → TB-09): **giữ nhóm A** theo quyết định orchestrator — tiêu đề nhánh `A002:178` (2e2a11a) ghi thẳng "Lỗi hệ thống hoặc mất kết nối" (chữ spec thắng GA-08). Note đã ghi lại.

## Trạng thái phủ đổi ở bước gộp

| ID | Trước (part) | Sau (file gộp) |
| --- | --- | --- |
| [KYTT_498] | Nhóm A tính phủ; Note "nếu form chặn lưu thì ghi bug + hỏi BA (Q-P8-06)" — GA-P8-02 chỉ ở mục đề xuất | **KHÔNG tính phủ (chờ duyệt GA-25)**; Trace thêm GA-25; bước 3 gắn `[giả định GA-25, chờ duyệt]` |
| [KYTT_237], [KYTT_238], [KYTT_246] | Tính phủ có điều kiện GA-P4-04 | Vế chữ chú thích số gói ≠ 5 chưa tính phủ (chờ duyệt GA-20); vế khoá Số tháng tính phủ; Trace thêm GA-20 |
| [KYTT_308], [KYTT_310], [KYTT_312] | "Áp GA-P5-01 (mã tạm, chưa duyệt) cho dòng bước 5" | "Áp GA-21 (chờ Hồng duyệt — vế đó chưa tính phủ)"; Expected `[giả định GA-21, chờ duyệt]` |
| [KYTT_439], [KYTT_440], [KYTT_442]–[KYTT_445] | Trace / Note "áp GA-06" cho vế "thao tác lỗi không ghi dòng nhật ký" (GA-06 đã duyệt chỉ nói thao tác bị từ chối) | Trace thêm GA-21; Note: vế đó chưa tính phủ (chờ duyệt GA-21), toast / dữ liệu còn lại tính phủ |
| [KYTT_373] | KHÔNG tính phủ (GA-P6-01) | Giữ KHÔNG tính phủ (GA-22, chờ duyệt) |
| [KYTT_030] | KHÔNG tính phủ (Chờ Q-P1-01; đề xuất GA-P1-01) | Giữ KHÔNG tính phủ (Chờ Q-25; GA-14 chờ duyệt) |
| [KYTT_529] | "Chờ một phần, KHÔNG tính phủ vế chạy lại" | Chuẩn hoá: "Chờ một phần: vế chạy lại chưa tính phủ, phần còn lại tính phủ" (để đếm "KHÔNG tính phủ" chỉ ra case Chờ toàn phần) |
| [KYTT_585] | "KHÔNG tính phủ cho phần Chờ — bước 3 tính phủ" | Chuẩn hoá: "Chờ một phần: phần Chờ (bước 2, 4) chưa tính phủ — bước 3 tính phủ" |
| [KYTT_528] | Note thiếu "cần build" | Thêm "cần build ADM-002 + bản sao dữ liệu K8 + script migration (Q-07)" (cả [KYTT_529]) |

Sửa hình thức khác (không đổi kỳ vọng): tách Expected dạng gộp bước ("1-2.", "1-4.", "2-3.") thành từng dòng số bước ở [KYTT_583], [KYTT_604], [KYTT_605], [KYTT_606], [KYTT_610], [KYTT_611], [KYTT_615], [KYTT_616]; dòng Expected không số của [KYTT_193] gắn vào bước 3; Precondition của 45 case 2 phiên thêm ký hiệu "phiên A = admin A; phiên B = phiên P2 (admin B)"; group row đổi tiền tố part ("A1 —", "A3.1 —"…) thành "P<n> · <tên part> —".

## Case mới sau bước gộp

| ID | Nhóm | Dải part | Nguồn | Ghi chú |
| --- | --- | --- | --- | --- |
| [KYTT_619] | B (QA bổ sung, ĐO & GHI) | P9 Xuyên nhóm (số kế tiếp sau ID lớn nhất 618) | Case mới loop 1, tách từ phần "số tháng" (Tháng = 1, Năm = 12) của [KYTT_586] theo MF-2 REVIEW-ADM-002 loop 0 | [KYTT_586] giữ nhóm A, chỉ còn "hạn dùng = ngày hết hạn của kỳ" + so baseline GA-29; [KYTT_619] Trace `R8 (liên quan) · QT18 (liên quan) · QT12 (liên quan) · GA-29 · Q-09`, không tính phủ |

## Mã Q tạm → chính thức (Q-25…Q-62)

| Mã tạm | Mã chính thức | Ghi chú |
| --- | --- | --- |
| Q-P1-01 | Q-25 |  |
| Q-P1-02 | Q-26 |  |
| Q-P1-03 | Q-27 |  |
| Q-P2-01 | Q-28 |  |
| Q-P2-02 | Q-29 | gộp với Q-P3-05 (kiểm khi rời ô) |
| Q-P2-03 | Q-30 | race trùng Tên; P3 dùng Q-04 cho cùng ý ([KYTT_202]) → nay gắn thêm Q-30 |
| Q-P2-04 | Q-31 |  |
| Q-P2-05 | Q-32 |  |
| Q-P3-01 | Q-33 |  |
| Q-P3-02 | Q-34 |  |
| Q-P3-03 | Q-35 |  |
| Q-P3-04 | Q-36 |  |
| Q-P3-05 | Q-29 | gộp vào Q-29 |
| Q-P4-01 | Q-37 |  |
| Q-P4-02 | Q-38 | gộp với Q-P5-02 (trang chi tiết riêng / màn chưa tải lại sau khi kỳ bị xoá) |
| Q-P4-03 | Q-39 | gộp với Q-P7-05 (thế nào là "có thay đổi") |
| Q-P4-04 | Q-40 |  |
| Q-P4-05 | Q-41 |  |
| Q-P5-01 | Q-42 |  |
| Q-P5-02 | Q-38 | gộp vào Q-38 |
| Q-P5-03 | Q-43 |  |
| Q-P5-04 | Q-44 |  |
| Q-P5-05 | Q-02 | ⊂ Q-02 (cùng sửa / cùng chuyển) — không tạo Q mới |
| Q-P6-01 | Q-45 | gộp với Q-P9-01 (SSO không vai trò: chữ từ chối, nơi ghi lại) |
| Q-P6-02 | Q-46 |  |
| Q-P6-03 | Q-47 |  |
| Q-P6-04 | Q-48 |  |
| Q-P7-01 | Q-49 |  |
| Q-P7-02 | Q-50 |  |
| Q-P7-03 | Q-51 |  |
| Q-P7-04 | Q-52 |  |
| Q-P7-05 | Q-39 | gộp vào Q-39 |
| Q-P8-01 | Q-53 |  |
| Q-P8-02 | Q-54 |  |
| Q-P8-03 | Q-55 |  |
| Q-P8-04 | Q-56 |  |
| Q-P8-05 | Q-57 |  |
| Q-P8-06 | Q-58 |  |
| Q-P9-01 | Q-45 | gộp vào Q-45 |
| Q-P9-02 | Q-59 |  |
| Q-P9-03 | Q-60 |  |
| Q-P9-04 | Q-61 |  |
| Q-P9-05 | Q-62 |  |

43 mã tạm → 38 Q mới (Q-25…Q-62) + 1 mã nhập vào Q-02.

## Mã GA tạm → chính thức (GA-14…GA-29) — CHƯA được Hồng duyệt

| Mã tạm | Mã chính thức | Loại | Ghi chú |
| --- | --- | --- | --- |
| GA-P1-01 | GA-14 | Đổi kỳ vọng |  |
| GA-P2-01 | GA-15 | Đổi kỳ vọng |  |
| GA-P2-02 | GA-16 | Đổi kỳ vọng |  |
| GA-P4-01 | GA-17 | Quy ước thực thi (không đổi Expected) |  |
| GA-P4-02 | GA-18 | Quy ước phạm vi assert (không đổi Expected) |  |
| GA-P4-03 | GA-19 | Quy ước phạm vi assert (không đổi Expected) |  |
| GA-P4-04 | GA-20 | Đổi kỳ vọng (một vế) |  |
| GA-P5-01 | GA-21 | Đổi kỳ vọng (một vế) | gộp GA-P5-01 + GA-P7-01 (thao tác không thành công không ghi dòng Thay đổi dữ liệu) |
| GA-P6-01 | GA-22 | Đổi kỳ vọng |  |
| GA-P7-01 | GA-21 | Đổi kỳ vọng (một vế) | gộp GA-P5-01 + GA-P7-01 (thao tác không thành công không ghi dòng Thay đổi dữ liệu) |
| GA-P7-02 | GA-23 | Quy ước thực thi (không đổi Expected) |  |
| GA-P8-01 | GA-24 | Quy ước phạm vi assert (không đổi Expected) |  |
| GA-P8-02 | GA-25 | Đổi kỳ vọng |  |
| GA-P8-03 | GA-26 | Quy ước dữ liệu (không đổi Expected) |  |
| GA-P8-04 | GA-27 | Quy ước thực thi (không đổi Expected) |  |
| GA-P9-01 | GA-28 | Quy ước thực thi (không đổi Expected) |  |
| GA-P9-02 | GA-29 | Quy ước thực thi (không đổi Expected) |  |

17 mã tạm → 16 GA mới. Danh sách đầy đủ + case ảnh hưởng: `ADM-002.md` mục "GA mới chờ Hồng duyệt" và `INTAKE-ADM-002.md` §9.
