---
featureId: HRM-TIM-KIEM-NHAN-SU
caseCode: TKNS
title: "[HRM] Tối ưu tìm kiếm Danh sách Nhân sự — ưu tiên kết quả phù hợp (CR-NS-01)"
sourceDoc: "tailieu/outline-2026-12-17/[HRM]_Tối ưu tìm kiếm Danh sách Nhân sự.md (Change Request CR-NS-01, Mingi, 12/12/2026, Status Draft, Written by Đặng Quang Dũng, Priority Cao; Outline updatedAt 2026-12-17T04:45Z; đọc đủ dòng 1-199, trích HTK:<dòng>)"
specDependencies: "— (không có spec HRM Danh sách nhân sự / Nghỉ phép nhân sự trong repo; xem §4A)"
uiReference: "Wireframe tương tác (HTK:165) KHÔNG có trong repo; không có ảnh H3 ở tailieu/outline-2026-12-17/anh/"
createdBy: QA
createdAt: 2026-12-17
phase: "1 — intake & classification (metadata đồng bộ 17/12 sau Phase 3/8: design xong, review 91.33 pass)"
status: ok
lane: normal
caseFile: "wiki/qa/test-cases/HRM-TIM-KIEM-NHAN-SU.md (file chính: 130 case — nhóm A [TKNS_001]–[TKNS_109] = 109, nhóm B [TKNS_110]–[TKNS_130] = 21; part cũ ở _parts-HRM-TIM-KIEM-NHAN-SU/, bảng ID cũ → mới ở ID-MAP.md)"
testPlan: "wiki/qa/test-plans/TP-HRM-TIM-KIEM-NHAN-SU.md"
review: "wiki/qa/reviews/REVIEW-HRM-TIM-KIEM-NHAN-SU.md (91.33 pass)"
---

# INTAKE — HRM-TIM-KIEM-NHAN-SU Xếp hạng kết quả tìm kiếm nhân sự (Danh sách nhân sự + Nghỉ phép nhân sự)

> Phase 1 (qa-intake-classifier), run /qa-orchestrator 17/12/2026, dòng H3.
> **Quy ước:** `HTK:<dòng>` = dòng trong file nguồn. Tài liệu **đã đánh mã** BR-01…BR-07, AC-01…AC-14, CR-01…CR-04 → dùng nguyên mã của tài liệu, **không gán mã mới** (§2.1 chỉ là bảng ánh xạ mã ↔ dòng).
> **Quy ước project (brief `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` §1):** không có FEAT spine, không có `.project-config.yml` → config inline; discipline = qa (black-box); nền tảng web `*.gopany.test` (HRM); automation chưa cấu hình → chỉ design; không tick FEAT §4.4. AC trong tài liệu là AC-source, **không `blocked-no-ac`**.
> **Q chặn một nhóm case** → case viết đủ bước/dữ liệu, Expected ghi `Chờ Q-nn`, Note "KHÔNG tính phủ". **Q chặn toàn cục** → giả định minh bạch GA-nn (§9). Intake này **không có Q chặn toàn cục**.

## 1. Nguồn và AC-source (B1)

- **AC-source = có, dùng được.** 14 AC dạng "Tình huống → Kết quả mong đợi" (HTK:141-156, tên cột khác Given/When/Then nhưng đo được), 7 BR (HTK:46-123), bảng ví dụ 5 từ khóa với thứ tự kết quả cụ thể (HTK:129-135), Definition of Done (HTK:187-193). Đủ để suy ra kỳ vọng, đặc biệt BR-03 mức 1-5 và BR-04 nhóm 1-3 là quy tắc quyết định có thể dựng decision table.
- **Trạng thái tài liệu:** `Status: Draft`, Change Log trống, "Supervised by" trống (HTK:7-8, :195-199). Chưa Approved. Ưu tiên Cao, khách Mingi cần trước **30/12/2026** (HTK:16); phản ánh ở môi trường **work** 02/12/2026 (HTK:16) còn test của QA chạy trên `*.gopany.test`.
- **In Scope (HTK:29):** tìm kiếm, xếp hạng, phân trang tại **Danh sách nhân sự** (ba chế độ Lưới / Danh sách / Bảng) và tại **Nghỉ phép nhân sự** (dùng chung API).
- **Out of Scope (HTK:33):** thay đổi hồ sơ, quyền xem, tìm kiếm ở màn khác → không viết case. Quyền xem chỉ là **điều kiện lọc** (không verify việc cấp/đổi quyền).
- **Nội dung gạch ngang:** không có.
- **Không có** ảnh/Figma; wireframe HTML (HTK:165) không tải về được → mọi kỳ vọng UI (Q-10) chỉ theo chữ của tài liệu.

## 2. Trục truy vết

### 2.1 Bảng ánh xạ mã ↔ dòng nguồn (mã của tài liệu)

