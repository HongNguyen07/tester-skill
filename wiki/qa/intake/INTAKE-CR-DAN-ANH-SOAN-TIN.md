---
featureId: CR-DAN-ANH-SOAN-TIN
caseCode: DAAN
title: "[CR] [Zalo Chat] Điều chỉnh hành vi dán ảnh trực tiếp tại khu vực soạn tin"
sourceDoc: "tailieu/outline-2026-12-17/[CR] [Zalo Chat] Điều chỉnh hành vi dán ảnh trực tiếp tại khu vực soạn tin.md (Outline NAYfIdgEh8, updatedAt 2026-10-26, tải 17/12/2026; Approved, Priority Medium, BA Nguyễn Thị Phương Thảo, requested by AVZ - khách hàng, ID N/A, Date 15/10/2026, 273 dòng, Change Log mới nhất v1.0.2 20/10/2026 tại ZDA:273)"
specDependencies: "tailieu/G003 - Chat.md (v1.11) · tailieu/G008 · tailieu/G009 (v1.12) · tailieu/G036 - Giao diện khung hội thoại.md (v1.0 Draft) · tailieu/CR-004 - Nâng mốc tách tin nhắn dài.md · tailieu/[CR] [Zalo Chat] Điều chỉnh hiển thị và thao tác với cụm ảnh v1.1.md · tailieu/outline-2026-12-17/ (Z08, Z13 — rà chéo)"
createdBy: QA
createdAt: 2026-12-17
updatedBy: QA
updatedAt: 2026-12-17
phase: 1 — intake & classification (CHƯA có plan / case)
status: high-risk-pending-confirmation
lane: high-risk
---

# INTAKE — CR-DAN-ANH-SOAN-TIN Dán ảnh trực tiếp tại khu vực soạn tin

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case.
> **Quy ước trích dẫn:** `ZDA:<dòng>` = dòng trong `tailieu/outline-2026-12-17/[CR] [Zalo Chat] Điều chỉnh hành vi dán ảnh trực tiếp tại khu vực soạn tin.md` (bản hiệu lực, nội dung từ dòng 3). `CRDA:` = bản cũ `… (3).md` v1.0.2 (chỉ để so delta; **số dòng lệch**: BR −4, AC −13 so với ZDA). `CRCA:` = `[CR] [Zalo Chat] Điều chỉnh hiển thị và thao tác với cụm ảnh v1.1.md`. `CUMA:` = `wiki/qa/test-cases/CR-CUM-ANH.md`. `ZDD:` `ZDL:` `ZPN:` `ZRP:` `ZKG:` = Z08 / Z13 / Z07 / Z01 / Z04 trong `tailieu/outline-2026-12-17/`. `G003:` `G036:` `CR004:` = file cùng mã trong `tailieu/`. Mã `BR-xx` / `AC-xx` / `CR-0x` không tiền tố là của ZDA.
> **Quy ước project đã áp dụng:** (1) Không có `wiki/features/FEAT-*.md`, không có `.project-config.yml` → config inline theo `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` §1 (wikiPath=`wiki`, discipline QA black-box, design-only, automation chưa cấu hình → Phase 4/5 bỏ qua); featureId = `CR-DAN-ANH-SOAN-TIN`, mã case = `DAAN`; không claim, không tick FEAT §4.4. (2) Tài liệu Outline 17/12 là bản hiệu lực; các bản `(1)`, `(3)` chỉ để rà chéo. (3) Q chặn một nhóm case → case viết được, Expected ghi `Chờ Q-nn`, Note "KHÔNG tính phủ"; Q chặn toàn cục → giả định minh bạch GA-nn (§9), không `Chờ` hàng loạt. (4) Tài liệu **đã tự đánh mã** BR-01…BR-22, AC-01…AC-46, CR-01/02 → **không gán mã mới**, planner/writer dùng đúng mã của tài liệu (bảng ánh xạ mã ↔ dòng ở §2). (5) Danh sách CẤM đọc của brief §5 đã tuân thủ (không đọc `G032.md`, `_backup/`…).

## 1. Nguồn và AC-source (B1)

- **AC-source = ZDA**: §5.1 Change Details CR-01/02 (ZDA:70-71), §5.2 BR-01…BR-22 (ZDA:78-99), §5.3 bảng gửi thông thường 10 hàng (ZDA:106-117), §5.4 bảng gửi khi reply 4 hàng + 2 đoạn chú (ZDA:124-134), §6 UI 6.1–6.6 (ZDA:144-209), §7 AC-01…AC-46 dạng Given/When/Then (ZDA:216-261), §8 Data Migration (ZDA:266). Đủ để suy ra kỳ vọng. **Không `blocked-no-ac`.**
- Phiếu: Status **Approved**, Priority Medium, Date 15/10/2026, ID **N/A**, header **không ghi version**; Change Log mới nhất **v1.0.2 20/10/2026** (ZDA:272-273). Outline `updatedAt` = **26/10/2026** nhưng Change Log không có dòng ngày 26/10 → xem Đ-01. Có link Figma node 35-2 (ZDA:9, :138) — **chưa mở được** (GA-08).
- **Phạm vi (ZDA:45-50):** desktop; hội thoại cá nhân + nhóm mà user **có quyền gửi tin**; dán ảnh Ctrl+V vào khu vực soạn tin (thumbnail, không popup Gửi Media); quản lý ảnh đính kèm + mô tả riêng từng ảnh; gửi ảnh cùng nội dung soạn / @mention / khi đang trả lời; điều chỉnh hiển thị một ảnh, nhiều ảnh, mô tả sau gửi.
- **Giữ nguyên (ZDA:54):** phân quyền, điều kiện gửi tin, định dạng và dung lượng **từng** ảnh, trạng thái gửi, mở trình xem ảnh, thao tác với ảnh đã gửi (đã bỏ chữ "tổng" so với câu gạch ở ZDA:52).
- **Ngoài phạm vi (ZDA:58-62):** luồng icon Gửi ảnh (vẫn popup Gửi Media); dán video / âm thanh / tệp / kéo thả; chỉnh sửa ảnh nguồn; đổi thứ tự ảnh bằng kéo thumbnail (AC-20 chỉ kiểm "không đổi"); lưu bản nháp ảnh qua tải lại trang / đóng trình duyệt / thiết bị khác. §8 (ZDA:266): không chuyển đổi dữ liệu, không đổi ảnh/mô tả đã gửi trước triển khai.
- **Nền tảng:** chỉ nêu "desktop" + "Ctrl+V" (ZDA:45, :47) → GA-01.

### 1.1 Delta ZDA (Outline 17/12, updatedAt 26/10) ↔ bản cũ `(3)` v1.0.2

Đọc đối chiếu hai bản (không diff máy): **không phát hiện khác biệt nội dung** ở Current Situation, Expectation, Scope, CR-01/02, BR-01…22 (kể cả các đoạn gạch ngang), §5.3, §5.4, UI 6.1–6.6, AC-01…46, §8, Change Log. Khác biệt chỉ là định dạng Markdown (bỏ dòng `&nbsp;`, escape ký tự) và dòng comment nguồn. Hệ quả:

- **Không câu hỏi nào của `cau-hoi-gui-BA.md` (gửi 21/10) được bản mới trả lời** — cột "BA trả lời" trong file đó cũng trống. Q-01 cũ (giới hạn số ảnh) đã đóng từ v1.0.1 và vẫn đóng.
- Chỉ có **một tài liệu khác** trả lời gián tiếp một phần Q cũ: CR cụm ảnh v1.1 (CRCA:44, :54) — xem §8 Q-01 và Đ-03.
- Tài liệu **đã gạch** (không viết case): tổng dung lượng 25 MB (BR-01 vế cuối, BR-03, BR-16 vế "tính lại tổng dung lượng", AC-25…28, AC-45 vế "tổng dung lượng"), "1.580 bytes" (BR-08, §6.2, AC-09). Hiệu lực: tối đa **25 ảnh**, mô tả **2000 bytes**.

## 2. Trục truy vết (mã có sẵn trong tài liệu)

### 2.1 Business Rule (trục chính) — 22 BR

