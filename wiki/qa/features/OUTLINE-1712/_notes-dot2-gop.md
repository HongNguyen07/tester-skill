# Ghi chú orchestrator cho bước gộp đợt 2 (Z05, Z11, Z12, Z06)

Tổng hợp từ báo cáo writer — dùng khi giao agent gộp / reviewer. Không phải test artifact.

## Z12 NR-TK-LIEN-KET (TKLK)
- P1 29 case (Chờ 4: 020 Q-18, 027 Q-17, 028 Q-02, 029 Q-03), Q mới 0.
  - Hiểu "không phân biệt dấu" theo 2 chiều (ZLK:53): `hằng` khớp "Hàng" — báo Hồng/reviewer.
  - TK-15 do P3 tạo phải xoá trước khi chạy P1 (từ khoá `ng` ra 8 thẻ).
  - Căn cứ thêm cho Q-18: TK-10 "Shop 0988 Online" chứa `09`.
  - NOTI-03 nguyên văn đã khẳng định ở P1.
- P2 27 case (Chờ 3 Q-01: 122–124), Q mới 0. AC-05[3] tài liệu ghi "B và C" nhưng seed ra 4 thẻ Ngắt (TK-08, 09, 11, 13).
- P3 46 (A36/B10, Chờ 7: 208 Q-07, 221 Q-01, 237/238 Q-08, 240 Q-09, 241 Q-11, 242 Q-P3-02). Q-P3-01 ("Chọn nhân viên" = icon phân quyền?), Q-P3-02 (BR-06 dữ liệu mới nhất gồm thay đổi phiên khác?).
  - 8 case cần QR (213–215, 217–220, 238) → thiếu QR = Blocked (môi trường).
  - TK-15 "Hồ Thị Mai Lan" tự Ngắt + Xoá trong case; hậu điều kiện bắt buộc trước P1/P2.
  - [TKLK_221] dùng NS-A thay NS-B (G002:220). Ảnh hưởng chéo: G031:162 "Cài đặt tin nhắn" (Q-15); G001:206 Xuất Excel (Q-11).

## Z11 NR-XEM-TRUOC-FILE (XTFL)
- P1 52 (A49/B3, Chờ 1 [030] Q-01). Q-P1-01 (kết quả tìm kiếm của BR-01).
  - Case TP xếp B (đuôi .doc/.xls/.jpeg, hoa/thường, biên ±1 B, tên nhiều dấu chấm…) chuyển sang A — đúng quy ước.
  - Thiếu dữ liệu OOS (.gif .heic .txt .rar video audio) → cần bổ sung TP §3.3.2 nếu muốn phủ.
  - Baseline video trước triển khai cho 032–034, 045–049.
- P3 54 (A48/B6, Chờ 1 [253] Q-P3-01). Q-P3-01 (BR-39 "không gửi yêu cầu lên Zalo" tầng mạng), Q-P3-02 (tên người gửi dài), Q-P3-03 (click Tải xuống nhiều lần ở Trình xem).
  - Tệp bản sao cần thêm TP §3.3.3: F1_K2_DONG_BO.pdf, F1_XOA_DANG_MO.pdf.
  - Hội thoại/người gửi chưa ghi ở TP: F1.pdf (C, N1), F5.docx (D, N1), F7.png (T1 app Zalo → N1), F1.pdf CV-K5, tin "Tin M - XTFL" CV-B; dữ liệu đổi tạm AV-2, tên "Đinh Văn Dũng XT".
  - AC-13[3] dùng F1_GUI_TU_ZALOCHAT.pdf thay F6.xlsx.
  - Ảnh hưởng chéo: CRNR-TRINH-XEM-ANH (click vùng tối), ESC, NR-DA-XEM-TIN-GUI.