| Mã | Hạng mục | Nội dung rút gọn | Dòng |
|---|---|---|---|
| CR-01 | Thay đổi | Dùng 4 mức khớp họ tên, sau đó mới xét trường khác | HTK:39 |
| CR-02 | Thay đổi | Tên hiển thị là email xét như email, thuộc nhóm sau họ tên | HTK:40 |
| CR-03 | Thay đổi | Khớp tiền tố từ cuối; ưu tiên cụm cuối tên rồi đúng dấu cùng mức | HTK:41 |
| CR-04 | Thay đổi | Hai màn dùng chung API; áp dụng thống nhất; xếp hạng trước phân trang | HTK:42 |
| BR-01 | Chuẩn hóa và phạm vi tìm | 5 trường (họ tên, email, mã NS, chức vụ, phòng ban); trim + gộp khoảng trắng; không phân biệt hoa/thường/dấu, đ/Đ→d; giữ bản có dấu để hiển thị + xét đúng dấu; chỉ trả người được xem, đúng trạng thái và bộ lọc của màn | HTK:46-51 |
| BR-02 | Xác định họ tên | Tên chính = từ cuối; họ = từ đầu (≥2 từ); đệm = giữa; 1 từ chỉ có tên chính; 2 từ có họ + tên chính; tên hiển thị là email → xét như email, bỏ 4 mức họ tên; tên trống vẫn khớp trường khác; dữ liệu chỉ hiển thị email → dùng cả email làm khóa A–Z, hồ sơ trùng giữ riêng | HTK:53-64 |
| BR-03 | Từ khóa một từ | Mỗi người một lần ở mức tốt nhất; mức 1 tên chính trùng · 2 tên chính bắt đầu bằng · 3 họ/đệm trùng · 4 họ/đệm bắt đầu bằng · 5 trường khác (mã/email bắt đầu bằng toàn giá trị; chức vụ/phòng ban nguyên từ hoặc đầu từ); họ tên/chức vụ/phòng ban chỉ khớp đầu từ ("An" ≠ Lan, Văn); "Yến" ≠ họ Nguyễn / email thomnguyen@…; người khớp họ tên giữ mức 1-4; mức 5 một nhóm không thứ tự riêng | HTK:66-86 |
| BR-04 | Từ khóa nhiều từ | Khớp liền nhau, đúng thứ tự, bắt đầu đầu từ; từ trước từ cuối khớp nguyên từ, từ cuối nguyên từ hoặc tiền tố; "Hải y" khớp Hải Yến/Hải Yên, không khớp Hải Minh Yến; nhóm 1 cụm đến từ cuối · 2 cụm trước từ cuối · 3 chỉ trường khác; nhiều vị trí → chọn tốt nhất | HTK:88-100 |
| BR-05 | Đúng dấu và sắp xếp phụ | Mức → đúng dấu → A–Z (tên chính → họ → cụm đệm; thành phần trống đứng trước; trùng hết → ID tăng dần); từ khóa có dấu mới xét đúng dấu, không dấu thì bỏ qua; một phần khớp đúng dấu là đủ; khớp đầu từ chỉ so phần tiền tố; đúng dấu không đẩy mức thấp lên trước mức cao, cụm cuối tên vẫn trước cụm giữa | HTK:102-110 |
| BR-06 | Màn hình, bộ lọc, phân trang | Cùng logic hai màn; mỗi màn dùng quyền/bộ lọc/tập hợp lệ riêng; thứ tự xử lý quyền/lọc → khớp → mức tốt nhất → đúng dấu + A–Z → phân trang; đổi từ khóa/bộ lọc/số dòng → trang 1; tổng tính sau lọc+tìm; có từ khóa → sắp xếp Phù hợp nhất; bỏ từ khóa hoặc chỉ khoảng trắng → trở lại bộ lọc + sắp xếp trước khi tìm; đổi Lưới/Danh sách/Bảng giữ điều kiện + thứ tự | HTK:112-119 |
| BR-07 | Rỗng và lỗi | Rỗng → "Không tìm thấy nhân sự phù hợp"; gõ nhanh → chỉ hiển thị phản hồi của từ khóa mới nhất; lỗi → giữ từ khóa/bộ lọc, báo lỗi, cho thử lại | HTK:121-123 |
| AC-01 | Tìm "An" | 4 mức họ tên trước nhóm trường khác; mỗi hồ sơ một lần ở mức tốt nhất | HTK:143 |
| AC-02 | Tìm "Yến" | Lê Thị Yến, Nguyễn Thị Hải Yến trước Phạm Thị Yên cùng mức; họ Nguyễn / email thomnguyen@… không tự tạo kết quả | HTK:144 |
| AC-03 | Tìm "nv00" / tiền tố email | Mã/email bắt đầu bằng từ khóa, sau các kết quả họ tên nếu có | HTK:145 |
| AC-04 | Tìm chức vụ/phòng ban | Nguyên từ/đầu từ; "Kế toán" tìm được Phòng Kế toán, xếp sau nhóm họ tên | HTK:146 |
| AC-05 | Tên hiển thị là email hoặc tên trống | Bỏ qua xếp hạng họ tên, vẫn xét trường khác; email bắt đầu "an" đứng sau Lê Anh Tú khi tìm "an" | HTK:147 |
| AC-06 | Tìm "Hải y" | Khớp Hải Yến và Hải Yên liền nhau; loại Hải Minh Yến nếu không trường khác khớp | HTK:148 |
| AC-07 | Tìm "Hải Yến" | Nguyễn Thị Hải Yến trước Trần Hải Yến Nhi theo vị trí cụm | HTK:149 |
| AC-08 | Dấu / hoa-thường / khoảng trắng | Chuẩn hóa đúng; có/không dấu cùng tập khớp nhưng có thể khác thứ tự đúng dấu; hoa/thường + khoảng trắng thừa không đổi kết quả | HTK:150 |
| AC-09 | Cùng mức, cùng độ khớp dấu | Tên chính → họ → tên đệm → ID, ổn định qua các lần tìm | HTK:151 |
| AC-10 | Nhiều trang | Xếp hạng toàn bộ trước phân trang; mức cao nhất nằm đầu toàn bộ kết quả | HTK:152 |
| AC-11 | Hai màn | Cùng logic ranking trên API chung; giữ quyền và tập nhân sự hợp lệ của mỗi màn | HTK:153 |
| AC-12 | Đổi từ khóa/bộ lọc/số dòng/chế độ xem | Tính lại đúng kết quả và trang theo BR-06 | HTK:154 |
| AC-13 | Xóa từ khóa | Bỏ Phù hợp nhất, dùng lại bộ lọc/sắp xếp trước khi tìm | HTK:155 |
| AC-14 | Rỗng, lỗi, gõ nhanh | Đúng trạng thái; phản hồi cũ không ghi đè phản hồi mới | HTK:156 |
| UI-1…UI-4 | User Interface | UI-1 ô tìm hỗ trợ 5 trường (HTK:160) · UI-2 có từ khóa → Phù hợp nhất, tạm khóa lựa chọn sắp xếp khác, xóa từ khóa khôi phục lựa chọn trước (HTK:161) · UI-3 giữ cách hiển thị hồ sơ hiện hành, cập nhật số lượng + phân trang (HTK:162) · UI-4 Nghỉ phép dùng cùng thứ tự phù hợp (HTK:163). Không có mã trong tài liệu → case Trace ghi `UI` kèm dòng | HTK:158-163 |
| DoD | Definition of Done | Đạt AC-01…14 trên API chung + hai màn; đúng thứ tự họ tên → trường khác, vị trí cụm → đúng dấu → A–Z; hồ sơ hiển thị email xử lý đúng; quyền/lọc/phân trang áp dụng đúng thứ tự; kiểm dữ liệu khác dấu, trùng tên, cụm gõ dở, giữa/cuối tên, khớp nhiều trường | HTK:187-193 |

**Mã trùng chữ cần lưu ý:** "CR-NS-01" là Change ID (HTK:5); "CR-01…04" là dòng Change Details (HTK:39-42) — khác "BR-01…07". Test case Trace ghi BR/AC/UI; CR-nn chỉ dùng khi cần ghi nguồn thay đổi.

**Mã con đề xuất cho Trace (không phải mã mới của tài liệu, chỉ để planner/writer chia nhỏ):** `BR-03(M1)…(M5)` theo bảng mức HTK:70-76; `BR-03(F-mã|F-email|F-chức vụ|F-phòng ban)` theo bảng trường HTK:78-82; `BR-04(N1|N2|N3)` theo bảng thứ tự HTK:94-98. Writer ghi vào Trace cạnh BR-nn.

**Độ phủ BR ← AC:** BR-01 (AC-03, 04, 08, 11) · BR-02 (AC-05, 09) · BR-03 (AC-01, 02, 03, 04, 05) · BR-04 (AC-06, 07) · BR-05 (AC-02, 07, 08, 09) · BR-06 (AC-10, 11, 12, 13) · BR-07 (AC-14). **7/7 BR có ≥1 AC.**

### 2.2 Quy tắc có trong BR nhưng không có AC riêng → nhóm A, Trace ghi BR (đúng chữ tài liệu)

