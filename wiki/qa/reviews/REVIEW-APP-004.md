# REVIEW-APP-004 (GNLK) — Design review (loop 0)

- Phạm vi: `wiki/qa/test-plans/TP-APP-004.md` (449 dòng) + `wiki/qa/test-cases/APP-004.md` (169 case = A 135 / B 34, mã GNLK, đã gộp 4 part) + `wiki/qa/intake/INTAKE-APP-004.md`. Nguồn: `tailieu/outline-2026-12-24/[APP-004] Ghi nhận link giới thiệu.md` (`P004:`, v1.2, 611 dòng); tham chiếu chỉ đọc `[ADM-010] Thời gian ghi nhận link.md` (`A010:`), `[APP-002] Thanh toán lần đầu.md` (`P002:`).
- Mode: design · shift-left · loopIteration 0 · hard gate `security-test` + `cross-service-e2e` + `data-integrity` · reviewer: qa-reviewer · 2026-12-24 · read-only (không sửa TP / INTAKE / case). Chuẩn chấm: brief `OUTLINE-2412/_brief-orchestrator.md` §6 (shift-left, GA-01…14 đã duyệt, GA-03 thay Q-02, GA-07 phủ một phần Q-12, a11y ≤ 4, hook viết vẫn viết, thiếu hook = Blocked môi trường), skill `qa-test-case-writing`, `wiki/SCORING.md` (kể cả quy tắc acCoverage 18/12, HB-064).
- Kết quả: **gate pass, total 94.00**; 0 block (critical / high); **2 major** (should-fix, không loop-back); 13 minor.

## 1. Score

```yaml
score:
  antiHallucination:
    faithfulness: 5     # ① 135/135 case A trace mã gốc có thật (QT, NL, AC-01…38, TT, UI, PQ, KL, TP-01, HN, TK, PRE/POST/QH, LP2-x) + GA đã duyệt; 0 no-such-ac, 0 template-violation, 0 out-of-spec ở nhóm A (34 case B đều "Loại: QA bổ sung" + ĐO & GHI / ❓ / Chờ)
    attribution: 5      # ② 135/135 case A có `Evidence:` + `Ưu tiên`; 34/34 case B có "KHÔNG tính phủ"; mọi finding dưới đây gắn file:dòng
    contradiction: 5    # ⑤ 0 Expected trái nguồn; 0 lệch Thống kê / ma trận / E-xx ↔ thực đếm; vế mơ hồ đều Chờ Q, ❓ có hậu quả ghi rõ, hoặc ĐO & GHI
    subtotal: 15
  quality:
    acCoverage: 5       # 38/38 AC có ≥ 1 case nhóm A không Chờ; 0 AC bị loại khỏi mẫu số — headline = đếm nghiêm = 100%
    caseCompleteness: 4 # mỗi AC có case, đủ Happy / Edge / Error ở các họ chính; trừ: 13 AC chỉ có 1 case Happy (AC-01/02/07/09/11/12/16/21/22/28/29/31/33), 8 case ❓ Q-25 chưa gắn nhãn giả định
    defectQuality: n/a  # design
    automationStability: n/a  # chưa cấu hình automation
  total: 94.00          # 40*(15/15) + 60*(4.5/5) = 40.00 + 54.00
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger   # nên vá M-1, M-2 + minor cơ học trước Round; không loop-back
```

- **Headline (SCORING 18/12) = 94.00; "nghiêm" = 94.00** — không AC nào chỉ có case Chờ nên hai số trùng nhau.
- Độ nhạy (không phải điểm chính thức): 3 AC mà case A duy nhất là ❓ Q-25 (AC-25 [011][085], AC-27 [089], AC-30 [094]); nếu coi là chưa phủ thì 35/38 = 92.1% → acCoverage 4 → total 88.00 (vẫn ≥ 85). Cả hai kịch bản đều pass.
- Ghi chú gate: không critical / high; ⑤ = 5; không finding thiếu evidence; total ≥ 85 → pass.
  - `security-test`: [113]–[119] (PII nhóm A/B, SEC-1/2), [120]–[122] AC-38 (E-10 + [ĐC-GẮN]), [123], [125] — đủ, đều có bước đối chứng.
  - `data-integrity`: [048]–[054], [055], [067], [079], [088], [121], [123], [128]–[131] — đủ.
  - `cross-service-e2e`: [043][044] Google / Apple, [081]–[091] APP-002, [083] E-15 (thay mặc định), [099][111] Job — đủ.