- P4 48 (A40/B8, Chờ 7: 328–330 Q-05, 333 Q-20, 339/340 Q-06, 346 Q-20). Q-P4-01..03.
  - Q-03 chặn thực thi 34/40 case A (Blocked-môi trường) → hai hard gate chưa chứng minh được nếu Q-03 chưa xử lý.
  - P4 đã viết BR-35 vế Word/Excel (321, 322) → lỗ phủ BR-35 đã lấp; P6 chỉ PDF/ảnh.
  - FX22/FX23 sang A (BR-33). Thiếu tệp Excel đổi đuôi.
- P7 27 (A13/B14, Chờ 1 [622] Q-20). Q-P7-01 (popup Thông tin tin nhắn — liên quan [DXTG_165] Chờ Q-12(c)), Q-P7-02 (bàn phím).
  - Firefox smoke để A. Có thể trùng: 605 (hover OOS) với P1; 608 với P1/P3.
  - Dữ liệu bổ sung P7 cần đưa TP §3: ANH-B1, F1_R5.pdf, F1_DXTG.pdf, F5_GUI_P7.docx, F2_GUI_P7.pptx, tin "XTFL-P7 tin M".
- P5 50 (A45/B5, Chờ 2: 422, 423 Q-11). Q-P5-01..04 (không chặn; Q-P5-04 link nội bộ PDF chưa có case — đề xuất FX33).
  - AC-30 cần cửa sổ 1280×1024 (W-HEP) cho 430, 436–438 → bổ sung TP §3.1.
  - FX27 (PDF hành động tự chạy) viết ở [450] nhóm B — nếu P4/P7 cũng viết thì giữ một.
  - Hard gate security phần PDF chỉ có [450] (B). Đo zoom bằng bề rộng trang (n × W1).
- P2 34 (A30/B4, Chờ 3: 122, 123 Q-P2-01; 126 Q-P2-02). Q-P2-01/02 (chặn cục bộ), Q-P2-03/04 (không chặn).
  - Dữ liệu thêm TP §3.3.3: F5_CU.docx, F3_CU.pdf (Dev chèn tin cũ, [115]).
  - 25 case cần Dev (Q-19), 4 case cần Microsoft (Q-03).
  - Rà chéo THUHOI: luồng tải tự làm mới link hết hạn (THUHOI:175) — tự tải sau TOAST-02 có thể vẫn xong; so với lượt bấm Tải xuống cùng thẻ.
- P6 48 (A41/B7, Chờ 2: 523 Q-P6-02, 541 Q-P6-01). GA-12 ở 505/506; không dùng GA-14. [XTFL_535] PNG 0 byte cần Dev (Q-19).
  - Q-P6-01 (mất kết nối khi nội dung đã tải xong: giữ hay lỗi?), Q-P6-02 (**mâu thuẫn AC-33[2] vs BR-29** mức 1 căn giữa hay giữ điểm con trỏ).
  - Lệch TP §7: FX24/25/28/29/30 đưa lên nhóm A (vế BR không AC / GA đã duyệt); phần đo FX29 ở B [546].
  - Trùng: [XTFL_509] ≈ [XTFL_227] → gộp hoặc bỏ 509; [538] vs [228] giữ cả hai.
  - Throttle mạng cho 502/539/540 (không quá 15 s → TOAST-02).
- GA-14 (planner) CHƯA duyệt → BR-27 vế domain `Chờ Q-20`; hỏi Hồng cuối đợt.

## Z05 CRNR-BO-LOC-HOI-THOAI (BLHT)
- P1 36 (A23/B13, Chờ 3: 015 Q-02, 022 Q-01, 023 Q-02). Q-P1-01..03 (không chặn).
  - Seed thiếu: timestamp "Nhóm BG 01…15"; My Documents có trong Tất cả không; đáp án Người lạ của U-NV/U-ADM chưa có ở TP §3.2 (case suy theo GA-01: Người lạ U-NV ở TK-LA rỗng).
  - Phép so Tất cả/Chưa đọc chuyển sang TK-MA (tránh LA-N1/LA-OA dính Q-01/Q-02).
  - Thứ tự chạy: 005 chạy đầu; 014 đổi thứ tự Hải Vy.
