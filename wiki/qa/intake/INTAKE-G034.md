---
featureId: G034
caseCode: PCHL
title: Phân công hội thoại hàng loạt (tab thứ 2 của Thiết lập hội thoại)
sourceDoc: tailieu/G034 - Phân công hội thoại hàng loạt.md (v1.2, 2026-10-08, BA Trân, Status Draft, 442 dòng)
specDependencies: tailieu/G002 - Chia sẻ tài khoản Zalo cho Staff.md · tailieu/G003 - Chat.md (v1.11) · tailieu/G008 - Quản lý nhóm.md · tailieu/G020 - Bộ lọc hội thoại & Folder thẻ.md · tailieu/G017 - Tìm kiếm hợp nhất (2).md · tailieu/CR-005 - Staff có quyền assign được unassign (2).md
createdBy: QA
createdAt: 2026-11-02
updatedBy: QA
updatedAt: 2026-11-02
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-confirmed
confirmedAt: 2026-11-02
confirmedBy: Hồng
lane: high-risk
---

# INTAKE — G034 Phân công hội thoại hàng loạt

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case.
> Quy ước trích dẫn: `G034:<dòng>` = dòng trong `tailieu/G034 - Phân công hội thoại hàng loạt.md`. `G002:`, `G003:`, `G008:`, `G017:`, `G020:` = dòng trong file hiện hành cùng tên trong `tailieu/`. `CR5b:<dòng>` = `tailieu/CR-005 - Staff có quyền assign được unassign (2).md` (bản viết lại 08/10). `CR5a:<dòng>` = `tailieu/CR-005 - Staff có quyền assign được unassign.md` (bản cũ).
> **Quy ước project đã áp dụng (kế thừa đầu `INTAKE-CR-005.md`):** (1) không có `wiki/features/FEAT-*.md` và không có `.project-config.yml`; BR / E / AC / mục đánh số trong spec là AC-source, không trả `blocked-no-ac`; featureId = `G034`, mã case 4 chữ = `PCHL`; không claim, không tick §4.4. (2) File trong `tailieu/` là bản **duy nhất và hiện hành**; số version mà tài liệu khác dẫn (G003 v1.24/v1.25…) chỉ là các lần sửa trực tiếp trên docs; nội dung được dẫn mà file hiện hành chưa có = **spec chưa cập nhật**, không phải thiếu file (nêu thành câu hỏi cho BA). (3) QA test theo spec hiện hành; điểm nào chỉ có ở một spec ghi nhãn "nguồn: G034 only" / "nguồn: CR-005b only". (4) Trục truy vết là Business Rule (BR01…BR14). (5) Q chặn một nhóm case → case viết sẵn phần suy ra được, phần còn lại ghi `Chờ Q-nn`; Q chặn toàn cục → giả định minh bạch, không `Chờ` hàng loạt. (6) Gate high-risk: parent chọn tiếp Phase 2–3 (shift-left), không dừng cứng.

## 1. Nguồn và AC-source (B1)

- **AC-source = G034 v1.2**: §11 Acceptance Criteria (37 AC, G034:305-356), §6 Business Rules (BR01–BR14, G034:171-188), §5 Exception (E01–E07, G034:155-167), §3 luồng (UC-01, UC-02, AF01, AF02, G034:56-125), §10A–10D (UI), §15 (perf, G034:400-407). Đủ để suy ra kỳ vọng Given/When/Then. **Không `blocked-no-ac`.**
- Spec thuần nghiệp vụ: §7 State Machine = N/A (G034:194), §8/§9 Data Model + API = N/A (G034:198-200). "Cách gọi hàng loạt do kỹ thuật quyết, miễn thỏa BR12 và BR13" (G034:200) → QA không có contract API; case ở tầng API phải chờ Dev (Q-16).
- Status spec = **Draft** (G034:12); Dev assignee trống (G034:9). Chưa biết build.
- **Ghi chú bản CR-005:** `tailieu/` hiện có **hai** file CR-005. `INTAKE-CR-005.md` (2026-10-08) dựa trên **bản cũ** (`CR5a`: quyền tên "Assign", log bắt buộc, G034 "không có file"). Bản `CR5b` (viết lại 08/10) đổi tên quyền thành **Quản lý tài khoản / Phân công khách hàng** (CR5b:6, :37-41), không nhắc log, ghi "đã áp 08/10: G003 v1.25 · G034 v1.1" (CR5b:66). Điểm "G034 không có file" của INTAKE-CR-005 (D7, Q-02, R4) nay **đã có file**. QA **không** viết lại CR-005 ở intake này; chỉ báo orchestrator để rà lại INTAKE/TP-CR-005 (xem §9).

| Spec dẫn | Trong `tailieu/`? | Ghi chú |
|---|---|---|
| G002 | Có (v1.2) | BR09 ở G002:139 (khác mã dòng khi G034 dẫn "BR09" → đúng) |
| G003 | Có, **v1.11** (G003:11), 2026-08-03 | **Chưa cập nhật theo CR-005** — vẫn "chỉ Admin unassign" (G003:197, :311, :603). Xem Đ-01 |
| G008, G020 | Có | G020 không có lọc theo trạng thái gán (Đ-04) |
| G017 | Có | G017:274 (BR03) phạm vi xem của Staff, dùng để đối chiếu BR02 |
| PHÂN QUYỀN — Ma trận (G034:388) | **Không có** trong `tailieu/` | Chỉ dùng đối chiếu; không viết case |
| PROJECT_KNOWLEDGE (BR-C06, BR-C12) | **Không có** | Hiểu qua cách dùng: BR-C06 = không quyền thì ẩn/không thao tác được (CR5b:52, G003:668); BR-C12 = realtime không tải lại (G034:187). Định nghĩa gốc không kiểm được |

## 2. Trục truy vết

### 2.1 Business Rule (trục chính) — 14

| BR | Nội dung rút gọn | Dòng |
|---|---|---|
| BR01 | Lối vào: tab "Phân công hội thoại" thứ 2; ẩn hoàn toàn nếu không quyền; 4 tab cũ giữ nguyên | G034:175 |
| BR02 | Cột hội thoại chỉ liệt kê hội thoại trong phạm vi xem (G002, G003 BR02/BR11/BR18); Admin thấy tất cả; bật "chưa gắn nhân sự" thì thấy + gán được hội thoại chưa gán | G034:176 |
| BR03 | Cá nhân + nhóm cùng một danh sách, biểu tượng 👤/👥 | G034:177 |
| BR04 | Lọc: tài khoản Zalo · loại · trạng thái gán · ô tìm tên hội thoại; lọc xong giữ ô đã tick | G034:178 |
| BR05 | Dưới mỗi hội thoại: tên người phụ trách hoặc "chưa gán" | G034:179 |
| BR06 | Chưa tick hội thoại → cột nhân sự khoá + "Chọn hội thoại trước" | G034:180 |
| BR07 | 3 trạng thái ☑ ▣ ☐ ("có ở n/N"); nhân sự chỉ tick thêm, không bỏ tick dưới hiện trạng; Admin tự do | G034:181 |
| BR08 | Lưu luôn mở hộp xác nhận; nhân sự cố định Thêm vào; Admin có Thêm vào / Thay thế; Huỷ không áp gì | G034:182 |
| BR09 | Dòng tóm tắt cố định cuối màn, không phải toast, cập nhật ngay; nhân sự chỉ vế thêm; Admin vế gỡ kèm "nếu chọn Thay thế" | G034:183 |
| BR10 | Thay thế chỉ Admin | G034:184 |
| BR11 | G003 UC-07 giữ nguyên; hai lối vào cùng dữ liệu | G034:185 |
| BR12 | ≤200 hội thoại/lượt; lỗi toàn bộ = không áp gì; lỗi một phần = giữ phần đã áp + Thử lại phần lỗi | G034:186 |
| BR13 | Realtime (BR-C12): người được gán thấy ngay, người bị gỡ mất ngay, không tải lại | G034:187 |
| BR14 | Web/Android/iOS đồng nhất hành vi; mobile 2 bước, nút Tiếp | G034:188 |

### 2.2 Acceptance Criteria — đánh số AC-01…AC-37 theo thứ tự xuất hiện ở §11

Nhãn BA = chuỗi `(AC-…)` ở cuối mỗi dòng AC. "—" = dòng không có nhãn.