- BR-01: bốn mục chuẩn hóa riêng lẻ (trim đầu/cuối, gộp khoảng trắng giữa các từ, đ/Đ→d) — AC-08 chỉ nêu gộp chung (HTK:49-50).
- BR-01 HTK:50: **giữ bản có dấu để hiển thị** (kết quả hiển thị tên có dấu gốc, không hiển thị bản đã bỏ dấu).
- BR-01 HTK:51 + BR-06 HTK:115: chỉ trả người được xem, đúng trạng thái và bộ lọc của màn; tổng tính sau lọc và tìm (HTK:117).
- BR-02 HTK:61, :63, :64: tên 1 từ / 2 từ, tên trống khớp trường khác, khóa A–Z cả email, hồ sơ trùng giữ riêng.
- BR-03 HTK:84-86: "An" ≠ Lan/Văn; "Yến" ≠ Nguyễn / email thomnguyen; người khớp họ tên giữ mức 1-4; mức 5 một nhóm không thứ tự riêng.
- BR-03 bảng trường mức 5 HTK:80-82: mã "nv00" → NV001/NV002; email "an" → anbeohust19@…; chức vụ/phòng ban nguyên từ hoặc đầu từ.
- BR-04 HTK:90-92: liền nhau, đúng thứ tự, từ trước từ cuối nguyên từ; "Hải y" ví dụ khớp/không khớp.
- BR-05 HTK:106-110: từ khóa không dấu bỏ bước đúng dấu; khớp đầu từ chỉ so phần tiền tố; thành phần trống đứng trước; trùng hết → ID tăng; đúng dấu không vượt mức.
- BR-06 HTK:116, :117, :118, :119: thứ tự xử lý; trang 1 khi đổi từ khóa/bộ lọc/số dòng; khoảng trắng thuần = không từ khóa; đổi chế độ xem giữ điều kiện + thứ tự.
- UI HTK:161 (khóa sắp xếp khác, khôi phục khi xóa từ khóa) và HTK:162 (cập nhật số lượng + phân trang): AC-13 chỉ nêu "bỏ Phù hợp nhất".
- Bảng ví dụ HTK:129-135: 5 từ khóa × danh sách thứ tự cụ thể → dùng làm bộ dữ liệu chuẩn (GA / §5), Trace ghi BR + dòng ví dụ.

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Có? | Lý do (bám nội dung thực) |
|---|---|---|
| `data-integrity` | Không | Chỉ đọc/xếp hạng, không tính tiền/tồn/số dư/migration, không ghi dữ liệu (CR: HTK:39-42) |
| `security-test` | **Có (mềm)** | Kết quả/tổng số phải chỉ gồm người được xem, quyền + bộ lọc áp **trước** ranking và phân trang (HTK:51, :115-116, AC-11 HTK:153, DoD HTK:191) → cần test rò rỉ qua kết quả và tổng số. **Không đổi permission/auth flow** (Out of Scope HTK:33) nên không chạm hard gate |
| `regression-scope` | **Có** | Đụng ô tìm kiếm của Danh sách nhân sự (luồng đã ship, 3 chế độ xem) và Nghỉ phép nhân sự dùng chung API (HTK:14, :29, :42) → regression bộ lọc / sắp xếp / phân trang / chế độ xem cả hai màn |
| `cross-service-e2e` | Không | Một API chung phục vụ hai màn (HTK:42), không phải flow xuyên nhiều BE service |
| `multi-tenant-isolation` | Không | Tài liệu không nêu cô lập workspace/tenant là điều kiện đúng-sai; "quyền xem" là phạm vi nhân sự trong workspace, không phải ranh giới tenant |
| `flaky-risk` | **Có** | Gõ nhanh → race giữa các phản hồi (BR-07 HTK:123, AC-14 HTK:156); kết quả phụ thuộc async + thứ tự tie-break ổn định (AC-09 HTK:151) |
| `no-ac-source` | Không | Đủ AC (§1) |

**Số flag (ngoài no-ac-source) = 3** (`security-test`, `regression-scope`, `flaky-risk`). **Hard gate trigger = 0.**
Kể cả không tính `security-test` (cờ mềm) thì 2 cờ → vẫn `normal`; kết luận không nhạy với cách tính cờ này.

**Lane = `normal`** → Test depth = **Happy / Edge / Error phủ đủ mọi AC** (không bắt buộc exploratory + a11y + automation regression + confirm scope như high-risk). Status = `ok` → parent đi tiếp Phase 2 (qa-test-planner), không cần dừng xin xác nhận lane.

**Không có mâu thuẫn flag** giữa claim FEAT và nội dung thực (không có FEAT claim).

### 3.1 Loại test đề xuất (B5)

| Test type | Bật? | Lý do |
|---|---|---|
| `acceptance` | Có | Mọi BR/AC/ví dụ |
| `system` | Có | Stateful trong một màn: từ khóa × bộ lọc × sắp xếp × phân trang × chế độ xem (BR-06) |
| `e2e` | Có (nhẹ) | UI ↔ API chung ở hai màn (AC-11); không cross-service |
| `regression` | Có | `regression-scope` — hành vi hiện có của hai màn khi không có từ khóa (AC-13, BR-06 HTK:118) |
| `exploratory` | Có (ngắn) | `flaky-risk` — gõ nhanh, dữ liệu tên lạ, phiên timing |
| `perf-smoke` | Có (smoke) | Ranking toàn bộ trước phân trang trên tập lớn (AC-10) + phản hồi khi gõ nhanh; chỉ smoke, không đặt ngưỡng vì tài liệu không nêu SLA (Q-12) |
| `a11y` | Không đề xuất | Lane normal; thay đổi UI nhỏ (nhãn Phù hợp nhất + khóa sắp xếp), không chạm critical flow. Nếu BA muốn thì thêm 1-2 case nhóm B về trạng thái khóa (Q-10) |

### 3.2 Skills gợi ý (B6)

`qa-test-design` (decision table cho mức 1-5 × nhóm cụm 1-3, boundary, equivalence, pairwise) · `qa-test-data` (fixture tên khác dấu / trùng tên / email-name / mã NV / nhiều trang) · `qa-api-test` (API chung — nếu Dev cho gọi trực tiếp để đối chiếu thứ tự, xem §6) · `qa-test-types` · `qa-defect` · `qa-exit-criteria`. Không dùng `qa-e2e-playwright` (automation chưa cấu hình).

## 4. Điểm vênh nội bộ tài liệu