| BR | Hạng mục | Nội dung rút gọn (bản hiện hành) | Dòng |
|---|---|---|---|
| BR-01 | Dán ảnh trực tiếp | Ctrl+V ở ô soạn → vào khu vực ảnh đính kèm, không popup Gửi Media, chưa gửi; dán tiếp thêm vào **cuối**, không thay; giữ thứ tự sau khi xóa; **tối đa 25 ảnh** | ZDA:78 |
| BR-02 | Giữ nội dung đang soạn | Dán ảnh không thay nội dung; mở modal / lưu mô tả / hủy / xóa ảnh không mất nội dung + @mention; không tự hủy trạng thái reply, không tự gửi | ZDA:79 |
| BR-03 | Số lượng ảnh mỗi lần gửi | Tối đa 25 ảnh, tính trên toàn danh sách (không theo từng lần dán); ảnh thứ 26 → chặn thêm + thông báo giữa màn hình **"Bạn chỉ nên gửi tối đa 25 ảnh/ lần"**; giữ ảnh / mô tả / nội dung; xóa bớt rồi thêm; **khi gửi kiểm ≤25 trước khi gửi nội dung và ảnh** | ZDA:80 |
| BR-04 | Mô tả riêng từng ảnh | Mỗi ảnh một mô tả tùy chọn; sửa ảnh này không đổi ảnh khác; không tự sao chép ô soạn vào mô tả | ZDA:81 |
| BR-05 | Mở Modal Nhập mô tả | Icon chỉnh sửa hoặc click thumbnail → modal đúng ảnh; ảnh có mô tả → hiện nội dung đã lưu; icon Xóa chỉ xóa, không mở modal | ZDA:82 |
| BR-06 | Chuyển ảnh trong modal | Chọn thumbnail hoặc nút chuyển ảnh; giữ tạm nội dung vừa chỉnh từng ảnh trong lần mở; quay lại đúng nội dung, không gán sang ảnh khác | ZDA:83 |
| BR-07 | Nhập mô tả | Không @mention (`@` là chữ thường); Enter xuống dòng, không gửi; chỉ khoảng trắng / xuống dòng = trống | ZDA:84 |
| BR-08 | Độ dài mô tả | **2000 bytes** cả khoảng trắng + xuống dòng; đủ thì không nhập thêm; dán dài chỉ nhận phần còn lại; áp dụng riêng từng ảnh | ZDA:85 |
| BR-09 | Lưu và gỡ mô tả | Lưu = lưu mọi thay đổi các ảnh đã chỉnh trong lần mở, đóng modal, cập nhật thumbnail; xóa hết rồi Lưu = gỡ; Lưu không gửi ảnh | ZDA:86 |
| BR-10 | Mô tả trên thumbnail | ≤8 ký tự hiện đủ; >8 → 8 ký tự đầu + "…"; chỉ rút gọn hiển thị | ZDA:87 |
| BR-11 | Đóng modal không popup | Hủy / đóng / Esc / vùng tối **không** popup khi không còn nội dung mới/chỉnh chưa lưu ở **bất kỳ** ảnh nào (chưa nhập, nhập rồi xóa, về đúng giá trị đã lưu); chỉnh sửa chưa lưu không áp dụng; xóa mô tả cũ chưa Lưu rồi đóng → giữ mô tả cũ | ZDA:88 |
| BR-12 | Popup Huỷ mô tả | ≥1 ảnh còn nội dung mới/chỉnh **không trống chưa lưu** → Hủy / đóng / Esc / vùng tối mở popup; chưa đóng modal; chỉ xóa hết mà ảnh khác không còn nội dung mới → không popup | ZDA:89 |
| BR-13 | Xác nhận Huỷ mô tả | Đóng popup + modal, bỏ chỉnh sửa **của tất cả ảnh** trong lần mở; giữ mô tả đã lưu, ảnh, nội dung, @mention, trạng thái reply; không gửi | ZDA:90 |
| BR-14 | Quay lại chỉnh sửa | Quay lại / icon Đóng / Esc tại popup → chỉ đóng popup, giữ nội dung đang chỉnh | ZDA:91 |
| BR-15 | Vùng tối và lớp tương tác | Click trường nhập / thumbnail / nút chuyển ảnh / nút thao tác không tính là vùng tối; popup mở → chỉ popup nhận tương tác, không truyền xuống modal / hội thoại | ZDA:92 |
| BR-16 | Xóa một ảnh | Xóa đúng ảnh + mô tả; giữ ảnh còn lại đúng mô tả / thứ tự / nội dung / reply; cập nhật số lượng để thêm trong giới hạn 25 | ZDA:93 |
| BR-17 | Xóa tất cả ảnh | Xóa toàn bộ ảnh + mô tả, ẩn khu vực; giữ nội dung / @mention / reply; không còn ảnh + ô soạn trống → không gửi tin rỗng | ZDA:94 |
| BR-18 | Bản nháp theo hội thoại | Ảnh + mô tả **đã lưu** thuộc đúng hội thoại và **tài khoản Zalo**; chuyển hội thoại không mang sang; quay lại **trong cùng phiên** vẫn thấy | ZDA:95 |
| BR-19 | Soạn tin và @mention | Nhập + chọn @mention như hiện tại; gửi giữ đúng thành viên + chức năng mention, **không nhân bản theo số ảnh**; mention đã chọn (kể cả tự động khi reply) tính là nội dung | ZDA:96 |
| BR-20 | Gửi thông thường | 1 ảnh không mô tả → nội dung đi cùng ảnh; 1 ảnh có mô tả → nội dung là tin riêng trước ảnh; nhiều ảnh → nội dung là tin riêng trước cụm; ô soạn trống → chỉ ảnh / mô tả | ZDA:97 (+ §5.3 ZDA:106-117) |
| BR-21 | Gửi khi đang trả lời | Có nội dung → tin trả lời (trích dẫn + nội dung) **trước** ảnh/cụm, kể cả 1 ảnh không mô tả; nhóm chỉ còn mention tự động → vẫn gửi tin trả lời có mention; ô soạn trống → chỉ ảnh/cụm, không tin trả lời rỗng; trích dẫn không gắn vào ảnh; mô tả không thay nội dung trả lời | ZDA:98 (+ §5.4 ZDA:124-134) |
| BR-22 | Thứ tự và gửi lại | Nội dung trước ảnh/cụm; nội dung dài tự tách; trạng thái gửi + gửi lại kế thừa hiện tại; thử lại phần lỗi không gửi lại phần đã thành công, không sai mô tả | ZDA:99 |

### 2.2 Acceptance Criteria → BR (46 AC)

| AC | Kịch bản | Dòng | BR / mục | Q liên quan |
|---|---|---|---|---|
| AC-01 | Dán một ảnh | ZDA:216 | BR-01, CR-01 | Q-09 |
| AC-02 | Dán tiếp nhiều ảnh, A giữ mô tả | ZDA:217 | BR-01, BR-04 | Q-09 |
| AC-03 | Giữ nội dung khi chuẩn bị ảnh (reply + mention) | ZDA:218 | BR-02, BR-13 | — |
| AC-04 | Mở mô tả đúng ảnh [1] icon [2] thumbnail | ZDA:219 | BR-05 | — |
| AC-05 | Lưu mô tả mới | ZDA:220 | BR-09, BR-04 | — |
| AC-06 | Trạng thái nút Lưu [1] chưa nhập [2] đã nhập | ZDA:221 | §6.2 Lưu, BR-09 | — |
| AC-07 | Truncate 8 / 9 ký tự | ZDA:222 | BR-10, §6.4 | Q-14 |
| AC-08 | Chuyển ảnh A→B→A rồi Lưu | ZDA:223 | BR-06, BR-09 | Q-14 |
| AC-09 | Giới hạn 2000 bytes [1][2][3] | ZDA:224 | BR-08, §6.2 | Q-05 |
| AC-10 | Yêu cầu hủy khi còn chưa lưu [1][2][3] | ZDA:225 | BR-12 | Q-13 |
| AC-11 | Huỷ mô tả tại popup | ZDA:226 | BR-13 | — |
| AC-12 | Quay lại / Đóng / Esc tại popup | ZDA:227 | BR-14 | Q-13 |
| AC-13 | Đóng modal khi chưa nhập | ZDA:228 | BR-11 | Q-13 |
| AC-14 | Nhập rồi xóa hết [1][2] | ZDA:229 | BR-11, §6.2 Lưu | — |
| AC-15 | A còn nội dung, B trống → vẫn popup | ZDA:230 | BR-12, BR-06 | — |
| AC-16 | Gỡ mô tả đã lưu [1] Lưu [2] Hủy | ZDA:231 | BR-09, BR-11 | — |
| AC-17 | Mô tả chỉ khoảng trắng | ZDA:232 | BR-07, BR-11 | — |
| AC-18 | Enter và `@Lan` trong mô tả | ZDA:233 | BR-07 | — |
| AC-19 | Xóa từng ảnh | ZDA:234 | BR-16, BR-05 | — |
| AC-20 | Kéo thumbnail không đổi thứ tự | ZDA:235 | §4.2 (ZDA:61), BR-01 | — |
| AC-21 | Xóa tất cả (giữ nội dung + mention + reply) | ZDA:236 | BR-17 | — |
| AC-22 | Xóa ảnh cuối, ô soạn trống | ZDA:237 | BR-17 | Q-08 |
| AC-23 | Bản nháp thuộc đúng hội thoại | ZDA:238 | BR-18 | Q-11 |
| AC-24 | Dán văn bản | ZDA:239 | CR-01 (suy) | Q-09 |
| AC-25 | Gửi đúng 25 ảnh | ZDA:240 | BR-03, BR-01 | Q-02 |
| AC-26 | Dán ảnh thứ 26 → chặn + thông báo | ZDA:241 | BR-03 | Q-02, Q-14 |
| AC-27 | 25 ảnh + mô tả + nội dung, dán thêm → chặn | ZDA:242 | BR-03 | Q-14 |
| AC-28 | Xóa 1, dán 1 khác, gửi | ZDA:243 | BR-03, BR-16 | — |
| AC-29 | Ảnh sai định dạng / dung lượng từng ảnh | ZDA:244 | §4.1 Note (ZDA:54) | Q-03 |
| AC-30 | 1 ảnh, không mô tả, ô soạn trống | ZDA:245 | BR-20, §5.3 | Q-08 |
| AC-31 | 1 ảnh không mô tả + nội dung → cùng 1 tin | ZDA:246 | BR-20, BR-19 | Q-04 |
| AC-32 | 1 ảnh có mô tả, ô soạn trống | ZDA:247 | BR-20, §6.6 | — |
| AC-33 | 1 ảnh có mô tả + nội dung → tin riêng trước | ZDA:248 | BR-20 | — |
| AC-34 | Nhiều ảnh chưa mô tả [1] trống [2] có nội dung | ZDA:249 | BR-20, §6.5 | Q-01 |
| AC-35 | Nhiều ảnh, một số có mô tả [1][2] | ZDA:250 | BR-20, §6.5 | Q-01 |
| AC-36 | Nhiều ảnh, đều có mô tả [1][2] | ZDA:251 | BR-20, §6.5 | Q-01 |
| AC-37 | Mention khi gửi nhiều ảnh | ZDA:252 | BR-19, BR-20 | Q-01 |
| AC-38 | Reply có nội dung + ảnh | ZDA:253 | BR-21, §5.4 | Q-04 |
| AC-39 | Reply nhóm chỉ giữ mention tự động | ZDA:254 | BR-21, BR-19 | Q-07 |
| AC-40 | Reply cá nhân, ô soạn trống | ZDA:255 | BR-21 | — |
| AC-41 | Reply nhóm đã xóa mention + nội dung | ZDA:256 | BR-21 | Q-07 |
| AC-42 | Chủ động đóng vùng trả lời rồi Gửi | ZDA:257 | §5.4 đoạn cuối (ZDA:134), BR-20 | — |
| AC-43 | Gửi lại phần bị lỗi | ZDA:258 | BR-22 | Q-10 |
| AC-44 | Xem ảnh sau khi gửi | ZDA:259 | §6.5/6.6 "Ảnh đã gửi", §4.1 Note | — |
| AC-45 | Phím gửi tại ô soạn tin | ZDA:260 | BR-03 (kiểm ≤25 khi gửi), BR-20 | Q-15 |
| AC-46 | Chỉ popup Huỷ mô tả nhận tương tác [1][2] | ZDA:261 | BR-15, BR-14 | Q-13 |