- P4 47 (A32/B15, Chờ 4: 316, 317 Q-04; 334 Q-06/09; 335 Q-06). Q-P4-01..03 (không chặn).
  - AC-15 cần công cụ giữ/thả API (Q-10) — NA nếu không có.
  - Case đổi seed không khôi phục được (324–327, 336, 344) xếp chạy cuối.
  - [301] thứ tự Nhóm BG suy từ "cứ 4 khách xen 1 nhóm".
- P2 41 (A35/B6, Chờ 4: 107, 109 Q-01; 112, 113 Q-03). Q-P2-01 (ngưỡng realtime), Q-P2-02 (1:1 mới từ người chưa kết bạn hiện ngay?), Q-P2-03 (Dev: ghim có tính vào 20 dòng?). Không chặn.
  - Case gửi tin thật (128–135, 138) đổi thứ tự vĩnh viễn → chạy sau 101–127 (quy ước S-ORDER); ảnh hưởng P3/P4 cùng Round.
  - Seed bổ sung TP §3.1: "Lâm Gia Phúc" (TK Zalo mới mỗi Round), thiết bị gửi S-SEND cho Vũ Hoàng Duy, Trịnh Đức Khải, Đặng Khánh Linh, Bùi Thế Anh, Khách BG 035/050, 1 thành viên "Nhóm Kế toán nội bộ".
  - "Gopany Shop OA" không xét (Q-02); My Documents của Bích Giang không tính.
- P3 37 (A28/B9, Chờ 2: 215, 221 Q-03). Q-P3-01 (Xóa lọc hiện khi chỉ còn tài khoản?), Q-P3-02 (tô chọn dòng đang mở), Q-P3-03 (đang trả lời/trích dẫn có là "nội dung đang soạn"?).
  - Lệch TP §4 AC-07: mở MA-03 "Phan Thu Uyên" (đã đọc) thay MA-01 để giữ trạng thái chưa đọc → planner sửa TP §4.
  - 203/232 tự tạo + giải tán "Nhóm Thử Lọc P3/P3B".

## Z06 NR-TIM-NHOM-CHUNG (TNCH)
- P2 30 (A26/B4, Chờ 5: 120, 121, 126 Q-17; 124, 125 Q-05). Hard gate security UI nhân sự 13 A + 2 B.
  - **Q-P2-01 seed vênh bảng kỳ vọng TP §3.6**: T8a `Gia Huy` ghi "không dòng nào" nhưng ZA-03 ở nhóm nhiều nguồn (G05, G06, G81, G83, G86, G95, G96, G98) → theo BR-03 có dòng. Mọi từ khoá trùng tên TK nguồn bị ảnh hưởng. Đã báo 5 writer Z06 còn lại dùng chung mã Q-P2-01 → cần planner sửa §3.6.
  - GA-04 giao cho P2 nhưng seed không có nhóm dựng tình huống → BR-06 "khác tên không gộp" chưa phủ A (cần planner thêm 1 nhóm).
  - Tìm lại cùng từ khoá chờ ≥31 giây (né Q-04). Case tự dựng/khôi phục chạy tuần tự.
- P4 33 (A28/B5, Chờ 3: 305 Q-06, 313 Q-17, 319 Q-19). Q-P4-01 (dòng nhóm màn Xem tất cả), Q-P4-02 ("cùng thời điểm" giây/ms). Không từ khoá P4 lệch §3.6.
  - AC-40 chưa phủ (chờ Q-17/GA-13) — cách dựng thay thế cần TP thêm seed (người khớp tên chính là TK nguồn B).
  - Tin trùng giây cần seeder; không có thì vế đó NA. [301] cần G23 tên khác nhau theo nguồn.
  - Có thể trùng nhẹ: 306 (`Gấm`, P1/AC-27), 328 (P6/BR-18), 304 (P5 chip G81/G82).
