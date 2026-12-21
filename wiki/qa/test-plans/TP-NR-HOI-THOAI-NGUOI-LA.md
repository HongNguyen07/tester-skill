---
id: TP-NR-HOI-THOAI-NGUOI-LA
feature: NR-HOI-THOAI-NGUOI-LA   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-21
status: Draft          # Draft | Ready | Executing | Signed-off
lane: high-risk
caseCode: HTNL
sourcePrefix: ZNL:
---

# TP-NR-HOI-THOAI-NGUOI-LA: Test Plan — [Zalo Chat] Bổ sung hiển thị hội thoại với người lạ (N1, ZC-023)

> Phase 2 (qa-test-planner), run /qa-orchestrator OUTLINE-2112, dòng N1. Brief: `wiki/qa/features/OUTLINE-2112/_brief-orchestrator.md` (§5 quyết định Hồng đã chốt 21/12) + `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (§1, §3, §4, §5 CẤM, §6, §8).
> Nguồn AC/BR = `wiki/qa/intake/INTAKE-NR-HOI-THOAI-NGUOI-LA.md` (§2.1 ánh xạ mã ↔ dòng: **BR-01…BR-12 và AC-01…AC-26 theo mã tài liệu; BR-13…BR-16 do intake gán**; Q-01…Q-13 + Q-14, Q-15 bổ sung ở plan; GA-01…GA-11) + tài liệu gốc `tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung hiển thị hội thoại với người lạ.md` (ZC-023, Outline updatedAt 2026-12-21T05:50Z; trích `ZNL:<dòng>`; **BR-n ở dòng 43+n, AC-n ở dòng 76+n**). Không có ảnh đính kèm.
> **GA-01…GA-11 đã được Hồng duyệt 21/12** (brief OUTLINE-2112 §5.2) → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như khẳng định. Shift-left Phase 2–3 (brief §5.1): case phụ thuộc Q chặn viết đủ bước / dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ"; Q chặn toàn cục = 0 → không Chờ hàng loạt.
> Automation chưa cấu hình → chỉ design. Không có FEAT → không tick §4.4. Không nạp `qa-testcase-mobile`; case bảo mật mô tả bằng lời, **không payload**.

## 1. Scope

- **FEAT:** Không có FEAT spine — `NR-HOI-THOAI-NGUOI-LA (N1, ZC-023)`: bộ lọc **Người lạ** trong dropdown lọc danh sách hội thoại (web desktop) hiển thị hội thoại 1:1 với người **chưa kết bạn** với tài khoản Zalo liên kết (bảng điều kiện §3 `ZNL:31-38`), **server lọc toàn phạm vi truy cập trước khi phân trang** (BR-01), áp quyền / phân công / ẩn / Phân loại **theo từng user** (BR-03), và **tự cập nhật real time** khi Gopany ghi nhận đổi quan hệ (nguồn Hub / tự đối chiếu — §5 tài liệu), gồm hội thoại có trước khi triển khai (§7).
- **In scope (QA black-box):**
  - **Acceptance:** AC-01…AC-26 (mỗi nhánh `[n]`) + BR-01…BR-12 + BR-13 (bảng §3 a…f) + BR-14 (nguồn dữ liệu §5 a…e) + BR-15 (Data Migration §7 a…d) + BR-16 (phạm vi). Quy tắc có trong BR nhưng không có AC (BR-04 vế thao tác thất bại; BR-07 vế thu hồi quyền; BR-10 vế Hoàn tác; BR-14a vế thu hồi / từ chối từ bên ngoài; BR-15b vế mất kết nối trước khi có dữ liệu; BR-05 vế tin gửi từ app Zalo khi mất kết nối) → **nhóm A**, Trace ghi BR, Expected khẳng định đúng chữ tài liệu (Hồng chốt 20/11). Riêng BR-01 vế "không gọi Hub từng dòng" → nhóm B (chỉ đo được qua log mạng, "xác nhận Dev").
  - **System / E2E:** luồng nhiều bước stateful (nhắn → xác định quan hệ → mời / chấp nhận / xóa bạn → vào / rời Người lạ; mất kết nối → kết nối lại; liên kết lại → khôi phục).
  - **cross-service-e2e (hard gate):** thao tác phía khách trên **app Zalo thật** / sự kiện **Hub** → server Gopany → FE web (real time, không reload); nhánh "Hub thiếu sự kiện → server tự đối chiếu".
  - **security-test (hard gate):** phạm vi theo quyền từng user (UI **và** API danh sách / tải thêm / đổi Phân loại); không lộ hội thoại ngoài quyền kể cả qua real time, tổng số, phân trang.
  - **Regression:** Tất cả / Chưa đọc / Cá nhân / Nhóm (Z05), tìm kiếm, ghim, ẩn / xóa lịch sử, phân công, thông báo, khôi phục G010. **Exploratory**, **a11y (nhẹ)**, **perf-smoke (không ngưỡng)**.
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `ZNL:24-25`, chỉ viết case **phủ định**, không viết case chức năng):** OOS-01 hội thoại với tài khoản **Zalo OA** (chỉ kiểm "không hiển thị" ở Người lạ — BR-02 / AC-10) · OOS-02 **tìm kiếm giới hạn trong kết quả Người lạ** (tìm kiếm vẫn toàn cục — BR-10 / AC-16).
- **Giữ nguyên (hồi quy):** nghiệp vụ ẩn / xóa lịch sử / ghim / thông báo / phân công / khôi phục G010 ("nghiệp vụ hiện tại" = hành vi bản build, GA-09).
- **Không kiểm:** mục con OA, số chưa đọc riêng ở Người lạ, điều kiện "Gửi Gopany" của logic cũ `TD0929` (GA-01: ZNL thay logic cũ, chưa có trong ZNL).

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-26 mỗi AC ≥ 1 case (mỗi nhánh `[n]` ≥ 1 case); BR-13 a…f, BR-14 a…e, BR-15 a…d mỗi dòng ≥ 1 case; BR không có AC → nhóm A |
| System / E2E | ✅ | Đổi quan hệ liên tiếp, mất / nối kết nối Z4, liên kết lại Z7, hai tab / hai user song song; **2 phiên song song** + quan sát đồng thời (GA-03) |
| **cross-service-e2e** | ✅ (**hard gate**) | App Zalo (khách / chủ Z1) ↔ Hub ↔ server ↔ FE: AC-02, 05[2], 06[2], 19, 22, 23, 24, 26. Nhánh có sự kiện vs thiếu sự kiện (Q-02). Thiếu hook / TK thật → `Blocked môi trường` (GA-02) |
| **Security-test** | ✅ (**hard gate**) | Decision table **user × TK × người phụ trách × ẩn × thẻ** (§3.1, §3.6); UI + API (danh sách, tải thêm trang 2, đổi Phân loại sang TK ngoài quyền, mở hội thoại ngoài quyền — mô tả bằng lời); **real time không lộ dòng ngoài quyền**; tổng số / trạng thái trống không đếm hội thoại ngoài quyền; đổi quyền / phân công / chia sẻ TK **giữa chừng**. Phân bổ P2 (chính) + P3 (phân trang) + P4 (real time) |
| Regression | ✅ | Tất cả, Cá nhân, Nhóm, Chưa đọc (Z05); ghim, ẩn, xóa lịch sử, tìm kiếm, phân công, G010. Ứng viên automation (chưa chạy): bộ lọc + quan hệ + quyền |
| Exploratory | ✅ | Charter (cờ `flaky-risk`): đổi quan hệ nhanh liên tiếp, hai user cùng lúc, kết nối chập chờn, tải thêm lúc dòng mới vào, nhiều tab. ≤ 3 case nhóm B ở P4 |
| Accessibility (a11y) | ✅ (nhẹ) | Trạng thái trống "Chưa có hội thoại với người lạ", dòng đang chọn xuất hiện lại, focus bàn phím khi dòng thêm / bỏ. Nhóm B, 2–3 case, chỉ đo được (P3) |
| Perf-smoke | ✅ (không ngưỡng) | BR-01 lọc toàn phạm vi trước phân trang: Z9 (300 hội thoại) — ghi thời gian mở bộ lọc / tải thêm / đổi Phân loại, **không khẳng định ngưỡng** (Q-13). 1–2 case nhóm B ở P3 |

**Chiến lược thiết kế (cho writer):** (1) **state-transition** cho quan hệ (chưa bạn → lời mời chờ → bạn → xóa bạn → …; thao tác thất bại giữ trạng thái) — mỗi cạnh ≥ 1 case; (2) **decision table** §3 × quyền × ẩn × Phân loại (§3.6 bảng tra) — mỗi ô ≥ 1 case; (3) biên phân trang: 20 / 21 (GA-06); (4) mỗi AC → case trên **seed cụ thể §3** (không dựng dữ liệu mới); (5) **cặp đối chứng** cho mọi quy tắc loại (hội thoại bị loại luôn có hội thoại "control" cùng điều kiện nhưng được hiển thị); (6) security: luôn kiểm **kết quả + tổng số + hành vi mở** cho cả user "được thấy" và "không được thấy" trong **cùng một bảng seed**; (7) không độn case.

## 3. Môi trường + dữ liệu

- **Env:** web CRM Zalo Chat `*.gopany.test` (không có `projectConfig.qa.environments`; brief §1), 1 trình duyệt đại diện, cửa sổ **≥ 1220 px** (GA-08, tránh ngưỡng responsive Z01); không kiểm mobile / app Zalo ngoài thao tác phía khách. Run chính: môi trường test của team. Local không áp dụng.
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua; bước E2E / a11y thiết kế để sau chuyển Playwright; security API mô tả bằng lời (không REST-assured / Karate). Evidence khi execute: ảnh danh sách Người lạ (mục lọc + Phân loại + user đăng nhập), **video / ảnh hai cửa sổ cạnh nhau có đồng hồ** cho case real time, ảnh khung chat.
- **Kích thước trang:** 20 hội thoại / trang (GA-06; Q-08). Nếu môi trường khác 20 → chỉnh seed Z6 / Z9 (N = page size + 1) và ghi Note.
- **Cách đo real time (GA-03):** quan sát **đồng thời không tải lại trang** (hai cửa sổ cạnh nhau hoặc quay màn hình có đồng hồ), ghi thời gian thực vào Note, **không khẳng định số giây**; chỉ vế "thời gian tối đa tự đối chiếu" `Chờ Q-03`.
- **Tenant:** `multi-tenant-isolation` không tính flag (intake); phạm vi theo **user + cặp (khách × TK liên kết)** (BR-03). Mọi tên người / SĐT là **dữ liệu giả** (SĐT dạng 09001000xx), không dùng dữ liệu khách thật.
- **Dựng điều kiện khó (GA-02, Q-04):** điều kiện không gây được bằng thao tác thường (chưa từng xác định quan hệ; tra cứu lỗi tạm thời; khách bị xóa; kết quả đối chiếu đến muộn / lặp; thao tác chấp nhận / xóa bạn **thất bại**; hai thứ tự hoàn tất khôi phục ↔ xác định quan hệ; dữ liệu có trước khi triển khai + job xử lý) → **Dev cung cấp hook / seeder**; không có → `Blocked môi trường` (viết đủ bước, ghi điều kiện cần), **không** đánh `Chờ`.
- **Quy ước seed:** mỗi case ghi `Seed: <mã>` ở Pre-condition. Case **đổi state** (đổi quan hệ, ẩn, gán, đổi quyền, ngắt kết nối) **tự dựng + tự khôi phục** (brief §8) và ghi Postcondition. Tên hiển thị trong Expected dùng đúng tên §3.3–3.5, **không placeholder**.
- **Quy ước "thời điểm tin":** `HH:MM` = hôm trước ngày chạy (seeder gán đúng phút; **mọi giá trị duy nhất, không trùng** để thứ tự tính được). Khách động (§3.4) dùng **thứ tự gửi** thay vì giờ thật.

### 3.1 Người dùng (quyền theo GA-07; An / Bình / Cường / Dũng là nhân sự)

| Mã | Họ tên | Vai | Tài khoản Zalo được chia sẻ | Phạm vi xem hội thoại | Dùng cho |
|---|---|---|---|---|---|
| **ADM** | Quản trị Htnl | Admin / chủ workspace | Z1…Z9 (xem **mọi** hội thoại) | Mọi hội thoại của Z1…Z9 | Mọi case không cần quyền hạn chế; đối chiếu "đủ" ở security |
| **An** | Trần Văn An | Nhân sự | Z1, Z2, Z3 | **Chỉ hội thoại gán cho An**; **không** có quyền "xem chưa gán" | AC-14, 15; security |
| **Bình** | Lê Thị Bình | Nhân sự | Z1, Z2, Z3 | Gán cho Bình **+ hội thoại chưa gán** (có quyền xem chưa gán) | AC-14, 15; security |
| **Cường** | Võ Minh Cường | Nhân sự | **Z2, Z6** (không có Z1, Z3) | Chỉ gán cho Cường; không xem chưa gán | **AC-25** (21 hội thoại Z6); security (không có Z1 / Z3) |
| **Dũng** | Đinh Công Dũng | Nhân sự | **Z6** | Chỉ gán cho Dũng; không xem chưa gán | **AC-08** (≥ 21 người lạ Z6); security |

(GA-07 gốc nêu 1 Admin + 2 nhân sự; Cường, Dũng là **bổ sung seed** để dựng AC-25 / AC-08 / security phạm vi TK — không đổi GA.) **AC-14** cần "An và Bình đều có quyền xem cùng một hội thoại": **tạm cấp** An quyền "xem chưa gán" rồi **khôi phục** sau case (ràng buộc dựng seed; Q-14). Ghim (AC-13): thực hiện ở bước chuẩn bị **cho từng user được kiểm** (Q-15). **Q-15 có căn cứ tạm (đồng bộ 21/12 sau Phase 3):** `tailieu/G009 - Tính năng bổ sung Chat.md:248` (BR19 [CHANGED v1.12]: ghim là cài đặt **per-user**, tối đa 5 hội thoại / user, A ghim / bỏ ghim không ảnh hưởng người khác) + `tailieu/G024 - Thao tác hội thoại (Ẩn, Xoá lịch sử, Báo xấu) (1).md:148` (BR11: ẩn hội thoại đang ghim → tự bỏ ghim; Hoàn tác khôi phục cả ẩn lẫn ghim) → seed "ADM, Bình ghim H22, H23" khớp per-user; mỗi user ≤ 2 ghim cùng lúc, không chạm giới hạn 5. **Vẫn cần BA xác nhận áp cho Người lạ.**

### 3.2 Tài khoản Zalo liên kết (workspace WS-HTNL)

| Mã | Tên TK | SĐT | Trạng thái | Chia sẻ | Dùng cho |
|---|---|---|---|---|---|
| **Z1** | Shop Hoa Mai | 0900100001 | Hoạt động | An, Bình | **Hội thoại tĩnh** (§3.3): điều kiện §3, quyền, ghim, thẻ VIP |
| **Z2** | Shop Lá Cẩm | 0900100002 | Hoạt động | An, Bình, Cường | Hội thoại tĩnh: một khách hai TK (AC-09), thẻ Mới (AC-12) |
| **Z3** | Zalo Thử Động | 0900100003 | Hoạt động | An, Bình | **Khách động** (§3.4) — thao tác phía khách trên app Zalo thật |
| **Z4** | Zalo Mất Kết Nối | 0900100004 | Hoạt động, **case ngắt / nối** | Admin | AC-19, BR-05 / 06 vế mất kết nối; tự ngắt rồi nối lại sau case (dựng "mất kết nối" bằng "Ngắt kết nối" trên Gopany — GA-02; Q-16) |
| **Z5** | Zalo Mới Liên Kết | 0900100005 | **Chưa liên kết lúc bắt đầu** | Admin | AC-21: liên kết trong case (cần QR TK thật; thiếu → `Blocked môi trường`) |
| **Z6** | Zalo Phân Trang | 0900100006 | Hoạt động (seeder) | Cường, Dũng | AC-25 (Cường), AC-08 (Dũng), phân trang security |
| **Z7** | Zalo Liên Kết Lại | 0900100007 | Hoạt động | Admin | AC-26: xóa liên kết rồi liên kết lại đúng TK (G010); cần QR TK thật |
| **Z8** | Zalo Dữ Liệu Cũ | 0900100008 | Hoạt động (seeder, dữ liệu **trước** khi bật tính năng) | Admin | AC-20 / BR-15a: hội thoại cũ + job xử lý dữ liệu cũ |
| **Z9** | Zalo Khối Lượng | 0900100009 | Hoạt động (seeder) | Admin | Perf-smoke: 300 hội thoại 1:1 = 285 bạn + **15 người lạ** (rải đều) |

**Mọi Expected của ADM dùng Phân loại TK được ghi rõ** (không dùng "không Phân loại", vì Z3 / Z8 / Z9 tích lũy nhiều dòng). Nếu Phân loại không cho chọn đồng thời nhiều TK, ghép kết quả theo từng TK (GA-11: AND giữa TK × thẻ).

### 3.3 Hội thoại tĩnh Z1, Z2, Z6 — đáp án "thuộc Người lạ?" của **từng hội thoại**

> **Quan hệ** = quan hệ Gopany đã ghi nhận giữa TK liên kết và khách. Cột **Người lạ?** = hội thoại có thuộc bộ lọc Người lạ (đối với user có quyền xem) hay không, căn cứ §3 tài liệu / BR. "Ai thấy" = user thấy dòng ở Người lạ khi **chọn Phân loại đúng TK**. Mọi hội thoại ghi "—" ở Phụ trách là **chưa gán**. Dòng ghi `[seeder]` / `[hook]` cần Dev dựng (Q-04). Không hội thoại tĩnh nào chứa từ khoá "Lan" hoặc "Mai" (dùng cho khách động).

**Z1 "Shop Hoa Mai"** (chia sẻ An, Bình; Cường / Dũng không có Z1)

| ID | Khách | Quan hệ Gopany đã ghi nhận | Phụ trách | Tin gần nhất | Thẻ / ghim / ẩn | **Người lạ?** | Ai thấy | Căn cứ |
|---|---|---|---|---|---|---|---|---|
| H01 | Phan Thị Lụa | Chưa kết bạn; khách nhắn đến, chưa ai trả lời | — | 10:50 | | **CÓ** | ADM, Bình | §3 dòng 1 (BR-13a), BR-05 |
| H02 | Võ Thanh Hương | Chưa kết bạn; **chỉ Z1 đã gửi tin**, khách chưa phản hồi | An | 10:30 | | **CÓ** | ADM, An | §3 dòng 1 vế "chỉ Z đã gửi" (BR-13a), BR-05 |
| H03 | Đỗ Minh Tuấn | Chưa kết bạn; hai chiều, **nhân sự đã trả lời** | Bình | 10:20 | | **CÓ** | ADM, Bình | AC-03, BR-05 (đã trả lời vẫn thuộc) |
| H04 | Bùi Quang Huy | **Lời mời do Z1 gửi, đang chờ** | — | 10:10 | | **CÓ** | ADM, Bình | §3 dòng 2 (BR-13b) |
| H05 | Hồ Ngọc Diệp | **Lời mời do khách gửi, đang chờ** | An | 09:50 | | **CÓ** | ADM, An | §3 dòng 2 |
| H06 | Lý Gia Bảo | Z1 đã gửi lời mời rồi **thu hồi** (hai bên chưa bạn) | — | 09:40 | | **CÓ** | ADM, Bình | §3 dòng 2 vế thu hồi |
| H07 | Châu Mỹ Linh | Khách gửi lời mời, Z1 đã **từ chối** | Bình | 09:30 | | **CÓ** | ADM, Bình | §3 dòng 2 vế từ chối |
| H08 | Đặng Văn Khoa | Từng là bạn, **đã xóa bạn** (đã ghi nhận); tin cuối gửi lúc còn là bạn | An | 09:00 | | **CÓ** | ADM, An | §3 dòng 4 (BR-13d) |
| H09 | Ngô Bích Hạnh | Chưa kết bạn | An | 08:50 | **An đã ẩn** (Bình / ADM chưa ẩn) | **CÓ với ADM; KHÔNG với An** (đã ẩn) | ADM | BR-03 (trạng thái ẩn theo user), AC-14 |
| H33 | Hoàng Văn Phúc | Chưa kết bạn | — | 08:40 | thẻ **VIP** | **CÓ** | ADM, Bình | AC-12 "H1" |
| H23 | Trịnh Văn Nam | Chưa kết bạn | — | 07:00 | **GHIM** (ADM, Bình) | **CÓ** — đứng **nhóm ghim, trước** mọi dòng chưa ghim | ADM, Bình | AC-13, BR-09 |
| H20 | Trần Gia Hân | **Đã kết bạn** | — | 11:00 | | **KHÔNG** | — | §3 dòng 3 (BR-13c) |
| H21 | Lê Bảo Châu | Đã kết bạn | An | 10:55 | thẻ VIP | **KHÔNG** (đối chứng VIP) | — | BR-13c, AC-12[2] |
| H22 | Phạm Thu Hằng | Đã kết bạn | — | 08:00 | **GHIM** (ADM, Bình) | **KHÔNG** (đối chứng ghim) | — | AC-13 "bạn của Z1" |
| H34 | Trần Thị Mai | Đã kết bạn | — | 08:20 | | **KHÔNG** | — | AC-16 (mở từ tìm kiếm, không vào danh sách); **chạy bằng Bình** (ADM tìm "Mai" còn thấy "Mai Cũ" ở Z8) |
| H32 | Dương Thị Kim Chi | Đã kết bạn **Z1** | — | 08:30 | | **KHÔNG** (Z1–Kim Chi); Z2–Kim Chi xem K01 | — | AC-09 |
| H24 | Gopany Shop OA | **Tài khoản OA** | — | 10:45 | | **KHÔNG** | — | BR-02, OOS-01, AC-10 |
| H25 | Nhóm Khách Hàng Z1 | **Nhóm** | — | 10:40 | | **KHÔNG** | — | BR-02, AC-10 |
| H26 | My Documents Z1 | **My Documents** | — | 10:35 | | **KHÔNG** | — | BR-02, AC-10 |
| H27 | (nháp "Nông Văn Phúc", **SĐT 0900100027** — seeder cấp, bổ sung 21/12 theo Q-22; case ghi SĐT thực tế vào Data) | Chưa gửi tin → **chưa tạo hội thoại** | — | — | nháp | **KHÔNG có dòng** | — | BR-02, AC-10 |
| H28 | Lương Thị Hoa | **Chỉ lời mời kèm lời chào**, chưa tạo hội thoại | — | — | | **KHÔNG có dòng** | — | BR-02, AC-10 |
| H29 | Mạc Thị Sương | Gopany ghi nhận **tài khoản khách đã bị xóa** `[seeder]` | — | 06:30 | | **KHÔNG** | — | §3 dòng 6 (BR-13f), AC-11[2] |
| H30 | Tạ Quốc Việt | **Chưa từng xác định quan hệ** `[hook]` | — | 06:20 | | **KHÔNG** (tạm; vẫn ở Tất cả) | — | §3 dòng 5 (BR-13e), AC-22 |
| H31 | Kim Ngân | Có tên trong **danh bạ đã lưu** nhưng **chưa có quan hệ xác nhận** `[hook]` | — | 06:10 | | **KHÔNG** (tạm; vẫn ở Tất cả) | — | BR-14c ("tên trong danh bạ chưa đủ xác nhận bạn bè") |

**Z2 "Shop Lá Cẩm"** (chia sẻ An, Bình, Cường)

| ID | Khách | Quan hệ | Phụ trách | Tin gần nhất | Thẻ | **Người lạ?** | Ai thấy | Căn cứ |
|---|---|---|---|---|---|---|---|---|
| K01 | Dương Thị Kim Chi | **Chưa kết bạn Z2** (đã bạn Z1 — H32) | — | 10:25 | | **CÓ** — chỉ cặp Z2–Kim Chi | ADM, Bình | AC-09 (BR-03: xét riêng từng cặp) |
| K02 | Ông Văn Thắng | Chưa kết bạn | Bình | 10:15 | | **CÓ** | ADM, Bình | BR-13a; security: An / Cường không thấy |
| K03 | Quách Thị Xuân | Đã kết bạn | An | 10:05 | | **KHÔNG** | — | BR-13c |
| K04 | Tống Văn Lực | Chưa kết bạn | An | 09:45 | | **CÓ** | ADM, An | BR-13a; security: Bình không thấy |
| K05 | Ngô Thị Quyên | Chưa kết bạn | — | 09:35 | thẻ **Mới** | **CÓ** | ADM, Bình | AC-12 "H2" |

**Z6 "Zalo Phân Trang"** (seeder; Cường, Dũng; không có người lạ nào khác ngoài liệt kê)

| ID | Khách | Quan hệ | Phụ trách | Tin gần nhất | **Người lạ?** | Ai thấy |
|---|---|---|---|---|---|---|
| CG01…CG20 | "Khách Cường 01…20" | **Đã kết bạn** | Cường | 11:20, 11:19, … 11:01 (CGnn = 11:21 − nn) | **KHÔNG** (20 bạn mới nhất) | — |
| CG21 | Lâm Thế Vinh | **Chưa kết bạn** | Cường | 05:00 | **CÓ** — hội thoại **thứ 21** trong Tất cả của Cường | ADM, Cường |
| DG01…DG21 | "Khách Dũng 01…21" | **Chưa kết bạn** | Dũng | 04:59, 04:58, … 04:39 (DGnn = 05:00 − nn) | **CÓ** (21 người lạ → trang 1 = DG01…DG20, trang 2 = DG21) | ADM, Dũng |
| LD | Mạch Thị Thơm | Đã kết bạn | Dũng | 03:00 (cũ nhất) | **KHÔNG** lúc đầu; sau xóa bạn: **CÓ**, xếp **sau DG21** | Dũng, ADM (sau xóa bạn) |

**Z9 (perf):** 300 hội thoại 1:1 Z9, 285 bạn + 15 người lạ (vị trí thứ 7, 27, 47, … trong Tất cả); chưa gán; chỉ ADM thấy.

### 3.4 Khách động (Z3 trừ khi ghi khác) — tài khoản Zalo **thật**, thao tác phía khách trên app Zalo

> Mỗi khách dùng cho **một nhóm AC** (không dùng chéo, để "các tình huống độc lập" `ZNL:73` không dính state của nhau). "Hội thoại một lần" = không xóa được hội thoại sau khi tạo → dùng đúng 1 lần trong run, có **khách dự phòng** (tên + "2", vd Lan A2). Tên khách chứa "Lan" / "Mai" chỉ ở bảng này và H34. Để có danh sách đơn (AC-05, 07, 18, 06), gắn **thẻ cô lập `CL-<chữ>`** cho đúng khách đó rồi Phân loại Z3 + thẻ.

| Khách | AC / BR | Trạng thái đầu (PC) | Thao tác của case | Khôi phục |
|---|---|---|---|---|
| **Lan A** | AC-01 | Chưa bạn Z3, **chưa có hội thoại** (một lần) | Tìm Lan A → mở nháp → gửi lần 1 thất bại (ngắt mạng / ngắt TK) → gửi lại thành công → thoát tìm kiếm | Không khôi phục (dùng Lan A2 lần sau) |
| **Lan B** | AC-02[1] | Chưa bạn, chưa hội thoại (một lần) | Lan B nhắn cho Z3 | — (Lan B2) |
| **Lan C** | AC-02[2] | Chưa bạn, chưa hội thoại (một lần) | Chủ Z3 nhắn trước cho Lan C **từ app Zalo** | — (Lan C2) |
| **Lan D** | AC-03, AC-04[1], [2] | Chưa bạn, có hội thoại, **tin chưa đọc 1** | AC-03: mở đọc, gửi trả lời · AC-04[1]: Z3 gửi mời rồi thu hồi · [2]: Lan D gửi mời, Z3 từ chối | Về "chưa bạn, không lời mời" (thu hồi / từ chối) |
| **Lan E** | AC-05[1] | Chưa bạn, **lời mời của Lan E đang chờ**, thẻ `CL-E`, là dòng duy nhất (Z3 + `CL-E`), user đang mở, có nháp + tệp | User **chấp nhận** trên Gopany | Z3 **xóa bạn** Lan E (về Người lạ), gửi lại lời mời |
| **Lan F** | AC-05[2] | Chưa bạn; **Z3 đã gửi lời mời cho Lan F, đang chờ** (khác Lan E: lời mời do Z3 gửi, không phải do khách gửi — sửa 21/12 theo [HTNL_015]); thẻ `CL-F`, là dòng duy nhất, user đang mở, có nháp + tệp | **Lan F chấp nhận trên Zalo** (Hub gửi sự kiện) | Z3 xóa bạn, mời lại |
| **Lan C2** (cặp **Z4**–Lan C2) | BR-05 vế gửi từ app Zalo khi mất kết nối ([HTNL_010]) | **Bổ sung 21/12:** Lan C2 **chưa bạn Z4, chưa có hội thoại với Z4** (một lần; cặp Z4–Lan C2 khác cặp Z3–Lan C2 nên không tiêu khách dự phòng của AC-02[2]) | Ngắt kết nối Z4 → chủ Z4 nhắn Lan C2 từ app Zalo → Gopany chưa đồng bộ → nối lại Z4 | Không khôi phục (dự phòng Lan C3) |
| **Lan G** | AC-06[1] | Là **bạn** Z3; thẻ `CL-6`; cùng 2 người lạ phụ **"Kiều Văn Hùng"** (X10) và **"Thái Thị Hồng"** (X08) thẻ `CL-6`. Thứ tự gửi tin: X08 → Lan G → X10 (tương ứng 8h / 9h / 10h) | Z3 **xóa bạn** Lan G trên Gopany | Kết bạn lại (mời + chấp nhận) |
| **Lan H** | AC-06[2] | Như Lan G (thẻ `CL-6`, dùng độc lập) | **Lan H xóa bạn trên Zalo**, Gopany nhận sự kiện (**Chờ Q-02**: đối phương xóa bạn) | Kết bạn lại |
| **Lan I** | AC-07 | Là **bạn** Z3; ADM mở Lan I từ Tất cả rồi chọn Người lạ (đã tải hết) | Xóa bạn Lan I **từ đầu hội thoại** | Kết bạn lại |
| **Lan J** | AC-14 | Chưa bạn; có hội thoại; **tạm cấp An quyền xem chưa gán** (Q-14); Lan J chưa gán | [1] An ẩn · [2] An tìm, mở lại, thoát; tin mới từ Lan J · [3] An xóa lịch sử | Bỏ ẩn; thu hồi quyền tạm của An; (xóa lịch sử không khôi phục → khách dự phòng Lan J2) |
| **Lan K** | AC-15 | Chưa bạn; có hội thoại; **chưa gán** | [1] An, Bình mở Người lạ · [2] gán Lan K → An · [3] gỡ An | Về chưa gán |
| **Lan L** | AC-18 | Chưa bạn, **chưa gắn thẻ** `CL-L` (Z3 + `CL-L` → danh sách **trống**) | **Gắn thẻ `CL-L` cho Lan L** → dòng đầu tiên | Gỡ thẻ |
| **Lan M** | AC-19 | **Z4**: lời mời của Z4 gửi Lan M đang chờ (thẻ `CL-M`) | Ngắt kết nối Z4 → Lan M **chấp nhận trên Zalo** → nối lại Z4 | Z4 xóa bạn Lan M, mời lại, nối Z4 |
| **Lan N** | AC-23 | Là bạn Z3, đã có hội thoại, Z3 đang kết nối | Lan N **xóa bạn từ điện thoại**; Hub **không** gửi sự kiện (`[hook]`; **Chờ Q-02 + Q-03**) | Kết bạn lại |
| **Lan O** | AC-24 | Vừa kết bạn Z3 (đã xác nhận) | Kết quả đối chiếu cũ "chưa bạn" về muộn; Hub đồng bộ lại `[hook]` → **Blocked** | — |
| **Lan P** | AC-22 | Z3 nhận tin Lan P nhưng **chưa từng xác định quan hệ** `[hook]` | Server tự xác định → vào Người lạ | **Blocked** nếu không có hook |
| **Lan R** | AC-11 | Là người lạ Z3, thẻ `CL-R` | [1] tra cứu Lan R lỗi tạm thời `[hook]` · [2] Gopany xác nhận TK Lan R bị xóa `[seeder]` | **Blocked** nếu không có hook |
| **Lan Q** + "Khách Mới Z7" | AC-26 | **Z7** đã xóa liên kết (có lịch sử Lan Q, chưa bạn); khách mới nhắn trong lúc liên kết lại | Liên kết lại Z7; thử **hai thứ tự** hoàn tất (khôi phục lịch sử ↔ xác định quan hệ) `[hook]` | **Blocked** nếu thiếu QR / hook |
| **Lan Cũ**, **Mai Cũ** | AC-20 | **Z8**: dữ liệu cũ trước khi bật tính năng: Lan Cũ chưa bạn, Mai Cũ đã bạn; không tin mới; có thẻ, ghim, phân công, chưa đọc | Job xử lý dữ liệu cũ chạy xong `[hook]` | **Blocked** nếu không có dữ liệu cũ / job |
| **Lan Z5** + "Bạn Z5" | AC-21 | **Z5** vừa liên kết: 1 hội thoại khách chưa bạn + 1 hội thoại bạn bè | Hai hội thoại sẵn sàng, quan hệ xác định | **Blocked** nếu thiếu QR |

**Seed dùng thêm / đổi tạm ở Phase 3 (đồng bộ 21/12 — bắt buộc khôi phục, chi tiết ở file case mục "Thứ tự chạy / khôi phục seed"):**
- **Z6:** CG05 ([HTNL_066]), DG10 ([HTNL_067]), DG21 ([HTNL_068], [HTNL_073]), LD ([HTNL_064], [HTNL_065], [HTNL_069]) **đổi quan hệ tạm** (cặp Z6 – khách seeder) → khôi phục; **Dũng ghim LD** ([HTNL_069]), **ADM ghim tạm H04** ([HTNL_072]) → bỏ ghim ở bước cuối. **Q-04 — Dev trả lời trước khi chạy:** Z6 có thao tác bạn bè thật hay hook; [HTNL_067], [HTNL_068] chắc chắn cần hook "lời mời từ phía khách"; không có → `Blocked môi trường` ([HTNL_064]–[HTNL_069]).
- **VIP tạm cho H01** ([HTNL_078], [HTNL_122]) → **gỡ VIP** ở bước cuối (H01 dùng ở decision table [HTNL_024]–[HTNL_031], [HTNL_038]–[HTNL_042]). Người gắn thẻ ở AC-18 ([HTNL_080]) là **Bình**.
- **Hook đổi tạm hội thoại tĩnh H30 / H31 / H20 / H08 / H09** ([HTNL_085]–[HTNL_087], [HTNL_090], [HTNL_102]–[HTNL_104], [HTNL_126]) → **Dev đặt lại ở Postcondition sau mỗi case**, nếu không các case decision table / danh sách vênh §3.6. Chạy nhóm hook **sau** nhóm chỉ đọc. **Z7, Z8 đặt lại nhiều lần** (Z7 giữa [HTNL_106] và [HTNL_107]; Z8 trước mỗi lần job).
- **Log gọi Hub** cho [HTNL_119] (thiếu → NA).

**Chưa phủ vì thiếu seed (KHÔNG viết case; đề xuất seed nếu Hồng muốn phủ):**
- **BR-14a vế "cập nhật đúng cặp tài khoản"** (sự kiện đổi quan hệ cặp này không đổi cặp kia): cần **1 khách thật có hội thoại với 2 TK liên kết hoạt động** (nhắn cả Z3 và Z4) — hiện chỉ AC-09 ([HTNL_037], cặp tĩnh K01 / H32) phủ tĩnh → BR-14a **Phủ một phần**. **Seed đề xuất:** khách "Lan S" nhắn cả Z3 và Z4, chưa bạn cả hai; đổi quan hệ Z3–Lan S rồi xem Z4–Lan S không đổi (chưa được duyệt, không có trong §3.4 chính thức).
- **Hồi quy "Chưa đọc":** seed không cố định số chưa đọc của H01…H34 nên không tính được Expected → **không có case**; muốn phủ thì thêm seed số chưa đọc cố định cho 2–3 hội thoại.

### 3.5 Thứ tự / phân công dùng cho Expected

Thứ tự trong Người lạ: **ghim trước** (theo ghim hiện tại), còn lại **theo tin gần nhất giảm dần** (BR-09; thời điểm xóa bạn / xác định quan hệ / khôi phục **không** làm mới thời gian tin). Quyền xem: ADM thấy tất cả; An chỉ gán An (và không thấy hội thoại **mình đã ẩn**); Bình gán Bình + chưa gán; Cường / Dũng chỉ gán mình và **chỉ trong TK được chia sẻ**.

### 3.6 Bảng tra Expected — Người lạ của **dữ liệu tĩnh** theo user × Phân loại (thứ tự đúng)

| User · Phân loại | Danh sách Người lạ (theo thứ tự) | Số dòng | Căn cứ |
|---|---|---|---|
| ADM · **Z1** | **H23** (ghim) · H01 · H02 · H03 · H04 · H05 · H06 · H07 · H08 · H09 · H33 | 11 | H20, H21, H22, H24–H26, H29–H31, H32, H34 **không** có (đối chứng) |
| ADM · **Z2** | K01 · K02 · K04 · K05 | 4 | K03 (bạn) không có; AC-09: chỉ cặp Z2–Kim Chi |
| ADM · **Z1 + Z2** (nếu chọn đồng thời) | H23 · H01 · H02 · K01 · H03 · K02 · H04 · H05 · K04 · H06 · K05 · H07 · H08 · H09 · H33 | 15 | gộp thứ tự theo tin gần nhất |
| ADM · Z1 + thẻ **VIP** | H33 | 1 | H21 (VIP nhưng bạn) **không** có — AC-12[2] |
| ADM · Z2 + thẻ **Mới** | K05 | 1 | **Không có case riêng.** AC-12[1] chạy bằng Phân loại **riêng Z2** ([HTNL_038]: 4 dòng K01, K02, K04, K05, có H2 = K05, không H1 = H33) — sát chữ AC hơn; AC-12[2] "riêng VIP" chạy **Z1 + Z2 + VIP** ([HTNL_039], chỉ H33) |
| ADM · Z2 + thẻ **VIP** | **Trống** → "Chưa có hội thoại với người lạ" | 0 | AC-12[3] |
| ADM · **Z6** | CG21 · DG01 … DG19 (trang 1 = 20 dòng) · tải thêm: DG20 · DG21 | 22 | CG21 05:00 mới hơn DG01 04:59 |
| **An** · Z1 | H02 · H05 · H08 | 3 | H09 **ẩn** → không có; H01, H03, H04, H06, H07, H33, H23 ngoài quyền |
| **An** · Z2 | K04 | 1 | K01, K02, K05 ngoài quyền |
| **An** · Z1 + Z2 | H02 · H05 · K04 · H08 | 4 | |
| **Bình** · Z1 | H23 · H01 · H03 · H04 · H06 · H07 · H33 | 7 | H02, H05, H08, H09 là của An → không thấy |
| **Bình** · Z2 | K01 · K02 · K05 | 3 | K04 của An |
| **Bình** · Z1 + Z2 | H23 · H01 · K01 · H03 · K02 · H04 · H06 · K05 · H07 · H33 | 10 | |
| **Cường** · Z6 | CG21 | 1 | Tất cả của Cường: CG01…CG20 rồi CG21 (thứ 21) |
| **Cường** · Z2 | **Trống** | 0 | Z2 có chia sẻ nhưng không hội thoại nào gán Cường |
| **Cường** · Z1 / Z3 | **Không có TK trong Phân loại**; mọi truy cập trực tiếp → từ chối, không lộ dữ liệu | — | security |
| **Dũng** · Z6 | DG01 … DG20 (trang 1) · tải thêm: DG21 (khi LD là bạn); sau xóa bạn LD: trang 2 = DG21 · **LD** | 21 → 22 | AC-08 |

**BR-13 → seed (rà nhanh):** (a) H01, H02 · (b) H04, H05, H06, H07 · (c) H20 → không · (d) H08 → có · (e) H30, H31 → không (tạm) · (f) H29 → không.

**Quy ước page size:** AC-25: Cường mở **Người lạ khi chưa tải trang thứ hai của Tất cả** → CG21 ở **trang đầu** Người lạ. AC-08[1] / [2]: Dũng, LD xếp sau DG21.

## 4. Entry / Exit criteria

- **Entry (execution):** (không có FEAT → không có `deps.qa`)
  - Bản NR-HOI-THOAI-NGUOI-LA đã deploy lên `*.gopany.test` (bộ lọc Người lạ phía server + real time + job xử lý dữ liệu cũ).
  - **Seeder / Dev** đã dựng §3.1–3.3 (user, TK Z1…Z9, hội thoại tĩnh, ghim / ẩn / thẻ, Z6, Z8, Z9), cung cấp **hook** cho điều kiện khó (Q-04) và **log gọi Hub** cho case nhóm B "không gọi Hub từng dòng" (không có → NA). Trả lời Q-02 (loại sự kiện Hub), Q-03 (ngưỡng thời gian) nếu muốn đổi case Chờ → khẳng định.
  - **Dev trả lời Q-04 trước khi chạy** (đồng bộ 21/12): hook Z6 ([HTNL_064]–[HTNL_069]: đổi quan hệ cặp Z6 – khách seeder, hook "lời mời từ phía khách"), hook H30 / H31 / H20 / H08 / H09 + **đặt lại sau mỗi case**, hook Z7 / Z8 đặt lại nhiều lần, **log gọi Hub** cho [HTNL_119] (không có → NA), SĐT H27 (Q-22).
  - ≥ 2 phiên đăng nhập đồng thời (case phân công cần ≥ 3 phiên ADM + An + Bình: [HTNL_043]–[HTNL_048]) + ≥ 2 cửa sổ cạnh nhau (real time); **app Zalo thật** cho khách động Lan A…R; QR TK thật cho Z5, Z7 (thiếu → các case đó `Blocked môi trường`).
  - Test-DESIGN (plan / case) shift-left theo quyết định Hồng 21/12, **không chờ** điều kiện trên.
- **Exit (sign-off):** (không có `projectConfig.qa.exitCriteria` → dùng mặc định template)
  - AC coverage = 100%: **AC-01…AC-26** (từng nhánh `[n]`) và BR-01…BR-16 mỗi mục ≥ 1 case **không `Chờ`** (case `Chờ Q-nn` **KHÔNG tính phủ**; liệt kê riêng, chốt khi Q được trả lời). Phần chưa phủ chắc chắn: AC-06[2] vế đối phương xóa bạn (Q-02), AC-23 (Q-02 + Q-03), vế ngưỡng AC-19 / AC-22 (Q-03), AC-20 vế hội thoại cũ thiếu dữ liệu (Q-05).
  - Blocking severity pass = 100%; open critical defects = 0.
  - **Hard gate `security-test`:** toàn bộ case rò rỉ phạm vi (UI **và** API, tải thêm, đổi Phân loại, real time, tổng số) **pass**, không bỏ qua. **Hard gate `cross-service-e2e`:** case có TK thật / Hub (AC-02, 05[2], 19, 26) **pass**; nhánh `Blocked môi trường` liệt kê rõ trong báo cáo sign-off (không tính pass).
  - **AC-26 phụ thuộc môi trường (review loop 0, 21/12):** AC-26 ([HTNL_106], [HTNL_107]) chỉ pass được khi có **QR TK thật cho Z7** (xóa liên kết rồi liên kết lại đúng TK) **và hook điều khiển thứ tự hoàn tất** khôi phục lịch sử ↔ xác định quan hệ; thiếu một trong hai → `Blocked môi trường`, AC-26 **chưa phủ** (không tính pass).
  - **Điều kiện sign-off riêng cho hard gate `cross-service-e2e` (review loop 0, 21/12):** (a) **Dev cấp hook / seeder cho 24 case `Blocked môi trường`** (không kể 8 case dưới) và (b) **8 case cần TK Zalo thật / QR** (Z4, Z5, Z7, Z8, khách động). Thiếu (a) hoặc (b) → hard gate `cross-service-e2e` **chưa chứng minh được** nguồn dữ liệu §5 và Data Migration §7, cụ thể AC-11, 20, 22, 24, 26 và BR-13e / 13f, 14c / 14d / 14e, 15a–d. **Chỉ 4 case e2e chạy được không cần hook: [HTNL_008], [HTNL_009], [HTNL_013], [HTNL_015].** Không sign-off hard gate này khi chỉ có 4 case đó.
  - Evidence đầy đủ cho mọi case pass (ảnh danh sách + user + Phân loại; video hai cửa sổ có đồng hồ cho real time).
  - Case `Chờ Q-nn` (Q-02, Q-03, Q-05; **thực tế 8 sau Phase 3**: Q-02 ×4, Q-03 ×3, Q-05 ×2; [HTNL_100] tính cả Q-02 và Q-03) và `Blocked môi trường` (Q-04; **thực tế 32 case có điều kiện**, chỉ Blocked khi thiếu hook / seeder / TK thật / QR) ghi riêng vào báo cáo sign-off là phần chưa phủ. **Hiện trạng phủ (file case):** 25 / 26 AC có case khẳng định (24 đã phủ, AC-06[2] phủ một phần), **AC-23 chỉ có case Chờ** (chưa phủ); BR 28 / 28 có case, 3 phủ một phần (BR-14a, BR-14b, BR-15a). Hồi quy "Chưa đọc" và BR-14a vế "đúng cặp" chưa có case (thiếu seed — §3.4).

## 5. Rủi ro / lane

- **Lane:** **high-risk** (RISK_LANES § QA: 4 flag + 2 hard gate). Test depth = Happy / Edge / Error đủ AC + exploratory + a11y nhẹ + security + cross-service.
- **Hard gates chạm:** **`security-test`** (danh sách tính theo quyền từng user — `ZNL:46`, `:19`; sai = lộ hội thoại khách chưa kết bạn chưa ai phụ trách / ngoài phân công / ngoài TK) · **`cross-service-e2e`** (quan hệ từ Hub / Zalo, đồng bộ tin, tự đối chiếu — `ZNL:63-64`; real time đến FE).
- **Flag khác:** `regression-scope` (Z05, ghim, ẩn, G010) · `flaky-risk` (real time `ZNL:59`, kết quả đến muộn / lặp AC-24, độ trễ tối đa AC-23, thứ tự hoàn tất AC-26, nhiều user AC-14 / 15). **Không chạm:** `data-integrity` (chỉ phân loại lại danh sách — BR-08, `ZNL:111`), `multi-tenant-isolation` (không tính flag), `auth` / `payment`.
- **Rủi ro chính và cách xử lý:**

| Rủi ro | Xử lý trong plan |
|---|---|
| **Ô `Status` tài liệu trống, Change Log rỗng (`ZNL:8`, `:115-117`)** — chưa rõ đã duyệt (Approved) hay còn Draft; ngày phiếu 17/11, Outline cập nhật 21/12 | Viết trên bản 21/12 (GA-01, Hồng chốt brief §5.1). Mọi nội dung có thể đổi nếu Status thực là Draft → nếu BA đổi chỉ viết lại phần bị đổi. **Q-01** gửi BA; ghi vào báo cáo sign-off. Không sign-off khi Status còn trống |
| **Webhook "đối phương xóa bạn" ở trạng thái ⏳ Pending OQ01 / dev skip** (`G007 - Kết bạn.md:157`, `:347`) → nhánh "Hub có sự kiện khi đối phương xóa bạn" (AC-06[2]) có thể **không tồn tại**, chỉ còn tự đối chiếu (AC-23) | **Q-02** (chặn cục bộ): AC-06[2] vế đối phương xóa bạn và AC-23 `Chờ Q-02`; AC-06[1] (Z3 xóa bạn trên Gopany) và AC-05[2] (chấp nhận trên Zalo) khẳng định bình thường. **Không** viết Expected "Hub gửi sự kiện xóa bạn" cho tới khi Dev trả lời |
| Độ trễ tối đa tự đối chiếu / "real time" chưa có số (AC-23, AC-19, AC-22) | **Q-03**: vế số giây `Chờ Q-03`; vế "tự xuất hiện không cần reload / không cần tin mới / không cần mở" vẫn khẳng định (GA-03) |
| Không dựng được điều kiện khó (chưa từng xác định quan hệ, tra cứu lỗi, khách bị xóa, đến muộn / lặp, thất bại thao tác, hai thứ tự tác vụ nền, dữ liệu cũ + job, TK mới / liên kết lại cần QR) | **Q-04 / GA-02:** `Blocked môi trường` (**thực tế 32 case có điều kiện** — P1 5, P2 1, P3 6, P4 20; ước ban đầu ~12–14 thấp hơn vì chưa tính hook Z6 và hook đổi tạm H30 / H31 / H20 / H08 / H09), viết đủ bước + ghi điều kiện cần; **không** đánh `Chờ`, không case nào vừa Chờ vừa Blocked; có hook thì đổi sang chạy. Dev phải trả lời Q-04 trước khi chạy (§4 Entry) |
| BR-14a vế "cập nhật **đúng cặp** tài khoản" không có seed (cần 1 khách thật có hội thoại với 2 TK liên kết hoạt động) | **Chỉ ghi rủi ro + seed đề xuất ở §3.4 (khách "Lan S" nhắn cả Z3 và Z4), KHÔNG viết case**; BR-14a hiện **Phủ một phần** (AC-09 [HTNL_037] phủ tĩnh). Hồng quyết có thêm seed không |
| Hồi quy "Chưa đọc" không tính được Expected (seed không cố định số chưa đọc) | Không có case; muốn phủ → thêm seed số chưa đọc cố định (§3.4) |
| Hook đổi tạm hội thoại tĩnh (H30 / H31 / H20 / H08 / H09), ghim / VIP tạm, Z7 / Z8 đặt lại → làm vênh §3.6 nếu không khôi phục | File case mục "Thứ tự chạy / khôi phục seed": chạy nhóm chỉ đọc trước, nhóm hook sau; Dev đặt lại ở Postcondition |
| ZNL **lật** logic Người lạ cũ (TD0929: chỉ người chưa từng trả lời; mục con OA; số chưa đọc riêng) → **Z05 BLHT** hồi quy "Người lạ" (đáp án rỗng / chỉ "Tạ Minh Khôi") có thể sai; case Z05 `Chờ Q-01` ([BLHT_022], [BLHT_030], [BLHT_032]) và `Chờ Q-02` OA ([BLHT_015], [BLHT_023]) | **Chỉ báo, KHÔNG sửa Z05** (brief §5.4; xử lý riêng sau). Case HTNL viết theo ZNL (GA-01). Ghi X-1 ở §7 |
| **Rò rỉ qua kênh phụ** (real time đẩy dòng của user khác, tổng số / trạng thái trống đếm cả hội thoại ngoài quyền, tải thêm trang 2, đổi Phân loại sang TK không chia sẻ, mở trực tiếp hội thoại ngoài quyền) | Decision table §3.6; mỗi case security kiểm **kết quả + tổng số + hành vi mở**; UI **và** API (mô tả bằng lời); 2 phiên (user có quyền + user không có quyền) trên **cùng sự kiện** |
| Thứ tự / phân trang / vị trí dòng mới (AC-08, 25, BR-07, 09) dễ vênh khi page size ≠ 20 hoặc thời gian trùng | Seed Z6 theo page size 20 (GA-06); **mọi thời điểm tin duy nhất** (§3.3); Expected tính được từ §3.6; vênh → chỉnh seed + Note |
| State khách động bị tích lũy giữa các case (một lần / khôi phục không về được) | §3.4 mỗi khách một nhóm AC; khách dự phòng "…2"; thẻ cô lập `CL-<chữ>`; PC / Postcondition bắt buộc |
| Ghim / ẩn / thu hồi quyền / xóa lịch sử là "nghiệp vụ hiện tại" (BR-07, 08, 10) — không có spec riêng | GA-09 / Q-11: Expected chỉ khẳng định phần ZNL nói rõ + so với hành vi cùng thao tác ở Tất cả; Q-15 (ghim theo user?) |
| Nhãn "Người lạ" ở **header hội thoại** (NRTT) có cùng nguồn quan hệ? | Q-10 (không chặn) → 1 case nhóm B ĐO & GHI ở P4; ghi ảnh hưởng chéo X-6 |

### 5.1 Q — chặn / không chặn

Q-01…Q-13 theo intake §5; **Q-14, Q-15, Q-16 do planner bổ sung 21/12** (Phase 2); **Q-17…Q-24 do writer bổ sung ở Phase 3** (mã tạm Q-P1-01 … Q-P4-02 → Q-17…Q-24, bảng ở `_parts-NR-HOI-THOAI-NGUOI-LA/ID-MAP.md`; đồng bộ vào intake 21/12). Tất cả đã ghi vào intake §5. **0 Q chặn toàn cục.**

| Q | Nội dung rút gọn | Chặn? | Case `Chờ` / `Blocked` dự kiến |
|---|---|---|---|
| Q-01 | Status trống: tài liệu đã duyệt chưa; các điểm "cần xác nhận với Dev" có được chốt chưa | **Cảnh báo** (không chặn case) | 0 (GA-01) |
| **Q-02** | Loại sự kiện Hub hỗ trợ (đặc biệt đối phương **xóa bạn**; G007 OQ01 Pending) | **Chặn cục bộ** | **Thực tế 4:** [HTNL_018] (AC-06[2]), [HTNL_092] (BR-14a vế app Zalo của TK liên kết), [HTNL_099] (AC-23), [HTNL_100] (AC-23 thời gian, cùng Q-03). Không phụ thuộc: [HTNL_091] |
| **Q-03** | Ngưỡng thời gian tự đối chiếu / "real time" | **Chặn cục bộ** (vế số giây) | **Thực tế 3:** [HTNL_095] (AC-19), [HTNL_098] (AC-22), [HTNL_100] (AC-23) |
| **Q-04** | Cách dựng điều kiện khó (Hub test / mock / hook) | **Chặn cục bộ (thực thi)** | `Blocked môi trường` **thực tế 32 có điều kiện** (P1 5 · P2 1 · P3 6 · P4 20; danh sách ở mục Thống kê file case). Dev trả lời hook Z6 ([HTNL_064]–[HTNL_069]) + log Hub ([HTNL_119]) trước khi chạy |
| **Q-05** | Phạm vi dữ liệu cho hội thoại cũ / nhóm "chưa thể phân loại" | **Chặn cục bộ** | **Thực tế 2 (P4):** [HTNL_111], [HTNL_112]; phần "đã xác định xong" của AC-20 khẳng định ở [HTNL_108] |
| Q-06 | Logic cũ TD0929 có bị ZNL thay hoàn toàn | Không (GA-01) | 0 |
| Q-07 | Số chưa đọc AC-02[2]; vị trí dòng sau xóa lịch sử AC-14[3] | Không (GA-05) | 0 — vị trí ĐO & GHI |
| Q-08 | Page size / cơ chế tải thêm | Không (GA-06) | 0 |
| Q-09 | Tự cập nhật khi đổi quyền / phân công / thẻ / ẩn không reload | Không (GA-03) | 0 — ghi thời gian vào Note |
| Q-10 | Nhãn header "Người lạ" cùng nguồn? | Không | 1 case nhóm B (P4) |
| Q-11 | Tài liệu nguồn của "nghiệp vụ hiện tại" | Không (GA-09) | 0 |
| Q-12 | Một bên xóa bạn có đủ cho "hai bên đã xóa bạn" | Không (GA-04) | 0 |
| Q-13 | NFR (số hội thoại tối đa, thời gian phản hồi) | Không (ghi nhận) | 1–2 case perf-smoke nhóm B (P3) |
| **Q-14** | AC-14 "An và Bình đều có quyền xem" — nhiều người phụ trách? | Không | 0 (seed tạm cấp quyền; §3.1) |
| **Q-15** | Ghim theo từng user hay chung hội thoại | Không — **có căn cứ tạm** `G009:248` (BR19 v1.12 per-user, tối đa 5 / user) + `G024:148` (BR11 ẩn đang ghim → tự bỏ ghim; Hoàn tác khôi phục cả ghim); **vẫn cần BA xác nhận áp cho Người lạ** | 0 ([HTNL_050], [HTNL_069], [HTNL_070], [HTNL_072], [HTNL_073]) |
| **Q-16** | "Mất kết nối" (BR-06, AC-19) có gồm trường hợp user bấm **Ngắt kết nối** trên Gopany (G001) không? Planner dựng Z4 bằng cách này | Không | 0 (ghi Note AC-19; nếu BA nói chỉ gồm mất kết nối do sự cố → đổi cách dựng, case `Blocked` nếu không gây được) |
| **Q-17** *(Phase 3)* | AC-07 "xóa bạn từ đầu hội thoại": nút / menu nào? G007 chỉ có xóa bạn từ Danh bạ (UC-05), G012 không có. Dùng Danh bạ khi đang mở hội thoại có được không | Không | 0 ([HTNL_022] fallback Danh bạ ở cửa sổ thứ hai) |
| **Q-18** *(Phase 3)* | AC-01 / BR-05 gửi thất bại: "danh sách" chỉ Người lạ hay gồm cả Tất cả | Không | 0 ([HTNL_007] chỉ chấm Người lạ) |
| **Q-19** *(Phase 3)* | TK đang chọn trong Phân loại bị bỏ chia sẻ giữa chừng: Phân loại / danh sách / tải lại hiển thị gì | Không | 0 (nhóm B [HTNL_115]; Note [HTNL_051]) |
| **Q-20** *(Phase 3)* | Request API ngoài quyền: từ chối kèm mã lỗi nào, hay thành công với danh sách rỗng / đã lọc | Không | 0 ([HTNL_033], [HTNL_034], [HTNL_036], [HTNL_051]: chỉ khẳng định "từ chối / không lộ") |
| **Q-21** *(Phase 3)* | "Giữ vị trí cuộn" khi chèn / rời phía trên khung nhìn: giữ khoảng cuộn hay neo dòng đang nhìn | Không | 0 ([HTNL_066], [HTNL_067]) |
| **Q-22** *(Phase 3)* | Liên hệ chưa có hội thoại (H27) tìm được theo tên hay chỉ theo SĐT | Không | 0 ([HTNL_075]); **SĐT H27 đã bổ sung §3.3** |
| **Q-23** *(Phase 3)* | Hội thoại TK khách bị xóa còn ở Tất cả không (tài liệu chỉ nói Người lạ) | Không | 0 ([HTNL_088], [HTNL_089]: chỉ chấm Người lạ) |
| **Q-24** *(Phase 3)* | Hub đồng bộ lặp một tin đã xử lý có làm hiện lại hội thoại đang ẩn không | Không | 0 ([HTNL_104]: tránh gửi tin lặp) |

**Tổng thực tế sau Phase 3:** `Chờ` **8** (A 8 · B 0) · `Blocked môi trường` **32** có điều kiện. Không làm hàng loạt. (Ước plan ban đầu `Chờ` ~9–11, `Blocked` ~12–14 — lệch vì [HTNL_092] thêm vào Q-02, Q-03 chỉ 3 case, và nhiều case thêm hook Z6 / hook đổi tạm.)

### 5.2 GA — đã duyệt 21/12 (tóm tắt, chi tiết intake §6)

GA-01 coi bản 21/12 là hiện hành, ZNL thay logic cũ · GA-02 môi trường thật + `Blocked` thay `Chờ` · GA-03 real time quan sát đồng thời, không khẳng định số giây · GA-04 "hai bên xóa bạn" = một bên xóa đã đủ · GA-05 số chưa đọc / preview / ghim / phân công / thời gian tin trùng giá trị ở Tất cả · GA-06 page size = 20 theo môi trường · GA-07 Admin xem toàn workspace, nhân sự theo phân công + quyền chưa gán, kiểm UI **và** API · GA-08 web desktop ≥ 1220 px · GA-09 "nghiệp vụ hiện tại" = hành vi bản build · GA-10 "không thông báo riêng" kiểm bằng quan sát (không toast / âm / chuông / số chưa đọc do thêm / bỏ dòng) · GA-11 Phân loại = TK × thẻ, AND; F5 giữ lọc. **Không đề xuất GA mới** ở plan (seed bổ sung là ràng buộc dựng seed).

### 5.3 Điểm đã quyết — **SF-3: ĐÃ CHỐT (Hồng 21/12) giữ `Chờ Q-02`**

> Nguồn: review loop 0 N1 (21/12: 94.00 / nghiêm 88.00, pass), `wiki/qa/reviews/REVIEW-NR-HOI-THOAI-NGUOI-LA.md`. **ĐÃ CHỐT (Hồng 21/12, brief OUTLINE-2112 mục "Quyết định của Hồng sau design" mục 6):** giữ `Chờ Q-02` ở [HTNL_099] và [HTNL_100], gửi Q-02 cho BA / Dev (webhook "xoá bạn" G007 còn Pending OQ01); headline 94 / nghiêm 88 giữ nguyên; case không đổi. Bảng dưới giữ làm lịch sử phương án.

| # | Điểm cần chốt | Hiện trạng | Phương án | Ảnh hưởng |
|---|---|---|---|---|
| **SF-3** | **AC-23 [HTNL_099]** (Lan N xóa bạn từ điện thoại, Hub không gửi sự kiện, server tự đối chiếu → dòng tự xuất hiện không reload) đang `Chờ Q-02` | AC-23 chỉ có case Chờ ([HTNL_099] Q-02; [HTNL_100] Q-02 + Q-03) → đếm nghiêm AC chưa phủ | **Bỏ `Chờ Q-02` ở [HTNL_099] và khẳng định** (nhánh "Hub thiếu sự kiện → tự đối chiếu" là chữ AC-23 / `ZNL:64`, không phụ thuộc loại sự kiện Hub hỗ trợ), **giữ `Chờ Q-03` ở [HTNL_100]** (vế ngưỡng thời gian) → AC-23 có 1 case khẳng định, **đếm nghiêm 26 / 26**; hoặc giữ nguyên Chờ | Chỉ sửa Expected / nhãn Chờ của [HTNL_099] (writer); `Chờ` 8 → 7; Q-02 còn 3 case ([HTNL_018], [HTNL_092], [HTNL_100]). **ĐÃ CHỐT (Hồng 21/12): giữ Chờ** |

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/NR-HOI-THOAI-NGUOI-LA.md` (file gộp, mã `[HTNL_nnn]`) · part gốc `wiki/qa/test-cases/_parts-NR-HOI-THOAI-NGUOI-LA/NR-HOI-THOAI-NGUOI-LA-P1.md` … `P4.md` · bảng ID part → ID gộp: `…/ID-MAP.md`
- Review: `wiki/qa/reviews/REVIEW-NR-HOI-THOAI-NGUOI-LA.md`
- Test runs: `wiki/qa/test-runs/NR-HOI-THOAI-NGUOI-LA_*.md`
- Intake: `wiki/qa/intake/INTAKE-NR-HOI-THOAI-NGUOI-LA.md` (§2.1 ánh xạ mã, §5 Q-01…Q-24, §6 GA-01…GA-11 đã duyệt, §7 ảnh hưởng chéo)
- Brief: `wiki/qa/features/OUTLINE-2112/_brief-orchestrator.md` · `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`
- Nguồn: `tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung hiển thị hội thoại với người lạ.md` (`ZNL:`)
- Rà chéo (chỉ đọc, không sửa): `tailieu/G007 - Kết bạn.md` (:157, :347 webhook xóa bạn Pending OQ01), `tailieu/G012 - Nút Kết bạn trong hội thoại (2).md` (:153, :159), `tailieu/G010 - Soft Delete & Khôi phục dữ liệu (1).md` (:24, :116, :250, :297 — AC-26), `tailieu/G017 - Tìm kiếm hợp nhất (2).md` (:274, :302 — BR-10), `tailieu/thay-doi-28-29-09.html` (:106-108, :113 — logic cũ), `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md` (Z05)
- FEAT: không có (không tick §4.4)