| # | Điểm vênh | Dòng | Xử lý |
|---|---|---|---|
| Đ-01 | **AC-12** gom "chế độ xem" vào nhóm "tính lại đúng kết quả **và trang** theo BR-06", nhưng BR-06 chỉ yêu cầu về **trang 1** khi đổi từ khóa/bộ lọc/số dòng; đổi Lưới/Danh sách/Bảng chỉ "giữ cùng điều kiện và thứ tự" — không nói về trang | HTK:117, :119, :154 | Q-03 |
| Đ-02 | BR-05 nói "Trong cùng mức … ưu tiên đúng dấu" nhưng với từ khóa nhiều từ không nói đúng dấu tính trên từng từ hay toàn cụm; ví dụ HTK:137 chỉ nêu trường hợp nhập đủ "Hải Yến" | HTK:106-107, :137 | Q-04 |
| Đ-03 | BR-02 "giữ các hồ sơ **trùng tên** thành bản ghi riêng" đặt trong câu về hồ sơ chỉ hiển thị email — không rõ "trùng tên" là trùng email hay trùng tên người | HTK:64 | Q-06 |
| Đ-04 | Ví dụ "Kế toán": "Người có **họ tên** khớp cụm" đứng trước người chỉ khớp chức vụ/phòng — dữ liệu ví dụ không nêu tên người nào chứa "Kế toán" | HTK:134 | Q-13 |
| Đ-05 | Tài liệu không giới hạn độ dài tối thiểu/tối đa từ khóa; khác Z06 (tối thiểu 2 ký tự) — chỉ tham khảo, không lật | HTK:49 so ZTN:74 | Q-08 |

(Các ví dụ HTK:131-135 được kiểm lại với BR-03/04/05 và **khớp nhau**: "An" → mức 1,2,3,4,5; "Yến" → Yến/Yên cùng mức 1 sau đó Trần Yến Nhi mức 3; "Hải y" → Yên trước Yến vì cùng nhóm cụm cuối, "y" không dấu bỏ bước đúng dấu rồi A–Z. Không phát hiện mâu thuẫn trong ví dụ.)

## 4A. Ảnh hưởng chéo (grep `tailieu/` + `wiki/qa/test-cases/`, trừ danh sách cấm brief §5)

| # | Đối tượng | Kết quả rà | Tác động |
|---|---|---|---|
| 1 | Spec HRM Danh sách nhân sự / Nghỉ phép nhân sự trong `tailieu/` | **Không có** file nào. Chỉ có 3 hit cụm "Danh sách nhân sự" nhưng ở ngữ cảnh Zalo: `tailieu/G002 - Chia sẻ tài khoản Zalo cho Staff.md:71`, `:275`; `tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md:538` (danh sách nhân sự phụ trách hội thoại) | Không liên quan; **không có logic cũ bị lật**. Hành vi hiện hành của hai màn (bộ lọc, sắp xếp, phân trang, trạng thái, quyền) **không có tài liệu** → baseline phải quan sát trên môi trường test (GA-06, Q-02) |
| 2 | Test case hiện có trong `wiki/qa/test-cases/` | Không có file HRM / nhân sự. Hit duy nhất `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG.md:161-164` là "Danh sách nhân sự phụ trách" (Zalo) | **Không case hiện có bị ảnh hưởng** |
| 3 | H1 `[HRM][Dự án][CR]_Chuyển bước tác vụ bằng dropdown.md`, H2 `[HRM][Dự án][CR]_Mở tác vụ theo 3 dạng hiển thị.md` (cùng thư mục `tailieu/outline-2026-12-17/`) | grep "nhân sự / Nghỉ phép / Phù hợp nhất" = 0 hit | Khác module (Dự án–Kanban), không phụ thuộc chéo. Chỉ chung môi trường HRM |
| 4 | Tiền lệ chuẩn hóa tìm kiếm ở module khác | `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung tìm kiếm nhóm chung theo tên thành viên.md:74` (BR-01 trim + gộp khoảng trắng + không phân biệt hoa/dấu, tối thiểu 2 ký tự) và `:121` (AC-29: **không** gộp khoảng trắng giữa các từ để tạo kết quả khớp); `tailieu/G017 - Tìm kiếm hợp nhất (2).md:286` (BR15 không dấu vẫn ra có dấu) | **Chỉ tham khảo, KHÔNG áp sang H3.** Khác biệt cần tránh nhầm: H3 gộp khoảng trắng liên tiếp (HTK:49), Z06 AC-29 nói khác cho một popover cụ thể; H3 không nêu độ dài tối thiểu (Q-08) |
| 5 | Wireframe tương tác (HTK:165) | Không có trong repo (glob `**/*Wireframe*` trong `tailieu/` = 0) | Q-10; không suy UI ngoài chữ tài liệu |

Kết luận: H3 là feature **độc lập trong repo**, không phát hiện phụ thuộc chéo hoặc case phải sửa.

## 5. Môi trường và dữ liệu test cần có

- Web HRM `*.gopany.test`, module Nhân sự → màn **Danh sách nhân sự** (3 chế độ Lưới/Danh sách/Bảng) và màn **Nghỉ phép nhân sự**.
- Tài khoản: Admin Workspace, quản lý, hành chính nhân sự (HTK:184) + **ít nhất 1 tài khoản có quyền xem hẹp hơn** (để thấy nhân sự bị loại) và **1 tài khoản không có quyền** vào màn (vai trò cụ thể chờ Q-02).
- **Bộ dữ liệu chuẩn từ bảng ví dụ (HTK:131-135), đúng tên có dấu:**
  - Nhóm "An": Đỗ Văn An · Nguyễn Văn Anh · Trần An Bình · Lê Anh Tú · hồ sơ tên hiển thị `anbeohust19@gmail.com` · bẫy: tên chứa Lan, Văn (không khớp "An" riêng).
  - Nhóm "Yến": Lê Thị Yến · Nguyễn Thị Hải Yến · Phạm Thị Yên · Trần Yến Nhi · Nguyễn Thị Thơm (email `thomnguyen@…`, bẫy họ Nguyễn / email).
  - Nhóm mã: NV001, NV002 (+ 1 mã khác không bắt đầu bằng "nv00").
  - Nhóm cụm: Lê Hải Yên · Nguyễn Thị Hải Yến · Trần Hải Yến Nhi · Nguyễn Hải Minh Yến.
  - Nhóm chức vụ/phòng ban: nhân sự thuộc "Phòng Kế toán" (và 1 người có họ tên chứa từ Kế toán nếu BA xác nhận Q-13); nhân sự có chức vụ nhiều từ.
  - Nhóm sort phụ: ≥ 2 người cùng tên chính + họ khác; cùng tên chính + họ cùng + đệm khác; trùng hết (khác ID); tên 1 từ; tên trống; hai hồ sơ cùng tên hiển thị email; tên có chữ Đ/đ.
  - Nhóm phân trang: **> 1 trang** ở số dòng/trang nhỏ nhất, trong đó mức tốt nhất nằm cuối nếu xếp theo A–Z mặc định (để chứng minh ranking trước phân trang, AC-10).
  - Nhóm quyền/bộ lọc: nhân sự khớp từ khóa nhưng bị loại bởi bộ lọc / trạng thái / quyền xem.
- Công cụ: DevTools throttling để tạo trễ không đồng đều giữa hai request (BR-07), chặn request để tạo lỗi.

## 6. Black-box được vs cần Dev hỗ trợ