- P5 32 (A26/B6, Chờ 2: 416 Q-06, 426 Q-04). Q-P5-01 (popover/kết quả đóng sau click?), Q-P5-02 (**TP §3.6 T22/T23 ghi chip "đỏ/xanh" nhưng tài liệu không nói** → sửa TP), Q-P5-03 (popover làm mới sau mất quyền?). Không từ khoá lệch §3.6.
  - Hard gate security lúc mở: 418–423. [412] suy ngược từ ZTN:66 + G003:41 (reviewer có thể chuyển B).
  - Thu hồi chia sẻ ZA-07 có thể gỡ phân công NS1 (G002:42) → hậu điều kiện gán lại.
- P3 40 (A36/B4, Chờ 4: 213 Q-17, 223/227 Q-04, 210 Q-P2-01). Q-P3-01 (đổi vai trò khi đang đăng nhập), Q-P3-02 (mã từ chối API), Q-P3-03 (bộ nhớ 30 s tách theo workspace?).
  - §3.6 lệch chỉ `Gia Huy` (T8a): Admin còn thêm G24, G25, G29, G73 có ZA-03.
  - Seed thiếu: ZA-01 là trưởng nhóm G04 ([TNCH_204]) → TP §3.5. Chưa phủ: TK Zalo huỷ liên kết (BR-03), hội thoại nhiều người phụ trách (Q-19).
  - AC-40 ở P4 (G29 "Khang Béo") phụ thuộc Q-17 như [213] → rà P4 khi gộp. T39 dùng G72→G71→G70.
- P6 51 (A37/B14, Chờ 1: 537 Q-06). Q-P6-01 (1 ký tự: danh sách ẩn hay hiện đủ), Q-P6-02 (popover co khi zoom), Q-P6-03 (accessible name chấm trạng thái), Q-P6-04 (đổi từ khoá chính khi popover mở + quy tắc khoảng trắng khác NRTT).
  - PP5 dùng "8" thay "a" (Note [525]). Seed perf 60 nhóm chưa có → TP §3. [534] có thể trùng AC-15 P4.
- P1 40 (A32/B8, Chờ 6: 012 Q-18+Q-P2-01, 013 Q-P1-01, 017/018 Q-17, 022/024 Q-04). Q-P1-01 (từ không liên tiếp / đảo thứ tự có khớp?).
  - **AC-34 chưa phủ** (toàn bộ ở [017] Chờ Q-17).
  - §3.6 lệch thêm **T3 `Oa`** (khớp "Hoàng" ZA-02/05, "Khoa" ZA-07 nếu khớp chuỗi con) → đổi AC-02 sang `K`→`Ki`. Xác nhận lại T8a `Gia Huy` lệch (G05, G06, G86, G95, G96, G81, G83, G98). → planner sửa §3.6 hoặc đổi tên TK nguồn.
  - Case rời nhóm G14 / đổi tên G17 cần TK Zalo thành viên hoặc seeder; Chờ Q-04 cần cập nhật ≤ 25 s. [031] tên màn theo UI hiện hành.
  - Hard gate P1: [009].
- GA-13/GA-14 (planner) CHƯA duyệt → GA-13: vế phụ thuộc `Chờ Q-17`; GA-14 chỉ ràng buộc seed. Hỏi Hồng cuối đợt.

## Sự cố
- 17/12 ~16:40: 12 writer bị ngắt do giới hạn 5 giờ; 18/12 resume bằng SendMessage.
- Scratchpad bị dọn khi khởi động lại → script kiểm `chk.py` của orchestrator mất, cần dựng lại khi kiểm file gộp.

