---
featureId: NR-HOI-THOAI-NGUOI-LA
caseCode: HTNL
title: "[Zalo Chat] Bổ sung hiển thị hội thoại với người lạ"
sourceDoc: "tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung hiển thị hội thoại với người lạ.md (New Request ZC-023, Requested by BA - Nguyễn Thị Phương Thảo, Date 17/11/2026, Priority Medium, **Status để trống**, Change Log rỗng, Outline updatedAt 2026-12-21T05:50Z, 117 dòng; trích ZNL:<dòng>)"
specDependencies: "tailieu/thay-doi-28-29-09.html (TD0929, logic tab Người lạ cũ) · tailieu/G007 - Kết bạn.md · tailieu/G012 - Nút Kết bạn trong hội thoại (2).md · tailieu/G010 - Soft Delete & Khôi phục dữ liệu (1).md · tailieu/G017 - Tìm kiếm hợp nhất (2).md · tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung bộ lọc hội thoại cá nhân và điều chỉnh hành vi lọc danh sách hội thoại.md (ZBL, Z05) · tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md (NRTT)"
createdBy: QA
createdAt: 2026-12-21
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-pending-confirmation
lane: high-risk
---

# INTAKE — NR-HOI-THOAI-NGUOI-LA Hiển thị hội thoại với người lạ tại bộ lọc "Người lạ"

> Phase 1 (qa-intake-classifier), run OUTLINE-2112, dòng N1. CHƯA viết plan / case. Brief: `wiki/qa/features/OUTLINE-2112/_brief-orchestrator.md` (+ `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` §1, §3, §4, §5, §6, §8).
> **Quy ước trích dẫn:** `ZNL:<dòng>` = dòng trong `tailieu/outline-2026-12-21/[NR] [Zalo Chat] Bổ sung hiển thị hội thoại với người lạ.md` (dòng 1 là comment nguồn, nội dung từ dòng 3). `TD0929:` = `tailieu/thay-doi-28-29-09.html`. `ZBL:` = file Z05 bộ lọc hội thoại (cùng đề mục ở `specDependencies`). `NRTT:` = NR xem thông tin tài khoản / nhóm chung. `G007:`, `G010:`, `G012:`, `G017:` = file cùng mã trong `tailieu/`. `BLHT` = feature Z05 (`wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md`).
> **Quy ước project:** không FEAT spine, không `.project-config.yml` → config inline theo brief OUTLINE-1712 §1 (web desktop Gopany CRM Zalo Chat, discipline qa black-box, automation chưa cấu hình → Phase 4/5 bỏ qua, chỉ design). Không nạp `qa-testcase-mobile`. Không viết payload tấn công; case bảo mật mô tả bằng lời.

## 0. Kết luận phân loại

| Mục | Kết quả |
|---|---|
| status | `high-risk-pending-confirmation` (parent DỪNG ở gate, hỏi Hồng) |
| lane | **high-risk** |
| flags (ngoài `no-ac-source`) | `security-test`, `cross-service-e2e`, `regression-scope`, `flaky-risk` (**4 flag**) |
| hard gate châm ngòi | **`security-test`**, **`cross-service-e2e`** (2/4) |
| AC-source | Có: 12 BR + 26 AC Given/When/Then (ZNL:44-55, :77-102) + bảng điều kiện §3 + bảng nguồn dữ liệu §5 + Data Migration §7. Không `blocked-no-ac` |
| Rủi ro tài liệu | **Status trống, Change Log rỗng** → có thể chưa duyệt; còn 2 điểm "cần xác nhận với Dev trước nghiệm thu" (ZNL:64, :69, AC-23 ZNL:99) → xem Q-01, Q-02, Q-03, Q-05 |
| testDepth | Happy/Edge/Error đủ AC-01…AC-26 + §3/§5/§7 **+ exploratory + a11y (nhẹ) + automation regression (chỉ đánh dấu ứng viên, automation chưa cấu hình) + confirm scope với Hồng** |
| recommendedTestTypes | acceptance, system, e2e, regression, exploratory, a11y, perf-smoke (ghi nhận, chưa có ngưỡng) |
| suggestedSkills | qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria |
| Ước số case | **~170** (khoảng 150-190), chia **4 part** (≤ ~60 case/part) |

## 1. Nguồn và AC-source (B1)

- **AC-source = ZNL**: §4 Business Rules BR-01…BR-12 (ZNL:44-55), §6 Acceptance Criteria AC-01…AC-26 (ZNL:77-102, nhiều AC chia nhánh `[1][2]…`, có nhánh "độc lập"), bổ trợ §3 bảng điều kiện hiển thị (ZNL:31-38), §5 nguồn dữ liệu (ZNL:59-69), §7 Data Migration (ZNL:106-111). Đủ để suy kỳ vọng. **Không `blocked-no-ac`.**
- **Bản chất NR:** server tính bộ lọc **Người lạ** (mục trong dropdown lọc danh sách hội thoại, web desktop) theo **quan hệ bạn bè** giữa tài khoản Zalo liên kết (Z) và người đang trao đổi, trên toàn phạm vi hội thoại user được xem, rồi sắp xếp + phân trang; danh sách đang mở **tự cập nhật** khi Gopany ghi nhận đổi quan hệ (Hub sự kiện, hoặc server tự đối chiếu khi Hub thiếu). Hội thoại cũ được phân loại lại không đổi dữ liệu (ZNL:111).
- **In scope (ZNL:19-20):** hội thoại 1:1 với người chưa kết bạn hiển thị tại Người lạ (hội thoại có trước và phát sinh mới, trong phạm vi quyền xem); danh sách đang mở tự cập nhật khi quan hệ đổi; hội thoại vẫn hiển thị theo tên ở Tất cả và các bộ lọc khác theo điều kiện hiện tại của từng mục.
- **Out of scope (ZNL:24-25) → chỉ viết case phủ định, không viết case chức năng:** OOS-01 hội thoại tài khoản **Zalo OA** (chỉ kiểm "không hiển thị" ở Người lạ theo BR-02 / AC-10); OOS-02 **tìm kiếm giới hạn trong kết quả Người lạ** (tìm kiếm vẫn toàn cục theo BR-10 / AC-16).
- **Giữ nguyên → hồi quy:** Tất cả / Chưa đọc / Cá nhân / Nhóm (Z05), tìm kiếm, ghim, ẩn / xóa lịch sử, phân công, thông báo, khôi phục G010.
- **Rủi ro tài liệu (Hồng yêu cầu ghi nhận):** ô `Status` ZNL:8 để trống; Change Log ZNL:115-117 trống; ngày phiếu 17/11/2026 nhưng Outline cập nhật 21/12. Chưa rõ đã duyệt → nội dung có thể đổi. Xử lý: GA-01 (coi bản 21/12 là hiện hành), Q-01 hỏi BA/Hồng; nếu sau này đổi thì chỉ viết lại phần bị đổi.
- **Không có ảnh** đi kèm (thư mục `anh/` không có ảnh N1) → không có mockup đích; chữ giao diện chỉ có "Chưa có hội thoại với người lạ" (BR-12, ZNL:55) và "Chưa có đoạn hội thoại nào được chọn" (ZNL:55).

## 2. Trục truy vết

### 2.1 Bảng ánh xạ mã ↔ dòng nguồn

Tài liệu **đã đánh mã** BR-01…BR-12 và AC-01…AC-26 → **dùng nguyên mã**. Các khối không có mã được intake gán thêm **BR-13…BR-16** (planner/writer dùng đúng mã này).

