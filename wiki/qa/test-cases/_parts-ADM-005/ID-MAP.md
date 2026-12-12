# ID-MAP — ADM-005 (gộp 6 part → `wiki/qa/test-cases/ADM-005.md`)

**Tổng:** 273 case ở 6 part → **272 case** sau gộp (A 187 / B 85); **loại 1** do trùng hẳn. **Không đánh lại số** — ID giữ nguyên `[CHTV_NNN]` như part (ID cũ = ID mới); số trống là phần dư của dải part (P1 044–070, P2 122–140, P3 193–210, P4 262–280, P5 318–350, P6 390–420) + ID bị loại.

## Rà trùng — ID bị loại → ID giữ

| ID loại | ID giữ | Lý do |
| --- | --- | --- |
| [CHTV_033] (P1, nhóm B) | [CHTV_118] (P2, nhóm B) | Cùng tiền điều kiện (CFG-STD, GIA-200, A1), cùng bước gõ "2147483647" vào ô Ảnh chưa rời ô, cùng kỳ vọng ĐO & GHI chuỗi quy đổi "≈ 429.496.729.400 ₫" (cắt / tràn / vỡ bố cục → finding). 118 làm thêm bước Lưu + tải lại nên chứa trọn 033; ghi chú gộp ở Note 118 |

Cách rà: script so độ giống mọi cặp case khác part (Jaccard token Precondition + Steps + Expected; SequenceMatcher Steps + Expected + Jaccard Purpose), đọc tay các cặp cao nhất và các cặp writer / BRIEF §8 nêu. Chỉ loại khi kiểm đúng cùng điều; khác góc (khác AC / BR, khác dữ liệu, khác thời điểm quan sát) thì giữ.

## Các cặp đã rà, giữ cả hai

