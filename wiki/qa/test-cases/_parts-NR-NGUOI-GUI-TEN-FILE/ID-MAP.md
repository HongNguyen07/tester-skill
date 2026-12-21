# ID-MAP — NR-NGUOI-GUI-TEN-FILE: ID part cũ → ID file gộp

> **Sau review loop 0 (18/12/2026):** thêm 2 case nhóm A cuối nhóm A ([NGTF_130], [NGTF_131]) → nhóm B dịch +2 ([NGTF_130]–[NGTF_165] của bảng dưới nay là [NGTF_132]–[NGTF_167]). Bảng "Bảng ID" và các bảng đối chiếu bên dưới giữ ID **lúc gộp**; ID hiện hành xem mục cuối "Mới sau review loop 0". Hai bảng "Q tạm → Q chính thức" và "Trùng / chồng lấn" có thêm cột ID hiện hành (dọn nit N-9, 18/12).

> Bước gộp Phase 3 /qa-orchestrator OUTLINE-1712 đợt 3, ngày 18/12/2026 (qa-test-case-writer). File gộp: `wiki/qa/test-cases/NR-NGUOI-GUI-TEN-FILE.md`. File part `NR-NGUOI-GUI-TEN-FILE-P1…P4.md` giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Thứ tự đánh lại: nhóm A P1 → P2 → P3 → P4, rồi nhóm B P1 → P2 → P3 → P4, liên tục `[NGTF_001]`…`[NGTF_165]`. Mọi tham chiếu chéo ID trong Precondition / Expected / Note (kể cả dạng "thuộc P2", "(P4 …)", "[NGTF_3nn]") và **mã case đầu nội dung tin test** (`NGTF_nnn …` trong Steps / Data / Expected) đã đổi sang ID mới.

Tổng: 165 dòng part (P1 33 A + 6 B; P2 42 A + 10 B; P3 35 A + 3 B; P4 19 A + 17 B) → **165 case** (nhóm A 129, nhóm B 36). **Bỏ do trùng: 0. Chuyển nhóm: 0. Case mới: 0.** Case `Chờ` 18 (Q-01 ×14, Q-02 ×2, Q-03 ×2) — khớp tổng Chờ của 4 part (7 + 5 + 5 + 1).