## 7. Chia part cho writer

> **Bảng dưới là kế hoạch lúc lập plan (giữ làm lịch sử thiết kế); dải ID `HTNL_001–060 / 101–160 / 201–260 / 301–360` chỉ có nghĩa trong file part. Số thực + ID chính sau gộp: §7.0 và `_parts-NR-HOI-THOAI-NGUOI-LA/ID-MAP.md`.**
> Trần **≤ 60 case/part**; dải ID **riêng, không chồng, chừa khoảng trống** (cuối dải có thể bỏ trống, không đánh lại giữa chừng). Mã `[HTNL_nnn]`, nguồn `ZNL:<dòng>`. Tất cả part dùng **cùng seed §3** và bảng §3.6. Part ghi ra `wiki/qa/test-cases/_parts-NR-HOI-THOAI-NGUOI-LA/NR-HOI-THOAI-NGUOI-LA-P<n>.md`. **Số thật được gộp / đánh số lại ở Phase 3 (ID-MAP)**; nhóm A trước, nhóm B sau, case mới nối cuối từng nhóm.

| Part | Phạm vi (BR / AC / vế) | Dải ID | Ước | Seed | Q / GA / Chờ / Blocked |
|---|---|---|---|---|---|
| **P1** — Điều kiện hiển thị theo **quan hệ** | **BR-02** (1:1 đã tạo; loại nhóm / My Documents / nháp / OA / lời mời kèm lời chào; xóa lịch sử vẫn thấy) · **BR-04** (chấp nhận → rời; xóa bạn → vào lại không cần tin mới; **thao tác thất bại giữ kết quả** — nhóm A không AC) · **BR-05** (tin đầu hai chiều; không cần phản hồi; gửi thất bại không thêm dòng; đọc / trả lời / chiều tin không đổi lọc; vế gửi từ app Zalo khi mất kết nối) · **BR-08** (phân loại lại không đổi thời gian / chưa đọc / phân công; không thông báo — GA-10) · **BR-13 a…d** (bảng §3) · **BR-07** vế hội thoại **đang mở** rời / vào danh sách (giữ nháp + tệp, đánh dấu dòng) · **AC-01, 02, 03, 04, 05, 06, 07, 10** · OOS-01 phủ định | **HTNL_001–060** | ~48 | Z1 H01–H08, H20, H24–H28, H32; Z3 Lan A–I; X10 / X08 | GA-01, 03, 04, 05, 10 · **Chờ Q-02 ×1** (AC-06[2] đối phương xóa bạn) · **Blocked Q-04 ×2** (BR-04 chấp nhận / xóa bạn thất bại). AC-01 gửi thất bại gây bằng ngắt mạng / ngắt TK (không có → Blocked) |
| **P2** — **Quyền xem + phạm vi theo user** (security UI + API) | **BR-03** (cặp khách × TK; quyền TK, phân công, quyền chưa gán, ẩn, Phân loại; gỡ phân công chỉ rời khi mất quyền thực tế; đổi quyền / phân công / thẻ / ẩn → cập nhật) · **BR-07** vế ẩn → đóng khung chat; thu hồi quyền hiện tại · **BR-10** vế bỏ ẩn (mở từ tìm kiếm / tin mới / **Hoàn tác** — nhóm A không AC) · **AC-09, 12, 14, 15** · decision table §3.6 cho ADM / An / Bình / Cường / Dũng · **security UI** (mỗi user chỉ thấy đúng tập §3.6; tổng số / trạng thái trống không đếm hội thoại ngoài quyền) · **security API** (gọi trực tiếp danh sách / tải thêm / đổi Phân loại sang TK ngoài quyền bằng phiên An / Bình / Cường / Dũng — mô tả bằng lời, không payload) · đổi chia sẻ TK / gỡ quyền **giữa chừng** | **HTNL_101–160** | ~42 | H01–H09, H33, H21 (VIP đối chứng), K01–K05; Z3 Lan J, K; ADM, An, Bình, Cường, Dũng | GA-03, 07, 09, 11 · Q-09, Q-11, Q-14 (không Chờ) · **Chờ 0**, **Blocked 0**. Hard gate `security-test` ≥ ~14 case |
| **P3** — **Danh sách**: vị trí, phân trang, sắp xếp, tìm kiếm, tải lại, trống, hồi quy | **BR-01** (lọc toàn phạm vi **trước** phân trang; vế "không gọi Hub từng dòng" nhóm B) · **BR-07** vị trí dòng mới (còn trang / đã tải hết), giữ cuộn / lựa chọn lọc, dòng đầu tiên · **BR-09** (ghim trước; thời gian tin không bị làm mới) · **BR-10** (tìm kiếm theo quyền, thoát → về Người lạ + Phân loại; mở liên hệ chưa có hội thoại chỉ mở nháp; OOS-02 phủ định) · **BR-11** (tải lại) · **BR-12** (trống, dòng đầu tiên, khung chat giữ "Chưa có đoạn hội thoại nào được chọn") · **BR-16** (vẫn ở Tất cả) · **AC-08, 13, 16, 17, 18, 25** · hồi quy Tất cả / Chưa đọc / Cá nhân / Nhóm / ghim / ẩn / xóa lịch sử · a11y nhẹ (2–3) · perf-smoke Z9 (1–2) · tải thêm trang 2 không lộ (security) | **HTNL_201–260** | ~46 | Z6 (Cường, Dũng, CG, DG, LD), H23, H22, H34, H33, K05; Z3 Lan L; Z9 | GA-03, 05, 06, 08, 09, 11 · Q-08, Q-13, Q-15 (không Chờ) · **Chờ 0** · Blocked 0 (nếu không có seeder Z6 → AC-08 / 25 ~4 case `Blocked`, ghi Note) |
| **P4** — **Nguồn dữ liệu, thời điểm cập nhật, kết nối, dữ liệu cũ** (cross-service-e2e) | **BR-06** (mất kết nối dùng quan hệ gần nhất; kết nối lại tự đối chiếu; TK mới liên kết; TK đã xóa liên kết) · **BR-13 e, f** · **BR-14 a…e** (Hub có / thiếu sự kiện; chưa có quan hệ → vẫn ở Tất cả, tên danh bạ chưa đủ; đối chiếu thất bại giữ giá trị; đến muộn / lặp → một dòng) · **BR-15 a…d** (dữ liệu cũ; mất kết nối; đã xóa liên kết; bảo toàn dữ liệu, không thông báo) · **AC-11, 19, 20, 21, 22, 23, 24, 26** · **cross-service**: AC-05[2] đã ở P1 (không lặp) · real time **không lộ dòng ngoài quyền** (1–2 case security) · exploratory (≤ 3) · header Q-10 (1 nhóm B) | **HTNL_301–360** | ~48 | Z3 Lan M–R; Z4, Z5, Z7, Z8; H29, H30, H31; hook / seeder | GA-02, 03, 04, 05, 10 · **Chờ Q-02 ×2** (AC-23) · **Chờ Q-03 ×4–5** (AC-23, AC-19, AC-22, sau kết nối lại — chỉ vế số giây) · **Chờ Q-05 ×2** (AC-20 thiếu dữ liệu) · **Blocked Q-04 ×10–12** |
| **Tổng** | 12 BR + BR-13…16 · 26 AC · OOS-01, 02 | 001–360 (4 × ≤ 60) | **~184** (nhóm A ~85%, nhóm B ~15%; khoảng 150–190) | | `Chờ` ~10 · `Blocked` ~12–14 |

