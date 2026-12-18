---
featureId: NR-TIM-NHOM-CHUNG
caseCode: TNCH
title: "[Zalo Chat] Bổ sung tìm kiếm nhóm chung theo tên thành viên"
sourceDoc: "tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung tìm kiếm nhóm chung theo tên thành viên.md (New Request, Requested by MINGI - khách hàng, 09/11/2026, Priority High, Status Approved, ID để trống, BA Nguyễn Thị Phương Thảo; bản v1.0.1 10/12/2026, Outline updatedAt 2026-12-10; đọc đủ dòng 1-143, trích ZTN:<dòng>)"
uiReference: "tailieu/outline-2026-12-17/anh/Z06-tim-nhom-chung.png (popover Chọn tài khoản để tương tác, 1254x1254)"
specDependencies: "tailieu/G017 - Tìm kiếm hợp nhất (2).md · tailieu/G032 - Đổi tên gợi nhớ (1).md (bản hiệu lực) · tailieu/G002 - Chia sẻ tài khoản Zalo cho Staff.md · tailieu/G001-lien-ket-tai-khoan-zalo.md · tailieu/G003 - Chat.md · tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md (NRTT)"
createdBy: QA
createdAt: 2026-12-17
phase: "1 — intake & classification (metadata đồng bộ 18/12 sau Phase 3/8: Hồng xác nhận gate 17/12 → shift-left Phase 2–3; design xong, review loop 0 94 pass — Hồng nhận cách chấm 18/12)"
status: high-risk-pending-confirmation
lane: high-risk
caseFile: "wiki/qa/test-cases/NR-TIM-NHOM-CHUNG.md (file chính: 224 case — nhóm A [TNCH_001]–[TNCH_184] = 184, nhóm B [TNCH_185]–[TNCH_224] = 40; Chờ 23, đều nhóm A; 18/12 thêm [TNCH_181]–[TNCH_184], [TNCH_224] theo quyết định Hồng, nhóm B cũ đổi số +4; part cũ ở _parts-NR-TIM-NHOM-CHUNG/, bảng ID cũ → mới ở ID-MAP.md)"
testPlan: "wiki/qa/test-plans/TP-NR-TIM-NHOM-CHUNG.md (đồng bộ 18/12)"
review: "wiki/qa/reviews/REVIEW-NR-TIM-NHOM-CHUNG.md (loop 0: 94 pass — Hồng nhận cách chấm 18/12, AC chỉ có case Chờ không tính thiếu; MF-1, MF-2, SF-1…SF-5 writer đã vá)"
---

# INTAKE — NR-TIM-NHOM-CHUNG Tìm nhóm chung theo tên thành viên tại ô tìm kiếm danh sách hội thoại

