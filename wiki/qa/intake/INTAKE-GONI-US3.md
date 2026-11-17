---
featureId: GONI-US3
caseCode: GNLS
title: "[GONI] US3 – Lịch sử trò chuyện và Cài đặt Goni (app mobile Gopany, React Native, Android + iOS)"
sourceDoc: "tailieu/[GONI] US3 - Lịch sử trò chuyện và Cài đặt Goni.md (DRAFT – chờ review, 16/11/2026; 163 dòng; 14 BR, 44 AC, 6 Open Question chưa có kết quả; màn E1–E10; cột Mã lỗi BE trống; Phụ trách chưa gán)"
specDependencies: "EPIC-SĐT bản final 19/10: US7 Hạn mức ChatGoni (BR1, BR2, BR5, BR6, BR9, AC8, AC19) · US8 Admin cấu hình hạn mức (Daft; BR1–BR3, §8 open question) — thư mục export (2); bản export không '(2)' có US7 giống hệt ở BR5"
uiReference: "KHÔNG đọc được: wireframe artifact claude.ai 3rCNMUEwiCTNz6eDRNz1D6 (hàng E); Figma E1–E10 chưa có (spec §8 Dependencies). Chỉ có mô tả chữ ở §5 bảng màn"
outline: "chưa có đường dẫn"
createdBy: QA
createdAt: 2026-11-17
updatedBy: QA
updatedAt: 2026-11-17
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực → tiếp Phase 2–3 shift-left
lane: high-risk
---

# INTAKE — GONI-US3 Lịch sử trò chuyện và Cài đặt Goni (Android + iOS)

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case.
> **Quy ước trích dẫn:** `US3:<dòng>` = file US3 trong `tailieu/` (BR n ở dòng 63+n; AC1–AC10 dòng 86–95, AC11–AC18 dòng 97–104, AC19–AC24 dòng 106–111, AC25–AC30 dòng 113–118, AC31–AC35 dòng 120–124, AC36 dòng 126, AC37–AC41 dòng 128–132, AC42–AC44 dòng 134–136; Open Question dòng 150–155). `US7:` / `US8:` = story EPIC-SĐT cùng tên trong thư mục export (2). `OQn` = Open Question số n của US3.
> **Quy ước project đã áp dụng (như `INTAKE-EPIC-SDT-US12.md`):** (1) Không FEAT spine, không `.project-config.yml` → config inline; featureId = `GONI-US3`, mã case 4 chữ = `GNLS`; không claim, không tick FEAT §4.4. BR1–BR14 + AC1–AC44 là AC-source → không `blocked-no-ac`. (2) File trong `tailieu/` là bản hiện hành; story khác được dẫn mà không có trong `tailieu/` (US1, US4, hàng F) = **chưa có tài liệu** → gap / Q, không bịa. (3) Trục truy vết: BR1…BR14 kèm bảng AC1…AC44 → BR. (4) Q chặn một nhóm case → Expected ghi `Chờ Q-nn`; Q chặn rộng → giả định minh bạch GA-nn kèm điều kiện (§9), không tự chốt thay BA. (5) Gate high-risk: nếu quyết định thường trực của Hồng còn hiệu lực thì parent tiếp Phase 2–3 shift-left, case chờ Q ghi `Chờ Q-nn`, Q chặn rộng → GA, không `Chờ` hàng loạt. (6) Không nạp `qa-testcase-mobile`; không viết chuỗi payload XSS / injection nguyên dạng (chỉ mô tả bằng lời).

## 1. Nguồn và AC-source (B1)

### 1.1 AC-source

- **AC-source = US3**: §6 BR1–BR14 (`US3:64-77`), §7 AC1–AC44 dạng tình huống → kết quả mong đợi (`US3:86-136`), bổ trợ §3 Scope (`US3:22-35`), §4 User flow (`US3:39-43`), §5 bảng màn E1–E10 (`US3:49-58`). Chữ hiển thị nằm nguyên văn trong dấu "…" của AC → đủ suy ra kỳ vọng. **Không `blocked-no-ac`.**
- **Tình trạng spec:** DRAFT – chờ review (`US3:3`); Phụ trách chưa gán (`US3:5`); **6 Open Question chưa có kết quả** (`US3:150-155`); cột "Mã lỗi BE" trống toàn bộ; Figma E1–E10 chưa có (`US3:143`); wireframe chỉ có ở artifact claude.ai không đọc được từ phiên này → **không kiểm được bố cục / màu / khoảng cách**, chỉ kiểm chữ + hành vi theo mô tả. BR / AC có thể đổi khi BA chốt OQ → ghi ngày đọc 17/11/2026 trong plan.
- **Tài liệu không có trong `tailieu/`:** Goni US1 (hỏi đáp; BR15 tiêu đề tự đặt `US3:68`, `US3:141`; màn B0 / B1; header chat), Goni US4 (Lịch đã đặt; quan hệ lịch ↔ cuộc trò chuyện `US3:141`), "hàng F" (luồng chia sẻ + danh sách "Link đã chia sẻ" `US3:35`, `US3:111`, `US3:141`), Figma / wireframe E1–E10. → GA-13, Q-25, Q-26.
- **Phần không có AC riêng (case ghi Trace theo BR):** **BR1** (tự lưu từ câu đầu, đồng bộ đa thiết bị, chưa gửi câu nào thì không lưu), **BR13** (2 công tắc thông báo, quyền hệ thống), vế "không ảnh hưởng hạn mức / xác thực SĐT" của BR8, vế "ảnh Goni bị xoá, ảnh đã lưu về máy không ảnh hưởng" của BR7. 12/14 BR có ≥ 1 AC.

### 1.2 Spec liên quan đã đọc (chỉ phần dẫn)

| Spec | Có trong `tailieu/`? | Dùng để |
|---|---|---|
| US7 Hạn mức ChatGoni | Có (final 19/10) | **BR5 "App chỉ hiện % đã dùng và giờ làm mới, không hiện số câu"** (`US7:62`) ← BR11 / BR12 US3 dẫn; **BR1 khung 5 giờ** bắt đầu từ câu hỏi đầu tiên khi chưa có khung nào, hết khung thì về 0 (`US7:58`) ← vế "chưa có khung nào đang chạy" BR11; BR2 đếm câu = tin gửi + trả lời thành công (`US7:59`); BR3 / BR4 mặc định 3 / 30 câu mỗi 5 giờ (`US7:60-61`); **BR6 "đã xác thực SĐT"**, SĐT cũ chưa xác thực = chưa xác thực (`US7:63`, AC19 `US7:97`) ← dòng "Số điện thoại" AC42; BR9 xác thực giữa khung tính lại % ngay (`US7:66`); màn 16 "thanh 100% **đỏ**" (`US7:48`) ← so với AC44 "**đen** ở 100%"; AC8 đã xác thực hết hạn mức: không có nút xác thực (`US7:84`) |
| US8 Admin hạn mức | Có (Daft) | Chỉ cấu hình **3 giá trị cho chat** (câu chưa xác thực · câu đã xác thực · độ dài khung) (`US8:41`); **ngoài phạm vi: cấu hình theo từng chế độ** (`US8:17`); **không có cấu hình số lượt ảnh / giọng nói** — trong khi US3 §8 ghi "cần bổ sung cấu hình số lượt ảnh và giọng nói" (`US3:142`); BR3 "hiệu lực từ khung tiếp theo **hoặc ngay**" chưa chốt (`US8:43`, `US8:59`) |
| US1 Goni, US4 Goni, hàng F, Figma E1–E10 | **Không** | Xem §1.1 |

## 2. Trục truy vết

### 2.1 Business Rule (trục chính) — 14

| BR | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| BR1 | Tự lưu | Tự lưu theo tài khoản từ câu đầu, **đồng bộ giữa thiết bị**; chưa gửi câu nào thì không lưu | `US3:64` |
| BR2 | Thứ tự | Theo thời điểm có tin mới nhất, mới ở trên; mở xem không gửi thì không đổi | `US3:65` |
| BR3 | Nhóm ngày | Hôm nay · Hôm qua · 7 ngày trước · 30 ngày trước · theo tháng · khác năm ghi năm; **theo giờ của máy**; nhóm rỗng không hiện | `US3:66` |
| BR4 | Ghim | Tối đa 5; mục "Đã ghim" trên cùng, theo thời điểm ghim; ghim rồi không hiện lại ở nhóm ngày | `US3:67` |
| BR5 | Tiêu đề | Mặc định do BE đặt; đổi tên 1–60 ký tự sau trim; đã đổi tên thì BE không đặt lại; menu 1 dòng "…" | `US3:68` |
| BR6 | Tìm kiếm | Trong tiêu đề + nội dung cả hai phía; không phân biệt hoa thường, có dấu / không dấu; từ 2 ký tự, chờ 300ms; khớp tiêu đề trước nội dung, mỗi nhóm mới trước | `US3:69` |
| BR7 | Xoá một | Vĩnh viễn, không thùng rác; kéo theo link chia sẻ ngừng hoạt động, **lịch đã đặt bị xoá (OQ2)**, ảnh Goni tạo bị xoá, ảnh đã lưu máy không ảnh hưởng | `US3:70` |
| BR8 | Xoá toàn bộ | Xoá mọi cuộc trò chuyện + link + lịch; xác nhận bằng hộp thoại; không ảnh hưởng hạn mức đã dùng và xác thực SĐT | `US3:71` |
| BR9 | Phân trang | 30 dòng mỗi lần, cuộn gần cuối tải tiếp | `US3:72` |
| BR10 | Menu | Mở: nút menu / vuốt cạnh trái; đóng: chạm vùng tối, vuốt trái, Back (Android); mở menu thì bàn phím hạ | `US3:73` |
| BR11 | Thanh hạn mức E1 | % chat đã dùng + giờ làm mới (US7 BR5); bấm mở E10; chưa có khung → "Hạn mức 5 giờ · đã dùng 0%", không hiện giờ làm mới | `US3:74` |
| BR12 | Hạn mức của bạn E10 | Chat %; Tạo ảnh + Giọng nói "còn X / Y lượt"; **dùng chung một khung 5 giờ (OQ4)**; đã xác thực thì không có nút xác thực | `US3:75` |
| BR13 | Thông báo | 2 công tắc độc lập "Kết quả của lịch đã đặt", "Hạn mức mở lại"; chưa cấp quyền thì tắt, bật thì xin quyền; từ chối thì chỉ cách vào Cài đặt máy | `US3:76` |
| BR14 | Số liệu E7 | Số tin đếm cả hai phía "ở bản đang hiển thị"; số ảnh / tệp đếm cả người dùng gửi và Goni tạo | `US3:77` |

### 2.2 Acceptance Criteria → BR

| AC | Kịch bản | BR | Ghi chú |
|---|---|---|---|
| AC1 | Mở menu bằng nút / vuốt cạnh trái (320px, nền tối, bàn phím hạ) | BR10 | Q-21 |
| AC2 | Đóng menu (vùng tối / vuốt trái / Back) → về đúng màn trước | BR10 | Q-21 |
| AC3 | Mở menu trong một cuộc trò chuyện → dòng nền xám, nằm trong vùng nhìn | BR2 | Dòng ở ngoài trang đầu 30 dòng → Q-09 |
| AC4 | Nhiều ngày → nhóm đúng BR3, thứ tự BR2 | BR2, BR3 | Q-10, Q-11 |
| AC5 | Tiêu đề dài → 1 dòng "…" | BR5 | |
| AC6 | Bấm dòng → menu đóng, mở ở tin cuối | — | |
| AC7 | "Cuộc trò chuyện mới" → menu đóng, màn trống **B1**, bàn phím mở | BR1 | B1 không có trong tài liệu → Q-05 |
| AC8 | "Lịch đã đặt" → trang US4 | — | Menu có đóng không (AC6, AC7 nói, AC8 không) → Q-21; US4 không có tài liệu → Q-25 |
| AC9 | Cuộn gần cuối khi > 30 dòng → tải thêm 30, vòng xoay | BR9 | Q-09 |
| AC10 | Mất mạng khi mở menu → danh sách tải lần gần nhất + dòng cảnh báo | BR1 | Q-22 |
| AC11 | 1 ký tự → chưa tìm | BR6 | |
| AC12 | ≥ 2 ký tự + 300ms → "N kết quả cho …", từ khoá in đậm | BR6 | Q-02, Q-20 |
| AC13 | Khớp nội dung, không khớp tiêu đề → ngày + trích đoạn | BR6 | **OQ1 / Q-02** |
| AC14 | Gõ không dấu tìm ra có dấu | BR6 | Q-20 (đ / Đ, NFC / NFD) |
| AC15 | Bấm kết quả → mở, cuộn tới tin khớp | BR6 | OQ1; nhiều chỗ khớp / tin xa → Q-20 |
| AC16 | Bấm X → về danh sách đầy đủ | BR6 | |
| AC17 | Không có kết quả (E8) | BR6 | |
| AC18 | Tìm khi mất mạng | BR6 | Q-22, Q-24 |
| AC19 | Nhấn giữ → rung + bảng E3 (ngày + tiêu đề ≤ 2 dòng, 4 mục) | — | "ngày" định dạng gì → Q-10 |
| AC20 | Dòng đã ghim → "Bỏ ghim" | BR4 | |
| AC21 | "Ghim" → lên "Đã ghim", biểu tượng, toast | BR4 | |
| AC22 | Ghim khi đã 5 → từ chối + câu cảnh báo | BR4 | OQ6 / Q-08; BE có enforce không → GA-08 |
| AC23 | "Bỏ ghim" → về đúng nhóm ngày | BR4, BR3 | Q-11 |
| AC24 | "Chia sẻ" → luồng chia sẻ (hàng F) | — | Hàng F không có tài liệu → Q-25 |
| AC25 | "Đổi tên" → hộp thoại, điền sẵn + chọn hết, bàn phím mở | BR5 | |
| AC26 | Rỗng / chỉ khoảng trắng / không đổi → "Lưu" mờ | BR5 | Q-19 |
| AC27 | Gõ > 60 → không nhận thêm | BR5 | Q-19 |
| AC28 | "Lưu" → cập nhật menu + header, thứ tự không đổi | BR5, BR2 | |
| AC29 | "Huỷ" / chạm ngoài → đóng, không đổi | BR5 | |
| AC30 | Lưu lỗi → hộp thoại mở, giữ chữ, câu lỗi | BR5 | Q-24 |
| AC31 | "Xoá" → hộp thoại E5 + câu cảnh báo | BR7 | |
| AC32 | Có lịch đã đặt → câu cảnh báo thêm | BR7 | **OQ2 / Q-04** |
| AC33 | "Xoá" → xoá theo BR7, dòng biến mất, toast | BR7 | Cascade → Q-17 |
| AC34 | Xoá đúng cuộc đang mở → màn trống **B1** | BR7 | B1 vs B0 → Q-05 |
| AC35 | Xoá lỗi → dòng còn + câu lỗi | BR7 | Nguyên tử → Q-17 |
| AC36 | Tài khoản trống → E6 (ô tìm, "Cuộc trò chuyện mới", "Lịch đã đặt", thanh hạn mức vẫn có) | BR11 | |
| AC37 | "…" trên header → E7: tiêu đề + số liệu + **7 mục** | BR14 | AC40 làm còn 6 mục; OQ5 → Q-12, Q-23 |
| AC38 | "Tìm trong cuộc trò chuyện": thanh tìm, tô nền, "1/5", mũi tên | — | **OQ5 / Q-06** |
| AC39 | "Ảnh và tệp trong cuộc trò chuyện": lưới + danh sách | — | **OQ5 / Q-06**; màn riêng chưa vẽ |
| AC40 | "Lịch đã đặt của cuộc trò chuyện này": lọc; không có lịch thì ẩn | BR7 | Q-04, Q-25 |
| AC41 | Đổi tên / Ghim / Chia sẻ / Xoá từ E7 "như AC21–AC35" | BR4, BR5, BR7 | Q-12 |
| AC42 | Bánh răng → Cài đặt Goni 3 nhóm; dòng "Số điện thoại" | (BR13 gián tiếp) | Q-15, Q-16 |
| AC43 | "Xoá toàn bộ lịch sử trò chuyện" → hộp thoại → xoá → màn trống **B0** | BR8 | B0 vs B1 → Q-05; không có AC cho lỗi / loading / huỷ → Q-18 |
| AC44 | Thanh hạn mức / "Hạn mức của bạn" → E10; cam từ 80%, đen ở 100%; X đóng | BR11, BR12 | **OQ4 / Q-03**, Q-13, Q-14 |