| Cặp | Quyết định | Lý do |
| --- | --- | --- |
| P1 [CHTV_018] / [CHTV_019] ↔ P2 [CHTV_071] (AC05) | Giữ | 018 / 019 kiểm Quy tắc 04 "quy đổi đổi ngay khi gõ" (Bài đăng 5 → 7 → 70; Chat → 0 "Miễn phí"), không assert "Đã sửa" / nút; 071 kiểm AC05 (Ảnh 10 → 15 "≈ 3.000 ₫" + "Đã sửa" chỉ dòng Ảnh + 2 nút bật) — khác dữ liệu và kết luận |
| P1 [CHTV_006] ↔ P2 [CHTV_078] / [CHTV_076] (AC06) | Giữ | 006 (AC01): A1 **mở lại trang** sau khi A2 lưu → dòng "Cập nhật lần cuối" theo lần lưu gần nhất của người khác; 078 (AC06): đọc ngay **sau khi chính A2 bấm Lưu**; 076: người lưu = A1 + không toast + nút tắt |
| P1 [CHTV_008] ↔ P2 [CHTV_074] | Giữ | Bước 2 cùng kiểm trạng thái mở trang (2 nút tắt, không "Đã sửa"), nhưng 008 là case AC01 / Luồng chính bước 2 (P1), 074 là case Quy tắc 11 "bấm Lưu khi không đổi → không phản hồi, Cập nhật lần cuối không đổi" (thêm bước 3–4) — khác BR chính |
| P1 [CHTV_022] ↔ P2 [CHTV_089] | Giữ | 022: hiển thị khi cấu hình **đã** là 0 · 0 · 0 · 0 (Quy tắc 04); 089: **nhập và lưu** cả 4 = 0 (Quy tắc 02, biên) |
| P1 [CHTV_021] ↔ P2 [CHTV_083] | Giữ | 021 quy đổi "≈ 20.000.000 ₫" khi gõ 100000 (không lưu); 083 lưu 100000 (AC15) + dấu chấm nghìn khi rời ô |
| P1 [CHTV_040] ↔ P2 [CHTV_114] | Giữ | 040: cột Quy đổi khi ô đang chứa "-5" dán; 114: lỗi tại chỗ có hiện sớm khi rời ô không — khác điểm quan sát |
| P1 [CHTV_043] ↔ P3 [CHTV_192] | Giữ | 043: phiên đã đăng xuất ở tab khác rồi **mở trang**; 192: phiên hết hiệu lực rồi **bấm Lưu** |
| P1 [CHTV_011] ↔ P6 [CHTV_354] | Giữ | 011: vị trí mục "ngay dưới Trừ tài nguyên" (10A); 354: hồi quy R2 — thanh bên chỉ thêm đúng 1 mục, mục cũ giữ tên / thứ tự (so A6 ↔ A9) |
| P1 [CHTV_012] ↔ P6 [CHTV_351] / [CHTV_366] | Giữ | 012: trang ADM-005 không có nút thêm / bỏ / đổi tên; 351 / 366: trang Trừ tài nguyên **vẫn** có Thêm loại (hồi quy R1) |
| P2 [CHTV_073] ↔ P3 [CHTV_157] | Giữ | 073: gõ lại đúng số đã lưu → "Đã sửa" mất, nút tắt (Quy tắc 11 / bước 3); 157: cùng thao tác → bấm mục khác ở thanh bên rời ngay không hỏi (Quy tắc 12) |
| P2 [CHTV_076] ↔ P3 [CHTV_146] (AC25) | Giữ | 076: vế **Lưu** không toast (AC06); 146: vế **Huỷ thay đổi** không toast (AC25) |
| P2 [CHTV_104] ↔ P3 [CHTV_143] | Giữ | 104: sau lỗi trống, nhập lại số đúng rồi **Lưu**; 143: sau lỗi trống, bấm **Huỷ thay đổi** |
| P2 [CHTV_090] / [CHTV_102] ↔ P3 [CHTV_169] | Giữ | P2 kiểm lỗi tại chỗ + không dòng nào lưu; 169 kiểm Nhật ký không có dòng mới |
| P3 [CHTV_171]–[CHTV_173] ↔ P6 [CHTV_383] | Giữ | 171–173 AC30 (nhấp đúp / mạng chậm); 383 exploratory "Lưu đôi đúng lúc mạng rớt" |
| P3 [CHTV_174] ↔ P4 [CHTV_211] | Giữ | 174 TB-02 (mất mạng); 211 TB-01 (người khác đã lưu) — giống bố cục bước, khác Ngoại lệ |
| P3 [CHTV_164] / [CHTV_169] / [CHTV_170] ↔ P4 [CHTV_213] / [CHTV_240] | Giữ | P3: Nhật ký khi lưu thành công / bị chặn do ô trống / mất mạng; P4: Nhật ký sau TB-01 (chỉ dòng của A2) / sau TB-03 |
| P3 [CHTV_179]–[CHTV_185] ↔ P6 [CHTV_385] | Giữ | P3 ĐO & GHI từng đường rời (Back, URL, logo, breadcrumb, Đăng xuất, nền, X); 385 exploratory đường ít gặp (Forward, tab mới, đăng xuất tab khác, SSO hết hạn) |
| P4 [CHTV_216] ↔ P6 [CHTV_382] | Giữ | 216 assert TB-01 khi cùng tài khoản 2 tab (GA-05); 382 exploratory charter tìm đường lưu đè / mất số |
| P4 [CHTV_238] ↔ P6 [CHTV_384] | Giữ | 238 AC23 (gỡ Cấu hình → TB-03); 384 exploratory đổi quyền nhiều kiểu ở tab khác |
| P4 [CHTV_228] / [CHTV_246] ↔ P6 [CHTV_356] | Giữ | Cùng mẫu "không mục + Không có quyền truy cập" nhưng khác tài khoản / vai trò: 228 A6 quyền cấu hình cũ (R4), 246 A7 không vai trò (R5, AC24), 356 A10 chỉ quyền ADM-004 (hồi quy R3) |
| P4 [CHTV_248] ↔ P5 [CHTV_310] | Giữ | 248 AC24: Chat 2, KQ-CHAT-1 × 3 workspace; 310 Quy tắc 03 / 05: Ảnh 15, KQ-ANH-2 × 3 workspace (nếu Q-37 trả lời "gói Miễn phí không tạo ảnh" thì 310 đổi sang dữ liệu của 248 — rà lại khi có trả lời) |
| P5 [CHTV_281] / [CHTV_306] ↔ P6 [CHTV_365] | Giữ | 365 là ca E2E gộp đủ chuỗi gate `cross-service-e2e` (Admin → số dư → lịch sử → Nhật ký → không chuông → trang Goni); 281 / 306 kiểm từng mắt xích |
| P5 [CHTV_312] ↔ P6 [CHTV_373] | Giữ | 312: độ trễ từ lưu tới câu trả lời đầu bị trừ theo số mới; 373: thời gian từ bấm Lưu tới khi trang hiện số đã lưu |
| P1 [CHTV_033] ↔ P2 [CHTV_118] | **Loại 033** | Xem bảng trên |

