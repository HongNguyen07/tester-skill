---
featureId: NR-THONG-TIN-TK-NHOM-CHUNG
caseCode: "TTN1…TTN6 (một mã mỗi phần P1…P6; thay mã TTNC chung — Hồng chốt 2026-11-20)"
title: "[Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại"
sourceDoc: "tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md (633 dòng; New Request, Date 09/11/2026, Status Approved, ID N/A, Priority High, Requested by Mingi - Khách hàng, BA Nguyễn Thị Phương Thảo; Change Log trống; Hồng gửi 16/11/2026, lưu nguyên văn)"
specDependencies: "tailieu/G002 - Chia sẻ tài khoản Zalo cho Staff.md · tailieu/G003 - Chat.md · tailieu/G007 - Kết bạn.md · tailieu/G012 - Nút Kết bạn trong hội thoại (2).md · tailieu/CR-001 - Quyền kết bạn của nhân sự.md · tailieu/G032 - Đổi tên gợi nhớ (1).md (bản hiệu lực; KHÔNG dùng 'G032 - Đặt tên gợi nhớ.md') · tailieu/G008 - Quản lý nhóm.md · tailieu/G026 - Cài đặt nhóm (1).md · tailieu/G033 - Màn Link nhóm (1).md · tailieu/G011 - Panel Thông tin.md · tailieu/G024 - Thao tác hội thoại (Ẩn, Xoá lịch sử, Báo xấu) (1).md · tham chiếu thêm: G013, G030, G034, [CR] trình xem ảnh (1), [CRNR] trình xem ảnh (1), [CR] lịch sử nhóm (1), [NR] đổi tên nhanh"
uiReference: "Figma node 708-54753 (NRTT:9) — QA chưa truy cập được; không có ảnh UI trong file"
createdBy: QA
createdAt: 2026-11-16
updatedBy: QA
updatedAt: 2026-12-08
phase: "Phase 1 — intake & classification (CHƯA có plan / case); gate đã chốt 2026-11-20"
totalQuestions: 43   # Q-01..Q-25 intake + Q-26..Q-31 đợt 1 + Q-32..Q-39 phát sinh Phase 3 đợt 2 (P2, P4, P5) + Q-40..Q-43 phát sinh Phase 3 đợt 3 (P6)
status: high-risk-confirmed
confirmedAt: 2026-11-20
confirmedBy: "Hồng · 2026-11-20 · /qa-orchestrator"
lane: high-risk
---

# INTAKE — NR Xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại

## 0. Quyết định của Hồng 2026-11-20

Hồng chốt qua hộp hỏi /qa-orchestrator ngày 2026-11-20:

1. **Gate high-risk: tiếp Phase 2–3 ngay (shift-left).** `status: high-risk-confirmed`, `confirmedBy: Hồng · 2026-11-20 · /qa-orchestrator`. Case phụ thuộc câu trọng yếu vẫn viết đủ bước / dữ liệu, Expected ghi `Chờ Q-nn` và **không tính phủ**; câu hỏi gửi BA song song.
2. **Phạm vi: plan đủ 6 phần, case theo đợt.** Test plan phủ cả P1…P6. **Đợt 1:** viết case P1 + P3, review rồi **dừng cho Hồng xem**. **Đợt 2:** P2 + P4 + P5. **Đợt 3:** P6. Mỗi phần một file riêng `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P<n>.md`, mã case `TTN<n>` (P1 → `TTN1`, …, P6 → `TTN6`), **thay cho** mã chung `TTNC` đề xuất ban đầu. Đã grep `wiki/qa` (trừ file bị cấm): `TTN1`…`TTN6` chưa dùng.
3. **Mức câu hỏi: chấp nhận mức đề xuất.** Trọng yếu, chặn viết một phần: Q-02, Q-03, Q-04, Q-05. Trọng yếu, chặn thực thi: Q-06, Q-23. Không trọng yếu: Q-01, Q-07…Q-22, Q-24, Q-25.
4. **GA (Hồng chốt bổ sung 2026-11-20):** **GA-05, GA-06, GA-07 ĐÃ DUYỆT** (Hồng · 2026-11-20). **GA-01, GA-02, GA-03, GA-04, GA-08 KHÔNG được chọn** → case liên quan ghi `Chờ Q-nn` theo Q gốc: GA-01 → `Chờ Q-05`, GA-02 → `Chờ Q-02`, GA-03 → `Chờ Q-03`, GA-04 → `Chờ Q-06`, GA-08 → `Chờ Q-04` (không tính phủ).
5. **Hard gate:** Hồng đã được hỏi và **giữ cả 4** (`security-test`, `multi-tenant-isolation`, `data-integrity`, `cross-service-e2e`).
6. **Ranh giới plan:** Hồng đồng ý 2 ngoại lệ so với quy tắc "mất quyền / ngắt kết nối giữa chừng thuộc P6": **B1a** — AC-49[2], AC-60, AC-79, AC-83 thuộc **P4**; **B1b** — AC-82, AC-91 thuộc **P3**. Cột Slice §2.2 đã xếp đúng như vậy (không phải sửa).
7. **Plan `wiki/qa/test-plans/TP-NR-THONG-TIN-TK-NHOM-CHUNG.md` là bản hiệu lực cho phân nhóm**; ID case `[TTN<n>_<NN>]` (khớp intake §9).

Các mục bên dưới đã chỉnh cho khớp (frontmatter, quy ước, §3 gate, §9, §10, §11, §13, §14). Chỗ nào còn ghi "đề xuất chia slice" là lịch sử; phạm vi hiện hành theo khối này.

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case. Không dispatch agent khác.
> **Quy ước trích dẫn:** `NRTT:<dòng>` = dòng trong file NR nguồn. `G002:`, `G003:`, `G007:`, `G008:`, `G011:`, `G012:`, `G013:`, `G024:`, `G026:`, `G030:`, `G033:` = dòng trong file hiện hành cùng mã trong `tailieu/`. `G032:` = `G032 - Đổi tên gợi nhớ (1).md`. `CR001:` = `CR-001 - Quyền kết bạn của nhân sự.md`. `CRAV:` = `[CR] Bổ sung các thao tác đối với ảnh đang được mở ra xem trong đoạn chat (1).md`. `CRNR:` = `[CRNR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh (1).md`. `CRLS:` = `[CR] [Zalo Chat] Điều chỉnh chức năng xem lịch sử nhóm cho thành viên mới (1).md`. `EP-n` = dòng n bảng Entry Points (NRTT:71-83). `UF-0x.n` = bước n của User Flow.
> **Quy ước project đã áp dụng (giống `INTAKE-NR-DA-XEM-TIN-GUI.md`, `INTAKE-CR-THONG-BAO-CHAT.md`):** (1) Không `wiki/features/FEAT-*.md`, không `.project-config.yml` → config inline; featureId = `NR-THONG-TIN-TK-NHOM-CHUNG`, mã case theo phần `TTN1`…`TTN6`, mỗi phần một file `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P<n>.md` (Hồng chốt 2026-11-20, thay mã chung `TTNC` đề xuất ban đầu; đã grep — chưa dùng); không claim, không tick FEAT §4.4. (2) File trong `tailieu/` là bản duy nhất, hiện hành; spec khác chưa phản ánh NR = spec chưa cập nhật → Đ-xx / Q-xx, không báo "thiếu file". (3) Trục truy vết: BR-01…BR-55 (52 mã) + AC → BR do QA suy (AC trong NR **không** ghi mã BR — đã kiểm: không có `BR-` nào trong bảng AC NRTT:532-623). (4) Q chặn một nhóm case → Expected ghi `Chờ Q-nn`; Q chặn toàn cục → giả định minh bạch GA-xx (§10) — **mọi GA ở đây là ĐỀ XUẤT, chưa ai duyệt**. (5) Gate high-risk: Hồng chốt 2026-11-20 tiếp Phase 2–3 ngay (§0).

## 1. Nguồn và AC-source (B1)

- **AC-source = NR**: §10 Acceptance Criteria dạng Given/When/Then, **90 AC** (AC-01…AC-93 trừ AC-81, AC-85, AC-86; NRTT:532-623), §8 Business Rules **52 BR** (BR-01…BR-55 trừ BR-13, BR-24, BR-53; NRTT:451-504), §9 Toast **11 mã** (TOAST-01, 02, 04, 05, 06, 09, 10, 11, 14, 15, 16; NRTT:512-524), bổ trợ bởi §4 Entry Points (NRTT:59-83), §5 User Flow UF-01…UF-09 (NRTT:87-231), §6 UI Specification (NRTT:235-376), §7 bảng quy tắc 7.1.1 / 7.1.2 / 7.2 / 7.3 (NRTT:380-447). Đủ kỳ vọng đo được → **không `blocked-no-ac`**.
- Ghi chú chung của AC (NRTT:530): mặc định TK Zalo đang liên kết **đang kết nối**; user A **không** Admin, không quyền Quản lý tài khoản Zalo, Phân công khách hàng, Quản lý nhóm, Hiển thị cuộc hội thoại chưa gắn nhân sự — trừ AC nêu khác.
- Phạm vi: **web desktop**, hội thoại cá nhân + nhóm trong phạm vi user được xem (NRTT:26). Popup mới: Thông tin tài khoản, Nhóm chung, Thông tin nhóm, Danh sách thành viên, Xác nhận xóa; chip Nhóm chung; Sidebar Nhóm chung; popover thao tác nhóm; chế độ chọn nhiều (NRTT:28-36).
- Giữ nguyên (NRTT:38): phân quyền TK Zalo + "hội thoại chưa gắn nhân sự" (G002), mở hội thoại / tự gán / cảnh báo mất kết nối (G003), kết bạn (G007, G012, CR-001), tên gợi nhớ (G032), quản lý nhóm (G008, G026), link nhóm (G033), ảnh/video (G011), lịch sử (G024), **màn 403 hiện tại**.
- Ngoài phạm vi (NRTT:42-46): thay ảnh đại diện; thêm người vào nhóm / phân công nhanh; Từ chối kết bạn, Chặn, Báo xấu, Xóa bạn tại popup; tìm nhóm theo tên thành viên ở thanh tìm kiếm; chia sẻ danh thiếp.
- Vị trí **không** mở popup (giữ hành vi cũ, NRTT:61-69): danh sách hội thoại, kết quả tìm kiếm, **tên** tại header, avatar trong tin trích dẫn, mention, reaction, **popup Thông tin tin nhắn**.
- **Không có:** Figma truy cập được (NRTT:9 — Figma MCP giới hạn lượt), State machine, API contract, mã lỗi BE, version / Change Log (NRTT:627-631 trống). Chưa biết build / Dev assignee.

| Spec liên quan | Có trong `tailieu/`? | Dùng để |
|---|---|---|
| G002 v1.2 | Có | Quyền "Hiển thị cuộc hội thoại chưa gắn nhân sự" (G002:52, BR04 :138, BR09 :139), Admin / QLTK (G002:25-26), thu hồi chia sẻ (G002:165), kết nối lại bằng QR = TK mới (G002:141) |
| G003 v1.11 | Có | E02 cảnh báo mất kết nối (G003:266), BR10 ngắt kết nối chỉ xem (G003:306), BR12 unassign ẩn ngay (G003:308), BR18 (G003:314), **BR26 mở hội thoại nháp + auto-assign** (G003:322) |
| G007 / G012 (2) / CR-001 | Có | Nút Kết bạn trong hội thoại: **BR05 bắt buộc confirm** (G012:157), BR06 ẩn khi DISCONNECTED (G012:158), Chấp nhận không confirm (G012 BR10); CR-001 đề xuất G007 BR18/BR19 "4 lối bình đẳng, không lối nào thêm điều kiện quyền" (CR001:119-120); G007 BR17 nhóm chung độc lập quan hệ bạn (G007:159) |
| G032 (1) | Có | **BR01 tên gợi nhớ dùng chung cấp workspace** (G032:135), BR02 một nguồn (:136), BR06 quyền = xem hội thoại **hoặc** danh bạ (:140), BR08 ghi lên tất cả TK liên quan (:142), BR10 tất cả TK liên quan phải CONNECTED (:144), BR11 chưa kết bạn ghi khi kết bạn (:145), E03 toast (:121) |
| G008 | Có | UC-03 danh sách thành viên + nút Kết bạn (G008:108-118), **UC-06 xóa thành viên chỉ cần trưởng nhóm** (G008:45, :161-168), UC-07 rời nhóm "Rời nhóm và xóa trò chuyện" (G008:180-193), BR05b sửa tên trưởng **hoặc phó** (G008:291), BR09–BR11 (G008:295-297) |
| G026 (1) | Có | Không có phó nhóm (G026:19), chỉ trưởng nhóm chỉnh cài đặt (G026:129) |
| G033 (1) | Có | **BR04 chỉ Admin / Quản lý nhóm thấy dòng Link nhóm** (G033:186), BR03 dùng link có sẵn (:185), **BR11 + E02 DISCONNECTED không mở màn** (:193, :167), chia sẻ = hộp chọn hội thoại G003 UC-08 (BR06 :188) |
| G011 | Có | Ảnh/Video toàn bộ lịch sử (BR04 G011:132), panel không chứa nút thao tác (BR03 :131), "Xem nhóm chung" không thuộc panel phải (G011:224) |
| G024 (1) | Có | Xóa lịch sử riêng từng user (BR02 G024:141), phạm vi ẩn gồm tab Ảnh/Video (BR07 :146) |
| CRAV / CRNR | Có | Trình xem ảnh hiện tại: thumbnail, Tải xuống, Xoay, Phóng to/Thu nhỏ, **Chuyển tiếp** (CRAV:15, :19, :33-39); zoom cuộn / double click / click vùng tối (CRNR:13-21) |
| CRLS | Có | Kho Ảnh/Video theo quyền xem lịch sử của thành viên mới (CRLS:27, BR-12) |
| G030 (1) | Có | Chặn người dùng: nút Kết bạn / Nhắn tin vô hiệu (BR04 G030:145), nhóm chung vẫn hoạt động (BR05 :146) |
| G034 | Có | Quyền "Quản lý tài khoản / Phân công khách hàng" — cách cấp chưa rõ (INTAKE-G034 Q-04, còn mở) |
| Trang 403 "hiện tại" | **Không có đặc tả** | `grep 403 tailieu/` không có kết quả → Q-05 |
| Nhãn "Người lạ" tại header, "Sidebar Thành viên", logic tìm kiếm Sidebar Thành viên | **Không có đặc tả** | Hiện trạng sản phẩm, không spec → Q-19, Q-20 |

## 2. Trục truy vết

### 2.1 Business Rule (trục chính) — 52 mã