**Độ phủ BR ← AC:** BR1 (AC7, AC10 gián tiếp) · BR2 (AC3, AC4, AC28) · BR3 (AC4, AC23) · BR4 (AC20–AC23) · BR5 (AC5, AC25–AC30) · BR6 (AC11–AC18) · BR7 (AC31–AC35, AC40) · BR8 (AC43) · BR9 (AC9) · BR10 (AC1, AC2) · BR11 (AC36, AC44) · BR12 (AC44) · **BR13 (không có AC)** · BR14 (AC37).

### 2.3 Quy tắc có trong BR / §3 / §5 nhưng không có AC riêng

- **BR1 đồng bộ đa thiết bị**: không AC → kiểm bằng 2 thiết bị cùng tài khoản (ghim, đổi tên, xoá, xoá toàn bộ, thứ tự) — cơ chế / độ trễ chưa nói (Q-01, GA-01). Vế "chưa gửi câu nào thì không lưu": mở "Cuộc trò chuyện mới" rồi thoát không gửi → menu không có dòng mới.
- **BR13 thông báo**: không AC → mặc định công tắc, xin quyền (Android 13+ khác ≤ 12, iOS), từ chối quyền, thông báo thật "Kết quả của lịch đã đặt" / "Hạn mức mở lại" (Q-15).
- **BR8 vế phụ**: sau xoá toàn bộ, thanh hạn mức vẫn giữ % đã dùng; dòng "Số điện thoại" vẫn "đã xác thực".
- **BR7 vế phụ**: ảnh Goni tạo bị xoá; ảnh người dùng đã lưu về máy còn; **ảnh / tệp người dùng gửi lên không được nhắc** (Q-17).
- **§3 "Trạng thái trống, tìm không ra"**: E6 (AC36), E8 (AC17).
- **Dòng "Link đã chia sẻ" trong E9** (`US3:57`): có trong §3 (`US3:29`) nhưng không AC, danh sách thuộc hàng F → chỉ kiểm "mở đúng đích" (GA-13).

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `data-integrity` | **Có — HARD GATE (diễn giải mở rộng, ghi rõ bên dưới)** | Không phải tiền / tồn / số dư / migration. Nhưng BR7 + BR8 là **xoá vĩnh viễn, không thùng rác, không khôi phục** (`US3:34`, `US3:70-71`) và **kéo theo 4 loại dữ liệu ở nhiều chỗ** (cuộc trò chuyện + tin, link chia sẻ hàng F, lịch đã đặt US4, ảnh Goni): lỗi một phần (xoá link mà còn lịch, xoá lịch mà dòng còn, xoá nhầm cuộc khác) **không rollback được**. Thêm: đồng bộ đa thiết bị (BR1), thứ tự / phân trang (BR2, BR9), "không ảnh hưởng hạn mức" (BR8). Theo nghĩa chặt `RISK_LANES:172` thì flag bật nhưng gate cần Hồng xác nhận diễn giải (xem cuối bảng) |
| `security-test` | **Có — HARD GATE (diễn giải; ranh giới sở hữu + link công khai)** | (1) **Ranh giới tài khoản**: BR1 "lưu theo tài khoản" — mỗi người chỉ thấy / tìm / đổi tên / ghim / xoá cuộc trò chuyện của mình (liệt kê, tìm kiếm toàn văn, thao tác theo id; cache danh sách ở máy khi đăng xuất / đổi tài khoản, AC10). (2) **Link chia sẻ ngừng hoạt động sau xoá** (`US3:70`, AC31): link đã phát ra ngoài (người chưa đăng nhập có thể mở) phải thu hồi thật — nếu không, nội dung người dùng tưởng đã xoá vẫn lộ ≈ rò rỉ. (3) Hiển thị tiêu đề / trích đoạn / từ khoá in đậm do người dùng và Goni sinh ra (kiểm xử lý an toàn khi hiển thị, mô tả bằng lời). Đây không phải "đổi permission / auth flow" theo nghĩa chặt (`RISK_LANES:180`) nhưng là rule phân quyền dữ liệu theo chủ sở hữu |
| `regression-scope` | **Có** | Menu trái trở thành **điều hướng duy nhất** của Goni (không có thanh dưới `US3:13`) → mọi đường vào Lịch đã đặt (US4), Cài đặt, hạn mức, mở cuộc trò chuyện (US1), header chat đều đi qua; đụng thanh hạn mức US7 (BR11, BR12), tiêu đề tự đặt US1 BR15, chia sẻ hàng F |
| `cross-service-e2e` | **Có — flag, không châm hard gate** | Xoá một / toàn bộ kéo cascade sang **link chia sẻ (hàng F), lịch (US4), kho ảnh Goni**; hạn mức 3 loại từ BE hạn mức (US7 / US8); thông báo đẩy (push) cho lịch / hạn mức mở lại; tìm kiếm toàn văn. Không có contract API nào trong tài liệu → không châm gate (như tiền lệ US12); verify bằng E2E trên thiết bị thật |
| `flaky-risk` | **Có** | Debounce 300ms; đồng bộ đa thiết bị không đặc tả độ trễ; **nhóm ngày theo giờ máy + qua nửa đêm** (BR3); khung 5 giờ làm mới theo giờ thật (BR11, BR12); phân trang cuộn; push; mất mạng giữa thao tác ghim / đổi tên / xoá |
| `multi-tenant-isolation` | Không (ghi chú) | Spec nói **theo tài khoản**, không theo tenant / workspace (BR1). Cô lập tài khoản gộp ở `security-test`. Nếu Goni hoá ra theo workspace → bật + Q-28 |
| `no-ac-source` | Không | §1.1 |

Số flag (ngoài `no-ac-source`): **5** (`data-integrity`, `security-test`, `regression-scope`, `cross-service-e2e`, `flaky-risk`) → **≥ 4 → lane high-risk**, **không phụ thuộc hard gate**. Hard gate theo diễn giải: **2** (`data-integrity`, `security-test`). **Ghi chú trung thực:** nếu đọc chặt rubric (data-integrity chỉ tiền / tồn / số dư / migration; security-test chỉ khi đổi permission / auth) thì hard gate = 0 — **lane vẫn high-risk vì ≥ 4 flag**; chỉ khác ở chỗ ghi nhận gate. Đề xuất giữ 2 gate theo diễn giải vì hai lý do trên (xoá vĩnh viễn nhiều tầng + link công khai) là rủi ro thật; Hồng quyết.

**Gate high-risk:** parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực → tiếp Phase 2–3 shift-left; nếu không → DỪNG hỏi scope trước khi qa-test-planner.

**Test depth:** Happy / Edge / Error đủ BR1–BR14 + AC1–AC44 + vế không có AC (§2.3) **× 2 nền tảng (Android, iOS)** + **security black-box** (ranh giới tài khoản, link thu hồi, cache) + **data-integrity xoá** (cascade, nguyên tử, không ảnh hưởng hạn mức) + **đa thiết bị** (≥ 2 máy cùng tài khoản) + exploratory + a11y + automation regression (mobile native chưa có stack → manual, đánh dấu candidate — GA-14).

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC1–AC44 trên Android + iOS |
| `system` | Stateful: menu (đóng / mở / tìm / trống / offline), ghim (≤ 5), đổi tên, xoá, E7 | Bảng quyết định trạng thái dòng (ghim / thường × đang mở / không × có lịch / không × có link / không); state-transition ghim → bỏ ghim → nhóm ngày; biên: 29 / 30 / 31 / 61 cuộc (phân trang), ghim 4 / 5 / 6, tên 0 / 1 / 60 / 61 ký tự, từ khoá 1 / 2 ký tự, debounce 300ms, nhóm ngày biên (hôm nay / hôm qua / 7 / 8 / 30 / 31 ngày, đầu tháng, khác năm) |
| `e2e` | App ↔ BE ↔ link chia sẻ / lịch / kho ảnh / hạn mức / push | Xoá một: link mở trình duyệt ẩn danh không còn nội dung; lịch biến mất khỏi trang Lịch đã đặt; ảnh Goni biến mất khỏi "Ảnh và tệp"; xoá toàn bộ: 3 loại cùng sạch + thanh hạn mức giữ %; xác thực SĐT giữa khung → E10 / thanh E1 cập nhật; push "Hạn mức mở lại" |
| `security-test` (black-box) | Hard gate (diễn giải) | (1) 2 tài khoản A / B: B không thấy / tìm ra / thao tác được cuộc trò chuyện của A; (2) tìm kiếm không rò từ khoá của A sang B; (3) đăng xuất A, đăng nhập B cùng máy: danh sách cache không còn dữ liệu A (kể cả khi offline); (4) link chia sẻ sau khi xoá: không mở được nội dung (kênh ẩn danh); (5) thao tác theo id cuộc trò chuyện của người khác nếu Dev cấp contract (`qa-api-test`); (6) tiêu đề / trích đoạn chứa ký tự đặc biệt hay thẻ markup (mô tả bằng lời) hiển thị như chữ thường, không thực thi, không vỡ bố cục |
| `regression` | `regression-scope` + high-risk | §7 R1–R8 |
| `exploratory` | high-risk + `flaky-risk` | Vuốt cạnh trái xung đột Back (Android cử chỉ / iOS); mất mạng giữa ghim / đổi tên / xoá; xoá cuộc trò chuyện ở máy B khi máy A đang mở / đang gõ / Goni đang trả lời; đổi giờ máy qua nửa đêm khi menu đang mở; xoay màn hình + menu; đổi cỡ chữ lớn nhất; dark mode với thanh "đen ở 100%"; gõ tìm nhanh rồi xoá; nhấn giữ + kéo; xoá toàn bộ khi có nhiều dữ liệu (thời gian, thoát app giữa chừng) |
| `a11y` | UI mới, high-risk có UI | VoiceOver / TalkBack: mở menu nhận focus + đóng bằng cử chỉ trợ năng; nhấn giữ thay bằng hành động thay thế được không; dòng ghim đọc "đã ghim"; thanh hạn mức đọc "đã dùng X%" (không chỉ dựa màu cam / đen); hộp thoại xoá đọc tên + cảnh báo; nút "Xoá" đỏ không chỉ dựa màu; công tắc thông báo đọc trạng thái; cỡ chữ lớn |
| `perf-smoke` | read-heavy + debounce async | **ĐO & GHI** (GA-15): thời gian mở menu với 30 / 100+ cuộc, tải trang tiếp, thời gian ra kết quả tìm, xoá toàn bộ |

### 3.2 Skill downstream nên load

