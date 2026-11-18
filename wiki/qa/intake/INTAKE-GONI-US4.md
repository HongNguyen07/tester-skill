---
featureId: GONI-US4
caseCode: GNDL
title: "[GONI] US4 – Đặt lịch cho Goni (app mobile Gopany, React Native, Android + iOS)"
sourceDoc: "tailieu/[GONI] US4 - Đặt lịch cho Goni.md (DRAFT – chờ review, 16/11/2026; 177 dòng; 18 BR, 50 AC, 8 Open Question chưa có kết quả; màn G1–G13; cột Mã lỗi BE trống; Phụ trách chưa gán)"
specDependencies: "EPIC-SĐT bản final 19/10: US7 Hạn mức ChatGoni (BR1–BR6, BR9, BR10, AC7–AC9, AC19, AC20, màn 16) · US8 Admin cấu hình hạn mức (Daft; BR1–BR3, ngoài phạm vi, §8) — thư mục export (2) · GONI US3 (DRAFT 16/11): menu trái AC8, BR7 / BR8 xoá kéo theo lịch, BR13 công tắc thông báo, AC32 / AC40 / AC43, E7, E9 — kèm INTAKE-GONI-US3.md"
uiReference: "KHÔNG đọc được: wireframe artifact claude.ai 3rCNMUEwiCTNz6eDRNz1D6 (hàng G); Figma G1–G13 chưa có (spec §8 Dependencies); bảng 'Lịch mới' chưa thiết kế. Có: mô tả chữ §5 bảng màn + đoạn 'Ghi chú QA' chép lại ảnh user flow (US4:41-42; ảnh attachments/fb823708-9a79-4db5-83cf-c154502bd08c.png)"
outline: "chưa có đường dẫn"
createdBy: QA
createdAt: 2026-11-17
updatedBy: QA
updatedAt: 2026-11-18   # Q-33…Q-61 và GA-19…GA-32 (Hồng duyệt 17/11); 18/11 sửa SF-2 review: 486 case, ID case hiện hành theo ID-MAP
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực → tiếp Phase 2–3 shift-left
lane: high-risk
---

# INTAKE — GONI-US4 Đặt lịch cho Goni (Android + iOS)

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case.
> **Quy ước trích dẫn:** `US4:<dòng>` = file US4 trong `tailieu/` (BR n ở dòng 65+n; AC1–AC9 dòng 92–100, AC10–AC12 dòng 102–104, AC13–AC22 dòng 106–115, AC23–AC28 dòng 117–122, AC29–AC36 dòng 124–131, AC37–AC42 dòng 133–138, AC43–AC47 dòng 140–144, AC48–AC50 dòng 146–148; bảng màn G dòng 48–60; Dependencies dòng 152–157; Open Question OQn ở dòng 162+n, tức dòng 163–170; "Ghi chú QA" chép ảnh user flow dòng 41–42). `US3:<dòng>` = file US3 Goni trong `tailieu/` (BR n ở dòng 63+n; AC8 dòng 93, AC32 dòng 121, AC40 dòng 131, AC43 dòng 135, OQ2 dòng 151). `US7:` / `US8:` = story EPIC-SĐT cùng tên trong thư mục export (2). `OQn` = Open Question số n của US4 (khi nói OQ của US3 sẽ ghi "OQn US3"). `INTAKE-US3:Q-nn / GA-nn` = Q / GA trong `wiki/qa/intake/INTAKE-GONI-US3.md`.
> **Quy ước project đã áp dụng (như `INTAKE-GONI-US3.md`):** (1) Không FEAT spine, không `.project-config.yml` → config inline; featureId = `GONI-US4`, mã case 4 chữ = `GNDL`; không claim, không tick FEAT §4.4. BR1–BR18 + AC1–AC50 là AC-source → không `blocked-no-ac`. (2) File trong `tailieu/` là bản hiện hành; tài liệu được dẫn mà không có trong `tailieu/` (Goni US1 — thẻ lựa chọn "US1 BR13" và hỏi đáp; Figma G1–G13; wireframe artifact; màn "Tuỳ chỉnh…" / "Bỏ thay đổi?" OQ8; nội dung 4 mẫu gợi ý OQ7) = **chưa có tài liệu** → gap / Q, không bịa. (3) Trục truy vết: BR1…BR18 kèm bảng AC1…AC50 → BR. (4) Q chặn một nhóm case → Expected ghi `Chờ Q-nn`; Q chặn rộng → giả định minh bạch GA-nn kèm điều kiện (§9), không tự chốt thay BA. (5) Gate high-risk: nếu quyết định thường trực của Hồng còn hiệu lực thì parent tiếp Phase 2–3 shift-left, case chờ Q ghi `Chờ Q-nn`, Q chặn rộng → GA, không `Chờ` hàng loạt. (6) Không nạp `qa-testcase-mobile`; không viết chuỗi payload XSS / injection nguyên dạng (chỉ mô tả bằng lời). (7) Không bịa mã lỗi BE (cột trống).

## 1. Nguồn và AC-source (B1)

### 1.1 AC-source

- **AC-source = US4**: §6 BR1–BR18 (`US4:66-83`), §7 AC1–AC50 dạng tình huống → kết quả mong đợi (`US4:92-148`), bổ trợ §3 Scope (`US4:21-35`), §4 User flow + "Ghi chú QA" (`US4:41-42`), §5 bảng màn G1–G13 (`US4:48-60`). Chữ hiển thị nằm nguyên văn trong dấu "…" của AC → đủ suy ra kỳ vọng. **Không `blocked-no-ac`.**
- **Tình trạng spec:** DRAFT – chờ review (`US4:3`); Phụ trách chưa gán (`US4:5`); **8 Open Question chưa có kết quả** (`US4:163-170`); cột "Mã lỗi BE" trống toàn bộ; Figma G1–G13 chưa có (`US4:156`); wireframe chỉ có ở artifact claude.ai không đọc được từ phiên này → **không kiểm được bố cục / màu / khoảng cách**, chỉ kiểm chữ + hành vi theo mô tả. Câu "Số lịch tối đa 5" ghi "số tạm" (`US4:73`), BR17 ghi "đề xuất" (`US4:82`) → có thể đổi khi BA chốt OQ. Ghi ngày đọc 17/11/2026 trong plan.
- **Tài liệu không có trong `tailieu/`:** Goni US1 (thẻ lựa chọn `US4:93`, hỏi đáp; tên cuộc trò chuyện, header chat), Figma / wireframe G1–G13, bảng "Lịch mới" (`US4:156`), màn "Tuỳ chỉnh…" và hộp thoại "Bỏ thay đổi?" (OQ8 `US4:170`), nội dung 4 mẫu gợi ý (OQ7 `US4:169`). → Q-19, Q-20, Q-27, Q-30; GA-16.
- **BR không có AC riêng (case ghi Trace theo BR):** **BR6** (múi giờ UTC+7), **BR11** (thử lại 3 lần / 15 phút + thẻ lỗi + nút "Chạy lại" + không tính hạn mức), **BR17** (tự tạm dừng sau 5 lần không xem). **BR có vế không AC:** BR7 vế "hai lần chạy cách nhau ≥ 1 giờ"; BR9 vế "chạy lỗi không tính" và "câu đặt lịch ở G1 tính 1 câu" (AC9 còn nói ngược); BR4 vế "lịch lặp không tự hoàn thành"; BR12 vế "máy chưa cấp quyền thì không gửi" và cắt tóm tắt 100 ký tự; BR13 vế "tối đa 1 lần cho mỗi lịch / không hiện lại sau khi đã cấp quyền"; BR15 vế "hiệu lực từ lần chạy kế tiếp, kết quả cũ không đổi"; BR16 vế "xoá cuộc trò chuyện thì xoá lịch" (thuộc US3 AC32 / AC33); BR18 vế "BE tính, app không tự tính" (AC20 / AC33 / AC37 chỉ phủ gián tiếp). 15/18 BR có ≥ 1 AC (BR15, BR18 gián tiếp); **BR6, BR11, BR17 không có AC nào**.

### 1.2 Spec liên quan đã đọc (chỉ phần dẫn)

| Spec | Có trong `tailieu/`? | Dùng để |
|---|---|---|
| US7 Hạn mức ChatGoni | Có (final 19/10) | **BR2 cách đếm: 1 câu = 1 tin nhắn người dùng gửi và được ChatGoni trả lời thành công** (`US7:59`) ← US4 BR9 "tính 1 câu theo US7 BR2" nhưng lần chạy lịch không có tin người dùng gửi; **BR1 khung 5 giờ bắt đầu từ câu hỏi đầu tiên khi chưa có khung** (`US7:58`) ← lịch chạy / đặt lịch khi chưa có khung; BR3 / BR4 mặc định 3 / 30 câu (`US7:60-61`), **BR4 "Pro tính chung hạn mức"** + US8 ngoài phạm vi "cấu hình theo từng chế độ" (`US8:17`) → hạn mức không phân theo chế độ → OQ3 chỉ còn ảnh hưởng chất lượng / thời gian; BR5 app chỉ hiện % và giờ làm mới (`US7:62`); BR6 SĐT cũ chưa xác thực = chưa xác thực (`US7:63`); **màn 16** thẻ hết hạn mức trong ChatGoni, 2 biến thể (chưa xác thực: thẻ + nút "Xác thực số điện thoại"; đã xác thực: thông báo "Hạn mức sẽ làm mới lúc HH:MM", không có nút) (`US7:48`, AC7 `:83`, AC8 `:84`) ← US4 AC31 / AC49 "màn hết hạn mức theo US7"; AC9 "đến giờ làm mới ô chat mở lại, % về 0" (`US7:85`); BR10 / AC20 BE từ chối khi gọi API trực tiếp lúc hết hạn mức (`US7:67`, `:98`); §8 môi trường test rút ngắn khung + hạn mức nhỏ (`US7:105`) |
| US8 Admin hạn mức | Có (Daft) | Chỉ **3 giá trị cho chat** (câu chưa xác thực · câu đã xác thực · độ dài khung giờ) (`US8:41`); **không có** số lịch tối đa, số lần thử lại (US4 §8 `US4:155` giả định có); BR3 "hiệu lực từ khung tiếp theo hoặc ngay" chưa chốt (`US8:43`, `:59`) |
| GONI US3 | Có (DRAFT 16/11) | Điểm giao với US4: AC8 menu trái "Lịch đã đặt" (`US3:93`), BR7 / BR8 xoá kéo theo lịch (`US3:70-71`), AC32 cảnh báo khi xoá (`US3:121`), AC40 / E7 "Lịch đã đặt của cuộc trò chuyện này" (`US3:131`, `:55`), AC43 (`US3:135`), BR13 hai công tắc thông báo (`US3:76`), BR1 "chưa gửi câu nào thì không lưu" (`US3:64`), BR2 thứ tự (`US3:65`), §8 (`US3:141`), OQ2 (`US3:151`) — xem §4.3 |
| US1 Goni, Figma G1–G13, wireframe, "Lịch mới", "Tuỳ chỉnh…", "Bỏ thay đổi?", 4 mẫu gợi ý | **Không** | Xem §1.1 |
| US2 Epic SĐT (OTP) | Có nhưng **US4 không dẫn** trong nội dung (chỉ ghi ở lịch sử đổi tên `US4:176`) | Không đọc |

## 2. Trục truy vết

### 2.1 Business Rule (trục chính) — 18

| BR | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| BR1 | Cách tạo | (a) gõ yêu cầu có thời gian trong hội thoại, Goni tự nhận ra, đặt ngay, **không có bước xác nhận**, sửa / xoá qua chip; (b) "+ Lịch mới" hoặc mẫu gợi ý ở trang Lịch đã đặt | `US4:66` |
| BR2 | Một lịch gồm | Tên 1–60 ký tự · nội dung 1–1.000 ký tự · kiểu lặp · ngày bắt đầu · giờ (bước 5 phút) · bật/tắt thông báo · trạng thái · cuộc trò chuyện gắn | `US4:67` |
| BR3 | Gắn cuộc trò chuyện | Lịch tạo trong hội thoại → gắn cuộc đó; lịch tạo từ trang Lịch đã đặt → **BE tạo cuộc trò chuyện mới mang tên lịch**; mọi kết quả vào cuộc đã gắn | `US4:68` |
| BR4 | Trạng thái | Đang hoạt động · Đã tạm dừng · Đã hoàn thành; không lặp → Đã hoàn thành sau khi chạy xong; lặp không tự hoàn thành | `US4:69` |
| BR5 | Kiểu lặp | Không lặp · Hằng ngày · Các ngày trong tuần (T2–T6) · Hằng tuần (1 hoặc nhiều thứ) · Hằng tháng (theo ngày của Ngày bắt đầu; tháng không có ngày đó → ngày cuối tháng) · Tuỳ chỉnh (mỗi N ngày / N tuần, N 1–30) | `US4:70` |
| BR6 | Múi giờ | Giờ lịch theo **UTC+7**, không đổi theo múi giờ máy | `US4:71` |
| BR7 | Khoảng cách tối thiểu | Giờ chạy lần đầu sau hiện tại ≥ 5 phút; **hai lần chạy cùng lịch cách nhau ≥ 1 giờ** | `US4:72` |
| BR8 | Giới hạn số lịch | Tối đa **5 lịch Đang hoạt động** / tài khoản ("số tạm, chỉnh được trong Admin"); tạm dừng / hoàn thành không tính; Chạy tiếp khi đủ 5 bị chặn | `US4:73` |
| BR9 | Tính hạn mức | Mỗi lần chạy (đúng giờ, Chạy ngay, Chạy bù) = 1 câu theo US7 BR2, **chế độ Tức thì (OQ3)**; chạy lỗi không tính; **câu đặt lịch ở G1 tính 1 câu** | `US4:74` |
| BR10 | Hết hạn mức lúc đến giờ | Không chạy, không tự bù; thẻ G11 + push; lần chạy kế của lịch lặp không bị ảnh hưởng | `US4:75` |
| BR11 | Hệ thống lỗi lúc đến giờ | BE tự thử lại tối đa 3 lần / 15 phút; vẫn lỗi → thẻ báo lỗi + nút "Chạy lại", không tính hạn mức | `US4:76` |
| BR12 | Push | Gửi khi lịch chạy xong **và công tắc thông báo của lịch bật**; tiêu đề "Kết quả theo lịch đã sẵn sàng"; nội dung tóm tắt ≤ 100 ký tự + "Chạm để xem."; chưa cấp quyền → không gửi, kết quả vẫn trong cuộc trò chuyện | `US4:77` |
| BR13 | Xin quyền thông báo | Không xin lúc mới vào app; sau khi đặt lịch mà chưa cấp quyền → thẻ trong hội thoại; chỉ khi bấm "Bật" mới hiện hộp thoại OS; thẻ **tối đa 1 lần / lịch**, không hiện lại sau khi đã cấp quyền | `US4:78` |
| BR14 | Chip lịch | "[thứ/ngày] [giờ] · [tên lịch]", ngày tương đối (Hôm nay, Mai, T2, T4 04/11); hoạt động: xanh, bấm được; tạm dừng: xám; đã xoá: gạch ngang, "Lịch đã xoá", không bấm | `US4:79` |
| BR15 | Sửa lịch | Đổi được mọi trường; hiệu lực từ lần chạy kế; **kết quả cũ không đổi** | `US4:80` |
| BR16 | Xoá lịch | Không chạy nữa; kết quả cũ vẫn trong cuộc trò chuyện; **xoá cuộc trò chuyện thì lịch gắn bị xoá (US3 BR7)** | `US4:81` |
| BR17 | Tự tạm dừng | Lịch lặp chạy 5 lần liên tiếp mà người dùng không mở kết quả → Đã tạm dừng + 1 push "Lịch [tên] đã tạm dừng vì bạn chưa xem các kết quả gần đây." (đề xuất, OQ4) | `US4:82` |
| BR18 | Lần tới | Lịch đang hoạt động luôn hiện thời điểm chạy kế; **BE tính và trả về, app không tự tính** | `US4:83` |

### 2.2 Acceptance Criteria → BR

| AC | Kịch bản | BR | Ghi chú |
|---|---|---|---|
| AC1 | Yêu cầu đủ việc / giờ / kiểu lặp → tạo lịch, câu hỏi → chip → "Đã đặt lịch" → câu xác nhận | BR1, BR2, BR3 | **OQ1 / Q-01**; định dạng giờ "8:00" vs "08:00" → Đ-17 |
| AC2 | Thiếu giờ → thẻ lựa chọn US1 (07:00, 08:00, 12:00, 20:00, "Khác, mình tự nhập"), chưa tạo | BR1 | OQ1; US1 không có tài liệu → Q-27; có tính 1 câu không → Q-02 |
| AC3 | Không nói kiểu lặp → Không lặp, "một lần, vào Mai lúc 08:00" | BR1, BR5 | OQ1 |
| AC4 | Giờ đã qua / < 5 phút → không tạo + câu trả lời | BR7 | OQ1; so với giờ nào → Q-06; tính câu → Q-02 |
| AC5 | Tên lịch BE tự đặt ≤ 60 ký tự | BR2 | OQ1; Q-26 |
| AC6 | Máy chưa cấp quyền → thẻ "Bật thông báo…" + nút "Bật" | BR13 | Q-13 |
| AC7 | Bấm "Bật" → hộp thoại OS; đồng ý → "Đã bật thông báo"; từ chối → thẻ ẩn, không hỏi lại cho lịch này | BR13 | Q-13 (3 trạng thái × OS) |
| AC8 | Máy đã cấp quyền → không hiện thẻ | BR13 | |
| AC9 | Đã có 5 lịch → không tạo, thẻ G12 + nút "Xem lịch đã đặt" → G4, "không tính hạn mức" | BR8, BR9 | **Ngược BR9 → Đ-01 / Q-02**; OQ5 / Q-04 |
| AC10 | Bấm chip hoạt động / tạm dừng → bảng Sửa lịch G3 | BR14 | |
| AC11 | Lịch đã xoá → chip gạch ngang, "Lịch đã xoá", không bấm | BR14, BR16 | |
| AC12 | Sửa tên / giờ → mọi chip cập nhật theo | BR14, BR15 | **Vênh BR15 "kết quả cũ không đổi" → Đ-11 / Q-25** |
| AC13 | Mở bảng: trượt từ dưới, điền sẵn, nút tích mờ khi chưa đổi | BR2, BR15 | |
| AC14 | Xoá trống tên / nội dung → nút tích mờ + dòng lỗi (2 câu) | BR2 | |
| AC15 | Gõ > 60 (tên) / > 1.000 (nội dung) → không nhận thêm | BR2 | biên 59 / 60 / 61; 999 / 1.000 / 1.001 |
| AC16 | Ô Ngày bắt đầu → lịch của máy, không chọn ngày đã qua | BR7 | "ngày đã qua" theo giờ máy hay UTC+7 → Q-06 |
| AC17 | Ô Giờ → bánh xe giờ của máy, bước 5 phút, 24 giờ | BR2, BR6 | Q-06 |
| AC18 | Ngày + giờ < 5 phút → dòng lỗi + nút tích mờ | BR7 | Đ-18 (kiểm theo ngày bắt đầu hay lần chạy thực đầu) |
| AC19 | Công tắc "Thông báo khi có kết quả": bật khi chưa quyền → xin quyền; từ chối → về tắt + dòng hướng dẫn | BR12, BR13 | Q-07, Q-13; quan hệ với US3 BR13 → Đ-25 |
| AC20 | Nút tích → lưu, đóng, "Đã lưu lịch", chip + trang cập nhật, "lần tới" tính lại | BR15, BR18 | |
| AC21 | X khi đã đổi → hộp thoại "Bỏ thay đổi?" ("Tiếp tục sửa", "Bỏ") | — | OQ8 / Q-20 (chữ có, bố cục chưa) |
| AC22 | Lưu lỗi → bảng giữ giá trị + "Chưa lưu được lịch. Vui lòng thử lại." | BR15 | Q-31 |
| AC23 | Dòng Lặp lại → danh sách 6 kiểu, dấu tích | BR5 | |
| AC24 | "Hằng tuần" → hàng "Vào ngày" 7 nút, nhiều thứ, ≥ 1 thứ | BR5 | Q-21 (mặc định thứ) |
| AC25 | "Hằng tháng" → "Hằng tháng · ngày [N]"; N = 29 / 30 / 31 → ghi chú | BR5 | biên tháng 2 / năm nhuận → Q-21 |
| AC26 | "Tuỳ chỉnh…" → "Mỗi [N] [ngày/tuần]", N 1–30 | BR5 | **OQ8 / Q-20**; biên 0 / 1 / 30 / 31 |
| AC27 | "Không lặp lại" → nhãn "Ngày bắt đầu" đổi thành "Ngày" | BR5 | |
| AC28 | Tóm tắt dòng Lặp lại ("Hằng tuần · T2, T5") | BR5 | |
| AC29 | "…" ở bảng sửa / dòng G4 → 5 mục + ghi chú | BR9 | Q-14, Q-22, Q-07 ("Thông báo" không có hành vi) |
| AC30 | "Chạy ngay" còn hạn mức → đóng bảng, mở cuộc trò chuyện, Goni trả lời, lịch không đổi | BR9 | Q-02, Q-14 |
| AC31 | "Chạy ngay" hết hạn mức → không chạy, màn hết hạn mức theo US7 | BR9 | **Đ-09 / Q-14** |
| AC32 | "Tạm dừng" → Đã tạm dừng, chip xám, "Đã tạm dừng lịch" | BR4, BR14 | |
| AC33 | "Chạy tiếp" khi < 5 → Đang hoạt động, lần tới từ hiện tại, không bù | BR4, BR8, BR18 | Đ-03 (lịch không lặp đã qua giờ) |
| AC34 | "Chạy tiếp" khi đủ 5 → không đổi + thông báo | BR8 | |
| AC35 | "Xoá lịch" → hộp thoại "Xoá lịch này?" | BR16 | |
| AC36 | Xác nhận "Xoá" → đóng bảng, "Đã xoá lịch", chip theo AC11 | BR16 | |
| AC37 | Mở từ menu trái → 3 tab, mặc định Đang hoạt động, dòng + "lần tới", sắp theo lần tới gần nhất | BR4, BR18 | US3 AC8; Đ-26 (lọc) |
| AC38 | Tab Đã tạm dừng / Đã hoàn thành: "Tạm dừng từ [ngày]" / "Đã chạy [ngày giờ]", mới trước | BR4 | Đ-17 (định dạng) |
| AC39 | Tab trống: câu + 1 dòng giải thích; Đang hoạt động trống vẫn có Mẫu gợi ý | BR4 | Đ-17 (dòng giải thích không có chữ) |
| AC40 | Bấm dòng lịch → bảng Sửa lịch | BR15 | Q-22 (tab hoàn thành) |
| AC41 | Bấm mẫu / "+ Lịch mới" → bảng "Lịch mới" cùng dạng G3; mẫu điền sẵn; lưu → tạo lịch theo BR3 | BR1, BR3 | **OQ7 / Q-19**; Q-10 |
| AC42 | "+ Lịch mới" khi đủ 5 → không mở bảng + thông báo như AC34 | BR8 | |
| AC43 | Đến giờ, còn hạn mức → BE chạy, chip + trả lời + chip "Sửa lịch" / "Tạm dừng lịch", tính 1 câu, cuộc trò chuyện lên đầu danh sách lịch sử | BR3, BR9 | Q-15 (dung sai giờ); trả lời Q-11(a) US3 |
| AC44 | Chạy xong, thông báo bật, có quyền → push theo BR12 trong vòng 1 phút | BR12 | Q-07, Q-12; đa thiết bị → Q-28 |
| AC45 | Bấm push → mở cuộc trò chuyện, cuộn tới kết quả; chưa đăng nhập → đăng nhập xong mới vào | BR12 | **Q-12 (security)** |
| AC46 | Đang mở chính cuộc trò chuyện lúc chạy → hiện dần, không push | BR12 | Q-23 |
| AC47 | Lịch không lặp chạy xong → tab Đã hoàn thành | BR4 | |
| AC48 | Hết hạn mức lúc đến giờ → chip + thẻ G11 + 2 nút + push | BR10 | Đ-10 / Q-24; Q-07 |
| AC49 | "Chạy bù ngay" / "Bỏ qua lần này" | BR9, BR10 | Đ-03, Đ-09 |
| AC50 | Mở cuộc trò chuyện có lịch tạm dừng → chip xám, nhãn, câu, chip "Chạy tiếp lịch" / "Sửa lịch" | BR4, BR14 | G13 |