### 7.0 Số thực tế sau Phase 3 (gộp 21/12) — đồng bộ

Ước ~184 case → thực tế **127 case** (nhóm A 112 · B 15), **không độn**: mỗi AC / nhánh `[n]`, mỗi dòng BR-13 và mỗi cạnh state-transition quan hệ có case riêng; biến thể user gom ở decision table; P4 gom nhiều vế vào chuỗi cùng seed (AC-11 [1]→[2] một case; BR-15b 1 case vì Z8 chỉ có 2 khách). Bỏ trùng 0, chuyển nhóm 0, case mới khi gộp 0. File gộp đánh lại liên tục: nhóm A P1 → P4 (`[HTNL_001]`–`[HTNL_112]`), rồi nhóm B P1 → P4 (`[HTNL_113]`–`[HTNL_127]`). Security **27** (A 26 · B 1); `Chờ` **8**; `Blocked môi trường` có điều kiện **32**.

| Part | Dải ID part (TP) | Dòng part (A + B) | ID file gộp — nhóm A | ID file gộp — nhóm B | Ước TP → thực | `Chờ` |
|---|---|---|---|---|---|---|
| P1 | 001–060 | 25 (23 + 2) | [HTNL_001]–[HTNL_023] (giữ số) | [HTNL_113]–[HTNL_114] | ~48 → 25 | 1: [HTNL_018] |
| P2 | 101–160 | 40 (36 + 4) | [HTNL_024]–[HTNL_059] (part 101–136, trừ 77) | [HTNL_115]–[HTNL_118] | ~42 → 40 | 0 |
| P3 | 201–260 | 30 (25 + 5) | [HTNL_060]–[HTNL_084] (part 201–225, trừ 141) | [HTNL_119]–[HTNL_123] | ~46 → 30 | 0 |
| P4 | 301–360 | 32 (28 + 4) | [HTNL_085]–[HTNL_112] (part 301–328, trừ 216) | [HTNL_124]–[HTNL_127] | ~48 → 32 | 7: [HTNL_092], [HTNL_095], [HTNL_098], [HTNL_099], [HTNL_100], [HTNL_111], [HTNL_112] |
| **Tổng** | | **127** | **112** | **15** | ~184 → 127 | **8** |