`qa-test-design` (decision table trạng thái dòng, state-transition ghim, boundary 29 / 30 / 31, 59 / 60 / 61, ngày biên) · `qa-test-types` · `qa-test-data` (ma trận tài khoản / dữ liệu §5, tiếng Việt có dấu, seed nhiều tháng) · `qa-test-case-writing` (template, Trace theo BR) · `qa-defect` · `qa-exit-criteria`. `qa-api-test` **chỉ khi** Dev cấp contract API (IDOR, thao tác theo id; Q-27). **Không** `qa-e2e-playwright` (app native). **Không đề xuất `qa-testcase-mobile`** (nằm trong danh sách cấm của phiên) — writer ghi khối thiết bị `model – OS – App v__` inline.

## 4. Điểm vênh (Đ-xx)

### 4.1 Nội bộ US3

| # | Điểm vênh | Chỗ A | Chỗ B | Câu |
|---|---|---|---|---|
| Đ-01 | **Màn trống B1 vs B0**: sau xoá cuộc trò chuyện đang mở → "màn trống **B1**"; sau xoá toàn bộ → "màn trống **B0**"; "Cuộc trò chuyện mới" → "màn trống **B1**, bàn phím mở". B0 / B1 là màn của US1, **không có trong tài liệu**, và §5 không mô tả. B0 có phải màn chào lần đầu (chưa từng có cuộc trò chuyện) còn B1 là màn chat mới? Sau xoá có mở bàn phím như AC7 không? | `US3:92`, `:123`, `:135` | — | Q-05 → GA-05 |
| Đ-02 | **AC41 "như AC21–AC35" trộn nhiều nhóm**: dải AC21–AC35 **có chứa** AC24 (Chia sẻ) nhưng gồm Ghim (AC21–23) + Chia sẻ (AC24) + Đổi tên (AC25–30) + Xoá (AC31–35); **không gồm AC19–AC20** (nhãn "Bỏ ghim"). Khác biệt E7 so với E3 không được nêu: thứ tự mục (E7: Đổi tên, Ghim, Xoá cách xa Chia sẻ; E3: Đổi tên, Ghim, Chia sẻ, Xoá); toast sau khi bảng đã đóng; "Ghim" khi đã 5 hiển thị thông báo ở đâu; xoá cuộc trò chuyện đang mở **luôn** rơi vào AC34 (vì E7 chỉ mở trong cuộc đang mở) | `US3:132` | `US3:106-111`, `:55` | Q-12 |
| Đ-03 | **AC37 "7 mục" vs AC40 "ẩn mục Lịch đã đặt khi không có lịch"** → còn 6 mục; thêm OQ5 có thể loại 2 mục (AC38, AC39) → còn 4–5. Số mục cố định không đúng với mọi trạng thái | `US3:128`, `:131` | `US3:154` | Q-12, Q-06 |
| Đ-04 | **BR12 khẳng định "dùng chung một khung 5 giờ" rồi dẫn "xem OQ4"** (chưa chốt); E10 thì ghi "Tất cả làm mới lúc HH:MM, sau mỗi 5 giờ" (đã hàm ý chung). US7 BR1 định nghĩa khung chỉ bắt đầu từ **câu hỏi chat đầu tiên** — tạo ảnh / giọng nói trước khi chat thì khung bắt đầu thế nào? "5 giờ" viết cứng trong E10, BR11 và US8 cho chỉnh độ dài khung | `US3:75`, `:58`, `:153` | `US7:58`, `US8:41` | Q-03, Q-14 |
| Đ-05 | **Màu thanh hạn mức**: AC44 "cam từ 80%, **đen** ở 100%" | `US3:136` | US7 màn 16 "thanh 100% **đỏ**" (chưa xác thực) (`US7:48`); AC44 không nói áp cho thanh nào (Chat % / Tạo ảnh / Giọng nói lượt; thanh E1), "từ 80%" là ≥ hay >, lượt làm tròn thế nào (vd 4 / 5 lượt = 80%) | Q-13 → GA-03 |
| Đ-06 | **"Tin nhắn ở bản đang hiển thị"** (BR14): "bản" chưa định nghĩa (phiên bản câu trả lời / chỉnh sửa tin / bản tải về?) | `US3:77` | — | Q-23 |
| Đ-07 | **Thiếu AC cho hành vi đã nêu**: nút "Xác thực số điện thoại để có thêm" (E10) mở popup 17 hay màn 18 của US7; dòng "Số điện thoại" / "Link đã chia sẻ" / hai công tắc bấm làm gì; BR13 không AC; xoá toàn bộ lỗi / loading / Huỷ; tải thêm lỗi mạng; xoá cuộc trò chuyện ở máy khác khi máy này đang mở | `US3:58`, `:57`, `:76` | — | Q-14, Q-15, Q-18, Q-22, Q-24 |
| Đ-08 | **Chữ nút xác thực khác US7**: E10 "Xác thực số điện thoại để có thêm" vs US7 link "Xác thực SĐT để nâng hạn mức" (màn 15) / nút "Xác thực số điện thoại" (màn 16) | `US3:58` | `US7:47-48`, `:104` | Q-14 |
| Đ-09 | **Chú thích FE / BE ở đầu §7 gần như không dùng**: chỉ AC26, AC27 ghi "FE ·"; các AC còn lại không phân FE / BE dù có cột "Mã lỗi BE" (trống) | `US3:81` | `US3:114-115` | Q-24 (ghi nhận) |

### 4.2 Giữa US3 và tài liệu liên quan

| # | Điểm vênh | US3 | Tài liệu kia | Câu |
|---|---|---|---|---|
| Đ-10 | **US8 không cấu hình được số lượt ảnh / giọng nói**: US3 §8 yêu cầu "bổ sung cấu hình số lượt ảnh và giọng nói" | `US3:142` | US8 chỉ 3 giá trị chat (`US8:41`); "cấu hình theo từng chế độ" ngoài phạm vi (`US8:17`) ⇒ QA không chỉnh được hạn mức ảnh / giọng nói để test "còn X / Y lượt", cam 80%, 100% | Q-03, Q-27 |
| Đ-11 | **E10 khi chưa có khung / admin đổi số giữa khung**: BR11 xử lý thanh E1 khi chưa có khung ("đã dùng 0%", ẩn giờ làm mới) nhưng **E10 không nói** (giờ làm mới "HH:MM" hiện gì, 3 thanh ra sao). US8 BR3 "hiệu lực từ khung tiếp theo **hoặc ngay**" chưa chốt → Y và % ở E10 đổi lúc nào | `US3:74-75`, `:58` | `US8:43`, `:59` | Q-14 |
| Đ-12 | **Dòng "Số điện thoại" AC42 "Chưa xác thực" hoặc số đã che**: US7 BR6 / AC19 nói tài khoản có **SĐT cũ chưa xác thực** vẫn tính chưa xác thực → hiện số đã che hay "Chưa xác thực"? Số che "09•• ••• 678" giả định 10 chữ số | `US3:134` | `US7:63`, `:97` | Q-16 |
| Đ-13 | **Giờ làm mới "HH:MM" không ngày / múi giờ**: khung 5 giờ có thể kết thúc sang ngày hôm sau; "theo giờ của máy" chỉ nói ở BR3 (nhóm ngày), không nói cho giờ làm mới | `US3:58`, `:74` | `US7:58` | Q-14 |
| Đ-14 | **Tiêu đề mặc định do BE đặt** (BR5, US1 BR15): thời điểm đặt (sau câu đầu? sau khi Goni trả lời?), tiêu đề hiện gì trong lúc chờ, độ dài tối đa (tên cũ > 60 ký tự thì ô "Tên" điền sẵn / AC27 thế nào) — US1 không có tài liệu | `US3:68`, `:141` | — | Q-19, Q-25 |

## 5. Môi trường và dữ liệu test cần có

**Thiết bị thật** (DoD EPIC-SĐT: 2 iOS + 2 Android — hỏi lại cho Goni):
- iOS: 1 máy mới nhất + 1 máy thấp nhất app hỗ trợ (hỏi Dev) + 1 máy màn nhỏ (kiểm menu 320px che gần hết màn). Build TestFlight có US3.
- Android: 1 máy mới nhất + 1 máy thấp nhất; **1 máy điều hướng 3 nút + 1 máy cử chỉ** (Back ở menu; vuốt cạnh trái). Build APK / internal track. Android 13+ và ≤ 12 cho quyền thông báo (BR13).
- **2 thiết bị cùng tài khoản** (1 Android + 1 iOS) cho BR1, ghim 5 song song, xoá chéo.
- Khối thông tin: `model – OS – App v__` (chưa biết phiên bản app → để trống).
- Trình duyệt ẩn danh (Chrome / Safari) để mở link chia sẻ đã thu hồi (cần hàng F có build).
- Proxy / throttle cho mất mạng khi ghim / đổi tên / xoá, tải thêm, tìm.
- Đổi giờ máy / múi giờ để test nhóm ngày (BR3) — hoặc Dev seed timestamp.

**Ma trận tài khoản / dữ liệu** (mỗi tài khoản = 1 dòng Data; thao tác xoá toàn bộ tiêu dữ liệu → cần seed lại):

| Mã | Trạng thái | Dùng cho | Chuẩn bị |
|---|---|---|---|
| T0 | Tài khoản **chưa có cuộc trò chuyện** | AC36 (E6), AC43 sau xoá, BR1 chưa gửi không lưu | Tài khoản mới |
| T1 | **3–6 cuộc**, rải đúng biên ngày (hôm nay, hôm qua, 2, 7, 8, 29, 30, 31 ngày trước, đầu tháng, tháng trước, **năm trước**) | AC4, BR3, BR2 | Seed timestamp (Q-27) hoặc đổi giờ máy |
| T2 | **> 30 cuộc** (đề xuất 65 và 100+) trải nhiều tháng, có ghim 4 / 5; có cuộc cũ hơn trang đầu | AC3, AC9, AC22, BR9, Q-09, perf-smoke | Seed hàng loạt |
| T3 | Dữ liệu **tiếng Việt**: "quảng cáo" / "quang cao" / "QUẢNG CÁO", từ có đ / Đ, dấu dựng sẵn và dấu tổ hợp (NFC / NFD), 2 ký tự, từ ở giữa tin / ở tiêu đề / ở cả hai, từ khoá không có trong cuộc nào ("hoá đơn"), ký tự đặc biệt / emoji / markup mô tả bằng lời trong tiêu đề | AC12–AC18, AC25–AC27 | Seed nội dung tin |
| T4 | Có **lịch đã đặt** (cuộc A có lịch chưa chạy, cuộc B có lịch đã chạy, cuộc C không), **link chia sẻ đang hoạt động**, **ảnh Goni tạo**, ảnh / tệp người dùng gửi | AC31–AC35, AC40, AC43, BR7, BR8, BR14 | Cần US4 + hàng F + tạo ảnh có build |
| T5 | **Chưa xác thực SĐT** (3 câu / khung) | AC44, E10 có nút xác thực, xác thực giữa khung | Hạn mức nhỏ (Q-27) |
| T6 | **Đã xác thực SĐT** (30 câu / khung) | E10 không nút, AC42 số che | |
| T7 | Có **SĐT cũ chưa xác thực** (form cũ) | AC42 (Đ-12) | Dev seed |
| T8 | **Tài khoản thứ hai** (B) + máy thứ hai | Ranh giới tài khoản, cache sau đăng xuất, BR1 | |
| T9 | Hạn mức đang ở **79% / 80% / 99% / 100%** (chat) và gần hết lượt ảnh / giọng nói | AC44, màu thanh | Rút ngắn khung + hạn mức nhỏ + cấu hình ảnh / giọng (Q-03) |

**Hệ quả:** case xoá toàn bộ / xoá cuộc có cascade **không lặp được** trên cùng dữ liệu → mỗi case ghi rõ dữ liệu dùng 1 lần; cần cơ chế seed lại (Q-27). Ca nửa đêm / nhóm ngày phụ thuộc giờ máy → ghi giờ đặt trong Precondition.

## 6. Black-box được vs cần Dev hỗ trợ

| Nhóm | Black-box trên thiết bị thật | Cần Dev hỗ trợ |
|---|---|---|
| Menu: mở / đóng / hiển thị / nhóm ngày / thứ tự (AC1–AC6) | T1, T2 + đổi giờ máy | Seed timestamp tuỳ ý |
| Phân trang, offline, trống (AC9, AC10, AC36) | T2, T0, tắt mạng | — |
| Tìm kiếm (AC11–AC18) | T3 | Xác nhận OQ1 (nội dung có tìm không) |
| Ghim / đổi tên (AC19–AC30) | T2 | BE enforce tối đa 5 (gọi API thứ 6) |
| Xoá và cascade (AC31–AC35, AC43) | Quan sát qua UI + link ẩn danh + trang Lịch đã đặt + "Ảnh và tệp" | **Xác nhận BE đã xoá thật** (cuộc trò chuyện, tin, link, lịch, ảnh, tệp user gửi, chỉ mục tìm); lỗi một phần (fault-injection) |
| E7 (AC37–AC41) | T2, T4 | OQ5 |
| Cài đặt + hạn mức (AC42, AC44) | T5, T6, T7 | Rút ngắn khung 5 giờ, hạn mức nhỏ, cấu hình ảnh / giọng |
| Thông báo (BR13) | Quyền hệ thống bật / tắt | Kích push "Kết quả lịch" / "Hạn mức mở lại" |
| Bảo mật tài khoản / link | 2 tài khoản, đăng xuất, ẩn danh | Contract API (IDOR theo id), log request |
| Đồng bộ đa thiết bị (BR1) | 2 máy | Cơ chế đồng bộ (realtime / poll / khi mở menu) |