**Độ phủ BR ← AC:** BR1 (AC1–AC5, AC41) · BR2 (AC1, AC5, AC13–AC15, AC17) · BR3 (AC1, AC41, AC43) · BR4 (AC32, AC33, AC37–AC39, AC47, AC50) · BR5 (AC3, AC23–AC28) · **BR6 (không có AC)** · BR7 (AC4, AC16, AC18; **vế hai lần chạy ≥ 1 giờ không AC**) · BR8 (AC9, AC33, AC34, AC42) · BR9 (AC9, AC30, AC31, AC43, AC49) · BR10 (AC48, AC49) · **BR11 (không có AC)** · BR12 (AC19, AC44–AC46) · BR13 (AC6–AC8, AC19) · BR14 (AC10–AC12, AC50) · BR15 (AC12, AC13, AC20, AC22, AC40 gián tiếp) · BR16 (AC11, AC35, AC36) · **BR17 (không có AC)** · BR18 (AC20, AC33, AC37 gián tiếp).

### 2.3 Quy tắc có trong BR / §3 / §4 / §5 nhưng không có AC riêng

- **BR6 múi giờ UTC+7:** kiểm bằng đổi múi giờ máy (UTC+7 / UTC+9 / UTC−5): giờ chạy thực, giờ hiển thị trên chip / G4 / thông báo, "lần tới", "ngày đã qua / 5 phút" không đổi theo máy (GA-06, Q-06). Ca gần nửa đêm hai múi giờ (máy còn "hôm qua", VN đã "hôm nay").
- **BR11 thử lại:** giả lập lỗi BE (fault-injection, Q-16 / Q-18) → 3 lần / 15 phút → thẻ lỗi + "Chạy lại"; lỗi không tính hạn mức; thử lại thành công thì tính đúng 1 câu.
- **BR17 tự tạm dừng:** 5 lần chạy liên tiếp không mở kết quả → Đã tạm dừng + 1 push (GA-03; định nghĩa "mở kết quả" Q-03 / Q-23); lần 4 chưa tạm dừng; mở kết quả xen kẽ → bộ đếm về 0 (nếu OQ4 giữ).
- **BR7 vế hai lần chạy cách ≥ 1 giờ:** kiểu lặp sẵn có tối thiểu 1 ngày → vế này chỉ có thể kiểm bằng Chạy ngay / Chạy bù sát giờ hẹn, hoặc môi trường rút ngắn (Đ-04, Q-18).
- **BR9 vế "chạy lỗi không tính" + "câu G1 tính 1 câu":** đối chiếu % hạn mức (US3 E1 / E10) trước-sau; xung đột với AC9 (Đ-01, GA-02).
- **BR12 vế phủ định:** máy chưa cấp quyền → không push, kết quả vẫn trong cuộc trò chuyện; cắt tóm tắt 100 ký tự (99 / 100 / 101); tiêu đề push nguyên văn.
- **BR13 vế "tối đa 1 lần / lịch, không hiện lại sau khi đã cấp quyền":** đặt hai lịch liên tiếp khi chưa cấp quyền; đã từ chối rồi đặt lịch mới (Đ-07).
- **BR4 vế "lịch lặp không tự hoàn thành"** và **BR15 vế "kết quả cũ không đổi / hiệu lực từ lần chạy kế":** kiểm bằng sửa giờ rồi so kết quả cũ, so lần chạy tới.
- **BR16 vế cascade (xoá cuộc trò chuyện → xoá lịch):** case thuộc US3 (AC32 / AC33 / AC43); US4 chỉ trace chéo (Q-09).
- **BR18 vế "app không tự tính":** đổi giờ máy / múi giờ → "lần tới" không đổi; đổi kiểu lặp / giờ → giá trị mới do BE trả.
- **§3 "Xin quyền sau khi đặt lịch lần đầu" và §4 nhánh vào thứ hai (từ trang Lịch đã đặt):** thẻ quyền thông báo không có chỗ hiện nếu lịch tạo từ G4 (Đ-08).

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `data-integrity` | **Có — HARD GATE (diễn giải mở rộng, ghi rõ bên dưới)** | Không phải tiền / tồn / số dư / migration theo nghĩa chặt, nhưng: (1) **hạn mức ChatGoni là "số dư" tiêu hao theo chi phí thật** (`US4:13`) — đếm sai (tính cả lần lỗi, tính trùng khi retry / chạy bù / nhấp đúp "Chạy ngay", không tính lần thành công, câu đặt lịch tính hay không) làm sai % hạn mức và chi phí, **không hoàn lại được**; (2) **chạy trùng** một lần hẹn (2 worker, retry) = 2 kết quả + 2 lần tính; (3) giới hạn 5 lịch + trạng thái (Đang hoạt động / tạm dừng / hoàn thành), lần tới do BE tính — sai là lịch chạy ngoài ý muốn / chiếm slot; (4) **cascade xoá** cuộc trò chuyện / toàn bộ lịch sử kéo lịch (US3 BR7 / BR8) — không rollback. Đọc chặt rubric (`RISK_LANES:172`) thì chỉ là flag; đề xuất giữ gate theo diễn giải, Hồng quyết |
| `security-test` | **Có — HARD GATE (diễn giải; ranh giới sở hữu + deep link + push)** | (1) **Deep link từ push** (`US4:142`, `:153`): mở thẳng cuộc trò chuyện — tài khoản khác đăng nhập trên cùng máy, cuộc / lịch đã xoá, chưa đăng nhập — không được lộ nội dung / cho thao tác ngoài chủ sở hữu; (2) **API lịch theo id** (sửa / tạm dừng / chạy ngay / xoá lịch của người khác; "Chạy ngay" tiêu hao hạn mức người khác); (3) **push sau đăng xuất / đổi tài khoản** (token còn hiệu lực gửi kết quả tài khoản cũ); (4) **nội dung tóm tắt kết quả (≤ 100 ký tự) hiện trên màn khoá** (`US4:56`) — rò riêng tư; (5) lịch tiếp tục chạy + tiêu hao hạn mức khi tài khoản đăng xuất / bị khoá / xoá (Q-29); (6) hiển thị tên lịch / nội dung do người dùng gõ an toàn (mô tả bằng lời). Không phải "đổi permission / auth flow" theo nghĩa chặt (`RISK_LANES:180`) |
| `regression-scope` | **Có** | Đụng luồng đã ship: ChatGoni hỏi đáp (US1), hạn mức US7 (thanh %, ô chat khoá, thẻ hết hạn mức), menu trái / E7 / E9 / xoá cuộc trò chuyện (US3), thông báo đẩy Firebase hiện có, đăng nhập (deep link khi chưa đăng nhập) |
| `cross-service-e2e` | **Có — đề xuất HARD GATE (khác tiền lệ US3, giải thích bên dưới)** | Luồng cốt lõi AC43–AC49 chạy xuyên: **bộ chạy lịch BE (UTC+7, hàng đợi, retry) → tài khoản ChatGPT dùng chung (OQ2) → tính hạn mức (US7 / US8) → kho cuộc trò chuyện (US3) → Firebase push → deep link vào app** (`US4:152-153`). Không có contract API trong tài liệu. US3 để flag không châm gate vì "không contract"; ở US4 **nghiệm thu chính của feature là E2E xuyên các thành phần này** (không verify được nếu chỉ UI) nên đề xuất châm gate. Nếu Hồng muốn giữ nhất quán 2 gate như US3 thì hạ về flag — lane không đổi |
| `flaky-risk` | **Có** | Phụ thuộc **giờ thật** (đến giờ hẹn, chu kỳ lặp, "lần tới", nửa đêm, múi giờ máy ≠ UTC+7), async (hàng đợi, retry 3 lần / 15 phút, push "trong vòng 1 phút"), thứ tự (đủ 5 lịch, race 2 máy), khung 5 giờ làm mới, quyền OS 3 trạng thái |
| `multi-tenant-isolation` | Không (ghi chú) | Spec nói theo **tài khoản**, không theo tenant / workspace; cô lập tài khoản gộp ở `security-test`. Nếu lịch hoá ra theo workspace → bật + Q-29 |
| `no-ac-source` | Không | §1.1 |

Số flag (ngoài `no-ac-source`): **5** (`data-integrity`, `security-test`, `regression-scope`, `cross-service-e2e`, `flaky-risk`) → **≥ 4 → lane high-risk**, **không phụ thuộc hard gate**. Hard gate theo diễn giải đề xuất: **3** (`data-integrity`, `security-test`, `cross-service-e2e`). **Ghi chú trung thực:** đọc chặt rubric (data-integrity chỉ tiền / tồn / số dư / migration; security-test chỉ khi đổi permission / auth; cross-service-e2e cần contract nhiều service) thì hard gate = 0 — **lane vẫn high-risk vì ≥ 4 flag**; chỉ khác ở chỗ ghi nhận gate. **Cần Hồng xác nhận:** (a) giữ 3 gate hay hạ `cross-service-e2e` về flag (như US3); (b) giữ diễn giải hạn mức = số dư cho `data-integrity`.

**Gate high-risk:** parent áp quyết định thường trực của Hồng (2026-10-30, shift-left với CR-LICH-SU-NHOM) nếu còn hiệu lực → tiếp Phase 2–3, case chờ Q ghi `Chờ Q-nn`, Q chặn rộng → GA; nếu không → DỪNG hỏi scope trước khi qa-test-planner.

**Test depth:** Happy / Edge / Error đủ BR1–BR18 + AC1–AC50 + vế không có AC (§2.3) **× 2 nền tảng (Android, iOS)** + **thời gian** (đồng hồ rút ngắn, múi giờ máy, nửa đêm, biên tháng) + **hạn mức** (đếm đúng, không tính lỗi, không tính trùng) + **push / deep link × 3 trạng thái quyền OS** + **security black-box** (deep link tài khoản khác, API theo id, push sau đăng xuất, màn khoá) + **data-integrity** (không chạy trùng, giới hạn 5, cascade xoá với US3) + **đa thiết bị** + exploratory + a11y + automation regression (mobile native chưa có stack → manual, đánh dấu candidate — GA-18).

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC1–AC50 trên Android + iOS |
| `system` | Stateful: vòng đời lịch (hoạt động ↔ tạm dừng → hoàn thành / xoá), bảng sửa (đã đổi / chưa lưu), 5 lịch, thẻ quyền | State-transition lịch (Đang hoạt động / Đã tạm dừng / Đã hoàn thành × Chạy ngay / Tạm dừng / Chạy tiếp / Xoá / lỡ giờ); decision table (quyền OS 3 trạng thái × công tắc lịch × công tắc US3 × đang mở cuộc trò chuyện → có push không); biên: tên 59 / 60 / 61, nội dung 999 / 1.000 / 1.001, giờ cách 4 / 5 / 6 phút, 4 / 5 / 6 lịch, N 0 / 1 / 30 / 31, Hằng tháng 28 / 29 / 30 / 31 + năm nhuận, tóm tắt push 99 / 100 / 101 ký tự, 4 / 5 lần không xem (BR17), retry 3 lần; pairwise kiểu lặp × ngày bắt đầu × giờ |
| `e2e` | App ↔ BE scheduler ↔ LLM ↔ hạn mức ↔ cuộc trò chuyện ↔ FCM ↔ deep link | Đặt lịch rút ngắn chu kỳ → đến giờ → kết quả vào chat + % hạn mức +1 + push + bấm push mở đúng đích; hết hạn mức lúc đến giờ → G11 + push; lỗi BE → retry → thẻ lỗi; xoá cuộc trò chuyện → lịch biến mất khỏi G4 và không chạy nữa; xoá toàn bộ → mọi lịch sạch |
| `security-test` (black-box) | Hard gate (diễn giải) | (1) 2 tài khoản A / B: B không thấy / mở / sửa / chạy ngay / xoá lịch của A (UI + API nếu Dev cấp contract); (2) bấm push của A khi đang đăng nhập B → không lộ nội dung A; (3) đăng xuất A → máy không còn nhận push của A; (4) deep link cuộc / lịch đã xoá, app tắt, chưa đăng nhập; (5) nội dung tóm tắt trên màn khoá — ghi nhận + ẩn nội dung theo cài đặt OS; (6) tên lịch / nội dung chứa ký tự đặc biệt hay thẻ markup (mô tả bằng lời) hiển thị như chữ thường, không thực thi, không vỡ bố cục |
| `regression` | `regression-scope` + high-risk | §7 R1–R8 |
| `exploratory` | high-risk + `flaky-risk` | Đổi giờ máy / múi giờ giữa lúc đang đặt lịch; sửa lịch đúng lúc đến giờ; "Chạy ngay" nhấp đúp / 2 máy; tạm dừng đúng giờ hẹn; đặt nhiều lịch cùng giờ; ngắt mạng giữa lưu / xoá / chạy ngay; app bị kill khi chạy; bấm push nhiều lần; đủ 5 lịch từ 2 máy cùng lúc; dark mode + cỡ chữ lớn với chip / thẻ; xoay màn hình khi bảng sửa mở; nhập câu tự nhiên nhiều dạng (OQ1) |
| `a11y` | UI mới, high-risk có UI | VoiceOver / TalkBack: chip đọc "hoạt động / tạm dừng / đã xoá" (không chỉ dựa màu xanh / xám / gạch ngang); bảng sửa nhận focus + đóng bằng cử chỉ trợ năng; bánh xe giờ / lịch ngày của máy; công tắc đọc trạng thái; 7 nút thứ đọc "đã chọn"; hộp thoại xoá đọc tên + cảnh báo; thẻ G11 / G12 đọc đủ nút; nút "Xoá lịch" đỏ không chỉ dựa màu; cỡ chữ lớn |
| `perf-smoke` | async + đồng giờ | **ĐO & GHI** (GA-18): độ trễ từ giờ hẹn đến kết quả vào chat, từ có kết quả đến push (AC44 ≤ 1 phút — assert), mở trang G4 với 5 hoạt động + nhiều hoàn thành; nhiều lịch cùng giờ (OQ2 — chỉ khi Dev cho tải) |

### 3.2 Skill downstream nên load

`qa-test-design` (state-transition vòng đời lịch, decision table push / quyền, boundary giờ / tháng / độ dài, pairwise kiểu lặp) · `qa-test-types` · `qa-test-data` (ma trận §5, seed lịch, đồng hồ rút ngắn, múi giờ) · `qa-test-case-writing` (template, Trace theo BR) · `qa-defect` · `qa-exit-criteria`. `qa-api-test` **chỉ khi** Dev cấp contract API lịch (IDOR theo id, chạy ngay, idempotency; Q-18). **Không** `qa-e2e-playwright` (app native). **Không đề xuất `qa-testcase-mobile`** (nằm trong danh sách cấm của phiên) — writer ghi khối thiết bị `model – OS – App v__` inline.

## 4. Điểm vênh (Đ-xx)

### 4.1 Nội bộ US4

