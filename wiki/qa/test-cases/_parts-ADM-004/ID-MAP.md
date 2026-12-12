# ID-MAP — ADM-004 (gộp 9 part → `wiki/qa/test-cases/ADM-004.md`)

> Bước gộp Phase 3 /qa-orchestrator ngày 12/12/2026 (qa-test-case-writer). File part `ADM-004-P1.md` … `P9.md` giữ nguyên làm nguồn. **ID không đánh lại**: mỗi case giữ đúng `[CDGG_NNN]` của part (dải 70 số / part, có khoảng trống). Bảng nhóm A / nhóm B trong file gộp sắp theo ID.

**Tổng:** 360 case ở 9 part (A 272 / B 88) → **357 case** (A 269 / B 88). Loại do trùng hẳn: **3** ([CDGG_424], [CDGG_450] nhóm A; [CDGG_568] nhóm A). Chuyển nhóm A ↔ B: 0. Case mới: 0. **Sau review (2026-12-12, SF-6): thêm 1 case mới [CDGG_247] (P4, nhóm A) → 358 case (A 270 / B 88)** — xem mục "Case thêm sau review" cuối file.

| Part | Dải part | Dải ID dùng | Nhóm A (file gộp) | Nhóm B (file gộp) | Bỏ do trùng | Vào file gộp |
| --- | --- | --- | ---: | ---: | --- | ---: |
| P1 | 001–070 | 001–032 | 25 | 7 | — | 32 |
| P2 | 071–140 | 071–105 | 28 | 7 | — | 35 |
| P3 | 141–210 | 141–160 | 16 | 4 | — | 20 |
| P4 | 211–280 | 211–247 | 30 (part 29 + 1 sau review) | 7 | — | 37 |
| P5 | 281–350 | 281–327 | 36 | 11 | — | 47 |
| P6 | 351–420 | 351–404 | 41 | 13 | — | 54 |
| P7 | 421–490 | 421–466 | 36 (part 38) | 8 | [CDGG_424], [CDGG_450] | 44 |
| P8 | 491–560 | 491–540 | 41 | 9 | — | 50 |
| P9 | 561–630 | 561–600 | 17 (part 18) | 22 | [CDGG_568] | 39 |

## Rà trùng — ID bị loại → ID giữ

Quy tắc (orchestrator): chỉ loại khi kiểm **đúng cùng một điều** (cùng tiền điều kiện + bước + điều assert); khác góc kiểm / khác dữ liệu thì giữ. Rà bằng script (độ giống Steps + Data + Expected giữa các part khác nhau) + đọc tay các cặp trên ngưỡng.

| ID loại | ID giữ | Lý do | Xử lý ở case giữ lại |
| --- | --- | --- | --- |
| [CDGG_424] (P7) | [CDGG_289] (P5) | Cùng DN-DC1 (3.000) Cộng 500 lý do "Bù lỗi" → 3.500, không toast; 289 bao trọn 424 (AC27 vế Admin "không toast", 10D) | Trace thêm `AC27 · 10D`; bước 4 thêm "quan sát toàn màn hình Admin trong 10 giây"; Note ghi gộp (`A004:558`, `:463`) |
| [CDGG_450] (P7) | [CDGG_310] (P5) | Cùng thao tác để trống Số điểm → lỗi tại chỗ, không toast (10D "Sai dữ liệu điều chỉnh → Lỗi tại chỗ") | Trace thêm `10D`; bước 3 thêm "quan sát 10 giây"; Expected thêm "không hiện toast;"; Note ghi gộp kèm `A004:462` |
| [CDGG_568] (P9, hồi quy R3) | [CDGG_516] (P8, X-02) | Cùng sửa Điểm G-RB 1.000 → 2.000, số dư 700 → 6.000, hạn giữ, nhãn "Cập nhật điểm gói CDGG-RB" | Note 516 ghi gộp; hồi quy R3 vế "đặt lại ghi vào lịch sử" tính bằng 516 |

## Các cặp đã rà, giữ cả hai