**Yêu cầu Dev (gom lại):** (1) seed hàng loạt cuộc trò chuyện với timestamp tuỳ ý + tài khoản T0–T9; (2) rút ngắn khung 5 giờ, đặt hạn mức nhỏ, **thêm cấu hình lượt ảnh / giọng nói** (US8 chưa có); (3) xem trạng thái dữ liệu phía BE sau xoá (cuộc trò chuyện, link, lịch, ảnh, tệp); (4) contract API + mã lỗi BE (cột trống) cho danh sách / tìm / ghim / đổi tên / xoá / xoá tất cả; (5) hành vi đồng bộ đa thiết bị; (6) build Android + iOS có US3 + US1 + US4 + hàng F cùng lúc, phiên bản, feature flag, OS thấp nhất; (7) kích push thử; (8) cơ chế reset dữ liệu sau case xoá.

## 7. Regression cần canh

- **R1 Điều hướng Goni:** mở / đóng menu không làm mất trạng thái màn chat (đang gõ, đang stream); không còn đường vào Lịch đã đặt / Cài đặt khác ngoài menu — kiểm không thiếu.
- **R2 Hỏi đáp (US1):** gửi câu đầu tạo dòng mới, tiêu đề tự đặt, tin mới đẩy cuộc trò chuyện lên đầu nhóm, header chat hiển thị tên mới sau đổi tên.
- **R3 Lịch đã đặt (US4):** vào từ menu và từ E7; lọc theo cuộc trò chuyện; kết quả lịch chạy → cuộc trò chuyện (và thứ tự menu).
- **R4 Chia sẻ (hàng F):** link hoạt động **trước** khi xoá (đối chứng cho ca "ngừng hoạt động sau xoá").
- **R5 Hạn mức (US7 / US8):** thanh dưới ô chat, khoá Pro, thẻ hết hạn mức, xác thực giữa khung vẫn đúng; menu không làm đổi cách đếm.
- **R6 Thông báo hệ thống:** quyền push ở cấp app không bị đổi khi bật / tắt công tắc.
- **R7 Đăng nhập / đăng xuất / đổi tài khoản:** cache danh sách; xoá toàn bộ lịch sử không đăng xuất, không xoá xác thực SĐT.
- **R8 Mobile chung** (nền / foreground, xoay, cỡ chữ, dark mode, nâng cấp từ bản cũ giữ dữ liệu) — viết gọn inline, không nạp rule mobile.

## 8. Câu hỏi làm rõ (Q-xx)

Nhãn: **CHẶN NHÓM LỚN → GA** = chặn ≥ 1 nhóm AC lớn, QA tạm bằng GA (case ghi điều kiện, không `Chờ` hàng loạt); **CHẶN THỰC THI** = viết được nhưng chưa chạy được; **MỘT PHẦN** = viết phần suy ra từ US3, phần còn lại `Chờ Q-nn` hoặc ĐO & GHI; **KHÔNG CHẶN** = QA có cách xử lý tạm. Người trả lời ghi cuối tiêu đề. **Không Q nào chặn toàn bộ feature** (có đủ AC); Q-01 là rộng nhất (xuyên nhiều nhóm).

### Q-01 — Đồng bộ đa thiết bị (BR1) hoạt động thế nào: khi nào máy khác thấy thay đổi, xung đột xử lý ra sao?   [CHẶN NHÓM LỚN → GA-01 — BA + BE]
- **Trích:** BR1 "đồng bộ giữa các thiết bị" (`US3:64`); không AC.
- **Hỏi:** (a) Realtime (push / socket), tự làm mới định kỳ, hay chỉ khi mở lại menu / mở lại app? Có kéo để làm mới không? (b) Menu đang mở trên máy A, máy B ghim / đổi tên / xoá / gửi tin mới → A thấy khi nào? (c) Máy B xoá cuộc trò chuyện đang mở ở máy A → A bấm gửi / đổi tên / ghim thì thấy gì? (d) Đổi tên cùng lúc trên 2 máy: bản nào thắng? (e) Ghim thứ 6 cùng lúc từ 2 máy: BE chặn không?
- **Ảnh hưởng:** mọi case hai thiết bị (thứ tự, ghim, đổi tên, xoá, xoá toàn bộ, hạn mức) ≈ 25–35 case. **QA tạm:** GA-01.

### Q-02 — OQ1: tìm trong **nội dung** tin nhắn có vào bản đầu không, hay chỉ tìm theo tiêu đề?   [CHẶN NHÓM LỚN → GA-02 — BE]
- **Trích:** OQ1 (`US3:150`); BR6 (`US3:69`); AC12, AC13, AC15 (`US3:98-101`); §8 "tìm kiếm toàn văn không dấu" (`US3:140`).
- **Ảnh hưởng:** nhóm Tìm kiếm (AC11–AC18; nội dung AC13, một phần AC12 / AC15, E2 trích đoạn) ≈ 15–20 case. **QA tạm:** GA-02.

### Q-03 — OQ4: lượt ảnh / giọng nói dùng chung khung 5 giờ với chat hay khung riêng; số lượt mặc định; cách đếm 1 lượt?   [CHẶN NHÓM LỚN → GA-03 — Hường, BE]
- **Trích:** OQ4 (`US3:153`); BR12 (`US3:75`); E10 (`US3:58`); §8 (`US3:142`); US8 chỉ cấu hình chat (`US8:41`, `:17`). Đ-04, Đ-10.
- **Hỏi:** (a) Một khung duy nhất (E10 ghi "Tất cả làm mới lúc HH:MM") hay 3 khung, 3 giờ làm mới? (b) Khung bắt đầu từ lần dùng đầu tiên của loại nào? (c) Số lượt mặc định chưa xác thực / đã xác thực của ảnh và giọng nói; chỉnh ở đâu (US8 chưa có)? (d) 1 lượt giọng nói = 1 lần nói hay theo thời lượng; lượt lỗi có tính không (đối chiếu US7 BR2)? (e) Xác thực SĐT giữa khung có tăng Y của ảnh / giọng ngay không (US7 BR9 chỉ nói chat)?
- **Ảnh hưởng:** E10, thanh E1, AC44, BR11, BR12, push "Hạn mức mở lại" ≈ 15–20 case. **QA tạm:** GA-03.

### Q-04 — OQ2: xoá cuộc trò chuyện có lịch đã đặt thì xoá luôn lịch (đề xuất) hay giữ lịch và tạo cuộc trò chuyện mới khi lịch chạy? Quan hệ lịch ↔ cuộc trò chuyện?   [CHẶN NHÓM LỚN → GA-04 — Hường]
- **Trích:** OQ2 (`US3:151`); BR7 (`US3:70`); AC32 (`US3:121`); AC40; BR8.
- **Hỏi thêm:** lịch đã chạy xong / đã tắt có tính "có lịch" ở AC32 không; lịch đang chạy ngay lúc xoá thì sao; một lịch có thể gắn nhiều cuộc trò chuyện không; BR8 "mọi lịch" gồm cả lịch không gắn cuộc trò chuyện nào?
- **Ảnh hưởng:** AC32, AC33, AC40, AC43, BR7 / BR8 ≈ 12–16 case. US4 không có tài liệu (Q-25). **QA tạm:** GA-04.

### Q-05 — Màn trống **B0** và **B1** là gì; sau xoá có mở bàn phím không; xoá toàn bộ từ Cài đặt về đâu?   [MỘT PHẦN → GA-05 — BA (US1)]
- **Trích:** AC7 (`US3:92`), AC34 (`US3:123`), AC43 (`US3:135`). Đ-01.
- **Hỏi:** (a) B0 = màn chào lần đầu, B1 = màn chat mới — hay cùng một màn? (b) AC34 / AC43 có phải một màn không? (c) Sau xoá bàn phím mở như AC7 hay không? (d) AC43: xoá xong từ trang Cài đặt (E9) → đóng Cài đặt và menu rồi về màn trống, hay ở lại Cài đặt?
- **Ảnh hưởng:** AC7, AC34, AC43 ≈ 6–8 case. **QA tạm:** GA-05.

### Q-06 — OQ5: "Tìm trong cuộc trò chuyện" và "Ảnh và tệp trong cuộc trò chuyện" (AC38, AC39) có vào bản đầu không?   [CHẶN NHÓM → GA-06 — Hường]
- **Trích:** OQ5 (`US3:154`); AC38, AC39 (`US3:129-130`); wireframe chưa vẽ màn riêng. Đ-03.
- **Ảnh hưởng:** AC38, AC39, số mục E7 (AC37) ≈ 8–12 case. **QA tạm:** GA-06.

### Q-07 — OQ3: có giới hạn số cuộc trò chuyện lưu / tự xoá sau thời gian không?   [MỘT PHẦN → GA-07 — Hường, BE]
- **Trích:** OQ3 (`US3:152`). **Ảnh hưởng:** test tải lớn BR9, case "cuộc trò chuyện cũ nhất biến mất". Nếu có tự xoá, cần thêm: có cảnh báo không, link / lịch kéo theo không. **QA tạm:** GA-07.

### Q-08 — OQ6: số ghim tối đa 5 có phù hợp không?   [KHÔNG CHẶN → GA-08 — Hường]
- **Trích:** OQ6 (`US3:155`); BR4, AC22. Đổi số → đổi chữ thông báo AC22 và biên 4 / 5 / 6.

### Q-09 — Mục "Đã ghim" có nằm trong phân trang 30 dòng không; cuộc đang mở ở ngoài trang đầu thì AC3 làm sao?   [MỘT PHẦN → GA-08 — BE / FE]
- **Trích:** BR9 (`US3:72`), BR4 (`US3:67`), AC3, AC9.
- **Hỏi:** (a) 30 dòng tính cả mục Đã ghim hay chỉ các nhóm ngày? (b) Cuộc đã ghim cũ hơn trang đầu có luôn hiện trong "Đã ghim" ngay từ đầu không? (c) AC3: cuộc đang mở nằm ở trang 3 — menu tự tải đến đó rồi cuộn, hay chỉ hiện khi người dùng cuộn tới? (d) Tải thêm lỗi / hết danh sách hiện gì? (e) Xoá hết ghim → nhóm "Đã ghim" ẩn (như nhóm ngày)?

### Q-10 — Ranh giới nhóm ngày (BR3) và định dạng "ngày" ở E2 / E3 / E7 là gì?   [MỘT PHẦN → GA-09 — BA]
- **Trích:** BR3 (`US3:66`); E2, E3, E7 (`US3:50-51`, `:55`).
- **Hỏi:** (a) "7 ngày trước" = 2–7 ngày trước hay 7 ngày trước tính cả hôm qua? "30 ngày trước" = 8–30 hay 31? (b) Cuộc trò chuyện 25/10 khi hôm nay là 17/11 rơi vào "30 ngày trước" còn 10/10 vào "Tháng 10" → nhóm "Tháng 10" chỉ chứa phần còn lại, đúng ý không? (c) Nhóm tính theo thời điểm tin mới nhất (BR2) hay ngày tạo? (d) Qua nửa đêm khi menu đang mở, đổi múi giờ / giờ máy → nhóm cập nhật khi nào? (e) Dòng ngày ở kết quả tìm, bảng nhấn giữ, E7 dạng nào ("Hôm nay", "16/11/2026", "Th 11 16")?
- **Ảnh hưởng:** AC4, AC19, AC23, nhóm tìm ≈ 10–14 case. **QA tạm:** GA-09 — chỉ pass / fail ca không mơ hồ.

### Q-11 — Thứ tự (BR2): "tin mới nhất" gồm tin Goni trả lời / kết quả lịch chạy không; ghim / bỏ ghim / đổi tên có đổi thứ tự không?   [MỘT PHẦN → GA-09 — BA]
- **Trích:** BR2 (`US3:65`), BR4, AC23, AC28 (đã nói đổi tên không đổi thứ tự).
- **Hỏi:** (a) Lịch chạy chen tin vào cuộc trò chuyện → cuộc đó lên đầu? (b) Cuộc đã ghim nhận tin mới: vị trí trong "Đã ghim" giữ theo thời điểm ghim (BR4) — xác nhận? (c) Bỏ ghim → vị trí trong nhóm ngày theo tin mới nhất? (d) Ghim lại sau khi bỏ → lên đầu "Đã ghim"?

### Q-12 — AC41: E7 khác E3 ở những điểm nào?   [MỘT PHẦN — BA / Design]
- **Trích:** AC41 (`US3:132`), AC37, AC40, E7 (`US3:55`). Đ-02, Đ-03.
- **Hỏi:** (a) E7 có hiện "Bỏ ghim" (AC20) khi đã ghim? (b) Toast "Đã ghim" / lỗi 5 ghim hiện ở đâu sau khi bảng đóng? (c) Số mục E7 khi không có lịch / khi OQ5 loại 2 mục? (d) "…" có hiện ở màn trống chưa gửi câu nào (BR1 chưa lưu) không — mục "Chia sẻ", "Xoá" lúc đó? (e) Thứ tự mục trong E7 (đỏ ở cuối).
- **QA tạm:** case E7 viết theo wireframe mô tả; điểm chưa rõ ĐO & GHI.

### Q-13 — Màu thanh hạn mức: cam / đen áp cho thanh nào, ngưỡng, và khác "đỏ" của US7?   [MỘT PHẦN → GA-03 — Design / BA]
- **Trích:** AC44 (`US3:136`); US7 màn 16 (`US7:48`). Đ-05.
- **Hỏi:** (a) Cả 3 thanh E10 và thanh E1 hay chỉ Chat? (b) "Từ 80%" là ≥ 80 hay > 80; lượt (vd 4 / 5) tính 80%? (c) 100% = đen (AC44) hay đỏ (US7)? (d) Dark mode: "đen" nền tối thì màu gì? (e) Màu có kèm chữ / biểu tượng cho a11y không?

