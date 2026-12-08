# Brief chung cho writer — NR-THONG-TIN-TK-NHOM-CHUNG (orchestrator, không phải artifact QA)

> Lưu trong repo theo HB-035 (brief trong scratchpad bị mất khi phiên kết thúc). Cập nhật 2026-11-20.

Bạn đóng vai `qa-test-case-writer` (Phase 3 của /qa-orchestrator): đọc và làm đúng `agents/qa-test-case-writer.md`
trong repo — chỉ viết test case; không chạy test, không viết automation, không log defect. Viết tiếng Việt.

Feature: NR "[Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại"
(web desktop). Không có FEAT spine / `.project-config.yml` — config inline, không tick FEAT.

## Lưu ý vận hành (đọc trước)
Subagent từng chết vì lỗi API 403 Cloudflare, nghi do nạp file có chuỗi payload tấn công. Vì vậy:
- KHÔNG nạp skill `qa-testcase-mobile`, KHÔNG đọc SKILL.md của nó. Chỉ dùng `tester-skill:qa-test-case-writing`,
  `tester-skill:qa-test-design` (gọi qua Skill tool; không gọi được thì đọc SKILL.md tương ứng dưới
  `/home/hongnt/.claude/plugins/synced/4c1500b3-4473-41c0-ab6f-1936174c89af_bbda244a-b0d4-4b88-ba74-062ac22e8ba8/tester-skill/skills/<tên>/`).
- KHÔNG đọc: `wiki/qa/test-cases/ZALO-OTP-2.md`, `wiki/qa/test-cases/G032.md`, `NR-SUPPORT-01-S2.md`,
  `wiki/qa/test-cases/_parts/EPIC-WS-US1-*.md`, `wiki/qa/test-plans/TP-G032.md`, `TP-EPIC-WS-US1.md`,
  `wiki/qa/intake/INTAKE-G032.md`, `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`.
- KHÔNG viết payload tấn công nguyên dạng (thẻ script, câu lệnh SQL…); ca ký tự đặc biệt thì mô tả bằng lời.
- Ghi file SỚM, theo từng nhóm (xong nhóm nào ghi / bổ sung ngay nhóm đó), không dồn một lần ghi cuối.
  File dài → đọc theo đoạn (offset/limit), tra bằng grep.

## Đọc trước khi viết
1. Rule + template: skill `qa-test-case-writing` (bảng 15 cột cố định, Trace BR bắt buộc mỗi case, nhóm A / B),
   `qa-test-design`; template `wiki/qa/test-cases/_template.md`. Mẫu mức chi tiết cùng dòng Zalo Chat web:
   `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md` (đọc phần đầu + vài chục dòng case; không cần đọc hết).
2. Plan (bản hiệu lực cho phân nhóm, ranh giới B1…B15, ID, dữ liệu): `wiki/qa/test-plans/TP-NR-THONG-TIN-TK-NHOM-CHUNG.md`.
   Một agent đang ghi các quyết định 20/11 dưới đây vào plan song song — nếu plan lệch quyết định dưới đây thì brief thắng.
3. Spec: `tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md`
   (trích `NRTT:<dòng>`, số dòng thực tế). Câu chữ UI, toast, empty state chép NGUYÊN VĂN.
4. Intake: `wiki/qa/intake/INTAKE-NR-THONG-TIN-TK-NHOM-CHUNG.md` — trục BR↔AC §2, điểm vênh §4, ảnh hưởng chéo §5,
   môi trường §6–7, hồi quy §8, GA §10, Q §11 (nguyên văn câu hỏi + phương án để ghi vào Expected `Chờ`).
5. Tài liệu nghiệp vụ hiện tại (chỉ tra đoạn cần): G002, G003, G007, G012 "(2)", CR-001,
   G032 bản hiệu lực **"G032 - Đổi tên gợi nhớ (1).md"** (không dùng "Đặt tên gợi nhớ.md"), G008, G026 "(1)",
   G033 "(1)", G011, G024 "(1)" trong `tailieu/`.