## 2. Kiểm máy / đối chiếu nguồn

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 169 hàng `[GNLK_nnn]` liên tục 001–169, A 001–135 / B 136–169, mọi hàng đủ 15 ô; Round 1/2/3 = `Todo` 169/169; Error Code / Date / Tester trống; Expected đánh số theo bước cho 169/169 và số bước nào cũng có trong Steps; 0 "ĐO & GHI" ở nhóm A; nhóm B 34/34 có "Loại: QA bổ sung" + "KHÔNG tính phủ"; a11y đúng 4 ([158]–[161]); Category 49 Positive / 38 Negative / 56 Edge / 12 UI / 12 Security / 2 Performance khớp Thống kê (`:323-385`) từng part |
| Trace → nguồn | 0 Trace rỗng; mọi mã nằm trong tập hợp lệ; [135] Trace "— · LP2-2 · …" là dạng hợp lệ; GA nhắc trong chữ đều có ở Trace (0 vi phạm) |
| Thống kê / ma trận / E-xx | Đếm lại từ cột "Chặn thực thi": E-01…E-16 khớp bảng Thống kê và TP §3.2 (`TP:57-94`) tuyệt đối (lần đầu script lệch E-08 / E-11 / E-14 là lỗi regex của reviewer — cắt ở dấu "(" — đã sửa, khớp 100%); 148 hàng ma trận khớp cột Trace; 119 phủ + 7 một phần / 127 mã chính khớp `:300` (xem mục 4) |
| Chờ Q | Đúng 13: Q-01 [038][039][040], Q-03 [024][025][026], Q-12 [065][090][091], Q-16 [072][073][074], Q-15 [130]; 13/13 có `Chờ Q-nn` trong Expected + ❓ + "KHÔNG tính phủ" |
| Trích dẫn | Chữ trong Expected đều khớp `P004:` trừ: câu banner thay seed (tên R-nn), `"−‹p›% giới thiệu"` ([081][083][084][086][087], lấy từ `P002:121`) và dải số n = 0 ([098][100][104]) — xem m-7 |
| Đối chứng dương | Gần như mọi case Negative / Security có [ĐC-GHI] / [ĐC-GẮN] / [ĐC-BÁO] / [ĐC-QUYỀN-LỢI] / [ĐC-PII] / [ĐC-JOB] hoặc bước tương phản trong case (khớp TP §3.9, `TP:260-271`); các case bị heuristic từ khoá báo ([016] [022] [025] [108] [110] [117] [122] [124]…) đã đọc tay: đều có đối chứng hoặc là false positive |
| Seed / định danh | NEW-S dùng 100 giá trị riêng (S091 trống; TP nói 101 — m-4), NEW-E 12, NEW-G 6, NEW-A 3; tái dùng có ghi: S092 ([120][121][123]), S079 ([088][155]); tái dùng không ghi: NEW-E001 ([003] → [023]) — m-5 |

## 3. acCoverage — minh bạch (HB-064)

- AC-01…38: 38/38 có ≥ 1 case nhóm A **không Chờ** → **0 AC bị loại khỏi mẫu số**. Headline = đếm nghiêm = 38/38 = 100% → 5.
- AC chỉ có case A ở trạng thái ❓ (không Chờ): AC-25, AC-27, AC-30 (do Q-25). Độ nhạy: 35/38 = 92.1% → 4 → total 88.00.
- Case Chờ (13) không tính phủ và không nằm trong tử số; mọi AC liên quan Q-01, Q-03, Q-12, Q-16, Q-15 đều còn ít nhất một case A không Chờ (đã kiểm từng AC bằng script, không AC nào bị loại).

## 4. Phủ 128 mã — 7 mã một phần + HN-01 + QT-10

| Mã | Tình trạng | Có phủ thêm được ở nhóm A không? |
| --- | --- | --- |
| QT-06 | Một phần: Q-24 không kiểm được từ ngoài, [065] Chờ Q-12 | Không — phụ thuộc Q-12 (Chờ) và hook ngoài tầm black-box |
| QT-15 | Một phần: vế Nhập mã Q-12 | Không — GA-07 đã phủ phần suy ra được ([090][091] vẫn Chờ) |
| QT-18 / NL-02 | Một phần: Q-03 | Không — vế đối chiếu gói đang Chờ ([024]–[026]) |
| KL-06 | Một phần: Q-01 | Không — 10H vs QT-08 (`P004:254` vs `:409`) là mâu thuẫn nguồn |
| HN-02 | Một phần, nhóm B [136][137] | Không — "≥ 8 ngày" không thể khẳng định như requirement khi nguồn chỉ nói "có thể" |
| TK-02 | Một phần: Q-15 [130] | Không — chữ nguồn `P004:541` mơ hồ |
| HN-01 | Chỉ nhóm B [162][163] | Không — nguồn chỉ là thông tin tham khảo; đúng với nguyên tắc "vế không có AC → nhóm A khi khẳng định đúng chữ spec" (chữ spec không khẳng định hành vi kiểm được) |
| QT-10 | Không có case | Đúng — TP đã chuyển sang ADM-010 (`A010:`), ngoài phạm vi APP-004 |