| BR | Nội dung rút gọn | Dòng |
|---|---|---|
| BR-01 | Cần quyền hội thoại nơi mở; xét 7.1.1 trước khi lấy chi tiết; ngắt kết nối vẫn mở; mở popup không tạo hội thoại / phân công / Hồ sơ KH / quyền | NRTT:453 |
| BR-02 | Popup giới hạn: chỉ tiêu đề, bìa, avatar, tên, câu không quyền; ảnh không mở trình xem | NRTT:454 |
| BR-03 | Kiểm quyền khi mở + khi thao tác, theo TK Zalo đang liên kết | NRTT:455 |
| BR-04 | Mất quyền hội thoại cá nhân với người được xem khi popup mở → đóng popup + lớp con, TOAST-01; mở lại → popup giới hạn | NRTT:456 |
| BR-05 | Đồng ý xóa: chỉ nhận click đầu, không gửi trùng, không toast trùng; Kết bạn / Chấp nhận theo cơ chế hiện tại | NRTT:457 |
| BR-06 | Mất quyền TK Zalo (TOAST-14) / hội thoại cá nhân nơi mở (TOAST-01 + 403) / nhóm đang mở (403, không toast) / nhóm khác (kiểm khi click); ưu tiên TOAST-14 | NRTT:458 |
| BR-07 | Mở Thông tin nhóm: kiểm quyền; mất quyền → TOAST-02 + 403; hội thoại đã lưu → dữ liệu lưu; dòng Nhóm chung cũ → TOAST-15 / 16 | NRTT:459 |
| BR-08 | Chuyển popup trong luồng, icon quay lại, giữ tab / từ khóa / cuộn; tab Nhóm của tôi mất; popup từ Sidebar không có quay lại | NRTT:460 |
| BR-09 | Lớp phía trên: mỗi thao tác đóng chỉ đóng lớp trên cùng; lớp dưới không nhận thao tác | NRTT:461 |
| BR-10 | Tên hiển thị = tên gợi nhớ cho **TK Zalo đang liên kết**, không kèm tên Zalo | NRTT:462 |
| BR-11 | Cắt 25 ký tự hiển thị + "...", tooltip; đếm cả khoảng trắng, emoji | NRTT:463 |
| BR-12 | Dữ liệu đúng TK nơi mở, giữ qua popup sau; 2 TK không gộp; không dùng Hồ sơ KH / Ghi chú; không lẫn người khi chuyển nhanh; ẩn kết quả về muộn / sau thu hồi | NRTT:464 |
| BR-14 | Ảnh/Video trang cá nhân tối đa 3, ô mũi tên; trình xem chỉ Phóng to / Thu nhỏ, ẩn Tải xuống / Xoay; zoom cuộn + double click; click vùng tối đóng | NRTT:465 |
| BR-15 | Popup của chính TK liên kết: bìa, avatar, tên, Thông tin cá nhân | NRTT:466 |
| BR-16 | Nhắn tin: kiểm lại 7.1.1; mở đúng TK; đang mở → chỉ đóng popup; chưa có → nháp, gửi tin đầu tạo + tự gán; ngắt kết nối → disable soạn | NRTT:467 |
| BR-17 | Mất quyền khi click Nhắn tin → TOAST-01 / 14 / 02 + 403 | NRTT:468 |
| BR-18 | Nhắn tin tại Thông tin nhóm: đóng / chuyển; từ Sidebar giữ sidebar phải; đã lưu → disable soạn; mất quyền → TOAST-02 + 403 | NRTT:469 |
| BR-19 | Icon đặt tên gợi nhớ theo 7.1.2; hội thoại được tạo + gán thì lần mở sau có icon | NRTT:470 |
| BR-20 | Đặt tên gợi nhớ: logic hiện tại; dùng chung cho user cùng **TK liên kết**; chưa kết bạn lưu Zalo Chat; ngắt kết nối trước → TOAST-11; giữa chừng → BR-55 | NRTT:471 |
| BR-21 | Kết bạn gửi **ngay tại thời điểm click**; popup TK → Đã gửi lời mời; Danh sách thành viên → ẩn icon | NRTT:472 |
| BR-22 | Kết bạn / Chấp nhận theo luồng hiện tại + 7.1.2 + kiểm quyền BR-03 | NRTT:473 |
| BR-23 | Chấp nhận: thành bạn; ẩn Chấp nhận; chip cập nhật BR-32 | NRTT:474 |
| BR-25 | Trạng thái bạn / lời mời đổi → cập nhật ngay popup đang mở + chip | NRTT:475 |
| BR-26 | Nhóm chung = chưa giải tán + cả hai đang là thành viên theo dữ liệu đã đồng bộ; theo TK mở popup; bạn và người lạ | NRTT:476 |
| BR-27 | Chỉ nhóm có hội thoại + user có quyền; sắp theo hoạt động gần nhất; n trước lọc; Nhóm chung (0) vẫn mở | NRTT:477 |
| BR-28 | Tab Tất cả / Nhóm của tôi khi TK là trưởng ≥1 nhóm; không thì một danh sách | NRTT:478 |
| BR-29 | Cập nhật tab khi danh sách đổi; giữ từ khóa | NRTT:479 |
| BR-30 | Tìm nhóm: trim, gộp khoảng trắng, không phân biệt hoa thường / dấu, ≥2 ký tự, lọc ngay, giữ khi đổi tab | NRTT:480 |
| BR-31 | Xóa thành công khi có từ khóa: giữ từ khóa | NRTT:481 |
| BR-32 | Chip khi n > 0; ẩn khi thành bạn | NRTT:482 |
| BR-33 | Sidebar Nhóm chung: chuyển hội thoại không giữ; thành bạn khi mở → ẩn chip, giữ sidebar | NRTT:483 |
| BR-34 | Thời điểm cập nhật danh sách / số nhóm chung; kiểm lại khi click; bỏ nhóm không còn thuộc; bỏ tick nhóm hết điều kiện | NRTT:484 |
| BR-35 | Icon ... khi đủ 3 điều kiện xóa (7.1.2#5) | NRTT:485 |
| BR-36 | Chọn nhóm trong chế độ chọn nhiều; click dòng = đổi tick; không mở Thông tin nhóm | NRTT:486 |
| BR-37 | Chọn tất cả theo tab + từ khóa, gồm dòng chưa cuộn tới | NRTT:487 |
| BR-38 | Giữ lựa chọn khi đổi từ khóa; bộ đếm = tổng tick | NRTT:488 |
| BR-39 | Thoát chọn nhiều: đổi tab, quay lại, đóng, thành công hết, mất quyền QLN | NRTT:489 |
| BR-40 | Xác nhận trước khi xóa; hủy giữ chọn nhiều | NRTT:490 |
| BR-41 | Kiểm từng nhóm khi Đồng ý (Admin/QLN, quyền hội thoại, trưởng nhóm); xử lý từng loại không đạt | NRTT:491 |
| BR-42 | Kết quả từng nhóm; x / y; TOAST-04 / 05 / 06 / 09 / 10; giữ / bỏ tick | NRTT:492 |
| BR-43 | Người được xem đã rời → tính thành công, không gửi | NRTT:493 |
| BR-44 | Xóa không xóa hội thoại, lịch sử, phân công, Hồ sơ KH; trưởng nhóm giữ nguyên | NRTT:494 |
| BR-45 | Ngắt kết nối trước khi gửi → không gửi, TOAST-10, giữ chọn | NRTT:495 |
| BR-46 | Số nhóm chung dùng chung cho dòng / chip / header Sidebar; = 0 → trạng thái rỗng, ẩn chip | NRTT:496 |
| BR-47 | Số thành viên trước lọc; 5 avatar; Ảnh/Video = Sidebar nhóm, trừ trước mốc xóa lịch sử | NRTT:497 |
| BR-48 | Link nhóm: hiện khi đã có, **mọi user mở được popup**, không tạo mới | NRTT:498 |
| BR-49 | Thao tác Thông tin nhóm theo quyền hiện tại; TK không còn thành viên → ẩn đổi tên, Quản lý nhóm, Rời nhóm, chia sẻ link, icon Rời / Kết bạn / Chấp nhận | NRTT:499 |
| BR-50 | Rời nhóm thành công: đóng popup, hội thoại chỉ đọc, bỏ khỏi nhóm chung, sidebar n − 1 | NRTT:500 |
| BR-51 | Rời nhóm lỗi: giữ popup, thông báo lỗi hiện tại | NRTT:501 |
| BR-52 | Danh sách thành viên: thứ tự hiện tại; tìm theo tên đầy đủ, chuẩn hóa như BR-30; tiêu đề không đổi | NRTT:502 |
| BR-54 | Đang xử lý: khóa Hủy / X / overlay / Esc; không gửi trùng; tải lại hiển thị dữ liệu mới nhất | NRTT:503 |
| BR-55 | Ngắt kết nối khi đang thao tác → đóng popup / trình xem / popover, popup cảnh báo "Đã hiểu"; đã ngắt trước → theo từng luồng | NRTT:504 |

**Lỗ đánh số (đã kiểm chứng trong file):** BR-13, BR-24, BR-53 · AC-81, AC-85, AC-86 · TOAST-03, TOAST-07, TOAST-08, TOAST-12, TOAST-13 — không có trong file; **không** có chỗ nào trong file dẫn tới các mã này (đã so mã được dẫn với mã được định nghĩa: không có mã treo). Không suy ra là "bỏ có chủ đích" → **Q-01**.

### 2.2 Acceptance Criteria → BR (QA suy, AC không ghi BR)

| AC | Kịch bản (rút gọn) | Dòng | BR / mục | Slice đề xuất |
|---|---|---|---|---|
| AC-01 | Mở từ header + khung chat cá nhân | NRTT:534 | BR-01, BR-08, BR-12; 7.1.1#2; EP-1, EP-2 | P1 |
| AC-02 | 4 vị trí trong nhóm, không tạo hội thoại / gán | NRTT:535 | BR-01, BR-08; 7.1.1#3; EP-2…EP-5 | P1 |
| AC-03 | Popup giới hạn (gán cho E) | NRTT:536 | BR-02; 7.1.1#4 | P1 |
| AC-04 | Chưa gán × quyền chưa gắn nhân sự | NRTT:537 | BR-02; 7.1.1#3, #4 | P1 |
| AC-05 | Gán A+E / Admin / PCKH / QLTK → Nhắn tin | NRTT:538 | BR-16; 7.1.1#1, #2 | P2 |
| AC-06 | Thu hồi khi xem ảnh / Nhóm chung / Thông tin nhóm | NRTT:539 | BR-04, BR-09, BR-12 | P6 |
| AC-07 | Mất quyền hội thoại cá nhân nơi mở | NRTT:540 | BR-06 | P6 |
| AC-08 | Mất quyền nhóm đang mở, không thao tác | NRTT:541 | BR-06 | P6 |
| AC-09 | Mất quyền khi click Nhắn tin | NRTT:542 | BR-17, BR-04, BR-03 | P6 |
| AC-10 | TK rời / bị xóa / nhóm giải tán — hội thoại đã lưu | NRTT:543 | BR-07, BR-18, BR-49, BR-34 | P5 |
| AC-11 | Quay lại, tab Nhóm của tôi mất | NRTT:544 | BR-08, BR-29 | P3 |
| AC-12 | Đóng X / overlay / Esc | NRTT:545 | **không BR trực tiếp** — §6 note NRTT:239, UF-01.8 NRTT:102 | P3 |
| AC-13 | Đóng Thông tin nhóm mở từ Sidebar | NRTT:546 | BR-08; UF-05.6 | P3 |
| AC-14 | Đóng popup Đặt tên gợi nhớ | NRTT:547 | BR-09, BR-20; UF-02.4 | P2 |
| AC-15 | Lớp phía trên (Xác nhận xóa / trình xem / popover) | NRTT:548 | BR-09 | [1][3] P4 · [2] P1 |
| AC-16 | Nhắn tin: [1] TK, [2] nhóm đang mở, [3] cá nhân đang mở | NRTT:549 | BR-16, BR-18 | [1][3] P2 · [2] P5 |
| AC-17 | Hội thoại nháp theo 5 vai | NRTT:550 | BR-16, BR-02; 7.1.1 | P2 |
| AC-18 | Tên gợi nhớ / tên Zalo | NRTT:551 | BR-10 | P1 |
| AC-19 | Mốc 25 ký tự | NRTT:552 | BR-11 | P1 |
| AC-20 | Cập nhật tên gợi nhớ ngay | NRTT:553 | BR-20, BR-19 | P2 |
| AC-21 | Kết bạn tại popup TK | NRTT:554 | BR-21, BR-22; 7.1.2#2 | P2 |
| AC-22 | Mở lại khi lời mời chờ | NRTT:555 | BR-21; 7.1.2#3 | P2 |
| AC-23 | Click Kết bạn 3 lần | NRTT:556 | BR-05, BR-21 | P2 |
| AC-24 | Mất quyền trước khi click Kết bạn | NRTT:557 | BR-04, BR-22, BR-03 | P6 |
| AC-25 | Lời mời đến | NRTT:558 | BR-22; 7.1.2#4 | P2 |
| AC-26 | Chấp nhận, ẩn chip | NRTT:559 | BR-23, BR-32 | P2 |
| AC-27 | Trạng thái kết bạn đổi khi popup mở | NRTT:560 | BR-25 | P2 |
| AC-28 | Thông tin cá nhân theo trạng thái dữ liệu | NRTT:561 | **không BR trực tiếp** — 7.3 NRTT:440-447, 7.2#3 NRTT:429 | P1 |
| AC-29 | Ảnh/Video theo số lượng / trạng thái | NRTT:562 | BR-14; 7.3 | P1 |
| AC-30 | Trình xem ảnh trang cá nhân | NRTT:563 | BR-14 | P1 |
| AC-31 | Ảnh bìa mặc định | NRTT:564 | BR-01 (chung) — 7.2#1 NRTT:427, §6.1#2 | P1 |
| AC-32 | Popup của chính TK liên kết | NRTT:565 | BR-15 | P1 |
| AC-33 | Đếm chỉ nhóm có hội thoại được xem; thứ tự | NRTT:566 | BR-26, BR-27 | P3 |
| AC-34 | Nhóm chung theo TK mở popup (2 TK) | NRTT:567 | BR-26, BR-12 | P3 |
| AC-35 | Tab theo vai trưởng nhóm | NRTT:568 | BR-28 | P3 |
| AC-36 | Nhóm chung (0); xóa nhóm cuối | NRTT:569 | BR-27, BR-46, BR-39 | [1][2] P3 · [3] P4 |
| AC-37 | Lọc tên nhóm ≥2 ký tự | NRTT:570 | BR-30 | P3 |
| AC-38 | Đổi tab giữ từ khóa | NRTT:571 | BR-30 | P3 |
| AC-39 | Chip với người lạ | NRTT:572 | BR-32 | P3 |
| AC-40 | Mở Sidebar từ chip | NRTT:573 | **không BR trực tiếp** — §6.4 NRTT:294-306, UF-05.2 | P3 |
| AC-41 | Xem nhóm tại Sidebar | NRTT:574 | BR-07, BR-08 | P3 |
| AC-42 | Nhắn tin từ Thông tin nhóm mở từ Sidebar | NRTT:575 | BR-18 | P5 |
| AC-43 | Chuyển hội thoại khi Sidebar mở | NRTT:576 | BR-33 | P3 |
| AC-44 | Thành bạn khi Sidebar mở | NRTT:577 | BR-33, BR-32 | P3 |
| AC-45 | Icon ... theo quyền + trưởng nhóm | NRTT:578 | BR-35; 7.1.2#5 | P4 |
| AC-46 | Xóa một nhóm thành công | NRTT:579 | BR-40…BR-42, BR-44, BR-46, BR-10 | P4 |
| AC-47 | Hủy xác nhận (4 cách) | NRTT:580 | BR-40 | P4 |
| AC-48 | Đồng ý 3 lần | NRTT:581 | BR-05, BR-54 | P4 |
| AC-49 | B tự rời / mất quyền QLN | NRTT:582 | BR-43, BR-41 | P4 |
| AC-50 | Xóa một nhóm lỗi | NRTT:583 | BR-42 | P4 |
| AC-51 | Vào chọn nhiều | NRTT:584 | BR-36, BR-35 | P4 |
| AC-52 | Chọn dòng / Chọn tất cả | NRTT:585 | BR-36, BR-37 | P4 |
| AC-53 | Chọn tất cả trong kết quả lọc | NRTT:586 | BR-37, BR-38, BR-40 | P4 |
| AC-54 | Trạng thái Chọn tất cả khi đổi từ khóa | NRTT:587 | BR-37, BR-38 | P4 |
| AC-55 | Đổi từ khóa khi đang chọn | NRTT:588 | BR-38 | P4 |
| AC-56 | Thoát chọn nhiều | NRTT:589 | BR-39 | P4 |
| AC-57 | Xóa nhiều thành công | NRTT:590 | BR-42, BR-31, BR-29, BR-46 | P4 |
| AC-58 | Thành công một phần | NRTT:591 | BR-42 | P4 |
| AC-59 | Không nhóm nào thành công | NRTT:592 | BR-42 | P4 |
| AC-60 | Mất QLN trước khi xác nhận nhiều | NRTT:593 | BR-41, BR-39 | P4 |
| AC-61 | Hủy tại chọn nhiều | NRTT:594 | BR-40 | P4 |
| AC-62 | Xóa nhiều tại Sidebar | NRTT:595 | BR-42, BR-46 | P4 |
| AC-63 | Link + icon đổi tên theo quyền | NRTT:596 | BR-48; 7.1.2#6 | P5 |
| AC-64 | Chưa có link | NRTT:597 | BR-48 | P5 |
| AC-65 | Đổi tên khi không phải trưởng nhóm | NRTT:598 | BR-49; 7.1.2#6 | P5 |
| AC-66 | Mục Thành viên 3 / 7 | NRTT:599 | BR-47 | P5 |
| AC-67 | Ảnh/Video nhóm, mốc xóa lịch sử | NRTT:600 | BR-47 | P5 |
| AC-68 | Quản lý nhóm → Cài đặt nhóm | NRTT:601 | BR-49 | P5 |
| AC-69 | Rời nhóm từ popup Nhóm chung | NRTT:602 | BR-50, BR-34 | P5 |
| AC-70 | Rời nhóm từ Sidebar | NRTT:603 | BR-50 | P5 |
| AC-71 | Rời nhóm từ Danh sách thành viên (OK / lỗi) | NRTT:604 | BR-50, BR-51 | P5 |
| AC-72 | Hủy rời nhóm | NRTT:605 | **không BR trực tiếp** — UF-08.11 NRTT:213 | P5 |
| AC-73 | Popup Danh sách thành viên | NRTT:606 | BR-52, BR-47 | P5 |
| AC-74 | Lọc thành viên | NRTT:607 | BR-52, BR-30 | P5 |
| AC-75 | Icon kết bạn theo 6 trạng thái | NRTT:608 | BR-22; 7.1.2#2-#4 | P2 |
| AC-76 | Cập nhật icon sau Kết bạn / Chấp nhận | NRTT:609 | BR-21, BR-23 | P2 |
| AC-77 | Click avatar Sidebar Thành viên | NRTT:610 | **không BR trực tiếp** — EP-3, UF-01.3, UF-09.10 | P1 |
| AC-78 | TK ngắt kết nối: popup / đặt tên / Danh sách thành viên | NRTT:611 | BR-01, BR-20; 7.1.2 | [1] P1 · [2][3] P2 |
| AC-79 | Xóa khi ngắt kết nối | NRTT:612 | BR-45 | P4 |
| AC-80 | Link khi ngắt kết nối | NRTT:613 | BR-48, BR-55; §6.8#8 | P5 |
| AC-82 | Mất quyền xem nhóm → số nhóm chung | NRTT:614 | BR-34, BR-06, BR-46 | P3 |
| AC-83 | Xóa nhiều: nhóm mất quyền / mất vai trưởng | NRTT:615 | BR-41, BR-42 | P4 |
| AC-84 | Khóa thao tác khi Đang xử lý | NRTT:616 | BR-54, BR-05 | P4 |
| AC-87 | Mất quyền TK Zalo khi xem ảnh | NRTT:617 | BR-06, BR-12 | P6 |
| AC-88 | Tên gợi nhớ khi chưa kết bạn, đồng bộ sau kết bạn | NRTT:618 | BR-20 | P2 |
| AC-89 | Mất quyền nhóm mở từ Nhóm chung | NRTT:619 | BR-07, BR-18, BR-06 | P6 |
| AC-90 | Chưa xác định số nhóm chung | NRTT:620 | **không BR trực tiếp** — 7.2#8 NRTT:434 | P3 |
| AC-91 | Dòng Nhóm chung chưa cập nhật (rời / bị xóa / giải tán) | NRTT:621 | BR-07 | P3 |
| AC-92 | Ngắt kết nối khi popup mở | NRTT:622 | BR-55 | P6 |
| AC-93 | Nhắn tin khi ngắt kết nối | NRTT:623 | BR-16, BR-55 | P2 |

**Độ phủ BR ← AC (suy):** 52/52 BR có ≥1 AC. **AC không trỏ được BR trực tiếp (7):** AC-12, AC-28, AC-31 (chỉ BR-01 chung), AC-40, AC-72, AC-77, AC-90 → case ghi Trace theo mục (`§6 note`, `7.3`, `7.2#1`, `§6.4`, `UF-08.11`, `EP-3`, `7.2#8`).
**TOAST ← AC:** 11/11 có AC (TOAST-01: AC-06, 07, 09, 24 · 02: AC-89 · 04: AC-46, 48, 49, 57, 62 · 05: AC-58, 83 · 06: AC-50, 59 · 09: AC-49, 60 · 10: AC-79, 80 · 11: AC-78 · 14: AC-87 · 15 / 16: AC-91).

### 2.3 Phần BR / UF / UI không có AC riêng (case ghi Trace theo BR hoặc mục)

> **Quy ước MF-1 (Hồng chốt 2026-11-20 sau review đợt 1):** vế quy tắc **có trong BR** (hoặc mục UF / UI / bảng 7.x của NR) nhưng **không có AC** → viết case **nhóm A**, Expected khẳng định **đúng chữ NRTT** của vế đó (Trace ghi BR / mục + dòng NRTT). **Không** xếp vào nhóm B. Nhóm B chỉ dành cho: **(i)** phần còn phụ thuộc Q (Expected `Chờ Q-nn`) hoặc chỉ đo được (thời gian, bố cục, hành vi NR không quy định — ĐO & GHI); **(ii)** kịch bản QA tự bổ sung mà NR không quy định (error guessing, exploratory, hồi quy).

- BR-01 vế "không tạo Hồ sơ khách hàng, không cấp quyền truy cập mới" (NRTT:453) — AC-02 chỉ nói hội thoại + gán.
- BR-02 "ảnh bìa và ảnh đại diện popup giới hạn không mở trình xem" (NRTT:454).
- BR-06 "mất quyền TK + hội thoại cùng lúc → ưu tiên TOAST-14"; vế "phát hiện mất quyền TK khi click Nhắn tin → thêm 403" (NRTT:458).
- BR-08 "dòng đã cuộn tới không còn → hiển thị từ đầu danh sách" (NRTT:460).
- BR-11 đếm emoji / ký tự đặc biệt; áp tên nhóm tại Sidebar Nhóm chung, popup Xác nhận xóa (NRTT:463).
- BR-12 chuyển nhanh giữa người được xem, ẩn kết quả về sau khi đóng popup; không dùng Hồ sơ KH / Ghi chú để điền mục Zalo (NRTT:464).
- BR-14 video trong trình xem trang cá nhân (NRTT:465).
- BR-19 hội thoại nháp → gửi tin đầu → lần mở sau có icon đặt tên gợi nhớ (NRTT:470).
- BR-41 vế "TK không còn trong nhóm / nhóm giải tán" trong chọn nhiều (NRTT:491) — AC-83 chỉ phủ mất quyền xem + mất vai trưởng nhóm.
- BR-44 vế phân công nhân sự, Hồ sơ KH, trưởng nhóm giữ nguyên (NRTT:494).
- BR-51 Rời nhóm lỗi khi mở từ popup Thông tin nhóm (NRTT:501) — AC-71[2] chỉ Danh sách thành viên.
- BR-54 "rời màn / tải lại trang sau khi gửi" và "mất quyền trong lúc chờ" (NRTT:503).
- UF-08.3 đổi tên nhóm rồi popup hiện tên mới (NRTT:204); UF-08.6 / 6.8#8 sao chép link khi đang kết nối; UF-08.7 chia sẻ link khi đang kết nối (NRTT:207-208); UF-08.9 trưởng nhóm chọn trưởng mới trước khi rời (NRTT:210); UF-09.6 rời nhóm khi là trưởng từ Danh sách thành viên (NRTT:226).
- 6.7#2 danh sách "Nhóm đã chọn" cuộn khi vượt chiều cao (NRTT:338); 6.3#4, 6.9#3 cắt tên dòng nhóm / thành viên.
- 7.2#5 / #6 "chưa xác định trạng thái bạn bè → ẩn button / icon / chip" (NRTT:431-432).

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (1 dòng, bám spec) |
|---|---|---|
| `security-test` | **Có — HARD GATE** | Ma trận 4 dòng 7.1.1 quyết định lộ / không lộ hồ sơ Zalo (SĐT, ngày sinh, ảnh nhật ký) của người được xem (NRTT:388-395, BR-02); thu hồi quyền khi popup đang mở + 403 (BR-04, BR-06, BR-17, NRTT:456-468); popup giới hạn "chỉ lấy bìa, avatar, tên" (NRTT:423) phải kiểm cả dữ liệu trả về, không chỉ UI; NR **mở rộng** quyền xem link nhóm so với G033 BR04 (Q-04) |
| `multi-tenant-isolation` | **Có — HARD GATE** (suy luận, xem ghi chú) | Cô lập theo **TK Zalo đang liên kết** là điều kiện đúng-sai: "2 TK khác nhau … hiển thị riêng, không gộp" (BR-12 NRTT:464), nhóm chung tính theo TK mở popup (BR-26, AC-34 NRTT:567), quyền xét trên TK của hội thoại nơi mở (NRTT:386, :399). Ghi chú: TK Zalo là đơn vị dữ liệu / phân quyền của Zalo Chat (G002); NR **không** nói gì về workspace khác → cô lập liên workspace chỉ là case B exploratory |
| `data-integrity` | **Có — HARD GATE** (đề xuất, xem ghi chú) | Xóa người khỏi **nhóm Zalo thật**, không đảo ngược trong hệ thống (muốn khôi phục phải mời lại), kết quả **từng phần** trên nhiều nhóm (BR-41…BR-45, NRTT:491-495), chống gửi trùng (BR-05, BR-54), không xóa hội thoại / lịch sử / phân công (BR-44); rời nhóm thật / giải tán nhóm (BR-50). Ghi chú: định nghĩa chữ ở RISK_LANES là tiền / tồn / số dư / migration; theo quy ước đính chính 2026-11-14 (`INTAKE-CR-THONG-BAO-CHAT.md` §3) flag bật thuộc danh sách hard gate thì là hard gate — Hồng có thể hạ xuống flag thường (lane không đổi) |
| `cross-service-e2e` | **Có — HARD GATE** | Hồ sơ / ảnh trang cá nhân / trạng thái bạn bè / thành viên nhóm / link lấy từ **Zalo (bên thứ ba)** (7.2 NRTT:425-436); kết bạn, chấp nhận, xóa thành viên, rời nhóm, chia sẻ link ghi ngược lên Zalo; thay đổi phân quyền (G002 / G034) phải lan tới popup đang mở (AC-06, AC-07, AC-08, AC-87) — chỉ chứng minh được bằng chuỗi E2E thật |
| `regression-scope` | **Có** | Đụng luồng đã ship: header + khung chat (click avatar mới cạnh hover tên của NR đổi tên nhanh), Sidebar Thành viên (G008 UC-03), kết bạn (G012), tên gợi nhớ (G032), rời nhóm (G008 UC-07), Cài đặt nhóm (G026), link nhóm (G033), trình xem ảnh (CRAV / CRNR), kho Ảnh/Video (G011 / G024 / CRLS), popup Thông tin tin nhắn (NR-DA-XEM-TIN-GUI, phải **không** đổi — NRTT:69) |
| `flaky-risk` | **Có** | Lan truyền thay đổi quyền / trạng thái bạn bè realtime vs "popup chưa nhận thay đổi" (AC-06 vs AC-09, AC-24, AC-83, AC-89); thời điểm đồng bộ thành viên nhóm từ Zalo (BR-26, AC-90, AC-91); Đang xử lý chờ Zalo (BR-54); kết quả về muộn (BR-12); danh sách lazy-load "dòng chưa cuộn tới" (BR-37) |
| `no-ac-source` | Không | §1 |

Số flag (ngoài `no-ac-source`): **6**; hard gate: **4** (`security-test`, `multi-tenant-isolation`, `data-integrity`, `cross-service-e2e`) → **lane high-risk** (≥ 4 flag và có hard gate). Hai hard gate có ghi chú suy luận / đề xuất (`multi-tenant-isolation`, `data-integrity`) — bỏ cả hai thì vẫn high-risk.

**Gate high-risk:** Hồng chốt 2026-11-20 (/qa-orchestrator) → `high-risk-confirmed`, tiếp Phase 2–3 ngay (shift-left); case phụ thuộc câu trọng yếu ghi `Chờ Q-nn`, không tính phủ. **Chia 6 phần + viết case theo 3 đợt đã chốt (§0, §9).** **Hard gate: Hồng đã được hỏi (2026-11-20) và chọn giữ cả 4**, kể cả `data-integrity`, `multi-tenant-isolation` (hai gate có ghi chú suy luận / đề xuất ở bảng trên).

**Test depth:** Happy / Edge / Error phủ đủ 52 BR + 90 AC + 11 TOAST + bảng 7.1.1 / 7.1.2 / 7.3 + **exploratory + a11y + automation regression (ứng viên) + confirm scope**.

### 3.1 Loại test đề xuất

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | AC-01…AC-93 (90 AC) |
| `system` | Nhiều bảng quyết định / trạng thái trên cùng popup | Decision table 7.1.1 (4 dòng × 5 vai × 3 trạng thái hội thoại) và 7.1.2 (6 thao tác); bảng 7.3 (4 trạng thái × 4 trường + Ảnh/Video); state-transition nút kết bạn (Kết bạn ↔ Đã gửi lời mời ↔ Chấp nhận ↔ ẩn); state chế độ chọn nhiều (vào / tick / lọc / Chọn tất cả / thoát); BVA 25 ký tự (24/25/26), số ảnh (0/1/3/4/5), số thành viên (3/5/6/7), n nhóm chung (0/1/2/nhiều), từ khóa 1/2 ký tự sau chuẩn hóa |
| `e2e` | Hard gate cross-service | TK Zalo thật: kết bạn / chấp nhận / thu hồi lời mời trên app Zalo; xóa thành viên rồi kiểm trên app Zalo; rời nhóm; đổi phân quyền ở phiên Admin khác khi popup đang mở |
| `security-test` (black-box) | Hard gate | Ma trận vai × 7.1.1; popup giới hạn không lộ dữ liệu ở DOM / network (DevTools); thu hồi giữa chừng (phân công lại G034 / CR-005, bỏ quyền chưa gắn nhân sự, gỡ chia sẻ TK G002, bỏ quyền QLN); 2 TK cùng một người (AC-34); gọi thẳng dữ liệu người / nhóm ngoài quyền khi Dev cấp contract (Q-22) |
| `regression` | `regression-scope` + high-risk | §8 HQ-1…HQ-10 |
| `exploratory` | high-risk + `flaky-risk` | Chuỗi popup lồng sâu (Thông tin nhóm → TK → Nhóm chung → Thông tin nhóm → …); chuyển nhanh giữa người được xem; mạng chậm khi Đang xử lý; đổi quyền + đổi trưởng nhóm cùng lúc; người được xem bị chặn (G030); nhóm đông / Cộng đồng; liên workspace |
| `a11y` | UI mới, high-risk | Focus vào popup và trả focus khi đóng; Esc đóng đúng lớp trên cùng (BR-09); icon quay lại / X / ... / chip / checkbox có nhãn; tooltip tên đầy đủ có cách đọc bằng bàn phím; danh sách chọn nhiều dùng được bằng bàn phím; nút Đang xử lý báo trạng thái |
| `perf-smoke` | Danh sách dài + gọi Zalo | ĐO & GHI (NR không đặt ngưỡng): thời gian mở popup TK (tên + avatar hiện trước, NRTT:422), tải Nhóm chung nhiều nhóm, Danh sách thành viên nhóm ~100 người, Chọn tất cả gồm dòng chưa cuộn tới |

Unit / integration / contract của API hồ sơ, nhóm chung, xóa thành viên thuộc dev (be-test-writer) — QA không lặp lại; QA chỉ kiểm hệ quả quan sát được (UI, app Zalo, network khi được phép).

### 3.2 Skill downstream nên load

`qa-test-design` (decision table 7.1.1 / 7.1.2 / 7.3, state-transition kết bạn + chọn nhiều, BVA, pairwise vai × trạng thái) · `qa-test-types` · `qa-test-case-writing` (template 15 cột, Trace BR) · `qa-test-data` (vai, TK Zalo thật, nhóm thật, quy trình phục hồi dữ liệu sau xóa / rời nhóm / kết bạn) · `qa-e2e-playwright` (ứng viên: hiển thị theo quyền, tìm kiếm, chọn nhiều, axe cho popup) · `qa-api-test` (chỉ khi Dev cấp contract — Q-22) · `qa-defect` · `qa-exit-criteria`. **Không** cần `qa-testcase-mobile` (web desktop).

## 4. Điểm vênh (Đ-xx)

### 4.1 Giữa NR và spec hiện hành

| # | Điểm vênh | NR | Spec kia | Q |
|---|---|---|---|---|
| Đ-01 | **Phạm vi tên gợi nhớ.** NR: tên gợi nhớ "cho TK Zalo đang liên kết", "dùng chung cho các user sử dụng cùng TK", 2 TK "không gộp"; TOAST-11 chỉ xét TK đang liên kết | NRTT:462, :464, :471, :521 | G032 BR01 dùng chung **cấp workspace** (G032:135), BR02 một nguồn (:136), BR08 ghi lên **tất cả** TK liên quan (:142), BR10 **tất cả** TK liên quan phải CONNECTED, toast nêu TK rớt (:144, :121) | Q-02 |
| Đ-02 | **Ai thấy icon đặt tên gợi nhớ.** NR: phải có hội thoại cá nhân + quyền hội thoại đó | NRTT:410 | G032 BR06: quyền xem hội thoại **hoặc** danh bạ (G032:140) | Q-02 |
| Đ-03 | **Kết bạn có hộp xác nhận?** NR: "gửi lời mời ngay tại thời điểm click, theo logic kết bạn hiện tại"; AC-21 popup giữ nguyên; AC-23 click 3 lần | NRTT:472, :125, :554, :556 | G012 BR05 "**Bắt buộc** hiển thị confirm dialog trước khi gửi" (G012:157) | Q-03 |
| Đ-04 | **Ai xem / chia sẻ link nhóm.** NR: mọi user mở được popup Thông tin nhóm xem link "kể cả khi không có quyền Quản lý nhóm"; icon chia sẻ chỉ phụ thuộc TK còn là thành viên | NRTT:498, :361, :596 (AC-63[2]) | G033 BR04: chỉ Admin / Quản lý nhóm thấy dòng Link nhóm, không quyền → ẩn hoàn toàn (G033:186) | Q-04 |
| Đ-05 | **Link khi ngắt kết nối.** NR: sao chép vẫn làm được, chia sẻ → TOAST-10 | NRTT:207-208, :613 | G033 BR11 / E02: DISCONNECTED **không mở được màn** link (G033:193, :167) | Q-04 |
| Đ-06 | **Mở hội thoại nháp khi chưa có hội thoại.** NR: chỉ user dòng 1–3 của 7.1.1 có popup đầy đủ + Nhắn tin; còn lại popup giới hạn (AC-17[5]) | NRTT:392-393, :550 | G003 BR26 (A) / G013 BR06: liên hệ chưa có hội thoại → **mọi người thực hiện** mở nháp, auto-assign, "không phụ thuộc BR18" (G003:322) | Q-09 |
| Đ-07 | **Điều kiện quyền kết bạn theo lối vào.** NR: Kết bạn chỉ ở popup đầy đủ (7.1.1) | NRTT:401-413, :608 (AC-75[2][6]) | CR-001 đề xuất G007 BR18 / BR19: "4 lối bình đẳng, **không lối nào được đặt thêm điều kiện quyền riêng**" (CR001:119-120); G008 UC-03 nút Kết bạn ở danh sách thành viên cho mọi người chưa kết bạn (G008:118) | Q-10 |
| Đ-08 | **Quyền xóa thành viên.** NR: Admin/QLN + quyền hội thoại + TK là trưởng nhóm | NRTT:414, :491 | G008 UC-06: chỉ cần **trưởng nhóm** (G008:45, :161-168); G008:25-26 Admin / QLN "thêm/xóa thành viên" | Q-11 |
| Đ-09 | **Đổi tên nhóm.** NR: Admin/QLN + trưởng nhóm | NRTT:415 | G008 BR05b trưởng **hoặc phó** nhóm (G008:291); G026 không có phó (G026:19) — NR khớp G026 | Q-11 (ghi nhận) |
| Đ-10 | **Kết quả rời nhóm.** NR: hội thoại chỉ đọc, lịch sử đọc được | NRTT:500 | G008 UC-07: popup "Rời nhóm và **xóa trò chuyện**", cảnh báo "Bạn sẽ **không thể xem lại** tin nhắn…" (G008:183-184), "nhóm biến mất khỏi danh sách hội thoại" (G008:193) — mâu thuẫn G008 BR11 (G008:297), NR khớp BR11 | Q-15 |
| Đ-11 | **Thanh thao tác trình xem ảnh trang cá nhân.** NR: chỉ Phóng to / Thu nhỏ, ẩn Tải xuống, Xoay | NRTT:265, :465, :563 | Trình xem hiện tại còn **Chuyển tiếp**, dải thumbnail (CRAV:15, :19); NR không nói Chuyển tiếp / thumbnail; trình xem ảnh **nhóm** từ popup Thông tin nhóm không quy định thanh thao tác (NRTT:205-206) | Q-12 |
| Đ-12 | **Popup cảnh báo ngắt kết nối "với button Đã hiểu".** | NRTT:504 | G003 E02: "Mất kết nối tài khoản Zalo {Tên}. Vui lòng kết nối lại" (có thể đóng), không nêu "Đã hiểu" (G003:266) | Q-16 |
| Đ-13 | **Trang 403 hiện tại** | NRTT:38, :458, :459, :468 | Không spec nào trong `tailieu/` mô tả trang 403 | Q-05 |
| Đ-14 | **Nhãn "Người lạ" tại header** (chip đặt cạnh nhãn) | NRTT:80, :154 | Không spec nào mô tả nhãn này | Q-20 |
| Đ-15 | **Người được xem bị chặn / chặn ngược** | NR không nhắc | G030 BR04: nút Kết bạn / Nhắn tin vô hiệu từ TK đã chặn (G030:145) | Q-14 |
| Đ-16 | **Ảnh/Video nhóm.** NR: không hiện ảnh trước mốc xóa lịch sử | NRTT:497 | G011 BR04 "toàn bộ lịch sử" (G011:132) đã bị G024 BR07 thu hẹp (G024:146); thêm CRLS BR-12 (mốc tham gia khi toggle OFF) vì NR dùng "cùng dữ liệu Sidebar" — không mâu thuẫn, chỉ ghi để case B / hồi quy phủ mốc tham gia | — |

### 4.2 Nội bộ NR

| # | Điểm vênh | Dòng | Q |
|---|---|---|---|
| Đ-17 | Lỗ đánh số BR-13/24/53, AC-81/85/86, TOAST-03/07/08/12/13 | — | Q-01 |
| Đ-18 | Mất quyền nhóm **đang mở** → đóng + 403 ngay, **không** toast (BR-06, AC-08) nhưng BR-17 / TOAST-02 có ca "click Nhắn tin sau khi mất quyền hội thoại nhóm **nơi mở popup**" — chỉ xảy ra khi giao diện chưa nhận thay đổi | NRTT:458, :468, :515, :541 | Q-06 |
| Đ-19 | Cùng loại thay đổi (phân công lại) có hai kỳ vọng tùy thời điểm phát hiện: đóng ngay (AC-06, AC-07) vs "popup chưa nhận thay đổi" rồi phát hiện khi click (AC-09, AC-24, AC-83, AC-89) — không nói cơ chế / độ trễ | NRTT:539-542, :557, :615, :619 | Q-06 |
| Đ-20 | AC-17[1] Admin: "áp dụng logic tự gán hiện tại" vs [2]–[4]: "tự gán cho A" | NRTT:550 | Q-09 |
| Đ-21 | UF-04.5 / AC-89[1] "đóng popup Nhóm chung, TOAST-02 **và trang 403**" trong khi A **vẫn còn quyền** hội thoại cá nhân với B đang mở; UF-05.3 / AC-89[2] (Sidebar) không nói sidebar / hội thoại B ra sao | NRTT:140, :156, :619 | Q-05 |
| Đ-22 | BR-42 "nhóm đã không còn trong danh sách trước thời điểm click không được tính" nhưng BR-34 không tự cập nhật danh sách khi popup đang mở — chưa rõ khi nào xảy ra | NRTT:492, :484 | Q-17 |
| Đ-23 | BR-42 / BR-45: ngắt kết nối **và** có nhóm hết điều kiện (BR-41) cùng lúc → TOAST-10 hay TOAST-05/06; nhóm hết điều kiện có bị bỏ khỏi danh sách không | NRTT:491-495 | Q-17 |

## 5. Ảnh hưởng chéo (rà wiki + tailieu — đã kiểm chứng bằng grep)

| Nơi | Bị chạm thế nào | Hành động đề xuất |
|---|---|---|
| `wiki/qa/features/NR-NGUOI-GUI-TEN-FILE/02-alignment-summary.md:56` + `cau-hoi-gui-BA.md:22` — **Q-03** (tên gợi nhớ theo TK hay cấp workspace, còn **Mở**) | NR mới viết rõ mô hình **theo TK Zalo đang liên kết** (NRTT:462, :464, :471) → nghiêng về cách hiểu (b) của Q-03, nhưng G032 chưa đổi | Không tự đóng Q-03; gộp chung một câu với Q-02 ở đây khi gửi BA |
| `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md` **Q-31** (:412, :566; case `[DXTG_243]`) — click avatar / tên trong lưới popup Thông tin tin nhắn | NR mới: "Popup Thông tin tin nhắn" giữ hành vi hiện tại, **không** mở popup Thông tin tài khoản (NRTT:61, :69) | Trả lời **một phần** Q-31 (không mở popup TK); hành vi khác vẫn ĐO & GHI |
| `NR-DA-XEM-TIN-GUI.md` **Q-36** (:417, :571; `[DXTG_171]`, `[DXTG_172]`, `[DXTG_176]`) — user không quyền mở URL hội thoại thấy gì | NR mới khẳng định hệ thống có "màn 403 hiện tại" (NRTT:38) nhưng không mô tả → gợi ý, chưa đủ | Gộp với Q-05 khi hỏi BA |
| `NR-DA-XEM-TIN-GUI.md` **Q-44 / Q-45** (:425-426) — nhóm khóa xem thành viên, nhóm > 100 / Cộng đồng | NR mới hiện Thành viên / Danh sách thành viên / Nhóm chung mà không nói hai loại nhóm này | Q-13 |
| `wiki/qa/test-cases/G033.md:114-122` (khối BR04 — dòng Link nhóm theo quyền; `:116`, `:117` NOP không thấy; `:120` API lấy link bằng token NOP **bị từ chối**) | NR BR-48 cho mọi user mở được popup Thông tin nhóm **xem link** (AC-63[2]) → nếu cùng nguồn dữ liệu thì kỳ vọng "API từ chối NOP" ở `:120` mâu thuẫn; dòng Link nhóm ở panel vẫn theo G033 | Q-04 — chưa sửa case G033 cho tới khi BA trả lời |
| `wiki/qa/intake/INTAKE-G034.md:229` / `test-plans/TP-G034.md:74, :167` — **Q-04 G034** cách cấp "Phân công khách hàng" (còn mở) | NR mới dùng quyền này ở 7.1.1#1 | Q-07 (chặn thực thi tổ hợp PCKH) |
| `wiki/qa/test-cases/CR-001.md` + CR001:119-120 (BR18 / BR19 đề xuất) | Hai lối kết bạn mới (popup TK, Danh sách thành viên) có thêm điều kiện 7.1.1 | Q-10 |
| `wiki/qa/test-cases/CR-LICH-SU-NHOM.md` `[CRLS_97]`, `[CRLS_101]` (kho Ảnh/Video theo quyền lịch sử), TP-CRLS R10 (rời nhóm còn xem lịch sử, `TP-CR-LICH-SU-NHOM.md:289`) | Khớp NR (BR-47 "cùng dữ liệu Sidebar", BR-50 chỉ đọc) — không lật | Case B ở P5: Ảnh/Video popup Thông tin nhóm theo mốc tham gia (CRLS) |
| `wiki/qa/test-cases/CRNR-TRINH-XEM-ANH.md` (TXAN), `features/CR-ANH-VIEWER/` | Trình xem ảnh trang cá nhân là biến thể (không Tải xuống / Xoay); case xoay (CRNR BR-06, BR-15) không áp | Chỉ hồi quy trình xem ảnh hội thoại (HQ-7) |
| `wiki/qa/test-cases/NR-DA-XEM-TIN-GUI.md` `[DXTG_181]` (nhóm read-only sau khi X rời) | Khớp BR-50 | Không đổi |
| `tailieu/[NR] [ZALO CHAT] Bổ sung thao tác đổi tên nhanh …` (Approved 15/10, chưa có artifact QA) | Header hội thoại: hover tên → icon sửa (NR đổi tên nhanh) cạnh click avatar → popup (NR này); tên ở header **không** mở popup (NRTT:65) | HQ-1 |
| CR-THONG-BAO-CHAT, CR-CUM-ANH, G034, CR-005 | Không bị lật. G034 / CR-005 là đường **dựng** "phân công lại" để thu hồi quyền (TOAST-01) | Dùng làm bước Precondition |

**Logic cũ bị lật / mở rộng (kiểm chứng trong file):** (1) G033 BR04 phạm vi người xem link (Đ-04); (2) G033 BR11 link khi ngắt kết nối (Đ-05); (3) G012 BR05 hộp xác nhận kết bạn — **nếu** NR thắng (Đ-03); (4) G032 BR01 / BR08 / BR10 mô hình tên gợi nhớ — **nếu** NR thắng (Đ-01); (5) G003 BR26 (A) không áp cho lối popup (Đ-06). Câu "nếu NR thắng" là suy luận — cần BA chốt.

## 6. Môi trường và dữ liệu test cần có

**Workspace / TK Zalo liên kết (đều thật, CONNECTED):**
- **W1** — workspace chính. **Z1** "Zalo CSKH 1", **Z2** "Zalo CSKH 2" (AC-34 cần ≥ 2). **Z3** dự phòng chỉ để thử **ngắt kết nối** (AC-78, 79, 80, 92, 93, BR-55) — lưu ý G002:141: kết nối lại bằng QR = **TK mới**, mất phân quyền cũ → không dùng Z1 / Z2 để ngắt kết nối thật; ưu tiên Dev giả lập trạng thái (Q-23).
- **W2** (tùy chọn) — chỉ cho exploratory liên workspace.

**User Gopany (W1) — tổ hợp quyền:**

| Mã | Quyền | Dùng cho |
|---|---|---|
| U-AD | Admin | 7.1.1#1, AC-05[2], AC-17[1], AC-45[2], AC-65, AC-68[2] |
| U-QLTK | Quản lý tài khoản Zalo | AC-05[4], AC-17[2] |
| U-PCKH | Phân công khách hàng (cách cấp chưa rõ — Q-07) | AC-05[3], AC-17[3] |
| U-HT | Hiển thị cuộc hội thoại chưa gắn nhân sự, được chia sẻ Z1 | AC-02, AC-04[2], AC-17[4], AC-09[1] |
| U-QLN | Quản lý nhóm, được chia sẻ Z1 (+ Z2) | P4, AC-45[1], AC-63[1] |
| U-A | Không quyền đặc biệt, được chia sẻ Z1 (người dùng mặc định của AC — NRTT:530) | phần lớn AC |
| U-E | Nhân sự khác, được chia sẻ Z1 — người nhận phân công | "gán cho E" (AC-03, 05, 06, 07, 24) |
| U-0 | Không được chia sẻ Z1 | đối chứng security / API (Q-22) |
| U-AD2 | Phiên Admin thứ hai | đổi phân công / quyền / chia sẻ khi popup đang mở |

**TK Zalo "người được xem" (thật, mỗi TK một trạng thái cố định):** B (người lạ, hồ sơ đủ: bìa, giới thiệu, giới tính, ngày sinh đủ, SĐT cho xem, ≥ 5 ảnh/video nhật ký khác thời điểm) · B-NAM (ẩn năm sinh) · B-CHE (ẩn SĐT + ngày sinh với người lạ → dạng bị che, nếu Zalo trả — Q-08) · B-TRONG (chưa nhập giới thiệu / giới tính, chưa đăng ảnh) · B-KHOA (không cho Z1 xem nhật ký) · B-3 (đúng 3 ảnh) · H (người lạ, chưa có lời mời — tiêu hao, cần thu hồi / hủy kết bạn để dùng lại) · K (gửi lời mời đến Z1) · M (Z1 đã gửi lời mời) · F (bạn của Z1) · D, P (thành viên nhóm, chưa có hội thoại cá nhân) · tên 24 / 25 / 26 ký tự, tên có emoji · tên gợi nhớ B1/B2 · một TK đã chặn Z1 (Q-14). Ước lượng **12–15 TK**.

**Nhóm Zalo thật (Z1 với B):** N1…N6 cho AC-33 (N1–N5 có hội thoại; **N6 đã đồng bộ thành viên nhưng chưa có hội thoại** — cách dựng hỏi Dev, Q-23); Z1 trưởng nhóm N1, N3 + thành viên N2, N4 (AC-45, 51); nhóm tên "Lớp sáng", "Nhóm VIP", "Lớp tối", "Sao Mai" (AC-37, 53, 54); **≥ 15 nhóm chung** để có dòng chưa cuộn tới (AC-52[2], BR-37 — số chính xác đo khi có UI); nhóm có / không link; nhóm 3 / 7 thành viên (AC-66, 73); nhóm 0 / 1–3 / ≥ 4 ảnh (AC-67); nhóm Z1 đã rời / bị xóa / giải tán còn hội thoại đã lưu (AC-10, 91); nhóm để rời (tiêu hao, AC-69…71) và nhóm Z1 là thành viên cuối (giải tán); Z2 với B: N2', N3' (AC-34). Ước lượng **25–35 nhóm**. Mỗi lần xóa B thật cần **mời B lại** (G008 UC-05 / link; B phải cho phép được thêm, nhóm tắt Duyệt thành viên) → P4 tiêu hao nhiều; Zalo có thể giới hạn tần suất tạo nhóm / gửi lời mời / thêm người (rủi ro RK-05).

**Hội thoại cá nhân Z1:** gán cho U-A; gán cho U-A + U-E; chỉ U-E; chưa gán; chưa có (D, P); với B đang soạn dở + cuộn giữa (AC-01, AC-16).

**Giả lập cần Dev (gom — Q-06, Q-08, Q-21, Q-22, Q-23):** (1) DISCONNECTED có kiểm soát và khôi phục, không phá TK; (2) Zalo trả lỗi cho **từng nhóm** chọn trước khi xóa (AC-50, 58, 59, 83), lỗi rời nhóm (AC-71[2]), lỗi kết bạn; (3) trễ phản hồi Zalo để quan sát Đang xử lý (AC-84) và kết quả về muộn (BR-12); (4) "popup / danh sách chưa nhận thay đổi" — tạm chặn kênh đẩy realtime (AC-09, 24, 83, 89); (5) "không lấy được" hồ sơ / ảnh bìa / ảnh nhật ký (AC-28[5], 29[5], 31, 78[1]); (6) "chưa có dữ liệu thành viên nhóm đã đồng bộ" (AC-90); (7) ép đồng bộ thành viên nhóm (AC-33, 49[1], 82, 91); (8) contract hoặc cách quan sát yêu cầu gửi đi (không gửi trùng AC-48, không gửi AC-60, 79) — tối thiểu cho phép xem tab Network.

## 7. Black-box được vs cần hỗ trợ

| Nhóm | Black-box với TK / nhóm thật | Cần Dev / PO |
|---|---|---|
| Hiển thị popup TK theo quyền, tên, cắt tên, popup của mình | AC-01…05, 17, 18, 19, 32, 77 | Cấp quyền PCKH (Q-07) |
| Dữ liệu hồ sơ theo riêng tư | AC-28[1][2][4], 29[1]–[3], 30 | AC-28[3][5], 29[4][5], 31, 78[1] — xác nhận dạng dữ liệu Zalo, giả lập lỗi (Q-08) |
| Kết bạn / Chấp nhận / tên gợi nhớ | AC-20, 21, 22, 25, 26, 27, 75, 76, 88 | AC-23 (Q-03); giới hạn tần suất lời mời của Zalo |
| Nhóm chung, tab, tìm kiếm, chip, Sidebar | AC-11, 12, 13, 35, 37…44 | AC-33 (N6), 90 (Q-23); thời điểm đồng bộ (Q-21) |
| Xóa khỏi nhóm | AC-45…47, 49, 51…57, 61, 62 | AC-48, 84 (trễ), 50, 58, 59, 83 (lỗi từng nhóm), 79 (ngắt kết nối) |
| Thông tin nhóm, thành viên, link, rời nhóm | AC-10, 42, 63…70, 72…74 | AC-71[2] (lỗi rời nhóm), 80 (ngắt kết nối) |
| Thu hồi quyền / ngắt kết nối giữa chừng | AC-06, 07, 08, 87, 92 (nếu đẩy realtime ổn) | AC-09, 24, 89 ("chưa nhận thay đổi"), 92, 93 (ngắt kết nối có kiểm soát) |

## 8. Regression cần canh (HQ)

- **HQ-1 Header hội thoại:** click **tên** không mở popup (NRTT:65); hover tên → icon sửa của NR đổi tên nhanh; nhãn Người lạ + nút Kết bạn hiện tại (G012) không bị chip đè.
- **HQ-2 Khung chat:** click avatar không làm mất vị trí cuộn / nội dung đang soạn (UF-01.2); mention, reaction, avatar trong tin trích dẫn **không** mở popup (NRTT:66-68).
- **HQ-3 Sidebar Thành viên** (G008 UC-03): danh sách, tìm kiếm, nút Kết bạn, xóa thành viên, badge trưởng nhóm giữ nguyên sau khi thêm click avatar (AC-77).
- **HQ-4 Popup Thông tin tin nhắn** (NR-DA-XEM-TIN-GUI) không đổi (NRTT:69).
- **HQ-5 Tên gợi nhớ** ở panel phải / danh bạ / danh sách hội thoại (G032) sau khi đổi từ popup.
- **HQ-6 Kết bạn** trong hội thoại (G012), Danh bạ (G007), tìm kiếm (G017 / CR-001) vẫn như cũ.
- **HQ-7 Trình xem ảnh hội thoại** (CRAV / CRNR) vẫn đủ Tải xuống, Xoay, Chuyển tiếp, zoom cuộn, double click.
- **HQ-8 Rời nhóm / Cài đặt nhóm / Đổi tên nhóm / Link nhóm** mở từ panel cũ (G008, G026, G033).
- **HQ-9 Kho Ảnh/Video** Sidebar nhóm theo mốc xóa lịch sử (G024) và mốc tham gia (CRLS).
- **HQ-10 Phân quyền danh sách hội thoại** (G002, G003 BR12, BR18) khi phân công lại / gỡ chia sẻ.

## 9. Quy mô và chia phần (Hồng chốt 2026-11-20: plan đủ 6 phần, case theo đợt)

**Đã chốt:** plan phủ P1…P6; case viết theo đợt — **đợt 1 P1 + P3** (review xong thì dừng cho Hồng xem), **đợt 2 P2 + P4 + P5**, **đợt 3 P6**. Mỗi phần một file và một mã case:

| Phần | File test case | Mã case |
|---|---|---|
| P1 | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P1.md` | `[TTN1_nn]` |
| P2 | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P2.md` | `[TTN2_nn]` |
| P3 | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P3.md` | `[TTN3_nn]` |
| P4 | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P4.md` | `[TTN4_nn]` |
| P5 | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P5.md` | `[TTN5_nn]` |
| P6 | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P6.md` | `[TTN6_nn]` |

Spec lớn (52 BR, 90 AC, 5 popup + chip + sidebar + chế độ chọn nhiều) → đề xuất **6 phần**, mỗi AC có **đúng một** phần sở hữu (cột "Slice" ở §2.2). Ước lượng tham chiếu: NR-DA-XEM-TIN-GUI 29 AC → 274 case (~9,4 case / AC kể cả nhóm B). Ở đây nhiều AC có sẵn 3–6 nhánh `[n]` nên ước **~480–580 case**.

| Phần | Phạm vi (ranh giới) | BR / bảng chính | AC sở hữu | Ước lượng case |
|---|---|---|---|---|
| **P1** Popup Thông tin tài khoản — xem & phân quyền | Mở từ 5 điểm vào; đầy đủ / giới hạn / của chính mình; dữ liệu 7.2 / 7.3; tên + 25 ký tự; Ảnh/Video + trình xem trang cá nhân; đóng / quay lại của **riêng** popup TK; hiển thị khi TK ngắt kết nối (chỉ phần xem) | BR-01, 02, 10, 11, 12, 14, 15; 7.1.1; 7.2; 7.3 | 01, 02, 03, 04, 15[2], 18, 19, 28, 29, 30, 31, 32, 77, 78[1] | 100–120 |
| **P2** Thao tác trên popup TK — Nhắn tin, tên gợi nhớ, kết bạn (gồm icon kết bạn ở Danh sách thành viên) | Chỉ trạng thái "còn quyền"; mất quyền giữa chừng để P6 | BR-05 (vế kết bạn), 16, 19, 20, 21, 22, 23, 25; 7.1.2#1–#4 | 05, 14, 16[1][3], 17, 20, 21, 22, 23, 25, 26, 27, 75, 76, 78[2][3], 88, 93 | 85–100 |
| **P3** Nhóm chung — popup, chip, Sidebar | Đếm, sắp xếp, tab, tìm kiếm, rỗng, điều hướng / đóng / quay lại trong luồng Nhóm chung, cập nhật danh sách khi mở lại, dòng cũ (TOAST-15 / 16) | BR-08, 26–34, 46; §6.2–6.4 | 11, 12, 13, 33, 34, 35, 36[1][2], 37, 38, 39, 40, 41, 43, 44, 82, 90, 91 | 85–100 |
| **P4** Xóa khỏi nhóm — một + nhiều | Popover, chọn nhiều, Chọn tất cả, Xác nhận xóa, Đang xử lý, kết quả từng nhóm, toast 04/05/06/09/10 | BR-05, 31, 35–45, 54; 7.1.2#5; §6.5–6.7 | 15[1][3], 36[3], 45–62, 79, 83, 84 | 110–130 |
| **P5** Thông tin nhóm + Danh sách thành viên + Rời nhóm | Mở từ header (P3 sở hữu mở từ Nhóm chung), Nhắn tin, đổi tên, Thành viên, Ảnh/Video nhóm, link, Quản lý nhóm, Rời nhóm, hội thoại đã lưu, tìm thành viên | BR-07 (vế header / đã lưu), 18, 47–52; 7.1.2#6; §6.8–6.9 | 10, 16[2], 42, 63–74, 80 | 85–100 |
| **P6** Thu hồi quyền, mất quyền, ngắt kết nối giữa chừng (xuyên suốt) | Mọi kịch bản quyền / kết nối **đổi khi popup đang mở** hoặc **giao diện chưa nhận thay đổi**, trên mọi popup | BR-03, 04, 06, 07 (vế mất quyền), 09 (vế mất quyền), 17, 55; TOAST-01, 02, 14 | 06, 07, 08, 09, 24, 87, 89, 92 | 55–70 |

**Quy tắc ranh giới cho writer song song:** (1) AC nhiều nhánh chia theo nhánh như cột Slice; (2) nhóm B (QA bổ sung) thuộc phần sở hữu BR tương ứng; (3) mất quyền / ngắt kết nối **giữa chừng** thuộc P6, P1–P5 chỉ viết trạng thái tĩnh (đã ngắt kết nối **trước** khi thao tác thì thuộc phần sở hữu thao tác đó: AC-78[2][3] P2, AC-79 P4, AC-80 P5, AC-93 P2); **ngoại lệ Hồng đồng ý 2026-11-20:** **B1a** AC-49[2], AC-60, AC-79, AC-83 thuộc P4 (kiểm điều kiện khi Đồng ý xóa — BR-41 / BR-45); **B1b** AC-82, AC-91 thuộc P3 (cập nhật danh sách Nhóm chung — BR-34 / BR-07); phân nhóm hiệu lực theo plan `wiki/qa/test-plans/TP-NR-THONG-TIN-TK-NHOM-CHUNG.md`; (4) đóng / quay lại: P1 cho popup TK, P3 cho luồng Nhóm chung, P5 cho Thông tin nhóm / Danh sách thành viên mở từ header; (5) hồi quy HQ-x chia: HQ-1, 2, 3, 4 → P1; HQ-5, 6 → P2; HQ-7 → P1; HQ-8, 9 → P5; HQ-10 → P6; (6) **mã case theo phần** (Hồng chốt 2026-11-20, thay dải giữ chỗ `[TTNC_001]`…`[TTNC_749]` của bản đề xuất): mỗi phần đánh số riêng từ 01 trong file của mình — `[TTN1_01]`…, `[TTN2_01]`…, …, `[TTN6_01]`… — nên writer song song không thể trùng mã; Q tạm của từng phần ghi `Q-P<n>-nn` như NR-DA-XEM-TIN-GUI, hợp nhất về Q-26… sau.

**Thứ tự phụ thuộc (đã chốt 2026-11-20):** plan đủ 6 phần (từ điển vai / TK / nhóm chung dùng chung) → **đợt 1: P1 ∥ P3** (P1 chốt ma trận 7.1.1 mà P2, P6 dùng; P3 chốt hành vi danh sách / tab / tìm kiếm mà P4 dùng) → review → **dừng cho Hồng xem** → **đợt 2: P2 ∥ P4 ∥ P5** → **đợt 3: P6** (tham chiếu trạng thái đã định nghĩa ở P1–P5). Nếu chỉ có 1 writer trong một đợt: theo thứ tự P1 → P3, rồi P2 → P4 → P5.

## 10. Giả định minh bạch (GA-xx) — Hồng chốt 2026-11-20

**Trạng thái (Hồng · 2026-11-20):** **ĐÃ DUYỆT:** GA-05, GA-06, GA-07 — case áp dụng ghi câu điều kiện ở cột Note. **KHÔNG được chọn:** GA-01, GA-02, GA-03, GA-04, GA-08 — **không áp**; case liên quan ghi `Chờ Q-nn` theo Q gốc (GA-01 → Q-05, GA-02 → Q-02, GA-03 → Q-03, GA-04 → Q-06, GA-08 → Q-04), không tính phủ. Nội dung các GA không được chọn giữ dưới đây để truy vết, gạch tên.

- ~~**GA-01 (Q-05, trang 403)**~~ **— KHÔNG chọn → `Chờ Q-05`.** Nội dung đề xuất cũ: case chỉ assert (1) popup / lớp liên quan đóng, (2) đúng toast, (3) vùng hội thoại **không còn** hiển thị nội dung hội thoại / nhóm đã mất quyền và hiển thị màn 403 hiện tại; hình thức, vị trí, cách thoát 403 → ĐO & GHI. Riêng AC-89[1][2] / UF-05.3 (hội thoại đang mở vẫn còn quyền): phần "hội thoại B / Sidebar Nhóm chung sau 403" ghi `Chờ Q-05`.
- ~~**GA-02 (Q-02, tên gợi nhớ)**~~ **— KHÔNG chọn → `Chờ Q-02`.** **MF-2 (Hồng chốt 2026-11-20):** việc không chọn GA-02 áp **cả case chỉ có một TK liên quan** — **mọi** kỳ vọng về tên gợi nhớ (hiển thị tên gợi nhớ / tên Zalo, cập nhật sau khi lưu, đồng bộ khi kết bạn, TOAST-11, tên trong popup Xác nhận xóa / toast / Danh sách thành viên) ghi `Chờ Q-02`, không tính phủ. Nội dung đề xuất cũ (không áp): case chỉ có **một** TK liên quan dùng kỳ vọng chung của NR và G032 (hai bên ra cùng kết quả); case cần hai TK khác tên gợi nhớ, hoặc TOAST-11 khi nhiều TK liên quan, ghi `Chờ Q-02`.
- ~~**GA-03 (Q-03, hộp xác nhận kết bạn)**~~ **— KHÔNG chọn → `Chờ Q-03`.** Nội dung đề xuất cũ: bước viết trung lập "click Kết bạn; nếu luồng hiện tại hiện hộp xác nhận thì xác nhận", assert trạng thái cuối (Đã gửi lời mời / icon ẩn); AC-23 (click 3 lần) ghi `Chờ Q-03`.
- ~~**GA-04 (Q-06, lan truyền thay đổi)**~~ **— KHÔNG chọn → `Chờ Q-06`.** Nội dung đề xuất cũ: case realtime (AC-06, 07, 08, 87) assert sau thời gian chờ có cấu hình, không assert theo giây; case "chưa nhận thay đổi" (AC-09, 24, 83, 89) viết đủ, thực thi **Blocked** tới khi Dev có cách dựng.
- **GA-05 (Q-07) — ĐÃ DUYỆT (Hồng · 2026-11-20):** "Phân công khách hàng" quan hệ **hoặc** với Admin / QLTK (đúng chữ NRTT:390); tổ hợp U-PCKH Blocked thực thi nếu chưa cấp được.
- **GA-06 (Q-08) — ĐÃ DUYỆT (Hồng · 2026-11-20):** kỳ vọng theo bảng 7.3; nếu Zalo thực tế không trả dạng "bị che" / không phân biệt được "không có" và "không lấy được" thì ghi nhận khi thực thi (Blocked + Dev xác nhận), không đổi kỳ vọng hàng loạt.
- **GA-07 (Q-12) — ĐÃ DUYỆT (Hồng · 2026-11-20):** trình xem ảnh trang cá nhân chỉ assert đúng chữ AC-30 (có Phóng to / Thu nhỏ, không Tải xuống / Xoay); Chuyển tiếp, thumbnail, kéo ảnh, video, trình xem ảnh nhóm → ĐO & GHI.
- ~~**GA-08 (Q-04)**~~ **— KHÔNG chọn → `Chờ Q-04`.** Nội dung đề xuất cũ: hiển thị link, sao chép (kể cả khi ngắt kết nối), TOAST-10 khi chia sẻ lúc ngắt kết nối viết theo NR (AC-63, 64, 80); **chia sẻ link bởi user không phải Admin / QLN** ghi `Chờ Q-04`.

## 11. Câu hỏi làm rõ (Q-xx)

**Mức đã chốt — Hồng chốt 2026-11-20 (chấp nhận mức đề xuất):** trọng yếu, chặn viết một phần: Q-02, Q-03, Q-04, Q-05; trọng yếu, chặn thực thi: Q-06, Q-23; không trọng yếu: Q-01, Q-07…Q-22, Q-24, Q-25. Case `Chờ Q-nn` không tính phủ. GA (Hồng chốt 2026-11-20): GA-05, 06, 07 đã duyệt; GA-01, 02, 03, 04, 08 không chọn → case liên quan `Chờ` theo Q gốc (Q-05, Q-02, Q-03, Q-06, Q-04).

Định nghĩa mức: **Trọng yếu** = ảnh hưởng kỳ vọng của nhiều case / bảo mật / dữ liệu thật; **Không** = cô lập, ĐO & GHI được. Tác động: **chặn viết** (Expected `Chờ Q-nn`), **chặn thực thi** (viết đủ, chạy Blocked), **giả định** (GA đề xuất), **không chặn**.

### Q-01 — Lỗ đánh số BR-13, 24, 53; AC-81, 85, 86; TOAST-03, 07, 08, 12, 13 có phải bỏ có chủ đích?   [Không — không chặn — BA]
- Trích: bảng BR NRTT:451-504, AC NRTT:532-623, Toast NRTT:512-524; không có tham chiếu treo.
- (a) Bỏ có chủ đích, không còn hành vi tương ứng · (b) sót khi chỉnh sửa — có quy tắc / AC cần bổ sung (ví dụ trước đây có thể là video, rời nhóm khi là trưởng nhóm…). QA **không** suy nội dung mã thiếu.

### Q-02 — Tên gợi nhớ theo TK Zalo đang liên kết (NR) hay dùng chung cấp workspace, ghi lên mọi TK liên quan (G032)?   [Trọng yếu — chặn viết mọi kỳ vọng tên gợi nhớ, kể cả case chỉ 1 TK (MF-2) — BA; GA-02 không chọn (Hồng 2026-11-20) → case liên quan `Chờ Q-02`]
- Trích: NRTT:462, :464, :471, :521, :410; G032:135, :136, :140, :142, :144, :121.
- Hỏi: (a) G032 vẫn đúng — "dùng chung cho các user sử dụng cùng TK" chỉ là cách nói, TOAST-11 phải xét **tất cả** TK liên quan và nêu TK rớt; (b) NR đổi mô hình — tên gợi nhớ riêng theo TK, G032 cần cập nhật. Thêm: icon đặt tên gợi nhớ chỉ khi có hội thoại cá nhân (NRTT:410) có thu hẹp G032 BR06 (quyền danh bạ) không? Trùng NR-NGUOI-GUI-TEN-FILE Q-03 — trả lời chung.

### Q-03 — Kết bạn từ popup TK / Danh sách thành viên có hộp xác nhận (G012 BR05)?   [Trọng yếu — chặn viết nhóm case kết bạn phụ thuộc hộp xác nhận (AC-23, phần xác nhận của AC-21, 76[1]) — BA; GA-03 không chọn (Hồng 2026-11-20) → `Chờ Q-03`]
- Trích: NRTT:472 "gửi … ngay tại thời điểm click, theo logic kết bạn hiện tại", AC-21 / 23 (NRTT:554, :556); G012:157.
- (a) Không confirm (NR là ngoại lệ của G012 BR05); (b) có confirm như G012 — "ngay tại thời điểm click" hiểu là sau xác nhận. Kèm: có ô lời nhắn kèm lời mời không.

### Q-04 — Ai được xem / chia sẻ link nhóm tại popup Thông tin nhóm; link khi ngắt kết nối?   [Trọng yếu — chặn viết phần link phụ thuộc Q-04 (chia sẻ bởi user không QLN, link khi ngắt kết nối); security — BA; GA-08 không chọn (Hồng 2026-11-20) → `Chờ Q-04`]
- Trích: NRTT:498, :361, :207-208, :596, :613; G033:186 (BR04), :193 (BR11), :167 (E02), :188 (BR06).
- Hỏi: (a) NR mở rộng có chủ đích: mọi user mở được popup đều xem + sao chép + chia sẻ (G033 BR04 chỉ còn áp cho dòng Link nhóm ở panel); (b) xem được nhưng chia sẻ vẫn cần Admin / QLN; (c) NR sai, áp G033 BR04. Chia sẻ từ popup mở "màn chia sẻ link" (G033 BR14) hay hộp chọn hội thoại thẳng? Sao chép khi DISCONNECTED dùng link đã lưu — G033 BR11 có đổi theo? Ảnh hưởng case `wiki/qa/test-cases/G033.md:116`, `:117`, `:120`.

### Q-05 — "Trang 403 hiện tại": hiển thị ở đâu, thay thế gì, thoát thế nào — nhất là khi hội thoại đang mở vẫn còn quyền?   [Trọng yếu — chặn viết phần hình thức / vị trí 403 và "sau 403" (AC-07, 08, 09, 89, UF-04.5, UF-05.3…) — BA; GA-01 không chọn (Hồng 2026-11-20) → `Chờ Q-05`]
- Trích: NRTT:38, :140, :156, :458, :459, :468, :469, :619; không spec 403 trong `tailieu/`.
- (a) Hệ thống điều hướng sang hội thoại đích (nhóm N1 / cá nhân), vùng hội thoại hiển thị 403 thay hội thoại đang mở; (b) 403 dạng trang toàn màn; (c) giữ hội thoại đang mở, chỉ toast (NR viết thừa "và trang 403"). Sidebar Nhóm chung sau 403 (AC-89[2]) giữ hay đóng? Gộp với NR-DA-XEM-TIN-GUI Q-36.

### Q-06 — Thay đổi quyền lan tới popup đang mở thế nào; dựng "giao diện chưa nhận thay đổi" bằng cách nào?   [Trọng yếu — chặn thực thi AC-09, 24, 83, 89 — Dev + BA; GA-04 không chọn (Hồng 2026-11-20) → phần thời điểm lan truyền của case realtime `Chờ Q-06`]
- Trích: AC-06, 07, 08, 87 (đóng ngay, NRTT:539-541, :617) vs AC-09, 24, 83, 89 ("chưa cập nhật", NRTT:542, :557, :615, :619); BR-06 vs BR-17 / TOAST-02 (NRTT:458, :468, :515).
- Hỏi: (a) cơ chế đẩy (socket) + độ trễ tối đa chấp nhận; (b) Dev cấp công cụ chặn / trễ kênh đẩy để dựng ca "chưa nhận"; (c) ca TOAST-02 khi click Nhắn tin sau khi mất quyền nhóm **nơi mở popup** chỉ xảy ra khi chưa nhận thay đổi — đúng không; (d) popup đầy đủ theo 7.1.1#3 (chưa có hội thoại) rồi hội thoại được tạo + gán cho người khác khi popup đang mở → có TOAST-01 không.

### Q-07 — Quyền "Phân công khách hàng" và "Quản lý tài khoản Zalo": tên, cách cấp, cấp workspace hay theo TK?   [Không (thiết kế) / chặn thực thi tổ hợp PCKH — BA + Dev → GA-05]
- Trích: NRTT:390, :386, :399; INTAKE-G034 Q-04 (`wiki/qa/intake/INTAKE-G034.md:229`) còn mở; G002 chỉ có "Quản lý tài khoản Zalo" (G002:25-26).

### Q-08 — Zalo trả gì cho hồ sơ theo cài đặt riêng tư; dựng "không lấy được" thế nào?   [Không (thiết kế) / chặn thực thi AC-28[3][5], 29[4][5], 31, 78[1] — Dev + BA → GA-06]
- Trích: 7.3 NRTT:440-447, 7.2 NRTT:421-436.
- Hỏi: dạng dữ liệu "bị che" (ngày sinh, SĐT); phân biệt "không có dữ liệu" vs "không lấy được"; "Ảnh/Video" là ảnh trong bài đăng nhật ký — **bài nhiều ảnh** tính 1 hay nhiều mục, thứ tự trong bài; video có phát trong trình xem; ảnh bìa lỗi; có giới hạn số ảnh tải cho trình xem.

### Q-09 — Nhắn tin khi chưa có hội thoại: vì sao lối popup chặt hơn G003 BR26 (A); Admin có được tự gán?   [Không — chặn viết phần gán của AC-17[1] — BA]
- Trích: NRTT:392-393, :467, :550 (AC-17[1] "logic tự gán hiện tại" vs [2]–[4] "tự gán cho A"); G003:322; G013 BR06.
- (a) Chủ ý: popup đi theo 7.1.1, card danh thiếp / nút Nhắn tin G007 giữ BR26; (b) đồng bộ một luật. AC-17[1]: (a) Admin cũng tự gán khi gửi tin đầu; (b) Admin không tự gán.

### Q-10 — Điều kiện quyền kết bạn ở lối mới so với Sidebar Thành viên và CR-001 BR19?   [Không — không chặn (NR rõ cho lối mới); ảnh hưởng hồi quy / nhất quán quyền — BA]
- Trích: NRTT:401-413, :432 (cùng dữ liệu Sidebar Thành viên), AC-75[2][6]; G008:118; CR001:119-120.
- Hỏi: nút Kết bạn ở Sidebar Thành viên có áp 7.1.1 như popup Danh sách thành viên không; nếu không, user vẫn kết bạn được D (gán cho E) qua Sidebar — có chấp nhận? CR-001 BR19 có còn hiệu lực?

### Q-11 — Quyền xóa thành viên / đổi tên nhóm / Cài đặt nhóm ở Sidebar cũ có đổi theo NR?   [Không — không chặn — BA]
- Trích: NRTT:414-415, AC-68[1] (TK trưởng nhóm, A không Admin, chỉnh được Cài đặt nhóm); G008:45, :291; G026:129.
- Hỏi: G008 UC-06 (chỉ trưởng nhóm) có thêm điều kiện Admin / QLN như NR? AC-68[1] cho user không QLN chỉnh Cài đặt nhóm trong khi đổi tên nhóm cần QLN — đúng chủ ý?

### Q-12 — Trình xem ảnh trang cá nhân và trình xem ảnh nhóm: thumbnail, Chuyển tiếp, kéo ảnh, bộ đếm, video?   [Không — giả định GA-07 — BA]
- Trích: NRTT:265, :465, :563, :205-206; CRAV:15, :19; CRNR:13-21.

### Q-13 — Phạm vi danh sách Nhóm chung ở các ca biên?   [Không — không chặn, ĐO & GHI — BA]
- Trích: BR-26, BR-27 NRTT:476-477; G024 BR01; NR-DA-XEM-TIN-GUI Q-44, Q-45.
- Hỏi: hội thoại nhóm user đã **Ẩn** (G024) có tính; "hoạt động gần nhất" tính theo tin nào (gồm thông báo hệ thống?); nhóm đang chờ duyệt, Cộng đồng Zalo, nhóm > 100 thành viên, nhóm **khóa xem thành viên** — Thành viên (n), Danh sách thành viên, Nhóm chung hiển thị ra sao.

### Q-14 — Người được xem bị Z1 chặn hoặc chặn Z1 (G030)?   [Không — không chặn — BA]
- Trích: G030:145-146; NR không nhắc. Popup hiện Kết bạn / Nhắn tin / chip thế nào.

### Q-15 — Popup Rời nhóm "hiện tại" có còn tiêu đề "Rời nhóm và xóa trò chuyện", cảnh báo "không thể xem lại tin nhắn"?   [Không — không chặn, ĐO & GHI câu chữ — BA]
- Trích: G008:183-184, :193 vs G008:297, NRTT:500; nút "Hủy bỏ" (NRTT:213) vs "Hủy" (G008:186); toggle Rời nhóm trong im lặng có áp ở popup mới.

### Q-16 — Thao tác khi TK đã ngắt kết nối mà NR không quy định; popup cảnh báo "Đã hiểu"?   [Không — không chặn — BA]
- Trích: BR-55 NRTT:504 (chỉ liệt kê đặt tên, xóa, chia sẻ link, nhắn tin); G003:266.
- Hỏi: Rời nhóm, Đổi tên nhóm, Quản lý nhóm, Chọn nhiều nhóm có còn hiện; Nhóm chung (n) dùng dữ liệu đã đồng bộ; câu chữ popup cảnh báo.

### Q-17 — Đang xử lý: timeout, thao tác ngoài popup, kết hợp ngắt kết nối + nhóm hết điều kiện?   [Không — không chặn, exploratory — BA + Dev]
- Trích: BR-54 NRTT:503, BR-42 / BR-45 NRTT:492-495; Đ-22, Đ-23.
- Hỏi: Zalo không trả kết quả thì Đang xử lý tới khi nào; danh sách hội thoại trái có bấm được khi đang khóa; toast hiện ở đâu nếu đã chuyển hội thoại; ngắt kết nối + có nhóm mất vai trưởng → toast nào, nhóm nào bị bỏ.

### Q-18 — Phạm vi cắt tên 25 ký tự và cách đếm emoji ghép?   [Không — không chặn — BA]
- Trích: BR-11 NRTT:463 (popup, Sidebar Nhóm chung); popup Xác nhận xóa (NRTT:338), toast (NRTT:516-518), dòng thành viên (NRTT:373).

### Q-19 — Tìm kiếm và thứ tự: "đ / Đ", dòng "Bạn", logic Sidebar Thành viên chưa có spec, thứ tự thành viên / 5 avatar?   [Không — không chặn — BA]
- Trích: BR-30, BR-52 NRTT:480, :502; §6.8#6 NRTT:359; G008 UC-03 (G008:113-118) không mô tả thứ tự / chuẩn hóa.

### Q-20 — Định nghĩa "người lạ" và nhãn "Người lạ" tại header?   [Không — không chặn — BA]
- Trích: NRTT:80, :154, :403; không spec nhãn. Gồm cả đang chờ lời mời hai chiều (AC-26 ngầm hiểu có); người đã xóa bạn (G007 BR17, G007:159).

### Q-21 — Gopany biết thay đổi thành viên nhóm trên Zalo khi nào?   [Không (thiết kế) / chặn thực thi về thời điểm — Dev]
- Trích: BR-26 "theo dữ liệu đã đồng bộ" NRTT:476, 7.2#8 NRTT:434; AC-33, 49[1], 82, 90, 91. (NR-DA-XEM-TIN-GUI Q-49 nhắc chu kỳ 10 phút cho thông tin nhóm.)

### Q-22 — Contract / cách quan sát để kiểm quyền tầng dữ liệu?   [Không (thiết kế) / chặn thực thi phần API — Dev]
- Trích: NRTT:423 (popup giới hạn chỉ lấy bìa, avatar, tên), BR-12, BR-41, BR-05, AC-48, 60, 79 ("không gửi yêu cầu").
- Hỏi: endpoint lấy hồ sơ / nhóm chung / xóa thành viên / link; QA có được xem tab Network; gọi bằng token U-0 / U-A cho người / nhóm ngoài quyền trả gì; có ghi log truy cập trái phép.

### Q-23 — Công cụ và dữ liệu cho môi trường test?   [Trọng yếu (thực thi) — chặn thực thi — Dev / PO / QA lead]
- Hỏi: giả lập DISCONNECTED không phá TK (G002:141); lỗi Zalo theo từng nhóm, lỗi rời nhóm, trễ phản hồi; nhóm "đã đồng bộ chưa có hội thoại" (AC-33 N6), "chưa có dữ liệu thành viên" (AC-90); ai cấp 12–15 TK Zalo người được xem + 25–35 nhóm thật; quy trình mời lại sau mỗi lần xóa; giới hạn tần suất của Zalo.

### Q-24 — Chuỗi popup lồng nhau và TK liên kết khác cùng workspace?   [Không — không chặn, exploratory — BA]
- Trích: BR-08 NRTT:460, EP-4, EP-5, EP-9, EP-11. Có giới hạn độ sâu quay lại; mở popup TK của **TK Zalo liên kết khác** (Z2 là thành viên nhóm của Z1) hiển thị như người thường hay như BR-15.

### Q-25 — Figma và mức a11y nghiệm thu?   [Không — không chặn — BA / QA lead]
- Trích: NRTT:9 (Figma QA chưa mở được). Xin ảnh xuất các popup; mức a11y (focus trap, nhãn icon) có là tiêu chí nghiệm thu.

> **Q-26…Q-31 phát sinh ở Phase 3 đợt 1 (2026-11-20)**, số chính thức do orchestrator gán (P1: mã tạm `Q-P1-01` → Q-26, `Q-P1-02` → Q-27; P3: `Q-P3-01…04` → Q-28…Q-31). Nguyên văn ở mục câu hỏi của `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P1.md` và `-P3.md`. **Mức: Hồng chốt 2026-11-20 sau review đợt 1** — Q-26, Q-27, Q-29, Q-30, Q-31 không trọng yếu; **Q-28 đóng** (chọn (a), căn cứ AC-11[3]).

### Q-26 — Popup Thông tin tài khoản **đầy đủ**: click ảnh bìa / ảnh đại diện có mở trình xem?   [Không trọng yếu (Hồng chốt 2026-11-20) — ĐO & GHI — BA · case `[TTN1_88]`]
- Trích: NR chỉ quy định popup giới hạn "Ảnh bìa và ảnh đại diện chỉ dùng để nhận diện, không mở trình xem" (NRTT:454); §6.1#2, #3 (NRTT:256-257) không nói thao tác click.
- (a) Không mở trình xem, giống popup giới hạn; (b) mở trình xem ảnh — nêu loại trình xem và thanh thao tác.

### Q-27 — Cắt tên 25 ký tự khi ký tự thứ 25 là khoảng trắng   [Không trọng yếu (Hồng chốt 2026-11-20) — ĐO & GHI — BA · case `[TTN1_90]`]
- Trích: BR-11 "giữ 25 ký tự đầu của tên và thêm '...'" (NRTT:463).
- (a) Giữ đúng 25 ký tự kể cả khoảng trắng trước "..."; (b) trim khoảng trắng cuối rồi thêm "...". Liên quan Q-18.

### Q-28 — Quay lại từ popup Thông tin nhóm (mở từ popup Nhóm chung) có cập nhật danh sách Nhóm chung?   [**ĐÓNG — Hồng · 2026-11-20** — chọn (a), căn cứ AC-11[3] (NRTT:544) đã ngầm chọn (a) · case `[TTN3_47]`, `[TTN3_46]`, `[TTN3_48]`]
- **Trả lời:** quay lại từ popup Thông tin nhóm = mở lại popup Nhóm chung → danh sách cập nhật theo dữ liệu / quyền hiện tại (phương án (a)). Căn cứ: AC-11[3] — quay lại khi TK không còn là trưởng nhóm thì hiển thị một danh sách, không tab, lọc trên toàn bộ nhóm được phép xem (NRTT:544), tức danh sách được tính lại khi quay lại.
- Trích: BR-08 "Click quay lại để về màn liền trước theo dữ liệu và quyền hiện tại … Dòng đã cuộn tới không còn trong danh sách: hiển thị từ đầu danh sách" (NRTT:460) vs BR-34 chỉ liệt kê thời điểm cập nhật là mở lại popup TK / popup Nhóm chung / Sidebar / hội thoại cá nhân, sau xóa / rời nhóm (NRTT:484) và AC-82[1] "giữ nguyên tới khi A mở lại popup" (NRTT:614).
- (a) Quay lại = mở lại popup Nhóm chung → danh sách cập nhật theo dữ liệu / quyền hiện tại; (b) quay lại giữ danh sách đã hiển thị, chỉ cập nhật khi mở lại từ popup TK.

### Q-29 — Số trên chip Nhóm chung khi quyền thay đổi mà user vẫn đứng ở hội thoại   [Không trọng yếu (Hồng chốt 2026-11-20) — BA · case `[TTN3_77]`, `[TTN3_78]`, `[TTN3_100]` (ĐO & GHI)]
- Trích: BR-34 "danh sách đang hiển thị giữ nguyên" (NRTT:484); BR-46 "chip … và tiêu đề Sidebar Nhóm chung dùng số này" (NRTT:496) — chip số cũ trong khi Sidebar mở lại hiện số mới thì lệch tạm thời?
- (a) Chip giữ số cũ tới khi mở lại hội thoại; (b) chip cập nhật cùng lúc với lần mở lại popup / Sidebar.

### Q-30 — Trạng thái tải của dòng Nhóm chung / chip khi chưa xác định số nhóm (AC-90)   [Không trọng yếu (Hồng chốt 2026-11-20) — BA · case `[TTN3_18]`, `[TTN3_19]`, `[TTN3_87]` (chỉ assert "không số / không (0) / không chip")]
- Trích: AC-90 / 7.2#8 "Hiển thị trạng thái tải dữ liệu hiện tại" (NRTT:620, :434).
- Trạng thái tải đặt ở dòng Nhóm chung (dòng vẫn hiện, chưa có số) hay dòng bị ẩn tới khi có dữ liệu; vùng chip ở header hiển thị gì trong lúc tải?

### Q-31 — Đóng sidebar bằng icon ẩn / hiện sidebar khi đang ở Sidebar Nhóm chung   [Không trọng yếu (Hồng chốt 2026-11-20) — BA · chưa có case (chờ trả lời)]
- Trích: §6.4#1 chỉ nêu icon quay lại (NRTT:305).
- Lần mở sidebar tiếp theo hiển thị: (a) Sidebar Thông tin hội thoại; (b) Sidebar Nhóm chung với tab / từ khóa cũ.

> **Q-32…Q-39 phát sinh ở Phase 3 đợt 2 (2026-12-02)**, số chính thức do orchestrator gán 2026-12-02 (P2: mã tạm `Q-P2-01` → Q-32, `Q-P2-02` → Q-33; P4: `Q-P4-01…03` → Q-34…Q-36; P5: `Q-P5-01…03` → Q-37…Q-39). Nguyên văn + phương án ở mục "Câu hỏi cần chốt" của `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P2.md`, `-P4.md`, `-P5.md`. Đã đối chiếu từng câu với spec NRTT; **không câu nào trùng Q-01…Q-31** (chỉ liên quan, ghi ở từng câu). **Mức: Không trọng yếu — Hồng chốt 2026-12-02** cho cả 8 câu (không câu nào chặn viết hay chặn thực thi).

### Q-32 — Icon đặt tên gợi nhớ: user dòng 1 của 7.1.1 (Admin / QLTK Zalo / Phân công KH) có thấy icon khi hội thoại cá nhân chỉ gán cho nhân sự khác?   [Không trọng yếu (Hồng chốt 2026-12-02) — ĐO & GHI — BA · case `[TTN2_73]`]
- Trích: 7.1.2#1 (NRTT:410) icon chỉ hiện khi "đã có hội thoại cá nhân" **và** "user có quyền truy cập hội thoại cá nhân đó"; 7.1.1 dòng 1 (NRTT:390) cho Admin / Quản lý TK Zalo / Phân công khách hàng popup đầy đủ ở "mọi trạng thái"; AC-05[2]–[4] (NRTT:538) cho 3 nhóm quyền này Nhắn tin mở được hội thoại chỉ gán cho E; TOAST-01 (NRTT:514) có nêu thao tác click icon đặt tên gợi nhớ khi mất quyền truy cập hội thoại.
- (a) Có — quyền popup đầy đủ ở dòng 1 kéo theo quyền truy cập hội thoại; (b) Không — chỉ nhân sự trong danh sách phụ trách (hoặc có quyền hội thoại riêng) mới thấy icon.
- Liên quan (không trùng): Q-02 (icon có thu hẹp G032 BR06 không) và Q-09 (Admin tự gán khi Nhắn tin) — cùng chủ đề quyền truy cập hội thoại của dòng 1, nên gửi BA chung. Q-02 đang chặn mọi kỳ vọng tên gợi nhớ nên hành vi icon của Q-32 chỉ ĐO & GHI.
- Mức: **Không trọng yếu** — chỉ ảnh hưởng 1 case, bản build đo được.

### Q-33 — Popup Đặt tên gợi nhớ: NR ("Hủy" / "Xác nhận") mâu thuẫn G032 §10B ("Đổi tên gợi nhớ", chỉ ✕, nút "Lưu", bộ đếm n/40)   [Không trọng yếu (Hồng chốt 2026-12-02) — mâu thuẫn NR ↔ G032 — BA · case `[TTN2_24]`, `[TTN2_31]`, `[TTN2_35]`, `[TTN2_76]`]
- Trích: NR AC-14[1] (NRTT:547), UF-02.4 (NRTT:117) "Click Hủy/icon X/click overlay/nhấn Esc", AC-20 (NRTT:553), UF-02.3 (NRTT:115) "click Xác nhận" vs G032 §10B (`G032:218-221`, bản hiệu lực `tailieu/G032 - Đổi tên gợi nhớ (1).md`): tiêu đề "Đổi tên gợi nhớ", chỉ ✕, nút lưu "Lưu", bộ đếm n/40. Phía G032 lấy theo mục câu hỏi file P2.
- (a) NR đúng — popup có "Hủy" và "Xác nhận" (G032 cần cập nhật); (b) G032 đúng — NR dùng tên gọi chung, popup không có "Hủy" (phần AC-14[1] không áp dụng).
- Liên quan (không trùng): Q-02 hỏi **mô hình** lưu tên gợi nhớ (theo TK hay chung workspace); Q-15 cùng loại "nhãn nút NR ≠ spec cũ" nhưng cho popup Rời nhóm ("Hủy bỏ" / "Hủy"). Gửi BA cùng Q-02 vì cùng cập nhật G032.
- Mức: **Không trọng yếu** — NR là bản mới hơn; đóng popup bằng ✕ / overlay / Esc vẫn khẳng định được, tên nút / nhãn ĐO & GHI từ bản build. `[TTN2_35]` vốn đã `Chờ Q-02`.

### Q-34 — Popover thao tác nhóm đang mở: click ra ngoài đúng vào avatar / tên / icon ... của dòng nhóm khác   [Không trọng yếu (Hồng chốt 2026-12-02) — ĐO & GHI — BA · case `[TTN4_95]`]
- Trích: Note §6.5 (NRTT:310) chỉ nói "Click ra ngoài popover / nhấn Esc thì hệ thống đóng popover, danh sách giữ nguyên".
- (a) Click chỉ đóng popover, không kích hoạt dòng bên dưới; (b) click đóng popover và đồng thời kích hoạt dòng (mở Thông tin nhóm / mở popover mới).
- Mức: **Không trọng yếu** — chỉ ảnh hưởng 1 case.

### Q-35 — Số nhóm chung (dòng Nhóm chung ({n}), chip, tiêu đề Sidebar) khi bước kiểm tra BR-41 loại nhóm mà không có nhóm nào xóa thành công   [Không trọng yếu (Hồng chốt 2026-12-02) — ĐO & GHI — BA · case `[TTN4_103]`; Note `[TTN4_29]`, `[TTN4_30]`, `[TTN4_31]`, `[TTN4_79]`]
- Trích: UF-06.3 (NRTT:171) và BR-41 (NRTT:491) chỉ nói "bỏ nhóm khỏi danh sách" (mất quyền xem nhóm / TK Zalo không còn trong nhóm / nhóm đã giải tán); BR-46 (NRTT:496) "cập nhật tại các thời điểm theo BR-34"; BR-34 (NRTT:484) liệt kê "xóa thành công, rời nhóm thành công", không nêu ca "nhóm bị bỏ do kiểm tra, không xóa được nhóm nào".
- (a) Cập nhật ngay cùng lúc nhóm bị bỏ khỏi danh sách (như xóa thành công); (b) giữ số cũ tới thời điểm cập nhật của BR-34 (mở lại popup / Sidebar / hội thoại).
- Liên quan (không trùng): Q-29 và Q-39 cùng họ "thời điểm cập nhật số theo BR-34 / BR-46" — gửi BA cùng đợt; câu trả lời Q-29 gần như quyết định hướng của Q-35 và Q-39.
- Mức: **Không trọng yếu** — chỉ ĐO & GHI số hiển thị.

### Q-36 — Mất cả quyền Quản lý nhóm lẫn quyền xem một nhóm cùng lúc trước khi click Đồng ý: toast và danh sách   [Không trọng yếu (Hồng chốt 2026-12-02) — ĐO & GHI — BA · case `[TTN4_104]`]
- Trích: TOAST-09 (NRTT:519) chỉ áp khi mất QLN "và vẫn có quyền xem hội thoại nhóm"; BR-41 (NRTT:491) bullet 1 (mất QLN → TOAST-09, bỏ toàn bộ lựa chọn, thoát chế độ chọn) và bullet 2 (mất quyền xem nhóm → bỏ tick, bỏ nhóm khỏi danh sách) không nêu thứ tự khi đồng thời.
- (a) TOAST-09 như bullet 1, nhóm mất quyền xem cũng bị bỏ khỏi danh sách; (b) TOAST-09 nhưng nhóm mất quyền xem giữ trong danh sách tới lần cập nhật sau; (c) toast khác (TOAST-06).
- Liên quan (không trùng): Q-17 (ngắt kết nối + nhóm hết điều kiện) là tổ hợp khác; Q-06 vẫn chặn việc dựng "giao diện chưa nhận thay đổi" khi thực thi. Hồng chốt P4 2026-12-02: [TTN4_28…32, 71, 77, 79] nhóm A (kiểm tra lại khi click); Chờ Q-06 chỉ [TTN4_75], [TTN4_76].
- Mức: **Không trọng yếu** — tổ hợp hiếm, cả hai bullet đều không gửi yêu cầu xóa nên không đụng dữ liệu; ĐO & GHI.

### Q-37 — Hội thoại đã lưu (TK Zalo đã rời / bị xóa / nhóm giải tán): mục Link tham gia nhóm còn hiển thị không?   [Không trọng yếu (Hồng chốt 2026-12-02) — ĐO & GHI — BA · case `[TTN5_97]`; `[TTN5_44]`…`[TTN5_46]` chỉ assert vắng icon chia sẻ]
- Trích: BR-49 (NRTT:499), §6.8#8 (NRTT:361), AC-10 (NRTT:543) chỉ nói ẩn icon chia sẻ link; BR-48 (NRTT:498) "hiển thị mục Link tham gia nhóm khi nhóm đã có link … chưa có link thì ẩn mục" — không nêu ca hội thoại đã lưu.
- (a) Ẩn cả mục; (b) hiển thị link + icon sao chép, chỉ ẩn icon chia sẻ.
- Liên quan (không trùng): Q-04 (ai xem / chia sẻ link, link khi ngắt kết nối) khác tình huống; gửi BA cùng Q-04 vì cùng đọc BR-48 / BR-49.
- Mức: **Không trọng yếu** — `[TTN5_44]`…`[TTN5_46]` vẫn khẳng định đúng chữ NR. Lưu ý: nếu BA chọn (b) thì sao chép link từ hội thoại đã lưu rơi vào vùng Q-04 (security link) → xem lại mức khi BA trả lời.

### Q-38 — Hội thoại đã lưu: "danh sách thành viên còn lưu" gồm những ai (còn dòng Bạn / TK đã rời; Thành viên (n) có trừ TK đã rời không)?   [Không trọng yếu (Hồng chốt 2026-12-02) — ĐO & GHI — BA · case `[TTN5_97]`; `[TTN5_47]` chỉ assert header n = số dòng, không icon Rời nhóm]
- Trích: BR-47 (NRTT:497), BR-52 / §6.9#1 (NRTT:371) "Hội thoại đã lưu dùng danh sách thành viên còn lưu"; 7.2#9 (NRTT:435) "dữ liệu nhóm còn lưu"; BR-49 (NRTT:499) ẩn icon Rời nhóm / Kết bạn / Chấp nhận.
- (a) Danh sách là bản đồng bộ gần nhất trước khi TK rời / bị xóa (còn Bạn); (b) danh sách đã bỏ TK Zalo đã rời.
- Liên quan (không trùng): Q-19 (dòng "Bạn", thứ tự, tìm kiếm) chỉ nói nhóm còn hoạt động; Q-13 (nhóm biên) không nhắc hội thoại đã lưu.
- Mức: **Không trọng yếu**.

### Q-39 — Sau Rời nhóm thành công từ popup mở ở Sidebar Nhóm chung: chip Nhóm chung ({n}) tại header hội thoại cá nhân cập nhật ngay hay giữ số cũ?   [Không trọng yếu (Hồng chốt 2026-12-02) — ĐO & GHI — BA · case `[TTN5_52]` (bước chip, đang theo (a)); `[TTN5_65]` (chip ẩn khi n = 0, BR-46 nói rõ nên không phụ thuộc Q-39)]
- Trích: BR-34 (NRTT:484) liệt kê "rời nhóm thành công" là thời điểm cập nhật; BR-46 (NRTT:496) chip, dòng Nhóm chung ({n}) và tiêu đề Sidebar dùng cùng số; BR-50 (NRTT:500) chỉ nêu Sidebar giữ nguyên, nhóm vừa rời không còn trong danh sách, {n} giảm 1 — không nhắc chip.
- (a) Cập nhật ngay cùng tiêu đề Sidebar; (b) giữ số cũ tới khi mở lại hội thoại (như hướng Q-29).
- Liên quan (không trùng): Q-29 và Q-35 — cùng họ thời điểm cập nhật số theo BR-34.
- Mức: **Không trọng yếu** — `[TTN5_52]` theo (a) đúng chữ BR-34 / BR-46; nếu BA chốt (b) thì sửa bước chip của 1 case.

> **Q-40…Q-43 phát sinh ở Phase 3 đợt 3 (P6, 2026-12-08)**, số chính thức do orchestrator gán 2026-12-08 (P6: mã tạm `Q-P6-01…04` → Q-40…Q-43). Nguyên văn + phương án ở mục "Câu hỏi cần chốt" của `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P6.md`. Đã đối chiếu từng câu với spec NRTT; **không câu nào trùng Q-01…Q-39** (chỉ liên quan, ghi ở từng câu). **Mức: Hồng chốt 2026-12-08** — Q-40, Q-43 không trọng yếu; Q-41, Q-42 không trọng yếu cho thiết kế nhưng **bắt buộc có trả lời trước sign-off** (theo đề xuất review đợt 3). Case liên quan đều ở nhóm B (ĐO & GHI), không `Chờ`.

### Q-40 — Popup Thông tin tài khoản mở từ Danh sách thành viên / Sidebar Thành viên rồi mất quyền hội thoại cá nhân: đóng tới lớp nào?   [Không trọng yếu (Hồng chốt 2026-12-08) — ĐO & GHI — BA · case `[TTN6_56]`, `[TTN6_57]`]
- Trích: BR-04 (NRTT:456) "đóng popup Thông tin tài khoản và các lớp mở từ popup, gồm trình xem và popup thao tác" — không nói về lớp liền trước popup (Danh sách thành viên / Sidebar Thành viên); BR-09 (NRTT:461) mất quyền hội thoại cá nhân áp BR-04; AC-77 (NRTT:610) mở từ Sidebar Thành viên thì Sidebar giữ nguyên danh sách, ô tìm kiếm; EP-4, EP-5.
- (a) Đóng hẳn mọi popup, kể cả Danh sách thành viên; (b) chỉ đóng lớp Thông tin tài khoản, quay về Danh sách thành viên / giữ Sidebar Thành viên (danh sách, từ khóa, vị trí cuộn).
- Liên quan (không trùng): Q-24 (chuỗi popup lồng nhau, độ sâu quay lại theo BR-08) — Q-24 hỏi quay lại chủ động, Q-40 hỏi đóng do thu hồi quyền; gửi BA cùng Q-24.
- Mức: **Không trọng yếu** (Hồng chốt 2026-12-08) — TOAST-01 và việc đóng popup Thông tin tài khoản vẫn khẳng định đúng chữ BR-04; chỉ lớp phía dưới ĐO & GHI.

### Q-41 — Mất quyền xem trong lúc Đang xử lý xóa: yêu cầu đã gửi Zalo và toast kết quả; mất quyền một nhóm khác nhóm nơi mở   [Không trọng yếu cho thiết kế (case nhóm B, không `Chờ`) — **BẮT BUỘC có trả lời trước sign-off** (Hồng chốt 2026-12-08, theo đề xuất review đợt 3); gửi BA cùng Q-17 / Đ-23 — ĐO & GHI — BA + Dev · case `[TTN6_66]`, `[TTN6_67]`]
- Trích: BR-54 (NRTT:503) "Nếu mất quyền xem trong thời gian chờ, đóng popup theo BR-04 và BR-06 tùy quyền bị thu hồi" — không nói yêu cầu xóa đã gửi Zalo và toast kết quả TOAST-04 / 05 / 06 (NRTT:516-518) sau khi popup đóng; BR-06 ý 4 (NRTT:458) mất quyền một nhóm khác hội thoại đang mở thì "không xử lý ngay"; BR-41 (NRTT:491) kiểm tra quyền xem nhóm trước khi xóa.
- Yêu cầu đã gửi: (a) vẫn hoàn tất, toast kết quả (TOAST-04 / 05 / 06) vẫn hiện sau khi popup đóng; (b) vẫn hoàn tất, chỉ TOAST-01 / TOAST-14, không toast kết quả; (c) bị hủy / bỏ qua khi popup đóng. Nhóm khác nhóm nơi mở: (d) giữ popup tới khi hoàn tất, nhóm mất quyền tính như nhóm bị loại ở bước BR-41; (e) khác.
- Liên quan (không trùng): Q-06 (thời điểm lan truyền quyền — `[TTN6_50]`…`[TTN6_52]` vẫn `Chờ Q-06` phần thời điểm); Q-17 (Đang xử lý + ngắt kết nối / timeout) khác tác nhân; Q-36 (mất QLN + quyền xem **trước** khi click Đồng ý) khác thời điểm.
- Mức: **Không trọng yếu cho thiết kế, bắt buộc có trả lời trước sign-off** (Hồng chốt 2026-12-08) — vế "đóng popup theo BR-04 / BR-06" đã khẳng định ở nhóm A; phần NR không nói chỉ ĐO & GHI. Lưu ý data-integrity: nếu bản build cho (c) mà Zalo vẫn xóa thật thì là lệch dữ liệu ↔ giao diện → xem lại mức khi BA / Dev trả lời.

### Q-42 — Ngắt kết nối trong lúc Đang xử lý của popup Xác nhận xóa: BR-54 hay BR-55?   [Không trọng yếu cho thiết kế (case nhóm B, không `Chờ`) — **BẮT BUỘC có trả lời trước sign-off** (Hồng chốt 2026-12-08, theo đề xuất review đợt 3); gửi BA cùng Q-17 / Đ-23 — mâu thuẫn nội bộ NR — BA + Dev · case `[TTN6_68]`]
- Trích: BR-54 (NRTT:503) "Hủy, icon X, overlay và Esc không đóng popup trong thời gian này" vs BR-55 (NRTT:504) "đóng các popup, trình xem và popover đang mở từ hội thoại đó. Hiển thị popup Cảnh báo ngắt kết nối"; BR-45 (NRTT:495) / TOAST-10 (NRTT:520) chỉ áp khi ngắt kết nối **trước khi gửi**.
- (a) BR-55 thắng: đóng popup Xác nhận xóa ngay + popup Cảnh báo; (b) BR-54 thắng: giữ Đang xử lý tới khi có phản hồi rồi mới đóng + Cảnh báo (toast kết quả theo TOAST-10 hay TOAST-06?).
- Liên quan (không trùng): Q-17 / Đ-23 (ngắt kết nối + nhóm hết điều kiện BR-41 cùng lúc, trước khi gửi) — Q-42 là ngắt kết nối **sau khi đã gửi**; gửi BA cùng Q-17.
- Mức: **Không trọng yếu cho thiết kế, bắt buộc có trả lời trước sign-off** (Hồng chốt 2026-12-08) — tổ hợp thời điểm hẹp, cần Dev giả lập ngắt kết nối giữa chừng (Q-23); ĐO & GHI.

### Q-43 — Ngắt kết nối khi Sidebar Nhóm chung đang mở: Sidebar giữ hay đóng?   [Không trọng yếu (Hồng chốt 2026-12-08) — ĐO & GHI — BA · case `[TTN6_64]`]
- Trích: BR-55 (NRTT:504) chỉ nêu "đóng các popup, trình xem và popover đang mở từ hội thoại đó" — Sidebar không phải popup; §6.4#1 (NRTT:305) chỉ nêu icon quay lại của Sidebar Nhóm chung.
- (a) Sidebar đóng về Sidebar Thông tin hội thoại; (b) Sidebar giữ nguyên, chỉ đóng popup / hiện Cảnh báo; (c) đóng toàn bộ Sidebar.
- Liên quan (không trùng): Q-16 (thao tác khi TK đã ngắt kết nối, dữ liệu Nhóm chung (n) đã đồng bộ) và Q-31 (đóng sidebar bằng icon ẩn / hiện khi đang ở Sidebar Nhóm chung) — gửi BA cùng Q-16, Q-31.
- Mức: **Không trọng yếu** (Hồng chốt 2026-12-08) — popup mở từ Sidebar vẫn đóng đúng chữ BR-55; chỉ trạng thái Sidebar ĐO & GHI.

### Tóm tắt bảng Q (mức: Hồng chốt 2026-11-20)

| Q | Mức (đã chốt) | Tác động | Người trả lời | GA (Hồng chốt 2026-11-20) |
|---|---|---|---|---|
| Q-01 | Không | Không chặn | BA | — |
| **Q-02** | **Trọng yếu** | Chặn viết mọi kỳ vọng tên gợi nhớ, kể cả case chỉ 1 TK (MF-2) — GA-02 không chọn, case liên quan `Chờ Q-02` | BA | ~~GA-02~~ không chọn |
| **Q-03** | **Trọng yếu** | Chặn viết nhóm case kết bạn có / không hộp xác nhận (AC-21, 23, 76[1]…) — GA-03 không chọn | BA | ~~GA-03~~ không chọn |
| **Q-04** | **Trọng yếu** | Chặn viết phần link phụ thuộc Q-04 (chia sẻ bởi user không QLN; xem / sao chép / chia sẻ khi ngắt kết nối) — GA-08 không chọn; security | BA | ~~GA-08~~ không chọn |
| **Q-05** | **Trọng yếu** | Chặn viết phần hình thức / vị trí 403 và "sau 403" — GA-01 không chọn | BA | ~~GA-01~~ không chọn |
| **Q-06** | **Trọng yếu** | Chặn thực thi AC-09, 24, 83, 89; case realtime (AC-06, 07, 08, 87) phần thời điểm `Chờ Q-06` — GA-04 không chọn | Dev + BA | ~~GA-04~~ không chọn |
| Q-07 | Không | Chặn thực thi tổ hợp PCKH | BA + Dev | GA-05 **đã duyệt** |
| Q-08 | Không | Chặn thực thi một phần (AC-28, 29, 31, 78) | Dev + BA | GA-06 **đã duyệt** |
| Q-09 | Không | Chặn viết phần gán AC-17[1] | BA | — |
| Q-10, Q-11 | Không | Không chặn (hồi quy / nhất quán quyền) | BA | — |
| Q-12 | Không | Giả định | BA | GA-07 **đã duyệt** |
| Q-13…Q-20, Q-24, Q-25 | Không | Không chặn — ĐO & GHI / exploratory | BA (Q-17 + Dev; Q-25 + QA lead) | — |
| Q-21, Q-22 | Không | Chặn thực thi (thời điểm đồng bộ; phần API) | Dev | — |
| Q-26, Q-27 (P1 — `[TTN1_88]`, `[TTN1_90]`) | Không (Hồng chốt 2026-11-20) | Không chặn — ĐO & GHI | BA | — |
| ~~Q-28~~ (P3 — `[TTN3_47]`, `[TTN3_46]`, `[TTN3_48]`) | **ĐÓNG — Hồng · 2026-11-20** (chọn (a), căn cứ AC-11[3] NRTT:544) | Không còn chặn — case assert theo (a) | — | — |
| Q-29, Q-30, Q-31 (P3 — Q-29: `[TTN3_77]`, `[TTN3_78]`, `[TTN3_100]`; Q-30: `[TTN3_18]`, `[TTN3_19]`, `[TTN3_87]`; Q-31 chưa có case) | Không (Hồng chốt 2026-11-20) | Không chặn — ĐO & GHI | BA | — |
| Q-32, Q-33 (P2 — Q-32: `[TTN2_73]`; Q-33: `[TTN2_24]`, `[TTN2_31]`, `[TTN2_35]`, `[TTN2_76]`) | Không (Hồng chốt 2026-12-02) | Không chặn — ĐO & GHI; Q-33 là mâu thuẫn NR ↔ G032 | BA | — |
| Q-34, Q-35, Q-36 (P4 — Q-34: `[TTN4_95]`; Q-35: `[TTN4_103]` + Note `[TTN4_29]`, `[TTN4_30]`, `[TTN4_31]`, `[TTN4_79]`; Q-36: `[TTN4_104]`) | Không (Hồng chốt 2026-12-02) | Không chặn — ĐO & GHI | BA | — |
| Q-37, Q-38, Q-39 (P5 — Q-37, Q-38: `[TTN5_97]`; Q-39: `[TTN5_52]`) | Không (Hồng chốt 2026-12-02) | Không chặn — ĐO & GHI | BA | — |
| Q-40, Q-41, Q-42, Q-43 (P6 — Q-40: `[TTN6_56]`, `[TTN6_57]`; Q-41: `[TTN6_66]`, `[TTN6_67]`; Q-42: `[TTN6_68]`; Q-43: `[TTN6_64]`) | Không (Hồng chốt 2026-12-08) — Q-41, Q-42: không trọng yếu cho thiết kế, **bắt buộc có trả lời trước sign-off** | Không chặn viết / thực thi — ĐO & GHI (nhóm B, không `Chờ`); Q-41, Q-42 chặn sign-off; Q-42 là mâu thuẫn BR-54 ↔ BR-55 | BA (Q-41, Q-42 + Dev) | — |
| **Q-23** | **Trọng yếu** | Chặn thực thi nhiều nhóm case | Dev / PO / QA lead | — |

Ưu tiên gửi BA: Q-02, Q-04, Q-05, Q-03, Q-09, Q-01. Ưu tiên Dev: Q-23, Q-06, Q-08, Q-22, Q-21. Không trọng yếu, gửi kèm: Q-33 cùng Q-02; Q-32 cùng Q-09; Q-37 cùng Q-04; Q-35, Q-39 cùng Q-29; Q-40 cùng Q-24; Q-41, Q-42 cùng Q-17 / Đ-23 (+ Dev; phải có trả lời trước sign-off); Q-43 cùng Q-16, Q-31.

## 12. Rủi ro

| # | Rủi ro | Mức | Ứng phó |
|---|---|---|---|
| RK-01 | Lộ hồ sơ cá nhân (SĐT, ngày sinh, ảnh nhật ký) cho user không đủ quyền — qua UI hoặc dữ liệu trả về của popup giới hạn | Cao | Case security nhóm A theo 7.1.1 + kiểm network (Q-22); exploratory chuyển nhanh người được xem (BR-12) |
| RK-02 | Xóa nhầm khách khỏi nhóm thật / gửi trùng / kết quả từng phần sai | Cao | P4 phủ BR-41…BR-45, BR-54; dữ liệu nhóm riêng cho test, quy trình mời lại; Dev giả lập lỗi từng nhóm |
| RK-03 | Mâu thuẫn spec (G032, G012, G033, G003 BR26) → Dev làm theo spec cũ | Cao | Đ-01…Đ-16 gửi BA cùng Q; GA minh bạch |
| RK-04 | Không dựng được "giao diện chưa nhận thay đổi", ngắt kết nối có kiểm soát → nhiều case Blocked | Trung bình–Cao | Q-06, Q-23; case viết đủ, đánh dấu cần công cụ |
| RK-05 | Tài nguyên Zalo thật lớn (12–15 TK, 25–35 nhóm), giới hạn tần suất / chống spam của Zalo khi tạo nhóm, mời, kết bạn | Trung bình–Cao | Q-23 sớm; xếp lịch chạy P4 / kết bạn theo đợt; tái sử dụng nhóm bằng mời lại |
| RK-06 | Flaky do realtime + đồng bộ thành viên nhóm | Trung bình | Không assert theo giây; automation chỉ chọn ca hiển thị tĩnh |
| RK-07 | Spec lớn, nhiều writer song song → trùng / hở phủ | Trung bình | §9 ranh giới + file / mã `TTN<n>` riêng từng phần; reviewer kiểm ma trận BR → case hợp nhất |
| RK-08 | Không có Figma → kỳ vọng hình thức (vị trí chip, màu nhạt, thứ tự) không assert được | Thấp–TB | Q-25; ĐO & GHI |

## 13. Viết được ngay (không chờ BA)

- **P1:** AC-01…04, 18[1] (chưa có tên gợi nhớ → tên Zalo), 19, 28[1][2][4], 29[1]–[3], 30, 32, 77 + bảng 7.1.1 đủ 4 dòng × vai. AC-18[2] (tên gợi nhớ) `Chờ Q-02` (MF-2).
- **P2:** AC-05, 14, 16[1][3], 17[2]–[5], 22, 25, 26, 27, 75, 93; AC-21, 76[1] (phần hộp xác nhận `Chờ Q-03`). AC-20, AC-88 (tên gợi nhớ) `Chờ Q-02` (MF-2). GA-02 / GA-03 không chọn (Hồng 2026-11-20).
- **P3:** AC-11…13, 35…44, 82, 91 (B1b — thuộc P3).
- **P4:** AC-45…47, 49, 51…57, 61, 62 (+ 48, 50, 58, 59, 60, 79, 83, 84 viết đủ, thực thi cần Dev; AC-49[2], 60, 79, 83 thuộc P4 theo B1a).
- **P5:** AC-10, 16[2], 42, 63, 64…70, 72…74 (+ 71[2] cần Dev); phần link phụ thuộc Q-04 (AC-63 chia sẻ bởi user không QLN, AC-80) `Chờ Q-04` — GA-08 không chọn.
- **P6:** AC-06, 07, 08, 87, 09, 24, 89, 92 viết đủ bước / dữ liệu; phần thời điểm lan truyền `Chờ Q-06`, phần hình thức 403 `Chờ Q-05` (GA-04, GA-01 không chọn); AC-09, 24, 89, 92 thực thi cần Dev.
- **Viết bước, Expected `Chờ`:** Q-02 (**mọi** kỳ vọng tên gợi nhớ, kể cả case 1 TK — MF-2, Hồng chốt 2026-11-20; chạm AC-18, 20, 88, AC-78[2] TOAST-11 và phần tên gợi nhớ trong AC-46, 57), Q-03 (AC-23), Q-04 (chia sẻ link bởi user không QLN), Q-05 (sau 403 khi hội thoại đang mở còn quyền), Q-09 (gán ở AC-17[1]).

## 14. Kết quả intake (output block)

```yaml
status: high-risk-confirmed   # Hồng · 2026-11-20 · /qa-orchestrator — tiếp Phase 2–3 ngay (shift-left)
confirmedBy: "Hồng · 2026-11-20 · /qa-orchestrator"
featureId: "NR-THONG-TIN-TK-NHOM-CHUNG"
caseCode: {P1: "TTN1", P2: "TTN2", P3: "TTN3", P4: "TTN4", P5: "TTN5", P6: "TTN6"}   # thay TTNC; file wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P<n>.md
lane: high-risk
flags: [security-test, multi-tenant-isolation, data-integrity, cross-service-e2e, regression-scope, flaky-risk]
hardGatesTriggered: [security-test, multi-tenant-isolation, data-integrity, cross-service-e2e]   # Hồng đã được hỏi 2026-11-20 và giữ cả 4 (multi-tenant = cô lập theo TK Zalo liên kết; data-integrity = xóa / rời nhóm Zalo thật)
testDepth: "Happy/Edge/Error đủ BR-01..BR-55 (52 mã) + 90 AC + 11 TOAST + bảng 7.1.1/7.1.2/7.3 + exploratory + a11y + automation regression (ứng viên) + confirm scope"
recommendedTestTypes: [acceptance, system, e2e, security-test, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-test-case-writing, qa-test-data, qa-e2e-playwright, qa-defect, qa-exit-criteria]
optionalSkills: [qa-api-test]   # chỉ khi Dev cấp contract (Q-22)
traceAxes: "BR-01..BR-55 (52 mã, trục chính) · AC -> BR do QA suy (§2.2) · AC-12/28/31/40/72/77/90 trace theo mục (§6 note, 7.3, 7.2#1, §6.4, UF-08.11, EP-3, 7.2#8)"
numberingGaps: {BR: [BR-13, BR-24, BR-53], AC: [AC-81, AC-85, AC-86], TOAST: [TOAST-03, TOAST-07, TOAST-08, TOAST-12, TOAST-13]}   # Q-01
discrepancies: 23   # Đ-01..Đ-16 với spec hiện hành, Đ-17..Đ-23 nội bộ NR
questions:
  total: 43   # Q-01..Q-25 intake; Q-26..Q-31 đợt 1; Q-32..Q-39 đợt 2 (P2: Q-32, Q-33; P4: Q-34..Q-36; P5: Q-37..Q-39); Q-40..Q-43 đợt 3 (P6)
  pendingLevel: []   # Hồng chốt 2026-12-08: Q-40…Q-43 (Q-41, Q-42 bắt buộc trả lời trước sign-off); Hồng chốt 2026-12-02: Q-32…Q-39 không trọng yếu; Q-26, 27, 29, 30, 31 chốt 2026-11-20
  closed: {Q-28: "Hồng · 2026-11-20 — phương án (a), căn cứ AC-11[3] (NRTT:544)"}
  levelDecidedBy: "Hồng chốt 2026-11-20 — chấp nhận mức đề xuất; 2026-12-02 (Q-32…Q-39); 2026-12-08 (Q-40…Q-43, Q-41 / Q-42 bắt buộc trả lời trước sign-off theo đề xuất review đợt 3)"
  critical: [Q-02, Q-03, Q-04, Q-05, Q-06, Q-23]   # Q-02..05 chặn viết một phần; Q-06, Q-23 chặn thực thi
  nonCritical: [Q-01, Q-07, Q-08, Q-09, Q-10, Q-11, Q-12, Q-13, Q-14, Q-15, Q-16, Q-17, Q-18, Q-19, Q-20, Q-21, Q-22, Q-24, Q-25]
  blockingWrite: [Q-02, Q-03, Q-04, Q-05, Q-09]   # chỉ nhóm case nêu ở §11, không Chờ hàng loạt; case Chờ không tính phủ
  blockingExecution: [Q-06, Q-07, Q-08, Q-21, Q-22, Q-23]
  nonBlocking: [Q-01, Q-10, Q-11, Q-12, Q-13, Q-14, Q-15, Q-16, Q-17, Q-18, Q-19, Q-20, Q-24, Q-25, Q-26, Q-27, Q-29, Q-30, Q-31, Q-32, Q-33, Q-34, Q-35, Q-36, Q-37, Q-38, Q-39, Q-40, Q-41, Q-42, Q-43]   # Q-26, 27, 29, 30, 31: Hồng chốt không trọng yếu 2026-11-20; Q-32…Q-39: Hồng chốt không trọng yếu 2026-12-02; Q-40…Q-43: Hồng chốt không trọng yếu 2026-12-08 — riêng Q-41, Q-42 không chặn viết / thực thi nhưng BẮT BUỘC có trả lời trước sign-off (yaml chưa có khóa mustAnswerBeforeSignOff); Q-28 đã đóng
assumptions:
  approved: [GA-05, GA-06, GA-07]   # Hồng · 2026-11-20
  notSelected: {GA-01: "Chờ Q-05", GA-02: "Chờ Q-02", GA-03: "Chờ Q-03", GA-04: "Chờ Q-06", GA-08: "Chờ Q-04"}   # không áp; case liên quan Chờ theo Q gốc, không tính phủ
sliceExceptions: {B1a: "AC-49[2], AC-60, AC-79, AC-83 -> P4", B1b: "AC-82, AC-91 -> P3"}   # Hồng đồng ý 2026-11-20
testPlan: "wiki/qa/test-plans/TP-NR-THONG-TIN-TK-NHOM-CHUNG.md (bản hiệu lực cho phân nhóm; ID case [TTN<n>_<NN>])"
slices: "Hồng chốt 2026-11-20: plan đủ P1..P6; case theo đợt — đợt 1 P1 (TTN1) + P3 (TTN3), review rồi dừng cho Hồng xem; đợt 2 P2 (TTN2) + P4 (TTN4) + P5 (TTN5); đợt 3 P6 (TTN6). Ước lượng: P1 100-120 · P2 85-100 · P3 85-100 · P4 110-130 · P5 85-100 · P6 55-70 · tổng ~480-580"
crossImpact: "NR-NGUOI-GUI-TEN-FILE Q-03 (tên gợi nhớ theo TK) bị chạm; NR-DA-XEM-TIN-GUI Q-31 trả lời một phần, Q-36/Q-44/Q-45 liên quan; G033 test case :116/:117/:120 có thể mâu thuẫn (Q-04); G034 Q-04 chặn tổ hợp PCKH; CR-001 BR19 (Q-10); CRLS/CRNR/TXAN chỉ hồi quy"
reason: "Popup mới quyết định lộ hồ sơ Zalo (SĐT, ngày sinh, ảnh nhật ký) theo ma trận 7.1.1 và phải đóng khi thu hồi quyền giữa chừng (security-test); dữ liệu và nhóm chung phải tách theo TK Zalo liên kết (multi-tenant-isolation, suy luận); xóa người khỏi nhiều nhóm Zalo thật, không đảo ngược, kết quả từng phần (data-integrity); dữ liệu và thao tác đi qua Zalo bên thứ ba + lan truyền phân quyền realtime (cross-service-e2e); đụng nhiều luồng đã ship (regression-scope) và phụ thuộc thời điểm đồng bộ / đẩy realtime (flaky-risk). 6 flag, 4 hard gate -> high-risk."
nextAction:
  - "high-risk-confirmed (Hồng 2026-11-20) -> parent gọi qa-test-planner (Phase 2) viết plan đủ P1..P6 (TP-NR-THONG-TIN-TK-NHOM-CHUNG.md là bản hiệu lực cho phân nhóm); GA-05/06/07 đã duyệt, GA-01/02/03/04/08 không chọn -> Chờ Q gốc; giữ cả 4 hard gate (Hồng 2026-11-20)"
  - "Phase 3 đợt 1: P1 (NR-THONG-TIN-TK-NHOM-CHUNG-P1.md, TTN1) + P3 (…-P3.md, TTN3) -> qa-reviewer -> DỪNG cho Hồng xem; đợt 2 P2/P4/P5; đợt 3 P6"
  - "Số cuối đợt 1 (sau sửa + đánh lại số, 2026-11-20): P1 103 case [TTN1_01]..[TTN1_103] (6 Chờ Q-02) · P3 100 case [TTN3_01]..[TTN3_100] (1 Chờ Q-06) · tổng 203"
  - "Gửi BA song song: Q-02, Q-04, Q-05, Q-03, Q-09, Q-01 + Đ-01..Đ-23; gửi Dev: Q-23, Q-06, Q-08, Q-22, Q-21"
  - "Case Chờ chỉ ở nhóm nêu trong §11 / §13; case cần công cụ Dev viết đủ, thực thi Blocked tới khi Q-06 / Q-23 có câu trả lời"
```

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-16 | QA (qa-intake-classifier) | Tạo intake cho NR "Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại" (Approved 09/11/2026, 633 dòng). AC-source đủ (90 AC, 52 BR, 11 TOAST); lỗ đánh số ghi Q-01. Trục BR + bảng AC → BR (QA suy), 7 AC trace theo mục. Lane high-risk: 6 flag, 4 hard gate (2 có ghi chú suy luận / đề xuất), gate áp quyết định thường trực 2026-10-30. 23 điểm vênh (16 với G003/G008/G011/G012/G024/G026/G030/G032/G033/CR-001/CRAV, 7 nội bộ), 25 Q (6 trọng yếu), 8 GA đề xuất chưa duyệt, đề xuất 6 slice ~480–580 case, rà chéo wiki (NR-NGUOI-GUI-TEN-FILE Q-03, NR-DA-XEM-TIN-GUI Q-31/36/44/45, G033 case BR04, G034 Q-04, CR-001, CRLS, CRNR). |
| 2026-11-20 | QA (qa-intake-classifier) | Ghi quyết định của Hồng 2026-11-20 (/qa-orchestrator): thêm §0; gate `high-risk-confirmed`, `confirmedBy: Hồng · 2026-11-20 · /qa-orchestrator` (thay lý do quyết định thường trực 30/10); phạm vi plan đủ 6 phần, case theo 3 đợt (P1+P3 → dừng cho Hồng xem → P2+P4+P5 → P6); mã case `TTN1`…`TTN6`, mỗi phần một file `NR-THONG-TIN-TK-NHOM-CHUNG-P<n>.md`, bỏ mã chung `TTNC` và dải giữ chỗ (frontmatter, quy ước, §9, RK-07, §14); mức Q chấp nhận như đề xuất (§11, tóm tắt bảng Q, §14). **Bổ sung cùng ngày (Hồng quyết thêm):** GA-05, GA-06, GA-07 đã duyệt; GA-01, 02, 03, 04, 08 không chọn → case liên quan `Chờ` theo Q gốc (Q-05, Q-02, Q-03, Q-06, Q-04) — sửa §0, §10, §11 (dòng mức + tóm tắt bảng Q), §13, §14; giữ cả 4 hard gate (sửa §3, §14); ngoại lệ ranh giới B1a (AC-49[2], 60, 79, 83 → P4) và B1b (AC-82, 91 → P3) ghi ở §0, §9, §13, §14 — cột Slice §2.2 vốn đã xếp đúng, không sửa; plan `TP-NR-THONG-TIN-TK-NHOM-CHUNG.md` là bản hiệu lực cho phân nhóm, ID `[TTN<n>_<NN>]`. **Bổ sung sau Phase 3 đợt 1:** thêm Q-26, Q-27 (P1, mã tạm Q-P1-01/02) và Q-28…Q-31 (P3, mã tạm Q-P3-01…04) vào §11 + tóm tắt bảng Q, kèm mã case; mức "không trọng yếu" là đề xuất của writer, chờ Hồng chốt; `totalQuestions` và yaml §14 `questions.total` 25 → 31, thêm `pendingLevel`. **Sau review đợt 1 (Hồng quyết):** Q-28 **đóng** (Hồng · 2026-11-20, phương án (a), căn cứ AC-11[3] NRTT:544); Q-26, Q-27, Q-29, Q-30, Q-31 chốt không trọng yếu — sửa §11 (nhãn từng câu + ghi chú nguồn), tóm tắt bảng Q, yaml §14 (`pendingLevel: []`, thêm `closed`, `nonBlocking` bỏ Q-28); quy ước MF-1 (vế có trong BR / mục NR nhưng không có AC → case nhóm A khẳng định đúng chữ NRTT, không xếp nhóm B) ghi đầu §2.3; MF-2 (GA-02 không chọn áp cả case 1 TK — mọi kỳ vọng tên gợi nhớ `Chờ Q-02`) ghi ở §10 GA-02. **Chỉnh tiếp:** câu MF-1 §2.3 bổ sung vế nhóm B (i) phần còn phụ thuộc Q (`Chờ`) hoặc chỉ đo được; §13 P1 / P2 bỏ AC-18[2], AC-20, AC-88 khỏi "viết được ngay", ghi `Chờ Q-02` (AC-18[1] tên Zalo vẫn viết được ngay); dòng "Viết bước, Expected `Chờ`" §13 thêm phạm vi MF-2. **Đánh lại số case sau khi writer sửa đợt 1:** §11 Q-26 → `[TTN1_88]`, Q-27 → `[TTN1_90]`, Q-28 → `[TTN3_47]`, `[TTN3_46]` + thêm `[TTN3_48]` (case mới SF-7 "số nhóm = 0 khi quay lại", nhắc Q-28 đã đóng), Q-29 → `[TTN3_77]`, `[TTN3_78]`, `[TTN3_100]`, Q-30 → `[TTN3_18]`, `[TTN3_19]`, `[TTN3_87]` (cả tiêu đề Q lẫn tóm tắt bảng Q; đã đối chiếu mục câu hỏi file P1 / P3); yaml §14 `nextAction` thêm số cuối đợt 1: P1 103 (6 Chờ Q-02), P3 100 (1 Chờ Q-06), tổng 203. Không đổi lane / flag / Q-01…Q-25 / Đ. |
| 2026-12-01 | QA (qa-test-case-writer, sửa nhỏ) | Sửa theo REVIEW-NR-THONG-TIN-TK-NHOM-CHUNG-DOT1-LOOP1 (SF-L1-3): tiêu đề Q-02 (§11) và dòng Q-02 trong tóm tắt bảng Q đổi "chặn viết case 2 TK / nhiều TK liên quan" → "chặn viết mọi kỳ vọng tên gợi nhớ, kể cả case chỉ 1 TK (MF-2)". Không đổi lane / flag / Q / Đ / GA |
| 2026-12-02 | QA (qa-intake-classifier) | Thêm Q-32…Q-39 phát sinh Phase 3 đợt 2 (số chính thức do orchestrator gán 2026-12-02): P2 — Q-32 (mã tạm Q-P2-01, `[TTN2_73]`), Q-33 (Q-P2-02, mâu thuẫn NR ↔ G032, `[TTN2_24]`, `[TTN2_31]`, `[TTN2_35]`, `[TTN2_76]`); P4 — Q-34, Q-35, Q-36 (Q-P4-01…03; `[TTN4_95]`, `[TTN4_103]`, `[TTN4_104]`); P5 — Q-37, Q-38, Q-39 (Q-P5-01…03; `[TTN5_97]`, `[TTN5_52]`). Đối chiếu từng câu với NRTT (:310, :371, :390, :410, :484, :491, :496-500, :519, :538, :543, :547, :553): đều có căn cứ, không câu nào trùng Q-01…Q-31. Mức "không trọng yếu" cả 8 câu — Hồng chốt 2026-12-02 (/qa-orchestrator). Hồng chốt thêm: ca P4 "popup đang mở, quyền / vai trưởng đổi rồi mới click" giữ nhóm A theo "kiểm tra lại khi click", chỉ phần realtime trước click `Chờ Q-06` (AC-83). Cập nhật frontmatter (`updatedAt`, `totalQuestions` 31 → 39), mục câu hỏi, tóm tắt bảng Q, yaml §14 (`total`, `nonBlocking`). Không đổi gate / lane / flag / GA / Đ / Q-01…Q-31. |
| 2026-12-08 | QA (qa-intake-classifier) | Thêm Q-40…Q-43 phát sinh Phase 3 đợt 3 (P6, số chính thức do orchestrator gán 2026-12-08, mã tạm Q-P6-01…04): Q-40 (đóng tới lớp nào khi mất quyền hội thoại cá nhân lúc popup TK mở từ Danh sách thành viên / Sidebar Thành viên, `[TTN6_56]`, `[TTN6_57]`), Q-41 (yêu cầu xóa đã gửi + toast kết quả khi mất quyền trong lúc Đang xử lý; nhóm khác nhóm nơi mở, `[TTN6_66]`, `[TTN6_67]`), Q-42 (ngắt kết nối trong lúc Đang xử lý — mâu thuẫn BR-54 ↔ BR-55, `[TTN6_68]`), Q-43 (ngắt kết nối khi Sidebar Nhóm chung đang mở, `[TTN6_64]`). Đối chiếu với NRTT (:305, :456, :458, :461, :491, :495, :503, :504, :516-520, :610): đều có căn cứ, không câu nào trùng Q-01…Q-39. Mức "không trọng yếu" — orchestrator xếp tạm 2026-12-08, **chờ Hồng xác nhận**; case liên quan ở nhóm B (ĐO & GHI), không `Chờ`. Cập nhật frontmatter (`updatedAt`, `totalQuestions` 39 → 43), mục câu hỏi, tóm tắt bảng Q (+ dòng ưu tiên gửi kèm), yaml §14 (`total` 39 → 43, `pendingLevel` [Q-40…Q-43], `nonBlocking`). Không đổi gate / lane / flag / GA / Đ / Q-01…Q-39. |
| 2026-12-08 | QA (qa-intake-classifier) | Ghi mức Hồng chốt 2026-12-08 cho Q-40…Q-43: Q-40, Q-43 không trọng yếu; Q-41, Q-42 không trọng yếu cho thiết kế (case nhóm B, không `Chờ`) nhưng **bắt buộc có trả lời trước sign-off** (theo đề xuất review đợt 3), gửi BA cùng Q-17 / Đ-23. Sửa ghi chú đầu đợt 3, tiêu đề + dòng Mức của Q-40…Q-43, dòng tóm tắt bảng Q và dòng gửi kèm, yaml §14 (`pendingLevel: []`, `levelDecidedBy` thêm 2026-12-08, ghi chú cạnh `nonBlocking` — yaml không có khóa mustAnswerBeforeSignOff). Không đổi gate / lane / flag / GA / Đ / Q-01…Q-39. |