## Bảng ID

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | NGTF_001 | [NGTF_001] | Ba nguồn gửi không phụ thuộc Q (nhân sự Gopany, khách cá nhân, thành viên nhóm) hiển thị đúng dạng của bảng đối chiếu trên ba hội thoại |
| P1 | A | NGTF_002 | [NGTF_002] | Nhân sự A rồi nhân sự B gửi trong hội thoại cá nhân: cả hai thấy tiền tố đúng người vừa gửi, kể cả trên giao diện của chính người gửi |
| P1 | A | NGTF_003 | [NGTF_003] | Mọi nhân sự có quyền xem (Nhân viên, Staff, Admin) thấy cùng một tên người gửi cho tin gửi qua Gopany |
| P1 | A | NGTF_004 | [NGTF_004] | Hội thoại phân công cho người khác: tiền tố là nhân sự thực hiện gửi, không phải người được phân công |
| P1 | A | NGTF_005 | [NGTF_005] | Đổi nhân sự đăng nhập trên cùng trình duyệt không làm đổi phía gửi / tiền tố của tin đang hiển thị |
| P1 | A | NGTF_006 | [NGTF_006] | Nhân sự A rồi nhân sự B gửi vào nhóm: tiền tố là tên nhân sự, không phải tên tài khoản Zalo hay người được phân công khác |
| P1 | A | NGTF_007 | [NGTF_007] | Chủ tài khoản gửi từ app Zalo vào hội thoại cá nhân đang phân công cho người khác: tiền tố là tên Zalo của tài khoản gửi |
| P1 | A | NGTF_008 | [NGTF_008] | Tin từ app Zalo gửi ngay sau tin nhân sự: tiền tố không kế thừa tên nhân sự gửi tin trước |
| P1 | A | NGTF_009 | [NGTF_009] | Chủ tài khoản gửi từ app Zalo vào nhóm: tiền tố xác định đúng tài khoản đã gửi |
| P1 | A | NGTF_010 | [NGTF_010] | Khách (bạn bè) gửi trong hội thoại cá nhân: dòng chỉ có nội dung, không tiền tố tên khách |
| P1 | A | NGTF_011 | [NGTF_011] | Người lạ (chưa kết bạn) nhắn tài khoản: hội thoại cá nhân chưa gán vẫn không tiền tố |
| P1 | A | NGTF_012 | [NGTF_012] | Khách đã có tên gợi nhớ gửi trong hội thoại cá nhân: vẫn không tiền tố (tên gợi nhớ chỉ dùng cho tiền tố nhóm) |
| P1 | A | NGTF_013 | [NGTF_013] | Thành viên có tên gợi nhớ gửi vào nhóm: tiền tố dùng tên gợi nhớ |
| P1 | A | NGTF_014 | [NGTF_014] | Thành viên chưa có tên gợi nhớ gửi vào nhóm: tiền tố dùng tên Zalo |
| P1 | A | NGTF_015 | [NGTF_015] | Hai thành viên gửi xen kẽ: tiền tố đổi theo đúng người gửi của tin mới nhất |
| P1 | A | NGTF_016 | [NGTF_016] | Đặt tên gợi nhớ cho thành viên chưa có: tiền tố chuyển từ tên Zalo sang tên gợi nhớ, nội dung giữ nguyên |
| P1 | A | NGTF_017 | [NGTF_017] | Đổi tên gợi nhớ đã có: tiền tố cập nhật theo tên gợi nhớ mới |
| P1 | A | NGTF_018 | [NGTF_018] | Gỡ tên gợi nhớ: tiền tố trở về tên Zalo |
| P1 | A | NGTF_019 | [NGTF_019] | Đổi tên gợi nhớ ở một phiên: phiên nhân sự khác đang mở danh sách cập nhật tiền tố không cần tải lại |
| P1 | A | NGTF_020 | [NGTF_020] | Mobile (app): đặt tên gợi nhớ 21 ký tự thì tiền tố áp lại mốc 20 cho tên mới; gỡ thì về tên Zalo đủ |
| P1 | A | NGTF_021 | [NGTF_021] | Đổi tên gợi nhớ trên app Zalo: sau khi đồng bộ danh bạ về Gopany, tiền tố trong nhóm cập nhật theo tên mới |
| P1 | A | NGTF_022 | [NGTF_022] | Cùng một người có tên gợi nhớ khác nhau trên hai tài khoản: tiền tố trong mỗi nhóm lấy theo liên hệ của đúng tài khoản |
| P1 | A | NGTF_023 | [NGTF_023] | Chỉ một tài khoản có tên gợi nhớ cho người đó: nhóm của tài khoản kia không lấy tên gợi nhớ chéo |
| P1 | A | NGTF_024 | [NGTF_024] | Hai tài khoản cùng gửi từ app Zalo vào nhóm của mình gần như cùng lúc: mỗi dòng mang tên Zalo của đúng tài khoản gửi |
| P1 | A | NGTF_025 | [NGTF_025] | Cùng một liên hệ gửi vào nhóm của hai tài khoản, sau đó nhân sự gửi ở một nhóm: dòng của mỗi hội thoại giữ đúng người gửi của chính nó |
| P1 | A | NGTF_026 | [NGTF_026] | Nhân sự trả lời tin của khách qua Gopany: tiền tố là nhân sự trả lời, không phải khách được trích dẫn |
| P1 | A | NGTF_027 | [NGTF_027] | Khách trả lời tin của nhân sự trong hội thoại cá nhân: không thêm tiền tố, không mang tên nhân sự được trích dẫn |
| P1 | A | NGTF_028 | [NGTF_028] | Thành viên trả lời tin của thành viên khác trong nhóm: tiền tố là người trả lời |
| P1 | A | NGTF_029 | [NGTF_029] | Chủ tài khoản trả lời trên app Zalo tin của thành viên nhóm: tiền tố là tên Zalo của tài khoản trả lời |
| P1 | A | NGTF_030 | [NGTF_030] | Nhân sự chuyển tiếp tin của thành viên nhóm sang hội thoại cá nhân: tiền tố là nhân sự chuyển tiếp |
| P1 | A | NGTF_031 | [NGTF_031] | Khách chuyển tiếp vào hội thoại cá nhân một tin do người khác viết: không tiền tố |
| P1 | A | NGTF_032 | [NGTF_032] | Thành viên chuyển tiếp vào nhóm tin do người khác gửi ban đầu: tiền tố là thành viên chuyển tiếp |
| P1 | A | NGTF_033 | [NGTF_033] | Mobile (app): tiền tố theo ba nguồn (nhân sự, khách cá nhân, thành viên nhóm) giống desktop |
| P2 | A | NGTF_101 | [NGTF_034] | Khách gửi text, ảnh, sticker trong hội thoại cá nhân: dòng giữ nội dung / nhãn hiện tại, không tiền tố, không ảnh thu nhỏ |
| P2 | A | NGTF_102 | [NGTF_035] | Thành viên nhóm gửi text, sticker, ảnh: tiền tố tên Zalo đứng trước nội dung / nhãn hiện tại |
| P2 | A | NGTF_103 | [NGTF_036] | Nhân sự gửi ảnh / sticker qua Gopany vào nhóm: cả người gửi và nhân sự khác thấy tên nhân sự trước nhãn loại tin |
| P2 | A | NGTF_104 | [NGTF_037] | Chính tài khoản gửi ảnh và sticker từ app Zalo: nhãn loại tin đứng sau tiền tố tên Zalo của tài khoản |
| P2 | A | NGTF_105 | [NGTF_038] | Khách gửi file có tên: dòng thay `[Tệp]` bằng icon đính kèm ngay trước tên file, không tiền tố |
| P2 | A | NGTF_106 | [NGTF_039] | Nhân sự gửi file tên 29 ký tự qua Gopany vào nhóm: tên file hiện đủ, không bị cắt ở mốc 20 |
| P2 | A | NGTF_107 | [NGTF_040] | Thành viên nhóm gửi file tên tiếng Việt có dấu, khoảng trắng, dấu gạch dài: tên hiển thị đúng theo dữ liệu |
| P2 | A | NGTF_108 | [NGTF_041] | Bốn loại file pdf / xlsx / docx / png dùng chung một icon đính kèm, không có icon riêng theo loại |
| P2 | A | NGTF_109 | [NGTF_042] | Tên file có ngoặc vuông và ký tự đặc biệt gửi qua Gopany: hiển thị nguyên văn, không lẫn với nhãn trạng thái |
| P2 | A | NGTF_110 | [NGTF_043] | Chính tài khoản gửi file từ app Zalo vào nhóm: icon + tên file đứng sau tiền tố tên Zalo của tài khoản |
| P2 | A | NGTF_111 | [NGTF_044] | Tin file của khách thiếu trường tên file: dòng giữ `[Tệp]`, không tự đặt tên, không `null` / `undefined` |
| P2 | A | NGTF_112 | [NGTF_045] | Tin file của thành viên nhóm có tên file là chuỗi rỗng: dòng = tiền tố + `[Tệp]` |
| P2 | A | NGTF_113 | [NGTF_046] | Tin file không tên gửi qua Gopany: cả nhân sự gửi và nhân sự khác thấy tên nhân sự + `[Tệp]` |
| P2 | A | NGTF_114 | [NGTF_047] | Nhân sự thu hồi tin text của mình trên Gopany: dòng = tên nhân sự + `[Đã thu hồi]` + nội dung cũ ở mọi phiên |
| P2 | A | NGTF_115 | [NGTF_048] | Nhân sự thu hồi tin file có tên trong nhóm: vẫn giữ icon + tên file sau nhãn `[Đã thu hồi]` |
| P2 | A | NGTF_116 | [NGTF_049] | Nhân sự B thu hồi tin do nhân sự A gửi: tiền tố vẫn là tên A ở mọi phiên, không đổi sang tên người thu hồi |
| P2 | A | NGTF_117 | [NGTF_050] | Chính tài khoản gửi rồi thu hồi trên app Zalo: dòng = tên Zalo tài khoản + `[Đã thu hồi]` + nội dung |
| P2 | A | NGTF_118 | [NGTF_051] | Tin file tài khoản gửi từ app Zalo bị thu hồi trên app: tiền tố giữ nguyên như trước thu hồi, không gán nhân sự Gopany |
| P2 | A | NGTF_119 | [NGTF_052] | Nhân sự thu hồi trên Gopany tin do tài khoản gửi từ app Zalo: dòng = tên Zalo tài khoản + `[Đã thu hồi]`, không đổi sang tên nhân sự |
| P2 | A | NGTF_120 | [NGTF_053] | Nhân sự B thu hồi trên Gopany tin tài khoản gửi từ app Zalo vào nhóm: tiền tố giữ nguyên, chi tiết hội thoại ghi người thu hồi |
| P2 | A | NGTF_121 | [NGTF_054] | Chủ tài khoản thu hồi trên app Zalo tin nhân sự đã gửi qua Gopany: tiền tố vẫn là tên nhân sự |
| P2 | A | NGTF_122 | [NGTF_055] | Chủ tài khoản thu hồi trên app Zalo tin file nhân sự B gửi vào nhóm: giữ tên nhân sự B, nhãn, icon + tên file |
| P2 | A | NGTF_123 | [NGTF_056] | Khách thu hồi tin text: nhãn `[Đã thu hồi]` đứng đầu dòng, không tiền tố |
| P2 | A | NGTF_124 | [NGTF_057] | Khách thu hồi tin ảnh: dòng = `[Đã thu hồi] [Hình ảnh]` |
| P2 | A | NGTF_125 | [NGTF_058] | Khách thu hồi tin file có tên: dòng = `[Đã thu hồi]` + icon + tên file, không chuyển thành `[Tệp]` |
| P2 | A | NGTF_126 | [NGTF_059] | Thành viên chưa có gợi nhớ thu hồi tin text trong nhóm: giữ tên Zalo, thêm `[Đã thu hồi]`, giữ nội dung |
| P2 | A | NGTF_127 | [NGTF_060] | Thành viên có tên gợi nhớ thu hồi sticker: tiền tố vẫn là tên gợi nhớ, không đổi về tên Zalo |
| P2 | A | NGTF_128 | [NGTF_061] | Thành viên tên Zalo 27 ký tự thu hồi tin trên desktop: tên vẫn hiển thị đầy đủ, không cắt ở mốc 20 vì có nhãn |
| P2 | A | NGTF_129 | [NGTF_062] | Nhân sự xóa chỉ phía tôi tin mình gửi qua Gopany: dòng của người xóa = tên nhân sự + `[Đã xóa]` + nội dung |
| P2 | A | NGTF_130 | [NGTF_063] | Nhân sự xóa tin khách trong hội thoại cá nhân: `[Đã xóa]` đứng đầu dòng, không thêm tên người xóa |
| P2 | A | NGTF_131 | [NGTF_064] | Nhân sự xóa tin thành viên nhóm: tiền tố giữ tên thành viên, không đổi sang tên người xóa |
| P2 | A | NGTF_132 | [NGTF_065] | Tin tài khoản gửi từ app Zalo chuyển sang đã xóa: dòng = tên Zalo tài khoản + `[Đã xóa]` + nội dung |
| P2 | A | NGTF_133 | [NGTF_066] | Tin file có tên đã xóa: dòng giữ icon + tên file sau nhãn `[Đã xóa]` |
| P2 | A | NGTF_134 | [NGTF_067] | Tin file không tên của khách đã thu hồi: dòng = `[Đã thu hồi] [Tệp]`, không icon, không `null` / `undefined` |
| P2 | A | NGTF_135 | [NGTF_068] | Tin file không tên của thành viên nhóm bị xóa: dòng = tên thành viên + `[Đã xóa] [Tệp]` |
| P2 | A | NGTF_136 | [NGTF_069] | Nhân sự thu hồi tin ảnh gửi qua Gopany: dòng = tên nhân sự + `[Đã thu hồi] [Hình ảnh]` |
| P2 | A | NGTF_137 | [NGTF_070] | Thu hồi tin đang hiển thị: dòng giữ nội dung của chính tin đó kèm nhãn, không lùi về tin trước |
| P2 | A | NGTF_138 | [NGTF_071] | Sau tin khách đã thu hồi, nhân sự gửi tin tiếp theo: dòng chuyển sang tên nhân sự + nội dung mới, không còn nhãn |
| P2 | A | NGTF_139 | [NGTF_072] | Sau tin thành viên đã xóa, thành viên có gợi nhớ gửi tin tiếp theo: dòng đổi người gửi, không giữ `[Đã xóa]` |
| P2 | A | NGTF_140 | [NGTF_073] | Sau tin tài khoản gửi từ app Zalo bị thu hồi, khách gửi file: dòng chỉ còn icon + tên file, không tiền tố, không nhãn |
| P2 | A | NGTF_141 | [NGTF_074] | Cùng nhân sự gửi tin tiếp theo sau khi tự thu hồi: tiền tố giống, nhãn `[Đã thu hồi]` không bị giữ lại |
| P2 | A | NGTF_142 | [NGTF_075] | Trên app Gopany mobile: tin file có tên, file đã thu hồi và ảnh khách hiển thị cùng quy tắc như desktop |
| P3 | A | NGTF_201 | [NGTF_076] | Người gửi nằm ngay trong dòng tin nhắn dưới tên hội thoại, trên desktop và mobile |
| P3 | A | NGTF_202 | [NGTF_077] | Có tiền tố, không nhãn: đúng một dấu `: ` rồi nội dung, không chừa chỗ cho nhãn |
| P3 | A | NGTF_203 | [NGTF_078] | Không tiền tố, không nhãn (khách gửi 1:1): dòng bắt đầu ngay bằng nội dung |
| P3 | A | NGTF_204 | [NGTF_079] | Nhãn không tiền tố đứng đầu dòng; có tiền tố thì thứ tự tên → `: ` → nhãn → nội dung |
| P3 | A | NGTF_205 | [NGTF_080] | Thông báo đổi tên nhóm do Admin thực hiện trên Gopany không ghép tiền tố tên người thao tác |
| P3 | A | NGTF_206 | [NGTF_081] | Thông báo thêm thành viên ngay sau tin đã thu hồi: không tiền tố, không giữ nhãn của tin trước |
| P3 | A | NGTF_207 | [NGTF_082] | Thông báo thành viên rời nhóm (không bật im lặng) không ghép tiền tố tên người rời |
| P3 | A | NGTF_208 | [NGTF_083] | Tin đang hiển thị bị thu hồi: item hội thoại không bị làm mờ trên web và app |
| P3 | A | NGTF_209 | [NGTF_084] | Bố cục, màu, cỡ chữ và cách phân biệt đã đọc / chưa đọc của item giữ như trước triển khai |
| P3 | A | NGTF_210 | [NGTF_085] | Desktop đủ chỗ: tên nhân sự 21 ký tự hiển thị đầy đủ với mọi người xem, kể cả người gửi |
| P3 | A | NGTF_211 | [NGTF_086] | Desktop đủ chỗ: tên Zalo thành viên nhóm 27 ký tự hiển thị đầy đủ |
| P3 | A | NGTF_212 | [NGTF_087] | Desktop đủ chỗ: tên Zalo tài khoản gửi từ app 21 ký tự hiển thị đầy đủ |
| P3 | A | NGTF_213 | [NGTF_088] | Desktop không đủ chỗ: giữ một dòng, tên 21 ký tự không bị cắt riêng, phần vượt ở cuối dòng thành `…` |
| P3 | A | NGTF_214 | [NGTF_089] | Desktop không đủ chỗ với tên gợi nhớ 40 ký tự: tên chỉ bị cắt theo giới hạn cả dòng, không cắt ở 20 |
| P3 | A | NGTF_215 | [NGTF_090] | Mobile: tên nhân sự 14 ký tự (dưới 20) giữ nguyên, không thêm `…` |
| P3 | A | NGTF_216 | [NGTF_091] | Mobile: tên nhân sự đúng 20 ký tự giữ đủ, không thêm `…` (Android + iPhone) |
| P3 | A | NGTF_217 | [NGTF_092] | Mobile: tên nhân sự 21 ký tự hiển thị 20 ký tự đầu + `…` + `: ` (Android + iPhone) |
| P3 | A | NGTF_218 | [NGTF_093] | Mobile: tên Zalo tài khoản gửi từ app đúng 20 ký tự giữ đủ |
| P3 | A | NGTF_219 | [NGTF_094] | Mobile: tên Zalo tài khoản gửi từ app 21 ký tự rút gọn còn 20 + `…` |
| P3 | A | NGTF_220 | [NGTF_095] | Mobile: tên gợi nhớ thành viên 19 ký tự giữ nguyên |
| P3 | A | NGTF_221 | [NGTF_096] | Mobile: tên gợi nhớ thành viên đúng 20 ký tự giữ đủ |
| P3 | A | NGTF_222 | [NGTF_097] | Mobile: tên gợi nhớ thành viên 21 ký tự rút gọn còn 20 + `…` |
| P3 | A | NGTF_223 | [NGTF_098] | Mobile: thành viên chưa có gợi nhớ, tên Zalo 27 ký tự rút gọn còn 20 + `…` |
| P3 | A | NGTF_224 | [NGTF_099] | Mobile: tên gợi nhớ dài tối đa 40 ký tự vẫn chỉ hiển thị 20 ký tự đầu + `…` |
| P3 | A | NGTF_225 | [NGTF_100] | Mobile: tên có emoji ở ký tự thứ 20 — emoji tính 1 ký tự, không bị cắt đôi |
| P3 | A | NGTF_226 | [NGTF_101] | Mobile: thu hồi không làm tên ngắn lại — nhãn không tính vào mốc 20 (Android + iPhone) |
| P3 | A | NGTF_227 | [NGTF_102] | Mobile: tên file 29 ký tự không bị cắt riêng ở mốc 20 |
| P3 | A | NGTF_228 | [NGTF_103] | Desktop: tên file 80 ký tự kèm tiền tố giữ một dòng, cắt cuối dòng, không tăng chiều cao, không đè thời gian |
| P3 | A | NGTF_229 | [NGTF_104] | Desktop: tên 21 ký tự + nhãn thu hồi + nội dung dài vẫn một dòng, nhãn không xuống hàng |
| P3 | A | NGTF_230 | [NGTF_105] | Desktop: hội thoại chưa đọc có dòng dài — `…` dừng trước thời gian và badge, không chồng lấn |
| P3 | A | NGTF_231 | [NGTF_106] | Mobile: tên rút gọn trước rồi cả dòng (tên 21 ký tự + tên file 80 ký tự) giữ một dòng (Android + iPhone) |
| P3 | A | NGTF_232 | [NGTF_107] | Mobile: thành viên tên dài thu hồi tin dài ở hội thoại chưa đọc — tên rút gọn, nhãn, một dòng, không chồng badge |
| P3 | A | NGTF_233 | [NGTF_108] | Desktop: đổi chiều rộng sidebar / cửa sổ thì lượng nội dung hiển thị đổi theo, dòng vẫn một dòng |
| P3 | A | NGTF_234 | [NGTF_109] | Web cửa sổ hẹp dưới 880 px: tên 21 ký tự dùng quy tắc desktop hay mobile |
| P3 | A | NGTF_235 | [NGTF_110] | Web Gopany mở trên trình duyệt điện thoại: tên 27 ký tự dùng quy tắc desktop hay mobile |
| P4 | A | NGTF_301 | [NGTF_111] | Lọc tài khoản ZB, mục Tất cả: 6 hội thoại R-set đúng thứ tự, cả đã đọc lẫn chưa đọc đều hiện dòng theo quy tắc mới, badge giữ nguyên |
| P4 | A | NGTF_302 | [NGTF_112] | Mục Chưa đọc + lọc ZB chỉ còn RS-1, RS-3 với dòng theo quy tắc mới và badge đúng; về Tất cả không đổi |
| P4 | A | NGTF_303 | [NGTF_113] | Mục Nhóm + lọc ZB chỉ còn 3 hội thoại nhóm, tiền tố tên thành viên đúng, thứ tự giữ |
| P4 | A | NGTF_304 | [NGTF_114] | Bộ lọc mới Cá nhân (Z05) + lọc ZB chỉ còn 3 hội thoại 1:1, dòng theo quy tắc mới, thứ tự và badge giữ |
| P4 | A | NGTF_305 | [NGTF_115] | Staff chỉ thấy hội thoại được gán và dòng theo quy tắc mới; không lộ hội thoại / tên người gửi của tài khoản khác; Admin thấy cùng dòng như NS-A |
| P4 | A | NGTF_306 | [NGTF_116] | Tin đang hiển thị bị thu hồi: dòng đổi nhãn nhưng thứ tự hội thoại và trạng thái chưa đọc không đổi |
| P4 | A | NGTF_307 | [NGTF_117] | Mở hội thoại chưa đọc RS-1 (chạy cuối Round): chuyển sang đã đọc, dòng và thứ tự giữ; tin mới dựng lại chưa đọc |
| P4 | A | NGTF_308 | [NGTF_118] | App mobile: R-set lọc ZB hiện dòng theo quy tắc mới (tên ≤ 20 ký tự không "…"), badge và mục Chưa đọc giữ |
| P4 | A | NGTF_309 | [NGTF_119] | Tin lịch sử của khách và của nhân sự gửi qua Gopany hiện dòng mới mà không cần tin mới sau deploy |
| P4 | A | NGTF_310 | [NGTF_120] | Tin lịch sử do chủ ZC gửi từ app Zalo không bị gán bổ sung tên nhân sự Gopany nào ở mọi phiên xem |
| P4 | A | NGTF_311 | [NGTF_121] | Tin lịch sử do chủ ZC gửi từ app Zalo mang tiền tố tên Zalo ZC: đầy đủ trên desktop, rút gọn 20 ký tự trên mobile |
| P4 | A | NGTF_312 | [NGTF_122] | Tin lịch sử của thành viên nhóm dùng tên gợi nhớ hiện hành (đặt sau khi gửi), chưa có thì tên Zalo |
| P4 | A | NGTF_313 | [NGTF_123] | Gỡ rồi đặt lại tên gợi nhớ K2: tiền tố của tin lịch sử HIS-4b đổi theo tên hiện hành, không cần tin mới |
| P4 | A | NGTF_314 | [NGTF_124] | Tin file lịch sử: có tên hiện icon đính kèm + tên file, không tên giữ [Tệp] không null / undefined |
| P4 | A | NGTF_315 | [NGTF_125] | Tin lịch sử đã thu hồi / đã xoá hiện nhãn đứng đầu dòng và giữ nội dung |
| P4 | A | NGTF_316 | [NGTF_126] | Mở chi tiết tin lịch sử: nội dung, file nguồn và trạng thái thu hồi không bị chuyển đổi sau deploy |
| P4 | A | NGTF_317 | [NGTF_127] | App mobile: tin lịch sử mọi nguồn (trừ app Zalo) hiện dòng mới, tên ≤ 20 ký tự không bị rút gọn |
| P4 | A | NGTF_318 | [NGTF_128] | Hai phiên web + app mobile cùng thấy tin Gopany bị chủ ZA thu hồi trên app Zalo (giữ tên nhân sự) rồi tin khách tiếp theo thay thế |
| P4 | A | NGTF_319 | [NGTF_129] | Admin, nhân sự, Staff và app mobile cùng thấy thành viên nhóm thu hồi tin (giữ tên thành viên) rồi tin nhân sự tiếp theo thay thế |
| P1 | B | NGTF_034 | [NGTF_130] | Nhân sự đổi họ tên sau khi gửi: tiền tố tin cũ lấy tên cũ hay tên mới |
| P1 | B | NGTF_035 | [NGTF_131] | Nhân sự bị vô hiệu hóa sau khi gửi: tiền tố tin đang hiển thị |
| P1 | B | NGTF_036 | [NGTF_132] | Tin gửi qua Gopany không có người thực hiện được ghi nhận: dòng tin nhắn hiển thị gì |
| P1 | B | NGTF_037 | [NGTF_133] | Nhân sự gửi tin rất dài bị tách thành nhiều phần: dòng giữ tiền tố nhân sự, hiện phần nào |
| P1 | B | NGTF_038 | [NGTF_134] | Nhân sự gửi bằng tài khoản B vào nhóm có cả A và B: hội thoại của B hiện tên nhân sự, hội thoại của A hiện tên Zalo của B như thành viên |
| P1 | B | NGTF_039 | [NGTF_135] | Thành viên rời nhóm trong im lặng sau khi gửi: tiền tố của tin đang hiển thị |
| P2 | B | NGTF_143 | [NGTF_136] | Khách gửi video, danh thiếp, link, thông tin tài khoản ngân hàng: ghi lại nội dung dòng từng loại |
| P2 | B | NGTF_144 | [NGTF_137] | Thành viên nhóm gửi cụm ảnh và tạo bình chọn: ghi lại nội dung dòng |
| P2 | B | NGTF_145 | [NGTF_138] | Tin nhân sự đang ở trạng thái "Đang gửi": ghi lại tiền tố / nhãn trên dòng |
| P2 | B | NGTF_146 | [NGTF_139] | Tin nhân sự gửi thất bại ("Lỗi gửi"): ghi lại dòng, gửi lại thành công thì dòng đúng quy tắc |
| P2 | B | NGTF_147 | [NGTF_140] | Tin trả lời có trích dẫn: ghi lại phần nội dung trên dòng (chỉ phần trả lời hay kèm trích dẫn) |
| P2 | B | NGTF_148 | [NGTF_141] | Thu hồi một tin cũ hơn tin đang hiển thị: ghi lại dòng có đổi không |
| P2 | B | NGTF_149 | [NGTF_142] | Thu hồi liên tiếp hai tin gần nhất trong vài giây: ghi lại dòng sau lần thu hồi thứ hai |
| P2 | B | NGTF_150 | [NGTF_143] | Nhân sự A "Xóa chỉ phía tôi": ghi lại dòng ở phiên nhân sự B và Admin |
| P2 | B | NGTF_151 | [NGTF_144] | Tên file có nhiều khoảng trắng liên tiếp hoặc khoảng trắng đầu tên: ghi lại tên trên dòng |
| P2 | B | NGTF_152 | [NGTF_145] | Tên file không có phần mở rộng hoặc chỉ có phần mở rộng: ghi lại dòng hiển thị tên hay `[Tệp]` |
| P3 | B | NGTF_236 | [NGTF_146] | Thành viên rời nhóm trong im lặng: dòng của nhóm (ZA là trưởng nhóm) có đổi không |
| P3 | B | NGTF_237 | [NGTF_147] | Mobile: tên gợi nhớ nhập dạng Unicode tổ hợp (NFD) ở biên 20 / 21 ký tự hiển thị |
| P3 | B | NGTF_238 | [NGTF_148] | Mobile: tên gợi nhớ có hai khoảng trắng liền nhau ở biên 21 ký tự và dạng ký tự `…` |
| P4 | B | NGTF_320 | [NGTF_149] | Hội thoại đang ẩn (G024) có tin bị thu hồi: khi hiện lại, dòng đúng trạng thái tin cuối; tin mới thay nhãn cũ |
| P4 | B | NGTF_321 | [NGTF_150] | Tài khoản ZC bị ngắt kết nối: dòng tin nhắn của tin lịch sử vẫn giữ người gửi / nhãn / tên file; kết nối lại không đổi |
| P4 | B | NGTF_322 | [NGTF_151] | Kết quả tìm kiếm theo tên nhóm: ghi nhận dòng tin nhắn dưới kết quả có áp quy tắc mới không |
| P4 | B | NGTF_323 | [NGTF_152] | Tên file chứa chuỗi giống thẻ định dạng hiển thị nguyên văn trên dòng tin nhắn, không thành định dạng |
| P4 | B | NGTF_324 | [NGTF_153] | Tên gợi nhớ thành viên chứa ký tự đặc biệt / chuỗi giống thẻ định dạng hiển thị nguyên văn ở tiền tố nhóm |
| P4 | B | NGTF_325 | [NGTF_154] | EX-1: chuỗi gửi → thu hồi → gửi tiếp → xoá liên tiếp vài giây ở 3 nguồn, dòng luôn khớp tin hiển thị cuối |
| P4 | B | NGTF_326 | [NGTF_155] | EX-2: hai phiên web và app mobile cùng xem chủ ZA gửi / thu hồi từ app Zalo — ba nơi có cùng chuỗi dòng |
| P4 | B | NGTF_327 | [NGTF_156] | EX-3: đổi tên gợi nhớ / tên Zalo dồn dập và tên sát biên 19 / 20 / 21 ký tự trên desktop và mobile |
| P4 | B | NGTF_328 | [NGTF_157] | EX-4: tên file lạ / không tên + thay đổi chiều rộng sidebar, cửa sổ, xoay ngang mobile — dòng luôn một dòng, không null / undefined |
| P4 | B | NGTF_329 | [NGTF_158] | EX-5: nhiều loại tin liên tiếp từ nhiều người vào một nhóm — dòng luôn khớp tin cuối và đúng người gửi |
| P4 | B | NGTF_330 | [NGTF_159] | Trình đọc màn hình đọc đủ dòng tin nhắn khi dòng bị cắt "…" |
| P4 | B | NGTF_331 | [NGTF_160] | Nhãn [Đã thu hồi] / [Đã xóa] đủ tương phản trên hàng đã đọc và chưa đọc |
| P4 | B | NGTF_332 | [NGTF_161] | Icon đính kèm trước tên file được trình đọc màn hình xử lý có nghĩa (có tên hoặc được bỏ qua) |
| P4 | B | NGTF_333 | [NGTF_162] | Thứ tự trình đọc màn hình đọc dòng thu hồi: Người gửi → nhãn → nội dung, trên web và app |
| P4 | B | NGTF_334 | [NGTF_163] | Zoom trình duyệt 200 %: dòng tên dài + nhãn vẫn một dòng, không chồng thời gian / badge |
| P4 | B | NGTF_335 | [NGTF_164] | 20 tin dồn dập từ nhiều người vào một nhóm: dòng cuối đúng người gửi và thời gian ổn định được ghi lại |
| P4 | B | NGTF_336 | [NGTF_165] | Đổi kích thước cửa sổ liên tục: dòng tin nhắn rút gọn lại mượt, luôn một dòng |