| Mã | Nội dung rút gọn | Dòng | Ghi chú |
|---|---|---|---|
| BR-01 | Phạm vi lọc và tải thêm: server áp điều kiện §3 + điều kiện hiển thị của user trên toàn bộ hội thoại trong phạm vi truy cập, **rồi** sắp xếp + phân trang; mở lọc / tải thêm / đổi Phân loại dùng dữ liệu quan hệ trên server, không gọi Hub từng dòng | ZNL:44 | Vế "không gọi Hub từng dòng" chỉ đo được qua log mạng → nhóm B "xác nhận Dev" |
| BR-02 | Hội thoại đủ điều kiện: chỉ 1:1 đã tạo; loại hội thoại nháp, nhóm, My Documents, OA; lời mời kèm lời chào chưa tạo hội thoại; user xóa lịch sử vẫn thấy theo nghiệp vụ xóa lịch sử hiện tại | ZNL:45 | |
| BR-03 | Tài khoản nguồn và quyền xem: xét riêng từng cặp (khách × tài khoản liên kết); theo từng user áp quyền truy cập tài khoản, quyền xem theo phân công, quyền xem chưa gán, trạng thái ẩn, Phân loại; đổi quyền / phân công / thẻ / ẩn → cập nhật; gỡ phân công chỉ làm rời danh sách khi mất quyền xem thực tế | ZNL:46 | **Security** |
| BR-04 | Thay đổi quan hệ: chấp nhận kết bạn thành công → rời Người lạ; xóa bạn thành công → vào lại, không cần tin mới; thao tác thất bại giữ kết quả theo quan hệ đã ghi nhận; thay đổi ngoài Gopany theo §5 | ZNL:47 | Vế "thao tác thất bại" không có AC → nhóm A theo quy tắc 20/11 |
| BR-05 | Tin nhắn đầu tiên: xét từ tin đầu ở cả hai chiều (tin đến: khi Gopany nhận; tin gửi: khi gửi thành công trên Gopany; gửi từ app Zalo: khi Gopany đồng bộ được tin); chưa xác định quan hệ → §5; không cần bên kia phản hồi; gửi thất bại chưa đưa hội thoại nháp vào; đọc / trả lời / chiều tin gần nhất không đổi điều kiện lọc | ZNL:48 | **Lật logic cũ TD0929:107-108** (xem §6) |
| BR-06 | Trạng thái kết nối: mất kết nối dùng quan hệ gần nhất đã xác nhận; kết nối lại tự đối chiếu (gồm thay đổi trong lúc mất kết nối); tài khoản mới liên kết xét từng hội thoại khi có dữ liệu; tài khoản từng xóa liên kết chỉ xét lịch sử sau khi được phép hiển thị theo khôi phục (§7) | ZNL:49 | |
| BR-07 | Danh sách và khung chat đang mở: giữ lựa chọn lọc, vị trí cuộn, thứ tự tương đối; dòng mới đúng vị trí trong phần đã tải (còn trang sau và dòng thuộc trang chưa tải → hiện khi tải tới; đã tải hết → thêm ngay, kể cả dòng đầu tiên); hội thoại đang mở rời danh sách → user còn quyền vẫn đọc / soạn / giữ tệp đính kèm; dòng xuất hiện lại → đánh dấu đang chọn; user chủ động ẩn → đóng khung chat; mất quyền xem → nghiệp vụ thu hồi quyền hiện tại | ZNL:50 | |
| BR-08 | Ảnh hưởng dữ liệu: phân loại lại chỉ cập nhật danh sách; giữ nguyên thời gian hoạt động, số chưa đọc, phân công; không thông báo riêng cho thêm / bỏ dòng; tin mới và lời mời kết bạn theo thông báo hiện tại | ZNL:51 | |
| BR-09 | Ghim và sắp xếp: ghim trước (nghiệp vụ ghim hiện tại), còn lại theo thời gian tin gần nhất; thời điểm xóa bạn / xác định quan hệ / khôi phục không làm mới thời gian tin nhắn | ZNL:52 | |
| BR-10 | Tìm kiếm và bỏ ẩn: tìm kiếm theo phạm vi tìm + quyền xem hiện tại; thoát tìm kiếm → về Người lạ cùng Phân loại; mở liên hệ chưa có hội thoại chỉ mở nháp; hội thoại ẩn hiện lại khi mở từ tìm kiếm / có tin mới / Hoàn tác; khi hiện lại xét toàn bộ điều kiện lọc | ZNL:53 | |
| BR-11 | Tải lại trang: giữ mục Người lạ + tài khoản, thẻ trong Phân loại; hiển thị theo dữ liệu hiện tại ngay | ZNL:54 | |
| BR-12 | Danh sách trống: "Chưa có hội thoại với người lạ" (kể cả khi áp Phân loại); có dòng đầu tiên → thay trạng thái trống; chưa chọn hội thoại → khung chat giữ "Chưa có đoạn hội thoại nào được chọn" | ZNL:55 | |
| **BR-13** (a…f) | **Bảng điều kiện hiển thị §3** — (a) hai bên chưa kết bạn: hiển thị, kể cả chỉ Z gửi tin ZNL:33 · (b) lời mời chờ chấp nhận (một trong hai bên gửi): hiển thị; thu hồi / từ chối vẫn giữ ZNL:34 · (c) đã kết bạn: không hiển thị ZNL:35 · (d) hai bên đã xóa bạn: hiển thị lại ngay khi ghi nhận, kể cả tin cuối gửi lúc còn là bạn ZNL:36 · (e) chưa từng xác định quan hệ: tạm chưa hiển thị, có kết quả thì tự xét lại ZNL:37 · (f) tài khoản người trao đổi bị xóa: không hiển thị ZNL:38 | ZNL:29-38 | **Intake gán** (bảng không có mã); điều kiện chung: 1:1 đã tạo, có quyền xem, chưa ẩn, khớp Phân loại (ZNL:29) |
| **BR-14** (a…e) | **Nguồn dữ liệu & thời điểm cập nhật §5** — (a) Hub có sự kiện đổi quan hệ → cập nhật đúng cặp, tự xét lại (từ app Zalo của TK liên kết và do đối phương) ZNL:63 · (b) Hub thiếu sự kiện nhưng lấy được quan hệ hiện tại → server tự đối chiếu; **cần xác nhận với Dev loại sự kiện, thời điểm, độ trễ tối đa** ZNL:64 · (c) chưa có quan hệ đã xác nhận → vẫn thuộc Tất cả, tự xác định và xét lại; có tên trong danh bạ chưa đủ xác nhận bạn bè ZNL:65 · (d) đối chiếu tạm thời thất bại → giữ giá trị gần nhất; chưa từng có → chờ; lỗi tra cứu không phải căn cứ khách bị xóa ZNL:66 · (e) dữ liệu đến muộn / lặp: kết quả cũ không ghi đè quan hệ mới hơn; một hội thoại chỉ một dòng ZNL:67. Chung: cập nhật real time khi tài khoản đang kết nối, không cần mở hội thoại / tìm kiếm / tải lại ZNL:59; cần xác nhận phạm vi dữ liệu quan hệ trên server cho hội thoại cũ ZNL:69 | ZNL:59-69 | **Intake gán** |
| **BR-15** (a…d) | **Data Migration §7** — (a) tài khoản đang kết nối: xét toàn bộ 1:1 hiện có, dùng quan hệ đã xác nhận + bổ sung cặp thiếu ZNL:108 · (b) mất kết nối: dữ liệu gần nhất, cặp chưa có chờ; kết nối lại tự đối chiếu ZNL:109 · (c) đã xóa liên kết: chưa xử lý khi còn bị xóa; liên kết lại → hiển thị theo khôi phục G010; hội thoại mới trong lúc khôi phục xét độc lập ZNL:110 · (d) bảo toàn dữ liệu: không tạo hội thoại, không sửa lịch sử / thẻ / ghim / phân công / số chưa đọc / thời gian tin gần nhất, không thông báo; không thêm trạng thái xử lý riêng ZNL:111 | ZNL:106-111 | **Intake gán** |
| **BR-16** | **Phạm vi In scope** (nền tảng web desktop; hội thoại có trước + mới; tự cập nhật danh sách đang mở; vẫn hiển thị ở Tất cả theo điều kiện từng mục) | ZNL:19-20 | **Intake gán** |
| OOS-01 / OOS-02 | Loại trừ OA; không thêm tìm kiếm giới hạn trong Người lạ | ZNL:24-25 | Case phủ định |
| AC-01…AC-26 | Xem bảng 2.2 | ZNL:77-102 (AC-n tại dòng 76+n) | |

BR-01…BR-12 tại ZNL:44…55 (dòng = 43 + số BR).

