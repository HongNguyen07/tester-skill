# Harness Backlog — Growth From Friction

> **Mục đích:** Bộ skill `java-architecture` không phải static. Mỗi khi agent gặp friction (confused, repeat manual reasoning, thiếu rule, gặp recurring failure), phải log vào đây để cải tiến harness.
>
> **Khác với task thường:** Task = công việc cho user / sản phẩm. Backlog item = công việc cho **chính bộ skill / wiki / template**.

---

## Khi nào agent log vào đây

Bắt buộc log proposal khi:

1. Agent phải hỏi user 1 câu mà câu đó nên có trong Intake Form / RISK_LANES.
2. Agent gặp tình huống không có skill cover (ví dụ: WebSocket, gRPC, GraphQL, Saga pattern...).
3. Cùng 1 lỗi gặp ≥ 2 lần trong các task khác nhau (recurring failure).
4. Checklist có mục mơ hồ → agent không biết pass/fail.
5. Template (`task/_template.md`, `release/_template.md`) thiếu field cần dùng.
6. Có rule mới user nói "lần sau làm thế này" → ghi lại để khỏi hỏi lại.

---

## Format mỗi item

```
### HB-{NNN} — {Tên ngắn}
- **Phát hiện ngày:** YYYY-MM-DD
- **Phát hiện trong task:** TASK-{id} (link)
- **Loại:** missing-skill | template-gap | rule-clarification | checklist-fix | new-template | recurring-bug
- **Friction:** Mô tả 1-2 câu agent đã bị vướng cái gì
- **Đề xuất:** Sửa file nào / thêm gì
- **Ưu tiên:** P0 (block luôn) | P1 (sprint sau) | P2 (nice to have)
- **Status:** open | in-progress | done | wontfix
```

---

## Open Items

### HB-001 — Ví dụ: thiếu skill cho WebSocket
- **Phát hiện ngày:** 2026-05-09
- **Phát hiện trong task:** TASK-XXX
- **Loại:** missing-skill
- **Friction:** User yêu cầu tạo endpoint WebSocket cho real-time chat. Bộ `java-skill` chỉ có HTTP REST patterns, không có rule cho STOMP / Spring WebSocket / session management.
- **Đề xuất:** Thêm skill `code-be-websocket` với SKILL.MD + checklist. Thêm field "Realtime?" vào Intake Form section 4.
- **Ưu tiên:** P1
- **Status:** open