## Sau gộp — Z12 TKLK (18/12)
- File gộp 102 case (A86/B16, Chờ 14), ID-MAP, intake +Q-16…Q-20 (Q-19/Q-20 mới). chk.py 0 lỗi.
- TP cần planner sửa: §5.2 thêm Q-19/Q-20 (20 câu), căn cứ TK-10 cho Q-18; §3.4 thêm từ khoá case đang dùng (`ng` 8 thẻ, `n`, `huat`, `ien ba`, `office`, `test 14`, `zalo`, `pham`, `mai lan`, `ngoai pham vi`; SĐT `0901`/`901`, `0868`, `0988`, `0825`, `0912777666`, `0912-345678`, `0912.345.678`, `09123456789`; `__`, `h_ng`, `%hang`; WS-BIG `shop test`, `shop test 1`) + ghi "không phân biệt dấu" hai chiều; §3.1/§3.6 thứ tự chạy (case chỉ đọc 001–050, 087–092 cần WS-LK gốc 14 thẻ, không TK-15, TK-05 2 NS, TK-12 1 NS; [079] kéo hội thoại TK-14); §3.6 NS-A cho [071], chuỗi thêm NS-A gồm TK-12 ([093]); §3.2 WS-A10 cho [038],[055], WS-BIG cho [053],[054],[072]; §3 công cụ (device toolbar 1920×2160, HAR, thu cửa sổ, 1366/1280/1024×700, 2 trình duyệt, Telex, NFD); §7 số thực tế.
- CẦN Hồng quyết (chưa chốt): "không phân biệt dấu" hai chiều ([007] b3–5, [008] b5); QR thật/mock cho 8 case.

## Sau gộp — Z05 BLHT (18/12)
- File gộp 160 case (A118/B42, Chờ 13), bỏ 1 trùng (P4-339 ≡ P1-034 → [129]); Q-13…Q-23 mới. chk.py 0 lỗi.
- TP cần planner sửa: §3.1 timestamp "Nhóm BG 01…15" ([041],[087]); My Documents trong Tất cả + vị trí; §3.2 đáp án Người lạ (U-NV rỗng, U-ADM chỉ "Tạ Minh Khôi", OA chờ Q-02) [018],[020]; §3.1 dữ liệu mới (TK Zalo "Lâm Gia Phúc" mỗi Round [056]; thiết bị gửi tin cho Vũ Hoàng Duy, Trịnh Đức Khải, Đặng Khánh Linh, Bùi Thế Anh, Khách BG 035/050, 1 thành viên "Nhóm Kế toán nội bộ"; "Nhóm Thử Lọc P3"/"P3B" [061],[141]; "Thẻ tạm BLHT" [151]); §4 AC-07 MA-01→MA-03 "Phan Thu Uyên" [065]; §3/§5.1 thứ tự chạy ([005] đầu; gửi tin [051]–[058],[134] sau case so thứ tự; [110]–[113],[150],[157] cuối; [014] đổi thứ tự Hải Vy); §5.1 Entry công cụ giữ/thả phản hồi API (Q-10) [089]–[092], thiếu → NA + charter [155]; §8 Q-13…Q-23; §7 ID 001–160.
- CẦN Hồng quyết (chưa chốt): bỏ P4-339; [036] b2 Chờ Q-19; AC-17 "Phủ một phần" vs "Chưa phủ"; gửi Q-19 cùng Q-03.

## Sau gộp — Z11 XTFL (18/12)
- File gộp 309 case (A264/B45, Chờ 16), bỏ 4 trùng (P6-509→[106] b5; P7-605 → R5 trỏ [045]–[049]; P4-346 + P7-622 → [289]); Q-21…Q-39 mới (Q-37 mâu thuẫn AC-33[2] vs BR-29: [234] Chờ, nếu "căn giữa" sửa [222],[223]). GA-14 không assert, BR-27 domain Chờ Q-20 ([160],[289]). chk.py 0 lỗi.
- TP cần planner sửa (bảng đầy đủ trong file gộp mục "Dữ liệu case đang dùng nhưng chưa có ở TP"): §3.3.3 thêm F5_CU.docx, F3_CU.pdf, F1_K2_DONG_BO.pdf, F1_XOA_DANG_MO.pdf; §3.2/§3.3 người gửi + hội thoại (F1.pdf C, F5.docx D, F7.png T1 từ app Zalo trong N1; F1.pdf trong CV-K5; tin CV-B, "Tin M - XTFL"; AV-2, "Đinh Văn Dũng XT", tên gợi nhớ dài; F1_GUI_TU_ZALOCHAT.pdf); dữ liệu P7 (ANH-B1, F1_DXTG.pdf, F5_GUI_P7.docx, F2_GUI_P7.pptx, "XTFL-P7 tin M"; bỏ F1_R5.pdf); §3.1 W-HEP 1280×1024; §3.3.2 đuôi ngoài phạm vi (.gif .heic .txt .rar video audio), Excel đổi đuôi, FX33 PDF link nội bộ, JPEG đổi đuôi .png; N3/N4 (Q-31); §5.3 Q-21…Q-39 + GA-14 chưa duyệt; §7 nhóm A/B theo file gộp.
- CẦN Hồng quyết (chưa chốt): GA-14; gửi Q-37 sớm; Q-03 chặn 66 case (60 A) → sign-off có điều kiện; Q-19 47 case; xác nhận 4 bỏ trùng; baseline "giữ hành vi hiện tại".