| AC | Nhóm §11 | Dòng | Nhãn BA | Ý chính |
|---|---|---|---|---|
| AC-01 | Lối vào & quyền | G034:308 | AC-BR01/10A | Tab ở vị trí 2 |
| AC-02 | | G034:309 | AC-BR01 | 4 tab cũ giữ tên + thứ tự tương đối |
| AC-03 | | G034:310 | AC-BR01/E01 | Không quyền → không thấy tab; gọi URL → từ chối + log |
| AC-04 | Danh sách hội thoại | G034:313 | AC-BR03 | Cá nhân + nhóm, biểu tượng |
| AC-05 | | G034:314 | AC-BR02 | Nhân sự chỉ thấy hội thoại TK Zalo được gán; Admin thấy tất cả |
| AC-06 | | G034:315 | AC-BR02, G002 BR09 | Bật "chưa gắn" → thấy + gán được hội thoại chưa gán |
| AC-07 | | G034:316 | AC-BR02 | Tắt tuỳ chọn → không thấy hội thoại chưa gán |
| AC-08 | | G034:317 | AC-BR05 | Hiện người phụ trách / "chưa gán" |
| AC-09 | | G034:318 | AC-BR04 | Lọc TK · loại · trạng thái + tìm tên |
| AC-10 | | G034:319 | AC-BR04 | Đổi lọc → giữ ô đã tick |
| AC-11 | Chọn nhân sự | G034:322 | AC-BR06 | Chưa tick → cột khoá + "Chọn hội thoại trước" |
| AC-12 | | G034:323 | AC-BR07 | A có ở 3/3 → ☑ |
| AC-13 | | G034:324 | AC-BR07 | B có ở 2/3 → ▣ + "có ở 2/3" |
| AC-14 | | G034:325 | AC-BR07 | C không có → ☐ |
| AC-15 | | G034:326 | AC-BR09 | Dòng tóm tắt nêu đúng số sẽ thêm |
| AC-16 | | G034:327 | AC-BR07 | Nhân sự: người đang phụ trách không bỏ tick được; người vừa tick thêm bỏ lại được |
| AC-17 | | G034:328 | AC-BR09 | Nhân sự: tóm tắt không bao giờ có vế gỡ |
| AC-18 | | G034:329 | AC-BR09/BR08 | Admin bỏ tick người đang phụ trách → vế "gỡ … nếu chọn Thay thế"; chọn Thêm vào → không ai bị gỡ |
| AC-19 | | G034:330 | AC-BR09 | Tóm tắt cố định cuối màn, không tự tắt, cập nhật ngay |
| AC-20 | Lưu | G034:333 | AC-BR08/10C | Mọi vai trò Lưu → hộp xác nhận |
| AC-21 | | G034:334 | AC-BR08/BR10 | Nhân sự: không có lựa chọn kiểu áp; Xác nhận = Thêm vào |
| AC-22 | | G034:335 | AC-BR08/10C | Admin: hai kiểu áp, mặc định Thêm vào |
| AC-23 | | G034:336 | AC-BR08 | Thêm vào → người đang phụ trách giữ nguyên |
| AC-24 | | G034:337 | AC-BR08/10C | Thay thế → người không tick bị gỡ; hộp cảnh báo trước số bị gỡ |
| AC-25 | | G034:338 | AC-AF01 | Huỷ / Esc / ✕ → không áp gì, giữ ô đã tick |
| AC-26 | | G034:339 | AC-AF02/BR06 | Bỏ tick hết → cột khoá, tóm tắt biến mất |
| AC-27 | | G034:340 | AC-BR10/E02 | Nhân sự gọi API Thay thế → từ chối + log |
| AC-28 | Sau khi lưu | G034:343 | AC-BR13 | Người được gán thấy ngay |
| AC-29 | | G034:344 | AC-BR13 | Người bị gỡ mất ngay |
| AC-30 | | G034:345 | AC-BR11 | G034 và G003 UC-07 cho kết quả như nhau |
| AC-31 | Giới hạn & lỗi | G034:348 | AC-BR12/E07 | Chạm 200 → chặn tick thêm + "Tối đa 200 hội thoại một lượt" |
| AC-32 | | G034:349 | AC-BR12/E04 | Lỗi một phần → giữ phần đã áp, "n/tổng" + Thử lại phần lỗi |
| AC-33 | | G034:350 | AC-BR12/E05/E06 | Lỗi toàn bộ → không áp gì, giữ phân công cũ |
| AC-34 | | G034:351 | AC-E03 | Hội thoại đã giải tán → bỏ qua, vẫn áp phần còn lại |
| AC-35 | | G034:352 | AC-E05 | Mất mạng khi lưu → giữ ô đã tick |
| AC-36 | Nền tảng | G034:355 | AC-BR14/10D | Mobile 2 bước, Quay lại giữ ô đã tick |
| AC-37 | | G034:356 | AC-BR14 | Không chênh lệch hành vi Web/Android/iOS |

Tổng **37** AC, khớp với số BA nêu (v1.2 "+3 AC", G034:429). Không dòng nào thiếu nhãn.

### 2.3 Exception / Alternative Flow

| Mã | Dòng | AC phủ |
|---|---|---|
| E01 không quyền | G034:159 | AC-03 |
| E02 nhân sự gọi Thay thế | G034:160 | AC-27 |
| E03 hội thoại không còn tồn tại | G034:161 | AC-34 |
| E04 lỗi một phần | G034:162 | AC-32 |
| E05 mất mạng | G034:163 | AC-33, AC-35 |
| E06 lỗi 500 | G034:164 | AC-33 |
| E07 quá 200 | G034:165 | AC-31 |
| AF01 Huỷ ở hộp xác nhận | G034:124 | AC-25 |
| AF02 bỏ tick hết | G034:125 | AC-26 |

### 2.4 UI và hiệu năng

| Mã | Mục | Dòng | AC |
|---|---|---|---|
| UI-10A | Tab thứ 2 | G034:206-224 | AC-01, AC-02, AC-03 |
| UI-10B | Màn hai cột (Web) | G034:226-256 | AC-04…AC-19 |
| UI-10C | Hộp xác nhận (nhân sự / Admin, ⚠️, Esc/✕) | G034:258-295 | AC-20…AC-25 |
| UI-10D | Mobile 2 bước | G034:297-301 | AC-36, AC-37 |
| PF-01 | Mở màn ≤2 s với 1.000 hội thoại đầu | G034:404 | Không có AC (Q-20) |
| PF-02 | Lọc/tìm ≤1 s | G034:405 | Không có AC |
| PF-03 | Tick → 3 trạng thái ≤300 ms (200 hội thoại) | G034:406 | Không có AC |
| PF-04 | Lưu 200 hội thoại ≤10 s, quá thì "Đang phân công n/tổng" | G034:407 | Không có AC |

### 2.5 Quy tắc / UI có trong BR hoặc UI nhưng không có AC riêng (case ghi nguồn BR)

BR07 vế "Admin tick và bỏ tick tự do" (G034:181) · BR05 hiển thị nhiều người · BR13 với Admin · BR14 nút **Tiếp** và dòng tóm tắt trên mobile · ô tìm nhân sự (G034:254) và hành vi 3 trạng thái khi tìm · UI-10C "không gỡ ai thì không hiện ⚠️" (G034:294) · toast của Thay thế "đã thêm n, đã gỡ m" (G034:81) · nút **Thử lại phần lỗi** thực hiện gì (G034:142, :162) · "Đang phân công n/tổng" (G034:407) · log E01/E02/E03/E04/E06 · perf §15.

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `security-test` | **Có — HARD GATE** | Quyền vào tab ẩn hoàn toàn + gọi thẳng URL bị từ chối + log (E01, G034:159; BR01); nhân sự gọi API Thay thế bị từ chối + log (E02, G034:160; BR10); phạm vi dữ liệu theo TK Zalo / "chưa gắn" không được nới (BR02, G034:176, :435). Đây là tập phân quyền theo vai × thao tác × phạm vi, cần case âm tính ở cả UI lẫn API |
| `data-integrity` | **Có — flag, không phải hard gate** | Ghi hàng loạt tới 200 hội thoại; BR12 có hai vế khác nhau (lỗi toàn bộ = không áp gì; lỗi một phần = giữ phần đã áp, G034:186); Thay thế "không khôi phục được" (G034:184). Dữ liệu là phân công, **không** phải tiền/tồn/số dư/migration nên theo định nghĩa hard gate (RISK_LANES:180) không châm ngòi; nếu orchestrator coi không áp dụng thì bỏ cờ này, lane **không đổi** (vẫn high-risk do hard gate security-test) |
| `regression-scope` | **Có** | Thêm tab vào thanh tab đã ship, 4 tab cũ phải giữ nguyên (AC-02); luồng gán từng hội thoại G003 UC-07 "giữ nguyên" và "cùng dữ liệu" (BR11, AC-30); hệ quả hiển thị của phân công đã nêu ở INTAKE-CR-005 §3 (G002 BR09, G017 BR03, G027 BR07, G029 BR01, G019 BR12, G011a BR09) |
| `flaky-risk` | **Có** | Realtime tới nhiều phiên (BR13, AC-28/29); hai người cùng sửa phân công (Q-06); ngưỡng thời gian 300 ms / 1 s / 2 s / 10 s (§15); lỗi một phần khó tái tạo (Q-08) |
| `multi-tenant-isolation` | **Không — theo dõi** | BR02 là cô lập theo **tài khoản Zalo và theo vai trong một workspace**, đã tính vào `security-test`. Spec không nêu cô lập giữa workspace khác nhau (danh sách nhân sự, ID hội thoại trong API hàng loạt). Nâng thành cờ + hard gate nếu Dev/BA xác nhận API nhận ID hội thoại từ workspace khác là rủi ro thật (Q-16 mục b) |
| `cross-service-e2e` | **Không — theo dõi** | BR13 realtime là **nhiều client**, không chứng minh được **nhiều service**; §8/§9 N/A, spec không nêu service nào. BR11 hai lối vào cùng dữ liệu là cùng một nghiệp vụ gán (G003 UC-07). Phủ bằng loại test `e2e` (UI → server → client thứ hai). Nâng nếu Dev cho biết gán hàng loạt đi qua service khác với G003 UC-07 |
| `no-ac-source` | Không | §1 |

Số flag (ngoài `no-ac-source`): **4** (`security-test`, `data-integrity`, `regression-scope`, `flaky-risk`); hard gate: **1** (`security-test`). → **lane high-risk** (cả hai điều kiện đều đạt: ≥4 flag **và** có hard gate).

**Test depth:** Happy / Edge / Error phủ đủ BR + AC + **exploratory + a11y + automation regression + confirm scope với user** (parent hỏi lần 2).

**Loại test đề xuất:**

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | Toàn bộ AC-01…AC-37 |
| `system` | Stateful nhiều bước (chọn → tick nhân sự → tóm tắt → xác nhận → áp → kết quả) | Ma trận vai × kiểu áp × kết quả (xong / một phần / toàn bộ lỗi), BR07 tri-state, BR04 giữ tick |
| `e2e` | UI → server → realtime tới phiên thứ hai (BR13); hai lối vào BR11 | 2 phiên người được gán / bị gỡ; gán ở G034 xem ở G003 UC-07 và ngược lại |
| `regression` | `regression-scope` + high-risk | 4 tab cũ, G003 UC-07, hiển thị hệ quả phân công |
| `exploratory` | high-risk + `flaky-risk` | Đồng thời, mất mạng giữa chừng, đổi bộ lọc khi đang tick, 200 + lọc, tab nhiều phiên |
| `a11y` | Có UI, high-risk | Checkbox 3 trạng thái (`mixed`), bàn phím, Esc/✕ ở hộp xác nhận, dòng tóm tắt đọc được (không phải toast), disabled của cột nhân sự |
| `perf-smoke` | `flaky-risk` do timing, đọc nặng 1.000 hội thoại, ghi hàng loạt 200 | PF-01…PF-04 (đo và báo số; có phải tiêu chí pass hay không → Q-20) |

Unit / integration / contract của việc kiểm quyền và áp hàng loạt thuộc dev (be-test-writer), QA không lặp lại.

**Skill qa-* gợi ý:** `qa-test-design` (bảng quyết định vai × kiểu áp × quan hệ hội thoại; state-transition tri-state; boundary 199/200/201), `qa-test-types`, `qa-e2e-playwright` (2 phiên song song + axe a11y + mobile viewport), `qa-api-test` (kiểm quyền server, Thay thế, hội thoại ngoài phạm vi), `qa-test-data` (vai, TK Zalo, hội thoại đã gán/chưa gán, 1.000 hội thoại), `qa-defect`, `qa-exit-criteria`.