### 2.2 Acceptance Criteria → BR (26 AC)

| AC | Hạng mục | Nhánh | Trace BR | Dòng |
|---|---|---|---|---|
| AC-01 | Shop nhắn trước (nháp → gửi thất bại → gửi lại thành công) | 1 chuỗi (gửi thất bại không thêm dòng; thành công thì có dòng dù Lan chưa phản hồi) | BR-05, BR-02, BR-13a | ZNL:77 |
| AC-02 | Tin đầu đồng bộ từ Zalo | [1] Lan nhắn Z1 · [2] chủ Z1 nhắn từ app Zalo | BR-05, BR-13a, BR-14a | ZNL:78 |
| AC-03 | Đọc và trả lời | đọc, rồi gửi trả lời — vẫn thuộc Người lạ | BR-05, BR-08 | ZNL:79 |
| AC-04 | Lời mời đang chờ | [1] Z1 gửi rồi thu hồi · [2] Lan gửi rồi Z1 từ chối (hiển thị ở gửi / nhận / thu hồi / từ chối) | BR-13b, BR-14a | ZNL:80 |
| AC-05 | Chấp nhận kết bạn | [1] user chấp nhận trên Gopany · [2] Lan chấp nhận trên Zalo, Hub gửi sự kiện; dòng cuối rời, trống, khung chat mở, giữ nháp + tệp | BR-04, BR-07, BR-12, BR-13c, BR-14a | ZNL:81 |
| AC-06 | Xóa bạn khi đã có hội thoại | [1] Z1 xóa trên Gopany · [2] một bên xóa trên Zalo, Gopany nhận sự kiện; vị trí giữa 10h và 8h, không thông báo / chưa đọc / phân công | BR-04, BR-08, BR-09, BR-13d, BR-14a | ZNL:82 |
| AC-07 | Hội thoại đang mở vào lại danh sách | dòng Lan xuất hiện ở trạng thái đang chọn | BR-07, BR-04, BR-13d | ZNL:83 |
| AC-08 | Vị trí dòng mới khi tải thêm | [1] còn trang chưa tải · [2] đã tải hết | BR-07, BR-01, BR-09 | ZNL:84 |
| AC-09 | Một khách, hai tài khoản nguồn | chỉ cặp Z2–Lan (Z1–Lan là bạn) | BR-03, BR-13c | ZNL:85 |
| AC-10 | Loại trừ hội thoại | nhóm, My Documents, nháp, OA; lời mời kèm lời chào không tạo dòng | BR-02, OOS-01 | ZNL:86 |
| AC-11 | Tài khoản khách đã xóa | [1] tra cứu lỗi tạm thời → giữ dòng · [2] xác nhận đã xóa → bỏ dòng | BR-13f, BR-14d | ZNL:87 |
| AC-12 | Kết hợp Phân loại | [1] riêng Z2 · [2] riêng VIP · [3] Z2 + VIP (trống) · [4] gắn / gỡ VIP khi ở bước 3 | BR-03, BR-12, BR-01 | ZNL:88 |
| AC-13 | Ghim hội thoại | chỉ dòng ghim của khách chưa kết bạn trong nhóm ghim, trước chưa ghim | BR-09 | ZNL:89 |
| AC-14 | Ẩn và xóa lịch sử theo user | [1] An ẩn · [2] tìm, mở lại, thoát tìm kiếm; tin mới làm hiện lại · [3] An xóa lịch sử (preview trống) | BR-03, BR-07, BR-10, BR-02 | ZNL:90 |
| AC-15 | Phân công và quyền xem chưa gán | [1] cả hai mở · [2] gán An · [3] gỡ An | BR-03 | ZNL:91 |
| AC-16 | Mở hội thoại ngoài bộ lọc từ tìm kiếm | Mai đã là bạn, mở từ tìm kiếm, thoát → Mai không ở danh sách | BR-10 | ZNL:92 |
| AC-17 | Tải lại trang | giữ Người lạ + Z1 + VIP | BR-11 | ZNL:93 |
| AC-18 | Danh sách trống nhận dòng đầu tiên | trạng thái trống → dòng; khung chat giữ "Chưa có đoạn hội thoại nào được chọn" | BR-12, BR-07 | ZNL:94 |
| AC-19 | Mất kết nối rồi kết nối lại | giữ dòng Lan khi mất kết nối; đối chiếu sau kết nối lại → dòng rời | BR-06, BR-14b | ZNL:95 |
| AC-20 | Hội thoại có trước khi triển khai | chỉ Lan (chưa kết bạn) xuất hiện; lịch sử, thẻ, ghim, phân công, chưa đọc giữ | BR-15a, BR-15d, BR-08 | ZNL:96 |
| AC-21 | Tài khoản mới liên kết | chỉ hội thoại khách chưa kết bạn xuất hiện | BR-06, BR-15a | ZNL:97 |
| AC-22 | Có tin trước khi biết quan hệ | Tất cả có thể thấy trước; khi xác định → tự vào Người lạ không tìm / không mở / không tin mới | BR-13e, BR-14c, BR-05 | ZNL:98 |
| AC-23 | Thiếu sự kiện từ bên ngoài | Lan xóa bạn từ điện thoại, Hub không gửi sự kiện; server tự đối chiếu → dòng tự xuất hiện trong thời gian tối đa "đã thống nhất" | BR-14b, BR-13d | ZNL:99 |
| AC-24 | Kết quả cũ về sau thay đổi mới | kết quả cũ "chưa kết bạn" không ghi đè; không nhân đôi | BR-14e | ZNL:100 |
| AC-25 | Lọc trước khi phân trang | 21 hội thoại, chỉ cái thứ 21 là người lạ → ở trang đầu Người lạ | BR-01 | ZNL:101 |
| AC-26 | Liên kết lại tài khoản đã xóa liên kết | khách mới xuất hiện ngay; lịch sử Lan chỉ khi khôi phục + xác định quan hệ cùng xong (thử hai thứ tự) | BR-06, BR-15c | ZNL:102 |

**Quy tắc không có AC riêng** (→ nhóm A, Expected khẳng định đúng chữ, Trace ghi BR; Hồng chốt 20/11): BR-04 vế thao tác thất bại giữ kết quả; BR-07 vế "user mất quyền xem thì thu hồi quyền hiện tại" (tham chiếu ngoài — Q-11); BR-10 vế Hoàn tác sau ẩn; BR-14a loại sự kiện thu hồi / từ chối lời mời từ bên ngoài; BR-15b vế mất kết nối trước khi có dữ liệu; BR-05 vế tin gửi từ app Zalo khi **mất kết nối**. Riêng BR-01 vế "không gọi Hub từng dòng" → nhóm B, Note "xác nhận Dev".

## 3. Risk assessment (B2-B4, theo `wiki/RISK_LANES.md` § Lanes — QA)

