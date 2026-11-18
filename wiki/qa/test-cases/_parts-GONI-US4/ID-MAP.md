# ID-MAP — GONI-US4: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 17/11/2026 (qa-test-case-writer). File gộp: `wiki/qa/test-cases/GONI-US4.md`. File part giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part; INTAKE §8 / §9 ghi "ID trước gộp" cũng là ID cũ). Định dạng ID `[GNDL_NNN]` 3 chữ số, liên tục cả file theo thứ tự xuất hiện: A1…A8 (nhóm A của P1…P8) rồi B1…B8 (nhóm B của P1…P8; charter X1–X10 / PS-01…PS-04 cuối B8). Thứ tự dòng trong mỗi mục giữ đúng thứ tự trong file part (P8 không theo ID tăng dần: 544 / 545 / 546 nằm giữa các nhóm).

Tổng: 483 dòng part → 483 case (nhóm A 342, nhóm B 141). Bỏ do trùng: 0. Chuyển nhóm: 0. Case mới: 0.

**Bổ sung sau review 18/11/2026** (REVIEW-GONI-US4 SF-4, không có ID part cũ): [GNDL_484] (A1, Edge AC3), [GNDL_485] (A4, Edge AC29), [GNDL_486] (A5, Edge AC38) — 3 dòng cuối bảng dưới. Tổng file nay 486 case (nhóm A 345, nhóm B 141); ID cũ không đánh lại.

## Rà trùng theo quy tắc sở hữu plan 1.3 (BRIEF "Bước gộp" mục 4)

Chỉ bỏ khi trùng hẳn (cùng màn, cùng dữ liệu, cùng Expected). Ngoài các cặp BRIEF nêu, đã so độ giống Steps + Expected giữa mọi cặp case khác part (script); các cặp giống nhất (≥ 0,6) đều là biến thể khác màn / khác dữ liệu → không bỏ.

| Cặp (ID cũ) | ID mới | Quyết định | Lý do |
| --- | --- | --- | --- |
| P5 GNDL_317 ↔ P2 GNDL_087, GNDL_088 (xoá trống tên / nội dung) | [GNDL_217] ↔ [GNDL_058], [GNDL_059] | Giữ cả hai | Khác màn: bảng "Lịch mới" (AC41, mở từ "+ Lịch mới") vs bảng "Sửa lịch" (AC14, mở từ chip). Cùng chữ lỗi AC14 nhưng là hai đường mở bảng khác nhau |
| P5 GNDL_318 ↔ P2 GNDL_104 (giờ cách < 5 phút) | [GNDL_218] ↔ [GNDL_075] | Giữ cả hai | Khác màn ("Lịch mới" vs "Sửa lịch") và khác dữ liệu (GIO-4 1–4 phút vs 10:05 cách 2 phút) |
| P3 GNDL_190 ↔ P4 GNDL_251, GNDL_252 (Chạy tiếp sau khi lỡ) | [GNDL_137] ↔ [GNDL_175], [GNDL_176] | Giữ cả hai | P3 giữ **giá trị** "lần tới" (BR18) với đồng hồ BE seed 15:00 sau ≥ 2 lần lỡ; P4 giữ AC33: 251 "lần tới" sau Chạy tiếp lúc 10:00 không lỡ, 252 không bù + % hạn mức không đổi. Khác dữ liệu và Expected; trùng một ý (không có kết quả bù) nhưng không trùng hẳn |
| P3 GNDL_202 ↔ P7 GNDL_433, P8 GNDL_494 (Chạy bù) | [GNDL_149] ↔ [GNDL_279], [GNDL_310] | Giữ cả ba; thêm ghi chú Note ở [GNDL_149] và [GNDL_310] | 433 = Chạy bù cơ bản (AC49, 1 câu); 202 = Chạy bù 30 phút trước giờ hẹn kế, phần sau `Chờ Q-41` (BR7 ≥ 1 giờ); 494 = Chạy bù ≤ 2 phút trước giờ hẹn kế, assert 2 kết quả / 2 câu. 202 và 494 cùng phụ thuộc Q-41 và kỳ vọng có thể vênh nhau (494 giả định lần kế vẫn chạy) → ghi chú Note hai chiều, không đổi Expected |
| P8 GNDL_503 ↔ P6 GNDL_384, GNDL_385 (push khi chưa đăng nhập, AC45) | [GNDL_320] ↔ [GNDL_259], [GNDL_260] | Giữ cả hai | P6 giữ chức năng (đăng nhập đúng tài khoản / bỏ qua đăng nhập); P8 giữ bảo mật (đăng nhập sai tài khoản B + đối chứng A, hard gate security-test). Note 503 đã ghi ranh giới |
| P8 GNDL_513, GNDL_516 ↔ US3 GNLS_122 / GNLS_127 / GNLS_147 | [GNDL_330], [GNDL_333] | Giữ (không sửa file US3) | Mở rộng phía lịch: thêm tab "Đã tạm dừng", máy 2, tạo lại lịch sau xoá toàn bộ; Note hai case đã ghi "mở rộng `GNLS_122` / `GNLS_127`", "mở rộng `GNLS_147`" |
| (script) P2 GNDL_085 ↔ P5 GNDL_310 | [GNDL_056] ↔ [GNDL_210] | Giữ cả hai | Bảng "Sửa lịch" (AC13) vs bảng "Lịch mới" (AC41) |
| (script) P2 GNDL_104 ↔ P3 GNDL_195 | [GNDL_075] ↔ [GNDL_142] | Giữ cả hai | Ca đại diện AC18 (2 phút) vs ca biên GIO-4 theo GA-22 (3 phút 01 giây – 4 phút) — đúng phân chia plan 1.3 |
| (script) P6 GNDL_373 / GNDL_374 ↔ P7 GNDL_428 | [GNDL_248], [GNDL_249] ↔ [GNDL_274] | Giữ cả hai | Push kết quả (BR12) vs push "chưa chạy được" của AC48 |
| (script) P5 GNDL_322 / GNDL_324 ↔ P6 GNDL_365 | [GNDL_222], [GNDL_224] ↔ [GNDL_240] | Giữ cả hai | "+ Lịch mới" khi đủ 5 (AC42) vs lịch không lặp hoàn thành giải phóng chỗ (AC47) |

## Mã Q / GA tạm → chính thức