## Q tạm → Q chính thức

Số Q lớn nhất đã dùng trước bước gộp: Q-16 (intake Q-01…Q-13, TP §8.1 Q-14…Q-16) → Q mới nối tiếp từ Q-17. Không có cặp Q tạm trùng nghĩa giữa các part (Q-P1-01 khác Q-12: Q-12 hỏi tin / trạng thái thu hồi, Q-P1-01 hỏi tên liên hệ; Q-P3-01 gửi BA cùng Q-11 nhưng là câu riêng) → 5 Q tạm = 5 Q chính thức. Đã thêm vào cuối intake (mục "Q bổ sung từ Phase 3 (18/12)").

| Q tạm | Part | Q chính thức | Nội dung rút gọn | Case (ID lúc gộp, trước dịch +2) | Case (ID hiện hành) |
| --- | --- | --- | --- | --- | --- |
| Q-P1-01 | P1 | Q-17 | Tên gợi nhớ đổi trên app Zalo về Gopany lúc nào (chỉ "Đồng bộ ngay" G006:45 / OOS04 G006:345 hay đồng bộ nền) | [NGTF_021] | [NGTF_021] |
| Q-P2-01 | P2 | Q-18 | Tên file khoảng trắng đầu / cuối / liền nhau, chỉ đuôi, không đuôi: nguyên văn hay chuẩn hóa; chỉ đuôi = có tên hay `[Tệp]` | [NGTF_144], [NGTF_145] | [NGTF_146], [NGTF_147] |
| Q-P2-02 | P2 | Q-19 | Nhân sự có được thu hồi tin của nhân sự khác gửi qua Gopany không (G003:183) | [NGTF_049] | [NGTF_049] |
| Q-P3-01 | P3 | Q-20 | Rời nhóm im lặng: trưởng nhóm (TK liên kết) có nhận thông báo, dòng có đổi không (G008:185 vs TP §4) | [NGTF_146] | [NGTF_148] |
| Q-P4-01 | P4 | Q-21 | Dòng tin nhắn ở kết quả tìm kiếm và hội thoại TK ngắt kết nối có áp quy tắc mới không | [NGTF_150], [NGTF_151] | [NGTF_152], [NGTF_153] |