| Việc | Black-box (UI) | Cần Dev |
|---|---|---|
| Thứ tự kết quả theo mức/cụm/đúng dấu/A–Z | Được (so danh sách hiển thị) | Nếu UI không hiện ID/mã thì tie-break "ID tăng dần" (HTK:108, AC-09) khó đo → Q-11 |
| Ranking trước phân trang | Được (tập > 1 trang, so trang 1/cuối) | — |
| Cùng logic hai màn | Được (hai màn cùng bộ dữ liệu) | Xác nhận "API chung" nếu muốn đo trực tiếp |
| Quyền/bộ lọc áp trước ranking | Được bằng tài khoản quyền hẹp so với baseline không từ khóa | Danh sách quyền xem từng vai (Q-02) |
| Gõ nhanh / lỗi | Được bằng throttling + chặn request | Debounce, timeout, nội dung thông báo lỗi (Q-12) |
| Collation A–Z tiếng Việt, thanh điệu | Chỉ đo qua ví dụ (Yên < Yến) | Chuẩn collation cho các cặp còn lại (Q-07) |

## 7. Regression cần canh

- Hai màn khi **không** có từ khóa: bộ lọc, sắp xếp lựa chọn, phân trang, số dòng/trang, 3 chế độ xem, tổng số (AC-13, BR-06 HTK:118).
- Khôi phục lựa chọn sắp xếp trước đó sau khi xóa từ khóa (HTK:161).
- Hiển thị hồ sơ "giữ cách hiển thị hiện hành" (HTK:162): thẻ Lưới / hàng Danh sách / cột Bảng không đổi bố cục.
- Màn Nghỉ phép nhân sự: các chức năng khác ngoài tìm kiếm nhân sự (HTK:163) — chỉ smoke vì Out of Scope.

## 8. Câu hỏi làm rõ cho BA (Q-xx)

Ký hiệu: **[CHẶN toàn cục]** = cần GA; **[MỘT PHẦN]** = một nhóm case ghi `Chờ Q-nn`; **[KHÔNG CHẶN]** = đã có GA hoặc nhóm B.
**Tổng: 13 Q — 0 chặn toàn cục · 7 chặn một phần (Q-01, 02, 03, 04, 06, 08, 10) · 6 không chặn (Q-05, 07, 09, 11, 12, 13).**

| Q | Câu hỏi | Mức | Dòng | Hướng xử lý tạm |
|---|---|---|---|---|
| Q-01 | **Màn Nghỉ phép nhân sự** hoàn toàn không được mô tả: vào từ đâu; ô tìm nhân sự nằm ở đâu (ô tìm trong danh sách hay bộ chọn nhân sự khi tạo/duyệt đơn); có đủ 3 chế độ xem, có lựa chọn "Phù hợp nhất", có phân trang, có bộ lọc nào; "tập nhân sự hợp lệ" của màn là gì | MỘT PHẦN (khoảng 6-8 case phần Nghỉ phép: AC-11, UI-4, BR-06 hai màn) | HTK:14, :29, :114-115, :153, :163 | Expected "thứ tự giống Danh sách nhân sự trên cùng tập dữ liệu"; chi tiết vị trí/UI/bộ lọc `Chờ Q-01` |
| Q-02 | Quyền xem và trạng thái nhân sự hợp lệ của **từng màn**: vai nào xem được ai (toàn workspace / theo phòng ban / chỉ mình), trạng thái nào (đang làm, nghỉ việc, chưa kích hoạt…) hiển thị mặc định ở Danh sách nhân sự và ở Nghỉ phép | MỘT PHẦN (case security + lọc: khoảng 5-6) | HTK:51, :115, :153, :184 | GA-06: lấy baseline từ hành vi hiện hành của màn; Expected so với "danh sách không từ khóa đã lọc"; ma trận vai tuyệt đối `Chờ Q-02` |
| Q-03 | Đổi **chế độ xem** (Lưới/Danh sách/Bảng) có về trang 1 hay giữ trang hiện tại? AC-12 liệt kê chế độ xem trong nhóm "tính lại … trang theo BR-06" nhưng BR-06 không đưa chế độ xem vào danh sách về trang 1 | MỘT PHẦN (2-3 case) | HTK:117, :119, :154 | Expected chỉ khẳng định phần tài liệu nêu (giữ điều kiện + thứ tự); số trang `Chờ Q-03` |
| Q-04 | **Đúng dấu với từ khóa nhiều từ / trộn dấu:** (a) "Hải Yến" vs "Hải Yên": đúng dấu xét theo từng từ hay toàn cụm; (b) từ khóa trộn như "Hai Yến" (đầu không dấu, cuối có dấu); (c) tên khớp đúng dấu ở từ đầu nhưng sai ở từ cuối | MỘT PHẦN (3-4 case) | HTK:106-107, :137 | GA-04; các trường hợp (b), (c) `Chờ Q-04` |
| Q-05 | Nhận diện "tên đang hiển thị là địa chỉ email": theo dạng `local@domain.tld` nguyên tên? Tên có chứa email kèm chữ khác ("An (an@x.com)") hay chỉ có "@" không hợp lệ thì xử lý theo họ tên hay email? | KHÔNG CHẶN → GA-02 | HTK:62, :147 | GA-02 |
| Q-06 | (a) BR-02 "hồ sơ **trùng tên** giữ bản ghi riêng": trùng email hay trùng tên? Hai hồ sơ cùng tên hiển thị email phải ra thành hai dòng? (b) Trong cùng mức 5 (hoặc cùng nhóm), hồ sơ tên=email dùng "cả email" làm khóa A–Z còn người khác dùng tên chính → họ → đệm: **so sánh chéo hai loại khóa này thế nào** (email "an…" đứng trước hay sau người có tên chính bắt đầu bằng chữ khác)? | MỘT PHẦN (case A–Z hỗn hợp: khoảng 2-3) | HTK:64, :108 | (a) viết case hai hồ sơ trùng giữ hai dòng (đúng chữ); (b) `Chờ Q-06` |
| Q-07 | Chuẩn **A–Z tiếng Việt**: thứ tự chữ cái (a ă â … d đ …), thứ tự thanh điệu (ngang, huyền, hỏi, ngã, sắc, nặng), ký tự không phải chữ cái (số, dấu gạch) đứng đâu | KHÔNG CHẶN → GA-03 | HTK:108, :109, :135 | GA-03 |
| Q-08 | **Từ khóa đặc biệt:** độ dài tối thiểu (1 ký tự có tìm không) / tối đa; ký tự đặc biệt và ký tự thay thế của truy vấn (phần trăm, gạch dưới, dấu gạch chéo ngược); dấu nối/chấm/nháy trong tên ("Nguyễn Văn A-B"); số trong tên; Unicode dựng sẵn vs tổ hợp (NFC/NFD); khoảng trắng không ngắt (nbsp); tên trong hồ sơ có khoảng trắng thừa có được chuẩn hóa như từ khóa không | MỘT PHẦN (nhóm B ~6-8 case) | HTK:49-50 | Case nhóm B, Expected `Chờ Q-08` trừ phần tài liệu đã nêu rõ (trim/gộp/hoa-thường) |
| Q-09 | Một nhân sự có **nhiều chức vụ / nhiều phòng ban** (hoặc không có): khớp bất kỳ giá trị nào? Hiển thị một lần (BR-03 "mỗi nhân sự một lần") | KHÔNG CHẶN → GA-05 | HTK:68, :82 | GA-05 |
| Q-10 | **UI Phù hợp nhất:** là một lựa chọn trong dropdown sắp xếp (tự chọn + disable các lựa chọn khác) hay nhãn riêng; khi không có từ khóa, "Phù hợp nhất" có hiện/chọn được không; chế độ **Bảng** (tiêu đề cột bấm để sắp xếp) có bị khóa không; đổi bộ lọc khi đang có từ khóa thì "lựa chọn trước đó" được khôi phục là cái nào; hiển thị số lượng/ phân trang cập nhật ở đâu. Wireframe (HTK:165) không có trong repo | MỘT PHẦN (3-5 case UI-2/UI-3) | HTK:118, :155, :161-163, :165 | Expected theo chữ tài liệu (khóa lựa chọn khác, khôi phục khi xóa); chi tiết hiển thị `Chờ Q-10` |
| Q-11 | "**ID nhân sự** tăng dần" là ID nào (khóa nội bộ hay mã nhân sự)? QA quan sát thế nào khi giao diện không hiện ID? | KHÔNG CHẶN — Dev | HTK:108, :151 | Case tie-break trùng hết viết ở nhóm A; cách đo ghi Note (Dev cung cấp ID hoặc thứ tự tạo hồ sơ) |
| Q-12 | **Gõ nhanh và lỗi:** debounce bao nhiêu ms; nội dung thông báo lỗi và nút "thử lại" (chữ cụ thể); thử lại giữ từ khóa/bộ lọc/trang; mốc hiệu năng chấp nhận (nếu có) cho perf-smoke | KHÔNG CHẶN — Dev/BA | HTK:123, :156 | Expected theo chữ tài liệu (giữ từ khóa/bộ lọc, báo lỗi, cho thử lại); chữ cụ thể không kiểm; perf-smoke không đặt ngưỡng |
| Q-13 | Ví dụ "Kế toán": (a) "người có **họ tên** khớp cụm" là ví dụ thật hay nhầm với chức vụ/phòng; (b) từ khóa nhiều từ trên chức vụ/phòng ban chỉ có một nhóm (không phân cụm cuối/giữa) theo HTK:98, xác nhận | KHÔNG CHẶN | HTK:82, :98, :134 | Viết (b) theo chữ; (a) dùng bộ dữ liệu tự dựng, ghi Note |