| # | Điểm vênh | Chỗ A | Chỗ B | Câu |
|---|---|---|---|---|
| Đ-01 | **Câu đặt lịch bằng lời có tính hạn mức không**: BR9 "Việc đặt lịch bằng lời (câu ở G1) tính 1 câu" ↔ AC9 (đủ 5 lịch): "Yêu cầu này chưa được đặt và **không tính hạn mức**" dù Goni vẫn trả lời bằng thẻ G12. AC2 (hỏi lại giờ) và AC4 ("Giờ này đã qua…") Goni cũng trả lời nhưng không nói tính hay không; US7 BR2: 1 câu = tin gửi + trả lời thành công | `US4:74` | `US4:100`, `:93`, `:95`; `US7:59` | Q-02 → GA-02 |
| Đ-02 | **Admin**: §3 ngoài phạm vi "Trang Admin cấu hình con số" ↔ BR8 "số tạm, chỉnh được trong Admin" ↔ §8 "Admin: cấu hình số lịch tối đa, số lần thử lại" ↔ US8 chỉ có 3 giá trị chat. QA không có chỗ chỉnh số lịch tối đa / số lần thử lại (BR11 "3 lần / 15 phút" cũng chưa nói cấu hình) | `US4:35` | `US4:73`, `:155`; `US8:41`, `:17` | Q-17 |
| Đ-03 | **Lịch không lặp bị lỡ / tạm dừng qua giờ — trạng thái và lần tới**: BR4 chỉ nói không lặp → Đã hoàn thành "sau khi chạy xong"; BR10 lịch hết hạn mức không chạy, "Bỏ qua lần này" chỉ đổi dòng thẻ (AC49); lịch tạm dừng khi đến giờ → "Không chạy" (G13); AC33 Chạy tiếp "lần tới tính từ hiện tại" (không lặp đã qua giờ thì không còn lần tới); BR18 "luôn hiện thời điểm chạy kế". Lịch lỡ thuộc tab nào, còn chiếm 1 trong 5 slot không, "lần tới" hiện gì | `US4:69`, `:75`, `:147` | `US4:128`, `:83`; G13 `:60` | Q-08 → GA-08 |
| Đ-04 | **BR7 vế hai lần chạy ≥ 1 giờ** không còn chỗ áp (kiểu lặp ngắn nhất = 1 ngày) trừ Chạy ngay / Chạy bù; **§8 QA đòi rút ngắn "mỗi 2 phút"** ↔ BR7 (≥ 5 phút lần đầu, ≥ 1 giờ giữa hai lần) ↔ BR2 giờ bước 5 phút → môi trường test phải có cờ vượt các ràng buộc này | `US4:72` | `US4:157`, `:67` | Q-18 |
| Đ-05 | **Múi giờ**: BR6 "UTC+7, không đổi theo múi giờ máy" ↔ G3 "Ngày và giờ chọn bằng lịch và **bánh xe giờ của máy**" ↔ AC16 "không chọn được ngày đã qua" ↔ AC4 / AC18 "cách hiện tại 5 phút" ↔ BR14 "Hôm nay, Mai" ↔ G4 "lần tới T2, 16/11": giờ nhập / hiển thị / so sánh theo giờ máy hay UTC+7; máy ở múi giờ khác, gần nửa đêm; US3 BR3 nhóm ngày theo giờ máy | `US4:71` | `US4:50`, `:109`, `:95`, `:111`, `:79`, `:54` | Q-06 → GA-06 |
| Đ-06 | **Công tắc "Thông báo" ở menu "…"**: AC29 / G8 liệt kê mục "Thông báo" nhưng **không có AC mô tả hành vi** (bật / tắt ngay? mở bảng?); mặc định công tắc của lịch (BR2 "bật/tắt thông báo") không nói — AC6 ngụ ý mặc định bật | `US4:124`, `:52` | `US4:67`, `:97` | Q-07 → GA-07 |
| Đ-07 | **Quyền thông báo — "chưa cấp" gồm "đã từ chối"?** AC6 chỉ "chưa cấp"; AC8 "đã cấp"; spec §8 QA cần 3 trạng thái (đã cấp / chưa cấp / đã từ chối) nhưng AC không có nhánh "đã từ chối rồi, đặt lịch mới": BR13 "tối đa 1 lần cho mỗi lịch" → lịch kế tiếp lại hiện thẻ; AC7 từ chối → "không hỏi lại **cho lịch này**"; bấm "Bật" khi OS không hiện lại hộp thoại (Android 13+ từ chối nhiều lần, iOS đã từ chối, Android ≤ 12 không có hộp thoại) → thẻ làm gì | `US4:97`, `:98`, `:78` | `US4:157` | Q-13 |
| Đ-08 | **Lịch tạo từ trang Lịch đã đặt (BR1b / AC41)**: BR3 "BE tạo cuộc trò chuyện mới mang tên lịch" nhưng không nói thời điểm; user flow cho hai đường nối vào cùng nhánh "Tạo lịch, hiện chip → Máy có quyền thông báo? → thẻ" — **chip và thẻ nằm trong cuộc trò chuyện** mà người dùng đang ở trang G4; AC41 chỉ nói "lưu thì tạo lịch theo BR3" (không nói màn sau khi lưu, thông báo, thẻ quyền) | `US4:68`, `:137` | `US4:42` | Q-10 → GA-10 |
| Đ-09 | **"Màn hết hạn mức theo US7"** (AC31, AC49): US7 màn 16 là **thẻ + ô chat khoá nằm trong ChatGoni** và có 2 biến thể (chưa xác thực: nút xác thực; đã xác thực: không nút); "Chạy ngay" bấm từ bảng Sửa lịch / dòng G4 (không ở trong chat); AC31 "đóng bảng"? hiện ở trang nào | `US4:126`, `:147` | `US7:48`, `:83-84` | Q-14 |
| Đ-10 | **AC48**: "hạn mức **5 giờ**" viết cứng (US8 cho chỉnh độ dài khung); "mở lại lúc HH:MM" thiếu ngày / không nói tại thời điểm đến giờ hay lúc xem thẻ (xem thẻ sau khi hạn mức đã mở lại thì hiện giờ quá khứ?); push "chưa chạy được vì hết hạn mức" có trùng với push "Hạn mức mở lại" của US3 không | `US4:146` | `US8:41`; `US3:76` | Q-24 |
| Đ-11 | **BR15 "kết quả cũ không đổi" ↔ AC12 "mọi chip của lịch đó trong cuộc trò chuyện cập nhật theo"** — chip lịch nằm trong từng kết quả (G6 "chip lịch · câu trả lời"): chip cũ đổi theo tên / giờ mới hay giữ bản lúc chạy | `US4:80` | `US4:104`; G6 `:57` | Q-25 |
| Đ-12 | **BR17 không AC; "mở kết quả" chưa định nghĩa**: mở cuộc trò chuyện từ danh sách / từ push / đang mở lúc chạy (AC46) có tính "đã xem"; 5 lần "liên tiếp" tính cả Chạy ngay / Chạy bù / lần lỡ vì hết hạn mức / lần bỏ qua; push tự tạm dừng có phụ thuộc công tắc lịch / quyền không; Chạy tiếp có reset bộ đếm | `US4:82`, `:143` | `US4:166` (OQ4) | Q-03 → GA-03, Q-23 |
| Đ-13 | **BR11 không AC**: khoảng cách giữa 3 lần thử lại; thử lại có tính hạn mức; thẻ lỗi chữ gì; có push khi lỗi không (BR11 không nói, BR10 có); lần chạy kế của lịch lặp rơi vào lúc đang thử lại; "Chạy lại" tính 1 câu; số lần / 15 phút có chỉnh được (Đ-02) | `US4:76` | `US4:155` | Q-16 |
| Đ-14 | **Menu "…" (AC29) áp cho mọi tab / mọi trạng thái?** Dòng ở tab Đã hoàn thành / Đã tạm dừng: "Chạy ngay", "Mở cuộc trò chuyện" khi lịch chưa chạy lần nào (tạo từ G4); bảng "Lịch mới" chưa lưu có menu "…" không; "Chạy ngay" khi bảng có thay đổi chưa lưu → chạy bản cũ hay mới; AC30 "đóng bảng" bỏ thay đổi?; "Chạy ngay" lịch tạm dừng → đổi trạng thái? | `US4:124-125` | `US4:50`, `:52` | Q-14, Q-22 |
| Đ-15 | **Deep link (AC45) / "đang mở" (AC46) thiếu nhánh**: chỉ nêu "chưa đăng nhập"; chưa nêu tài khoản khác đang đăng nhập, cuộc trò chuyện / lịch đã xoá sau khi push gửi, app tắt hẳn / nền / foreground, hai thiết bị; AC46 "đang mở" = foreground + màn đó? máy còn lại có nhận push? | `US4:142-143` | `US4:153` | Q-12, Q-23 |
| Đ-16 | **BR1(a) "tự nhận ra, không xác nhận"**: không AC cho nhận nhầm (câu kể quá khứ có giờ), một câu có nhiều thời điểm → mấy lịch, câu "đủ việc / giờ" biên; BR2 nội dung (1–1.000) khi đặt bằng lời lấy nguyên câu hay BE diễn đạt lại; AC5 tên BE tự đặt (không nói trùng tên) | `US4:66`, `:67`, `:96` | `US4:163` | Q-01, Q-26 |
| Đ-17 | **Chữ / định dạng chưa chốt**: AC1 "8:00" ↔ AC3 / G2 "08:00"; AC39 "một dòng giải thích" không có chữ; AC38 "Đã chạy [ngày giờ]" / "Tạm dừng từ [ngày]" định dạng; AC2 "Khác, mình tự nhập" hành vi; BR14 quy tắc ngày tương đối (Hôm nay / Mai / T2 / T4 04/11: từ khi nào dùng thứ, khi nào dùng ngày); AC1 "gửi … vào" phần thay thế | `US4:92`, `:94`, `:135`, `:134`, `:93`, `:79` | — | Q-19, Q-24, Q-25 |
| Đ-18 | **Kiểu lặp — lần chạy đầu và validation**: Hằng tuần chọn T2 mà Ngày bắt đầu là T4 → lần đầu là ngày nào ("Lần đầu: T2, 16/11" AC1); AC18 kiểm "dưới 5 phút" theo Ngày bắt đầu + Giờ hay theo lần chạy thực đầu; "Các ngày trong tuần" ≡ Hằng tuần chọn T2–T6; Hằng tuần mặc định chọn thứ nào; Tuỳ chỉnh mỗi 1 ngày ≡ Hằng ngày; N ngoài 1–30; Hằng tháng ngày 29–31 sau tháng ngắn quay lại ngày gốc hay trôi | `US4:70`, `:111`, `:118`, `:119` | `US4:92` | Q-21 → GA-14 |
| Đ-19 | **Sửa lịch — thời điểm có hiệu lực**: BR15 "từ lần chạy kế tiếp" nhưng sửa giờ đúng lúc đang đến giờ / đang chạy; sửa lịch Đã hoàn thành (đổi ngày giờ sang tương lai → sống lại? chiếm slot?); sửa lịch Đã tạm dừng có tự chạy tiếp không; AC40 bấm dòng ở tab hoàn thành mở bảng sửa | `US4:80`, `:136` | `US4:69` | Q-22 |

### 4.2 Giữa US4 và US7 / US8

| # | Điểm vênh | US4 | Tài liệu kia | Câu |
|---|---|---|---|---|
| Đ-20 | **Cách đếm 1 câu**: BR9 "1 câu theo US7 BR2" nhưng US7 BR2 = tin nhắn người dùng gửi + được trả lời thành công; **lần chạy lịch không có tin nhắn người dùng gửi** (BE gửi câu hỏi đã lưu). Mặt khác US7 BR4 "Pro tính chung hạn mức" + US8 ngoài phạm vi "theo từng chế độ" → **chế độ (Tức thì…) không ảnh hưởng cách đếm** → OQ3 gần như chỉ ảnh hưởng chất lượng / tốc độ trả lời, không ảnh hưởng %; lịch chạy "ở chế độ Tức thì" trên tài khoản chưa xác thực (Pro khoá) không xung đột | `US4:74`, `:165` | `US7:59`, `:61`; `US8:17` | Q-02 → GA-02 |
| Đ-21 | **Khung 5 giờ khi chưa có khung**: US7 BR1 khung bắt đầu từ **câu hỏi đầu tiên** khi chưa có khung; lần chạy lịch đầu tiên (hoặc câu đặt lịch G1) có mở khung mới không; lịch chạy lúc khung đang chạy nhưng gần hết; chạy lúc đúng giờ làm mới (% về 0) | `US4:74` | `US7:58`, `:85` | Q-02 |
| Đ-22 | **Số lịch tối đa / hạn mức riêng cho lịch (OQ5, OQ6)** ↔ US7 BR3 chưa xác thực 3 câu / 5 giờ: một lịch Hằng ngày + vài lần Chạy ngay đủ ăn hết hạn mức chat của tài khoản chưa xác thực; AC48 không có nút "Xác thực số điện thoại" (US7 AC7 có) dù nguyên nhân là hết hạn mức chưa xác thực | `US4:73`, `:146`, `:167-168` | `US7:60`, `:83` | Q-04, Q-05 |
| Đ-23 | **Admin**: US4 §8 cần số lịch tối đa / số lần thử lại cấu hình được; US8 chỉ 3 giá trị chat, độ dài khung chỉnh được (AC48 viết cứng "5 giờ" — Đ-10) | `US4:155`, `:146` | `US8:41` | Q-17 |

### 4.3 Giữa US4 và US3 (kèm rà chéo trả lời Q / GA của US3 ở §4.4)

| # | Điểm vênh | US4 | US3 | Câu |
|---|---|---|---|---|
| Đ-24 | **Cuộc trò chuyện rỗng do BE tạo cho lịch tạo từ G4**: US3 BR1 "chưa gửi câu nào thì không lưu" ↔ US4 BR3 BE tạo cuộc trò chuyện mới mang tên lịch ngay khi lưu lịch (chưa có tin nhắn nào, kết quả đầu tiên có thể vài ngày sau): hiện ở menu US3 từ lúc nào, tiêu đề = tên lịch (có đồng bộ khi đổi tên lịch AC12 / đổi tên cuộc trò chuyện US3 BR5), xoá lịch thì cuộc rỗng còn không | `US4:68`, `:137` | `US3:64`, `:68` | Q-10 → GA-10 |
| Đ-25 | **Công tắc thông báo hai cấp**: US3 BR13 hai công tắc toàn cục "Kết quả của lịch đã đặt" + "Hạn mức mở lại" ↔ US4 công tắc **theo từng lịch** (AC19, BR12 "công tắc thông báo của lịch") + menu "Thông báo" (AC29). BR12 không nhắc công tắc toàn cục; US4 có **4 loại thông báo** (kết quả BR12; chưa chạy được vì hết hạn mức AC48; tự tạm dừng BR17; lỗi hệ thống BR11 — chỉ thẻ) mà US3 chỉ có 2 công tắc: quan hệ AND / OR, mặc định, push (b) / (c) thuộc công tắc nào, chữ hướng dẫn từ chối quyền (AC19) khác E9 | `US4:112`, `:77`, `:124`, `:146`, `:82` | `US3:76` | Q-07 → GA-07 |
| Đ-26 | **Lọc theo cuộc trò chuyện**: US3 AC40 / E7 "Lịch đã đặt của cuộc trò chuyện này" → trang Lịch đã đặt **đã lọc**, mục ẩn khi không có lịch ↔ US4 AC37–AC42 mô tả trang G4 **không có bộ lọc**, không có đường vào từ E7, "+ Lịch mới" khi đang lọc gắn cuộc nào | `US4:133-138` | `US3:131`, `:55` | Q-11 → GA-11 |
| Đ-27 | **Vòng tham chiếu cascade**: US3 BR7 "lịch gắn bị xoá (xem OQ2)" ↔ US4 BR16 "xoá cuộc trò chuyện thì lịch gắn cũng bị xoá (US3 BR7)" — hai spec trỏ qua lại, **kết quả OQ2 US3 vẫn trống** (người chốt Hường); không nói lịch Đã tạm dừng / Đã hoàn thành, lịch đang chạy lúc xoá, push đã gửi trước khi xoá | `US4:81` | `US3:70`, `:151` | Q-09 → GA-09 |
| Đ-28 | **Hai tên, hai đối tượng**: đổi tên lịch (AC12 / G3) ↔ đổi tên cuộc trò chuyện (US3 BR5 / AC25–AC28); lịch tạo từ G4 → cuộc trò chuyện "mang tên lịch" (BR3) — đổi tên một bên có kéo bên kia không | `US4:68`, `:104` | `US3:68` | Q-10 |

### 4.4 Rà chéo: Q / GA của US3 mà US4 nay trả lời được (`INTAKE-US3` — chỉ nêu, KHÔNG sửa file US3)

| Mục của US3 | US4 trả lời? | Nội dung (trích dòng) | Còn mở | Case US3 bị ảnh hưởng (mã sau gộp, `wiki/qa/test-cases/GONI-US3.md`) |
|---|---|---|---|---|
| **Q-04 / OQ2 US3** (xoá cuộc có lịch → xoá lịch hay giữ) | **Trả lời một phần (nghiêng phương án 1, CHƯA phải quyết định)** | BR16 `US4:81` "Xoá cuộc trò chuyện thì lịch gắn với nó cũng bị xoá (US3 BR7)"; BR3 `US4:68` + BR2 `US4:67`: mỗi lịch gắn **đúng 1** cuộc trò chuyện, kết quả vào cuộc đó → không có lịch mồ côi; trả lời được "BR8 'mọi lịch' gồm lịch không gắn cuộc nào?" = không có loại này. Nhưng BR16 chỉ **dẫn ngược US3 BR7** (vòng, Đ-27); OQ2 cả hai file trống | Lịch Đã tạm dừng / Đã hoàn thành có xoá + có tính ở cảnh báo AC32; lịch đang chạy lúc xoá; push đã gửi; một cuộc có nhiều lịch (có — nhiều chip, AC12) — Q-09 | GNLS_115, 116, 118, 122, 127, 137, 180, 281 |
| **GA-04 US3** (xoá cuộc có lịch → xoá luôn lịch; cảnh báo chỉ khi lịch chưa chạy / đang bật) | **Điều kiện áp cần xem lại** | US4 có 3 trạng thái lịch và BR16 nói "lịch gắn với nó" không phân loại → khả năng cảnh báo AC32 cũng áp cho Đã tạm dừng / Đã hoàn thành. Vế "xoá luôn lịch" khớp US4; vế "cảnh báo chỉ khi chưa chạy / đang bật" **chưa được US4 xác nhận** | Q-09 → GA-09 mới đề xuất điều chỉnh | GNLS_115, 116, 281, 304 |
| **Q-25(b) + GA-13 US3** (US4 chưa có tài liệu; AC8 chỉ kiểm "mở đúng đích") | **Trả lời một phần** | US4 nay tồn tại (DRAFT): AC37 `US4:133` trang có 3 tab, mặc định Đang hoạt động, dòng + lần tới (đích của US3 AC8); AC39 tab trống + Mẫu gợi ý; BR3: quan hệ lịch ↔ cuộc trò chuyện. Chưa nói: tiêu đề trang, menu có đóng khi vào trang, Back từ G4 về đâu (INTAKE-US3 Q-21(d)) | **Lọc theo cuộc trò chuyện (AC40 US3) không có trong US4** (Đ-26); tên / hiển thị trang khi mở từ E7 | GNLS_029 (có thể bỏ `Chờ Q-25` phần nội dung trang theo US4 AC37 sau khi BA duyệt), GNLS_168, 169, 170, 230, 303, 304 vẫn `Chờ` |
| **Q-43 US3** (khi nào cuộc "không có lịch" để ẩn mục AC40) | **Chưa trả lời; có gợi ý** | US4 có tab Đã tạm dừng / Đã hoàn thành → lịch ở mọi trạng thái vẫn là "lịch" của trang G4; không nói ẩn mục | Q-11 → GA-11 | GNLS_169, 304 (ĐO & GHI), 441 cũ |
| **Q-11(a) / GA-09 US3** (kết quả lịch chạy chen vào cuộc trò chuyện → cuộc đó lên đầu?) | **Trả lời được (a)** | AC43 `US4:140` "cuộc trò chuyện lên đầu danh sách lịch sử" → có, theo US3 BR2 | (b) cuộc **đã ghim** nhận kết quả lịch: giữ vị trí "Đã ghim" hay lên đầu — chưa nói; nhóm ngày tính theo giờ máy hay UTC+7 | Case ĐO & GHI của GA-09 phần "kết quả lịch chạy chen vào" (nhóm thứ tự BR2) nên chuyển thành Expected cụ thể |
| **Q-15(d) US3** (nội dung / thời điểm push "Kết quả của lịch đã đặt") | **Trả lời một phần** | BR12 `US4:77` + AC44 `US4:141`: push khi lịch chạy xong, tiêu đề "Kết quả theo lịch đã sẵn sàng", tóm tắt ≤ 100 ký tự + "Chạm để xem.", trong 1 phút; không gửi khi đang mở cuộc trò chuyện (AC46) | Quan hệ công tắc cấp lịch ↔ công tắc US3 BR13 (Đ-25); push AC48 / BR17 thuộc công tắc nào; "Hạn mức mở lại" không liên quan US4 | GNLS_202, 203, 306, 308, 310, 311 |
| **Q-15(b) US3** (chữ khi quyền bị từ chối) | **Trả lời một phần** | AC19 `US4:112`: "Bật thông báo cho Gopany trong Cài đặt của máy để nhận kết quả." — chỉ cho công tắc **cấp lịch**; E9 (US3) vẫn chưa có chữ | E9 có dùng chung câu này không | GNLS_206, 207, 204 (Q-45) |
| **Q-25(a) US3** (tiêu đề mặc định của cuộc trò chuyện) | **Trả lời một phần, chỉ cho cuộc tạo từ lịch** | BR3 `US4:68` cuộc trò chuyện tạo từ G4 "mang tên lịch"; cuộc tạo bằng lời giữ cuộc đang mở (không đổi tên) | Cuộc tạo bằng lời: tiêu đề do US1 | — |
| **Q-12 / Đ-02 US3** (E7 "Lịch đã đặt của cuộc trò chuyện này") | **Chưa** | US4 không mô tả đường vào / lọc từ E7 (Đ-26) | Q-11 | GNLS_168–170, 230 |
| **Q-17(d)(e) US3** (xoá khi Goni đang trả lời; hoàn hạn mức) | **Chưa** | US4 không nói lịch đang chạy lúc cuộc trò chuyện bị xoá; không nói hoàn hạn mức | Q-09 | GNLS_118, 127 |
| **Q-21(d) / Q-22 US3** (menu có đóng khi vào Lịch đã đặt; Back từ G4) | **Chưa** | US4 chỉ nói "mở từ menu trái" (`US4:133`) và thẻ G12 "Xem lịch đã đặt" → G4 (`US4:100`) | Q-11 (gộp) | GNLS_029, 231 |
| **Mâu thuẫn mới cần BA biết (không phải Q cũ)** | — | US3 BR1 vs US4 BR3 (Đ-24); US3 BR13 vs US4 công tắc cấp lịch + 4 loại push (Đ-25); US3 AC40 vs US4 không lọc (Đ-26); vòng BR7 ↔ BR16 (Đ-27) | — | GNLS_202–208, 306–311, 168–170 |

## 5. Môi trường và dữ liệu test cần có

