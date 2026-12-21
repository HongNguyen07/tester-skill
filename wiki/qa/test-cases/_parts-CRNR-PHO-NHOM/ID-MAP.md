# ID-MAP — CRNR-PHO-NHOM (PHNH): 7 part → file gộp

Gộp ngày 2026-12-18 (run /qa-orchestrator OUTLINE-1712 đợt 3). File gộp: `wiki/qa/test-cases/CRNR-PHO-NHOM.md`. Part giữ nguyên trong thư mục này để đối chiếu.

Thứ tự đánh số: nhóm A P1→P7 rồi nhóm B P1→P7, liên tục `[PHNH_001]`…`[PHNH_229]`.

## 1. Tổng

| Part | Nhóm A (cũ → mới) | Nhóm B (cũ → mới) | Số case |
| --- | --- | --- | ---: |
| P1 | [001]–[023] → [PHNH_001]–[PHNH_023] (23) | [024]–[029] → [PHNH_185]–[PHNH_190] (6) | 29 |
| P2 | [101]–[129] → [PHNH_024]–[PHNH_052] (29) | [130]–[133] → [PHNH_191]–[PHNH_194] (4) | 33 |
| P3 | [201]–[235] → [PHNH_053]–[PHNH_087] (35) | [236]–[242] → [PHNH_195]–[PHNH_201] (7) | 42 |
| P4 | [301]–[322] → [PHNH_088]–[PHNH_109] (22) | [323]–[329] → [PHNH_202]–[PHNH_208] (7) | 29 |
| P5 | [401]–[425] → [PHNH_110]–[PHNH_134] (25) | [426]–[431] → [PHNH_209]–[PHNH_214] (6) | 31 |
| P6 | [501]–[527] → [PHNH_135]–[PHNH_161] (27) | [528]–[534] → [PHNH_215]–[PHNH_221] (7) | 34 |
| P7 | [601]–[623] → [PHNH_162]–[PHNH_184] (23) | [624]–[631] → [PHNH_222]–[PHNH_229] (8) | 31 |
| **Tổng** | **184** | **45** | **229** |

- Dòng case trong 7 part = 229 = số case file gộp (A 184 / B 45). **Bỏ do trùng: 0 · Chuyển nhóm: 0 · Case mới: 0.**
- Mọi mã requirement (CR, NR, UF, EP, QT1–3, BR-01…36, TOAST-01…06, NOTI-01…06, AC-01…26, MIG-01…03) và phủ định `ZPN:49-56` đã có ≥ 1 case nhóm A không Chờ trước khi gộp → không cần thêm case.

## 2. Gần trùng đã đối chiếu — giữ cả, lý do

Đối chiếu theo danh sách của lệnh gộp. Không cặp nào cùng vế + cùng dữ liệu + cùng Expected → không bỏ case nào.

| Cặp (ID cũ) | ID mới | Lý do giữ |
| --- | --- | --- |
| P1 [019] ↔ P5 [408] ↔ P7 [605] | [PHNH_019] [PHNH_117] [PHNH_166] | [019] quyền xóa phó của trưởng nhóm khi user không Admin (QT1-05 · QT3-03); [408] BR-34 thêm lại E → là thành viên thường; [605] AC-23 / BR-25: chỉ có thông báo xóa, không kèm "không còn là phó nhóm". Khác vế. |
| P1 [023] b7 ↔ P7 [608] [609] | [PHNH_023] [PHNH_169] [PHNH_170] | [023] là E2E-5 (chuỗi Gopany → Zalo → Gopany), b7 chỉ kiểm có thông báo thêm lại; [608] thêm 2 người một lần (AC-25 · BR-27); [609] người thực hiện theo tên gợi nhớ / tên Zalo ở từng hội thoại (BR-28). |
| P2 [101] [102] ↔ P7 [613] | [PHNH_024] [PHNH_025] [PHNH_174] | [101] [102] thêm phó tại Zalo Chat (NOTI-01, BR-05); [613] xóa / thêm lại thành viên trên app Zalo (NOTI-03 / 04, BR-26 tên gợi nhớ). Khác thao tác, khác thông báo. |
| P2 [132] (B) ↔ P7 [603] | [PHNH_193] [PHNH_164] | [603] A: 4 phiên chỉ quan sát, đúng một thông báo (GA-08); [132] B: hai phiên cùng bấm Thêm phó — toast phiên chậm (Chờ Q-25). |
| P3 [225] ↔ P7 [620] | [PHNH_077] [PHNH_181] | [225] AC-12: người được duyệt thành thành viên + xem tin gần đây (QT1-10); [620] chỉ vế có / không NOTI-03 khi duyệt (Chờ Q-20). |
| P3 [230] ↔ P7 [614] | [PHNH_082] [PHNH_175] | [230] AC-24: phó thêm người vào nhóm bật duyệt → vào ngay, không vào danh sách chờ; [614] trưởng thêm 2 người một lần, người thực hiện theo từng hội thoại (BR-27 / 28). |
| P4 [304] ↔ P7 [611] | [PHNH_091] [PHNH_172] | [304] AC-09 quyền phó bật / tắt toggle; [611] NOTI-05 ở 3 hội thoại + cài đặt đổi trên app Zalo (BR-29). |
| P5 AC-13 [401] [402] ↔ P7 [601] | [PHNH_110] [PHNH_111] [PHNH_162] | [401] [402] popup Cài đặt đang mở chuyển enable / disable (AC-13); [601] thông báo bổ nhiệm / gỡ ở hội thoại TK-C, TK-D (BR-24). |
| P5 BR-07 [409] [410] (+[427] B) ↔ P7 [630] (B) | [PHNH_118] [PHNH_119] [PHNH_210] [PHNH_228] | [409] [410] vai trò sau khi nối lại (BR-07 có chữ); [427] B yêu cầu gửi muộn khi ngắt lúc popover mở; [630] B thay đổi thành viên / hình thức tham gia lúc ngắt — BR-07 không quy định (Q-36). Khác đối tượng. |
| P2 [121] [122] ↔ P5 [411]–[413] | [PHNH_044] [PHNH_045] [PHNH_120] [PHNH_121] [PHNH_122] | [121] [122] TK-B mất quyền trưởng → Thêm / Gỡ phó (TOAST-06 · UF-01 / 02); [411]–[413] TK-C mất quyền phó → xóa thành viên / đổi tên / duyệt (GA-09). Khác vai trò, khác thao tác. |
| P6 [522]–[525] ↔ P2 [106] | [PHNH_156] [PHNH_157] [PHNH_158] [PHNH_159] [PHNH_029] | [106] trưởng cộng đồng thêm / gỡ phó (luồng UF-01 / 02); [522]–[525] quyền của phó cộng đồng (AC-26, BR-03 · QT1). |
| P6 [512] ↔ P3 AC-11 [207] [210] [212] ↔ P4 [306] | [PHNH_146] [PHNH_059] [PHNH_062] [PHNH_064] [PHNH_093] | [512] popup Thông tin nhóm mở từ popup Nhóm chung (điểm vào CR-04 riêng); [207] [210] [212] icon đổi tên ở popup Thông tin nhóm / đầu hội thoại theo quyền (AC-11); [306] popup Cài đặt nhóm mở từ "Quản lý nhóm". Khác điểm vào / khác điều khiển. |

## 3. Q tạm → Q chính thức

Q lớn nhất của Z07 trước gộp = Q-21 (TP §8). Q-33 / Q-34 / Q-44 nhắc ở intake §4A và TP là Q của G033 / NR-DA-XEM-TIN-GUI, không phải của file này. 16 Q tạm không trùng nghĩa nhau và không là hệ quả trực tiếp của Q-01 → mỗi Q một số, không gộp.