Kết luận: không còn khoảng trống phủ có thể xử lý thêm ở nhóm A. QH-05 là mã phụ phủ một phần, cùng lý do.

## 5. Must-fix

Không có.

## 6. Major (should-fix, không loop-back)

**M-1. Khung S2 quá tải (TP `:105` vs bộ case biên thời gian).** S2 chỉ rộng 4 giờ (T 13:00–17:00), "mỗi case biên ≈ 25–30 phút, Dev trực" (`TP:105`). Đếm trong file case có 13 case chạy theo mốc ± phút: [006] `:37`, [008] `:39`, [009] `:40` (mỗi case có **hai** cửa sổ 20 phút), [047]–[050] `:91`…, [051]–[054] `:95`…, [082], [148] `:236`. Chưa tính [013][057][059][064][091][144][151][152][155][156] cũng nằm S2 và các sự kiện Dev (khóa / gỡ / tắt). Nếu chạy tuần tự thì ≈ 6–7.5 giờ > 4 giờ.
- Hậu quả: case biên rơi khỏi khung → Blocked (môi trường) hàng loạt, hoặc tester rút ngắn cửa sổ làm sai mốc ±1 phút.
- Đề xuất: (a) tách S2 thành hai buổi (S2a / S2b, ví dụ thêm một buổi cùng ngày T hoặc sang ngày T+1 trước S5 nếu Dev còn trực) rồi cập nhật `TP:105`, §3.3 và "Thứ tự chạy hợp nhất" (`APP-004.md:666-713`); hoặc (b) ghi rõ chạy song song ≥ 2 tester với BR / định danh riêng, và Dev trực đủ cho 2 đồng hồ H đồng thời. Chuyển [051]–[054] (AC-04) sang buổi sau là phương án ít đụng chạm nhất.

**M-2. 8 case ❓ Q-25 thiếu nhãn `[giả định Q-25]` ở Expected.** Skill `qa-test-case-writing` §4 yêu cầu Expected mang nhãn khi chọn giả định tạm. Hiện nhãn chỉ ở cột Note: [011] `:43`, [012] `:44`, [085] `:141`, [089] `:145`, [094] `:151`, [095] `:152`, [097] `:154`, [112] `:173`.
- Về chuyên môn, **không Chờ là hợp lý** (kiểm trên nguồn): AC-25 `:454`, AC-30 `:462` và LP2-2d `:219` chỉ đọc nhất quán khi chiến dịch đối tác đã tắt / hết hạn **vẫn là "chiến dịch áp"** của người giới thiệu trong lúc có chiến dịch mặc định chạy (nhãn "Đã kết thúc", không Link / Mã, N của đối tác). Mỗi case đã ghi hậu quả khi giả định sai (N = 7 → 30 ở [011][012][112]; nhãn ở các case P3). Q-25 vì vậy là Q đã chốt tạm đúng loại ("giả định minh bạch", brief §6), không cần Chờ.
- Đề xuất: thêm tiền tố `[giả định Q-25]` vào các dòng Expected phụ thuộc. Chú ý [012] và [097] không gắn AC nào (chỉ QT-01 / QT-03) nên không ảnh hưởng acCoverage.

## 7. Minor