### Q-14 — E10 / E1 chi tiết: trạng thái chưa có khung, giờ làm mới, chữ "5 giờ" động, nút xác thực dẫn đến đâu?   [MỘT PHẦN — BA / Design]
- **Trích:** BR11, BR12, E10 (`US3:58`), `US7:47-48`, `US8:43`. Đ-04, Đ-08, Đ-11, Đ-13.
- **Hỏi:** (a) Chưa có khung: E10 hiện gì ở dòng "Tất cả làm mới lúc HH:MM" và 3 thanh? (b) "HH:MM" thiếu ngày khi qua nửa đêm; theo giờ máy hay giờ server? (c) "sau mỗi 5 giờ" có đổi theo US8 (n giờ) không? (d) Nút "Xác thực số điện thoại để có thêm" → popup 17 hay thẳng màn 18? Chữ khác US7 là chủ ý? (e) E10 đang mở, đến giờ làm mới → tự cập nhật? (f) Admin đổi số giữa khung (US8 BR3) → E10 đổi lúc nào?

### Q-15 — Cài đặt Goni (E9) + công tắc thông báo BR13: hành vi chưa có AC   [MỘT PHẦN — BA / BE / FE]
- **Trích:** BR13 (`US3:76`), AC42 (`US3:134`), E9 (`US3:57`).
- **Hỏi:** (a) Mặc định 2 công tắc bật hay tắt; lưu trên server (đồng bộ máy khác) hay cục bộ? (b) Từ chối quyền: "chỉ cách vào Cài đặt máy" = hiện hướng dẫn / nút mở Cài đặt máy / chỉ không cho bật? Chữ gì? (c) Quyền hệ thống bị tắt sau khi công tắc đã bật: hiển thị? (d) Nội dung và thời điểm push: "Kết quả của lịch đã đặt" (mỗi lần chạy?), "Hạn mức mở lại" (chỉ khi từng hết hạn mức?). (e) Dòng "Số điện thoại", "Link đã chia sẻ" bấm đi đâu.
- **QA tạm:** viết bước, Expected `Chờ Q-15`; xin quyền hệ thống ĐO & GHI theo OS.

### Q-16 — Dòng "Số điện thoại" khi có SĐT cũ chưa xác thực; định dạng che số?   [KHÔNG CHẶN — BA]
- **Trích:** AC42 (`US3:134`); `US7:63`, `:97`. Đ-12.
- **Ảnh hưởng:** T7 + vài case; ĐO & GHI.

### Q-17 — Xoá một cuộc trò chuyện: phạm vi cascade, tính nguyên tử, link sau xoá, ảnh / tệp người dùng gửi?   [MỘT PHẦN — BA + BE; data-integrity / security]
- **Trích:** BR7 (`US3:70`), AC31–AC35.
- **Hỏi:** (a) **Ảnh / tệp do người dùng gửi lên** (không phải ảnh Goni tạo) có bị xoá khỏi server? (b) Người mở link đã thu hồi thấy gì (thông báo, không cần đăng nhập)? (c) Một bước cascade lỗi giữa chừng (link đã thu hồi, lịch chưa xoá): toàn bộ rollback hay xoá từng phần? AC35 chỉ nói "dòng vẫn còn". (d) Xoá khi Goni đang trả lời: câu trả lời có tính hạn mức; dòng hiện lại? (e) Xoá cuộc trò chuyện có hoàn hạn mức đã dùng không (BR8 chỉ nói cho xoá toàn bộ)? (f) Xoá thật hay ẩn (soft delete) — ảnh hưởng chỉ mục tìm, thống kê?
- **QA tạm:** GA-10 (nguyên tử quan sát qua hành vi). Hiển thị link sau xoá `Chờ Q-17` / hàng F.

### Q-18 — Xoá toàn bộ lịch sử: loading, lỗi, huỷ giữa chừng, thông báo, khi máy khác đang mở?   [MỘT PHẦN — BA / BE]
- **Trích:** BR8 (`US3:71`), AC43 (`US3:135`). Đ-07.
- **Hỏi:** (a) AC43 không có toast "Đã xoá" / lỗi / loading — có không? (b) Dữ liệu lớn: xoá bất đồng bộ (xong sau vài giây / phút)? Thoát app giữa chừng? (c) Lỗi một phần → còn lại gì? (d) Máy B đang mở một cuộc trò chuyện (đang gõ) khi A xoá tất cả. (e) Nút "Xoá toàn bộ" khi tài khoản không có dữ liệu.
- **QA tạm:** viết bước; Expected phần ngoài AC43 `Chờ Q-18`.

### Q-19 — Đổi tên (BR5): tên cũ > 60 ký tự, cách đếm ký tự, trùng tên, xuống dòng?   [KHÔNG CHẶN → GA-11 — BA / FE]
- **Trích:** BR5 (`US3:68`), AC25–AC28. Đ-14.
- **Hỏi:** (a) Tiêu đề BE đặt dài hơn 60: ô điền sẵn cắt hay giữ; AC26 "không đổi" so sánh sau trim? (b) "60 ký tự" tính theo ký tự thấy được (emoji / dấu tổ hợp) hay đơn vị mã hoá? (c) Cho trùng tên / ký tự xuống dòng / dán văn bản dài? (d) Lưu đang chạy: loading, khoá nút chống gửi trùng?
- **QA tạm:** GA-11.

### Q-20 — Tìm kiếm (BR6): khớp thế nào, nhiều từ, "N", phân trang kết quả, chỗ khớp?   [MỘT PHẦN — BE / BA]
- **Trích:** BR6 (`US3:69`), AC12–AC15; E2 (`US3:50`), E8 (`US3:56`) "Thử … tìm theo một từ".
- **Hỏi:** (a) Khớp chuỗi con ("quang" ra "quảng cáo") hay theo từ / đầu từ? (b) Nhiều từ: khớp cụm liền hay mọi từ (AND)? (c) 2 ký tự tính sau khi cắt khoảng trắng; ô chỉ có khoảng trắng? (d) "đ / Đ" có coi như "d"; dấu tổ hợp NFC / NFD; gõ có dấu ra không dấu và ngược lại; dấu khác nhau ("quảng" / "quàng")? (e) "N kết quả": tổng hay số đã tải; kết quả tìm có phân trang? (f) Cuộc đã ghim trong kết quả: có nhóm riêng không? (g) Nhiều chỗ khớp trong một cuộc: cuộn tới chỗ nào; tin ở xa chưa tải? (h) Độ dài trích đoạn; từ khoá in đậm khớp không dấu hiển thị đậm đoạn có dấu?
- **QA tạm:** chỉ pass / fail ca không mơ hồ (BR6 / AC14 nguyên văn); phần còn lại ĐO & GHI.

### Q-21 — Menu: vuốt từ cạnh trái xung đột Back; màn nhỏ; AC8 menu có đóng không?   [KHÔNG CHẶN — FE / Design]
- **Trích:** BR10 (`US3:73`), AC1, AC2, AC8, E1 "rộng 320px" (`US3:49`).
- **Hỏi:** (a) Android điều hướng cử chỉ: vuốt cạnh trái = Back hệ thống — app xử lý ưu tiên bên nào? iOS cử chỉ Back trong màn có stack? (b) Màn rộng ≤ 320: menu chiếm hết, còn vùng tối để chạm đóng? (c) Xoay ngang / tablet? (d) AC8 "Lịch đã đặt": menu đóng? quay lại từ Lịch đã đặt về đâu? (e) Đang mở hộp thoại / bảng dưới, vuốt cạnh trái làm gì?
- **QA tạm:** ĐO & GHI + exploratory.

### Q-22 — Offline / cache: lần đầu không có cache, mất mạng khi tải thêm, trở lại mạng, cache theo tài khoản?   [MỘT PHẦN → GA-12 — FE / BE]
- **Trích:** AC10 (`US3:95`), AC18 (`US3:104`).
- **Hỏi:** (a) Lần đầu mở menu khi mất mạng (chưa có cache) hiện gì? (b) Có mạng trở lại: dòng cảnh báo tự mất và danh sách tự làm mới? (c) Mất mạng giữa lúc tải thêm (AC9)? (d) Mở một cuộc trò chuyện từ danh sách cache khi mất mạng? (e) **Cache có bị xoá khi đăng xuất / đổi tài khoản** (bất biến bảo mật — GA-12 assert luôn, hỏi để biết thông báo / cách xoá).

### Q-23 — BR14 "ở bản đang hiển thị" và số liệu E7   [KHÔNG CHẶN — BA]
- **Trích:** BR14 (`US3:77`); E7 "4 tin nhắn · 0 ảnh · 0 tệp · Hôm nay" (`US3:55`). Đ-06.
- **Hỏi:** "bản" là gì; tin lỗi / bị huỷ có đếm; ảnh Goni đã xoá khỏi Goni (BR7) còn đếm; "Hôm nay" là ngày tin cuối hay ngày tạo?

### Q-24 — Mã lỗi BE trống và câu thông báo cho lỗi ngoài AC   [KHÔNG CHẶN — BE / BA]
- **Trích:** cột "Mã lỗi BE" (`US3:81`, `:83-136`); AC30, AC35 chỉ có 1 câu chung. Đ-09.
- **Hỏi:** thông báo cho: mất mạng lúc ghim / đổi tên / xoá, cuộc trò chuyện **không còn tồn tại** (đã xoá ở máy khác), hết phiên đăng nhập, không có quyền (cuộc của người khác), quá thời gian chờ. Ghim thất bại do lỗi (không phải đủ 5) hiện gì (AC21 không có nhánh lỗi)?
- **QA tạm:** ĐO & GHI câu thông báo thật; assert bất biến (không mất dữ liệu, không crash).

### Q-25 — US1 / US4 / hàng F chưa có tài liệu: tích hợp gì cần có sẵn khi test?   [CHẶN THỰC THI một phần — BA + Dev]
- **Trích:** `US3:68`, `:141`, `:35`.
- **Hỏi:** (a) US1: tiêu đề mặc định (khi nào đặt, hiện gì lúc chờ, tối đa bao nhiêu ký tự), header chat có "…", cuộn tới tin (AC15), B0 / B1, tạo ảnh. (b) US4: trang Lịch đã đặt + lọc theo cuộc trò chuyện (AC40), quan hệ lịch ↔ cuộc trò chuyện. (c) Hàng F: luồng chia sẻ (AC24), danh sách "Link đã chia sẻ" (E9), link sau xoá hiển thị gì. (d) Cả ba có build trên môi trường test cùng với US3 không, có feature flag không?
- **Ảnh hưởng:** AC8, AC15, AC24, AC32–AC33, AC40, E9 "Link đã chia sẻ", ca E2E cascade. **QA tạm:** GA-13 (chỉ kiểm mở đúng đích + đúng cuộc trò chuyện); phần bên trong `Chờ`.

### Q-26 — Figma E1–E10 và wireframe artifact không đọc được   [CHẶN THỰC THI phần UI chi tiết — Design]
- **Trích:** `US3:7`, `:143`.
- **Hỏi:** Ai cấp ảnh / Figma E1–E10 (bố cục, màu, biểu tượng ghim, khoảng, nền xám, thanh hạn mức)? Cho tới khi có: QA chỉ assert **chữ trong dấu "…" của AC** + hành vi; bố cục / màu ĐO & GHI theo build.
- **QA tạm:** GA-13.

### Q-27 — Môi trường / dữ liệu / công cụ Dev cho thực thi   [CHẶN THỰC THI (không chặn thiết kế) — Dev / QA lead]
- **Hỏi:** §6 "Yêu cầu Dev" (1)–(8): seed cuộc trò chuyện + timestamp, tài khoản T0–T9, rút ngắn khung + hạn mức nhỏ + **cấu hình lượt ảnh / giọng nói (US8 chưa có)**, xem dữ liệu BE sau xoá, contract API + mã lỗi, cơ chế đồng bộ, build đủ US1 / US4 / hàng F, push thử, reset dữ liệu sau case xoá.
- **Ảnh hưởng:** mọi case phụ thuộc seed / hạn mức / xoá; case viết đủ, khi chưa có điều kiện → `Blocked (Chờ Q-27)`.

### Q-28 — Cuộc trò chuyện thuộc **tài khoản** hay thuộc **workspace**? Đổi workspace, tài khoản bị khoá / xoá thì sao?   [MỘT PHẦN → GA-12 — BA / BE; security]
- **Trích:** BR1 "theo tài khoản" (`US3:64`).
- **Hỏi:** (a) Đổi workspace trong app → danh sách Goni đổi không? (b) Tài khoản bị xoá / khoá: dữ liệu và link? (c) Một người dùng 2 tài khoản trên cùng máy chia sẻ cache?
- **QA tạm:** GA-12 (theo tài khoản; workspace ĐO & GHI).

### Q-29 — Mức nghiệm thu a11y (VoiceOver / TalkBack) cho menu, nhấn giữ, hộp thoại, thanh hạn mức?   [KHÔNG CHẶN → GA-16 — BA / QA lead]
- **Trích:** US3 không có yêu cầu a11y. Nhấn giữ (AC19) không có hành động thay thế cho trình đọc màn hình? Cùng loại US12 Q-18 — có trả lời chung cho app thì dùng lại.

*Q-30…Q-47 phát sinh ở Phase 3 (case part P1–P7). Mã tạm `Q-P<n>-nn` trong từng file part đổi sang mã chính thức theo bảng trong `wiki/qa/test-cases/_parts-GONI-US3/BRIEF.md` mục "Bước gộp". Mục "Ảnh hưởng" dùng **ID case hiện hành** trong `wiki/qa/test-cases/GONI-US3.md` (theo `wiki/qa/test-cases/_parts-GONI-US3/ID-MAP.md`, cột ID cuối, sau loop 1).*