### HB-002 — 7 clarification gap ZALO-OTP chưa chốt, chặn 2 case + để trống mã lỗi 4 case
- **Phát hiện ngày:** 2026-09-28
- **Phát hiện trong task:** FEAT ZALO-OTP — Phase 9 `qa-wiki-logger` (nguồn: `wiki/qa/test-cases/ZALO-OTP.md` §3)
- **Loại:** missing-ac
- **Friction:** Spec raw ZALO-OTP (chưa có AC chính thức qua FEAT) còn 7 gap chưa chốt kỳ vọng. Ưu tiên cao nhất là **Gap #7** (rủi ro bảo mật): `phone_change` cho phép đổi số điện thoại liên tục để "làm mới" bộ đếm `verify_lock` theo cặp `uuid+phone` — attacker né được khóa verify sớm, chỉ còn bị chặn cuối cùng bởi `phone_change_lock` (5 lần) thay vì `verify_lock` (5 lần/cặp) — chặn TC-ZALO-OTP-67. **Gap #5** (S2-05 check trùng số có áp đủ 3 biến thể `0/84/+84` không) chặn TC-ZALO-OTP-11. **Gap #6** (Section 8 không có `errorCode` cho lỗi validate cơ bản uuid/phone sai format) khiến 4 case TC-ZALO-OTP-04→07 phải để trống cột mã lỗi.
- **Đề xuất:** BA + Security trả lời Gap #7 trước tiên (đây là quyết định thiết kế bảo mật, không chỉ test gap); BE trả lời Gap #5/#6 để mở khóa 5 case còn lại. Trả lời tại `wiki/qa/test-cases/ZALO-OTP.md` §3, sau đó cập nhật case ❓ trước khi dispatch `qa-automation-builder`/`qa-test-executor` cho các case liên quan.
- **Ưu tiên:** P0 (Gap #7 — security bypass), P1 (Gap #5, #6 và 4 gap còn lại #1–#4)
- **Status:** open

### HB-003 — Project thiếu FEAT spine (ZALO-OTP, Z-02) → QA pipeline chuẩn không áp được đủ (bỏ checklist §4.4 / roll-up §5 / sign-off gate)
- **Phát hiện ngày:** 2026-09-28
- **Phát hiện trong task:** FEAT ZALO-OTP — Phase 9 `qa-wiki-logger`
- **Loại:** process-debt
- **Friction:** `wiki/features/FEAT-*.md` không tồn tại cho ZALO-OTP (và Z-02) — nguồn duy nhất là raw spec `wiki/document/srs/*.md`. `qa-wiki-logger` (Phase 9, quy trình chuẩn) không thể: (a) tick QA checklist §4.4 trong FEAT, (b) update roll-up §5, (c) chạy sign-off gate (`status.qa`/`milestones.qa.signedOff` không có nơi ghi). `QA_COVERAGE_MATRIX.md` cũng phải biến tấu cột "FEAT" thành id + ghi chú `(no FEAT spine)` thay vì roll-up chuẩn theo FEAT.
- **Đề xuất:** (a) BA tạo `FEAT-xxx.md` chính thức cho 2 spec này để vào luồng chuẩn có AC/status/milestones; **hoặc** (b) bổ sung chính thức "chế độ spec-sourced" vào `qa-orchestrator` + `qa-test-planner` + `qa-wiki-logger` — định nghĩa rõ: matrix hiển thị thế nào khi không có FEAT, ai/khi nào được sign-off, roll-up thay thế ra sao khi thiếu spine.
- **Ưu tiên:** P1
- **Status:** open
- **Cập nhật 2026-10-30:** CR-LICH-SU-NHOM (3 FEAT/spec thiếu spine) — lần này còn thiếu cả `.project-config.yml`: pipeline phải chạy với `projectConfig` inline, không tick §4.4, không có `status.qa`/`signedOff` để ghi. Ghi nhận thêm ở HB-008; ưu tiên cân nhắc nâng P1 → có chế độ spec-sourced chính thức.

### HB-004 — Spec ZALO-OTP thiếu contract mã lỗi cho validate cơ bản (uuid/phone sai format)
- **Phát hiện ngày:** 2026-09-28
- **Phát hiện trong task:** FEAT ZALO-OTP (`wiki/qa/test-cases/ZALO-OTP.md` Gap #6, §3)
- **Loại:** contract-mismatch
- **Friction:** Section 8 của spec chỉ liệt kê mã lỗi nghiệp vụ (30014–30028) cho các nhánh S2-03 trở đi; không có `errorCode` cho lỗi validate cơ bản ở S2-01/S2-02 (uuid rỗng/sai format, phone rỗng/sai định dạng). 4 test case (TC-ZALO-OTP-04→07) phải để trống cột "Mã lỗi" vì không được tự chế (anti-hallucination rule 3).
- **Đề xuất:** BE bổ sung vào contract Section 8 (hoặc tài liệu API riêng): dùng mã lỗi validate framework chuẩn (HTTP 422/400 field errors) hay `errorCode` nghiệp vụ riêng cho input validation.
- **Ưu tiên:** P1
- **Status:** open

### HB-005 — Gap #8 (verify): thứ tự kiểm tra 30029/30014 và việc tính vào bộ đếm khóa chưa rõ
- **Phát hiện ngày:** 2026-10-02
- **Phát hiện trong task:** FEAT ZALO-OTP — Phase 9 (nguồn: `tailieu/8-verify-ma-otp.md`, `wiki/qa/test-cases/ZALO-OTP.md` §3 Gap #8)
- **Loại:** missing-ac
- **Friction:** Tài liệu verify không nói rõ 30029 (`account_already_verified`) / 30014 (phone đã verify bởi account khác) được kiểm tra trước hay sau 30028/30025, và có tăng `failedAttempts`/bộ đếm khóa hay không. TC-60 và TC-99 phải đánh dấu ⚠️.
- **Đề xuất:** BE xác nhận thứ tự + hiệu ứng lên bộ đếm, ghi vào tài liệu; sau đó QA gỡ ⚠️ cho TC-60/TC-99.
- **Ưu tiên:** P1
- **Status:** open

### HB-006 — Gap #6 vẫn mở: QA từng thấy 11000 ở send-otp (2026-09-30) nhưng không lưu evidence
- **Phát hiện ngày:** 2026-10-02
- **Phát hiện trong task:** FEAT ZALO-OTP — Phase 9
- **Loại:** evidence-gap
- **Friction:** Quan sát thực tế mã 11000 cho validation lỗi không có request/response lưu lại nên không dùng được làm căn cứ chốt TC-04/06 (vẫn ❓). Gap #6 cũng đã nằm ở HB-004 — cập nhật: spec `tailieu/8` đã ghi 11000 cho verify, send-otp vẫn chưa xác nhận bằng tài liệu.
- **Đề xuất:** Khi probe API thực tế (api-dev), lưu ngay evidence (curl + response + timestamp) vào `wiki/qa/test-runs/` hoặc đính kèm gap; BE xác nhận 11000 cho send-otp để đóng HB-004.
- **Ưu tiên:** P2
- **Status:** open

### HB-007 — quality-trend: dòng reviewer append nằm sai vị trí (sau mục "Đọc trend")
- **Phát hiện ngày:** 2026-10-02
- **Phát hiện trong task:** FEAT ZALO-OTP — Phase 8/9
- **Loại:** process-debt
- **Friction:** Reviewer append 2 dòng bằng cách nối cuối file, khiến chúng nằm ngoài bảng Markdown (sau đoạn "Đọc trend"). Phase 9 đã dời lên liền bảng (không đổi nội dung).
- **Đề xuất:** Hướng dẫn qa-reviewer chèn dòng trend ngay sau hàng cuối của bảng (trước mục "## Đọc trend"), không append cuối file.
- **Ưu tiên:** P2
- **Status:** open

### HB-008 — Thiếu `.project-config.yml` + FEAT spine cho CR-LICH-SU-NHOM → agent chạy config inline, không tick §4.4
- **Phát hiện ngày:** 2026-10-30
- **Phát hiện trong task:** CR-LICH-SU-NHOM — Phase 9 `qa-wiki-logger` (design-only, Phase 1-3 + 8)
- **Loại:** process-debt
- **Friction:** Project không có `.project-config.yml` và không có `wiki/features/FEAT-*.md` cho CR này. Orchestrator phải truyền `projectConfig` inline; Phase 9 bỏ B2 (checklist §4.4), B3 (roll-up §5), B4 (sign-off) và chỉ ghi hàng `(no FEAT spine)` vào matrix. Cùng gốc với HB-003 nhưng bổ sung thiếu config.
- **Đề xuất:** Gộp xử lý với HB-003: (a) thêm `.project-config.yml` mẫu cho repo tester-skill (wikiPath, memoryPath, disciplines=[qa]); (b) định nghĩa chế độ "CR-sourced / spec-sourced" cho orchestrator + wiki-logger (matrix, sign-off, roll-up khi thiếu FEAT).
- **Ưu tiên:** P1
- **Status:** open
- **Cập nhật 2026-10-31:** lặp lại ở NR-SUPPORT-01 (S1/S2/S4, Phase 9): vẫn không có config/FEAT, matrix phải thêm hàng tổng + hàng con theo slice (`↳`) vì 1 NR = 8 slice, mà chế độ spec-sourced chưa định nghĩa "hàng con theo slice". Đây là lần thứ 3 (ZALO-OTP/Z-02, CR-LICH-SU-NHOM, NR-SUPPORT-01) → nâng ưu tiên đề xuất sang chế độ spec-sourced chính thức, gồm quy ước hàng tổng/hàng con.

### HB-009 — Read tool lỗi với tên file có hậu tố "(1)/(2)" trong `tailieu/`
- **Phát hiện ngày:** 2026-10-30
- **Phát hiện trong task:** CR-LICH-SU-NHOM — Phase 1-3 (do orchestrator báo lại)
- **Loại:** process-debt
- **Friction:** Tool Read không mở được một số file `tailieu/` có "(1)" / "(2)" trong tên (nghi tên file lệch chuẩn Unicode NFC/NFD hoặc ký tự đặc biệt); agent phải dùng Grep để đọc thay thế, tốn lượt và dễ sót ngữ cảnh. Chưa xác minh nguyên nhân gốc.
- **Đề xuất:** Chuẩn hoá tên file trong `tailieu/` (NFC, bỏ khoảng trắng + dấu ngoặc, hoặc đổi sang slug ASCII) và cập nhật trích dẫn trong wiki; hoặc ghi workaround vào skill `qa-flow` (dùng Grep `-n` theo dòng khi Read lỗi). Lưu ý: tên file "(n)" mang ý nghĩa bản hiệu lực (xem memory người dùng) — đổi tên phải giữ ánh xạ.
- **Ưu tiên:** P2
- **Status:** open

### HB-010 — G026 BR03 hiện hành mâu thuẫn phiếu CR (Zalo quyết vs Gopany quyết) — spec chưa cập nhật
- **Phát hiện ngày:** 2026-10-30
- **Phát hiện trong task:** CR-LICH-SU-NHOM (`wiki/qa/intake/INTAKE-CR-LICH-SU-NHOM.md` Q-01)
- **Loại:** contract-mismatch
- **Friction:** G026 BR03 (v1.0 2026-08-17) ghi "một phần lịch sử gần đây, Zalo tự quyết, KHÔNG tự gate (~2 tuần)", mâu thuẫn trực tiếp BR-01/BR-02/AC của CR (Gopany gate theo từng thành viên, xem toàn bộ). Kéo theo rà lại G011 BR04, G017 BR13, G014 OOS01 vs G036 (Q-05, Q-07). Case có kết quả "xem toàn bộ" phải đánh `Chờ Q-01`, không tính phủ.
- **Đề xuất:** BA xác nhận Q-01 (đổi mô hình gating?) rồi cập nhật G026 BR03 + các spec bị chạm; QA gỡ `Chờ Q-01` và tính lại độ phủ. Gắn với nhóm 8 Q chặn (Q-01, 02, 03, 04, 05, 11, 12, 15).
- **Ưu tiên:** P0 (chặn 63 case nhóm A + 4 AC)
- **Status:** open

### HB-011 — Dữ liệu "tin nhiều tháng trước" không dựng được bằng nhóm mới → cần Dev seed
- **Phát hiện ngày:** 2026-10-30
- **Phát hiện trong task:** CR-LICH-SU-NHOM — test plan §môi trường / dữ liệu
- **Loại:** template-gap
- **Friction:** CR yêu cầu xem toàn bộ lịch sử không giới hạn thời gian (kể cả tin cũ nhiều tháng) và migration cho thành viên đã tham gia trước CR. QA không tạo được nhóm có lịch sử dài bằng nhóm mới, cũng thiếu bể tài khoản Zalo/Gopany đủ vai (Admin, Staff có/không quyền, thành viên mới/cũ).
- **Đề xuất:** Dev seed 1-2 nhóm lịch sử dài (tin text/ảnh/file/ghim/thu hồi/xóa cách nhau nhiều tháng) + bể tài khoản trên staging/uat; ghi vào mục "Test data" của plan + Intake Form template (field "Cần seed lịch sử dài?").
- **Ưu tiên:** P1
- **Status:** open

### HB-012 — Orchestrator chỉ dẫn ghi errorCode vào cột "Error Code", trái rule skill (cột để trống, chỉ Tester điền BUG-<NNN>)
- **Phát hiện ngày:** 2026-10-31
- **Phát hiện trong task:** NR-SUPPORT-01 S1/S2/S4 — Phase 3 (do orchestrator báo lại) + Phase 9
- **Loại:** rule-clarification
- **Friction:** Chỉ dẫn của orchestrator cho writer yêu cầu ghi mã lỗi kỳ vọng (vd 43002, 42201) vào cột Error Code. `qa-test-case-writing/skill.md` dòng 94 (và checklist dòng 132) quy định cột này để trống khi viết, Tester điền `BUG-<NNN>` khi Round Fail, KHÔNG phải nơi ghi mã lỗi kỳ vọng. Writer phải tự phát hiện mâu thuẫn và theo skill; mã lỗi kỳ vọng đưa vào Expected Result (theo từng bước). Không có file case nào cần sửa lại.
- **Đề xuất:** (a) `qa-orchestrator` không ghi đè rule của skill khi dispatch: chỉ trỏ tới skill, không mô tả lại cột; (b) `qa-test-case-writer` tự nhắc rule "Error Code để trống" + "mã lỗi kỳ vọng nằm trong Expected Result" trong hand-back để phát hiện sớm khi prompt trái skill; (c) reviewer thêm 1 dòng checklist "cột Error Code trống" (đã có ở skill dòng 132, kiểm lại nó được chạy).
- **Ưu tiên:** P2
- **Status:** open

### HB-013 — Mã câu hỏi Q-nn trùng giữa các slice chạy song song (S1 và S2 cùng đề xuất Q-27)
- **Phát hiện ngày:** 2026-10-31
- **Phát hiện trong task:** NR-SUPPORT-01 S1/S2/S4 — Phase 2-3 chạy song song (`qa/intake/INTAKE-NR-SUPPORT-01.md` §7)
- **Loại:** process-debt
- **Friction:** Các planner/writer của S1, S2, S4 chạy song song, mỗi agent tự đặt số Q tiếp theo nên S1 và S2 cùng đề xuất Q-27; orchestrator phải gán lại thủ công (Q-26 từ S1, Q-27…Q-29 từ S2, Q-30 từ S1, Q-31…Q-36 từ S4, Q-37 từ S2) và case/plan đã trích mã cũ phải sửa theo. Tăng rủi ro trích sai Q trong case (`Chờ Q-nn`).
- **Đề xuất:** quy ước: slice đặt mã **tạm** `Q-S<n>-nn` (vd `Q-S2-03`) trong plan/case; chỉ orchestrator gán số Q chính thức vào intake rồi thay mã tạm trong plan/case ở bước hợp nhất. Ghi quy ước vào `qa-orchestrator` + `qa-test-planner` + `qa-test-case-writer` (phần "câu hỏi mở"). Mã tạm không được dùng làm `Chờ` trong file case đã bàn giao.
- **Ưu tiên:** P1
- **Status:** open

### HB-014 — Tài liệu NR do Codex viết từ code: 40 TC sẵn nhưng chỉ 16 AC cho 34 BR (AC gộp) → QA phải trace theo BR
- **Phát hiện ngày:** 2026-10-31
- **Phát hiện trong task:** NR-SUPPORT-01 — Phase 1 intake (§1.1) + Phase 9
- **Loại:** missing-ac
- **Friction:** `tailieu/12-...md` có 24 FR / 34 BR / 16 AC / 40 TC, nhưng AC gộp (AC-09 gộp 4 trạng thái x 3 hành động, AC-11 gộp UI + API + realtime, AC-12 gộp 5 BR, AC-15 gộp 4 BR); BR-03, 06, 09, 12, 23, 24, 29 không có AC riêng; FR-08, 09, 10, 14, 15, 17, 24 không có AC riêng. "AC phủ 100%" vì vậy không chứng minh phủ BR. Tài liệu viết từ code nên kỳ vọng theo code chưa qua BA duyệt (NR:15, NR:536).
- **Đề xuất:** (a) giữ quy ước hiện tại: trục trace = BR (kèm FR/AC), TC tác giả chỉ đối chiếu, matrix ghi thêm số BR có case (13/34 sau S1/S2/S4); (b) BA tách AC cho 8 BR/7 FR nêu trên trước nghiệm thu, hoặc xác nhận chấp nhận trace theo BR; (c) thêm vào `qa-intake-classifier` một mục "AC-source gộp" (đã làm thủ công ở intake §1.1) để các tài liệu dạng này được xử lý đồng nhất; cân nhắc cột "# BR" thành cột chuẩn của matrix khi không có FEAT.
- **Ưu tiên:** P1
- **Status:** open

### HB-015 — Test dùng chung + không có đồng hồ thử → S3/S5/S6/S7 chưa thực thi được nếu chưa chốt ADR-001
- **Phát hiện ngày:** 2026-10-31
- **Phát hiện trong task:** NR-SUPPORT-01 — Phase 1/2 (Q-15, Q-20) + initiative INIT-001 (D1, D5)
- **Loại:** missing-skill
- **Friction:** Môi trường Test là dùng chung (Q-20) và NR:68 chỉ nói "đồng hồ kiểm thử hoặc dữ liệu dựng sẵn" mà không nêu cơ chế (Q-15). Biên thời gian (reopen/edit), SLA, scheduler (`support:process-tickets`), tự đóng/nhắc và đổi cấu hình ở Thiết lập đều cần đồng hồ thử hoặc môi trường cô lập; Goni/Reverb/MySQL thật cũng chưa kiểm (Q-14, Q-17). Harness chưa có skill/checklist cho "chiến lược đồng hồ + môi trường cô lập".
- **Đề xuất:** Duyệt `wiki/document/adr/ADR-001_support-ticket-test-env-clock-strategy.md` (đang Proposed) với Dev BE + DevOps trước khi thiết kế/thực thi S3, S5, S6, S7; sau đó thêm vào `qa-test-data` (hoặc skill mới) mục "đồng hồ thử / dựng sẵn mốc thời gian / khôi phục cấu hình mặc định", và field "Cần đồng hồ thử? Môi trường dùng chung?" vào Intake Form template. Liên quan HB-011 (seed dữ liệu).
- **Ưu tiên:** P1
- **Status:** open

### HB-016 — Spec cha CR-ANH-VIEWER chưa có test case → phần kế thừa phải viết ở nhóm B, nên có run riêng
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** CRNR-TRINH-XEM-ANH — Phase 3 + Phase 9 (`qa/test-cases/CRNR-TRINH-XEM-ANH.md`, nhóm B)
- **Loại:** coverage-gap
- **Friction:** CRNR thay thế một phần spec cha (cuộn chuột/nhấp đúp zoom, Đ-01) nhưng phần còn lại của spec cha ("[CR] Bổ sung các thao tác đối với ảnh đang được mở ra xem trong đoạn chat" v1.1, spec ESC, spec thu hồi) chưa có file test case nào. Writer phải đưa regression kế thừa vào nhóm B ([TXAN_146]-[TXAN_160]: R1…R8 icon zoom/xoay/kéo, Đóng/Esc, thumbnail, modal Chuyển tiếp, ảnh thu hồi, hội thoại phía sau, zoom trang) và bị `không tính phủ` (nhóm B), nên ma trận không phản ánh độ phủ của spec cha; đồng thời nguy cơ trùng/lệch với bộ case spec cha khi nó được viết sau.
- **Đề xuất:** mở một run `qa-test-case-writer` riêng cho spec cha (id gợi ý `CR-ANH-VIEWER`, kèm ESC + thu hồi) có AC/BR của chính nó; khi có, chuyển R1…R8 ở nhóm B của CRNR sang tham chiếu (hoặc xóa trùng) và giữ ở CRNR chỉ phần hồi quy do thay đổi. Cho đến lúc đó, đánh dấu R1…R8 là "chạy lại sau mỗi lần Dev sửa".
- **Ưu tiên:** P1
- **Status:** open

### HB-017 — Q "MỘT PHẦN" ảnh hưởng kỳ vọng phải `Chờ`, không dùng `[giả định]` (lỗi TXAN_119)
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** CRNR-TRINH-XEM-ANH — Phase 8 reviewer vòng 0 (MF-3, 77 loop-back)
- **Loại:** rule-clarification
- **Friction:** [TXAN_119] (BR-32 / AC-25, cụm nút khi đổi kích thước cửa sổ) viết kỳ vọng "giữ vị trí tương đối" kèm `[giả định Q-24]`; reviewer bắt là kỳ vọng vượt spec vì Q-24 ảnh hưởng trực tiếp kết quả Pass/Fail. Plan cho phép giả định ở cấp case (Q-01, Q-05, Q-07, Q-13…) nhưng không phân định giả định nào được dùng khi đổi kỳ vọng. Cũng gặp ở [TXAN_52]-[TXAN_58] (MF-2: phần vị trí ảnh dựa ngầm vào Q-02). Sửa vòng 1: [TXAN_119] chỉ assert phần chắc (trong vùng xem, không chồng toolbar/thumbnail, 52 × 52), phần mơ hồ tách thành [TXAN_197] `Chờ Q-24`.
- **Đề xuất:** thêm rule vào `qa-test-case-writing` + checklist reviewer: Q mức MỘT PHẦN mà câu trả lời đổi kết quả Pass/Fail của một bước → bước đó `Chờ Q-nn` và tách thành case riêng; `[giả định Q-nn]` chỉ dùng cho điều kiện dựng/đo (dung sai, loại chuột, ngưỡng đo) không đổi kỳ vọng nghiệp vụ. Thêm vào `qa-test-planner` mục "giả định cấp case" cột "đổi kỳ vọng? (có → Chờ)".
- **Ưu tiên:** P1
- **Status:** open

### HB-018 — Kỳ vọng "mức zoom tuyệt đối sau Xoay" phải tra spec cha (CR:107); reviewer bắt được MF-1
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** CRNR-TRINH-XEM-ANH — Phase 8 reviewer vòng 0 (MF-1)
- **Loại:** checklist-fix
- **Friction:** [TXAN_132]-[TXAN_134] đặt thứ tự thao tác Phóng to rồi Xoay và kỳ vọng mức zoom giữ nguyên, trái CR:107 (spec cha: Xoay đặt mức về 1). CRNR không nhắc lại quy tắc này nên writer không thấy khi chỉ đọc CRNR. Sửa vòng 1: Xoay trước, Phóng to sau, Expected thêm bước 1. Liên quan Đ-08/Q-27 (mức 1 sau Xoay = vừa vùng xem theo góc mới) vẫn chờ BA.
- **Đề xuất:** thêm vào checklist `qa-test-case-writing` mục "kỳ vọng nói về mức/vị trí/trạng thái tuyệt đối sau một thao tác → grep spec cha cho thao tác đó (Xoay, Thu nhỏ, Đóng…) trước khi viết". Planner ghi trong plan danh sách "thao tác của spec cha có tác dụng phụ lên trạng thái" (Xoay → mức 1). Reviewer giữ bước đối chiếu chéo spec kế thừa.
- **Ưu tiên:** P2
- **Status:** open

### HB-019 — Phiên bị ngắt làm mất việc của writer → writer Edit từng phần thay vì Write cả file lớn
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** CRNR-TRINH-XEM-ANH — Phase 3 (file case 197 dòng bảng rộng 15 cột, ~480 dòng)
- **Loại:** process-debt
- **Friction:** Phiên writer bị ngắt giữa chừng khiến công việc đang làm bị mất và phải làm lại; file case của TXAN dài (trên 180 dòng case + 8 mục thống kê/ma trận) nên rủi ro cao khi sinh bằng một lần Write. Phục hồi tốn thêm vòng, và lần loop-back vòng 1 cũng phải sửa nhiều chỗ ([TXAN_52]-[TXAN_58], [TXAN_187]-[TXAN_197]).
- **Đề xuất:** cập nhật `qa-test-case-writer`: với file case lớn (ước > ~60 case hoặc > ~300 dòng) tạo khung (header, bảng thông tin, Manual test) trước, rồi Edit/append từng khối nhóm BR (5.1, 5.2…) và ghi tiến độ ngay vào file; ma trận BR/AC + thống kê viết ở bước cuối. Hand-back ghi "khối cuối đã ghi" để orchestrator nhận biết file chưa hoàn tất.
- **Ưu tiên:** P2
- **Status:** open

### HB-020 — Q trùng số giữa intake và writer đã tránh được nhờ writer đánh số tiếp từ Q cuối của intake (quy ước đã hoạt động)
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** G034 — Phase 3 + Phase 9 (`qa/test-cases/G034.md` §"Câu hỏi cần chốt", §"Q mới đề xuất")
- **Loại:** process-debt
- **Friction:** Không có friction lần này: INTAKE-G034 dừng ở Q-21, writer đánh số tiếp Q-22…Q-28, reviewer vòng 1 thêm Q-29, orchestrator chuyển cả 8 câu vào intake (nay 29 Q) mà không phải gán lại số như HB-013 (NR-SUPPORT-01, nhiều slice song song). Lý do chạy được: chỉ một writer, intake được orchestrator cập nhật tuần tự sau mỗi vòng.
- **Đề xuất:** ghi vào `qa-test-case-writer` quy ước "khi chỉ có một writer: đánh số Q tiếp từ Q cuối của intake, đánh dấu **Mới** + 'chưa đưa vào INTAKE' trong bảng Q, và có mục 'Q mới đề xuất (chuyển cho intake)' để orchestrator hợp nhất"; khi nhiều slice song song vẫn dùng mã tạm `Q-S<n>-nn` của HB-013. Không cần sửa gì khác.
- **Ưu tiên:** P2
- **Status:** open

### HB-021 — Lỗi dữ liệu bộ test (PCHL_211) chỉ lộ ở vòng 2 → writer tự tính lại trạng thái ☐/▣/☑ theo bộ dữ liệu trước khi nộp
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** G034 — Phase 8 reviewer vòng 1 (97, `escalate`, MF-5)
- **Loại:** checklist-fix
- **Friction:** [PCHL_211] (AC-17, ô nhân sự ▣ sau khi bỏ tick một hội thoại) có Expected mâu thuẫn với bộ dữ liệu 10B-S-211 (trạng thái ☐/▣/☑ theo BR07 không khớp tập hội thoại còn tick). Reviewer vòng 0 (86, 4 MF) không bắt được; vòng 1 mới bắt thành MF-5 khi đã hết lượt loop nên phải `escalate` cho Hồng duyệt sửa; vòng 2 (2026-11-04) sửa bước 2 bỏ tick K, thêm thành phần bộ 10B-S-211 vào Precondition, viết lại Expected bước 2-4 → 100. Case trạng thái ▣/☑ nhiều người × nhiều hội thoại là loại dễ sai số học.
- **Đề xuất:** thêm vào checklist `qa-test-case-writing` (và hand-back của writer): với mỗi case có ô tri-state (☐/▣/☑, "có ở n/N"), **tính lại từ bộ dữ liệu trong Precondition** (liệt kê tập hội thoại của từng nhân sự, đếm n/N, suy ra ký hiệu) rồi mới ghi Expected; ghi bảng tính nhỏ ở Note hoặc "Quy ước dữ liệu". Reviewer vòng 0 cũng tính lại ngẫu nhiên ≥3 case tri-state.
- **Ưu tiên:** P1
- **Status:** open

### HB-022 — Orchestrator nêu "kỳ vọng 97" làm reviewer ghi sai điểm → reviewer phải tính theo công thức, orchestrator không gợi số
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** G034 — Phase 8 (loop 1 → 2) theo báo của orchestrator; `quality-trend.md` dòng 28 (97, escalate) và 31 (100, pass)
- **Loại:** process-debt
- **Friction:** Theo orchestrator, prompt gửi reviewer có nêu điểm kỳ vọng (97) khiến reviewer ghi điểm sai so với kết quả tính theo `wiki/SCORING.md`; điểm cuối cùng 100 ở vòng 2 mới tính đúng theo công thức. Gợi số làm lệch ① ② ⑤ và làm quality-trend mất độ tin cậy (anchoring). Tôi không có prompt gốc để dẫn chính xác chỗ sai; dòng trend 28 giữ nguyên (append-only).
- **Đề xuất:** `qa-orchestrator`: khi dispatch `qa-reviewer` không nêu điểm/gate kỳ vọng, chỉ nêu phạm vi file + must-fix cần kiểm lại. `qa-reviewer`: luôn tính điểm từ 6 dimension theo công thức SCORING.md, ghi bảng dimension trong báo cáo, bỏ qua số do caller gợi; nếu caller nêu số thì ghi nhận là friction.
- **Ưu tiên:** P1
- **Status:** open

### HB-023 — INTAKE/TP-CR-005 còn dựa bản CR-005 cũ; `tailieu/` có "CR-005 - Staff có quyền assign được unassign (2).md" (viết lại 08/10)
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** G034 — Phase 1 intake (INTAKE-G034 dòng 21, 241, 438: `CR5b` = bản (2), `CR5a` = bản cũ) + Phase 9
- **Loại:** missing-ac
- **Friction:** G034 test theo G034 + CR5b (bản (2)), nhưng INTAKE-CR-005 / TP-CR-005 đã làm trước đó dựa bản cũ (CR5a); tên quyền Assign khác giữa 2 bản (liên quan Q-04 và 9 case ma trận quyền), R4/R5/D7/Q-02 của intake CR-005 có thể lệch. Intake G034 đã ghi "rà lại INTAKE-CR-005 / TP-CR-005, không sửa trong intake này" nhưng chưa ai nhận việc. Đ-01: G003 v1.11 vẫn "chỉ Admin unassign" (G003:197, :311, :603) → BA cập nhật.
- **Đề xuất:** mở run rà `INTAKE-CR-005` + `TP-CR-005` (và test case CR-005 nếu có) theo bản (2); đồng thời BA cập nhật G003 UC-07 b5, BR15, AC theo CR-005 (2). Cho tới khi rà xong, các số liệu CR-005 coi là "theo bản cũ" và các case G034 ghi nhãn `nguồn: G034/CR5b only`.
- **Ưu tiên:** P1
- **Status:** open

### HB-024 — Agent plugin `tester-skill:qa-*` lỗi "plugin was synced for another account" → phải chạy general-purpose + đọc `agents/<tên>.md`
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** NR-DA-XEM-TIN-GUI — mọi phase dispatch sub-agent của qa-orchestrator (Phase 1 → 9)
- **Loại:** process-debt
- **Friction:** Gọi `Agent` với `subagent_type: tester-skill:qa-intake-classifier` / `qa-test-planner` / `qa-test-case-writer` / `qa-reviewer` / `qa-wiki-logger` bị từ chối với thông báo "plugin was synced for another account" (plugin 1.0.2 nằm trong thư viện org GOPANY.LTD; org "Gopany" còn bản cũ — xem memory `tester-skill-plugin-claude-ai`). Orchestrator phải chạy agent `general-purpose` và bảo agent đọc `agents/<tên>.md` để đóng vai — mất model/tool set khai báo trong frontmatter (vd `qa-wiki-logger` khai `model: sonnet`, tools không Bash) và mỗi phase phải nhắc lại "chỉ Read/Glob/Grep/Write/Edit; KHÔNG git".
- **Đề xuất:** (a) trước khi chạy `/qa-orchestrator` kiểm org đăng nhập (`claude` login đúng GOPANY.LTD) và gỡ bản plugin cũ ở org "Gopany"; (b) ghi vào `qa-orchestrator` một fallback chuẩn: khi `subagent_type` plugin lỗi → dùng `general-purpose` + brief bắt buộc gồm "đọc `agents/<tên>.md` trước, giữ đúng tools/giới hạn trong frontmatter, không git"; (c) ghi nhận lỗi này một lần ở đầu run (không lặp ở từng phase).
- **Ưu tiên:** P1
- **Status:** open

### HB-025 — Writer song song 3 phần → ghép chưa đồng bộ dữ liệu dùng chung + lỗi "người thao tác phải mở nhóm nên bị tính đã xem" (BR-07)
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** NR-DA-XEM-TIN-GUI — Phase 3 (3 writer P1/P2/P3 song song, file ghép `qa/test-cases/NR-DA-XEM-TIN-GUI.md`) + Phase 8 review iter 0 (91, loop-back: MF-1 [DXTG_133], MF-2 [DXTG_64], MF-3 [DXTG_21] / [DXTG_211] / [DXTG_254] / [DXTG_266]) và iter 1 (91, escalate: MF-1b [DXTG_133])
- **Loại:** checklist-fix
- **Friction:** Hai nhóm lỗi chỉ lộ sau khi ghép: (1) **dữ liệu dùng chung không đồng bộ** — tên gợi nhớ của R1 có 3 giá trị khác nhau giữa các phần (GN-R1 / giá trị trong [DXTG_21] / [DXTG_211] không khôi phục), nhóm G4 được nhiều phần dùng với thành phần khác nhau (phải tách G4-a / G4-b / G4 mới), mốc tách tin dài ghi 1.000 ở phần này và 2.000 (CR-004) ở phần kia, TEN-DAI có 3 độ dài (40 / 41 / 60); (2) **sai nghiệp vụ read-receipt** — [DXTG_133] và [DXTG_64] cho người thao tác (R2 / R7) mở nhóm để làm bước phụ, nên theo BR-07 (NRDX:137) người đó bị tính đã xem các tin trước mốc đọc, làm kỳ vọng số người xem sai; reviewer iter 0 bắt một phần, iter 1 mới bắt hết → hết lượt loop, phải escalate cho Hồng duyệt. Backup 3 phần gốc: `wiki/qa/_backup/NR-DA-XEM-TIN-GUI_2026-11-04_parts/`.
- **Đề xuất:** (a) brief cho writer song song PHẢI nêu **bất biến dữ liệu dùng chung** (bảng ký hiệu khoá: tên gợi nhớ, thành phần nhóm, mốc số như 1.000 / 2.000 / 40 ký tự, ai có cài đặt gì) do orchestrator chốt TRƯỚC khi tách phần, writer không được định nghĩa lại; (b) thêm vào checklist `qa-test-case-writing` (hoặc `qa-test-design`) cho feature kiểu read-receipt / trạng thái đã đọc: **"ai mở hội thoại trong case thì được tính đã đọc"** — mỗi bước có người nhận mở nhóm phải cộng người đó vào kỳ vọng hoặc dùng người thao tác khác (TK nguồn / nhân sự); (c) writer ghép phải grep mọi **chuỗi dữ liệu thô ngoài ký hiệu** (số mốc, tên riêng, độ dài) và quy về bảng ký hiệu trước khi nộp; reviewer iter 0 kiểm ngẫu nhiên ≥ 3 case có nhiều người nhận thao tác.
- **Ưu tiên:** P1
- **Status:** open

### HB-026 — Brief orchestrator ghi "Round để trống" trái rule skill (Round 1–3 = `Todo`) → 2/3 writer theo brief, 1 theo rule (lặp HB-012)
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** NR-DA-XEM-TIN-GUI — Phase 3 (brief writer P1/P2/P3) + bước ghép (`qa/test-cases/NR-DA-XEM-TIN-GUI.md` Lịch sử cập nhật: "Round 1–3 = `Todo` cho mọi case")
- **Loại:** rule-clarification
- **Friction:** Brief của orchestrator cho 3 writer ghi "cột Round 1–3 để trống", trong khi `qa-test-case-writing` quy định giá trị khi viết là `Todo`. Hai writer theo brief (ô trống), một writer theo skill (`Todo`) → file ghép lệch, writer ghép phải thống nhất lại 274 × 3 ô. Cùng mẫu lỗi với HB-012 (NR-SUPPORT-01: brief bắt ghi errorCode vào cột Error Code trái skill): orchestrator mô tả lại cột của template thay vì chỉ trỏ skill.
- **Đề xuất:** (a) `qa-orchestrator`: khi dispatch writer KHÔNG mô tả lại giá trị cột của template (Round, Error Code, Date, Tester…), chỉ trỏ "theo skill `qa-test-case-writing`"; nếu cần nhắc thì chép nguyên văn rule; (b) `qa-test-case-writer`: khi brief trái skill → theo skill và ghi friction ở hand-back (như HB-012 b) thay vì im lặng làm theo brief; (c) writer ghép thêm bước kiểm "giá trị cột cố định giống nhau giữa các phần" trước khi đánh số lại.
- **Ưu tiên:** P1
- **Status:** open

### HB-027 — Tên nhóm `X` không cố định: brief gọi X = hồi quy, TP-G034 / TP-CRNR dùng X = exploratory → cần quy ước trong template plan
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** NR-DA-XEM-TIN-GUI — Phase 2 (`qa/test-plans/TP-NR-DA-XEM-TIN-GUI.md` §1.3 ghi chú "Đặt tên nhóm") + Phase 3 (khối "Hồi quy (X) R1…R10", nhóm B charter `XP`)
- **Loại:** template-gap
- **Friction:** Brief của orchestrator cho planner gọi **X = nhóm hồi quy** (R1–R10) và đặt exploratory / perf-smoke là **XP**; hai plan trước (TP-G034, TP-CRNR-TRINH-XEM-ANH) dùng **X = exploratory**. Planner phải ghi chú lệch ngay trong plan để writer theo; khi đọc chéo giữa các feature (matrix, memory, quality-trend) "17 hồi quy X" và "charter X" dễ bị hiểu ngược. Run này giữ X = hồi quy, XP = exploratory như plan đã ghi; không sửa lại.
- **Đề xuất:** cố định quy ước tên nhóm trong `qa/test-plans/_template.md` (và nhắc ở `qa-test-planner`): **N1…Nn** = nhóm theo BR/AC, **R** = hồi quy (R1…Rn, bảng ma trận hồi quy), **X** = exploratory / perf-smoke (như TP-G034 / TP-CRNR); brief orchestrator không đặt tên nhóm khác template. Feature này giữ nguyên X = hồi quy / XP = exploratory (đã ghi chú trong plan) — không đổi ID case.
- **Ưu tiên:** P2
- **Status:** open

### HB-028 — Run song song 3 writer EPIC-WS-US1 bị huỷ giữa chừng do giới hạn 5 giờ của model → 2 writer chết, file `_parts` dở
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** EPIC-WS-US1 — Phase 3 (3 writer song song, `wiki/qa/test-cases/_parts/EPIC-WS-US1-P1.md` / `-P2.md` / `-P3.md` còn dở, chưa ghép, chưa có `qa/test-cases/EPIC-WS-US1.md`); đối chứng EPIC-SDT-US12 cùng ngày (1 writer, 132 case, xong một lượt — Lịch sử cập nhật của `qa/test-cases/EPIC-SDT-US12.md`)
- **Loại:** process-debt
- **Friction:** Run EPIC-WS-US1 tách 3 writer chạy song song; giữa chừng chạm giới hạn 5 giờ sử dụng của model nên run bị huỷ, 2 writer chết khi đang viết. Ba file `_parts` nằm lại ở trạng thái dở, không biết khối nào đã viết xong / khối nào cắt ngang, nên không dùng tiếp được mà không đọc lại toàn bộ. Song song làm tốn quota nhanh hơn (3 writer cùng đọc nguồn lớn) và khi đứt thì mất nhiều hơn. Cùng họ với HB-019 (phiên bị ngắt làm mất việc của writer) và HB-025 (ghép phần song song lệch dữ liệu).
- **Đề xuất:** (a) `qa-orchestrator`: feature ước **≤ ~130 case** → dùng **1 writer** (US12 làm vậy, 132 case, ổn, không phải ghép); chỉ tách song song khi lớn hơn rõ rệt hoặc có slice độc lập; (b) khi chạy song song, `qa-test-case-writer` ghi file **theo khối BR** (mỗi khối một lần Edit/append) và **đóng khối sau mỗi BR** — ghi dòng mốc "Khối BRxx xong: [ID đầu]–[ID cuối]" ngay trong file — để phần đã viết dùng được khi phiên chết; hand-back nêu khối cuối đã ghi (bổ sung HB-019); (c) trước khi dispatch nhiều writer, orchestrator ước lượng quota / thời gian còn lại; (d) việc dọn EPIC-WS-US1: đọc `_parts` hiện có, xác định khối hoàn chỉnh, viết tiếp phần thiếu bằng 1 writer rồi ghép.
- **Ưu tiên:** P1
- **Status:** open

### HB-029 — Lớp lỗi mới của feature bảo mật: "bất biến Pass rỗng" + bộ đếm khóa đăng nhập dùng chung tài khoản giữa các case
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** EPIC-SDT-US12 — Phase 8 review iter 0 (91, loop-back; `quality-trend.md` dòng EPIC-SDT-US12 iter 0): MF-3 nhóm N6 ([TMKG_34], [TMKG_39]–[TMKG_41], [TMKG_43]; [TMKG_39] bị US4:62 đăng xuất mọi thiết bị che) và MF-1 [TMKG_88] (bộ đếm khóa nhiễm từ [TMKG_32] bước 4 trên G0-2 — khóa ở lần 4 chứ không phải lần 5, US3:56); đã sửa ở loop-back 1 (định nghĩa BẤT-BIẾN-MK "Chống Pass rỗng", quy ước "Bộ đếm khóa" trong Quy ước dữ liệu của `qa/test-cases/EPIC-SDT-US12.md`)
- **Loại:** checklist-fix
- **Friction:** Hai lỗi chỉ có ở feature bảo mật / đăng nhập, checklist writer chưa có: (1) **bất biến Pass rỗng** — case kiểm phủ định ("mật khẩu đã có **không** bị ghi đè") sẽ đạt mặc định nếu lần gửi thử không bao giờ tới server (màn 03 không mở, nút mờ, thiết bị đã bị đăng xuất), tức Pass mà không kiểm gì; (2) **trạng thái chia sẻ ẩn** — bộ đếm sai mật khẩu / khóa đăng nhập tính theo tài khoản, case trước để lại lần sai trên cùng tài khoản làm case sau khóa sớm hơn kỳ vọng; tài khoản bền chưa có mật khẩu (G0r / G1r) còn cộng dồn qua vòng / retest vì không reset được bằng đăng nhập đúng.
- **Đề xuất:** thêm vào checklist `qa-test-case-writing` (mục bảo mật) và `qa-reviewer`: (a) **mỗi bất biến phủ định phải kèm bằng chứng hành động đã thực sự xảy ra** (video thấy request / nút đang tải, proxy log, log server) — không có bằng chứng → `NA` kèm lý do, không ghi Pass; Expected ghi rõ dòng "chống Pass rỗng"; (b) **tài khoản dùng chung giữa các case phải ghi trạng thái bộ đếm / khóa ở Precondition** (số lần sai hiện tại, đã đăng nhập đúng để về 0 chưa, còn trong 15 phút khóa không) và thứ tự chạy; case cố ý khóa chạy cuối trên tài khoản đó; (c) quy ước chung ở `qa-test-data`: trạng thái tích lũy theo tài khoản (bộ đếm khóa, hạn mức OTP theo SĐT) là "dữ liệu tiêu hao", phải có bảng theo dõi như tài khoản tươi.
- **Ưu tiên:** P1
- **Status:** open

### HB-030 — "Kênh kiểm": case assert câu thông báo trên web trong khi web làm sau app (EPIC-SDT:180) → template plan mobile cần kênh kiểm độc lập định nghĩa sẵn
- **Phát hiện ngày:** 2026-11-04
- **Phát hiện trong task:** EPIC-SDT-US12 — Phase 8 review iter 0 → loop-back 1 (SF-2 "Web ẩn danh" → "Kênh kiểm", Q-25 mới) và review iter 1 (SF-A [TMKG_89] Expected bước 2 assert câu US4 nguyên văn trên web; SF-B Quên mật khẩu trên web ở [TMKG_39] / [TMKG_89] / [TMKG_90]) — `qa/test-cases/EPIC-SDT-US12.md` Quy ước dữ liệu "Kênh kiểm", Q-25
- **Loại:** template-gap
- **Friction:** Feature mobile cần kiểm mật khẩu phía server mà không làm hỏng phiên app đang test, writer mặc định dùng "web ẩn danh" và assert nguyên văn câu thông báo US3 / US4 trên web. Nhưng EPIC-SDT:180 ghi web làm sau app (cùng API, release riêng) — web có thể chưa có đăng nhập email / SĐT + mật khẩu (US3) hay Quên mật khẩu (US4), nên các case đó không chạy được hoặc assert sai câu chữ. Phải sửa qua 2 vòng review (loop-back 1 + sau iter 1) mới đồng bộ hết.
- **Đề xuất:** `qa/test-plans/_template.md` (phần môi trường / dữ liệu cho feature mobile) và `qa-test-planner`: định nghĩa sẵn mục **"Kênh kiểm"** — kênh độc lập để kiểm trạng thái phía server, **ưu tiên máy app thứ hai đã đăng xuất** (case 2 thiết bị → máy thứ ba); web chỉ dùng khi đã xác nhận web có chức năng tương ứng; câu thông báo nguyên văn chỉ assert trên kênh cùng nền tảng với spec; evidence ghi rõ kênh. Intake hỏi sớm "nền tảng còn lại đã có chức năng phụ thuộc chưa" (như Q-25) thay vì để writer tự giả định.
- **Ưu tiên:** P2
- **Status:** open

### HB-031 — Agent `qa-intake-classifier` không có công cụ Edit → không đính chính intake tại chỗ được, orchestrator phải chuyển sang general-purpose
- **Phát hiện ngày:** 2026-11-14
- **Phát hiện trong task:** CR-THONG-BAO-CHAT — sau Phase 2–3 và review loop 0 (`wiki/qa/intake/INTAKE-CR-THONG-BAO-CHAT.md`: đính chính khai hard gate `[]` → `[security-test, cross-service-e2e]`, R1…R8 → HQ-1…HQ-8, thêm Q-19…Q-35, GA-08…GA-11; dòng Lịch sử 2026-11-14)
- **Loại:** process-debt
- **Friction:** Agent `qa-intake-classifier` chỉ có công cụ ghi cả file (không có Edit) nên khi intake đã bàn giao cần sửa nhiều chỗ nhỏ (hard gate, mã trùng, bổ sung 17 Q) thì không sửa tại chỗ được mà phải ghi đè nguyên file lớn (rủi ro mất nội dung, như HB-019). Orchestrator phải chuyển việc sang `general-purpose` mới đính chính được. Cùng họ với HB-024 (đổi agent phải nhắc lại giới hạn tools).
- **Đề xuất:** (a) thêm `Edit` vào tools của `agents/qa-intake-classifier.md` (giữ cấm Bash / git), hoặc (b) thêm vào `qa-orchestrator` quy ước "đính chính intake sau Phase 2–3 = giao `general-purpose` + brief chỉ Read / Edit, ghi dòng vào Lịch sử cập nhật của intake, không đánh số lại R / Q / GA / Đ"; (c) cho phép orchestrator gọi classifier ở chế độ "đính chính" với danh sách thay đổi cụ thể.
- **Ưu tiên:** P1 (nâng từ P2 ngày 2026-11-17: lặp lần 2 ở NR-DOI-TEN-NHANH, xem Bổ sung)
- **Status:** open
- **Bổ sung 2026-11-17 (NR-DOI-TEN-NHANH, theo báo của orchestrator):** lặp lại, và không riêng `qa-intake-classifier` — agent plugin chạy sửa `wiki/qa/intake/INTAKE-NR-DOI-TEN-NHANH.md` cũng **không có công cụ Edit**, nên **mỗi lần sửa phải ghi lại cả file intake bằng Write — 4 lần trong một run** (đính chính sau Phase 2–3, sửa theo review loop 0, loop 1 thêm mục Dev #6 vào Q-21, sửa chữ sót). Rủi ro như đã nêu: một lần Write thiếu / cắt cụt là mất nội dung intake (503 dòng) mà không có cảnh báo. Đề xuất thêm: (d) **orchestrator kiểm ngay sau mỗi lần agent Write lại intake** — so số dòng + số mục (§1…§12, Q-01…Q-32, GA-01…GA-09, Đ-01…Đ-10) và Grep các mã neo trước / sau; lệch → khôi phục từ git (`git diff` / bản ở working tree trước đó) trước khi chạy tiếp; (e) nếu chưa thêm được `Edit` vào tools: brief agent phải kèm câu "Read cả file → sửa trong bộ nhớ → Write đủ nội dung, không rút gọn", và intake có dòng "Số dòng / số Q" ở front matter để đối chiếu.

### HB-032 — Agent plugin chạy model `claude-sonnet-5-5` lỗi API 403 (Cloudflare `authentication_failed`) giữa chừng → mất việc / mất báo cáo
- **Phát hiện ngày:** 2026-11-14
- **Phát hiện trong task:** CR-THONG-BAO-CHAT — Phase 2 (planner) và Phase 3 (writer P2), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Hai lượt agent plugin chạy model `claude-sonnet-5-5` bị lỗi API 403 (Cloudflare `authentication_failed`) giữa chừng: (1) một lượt `qa-test-planner` chết khi chưa ghi gì → phải chạy lại từ đầu; (2) một lượt `qa-test-case-writer` P2 đã ghi xong file `_parts` nhưng chết trước khi báo cáo → orchestrator không có hand-back (khối cuối đã ghi, Q mới đề xuất, friction) và phải đọc file để suy ra trạng thái. Khác HB-024 (plugin báo "synced for another account" ngay khi gọi): ở đây agent chạy được rồi mới lỗi. Cùng họ HB-019 / HB-028 (phiên đứt làm mất việc); chưa xác định nguyên nhân gốc (xác thực org hay giới hạn phía API).
- **Đề xuất:** (a) `qa-orchestrator`: sau mỗi lượt agent lỗi API, kiểm file đầu ra (Glob + đọc dòng cuối) trước khi chạy lại — file đã ghi xong thì không viết lại, chỉ yêu cầu một lượt "hand-back" ngắn; (b) writer ghi mốc "Khối … xong: [ID đầu]–[ID cuối]" và danh sách Q mới ngay trong file (bổ sung HB-019 / HB-028) để mất báo cáo không mất thông tin; (c) planner ghi khung plan sớm (header + §1) trước khi đọc nguồn sâu; (d) thử lại với model khai trong frontmatter nếu 403 lặp, ghi một lần ở đầu run (như HB-024 c). Lỗi 403 lặp ≥ 2 lượt trong một run → dừng và báo user, không tự thử vô hạn.
- **Ưu tiên:** P1
- **Status:** open

### HB-033 — Tài liệu nguồn là tài liệu kỹ thuật của Dev (không BR / AC / version): mẫu "trục R tự dựng + GA-01 + Q-01" cần đưa vào skill
- **Phát hiện ngày:** 2026-11-14
- **Phát hiện trong task:** CR-THONG-BAO-CHAT — Phase 1 intake (§2.1 R-01…R-15, §9 Q-01, §10 GA-01) + Phase 3 (`qa/test-cases/CR-THONG-BAO-CHAT.md` đầu file, điều kiện GA-01)
- **Loại:** missing-skill
- **Friction:** `tailieu/chat-notification-telegram-doc.md` (mã tác vụ 260910002_305) do Dev viết, mô tả cơ chế và vận hành (cửa sổ gom, env, log, rollback) kèm 9 kịch bản §6; không có BR / AC, không version, không BA phụ trách. Pipeline hiện chỉ có hai kiểu nguồn: spec BA (có BR / AC) và tài liệu viết từ code có AC gộp (HB-014). Lần này phải tự xử lý: (1) **trục R-01…R-15 do QA tự đánh** + 9 kịch bản §6 đóng vai AC; (2) **GA-01** "Pass = đúng như tài liệu Dev mô tả, chưa khẳng định đúng nghiệp vụ" áp cho mọi số phủ; (3) **Q-01** hỏi BA / PO tài liệu có là yêu cầu nghiệm thu không (chặn toàn cục → giả định minh bạch, không `Chờ` hàng loạt); (4) quy ước Trace `TBCH-DOC:<dòng>` thay vì BR / AC. Reviewer loop 0 bắt MF-1: nhóm A khẳng định điều tài liệu không nói ("log không chứa nội dung tin") — lỗi đặc trưng của loại nguồn này, vì dễ lấy suy luận QA làm kỳ vọng.
- **Đề xuất:** thêm vào `qa-intake-classifier` + `qa-test-case-writing` mục "Nguồn là tài liệu kỹ thuật của Dev (không BR / AC)": (a) QA đánh R-nn theo hành vi tài liệu khẳng định, mỗi R trích số dòng; (b) GA-01 mẫu + Q-01 mẫu (nguồn có là yêu cầu nghiệm thu?) bắt buộc ở intake; (c) mọi điều không có trong tài liệu = `[suy luận QA]` / nhóm B ĐO & GHI, **không** vào Expected nhóm A; (d) "kịch bản" trong tài liệu được coi là AC nếu có (TP §4.2 mỗi kịch bản ≥ 1 case không `Chờ`); (e) matrix ghi cột "# AC" = n/a kèm số R. Liên quan HB-014 (nguồn viết từ code, AC gộp) — hai mẫu nên cùng nằm trong một mục "nguồn không phải spec BA".
- **Ưu tiên:** P1
- **Status:** open

### HB-036 — Writer song song 2 phần: 19 case trùng ở vùng chồng lấn (header ↔ sidebar, ngắt kết nối, danh sách hội thoại) → brief phải khoanh vùng chồng lấn
- **Phát hiện ngày:** 2026-11-17
- **Phát hiện trong task:** NR-DOI-TEN-NHANH — Phase 3 (2 writer P1 / P2 song song, gộp thành `qa/test-cases/NR-DOI-TEN-NHANH.md`; bảng ánh xạ ID gộp ở `wiki/qa/_backup/NR-DOI-TEN-NHANH_2026-11-16_parts/NR-DOI-TEN-NHANH-map.md`), theo báo của orchestrator + REVIEW §2 "Gộp P1 / P2"
- **Loại:** checklist-fix
- **Friction:** Chia 2 phần theo nhóm N nhưng NR có vùng chung: icon ở **header** và popup ở **sidebar** dùng cùng dữ liệu (NR-01), hội thoại **ngắt kết nối**, và **danh sách hội thoại** (NR-02 / AC-05). Cả hai writer cùng viết case cho các vùng này → khi gộp có **19 case trùng** (247 − 19 = 228 theo map, trước khi thêm 3 case ở loop 1 → 231), phải gộp tay từng cặp và quy về một mã. Cùng họ HB-025 (writer song song → ghép chưa đồng bộ): HB-025 nói về dữ liệu dùng chung lệch, đây là **case chồng lấn**; Q tạm `Q-P1-01…05` / `Q-P2-01…04` phải đánh lại thành Q-24…Q-32. May là reviewer loop 0 kiểm lại: 0 ID tạm sót, 0 Purpose trùng, 0 xung đột tên dữ liệu — nhưng đó là công của lượt gộp chứ không do brief.
- **Đề xuất:** (a) brief cho writer song song PHẢI có bảng "**vùng chồng lấn**": mỗi vùng (header, sidebar, ngắt kết nối, danh sách hội thoại, popup dùng chung…) khai **một** phần sở hữu, phần kia chỉ được tham chiếu `[<Mã>_<NN>]` của phần sở hữu, không viết lại; (b) orchestrator tách phần theo **vùng giao diện / đối tượng**, không chỉ theo nhóm N, khi NR có ≥ 2 vị trí dùng chung dữ liệu; (c) bước ghép có script so Purpose / Steps gần trùng (cặp case cùng Precondition + Steps khác ≤ 1 bước) và liệt kê trước khi gộp; (d) Q tạm đặt tiền tố phần (`Q-P1-nn`) là quy ước tốt — đưa vào skill kèm bước "đánh lại số Q sau gộp, không để ID tạm sót" (reviewer đã grep `P1_` / `P2_` / `Q-P1/P2`).
- **Ưu tiên:** P1
- **Status:** open

### HB-037 — Chèn case giữa nhóm A buộc đánh số lại (+3) trái rule skill "lấy số kế tiếp" → cần quyết định quy ước
- **Phát hiện ngày:** 2026-11-17
- **Phát hiện trong task:** NR-DOI-TEN-NHANH — sửa theo review loop 0: MF-3 thêm 3 case Negative AC-02 / AC-03 ([DTNH_49]–[DTNH_51]); case cũ [49]–[228] dịch thành [52]–[231]; REVIEW "Lưu ý đánh số" + L1.3
- **Loại:** rule-clarification
- **Friction:** Rule `qa-test-case-writing` là **lấy số kế tiếp** (không đánh số lại, ID cũ giữ nguyên để Round / Evidence / tham chiếu không lệch). Nhưng bộ case xếp theo nhóm N (Positive → Negative → Edge) và Trace AC theo nhóm, nên 3 case Negative của AC-02 / AC-03 phải nằm **giữa nhóm A** → writer đánh số lại +3 cho 180 case sau. Hệ quả: (1) mọi `[DTNH_n]` trong Precondition / Steps / Expected / Note phải dịch (reviewer kiểm 62 case đổi + so với bản cũ: 0 lệch, nhưng tốn công); (2) review loop 0 và dòng quality-trend 17/11 đầu tiên **dùng ID cũ**, loop 1 dùng ID mới → phải ghi chú đối chiếu (append-only, không sửa dòng trend); (3) bất cứ nơi nào ngoài file case trích ID (câu hỏi gửi BA, Outline, notes) sẽ lệch — lần này intake / TP chỉ trích [DTNH_50] nên thoát. Design-only chưa có run nên chưa mất Round / Evidence; **sau khi có run thì đánh số lại là phá evidence**.
- **Đề xuất:** quyết định một quy ước, ghi vào skill: (a) **trước khi có run / trước khi bàn giao ngoài** (design-only, chưa commit, chưa Outline) được đánh số lại, bắt buộc kèm bảng ánh xạ ID cũ → mới trong Lịch sử cập nhật + script kiểm tham chiếu chéo; **sau đó** chỉ lấy số kế tiếp (ID ≥ N+1) và để thứ tự trong bảng theo vị trí logic, ID không cần liên tục theo hàng; hoặc (b) luôn lấy số kế tiếp, chấp nhận ID không đơn điệu theo nhóm, ma trận NR / AC → case là nơi truy theo AC; hoặc (c) dành khoảng ID dự phòng cuối mỗi nhóm N (vd N2 dành 3 số). Chọn (a) hoặc (b) tùy Hồng; nếu (a) thì ghi mốc "đóng băng ID" (commit đầu tiên của file case).
- **Ưu tiên:** P1
- **Status:** open

### HB-038 — Scratchpad dùng chung giữa các subagent → ghi đè script của nhau; mỗi agent dùng thư mục con riêng
- **Phát hiện ngày:** 2026-11-17
- **Phát hiện trong task:** NR-DOI-TEN-NHANH — Phase 3 (2 writer song song) và Phase 8 (reviewer `an.py`, `orig.md` trong scratchpad), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Các subagent của cùng phiên dùng chung một thư mục scratchpad nên **script trùng tên (vd `check.py`, `count.py`) của agent này bị agent kia ghi đè** — kết quả đếm có thể là của script khác mà không ai biết; reviewer phải dựng lại script và giữ bản case loop 0 (`scratchpad/orig.md`) để so sánh loop 1. Khác HB-035 (scratchpad bị dọn khi phiên kết thúc): ở đây là **tranh chấp tên file trong cùng phiên**. Dấu vết: mục Thống kê của các file case cũ ghi "script trong scratchpad của phiên /qa-orchestrator".
- **Đề xuất:** (a) brief của orchestrator ghi rõ "script / file tạm của bạn đặt trong `<scratchpad>/<tên-agent>-<phần>/`" (vd `.../writer-p1/`, `.../reviewer/`), không ghi trực tiếp vào gốc scratchpad; (b) script dùng lại nhiều agent (đếm Thống kê, kiểm tham chiếu chéo) → lưu trong repo cùng chỗ với brief (`wiki/qa/features/<ID>/count.py`, xem HB-035 a), agent chỉ đọc, không sửa; (c) mỗi script đầu ra in kèm tên script + giờ chạy để so lại khi nghi ngờ; (d) bản case "trước khi sửa" để so loop sau → ghi vào `wiki/qa/_backup/<ID>_<ngày>_pre-<lượt>/` (đã làm với các run trước) thay vì scratchpad.
- **Ưu tiên:** P2
- **Status:** open

### HB-039 — Writer subagent không tìm thấy skill `qa-test-case-writing` vì file trong repo tên `skill.md` (chữ thường), agent fallback phải đọc bản plugin
- **Phát hiện ngày:** 2026-11-17
- **Phát hiện trong task:** GONI-US3 — Phase 3 (7 writer part song song, `wiki/qa/test-cases/_parts-GONI-US3/`), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Các writer subagent không tìm thấy skill `qa-test-case-writing` vì file trong repo là `qa-test-case-writing/skill.md` (chữ thường), trong khi cơ chế nạp skill tìm `SKILL.md` (chữ hoa). Agent fallback phải tự đọc bản skill trong plugin để lấy rule (định dạng Expected theo bước, nhóm A / B, `Chờ Q-nn`, `Blocked`, `ĐO & GHI`) — tốn lượt, và nếu bản plugin lệch bản repo thì rule áp dụng có thể lệch mà không ai biết. Cùng họ HB-024 (agent / skill plugin không nạp được → phải đi đường vòng).
- **Đề xuất:** (a) đổi tên `qa-test-case-writing/skill.md` → `SKILL.md` (kiểm các skill khác cùng thư mục có cùng lỗi tên không; `git mv` để giữ lịch sử); (b) tới khi đổi: brief orchestrator cho writer ghi đường dẫn tuyệt đối tới file skill cần đọc, thay vì dựa vào việc nạp theo tên; (c) nếu có hai bản (repo và plugin) thì ghi rõ bản nào là bản hiệu lực.
- **Ưu tiên:** P1
- **Status:** open

### HB-040 — Agent intake ghi lại cả file khi chỉ cần sửa một đoạn (không có tool Edit) → từng gây lỗi gõ
- **Phát hiện ngày:** 2026-11-17
- **Phát hiện trong task:** GONI-US3 — sửa `wiki/qa/intake/INTAKE-GONI-US3.md` sau Phase 3 / review, theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Agent chạy sửa intake không có công cụ Edit nên mỗi lần chỉ cần đổi một đoạn vẫn phải ghi lại cả file bằng Write; lần này việc ghi lại từng gây **lỗi gõ** (chữ / mã bị sai trong phần không định sửa). Lặp lại HB-031 (kèm Bổ sung 2026-11-17 NR-DOI-TEN-NHANH: 4 lần Write lại intake trong một run) — lần thứ ba, và lần này đã có hậu quả hỏng nội dung nhỏ chứ không chỉ rủi ro.
- **Đề xuất:** gộp xử lý với HB-031: (a) thêm `Edit` vào tools của agent intake / agent sửa intake (giữ cấm Bash / git); (b) giữa chừng chưa làm được: sau mỗi lần agent Write lại intake, orchestrator hoặc reviewer chạy kiểm tra (so số dòng + số mục §, Q / GA / Đ, Grep mã neo trước / sau; `git diff` phần không định sửa phải trống) trước khi chạy tiếp; (c) brief ghi rõ "Read cả file → sửa → Write đủ nội dung, không rút gọn, không gõ lại chữ ngoài đoạn cần sửa". Đề xuất nâng HB-031 lên P0 nếu còn lặp.
- **Ưu tiên:** P1
- **Status:** open

### HB-041 — Mã tạm Q-P / GA-P và đánh số lại sau gộp làm ID trong intake lệch bảng Q chính thức (SF-L1-1) → chốt ID cuối trước khi intake ghi "Ảnh hưởng"
- **Phát hiện ngày:** 2026-11-17
- **Phát hiện trong task:** GONI-US3 — Phase 3 gộp 7 part + Phase 8 review loop 1 (`wiki/qa/reviews/REVIEW-GONI-US3.md`, phát hiện mới SF-L1-1; ánh xạ ID cũ → mới ở `wiki/qa/test-cases/_parts-GONI-US3/ID-MAP.md`)
- **Loại:** process-debt
- **Friction:** Writer song song đánh Q / GA tạm theo tiền tố part (`Q-P1-nn`, `GA-P…`), sau gộp mới đánh lại chính thức (Q-30…Q-47, GA-17…GA-22). Intake được cập nhật Q-30…Q-47 với cột "Ảnh hưởng" **trước khi** số cuối chốt nên trỏ **ID part-local**, lệch bảng Q ở file case — reviewer loop 1 trừ điểm ② Attribution (4/5) và ghi SF-L1-1 (should-fix low, sót ở loop 0, loop 0 không bắt vì chỉ kiểm file case). Cùng họ HB-013 (Q trùng giữa slice) và HB-036 (Q tạm `Q-P1/P2` đánh lại sau gộp), HB-037 (đánh số lại sau gộp): mỗi lần gộp part / chèn case là một cơ hội cho ID tham chiếu chéo lệch.
- **Đề xuất:** (a) quy trình gộp: **chốt ID cuối (Q / GA / case) trong `ID-MAP.md` trước**, rồi mới cho agent intake ghi "Ảnh hưởng" / cột tham chiếu; intake không được ghi ID part-local; (b) bước gộp có script quét intake + plan + file case tìm ID tạm còn sót (`Q-P\d`, `GA-P\d`, `P\d_\d+`) và đối chiếu Q-nn giữa intake và bảng "Câu hỏi cần chốt" của file case; (c) reviewer loop 0 kiểm tham chiếu chéo cả intake + plan, không chỉ file case; (d) với feature nhiều part, orchestrator cấp **dải Q / GA cho từng part trước khi viết** (vd P1: Q-30…Q-34) để khỏi đánh lại (quy ước HB-020 "đánh số tiếp từ Q cuối" khó áp khi chạy song song).
- **Ưu tiên:** P1
- **Status:** open

### HB-042 — Gộp 8 part ~600 KB phải dùng general-purpose có Bash vì `qa-test-case-writer` không có Bash → cần một đường gộp part chuẩn
- **Phát hiện ngày:** 2026-11-18
- **Phát hiện trong task:** GONI-US4 — Phase 3 bước gộp 8 part (`wiki/qa/test-cases/_parts-GONI-US4/`, ~600 KB, 483 dòng case → file `wiki/qa/test-cases/GONI-US4.md`), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Agent `qa-test-case-writer` không có Bash nên không tự gộp được 8 part dung lượng lớn (Read không nạp nổi, Write lại cả file thì vừa tốn vừa rủi ro mất nội dung); orchestrator phải chuyển việc sang `general-purpose` có Bash để nối part, đánh lại ID, đổi mã Q / GA tạm, dựng Thống kê và ma trận. Cùng họ HB-031 / HB-040 (agent thiếu tool đúng chỗ → đổi agent) và HB-037 / HB-041 (đánh lại ID ở bước gộp). Lần thứ hai gộp nhiều part (GONI-US3 gộp 7 part), nhưng đây là lần đầu bước gộp bắt buộc phải có Bash vì quy mô.
- **Đề xuất:** (a) viết **script gộp part dùng chung** lưu trong repo (vd `wiki/qa/features/<ID>/merge_parts.py` hoặc `scripts/qa-merge-parts.py`): nối part theo thứ tự, đánh lại ID liên tục, đổi Q / GA tạm theo bảng `ID-MAP.md`, in Thống kê (đếm A / B / Chờ / gate) và kiểm tham chiếu chéo; orchestrator chạy script thay vì giao cho agent; (b) hoặc thêm Bash (chỉ đọc / ghi trong `wiki/qa/`, cấm git) cho agent gộp; (c) ghi vào brief orchestrator: "feature ≥ 4 part → bước gộp dùng general-purpose có Bash ngay từ đầu, không thử writer trước".
- **Ưu tiên:** P2
- **Status:** open

### HB-043 — Agent intake không có Edit nên ghi lại toàn bộ file bằng Write → orchestrator phải kiểm lại nội dung (lần 4: GONI-US4)
- **Phát hiện ngày:** 2026-11-18
- **Phát hiện trong task:** GONI-US4 — cập nhật `wiki/qa/intake/INTAKE-GONI-US4.md` (thêm Q-33…Q-61, GA-19…GA-32 sau bước gộp), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Agent intake không có công cụ Edit nên mỗi lần bổ sung một đoạn đều Write lại cả file; rủi ro **mất / sai nội dung ngoài đoạn cần sửa** vẫn còn, orchestrator phải tự kiểm lại sau mỗi lần ghi (số dòng, số mục §, Q / GA / Đ, mã neo). Lặp HB-031 và HB-040 (đã có hậu quả lỗi gõ ở GONI-US3) — lần thứ tư (HB-031, rồi NR-DOI-TEN-NHANH, GONI-US3, GONI-US4). Không ghi nhận mất nội dung ở run này, nhưng không có cơ chế tự động chặn.
- **Đề xuất:** **gộp xử lý với HB-031 / HB-040** thay vì mở thêm hướng mới: (a) thêm `Edit` vào tools của agent intake (giữ cấm Bash / git) — việc này đã đề xuất 2 lần, nên **nâng HB-031 lên P0**; (b) trong khi chưa sửa: orchestrator chạy kiểm tra trước / sau mỗi lần agent Write lại intake (so số dòng, số mục §, đếm `### Q-`, `GA-`, `Đ-`, `git diff` phần không định sửa phải trống) — đưa thành script dùng chung ở `wiki/qa/features/<ID>/` (xem HB-035 a); (c) brief ghi "Read cả file → sửa → Write đủ nội dung, không rút gọn, không gõ lại chữ ngoài đoạn cần sửa".
- **Ưu tiên:** P1
- **Status:** open

### HB-044 — ID-MAP sau gộp làm intake lệch ID (SF-2) → đổi tham chiếu ngay ở bước gộp, không để intake / plan trỏ ID part-local
- **Phát hiện ngày:** 2026-11-18
- **Phát hiện trong task:** GONI-US4 — Phase 3 gộp 8 part (`wiki/qa/test-cases/_parts-GONI-US4/ID-MAP.md`) + Phase 8 review (`wiki/qa/reviews/REVIEW-GONI-US4.md`, finding SF-2 loop 0, loop 1 kiểm lại), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Sau gộp, case và Q / GA được đánh lại theo `ID-MAP.md`, nhưng intake (và plan) đã trích **ID cũ / part-local** nên lệch bảng chính thức trong file case (SF-2). Lặp HB-041 (GONI-US3, SF-L1-1), HB-036 / HB-037 / HB-013: **cùng một lỗi lần thứ tư**, nghĩa là đề xuất của HB-041 (chốt ID cuối trước khi intake ghi "Ảnh hưởng") chưa được áp vào quy trình gộp.
- **Đề xuất:** thêm vào bước gộp (brief `BRIEF.md` mục "Bước gộp") hai việc **bắt buộc, làm ngay trong cùng bước**: (1) từ `ID-MAP.md` sinh lệnh thay thế và áp lên intake + plan (hoặc cho agent intake danh sách thay thế) trước khi coi gộp là xong; (2) chạy script quét `Q-P\d`, `GA-P\d`, `P\d_\d+`, ID case cũ trong intake + plan + file case, kết quả 0 mới sang Phase 8. Xử lý cùng HB-041 (đánh dấu HB-041 là bản gốc, HB-044 là lặp lần 2); nếu còn lặp ở run sau → gom thành ADR "quy trình gộp part".
- **Ưu tiên:** P1
- **Status:** open

### HB-045 — Ghi nhận: agent plugin `tester-skill:qa-*` chạy được trong run này (không lỗi org) → HB-024 có thể không còn xảy ra
- **Phát hiện ngày:** 2026-11-18
- **Phát hiện trong task:** GONI-US4 — toàn run `/qa-orchestrator` (intake, plan, writer, reviewer), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Không có friction mới — ghi nhận để đối chiếu. HB-024 (04/11) ghi agent plugin `tester-skill:qa-*` báo "plugin was synced for another account" nên phải chạy general-purpose + đọc `agents/<tên>.md`; run GONI-US4 các agent plugin chạy bình thường, không phải fallback. Chưa rõ nguyên nhân hết lỗi (đăng nhập đúng org / plugin 1.0.2 đã vào thư viện GOPANY.LTD / lỗi tạm); các giới hạn tools của từng agent (HB-031 / HB-040 / HB-042) vẫn còn.
- **Đề xuất:** (a) giữ cả hai cách trong brief (agent plugin trước, fallback `general-purpose` + đọc file agent nếu lỗi org) cho tới khi có ≥ 3 run liên tiếp không lỗi; (b) khi đủ 3 run, chuyển HB-024 sang `done` kèm điều kiện tái hiện (login đúng org, plugin 1.0.2); (c) ghi trong brief orchestrator agent nào đã chạy qua plugin / agent nào fallback để so sánh giữa các run.
- **Ưu tiên:** P2
- **Status:** open

### HB-046 — `qa-intake-classifier` không có Edit / Bash; một số writer không có Bash nên tự kiểm bằng Grep, không chạy được script (lần 5: NR-THONG-TIN-TK-NHOM-CHUNG)
- **Phát hiện ngày:** 2026-12-03
- **Phát hiện trong task:** NR-THONG-TIN-TK-NHOM-CHUNG — đợt 1 + đợt 2 (sửa `wiki/qa/intake/INTAKE-NR-THONG-TIN-TK-NHOM-CHUNG.md` dài; writer P2 / P4 / P5 tự kiểm), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Agent `qa-intake-classifier` không có công cụ Edit và Bash nên không sửa được file intake dài tại chỗ; orchestrator phải chuyển nội dung đã soạn sẵn sang `general-purpose` để chèn vào intake. Một số writer cũng không có Bash nên tự kiểm số case / 15 ô / ID trùng bằng Grep, không chạy được script đếm (qa-wiki-logger lần này cũng không có Bash, đếm lại bằng Grep có regex theo cột). Lặp HB-031 / HB-040 / HB-043 (intake không có Edit — lần thứ năm) và HB-042 (agent thiếu Bash ở bước cần script).
- **Đề xuất:** gộp xử lý với HB-031 / HB-040 / HB-043 (đề xuất nâng HB-031 lên P0 vẫn chưa thực hiện): (a) thêm `Edit` vào tools của agent intake (giữ cấm git); (b) cho writer và wiki-logger một đường kiểm bằng script chuẩn — thêm Bash giới hạn đọc `wiki/qa/`, hoặc script đếm dùng chung trong repo (`scripts/qa-count-cases.py`: đếm ID / 15 ô / A-B theo vị trí tiêu đề / `Chờ Q-nn` ở cột Expected / `ĐO & GHI` ở A) để orchestrator chạy thay agent; (c) trong brief ghi rõ agent nào có / không có Bash để không giao việc cần script cho agent không có.
- **Ưu tiên:** P1
- **Status:** open

### HB-047 — Phiên Claude Code kết thúc giữa chừng hai lần (01/12, 02/12) làm 3 writer và 3 agent sửa dừng dở; resume chạy tiếp được nhưng có agent ghi nhận sai trạng thái đĩa
- **Phát hiện ngày:** 2026-12-03
- **Phát hiện trong task:** NR-THONG-TIN-TK-NHOM-CHUNG — đợt 2 (writer P2 / P4 / P5) và các agent sửa theo review (đợt 1 loop 1, đợt 2), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Phiên kết thúc giữa chừng hai lần (01/12, 02/12): 3 writer và 3 agent sửa dừng dở. Gửi tin nhắn resume thì chạy tiếp được, nhưng có agent ghi nhận **sai trạng thái đĩa** (tin là đã ghi / chưa ghi một phần mà thực tế khác, vì không đọc lại file sau khi resume). Cùng họ HB-019 (phiên bị ngắt làm mất việc writer → Edit từng phần), HB-028 (run huỷ giữa Phase 3, file `_parts` dở), HB-032 / HB-034 (agent chết giữa chừng).
- **Đề xuất:** (a) brief writer / agent sửa: **ghi file sớm theo nhóm** (xong một nhóm plan thì ghi / Edit ngay, không dồn tới cuối), mỗi lần ghi để lại dấu mốc (dòng "Tiến độ: nhóm … xong" ở đầu file hoặc ghi chú trong `_brief-writer.md`); (b) tin nhắn resume mẫu bắt buộc có câu "**đọc lại file trên đĩa (Grep ID cuối, đếm dòng) trước khi làm tiếp, không dựa vào trí nhớ về lần ghi trước**"; (c) orchestrator sau resume kiểm độc lập (ID liên tục, số dòng, 15 ô) trước khi gọi reviewer.
- **Ưu tiên:** P1
- **Status:** open

### HB-048 — File `refs.py` không rõ nguồn ở gốc repo (nghi subagent tạo khi đếm / kiểm tham chiếu) — để Hồng xem, chưa xóa
- **Phát hiện ngày:** 2026-12-03
- **Phát hiện trong task:** NR-THONG-TIN-TK-NHOM-CHUNG — Phase 9 (`git status` có `?? refs.py` ở gốc repo), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Có file `refs.py` ở gốc repo (untracked), không rõ agent nào tạo, khi nào, để làm gì. Có thể do subagent (writer / reviewer) tạo khi đếm hoặc kiểm tham chiếu chéo `[TTN<n>_<NN>]` mà ghi ra gốc repo thay vì thư mục scratchpad riêng (cùng họ HB-038: scratchpad dùng chung / script ghi sai chỗ). qa-wiki-logger không đọc / sửa / xóa file này.
- **Đề xuất:** (a) Hồng xem `refs.py`: giữ (chuyển vào `scripts/` hoặc `wiki/qa/features/NR-THONG-TIN-TK-NHOM-CHUNG/`) hoặc xóa; (b) brief mọi agent ghi rõ "script tạm chỉ ghi vào thư mục scratchpad của agent, không ghi ở gốc repo"; (c) trước commit, orchestrator rà `git status` tìm file untracked lạ ở gốc repo và hỏi Hồng.
- **Ưu tiên:** P2
- **Status:** open

---

### HB-049 — Writer chèn chữ "Chờ Q-nn" làm con trỏ vào Expected của case khẳng định → Grep đếm `Chờ` ra 34 thay vì 26 (MF-2 đợt 3 NR-THONG-TIN-TK-NHOM-CHUNG)
- **Phát hiện ngày:** 2026-12-08
- **Phát hiện trong task:** NR-THONG-TIN-TK-NHOM-CHUNG — đợt 3 (P6), `REVIEW-NR-THONG-TIN-TK-NHOM-CHUNG-DOT3.md` §2 / §7 MF-2 (verify trên đĩa bằng script của reviewer)
- **Loại:** process-debt
- **Friction:** Writer P6 để con trỏ "(trang 403 xem [TTN6_21], Chờ Q-05)" trong ô Expected của 8 case khẳng định (nhóm A, không `Chờ`). Plan `:167` và các review trước đếm case `Chờ` bằng Grep cột Expected → ra 34 thay vì 26 (định nghĩa của writer: case có kỳ vọng `Chờ` của chính nó), làm AC-09 / AC-89 / BR-17 / BR-18 trông như mất case khẳng định và người chạy lọc theo "Chờ" có thể bỏ nhầm. Brief writer (`_brief-writer.md`) chưa có quy tắc "chữ `Chờ Q-nn` chỉ xuất hiện ở case thật sự `Chờ`"; đợt 1 + 2 không gặp vì không dùng con trỏ chéo. Reviewer bắt được ở loop 0, writer đã sửa (đợt 3 exit đạt). Chưa tái diễn ở feature khác — ghi nhận 1 lần.
- **Đề xuất:** (a) thêm vào brief writer / skill writer một dòng: con trỏ tới case `Chờ` viết "(hình thức …: xem [ID])", không chứa chuỗi `Chờ Q-`; (b) định nghĩa chuẩn một lần trong plan / template: "case `Chờ` = ô Expected của case chứa `Chờ Q-nn` làm kỳ vọng; đếm bằng Grep `Chờ Q-` ở cột Expected phải khớp số trong Thống kê"; (c) check cơ học trước Phase 8: số dòng Grep `Chờ Q-` trong cột Expected = số `Chờ` ghi ở Thống kê. Nếu lặp ở feature thứ 2 → nâng thành rule checklist-fix.
- **Ưu tiên:** P2
- **Status:** open

### HB-050 — Agent "đóng vai" phải dùng script Python vì Edit báo file đổi sau Read (theo báo của orchestrator, đợt 3 NR-THONG-TIN-TK-NHOM-CHUNG)
- **Phát hiện ngày:** 2026-12-08
- **Phát hiện trong task:** NR-THONG-TIN-TK-NHOM-CHUNG — đợt 3 (sửa file case P6 / intake sau review), theo báo của orchestrator; qa-wiki-logger không tự quan sát được, chỉ ghi lại
- **Loại:** process-debt
- **Friction:** Agent chạy theo kiểu "đóng vai" (general-purpose đọc `agents/<tên>.md`) gặp lỗi Edit "file đã đổi sau khi Read" nên phải sửa bằng script Python thay vì Edit từng đoạn. Cùng họ HB-019 / HB-047 (file bị đổi / phiên dừng giữa chừng, agent không đọc lại đĩa) và HB-046 (agent thiếu Edit / Bash). Nguyên nhân chưa xác định (nhiều agent cùng sửa một file? file bị hook / agent khác ghi giữa Read và Edit?).
- **Đề xuất:** (a) orchestrator không chạy song song hai agent sửa cùng một file case / intake; (b) brief agent sửa: Read lại ngay trước mỗi Edit, Edit theo chuỗi ngắn duy nhất; script Python chỉ làm đường lui và phải ghi vào scratchpad, không ghi ở gốc repo (HB-048); (c) orchestrator bổ sung chi tiết (agent nào, file nào, lần thứ mấy) để xác định nguyên nhân.
- **Ưu tiên:** P2
- **Status:** open

### HB-051 — Tên file trong zip macOS (Unicode NFD) làm Read báo "không tồn tại" → phải tạo symlink ASCII (`_src/`)
- **Phát hiện ngày:** 2026-12-12
- **Phát hiện trong task:** ADM-002 + ADM-003 (đợt 1 run Gopany Admin; `tailieu/Gopany-App/`; brief `wiki/qa/features/ADM/_brief-orchestrator.md` §7), theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Gói `tailieu/Gopany-App/` giải nén từ zip macOS giữ tên file dạng Unicode **NFD** (dấu tiếng Việt tách rời) nên Read theo đường dẫn gõ / copy bình thường (NFC) báo không tồn tại; Glob cũng không liệt kê qua symlink (chỉ Read mở được). Orchestrator phải tạo thư mục symlink tên ASCII `wiki/qa/features/ADM/_src/` (`A002.md`…`A005.md`, `00-CHUAN-CHUNG.md`…`08-…`, `nguon/*`, `anh/*`) rồi ép mọi agent dùng đường dẫn này; số dòng giống file gốc nên trích `A00n:dòng` vẫn đúng. Cùng họ HB-009 (Read lỗi với tên file có hậu tố "(1)/(2)" trong `tailieu/`).
- **Đề xuất:** (a) khi nhận tài liệu từ zip macOS, bước intake chạy chuẩn hoá tên về NFC (hoặc tạo symlink ASCII như lần này) **trước** khi giao agent; (b) đưa mẫu thư mục `_src/` + bảng "đường dẫn đọc được" vào brief orchestrator (đã làm ở run này, tái dùng cho feature sau); (c) ghi chú trong brief: Glob không thấy symlink, dùng đúng tên trong bảng; (d) dùng `__MACOSX/` làm dấu hiệu nhận biết gói NFD.
- **Ưu tiên:** P2
- **Status:** open

### HB-052 — GA nhắc ở Note mà cột Trace thiếu: lỗi lặp ở cả ADM-002 (SF-L1-1) và ADM-003 (MF-1) → đưa vào checklist writer + bước gộp
- **Phát hiện ngày:** 2026-12-12
- **Phát hiện trong task:** ADM-002 (`wiki/qa/reviews/REVIEW-ADM-002.md` loop 1, SF-L1-1) + ADM-003 (`wiki/qa/reviews/REVIEW-ADM-003.md` loop 0, MF-1; loop 1 SF-L1-3)
- **Loại:** checklist-fix
- **Friction:** Quyết định Hồng 12/12 #4 (brief §8.4): case dựa GA thì ghi `GA-nn` ở cột Trace. Writer vẫn để GA chỉ ở Note / Expected: **ADM-003** loop 0 = **44 case** thiếu GA ở Trace (must-fix MF-1, trừ ② Attribution; sửa ở loop 1 còn lệch chiều ngược 13 case — Trace có GA mà Note không ghi điều kiện, SF-L1-3); **ADM-002** loop 1 = **69 case / 73 cặp (case, GA)** nhắc GA ở Note mà Trace thiếu (GA-01 × 28, GA-03 × 12, GA-11 × 10 …; 4 case GA chưa duyệt: [KYTT_128], [213], [247], [561]), reviewer chỉ để should-fix vì không đổi Expected. Script kiểm của orchestrator báo "mọi GA-nn đều có trong Trace" nhưng reviewer quét **mọi cột** thì ra lệch — script chỉ quét một phần cột / một loại GA. Cùng họ HB-041 / HB-044 (tham chiếu chéo lệch sau gộp).
- **Đề xuất:** (a) thêm vào checklist writer + skill `qa-test-case-writing`: "mọi `GA-nn` xuất hiện ở Precondition / Steps / Data / Expected / Note phải có trong Trace, và ngược lại Trace có GA thì Note ghi 1 dòng điều kiện áp"; (b) bước gộp chạy script cơ học quét `GA-\d+` ở **tất cả cột** của dòng case so với cột Trace, kết quả 0 lệch mới sang Phase 8 (đặc biệt GA chưa duyệt); (c) reviewer phân loại mức: GA chưa duyệt = must-fix, GA đã duyệt = should-fix (đang không thống nhất giữa hai feature); (d) nếu lặp ở feature thứ 3 → nâng thành rule cứng trong template.
- **Ưu tiên:** P1
- **Status:** open

### HB-053 — Writer agent không có Bash nên không chạy script tự kiểm; merge / kiểm cuối phải dùng agent có Bash (lần 6, lặp HB-046)
- **Phát hiện ngày:** 2026-12-12
- **Phát hiện trong task:** ADM-002 + ADM-003 — Phase 3 (writer từng part, bước gộp 9 + 8 part) và Phase 8 (reviewer chạy script độc lập bắt được lỗi mà kiểm của writer / orchestrator bỏ sót, xem HB-052), theo báo của orchestrator; qa-wiki-logger lần này cũng không có Bash nên không chạy lại script đếm, chỉ đối chiếu số trong file case với báo cáo review
- **Loại:** process-debt
- **Friction:** `qa-test-case-writer` không có Bash nên chỉ tự kiểm bằng Grep (không đếm được 15 ô / ID trùng / A-B theo vị trí tiêu đề / GA-Trace trên file 500+ KB). Lặp HB-042 (gộp part cần Bash) và HB-046 (lần 5): đây là lần 6, và lần này hệ quả cụ thể là lỗi GA ↔ Trace (HB-052) lọt qua bước kiểm của writer và chỉ lộ ở reviewer.
- **Đề xuất:** gộp xử lý với HB-042 / HB-046: (a) brief ghi rõ "bước gộp và kiểm cuối của feature ≥ 4 part dùng `general-purpose` có Bash ngay từ đầu, không giao cho writer"; (b) script kiểm dùng chung trong repo (`scripts/qa-check-cases.py`: ID liên tục / trùng, 15 ô, A-B theo tiêu đề, `Chờ Q-nn` ở cột Expected, `ĐO & GHI` ở A, GA ở mọi cột ↔ Trace, `Q-P\d` / `GA-P\d` còn sót) để orchestrator chạy trước Phase 8; (c) cân nhắc thêm Bash giới hạn đọc `wiki/qa/` cho writer / wiki-logger.
- **Ưu tiên:** P1
- **Status:** open

### HB-054 — GA mới phát sinh ở Phase 3 có 2 loại ảnh hưởng độ phủ khác nhau (đổi kỳ vọng ↔ quy ước thực thi) → báo thêm số "phủ có điều kiện" cạnh "AC phủ %"
- **Phát hiện ngày:** 2026-12-12
- **Phát hiện trong task:** ADM-002 (GA-14…GA-29 mới, `wiki/qa/reviews/REVIEW-ADM-002.md` §5) + ADM-003 (GA-16, GA-17 mới)
- **Loại:** template-gap
- **Friction:** Writer Phase 3 đề xuất GA mới (ADM-002: 16 GA; ADM-003: 2 GA) chưa được Hồng duyệt, và chúng khác bản chất: **(1) "đổi kỳ vọng"** (ADM-002: GA-14, 15, 16, 20, 21, 22, 25; ADM-003: GA-16, GA-17 phần chữ hồi quy) → case / vế phụ thuộc **KHÔNG tính phủ** tới khi duyệt; **(2) "quy ước thực thi / phạm vi assert / dữ liệu"** (ADM-002: GA-17, 18, 19, 23, 24, 26, 27, 28, 29) → không đổi Expected, case **vẫn tính phủ nhưng có điều kiện thật** (vd GA-23 R5 xem được Nhật ký = tiền đề của ~25 case nhật ký data-integrity; GA-17 Dev seed; GA-29 cần ADM-004). Reviewer ADM-002 §5.3 khuyên: "53/53 AC nên đi kèm số 'phủ có điều kiện' khi báo Hồng" — hiện mẫu Thống kê / hàng matrix chưa có cột này nên `QA_COVERAGE_MATRIX.md` ghi 100% danh nghĩa, chỉ nêu điều kiện bằng chữ (footnote ¹⁶, ¹⁷). Cũng nên duyệt GA loại (1) từng cái (GA-21 riêng — đụng data-integrity, đừng gộp mã tạm GA-P5-01 + GA-P7-01), loại (2) có thể duyệt lô.
- **Đề xuất:** (a) mẫu mục Thống kê của file case thêm 3 dòng: "case A phụ thuộc GA chưa duyệt — đổi kỳ vọng", "— quy ước thực thi", "AC phủ có điều kiện (số AC / tổng)"; (b) hàng matrix ghi `phủ danh nghĩa` + `phủ có điều kiện` (qa-wiki-logger đếm bằng script / Grep theo cột Trace); (c) bảng GA mới trong file case có cột "Loại" cố định (đã làm ở ADM-002 — tái dùng) và intake / plan ghi cách duyệt (từng cái / lô); (d) thống nhất ngôn ngữ "KHÔNG tính phủ" (đổi kỳ vọng) ↔ "phủ có điều kiện" (quy ước) trong skill writer.
- **Ưu tiên:** P1
- **Status:** open

### HB-055 — Agent chạy nền chết giữa chừng vì giới hạn 5 giờ của model → resume bằng SendMessage, phải kiểm trạng thái file trên đĩa trước để không sửa trùng (lần 3, lặp HB-028 / HB-047)
- **Phát hiện ngày:** 2026-12-12
- **Phát hiện trong task:** ADM-004 + ADM-005 — đợt 2 run Gopany Admin (Phase 3 writer / bước gộp và các lượt sửa theo review chạy nền), theo báo của orchestrator; qa-wiki-logger không tự quan sát được, chỉ ghi lại
- **Loại:** process-debt
- **Friction:** Agent chạy nền (background) chết giữa chừng khi chạm giới hạn 5 giờ của model; orchestrator phải gửi tiếp bằng `SendMessage` để agent chạy lại từ ngữ cảnh cũ. Agent được resume không biết lần ghi cuối đã vào đĩa tới đâu nên dễ sửa trùng (chèn lại case / dòng lịch sử / nhãn đã có) hoặc bỏ sót phần dở; orchestrator phải **kiểm trạng thái file trước** (ID cuối, số dòng, dòng "Lịch sử cập nhật" cuối, Grep nhãn vừa sửa) rồi mới cho chạy tiếp. Cùng họ HB-028 (run EPIC-WS-US1 huỷ giữa Phase 3 do giới hạn 5 giờ) và HB-047 (phiên kết thúc giữa chừng, agent ghi nhận sai trạng thái đĩa sau resume) — đây là lần thứ 3; khác ở chỗ lần này là agent **chạy nền** (orchestrator không thấy lúc chết, chỉ biết khi nhận thông báo) và resume bằng `SendMessage` chứ không mở phiên mới.
- **Đề xuất:** gộp xử lý với HB-047: (a) tin nhắn resume mẫu (dùng chung cho cả phiên mới và `SendMessage`) bắt buộc có câu "đọc lại file trên đĩa (ID cuối, số dòng, dòng Lịch sử cuối, Grep nhãn / ID đang sửa) trước khi làm tiếp; việc nào đã có trên đĩa thì bỏ qua"; (b) brief writer / agent sửa: ghi dấu mốc tiến độ sau mỗi nhóm (vd dòng "Tiến độ" trong `_brief-writer.md` hoặc danh sách finding đã sửa) để resume đọc là biết điểm dừng; (c) orchestrator tránh xếp nhiều agent nền dài cùng lúc gần cuối cửa sổ 5 giờ; việc dài (gộp 9 part, sửa > 40 case) chia lượt nhỏ để mỗi lượt xong trước giới hạn; (d) nếu lặp lần 4 → đưa (a) vào skill `qa-orchestrator` thành bước bắt buộc.
- **Ưu tiên:** P1
- **Status:** open

### HB-056 — Script đếm / kiểm bảng case sai ở 3 chỗ: ô có `\|` thoát làm lệch cột, Expected không bắt đầu từ bước 1, nhãn `Chờ toàn phần` / `Chờ một phần` không ghi trong Note → cần quy ước chuẩn cho script kiểm dùng chung
- **Phát hiện ngày:** 2026-12-12
- **Phát hiện trong task:** ADM-004 (`wiki/qa/reviews/REVIEW-ADM-004.md` SF-5; dọn should-fix ở `wiki/qa/test-cases/ADM-004.md` mục Lịch sử) + ADM-005 (đếm lại của reviewer / orchestrator), theo báo của orchestrator; qa-wiki-logger áp quy ước (a) khi đếm lại 2 file case ở Phase 9 (khớp 100% Thống kê)
- **Loại:** checklist-fix
- **Friction:** Ba lỗi cơ học của script đếm / kiểm trên bảng 15 cột: **(1)** ô có ký tự `|` đã thoát (`\|` — ở ADM-004 là 3 ô Note trích nguyên văn bảng của spec, vd `A004:394` "Dùng Goni \| ‹Loại tác vụ› \| …") — tách cột bằng `split('|')` ra > 15 ô, Note (chỉ số 12, 0-based) bị lệch nên đếm nhãn sai; phải tách theo `|` **không** đứng sau `\` (regex `(?<!\\)\|`). **(2)** Expected của ADM-004 chỉ đánh số các bước có kết quả (theo rule "bước trung gian không có gì kiểm thì bỏ số") nên script ép "dòng Expected đầu tiên phải là 1." báo lỗi giả; đúng phải kiểm "số bước ở Expected ⊂ số bước ở Steps, tăng dần". **(3)** Case `Chờ` chỉ ghi `Chờ Q-nn` trong Expected, Note không có nhãn `Chờ toàn phần` / `Chờ một phần` → script không phân biệt được toàn phần / một phần; ADM-004 loop 0 bảng Thống kê ghi "KHÔNG tính phủ" A 38, reviewer đếm 40 (SF-5, gồm [CDGG_151], [152] có cụm "phần này không tính phủ"), sau khi thêm nhãn vào Note mới đếm đúng 35. Cùng họ HB-049 (chuỗi `Chờ Q-` làm con trỏ ở case khẳng định làm Grep đếm sai) và HB-053 (đề xuất script kiểm dùng chung chưa có).
- **Đề xuất:** (a) khi làm `scripts/qa-check-cases.py` (HB-053 (b)) ghi cứng 3 quy ước: tách cột theo `|` không thoát; Expected kiểm "tập con tăng dần của số bước Steps", không ép bắt đầu từ 1; phân loại `Chờ` bằng nhãn Note `Chờ toàn phần` / `Chờ một phần` / `KHÔNG tính phủ` / `phủ có điều kiện`, không bằng chuỗi `Chờ Q-` ở Expected; (b) thêm vào skill `qa-test-case-writing` (mục Note) và checklist writer: case `Chờ` **bắt buộc** ghi một trong hai nhãn `Chờ toàn phần` / `Chờ một phần` ở Note (ADM-004 sau SF-5 và ADM-005 đã làm — tái dùng làm mẫu); (c) bảng Thống kê ghi rõ định nghĩa từng dòng theo nhãn Note (như ADM-004.md / ADM-005.md hiện tại) để reviewer và wiki-logger đếm cùng một tiêu chí.
- **Ưu tiên:** P1
- **Status:** open

### HB-057 — Một GA / Q ràng buộc nhiều case nhưng writer chỉ gắn nhãn cho vài case → phải rà **mọi** case khẳng định vế đó (ADM-005 MF-1: 21 case; ADM-004 SF-2, SF-4)
- **Phát hiện ngày:** 2026-12-12
- **Phát hiện trong task:** ADM-005 (`wiki/qa/reviews/REVIEW-ADM-005.md` loop 0 MF-1, MF-2 → loop 1 đóng) + ADM-004 (`wiki/qa/reviews/REVIEW-ADM-004.md` SF-2, SF-4)
- **Loại:** checklist-fix
- **Friction:** Khi một vế kỳ vọng phụ thuộc một Q / GA, writer chỉ gắn nhãn ở case "gốc" của part mình, các case khác khẳng định **cùng vế** thì không. **ADM-005 loop 0:** vế "mỗi lần tạo / mỗi kết quả có dòng lịch sử 'Dùng Goni' riêng" phụ thuộc Q-35 (ghi riêng hay gộp theo ngày, `A004:394`) nhưng **19 case nhóm A** (+ [248], [287] bước 5) vẫn khẳng định dòng riêng mà không có Q-35 / GA (riêng [CHTV_281] đã nhắc Q-35 ở Note mà Expected vẫn khẳng định dòng riêng) — must-fix MF-1, làm ⑤ = 4 → gate `loop-back` (89); sửa ở loop 1 bằng GA-15 áp cho 24 case A + 1 B. MF-2 cùng kiểu: cách "đăng nhập lại nếu tải lại chưa thấy quyền mới" (Q-34) dùng ở 3 case A + 1 B mà không có mã GA → thêm GA-16. **ADM-004:** GA-23 (chữ chuông = chữ đẩy) chỉ có marker trong Expected của [CDGG_422], còn [428], [430]–[432] khẳng định nguyên văn chữ chuông không marker (SF-2); bảng Q liệt 58 liên kết Q ↔ case mà case không nhắc Q (SF-4). Khác HB-052 (case **đã nhắc** GA ở Note nhưng Trace thiếu): ở đây case **không nhắc** Q / GA nào dù khẳng định đúng vế phụ thuộc — script GA ↔ Trace (HB-052 (b)) không bắt được, chỉ reviewer đọc nội dung mới thấy.
- **Đề xuất:** (a) checklist writer + bước gộp: mỗi Q / GA mới phải kèm **câu mô tả vế bị ảnh hưởng** (vd "dòng lịch sử riêng cho từng lần tạo") và orchestrator / agent gộp Grep cụm từ khoá của vế đó trên **toàn file đã gộp** (không chỉ part sinh ra Q / GA), mọi case khớp phải có nhãn Q / GA hoặc ghi lý do không phụ thuộc; (b) bảng Q / GA của file case: cột "Case liên quan" chỉ liệt case có nhắc Q / GA đó (đối chiếu bằng script — ADM-004 SF-4 đã đưa 58 liên kết lệch về 0), case ảnh hưởng gián tiếp ghi `Ghi nhận: Q-nn` ở Note; (c) reviewer giữ mức must-fix khi vế bị ảnh hưởng đổi kết quả Pass / Fail (như MF-1), should-fix khi chỉ thiếu marker; (d) nếu lặp ở feature thứ 3 → thêm vào skill `qa-test-case-writing` thành rule "rà ngang theo vế khi đặt Q / GA".
- **Ưu tiên:** P1
- **Status:** open

### HB-058 — Scratchpad dùng chung: `check.py` bị agent song song ghi đè (lần 2, lặp HB-038) — run OUTLINE-1712 đợt 1
- **Phát hiện ngày:** 2026-12-17
- **Phát hiện trong task:** OUTLINE-1712 đợt 1 (7 feature: CBDD, MTVD, TKNS, DDST, TGLK, CVPQ, DLGT) — Phase 3 / Phase 8 chạy song song nhiều agent, theo báo của orchestrator
- **Loại:** process-debt
- **Friction:** Các agent chạy song song cùng ghi script kiểm tên `check.py` vào chung một thư mục scratchpad nên script của agent này bị agent kia ghi đè → kết quả kiểm có thể là của script khác mà không ai biết. Đây là lần thứ 2 (HB-038 ghi lần đầu ở NR-DOI-TEN-NHANH 17/11) và đề xuất (a) của HB-038 chưa được đưa vào brief mẫu. Run này tạm xử lý: mỗi agent dùng thư mục con riêng.
- **Đề xuất:** làm cứng HB-038 (a): brief mẫu của orchestrator ghi sẵn dòng "script / file tạm của bạn đặt trong `<scratchpad>/<mã-feature>-<vai trò>/`, tuyệt đối không ghi `check.py` ở gốc scratchpad"; script kiểm dùng chung chuyển vào repo (HB-053 (b)) để agent chỉ đọc, không tự viết lại. Nếu lặp lần 3 → đưa vào skill `qa-orchestrator` thành bước bắt buộc của bước tạo brief.
- **Ưu tiên:** P2
- **Status:** open

### HB-059 — Một số writer không có Bash nên không chạy được script kiểm → orchestrator chạy thay (lần 7, lặp HB-046 / HB-053) — run OUTLINE-1712 đợt 1
- **Phát hiện ngày:** 2026-12-17
- **Phát hiện trong task:** OUTLINE-1712 đợt 1 — Phase 3 (writer một số feature), theo báo của orchestrator; qa-wiki-logger lần này cũng **không có Bash** nên đếm lại số case bằng Grep (đếm dòng ID `[<MÃ>_nnn]` từng file; tách A / B theo bảng Thống kê, đối chiếu dải ID), không chạy script
- **Loại:** process-debt
- **Friction:** Một số agent `qa-test-case-writer` không có Bash nên không tự chạy script kiểm (15 ô / ID liên tục / A-B theo tiêu đề / GA ↔ Trace); orchestrator phải chạy thay sau mỗi writer. Lặp HB-042, HB-046 (lần 5), HB-053 (lần 6) — nay lần 7 và cả qa-wiki-logger cũng thiếu Bash, nên khâu đếm lại độc lập ở Phase 9 chỉ còn Grep.
- **Đề xuất:** như HB-053: (a) làm `scripts/qa-check-cases.py` và cho orchestrator chạy sau mỗi writer, ghi kết quả vào mục Thống kê; (b) cân nhắc cấp Bash giới hạn đọc `wiki/qa/` cho writer và wiki-logger; (c) gộp xử lý HB-042 / HB-046 / HB-053 / HB-059 thành một ADR (quy tắc backlog #4) vì đã lặp 4 lần.
- **Ưu tiên:** P1
- **Status:** open

### HB-060 — Reviewer chấm trên bản trước vá, không re-review sau vá cơ học → điểm / số case trong review lệch file case cuối — run OUTLINE-1712 đợt 1
- **Phát hiện ngày:** 2026-12-17
- **Phát hiện trong task:** OUTLINE-1712 đợt 1 — Phase 8 → vá của orchestrator / writer. Đối chiếu file case cuối với "Artifact" trong review: CBDD review 88 case (A 74 / B 14) ↔ file cuối 91 (A 76 / B 15); MTVD review 51 (A 43 / B 8) ↔ cuối 51 (A 42 / B 9, `[MTVD_041]` bỏ trống, thêm `[MTVD_052]`); TGLK review 68 (A 45 / B 23) ↔ cuối 69 (A 46 / B 23); DLGT review 45 (A 36 / B 9) ↔ cuối 45 (A 39 / B 6); TKNS review 127 (A 106 / B 21) ↔ cuối 130 (A 109 / B 21); DDST (120) và CVPQ (52, A 36 / B 16) khớp số review. Cộng lại 4 feature lệch số case (CBDD +3, TKNS +3, TGLK +1, MTVD đổi A/B) — nguồn: dòng "Artifact" / dòng 3 của từng `REVIEW-<id>.md`. Review DDST còn ghi 2 must-fix (MF-1 thiếu GA ở Trace — lặp HB-052 / HB-057; MF-2 dữ liệu `[DDST_112]`) với gate vẫn `pass`: qa-wiki-logger không xác nhận được MF-1/MF-2 đã vá hay chưa
- **Loại:** process-debt
- **Friction:** Gate `pass` (≥ ngưỡng) nên chỉ vá cơ học (thêm / bỏ case, sửa Trace, sửa Note) rồi dừng, **không re-review**. Hệ quả: (1) điểm trong `REVIEW-<id>.md` và `quality-trend.md` mô tả bản case **trước vá**, không phải bản đang nằm trong repo / sắp commit; (2) vá có thể thêm lỗi mới mà không ai chấm (vd đổi số case làm lệch Thống kê, ma trận, `ID-MAP`); (3) người đọc matrix thấy "review 91" cạnh số case khác số reviewer đếm. Matrix ghi rõ "review chấm trên bản trước vá" để tránh hiểu nhầm.
- **Đề xuất:** (a) vá cơ học > 5 case hoặc có đổi Expected → chạy lại script kiểm (HB-053 (b)) + reviewer đọc nhanh phần đã đổi (re-review rút gọn, không chấm lại 100%); (b) mục Lịch sử của file case ghi rõ "sau review: +n / −n case, số liệu Thống kê đã đếm lại ngày …" để reviewer / wiki-logger đối chiếu được; (c) dòng quality-trend thêm tiền tố "(trước vá)" khi vá làm đổi số case — nhưng KHÔNG sửa dòng cũ (append-only), nên ghi vào cột Story/Artifact lúc append hoặc ở HB này; (d) nếu lặp ở đợt 2 → thêm bước "re-verify sau vá" vào skill `qa-orchestrator` Phase 8.
- **Ưu tiên:** P2
- **Status:** open

### HB-061 — `quality-trend.md` append-only nên số liệu dòng trend lệch sau vá (TGLK 68→69, DLGT 18→23 case biên) → cần quy ước ghi chú lệch
- **Phát hiện ngày:** 2026-12-17
- **Phát hiện trong task:** OUTLINE-1712 đợt 1 — 7 dòng trend 2026-12-17 (dòng 65–71 của `wiki/quality-trend.md`) do reviewer append đủ 1 dòng / feature; qa-wiki-logger không append thêm
- **Loại:** process-debt
- **Friction:** Dòng trend ghi số liệu tại thời điểm review (vd TGLK 68 case, DLGT số case biên 18), nhưng sau đó vá làm file case đổi (TGLK 69 case; DLGT số case biên 23). Quy tắc append-only cấm sửa dòng cũ nên số trong trend vĩnh viễn lệch số trong file case, và không có cột / ghi chú nào báo "đã đổi sau review". Liên quan HB-060 (không re-review sau vá).
- **Đề xuất:** (a) mỗi lần vá làm đổi số case / điểm → ghi một dòng đính chính vào **HARNESS_BACKLOG hoặc mục Lịch sử của file case** (đã làm ở HB-060 / HB-061), không sửa dòng trend; (b) nếu muốn có điểm sau vá → chạy re-review và reviewer append dòng mới `loop 1` (append-only, không sửa dòng cũ) như ADM-005; (c) cân nhắc thêm cột "Số case lúc chấm" vào `quality-trend.md` cho các dòng mới để lệch có thể đối chiếu tự động.
- **Ưu tiên:** P3
- **Status:** open

### HB-062 — Giới hạn 5 giờ của model ngắt 12 writer chạy song song → resume bằng SendMessage; cần giới hạn số writer đồng thời (lần 4, lặp HB-055 / HB-047 / HB-028) — run OUTLINE-1712 đợt 2
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 2 (Z05 BLHT, Z11 XTFL, Z12 TKLK, Z06 TNCH) — Phase 3, theo `wiki/qa/features/OUTLINE-1712/_notes-dot2-gop.md` mục "Sự cố" (17/12 ~16:40 12 writer bị ngắt; 18/12 resume bằng SendMessage)
- **Loại:** process-debt
- **Friction:** Đợt 2 giao writer theo part (Z06 6 part, Z11 7 part, Z05 4 part, Z12 3 part, tổng 20 part) và chạy **12 writer đồng thời**; tất cả chạm giới hạn 5 giờ cùng lúc ~16:40 và chết cùng nhau, sang 18/12 mới resume được bằng `SendMessage`. Hệ quả giống HB-055: agent resume không biết đã ghi tới đâu trên đĩa → phải kiểm trạng thái file part trước; thêm một hệ quả mới: chết **đồng loạt** nên mất cả cửa sổ làm việc của cả đợt, không có writer nào xong trước để tiếp tục các bước sau (gộp, review). Đây là lần thứ 4 (HB-028 run EPIC-WS-US1, HB-047, HB-055 ADM đợt 2) — đúng điều kiện "nếu lặp lần 4" mà HB-055 (d) đã đặt ra.
- **Đề xuất:** (a) skill `qa-orchestrator` Phase 3 giới hạn số writer đồng thời (đề xuất ≤ 4–6, theo thứ tự feature; xong feature này mới mở feature kế) thay vì mở hết part của cả đợt cùng lúc; (b) thực hiện HB-055 (d): đưa câu "đọc lại file trên đĩa (ID cuối, số dòng, dòng Lịch sử cuối, Grep nhãn) trước khi làm tiếp" vào tin nhắn resume mẫu và brief writer, kèm dòng "Tiến độ" ghi sau mỗi nhóm case; (c) orchestrator không mở lượt writer dài khi cửa sổ 5 giờ đã dùng quá nửa; việc gộp / sửa > 40 case chia lượt nhỏ; (d) ghi vào notes điều phối (trong repo, xem HB-063) danh sách agent đang chạy + giờ bắt đầu để biết agent nào cần resume.
- **Ưu tiên:** P1
- **Status:** open

### HB-063 — Scratchpad bị dọn sau khi khởi động lại → mất ghi chú điều phối và script kiểm `chk.py`; notes điều phối phải nằm trong repo (lặp HB-058 / HB-053 (b)) — run OUTLINE-1712 đợt 2
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 2 — bước gộp Phase 3 (Z12, Z05, Z11, Z06), theo `_notes-dot2-gop.md` mục "Sự cố" ("Scratchpad bị dọn khi khởi động lại → script kiểm `chk.py` của orchestrator mất, cần dựng lại")
- **Loại:** process-debt
- **Friction:** Ghi chú điều phối (tổng hợp báo cáo 20 part: Q mới, lệch TP, quyết định chờ Hồng) và script kiểm `chk.py` được đặt ở scratchpad của phiên. Sau khi máy khởi động lại / dọn định kỳ, cả notes lẫn script mất, orchestrator phải dựng lại script để kiểm file gộp và chép lại notes vào repo (`wiki/qa/features/OUTLINE-1712/_notes-dot2-gop.md`). Nếu không kịp chuyển, các phát hiện của writer (TP cần sửa, Q mới, điểm chờ Hồng) mất theo. Cùng họ HB-058 (scratchpad dùng chung bị ghi đè) và HB-053 (b) (script kiểm nên nằm trong repo) — scratchpad không bền và không chia sẻ được giữa phiên / agent.
- **Đề xuất:** (a) quy ước: **notes điều phối, tổng hợp báo cáo writer / reviewer và danh sách quyết định chờ Hồng luôn ghi vào repo** (`wiki/qa/features/<RUN>/_notes-*.md`) ngay khi nhận, scratchpad chỉ chứa file tạm xoá được; (b) làm `scripts/qa-check-cases.py` (HB-053 (b), HB-059) trong repo để không phải dựng lại sau mỗi lần mất scratchpad; (c) brief mẫu của orchestrator thêm dòng nhắc (a); (d) skill `qa-orchestrator`: trước khi kết thúc một phiên, kiểm notes đã nằm trong repo chưa.
- **Ưu tiên:** P1
- **Status:** open

### HB-064 — Chưa có quy tắc chấm `acCoverage` khi AC chỉ có case `Chờ Q` chưa ghi trong SCORING → cùng một feature 94 (loại AC Chờ) hay 82 (đếm nghiêm), chênh dưới / trên ngưỡng gate (TNCH, lặp tiền lệ NR-THONG-TIN) — run OUTLINE-1712 đợt 2
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 2, Z06 NR-TIM-NHOM-CHUNG — `wiki/qa/reviews/REVIEW-NR-TIM-NHOM-CHUNG.md` (total 94, "đếm nghiêm = 82") và dòng trend 2026-12-18 của `NR-TIM-NHOM-CHUNG` (acCoverage 5 "theo cách loại AC Chờ Q (nghiêm 3, total 82)")
- **Loại:** rule-clarification
- **Friction:** `wiki/SCORING.md` không nói AC mà **mọi** case nhóm A đều `Chờ Q-nn` thì tính là phủ hay chưa phủ khi chấm `acCoverage`. TNCH có 45 AC, 40 AC có case A không `Chờ`, 5 AC (AC-03, 12, 34, 40 chờ Q-17; AC-11 chờ Q-05) chỉ có case `Chờ`. Reviewer chấm acCoverage 5 (loại 5 AC khỏi mẫu số, theo tiền lệ NR-THONG-TIN-TK-NHOM-CHUNG đợt 2 / 3) → total **94 pass**; đếm nghiêm (5 AC là chưa phủ) acCoverage 3 → total **82**, **dưới ngưỡng 85** → gate sẽ khác. Khác tiền lệ NR-THONG-TIN: ở đó Hồng cho phép đúng 8 AC ngoại lệ bằng văn bản; ở TNCH chưa có ngoại lệ nào được duyệt (GA-13 / GA-14 chưa duyệt). Hồng chưa xác nhận cách chấm → matrix ghi AC phủ 89% (40/45, nghiêm) cạnh điểm 94.
- **Đề xuất:** (a) `wiki/SCORING.md` + `qa-reviewer` ghi rõ: AC chỉ có case `Chờ Q` = **chưa phủ** (đếm nghiêm) khi tính acCoverage, **trừ** AC có ngoại lệ do Hồng duyệt bằng văn bản (ghi ở intake / TP: ngày + danh sách AC); (b) reviewer luôn ghi **hai số** (headline và nghiêm) vào review và ghi chú dòng trend khi chúng lệch nhau, nextAction `escalate-user` nếu hai số nằm hai phía ngưỡng gate; (c) `qa-wiki-logger` ghi cột "AC phủ %" theo số nghiêm (đã làm ở hàng TNCH, chú thích ³⁰) để không đẩy số đẹp lên matrix; (d) hỏi Hồng chốt cho TNCH 94 hay 82 trước khi commit đợt 2.
- **Ưu tiên:** P1
- **Status:** open
- **Cập nhật 2026-12-18 (lượt cuối đợt 2) — ĐÃ CHỐT, đã ghi SCORING:** Hồng chốt (brief `qa/features/OUTLINE-1712/_brief-orchestrator.md`, "Quyết định của Hồng sau đợt 2 (18/12) — ĐÃ CHỐT"): khi chấm **design**, AC chỉ có case `Chờ Q-nn` không tính vào phần thiếu `acCoverage` → TNCH giữ **94 pass** (loop 0 và loop 1 `REVIEW-NR-TIM-NHOM-CHUNG.md` mục 9.6). Quy tắc đã thêm vào `wiki/SCORING.md` mục "acCoverage (QA)": design loại AC Chờ khỏi mẫu số nhưng review phải liệt kê các AC này + ghi hai số (headline / đếm nghiêm 82); execution / sign-off vẫn đếm nghiêm. Phương án (a) của đề xuất **đổi chiều** theo quyết định Hồng (không "đếm nghiêm mặc định" ở design); (b), (c) đã thành quy tắc trong SCORING. **Còn lại:** đồng bộ `qa-reviewer` (skill / agent) ghi hai số + liệt kê AC loại — chưa làm; Hồng chưa nói riêng về cột "AC phủ %" của matrix → tạm giữ số nghiêm (89%) cạnh điểm 94. Chuyển `done` khi sửa `qa-reviewer`.

### HB-065 — Ghi chú điều phối ghi "Hồng quyết: …" cho cả quyết định đã chốt lẫn đề xuất chờ → reviewer / planner đọc nhầm thành đã chốt (AC-17 BLHT) — run OUTLINE-1712 đợt 2
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 2, Z05 CRNR-BO-LOC-HOI-THOAI — `_notes-dot2-gop.md` (dòng "Reviewer ghi nhầm AC-17 'Hồng đã chọn' — thực tế chưa chốt" và các mục "CẦN Hồng quyết (chưa chốt)" của Z12 / Z05 / Z11 / Z06)
- **Loại:** rule-clarification
- **Friction:** Ghi chú điều phối ban đầu dùng nhãn "Hồng quyết: …" cho những điểm **đang chờ** Hồng quyết (vd nhãn AC-17 "Phủ một phần" hay "Chưa phủ", bỏ case trùng, sắp lại Category), chung dạng với quyết định Hồng **đã** chốt (duyệt GA ngày 17/12). Reviewer đọc ghi chú đó và ghi vào review rằng AC-17 là "Hồng đã chọn" trong khi chưa chốt; planner cũng có thể coi GA-13 / GA-14 là đã duyệt (thực tế chưa). Sai lệch này đi vào review và có thể vào matrix / memory nếu wiki-logger tin theo. Đã sửa nhãn trong `_notes-dot2-gop.md` thành "CẦN Hồng quyết (chưa chốt)".
- **Đề xuất:** (a) quy ước nhãn hai loại trong notes / brief: `ĐÃ CHỐT (Hồng, <ngày>, <nguồn>)` và `CẦN Hồng quyết (chưa chốt)`; cấm dùng nhãn "Hồng quyết" trần; (b) brief reviewer / planner thêm dòng: chỉ coi là đã chốt khi có ngày + nguồn (tin nhắn, intake, GA đã duyệt); không có → coi chưa chốt và không làm căn cứ Expected; (c) `qa-wiki-logger` ghi quyết định vào matrix / memory chỉ khi có nhãn `ĐÃ CHỐT`; mục chưa chốt ghi vào "Chờ Hồng quyết" của chú thích hàng; (d) reviewer: khi nhắc quyết định của Hồng trong review phải trích ngày / nguồn.
- **Ưu tiên:** P2
- **Status:** open
- **Cập nhật 2026-12-18 (lượt cuối đợt 2):** brief orchestrator OUTLINE-1712 đã áp nhãn hai loại — mục "Quyết định của Hồng sau đợt 2 (18/12) — **ĐÃ CHỐT**" (GA-13 / GA-14 Z06 + GA-14 Z11 chưa duyệt gửi BA; quy tắc acCoverage design; chỉ viết case mới, không gộp / sắp lại; commit sau re-review rút gọn) tách khỏi dòng "Còn chưa chốt (mặc định đang áp)" (AC-17 Z05 "Phủ một phần"; "không phân biệt dấu" Z12 hai chiều; "huỷ liên kết = Xoá TK" Z06; QR thật / mock Z12). Matrix / memory ghi theo nhãn đó (AC-17 vẫn "mặc định, chưa chốt"). Phần (b), (c), (d) cho brief mẫu / reviewer / wiki-logger **chưa** vào skill — để open đến khi sửa.

### HB-066 — Seed TP vênh bảng kỳ vọng khi tên tài khoản nguồn trùng chuỗi của từ khoá tìm kiếm (TNCH §3.6: `Gia Huy`, `Oa`; TKLK: `ng`, `09`) → nhiều writer cùng báo, phải sửa TP sau khi viết case — run OUTLINE-1712 đợt 2
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 2, Z06 NR-TIM-NHOM-CHUNG (Q-22, TP §3.6 T8a / T3) và Z12 NR-TK-LIEN-KET (Q-18; TP §3.4) — theo `_notes-dot2-gop.md` mục Z06 P1 / P2 / P3 và "Sau gộp — Z12 / Z06"
- **Loại:** template-gap
- **Friction:** Planner điền tay bảng kỳ vọng "từ khoá → kết quả" của seed mà không tự kiểm chéo với **tên tài khoản nguồn** của chính seed. TNCH: T8a `Gia Huy` ghi "không dòng nào", nhưng ZA-03 ở nhóm nhiều nguồn (G05, G06, G81, G83, G86, G95, G96, G98) và theo BR-03 sẽ có dòng; T3 `Oa` khớp "Hoàng" (ZA-02 / 05) và "Khoa" (ZA-07) nếu khớp chuỗi con; Admin còn thấy thêm G24, G25, G29, G73. Cả 6 writer Z06 đều phát hiện độc lập và đã báo dùng chung mã Q-P2-01 → Q-22 ("seed lệch §3.6"), một AC (AC-40) và case `[TNCH_012]` bị chặn theo; AC-40 cần seed thay thế. TKLK tương tự nhỏ hơn: từ khoá `ng` ra 8 thẻ (TP không ghi), TK-10 "Shop 0988 Online" chứa `09` làm Q-18 phức tạp hơn, AC-05[3] tài liệu ghi "B và C" nhưng seed ra 4 thẻ Ngắt. Cuối cùng planner phải sửa TP §3.6 / §3.4 sau khi case đã viết (TNCH: T3 `Oa` → `Ki` + T3b, T8a ghi tập tự tính, thêm bộ seed D G110–G115, GP01–GP60). Hệ quả: tốn công 6 writer cùng dò, một số case phụ thuộc Q chỉ vì seed.
- **Đề xuất:** (a) TP template cho feature tìm kiếm / lọc theo chuỗi có bước bắt buộc "tự tính lại" mọi dòng bảng kỳ vọng bằng script chạy trên seed (reviewer đã làm "tự tính lại" ở TKNS, TKLK, TNCH — chuyển bước này lên planner); script nằm trong repo (HB-063); (b) bảng kỳ vọng ưu tiên **sinh từ script**, không điền tay; (c) khi dựng seed, tên tài khoản nguồn không nên chứa chuỗi trùng từ khoá của case trừ khi cố ý (đánh dấu "cố ý trùng"); (d) writer gặp vênh thì ghi vào notes (repo) và báo planner một lần cho cả feature, không để 6 writer cùng mở Q riêng.
- **Ưu tiên:** P2
- **Status:** open

### HB-067 — Đính chính số liệu đợt 2 sau vá + HB-060 lặp lần 2 (BLHT 160→161; TKLK, TNCH vá sau review; wiki-logger lại không có Bash) — run OUTLINE-1712 đợt 2
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 2 — đối chiếu 4 file case cuối với `REVIEW-<id>.md` và dòng trend 2026-12-18 (dòng 72–76 của `wiki/quality-trend.md`); theo quy ước HB-061 (a) (đính chính ở HARNESS_BACKLOG / Lịch sử file case, **không sửa trend**)
- **Loại:** process-debt
- **Friction:** (1) **BLHT** — review (91.33, dòng trend 73) chấm trên **160 case (A 118 / B 42)**; sau review vá SF-1 / 2 / 3 / 4 / 5 / 7 / 8 + N-3 và SF-3 **thêm `[BLHT_161]`** (SEC-13, nhóm B) → file cuối **161 case (A 118 / B 43)**, Chờ 13 không đổi; `[BLHT_161]` và các Trace / Precondition vá chưa qua reviewer; mục "Q bổ sung" của intake BLHT còn ghi 160. (2) **TKLK** — review 94 (trend 72) chấm trên 102 case; SF-1…7 + N-1 / 3 / 4 vá xong, số case không đổi (102), không re-review. (3) **TNCH** — review 94 (trend 75) chấm trên 219 case; vá MF-1 (`[TNCH_074]`), MF-2 (`[TNCH_140]`), SF-1 / 2 / 5, N-1 / 2 và đổi seed `[TNCH_217]`, số case không đổi (219, Chờ 22), không re-review. (4) **XTFL** — đã re-review: loop 0 91.33 `loop-back` (trend 74) → vá → loop 1 94.00 `pass` (trend 76), số case 309 không đổi: **đúng quy trình**, không cần đính chính. (5) Lần thứ 2 HB-060 lặp (đợt 1: CBDD, TKNS, TGLK, MTVD, DLGT; đợt 2: BLHT, TKLK, TNCH) → điều kiện "nếu lặp ở đợt 2" của HB-060 (d) đã đạt. (6) `qa-wiki-logger` đợt 2 vẫn **không có Bash** (lần 8, lặp HB-059): đếm lại số case bằng Grep (dòng ID `[<MÃ>_nnn]`: 161 + 309 + 102 + 219 = 791, khớp), A / B và số Chờ đối chiếu bảng Thống kê.
- **Đề xuất:** (a) **trước khi commit đợt 2**: chạy re-review rút gọn cho BLHT (chỉ `[BLHT_161]` + các Trace / Precondition vá) và TNCH `[TNCH_074]`, `[TNCH_140]`, `[TNCH_217]`; nếu pass → reviewer append dòng `loop 1` mới (append-only) như XTFL; (b) thực hiện HB-060 (d): thêm bước "re-verify sau vá" vào skill `qa-orchestrator` Phase 8 — vá có thêm case hoặc đổi Expected thì bắt buộc re-review rút gọn, vá chỉ đổi Trace / Note / nhãn thì chỉ cần script kiểm; (c) cập nhật dòng "Q bổ sung" của intake BLHT (160 → 161) khi planner / classifier có lượt tiếp; (d) HB-059 (b): cấp Bash giới hạn cho wiki-logger, hoặc có `scripts/qa-check-cases.py` để orchestrator chạy thay.
- **Ưu tiên:** P2
- **Status:** open
- **Cập nhật 2026-12-18 (lượt cuối đợt 2):** (a) đã làm một phần — **BLHT** re-review rút gọn loop 1: 94.00 pass, 0 MF / SF mới (`REVIEW-CRNR-BO-LOC-HOI-THOAI.md` mục "Loop 1"; `[BLHT_161]` qua review; N-6 Note `[BLHT_161]` đã vá); **TNCH** loop 1: 94 pass (`REVIEW-NR-TIM-NHOM-CHUNG.md` mục 9: MF-1 `[TNCH_074]`, MF-2 `[TNCH_140]`, `[TNCH_221]` (cũ `[TNCH_217]`) đóng, 5 case mới đạt); **XTFL** loop 2 rút gọn: 94.00 pass (6 case mới + đổi số B, SF-8 ma trận AC-02 / N-13 vá nhỏ). **TKLK** vẫn chưa re-review (số case không đổi 102; vá SF-1…7 + N-1 / 3 / 4 theo `REVIEW-NR-TK-LIEN-KET.md`, chưa có dòng loop 1 — cần Hồng / orchestrator quyết có re-review rút gọn hay không trước khi commit; theo đề xuất (b) thì vá chỉ đổi Trace / Note chỉ cần script kiểm). (b) skill `qa-orchestrator` Phase 8 "re-verify sau vá" **chưa** sửa — vẫn open. **Ghi nhận mới (đổi số nhóm B):** khi thêm case A sau gộp theo quyết định Hồng 18/12 (chỉ viết case mới, không sắp lại), nhóm B cũ phải đổi số — XTFL B cũ +5 (`[XTFL_265]–[XTFL_309]` → `[XTFL_270]–[XTFL_314]`), TNCH B cũ +4 (`[TNCH_181]`–`[TNCH_219]` → `[TNCH_185]`–`[TNCH_223]`) — planner đổi **cả số ID trong dòng lịch sử cũ** của TP / intake (chỉ đổi số, có ghi chú) nên lịch sử và số nhóm B ở review loop 0 / 1 trở thành số cũ; tra bằng ID-MAP (`wiki/qa/test-cases/_parts-<ID>/ID-MAP.md`, mục "Đổi số nhóm B"). Số liệu cuối đợt 2: **802 case** = BLHT 161 (A 118 / B 43) + XTFL 315 (269 / 46) + TKLK 102 (86 / 16) + TNCH 224 (184 / 40), thay cho 791 ở friction (1)–(6) bên trên (giữ nguyên làm lịch sử). (c) intake BLHT "Q bổ sung" còn ghi 160 — chưa đổi, không chặn. (d) wiki-logger vẫn không có Bash (lượt cuối: số case lấy từ bảng Thống kê, đối chiếu số orchestrator đưa). Giữ `open` cho (b), (c), (d).

### HB-068 — Giới hạn 5 giờ của model giết 6 agent giữa chừng ở đợt 3 → resume bằng `SendMessage` tới agent cũ giữ được ngữ cảnh, không mất việc (lần 5, lặp HB-062 / HB-055 / HB-047 / HB-028) — run OUTLINE-1712 đợt 3
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 3 (Z07, Z04, Z03, Z02, Z01) — Phase 3 / sửa review; theo báo của orchestrator, chi tiết tiến độ ở `wiki/qa/features/OUTLINE-1712/_notes-dot3-gop.md`
- **Loại:** process-debt
- **Friction:** Dù đợt 3 đã xếp hàng writer để giới hạn song song (HB-062 (a): Z04 → Z01 P1–3 → các feature sau), giới hạn 5 giờ vẫn ngắt **6 agent** giữa chừng. Khác các lần trước: lần này **resume bằng `SendMessage` tới đúng agent cũ** → agent còn nguyên ngữ cảnh (brief, TP, ID đã dùng, seed đã tính), chạy tiếp được và **không mất việc**, không phải dựng lại agent mới đọc lại từ đầu như HB-028 / HB-047.
- **Đề xuất:** (a) skill `qa-orchestrator` ghi quy trình chuẩn: agent chết do giới hạn → **ưu tiên `SendMessage` tới agent cũ**, chỉ spawn agent mới khi `SendMessage` không còn tác dụng; (b) tin nhắn resume mẫu vẫn kèm "đọc lại file trên đĩa (ID cuối, số dòng, dòng Lịch sử cuối) trước khi làm tiếp" (HB-055 (d)); (c) notes điều phối (trong repo) ghi danh sách agent + giờ bắt đầu để biết agent nào cần resume; (d) giữ giới hạn song song nhưng coi đây là giảm nhẹ, không phải ngăn chặn.
- **Ưu tiên:** P2
- **Status:** open

### HB-069 — Planner viết lại cả TP bằng `Write` (Z01 CR-RESPONSIVE-HOI-THOAI) → khó review; quy định planner đồng bộ bằng `Edit` từng đoạn và reviewer rà kỹ TP sau đồng bộ — run OUTLINE-1712 đợt 3
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 3, Z01 RPHT — `_notes-dot3-gop.md` ("PLANNER Z01 xong: TP viết lại cả file (Write) … Chưa chạy script kiểm → re-review rà kỹ") và loop 1 `REVIEW-CR-RESPONSIVE-HOI-THOAI.md` (TP 131 ID 0 hỏng)
- **Loại:** process-debt
- **Friction:** Khi đồng bộ TP sau gộp (ID thật, Q mới, seed bổ sung), planner Z01 **ghi lại cả file TP bằng `Write`** thay vì sửa từng đoạn. Hệ quả: không có diff đọc được, reviewer không biết đoạn nào đã đổi / đoạn nào bị mất, và chưa chạy script kiểm trước khi nộp. Reviewer phải rà lại toàn TP (kết quả: không hỏng — 131 ID, nghĩa đúng, nguồn 168 dòng; còn 4 nit số ký tự seed / R0 / hàng 90% / ma trận) nhưng tốn công. Ở Z03 / Z07 / Z02 / Z04 planner dùng `Edit` từng đoạn nên không phát sinh. Cùng họ HB-019 / HB-040 / HB-043 (ghi lại cả file khi chỉ cần sửa một đoạn).
- **Đề xuất:** (a) brief planner (phase đồng bộ TP): "**đồng bộ bằng `Edit` từng đoạn**, không `Write` lại cả file; nếu bắt buộc viết lại thì liệt kê các mục đã đổi trong Lịch sử TP"; (b) brief reviewer: sau planner đồng bộ, **rà tất cả ID trong TP có tồn tại trong file case** (script) và đối chiếu số liệu §5.2 / §7; (c) orchestrator chạy script kiểm ID TP ↔ case ngay sau planner (HB-053 (b): script trong repo).
- **Ưu tiên:** P2
- **Status:** open

### HB-070 — Nhãn "ĐÃ CHỐT" bị gán cho mặc định của orchestrator / planner (Z03 D2-2; Z07 `Blocked (Chờ Q-14)` + MIG 1 lần / Round) → reviewer bắt được; chỉ mục có trong brief §7 / §8 mới được ghi ĐÃ CHỐT (lặp HB-065) — run OUTLINE-1712 đợt 3
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 3 — Z03 loop 1 SF-7 (TP §5.3 / §3.6 xếp D2-2 bản đã thu hẹp 18/12 vào "ĐÃ CHỐT (Hồng)") và Z07 loop 1 SF-4 (TP:504 §9.1 + case Quy ước 15 :672 gọi `Blocked (Chờ Q-14)` và "MIG 1 lần / Round" là ĐÃ CHỐT; TP:18 con trỏ "mục 9 điểm 1" mâu thuẫn); theo `_notes-dot3-gop.md`
- **Loại:** rule-clarification
- **Friction:** HB-065 (đợt 2) đã đưa quy ước hai nhãn vào brief nhưng planner đợt 3 vẫn ghi **ĐÃ CHỐT** cho điều chỉnh do chính orchestrator / planner đặt (Z03: D2-2 "push G008 không áp app Zalo" — mà Hồng từng khớp "nhận thông báo kể cả khi tắt" ở debate; Z07: hai quy ước thực thi). Brief §7 / §8 không có các mục này. Reviewer đợt 3 bắt cả hai (loop 1) và đã hạ nhãn thành "mặc định đang áp" / "CẦN Hồng quyết (chưa chốt)"; không mất điểm nhưng nếu không bắt thì wiki-logger / memory có thể ghi như quyết định của Hồng.
- **Đề xuất:** (a) quy tắc cứng ở brief planner / writer: **chỉ mục có trong brief §7 / §8 (có ngày + nguồn) mới được ghi "ĐÃ CHỐT"**; còn lại dùng "mặc định đang áp (chưa chốt)" hoặc "CẦN Hồng quyết (chưa chốt)"; (b) reviewer luôn đối chiếu mọi nhãn ĐÃ CHỐT trong TP / case với brief (đã làm tốt ở đợt 3 — đưa vào checklist reviewer); (c) HB-065 (b)–(d) vẫn open — làm cùng lúc.
- **Ưu tiên:** P2
- **Status:** open

### HB-071 — Writer sửa theo review tự mở rộng phạm vi (Z03 N-9 thêm vế cho 5 case, SF-3 mở rộng `[DAAN_064]`) — có lợi nhưng phải báo rõ để Hồng xác nhận — run OUTLINE-1712 đợt 3
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 3, Z03 CR-DAN-ANH-SOAN-TIN — `_notes-dot3-gop.md` ("SỬA Z03 xong … CẦN Hồng xác nhận phần mở rộng ([064]; N-9 5 case thêm)") và loop 1 `REVIEW-CR-DAN-ANH-SOAN-TIN.md` ("mở rộng đúng chữ ZDA:79/84/90/96/98")
- **Loại:** process-debt
- **Friction:** Khi sửa theo review loop 0, writer Z03 không chỉ sửa đúng mục reviewer nêu mà **mở rộng thêm**: SF-3 thêm bước Esc fallback ở `[DAAN_061]`, `[069]`, `[072]`, `[076]`, `[080]` và mở rộng `[DAAN_064]`; N-9 (chỉ nêu `[DAAN_095]`, `[108]`) được áp thêm cho `[DAAN_109]`, `[117]`, `[119]`, `[120]`, `[136]` (5 case ngoài danh sách review: bỏ khẳng định thông báo phía app Zalo). Reviewer loop 1 xác nhận đúng chữ nguồn và không mất vế AC, nhưng nếu không báo thì phạm vi review loop 0 không còn khớp file cuối và Hồng không biết case nào đã đổi ngoài danh sách. Mặt trái: phần mở rộng tự nó phát sinh lỗi mới ở loop 1 (SF-6: `[064]` b6 "mở lại H-K" sai, case ở H-G; SF-5: Note còn chép D2-2 cũ) — nên cần reviewer kiểm riêng.
- **Đề xuất:** (a) brief writer (sửa review): **được phép mở rộng nếu lý do rõ, nhưng phải liệt kê "phần mở rộng ngoài danh sách review"** (ID + lý do + trích nguồn) trong báo cáo và dòng Lịch sử file case; (b) orchestrator chuyển danh sách này sang "CẦN Hồng xác nhận" trong notes (đã làm cho Z03); (c) reviewer loop 1 kiểm riêng phần mở rộng (đã làm — giữ trong checklist re-review).
- **Ưu tiên:** P3
- **Status:** open

### HB-072 — Báo cáo gộp ghi nhầm ID (Z07: security ngoài bảng SEC là `[PHNH_057]`, không phải `[PHNH_056]`) → orchestrator luôn đối chiếu ID-MAP trước khi chuyển cho planner — run OUTLINE-1712 đợt 3
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 3, Z07 CRNR-PHO-NHOM — `_notes-dot3-gop.md` ("PLANNER Z07 xong: security ngoài bảng = [057][081] (ID-MAP đúng; báo cáo gộp ghi nhầm [056])")
- **Loại:** process-debt
- **Friction:** Báo cáo của bước gộp Z07 ghi case security ngoài bảng SEC (cũ P3 `[205]`, `[229]`) là `[056]`, `[081]`, trong khi ID-MAP cho `[PHNH_057]`, `[PHNH_081]`. Planner đối chiếu với ID-MAP nên TP đúng, nhưng nếu planner tin báo cáo thì TP / intake trỏ sai ID — cùng họ HB-044 (ID-MAP sau gộp làm intake lệch ID, SF-2) và HB-041. Không để lọt vào file cuối lần này.
- **Đề xuất:** (a) orchestrator **luôn đối chiếu ID-MAP** (hoặc chạy script tra ID cũ → ID mới) trước khi chuyển báo cáo gộp cho planner; ID trong báo cáo gộp chỉ dùng để tham khảo, ID-MAP là nguồn đúng; (b) báo cáo gộp ghi cả ID cũ (part-local) lẫn ID mới theo cột của ID-MAP; (c) reviewer kiểm danh sách ID ngoài bảng hard gate với ID-MAP (đã làm ở Z07 loop 0 / 1: SEC 43 / E2E 29 khớp).
- **Ưu tiên:** P3
- **Status:** open

### HB-073 — Số case thực thấp hơn TP ước 20–37% (Z03 201 / ~261, Z07 229 / ~360) — không phải do gộp mà do writer viết gọn; reviewer chỉ cần kiểm không sót vế, TP nên ước sát hơn — run OUTLINE-1712 đợt 3
- **Phát hiện ngày:** 2026-12-18
- **Phát hiện trong task:** OUTLINE-1712 đợt 3 — `_notes-dot3-gop.md` (Z03 "201 vs ~261 không phải gộp — writer viết ít hơn ước, không sót vế TP §7"; Z07 229 vs ~360; Z01 213 vs ~290; Z02 167 vs ~160; Z04 67 vs ~68) và REVIEW Z03 / Z07 loop 0
- **Loại:** template-gap
- **Friction:** Số case TP ước theo part (đếm tay trong TP) cao hơn số thực: **Z03 201 so với ~261 (−23%)**, **Z07 229 so với ~360 (−36%)**, Z01 213 so với ~290 (−27%, một phần do writer gộp mốc biên vào case nhiều bước, ghi ở báo cáo part); Z02 / Z04 sát (+4% / −1%). Reviewer Z03 / Z07 xác nhận chênh lệch là do writer viết gọn (không độn, không bỏ cụm), **không sót vế BR / AC**, nên không trừ điểm. Nhưng ước quá cao làm sai kỳ vọng (Hồng thấy "thiếu" khi so TP), làm intake / TP ghi số lệch, và gây lo ngại caseCompleteness không đáng có.
- **Đề xuất:** (a) planner ước theo **tỉ lệ thực tế đã thấy** (ở các đợt 1–3: số case thực ≈ 0,65–1,0 × ước đếm tay; vế biên gộp vào case nhiều bước) hoặc ghi **khoảng** (min–max) thay vì một số; (b) TP ghi rõ "ước tính, không phải trần / sàn"; (c) reviewer không so số case với ước mà **so độ phủ vế BR / AC / biên** (đã làm đúng); (d) khi viết lại header TP sau gộp, thay số ước bằng số thực (đã làm ở §7).
- **Ưu tiên:** P3
- **Status:** open

### HB-074 — Quét Outline theo `updatedAt` cho kết quả giả (tiêu đề đổi [CR-NR] → [NR], nội dung giữ nguyên) → phải quét bằng diff nội dung, không theo ngày cập nhật — run OUTLINE-2112
- **Phát hiện ngày:** 2026-12-21
- **Phát hiện trong task:** OUTLINE-2112 Phase 1 — brief `wiki/qa/features/OUTLINE-2112/_brief-orchestrator.md` §1 ("Các trang khác đổi `updatedAt` 18/12 07:21 chỉ do đổi tiêu đề … nội dung giữ nguyên → không làm gì"); Z11 chỉ khác 3 chỗ (BR-32, AC-49, Change Log) sau diff
- **Loại:** process-debt
- **Friction:** Khi Hồng quét lại 2 trang cha Outline, nhiều tài liệu có `updatedAt` mới nhưng **chỉ đổi tiêu đề** (không đổi nội dung). Nếu lấy `updatedAt` làm tín hiệu "tài liệu đã sửa" thì phải mở lại / viết lại case cho các feature không đổi. Run này chỉ phát hiện đúng delta nhờ diff nội dung (Z11: 3 chỗ).
- **Đề xuất:** (a) quy trình quét Outline của `qa-orchestrator`: tải bản mới vào thư mục theo ngày rồi **diff nội dung từ dòng 3 trở đi** (bỏ dòng 1 comment nguồn + updatedAt) so với bản đã thiết kế; chỉ lập delta khi nội dung khác; (b) tên tài liệu đổi tiền tố không tính là sửa nội dung — ghi nhận để đổi tên file case / tiền tố trích nếu cần; (c) lưu hash nội dung từng tài liệu ở brief để lần quét sau so nhanh.
- **Ưu tiên:** P3
- **Status:** open

### HB-075 — Planner không có shell → script kiểm seed / tập khớp chưa chạy khi nộp TP; orchestrator hoặc writer phải chạy (N2: `bulk 05` khớp 10 dòng, không rỗng) (lặp HB-053 / HB-059 / HB-066) — run OUTLINE-2112
- **Phát hiện ngày:** 2026-12-21
- **Phát hiện trong task:** OUTLINE-2112 Phase 2–3, N2 NR-TIM-TK-BO-LOC — `_notes.md` ("Script kiểm tập khớp scratchpad plan_TKBL/check.py — orchestrator chạy được; writer P1 so với §3.6"; "Lỗi TP §3.3: `bulk 05` khớp 10 dòng (không rỗng) → đã báo writer P2") và `test-cases/NR-TIM-TK-BO-LOC.md` mục "Lệch TP / INTAKE cần planner sửa" mục 1, 4
- **Loại:** process-debt
- **Friction:** Planner N2 viết bảng từ khoá §3.6 (~45) và seed WS-TB nhưng **không có shell** nên script `check.py` chưa chạy trước khi nộp TP; lỗi (`bulk 05` → ∅ thực tế khớp 10 dòng "Demo Bulk 050…059") chỉ lộ khi writer P2 chạy script. `check.py` còn thiếu 2 chế độ (tên giữ nguyên dấu câu; bỏ ký tự đặc biệt rồi mới gộp khoảng trắng). Script nằm ở scratchpad nên dễ mất (HB-063).
- **Đề xuất:** (a) brief planner: "không có shell → ghi rõ script kiểm **chưa chạy**, liệt kê ô bảng chưa được máy kiểm" vào TP; (b) orchestrator chạy script ngay sau khi planner xong (trước khi giao writer), kết quả ghi `_notes.md`; (c) đặt `check.py` trong repo (`wiki/qa/features/<run>/`) cùng 2 chế độ dấu câu, không để ở scratchpad; (d) writer P1 đối chiếu bảng kỳ vọng với script trước khi viết (đã làm ở N2).
- **Ưu tiên:** P2
- **Status:** open

### HB-076 — TP ước ~184 case cho N1 HTNL nhưng writer chỉ viết 127 (−31%) vì không độn → ước nên dựa vế BR / AC, không đếm tay theo "tình huống" (lặp HB-073) — run OUTLINE-2112
- **Phát hiện ngày:** 2026-12-21
- **Phát hiện trong task:** OUTLINE-2112, N1 NR-HOI-THOAI-NGUOI-LA — `_notes.md` (TP "~184 case"; 4 part 25 / 40 / 30 / 32 = 127) và `REVIEW-NR-HOI-THOAI-NGUOI-LA.md` (SF-9 bỏ "không độn"; Chờ 8 so với ước 9–11, Blocked 32 so với ước 12–14)
- **Loại:** template-gap
- **Friction:** Intake ước ~170 (150–190), TP ước ~184 (P1 ~48 / P2 ~42 / P3 ~46 / P4 ~48); thực tế P1 25 / P2 40 / P3 30 / P4 32 = **127**. Reviewer xác nhận không sót vế BR / AC (25/26 AC, 28/28 BR) nên không trừ điểm; chênh lệch do ước theo tình huống con thay vì theo số vế. Ngược lại Blocked (môi trường) cao gấp ~2,5 lần ước (32 so với 12–14) — số đó mới ảnh hưởng sign-off.
- **Đề xuất:** (a) planner ước = **số vế BR / AC / biên × hệ số 1–1,5**, ghi khoảng min–max và "ước tính, không phải trần / sàn" (HB-073 (a)(b)); (b) TP ghi riêng ước **Blocked (môi trường)** và case cần hook / seeder Dev, vì đây là rủi ro sign-off; (c) khi gộp xong thay số ước bằng số thực trong TP §7 (đã làm ở N1).
- **Ưu tiên:** P3
- **Status:** open

### HB-077 — Agent làm đúng chữ prompt vá của orchestrator dù REVIEW đề nghị khác (`[HTNL_082]`, Trace BR-16) → prompt vá phải trỏ "theo đề xuất REVIEW mục n", không diễn đạt lại — run OUTLINE-2112
- **Phát hiện ngày:** 2026-12-21
- **Phát hiện trong task:** OUTLINE-2112 Phase 8, N1 — `_notes.md` ("N1 vá xong SF-1,2,4–8 … `[082]` giữ Trace BR-16 theo REVIEW") và `REVIEW-NR-HOI-THOAI-NGUOI-LA.md` mục 7 / 9
- **Loại:** process-debt
- **Friction:** Khi giao writer vá theo review, orchestrator **diễn đạt lại** đề nghị của REVIEW trong prompt; writer làm đúng chữ prompt (khác chi tiết với đề nghị REVIEW ở `[HTNL_082]`), cuối cùng phải chốt lại giữ Trace BR-16 **theo REVIEW**. Cùng họ HB-071 (writer sửa lệch phạm vi review) và HB-072 (báo cáo trung gian ghi sai) — thông tin qua tay orchestrator bị lệch so với nguồn.
- **Đề xuất:** (a) prompt vá viết "**vá theo đề xuất của REVIEW mục <n> (<SF-n>); mâu thuẫn giữa prompt này và REVIEW → làm theo REVIEW và báo lại**" thay vì chép lại nội dung; (b) kèm đường dẫn + số dòng mục REVIEW; (c) reviewer loop sau đối chiếu từng SF với đề xuất gốc (đã làm ở các loop 1).
- **Ưu tiên:** P3
- **Status:** open

### HB-078 — Brief ban đầu ghi ngược chiều gạch của BR-32 (Z11 v1.0.1) → phải kiểm bằng diff trước khi giao planner / writer — run OUTLINE-2112
- **Phát hiện ngày:** 2026-12-21
- **Phát hiện trong task:** OUTLINE-2112 Phase 1, Z11Δ — `_notes.md` ("BR-32 ZXT1:227 (bản mới gạch đoạn cũ — brief ban đầu ghi ngược, đã sửa)"; INTAKE mục "Cập nhật v1.0.1" U1–U7; git diff xác nhận chỉ append 142 dòng) và `_brief-orchestrator.md` §1 (bản đã sửa)
- **Loại:** process-debt
- **Friction:** Brief ban đầu của run mô tả chiều gạch BR-32 ngược với tài liệu: thực tế **bản mới gạch** đoạn "thay đổi kích thước cửa sổ" và thay bằng "thay đổi mức thu phóng trang trình duyệt", bản cũ không gạch. Intake đối chiếu bằng diff nên bắt được trước khi planner dùng sai (nếu sai thì case "đổi kích thước cửa sổ giữ mức zoom" bị hiểu là bỏ / giữ ngược). Kéo theo Q-40 (AC-36 resize cửa sổ không bị gạch).
- **Đề xuất:** (a) brief của orchestrator: mô tả delta kèm **`file:dòng` + trích nguyên văn đoạn gạch / thêm** (không chỉ tóm tắt) và ghi rõ "bản nào gạch"; (b) intake delta phải xác nhận lại bằng diff và ghi vào INTAKE nếu brief lệch (đã làm — U-mục); (c) đưa vào checklist orchestrator: kiểm lại brief với nguồn ở bước chuyển giao Phase 1 → 2.
- **Ưu tiên:** P3
- **Status:** open

### HB-079 — Quét Outline phải quét TOÀN collection (Hồng dặn 23/12), không chỉ 2 trang cha đã biết (HRM, Zalo Chat) — tài liệu mới nằm ở nhánh khác (2.2. PRDs › CMS Document) — run OUTLINE-2312
- **Phát hiện ngày:** 2026-12-23
- **Phát hiện trong task:** OUTLINE-2312 Phase 0 — `wiki/qa/features/OUTLINE-2312/_notes.md` ("Quét toàn collection 'Gopany Space Home' (1368 trang). Hồng chọn chạy 1 tài liệu") và `_brief-orchestrator.md` §1 (tài liệu "Bot noti …" ở 2. Product Management › 2.2. PRDs › CMS Document, Approved, v1.4, chưa có case nào)
- **Loại:** process-debt
- **Friction:** Hai run trước (OUTLINE-1712, OUTLINE-2112) chỉ quét 2 trang cha cố định ("[HRM]_Công việc", "Zalo Chat"); tài liệu NR "Bot noti" (và tài liệu anh em "khách mới đăng ký", chưa có case) nằm ở nhánh khác nên không bao giờ lọt vào danh sách. Chỉ phát hiện khi Hồng dặn quét cả collection (1368 trang). Quét theo nhánh cha cố định = bỏ sót tài liệu Approved chưa có case; quét theo `updatedAt` thì sai (HB-074).
- **Đề xuất:** (a) quy trình quét của `qa-orchestrator`: duyệt **toàn collection**, lọc theo (Status Approved / có tiền tố [NR] [CR] [CR-NR]) **và** chưa có file `wiki/qa/test-cases/<feature>.md` / chưa có tiền tố trích trong wiki; (b) lưu danh sách "đã quét — chưa chọn" (vd NR "Bot noti - khách mới đăng ký", `BNDK:`) vào brief / `_notes.md` để lần sau không phải quét lại; (c) diff nội dung theo HB-074 cho tài liệu đã có case; (d) cột "nhánh cha" trong brief để biết còn nhánh nào chưa quét.
- **Ưu tiên:** P2
- **Status:** open

### HB-080 — Case "không có tin" của tính năng bot / Job cần khuôn đối chứng "bot đang sống" ([ĐỐI-CHỨNG-GD]) ngay từ TP, không đợi review (8 case [064][065][067][068][070]–[073] thiếu đối chứng → Pass giả khi bot hỏng) — run OUTLINE-2312
- **Phát hiện ngày:** 2026-12-23
- **Phát hiện trong task:** OUTLINE-2312 Phase 8, NR-BOT-NOTI-DOI-GOI — `qa/reviews/REVIEW-NR-BOT-NOTI-DOI-GOI.md` M-2 (`:63`) + L1.2 (M-2 đóng); `qa/test-cases/NR-BOT-NOTI-DOI-GOI.md` quy ước chung mục 15 + TP §3.3
- **Loại:** template-gap
- **Friction:** Writer P2 chỉ có khuôn [ĐỐI-CHỨNG] cho case Job (log Job + Company đối chứng có tin); 8 case giao dịch / nội bộ kết luận "không có tin mang companyId …" chỉ dựa [LỌC] theo companyId + cửa sổ thời gian, không có tin dương trong cùng cửa sổ chứng minh webhook / bot đang chạy → Pass giả khi bot hỏng. Reviewer bắt ở loop 0 (major), phải vá 8 case + quy ước + TP. Họ chung với "case phủ định thiếu đối chứng" ở các feature có hành vi không-gửi / không-hiển thị.
- **Đề xuất:** (a) checklist planner / writer cho tính năng **gửi tin / thông báo / Job**: mọi case khẳng định "không có tin / không gửi" phải kèm **đối chứng dương trong cùng cửa sổ quan sát** (tin dựng của case lân cận hoặc Company đối chứng); thiếu đối chứng → kết luận `NA`, không `Pass`; (b) đưa khuôn [ĐỐI-CHỨNG-GD] (giao dịch) + [ĐỐI-CHỨNG] (Job) vào `qa-test-case-writer` / template test-case như quy ước chung sẵn có; (c) TP có mục "đối chứng bot sống" ở §3.3 ngay từ đầu; (d) reviewer thêm kiểm "mọi Expected phủ định có đối chứng" vào bước ② / ⑤ cho feature loại này.
- **Ưu tiên:** P2
- **Status:** open

### HB-081 — Tính năng backend / Job / bot: 122/143 case (85%) cần hook Dev E-xx ngoài sandbox → bảng hook E-xx phải có từ Intake và Dev xác nhận TRƯỚC Phase 3 / trước lịch Round (rủi ro Blocked môi trường, không phải Chờ Q) — run OUTLINE-2312
- **Phát hiện ngày:** 2026-12-23
- **Phát hiện trong task:** OUTLINE-2312 Phase 1–8, NR-BOT-NOTI-DOI-GOI — `qa/test-cases/NR-BOT-NOTI-DOI-GOI.md` Thống kê ("Có ≥ 1 E-xx 133 / 143; cần hook / quyền Dev ngoài sandbox E-06 122 / 143"; E-01 68, E-02 32, E-14 25, E-17 18), `REVIEW-NR-BOT-NOTI-DOI-GOI.md` mục 8.3 (INTAKE ước 50–70 Blocked, thực tế vượt) và `_notes.md` (E-15…E-17 thêm ở Phase 2)
- **Loại:** template-gap
- **Friction:** Tính năng không có UI (bot Mattermost + Job hằng ngày) → gần như mọi case cần dựng trạng thái theo thời gian (đổi ngày hết hạn E-01, chạy Job thủ công E-02, giả callback E-03, tắt webhook E-04, đọc log E-05, công cụ nội bộ E-07, mã ưu đãi E-08…). Intake chỉ liệt kê E-01…E-14 và ước Blocked 50–70; TP phải thêm E-15…E-17; thực tế 85% case ngoài sandbox. Nếu Dev chưa cấp E-01 / E-02 / E-06 trước Round thì gần như toàn bộ P1 / P2 `Blocked (môi trường)` — ảnh hưởng thẳng đến sign-off nhưng bị phát hiện muộn, và ước Blocked của Intake lệch xa (cùng họ HB-076).
- **Đề xuất:** (a) Intake mẫu cho feature backend / Job / bot: bảng **hook Dev E-xx** (điều kiện, cách Dev cấp, ai xác nhận, môi trường) + ước **tỉ lệ case phụ thuộc hook** tính từ số AC / BR cần trạng thái theo thời gian, không đếm tay; (b) orchestrator gate Phase 1 → 2: gửi bảng E-xx cho Dev **trước** Phase 3 và ghi trạng thái xác nhận vào brief (vẫn shift-left được, nhưng ghi rõ "chưa Dev xác nhận"); (c) TP ghi riêng số case Blocked (môi trường) và điều kiện sign-off theo hook (đã làm ở BNDG TP §3.2 + Thống kê); (d) tách "Blocked môi trường" khỏi "Chờ Q" trong matrix cột QA status để sign-off không nhầm.
- **Ưu tiên:** P2
- **Status:** open

### HB-082 — Lịch chạy phải kiểm khả thi cho MỌI slot (số case × thời lượng ước ≤ khung, 1 tester) ngay khi lập TP và khi gộp part: loop 0 chỉ bắt S2, loop 1 mới bắt S1 (122 case trong 3 giờ) → Round dài thêm 3 ngày; kèm kiểm "case không chạy trước điều kiện của nó" ([163]) — run OUTLINE-2412
- **Phát hiện ngày:** 2026-12-24
- **Phát hiện trong task:** OUTLINE-2412 Phase 2 / 8, APP-004 — `qa/reviews/REVIEW-APP-004.md` M-1 (S2 4 giờ vs 13 case biên ≈ 6–7,5 giờ) và N-1 (`:179`–`:181`, "lỗi của reviewer: loop 0 chỉ kiểm khung S2, không đối chiếu số case / thời lượng cho mọi slot"); `qa/test-plans/TP-APP-004.md:104` (S1 T 09:00–12:00) vs `qa/test-cases/APP-004.md:683` cũ (122 case vào S1); sau sửa `APP-004.md:706`–`:726` (S1 tách S0a…S0g, ≈ 23 giờ 05 phút thao tác, "Round dài thêm 3 ngày", brief ước 1–2 ngày); `[GNLK_163]` S1 → S6 (`APP-004.md:708`); `OUTLINE-2412/_notes.md` ("Review loop 1", "Writer tách S1 xong")
- **Loại:** checklist-fix
- **Friction:** Planner chia slot theo ngày / giờ của TP nhưng không tính số case × thời lượng cho từng slot; writer gộp part cũng không tính lại. Reviewer loop 0 chỉ thấy S2 quá tải (13 case biên ± phút) và để lọt S1: 122 case (128 chạm S1) trong khung 3 giờ cho 1 tester ≈ 1,5 phút / case trong khi đa số case tạo tài khoản bằng OTP / Google / Apple mất vài phút. Hậu quả: loop 1 phải mở thêm 1 vòng, tách S1 thành 7 buổi S0a…S0g, dời S0 lên T−4, Round thêm 3 ngày (kéo theo Dev trực T−4…T+1) và lịch cuối Hồng chưa xác nhận. Cùng lúc phát hiện lỗi thứ tự: `[GNLK_163]` bị xếp S1 nhưng cần số liệu R-22 do `[GNLK_100]` dựng ở S3 (case chạy trước điều kiện của chính nó) — không có bước nào kiểm "mỗi case chạy sau case / sự kiện nó phụ thuộc".
- **Đề xuất:** (a) TP có **bảng khả thi lịch** bắt buộc: mỗi slot ghi số case, công thức ước thời lượng (vd 3 phút chuẩn bị + 1 phút / bước + 5 phút / tài khoản OTP + 4 phút / bước cần Dev), tổng ≤ khung và ≤ số tester; planner tự kiểm khi lập TP **và** khi đồng bộ sau gộp; (b) `qa-reviewer` thêm mục "khả thi lịch **mọi** slot (không chỉ slot tải nặng nhất)" vào bước ③ / ⑤ cho feature có lịch theo giờ; (c) script merge kiểm "case không xếp vào slot trước điều kiện / dữ liệu nó cần" (Precondition tham chiếu case / slot khác → slot của case ≥ slot của nguồn); (d) orchestrator: khi brief ước thời lượng Round, đối chiếu với tổng ước của TP trước khi giao writer.
- **Ưu tiên:** P2
- **Status:** open

### HB-083 — TP phải cấp trước dải định danh NEW-* và tên seed bổ sung theo part trước khi giao writer song song (4 part tự lấy dải chồng nhau, BR-15 trùng tên, kho 60 → cần 101) — run OUTLINE-2412
- **Phát hiện ngày:** 2026-12-24
- **Phát hiện trong task:** OUTLINE-2412 Phase 3, APP-004 — `qa/test-cases/APP-004.md:602` ("Các part tự lấy NEW-* chồng nhau: P1 S001…S026; P2 S001…S045; P3 S040…S060; P4 S051…S060; E / G / A cũng trùng"), `:604`–`:610` (bảng cấp lại: NEW-S cần 100 + S091 dự phòng vs TP §3.4 kho 60 → thiếu 41), `:598` (BR-7 / giữ lượt R-14 TP chưa ghi); `OUTLINE-2412/_notes.md` Phase 3 (P1 BR-15 `GNLK-RefX` TRÙNG TÊN với P2 BR-15; P3 thêm BR-RX + 6 profile H-nn; P4 thêm R-P4-01 + BR-P4-01/02; "8 mục planner cần sửa TP"); `REVIEW-APP-004.md` m-4 (NEW-S 100 không 101), m-5 (NEW-E001 dùng lại chưa ghi TP)
- **Loại:** template-gap
- **Friction:** TP cấp kho định danh dùng một lần (NEW-S / E / G / A) và bảng seed R-nn / BR-nn nhưng không chia dải theo part; 4 writer chạy song song nên mỗi part tự đánh số từ đầu (NEW-S001…, NEW-S040…, NEW-S051…) → chồng nhau; 2 part cùng thêm "BR-15 GNLK-RefX" (cùng mục đích, trùng tên); ba part thêm seed / profile ngoài TP (BR-RX, H-08…H-14, R-P4-01, BR-P4-01/02). Số định danh thực dùng 100 so với kho TP 60 (ước thiếu hụt từ đầu, không đếm theo số case tạo tài khoản). Merge agent phải cấp lại toàn bộ dải, bảng đổi ID-MAP §3, rồi planner sửa lại TP (8 mục) và reviewer bắt thêm lệch nhỏ (m-4 / m-5). Cùng họ HB-076 (ước lệch) và các HB về gộp part (ID-MAP).
- **Đề xuất:** (a) planner chia sẵn **dải NEW-* và tiền tố tên seed theo part** (vd P1 S001…S030, P2 S031…S080, P3 S081…S110, P4 S111…S130; seed bổ sung ghi `BR-P<n>-nn` / `R-P<n>-nn`) trong TP §3.4 / §7 và đưa vào brief từng writer; (b) kho NEW-* tính theo **số case tạo tài khoản thực** (ước từ bảng AC × phương thức đăng ký), cộng dự phòng ≥ 20%, không con số tròn 60; (c) writer chỉ tạo seed ngoài TP trong dải đã cấp, ghi vào mục "Seed bổ sung ngoài TP" để merge không phải đổi tên; (d) script merge kiểm 0 định danh trùng giữa part và đối chiếu tổng dùng với kho TP, cảnh báo khi vượt.
- **Ưu tiên:** P2
- **Status:** open

### HB-084 — Trước khi chuyển case nhóm A → B (hoặc bỏ case), phải kiểm mã trace của case có mất phủ nhóm A không và báo người quyết TRƯỚC khi chọn ([127] → TK-01 mất phủ) — run OUTLINE-2412
- **Phát hiện ngày:** 2026-12-24
- **Phát hiện trong task:** OUTLINE-2412 Phase 8, APP-004 — `qa/reviews/REVIEW-APP-004.md` (loop 0 m-6 `:88` "Rút [127] về phần APP-004 hoặc chuyển sang nhóm B" + mục 10 `:116` "[127] ở lại nhóm A hay chuyển B" — không nêu hệ quả mất phủ TK-01; loop 1 m-6 `:155` "Closed (hệ quả đã biết)"); `qa/test-cases/APP-004.md:215`, `:220` (`[GNLK_135]` TK-01 "liên quan", KHÔNG tính phủ), `:342` (118 + 7 / 127, chưa phủ nhóm A: HN-01, TK-01); `OUTLINE-2412/_notes.md` ("HỆ QUẢ: TK-01 mất phủ nhóm A (case A duy nhất là [127] cũ)")
- **Loại:** coverage-gap
- **Friction:** Reviewer đề xuất chuyển `[127]` sang nhóm B (ô "Thời gian ghi nhận link" thuộc ADM-010, bước hạn trùng `[005]`); Hồng chọn "chuyển B" nhưng hệ quả mất phủ mã TK-01 ở nhóm A (case A duy nhất của TK-01) chỉ lộ ra sau khi writer sửa xong, không nằm trong lựa chọn trình Hồng ở loop 0. Hậu quả: phải đổi số 9 case (`[128]`–`[135]` cũ), đồng bộ lại Thống kê / ma trận / TP / INTAKE / ID-MAP, ma trận chỉ còn "118 + 7 một phần / 127, chưa phủ A: HN-01, TK-01", loop 1 phải ghi "hệ quả đã biết". acCoverage không đổi (TK-01 là mã truy vết, không phải AC) nên điểm không phản ánh, nhưng người đọc ma trận cần biết.
- **Đề xuất:** (a) reviewer / writer, **trước** khi đề xuất hoặc thực hiện chuyển A → B / xoá case: liệt kê mã Trace của case và kiểm mỗi mã còn ≥ 1 case A không Chờ khác không; nếu mất phủ → ghi "mất phủ nhóm A: <mã>" ngay trong câu hỏi trình người quyết, kèm phương án giữ phủ (tách phần trong phạm vi thành case A mới, hoặc khẳng định đúng chữ spec ở nhóm A còn vế ngoài phạm vi sang B — theo quyết định "Vế BR không có AC → nhóm A" của Hồng); (b) script `check` của writer in danh sách "mã mất phủ nhóm A so với bản trước sửa" mỗi lần sửa theo review; (c) bảng "Điểm cần Hồng quyết" của REVIEW có cột "ảnh hưởng phủ".
- **Ưu tiên:** P3
- **Status:** open

---

## Done Items (changelog)

> Khi item chuyển `done`, di chuyển xuống đây kèm ngày + commit/PR link.

| HB-ID | Tên | Done date | Bằng cách nào |
|---|---|---|---|
| _(chưa có)_ | | | |

---

## Quy tắc

1. Không xoá item — chỉ chuyển status `wontfix` + ghi lý do.
2. Mỗi sprint review, lọc P0/P1 để xử lý.
3. Khi 1 backlog item được fix → update SKILL.MD / checklist / template / Intake Form tương ứng, **rồi** chuyển item về Done.
4. Nếu cùng pattern friction xuất hiện ở nhiều backlog item → gom thành 1 ADR (`document/adr/`) thay vì chỉ patch lẻ.
