---
featureId: NR-NGUOI-GUI-TEN-FILE
caseCode: NGTF
title: "[Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại"
sourceDoc: "tailieu/outline-2026-12-17/[NR-CR] [Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại.md (NR/CR, Outline updatedAt 2026-10-26, Requested 19/10/2026, BA Nguyễn Thị Phương Thảo, Status Approved, ID —, Priority Medium; đọc đủ dòng 1-134, trích ZNG:<dòng>)"
oldSourceDoc: "tailieu/[NR] [Zalo Chat] Hiển thị người gửi và tên file trên danh sách hội thoại.md (trích NRDS:<dòng>) — chỉ so delta"
specDependencies: "tailieu/G003 - Chat.md · tailieu/G036 - Giao diện khung hội thoại.md · tailieu/G032 - Đổi tên gợi nhớ (1).md (bản hiệu lực) · tailieu/G029 - Đếm tin nhắn chưa đọc.md · tailieu/G008 - Quản lý nhóm.md · tailieu/G006 - Đồng bộ dữ liệu.md · outline-2026-12-17: Z01 responsive (ZRP) · Z04 không gian hiển thị (ZKG) · Z05 bộ lọc (ZBL) · Z06 nhóm chung (ZTN) · Z11 xem trước file (ZXT)"
uiReference: "— (tài liệu không có ảnh / Figma; không có file anh/Z02-*)"
createdBy: QA
createdAt: 2026-12-17
phase: "1 — intake & classification"
status: ok
lane: normal
---

# INTAKE — NR-NGUOI-GUI-TEN-FILE Hiển thị người gửi và tên file trên danh sách hội thoại