| Cặp | Quyết định | Lý do |
| --- | --- | --- |
| P5 [CDGG_290] / [CDGG_291] ↔ P6 [CDGG_385] / [CDGG_386] / [CDGG_364] | Giữ | 290 / 291 thao tác điều chỉnh trực tiếp rồi xem dòng lịch sử / Nhật ký; 385 / 386 đọc dòng seed R-DC của DN-LON (chỉ đọc); 364 kiểm Nhật ký *Yêu cầu ghi* bị từ chối khi mất quyền — khác dữ liệu và điều assert |
| P7 [CDGG_421] / [CDGG_427] ↔ P8 [CDGG_491]–[CDGG_501] | Giữ | 421 AC27 trên DN-TB1 (nội dung PU-01); 427 thành viên cùng workspace không nhận; 491–501 AC25 cô lập workspace — khác điều assert |
| P8 [CDGG_492] / [CDGG_493] / [CDGG_498] ↔ P7 | Giữ | 492 / 493 / 498 sở hữu AC25 (493 thêm kiểm không lộ tên / số DN-WB; 498 gộp PU-01 khác workspace); P7 kiểm PU-01 trong một workspace |
| P8 [CDGG_511] ↔ P5 [CDGG_299] | Giữ | 511 số dư về 0 do Goni trừ trước (AC35); 299 seed số dư 0 sẵn — khác nguyên nhân |
| P8 [CDGG_512] ↔ [CDGG_516] | Giữ | 512 workspace có khoản chờ (AC36); 516 không có khoản chờ (X-02) |
| P9 [CDGG_565] ↔ P4 [CDGG_237]–[CDGG_239] | Giữ | 565 A2 không có quyền Đ (hồi quy R2, so baseline); 237–239 A1 có ô Cộng điểm |
| P5 [CDGG_302] ↔ P8 [CDGG_508] | Giữ | 302 nhập Trừ trước khi Goni trừ (số dư đổi lúc hộp thoại mở); 508 Goni trừ đồng thời — khác thứ tự |
| P4 [CDGG_222] ↔ P9 [CDGG_564] | Giữ | 564 thêm đối chiếu baseline hồi quy (GA-26 / GA-27), người bấm A2 |
| P2 [CDGG_092] ↔ P3 [CDGG_149] | Giữ | 092 AC09 (rơi về Free, "Điểm gói Miễn phí"); 149 AC14 (chu kỳ Free tính từ ngày rơi về) |
| P7 [CDGG_446]–[CDGG_448] ↔ P6 [CDGG_363]–[CDGG_365] | Giữ | Ngoại lệ 06 tách vế: P7 toast TB-03 + hộp thoại đóng; P6 nút / ô ẩn + Nhật ký |
| P4 [CDGG_219] ↔ P7 [CDGG_445] ↔ [CDGG_458] | Giữ | 219 AC17 ô tắt; 445 lỗi hệ thống khi đổi gói (thử lại); 458 đổi gói tay không thông báo (Quy tắc 13) — khác điều assert |

## Mã Q / GA tạm → chính thức

| Mã tạm | Mã chính thức | Ghi chú |
| --- | --- | --- |
| Q-P1-01 | Q-21 |  |
| Q-P1-02 | Q-22 | gộp trùng ý |
| Q-P1-03 | Q-23 |  |
| Q-P1-04 | Q-24 | gộp trùng ý |
| Q-P2-01 | Q-24 | gộp trùng ý |
| Q-P2-02 | Q-25 |  |
| Q-P2-03 | Q-26 |  |
| Q-P3-01 | Q-27 |  |
| Q-P3-02 | Q-28 |  |
| Q-P4-01 | Q-29 |  |
| Q-P4-02 | Q-30 |  |
| Q-P4-03 | Q-31 | gộp trùng ý |
| Q-P5-01 | Q-31 | gộp trùng ý |
| Q-P5-02 | Q-32 |  |
| Q-P5-03 | Q-33 |  |
| Q-P5-04 | Q-34 |  |
| Q-P6-01 | Q-35 | gộp trùng ý |
| Q-P6-02 | Q-36 |  |
| Q-P6-03 | Q-22 | gộp trùng ý |
| Q-P6-04 | Q-37 |  |
| Q-P6-05 | Q-38 |  |
| Q-P7-01 | Q-19(d) | không đánh số mới — nhập Q-19(d) (thời điểm hiện TB-03) |
| Q-P8-01 | Q-35 | gộp trùng ý |
| Q-P8-02 | Q-39 |  |
| Q-P8-03 | Q-40 |  |
| Q-P9-01 | Q-41 |  |
| Q-P9-02 | Q-42 |  |
| Q-P9-03 | Q-43 |  |
| GA-P3-01 | GA-17 | chờ Hồng duyệt |
| GA-P4-01 | GA-18 | chờ Hồng duyệt |
| GA-P5-01 | GA-19 | chờ Hồng duyệt |
| GA-P5-02 | GA-20 | chờ Hồng duyệt |
| GA-P6-01 | GA-21 | chờ Hồng duyệt |
| GA-P7-01 | GA-22 | chờ Hồng duyệt |
| GA-P7-02 | GA-23 | chờ Hồng duyệt |
| GA-P7-03 | GA-24 | chờ Hồng duyệt |
| GA-P8-01 | GA-25 | chờ Hồng duyệt |
| GA-P9-01 | GA-26 | chờ Hồng duyệt |
| GA-P9-02 | GA-27 | chờ Hồng duyệt |
| GA-P9-03 | GA-28 | chờ Hồng duyệt |
| — (sau review, SF-6) | GA-29 | chờ Hồng duyệt — đổi gói tay bật ô sang gói 0 điểm áp 3a qua `A004:143`; case [CDGG_247] |