| Q tạm | Q chính thức | Case liên quan (ID mới) |
| --- | --- | --- |
| Q-P1-01 | Q-22 | [PHNH_021], [PHNH_022], [PHNH_048], [PHNH_049], [PHNH_050], [PHNH_056], [PHNH_057], [PHNH_058], [PHNH_064], [PHNH_065], [PHNH_081], [PHNH_086], [PHNH_087], [PHNH_147], [PHNH_148], [PHNH_154], [PHNH_159]; thêm: [PHNH_048], [PHNH_049], [PHNH_050] (phản hồi) |
| Q-P1-02 | Q-23 | [PHNH_190] B |
| Q-P2-01 | Q-24 | [PHNH_192] (Chờ) B |
| Q-P2-02 | Q-25 | [PHNH_193] (Chờ) B |
| Q-P3-01 | Q-26 | [PHNH_074], [PHNH_075] |
| Q-P3-02 | Q-27 | [PHNH_200] B |
| Q-P4-01 | Q-28 | [PHNH_205] B |
| Q-P4-02 | Q-29 | [PHNH_204] B |
| Q-P4-03 | Q-30 | [PHNH_206] B |
| Q-P5-01 | Q-31 | [PHNH_115], [PHNH_214] (Chờ) B |
| Q-P5-02 | Q-32 | [PHNH_118] |
| Q-P6-01 | Q-33 | [PHNH_215] B, [PHNH_219] B |
| Q-P6-02 | Q-34 | [PHNH_220] B |
| Q-P7-01 | Q-35 | [PHNH_227] B |
| Q-P7-02 | Q-36 | [PHNH_228] B |
| Q-P7-03 | Q-37 | [PHNH_229] B |

Kiểm tra trùng nghĩa (theo lệnh gộp): Q-P7-02 → Q-36 (thành viên / hình thức tham gia lúc ngắt) khác Q-P5-01 → Q-31 (phó bị xóa khi popup mở) và BR-07 (chỉ vai trò); Q-P6-01 → Q-33 là mâu thuẫn tài liệu BR-06 ↔ `NRTT:484`, không phải ngưỡng thời gian Q-01; Q-P2-02 → Q-25 (toast phiên chậm khi hai phiên cùng thêm phó) khác Q-P6-02 → Q-34 (chọn TOAST-06 của ZPN hay NRTT); Q-P1-01 → Q-22 dùng chung cho phản hồi từ chối của mọi case ép (P1 / P2 / P3 / P6).

## 4. Hard gate SEC / E2E → ID mới

| Mã | ID cũ | ID mới | Ghi chú |
| --- | --- | --- | --- |
| SEC-1 | [201] [204] [202] [205] | [PHNH_053] [PHNH_056] [PHNH_054] [PHNH_057] |  |
| SEC-2 | [201] [206] | [PHNH_053] [PHNH_058] |  |
| SEC-3 | [125] [126] | [PHNH_048] [PHNH_049] |  |
| SEC-4 | [010] [013] [021] [022] | [PHNH_010] [PHNH_013] [PHNH_021] [PHNH_022] |  |
| SEC-5 | [014] [022] [211] [213] [308] [309] | [PHNH_014] [PHNH_022] [PHNH_063] [PHNH_065] [PHNH_095] [PHNH_096] |  |
| SEC-6 | [127] [210] [212] [233] [234] [235] | [PHNH_050] [PHNH_062] [PHNH_064] [PHNH_085] [PHNH_086] [PHNH_087] |  |
| SEC-7 | [314] [411] [412] [413] | [PHNH_101] [PHNH_120] [PHNH_121] [PHNH_122] |  |
| SEC-8 | [430] | [PHNH_213] | nhóm B |
| SEC-9 | [513] [514] | [PHNH_147] [PHNH_148] |  |
| SEC-10 | [517] [518] [520] | [PHNH_151] [PHNH_152] [PHNH_154] |  |
| SEC-11 | [524] [525] | [PHNH_158] [PHNH_159] | phủ một phần |
| SEC-12 | [311] [312] [313] | [PHNH_098] [PHNH_099] [PHNH_100] | [313] Chờ Q-08 |
| SEC-13 | [515] [516] [529] | [PHNH_149] [PHNH_150] [PHNH_216] | [529] nhóm B |
| SEC-14 | [624] | [PHNH_222] | nhóm B |
| SEC-15 | [118] | [PHNH_041] |  |
| Ngoài bảng TP §5.3 | [205] [229] | [PHNH_057] [PHNH_081] | đề nghị planner bổ sung vào SEC |
| E2E-1 | [101] [102] [103] | [PHNH_024] [PHNH_025] [PHNH_026] |  |
| E2E-2 | [107] [108] | [PHNH_030] [PHNH_031] |  |
| E2E-3 | [114] [115] | [PHNH_037] [PHNH_038] |  |
| E2E-4 | [401] [402] [403] [404] | [PHNH_110] [PHNH_111] [PHNH_112] [PHNH_113] |  |
| E2E-5 | [023] | [PHNH_023] |  |
| E2E-6 | [405] [406] [407] | [PHNH_114] [PHNH_115] [PHNH_116] |  |
| E2E-7 | [409] [410] | [PHNH_118] [PHNH_119] |  |
| E2E-8 | [225] [226] [230] [606] [608] [609] [614] | [PHNH_077] [PHNH_078] [PHNH_082] [PHNH_167] [PHNH_169] [PHNH_170] [PHNH_175] |  |
| E2E-9 | [610] [611] | [PHNH_171] [PHNH_172] |  |
| E2E-10 | [416] [417] [420] | [PHNH_125] [PHNH_126] [PHNH_129] |  |

## 5. Bảng ID đầy đủ