- **Blocked có điều kiện theo part gốc:** P1 5 · P2 1 · P3 6 · P4 20 (= 32; danh sách ở mục Thống kê file case).
- **Khác ước:** (a) `Chờ` Q-02 ×4 (thêm [HTNL_092]), Q-03 ×3 (ước 4–5), Q-05 ×2; (b) `Blocked` 32 (ước ~12–14) vì thêm hook Z6 ([HTNL_064]–[HTNL_069]) và hook đổi tạm H30 / H31 / H20 / H08 / H09; (c) P3 không có `Chờ` / Blocked cho AC-08 / 25 ngoài nhóm hook Z6.
- **BR-02 vế "user xóa lịch sử vẫn thấy hội thoại đủ điều kiện":** TP ban đầu đặt ở P1, nhưng P1 không có seed xóa lịch sử an toàn → phủ bằng **AC-14[3] [HTNL_057]** (Lan J, P2).
- **Ranh giới security API ↔ UI:** API tải thêm ngoài quyền ở **[HTNL_035]** (P2); mục "tải thêm trang 2 không lộ (security)" của P3 chỉ còn phía giao diện **[HTNL_063]**. Real time không lộ dòng ngoài quyền do sự kiện quan hệ ở **[HTNL_103], [HTNL_104]** (P4); đổi quyền / phân công / thẻ / ẩn ở **[HTNL_041]–[HTNL_058]** (P2).
- **Không có case:** hồi quy "Chưa đọc" (thiếu seed số chưa đọc cố định); BR-14a vế "đúng cặp" (thiếu seed 2 TK) — §3.4.
- **Case có tham chiếu chéo part** đã đổi sang ID mới (ID-MAP mục "Thay đổi chữ ngoài đổi số ID").