## Mã Q / GA tạm → chính thức

| Mã tạm | Mã chính thức | Ghi chú |
| --- | --- | --- |
| Q-P1-01 | Q-23 | — |
| Q-P1-02 | Q-24 | — |
| Q-P1-03 | Q-25 | — |
| Q-P1-04 | Q-26 | — |
| Q-P1-05 | Q-27 | — |
| Q-P2-01 | Q-28 | — |
| Q-P2-02 | Q-29 | — |
| Q-P2-03 + Q-P3-01 | Q-30 | gộp (ô trống / chuỗi lỗi có tính là thay đổi chưa lưu: "Đã sửa", nút Lưu, hỏi khi rời trang) |
| Q-P2-04 | Q-31 | — |
| Q-P3-02 | Q-32 | — |
| Q-P4-01 | Q-33 | — |
| Q-P4-02 | Q-34 | — |
| Q-P5-01 + Q-P6-03 | Q-35 | gộp (cách tách / gộp dòng "Dùng Goni" trong lịch sử điểm) |
| Q-P5-02 | Q-36 | — |
| Q-P5-03 | Q-37 | — |
| Q-P6-01 | Q-38 | mâu thuẫn `A005:234` ↔ `:225`; nhãn `[giả định Q-38: theo A005:225]` |
| Q-P6-02 | Q-39 | — |
| Q-P6-04 | Q-40 | liên quan Q-15 |
| GA-P5-01 | GA-14 | quy ước thực thi (cửa sổ quan sát 10 phút), chờ duyệt — case A phủ có điều kiện |
| GA-P6-01 | GA-15 | quy ước thực thi (lịch sử ghi riêng hoặc gộp theo ngày), chờ duyệt — case A phủ có điều kiện |

## Mã seed tạm / trùng → mã TP 3.2(h)

| Mã part | Mã chính thức | Ghi chú |
| --- | --- | --- |
| GT-P2-01 (P2) | GT-SQL | chuỗi kiểu chèn câu truy vấn, mô tả bằng lời |
| GT-P2-02 (P2) | GT-KHOANG15 | " 15 " |
| CFG-P3-3D (P3) | CFG-3D | 2 · 6 · 5 · 15 |
| SEED-P3-02 (P3) | VT-XEM-CH-TTN | VT-XEM-CH có thêm quyền xem Trừ tài nguyên |
| C-P3-01 (P3) | C13 | Dev ép lỗi hệ thống khi lưu |
| A9 + VT-XEM-CH-2 (P4, tuỳ chọn, không case nào dùng) | A11 + VT-XEM-CH-2 | tránh trùng A9 của P6 |
| URL-CHTV (P4, tuỳ chọn) | URL-CHTV | giữ mã |
| C11 (P5 — đặt lại số dư, không case nào dùng mã) | C12 | tránh trùng C11 của P6 |
| A9 / VT-CAUHINH-CU-MOI, A10 / VT-DIEM-DN, CFG-1ALL, C11 (quay lại bản), GT-SO-LA, BL-TRUOC (P6) | giữ mã | — |
| GIA-0D (P1), CFG-KHAC, KQ-ANH-CHAM-15, KQ-CHAT-CHAM, KQ-ANH-HANGDOI, KQ-ANH-4-LOI1, KQ-LICH, ENV-CHUA-TRU (P5) | giữ mã | KQ-ANH-CHAM làm rõ = 1 lần tạo 2 ảnh, bắt đầu khi Ảnh = 10 |