| Mã tạm | Mã chính thức | | Mã tạm | Mã chính thức |
| --- | --- | --- | --- | --- |
| Q-P1-01 | Q-33 | | GA-P1-01 | GA-19 |
| Q-P1-02 | Q-34 | | GA-P1-02 | GA-20 |
| Q-P1-03 | Q-35 | | GA-P2-01 | GA-21 |
| Q-P1-04 | Q-36 | | GA-P3-01 | GA-22 |
| Q-P1-05 | Q-37 | | GA-P4-01 | GA-23 |
| Q-P2-01 | Q-38 | | GA-P4-02 | GA-24 |
| Q-P2-02 | Q-39 | | GA-P5-01 | GA-25 |
| Q-P3-01 | Q-40 | | GA-P5-02 | GA-26 |
| Q-P3-02 | Q-41 | | GA-P6-01 | GA-27 |
| Q-P3-03 | Q-42 | | GA-P6-02 | GA-28 |
| Q-P4-01 | Q-43 | | GA-P7-01 | GA-29 |
| Q-P4-02 | Q-44 | | GA-P7-02 | GA-30 |
| Q-P4-03 | Q-45 | | GA-P8-01 | GA-31 |
| Q-P4-04 | Q-46 | | GA-P8-02 | GA-32 |
| Q-P5-01 | Q-47 | |  |  |
| Q-P5-02 | Q-48 | |  |  |
| Q-P5-03 | Q-49 | |  |  |
| Q-P5-04 | Q-50 | |  |  |
| Q-P6-01 | Q-51 | |  |  |
| Q-P6-02 | Q-52 | |  |  |
| Q-P6-03 | Q-53 | |  |  |
| Q-P6-04 | Q-54 | |  |  |
| Q-P7-01 | Q-55 | |  |  |
| Q-P7-02 | Q-56 | |  |  |
| Q-P7-03 | Q-57 | |  |  |
| Q-P7-04 | Q-58 | |  |  |
| Q-P8-01 | Q-59 | |  |  |
| Q-P8-02 | Q-60 | |  |  |
| Q-P8-03 | Q-61 | |  |  |

## Trạng thái phủ đổi ở bước gộp (GA-19…GA-32 Hồng duyệt)

| ID cũ | ID mới | Trước | Sau |
| --- | --- | --- | --- |
| GNDL_119, GNDL_120 | [GNDL_090], [GNDL_091] | "chưa tính phủ tới khi GA-P2-01 duyệt" | "GA-21 Hồng duyệt 17/11 — tính phủ có điều kiện" |
| GNDL_195, GNDL_196 | [GNDL_142], [GNDL_143] | "GA-P3-01 (chờ duyệt)" | "GA-22 (Hồng duyệt 17/11)" |
| GNDL_230, GNDL_231 | [GNDL_154], [GNDL_155] | "GA-P4-02 (đề xuất, chưa duyệt)" / "(đề xuất)" | "GA-24 (Hồng duyệt 17/11)" |
| GNDL_237 | [GNDL_161] | "GA-P4-01 (đề xuất, chưa duyệt — chưa tính phủ)" | "GA-23 (Hồng duyệt 17/11 — tính phủ có điều kiện)" |
| GNDL_375 | [GNDL_250] | "… — cần parent / Hồng duyệt" | "… — Hồng duyệt 17/11" (GA-27) |

## Bảng ánh xạ đầy đủ