- **m-1. Khuôn [BIÊN] mục (6) lệch case thực tế (`TP:111`).** TP viết "mỗi case biên một người giới thiệu + một định danh mới riêng". Thực tế: [047]–[050] và [051]–[054] mỗi case một định danh riêng (đúng), nhưng người giới thiệu **dùng chung** (R-01 cho [047]–[050]; R-06 cho [006][051][052]; R-07 cho [008][053][054]), và [006] `:37`, [008] `:39`, [009] `:40` là case **gộp cặp ±1** (2 định danh S002/S003, S004/S005, S006/S007 trên BR-1 và BR-2; nửa "−1" làm [ĐC-GẮN] cho nửa "+1"). Rủi ro thực tế thấp (Expected tính theo Δ, chạy tuần tự), nhưng TP cần sửa chữ: "mỗi case một định danh mới riêng; người giới thiệu có thể dùng chung vì Expected theo Δ và chạy tuần tự; case cặp ±1 dùng hai định danh".
- **m-2. Chữ tiền điều kiện cũ.** [083] `:139`: tiền điều kiện ghi "giữ lượt R-03 từ S1 (bấm lại ở S4 cũng được)", slot "S1 → S6" trong khi Note "Lịch (file gộp)" và `TP:104` nói bấm ở S4. [009] `:40`: "không dùng BR-3, BR-5, BR-6 đang giữ lượt R-03 cho P3 / S-PRE" là chữ từ thời part, nay BR-3 trống ở S1–S3 (`TP:55`). Sửa cho thống nhất.
- **m-3. S-PRE (`TP:102`) cần seed trước S0.** [136] `:218` cần R-03 + link + mặc định N = 30 đã có ở T−8, trong khi §3.3 xếp S0 (T−1) sau S-PRE và không nói R-03 được dựng sớm hơn. Bổ sung "S-PRE (T−8) cần Dev dựng R-03 / chiến dịch mặc định N = 30 trước" vào TP.
- **m-4. NEW-S: dùng 100, tài liệu ghi 101.** `TP:152`, `TP:159`, `TP:320`, `TP:366` và file case ghi "cần 101"; thực dùng 100 giá trị (S091 trống). Hạ về 100 hoặc ghi S091 là dự phòng.
- **m-5. NEW-E001 dùng lại chưa ghi.** `TP:162` nói NEW-S001 / NEW-E001 "chỉ gõ ở [GNLK_003]"; nhưng [003] `:33` gõ NEW-E001 (không gửi OTP) và [023] `:58` bước 7 dùng NEW-E001 để tạo tài khoản thật. Thêm vào mục "Có chủ đích dùng lại".
- **m-6. [127] (TK-01) `:199`.** Bước 2–3 khẳng định ô "Thời gian ghi nhận link" = 7 của **ADM-010** (ngoài phạm vi) và trùng [005] `:36`; Expected 1 là sự kiện quy trình. Rút [127] về phần APP-004 (theo dõi sự kiện) hoặc chuyển sang nhóm B.
- **m-7. Nhãn giá giảm từ APP-002 bản Draft.** [081] `:137`, [083] `:139`, [084] `:140`, [086] `:142`, [087] `:143` khẳng định đúng chữ `"−‹p›% giới thiệu"` và giá gạch ngang (`P002:121`, sub-feature Draft; Q-18 đang nói mâu thuẫn). Đề xuất: "nhãn / giá giảm giới thiệu theo APP-002" để khỏi gãy khi APP-002 đổi chữ.
- **m-8. [128] `:200`.** Bước 1 nhắc E-03 (Admin không có ô N) nhưng cột "Chặn thực thi" không có E-03.
- **m-9. Vế suy ra, nên gắn nhãn.** [099] `:157` ("Job chạy lại không trừ lần hai" suy từ máy trạng thái, Hết hiệu lực là trạng thái cuối) và [096] `:153` (múi giờ UTC−10 / +14 suy từ "giờ Việt Nam", `P004:259`) — thêm `[suy ra từ …]` vào Expected.
- **m-10. [130] `:202` Chờ Q-15** nằm ngoài 4 Q nêu ở brief §6 (Q-01, Q-03, Q-12, Q-16). TP §5.2 và §8 đã liệt kê, chấp nhận được; ghi nhận để orchestrator biết.
- **m-11. GA-03 ở [070] `:118`, [071] `:119`.** Expected (N = 0: người cũ không −1, Chờ đăng ký không đếm) khác với đọc thẳng QT-05 / TT-04. Đã duyệt GA-03 nên chỉ ghi chú; nếu BA trả Q-02 khác, sửa [066]–[071][101].
- **m-12. [016] `:49` bước 5** tạo tài khoản ngay trên trang mở từ link mã sai ("quay lại đăng ký") — nên tách bước sang trang đăng ký sạch để Expected không lẫn.
- **m-13. INTAKE chưa đồng bộ Q-19…26.** INTAKE §4 (`:211-236`) chỉ có Q-01…18; Q-19…26 chỉ ở TP §8 (`TP:431-444`) và `APP-004.md:277-321`. Mỗi Q đã có dòng căn cứ `P004:` (Q-19 `:247/:94/:255`; Q-20 `:253`; Q-21 `:250/:254`; Q-22 `:144/:254`; Q-23 `:255/:167`; Q-24 `:252`; Q-25 `:249/:462/:219`; Q-26 `:397/:476/:489`) và không trùng Q-01…18 (chỉ chồng một phần: Q-25 với Q-06 / Q-13, Q-26 với Q-14). Cần đưa vào INTAKE để BA nhận đủ một danh sách.

## 8. Trả lời các điểm orchestrator ghi "cần rà"