## 4. Điểm lệch giữa G034 với G002 / G003 / G008 / G020 / G017

Lệch = hai spec hiện hành nói khác nhau, hoặc G034 dựa vào nội dung spec kia chưa có. Mọi điểm đều dẫn dòng cả hai bên; theo quy ước, điểm "spec kia chưa cập nhật" gửi BA.

| # | Điểm lệch | G034 | Spec kia | Câu |
|---|---|---|---|---|
| Đ-01 | **Nhân sự gỡ được người khỏi từng hội thoại.** G034 coi đã có: nhân sự "chỉ gán thêm" ở màn này, "gỡ người khỏi từng hội thoại thì làm tại G003 UC-07"; OOS06 "đã mở cho nhân sự tại G003 BR15"; AC-30 gán ở hai nơi như nhau | G034:30, :38, :85, :151, :369 | G003 v1.11 còn **"chỉ Admin có thể unassign"**, "Staff có quyền assign không thể unassign" (G003:197, :311, :603; AC Admin G003:604). CR5b:37-39 + :66 ghi đã áp G003 v1.25 nhưng file hiện hành là v1.11 | Q-05 |
| Đ-02 | **Tên quyền.** G034: "Quản lý tài khoản / Phân công khách hàng"; BR01 viết "Quản lý tài khoản **hay** Phân công khách hàng" nhưng sơ đồ viết "**hoặc**" | G034:26, :49, :159, :175 vs :92 | G002 chỉ có quyền "Quản lý tài khoản **Zalo**" (G002:19, :26, :38, :220) và tuỳ chọn "Hiển thị cuộc hội thoại chưa gắn nhân sự" (G002:52); không có quyền "Phân công khách hàng". G003 vẫn dùng tên "Assign" (G003:193, :311, :553, OQ01 :682). CR5b:40 ghi "OQ01 đóng" nhưng G003 hiện hành chưa đổi | Q-04 |
| Đ-03 | **Phạm vi xem của nhân sự.** G034 BR02 + AC-05 nói nhân sự "chỉ thấy hội thoại của tài khoản Zalo mình được gán", chưa gán chỉ thấy khi bật G002 BR09; và BR05/10B cho thấy người phụ trách là Lan, Hoa… | G034:176, :314-316, :236-243 | G002 BR09: bật tuỳ chọn → thấy (1) chưa gắn ai, (2) gắn cho **chính mình**; gắn cho người khác **không hiển thị** (G002:139, AC :229). G003 UC-08 và G017 BR03 cùng kiểu: "gán cho mình + chưa gán (nếu có quyền)" (G003:208, G017:274). Trong khi G003 BR02 nói rộng: "chỉ thấy hội thoại của TK được assign" (G003:296) | Q-02 |
| Đ-04 | **Bộ lọc dùng lại G020.** G034 liệt kê lọc theo trạng thái gán (đã/chưa/tất cả) và loại (cá nhân/nhóm/tất cả) rồi ghi "dùng lại cách lọc sẵn có" | G034:178, :381 | G020 có 3 lớp: tab Tất cả/Chưa đọc/Nhóm + thẻ + tài khoản (G020:182, :227); **không có lọc theo trạng thái gán**; không có "cá nhân" riêng ngoài tab Nhóm. Ô tìm của G020 nằm ở danh sách chat (G020:43, :224) | Q-21 |
| Đ-05 | **Nhóm đã rời / giải tán.** G034 E03 coi "nhóm đã giải tán, đã rời" là "không còn tồn tại" | G034:161, :351 | G008: nhóm giải tán bị soft delete, "ẩn khỏi danh sách active" nhưng lịch sử còn (G008:296-297); G008 tự mâu thuẫn: giải tán → "biến mất khỏi danh sách" (G008:432, :411) vs "vẫn còn trong danh sách… input disable" (G008:451). G003 BR25: nhóm đã bị xoá / tự rời còn lưu lịch sử, read-only (G003:321, :524) | Q-14 |
| Đ-06 | **Tài khoản Zalo Ngắt kết nối.** G034 chỉ đặt pre-condition "≥1 TK Zalo đang hoạt động", không nói hội thoại của TK ngắt kết nối | G034:50 | G003: icon Assign vẫn hiện, click → toast "Tài khoản đã ngắt kết nối…", panel không mở (G003:519; BR10 :306); G002 BR01 (G002:135) | Q-13 |
| Đ-07 | **Hộp tên người ngoài phạm vi TK.** G034: người được gán "thấy hội thoại ngay" (BR13) nhưng không nói danh sách nhân sự có lọc theo TK Zalo đã chia sẻ không | G034:70, :187, :252-254 | G003 BR02 (:296) và BR12 (:308): Staff không được chia sẻ TK thì không thấy hội thoại của TK đó; G002:19 phân quyền theo TK | Q-03 |
| Đ-08 | **Tên tuỳ chọn "chưa gắn nhân sự".** G034 gọi "Xem hội thoại chưa gắn nhân sự"; G002 gọi "Hiển thị cuộc hội thoại chưa gắn nhân sự" (bổ sung 2026-11-02 từ writer) | G034:39, :176, :315-316 | G002:52, G003:314 | Q-24 |

Điểm **không lệch** (đã kiểm): G034 BR02 "bật chưa gắn → thấy và gán được chưa gán" khớp G002:139 + G003 BR18 (G003:314); Admin thấy tất cả khớp G003 BR11 (G003:307); UC-01 b1 vai thực hiện khớp G003 UC-07 b1 ở tinh thần "Admin hoặc nhân sự có quyền" (G003:193); BR11 "giữ nguyên UC-07" nhất quán với G003 UC-07 hiện hành cho nhánh **gán**.

## 5. Điều kiện dữ liệu / môi trường

- **Vai** (theo spec): Admin/Owner; nhân sự có "Quản lý tài khoản" (mà không có "Phân công khách hàng"); nhân sự có "Phân công khách hàng" (mà không có "Quản lý tài khoản"); nhân sự có cả hai; **nhân sự không có quyền nào** (tab ẩn); nhân sự có/không có "Xem hội thoại chưa gắn nhân sự" (G002 BR09). Cách cấp "Phân công khách hàng" chưa rõ (Q-04).
- **Hội thoại:** cá nhân + nhóm; chưa gán; 1 người; ≥2 người; ≥3; nhóm đã rời / giải tán (E03); thuộc ≥2 TK Zalo; TK Ngắt kết nối; ≥200 và ≥1.000 hội thoại để kiểm biên và perf. Tác nhân test luôn nên là một trong người phụ trách khi test ▣/☑ của nhân sự, để đúng với cả hai cách đọc ở Đ-03.
- **Phiên:** ≥2 phiên Admin, 1 phiên người được gán, 1 phiên người bị gỡ, 1 phiên G003 UC-07 để kiểm đồng thời / BR11; 1 thiết bị mobile cho BR14.
- **Tái tạo lỗi:** cần cách kích "lỗi một phần" và "lỗi toàn bộ" (mất mạng, 500) trên môi trường test; spec không nêu nguyên nhân lỗi một phần (Q-08).
- **Quan sát log:** E01/E02/E03/E04/E06 có "Ghi log / error log" (G034:159-164) nhưng không nêu nơi xem (Q-17).
- Build, môi trường, Dev assignee: chưa có (G034:9, :12).

## 6. Regression cần canh

- **R1 Thanh tab:** 4 tab cũ (Liên kết tài khoản · Quản lý thẻ · Tin nhắn mẫu · Tài khoản ngân hàng) vẫn đúng tên, thứ tự tương đối, vẫn mở bình thường; người không quyền thấy đúng 4 tab (AC-02, AC-03).
- **R2 G003 UC-07:** gán trong từng hội thoại vẫn chạy; kết quả cùng dữ liệu với G034 (AC-30). Nhánh gỡ của nhân sự theo Q-05.
- **R3 Phạm vi xem:** G034 không nới phạm vi so với màn Chat (BR02, G034:435) — đối chiếu G003 BR02/BR11/BR18, G002 BR09, G017 BR03.
- **R4 Hệ quả hiển thị của phân công** (đã nêu ở INTAKE-CR-005 §11 R6/R7): danh sách người bị gỡ, badge chưa đọc (G029), thông báo đẩy theo phân công (G027 BR07), nhắc hẹn (G019 BR12), ghi chú (G011a BR09), tìm kiếm (G017 BR03) — canh khi gán/gỡ hàng loạt tạo nhiều thay đổi cùng lúc. Spec G034 không nêu; chỉ ghi "nguồn: spec phụ thuộc".
- **R5 CR-005:** Thay thế vẫn chỉ Admin; nhân sự không thấy hộp chọn, gọi API bị từ chối (AC-21, AC-27) — rủi ro dev "sửa cho nhất quán" mở luôn Thay thế (CR5a:55, CR5a:87).
- **R6 Hội thoại chưa gán sau Thay thế không tick ai:** hiển thị theo G002 BR09 / G003 BR18 (Q-09).
- **R7 a11y:** tri-state checkbox, bàn phím, Esc/✕, focus trap hộp xác nhận.

## 7. Câu hỏi làm rõ

Nhãn: **CHẶN** = chưa viết được kỳ vọng cho nhóm case nêu; **MỘT PHẦN** = viết được phần suy ra từ spec, phần còn lại ghi `Chờ Q-nn`; **KHÔNG CHẶN** = QA có cách xử lý tạm. Người trả lời ghi cuối tiêu đề.

### Q-01 — Trần 200 hội thoại có hợp lý không (= OQ01)   [KHÔNG CHẶN — Dev]
- **Trích:** "Trần 200 hội thoại một lượt có hợp lý không? … dev đo thử xem hệ thống chịu được bao nhiêu thì chốt lại | Dev | ⏳ Chờ dev — **không chặn build**" (G034:396). Con số 200 nằm ở BR12 (G034:186), E07 (G034:165), AC-31 (G034:348), PF-04 (G034:407).
- **Ảnh hưởng:** E07, BR12, AC-31, PF-04; case biên 199 / 200 / 201.
- **Đề xuất QA:** viết case biên với hằng số `MAX_SELECT` lấy từ cấu hình/spec; khi Dev chốt số khác thì đổi một chỗ. Chuỗi *"Tối đa 200 hội thoại một lượt"* gắn cứng số 200 → khi đổi trần thì đổi chuỗi: nhờ BA xác nhận chuỗi có tham số hoá không.