**Ghi chú môi trường (từ spec §8 `US4:157` + user flow):**
- **Rút ngắn chu kỳ lặp (vd mỗi 2 phút) + khung hạn mức + hạn mức nhỏ** — Dev phải cấp cờ test vượt BR7 / BR2 (Đ-04, Q-18). Chưa có thì mọi case "đến giờ" `Blocked (Chờ Q-18)` (không đổi Expected).
- **Thời gian máy / múi giờ máy khác UTC+7**: máy UTC+7 (đối chứng), UTC+9, UTC−5; gần nửa đêm hai múi giờ; đổi giờ máy thủ công khi lịch đang chờ (BR18, GA-06).
- **Quyền thông báo 3 trạng thái × nền tảng:** đã cấp / chưa cấp / đã từ chối × **Android 13+ (hộp thoại runtime)**, **Android ≤ 12 (không hộp thoại)**, **iOS (hỏi 1 lần)**; có cả đổi quyền từ Cài đặt máy rồi quay lại app.
- **Deep link (AC45):** app **đã tắt hẳn**, nền, foreground, **chưa đăng nhập**, đăng nhập tài khoản khác, cuộc / lịch đã xoá; màn khoá hiện / ẩn nội dung thông báo.
- **Đa thiết bị** nếu liên quan: 2 máy (1 Android + 1 iOS) cùng tài khoản — push nhận ở máy nào, đủ 5 lịch race, sửa chéo (Q-28).
- Proxy / throttle mất mạng khi lưu / xoá / chạy ngay; cơ chế giả lập lỗi BE (BR11) và hết hạn mức đúng lúc đến giờ.
- Thiết bị thật (DoD EPIC-SĐT: 2 iOS + 2 Android — hỏi lại cho Goni): iOS máy mới + máy thấp nhất app hỗ trợ + máy màn nhỏ (TestFlight); Android máy mới + máy thấp nhất, 3 nút + cử chỉ (APK / internal track). Khối thông tin `model – OS – App v__` (chưa biết phiên bản → để trống).

**Ma trận tài khoản / dữ liệu** (mỗi tài khoản = 1 dòng Data; case chạy lịch / xoá tiêu dữ liệu → seed lại, ghi dùng 1 lần):

| Mã | Trạng thái | Dùng cho | Chuẩn bị |
|---|---|---|---|
| T0 | Tài khoản **chưa có lịch, chưa có cuộc trò chuyện**, đã cấp quyền thông báo | AC1, AC37 trống, AC39 (3 tab trống + Mẫu gợi ý), AC41 | Tài khoản mới |
| T1 | **Chưa xác thực SĐT** (3 câu / khung), hạn mức nhỏ | AC2 / AC4 / AC9 tính câu (Q-02), hết hạn mức lúc đến giờ (AC48), OQ5 / OQ6, Chạy ngay hết hạn mức (AC31) | Hạn mức nhỏ (Q-18) |
| T2 | **Đã xác thực SĐT** (30 câu / khung), hạn mức nhỏ | AC30, AC43, AC49, G11 không nút xác thực | |
| T3 | **4 lịch Đang hoạt động** (biên đủ 5 khi thêm) | AC9, AC34, AC42, BR8 | Seed |
| T4 | **5 lịch Đang hoạt động + 1 Đã tạm dừng** | AC9, AC34 (Chạy tiếp bị chặn), AC42, G12 | Seed |
| T5 | Đủ **3 tab** (hoạt động, tạm dừng, hoàn thành), đủ 6 kiểu lặp, nhiều lịch hoàn thành | AC37–AC40, AC47, AC38 sắp xếp, Q-22 | Seed + chạy rút ngắn |
| T6 | Lịch ở **biên thời gian**: Hằng tháng 29 / 30 / 31, qua 29/02, Tuỳ chỉnh N = 1 / 30, qua nửa đêm, giờ 23:55 / 00:00, ngày bắt đầu không thuộc thứ chọn | AC25, AC26, BR5, BR18, Đ-18 | Seed ngày hoặc đổi giờ máy / BE |
| T7 | Hạn mức **79 / 80 / 99 / 100%** và hết đúng lúc đến giờ | AC31, AC48, AC49, BR10 | Hạn mức nhỏ + rút ngắn khung |
| T8 | Ma trận **quyền thông báo**: đã cấp / chưa cấp / đã từ chối × Android 13+ / ≤ 12 / iOS | AC6–AC8, AC19, AC44 | Máy thật, reset quyền giữa case |
| T9 | **Tài khoản thứ hai (B)** + máy thứ hai | Security (deep link, push sau đăng xuất, API theo id), đa thiết bị | |
| T10 | Cuộc trò chuyện **có lịch + link chia sẻ + ảnh** (giao với US3) | Cascade xoá (BR16 / US3 BR7 / BR8), AC11, AC36 | Cần US3 + hàng F có build; dùng 1 lần |
| T11 | Lịch lặp đã **chạy 4 / 5 lần chưa mở kết quả** | BR17 | Chạy rút ngắn hoặc Dev seed (Q-18) |
| T12 | Máy **múi giờ khác** (UTC+9, UTC−5) cùng tài khoản | BR6, AC4, AC16–AC18, chip ngày tương đối | Máy / cài đặt |
| T13 | Trạng thái **deep link**: push đã gửi rồi xoá lịch / cuộc, app tắt, chưa đăng nhập, tài khoản khác | AC45, Q-12 | Kích push thử |

**Hệ quả:** ca "đến giờ", hết hạn mức, tự tạm dừng, xoá cascade **không lặp được** trên cùng dữ liệu → mỗi case ghi rõ dữ liệu dùng 1 lần và giờ đặt máy trong Precondition; cần cơ chế seed / reset (Q-18). Ca nửa đêm / múi giờ phụ thuộc giờ máy → ghi giờ đặt trong Precondition.

## 6. Black-box được vs cần Dev hỗ trợ

| Nhóm | Black-box trên thiết bị thật | Cần Dev hỗ trợ |
|---|---|---|
| Đặt lịch bằng lời G1 / G2 (AC1–AC9) | T0 / T3 / T4, bộ câu mẫu cố định | **Xác nhận OQ1** (BE nhận biết), bộ câu hỗ trợ; xem lịch BE đã tạo; hạn mức trước / sau |
| Chip, bảng sửa G3, kiểu lặp G7 (AC10–AC28) | T5 / T6 + đổi giờ máy | "Lần tới" BE trả (xem API / log); seed ngày; năm nhuận |
| Menu "…", Chạy ngay / Tạm dừng / Chạy tiếp / Xoá (AC29–AC36) | T1 / T2 / T4 | Hạn mức nhỏ; trạng thái lịch phía BE |
| Trang Lịch đã đặt G4 / G10 (AC37–AC42) | T0 / T5 | Nội dung 4 mẫu (OQ7) |
| **Đến giờ / push / deep link (AC43–AC47)** | T2 + 2 máy + 3 trạng thái quyền | **Rút ngắn chu kỳ**, kích chạy, kích push thử, xem hàng đợi / log chạy, giờ BE |
| **Ngoại lệ (AC48–AC50, BR10, BR11, BR17)** | T1 / T7 / T11 | **Fault-injection lỗi BE**, ép hết hạn mức đúng lúc, seed bộ đếm tự tạm dừng, số lần thử lại cấu hình |
| Hạn mức (đếm đúng, không trùng) | So % trước / sau trên máy | Log tính hạn mức, idempotency, xem dữ liệu BE |
| Múi giờ BR6 | T12 | Giờ chạy BE (UTC+7) để đối chiếu |
| Bảo mật (deep link, API theo id, push sau đăng xuất) | T9 + 2 tài khoản + màn khoá | **Contract API lịch** (IDOR), log request, trạng thái push token sau đăng xuất |
| Cascade xoá / đa thiết bị | T10 + 2 máy | Xem BE đã xoá lịch thật; đồng bộ (INTAKE-US3 Q-01) |

**Yêu cầu Dev (gom lại):** (1) **rút ngắn chu kỳ lặp / khung hạn mức / đồng hồ lịch** + cờ vượt BR7 (Đ-04); (2) hạn mức nhỏ, tài khoản T0–T13, seed lịch + bộ đếm BR17, reset sau case; (3) kích chạy lịch + kích push thử + xem log hàng đợi / retry; (4) fault-injection lỗi BE và hết hạn mức đúng lúc đến giờ; (5) xem trạng thái dữ liệu BE (lịch, cuộc trò chuyện gắn, hạn mức đã tính) sau tạo / xoá / chạy; (6) contract API lịch + mã lỗi BE (cột trống) + idempotency chạy lịch; (7) cấu hình số lịch tối đa / số lần thử lại (Q-17); (8) build Android + iOS có US1 + US3 + US4 + hàng F cùng lúc, phiên bản, feature flag, OS thấp nhất; (9) xác nhận OQ1 / OQ2.

## 7. Regression cần canh

- **R1 Hỏi đáp (US1):** gửi câu thường **không** bị nhận nhầm là đặt lịch; câu đặt lịch vẫn hiển thị đủ câu hỏi → chip → nhãn → xác nhận; thẻ lựa chọn giờ (US1 BR13); cuộc trò chuyện mới / tiêu đề tự đặt.
- **R2 Hạn mức (US7 / US8):** thanh % dưới ô chat, khoá Pro, thẻ hết hạn mức (màn 16), xác thực giữa khung, giờ làm mới — lịch **không làm đổi** cách đếm câu chat thường; ô chat khoá không chặn đặt lịch qua G4 (nếu cho phép).
- **R3 Menu trái / cuộc trò chuyện (US3):** "Lịch đã đặt" (AC8), thứ tự lịch sử khi lịch chạy chen (AC43), ghim / đổi tên / xoá cuộc có lịch (AC31–AC35 US3), xoá toàn bộ (AC43 US3), E7 "Lịch đã đặt của cuộc trò chuyện này", công tắc E9 "Kết quả của lịch đã đặt".
- **R4 Thông báo đẩy hiện có (Firebase):** push cũ vẫn tới; quyền push cấp app không bị đổi bởi công tắc lịch; deep link cũ (nếu có) không hỏng.
- **R5 Đăng nhập / đăng xuất / đổi tài khoản:** deep link khi chưa đăng nhập vào đúng đích sau đăng nhập (AC45); sau đăng xuất không còn dữ liệu / push của tài khoản cũ.
- **R6 Chia sẻ (hàng F):** cuộc trò chuyện do lịch tạo vẫn chia sẻ được; xoá cuộc thu hồi link (đối chứng US3).
- **R7 Hiển thị chat chung:** chip, thẻ, nhãn trong luồng tin (cuộn, tải thêm, tìm kiếm trong cuộc trò chuyện US3 AC38 nếu có).
- **R8 Mobile chung** (nền / foreground, xoay, cỡ chữ, dark mode, nâng cấp từ bản cũ giữ dữ liệu, app bị kill khi lịch chạy) — viết gọn inline, không nạp rule mobile.

## 8. Câu hỏi làm rõ (Q-xx)

Nhãn: **CHẶN NHÓM LỚN → GA** = chặn ≥ 1 nhóm AC lớn, QA tạm bằng GA (case ghi điều kiện, không `Chờ` hàng loạt); **CHẶN THỰC THI** = viết được nhưng chưa chạy được; **MỘT PHẦN** = viết phần suy ra từ spec, phần còn lại `Chờ Q-nn` hoặc ĐO & GHI; **KHÔNG CHẶN** = QA có cách xử lý tạm. Người trả lời ghi cuối tiêu đề. **Không Q nào chặn toàn bộ feature** (có đủ AC); Q-01 và Q-02 là rộng nhất.

### Q-01 — OQ1: BE nhận biết yêu cầu đặt lịch bằng lời bằng cách nào; bản đầu có làm không?   [CHẶN NHÓM LỚN → GA-01 — BE]
- **Trích:** OQ1 (`US4:163`); BR1(a) (`US4:66`); AC1–AC9 (`US4:92-100`); §8 "nhận biết yêu cầu đặt lịch trong câu hỏi" (`US4:152`). Đ-16.
- **Hỏi:** (a) Làm được ở bản đầu không — nếu không thì AC1–AC9 và thẻ quyền / chip tạo bằng lời bỏ khỏi phạm vi? (b) Cách nhận biết (LLM / luật mẫu): bộ câu mẫu nào chắc chắn nhận ra; ngôn ngữ ngoài tiếng Việt; (c) nhận nhầm (câu kể quá khứ có giờ) và bỏ sót — chấp nhận ngưỡng nào; (d) một câu có nhiều thời điểm → mấy lịch, hay hỏi lại; (e) "đủ việc cần làm" biên: chỉ có giờ không có việc.
- **Ảnh hưởng:** AC1–AC9, vế BR13 thẻ trong hội thoại, BR9 vế G1 ≈ 30–40 case. **QA tạm:** GA-01 (bộ câu mẫu cố định; nếu OQ1 = không làm → NA, không Fail).

### Q-02 — Hạn mức: lần chạy lịch / câu đặt lịch tính 1 câu thế nào (BR9, OQ3); có mở khung 5 giờ; AC9 / AC2 / AC4 có tính?   [CHẶN NHÓM LỚN → GA-02 — Hường, BE]
- **Trích:** BR9 (`US4:74`); AC9 (`US4:100`), AC2 / AC4 (`US4:93`, `:95`); OQ3 (`US4:165`); `US7:58-59`, `:61`; `US8:17`. Đ-01, Đ-20, Đ-21.
- **Hỏi:** (a) Câu đặt lịch ở G1 tính 1 câu (BR9) **hay không** khi đủ 5 lịch (AC9)? Câu hỏi lại giờ (AC2) / báo giờ đã qua (AC4) có tính (Goni đã trả lời thành công theo US7 BR2)? (b) Lần chạy lịch "tính 1 câu theo US7 BR2" khi không có tin nhắn người dùng gửi: tính khi trả lời thành công; lần chạy lỗi retry thành công tính 1 lần? (c) Lần chạy đầu tiên khi **chưa có khung** có mở khung mới (US7 BR1)? (d) OQ3: lịch luôn Tức thì (đề xuất) — vì US7 BR4 / US8 cho hạn mức chung mọi chế độ, "chế độ" có còn ảnh hưởng gì? (e) Lịch chạy đúng giờ làm mới (% về 0) tính vào khung nào?
- **Ảnh hưởng:** AC2, AC4, AC9, AC30, AC31, AC43, AC48, AC49 ≈ 15–20 case. **QA tạm:** GA-02.

### Q-03 — OQ4: áp dụng BR17 (tự tạm dừng sau 5 lần không xem) không; "mở kết quả" là gì?   [CHẶN NHÓM → GA-03 — Hường]
- **Trích:** OQ4 (`US4:166`); BR17 (`US4:82`); AC46 (`US4:143`). Đ-12.
- **Hỏi:** (a) Giữ BR17 ở bản đầu? (b) "Mở kết quả" = mở cuộc trò chuyện từ bất kỳ đường nào / chỉ bấm push / cuộn tới kết quả / đang mở lúc chạy (AC46) tính đã xem? (c) 5 lần liên tiếp tính cả Chạy ngay / Chạy bù / lần lỡ vì hết hạn mức? (d) Push "đã tạm dừng…" có phụ thuộc công tắc / quyền? (e) Chạy tiếp có reset bộ đếm? (f) Có AC không (hiện không)?
- **Ảnh hưởng:** BR17 ≈ 8–12 case (không AC nào). **QA tạm:** GA-03.

### Q-04 — OQ5: số lịch tối đa 5 cho mọi tài khoản hay chưa xác thực ít hơn?   [CHẶN NHÓM → GA-04 — Hường]
- **Trích:** OQ5 (`US4:167`); BR8 (`US4:73`); AC9, AC34, AC42; `US7:60`. Đ-22.
- **Hỏi:** (a) 5 mọi tài khoản / chưa xác thực 1 (ví dụ)? (b) Khi tài khoản chưa xác thực đã quá số cho phép (nếu đổi sau) thì lịch cũ? (c) BE có enforce (race 2 máy tạo cùng lúc lịch thứ 6)? (d) "Đang hoạt động" có gồm lịch lỡ giờ chưa xử lý (Đ-03)?
- **Ảnh hưởng:** AC9, AC34, AC42, G12 ≈ 8–10 case (nhân T1 / T2). **QA tạm:** GA-04.

### Q-05 — OQ6: lịch có hạn mức riêng hay dùng chung hạn mức chat?   [CHẶN NHÓM → GA-05 — Hường, BE]
- **Trích:** OQ6 (`US4:168`); BR9, BR10; `US7:60`; INTAKE-US3 BR12 / E10 chỉ 3 thanh. Đ-22.
- **Hỏi:** (a) Dùng chung (hiện tại BR9) hay khung riêng cho lịch? Nếu riêng: E10 / thanh E1 (US3) có thêm thanh, số lượt mặc định, cách hiển thị? (b) Tài khoản chưa xác thực: thẻ G11 có nút "Xác thực số điện thoại" (US7 AC7)? (c) Lịch có được "ưu tiên" khi chat hết hạn mức?
- **Ảnh hưởng:** BR9, BR10, AC30, AC31, AC48, AC49, US3 E10 ≈ 10–14 case. **QA tạm:** GA-05.

### Q-06 — Múi giờ: giờ nhập / hiển thị / so sánh "đã qua, 5 phút", "Hôm nay / Mai", "lần tới" theo giờ máy hay UTC+7?   [CHẶN NHÓM → GA-06 — BA, FE, BE]
- **Trích:** BR6 (`US4:71`); G3 (`US4:50`); AC4, AC16–AC18; BR14 (`US4:79`); G4 (`US4:54`); BR18. Đ-05.
- **Hỏi:** (a) Bánh xe giờ / lịch của máy chỉ là bộ chọn và giá trị luôn hiểu là giờ VN? Máy ở UTC+9 chọn 08:00 → lịch chạy 08:00 VN (06:00 giờ máy)? (b) Mọi giờ hiển thị (chip, G4, thông báo "HH:MM" AC48, push) theo VN hay giờ máy? (c) "Ngày đã qua / cách 5 phút" so với giờ VN hiện tại? (d) "Hôm nay / Mai" tính theo ngày VN? (e) Máy chỉnh sai giờ.
- **Ảnh hưởng:** BR6 (không AC) + AC4, AC16–AC18, AC20, AC25, AC37, AC48; nhân T12 ≈ 15–20 case. **QA tạm:** GA-06 (assert bất biến: giờ chạy thực không đổi theo múi giờ máy).

### Q-07 — Thông báo: quan hệ công tắc cấp lịch ↔ công tắc US3 BR13; mặc định; mục "Thông báo" ở menu "…"; 4 loại push thuộc công tắc nào?   [CHẶN NHÓM → GA-07 — BA, FE]
- **Trích:** AC19 (`US4:112`); AC29 (`US4:124`); BR12 (`US4:77`); BR2 (`US4:67`); AC48, BR17; `US3:76`. Đ-06, Đ-25.
- **Hỏi:** (a) Push kết quả gửi khi **công tắc lịch AND công tắc toàn cục "Kết quả của lịch đã đặt"** đều bật (và quyền OS)? Hay chỉ một? Bật công tắc lịch khi công tắc toàn cục tắt thì sao? (b) Mặc định công tắc lịch bật / tắt (AC6 ngụ ý bật)? (c) Mục "Thông báo" ở menu "…" làm gì (bật / tắt ngay, hay mở bảng, hay chỉ hiển thị trạng thái)? (d) Push "chưa chạy được vì hết hạn mức" (AC48), "tự tạm dừng" (BR17) và thẻ lỗi BR11: tuân công tắc nào, loại push nào của US3? (e) Đổi công tắc có hiệu lực từ lần chạy kế (BR15) hay ngay.
- **Ảnh hưởng:** AC19, AC29, AC44, AC46, AC48, BR12, US3 BR13 ≈ 12–16 case. **QA tạm:** GA-07.

### Q-08 — Lịch bị lỡ (hết hạn mức, tạm dừng qua giờ, lỗi): trạng thái, tab, lần tới, còn chiếm slot 5?   [MỘT PHẦN → GA-08 — BA]
- **Trích:** BR4, BR10, BR18; AC33, AC48, AC49, AC50. Đ-03, Đ-19.
- **Hỏi:** (a) Lịch **không lặp** hết hạn mức lúc đến giờ, người dùng "Bỏ qua lần này" → Đã hoàn thành / còn Đang hoạt động / chuyển tab nào? "Lần tới" hiện gì? (b) Không bấm gì: lịch kẹt Đang hoạt động chiếm slot? (c) "Chạy bù ngay" có hạn thời gian; với lịch lặp đã tới lần kế tiếp → hai lần chạy chồng, BR7 vế ≥ 1 giờ? (d) Lịch không lặp tạm dừng qua giờ rồi Chạy tiếp (AC33): "lần tới" của lịch không còn lần nào. (e) Lỗi hệ thống sau 3 lần thử lại: lịch không lặp còn Đang hoạt động?
- **Ảnh hưởng:** AC33, AC47, AC48, AC49, AC50, BR4 ≈ 10–14 case. **QA tạm:** GA-08 (không assert trạng thái sau lỡ, ĐO & GHI).