- **Khuôn [BIÊN] vs gộp cặp:** m-1 — lệch có thật nhưng thấp rủi ro; sửa chữ TP.
- **BR-3 → S4 / S6:** nhất quán ([083] bước 1 ở S4; sáu case P4 [113][114][117][123][128][134] và [009] dùng BR-3 ở S1–S3). Chỉ còn chữ cũ ở m-2.
- **BR-5 PII-4 vs S-PRE:** [118][119] chuyển sang S5 sau [035] khi có S-PRE; [136] chạy trước [035][036] ở S5 — khớp `TP:55(b)`, `TP:108`.
- **BR-7 / R-14:** [137] chạy trước ở S1; [056] giữ R-14 S1→S2; [162] từ S3; R-14 / R-14_b / R-14_c tách đúng; [097] chạy sau [092][095][096][112].
- **NEW-S 101:** m-4.
- **§3.8 / §3.4 R-08 / R-10 theo giả định Q-25:** nhất quán với M-2.
- **HN-01 chỉ B [162][163]:** đúng, xem mục 4.

## 9. Rủi ro thực thi (không trừ điểm)

- 137/169 case (81%) cần ít nhất một hook E-xx; riêng E-14 (đọc lượt bấm / gắn) có 121 case. Thiếu E-14 thì phần lớn bộ case thành Blocked (môi trường) — đúng quyết định "hook viết vẫn viết" của brief §6, nhưng nên báo Dev ưu tiên E-14, E-01, E-04 trước Round 1. 32 case không cần hook ([E-xx] trống) là phần chạy được ngay.
- E-16 chỉ có [131], E-15 chỉ có [083], E-14 mở rộng đã đồng bộ vào TP.

## 10. Điểm cần Hồng quyết

1. M-1: tách S2a / S2b hay chạy song song 2 tester (ảnh hưởng lịch Dev).
2. Q-25: giữ "không Chờ + giả định chiến dịch đối tác vẫn áp" hay chuyển Chờ (ảnh hưởng 3 AC — độ nhạy 88.00 vẫn pass).
3. m-6: [127] ở lại nhóm A hay chuyển B.

## 11. Việc cần planner / writer vá (không chặn gate)

- Planner: M-1 (`TP:105`, §3.3), m-1 (`TP:111`), m-3 (`TP:102`), m-4 (`TP:152,159,320,366`), m-5 (`TP:162`), m-13 (INTAKE §4 thêm Q-19…26).
- Writer: M-2 (8 case), m-2, m-6, m-7, m-8, m-9, m-12.

## 12. Loop 1 (re-review sau "sửa hết", 2026-12-24)

- Phạm vi: `APP-004.md` (775 dòng; A 134 `[001]`–`[134]` / B 35 `[135]`–`[169]`), `TP-APP-004.md` (469 dòng), `INTAKE-APP-004.md` (371 dòng), `_parts-APP-004/ID-MAP.md` §1b. So từng ô với bản trước sửa (`/tmp/claude-1001/s/010774706121/scratchpad/fix_GNLK/APP-004.orig.md`) theo bảng đổi số: `[127]` cũ → `[135]` (nhóm B), `[128]`–`[135]` cũ → `[127]`–`[134]`. **Các mục 1–11 ở trên dùng ID của loop 0 (trước đổi số)**; đọc theo bảng đổi số này.
- Kết quả: **gate pass, total 94.00** (không đổi); 0 block; M-1, M-2, m-1…m-13 **đều Closed**; **1 major mới (N-1, lỗ hổng reviewer loop 0 bỏ sót)** + 3 minor mới; không phát sinh lỗi cấu trúc / tham chiếu sau đổi số.

### 12.1 Score loop 1

```yaml
score:
  antiHallucination: { faithfulness: 5, attribution: 5, contradiction: 5, subtotal: 15 }
  quality: { acCoverage: 5, caseCompleteness: 4, defectQuality: n/a, automationStability: n/a }
  total: 94.00      # 40*(15/15) + 60*(4.5/5)
  gate: pass
  weakDim: []
nextAction: continue-to-qa-wiki-logger
```

- acCoverage: 38/38 AC có ≥ 1 case A không Chờ; 0 AC bị loại khỏi mẫu số; headline = đếm nghiêm = 100%. Độ nhạy không đổi: AC-25 ([011][085]), AC-27 ([089]), AC-30 ([094]) chỉ có case ❓ Q-25 → 35/38 = 92.1% → 4 → total 88.00 (vẫn pass). TK-01 mất phủ nhóm A **không** ảnh hưởng acCoverage (TK-01 là mã truy vết, không phải AC).
- N-1 (dưới) là lỗi tính khả thi của lịch, không thuộc 3 metric chống bịa hay 4 dim chất lượng của SCORING nên không đổi điểm; vẫn báo để Hồng quyết.

### 12.2 Trạng thái từng finding loop 0