### Q-02 — Nhân sự thấy hội thoại nào trong cột trái? (G034 BR02 vs G002 BR09 vs G003 BR02)   [MỘT PHẦN — BA]
- **Trích G034:** "Cột hội thoại chỉ liệt kê hội thoại người đó được xem — theo đúng phạm vi tài khoản Zalo được gán (G002) và luật xem hội thoại (G003 BR02/BR11/BR18)" (G034:176); AC-05 "Nhân sự chỉ thấy hội thoại của tài khoản Zalo mình được gán" (G034:314); mẫu 10B cho thấy hội thoại gán cho "Lan, Hoa", "Minh" (G034:236-243).
- **Spec kia:** G002 BR09: thấy chưa gắn ai + gắn cho **chính mình**, "Hội thoại đã gắn cho nhân sự khác không hiển thị" (G002:139, AC :229); G003 UC-08 và G017 BR03: "gán cho mình + chưa gán (nếu có quyền)" (G003:208, G017:274); nhưng G003 BR02: "Staff chỉ thấy hội thoại của TK Zalo được assign" (G003:296).
- **Khoảng trống:** nếu nhân sự (không Admin) chỉ thấy hội thoại gán cho mình + chưa gán, thì (a) cột phải ▣ "có ở n/N" gần như chỉ phản ánh chính mình; (b) BR05 hiện tên người khác là rò rỉ hay có chủ đích; (c) "đã gán" lọc ra gì; (d) mục đích "phân bổ lại" bị thu hẹp. Nếu thấy mọi hội thoại của TK được gán (G003:296) thì AC-05..AC-08 theo đó.
- **Ảnh hưởng:** AC-05, AC-06, AC-07, AC-08, AC-12…AC-14, AC-16, BR02, BR05, BR07; mọi case nhân sự × hội thoại gán cho người khác.
- **Đề xuất QA:** BA chốt một trong hai và sửa spec còn lại. QA tạm viết: Admin mọi ca; nhân sự ca "chưa gán" (bật/tắt tuỳ chọn) và ca "tác nhân thuộc danh sách phụ trách" (đúng ở cả hai cách đọc). Ca "hội thoại gán cho người khác mà nhân sự không thuộc" → `Chờ Q-02`.

### Q-03 — Cột nhân sự gồm ai; gán nhân sự cho hội thoại của TK Zalo mà người đó chưa được chia sẻ   [CHẶN case gán sai phạm vi — BA]
- **Trích:** "Mở khoá cột nhân sự; mỗi nhân sự hiện một trong ba trạng thái theo nhóm hội thoại vừa chọn" (G034:64); mẫu cột phải liệt kê Lan, Hoa, Minh, Tuấn (G034:236-243); "Người được gán thấy hội thoại ngay" (G034:70, BR13 G034:187). Bộ lọc "Tài khoản Zalo: Tất cả" cho phép chọn hội thoại của nhiều TK cùng lúc (G034:230).
- **Spec kia:** Staff chỉ thấy hội thoại của TK được chia sẻ (G003:296); Staff bị gỡ khỏi TK → hội thoại ẩn ngay (G003:308); phân quyền theo TK (G002:19).
- **Khoảng trống:** (a) cột phải liệt kê toàn bộ nhân sự workspace hay chỉ nhân sự có quyền xem TK của các hội thoại đã chọn; (b) tick nhân sự X (chưa được chia sẻ TK 2) vào hội thoại thuộc TK 2 → bị chặn, bị ẩn khỏi cột, hay vẫn gán nhưng X không thấy (mâu thuẫn BR13 "thấy ngay" với G003 BR02); (c) Admin/Owner có nằm trong cột nhân sự không (họ thấy tất cả, không cần gán, G003:307); (d) nhân sự có tick chính mình được không.
- **Ảnh hưởng:** BR07, BR13, AC-12…AC-14, AC-28; case security (gán vượt phạm vi); `qa-test-data` (hội thoại nhiều TK).
- **Đề xuất QA:** BA chốt quy tắc (chặn / ẩn / cho phép). QA viết case happy với nhân sự đã có quyền TK của mọi hội thoại đã chọn; ca cross-TK → `Chờ Q-03`.

### Q-04 — Tên quyền và cách cấp quyền "Phân công khách hàng"; "hay" hay "hoặc"   [MỘT PHẦN — BA + Dev]
- **Trích:** "nhân sự có quyền **Quản lý tài khoản / Phân công khách hàng**" (G034:26, :49); BR01 "ẩn hoàn toàn với người không có quyền Quản lý tài khoản **hay** Phân công khách hàng" (G034:175); sơ đồ 1 "Có quyền Quản lý tài khoản **hoặc** Phân công khách hàng?" (G034:92); E01 "Không có quyền Quản lý tài khoản hay Phân công khách hàng" (G034:159).
- **Spec kia:** G002 chỉ có "Quản lý tài khoản Zalo" và tuỳ chọn "Hiển thị cuộc hội thoại chưa gắn nhân sự" (G002:19, :52, :220); không có "Phân công khách hàng". G003 hiện hành vẫn dùng "Assign" (G003:193, :311, OQ01 :682); CR5b:40 ghi OQ01 đóng, nhưng G003 chưa đổi.
- **Khoảng trống:** (a) "Quản lý tài khoản" = "Quản lý tài khoản Zalo" của G002 hay quyền khác; (b) quyền "Phân công khách hàng" cấp ở đâu (G002 không có); (c) cần **một** trong hai hay **cả hai** (hiểu "hay" thế nào) — sơ đồ nói OR; (d) hai quyền có hành vi khác nhau trên màn này không (chỉ khác ở việc vào tab).
- **Ảnh hưởng:** AC-01…AC-03, E01, mọi case vai; `qa-test-data`.
- **Đề xuất QA:** tạm coi OR (theo sơ đồ G034:92), dựng 4 tổ hợp (không / chỉ Quản lý / chỉ Phân công / cả hai). Chờ BA xác nhận (a) và cách cấp (b) để dựng tài khoản test.

### Q-05 — G003 hiện hành chưa cho nhân sự gỡ người, trong khi G034 dựa vào điều đó   [KHÔNG CHẶN — BA]
- **Trích G034:** "**Gỡ người khỏi từng hội thoại** thì làm tại **G003 UC-07**" (G034:30); "Gỡ thì làm từng hội thoại tại G003 UC-07" (G034:151); OOS06 "Gỡ từng hội thoại đã mở cho nhân sự tại **G003 BR15**" (G034:369); AC-30 hai lối vào kết quả như nhau (G034:345).
- **Spec hiện hành:** G003 v1.11: "chỉ **Admin** có thể **unassign**" (G003:311); UC-07 b5 "[Admin only]… Staff có quyền assign **không thể** unassign" (G003:197); AC "Staff… không thể unassign" (G003:603). CR5b:66 ghi đã áp G003 v1.25.
- **Theo quy ước:** G003 chưa cập nhật, không phải thiếu file.
- **Ảnh hưởng:** AC-30 (BR11) với vai nhân sự; case "nhân sự gỡ ở G003 rồi xem ở G034", OOS06.
- **Đề xuất QA:** BA cập nhật G003 UC-07 b5, BR15, AC (G003:197, :311, :603) theo CR-005 (2). Tạm test theo G034 + CR5b, nhãn "nguồn: G034/CR5b only".

### Q-06 — Hội thoại trong danh sách bị người khác gán/gỡ đồng thời   [CHẶN case đồng thời — BA + Dev]
- **Trích:** BR13 realtime chỉ nói về **danh sách chat của người được gán/bị gỡ** (G034:187); E03/E04 chỉ nói hội thoại không tồn tại / lỗi một phần (G034:161-162); ▣ "có ở n/N" tính trên nhóm đang chọn (G034:181).
- **Khoảng trống (spec không nói):** sau khi màn đã tải: (a) cột trái "người đang phụ trách" và ▣ n/N có cập nhật realtime hay chỉ theo dữ liệu lúc tải; (b) **Thêm vào** khi người đã được người khác thêm trước → idempotent hay báo lỗi một phần; (c) **Thay thế** gỡ cả người mới được thêm sau khi Admin tải màn (Admin chưa thấy người đó) — áp theo danh sách lúc tải hay hiện tại; (d) nhân sự đã tick sẵn hội thoại mà hội thoại đó bị gỡ khỏi phạm vi xem của họ (do người khác gỡ) → còn tick, bị bỏ, hay lỗi; (e) hai Admin cùng Thay thế một hội thoại; (f) cùng lúc gán ở G003 UC-07.
- **Ảnh hưởng:** BR07, BR09, BR11, BR12, BR13, AC-15, AC-18, AC-23, AC-24, AC-30; `flaky-risk`.
- **Đề xuất QA:** Dev + BA nêu quy tắc (so với dữ liệu lúc tải hay lúc áp; có cảnh báo dữ liệu đã đổi không). QA dựng 2 phiên; chưa assert (c), (d), (e).

### Q-07 — "Thử lại phần lỗi" chạy lại với tập nào, có kiểm tra lại quyền không   [MỘT PHẦN — BA + Dev]
- **Trích:** "Toast: *Đã phân công {n}/{tổng} hội thoại. {m} hội thoại lỗi.* + nút **Thử lại phần lỗi**" (G034:162); "Phần đã áp giữ nguyên; thử lại chỉ chạy phần lỗi" (G034:142); AC-32 (G034:349). Toast tự tắt sau vài giây (G034:183 nêu về toast).
- **Khoảng trống:** (a) tập chạy lại = đúng m hội thoại lỗi lúc đó, cùng người + cùng kiểu áp ban đầu, hay theo các ô **đang tick** lúc bấm (người dùng có thể đã đổi tick sau lỗi); (b) có kiểm tra lại quyền / phạm vi xem (nhân sự đã bị thu quyền, hội thoại ra ngoài phạm vi, bị người khác gán) hay dùng quyết định cũ; (c) nút nằm trong toast thì biến mất khi toast tắt → thử lại bằng cách nào; (d) thử lại vẫn lỗi một phần → thông điệp "n/tổng" tính theo lượt gốc hay lượt thử lại; (e) hội thoại lỗi do E03 (không còn tồn tại) có nằm trong "m" không; (f) Thay thế thử lại: gỡ + thêm cho phần lỗi theo danh sách tick ban đầu.
- **Ảnh hưởng:** BR12, E04, AC-32, UC-01/UC-02 b11.
- **Đề xuất QA:** viết được "phần đã áp giữ nguyên" và "thông điệp n/tổng" của lượt gốc; phần thử lại → `Chờ Q-07`.