### Q-30 — AC10 mất mạng: áp cho lúc mở menu hay cả lúc menu đang mở; dòng cảnh báo có hiện ở E6 không?   [KHÔNG CHẶN — BA / FE; phát sinh ở P1 (Q-P1-01)]
- **Trích:** AC10 (`US3:95`) "Mất mạng khi mở menu → … dòng "Mất kết nối mạng. Danh sách có thể chưa mới nhất." ở đầu danh sách".
- **Hỏi:** (a) "khi mở menu" là lúc bấm mở đã offline, hay cả khi mất mạng trong lúc menu đang mở? (b) Tài khoản trống (E6) mất mạng: dòng cảnh báo có hiện cùng chữ "Chưa có cuộc trò chuyện nào" không?
- **Ảnh hưởng:** GNLS_034, 035, 247. **QA tạm:** assert đúng AC10 ở ca đã offline khi mở; còn lại ĐO & GHI.

### Q-31 — BR3 "tính theo giờ của máy": cuộc có tin mới hơn giờ hiện tại của máy rơi nhóm nào?   [KHÔNG CHẶN — BA; phát sinh ở P1 (Q-P1-02)]
- **Trích:** BR3 (`US3:66`).
- **Hỏi:** Tin mới nhất có thời điểm sau giờ hiện tại của máy (máy chạy chậm / người dùng chỉnh giờ lùi) thì nhóm là "Hôm nay", nhóm riêng, hay ẩn?
- **Ảnh hưởng:** GNLS_254. **QA tạm:** ĐO & GHI, chỉ kiểm không crash, không mất dòng.

### Q-32 — AC11: đã có kết quả tìm rồi xoá bớt về còn 1 ký tự thì màn hình hiện gì?   [KHÔNG CHẶN — BA / FE; phát sinh ở P2 (Q-P2-01)]
- **Trích:** AC11 (`US3:97`) "Gõ 1 ký tự: Chưa tìm, danh sách giữ nguyên".
- **Hỏi:** Quay về **danh sách đầy đủ** hay **giữ nguyên kết quả của lần tìm trước**?
- **Ảnh hưởng:** GNLS_043. **QA tạm:** chỉ assert không có lệnh tìm mới; phần màn hình `Chờ`.

### Q-33 — AC12: từ khoá trong dòng "N kết quả cho "[từ khoá]"" hiện đúng chữ đã gõ hay đã chuẩn hoá?   [KHÔNG CHẶN — BA / Design; phát sinh ở P2 (Q-P2-02)]
- **Trích:** AC12 (`US3:98`), E2 (`US3:50`).
- **Hỏi:** Kể cả in hoa, không dấu, từ khoá hiện đúng chữ người dùng gõ hay chuẩn hoá?
- **Ảnh hưởng:** GNLS_052, 053, 054, 063. **QA tạm:** giả định hiện đúng chữ đã gõ (case ghi `[giả định Q-33]`); sai giả định thì sửa Expected 4 case, không đổi bước.

### Q-34 — AC15: bấm một kết quả tìm thì menu có đóng như AC6 không; mở lại menu ô tìm giữ gì?   [KHÔNG CHẶN — BA / FE; phát sinh ở P2 (Q-P2-03)]
- **Trích:** AC15 (`US3:101`), AC6 (`US3:91`).
- **Hỏi:** Menu có đóng không; mở lại menu thì ô tìm giữ từ khoá / kết quả cũ hay về danh sách đầy đủ?
- **Ảnh hưởng:** GNLS_263. **QA tạm:** ĐO & GHI.

### Q-35 — AC19: nhấn giữ một kết quả trong màn tìm kiếm (E2) có mở bảng E3, đủ 4 mục không?   [KHÔNG CHẶN — BA / FE; phát sinh ở P3 (Q-P3-01)]
- **Trích:** AC19 (`US3:106`).
- **Ảnh hưởng:** GNLS_270. **QA tạm:** ĐO & GHI.

### Q-36 — AC22: ghim bị từ chối vì đủ 5 thì bảng E3 đóng hay còn mở; thông báo hiện bao lâu?   [KHÔNG CHẶN — BA / Design; phát sinh ở P3 (Q-P3-02)]
- **Trích:** AC22 (`US3:109`).
- **Ảnh hưởng:** GNLS_079, 080. **QA tạm:** không assert trạng thái bảng, chỉ assert thông báo nguyên văn + dòng không ghim.

### Q-37 — AC26: phím Xong / Enter trên bàn phím khi nút "Lưu" mờ có gửi tên không; khi ô hợp lệ thì lưu hay xuống dòng?   [KHÔNG CHẶN — BA / FE; phát sinh ở P3 (Q-P3-03)]
- **Trích:** AC26 (`US3:114`); BR5.
- **Ảnh hưởng:** GNLS_275, 280. **QA tạm:** ĐO & GHI; bug nếu lưu được tên rỗng (BR5).

### Q-38 — Hộp thoại xoá một / xoá toàn bộ: "Huỷ", chạm ngoài, Back (Android) có cùng nghĩa "không xoá, đóng hộp thoại" không?   [KHÔNG CHẶN → GA-17 — BA / FE; phát sinh ở P4 (Q-P4-01)]
- **Trích:** AC31 (`US3:120`), AC43 (`US3:135`) — spec chỉ liệt kê tên nút "Huỷ", chưa nói hành vi.
- **Hỏi:** Chạm ngoài hộp thoại, Back có đóng như "Huỷ" không? Sau "Huỷ" ở xoá toàn bộ, ở lại trang Cài đặt Goni?
- **Ảnh hưởng:** GNLS_114, 142 (Huỷ); chạm ngoài / Back: GNLS_288 (xoá một) và GNLS_289 (xoá toàn bộ), cả hai nhóm B Edge, ĐO & GHI, ❓ Q-38 — đưa lên nhóm A khi BA trả lời. **QA tạm:** GA-17.

### Q-39 — Link chia sẻ đã thu hồi (và ảnh Goni qua địa chỉ trực tiếp): ngừng hoạt động ngay khi hiện "Đã xoá cuộc trò chuyện" hay có độ trễ (cache, CDN)? Ngưỡng chấp nhận?   [MỘT PHẦN → GA-21 — BE + hàng F; gộp Q-P4-02 + Q-P7-01; security / data-integrity]
- **Trích:** BR7 (`US3:70`) "link … ngừng hoạt động"; AC31 (`US3:120`).
- **Hỏi:** (a) Ngừng ngay hay có độ trễ (bộ nhớ đệm, CDN)? (b) Ngưỡng độ trễ chấp nhận được — **GA-21 đặt tạm 1 phút, gửi BA / BE xác nhận ngưỡng này**. (c) Ảnh Goni tạo trong cuộc đó còn mở được qua địa chỉ trực tiếp không?
- **Ảnh hưởng:** GNLS_121, 146 (đã gộp phần của 2 ca trùng bên P7); GNLS_340. **QA tạm:** GA-21 — kiểm ngay sau thông báo bằng tab ẩn danh **mới**, kèm giờ thử; ảnh qua địa chỉ trực tiếp ĐO & GHI.

### Q-40 — BR14: tin kèm ảnh / tệp có tính vào "N tin nhắn" không?   [KHÔNG CHẶN — BA; phát sinh ở P5 (Q-P5-01)]
- **Trích:** BR14 (`US3:77`); E7 (`US3:55`). Liên quan Q-23.
- **Hỏi:** Tin người dùng gửi kèm ảnh / tệp, hoặc tin Goni trả lời kèm ảnh, đếm vào "N tin nhắn" hay chỉ vào "N ảnh" / "N tệp"?
- **Ảnh hưởng:** GNLS_293 (ĐO & GHI); GNLS_160–162 không assert số tin nhắn. **QA tạm:** ĐO & GHI số hiển thị.

### Q-41 — AC38 "Tìm trong cuộc trò chuyện": quy tắc khớp và trạng thái biên?   [KHÔNG CHẶN → GA-18, phụ thuộc Q-06 — BA; phát sinh ở P5 (Q-P5-02)]
- **Trích:** AC38 (`US3:129`); BR6 (`US3:69`).
- **Hỏi:** (a) Áp quy tắc BR6 (không phân biệt hoa thường, không dấu, từ 2 ký tự, chờ 300ms)? (b) Hiện gì khi không có / chỉ 1 chỗ khớp? (c) Ở chỗ khớp cuối bấm mũi tên xuống: vòng hay dừng? (d) Đóng thanh tìm bằng thao tác nào, tô nền và bàn phím sau khi đóng? (e) Thanh tìm có tự mở bàn phím?
- **Ảnh hưởng:** GNLS_298–301; GNLS_164 / 165. **QA tạm:** GA-18; phần còn lại ĐO & GHI.

### Q-42 — AC39 "Ảnh và tệp trong cuộc trò chuyện": nội dung màn chưa vẽ   [KHÔNG CHẶN, phụ thuộc Q-06 — Design / BA; phát sinh ở P5 (Q-P5-03)]
- **Trích:** AC39 (`US3:130`); OQ5 (`US3:154`) "Wireframe chưa vẽ màn riêng".
- **Hỏi:** (a) Bố cục (tab / hai phần), thứ tự ảnh và tệp. (b) Bấm ảnh mở gì, bấm tệp làm gì (tải, xem trước). (c) Cuộc chỉ có ảnh hoặc chỉ có tệp thì phần kia hiện gì. (d) Thoát màn về đâu.
- **Ảnh hưởng:** GNLS_302, 303. **QA tạm:** ĐO & GHI; chỉ assert số lượng và câu "Chưa có ảnh hay tệp nào" (GNLS_166, 167).

### Q-43 — AC40: khi nào cuộc trò chuyện được coi là "không có lịch"?   [MỘT PHẦN — BA; liên quan Q-04 / Q-25; phát sinh ở P5 (Q-P5-04)]
- **Trích:** AC40 (`US3:131`); BR7 (`US3:70`).
- **Hỏi:** (a) Lịch đã chạy xong, đã tắt, hoặc đã hết hạn có tính là "có lịch" để hiện mục không? (b) Trang Lịch đã đặt đã lọc: thoát về đâu, cách hiện bộ lọc.
- **Ảnh hưởng:** GNLS_304 (ĐO & GHI), GNLS_303; GNLS_170 còn `Chờ Q-25`. **QA tạm:** GA-04 — lịch đã chạy xong ĐO & GHI.

### Q-44 — Đóng bảng E10 (X, Back, vuốt, chạm ngoài) thì về màn nào, có khác theo đường vào (thanh E1 / dòng trong E9) không?   [KHÔNG CHẶN — BA / Design; phát sinh ở P6 (Q-P6-01)]
- **Trích:** AC44 (`US3:136`) "bấm X thì đóng".
- **Ảnh hưởng:** GNLS_198 (chỉ assert "đóng"), 324. **QA tạm:** ĐO & GHI.

### Q-45 — BR13 "máy chưa cấp quyền" trên Android ≤ 12 (không có hộp thoại xin quyền lúc chạy) nghĩa là gì; bật công tắc thì app làm gì?   [MỘT PHẦN — BA / FE; phát sinh ở P6 (Q-P6-02)]
- **Trích:** BR13 (`US3:76`). Liên quan Q-15.
- **Ảnh hưởng:** GNLS_204. **QA tạm:** ĐO & GHI theo OS.

### Q-46 — Một tài khoản đăng nhập đồng thời trên Android và iOS được không, hay máy mới đẩy máy cũ ra (phiên đơn)?   [CHẶN NHÓM đồng bộ 2 thiết bị — BA + BE; phát sinh ở P7 (Q-P7-02)]
- **Trích:** BR1 "đồng bộ giữa các thiết bị" (`US3:64`). Liên quan Q-01 (cơ chế đồng bộ).
- **Ảnh hưởng:** toàn bộ GNLS_328–339, charter X3 (nhóm B đồng bộ; không chặn thiết kế). **QA tạm:** giả định đăng nhập được 2 máy cùng lúc; nếu app buộc đăng xuất máy cũ thì ghi nhận và các ca đồng bộ chuyển `Blocked` tới khi BA chốt (phiên đơn → nhóm đồng bộ Blocked).

### Q-47 — Đường đăng xuất / đổi tài khoản trong app Gopany ở đâu (menu Goni không có mục này); có "đổi tài khoản" nhanh không?   [KHÔNG CHẶN — FE + BA; phát sinh ở P7 (Q-P7-03)]
- **Trích:** R7 (§7); US3 không có mục đăng xuất.
- **Ảnh hưởng:** GNLS_216–220 (cache sau đổi tài khoản, GA-12). **QA tạm:** dùng luồng đăng xuất hiện có của app; ghi đường đi thực tế khi chạy.

## 9. Giả định minh bạch đề xuất

Mỗi case dùng giả định ghi câu điều kiện ở cột Note. **GA không thay quyết định của BA** — chỉ để Phase 3 viết được; BA chốt khác thì đổi Expected nhóm tương ứng.