> Phase 1 (qa-intake-classifier), run OUTLINE-1712 (dòng Z06). Brief: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`.
> **Quy ước trích dẫn:** `ZTN:<dòng>` = dòng trong file NR nguồn (Outline xuất ra, dòng 1 là comment nguồn). `G017:` = `G017 - Tìm kiếm hợp nhất (2).md`. `G032:` = `G032 - Đổi tên gợi nhớ (1).md` (bản hiệu lực). `G002:` / `G001:` / `G003:` = file cùng mã trong `tailieu/`. `NRTT:` = NR "Bổ sung xem thông tin tài khoản Zalo, nhóm chung…". `DTNH:` = `wiki/qa/intake/INTAKE-NR-DOI-TEN-NHANH.md`. Tên file tiếng Việt trong `tailieu/` lệch chuẩn Unicode, tra bằng glob.
> **Quy ước project (giống các intake NR trước):** không có FEAT spine, không `.project-config.yml` → config inline theo brief §1 (web desktop, discipline qa, automation chưa cấu hình → chỉ design). Tài liệu là bản duy nhất, thiếu quy tắc = chưa cập nhật (không phải thiếu file). Chỉ đọc phần hiện hành (v1.0.1); phần gạch ngang là bản cũ, không viết case.
> **Lưu ý đọc nguồn:** Outline xuất lẫn bản cũ + bản mới trong cùng ô, có chuỗi `\n` nguyên văn (ZTN:22, :70, :77) — đọc phần sau dấu `\n` / sau `***(v1.0.1)***`. AC-09, AC-22, AC-24 đã sửa theo v1.0.1; AC-36…AC-45 là mới.

## 0. Kết luận phân loại

| Mục | Kết quả |
|---|---|
| status | `high-risk-pending-confirmation` (parent DỪNG ở gate, Hồng xác nhận scope) |
| lane | **high-risk** |
| flags (ngoài `no-ac-source`) | `security-test`, `regression-scope`, `flaky-risk` (3 flag) |
| hard gate châm ngòi | **`security-test`** (v1.0.1 đổi phạm vi xem theo vai trò Admin / nhân sự, kiểm lại quyền lúc mở hội thoại, cần test rò rỉ phạm vi) |
| AC-source | Có: 14 BR + 45 AC Given/When/Then (đủ testable) → không `blocked-no-ac` |
| testDepth | Happy/Edge/Error đủ AC **+ exploratory + a11y + automation regression (chỉ đánh dấu ứng viên, automation chưa cấu hình) + confirm scope với Hồng** |
| recommendedTestTypes | acceptance, system, e2e, regression, exploratory, a11y, perf-smoke (smoke, chưa có ngưỡng) |
| suggestedSkills | qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test (phạm vi quyền ở API), qa-test-data, qa-defect, qa-exit-criteria |
| Ước số case | ~320 (khoảng 290-350), chia 6 part (trần ~55 case/part) |

## 1. Nguồn và AC-source (B1)

- **AC-source = chính NR**: mục 5 Business Rules BR-01…BR-14 (ZTN:74-87) + mục 6 Acceptance Criteria AC-01…AC-45 (ZTN:93-137), có Given/When/Then, nhiều AC chia `[1][2]`. Bổ trợ: mục 2 Scope (ZTN:19-31), mục 3 Định nghĩa (ZTN:35-42), mục 4 UI + ảnh (ZTN:46-66). Đủ để suy kỳ vọng. **Không `blocked-no-ac`.**
- Phạm vi: web desktop (Gopany CRM Zalo Chat), thanh tìm kiếm trong danh sách hội thoại, mục **Liên hệ**; popover **Chọn tài khoản để tương tác**.
- **Out of scope (ZTN:28-31) → chỉ viết case phủ định, không viết case chức năng:**
  - OOS-01: tìm nhóm chung theo tên Zalo gốc của thành viên đã có tên gợi nhớ trên nguồn đó (khớp G032 BR12 :146, OOS06 :365).
  - OOS-02: tìm nhóm chung theo số điện thoại của thành viên.
  - OOS-03: danh sách Nhóm chung trong popup thông tin tài khoản, danh bạ nhóm, khu vực quản lý nhóm.
  - OOS-04: gộp dữ liệu hội thoại, lịch sử tin nhắn, phân công của các nguồn.
- Giữ nguyên (ZTN:24) → hồi quy: tìm liên hệ cá nhân theo từng TK Zalo, tra cứu SĐT, mục Hội thoại, Tin nhắn, quyền xem, quy tắc phân công, luồng mở hội thoại, ngắt kết nối, cách rút gọn chip nguồn.

## 2. Trục truy vết

### 2.1 Bảng ánh xạ mã ↔ dòng nguồn

Tài liệu đã đánh mã BR-01…BR-14 và AC-01…AC-45 → **dùng nguyên mã**. Các quy tắc không có mã được intake gán thêm **BR-15…BR-19** (planner/writer dùng đúng mã này).

| Mã | Nội dung rút gọn | Dòng | Ghi chú |
|---|---|---|---|
| BR-01 | Chuẩn hóa từ khóa (trim, gộp khoảng trắng giữa từ, từ 2 ký tự, đủ/một phần tên, không phân biệt hoa-thường/dấu) | ZTN:74 | |
| BR-02 | Tìm theo tên đang hiển thị trên từng nguồn (có tên gợi nhớ → chỉ tên gợi nhớ; chưa có → tên Zalo gốc); nhãn Thành viên = tên khớp | ZTN:75 | |
| BR-03 | Điều kiện trả về: nhóm có trên Gopany, chưa giải tán, nguồn và người khớp đều còn là thành viên, người khớp khác chính nguồn; Admin: nhóm thuộc TK liên kết workspace (không cần phân công); nhân sự: đã phân công cho mình + còn quyền xem | ZTN:76 | Sửa v1.0.1 |
| BR-04 | Phạm vi theo vai trò; lọc từng nguồn trước khi gộp; nguồn không khớp tên không vào dòng kể cả Admin xem được | ZTN:77 | Sửa v1.0.1 |
| BR-05 | Tìm trên dữ liệu thành viên đã lưu, không gọi Hub mỗi lần gõ; lần sau dùng tên/trạng thái mới nhất; nguồn ngắt kết nối vẫn xét | ZTN:78 | Sửa v1.0.1 |
| BR-06 | Gộp khi cùng nhóm Zalo + cùng tên hiển thị đầy đủ của thành viên; chưa xác nhận → tách; mỗi nguồn 1 lần trên dòng gộp | ZTN:79 | |
| BR-07 | Dòng nhóm: avatar, tên nhóm, nhãn `Thành viên: {Tên}`; tên/ảnh nhóm lấy từ nguồn đứng đầu; tối đa 2 chip theo thứ tự liên kết, từ nguồn thứ 3 hiện `+N` | ZTN:80 (+ Note ZTN:46) | |
| BR-08 | Vị trí/số lượng/sắp xếp: nhóm sau liên hệ cá nhân; Hội thoại, Tin nhắn giữ nguyên; nhân sự theo nguồn đầu; Admin: ưu tiên nhóm Admin phụ trách rồi tin mới nhất, áp dụng trước khi lấy 10 dòng và cho Xem tất cả; dòng gộp thuộc phần ưu tiên khi ≥1 nguồn trong dòng phân công cho Admin, thời điểm = tin mới nhất các nguồn trong dòng; chưa có tin xếp sau; tổng Liên hệ = cá nhân + nhóm sau gộp | ZTN:81 | Sửa v1.0.1 |
| BR-09 | Xem trước Liên hệ tối đa 10 dòng (cá nhân trước, nhóm sau); >10 hiện Xem tất cả | ZTN:82 | |
| BR-10 | Nhãn Thành viên và tên nguồn trong popover tối đa 20 ký tự (không tính tiền tố, không tính `…`); tìm theo tên đầy đủ | ZTN:83 | |
| BR-11 | Kiểm tra lại vai trò + quyền xem lúc mở hội thoại (Admin mở được kể cả chưa phân công; nhân sự phải còn phân công + quyền; mất quyền → không mở, không tự chuyển nguồn); mở không tự tạo/đổi phân công; ngắt kết nối vẫn xem lịch sử | ZTN:84 | Sửa v1.0.1 |
| BR-12 | Popover: ô tìm trống, đủ nguồn theo thứ tự liên kết, SĐT dưới tên khi có, vùng nhìn tối đa 5 dòng, >5 có scrollbar, ≤5 không, tiêu đề + ô tìm fixed | ZTN:85 | |
| BR-13 | Tìm nguồn trong popover: trim, từ 2 ký tự, lọc ngay không cần Enter; tên: toàn bộ/một phần liên tiếp, không phân biệt hoa-thường/dấu, tìm cả phần bị ẩn bởi `…`; SĐT: đoạn liên tiếp, giữ nguyên khoảng trắng/phân cách, không quy đổi 0 ↔ mã quốc gia; khớp ≥1 trường hiện 1 lần; thiếu SĐT vẫn tìm theo tên; không loại theo trạng thái; giữ thứ tự liên kết | ZTN:86 | |
| BR-14 | Trạng thái popover: từ khóa trống → full list; 1 ký tự → "Nhập từ 2 ký tự để tìm kiếm"; không khớp → "Không tìm thấy tài khoản"; đổi từ khóa → về đầu danh sách; còn 1 kết quả → giữ popover mở, chờ click | ZTN:87 | |
| BR-15 | Thứ tự xử lý: so khớp tên từng nguồn → lọc điều kiện nhóm + phạm vi theo vai trò → gộp → sắp xếp toàn bộ → đếm + hiển thị xem trước / Xem tất cả | ZTN:70 | **Intake gán** (không có mã) |
| BR-16 | Định nghĩa Admin (vai trò Admin workspace, khác trưởng nhóm Zalo) / nhân sự (không phải Admin); quy tắc tìm tên, dữ liệu, gộp, hiển thị, chọn nguồn dùng chung hai vai trò; phạm vi tìm, mở, thứ tự theo vai trò | ZTN:22, :39-42 | **Intake gán** |
| BR-17 | Hành vi mở hội thoại: 1 nguồn → mở trực tiếp; ≥2 nguồn → popover; nguồn ngắt kết nối vẫn mở xem lịch sử, cảnh báo mất kết nối, vô hiệu ô soạn tin | ZTN:64-66 | **Intake gán** |
| BR-18 | UI popover (bảng 4.1): tiêu đề, placeholder "Tìm kiếm tài khoản", avatar + tên (một dòng, cùng cỡ chữ, ≤20 ký tự) + SĐT + chấm xanh/đỏ, không nhãn chữ, không tooltip khi hover | ZTN:54-60, ảnh Z06 | **Intake gán** |
| BR-19 | Giữ nguyên hành vi hiện tại ngoài phạm vi: liên hệ cá nhân theo từng TK, tra cứu SĐT, Hội thoại, Tin nhắn, quyền xem, phân công, luồng mở, ngắt kết nối, rút gọn chip | ZTN:24 | **Intake gán** |
| AC-01…AC-45 | Xem bảng 2.2 | ZTN:93-137 (AC-n tại dòng 92+n) | |

### 2.2 Phủ BR ← AC

| BR | AC phủ | Ghi chú |
|---|---|---|
| BR-01 | AC-01, 02, 15, 25 | |
| BR-02 | AC-03, 34 (+ OOS-01 qua AC-34[2]) | |
| BR-03 | AC-04, 05, 06, 07, 09, 36, 43 | |
| BR-04 | AC-08, 09, 25, 36, 37 | |
| BR-05 | AC-06, 07, 18-21, 45 | Vế "không gọi Hub mỗi lần gõ" **không có AC** |
| BR-06 | AC-08, 10, 11, 12, 37 | |
| BR-07 | AC-10, 15, 16, 34 | |
| BR-08 | AC-13, 16, 24, 38, 39, 40, 44 | |
| BR-09 | AC-13, 14, 38 | |
| BR-10 | AC-15 | |
| BR-11 | AC-18, 22, 36, 41, 42, 45 | |
| BR-12 | AC-10, 16, 17, 37 | |
| BR-13 | AC-29, 30, 32, 33, 35 | |
| BR-14 | AC-31, 32 | Vế "đổi từ khóa → danh sách về đầu" **không có AC** |
| BR-15 | AC-08, 38, 40 | |
| BR-16 | AC-36…AC-42 | |
| BR-17 | AC-18, 19, 20, 21, 45 | |
| BR-18 | AC-16, 17, 29-33 | Tooltip không hiện / không nhãn chữ **không có AC** |
| BR-19 | AC-23, 27 | |
| (không BR) | AC-28 (đổi từ khóa khi kết quả cũ đang tải) | Quy tắc ngầm; case nhóm A trace AC-28 |

**Độ phủ:** 19/19 BR có ≥1 AC, trừ các vế ghi chú. Theo quy tắc Hồng chốt 20/11, các vế BR không có AC (BR-05 không gọi Hub, BR-14 về đầu, BR-18 tooltip/nhãn) → **nhóm A**, Expected khẳng định đúng chữ NR; riêng "không gọi Hub" chỉ đo được qua network log → nhóm B, ghi Note "xác nhận Dev".

### 2.3 Đối chiếu ảnh Z06

| Phần tử ảnh | Khớp spec? |
|---|---|
| Tiêu đề "Chọn tài khoản để tương tác", ô "Tìm kiếm tài khoản" | Khớp ZTN:54-55 |
| Dòng: avatar, tên, SĐT dưới tên, chấm xanh (3 dòng đầu) / đỏ (2 dòng cuối) ở bên phải | Khớp ZTN:57-60 |
| Tên dòng 1 "Trần Gia Linh Mai Vy…" (đúng 20 ký tự trước `…`) | Khớp BR-10 / ZTN:59 |
| Scrollbar bên phải, 5 dòng nhìn thấy | Khớp BR-12 (minh hoạ trường hợp >5 nguồn) |
| SĐT dạng `+84 000 000 001` (mã quốc gia + khoảng trắng) | **Lệch ngữ cảnh với AC-35** (số lưu "bắt đầu bằng 0") → Q-08 |
| Không có nút đóng (X) | Spec không nói cách đóng popover → Q-14 |

## 3. Risk assessment (B2-B4)

| Flag QA | Có? | Căn cứ |
|---|---|---|
| `security-test` | **Có (hard gate)** | Phạm vi xem theo vai trò: Admin xem mọi nhóm của TK liên kết workspace; nhân sự chỉ nhóm được phân công + còn quyền; quyền phân công / quyền xem chưa gán không mở rộng (ZTN:77); kiểm lại vai trò lúc mở (ZTN:84; AC-22, 41, 42). Sai = rò rỉ nhóm / mở hội thoại ngoài quyền. Cần test rò rỉ cả qua API |
| `regression-scope` | Có | Đụng ô tìm kiếm hợp nhất đã ship (G017): mục Liên hệ, Hội thoại, Tin nhắn, tra cứu SĐT, mở hội thoại, ngắt kết nối (ZTN:24; AC-23, 27) |
| `flaky-risk` | Có | Gõ liên tục + response về muộn (AC-28), lọc theo thời điểm tin nhắn mới nhất + thứ tự khi trùng (AC-38, 44), đổi quyền / vai trò / trạng thái kết nối giữa lúc popover đang mở (AC-21, 41, 42) |
| `data-integrity` | Không | Chỉ đọc / tìm kiếm; không tính tiền / tồn kho / migration; "không tự tạo / đổi phân công" (ZTN:84) kiểm bằng case phủ định |
| `cross-service-e2e` | Không | Tìm trên dữ liệu đã lưu tại Gopany, không gọi Hub mỗi lần gõ (ZTN:78); không có contract nhiều bên |
| `multi-tenant-isolation` | Không tính flag | Admin giới hạn "workspace đang thao tác" (ZTN:39, :76-77) → thêm 1-2 case workspace khác không lọt vào kết quả (nhóm A, trace BR-03/BR-04, nằm trong bộ security). Không coi cô lập tenant là điều kiện đúng-sai chính của feature |
| `no-ac-source` | Không | Đủ AC |

Số flag = 3, **hard gate = 1** (`security-test`) → **high-risk** (bảng B3 dòng "bất kỳ + có ≥1 hard gate"). Không có FEAT claim để so mâu thuẫn.

## 4. Câu hỏi cần BA (Q) — 16 câu, **3 chặn một nhóm case**, 0 chặn toàn cục

Chặn = case phụ thuộc viết đủ bước, Expected ghi `Chờ Q-nn`, Note "KHÔNG tính phủ". Không chặn = dùng GA ở mục 5.

| Q | Câu hỏi | Chặn? | Dòng / căn cứ |
|---|---|---|---|
| Q-04 | **Cache kết quả 30 giây:** G017 BR22 ghi nhớ kết quả tìm kiếm nội bộ 30 giây khi gõ lại cùng từ khóa (G017:301; tách theo user G017:302). NR BR-05 / AC-06 / AC-07 / AC-41 / AC-42 nói "tìm lại / lần tìm tiếp theo" dùng dữ liệu mới nhất (ZTN:78, :98-99, :133-134). Cache 30 giây có áp cho dòng nhóm chung không? Nếu có thì các AC "tìm lại cùng từ khóa" ngay sau thay đổi sẽ thấy kết quả cũ | **Chặn** nhóm case "tìm lại cùng từ khóa trong ≤30 giây" (AC-06, 07, 41, 42 vế "lần tìm tiếp theo") → `Chờ Q-04` | ZTN:78 vs G017:301 |
| Q-05 | **"Chưa xác nhận được cùng nhóm Zalo" (BR-06, AC-11):** dựa trên khóa nào (group id Zalo, hay tên + ảnh)? QA dựng dữ liệu "hai hội thoại cùng tên, ảnh, tên thành viên nhưng chưa xác nhận cùng nhóm" bằng cách nào? | **Chặn** AC-11 (cách dựng dữ liệu) → `Chờ Q-05` | ZTN:79, :103 |
| Q-06 | **Cách rút gọn chip tài khoản nguồn "hiện tại"** (ZTN:24 "giữ nguyên cách rút gọn chip"): không có quy tắc này trong `tailieu/` hay Outline run này (grep `chip` chỉ ra chính NR này; G036 chỉ có `+N ghim`). Ngưỡng ký tự / ellipsis / tooltip của chip là gì? | **Chặn** case "chip tên nguồn dài" → `Chờ Q-06`. Phần "tối đa 2 chip + `+N`" (BR-07) đã rõ, không chặn | ZTN:24, :46, :80 |
| Q-01 | Admin có gồm **Owner** của workspace không? NR định nghĩa Admin = "user có vai trò Admin của workspace" (ZTN:39); G017 phân "Admin/Owner" (G017:44, :396) | Không (GA-01) | |
| Q-02 | **Xem trước 10 dòng so với 5 dòng:** G017 BR05 mỗi nhóm kết quả tối đa 5 dòng + Xem tất cả (G017:276); NR BR-09 mục Liên hệ tối đa 10 dòng (ZTN:82). 10 dòng áp dụng cho mọi lần tìm ở Liên hệ (kể cả không có nhóm chung) hay chỉ khi có nhóm chung? Mục Hội thoại, Tin nhắn còn 5? | Không (GA-02) | ZTN:82 vs G017:276 |
| Q-03 | **Xem tất cả:** G017 mở màn riêng có phân trang giữ nguyên từ khóa (G017:472); NR AC-13 / AC-38 nói "Xem tất cả hiển thị đủ N dòng, giữ cùng thứ tự". Có phân trang không (đủ N dòng cùng lúc hay theo trang)? | Không (GA-03) | ZTN:105, :130 |
| Q-07 | Một nhóm (cùng nguồn) có **nhiều thành viên cùng khớp từ khóa** (tên khác nhau): mỗi tên một dòng hay một dòng chung? Hai thành viên khác nhau trùng tên hiển thị trong cùng nhóm thì sao? NR chỉ nêu khác tên khác nguồn (AC-12) | Không (GA-04) | ZTN:79, :104 |
| Q-08 | **Định dạng lưu SĐT:** AC-35 nói số lưu "bắt đầu bằng số 0" (ZTN:127); ảnh Z06 hiển thị `+84 000 000 001` (có mã quốc gia và khoảng trắng). Định dạng chuẩn lưu và hiển thị là gì? Quy tắc "không quy đổi 0 ↔ mã quốc gia" (BR-13) áp dụng lên dạng nào? | Không (GA-05) | ZTN:86, :127, ảnh |
| Q-09 | **Tên gợi nhớ của thành viên chưa có hội thoại cá nhân** (AC-04): G032 chỉ cho đặt tên gợi nhớ tại hội thoại cá nhân (G032:35 phụ thuộc G011, OOS10 :274 bản cũ). Thành viên chưa nhắn / chưa kết bạn có thể có tên gợi nhớ không (vd đồng bộ từ Zalo)? Ảnh hưởng case BR-02 cho thành viên chỉ có trong nhóm | Không (GA-06) | ZTN:75, :96 |
| Q-10 | Khi mở hội thoại bị chặn do mất quyền / đổi vai trò (BR-11, AC-22, 41, 42): có toast / thông báo lỗi không, nội dung gì, hay chỉ không mở? Tham chiếu quy ước NRTT (toast + 403) | Không (GA-07) | ZTN:84, :114, :133-134 |
| Q-11 | **"Thời điểm tin nhắn gần nhất"** (BR-08): tính tin gửi + nhận, có tính tin hệ thống / tin thu hồi không? "Thứ tự hội thoại hiện tại" (tie-break) chính xác là thứ tự nào của danh sách hội thoại? | Không (GA-08) | ZTN:81 |
| Q-12 | Từ khóa **9-12 chữ số** (G017 BR02 coi là SĐT, G017:273) có còn tìm nhóm chung theo tên thành viên không? Từ khóa 2-8 chữ số (tên thành viên có số)? | Không (GA-09) | ZTN:29, :115 vs G017:273 |
| Q-13 | Chuẩn hóa tiếng Việt: `đ`/`Đ` có tính "không phân biệt dấu" (đ = d)? Tổ hợp Unicode (NFC / NFD)? Ký tự đặc biệt, emoji trong tên thành viên / tên nguồn tính mấy ký tự cho giới hạn 20 | Không (GA-10) | ZTN:74, :83, :86 |
| Q-14 | Popover: cách đóng (click ngoài, Esc, nút X vì ảnh không có)? Bàn phím / focus (a11y)? Chấm trạng thái có cập nhật realtime khi popover đang mở (AC-21 chỉ nói kết quả click)? | Không (GA-11) | ZTN:54-60, :113 |
| Q-15 | NFR: debounce khi gõ, số nhóm / thành viên lớn, thời gian phản hồi tối đa. Không có ngưỡng | Không (perf-smoke không ngưỡng, ghi nhận quan sát) | |
| Q-16 | AC-02[1] "không hiển thị kết quả tìm kiếm" khi 1 ký tự; G017 E01 vẫn hiện gợi ý mờ "Nhập từ 2 ký tự để tìm kiếm" (G017:232). Hai điều này cùng đúng (không kết quả + gợi ý mờ) đúng không? | Không (GA-12) | ZTN:94 vs G017:232 |

## 5. Giả định đề xuất (GA) — chờ Hồng duyệt ở gate

| GA | Giả định | Dùng cho |
|---|---|---|
| GA-01 | Owner workspace được coi là Admin (cùng quyền như Admin) | Q-01; case Admin |
| GA-02 | Xem trước 10 dòng áp dụng cho mọi lần tìm ở mục Liên hệ; Hội thoại, Tin nhắn giữ 5 dòng (hành vi hiện tại, ZTN:83 "giữ điều kiện... hiện tại") | Q-02; AC-13, 14 |
| GA-03 | Xem tất cả dùng cơ chế hiện tại của G017 (màn riêng, giữ từ khóa); NR bổ sung: toàn bộ kết quả Liên hệ, thứ tự BR-08. Case kiểm "đủ N dòng và đúng thứ tự", không kiểm chi tiết phân trang | Q-03 |
| GA-04 | Cùng nhóm có N thành viên khác tên cùng khớp → N dòng riêng (suy từ BR-06 "hai tên khác nhau không gộp"); hai thành viên khác người trùng tên đầy đủ trong cùng nhóm → coi như một tên (gộp theo tên) — chỉ 1 case nhóm B | Q-07 |
| GA-05 | Case SĐT dùng dữ liệu đúng chữ AC-35 (số lưu bắt đầu 0, liền nhau); ảnh Z06 chỉ minh hoạ bố cục, không lấy làm dữ liệu | Q-08 |
| GA-06 | Thành viên chưa có hội thoại cá nhân thì không có tên gợi nhớ → tìm theo tên Zalo gốc (AC-04); tên gợi nhớ chỉ dựng ở hội thoại cá nhân đã có | Q-09 |
| GA-07 | Mở bị chặn: Expected chỉ khẳng định "không mở hội thoại, không tự chuyển nguồn" (đúng chữ ZTN:114, :134); nội dung toast không kiểm, không đánh `Chờ` | Q-10 |
| GA-08 | Thời điểm sắp xếp = thời điểm tin nhắn mới nhất đang dùng để xếp danh sách hội thoại; tie-break = thứ tự hội thoại hiện đang thấy trên danh sách. Dữ liệu test dùng tin thường (gửi / nhận), không dùng tin hệ thống | Q-11; AC-38, 39, 40, 44 |
| GA-09 | Từ khóa 9-12 chữ số = tra cứu SĐT (G017 BR02) → không thêm dòng nhóm chung (khớp OOS-02, AC-23); từ khóa 2-8 chữ số vẫn tìm theo tên thành viên | Q-12 |
| GA-10 | `đ` = `d` khi không phân biệt dấu; chuỗi nhập dựng sẵn (NFC); mỗi ký tự có dấu / emoji đơn = 1 ký tự (BR-10 đã nêu chữ có dấu = 1). Emoji ghép không kiểm | Q-13 |
| GA-11 | Popover đóng bằng click ngoài và Esc; trạng thái chấm cập nhật khi mở lại popover, không bắt buộc realtime. Phần phím tắt / focus ghi nhóm B, đo quan sát | Q-14; a11y |
| GA-12 | "Không hiển thị kết quả" = không có mục kết quả; gợi ý mờ G017 E01 vẫn có và không mâu thuẫn | Q-16; AC-02[1] |

Không có Q chặn toàn cục → không đánh `Chờ` hàng loạt. Case `Chờ` chỉ cho Q-04, Q-05, Q-06 (ước ~14-20 case).

## 6. Ảnh hưởng chéo (rà chéo brief §3)

Đã grep `tailieu/` + `wiki/qa/test-cases/` (trừ danh sách cấm brief §5), đối chiếu intake các feature liên quan.

| # | Tài liệu / case | Quan hệ | Hành động |
|---|---|---|---|
| 1 | `tailieu/G017 - Tìm kiếm hợp nhất (2).md:301-302` (BR22 cache 30 giây, BR23 tách theo user) | **Xung đột tiềm ẩn** với BR-05 + AC-06/07/41/42 (dữ liệu mới nhất ngay lần tìm sau) | Q-04 (chặn nhóm case) |
| 2 | `G017:276` (BR05 mỗi nhóm ≤5 dòng + Xem tất cả), `:101`, `:365`, `:469-472` | **Lệch số lượng** với BR-09 / AC-13 / AC-14 (Liên hệ 10 dòng) | Q-02, Q-03, GA-02, GA-03 |
| 3 | `G017:274` (BR03: Staff tìm trong hội thoại gán cho mình **cộng** hội thoại chưa gán nếu có quyền "Hiển thị cuộc hội thoại chưa gắn nhân sự"; Admin/Owner toàn workspace) và `G002:52-58`, `:138` (BR04) | NR BR-04 cố ý **hẹp hơn** ở nhóm chung: quyền chưa gán không mở rộng (ZTN:77, AC-09[2] ZTN:101); mục Hội thoại giữ rộng như cũ. Không phải mâu thuẫn, nhưng case phải đặt cùng một nhân sự thấy hội thoại nhóm chưa gán ở **Hội thoại** nhưng không thấy ở **Liên hệ** | Case đối chiếu (nhóm A, trace BR-04, BR-19, AC-09, AC-27) |
| 4 | `G017:273` (BR02: 9-12 chữ số = SĐT, so 9 số cuối) | Giao nhau với từ khóa số; OOS-02 (không tìm nhóm chung theo SĐT thành viên) | Q-12, GA-09 |
| 5 | `G017:286` (BR15 không dấu), `:232` (E01 gợi ý 1 ký tự), `:272` (BR01 ≥2 ký tự) | Khớp BR-01 / AC-02; E01 vs "không hiển thị kết quả" | Q-16, GA-12 |
| 6 | `G017:44`, `:396` (Admin/Owner) | NR chỉ nêu Admin | Q-01, GA-01 |
| 7 | `tailieu/G032 - Đổi tên gợi nhớ (1).md:146` (BR12 chỉ khớp tên đang hiển thị), `:365` (OOS06) | **Khớp** BR-02 + OOS-01 (ZTN:28, :75) | Case nhóm A trace BR-02/OOS-01 (AC-34); không lật |
| 8 | `G032:35` + tên gợi nhớ đặt ở hội thoại cá nhân (G011 là điểm vào) | Thành viên chưa có hội thoại cá nhân có tên gợi nhớ? | Q-09, GA-06 |
| 9 | `wiki/qa/intake/INTAKE-NR-DOI-TEN-NHANH.md:61` (DTNH AC-05: đổi tên nhóm cập nhật danh sách hội thoại và nơi liên quan) + `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md` | Tên nhóm trên dòng nhóm chung lấy từ hội thoại nguồn đứng đầu (BR-07); sau đổi tên nhóm, lần tìm kế tiếp phải thấy tên mới. Case DTNH hiện có **không ảnh hưởng**, không cần sửa | 1 case chéo nhóm B (BR-07 + DTNH) |
| 10 | `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG.md` (cụm P3-TAB "tab + tìm kiếm" dòng 46; BR-26 / BR-27 Nhóm chung, NRTT:476-477 theo `INTAKE-NR-THONG-TIN-TK-NHOM-CHUNG.md:97-98`) | Ô tìm kiếm trong popup Nhóm chung là **chức năng khác**, không trùng ô tìm kiếm danh sách hội thoại. NR giữ nguyên phạm vi popup Nhóm chung (ZTN:77) → case NRTT **không bị ảnh hưởng**. Điểm cần lưu ý: định nghĩa Nhóm chung của NRTT (chưa giải tán, cả hai là thành viên, có hội thoại, user có quyền) tương đồng BR-03 nhưng phạm vi quyền khác (Admin không bị giới hạn phân công ở NR này) | Không sửa; 1 case hồi quy nhóm B "popup Nhóm chung giữ nguyên" |
| 11 | `tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung vai trò phó nhóm.md:38, :40, :193` (Z07: tab Nhóm của tôi, popup Nhóm chung, Sidebar Nhóm chung) | Z07 đổi popup / Sidebar Nhóm chung, không đổi tìm kiếm danh sách hội thoại; "Admin" ở NR này là vai trò workspace, khác trưởng / phó nhóm Zalo (ZTN:39) | Case ghi rõ Admin = workspace; không viết case phó nhóm ở đây |
| 12 | `tailieu/G001-lien-ket-tai-khoan-zalo.md:137-140` (BR01-03 Ngắt kết nối), `tailieu/G003 - Chat.md` (ngắt kết nối vẫn xem lịch sử, theo `INTAKE-NR-DOI-TEN-NHANH.md:42`) | Khớp "theo hành vi hiện tại" (ZTN:66, :110-113): cảnh báo mất kết nối, vô hiệu ô soạn tin | Case trace BR-17, ghi G001 / G003 ở Note |
| 13 | Quy tắc chip nguồn "hiện tại" | Không có spec nào (xem Q-06) | Q-06 |
| 14 | `wiki/qa/test-cases/` (grep `chip tài khoản`) | Không có case nào hiện có phủ chip tài khoản nguồn hay popover Chọn tài khoản | Không ảnh hưởng case cũ |

Kết luận rà chéo: **không có case hiện có cần sửa**. Hai điểm vênh spec cần BA (G017 cache 30 giây; G017 5 dòng so với NR 10 dòng) và một khoảng trống spec (chip rút gọn).

## 7. Ước lượng case và chia part

Cơ sở: 45 AC (nhiều AC chia [1][2], thêm biến thể Admin / nhân sự × số nguồn × trạng thái kết nối), 19 BR, ma trận vai trò × phạm vi, bảo mật phạm vi, hồi quy, phủ định OOS, a11y. Tham chiếu feature cùng cỡ: DTNH 8 AC → 231 case; NRTT 579 case. Ước **~320 case** (khoảng 290-350), nhóm A chiếm đa số, nhóm B ~12-15%. Trần ~55 case/part → **6 part**:

| Part | Chủ đề | AC / BR chính | Ước case |
|---|---|---|---|
| P1 | Tìm theo tên: chuẩn hóa, một phần / đầy đủ, tên gợi nhớ, thành viên chưa nhắn, rời nhóm, đổi tên, đổi từ khóa khi đang tải, hồi quy Liên hệ / Hội thoại / Tin nhắn / SĐT, phủ định OOS | BR-01, 02, 05, 19; AC-01, 02, 04, 06, 07, 23, 25, 26, 27, 28, 34 | ~55 |
| P2 | Điều kiện nhóm + phạm vi nhân sự + gộp kết quả | BR-03, 04, 06, 15; AC-03, 05, 08, 09, 10, 11, 12 | ~55 |
| P3 | Admin (v1.0.1): phạm vi, mở không phân công, bảo mật rò rỉ (cả API), vai trò đổi giữa chừng, workspace khác | BR-03, 04, 11, 16; AC-36, 37, 41, 42, 43, 45 | ~55 |
| P4 | Hiển thị dòng nhóm, vị trí, sắp xếp (nhân sự + Admin), xem trước 10 / Xem tất cả, tên dài 20 ký tự | BR-07, 08, 09, 10; AC-13, 14, 15, 16, 24, 38, 39, 40, 44 | ~55 |
| P5 | Mở hội thoại và popover: 1 nguồn / ≥2 nguồn, ngắt kết nối, kiểm lại quyền lúc mở, trạng thái kết nối đổi, chip +N, thứ tự liên kết | BR-11, 12, 17; AC-16-22 | ~55 |
| P6 | Popover tìm tài khoản nguồn: tên, SĐT, ngưỡng, không kết quả, về đầu, còn 1 kết quả, không SĐT, 0 đầu; a11y, exploratory, perf-smoke | BR-12, 13, 14, 18; AC-17, 29-33, 35 | ~50 |

Case `Chờ`: Q-04 (~8-10 ở P2/P3/P4), Q-05 (~3-4 ở P2), Q-06 (~3-5 ở P4/P5/P6).

## 8. Dữ liệu test cần chuẩn bị (gợi ý cho planner)

- Workspace có ≥1 Admin và ≥2 nhân sự; ≥3 TK Zalo liên kết (hoạt động + ngắt kết nối), thứ tự liên kết xác định, một TK đã ngắt kết nối nằm trước TK hoạt động (AC-16).
- Nhóm Zalo: cùng nhóm có hội thoại trên 2-3 nguồn; nhóm đã giải tán; nguồn đã rời; người khớp đã rời; nhóm chưa có hội thoại trên Gopany; tên chính nguồn trùng từ khóa (AC-05).
- Thành viên: có / chưa có tên gợi nhớ theo từng nguồn; tên nhiều từ, có dấu, đúng 20 và >20 ký tự; tên đổi sau khi lưu.
- Phân công: phân công cho nhân sự, cho Admin, cho người khác, chưa phân công; nhân sự có quyền "Hiển thị cuộc hội thoại chưa gắn nhân sự" và quyền phân công.
- Danh sách >10 dòng Liên hệ (12 cá nhân + 3 nhóm; 7 + 5; 7 + 3; 2 + 12 cho Admin).
- Popover: nguồn 2, 3, 5, >5 (≥6, tới 22 như ảnh); SĐT đủ dạng; tài khoản chưa có SĐT; tên nguồn >20 ký tự.
- Security cần chuẩn bị gọi trực tiếp API tìm kiếm / mở hội thoại bằng token nhân sự (Phase test dùng qa-api-test; mô tả bằng lời, không viết payload).

## 9. Điểm báo gate (parent DỪNG, Hồng xác nhận)

1. **Lane high-risk vì hard gate `security-test`** — Hồng giữ lane và chọn tiếp Phase 2-3 (shift-left, case chờ ghi `Chờ Q-nn`) hay dừng chờ BA.
2. **Duyệt GA-01…GA-12.**
3. **3 Q chặn một phần:** Q-04 (cache 30 giây G017), Q-05 (khóa "cùng nhóm Zalo"), Q-06 (chip rút gọn không có spec).
4. **2 điểm vênh với G017 cần BA:** cache 30 giây (Q-04), xem trước 5 so với 10 dòng (Q-02).
5. Automation chưa cấu hình: "automation regression" chỉ đánh dấu ứng viên (P1 hồi quy, P3 security, P5 popover), không chạy.
6. Ảnh Z06 chỉ minh hoạ popover; số điện thoại trong ảnh lệch AC-35 (Q-08).

## 10. Return cho parent (YAML)

```yaml
status: high-risk-pending-confirmation
featureId: "NR-TIM-NHOM-CHUNG"
lane: high-risk
flags: [security-test, regression-scope, flaky-risk]
hardGatesTriggered: [security-test]
testDepth: "Happy/Edge/Error đủ AC + exploratory + a11y + automation regression (đánh dấu ứng viên, automation chưa cấu hình) + confirm scope với Hồng"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
reason: "Gate security-test: v1.0.1 đổi phạm vi tìm / mở nhóm theo vai trò Admin vs nhân sự, kiểm lại quyền lúc mở hội thoại, cần test rò rỉ; thêm regression-scope (ô tìm kiếm hợp nhất đã ship) và flaky-risk (gõ liên tục, sắp xếp theo thời điểm, đổi quyền giữa chừng). 14 BR + 45 AC đủ testable."
nextAction:
  - "high-risk-pending-confirmation -> parent DỪNG, hỏi Hồng xác nhận scope + duyệt GA-01…GA-12, rồi chọn tiếp Phase 2-3 (case chờ Q-04/05/06 ghi Chờ) hoặc chờ BA"