| Flag QA | Có? | Căn cứ |
|---|---|---|
| `security-test` | **Có (hard gate)** | Danh sách Người lạ tính **theo từng user**: quyền truy cập tài khoản, quyền xem theo phân công, quyền xem hội thoại chưa gán, trạng thái ẩn, Phân loại (ZNL:46, :19); AC-14, AC-15 (An thấy / Bình không, đổi theo phân công). Sai = lộ hội thoại ngoài quyền (Người lạ gom khách nhắn đến, chưa ai phụ trách) hoặc lộ qua phân trang / tải thêm (BR-01, AC-25). Quyền riêng tư: dữ liệu khách chưa kết bạn. Cần test rò rỉ cả ở API danh sách / tải thêm, không chỉ UI |
| `cross-service-e2e` | **Có (hard gate)** | Dữ liệu quan hệ đến từ **Hub / Zalo** (sự kiện, đồng bộ tin, đối chiếu quan hệ — ZNL:63-64, BR-05, BR-06, AC-02, AC-05[2], AC-06[2], AC-19, AC-23, AC-24), kết hợp server Gopany tính bộ lọc và FE web nhận cập nhật real time; thao tác phía khách thực hiện trên app Zalo ngoài Gopany. Cần verify E2E nhiều bên (app Zalo ↔ Hub ↔ server Gopany ↔ FE), kể cả lúc Hub thiếu sự kiện |
| `regression-scope` | **Có** | Đụng bộ lọc danh sách hội thoại đã ship (Tất cả, Cá nhân, Nhóm — Z05), ghim, ẩn / xóa lịch sử, phân công, tìm kiếm, khôi phục G010; Người lạ ⊂ Tất cả (ZNL:20, :65) |
| `flaky-risk` | **Có** | Cập nhật real time / bất đồng bộ (ZNL:59), kết quả đến muộn / đến lặp (AC-24), đối chiếu sau kết nối lại (AC-19), độ trễ tối đa chưa chốt (AC-23), thứ tự hoàn tất hai tác vụ nền (AC-26), thao tác nhiều user song song (AC-14, AC-15) |
| `data-integrity` | Không | Chỉ **phân loại lại danh sách**, không sửa lịch sử / thẻ / ghim / phân công / chưa đọc (BR-08, ZNL:111); không tính tiền / tồn / số dư. Dữ liệu suy ra, đúng-sai kiểm bằng quan sát: "không nhân đôi dòng", "không đổi thời gian tin gần nhất" là case phủ định (nhóm A) |
| `multi-tenant-isolation` | Không tính flag | ZNL không nói cô lập workspace; phạm vi theo user + cặp tài khoản (BR-03). Rò rỉ giữa user / tài khoản nằm trong `security-test` |
| `no-ac-source` | Không | Đủ AC |

- **Số flag = 4 (≥ 4) và hard gate = 2 → lane `high-risk`** (đạt cả hai điều kiện B3). Không có FEAT claim để so mâu thuẫn.
- Status `high-risk-pending-confirmation` → parent DỪNG, hỏi Hồng xác nhận scope trước Phase 2.
- **Test depth:** Happy/Edge/Error phủ đủ AC-01…AC-26 và từng nhánh `[n]`; bổ sung exploratory (đổi quan hệ nhanh liên tiếp, nhiều tài khoản, nhiều tab), a11y nhẹ, automation regression (ứng viên: bộ lọc + quan hệ + quyền), confirm scope.

## 4. Test types và skills (B5-B6)

| Test type | Có? | Ghi chú |
|---|---|---|
| `acceptance` | **có** | Luôn — AC-01…AC-26 + BR-13/14/15 |
| `system` | **có** | Luồng nhiều bước stateful: nhắn → xác định quan hệ → mời / chấp nhận / xóa bạn → vào / rời Người lạ; mất kết nối → kết nối lại; liên kết lại → khôi phục |
| `e2e` | **có** | `cross-service-e2e`: thao tác phía khách trên Zalo / sự kiện Hub → server → FE; case "Hub thiếu sự kiện" (AC-23) |
| `regression` | **có** | Tất cả, Cá nhân, Nhóm, Chưa đọc, ghim, ẩn / xóa lịch sử, tìm kiếm, nghiệp vụ phân công, khôi phục G010 — ghi ứng viên automation |
| `exploratory` | **có** | high-risk + `flaky-risk`: đổi quan hệ liên tiếp, hai user cùng lúc, kết nối chập chờn, tải thêm lúc dòng mới vào |
| `a11y` | **có (nhẹ)** | UI + high-risk: trạng thái trống ("Chưa có hội thoại với người lạ"), dòng đang chọn xuất hiện lại / focus bàn phím khi dòng thêm / bỏ — nhóm B, 2-3 case, chỉ đo được |
| `perf-smoke` | **có (không ngưỡng)** | BR-01: lọc toàn bộ phạm vi trước phân trang (AC-25, nhiều hội thoại) — ghi quan sát, không khẳng định ngưỡng (Q-13) |

**Skills gợi ý:** `qa-test-design` (state-transition cho quan hệ bạn / lời mời / xóa bạn; decision-table cho §3 × quyền × ẩn × Phân loại; boundary cho phân trang), `qa-test-types`, `qa-e2e-playwright` (UI + real time; automation chưa cấu hình → chỉ đánh dấu), `qa-api-test` (rò rỉ quyền ở API danh sách / tải thêm), `qa-test-data` (≥2 tài khoản Zalo liên kết, khách Lan / Mai, nhân sự An / Bình, Admin, thẻ VIP / Mới, OA, nhóm, My Documents, nháp), `qa-defect`, `qa-exit-criteria`. **Không nạp** `qa-testcase-mobile` (brief §5).

## 5. Câu hỏi cho BA / Dev (Q) — 13 câu, **4 chặn cục bộ**, **0 chặn toàn cục**

Quy ước brief §4: Q chặn → case viết đủ bước / dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ". Q **môi trường** (Q-04) không phải `Chờ` mà là `Blocked môi trường` khi không dựng được dữ liệu. Q không chặn → dùng GA ở mục 6. Không có Q chặn toàn cục → không đánh Chờ hàng loạt.