**Độ phủ BR ← AC:** BR-01 (01, 02, 25) · BR-02 (03) · BR-03 (25–28, 45) · BR-04 (02, 05) · BR-05 (04, 19) · BR-06 (08, 15) · BR-07 (17, 18) · BR-08 (09) · BR-09 (05, 06, 08, 16) · BR-10 (07) · BR-11 (13, 14, 16, 17) · BR-12 (10, 15) · BR-13 (11) · BR-14 (12, 46) · BR-15 (46) · BR-16 (19, 28) · BR-17 (21, 22) · BR-18 (23) · BR-19 (31, 37, 39) · BR-20 (30–37, 42, 45) · BR-21 (38–41) · BR-22 (43). **22/22 BR có ≥1 AC.** BR mỏng AC (1 AC): BR-02, BR-13, BR-15, BR-18, BR-22.

### 2.3 Quy tắc có trong BR / §5 / §6 / §8 nhưng không có AC riêng → **nhóm A**, Trace ghi BR hoặc mục (theo quyết định 20/11 của Hồng)

- **§6.1 (ZDA:146-153):** khu vực ảnh đính kèm **ẩn** mặc định, hiện bên dưới ô soạn, **một hàng** thumbnail **cuộn ngang** khi vượt chiều rộng; `{n} ảnh` cập nhật sau mỗi lần thêm/xóa; icon chỉnh sửa / Xóa **ẩn, hiện khi hover**, vẫn hiện khi con trỏ trên icon; tooltip nguyên văn **Thêm mô tả** / **Chỉnh sửa mô tả** / **Xóa ảnh**; Xóa tất cả là text button.
- **§6.2 (ZDA:160-168):** tiêu đề **Nhập mô tả**; placeholder **Nhập mô tả cho ảnh**; thumbnail trong modal đánh dấu ảnh đang chọn; nút chuyển ảnh chỉ nhận thao tác khi có ảnh tương ứng; nút Lưu 5 trạng thái (disable khi chưa nhập; enable khi có nội dung; ảnh có mô tả cũ xóa hết vẫn Lưu được; Lưu áp cho toàn bộ thay đổi; chuyển sang ảnh chưa mô tả vẫn Lưu được thay đổi của ảnh khác).
- **§6.3 (ZDA:175-180):** popup Huỷ mô tả — tiêu đề **Huỷ mô tả**, nội dung nguyên văn **"Nội dung mô tả vừa nhập sẽ không được lưu. Bạn có chắc muốn tiếp tục?"**, 3 điều khiển Quay lại / Huỷ mô tả / icon Đóng, hiện phía trên modal, giữa màn hình.
- **§6.4 (ZDA:187-189):** dải nền tối cạnh dưới thumbnail + chữ sáng; thumbnail chưa mô tả không có dải; gỡ mô tả rồi Lưu → trở về không dải.
- **§6.5 (ZDA:196-199):** cụm ảnh một khung, bo góc biên ngoài, cạnh trong thẳng; mô tả trên dải tối của **đúng ảnh có mô tả**, ảnh không mô tả không có dải rỗng; tin trước cụm; khoảng cách "theo thiết kế" (Figma — GA-08).
- **§6.6 (ZDA:206-209):** mô tả bên dưới ảnh trong cùng khung; không vùng nội dung rỗng; reply có nội dung → tin trả lời luôn trước ảnh kể cả ảnh chưa mô tả.
- **BR-02 vế "xóa ảnh không làm mất @mention"**, **BR-04 vế "ảnh B không đổi khi sửa A"** ngoài AC-02/05; **BR-05 vế "ảnh đã có mô tả hiển thị nội dung đã lưu"** (AC-04 chỉ ghi "nếu có"); **BR-06 vế nút chuyển ảnh** (AC-08 chỉ nói chuyển ảnh chung); **BR-16 vế "cập nhật số lượng để thêm trong 25"**.
- **BR-11 vế "đưa nội dung về đúng giá trị đã lưu" → không popup** (AC-13/14/16 không có đúng nhánh này).
- **BR-15 vế "click trường nhập / thumbnail / nút chuyển ảnh không đóng modal"** (AC-46 chỉ nhánh popup đang mở).
- **BR-22 vế "nội dung dài tự tách"** — không AC; phụ thuộc Q-04.
- **§8 Data Migration:** ảnh/mô tả đã gửi trước triển khai không đổi → case hồi quy.

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `data-integrity` | **Có (không phải hard gate)** | Không tiền / tồn / số dư / migration (§8 không migration). Nhưng sai là **mất / gán nhầm / gửi trùng dữ liệu tin nhắn không hoàn tác**: mô tả gán nhầm ảnh khi chuyển ảnh trong modal (BR-06, AC-08), mô tả mất khi Hủy / Lưu (BR-11, 13), gửi trùng hoặc mất nội dung soạn khi xóa bớt + dán lại (AC-28), thử lại gửi trùng (BR-22, AC-43), cắt 2000 bytes sai (BR-08). Giữ cách chấm như CUMA (cùng loại dữ liệu) — không đẩy lên hard gate vì không thuộc "tiền/tồn/số dư/migration không rollback" |
| `security-test` | Không | Không đổi permission / auth / tenant-scope: "giữ nguyên phân quyền, điều kiện gửi tin" (ZDA:54). Ctrl+V khi **không có quyền gửi** (Q-12) chỉ là hành vi UI. **Theo dõi:** nếu Q-11 trả lời "bản nháp lưu server / dùng chung giữa nhân viên" → nâng thành `security-test` (rò bản nháp giữa nhân viên cùng dùng một TK Zalo) |
| `regression-scope` | **Có** | Đụng luồng gửi ảnh / gửi tin đã ship: thay hành vi mặc định của Ctrl+V (trước đây popup Gửi Media — ZDA:15), popup Gửi Media còn lại ở icon (ZDA:58), reply + auto-mention (G009 / G008), tách tin dài (CR004), trình xem ảnh (AC-44), hiển thị tin ảnh một / nhiều (§6.5–6.6) dùng chung với CR cụm ảnh |
| `cross-service-e2e` | **Có — HARD GATE** | Gửi qua Gopany FE → BE → hub Zalo → người nhận: kết quả phải khớp **phía Zalo** (ảnh kèm mô tả trong cùng khung, tin trước cụm, tin trả lời có trích dẫn + mention, thứ tự nhiều tin, retry từng phần). Q-01 (cụm là 1 tin hay n tin) còn mở. Cùng cách chấm với CR-CUM-ANH (`INTAKE-CR-CUM-ANH.md:147`) |
| `multi-tenant-isolation` | Không | Không có ranh giới tenant. BR-18 là cô lập **theo hội thoại + tài khoản Zalo** (AC-23) — case nhóm A, không phải cô lập tenant |
| `flaky-risk` | **Có** | Phụ thuộc async / thứ tự: upload nhiều ảnh (tới 25) rồi gửi nhiều tin theo thứ tự "nội dung trước ảnh" (BR-22); thứ tự hiển thị phía Zalo; lớp overlay + Esc + focus giữa popup và modal (BR-14/15, AC-46); hover icon; clipboard / quyền trình duyệt cho Ctrl+V; nhấn Gửi hai lần nhanh |
| `no-ac-source` | Không | Có AC Given/When/Then đầy đủ (B1) |