- **GA-01 (Q-01):** BE là nguồn sự thật. Thiết bị khác thấy thay đổi **khi mở lại menu hoặc mở lại app** (không kỳ vọng realtime); độ trễ thực tế ĐO & GHI, **không** Fail theo ngưỡng. Bất biến assert: sau khi làm mới, 2 máy hiển thị **nhất quán** (cùng thứ tự, cùng ghim, cùng tên); thao tác trên cuộc trò chuyện đã bị xoá ở máy khác **không crash, không tạo lại dòng ma, không mất dữ liệu cuộc khác** (câu thông báo `Chờ Q-24`); đổi tên đồng thời: bản lưu sau thắng (ghi Note, ĐO). Nếu BA chốt realtime → thêm case độ trễ, đổi Expected.
- **GA-02 (Q-02):** theo đúng BR6 / AC13 / AC15 như đã viết: tìm cả tiêu đề **và** nội dung. Case nội dung gắn `Phụ thuộc Q-02`. Nếu BE chốt bản đầu chỉ tìm tiêu đề → các case nội dung (AC13, vế trích đoạn AC12, vế cuộn AC15) chuyển **NA (không phải Fail)** và nhóm chỉ còn tiêu đề.
- **GA-03 (Q-03, Q-13, Q-14):** Chat theo US7 (khung 5 giờ, 3 / 30 câu mặc định; dùng hạn mức nhỏ để test); **ba thanh dùng chung một khung và một giờ làm mới** như BR12 / E10; số Y của ảnh / giọng nói **đọc từ môi trường test** và ghi lại, **không** pass / fail theo con số cụ thể; cam từ **≥ 80%** đã dùng, **100% = đen** theo AC44 (US7 ghi "đỏ" → Note, lỗi nhẹ nếu khác); áp cho cả 3 thanh và thanh E1 trừ khi Design nói khác. Nếu khung riêng hoặc quy tắc đếm khác → viết lại case E10 phần ảnh / giọng nói.
- **GA-04 (Q-04):** xoá cuộc trò chuyện có lịch → **xoá luôn lịch** (BR7 / AC32 như viết, đề xuất của BA), kiểm ở trang Lịch đã đặt (US4); câu cảnh báo AC32 chỉ khi có lịch **chưa chạy / đang bật** (lịch đã chạy xong ĐO & GHI). Nếu BA chọn phương án 2 → đổi AC32, AC33, AC40, AC43 cảnh báo.
- **GA-05 (Q-05):** **B0 và B1 là cùng một "màn Goni trống chưa có cuộc trò chuyện"** (ô nhập + header, không nội dung cũ) cho tới khi US1 chốt. Assert: sau xoá cuộc đang mở / xoá toàn bộ → đúng màn trống đó, menu đóng, không còn nội dung cuộc đã xoá; bàn phím mở hay không **ĐO & GHI**; từ Cài đặt (E9) xoá toàn bộ → thoát Cài đặt về màn trống (nếu khác → ghi Note).
- **GA-06 (Q-06):** AC38, AC39 **trong phạm vi bản đầu** (vì có AC); gắn `Phụ thuộc Q-06`. Nếu OQ5 loại → NA, AC37 còn 5 mục (4 nếu không có lịch).
- **GA-07 (Q-07):** **không** giới hạn số cuộc trò chuyện, **không** tự xoá. Test 30 / 31 / 65 / 100+ cuộc; hiệu năng ĐO & GHI.
- **GA-08 (Q-08, Q-09):** ghim tối đa **5**, **BE enforce** (kiểm bằng ghim thứ 6 từ máy thứ hai / API nếu có); mục "Đã ghim" hiển thị đủ cuộc đã ghim **kể cả cuộc cũ hơn trang đầu** — nếu thực tế chỉ hiện sau khi cuộn → ghi finding (Medium, không tự đổi Expected); nhóm "Đã ghim" ẩn khi không còn ghim (suy từ BR3).
- **GA-09 (Q-10, Q-11):** Hôm nay = cùng ngày lịch theo giờ máy; Hôm qua = ngày liền trước; "7 ngày trước" = 2–7 ngày trước; "30 ngày trước" = 8–30 ngày trước; cũ hơn → theo tháng (thêm năm khi khác năm); nhóm tính theo **thời điểm tin mới nhất**. Ca biên **mơ hồ** (7 vs 8 ngày, 30 vs 31 ngày) → **ĐO & GHI** (Note ghi cả hai cách đọc), chỉ Pass / Fail ca không mơ hồ. Tin mới nhất = tin cuối của **một trong hai phía**; kết quả lịch chạy chen vào cuộc trò chuyện → ĐO. Đổi tên / ghim / bỏ ghim **không** làm đổi "thời điểm tin mới nhất"; Bỏ ghim → về đúng vị trí theo tin mới nhất (AC23). Định dạng ngày hiển thị → ĐO & GHI, Expected lấy "Hôm nay" / "Hôm qua" nếu có.
- **GA-10 (Q-17, Q-18):** xoá là **tất cả hoặc không gì cả** quan sát qua hành vi: xoá thành công → cuộc trò chuyện **không còn** ở menu, tìm kiếm, máy khác, link chia sẻ (không mở được nội dung), lịch đã đặt gắn (GA-04), ảnh Goni; xoá lỗi (AC35) → dòng còn **và** link vẫn mở được **và** lịch còn **và** ảnh còn. Một phần bị mất = **bug Critical (data-integrity)**. Xoá toàn bộ: hạn mức đã dùng và trạng thái xác thực SĐT **giữ nguyên** (BR8). Hiển thị link sau xoá / ảnh tệp người dùng gửi `Chờ Q-17`.
- **GA-11 (Q-19):** "60 ký tự" đếm theo **ký tự người dùng thấy** (emoji, chữ có dấu = 1); biên 0 / 1 / 59 / 60 / 61; tên cũ > 60, trùng tên, xuống dòng → **ĐO & GHI**; cho phép trùng tên.
- **GA-12 (Q-22, Q-28; bất biến bảo mật, không cần BA):** (1) Mỗi tài khoản chỉ thấy / tìm / ghim / đổi tên / xoá cuộc trò chuyện **của mình**; (2) sau đăng xuất / đổi tài khoản, danh sách (kể cả offline) **không còn dữ liệu tài khoản cũ**; (3) link thu hồi sau xoá **không lộ nội dung**; (4) tiêu đề / trích đoạn hiển thị an toàn. Vi phạm = bug **Critical bảo mật**. Cuộc trò chuyện theo **tài khoản**, đổi workspace → ĐO & GHI. Thông báo / điều hướng khi bị từ chối `Chờ Q-24`.
- **GA-13 (Q-25, Q-26, Q-12; phụ thuộc ngoài):** US1 / US4 / hàng F **chưa có tài liệu** → case chỉ kiểm "mở đúng đích + đúng cuộc trò chuyện"; hành vi bên trong `Chờ Q-25`. Chữ UI lấy **nguyên văn trong dấu "…" của AC**; bố cục / màu / khoảng / biểu tượng **không** assert theo wireframe (không đọc được), ĐO & GHI theo build thật; E7 điểm chưa rõ (Q-12) ĐO & GHI.
- **GA-14 (automation — như US12 GA-10):** regression **manual** trên thiết bị thật; đánh dấu `Automation candidate` cho ca ổn định (nhóm ngày, ghim 5, đổi tên biên, tìm 1 / 2 ký tự). Không viết code automation tới khi có stack mobile.
- **GA-15 (perf-smoke):** US3 không có yêu cầu hiệu năng → **ĐO & GHI** thời gian mở menu (30 / 100+ cuộc), tải trang tiếp, kết quả tìm, xoá toàn bộ; không Fail theo ngưỡng.
- **GA-16 (Q-29):** a11y — VoiceOver / TalkBack đọc được nhãn menu, dòng (kèm "đã ghim"), bảng nhấn giữ (kèm hành động thay thế), hộp thoại, thanh hạn mức (kèm %), công tắc (kèm trạng thái). Vi phạm = finding mức **Usability**, **không chặn sign-off** tới khi Q-29 chốt.

*GA-17…GA-22 phát sinh ở Phase 3 — **Hồng duyệt 17/11/2026** (`BRIEF.md` mục "Bước gộp"). Mã tạm `GA-P<n>-nn` → mã chính thức: GA-P4-01 → GA-17 · GA-P5-01 → GA-18 · GA-P6-01 → GA-19 · GA-P6-02 → GA-20 · GA-P7-01 → GA-21 · GA-P7-02 → GA-22. ID case trong các GA dưới đây là ID hiện hành (ID-MAP.md, cột ID cuối).*

- **GA-17 (Q-38; Hồng duyệt 17/11/2026):** "Huỷ" ở hộp thoại xoá một (E5) và xoá toàn bộ = **đóng hộp thoại, không đổi dữ liệu, không hiện thông báo**; xoá toàn bộ khởi từ E9 thì **ở lại trang Cài đặt Goni**. **Điều kiện áp:** Q-38; chạm ngoài / Back có GNLS_288 (xoá một) và GNLS_289 (xoá toàn bộ), cả hai nhóm B Edge, ĐO & GHI, ❓ Q-38 — đưa lên nhóm A khi BA trả lời. BA chốt khác → đổi Expected case Huỷ (GNLS_114, 142). Phủ AC31 / AC43 vẫn đủ nhờ case xoá chính (GNLS_113, 141).
- **GA-18 (Q-41; Hồng duyệt 17/11/2026):** "Tìm trong cuộc trò chuyện" (AC38) **áp cùng cách khớp của BR6 cho cả hai phía**: "các chỗ khớp" gồm chỗ khớp trong tin người dùng lẫn tin Goni; không phân biệt hoa thường / dấu, ngưỡng ký tự và độ trễ là ĐO & GHI (nhóm B), chỉ assert khi gõ đúng chữ có dấu, chữ thường, cả cụm ("quảng cáo"). **Điều kiện áp:** Q-41 (a), phụ thuộc Q-06 (AC38 còn trong phạm vi). BA chốt chỉ tìm tin một phía hoặc thêm ngưỡng khác → đổi data SEARCH-5 và Expected GNLS_164 / 165; AC38 vẫn có GNLS_163 phủ độc lập.
- **GA-19 (Q-03, Q-14; Hồng duyệt 17/11/2026):** hết khung 5 giờ mà **chưa có câu chat mới** = "chưa có khung nào đang chạy" → E1 hiện "Hạn mức 5 giờ · đã dùng 0%", **không hiện giờ làm mới** (suy từ US7 BR1 + BR11). **Điều kiện áp:** Q-14 (a). BA chốt khác (vẫn hiện giờ cũ / 100%) → đổi Expected GNLS_185, 308.
- **GA-20 (Q-14; Hồng duyệt 17/11/2026):** E10 **có nút xác thực ⇔ tài khoản chưa xác thực SĐT** (suy từ vế phủ định của BR12 + US7 BR6; SĐT cũ chưa xác thực = chưa xác thực). **Điều kiện áp:** Q-14 (d), Q-16. BA chốt khác → đổi Expected GNLS_194, 195.
- **GA-21 (Q-39; Hồng duyệt 17/11/2026; ngưỡng 1 phút vẫn gửi BA xác nhận qua Q-39):** link chia sẻ đã thu hồi phải ngừng lộ nội dung **không muộn hơn lần mở lại sau 1 phút kể từ thông báo "Đã xoá cuộc trò chuyện"**. Còn lộ ở lần mở sau ≥ 1 phút = **Critical bảo mật**; chỉ lộ ở lần mở ngay sau xoá rồi hết = finding **Medium**, ghi độ trễ. Ảnh Goni qua địa chỉ trực tiếp: ĐO & GHI. **Điều kiện áp:** Q-39 chưa trả lời. BA / BE chốt ngưỡng khác → đổi Expected GNLS_121 (phần mở lại sau 1 phút) và GNLS_340 bước 4 (và GNLS_146 nếu áp).
- **GA-22 (không có Q riêng — liên quan Q-20; từ GNLS_224; Hồng duyệt 17/11/2026):** ký tự `%`, `_`, dấu nháy, dấu nhỏ hơn gõ vào ô tìm là **ký tự thường**: không trả toàn bộ danh sách, không lỗi, không treo. **Điều kiện áp:** BE chưa chốt hỗ trợ ký tự đại diện. BE chốt hỗ trợ → đổi Expected GNLS_224 bước 1–3.

## 10. Rủi ro

| # | Rủi ro | Mức | Ứng phó |
|---|---|---|---|
| RK-01 | **Xoá vĩnh viễn + cascade 4 loại dữ liệu** (cuộc trò chuyện, link, lịch, ảnh), không khôi phục → lỗi một phần không sửa được; case xoá không lặp được | Cao | GA-10; case xoá dùng dữ liệu 1 lần; seed lại (Q-27) |
| RK-02 | **Rò dữ liệu giữa tài khoản**: thao tác theo id, tìm kiếm, cache sau đăng xuất, link công khai không thu hồi | Cao | GA-12; 2 tài khoản; xin contract API (Q-27) |
| RK-03 | **Link chia sẻ không thu hồi thật** sau xoá (hàng F chưa có tài liệu, kiểm chỉ qua trình duyệt ẩn danh) | Cao | GA-10, Q-17, Q-25 |
| RK-04 | **Spec DRAFT**: 6 OQ chưa trả lời, Figma chưa có, mã lỗi BE trống → BR / AC / chữ có thể đổi | Cao | GA-01..GA-09 ghi điều kiện; ghi ngày đọc 17/11; rà lại khi file đổi |
| RK-05 | **Phụ thuộc US1 / US4 / hàng F chưa có tài liệu** → tích hợp không verify chi tiết | Trung bình–Cao | GA-13, Q-25; case tích hợp `Chờ` |
| RK-06 | **Đồng bộ đa thiết bị không đặc tả** (độ trễ, xung đột, xoá chéo) → hành vi không xác định, dễ flaky | Trung bình–Cao | GA-01; đo độ trễ ĐO & GHI |
| RK-07 | **Tìm không dấu**: "đ / Đ", NFC / NFD, hoa thường, hiệu năng, in đậm khớp không dấu; hiển thị an toàn | Trung bình | T3 dữ liệu; Q-20 |
| RK-08 | **Nhóm ngày theo giờ máy**: biên ngày, qua nửa đêm, đổi múi giờ → flaky + khó seed | Trung bình | GA-09; seed timestamp; ghi giờ đặt máy |
| RK-09 | **US8 không cấu hình được lượt ảnh / giọng nói** → không test được "còn X / Y lượt", cam 80%, 100% | Trung bình | Q-03, Q-27 (Dev thêm cấu hình / seed) |
| RK-10 | **Vuốt cạnh trái xung đột Back hệ thống** (Android cử chỉ, iOS) | Trung bình | Q-21; exploratory |
| RK-11 | **Push (BR13) phụ thuộc quyền OS + hạ tầng push** → khó tái lập, khác biệt Android 13+ / iOS | Trung bình | Q-15, Q-27 (kích push thử) |
| RK-12 | **Màu "đen ở 100%" vs "đỏ" US7; dark mode** → khó nhận biết | Thấp–TB | Q-13; GA-03 |