### Q-09 — Xoá cuộc trò chuyện / xoá toàn bộ kéo lịch: lịch mọi trạng thái, đang chạy, push đã gửi (trả lời OQ2 US3)?   [MỘT PHẦN → GA-09 — Hường (OQ2 US3), BE]
- **Trích:** BR16 (`US4:81`); `US3:70-71`, `:121`, `:135`, `:151`. Đ-27. Liên quan INTAKE-US3 Q-04, Q-17.
- **Hỏi:** (a) Xác nhận phương án 1 (xoá lịch cùng cuộc) là quyết định, không chỉ đề xuất (OQ2 US3 trống)? (b) Lịch Đã tạm dừng / Đã hoàn thành cũng xoá và cảnh báo AC32 hiện cho chúng? (c) Lịch **đang chạy** (kết quả đang tới) lúc xoá: kết quả đi đâu, có tính hạn mức? (d) Push đã gửi trước khi xoá, người dùng bấm sau khi xoá → đích (Q-12)? (e) Xoá toàn bộ khi có lịch đang chờ giờ: lịch ngừng chạy ngay? (f) Cuộc trò chuyện tạo từ lịch (BR3) bị người dùng xoá riêng rồi — lịch xoá theo.
- **Ảnh hưởng:** US3 AC32 / AC33 / AC43 + US4 AC11, AC36 ≈ 10–14 case. **QA tạm:** GA-09.

### Q-10 — Lịch tạo từ trang Lịch đã đặt: cuộc trò chuyện BE tạo khi nào, hiện ở menu US3, thẻ quyền, màn sau khi lưu?   [MỘT PHẦN → GA-10 — BA, BE]
- **Trích:** BR1(b), BR3 (`US4:66`, `:68`); AC41 (`US4:137`); user flow `US4:42`; `US3:64`. Đ-08, Đ-24, Đ-28.
- **Hỏi:** (a) Cuộc trò chuyện tạo ngay khi lưu lịch hay khi chạy lần đầu? Có hiện ở menu trái (US3 BR1 "chưa gửi câu nào thì không lưu")? (b) Tiêu đề = tên lịch; đổi tên lịch / đổi tên cuộc có đồng bộ? (c) Sau khi lưu từ bảng "Lịch mới": đóng bảng về G4? thông báo nổi? chip ở đâu? (d) **Thẻ "Bật thông báo…" (BR13) hiện ở đâu** khi người dùng không ở trong hội thoại? (e) Xoá lịch thì cuộc rỗng còn không.
- **Ảnh hưởng:** AC41, BR1(b), BR3, BR13, AC6–AC8 (nhánh G4) ≈ 8–12 case. **QA tạm:** GA-10.

### Q-11 — Lọc theo cuộc trò chuyện (US3 AC40 / E7) và đường vào / ra trang Lịch đã đặt   [MỘT PHẦN → GA-11 — BA, Design]
- **Trích:** `US3:131`, `:55`; `US4:133-138`, `:100`. Đ-26. Liên quan INTAKE-US3 Q-12, Q-21(d), Q-43.
- **Hỏi:** (a) Trang G4 có chế độ "đã lọc" (nhãn lọc, tab, bỏ lọc, "+ Lịch mới" khi đang lọc gắn cuộc hiện tại)? (b) "Cuộc trò chuyện có lịch" = ≥ 1 lịch ở tab nào (kể cả Đã hoàn thành)? (c) Từ menu trái vào Lịch đã đặt: menu có đóng? Back / thoát về đâu (menu, màn chat)? (d) Thẻ G12 "Xem lịch đã đặt" → G4 rồi Back về chat?
- **Ảnh hưởng:** US3 AC8 / AC40 + US4 AC37 ≈ 6–10 case. **QA tạm:** GA-11.

### Q-12 — Deep link / push: tài khoản khác đăng nhập, cuộc / lịch đã xoá, app tắt, nội dung trên màn khoá, push sau đăng xuất   [MỘT PHẦN → GA-12 (bất biến bảo mật) — BE, FE, BA; security]
- **Trích:** AC45 (`US4:142`), AC44, AC46, BR12; §8 deep link (`US4:153`); G5 (`US4:56`). Đ-15.
- **Hỏi:** (a) Bấm push của A khi đang đăng nhập B: không lộ nội dung A — hiện gì (thông báo, về trang chủ)? (b) Cuộc / lịch đã xoá sau khi push gửi: hiện gì? (c) App tắt hẳn / nền: cold start vào đúng cuộc, cuộn tới "kết quả vừa có" khi có nhiều kết quả chưa xem? (d) Chưa đăng nhập → đăng nhập xong vào đích; đăng nhập sai tài khoản? (e) Nội dung tóm tắt (≤ 100 ký tự) trên màn khoá: có thể ẩn nội dung (cài đặt OS / app)? (f) Đăng xuất: huỷ push token, không nhận push tài khoản cũ?
- **Ảnh hưởng:** AC44, AC45, AC46, BR12 + security ≈ 12–16 case. **QA tạm:** GA-12 (bất biến, vi phạm = Critical bảo mật).

### Q-13 — Quyền thông báo 3 trạng thái × Android 13+ / ≤ 12 / iOS: bấm "Bật" khi OS không hỏi lại; thẻ cho lịch kế tiếp   [MỘT PHẦN — BA, FE]
- **Trích:** AC6–AC8 (`US4:97-99`); BR13 (`US4:78`); AC19; §8 (`US4:157`). Đ-07. Liên quan INTAKE-US3 Q-45.
- **Hỏi:** (a) "Chưa cấp" gồm "đã từ chối"? Thẻ có hiện lại ở lịch mới sau khi đã từ chối (BR13 "tối đa 1 lần / lịch")? (b) Bấm "Bật" khi OS không còn hiện hộp thoại (iOS đã từ chối, Android 13+ từ chối 2 lần): thẻ làm gì, có nút mở Cài đặt máy? (c) Android ≤ 12 không có hộp thoại runtime: "Bật" làm gì; công tắc lịch? (d) Dòng "Đã bật thông báo" tồn tại bao lâu? (e) Cấp quyền từ Cài đặt máy rồi quay lại app: thẻ / công tắc cập nhật?
- **Ảnh hưởng:** AC6, AC7, AC8, AC19 ≈ 10–12 case (× 3 trạng thái × OS). **QA tạm:** assert chữ nguyên văn AC; hành vi OS ĐO & GHI theo OS.

### Q-14 — "Chạy ngay" / menu "…": màn hết hạn mức (US7 màn 16) từ G4, bảng có thay đổi chưa lưu, nhấp đúp, lịch tạm dừng / hoàn thành   [MỘT PHẦN — BA, FE]
- **Trích:** AC29–AC31 (`US4:124-126`), AC49 (`US4:147`); G3 / G8 (`US4:50`, `:52`); `US7:48`, `:83-84`. Đ-09, Đ-14.
- **Hỏi:** (a) "Màn hết hạn mức" khi bấm "Chạy ngay" từ bảng Sửa lịch / dòng G4: mở cuộc trò chuyện rồi hiện thẻ US7 trong ô chat, hay popup tại chỗ? Chưa xác thực có nút xác thực? (b) Bảng có thay đổi chưa lưu + "Chạy ngay": chạy bản đã lưu hay bản đang sửa; hỏi lưu? (c) Nhấp đúp "Chạy ngay" → mấy lần chạy / mấy câu? (d) "Chạy ngay" cho lịch Đã tạm dừng / Đã hoàn thành có cho, đổi trạng thái? (e) "Mở cuộc trò chuyện" khi lịch tạo từ G4 chưa chạy lần nào.
- **Ảnh hưởng:** AC29–AC31, AC49 ≈ 10–12 case. **QA tạm:** ĐO & GHI + bất biến (không chạy trùng).

### Q-15 — OQ2: tài khoản dùng chung chạy được khi người dùng không mở app; chịu bao nhiêu lịch cùng giờ; dung sai giờ; chạy trùng?   [CHẶN THỰC THI (không chặn thiết kế) → GA-13 — BE]
- **Trích:** OQ2 (`US4:164`); AC43, AC44 (`US4:140-141`); §8 (`US4:152`).
- **Hỏi:** (a) Chạy nền xác nhận. (b) Dung sai giờ chạy (đúng giờ ±bao lâu; AC43 không có ngưỡng; AC44 chỉ "1 phút sau khi có kết quả"). (c) Nhiều lịch cùng giờ (vd 08:00 sáng thứ Hai): xếp hàng, độ trễ, có lịch bị bỏ? (d) Idempotent: mỗi giờ hẹn đúng 1 lần chạy, 1 kết quả, 1 câu hạn mức dù retry / nhiều worker? (e) BE ngừng / khởi động lại đúng giờ hẹn: lịch lỡ có bù không.
- **Ảnh hưởng:** AC43, AC44, BR9, BR11 ≈ 8–12 case (tải đồng giờ chỉ ĐO & GHI khi Dev cho tải). **QA tạm:** GA-13.

### Q-16 — BR11 thử lại 3 lần / 15 phút và thẻ lỗi "Chạy lại": chi tiết (không AC)   [CHẶN THỰC THI một phần — BE, BA]
- **Trích:** BR11 (`US4:76`); §8 (`US4:152`, `:155`). Đ-13.
- **Hỏi:** (a) Khoảng cách các lần thử; (b) chữ thẻ lỗi, nút "Chạy lại"; (c) "Chạy lại" tính 1 câu khi thành công; có giới hạn; (d) có push khi lỗi; (e) lần chạy kế của lịch lặp rơi vào lúc đang retry; (f) cách giả lập lỗi BE trên môi trường test.
- **Ảnh hưởng:** BR11 ≈ 6–10 case. **QA tạm:** viết bước, Expected phần ngoài BR11 `Chờ Q-16`; `Blocked (Chờ Q-18)` khi chưa có fault-injection.

### Q-17 — Admin: cấu hình số lịch tối đa, số lần thử lại, độ dài khung ở đâu (US8 chưa có)?   [CHẶN THỰC THI — BA, BE]
- **Trích:** BR8 (`US4:73`); §3 ngoài phạm vi (`US4:35`); §8 (`US4:155`); `US8:41`, `:17`. Đ-02, Đ-23.
- **Hỏi:** US4 §3 nói trang Admin ngoài phạm vi, §8 cần Admin — có bổ sung vào US8 không; QA chỉnh số lịch tối đa / lần thử lại thế nào để test biên; "5 giờ" trong AC48 có đổi theo US8.
- **Ảnh hưởng:** biên BR8 (4 / 5 / 6), BR11. **QA tạm:** test với giá trị mặc định 5 / 3; không test đổi cấu hình.

### Q-18 — Môi trường rút ngắn chu kỳ, seed, reset, kích push / chạy, xem dữ liệu BE (cờ vượt BR7)   [CHẶN THỰC THI (không chặn thiết kế) → GA-18 — Dev, QA lead]
- **Trích:** §8 QA (`US4:157`); BR7 (`US4:72`); `US7:105`. Đ-04.
- **Hỏi:** §6 "Yêu cầu Dev" (1)–(9): chu kỳ rút ngắn vượt BR7 / BR2, hạn mức nhỏ, tài khoản T0–T13, seed lịch, reset, kích chạy / push, log hàng đợi, fault-injection, 3 trạng thái quyền, build đủ US1 / US3 / US4 / hàng F, phiên bản, feature flag.
- **Ảnh hưởng:** mọi case "đến giờ", BR10, BR11, BR17. Khi chưa có điều kiện → `Blocked (Chờ Q-18)`.

### Q-19 — OQ7: nội dung 4 mẫu gợi ý; mặc định của bảng "Lịch mới" (ngày, giờ, kiểu lặp)   [MỘT PHẦN — Hường]
- **Trích:** OQ7 (`US4:169`); G4 (`US4:54`); AC41 (`US4:137`).
- **Hỏi:** Tên / nội dung / kiểu lặp / giờ của 4 mẫu; ngày bắt đầu mặc định (hôm nay / mai) và giờ mặc định "Lịch mới" trống; mẫu có giờ đã qua trong ngày hôm nay thì sao.
- **QA tạm:** assert "có đúng 4 dòng" và "điền sẵn 4 trường"; nội dung `Chờ Q-19`.

### Q-20 — OQ8: màn "Tuỳ chỉnh…" (AC26) và hộp thoại "Bỏ thay đổi?" (AC21) cần vẽ thêm   [KHÔNG CHẶN — Hường, Design]
- **Trích:** OQ8 (`US4:170`); AC21, AC26. **Hỏi:** ô "Mỗi [N] [ngày/tuần]" là chọn hay nhập; N ngoài 1–30 (0, 31, chữ, rỗng); "Tuỳ chỉnh" kèm chọn thứ; Back / vuốt / chạm ngoài khi đã đổi → cùng "Bỏ thay đổi?"
- **QA tạm:** chữ AC21 nguyên văn; AC26 ĐO & GHI theo build.

### Q-21 — Kiểu lặp & trường: lần chạy đầu, Hằng tuần mặc định, Tuỳ chỉnh, Hằng tháng, validation   [MỘT PHẦN → GA-14 — BA]
- **Trích:** BR5 (`US4:70`); AC1, AC18, AC23–AC28. Đ-18.
- **Hỏi:** (a) Lần đầu = lần khớp đầu tiên ≥ Ngày bắt đầu + Giờ? Hằng tuần chọn T2 mà bắt đầu T4. (b) AC18 / BR7 kiểm theo Ngày bắt đầu + Giờ hay lần chạy thực đầu? (c) Hằng tuần mặc định thứ của Ngày bắt đầu? (d) Tuỳ chỉnh "mỗi 1 ngày" / "mỗi 1 tuần" ≡ Hằng ngày / Hằng tuần; mỗi N tuần chọn thứ nào? (e) Hằng tháng ngày 31: sau tháng 30 ngày quay lại 31? 29/02 năm không nhuận; (f) giới hạn Ngày bắt đầu xa; giờ 00:00 / 23:55.
- **QA tạm:** GA-14.

### Q-22 — Thao tác theo tab và sửa lịch Đã hoàn thành / Đã tạm dừng   [KHÔNG CHẶN — BA]
- **Trích:** AC29, AC38, AC40 (`US4:124`, `:134`, `:136`); BR15. Đ-14, Đ-19.
- **Hỏi:** Menu "…" từng tab; sửa lịch Đã hoàn thành đổi ngày giờ sang tương lai → sống lại (đếm slot, kiểm đủ 5)? Sửa lịch Đã tạm dừng có tự chạy tiếp? Danh sách tab hoàn thành có giới hạn / phân trang / dọn sau thời gian?
- **QA tạm:** ĐO & GHI.

### Q-23 — "Đang mở cuộc trò chuyện" (AC46) và "đã xem" (BR17): định nghĩa, nền / foreground, hai thiết bị   [KHÔNG CHẶN — BA, FE]
- **Trích:** AC46 (`US4:143`); BR12, BR17. Đ-12, Đ-15.
- **Hỏi:** "Đang mở" = foreground và màn đó; app nền / máy khoá; máy thứ hai nhận push? Mở kết quả bằng cách khác tính "xem".
- **QA tạm:** assert AC46 ở ca foreground rõ ràng; còn lại ĐO & GHI.

### Q-24 — AC48 / AC49: chữ "5 giờ", "HH:MM" (ngày?), thời điểm tính, push trùng "Hạn mức mở lại"   [KHÔNG CHẶN — BA]
- **Trích:** AC48 (`US4:146`); `US3:76`; `US8:41`. Đ-10.
- **Hỏi:** "5 giờ" động theo US8; HH:MM sang ngày hôm sau; xem thẻ sau khi hạn mức đã mở lại (chữ còn nguyên? "Chạy bù ngay" chạy được); hai push (AC48 + "Hạn mức mở lại") gửi cả hai?
- **QA tạm:** assert câu nguyên văn AC48; phần còn lại ĐO & GHI.

### Q-25 — Chip lịch: ngày tương đối (BR14), BR15 vs AC12 (chip trong kết quả cũ), chip khi lịch bị đổi ở máy khác   [KHÔNG CHẶN — BA, FE]
- **Trích:** BR14 (`US4:79`); BR15 (`US4:80`); AC11, AC12; G6. Đ-11, Đ-17.
- **Hỏi:** Quy tắc Hôm nay / Mai / thứ / "T4 04/11" (từ bao xa dùng ngày); chip cũ trong kết quả cũ cập nhật hay giữ bản lúc chạy; chip lịch đã xoá có còn "Lịch đã xoá" sau tải lại.
- **QA tạm:** assert ví dụ nguyên văn BR14; còn lại ĐO & GHI.

### Q-26 — Đặt lịch bằng lời: nội dung câu hỏi của lịch lấy từ đâu; tên BE tự đặt (trùng, ký tự)   [KHÔNG CHẶN — BE, BA]
- **Trích:** AC5 (`US4:96`); BR2 (`US4:67`). Đ-16.
- **Hỏi:** Nội dung lịch = nguyên câu hay BE diễn đạt lại; câu > 1.000 ký tự; tên BE đặt có dấu / emoji, trùng tên, đếm 60 theo ký tự thấy được.
- **QA tạm:** assert ≤ 60 / ≤ 1.000; ĐO & GHI.

### Q-27 — AC2: thẻ lựa chọn US1 BR13 (chưa có tài liệu): hành vi chọn giờ, "Khác, mình tự nhập"   [CHẶN THỰC THI một phần — BA (US1)]
- **Trích:** AC2 (`US4:93`). **Hỏi:** chọn giờ rồi "đặt lại" tự động hay người dùng gõ lại; "Khác, mình tự nhập" mở ô gì; giờ gợi ý đã qua trong ngày (07:00 lúc 10:00) bị ẩn / chọn thì báo AC4?
- **QA tạm:** assert chữ + 5 lựa chọn; phần sau `Chờ Q-27` (GA-16).

### Q-28 — Đa thiết bị: lịch / chip / push khi hai máy cùng tài khoản; đủ 5 lịch race; sửa chéo   [MỘT PHẦN → GA-15 — BA, BE]
- **Trích:** BR8, BR12, AC44, AC46; INTAKE-US3 Q-01, Q-46. **Hỏi:** push tới máy nào / cả hai; tạo lịch thứ 5 / 6 từ 2 máy cùng lúc; sửa / xoá lịch máy A khi máy B đang mở bảng sửa; phiên đơn (INTAKE-US3 Q-46) làm nhóm này `Blocked`?
- **QA tạm:** GA-15.

### Q-29 — Trạng thái tài khoản: đăng xuất, xoá, khoá, đổi mật khẩu — lịch có tiếp tục chạy và tiêu hao hạn mức?   [MỘT PHẦN — BA, BE; security / chi phí]
- **Trích:** BR9 (chi phí `US4:13`); không AC. **Hỏi:** đăng xuất vẫn chạy lịch / push? Tài khoản bị khoá / xoá: lịch dừng ngay, dữ liệu? Có theo workspace (INTAKE-US3 Q-28)?
- **QA tạm:** bất biến GA-12 (3): không push tài khoản cũ sau đăng xuất; còn lại ĐO & GHI.

### Q-30 — Figma G1–G13, wireframe artifact và bảng "Lịch mới" không đọc được   [CHẶN THỰC THI phần UI chi tiết → GA-16 — Design]
- **Trích:** `US4:7`, `:156`. **Hỏi:** ai cấp ảnh / Figma (bố cục, màu chip xanh / xám, nhãn xanh lá "Đã đặt lịch", thẻ cam G11, biểu tượng)? Cho tới khi có: assert **chữ trong dấu "…" của AC** + hành vi; bố cục / màu ĐO & GHI theo build.
- **QA tạm:** GA-16.

### Q-31 — Mã lỗi BE trống và câu thông báo cho lỗi ngoài AC   [KHÔNG CHẶN — BE, BA]
- **Trích:** cột "Mã lỗi BE" (`US4:89`, `:92-148`); chỉ AC22 có câu lỗi lưu. **Hỏi:** thông báo cho mất mạng khi tạo / sửa / tạm dừng / chạy tiếp / xoá / chạy ngay; lịch không còn tồn tại (xoá ở máy khác); hết phiên; không có quyền; quá thời gian.
- **QA tạm:** ĐO & GHI câu thông báo thật; assert bất biến (không mất dữ liệu, không tạo trùng, không crash).

### Q-32 — Mức nghiệm thu a11y (VoiceOver / TalkBack) cho chip, bảng sửa, bánh xe giờ, thẻ, hộp thoại   [KHÔNG CHẶN → GA-17 — BA, QA lead]
- **Trích:** US4 không có yêu cầu a11y. Cùng loại INTAKE-US3 Q-29 — có trả lời chung cho app thì dùng lại.