| Finding | Trạng thái | Bằng chứng (dòng) |
| --- | --- | --- |
| M-1 S2 quá tải | **Closed** (cộng N-1 ở dưới) | TP `:105`–`:106` tách S2a T 13:00–17:00 (14 case) / S2b T 17:00–21:00 (9 case); bảng khối `TP:118-128` và `APP-004.md:706-716`: S2a = 10+45+70+20+20+40+30 = 235 phút (3 giờ 55), S2b 17:00–20:45 (3 giờ 45), mỗi khung ≤ 4 giờ; 13 case biên chia 5 (S2a) + 8 (S2b) khớp danh sách. Script: bảng "Phân bổ case theo slot" (`APP-004.md:678-696`) chia đúng 169 case, 0 trùng, 0 thiếu; 0 case còn ghi "S2" trần. Kiểm xung đột trình duyệt: BR-1 / BR-2 / BR-15 / H-nn không bị hai case chiếm cùng lúc trong từng khối; mốc xen "5–10 phút" không va (cửa sổ [BIÊN] của hai case lệch ≥ 5 phút, bước ±1 phút không trùng giờ nhau: tính lại theo khuôn `TP:111`). Dự phòng S3 sáng T+1 đã kiểm đúng chỗ (`TP:130` — `[098]`–`[102]` / `[133]` [SẠCH] BR-1 / BR-3 phá lượt qua đêm nên `[028]`, `[083]` phải dời sau S3, Round +1 ngày) |
| S3 / S4 sau đổi lịch | **Closed** | S3 sau S2b (T 21:00–22:30) rồi S4 (T 22:30): BR-3 vẫn tự do tới trước S4 (6 case P4 [113][114][117][123][127][133] trước S4); `[083]` bước 1 ở S4 (`APP-004.md:139`); `[028]` S4→S5 (Precondition `:64` "S4 (sau S3 …)"); `[098]`–`[102]` [SẠCH] BR-1 / BR-2 xong trước S4; lượt giữ H-09 / H-11 / H-12 / H-14 (N = 7) vẫn trong hạn; `[133]` chỉ S2b–S3, không S2a (`:205`) |
| M-2 nhãn `[giả định Q-25]` | **Closed** | Expected có nhãn: [011] `:43` (bước 3), [012] `:44` (bước 3), [085] `:141` (bước 3), [089] `:145` (bước 4), [094] `:151` (bước 2, 4), [095] `:152` (bước 2, 4), [097] `:154` (bước 2, 4), [112] `:173` (bước 3); 8/8, vẫn tính phủ, đúng quyết định Hồng |
| m-1 khuôn [BIÊN] (6) | **Closed** | `TP:111` viết lại: một định danh riêng, người giới thiệu dùng chung (R-01 / R-06 / R-07 liệt kê đúng), cặp ±1 ([006] `:37`, [008], [009] `:40`) hai định danh, quy tắc xen chỉ khi khác trình duyệt + khác người giới thiệu |
| m-2 chữ cũ [083] / [009] | **Closed** | [083] `:139` "Slot S4 → S6", bước 1 "(S4)"; [009] `:40` "S2b", bỏ BR-3, giữ BR-5 / BR-6 cho S-PRE / `[136]` |
| m-3 S-PRE cần seed trước | **Closed** | `TP:102` "S-PRE (T−8) cần Dev dựng trước R-03 + link + mặc định N = 30 … không chờ S0" |
| m-4 NEW-S 100 / 101 | **Closed** | `TP:171`, `:177`, `:179`, `:339`: "100 dùng + S091 dự phòng"; script: 100 NEW-S khác nhau trong case, S091 không dùng, NEW-E 12, NEW-G 6, NEW-A 3 |
| m-5 NEW-E001 | **Closed** | `TP:181` ghi dùng lại ở `[003]` `:33` → `[023]` `:58` bước 7 |
| m-6 [127] (TK-01) | **Closed** (hệ quả đã biết) | [135] `:220` nhóm B: Trace "TK-01 (liên quan)", Expected toàn ĐO & GHI, "Loại: QA bổ sung", "KHÔNG tính phủ", P3; ma trận `:489` "Chưa phủ nhóm A — B: [GNLK_135]"; Thống kê `:342`, `:398`; 118 + 7 + 2 chưa phủ + 1 không viết = 128 |
| m-7 nhãn APP-002 Draft | **Closed** | [081] `:137`, [083] `:139`, [084] `:140`, [086] `:142`, [087] `:143` đổi thành `[phụ thuộc APP-002 Draft]` + "chữ nhãn theo bản APP-002 có hiệu lực lúc chạy" |
| m-8 [128] thiếu E-03 | **Closed** | [127] mới `:199` (cũ [128]): "Chặn thực thi: E-03 …, E-13, E-14"; E-03 = 19 (A 17 + B 2) khớp thực đếm |
| m-9 vế suy ra | **Closed** | [096] `:153` bước 2–5 "[suy ra từ QT-13 "giờ Việt Nam"]"; [099] `:157` bước 7 "[suy ra từ máy trạng thái mục 7 …]" |
| m-10 [130] Chờ Q-15 | **Closed** (ghi nhận, không phải lỗi) | nay [129] `:201`; TP `:315`, `:411`, `:444` liệt kê Q-15 trong nhóm Chờ |
| m-11 GA-03 [070][071] | **Closed** (ghi nhận) | Note giữ "GA-03 thay Q-02 (không Chờ)" (`:118`, `:119`); lịch sử `:775` ghi chủ ý không đổi case |
| m-12 [016] | **Closed** | `:49` tách bước 5 "Đóng tab … mở lại trang đăng ký, không qua link", Expected 5 "Trang đăng ký không banner, ô mã trống"; 7 bước, Expected khớp bước |
| m-13 INTAKE Q-19…26 | **Closed** | `INTAKE-APP-004.md:211` "Q-01…Q-26", `:235`–`:242` đủ 8 Q + căn cứ `P004:`, `:246` tổng 26 Q (xem N-2 cho một lệch nhỏ) |