### Q-08 — Nguyên nhân "lỗi một phần", tính nguyên tử trong từng hội thoại, mất mạng sau khi server đã nhận   [MỘT PHẦN — Dev]
- **Trích:** E04 "Áp thành công một phần — một số hội thoại lỗi" (G034:162); E05 "Mất mạng (bước lưu) → Không áp gì" (G034:163); BR12 "Lỗi toàn bộ *(mất mạng, lỗi hệ thống)* — không áp gì… Lỗi một phần — phần nào áp được thì giữ" (G034:186); "Cách gọi hàng loạt do kỹ thuật quyết" (G034:200).
- **Khoảng trống:** (a) điều gì gây lỗi **ở một hội thoại** (ngoài E03)? QA cần biết để tái tạo; (b) **Thay thế** trên một hội thoại gồm gỡ + thêm: nếu thêm lỗi sau khi gỡ xong thì hội thoại ở trạng thái nào — đơn vị "n/tổng" là **hội thoại** nhưng thao tác bên trong là hai bước; (c) E05 "không áp gì" khi mất mạng **sau khi** request đã tới server và server đã áp: client thấy "Mất kết nối" nhưng dữ liệu đã đổi → mâu thuẫn BR12; (d) bấm Xác nhận hai lần / đóng tab / chuyển màn trong lúc "Đang xử lý" (G034:140), có khoá nút không (hộp xác nhận không nêu).
- **Ảnh hưởng:** BR12, E04, E05, E06, AC-32, AC-33, AC-35; `data-integrity`, `flaky-risk`.
- **Đề xuất QA:** Dev nêu cách giả lập lỗi một phần / mất mạng ở môi trường test và ngữ nghĩa nguyên tử từng hội thoại. QA viết lỗi toàn bộ (500, offline trước khi gửi) ngay; (b), (c), (d) → `Chờ Q-08`.

### Q-09 — Admin chọn Thay thế nhưng không tick ai; Lưu khi chưa có thay đổi   [MỘT PHẦN — BA]
- **Trích:** "**Thay thế** — người đã tick thành danh sách duy nhất; ai không tick bị **gỡ**" (G034:79); BR10 "gỡ mọi người không được tick" (G034:184); BR09 "luôn hiển thị… nêu rõ sẽ thêm ai vào bao nhiêu hội thoại" (G034:183); cảnh báo "không gỡ ai thì không hiện dòng ⚠️" (G034:294); BR06 khoá cột nhân sự **khi chưa tick hội thoại** (G034:180) — không nói về chưa tick nhân sự.
- **Khoảng trống:** (a) Admin đã chọn hội thoại, **không tick nhân sự nào** (hoặc bỏ tick hết) rồi Lưu → Thay thế = gỡ hết người, hội thoại về "chưa gán" — có cho phép không, cần cảnh báo mạnh hơn không; (b) nút **Lưu** có bật khi chưa tick nhân sự (cả hai vai) hay khi nhân sự không đổi gì (chỉ còn ☑ sẵn); (c) dòng tóm tắt hiện gì khi chưa tick nhân sự nào ("luôn hiển thị"); (d) "Thêm vào" mà không tick ai → hộp "Sẽ thêm … vào 0 hội thoại"?
- **Ảnh hưởng:** UC-01 b8, UC-02, BR08, BR09, AC-15, AC-19, AC-24, UI-10C; hội thoại "chưa gán" sau Thay thế ảnh hưởng hiển thị theo G002 BR09 / G003 BR18 (R6).
- **Đề xuất QA:** BA chốt (a) và (b). Tạm: Thay thế + không tick → viết case thăm dò, không đóng case.

### Q-10 — Ô ▣ và vòng click: bỏ tick về ▣ hay ☐?   [MỘT PHẦN — BA]
- **Trích:** "Nhân sự chỉ tick **thêm**: ô ☐ → ☑, ô ▣ → ☑. **Không bỏ được tick** xuống thấp hơn hiện trạng… Người vừa tick thêm trong lượt này thì bỏ tick lại được. **Admin** tick và bỏ tick tự do" (G034:181); AC-16 "ô của người đang phụ trách (☑, hoặc phần đã có của ▣) không bỏ tick được" (G034:327); UI-10B "ô của người đang phụ trách không bỏ tick được" (G034:254).
- **Khoảng trống:** (a) nhân sự tick ▣ → ☑ rồi bỏ tick → quay về **▣** (hiện trạng) — suy ra được nhưng không nói; (b) Admin: vòng click của ô ▣ (▣→☑→☐→▣ hay ▣→☐…); Admin bỏ tick ▣ = gỡ khỏi n hội thoại có người đó (AC-18); (c) ô ☑ của nhân sự bị chặn: **disabled** (style + tooltip) hay cho click nhưng không đổi; (d) với ▣, "phần đã có" là n hội thoại — nhân sự tick ▣ chỉ thêm cho N−n hội thoại còn lại, dòng tóm tắt ghi N−n (AC-15 "đúng số sẽ thêm"); (e) a11y: `aria-checked="mixed"` cho ▣.
- **Ảnh hưởng:** BR07, BR09, AC-12…AC-16, AC-18, AC-19.
- **Đề xuất QA:** viết state-transition cho nhân sự theo suy luận (a); (b), (c) → `Chờ Q-10`.

### Q-11 — Thứ tự / định dạng tên người phụ trách dưới hội thoại   [KHÔNG CHẶN — BA]
- **Trích:** "Dưới mỗi hội thoại hiện **tên người đang phụ trách**; chưa ai phụ trách thì ghi **"chưa gán"**" (G034:179); mẫu "Lan, Hoa" (G034:236-243); mobile "tên hội thoại và tên nhân sự đều bị cắt" (G034:188).
- **Khoảng trống:** thứ tự khi nhiều người (theo thời điểm gán, A-Z, ...); dấu phân cách; nhiều người dài (cắt thế nào, "+n"); tên trùng; nhân sự đã bị xoá / vô hiệu; Admin được gán có hiện không; có cập nhật sau khi Lưu không (UC-01 b11 "danh sách làm mới", G034:70).
- **Ảnh hưởng:** AC-08, BR05.
- **Đề xuất QA:** assert **tập** người (không assert thứ tự, dấu phân cách), "chưa gán" khi rỗng. BA chốt thứ tự nếu cần.

### Q-12 — Tìm nhân sự có áp dụng trạng thái 3 mức không   [KHÔNG CHẶN — BA]
- **Trích:** "Ô tìm · checkbox **3 trạng thái** ☑ ▣ ☐" (G034:254); mẫu "🔍 Tìm nhân sự" (G034:234); BR04 chỉ nêu giữ tick cho **hội thoại** khi lọc (G034:178), không nêu cho nhân sự.
- **Khoảng trống:** tìm theo tên hay thêm email/chức danh; khi lọc nhân sự, ô đã tick ngoài kết quả vẫn được giữ và vẫn được áp; ▣ n/N vẫn tính trên toàn bộ hội thoại đã chọn (không phụ thuộc kết quả tìm); dòng tóm tắt gồm cả người đang bị ẩn bởi tìm kiếm; tìm không dấu.
- **Ảnh hưởng:** UC-01 b5-b7, BR07, BR09.
- **Đề xuất QA:** tạm assert "kết quả tìm vẫn mang đúng ☑/▣/☐ và tick ngoài kết quả không mất" (giống BR04); BA xác nhận.

### Q-13 — Hội thoại của TK Zalo Ngắt kết nối   [MỘT PHẦN — BA]
- **Trích:** pre-condition "Workspace có ít nhất 1 tài khoản Zalo đang hoạt động" (G034:50).
- **Spec kia:** TK Ngắt kết nối: vẫn xem lịch sử (G003:306); icon Assign vẫn hiện, click → toast "Tài khoản đã ngắt kết nối. Vui lòng kết nối lại" (G003:519); icon phân quyền tương tự (G002:135).
- **Khoảng trống:** (a) hội thoại của TK Ngắt kết nối có nằm trong cột trái; filter tài khoản Zalo có liệt kê TK đó; (b) tick và gán được không (gán không cần gửi qua Zalo) hay bị chặn giống G003:519; (c) workspace chỉ có TK Ngắt kết nối → màn trống, ẩn tab, hay thông báo; (d) hội thoại của TK **đã bị xoá** (G002 BR05 hard delete, G002:140).
- **Ảnh hưởng:** BR02, BR03, BR04, pre-condition, E03.
- **Đề xuất QA:** theo G003:519 chỉ cho gán đơn lẻ; ở G034 chưa assert → `Chờ Q-13`.

### Q-14 — Nhóm đã rời / giải tán (E03): có hiện trong danh sách không   [MỘT PHẦN — BA]
- **Trích:** E03 "**Hội thoại không còn tồn tại** khi lưu *(nhóm đã giải tán, đã rời)* → Bỏ qua, vẫn áp cho phần còn lại; toast *"{n} hội thoại không còn tồn tại, đã bỏ qua"*" (G034:161); AC-34 chỉ "đã giải tán" (G034:351).
- **Spec kia:** nhóm giải tán → soft delete, lịch sử còn, input disable (G008:296-297, :451) hoặc biến mất khỏi danh sách (G008:411, :432); nhóm đã rời/bị xoá còn lưu lịch sử, read-only (G003:321, :524).
- **Khoảng trống:** (a) khi **tải màn**, nhóm đã rời (nhân sự/Zalo còn lịch sử) có nằm trong cột trái không — AC-04/BR03 nói "cả cá nhân và nhóm"; nhân sự có thấy không; (b) nếu có, tick và gán được không (gán nhân viên vào nhóm đã rời); (c) E03 chỉ kích hoạt khi hội thoại biến mất **giữa lúc** tải và lưu hay cả khi nhóm đã rời từ trước; (d) AC-34 chỉ nêu "giải tán" nhưng E03 gồm cả "đã rời"; (e) toast khi **tất cả** hội thoại không còn tồn tại (n = tổng) hiển thị thế nào; "n" của toast E03 có cộng vào "Đã phân công {n}" không.
- **Ảnh hưởng:** BR03, E03, AC-04, AC-34, BR12.
- **Đề xuất QA:** viết ca "giải tán giữa lúc tải và lưu" (AC-34); ca "đã rời từ trước" → `Chờ Q-14`.