| ID cũ | Part | Nhóm | ID mới | Mục | Bỏ do trùng → giữ ID nào | Ghi chú |
| --- | --- | --- | --- | --- | --- | --- |
| GNDL_001 | P1 | A | [GNDL_001] | A1 | — |  |
| GNDL_002 | P1 | A | [GNDL_002] | A1 | — |  |
| GNDL_003 | P1 | A | [GNDL_003] | A1 | — |  |
| GNDL_004 | P1 | A | [GNDL_004] | A1 | — |  |
| GNDL_005 | P1 | A | [GNDL_005] | A1 | — |  |
| GNDL_006 | P1 | A | [GNDL_006] | A1 | — |  |
| GNDL_007 | P1 | A | [GNDL_007] | A1 | — |  |
| GNDL_008 | P1 | A | [GNDL_008] | A1 | — |  |
| GNDL_009 | P1 | A | [GNDL_009] | A1 | — |  |
| GNDL_010 | P1 | A | [GNDL_010] | A1 | — |  |
| GNDL_011 | P1 | A | [GNDL_011] | A1 | — |  |
| GNDL_012 | P1 | A | [GNDL_012] | A1 | — |  |
| GNDL_013 | P1 | A | [GNDL_013] | A1 | — |  |
| GNDL_014 | P1 | A | [GNDL_014] | A1 | — |  |
| GNDL_015 | P1 | A | [GNDL_015] | A1 | — |  |
| GNDL_016 | P1 | A | [GNDL_016] | A1 | — |  |
| GNDL_017 | P1 | A | [GNDL_017] | A1 | — |  |
| GNDL_018 | P1 | A | [GNDL_018] | A1 | — |  |
| GNDL_019 | P1 | A | [GNDL_019] | A1 | — |  |
| GNDL_020 | P1 | A | [GNDL_020] | A1 | — |  |
| GNDL_021 | P1 | A | [GNDL_021] | A1 | — |  |
| GNDL_022 | P1 | A | [GNDL_022] | A1 | — |  |
| GNDL_023 | P1 | A | [GNDL_023] | A1 | — |  |
| GNDL_024 | P1 | A | [GNDL_024] | A1 | — |  |
| GNDL_025 | P1 | A | [GNDL_025] | A1 | — |  |
| GNDL_026 | P1 | A | [GNDL_026] | A1 | — |  |
| GNDL_027 | P1 | A | [GNDL_027] | A1 | — |  |
| GNDL_028 | P1 | A | [GNDL_028] | A1 | — |  |
| GNDL_029 | P1 | A | [GNDL_029] | A1 | — |  |
| GNDL_030 | P1 | A | [GNDL_030] | A1 | — |  |
| GNDL_031 | P1 | A | [GNDL_031] | A1 | — |  |
| GNDL_032 | P1 | A | [GNDL_032] | A1 | — |  |
| GNDL_033 | P1 | A | [GNDL_033] | A1 | — |  |
| GNDL_034 | P1 | A | [GNDL_034] | A1 | — |  |
| GNDL_035 | P1 | A | [GNDL_035] | A1 | — |  |
| GNDL_036 | P1 | A | [GNDL_036] | A1 | — |  |
| GNDL_037 | P1 | A | [GNDL_037] | A1 | — |  |
| GNDL_038 | P1 | A | [GNDL_038] | A1 | — |  |
| GNDL_039 | P1 | A | [GNDL_039] | A1 | — |  |
| GNDL_040 | P1 | A | [GNDL_040] | A1 | — |  |
| GNDL_041 | P1 | A | [GNDL_041] | A1 | — |  |
| GNDL_042 | P1 | B | [GNDL_343] | B1 | — |  |
| GNDL_043 | P1 | B | [GNDL_344] | B1 | — |  |
| GNDL_044 | P1 | B | [GNDL_345] | B1 | — |  |
| GNDL_045 | P1 | B | [GNDL_346] | B1 | — |  |
| GNDL_046 | P1 | B | [GNDL_347] | B1 | — |  |
| GNDL_047 | P1 | B | [GNDL_348] | B1 | — |  |
| GNDL_048 | P1 | B | [GNDL_349] | B1 | — |  |
| GNDL_049 | P1 | B | [GNDL_350] | B1 | — |  |
| GNDL_050 | P1 | B | [GNDL_351] | B1 | — |  |
| GNDL_051 | P1 | B | [GNDL_352] | B1 | — |  |
| GNDL_052 | P1 | B | [GNDL_353] | B1 | — |  |
| GNDL_053 | P1 | B | [GNDL_354] | B1 | — |  |
| GNDL_054 | P1 | B | [GNDL_355] | B1 | — |  |
| GNDL_055 | P1 | B | [GNDL_356] | B1 | — |  |
| GNDL_056 | P1 | B | [GNDL_357] | B1 | — |  |
| GNDL_057 | P1 | B | [GNDL_358] | B1 | — |  |
| GNDL_058 | P1 | B | [GNDL_359] | B1 | — |  |
| GNDL_059 | P1 | B | [GNDL_360] | B1 | — |  |
| GNDL_060 | P1 | B | [GNDL_361] | B1 | — |  |
| GNDL_071 | P2 | A | [GNDL_042] | A2 | — |  |
| GNDL_072 | P2 | A | [GNDL_043] | A2 | — |  |
| GNDL_073 | P2 | A | [GNDL_044] | A2 | — |  |
| GNDL_074 | P2 | A | [GNDL_045] | A2 | — |  |
| GNDL_075 | P2 | A | [GNDL_046] | A2 | — |  |
| GNDL_076 | P2 | A | [GNDL_047] | A2 | — |  |
| GNDL_077 | P2 | A | [GNDL_048] | A2 | — |  |
| GNDL_078 | P2 | A | [GNDL_049] | A2 | — |  |
| GNDL_079 | P2 | A | [GNDL_050] | A2 | — |  |
| GNDL_080 | P2 | A | [GNDL_051] | A2 | — |  |
| GNDL_081 | P2 | A | [GNDL_052] | A2 | — |  |
| GNDL_082 | P2 | A | [GNDL_053] | A2 | — |  |
| GNDL_083 | P2 | A | [GNDL_054] | A2 | — |  |
| GNDL_084 | P2 | A | [GNDL_055] | A2 | — |  |
| GNDL_085 | P2 | A | [GNDL_056] | A2 | — |  |
| GNDL_086 | P2 | A | [GNDL_057] | A2 | — |  |
| GNDL_087 | P2 | A | [GNDL_058] | A2 | — |  |
| GNDL_088 | P2 | A | [GNDL_059] | A2 | — |  |
| GNDL_089 | P2 | A | [GNDL_060] | A2 | — |  |
| GNDL_090 | P2 | A | [GNDL_061] | A2 | — |  |
| GNDL_091 | P2 | A | [GNDL_062] | A2 | — |  |
| GNDL_092 | P2 | A | [GNDL_063] | A2 | — |  |
| GNDL_093 | P2 | A | [GNDL_064] | A2 | — |  |
| GNDL_094 | P2 | A | [GNDL_065] | A2 | — |  |
| GNDL_095 | P2 | A | [GNDL_066] | A2 | — |  |
| GNDL_096 | P2 | A | [GNDL_067] | A2 | — |  |
| GNDL_097 | P2 | A | [GNDL_068] | A2 | — |  |
| GNDL_098 | P2 | A | [GNDL_069] | A2 | — |  |
| GNDL_099 | P2 | A | [GNDL_070] | A2 | — |  |
| GNDL_100 | P2 | A | [GNDL_071] | A2 | — |  |
| GNDL_101 | P2 | A | [GNDL_072] | A2 | — |  |
| GNDL_102 | P2 | A | [GNDL_073] | A2 | — |  |
| GNDL_103 | P2 | A | [GNDL_074] | A2 | — |  |
| GNDL_104 | P2 | A | [GNDL_075] | A2 | — |  |
| GNDL_105 | P2 | A | [GNDL_076] | A2 | — |  |
| GNDL_106 | P2 | A | [GNDL_077] | A2 | — |  |
| GNDL_107 | P2 | A | [GNDL_078] | A2 | — |  |
| GNDL_108 | P2 | A | [GNDL_079] | A2 | — |  |
| GNDL_109 | P2 | A | [GNDL_080] | A2 | — |  |
| GNDL_110 | P2 | A | [GNDL_081] | A2 | — |  |
| GNDL_111 | P2 | A | [GNDL_082] | A2 | — |  |
| GNDL_112 | P2 | A | [GNDL_083] | A2 | — |  |
| GNDL_113 | P2 | A | [GNDL_084] | A2 | — |  |
| GNDL_114 | P2 | A | [GNDL_085] | A2 | — |  |
| GNDL_115 | P2 | A | [GNDL_086] | A2 | — |  |
| GNDL_116 | P2 | A | [GNDL_087] | A2 | — |  |
| GNDL_117 | P2 | A | [GNDL_088] | A2 | — |  |
| GNDL_118 | P2 | A | [GNDL_089] | A2 | — |  |
| GNDL_119 | P2 | A | [GNDL_090] | A2 | — | Sửa trạng thái phủ (GA duyệt) |
| GNDL_120 | P2 | A | [GNDL_091] | A2 | — | Sửa trạng thái phủ (GA duyệt) |
| GNDL_121 | P2 | A | [GNDL_092] | A2 | — |  |
| GNDL_122 | P2 | A | [GNDL_093] | A2 | — |  |
| GNDL_123 | P2 | A | [GNDL_094] | A2 | — |  |
| GNDL_124 | P2 | A | [GNDL_095] | A2 | — |  |
| GNDL_125 | P2 | A | [GNDL_096] | A2 | — |  |
| GNDL_126 | P2 | A | [GNDL_097] | A2 | — |  |
| GNDL_127 | P2 | B | [GNDL_362] | B2 | — |  |
| GNDL_128 | P2 | B | [GNDL_363] | B2 | — |  |
| GNDL_129 | P2 | B | [GNDL_364] | B2 | — |  |
| GNDL_130 | P2 | B | [GNDL_365] | B2 | — |  |
| GNDL_131 | P2 | B | [GNDL_366] | B2 | — |  |
| GNDL_132 | P2 | B | [GNDL_367] | B2 | — |  |
| GNDL_133 | P2 | B | [GNDL_368] | B2 | — |  |
| GNDL_134 | P2 | B | [GNDL_369] | B2 | — |  |
| GNDL_135 | P2 | B | [GNDL_370] | B2 | — |  |
| GNDL_136 | P2 | B | [GNDL_371] | B2 | — |  |
| GNDL_137 | P2 | B | [GNDL_372] | B2 | — |  |
| GNDL_138 | P2 | B | [GNDL_373] | B2 | — |  |
| GNDL_151 | P3 | A | [GNDL_098] | A3 | — |  |
| GNDL_152 | P3 | A | [GNDL_099] | A3 | — |  |
| GNDL_153 | P3 | A | [GNDL_100] | A3 | — |  |
| GNDL_154 | P3 | A | [GNDL_101] | A3 | — |  |
| GNDL_155 | P3 | A | [GNDL_102] | A3 | — |  |
| GNDL_156 | P3 | A | [GNDL_103] | A3 | — |  |
| GNDL_157 | P3 | A | [GNDL_104] | A3 | — |  |
| GNDL_158 | P3 | A | [GNDL_105] | A3 | — |  |
| GNDL_159 | P3 | A | [GNDL_106] | A3 | — |  |
| GNDL_160 | P3 | A | [GNDL_107] | A3 | — |  |
| GNDL_161 | P3 | A | [GNDL_108] | A3 | — |  |
| GNDL_162 | P3 | A | [GNDL_109] | A3 | — |  |
| GNDL_163 | P3 | A | [GNDL_110] | A3 | — |  |
| GNDL_164 | P3 | A | [GNDL_111] | A3 | — |  |
| GNDL_165 | P3 | A | [GNDL_112] | A3 | — |  |
| GNDL_166 | P3 | A | [GNDL_113] | A3 | — |  |
| GNDL_167 | P3 | A | [GNDL_114] | A3 | — |  |
| GNDL_168 | P3 | A | [GNDL_115] | A3 | — |  |
| GNDL_169 | P3 | A | [GNDL_116] | A3 | — |  |
| GNDL_170 | P3 | A | [GNDL_117] | A3 | — |  |
| GNDL_171 | P3 | A | [GNDL_118] | A3 | — |  |
| GNDL_172 | P3 | A | [GNDL_119] | A3 | — |  |
| GNDL_173 | P3 | A | [GNDL_120] | A3 | — |  |
| GNDL_174 | P3 | A | [GNDL_121] | A3 | — |  |
| GNDL_175 | P3 | A | [GNDL_122] | A3 | — |  |
| GNDL_176 | P3 | A | [GNDL_123] | A3 | — |  |
| GNDL_177 | P3 | A | [GNDL_124] | A3 | — |  |
| GNDL_178 | P3 | A | [GNDL_125] | A3 | — |  |
| GNDL_179 | P3 | A | [GNDL_126] | A3 | — |  |
| GNDL_180 | P3 | A | [GNDL_127] | A3 | — |  |
| GNDL_181 | P3 | A | [GNDL_128] | A3 | — |  |
| GNDL_182 | P3 | A | [GNDL_129] | A3 | — |  |
| GNDL_183 | P3 | A | [GNDL_130] | A3 | — |  |
| GNDL_184 | P3 | A | [GNDL_131] | A3 | — |  |
| GNDL_185 | P3 | A | [GNDL_132] | A3 | — |  |
| GNDL_186 | P3 | A | [GNDL_133] | A3 | — |  |
| GNDL_187 | P3 | A | [GNDL_134] | A3 | — |  |
| GNDL_188 | P3 | A | [GNDL_135] | A3 | — |  |
| GNDL_189 | P3 | A | [GNDL_136] | A3 | — |  |
| GNDL_190 | P3 | A | [GNDL_137] | A3 | — |  |
| GNDL_191 | P3 | A | [GNDL_138] | A3 | — |  |
| GNDL_192 | P3 | A | [GNDL_139] | A3 | — |  |
| GNDL_193 | P3 | A | [GNDL_140] | A3 | — |  |
| GNDL_194 | P3 | A | [GNDL_141] | A3 | — |  |
| GNDL_195 | P3 | A | [GNDL_142] | A3 | — | Sửa trạng thái phủ (GA duyệt) |
| GNDL_196 | P3 | A | [GNDL_143] | A3 | — | Sửa trạng thái phủ (GA duyệt) |
| GNDL_197 | P3 | A | [GNDL_144] | A3 | — |  |
| GNDL_198 | P3 | A | [GNDL_145] | A3 | — |  |
| GNDL_199 | P3 | A | [GNDL_146] | A3 | — |  |
| GNDL_200 | P3 | A | [GNDL_147] | A3 | — |  |
| GNDL_201 | P3 | A | [GNDL_148] | A3 | — |  |
| GNDL_202 | P3 | A | [GNDL_149] | A3 | — | Note thêm liên kết Q-41 |
| GNDL_203 | P3 | B | [GNDL_374] | B3 | — |  |
| GNDL_204 | P3 | B | [GNDL_375] | B3 | — |  |
| GNDL_205 | P3 | B | [GNDL_376] | B3 | — |  |
| GNDL_206 | P3 | B | [GNDL_377] | B3 | — |  |
| GNDL_207 | P3 | B | [GNDL_378] | B3 | — |  |
| GNDL_208 | P3 | B | [GNDL_379] | B3 | — |  |
| GNDL_209 | P3 | B | [GNDL_380] | B3 | — |  |
| GNDL_210 | P3 | B | [GNDL_381] | B3 | — |  |
| GNDL_211 | P3 | B | [GNDL_382] | B3 | — |  |
| GNDL_212 | P3 | B | [GNDL_383] | B3 | — |  |
| GNDL_213 | P3 | B | [GNDL_384] | B3 | — |  |
| GNDL_214 | P3 | B | [GNDL_385] | B3 | — |  |
| GNDL_226 | P4 | A | [GNDL_150] | A4 | — |  |
| GNDL_227 | P4 | A | [GNDL_151] | A4 | — |  |
| GNDL_228 | P4 | A | [GNDL_152] | A4 | — |  |
| GNDL_229 | P4 | A | [GNDL_153] | A4 | — |  |
| GNDL_230 | P4 | A | [GNDL_154] | A4 | — | Sửa trạng thái phủ (GA duyệt) |
| GNDL_231 | P4 | A | [GNDL_155] | A4 | — | Sửa trạng thái phủ (GA duyệt) |
| GNDL_232 | P4 | A | [GNDL_156] | A4 | — |  |
| GNDL_233 | P4 | A | [GNDL_157] | A4 | — |  |
| GNDL_234 | P4 | A | [GNDL_158] | A4 | — |  |
| GNDL_235 | P4 | A | [GNDL_159] | A4 | — |  |
| GNDL_236 | P4 | A | [GNDL_160] | A4 | — |  |
| GNDL_237 | P4 | A | [GNDL_161] | A4 | — | Sửa trạng thái phủ (GA duyệt) |
| GNDL_238 | P4 | A | [GNDL_162] | A4 | — |  |
| GNDL_239 | P4 | A | [GNDL_163] | A4 | — |  |
| GNDL_240 | P4 | A | [GNDL_164] | A4 | — |  |
| GNDL_241 | P4 | A | [GNDL_165] | A4 | — |  |
| GNDL_242 | P4 | A | [GNDL_166] | A4 | — |  |
| GNDL_243 | P4 | A | [GNDL_167] | A4 | — |  |
| GNDL_244 | P4 | A | [GNDL_168] | A4 | — |  |
| GNDL_245 | P4 | A | [GNDL_169] | A4 | — |  |
| GNDL_246 | P4 | A | [GNDL_170] | A4 | — |  |
| GNDL_247 | P4 | A | [GNDL_171] | A4 | — |  |
| GNDL_248 | P4 | A | [GNDL_172] | A4 | — |  |
| GNDL_249 | P4 | A | [GNDL_173] | A4 | — |  |
| GNDL_250 | P4 | A | [GNDL_174] | A4 | — |  |
| GNDL_251 | P4 | A | [GNDL_175] | A4 | — |  |
| GNDL_252 | P4 | A | [GNDL_176] | A4 | — |  |
| GNDL_253 | P4 | A | [GNDL_177] | A4 | — |  |
| GNDL_254 | P4 | A | [GNDL_178] | A4 | — |  |
| GNDL_255 | P4 | A | [GNDL_179] | A4 | — |  |
| GNDL_256 | P4 | A | [GNDL_180] | A4 | — |  |
| GNDL_257 | P4 | A | [GNDL_181] | A4 | — |  |
| GNDL_258 | P4 | A | [GNDL_182] | A4 | — |  |
| GNDL_259 | P4 | A | [GNDL_183] | A4 | — |  |
| GNDL_260 | P4 | A | [GNDL_184] | A4 | — |  |
| GNDL_261 | P4 | A | [GNDL_185] | A4 | — |  |
| GNDL_262 | P4 | A | [GNDL_186] | A4 | — |  |
| GNDL_263 | P4 | A | [GNDL_187] | A4 | — |  |
| GNDL_264 | P4 | A | [GNDL_188] | A4 | — |  |
| GNDL_265 | P4 | A | [GNDL_189] | A4 | — |  |
| GNDL_266 | P4 | A | [GNDL_190] | A4 | — |  |
| GNDL_267 | P4 | B | [GNDL_386] | B4 | — |  |
| GNDL_268 | P4 | B | [GNDL_387] | B4 | — |  |
| GNDL_269 | P4 | B | [GNDL_388] | B4 | — |  |
| GNDL_270 | P4 | B | [GNDL_389] | B4 | — |  |
| GNDL_271 | P4 | B | [GNDL_390] | B4 | — |  |
| GNDL_272 | P4 | B | [GNDL_391] | B4 | — |  |
| GNDL_273 | P4 | B | [GNDL_392] | B4 | — |  |
| GNDL_274 | P4 | B | [GNDL_393] | B4 | — |  |
| GNDL_275 | P4 | B | [GNDL_394] | B4 | — |  |
| GNDL_276 | P4 | B | [GNDL_395] | B4 | — |  |
| GNDL_277 | P4 | B | [GNDL_396] | B4 | — |  |
| GNDL_278 | P4 | B | [GNDL_397] | B4 | — |  |
| GNDL_279 | P4 | B | [GNDL_398] | B4 | — |  |
| GNDL_291 | P5 | A | [GNDL_191] | A5 | — |  |
| GNDL_292 | P5 | A | [GNDL_192] | A5 | — |  |
| GNDL_293 | P5 | A | [GNDL_193] | A5 | — |  |
| GNDL_294 | P5 | A | [GNDL_194] | A5 | — |  |
| GNDL_295 | P5 | A | [GNDL_195] | A5 | — |  |
| GNDL_296 | P5 | A | [GNDL_196] | A5 | — |  |
| GNDL_297 | P5 | A | [GNDL_197] | A5 | — |  |
| GNDL_298 | P5 | A | [GNDL_198] | A5 | — |  |
| GNDL_299 | P5 | A | [GNDL_199] | A5 | — |  |
| GNDL_300 | P5 | A | [GNDL_200] | A5 | — |  |
| GNDL_301 | P5 | A | [GNDL_201] | A5 | — |  |
| GNDL_302 | P5 | A | [GNDL_202] | A5 | — |  |
| GNDL_303 | P5 | A | [GNDL_203] | A5 | — |  |
| GNDL_304 | P5 | A | [GNDL_204] | A5 | — |  |
| GNDL_305 | P5 | A | [GNDL_205] | A5 | — |  |
| GNDL_306 | P5 | A | [GNDL_206] | A5 | — |  |
| GNDL_307 | P5 | A | [GNDL_207] | A5 | — |  |
| GNDL_308 | P5 | A | [GNDL_208] | A5 | — |  |
| GNDL_309 | P5 | A | [GNDL_209] | A5 | — |  |
| GNDL_310 | P5 | A | [GNDL_210] | A5 | — |  |
| GNDL_311 | P5 | A | [GNDL_211] | A5 | — |  |
| GNDL_312 | P5 | A | [GNDL_212] | A5 | — |  |
| GNDL_313 | P5 | A | [GNDL_213] | A5 | — |  |
| GNDL_314 | P5 | A | [GNDL_214] | A5 | — |  |
| GNDL_315 | P5 | A | [GNDL_215] | A5 | — |  |
| GNDL_316 | P5 | A | [GNDL_216] | A5 | — |  |
| GNDL_317 | P5 | A | [GNDL_217] | A5 | — |  |
| GNDL_318 | P5 | A | [GNDL_218] | A5 | — |  |
| GNDL_319 | P5 | A | [GNDL_219] | A5 | — |  |
| GNDL_320 | P5 | A | [GNDL_220] | A5 | — |  |
| GNDL_321 | P5 | A | [GNDL_221] | A5 | — |  |
| GNDL_322 | P5 | A | [GNDL_222] | A5 | — |  |
| GNDL_323 | P5 | A | [GNDL_223] | A5 | — |  |
| GNDL_324 | P5 | A | [GNDL_224] | A5 | — |  |
| GNDL_325 | P5 | A | [GNDL_225] | A5 | — |  |
| GNDL_326 | P5 | B | [GNDL_399] | B5 | — |  |
| GNDL_327 | P5 | B | [GNDL_400] | B5 | — |  |
| GNDL_328 | P5 | B | [GNDL_401] | B5 | — |  |
| GNDL_329 | P5 | B | [GNDL_402] | B5 | — |  |
| GNDL_330 | P5 | B | [GNDL_403] | B5 | — |  |
| GNDL_331 | P5 | B | [GNDL_404] | B5 | — |  |
| GNDL_332 | P5 | B | [GNDL_405] | B5 | — |  |
| GNDL_333 | P5 | B | [GNDL_406] | B5 | — |  |
| GNDL_334 | P5 | B | [GNDL_407] | B5 | — |  |
| GNDL_335 | P5 | B | [GNDL_408] | B5 | — |  |
| GNDL_336 | P5 | B | [GNDL_409] | B5 | — |  |
| GNDL_337 | P5 | B | [GNDL_410] | B5 | — |  |
| GNDL_338 | P5 | B | [GNDL_411] | B5 | — |  |
| GNDL_339 | P5 | B | [GNDL_412] | B5 | — |  |
| GNDL_340 | P5 | B | [GNDL_413] | B5 | — |  |
| GNDL_351 | P6 | A | [GNDL_226] | A6 | — |  |
| GNDL_352 | P6 | A | [GNDL_227] | A6 | — |  |
| GNDL_353 | P6 | A | [GNDL_228] | A6 | — |  |
| GNDL_354 | P6 | A | [GNDL_229] | A6 | — |  |
| GNDL_355 | P6 | A | [GNDL_230] | A6 | — |  |
| GNDL_356 | P6 | A | [GNDL_231] | A6 | — |  |
| GNDL_357 | P6 | A | [GNDL_232] | A6 | — |  |
| GNDL_358 | P6 | A | [GNDL_233] | A6 | — |  |
| GNDL_359 | P6 | A | [GNDL_234] | A6 | — |  |
| GNDL_360 | P6 | A | [GNDL_235] | A6 | — |  |
| GNDL_361 | P6 | A | [GNDL_236] | A6 | — |  |
| GNDL_362 | P6 | A | [GNDL_237] | A6 | — |  |
| GNDL_363 | P6 | A | [GNDL_238] | A6 | — |  |
| GNDL_364 | P6 | A | [GNDL_239] | A6 | — |  |
| GNDL_365 | P6 | A | [GNDL_240] | A6 | — |  |
| GNDL_366 | P6 | A | [GNDL_241] | A6 | — |  |
| GNDL_367 | P6 | A | [GNDL_242] | A6 | — |  |
| GNDL_368 | P6 | A | [GNDL_243] | A6 | — |  |
| GNDL_369 | P6 | A | [GNDL_244] | A6 | — |  |
| GNDL_370 | P6 | A | [GNDL_245] | A6 | — |  |
| GNDL_371 | P6 | A | [GNDL_246] | A6 | — |  |
| GNDL_372 | P6 | A | [GNDL_247] | A6 | — |  |
| GNDL_373 | P6 | A | [GNDL_248] | A6 | — |  |
| GNDL_374 | P6 | A | [GNDL_249] | A6 | — |  |
| GNDL_375 | P6 | A | [GNDL_250] | A6 | — | Sửa trạng thái phủ (GA duyệt) |
| GNDL_376 | P6 | A | [GNDL_251] | A6 | — |  |
| GNDL_377 | P6 | A | [GNDL_252] | A6 | — |  |
| GNDL_378 | P6 | A | [GNDL_253] | A6 | — |  |
| GNDL_379 | P6 | A | [GNDL_254] | A6 | — |  |
| GNDL_380 | P6 | A | [GNDL_255] | A6 | — |  |
| GNDL_381 | P6 | A | [GNDL_256] | A6 | — |  |
| GNDL_382 | P6 | A | [GNDL_257] | A6 | — |  |
| GNDL_383 | P6 | A | [GNDL_258] | A6 | — |  |
| GNDL_384 | P6 | A | [GNDL_259] | A6 | — |  |
| GNDL_385 | P6 | A | [GNDL_260] | A6 | — |  |
| GNDL_386 | P6 | A | [GNDL_261] | A6 | — |  |
| GNDL_387 | P6 | A | [GNDL_262] | A6 | — |  |
| GNDL_388 | P6 | A | [GNDL_263] | A6 | — |  |
| GNDL_389 | P6 | A | [GNDL_264] | A6 | — |  |
| GNDL_390 | P6 | A | [GNDL_265] | A6 | — |  |
| GNDL_391 | P6 | A | [GNDL_266] | A6 | — |  |
| GNDL_392 | P6 | B | [GNDL_414] | B6 | — |  |
| GNDL_393 | P6 | B | [GNDL_415] | B6 | — |  |
| GNDL_394 | P6 | B | [GNDL_416] | B6 | — |  |
| GNDL_395 | P6 | B | [GNDL_417] | B6 | — |  |
| GNDL_396 | P6 | B | [GNDL_418] | B6 | — |  |
| GNDL_397 | P6 | B | [GNDL_419] | B6 | — |  |
| GNDL_398 | P6 | B | [GNDL_420] | B6 | — |  |
| GNDL_399 | P6 | B | [GNDL_421] | B6 | — |  |
| GNDL_400 | P6 | B | [GNDL_422] | B6 | — |  |
| GNDL_401 | P6 | B | [GNDL_423] | B6 | — |  |
| GNDL_402 | P6 | B | [GNDL_424] | B6 | — |  |
| GNDL_403 | P6 | B | [GNDL_425] | B6 | — |  |
| GNDL_404 | P6 | B | [GNDL_426] | B6 | — |  |
| GNDL_405 | P6 | B | [GNDL_427] | B6 | — |  |
| GNDL_421 | P7 | A | [GNDL_267] | A7 | — |  |
| GNDL_422 | P7 | A | [GNDL_268] | A7 | — |  |
| GNDL_423 | P7 | A | [GNDL_269] | A7 | — |  |
| GNDL_424 | P7 | A | [GNDL_270] | A7 | — |  |
| GNDL_425 | P7 | A | [GNDL_271] | A7 | — |  |
| GNDL_426 | P7 | A | [GNDL_272] | A7 | — |  |
| GNDL_427 | P7 | A | [GNDL_273] | A7 | — |  |
| GNDL_428 | P7 | A | [GNDL_274] | A7 | — |  |
| GNDL_429 | P7 | A | [GNDL_275] | A7 | — |  |
| GNDL_430 | P7 | A | [GNDL_276] | A7 | — |  |
| GNDL_431 | P7 | A | [GNDL_277] | A7 | — |  |
| GNDL_432 | P7 | A | [GNDL_278] | A7 | — |  |
| GNDL_433 | P7 | A | [GNDL_279] | A7 | — |  |
| GNDL_434 | P7 | A | [GNDL_280] | A7 | — |  |
| GNDL_435 | P7 | A | [GNDL_281] | A7 | — |  |
| GNDL_436 | P7 | A | [GNDL_282] | A7 | — |  |
| GNDL_437 | P7 | A | [GNDL_283] | A7 | — |  |
| GNDL_438 | P7 | A | [GNDL_284] | A7 | — |  |
| GNDL_439 | P7 | A | [GNDL_285] | A7 | — |  |
| GNDL_440 | P7 | A | [GNDL_286] | A7 | — |  |
| GNDL_441 | P7 | A | [GNDL_287] | A7 | — |  |
| GNDL_442 | P7 | A | [GNDL_288] | A7 | — |  |
| GNDL_443 | P7 | A | [GNDL_289] | A7 | — |  |
| GNDL_444 | P7 | A | [GNDL_290] | A7 | — |  |
| GNDL_445 | P7 | A | [GNDL_291] | A7 | — |  |
| GNDL_446 | P7 | A | [GNDL_292] | A7 | — |  |
| GNDL_447 | P7 | A | [GNDL_293] | A7 | — |  |
| GNDL_448 | P7 | A | [GNDL_294] | A7 | — |  |
| GNDL_449 | P7 | A | [GNDL_295] | A7 | — |  |
| GNDL_450 | P7 | A | [GNDL_296] | A7 | — |  |
| GNDL_451 | P7 | A | [GNDL_297] | A7 | — |  |
| GNDL_452 | P7 | A | [GNDL_298] | A7 | — |  |
| GNDL_453 | P7 | A | [GNDL_299] | A7 | — |  |
| GNDL_454 | P7 | A | [GNDL_300] | A7 | — |  |
| GNDL_455 | P7 | A | [GNDL_301] | A7 | — |  |
| GNDL_456 | P7 | B | [GNDL_428] | B7 | — |  |
| GNDL_457 | P7 | B | [GNDL_429] | B7 | — |  |
| GNDL_458 | P7 | B | [GNDL_430] | B7 | — |  |
| GNDL_459 | P7 | B | [GNDL_431] | B7 | — |  |
| GNDL_460 | P7 | B | [GNDL_432] | B7 | — |  |
| GNDL_461 | P7 | B | [GNDL_433] | B7 | — |  |
| GNDL_462 | P7 | B | [GNDL_434] | B7 | — |  |
| GNDL_463 | P7 | B | [GNDL_435] | B7 | — |  |
| GNDL_464 | P7 | B | [GNDL_436] | B7 | — |  |
| GNDL_465 | P7 | B | [GNDL_437] | B7 | — |  |
| GNDL_466 | P7 | B | [GNDL_438] | B7 | — |  |
| GNDL_467 | P7 | B | [GNDL_439] | B7 | — |  |
| GNDL_468 | P7 | B | [GNDL_440] | B7 | — |  |
| GNDL_469 | P7 | B | [GNDL_441] | B7 | — |  |
| GNDL_470 | P7 | B | [GNDL_442] | B7 | — |  |
| GNDL_471 | P7 | B | [GNDL_443] | B7 | — |  |
| GNDL_472 | P7 | B | [GNDL_444] | B7 | — |  |
| GNDL_473 | P7 | B | [GNDL_445] | B7 | — |  |
| GNDL_474 | P7 | B | [GNDL_446] | B7 | — |  |
| GNDL_475 | P7 | B | [GNDL_447] | B7 | — |  |
| GNDL_476 | P7 | B | [GNDL_448] | B7 | — |  |
| GNDL_477 | P7 | B | [GNDL_449] | B7 | — |  |
| GNDL_486 | P8 | A | [GNDL_302] | A8 | — |  |
| GNDL_487 | P8 | A | [GNDL_303] | A8 | — |  |
| GNDL_488 | P8 | A | [GNDL_304] | A8 | — |  |
| GNDL_489 | P8 | A | [GNDL_305] | A8 | — |  |
| GNDL_490 | P8 | A | [GNDL_306] | A8 | — |  |
| GNDL_491 | P8 | A | [GNDL_307] | A8 | — |  |
| GNDL_492 | P8 | A | [GNDL_308] | A8 | — |  |
| GNDL_493 | P8 | A | [GNDL_309] | A8 | — |  |
| GNDL_494 | P8 | A | [GNDL_310] | A8 | — | Note thêm liên kết Q-41 |
| GNDL_495 | P8 | A | [GNDL_311] | A8 | — |  |
| GNDL_496 | P8 | A | [GNDL_312] | A8 | — |  |
| GNDL_497 | P8 | A | [GNDL_313] | A8 | — |  |
| GNDL_498 | P8 | A | [GNDL_314] | A8 | — |  |
| GNDL_499 | P8 | A | [GNDL_316] | A8 | — |  |
| GNDL_500 | P8 | A | [GNDL_317] | A8 | — |  |
| GNDL_501 | P8 | A | [GNDL_318] | A8 | — |  |
| GNDL_502 | P8 | A | [GNDL_319] | A8 | — |  |
| GNDL_503 | P8 | A | [GNDL_320] | A8 | — |  |
| GNDL_504 | P8 | A | [GNDL_321] | A8 | — |  |
| GNDL_505 | P8 | A | [GNDL_322] | A8 | — |  |
| GNDL_506 | P8 | A | [GNDL_323] | A8 | — |  |
| GNDL_507 | P8 | A | [GNDL_324] | A8 | — |  |
| GNDL_508 | P8 | A | [GNDL_325] | A8 | — |  |
| GNDL_509 | P8 | A | [GNDL_326] | A8 | — |  |
| GNDL_510 | P8 | A | [GNDL_327] | A8 | — |  |
| GNDL_511 | P8 | A | [GNDL_328] | A8 | — |  |
| GNDL_512 | P8 | A | [GNDL_329] | A8 | — |  |
| GNDL_513 | P8 | A | [GNDL_330] | A8 | — |  |
| GNDL_514 | P8 | A | [GNDL_331] | A8 | — |  |
| GNDL_515 | P8 | A | [GNDL_332] | A8 | — |  |
| GNDL_516 | P8 | A | [GNDL_333] | A8 | — |  |
| GNDL_517 | P8 | A | [GNDL_334] | A8 | — |  |
| GNDL_518 | P8 | A | [GNDL_336] | A8 | — |  |
| GNDL_519 | P8 | A | [GNDL_337] | A8 | — |  |
| GNDL_520 | P8 | A | [GNDL_338] | A8 | — |  |
| GNDL_521 | P8 | A | [GNDL_339] | A8 | — |  |
| GNDL_522 | P8 | A | [GNDL_340] | A8 | — |  |
| GNDL_523 | P8 | A | [GNDL_341] | A8 | — |  |
| GNDL_524 | P8 | A | [GNDL_342] | A8 | — |  |
| GNDL_525 | P8 | B | [GNDL_450] | B8 | — |  |
| GNDL_526 | P8 | B | [GNDL_451] | B8 | — |  |
| GNDL_527 | P8 | B | [GNDL_452] | B8 | — |  |
| GNDL_528 | P8 | B | [GNDL_453] | B8 | — |  |
| GNDL_529 | P8 | B | [GNDL_454] | B8 | — |  |
| GNDL_530 | P8 | B | [GNDL_455] | B8 | — |  |
| GNDL_531 | P8 | B | [GNDL_456] | B8 | — |  |
| GNDL_532 | P8 | B | [GNDL_457] | B8 | — |  |
| GNDL_533 | P8 | B | [GNDL_458] | B8 | — |  |
| GNDL_534 | P8 | B | [GNDL_459] | B8 | — |  |
| GNDL_535 | P8 | B | [GNDL_460] | B8 | — |  |
| GNDL_536 | P8 | B | [GNDL_461] | B8 | — |  |
| GNDL_537 | P8 | B | [GNDL_462] | B8 | — |  |
| GNDL_538 | P8 | B | [GNDL_463] | B8 | — |  |
| GNDL_539 | P8 | B | [GNDL_464] | B8 | — |  |
| GNDL_540 | P8 | B | [GNDL_465] | B8 | — |  |
| GNDL_541 | P8 | B | [GNDL_466] | B8 | — |  |
| GNDL_542 | P8 | B | [GNDL_467] | B8 | — |  |
| GNDL_543 | P8 | B | [GNDL_468] | B8 | — |  |
| GNDL_544 | P8 | A | [GNDL_315] | A8 | — | Case bổ sung bước gộp (quyết định Hồng 17/11) |
| GNDL_545 | P8 | A | [GNDL_335] | A8 | — | Case bổ sung bước gộp (quyết định Hồng 17/11) |
| GNDL_546 | P8 | B | [GNDL_469] | B8 | — | Case bổ sung bước gộp (quyết định Hồng 17/11) |
| GNDL_551 | P8 | B | [GNDL_470] | B8 | — |  |
| GNDL_552 | P8 | B | [GNDL_471] | B8 | — |  |
| GNDL_553 | P8 | B | [GNDL_472] | B8 | — |  |
| GNDL_554 | P8 | B | [GNDL_473] | B8 | — |  |
| GNDL_555 | P8 | B | [GNDL_474] | B8 | — |  |
| GNDL_556 | P8 | B | [GNDL_475] | B8 | — |  |
| GNDL_557 | P8 | B | [GNDL_476] | B8 | — |  |
| GNDL_558 | P8 | B | [GNDL_477] | B8 | — |  |
| GNDL_559 | P8 | B | [GNDL_478] | B8 | — |  |
| GNDL_560 | P8 | B | [GNDL_479] | B8 | — |  |
| GNDL_561 | P8 | B | [GNDL_480] | B8 | — |  |
| GNDL_562 | P8 | B | [GNDL_481] | B8 | — |  |
| GNDL_563 | P8 | B | [GNDL_482] | B8 | — |  |
| GNDL_564 | P8 | B | [GNDL_483] | B8 | — |  |
| — (bổ sung sau review 18/11) | — | A | [GNDL_484] | A1 | — | Edge AC3: "8 giờ sáng mai" gửi 23:45 ngày cuối tháng; đặt sau [GNDL_007] |
| — (bổ sung sau review 18/11) | — | A | [GNDL_485] | A4 | — | Edge AC29: menu "…" đổi "Tạm dừng" ↔ "Chạy tiếp" trên dòng G4; đặt cuối nhóm AC29 |
| — (bổ sung sau review 18/11) | — | A | [GNDL_486] | A5 | — | Edge AC38: "Đã chạy [ngày giờ]" khi máy UTC+9; đặt cuối nhóm AC38 |