Số flag (ngoài `no-ac-source`): **4** (`cross-service-e2e`, `regression-scope`, `data-integrity`, `flaky-risk`); hard gate: **1** (`cross-service-e2e`). → **Lane high-risk** (≥4 flag **và** có hard gate — hai điều kiện độc lập đều đủ). **Cờ contradiction:** không (không có FEAT claim lane nào).

**Test depth (B4):** Normal (Happy / Edge / Error phủ đủ mọi AC) **+ exploratory + a11y + automation regression + confirm scope với user**. Automation chưa cấu hình trong project → Phase 4/5 bỏ qua; "automation regression" ghi nhận ở mức đề xuất danh sách case nên tự động hóa sau (nhóm gửi thông thường §5.3 / §5.4 — dạng bảng quyết định).

## 4. Điểm vênh (Đ-xx)

| Đ | Điểm vênh | Dòng | Xử lý |
|---|---|---|---|
| Đ-01 | Outline `updatedAt` **26/10/2026** nhưng Change Log dừng ở v1.0.2 **20/10/2026**; header không ghi version. Đọc đối chiếu với `(3)` không thấy khác biệt nội dung (§1.1) → có thể BA chỉnh định dạng, hoặc chỉnh chữ không ghi log | ZDA:1, :273 | Hỏi BA (Q-16); case bám bản hiện hành |
| Đ-02 | Change Log v1.0.1 ghi điều chỉnh **AC-46** nhưng AC đổi thực tế là **AC-45** (AC-46 nội dung không đổi); BR-08 còn rác chữ "1.~~580~~ 2000"; Change Log v1.0.2 gọi là "giới hạn **ký tự**" nhưng đơn vị là **bytes** | ZDA:272-273, :85 | Q-16, Q-05; trace dùng AC-45 |
| Đ-03 | **Cụm ảnh:** ZDA §3 / §6.5 mô tả "cụm ảnh" nhưng không nói áp dụng luồng nào; **CR cụm ảnh v1.1 (CRCA:44, :54) khẳng định** hiển thị cụm áp dụng cho popup Gửi Media + luồng dán ảnh + ảnh nhận từ app Zalo, và các quy tắc dán / mô tả / @mention / reply "thực hiện theo tài liệu này" (ZDA). G036 OOS01 "không gộp lưới album" (G036:314) bị CRCA lật (đã ghi Đ-02 của `INTAKE-CR-CUM-ANH.md:176`: CRCA thắng, G036 cần cập nhật) | ZDA:37, :196; CRCA:44, :54; G036:314 | Q-01 giảm còn (i) cấu trúc tin Zalo + (iv) 25 ảnh hiển thị; (ii), (iii) coi như đã trả lời bởi CRCA — vẫn nhờ BA xác nhận 1 dòng |
| Đ-04 | **G003 BR05 / E05 chưa cập nhật:** "tổng ≤25MB (tối đa 5 ảnh × 5MB)" (G003:301, :269, bước :94) ↔ ZDA bỏ giới hạn tổng, cho 25 ảnh. **Z13 (ZDL:35)** nói rõ giới hạn dung lượng mới (30 MB tổng / 25 MB mỗi tệp) **không áp dụng cho luồng dán ảnh** → mỗi ảnh vẫn theo giới hạn hiện tại (5 MB — G003:268 E04), nhưng **không** trả lời tổng 25 MB còn hiệu lực hay không | ZDA:54, :80; G003:268-269, :301; ZDL:35 | Q-02; GA-04 |
| Đ-05 | **Nội dung soạn không có trần** nhưng BR-20 cho "1 ảnh không mô tả: nội dung đi cùng ảnh" (caption trong cùng tin); CR004 đặt mốc tách **2.000 ký tự** (CR004:6, :36). Nội dung > 2.000 + 1 ảnh không mô tả: tách / cắt / chặn không rõ | ZDA:97, :99; CR004:36 | Q-04 |
| Đ-06 | **Đơn vị:** mô tả ảnh 2000 **bytes** (ZDA:85) ↔ 8 **ký tự** trên thumbnail (ZDA:87) ↔ mốc tách 2.000 **ký tự** (CR004) ↔ ô soạn không trần. Người dùng không thấy byte | ZDA:85, :87 | Q-05, Q-14 |
| Đ-07 | Thông báo chặn ảnh thứ 26: "Bạn **chỉ nên** gửi tối đa 25 ảnh/ lần" (lời khuyên) nhưng hành vi là **chặn cứng** | ZDA:80, :241-242 | Q-14; Expected bám nguyên văn |

## 5. Môi trường và dữ liệu test cần có

- Gopany web `*.gopany.test`, Zalo Chat desktop (GA-01: Chrome, Windows, Ctrl+V). Tối thiểu: TK Zalo liên kết **P-A**; hội thoại cá nhân **H-K** (khách K), nhóm **H-G** có ≥3 thành viên (M1, M2, …) để @mention + reply tin của thành viên; một nhóm có quyền gửi bị giới hạn "Chỉ trưởng và phó nhóm" (Q-12; cùng tài liệu Z07 `ZPN:257`).
- **Phía nhận:** app / web Zalo của K và M1 (xem cụm, mô tả, thứ tự tin) — cần cho nhóm e2e.
- Ảnh PNG / JPG: 1×1, ~200 KB, ~1 MB, 4,9 / 5,0 / 5,1 MB (G003 E04), ảnh dọc / ngang / vuông, ảnh chụp màn hình (bitmap clipboard), ≥ 26 ảnh nhỏ khác nhau dễ phân biệt (đánh số trên ảnh), 2 ảnh giống hệt (dán hai lần); GIF / WebP / SVG / BMP / HEIC cho case âm (Q-03); file ảnh lớn >25 MB tổng nếu chạy nhánh Q-02.
- Chuỗi mô tả: ASCII 1999 / 2000 / 2001 bytes (không phụ thuộc bảng mã); chữ Việt có dấu, emoji, xuống dòng (chỉ chạy nhánh Chờ Q-05); 8 / 9 ký tự; chỉ khoảng trắng / xuống dòng; chuỗi chứa `@Lan`; chuỗi dài để dán. Case bảo mật mô tả bằng lời, không viết payload.
- Nội dung ô soạn: ngắn, nhiều dòng, có @mention (1 / nhiều / @all), > 2.000 ký tự (Q-04).
- Công cụ: DevTools Network Offline để tạo lỗi gửi một phần (AC-43; Dev tiêm lỗi từng ảnh nếu cần — Q-10).

## 6. Black-box được vs cần Dev hỗ trợ

| Làm được bằng UI | Cần Dev / công cụ phụ |
|---|---|
| Toàn bộ luồng dán, modal, popup, xóa, gửi, reply, mention; nhìn hiển thị trong khung chat Gopany; quan sát phía Zalo qua app / web Zalo của K, M1 | Số tin thực tế phía Zalo của "cụm" (Q-01) — cần log hub hoặc Dev xác nhận |
| Đếm 2000 bytes bằng chuỗi ASCII | Xác nhận cách đếm bytes (UTF-8 / UTF-16) — Dev (Q-05) |
| Hai tab / hai user kiểm nháp | Nơi lưu bản nháp (trình duyệt vs server) — Dev (Q-11) |
| Ctrl+V ảnh từ clipboard (chụp màn hình) | Clipboard nhiều file / hỗn hợp ảnh + chữ — thao tác tay theo hệ điều hành (Q-09) |
| Lỗi mạng giả lập bằng DevTools Offline | Tiêm lỗi một ảnh đơn lẻ trong cụm (AC-43) — Dev |

## 7. Regression cần canh

| Mã | Hạng mục | Vì sao | Nguồn |
|---|---|---|---|
| X-R1 | Popup Gửi Media từ **icon** (vẫn popup, vẫn Ghi chú không @mention) + giới hạn 25 MB / 5 ảnh còn hiệu lực hay không | Ngoài phạm vi nhưng cùng luồng; Q-02, Q-06 | ZDA:58; G003:94, :268-269, :301 |
| X-R2 | **CR cụm ảnh (CUMA)** — luồng dán ảnh nay hiển thị cụm; CUMA đã có hồi quy `CUMA_66`–`CUMA_68` (reply + cụm, nhóm chỉ mention tự động, gửi lại phần lỗi) trích `CRDA:` bản (3) | Cùng kịch bản với AC-38 / 39 / 43 → xem §10, tránh case trùng | CUMA:117-120 |
| X-R3 | Dán **văn bản** Ctrl+V (AC-24); dán link (thumbnail link — G015); dán văn bản + định dạng (Z08) | Ctrl+V đổi hành vi đối với ảnh, văn bản phải giữ | ZDA:239; ZDD:96 |
| X-R4 | Reply + auto-mention nhóm (G009 UC-02, G008 UC-08) khi **không** có ảnh | BR-19, BR-21 dựa trên | ZDA:96, :98 |
| X-R5 | Tách tin dài (CR004) khi gửi nội dung + ảnh | BR-22, Q-04 | CR004:36 |
| X-R6 | Trình xem ảnh (click ảnh đã gửi từ luồng dán, thao tác trong viewer) | AC-44 | ZDA:259 |
| X-R7 | Esc trong đoạn chat (thoát hội thoại về danh sách) khi modal / popup mở | Q-13, AC-46 | ZDA:261 |
| X-R8 | Ảnh / mô tả đã gửi **trước** triển khai không đổi | §8 | ZDA:266 |
| X-R9 | Khu vực soạn tin khi **resize / mở rộng** (Z01, Z08) — dải thumbnail cuộn ngang, không chồng lấp Gửi | §6.1 cuộn ngang | ZRP:120; ZDD:84 |