### Q-15 — Mobile: nút Tiếp khi chưa tick, và các bước 1–2   [MỘT PHẦN — BA]
- **Trích:** "chọn hội thoại xong bấm **Tiếp** để sang bước chọn nhân sự" (G034:188); 10D "Hai cột xếp thành hai bước… Nút **Quay lại** ở bước 2 giữ nguyên các ô đã tick" và "Giữ nguyên hệt Web: bộ lọc · 3 trạng thái · dòng tóm tắt · hộp chọn kiểu áp" (G034:299-301); BR06 khoá cột nhân sự + "Chọn hội thoại trước" (G034:180).
- **Khoảng trống:** (a) **Tiếp** khi chưa tick: disabled hay hiện thông điệp (BR06 chỉ tả cột khoá của Web); (b) ở bước 2 bấm Quay lại, bỏ tick hết, Tiếp lại → AF02 trên mobile; (c) dòng tóm tắt "cố định cuối màn" có ở bước 1 và bước 2 không; (d) bộ đếm "Đã chọn n" ở bước 2; (e) nút **Huỷ** trên mobile; (f) lọc ở bước 1 và 200 (E07) giống Web.
- **Ảnh hưởng:** BR06, BR09, BR14, AC-36, AC-37, UI-10D.
- **Đề xuất QA:** viết ca "Quay lại giữ tick" (AC-36) và "không sang bước 2 khi chưa tick" theo hướng disabled; chi tiết (c), (e) → `Chờ Q-15`.

### Q-16 — URL tab bị gọi thẳng và API: trả gì, phạm vi API, quyền đổi giữa phiên   [CHẶN case security ở tầng API — Dev + BA]
- **Trích:** E01 "**Gọi thẳng URL → từ chối** | Ghi log truy cập trái phép" (G034:159); AC-03 "gọi thẳng URL → từ chối + ghi log" (G034:310); E02 "Gọi API thẳng → từ chối | Ghi log" (G034:160); AC-27 "Nhân sự gọi API kiểu Thay thế → từ chối + ghi log" (G034:340); BR-C06 (G034:175).
- **Khoảng trống:** (a) URL tab bị gọi thẳng trả **403, redirect** về tab khác, hay trang "không có quyền" (và thông điệp); API lấy danh sách hội thoại / nhân sự khi không có quyền thì trả gì; (b) API **Thêm vào** (không chỉ Thay thế) bởi người **không có** quyền Quản lý tài khoản / Phân công khách hàng; hội thoại **ngoài phạm vi xem** (G034:176, :435) hoặc **ngoài workspace** trong danh sách ID → cả lượt bị từ chối hay bỏ qua từng hội thoại (khác E03?); (c) nhân sự gọi API Thay thế qua **cùng hàm kiểm quyền** với gán đơn lẻ không (rủi ro CR5a:55, CR5a:87); (d) Admin bị hạ quyền / nhân sự bị thu quyền hoặc bị gỡ khỏi TK Zalo (G003:308) **giữa phiên** rồi bấm Lưu → thành công hay từ chối (E01 chỉ nói lúc vào tab); (e) mã lỗi / thông điệp / log cho từng ca.
- **Ảnh hưởng:** BR01, BR02, BR10, E01, E02, AC-03, AC-27; `security-test`, có thể nâng `multi-tenant-isolation` (mục b).
- **Đề xuất QA:** Dev + BA nêu mã lỗi, thông điệp, log. QA viết ngay: tab ẩn với người không quyền (UI), nhân sự không thấy hộp chọn kiểu áp (AC-21), "không hiển thị nội dung tab" khi gọi URL; phần API chi tiết (a-b, d-e) → `Chờ Q-16` bằng `qa-api-test`.

### Q-17 — Log truy cập trái phép / log lỗi xem ở đâu, ghi gì   [MỘT PHẦN — Dev]
- **Trích:** "Ghi log truy cập trái phép" (E01, G034:159); "Ghi log" (E02, G034:160); "Ghi error log" (E03, G034:161); "Ghi error log kèm danh sách lỗi" (E04, G034:162); "Ghi error log" (E06, G034:164). **Lịch sử phân công** nằm trong OOS04, backlog (G034:367) → thao tác thành công không có log nghiệp vụ.
- **Khoảng trống:** nơi QA đọc log (DB / log hệ thống / API / màn Admin); trường tối thiểu (ai, lúc nào, URL/API, vai); log E02 gắn với ai; E04 "danh sách lỗi" = danh sách ID hội thoại; một lần Lưu nhiều lỗi → một dòng hay nhiều; có ghi lần gọi bị từ chối do E01 ở tầng API.
- **Ảnh hưởng:** E01, E02, E03, E04, E06, AC-03, AC-27.
- **Đề xuất QA:** viết phần UI/API của E01…E06 trước; assert log → `Chờ Q-17`. Nếu log không truy cập được cho QA, ghi vào exit criteria là "không xác minh được".

### Q-18 — Chuỗi toast / dòng tóm tắt khi nhiều người; đơn vị "n"   [MỘT PHẦN — BA]
- **Trích:** dòng tóm tắt "Sẽ thêm {tên} vào {n} hội thoại" (G034:66, :246) — một tên; toast "Đã phân công {n} hội thoại" (G034:70); với Admin "toast nêu rõ **đã thêm bao nhiêu, đã gỡ bao nhiêu**" (G034:81) — không có chuỗi chuẩn; "Đã phân công {n}/{tổng}" (G034:162).
- **Khoảng trống:** (a) nhiều người được tick → "Sẽ thêm A, B vào n hội thoại" hay từng dòng "A vào n1, B vào n2"; nhiều người dài; (b) "{n}" trong toast = số hội thoại **đã chọn**, hay số hội thoại **có thay đổi** (người đã ở sẵn thì không đổi); tương tự "sẽ thêm … vào n" với ô ▣ (AC-15 "đúng số sẽ thêm" — dựng theo N−n?); (c) toast Thay thế: đơn vị đếm (số hội thoại hay số lượt thêm/gỡ), chuỗi chuẩn.
- **Ảnh hưởng:** AC-15, AC-17, AC-18, UC-01 b11, UC-02 b4.
- **Đề xuất QA:** assert số theo cách suy từ ví dụ 10B (G034:236-246) và đánh dấu nguồn "suy ra"; chuỗi Thay thế → `Chờ Q-18`.

### Q-19 — Realtime BR13: "ngay" là bao lâu, người đang mở hội thoại   [MỘT PHẦN — BA + Dev]
- **Trích:** "hội thoại hiện ngay trong danh sách chat của người được gán, biến mất khỏi người bị gỡ — **không cần tải lại trang**" (BR13, G034:187); AC-28, AC-29 (G034:343-344). Không có ngưỡng giây (khác §15 có số).
- **Khoảng trống:** ngưỡng đo được; người bị gỡ **đang mở hội thoại / đang soạn tin**; nhiều tab / thiết bị; Admin đang xem; không nêu push/badge của người được gán (G027 BR07, G029 BR01 theo INTAKE-CR-005 §3).
- **Ảnh hưởng:** BR13, AC-28, AC-29; `flaky-risk`.
- **Đề xuất QA:** assert "xuất hiện/mất không cần F5 trong khoảng chờ tối đa X (cấu hình)"; BA/Dev chốt X. Ca "đang mở/đang soạn" → `Chờ Q-19`.

### Q-20 — Perf §15 có phải tiêu chí pass/fail?   [KHÔNG CHẶN — BA + Dev]
- **Trích:** "Mở màn ≤ 2 giây với 1.000 hội thoại đầu; Lọc/tìm ≤ 1 giây; Tick → 3 trạng thái ≤ 300 ms kể cả 200 hội thoại; Lưu 200 hội thoại ≤ 10 giây, quá thì hiện tiến độ *Đang phân công n/tổng*" (G034:404-407). §11 AC **không có** dòng nào về perf.
- **Khoảng trống:** là tiêu chí nghiệm thu bắt buộc hay mục tiêu; môi trường / mạng / thiết bị (mobile?); đo ở client hay API; p95 hay mọi lần; dữ liệu 1.000 hội thoại cần seed; "1.000 hội thoại đầu, còn lại cuộn tới đâu tải tới đó" ảnh hưởng BR04 giữ tick và bộ đếm "Đã chọn n" khi tick trên phần tải thêm; "quá 10 giây" thì tiến độ là bắt buộc hiển thị (không phải lỗi).
- **Ảnh hưởng:** PF-01…PF-04; loại `perf-smoke`; exit criteria.
- **Đề xuất QA:** đo và báo số, không gắn pass/fail cho tới khi BA xác nhận. Ghi giả định này vào exit criteria.

### Q-21 — Bộ lọc "loại" và "trạng thái gán": định nghĩa và nguồn   [KHÔNG CHẶN — BA]
- **Trích:** "Bộ lọc: tài khoản Zalo · loại *(cá nhân / nhóm / tất cả)* · trạng thái *(đã gán / chưa gán / tất cả)* · ô tìm theo tên hội thoại" (G034:178); "G020 — Dùng lại cách lọc sẵn có (BR04)" (G034:381).
- **Spec kia:** G020 có tab Tất cả/Chưa đọc/Nhóm + thẻ + tài khoản, AND giữa các lớp (G020:182, :227); không có lọc theo trạng thái gán.
- **Khoảng trống:** (a) "đã gán" = có ≥1 người (cả Admin?); với nhân sự thấy phạm vi hẹp (Q-02) "đã gán" gồm gán cho người khác không; (b) tên hội thoại cá nhân hiển thị "Chị Mai - 0909…" (G034:241): ô tìm khớp theo tên, số điện thoại hay cả hai; không dấu / hoa thường; (c) các bộ lọc kết hợp AND (như G020:182); (d) có tìm theo tên người phụ trách không (BR04 chỉ "tên hội thoại").
- **Ảnh hưởng:** BR04, AC-09, AC-10.
- **Đề xuất QA:** theo BR04 như viết (tên hội thoại, AND); BA xác nhận (a), (b).