| Part | Nhóm | ID cũ | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| P1 | A | [PHNH_001] | [PHNH_001] | Sidebar Thành viên N1 (TK-B) hiển thị đúng nhãn Trưởng nhóm / Phó nhóm / Thành viên dưới tên từng dòng, thứ tự không đổi so với trước CR |
| P1 | A | [PHNH_002] | [PHNH_002] | Popup Danh sách thành viên N1 (TK-B) thêm nhãn Phó nhóm ở dòng phó, dòng trưởng / thường giữ hiển thị hiện tại, không có icon ⋮ |
| P1 | A | [PHNH_003] | [PHNH_003] | Popup Danh sách thành viên mở từ hội thoại của TK phó (TK-C): dòng "Bạn" và dòng phó khác đều có nhãn Phó nhóm |
| P1 | A | [PHNH_004] | [PHNH_004] | Cùng nhóm N1 mở từ ba TK liên kết: mỗi dòng có đúng một nhãn vai trò và nhãn của từng người giống nhau ở cả ba hội thoại |
| P1 | A | [PHNH_005] | [PHNH_005] | Nhãn ở Sidebar Thành viên và popup Danh sách thành viên đổi theo vai trò hiện tại khi H được thêm / gỡ phó, thứ tự hai danh sách không đổi |
| P1 | A | [PHNH_006] | [PHNH_006] | Popup Danh sách thành viên không có thao tác Thêm phó nhóm / Gỡ vai trò phó nhóm / Xóa khỏi nhóm kể cả với Admin qua TK trưởng nhóm |
| P1 | A | [PHNH_007] | [PHNH_007] | TK trưởng + user có quyền Quản lý nhóm: icon Xóa đã thành icon ⋮ ở 5 dòng, popover dòng phó có Gỡ vai trò + Xóa, dòng thường có Thêm phó + Xóa, dòng trưởng không có icon |
| P1 | A | [PHNH_008] | [PHNH_008] | Admin qua TK trưởng: popover như user Quản lý nhóm và không có mục Chuyển quyền trưởng nhóm |
| P1 | A | [PHNH_009] | [PHNH_009] | TK trưởng nhưng user không Admin, không quyền Quản lý nhóm: popover mọi dòng chỉ có Xóa khỏi nhóm, không có Thêm phó / Gỡ vai trò phó |
| P1 | A | [PHNH_010] | [PHNH_010] | TK phó + user có quyền Quản lý nhóm: không có icon ở dòng trưởng, dòng phó khác và dòng của chính TK; dòng thường chỉ có Xóa khỏi nhóm |
| P1 | A | [PHNH_011] | [PHNH_011] | TK phó với user không Admin, không quyền Quản lý nhóm vẫn có icon ⋮ + Xóa khỏi nhóm ở dòng thành viên thường |
| P1 | A | [PHNH_012] | [PHNH_012] | Admin thao tác qua TK phó chỉ có quyền của phó: không có Thêm phó / Gỡ vai trò phó, không icon ở dòng trưởng và phó khác |
| P1 | A | [PHNH_013] | [PHNH_013] | TK thành viên thường + user có quyền Quản lý nhóm: không dòng nào có icon ⋮ |
| P1 | A | [PHNH_014] | [PHNH_014] | Admin thao tác qua TK thành viên thường không có quyền quản trị: không dòng nào có icon ⋮ |
| P1 | A | [PHNH_015] | [PHNH_015] | Danh sách dài đang lọc theo từ khóa: TK phó thấy icon ⋮ + chỉ Xóa khỏi nhóm ở cả 22 dòng thường; bỏ từ khóa thì dòng trưởng và dòng của chính TK vẫn không có icon |
| P1 | A | [PHNH_016] | [PHNH_016] | Trưởng nhóm xóa thành viên thường qua mục Xóa khỏi nhóm của popover: popover đóng, popup xác nhận hiện tại mở, xác nhận thì thành viên rời danh sách và đoạn chat có NOTI-04 |
| P1 | A | [PHNH_017] | [PHNH_017] | Phó nhóm xóa thành viên thường G: G bị xóa theo logic hiện tại, không còn trong danh sách, đoạn chat có NOTI-04 người thực hiện "bạn" |
| P1 | A | [PHNH_018] | [PHNH_018] | Phó nhóm với user không Admin, không quyền Quản lý nhóm vẫn xóa được thành viên thường |
| P1 | A | [PHNH_019] | [PHNH_019] | Trưởng nhóm (user không Admin, không quyền Quản lý nhóm) xóa được phó nhóm E |
| P1 | A | [PHNH_020] | [PHNH_020] | Đóng popover bằng Esc hoặc click ra ngoài: không mở popup xác nhận, thành viên không bị xóa |
| P1 | A | [PHNH_021] | [PHNH_021] | Phó nhóm ép gửi yêu cầu xóa phó khác (E) và trưởng nhóm (B) bị từ chối, nhóm giữ nguyên |
| P1 | A | [PHNH_022] | [PHNH_022] | Admin qua TK thành viên thường ép gửi yêu cầu xóa thành viên H bị từ chối |
| P1 | A | [PHNH_023] | [PHNH_023] | Chuỗi Gopany ↔ Zalo: phó nhóm xóa G tại Zalo Chat thì G rời nhóm trên ứng dụng Zalo và các hội thoại khác nhận NOTI-04; trưởng thêm lại G trên app thì Zalo Chat nhận |
| P2 | A | [PHNH_101] | [PHNH_024] | Trưởng nhóm thêm D (có tên gợi nhớ) làm phó: popover đóng, toast và thông báo dùng tên gợi nhớ, dòng D có nhãn Phó nhóm, App-D thấy D là phó |
| P2 | A | [PHNH_102] | [PHNH_025] | Thêm phó tại Zalo Chat có hiệu lực ở mọi nơi: App-D, App-G, hội thoại N2 của TK-C và TK-D nhận thông báo bổ nhiệm theo tên của từng hội thoại, dòng D ở hội thoại TK-C mất icon ⋮ |
| P2 | A | [PHNH_103] | [PHNH_026] | Sau khi D (TK liên kết) được thêm làm phó, mọi user thao tác qua TK-D có quyền phó tại hội thoại N2 của TK-D; gỡ xong thì mất quyền |
| P2 | A | [PHNH_104] | [PHNH_027] | Thêm phó cho thành viên giữa danh sách dài: Sidebar Thành viên giữ nguyên vị trí cuộn, dòng không đổi chỗ |
| P2 | A | [PHNH_105] | [PHNH_028] | Admin qua TK trưởng nhóm thêm rồi gỡ phó nhóm H thành công |
| P2 | A | [PHNH_106] | [PHNH_029] | Trưởng cộng đồng thêm rồi gỡ phó cho thành viên D: luồng, toast, thông báo như nhóm và nhãn vẫn là "Phó nhóm" |
| P2 | A | [PHNH_107] | [PHNH_030] | Trưởng nhóm gỡ vai trò phó của C (không có tên gợi nhớ): toast và thông báo dùng tên Zalo, C về thành viên thường và vẫn ở trong nhóm trên App-C |
| P2 | A | [PHNH_108] | [PHNH_031] | Gỡ phó của TK liên kết C khi popup Cài đặt nhóm đang mở ở hội thoại TK-C: popup chuyển chỉ xem, TK-C mất quyền ngay, App-G thấy C là thành viên thường |
| P2 | A | [PHNH_109] | [PHNH_032] | Popover của dòng đổi theo vai trò mới sau thao tác: D vừa thành phó chỉ còn Gỡ vai trò, gỡ xong D vẫn trong nhóm và popover trở lại Thêm phó nhóm |
| P2 | A | [PHNH_110] | [PHNH_033] | Click liên tiếp 3 lần Thêm phó nhóm tại dòng E: chỉ một yêu cầu, một toast, một thông báo |
| P2 | A | [PHNH_111] | [PHNH_034] | Click liên tiếp 3 lần Gỡ vai trò phó nhóm tại dòng C: chỉ một yêu cầu, một toast, một thông báo |
| P2 | A | [PHNH_112] | [PHNH_035] | Thêm lần lượt 4 thành viên làm phó (nhóm có 5 phó): hệ thống không chặn theo số lượng, mỗi lần đều thành công |
| P2 | A | [PHNH_113] | [PHNH_036] | Zalo từ chối thêm phó do vượt giới hạn: TOAST-03, vai trò giữ nguyên và log ghi nguyên văn mã lỗi Zalo |
| P2 | A | [PHNH_114] | [PHNH_037] | Zalo trả lỗi khi thêm phó: TOAST-03, D vẫn thường ở cả Zalo Chat và App-D, không có thông báo; thử lại khi Zalo bình thường thì thành công |
| P2 | A | [PHNH_115] | [PHNH_038] | Zalo trả lỗi khi gỡ phó: TOAST-04, C vẫn là phó ở cả Zalo Chat và App-C, không có thông báo |
| P2 | A | [PHNH_116] | [PHNH_039] | Thành viên đã rời nhóm trên Zalo trong lúc popover đang mở rồi mới bấm Thêm phó nhóm: TOAST-05, danh sách cập nhật, không bổ nhiệm |
| P2 | A | [PHNH_117] | [PHNH_040] | Phó nhóm đã bị trưởng nhóm xóa trên Zalo trong lúc popover đang mở rồi mới bấm Gỡ vai trò: TOAST-05, danh sách cập nhật, không có thông báo không còn là phó |
| P2 | A | [PHNH_118] | [PHNH_041] | Phiên khác vừa xóa G khỏi nhóm, phiên đang mở popover cũ bấm Thêm phó nhóm cho G: bị chặn bằng TOAST-05, không bổ nhiệm, không có thông báo |
| P2 | A | [PHNH_119] | [PHNH_042] | TK trưởng nhóm vừa ngắt kết nối thì bấm Thêm phó nhóm: không gửi yêu cầu, hiện popup Cảnh báo ngắt kết nối, D vẫn thường |
| P2 | A | [PHNH_120] | [PHNH_043] | TK trưởng nhóm vừa ngắt kết nối thì bấm Gỡ vai trò phó nhóm: không gửi yêu cầu, hiện popup Cảnh báo ngắt kết nối, C vẫn là phó |
| P2 | A | [PHNH_121] | [PHNH_044] | TK-B vừa bị chuyển mất quyền trưởng nhóm trên Zalo, Zalo Chat chưa cập nhật, bấm Thêm phó nhóm: TOAST-06, vai trò cập nhật theo Zalo, D giữ nguyên |
| P2 | A | [PHNH_122] | [PHNH_045] | TK-B vừa bị chuyển mất quyền trưởng nhóm trên Zalo, Zalo Chat chưa cập nhật, bấm Gỡ vai trò phó nhóm: TOAST-06, vai trò cập nhật theo Zalo, C vẫn là phó |
| P2 | A | [PHNH_123] | [PHNH_046] | Đóng popover dòng thường bằng Esc hoặc click ra ngoài khi đang lọc và đã cuộn: không thêm phó, giữ từ khóa và vị trí cuộn |
| P2 | A | [PHNH_124] | [PHNH_047] | Đóng popover dòng phó bằng Esc hoặc click ra ngoài khi đang lọc: không gỡ vai trò, giữ từ khóa |
| P2 | A | [PHNH_125] | [PHNH_048] | Phó nhóm ép gửi yêu cầu thêm phó cho D và tự gỡ vai trò của chính mình: bị từ chối, vai trò giữ nguyên ở cả hai hệ |
| P2 | A | [PHNH_126] | [PHNH_049] | Admin qua TK thành viên thường ép gửi yêu cầu thêm phó cho E và gỡ phó của C: bị từ chối, vai trò giữ nguyên |
| P2 | A | [PHNH_127] | [PHNH_050] | User không Admin, không quyền Quản lý nhóm qua TK trưởng nhóm ép gửi yêu cầu thêm phó cho D và gỡ phó của C: bị từ chối dù TK là trưởng nhóm |
| P2 | A | [PHNH_128] | [PHNH_051] | Trưởng nhóm ép gửi yêu cầu sai đối tượng (thêm phó cho người đã là phó, gỡ phó của thành viên thường, thêm phó cho người ngoài nhóm): không có thay đổi |
| P2 | A | [PHNH_129] | [PHNH_052] | TK phó nhóm không có thao tác nào để tự bỏ vai trò phó nhóm tại Sidebar Thành viên, Sidebar Thông tin hội thoại, popup Danh sách thành viên |
| P3 | A | [PHNH_201] | [PHNH_053] | TK phó + user có quyền Quản lý nhóm: Sidebar Thông tin hội thoại và popup Thông tin nhóm không có Chuyển quyền trưởng nhóm, Giải tán nhóm |
| P3 | A | [PHNH_202] | [PHNH_054] | Admin qua TK thành viên thường: Sidebar Thông tin hội thoại không có Chuyển quyền trưởng nhóm, Giải tán nhóm |
| P3 | A | [PHNH_203] | [PHNH_055] | TK trưởng với user không Admin, không quyền Quản lý nhóm vẫn có Chuyển quyền trưởng nhóm và Giải tán nhóm (điều kiện Gopany "Không xét") |
| P3 | A | [PHNH_204] | [PHNH_056] | Phó nhóm ép gửi yêu cầu giải tán nhóm bị từ chối, nhóm còn nguyên |
| P3 | A | [PHNH_205] | [PHNH_057] | Admin qua TK thành viên thường ép gửi yêu cầu giải tán nhóm bị từ chối |
| P3 | A | [PHNH_206] | [PHNH_058] | Phó nhóm ép gửi yêu cầu chuyển quyền trưởng nhóm cho chính mình bị từ chối, vai trò giữ nguyên |
| P3 | A | [PHNH_207] | [PHNH_059] | TK phó + user có quyền Quản lý nhóm thấy icon đổi tên nhóm ở popup Thông tin nhóm và khi hover đầu hội thoại |
| P3 | A | [PHNH_208] | [PHNH_060] | Phó nhóm đổi tên nhóm tại Sidebar Thông tin hội thoại thành công, tên mới lên Zalo |
| P3 | A | [PHNH_209] | [PHNH_061] | Admin qua TK phó đổi avatar nhóm bằng click avatar ở Sidebar Thông tin hội thoại |
| P3 | A | [PHNH_210] | [PHNH_062] | TK phó + user không Admin, không quyền Quản lý nhóm: không có icon đổi tên ở popup Thông tin nhóm, đầu hội thoại, Sidebar; không đổi được avatar |
| P3 | A | [PHNH_211] | [PHNH_063] | Admin qua TK thành viên thường không có icon đổi tên ở ba vị trí và không đổi được avatar |
| P3 | A | [PHNH_212] | [PHNH_064] | User không quyền Quản lý nhóm qua TK phó ép gửi yêu cầu đổi tên nhóm bị từ chối |
| P3 | A | [PHNH_213] | [PHNH_065] | Admin qua TK thành viên thường ép gửi yêu cầu đổi tên nhóm bị từ chối |
| P3 | A | [PHNH_214] | [PHNH_066] | Quyền gửi tin nhắn = "Chỉ trưởng và phó nhóm": TK phó soạn và gửi được tin |
| P3 | A | [PHNH_215] | [PHNH_067] | Quyền gửi tin nhắn = "Chỉ trưởng và phó nhóm": TK thành viên thường bị chặn khu vực soạn tin |
| P3 | A | [PHNH_216] | [PHNH_068] | TK phó (user không quyền Quản lý nhóm) gửi được danh thiếp và nhãn dán khi quyền gửi tin ở "Chỉ trưởng và phó nhóm" |
| P3 | A | [PHNH_217] | [PHNH_069] | TK thành viên thường không dùng được icon Danh thiếp, Nhãn dán khi quyền gửi tin ở "Chỉ trưởng và phó nhóm" |
| P3 | A | [PHNH_218] | [PHNH_070] | Quyền ghim tin nhắn = "Chỉ trưởng và phó nhóm": TK phó ghim được tin |
| P3 | A | [PHNH_219] | [PHNH_071] | Quyền ghim tin nhắn = "Chỉ trưởng và phó nhóm": TK thành viên thường không ghim được |
| P3 | A | [PHNH_220] | [PHNH_072] | Quyền tạo bình chọn = "Chỉ trưởng và phó nhóm": TK phó tạo được bình chọn |
| P3 | A | [PHNH_221] | [PHNH_073] | Quyền tạo bình chọn = "Chỉ trưởng và phó nhóm": TK thành viên thường không tạo được bình chọn |
| P3 | A | [PHNH_222] | [PHNH_074] | Quyền tạo ghi chú, nhắc hẹn = "Chỉ trưởng và phó nhóm": TK phó tạo được nhắc hẹn loại Mọi người |
| P3 | A | [PHNH_223] | [PHNH_075] | Quyền tạo ghi chú, nhắc hẹn = "Chỉ trưởng và phó nhóm": TK thành viên thường không tạo được nhắc hẹn loại Mọi người |
| P3 | A | [PHNH_224] | [PHNH_076] | Mọi quyền ở mức "Tất cả mọi người": TK thành viên thường vẫn gửi tin, ghim, tạo bình chọn, tạo nhắc hẹn như hiện tại |
| P3 | A | [PHNH_225] | [PHNH_077] | TK phó duyệt người xin vào khi toggle xem tin gần đây bật: người đó thành thành viên, xem được tin gửi trước khi được duyệt |
| P3 | A | [PHNH_226] | [PHNH_078] | TK phó duyệt người xin vào khi toggle xem tin gần đây tắt: người đó chỉ xem được tin từ thời điểm tham gia |
| P3 | A | [PHNH_227] | [PHNH_079] | Người vào qua link vẫn phải chờ duyệt; TK phó với user không quyền Quản lý nhóm từ chối được |
| P3 | A | [PHNH_228] | [PHNH_080] | TK thành viên thường thấy nút Duyệt / Từ chối bị disable, người chờ không đổi trạng thái |
| P3 | A | [PHNH_229] | [PHNH_081] | Admin qua TK thành viên thường ép gửi yêu cầu duyệt người xin vào bị từ chối |
| P3 | A | [PHNH_230] | [PHNH_082] | TK phó thêm người vào nhóm đang bật duyệt: người đó vào ngay, không nằm trong danh sách chờ, đoạn chat có thông báo "được bạn thêm vào nhóm" |
| P3 | A | [PHNH_231] | [PHNH_083] | TK trưởng thêm người vào nhóm đang bật duyệt: người đó vào ngay, không qua danh sách chờ |
| P3 | A | [PHNH_232] | [PHNH_084] | TK thành viên thường + user có quyền Quản lý nhóm vẫn có Thêm thành viên, Link nhóm và thêm được thành viên |
| P3 | A | [PHNH_233] | [PHNH_085] | Phủ định: điều kiện quyền của Thêm thành viên, Link nhóm không đổi — TK trưởng không bù được quyền Gopany, Admin qua TK thường vẫn có |
| P3 | A | [PHNH_234] | [PHNH_086] | User không quyền Quản lý nhóm qua TK phó ép gửi yêu cầu thêm thành viên bị từ chối |
| P3 | A | [PHNH_235] | [PHNH_087] | User không quyền Quản lý nhóm qua TK phó ép gửi yêu cầu lấy Link nhóm bị từ chối, không nhận được link |
| P4 | A | [PHNH_301] | [PHNH_088] | Popup Cài đặt nhóm của TK trưởng dùng nhãn mới: toggle "Làm nổi tin nhắn trưởng và phó nhóm", mức "Chỉ trưởng và phó nhóm", không còn chữ "Chỉ trưởng nhóm" |
| P4 | A | [PHNH_302] | [PHNH_089] | Phó nhóm chỉnh được popup Cài đặt nhóm: bật / tắt toggle, đổi mức quyền, quyền sửa thông tin nhóm hiển thị khóa |
| P4 | A | [PHNH_303] | [PHNH_090] | Phó nhóm đổi cả 4 quyền sang "Chỉ trưởng và phó nhóm"; mỗi quyền chỉ có 2 mức và giá trị giữ sau khi tải lại trang |
| P4 | A | [PHNH_304] | [PHNH_091] | Phó nhóm bật / tắt được toggle "Duyệt thành viên" tại nhóm không có người chờ duyệt |
| P4 | A | [PHNH_305] | [PHNH_092] | User không Admin, không quyền Quản lý nhóm vẫn chỉnh được Cài đặt nhóm qua TK phó và qua TK trưởng |
| P4 | A | [PHNH_306] | [PHNH_093] | Mở popup Cài đặt nhóm từ "Quản lý nhóm" của popup Thông tin nhóm: TK phó thấy điều khiển enable, TK thường thấy disable kèm note |
| P4 | A | [PHNH_307] | [PHNH_094] | TK thành viên thường chỉ xem: popup hiển thị đúng giá trị phó nhóm vừa đổi nhưng không chỉnh được |
| P4 | A | [PHNH_308] | [PHNH_095] | Admin thao tác qua TK thành viên thường không chỉnh được Cài đặt nhóm (disable + note), trong khi cùng Admin qua TK phó của cùng nhóm thì enable |
| P4 | A | [PHNH_309] | [PHNH_096] | Ép gửi yêu cầu đổi mức quyền vào hội thoại của TK thành viên thường (Admin) bị từ chối, cài đặt giữ nguyên ở Gopany và trên ứng dụng Zalo |
| P4 | A | [PHNH_310] | [PHNH_097] | Bật lại toggle đã khóa ngay trên giao diện của TK thường rồi gạt: toggle không đổi, thông báo hiển thị cho user chờ BA chốt |
| P4 | A | [PHNH_311] | [PHNH_098] | Trưởng nhóm và phó nhóm đều không đổi được "Quyền sửa thông tin nhóm" sang "Tất cả mọi người" trên popup |
| P4 | A | [PHNH_312] | [PHNH_099] | Ép gửi yêu cầu đổi "Quyền sửa thông tin nhóm" sang "Tất cả mọi người" từ hội thoại TK phó và TK trưởng bị từ chối |
| P4 | A | [PHNH_313] | [PHNH_100] | Bật lại lựa chọn "Tất cả mọi người" đã khóa của "Quyền sửa thông tin nhóm" ngay trên giao diện TK phó: mức không đổi, thông báo chờ BA chốt |
| P4 | A | [PHNH_314] | [PHNH_101] | TK phó vừa bị gỡ vai trò trên Zalo (Zalo Chat chưa cập nhật) tắt toggle làm nổi: toast TOAST-06, toggle về bật, điều khiển disable, mất nhãn Phó nhóm |
| P4 | A | [PHNH_315] | [PHNH_102] | Toggle làm nổi bật, vai trò không đổi: tin trưởng và tin phó nổi bật cùng kiểu, tin thành viên thường như tin thường |
| P4 | A | [PHNH_316] | [PHNH_103] | Trưởng nhóm gỡ phó của C: mọi tin C đã gửi (kể cả trước khi bị gỡ) thành tin thường; thêm lại phó thì nổi bật trở lại |
| P4 | A | [PHNH_317] | [PHNH_104] | Trưởng nhóm thêm D làm phó: tin D gửi trước đó và tin D gửi sau đều nổi bật; gỡ lại thì cả hai về tin thường |
| P4 | A | [PHNH_318] | [PHNH_105] | Phó nhóm tắt toggle làm nổi: tin trưởng, phó, thường đều hiển thị như tin thường; bật lại thì tin trưởng, phó nổi bật lại |
| P4 | A | [PHNH_319] | [PHNH_106] | Tin phía mình: hội thoại của TK phó thấy tin của chính mình nổi bật; hội thoại của TK thường thấy tin của chính mình như tin thường |
| P4 | A | [PHNH_320] | [PHNH_107] | Dấu chìa khóa ở avatar tin phó nhóm khi toggle làm nổi bật — chờ BA chốt có chìa khóa xám hay chỉ viền |
| P4 | A | [PHNH_321] | [PHNH_108] | Dấu chìa khóa đổi theo vai trò hiện tại và theo toggle (thêm phó, gỡ phó, tắt toggle) — chờ BA chốt |
| P4 | A | [PHNH_322] | [PHNH_109] | Nhóm có trước deploy giữ nguyên trạng thái bật / tắt và mức quyền; mức "Chỉ trưởng nhóm" hiển thị thành "Chỉ trưởng và phó nhóm" |
| P5 | A | [PHNH_401] | [PHNH_110] | Trưởng nhóm thêm TK-D làm phó trên app Zalo khi user đang mở popup Cài đặt nhóm của TK-D: popup không đóng, điều khiển chuyển enable, nhãn Phó nhóm, thông báo bổ nhiệm |
| P5 | A | [PHNH_402] | [PHNH_111] | Trưởng nhóm gỡ phó của TK-D trên app Zalo khi popup Cài đặt nhóm đang mở: popup không đóng, điều khiển chuyển disable, mất nhãn Phó nhóm, thông báo gỡ |
| P5 | A | [PHNH_403] | [PHNH_112] | Vai trò TK-D đổi trên app Zalo kéo theo icon ⋮, icon đổi tên ở đầu hội thoại và popup Thông tin nhóm đổi theo Bảng điều kiện thao tác, không tải lại trang |
| P5 | A | [PHNH_404] | [PHNH_113] | Danh sách phó nhóm ở cả ba hội thoại của TK-B, TK-C, TK-D luôn giống danh sách trên Zalo sau hai thay đổi liên tiếp trên app |
| P5 | A | [PHNH_405] | [PHNH_114] | Trên app Zalo trưởng nhóm chuyển quyền cho phó TK-C: hội thoại TK-B mất quyền quản trị (popup Cài đặt nhóm đang mở chuyển chỉ xem, không đóng), hội thoại TK-C có quyền trưởng nhóm |
| P5 | A | [PHNH_406] | [PHNH_115] | Phó nhóm TK-C rời nhóm trên app Zalo: hội thoại TK-B, TK-D cập nhật danh sách thành viên và danh sách phó nhóm không tải lại, khớp Zalo |
| P5 | A | [PHNH_407] | [PHNH_116] | Phó nhóm E bị trưởng nhóm xóa khỏi nhóm trên app Zalo: Zalo Chat cập nhật không tải lại; thêm lại thì E là thành viên thường |
| P5 | A | [PHNH_408] | [PHNH_117] | Trưởng nhóm xóa phó nhóm E tại Sidebar Thành viên: thêm lại thì E là thành viên thường, popover dòng E có "Thêm phó nhóm" |
| P5 | A | [PHNH_409] | [PHNH_118] | TK-D (thành viên thường) kết nối lại sau khi trưởng nhóm thêm C và gỡ E trên app: nhãn cập nhật theo Zalo, không có thông báo bổ nhiệm / gỡ cho các thay đổi này |
| P5 | A | [PHNH_410] | [PHNH_119] | TK-D được thêm làm phó trên app trong lúc ngắt kết nối: kết nối lại thì có ngay quyền phó (⋮ ở dòng thành viên thường, Cài đặt nhóm enable), không có thông báo bổ nhiệm |
| P5 | A | [PHNH_411] | [PHNH_120] | TK-C vừa bị gỡ phó trên Zalo nhưng Zalo Chat chưa cập nhật, user xác nhận xóa thành viên G: toast mất quyền, G vẫn trong nhóm, vai trò cập nhật theo Zalo |
| P5 | A | [PHNH_412] | [PHNH_121] | TK-C vừa bị gỡ phó trên Zalo nhưng Zalo Chat chưa cập nhật, user lưu tên nhóm mới: toast mất quyền, tên nhóm giữ nguyên ở hai bên, icon đổi tên ẩn |
| P5 | A | [PHNH_413] | [PHNH_122] | TK-C vừa bị gỡ phó trên Zalo nhưng Zalo Chat chưa cập nhật, user bấm Duyệt người xin vào: toast mất quyền, người xin vào vẫn chờ duyệt, điều khiển chuyển disable |
| P5 | A | [PHNH_414] | [PHNH_123] | Trưởng nhóm chuyển quyền cho phó C tại Sidebar Thông tin hội thoại: C thành trưởng nhóm (mất nhãn Phó nhóm), TK-B thành thành viên, popup Cài đặt nhóm của TK-B chỉ xem |
| P5 | A | [PHNH_415] | [PHNH_124] | Sau khi chuyển quyền, TK-B mất toàn bộ quyền quản trị (không ⋮, không icon đổi tên, không chuyển quyền / giải tán) còn TK-C có đủ quyền trưởng nhóm |
| P5 | A | [PHNH_416] | [PHNH_125] | Trưởng nhóm rời nhóm chọn phó C: danh sách có C, E kèm nhãn Phó nhóm ở đầu, C thành trưởng nhóm (mất vai phó), app Zalo khớp |
| P5 | A | [PHNH_417] | [PHNH_126] | Trưởng nhóm (user không Admin, không quyền Quản lý nhóm) rời nhóm chọn thành viên thường D: D thành trưởng nhóm, C và E vẫn là phó nhóm |
| P5 | A | [PHNH_418] | [PHNH_127] | Gõ từ khóa trong ô tìm kiếm của danh sách chọn trưởng mới: phó nhóm khớp vẫn đứng trước thành viên thường; đóng danh sách không xác nhận thì không rời nhóm |
| P5 | A | [PHNH_419] | [PHNH_128] | Nhãn Phó nhóm và vị trí đầu danh sách chọn trưởng mới theo vai trò hiện tại: sau khi gỡ phó E và thêm phó D, danh sách đưa C, D lên đầu kèm nhãn |
| P5 | A | [PHNH_420] | [PHNH_129] | Phó nhóm (user không Admin, không quyền Quản lý nhóm) rời nhóm theo luồng thành viên thường: không có danh sách chọn trưởng mới, B vẫn là trưởng nhóm |
| P5 | A | [PHNH_421] | [PHNH_130] | Thành viên thường (user không Admin, không quyền Quản lý nhóm) rời nhóm được, không có danh sách chọn trưởng mới |
| P5 | A | [PHNH_422] | [PHNH_131] | Thành viên cuối cùng (đang là trưởng nhóm) rời nhóm: không có danh sách chọn trưởng mới, nhóm giải tán theo hiện tại |
| P5 | A | [PHNH_423] | [PHNH_132] | Popup Rời nhóm hiển thị nội dung rời nhóm trong im lặng gồm "trưởng nhóm và phó nhóm"; thành viên rời im lặng thì hội thoại của thành viên thường không có thông báo |
| P5 | A | [PHNH_424] | [PHNH_133] | Thành viên thường rời nhóm trong im lặng từ Zalo Chat: trưởng nhóm và phó nhóm (TK liên kết) nhận thông tin rời nhóm ở đâu, dạng gì |
| P5 | A | [PHNH_425] | [PHNH_134] | Nhóm có phó nhóm trước khi deploy: sau triển khai TK-C (phó) có quyền phó ngay, trưởng nhóm không cần thêm lại |
| P6 | A | [PHNH_501] | [PHNH_135] | Popup Nhóm chung của V ở hội thoại TK-C có hai tab; Nhóm của tôi gồm nhóm TK-C là trưởng hoặc phó, nhóm TK-C là thường chỉ ở Tất cả |
| P6 | A | [PHNH_502] | [PHNH_136] | TK-D là thành viên thường ở cả ba nhóm chung với V: không có tab, một danh sách, không dòng nào có icon "…" |
| P6 | A | [PHNH_503] | [PHNH_137] | Sidebar Nhóm chung (chip tại hội thoại với người lạ) dùng cùng quy tắc tab và icon "…" như popup Nhóm chung cho TK phó / trưởng |
| P6 | A | [PHNH_504] | [PHNH_138] | TK-D vừa thành phó ở NC-2 thì có hai tab; xóa V khỏi nhóm duy nhất đó thì danh sách cập nhật, ẩn hai tab còn một danh sách |
| P6 | A | [PHNH_505] | [PHNH_139] | Phó nhóm thấy icon "…" ở nhóm mà người được xem là thành viên thường, không thấy ở nhóm mà người được xem là phó |
| P6 | A | [PHNH_506] | [PHNH_140] | Phó nhóm xóa được người được xem (thành viên thường) khỏi NC-2: danh sách, số nhóm chung, thông báo trong hội thoại và app Zalo cập nhật |
| P6 | A | [PHNH_507] | [PHNH_141] | Trưởng nhóm xóa được người được xem đang là phó (NC-5) từ popup Nhóm chung; chỉ có thông báo xóa khỏi nhóm |
| P6 | A | [PHNH_508] | [PHNH_142] | Chế độ chọn nhiều của TK phó / trưởng: chỉ nhóm đủ điều kiện có checkbox enable, Chọn tất cả chỉ chọn nhóm đủ điều kiện, Hủy không xóa |
| P6 | A | [PHNH_509] | [PHNH_143] | Xóa nhiều nhóm: người được xem vừa thành phó ở NC-2 lúc gửi thì NC-2 tính xóa không thành công, NC-1 vẫn xóa được |
| P6 | A | [PHNH_510] | [PHNH_144] | Xóa một nhóm: người được xem vừa thành phó ở NC-2 khi popup xác nhận đang mở thì không bị xóa, NC-2 còn trong danh sách |
| P6 | A | [PHNH_511] | [PHNH_145] | Thiếu quyền Gopany (U-NQ qua TK-C) hoặc TK là thành viên thường (Admin qua TK-D): không dòng nào có icon "…", tab vẫn xét theo vai trò |
| P6 | A | [PHNH_512] | [PHNH_146] | Popup Thông tin nhóm mở từ popup Nhóm chung: TK phó (có quyền Quản lý nhóm) có icon đổi tên và Cài đặt nhóm enable; TK thường thì không |
| P6 | A | [PHNH_513] | [PHNH_147] | Ép gửi yêu cầu xóa người được xem ở nhóm TK-C là phó mà V cũng là phó (NC-4), nhóm TK-C là thường (NC-3) và nhóm TK-D là thường (NC-1): đều bị từ chối |
| P6 | A | [PHNH_514] | [PHNH_148] | User không Admin, không quyền Quản lý nhóm ép gửi yêu cầu xóa V khỏi NC-2 qua TK phó: bị từ chối |
| P6 | A | [PHNH_515] | [PHNH_149] | User có quyền Quản lý nhóm nhưng không có quyền truy cập hội thoại NC-4 không mở được NC-4 và không thấy thông báo / thành viên của NC-4 |
| P6 | A | [PHNH_516] | [PHNH_150] | Popup Nhóm chung với user không có quyền truy cập NC-4: tab Nhóm của tôi đủ nhóm được phép xem, NC-4 (nếu hiện) không có icon "…", checkbox disable, không mở được thông tin nhóm |
| P6 | A | [PHNH_517] | [PHNH_151] | TK phó xem được kết quả bình chọn đang ẩn khi chưa bỏ phiếu và có thao tác Kết thúc bình chọn, kể cả user không quyền Quản lý nhóm |
| P6 | A | [PHNH_518] | [PHNH_152] | TK thành viên thường (kể cả Admin) không thấy kết quả đang ẩn và không có thao tác Kết thúc bình chọn của người khác |
| P6 | A | [PHNH_519] | [PHNH_153] | TK thành viên thường là người tạo bình chọn vẫn kết thúc được bình chọn của mình; phó nhóm cũng thấy thao tác kết thúc ở bình chọn đó |
| P6 | A | [PHNH_520] | [PHNH_154] | Ép gửi yêu cầu kết thúc bình chọn P từ hội thoại của TK thành viên thường: bị từ chối, P vẫn mở |
| P6 | A | [PHNH_521] | [PHNH_155] | Phó nhóm kết thúc bình chọn do thành viên khác tạo; kết quả có hiệu lực ở mọi hội thoại và trên app Zalo |
| P6 | A | [PHNH_522] | [PHNH_156] | Phó cộng đồng tại Zalo Chat: nhãn vẫn "Phó nhóm", dòng thành viên thường có icon ⋮ chỉ với Xóa khỏi nhóm, Cài đặt nhóm enable |
| P6 | A | [PHNH_523] | [PHNH_157] | Phó cộng đồng xóa được thành viên thường khỏi cộng đồng theo logic xóa hiện tại, có thông báo trong hội thoại và app Zalo cập nhật |
| P6 | A | [PHNH_524] | [PHNH_158] | Admin qua TK phó cộng đồng không có giải tán, chuyển quyền trưởng nhóm, Thêm phó nhóm và icon ⋮ ở dòng trưởng |
| P6 | A | [PHNH_525] | [PHNH_159] | Ép gửi yêu cầu thêm phó cộng đồng từ hội thoại TK phó cộng đồng: bị từ chối, vai trò giữ nguyên ở cả hai hệ |
| P6 | A | [PHNH_526] | [PHNH_160] | Popup Cài đặt nhóm của cộng đồng không bổ sung cài đặt riêng của cộng đồng (Quyền xem danh sách thành viên) |
| P6 | A | [PHNH_527] | [PHNH_161] | Zalo Chat không có thao tác tạo cộng đồng hay nâng cấp nhóm lên cộng đồng |
| P7 | A | [PHNH_601] | [PHNH_162] | Trưởng nhóm bổ nhiệm rồi gỡ phó của H trên app Zalo: hội thoại TK-C, TK-D mỗi lần nhận đúng một thông báo, thông báo bổ nhiệm vẫn còn sau khi gỡ |
| P7 | A | [PHNH_602] | [PHNH_163] | Thêm / gỡ phó của H bốn lần tại Zalo Chat: mỗi lần một thông báo nằm đúng thời điểm giữa các tin, đủ 4 thông báo sau khi tải lại |
| P7 | A | [PHNH_603] | [PHNH_164] | Bốn phiên Gopany cùng xem N2 khi G được thêm / gỡ phó tại Zalo Chat: mỗi phiên thấy đúng một thông báo mỗi lần, không trùng do Zalo gửi lại sự kiện |
| P7 | A | [PHNH_604] | [PHNH_165] | Phó nhóm C tự rời N2 trên app Zalo: C không còn trong danh sách, đoạn chat không có thông báo "không còn là phó nhóm" |
| P7 | A | [PHNH_605] | [PHNH_166] | Trưởng nhóm xóa phó nhóm C tại Sidebar Thành viên: mỗi hội thoại chỉ có thông báo xóa khỏi nhóm, không kèm thông báo "không còn là phó nhóm" |
| P7 | A | [PHNH_606] | [PHNH_167] | Trưởng nhóm xóa phó nhóm E trên app Zalo: hội thoại TK-B hiện "bạn", hội thoại TK-D hiện tên gợi nhớ của trưởng nhóm, không có thông báo "không còn là phó nhóm" |
| P7 | A | [PHNH_607] | [PHNH_168] | Trưởng nhóm chuyển quyền cho phó nhóm C tại Zalo Chat: không có thông báo "không còn là phó nhóm" và không có thông báo nào cho việc chuyển quyền |
| P7 | A | [PHNH_608] | [PHNH_169] | Trưởng nhóm thêm F1, F2 trong cùng một lần trên app Zalo: hội thoại TK-D hiện đúng một thông báo chứa cả hai tên, người thực hiện là tên gợi nhớ "Anh Long TP" |
| P7 | A | [PHNH_609] | [PHNH_170] | Trưởng nhóm xóa rồi thêm lại H trên app Zalo: hội thoại TK-D hiện người thực hiện bằng tên gợi nhớ, hội thoại TK-C hiện tên Zalo của trưởng nhóm |
| P7 | A | [PHNH_610] | [PHNH_171] | Trưởng nhóm bật rồi tắt duyệt thành viên trên app Zalo: cả ba hội thoại N2 hiện thông báo "Cần phê duyệt" rồi "Không cần phê duyệt" |
| P7 | A | [PHNH_611] | [PHNH_172] | Phó nhóm bật rồi tắt "Duyệt thành viên" tại popup Cài đặt nhóm: ba hội thoại nhận thông báo hình thức tham gia và cài đặt trên app Zalo đổi theo |
| P7 | A | [PHNH_612] | [PHNH_173] | Bật "Duyệt thành viên" không thành công do Zalo trả lỗi: không có thông báo hình thức tham gia, cài đặt trên app Zalo không đổi |
| P7 | A | [PHNH_613] | [PHNH_174] | Trưởng nhóm xóa rồi thêm lại D (có tên gợi nhớ) trên app Zalo: thông báo dùng tên gợi nhớ "Đạt Kế toán", người thực hiện là "bạn" ở hội thoại TK-B và tên Zalo ở hội thoại TK-C |
| P7 | A | [PHNH_614] | [PHNH_175] | Trưởng nhóm thêm F3, F5 trong cùng một lần tại Zalo Chat: mỗi hội thoại một thông báo hai tên, người thực hiện "bạn" / tên Zalo / tên gợi nhớ theo từng hội thoại |
| P7 | A | [PHNH_615] | [PHNH_176] | Thành viên thường D thêm F5 tại Zalo Chat: hội thoại TK-D hiện "bạn", hội thoại TK-B và TK-C hiện tên gợi nhớ "Đạt Kế toán" của người thực hiện |
| P7 | A | [PHNH_616] | [PHNH_177] | Thông báo trong hội thoại không làm tăng số chưa đọc, hiển thị căn giữa kèm icon, tên in đậm và không có tương tác |
| P7 | A | [PHNH_617] | [PHNH_178] | Phó nhóm đổi tên nhóm từ đầu hội thoại: đoạn chat hiện thông báo đổi tên theo mẫu hiện tại của hệ thống |
| P7 | A | [PHNH_618] | [PHNH_179] | Nhóm có từ trước khi triển khai không sinh thông báo cho phó nhóm, thành viên, hình thức tham gia đã có; thay đổi mới sau triển khai vẫn sinh thông báo |
| P7 | A | [PHNH_619] | [PHNH_180] | Thành viên tham gia nhóm qua link và qua mã QR, rồi tự rời nhóm: đoạn chat không có thông báo thêm vào / xóa khỏi nhóm |
| P7 | A | [PHNH_620] | [PHNH_181] | Phó nhóm duyệt người xin vào nhóm qua link: đoạn chat có hay không thông báo "được bạn thêm vào nhóm" |
| P7 | A | [PHNH_621] | [PHNH_182] | Thành viên G thêm F3 trên app Zalo rồi rời nhóm: tên người thực hiện trong thông báo cũ sau khi G không còn trong nhóm |
| P7 | A | [PHNH_622] | [PHNH_183] | Sự kiện thêm / xóa thành viên từ Zalo không kèm người thực hiện: thông báo hiển thị phần người thực hiện thế nào |
| P7 | A | [PHNH_623] | [PHNH_184] | Thông báo thêm nhiều thành viên khi hai tên hiển thị trùng nhau và khi có tên gợi nhớ rất dài |
| P1 | B | [PHNH_024] | [PHNH_185] | Đóng popup xác nhận xóa mà không xác nhận: thành viên còn trong nhóm, không có thông báo |
| P1 | B | [PHNH_025] | [PHNH_186] | Điều khiển icon ⋮ và popover bằng bàn phím: Tab tới icon, Enter / Space mở, Esc đóng, focus trả về đâu |
| P1 | B | [PHNH_026] | [PHNH_187] | Tên truy cập, vai trò và tooltip của icon ⋮ và các mục popover; quét axe khi popover mở |
| P1 | B | [PHNH_027] | [PHNH_188] | Sidebar Thành viên 25 người: thời gian mở, cuộn và mở / đóng popover liên tục không treo |
| P1 | B | [PHNH_028] | [PHNH_189] | Charter: trộn mở ⋮ / Esc / click ngoài / cuộn / đổi từ khóa trên danh sách dài đang lọc |
| P1 | B | [PHNH_029] | [PHNH_190] | Charter: popup xác nhận xóa G đang mở thì G tự rời nhóm hoặc được trưởng nhóm bổ nhiệm phó trên app Zalo, sau đó bấm Xác nhận |
| P2 | B | [PHNH_130] | [PHNH_191] | Toast TOAST-01 / TOAST-02 được trình đọc màn hình đọc và không mất khi popover đóng |
| P2 | B | [PHNH_131] | [PHNH_192] | Trạng thái giao diện khi yêu cầu Thêm phó đang chờ Zalo xác nhận, và nhấn Esc trong lúc chờ |
| P2 | B | [PHNH_132] | [PHNH_193] | Hai phiên cùng TK trưởng nhóm bấm Thêm phó cho D gần như đồng thời: D thành phó một lần, một thông báo; phiên chậm hơn nhận phản hồi gì |
| P2 | B | [PHNH_133] | [PHNH_194] | Sau khi thêm phó thành công lúc Sidebar đang lọc theo từ khóa: ô tìm kiếm và danh sách lọc có được giữ |
| P3 | B | [PHNH_236] | [PHNH_195] | Regression: TK trưởng đổi tên và avatar nhóm như trước khi có CR |
| P3 | B | [PHNH_237] | [PHNH_196] | Phó nhóm đổi tên: ô trống, 100 ký tự, 101 ký tự |
| P3 | B | [PHNH_238] | [PHNH_197] | Cách chặn thao tác ghim của thành viên thường khi quyền ghim ở "Chỉ trưởng và phó nhóm" |
| P3 | B | [PHNH_239] | [PHNH_198] | Zalo từ chối đổi tên nhóm của phó nhóm vì lý do khác vai trò |
| P3 | B | [PHNH_240] | [PHNH_199] | Zalo từ chối yêu cầu duyệt người xin vào của phó nhóm vì lý do khác vai trò |
| P3 | B | [PHNH_241] | [PHNH_200] | Phó nhóm thêm bằng Thêm thành viên một người đang ở danh sách chờ duyệt |
| P3 | B | [PHNH_242] | [PHNH_201] | Charter: trưởng nhóm và phó nhóm cùng bấm Duyệt một người gần như đồng thời từ hai cửa sổ |
| P4 | B | [PHNH_323] | [PHNH_202] | Cài đặt do phó nhóm đổi tại Zalo Chat có hiệu lực trên ứng dụng Zalo; cài đặt trưởng nhóm đổi trên ứng dụng Zalo về tới popup đang mở của TK phó |
| P4 | B | [PHNH_324] | [PHNH_203] | Popup Cài đặt nhóm ở trạng thái disable (TK thường): trạng thái khóa và note cuối popup có được công bố cho bàn phím / trình đọc màn hình |
| P4 | B | [PHNH_325] | [PHNH_204] | Ghi nguyên văn note cuối popup ở TK thường và kiểm TK trưởng / phó có hiển thị note không |
| P4 | B | [PHNH_326] | [PHNH_205] | Trưởng nhóm cho mọi thành viên sửa thông tin nhóm trên ứng dụng Zalo: Zalo Chat hiển thị mức nào cho "Quyền sửa thông tin nhóm" |
| P4 | B | [PHNH_327] | [PHNH_206] | Hội thoại đang mở cập nhật kiểu làm nổi tin ngay khi vai trò đổi, không cần rời hội thoại |
| P4 | B | [PHNH_328] | [PHNH_207] | TK phó ngắt kết nối khi đang chỉnh Cài đặt nhóm: thông báo và trạng thái toggle sau đó |
| P4 | B | [PHNH_329] | [PHNH_208] | Charter: phó nhóm gạt nhanh toggle nhiều lần trong khi trưởng nhóm đổi cùng điều khiển ở phiên khác |
| P5 | B | [PHNH_426] | [PHNH_209] | Charter: trưởng nhóm thêm / gỡ phó TK-D liên tục 5 lần trên app khi popup Cài đặt nhóm và popover đang mở ở Zalo Chat |
| P5 | B | [PHNH_427] | [PHNH_210] | Charter: TK-B ngắt kết nối khi popover ⋮ đang mở, bấm Thêm phó nhóm, rồi kết nối lại — yêu cầu có bị gửi muộn, vai trò hai bên có lệch |
| P5 | B | [PHNH_428] | [PHNH_211] | Đo độ trễ đồng bộ vai trò và thành viên từ app Zalo về Zalo Chat (6 lần đổi vai, 2 lần đổi thành viên) |
| P5 | B | [PHNH_429] | [PHNH_212] | Tab Zalo Chat ở nền 10 phút trong lúc trưởng nhóm đổi vai trò TK-D trên app: quay lại tab có thấy thay đổi ngay không |
| P5 | B | [PHNH_430] | [PHNH_213] | Phiên Zalo Chat cũ mất kết nối mạng trong lúc TK-C bị gỡ phó trên app: khi có mạng lại, giao diện còn thao tác quản trị không và có thao tác nào lọt lên Zalo |
| P5 | B | [PHNH_431] | [PHNH_214] | TK-C (đang là phó) bị trưởng nhóm xóa khỏi nhóm trên app khi user đang mở popup Cài đặt nhóm của TK-C: popup chuyển trạng thái nào, còn chỉnh được không |
| P6 | B | [PHNH_528] | [PHNH_215] | Charter: người được xem đổi vai thường ↔ phó ở NC-2 liên tục trong lúc TK-C đang ở chế độ chọn nhiều, đang lọc, đang mở popup xác nhận |
| P6 | B | [PHNH_529] | [PHNH_216] | User không có quyền truy cập NC-4: NC-4 có xuất hiện trong danh sách Nhóm chung (ẩn hay hiện nhạt) và số nhóm chung là bao nhiêu |
| P6 | B | [PHNH_530] | [PHNH_217] | Cộng đồng quy mô lớn có TK-C là phó cộng đồng: nhãn, icon ⋮ ở dòng thường phía cuối danh sách, Cài đặt nhóm |
| P6 | B | [PHNH_531] | [PHNH_218] | Cộng đồng có thay đổi thành viên số lượng lớn: thông báo thêm / xóa thành viên trong đoạn chat có sinh đủ hay gom |
| P6 | B | [PHNH_532] | [PHNH_219] | Popup Nhóm chung đang mở khi vai trò của TK-C hoặc của người được xem đổi trên app Zalo: tab và icon "…" có cập nhật ngay không |
| P6 | B | [PHNH_533] | [PHNH_220] | TK-C mất vai phó ở NC-2 khi popup xác nhận xóa người được xem đang mở: toast nào, nhóm còn trong danh sách không |
| P6 | B | [PHNH_534] | [PHNH_221] | TK-C bị gỡ phó ở N4 ngay khi đang bấm Kết thúc bình chọn P: thao tác bị chặn ra sao, P còn mở không |
| P7 | B | [PHNH_624] | [PHNH_222] | Tên gợi nhớ chứa thẻ script / thẻ HTML đi vào toast và thông báo hội thoại được hiển thị như chữ, không chạy mã |
| P7 | B | [PHNH_625] | [PHNH_223] | Thêm 5 thành viên trong một lần trên app Zalo: thời gian thông báo xuất hiện, cách hiển thị 5 tên, đoạn chat có giật |
| P7 | B | [PHNH_626] | [PHNH_224] | Thứ tự các tên trong một thông báo thêm nhiều thành viên khi chọn theo thứ tự khác bảng chữ cái |
| P7 | B | [PHNH_627] | [PHNH_225] | Thông báo trong hội thoại với công nghệ hỗ trợ: tên in đậm, icon, độ tương phản, không nhận focus |
| P7 | B | [PHNH_628] | [PHNH_226] | Thông báo trong hội thoại có hiện ở dòng xem trước danh sách hội thoại, đẩy thông báo trình duyệt, mốc giờ và đưa hội thoại lên đầu không |
| P7 | B | [PHNH_629] | [PHNH_227] | Đổi tên gợi nhớ của thành viên sau khi thông báo đã hiển thị: thông báo cũ giữ tên cũ hay đổi theo tên mới |
| P7 | B | [PHNH_630] | [PHNH_228] | Thành viên / hình thức tham gia đổi trên Zalo trong lúc TK liên kết ngắt kết nối: khi kết nối lại có sinh thông báo thêm vào, xóa khỏi nhóm, hình thức tham gia không |
| P7 | B | [PHNH_631] | [PHNH_229] | Xóa nhiều thành viên trong một lần trên app Zalo: một thông báo gộp tên hay mỗi người một thông báo |

## 6. Sửa sau review loop 0 (18/12/2026)

- Theo `wiki/qa/reviews/REVIEW-CRNR-PHO-NHOM.md` (3 SF, 8 N). **Không đổi ID, không thêm / bớt / chuyển nhóm case** — bảng §5 giữ nguyên; TP đồng bộ theo ID hiện tại vẫn đúng.
- Chỉ sửa nội dung trong file gộp: Trace (66 mã thêm từ ma trận + GA-03 ở [PHNH_055], [PHNH_126], [PHNH_129], [PHNH_130]), Note, Expected [PHNH_195] / [PHNH_196] (sang ĐO & GHI), ma trận, Thống kê, bảng Q.
- Part P1…P7 **không** sửa theo → từ nay file gộp là bản đúng; part chỉ còn là nguồn lịch sử.
- Chờ Hồng quyết có thể đổi ID: thêm 1 case `Chờ Q-26` (dịch nhóm B +1) và chuyển [PHNH_195] / [PHNH_196] sang nhóm A — nếu duyệt thì cập nhật bảng §5 + TP.