## 8. Câu hỏi làm rõ (Q-xx) — dành cho BA Nguyễn Thị Phương Thảo

Cột "Q cũ" = số trong `wiki/qa/features/CR-DAN-ANH-SOAN-TIN/cau-hoi-gui-BA.md` (gửi 21/10, chưa có trả lời). Mức **chặn** = đề xuất của intake (Hồng chốt): *chặn nhóm* = case của nhóm đó ghi `Chờ Q-nn`; *không chặn* = viết đủ, Expected theo chữ tài liệu hoặc "ĐO & GHI". **Không Q nào chặn toàn cục** (các Q ảnh hưởng rộng đã có GA, §9).

| Q | Q cũ | Mức | Câu hỏi (rút gọn) | Tài liệu đang ghi | Phương án / cách hiểu | Ảnh hưởng tới test |
|---|---|---|---|---|---|---|
| Q-01 | Q-02 | **Chặn nhóm** (GA-03) | **Cụm ảnh trên Zalo là 1 tin nhiều ảnh hay mỗi ảnh 1 tin** (caption riêng) và Gopany chỉ gộp hiển thị? Cụm **25 ảnh** hiển thị thế nào (lưới / cuộn / "+n")? *(Phần "áp dụng cho luồng nào" và OOS01 coi như đã được CRCA:44 trả lời — xin BA xác nhận 1 dòng.)* | ZDA:37 "cách hiển thị nhiều ảnh trong cùng một lần gửi"; ZDA:196 "một khung theo thiết kế"; CRCA:44, :54 | (a) mỗi ảnh một tin, gộp hiển thị · (b) một tin nhiều ảnh | Số tin phía Zalo; thu hồi / react / retry từng ảnh (thuộc CUMA); case §6.5, AC-34…37; hiển thị 25 ảnh |
| Q-02 | Q-03 | **Chặn nhóm** (GA-04) | **G003 BR05 / E05** (tổng ≤25 MB, tối đa 5 ảnh × 5 MB) còn hiệu lực cho luồng dán không — tức 25 ảnh × 5 MB = 125 MB gửi được? Luồng icon Gửi Media còn chặn 25 MB / 5 ảnh? Thông báo "giữa màn hình" là toast tự tắt hay popup phải bấm đóng? | ZDA:80, :240, :54; G003:94, :268-269, :301; ZDL:35 | (a) bỏ hẳn tổng + 5 ảnh cho luồng dán, cập nhật G003 · (b) vẫn chặn tổng 25 MB | Dữ liệu AC-25 (25 ảnh bao nhiêu MB); case "25 × ~4,9 MB"; hồi quy X-R1; dạng thông báo |
| Q-03 | Q-04 | **Chặn nhóm** | Dán ảnh **sai định dạng / >5 MB** (AC-29): bị **từ chối ngay lúc dán** hay vào danh sách rồi chặn lúc Gửi? Ảnh lỗi có chiếm chỗ trong 25 không? Định dạng được dán? Thông báo lỗi nguyên văn? | ZDA:244; G003:268 E04 | (a) từ chối ngay · (b) vào danh sách, chặn khi Gửi | Expected AC-29 (thumbnail có xuất hiện); danh sách định dạng case âm; ảnh 5,1 MB |
| Q-04 | Q-05 | **Chặn nhóm** | **1 ảnh không mô tả + nội dung soạn > 2.000 ký tự** (mốc tách CR-004) hoặc > trần caption ảnh: chuyển thành tin riêng trước ảnh rồi tách, hay cắt caption, hay chặn? | ZDA:97 "đi cùng ảnh", :99 "nội dung dài tự tách"; CR004:36 | (a) tin riêng + tách · (b) cắt · (c) chặn | Nhóm case nội dung dài + 1 ảnh (BR-22) |
| Q-05 | Q-17 | **Chặn nhóm** (GA-02) | Đơn vị **2000 bytes**: UTF-8 (chữ Việt 2–3 bytes, emoji 4) hay UTF-16 hay thực ra **2000 ký tự** (Change Log ghi "ký tự")? Còn 1 byte mà ký tự kế cần 2–3 bytes → từ chối cả ký tự? Xuống dòng = 1 hay 2 bytes? Có **bộ đếm**? 2000 có phải trần caption Zalo? | ZDA:85, :224, :273 | (a) UTF-8 · (b) UTF-16 · (c) 2000 ký tự | Expected AC-09 [1][2][3] với chữ có dấu / emoji / xuống dòng; ASCII 1999/2000/2001 làm được (GA-02) |
| Q-06 | Q-06 | Không chặn | **Popup Gửi Media** hiện tại có tài liệu không? Đã dán 2 ảnh rồi bấm icon Gửi ảnh → popup có kèm 2 ảnh dán không? Ảnh gửi qua popup có Ghi chú hiển thị như "mô tả dưới ảnh" §6.6 không? | ZDA:15, :58 | — | Case "ĐO & GHI" X-R1 |
| Q-07 | Q-07 | Không chặn (GA-05) | **Mention tự động khi reply trong nhóm** là gì (tự tag người gửi tin được trả lời?), xóa được không, có tài liệu không? | ZDA:98, :127, :129, :254, :256 | — | Dựng AC-39 / 41 |
| Q-08 | Q-08 | Không chặn | Ô soạn **chỉ khoảng trắng / xuống dòng** khi gửi kèm ảnh: coi **trống** (chỉ gửi ảnh) hay **nội dung**? | ZDA:84 chỉ định nghĩa cho mô tả; §5.4 "nội dung hợp lệ" | (a) trống · (b) nội dung | 1–2 case |
| Q-09 | Q-09 | Không chặn | (i) Một Ctrl+V chứa **nhiều file** (copy thư mục): nhận hết? thứ tự? (ii) Clipboard có **ảnh + chữ** (web / Word): dán gì? (iii) Ctrl+V ảnh khi con trỏ ở **trường Mô tả** trong modal: bỏ qua hay thêm vào danh sách? (iv) còn 2 chỗ trống mà dán 3 file: nhận 2 hay từ chối hết, thông báo? | ZDA:78, :80, :239 | — | Case "ĐO & GHI" |
| Q-10 | Q-10 | Không chặn | Một ảnh trong **cụm** gửi lỗi: hiển thị thế nào, nút **Thử lại** ở đâu, gửi lại có về đúng vị trí trong cụm? | ZDA:99, :258; G036 BR24 | — | Expected AC-43 (CUMA_68 đang `Chờ` cùng câu này) |
| Q-11 | Q-11 | Không chặn (GA-07); **nâng flag nếu lưu server** | **Bản nháp ảnh** (BR-18) lưu ở trình duyệt hay server? Hai nhân viên dùng chung một TK Zalo có thấy nháp của nhau? "Phiên sử dụng" kết thúc khi nào? Chữ ở ô soạn có giữ khi chuyển hội thoại? | ZDA:95, :62 | — | Dựng AC-23; ranh giới flag `security-test` |
| Q-12 | Q-12 | Không chặn | Ctrl+V ảnh khi **không có quyền gửi** / ô soạn disable (TK ngắt kết nối; nhóm "Chỉ trưởng và phó nhóm" — ZPN:257): bỏ qua, báo lỗi hay vẫn đính kèm rồi chặn khi Gửi? TK **ngắt kết nối sau khi dán** thì nháp ra sao? | ZDA:45; G003 BR10 | — | Case "ĐO & GHI" |
| Q-13 | Q-13 | Không chặn | **Esc đóng Modal Nhập mô tả** (không popup) có lan xuống hội thoại và **thoát đoạn chat** không? | ZDA:92 chỉ cấm lan cho **popup** | (a) chỉ đóng modal · (b) khác | Case AC-10 [3] / AC-13 |
| Q-14 | Q-14 | Không chặn | Dải 8 ký tự: đếm cả khoảng trắng / xuống dòng? Mô tả nhiều dòng hiển thị một dòng thế nào? Nút chuyển ảnh ở ảnh đầu / cuối **ẩn hay disable**? n = 1 → "1 ảnh"? Chữ "Bạn **chỉ nên** gửi tối đa 25 ảnh/ lần" đúng ý chưa? | ZDA:87, :147, :164, :241 | — | Text / trạng thái vài case |
| Q-15 | Q-15 | Không chặn (GA-06) | AC-45 "phím gửi theo **thiết lập hiện tại**": có thiết lập (Enter / Ctrl+Enter) không, ở đâu? | ZDA:260; G003 UC-02a | — | 1 case |
| Q-16 | Q-16 | Không chặn (ghi chú) | **Mã CR** để trace (đang dùng tạm `CR-DAN-ANH-SOAN-TIN`); header không ghi version; Change Log v1.0.1 ghi "AC-46" nhưng dòng đổi là **AC-45**; Outline `updatedAt` 26/10 nhưng log dừng 20/10 (có sửa gì không?); QA cần quyền **Figma** node 35-2 | ZDA:5, :9, :273 | — | Trace; kiểm "theo thiết kế" (GA-08) |
| Q-17 | **mới** | Không chặn | **Tương tác với Z08** (định dạng + mở rộng khu vực soạn tin, tài liệu khác trong run này): (i) nội dung soạn **đã định dạng** (đậm, nghiêng…) khi gửi cùng ảnh — "đi cùng ảnh" (1 ảnh không mô tả) hay tin riêng — có giữ định dạng không? (ii) khi vùng soạn **mở rộng ~2/3 chiều cao** (ZDD:84), khu vực ảnh đính kèm nằm ở đâu và có còn thấy thumbnail / Xóa tất cả? | ZDA:79, :97, :146; ZDD:84, :87 | — | Case giao thoa; tránh đoán |

