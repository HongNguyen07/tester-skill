# ID-MAP — GONI-US3: ID part cũ → ID file gộp

> Bước gộp Phase 3 /qa-orchestrator ngày 17/11/2026 (qa-test-case-writer) + **loop 1** cùng ngày theo `wiki/qa/reviews/REVIEW-GONI-US3.md` (89/100 pass; Hồng chọn "sửa hết rồi re-review"). File gộp: `wiki/qa/test-cases/GONI-US3.md` (chưa commit nên loop 1 đánh số lại liên tục toàn file). File part giữ nguyên làm nguồn (ID cũ chỉ có nghĩa trong file part). Định dạng ID `[GNLS_NNN]` 3 chữ số, liên tục cả file, nhóm B tiếp số sau nhóm A, charter / PS cuối.

Cột **ID loop 0** (ghi `L0·nnn`) = ID `[GNLS_nnn]` trong bản gộp đầu tiên (365 case, đã qua review); cột **ID cuối** = ID hiện hành sau loop 1. Mọi tham chiếu trong REVIEW-GONI-US3.md dùng ID loop 0.

Tổng: 371 dòng part → 367 case (nhóm A 233, nhóm B 134). Gộp / bỏ do trùng: 6. Chuyển nhóm B → A: 19 (6 ở bước gộp + 13 ở loop 1). Case mới loop 1: 2.

## Loop 1 (17/11/2026, theo review)

| Mục review | Thay đổi | Case (ID loop 0 → ID cuối) |
| --- | --- | --- |
| MF-1 (i) | Vế phụ BR7 / BR8 có chữ trong spec (`US3:70`, `:71`) lên nhóm A, Trace BR7 / BR8 + GA-10, Expected thành tiêu chí pass, giữ hard gate data-integrity | L0·269 → [GNLS_124], L0·270 → [GNLS_125], L0·272 → [GNLS_126], L0·276 → [GNLS_149], L0·277 → [GNLS_150], L0·278 → [GNLS_151] |
| MF-1 (i) | BR13 (`US3:76`): case assert đúng câu BR13 lên nhóm A (group BR13 cuối mục A6), Trace BR13; phần không suy ra được giữ `Chờ Q-15` / `Chờ Q-45` | L0·297 → [GNLS_202], L0·298 → [GNLS_203], L0·299 → [GNLS_204], L0·300 → [GNLS_205], L0·301 → [GNLS_206], L0·302 → [GNLS_207], L0·303 → [GNLS_208] |
| MF-1 (i) | BR13 giữ nhóm B (thuần ĐO & GHI / Chờ: nơi lưu công tắc, quyền bị tắt sau khi bật, push) | L0·304 → [GNLS_306], L0·305 → [GNLS_307], L0·306 → [GNLS_308], L0·307 → [GNLS_309], L0·308 → [GNLS_310], L0·309 → [GNLS_311] |
| MF-1 | Ảnh / tệp người dùng gửi (không có trong BR7, Q-17 a) giữ nhóm B | L0·271 → [GNLS_282] |
| SF-1 | Thêm 2 case nhóm B Edge cho Q-38: chạm ngoài / Back (Android) khi hộp thoại xoá một / xoá toàn bộ đang mở | mới → [GNLS_288], [GNLS_289] |
| SF-2 | Purpose bỏ vế "không đưa về Cài đặt" | L0·149 → [GNLS_155] |
| SF-4 / SF-5 | Nhãn ma trận BR7 / BR8 (gồm vế phụ ở A), BR13 "Phủ một phần"; AC8, AC24, AC41 (Chia sẻ) ghi phủ mức "mở đúng đích" | — |
| SF-6 | Không thêm case Negative nhóm A (không có căn cứ spec / GA); lý do ghi ở Thống kê | — |
| NIT-1 | Trace bỏ mã màn E2 / E8 | L0·046 → [GNLS_046], L0·061 → [GNLS_061] |
| NIT-2 | Trace nhóm B thêm "(liên quan)" (trừ `N/A — QA bổ sung`) | toàn nhóm B |
| NIT-3 | "log proxy" chuyển từ Expected sang Note (Evidence, không phải tiêu chí pass) | L0·041 → [GNLS_041], L0·048 → [GNLS_048] |
| SF-3 | TP-GONI-US3 đã được qa-test-planner cập nhật sau loop 1 (writer không sửa plan) | — |

## Gộp / bỏ do trùng (bước gộp)

| ID cũ (part) | Gộp vào (ID loop 0 → ID cuối) | Lý do |
| --- | --- | --- |
| GNLS_141 (P2) | L0·210 → [GNLS_223] (GNLS_617 cũ) | Trùng ý với ca P7 hiển thị an toàn kết quả tìm (tiêu đề chứa ký tự như thẻ markup hiển thị như chữ, từ khoá in đậm đúng chỗ — bước 3). Quyết định Hồng 17/11: P2 141–143 trùng P7 616–619 → giữ bản P7. |
| GNLS_142 (P2) | L0·210 → [GNLS_223] (GNLS_617 cũ) | Trùng ý với cùng ca P7 (trích đoạn nội dung chứa ký tự như thẻ markup hiển thị như chữ; vế nội dung phụ thuộc Q-02 / GA-02 như bản P7). Quyết định Hồng 17/11. |
| GNLS_143 (P2) | L0·211 → [GNLS_224] (GNLS_618 cũ) | Trùng ý với ca P7 gõ ký tự đặc biệt vào ô tìm (từ khoá hiển thị như chữ ở "N kết quả cho …" / "Không có kết quả cho …"). Biến thể dấu chấm + dấu sao, dấu ngoặc đơn mở + chữ "a" của bản P2 ghi vào Note ca giữ lại. Quyết định Hồng 17/11. |
| GNLS_606 (P7) | L0·148 → [GNLS_154] (GNLS_348 cũ) | Trùng ý với ca P4 "Xoá toàn bộ của tài khoản A không ảnh hưởng dữ liệu tài khoản B" (cùng 2 tài khoản, cùng kiểm menu + link + Lịch đã đặt của B). BRIEF: giữ P4 (ca P4 chuyển lên nhóm A theo quyết định Hồng 17/11). Bước đối chứng link của B trước xoá chuyển vào bước 1 ca giữ lại. |
| GNLS_613 (P7) | L0·121 → [GNLS_121] (GNLS_308 cũ) | Trùng ý với ca P4 "Sau xoá A1: link chia sẻ đã thu hồi, người mở không đăng nhập không thấy nội dung" (cùng kênh trình duyệt ẩn danh, cùng kỳ vọng không lộ nội dung). BRIEF: link ẩn danh thuộc P4, giữ P4. Phần riêng của P7 (mở lại sau 1 phút — GA-21; đối chứng link hoạt động trước xoá) đã chuyển vào ca giữ lại (thêm bước 4 + Precondition). Đo độ trễ chi tiết vẫn ở ca P7 640. |
| GNLS_614 (P7) | L0·143 → [GNLS_146] (GNLS_328 cũ) | Trùng ý với ca P4 "Sau xoá toàn bộ: mọi link chia sẻ đã thu hồi" (cùng kênh ẩn danh, cùng kỳ vọng). BRIEF: giữ P4. Bước đối chứng link hoạt động trước xoá của P7 chuyển vào Precondition ca giữ lại. |

