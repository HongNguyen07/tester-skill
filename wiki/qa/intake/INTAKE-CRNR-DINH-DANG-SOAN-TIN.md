# INTAKE — CRNR-DINH-DANG-SOAN-TIN (Z08, mã case DDST)

> Phase 1 /qa-orchestrator · run 17/12/2026 · brief: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`
> Nguồn: `tailieu/outline-2026-12-17/[CR-NR] [Zalo Chat] Bổ sung công cụ định dạng và mở rộng khu vực soạn tin.md` (145 dòng, v1.0.1 cập nhật 14/12, tải 17/12; tiền tố trích `ZDD:`)
> Không có FEAT spine (`.project-config.yml` không tồn tại) → id kebab, mã case 4 chữ, không tick FEAT §4.4.

## 1. Kết luận

```yaml
status: ok
featureId: CRNR-DINH-DANG-SOAN-TIN
lane: normal
flags: [regression-scope, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error phủ đủ AC (+ quan sát exploratory và a11y bàn phím cho phần phím tắt/trạng thái nút)"
recommendedTestTypes: [acceptance, system, regression, exploratory, a11y]
suggestedSkills: [qa-test-design, qa-test-types, qa-defect, qa-exit-criteria]
automation: bỏ qua (chưa cấu hình)
```

**Lý do chọn lane:** 2 flag (không hard gate) → normal.
- `regression-scope`: sửa trình soạn tin của Zalo Chat (luồng chính đã ship); NR-01/NR-02 + CR-01 chạm cả công cụ cũ (In đậm, In nghiêng, Gạch chân, bullet, đánh số, Màu chữ, Bỏ màu, Enter / Shift+Enter) — doc yêu cầu "giữ nguyên".
- `flaky-risk`: kết quả phụ thuộc caret/vùng bôi đen/vị trí cuộn sau khi đổi trạng thái giao diện, resize cửa sổ, và cơ chế gom bước hoàn tác "theo trình soạn thảo" (BR-13) → case dễ chập chờn, cần quan sát bằng mắt + đo chiều cao.
- Không `data-integrity` (không tiền/tồn/số dư/migration; bản nháp là text của user), không `security-test`, không `cross-service-e2e` (doc chỉ nói UI soạn tin; phần tin gửi đi mang định dạng mới KHÔNG có trong doc → Q-01), không `multi-tenant-isolation`.
- `no-ac-source`: KHÔNG — doc có 25 AC Given/When/Then testable. Không có flag contradiction (doc không tự nhận lane).
- Biên: nếu BA trả lời Q-01 theo hướng "định dạng mới phải đi tới Zalo/hội thoại đúng" thì có thể thêm `cross-service-e2e` (hard gate) → hỏi lại lane. Hiện tại lane giữ normal.

## 2. AC/BR dùng được — ánh xạ mã ↔ dòng nguồn

Doc đã đánh mã sẵn (NR-01…NR-07, CR-01, BR-01…BR-15, AC-01…AC-25) → KHÔNG gán mã mới; dùng đúng mã doc. Lưu ý thứ tự trong doc: BR-15 nằm ngay sau BR-01 (dòng 84). Số liệu: **15 BR · 25 AC · 7 NR · 1 CR**. Phạm vi: Zalo Chat web desktop, hội thoại cá nhân + nhóm (ZDD:31).

| Mã | Nội dung ngắn | Dòng |
|---|---|---|
| NR-01 | Nút Mở rộng/Thu gọn trên thanh định dạng, ~2/3 chiều cao | 70 |
| NR-02 | Phím tắt Ctrl+Shift+X như icon A; hiện lại → thu gọn | 71 |
| NR-03 | Gạch ngang chữ (bôi đen / con trỏ) | 72 |
| NR-04 | Cỡ chữ (popover 4 lựa chọn, v1.0.1: 20/18/15/13) | 73 |
| NR-05 | Xóa tất cả định dạng | 74 |
| NR-06 | Tăng/Xóa thụt lề (16 px/mức, tối đa 5) | 75 |
| NR-07 | Hoàn tác / Làm lại | 76 |
| CR-01 | Tooltip tiếng Việt cho 6 icon cũ | 77 |
| BR-01 | Mở rộng / Thu gọn | 83 |
| BR-15 | Bố cục khi mở rộng/thu gọn/resize; không chồng lấp; cuộn trong vùng nhập | 84 |
| BR-02 | Hiện/ẩn thanh định dạng (icon A) | 85 |
| BR-03 | Phạm vi phím tắt (vùng nhập, thanh định dạng; không trong ô tìm kiếm/popup) | 86 |
| BR-04 | Rời hội thoại → mở rộng bị reset, thanh vẫn hiện, giữ nháp+định dạng | 87 |
| BR-05 | Giữ vị trí chèn/vùng bôi đen khi đổi trạng thái | 88 |
| BR-06 | Gạch ngang chữ (bật/bỏ, con trỏ) | 89 |
| BR-07 | Cỡ chữ: tên hiển thị, giá trị áp dụng, phạm vi | 90 |
| BR-08 | Xóa tất cả định dạng: phạm vi, danh sách/thụt lề, trả cỡ+màu về mặc định | 91 |
| BR-09 | Phạm vi thao tác thụt lề (con trỏ/bôi đen, từng đoạn thường) | 92 |
| BR-10 | Tăng thụt lề: 16 px/lần, mức 0–5 (0/16/32/48/64/80 px), mức 5 giữ nguyên | 93 |
| BR-11 | Xóa thụt lề: một lần về mức 0 | 94 |
| BR-12 | Trạng thái enable/disable hai nút thụt lề | 95 |
| BR-13 | Đơn vị chỉnh sửa (1 công cụ = 1 bước; 1 lần dán = 1 bước; hiện/ẩn/mở rộng/thu gọn ngoài lịch sử) | 96 |
| BR-14 | Hoàn tác/Làm lại; sửa mới sau hoàn tác → mất làm lại; nút disable khi hết bước | 97 |
| Bảng §7 | Mức thụt lề 0–5 → Tăng/Xóa (nguồn kỳ vọng của BR-10/11) | 103–110 |
| AC-01 … AC-25 | AC-nn ở dòng 115 + nn (AC-01 = 116 … AC-25 = 140) | 116–140 |
| Definition §4 | 16 tooltip (nguồn AC-07) | 47–64 |
| In/Out scope | In: 33–36 · Out: 40–41 (không Create link; không danh sách lồng nhau bằng thụt lề) | 31–41 |
| Change log v1.0.1 | Cỡ chữ 27/24/20/17 → 20/18/15/13 | 146 |

Quy tắc đọc: nội dung gạch ngang (`~~27 pt~~`, `~~20 pt~~`…) = bản cũ, KHÔNG viết case. Chỉ dùng giá trị v1.0.1: Rất lớn 20 · Lớn 18 · Trung bình 15 (mặc định) · Nhỏ 13. Out of scope (ZDD:40–41) không viết case.

**Quy tắc có trong BR nhưng không có AC riêng → nhóm A (Trace ghi BR):** BR-03 (phím tắt trong thanh định dạng), BR-04 (thanh vẫn hiện khi quay lại — AC-04 có), BR-07 (popover chỉ hiển thị tên, không hiển thị giá trị pt; thứ tự 4 lựa chọn), BR-09, BR-10 (bảng mức đầy đủ 0→5), BR-11 (một lần bấm), BR-12 (ma trận enable/disable: một đoạn mức 0/1–4/5; nhiều đoạn; chỉ danh sách), BR-13 (mỗi lần dán = 1 bước; một công cụ trên nhiều đoạn = 1 bước), BR-14 (nút disable khi hết bước), NR-05 (không bôi đen = toàn bộ; chữ ngoài vùng chọn giữ nguyên kể cả cùng đoạn), CR-01 (6 tooltip đổi).

## 3. Câu hỏi cho BA (Q) — 12 câu, 1 chặn cục bộ, 0 chặn toàn cục

Không câu nào chặn toàn cục → không đánh "Chờ" hàng loạt; dùng GA bên dưới cho phần còn lại.

| Q | Câu hỏi | Chặn? | Ảnh hưởng case |
|---|---|---|---|
| Q-01 | Tin có gạch ngang / cỡ chữ / thụt lề / xóa định dạng, khi **gửi đi**: hội thoại Gopany và Zalo (người nhận) hiển thị thế nào? Doc không nêu. Tài liệu cũ: G009 BR11 (`tailieu/G009 - Tính năng bổ sung Chat.md:240`) "Zalo render natively" chỉ 5 loại; G009:424 (OOS04) và G005:542 (OOS08) nói màu chữ/cỡ chữ "Zalo không hỗ trợ". Gửi tin dài >2.000 ký tự bị tách (CR-004) thì định dạng/đoạn thụt lề xử lý ra sao? | **Chặn cục bộ** (nhóm case "gửi tin có định dạng") | Case gửi: Expected `Chờ Q-01`, Note "KHÔNG tính phủ". Có thể kéo thêm hard gate `cross-service-e2e` |
| Q-02 | Giá trị cỡ chữ (20/18/15/13) sau khi gạch bản cũ "pt" — đơn vị là px hay pt? Doc ghi số trần. | Không | GA-01 |
| Q-03 | Baseline "Enter xuống đoạn, Shift+Enter xuống dòng" (ZDD:36): trong vùng soạn, Enter có còn gửi tin không (Zalo Chat hiện giờ)? Gửi bằng cách nào khi thanh định dạng hiện/ẩn? | Không | GA-04 |
| Q-04 | Trạng thái mặc định của thanh định dạng khi mở hội thoại lần đầu / F5 / chuyển sang mục khác rồi quay lại? Ẩn/hiện lưu theo hội thoại hay toàn cục? Bản nháp còn sau F5/đóng tab? (BR-04 chỉ nói rời và quay lại hội thoại; mới có trường hợp thanh đang hiện.) Nếu rời hội thoại lúc thanh đang **ẩn** thì quay lại thế nào? | Không | GA-03 |
| Q-05 | Phím tắt Ctrl+Shift+X: Mac dùng Cmd+Shift+X? Trình duyệt chuẩn là gì? Có xung đột phím tắt trình duyệt/bộ gõ tiếng Việt (Firefox dùng Ctrl+Shift+X đổi hướng văn bản)? Có phân biệt Caps Lock không? | Không | GA-06 |
| Q-06 | "Bỏ màu" nằm ở đâu (trong popover Màu chữ?) và tooltip là gì? Bảng Definition (ZDD:47–64) và CR-01 (ZDD:77) không có tooltip "Bỏ màu" dù In scope nhắc (ZDD:36). | Không | GA-08 |
| Q-07 | Vùng chọn hỗn hợp: một phần đã gạch ngang, một phần chưa → click Gạch ngang là bật hay bỏ? Vùng chọn nhiều cỡ chữ → popover có đánh dấu cỡ hiện tại không? (BR-06/BR-07 chỉ mô tả "đã có" / "chưa có".) | Không | Case biên → nhóm B, Expected quan sát + ghi nhận, hoặc `Chờ Q-07` |
| Q-08 | Đang ở đoạn thụt lề, nhấn Enter: đoạn mới kế thừa mức thụt hay về mức 0? Con trỏ ở dòng/đoạn trống bấm Tăng thụt lề thì sao? | Không | Case `Chờ Q-08` |
| Q-09 | Hoàn tác/Làm lại: (a) còn lịch sử sau khi rời hội thoại và quay lại không? (b) sau khi gửi tin, Hoàn tác có khôi phục nội dung vừa gửi không? (c) có hỗ trợ Ctrl+Z / Ctrl+Y thay nút? (d) ngưỡng "gom bước khi gõ liên tục" (BR-13: "theo cơ chế của trình soạn thảo") là gì? | Không | GA-05; case liên quan `Chờ Q-09` |
| Q-10 | "Xóa tất cả định dạng" có tác động @mention, link tự nhận, emoji, thumbnail ảnh/file đính kèm trong vùng soạn không? | Không | Case `Chờ Q-10` |
| Q-11 | Khi vùng soạn có thêm thành phần (vùng trả lời, thumbnail ảnh đính kèm — Z03, file): "2/3 chiều cao khu vực hội thoại" tính gồm cả chúng không? Cửa sổ rất thấp: có chiều cao tối thiểu cho vùng tin nhắn / nút Mở rộng có ẩn/disable không? "Khu vực hội thoại" gồm header hội thoại không? | Không | GA-02; biên → nhóm B |
| Q-12 | Khi vùng soạn bị disable (tài khoản rời nhóm/ngắt kết nối/quyền gửi "chỉ trưởng và phó nhóm") thì thanh định dạng, icon A, Ctrl+Shift+X, Mở rộng hoạt động thế nào? | Không | Case `Chờ Q-12` (ít, chỉ xác nhận) |

## 4. Giả định đề xuất (GA)

| GA | Giả định | Gắn Q |
|---|---|---|
| GA-01 | Cỡ chữ đo bằng computed `font-size` đơn vị **px** (20/18/15/13); nếu BA nói pt thì đổi số kỳ vọng. | Q-02 |
| GA-02 | "Khoảng 2/3" = tỷ lệ chiều cao vùng soạn / khu vực hội thoại trong khoảng 0,62–0,72 (±5 điểm % quanh 2/3), đo ở cửa sổ ≥ 900 px cao, không có vùng trả lời/ảnh đính kèm. | Q-11 |
| GA-03 | Case đặt trạng thái thanh định dạng ở Precondition một cách chủ động (hiện/ẩn); KHÔNG kiểm trạng thái mặc định ban đầu hay trạng thái sau F5. | Q-04 |
| GA-04 | Enter = xuống đoạn mới (không gửi) trong vùng soạn khi test định dạng, đúng chữ ZDD:36; gửi bằng nút Gửi. | Q-03 |
| GA-05 | Hoàn tác/Làm lại kiểm qua nút. Bước xác định: một lần áp dụng công cụ, một lần dán. Gõ liên tục chỉ xác nhận "Hoàn tác lùi được", không khẳng định số bước. | Q-09 |
| GA-06 | Môi trường chuẩn: Chrome (hoặc Edge) desktop Windows/Linux, phím Ctrl; Firefox/Mac không tính phủ. | Q-05 |
| GA-07 | Mức thụt lề đo bằng DevTools (computed padding/margin-left của đoạn so với đoạn mức 0 cùng vùng soạn) → 16/32/48/64/80 px; đoạn nhiều dòng tạo bằng Shift+Enter. | — |
| GA-08 | "Bỏ màu" chỉ kiểm ở nhóm regression "giữ nguyên"; không viết case tooltip Bỏ màu. | Q-06 |

## 5. Ảnh hưởng chéo (rà `tailieu/` + `wiki/qa/test-cases/`, trừ danh sách cấm)

| # | Phát hiện | Bằng chứng (file:dòng) | Tác động |
|---|---|---|---|
| X-1 | **Lật logic cũ — bộ định dạng.** G009 nói toolbar chỉ hiện **khi bôi đen** (floating), gồm 5 nút Bold/Italic/Underline/Bullet/**Block quote** (không có đánh số, màu chữ, cỡ chữ). Doc mới mô tả thanh định dạng **cố định** bật/tắt bằng icon A, có Danh sách đánh số + Màu chữ + Bỏ màu + 8 công cụ mới, không nhắc Block quote. | `tailieu/G009 - Tính năng bổ sung Chat.md:151`, `:240` (BR11), `:324`, `:391`; OOS "màu chữ, cỡ chữ… Zalo không hỗ trợ" `:424` | Hành vi "hiện tại" mà doc bảo giữ nguyên **không có spec trong tailieu** (thiếu = chưa cập nhật, không phải thiếu file). Case regression chỉ khẳng định "không đổi so với trước/ như hiện tại"; Block quote có còn hay không → hỏi thêm BA ở Q-01/Q-06 nếu Hồng muốn. Báo Hồng. **Cách lấy baseline (đồng bộ từ file case 17/12, [DDST_085]–[DDST_087]):** ảnh baseline chụp trên **build trước CR**; không có build trước CR thì lấy **xác nhận BA** và coi kết quả cụ thể ở Expected là tiêu chí pass. |
| X-2 | G005 (Tin nhắn mẫu) có bộ 5 định dạng riêng (có đánh số, không Block quote) và OOS08 "màu chữ, cỡ chữ… Zalo không render". Doc Z08 chỉ áp dụng khu vực soạn tin hội thoại, không nói mẫu tin nhắn. | `tailieu/G005 - Tin nhắn mẫu.md:32`, `:366`, `:478`, `:542` | Không viết case cho Tin nhắn mẫu; ghi nhận rủi ro chưa đồng bộ (cùng "Q-01"). |
| X-3 | Tin gửi có định dạng: Zalo render natively chỉ 5 loại; doc không nói gạch ngang/cỡ/thụt lề đi đâu. Tin ghim/quote strip định dạng → plain text. | `G009:233` (BR05 quote plain text), `tailieu/G014 - Ghim tin nhắn (2).md:516`, `:601` | Chặn cục bộ Q-01. Không có case hiện hữu bị ảnh hưởng trong `wiki/qa/test-cases` (grep "toolbar/định dạng văn bản" ở CR-004, CR-CUM-ANH, G023 không khớp). |
| X-4 | Tách tin dài 2.000 ký tự (CR-004): cắt tại xuống dòng/khoảng trắng — chưa tính đoạn thụt lề/danh sách/định dạng. Ô soạn tin: không counter, không chặn gõ. | `tailieu/G003 - Chat.md:84`, `:298` (BR03b); `wiki/qa/test-cases/CR-004.md:108–115` (BR-5 ô soạn tin) | Case CR-004 không bị đổi; thêm rủi ro với tin dài có định dạng → Q-01. Dùng nội dung dài khi test AC-05/AC-20 nhưng **không vượt** 2.000 ký tự để tránh nhiễu tách tin. |
| X-5 | Z03 dán ảnh: thumbnail ảnh nằm trong khu vực soạn tin, mô tả mỗi ảnh có @mention, tối đa 2000 bytes → có tương tác chiều cao vùng soạn/Mở rộng, Ctrl+V trong vùng soạn. | `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Điều chỉnh hành vi dán ảnh trực tiếp tại khu vực soạn tin.md:17`, `:23`, `:45`, `:70`, `:85` | Q-11; không viết case chéo (nằm ở feature DAAN). Báo để planner của Z03 biết. |
| X-6 | Z01 responsive và Z04 không gian hiển thị đều nói khu vực soạn tin phải "không chen lấn, che khuất, đẩy ra ngoài" khi resize; Z04 ẩn top bar/right sidebar làm đổi chiều cao khu vực hội thoại (cơ sở "2/3"). | `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Tối ưu responsive giao diện hội thoại.md:94`, `:120` (BR-16); `…Tối ưu không gian hiển thị giao diện Zalo Chat.md:71`; bản cũ `tailieu/[CR] [Zalo Chat] Tối ưu không gian hiển thị giao diện Zalo Chat (1).md:81–82`, `:97`, `:105` | BR-15/AC-24 trùng tinh thần BR-16 Z01 nhưng thêm trạng thái mở rộng; case resize của Z08 chỉ kiểm vùng soạn đã mở rộng, tránh lặp case Z01. |
| X-7 | Vùng soạn tin bị disable ở nhiều tình huống (rời nhóm, ngắt kết nối, quyền gửi phó nhóm). | `tailieu/[NR] [Zalo Chat] Bổ sung xem thông tin tài khoản Zalo, nhóm chung và thông tin nhóm tại hội thoại.md:55`, `:141`, `:157`, `:623`; `…bổ sung vai trò phó nhóm.md:257` (AC-10, outline) | Q-12; không viết case chéo ngoài 1–2 case xác nhận nếu BA trả lời. |
| X-8 | Phím tắt Ctrl+Shift+X chưa được dùng ở tài liệu nào khác trong repo. Ctrl+Shift+R chỉ xuất hiện ở ghi chú tải lại trang cứng. | grep toàn repo `*.md` → chỉ file nguồn; `tailieu/G036 - Giao diện khung hội thoại.md:366` | Không xung đột trong spec; rủi ro xung đột trình duyệt → Q-05/GA-06. |
| X-9 | Không có case wiki hiện hữu bị Z08 lật (đã grep "thanh định dạng", "vùng soạn", "Ctrl+Shift" trong `wiki/qa/test-cases`; các khớp ở NR-THONG-TIN-TK-NHOM-CHUNG, CR-CUM-ANH, ADM-003… chỉ là "vùng soạn tin bị disable"/"khu vực soạn tin" cho luồng khác). | `wiki/qa/test-cases/CR-CUM-ANH.md:517` (AC-05 cụm gửi từ khu vực soạn tin) | Không cập nhật case cũ. |

## 6. Test depth & loại test

| Loại | Áp dụng | Ghi chú |
|---|---|---|
| acceptance | Có | Phủ 25 AC + 15 BR + NR/CR |
| system | Có | Stateful: thanh định dạng ↔ mở rộng ↔ bản nháp ↔ lịch sử hoàn tác ↔ rời hội thoại |
| regression | Có | Công cụ cũ + Enter/Shift+Enter "giữ nguyên"; tooltip cũ đổi sang tiếng Việt |
| exploratory | Có (flaky-risk) | Charter ngắn: vùng chọn xuyên danh sách/đoạn thụt lề/mục hỗn hợp; chuỗi thao tác đan xen undo/redo + đổi trạng thái giao diện |
| a11y | Mức nhẹ | Phím tắt, tooltip, trạng thái disabled của nút; không có yêu cầu a11y riêng trong doc → không viết case theo chuẩn WCAG |
| e2e / perf-smoke | Không | Doc không có luồng xuyên service; không có ngưỡng hiệu năng |
| Dev giữ | Unit/integration trình soạn thảo | QA không lặp |

## 7. Ước lượng case & chia part

Ước ≈ **115 case** (khoảng 100–130), nhóm A là chủ đạo; tách 3 part (trần ~55/part, mục tiêu ~38–40 để buffer):

| Part | Nhóm | Ước |
|---|---|---|
| P1 | Mở rộng/Thu gọn (BR-01, BR-15, AC-01, AC-24) · icon A + Ctrl+Shift+X (BR-02/03, AC-02/03/19) · chuyển hội thoại (BR-04, AC-04) · giữ vị trí/vùng bôi đen (BR-05, AC-05/06/20/25) | ~40 |
| P2 | Tooltip (CR-01, AC-07) · Gạch ngang (BR-06, AC-08) · Cỡ chữ (BR-07, AC-09/22/23) · Xóa tất cả định dạng (BR-08, AC-10/11/16) | ~38 |
| P3 | Thụt lề (BR-09–12, AC-12/13/17, bảng §7) · Hoàn tác/Làm lại (BR-13/14, AC-14/15/18/21) · Regression "giữ nguyên" · case `Chờ Q` | ~37 |

Dự kiến ~12–15 case `Chờ Q-nn` (Q-01 gửi tin, Q-08, Q-09, Q-10, Q-12) — KHÔNG tính phủ.

**Thực tế (đồng bộ 17/12):** **120 case = A 89 (`[DDST_001]`–`[DDST_089]`) + B 31 (`[DDST_090]`–`[DDST_120]`); 21 case `Chờ Q-nn`, đều nhóm B** (Q-01, Q-04, Q-07…Q-12, Q-13…Q-17); không case nhóm A nào Chờ. Lane normal, status `ok` (không có trạng thái pending cần đổi).

## 8. Điểm Hồng cần biết

1. Lane **normal** (2 flag, 0 hard gate) → không dừng xin xác nhận scope; nhưng Q-01 (tin gửi đi mang định dạng mới) có thể nâng thành cross-service-e2e nếu BA xác nhận.
2. Doc bảo "giữ nguyên" nhiều công cụ cũ nhưng tailieu **không có spec baseline** (G009 mô tả toolbar nổi khi bôi đen, 5 nút khác) → regression chỉ khẳng định "như hiện tại".
3. Thiếu tooltip "Bỏ màu" trong Definition/CR-01 (Q-06).
4. Doc ghi mở rộng "khoảng 2/3" không có dung sai; đơn vị cỡ chữ bỏ "pt" mà không nói px (Q-02).
5. Nguồn có 2 heading "## 8" (Acceptance Criteria và Change Log) — chỉ lỗi trình bày.

## 9. Q bổ sung từ Phase 3 (17/12)

> Phát sinh khi viết test case (3 part), gán mã chính thức ở bước gộp. Case liên quan theo ID của file gộp `wiki/qa/test-cases/CRNR-DINH-DANG-SOAN-TIN.md` (bảng ID part → ID gộp: `wiki/qa/test-cases/_parts-CRNR-DINH-DANG-SOAN-TIN/ID-MAP.md`). Cả 5 Q **không chặn** toàn cục; mỗi Q chặn cục bộ 1 case nhóm B (`Chờ Q-nn`, KHÔNG tính phủ); chưa có GA mới.

| Q | Mã tạm | Mức | Câu hỏi | Dòng | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-13 | Q-P1-01 | Không chặn | "Popup khác" ở BR-03 / AC-03[2] gồm những popup nào? Khi popover Màu chữ / Cỡ chữ của chính thanh định dạng đang mở, Ctrl+Shift+X có hiệu lực không? | 86, 118 | [DDST_096] (nhóm B, `Chờ Q-13`); AC-03[2] nhóm A dùng popup chọn emoji (SD-09) |
| Q-14 | Q-P1-02 | Không chặn | Đổi kích thước cửa sổ khi vùng soạn đang mở rộng (AC-24[2]): vùng soạn giữ tỷ lệ ~2/3 theo khu vực hội thoại mới hay giữ chiều cao cũ? | 84, 139 | [DDST_097] (nhóm B, `Chờ Q-14`); AC-24[2] nhóm A chỉ kiểm "điều chỉnh theo không gian, không chồng lấp" |
| Q-15 | Q-P2-01 | Không chặn | Con trỏ đang có trạng thái "chờ gõ tiếp" (đã bật Gạch ngang chữ / đã chọn cỡ, chưa gõ) mà bấm Xóa tất cả định dạng (không bôi đen): chữ gõ tiếp về Trung bình, không gạch ngang, hay giữ trạng thái đã bật? BR-08 chỉ nói "toàn bộ nội dung đang soạn" | 72–74, 91 | [DDST_107] (nhóm B, `Chờ Q-15`) |
| Q-16 | Q-P2-02 | Không chặn | Icon đang vô hiệu hóa (Hoàn tác, Làm lại, Tăng / Xóa thụt lề) khi hover có hiển thị tooltip không? AC-07 "hover lần lượt lên từng icon" không loại trừ nút vô hiệu hóa | 61–62, 97, 122 | [DDST_100] (nhóm B, `Chờ Q-16`); [DDST_120] bước 5 chỉ ghi nhận |
| Q-17 | Q-P3-01 | Không chặn | BR-12 chỉ nêu "nhiều đoạn văn thường" và "chỉ gồm mục danh sách". Phạm vi gồm cả đoạn thường và mục danh sách thì trạng thái hai nút tính theo các đoạn thường trong phạm vi (suy từ AC-13)? Cụ thể: một đoạn mức 5 + một mục danh sách → "Tăng thụt lề" vô hiệu hóa, "Xóa thụt lề" khả dụng? | 95, 128 | [DDST_118] (nhóm B, `Chờ Q-17`) |

---

17/12 đồng bộ metadata sau Phase 3/8: thêm số case thực tế ở §7 (120 case, Chờ 21 nhóm B); X-1 bổ sung cách lấy baseline theo [DDST_085]–[DDST_087]; mục §9 đối chiếu lại ID với file case chính (khớp, không đổi). Status giữ `ok` (lane normal).