| Q | Chặn? | Câu hỏi | Căn cứ | Case bị ảnh hưởng |
|---|---|---|---|---|
| Q-01 | **Cảnh báo (không chặn case)** | Ô `Status` trống, Change Log trống: tài liệu đã **duyệt** (Approved) chưa? Nếu còn Draft, các điểm "cần xác nhận với Dev" (Hub, độ trễ, phạm vi dữ liệu cũ) có được chốt trước khi QA thiết kế không? | ZNL:8, :64, :69, :115-117 | Toàn feature — GA-01 |
| Q-02 | **Chặn cục bộ** | **Loại sự kiện Hub hỗ trợ**: Hub có gửi sự kiện khi (a) đối phương **xóa bạn**, (b) đối phương thu hồi / từ chối lời mời, (c) thay đổi làm từ app Zalo của tài khoản liên kết, (d) đối phương chấp nhận? Spec cũ G007 ghi webhook "đối phương xóa bạn" ở trạng thái **⏳ Pending OQ01, dev skip** — còn đúng không? Nhánh nào QA coi là "có sự kiện" (AC-05[2], AC-06[2]) và nhánh nào là "Hub thiếu → tự đối chiếu" (AC-23)? | ZNL:63-64, :81-82, :99; `G007 - Kết bạn.md:157, :347` | AC-06[2] vế đối phương xóa bạn, AC-23, case sự kiện từ bên ngoài (~3-4 case `Chờ Q-02`) |
| Q-03 | **Chặn cục bộ** (vế thời gian) | **Ngưỡng thời gian**: (a) độ trễ **tối đa** tự đối chiếu khi Hub thiếu sự kiện, và sau khi kết nối lại (AC-19); (b) "real time" / "ngay" (AC-06, AC-07, AC-22) là bao nhiêu giây khi nghiệm thu? ZNL AC-23 nói "thời gian tối đa đã thống nhất trước nghiệm thu" nhưng không có số | ZNL:59, :64, :95, :99 | AC-23, AC-19, phần ngưỡng của AC-22 (~4-5 case `Chờ Q-03`, chỉ phần số giây; phần "tự xuất hiện không cần reload" vẫn kiểm — GA-03) |
| Q-04 | **Chặn cục bộ (thực thi)** | **Cách QA dựng điều kiện khó** (môi trường): Hub test / mock? tài khoản khách Lan, Mai thật? Cách gây ra: đối phương xóa bạn / gửi / thu hồi / từ chối lời mời; "chưa từng xác định quan hệ"; tra cứu thông tin khách lỗi tạm thời; tài khoản khách bị xóa; kết quả đối chiếu đến muộn / lặp; thao tác chấp nhận / xóa bạn thất bại; hai thứ tự hoàn tất giữa khôi phục lịch sử và xác định quan hệ; mất kết nối tài khoản | ZNL:37, :63-67, :87, :100, :102 (AC-11, AC-22, AC-24, AC-26, BR-04) | ~10-14 case → `Blocked môi trường` nếu Dev không cung cấp hook / dữ liệu; viết đủ bước, ghi rõ điều kiện cần |
| Q-05 | **Chặn cục bộ** | **Phạm vi dữ liệu quan hệ hiện có trên server cho hội thoại cũ** và "nhóm liên hệ chưa thể phân loại" (nếu server thiếu dữ liệu mà Hub cũng không cung cấp) là nhóm nào? Chúng tiếp tục theo dòng "chưa có quan hệ đã xác nhận" (không vào Người lạ) đúng không? | ZNL:69, :96, :108 (AC-20, BR-15a) | Case "hội thoại cũ thiếu dữ liệu quan hệ" (~2 case `Chờ Q-05`); phần "đã xác định xong" của AC-20 vẫn kiểm |
| Q-06 | Không chặn (GA-01) | **Logic Người lạ cũ có bị ZNL thay hoàn toàn không?** TD0929 mô tả: tab Người lạ gồm 2 mục con "Tin nhắn từ người lạ" / "Tài khoản OA", có **số chưa đọc riêng**; hội thoại 1:1 người chưa kết bạn **mà mình chưa từng trả lời** mới ở Người lạ; khi mình trả lời / gửi hoặc nhận lời mời / kết bạn → về danh sách chính; chỉ phân loại sau "Gửi Gopany". ZNL: người đã trả lời vẫn ở Người lạ (AC-03), lời mời chờ vẫn ở Người lạ (AC-04), OA bị loại (BR-02), Người lạ vẫn nằm ở Tất cả (ZNL:20, :65). (a) ZNL thay hẳn TD0929? (b) mục con OA còn không? (c) số chưa đọc riêng ở Người lạ còn không (BLHT Q-14)? (d) điều kiện "Gửi Gopany" còn là điều kiện phân loại không? | ZNL:20, :33-34, :45, :65, :79-80; `tailieu/thay-doi-28-29-09.html:106-108, :113` | Ảnh hưởng chéo Z05 (§7 X-1); case HTNL viết theo ZNL (GA-01) |
| Q-07 | Không chặn (GA-05) | AC-02 "số chưa đọc xử lý theo chiều tin và nghiệp vụ hiện tại" và AC-14[3] "xóa lịch sử → vẫn thấy dòng với **preview trống**": số chưa đọc cụ thể là bao nhiêu với tin do chủ Z1 gửi từ app Zalo? Dòng sau xóa lịch sử xếp ở đâu khi không còn "tin gần nhất" (BR-09)? | ZNL:45, :78, :90 | AC-02[2], AC-14[3] — kiểm so với dòng đó ở Tất cả; vị trí sau xóa lịch sử ĐO & GHI |
| Q-08 | Không chặn (GA-06) | **Kích thước trang** và cơ chế tải thêm (cuộn vô hạn / nút)? AC-25 ngầm hiểu 20 hội thoại / trang ("20 hội thoại đầu… trang thứ hai"). Ghim có nằm ngoài đếm trang không? | ZNL:44, :84, :101 | AC-08, AC-25 — seed dựng theo page size môi trường |
| Q-09 | Không chặn (GA-03) | Khi quyền / phân công / thẻ / trạng thái ẩn đổi (BR-03, AC-12[4], AC-15), danh sách của user **tự cập nhật không cần tải lại** ở mọi trường hợp (ZNL:20 nói tự cập nhật khi đổi quan hệ; BR-03 nói "cập nhật theo kết quả mới")? Tự cập nhật trong bao lâu? | ZNL:46, :88, :91 | AC-12[4], AC-15 — quan sát không reload; số giây ghi Note |
| Q-10 | Không chặn (nhóm B) | **Nhãn "Người lạ" ở header hội thoại** (NRTT) có cùng nguồn quan hệ với bộ lọc Người lạ không? Ví dụ lời mời đang chờ, vừa xóa bạn: header có nhãn Người lạ / chip Nhóm chung không? NRTT BR-32 chỉ nói ẩn chip khi hai bên là bạn bè | `NRTT:80, :154, :482 (BR-32), :577 (AC-44)`; ZNL:81, :83 (khung chat vẫn mở) | 1-2 case nhóm B ĐO & GHI (ngoài In scope ZNL, ghi chéo) |
| Q-11 | Không chặn (GA-09) | ZNL nhiều lần dẫn "nghiệp vụ hiện tại": ẩn (đóng khung chat), **thu hồi quyền** (mất quyền xem khi đang mở), xóa lịch sử, thông báo (tin mới / lời mời), khôi phục G010, ghim. Tài liệu nguồn của từng nghiệp vụ là file nào để QA tham chiếu Expected (đặc biệt "thu hồi quyền hiện tại" và "nghiệp vụ ẩn hiện tại")? | ZNL:45, :50-53 | BR-07 vế thu hồi quyền, AC-14, BR-08 — Expected so với hành vi cùng thao tác ở Tất cả |
| Q-12 | Không chặn (GA-04) | Bảng §3 dòng "**Hai bên đã xóa bạn**" (ZNL:36): chỉ cần **một bên** xóa (Zalo hủy kết bạn cả hai phía) là hiển thị lại, đúng không? AC-06 / AC-07 chỉ mô tả một bên xóa (Z1 hoặc "một bên") | ZNL:36, :82-83 | AC-06, AC-07, AC-23 — không dựng "cả hai cùng xóa tuần tự" |
| Q-13 | Không chặn (ghi nhận) | NFR: số hội thoại tối đa / user, thời gian phản hồi mở bộ lọc, tải thêm, đổi Phân loại khi server lọc toàn bộ phạm vi trước phân trang? Không có ngưỡng | ZNL:44, :101 | 1-2 case perf-smoke nhóm B, ĐO & GHI |
| Q-14 *(Phase 2, 21/12)* | Không chặn | **"Cùng một hội thoại, An và Bình đều có quyền xem" (AC-14)**: đạt bằng cách nào ngoài việc phân công nhiều người / cấp quyền "xem chưa gán" cho cả hai? Một hội thoại có thể có **nhiều người phụ trách** không (cùng vấn đề TNCH Q-19)? Planner dựng AC-14 bằng cách **tạm cấp** An quyền xem chưa gán rồi khôi phục (TP §3.1) | ZNL:90 (AC-14), :46 (BR-03) | AC-14 — không Chờ; nếu BA nói có nhiều người phụ trách thì thêm 1 case biến thể |
| Q-15 *(Phase 2, 21/12)* | Không chặn | **Ghim (BR-09, AC-13) theo từng user hay chung hội thoại?** Seed ghim "H23" thực hiện ở bước chuẩn bị bằng **từng user được kiểm** (Admin, Bình); nếu ghim là dữ liệu chung thì ghim một lần. **Căn cứ tạm (đồng bộ 21/12 sau Phase 3):** `tailieu/G009 - Tính năng bổ sung Chat.md:248` (BR19 v1.12: ghim **per-user**, tối đa 5 hội thoại / user, A ghim / bỏ ghim không ảnh hưởng người khác) + `tailieu/G024 - Thao tác hội thoại (Ẩn, Xoá lịch sử, Báo xấu) (1).md:148` (BR11: ẩn hội thoại đang ghim → tự bỏ ghim; Hoàn tác khôi phục cả ẩn lẫn ghim) — seed khớp per-user; **vẫn cần BA xác nhận áp cho Người lạ** | ZNL:52, :89 | AC-13, BR-09 — Expected chỉ khẳng định "dòng ghim của người lạ đứng trước nhóm chưa ghim"; ghi nhận phạm vi ghim vào Note |
| Q-16 *(Phase 2, 21/12)* | Không chặn | **"Mất kết nối" (BR-06, AC-19) có gồm user bấm "Ngắt kết nối" trên Gopany (G001) không?** Planner dựng TK mất kết nối Z4 bằng cách này (GA-02) | ZNL:49, :95 | AC-19, BR-06, BR-15b — Note ghi cách dựng; nếu BA nói chỉ gồm sự cố mạng → đổi cách dựng / `Blocked` |
| Q-17 *(Phase 3, 21/12; mã tạm Q-P1-01)* | Không chặn | **AC-07 "xóa bạn với Lan thành công từ đầu hội thoại"**: thao tác xóa bạn ở đầu hội thoại là nút / menu nào? G007 chỉ mô tả xóa bạn từ Danh bạ (UC-05), G012 không có xóa bạn. Dùng Danh bạ khi đang mở hội thoại có được không? | ZNL:83 | [HTNL_022] (fallback Danh bạ ở cửa sổ thứ hai, ghi Note) |
| Q-18 *(Phase 3; Q-P1-02)* | Không chặn | **AC-01 / BR-05 "tin gửi thất bại chưa đưa hội thoại nháp vào danh sách"**: "danh sách" chỉ Người lạ hay gồm cả Tất cả? Sau gửi thất bại, Tất cả có hiện dòng với tin lỗi không? | ZNL:48, :77 | [HTNL_007] (chỉ chấm Người lạ; Tất cả ghi Data) |
| Q-19 *(Phase 3; Q-P2-01)* | Không chặn | **TK đang chọn trong Phân loại bị bỏ chia sẻ / user mất quyền TK giữa chừng**: Phân loại giữ hay tự bỏ giá trị; danh sách hiển thị gì; tải lại (BR-11) áp thế nào với TK không còn quyền? | ZNL:46, :54 | Nhóm B [HTNL_115]; Note [HTNL_051] |
| Q-20 *(Phase 3; Q-P2-02)* | Không chặn | **Request trực tiếp ngoài quyền** (TK không chia sẻ, hội thoại gán người khác, danh sách trộn): từ chối kèm mã lỗi nào, hay thành công với danh sách rỗng / đã lọc? Tài liệu không có contract API | ZNL:46 | [HTNL_033], [HTNL_034], [HTNL_036], [HTNL_051] — Expected chỉ khẳng định "từ chối / không lộ" |
| Q-21 *(Phase 3; Q-P3-01)* | Không chặn | **BR-07 "giữ vị trí cuộn"** khi chèn / rời dòng **phía trên** khung nhìn: giữ khoảng cuộn (dòng đang nhìn dịch) hay neo dòng đang nhìn? | ZNL:50 | [HTNL_066], [HTNL_067] |
| Q-22 *(Phase 3; Q-P3-02)* | Không chặn | **Liên hệ chưa có hội thoại (H27)** có xuất hiện khi tìm theo **tên** không, hay chỉ theo SĐT (G017)? Seed đã bổ sung SĐT H27 = 0900100027 (TP §3.3) | ZNL:53; G017:274 | [HTNL_075] |
| Q-23 *(Phase 3; Q-P4-01)* | Không chặn | **Hội thoại TK khách đã bị xóa** (`ZNL:38`) còn ở **Tất cả** không (tài liệu chỉ nói Người lạ; khác dòng "chưa có quan hệ" `ZNL:65` nói rõ vẫn ở Tất cả)? | ZNL:38, :65 | [HTNL_088], [HTNL_089] (chỉ chấm Người lạ) |
| Q-24 *(Phase 3; Q-P4-02)* | Không chặn | **Hub đồng bộ lặp tin đã xử lý** (`ZNL:67`) có bị coi là "tin mới" làm hiện lại hội thoại user đang ẩn (BR-10) không? | ZNL:67 | [HTNL_104] (case tránh gửi tin lặp) |

