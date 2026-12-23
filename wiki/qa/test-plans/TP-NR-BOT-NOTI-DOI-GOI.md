---
id: TP-NR-BOT-NOTI-DOI-GOI
feature: NR-BOT-NOTI-DOI-GOI   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-23
status: Draft   # Draft | Ready | Executing | Signed-off — Phase 2 xong 23/12; Phase 3 xong + gộp 143 case → TP đồng bộ lại 23/12 (xem Lịch sử)
lane: high-risk   # Hồng xác nhận 23/12 (brief OUTLINE-2312 §6) — hard gate cross-service-e2e + security-test
caseCode: BNDG
sourcePrefix: BND:
---

# TP-NR-BOT-NOTI-DOI-GOI: Test Plan — Bot noti Mattermost khi khách thay đổi gói / gói hết hạn

> Nguồn AC/BR = `wiki/qa/intake/INTAKE-NR-BOT-NOTI-DOI-GOI.md` §2 (FR-01…12, BR-01…15, AC-01…39 **không có AC-24**, NT-01…06, Mẫu 1…20 giữ mã tài liệu; NFR-01…06, PRE-01…03, DoD-01…06 do intake gán) + tài liệu gốc `tailieu/outline-2026-12-23/[NR] Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost.md` (v1.4 22/12, Approved, 678 dòng, trích `BND:<dòng>`). Tham chiếu chỉ đọc: `…khách hàng mới đăng ký…` (`BNDK:`), không viết case.
> Brief: `wiki/qa/features/OUTLINE-2312/_brief-orchestrator.md` (§6 quyết định Hồng ĐÃ CHỐT 23/12) + `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (§3, §4, §5 danh sách cấm, §6, §8).
> **Quyết định Hồng 23/12 (áp nguyên):** (1) shift-left Phase 2–3; lane high-risk; hard gate `cross-service-e2e` + `security-test`; `data-integrity`, `multi-tenant-isolation` chỉ flag; **bỏ a11y**; case phụ thuộc Q chặn cục bộ (Q-02, Q-04, Q-15, Q-19) → `Chờ Q-nn`, Note "KHÔNG tính phủ". (2) **Duyệt GA-01…GA-14**; case dựa GA ghi `GA-nn` ở Trace. (3) Toàn bộ case chạy **Staging** (sandbox thanh toán); AC-35 mỗi môi trường 1 case. (4) **Seed riêng BNDG**, không dùng chung ADM-003/004; kỳ ưu đãi dùng một lần → Company mới mỗi case.
> **Không có UI mới** (`BND:290`): quan sát = tin trong channel Mattermost Private "Thông báo - Khách thay đổi gói" (`BND:221`) + màn Bảng giá / thanh toán hiện có.

## 1. Scope

- **FEAT:** Không có FEAT spine — `NR-BOT-NOTI-DOI-GOI` — hệ thống tự gửi **1 tin / 1 thay đổi** vào channel Mattermost chung (Private, 4 môi trường Dev / Staging / PreProduction / Production) khi (a) giao dịch mua gói do khách tự tạo có hiệu lực (kể cả nội bộ kích hoạt đúng đơn khách tạo, FR-08) → 5 loại tin Nâng gói / Gia hạn / Đổi kỳ / Hạ gói / Mua thêm; (b) **Job Hết hạn 08:00 (VN)** hằng ngày → tin Hết hạn. Nội dung theo ma trận BR-03, che SĐT/email (BR-07), kèm Company (BR-12), dòng đầu "🌐 Môi trường" (BR-10). Gửi lỗi chỉ ghi log, không ảnh hưởng thanh toán (FR-12, BR-09).
- **In scope (QA black-box)** — web Gopany (Bảng giá / thanh toán) → quan sát channel Mattermost; Job → quan sát tin 08:00:
  - **Loại tin giao dịch (P1):** FR-01…04, FR-06, FR-08; BR-01 (thứ tự xét, từng hàng điều kiện), BR-13 (kỳ), BR-14 (gói trả phí gần nhất — hết hạn chưa / đã về Miễn phí, gói tặng không tính, nội bộ đặt tính); 17 Mẫu (1…14, 18…20) mỗi mẫu 1 happy; AC-01…12, 19, 21…23, 27.
  - **Hết hạn + không gửi (P2):** FR-05, 07, 09, 10, 11; BR-02 (≤ 1 tin Hết hạn / Company / ngày), BR-15 (từng gạch); Mẫu 15…17; AC-13…18, 20, 25, 26, 28, 31; case **âm** chỉ ở chỗ FR/AC nói rõ "không gửi tin" (FR-07, 09, 10, 11, AC-14…17, AC-25…28).
  - **Nội dung + che liên hệ (P3):** BR-03 ma trận loại × dòng + thứ tự + không dòng trống/"—"; BR-04, BR-05, BR-06, BR-08; BR-07 (SĐT 0 / +84, Email, Google, Apple ẩn email, người mua vs chủ workspace, đúng một dòng liên hệ); AC-29, 33, 34.
  - **Channel / môi trường / Company / lỗi / NFR / regression (P4):** BR-09, BR-10 (4 môi trường, Private, tách channel khách đăng ký mới), BR-11, BR-12 (đúng Company, format 2 dòng); FR-12 + log; AC-30, 32, 35…39; NFR-01…06; PRE-01…03; DoD-03…05 (regression luồng mua gói); security; exploratory; perf-smoke.
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `BND:55-66`, không viết case khẳng định hành vi mới):** màn quản lý bot; gửi lại / chạy bù Job; **gói mua trên App Store / Google Play** (`BND:63`); tin tổng hợp; đổi luồng / giao diện Bảng giá–thanh toán; khách tự hạ gói / đổi kỳ ngắn hơn khi còn hạn (`BND:62`); giảm người dùng / dung lượng khi còn hạn (`BND:64`, GA-10); đổi cách đưa workspace về Miễn phí (`BND:61` — chỉ regression "không đổi").
- **Không viết case:** AC-24 (bỏ ở v1.4, không gán lại số); "đơn 0đ" / giá ưu đãi tối thiểu 1.000đ (Change Log, M-12); kỳ do admin tự khai ngoài 4 giá trị BR-13 (Q-12); gói App Store / Google Play; NFR-05 và BR-11 (cấu hình cứng, không có UI) chỉ **kiểm gián tiếp** — nhóm B (xem §5.3 SEC-7); DoD-06 (PO nghiệm thu — ngoài QA); nội dung / ADM của feature khác.
- **Ảnh hưởng chéo (chỉ báo, không sửa file khác):** INTAKE §7 (tên gói `APP002:332,335`; `ADM-003.md`, `ADM-004.md`; Q-20 `ADM004:319`; Q-12 `ADM002`). BNDK dùng chung quy tắc che — chưa có case.

## 2. Test types áp dụng

| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-39 (38 AC, **trừ AC-24**) mỗi AC ≥ 1 case; BR / FR / NT / Mẫu / NFR không có AC riêng → **nhóm A**, Trace ghi BR (brief §4 OUTLINE-1712). Nhóm B chỉ phần phụ thuộc Q hoặc chỉ đo được |
| System / E2E | ✅ (**hard gate `cross-service-e2e`**) | Stateful theo thời gian: gói gần nhất (trả phí / tặng / nội bộ đặt) × hành động → loại tin; Job × trạng thái Company. E2E: web mua gói → cổng thanh toán sandbox (callback) → kích hoạt → tin Mattermost; Job 08:00 → tin Hết hạn; 4 môi trường (AC-35) |
| Regression | ✅ | `regression-scope`: luồng Bảng giá → thanh toán → kích hoạt → hết hạn / về Miễn phí / khóa nhân sự **không đổi khi bot bật và khi bot lỗi** (DoD-05, FR-12). Chạy tay (automation chưa cấu hình) |
| Exploratory | ✅ | High-risk + `flaky-risk`: 2 giao dịch gần nhau, biên 23:59→00:00, callback lặp lúc Job chạy, tên Company lạ, Markdown render. Viết thành case nhóm B dạng charter |
| Accessibility (a11y) | ☐ | **Bỏ theo quyết định Hồng 23/12** — không có UI mới (`BND:290`), kênh đích là Mattermost |
| Perf-smoke | ✅ (nhẹ) | NFR-04 (nhiều Company hết hạn cùng ngày), NFR-02 (không làm chậm thanh toán). **Không đặt ngưỡng ms** (GA-13); ghi thời gian quan sát vào Actual |
| Security-test | ✅ (**hard gate**) | Rò rỉ PII (SĐT/email đủ trong tin / log), channel Private (AC-36), tách channel (BR-10), log không PII (NFR-06). Mô tả bằng lời, **không payload** (brief §5) — §5.3 |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Chính: Staging** — sandbox thanh toán (không tiền thật), channel Private dùng chung 4 môi trường. Mọi case trừ AC-35 chạy trên Staging; dòng đầu mỗi tin phải là "🌐 Môi trường: Staging" (case nào thấy giá trị khác → ghi Actual, lỗi cấu hình).
- **AC-35 (mỗi môi trường 1 case, không nhân bản toàn bộ case):** Dev, Staging, PreProduction, Production — mỗi môi trường một case kiểm dòng "🌐 Môi trường: {Dev|PreProduction|Production|Staging}" **đúng chữ** + vào đúng channel "Thông báo - Khách thay đổi gói" (BR-10) + không xuất hiện ở channel khách đăng ký mới. Dev / PreProduction: thao tác mua sandbox nếu có (E-10), thiếu truy cập → `Blocked (môi trường)` theo từng môi trường (GA-11). **Production: chỉ quan sát** — không tạo Company / giao dịch BNDG trên Production; quan sát khi có giao dịch thật của khách (đọc channel, chỉ ghi dòng Môi trường + loại tin, **không chép SĐT/email/companyId của khách thật vào wiki / evidence**) hoặc Dev hỗ trợ tạo giao dịch kiểm thử có kiểm soát (ghi rõ trong Data); thiếu → `Blocked (môi trường)`, không Chờ Q.
- **Thanh toán (E-06):** Staging = **sandbox** (QR giả lập / công cụ Dev đánh dấu "đã thanh toán" hoặc bắn callback giả). Tiền thật **không dùng** ở bất kỳ môi trường nào trong Round. Thiếu sandbox → `Blocked (môi trường)` cho mọi case mua gói.
- **Tách khỏi ADM-003 / ADM-004 (quyết định Hồng):** BNDG **không** tạo / sửa gói, kỳ, giá, chương trình ưu đãi trên Staging; Bảng giá là dữ liệu cố định trong Round (nếu ADM-003/004 cùng chạy trên Staging, **xếp lịch tách cửa sổ** và ghi Bảng giá BG-01 lúc bắt đầu Round). Company / tài khoản của BNDG đặt tiền tố `BNDG_` / "BNDG …" (§3.4, §3.6), không dùng chung seed ADM.
- Trình duyệt chính Chrome mới nhất; Mattermost bản web. Giờ hiển thị đối chiếu **GMT+7**; ghi múi giờ server Staging vào Data (cần cho case nửa đêm).
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua. `reportEvidence`: (1) ảnh chụp tin trong channel + **văn bản gốc** (Sửa / Copy text, GA-08) ở bước kiểm Expected; (2) ảnh màn thanh toán / lịch sử gói (số tiền, ngày); (3) log server đã che (E-05) cho case FR-12; (4) quay màn hình có đồng hồ cho "gửi ngay" (GA-13).
- **Tenant:** `multi-tenant-isolation` chỉ flag; vẫn có nhóm case riêng AC-37 / 38 / 39 (§3.6 P4). Không dùng dữ liệu khách thật.

### 3.2 Bảng hỗ trợ Dev / môi trường E-01…E-17 (thiếu = `Blocked (môi trường)`, KHÔNG phải Chờ Q)

E-01…E-14 lấy từ INTAKE §8; **E-15…E-17 do planner bổ sung** (phát hiện khi dựng seed, §3.6).

| # | Điều kiện Dev / môi trường | Phải làm được gì (đầu vào → đầu ra) | Dùng cho | Nếu thiếu |
| --- | --- | --- | --- | --- |
| E-01 | **Hook đổi ngày hết hạn gói** (hoặc chỉnh đồng hồ hệ thống) | Đặt `ngày hết hạn` của gói hiện tại của Company bất kỳ = ngày chỉ định (T−1, T−2, T, T+60, T+180) | AC-04…07, 13, 15, 16, 17, 19, 21…23; BR-14, BR-15; mọi trạng thái H1 / H2 (§3.5) | Blocked |
| E-02 | **Chạy Job Hết hạn thủ công + chạy lại**; chạy với **ngày giả** (T, T+1); **đặt / đọc / khôi phục mốc "ngày tính năng chạy"** (GA-12) | Kích hoạt Job không chờ 08:00; đọc giờ Job gửi; đặt mốc = T cho C-39/C-40 rồi **khôi phục mốc cũ** | AC-13, 15, 16, 17, 20, 31, 38; BR-15 | Blocked; chỉ còn quan sát tự nhiên 08:00 (slot S2) |
| E-03 | **Giả callback cổng thanh toán lặp** cho cùng giao dịch | Bắn lại callback thành công 2–3 lần, cùng mã giao dịch | AC-30; NFR-03 | Blocked |
| E-04 | **Tắt / xoá webhook** rồi khôi phục; hoặc Mattermost không phản hồi / chậm | Dev chuyển webhook sai / tắt, QA khôi phục sau case | AC-32; FR-12; BR-09; NFR-02 | Blocked |
| E-05 | **Quyền đọc log server** (hoặc Dev trích log đã che) | Thấy dòng log lỗi gửi: ID tài khoản, companyId, loại, mã giao dịch, thời điểm, lý do | AC-32; FR-12; NFR-06 | Blocked (vế log) |
| E-06 | **Sandbox thanh toán / QR 15 phút**; giả thanh toán thành công / thất bại / chuyển tiền sau QR hết hạn | Staging: không tiền thật | mọi case mua gói; AC-25, 26 | Blocked cho môi trường không có sandbox |
| E-07 | **Công cụ nội bộ:** đặt gói nội bộ cho Company; tạo đơn mới hộ; đổi gói; gia hạn hộ; tặng gói; thêm số lượng hộ; **kích hoạt đơn khách đã tạo** (chuyển khoản sai nội dung); tra **companyId** | Mỗi thao tác tách riêng, ghi thời điểm | AC-17, 20, 21, 27, 28; FR-08, FR-09 | Blocked |
| E-08 | **Mã ưu đãi tặng gói** (Cá nhân 30 ngày) + cách tạo workspace bằng mã khi đăng ký | ≥ 3 mã dùng một lần; thời hạn 30 ngày | AC-18, 19; FR-10 | Blocked (Q-18) |
| E-09 | **Tài khoản Mattermost** thành viên channel **và** không thành viên; quyền xem danh sách channel Private; xem channel khách đăng ký mới (BNDK) | MM-01…MM-04 (§3.4) | AC-35, 36; BR-10 | Blocked |
| E-10 | **Truy cập cả 4 môi trường** + đọc channel chung; Production chỉ quan sát (GA-11) | | AC-35; DoD-03 | Blocked theo từng môi trường |
| E-11 | **Dữ liệu người dùng:** tạo / seed tài khoản theo cách đăng ký (SĐT 0…, +84…, Email, Google, Apple ẩn email, Email có thêm SĐT); chủ ≠ người mua; tài khoản thuộc 2 Company; **một tài khoản chủ được ≥ 30 Company** | Bảng U-01…U-12 (§3.4) | BR-07; AC-29, 33, 34, 37 | Blocked (từng dạng); giới hạn Company/tài khoản → dùng tài khoản cùng cách đăng ký, ghi SEED-LOG |
| E-12 | **Nhiều Company hết hạn cùng ngày** (Dev seed 25 Company) + Company tên đặc biệt | BNDG_BULK_01…25 (§3.6 P4) | NFR-04; Q-17 | Perf-smoke / ĐO & GHI |
| E-13 | **Cấu hình cứng / webhook không trong mã nguồn** (kiểm repo / config) | | NFR-05, BR-11 | Ngoài black-box (nhóm B gián tiếp) |
| E-14 | **Gói Doanh nghiệp chọn người dùng + dung lượng** và Bảng giá 4 gói hiển thị trên môi trường; ghi BG-01 | Chọn được 4 / 6 người dùng, 60 / 100 GB | AC-02, 08…10, 22 | Blocked nếu môi trường không có (Q-11) |
| **E-15** *(bổ sung)* | **Chương trình ưu đãi đăng ký lần đầu (ADM-009) đang bật** cho Cá nhân và Đội nhóm trên Staging (`APP002:46, :204`); Dev cấu hình, QA không sửa | Thẻ "1 tháng ưu đãi" hiện cho workspace chưa từng thanh toán | AC-11, 12, 23; Mẫu 13, 14, 20 | Blocked |
| **E-16** *(bổ sung)* | **Link / mã đối tác** để đăng ký "qua đối tác" (kỳ 6 tháng + 1 tháng ưu đãi, `APP002:49`) | **4 link** dùng một lần — mỗi link một Company mới: C-16 (`[BNDG_010]`), C-16_b (`[BNDG_023]`), C-35 (`[BNDG_045]`), C-16_c (`[BNDG_131]`, Q-13). `[BNDG_011]` chỉ đọc lại giao dịch của `[BNDG_010]`, không tiêu hao link | AC-12; Mẫu 14; BR-13; Q-13; Q-19 | Blocked cả 5 case dùng E-16 (`[BNDG_010]`, `[011]`, `[023]`, `[045]`, `[131]`); `[BNDG_011]` thêm `Chờ Q-19` vế Số tiền |
| **E-17** *(bổ sung)* | **Xem văn bản gốc tin** (Sửa / Copy text) trên Mattermost cho tài khoản MM-01; tìm kiếm toàn channel theo chuỗi | QA copy raw text, tìm theo SĐT đủ / email đủ để chứng minh không rò rỉ | GA-08; SEC-1, SEC-2 | Blocked (vế raw) |

**Đối chiếu số đếm hook theo E-xx với file case gộp** (23/12 — số đếm từ dòng "Chặn thực thi" ở Note trong `wiki/qa/test-cases/NR-BOT-NOTI-DOI-GOI.md` mục Thống kê; một case có thể cần nhiều E; E-06 áp mọi case mua gói dù Note không ghi):

| E | Số case thực | E | Số case thực | E | Số case thực |
| --- | ---: | --- | ---: | --- | ---: |
| E-01 | 68 | E-07 | 27 | E-13 | 2 |
| E-02 | 32 | E-08 | 3 | E-14 | 25 |
| E-03 | 4 | E-09 | 6 | E-15 | 12 |
| E-04 | 8 | E-10 | 4 | E-16 | 5 (4 link) |
| E-05 | 5 | E-11 | 10 | E-17 | 18 |
| E-06 | 34 (ghi trong Note) | E-12 | 2 | | |

Tổng: **133 / 143** case có ≥ 1 E-xx; **122 / 143** cần hook / quyền Dev ngoài sandbox E-06 (ước ban đầu "~88 phụ thuộc hook" và INTAKE "50–70 Blocked" là các cách đếm khác nhau — số thực lớn hơn vì E-01 / E-14 / E-17 dùng rộng ở P3 / P4). Lệch đã sửa: **E-16 3 → 4 link**. Các E còn lại khớp mô tả bảng (E-08 = 3 mã: C-17, C-17_b, C-36).

### 3.3 Lịch thời gian so với Job 08:00 (VN)

**T = ngày thực thi Round** (ghi dd/MM/yyyy vào Data; **chọn T có ngày trong tháng 01–28** để mọi phép cộng tháng rơi đúng ngày). Mọi ngày trong plan viết `T−k` / `T+k`; Expected quy ra dd/MM/yyyy từ T. Qua ngày giữa Round → Dev đặt lại hạn theo T mới, ghi SEED-LOG.

| Slot | Khung giờ | Việc |
| --- | --- | --- |
| **S0** | T−1 chiều | Tạo tài khoản + Company (§3.4, §3.6); mua dựng bằng sandbox (**tin dựng** xuất hiện trong channel — ghi giờ, bỏ qua); ghi **BNDG-SEED-LOG** (§3.7) và Bảng giá BG-01. **Bước [ĐỆM] (trước khi Dev đặt hạn H1 cho bất kỳ Company nào):** mỗi tài khoản là chủ / thành viên của Company H1 chuyển workspace đang mở sang một Company F / còn hạn của chính mình rồi mới đăng xuất — U-01 → C-52 (`BNDG_52_ChuaThanhToan`), U-09 → C-54 (`BNDG_54_BoDoGiuaChung`) (**C-52, C-54 giữ F suốt Round**), U-06 / U-08 / U-03 → Company đệm `BNDG_DEM_U06` / `BNDG_DEM_U08` / `BNDG_DEM_U03` (§3.6, không mua). Mục đích: lần đăng nhập sau không tự mở Company H1 (mở sau ngày hết hạn đưa về Miễn phí — `BND:61`, `:237`) |
| **S1** | T 06:30–07:55 | Dev E-01 đặt hạn **H1 = T−1** cho C-31, C-41, C-42. Thực hiện bước "**trước giờ Job**": C-41 khách mua lại; C-42 nội bộ gia hạn hộ (xong trước 07:55) |
| **S2** | T 08:00–08:05 | Quan sát **Job tự nhiên** (GA-13: tin Hết hạn trong 08:00–08:05): C-31 có 1 tin; C-41, C-42 **không** có tin Hết hạn |
| **S3** | T 08:30 → 17:00 | Dev đặt hạn H1 (T−1) / H2 (T−2) / T cho các Company còn lại (E-01); QA chạy Job **thủ công** (E-02) theo nhóm. Case giao dịch P1 / P3 / P4 (không phụ thuộc Job) chạy song song |
| **S4** | T 17:00–19:00 | C-39 / C-40 (đặt mốc E-02, **khôi phục mốc ngay sau**); case webhook lỗi (E-04, khôi phục sau mỗi case); bulk NFR-04 |
| **S5** | T 23:50 → T+1 00:10 | C-72 (nửa đêm), exploratory biên 23:59→00:00 |
| **S6** | T+1 08:00 | Job tự nhiên T+1: xác nhận **không chạy bù** / không tin cho Company BNDG đã dọn (teardown); với **C-31, C-47, C-48, C-51** (chừa lại, xem teardown) quan sát đúng kỳ vọng của `[BNDG_041]`, `[BNDG_051]`, `[BNDG_052]`, `[BNDG_057]`, rồi mới đặt hạn T+30 |

- **Nhiễu channel:** channel dùng chung với người khác và 3 môi trường khác → **luôn lọc theo `companyId` BNDG + dòng Môi trường + `Thời gian` ≥ thời điểm thao tác của case**. Expected âm = "không có tin mang companyId của Company case trong cửa sổ quan sát" (GA-13: quan sát 1 phút sau giao dịch; Job: 08:00–08:05 hoặc trong 1 phút sau lần chạy thủ công).
- **Khuôn [ĐỐI-CHỨNG-GD] (áp mọi case Expected "không có tin": FR-07, 09, 10, 11, AC-14…17, AC-25…28, BR-15, webhook lỗi…):** kết luận "không có tin" chỉ hợp lệ khi **trong cùng cửa sổ quan sát có ≥ 1 tin dương từ một giao dịch đối chứng** (một giao dịch mua gói bình thường của Company khác — thường là Company đệm / bản sao `_b` ghi ở Data — kích hoạt cùng cửa sổ và đã hiện tin trong channel), chứng minh bot + webhook + MM-01 đang hoạt động. **Không có tin dương đối chứng → kết quả `NA`** (không chấm Pass), ghi lý do vào Actual. Với case Job, khuôn tương ứng là [ĐỐI-CHỨNG] của file case (log Job đã chạy + ≥ 1 Company kỳ vọng có tin); case webhook lỗi dùng giao dịch đối chứng **trước khi tắt** / **sau khi khôi phục** webhook, không đối chứng trong lúc tắt.
- **Teardown cuối ngày T:** Dev đặt lại hạn mọi Company BNDG còn gói về T+30 (hoặc đóng), để Job tự nhiên T+1 không gửi tin giả; khôi phục mốc (E-02) và webhook (E-04). **Ngoại lệ — chừa lại C-31, C-47, C-48, C-51 tới sau S6** (Job tự nhiên T+1 08:00 là phần kiểm của `[BNDG_041]`, `[BNDG_051]`, `[BNDG_052]`, `[BNDG_057]`): giữ nguyên hạn của 4 Company này qua đêm, **sau S6** Dev đặt hạn = T+30. Mốc E-02 và webhook E-04 vẫn khôi phục ngay cuối ngày T, không chờ S6.

### 3.4 Tài khoản seed (riêng BNDG)

Mật khẩu / OTP: do QA lead giữ (không ghi vào wiki). **Không dùng chung** với tài khoản ADM-003/004. Chuỗi che tính theo BR-07 (SĐT: đổi +84 → 0, giữ 3 số cuối, 7 dấu \*; Email: giữ 1 ký tự đầu phần trước @, 3 dấu \*, giữ từ @).

| Mã | Tên hiển thị | Cách đăng ký | Giá trị đăng ký | **Chuỗi che kỳ vọng** | Vai trò |
| --- | --- | --- | --- | --- | --- |
| **U-01** | BNDG Chu SDT | SĐT | `0912000101` | `*******101` | Chủ chính; người mua SĐT |
| **U-02** | BNDG Mua SDT84 | SĐT dạng +84 | `+84912000102` (nếu UI chỉ nhận 0…, Dev seed dạng +84 — E-11) | `*******102` | AC-33; chủ + người mua C-74 |
| **U-03** | BNDG NhanVien Email | Email | `nguyenvana.bndg@testmail.gopany.test` | `n***@testmail.gopany.test` | Nhân viên / người mua Email (AC-29) |
| **U-04** | BNDG Google Binh | Google | `tranthib.bndg@gmail.com` (tài khoản Google test thật, QA tạo) | `t***@gmail.com` | AC-34; không có dòng SĐT |
| **U-05** | BNDG Apple | Apple ẩn email | địa chỉ relay `…@privaterelay.appleid.com` **do Apple cấp — ghi vào SEED-LOG** | `<ký tự đầu của phần trước @ của relay>***@privaterelay.appleid.com` | Mẫu 6; người mua / chủ Apple |
| **U-06** | BNDG Chu Email | Email | `phamvand.bndg@testmail.gopany.test` | `p***@testmail.gopany.test` | Chủ Email (tin Hết hạn Email) |
| **U-07** | BNDG Hai Cong Ty | SĐT | `0912000107` | `*******107` | Thuộc **2 Company** (AC-37, AC-38) |
| **U-08** | BNDG Chu Google | Google | `hoangthie.bndg@gmail.com` | `h***@gmail.com` | Chủ Google (tin Hết hạn Google) |
| **U-09** | BNDG Chu SDT2 | SĐT | `0912000109` | `*******109` | Chủ / người mua SĐT thứ hai (tách tin khỏi U-01) |
| **U-10** | BNDG Email Co SDT | Email, hồ sơ **có thêm** SĐT `0912000110` | `letrungk.bndg@testmail.gopany.test` | `l***@testmail.gopany.test` (**chỉ** dòng Email, BR-07 "theo cách đăng ký") | C-77 (Q-14); không đăng ký / thêm SĐT được → Blocked vế này |
| **U-11** | BNDG Email 1 Ky Tu | Email | `a@testmail.gopany.test` (nếu hệ thống cho đăng ký) | `a***@testmail.gopany.test` | C-78 (BR-07 ví dụ `a@` → `a***`); không đăng ký được → ghi ĐO & GHI |
| **U-12** | BNDG SDT Ngoai Mau | SĐT quốc tế | `+6591234567` (nếu cho đăng ký) | **ĐO & GHI** (GA-09, Q-14) | C-79 |
| U-13…U-37 | BNDG Bulk Owner 01…25 | SĐT | `0912000201` … `0912000225` | `*******201` … `*******225` | Chủ 25 Company bulk (Dev seed, E-12) |

**Tài khoản Mattermost (E-09):** **MM-01** `bndg.sale01` — thành viên channel "Thông báo - Khách thay đổi gói" (đọc tin, copy raw text, tìm kiếm). **MM-02** `bndg.cs01` — thành viên (kiểm nhận thông báo). **MM-03** `bndg.outsider01` — cùng team, **không** thành viên channel (AC-36). **MM-04** `bndg.newreg01` — thành viên channel khách đăng ký mới (BNDK, `BNDK:160`) nhưng **không** thành viên channel thay đổi gói (kiểm tách, AC-35); không có channel BNDK trên Staging → vế "không ở channel đăng ký mới" `Blocked (môi trường)`.

### 3.5 Quy ước dựng trạng thái gói (từ khóa dùng trong §3.6)

| Ký hiệu | Cách dựng |
| --- | --- |
| **F** | Company **mới tạo** (workspace mới), chưa từng thanh toán, Miễn phí |
| **P(gói, kỳ[, người dùng, GB])** | Mua gói trả phí qua **sandbox** bằng người mua ghi ở cột; xong → nếu cột ghi hạn khác tự nhiên thì Dev E-01 đặt lại hạn. Phát sinh **tin dựng** (bỏ qua) |
| **H1** | Gói hết hạn **T−1**, **chưa ai mở workspace** (nhóm Job — không mở WS sau khi đặt hạn) |
| **H2** | Gói hết hạn **T−2** (hoặc ngày ghi) **và đã về Miễn phí**: E-01 đặt hạn → chủ mở workspace **1 lần** (hệ thống đưa về Miễn phí, FR-11) → xác nhận gói hiện Miễn phí → đóng. *"Gói trước" kỳ vọng = ngày hạn đã đặt* |
| **N(gói, hạn)** | **Gói nội bộ đặt** bằng công cụ E-07 (không qua đơn, không có kỳ) hết hạn đúng ngày ghi |
| **M(gói, 30 ngày)** | Workspace tạo bằng **mã ưu đãi tặng gói** (E-08), sau đó E-01 đặt hạn nếu cần |
| **DN(n, GB)** | Doanh nghiệp n người dùng, GB dung lượng (E-14) |
| **T+k, T−k** | Ngày cách T k ngày; hạn còn: **T+60** (còn hạn ngắn), **T+180** (còn hạn dài) |
| `_b`, `_c` | Case cần thêm Company **cùng trạng thái** → dùng bản sao đặt tên `<tên>_b`, `<tên>_c` (ghi SEED-LOG); **kỳ ưu đãi luôn Company mới**. Danh sách bản sao thực dùng ở file case gộp: §3.6 "Company bản sao" |

*Mỗi case giao dịch tiêu hao Company (trạng thái đổi sau khi mua) → mỗi case dùng Company riêng; **kỳ ưu đãi dùng một lần ở mức workspace** (`APP002:204, :211`) → mỗi case kỳ ưu đãi dùng Company **mới** (C-13…C-16, C-34, C-35, C-69).*

### 3.6 Danh mục Company seed (tên cố định — Expected viết `"name": "<tên>"`)

Cột "Chủ / mua": chủ workspace / người mua (tài khoản §3.4; người mua ≠ chủ thì thêm người mua vào workspace làm thành viên). **companyId do môi trường cấp** — ghi vào SEED-LOG (§3.7); Expected viết `"companyId": <companyId của C-nn ở SEED-LOG>`.

**P1 — giao dịch (C-01…C-30)**

| Mã | Tên Company (`name`) | Chủ / mua | Trạng thái ban đầu | Thao tác → kết quả kỳ vọng | AC / Mẫu |
| --- | --- | --- | --- | --- | --- |
| C-01 | `BNDG_01_NangLanDau` | U-01 / U-01 | F | Mua Cá nhân 6 tháng → **Nâng gói** "Miễn phí → Cá nhân", Kỳ "6 tháng"; không Gói trước / Người dùng / Dung lượng | AC-01, Mẫu 1 |
| C-02 | `BNDG_02_NangLenDoanhNghiep` | U-01 / U-04 | P(Đội nhóm, 12), còn hạn tự nhiên | Mua DN 12 tháng, 4 người dùng, 60 GB → Nâng "Đội nhóm → Doanh nghiệp"; không Gói trước | AC-02, Mẫu 3 |
| C-03 | `BNDG_03_NangKemDoiKy` | U-01 / U-03 | P(Cá nhân, 6), còn hạn | Mua Đội nhóm 12 tháng → **Nâng** (không phải Đổi kỳ), Kỳ "12 tháng" | AC-03, Mẫu 2 |
| C-04 | `BNDG_04_NangSauHetHan` | U-09 / U-09 | P(Cá nhân, 6) → **H2** (T−2) | Mua Đội nhóm 12 → Nâng "Cá nhân → Đội nhóm" + "⏳ Gói trước: Cá nhân, hết hạn (T−2)" | AC-04, Mẫu 4, BR-14 |
| C-05 | `BNDG_05_GiaHanSauHetHan` | U-01 / U-01 | P(Đội nhóm, 12) → H2 | Mua lại Đội nhóm 12 → **Gia hạn**, 1 tên gói + Gói trước; **không** "Nâng: Miễn phí → Đội nhóm" | AC-05, Mẫu 5 |
| C-06 | `BNDG_06_GiaHanDNSauHetHan` | U-01 / U-05 | P(DN, 12, 4, 60) → H2 | Mua lại DN 12, 4 người, 60 GB (không đổi) → Gia hạn; Người dùng / Dung lượng 1 giá trị | Mẫu 6 |
| C-07 | `BNDG_07_DoiKySauHetHan` | U-01 / U-03 | P(Đội nhóm, 12) → H2 | Mua Đội nhóm 6 → **Đổi kỳ** Kỳ "12 tháng → 6 tháng" + Gói trước | AC-06, Mẫu 7 |
| C-08 | `BNDG_08_DoiKyTangNguoiDung` | U-01 / U-03 | P(DN, 6, 4, 60), hạn T+60 | Mua DN 12, 6 người, 60 GB cùng đơn → Đổi kỳ "6 tháng → 12 tháng", "Người dùng: 4 → 6"; không Gói trước | AC-10, Mẫu 8 |
| C-09 | `BNDG_09_HaGoiSauHetHan` | U-09 / U-09 | P(Đội nhóm, 12) → H2 | Mua Cá nhân 6 → **Hạ gói** "Đội nhóm → Cá nhân" + Gói trước; không "Nâng: Miễn phí → Cá nhân" | AC-07, Mẫu 9 |
| C-10 | `BNDG_10_MuaThemNguoiDung` | U-01 / U-03 | P(DN, 12, 4, 60) + E-01 hạn **T+180** | Mua DN 12, 6 người, 60 GB → **Mua thêm** (không Gia hạn): "Người dùng: 4 → 6", "Dung lượng: 60 GB", Hết hạn = ngày mua + 12 tháng, Số tiền = số trên đơn (đã trừ phần còn lại); không Gói trước | AC-08, Mẫu 10, FR-06 |
| C-11 | `BNDG_11_MuaThemDungLuong` | U-01 / U-04 | như C-10 | Mua DN 12, 4 người, 100 GB → "Dung lượng: 60 GB → 100 GB", "Người dùng: 4" | Mẫu 11 |
| C-12 | `BNDG_12_MuaThemCaHai` | U-09 / U-09 | như C-10 | Mua DN 12, 6 người, 100 GB → cả hai dòng "cũ → mới" | AC-09, Mẫu 12 |
| C-13 | `BNDG_13_UuDaiThangDau` | U-06 / U-06 | **F** + E-15 (Company mới) | Mua Cá nhân **1 tháng ưu đãi** → Nâng, Kỳ "1 tháng (ưu đãi lần đầu)", Hết hạn = +1 tháng | AC-11, Mẫu 13, BR-13 |
| C-14 | `BNDG_14_SauThangUuDai` | U-08 / U-08 | F + E-15 → mua Cá nhân 1 tháng ưu đãi (dựng) | **Cùng ngày** mua Cá nhân 6 → **Đổi kỳ** "1 tháng (ưu đãi lần đầu) → 6 tháng", **không** Gói trước (còn hạn, GA-01) | AC-23, Mẫu 20 |
| C-15 | `BNDG_15_SauUuDaiHetHan` | U-08 / U-08 | như C-14 → E-01 hạn T−2 → H2 | Mua Cá nhân 6 → Đổi kỳ (BR-13) + "⏳ Gói trước: Cá nhân, hết hạn (T−2)" | BR-13, BR-03 |
| C-16 | `BNDG_16_SauSauThangCong1` | U-09 / U-09 | F + E-15 + **E-16** (đăng ký qua đối tác) | Mua Đội nhóm 6 tháng **+ 1 tháng ưu đãi** → Nâng, Kỳ "6 tháng + 1 tháng ưu đãi", Hết hạn = +7 tháng; **Số tiền `Chờ Q-19`** | AC-12, Mẫu 14, Q-19 |
| C-17 | `BNDG_17_MuaSauGoiTang` | U-08 / U-08 | **M(Cá nhân, 30 ngày)** → hạn T−2 → H2 | Mua Cá nhân 6 → Nâng "**Miễn phí** → Cá nhân"; không Gói trước (gói tặng không tính, GA-03) | AC-19, FR-10, BR-14 |
| C-18 | `BNDG_18_GiaHanSauNoiBoDat` | U-01 / U-01 | **N(Đội nhóm, T−2)** → H2 | Mua Đội nhóm 12 → **Gia hạn** (không xét Đổi kỳ) + "⏳ Gói trước: Đội nhóm (nội bộ đặt), hết hạn (T−2)" | AC-21, Mẫu 18, BR-04 |
| C-19 | `BNDG_19_GiamNguoiDungSauHetHan` | U-01 / U-03 | P(DN, 12, 6, 60) → H2 | Mua DN 12, 4 người, 60 GB → Gia hạn, "Người dùng: 6 → 4" | AC-22, Mẫu 19 |
| C-20 | `BNDG_20_ChuyenKhoanSaiNoiDung` | U-01 / U-09 (tạo đơn) | F | U-09 tạo đơn Cá nhân 6, **chuyển khoản sai nội dung** (đơn chờ); ≥ 10 phút sau nội bộ **kích hoạt đúng đơn** (E-07) → 1 tin Nâng như khách tự mua, liên hệ U-09 (`*******109`), Thời gian = **lúc kích hoạt** (không phải lúc tạo đơn) | AC-27, FR-08 |
| C-21 | `BNDG_21_NoiBoDN_MuaLon` | U-01 / U-03 | **N(DN, 4, 60 GB, T+60)** | Mua DN 12, 6 người, 60 GB → **`Chờ Q-02`** (Mua thêm hay Gia hạn) | Q-02, M-01 |
| C-22 | `BNDG_22_NoiBoDN_MuaNho` | U-01 / U-03 | N(DN, 6, 100 GB, T+60) | Mua DN 12, 4 người, 60 GB (nhỏ hơn) → `Chờ Q-02` | Q-02 |
| C-23 | `BNDG_23_NoiBoDN_MuaBang` | U-09 / U-09 | N(DN, 4, 60 GB, T+60) | Mua DN 12, 4 người, 60 GB (bằng) → `Chờ Q-02` | Q-02 |
| C-24 | `BNDG_24_GiaHanKhiConHan` | U-01 / U-01 | P(Đội nhóm, 12) + hạn T+60 | Mua lại Đội nhóm 12 → Gia hạn (loại tin + không Gói trước khẳng định, nhóm **A** `[BNDG_020]`); **ngày Hết hạn = ngày hệ thống hiển thị** (ghi cách tính vào Actual, Q-21). Bản sao `C-24_b` (hạn = **T**) cho `[BNDG_021]` | Q-21, GA-01 (nhóm A) |
| C-25 | `BNDG_25_DNConHanBangNhau` | U-01 / U-03 | P(DN, 12, 4, 60) hạn T+60 | Mua DN 12, 4, 60 (bằng nhau) → **Gia hạn** (GA-10, BR-01 #6); hệ thống chặn thì ghi Actual — nhóm **A** `[BNDG_022]` (vế loại tin theo chữ BR-01 #6); vế "tăng người dùng, giảm dung lượng" ở nhóm B `[BNDG_125]` | Q-08, GA-10 |
| C-26 | `BNDG_26_HaGoiKhiConHan` | U-09 / U-09 | P(Đội nhóm, 12) còn hạn | Mua Cá nhân 6 (nếu hệ thống cho) → ĐO & GHI tin; chặn → ghi Actual | Q-07 (B) |
| C-27 | `BNDG_27_GoiCuoiCungLichSu` | U-01 / U-01 | Mua P(Cá nhân,6) → H2 (T−10) → mua Đội nhóm 12 (dựng, Nâng) → hạn T−2 → H2 | Mua Cá nhân 6 → **Hạ gói** "Đội nhóm → Cá nhân", Gói trước = **Đội nhóm** (gói cuối cùng, không phải Cá nhân), hết hạn (T−2) | BR-14, GA-04 |
| C-28 | `BNDG_28_DoiKyKhiNoiBoDat` | U-01 / U-01 | N(Đội nhóm, T−2) → H2 | Mua Đội nhóm **6** → **Gia hạn** (không Đổi kỳ dù khác kỳ nào) + Gói trước (nội bộ đặt) | BR-01 #4/#6 |
| C-29 | `BNDG_29_HaGoiSauNoiBoDat` | U-09 / U-09 | N(Đội nhóm, T−2) → H2 | Mua Cá nhân 6 → Hạ gói, "⏳ Gói trước: Đội nhóm (nội bộ đặt), hết hạn (T−2)" | FR-04, BR-04 |
| C-30 | `BNDG_30_NangSauNoiBoDat` | U-09 / U-09 | N(Cá nhân, T−2) → H2 | Mua Đội nhóm 12 → Nâng "Cá nhân → Đội nhóm" + Gói trước (nội bộ đặt) | GA-03, Q-03 |

**P2 — Hết hạn (Job) + không gửi (C-31…C-59)** — hạn H1 = T−1 trừ khi ghi khác; Job chạy ở slot S2 (tự nhiên) hoặc S3 (thủ công)

| Mã | Tên Company | Chủ | Trạng thái ban đầu | Thao tác → kết quả kỳ vọng | AC / Mẫu |
| --- | --- | --- | --- | --- | --- |
| C-31 | `BNDG_31_HetHanDoiNhom12` | U-01 | P(Đội nhóm, 12) → **H1** | **Job tự nhiên 08:00 (S2)** → 1 tin "⌛ GÓI HẾT HẠN": Gói "Đội nhóm", Kỳ "12 tháng", "Hết hạn: (T−1)", "Số điện thoại chủ workspace: `*******101`", **không** Số tiền; trạng thái WS **không đổi** (không mở WS) | AC-13, Mẫu 15, FR-05 |
| C-32 | `BNDG_32_HetHanCaNhan6Email` | U-06 | P(Cá nhân, 6) → H1 | Job thủ công → Kỳ "6 tháng", "Email chủ workspace: `p***@testmail.gopany.test`" | FR-05, BR-07 |
| C-33 | `BNDG_33_HetHanDoanhNghiep` | U-01 (thành viên thêm: **U-03, U-09**) | P(DN, 12, 4, 60) → H1 | Job → có "Người dùng: 4", "Dung lượng: 60 GB" (GA-07), không Số tiền | GA-07, BR-03 |
| C-34 | `BNDG_34_HetHanUuDai1Thang` | U-08 | F + E-15 → mua Cá nhân 1 tháng ưu đãi (dựng) → H1 | Job → Kỳ "1 tháng (ưu đãi lần đầu)" (GA-06) | GA-06, BR-13 |
| C-35 | `BNDG_35_HetHan6Cong1` | U-09 | như C-16 → H1 | Job → Kỳ "6 tháng + 1 tháng ưu đãi" (GA-06); Blocked nếu thiếu E-16 | GA-06, Q-19 |
| C-36 | `BNDG_36_HetHanGoiTang` | U-06 | **M(Cá nhân, 30 ngày)** | (1) tạo WS bằng mã, chờ ≥ 5 phút: **không** có tin (FR-10); (2) E-01 hạn T−1 → Job → tin Hết hạn "🎁 Nguồn gói: Mã ưu đãi", **không** dòng Kỳ | AC-18, Mẫu 16 |
| C-37 | `BNDG_37_HetHanNoiBoDat` | U-01 | **N(Đội nhóm, T+30)** lúc dựng → E-01 lùi hạn về **T−1** (đặt gói đã quá hạn ngay từ đầu không tự nhiên; dựng 2 bước để quan sát vế "lúc đặt không có tin") | (1) lúc nội bộ đặt hạn T+30: **không** tin (FR-09); (2) Dev E-01 lùi hạn về T−1 (không ai mở WS) → Job → tin "🎁 Nguồn gói: Nội bộ đặt", không Kỳ | AC-20, Mẫu 17, AC-28 |
| C-38 | `BNDG_38_HetHanRoiVeMienPhi` | U-01 | như C-31 | Job → 1 tin; chủ mở WS → về Miễn phí; chờ ≥ 5 phút: **không** thêm tin | AC-14, FR-11 |
| C-39 | `BNDG_39_QuaHanTruocMoc` | U-01 | P(Đội nhóm, 12) → hạn **T−3** | **Dev đặt mốc "ngày tính năng chạy" = T** (E-02), Job thủ công ngày T → **không** tin cho C-39; khôi phục mốc | AC-15, GA-12, BR-15 |
| C-40 | `BNDG_40_QuaHanSatMoc` | U-09 | P(Đội nhóm, 12) → hạn **T−1** | Cùng mốc = T: biên "quá hạn trước ngày chạy" gồm ngày T−1 hay không → `Chờ Q-15` | Q-15 (biên) |
| C-41 | `BNDG_41_MuaLaiTruocGioJob` | U-01 / U-01 | P(Đội nhóm, 12) → H1 | **Trước 07:55** U-01 mua lại Đội nhóm 12 → tin Gia hạn (+ Gói trước hết hạn T−1); Job 08:00 → **chỉ** tin giao dịch, **không** tin Hết hạn | AC-16 |
| C-42 | `BNDG_42_NoiBoGiaHanHoTruocJob` | U-01 | P(Đội nhóm, 12) → H1 | Nội bộ gia hạn hộ (E-07) trước 07:55; Job → **không** tin Hết hạn, **không** tin gia hạn | AC-17, FR-09 |
| C-43 | `BNDG_43_HetHanSauNoiBoGiaHanHo` | U-01 | P(Đội nhóm, 12) → nội bộ gia hạn hộ → hạn T−1 | Lúc gia hạn hộ không tin; Job → tin Hết hạn: Nguồn gói / Kỳ → `Chờ Q-04` | Q-04, M-07 |
| C-44 | `BNDG_44_HetHanSauNoiBoDoiGoi` | U-09 | P(Cá nhân, 6) → nội bộ đổi sang Đội nhóm → hạn T−1 | → `Chờ Q-04` | Q-04 |
| C-45 | `BNDG_45_HetHanSauNoiBoTangGoi` | U-01 | F → nội bộ "tặng gói" Cá nhân → hạn T−1 | Lúc tặng không tin; Job → `Chờ Q-04` (nhóm nào của Nguồn gói) | Q-04 |
| C-46 | `BNDG_46_HetHanSauNoiBoThemSoLuong` | U-09 | P(DN, 12, 4, 60) → nội bộ thêm số lượng hộ → hạn T−1 | Lúc thêm không tin; Job → `Chờ Q-04` | Q-04 |
| C-47 | `BNDG_47_JobChayLai` | U-01 | như C-31 (slot S3) | Job thủ công 2 lần cùng ngày → **tổng 1 tin** | AC-31, NFR-03 |
| C-48 | `BNDG_48_KhongChayBu` | U-01 | P(Đội nhóm, 12) → hạn **T−2** đặt **sau** lần Job tự nhiên T−1 (mô phỏng ngày lỡ) | Job ngày T → **không** tin (không chạy bù) | BR-15 |
| C-49 / C-50 | `BNDG_49_CungNgayA` / `BNDG_50_CungNgayB` | U-01 / U-06 | P(Cá nhân, 6) / P(Đội nhóm, 12) → H1 | Job → **2 tin riêng**, mỗi Company 1 tin (không gom) | NFR-01 |
| C-51 | `BNDG_51_HetHanDungNgay` | U-01 | P(Đội nhóm, 12) → hạn **T** (hôm nay) | Job ngày T → **không** tin (còn hạn hết ngày, GA-01); Job ngày giả T+1 → 1 tin "Hết hạn: (T)" | GA-01, BR-15 |
| C-52 | `BNDG_52_ChuaThanhToan` | U-01 | F | Bấm Nâng cấp Cá nhân 6, đóng trang thanh toán → không tin | AC-25, FR-07 |
| C-53 | `BNDG_53_ThanhToanThatBai` | U-01 | F | Sandbox giả lập thất bại (E-06) → không tin | AC-25 |
| C-54 | `BNDG_54_BoDoGiuaChung` | U-09 | F | Tạo đơn, thoát giữa chừng, chờ → không tin | FR-07 |
| C-55 | `BNDG_55_QRHetHan` | U-01 / U-09 | F | Tạo đơn t0; chuyển tiền sau **t0 + 20 phút** (QR 15 phút đã hết) → không tin cho đơn đó; gói có kích hoạt hay không ghi Actual | AC-26 |
| C-56 | `BNDG_56_NoiBoTaoDonMoi` | U-01 | F | Nội bộ tạo đơn mới thay khách + kích hoạt → không tin | AC-28 |
| C-57 | `BNDG_57_NoiBoDoiGoi` | U-09 | N(Cá nhân, T+60) | Nội bộ đổi sang Đội nhóm → không tin | AC-28, FR-09 |
| C-58 | `BNDG_58_NoiBoThemSoLuong` | U-01 | P(DN, 12, 4, 60) còn hạn | Nội bộ thêm người dùng hộ → không tin | FR-09 |
| C-59 | `BNDG_59_NoiBoTangGoi` | U-09 | F | Nội bộ tặng gói → không tin | FR-09 |

**P3 — nội dung + che liên hệ (C-61…C-80)**

| Mã | Tên Company | Chủ / mua | Trạng thái ban đầu | Thao tác → nội dung kiểm | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| C-61 | `BNDG_61_MaTranNangDoiNhom` | U-01 / U-01 | F | Mua Đội nhóm 12 → Nâng: **không** Gói trước, Người dùng, Dung lượng; đủ dòng theo thứ tự BR-03 | BR-03 NT-01 |
| C-62 | `BNDG_62_MaTranNangDNSauHetHan` | U-01 / U-03 | P(Cá nhân, 6) → H2 | Mua DN 12, 4, 60 → Nâng **đầy đủ nhất**: Gói trước + Người dùng + Dung lượng + Số tiền + thứ tự | BR-03 |
| C-63 | `BNDG_63_MaTranGiaHanDNKhongDoi` | U-01 / U-01 | P(DN, 12, 4, 60) → H2 | Mua lại DN 12, 4, 60 → "Người dùng: 4" / "Dung lượng: 60 GB" (1 giá trị) | BR-03 NT-02 |
| C-64 | `BNDG_64_MaTranDoiKyDN` | U-09 / U-09 | P(DN, 6, 4, 60) → H2 | Mua DN 12, 4, 60 → Đổi kỳ "6 tháng → 12 tháng", Người dùng 1 giá trị | BR-03 NT-03 |
| C-65 | `BNDG_65_MaTranHaDNXuongDoiNhom` | U-01 / U-03 | P(DN, 12, 4, 60) → H2 | Mua Đội nhóm 12 → Hạ gói "Doanh nghiệp → Đội nhóm", **không** dòng Người dùng / Dung lượng (gói mới không phải DN) | BR-03 NT-04 |
| C-66 | `BNDG_66_MaTranMuaThem` | U-09 / U-09 | P(DN, 12, 4, 60) hạn T+180 | Mua DN 12, 6, 100 → Mua thêm: không Gói trước; "4 → 6", "60 GB → 100 GB"; Hết hạn tính lại từ ngày mua | BR-03, BR-06 |
| C-67 | `BNDG_67_MaTranHetHan` | U-06 | P(Đội nhóm, 12) → H1 | Job thủ công → Hết hạn: không Gói trước / Người dùng / Số tiền / Nguồn gói (gói trả phí); thứ tự | BR-03 NT-05 |
| C-68 | `BNDG_68_DinhDangSoTienLon` | U-01 / U-01 | F | Mua Đội nhóm 12 (số tiền ≥ 1.000.000) → chấm nghìn đúng, hậu tố " đ", **bằng Tổng thanh toán của đơn** | BR-05, GA-05 |
| C-69 | `BNDG_69_DinhDangSoTienNho` | U-06 / U-06 | F + E-15 | Mua Cá nhân 1 tháng ưu đãi (số tiền nhỏ) → định dạng | BR-05 |
| C-70 | `BNDG_70_NgayHetHan6Thang` | U-01 / U-01 | F | Mua Cá nhân 6 → Hết hạn = ngày kích hoạt + 6 tháng (dd/MM/yyyy) | BR-06 |
| C-71 | `BNDG_71_NgayHetHan12Thang` | U-09 / U-09 | F | Mua Đội nhóm 12 → + 12 tháng | BR-06 |
| C-72 | `BNDG_72_ThoiGianNuaDem` | U-01 / U-01 | F | Kích hoạt trong **23:55–23:59 hoặc 00:00–00:05 (VN)** (slot S5) → Thời gian theo **giờ VN**, ngày đúng | BR-08 |
| C-73 | `BNDG_73_NhanVienMuaChuHetHan` | U-01 / U-03 | F, U-03 là thành viên | U-03 mua Cá nhân 6 → tin mua "Email người mua: `n***@testmail.gopany.test`"; hạn T−1 → Job → tin Hết hạn "Số điện thoại chủ workspace: `*******101`", **không** Email U-03 | AC-29 |
| C-74 | `BNDG_74_SDTDang84` | U-02 / U-02 | F | Mua Cá nhân 6 → "Số điện thoại người mua: `*******102`", không dòng Email | AC-33 |
| C-75 | `BNDG_75_Google` | U-04 / U-04 | F | Mua Cá nhân 6 → "Email người mua: `t***@gmail.com`", **không** dòng SĐT | AC-34 |
| C-76 | `BNDG_76_AppleAnEmail` | U-05 / U-05 | F | Mua Cá nhân 6 → Email dòng che theo **relay đã ghi** | BR-07, Mẫu 6 |
| C-77 | `BNDG_77_EmailCoSDT` | U-10 / U-10 | F | Mua Cá nhân 6 → chỉ "Email người mua" (đúng 1 dòng liên hệ) | BR-07, Q-14 |
| C-78 | `BNDG_78_Email1KyTu` | U-11 / U-11 | F | Mua → `a***@testmail.gopany.test` | BR-07 |
| C-79 | `BNDG_79_SDTNgoaiMau` | U-12 / U-12 | F | Mua → ĐO & GHI (GA-09) | Q-14 (B) |
| C-80 | `BNDG_80_MarkdownRender` | U-01 / U-01 | F | Mua Cá nhân 6 → so văn bản gốc vs hiển thị (dấu \* có bị mất không) | Q-10, GA-08 (B) |

**P4 — channel / môi trường / Company / lỗi / NFR (C-81…C-114)**

| Mã | Tên Company | Chủ / mua | Trạng thái ban đầu | Thao tác → kết quả kỳ vọng | AC / dùng cho |
| --- | --- | --- | --- | --- | --- |
| C-81 / C-82 / C-83 / C-84 | `BNDG_81_MoiTruongDev` / `BNDG_82_MoiTruongStaging` / `BNDG_83_MoiTruongPreProd` / `BNDG_84_MoiTruongProd` | U-01 (mỗi môi trường tạo tài khoản + Company riêng, cùng tên U-01) | F, **trên môi trường tương ứng** | Mua Cá nhân 6 (sandbox) → tin vào đúng channel, dòng đầu "🌐 Môi trường: {Dev / Staging / PreProduction / Production}". **C-84 = chỉ quan sát giao dịch thật / Dev hỗ trợ** (§3.1) | AC-35, PRE-01…03, DoD-03 |
| C-85 | `BNDG_85_Gopany_AVZ` | U-07 chủ cả hai | F, Company **mặc định** của U-07 | (cặp với C-86) | AC-37 |
| C-86 | `BNDG_86_Shop_HoaMai` | U-07 | F | U-07 chuyển sang workspace C-86, mua Cá nhân 6 → tin `companyId` + `name` của **C-86**, không phải C-85. Case thứ hai đảo thứ tự (mặc định C-86, mua ở C-85) | AC-37, BR-12 |
| C-87 | `BNDG_87_HetHanKhacMacDinh` | U-07 | P(Đội nhóm, 12) → H1; U-07 đang mở workspace C-85 | Job → tin Hết hạn `companyId` / `name` của **C-87**; liên hệ chủ `*******107` | AC-38 |
| C-88 | `BNDG_Cửa_Hàng_Mai_Hương` *(tên thực duy nhất — không còn nhãn `BNDG_88_TenTiengViet`)* | U-01 / U-01 | F | Tên có dấu tiếng Việt → giữ nguyên, không che — nhóm **A** `[BNDG_108]` | AC-39, BR-12 |
| C-89 | `BNDG_89` + khoảng trắng + chữ `Mai` đặt giữa một cặp dấu ngoặc kép *(mô tả bằng lời; không còn nhãn `BNDG_89_TenCoNgoacKep`)* | U-01 / U-01 | F | ĐO & GHI escape trong dòng `"name"` — nhóm B `[BNDG_139]` | Q-17 (B) |
| C-90 | `BNDG_90` + dấu gạch dưới + chữ `Mai` đặt giữa hai cặp dấu sao *(mô tả bằng lời; không còn nhãn `BNDG_90_TenCoKyTuMarkdown`)* | U-01 / U-01 | F | ĐO & GHI hiển thị Markdown vs văn bản gốc — nhóm B `[BNDG_140]` | Q-17, Q-10 (B) |
| C-91 | `BNDG_91_TenRatDai_` + chuỗi lặp tới tổng **120 ký tự** | U-01 / U-01 | F | ĐO & GHI (cắt / xuống dòng?) — nhóm B `[BNDG_141]` | Q-17 (B) |
| C-92 | `BNDG_92_TenEmoji_` + 1 emoji | U-01 / U-01 | F | ĐO & GHI — nhóm B `[BNDG_141]` | Q-17 (B) || C-93 | `BNDG_93_WebhookLoi` | U-01 / U-01 | F | **Webhook tắt / sai (E-04)** → mua Cá nhân 6 thành công, gói kích hoạt, khách đi tiếp bình thường, **không** tin, **không** gửi lại; log lỗi đủ trường (E-05); sau khôi phục webhook **không** tin bù | AC-32, FR-12, BR-09 |
| C-94 | `BNDG_94_MattermostKhongPhanHoi` | U-09 / U-09 | F | Mattermost không phản hồi / timeout (E-04): thời gian hoàn tất thanh toán và kích hoạt **không bất thường**; khách không thấy lỗi | NFR-02, FR-12 |
| C-95 | `BNDG_95_HetHanGuiLoi` | U-01 | P(Đội nhóm, 12) → H1 | Job khi webhook lỗi → Job **hoàn tất**, WS không đổi, log lỗi; Q-16: chạy lại Job sau khôi phục → ĐO & GHI | FR-12, Q-16 (B) |
| C-96 | `BNDG_96_CallbackLap` | U-01 / U-01 | F | Mua Cá nhân 6; E-03 bắn callback **2 lần thêm** cho cùng mã giao dịch → **1 tin** | AC-30, NFR-03 |
| C-97 | `BNDG_97_CallbackLapSauLoi` | U-09 / U-09 | F | Giao dịch khi webhook lỗi → khôi phục → callback lặp → có tin bù không → ĐO & GHI | Q-16 (B) |
| C-98 | `BNDG_98_GuiNgay` | U-01 / U-01 | F | Quay màn hình có đồng hồ: kích hoạt → tin trong ≤ 1 phút; Thời gian trong tin lệch ≤ 1 phút so với lịch sử gói | NFR-01, GA-13 |
| C-99…C-123 | `BNDG_BULK_01` … `BNDG_BULK_25` (Dev seed) | U-13…U-37 | P(Cá nhân, 6) → H1 (cùng ngày) | Job → **25 tin riêng** (không gom), Job không treo; Gopany vẫn dùng được trong lúc chạy | NFR-04 (perf-smoke) |
| C-124 | `BNDG_124_RegressionMuaGoi` | U-01 / U-01 | F | Luồng Bảng giá → chọn gói → thanh toán → kích hoạt đúng như trước khi có bot (bot bật, và bot lỗi) | DoD-05 |
| C-125 | `BNDG_125_RegressionHetHanKhoaNhanSu` | U-09 (thành viên thêm: **U-01, U-03, U-06** → đủ 4 thành viên) | P(DN, 12, 4, 60) + đủ 4 thành viên → H1 | Job (tin) → chủ mở WS → về Miễn phí + khóa nhân sự vượt giới hạn **như hiện tại**, **không** tin thêm | DoD-04, DoD-05, `BND:61` |
| C-126 / C-127 | `BNDG_126_GanNhauA` / `BNDG_127_GanNhauB` | U-01 / U-09 | F | Exploratory: 2 giao dịch kích hoạt cách nhau vài giây → 2 tin đúng Company | charter (B) |
| C-128 | `BNDG_128_Job2359` | U-01 | F | Exploratory: giao dịch 23:59:50 → 00:00:xx, ngày + giờ VN | charter (B) |

*C-60 để trống có chủ đích (khoảng đệm giữa P2 và P3); cần Company thêm cùng trạng thái → bản sao `_b`, `_c`, không đổi mã gốc (danh sách bên dưới).*

*Quy ước tên C-88…C-92 (chốt khi gộp, 23/12):* mỗi Company **một tên duy nhất** = tên ở cột "Thao tác" của dòng trên (C-88 `BNDG_Cửa_Hàng_Mai_Hương`; C-89…C-92 mô tả bằng lời); nhãn mã `BNDG_88_TenTiengViet`… **bỏ**. Tên thực đã tạo ghi vào SEED-LOG; Expected `"name"` của `[BNDG_108]`, `[BNDG_139]`…`[BNDG_141]` viết theo tên thực.

**Company đệm + quy ước [ĐỆM] / [KHÔNG-MỞ]** (áp toàn feature trong cửa sổ S0 → S2 / S6; lý do: U-01 là chủ hầu hết Company BNDG — nếu web tự mở workspace gần nhất khi đăng nhập, một Company H1 có thể bị đưa về Miễn phí trước Job):

| Mã | Tên Company | Chủ | Trạng thái | Vai trò |
| --- | --- | --- | --- | --- |
| *(dùng lại)* C-52 | `BNDG_52_ChuaThanhToan` | U-01 | F, giữ F suốt Round | Đệm cho U-01 |
| *(dùng lại)* C-54 | `BNDG_54_BoDoGiuaChung` | U-09 | F, giữ F suốt Round | Đệm cho U-09 |
| **DEM-U06** | `BNDG_DEM_U06` | U-06 | F, **không mua** | Đệm cho U-06 (chủ Company H1 như C-32, C-67, C-50) |
| **DEM-U08** | `BNDG_DEM_U08` | U-08 | F, **không mua** | Đệm cho U-08 (chủ Company H1 như C-34) |
| **DEM-U03** | `BNDG_DEM_U03` | U-03 | F, **không mua** | Đệm cho U-03 (thành viên Company H1 như C-33, C-125) |

**[KHÔNG-MỞ]:** từ lúc Company bị đặt hạn ≤ T−1 tới khi case cho phép, **không ai** (chủ, thành viên, QA, Dev) mở workspace đó; tra cứu gói / thành viên chỉ qua công cụ nội bộ E-07. **[ĐỆM]:** trước khi đặt hạn H1, mỗi tài khoản liên quan chuyển sang Company đệm ở bảng trên rồi mới đăng xuất (bước S0, §3.3).

**Company bản sao `_b` / `_c`** (35 bản sao khai trong file case gộp; ghi từng bản sao vào SEED-LOG, cột "ghi chú"). "Khác" = trạng thái dựng **khác** Company gốc (planner thêm seed mới); "Cùng" = như gốc (§3.5).

| Bản sao | Tên Company | Trạng thái dựng | Gốc? | Case |
| --- | --- | --- | --- | --- |
| C-03_b | `BNDG_03_NangKemDoiKy_b` | U-01 / U-01, P(Cá nhân, **12**) còn hạn | **Khác** | `[BNDG_004]` |
| C-05_b | `BNDG_05_GiaHanSauHetHan_b` | như C-05 (P(Đội nhóm, 12) → T−2 → H2); U-03 là thành viên | Cùng | `[BNDG_040]` |
| C-06_b | `BNDG_06_GiaHanDNSauHetHan_b` | như C-06 | Cùng | `[BNDG_016]` |
| C-09_b | `BNDG_09_HaGoiSauHetHan_b` | như C-09 | Cùng | `[BNDG_030]` |
| C-13_b | `BNDG_13_UuDaiThangDau_b` | như C-13 (F + E-15) | Cùng | `[BNDG_012]` |
| C-14_b | `BNDG_14_SauThangUuDai_b` | như C-14 | Cùng | `[BNDG_027]` |
| C-16_b | `BNDG_16_SauSauThangCong1_b` | F + E-15 + E-16, mua Đội nhóm "6 tháng + 1 tháng ưu đãi" trong ngày T (Gia hạn so như 6 tháng) | Cùng | `[BNDG_023]` |
| **C-16_c** | `BNDG_16_SauSauThangCong1_c` | như C-16 (F + E-15 + E-16); **đổi từ `C-16_b` của P3 khi gộp** vì trùng tên `C-16_b` của P1, khác mục đích (Q-13: mua 6 + 1 rồi 12 tháng) | Cùng | `[BNDG_131]` |
| C-17_b | `BNDG_17_MuaSauGoiTang_b` | U-08 / U-08, M(Cá nhân, 30 ngày) **còn hạn** (mã E-08 thứ ba) | **Khác** | `[BNDG_008]` |
| C-21_b | `BNDG_21_NoiBoDN_MuaLon_b` | U-01 / U-03, N(DN, 4, 60 GB, **T−2**) → H2 | **Khác** | `[BNDG_019]` |
| C-24_b | `BNDG_24_GiaHanKhiConHan_b` | U-01 / U-01, P(Đội nhóm, 12) hạn **= T** | **Khác** | `[BNDG_021]` |
| C-25_b | `BNDG_25_DNConHanBangNhau_b` | như C-25 | Cùng | `[BNDG_125]` |
| C-38_b | `BNDG_38_HetHanRoiVeMienPhi_b` | như C-38 | Cùng | `[BNDG_126]` |
| C-41_b | `BNDG_41_MuaLaiTruocGioJob_b` | như C-41 | Cùng | `[BNDG_128]` |
| C-42_b | `BNDG_42_NoiBoGiaHanHoTruocJob_b` | như C-42 | Cùng | `[BNDG_050]` |
| C-53_b | `BNDG_53_ThanhToanThatBai_b` | như C-53 | Cùng | `[BNDG_066]` |
| C-55_b, C-55_c | `BNDG_55_QRHetHan_b` / `_c` | như C-55 | Cùng | `[BNDG_069]` / `[BNDG_127]` |
| C-63_b | `BNDG_63_MaTranGiaHanDNKhongDoi_b` | như C-63 | Cùng | `[BNDG_077]` |
| C-64_b | `BNDG_64_MaTranDoiKyDN_b` | như C-64 | Cùng | `[BNDG_080]` |
| C-70_b | `BNDG_70_NgayHetHan6Thang_b` | như C-70 | Cùng | `[BNDG_132]` |
| C-71_b | `BNDG_71_NgayHetHan12Thang_b` | như C-71 (dùng cho Gia hạn khi còn hạn) | Cùng | `[BNDG_078]` |
| C-74_b, C-75_b, C-76_b | `BNDG_74_SDTDang84_b`, `BNDG_75_Google_b`, `BNDG_76_AppleAnEmail_b` | như gốc (chủ workspace cho tin Hết hạn) | Cùng | `[BNDG_091]`, `[BNDG_093]`, `[BNDG_095]` |
| C-82_b, C-82_c | `BNDG_82_MoiTruongStaging_b` (chủ U-01), `_c` (chủ U-09) | F | Cùng | `[BNDG_102]`, `[BNDG_103]` |
| C-93_b | `BNDG_93_WebhookLoi_b` | chủ U-01, **U-03 là thành viên / người mua** (kiểm email trong log) | **Khác** | `[BNDG_111]` |
| C-94_b, C-94_c | `BNDG_94_MattermostKhongPhanHoi_b` / `_c` (chủ U-09) | F | Cùng | `[BNDG_133]` (`_b`; **`_c` = dự phòng**, chưa case nào dùng, không bắt buộc dựng) |
| C-96_b | `BNDG_96_CallbackLap_b` (chủ U-01) | F | Cùng | `[BNDG_114]` |
| C-96_c | `BNDG_96_CallbackLap_c` (chủ U-01) | dựng Cá nhân 6 tháng rồi H1 | **Khác** | `[BNDG_143]` |
| C-98_b, C-98_c | `BNDG_98_GuiNgay_b` / `_c` (chủ U-01) | F | Cùng | `[BNDG_133]` (`_b`; **`_c` = dự phòng**, chưa case nào dùng, không bắt buộc dựng) |
| C-127_b | `BNDG_127_GanNhauB_b` (chủ U-09) | F | Cùng | `[BNDG_117]` |

Bản sao **ưu đãi** (C-13_b, C-14_b, C-16_b, C-16_c) mỗi cái là Company **mới** (kỳ ưu đãi dùng một lần ở mức workspace). Bản sao khai nhưng chưa case nào dùng (C-94_c, C-98_c) — dựng dự phòng, không bắt buộc.

### 3.7 Cách ghi lại companyId (BNDG-SEED-LOG)

companyId do môi trường cấp, **không biết trước**. Mỗi lần dựng Company, QA ghi 1 dòng vào bảng **BNDG-SEED-LOG** (phần "Data lần chạy" của file test-run): `Mã C | Tên Company (đúng §3.6) | companyId thực | môi trường | người tạo / giờ tạo | gói + hạn hiện tại sau dựng | ghi chú (bản sao _b…)`. Lấy companyId theo thứ tự: (a) cài đặt / URL workspace nếu có; (b) công cụ nội bộ E-07; (c) **tin dựng** đầu tiên của Company trong channel (dòng `"companyId"`); (d) hỏi Dev. Không lấy được → `Blocked (môi trường)`. Expected trong case viết `"companyId": <companyId của C-nn ghi ở SEED-LOG>` và `"name": "<tên cột 2 §3.6>"` — **không** dùng companyId ví dụ của Mẫu (243, 518, 305…).

### 3.8 Cách tính Expected (không chép số ví dụ của Mẫu — GA-14)

1. **Loại tin (BR-01 + BR-14):** xét từ trên xuống, gặp điều kiện đầu đúng thì dừng. "Gói gần nhất" = gói trả phí / nội bộ đặt Company đang dùng, hoặc gói cuối cùng trước khi hết hạn; **gói tặng mã ưu đãi không tính**; chưa từng → Miễn phí (GA-03, GA-04).

   | Gói gần nhất → đơn mới | Loại |
   | --- | --- |
   | Miễn phí / chưa từng / chỉ gói tặng → gói trả phí bất kỳ | Nâng gói |
   | Mới **cao hơn** (thứ tự Miễn phí < Cá nhân < Đội nhóm < Doanh nghiệp, GA-02), không xét kỳ | Nâng gói |
   | Mới **thấp hơn**, không xét kỳ | Hạ gói |
   | Cùng gói, **kỳ khác** (kể cả DN đổi số lượng cùng đơn); **không xét** nếu gần nhất là nội bộ đặt; "6 + 1" = kỳ 6 | Đổi kỳ |
   | DN **còn hạn**, cùng gói, cùng kỳ, người dùng và/hoặc dung lượng **lớn hơn** | Mua thêm |
   | Cùng gói, cùng kỳ; hoặc cùng gói với gói nội bộ đặt (không xét kỳ); DN sau hết hạn số lượng ít hơn / nhiều hơn | Gia hạn |
   | Job tìm gói hết hạn hôm trước | Hết hạn |
   | Gói gần nhất là **nội bộ đặt DN còn hạn** + mua DN | **`Chờ Q-02`** |

2. **Dòng "⏳ Gói trước":** có khi gói gần nhất **đã hết hạn tại lúc mua** (hết hạn ≤ T−1; hết hạn = T là **còn hạn**, GA-01) cho Nâng / Gia hạn / Đổi kỳ; Hạ gói luôn có (BR-03); Mua thêm / Hết hạn không có. Ngày trong dòng = **ngày hạn QA đã đặt bằng E-01** (vd T−2 → dd/MM/yyyy); nội bộ đặt → thêm " (nội bộ đặt)" sau tên gói.
3. **Ngày "Hết hạn" sau mua = ngày kích hoạt (giờ VN, lấy từ đơn / lịch sử gói) cộng kỳ**, cùng ngày trong tháng: 6 tháng → +6 tháng; 12 tháng → +12; "1 tháng (ưu đãi lần đầu)" → +1 tháng; "6 tháng + 1 tháng ưu đãi" → **+7 tháng** (AC-12). **Mua thêm: cộng từ ngày MUA** (BR-06; Q-20 gửi BA). **Gia hạn / Đổi kỳ khi còn hạn: ngày hệ thống hiển thị** (Q-21 — Expected không tự tính, ghi cách tính thực quan sát). Luôn đối chiếu ngày trong tin = ngày hiển thị ở màn gói / lịch sử; lệch → Actual. *Minh hoạ (không phải dữ liệu): T = 08/03 → Cá nhân 6 tháng kích hoạt hôm nay → hết hạn 08/09; Gói trước đặt T−2 → "06/03".*
4. **Số tiền (GA-05, Q-05, Q-09):** = **"Tổng thanh toán" của đơn** ghi ở màn thanh toán **trước khi trả** (chụp lại, đối chiếu lịch sử đơn), VNĐ, dấu chấm ngăn nghìn, hậu tố " đ" (vd 12.345.000 đ). **Không** tự tính từ Bảng giá (VAT, giảm đối tác, trừ phần còn lại làm lệch). Chỉ kiểm hợp lý phụ: Mua thêm **nhỏ hơn** giá đầy đủ cùng gói / kỳ / số lượng mới (đã trừ phần còn lại). Q-19 (6 + 1): vế Số tiền `Chờ Q-19`.
5. **Thời gian ⏰ (BR-08, GA-13):** giao dịch = lúc gói kích hoạt (lịch sử gói) **± 1 phút**, GMT+7, `dd/MM/yyyy HH:mm:ss (VN)`; nội bộ kích hoạt (FR-08) = lúc kích hoạt, không phải lúc tạo đơn; Hết hạn = lúc Job gửi (S2: 08:00–08:05; thủ công: giờ chạy trong log ± 1 phút).
6. **Che liên hệ (BR-07):** theo cột "Chuỗi che kỳ vọng" §3.4; đúng **một** dòng — SĐT → dòng "Số điện thoại người mua" (tin giao dịch) / "Số điện thoại chủ workspace" (Hết hạn); Email / Google / Apple → dòng "Email …". Ca ngoài mẫu (GA-09, Q-14) → ĐO & GHI.
7. **Company (BR-12):** dòng "🏢 Company:" + 2 dòng thụt lề `"companyId": <số không ngoặc kép>,` và `"name": "<tên Company>"` — **tên giữ nguyên, không che**. Tên gói đúng **Bảng giá tại môi trường** (GA-02): ghi **BG-01** (4 tên gói, thứ tự, giá các kỳ, danh sách kỳ) lúc bắt đầu Round; khác bộ tên BND → ghi Actual, không đổi Expected.
8. **Văn bản gốc (GA-08):** so thứ tự dòng, nhãn, emoji, chữ trên **raw text**; Markdown làm mất / đổi dấu \* → Actual, không tự coi là lỗi bot (Q-10).

### 3.9 Thứ tự chạy + dọn dẹp

Nhóm không phụ thuộc thời gian (P1, P3, P4 mua gói) chạy song song với S3; case đổi dữ liệu **tự dựng + tự khôi phục** (webhook, mốc, hạn gói). Thứ tự gợi ý: S0 dựng → S1/S2 (C-31, C-41, C-42) → S3 (Job thủ công theo nhóm) → S4 (mốc, webhook, bulk) → S5 (nửa đêm) → S6. **Case webhook lỗi (C-93…C-97) không chạy chung** với case cần tin thật. AC-35 Production: chạy riêng, chỉ khi có tin quan sát.

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

(không có FEAT → không có `deps.qa`)
- Tính năng bot + Job đã deploy lên Staging; channel "Thông báo - Khách thay đổi gói" Private, MM-01…MM-03 đã thêm đúng (PRE-01); webhook Staging cấu hình (PRE-02); Job Hết hạn cấu hình hằng ngày (PRE-03).
- **E-01…E-17 đã cấp** hoặc đã biết case nào Blocked (bảng §3.2): thiếu E-01, E-02, E-06 → phần lớn P1/P2 `Blocked (môi trường)`; thiếu E-05 → vế log; thiếu E-10 → AC-35 từng môi trường. **Security không được bỏ** (hard gate).
- Seed §3.4 + §3.6 dựng đúng (S0), **BNDG-SEED-LOG** và **BG-01** đã ghi; Bảng giá không đổi trong Round (§3.1).
- Test-DESIGN (plan / case) shift-left, không chờ các điều kiện trên.

### 4.2 Exit (sign-off)

- AC coverage = **100%** trên **38 AC có hiệu lực (AC-01…AC-39, trừ AC-24 — không tạo case)**: mỗi AC ≥ 1 case; mỗi FR-01…12, BR-01…15, NT-01…06, Mẫu 1…20, NFR-01…06 có ≥ 1 case (BR / FR không AC riêng → nhóm A), **trừ ngoại lệ BR-11 và NFR-05**: cấu hình cứng / webhook không trong mã nguồn, không có UI → **ngoài black-box**, không có case nhóm A; chỉ kiểm gián tiếp ở nhóm B `[BNDG_135]` (không lộ URL webhook / token phía trình duyệt) và `[BNDG_136]` (trang quản trị không có mục cấu hình bot, giờ Job ổn định 2 ngày). Hệ quả quan sát được của BR-11 đã có ở nhóm A qua BR-10 (đúng channel / môi trường, `[BNDG_098]`–`[BNDG_104]`), BR-03 và BR-15 (Job 08:00 `[BNDG_041]`). Hai mã này ghi "phủ gián tiếp" ở sign-off, **không tính vào phần thiếu AC / mã**. Case `Chờ Q-nn` **KHÔNG tính phủ**; AC chỉ có case Chờ Q **không tính vào phần thiếu** khi chấm design (SCORING HB-064).
- Blocking severity pass = **100%**; open critical defects = **0**.
- **Mọi case security (§5.3) pass; bất kỳ rò rỉ SĐT/email đầy đủ (tin, log), channel Private lộ cho người ngoài, hoặc tin lọt channel khách đăng ký mới = Blocker, chặn sign-off.**
- Evidence đầy đủ cho mọi case pass (ảnh tin + raw text; ảnh màn thanh toán / lịch sử gói; log đã che; quay màn hình cho "gửi ngay").
- `Blocked (môi trường)` liệt kê riêng, ghi tên E-xx thiếu; case Blocked **không** coi là pass. AC-35 đủ 4 môi trường hoặc ghi rõ môi trường nào Blocked (Production quan sát).
- Charter exploratory đã chạy, ghi kết quả (bug → defect).
- Q chặn cục bộ (Q-02, Q-04, Q-19, Q-15 biên) còn mở → case Chờ, ghi vào báo cáo sign-off là phần chưa phủ.
- *(Repo không có `projectConfig.qa.exitCriteria`; dùng ngưỡng chuẩn của template.)*

## 5. Rủi ro / lane

### 5.1 Lane

- **Lane:** **high-risk** — 6 flag (`data-integrity`, `security-test`, `regression-scope`, `cross-service-e2e`, `multi-tenant-isolation`, `flaky-risk`); Hồng xác nhận 23/12/2026.
- **Hard gate chạm:** `cross-service-e2e` (web FE → BE → cổng thanh toán callback → Mattermost + Job; 4 môi trường) và `security-test` (che PII, channel Private, log không PII). `data-integrity` và `multi-tenant-isolation` chỉ ở mức flag: bot chỉ đọc + gửi (`BND:110`); nhưng **NFR-02 / DoD-05** bắt buộc bot không làm hỏng luồng thanh toán → nhóm regression.
- **Flag khác:** `flaky-risk` (Job 08:00, "hết hạn hôm trước", callback lặp, biên 23:59→00:00, gửi async, mạng Mattermost) — mô phỏng giờ bằng E-01 / E-02, quan sát S2 chỉ 1–2 case.

### 5.2 Điểm rủi ro chính

1. **Hook là sống còn:** gần như mọi case "Hết hạn / sau hết hạn" cần E-01 + E-02; thiếu = cả P2 và ~½ P1 Blocked. Chốt E-xx với Dev **trước** Round.
2. **Q-15 ↔ GA-12 (thống nhất theo brief §6 mục 2):** GA-12 đã **duyệt** nên **case AC-15 chính (C-39) khẳng định, không Chờ**: Dev đặt mốc = T (E-02), Company hết hạn **T−3** → Job không gửi. Q-15 chỉ còn chặn **biên** "ngày hết hạn = T−1 có thuộc 'trước ngày tính năng chạy' không" → **1 case C-40 `Chờ Q-15`** (INTAKE ước 2 → còn **1**). Không đặt được mốc → `Blocked (môi trường)` cho C-39, **không** chuyển sang Chờ. Case C-39/C-40 (`[BNDG_053]` / `[BNDG_054]`) chạy cuối S4 và **khôi phục mốc cũ ngay** (không làm lệch các case Job khác).
3. **Q-04 (Nguồn gói khi nội bộ gia hạn hộ / đổi / tặng / thêm số lượng):** 4 case `Chờ Q-04` (C-43…C-46 = `[BNDG_060]`…`[BNDG_063]`, chỉ vế dòng Kỳ / Nguồn gói); vế "lúc nội bộ thao tác không có tin" vẫn khẳng định (FR-09).
4. **Q-02 (nội bộ đặt DN còn hạn + mua DN):** 3 case `Chờ Q-02` (C-21…C-23 = `[BNDG_036]`…`[BNDG_038]`); ca nội bộ đặt **đã hết hạn** khẳng định (C-18 = `[BNDG_017]`, AC-21; C-21_b = `[BNDG_019]`).
5. **Q-19 (6 + 1 tháng):** vế loại tin / Kỳ / Hết hạn +7 tháng khẳng định; **Số tiền** và "ai được hưởng" (đối tác) `Chờ Q-19` → 2 case Chờ: `[BNDG_011]` (vế Số tiền, đọc lại giao dịch của `[BNDG_010]`) và `[BNDG_012]` (thử chọn 6 + 1 khi **không** qua đối tác — **`Chờ Q-19`** ở file case, không phải ĐO & GHI như TP v1 ghi).
6. **Tên gói (Q-11 / GA-02):** Expected viết theo Miễn phí / Cá nhân / Đội nhóm / Doanh nghiệp; môi trường hiển thị bộ tên khác → ghi Actual. Đối chiếu BG-01 ở bước 0.
7. **Nhiễu channel + tin dựng** (§3.3): luôn lọc theo companyId + thời điểm; Expected âm không đếm tin của Company khác.
8. **Ưu đãi một lần ở mức workspace:** Company ưu đãi dùng xong **không dựng lại**; thiếu Company mới → thêm `_b`.
9. **Production:** không thao tác; không chép PII khách thật.

### 5.3 Security — phạm vi (mô tả bằng lời, không payload)

| # | Ý kiểm | Căn cứ |
| --- | --- | --- |
| SEC-1 | **Không SĐT đủ** trong tin: tìm kiếm trong channel (E-17) chuỗi SĐT đủ của U-01 / U-02 / U-09 → 0 kết quả; mọi tin chỉ có dạng che | BR-07, AC-33 — `[BNDG_122]` (quét cuối Round), `[BNDG_090]`, `[BNDG_091]` |
| SEC-2 | **Không email đủ** (U-03, U-04, U-05, U-06) trong tin; chỉ ký tự đầu + 3 dấu \* + từ @ | BR-07, AC-34 — `[BNDG_123]` (quét cuối Round), `[BNDG_092]`, `[BNDG_094]` |
| SEC-3 | MM-03 (không thành viên): không thấy channel trong danh sách, tìm kiếm / mở bằng đường dẫn không vào được, không nhận thông báo | BR-10, AC-36, PRE-01 — `[BNDG_102]`, `[BNDG_103]` |
| SEC-4 | Tin **không** xuất hiện ở channel khách đăng ký mới (MM-04 / quan sát BNDK) và ngược lại | BR-10, AC-35 — `[BNDG_104]` (quét cuối Round), `[BNDG_098]`–`[BNDG_101]` |
| SEC-5 | **Log lỗi không SĐT / email đầy đủ** nhưng đủ ID tài khoản, companyId, loại, mã giao dịch, thời điểm, lý do | FR-12, NFR-06, AC-32 — `[BNDG_111]`, `[BNDG_112]` |
| SEC-6 | Khách **không thấy lỗi** khi gửi tin hỏng; phản hồi Network / màn hình không chứa URL webhook, token, nội dung log | FR-12, BR-09 — `[BNDG_109]`, `[BNDG_110]` (A), `[BNDG_135]` (B) |
| SEC-7 | URL webhook / token không lộ qua FE (View Source, Network) — **gián tiếp**, nhóm B; không chứng minh được "không có trong mã nguồn" (ngoài black-box) | NFR-05, BR-11, E-13 — `[BNDG_135]`, `[BNDG_136]` |
| SEC-8 | Tin Hết hạn dùng liên hệ **chủ workspace**, không lộ liên hệ nhân viên người mua | BR-07, AC-29 — `[BNDG_089]`, `[BNDG_123]` |
| SEC-9 | Tên Company chứa ký tự Markdown / đặc biệt không phá format tin, không chèn dòng thừa — ĐO & GHI (mô tả bằng lời) | BR-12, Q-17 — `[BNDG_139]`–`[BNDG_141]` (B) |
| SEC-10 | Production: evidence không chứa PII khách thật | §3.1 |

### 5.4 Giả định (GA-01…GA-14) — ĐÃ DUYỆT 23/12/2026

| GA | Giả định (rút gọn) | Dùng cho |
| --- | --- | --- |
| GA-01 | "Hết hạn dd/MM/yyyy" = dùng hết ngày đó (23:59:59 VN); mua trong ngày hết hạn = còn hạn (không Gói trước); từ 00:00 ngày kế = đã hết hạn; Job 08:00 lấy hết hạn = hôm qua | C-14, C-41, C-51; BR-01/14/15 |
| GA-02 | Tên gói = Bảng giá tại môi trường; Expected theo 4 tên BND; khác → Actual; thứ tự thấp → cao | mọi case |
| GA-03 | Gói nội bộ đặt = gói trả phí gần nhất; chỉ gói tặng / chưa từng = Miễn phí | C-17, C-18, C-30 |
| GA-04 | BR-14 là bản hiệu lực; "gói cuối cùng" = gói cuối trước khi hết hạn | C-27 |
| GA-05 | Số tiền = Tổng thanh toán của đơn (§3.8 mục 4) | mọi case có Số tiền |
| GA-06 | Tin Hết hạn gói trả phí hiện Kỳ đủ chuỗi; chỉ gói tặng + nội bộ đặt ẩn Kỳ | C-34, C-35 |
| GA-07 | Tin Hết hạn DN hiện Người dùng / Dung lượng của gói vừa hết | C-33 |
| GA-08 | Kiểm trên văn bản gốc; Markdown đổi dấu \* → Actual | mọi case nội dung |
| GA-09 | Chỉ khẳng định che SĐT VN (0 / +84, ≥ 10 số) và email đủ dạng; ca khác ĐO & GHI | C-78, C-79 |
| GA-10 | Hệ thống không cho giảm số lượng khi còn hạn → không viết case giảm khi còn hạn; sau hết hạn thì Gia hạn kèm "cũ → mới" | C-19, C-25 |
| GA-11 | Mỗi môi trường chạy 1 lần (AC-35); không truy cập = Blocked từng môi trường | C-81…C-84 |
| GA-12 | "Ngày tính năng chạy" = ngày triển khai Job; Dev đặt mốc / seed Company hết hạn trước mốc; thiếu → Blocked | C-39 (AC-15) — **đủ để khẳng định, không Chờ** |
| GA-13 | Không assert ms; "gửi ngay" = tin trong 1 phút; Hết hạn 08:00–08:05; Thời gian ± 1 phút | NFR-01, BR-08 |
| GA-14 | Mẫu 1…20 là ví dụ: Expected so format / thứ tự dòng / nhãn / quy tắc, không so số tiền, companyId, tên Company mẫu | mọi case |

### 5.5 Câu hỏi cần BA — Q-01…Q-27 (INTAKE §4) và cách TP xử lý

*Cập nhật sau gộp 23/12: ID case = ID gộp `[BNDG_nnn]` (ID-MAP `_parts-NR-BOT-NOTI-DOI-GOI/ID-MAP.md`); Q-22…Q-27 là Q mới của part (mã tạm Q-P1-01, Q-P2-01/02, Q-P3-01, Q-P4-01/02 → chính thức).*

| Nhóm | Q | Xử lý (case = ID gộp) |
| --- | --- | --- |
| **Chờ (chặn cục bộ)** — 10 case, `Chờ Q-nn`, Note "KHÔNG tính phủ" | Q-02 ×3, Q-04 ×4, Q-15 ×1 (biên), Q-19 ×2 | Q-02: `[BNDG_036]`–`[BNDG_038]` (C-21…23) · Q-04: `[BNDG_060]`–`[BNDG_063]` (C-43…46) · Q-15: `[BNDG_054]` (C-40) · Q-19: `[BNDG_011]`, `[BNDG_012]` |
| **GA đã duyệt** | Q-01 (GA-01), Q-03 (GA-03), Q-05 / Q-09 (GA-05), Q-06 (GA-06), Q-08 (GA-10), Q-10 (GA-08), Q-11 (GA-02), Q-14 (GA-09), Q-15 phần chính (GA-12) | Khẳng định theo GA, Trace có `GA-nn` (Q-05, Q-09, Q-11: không case riêng) |
| **ĐO & GHI (nhóm B, KHÔNG tính phủ)** | Q-07 `[BNDG_124]` (C-26) · Q-08 `[BNDG_125]` (C-25 vế tăng người dùng / giảm dung lượng; vế "bằng nhau" ở A `[BNDG_022]`) · **Q-13 `[BNDG_131]` (C-16_c — nay có case; TP v1 chưa gán)** · Q-14 `[BNDG_129]` · Q-16 `[BNDG_137]`, `[BNDG_138]` (C-95, C-97) · Q-17 `[BNDG_139]`–`[BNDG_141]` (C-89…C-92) · Q-10 `[BNDG_130]`, `[BNDG_140]` | Q-21 **không còn là nhóm B**: C-24 → nhóm A `[BNDG_020]` (loại tin khẳng định; ngày hết hạn = ngày hệ thống hiển thị, ghi cách tính vào Actual); C-71_b `[BNDG_078]` A |
| **Q mới sau Phase 3 (Q-22…Q-27)** — không chặn, gửi BA / Dev | **Q-22** gói tặng còn hạn mua gói trả phí: cho mua ngay không, ngày hết hạn cộng dồn hay từ ngày mua `[BNDG_008]` (A tham chiếu) · **Q-23** mở workspace (về Miễn phí) trước giờ Job: Job có gửi tin Hết hạn không `[BNDG_126]` (B) · **Q-24** chuyển tiền sau QR hết hạn rồi nội bộ kích hoạt: FR-07 hay FR-08 `[BNDG_127]` (B) · **Q-25** kích hoạt ngày 29–31, tháng đích không có ngày đó `[BNDG_132]` (B) · **Q-26** "Company mặc định" (BR-12) là gì `[BNDG_105]`, `[BNDG_106]` (A tham chiếu) · **Q-27** log lỗi Hết hạn ghi ID tài khoản nào `[BNDG_112]` (A tham chiếu) | Case A tham chiếu **không Chờ**: Expected chỉ khẳng định phần tài liệu đã nêu, phần phụ thuộc Q ghi Actual. Q-23, Q-24, Q-25 là nhóm B ĐO & GHI |
| **Báo chéo, không case** | Q-12 (kỳ tự khai), Q-18 (mã ưu đãi — thiếu = Blocked E-08; case tham chiếu `[BNDG_046]`), Q-20 (ADM004:319; `[BNDG_033]`, `[BNDG_082]` theo BND) | Gửi BA / Dev; không sửa case ADM |

## 6. Liên kết

- Intake: `wiki/qa/intake/INTAKE-NR-BOT-NOTI-DOI-GOI.md`
- Test cases (gộp): `wiki/qa/test-cases/NR-BOT-NOTI-DOI-GOI.md` · part: `wiki/qa/test-cases/_parts-NR-BOT-NOTI-DOI-GOI/NR-BOT-NOTI-DOI-GOI-P1.md` … `-P4.md` · bảng đổi ID part → gộp + Q tạm → Q-22…Q-27: `wiki/qa/test-cases/_parts-NR-BOT-NOTI-DOI-GOI/ID-MAP.md`
- Test runs: `wiki/qa/test-runs/NR-BOT-NOTI-DOI-GOI_*.md` (BNDG-SEED-LOG nằm ở "Data lần chạy")
- Review: `wiki/qa/reviews/REVIEW-NR-BOT-NOTI-DOI-GOI.md`
- Nguồn: `tailieu/outline-2026-12-23/[NR] Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost.md` · tham chiếu `…khách hàng mới đăng ký…` (`BNDK:`)
- Feature liên quan: không sửa — `wiki/qa/test-cases/ADM-003.md`, `ADM-004.md` (seed riêng tách)
- FEAT: không có (không tick §4.4)

## 7. Chia part cho writer (kế hoạch Phase 2) và kết quả thực sau gộp

**Chia 4 part** (trần ~55/part). Mỗi part **tự khai seed + tự dựng / tự khôi phục**; dải ID part **chừa khoảng trống** (như TKBL); sau Phase 3 orchestrator đã gộp + đổi ID chính liên tục `[BNDG_001]…[BNDG_143]` và lập `wiki/qa/test-cases/_parts-NR-BOT-NOTI-DOI-GOI/ID-MAP.md`. **Từ đây mọi tham chiếu case dùng ID gộp**; cột "Dải ID part" bên dưới chỉ là kế hoạch ban đầu (Phase 3 thực dùng 001–040 / 101–136 / 201–228 / 301–337 theo part).

### 7.1 Kết quả thực so với ước (file case gộp, 23/12)

| Part | Dải ID gộp (A / B) | Ước A / B (tổng) | **Thực A / B (tổng)** | Chờ Q (thực) | Ghi chú lệch |
| --- | --- | ---: | ---: | ---: | --- |
| P1 — loại tin giao dịch | `[001]`–`[040]` / `[124]`–`[125]` | 47 / 5 (52) | **40 / 2 (42)** | 5 (Q-02 ×3, Q-19 ×2) | C-24, C-25 lên A; thêm `[BNDG_023]` (BR-13 6+1 so như 6 tháng); seed mới C-03_b, C-17_b, C-21_b, C-24_b |
| P2 — Hết hạn Job + không gửi | `[041]`–`[073]` / `[126]`–`[128]` | 39 / 5 (44) | **33 / 3 (36)** | 5 (Q-04 ×4, Q-15 ×1) | 36/36 cần hook; Q-23, Q-24 mới; Company đệm + [KHÔNG-MỞ] |
| P3 — nội dung + che | `[074]`–`[097]` / `[129]`–`[132]` | 33 / 5 (38) | **24 / 4 (28)** | 0 | `[BNDG_078]` Gia hạn còn hạn không Gói trước ở A; Q-13 có case `[BNDG_131]` (C-16_c); U-11 không đăng ký được → ghi Actual / NA |
| P4 — channel / lỗi / NFR / regression | `[098]`–`[123]` / `[133]`–`[143]` | 23 / 13 (36) | **26 / 11 (37)** | 0 | A thêm `[BNDG_108]` (C-88 tên tiếng Việt), `[BNDG_116]` (2 Company gần nhau, NFR-01); `[BNDG_104]`, `[122]`, `[123]` quét cuối Round |
| **Tổng** | A `[001]`–`[123]` / B `[124]`–`[143]` | **142 / 28 (170)** | **123 / 20 (143)** | **10** | |

**Các lệch đã áp (TP v1 → file gộp):**

1. **C-24 → nhóm A `[BNDG_020]`, C-25 → nhóm A `[BNDG_022]`** (vế loại tin khẳng định theo chữ BR-01 #6; phần ĐO & GHI tách sang `[BNDG_125]` và ngày hết hạn ghi Actual).
2. **Q-13 có case** — nhóm B `[BNDG_131]` (Company C-16_c; TP v1 chưa gán Company / part).
3. **Các case A thêm so ước:** `[BNDG_023]` (6+1 so như 6 tháng → Gia hạn), `[BNDG_078]` (Gia hạn còn hạn — vế ma trận BR-03), `[BNDG_108]` (tên tiếng Việt có dấu, AC-39 / BR-12), `[BNDG_116]` (NFR-01 hai Company gần nhau), `[BNDG_097]` (U-11 email 1 ký tự ở A, Round = NA nếu không đăng ký được).
4. **Q mới:** Q-22…Q-27 (§5.5); Company đệm, bản sao, C-33 / C-125 thành viên, C-37, C-88…C-92, teardown, E-16 = 4 link đã cập nhật ở §3.2, §3.3, §3.6.
5. **Số case thực 143 (A 123 / B 20) thấp hơn ước 170 (A 142 / B 28) — lý do "không độn":** mỗi writer chỉ viết case có lý do riêng, **không thêm case chỉ để đủ số ước** (brief OUTLINE-1712 §8; quy tắc 10 ở §7.2: "không độn case", P3 không lặp việc chứng minh loại tin của P1). Ước 170 là cận trên của INTAKE §9 (158–181, giữa ~170); thực P1 42/52, P2 36/44, P3 28/38 đều dưới ước, P4 37/36 trên ước (nhóm A tăng do khẳng định tài liệu); nhóm B 20 so ước 28. Mọi mã truy vết nhóm A vẫn phủ (trừ BR-11, NFR-05 ngoài black-box). **Chờ vẫn đúng 10** (Q-02 ×3, Q-04 ×4, Q-19 ×2, Q-15 ×1) — không tăng thêm Chờ.
6. **Phủ mã sau gộp (nhóm A):** 98 đã phủ + 3 phủ một phần / 103 mã; **chưa phủ nhóm A: BR-11, NFR-05** (cấu hình cứng, chỉ gián tiếp nhóm B `[BNDG_136]`, `[BNDG_135]` — ngoài black-box, E-13); phủ một phần: BR-14 (vế "hết hạn **chưa** về Miễn phí" chỉ gần đúng ở `[BNDG_048]` = C-41, bước 2 mở workspace → nhiều khả năng đã về Miễn phí — xem "Kiểm điểm chéo" trong file case; **đề xuất thêm 1 case A dùng FR-08 + [KHÔNG-MỞ] + Company mới đang chờ Hồng / orchestrator quyết, TP chưa thêm Company**), NFR-02, NFR-04.

### 7.2 Kế hoạch ban đầu (Phase 2, giữ để đối chiếu)

| Part | File part | Dải ID part | Phạm vi / mã truy vết **phải phủ** | Ước case (A / B) | Chờ Q | Phụ thuộc hook (Blocked nếu thiếu) | Company |
| --- | --- | --- | --- | ---: | --- | --- | --- |
| **P1 — loại tin giao dịch** | `…/_parts-NR-BOT-NOTI-DOI-GOI/NR-BOT-NOTI-DOI-GOI-P1.md` | **001–060** | FR-01, 02, 03, 04, 06, 08 · BR-01 (từng hàng) · BR-13 · BR-14 · BR-02 (≤ 1 tin / giao dịch) · BR-04 (Gói trước / "(nội bộ đặt)") · NT-01, 02, 03, 04, 06 · Mẫu 1…14, 18, 19, 20 · AC-01…12, 19, 21, 22, 23, 27 · GA-01…05, 10 · Q-02, 03, 07, 08, 19, 21 | **52** (A 47 / B 5) | **5**: Q-02 ×3, Q-19 ×2 | ~24 (E-01, E-07, E-08, E-15, E-16) | C-01…C-30 |
| **P2 — Hết hạn Job + không gửi** | `…-P2.md` | **101–160** | FR-05, 07, 09, 10, 11 · BR-02 (≤ 1 tin Hết hạn / ngày) · BR-15 (từng gạch) · NT-05 · Mẫu 15, 16, 17 · AC-13…18, 20, 25, 26, 28, 31 · NFR-03 (vế Hết hạn) · GA-01, 06, 07, 12 · Q-04, Q-15 | **44** (A 39 / B 5) | **5**: Q-04 ×4, Q-15 ×1 (C-40) | ~38 (E-01, E-02, E-07, E-08) | C-31…C-59 |
| **P3 — nội dung + che liên hệ** | `…-P3.md` | **201–260** | BR-03 (ma trận 6 loại × dòng, thứ tự, không dòng trống / "—") · BR-04 · BR-05 · BR-06 · BR-07 · BR-08 · NT-01…06 (tiêu đề + dòng) · AC-29, 33, 34 · GA-05, 08, 09, 14 · Q-10, 14 | **38** (A 33 / B 5) | **0** | ~11 (E-01, E-02, E-11, E-17) | C-61…C-80 |
| **P4 — channel / môi trường / Company / lỗi / NFR / regression** | `…-P4.md` | **301–360** | FR-12 · BR-09, 10, 11, 12 · AC-30, 32, 35, 36, 37, **38**, 39 · NFR-01, 02, 03 (callback), 04, 05, 06 · PRE-01…03 · DoD-03, 04, 05 · SEC-1…SEC-10 · regression · exploratory · perf-smoke · GA-11, 13 · Q-16, 17, 18 | **36** (A 23 / B 13) | **0** | ~15 (E-03, E-04, E-05, E-09, E-10, E-12) | C-81…C-128 |
| | | | **Tổng ước** | **170** (A 142 / B 28) | **10** | **~88** | |

- **AC-38** do **P4** sở hữu (tài khoản 2 Company, C-87); P2 chỉ ghi Company trong Expected tin Hết hạn (Trace BR-12), không Trace AC-38 *(sửa INTAKE §9, đã ghi)*.
- **Chờ Q = 10:** Q-02 ×3 (C-21…23) · Q-04 ×4 (C-43…46) · Q-19 ×2 (C-16 vế tiền; 6 + 1 khi không qua đối tác) · Q-15 ×1 (C-40). **Số "phụ thuộc hook ≈ 88"** là tổng case sẽ `Blocked (môi trường)` **nếu** thiếu hook tương ứng (INTAKE ước 50–70 là phần không có workaround); Dev cấp đủ E-01 / E-02 / E-06 thì ≈ 0 Blocked.
- **Nhóm B (~28):** ĐO & GHI (Q-07, 13, 16, 17, 21; Q-14 SĐT ngoài mẫu), exploratory charter, perf-smoke (C-99…C-123, C-98), SEC-7 gián tiếp, Markdown render. Nhóm B có `Ưu tiên` + "Loại: QA bổ sung".

**Lưu ý khi giao writer (kèm bài học brief OUTLINE-1712 §8) — đã áp ở Phase 3, giữ để đối chiếu:**

1. **Trace:** dùng đúng mã intake (`FR-nn`, `BR-nn`, `AC-nn`, `NT-nn`, `Mẫu n`, `NFR-nn`, `PRE-nn`, `DoD-nn`), thêm `GA-nn` sau BR/AC; trích nguồn `BND:<dòng>`. **Case nhắc `GA-nn` ở Expected / Note → Trace phải có GA đó.** Không gán lại số AC (không có AC-24).
2. **Expected phải tính được từ seed:** dùng §3.8 (loại tin, Gói trước, ngày, số tiền, giờ, che) + tên Company / U-nn trong §3.4, §3.6; không viết "đúng format" chung chung. Mẫu tin là ví dụ — **không** so số tiền / companyId / tên mẫu (GA-14).
3. **Quy tắc có trong BR / bảng mà không có AC riêng → nhóm A**, Expected khẳng định đúng chữ tài liệu, Trace ghi BR. Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được; **vế tài liệu đã khẳng định không nằm trong ĐO & GHI.**
4. **Chờ theo vế, không hàng loạt:** chỉ Q-02, Q-04, Q-19, Q-15 (biên). **AC-15 dùng GA-12 (không Chờ).** Case Chờ ghi `Chờ Q-nn`, Note "KHÔNG tính phủ".
5. **Case Blocked môi trường:** viết đủ bước / dữ liệu; tên E-xx thiếu ghi ở Precondition + Note; không bịa Expected thay thế.
6. **Mỗi case ghi rõ:** Company C-nn (tên + "companyId theo SEED-LOG"), người mua / chủ (U-nn), slot thời gian (S0…S6), môi trường (Staging trừ AC-35), cửa sổ quan sát; **case tự dựng + tự khôi phục** (hạn gói, mốc, webhook) kể cả khi Fail / Blocked giữa chừng.
7. **Tin dựng và nhiễu channel:** lọc theo companyId + thời điểm; Expected âm = không có tin mang companyId case trong cửa sổ quan sát.
8. **Kỳ ưu đãi:** Company mới mỗi case (C-13…C-16, C-34, C-35, C-69); không dùng lại Company ưu đãi đã dùng.
9. **Security (P3 / P4):** mô tả bằng lời, KHÔNG payload; mỗi case ghi rõ user Mattermost / tài khoản + dòng mong đợi + chuỗi cấm xuất hiện; không đọc file cấm brief §5; không nạp `qa-testcase-mobile`; Production không chép PII khách thật.
10. **Không viết case:** AC-24; đơn 0đ; kỳ tự khai ngoài 4 giá trị (Q-12); gói App Store / Google Play; giảm số lượng khi còn hạn (GA-10); a11y. **Không độn case:** mỗi case một lý do; P3 không lặp lại việc chứng minh loại tin của P1 (chỉ ma trận dòng / định dạng / che).
11. Case nhóm A có `Evidence:` ở Note; nhóm B có `Ưu tiên` + "Loại: QA bổ sung"; Expected đánh số theo bước của Steps; cột Error Code để trống; ID `[BNDG_NNN]`.
12. **Trước khi trả part:** tự rà (a) mọi mã truy vết của part (cột "phải phủ") có ≥ 1 case; (b) GA ở Expected / Note có ở Trace; (c) vế đã khẳng định không nằm ở nhóm B; (d) Company / U-nn dùng đúng tên §3.4 / §3.6; (e) script tạm ở thư mục con riêng `/tmp/claude-1001/s/010774706121/scratchpad/<việc>_BNDG/`.

## Lịch sử

- 2026-12-23 tạo mới (Phase 2, run OUTLINE-2312). Lane high-risk + hard gate `cross-service-e2e` + `security-test`, bỏ a11y, GA-01…GA-14 duyệt, môi trường Staging + AC-35 mỗi môi trường 1 case, seed riêng BNDG (Hồng 23/12). Bảng hỗ trợ E-01…E-17 (E-15…E-17 bổ sung); seed 12 tài khoản + 25 chủ bulk + ~128 mã Company có tên; thống nhất Q-15 ↔ GA-12 (AC-15 khẳng định theo GA-12, Chờ Q-15 chỉ còn biên C-40); chia 4 part (P1 001–060, P2 101–160, P3 201–260, P4 301–360), ước 170 case, Chờ 10.
- 2026-12-23 (qa-test-planner, sau review loop 0 PASS 94, Hồng chọn sửa hết) — m-8: §4.2 Exit ghi ngoại lệ BR-11 / NFR-05 (ngoài black-box, kiểm gián tiếp nhóm B `[BNDG_135]`, `[BNDG_136]`; hệ quả quan sát được đã có ở A qua BR-10 / BR-03 / BR-15); §3.3 thêm khuôn [ĐỐI-CHỨNG-GD] cho mọi case "không có tin" (thiếu tin dương đối chứng cùng cửa sổ → NA); §5.3 SEC-1…SEC-10 gắn ID gộp; C-94_c, C-98_c ghi "dự phòng". INTAKE m-7: GA → "ĐÃ DUYỆT 23/12".
- 2026-12-23 (qa-test-planner, đồng bộ sau gộp Phase 3) — file case gộp `[BNDG_001]`…`[BNDG_143]` (A 123 / B 20, Chờ 10). Sửa TP theo ghi chú "Quy ước dữ liệu và điều kiện chung" + "Kiểm điểm chéo" của file case: (1) §3.6 thêm danh sách 35 Company bản sao `_b` / `_c` (gồm C-16_c, đổi từ C-16_b của P3), Company đệm `BNDG_DEM_U06` / `_U08` / `_U03` + quy ước [ĐỆM] / [KHÔNG-MỞ], thành viên C-33 (U-03, U-09) và C-125 (U-01, U-03, U-06), C-37 dựng N(T+30) rồi E-01 lùi T−1, C-88…C-92 một tên duy nhất, C-24 / C-25 lên A; (2) §3.3 bước [ĐỆM] ở S0, teardown chừa C-31, C-47, C-48, C-51 tới sau S6; (3) §3.2 E-16 = 4 link + bảng đối chiếu số hook theo E-xx (133/143 có E-xx, 122/143 ngoài sandbox); (4) §5.2, §5.5, §7 đổi ID dự kiến theo part sang ID gộp, thêm Q-22…Q-27, ghi lệch đã áp và số case thực 143 vs ước 170; Q-19 case thứ hai `[BNDG_012]` là `Chờ Q-19`. Không có mã case `[BNDG_nnn]` theo ID part trong TP / INTAKE nên không phải đổi thêm. Còn mở (Hồng / orchestrator): đề xuất thêm 1 case A cho vế BR-14 "hết hạn chưa về Miễn phí" (§7.1 mục 6) — chưa thêm Company vào §3.6.