## Cặp trùng một phần — giữ cả hai (không bỏ)

| Case (ID cuối) | Lý do giữ |
| --- | --- |
| GNLS_306 (P4) → [GNLS_119] · GNLS_632 (P7) → [GNLS_332] | P4 kiểm máy thứ hai sau khi mở lại app trong chuỗi cascade (chỉ menu); P7 là ca đồng bộ riêng (BR1 vế sync, nhóm B): máy kia đóng / mở lại menu **và tìm kiếm** không ra cuộc đã xoá. Không trùng hoàn toàn. |
| GNLS_347 (P4) → [GNLS_153] · GNLS_633 (P7) → [GNLS_333] · GNLS_637 (P7) → [GNLS_337] | 347: xoá **toàn bộ** khi máy kia đang mở một cuộc, gõ dở rồi gửi. 633: xoá toàn bộ, máy kia ở menu → về màn trống + hạn mức / SĐT giữ nguyên. 637: xoá **một** cuộc đang mở ở máy kia rồi gửi / đổi tên. Khác tác nhân / bề mặt → giữ cả ba. |
| GNLS_139 (P2) → [GNLS_266] · nhóm đồng bộ P7 ([GNLS_328]–[GNLS_339]) | 139 là bấm **kết quả tìm cũ** (màn E2 đang mở) của cuộc vừa bị xoá ở máy khác; nhóm đồng bộ P7 không có ca nào xuất phát từ màn kết quả tìm. Không trùng → giữ. |

## Chuyển nhóm B → nhóm A

| ID cũ | ID loop 0 | ID cuối | Trace BR mới | Đợt |
| --- | --- | --- | --- | --- |
| GNLS_336 (P4) | L0·127 | [GNLS_130] | BR7 · AC33 · GA-10 | bước gộp (quyết định Hồng 17/11) |
| GNLS_339 (P4) | L0·130 | [GNLS_133] | BR7 · AC34 · GA-10 | bước gộp (quyết định Hồng 17/11) |
| GNLS_346 (P4) | L0·146 | [GNLS_152] | BR8 · AC43 · GA-10 | bước gộp (quyết định Hồng 17/11) |
| GNLS_347 (P4) | L0·147 | [GNLS_153] | BR8 · AC43 · GA-10 | bước gộp (quyết định Hồng 17/11) |
| GNLS_348 (P4) | L0·148 | [GNLS_154] | BR8 · AC43 · GA-12 · GA-10 · BR1 | bước gộp (quyết định Hồng 17/11) |
| GNLS_349 (P4) | L0·149 | [GNLS_155] | BR8 · AC43 · GA-10 | bước gộp (quyết định Hồng 17/11) |
| GNLS_332 (P4) | L0·269 | [GNLS_124] | BR7 · GA-10 | loop 1 (review MF-1) |
| GNLS_333 (P4) | L0·270 | [GNLS_125] | BR7 · GA-10 | loop 1 (review MF-1) |
| GNLS_335 (P4) | L0·272 | [GNLS_126] | BR7 · AC33 · GA-10 | loop 1 (review MF-1) |
| GNLS_341 (P4) | L0·276 | [GNLS_149] | BR8 · GA-10 | loop 1 (review MF-1) |
| GNLS_342 (P4) | L0·277 | [GNLS_150] | BR8 · BR12 · GA-10 | loop 1 (review MF-1) |
| GNLS_343 (P4) | L0·278 | [GNLS_151] | BR8 · GA-10 | loop 1 (review MF-1) |
| GNLS_519 (P6) | L0·297 | [GNLS_202] | BR13 | loop 1 (review MF-1) |
| GNLS_520 (P6) | L0·298 | [GNLS_203] | BR13 | loop 1 (review MF-1) |
| GNLS_521 (P6) | L0·299 | [GNLS_204] | BR13 | loop 1 (review MF-1) |
| GNLS_522 (P6) | L0·300 | [GNLS_205] | BR13 | loop 1 (review MF-1) |
| GNLS_523 (P6) | L0·301 | [GNLS_206] | BR13 | loop 1 (review MF-1) |
| GNLS_524 (P6) | L0·302 | [GNLS_207] | BR13 | loop 1 (review MF-1) |
| GNLS_525 (P6) | L0·303 | [GNLS_208] | BR13 | loop 1 (review MF-1) |

Expected các case chuyển nhóm được viết lại thành tiêu chí pass (bất biến, vi phạm = Critical); phần ĐO & GHI cũ chuyển thành `Chờ Q-nn` hoặc ghi ở Evidence (Note). P2 GNLS_141–143 thuộc diện chuyển lên A nhưng trùng P7 616–618 → gộp vào bản P7.

## Mã Q / GA tạm → chính thức

Q-P1-01 → Q-30 · Q-P1-02 → Q-31 · Q-P2-01 → Q-32 · Q-P2-02 → Q-33 · Q-P2-03 → Q-34 · Q-P3-01 → Q-35 · Q-P3-02 → Q-36 · Q-P3-03 → Q-37 · Q-P4-01 → Q-38 · Q-P4-02 + Q-P7-01 → Q-39 · Q-P5-01 → Q-40 · Q-P5-02 → Q-41 · Q-P5-03 → Q-42 · Q-P5-04 → Q-43 · Q-P6-01 → Q-44 · Q-P6-02 → Q-45 · Q-P7-02 → Q-46 · Q-P7-03 → Q-47.