### 7.1 Phủ AC → part (chống sót / chống trùng)

| AC | Part chính | Ghi chú |
|---|---|---|
| AC-01, 02[1][2], 03, 04[1][2], 05[1][2], 06[1][2], 07, 10 | **P1** | AC-06[2] vế đối phương xóa bạn `Chờ Q-02` |
| AC-09, 12[1][2][3][4], 14[1][2][3], 15[1][2][3] | **P2** | security: mọi bước kiểm Bình **không** thấy khi An thấy và ngược lại |
| AC-08[1][2], 13, 16, 17, 18, 25 | **P3** | AC-08 dùng Dũng + LD; AC-25 dùng Cường |
| AC-11[1][2], 19, 20, 21, 22, 23, 24, 26 | **P4** | `Blocked` Q-04 / `Chờ` Q-02, 03, 05 |
| BR-01 | P3 (+ AC-25) | vế "không gọi Hub" nhóm B |
| BR-02 · 04 · 05 · 08 · 13a–d | P1 | |
| BR-03 · 10 (bỏ ẩn) | P2 | |
| BR-07 | P1 (đang mở) · P2 (ẩn / thu hồi quyền) · P3 (vị trí dòng) | tách 3 vế, Trace cùng BR-07 |
| BR-09 · 11 · 12 · 16 | P3 | AC-06 vị trí giữa 10h / 8h ở P1 (Trace BR-09) |
| BR-06 · 13e–f · 14 · 15 | P4 | |
| BR-02 vế xóa lịch sử vẫn thấy | **P2** ([HTNL_057]) | đổi từ P1 (đồng bộ 21/12) |
| AC-12[1] / [2] | P2 | [1] = Phân loại **riêng Z2** [HTNL_038] (không dùng "Z2 + thẻ Mới"); [2] = **Z1 + Z2 + VIP** [HTNL_039]; [3] [HTNL_040]; [4] [HTNL_041] |
| AC-06 | P1 | [1] [HTNL_017]; [2] [HTNL_018] `Chờ Q-02` |
| AC-23 | P4 | **chỉ có case Chờ** ([HTNL_099], [HTNL_100]) → chưa phủ |