## Trùng / chồng lấn đã đối chiếu khi gộp

Không có cặp trùng thật (cùng dữ liệu + cùng bước + cùng vế kiểm) → không bỏ case. Các cặp chồng một phần đều giữ, ghi chú ở Note của case (cột "Ghi chú ở" dưới đây ghi case được thêm dòng Note, theo ID hiện hành).

| Cặp (ID part cũ) | Cặp (ID lúc gộp, trước dịch +2) | Cặp (ID hiện hành) | Kết luận | Ghi chú ở (ID hiện hành) |
| --- | --- | --- | --- | --- |
| P1 020 ↔ P3 222 (notes ghi cả hai chiều: [020]↔AC-24[3] P3 và [222]↔AC-07 P1) | [NGTF_020] ↔ [NGTF_097] | [NGTF_020] ↔ [NGTF_097] | Chồng một phần (GN-21 mobile): 020 kiểm vòng đặt → gỡ trên K3 (AC-07), 222 dùng giá trị đặt sẵn cho K2 (AC-24[3]) — giữ cả hai | [NGTF_020], [NGTF_097] |
| P1 033 ↔ P3 215 | [NGTF_033] ↔ [NGTF_090] | [NGTF_033] ↔ [NGTF_090] | Chồng một phần (mobile, nhân sự < 20 ký tự): 033 kiểm ba nguồn, 215 kiểm biên AC-24[1] — giữ | [NGTF_090] |
| P3 204 ↔ P2 123, 126 | [NGTF_079] ↔ [NGTF_056], [NGTF_059] | [NGTF_079] ↔ [NGTF_056], [NGTF_059] | Chồng một phần (cùng luồng K1 / K3 thu hồi): 204 kiểm thứ tự + dấu phân cách bằng DevTools (BR-19), P2 kiểm nhãn theo nguồn (AC-18 / AC-19) — giữ | [NGTF_079] |
| P3 228 ↔ P2 105–110 | [NGTF_103] ↔ [NGTF_038]–[NGTF_043] | [NGTF_103] ↔ [NGTF_038]–[NGTF_043] | Không trùng: 228 dùng F-80 tràn dòng (AC-25), P2 tên ≤ 29 ký tự vừa dòng (AC-12) — giữ | [NGTF_103] |
| P2 128 ↔ P3 211 | [NGTF_061] ↔ [NGTF_086] | [NGTF_061] ↔ [NGTF_086] | Chồng một phần (K5 27 ký tự, desktop đủ chỗ): 128 thêm vế thu hồi (AC-19), 211 chỉ AC-23[1] — giữ | [NGTF_061] |
| P2 147 ↔ P1 026 | [NGTF_140] ↔ [NGTF_026] | [NGTF_142] ↔ [NGTF_026] | Chồng một phần (nhân sự trả lời tin khách): 147 nhóm B ĐO & GHI nội dung (Q-10), 026 khẳng định tiền tố (AC-09) — giữ | [NGTF_026], [NGTF_142] |
| P4 318, 319 ↔ P2 121, 126, 138, 141 | [NGTF_128], [NGTF_129] ↔ [NGTF_054], [NGTF_059], [NGTF_071], [NGTF_074] | [NGTF_128], [NGTF_129] ↔ [NGTF_054], [NGTF_059], [NGTF_071], [NGTF_074] | Chồng một phần: P4 kiểm đồng bộ đa client (XS-7, thêm app mobile / Staff), P2 một client — giữ | [NGTF_128], [NGTF_129] |
| P4 313 ↔ P1 016–018 | [NGTF_123] ↔ [NGTF_016]–[NGTF_018] | [NGTF_123] ↔ [NGTF_016]–[NGTF_018] | Chồng một phần (gỡ / đặt gợi nhớ): 313 kiểm tin lịch sử (BR-26), P1 tin mới (AC-07) — giữ | [NGTF_123] |
| P4 301 ↔ P3 209 | [NGTF_111] ↔ [NGTF_084] | [NGTF_111] ↔ [NGTF_084] | Gần nhau (phân biệt đã đọc / chưa đọc): 301 R-set AC-26, 209 so BL-0 trên bộ H (BR-24) — khác dữ liệu, giữ | [NGTF_111], [NGTF_084] |
| P2 151, 152 / P2 108, 109 (F-SPEC) ↔ P4 323, 324 | [NGTF_144], [NGTF_145], [NGTF_041], [NGTF_042] ↔ [NGTF_152], [NGTF_153] | [NGTF_146], [NGTF_147], [NGTF_041], [NGTF_042] ↔ [NGTF_154], [NGTF_155] | Không trùng: "tên file ký tự đặc biệt ×2" của TP §7 P4 không viết riêng; F-SPEC ở nhóm A P2, tên file biên ở nhóm B P2, P4 chỉ có F-HTML (323) và gợi nhớ ký tự đặc biệt (324) | — |