> **Q-22…Q-28 bổ sung 2026-11-02, nguồn: qa-test-case-writer** (mục "Q mới đề xuất", `wiki/qa/test-cases/G034.md:394-406`). **Q-29 bổ sung 2026-11-02, nguồn: reviewer G034.** Q-01…Q-21 giữ nguyên.

### Q-22 — Dòng nhắc "Tối đa 200 hội thoại một lượt": hiện lúc chạm 200 hay khi cố tick thứ 201   [MỘT PHẦN — BA]
- **Trích:** AC-31 "Tick đến **200** hội thoại → chặn tick thêm, hiện *"Tối đa 200 hội thoại một lượt"*" (G034:348); E07 "**Chọn quá 200 hội thoại** một lượt → Chặn tick thêm; dòng nhắc *"Tối đa 200 hội thoại một lượt"*" (G034:165); BR12 (G034:186).
- **Khoảng trống:** AC-31 ("tick **đến** 200") và E07 ("**quá** 200") lệch nhau: dòng nhắc hiện ngay khi chạm 200 hay chỉ khi cố tick hội thoại thứ 201; dòng nhắc có biến mất khi bỏ tick xuống 199 không.
- **Ảnh hưởng:** E07, BR12, AC-31; case [PCHL_114] (`Chờ Q-22`); kỳ vọng tạm ở [PCHL_113], [PCHL_116].
- **Đề xuất QA:** tạm chỉ assert ở lúc **cố tick hội thoại thứ 201** (khớp cả hai cách đọc); thời điểm hiện / ẩn dòng nhắc → `Chờ Q-22`. Liên quan Q-01 (trần 200).

### Q-23 — AF02: bỏ tick hết hội thoại rồi tick lại, ô nhân sự đã tick còn giữ không   [KHÔNG CHẶN — BA]
- **Trích:** AF02 "bỏ tick đến khi không còn hội thoại nào được chọn → cột nhân sự **khoá lại**, dòng tóm tắt biến mất (BR06)" (G034:125); AC-26 (G034:339).
- **Khoảng trống:** sau khi tick lại hội thoại, các ô nhân sự đã tick trước đó còn được giữ hay bị xoá; dòng tóm tắt hiện lại thế nào (từ ô nhân sự còn giữ hay trống).
- **Ảnh hưởng:** AF02, BR06, BR09, AC-26; Nhóm B [PCHL_165].
- **Đề xuất QA:** `ĐO & GHI` (quan sát và ghi vào Evidence), không assert cho tới khi BA chốt.

### Q-24 — Tên tuỳ chọn "chưa gắn nhân sự" lệch giữa G034 và G002; tuỳ chọn theo từng TK hay chung   [KHÔNG CHẶN — BA]
- **Trích G034:** "Xem hội thoại chưa gắn nhân sự" (G034:39, :176, :315-316).
- **Spec kia:** G002 gọi "Hiển thị cuộc hội thoại chưa gắn nhân sự" (G002:52, :58); G003 BR18 cùng tên G002 (G003:314). G002 có tuỳ chọn theo từng nhân sự trong popup phân quyền của từng tài khoản Zalo (G002:52-56, :209).
- **Khoảng trống:** (a) hai tên là cùng một tuỳ chọn; (b) tuỳ chọn áp theo từng nhân sự × tài khoản Zalo hay chung toàn workspace — ảnh hưởng ca nhân sự có Z1 bật, Z2 tắt.
- **Ảnh hưởng:** BR02, AC-06, AC-07; case [PCHL_16], [PCHL_17].
- **Đề xuất QA:** dùng tên G034 trong Steps; [PCHL_17] kỳ vọng tạm theo **từng tài khoản** (khớp G002:52-56). BA xác nhận (a), (b). Điểm lệch tên ghi ở Đ-08.

### Q-25 — Chuỗi hiển thị khi danh sách rỗng   [KHÔNG CHẶN — BA]
- **Trích:** spec không có chuỗi / trạng thái rỗng cho cột hội thoại (BR04, G034:178; 10B, G034:226-256).
- **Khoảng trống:** chuỗi (hoặc hình trống) khi lọc/tìm không có kết quả, và khi người dùng không có hội thoại nào trong phạm vi; hai trường hợp có cùng chuỗi không.
- **Ảnh hưởng:** BR02, BR04; case [PCHL_15], [PCHL_29].
- **Đề xuất QA:** chỉ ghi nhận chuỗi ở Evidence, không assert.

### Q-26 — Chữ đi kèm ô ☑ và dạng chuỗi khi N=1 hoặc N=200   [KHÔNG CHẶN — BA]
- **Trích:** mẫu 10B ghi "☑ Lan có ở cả 3" (G034:236); AC-12 chỉ nêu ô hiện **☑** (G034:323); ▣ "có ở n/N" (G034:181, :324).
- **Khoảng trống:** ô ☑ có chữ đi kèm không ("có ở cả N") hay chỉ ký hiệu; dạng chuỗi khi N=1 (chỉ 1 hội thoại được chọn: "có ở cả 1"? "có ở 1/1"?) và N=200.
- **Ảnh hưởng:** BR07, AC-12…AC-14; case [PCHL_56], [PCHL_62].
- **Đề xuất QA:** chỉ assert ký hiệu ☑ / ▣ kèm "có ở n/N"; chuỗi của ☑ ghi Evidence.

### Q-27 — Hộp xác nhận: kiểu áp của Admin sau Huỷ rồi mở lại; click lớp phủ ngoài hộp   [KHÔNG CHẶN — BA]
- **Trích:** 10C "Mặc định của Admin: Thêm vào được chọn sẵn" (G034:293); "Huỷ: Đóng hộp, không áp gì… Phím `Esc` và nút ✕ có tác dụng như Huỷ" (G034:295); AF01 (G034:124).
- **Khoảng trống:** (a) Admin chọn Thay thế, Huỷ, bấm Lưu lại → hộp về **Thêm vào** (mặc định) hay giữ Thay thế đã chọn lần trước; (b) bấm **lớp phủ ngoài hộp** (ngoài Huỷ/✕/Esc) có đóng hộp không.
- **Ảnh hưởng:** BR08, AF01, AC-22, AC-25; Nhóm B [PCHL_166], [PCHL_167].
- **Đề xuất QA:** `ĐO & GHI`. Mục (a) quan trọng vì Thay thế gỡ người không khôi phục được (G034:184): nếu giữ lựa chọn cũ, Admin có thể xác nhận nhầm.

### Q-28 — Nút Huỷ ở thanh cuối màn chính (mẫu 10B) làm gì   [MỘT PHẦN — BA]
- **Trích:** mẫu 10B: thanh cuối màn có "[Huỷ] [Lưu]" (G034:246); bảng "Nút: Huỷ · Lưu" (G034:256). Spec chỉ mô tả **Huỷ ở hộp xác nhận** (AF01, G034:124; BR08, G034:182).
- **Khoảng trống:** Huỷ ở màn chính: bỏ hết tick (→ AF02, cột khoá), rời màn / về tab khác, hay hỏi xác nhận; có mất ô đã tick và ô nhân sự không.
- **Ảnh hưởng:** BR06, BR09, AF01 (phân biệt hai nút Huỷ), AF02; Nhóm B [PCHL_169].
- **Đề xuất QA:** `ĐO & GHI`; chưa assert hành vi → `Chờ Q-28`.

### Q-29 — Admin chọn Thay thế: ô ▣ (có ở một số hội thoại) mà Admin không bấm đến là "đã tick" hay "không tick"   [MỘT PHẦN — BA]
- **Trích:** UC-02 "**Thay thế** — người đã tick thành **danh sách duy nhất**; ai **không tick** bị **gỡ**" (G034:79); BR08 "ai không tick bị gỡ" (G034:182); BR10 "gỡ **mọi người không được tick**" (G034:184). Mẫu 10B: chọn 3 hội thoại, Lan ☑ "có ở cả 3", Hoa ▣ "có ở 2/3", Minh ☐ rồi tóm tắt "Sẽ thêm Minh vào 3 hội thoại" (G034:236-246); mẫu hộp Admin có chọn **Thay thế** cảnh báo "⚠️ Sẽ gỡ **Hoa** khỏi 2 hội thoại" (G034:283). BR09 vế gỡ ghi cho trường hợp "Admin **bỏ tick** người đang phụ trách" (G034:183, AC-18 G034:329).
- **Khoảng trống:** trong mẫu, Admin chỉ tick Minh, **không chạm vào Hoa** (▣). Hộp Thay thế vẫn cảnh báo gỡ Hoa khỏi 2 hội thoại → mẫu coi ▣ chưa động tới là "không tick" (bị gỡ). Nhưng: (a) UC-02 b3 chỉ nói "ai không tick bị gỡ", không nói ▣ có tính "đã tick" hay "không tick" — hai cách đọc cho kết quả khác nhau (▣ = đã tick: Hoa giữ ở 2 hội thoại đang có, có thể còn được **thêm** vào hội thoại thứ 3; ▣ = không tick: Hoa bị gỡ khỏi 2 hội thoại); (b) BR09 chỉ nêu vế gỡ khi Admin **bỏ tick** — ô ▣ không bị bỏ tick nhưng mẫu vẫn cảnh báo gỡ; dòng tóm tắt (cố định cuối màn) trước Lưu có hiện "gỡ Hoa khỏi 2 hội thoại — nếu chọn Thay thế" cho ▣ không động tới không; (c) ô ☑ không động tới (Lan) rõ ràng là "đã tick", chỉ ▣ mơ hồ.
- **Ảnh hưởng:** BR08, BR09, BR10, UC-02 b3, UI-10C, AC-18, AC-24; hậu quả dữ liệu: Thay thế không khôi phục được (G034:184) nên đọc sai ▣ = gỡ nhầm hàng loạt. Case của writer: 1 case `Chờ Q-29` trong loop-back vòng 1 (ID ≥ PCHL_200, xem `wiki/qa/test-cases/G034.md`).
- **Đề xuất QA:** BA chốt: ▣ chưa chạm = "không tick" (khớp mẫu 10C G034:283) hay "đã tick" (giữ nguyên ở nơi đang có); và dòng tóm tắt có vế gỡ cho ▣ chưa chạm không. QA tạm: case Thay thế chỉ dùng ô ☑ / ☐ / ô ▣ đã được Admin bỏ tick rõ ràng (có thể assert); ca ▣ chưa chạm → `Chờ Q-29`. Liên quan Q-10(b) (vòng click ▣ của Admin).