### 7.2 Ghi chú cho writer — bài học brief §8 (bắt buộc)

1. **Trace / GA:** case nhắc `GA-nn` ở Expected hoặc Note thì **cột Trace phải có GA đó** (lỗi hay gặp nhất ở review đợt 1). Trace dùng đúng mã intake (BR-01…BR-16, AC-01…AC-26) + `GA-nn` + dòng nguồn `ZNL:<dòng>`.
2. **Nhóm A vs B:** vế tài liệu **đã khẳng định** (kể cả BR không có AC — §1) → **nhóm A**, Expected đúng chữ. Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được (log gọi Hub, a11y, perf, header Q-10, vị trí dòng sau xóa lịch sử Q-07). Mỗi case **nhóm A có `Evidence:` ở Note**; **nhóm B** có `Ưu tiên` + "Loại: QA bổ sung". Vế đã khẳng định **không** nằm trong ĐO & GHI.
3. **Expected tính được từ seed:** dùng bảng §3.3 / §3.6 và tên cụ thể (H01, K04, Lan G, DG21…), nêu **thứ tự, số dòng, ai thấy / không thấy**; quy tắc chưa chốt (ngưỡng, loại sự kiện Hub, dữ liệu cũ) → vế đó `Chờ Q`, **không tự chọn cách hiểu**; chia case sao cho vế đã chốt vẫn là nhóm A.
4. **Đo thời gian / real time:** quan sát **đồng thời** (hai cửa sổ cạnh nhau / quay màn hình có đồng hồ), không chuyển tab tuần tự; ghi thời gian thực vào Note, không khẳng định số giây (GA-03).
5. **Case có state do case khác dựng → tự dựng + tự khôi phục** (Lan E…K, tạm cấp quyền An, gắn thẻ `CL-*`, ẩn, gán). Ghi **Postcondition**. Khách "một lần" dùng đúng 1 lần, dự phòng ghi trong PC.
6. **Seed / tên nhân vật có tên cụ thể** (§3.3–3.4); không placeholder, không tự thêm / sửa seed.
7. **Case bảo mật:** mô tả **bằng lời** ("gọi trực tiếp API danh sách bằng phiên của Cường với TK Z1…"), **KHÔNG viết payload / đường dẫn / mã nguyên dạng** (brief §5). Mã lỗi API chưa chốt → Expected chỉ khẳng định "từ chối + không trả dữ liệu".
8. **Danh sách CẤM brief §5:** không nạp `qa-testcase-mobile`; không đọc `ZALO-OTP-2.md`, `G032.md` (test case), `NR-SUPPORT-01-S2.md`, `_parts/EPIC-WS-US1-*.md`, `TP-G032.md`, `TP-EPIC-WS-US1.md`, `INTAKE-G032.md`, `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`. Script tạm: **thư mục con riêng** `/tmp/claude-1001/s/010774706121/scratchpad/<việc>_HTNL/`.
9. **OOS:** chỉ case **phủ định** (OA không vào Người lạ; tìm kiếm vẫn toàn cục). Không viết case "mục con OA", "số chưa đọc riêng" (GA-01).
10. **Z05 / ảnh hưởng chéo:** không viết lại hay sửa case BLHT; Expected HTNL chỉ theo ZNL.
11. **Cặp đối chứng:** mỗi case loại / không hiển thị phải nêu **hội thoại control cùng điều kiện được hiển thị** (vd H20 vs H01; H21 vs H33; H22 vs H23) để tránh Pass oan do danh sách rỗng.
12. **Không độn case:** mỗi case một lý do (cạnh state-transition / ô decision table / AC / biên / Q). Không lặp biến thể ADM / An / Bình khi kỳ vọng như nhau.