## 9. Giả định minh bạch (GA)

> Intake này không có Q chặn toàn cục, GA dưới đây chỉ để case không phải `Chờ` hàng loạt ở các điểm tài liệu chưa nói rõ. Hồng/BA duyệt hoặc sửa trước Phase 3.

| GA | Nội dung giả định | Q liên quan | Case ghi GA |
|---|---|---|---|
| GA-01 | Họ tên tách từ theo khoảng trắng sau chuẩn hóa; dữ liệu test chỉ dùng chữ cái (dấu nối/số/ký tự đặc biệt không đưa vào nhóm A) | Q-08 | Mọi case nhóm A về mức 1-5 |
| GA-02 | "Tên hiển thị là email" = **toàn bộ** tên có dạng `local@domain.tld` hợp lệ | Q-05 | AC-05, BR-02, BR-03 mức 5 email |
| GA-03 | A–Z theo chuẩn tiếng Việt: a < ă < â < b … d < đ …; thanh điệu ngang < huyền < hỏi < ngã < sắc < nặng (khớp ví dụ Yên < Yến, HTK:135) | Q-07 | AC-09, BR-05 A–Z |
| GA-04 | "Đúng dấu" với từ khóa nhiều từ = **toàn bộ phần đã khớp** giữ đúng dấu của từ khóa (khớp ví dụ nhập đủ "Hải Yến", HTK:137) | Q-04 | BR-05 nhiều từ |
| GA-05 | Nhân sự nhiều chức vụ/phòng ban khớp nếu **bất kỳ** giá trị nào khớp, vẫn hiển thị một lần | Q-09 | AC-04, BR-03 mức 5 |
| GA-06 | Tập nhân sự hợp lệ/quyền/bộ lọc của mỗi màn lấy theo **hành vi hiện hành** của màn đó; kỳ vọng so với baseline "danh sách không từ khóa, cùng bộ lọc" rồi lọc theo từ khóa, không giả định ma trận quyền tuyệt đối | Q-01, Q-02 | BR-01 quyền, BR-06, AC-11 |

## 10. Rủi ro

- **Tổ hợp quy tắc nhiều:** 5 mức × 3 nhóm cụm × đúng dấu × A–Z × email-name → dễ sót tổ hợp; cần decision table ở plan.
- **Ranking sau phân trang (lỗi thực tế hay gặp):** nếu Dev xếp theo trang thay vì toàn bộ, lỗi chỉ lộ khi dữ liệu > 1 trang (AC-10).
- **Đúng dấu bị đẩy vượt mức** (BR-05 HTK:110) và "một lần ở mức tốt nhất" (HTK:68) là hai điểm cài đặt dễ sai.
- **Race gõ nhanh** (AC-14) khó tái hiện, cần throttling → case flaky phải ghi rõ bước tạo trễ.
- **Tài liệu Draft + deadline 30/12/2026** (HTK:7, :16): kỳ vọng có thể đổi trước phát hành; Q-01 (Nghỉ phép) chưa có mô tả màn.
- Ví dụ trong tài liệu dùng tên người thật-giống (Mingi phản ánh): khi dựng dữ liệu test dùng tên giả theo ví dụ, không dùng dữ liệu khách.

## 11. Viết được ngay (không chờ BA)

BR-01 (trừ phần quyền chi tiết), BR-02, BR-03 mức 1-5 + bảng trường, BR-04 nhóm 1-3 + ví dụ, BR-05 (trừ Q-04/Q-06b/Q-07 ngoài ví dụ), BR-06 (trừ Q-03, Q-10, phần Nghỉ phép), BR-07, AC-01…AC-10, AC-13, AC-14, bảng ví dụ HTK:129-135. Ước **~100 case** viết đủ Expected; **~25 case** có `Chờ Q-nn` một phần. **Thực tế (file case chính, 17/12):** nhóm A 109 case, trong đó 23 có `Chờ Q-nn` (+ 11 case khẳng định theo giả định Q-17); nhóm B 21 case, 16 có `Chờ Q-nn` hoặc `❓ Cần chốt`.

## 12. Ước lượng số case và chia part

