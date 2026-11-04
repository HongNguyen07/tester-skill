---
id: TP-NR-DA-XEM-TIN-GUI
feature: NR-DA-XEM-TIN-GUI (không có FEAT spine — nguồn = NR "(2)" Draft 30/10/2026 + spec phụ thuộc trong tailieu/)
caseCode: DXTG
createdBy: QA
createdAt: 2026-11-04
status: Ready          # Draft | Ready | Executing | Signed-off — Ready = design xong, CHƯA có build để chạy
lane: high-risk
---

# TP-NR-DA-XEM-TIN-GUI: Test Plan — [Zalo Chat] Hiển thị người đã xem tin nhắn gửi đi

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md` và không có `.project-config.yml` → config inline. AC-source =
> - `tailieu/[NR] [ZALO CHAT] Hiển thị người đã xem tin nhắn gửi đi (2).md` (New Request, 30/10/2026, BA Nguyễn Thị Phương Thảo, Status **Draft**, ID "—"; **chỉ đọc dòng 1–190**, dòng 191 là ảnh base64; trích `NRDX:<dòng>`): Scope §3.1/§3.2 (NRDX:30-46), §4 Functional (NRDX:50-97), §5 UI (NRDX:101-125), **17 BR** §6 (NRDX:131-147), **29 AC** §7 (NRDX:153-181). Change Log trống (NRDX:187). Không có Exception, State machine, Data model, API contract.
> - Ảnh UI: `wiki/qa/features/NR-DA-XEM-TIN-GUI/ui-popup-thong-tin-tin-nhan.png` (chỉ desktop, tin văn bản, 6 người xem, lưới 3 × 2).
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-NR-DA-XEM-TIN-GUI.md` — nguồn + spec phụ thuộc §1, trục BR §2.1, bảng AC → BR §2.2, quy tắc không có AC §2.3, flag/lane §3, điểm vênh Đ-01…Đ-23 §4, dữ liệu §5, black-box vs cần Dev §6, regression R1–R10 §7, câu hỏi Q-01…Q-23 §8, giả định GA-01…GA-06 §9, rủi ro RK-01…RK-10 §10. Plan này **không chép lại** các mục đó, chỉ trỏ.
>
> **Cách test (đã chốt):** NR "(2)" là bản duy nhất và hiện hành; spec khác (G003 v1.11, G036 v1.0, G014, G032, G008…) chưa phản ánh NR = **spec chưa cập nhật**, không phải thiếu file. Trục truy vết = **BR-01…BR-17**; AC-01…AC-29 gắn BR theo INTAKE §2.2. AC-04 không có BR riêng → Trace `§4.1/§5`. Quy tắc chỉ có ở §2.3 INTAKE (tin gửi từ app Zalo, tooltip một dòng, icon mắt…) → Trace theo BR hoặc mục NR, case thuộc **nhóm B (QA bổ sung)** nếu không có AC.
>
> **Chuỗi UI:** dùng NGUYÊN VĂN NR: *"Đã gửi"*, *"Đang gửi"*, *"Lỗi gửi"*, *"{N} người đã xem"*, *"+N"*, *"Thông tin tin nhắn"*, *"Đã xem ({N})"*, tooltip *"Đã xem - {Tên người xem}"*. Nhãn thu hồi **không** assert chữ cụ thể (Đ-06, Q-04) — assert "giữ như bản build trước". Chỗ NR không nêu → case ghi ❓ + tên câu hỏi, không tự chế.
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa` / `status.qa`, **KHÔNG tick FEAT §4.4**. Khi BA/orchestrator tạo FEAT → backfill `feature:` và tick row "Test plan".
>
> **Quyết định của Hồng sau gate high-risk (thường trực 2026-10-30, áp 2026-11-04):** tiếp Phase 2–3 shift-left, **không thu hẹp phạm vi**. Case phụ thuộc **Q-06** (chặn nhóm N4 nhánh toggle BẬT) và các Q MỘT PHẦN chỉ ở **phần chưa suy ra được** → viết đủ bước + dữ liệu, Expected ghi `Chờ Q-nn`, **không tính phủ**. **Q-16** (Zalo cung cấp gì) ảnh hưởng toàn cục → **giả định minh bạch GA-01**, mọi con số phủ **có điều kiện GA-01**; không `Chờ` hàng loạt. **Q-17** (công cụ Dev) chặn **thực thi**, không chặn thiết kế: case viết đủ, khi chạy chưa có công cụ → `Blocked (Chờ Q-17)`.
>
> Quy ước nhãn case: `Chờ Q-nn` = case viết đủ bước + dữ liệu, Expected ghi "theo NR + giả định tạm (nếu có) + tên câu hỏi"; chưa đóng, **không tính vào AC coverage**. Case dùng giả định GA-xx ghi câu điều kiện ở cột Note.

## 1. Scope

- **FEAT:** NR-DA-XEM-TIN-GUI — với tin do tài khoản nguồn gửi đi (qua Zalo Chat hoặc từ app Zalo đồng bộ về), Zalo Chat hiển thị **avatar người nhận đã xem** dưới tin khi tin là **tin cuối toàn hội thoại** (thay nhãn *Đã gửi*; nhóm tối đa 3 avatar + `+N`; tin thu hồi giữ avatar dưới nhãn), và trong **nhóm** cho tra cứu **số lượng + danh sách người đã xem từng tin** qua mục menu *{N} người đã xem* / popup *Thông tin tin nhắn*; dữ liệu lấy từ receipt Zalo, lưu bền, cập nhật realtime nhiều phiên, đúng quyền và tách theo workspace / tài khoản nguồn; web desktop + mobile (NRDX:14-16, :30-37).

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, regression, exploratory, a11y, perf-smoke, security-test (black-box), trên toàn bộ:

- **BR-01…BR-17** (NRDX:131-147), **AC-01…AC-29** (NRDX:153-181), bảng diễn biến §4.2 (NRDX:69-80), §4.3 (NRDX:86-97), UI §5 (NRDX:109-125);
- Quy tắc không có AC riêng (INTAKE §2.3): **tin gửi trực tiếp từ app Zalo** được đồng bộ về (NRDX:36, :55), BR-05 tin mới của TK nguồn từ app Zalo, BR-10 nội dung mới sau cụm ảnh, BR-11 không hết hạn theo ngày, BR-13 xem dữ liệu khi mất kết nối, tooltip **một dòng** + tooltip ở hội thoại cá nhân desktop (GA-03), header popup luôn hiện, icon mắt / không mũi tên menu con, số người xem chung của cụm ảnh trong popup;
- **Chuỗi cross-service thật:** TK Zalo thật đọc tin trên ứng dụng Zalo → hub-chat-zalo → Gopany → hiển thị trên các phiên Zalo Chat đang mở (hard gate `cross-service-e2e`);
- **Quyền + cô lập** BR-02 / BR-15 / AC-24 trên UI **và ở tầng request** (phát lại request lấy danh sách người xem bằng phiên không quyền / workspace khác / vừa mất quyền): kỳ vọng chính *"phản hồi không chứa số lượng / tên người xem"* lấy từ AC-24[2]/[3] → **tính phủ**; chỉ **mã / dạng từ chối** không assert (Q-20e); cần công cụ Dev Q-17 #6 để chạy (hard gate `security-test`, `multi-tenant-isolation`);
- **Hồi quy** các chức năng hiển thị tin đã ship mà NR chạm (nhóm **X**, mục 1.6);
- **Perf-smoke chỉ đo và ghi số** (thời gian receipt → avatar, mở popup danh sách dài), không assert cứng cho tới khi **Q-22** chốt.

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract — xử lý receipt (parse, dedupe, sắp thứ tự, mốc đọc), lưu bản ghi người xem, API/websocket đẩy cập nhật, contract hub ↔ Gopany. QA **không lặp lại**; chỉ kiểm hệ quả quan sát được (có Dev bơm sự kiện, Q-17).
- **NR §3.2 (NRDX:41-46):** danh sách người đã đọc tin **người khác gửi đến** TK nguồn · danh sách người **chưa** xem / nhãn *Chưa đọc* · bật/tắt trạng thái đã xem **trên Zalo Chat** · số lượng + danh sách người xem ở hội thoại **cá nhân** · trả lời / cảm xúc / chuyển tiếp tin thu hồi · thời gian người xem đã đọc. Không viết case chức năng; chỉ viết case **âm tính** "không xuất hiện" khi nằm trong AC (AC-10 không *Chưa đọc*, AC-12 không mục đếm ở cá nhân, AC-16 không thời gian xem, AC-18 không trả lời/cảm xúc/chuyển tiếp).
- **Tin gửi trước khi phát hành / tin kéo về qua G031** (GA-01): không nằm trong phạm vi case; dữ liệu test chỉ dùng tin tạo sau khi có build. Quan sát được thì ghi ở exploratory (Q-16e).
- **Hành vi nội tại của Zalo** (khi nào Zalo phát receipt, cài đặt riêng tư hai chiều): không phải đối tượng test; khi Zalo không phát receipt như GA-01 → `Blocked` + Dev xác nhận, không phải defect Gopany.
- **Logic "nhân sự đã đọc tin khách gửi đến"** (NRDX:14, :37): chỉ hồi quy "không đổi" (X-R2), không viết case chức năng mới (không có đặc tả, Q-02).

### 1.3 Nhóm test (chiến lược thiết kế)

Mỗi BR/AC thuộc **đúng một** nhóm chính; tham chiếu chéo ghi ở cột "Ghi chú" / mục 1.5. Số case là **ước lượng** (qa-test-case-writer chốt; mỗi AC ≥ 1 case, Happy + Edge + Error theo testDepth). `Chờ` = số case ước lượng ở trạng thái `Chờ Q-nn`.

> **Đặt tên nhóm:** theo brief của phase này, **X = nhóm hồi quy** (R1–R10); exploratory + perf-smoke đặt là **XP**. (Khác TP-G034 / TP-CRNR, nơi X = exploratory — writer theo plan này.)

| Nhóm | Tên | BR | AC | Kỹ thuật thiết kế | Q / GA liên quan | Ước lượng (≈ Chờ) |
|---|---|---|---|---|---|---|
| **N1** | Avatar dưới tin cuối, `+N`, tên người xem | BR-04 (+ §4.1 tên, NRDX:59) | 01, 03, 04, 10, 12 | **Decision table BR-04** 4 điều kiện × thu hồi × loại hội thoại (mục 1.5-a); **boundary** số người xem 0/1/3/4/7/13/rất lớn → avatar + `+N`; EP tên (gợi nhớ / tên Zalo); EP loại tin cuối | Q-01 (GA-02), Q-07, Q-09, Q-11 (GA-05), Q-19, Q-21 (GA-03), Q-02 | ~30 (≈4) |
| **N2** | Nguồn ghi nhận, cách đếm, cài đặt riêng tư | BR-01, BR-03 (+ §3.1 tin từ app Zalo) | 02, 15, 28 | **EP** nguồn tin gửi đi × đối tượng đọc (tính / không tính) (mục 1.5-b); dedupe (đọc lại, 2 thiết bị, receipt lặp, lệch thứ tự); bảng cài đặt đã xem hai phía AC-28[1]…[5] | Q-14 (GA-06), Q-16 (GA-01), **Q-17** (AC-02[1], AC-15[3][4]) | ~22 (≈2) |
| **N3** | Vòng đời avatar khi có nội dung mới / cuộn / cảm xúc | BR-05, BR-06 | 05, 06, 07 | **State-transition** vòng đời "tin cuối" M1 → M2 / khách / thành viên / thông báo hệ thống / thu hồi / cuộn / cảm xúc (mục 1.5-c); bất biến "không chuyển avatar sang tin khác" | Q-08, Q-18 (GA-04), Q-21 (GA-03), Q-01 (GA-02) | ~28 (≈5) |
| **N4** | Mốc đọc & thành viên mới | BR-07, BR-08 | 13, 14 | **Bảng mốc đọc** (nhiều người đọc đến các mốc khác nhau) (mục 1.5-d); **decision table** thành viên mới: mở / chưa mở × toggle lịch sử OFF / ON / bật lại / nhóm duyệt | **Q-06 [CHẶN]**, Q-05 | ~16 (≈7) |
| **N5** | Mục menu `{N} người đã xem`, danh sách theo từng tin, chuyển tiếp | BR-02 (phần "theo tin"), BR-16 | 09, 25 | EP tin {gửi đi nhóm có / không người xem, tin cũ không còn avatar, tin khách, tin cá nhân}; tập người xem **khác nhau có chủ đích** giữa M1/M2 để phát hiện gộp; chuyển tiếp nguồn → đích (nhóm / cá nhân / chọn nhiều) | Q-21 (GA-03 tên mục), Q-08 (c) | ~16 (≈1) |
| **N6** | Popup *Thông tin tin nhắn* | BR-14 | 11, 16, 23, 29 | 3 lối mở × desktop / mobile; **boundary lưới 3 cột** n = 1/2/3/4/6/7/9/10/≥16 (mục 1.5-f); EP vùng xem trước theo loại tin; bảng đóng / duy trì popup (✕, rê chuột ra ngoài, chuyển hội thoại, Esc / lớp phủ / back) | Q-12, Q-13, Q-07 (b,d), Q-19, Q-23, **Q-17** (seed AC-29) | ~32 (≈6) |
| **N7** | Thu hồi, cụm ảnh, receipt sau thu hồi | BR-09, BR-10, BR-17 | 18, 19, 20, 21, 27 | **State-transition** thu hồi × có/không người xem × cuối/không cuối (mục 1.5-g); **decision table BR-17** thời điểm đọc vs thu hồi × vị trí tin; menu tin thu hồi (assert phần chắc chắn) | Q-03, Q-04, Q-10, **Q-17** (AC-27), Q-27 | ~32 (≈7) |
| **N8** | Lưu bền, cập nhật realtime nhiều phiên, mất kết nối | BR-11, BR-12, BR-13 | 08, 17, 22, 26 | E2E **≥ 2 phiên** + mobile cùng hội thoại (mục 1.5-h); bảng "không lùi" BR-12 (Dev bơm lệch thứ tự); trước / sau: mở lại, F5, đăng nhập lại, rời nhóm, Ngắt kết nối | Q-15, Q-22, Q-07 (a), Q-08 (b), **Q-17** | ~26 (≈5) |
| **N9** | Quyền & cô lập workspace / tài khoản nguồn (security, hard gate) | BR-15 (+ BR-02 phần cô lập) | 24 | **Ma trận** vai × bề mặt × dữ liệu (mục 1.5-i); mất quyền khi popup đang mở; 2 workspace + 3 TK nguồn cùng một nhóm; phát lại request bằng phiên không quyền (S6 — tính phủ, chỉ mã từ chối không assert Q-20e; cần Q-17 #6) | **Q-20** (a–d), Q-14 (GA-06), **Q-17** (#6) | ~22 (≈4) |
| **N10** | Mobile (Android / iOS / web hẹp) & a11y | — (biến thể nền tảng của BR-04, BR-14) | — (phần [4] của AC-11, mobile của AC-29 đếm ở N6) | Bảng hành vi × nền tảng (desktop / web hẹp 390px / Android / iOS); checklist a11y popup + `+N` + mục menu (mục 1.5-j); axe | Q-25 (GA-07), Q-12 (b), Q-19 (d), Q-26 | ~20 (≈2) |
| **X** | Hồi quy R1–R10 | — | — | Mục 1.6; chạy lại sau mỗi lần Dev sửa | Q-02, Q-03, Q-27 | ~20 (≈2) |
| **XP** | Exploratory / perf-smoke | — | — | Charter mục 2 + PS-01…PS-03 (đo & ghi) | Q-07, Q-16, Q-19, Q-22 | ~12 charter (không đếm AC) |

**Tổng ước lượng ≈ 264 case (khoảng 240–290) + ~12 charter XP, trong đó ≈ 45 `Chờ`** (N1 4 + N2 2 + N3 5 + N4 7 + N5 1 + N6 6 + N7 7 + N8 5 + N9 4 + N10 2 + X 2). Chờ theo Q chính: Q-06 ≈ 4, Q-20 ≈ 3 (chỉ a–d, tầng request không Chờ), Q-03 ≈ 4, Q-08 ≈ 4, Q-12 ≈ 4, Q-05 ≈ 3, Q-15 ≈ 3, Q-10 ≈ 2, Q-07 ≈ 3, còn lại ≈ 15 (Q-02/09/18/25…). **Case cần công cụ Dev (Q-17) ≈ 25** (gồm 3 case tầng request N9 S6, Q-17 #6) — viết đủ, **không** tính vào Chờ, nhưng khi chạy có thể `Blocked`.

**Đếm cấu trúc:** 17 BR = N1 1 (BR-04) + N2 2 (BR-01, 03) + N3 2 (BR-05, 06) + N4 2 (BR-07, 08) + N5 2 (BR-02, 16) + N6 1 (BR-14) + N7 3 (BR-09, 10, 17) + N8 3 (BR-11, 12, 13) + N9 1 (BR-15) = **17**. 29 AC = N1 5 (01, 03, 04, 10, 12) + N2 3 (02, 15, 28) + N3 3 (05, 06, 07) + N4 2 (13, 14) + N5 2 (09, 25) + N6 4 (11, 16, 23, 29) + N7 5 (18, 19, 20, 21, 27) + N8 4 (08, 17, 22, 26) + N9 1 (24) = **29**. AC-02 đếm ở N2 (trọng tâm "đối tượng được tính"); vế [1][2] (Đang gửi / Lỗi gửi) là hai dòng của decision table N1 nhưng case viết ở N2. AC-17 đếm ở N8 (BR-11) dù chạm BR-05. BR-02 phần cô lập TK nguồn / workspace kiểm ở N9, phần "theo từng tin" ở N5.

### 1.4 Giả định minh bạch (theo quyết định thường trực 2026-10-30)

GA-01…GA-06 giữ nguyên INTAKE §9 (không chép lại câu chữ, chỉ nêu điều kiện số phủ). **GA-07 là giả định mới của plan** (cho Q-25 mới).

| GA | Từ Q | Giả định áp trong plan + case | Điều kiện số phủ |
|---|---|---|---|
| **GA-01** | Q-16 (toàn cục) | Zalo trả receipt cho cá nhân + nhóm, cho văn bản / ảnh / cụm ảnh / file / sticker, cho tin X gửi từ Zalo Chat **và** từ app Zalo. Kỳ vọng theo NR; điều Zalo thực tế không cung cấp → `Blocked` + Dev xác nhận, **không** đổi kỳ vọng hàng loạt | **Mọi** số phủ N1–N9 có điều kiện GA-01 |
| **GA-02** | Q-01 | Ô dưới tin cuối chỉ có Đang gửi / Đã gửi / Lỗi gửi / avatar; không `Đã nhận`, không chữ `Đã xem` | N1 (AC-01[1], AC-10), N3 (AC-05[2]), N4 (AC-13[2]) |
| **GA-03** | Q-21 | Tin cuối = cuối **toàn hội thoại** (BR-04 thắng BR-06); popup chỉ ở nhóm (desktop + mobile; chạm avatar ở cá nhân không làm gì); tooltip desktop áp cả cá nhân; tên mục menu theo NR | N1 (AC-12, tooltip cá nhân), N3 (AC-07), N5, N10 |
| **GA-04** | Q-18 | Avatar tin trước ẩn **ngay** khi tin mới xuất hiện ở Đang gửi; giữ ẩn nếu tin mới Lỗi gửi | N3 (case M2 Đang gửi / Lỗi gửi) |
| **GA-05** | Q-11 | Hàng sticker: avatar dưới hàng = người xem của **sticker cuối**; menu từng sticker có `{N}` riêng | N1 (loại tin sticker), N5 |
| **GA-06** | Q-14 | TK nguồn khác (Y cùng workspace, Z workspace khác) là TK Zalo khác → **được** tính người xem tin X khi Zalo trả receipt | N2 (đối tượng đọc), N9 (dữ liệu cô lập) |
| **GA-07** *(mới)* | Q-25 | "Mobile" ở NRDX:30 = **app Gopany native Android + iOS**; web ở viewport hẹp (G036 BR28, 390px) kiểm như hồi quy hiển thị cảm ứng. Popup trên mobile là **popup giữa màn** theo NRDX:115 (dạng bottom sheet → `Chờ Q-12 (b)`) | N10, phần mobile của N6 (AC-11[4], AC-29) |

Nếu BA/Dev trả lời khác một giả định → rà lại toàn bộ case đã tính phủ thuộc các nhóm ở cột phải, vai test data và số liệu **trước** sign-off.

### 1.5 Thiết kế theo nhóm

**(a) N1 — Decision table BR-04 (NRDX:134) + §4.2 (NRDX:63-80).** Điều kiện: C1 tin cuối toàn hội thoại là tin gửi đi của TK nguồn X? · C2 trạng thái gửi {Đang gửi, Đã gửi, Lỗi gửi} · C3 có ≥ 1 người xem hợp lệ? · C4 đã thu hồi? · C5 loại hội thoại {cá nhân, nhóm}.

| # | C1 | C2 | C3 | C4 | Kỳ vọng ô dưới tin | Nguồn | Case ở |
|---|---|---|---|---|---|---|---|
| D1 | có | Đã gửi | không | không | *Đã gửi*, không avatar, không *Chưa đọc* | AC-01[1], AC-10 | N1 |
| D2 | có | Đã gửi | có | không | avatar thay *Đã gửi*; **không** chữ *Đã xem* | AC-01[2], AC-12[1] | N1 |
| D3 | có | Đang gửi | — | không | *Đang gửi*, không avatar | AC-02[1] (Dev throttle, Q-17) | N2 |
| D4 | có | Lỗi gửi | — | không | *Lỗi gửi* + thao tác gửi lại hiện có, không avatar | AC-02[2] | N2 |
| D5 | có | (đã gửi) | có, đọc **trước** thu hồi | có | avatar màu bình thường **dưới** nhãn thu hồi; không hiện lại *Đã gửi* | AC-12[2]; nhóm → AC-18 (N7) | N1 (cá nhân) / N7 (nhóm) |
| D6 | có | (đã gửi) | không | có | nhãn thu hồi, không avatar | NRDX:80 | N7 |
| D7 | không (sau tin X có tin khách / thành viên / thông báo) | — | có | — | không avatar dưới bất kỳ tin gửi đi nào; không gắn avatar lên tin nhận / thông báo | AC-06 | N3 |
| D8 | D4 → gửi lại thành công → receipt | | | | *Lỗi gửi* → *Đã gửi* → avatar | BR-04 + G003 §7 (QA bổ sung) | N1 |

× C5: **cá nhân** — avatar người nhận (n ∈ {0, 1}), không `+N`, không mục menu, click/chạm avatar không mở popup (AC-12, GA-03); **nhóm** — tối đa 3 avatar + `+N`.

**Boundary số người xem (nhóm):** 0 (D1) · 1 · 2 · **3** (đủ 3 avatar, không `+N`) · **4** (3 avatar + `+1`) · **7** (3 + `+4`, menu *7 người đã xem* — AC-03[2]) · 13 (3 + `+10`, `+N` hai chữ số) · rất lớn ≥ 100 (Dev seed — dạng `+N` / giới hạn `{N}` = `Chờ Q-07 (c)`). Assert **số lượng** avatar, `+N`, `{N}`, **tập** người — **không** assert 3 avatar nào / thứ tự (`Chờ Q-07 (a)`).
**Tên người xem (AC-04, NRDX:59):** EP {có tên gợi nhớ, chỉ tên Zalo}; tooltip một dòng *"Đã xem - {Tên}"* đúng người được hover cho **từng** avatar trong 3; tên dài trên một dòng (quan sát, ghi ❓ nếu cắt); đặt / đổi / gỡ tên gợi nhớ theo logic G032 hiện hành (khi popup đang mở → XP, Q-19 c); tooltip ở hội thoại cá nhân desktop (GA-03, nhóm B); mobile không có tooltip.
**Loại tin cuối (EP):** văn bản ngắn · văn bản dài tách phần (mốc **2.000 ký tự theo CR-004**, G003 BR03b/c cắt tại xuống dòng — mỗi phần là một tin, avatar theo **phần cuối**; TXT2500 = 2 phần, 3 phần nếu env còn mốc 1.000 cũ → ghi Note env) · ảnh đơn · file · sticker / hàng sticker (GA-05) · danh thiếp · tin trả lời · tin X gửi từ app Zalo. Tin *Xoá chỉ phía tôi* là tin cuối → `Chờ Q-09` (nhóm B). Cùng hiện avatar nhân sự đã đọc và avatar người nhận Zalo → `Chờ Q-02` (nhóm B).

**(b) N2 — EP nguồn × đối tượng đọc (BR-01, BR-03, NRDX:131-133).**
- Nguồn tin gửi đi: {nhân sự gửi qua Zalo Chat web, qua Zalo Chat mobile, TK X gửi trực tiếp từ **app Zalo** rồi đồng bộ về (NRDX:36, :55)} — mỗi nguồn ≥ 1 case avatar + menu `{N}` (GA-01).
- Đối tượng đọc: **tính** = người nhận Zalo khác (khách, thành viên), TK nguồn Y / Z (GA-06, Note câu điều kiện Q-14); **không tính** = TK X tự đọc trên app Zalo / thiết bị khác, nhân sự A và B dùng chung X mở hội thoại trên Zalo Chat (AC-02[3]), nhân sự dùng chung X mở trên mobile. AC-02[4]: 2 thành viên đọc → đúng *2 người đã xem*, không cộng X / A / B.
- Dedupe (AC-15): [1] đọc lại (đóng/mở lại hội thoại trên Zalo) · [2] đọc trên thiết bị thứ hai cùng TK · [3] receipt lặp (**Dev bơm**, Q-17) · [4] cập nhật lệch thứ tự: xác nhận gửi tới **sau** receipt → không về *Đã gửi*, không lùi mốc, không mất người (**Dev bơm**). Assert số trên menu, `Đã xem ({N})`, số avatar / `+N` đều không đổi.
- Cài đặt đã xem trên app Zalo (AC-28, BR-11 vế 3): bảng 5 dòng [1] TK nguồn đổi cài đặt · [2] A đổi sau khi đã được ghi nhận · [3] B (tắt) mở hội thoại → không thêm, **không** thông báo "B đã tắt" · [4] bật lại → không tự sinh người xem · [5] B tiếp tục có receipt → thêm B, cập nhật menu / danh sách / avatar nếu M cuối. Ghi trạng thái cài đặt **hai phía** trong Precondition từng case. TK nguồn tắt làm Zalo ngừng trả receipt người khác (Q-16 f) → XP quan sát.
- Âm tính BR-01 / §3.2: Zalo Chat không có toggle trạng thái đã xem, không đổi cài đặt Zalo (quan sát cài đặt trên app trước / sau).

**(c) N3 — State-transition vòng đời avatar (BR-05, BR-06, NRDX:69-80, :135-136).**
Trạng thái của tin gửi đi M: **S1** M cuối, *Đã gửi* · **S2** M cuối, avatar · **S3** M cuối thu hồi + avatar · **S4** M không còn cuối (không avatar; dữ liệu giữ, menu vẫn mở được).

| Từ | Sự kiện | Đến | Nguồn | Ghi chú |
|---|---|---|---|---|
| S1 | receipt hợp lệ | S2 | AC-01 | |
| S2 | X gửi M2 cùng phiên / từ phiên nhân sự B / **từ app Zalo** | S4 (M); M2 ở S1 | AC-05[1][2], BR-05 | M2 có người xem → avatar **chỉ** của M2 (AC-05[3]); dùng tập M1 = {R1, R2}, M2 = {R3} để phát hiện "mang avatar M1 sang M2" |
| S2 | M2 ở **Đang gửi** / **Lỗi gửi** | S4 (M) | GA-04 | Xoá / huỷ M2 lỗi → M có hiện lại? `Chờ Q-18` |
| S2 | khách gửi (cá nhân) / thành viên gửi (nhóm) | S4 | AC-06[1][2] | không gắn avatar lên tin nhận vào |
| S2 | thông báo hệ thống: **rời nhóm**, **đổi tên nhóm**, **thêm thành viên** | S4 | AC-06[3][4], BR-05 | không gắn avatar lên thông báo |
| S2 | thông báo khác (ghim/bỏ ghim, đổi ảnh nhóm, chuyển trưởng nhóm, cài đặt nhóm, nhắc hẹn, bình chọn) | ❓ | Q-08 (a) | `Chờ Q-08` |
| S2 | thành viên rời **im lặng** (X là trưởng nhóm / không phải) | ❓ | Đ-16, Q-08 (b) | `Chờ Q-08` |
| S2 | cuộn lên tải lịch sử rồi xuống | S2 | AC-07[1], BR-06 | không xác định tin cuối theo vùng màn hình |
| S2 | thêm / đổi / gỡ cảm xúc trên M (thành viên / nhân sự) | S2 | AC-07[2] | cảm xúc trên tin **cũ khác** cũng không ẩn (QA bổ sung) |
| S2 | chuyển hội thoại rồi quay lại; F5 | S2 | AC-22[1] (đếm N8) | |
| S3 | cuộn lên rồi xuống / cập nhật cảm xúc trên **tin hiện có khác** (tin thu hồi không thả được cảm xúc — G009 BR04) / F5 | S3 | AC-07 nhánh thu hồi | avatar dưới nhãn, màu bình thường |
| S3 | tin mới / thông báo mới sau tin thu hồi | S4 | BR-09 vế cuối | dữ liệu giữ |
| S4 | receipt mới cho M | S4 | AC-08 (đếm N8) | không hiện lại avatar |

Bất biến kiểm ở **mọi** chuyển: avatar không bao giờ "rơi" về tin gửi đi cũ hơn (BR-05, BR-06 "không đưa avatar về tin cũ khác"); đánh dấu đã đọc của nhân sự (G036 BR27) không ảnh hưởng.

**(d) N4 — Mốc đọc + thành viên mới (BR-07, BR-08, NRDX:137-138).**
- Bảng mốc: M1…M3 của X; R1 đọc đến M3 → R1 ∈ M1, M2, M3 (AC-13[1]); X gửi M4, R1 chưa đọc → avatar M3 ẩn, M4 *Đã gửi*, R1 ∉ M4 (AC-13[2]); R2 đọc đến M1 (mốc khác) → R2 chỉ ∈ M1; cá nhân: khách đọc đến tin cuối → mọi tin X trước được tính. Tin thu hồi **trước** lúc đọc không được tính (BR-07 vế 2 — đếm ở N7 AC-19).
- Mốc rơi vào tin thành viên khác / tin khách (Q-05 a, b) → `Chờ Q-05`; cảm xúc / trả lời không kèm receipt → không tính (giả định theo BR-01, Note Q-05 c).
- **Decision table thành viên mới:** {chưa mở, đã mở + có receipt} × {toggle "Thành viên mới xem được tin gửi gần đây" OFF, ON, tắt → bật lại, nhóm cần duyệt}. OFF: [1] chưa mở → không có trong danh sách (AC-14[1]); [2] mở → tính các tin X gửi **từ khi tham gia** đến mốc, không tính tin trước (AC-14[2]). **Chưa mở** ở mọi toggle → không tính (BR-08 vế 3, viết được). **Đã mở** với ON / bật lại / nhóm duyệt → `Chờ Q-06` (≈ 4 case).

**(e) N5 — Menu `{N}` + danh sách theo tin + chuyển tiếp (BR-02, BR-16, NRDX:86-97, :111, :132, :146).**
- Mục *{N} người đã xem*: chỉ ở menu tin **gửi đi** trong **nhóm** có ≥ 1 người xem; có icon mắt bên trái, không mũi tên menu con, hover không mở danh sách; **không** có ở tin 0 người xem, tin khách / thành viên gửi đến (§3.2 NRDX:41), menu tin cá nhân (AC-12). `{N}` = số TK Zalo khác nhau.
- AC-09: M1 = {A, B}, M2 = {A}, M1 không còn cuối → menu M1 *2 người đã xem* {A, B}, menu M2 *1 người đã xem* {A}; mở từ tin cũ phải cuộn tải lịch sử (QA bổ sung); không gộp.
- AC-25: tin nguồn có người xem → chuyển tiếp sang (i) nhóm khác, (ii) hội thoại cá nhân, (iii) chọn nhiều (G003 BR27) → tin đích *Đã gửi*, không có mục `{N}` cho tới khi có receipt riêng ở đích; khi có, danh sách đích chỉ người xem đích; tin nguồn giữ nguyên danh sách. Chuyển tiếp tin của **khách** (thành tin gửi đi của X ở đích) — QA bổ sung.
- Bình chọn / nhắc hẹn do X tạo có mục `{N}`? → `Chờ Q-08 (c)`.

**(f) N6 — Popup *Thông tin tin nhắn* (BR-14, NRDX:90-95, :115-125).**
- **Lối mở:** click avatar · click `+N` · click mục menu (menu đóng) → **cùng một** popup của **đúng** tin; ×{desktop, mobile chạm} (AC-11). Hover mục menu không mở.
- **Nội dung:** tiêu đề bên trái header + icon Đóng góc phải; vùng xem trước (người gửi, nội dung, thời gian gửi theo cách hiển thị tin hiện tại — Q-23: ảnh mẫu là minh hoạ) cho EP loại tin {văn bản ngắn, **văn bản dài** (cuộn riêng), ảnh, **cụm ảnh** (số chung), file, sticker, danh thiếp, tin trả lời, tin từ app Zalo, tin thu hồi (trạng thái thu hồi)}; *Đã xem ({N})* = `{N}` trong menu; mỗi mục **chỉ** avatar trái + tên phải (gợi nhớ / Zalo), **không** thời gian xem (AC-16); avatar màu bình thường kể cả tin thu hồi.
- **Boundary lưới 3 cột** (NRDX:93, :123): n = 1 · 2 · **3** (một hàng đủ) · **4** (hàng cuối 1) · **6** (hai hàng đủ — khớp ảnh mẫu) · **7** · 9 · **10** · ≥ 16 (danh sách cuộn trong vùng danh sách, header không cuộn mất — AC-29). Hàng cuối đúng số người còn lại; không giới hạn 3. Danh sách rất dài (≥ 100) = Dev seed (Q-17). Thứ tự trong lưới không assert (`Chờ Q-07 b`).
- **Duy trì / đóng:** rê chuột ra ngoài → còn (AC-23[1]); ✕ → đóng, giữ vị trí đang đọc + trạng thái sidebar + **nội dung đang soạn** (chữ + tệp đính kèm nháp) (AC-23[2]); đóng rồi mở M2 → chỉ dữ liệu M2 (AC-23[3]); chuyển hội thoại khi popup mở → đóng (AC-23[4], đường chuyển theo Q-13: bấm thông báo đẩy, back trình duyệt; không đường nào khả dụng → ghi "không tái tạo được"). Esc / click lớp phủ / nút back Android → `Chờ Q-12 (a)`; vùng xem trước bấm mở ảnh / tải file / nhảy tới tin → `Chờ Q-12 (c)`.
- **Khung nhìn:** popup giữa màn hình, chiều cao trong vùng hiển thị ở 1366×768, 1920×1080, mobile dọc (AC-29).

**(g) N7 — Thu hồi, cụm ảnh, BR-17 (NRDX:139-140, :147).**
- **State-transition thu hồi:** {có người xem trước thu hồi, chưa có} × {M cuối, M không cuối} × {nhóm, cá nhân} × {thu hồi từ Zalo Chat, từ app Zalo}. Có người xem + cuối → avatar dưới nhãn, màu bình thường (không xám / mờ — đối chiếu ảnh chụp với avatar tin chưa thu hồi), không hiện lại *Đã gửi* (AC-18[1]); không cuối → không avatar (AC-18[2]); chưa có người xem → không avatar (NRDX:80). Nội dung + nhãn thu hồi: "giữ như bản build trước" (Q-04, baseline Q-27). Ảnh thu hồi vẫn mở viewer (CRTH).
- **Menu tin thu hồi trong nhóm:** assert **chắc chắn** có `{N} người đã xem` + **không** Trả lời / cảm xúc / Chuyển tiếp. Vế "**chỉ** gồm": tin thu hồi **đang ghim** (Bỏ ghim — G014 BR04) `Chờ Q-03 (a)`; Chọn nhiều / Copy `Chờ Q-03 (b)`; tin thu hồi **không** người xem (menu rỗng?) `Chờ Q-03 (c)`; tin thu hồi cá nhân `Chờ Q-03 (d)`.
- **AC-19:** M1 thu hồi trước khi A đọc, sau đó M2; A đọc đến M2 → M1 không có A, không mục `{N}` nếu rỗng, nhãn thu hồi không đổi.
- **AC-20:** popup đang mở → thu hồi (từ phiên khác / app Zalo) → popup còn, vùng xem trước chuyển trạng thái thu hồi, số + danh sách giữ; mở lại menu: chỉ `{N}`.
- **Decision table BR-17 / AC-27** (cần **Dev bơm receipt có mốc thời gian**, Q-17): {receipt xác định đọc **trước** thu hồi, receipt chỉ xác nhận đọc tin **mới hơn**, dữ liệu **không đủ**} × {M còn cuối, M không còn cuối} → [1] thêm + menu tăng + avatar dưới nhãn nếu cuối / chỉ cập nhật danh sách nếu không cuối; [2] không thêm; [3] giữ danh sách. 6 ô = 6 case.
- **Cụm ảnh (BR-10, AC-21):** cụm = **các ảnh gửi trong một lần** (giả định tạm theo INTAKE Q-10 a); [1] một số + một danh sách chung, mỗi người một lần; [3] thu hồi toàn bộ → giữ danh sách, avatar dưới nhãn nếu cuối, menu chỉ `{N}`; [2] thu hồi **một phần** → `Chờ Q-10 (c)`; nội dung mới sau cụm → ẩn avatar, giữ dữ liệu.

**(h) N8 — Lưu bền, realtime, mất kết nối (BR-11…BR-13, NRDX:141-143).**
- **Lưu:** dữ liệu còn sau mở lại hội thoại, F5, đăng xuất / đăng nhập lại, trình duyệt khác, mobile (AC-22[1]); không hết hạn theo ngày (dữ liệu cũ ≥ N ngày — **Dev** đẩy thời gian / dữ liệu sẵn, Q-17); rời nhóm: A giữ trong M1, số không giảm, avatar M1 ẩn do thông báo rời (AC-17; rời im lặng `Chờ Q-08 b`).
- **Realtime nhiều phiên (AC-22[4], AC-26, BR-12):** phiên P1 (nhân sự A, desktop), P2 (nhân sự B, desktop khác), P3 (A hoặc B, mobile) cùng hội thoại; R mới đọc → cả 3 phiên cập nhật menu, `Đã xem ({N})`, lưới, avatar (nếu tin cuối) **không tải lại**, trong thời gian chờ cấu hình T (đề xuất ≤ 30 s, Q-22). Popup đang mở trên P1 nhận thêm B → *2 người đã xem* / *Đã xem (2)* không cần đóng-mở; biến thể tin thu hồi cần Dev (BR-17). Receipt cho M1 cũ (AC-08) → cập nhật danh sách M1, **không** hiện lại avatar M1, không đổi danh sách tin khác. Vị trí người mới trong 3 avatar → `Chờ Q-07 (a)`.
- **Bảng "không lùi" BR-12** (Dev bơm lệch thứ tự): {mốc đọc cũ tới sau mốc mới, receipt tới trước xác nhận gửi, receipt tới sau thu hồi, receipt trùng} → không lùi mốc, không xoá người, không về *Đã gửi*, không ghi đè thu hồi. (AC-15[4] đếm ở N2; các ô còn lại trace BR-12.)
- **Mất kết nối (BR-13, AC-22[2][3]):** TK X *Ngắt kết nối* (G003 E02) → user có quyền vẫn xem số + danh sách đã lưu; không tự thêm người xem; "Đồng bộ lại" (G031) sau khi kết nối lại → **không xoá** dữ liệu (an toàn mọi cách hiểu). Liên kết lại bằng QR = TK mới (G002 BR06) / receipt phát sinh trong lúc mất kết nối có được bù / "đồng bộ lại" là cơ chế nào → `Chờ Q-15 (b, c, d)`. Tạo mất kết nối có kiểm soát = Dev (Q-17).

**(i) N9 — Ma trận quyền + cô lập (BR-02, BR-15, AC-24, NRDX:132, :145, :176).**
Vai: **AD** (Admin W1), **A** (W1, được chia sẻ X), **C** (W1, **không** chia sẻ X, được chia sẻ Y), **D** (W1, chia sẻ X — dùng gỡ giữa chừng), **E** (W1, chia sẻ cả X và Y), **F** (W2, chia sẻ Z), **AD2** (Admin W2). Bề mặt: S1 avatar / `+N` dưới tin · S2 mục menu `{N}` · S3 popup · S4 popup **đang mở** khi mất quyền · S5 mở hội thoại bằng URL / link sâu · S6 request lấy danh sách người xem (khi có contract, Q-20e). Dữ liệu: nhóm **G3** có X, Y (W1) và Z (W2) + người nhận R1–R3; mỗi TK nguồn gửi một tin riêng; một người nhận đọc tất cả.
- **Dương tính:** A / AD thấy danh sách tin X — đúng tin, không trộn với tin Y / Z dù cùng nhóm (AC-24[1]); E chuyển giữa hội thoại G3 của X và của Y → hai danh sách khác nhau, không lẫn.
- **Âm tính:** C không có đường nào tới danh sách tin X (S1–S5); trong hội thoại của Y, tin của X là tin **đến** → không có mục `{N}` (§3.2); F / AD2 (W2) không thấy gì của W1 (AC-24[2]).
- **Mất quyền khi popup mở (AC-24[3]):** AD gỡ chia sẻ X khỏi D khi D đang mở popup → popup đóng, không còn hiển thị / tải thêm dữ liệu tin (kiểm cả DOM còn sót, nút back). Thời điểm đóng (ngay vs thao tác kế tiếp), các đường mất quyền khác (gỡ phân công hội thoại, khoá nhân sự, xoá TK Zalo — G002:140), "đóng **toàn bộ** popup" khi có popup chồng (Q-20 c), nhóm read-only sau rời / giải tán (Q-20 d) → `Chờ Q-20`.
- **Tầng request (S6):** lấy request thật từ app (HAR, DevTools Network), phát lại bằng phiên C (cùng W1, không chia sẻ X) / F (W2) / D vừa bị gỡ chia sẻ với ID tin của X. **Kỳ vọng chính tính phủ:** phản hồi **không chứa** số lượng, tên / ID người xem (AC-24[2]), D không được tiếp tục cung cấp thông tin (AC-24[3]). **Không assert** mã HTTP / dạng từ chối (`Chờ Q-20 (e)` chỉ phần này). Không tự chế endpoint / field — endpoint lấy từ request thật; cần Dev công bố cách client lấy danh sách (Q-17 #6) → chưa có thì `Blocked (Chờ Q-17)`, **không** phải `Chờ`. Case UI âm tính S1–S5 chạy ngay, không phụ thuộc S6.

**(j) N10 — Mobile & a11y.**
- **Bảng hành vi × nền tảng** {web desktop, web hẹp 390px, Android, iOS}: chạm avatar / `+N` / mục menu (long-press mở menu) → popup (nhóm); chạm avatar cá nhân → không popup (GA-03); không tooltip trên cảm ứng; popup trong khung nhìn, cuộn lưới bằng vuốt; xoay màn hình (XP). Hội thoại cá nhân trên mobile không có cách xem tên người xem → ghi nhận theo NR (Q-19 d, không phải defect). Dạng popup vs bottom sheet → `Chờ Q-12 (b)`.
- **a11y (web, axe qua Playwright + kiểm tay bằng bàn phím / trình đọc màn hình):** popup nhận focus khi mở, giữ focus trong popup, trả focus về phần tử đã mở khi đóng; ✕ có nhãn truy cập; `+N` là button có nhãn (vd "và N người khác"); avatar có tên thay thế (tooltip không là nguồn tên duy nhất); lưới đọc đúng thứ tự; mục menu `{N} người đã xem` thao tác được bằng bàn phím. NR không có yêu cầu a11y → mức nghiệm thu theo **Q-26** (mới).

### 1.6 Ma trận hồi quy (nhóm X)

| Mã | Nội dung | Spec đối chiếu | Ưu tiên | Ghi chú |
|---|---|---|---|---|
| **X-R1** | Ô trạng thái gửi: Đang gửi / Đã gửi / Lỗi gửi + Thử lại ở tin không phải tin cuối, tin dài tách phần (mỗi phần trạng thái riêng) | G003 §7, BR03b/c; **CR-004** (mốc 2.000); G036 BR24, E01 | Blocking | GA-02 (không `Đã nhận`); số phần đối chiếu baseline (Q-27) |
| **X-R2** | **Nhân sự đã đọc tin khách gửi đến** giữ nguyên; hai bộ avatar không lẫn | NRDX:14, :37; G003:249, :474 | Blocking | Đối chiếu baseline bản trước (Q-27); cùng hiện → `Chờ Q-02` |
| **X-R3** | Thu hồi ≤ 24h, ẩn sau 24h; nhãn + style thu hồi; mở ảnh / tải file thu hồi; ẩn react / reply / chuyển tiếp; **Bỏ ghim** tin thu hồi đang ghim | G003 BR06/E08/BR19; CRTH; G009 BR04; G014 BR04 | Blocking | Bỏ ghim → `Chờ Q-03 (a)` |
| **X-R4** | Menu tin thường: thêm `{N}` không làm mất mục cũ; menu tin cá nhân không đổi; menu tin khách không đổi | G036 BR21; G003 §10 | Blocking | |
| **X-R5** | Cảm xúc hiển thị đúng, không đè hàng avatar; thả / gỡ cảm xúc bình thường | G009 BR03; G036 BR23 | Cao | |
| **X-R6** | Cuộn / chuyển hội thoại: mở ở tin mới nhất, tải tin cũ không nhảy, mở lại hội thoại vừa xem hiện ngay; avatar không phá vị trí cuộn | G036 BR26, BR27 | Cao | |
| **X-R7** | **Tên gợi nhớ** ở các nơi cũ (danh sách hội thoại, header, panel, danh bạ, tìm kiếm, thành viên nhóm) không đổi | G032 BR01/BR04 | Cao | |
| **X-R8** | **Chuyển tiếp** (một tin, chọn nhiều) hoạt động như cũ | G003 UC-08, BR27 | Cao | Dữ liệu người xem ở đích → N5 |
| **X-R9** | **Thông báo hệ thống nhóm** (rời, rời im lặng, đổi tên, thêm thành viên…) hiển thị như cũ | G008 | Cao | |
| **X-R10** | Mobile: menu tin, long-press, ghim, thu hồi, gửi tin trên Android / iOS | G003, G036 BR28 | Cao | GA-07 |

Chạy lại **X-R1, X-R2, X-R3, X-R4** sau **mọi** lần Dev sửa. Ứng viên `wiki/qa/regression-suite/` khi ổn định.

## 2. Test types áp dụng

Intake: `lane = high-risk`; flags `security-test` (**hard gate**), `multi-tenant-isolation` (**hard gate**), `cross-service-e2e` (**hard gate**), `data-integrity`, `regression-scope`, `flaky-risk`. `testDepth` = Happy + Edge + Error đủ BR-01…BR-17 + AC-01…AC-29 + exploratory + a11y + automation regression.

| Type | Có? | Ghi chú |
|---|---|---|
| Acceptance (theo AC) | ✅ | Mỗi AC ≥ 1 case; nhóm N1–N9. AC-01…AC-29 phải có ≥ 1 case **không Chờ** (exit, mục 4.2) |
| System / E2E | ✅ | **Bắt buộc (hard gate `cross-service-e2e`)**. (1) Chuỗi thật: TK Zalo người nhận đọc trên app Zalo → avatar / menu / popup trên Zalo Chat; (2) **≥ 2 phiên + mobile** cùng hội thoại (BR-12); (3) tin X gửi từ app Zalo đồng bộ về; (4) system: decision table BR-04, state-transition N3/N7 trên dữ liệu thật + dữ liệu Dev bơm. Receipt bơm (Q-17) **bổ sung**, không thay chuỗi thật cho các AC lõi (mục 4.2) |
| Security (black-box) | ✅ | Hard gate `security-test` + `multi-tenant-isolation`: N9 ma trận vai × bề mặt × dữ liệu, mất quyền giữa chừng, 2 workspace, phát lại request (S6 — kỳ vọng "không lộ số lượng / tên" tính phủ; mã / dạng từ chối không assert, Q-20e; cần Q-17 #6 để chạy) |
| Regression | ✅ | `regression-scope`: X-R1…X-R10 (mục 1.6); X-R1…R4 chạy lại sau mỗi lần sửa |
| Exploratory | ✅ | `testDepth` sâu + `flaky-risk`. Charter XP: (1) gửi liên tiếp nhanh khi receipt đang về; (2) thu hồi + receipt gần như đồng thời; (3) client mất mạng (DevTools Offline) khi popup đang mở rồi có lại; (4) nhóm đông, `+N` lớn; (5) đổi tên gợi nhớ / người xem đổi tên Zalo / đổi avatar / xoá TK khi popup mở (Q-19 c, e); (6) xoay màn hình mobile, app chạy nền rồi mở lại; (7) nhiều tab cùng nhân sự; (8) TK nguồn tắt đã xem (Q-16 f); (9) hàng sticker (GA-05), tin dài tách phần; (10) mốc đọc khi tin cuối là tin thành viên khác (quan sát cho Q-05) |
| Accessibility (a11y) | ✅ | N10 mục 1.5-j; axe-core qua Playwright cho popup, `+N`, menu; kiểm tay bàn phím + trình đọc màn hình. Mức nghiệm thu theo Q-26 |
| Perf-smoke | ✅ | **Đo và ghi số, không assert** (Q-22): **PS-01** thời gian từ lúc người nhận đọc trên app Zalo → avatar hiện trên Zalo Chat (≥ 10 lần, ghi trung vị / max); **PS-02** thời gian mở popup với 10 / ≥ 100 người xem (seed); **PS-03** cuộn lưới ≥ 100 người (giật / trắng). Ghi env, mạng, thiết bị |
| API (REST-assured / Karate) | ☐ (có điều kiện) | **Automation** API chỉ khi Dev công bố contract (Q-20 e) → IDOR / cross-workspace ở N9 S6. Manual S6 chạy bằng phát lại HAR khi có Q-17 #6. Không bịa endpoint |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env (config inline):** local / staging / uat. **Chạy chính = staging** — bắt buộc nối **hub-chat-zalo với Zalo thật** (hard gate cross-service) và có công cụ Dev (Q-17); **uat** smoke N1 / N3 / N6 / N9 + X-R1…R4 trước go-live; **local** chỉ cho UI / a11y nếu Dev cấp dữ liệu người xem giả (không tính là bằng chứng cross-service).
- **Web desktop:** Chrome bản mới nhất (**chính**, toàn bộ); Edge hoặc Firefox bản mới nhất (**phụ**: smoke N1, N6, N9 + a11y); Safari macOS nếu team có máy (smoke popup). Độ phân giải 1366×768 và 1920×1080. **Web hẹp** 390px (G036 BR28) cho X-R10 / N10.
- **Mobile (GA-07):** app Gopany trên **1 Android thật + 1 iOS thật** (phiên bản OS ghi trong run); emulator / simulator chỉ cho layout. Ứng dụng **Zalo** trên thiết bị của người nhận.
- **Chưa có thông tin:** URL env, build, Dev assignee, Priority (NRDX:5-10); NR **Draft**. Chặn **thực thi**, không chặn viết case. Mỗi run ghi build/commit + "NR (2) Draft 30/10/2026".

### 3.2 Chiến lược dữ liệu test

> Tên tạm do QA đặt (dùng trong case); tài khoản thật điền khi được cấp (Q-24). **Không** dùng khách / TK / nhóm production hay nhóm có người thật ngoài team. Tin test gắn tiền tố `[QA-DXTG]`. **Receipt không xoá được** → mỗi case **tạo tin mới**, không dùng lại tin đã có người xem (trừ case cố ý dùng dữ liệu cũ); nhóm được dùng lại.

**Workspace + nhân sự (Gopany):**

| ID | Workspace | Vai / chia sẻ | Dùng để |
|---|---|---|---|
| AD | W1 | Admin | Gỡ chia sẻ giữa chừng, đối chứng |
| A, B | W1 | Nhân sự, **cùng** được chia sẻ X | AC-02 (A, B dùng chung X), realtime P1/P2 |
| C | W1 | Nhân sự, **không** chia sẻ X, được chia sẻ Y | N9 âm tính |
| D | W1 | Nhân sự, chia sẻ X (bị gỡ khi popup mở) | AC-24[3] |
| E | W1 | Nhân sự, chia sẻ cả X và Y | N9 cô lập 2 TK nguồn, Q-14 |
| AD2, F | W2 | Admin W2; nhân sự chia sẻ Z | `multi-tenant-isolation` âm tính |

**Tài khoản nguồn (TK Zalo thật, liên kết vào Gopany):** **X**, **Y** (W1, CONNECTED), **Z** (W2). X dùng được app Zalo trên điện thoại (gửi / thu hồi từ app, đổi cài đặt đã xem — AC-28[1]). **XQ** = TK nguồn **dự phòng** ở W1 (CONNECTED, chia sẻ cho A) chỉ dùng cho thao tác phá dữ liệu (kết nối lại bằng QR, xoá TK — Q-15, G002) → TK Zalo thật **thứ 13**.

**Người nhận (TK Zalo thật) — tối thiểu 9, đặt vai cố định:**

| ID | Vai trò dữ liệu | Cài đặt đã xem |
|---|---|---|
| R1 | Khách K của hội thoại cá nhân X ↔ R1; thành viên G1; **có tên gợi nhớ** (G032) | BẬT |
| R2 | Thành viên G1; **không** tên gợi nhớ | BẬT |
| R3 | Thành viên G1; **tắt / bật** trạng thái đã xem (AC-28) | đổi theo case |
| R4 | Thành viên G1; đăng nhập **2 thiết bị** (AC-15[2]) | BẬT |
| R5 | Thành viên G1; **rời nhóm** (AC-17) — chạy cuối đợt | BẬT |
| R6, R7, R8 | Thành viên G1 (đủ 7 người xem + 1 không xem cho AC-03, boundary 4 / 7) | BẬT |
| R9 | **Thành viên mới** (AC-14), chưa trong G1 / G2 lúc đầu | BẬT |

→ **Tối thiểu 13 TK Zalo thật** (3 nguồn + XQ dự phòng + 9 người nhận) + thiết bị / phiên Zalo cho từng người nhận + người thao tác. Boundary 13 / ≥ 16 / ≥ 100 người xem và AC-29 "nhiều người" → **Dev seed** (Q-17 mục 4) hoặc bổ sung TK nếu không có seed. Người nhận đọc bằng Zalo trên điện thoại; Zalo PC / web có phát receipt tương đương không → hỏi trong Q-24.

**Hội thoại / nhóm:**
- **P-K:** cá nhân X ↔ R1 (AC-12); **P-XY:** cá nhân X ↔ Y (Q-14, GA-06).
- **G1:** X là **trưởng nhóm**, toggle lịch sử **OFF**, thành viên R1–R8 (dùng cho N1/N3/N5/N6/N7/N8). Thông báo rời im lặng: X là trưởng nhóm → thấy (Đ-16).
- **G2:** X là thành viên thường, toggle lịch sử **ON** (Q-06 — case `Chờ`); dùng thêm R9.
- **G3:** X, Y (W1) và Z (W2) + R1–R3 (N9 cô lập, BR-02).
- **G4:** nhóm dùng một lần cho rời nhóm / đổi tên nhóm / thêm thành viên (AC-06[3][4], AC-17) để không phá G1 — test case chia thành **G4-a** / **G4-b** / "G4 mới" (bảng dưới).
- **G5:** nhóm **đích chuyển tiếp** (W1): X trưởng nhóm, R1, R3, toggle lịch sử OFF — khác G1 để phát hiện mang dữ liệu nguồn sang đích (AC-25).
- **GQ:** nhóm gồm XQ, R1, R2 (đã xem BẬT) — chỉ cho case phá dữ liệu của XQ.
- **Thứ tự đợt chạy:** thao tác **phá dữ liệu** (rời nhóm, thêm thành viên, đổi cài đặt đã xem, gỡ chia sẻ, Ngắt kết nối) đặt **cuối** đợt hoặc trên G4; thu hồi phải trong **24h** kể từ lúc gửi (G003 BR06).

**Loại tin cần có:** văn bản ngắn / dài (TXT990 dưới mốc; TXT2500 vượt mốc tách **2.000 ký tự CR-004** — env chưa áp CR-004 còn mốc 1.000 G003 BR03 thì số phần khác, ghi Note), ảnh đơn, cụm ảnh (một lần gửi nhiều ảnh), file, sticker + hàng sticker, danh thiếp, tin trả lời, tin chuyển tiếp, tin thu hồi, tin X gửi từ app Zalo; (`Chờ`) tin *Xoá chỉ phía tôi*, bình chọn / nhắc hẹn.

**Thời gian chờ receipt:** biến cấu hình **T_wait** (đề xuất 30 s, Q-22), poll đến khi xuất hiện hoặc hết T_wait; **không** assert theo giây. Ghi mốc giờ người nhận mở / đọc trên app Zalo và mốc giờ quan sát trên Zalo Chat (đồng hồ đồng bộ).

**Ký hiệu dữ liệu phát sinh ở test case** (định nghĩa đầy đủ ở mục *Quy ước dữ liệu* cuối `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md`; plan chỉ tóm tắt để dựng dữ liệu):

| Ký hiệu | Nghĩa | Dùng cho |
|---|---|---|
| **GN-R1** / **GN-R1b** / **GN-R2** | Tên gợi nhớ của R1 ("QA GN R1") / tên đổi tạm của R1 / tên gợi nhớ đặt mới cho R2 (R2 ban đầu không có); sau case phải đặt lại GN-R1, gỡ tên R2 | AC-04, G032, X-R7 |
| **TEN-DAI** | Tên gợi nhớ **đúng 40 ký tự** (biên trên G032 `n/40`) | Tên dài trên tooltip / lưới popup |
| **G4-a** / **G4-b** / "G4 mới" | Bản G4 dùng chung cho chuỗi rời nhóm / thêm thành viên (G4-a: R1, R2, R6, R7 + R8 thêm sau) và chuỗi rời nhóm im lặng của R5 (G4-b: R5, R6, R7, rời im lặng OFF); "G4 mới" = mỗi case một bản riêng, X trưởng nhóm, toggle OFF trừ khi ghi khác | AC-06[3][4], AC-17, Q-08 |
| **SEED-n** | Tin gửi đi của X (mặc định G1) được Dev seed đúng n người xem hợp lệ (n = 9, 10, 13, 20, 120, 150); **M-old31 / M-old400** = tin seed có dữ liệu người xem 31 / 400 ngày trước | Boundary lớn, AC-29, BR-11, PS-02/03 (Q-17 #4) |
| **RCPT(Rn, M, t)** | Receipt Dev bơm: Rn đã đọc tin M lúc t | AC-15[3][4], AC-27, BR-12 (Q-17 #1) |
| **ĐỌC(Rn[, H])** | Rn mở hội thoại H (mặc định G1) trên **app Zalo điện thoại**, cuộn tới tin mới nhất, giữ ≥ 5 s rồi thoát; chờ tới T_wait; ghi mốc giờ | Mọi case receipt thật |
| **IM** | Người nhận không được nêu **không mở** hội thoại test suốt case (kể cả trả lời / cảm xúc / trả lời nhanh từ thông báo); dạng `IM (chỉ R1, R2)` | Bảo toàn tập người xem |
| **XQ** / **GQ** | TK nguồn dự phòng W1 (TK thật thứ 13) / nhóm XQ + R1 + R2 — chỉ cho phá dữ liệu (QR, xoá TK) | Q-15, G002 |
| **IMG1** / **FILE1** / **ALB4** (ALB4-B) | 1 ảnh JPG ≤ 1 MB / PDF ≈ 200 KB / 4 ảnh gửi trong **một** thao tác (ALB4-B = bộ 4 ảnh khác) | EP loại tin, cụm ảnh BR-10 |
| **TXT990** / **TXT2500** | Văn bản 990 ký tự, 40 dòng (dưới mốc tách → một tin, "tin dài" AC-29) / 2.500 ký tự (vượt mốc tách: **2 phần theo CR-004**, 3 phần nếu env còn mốc 1.000 của G003 BR03b) | AC-29, tin dài tách phần, X-R1 |
| **t0** / **t_th** | Mốc giờ gửi tin / mốc giờ thu hồi (đồng hồ đã đồng bộ) | BR-17, AC-27 |
| **URL-G1** | URL thanh địa chỉ khi A mở G1 của X (và URL lúc popup mở nếu khác) | N9 S5 link sâu |

### 3.3 Cô lập tenant / tài khoản nguồn (BẮT BUỘC — hard gate `multi-tenant-isolation`)

1. **Dữ liệu tách theo tenant:** hai workspace W1 / W2 dựng riêng, mỗi bên Admin + nhân sự riêng; Z chỉ liên kết W2; không nhân sự nào thuộc cả hai workspace.
2. **Cùng một nhóm Zalo, ba TK nguồn (G3):** X, Y (W1), Z (W2) đều là thành viên → mỗi TK nguồn gửi tin riêng; mỗi danh sách người xem phải chỉ thuộc **đúng** (workspace, TK nguồn, hội thoại, tin) (AC-24, NRDX:176). Một người nhận đọc tất cả để cả ba tin cùng có dữ liệu → phát hiện trộn.
3. **Negative cross-tenant:** F / AD2 (W2) cố mở hội thoại / tin của X qua URL, link sâu, lịch sử trình duyệt; phát lại request lấy danh sách người xem của tin X bằng phiên W2 (cần Q-17 #6) → **không lộ số lượng hay tên** (tính phủ theo AC-24[2]); mã / dạng từ chối không assert (Q-20e). Tương tự trong cùng W1: C với tin X; D sau khi bị gỡ chia sẻ (AC-24[3]).
4. **Không rò qua cache phía client:** sau khi D bị gỡ chia sẻ / đăng xuất, kiểm popup, menu, DOM và nút back không còn danh sách.
5. Bằng chứng: screenshot từng phiên kèm tên workspace / nhân sự / TK nguồn; HAR cho case request.

### 3.4 Automation

- Định hướng theo config inline: **Playwright** (`e2eWeb`; nhiều browser context song song, mobile viewport, axe-core cho a11y) và **REST-assured** (`apiBe`) / **Karate** (`apiAlt`) cho API **chỉ khi** có Q-20e.
- **Giới hạn thật:** việc "người nhận đọc trên app Zalo" **không tự động hoá được** bằng Playwright → automation dựa vào (i) **receipt Dev bơm** (Q-17) hoặc (ii) **dữ liệu người xem đã ghi nhận sẵn** từ đợt manual (fixture tĩnh: hội thoại có tin với 0 / 1 / 3 / 4 / 7 người xem).
- **Ứng viên automation (Phase 4):**
  - **Playwright E2E:** N1 decision table D1/D2/D5 + boundary 0/1/3/4/7 trên fixture tĩnh; N3 chuyển S2 → S4 khi X gửi M2 từ chính Playwright; N5 menu `{N}` có / không; N6 ba lối mở cùng popup, lưới boundary, ✕ giữ nội dung đang soạn; N9 gỡ chia sẻ khi popup mở (context AD + context D); X-R1, X-R4.
  - **Có Dev bơm (Q-17):** N2 dedupe AC-15[3][4], N7 BR-17 6 ô, N8 bảng "không lùi" — data-driven.
  - **Playwright + axe:** popup, `+N`, mục menu.
  - **API:** N9 S6 — automation chỉ khi có contract Q-20e; manual S6 không chờ (phát lại HAR, Q-17 #6).
- **Manual:** mọi case cần người nhận đọc thật (chuỗi cross-service), mobile Android / iOS, cài đặt riêng tư Zalo, rời nhóm / thành viên mới, trình đọc màn hình, XP, PS-01.
- **Flaky:** không retry mù; chờ có điều kiện (poll tới T_wait); case hai phiên chạy lặp ≥ 3 lần trước khi đưa vào suite.
- Vòng này (Phase 2–3): viết plan + case; automation chỉ xác nhận ứng viên.
- `reportEvidence: true`: mọi run lưu screenshot / trace (video cho case realtime); ghi build, workspace, nhân sự, TK nguồn, người nhận, cài đặt đã xem hai phía, mốc giờ đọc và mốc giờ quan sát; HAR cho case request.

### 3.5 Phụ thuộc Dev / BA phải có trước khi **chạy**

| # | Phụ thuộc | Ai | Để chạy được | Ảnh hưởng nếu thiếu |
|---|---|---|---|---|
| 1 | **Bơm / phát lại receipt** (trùng, lệch thứ tự, trễ, có mốc thời gian đọc so với thu hồi) | Dev (Q-17) | AC-15[3][4], AC-27 (toàn bộ), bảng "không lùi" BR-12, biến thể thu hồi của AC-26 | AC-27 **không phủ được** → chặn sign-off; data-integrity không chứng minh được |
| 2 | **Tạo mất kết nối TK nguồn ↔ Zalo có kiểm soát + khôi phục** | Dev (Q-17, Q-15) | AC-22[2][3], BR-13 | Chỉ chạy được nhánh *Ngắt kết nối* có sẵn trên UI (nếu có) |
| 3 | **Throttle / giữ Đang gửi** đủ lâu | Dev (Q-17) | AC-02[1], GA-04 (M2 Đang gửi) | D3 không quan sát được |
| 4 | **Seed** nhóm đông / danh sách ≥ 100 người xem; dữ liệu người xem cũ ≥ N ngày | Dev (Q-17) | AC-29, `+N` lớn, PS-02/03, BR-11 không hết hạn | Boundary lớn chỉ tới số TK thật có |
| 5 | **Nơi xem log / bản ghi người xem theo tin** | Dev (Q-17) | Đối chiếu khi UI nghi sai (RK-03) | Defect khó phân định Zalo vs Gopany |
| 6 | **Contract / mô tả cách client lấy danh sách người xem** (tối thiểu: xác nhận request nào trong HAR là request lấy danh sách) | Dev (Q-17 #6; mã / dạng từ chối = Q-20 e) | N9 S6 (3 case phát lại request — tính phủ), API automation | S6 `Blocked (Chờ Q-17)`, **không** phải `Chờ`; chưa chạy được S6 → hard gate security mới phủ UI — user chấp nhận trước sign-off |
| 7 | **Build + env staging nối Zalo thật**, Dev assignee | Dev / BA | Mọi thực thi | — |
| 8 | **≥ 13 TK Zalo thật (gồm XQ dự phòng) + thiết bị + người cầm máy** | PO / Dev / QA lead (Q-24) | Mọi case cross-service | Hard gate cross-service không đạt |
| 9 | **Baseline bản build trước** (env cũ hoặc bộ ảnh chụp trước khi NR lên env) | Dev / QA (Q-27) | X-R2, nhãn thu hồi (Q-04) | So với spec thay vì so bản cũ — yếu hơn |
| 10 | Trả lời **Q-06** (toggle lịch sử BẬT) | BA | N4 nhánh ON / bật lại / duyệt | `Chờ`, không tính phủ |

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa` (be.done + fe.done); NR không có API contract. Entry thực tế:

1. **Build + env:** Dev báo xong NR trên **staging nối hub-chat-zalo + Zalo thật**; ghi build/commit + phiên bản NR "(2) Draft 30/10/2026" vào mọi run. NR đổi (BR/AC đánh số lại) → rà plan + case trước khi chạy.
2. **Dữ liệu mục 3.2 dựng được:** W1 / W2, nhân sự A…F, AD, AD2; TK nguồn X / Y / Z CONNECTED (+ XQ dự phòng); ≥ 9 người nhận thật có thiết bị (Q-24); nhóm G1–G5, hội thoại P-K, P-XY (GQ khi chạy case phá dữ liệu của XQ).
3. **Baseline hồi quy (Q-27) chụp TRƯỚC khi NR lên env** (X-R1…R10), nếu không có env bản cũ.
4. **Theo nhóm:**
   - N1, N3, N5, N6, N10, X: build + dữ liệu → chạy ngay (với GA-01…GA-07).
   - N2 (trừ AC-02[1], AC-15[3][4]), N4 nhánh toggle OFF, N7 (trừ AC-27), N8 (trừ bảng "không lùi", AC-22[2][3]): chạy ngay.
   - **Phần cần Dev** (mục 3.5 #1–#5): sau khi có công cụ (Q-17); trước đó `Blocked (Chờ Q-17)`.
   - **N9:** S1–S5 (UI) chạy ngay; S6 (tầng request) khi Dev cấp công cụ Q-17 #6 — trước đó `Blocked (Chờ Q-17)`; Q-20e chỉ bổ sung assert mã / dạng từ chối, không chặn chạy.
   - N4 nhánh toggle ON / bật lại / duyệt: sau Q-06.
5. Dev / BA đã nhận Q-01…Q-27 + Đ-01…Đ-23. Case `Chờ Q-nn` chạy khi có trả lời; **không chờ** để chạy case đã rõ.
6. **Perf-smoke:** env ổn định + seed (#4); ghi số, không gắn pass/fail (Q-22).

### 4.2 Exit (sign-off)

- **AC coverage = 29/29 AC có ≥ 1 case KHÔNG `Chờ`, đã thực thi, có evidence; BR coverage = 17/17.** Case `Chờ Q-nn` không tính phủ. Sign-off cần mọi `Chờ` đã đóng và thực thi, hoặc user ghi nhận loại / hoãn rõ ràng (vd "oos" khi câu hỏi phụ thuộc open question chưa chốt). **AC-27 phụ thuộc hoàn toàn công cụ Dev (Q-17 #1)** → không có công cụ = không đạt exit, trừ khi user ghi nhận hoãn. AC-14 phủ bằng nhánh toggle OFF; AC-22 phủ bằng [1][4] + [2][3] nhánh *Ngắt kết nối* / "Đồng bộ lại" không xoá dữ liệu.
- **Hard gate `cross-service-e2e`:** các AC lõi **AC-01, 03, 05, 06, 09, 11, 13, 18, 22[4], 26** có ≥ 1 case pass bằng **receipt thật từ Zalo** (người nhận đọc trên app Zalo), không chỉ bằng receipt bơm; có case trên ≥ 2 phiên + 1 mobile.
- **Hard gate `security-test` + `multi-tenant-isolation`:** mọi case N9 không `Chờ` pass; **không có** đường nào (UI, URL, link sâu, cache, back) lộ số lượng / tên người xem cho user không quyền hoặc workspace khác; không trộn danh sách giữa X / Y / Z trong G3. Phần S6 (tầng request, 3 case — **tính phủ**): pass với kỳ vọng "phản hồi không chứa số lượng / tên / ID người xem" (AC-24[2]/[3]); mã / dạng từ chối **không** là điều kiện exit (Q-20e). Chưa có công cụ Q-17 #6 → S6 `Blocked`, ghi rõ "chưa kiểm tầng request" và **user chấp nhận** trước sign-off.
- **`data-integrity`:** dedupe (AC-02[4], AC-15), "không lùi" BR-12, giữ dữ liệu (BR-11, AC-17, AC-22, AC-28), BR-17 pass — phần cần Dev pass qua công cụ, hoặc user ghi nhận.
- **Review (qa-reviewer) đạt ngưỡng `wiki/SCORING.md`:** total ≥ 85/100, không must-fix/block (critical/high), ⑤ Contradiction = 5, không finding thiếu evidence; nếu không → `loop-back`.
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: N1, N3, N7 (avatar / thu hồi sai là lỗi hiển thị lõi), N8 phần lưu + realtime, N9 (toàn bộ), X-R1…R4.
- **Điều kiện giả định:** mọi số phủ **có điều kiện GA-01**; thêm GA-02…GA-07 theo bảng mục 1.4. BA/Dev trả lời khác → rà lại case, dữ liệu **trước** sign-off.
- **Q chặn:** Q-06 đã đóng hoặc user chốt "oos"; Q-17 có công cụ hoặc user ghi nhận phần không chạy được; Q-24 đã cấp đủ TK.
- **Perf:** PS-01…PS-03 đã ghi số; chỉ là pass/fail khi Q-22 chốt. **a11y:** đề xuất axe **critical = 0** trên popup / menu / `+N` là điều kiện exit, serious ghi finding — chốt theo Q-26.
- **Evidence đầy đủ** cho mọi case pass (screenshot / trace / video realtime / HAR; build, workspace, nhân sự, TK nguồn, người nhận, cài đặt đã xem hai phía, mốc giờ).

## 5. Rủi ro / lane

- **Lane:** `high-risk` (INTAKE §3; gate áp quyết định thường trực của Hồng 2026-10-30 → tiếp Phase 2–3 shift-left).
- **Flags:** `security-test`, `multi-tenant-isolation`, `cross-service-e2e` (**3 hard gate**); `data-integrity`, `regression-scope`, `flaky-risk`.
- **Hard gates chạm:** `security-test` — bề mặt dữ liệu mới (danh sách TK Zalo đã xem từng tin) qua avatar / menu / popup, mất quyền giữa chừng (BR-15, AC-24); `multi-tenant-isolation` — dữ liệu theo workspace + TK nguồn + hội thoại + tin, kể cả nhiều TK nguồn cùng nhóm (BR-02, AC-24); `cross-service-e2e` — Zalo → hub-chat-zalo → Gopany → realtime nhiều phiên (BR-01, BR-12).

### 5.1 Ảnh hưởng tới test focus

- **`cross-service-e2e` →** mọi AC lõi phải có bằng chứng chuỗi thật (mục 4.2); receipt bơm chỉ bổ sung cho ca biên / thứ tự; ghi mốc giờ hai đầu.
- **`security-test` + `multi-tenant-isolation` →** N9 + mục 3.3: âm tính trên mọi bề mặt, G3 ba TK nguồn, hai workspace; kiểm cả cache / DOM / back sau mất quyền.
- **`data-integrity` →** N2 / N7 / N8: kiểm **số + tập** người ở menu, `Đã xem ({N})`, lưới, avatar đều khớp nhau; dữ liệu sau thao tác (mở lại, F5, phiên khác), không chỉ ngay lúc đó.
- **`regression-scope` →** nhóm X, chạy lại X-R1…R4 sau mỗi lần sửa.
- **`flaky-risk` →** T_wait cấu hình, poll; ca đua thời gian (thu hồi + receipt, gửi nhanh) để manual / XP; lặp ≥ 3 lần case hai phiên; tách "Zalo không phát receipt" (Blocked) khỏi "Gopany không hiển thị" (defect) bằng log Dev (#5).

### 5.2 Q / giả định ảnh hưởng nhóm nào (Q-01…Q-23 xem INTAKE §8, không chép lại)

| Q / GA | Mức | Nhóm ảnh hưởng | Cách xử lý trong plan |
|---|---|---|---|
| **Q-06** | **CHẶN** | N4 | Thành viên mới đã mở hội thoại khi toggle ON / bật lại / nhóm duyệt: viết đủ, `Chờ Q-06` (≈ 4), không tính phủ; AC-14 phủ bằng nhánh OFF |
| **Q-17** | **CHẶN thực thi** | N2, N6 (seed), N7 (AC-27), N8, N9 (#5 log, #6 tầng request S6) | Case viết đủ (≈ 25), không `Chờ`; chạy chưa có công cụ → `Blocked (Chờ Q-17)` |
| **Q-16 → GA-01** | MỘT PHẦN, toàn cục | Mọi nhóm | Giả định minh bạch; số phủ có điều kiện GA-01 |
| Q-01 → GA-02 | MỘT PHẦN | N1, N3, N4 | Giả định; đổi kỳ vọng 4 AC nếu BA giữ `Đã nhận` |
| Q-02 | MỘT PHẦN | X-R2, N1 (nhóm B) | Hồi quy so baseline; cùng hiện hai bộ avatar `Chờ` |
| Q-03 | MỘT PHẦN | N7, X-R3 | Assert phần chắc chắn; vế "chỉ gồm" (ghim, chọn nhiều, không người xem, cá nhân) `Chờ` |
| Q-04 | KHÔNG CHẶN | N7, N1 (D5) | Nhãn thu hồi "giữ như bản trước" (Q-27) |
| Q-05 | MỘT PHẦN | N4 | Mốc rơi vào tin không phải tin gửi đi `Chờ`; XP quan sát |
| Q-07 | MỘT PHẦN | N1, N6, N8 | Assert số lượng + tập; thứ tự / `+N` rất lớn `Chờ` |
| Q-08 | MỘT PHẦN | N3, N5, N8 | Rời / đổi tên / thêm TV viết đủ; loại khác, rời im lặng, bình chọn `Chờ` |
| Q-09 | MỘT PHẦN | N1 (nhóm B) | `Chờ Q-09` |
| Q-10 | MỘT PHẦN | N7 | Cụm = một lần gửi; thu hồi một phần `Chờ` |
| Q-11 → GA-05 | KHÔNG CHẶN | N1, N5 | Giả định |
| Q-12 | MỘT PHẦN | N6, N10 | ✕ + rê chuột viết đủ; Esc / lớp phủ / back / bottom sheet / tương tác vùng xem trước `Chờ` |
| Q-13 | KHÔNG CHẶN | N6 | Đường chuyển hội thoại tạm: thông báo đẩy, back |
| Q-14 → GA-06 | MỘT PHẦN | N2, N9 | Giả định Y / Z được tính |
| Q-15 | MỘT PHẦN | N8 | *Ngắt kết nối* + "không xoá" viết đủ; QR / bù receipt / cơ chế đồng bộ `Chờ` |
| Q-18 → GA-04 | KHÔNG CHẶN | N3 | Giả định; xoá M2 lỗi `Chờ` |
| Q-19 | KHÔNG CHẶN | N1, N6, N10, XP | Theo NR + G032; đổi tên khi popup mở → XP |
| Q-20 | MỘT PHẦN | N9 | Gỡ chia sẻ khi popup mở viết đủ; thời điểm đóng (b), đường mất quyền khác (a), nhiều popup (c), read-only (d) `Chờ`; **tầng request (e): tính phủ** với kỳ vọng "không lộ số lượng / tên", chỉ mã / dạng từ chối không assert |
| Q-21 → GA-03 | KHÔNG CHẶN | N1, N3, N5, N10 | Giả định |
| Q-22 | KHÔNG CHẶN | N8, XP | T_wait đề xuất 30 s; perf ghi số |
| Q-23 | KHÔNG CHẶN | N6 | Vùng xem trước = cách hiển thị tin trong hội thoại |
| **Q-24** *(mới)* | **CHẶN thực thi** | Mọi case cross-service | Mục 5.3 |
| **Q-25 → GA-07** *(mới)* | MỘT PHẦN | N10, N6 (mobile) | Giả định app native; dạng popup mobile `Chờ Q-12 b` |
| **Q-26** *(mới)* | KHÔNG CHẶN | N10, exit | Đề xuất axe critical = 0 |
| **Q-27** *(mới)* | KHÔNG CHẶN | X, N7 | Chụp baseline trước khi NR lên env |

Q gửi BA/Dev song song; trả lời sau → qa-test-case-writer cập nhật case `Chờ` → đóng + tính phủ.

### 5.3 Câu hỏi MỚI phát sinh ở plan (đánh tiếp từ Q-24)

#### Q-24 — Ai cấp tài khoản Zalo thật + thiết bị cho người nhận; Zalo PC / web có phát receipt như app điện thoại?   [CHẶN thực thi — PO / Dev / QA lead]
- **Vì sao:** hard gate `cross-service-e2e` cần chuỗi thật; mục 3.2 cần **tối thiểu 13 TK Zalo thật** (X, Y, Z + **XQ** dự phòng cho case kết nối lại QR / xoá TK + R1…R9), mỗi người nhận một thiết bị / phiên Zalo và người thao tác cùng lúc. BR-07 / BR-08 nói "mở hội thoại trên **ứng dụng** Zalo" (NRDX:137-138).
- **Hỏi:** (a) Nguồn TK (SIM test, TK nội bộ) và được phép dùng TK cá nhân nhân viên không? (b) Đọc trên Zalo PC / chat.zalo.me có cho receipt tương đương app điện thoại (để giảm số điện thoại cần)? (c) Giới hạn của Zalo khi tạo nhóm / gửi nhiều tin / thêm-xoá thành viên liên tục (nguy cơ khoá TK)?
- **Ảnh hưởng:** mọi case cần receipt thật. Thiếu → chỉ chạy được trên receipt bơm → **không đạt hard gate** cross-service.

#### Q-25 — "Mobile" trong NR là app Gopany native (Android / iOS) hay web mobile; có thiết kế mobile cho avatar / popup?   [MỘT PHẦN — BA]
- **Trích:** "web desktop và mobile" (NRDX:30); popup "giữa màn hình… trên desktop và mobile" (NRDX:115); ảnh UI chỉ desktop (RK-09).
- **Hỏi:** (a) Nền tảng mobile phải nghiệm thu? (b) Có Figma mobile (vị trí avatar dưới tin, `+N`, menu long-press, popup)?
- **QA tạm:** GA-07 (app native Android + iOS, web hẹp làm hồi quy). Dạng popup → `Chờ Q-12 (b)`.

#### Q-26 — Mức nghiệm thu a11y cho popup / avatar / `+N`?   [KHÔNG CHẶN — BA / QA lead]
- **Vì sao:** NR không có yêu cầu a11y; intake đưa a11y vào in-scope.
- **Hỏi:** Vi phạm axe mức nào là defect chặn (critical / serious)? Có yêu cầu trình đọc màn hình không?
- **QA tạm:** axe **critical = 0** là điều kiện exit; serious và kiểm tay ghi finding mức Usability, không chặn.

#### Q-27 — Có giữ env / build bản trước khi NR lên để làm baseline hồi quy?   [KHÔNG CHẶN — Dev / QA lead]
- **Vì sao:** X-R2 ("nhân sự đã đọc" giữ nguyên — không có đặc tả, Q-02) và nhãn thu hồi (Q-04) chỉ assert được bằng "giống bản trước".
- **Hỏi:** Env cũ còn chạy song song không; nếu không, QA chụp baseline trên staging trước khi deploy NR (cần Dev báo trước thời điểm deploy).
- **QA tạm:** chụp baseline X-R1…R10 trước deploy; không có baseline → so theo spec hiện hành, Note "không có baseline".

### 5.4 Rủi ro riêng của plan (RK-01…RK-10 xem INTAKE §10)

| # | Rủi ro | Mức | Giảm thiểu |
|---|---|---|---|
| RP-01 | **Receipt không xoá được** → dữ liệu test "tiêu hao"; chạy lại case phải tạo tin / nhóm mới | Cao | Mỗi case tạo tin mới `[QA-DXTG]`; nhóm dùng một lần (G4) cho thao tác phá dữ liệu; thứ tự đợt chạy mục 3.2 |
| RP-02 | **Zalo khoá / giới hạn TK test** do gửi nhiều, tạo nhóm, thêm / xoá thành viên liên tục | Cao | Giãn nhịp thao tác, không automation gửi qua Zalo thật hàng loạt; Q-24 (c); TK dự phòng |
| RP-03 | **Phụ thuộc nhiều người cầm máy cùng lúc** (đọc đúng thời điểm, đúng mốc) → chi phí phối hợp, sai thao tác làm hỏng dữ liệu | Trung bình | Kịch bản phiên chạy theo lô (mỗi lô một nhóm, người nhận có checklist "đọc đến tin nào"); quay màn hình phía người nhận làm evidence |
| RP-04 | **Không phân định được lỗi Zalo vs Gopany** khi avatar không hiện | Cao | Log / bản ghi người xem (Dev #5); case ghi `Blocked` khi Dev xác nhận Zalo không phát receipt (GA-01) |
| RP-05 | **Hard gate cross-service bị "lách" bằng receipt bơm** | Trung bình | Exit 4.2 yêu cầu receipt thật cho 10 AC lõi |
| RP-06 | **Hard gate security chỉ phủ UI** nếu Dev không cấp công cụ / xác nhận request lấy danh sách (Q-17 #6) → 3 case S6 `Blocked` | Trung bình | S6 thiết kế không phụ thuộc Q-20e (chỉ không assert mã từ chối); ghi rõ ở exit; user phải chấp nhận trước sign-off |
| RP-07 | **NR Draft** — BR/AC có thể đánh số lại (tiền lệ EPIC-SĐT) | Thấp–TB | Ghi phiên bản đọc "(2) 30/10/2026" trong plan + run; rà khi file đổi |
| RP-08 | **Ước lượng ~264 case** lớn so với nguồn lực chạy manual cross-service | Trung bình | Ưu tiên chạy Blocking trước (mục 4.2); automation trên fixture tĩnh cho N1/N5/N6; XP gói theo charter |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md` (Phase 3; mã case `DXTG`)
- Test runs: `wiki/qa/test-runs/NR-DA-XEM-TIN-GUI_*.md`
- Intake: `wiki/qa/intake/INTAKE-NR-DA-XEM-TIN-GUI.md`
- AC-source: `tailieu/[NR] [ZALO CHAT] Hiển thị người đã xem tin nhắn gửi đi (2).md` (dòng 1–190)
- Ảnh UI: `wiki/qa/features/NR-DA-XEM-TIN-GUI/ui-popup-thong-tin-tin-nhan.png`
- Spec phụ thuộc: `tailieu/` G003 · **CR-004** (mốc tách 2.000) · G036 · CR thu hồi ảnh/file (1) · G014 (2) · G009 · G032 (1) · G008 · CR lịch sử nhóm (1) · G002 · G006 · G031
- FEAT: **chưa tồn tại** — khi BA/orchestrator tạo `wiki/features/FEAT-<NNN>.md`, backfill `feature:` và tick row "Test plan".

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-04 | QA (qa-test-planner) | Tạo test plan lần đầu (Phase 2) từ INTAKE-NR-DA-XEM-TIN-GUI: scope black-box BR-01…BR-17 / AC-01…AC-29 / §4.2 / §4.3 / §5 + quy tắc không có AC (tin từ app Zalo…), out-of-scope §3.2 + dev-owned; 9 nhóm theo BR (N1–N9) + N10 mobile/a11y + X hồi quy R1–R10 + XP exploratory/perf-smoke; kỹ thuật: decision table BR-04 + BR-17 + thành viên mới, state-transition vòng đời avatar + thu hồi, boundary số người xem 0/1/3/4/7/13 và lưới 3 cột, EP nguồn × đối tượng đọc, ma trận quyền vai × bề mặt × dữ liệu; ước lượng ≈ 264 case (≈ 48 Chờ, ≈ 22 cần công cụ Dev); giả định GA-01…GA-06 + GA-07 mới; 4 Q mới Q-24…Q-27; chiến lược dữ liệu (≥ 12 TK Zalo thật, W1/W2, X/Y/Z, nhân sự A…F, nhóm G1–G4) + cô lập tenant; phụ thuộc Dev #1–#10; entry/exit (29/29 AC không Chờ, receipt thật cho 10 AC lõi, N9 không rò rỉ, SCORING ≥ 85). Không có FEAT → bỏ verify claim, không tick §4.4. status Ready. |
| 2026-11-04 | QA (qa-test-planner) | Cập nhật sau review Phase 3: (1) tầng request N9 S6 đổi từ `Chờ Q-20` → **tính phủ** (kỳ vọng "không lộ số lượng / tên" theo AC-24[2]/[3]), chỉ mã / dạng từ chối không assert (Q-20e), cần công cụ Dev Q-17 #6 → `Blocked` thay vì `Chờ` — sửa §1.1, §1.3 (N9 ≈ 4 Chờ, tổng ≈ 45, Q-17 ≈ 25), §1.5-i, §2, §3.3, §3.4, §3.5 #6, §4.1, §4.2, §5.2, §5.4 RP-06; (2) §3.2 thêm bảng ký hiệu dữ liệu từ test case (GN-R1/R1b/R2, TEN-DAI 40, G4-a/G4-b, G5, SEED-n, RCPT, ĐỌC, IM, XQ/GQ, IMG1/FILE1/ALB4, TXT990/TXT2500, t0/t_th, URL-G1); XQ = TK thật thứ 13 → Q-24 / §3.5 #8 / §4.1 tối thiểu **13** TK; (3) mốc tách tin dài theo **CR-004 (2.000)**, ghi chú env còn mốc 1.000 (§1.5-a, §1.6 X-R1, §3.2, §6). |