## 11. Viết được ngay (không chờ BA)

- **Menu E1:** mở / đóng (AC1, AC2, BR10), hiển thị theo ngày + thứ tự (AC4, GA-09), tiêu đề dài (AC5), bấm dòng / "Cuộc trò chuyện mới" / "Lịch đã đặt" (AC6–AC8, GA-05, GA-13), phân trang (AC9), offline (AC10), E6 (AC36).
- **Tìm kiếm:** 1 / 2 ký tự + debounce (AC11, AC12), tiêu đề, không dấu / hoa thường (AC14), X (AC16), không có kết quả E8 (AC17), mất mạng (AC18); nội dung `Phụ thuộc Q-02` (GA-02).
- **Nhấn giữ + ghim + đổi tên:** AC19–AC23, AC25–AC30; biên ghim 4 / 5 / 6 (GA-08); biên tên 0 / 1 / 59 / 60 / 61 (GA-11).
- **Xoá:** hộp thoại (AC31), xoá (AC33), xoá cuộc đang mở (AC34, GA-05), lỗi (AC35); E2E cascade theo GA-10 (cần build đủ — Q-25).
- **E7:** AC37, AC40, AC41 (phần chắc); AC38, AC39 `Phụ thuộc Q-06`.
- **Cài đặt + hạn mức:** AC42 (3 nhóm, số che), AC43 (hộp thoại + giữ hạn mức), AC44 (E10 theo BR12 / GA-03).
- **Bảo mật / dữ liệu:** toàn bộ GA-12 và GA-10.
- **Regression** R1–R8; **a11y** theo §3.1; **exploratory** charter theo §3.1.
- **Viết bước, Expected `Chờ`:** Q-15 (E9 + BR13), Q-17 (hiển thị link sau xoá, ảnh / tệp user), Q-18 (xoá toàn bộ lỗi / loading), Q-24 (câu thông báo lỗi ngoài AC), Q-25. **ĐO & GHI:** biên ngày mơ hồ, độ trễ đồng bộ, định dạng ngày, bàn phím sau xoá, hiệu năng, bố cục / màu.
- **Viết đủ, thực thi cần Dev (Q-27):** seed nhiều cuộc, hạn mức nhỏ + cấu hình ảnh / giọng, xác nhận BE xoá thật, contract API, push thử.

### 11.1 Gợi ý chia part cho writer

44 AC + 14 BR + vế không AC, × 2 nền tảng, + bảo mật / đa thiết bị → ước **≈ 260–320 case** (tiền lệ cùng cỡ: 231–309 case). **Nên chia part** (mỗi part ≤ ~50 case, một writer / part, gộp sau):

| Part | Nội dung | Phủ | Ước |
|---|---|---|---|
| P1 | Menu E1: mở / đóng, nhóm ngày, thứ tự, tiêu đề dài, phân trang, offline, E6 | AC1–AC10, AC36; BR1–BR3, BR9, BR10 | 50–60 |
| P2 | Tìm kiếm E2 / E8 | AC11–AC18; BR6 | 35–45 |
| P3 | Nhấn giữ E3 + ghim + đổi tên E4 | AC19–AC30; BR4, BR5 | 45–55 |
| P4 | Xoá một, xoá toàn bộ, cascade, nguyên tử | AC31–AC35, AC43; BR7, BR8 | 40–50 |
| P5 | "…" trên header E7 | AC37–AC41; BR14 | 25–35 |
| P6 | Cài đặt E9 + hạn mức E10 / thanh E1 + thông báo | AC42, AC44; BR11–BR13 | 40–50 |
| P7 | Xuyên nhóm: bảo mật (GA-12), 2 thiết bị (GA-01), E2E, regression R1–R8, a11y, exploratory | — | 35–45 |

Cấm writer nạp rule mobile / case cũ có payload (tránh 403); case ghi khối thiết bị inline.

## 12. Kết quả intake (output block)

```yaml
status: high-risk-pending-confirmation   # parent áp quyết định thường trực của Hồng (2026-10-30) nếu còn hiệu lực
featureId: "GONI-US3"
caseCode: "GNLS"
lane: high-risk
flags: [data-integrity, security-test, regression-scope, cross-service-e2e, flaky-risk]
hardGatesTriggered: [data-integrity, security-test]   # diễn giải mở rộng — xem §3; đọc chặt rubric = 0 gate, lane vẫn high-risk (5 flag >= 4)
testDepth: "Happy/Edge/Error đủ BR1..BR14 + AC1..AC44 + vế không có AC (§2.3) x 2 nền tảng + security black-box (ranh giới tài khoản, link thu hồi, cache) + data-integrity xoá (cascade, nguyên tử) + đa thiết bị + exploratory + a11y + automation regression (manual, đánh dấu candidate — GA-14)"
recommendedTestTypes: [acceptance, system, e2e, security-test, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-test-case-writing, qa-defect, qa-exit-criteria]
optionalSkills: [qa-api-test]   # chỉ khi Dev cấp contract API (Q-27)
excludedSkills: [qa-testcase-mobile, qa-e2e-playwright]   # theo danh sách cấm của phiên / app native
traceAxes: "BR1..BR14 (trục chính; BR1, BR13 không có AC) · AC1..AC44 -> BR (§2.2) · §5 bảng màn E1..E10 cho chữ / nút"
sources:
  acSource: "tailieu/[GONI] US3 - Lịch sử trò chuyện và Cài đặt Goni.md"
  related: ["EPIC-SĐT final 19/10: US7 (BR1, BR2, BR5, BR6, BR9, AC8, AC19), US8 (BR1..BR3) — export (2)"]
  unverifiable: ["Wireframe artifact claude.ai 3rCNMUEwiCTNz6eDRNz1D6", "Figma E1–E10 (chưa có)", "Goni US1 (BR15, B0/B1)", "Goni US4", "hàng F (chia sẻ + Link đã chia sẻ)", "mã lỗi BE (cột trống)"]
platforms: ["Android (>=2 máy, 3 nút + cử chỉ)", "iOS (>=2 máy, TestFlight, có máy màn nhỏ)", "2 thiết bị cùng tài khoản", "trình duyệt ẩn danh — chỉ mở link chia sẻ"]
testAccountsMatrix: "T0 trống, T1 biên ngày, T2 >30 cuộc + ghim, T3 tiếng Việt, T4 có lịch/link/ảnh, T5 chưa xác thực, T6 đã xác thực, T7 SĐT cũ chưa xác thực, T8 tài khoản thứ hai, T9 hạn mức 79/80/99/100% — case xoá dùng dữ liệu 1 lần"
devDependencies: ["seed cuộc trò chuyện + timestamp", "rút ngắn khung 5 giờ, hạn mức nhỏ, cấu hình lượt ảnh/giọng (US8 chưa có)", "xem dữ liệu BE sau xoá", "contract API + mã lỗi BE", "cơ chế đồng bộ", "build đủ US1/US4/hàng F", "kích push thử", "reset dữ liệu sau case xoá"]
pmBaDependencies: ["chốt OQ1..OQ6", "B0/B1 (Q-05)", "đồng bộ đa thiết bị (Q-01)", "ranh giới nhóm ngày + thứ tự (Q-10, Q-11)", "E10/E1 chi tiết + màu (Q-13, Q-14)", "E9 + BR13 (Q-15)", "cascade xoá + nguyên tử + link sau xoá (Q-17, Q-18)", "tài liệu US1/US4/hàng F + Figma (Q-25, Q-26)"]
discrepancies: 14   # Đ-01..Đ-09 nội bộ US3, Đ-10..Đ-14 với tài liệu khác
questions:
  total: 47   # Q-01..Q-29 intake; Q-30..Q-47 phát sinh ở Phase 3 (P1..P7)
  blockingGroupLarge: [Q-01, Q-02, Q-03, Q-04, Q-06, Q-46]   # chặn nhóm lớn; Q-01..Q-04, Q-06 mở khoá bằng GA; Q-46 chặn nhóm đồng bộ 2 thiết bị (phiên đơn → Blocked, không chặn thiết kế)
  blockingExecution: [Q-25, Q-26, Q-27]
  partial: [Q-05, Q-07, Q-09, Q-10, Q-11, Q-12, Q-13, Q-14, Q-15, Q-17, Q-18, Q-20, Q-22, Q-28, Q-39, Q-43, Q-45]
  nonBlocking: [Q-08, Q-16, Q-19, Q-21, Q-23, Q-24, Q-29, Q-30, Q-31, Q-32, Q-33, Q-34, Q-35, Q-36, Q-37, Q-38, Q-40, Q-41, Q-42, Q-44, Q-47]
  chờTrongCase: [Q-15, Q-17, Q-18, Q-24, Q-25]
  blockingWholeFeature: []   # không Q nào chặn toàn bộ feature
assumptions: [GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-07, GA-08, GA-09, GA-10, GA-11, GA-12, GA-13, GA-14, GA-15, GA-16, GA-17, GA-18, GA-19, GA-20, GA-21, GA-22]   # GA-17..GA-22 phát sinh ở Phase 3, Hồng duyệt 17/11/2026
splitParts: "đề xuất chia 7 part (P1..P7), ~260–320 case, <= ~50 case/part"
reason: "US3 xoá vĩnh viễn kéo cascade link chia sẻ + lịch + ảnh (không rollback), ranh giới dữ liệu theo tài khoản và link công khai phải thu hồi thật, đồng bộ đa thiết bị không đặc tả → data-integrity + security-test (2 hard gate theo diễn giải); thêm regression-scope (menu thành điều hướng duy nhất của Goni), cross-service-e2e (link / lịch / ảnh / hạn mức / push, không contract nên không châm gate), flaky-risk (debounce, đồng bộ, nhóm ngày theo giờ máy, khung 5 giờ) → 5 flag, lane high-risk dù hard gate đọc chặt hay rộng."
nextAction:
  - "Parent áp quyết định thường trực của Hồng (nếu còn hiệu lực) → qa-test-planner (Phase 2) với intake này; plan nêu rõ ma trận T0–T9, dữ liệu xoá dùng 1 lần, GA-01..GA-16, bất biến GA-10 / GA-12, yêu cầu Dev §6, chia 7 part. Nếu không còn → DỪNG, hỏi Hồng xác nhận scope + diễn giải 2 hard gate."
  - "Gửi BA/PM bảng Đ-xx + Q-xx, ưu tiên Q-01 (đồng bộ), Q-02 (OQ1), Q-03 (OQ4 + US8 thiếu cấu hình ảnh/giọng), Q-04 (OQ2), Q-05 (B0/B1), Q-17 / Q-18 (cascade + nguyên tử), Q-25 / Q-26 (US1 / US4 / hàng F + Figma), Q-27 (môi trường)."
```

## Lịch sử cập nhật

| Ngày | Ai | Nội dung |
|---|---|---|
| 2026-11-17 | QA (qa-intake-classifier) | Tạo intake từ US3 Goni (DRAFT 16/11/2026: 14 BR, 44 AC, 6 OQ) + US7 / US8 EPIC-SĐT (final 19/10). Không đọc được wireframe artifact / Figma; US1, US4, hàng F không có trong `tailieu/`. Lane high-risk (5 flag; 2 hard gate theo diễn giải: data-integrity, security-test), 14 Đ, 29 Q (5 chặn nhóm lớn, 3 chặn thực thi, 14 một phần), 16 GA. Đề xuất chia 7 part. |
| 2026-11-17 | QA (qa-intake-classifier) | Bổ sung **Q-30…Q-47** (18 Q phát sinh ở Phase 3 từ 7 part, mã tạm Q-P<n>-nn đổi theo BRIEF "Bước gộp"; Q-39 gộp Q-P4-02 + Q-P7-01; **Q-46 chặn nhóm đồng bộ 2 thiết bị**; Q-43, Q-45 và Q-39 một phần; còn lại không chặn) và **GA-17…GA-22** (6 GA, **Hồng duyệt 17/11/2026**; ngưỡng 1 phút của GA-21 vẫn gửi BA xác nhận qua Q-39). Không sửa plan / test case. |
| 2026-11-17 | QA (qa-intake-classifier) | Đồng bộ khối yaml §12 theo số mới: 47 Q (Q-46 vào `blockingGroupLarge`; Q-39, Q-43, Q-45 vào `partial`; Q-30…Q-47 còn lại vào `nonBlocking`), GA-01…GA-22. Không sửa phần khác. |
| 2026-11-17 | QA (qa-intake-classifier) | SF-L1-1 (re-review loop 1): đổi ID case part cũ sang ID hiện hành (`ID-MAP.md`, cột ID cuối, sau loop 1) trong mục "Ảnh hưởng" của Q-30…Q-47 và phần điều kiện của GA-17…GA-22. Chỉ đổi ID, giữ nguyên nội dung khác (thêm 1 câu ghi chú quy ước ID dưới tiêu đề nhóm Q-30…Q-47 và dưới tiêu đề nhóm GA-17…GA-22). Q-01…Q-29 không có ID GNLS nên không đổi. |