```

## Q bổ sung từ Phase 3 (18/12)

> Phát sinh khi viết test case (6 part), gán mã chính thức ở bước gộp, nối tiếp Q-20 (Q-17…Q-20 do planner thêm ở `TP-NR-TIM-NHOM-CHUNG` §5.1). Case liên quan theo ID của **file case chính** `wiki/qa/test-cases/NR-TIM-NHOM-CHUNG.md` (cập nhật 18/12 sau khi thêm case theo quyết định Hồng: 224 case, nhóm A `[TNCH_001]`–`[TNCH_184]`, nhóm B `[TNCH_185]`–`[TNCH_224]` — nhóm B cũ `[TNCH_181]`–`[TNCH_219]` đổi số +4, cột "Case liên quan" dưới đây đã theo số mới; bảng ID part → ID file chính và mã tạm → chính thức: `wiki/qa/test-cases/_parts-NR-TIM-NHOM-CHUNG/ID-MAP.md`). Không Q nào chặn toàn cục.

| Q | Mã tạm | Mức | Câu hỏi | Dòng | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-21 | Q-P1-01 | Chặn cục bộ (1 case) | Từ khoá gồm các từ của tên nhưng **không liên tiếp** (`Nguyễn Oanh`) hoặc **đảo thứ tự** (`Oanh Kiều`) có khớp "Nguyễn Kiều Oanh" không? BR-01 chỉ nói "tên đầy đủ và một phần tên"; khác Q-18 (vị trí bắt đầu khớp) | ZTN:74 | [TNCH_013] `Chờ Q-21` |
| Q-22 | Q-P2-01 (chung P1 / P2 / P3) | Chặn cục bộ (vế danh sách đầy đủ) | Seed TP lệch bảng kỳ vọng §3.6 khi từ khoá trùng tên tài khoản Zalo nguồn: TK nguồn là thành viên các nhóm nhiều nguồn; nhìn từ nguồn khác, TK đó là "người khác chính nguồn" nên đủ điều kiện BR-03 (chỉ loại "chính tài khoản nguồn"). T8a `Gia Huy` ghi "không dòng nào" nhưng ZA-03 ở G05, G06, G81, G83, G86, G95, G96, G98 (Admin thêm G24, G25, G29, G73); T3 `Oa` khớp giữa từ "Hoàng" / "Khoa" của ZA-02, ZA-05, ZA-07 nếu Q-18 = mọi vị trí. (a) BA: TK Zalo liên kết khác của cùng workspace có là "người được tìm" không? (b) Planner: sửa §3.6 T3 / T8a hoặc chỉnh seeder | ZTN:76, :97; TP §3.6 T3, T8a | `Chờ`: [TNCH_012], [TNCH_066], [TNCH_181] (18/12: AC-40 dựng thay thế trên G110, `Miền Nam` trùng tên ZA-08); khẳng định vế tự khớp: [TNCH_037]; đổi `Oa` → `K` / `Ki`: [TNCH_004]; nhóm B đo: [TNCH_195] |
| Q-23 | Q-P2-02 | Không chặn | Kết quả tìm kiếm đang hiển thị mà phân công / quyền xem của nhân sự thay đổi: danh sách tự cập nhật hay chỉ đổi ở lần tìm tiếp theo và khi bấm mở? | ZTN:84 | [TNCH_194] (nhóm B, ĐO & GHI) |
| Q-24 | Q-P3-01 | Không chặn | Owner đổi vai trò user (Admin ↔ nhân sự): phiên đang đăng nhập có bị buộc tải lại / đăng xuất không? Hội thoại đang mở lúc mất vai trò Admin có bị đóng / chặn gửi tin ngay không? | ZTN:42, :84, :134 | [TNCH_061], [TNCH_080], [TNCH_142], [TNCH_197] — case giả định phiên giữ nguyên; bị buộc tải lại thì AC-42 chỉ kiểm qua API ([TNCH_090]) |
| Q-25 | Q-P3-02 | Không chặn | API từ chối tìm / mở hội thoại ngoài phạm vi trả mã phản hồi nào (NRTT dùng 403)? Có mã lỗi nghiệp vụ không? | ZTN:77, :84 | [TNCH_087], [TNCH_088], [TNCH_090] — Expected chỉ khẳng định từ chối + không trả dữ liệu |
| Q-26 | Q-P3-03 | Không chặn | Bộ nhớ kết quả 30 giây (G017 BR22 / BR23) tách theo user — có tách theo workspace đang thao tác không (Admin thuộc nhiều workspace)? | G017:301-302; ZTN:39 | [TNCH_196] (nhóm B); liên quan [TNCH_071] |
| Q-27 | Q-P4-01 | Không chặn | Dòng nhóm trong màn Xem tất cả của mục Liên hệ có cùng hiển thị (ảnh, tên nhóm, nhãn, chip, +N, 20 ký tự) và cùng hành vi click như phần xem trước không? | ZTN:82 | [TNCH_199] (nhóm B) |
| Q-28 | Q-P4-02 | Không chặn | "Các dòng có cùng thời điểm" (BR-08, AC-44) so tới giây hay mili giây? Giao diện chỉ hiện giờ:phút — xác nhận trùng thời điểm thế nào khi không có seeder? | ZTN:81, :136 | [TNCH_103], [TNCH_107] — dựa seed trùng tới giây; không trùng thật thì vế đó NA |
| Q-29 | Q-P5-01 | Không chặn | Sau khi click dòng 1 nguồn hoặc chọn tài khoản trong popover: popover và danh sách kết quả (giữ từ khoá) đóng hay còn? | ZTN:64-65, :110 | [TNCH_205] (nhóm B); case A có bước dự phòng "nếu kết quả đã đóng: nhập từ khoá khác" |
| Q-30 | Q-P5-02 | Không chặn | Chip tài khoản nguồn trên dòng nhóm có thể hiện trạng thái kết nối (màu) không? TP §3.6 T22 / T23 ghi chip "đỏ / xanh" nhưng tài liệu chỉ nói chấm trong popover | ZTN:46, :60, :80 | [TNCH_207] (nhóm B); nhóm A không khẳng định màu chip — planner sửa TP T22 / T23 |
| Q-31 | Q-P5-03 | Không chặn | Popover mở lại (không tìm lại) sau khi một nguồn mất phân công / quyền xem: danh sách theo dữ liệu lúc tìm hay làm mới? Chỉ còn 1 nguồn hợp lệ thì mở thẳng hay vẫn popover? (liên quan Q-23) | ZTN:84-85, :114 | [TNCH_208] (nhóm B); nhóm A chỉ khẳng định click nguồn mất quyền không mở |
| Q-32 | Q-P6-01 | Không chặn | Từ khoá trong popover còn 1 ký tự: vùng danh sách dưới thông báo "Nhập từ 2 ký tự để tìm kiếm" trống hay vẫn hiện toàn bộ tài khoản chưa lọc? (popup Nhóm chung NRTT hiện lại danh sách chưa lọc — `NR-THONG-TIN-TK-NHOM-CHUNG.md:265`) | ZTN:87, :123 | [TNCH_168] (phần chắc chắn, nhóm A), [TNCH_215] (nhóm B) |
| Q-33 | Q-P6-02 | Không chặn | Chiều cao cửa sổ / zoom không đủ cho 5 dòng: popover giữ vùng 5 dòng hay giảm số dòng? Có tự đổi hướng mở khi dòng nhóm sát mép dưới không? | ZTN:85 | [TNCH_214] (nhóm B) |
| Q-34 | Q-P6-03 | Không chặn | Chấm trạng thái cấm nhãn chữ và tooltip → chỉ phân biệt bằng màu. Có cần accessible name ("Đang hoạt động" / "Ngắt kết nối") cho trình đọc màn hình / người mù màu không? (CX / a11y) | ZTN:60 | [TNCH_178] (nhóm A, khẳng định đúng chữ), [TNCH_213] (nhóm B) |
| Q-35 | Q-P6-04 | Không chặn | Popover đang mở mà từ khoá ô tìm chính thay đổi: popover đóng, giữ hay cập nhật? Xác nhận khác biệt cố ý về khoảng trắng: ô tìm chính gộp khoảng trắng giữa từ (BR-01), popover giữ nguyên (BR-13) | ZTN:74, :86, :121-122 | [TNCH_222] (nhóm B); [TNCH_151], [TNCH_160] viết đúng chữ BR-13, không chặn |
| Q-36 | — (writer 18/12, case seed ZA-X9) | Không chặn | Tài khoản Zalo "không còn liên kết" với workspace (BR-03 / BR-04 "tài khoản Zalo liên kết trong workspace"; `ZTN:37` "Tài khoản nguồn: Tài khoản Zalo đã liên kết với workspace") ứng với trạng thái nào của G001: chỉ **đã Xóa** khỏi danh sách (`G001:155`) hay còn trạng thái khác? Hội thoại / phân công cũ của tài khoản đã xoá có còn được xét ở tìm nhóm chung không? TP §3.3 dựng ZA-X9 "Phùng Bá Lực" theo cách hiểu "huỷ liên kết = Ngắt kết nối rồi Xóa" (planner, chưa BA xác nhận); tài khoản chỉ Ngắt kết nối vẫn là nguồn được xét (BR-05, AC-45) | ZTN:37, :76, :77; G001:141, :155 | [TNCH_183] (Admin), [TNCH_184] (nhân sự) — nhóm A, Expected theo trạng thái đã Xóa, không Chờ |

Ghi chú từ bước gộp (không phải Q mới): GA-13 / GA-14 (planner) chưa được Hồng duyệt → Q-17 chặn mọi vế cần cùng một thành viên mang tên khác nhau theo nguồn: [TNCH_017], [TNCH_018], [TNCH_051], [TNCH_052], [TNCH_057], [TNCH_069], [TNCH_104], [TNCH_158] (case cuối chuyển `Chờ Q-17` khi gộp). AC-03, AC-12, AC-34, AC-40 chỉ có case Chờ Q-17, AC-11 chỉ có case Chờ Q-05 → 40 / 45 AC có case nhóm A không Chờ. Q-19 chặn [TNCH_110] (vế nhiều người phụ trách, vì GA-14 chưa duyệt). **18/12 (quyết định Hồng, thêm case seed mới):** AC-40 có thêm [TNCH_181] dựng trên G110 không cần tên khác theo nguồn nhưng `Chờ Q-22` → AC-40 vẫn chưa phủ (40 / 45 giữ nguyên); GA-04 có case [TNCH_182] (nhóm A) và [TNCH_224] (nhóm B); BR-03 vế tài khoản đã xoá khỏi workspace: [TNCH_183], [TNCH_184] (Q-36 không chặn).