Tổng **13 Q gốc + 3 Q bổ sung ở Phase 2 (Q-14, Q-15, Q-16) + 8 Q bổ sung ở Phase 3 (Q-17…Q-24; ID gốc ở `_parts-NR-HOI-THOAI-NGUOI-LA/ID-MAP.md`), đều không chặn: 4 chặn cục bộ** (Q-02, Q-03, Q-04, Q-05), **1 cảnh báo** (Q-01), 19 không chặn (8 gốc + Q-14…Q-24), **0 chặn toàn cục**. Case `Chờ` dự kiến **~9-11** (Q-02 ~3-4, Q-03 ~4-5, Q-05 ~2); `Blocked môi trường` ~10-14 (Q-04). Không làm hàng loạt. **Thực tế sau Phase 3 (21/12): 127 case (A 112 · B 15), `Chờ` 8 (Q-02 ×4, Q-03 ×3, Q-05 ×2; [HTNL_100] tính cả Q-02 và Q-03), Blocked môi trường có điều kiện 32** (xem TP §7.0).

## 6. Giả định (GA) — **ĐÃ DUYỆT 21/12/2026** (Hồng, brief OUTLINE-2112 §5.2: duyệt hết GA-01…GA-11). Case dựa GA ghi `GA-nn` ở Trace; Q liên quan vẫn gửi BA

| GA | Giả định đề xuất | Q | Dùng cho |
|---|---|---|---|
| GA-01 | Coi bản 21/12 (Status trống) là **bản hiện hành**; ZNL **thay thế** logic Người lạ cũ (TD0929:106-108): người đã trả lời vẫn ở Người lạ, lời mời chờ vẫn ở Người lạ, OA không thuộc Người lạ, Người lạ ⊂ Tất cả (ZNL:20, :65). Mục con OA, số chưa đọc riêng, điều kiện "Gửi Gopany" **không kiểm** (chưa có trong ZNL). Nếu Status thực là Draft và đổi → viết lại phần đổi | Q-01, Q-06 | Toàn feature, BR-05, BR-13 |
| GA-02 | Môi trường: ≥ 2 tài khoản Zalo liên kết (Z1, Z2), khách Lan / Mai bằng tài khoản Zalo thật, thao tác phía khách làm trên app Zalo thật; điều kiện không gây được (chưa xác định quan hệ, tra cứu lỗi tạm thời, khách bị xóa, kết quả đến muộn / lặp, thứ tự hoàn tất tác vụ nền, thao tác thất bại) → `Blocked môi trường` (viết đủ bước, ghi điều kiện), **không** đánh `Chờ`, trừ khi Dev cung cấp hook | Q-04 | AC-11, AC-22, AC-24, AC-26, BR-04 |
| GA-03 | "Real time / ngay / tự cập nhật" kiểm bằng quan sát **đồng thời** không tải lại trang (cửa sổ cạnh nhau hoặc quay màn hình có đồng hồ), ghi thời gian thực tế vào Note, **không khẳng định số giây**; chỉ vế ngưỡng "thời gian tối đa tự đối chiếu" `Chờ Q-03`. Danh sách tự cập nhật khi đổi quyền / phân công / thẻ / ẩn (ZNL:46) | Q-03, Q-09 | AC-05…AC-07, AC-12[4], AC-15, AC-19, AC-22, AC-23 |
| GA-04 | "Hai bên đã xóa bạn" = quan hệ bạn bè không còn (một bên xóa đã đủ), theo AC-06 / AC-07 | Q-12 | BR-13d, AC-06, AC-07, AC-23 |
| GA-05 | Số chưa đọc, preview, ghim, phân công, thời gian tin gần nhất ở Người lạ **trùng đúng** giá trị của dòng đó ở Tất cả (BR-08 giữ nguyên, "theo nghiệp vụ hiện tại" = như Tất cả); sau xóa lịch sử chỉ khẳng định dòng còn + preview trống, vị trí ĐO & GHI | Q-07 | AC-02, AC-03, AC-06, AC-14[3], AC-20 |
| GA-06 | Kích thước trang = cấu hình môi trường test (AC-25 gợi ý 20 hội thoại chưa ghim / trang); seed dựng N = page size + 1; nếu khác 20 thì chỉnh seed trong TP và ghi Note | Q-08 | AC-08, AC-25 |
| GA-07 | Vai trò / phạm vi quyền theo hành vi hiện tại (`G017:274` BR03; G002; Z05): Admin xem toàn workspace; nhân sự theo phân công + quyền "xem hội thoại chưa gán". Dữ liệu 1 Admin + 2 nhân sự (An, Bình); kiểm rò rỉ ở UI **và** API danh sách / tải thêm / đổi Phân loại (mô tả bằng lời, không payload) | — | BR-03, AC-09, AC-12, AC-14, AC-15 |
| GA-08 | Phạm vi nền tảng: web desktop, 1 trình duyệt đại diện, cửa sổ ≥ 1220 px (tránh ngưỡng responsive Z01); không kiểm mobile / app Zalo ngoài thao tác phía khách | — | Mọi case |
| GA-09 | "Nghiệp vụ hiện tại" (ẩn, thu hồi quyền, xóa lịch sử, thông báo, ghim, khôi phục G010) = hành vi bản build đang test; case chỉ khẳng định phần ZNL nói rõ (vd tự ẩn → đóng khung chat) và so với hành vi cùng thao tác tại Tất cả; không khẳng định chữ / hiệu ứng | Q-11 | BR-07, BR-08, BR-10, AC-14 |
| GA-10 | "Không phát thông báo riêng" (BR-08) kiểm bằng quan sát: không toast, không âm, không tăng huy hiệu chuông / số chưa đọc do **việc thêm / bỏ dòng**; thông báo của tin / lời mời mới vẫn theo hiện tại | — | BR-08, AC-06, AC-20 |
| GA-11 | "Phân loại" = nút Phân loại (Z05) chọn tài khoản + thẻ, kết hợp **AND** (AC-12[3] trống khi Z2 + VIP không có hội thoại chung); F5 cùng tab giữ lọc (BLHT GA-04 đã duyệt) | — | AC-12, AC-17 |