### 12.3 Kiểm không phát sinh lỗi mới

| Kiểm | Kết quả |
| --- | --- |
| Cấu trúc | 169 hàng `[GNLK_001]`–`[169]` liên tục, A 134 / B 35, mọi hàng 15 ô; Round 1/2/3 = Todo 169/169; Error Code / Date / Tester trống; Expected đánh số và mọi số bước có trong Steps (0 lỗi, script); 0 "ĐO & GHI" ở nhóm A; B 35/35 "QA bổ sung" + "KHÔNG tính phủ"; a11y đúng 4 ([158]–[161]) |
| Đổi số | So 169 hàng cũ ↔ mới theo bảng đổi: Purpose khớp, trừ 2 chỗ đúng chủ ý ([056] "S2" → "S2a", [127] cũ → [135] viết lại); mọi `[GNLK_nnn]` trong từng ô được ánh xạ qua bảng đổi rồi so tập tham chiếu: 25 ô khác biệt, **đều là chữ lịch mới S2a / S2b** hoặc tham chiếu bổ sung có chủ ý; 0 tham chiếu cũ sót. Đọc tay mọi tham chiếu tới `[126]`–`[135]` ở phần ngoài bảng case (Q, Thống kê, ma trận, Quy ước, Lịch, Việc cho planner): đều theo ID mới |
| ID-MAP | 169 hàng, cột "ID hiện hành (đổi số lần 2)" đúng bảng đổi; nhóm A / B và Purpose khớp file case (ngoại lệ trên); §1b `:183-199` đúng |
| Thống kê | Category A (47 / 38 / 32 / 8 / 9) + B (2 / 24 / 4 / 3 / 2) và từng part (P1A…P4B) khớp thực đếm; Chờ 13 đúng 13 case (`[024]`–`[026]`, `[038]`–`[040]`, `[065]`, `[072]`–`[074]`, `[090]`, `[091]`, `[129]`) đủ ❓ + "KHÔNG tính phủ" |
| E-xx | E-01…E-16 (số case, danh sách A / B) khớp 100% cột "Chặn thực thi" (script); có ≥ 1 E 137 (A 109 / B 28); ngoài E-08 134 / 107; ngoài E-08 và E-14 95 / 75; 32 case không có dòng "Chặn thực thi" khớp |
| Ma trận | 149 hàng; khớp cột Trace case A không Chờ, trừ SEC-1…5 (xây từ Note, đúng thiết kế); 0 mã Trace thiếu hàng |
| TP ↔ case ↔ INTAKE | §7.1 `TP:376-377`: P4 22 / 13, tổng 134 / 35, Chờ 13 (Q-15 [129]); §3.2 bảng E số case (`TP:87-93`) khớp thực đếm; ID cũ không sót trong TP (đã đọc mọi `[GNLK_126…135]` và `` `[127]…[135]` `` : `TP:106`, `:110`, `:155`, `:224`, `:294` đều theo ID mới); Q-19…26 có ở `TP:454-461`, INTAKE `:235-242`, case `:285-330` cùng căn cứ `P004:` |
| Ràng buộc lượt giữ / [SẠCH] | BR-3 (S4→S6 giữ R-03), BR-5 / BR-6 (S-PRE→S5), BR-7 (R-14 S1→S2a), R-14 / _b / _c, H-nn: không đổi so với loop 0 và không bị S2a / S2b / S3 / S4 mới phá; `[133]` ở S2b–S3 không chạm Δ R-01 của `[059]` / `[064]` (S2a) và các case biên S2b chỉ đọc ĐK / QL / QS / NM nên lượt mở link R-01 của `[133]` không làm lệch |