## Seed tạm → mã chính thức (TP-ADM-004 mục 3.2 (h))

| Mã tạm | Mã chính thức | Ghi chú |
| --- | --- | --- |
| S-P1-01 | DN-MUA8 |  |
| S-P1-02 | DN-MOI2 |  |
| S-P1-03 | DN-MOI3 |  |
| S-P2-01 | DN-ID1b |  |
| S-P2-02 | DN-ID3b |  |
| S-P2-03 | DN-GH1b |  |
| S-P2-04 | DN-AT1b |  |
| S-P2-05 | DN-AT1c |  |
| S-P2-06 | DN-GH1c |  |
| S-P2-07 | DN-ID3c |  |
| S-P2-08 | DN-GH1d |  |
| S-P2-09 | DN-GH4 |  |
| S-P2-10 | DN-HET2b |  |
| S-P2-11 | DN-GH5 |  |
| S-P2-12 | DN-GH1e |  |
| S-P2-13 | DN-NS1 |  |
| S-P2-14 | DN-HET8 |  |
| S-P2-15 | DN-HET9 |  |
| S-P2-16 | DN-HET1b |  |
| S-P2-17 | DN-GH6 |  |
| S-P2-18 | DN-HET3b |  |
| S-P2-19 | DN-HET1c |  |
| S-P2-20 | DN-GH1f |  |
| S-P2-21 | DN-GH1g |  |
| S-P2-22 | DN-ID1c |  |
| S-P2-23 | T-SK |  |
| S-P3-01 | DN-FREE7 |  |
| S-P3-02 | DN-FREE8 |  |
| S-P3-03 | DN-FREE1b |  |
| S-P3-04 | DN-BF1b |  |
| S-P3-05 | DN-FREE9 |  |
| S-P3-06 | DN-FREE1c |  |
| S-P3-07 | DN-BF1c |  |
| S-P4-01 | DN-TC6 |  |
| S-P4-02 | DN-DG9 |  |
| S-P4-03 | DN-TC7 |  |
| S-P4-04 | DN-DG10 |  |
| S-P4-05 | DN-DG11 |  |
| S-P5-01 | DN-DC1a / DN-DC1b / DN-DC1c (tuỳ chọn) |  |
| S-P6-01 | chi tiết DN-LON (45 giao dịch, dòng neo R-MUA / R-DC / R-DG / R-HH) — TP 3.2 (h) | giá trị tự đặt — cần Dev xác nhận |
| S-P6-02 | DN-0D — TP 3.2 (h) |  |
| S-P6-03 | DN-IMM — TP 3.2 (h) |  |
| S-P6-04 | quy ước tài khoản A6 / A7 / A1 — TP 3.2 (h) |  |
| S-P7-01 | bổ sung DN-ER1 (G-CB · 1 · 400 · 20/12/2026) — TP 3.2 (h) |  |
| S-P7-02 | DN-TQ1 |  |
| S-P7-03 | chủ DN-ER2 ở OWN-1 — TP 3.2 (h) |  |
| S-P8-01 | OWN-WAB |  |
| S-P8-02 | DN-WC |  |
| S-P8-03 | DN-QT03F / DN-QT03C / DN-QT03T |  |
| S-P8-04 | A9 (A1 + quyền Quản lý gói dịch vụ ADM-003) |  |
| S-P9-01 | DN-R1a / DN-R1b / DN-R1c / DN-R1d (S-P9-01a…d) |  |
| S-P9-02 | DN-R5 có chủ OWN-1 + DN-R5b |  |
| S-P9-03 | DN-P9N |  |
| S-P9-04 | DN-EX5 |  |
| S-P9-05 | DN-P9O |  |
| S-P9-06 | DN-PF1 |  |
| S-P9-07 | DN-PF2 |  |
| S-P9-08 | DN-R3 |  |
| S-P9-09 | bổ sung hạn DN-R2 (20/12/2026) |  |
| S-P9-10 | A9 (+ quyền quản lý Kỳ thanh toán ADM-002) |  |

## Case thêm sau review (không có trong file part)

| ID mới | Part / dải | Nhóm | Nguồn | Ghi chú |
| --- | --- | --- | --- | --- |
| [CDGG_247] | P4 · dải 211–280 (số trống đầu tiên sau 246) | A | Tách vế "số dư = 0, \"Hết hạn\" điểm cũ, hạn = hết kỳ mới" của [CDGG_241] (nhóm B) theo `REVIEW-ADM-004.md` SF-6; trích `A004:143`, `:157`, `:325` | Viết thẳng vào `ADM-004.md` ngày 2026-12-12 (dọn should-fix sau review 91); file `ADM-004-P4.md` không đổi. Phủ có điều kiện GA-29 (chờ duyệt). [CDGG_241] giữ phần đo & ghi (chữ dòng xem trước, nhãn / số điểm dòng 0 điểm) |