## Sau gộp — Z06 TNCH (18/12)
- File gộp 219 case (A180/B39, Chờ 22 đều A: Q-17 ×8, Q-04 ×5, Q-06 ×3, Q-05 ×2, Q-22 ×2, Q-18/19/21 ×1), bỏ 7 trùng (P3-203, P4-306, P4-328, P5-404, P2-114, P1-036, P3-239); [158] b3–5 → Chờ Q-17. Q-21…Q-35 mới (Q-22 = seed lệch §3.6). AC chưa phủ: AC-03, 12, 34, 40 (Q-17), AC-11 (Q-05). chk.py 0 lỗi.
- TP cần planner sửa: §3.6 T8a `Gia Huy` + T3 `Oa` (hoặc chỉnh seeder, Q-22); T22/T23 bỏ "chip đỏ/xanh" (Q-30); §3.5 ZA-01 trưởng nhóm G04 ([060]); nhóm dựng GA-04 (nhiều thành viên khác tên cùng khớp); seed AC-40 không cần tên khác theo nguồn; seed TK Zalo huỷ liên kết (BR-03); bộ ~60 nhóm perf [217]; §3.7 PP5 "a"→"8"; T39 G72→G71→G70; §5.1/Exit bỏ "AC-03/12/34 không Chờ (GA-13)", Q-19 thành chặn, thêm Q-19/21/22 vào Chờ; §3.6/§3.8 từ khoá mới (mục Quy ước dữ liệu file gộp); §6 đường dẫn file gộp.
- CẦN Hồng quyết (chưa chốt): GA-13/GA-14 (chưa duyệt → 8 case Chờ Q-17, [110] Chờ Q-19, 5 AC chưa phủ); 7 bỏ trùng; [093] cần seeder; [129] có thể sang B.
- Z12 sửa SF-1…7 + N-1/3/4 xong 18/12 (102, Chờ 14, chk 0 lỗi). Chờ planner TP.
- Z05 review 91.33 pass 0 MF. Sửa SF-1/2/3(+[161] SEC-13)/4/5/7/8 đang chạy; SF-6 (gộp a11y [119]–[121]) + SF-9 ([132]→A) để Hồng quyết (đổi ID). Reviewer ghi nhầm AC-17 'Hồng đã chọn' — thực tế chưa chốt.
- Z11 review loop 0: 91.33 nhưng gate loop-back (⑤=4, MF-1 Q-37: [222] b5, [223] b4/b7, [227] b3 khẳng định 'giữ tại con trỏ'). Đang sửa MF-1 + SF-1…7 → re-review (reviewer đã gửi lại: chỉ cần xem 5 ô). Planner TP Z11 song song.
- Z05 sửa SF xong 18/12: 161 case (A118/B43, Chờ 13), [161] SEC-13 Trace BR-04·BR-01·GA-06. Hồng quyết: SF-6, SF-9, N-2 (sắp Category → đổi ID), AC-17.
- Z12 TP + intake metadata đồng bộ xong 18/12. Cách đọc dấu chưa mã Q (nếu gửi BA → gán Q-21 ở case/intake/TP). Z12 sẵn sàng wiki-logger.
- Z05 TP đồng bộ xong 18/12 (161 case, §3.3 thứ tự chạy, SEC-13, §8 Q-13…23). Intake không có trường số case; mục Q bổ sung ghi 160 (trước [161]) — để nguyên/ghi chú. Z05 sẵn sàng wiki-logger.
- Z11 re-review loop 1: 94.00 pass, 0 MF/SF (nit N-10 ma trận BR-22/30/31 chưa ghi "Có vế Chờ" cho [223]/[227]; N-11 BR-27 không còn case khẳng định toàn vế). Chờ 21 (A19/B2).
- Z06 review loop 0: 94 pass (nghiêm = 82 nếu không loại 5 AC chỉ có case Chờ; reviewer dùng tiền lệ NR-THONG-TIN DOT2/3 → CẦN Hồng xác nhận). MF-1 [074] (G24 tên khác theo nguồn), MF-2 [140] (khẳng định vượt ZTN:84), SF-1/2/5 → đang sửa; planner TP Z06 song song.
- Z11 TP + intake đồng bộ xong (loop 1 94 pass, Chờ 21). CẦN Hồng quyết thêm: viết case cho FX33–FX41? gộp [309]→[307]? Z11 sẵn sàng wiki-logger.
- Z06 sửa MF-1 ([074] dựng lại G25/G73), MF-2, SF-1/2/5, N-1/2 xong 18/12: 219, Chờ 22, chk 0 lỗi. Chờ planner TP Z06.
- Z06 TP + intake đồng bộ 18/12: §3.6 T3 `Oa`→`Ki` (+T3b), T8a ghi tập tự tính (phần Chờ Q-22(a)), seed mới bộ D: G110–G112 (AC-40 thay thế, vẫn phụ thuộc Q-22(a)), G113/G114 (GA-04), G115 + ZA-X9 "Phùng Bá Lực" (TK huỷ liên kết), GP01–GP60 perf; kiểm 0 từ khoá cũ đổi kết quả. Intake status vẫn high-risk-pending-confirmation.
- CẦN Hồng quyết (Z06): viết case mới cho T42–T46 (đổi ID nhóm B)? Gửi BA Q-22(a); "huỷ liên kết = Xoá TK"?; cách chấm 94 vs 82.
- [217] đổi seed sang `Perf` (GP01–GP60) — giao writer (không đổi ID).
- Z05 re-review loop 1: 94.00 pass, 0 MF/SF. Nit N-6: Note [BLHT_161] còn ghi 'TP §5.3 chưa có SEC-13' → sửa nhỏ trước commit.
- Z11 thêm 6 case (A [265]–[269] FX36–41/FX34/FX33 Chờ Q-35; B [315] FX35), B cũ 265–309 → 270–314. 315 case A269/B46 Chờ 22. Cần: re-review 6 case + planner đồng bộ số B ở TP/intake; wiki-logger đồng bộ matrix/memory.
- Z06 thêm 5 case (A [181] AC-40 thay thế Chờ Q-22, [182] GA-04, [183]/[184] TK đã Xoá; B [224] GA-04 trùng tên), B cũ 181–219 → 185–223. 224 case A184/B40 Chờ 23. Q-36 mới (huỷ liên kết = Xoá?, không chặn). Cần: re-review (MF/SF loop 0 + 5 case) + planner đồng bộ TP.
- Z11 TP + intake đồng bộ 315 case (B +5). Lưu ý: planner đổi cả số ID trong dòng lịch sử cũ của TP và mục Q bổ sung intake (chỉ số, có ghi chú).
- Z11 re-review loop 2: 94.00 pass. Vá nhỏ trước commit: SF-8 ma trận AC-02 thêm [269] 'Có vế Chờ'; N-13 Note [269] trích ZXT:115 thêm 'của trình duyệt'.
- Z06 TP + intake đồng bộ lần 2 (224 case, B +4, Q-36, Chờ 23).