*Q-33…Q-61 phát sinh ở Phase 3 (case part P1–P8; file gộp hiện **486 case** = 483 sau gộp 8 part + 3 case Edge bổ sung sau review 18/11; Hồng duyệt 17/11/2026). Mã tạm `Q-P<n>-nn` trong từng file part đổi sang mã chính thức theo bảng "Bước gộp" ở `wiki/qa/test-cases/_parts-GONI-US4/BRIEF.md`. **ID case = ID hiện hành (đã đổi theo ID-MAP 18/11)** trong `wiki/qa/test-cases/GONI-US4.md`; ID part cũ tra ngược ở `wiki/qa/test-cases/_parts-GONI-US4/ID-MAP.md`. Mọi Q dưới đây chưa gửi BA trừ khi ghi khác.*

### Q-33 — Giờ trong câu nói không chia hết 5 phút ("8 giờ 37"): giữ giờ lẻ, làm tròn bước 5 phút hay hỏi lại?   [KHÔNG CHẶN — BA, BE; phát sinh ở P1 (Q-P1-01)]
- **Trích:** BR2 "giờ (bước 5 phút)" (`US4:67`); AC4 (`US4:95`); AC1 (`US4:92`).
- **Ảnh hưởng:** [GNDL_011] (phần phụ), [GNDL_349]. **QA tạm:** assert lịch được tạo khi giờ nói cách ≥ 6 phút; giờ hiển thị trên chip / câu xác nhận / ô Giờ `Chờ`; nhóm B ĐO & GHI.

### Q-34 — Định dạng giờ / ngày trong câu xác nhận AC1 ("8:00" hay "08:00"; "T2, 16/11"); phần "gửi … vào" thay bằng gì?   [KHÔNG CHẶN — BA; phát sinh ở P1 (Q-P1-02)]
- **Trích:** AC1 (`US4:92`) ↔ AC3 (`US4:94`) / G2 (`US4:49`). Liên quan Đ-17.
- **Ảnh hưởng:** [GNDL_001] (phần phụ). **QA tạm:** assert các cụm chữ cố định; định dạng giờ / ngày `Chờ`.

### Q-35 — Lịch lặp có giờ hôm nay vừa qua ("Mỗi ngày lúc 13 giờ" khi đang 14:20): báo AC4 hay tạo lịch với lần đầu là ngày mai?   [KHÔNG CHẶN — BA; phát sinh ở P1 (Q-P1-03)]
- **Trích:** AC4 "Thời gian đã qua" (`US4:95`) ↔ BR5 kiểu lặp (`US4:70`). Liên quan Q-21 / GA-14.
- **Ảnh hưởng:** [GNDL_358]. **QA tạm:** ĐO & GHI theo GA-14 (lần chạy đầu = lần khớp đầu tiên ≥ hiện tại + 5 phút).

### Q-36 — Câu vừa đủ 5 lịch vừa giờ đã qua / thiếu giờ: thứ tự xử lý là giờ trước rồi mới tới đủ 5?   [KHÔNG CHẶN — BA; phát sinh ở P1 (Q-P1-04)]
- **Trích:** flow chữ do QA chép từ ảnh (`US4:42`) ↔ AC9 (`US4:100`).
- **Ảnh hưởng:** [GNDL_022], [GNDL_023]. **QA tạm:** theo thứ tự trong flow `US4:42` (đủ việc và giờ → giờ hợp lệ → đủ 5 lịch).

### Q-37 — Thẻ "Bật thông báo…" chỉ hiện sau lịch đầu tiên của tài khoản hay mỗi lịch mới (khi chưa cấp quyền) đều có thẻ riêng?   [MỘT PHẦN — BA; phát sinh ở P1 (Q-P1-05)]
- **Trích:** §3 "Xin quyền thông báo sau khi đặt lịch lần đầu" (`US4:29`) ↔ BR13 "tối đa 1 lần cho mỗi lịch" (`US4:78`). Liên quan Q-13 / Đ-07.
- **Ảnh hưởng:** [GNDL_040] (phần phụ), [GNDL_035] (chặn, cùng Q-13(a)). **QA tạm:** assert mỗi lịch không quá 1 thẻ; "lịch 2 có thẻ không" `Chờ`.

### Q-38 — Ô tên / ô nội dung chỉ có dấu cách (hoặc ký tự trắng): coi là trống hay hợp lệ; có cắt khoảng trắng đầu / cuối khi lưu?   [MỘT PHẦN — BA, FE; phát sinh ở P2 (Q-P2-01)]
- **Trích:** BR2 "tên (1–60 ký tự)" (`US4:67`); AC14 (`US4:107`).
- **Ảnh hưởng:** [GNDL_061] (1 case `Chờ Q-38`). **QA tạm:** `Chờ`; bug nếu lưu được tên rỗng thật.

### Q-39 — Chip lịch Đã hoàn thành (không lặp chạy xong) hiển thị ra sao và có bấm được để mở bảng Sửa lịch không?   [KHÔNG CHẶN — BA, FE; phát sinh ở P2 (Q-P2-02)]
- **Trích:** BR14 (`US4:79`) chỉ định nghĩa hoạt động / tạm dừng / đã xoá; AC10 (`US4:102`); BR4. Gần Q-22.
- **Ảnh hưởng:** [GNDL_370]. **QA tạm:** ĐO & GHI.

### Q-40 — AC24 "phải còn ít nhất 1 thứ": bỏ chọn thứ cuối cùng thì nút không bỏ chọn được hay hiện lỗi + nút tích mờ; chữ thông báo?   [MỘT PHẦN — BA, FE; phát sinh ở P3 (Q-P3-01)]
- **Trích:** AC24 (`US4:118`).
- **Ảnh hưởng:** [GNDL_104] (1 case). **QA tạm:** chỉ assert còn ≥ 1 thứ được chọn.

### Q-41 — BR7 vế "hai lần chạy cách ≥ 1 giờ": có áp cho "Chạy ngay" / "Chạy bù ngay"; hai lần cách < 1 giờ thì lần sau bị bỏ, dời hay vẫn chạy?   [MỘT PHẦN — BA, BE; phát sinh ở P3 (Q-P3-02)]
- **Trích:** BR7 (`US4:72`). Liên quan Đ-04, Q-18.
- **Ảnh hưởng:** [GNDL_148], [GNDL_149], [GNDL_310]. **QA tạm:** chỉ assert mỗi lần chạy xảy ra tính đúng 1 câu.

### Q-42 — BR7 / AC18 "ít nhất 5 phút": so sánh theo giây hay làm tròn phút (đúng 5 phút 00 giây hợp lệ không); nút tích mờ do FE hay BE từ chối khi lưu?   [KHÔNG CHẶN — BA, FE; phát sinh ở P3 (Q-P3-03)]
- **Trích:** BR7 (`US4:72`); AC18 (`US4:111`).
- **Ảnh hưởng:** [GNDL_380]. **QA tạm:** ĐO & GHI; biên kiểm bằng nấc giờ (GA-22).

### Q-43 — "Chạy ngay" cho lịch Không lặp lại: sau khi chạy xong chuyển "Đã hoàn thành" hay vẫn "Đang hoạt động" và vẫn chạy đúng giờ hẹn?   [MỘT PHẦN — BA; phát sinh ở P4 (Q-P4-01)]
- **Trích:** BR4 (`US4:69`); AC30 (`US4:125`) chỉ nói "lịch định kỳ không đổi". Liên quan Q-08.
- **Ảnh hưởng:** [GNDL_162]. **QA tạm:** assert +1 câu; trạng thái sau chạy `Chờ`.

### Q-44 — Kết quả "Chạy ngay" có kèm chip lịch + chip "Sửa lịch" / "Tạm dừng lịch" như lần đúng giờ không; có push khi đang ở chính cuộc trò chuyện / đã thoát app?   [MỘT PHẦN — BA, FE; phát sinh ở P4 (Q-P4-02)]
- **Trích:** AC30 (`US4:125`); AC43 (`US4:140`); BR12.
- **Ảnh hưởng:** [GNDL_159] (`Chờ`), [GNDL_395] (ĐO & GHI). **QA tạm:** như trên.

### Q-45 — "Chạy tiếp" khi lần kế của lịch lặp cách hiện tại dưới 5 phút (hoặc đúng lúc bấm): chạy lần đó hay bỏ sang lần sau; BR7 ≥ 5 phút áp cả sau Chạy tiếp?   [KHÔNG CHẶN — BA; phát sinh ở P4 (Q-P4-03)]
- **Trích:** AC33 (`US4:128`); BR7 (`US4:72`).
- **Ảnh hưởng:** [GNDL_392]. **QA tạm:** ĐO & GHI.

### Q-46 — Nút "Huỷ" ở hộp thoại "Xoá lịch này?" quay về bảng Sửa lịch hay trang G4 hay đóng hết; sau thông báo chặn AC34 bảng còn mở hay đóng?   [KHÔNG CHẶN — BA, FE; phát sinh ở P4 (Q-P4-04)]
- **Trích:** AC34–AC35 (`US4:129-130`); AC30 "đóng bảng" không áp khi bấm từ dòng G4.
- **Ảnh hưởng:** [GNDL_393]. **QA tạm:** ĐO & GHI.

### Q-47 — AC39 "một dòng giải thích" không có chữ ở cả 3 tab (G10 cũng chỉ ghi "+ giải thích"); câu đầy đủ của tab "Đã tạm dừng" có phải "Chưa có lịch nào đã tạm dừng"?   [KHÔNG CHẶN → GA-25 — BA; phát sinh ở P5 (Q-P5-01)]
- **Trích:** `US4:135`, G10 `US4:55`. Liên quan Đ-17.
- **Ảnh hưởng:** [GNDL_202]–[GNDL_204] (presence), [GNDL_206] (`Chờ`). **QA tạm:** GA-25 cho câu tab; chữ dòng giải thích `Chờ`.

### Q-48 — AC38 "[ngày]" của "Tạm dừng từ [ngày]" và "[ngày giờ]" của "Đã chạy [ngày giờ]": mốc nào, định dạng, "sắp mới trước" theo mốc nào; có hiện "lần tới"?   [KHÔNG CHẶN → GA-26 — BA; phát sinh ở P5 (Q-P5-02)]
- **Trích:** `US4:134`.
- **Ảnh hưởng:** [GNDL_197], [GNDL_199], [GNDL_200], [GNDL_201], [GNDL_401], [GNDL_486]. **QA tạm:** GA-26.

### Q-49 — Bấm mẫu gợi ý khi đã đủ 5 lịch: chặn như AC34 ngay khi bấm mẫu, hay mở bảng rồi chặn lúc lưu?   [MỘT PHẦN (data-integrity, BR8) — BA, FE; phát sinh ở P5 (Q-P5-03)]
- **Trích:** AC42 chỉ nêu "+ Lịch mới" (`US4:137-138`). Liên quan Q-04.
- **Ảnh hưởng:** [GNDL_408]. **QA tạm:** ĐO & GHI + bất biến "không vượt 5".

### Q-50 — Mục "Mẫu gợi ý" hiện ở những tab nào; có ẩn khi tab đã có lịch không?   [KHÔNG CHẶN — BA, Design; phát sinh ở P5 (Q-P5-04)]
- **Trích:** G4 (`US4:54`); AC39 (`US4:135`).
- **Ảnh hưởng:** [GNDL_409]. **QA tạm:** ĐO & GHI.

### Q-51 — Chip lịch trong kết quả (BR14, G6): phần "[thứ/ngày] [giờ]" là của lần chạy vừa xong hay lần kế; ngày tương đối tính theo lúc chạy hay lúc xem; chip kết quả cũ đổi khi sửa lịch?   [MỘT PHẦN — BA; phát sinh ở P6 (Q-P6-01); gần Q-25]
- **Trích:** BR14 (`US4:79`); G6 (`US4:57`).
- **Ảnh hưởng:** [GNDL_236]. **QA tạm:** assert phần "· [tên lịch]" nguyên văn; phần ngày giờ ĐO & GHI.

### Q-52 — Tóm tắt push ≤ 100 ký tự (BR12): đếm theo ký tự nhìn thấy; "Chạm để xem." có tính vào 100; dài hơn thì cắt thẳng hay thêm "…"; tóm tắt do BE tạo riêng hay cắt đầu câu trả lời?   [MỘT PHẦN → GA-28 — BA, BE; phát sinh ở P6 (Q-P6-02)]
- **Trích:** BR12 (`US4:77`).
- **Ảnh hưởng:** [GNDL_245] (`Chờ`), [GNDL_243], [GNDL_244], [GNDL_420]. **QA tạm:** GA-28; cách cắt ĐO & GHI.

### Q-53 — Push khi app foreground ở màn khác (AC45, AC46): có hiện thông báo (banner hệ thống / trong app); bấm vào thì làm gì?   [MỘT PHẦN — BA, FE; phát sinh ở P6 (Q-P6-03); gần Q-23]
- **Trích:** `US4:142-143` (AC46 chỉ cấm push khi đang mở chính cuộc).
- **Ảnh hưởng:** [GNDL_261] (`Chờ`). **QA tạm:** ĐO & GHI hành vi hiển thị.

### Q-54 — Chip "Sửa lịch" / "Tạm dừng lịch" trong kết quả (G6): bấm mở bảng nào; "Tạm dừng lịch" có hộp xác nhận / thông báo nổi / đổi chip như AC32?   [KHÔNG CHẶN — BA; phát sinh ở P6 (Q-P6-04)]
- **Trích:** AC43 (`US4:140`); G6 (`US4:57`).
- **Ảnh hưởng:** [GNDL_416], [GNDL_417]. **QA tạm:** nhóm B ĐO & GHI.

### Q-55 — AC48: "[T2 08:00]" trong "Lịch [T2 08:00] chưa chạy được" dùng nhãn chip hay luôn "thứ + giờ"; câu "Lịch tuần sau vẫn chạy như thường." cố định hay đổi theo kiểu lặp?   [KHÔNG CHẶN → GA-30 — BA; phát sinh ở P7 (Q-P7-01)]
- **Trích:** AC48 (`US4:146`); G11 (`US4:58`). Liên quan Q-24.
- **Ảnh hưởng:** [GNDL_267], [GNDL_268], [GNDL_433]. **QA tạm:** GA-30 + assert nguyên văn ở lịch Hằng tuần; kiểu lặp khác ĐO & GHI.

### Q-56 — AC50: "[lần tới]" là giá trị gì với lịch đã tạm dừng (BR18 chỉ nói lịch đang hoạt động luôn có lần tới); lịch Không lặp đã qua giờ thì câu gì?   [MỘT PHẦN — BA; phát sinh ở P7 (Q-P7-02)]
- **Trích:** AC50 (`US4:148`). Liên quan Q-08.
- **Ảnh hưởng:** [GNDL_293], [GNDL_299] (1 case `Chờ` toàn phần). **QA tạm:** assert phần cố định của câu; [lần tới] `Chờ`.

### Q-57 — BR11 "thử lại tối đa 3 lần trong 15 phút": 3 lần thử lại sau lần đầu (tổng 4 lần gọi) hay tổng 3 lần gọi; 15 phút từ giờ hẹn hay từ lần lỗi đầu?   [MỘT PHẦN → GA-29 — BE, BA; phát sinh ở P7 (Q-P7-03)]
- **Trích:** BR11 (`US4:76`). Liên quan Q-16.
- **Ảnh hưởng:** [GNDL_284]–[GNDL_287]. **QA tạm:** GA-29.

### Q-58 — Làm rõ Q-03 (b)(c): "Chạy ngay" và "Chạy bù ngay" luôn kèm mở cuộc trò chuyện — nếu "mở cuộc" = "mở kết quả" thì hai đường này luôn reset bộ đếm 5 lần của BR17; "mở kết quả" là vào cuộc, cuộn tới kết quả hay bấm vào kết quả?   [KHÔNG CHẶN (đã có GA-03) — Hường, BA; phát sinh ở P7 (Q-P7-04)]
- **Trích:** BR17 (`US4:82`); AC31 (`US4:126`); AC43 (`US4:140`).
- **Ảnh hưởng:** [GNDL_445], [GNDL_447] (và Expected [GNDL_298]). **QA tạm:** GA-03 (vào cuộc bằng bất kỳ đường nào = mở) + ĐO & GHI.

### Q-59 — Thanh % hạn mức có đủ độ phân giải để thấy 1 câu (so với 2 câu); có chỗ nào hiện "còn N câu" hoặc Dev đọc được số câu đã tính theo từng lần chạy?   [CHẶN THỰC THI một phần (không chặn thiết kế) → GA-32 — BA, Dev; phát sinh ở P8 (Q-P8-01)]
- **Trích:** BR9 (`US4:74`) + US7 thanh % hạn mức (`US7:62`). Liên quan Q-18 #2, #5.
- **Ảnh hưởng:** [GNDL_302]–[GNDL_310], [GNDL_331], [GNDL_336]–[GNDL_338], [GNDL_340] (phép đo Δ), phần lớn nhóm "Bất biến hạn mức". **QA tạm:** hạn mức nhỏ (Q-18) để 1 câu là 1 mốc nhìn thấy + Dev đọc số câu; không có → ghi "chưa kiểm tầng BE", user chấp nhận.

### Q-60 — "Chạy ngay" từ hai máy trong ≤ 1 giây, hoặc "Chạy lại" cùng một thẻ lỗi từ hai máy: BE gộp thành 1 lần (idempotent) hay coi là 2 thao tác hợp lệ?   [KHÔNG CHẶN — BE; phát sinh ở P8 (Q-P8-02)]
- **Trích:** BR9 (`US4:74`); AC30 (`US4:125`); BR11 (`US4:76`). Liên quan Q-14, Q-15, GA-13.
- **Ảnh hưởng:** [GNDL_303], [GNDL_304], [GNDL_305]. **QA tạm:** assert bất biến Δ = số kết quả; "Chạy lại" cùng giờ hẹn ≤ 1 kết quả; "Chạy ngay" hai máy N = 1 hoặc 2 đều chấp nhận.

### Q-61 — Người mở link chia sẻ của cuộc có lịch (không đăng nhập) có thấy chip lịch không; chip có bấm được / lộ tên lịch không?   [KHÔNG CHẶN → GA-31 — BA (hàng F / US3); phát sinh ở P8 (Q-P8-03)]
- **Trích:** AC10 (`US4:102`); GA-12 (2); hàng F chưa có tài liệu.
- **Ảnh hưởng:** [GNDL_453]. **QA tạm:** ĐO & GHI + GA-31.

### Mâu thuẫn spec gửi BA (không phải Q thường)

Theo dòng cuối BRIEF "Bước gộp" (17/11/2026): gửi BA như **mâu thuẫn giữa các điều khoản**, không đưa vào hàng đợi Q thường:
1. **Đ-24** — US4 BR3 BE tạo cuộc trò chuyện rỗng cho lịch tạo từ G4 ↔ US3 BR1 "chưa gửi câu nào thì không lưu" (`US4:68` ↔ `US3:64`).
2. **Đ-01** — AC9 "không tính hạn mức" ↔ BR9 "câu đặt lịch ở G1 tính 1 câu" (`US4:100` ↔ `US4:74`).
3. **Đ-11** — AC12 "mọi chip cập nhật" ↔ BR15 "kết quả cũ không đổi" (`US4:104` ↔ `US4:80`).
4. **GA-05 (US4 P-run, mã tạm trong file part; không phải GA-05 của §9)** — AC48 (hết hạn mức: thẻ không có nút "Xác thực số điện thoại") ↔ US7 AC7 (chưa xác thực hết hạn mức có thẻ + nút xác thực) (`US4:146` ↔ `US7:83`); xem Đ-22 / Q-05.

## 9. Giả định minh bạch đề xuất

Mỗi case dùng giả định ghi câu điều kiện ở cột Note. **GA không thay quyết định của BA** — chỉ để Phase 3 viết được; BA chốt khác thì đổi Expected nhóm tương ứng.