| Nhóm | Phạm vi | Ước case |
|---|---|---|
| BR-01 | 5 trường tìm (5), chuẩn hóa từng quy tắc (6), hiển thị giữ dấu (1), quyền/trạng thái/bộ lọc (4) | ~16 |
| BR-02 | tên chính/họ/đệm (4), 1 từ + 2 từ (2), tên=email (3), tên trống (2), khóa A–Z email + trùng (2) | ~13 |
| BR-03 | mức 1-5 (5), thứ tự giữa các mức + một lần mỗi người (3), bảng trường mức 5 (4), phủ định "An" ≠ Lan/Văn, "Yến" ≠ Nguyễn/email (3), giữ mức họ tên dù khớp trường khác + mức 5 không thứ tự riêng (2), ví dụ An/Yến/nv00/Kế toán (4) | ~21 |
| BR-04 | liền nhau + đúng thứ tự (3), nguyên từ trước từ cuối + tiền tố cuối (3), nhóm 1/2/3 (3), Hải y/Hải Yến (4), vị trí tốt nhất (1), chức vụ/phòng ban nhiều từ (2) | ~16 |
| BR-05 | mức → đúng dấu → A–Z (4), từ khóa có/không dấu (3), tiền tố (2), một phần khớp đúng dấu (1), A–Z tên chính/họ/đệm (3), thành phần trống + ID (3), đúng dấu không vượt mức (2) | ~18 |
| BR-06 + UI | hai màn (4), quyền/bộ lọc (4), thứ tự xử lý (3), trang 1 + tổng (4), Phù hợp nhất khóa/khôi phục (4), khoảng trắng thuần (1), 3 chế độ xem (3), AC-10 phân trang (3) | ~26 |
| BR-07 | rỗng, gõ nhanh, lỗi + thử lại | ~7 |
| Nhóm B | ký tự đặc biệt/độ dài/Unicode (Q-08), exploratory gõ nhanh, perf-smoke, regression hai màn | ~10 |
| **Tổng** | | **~125–135 case** (nhóm A ~110, nhóm B ~15-20) — **thực tế 130 case: nhóm A 109, nhóm B 21** |

**Chia part (trần ~55 case/part): cần chia, 3 part** *(ước ban đầu ở Phase 1; thực tế TP §7 chia 4 part rồi gộp lại)*
- **P1 — Chuẩn hóa + họ tên + một từ khóa:** BR-01, BR-02, BR-03 (~50).
- **P2 — Nhiều từ khóa + đúng dấu/A–Z:** BR-04, BR-05 (~34-36).
- **P3 — Màn hình, phân trang, rỗng/lỗi, nhóm B:** BR-06, UI, BR-07, regression, nhóm B (~43).

Mã case `[TKNS_001]…` liên tục qua các part. Trace mỗi case ghi BR (+ AC nếu có, + `UI` kèm dòng, + GA-nn khi dùng giả định).

**Thực tế (17/12):** 4 part (P1 32 A · P2 30 A · P3 31 A + 1 B · P4 13 A + 20 B) đã gộp thành **file chính** `wiki/qa/test-cases/HRM-TIM-KIEM-NHAN-SU.md`, đánh số lại liên tục: nhóm A `[TKNS_001]`–`[TKNS_109]` (gồm 3 case thêm sau review `[TKNS_107]`–`[TKNS_109]`), nhóm B `[TKNS_110]`–`[TKNS_130]`. Bảng ID cũ → mới: `wiki/qa/test-cases/_parts-HRM-TIM-KIEM-NHAN-SU/ID-MAP.md`. Dải 001–260 trong TP §7 chỉ là dải dành riêng lúc lập kế hoạch, không còn dùng.

## 13. Kết quả intake (output block)

```yaml
status: ok
featureId: "HRM-TIM-KIEM-NHAN-SU"
lane: normal
flags: [security-test, regression-scope, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ AC (không bắt buộc exploratory + a11y + automation regression + confirm scope)"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-data, qa-api-test, qa-test-types, qa-defect, qa-exit-criteria]
requirements: "BR-01…BR-07 (7), AC-01…AC-14 (14), CR-01…CR-04, UI-1…UI-4 (không mã), DoD — mã gốc của tài liệu, không gán mới"
questions: "13 (0 chặn toàn cục, 7 chặn một phần: Q-01, 02, 03, 04, 06, 08, 10; 6 không chặn)"
assumptions: "GA-01…GA-06"
estimate: "~125-135 case, 3 part (P1 ~50, P2 ~35, P3 ~43) — thực tế (17/12): 130 case trong file chính HRM-TIM-KIEM-NHAN-SU.md (A TKNS_001–109 = 109, B TKNS_110–130 = 21), 4 part gộp; questions thực tế 21 (xem §14)"
reason: "Tìm kiếm/xếp hạng chỉ đọc, không đổi dữ liệu hay quyền; 3 cờ (quyền xem áp trước ranking, regression hai màn dùng chung API, race gõ nhanh), 0 hard gate → normal. Tài liệu Draft; màn Nghỉ phép nhân sự chưa được mô tả."
nextAction:
  - "ok → parent gọi qa-test-planner (Phase 2); không cần dừng xin xác nhận lane"
  - "báo Hồng: tài liệu Draft, wireframe không có trong repo, Q-01 (Nghỉ phép nhân sự) + Q-02 (quyền xem) cần BA/Dev trả lời trước khi chốt các case Chờ"
```

## Lịch sử cập nhật

- 2026-12-17: tạo intake (Phase 1, run /qa-orchestrator OUTLINE-1712, dòng H3).
- 2026-12-17: đồng bộ metadata sau Phase 3/8 — front matter trỏ file case chính (130 case: A `[TKNS_001]`–`[TKNS_109]`, B `[TKNS_110]`–`[TKNS_130]`); §11–§13 thêm số thực tế; §14 đồng bộ Q-14…Q-21 theo bảng "Câu hỏi cần chốt" của file case (mở rộng Q-15 thêm cặp d/đ, danh sách case Q-17 = 20 case, số nhóm B mới). Không đổi phạm vi, BR/AC, GA, phân tích.

## 14. Q bổ sung từ Phase 3 (17/12)

> Phát sinh khi viết test case (4 part), gán mã chính thức ở bước gộp. Case liên quan theo ID của **file case chính** `wiki/qa/test-cases/HRM-TIM-KIEM-NHAN-SU.md` (130 case: nhóm A `[TKNS_001]`–`[TKNS_109]`, nhóm B `[TKNS_110]`–`[TKNS_130]`; bảng ID part → ID file chính: `wiki/qa/test-cases/_parts-HRM-TIM-KIEM-NHAN-SU/ID-MAP.md`). **Đồng bộ 17/12 theo bảng "Câu hỏi cần chốt" của file case chính** (sau review 91.33 pass: nhóm B đổi số `[TKNS_107]…[TKNS_127]` → `[TKNS_110]…[TKNS_130]`, thêm 3 case nhóm A `[TKNS_107]`–`[TKNS_109]`). Mục này chỉ thêm, không sửa §1–§13. Không có GA mới; Q-15 làm rõ phạm vi GA-03. **Tổng Q sau Phase 3 = 21** (13 ở §8 + Q-14…Q-21): chặn một phần thêm Q-15 và Q-18 (1 case nhóm B); còn lại không chặn.