## Sửa nội dung khi gộp (ngoài đổi số)

- Q tạm → Q chính thức trong Note và tiêu đề nhóm: [NGTF_021], [NGTF_049], [NGTF_144], [NGTF_145], [NGTF_146], [NGTF_150], [NGTF_151]; tiêu đề nhóm B "Tên file biên (Q-18)", "Thông báo hệ thống và cách đếm 20 ký tự chưa chốt (Q-20, Q-05)".
- Tham chiếu part → ID mới: [NGTF_020] ("biên 19/20/21 thuộc P3" → [NGTF_090]–[NGTF_101]), [NGTF_026], [NGTF_027] ("Q-10 (P2)" → [NGTF_140]), [NGTF_061] ("mobile + thu hồi thuộc P3" → [NGTF_101], [NGTF_107]), [NGTF_140] ("thuộc P1" → [NGTF_026]–[NGTF_028]), [NGTF_079] ("thuộc P2" → [NGTF_056]–[NGTF_060]), [NGTF_083] ("P2 AC-20" → [NGTF_062]–[NGTF_066]), [NGTF_084] ("P4" → [NGTF_119]–[NGTF_127]), [NGTF_093] (Precondition "R-set của P4" → [NGTF_111]–[NGTF_115], [NGTF_118]), [NGTF_103] ("thuộc P2" → [NGTF_038]–[NGTF_043]), [NGTF_105] ("AC-26 thuộc P4" → [NGTF_111]–[NGTF_118]), [NGTF_107] ("AC-19 desktop thuộc P2" → [NGTF_059]–[NGTF_061]), [NGTF_149], [NGTF_150] ("TP §7 P4" → "TP §7 (QA bổ sung)").
- Thêm dòng Note: ghi chú chồng lấn ở 11 case (bảng trên); ràng buộc chạy ở [NGTF_093] (sau [NGTF_111]–[NGTF_115], [NGTF_118]).
- Không đổi Trace / Expected / Category / nhóm của case nào.