## 8. Ảnh hưởng chéo (chỉ báo, không sửa — chi tiết intake §7)

- **X-1 (mức cao) Z05 BLHT:** ZNL lật định nghĩa "Người lạ" của `INTAKE-CRNR-BO-LOC-HOI-THOAI.md:171` (GA-01) và seed `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md:357` ("chưa từng trả lời"; LA-N2, MA-N1, HV-N1 "thuộc danh sách chính"; Người lạ của U-NV rỗng) → case hồi quy Người lạ Z05 có thể sai khi ZNL duyệt; `Chờ Q-01` / `Chờ Q-02` của Z05 nay một phần có đáp án (`ZNL:20, :65, :79-80, :45`). **Hồng chốt 21/12: không sửa Z05 trong run này**, xử lý riêng sau (cân nhắc re-review BLHT).
- X-2 `thay-doi-28-29-09.html:106-108, :113` (logic cũ bị thay) · X-3 `G007 - Kết bạn.md:157, :347` (webhook xóa bạn Pending OQ01 → Q-02) · X-5 G010 (AC-26 khớp) · X-6 NRTT nhãn header "Người lạ" (`NR-THONG-TIN-TK-NHOM-CHUNG.md`, `CRNR-PHO-NHOM.md:198`; Q-10) · X-9 `CR-001.md:224` (TD0929 L107-108 chưa phủ — không còn là cơ sở). Z12 (Phân loại tài khoản) chỉ liên quan ở AC-12.