## 7. Ảnh hưởng chéo (rà chéo brief §3) — chỉ báo, **không sửa** file khác

Đã grep `tailieu/` và `wiki/qa/test-cases/` (trừ danh sách cấm brief §5): `Người lạ`, `chưa kết bạn`, `Quản lý tin nhắn`, `Đang đồng bộ dữ liệu`, webhook xóa bạn.

| # | Nơi | file:dòng | Ảnh hưởng |
|---|---|---|---|
| X-1 | **Z05 BLHT — logic Người lạ bị lật** (mức cao) | `wiki/qa/intake/INTAKE-CRNR-BO-LOC-HOI-THOAI.md:171` (GA-01: "Người lạ = hành vi đang chạy trước CR… dữ liệu không có người lạ chưa từng trả lời"), `:153` (Q-02 OA), `:190` (TD0929 bị lật), `:259` (Q-14 số chưa đọc) · `wiki/qa/test-cases/CRNR-BO-LOC-HOI-THOAI.md:239` (Q-01 chặn cục bộ: `Chờ` [BLHT_022], [BLHT_030], [BLHT_032]), `:240` (Q-02 OA: `Chờ` [BLHT_015], [BLHT_023]), `:252` (Q-14), `:325` (AC-19: [BLHT_020], [BLHT_021]), `:357` (seed: Người lạ = chưa kết bạn **chưa từng trả lời**; LA-N2, MA-N1, HV-N1 "thuộc danh sách chính"; đáp án Người lạ của U-NV rỗng, U-ADM chỉ "Tạ Minh Khôi"), dòng `:55-57, :66, :68` (case dùng "chưa từng trả lời") | ZNL **lật** GA-01 / seed `:357`: AC-03 (ZNL:79), BR-05 (ZNL:48), §3 (ZNL:33-34) nói người **đã trả lời** và **có lời mời chờ** vẫn ở Người lạ; ZNL:20, :65 nói Người lạ vẫn nằm ở Tất cả → **trả lời phần lớn Z05 Q-01** (có nằm ở Tất cả); BR-02 (ZNL:45) loại OA khỏi Người lạ → **trả lời một phần Z05 Q-02**. Case Z05 hồi quy "Người lạ" (đáp án rỗng / chỉ Tạ Minh Khôi) có thể sai sau khi ZNL duyệt. **Báo Hồng; không sửa**; cân nhắc re-review Z05 sau khi duyệt GA-01 |
| X-2 | TD0929 (logic cũ tab Người lạ) | `tailieu/thay-doi-28-29-09.html:106-108, :113` | Cũ: mục con OA, số chưa đọc riêng, chỉ người chưa từng trả lời, trả lời / kết bạn → về danh sách chính, chỉ phân loại sau "Gửi Gopany". ZNL thay đổi / lật các điểm này → Q-06, GA-01 |
| X-3 | G007 Kết bạn (phụ thuộc sự kiện) | `tailieu/G007 - Kết bạn.md:157` (BR15: webhook đối phương xóa bạn → STRANGER, **⏳ Pending OQ01, dev skip**), `:347` (OQ01 chờ xác nhận Dev), `:158` (BR16) | Nguồn dữ liệu của AC-06[2] / AC-23 / ZNL:64 ("đặc biệt khi đối phương xóa bạn"). Nếu OQ01 còn mở thì nhánh "đối phương xóa bạn có sự kiện" không có thực → chỉ còn nhánh tự đối chiếu → Q-02, Q-03 |
| X-4 | G012 Nút Kết bạn trong hội thoại | `tailieu/G012 - Nút Kết bạn trong hội thoại (2).md:153` (BR01), `:159` (BR07: lời mời đến → 2 nút Chấp nhận / Từ chối) | Phụ thuộc thao tác của AC-04, AC-05[1] (chấp nhận trên Gopany) — dùng làm điểm vào; không mâu thuẫn |
| X-5 | G010 Soft delete & Khôi phục | `tailieu/G010 - Soft Delete & Khôi phục dữ liệu (1).md:24, :116, :250, :297` | ZNL:110, AC-26 phụ thuộc: tài khoản liên kết lại, banner "Đang đồng bộ dữ liệu", lịch sử "không xuất hiện từng phần" (:297 AC-BR07), người dùng nhắn / tạo dữ liệu mới ngay (:116 BR08). **Khớp** với AC-26 (khách mới xuất hiện ngay, lịch sử chỉ khi hoàn tất) |
| X-6 | NRTT nhãn / chip header "Người lạ" | `tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md:80, :154, :482 (BR-32), :577 (AC-44)` · `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG.md` (134 dòng khớp "Người lạ", nhãn header) · `wiki/qa/test-cases/CRNR-PHO-NHOM.md:198` (header nhãn "Người lạ" + chip Nhóm chung) | NRTT / Z07 định nghĩa nhãn header "người lạ" riêng (ẩn chip khi thành bạn bè). ZNL không nhắc header → Q-10; case NRTT / Z07 **không bị ZNL lật** (khác bộ lọc danh sách), chỉ cần thống nhất định nghĩa "người lạ" nếu có lời mời chờ / sau xóa bạn |
| X-7 | G017 Tìm kiếm hợp nhất | `tailieu/G017 - Tìm kiếm hợp nhất (2).md:274` (BR03 phạm vi tìm của Staff / Admin), `:302` (BR23 bộ nhớ kết quả tách theo user) | BR-10 / AC-14 / AC-16 (tìm kiếm theo phạm vi quyền xem hiện tại) phụ thuộc; không mâu thuẫn. OOS-02: tìm kiếm không giới hạn trong Người lạ |
| X-8 | G020 Bộ lọc hội thoại & Folder thẻ | `tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md:19, :48, :65, :220-223` | grep "Người lạ" trong G020 = **0 kết quả** → spec G020 không định nghĩa Người lạ, không mâu thuẫn; vẫn gọi màn là "Quản lý tin nhắn" (đã báo ở intake Z04 X-2) |
| X-9 | `CR-001.md` (R6) | `wiki/qa/test-cases/CR-001.md:224` | Ghi "`thay-doi-28-29-09.html` L107-108 'Người lạ'… chưa đọc lại vòng này → chưa phủ". ZNL lật TD0929:108; điểm này **không còn là cơ sở** cho chuyển hội thoại. Chỉ báo, không sửa |
| X-10 | Các feature khác cùng nhóm | `wiki/qa/test-cases/NR-TK-LIEN-KET.md` (grep "Người lạ" = 0), `NR-TIM-NHOM-CHUNG.md` (0), `NR-NGUOI-GUI-TEN-FILE.md:44` (chỉ seed khách K7 "chưa kết bạn"), `CR-001.md:121, :133` (tên gợi nhớ khách chưa kết bạn, G032) | Không ảnh hưởng. Z12 (Phân loại tài khoản) chỉ liên quan khi chọn tài khoản trong Phân loại (AC-12) — ghi trong TP |

**Kết luận rà chéo:** ảnh hưởng đáng kể **duy nhất** là Z05 BLHT (X-1) và TD0929 (X-2). Không có case feature khác cần sửa ngoài Z05; không sửa gì trong run này.