## Quyết định của Hồng (2026-11-20, qua /qa-orchestrator)
- Shift-left qua gate high-risk. Case phụ thuộc câu trọng yếu chưa có trả lời: viết đủ bước + dữ liệu, Expected ghi
  `Chờ Q-nn` kèm phương án (a)/(b) nguyên văn, không tính phủ. Chỉ phần thật sự phụ thuộc mới `Chờ`; phần đã chắc
  theo spec thì khẳng định.
- Mức câu hỏi: Q-02, Q-03, Q-04, Q-05 trọng yếu (chặn viết một phần); Q-06, Q-23 trọng yếu (chặn thực thi);
  Q-01, Q-07…Q-22, Q-24, Q-25 không trọng yếu → ĐO & GHI / exploratory, không `Chờ`.
- Giả định ĐÃ DUYỆT (ghi mã GA ở Note case dùng nó): **GA-05** (quyền Phân công khách hàng là điều kiện "hoặc"
  ngang Admin / Quản lý TK Zalo, đúng chữ NRTT:390; tổ hợp này Blocked nếu chưa cấp được quyền), **GA-06** (kỳ vọng
  hồ sơ theo bảng 7.3; Zalo không trả dạng "bị che" thì Blocked + Dev xác nhận, không đổi kỳ vọng), **GA-07** (trình
  xem ảnh trang cá nhân chỉ kiểm đúng chữ AC-30; phần còn lại ĐO & GHI).
- Giả định KHÔNG được duyệt (Hồng không chọn): GA-01, GA-02, GA-03, GA-04, GA-08 → phần case mà GA đó định che
  phải ghi `Chờ Q-nn` theo Q gốc: GA-01→Q-05, GA-02→Q-02, GA-03→Q-03, GA-04→Q-06, GA-08→Q-04. Ví dụ: kết bạn —
  không viết bước trung lập "nếu có hộp xác nhận"; phần kỳ vọng phụ thuộc có / không hộp xác nhận ghi `Chờ Q-03`.
  Tên gợi nhớ — mọi kỳ vọng liên quan tên gợi nhớ (kể cả case chỉ 1 TK) ghi `Chờ Q-02`; KHÔNG khẳng định bằng
  lập luận "NR và G032 cho cùng kết quả" — đó chính là GA-02 Hồng không chọn (Hồng chốt 2026-11-20 sau review đợt 1,
  MF-2). Ca chỉ dùng tên Zalo, không ai đặt tên gợi nhớ, thì khẳng định bình thường.
  Realtime / "giao diện chưa nhận thay đổi" — `Chờ Q-06` cho phần cách dựng / thời điểm.
- Ranh giới: đồng ý 2 ngoại lệ của plan — **B1a** (kết quả kiểm tra khi click Đồng ý xóa: AC-49[2], 60, 79, 83 thuộc P4)
  và **B1b** (AC-82 "danh sách giữ nguyên tới khi mở lại" và AC-91 dòng Nhóm chung cũ thuộc P3).
- Giữ cả 4 hard gate (security-test, multi-tenant-isolation, data-integrity, cross-service-e2e).
- (Hồng chốt 2026-12-02, sau đợt 2) Ca "popup đang mở, quyền / vai trưởng nhóm đổi rồi user mới click": phần kết quả
  khi click khẳng định ở nhóm A theo chữ spec "kiểm tra lại khi click" (BR-06 / BR-34 / 7.1.2), Note "Chặn thực thi
  một phần"; chỉ phần giao diện cập nhật realtime trước khi click mới `Chờ Q-06` (như AC-83).
- (Hồng chốt 2026-12-02, SF-1 review đợt 2) Trạng thái kết bạn đổi từ app Zalo, popup / chip nhận sau T_wait:
  KHÔNG thuộc GA-04 / Q-06 (Q-06 hỏi về đổi quyền) → khẳng định nhóm A theo chữ NR; chỉ đổi quyền / ngắt kết nối mới `Chờ Q-06`.
- (Hồng chốt 2026-12-02) Q-26…Q-39 đều không trọng yếu (ĐO & GHI, không `Chờ`). Q mới của đợt 3 dùng mã tạm
  `Q-P6-nn`; orchestrator gán số chính thức từ Q-40.