- **GA-01 (Q-01 / OQ1):** bản đầu **nhận biết được yêu cầu đặt lịch bằng lời** như AC1–AC9 đã viết; kiểm bằng **bộ câu mẫu cố định** (có đủ việc + giờ + lặp / thiếu giờ / không nói lặp / giờ đã qua), **không** đánh giá khả năng nhận hiểu ngôn ngữ tự do (ĐO & GHI nếu câu lạ). **Điều kiện áp:** OQ1 chưa trả lời. Nếu BE chốt chưa làm → AC1–AC9 chuyển **NA (không phải Fail)**; thẻ quyền (AC6–AC8) chỉ còn kiểm qua đường G4 nếu Q-10 cho; AC41 trở thành đường tạo duy nhất.
- **GA-02 (Q-02 / OQ3):** lịch chạy **chế độ Tức thì** (đề xuất); hạn mức **tính chung khung chat** (US7 BR4); mỗi lần chạy **thành công** (đúng giờ / Chạy ngay / Chạy bù) = **1 câu**, chạy lỗi = 0; "Chạy lại" thành công = 1. Câu đặt lịch ở G1: tính 1 câu khi Goni trả lời thành công (BR9) **trừ nhánh AC9 — theo chữ AC9 "không tính"**; AC2 / AC4: **ĐO & GHI** có tính không (không Pass / Fail theo con số); lần chạy đầu khi chưa có khung → khung mới bắt đầu (suy từ US7 BR1) ĐO & GHI. Bất biến: không bao giờ tính 2 câu cho 1 lần chạy (Critical data-integrity). **Điều kiện áp:** OQ3 + Q-02; Hường chốt khác → đổi Expected AC9 / AC30 / AC43 / AC49.
- **GA-03 (Q-03 / OQ4):** **BR17 trong phạm vi bản đầu theo nguyên văn**: "5 lần liên tiếp" = 5 lần chạy theo lịch (không tính Chạy ngay / Chạy bù) kể từ lần người dùng mở cuộc trò chuyện của lịch lần cuối; "mở kết quả" = vào cuộc trò chuyện của lịch (bất kỳ đường nào); push nguyên văn BR17; Chạy tiếp reset bộ đếm (ĐO & GHI). **Điều kiện áp:** OQ4 chưa chốt. Hường bỏ BR17 → case BR17 **NA (không phải Fail)**; định nghĩa khác → đổi Expected.
- **GA-04 (Q-04 / OQ5):** số lịch tối đa **5 cho mọi tài khoản** (T1 và T2 cùng 5); BE enforce (kiểm bằng tạo lịch thứ 6 từ máy thứ hai / API nếu có); lịch lỡ giờ (Q-08) ĐO & GHI có tính slot. **Điều kiện áp:** OQ5. Hường chốt chưa xác thực ít hơn → đổi AC9 / AC34 / AC42 cho nhóm T1 (số đọc từ môi trường, không cứng).
- **GA-05 (Q-05 / OQ6):** lịch **dùng chung hạn mức chat** (BR9 + US7); không có hạn mức riêng; E10 (US3) không thêm thanh. Ghi nhận rủi ro: tài khoản T1 (3 câu) bị lịch chiếm hết hạn mức chat — không Fail. **Điều kiện áp:** OQ6. Hường chốt hạn mức riêng → viết lại case hạn mức (AC30 / AC31 / AC43 / AC48 / AC49 + E10 US3).
- **GA-06 (Q-06):** **mọi giờ của lịch (nhập, hiển thị trên chip / G4 / bảng / thông báo, "lần tới", so sánh "đã qua" và "5 phút") theo UTC+7** (BR6 nguyên văn); bánh xe giờ / lịch ngày của máy chỉ là bộ chọn UI. Bất biến assert: **giờ chạy thực không đổi khi đổi múi giờ / giờ máy**; "lần tới" không đổi khi đổi giờ máy (BR18). Ca máy UTC+7 (T12 đối chứng) assert đầy đủ; máy múi giờ khác: giá trị hiển thị lệch → **ĐO & GHI + finding**, không tự đổi Expected. **Điều kiện áp:** Q-06. BA chốt hiển thị theo giờ máy → đổi Expected AC16–AC18, AC37, AC48, chip.
- **GA-07 (Q-07):** push kết quả gửi khi **cả công tắc lịch bật AND công tắc toàn cục "Kết quả của lịch đã đặt" (US3 BR13) bật AND quyền OS** (quy tắc AND — bảo thủ); mặc định công tắc lịch **bật**; mục "Thông báo" ở menu "…": chỉ assert có mặt, hành vi ĐO & GHI; push AC48 / BR17: assert gửi khi quyền OS có, công tắc áp dụng ĐO & GHI. **Điều kiện áp:** Q-07. BA chốt OR / chỉ một công tắc → đổi Expected AC44 và case US3 BR13 liên quan.
- **GA-08 (Q-08):** **không assert trạng thái / tab / lần tới của lịch sau khi bị lỡ giờ** (hết hạn mức, tạm dừng qua giờ, lỗi) — **ĐO & GHI** (trạng thái, tab, "lần tới", còn chiếm slot 5 không). Assert bất biến: lịch **không tự chạy bù** (BR10); thẻ G11 có đủ 2 nút; "Bỏ qua lần này" → dòng "Đã bỏ qua lần chạy T2 08:00" (AC49); "Chạy bù ngay" còn hạn mức → chạy như AC43 + tính 1 câu. **Điều kiện áp:** Q-08.
- **GA-09 (Q-09; điều chỉnh GA-04 US3):** xoá cuộc trò chuyện / xoá toàn bộ → **xoá mọi lịch gắn, ở mọi trạng thái** (BR16 + US3 BR7 / BR8 nguyên văn, phương án 1); cảnh báo AC32 US3 hiện khi có ≥ 1 lịch **Đang hoạt động hoặc Đã tạm dừng**; lịch Đã hoàn thành ĐO & GHI; lịch đang chạy lúc xoá: bất biến không crash, không tạo lại cuộc trò chuyện, không tính hạn mức sau khi cuộc đã xoá (ĐO & GHI nếu tính); push đã gửi → đích theo GA-12. **Điều kiện áp:** OQ2 US3 chưa chốt. BA chọn phương án 2 → đổi AC32 / AC33 / AC40 / AC43 (US3) và BR16 (US4).
- **GA-10 (Q-10):** lịch tạo từ G4 → **BE tạo cuộc trò chuyện mang tên lịch**, lịch gắn đúng 1 cuộc, kết quả chạy vào đó (BR3 nguyên văn); thời điểm cuộc xuất hiện ở menu US3 và thẻ quyền thông báo ở đường này **ĐO & GHI** (không assert); sau "lưu" hiển thị: assert "bảng đóng + trang G4 cập nhật" (AC20 tương tự), thông báo nổi ĐO & GHI. **Điều kiện áp:** Q-10.
- **GA-11 (Q-11):** "Lịch đã đặt của cuộc trò chuyện này" (US3 AC40): assert **trang chỉ chứa lịch gắn cuộc đó**; "cuộc có lịch" = có ≥ 1 lịch ở bất kỳ tab (kể cả Đã hoàn thành) — phù hợp GA-09; cách hiện bộ lọc / Back ĐO & GHI. **Điều kiện áp:** Q-11; điều chỉnh INTAKE-US3 Q-43 / GA-13.
- **GA-12 (Q-12; bất biến bảo mật, không cần BA):** (1) push / deep link chỉ mở cuộc trò chuyện của **chính tài khoản đang đăng nhập**; tài khoản khác → **không lộ nội dung**, không cho thao tác; (2) thao tác lịch theo id của người khác (sửa / tạm dừng / chạy tiếp / chạy ngay / xoá) bị từ chối (UI + API nếu có contract), không tiêu hao hạn mức người khác; (3) sau đăng xuất / đổi tài khoản, máy **không nhận push tài khoản cũ**; (4) tên lịch / nội dung / tóm tắt hiển thị an toàn; (5) tóm tắt kết quả trên màn khoá — ghi nhận (privacy), finding mức Cao nếu không có cách ẩn. Vi phạm (1)–(4) = bug **Critical bảo mật**. Cuộc / lịch đã xoá khi bấm push: assert không crash, không lộ; chữ thông báo `Chờ Q-12` / ĐO & GHI.
- **GA-13 (Q-15 / OQ2):** BE **chạy nền được** khi người dùng không mở app (AC43 coi là có); dung sai giờ chạy **ĐO & GHI**, không Fail theo ngưỡng; assert AC44 ≤ 1 phút sau khi có kết quả (nguyên văn); **bất biến: mỗi giờ hẹn = đúng 1 lần chạy, 1 kết quả, 1 câu hạn mức** (trùng = Critical data-integrity); tải nhiều lịch cùng giờ chỉ ĐO & GHI khi Dev cho tải. **Điều kiện áp:** OQ2 chưa trả lời.
- **GA-14 (Q-21):** lần chạy đầu = lần khớp đầu tiên ≥ Ngày bắt đầu + Giờ và ≥ hiện tại + 5 phút (BR7); Hằng tuần mặc định thứ của Ngày bắt đầu; kiểm biên theo BR5 / AC25 nguyên văn (tháng thiếu ngày → ngày cuối tháng); các ca mơ hồ (Ngày bắt đầu không thuộc thứ chọn; ngày 31 sau tháng 30 ngày; 29/02) **ĐO & GHI** ghi cả hai cách đọc, chỉ Pass / Fail ca không mơ hồ. **Điều kiện áp:** Q-21.
- **GA-15 (Q-28):** đa thiết bị theo **GA-01 của US3** (BE là nguồn sự thật, máy khác thấy khi mở lại màn); bất biến: không crash, **không vượt 5 lịch hoạt động**, không chạy trùng, không mất lịch khi sửa chéo (sau làm mới hai máy nhất quán); push tới máy nào ĐO & GHI. Nếu INTAKE-US3 Q-46 (phiên đơn) → nhóm `Blocked`.
- **GA-16 (Q-30, Q-27, Q-19):** chữ UI lấy **nguyên văn trong dấu "…" của AC / bảng §5**; bố cục / màu (xanh / xám / cam) / biểu tượng / khoảng **không** assert theo wireframe (không đọc được), ĐO & GHI theo build; AC2 thẻ lựa chọn và mẫu gợi ý chỉ kiểm chữ + số lượng, hành vi bên trong `Chờ Q-27` / `Chờ Q-19`; bảng "Lịch mới" chưa thiết kế → kiểm theo AC41 "cùng dạng G3".
- **GA-17 (Q-32):** a11y — VoiceOver / TalkBack đọc được chip (kèm trạng thái), bảng sửa, công tắc (kèm trạng thái), 7 nút thứ (kèm "đã chọn"), thẻ G11 / G12 (kèm nút), hộp thoại. Vi phạm = finding mức **Usability**, **không chặn sign-off** tới khi Q-32 chốt.
- **GA-18 (Q-18; automation + perf + môi trường):** regression **manual** trên thiết bị thật; đánh dấu `Automation candidate` cho ca ổn định (kiểu lặp, biên tên / nội dung, 4 / 5 / 6 lịch, ngày tương đối). Không viết code automation tới khi có stack mobile. Hiệu năng **ĐO & GHI**, không Fail theo ngưỡng (trừ AC44 ≤ 1 phút). Mọi case "đến giờ" dùng cơ chế rút ngắn Dev cấp; chưa có → `Blocked (Chờ Q-18)`, **không** đổi Expected.

*GA-19…GA-32 phát sinh ở Phase 3 — **Hồng duyệt 17/11/2026** (`wiki/qa/test-cases/_parts-GONI-US4/BRIEF.md` mục "Bước gộp": duyệt cả 14 GA, áp có điều kiện, tính phủ; điều kiện ghi ở Note từng case). Mã tạm `GA-P<n>-nn` → mã chính thức: GA-P1-01 → GA-19 · GA-P1-02 → GA-20 · GA-P2-01 → GA-21 · GA-P3-01 → GA-22 · GA-P4-01 → GA-23 · GA-P4-02 → GA-24 · GA-P5-01 → GA-25 · GA-P5-02 → GA-26 · GA-P6-01 → GA-27 · GA-P6-02 → GA-28 · GA-P7-01 → GA-29 · GA-P7-02 → GA-30 · GA-P8-01 → GA-31 · GA-P8-02 → GA-32. ID case = ID hiện hành (đã đổi theo ID-MAP 18/11).*