| Q | Mã tạm | Mức | Câu hỏi | Dòng | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-14 | Q-P1-01 | Không chặn | Mỗi hồ sơ trong danh sách (Lưới / Danh sách / Bảng) hiển thị những trường nào (mã nhân sự, email)? Hồ sơ tên trống hiển thị gì ở cột/thẻ tên? QA cần nhận diện hồ sơ tên trống (SD-37) và hai hồ sơ trùng họ tên (SD-32, SD-33) mà không dựa vào ID nội bộ | HTK:63, :64, :162 | [TKNS_010], [TKNS_017], [TKNS_018], [TKNS_107] — chỉ ảnh hưởng cách đối chiếu khi chạy |
| Q-15 | Q-P2-01 | Chặn một phần | Mở rộng Q-07 / GA-03: A–Z tiếng Việt (1) so chữ cái gốc trước rồi mới xét dấu phụ, hay (2) coi ă/â/đ/ê/ô/ơ/ư là chữ cái riêng ngay ở lần so đầu? Trên seed hai cách cho kết quả khác nhau ở cặp **u/ư** ("Hương"/"Huyền": cách 1 Hương → Huyền, cách 2 Huyền → Hương) **và cặp d/đ** (họ nhóm NAM: cách 1 Đào → Đinh → Đỗ → Dương, cách 2 Dương → Đào → Đinh → Đỗ). GA-03 chỉ liệt kê a < ă < â, d < đ và thứ tự thanh điệu. TP §3.3 hàng `Kế toán` (`TP:121`) theo cách 1, TP §3.2 thứ tự họ nhóm NAM (`TP:106`) theo cách 2 → hai quy ước khác nhau trong TP, chờ BA | HTK:108, :134 | u/ư: [TKNS_023], [TKNS_027]; d/đ: [TKNS_068], [TKNS_075], [TKNS_079], [TKNS_080], [TKNS_082] — vế thứ tự phụ thuộc `Chờ Q-15`, KHÔNG tính phủ; phần còn lại khẳng định. Các cặp A–Z khác trong bộ case cho cùng kết quả theo cả hai cách |
| Q-16 | Q-P3-01 | Không chặn | Khi đang có từ khóa, chuyển giữa Danh sách nhân sự và Nghỉ phép nhân sự hoặc tải lại trang: từ khóa, "Phù hợp nhất" và khóa lựa chọn sắp xếp được giữ hay xóa? | HTK:118, :161, :163 | [TKNS_110] (nhóm B, ĐO & GHI) |
| Q-17 | Q-P3-02 | Không chặn (giả định) | Bộ lọc có sẵn trên từng màn (Phòng ban? Trạng thái?), các lựa chọn sắp xếp (A–Z / Z–A theo tên?), các giá trị số dòng/trang | HTK:51, :115-116, :161 | Case giả định có bộ lọc Phòng ban, sắp xếp A–Z/Z–A theo tên, ≥ 2 giá trị số dòng/trang (20 case, theo file case): [TKNS_071], [TKNS_072], [TKNS_073], [TKNS_078], [TKNS_081], [TKNS_082], [TKNS_083], [TKNS_084], [TKNS_086], [TKNS_087], [TKNS_088], [TKNS_090], [TKNS_096], [TKNS_105], [TKNS_110], [TKNS_122], [TKNS_124], [TKNS_126], [TKNS_128], [TKNS_129]; sai giả định → chỉnh Data/Precondition |
| Q-18 | Q-P4-01 | Chặn 1 case nhóm B | Seed TKNS-SEED chưa có hồ sơ có tên lưu chứa khoảng trắng thừa; đề xuất SD-ĐX1 (tên lưu "Hồ" + 2 khoảng trắng + "Quý" + 3 khoảng trắng + "Xuân" + 1 khoảng trắng cuối, NV999, P. Hành chính). Orchestrator/Hồng quyết định bổ sung TP §3.2 (hiện ở TP §3.3A, chưa duyệt) | HTK:49 | [TKNS_121] |
| Q-19 | Q-P4-02 | Không chặn nhóm A | Lỗi tải lúc đổi trang/bộ lọc: vùng danh sách giữ kết quả cũ, để trống hay chỉ báo lỗi; trang hiện tại là trang cũ hay mới; thử lại giữ trang hay về trang 1 (mở rộng Q-12) | HTK:123 | [TKNS_128] (nhóm B) |
| Q-20 | Q-P4-03 | Không chặn nhóm A | BR-07 nói "phản hồi của từ khóa mới nhất", AC-14 nói chung "phản hồi cũ không ghi đè phản hồi mới": cơ chế bỏ phản hồi cũ có áp dụng cả khi đổi bộ lọc / số dòng / trang / chế độ xem không? | HTK:123, :156 | [TKNS_126] (nhóm B, exploratory) |
| Q-21 | Q-P4-04 | Không chặn | Xác nhận cách đọc BR-07: phản hồi LỖI của từ khóa cũ về muộn cũng không được hiển thị (không che kết quả của từ khóa mới) | HTK:123 | [TKNS_102] — viết theo cách đọc này |

**Số case nhóm B mới sau Phase 3/8:** 21 (`[TKNS_110]`–`[TKNS_130]`; ước intake ~10-17): ký tự đặc biệt/độ dài/Unicode/nbsp (Q-08), regression hai màn, smoke Nghỉ phép, exploratory (charter), perf-smoke, rò từ khóa giữa màn (Q-16), lỗi lúc đổi trang (Q-19). Nhóm A: 109 (ước ~110).

Ghi chú thêm từ bước gộp (không phải Q mới): BR-04 "nhiều vị trí → chọn vị trí tốt nhất" (HTK:100), BR-05 "một phần khớp đúng dấu là đủ" (HTK:107) và nghĩa "trùng tên hiển thị email" của BR-02 HTK:64 (Q-06(a)) ban đầu **chưa phủ vì thiếu seed**; sau review 17/12 đã có case nhóm A **có điều kiện seed** [TKNS_108], [TKNS_109], [TKNS_107] dùng SD-ĐX2…ĐX8 (đề xuất ở mục "Đề xuất bổ sung seed" của file test case, nay ở TP §3.3A) — **chưa duyệt, chờ Hồng**; chưa có seed thì ghi NA.

**Ghi chú 17/12 (Hồng duyệt seed, brief OUTLINE-1712 §7):** SD-ĐX1…ĐX6 đã được duyệt vào seed chính thức (TP §3.2A, giữ mã `SD-ĐXn`) → [TKNS_108], [TKNS_109], [TKNS_121] dùng seed đã duyệt, Q-18 đã xử lý ([TKNS_121] còn Chờ Q-08); SD-ĐX7/8 vẫn chờ BA chốt Q-06(a) (TP §3.3A, [TKNS_107] giữ có điều kiện seed).
