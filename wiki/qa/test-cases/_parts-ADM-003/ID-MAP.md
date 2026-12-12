# ID-MAP — ADM-003 (gộp 8 part → `wiki/qa/test-cases/ADM-003.md`)

**Tổng:** 365 case ở 8 part → **358 case** sau gộp (A 261 / B 97); **loại 7** do trùng hẳn. **Không đánh lại số** — ID giữ nguyên `[DGGD_NNN]` như part (ID cũ = ID mới).

## Rà trùng — ID bị loại → ID giữ

| ID loại | ID giữ | Lý do |
| --- | --- | --- |
| [DGGD_112] (P2) | [DGGD_048] (P1) | Cùng đo chữ dòng Điểm GOni ở chi tiết gói 0 điểm + hậu tố "/ kỳ" gói không giới hạn thời gian (ĐO & GHI); gói P-0D dùng thay "QA 0 điểm" đều được |
| [DGGD_235] (P4) | [DGGD_092] (P2) | Cùng Huỷ hộp thoại xác nhận → Nhật ký không có dòng "Sửa Gói dịch vụ" / "Đặt lại điểm GOni" mới, số dư 5 DN không đổi (AC14); 092 thêm Trace AC19 (liên quan) |
| [DGGD_252] (P4) | [DGGD_166] (P3) | Bản ĐO & GHI cùng tiền điều kiện + bước với 166 (DN hết hạn trong lúc hộp thoại xác nhận mở) |
| [DGGD_311] (P5) | [DGGD_231] (P4) | Bản ĐO & GHI của "DN trước = sau vẫn ghi Nhật ký"; `A003:224` đã trả lời nên giữ bản assert 231 |
| [DGGD_374] (P6) | [DGGD_010] (P1) | Cùng kiểm gói Đang bán 0 điểm không có dòng điểm trên /plan; 010 thêm Trace Quy tắc 13 (kể cả "0 điểm GOni / người dùng") |
| [DGGD_494] (P8) | [DGGD_157] (P3) | Hồi quy chặn xoá gói còn DN trùng bước / Expected của 157; ghi chú gộp ở Note 157 |
| [DGGD_511] (P8) | [DGGD_073] (P2) | Cùng kiểm N ở dòng phụ hộp thoại sửa = hộp thoại xác nhận = Phân bố gói (độ giống 0,76); ghi chú gộp ở Note 073 |

## Các cặp đã rà, giữ cả hai

| Cặp | Quyết định | Lý do |
| --- | --- | --- |
| P7 [DGGD_436] ↔ P2 [DGGD_078] | Giữ | 436: nhập điểm lần đầu cho gói có sẵn (Nhật ký 0 → 1.000); 078: sửa 1.000 → 2.000 gói 0 DN — khác dữ liệu và vế Nhật ký |
| P7 [DGGD_440] / [DGGD_441] ↔ P2 [DGGD_083] / [DGGD_096] (Quy tắc 08) | Giữ | 440/441 đổi Kỳ thanh toán (riêng / kèm Điểm); 083 sửa Giá, 096 sửa Tên + Điểm — khác trường |
| P7 [DGGD_424] / [DGGD_427] ↔ P3 AC26 | Giữ | 424/427 kiểm mất quyền (không đổi gì, TB-03); P3 AC26 kiểm đặt lại thành công |
| P7 [DGGD_443] ↔ P6 AC03 | Giữ | 443 đổi kỳ Tháng → Năm giữ 1.000 (Quy tắc 03, Q-52); P6 kiểm hiển thị /plan chung |
| P6 [DGGD_353] ↔ P8 [DGGD_513] / P3 | Giữ | 353 chuỗi Admin → /plan (điểm + "Tổng"); 513 E2E đủ số dư → /plan → đẩy + chuông → /goni |
| P5 [DGGD_308] / [DGGD_309] / [DGGD_296] ↔ P3 AC26 (và P3 [DGGD_172]) | Giữ | P5 assert PU-01 theo người nhận / gộp theo DN / không lọt tenant; P3 assert số dư. 172 ↔ 309 gần giống nhưng 172 ở bối cảnh đặt lại P3 (multi-tenant), 309 ở bối cảnh thông báo — giữ, chưa đạt mức trùng hẳn |
| P3 [DGGD_165] ↔ P4 AC19 | Giữ | 165 đếm lại N = 6 sau khi DN-E mua giữa chừng; P4 kiểm Nhật ký / Huỷ |
| P4 [DGGD_229] / [DGGD_231] / [DGGD_232] ↔ P3 AC12 / AC26, P5 AC34 | Giữ | P4 assert nội dung dòng Nhật ký (trước / sau, nguồn, phạm vi DN); P3 assert số dư; P5 assert thông báo |
| P4 [DGGD_227] / [DGGD_233] ↔ P1 AC04 | Giữ | 227: 1 + 5 dòng Nhật ký; 233: hai lần đặt lại liên tiếp giữ hai bộ; P1 AC04 kiểm lưu Điểm |
| P4 [DGGD_225] ↔ [DGGD_238] | Giữ | 225 nhấp đúp Lưu gói (một hộp thoại); 238 nhấp đúp nút xác nhận (một lần đặt lại) |
| P4 [DGGD_244] / [DGGD_249] / [DGGD_251] ↔ P3 AC16 | Giữ | 244 hai admin xác nhận gần cùng lúc; 249 hộp thoại sửa giữ số lỗi thời; 251 DN-E mua đúng lúc xác nhận — khác kịch bản; chỉ [DGGD_252] trùng hẳn 166 → loại |
| P2 [DGGD_074]–[DGGD_077] / [DGGD_107]–[DGGD_110] ↔ P1 AC01 / AC02 | Giữ | P2 kiểm form Sửa; P1 kiểm form Tạo / hiển thị |
| P8 [DGGD_495] / [DGGD_496]–[DGGD_498] / [DGGD_501] / [DGGD_502] / [DGGD_512] / [DGGD_513] ↔ P1 / P2 / P3 / P5 / P6 | Giữ | Hồi quy R1–R6 (giữ nguyên hành vi cũ so baseline GA-17 / chuỗi E2E), khác case chức năng gốc; chỉ 494, 511 trùng hẳn → loại |