## 8. Ước lượng case và chia part

Cơ sở: 26 AC (nhiều nhánh), 12 BR + BR-13 (6) + BR-14 (5) + BR-15 (4), ma trận vai trò (Admin / An / Bình) × quan hệ (6 trạng thái) × ẩn × Phân loại, security (UI + API), hồi quy, phủ định OOS, nhóm B (a11y, exploratory, perf-smoke, header Q-10). Tham chiếu cùng cỡ: TNCH 45 AC → 224 case; BLHT 21 AC → 161 case (số thực). Ước **~170 case** (khoảng 150-190), nhóm A ~85%, nhóm B ~15%. **Thực tế sau Phase 3 (21/12): 127 case** (A 112 · B 15) — thấp hơn ước vì không độn: mỗi AC / nhánh / dòng BR-13 / cạnh state-transition một case, biến thể user gom ở decision table (TP §7.0).

| Part | Chủ đề | AC / BR chính | Ước case |
|---|---|---|---|
| P1 | Điều kiện hiển thị theo quan hệ: tin đầu tiên (hai chiều), đọc / trả lời, lời mời (gửi / nhận / thu hồi / từ chối), chấp nhận kết bạn, xóa bạn, hội thoại đang mở vào / rời danh sách, loại trừ (nhóm, My Documents, nháp, OA, lời mời kèm lời chào), thao tác thất bại | BR-02, 04, 05, 08, 13; AC-01…AC-07, AC-10 | ~46 |
| P2 | Quyền xem và phạm vi theo user: một khách hai tài khoản, Phân loại (tài khoản × thẻ × gắn / gỡ), ẩn / xóa lịch sử theo user, phân công / quyền chưa gán, **security UI + API** (rò rỉ, tải thêm, đổi Phân loại) | BR-03, BR-07 (ẩn), BR-10; AC-09, AC-12, AC-14, AC-15 | ~40 |
| P3 | Danh sách: vị trí dòng mới (còn trang / đã tải hết), ghim, sắp xếp, lọc trước phân trang, tìm kiếm + thoát tìm kiếm + hoàn tác ẩn, tải lại, danh sách trống ↔ dòng đầu tiên, khung chat đang mở (giữ nháp / tệp, đánh dấu dòng), hồi quy Tất cả / Cá nhân / Nhóm / Chưa đọc | BR-01, 07, 09, 10, 11, 12; AC-08, 13, 16, 17, 18, 25 | ~40 |
| P4 | Nguồn dữ liệu & thời điểm cập nhật: Hub có / thiếu sự kiện, chưa xác định quan hệ, đối chiếu thất bại, đến muộn / lặp, khách bị xóa, mất kết nối / kết nối lại, hội thoại cũ, tài khoản mới liên kết, liên kết lại + khôi phục; exploratory, a11y, perf-smoke, header Q-10 | BR-06, 14, 15; AC-11, 19…24, 26 | ~48 |

Số case `Chờ`: ~9-11 (Q-02 / Q-03 / Q-05); `Blocked môi trường` ~10-14 (Q-04, tập trung P4). Case dựa GA ghi `GA-nn` ở cột Trace. Mỗi part ≤ ~60.

## 9. Dữ liệu test cần chuẩn bị (gợi ý cho planner)

- Workspace có 1 Admin + 2 nhân sự An, Bình (An được xem hội thoại gán cho mình; Bình xem gán cho mình + chưa gán); ≥ 2 tài khoản Zalo liên kết Z1, Z2 (Z1 / Z2 chia sẻ cho An, Bình), 1 tài khoản có thể mất kết nối, 1 tài khoản mới liên kết, 1 tài khoản từng xóa liên kết để liên kết lại.
- Khách: Lan (chưa kết bạn Z1, Z2), Mai (là bạn Z1), khách mới nhắn đến; khách bị xóa tài khoản (nếu có); một tài khoản OA (tái dùng "Gopany Shop OA" của seed Z05); nhóm, My Documents, hội thoại nháp.
- Thẻ VIP, Mới (AC-12); hội thoại ghim (AC-13); 21 hội thoại (20 bạn + 1 người lạ) cho AC-25 theo page size (Q-08); ba hội thoại chưa ghim 10h / 9h / 8h cho AC-06.
- Thao tác phía khách trên app Zalo thật: nhắn, gửi / thu hồi / từ chối / chấp nhận lời mời, xóa bạn (Q-04).
- **Bổ sung seed sau Phase 3 (21/12, chi tiết ở TP §3.3–3.4):** cặp Z4–Lan C2 (BR-05 gửi từ app Zalo khi mất kết nối); Lan F = "Z3 đã gửi lời mời" (AC-05[2]); SĐT H27 (Q-22); đổi tạm CG05 / DG10 / DG21 / LD, ghim tạm, VIP tạm H01, hook H30 / H31 / H20 / H08 / H09, Z7 / Z8 đặt lại. **Chưa có seed:** khách có hội thoại với 2 TK (BR-14a vế "đúng cặp" — đề xuất "Lan S", không viết case); số chưa đọc cố định (hồi quy "Chưa đọc").
- Security: gọi trực tiếp API danh sách / tải thêm bằng phiên của An / Bình (qa-api-test), mô tả bằng lời, không payload.

## 10. Điểm báo gate (parent DỪNG, Hồng xác nhận)

1. **Lane high-risk** (4 flag + 2 hard gate `security-test`, `cross-service-e2e`): Hồng giữ lane và chọn tiếp Phase 2-3 (shift-left, case chờ ghi `Chờ Q-nn` / `Blocked môi trường`) hay dừng chờ BA.
2. **Status trống / chưa rõ duyệt** (Q-01): tiếp tục thiết kế trên bản 21/12 (GA-01) hay chờ BA xác nhận duyệt.
3. **Duyệt GA-01…GA-11** — **ĐÃ DUYỆT 21/12** (Hồng, brief OUTLINE-2112 §5.2), gồm GA-01 (ZNL thay logic cũ) và GA-02 (Blocked môi trường).
4. **4 Q chặn cục bộ** gửi BA / Dev song song: Q-02 (sự kiện Hub), Q-03 (ngưỡng thời gian), Q-04 (cách dựng dữ liệu / Hub test), Q-05 (dữ liệu quan hệ hội thoại cũ).
5. **Ảnh hưởng chéo Z05** (X-1): có re-review Z05 BLHT sau khi duyệt GA-01 không (ngoài phạm vi run này, chỉ báo).
6. Automation chưa cấu hình: "automation regression" chỉ đánh dấu ứng viên (bộ lọc + quan hệ + quyền).

## 11. Return cho parent (YAML)

```yaml
status: high-risk-pending-confirmation
featureId: "NR-HOI-THOAI-NGUOI-LA"
lane: high-risk
flags: [security-test, cross-service-e2e, regression-scope, flaky-risk]
hardGatesTriggered: [security-test, cross-service-e2e]
testDepth: "Happy/Edge/Error đủ AC-01…AC-26 + §3/§5/§7 + exploratory + a11y nhẹ + automation regression (đánh dấu ứng viên, automation chưa cấu hình) + confirm scope với Hồng"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Danh sách Người lạ tính theo quyền từng user (rò rỉ hội thoại khách chưa kết bạn) và theo quan hệ lấy từ Hub/Zalo, cập nhật real time → 2 hard gate (security-test, cross-service-e2e) + regression-scope + flaky-risk = 4 flag. Status tài liệu trống (rủi ro chưa duyệt). ZNL lật logic Người lạ cũ → ảnh hưởng chéo Z05 BLHT."
nextAction:
  - "high-risk-pending-confirmation -> parent DỪNG, hỏi Hồng: giữ lane, duyệt GA-01…GA-11, xử lý Status trống, rồi chọn tiếp Phase 2-3 (case chờ Q-02/03/05 ghi Chờ; Q-04 Blocked môi trường) hoặc chờ BA"
  - "ước ~170 case, 4 part; 13 Q (4 chặn cục bộ, 0 chặn toàn cục); 11 GA đề xuất"
```