- (Hồng chốt 2026-12-08, review đợt 3) Q-40, Q-43 không trọng yếu; Q-41, Q-42 không trọng yếu cho thiết kế nhưng
  bắt buộc có trả lời trước sign-off. AC-89[4] ([TTN6_18]) giữ `Chờ Q-06`; AC-24 ([TTN6_28]) giữ `Chờ Q-03`;
  "không có trong DOM" ([TTN6_11], [42]) giữ nhóm A; HQ-10 khẳng định ở case A [TTN6_24], [72] giữ nhóm B.
- Mỗi phần một file `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG-P<n>.md`, mã `TTN<n>`.

## Quy ước bắt buộc
- ID `[TTN<n>_<NN>]` theo plan: đánh số liên tục trong file, nhóm A trước, nhóm B tiếp số sau nhóm A (viết A theo
  từng nhóm của plan rồi mới viết B). Mã nhóm plan ghi đầu cột Note: `Nhóm P1-QX · …`.
- Mỗi case trace đúng 1 BR/AC chính ở cột Trace BR (AC có nhánh ghi `AC-15[2]`); case không trace được → nhóm B,
  Trace ghi căn cứ (mục spec, HQ-n của intake, "QA bổ sung").
- Expected Result viết THEO BƯỚC (mỗi bước Steps có kết quả mong đợi đánh số khớp) — quy ước team 2026-10-15.
- Cột Error Code TRỐNG (spec không có mã lỗi). Round 1–3 theo rule skill (`Todo`), Date, Tester trống.
- "ĐO & GHI" chỉ ở nhóm B: Expected ghi rõ quan sát và ghi lại gì, không chấm Pass/Fail.
- Vế quy tắc có trong BR / bảng quy tắc của NR nhưng KHÔNG có AC riêng → **nhóm A**, Expected khẳng định đúng chữ NRTT,
  Trace ghi BR (Hồng chốt 2026-11-20 sau review đợt 1, MF-1 — thay quy ước cũ "xếp nhóm B"). Chỉ để nhóm B phần còn phụ
  thuộc Q hoặc chỉ đo được (thời gian, bố cục, hành vi NR không quy định).
- Mỗi case nhóm B có dòng "Nguồn:" và "Ưu tiên:" ở Note; case liệt kê trong bảng câu hỏi phải nhắc mã Q ở Note.
- Ca cần Dev giả lập / dữ liệu Zalo đặc biệt: viết đủ, Note ghi "Chặn thực thi: <lý do>".
- Precondition cụ thể: user Gopany nào (tổ hợp quyền), TK Zalo liên kết nào (Z1/Z2/Z3), người được xem nào và trạng
  thái (bạn bè / người lạ / lời mời, riêng tư), hội thoại cá nhân đã có / chưa / gán cho ai, nhóm nào (theo ký hiệu dữ
  liệu của plan). Data ghi giá trị cụ thể, không ghi "dữ liệu hợp lệ".
- Không phát minh requirement; không tự chọn cách hiểu cho điểm còn mở. Câu hỏi mới → mã tạm `Q-P<n>-nn`
  (orchestrator gán số chính thức từ Q-26), không tự đánh số chính thức.
- Số case theo plan là định hướng, không phải chỉ tiêu: đủ Positive / Edge / Negative theo kỹ thuật thiết kế, không độn.
- Cuối file: (1) bảng đếm theo nhóm (tổng · A · B · `Chờ` theo Q · ĐO & GHI · chặn thực thi), (2) ma trận
  BR / AC / TOAST → case của phần mình, (3) dữ liệu test cần, (4) câu hỏi mới (mã tạm, nguyên văn), (5) điểm tự quyết /
  còn ngờ — theo các mục của template.

## Tự kiểm trước khi trả về
Checklist tự kiểm của skill `qa-test-case-writing`; đếm số case bằng script trên dòng ID thật; không trùng ID, mọi dòng
đủ 15 ô, không Trace / Expected trống, Expected đánh số khớp Steps, nhóm A không có ĐO & GHI, nhóm B toàn ĐO & GHI.

## Trả về
Đường dẫn file; bảng đếm theo nhóm (đếm thật); `Chờ` theo Q; câu hỏi mới (mã tạm, nguyên văn); điểm tự quyết / còn ngờ;
điều chưa kiểm được; skill đã nạp, file đã đọc.
