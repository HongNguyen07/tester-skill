# Ánh xạ ID tạm → ID chính thức — CR-THONG-BAO-CHAT (ghép 2026-11-14)

Nguồn: 3 phần viết song song `CR-THONG-BAO-CHAT-P1.md` … `-P3.md` (cùng thư mục này) → `wiki/qa/test-cases/CR-THONG-BAO-CHAT.md`. Thứ tự đánh số: nhóm A của P1 → P2 → P3, rồi nhóm B của P1 → P2 → P3 (tiền lệ NR-DA-XEM-TIN-GUI, CR-CUM-ANH). Mọi tham chiếu `[TBCH_nn]` và số case trong nhãn tin `TBCH-<nn>-<lần>-<giây>` đã đổi theo bảng này trong một lượt (không thay tuần tự). Purpose ở cột cuối là của bản đã ghép.

| Khối | ID tạm | ID mới |
| --- | --- | --- |
| P1 A | 01–16 | 01–16 |
| P2 A | 101–116 | 17–32 |
| P3 A | 201–228 | 33–60 |
| P1 B | 17–53 | 61–97 |
| P2 B | 117–158 | 98–139 |
| P3 B | 229–256 | 140–167 |

Q tạm → Q chính thức: Q-P1-01 + Q-P2-01 → Q-21 · Q-P1-02 → Q-22 · Q-P1-03 → Q-23 · Q-P2-02 → Q-24 · Q-P2-03 → Q-25 · Q-P2-04 → Q-26 · Q-P2-05 → Q-27 · Q-P2-06 → Q-28 · Q-P2-07 → Q-29. Q-30…Q-35 (P3) giữ số.

Dòng case khác bản part ngoài ID / nhãn tin / mã Q: [TBCH_09] (cũ [TBCH_09]) thêm một dòng Note; [TBCH_32] (cũ [TBCH_116]) thêm một dòng Note.

## Bảng đầy đủ