## Lịch sử cập nhật

- 2026-12-21 (sau review loop 0 N1: 94.00 / nghiêm 88.00, pass; qa-test-planner): §4 Exit thêm AC-26 phụ thuộc QR Z7 + hook thứ tự hoàn tất; §4 thêm điều kiện sign-off riêng hard gate `cross-service-e2e` (Dev cấp hook / seeder cho 24 case Blocked + 8 case cần TK Zalo thật / QR; thiếu thì chưa chứng minh được nguồn dữ liệu §5 và Data Migration §7 — AC-11, 20, 22, 24, 26; BR-13e / 13f, 14c / 14d / 14e, 15a–d; chỉ 4 case e2e không cần hook: [HTNL_008], [HTNL_009], [HTNL_013], [HTNL_015]); §5.3 mới ghi **SF-3 là điểm CẦN Hồng quyết (chưa chốt)**. Không sửa file case.

- 2026-12-21 (đồng bộ sau gộp Phase 3, qa-test-planner): file case 127 (A 112 · B 15), Security 27, `Chờ` 8, Blocked có điều kiện 32, Q-17…Q-24 mới. Sửa: §3.3 H27 thêm SĐT 0900100027 (Q-22); §3.4 Lan F = "Z3 đã gửi lời mời" ([HTNL_015]), thêm cặp **Z4–Lan C2** ([HTNL_010]), khối "Seed dùng thêm / đổi tạm" (CG05, DG10, DG21, LD, ghim tạm, VIP tạm H01, hook H30 / H31 / H20 / H08 / H09, Z7 / Z8 đặt lại), ghi **chưa phủ vì thiếu seed**: BR-14a vế "đúng cặp" (seed đề xuất "Lan S", KHÔNG viết case) và hồi quy "Chưa đọc"; §3.1 Q-15 căn cứ tạm G009:248 + G024:148; §3.6 AC-12[1] / [2] lệch ([HTNL_038] riêng Z2, [HTNL_039] Z1 + Z2 + VIP); §4 Entry Dev trả lời Q-04 (hook Z6 [064]–[069], log Hub [119]) + Exit hiện trạng phủ; §5 rủi ro bổ sung, §5.1 Chờ / Blocked thực tế + Q-17…Q-24; §7 thêm §7.0 (số thực, bảng đổi ID part → ID chính, lý do 127 < ~184, BR-02 xóa lịch sử → [HTNL_057], ranh giới security API [035] / UI [063]), §7.1 cập nhật. Không sửa file case.

- 2026-12-21 (qa-wiki-logger, sau quyết định của Hồng — brief OUTLINE-2112 mục "Quyết định của Hồng sau design", mục 6): §5.3 đổi nhãn **SF-3 từ "CẦN Hồng quyết (chưa chốt)" thành ĐÃ CHỐT giữ `Chờ Q-02`** ở [HTNL_099] và [HTNL_100], gửi Q-02 cho BA / Dev; headline 94 / nghiêm 88 giữ nguyên, 127 case và `Chờ` 8 không đổi. Chỉ đổi nhãn, không sửa file case.

- 2026-12-21: tạo test plan (Phase 2, run /qa-orchestrator OUTLINE-2112, dòng N1). Lane high-risk, hard gate `security-test` + `cross-service-e2e`. 4 part (P1–P4), dải ID 001–060 / 101–160 / 201–260 / 301–360, ước ~184 case. Seed cố định §3 (5 user ADM / An / Bình / Cường / Dũng; TK Z1…Z9; hội thoại tĩnh H01…H34, K01…K05, Z6 CG / DG / LD, Z9; khách động Lan A…R) kèm đáp án Người lạ từng hội thoại và bảng tra §3.6. Bổ sung Q-14 (AC-14 nhiều người xem), Q-15 (ghim theo user), Q-16 ("mất kết nối" gồm Ngắt kết nối thủ công?) — đã ghi vào intake; intake cập nhật GA-01…GA-11 "đã duyệt 21/12" và sửa "BLHT 21 AC → 161 case". Rủi ro ghi nhận: Status tài liệu trống; webhook "xóa bạn" phụ thuộc G007 OQ01 Pending (Q-02).