## Mới sau review loop 0 (18/12/2026)

Nguồn: `wiki/qa/reviews/REVIEW-NR-NGUOI-GUI-TEN-FILE.md` SF-4 (thiếu Edge cho AC-09 / AC-10). Hai case mới đặt cuối nhóm A; Expected viết hoàn toàn từ chữ AC / BR (`ZNG:65`, `:66`, `:67`, `:102`, `:103`, `:105`). Tổng sau sửa: **167 case** (A 131 · B 36), Chờ 18 (không đổi).

| ID mới | Nhóm | Trace | Purpose |
| --- | --- | --- | --- |
| [NGTF_130] | A | AC-09 · BR-07 · BR-05 · BR-08 | Thành viên trả lời tin ảnh của thành viên khác trong nhóm: tiền tố là người trả lời, không lấy tên người gửi tin ảnh được trích dẫn |
| [NGTF_131] | A | AC-10 · BR-07 · BR-09 · AC-12 · GA-04 | Nhân sự chuyển tiếp qua Gopany tin file của thành viên nhóm sang hội thoại cá nhân: tiền tố là nhân sự chuyển tiếp, nội dung là icon + tên file |

### Bảng dịch ID nhóm B (+2)

Đã đổi trong file case chính (mọi tham chiếu chéo, mã đầu nội dung tin test `NGTF_nnn …`, Q table, Thống kê, Quy ước) và mục "Q bổ sung từ Phase 3 (18/12)" cuối intake. Mục Lịch sử cập nhật của file case giữ ID cũ (ghi nhận lịch sử).