> Phase 1 (qa-intake-classifier), run Outline 17/12/2026 (dòng Z02). Brief: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`.
> **Quy ước trích dẫn:** `ZNG:<dòng>` = file NR-CR trong `tailieu/outline-2026-12-17/` (bản hiệu lực). `NRDS:<dòng>` = bản cũ `tailieu/[NR] [Zalo Chat] Hiển thị người gửi và tên file…md`. `G003:` / `G036:` / `G029:` / `G008:` / `G006:` = file cùng mã trong `tailieu/`; `G032:` = `G032 - Đổi tên gợi nhớ (1).md`. `ZRP:` / `ZKG:` / `ZBL:` / `ZTN:` / `ZXT:` = các tài liệu Outline 17/12 cùng run (Z01 / Z04 / Z05 / Z06 / Z11). Tên file tiếng Việt trong `tailieu/` có thể khác chuẩn Unicode, nên tra bằng glob.
> **Quy ước project:** không có `.project-config.yml`, không có FEAT spine → config inline theo brief §1; featureId = `NR-NGUOI-GUI-TEN-FILE`, mã case `NGTF`, không claim, không tick FEAT §4.4; automation chưa cấu hình → chỉ design. Tài liệu là bản duy nhất; spec khác thiếu / lệch = chưa cập nhật → câu hỏi BA.
> **Tái dùng phân tích cũ (chỉ đọc, không sửa):** `wiki/qa/features/NR-NGUOI-GUI-TEN-FILE/01-requirement-analysis.md`, `02-alignment-summary.md`, `cau-hoi-gui-BA.md` (lập 27/10/2026, cột "BA trả lời" còn trống). Giữ nguyên số Q-01…Q-13 để khớp với bản đã gửi BA.

## 1. Nguồn và AC-source (B1)

- **AC-source = chính tài liệu**: §4 Business Rules có sẵn mã BR-01…BR-17 (ZNG:59-75), §6 có sẵn AC-01…AC-26 dạng Given/When/Then (ZNG:94-119), bổ trợ bởi §3 Request NR-01 / CR-01 (ZNG:41-42), §5 UI Spec (ZNG:81-88), §7 Data Migration (ZNG:125-129). **Không `blocked-no-ac`.**
- **Delta so với bản cũ:** đọc cả hai file, nội dung BR / AC / UI Spec / Data Migration **giống nhau**, cùng số dòng (ZNG:41-129 = NRDS:41-129). Khác: bản Outline bỏ dòng tiêu đề H1, tên file thêm tiền tố `NR-CR`; Outline `updatedAt` 26/10/2026, trước ngày phân tích cũ (27/10) nên phân tích cũ đã ở đúng nội dung này. Chưa chạy diff máy; kết luận dựa trên đọc đối chiếu. **ID vẫn "—" (ZNG:5), change log vẫn trống (ZNG:133-134), vẫn không version, không design.**
- **Phạm vi (ZNG:21-35):** In scope — người gửi trên dòng tin nhắn hội thoại cá nhân + nhóm; hiển thị tin file; nhãn thu hồi / xóa; dữ liệu gồm tin gửi qua Gopany, tin chính tài khoản liên kết gửi từ app Zalo, tin nhận từ khách / thành viên nhóm; desktop/mobile; kế thừa phân quyền, phân công, thu hồi/xóa, lưu giữ, đồng bộ (ZNG:29). **Out of scope (không viết case, trừ case phủ định "không phát sinh"):** ảnh thu nhỏ, icon riêng theo loại file, mở/tải file từ dòng tin nhắn (ZNG:33-35).

## 2. Trục truy vết và ánh xạ mã ↔ dòng nguồn

Mã gốc của tài liệu giữ nguyên (NR-01, CR-01, BR-01…BR-17, AC-01…AC-26). Phần tài liệu **không đánh mã** được gán mã mới (BR-00, BR-18…BR-28) — planner / writer dùng đúng các mã này.

| Mã | Hạng mục | Dòng nguồn | Ghi chú |
|---|---|---|---|
| NR-01 | Bổ sung người gửi + nhãn thu hồi/xóa, một dòng | ZNG:41 | gốc |
| CR-01 | `[Tệp]` → icon đính kèm + tên file; không tên giữ `[Tệp]` | ZNG:42 | gốc |
| **BR-00** | Bảng đối chiếu nguồn gửi ↔ cách hiển thị; nhãn sau tiền tố, trước nội dung; tiền tố theo nguồn gửi ban đầu | ZNG:48-55 | **gán** (bảng không có mã; trùng cách gọi phân tích cũ) |
| BR-01 | Xác định phía gửi theo tài khoản Zalo của hội thoại, không theo nhân sự đăng nhập | ZNG:59 | gốc |
| BR-02 | Tin gửi qua Gopany → tên nhân sự thực hiện gửi; mọi người thấy cùng tên kể cả người gửi; không lấy người được phân công | ZNG:60 | gốc |
| BR-03 | Tin gửi từ app Zalo của chính tài khoản → tên Zalo của tài khoản gửi | ZNG:61 | gốc |
| BR-04 | Khách gửi trong cá nhân → không tiền tố | ZNG:62 | gốc |
| BR-05 | Thành viên khác trong nhóm → tên gợi nhớ, chưa có thì tên Zalo; theo liên hệ của đúng tài khoản | ZNG:63 | gốc |
| BR-06 | Đặt / đổi / gỡ tên gợi nhớ → tiền tố cập nhật; đổi trên app Zalo theo đồng bộ hiện tại | ZNG:64 | gốc |
| BR-07 | Người gửi của tin trả lời / chuyển tiếp = người thực hiện gửi | ZNG:65 | gốc |
| BR-08 | Nội dung ngoài file kế thừa; `[Hình ảnh]`, `[Sticker]` | ZNG:66 | gốc |
| BR-09 | File có tên → icon + tên file, rút gọn theo cả dòng | ZNG:67 | gốc |
| BR-10 | File không tên → `[Tệp]`, không tự đặt tên | ZNG:68 | gốc |
| BR-11 | `[Đã thu hồi]` / `[Đã xóa]` sau tiền tố, trước nội dung | ZNG:69 | gốc |
| BR-12 | Tiền tố = người gửi, nhãn = trạng thái; không đổi theo người / nơi thu hồi-xóa | ZNG:70 | gốc |
| BR-13 | Dòng cập nhật nhãn khi tin đang hiển thị bị thu hồi/xóa; tin tiếp theo thay thế, không giữ nhãn cũ | ZNG:71 | gốc |
| BR-14 | Thông báo hệ thống kế thừa; không tiền tố, không nhãn | ZNG:72 | gốc |
| BR-15 | Desktop: tên đầy đủ, cả dòng rút gọn `…` | ZNG:73 | gốc |
| BR-16 | Mobile: tên > 20 ký tự → 20 + `…` trước `: ` | ZNG:74 | gốc |
| BR-17 | Một dòng, không tăng chiều cao; mobile rút gọn tên trước rồi cả dòng; mốc 20 không áp cho tên file | ZNG:75 | gốc |
| **BR-18** | UI: Vị trí — dòng tin nhắn dưới tên hội thoại, desktop/mobile | ZNG:81 | **gán** (UI Spec dòng 1) |
| **BR-19** | UI: Thứ tự Người gửi → nhãn → nội dung; `: ` sau tiền tố; không áp dụng thì không dấu phân cách / khoảng trống | ZNG:82 | **gán** |
| **BR-20** | UI: Tên người gửi desktop — tên đầy đủ, không rút gọn theo ký tự | ZNG:83 | **gán** (trùng BR-15, dùng khi case nhắm UI Spec) |
| **BR-21** | UI: Tên người gửi mobile — > 20 ký tự → 20 + `…` | ZNG:84 | **gán** (trùng BR-16) |
| **BR-22** | UI: Tin file — icon ngay trước tên file, **một icon chung**; không tên → `[Tệp]` | ZNG:85 | **gán** |
| **BR-23** | UI: Giới hạn dòng — không xuống dòng cho tên dài, nhãn, nội dung dài, tên file dài | ZNG:86 | **gán** |
| **BR-24** | UI: Trạng thái thu hồi/xóa là nhãn; **không làm mờ** item vì tin thu hồi/xóa. Các thành phần hiện có: không chồng thời gian và badge; bố cục / màu / cỡ chữ / đã đọc-chưa đọc kế thừa | ZNG:87-88 | **gán** (UI Spec dòng 6 + 7, cùng nhóm "hiển thị item") |
| **BR-25** | Data Migration: cách hiển thị mới áp dụng cho tin lịch sử và tin mới, mọi nguồn; không cần phát sinh tin mới | ZNG:125 | **gán** |
| **BR-26** | Data Migration: tên thành viên nhóm dùng tên gợi nhớ hiện hành, chưa có thì tên Zalo; rút gọn desktop/mobile; file lịch sử có tên → icon + tên, không tên → `[Tệp]` | ZNG:127 | **gán** |
| **BR-27** | Data Migration: không chuyển đổi nội dung / file nguồn / trạng thái thu hồi-xóa lịch sử; **không gán bổ sung nhân sự gửi cho tin lịch sử từ app Zalo**; quyền, phân công, đồng bộ giữ nguyên | ZNG:129 | **gán** |
| **BR-28** | Ghi chú dưới bảng AC: AC áp dụng desktop/mobile trừ AC-23 (desktop) và AC-24 (mobile); thu hồi/xóa áp dụng text, ảnh, sticker, file; file đã thu hồi/xóa có tên → icon + tên, không tên → `[Tệp]` | ZNG:121 | **gán** |
| AC-01…AC-26 | Giữ nguyên mã gốc | ZNG:94-119 (AC-nn ở dòng 93+nn) | gốc; tóm tắt xem `01-requirement-analysis.md` §6 (cũ, cùng nội dung) |

**Tổng:** 29 mã BR (BR-00…BR-17 = 18, trong đó 17 gốc + BR-00; BR-18…BR-28 = 11 gán) + NR-01 + CR-01 + **26 AC**. Mọi BR / yêu cầu đều có ≥ 1 AC chạm: BR-01/02 ← AC-01,02; BR-03 ← AC-03,04,08[2]; BR-04 ← AC-05; BR-05 ← AC-06,08[1]; BR-06 ← AC-07; BR-07 ← AC-09,10; BR-08 ← AC-11; BR-09/10 ← AC-12,13; BR-11/12 ← AC-14…20; BR-13 ← AC-21; BR-14 ← AC-22; BR-15 ← AC-23; BR-16 ← AC-24; BR-17 ← AC-25; AC-26 ← BR-24 (đã đọc / chưa đọc, quyền xem, lọc, badge, thứ tự).

**Quy tắc có trong tài liệu nhưng không có AC riêng** (case nhóm A, Expected khẳng định đúng chữ tài liệu, Trace ghi BR theo quy tắc Hồng chốt): BR-00 (bảng nguồn gửi: nhãn đứng đầu dòng khi không tiền tố — BR-11); BR-01 (phía gửi không phụ thuộc nhân sự đăng nhập); BR-19 (dấu phân cách / khoảng trống khi vắng tiền tố hoặc nhãn); BR-22 (một icon chung, icon ngay trước tên file); BR-24 (không làm mờ item, không chồng thời gian / badge); BR-25…BR-27 (Data Migration — không có AC nào); BR-28 (phạm vi nền tảng của AC, file đã thu hồi/xóa).

## 3. Test-risk (B2–B4)

**7 QA flag (ngoài `no-ac-source`):**

| Flag | Kết luận | Căn cứ |
|---|---|---|
| `regression-scope` | **Có** | Danh sách hội thoại là luồng chính đã ship; mọi dòng tin nhắn đổi hiển thị, chạm thu hồi/xóa, đã đọc / chưa đọc, lọc, badge, thứ tự (AC-26, ZNG:119) |
| `cross-service-e2e` | **Có (flag, không phải hard gate — xem dưới)** | Dựng AC-03/04/15/17/18/19/20 cần chuỗi app Zalo → hub-chat-zalo → Gopany (G003:184; "đồng bộ về Gopany" ZNG:61, :70); cần E2E với Zalo thật |
| `flaky-risk` | **Có** | Phụ thuộc đồng bộ bất đồng bộ + realtime nhiều client (thu hồi từ app Zalo, đổi tên gợi nhớ cập nhật hai tab: BR-06, BR-13, G032:148); thời điểm cập nhật chưa có SLA (Q-12) |
| `data-integrity` | Không | Chỉ thay đổi **hiển thị**; §7 Data Migration không chuyển đổi dữ liệu, không đổi trạng thái (ZNG:129) |
| `security-test` | Không | Phân quyền / phân công kế thừa, tài liệu nói không đổi quyền xem (ZNG:29, AC-26). Case "không đổi quyền xem" đưa vào nhóm AC-26, không cần lane bảo mật |
| `multi-tenant-isolation` | Không (có ghi chú) | AC-08 / BR-05 là tách dữ liệu **giữa các tài khoản Zalo trong cùng workspace**, không phải giữa tenant. Vẫn có case rò rỉ chéo tài khoản (tên gợi nhớ / tên Zalo lấy từ hội thoại tài khoản khác) |
| `no-ac-source` | Không | AC đủ (B1) |

**Số flag = 3** (regression-scope, cross-service-e2e, flaky-risk). **Hard gate QA: 0 chạm.** `cross-service-e2e` không châm hard gate vì tài liệu **không đổi** contract / cơ chế đồng bộ (ZNG:29, BR-06 "kế thừa cơ chế và thời điểm đồng bộ hiện tại"), chỉ đọc kết quả đồng bộ để hiển thị.
**Lane: `normal`** (2–3 flag, không hard gate) → test depth **Happy / Edge / Error đủ mọi AC**. `status: ok`.
**Điểm cân nhắc cho Hồng (không nâng lane):** nếu coi `cross-service-e2e` (Zalo app ↔ Gopany) là hard gate, hoặc coi AC-08 là `multi-tenant-isolation`, lane thành `high-risk` và parent phải dừng xin xác nhận scope. Intake chọn `normal` vì feature chỉ đổi hiển thị, hiện chưa có tài liệu cơ chế đồng bộ để nói contract bị đổi. Không có mâu thuẫn claim ↔ nội dung (tài liệu ghi Priority Medium, nội dung đúng là thay đổi hiển thị).

## 4. Recommend test types (B5)

| Test type | Bật? | Lý do |
|---|---|---|
| `acceptance` | Có | 26 AC |
| `system` | Có | Stateful: thu hồi/xóa → dòng cập nhật → tin tiếp theo thay (BR-13, AC-21); đổi tên gợi nhớ cập nhật tiền tố (AC-07) |
| `e2e` | Có | Tin gửi từ / thu hồi trên app Zalo ↔ Gopany (AC-03/04/15/17/18/19); UI web ↔ BE |
| `regression` | Có | `regression-scope`: danh sách hội thoại, đã đọc / chưa đọc, lọc, badge, thứ tự (AC-26) |
| `exploratory` | Có | `flaky-risk`: realtime hai client, thu hồi nhanh liên tiếp, thứ tự tin gần nhau |
| `a11y` | Tuỳ planner | Có UI + critical flow nhưng chỉ đổi text hiển thị, không có spec a11y; tối đa 1-2 case (đọc đủ nội dung bị cắt `…`, tương phản nhãn) — không tính vào phủ AC |
| `perf-smoke` | Không | Không có SLA cập nhật dòng (Q-12); thời gian cập nhật chỉ **ĐO & GHI** |

**Skills gợi ý cho downstream:** `qa-test-design` (boundary mốc 19/20/21 ký tự, state-transition thu hồi/xóa, bảng quyết định nguồn gửi × loại hội thoại × trạng thái), `qa-test-types`, `qa-test-data` (nhân sự A/B, tài khoản Zalo A/B, tên dài / có dấu / emoji, file có tên / không tên / tên dài, liên hệ có / chưa có tên gợi nhớ), `qa-defect`, `qa-exit-criteria`. Không gợi ý `qa-api-test`, `qa-e2e-playwright` (automation chưa cấu hình, mobile app không có script).

## 5. Câu hỏi cần BA

**Giữ nguyên Q-01…Q-13 của `cau-hoi-gui-BA.md` (27/10/2026).** Bản Outline 17/12 **không trả lời câu nào**: nội dung không đổi (§1), ID / version / design vẫn trống, các điểm Q-01…Q-12 không được bổ sung (đối chiếu ZNG:59-75, :81-88, :94-119). Q-13 chỉ thay đổi bề mặt: loại tài liệu nay ghi NR-CR (qua tên file Outline), ID vẫn "—".

| Q | Mức | Câu hỏi (rút gọn) | Nguồn | Ảnh hưởng | Trạng thái |
|---|---|---|---|---|---|
| **Q-01** | **Chặn** (nhóm case) | "Tên Zalo của tài khoản gửi" lấy từ trường nào? BR-03 / AC-03 "kế thừa nguồn tên trong chi tiết hội thoại", nhưng G003 ghi tin gửi từ điện thoại **không hiển thị tên người gửi** | ZNG:61, :96; G003:458 (xác nhận lại 17/12), G003:255 | Expected AC-03, 04, 08[2], 15, 16, 17 — case ghi `Chờ Q-01` | Mở, chưa trả lời |
| **Q-02** | **Chặn** (trục nền tảng) | "Mobile" là app Gopany (Android/iOS) hay web màn hẹp? Web < 880 px dùng quy tắc desktop hay mobile (mốc 20)? | ZNG:27, :74-75; G003:385 "Web only", G003:650 OOS08; ZRP:83,98 (mốc 880 px, không nêu mốc 20) | AC-23/24/25, BR-15/16/17, phạm vi nền tảng — xử bằng **GA-01**; riêng case web < 880 px `Chờ Q-02` | Mở |
| **Q-03** | **Chặn** (nhóm case) | AC-08[1] "tên gợi nhớ khác nhau theo tài khoản" mâu thuẫn G032 (tên gợi nhớ dùng chung workspace, một nguồn, ghi lên mọi tài khoản) — dựng thế nào? | ZNG:63, :101; G032:135, :136, :142, :143 (đã mở lại, khớp) | Dữ liệu và expected AC-08[1] — case `Chờ Q-03`; AC-06/07/19 không bị chặn | Mở |
| Q-04 | Không chặn | Nhóm có hai TK liên kết A, B; nhân sự gửi bằng B, xem hội thoại của A → tiền tố? | ZNG:59, :63 | 1 case bổ sung BR-01 — **GA-02** | Mở |
| Q-05 | Không chặn | Mốc 20 ký tự đếm thế nào (dấu tổ hợp, emoji, khoảng trắng); `…` là U+2026 hay 3 chấm? | ZNG:74, :117; tiền lệ ZTN:83 | Case biên AC-24 — **GA-03**, ĐO & GHI | Mở (có tiền lệ cùng run) |
| Q-06 | Không chặn | Nhân sự đổi tên / bị xóa / vô hiệu sau khi gửi; **và tin gửi qua Gopany không có người thực hiện được ghi nhận** (tin lịch sử trước triển khai, tin tự động nếu có) → tiền tố là gì? | ZNG:60, :125 ("tin gửi qua Gopany lấy tên nhân sự thực hiện gửi") | Case bổ sung BR-02 / BR-25 — ĐO & GHI | Mở (mở rộng nhẹ so với bản cũ) |
| Q-07 | Không chặn | Design: icon nào; file không tên có icon kèm `[Tệp]` không; tên file có phần mở rộng không | ZNG:42, :85 | Hình thức AC-12/13 — **GA-04** | Mở |
| Q-08 | Không chặn | Nhãn hiện tại của từng loại tin (sticker, video, danh thiếp, link, bình chọn, STK ngân hàng, **cụm ảnh**) nguyên văn? NR ghi `[Sticker]`, G036 thanh ghim ghi `[Nhãn dán]` · `[Tập tin]` | ZNG:66, :104; G036:234 | Expected AC-11 — **GA-05**, ĐO & GHI | Mở (thêm "cụm ảnh" từ rà chéo CR-CUM-ANH) |
| Q-09 | Không chặn | Tin gần nhất đang "Đang gửi" / "Gửi thất bại": tiền tố, nhãn gì? | G003:460 (mục §10D); G003:333-335 | Case bổ sung — ĐO & GHI | Mở |
| Q-10 | Không chặn | Nội dung tin trả lời trên danh sách: chỉ phần trả lời hay kèm trích dẫn? | ZNG:65 | Expected AC-09 phần nội dung — ĐO & GHI | Mở |
| Q-11 | Không chặn | Nguyên văn thông báo hệ thống (đổi tên nhóm, thêm thành viên, rời nhóm) | ZNG:72, :115; G008:185, :192 | Expected AC-22 — ĐO & GHI | Mở |
| Q-12 | Không chặn | Tin / trạng thái thu hồi từ app Zalo về Gopany theo cơ chế nào, mất bao lâu? | ZNG:61, :70; G006:27 | Cách dựng và thời điểm AC-03/04/15/17/18/19/20 — **GA-06** | Mở |
| Q-13 | Không chặn | Mã yêu cầu và version chính thức; có design không? | ZNG:5, :133-134 | Frontmatter, dẫn chiếu | Mở |

**Q chặn: 3** (Q-01, Q-02, Q-03); không chặn: 10. Không có Q mới so với bản cũ; hai Q (Q-06, Q-08) được mở rộng phạm vi.

## 6. Giả định đề xuất (GA — chờ Hồng duyệt)

| GA | Giả định | Dùng cho | Căn cứ | Q liên quan |
|---|---|---|---|---|
| GA-01 | "Mobile" = **app Gopany Android/iOS**; web **mọi** chiều rộng (kể cả < 880 px) dùng quy tắc desktop (BR-15, không mốc 20). Case mobile viết theo BR-16 / BR-21 / AC-24 với nền tảng "Mobile (app)". Chỉ 1-2 case "web hẹp" ghi `Chờ Q-02` | AC-23/24/25, BR-15/16/17 | G032:148 nêu Gopany có Web · Android · iOS (G032:33); ZRP:83,98 và ZBL:29 ("Zalo Chat web desktop") không nêu mốc 20 | Q-02 (chặn trục nền tảng → dùng GA thay vì Chờ hàng loạt) |
| GA-02 | Tin nhân sự gửi bằng TK B, xem trong hội thoại nhóm thuộc TK A = **tin nhận**: tiền tố là tên hiển thị của B theo liên hệ của A (không phải tên nhân sự) | 1 case nhóm B (BR-01, BR-05) | Đọc BR-01 "phía gửi theo tài khoản của hội thoại" | Q-04 |
| GA-03 | Đếm 20 ký tự theo ký tự hiển thị: chữ có dấu = 1, khoảng trắng và dấu câu **có tính**, emoji = 1; `…` là một ký tự U+2026 không tính vào mốc | Case biên AC-24, BR-16 | Tiền lệ tài liệu cùng run: ZTN:83 ("tính cả khoảng trắng và dấu câu, một chữ có dấu tính là một ký tự"), chưa phải xác nhận của chính tài liệu này | Q-05 |
| GA-04 | Icon đính kèm: một icon chung bất kỳ, case không kiểm hình dạng, chỉ kiểm có icon **trước** tên file; file không tên → chỉ `[Tệp]`, không icon (đúng chữ ZNG:85 "hiển thị `[Tệp]`"); tên file hiển thị đủ phần mở rộng như dữ liệu | AC-12/13, BR-09/10/22 | ZNG:85; không có design | Q-07 |
| GA-05 | Chỉ khẳng định nhãn `[Hình ảnh]`, `[Sticker]` (BR-08); loại tin khác (video, danh thiếp, link, bình chọn, cụm ảnh…) **ĐO & GHI**, không khẳng định nhãn | AC-11 | ZNG:66, :104 | Q-08 |
| GA-06 | Tin / thu hồi từ app Zalo dựng bằng **app Zalo thật** của tài khoản liên kết (tài khoản test); đồng bộ theo cơ chế realtime hiện có; Expected chờ tối đa T_wait (đề xuất 30 giây, **ĐO & GHI**, không phải SLA) | AC-03/04/15/17/18/19/20 | ZNG:61, :70 "đồng bộ về"; G003:184 (thực thi qua hub-chat-zalo) | Q-12 |
| GA-07 | File đã thu hồi/xóa có tên hiển thị theo thứ tự `{Tên}: [Đã thu hồi] {icon}{tên file}` (nhãn đứng trước nội dung, icon ngay trước tên file) | BR-09 + BR-11, BR-28 | ZNG:82, :85, :121 | — (diễn giải AI, không cần BA nếu Hồng đồng ý) |

Q-01 và Q-03 chỉ chặn một nhóm AC nên **không** dùng GA: case viết đủ bước / dữ liệu, Expected ghi `Chờ Q-nn`, Note ghi "KHÔNG tính phủ" (brief §4). Q-01: expected viết theo chữ BR-03 `{Tên Zalo của tài khoản gửi}: {Nội dung}`, chỉ phần "nguồn của tên" là Chờ.

## 7. QA bổ sung dự kiến (nhóm B) và mục ĐO & GHI

- Tin dài bị tách nhiều phần (G003:85, G003:299 BR03c) → dòng hiện phần cuối với tiền tố nhân sự.
- Tên gợi nhớ tối đa 40 ký tự (G032 BR07) làm dữ liệu cho mốc 20 mobile; tên có dấu tổ hợp / emoji (GA-03).
- Tên file rất dài, có ký tự đặc biệt / unicode, tên file gồm khoảng trắng đầu cuối; tên rỗng vs thiếu trường (không hiện `null` / `undefined` — AC-13). Case bảo mật tên file mô tả bằng lời, không viết payload.
- Dòng tin nhắn ở tab "Chưa đọc", lọc theo tài khoản Zalo, bộ lọc "Cá nhân" mới (ZBL), danh sách khi chiều rộng thay đổi (BR-17). Kết quả tìm kiếm: chưa có nguồn nói dòng tin nhắn áp dụng → ĐO & GHI.
- Thu hồi liên tiếp hai tin gần nhất (dòng giữ nguyên tin hiển thị theo "logic hiện tại"); hai nhân sự / hai tab cùng xem cập nhật realtime.
- Hội thoại ẩn (G024), tài khoản Zalo ngắt kết nối (G003 BR10): dòng tin nhắn đúng khi hiện lại.
- Hội thoại nhóm vs cá nhân với nhân sự Admin / Staff (quyền xem khác nhau) cùng thấy cùng tên người gửi (BR-02).
- Rời nhóm "trong im lặng" không sinh thông báo hệ thống (G008:185, :192) → dòng không đổi (AC-22).

## 8. Ảnh hưởng chéo (rà chéo brief §3)

Đã grep `tailieu/` (cả `outline-2026-12-17/`) và `wiki/qa/test-cases/` (trừ danh sách cấm brief §5).

| # | Tài liệu / case | Dòng | Quan hệ với NGTF | Kết luận |
|---|---|---|---|---|
| 1 | Bản cũ NRDS | NRDS:41-129 = ZNG:41-129 | Cùng nội dung | Không có logic bị lật; phân tích cũ dùng lại được nguyên |
| 2 | G003 Chat | G003:458, :255 (tin gửi từ điện thoại không hiển thị tên); :186 (Staff thu hồi tin gửi từ điện thoại → hiện tên Staff đã thu hồi); :385, :650 (Web only, OOS08 Mobile app); :418 ("Tin nhắn cuối: Preview nội dung + thời gian tương đối"); :184-185 (thu hồi qua hub-chat-zalo, label `Đã thu hồi` / `Đã xóa`, giữ nội dung) | Nguồn của Q-01, Q-02; xác nhận nhãn thu hồi/xóa + giữ nội dung khớp BR-11 | **Vênh chưa giải quyết** (Q-01, Q-02). G003 §10B không có spec dòng tin nhắn hiện tại |
| 3 | G032 (1) | :135, :136, :142, :143, :148 (đã mở lại), :33 (Web · Android · iOS) | Q-03; BR-06 cập nhật realtime; :33 là căn cứ GA-01 | Vênh AC-08[1] (Q-03) |
| 4 | G036 | G036:234 (thanh ghim: `Tên người gửi: nội dung`, `[Hình ảnh]` · `[Nhãn dán]` · `[Tập tin]`; ghim tin của chính tài khoản → tên tài khoản) | Tiền lệ cho Q-01 (tên tài khoản); nhãn khác `[Sticker]` / `[Tệp]` của NGTF | Vênh nhãn → Q-08. Case `wiki/qa/features/G036/04-testcases.md:103` (trích dẫn `[Hình ảnh]`), `:187` (ghim ảnh) kiểm nhãn trong khung chat / thanh ghim, **không** động tới dòng tin nhắn danh sách → không bị ảnh hưởng |
| 5 | ZRP (Z01 responsive) | ZRP:92 (xem trước: truncate `…` cuối, một dòng, không che thời gian / badge), ZRP:119 BR-15, ZRP:93; ZRP:83, :98 (mốc 880 px, `< 880 px` chỉ hiển thị danh sách, không resize) | BR-17 / AC-25 phù hợp với quy tắc truncate chung; ZRP không nhắc mốc 20 ký tự hay mobile app | Không lật; nền tảng "mobile" vẫn mở (Q-02). Case rút gọn của NGTF và case ZRP:92/119 (Z01 chạy cùng run) có thể trùng chủ đề truncate → tránh nhân đôi ở case Z01 |
| 6 | ZXT (Z11 xem trước file) | ZXT:40, :196 | Nói rõ **dòng tin nhắn trên danh sách hội thoại giữ nguyên hành vi hiện tại** (không xem trước file) | Khớp ZNG:35 (không mở/tải file từ dòng tin nhắn); case phủ định "click dòng file chỉ mở hội thoại, không xem trước" thuộc NGTF |
| 7 | ZBL (Z05 bộ lọc) | ZBL:29 ("Zalo Chat web desktop"), ZBL:23, :62 | Bộ lọc "Cá nhân" mới + dropdown; AC-26 yêu cầu quy tắc mới áp dụng khi lọc, không đổi kết quả lọc / badge / thứ tự | Phụ thuộc nhẹ: thêm 1 case AC-26 chạy trên bộ lọc mới; ZBL:29 gợi ý web desktop → hỗ trợ GA-01 |
| 8 | ZKG (Z04 không gian) | ZKG:27, :82, :97 | Chiều rộng danh sách hội thoại "kế thừa logic hiện tại" | Không lật; chỉ ảnh hưởng chiều rộng khả dụng khi quan sát rút gọn |
| 9 | ZTN (Z06 nhóm chung) | ZTN:83, :59, :107, :121 | Cùng run, cùng mốc 20 ký tự; cách đếm tường minh | Cơ sở GA-03 (tiền lệ, chưa phải xác nhận) |
| 10 | `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md` | :64 [DTNH_26], :67, :69, :72, :73, :84 (quan sát "dòng K…" trong danh sách hội thoại sau đặt / đổi / gỡ tên gợi nhớ) | Case DTNH kiểm **tên hội thoại cá nhân** trên danh sách, không kiểm tiền tố trong dòng tin nhắn nhóm | Không lật. NGTF thêm một vị trí mới hiển thị tên gợi nhớ (tiền tố nhóm, BR-06 / AC-07); khi viết case, tránh trùng DTNH_26 |
| 11 | `NR-DOI-TEN-NHANH` (intake) | tham chiếu NRDS:72, :115 | Thông báo đổi tên nhóm trên danh sách "theo logic hiện tại" | Khớp BR-14 / AC-22 |
| 12 | `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md`; `NR11` (tailieu/[NR] [ZALO CHAT] Hiển thị người đã xem tin nhắn gửi đi v1.1) | NR-DA-XEM-TIN-GUI.md:47, :205 (khớp từ khoá, chưa mở đọc sâu); NR11 không có "danh sách hội thoại" | Cùng nhóm "tin gửi đi" nhưng NR11 không đụng danh sách hội thoại | Không phát hiện chồng chéo; chưa kiểm sâu hai dòng khớp |
| 13 | `wiki/qa/test-cases/CR-CUM-ANH.md` | :93, :123 (`[Hình ảnh]` trong trích dẫn) | Cụm ảnh là loại tin mới; không có nguồn nói dòng tin nhắn danh sách hiện nhãn gì | Mở rộng Q-08; case NGTF cụm ảnh = ĐO & GHI |
| 14 | G029 đếm chưa đọc | G029:72, :123 (badge ẩn khi 0, > 99 → `99+`) theo phân tích cũ | AC-25 / AC-26 không chồng badge | Chưa mở lại dòng; dùng khi viết case badge |
| 15 | G008 | G008:185, :192 | Rời nhóm im lặng không có thông báo → AC-22 | Dùng làm điều kiện dựng case |
| 16 | `wiki/qa/test-cases/*` (toàn bộ, trừ danh sách cấm) | grep `[Tệp]`, `[Hình ảnh]`, `[Đã thu hồi]`, "dòng tin nhắn", "tin nhắn cuối" | — | **Chưa có case nào kiểm dòng tin nhắn trên danh sách hội thoại** của NGTF. Không có case hiện có bị lật |

## 9. Ước lượng số case và chia part

Ước lượng thô theo AC / BR (planner chốt chi tiết): AC-01/02 ≈ 5 · AC-03/04 ≈ 4 · AC-05/06 ≈ 5 · AC-07 ≈ 5 · AC-08 ≈ 4 · AC-09/10 ≈ 6 · AC-11 ≈ 6 · AC-12/13 ≈ 8 · AC-14…20 ≈ 18 (ma trận nguồn gửi × thu hồi/xóa × loại tin, có file đã thu hồi) · AC-21 ≈ 3 · AC-22 ≈ 4 · AC-23 ≈ 4 · AC-24 ≈ 8 · AC-25 ≈ 6 · AC-26 ≈ 5 · Data Migration (BR-25…27) ≈ 5 · BR-01/BR-24 hiển thị item ≈ 6 · QA bổ sung (§7, Q-04/06/09) ≈ 8.

**Tổng ước lượng: ≈ 115-135 case** (vùng giữa ≈ 125; chưa nhân đôi theo nền tảng — chỉ AC-23 / 24 / 25 và vài case rút gọn có biến thể desktop / mobile).

**Cần chia part: có** (vượt trần ~55 case/part) → **3 part**, gợi ý theo cụm BR / AC:

| Part | Phạm vi | Ước lượng |
|---|---|---|
| NGTF-P1 | Người gửi theo nguồn: BR-00, BR-01…BR-07 / AC-01…AC-10 (Gopany, app Zalo, khách, thành viên nhóm, tên gợi nhớ, hai tài khoản, trả lời / chuyển tiếp) | ≈ 40-45 |
| NGTF-P2 | Nội dung và trạng thái: BR-08…BR-14, BR-22 / AC-11…AC-22, BR-28 (loại tin, file có / không tên, thu hồi/xóa mọi nguồn, tin tiếp theo, thông báo hệ thống) | ≈ 45-55 |
| NGTF-P3 | Hiển thị và hồi quy: BR-15…BR-21, BR-23, BR-24, BR-25…BR-27 / AC-23…AC-26 (desktop / mobile, rút gọn, một dòng, đã đọc / chưa đọc, lọc, Data Migration, QA bổ sung) | ≈ 35-40 |

Ngân sách case `Chờ Q-nn` dự kiến ≈ 15-20 (Q-01 ≈ 8-10, Q-03 ≈ 3-4, Q-02 web hẹp ≈ 1-2, còn lại ĐO & GHI) — dưới ngưỡng "Chờ hàng loạt".

## 10. Kết quả classify

```yaml
status: ok
featureId: "NR-NGUOI-GUI-TEN-FILE"
lane: normal
flags: [regression-scope, cross-service-e2e, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ mọi AC"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory]   # a11y tuỳ planner, không perf-smoke
suggestedSkills: [qa-test-design, qa-test-types, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Chỉ đổi hiển thị dòng tin nhắn trên danh sách hội thoại; 3 flag (regression-scope, cross-service-e2e, flaky-risk), không hard gate vì không đổi dữ liệu / phân quyền / contract đồng bộ. 3 Q chặn một phần (Q-01, Q-02, Q-03) xử lý bằng Chờ Q-nn và GA-01."
nextAction:
  - "ok → parent gọi qa-test-planner (Phase 2), chia 3 part NGTF-P1…P3"
  - "Hồng duyệt GA-01…GA-07; Q-01…Q-13 (cau-hoi-gui-BA.md 27/10/2026) vẫn chưa có trả lời"
```

## Lịch sử cập nhật

| Ngày | Ai | Thay đổi |
|---|---|---|
| 2026-12-17 | AI (qa-intake-classifier) | Tạo intake từ bản Outline 17/12: 29 mã BR (11 mã gán), 26 AC, lane normal, 13 Q (3 chặn, chưa Q nào được trả lời), 7 GA, ước 115-135 case / 3 part |

## Q bổ sung từ Phase 3 (18/12)

> Phát sinh khi viết test case (4 part, run OUTLINE-1712 đợt 3), gán mã chính thức ở bước gộp — nối tiếp Q-16 (Q-14…Q-16 do planner đặt ở `TP-NR-NGUOI-GUI-TEN-FILE` §8.1, chưa ghi vào intake). Case liên quan theo ID của **file case chính** `wiki/qa/test-cases/NR-NGUOI-GUI-TEN-FILE.md` (167 case sau review loop 0: nhóm A `[NGTF_001]`–`[NGTF_131]`, nhóm B `[NGTF_132]`–`[NGTF_167]`; bảng ID part → ID file chính và mã tạm: `wiki/qa/test-cases/_parts-NR-NGUOI-GUI-TEN-FILE/ID-MAP.md`). Mục này chỉ thêm, không sửa §1–§10. Không có GA mới. **Tổng Q sau Phase 3 = 21** (Q-01…Q-13 intake, Q-14…Q-16 TP, Q-17…Q-21 dưới đây); chặn cục bộ vẫn chỉ Q-01, Q-02 (một vế), Q-03 — 5 Q mới đều **không chặn**.

| Q | Mã tạm | Mức | Câu hỏi | Nguồn (dòng) | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-17 | Q-P1-01 | Không chặn | Tên gợi nhớ đặt / đổi trên **app Zalo** về Gopany lúc nào: chỉ khi Admin bấm "Đồng bộ ngay" hay có đồng bộ nền định kỳ? BR-06 chỉ ghi "kế thừa cơ chế và thời điểm đồng bộ hiện tại"; Q-12 chỉ hỏi tin / trạng thái thu hồi, không hỏi tên liên hệ | ZNG:64; G006:45 (đồng bộ thủ công "Đồng bộ ngay"); G006:345 (OOS04 chưa có webhook realtime) | `[NGTF_021]` (XS-6) — bước trước "Đồng bộ ngay" chỉ ghi Actual, khẳng định tiền tố đổi sau "Đồng bộ ngay"; không có case Chờ |
| Q-18 | Q-P2-01 | Không chặn | Tên file có khoảng trắng đầu / cuối, nhiều khoảng trắng liền nhau, chỉ có phần mở rộng (`.pdf`) hoặc không có phần mở rộng: dòng hiển thị nguyên văn dữ liệu hay chuẩn hóa? Tên chỉ có đuôi tính là "có tên" (icon + `.pdf`) hay `[Tệp]`? (mở rộng Q-07) | ZNG:67, :68, :85 | `[NGTF_146]`, `[NGTF_147]` (nhóm B, ĐO & GHI); không có case Chờ |
| Q-19 | Q-P2-02 | Không chặn | Theo logic hiện tại, nhân sự có được thu hồi tin do **nhân sự khác** gửi qua Gopany không ("tin nhắn do mình gửi từ web Gopany" — "mình" là nhân sự hay tài khoản Zalo)? Ảnh hưởng cách dựng case BR-12 "người thu hồi khác người gửi" | ZNG:70; G003:183 | `[NGTF_049]` — cách dựng; không được thì người thu hồi là U-ADM; Expected không đổi; không có case Chờ. Gửi Dev / BA |
| Q-20 | Q-P3-01 | Không chặn | Thành viên rời nhóm **trong im lặng**: phía tài khoản liên kết là **trưởng nhóm** có nhận thông báo không, dòng tin nhắn của nhóm có chuyển sang thông báo không? TP §4 (AC-22) ghi "rời im lặng → dòng không đổi" nhưng G008:185 nói khi rời im lặng "chỉ trưởng / phó nhóm biết" | ZNG:72, :115; G008:185, :192 | `[NGTF_148]` (nhóm B, ĐO & GHI); không có case Chờ. Gửi BA cùng Q-11 |
| Q-21 | Q-P4-01 | Không chặn | Quy tắc dòng tin nhắn mới có áp cho nơi hiển thị dòng tin nhắn ngoài danh sách chính không: dòng dưới tên hội thoại trong **kết quả tìm kiếm**, hội thoại của **tài khoản Ngắt kết nối**? Tài liệu chỉ nói "danh sách hội thoại" | ZNG:17, :81 | `[NGTF_152]`, `[NGTF_153]` (nhóm B, ĐO & GHI); không có case Chờ |

**Case `Chờ` sau Phase 3 (file chính):** 18, đều nhóm A — Q-01 ×14 (`[NGTF_007]`, `[NGTF_008]`, `[NGTF_009]`, `[NGTF_024]`, `[NGTF_029]`, `[NGTF_037]`, `[NGTF_043]`, `[NGTF_050]`, `[NGTF_052]`, `[NGTF_065]`, `[NGTF_087]`, `[NGTF_093]`, `[NGTF_094]`, `[NGTF_121]`), Q-02 ×2 (`[NGTF_109]`, `[NGTF_110]`), Q-03 ×2 (`[NGTF_022]`, `[NGTF_023]`). Ước intake §9 ≈ 15–20 — khớp.