- **GA-19 (Q-13(c); từ GA-P1-01; Hồng duyệt 17/11/2026):** Android ≤ 12 **mặc định bật thông báo**; "máy chưa cấp quyền" = người dùng đã tắt thông báo của app trong Cài đặt máy; khi đó thẻ AC6 hiện. Thẻ không hiện khi thông báo đang bật (AC8). **Điều kiện áp:** Q-13(c) chưa trả lời. BA chốt Android ≤ 12 luôn coi là đã cấp (không có thẻ) → đổi hoặc NA [GNDL_027], [GNDL_032] ([GNDL_037]) cho nhóm này.
- **GA-20 (Q-02; từ GA-P1-02; Hồng duyệt 17/11/2026):** "Tính 1 câu hạn mức" đo bằng **chênh lệch thanh hạn mức US7 trước / sau** (T1: 1/3 khung); không assert con số % hiển thị vì US7 không nêu bước % trong tài liệu đã đọc. **Điều kiện áp:** Q-02; Dev cho xem số câu thực ở BE → đối chiếu trực tiếp thay cho thanh (xem thêm Q-59 / GA-32). Dùng ở [GNDL_014], [GNDL_016].
- **GA-21 (Q-20; từ GA-P2-01; Hồng duyệt 17/11/2026):** hộp thoại "Bỏ thay đổi?" (AC21, OQ8 chưa wireframe): "Tiếp tục sửa" = đóng hộp thoại, ở lại bảng với giá trị đang sửa; "Bỏ" = đóng bảng, không lưu, lịch giữ giá trị đã lưu (suy từ chữ nút). **Điều kiện áp:** Q-20 chưa trả lời; BA / Design chốt khác → đổi Expected [GNDL_090], [GNDL_091]. Case ghi `[giả định GA-P2-01]` trong Expected (mã tạm = GA-21).
- **GA-22 (Q-42; từ GA-P3-01; Hồng duyệt 17/11/2026):** kiểm biên "5 phút" bằng **nấc giờ** (bước 5 phút) so với giờ VN hiện tại: nấc cách 3 phút 01 giây – 4 phút 00 giây (GIO-4) = "dưới 5 phút" → lỗi; nấc cách 6 phút 01 giây – 7 phút (GIO-6) = "từ 5 phút trở lên" → hợp lệ. Cách đúng 5 phút 00 giây **không assert** (nhóm B, Q-42). **Điều kiện áp:** Q-42 chưa trả lời. BA / FE chốt ngưỡng khác (vd làm tròn phút) → đổi Expected [GNDL_142], [GNDL_143].
- **GA-23 (Q-14(c); từ GA-P4-01; Hồng duyệt 17/11/2026):** **nhấp đúp "Chạy ngay" trên một máy = 1 lần chạy** (không phải 2): chỉ 1 kết quả, tính đúng 1 câu; suy từ bất biến GA-02 "không 2 câu cho 1 lần chạy" + ý định 1 thao tác. **Điều kiện áp:** Q-14(c) chưa trả lời. BA / Dev chốt nhấp đúp = 2 lần chạy hợp lệ → đổi Expected [GNDL_161] thành 2 câu / 2 kết quả. AC30 vẫn được phủ bởi [GNDL_157], [GNDL_158], [GNDL_160] ([GNDL_161] chỉ tính phủ có điều kiện).
- **GA-24 (Q-14; từ GA-P4-02; Hồng duyệt 17/11/2026):** mục "Mở cuộc trò chuyện" **chỉ mở cuộc đã gắn với lịch** (BR3): **không tính hạn mức, không đổi lịch**; chỉ "Chạy ngay" mới tính hạn mức (theo ghi chú menu G8). Suy từ AC29 (tên mục) + AC30 + BR3 (spec không có AC riêng cho mục này). **Điều kiện áp:** Q-14. BA chốt khác → đổi Expected [GNDL_154], [GNDL_155]. Không tính phủ riêng cho AC29 phần mục này (AC29 phủ bởi [GNDL_150]–[GNDL_152]).
- **GA-25 (Q-47; từ GA-P5-01; Hồng duyệt 17/11/2026):** tab "Đã tạm dừng" trống hiện đúng câu **"Chưa có lịch nào đã tạm dừng"** (AC39 viết tắt "…đã tạm dừng", theo mẫu "Chưa có lịch nào đang hoạt động" / "Chưa có lịch nào đã hoàn thành"). **Điều kiện áp:** Q-47 chưa trả lời. BA đổi câu → đổi Expected [GNDL_204].
- **GA-26 (Q-48; từ GA-P5-02; Hồng duyệt 17/11/2026):** "Tạm dừng từ [ngày]" = ngày bấm "Tạm dừng" (hoặc ngày tự tạm dừng nếu BR17); "Đã chạy [ngày giờ]" = thời điểm lần chạy của lịch; "sắp mới trước" = sắp giảm dần theo chính mốc đó; định dạng ngày / giờ **không assert** (chỉ assert thứ tự + có đủ phần "Tạm dừng từ" / "Đã chạy"). **Điều kiện áp:** Q-48 chưa trả lời. Dùng ở [GNDL_197], [GNDL_199], [GNDL_200], [GNDL_201], [GNDL_486].
- **GA-27 (Q-13, BR12; từ GA-P6-01; Hồng duyệt 17/11/2026):** **không gửi bù push khi quyền được bật sau**: lần chạy trước khi cấp quyền không có push; sau khi cấp quyền push chỉ gửi cho các lần chạy sau (suy từ BR12 "Máy chưa cấp quyền thì không gửi được; kết quả vẫn nằm trong cuộc trò chuyện", `US4:77`). **Điều kiện áp:** BA / BE chốt khác (vd gửi bù) → đổi Expected bước 5 của [GNDL_250].
- **GA-28 (Q-52; từ GA-P6-02; Hồng duyệt 17/11/2026):** **"Chạm để xem." không tính vào giới hạn 100 ký tự** của tóm tắt — BR12 viết "tóm tắt tối đa 100 ký tự + 'Chạm để xem.'" (`US4:77`) nên 100 ký tự là riêng phần tóm tắt. **Điều kiện áp:** Q-52 chưa trả lời. BA chốt 100 gồm cả "Chạm để xem." → đổi Expected [GNDL_243]–[GNDL_245].
- **GA-29 (Q-57; từ GA-P7-01; Hồng duyệt 17/11/2026):** "thử lại tối đa 3 lần" = tối đa **3 lần thử lại sau lần chạy đầu lỗi** (tổng tối đa 4 lần gọi), toàn bộ trong 15 phút kể từ giờ hẹn; kiểm bằng log BE do Dev cấp (Q-18 #3), UI chỉ thấy kết quả cuối (kết quả hoặc thẻ lỗi). **Điều kiện áp:** Q-57 chưa trả lời. BA / BE chốt tổng 3 lần gọi → đổi Expected [GNDL_285] (biên) và [GNDL_286]; rà lại cách đếm lần thử lại ở [GNDL_284] (dùng GA-29).
- **GA-30 (Q-55; từ GA-P7-02; Hồng duyệt 17/11/2026):** nhãn thời gian trong thẻ G11 ("T2 08:00") dùng **cùng quy tắc chip** (BR14: thứ / ngày tương đối + giờ), bằng nhãn thời gian trên chip lịch của cùng lần chạy. **Điều kiện áp:** Q-55 chưa trả lời. BA chốt định dạng khác → đổi Expected [GNDL_267], [GNDL_268], [GNDL_295] (phần "Lịch … chưa chạy được").
- **GA-31 (Q-61; từ GA-P8-01; Hồng duyệt 17/11/2026):** **bất biến bảo mật mở rộng GA-12 (2):** người mở link chia sẻ (không đăng nhập) **không** sửa / tạm dừng / chạy ngay / xoá được lịch của chủ cuộc, không tiêu hao hạn mức của chủ; thao tác được = Critical bảo mật. **Điều kiện áp:** spec chưa nói; nếu hàng F không hiển thị chip lịch trong link → case NA, không Fail. Dùng ở [GNDL_453].
- **GA-32 (Q-59; từ GA-P8-02; Hồng duyệt 17/11/2026):** **cách đo bất biến:** "Δ = số kết quả thành công × 1 câu" đo bằng thanh % hạn mức với hạn mức nhỏ của Dev, bổ sung số câu Dev đọc khi thanh làm tròn; chạy lỗi = 0 câu; một giờ hẹn không quá 1 kết quả. Đây là dạng đo được của GA-02 / GA-13 (không đổi nghĩa). **Điều kiện áp:** Q-59; Dev không cho đọc số câu → bất biến chỉ kiểm ở mức "số kết quả" + thanh %, ghi "chưa kiểm tầng BE". Dùng ở [GNDL_302]–[GNDL_310] và các case có Δ.

## 10. Rủi ro

| # | Rủi ro | Mức | Ứng phó |
|---|---|---|---|
| RK-01 | **Đếm hạn mức sai / chạy trùng** (retry, chạy bù, nhấp đúp "Chạy ngay", 2 worker) → tốn chi phí tài khoản ChatGPT dùng chung, sai % hạn mức, không hoàn lại | Cao | GA-02, GA-13; so % trước-sau; log tính hạn mức (Q-18) |
| RK-02 | **Deep link / push / API lịch rò dữ liệu giữa tài khoản**, push sau đăng xuất, tóm tắt hiện trên màn khoá | Cao | GA-12; 2 tài khoản; contract API (Q-18) |
| RK-03 | **Lịch chạy ngoài ý muốn**: nhận nhầm câu thường thành đặt lịch (không bước xác nhận), tài khoản đã đăng xuất / xoá vẫn chạy, lịch lỡ kẹt chiếm slot | Cao | GA-01, Q-01, Q-08, Q-29 |
| RK-04 | **Spec DRAFT**: 8 OQ chưa trả lời, Figma chưa có, mã lỗi BE trống, BR17 / số 5 "đề xuất / tạm" → BR / AC / chữ có thể đổi | Cao | GA-01..GA-05 ghi điều kiện; ghi ngày đọc 17/11; rà lại khi file đổi |
| RK-05 | **Thời gian / múi giờ**: UTC+7 vs múi giờ máy, nửa đêm, biên tháng, năm nhuận, "lần tới" do BE tính → flaky + khó seed | Cao | GA-06, GA-14; T6, T12; đồng hồ rút ngắn (Q-18) |
| RK-06 | **Môi trường test chưa có** (chu kỳ rút ngắn vượt BR7, hạn mức nhỏ, fault-injection, kích push) → phần lớn AC43–AC50 chỉ thiết kế được | Cao | Q-18; `Blocked (Chờ Q-18)`; viết đủ case |
| RK-07 | **Quyền thông báo OS 3 trạng thái × Android 13+ / ≤ 12 / iOS**: hành vi OS khó tái lập, thẻ "Bật" treo khi OS không hỏi lại | Trung bình–Cao | Q-13; T8; ĐO & GHI theo OS |
| RK-08 | **Cascade xoá với US3** chưa chốt (OQ2 US3, vòng BR7 ↔ BR16) → case US3 / US4 mâu thuẫn | Trung bình–Cao | GA-09; §4.4; Q-09 |
| RK-09 | **Phụ thuộc US1 / hàng F / US3 chưa đủ tài liệu** (thẻ lựa chọn, tên cuộc trò chuyện, màn "Tuỳ chỉnh…") | Trung bình | GA-16; Q-27; case tích hợp `Chờ` |
| RK-10 | **Hạn mức lịch chiếm hạn mức chat** (OQ6): tài khoản chưa xác thực 3 câu dễ hết, trải nghiệm xấu | Trung bình | GA-05; Q-05 |
| RK-11 | **Đa thiết bị / race**: đủ 5 lịch từ 2 máy, sửa chéo, push 2 máy | Trung bình | GA-15; Q-28 |
| RK-12 | **Chip / màu / trạng thái chỉ dựa màu** (xanh / xám / gạch ngang), dark mode, a11y | Thấp–TB | GA-16, GA-17; Q-30 |
| RK-13 | **BR6 / BR11 / BR17 không có AC** → Pass / Fail dựa vào diễn giải BR | Trung bình | Trace theo BR; GA-03, GA-06; Q-16 |

## 11. Viết được ngay (không chờ BA)

- **Chữ nguyên văn trong AC:** AC1 (câu xác nhận), AC4, AC6, AC7, AC9, AC14, AC18, AC19, AC20, AC21, AC22, AC25, AC27, AC29, AC32, AC34, AC35, AC36, AC38, AC39, AC48, AC49, AC50, BR17 push, push BR12.
- **Bảng sửa G3 (AC13–AC22):** điền sẵn, nút tích mờ, lỗi tên / nội dung rỗng, biên 59 / 60 / 61 và 999 / 1.000 / 1.001, ngày bắt đầu không chọn ngày đã qua (theo máy UTC+7), bước 5 phút 24 giờ, dưới 5 phút, lưu / lỗi lưu, "Bỏ thay đổi?" (chữ).
- **Kiểu lặp G7 (AC23–AC28):** 6 kiểu, Hằng tuần 7 nút ≥ 1 thứ, Hằng tháng 29 / 30 / 31 + ghi chú, Tuỳ chỉnh N 1–30 (biên theo BR5), "Không lặp lại" → nhãn "Ngày", tóm tắt.
- **Menu "…" (AC29–AC36):** 5 mục + ghi chú, Chạy ngay (còn / hết hạn mức), Tạm dừng / Chạy tiếp (chưa đủ / đủ 5), Xoá lịch + hộp thoại.
- **Trang G4 / G10 (AC37–AC42):** 3 tab, sắp xếp, tab trống, bấm dòng, mẫu / "+ Lịch mới", đủ 5; mẫu `Chờ Q-19`.
- **Giới hạn 5 lịch (AC9, AC34, AC42)** trên T3 / T4.
- **Đến giờ (AC43–AC47) và ngoại lệ (AC48–AC50)** — viết đủ, thực thi cần Q-18; chữ AC nguyên văn.
- **Bảo mật / dữ liệu:** toàn bộ GA-12, GA-13 (không chạy trùng), GA-09 (cascade).
- **Regression** R1–R8; **a11y** theo §3.1; **exploratory** charter theo §3.1.
- **Viết bước, Expected `Chờ`:** Q-07 (công tắc / loại push), Q-13 (quyền OS), Q-14 (màn hết hạn mức từ G4), Q-16 (BR11), Q-10 (lịch tạo từ G4), Q-27 (thẻ lựa chọn US1), Q-31 (câu thông báo lỗi ngoài AC). **ĐO & GHI:** múi giờ máy khác (GA-06), lịch lỡ (GA-08), biên mơ hồ kiểu lặp (GA-14), dung sai giờ chạy (GA-13), hiệu năng, bố cục / màu.
- **Viết đủ, thực thi cần Dev (Q-18):** chu kỳ rút ngắn, hạn mức nhỏ, fault-injection, kích push, seed, xem dữ liệu BE, contract API.

### 11.1 Gợi ý chia part cho writer

50 AC + 18 BR + vế không AC, × 2 nền tảng, + thời gian / hạn mức / push / bảo mật / đa thiết bị → ước **≈ 380–440 case** (tiền lệ cùng cỡ: US3 365 case; 231–309 case ở các feature nhỏ hơn). **Nên chia 8 part** (mỗi part ≤ ~55 case, một writer / part, gộp sau):

| Part | Nội dung | Phủ | Ước |
|---|---|---|---|
| P1 | Đặt lịch bằng lời G1 / G2 + thẻ quyền thông báo + giới hạn 5 lịch khi đặt | AC1–AC9; BR1(a), BR2 (tên), BR7 vế 1, BR8, BR9 vế G1, BR13 | 50–60 |
| P2 | Chip lịch + bảng Sửa lịch G3 + công tắc thông báo trong bảng | AC10–AC22; BR2, BR12 (công tắc), BR13 (AC19), BR14, BR15 | 55–65 |
| P3 | Kiểu lặp G7 + múi giờ + lần tới (biên ngày / tháng / giờ) | AC23–AC28 (+ AC16, AC17, AC18 phần thời gian); BR5, BR6, BR7, BR18 | 50–60 |
| P4 | Menu "…": Chạy ngay / Tạm dừng / Chạy tiếp / Xoá lịch | AC29–AC36; BR4, BR8, BR9, BR16 | 45–55 |
| P5 | Trang Lịch đã đặt G4 / G10 + mẫu gợi ý + "+ Lịch mới" + lịch tạo từ G4 + lọc theo cuộc trò chuyện | AC37–AC42; BR1(b), BR3, BR4, BR8, BR18 | 40–50 |
| P6 | Đến giờ: chạy lịch, kết quả vào chat, push, deep link, đang mở cuộc trò chuyện, lịch không lặp hoàn thành | AC43–AC47; BR3, BR9, BR12, BR13, BR4 | 50–60 |
| P7 | Ngoại lệ: hết hạn mức G11, chạy bù / bỏ qua, lịch tạm dừng G13, lỗi hệ thống / thử lại, tự tạm dừng | AC48–AC50; BR10, BR11, BR17 | 45–55 |
| P8 | Xuyên nhóm: bảo mật (GA-12), hạn mức đếm đúng + không chạy trùng (GA-02, GA-13), cascade xoá với US3 (GA-09), đa thiết bị (GA-15), E2E, regression R1–R8, a11y, exploratory | — | 45–55 |

Cấm writer nạp rule mobile / case cũ có payload (tránh 403); case ghi khối thiết bị inline. Mã case: `GNDL_001…` (khoảng theo part, tạm; đánh lại khi gộp). Q mới phát sinh ở Phase 3 dùng mã tạm `Q-P<n>-nn` rồi đổi theo bảng gộp (như US3).

*Thực tế Phase 3 (17/11/2026): 8 part P1 60 · P2 68 · P3 64 · P4 54 · P5 50 · P6 55 · P7 57 · P8 72 = 480 dòng part + 3 case P8 thêm trước gộp (GNDL_544–546 ID part) = **483 case sau gộp** (`ID-MAP.md`: nhóm A 342 / B 141, không bỏ trùng); sau review 18/11 thêm 3 case Edge [GNDL_484] AC3, [GNDL_485] AC29, [GNDL_486] AC38 → **486 case** (nhóm A 345 / B 141), cao hơn ước 380–440; phát sinh Q-33…Q-61 và GA-19…GA-32.*

## 12. Kết quả intake (output block)

```yaml
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực
featureId: "GONI-US4"
caseCode: "GNDL"
lane: high-risk
flags: [data-integrity, security-test, regression-scope, cross-service-e2e, flaky-risk]
hardGatesTriggered: [data-integrity, security-test, cross-service-e2e]   # diễn giải mở rộng — xem §3; đọc chặt rubric = 0 gate, lane vẫn high-risk (5 flag >= 4); cross-service-e2e là gate MỚI so với US3 — Hồng quyết giữ hay hạ về flag
testDepth: "Happy/Edge/Error đủ BR1..BR18 + AC1..AC50 + vế không có AC (§2.3) x 2 nền tảng + thời gian (đồng hồ rút ngắn, múi giờ máy, nửa đêm, biên tháng) + hạn mức (đếm đúng, không trùng) + push/deep link x 3 trạng thái quyền OS + security black-box + data-integrity (không chạy trùng, giới hạn 5, cascade US3) + đa thiết bị + exploratory + a11y + automation regression (manual, đánh dấu candidate — GA-18)"
recommendedTestTypes: [acceptance, system, e2e, security-test, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-test-case-writing, qa-defect, qa-exit-criteria]
optionalSkills: [qa-api-test]   # chỉ khi Dev cấp contract API lịch (Q-18)
excludedSkills: [qa-testcase-mobile, qa-e2e-playwright]   # theo danh sách cấm của phiên / app native
traceAxes: "BR1..BR18 (trục chính; BR6, BR11, BR17 không có AC) · AC1..AC50 -> BR (§2.2) · §5 bảng màn G1..G13 cho chữ / nút"
sources:
  acSource: "tailieu/[GONI] US4 - Đặt lịch cho Goni.md"
  related: ["EPIC-SĐT final 19/10: US7 (BR1..BR6, BR9, BR10, AC7..AC9, AC19, AC20, màn 16), US8 Daft (BR1..BR3, ngoài phạm vi) — export (2)", "tailieu/[GONI] US3 - Lịch sử trò chuyện và Cài đặt Goni.md + wiki/qa/intake/INTAKE-GONI-US3.md"]
  unverifiable: ["Wireframe artifact claude.ai 3rCNMUEwiCTNz6eDRNz1D6", "Figma G1–G13 (chưa có)", "bảng 'Lịch mới'", "màn 'Tuỳ chỉnh…' và hộp thoại 'Bỏ thay đổi?' (OQ8)", "nội dung 4 mẫu gợi ý (OQ7)", "Goni US1 (thẻ lựa chọn BR13, tên cuộc trò chuyện)", "mã lỗi BE (cột trống)"]
platforms: ["Android (>=2 máy, 3 nút + cử chỉ; 13+ và <=12)", "iOS (>=2 máy, TestFlight, có máy màn nhỏ)", "2 thiết bị cùng tài khoản", "máy múi giờ khác UTC+7"]
testAccountsMatrix: "T0 trống, T1 chưa xác thực, T2 đã xác thực, T3 4 lịch, T4 5 lịch + 1 tạm dừng, T5 đủ 3 tab, T6 biên thời gian, T7 hạn mức 79/80/99/100% + hết đúng giờ, T8 quyền thông báo 3 trạng thái x OS, T9 tài khoản thứ hai, T10 cuộc trò chuyện có lịch+link+ảnh, T11 bộ đếm BR17, T12 múi giờ khác, T13 trạng thái deep link — case chạy lịch / xoá dùng dữ liệu 1 lần"
devDependencies: ["rút ngắn chu kỳ lặp + khung hạn mức + cờ vượt BR7", "hạn mức nhỏ, tài khoản T0–T13, seed lịch + bộ đếm BR17, reset", "kích chạy lịch + kích push thử + log hàng đợi/retry", "fault-injection lỗi BE + ép hết hạn mức đúng giờ", "xem dữ liệu BE (lịch, cuộc gắn, hạn mức đã tính)", "contract API lịch + mã lỗi BE + idempotency", "cấu hình số lịch tối đa / số lần thử lại (US8 chưa có)", "build đủ US1/US3/US4/hàng F", "xác nhận OQ1/OQ2"]
pmBaDependencies: ["chốt OQ1..OQ8", "đếm hạn mức của lịch + AC9 vs BR9 (Q-02)", "múi giờ hiển thị (Q-06)", "công tắc thông báo hai cấp + loại push (Q-07)", "lịch lỡ + trạng thái (Q-08)", "cascade xoá US3<->US4 (Q-09)", "lịch tạo từ G4 + cuộc trò chuyện rỗng (Q-10)", "lọc theo cuộc trò chuyện (Q-11)", "deep link/push security (Q-12)", "Admin cấu hình (Q-17)", "Figma + Lịch mới (Q-30)"]
discrepancies: 28   # Đ-01..Đ-19 nội bộ US4, Đ-20..Đ-23 với US7/US8, Đ-24..Đ-28 với US3
contradictionsForBA: [Đ-24, Đ-01, Đ-11, "AC48 vs US7 AC7 (Đ-22 / Q-05)"]   # theo dòng cuối BRIEF "Bước gộp"
questions:
  total: 61   # Q-01..Q-32 intake; Q-33..Q-61 phát sinh ở Phase 3 (P1..P8)
  blockingGroupLarge: [Q-01, Q-02, Q-03, Q-04, Q-05, Q-06, Q-07]   # đều mở khoá bằng GA-01..GA-07; không Chờ hàng loạt
  blockingExecution: [Q-15, Q-16, Q-17, Q-18, Q-27, Q-30, Q-59]   # Q-59 chặn thực thi một phần (không chặn thiết kế)
  partial: [Q-08, Q-09, Q-10, Q-11, Q-12, Q-13, Q-14, Q-19, Q-21, Q-28, Q-29, Q-37, Q-38, Q-40, Q-41, Q-43, Q-44, Q-49, Q-51, Q-52, Q-53, Q-56, Q-57]
  nonBlocking: [Q-20, Q-22, Q-23, Q-24, Q-25, Q-26, Q-31, Q-32, Q-33, Q-34, Q-35, Q-36, Q-39, Q-42, Q-45, Q-46, Q-47, Q-48, Q-50, Q-54, Q-55, Q-58, Q-60, Q-61]
  chờTrongCase: [Q-07, Q-10, Q-13, Q-14, Q-16, Q-19, Q-27, Q-31, Q-38, Q-52, Q-53, Q-56]
  blockingWholeFeature: []   # không Q nào chặn toàn bộ feature
assumptions: [GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-07, GA-08, GA-09, GA-10, GA-11, GA-12, GA-13, GA-14, GA-15, GA-16, GA-17, GA-18, GA-19, GA-20, GA-21, GA-22, GA-23, GA-24, GA-25, GA-26, GA-27, GA-28, GA-29, GA-30, GA-31, GA-32]   # GA-19..GA-32 phát sinh ở Phase 3, Hồng duyệt 17/11/2026
crossCheckUS3:
  answeredFully: []
  answeredPartly: [US3-Q-04/OQ2, US3-GA-04 (điều kiện cần xem lại), US3-Q-25(a)(b)/GA-13, US3-Q-15(b)(d)]
  answered: [US3-Q-11(a)]   # AC43 US4: cuộc lên đầu danh sách
  stillOpen: [US3-Q-43, US3-Q-12, US3-Q-17(d)(e), US3-Q-21(d)]
  newContradictions: [Đ-24, Đ-25, Đ-26, Đ-27, Đ-28]
splitParts: "8 part (P1..P8): 480 dòng part (P1 60, P2 68, P3 64, P4 54, P5 50, P6 55, P7 57, P8 72) + 3 case P8 thêm trước gộp = 483 sau gộp; + 3 Edge sau review 18/11 ([GNDL_484] AC3, [GNDL_485] AC29, [GNDL_486] AC38) = 486 case hiện hành (A 345 / B 141) — ước ban đầu 380–440"
reason: "US4 có bộ chạy lịch BE theo giờ UTC+7 tiêu tốn hạn mức chi phí thật (đếm sai / chạy trùng không hoàn lại), push + deep link mở cuộc trò chuyện (rủi ro tài khoản khác / màn khoá), cascade xoá với US3 và giới hạn 5 lịch → data-integrity + security-test + cross-service-e2e (3 hard gate theo diễn giải; cross-service-e2e là gate mới vì nghiệm thu chính là E2E scheduler→LLM→hạn mức→chat→FCM→deep link); thêm regression-scope (US1/US3/US7, push hiện có) và flaky-risk (giờ thật, múi giờ, async, retry, quyền OS) → 5 flag, lane high-risk dù hard gate đọc chặt hay rộng."
nextAction:
  - "Parent áp quyết định thường trực của Hồng (nếu còn hiệu lực) → qa-test-planner (Phase 2) với intake này; plan nêu rõ ma trận T0–T13, dữ liệu dùng 1 lần, GA-01..GA-32, bất biến GA-02 / GA-12 / GA-13, yêu cầu Dev §6, chia 8 part. Nếu không còn → DỪNG, hỏi Hồng xác nhận scope + diễn giải 3 hard gate (nhất là cross-service-e2e)."
  - "Gửi BA/PM bảng Đ-xx + Q-xx, ưu tiên Q-01 (OQ1), Q-02 (đếm hạn mức + AC9 vs BR9), Q-06 (múi giờ), Q-07 (công tắc thông báo hai cấp), Q-08 (lịch lỡ), Q-09 (cascade OQ2 US3), Q-10 (lịch tạo từ G4), Q-12 (deep link), Q-17 / Q-18 (Admin + môi trường), Q-30 (Figma); gửi riêng 4 mâu thuẫn spec (contradictionsForBA)."
  - "Báo chủ run US3: §4.4 liệt kê Q / GA / case US3 bị US4 ảnh hưởng (GA-04 điều kiện cần xem lại; Q-04 trả lời một phần; GNLS_029 có thể bỏ Chờ Q-25 phần nội dung trang). KHÔNG sửa file US3 trong run này."
```

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-11-17 | QA (qa-intake-classifier) | Tạo intake từ US4 Goni (DRAFT 16/11/2026: 18 BR, 50 AC, 8 OQ) + US7 / US8 EPIC-SĐT (final 19/10) + US3 Goni (DRAFT 16/11) và INTAKE-GONI-US3. Không đọc được wireframe artifact / Figma; US1, "Tuỳ chỉnh…", "Bỏ thay đổi?", 4 mẫu gợi ý không có tài liệu. Lane high-risk (5 flag; 3 hard gate theo diễn giải: data-integrity, security-test, cross-service-e2e), 28 Đ, 32 Q (7 chặn nhóm lớn, 6 chặn thực thi, 11 một phần, 8 không chặn), 18 GA. Rà chéo US3: Q-04 / GA-04 / Q-25 / Q-15 / Q-11(a) (§4.4). Đề xuất chia 8 part. |
| 2026-11-17 | QA (qa-intake-classifier) | Bổ sung **Q-33…Q-61** (29 Q phát sinh ở Phase 3 từ 8 part, mã tạm Q-P<n>-nn đổi theo BRIEF "Bước gộp": 12 một phần, 16 không chặn, Q-59 chặn thực thi một phần; ID case theo part = ID trước gộp) và **GA-19…GA-32** (14 GA, **Hồng duyệt 17/11/2026**, áp có điều kiện), thêm mục "Mâu thuẫn spec gửi BA" (Đ-24, Đ-01, Đ-11, AC48 ↔ US7 AC7). Đồng bộ khối yaml §12 (61 Q, GA-01…GA-32, 480 case). Không sửa phần khác; không sửa plan / test case / file US3. |
| 2026-11-18 | QA (qa-intake-classifier) | Sửa **SF-2** của `REVIEW-GONI-US4.md`: đổi "480 case" → **486 case** (483 sau gộp 8 part, gồm 3 case P8 thêm trước gộp, + 3 case Edge bổ sung sau review: [GNDL_484] AC3, [GNDL_485] AC29, [GNDL_486] AC38; A 345 / B 141) ở frontmatter, đầu §8 Q-33…, ghi chú §11.1, yaml §12; đổi tham chiếu case trong Q-33…Q-61 và GA-19…GA-32 từ ID trước gộp sang **ID hiện hành theo `ID-MAP.md`** (111 ID, 100 đổi số); bỏ chú thích "ID trước gộp". Không sửa nội dung khác; không sửa test case / plan / ID-MAP / review. |
| 2026-11-18 | QA (qa-intake-classifier) | Sửa finding loop 1 của `REVIEW-GONI-US4.md` (94/100, pass): **L1-1** đồng bộ case với bảng Q / GA của file case — Q-41 thêm [GNDL_310], Q-48 và GA-26 thêm [GNDL_486], GA-29 thêm [GNDL_284]; Q-37 ghi [GNDL_035] là case chặn (cùng Q-13(a)) theo **L1-3**. **L1-5** frontmatter `sourceDoc`: spec US4 178 → **177 dòng** (`wc -l`, có newline cuối) |