## Mã Q / GA tạm → chính thức

| Mã tạm | Mã chính thức | Ghi chú |
| --- | --- | --- |
| Q-P1-01 | Q-23 | — |
| Q-P1-02 + Q-P2-06 | Q-24 | gộp |
| Q-P1-03 + Q-P2-03 + Q-P8-01 | Q-25 | gộp |
| Q-P1-04 | Q-26 | — |
| Q-P2-01 | Q-27 | — |
| Q-P2-02 | Q-28 | — |
| Q-P2-04 | Q-29 | — |
| Q-P2-05 | Q-30 | — |
| Q-P3-01 | Q-31 | — |
| Q-P3-02 | Q-32 | — |
| Q-P3-03 | Q-33 | — |
| Q-P3-04 | Q-34 | — |
| Q-P4-01 | Q-35 | — |
| Q-P4-02 | Q-36 | — |
| Q-P4-03 | Q-37 | — |
| Q-P4-04 | Q-38 | — |
| Q-P4-05 | Q-39 | — |
| Q-P5-02 | Q-40 | — |
| Q-P5-03 | Q-41 | — |
| Q-P5-04 | Q-42 | — |
| Q-P5-05 | Q-43 | — |
| Q-P5-06 | Q-44 | — |
| Q-P6-01 | Q-45 | — |
| Q-P6-02 | Q-46 | — |
| Q-P6-03 | Q-47 | — |
| Q-P6-04 | Q-48 | — |
| Q-P7-01 | Q-49 | — |
| Q-P7-02 | Q-50 | — |
| Q-P7-03 | Q-51 | — |
| Q-P7-04 | Q-52 | — |
| Q-P7-05 | Q-53 | — |
| Q-P8-03 | Q-54 | — |
| Q-P8-04 | Q-55 | — |
| Q-P8-05 | Q-56 | — |
| Q-P8-06 | Q-57 | — |
| Q-P8-07 | Q-58 | — |
| Q-P8-02 | Q-19 (mở rộng) | ví dụ AC30 `A003:486` A "2.000" vênh A 3 người = 6.000 |
| Q-P5-01 | — (đóng) | `A003:224` đã trả lời: DN trước = sau vẫn ghi Nhật ký; không đánh số |
| GA-P5-01 | GA-16 | chờ Hồng duyệt; case [DGGD_297] KHÔNG tính phủ |
| GA-P8-01 | GA-17 | chờ Hồng duyệt; 13 case hồi quy KHÔNG tính phủ |

Ghi chú: Q-P4-01 (Nhật ký khi đặt lại thất bại) không cùng ý Q-P5-01 → giữ riêng thành Q-35.