**Tổng: 17 câu — 5 chặn nhóm (Q-01…Q-05), 12 không chặn; 0 chặn toàn cục.** So với bản gửi 21/10: giữ 16 câu cũ (đổi số, bỏ Q-01 cũ đã đóng), thu hẹp Q-01 (nhờ CRCA:44), thêm Q-17 (mới); chữ "chỉ nên" và Change Log AC-45/46 vẫn nguyên.

## 9. Giả định minh bạch đề xuất (GA — cho Q ảnh hưởng rộng; Hồng chốt)

| GA | Cho Q | Giả định | Cách dùng trong case |
|---|---|---|---|
| GA-01 | — (nền tảng) | Desktop web, **Chrome trên Windows**, phím **Ctrl+V** (ZDA:45, :47). Cmd+V trên macOS và trình duyệt khác chỉ kiểm khi có điều kiện, ghi nhận | Mặc định mọi case |
| GA-02 | Q-05 | Đơn vị đúng chữ tài liệu: **bytes**. Case biên dùng chuỗi **ASCII** 1999 / 2000 / 2001 bytes (1 ký tự = 1 byte, không phụ thuộc UTF-8 hay UTF-16) → Expected khẳng định được. Chữ Việt có dấu / emoji / xuống dòng → `Chờ Q-05`, "KHÔNG tính phủ" | AC-09 |
| GA-03 | Q-01 | Expected hiển thị đúng chữ §6.5 / §6.6 / §5.3: nhiều ảnh = **một khung**, mô tả trên đúng ảnh, tin trước cụm. **Không khẳng định số tin phía Zalo**; ghi số tin / hình thức thực tế là "ĐO & GHI" | AC-34…37, §6.5 |
| GA-04 | Q-02 | Giới hạn **từng ảnh** (5 MB — G003:268; ZDL:35 xác nhận giới hạn mới của Z13 không áp cho dán ảnh) giữ nguyên; **không có giới hạn tổng** theo ZDA (đúng chữ). Case 25 ảnh dùng ảnh nhỏ (≤1 MB) để tránh vùng nghi ngờ; nhánh 25 × ~4,9 MB → `Chờ Q-02` | AC-25, AC-28 |
| GA-05 | Q-07 | Mention tự động khi reply nhóm = tag **người gửi tin được trả lời**; user **xóa được** (đúng chữ §5.4 hàng 4, ZDA:129). Dựng AC-39 / 41 theo đó; sai lệch với hành vi thật → ghi nhận, không kết luận fail | AC-39, 41 |
| GA-06 | Q-15 | "Phím gửi theo thiết lập hiện tại" = **Enter** + click nút Gửi (G003 UC-02a). Ctrl+Enter không kiểm | AC-45 |
| GA-07 | Q-11 | "Cùng phiên sử dụng" = cùng tab, đã đăng nhập, **không tải lại trang** (ZDA:62 loại trừ tải lại / đóng trình duyệt / thiết bị khác). Chuyển hội thoại = click danh sách hội thoại. Nơi lưu nháp không kiểm (Dev) | AC-23 |
| GA-08 | Q-16 | "Theo thiết kế" (khoảng cách tin–cụm, bo góc, dải tối, độ đậm chữ sáng) **chưa đối chiếu Figma** (chưa mở): case chỉ kiểm **có / không có** thành phần và nội dung chữ; kích thước / màu / khoảng cách → `Chờ Figma / CX review`, "KHÔNG tính phủ" | UI §6.4–6.6 |

## 10. Rủi ro

| R | Rủi ro | Lý do | Đối ứng |
|---|---|---|---|
| R-1 | **Gán nhầm / mất mô tả** khi chuyển ảnh, Lưu, Hủy, xóa ảnh giữa các ảnh | BR-06, BR-13, AC-08, AC-15 (trạng thái tạm theo từng ảnh) | Case ma trận 3 ảnh A/B/C, sửa chéo; kiểm sau Lưu / Huỷ / xóa / gửi |
| R-2 | **Thứ tự gửi** (nội dung trước ảnh) và **gửi trùng / mất** khi nhấn Gửi hai lần, mạng chậm, 25 ảnh | BR-22, AC-28, AC-43; flaky | Case nhấn Gửi nhanh hai lần, Offline giữa chừng, 25 ảnh; quan sát phía Zalo |
| R-3 | **Lớp tương tác / Esc** giữa popup, modal, hội thoại | BR-14/15, AC-46, Q-13 | Case + exploratory Esc nhiều lần, Tab / focus, click xuyên lớp; a11y |
| R-4 | **Đếm bytes** vs ký tự | BR-08 + Q-05 | GA-02 + `Chờ` multi-byte |
| R-5 | **Trùng với CUMA** (reply + cụm, retry) | CUMA_66–68 cùng kịch bản | Quyết định §11: DAAN là nguồn chính cho hành vi gửi; CUMA giữ nguyên, không sửa; tham chiếu chéo trong Note |
| R-6 | **Hồi quy popup Gửi Media / Ctrl+V văn bản** | Đổi hành vi mặc định của Ctrl+V | X-R1, X-R3 |
| R-7 | **Rò nháp giữa nhân viên** nếu nháp lưu server | BR-18, Q-11 | Theo dõi để nâng `security-test` |
| R-8 | Hiển thị "theo thiết kế" không kiểm pixel | Figma chưa mở | GA-08; CX review |

## 11. Ảnh hưởng chéo (rà chéo theo brief §3)

Rà `tailieu/` (cả `outline-2026-12-17/`) và `wiki/qa/test-cases/` bằng từ khoá "dán ảnh / Ctrl+V / khu vực soạn tin / Gửi Media" (trừ danh sách cấm §5). Kết quả:

| # | Đối tượng | Vị trí | Ảnh hưởng | Hành động đề xuất |
|---|---|---|---|---|
| 1 | **`wiki/qa/test-cases/CR-CUM-ANH.md`** (có nhắc dán ảnh) | frontmatter `:6` `specDependencies` dùng ZDA bản `(3)`; **`:117`** tiêu đề nhóm "Hồi quy — luồng dán ảnh nay hiển thị thành cụm (X-R2 · CRDA (3) v1.0.2)"; **`:118` CUMA_66** (reply + cụm, trích dẫn không gắn vào ảnh — `CRDA:102` BR-21), **`:119` CUMA_67** (nhóm chỉ mention tự động — `CRDA:102`, `CRDA:100`), **`:120` CUMA_68** (gửi lại phần lỗi — `CRDA:271` AC-43, `CRDA:103` BR-22; `Chờ Q-07 (b)`); `:581` tổng hợp X-R2 (3 case: A 3 / B 0); `:782` ký hiệu DÁN(H, [ảnh + mô tả], soạn) | Nội dung ZDA không đổi so với (3) → **3 case CUMA vẫn đúng**; chỉ khác tiền tố / số dòng trích dẫn (CRDA→ZDA, BR −4, AC −13). **Trùng kịch bản** với AC-38 / 39 / 43 của DAAN. CUMA_68 `Chờ` cùng Q với **Q-10** DAAN | Không sửa CUMA (ngoài phạm vi). DAAN phủ từ phía luồng dán (nhóm A, đủ biến thể §5.4); ghi Note "tham chiếu CUMA_66–68" để reviewer không tính trùng. Hỏi BA Q-10 một lần cho cả hai feature. Nếu Hồng muốn, cập nhật trích dẫn CUMA sang ZDA là việc riêng (không thuộc run này) |
| 2 | **CR cụm ảnh v1.1** | `tailieu/[CR] … cụm ảnh v1.1.md:44, :54` | CRCA coi ZDA là nguồn của dán ảnh / mô tả / reply và bổ sung "hiển thị cụm áp dụng cho popup + dán ảnh + ảnh nhận từ Zalo" → trả lời một phần Q-01 (ii)(iii); G036 OOS01 bị lật | Q-01 thu hẹp (Đ-03) |
| 3 | **G003 v1.11** | `G003:94` (bước 3 UC-02b "tổng lô ≤25MB"), `:268` E04, `:269` E05, `:301` BR05 | Chưa cập nhật theo ZDA (bỏ tổng 25 MB, 25 ảnh); **spec chưa cập nhật** | Q-02, GA-04; regression X-R1 |
| 4 | **G036 v1.0 Draft** | `G036:314` OOS01 "vẫn hiện từng ảnh"; BR24 trạng thái gửi (CUMA intake dẫn) | Đã bị CRCA lật; hiển thị cụm "theo thiết kế" | Đ-03; không viết case khẳng định OOS01 |
| 5 | **CR-004** (tách tin 2.000) | `CR004:6`, `:26`, `:36` | BR-22 "nội dung dài tự tách" + BR-20 "đi cùng ảnh" | Q-04; X-R5 |
| 6 | **Z13 — popup Gửi tập tin** | `ZDL:35` "Không áp dụng giới hạn mới cho luồng gửi ảnh, dán ảnh…"; `ZDL:13` hiện trạng 25 MB / 5 MB | Xác nhận **dán ảnh không đổi theo Z13**: không viết case 25 / 30 MB cho DAAN; hỗ trợ GA-04 (5 MB / ảnh còn) | Ghi vào Note case |
| 7 | **Z08 — định dạng + mở rộng khu vực soạn tin** | `ZDD:84` BR-15 bố cục (vùng nhập, thanh định dạng, nút Gửi không chồng lấp); `ZDD:87` BR-04 trạng thái mở rộng reset khi rời hội thoại, nội dung + định dạng giữ; `ZDD:96` BR-13 "mỗi lần dán tính một bước" (undo) | Khu vực ảnh đính kèm "bên dưới ô soạn" (ZDA:146) phải sống chung với vùng mở rộng; nháp ảnh (BR-18) vs reset mở rộng; định dạng + caption 1 ảnh | Q-17; X-R3, X-R9. Z08 chưa có case trong repo — case DAAN không giả định hành vi Z08 |
| 8 | **Z07 — phó nhóm** | `ZPN:257` AC-10 "Chỉ trưởng và phó nhóm" → khu vực soạn tin bị chặn với thành viên thường | Case "dán ảnh khi ô soạn bị chặn" (Q-12) dùng mức quyền này | Q-12 |
| 9 | **Z01 responsive / Z04 không gian** | `ZRP:94`, `:120` (BR-16: khu vực soạn tin, nút gửi không chen lấn khi resize); `ZKG:71` vùng soạn tin | Dải thumbnail cuộn ngang, modal, popup khi thu hẹp cửa sổ | X-R9 (case cuối P6) |
| 10 | **Z11 xem trước file** | `ZXT:55` ảnh dạng **file** gửi từ app Zalo | Khác luồng ảnh dán (ảnh hiển thị trực tiếp) — **không chồng** | Không làm gì |
| 11 | Case wiki khác có "Ctrl+V / paste" | `NR-DOI-TEN-NHANH.md:258-259`, `NR-THONG-TIN-TK-NHOM-CHUNG.md:466-475`, `Z-02.md:60,129,292` | Chỉ rà từ khoá: là dán **văn bản** (đổi tên, ô tìm) — không liên quan. `G032.md` không đọc theo brief §5 | Không làm gì |
| 12 | `wiki/QA_COVERAGE_MATRIX.md` | grep `DAAN` / `CR-DAN-ANH` / "dán ảnh": **không có dòng** | Matrix chưa có dòng feature | Việc của qa-wiki-logger, không sửa ở Phase 1 |

## 12. Test types và skills (B5–B6)

| Test type | Bật | Phạm vi |
|---|---|---|
| `acceptance` | Có | Mọi AC-01…46, BR-01…22 |
| `system` | Có | Luồng stateful trong 1 màn: dán → đính kèm → modal → Lưu / Hủy → gửi; nháp theo hội thoại |
| `e2e` | Có (hard gate `cross-service-e2e`) | Gopany → hub → app / web Zalo của K, M1: cụm + mô tả, tin trước cụm, tin trả lời + mention, thứ tự, retry |
| `regression` | Có | X-R1…X-R9 (§7) |
| `exploratory` | Có (high-risk + flaky) | Charter: Esc / Tab / click xuyên lớp; nhấn Gửi nhanh; Ctrl+V nhiều loại clipboard; 25 ảnh + chuyển hội thoại giữa lúc gửi |
| `a11y` | Có (high-risk, có UI) | Focus vào modal / popup, thứ tự Tab, Esc, đóng popup trả focus; tooltip / hover có phương án bàn phím; `aria` cho icon (chỉ kiểm quan sát — axe nếu có) |
| `perf-smoke` | Nhẹ | 25 ảnh dán + modal chuyển ảnh + gửi (thời gian, không treo UI); `flaky-risk` async |

**Skills downstream nên nạp:** `qa-test-design`, `qa-test-types`, `qa-e2e-playwright` (e2e / a11y; chưa có automation nên chỉ dùng để thiết kế), `qa-api-test` (contract gửi tin / ảnh qua hub), `qa-test-data` (ảnh nhiều cỡ, TK Zalo, nhóm, chuỗi bytes), `qa-defect`, `qa-exit-criteria`. Writer dùng `qa-test-case-writing`; **không** nạp `qa-testcase-mobile` (brief §5).

## 13. Ước lượng số case và chia part

**Ước ~275 case (khoảng 240–310)**, so với CUMA 309 (22 BR / 46 AC của DAAN tương đương CUMA 17 BR / 40 AC, nhưng DAAN có nhiều ma trận trạng thái nhỏ; §5.3 10 hàng + §5.4 4 hàng × {1 ảnh, nhiều ảnh} × {mô tả, không}). **Cần chia part** (trần ~55/part) → **6 part**:

| Part | Phạm vi | BR / AC / UI | Ước |
|---|---|---|---|
| P1 | Dán ảnh, danh sách đính kèm, giới hạn 25, xóa, ảnh lỗi | BR-01, 03, 16, 17 · AC-01, 02, 19–22, 24–29 · §6.1 · CR-01 | ~55 |
| P2 | Modal Nhập mô tả: mở, chuyển ảnh, nhập, 2000 bytes, Lưu / gỡ, thumbnail | BR-04…10 · AC-04…09, 16, 18 · §6.2, §6.4 | ~55 |
| P3 | Đóng modal, popup Huỷ mô tả, lớp tương tác, a11y | BR-11…15 · AC-10…17, 46 · §6.2 Hủy / vùng tối, §6.3 | ~45 |
| P4 | Gửi thông thường + hiển thị sau gửi + mention + giữ nội dung + nháp theo hội thoại | BR-02, 18, 19, 20 · §5.3 · AC-03, 23, 30…37, 44, 45 · §6.5, §6.6 | ~55 |
| P5 | Gửi khi đang trả lời, gửi lại, nội dung dài, trạng thái gửi | BR-21, 22 · §5.4 · AC-38…43 · Q-04, Q-10 | ~40 |
| P6 | Hồi quy + QA bổ sung (popup Gửi Media, Esc trong chat, dán văn bản, viewer, §8, resize / Z08 giao thoa, exploratory charter) | X-R1…R9 · Q-06, 09, 12, 13, 17 | ~25 |

Cách chia chỉ là đề xuất — planner chốt. Nhóm sẽ ghi `Chờ Q-nn` (không tính phủ): Q-01 (số tin Zalo, 25 ảnh hiển thị), Q-02 (25 × ~4,9 MB), Q-03 (ảnh lỗi: thumbnail / thông báo), Q-04 (nội dung > 2.000 + 1 ảnh), Q-05 (đa byte), Q-10 (lỗi trong cụm) — ước ~25–35 case.

## 14. Viết được ngay (không chờ BA)

Nhóm A đủ nguồn: P2 gần như toàn bộ (trừ đa byte), P3 toàn bộ, P1 trừ ảnh lỗi / Ctrl+V đặc biệt, P4 §5.3 10 hàng (Expected theo chữ; nhánh hiển thị cụm theo GA-03), P5 §5.4 bốn hàng (GA-05). Ước ~240 / 275 case viết ngay, ~35 `Chờ` hoặc "ĐO & GHI".

## 15. Kết quả intake (output block)

```yaml
status: high-risk-pending-confirmation
featureId: "CR-DAN-ANH-SOAN-TIN"
caseCode: "DAAN"
lane: high-risk
flags:
  - cross-service-e2e
  - regression-scope
  - data-integrity
  - flaky-risk
hardGatesTriggered:
  - cross-service-e2e
testDepth: "Happy/Edge/Error đủ AC + exploratory + a11y + automation regression (đề xuất, chưa cấu hình) + confirm scope với user"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y, perf-smoke]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-api-test, qa-test-data, qa-defect, qa-exit-criteria]
traceAxis: "BR-01…BR-22 (22) · AC-01…AC-46 (46) · CR-01/02 · UI §6.1–6.6 · mã do tài liệu tự đánh, không gán mới"
openQuestions: {total: 17, blockingGroup: [Q-01, Q-02, Q-03, Q-04, Q-05], blockingGlobal: [], notBlocking: 12}
assumptions: [GA-01, GA-02, GA-03, GA-04, GA-05, GA-06, GA-07, GA-08]
estimatedCases: "~275 (240–310), 6 part"
reason: "Gửi ảnh + nội dung + mention + reply qua Gopany → hub Zalo phải khớp phía Zalo (hard gate cross-service-e2e); thêm regression-scope (đổi hành vi mặc định Ctrl+V, trùng luồng gửi ảnh / cụm ảnh / tách tin), data-integrity (mô tả gán nhầm / mất, gửi trùng) và flaky-risk (async nhiều ảnh, lớp overlay + Esc). 4 flag + 1 hard gate."
nextAction:
  - "high-risk-pending-confirmation → parent hỏi user xác nhận scope (quyết định thường trực 30/10: tiếp Phase 2–3 shift-left, case phụ thuộc Q ghi 'Chờ Q-nn')"
  - "Gửi BA 17 Q (5 chặn nhóm); cau-hoi-gui-BA.md cũ chưa có trả lời, số Q đã đổi (bảng §8 cột Q cũ)"
```