GA-P4-01 → GA-17 · GA-P5-01 → GA-18 · GA-P6-01 → GA-19 · GA-P6-02 → GA-20 · GA-P7-01 → GA-21 · GA-P7-02 → GA-22.

## Bảng ánh xạ đầy đủ

| ID cũ | Part | Nhóm cũ | ID loop 0 | ID cuối | Nhóm cuối | Mục | Ghi chú |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GNLS_001 | P1 | A | L0·001 | [GNLS_001] | A | A1 |  |
| GNLS_002 | P1 | A | L0·002 | [GNLS_002] | A | A1 |  |
| GNLS_003 | P1 | A | L0·003 | [GNLS_003] | A | A1 |  |
| GNLS_004 | P1 | A | L0·004 | [GNLS_004] | A | A1 |  |
| GNLS_005 | P1 | A | L0·005 | [GNLS_005] | A | A1 |  |
| GNLS_006 | P1 | A | L0·006 | [GNLS_006] | A | A1 |  |
| GNLS_007 | P1 | A | L0·007 | [GNLS_007] | A | A1 |  |
| GNLS_008 | P1 | A | L0·008 | [GNLS_008] | A | A1 |  |
| GNLS_009 | P1 | A | L0·009 | [GNLS_009] | A | A1 |  |
| GNLS_010 | P1 | A | L0·010 | [GNLS_010] | A | A1 |  |
| GNLS_011 | P1 | A | L0·011 | [GNLS_011] | A | A1 |  |
| GNLS_012 | P1 | A | L0·012 | [GNLS_012] | A | A1 |  |
| GNLS_013 | P1 | A | L0·013 | [GNLS_013] | A | A1 |  |
| GNLS_014 | P1 | A | L0·014 | [GNLS_014] | A | A1 |  |
| GNLS_015 | P1 | A | L0·015 | [GNLS_015] | A | A1 |  |
| GNLS_016 | P1 | A | L0·016 | [GNLS_016] | A | A1 |  |
| GNLS_017 | P1 | A | L0·017 | [GNLS_017] | A | A1 |  |
| GNLS_018 | P1 | A | L0·018 | [GNLS_018] | A | A1 |  |
| GNLS_019 | P1 | A | L0·019 | [GNLS_019] | A | A1 |  |
| GNLS_020 | P1 | A | L0·020 | [GNLS_020] | A | A1 |  |
| GNLS_021 | P1 | A | L0·021 | [GNLS_021] | A | A1 |  |
| GNLS_022 | P1 | A | L0·022 | [GNLS_022] | A | A1 |  |
| GNLS_023 | P1 | A | L0·023 | [GNLS_023] | A | A1 |  |
| GNLS_024 | P1 | A | L0·024 | [GNLS_024] | A | A1 |  |
| GNLS_025 | P1 | A | L0·025 | [GNLS_025] | A | A1 |  |
| GNLS_026 | P1 | A | L0·026 | [GNLS_026] | A | A1 |  |
| GNLS_027 | P1 | A | L0·027 | [GNLS_027] | A | A1 |  |
| GNLS_028 | P1 | A | L0·028 | [GNLS_028] | A | A1 |  |
| GNLS_029 | P1 | A | L0·029 | [GNLS_029] | A | A1 |  |
| GNLS_030 | P1 | A | L0·030 | [GNLS_030] | A | A1 |  |
| GNLS_031 | P1 | A | L0·031 | [GNLS_031] | A | A1 |  |
| GNLS_032 | P1 | A | L0·032 | [GNLS_032] | A | A1 |  |
| GNLS_033 | P1 | A | L0·033 | [GNLS_033] | A | A1 |  |
| GNLS_034 | P1 | A | L0·034 | [GNLS_034] | A | A1 |  |
| GNLS_035 | P1 | A | L0·035 | [GNLS_035] | A | A1 |  |
| GNLS_036 | P1 | A | L0·036 | [GNLS_036] | A | A1 |  |
| GNLS_037 | P1 | A | L0·037 | [GNLS_037] | A | A1 |  |
| GNLS_038 | P1 | A | L0·038 | [GNLS_038] | A | A1 |  |
| GNLS_039 | P1 | A | L0·039 | [GNLS_039] | A | A1 |  |
| GNLS_040 | P1 | B | L0·221 | [GNLS_234] | B | B1 |  |
| GNLS_041 | P1 | B | L0·222 | [GNLS_235] | B | B1 |  |
| GNLS_042 | P1 | B | L0·223 | [GNLS_236] | B | B1 |  |
| GNLS_043 | P1 | B | L0·224 | [GNLS_237] | B | B1 |  |
| GNLS_044 | P1 | B | L0·225 | [GNLS_238] | B | B1 |  |
| GNLS_045 | P1 | B | L0·226 | [GNLS_239] | B | B1 |  |
| GNLS_046 | P1 | B | L0·227 | [GNLS_240] | B | B1 |  |
| GNLS_047 | P1 | B | L0·228 | [GNLS_241] | B | B1 |  |
| GNLS_048 | P1 | B | L0·229 | [GNLS_242] | B | B1 |  |
| GNLS_049 | P1 | B | L0·230 | [GNLS_243] | B | B1 |  |
| GNLS_050 | P1 | B | L0·231 | [GNLS_244] | B | B1 |  |
| GNLS_051 | P1 | B | L0·232 | [GNLS_245] | B | B1 |  |
| GNLS_052 | P1 | B | L0·233 | [GNLS_246] | B | B1 |  |
| GNLS_053 | P1 | B | L0·234 | [GNLS_247] | B | B1 |  |
| GNLS_054 | P1 | B | L0·235 | [GNLS_248] | B | B1 |  |
| GNLS_055 | P1 | B | L0·236 | [GNLS_249] | B | B1 |  |
| GNLS_056 | P1 | B | L0·237 | [GNLS_250] | B | B1 |  |
| GNLS_057 | P1 | B | L0·238 | [GNLS_251] | B | B1 |  |
| GNLS_058 | P1 | B | L0·239 | [GNLS_252] | B | B1 |  |
| GNLS_059 | P1 | B | L0·240 | [GNLS_253] | B | B1 |  |
| GNLS_060 | P1 | B | L0·241 | [GNLS_254] | B | B1 |  |
| GNLS_100 | P2 | A | L0·040 | [GNLS_040] | A | A2 |  |
| GNLS_101 | P2 | A | L0·041 | [GNLS_041] | A | A2 |  |
| GNLS_102 | P2 | A | L0·042 | [GNLS_042] | A | A2 |  |
| GNLS_103 | P2 | A | L0·043 | [GNLS_043] | A | A2 |  |
| GNLS_104 | P2 | A | L0·044 | [GNLS_044] | A | A2 |  |
| GNLS_105 | P2 | A | L0·045 | [GNLS_045] | A | A2 |  |
| GNLS_106 | P2 | A | L0·046 | [GNLS_046] | A | A2 |  |
| GNLS_107 | P2 | A | L0·047 | [GNLS_047] | A | A2 |  |
| GNLS_108 | P2 | A | L0·048 | [GNLS_048] | A | A2 |  |
| GNLS_109 | P2 | A | L0·049 | [GNLS_049] | A | A2 |  |
| GNLS_110 | P2 | A | L0·050 | [GNLS_050] | A | A2 |  |
| GNLS_111 | P2 | A | L0·051 | [GNLS_051] | A | A2 |  |
| GNLS_112 | P2 | A | L0·052 | [GNLS_052] | A | A2 |  |
| GNLS_113 | P2 | A | L0·053 | [GNLS_053] | A | A2 |  |
| GNLS_114 | P2 | A | L0·054 | [GNLS_054] | A | A2 |  |
| GNLS_115 | P2 | A | L0·055 | [GNLS_055] | A | A2 |  |
| GNLS_116 | P2 | A | L0·056 | [GNLS_056] | A | A2 |  |
| GNLS_117 | P2 | A | L0·057 | [GNLS_057] | A | A2 |  |
| GNLS_118 | P2 | A | L0·058 | [GNLS_058] | A | A2 |  |
| GNLS_119 | P2 | A | L0·059 | [GNLS_059] | A | A2 |  |
| GNLS_120 | P2 | A | L0·060 | [GNLS_060] | A | A2 |  |
| GNLS_121 | P2 | A | L0·061 | [GNLS_061] | A | A2 |  |
| GNLS_122 | P2 | A | L0·062 | [GNLS_062] | A | A2 |  |
| GNLS_123 | P2 | A | L0·063 | [GNLS_063] | A | A2 |  |
| GNLS_124 | P2 | A | L0·064 | [GNLS_064] | A | A2 |  |
| GNLS_125 | P2 | A | L0·065 | [GNLS_065] | A | A2 |  |
| GNLS_126 | P2 | A | L0·066 | [GNLS_066] | A | A2 |  |
| GNLS_127 | P2 | A | L0·067 | [GNLS_067] | A | A2 |  |
| GNLS_128 | P2 | B | L0·242 | [GNLS_255] | B | B2 |  |
| GNLS_129 | P2 | B | L0·243 | [GNLS_256] | B | B2 |  |
| GNLS_130 | P2 | B | L0·244 | [GNLS_257] | B | B2 |  |
| GNLS_131 | P2 | B | L0·245 | [GNLS_258] | B | B2 |  |
| GNLS_132 | P2 | B | L0·246 | [GNLS_259] | B | B2 |  |
| GNLS_133 | P2 | B | L0·247 | [GNLS_260] | B | B2 |  |
| GNLS_134 | P2 | B | L0·248 | [GNLS_261] | B | B2 |  |
| GNLS_135 | P2 | B | L0·249 | [GNLS_262] | B | B2 |  |
| GNLS_136 | P2 | B | L0·250 | [GNLS_263] | B | B2 |  |
| GNLS_137 | P2 | B | L0·251 | [GNLS_264] | B | B2 |  |
| GNLS_138 | P2 | B | L0·252 | [GNLS_265] | B | B2 |  |
| GNLS_139 | P2 | B | L0·253 | [GNLS_266] | B | B2 |  |
| GNLS_140 | P2 | B | L0·254 | [GNLS_267] | B | B2 |  |
| GNLS_141 | P2 | B | L0·210 | [GNLS_223] | — | — | Gộp vào case giữ lại (bỏ dòng) |
| GNLS_142 | P2 | B | L0·210 | [GNLS_223] | — | — | Gộp vào case giữ lại (bỏ dòng) |
| GNLS_143 | P2 | B | L0·211 | [GNLS_224] | — | — | Gộp vào case giữ lại (bỏ dòng) |
| GNLS_144 | P2 | B | L0·255 | [GNLS_268] | B | B2 |  |
| GNLS_145 | P2 | B | L0·256 | [GNLS_269] | B | B2 |  |
| GNLS_200 | P3 | A | L0·068 | [GNLS_068] | A | A3 |  |
| GNLS_201 | P3 | A | L0·069 | [GNLS_069] | A | A3 |  |
| GNLS_202 | P3 | A | L0·070 | [GNLS_070] | A | A3 |  |
| GNLS_203 | P3 | A | L0·071 | [GNLS_071] | A | A3 |  |
| GNLS_204 | P3 | A | L0·072 | [GNLS_072] | A | A3 |  |
| GNLS_205 | P3 | A | L0·073 | [GNLS_073] | A | A3 |  |
| GNLS_206 | P3 | A | L0·074 | [GNLS_074] | A | A3 |  |
| GNLS_207 | P3 | A | L0·075 | [GNLS_075] | A | A3 |  |
| GNLS_208 | P3 | A | L0·076 | [GNLS_076] | A | A3 |  |
| GNLS_209 | P3 | A | L0·077 | [GNLS_077] | A | A3 |  |
| GNLS_210 | P3 | A | L0·078 | [GNLS_078] | A | A3 |  |
| GNLS_211 | P3 | A | L0·079 | [GNLS_079] | A | A3 |  |
| GNLS_212 | P3 | A | L0·080 | [GNLS_080] | A | A3 |  |
| GNLS_213 | P3 | A | L0·081 | [GNLS_081] | A | A3 |  |
| GNLS_214 | P3 | A | L0·082 | [GNLS_082] | A | A3 |  |
| GNLS_215 | P3 | A | L0·083 | [GNLS_083] | A | A3 |  |
| GNLS_216 | P3 | A | L0·084 | [GNLS_084] | A | A3 |  |
| GNLS_217 | P3 | A | L0·085 | [GNLS_085] | A | A3 |  |
| GNLS_218 | P3 | A | L0·086 | [GNLS_086] | A | A3 |  |
| GNLS_219 | P3 | A | L0·087 | [GNLS_087] | A | A3 |  |
| GNLS_220 | P3 | A | L0·088 | [GNLS_088] | A | A3 |  |
| GNLS_221 | P3 | A | L0·089 | [GNLS_089] | A | A3 |  |
| GNLS_222 | P3 | A | L0·090 | [GNLS_090] | A | A3 |  |
| GNLS_223 | P3 | A | L0·091 | [GNLS_091] | A | A3 |  |
| GNLS_224 | P3 | A | L0·092 | [GNLS_092] | A | A3 |  |
| GNLS_225 | P3 | A | L0·093 | [GNLS_093] | A | A3 |  |
| GNLS_226 | P3 | A | L0·094 | [GNLS_094] | A | A3 |  |
| GNLS_227 | P3 | A | L0·095 | [GNLS_095] | A | A3 |  |
| GNLS_228 | P3 | A | L0·096 | [GNLS_096] | A | A3 |  |
| GNLS_229 | P3 | A | L0·097 | [GNLS_097] | A | A3 |  |
| GNLS_230 | P3 | A | L0·098 | [GNLS_098] | A | A3 |  |
| GNLS_231 | P3 | A | L0·099 | [GNLS_099] | A | A3 |  |
| GNLS_232 | P3 | A | L0·100 | [GNLS_100] | A | A3 |  |
| GNLS_233 | P3 | A | L0·101 | [GNLS_101] | A | A3 |  |
| GNLS_234 | P3 | A | L0·102 | [GNLS_102] | A | A3 |  |
| GNLS_235 | P3 | A | L0·103 | [GNLS_103] | A | A3 |  |
| GNLS_236 | P3 | A | L0·104 | [GNLS_104] | A | A3 |  |
| GNLS_237 | P3 | A | L0·105 | [GNLS_105] | A | A3 |  |
| GNLS_238 | P3 | A | L0·106 | [GNLS_106] | A | A3 |  |
| GNLS_239 | P3 | A | L0·107 | [GNLS_107] | A | A3 |  |
| GNLS_240 | P3 | A | L0·108 | [GNLS_108] | A | A3 |  |
| GNLS_241 | P3 | A | L0·109 | [GNLS_109] | A | A3 |  |
| GNLS_242 | P3 | A | L0·110 | [GNLS_110] | A | A3 |  |
| GNLS_243 | P3 | A | L0·111 | [GNLS_111] | A | A3 |  |
| GNLS_244 | P3 | A | L0·112 | [GNLS_112] | A | A3 |  |
| GNLS_245 | P3 | B | L0·257 | [GNLS_270] | B | B3 |  |
| GNLS_246 | P3 | B | L0·258 | [GNLS_271] | B | B3 |  |
| GNLS_247 | P3 | B | L0·259 | [GNLS_272] | B | B3 |  |
| GNLS_248 | P3 | B | L0·260 | [GNLS_273] | B | B3 |  |
| GNLS_249 | P3 | B | L0·261 | [GNLS_274] | B | B3 |  |
| GNLS_250 | P3 | B | L0·262 | [GNLS_275] | B | B3 |  |
| GNLS_251 | P3 | B | L0·263 | [GNLS_276] | B | B3 |  |
| GNLS_252 | P3 | B | L0·264 | [GNLS_277] | B | B3 |  |
| GNLS_253 | P3 | B | L0·265 | [GNLS_278] | B | B3 |  |
| GNLS_254 | P3 | B | L0·266 | [GNLS_279] | B | B3 |  |
| GNLS_255 | P3 | B | L0·267 | [GNLS_280] | B | B3 |  |
| GNLS_300 | P4 | A | L0·113 | [GNLS_113] | A | A4 |  |
| GNLS_301 | P4 | A | L0·114 | [GNLS_114] | A | A4 |  |
| GNLS_302 | P4 | A | L0·115 | [GNLS_115] | A | A4 |  |
| GNLS_303 | P4 | A | L0·116 | [GNLS_116] | A | A4 |  |
| GNLS_304 | P4 | A | L0·117 | [GNLS_117] | A | A4 |  |
| GNLS_305 | P4 | A | L0·118 | [GNLS_118] | A | A4 |  |
| GNLS_306 | P4 | A | L0·119 | [GNLS_119] | A | A4 |  |
| GNLS_307 | P4 | A | L0·120 | [GNLS_120] | A | A4 |  |
| GNLS_308 | P4 | A | L0·121 | [GNLS_121] | A | A4 |  |
| GNLS_309 | P4 | A | L0·122 | [GNLS_122] | A | A4 |  |
| GNLS_310 | P4 | A | L0·123 | [GNLS_123] | A | A4 |  |
| GNLS_311 | P4 | A | L0·124 | [GNLS_127] | A | A4 |  |
| GNLS_312 | P4 | A | L0·125 | [GNLS_128] | A | A4 |  |
| GNLS_313 | P4 | A | L0·126 | [GNLS_129] | A | A4 |  |
| GNLS_314 | P4 | A | L0·128 | [GNLS_131] | A | A4 |  |
| GNLS_315 | P4 | A | L0·129 | [GNLS_132] | A | A4 |  |
| GNLS_316 | P4 | A | L0·131 | [GNLS_134] | A | A4 |  |
| GNLS_317 | P4 | A | L0·132 | [GNLS_135] | A | A4 |  |
| GNLS_318 | P4 | A | L0·133 | [GNLS_136] | A | A4 |  |
| GNLS_319 | P4 | A | L0·134 | [GNLS_137] | A | A4 |  |
| GNLS_320 | P4 | A | L0·135 | [GNLS_138] | A | A4 |  |
| GNLS_321 | P4 | A | L0·136 | [GNLS_139] | A | A4 |  |
| GNLS_322 | P4 | A | L0·137 | [GNLS_140] | A | A4 |  |
| GNLS_323 | P4 | A | L0·138 | [GNLS_141] | A | A4 |  |
| GNLS_324 | P4 | A | L0·139 | [GNLS_142] | A | A4 |  |
| GNLS_325 | P4 | A | L0·140 | [GNLS_143] | A | A4 |  |
| GNLS_326 | P4 | A | L0·141 | [GNLS_144] | A | A4 |  |
| GNLS_327 | P4 | A | L0·142 | [GNLS_145] | A | A4 |  |
| GNLS_328 | P4 | A | L0·143 | [GNLS_146] | A | A4 |  |
| GNLS_329 | P4 | A | L0·144 | [GNLS_147] | A | A4 |  |
| GNLS_330 | P4 | A | L0·145 | [GNLS_148] | A | A4 |  |
| GNLS_331 | P4 | B | L0·268 | [GNLS_281] | B | B4 |  |
| GNLS_332 | P4 | B | L0·269 | [GNLS_124] | A | A4 | Chuyển B → A (loop 1) |
| GNLS_333 | P4 | B | L0·270 | [GNLS_125] | A | A4 | Chuyển B → A (loop 1) |
| GNLS_334 | P4 | B | L0·271 | [GNLS_282] | B | B4 |  |
| GNLS_335 | P4 | B | L0·272 | [GNLS_126] | A | A4 | Chuyển B → A (loop 1) |
| GNLS_336 | P4 | B | L0·127 | [GNLS_130] | A | A4 | Chuyển B → A |
| GNLS_337 | P4 | B | L0·273 | [GNLS_283] | B | B4 |  |
| GNLS_338 | P4 | B | L0·274 | [GNLS_284] | B | B4 |  |
| GNLS_339 | P4 | B | L0·130 | [GNLS_133] | A | A4 | Chuyển B → A |
| GNLS_340 | P4 | B | L0·275 | [GNLS_285] | B | B4 |  |
| GNLS_341 | P4 | B | L0·276 | [GNLS_149] | A | A4 | Chuyển B → A (loop 1) |
| GNLS_342 | P4 | B | L0·277 | [GNLS_150] | A | A4 | Chuyển B → A (loop 1) |
| GNLS_343 | P4 | B | L0·278 | [GNLS_151] | A | A4 | Chuyển B → A (loop 1) |
| GNLS_344 | P4 | B | L0·279 | [GNLS_286] | B | B4 |  |
| GNLS_345 | P4 | B | L0·280 | [GNLS_287] | B | B4 |  |
| GNLS_346 | P4 | B | L0·146 | [GNLS_152] | A | A4 | Chuyển B → A |
| GNLS_347 | P4 | B | L0·147 | [GNLS_153] | A | A4 | Chuyển B → A |
| GNLS_348 | P4 | B | L0·148 | [GNLS_154] | A | A4 | Chuyển B → A |
| GNLS_349 | P4 | B | L0·149 | [GNLS_155] | A | A4 | Chuyển B → A |
| GNLS_400 | P5 | A | L0·150 | [GNLS_156] | A | A5 |  |
| GNLS_401 | P5 | A | L0·151 | [GNLS_157] | A | A5 |  |
| GNLS_402 | P5 | A | L0·152 | [GNLS_158] | A | A5 |  |
| GNLS_403 | P5 | A | L0·153 | [GNLS_159] | A | A5 |  |
| GNLS_404 | P5 | A | L0·154 | [GNLS_160] | A | A5 |  |
| GNLS_405 | P5 | A | L0·155 | [GNLS_161] | A | A5 |  |
| GNLS_406 | P5 | A | L0·156 | [GNLS_162] | A | A5 |  |
| GNLS_407 | P5 | A | L0·157 | [GNLS_163] | A | A5 |  |
| GNLS_408 | P5 | A | L0·158 | [GNLS_164] | A | A5 |  |
| GNLS_409 | P5 | A | L0·159 | [GNLS_165] | A | A5 |  |
| GNLS_410 | P5 | A | L0·160 | [GNLS_166] | A | A5 |  |
| GNLS_411 | P5 | A | L0·161 | [GNLS_167] | A | A5 |  |
| GNLS_412 | P5 | A | L0·162 | [GNLS_168] | A | A5 |  |
| GNLS_413 | P5 | A | L0·163 | [GNLS_169] | A | A5 |  |
| GNLS_414 | P5 | A | L0·164 | [GNLS_170] | A | A5 |  |
| GNLS_415 | P5 | A | L0·165 | [GNLS_171] | A | A5 |  |
| GNLS_416 | P5 | A | L0·166 | [GNLS_172] | A | A5 |  |
| GNLS_417 | P5 | A | L0·167 | [GNLS_173] | A | A5 |  |
| GNLS_418 | P5 | A | L0·168 | [GNLS_174] | A | A5 |  |
| GNLS_419 | P5 | A | L0·169 | [GNLS_175] | A | A5 |  |
| GNLS_420 | P5 | A | L0·170 | [GNLS_176] | A | A5 |  |
| GNLS_421 | P5 | A | L0·171 | [GNLS_177] | A | A5 |  |
| GNLS_422 | P5 | A | L0·172 | [GNLS_178] | A | A5 |  |
| GNLS_423 | P5 | A | L0·173 | [GNLS_179] | A | A5 |  |
| GNLS_424 | P5 | A | L0·174 | [GNLS_180] | A | A5 |  |
| GNLS_425 | P5 | A | L0·175 | [GNLS_181] | A | A5 |  |
| GNLS_426 | P5 | A | L0·176 | [GNLS_182] | A | A5 |  |
| GNLS_427 | P5 | B | L0·281 | [GNLS_290] | B | B5 |  |
| GNLS_428 | P5 | B | L0·282 | [GNLS_291] | B | B5 |  |
| GNLS_429 | P5 | B | L0·283 | [GNLS_292] | B | B5 |  |
| GNLS_430 | P5 | B | L0·284 | [GNLS_293] | B | B5 |  |
| GNLS_431 | P5 | B | L0·285 | [GNLS_294] | B | B5 |  |
| GNLS_432 | P5 | B | L0·286 | [GNLS_295] | B | B5 |  |
| GNLS_433 | P5 | B | L0·287 | [GNLS_296] | B | B5 |  |
| GNLS_434 | P5 | B | L0·288 | [GNLS_297] | B | B5 |  |
| GNLS_435 | P5 | B | L0·289 | [GNLS_298] | B | B5 |  |
| GNLS_436 | P5 | B | L0·290 | [GNLS_299] | B | B5 |  |
| GNLS_437 | P5 | B | L0·291 | [GNLS_300] | B | B5 |  |
| GNLS_438 | P5 | B | L0·292 | [GNLS_301] | B | B5 |  |
| GNLS_439 | P5 | B | L0·293 | [GNLS_302] | B | B5 |  |
| GNLS_440 | P5 | B | L0·294 | [GNLS_303] | B | B5 |  |
| GNLS_441 | P5 | B | L0·295 | [GNLS_304] | B | B5 |  |
| GNLS_442 | P5 | B | L0·296 | [GNLS_305] | B | B5 |  |
| GNLS_500 | P6 | A | L0·177 | [GNLS_183] | A | A6 |  |
| GNLS_501 | P6 | A | L0·178 | [GNLS_184] | A | A6 |  |
| GNLS_502 | P6 | A | L0·179 | [GNLS_185] | A | A6 |  |
| GNLS_503 | P6 | A | L0·180 | [GNLS_186] | A | A6 |  |
| GNLS_504 | P6 | A | L0·181 | [GNLS_187] | A | A6 |  |
| GNLS_505 | P6 | A | L0·182 | [GNLS_188] | A | A6 |  |
| GNLS_506 | P6 | A | L0·183 | [GNLS_189] | A | A6 |  |
| GNLS_507 | P6 | A | L0·184 | [GNLS_190] | A | A6 |  |
| GNLS_508 | P6 | A | L0·185 | [GNLS_191] | A | A6 |  |
| GNLS_509 | P6 | A | L0·186 | [GNLS_192] | A | A6 |  |
| GNLS_510 | P6 | A | L0·187 | [GNLS_193] | A | A6 |  |
| GNLS_511 | P6 | A | L0·188 | [GNLS_194] | A | A6 |  |
| GNLS_512 | P6 | A | L0·189 | [GNLS_195] | A | A6 |  |
| GNLS_513 | P6 | A | L0·190 | [GNLS_196] | A | A6 |  |
| GNLS_514 | P6 | A | L0·191 | [GNLS_197] | A | A6 |  |
| GNLS_515 | P6 | A | L0·192 | [GNLS_198] | A | A6 |  |
| GNLS_516 | P6 | A | L0·193 | [GNLS_199] | A | A6 |  |
| GNLS_517 | P6 | A | L0·194 | [GNLS_200] | A | A6 |  |
| GNLS_518 | P6 | A | L0·195 | [GNLS_201] | A | A6 |  |
| GNLS_519 | P6 | B | L0·297 | [GNLS_202] | A | A6 | Chuyển B → A (loop 1) |
| GNLS_520 | P6 | B | L0·298 | [GNLS_203] | A | A6 | Chuyển B → A (loop 1) |
| GNLS_521 | P6 | B | L0·299 | [GNLS_204] | A | A6 | Chuyển B → A (loop 1) |
| GNLS_522 | P6 | B | L0·300 | [GNLS_205] | A | A6 | Chuyển B → A (loop 1) |
| GNLS_523 | P6 | B | L0·301 | [GNLS_206] | A | A6 | Chuyển B → A (loop 1) |
| GNLS_524 | P6 | B | L0·302 | [GNLS_207] | A | A6 | Chuyển B → A (loop 1) |
| GNLS_525 | P6 | B | L0·303 | [GNLS_208] | A | A6 | Chuyển B → A (loop 1) |
| GNLS_526 | P6 | B | L0·304 | [GNLS_306] | B | B6 |  |
| GNLS_527 | P6 | B | L0·305 | [GNLS_307] | B | B6 |  |
| GNLS_528 | P6 | B | L0·306 | [GNLS_308] | B | B6 |  |
| GNLS_529 | P6 | B | L0·307 | [GNLS_309] | B | B6 |  |
| GNLS_530 | P6 | B | L0·308 | [GNLS_310] | B | B6 |  |
| GNLS_531 | P6 | B | L0·309 | [GNLS_311] | B | B6 |  |
| GNLS_532 | P6 | B | L0·310 | [GNLS_312] | B | B6 |  |
| GNLS_533 | P6 | B | L0·311 | [GNLS_313] | B | B6 |  |
| GNLS_534 | P6 | B | L0·312 | [GNLS_314] | B | B6 |  |
| GNLS_535 | P6 | B | L0·313 | [GNLS_315] | B | B6 |  |
| GNLS_536 | P6 | B | L0·314 | [GNLS_316] | B | B6 |  |
| GNLS_537 | P6 | B | L0·315 | [GNLS_317] | B | B6 |  |
| GNLS_538 | P6 | B | L0·316 | [GNLS_318] | B | B6 |  |
| GNLS_539 | P6 | B | L0·317 | [GNLS_319] | B | B6 |  |
| GNLS_540 | P6 | B | L0·318 | [GNLS_320] | B | B6 |  |
| GNLS_541 | P6 | B | L0·319 | [GNLS_321] | B | B6 |  |
| GNLS_542 | P6 | B | L0·320 | [GNLS_322] | B | B6 |  |
| GNLS_543 | P6 | B | L0·321 | [GNLS_323] | B | B6 |  |
| GNLS_544 | P6 | B | L0·322 | [GNLS_324] | B | B6 |  |
| GNLS_545 | P6 | B | L0·323 | [GNLS_325] | B | B6 |  |
| GNLS_546 | P6 | B | L0·324 | [GNLS_326] | B | B6 |  |
| GNLS_547 | P6 | B | L0·325 | [GNLS_327] | B | B6 |  |
| GNLS_600 | P7 | A | L0·196 | [GNLS_209] | A | A7 |  |
| GNLS_601 | P7 | A | L0·197 | [GNLS_210] | A | A7 |  |
| GNLS_602 | P7 | A | L0·198 | [GNLS_211] | A | A7 |  |
| GNLS_603 | P7 | A | L0·199 | [GNLS_212] | A | A7 |  |
| GNLS_604 | P7 | A | L0·200 | [GNLS_213] | A | A7 |  |
| GNLS_605 | P7 | A | L0·201 | [GNLS_214] | A | A7 |  |
| GNLS_606 | P7 | A | L0·148 | [GNLS_154] | — | — | Gộp vào case giữ lại (bỏ dòng) |
| GNLS_607 | P7 | A | L0·202 | [GNLS_215] | A | A7 |  |
| GNLS_608 | P7 | A | L0·203 | [GNLS_216] | A | A7 |  |
| GNLS_609 | P7 | A | L0·204 | [GNLS_217] | A | A7 |  |
| GNLS_610 | P7 | A | L0·205 | [GNLS_218] | A | A7 |  |
| GNLS_611 | P7 | A | L0·206 | [GNLS_219] | A | A7 |  |
| GNLS_612 | P7 | A | L0·207 | [GNLS_220] | A | A7 |  |
| GNLS_613 | P7 | A | L0·121 | [GNLS_121] | — | — | Gộp vào case giữ lại (bỏ dòng) |
| GNLS_614 | P7 | A | L0·143 | [GNLS_146] | — | — | Gộp vào case giữ lại (bỏ dòng) |
| GNLS_615 | P7 | A | L0·208 | [GNLS_221] | A | A7 |  |
| GNLS_616 | P7 | A | L0·209 | [GNLS_222] | A | A7 |  |
| GNLS_617 | P7 | A | L0·210 | [GNLS_223] | A | A7 |  |
| GNLS_618 | P7 | A | L0·211 | [GNLS_224] | A | A7 |  |
| GNLS_619 | P7 | A | L0·212 | [GNLS_225] | A | A7 |  |
| GNLS_620 | P7 | A | L0·213 | [GNLS_226] | A | A7 |  |
| GNLS_621 | P7 | A | L0·214 | [GNLS_227] | A | A7 |  |
| GNLS_622 | P7 | A | L0·215 | [GNLS_228] | A | A7 |  |
| GNLS_623 | P7 | A | L0·216 | [GNLS_229] | A | A7 |  |
| GNLS_624 | P7 | A | L0·217 | [GNLS_230] | A | A7 |  |
| GNLS_625 | P7 | A | L0·218 | [GNLS_231] | A | A7 |  |
| GNLS_626 | P7 | A | L0·219 | [GNLS_232] | A | A7 |  |
| GNLS_627 | P7 | A | L0·220 | [GNLS_233] | A | A7 |  |
| GNLS_628 | P7 | B | L0·326 | [GNLS_328] | B | B7 |  |
| GNLS_629 | P7 | B | L0·327 | [GNLS_329] | B | B7 |  |
| GNLS_630 | P7 | B | L0·328 | [GNLS_330] | B | B7 |  |
| GNLS_631 | P7 | B | L0·329 | [GNLS_331] | B | B7 |  |
| GNLS_632 | P7 | B | L0·330 | [GNLS_332] | B | B7 |  |
| GNLS_633 | P7 | B | L0·331 | [GNLS_333] | B | B7 |  |
| GNLS_634 | P7 | B | L0·332 | [GNLS_334] | B | B7 |  |
| GNLS_635 | P7 | B | L0·333 | [GNLS_335] | B | B7 |  |
| GNLS_636 | P7 | B | L0·334 | [GNLS_336] | B | B7 |  |
| GNLS_637 | P7 | B | L0·335 | [GNLS_337] | B | B7 |  |
| GNLS_638 | P7 | B | L0·336 | [GNLS_338] | B | B7 |  |
| GNLS_639 | P7 | B | L0·337 | [GNLS_339] | B | B7 |  |
| GNLS_640 | P7 | B | L0·338 | [GNLS_340] | B | B7 |  |
| GNLS_641 | P7 | B | L0·339 | [GNLS_341] | B | B7 |  |
| GNLS_642 | P7 | B | L0·340 | [GNLS_342] | B | B7 |  |
| GNLS_643 | P7 | B | L0·341 | [GNLS_343] | B | B7 |  |
| GNLS_644 | P7 | B | L0·342 | [GNLS_344] | B | B7 |  |
| GNLS_645 | P7 | B | L0·343 | [GNLS_345] | B | B7 |  |
| GNLS_646 | P7 | B | L0·344 | [GNLS_346] | B | B7 |  |
| GNLS_647 | P7 | B | L0·345 | [GNLS_347] | B | B7 |  |
| GNLS_648 | P7 | B | L0·346 | [GNLS_348] | B | B7 |  |
| GNLS_649 | P7 | B | L0·347 | [GNLS_349] | B | B7 |  |
| GNLS_650 | P7 | B | L0·348 | [GNLS_350] | B | B7 |  |
| GNLS_651 | P7 | B | L0·349 | [GNLS_351] | B | B7 |  |
| GNLS_652 | P7 | B | L0·350 | [GNLS_352] | B | B7 |  |
| GNLS_653 | P7 | B | L0·351 | [GNLS_353] | B | B7 |  |
| GNLS_654 | P7 | B | L0·352 | [GNLS_354] | B | B8 |  |
| GNLS_655 | P7 | B | L0·353 | [GNLS_355] | B | B8 |  |
| GNLS_656 | P7 | B | L0·354 | [GNLS_356] | B | B8 |  |
| GNLS_657 | P7 | B | L0·355 | [GNLS_357] | B | B8 |  |
| GNLS_658 | P7 | B | L0·356 | [GNLS_358] | B | B8 |  |
| GNLS_659 | P7 | B | L0·357 | [GNLS_359] | B | B8 |  |
| GNLS_660 | P7 | B | L0·358 | [GNLS_360] | B | B8 |  |
| GNLS_661 | P7 | B | L0·359 | [GNLS_361] | B | B8 |  |
| GNLS_662 | P7 | B | L0·360 | [GNLS_362] | B | B8 |  |
| GNLS_663 | P7 | B | L0·361 | [GNLS_363] | B | B8 |  |
| GNLS_664 | P7 | B | L0·362 | [GNLS_364] | B | B8 |  |
| GNLS_665 | P7 | B | L0·363 | [GNLS_365] | B | B8 |  |
| GNLS_666 | P7 | B | L0·364 | [GNLS_366] | B | B8 |  |
| GNLS_667 | P7 | B | L0·365 | [GNLS_367] | B | B8 |  |
| — | mới loop 1 | — | — | [GNLS_288] | B | B4 | Thêm mới loop 1 (review SF-1) |
| — | mới loop 1 | — | — | [GNLS_289] | B | B4 | Thêm mới loop 1 (review SF-1) |