### Tóm tắt bảng Q

**29 câu** (Q-01…Q-21 ở intake lần đầu; Q-22…Q-28 bổ sung từ writer; Q-29 bổ sung từ reviewer, cùng ngày 2026-11-02).

| Mức | Câu |
|---|---|
| **[CHẶN]** | **Q-03** (cột nhân sự / gán vượt phạm vi TK), **Q-06** (gán/gỡ đồng thời), **Q-16** (API / URL / quyền đổi giữa phiên) |
| [MỘT PHẦN] | Q-02, Q-04, Q-07, Q-08, Q-09, Q-10, Q-13, Q-14, Q-15, Q-17, Q-18, Q-19, Q-22, Q-28, Q-29 |
| [KHÔNG CHẶN] | Q-01 (Dev, OQ01), Q-05, Q-11, Q-12, Q-20, Q-21, Q-23, Q-24, Q-25, Q-26, Q-27 |

Người trả lời: BA = Q-02…Q-07 (một phần), Q-09…Q-15, Q-18, Q-19 (một phần), Q-20 (một phần), Q-21…Q-29; Dev = Q-01, Q-08, Q-16 (một phần), Q-17, Q-19 (một phần), Q-20 (một phần).

## 8. Viết được ngay (không chờ BA)

- **Tab và quyền:** AC-01, AC-02, AC-03 (phần UI tab ẩn), AC-21 (nhân sự không có lựa chọn kiểu áp), E01 phần UI. Case ma trận 4 tổ hợp quyền theo OR (giả định Q-04).
- **Danh sách:** AC-04, AC-09, AC-10 (theo BR04 như viết), AC-06, AC-07 (ca "chưa gán" bật/tắt tuỳ chọn), AC-08 (tập người), Admin thấy tất cả (AC-05 vế Admin).
- **Tri-state và tóm tắt:** AC-11, AC-12…AC-14 (tác nhân thuộc danh sách phụ trách), AC-15, AC-16, AC-17, AC-18, AC-19, AC-26, BR06, AF02.
- **Hộp xác nhận và kiểu áp:** AC-20, AC-22, AC-23, AC-24 (cảnh báo số người bị gỡ), AC-25 (Huỷ / Esc / ✕), UI-10C (không hiện ⚠️ khi không gỡ ai).
- **Giới hạn và lỗi:** AC-31 (200, hằng số theo Q-01), AC-33 (lỗi toàn bộ: 500, offline trước khi gửi), AC-35, AC-34 (giải tán giữa lúc tải và lưu), phần "giữ phần đã áp" của AC-32.
- **Sau khi lưu:** AC-28, AC-29 (assert "không cần F5", ngưỡng chờ cấu hình), AC-30 nhánh **gán** (G003 UC-07 gán ↔ G034).
- **Mobile:** AC-36, AC-37 (Quay lại giữ tick), "không sang bước 2 khi chưa tick".
- **Regression** R1, R2 (nhánh gán), R3, R7.
- **Không viết / `Chờ`:** Q-02 (nhân sự × hội thoại người khác), Q-03 (cross-TK), Q-06 (đồng thời), Q-07 (retry), Q-08 (b-d), Q-09 (Thay thế không tick), Q-10 (b-c), Q-13, Q-14 (đã rời), Q-16 (API), Q-17 (log), Q-18 (chuỗi Thay thế), Q-19 (đang mở), Q-22 (thời điểm hiện dòng nhắc 200), Q-28 (Huỷ ở màn chính), Q-29 (Thay thế với ô ▣ chưa chạm), perf pass/fail (Q-20).

## 9. Kết quả intake (output block)

```yaml
status: high-risk-confirmed   # xác nhận 2026-11-02 bởi Hồng, xem §10
featureId: "G034"
caseCode: "PCHL"
lane: high-risk
flags: [security-test, data-integrity, regression-scope, flaky-risk]
hardGatesTriggered: [security-test]
watch: [multi-tenant-isolation, cross-service-e2e]   # nâng nếu API nhận ID hội thoại ngoài workspace là rủi ro thật (Q-16b) / nếu gán hàng loạt đi qua service riêng khác G003 UC-07
testDepth: "Happy/Edge/Error đủ BR + AC + exploratory + a11y + automation regression, confirm scope với user"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
traceAxes: "BR01-BR14 · AC-01..AC-37 (= nhãn AC-BRxx của BA, §2.2) · E01-E07 · AF01/AF02 · UI 10A-10D · PF-01..PF-04"
questions: 29   # 21 từ intake lần đầu + Q-22..Q-28 từ qa-test-case-writer + Q-29 từ reviewer (2026-11-02)
blockingQuestions: [Q-03, Q-06, Q-16]
reason: "Màn gán hàng loạt (tới 200 hội thoại) có hard gate security-test: tab ẩn + gọi URL/API bị từ chối (E01), nhân sự không dùng được Thay thế (E02, BR10), phạm vi dữ liệu theo TK Zalo / 'chưa gắn' (BR02). Thêm data-integrity (BR12 hai vế lỗi, Thay thế không khôi phục), regression-scope (thanh tab + G003 UC-07) và flaky-risk (realtime BR13, đồng thời, ngưỡng thời gian). 4 flag + 1 hard gate -> high-risk. multi-tenant-isolation và cross-service-e2e chỉ theo dõi vì spec không nêu cô lập giữa workspace và không nêu nhiều service. Lệch spec chính: G003 v1.11 chưa cho nhân sự gỡ (Đ-01), tên quyền chưa đồng bộ G002/G003 (Đ-02), phạm vi xem của nhân sự G034 BR02 vs G002 BR09 (Đ-03)."
nextAction:
  - "high-risk-confirmed (2026-11-02, Hồng) -> Phase 2-3 shift-left theo §10; chuyển Q-01...Q-29 cho BA/Dev song song"
  - "Ưu tiên BA: Q-03 (cột nhân sự, cross-TK), Q-02 (phạm vi xem của nhân sự), Q-06 (đồng thời), Q-04 (tên quyền), Q-05 (G003 chưa cập nhật), Q-29 (Thay thế với ô ▣). Ưu tiên Dev: Q-16 (API/URL), Q-08 (lỗi một phần), Q-17 (log), Q-01 (OQ01)"
  - "Case Q chặn: viết sẵn phần suy ra, phần còn lại ghi Chờ Q-nn (không giả định hàng loạt). Q-04 và Q-02 là hai điểm có thể thành giả định minh bạch nếu BA chưa trả lời"
  - "Báo thêm: tailieu/ có CR-005 (2) (viết lại 08/10, tên quyền khác bản cũ, G034 nay có file) -> rà lại INTAKE-CR-005 / TP-CR-005 (D7, Q-02, R4, tên quyền Assign). Không sửa trong intake này"
```

## 10. Quyết định gate high-risk

- **Ngày:** 2026-11-02. **Người quyết:** Hồng. **Quyết định:** chọn "Tiếp Phase 2–3 shift-left" → status `high-risk-confirmed`.
- **Phạm vi viết:** plan + case theo **G034 v1.2 + G002 + G003 + G020** (spec hiện hành trong `tailieu/`).
- **Case phụ thuộc Q-03 / Q-06 / Q-16:** viết đủ bước; cột Expected ghi `Chờ Q-nn`; **không tính vào độ phủ** (không tính phủ cho tới khi Q được trả lời).
- **Q-02 và Q-04:** áp **giả định minh bạch theo G034**, mỗi case ghi câu điều kiện:
  - Q-02: "Nếu BA xác nhận nhân sự chỉ thấy hội thoại gắn cho mình + chưa gán (G002 BR09, G017 BR03) thì case này đổi/bỏ."
  - Q-04: "Giả định quyền vào tab là **hoặc** (Quản lý tài khoản hoặc Phân công khách hàng, theo sơ đồ G034:92); nếu BA xác nhận khác thì case ma trận quyền đổi."
- **21 Q (Q-01…Q-21)** gửi BA/Dev **song song** với việc viết plan/case; không chờ trả lời mới bắt đầu. (Q-22…Q-29 bổ sung sau khi viết case / review, cùng cách xử lý: gửi song song.)
- Không đổi lane, flag, hard gate hay nội dung câu hỏi.

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-02 | QA (qa-intake-classifier) | Tạo intake lần đầu cho G034 v1.2: nguồn + AC-source, trục truy vết (BR01-BR14, AC-01..AC-37 ánh xạ nhãn BA, E01-E07, AF01/AF02, UI 10A-10D, PF-01..PF-04), flag + lane (high-risk: security-test hard gate + data-integrity + regression-scope + flaky-risk; theo dõi multi-tenant-isolation, cross-service-e2e), 7 điểm lệch với G002/G003/G008/G020/G017, 21 câu hỏi (3 CHẶN: Q-03, Q-06, Q-16), điều kiện dữ liệu, regression, danh sách viết được ngay. |
| 2026-11-02 | QA (theo yêu cầu orchestrator) | Hồng xác nhận gate high-risk: status `pending-confirmation` -> `high-risk-confirmed`; thêm §10 ghi quyết định; sửa dòng status và dòng nextAction đầu trong §9 cho khớp. Không đổi nội dung khác. |
| 2026-11-02 | QA (nguồn: qa-test-case-writer) | Bổ sung Q-22…Q-28 vào §7 (Q-22 và Q-28 MỘT PHẦN; Q-23…Q-27 KHÔNG CHẶN; tất cả BA); thêm Đ-08 (tên tuỳ chọn "chưa gắn nhân sự", gắn Q-24) vào §4; cập nhật bảng tóm tắt Q, dòng "Không viết / Chờ" ở §8, `questions: 28` và dòng nextAction đầu ở §9. Q-01…Q-21 và 3 Q CHẶN giữ nguyên. |
| 2026-11-02 | QA (nguồn: reviewer G034) | Bổ sung Q-29 (Thay thế với ô ▣ chưa chạm, MỘT PHẦN, BA); tổng Q = 29 (bảng tóm tắt §7, §8, `questions` và nextAction ở §9, chú thích §10). Sửa trích sơ đồ "Có quyền Quản lý tài khoản hoặc Phân công khách hàng?" từ `G034:93` thành `G034:92` (reviewer kiểm bằng Grep, dòng 92 là đúng) ở Đ-02 (§4), Q-04 (Trích, Đề xuất QA) và §10. |