## Lịch sử cập nhật

| Ngày | Ai | Thay đổi |
|---|---|---|
| 2026-12-17 | AI (qa-intake-classifier) — run Outline 17/12, Z03 | Tạo intake theo bản Outline 17/12 (updatedAt 26/10): 22 BR, 46 AC, 17 Q (5 chặn nhóm), 8 GA, lane high-risk (1 hard gate cross-service-e2e), ước ~275 case / 6 part. Không phát hiện khác biệt nội dung so với `(3)` v1.0.2; không Q cũ nào được trả lời. Chưa commit |

## Q bổ sung từ Phase 3 (18/12)

> Phát sinh khi viết test case (6 part), gán mã chính thức ở bước gộp. Case liên quan theo ID của **file case chính** `wiki/qa/test-cases/CR-DAN-ANH-SOAN-TIN.md` (201 case: nhóm A `[DAAN_001]`–`[DAAN_147]`, nhóm B `[DAAN_148]`–`[DAAN_201]`; bảng ID part → ID file chính: `wiki/qa/test-cases/_parts-CR-DAN-ANH-SOAN-TIN/ID-MAP.md`). Mục này chỉ thêm, không sửa §1–§15. Q-18, Q-19 do planner thêm ở TP §5.5 (Phase 2) — ghi lại ở đây để intake đủ danh sách Q gửi BA. Không có GA mới; GA-09 (TP §5.5) vẫn ĐỀ XUẤT CHƯA DUYỆT, không dùng.

| Q | Mã tạm | Mức | Câu hỏi | Dòng | Case liên quan / xử lý tạm |
|---|---|---|---|---|---|
| Q-18 | — (TP §5.5) | Không chặn | Sau khi Gửi thành công (và gửi lỗi một phần), khu vực ảnh đính kèm, thumbnail, mô tả đã lưu, ô soạn ở trạng thái nào? GA-09 (planner đề xuất: khu vực ẩn, ô soạn trống) **chưa duyệt** | ZDA:95, :134, :258 | Mọi case gửi nhóm A không kiểm trạng thái sau gửi; ĐO & GHI ở [DAAN_169], [DAAN_176], [DAAN_177] (nhóm B). Không case Chờ |
| Q-19 | — (TP §5.5) | Không chặn | Mô tả dài (tới 2000 bytes, nhiều dòng) hiển thị sau gửi thế nào ở ảnh đơn (§6.6) và trên dải tối của ảnh trong cụm (§6.5); Zalo có cắt caption không (trùng một phần Q-05) | ZDA:197, :207 | [DAAN_170], [DAAN_171] (nhóm B, ĐO & GHI) |
| Q-20 | Q-P1-01 | Không chặn | Ctrl+V ảnh khi focus **không nằm trong ô soạn tin** nhưng đang ở màn hội thoại (đã click khung tin nhắn, ô tìm kiếm hội thoại…): bỏ qua, vẫn thêm vào khu vực ảnh của hội thoại đang mở, hay khác? Gửi BA cùng Q-09 | ZDA:78, :216 | [DAAN_153] (nhóm B, ĐO & GHI) |
| Q-21 | Q-P2-01 | Không chặn | Ảnh **đã có mô tả**: mở modal chưa sửa, hoặc sửa rồi đưa về đúng giá trị đã lưu — nút Lưu disable hay enable; bấm Lưu lúc đó có tính là thay đổi? Gửi BA cùng Q-14 | ZDA:88, :166 | [DAAN_158] (nhóm B, ĐO & GHI); [DAAN_073] khẳng định phần đóng không popup (BR-11) |
| Q-22 | Q-P2-02 | Không chặn | Khoảng trắng đầu / cuối mô tả có bị cắt khi Lưu / khi gửi; dải 8 ký tự tính cả khoảng trắng đầu? Gửi BA cùng Q-14 | ZDA:85, :87 | [DAAN_156] (nhóm B, ĐO & GHI) |
| Q-23 | Q-P3-01 | Không chặn | Thao tác "đóng modal" (BR-11, BR-12, AC-10[3], AC-13) là control nào — §6.2 không liệt kê icon đóng của Modal Nhập mô tả; modal có icon đóng (X) không? Gửi BA cùng Q-13 | ZDA:88-89, :160-168, :225, :228 | [DAAN_060], [DAAN_069], [DAAN_076], [DAAN_080] (nhóm A — hành vi có chữ tài liệu; nếu không có icon thì bước (X) ghi NA), [DAAN_167] |
| Q-24 | Q-P3-02 | Không chặn | Popup Huỷ mô tả đang mở, click ra ngoài popup (vùng tối phía sau): popup đóng như Quay lại, giữ nguyên hay khác? Gửi BA cùng Q-13 | ZDA:92, :261 | [DAAN_085] (nhóm A chỉ khẳng định không gửi / không chuyển hội thoại) |
| Q-25 | Q-P3-03 | Không chặn | Nhấn chuột trong trường mô tả / modal rồi nhả trên vùng tối (bôi chọn chữ kéo ra ngoài) có tính là "click vùng tối" không? Gửi BA cùng Q-13 | ZDA:92, :168 | [DAAN_162] (nhóm B, ĐO & GHI) |
| Q-26 | Q-P4-01 | Không chặn | Sau khi Lưu / đóng Modal Nhập mô tả, focus trả về đâu; nhấn Enter ngay sau đó có gửi không? Gửi BA cùng Q-15 | ZDA:260 | [DAAN_174] (nhóm B, ĐO & GHI) |
| Q-27 | Q-P4-02 | Không chặn | Nhấn Gửi / Enter khi ảnh vừa dán chưa tải xong (mạng chậm): nút Gửi bị khoá, chờ đủ ảnh, hay gửi phần đã sẵn sàng; có khi chỉ gửi nội dung? Gửi BA cùng Q-10 | ZDA:99 | [DAAN_175] (nhóm B, ĐO & GHI) |
| Q-28 | Q-P5-01 | Không chặn | Tin trả lời có nội dung dài bị tự tách: trích dẫn (và mention tự động) ở phần đầu, phần cuối hay mọi phần; người được nhắc nhận mấy thông báo? Gửi BA cùng Q-04 | ZDA:99, :132; CR-004; G009 BR12 | [DAAN_179] (nhóm B, ĐO & GHI); [DAAN_132] chỉ khẳng định trích dẫn nằm trên tin văn bản, không trên ảnh |
| Q-29 | Q-P5-02 | Không chặn | Trạng thái trả lời bị đổi không do user chủ động đóng khi đã có ảnh: (i) đổi sang trả lời tin khác; (ii) tin gốc bị thu hồi trong lúc soạn (G009 BR06: ô reply đóng). Ảnh, mô tả, nội dung soạn có giữ; gửi là tin trả lời (tin nào) hay gửi thông thường? Gửi BA cùng Q-07. **CẦN Hồng quyết:** vế (ii) có tách thành 1 case nhóm A theo `G009:234` không | ZDA:134; G009:234, :302 | [DAAN_180], [DAAN_181] (nhóm B, ĐO & GHI) |
| Q-30 | Q-P6-01 | Không chặn | Ctrl+V tệp không phải ảnh (PDF, video, âm thanh) hoặc lẫn ảnh + tệp: bỏ qua, mở popup Gửi Media, báo lỗi (nguyên văn?), hay chèn tên file; lẫn thì nhận phần ảnh hay chặn cả lần? Gửi BA cùng Q-09 | ZDA:59 | [DAAN_193] (nhóm B, ĐO & GHI) |
| Q-31 | Q-P6-02 | Không chặn | Nội dung có URL gửi kèm 1 ảnh không mô tả ("đi cùng ảnh"): card xem trước link (G015) có hiển thị trong tin ảnh; khi soạn card và khu vực ảnh bố trí thế nào? Gửi BA cùng Q-04 | ZDA:97, :246 | [DAAN_183] (nhóm B, ĐO & GHI) |

**Số case sau Phase 3:** 201 (A 147 · B 54; ước intake ~275, TP ~261). Case `Chờ` = 11: Q-01 ×1 ([DAAN_107]), Q-02 ×2 ([DAAN_024], [DAAN_140]), Q-03 ×2 ([DAAN_027], [DAAN_028]), Q-04 ×2 ([DAAN_133], [DAAN_134]), Q-05 ×2 ([DAAN_047], [DAAN_048]), Q-10 ×2 ([DAAN_137], [DAAN_138]). Q-18…Q-31 không chặn case nào. Phía Gopany của Q-01 ("một cụm, đủ 25 ô, đúng thứ tự") đã có ở `CRCA:65`, `CRCA:155` + [CUMA_14] → gửi BA thu hẹp Q-01 còn bố cục cụm 25 ảnh + phía Zalo.