### 12.4 Finding mới (loop 1)

**N-1 (major, should-fix, không loop-back; reviewer loop 0 bỏ sót): slot S1 không khả thi về thời gian.** `TP:104` ghi S1 = "T 09:00–12:00" (3 giờ) và `APP-004.md:683` xếp **122 case** vào S1 (cộng 6 case bắt đầu ở S1 rồi sang S2a / S3: [056] [084] [086] [087] [088] [111] → 128 case chạm S1), với 1 tester (`TP:105`). Chia thô ≈ 1,5 phút / case, trong khi phần lớn case tạo tài khoản bằng OTP (Zalo / email / Google / Apple) mất vài phút mỗi case. Hậu quả: S2a / S2b cố định T 13:00 / 17:00 sẽ không bắt đầu đúng, kéo theo S3 / S4 (qua đêm) và Dev trực.
- Đây là lỗi cùng loại với M-1 loop 0; loop 0 chỉ kiểm khung S2 vì thấy rõ quá tải, không đối chiếu số case / thời lượng cho mọi slot — **lỗi của reviewer**, đề nghị ghi `HARNESS_BACKLOG` (checklist-fix qa-reviewer: "khả thi lịch phải tính số case × thời lượng cho TẤT CẢ slot, không chỉ slot tải nặng nhất").
- Đề xuất: (a) tách S1 thành S1a / S1b nhiều buổi (hoặc T−1 chiều + T sáng, hoặc ≥ 2 tester với BR / định danh riêng); (b) chỉ ràng buộc "xong trước S2a" cho phần thực sự phải xong: bấm giữ lượt R-09 / R-11 / R-12 / R-14 (H-09 / H-11 / H-12 / H-14, BR-7) và `[137]` trước `[056]`; phần còn lại của S1 không phụ thuộc giờ (mọi ràng buộc còn lại là thứ tự: BR-3 trước S4, `[092]` / `[095]` / `[096]` trước `[097]`, `[131]` trước `[117]`, `[120]` trước `[121]` / `[123]`, nhóm mặc định N = 30 trước S6) có thể chạy bất kỳ buổi nào trước các mốc đó; (c) sửa `TP:104` và `APP-004.md:683`, `:678-696`.

**N-2 (minor).** INTAKE `:231` ghi Q-15 "Không chặn (⏳)" và `:246` tính Q-15 vào 21 "không chặn", trong khi file case `:305` ghi Q-15 "Chặn cục bộ (hẹp, ⏳ Dev)" (có 1 case Chờ [129]) và TP `:315` liệt kê "Q-15 hẹp" cùng Q-01 / Q-03 / Q-12 / Q-16. Thống nhất một cách phân loại (theo TP / case: chặn hẹp → INTAKE `:246` thành "6 chặn cục bộ, 20 không chặn").

**N-3 (minor).** Dev trực: `APP-004.md:719` "Dev trực liên tục 13:00–21:00" trong khi cùng đoạn xếp S3 (Job, E-02) ở T 21:00–22:30; `TP:130` ghi đúng "13:00–22:30". Sửa `:719`.

**N-4 (nit).** `TP:89` (bảng số case E-03) viết "19 (A 17 / B 2; +`[GNLK_135]` TK-01 nhóm B)": B 2 đã gồm [135] ([135], [145]) nên dấu "+" gây hiểu 20. Bỏ "+".

### 12.5 Rủi ro thực thi còn lại (không trừ điểm)

- S2a hết dư địa: 3 giờ 55 / 4 giờ (dư 5 phút), khối 3 nhồi ≈ 7 mục trong ≈ 55 phút chờ của `[059]`; trượt giờ ở S2a dồn sang S2b (dư 15 phút) rồi S3 / S4. Chấp nhận được vì TP đã có phương án dự phòng S3 sáng T+1 (Round +1 ngày), nhưng nên coi 1 tester + Dev trực 13:00–22:30 là điều kiện cứng và báo Dev sớm.
- Toàn Round T là một ngày liên tục ≈ 09:00 → 22:30 cho 1 tester (kể cả N-1). Hồng nên chốt số tester trước Round.
- E-14 vẫn là điểm nghẽn: 121 / 169 case; TK-01 nhóm B [135] cũng cần E-03 / E-14.

### 12.6 Điểm cần Hồng quyết (loop 1)

1. N-1: S1 một buổi 3 giờ hay tách nhiều buổi / thêm tester (ảnh hưởng toàn lịch).
2. Số tester cho Round (S1 và S2a / S2b đang giả định 1 tester).