| ID tạm | ID mới | Phần | Nhóm | Purpose |
| --- | --- | --- | --- | --- |
| [TBCH_01] | [TBCH_01] | P1 | A | dm — B giữ mở đúng hội thoại với A ≥ 6s rồi A gửi tin → không popup trong 30s; log `already_read` (§6#2) |
| [TBCH_02] | [TBCH_02] | P1 | A | group — B giữ mở đúng nhóm ≥ 6s rồi A gửi tin → không popup cho B, log `already_read` |
| [TBCH_03] | [TBCH_03] | P1 | A | channel — B giữ mở đúng kênh ≥ 6s rồi A gửi tin thường (không @mention) → không popup cho B, log `already_read` |
| [TBCH_04] | [TBCH_04] | P1 | A | dm — hai tin cách nhau 20s (hai cửa sổ liên tiếp), B giữ mở suốt → cả hai đợt đều không popup, mỗi đợt một `already_read` |
| [TBCH_05] | [TBCH_05] | P1 | A | dm — B đóng hẳn trình duyệt (Chrome chạy nền Bật), A gửi tin → B nhận popup hệ điều hành sau ~8–10s (§6#1) |
| [TBCH_06] | [TBCH_06] | P1 | A | dm — B đang ở hội thoại khác (cùng tab Gopany), A gửi tin → B nhận thông báo sau ~8–10s (§6#3) |
| [TBCH_07] | [TBCH_07] | P1 | A | dm — B đang ở màn hình Gopany không phải màn chat, A gửi tin → B nhận thông báo sau ~8–10s (§6#3 "màn hình khác") |
| [TBCH_08] | [TBCH_08] | P1 | A | dm — tab Gopany của B ở nền (B xem tab Chrome khác), A gửi tin → B nhận popup sau ~8–10s (§1.2 "tab khác") |
| [TBCH_09] | [TBCH_09] | P1 | A | dm — A gửi 5 tin trong 10s, B không mở hội thoại → số thẻ của hội thoại ≤ 1 tại mọi thời điểm (§6#4, GA-02) |
| [TBCH_10] | [TBCH_10] | P1 | A | dm — 5 tin trong 10s: số lần popup nảy lên / số lần có âm thanh trong §6#4 (nghĩa của "tối đa 1 popup") |
| [TBCH_11] | [TBCH_11] | P1 | A | dm — hai đợt cách nhau 12s: thẻ đợt hai thay thẻ đợt một; đợt hai có nảy lại / âm thanh không |
| [TBCH_12] | [TBCH_12] | P1 | A | dm — nội dung thẻ khi gộp nhiều tin: thẻ đợt một và đợt hai hiển thị tin nào / tiêu đề gì |
| [TBCH_13] | [TBCH_13] | P1 | A | dm — 3 tin ở giây 0, 3, 6 (trong một cửa sổ) → một lần hiển thị tính từ tin đầu; log `window_open` cho tin thứ hai và thứ ba |
| [TBCH_14] | [TBCH_14] | P1 | A | dm — tin thứ hai gửi ở giây 7 (trước biên 8s) được gộp vào job của tin đầu → chỉ một lần hiển thị |
| [TBCH_15] | [TBCH_15] | P1 | A | dm — tin thứ hai gửi ở giây 9 (sau biên 8s) mở cửa sổ mới → hai lần hiển thị, lần hai sau W kể từ tin 2 |
| [TBCH_16] | [TBCH_16] | P1 | A | support — B offline, A gửi tin @mention B → chưa có popup ở giây 30 và 100, popup đến sau 120–122s (không phải 8s) (§6#9) |
| [TBCH_17] | [TBCH_61] | P1 | B | support — B giữ mở đúng hội thoại support rồi A gửi tin @mention B → có / không popup trong 150s |
| [TBCH_18] | [TBCH_62] | P1 | B | dm — hội thoại A–B còn được chọn nhưng tab Gopany của B đã ở nền → có / không popup |
| [TBCH_19] | [TBCH_63] | P1 | B | dm — tab Gopany hiển thị ở đúng hội thoại nhưng cửa sổ Chrome mất focus → có / không popup |
| [TBCH_20] | [TBCH_64] | P1 | B | dm — B đọc hội thoại ở thiết bị / profile thứ hai (B2), profile chính của B đứng ở hội thoại khác → có / không popup ở mỗi nơi |
| [TBCH_21] | [TBCH_65] | P1 | B | dm — B mở đúng hội thoại ở giây 3 sau khi A gửi (đua với job 8s) → tỉ lệ có / không popup |
| [TBCH_22] | [TBCH_66] | P1 | B | dm — B mở đúng hội thoại ở giây 7 sau khi A gửi (sát biên 8s) → tỉ lệ có / không popup |
| [TBCH_23] | [TBCH_67] | P1 | B | dm — request đánh dấu đã đọc của B bị chặn khi B giữ mở đúng hội thoại → có popup không (mô tả rollback "người đang mở vẫn thấy popup") |
| [TBCH_24] | [TBCH_68] | P1 | B | dm — B mở rồi rời hội thoại A–B trong < 1s (trước khi FE kịp đánh dấu đã đọc) → có / không popup |
| [TBCH_25] | [TBCH_69] | P1 | B | group — B ở màn Gopany không phải màn chat, A gửi tin vào nhóm → thời điểm thông báo |
| [TBCH_26] | [TBCH_70] | P1 | B | group — tab Gopany của B ở nền (B xem tab Chrome khác), A gửi tin vào nhóm → thời điểm popup |
| [TBCH_27] | [TBCH_71] | P1 | B | group — B đóng hẳn trình duyệt (Chrome chạy nền Bật), A gửi tin vào nhóm → thời điểm popup |
| [TBCH_28] | [TBCH_72] | P1 | B | channel — B ở màn Gopany không phải màn chat, A gửi tin thường vào kênh → thời điểm thông báo |
| [TBCH_29] | [TBCH_73] | P1 | B | channel — tab Gopany của B ở nền, A gửi tin thường vào kênh → thời điểm popup |
| [TBCH_30] | [TBCH_74] | P1 | B | channel — B đóng hẳn trình duyệt (Chrome chạy nền Bật), A gửi tin thường vào kênh → thời điểm popup |
| [TBCH_31] | [TBCH_75] | P1 | B | dm — B đóng hẳn trình duyệt khi Chrome KHÔNG chạy nền → popup có hiện không; mở lại Chrome thì sao |
| [TBCH_32] | [TBCH_76] | P1 | B | dm — B đóng hết tab Gopany nhưng Chrome còn chạy (còn tab khác), A gửi tin → thời điểm popup |
| [TBCH_33] | [TBCH_77] | P1 | B | dm — hai thiết bị cùng tài khoản B (B và B2) đều ở màn khác, A gửi tin → mỗi thiết bị nhận mấy thẻ, lúc nào |
| [TBCH_34] | [TBCH_78] | P1 | B | dm — máy B bật Do Not Disturb / Focus Assist, A gửi tin → popup nổi có hiện không; thẻ có nằm trong trung tâm thông báo |
| [TBCH_35] | [TBCH_79] | P1 | B | dm — quyền Notification của Gopany trên P-B bị chặn (Block), A gửi tin → có popup / toast nào không |
| [TBCH_36] | [TBCH_80] | P1 | B | dm — cửa sổ Chrome của B thu nhỏ rồi màn hình khoá, A gửi tin → thời điểm popup / thẻ |
| [TBCH_37] | [TBCH_81] | P1 | B | dm — B đóng tay thẻ đợt một rồi A gửi tin mới sau cửa sổ → thẻ mới xuất hiện, số thẻ |
| [TBCH_38] | [TBCH_82] | P1 | B | dm — B đang gõ liên tục trong ô soạn tin của hội thoại khác trong suốt cửa sổ, A gửi tin → vẫn có thông báo không (presence "đang hoạt động") |
| [TBCH_39] | [TBCH_83] | P1 | B | hai hội thoại cùng người nhận B (A–B và C–B) cùng có tin trong 6s → mỗi hội thoại một thẻ, hai thẻ không thay nhau |
| [TBCH_40] | [TBCH_84] | P1 | B | group — A và C cùng gửi vào nhóm trong 10s, B không mở nhóm → số thẻ của B, số lần hiển thị |
| [TBCH_41] | [TBCH_85] | P1 | B | channel — A gửi 5 tin trong 10s vào kênh, B không mở kênh → số thẻ và số lần hiển thị |
| [TBCH_42] | [TBCH_86] | P1 | B | dm — A nhắn liên tục 60s (20 tin, mỗi 3s), B không mở hội thoại → số thẻ lớn nhất, số lần hiển thị, khoảng cách giữa các lần |
| [TBCH_43] | [TBCH_87] | P1 | B | dm — B đóng hẳn trình duyệt, A gửi 5 tin trong 10s; sau đó B mở Chrome, vào hội thoại và đọc → số thẻ, thẻ có tự đóng không |
| [TBCH_44] | [TBCH_88] | P1 | B | dm — tin thứ hai gửi đúng biên 8s (7.8–8.2s) → gộp hay tách thành hai lần hiển thị |
| [TBCH_45] | [TBCH_89] | P1 | B | support — tin thứ hai @mention gửi ở giây 119 (trước biên 120s) → gộp hay tách |
| [TBCH_46] | [TBCH_90] | P1 | B | support — tin thứ hai @mention gửi ở giây 121 (sau biên 120s) → gộp hay tách |
| [TBCH_47] | [TBCH_91] | P1 | B | group — B và C đều ở màn khác; B đọc nhóm ở giây 5, C không đọc → cửa sổ độc lập theo người nhận |
| [TBCH_48] | [TBCH_92] | P1 | B | dm — B nhận từ hai hội thoại, tin của hai hội thoại cách nhau 5s → hai cửa sổ độc lập, hai thẻ theo thời điểm riêng |
| [TBCH_49] | [TBCH_93] | P1 | B | group — A (giây 0) và C (giây 4) cùng gửi vào nhóm → một job cho B; log `window_open` cho tin của C |
| [TBCH_50] | [TBCH_94] | P1 | B | dm — ba đợt cách nhau 12s (giây 0, 12, 24) → mỗi đợt tách đúng ~W, không kẹt / lệch tích luỹ |
| [TBCH_51] | [TBCH_95] | P1 | B | dm — đo thời gian gửi → thông báo (PS-01) với 3 mẫu cách nhau ≥ 15s |
| [TBCH_52] | [TBCH_96] | P1 | B | group — 2 tin ở giây 0 và 5 (một cửa sổ), B không mở nhóm → một lần hiển thị tính từ tin đầu |
| [TBCH_53] | [TBCH_97] | P1 | B | channel — 2 tin ở giây 0 và 5 (một cửa sổ), B không mở kênh → một lần hiển thị tính từ tin đầu |
| [TBCH_101] | [TBCH_17] | P2 | A | Group — C gửi tin, A và B đang ở hội thoại khác đều nhận thông báo sau cửa sổ W (§6#6) |
| [TBCH_102] | [TBCH_18] | P2 | A | Channel — thành viên gửi tin thường không @mention, B ở hội thoại khác nhận thông báo sau W (§6#7) |
| [TBCH_103] | [TBCH_19] | P2 | A | dm — chỉ người còn lại (B) nhận thông báo; tab khác của người gửi (A) không nhận |
| [TBCH_104] | [TBCH_20] | P2 | A | Channel — A gửi tin thường, cả B và C (đang ở hội thoại khác) đều nhận; tab khác của A không nhận |
| [TBCH_105] | [TBCH_21] | P2 | A | Support — tin có @mention, người nhận offline: không báo ở cửa sổ nhanh, báo sau D (§6#9) |
| [TBCH_106] | [TBCH_22] | P2 | A | Support — tin không @mention, không giao tin: B không nhận thông báo, log ghi `channel_not_addressed` (§6#9) |
| [TBCH_107] | [TBCH_23] | P2 | A | Support — người được @mention đang online ở hội thoại khác: có nhận thông báo không (presence giữ nguyên) |
| [TBCH_108] | [TBCH_24] | P2 | A | dm — B tắt tiếng hội thoại thì không nhận thông báo, log `muted`; bỏ tắt tiếng thì nhận lại (§6#5) |
| [TBCH_109] | [TBCH_25] | P2 | A | Task — bình luận tác vụ không tạo thẻ thuộc luồng digest chat (tag chat-conv) |
| [TBCH_110] | [TBCH_26] | P2 | A | Task — tin vào hội thoại `kind=task` ghi log `task_conversation` và không mở cửa sổ gom |
| [TBCH_111] | [TBCH_27] | P2 | A | Omnichannel (Zalo / Facebook) — tin khách đến vẫn đi đường cũ, không mang khóa gom chat-conv |
| [TBCH_112] | [TBCH_28] | P2 | A | Thông báo hệ thống (giao việc cho B) — đến không bị gom theo cửa sổ nhanh, không mang tag chat-conv |
| [TBCH_113] | [TBCH_29] | P2 | A | Cờ bỏ presence chỉ áp cho tin chat: B online ở màn khác nhận popup tin dm nhưng không nhận popup thông báo hệ thống |
| [TBCH_114] | [TBCH_30] | P2 | A | dm — hết cửa sổ gom, tin chưa đọc tạo bản ghi chuông cho B cùng lúc đẩy thông báo |
| [TBCH_115] | [TBCH_31] | P2 | A | Tắt khẩn cấp push Workflow (`PUSH_TYPE_WORKFLOW=false`): popup dừng, chuông trong web vẫn nhận bản ghi |
| [TBCH_116] | [TBCH_32] | P2 | A | Support — bản ghi chuông cho tin @mention xuất hiện ngay hay sau D; đối chiếu bước kiểm chuông của NR-SUPPORT-01 |
| [TBCH_117] | [TBCH_98] | P2 | B | Người ngoài kênh (U-X) không nhận thông báo tin của kênh |
| [TBCH_118] | [TBCH_99] | P2 | B | Người ngoài nhóm (U-X) không nhận thông báo tin của group |
| [TBCH_119] | [TBCH_100] | P2 | B | Người thứ ba (C) không thuộc dm A–B không nhận thông báo dm |
| [TBCH_120] | [TBCH_101] | P2 | B | Group — tab khác của người gửi không nhận thông báo tin của chính mình |
| [TBCH_121] | [TBCH_102] | P2 | B | Người bị gỡ khỏi kênh ở giây 2 của cửa sổ: có nhận thông báo / nội dung tin không |
| [TBCH_122] | [TBCH_103] | P2 | B | Thành viên tự rời nhóm ở giây 2 của cửa sổ: có nhận thông báo / nội dung tin không |
| [TBCH_123] | [TBCH_104] | P2 | B | Tin bị xoá ở giây 2 của cửa sổ: popup có hiện tin đã xoá không |
| [TBCH_124] | [TBCH_105] | P2 | B | B đăng xuất ở giây 2 của cửa sổ (Chrome vẫn chạy): popup có còn đến và có lộ nội dung không |
| [TBCH_125] | [TBCH_106] | P2 | B | Kênh lớn (≥ 30 thành viên): số thành viên thật nhận, thời gian đến, người gửi vẫn không nhận |
| [TBCH_126] | [TBCH_107] | P2 | B | Channel — tin @mention B: B và C nhận khác nhau không (số thẻ, thời điểm, nội dung) |
| [TBCH_127] | [TBCH_108] | P2 | B | Kênh chung: nhân sự cùng công ty chưa tham gia kênh có thấy kênh và nhận thông báo không |
| [TBCH_128] | [TBCH_109] | P2 | B | Nhân sự công ty khác (U-Z) không nhận thông báo tin của kênh công ty A |
| [TBCH_129] | [TBCH_110] | P2 | B | dm — đảo vai: B gửi, A nhận; tab khác của B không nhận |
| [TBCH_130] | [TBCH_111] | P2 | B | Support — tin @mention C (không @B): chỉ C nhận sau D, B không nhận |
| [TBCH_131] | [TBCH_112] | P2 | B | Support — tin 1 không @mention rồi tin 2 có @mention ở giây 30: thẻ đến sau D tính từ tin nào |
| [TBCH_132] | [TBCH_113] | P2 | B | Support — @mention nhân sự không thuộc hội thoại (U-X): có nhận thông báo / nội dung không |
| [TBCH_133] | [TBCH_114] | P2 | B | Support — người gửi tự @mention chính mình: tab khác của người gửi có nhận không |
| [TBCH_134] | [TBCH_115] | P2 | B | Support — một tin @mention cả B và C: hai người nhận độc lập, cùng nhận ở D |
| [TBCH_135] | [TBCH_116] | P2 | B | Support — "giao tin" cho B (không @mention): có thông báo sau D không |
| [TBCH_136] | [TBCH_117] | P2 | B | Hai `kind` cùng lúc: dm A–B báo sau W, support @mention B báo sau D; hai thẻ cùng tồn tại |
| [TBCH_137] | [TBCH_118] | P2 | B | Group — B tắt tiếng nhóm: B không nhận, C (không tắt tiếng) vẫn nhận |
| [TBCH_138] | [TBCH_119] | P2 | B | Channel — B tắt tiếng kênh: B không nhận, C vẫn nhận |
| [TBCH_139] | [TBCH_120] | P2 | B | Support — B tắt tiếng hội thoại, vẫn được @mention: có nhận thông báo không |
| [TBCH_140] | [TBCH_121] | P2 | B | Group — B tắt tiếng nhóm, bị @mention: có nhận thông báo không |
| [TBCH_141] | [TBCH_122] | P2 | B | Bật tắt tiếng ở giây 3, sau khi cửa sổ đã mở: popup ở giây W còn đến không |
| [TBCH_142] | [TBCH_123] | P2 | B | Tắt tiếng chỉ áp cho hội thoại đã tắt: B vẫn nhận thông báo của nhóm khác không tắt tiếng |
| [TBCH_143] | [TBCH_124] | P2 | B | Tắt tiếng thiết lập ở profile B: profile B2 (cùng tài khoản) có còn nhận không |
| [TBCH_144] | [TBCH_125] | P2 | B | Hội thoại đã tắt tiếng: chuông trong web có bản ghi cho tin không |
| [TBCH_145] | [TBCH_126] | P2 | B | Task — hình thức thẻ thực tế của bình luận tác vụ (tag, thời điểm, tiêu đề) khi B ở màn khác |
| [TBCH_146] | [TBCH_127] | P2 | B | Task — B online và B offline: bình luận tác vụ có bị lọc presence như cũ không |
| [TBCH_147] | [TBCH_128] | P2 | B | Task — 3 bình luận cách 2 s: không có cửa sổ gom 8 s; số thẻ thực tế |
| [TBCH_148] | [TBCH_129] | P2 | B | Omnichannel — 3 tin khách cách 3 s: số thẻ và nhịp không theo cửa sổ nhanh |
| [TBCH_149] | [TBCH_130] | P2 | B | Hai thông báo hệ thống liên tiếp (giao 2 việc): số thẻ, tag, có bị thay nhau không |
| [TBCH_150] | [TBCH_131] | P2 | B | Tin dm và thông báo hệ thống đến gần nhau: hai thẻ khác tag không thay nhau |
| [TBCH_151] | [TBCH_132] | P2 | B | Baseline bản trước CR: dm A–B gửi khi B ở màn khác — thời điểm popup và lọc presence |
| [TBCH_152] | [TBCH_133] | P2 | B | dm — thời điểm bản ghi chuông xuất hiện so với thẻ OS (đo PS-04) |
| [TBCH_153] | [TBCH_134] | P2 | B | B giữ mở đúng dm ≥ 6 s trước khi A gửi: có bản ghi chuông cho tin đã đọc không |
| [TBCH_154] | [TBCH_135] | P2 | B | Tin chat dm, group, channel nằm ở tab nào của Trung tâm thông báo |
| [TBCH_155] | [TBCH_136] | P2 | B | B ở hội thoại khác trong tab Gopany đang hiển thị: thông báo đến dưới dạng OS popup hay toast trong app |
| [TBCH_156] | [TBCH_137] | P2 | B | Group: người nhận có bản ghi chuông, người gửi không có bản ghi chuông cho tin của chính mình |
| [TBCH_157] | [TBCH_138] | P2 | B | 5 tin liên tiếp trong cùng cửa sổ: chuông có một hay nhiều bản ghi |
| [TBCH_158] | [TBCH_139] | P2 | B | Bản ghi chuông còn sau khi tải lại trang, đăng nhập lại và khi B vừa mở lại Chrome |
| [TBCH_201] | [TBCH_33] | P3 | A | dm — thẻ thông báo của hội thoại mang `tag = chat-conv-{conversationId}` và `renotify = true` |
| [TBCH_202] | [TBCH_34] | P3 | A | group — thẻ của nhóm mang `tag = chat-conv-{conversationId}`, khác tag của dm |
| [TBCH_203] | [TBCH_35] | P3 | A | channel — thẻ của kênh mang `tag = chat-conv-{conversationId}` khi tin thường không @mention |
| [TBCH_204] | [TBCH_36] | P3 | A | support — thẻ của hội thoại hỗ trợ cũng mang `tag = chat-conv-{conversationId}` sau D |
| [TBCH_205] | [TBCH_37] | P3 | A | dm — tiêu đề và nội dung thẻ hiển thị gì (người gửi, trích tin, độ dài tối đa) |
| [TBCH_206] | [TBCH_38] | P3 | A | group — thẻ của nhóm có tên nhóm / tên người gửi không |
| [TBCH_207] | [TBCH_39] | P3 | A | channel — thẻ của kênh có tên kênh / người gửi không; tin @mention có khác tin thường không |
| [TBCH_208] | [TBCH_40] | P3 | A | dm — tin ảnh, tin tệp đính kèm, tin chỉ có emoji có kích hoạt thẻ không và thẻ ghi gì |
| [TBCH_209] | [TBCH_41] | P3 | A | Bấm thẻ dm khi tab Gopany còn mở ở hội thoại khác: mở đâu, có tự đánh dấu đã đọc không |
| [TBCH_210] | [TBCH_42] | P3 | A | Bấm thẻ group và channel gồm nhiều tin: hội thoại mở tại tin nào |
| [TBCH_211] | [TBCH_43] | P3 | A | Bấm thẻ khi không còn tab Gopany nào mở: tab mới có mở đúng hội thoại, có phải đăng nhập lại không |
| [TBCH_212] | [TBCH_44] | P3 | A | Nhóm 10 người có 7 thành viên không có thiết bị: người có thiết bị vẫn nhận sau W, người gửi không gặp lỗi, log 7 dòng `no_device` |
| [TBCH_213] | [TBCH_45] | P3 | A | Log `already_read`: đúng một dòng sau W, `reason` đúng, không chứa nội dung tin |
| [TBCH_214] | [TBCH_46] | P3 | A | Log `window_open`: một dòng cho mỗi tin gộp, ghi ngay lúc tin tới (không đợi hết cửa sổ) |
| [TBCH_215] | [TBCH_47] | P3 | A | Log `muted`: một dòng cho mỗi tin gửi vào hội thoại đã tắt tiếng, ghi ngay lúc tin tới, không mở cửa sổ gom |
| [TBCH_216] | [TBCH_48] | P3 | A | Log `task_conversation`: một dòng cho mỗi bình luận tác vụ, không chứa nội dung bình luận |
| [TBCH_217] | [TBCH_49] | P3 | A | Log `channel_not_addressed`: tin support không @mention, không giao tin sinh một dòng và không sinh job gom |
| [TBCH_218] | [TBCH_50] | P3 | A | Log `no_device`: mỗi người nhận không có thiết bị một dòng sau W, nằm đúng container, không chứa nội dung tin |
| [TBCH_219] | [TBCH_51] | P3 | A | `CHAT_NOTIFY_FAST_WINDOW=120`: dm quay về gom 2 phút (thẻ đến sau 120–122 s, không còn 8–10 s) |
| [TBCH_220] | [TBCH_52] | P3 | A | `CHAT_NOTIFY_FAST_WINDOW=12`: cửa sổ dãn ra 12 s — tin ở giây 9 được gộp thay vì mở cửa sổ mới |
| [TBCH_221] | [TBCH_53] | P3 | A | `CHAT_NOTIFY_DIGEST_WINDOW=30`: support báo sau 30 s, dm vẫn báo sau W |
| [TBCH_222] | [TBCH_54] | P3 | A | `PUSH_TYPE_WORKFLOW=false`: popup dừng cho dm, group, channel, support; chuông vẫn nhận bản ghi |
| [TBCH_223] | [TBCH_55] | P3 | A | Đ-03 — sau `FAST_WINDOW=120`, người đang online ở hội thoại khác vẫn nhận thẻ không (bỏ presence có được đảo không) |
| [TBCH_224] | [TBCH_56] | P3 | A | Đ-03 — sau `FAST_WINDOW=120`, tin thường trong channel vẫn báo mọi thành viên không |
| [TBCH_225] | [TBCH_57] | P3 | A | Hiệu lực đổi env: sau reload worker giá trị mới áp ngay không, khóa cửa sổ đã mở với TTL cũ thì sao |
| [TBCH_226] | [TBCH_58] | P3 | A | §6#8 — nhóm 10 người nhắn liên tục 60 s, B không mở nhóm: số thẻ của nhóm ≤ 1 tại mọi thời điểm |
| [TBCH_227] | [TBCH_59] | P3 | A | §6#8 — `llen('queues:task-notifications')` về 0 trong 10 s sau khi nhóm 10 người ngừng nhắn |
| [TBCH_228] | [TBCH_60] | P3 | A | Retry job gom (`tries = 2`, `backoff = 5`): FCM lỗi thoáng qua thì thông báo không bị mất |
| [TBCH_229] | [TBCH_140] | P3 | B | Thuộc tính `tag` và `data` của thẻ không chứa nội dung tin hay thông tin cá nhân |
| [TBCH_230] | [TBCH_141] | P3 | B | Profile còn Service Worker bản trước CR nhận push chat mới: thẻ có `tag` không, có xếp chồng không |
| [TBCH_231] | [TBCH_142] | P3 | B | Tin có emoji, HTML, xuống dòng, 4000 ký tự: push và thẻ có hỏng không |
| [TBCH_232] | [TBCH_143] | P3 | B | B mất mạng trong lúc có 2 đợt push: khi nối lại, số thẻ và số lần hiển thị |
| [TBCH_233] | [TBCH_144] | P3 | B | B đã đăng xuất trước khi A gửi: có thẻ nào trên profile B, log `no_device` |
| [TBCH_234] | [TBCH_145] | P3 | B | B có hai thiết bị, một thiết bị bị đăng xuất: thiết bị còn lại vẫn nhận, không ghi `no_device` |
| [TBCH_235] | [TBCH_146] | P3 | B | `no_device` chỉ ghi một dòng cho mỗi người nhận, job không chạy lại (không retry) |
| [TBCH_236] | [TBCH_147] | P3 | B | Người nhận không có thiết bị vẫn có bản ghi chuông (bản ghi lưu trước bước đẩy push) |
| [TBCH_237] | [TBCH_148] | P3 | B | Dòng `no_device` (`Log::info`) và dòng `window_open` (`SafeLog::info`): khác nhau ở mức, định dạng, nơi ghi |
| [TBCH_238] | [TBCH_149] | P3 | B | Múi giờ của dòng log ở hai container worker: lệch bao nhiêu so với giờ máy QA |
| [TBCH_239] | [TBCH_150] | P3 | B | Không có dòng log nào (mọi mức, mọi container) chứa nội dung tin nhắn |
| [TBCH_240] | [TBCH_151] | P3 | B | §6#4 — 5 tin trong 10 s: số dòng log theo từng `reason` |
| [TBCH_241] | [TBCH_152] | P3 | B | `PUSH_TYPE_WORKFLOW=false`: push giao việc và push Omnichannel có dừng không |
| [TBCH_242] | [TBCH_153] | P3 | B | `/read` trễ ~10 s (X1): tỉ lệ người đang mở hội thoại vẫn thấy popup ở W = 8, 12, 15 |
| [TBCH_243] | [TBCH_154] | P3 | B | Gỡ hẳn hai biến `CHAT_NOTIFY_*` khỏi `.env`: cửa sổ về mặc định 8 s và 120 s |
| [TBCH_244] | [TBCH_155] | P3 | B | Giá trị cấu hình không hợp lệ (0, âm, chữ): thông báo có hoạt động không, tin nhắn có bị ảnh hưởng không |
| [TBCH_245] | [TBCH_156] | P3 | B | Hồi quy HQ-7 — các queue Workflow khác vẫn được tiêu thụ, `automation` giữ `tries = 1`, `timeout = 85` |
| [TBCH_246] | [TBCH_157] | P3 | B | Worker thông báo dừng rồi chạy lại: tin nhắn vẫn gửi bình thường, thông báo đến muộn hay mất |
| [TBCH_247] | [TBCH_158] | P3 | B | Lỗi FCM kéo dài hết cả hai lượt chạy: thông báo mất, job không chạy vô hạn, hệ thống hồi phục sau khi gỡ lỗi |
| [TBCH_248] | [TBCH_159] | P3 | B | Job chạy lại sau khi push đã gửi: thẻ nảy lại hay chỉ thay thế (gửi lặp) |
| [TBCH_249] | [TBCH_160] | P3 | B | Số thiết bị nhận vượt một lô gửi (lô tràn): `tag`, bỏ presence, đích vẫn đúng ở lô tràn |
| [TBCH_250] | [TBCH_161] | P3 | B | Ticket support: tin công khai không @mention của agent — người mở / theo dõi ticket có bản ghi chuông lúc nào và thẻ OS có không |
| [TBCH_251] | [TBCH_162] | P3 | B | Support — tin @mention cho người đang offline: bản ghi chuông xuất hiện khi mở lại web (trước D) và sau D |
| [TBCH_252] | [TBCH_163] | P3 | B | Service Worker mới: đăng ký, kích hoạt, cấp / chặn / cấp lại quyền Notification vẫn nhận push |
| [TBCH_253] | [TBCH_164] | P3 | B | Bấm thông báo không phải chat (giao việc): mở đúng đích và thuộc tính thẻ như bản trước CR |
| [TBCH_254] | [TBCH_165] | P3 | B | Gửi và nhận tin trong chat nội bộ: tin hiện ngay ở người nhận đang mở hội thoại, không bị giữ tới hết cửa sổ gom |
| [TBCH_255] | [TBCH_166] | P3 | B | FE vẫn gửi `POST /chat/conversations/{id}/read` sau 1–6 s khi B đang mở hội thoại |
| [TBCH_256] | [TBCH_167] | P3 | B | Nhắn tin dưới tải nhóm 10 người: thời gian response gửi tin và lỗi so với không tải |