| ID lúc gộp | ID sau review loop 0 | Part · ID part | Purpose |
| --- | --- | --- | --- |
| [NGTF_130] | [NGTF_132] | P1 · NGTF_034 | Nhân sự đổi họ tên sau khi gửi: tiền tố tin cũ lấy tên cũ hay tên mới |
| [NGTF_131] | [NGTF_133] | P1 · NGTF_035 | Nhân sự bị vô hiệu hóa sau khi gửi: tiền tố tin đang hiển thị |
| [NGTF_132] | [NGTF_134] | P1 · NGTF_036 | Tin gửi qua Gopany không có người thực hiện được ghi nhận: dòng tin nhắn hiển thị gì |
| [NGTF_133] | [NGTF_135] | P1 · NGTF_037 | Nhân sự gửi tin rất dài bị tách thành nhiều phần: dòng giữ tiền tố nhân sự, hiện phần nào |
| [NGTF_134] | [NGTF_136] | P1 · NGTF_038 | Nhân sự gửi bằng tài khoản B vào nhóm có cả A và B: hội thoại của B hiện tên nhân sự, hội thoại của A hiện tên Zalo của B như thành viên |
| [NGTF_135] | [NGTF_137] | P1 · NGTF_039 | Thành viên rời nhóm trong im lặng sau khi gửi: tiền tố của tin đang hiển thị |
| [NGTF_136] | [NGTF_138] | P2 · NGTF_143 | Khách gửi video, danh thiếp, link, thông tin tài khoản ngân hàng: ghi lại nội dung dòng từng loại |
| [NGTF_137] | [NGTF_139] | P2 · NGTF_144 | Thành viên nhóm gửi cụm ảnh và tạo bình chọn: ghi lại nội dung dòng |
| [NGTF_138] | [NGTF_140] | P2 · NGTF_145 | Tin nhân sự đang ở trạng thái "Đang gửi": ghi lại tiền tố / nhãn trên dòng |
| [NGTF_139] | [NGTF_141] | P2 · NGTF_146 | Tin nhân sự gửi thất bại ("Lỗi gửi"): ghi lại dòng, gửi lại thành công thì dòng đúng quy tắc |
| [NGTF_140] | [NGTF_142] | P2 · NGTF_147 | Tin trả lời có trích dẫn: ghi lại phần nội dung trên dòng (chỉ phần trả lời hay kèm trích dẫn) |
| [NGTF_141] | [NGTF_143] | P2 · NGTF_148 | Thu hồi một tin cũ hơn tin đang hiển thị: ghi lại dòng có đổi không |
| [NGTF_142] | [NGTF_144] | P2 · NGTF_149 | Thu hồi liên tiếp hai tin gần nhất trong vài giây: ghi lại dòng sau lần thu hồi thứ hai |
| [NGTF_143] | [NGTF_145] | P2 · NGTF_150 | Nhân sự A "Xóa chỉ phía tôi": ghi lại dòng ở phiên nhân sự B và Admin |
| [NGTF_144] | [NGTF_146] | P2 · NGTF_151 | Tên file có nhiều khoảng trắng liên tiếp hoặc khoảng trắng đầu tên: ghi lại tên trên dòng |
| [NGTF_145] | [NGTF_147] | P2 · NGTF_152 | Tên file không có phần mở rộng hoặc chỉ có phần mở rộng: ghi lại dòng hiển thị tên hay `[Tệp]` |
| [NGTF_146] | [NGTF_148] | P3 · NGTF_236 | Thành viên rời nhóm trong im lặng: dòng của nhóm (ZA là trưởng nhóm) có đổi không |
| [NGTF_147] | [NGTF_149] | P3 · NGTF_237 | Mobile: tên gợi nhớ nhập dạng Unicode tổ hợp (NFD) ở biên 20 / 21 ký tự hiển thị |
| [NGTF_148] | [NGTF_150] | P3 · NGTF_238 | Mobile: tên gợi nhớ có hai khoảng trắng liền nhau ở biên 21 ký tự và dạng ký tự `…` |
| [NGTF_149] | [NGTF_151] | P4 · NGTF_320 | Hội thoại đang ẩn (G024) có tin bị thu hồi: khi hiện lại, dòng đúng trạng thái tin cuối; tin mới thay nhãn cũ |
| [NGTF_150] | [NGTF_152] | P4 · NGTF_321 | Tài khoản ZC bị ngắt kết nối: dòng tin nhắn của tin lịch sử vẫn giữ người gửi / nhãn / tên file; kết nối lại không đổi |
| [NGTF_151] | [NGTF_153] | P4 · NGTF_322 | Kết quả tìm kiếm theo tên nhóm: ghi nhận dòng tin nhắn dưới kết quả có áp quy tắc mới không |
| [NGTF_152] | [NGTF_154] | P4 · NGTF_323 | Tên file chứa chuỗi giống thẻ định dạng hiển thị nguyên văn trên dòng tin nhắn, không thành định dạng |
| [NGTF_153] | [NGTF_155] | P4 · NGTF_324 | Tên gợi nhớ thành viên chứa ký tự đặc biệt / chuỗi giống thẻ định dạng hiển thị nguyên văn ở tiền tố nhóm |
| [NGTF_154] | [NGTF_156] | P4 · NGTF_325 | EX-1: chuỗi gửi → thu hồi → gửi tiếp → xoá liên tiếp vài giây ở 3 nguồn, dòng luôn khớp tin hiển thị cuối |
| [NGTF_155] | [NGTF_157] | P4 · NGTF_326 | EX-2: hai phiên web và app mobile cùng xem chủ ZA gửi / thu hồi từ app Zalo — ba nơi có cùng chuỗi dòng |
| [NGTF_156] | [NGTF_158] | P4 · NGTF_327 | EX-3: đổi tên gợi nhớ / tên Zalo dồn dập và tên sát biên 19 / 20 / 21 ký tự trên desktop và mobile |
| [NGTF_157] | [NGTF_159] | P4 · NGTF_328 | EX-4: tên file lạ / không tên + thay đổi chiều rộng sidebar, cửa sổ, xoay ngang mobile — dòng luôn một dòng, không null / undefined |
| [NGTF_158] | [NGTF_160] | P4 · NGTF_329 | EX-5: nhiều loại tin liên tiếp từ nhiều người vào một nhóm — dòng luôn khớp tin cuối và đúng người gửi |
| [NGTF_159] | [NGTF_161] | P4 · NGTF_330 | Trình đọc màn hình đọc đủ dòng tin nhắn khi dòng bị cắt "…" |
| [NGTF_160] | [NGTF_162] | P4 · NGTF_331 | Nhãn [Đã thu hồi] / [Đã xóa] đủ tương phản trên hàng đã đọc và chưa đọc |
| [NGTF_161] | [NGTF_163] | P4 · NGTF_332 | Icon đính kèm trước tên file được trình đọc màn hình xử lý có nghĩa (có tên hoặc được bỏ qua) |
| [NGTF_162] | [NGTF_164] | P4 · NGTF_333 | Thứ tự trình đọc màn hình đọc dòng thu hồi: Người gửi → nhãn → nội dung, trên web và app |
| [NGTF_163] | [NGTF_165] | P4 · NGTF_334 | Zoom trình duyệt 200 %: dòng tên dài + nhãn vẫn một dòng, không chồng thời gian / badge |
| [NGTF_164] | [NGTF_166] | P4 · NGTF_335 | 20 tin dồn dập từ nhiều người vào một nhóm: dòng cuối đúng người gửi và thời gian ổn định được ghi lại |
| [NGTF_165] | [NGTF_167] | P4 · NGTF_336 | Đổi kích thước cửa sổ liên tục: dòng tin nhắn rút gọn lại mượt, luôn một dòng |
