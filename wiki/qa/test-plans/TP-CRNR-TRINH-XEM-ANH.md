---
id: TP-CRNR-TRINH-XEM-ANH
feature: CRNR-TRINH-XEM-ANH (không có FEAT spine — nguồn = CRNR Approved 15/10/2026 + spec cha/ESC/thu hồi trong tailieu/)
caseCode: TXAN
createdBy: QA
createdAt: 2026-11-02
status: Ready          # Draft | Ready | Executing | Signed-off
lane: normal
---

# TP-CRNR-TRINH-XEM-ANH: Test Plan — [CR/NR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh

> **Nguồn AC/US:** project KHÔNG có `wiki/features/FEAT-*.md` và không có `.project-config.yml`. AC-source =
> - `tailieu/[CRNR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh (1).md` (Approved 15/10/2026, BA Nguyễn Thị Phương Thảo, 166 dòng; trích `CRNR:<dòng>`): §3 phạm vi (CRNR:26-40), §4 Request **NR-01, NR-02, NR-03, CR-01** (CRNR:46-49), §5 **BR-01…BR-39** chia 5.1 scroll (BR-01…10) / 5.2 double click (BR-11…18) / 5.3 đóng bằng vùng tối & kéo (BR-19…27) / 5.4 icon chuyển ảnh (BR-28…33) / 5.5 trạng thái ảnh & lớp tương tác (BR-34…39) (CRNR:58-124), §6 **AC-01…AC-27** (CRNR:130-156; nhiều AC có bước `[1]/[2]/[3]`), §7 Data Migration (CRNR:160).
> - Spec cha kế thừa (CRNR:34): `tailieu/[CR] Bổ sung các thao tác đối với ảnh đang được mở ra xem trong đoạn chat (1).md` (v1.1, trích `CR:<dòng>`): mức zoom 0,5…4 (CR:96), icon zoom/xoay, kéo giới hạn + ngưỡng 4 CSS px (CR:128), căn giữa khi vừa khung (CR:124-126), thumbnail, nút chuyển ảnh/vùng bấm 40 px (CR:169), modal Chuyển tiếp (CR:210-214). Liên quan: `tailieu/[Zalo chat] Điều chỉnh lại hành vi hiển thị khi click nút ESC trong khi ảnh đang mở.md` (`ESC:`), `tailieu/[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md` (`TH:`).
> - Phân tích chi tiết: `wiki/qa/intake/INTAKE-CRNR-TRINH-XEM-ANH.md` (trục truy vết §2, flag/lane §3, điểm lệch Đ-01…Đ-10 §4, môi trường/dữ liệu §5, regression §6, **27 câu hỏi Q-01…Q-27 §7**, danh sách viết được ngay §8). Plan này **không chép lại** các mục đó, chỉ trỏ. Phân tích spec cha: `wiki/qa/features/CR-ANH-VIEWER/` (01, 02, `cau-hoi-gui-BA.md`; **chưa có test case nào cho spec cha**, cột BA trả lời trống).
>
> **Cách test (đã chốt):** spec hiện hành. CRNR là thay đổi **trên nền** spec cha: phần CRNR sửa/thêm = phạm vi mới (nhóm A); phần kế thừa spec cha mà CRNR không nói = regression (nhóm B). **Đ-01: spec cha CẤM zoom bằng cuộn chuột/nhấp đúp (CR:45, CR:113, CR:248), CRNR thay thế → test theo CRNR; KHÔNG dùng case "cuộn chuột / nhấp đúp không zoom" của spec cha.** Trục truy vết = **BR-01…BR-39** (giữ số gốc); AC-01…AC-27 giữ số gốc, mọi bước `[n]` là một ô truy vết riêng. Điểm chỉ có ở CRNR mà spec kia chưa cập nhật gắn nhãn **"nguồn: CRNR only"**; spec chưa cập nhật = chưa cập nhật, không phải thiếu file.
>
> **Vì chưa có FEAT:** bỏ bước verify claim `owners.qa`/`status.qa`, KHÔNG tick §4.4. Khi BA/orchestrator cấp mã yêu cầu (Q-23c), backfill `feature:`. Mã yêu cầu của CRNR đang là "—" (CRNR:5), featureId tạm = `CRNR-TRINH-XEM-ANH`.
>
> **Quy ước nhãn case:**
> - `Chờ Q-nn` = case viết **đủ bước + dữ liệu**, ô Expected ghi "theo CRNR + giả định tạm (nếu có) + tên câu hỏi"; chưa đóng, **không tính vào AC coverage**. Áp cho Q **CHẶN** Q-01 / Q-02 / Q-03 (nhóm case nêu ở mục 5.2) và Q **MỘT PHẦN** chỉ khi câu trả lời **làm đổi kỳ vọng** (Q-04, Q-06, Q-07, Q-08, Q-09, Q-10, Q-11, Q-12, Q-18, Q-24).
> - Q **KHÔNG CHẶN** (Q-05, Q-13…Q-17, Q-19…Q-23, Q-25…Q-27): dùng `[giả định Q-nn]` ngay trong Expected, case tính phủ bình thường. Kỳ vọng chưa thể assert (hành vi spec không nói) → case loại `ĐO & GHI` (chạy, ghi quan sát, không pass/fail).
> - Case kế thừa spec cha mà CRNR **không có AC** viết ở **nhóm B (N7)** nhãn `[QA BỔ SUNG]`, nguồn `CR:` / `ESC:` / `TH:`; **không tính phủ AC/BR của CRNR**.

## 1. Scope

- **FEAT:** CRNR-TRINH-XEM-ANH — trình xem ảnh trong hội thoại Zalo (web desktop): thêm zoom bằng scroll tại vị trí con trỏ, double click (mức 1 ↔ 1,5) tại vị trí con trỏ không tự căn giữa, click vùng tối để đóng (phân biệt với giữ/kéo ảnh), và hiển thị rõ hai nút Ảnh trước/Ảnh sau trên lớp ảnh; giữ nguyên logic nghiệp vụ còn lại của spec cha.

### 1.1 In scope (QA black-box)

Acceptance, system, e2e, regression, exploratory, a11y (phần tương phản/nhìn thấy nút), trên toàn bộ:

- **Request:** NR-01, NR-02, NR-03, CR-01 (CRNR:46-49).
- **BR-01…BR-39** (CRNR:62-124), kể cả **BR-30** (52×52 CSS px, mũi tên 24 px; không có AC riêng → case đo, nguồn BR).
- **AC-01…AC-27 mọi bước `[n]`** (CRNR:130-156): ≈ 40 bước. Mỗi bước `[n]` ≥ 1 case; Given có điều kiện kép ("nhỏ hơn 1 / lớn hơn 1", "ảnh nguồn lớn / nhỏ", "ảnh đang tải / tải lỗi") tách thành case riêng.
- **§7 Data Migration (CRNR:160):** hành vi mới áp cho ảnh trong tin nhắn **cũ** (gửi trước release) và **mới**; **ảnh thu hồi** (suy từ Đ-10: TH:100-112 "cùng bộ thao tác", TH:146, :215).
- **Hồi quy kế thừa** (mục 1.6): icon zoom, xoay, kéo, thumbnail, icon Đóng, ESC, nút chuyển ảnh đầu/cuối, modal Chuyển tiếp, hội thoại phía sau, ảnh thu hồi.

### 1.2 Out of scope

- **Dev sở hữu:** unit / integration / contract (hàm tính toạ độ zoom, xử lý sự kiện `wheel`/`dblclick`/`mousedown`, hit-test) — KHÔNG in-scope.
- **CRNR §3.2 (CRNR:38-40):** (1) thao tác mới trên **giao diện cảm ứng/app** (double tap, pinch, vuốt) — không viết case assert; cảm ứng/tablet chỉ `ĐO & GHI` nếu thực thi tình cờ (Q-20 b); (2) **cử chỉ đa điểm**; (3) **phím tắt mới** (không có yêu cầu `+`/`-`/`0` zoom; spec cha vẫn cấm, CR:113); (4) **nhãn phần trăm zoom** (UI không có nhãn → xem cách đọc mức ở mục 3.4, không bịa nhãn); (5) **chỉnh sửa file ảnh nguồn**.
- **Không có tầng API/dữ liệu:** thuần client, không đổi dữ liệu tin nhắn (CRNR:40, :160) → không có API test, không có automation `apiBe`/`apiAlt`.
- **Ghi nhận, không đóng case:** trackpad **quán tính** trước khi Q-01 trả lời (chỉ `ĐO & GHI`), tải xuống/chú thích/chuyển tiếp nội dung (thuộc spec cha, các Q còn mở ở CAV không chạm CRNR).

### 1.3 Nhóm test (chiến lược thiết kế)

Mỗi BR/AC thuộc **đúng một** nhóm chính (nhóm **A** = phạm vi mới của CRNR: N1–N6; nhóm **B** = hồi quy kế thừa: N7); tham chiếu chéo ở cột "Ghi chú". Số case là **ước lượng** (writer chốt; mỗi bước `[n]` ≥ 1 case, Happy + Edge + Error theo testDepth). `Chờ` = số case ước lượng ở trạng thái `Chờ Q-nn` (không tính phủ).

| Nhóm | Tên | BR (chính) | AC (chính) | Kỹ thuật thiết kế | Q liên quan | Ước lượng (≈ Chờ) |
|---|---|---|---|---|---|---|
| **N1** | Zoom bằng scroll tại con trỏ | BR-01…06, 08, 09, 10 | AC-01, 02, 03, 04, 05, 09, 10 | **State-transition theo bảng mức zoom** (mục 1.5-a) với biên **0,5/0,75** và **3/4**; boundary scroll vượt biên; partition vị trí con trỏ (gần tâm / lệch tâm / sát mép ảnh); đo "chi tiết dưới con trỏ" bằng lưới toạ độ | **Q-01 [CHẶN]**, **Q-02 [CHẶN]**, Q-11, Q-12, Q-13, Q-22 | ~32 (≈9) |
| **N2** | Double click | BR-11…15, 17, 18 | AC-06, 11, 12, 15, 16, 17 | State-transition double click từ **mỗi mức** (8 mức: 1 → 1,5; 7 mức còn lại → 1); **decision table** thao tác × khởi điểm (mục 1.5-b); partition ảnh nguồn lớn / nhỏ; góc xoay 0° / đã xoay | Q-02 [CHẶN], Q-05, Q-06, Q-07, Q-14, Q-15 | ~32 (≈8) |
| **N3** | Đồng bộ ba cách zoom (scroll / icon / double click) | BR-07, BR-16 | AC-07, 08, 13, 14 | **Pairwise/chuỗi** ba cách × thứ tự (mục 1.5-c); kiểm trạng thái enable/disable hai icon ở mỗi mức; khác điểm zoom (con trỏ vs tâm vùng xem) | Q-01, Q-02, Q-15 | ~16 (≈3) |
| **N4** | Đóng bằng vùng tối; phân biệt click / kéo / thả | BR-19…27 | AC-19, 20, 21, 22, 23 | **Decision table** thao tác × khởi điểm × điểm thả (mục 1.5-b); boundary ngưỡng kéo 4 CSS px (CR:128); kéo ảnh phóng to vs ảnh vừa vùng xem | **Q-03 [CHẶN]**, Q-04, Q-06, Q-14, Q-17, Q-19 | ~26 (≈10) |
| **N5** | Icon chuyển ảnh: hiển thị & tương tác | BR-28…33, 38, 39 | AC-24, 25, 26 | Partition nền ảnh (sáng/tối/nhiều chi tiết/xám/thu hồi); **đo** 52×52 / 24 px (BR-30); bảng trạng thái ảnh (zoom/xoay/kéo/resize) × vị trí nút; decision table scroll/double click/click tại nút | Q-08, Q-09, Q-10, Q-17, Q-24 | ~22 (≈4) |
| **N6** | Trạng thái ảnh đang tải/lỗi, lớp modal, nguồn ảnh (§7) | BR-34…37 | AC-18, 27 (+ §7) | Bảng trạng thái {đang tải, tải lỗi, đã tải} × thao tác {scroll, double click, giữ/kéo, click icon chuyển, click vùng tối}; modal Chuyển tiếp × từng thao tác; ảnh tin nhắn cũ vs mới | Q-16, Q-18, Q-21 | ~18 (≈3) |
| **N7** | **Nhóm B:** regression kế thừa spec cha + ESC + thu hồi + hội thoại phía sau | — (nguồn `CR:`/`ESC:`/`TH:`) | — (không tính phủ CRNR) | Smoke theo mục 1.6 (R1–R8); chạy lại sau mỗi lần Dev sửa | Q-23, CAV Q-02/Q-12 | ~26 (≈1) |
| **X** | Exploratory | — | — | Charter mục 2 | Q-01, Q-05, Q-11, Q-14, Q-15, Q-16, Q-20 | ~14 (không đếm AC; `ĐO & GHI`) |

**Tổng ước lượng ≈ 186 case (khoảng 165–205), trong đó ≈ 38 `Chờ`** (N1 9 + N2 8 + N3 3 + N4 10 + N5 4 + N6 3 + N7 1). Chờ theo Q chính: Q-01 ≈ 8 (trackpad/liên tục/hướng cuộn), Q-02 ≈ 12 (vị trí ảnh sau zoom lệch tâm/hở mép), Q-03 ≈ 8 (AC-22 toàn bộ, AC-21[3]/AC-23 vị trí sau thả), còn lại ≈ 10 (Q-04/06/07/08/09/10/11/12/18).

**Kiểm đếm cấu trúc:** 39 BR = N1 9 (BR-01…06, 08, 09, 10) + N2 7 (BR-11…15, 17, 18) + N3 2 (BR-07, 16) + N4 9 (BR-19…27) + N5 8 (BR-28…33, 38, 39) + N6 4 (BR-34…37) = 39. 27 AC = N1 7 (AC-01…05, 09, 10) + N2 6 (AC-06, 11, 12, 15, 16, 17) + N3 4 (AC-07, 08, 13, 14) + N4 5 (AC-19…23) + N5 3 (AC-24…26) + N6 2 (AC-18, 27) = 27. NR-01 → N1 + N3; NR-02 → N2 + N3; NR-03 → N4; CR-01 → N5 + N6 (BR-35…37 phần icon). AC có bước tham chiếu nhóm khác: AC-08 (N3) dùng chuỗi scroll của N1; AC-16 (N2) kiểm cả scroll (BR-09/BR-27 → N1/N4) và double click; AC-17 (N2) phân biệt với kéo của N4; AC-06 (N2) kế thừa điểm zoom của N1.

**Cảnh báo rủi ro đếm:** AC-05 và AC-22 là hai AC **không thể có phần phủ "không Chờ"** đúng nghĩa trước khi Q-02 / Q-03 đóng (mục 5.2, 4.2). Writer có thể tách AC-05 thành (i) case chuỗi mức + "không cuộn hội thoại, không zoom trang, không đóng" **không Chờ** và (ii) case "chi tiết đang trỏ giữ vị trí, không căn mép" **`Chờ Q-02`**; phần (i) **không được** ghi là phủ trọn AC-05 trong ma trận.

### 1.4 Giả định minh bạch

Không có giả định áp chung cho cả nhóm (không dùng `Chờ` hàng loạt). Chỉ các giả định `[giả định Q-nn]` sau áp ở cấp case, ghi nguyên câu điều kiện *"Nếu BA/Dev chốt khác thì case này đổi/bỏ"*:

| Q | Giả định áp trong case | Phạm vi |
|---|---|---|
| **Q-01** (một phần) | **Chuột bánh xe nấc cứng**: 1 notch = 1 wheel event (|`deltaY`| chuẩn của trình duyệt) = 1 mức; hướng "scroll lên" = `deltaY < 0`. Playwright `mouse.wheel(0, -100)` = 1 nấc. Trackpad / chuột mượt / quán tính / cộng dồn / Natural scrolling → `Chờ Q-01` | N1, N3 (case chuột nấc cứng không Chờ) |
| **Q-05** | Double click nhận bằng sự kiện `dblclick` của trình duyệt (thời gian do OS/trình duyệt); biên (triple click, hai click xa nhau) `ĐO & GHI` | N2 |
| **Q-07** (một phần) | Ảnh nguồn nhỏ nhân 1,5 × kích thước hiển thị ban đầu (đọc literal AC-15), có thể vượt kích thước tự nhiên; mức 2–4 của ảnh nhỏ → `Chờ Q-07` | N2 |
| **Q-13** | Dung sai: kích thước ±1 px (CAV D5-1), vị trí điểm đánh dấu ±2 CSS px (QA đặt tạm, ghi rõ trong case); zoom trang ≠ 100% `ĐO & GHI` | N1–N3 |
| **Q-14** | Chỉ **chuột trái** kích hoạt (theo BR-23); chuột phải/giữa `ĐO & GHI` (assert không crash, không đóng ngoài ý muốn) | N2, N4 |
| **Q-15** | Chỉ assert **trạng thái cuối khi đã ổn định**; thao tác chồng/giữa transition là exploratory `ĐO & GHI` | N1–N3, X |
| **Q-17** | "Ảnh" = hộp bao của ảnh đang hiển thị (đã xoay); "vùng tối" = phần còn lại trừ phần tử điều khiển; PNG trong suốt và khoảng trống quanh nút `ĐO & GHI` | N2, N4, N5 |
| **Q-19** | Click vùng tối đóng viewer giống icon Đóng: trả focus về ảnh đã mở (CR:141); `ĐO & GHI` | N4, N7 |
| **Q-21** | Dùng tin nhắn ảnh gửi **trước** build có CRNR làm dữ liệu "tin nhắn cũ" | N6 |
| **Q-22** | "Vị trí con trỏ giữ nguyên" đọc là **chi tiết dưới con trỏ giữ nguyên vị trí trên màn hình** | N1, N2 |

Q-02 và Q-03 **không** có giả định: phần chưa suy ra được là `Chờ`; phần suy ra được (con trỏ gần tâm vùng xem, ảnh chưa chạm mép; kéo ảnh phóng to thả **trong ảnh**; chỉ assert "không đóng viewer" khi thả vùng tối) viết ngay. Không có Q nào là "chặn toàn cục".

### 1.5 Thiết kế theo nhóm

**(a) N1 / N3 — State-transition theo bảng mức zoom.** Chuỗi mức (CRNR:53): **0,5 → 0,75 → 1 → 1,25 → 1,5 → 2 → 3 → 4** (8 mức, mức 1 = tỷ lệ hiển thị ban đầu **tại góc hiện hành**, Đ-08). Bảng chuyển mức, mỗi ô là một ô thiết kế (writer chọn đại diện, **bắt buộc đủ biên**):

| Mức hiện tại | Scroll lên (1 nấc) | Scroll xuống (1 nấc) | Double click | Icon Phóng to / Thu nhỏ | Nguồn |
|---|---|---|---|---|---|
| **0,5** (min) | → 0,75 (AC-09[2]) | **giữ 0,5**, không đổi vị trí, không cuộn hội thoại, không zoom trang (AC-09[1]) | → 1 (AC-12[1], gồm mức tối thiểu) | Thu nhỏ **disable**, Phóng to enable | BR-08, BR-13 |
| **0,75** | → 1 | → **0,5** | → 1 | cả hai enable | BR-02, BR-13 |
| **1** | → 1,25 (AC-01[1]) | → 0,75 (AC-01[2]) | → **1,5** (AC-11[1]) | cả hai enable | BR-02, BR-12 |
| **1,25** | → 1,5 | → 1 | → 1 | cả hai enable | BR-02, BR-13 |
| **1,5** | → 2 (AC-13[1]) | → 1,25 | → 1 (AC-11[2]) | cả hai enable | BR-13, BR-16 |
| **2** | → 3 | → 1,5 (AC-13[2], sau scroll lên từ 1,5) | → 1 | cả hai enable | BR-13 |
| **3** | → **4** | → 2 | → 1 | cả hai enable | BR-02, BR-13 |
| **4** (max) | **giữ 4**, giữ vị trí, không cuộn, không zoom trang (AC-10[1]) | → **3**, Phóng to enable lại (AC-10[2]) | → 1 (AC-12[2], gồm mức tối đa) | Phóng to **disable**, Thu nhỏ enable | BR-08, BR-13 |

Biên bắt buộc: **0,5 ↔ 0,75** (vào/ra mức min, icon Thu nhỏ disable/enable lại) và **3 ↔ 4** (vào/ra mức max, icon Phóng to disable/enable lại); **scroll vượt biên nhiều nấc** (≥ 3 nấc liên tiếp tại 0,5 / tại 4) vẫn không cuộn hội thoại, không zoom trang (BR-10 "kể cả ở biên"); đi **trọn chuỗi** 0,5 → 4 và 4 → 0,5 từng nấc. Mỗi ô lặp với **ảnh đã xoay** (AC-04, AC-11 góc ban đầu và đã xoay, BR-06/BR-15: giữ góc xoay, không reset).

Điểm zoom (BR-03, BR-14): kiểm "chi tiết dưới con trỏ giữ nguyên vị trí" bằng **ảnh lưới toạ độ** (mục 3.2): chụp màn hình/đọc toạ độ ô lưới dưới con trỏ **trước và sau**; dung sai ±2 CSS px. Partition vị trí con trỏ: (i) gần tâm vùng xem, ảnh chưa chạm mép → viết ngay; (ii) **lệch tâm / sát mép ảnh / ảnh nhỏ / vừa vùng xem / ảnh tràn rồi hở mép** → `Chờ Q-02`; (iii) đổi vị trí con trỏ giữa các nấc (AC-02[2]) → viết ngay (điểm zoom mới). Giữ con trỏ nhiều nấc (AC-02[1]) → viết ngay với con trỏ gần tâm.

**Sự kiện trung tính (BR-05, AC-03):** hover/di chuyển không scroll không kéo → mức, kích thước, vị trí ảnh không đổi (so ảnh chụp trước/sau).

**(b) N2 / N4 — Decision table thao tác × khởi điểm.** Chiều: **thao tác** {click đơn · double click · giữ-kéo rồi thả · scroll} × **khởi điểm** {ảnh · vùng tối · nút chuyển ảnh · toolbar (xoay/zoom/…) · thumbnail · icon Đóng} × **điểm thả** (với giữ-kéo) {trong ảnh · vùng tối · ngoài cửa sổ}. Kỳ vọng theo spec (ô `Chờ`/`ĐO & GHI` ghi rõ Q):

| Thao tác | Khởi điểm → thả | Kỳ vọng | Nguồn | Trạng thái case |
|---|---|---|---|---|
| Click đơn | ảnh | không zoom, **không đóng** viewer | AC-17[1], BR-17, BR-26 | viết ngay |
| Click đơn | vùng tối (bắt đầu + kết thúc tại vùng tối) | **đóng**; giữ hội thoại/vị trí cuộn/nội dung soạn; không kích hoạt nút/link phía sau | AC-19, BR-19…22 | viết ngay |
| Click đơn | toolbar / thumbnail / nút chuyển | thực hiện chức năng, **không** tính là click vùng tối | AC-20, BR-26 | viết ngay |
| Click đơn | icon Đóng | đóng theo chức năng icon | AC-20 | viết ngay |
| Double click | ảnh (mức 1) | → 1,5 tại con trỏ, **một lần** | AC-11[1], BR-12, BR-17 | viết ngay |
| Double click | ảnh (mức ≠ 1) | → 1 tại con trỏ | AC-12, BR-13 | viết ngay |
| Double click | vùng tối | không zoom; click tại vùng tối đóng theo 5.3; **click thứ hai rơi xuống hội thoại phía sau?** | AC-16[2], BR-18, BR-22 | "không zoom" viết ngay; **click thứ hai `Chờ Q-06` + `ĐO & GHI`** |
| Double click | nút chuyển ảnh / toolbar / thumbnail | không zoom; thành phần xử lý theo chức năng | AC-16[2], AC-26[2], BR-39 | "không zoom" viết ngay; số lần chức năng chạy (2 click) `Chờ Q-06` |
| Giữ-kéo → thả | ảnh phóng to (có phần khuất) → trong ảnh | giữ vị trí vừa kéo (giới hạn hiện có), không đóng | AC-21[1][2], BR-23 | viết ngay |
| Giữ-kéo → thả | ảnh phóng to → **vùng tối** | không đóng; **vị trí sau thả**: giữ (AC-21[3]) hay trở về (AC-22[3])? | AC-21[3] vs AC-22[3] (Đ-04b) | "không đóng" viết ngay; **vị trí `Chờ Q-03`** |
| Giữ-kéo "cả ảnh" trong vùng tối | ảnh vừa vùng xem / điểm nhấn ở đâu | ảnh theo con trỏ rồi **trở về** vị trí trước kéo; không đóng | AC-22[1][2][3], BR-24 | **toàn bộ `Chờ Q-03`** (điều kiện zoom, điểm nhấn xuống chưa chốt) |
| Giữ → thả | **ảnh → vùng tối** (nhấn trên ảnh) | **không đóng**; không tính là click vùng tối | AC-23, BR-25 | "không đóng" viết ngay; vị trí sau thả `Chờ Q-03` |
| Nhấn **ở vùng tối**, rê, thả ở vùng tối (< / ≥ 4 px) | vùng tối → vùng tối | đóng hay không? | BR-21 chưa nói quãng đường | `Chờ Q-04` |
| Nhấn ở vùng tối, thả ở ảnh/toolbar/nút/thumbnail | vùng tối → phần tử | không phải click vùng tối? | BR-21 | `Chờ Q-04` |
| Giữ-kéo → thả ngoài cửa sổ / mất focus | ảnh → ngoài | kết thúc kéo, không đóng ngoài ý muốn | CR:129 | `ĐO & GHI` (Q-04 e) |
| Scroll | ảnh | zoom 1 nấc tại con trỏ | AC-01, BR-02 | viết ngay (chuột nấc cứng) |
| Scroll | vùng tối / toolbar / thumbnail / nút | không zoom, **không đóng** viewer; **cuộn hội thoại phía sau? thumbnail cuộn?** | AC-16[1], BR-09, BR-27, BR-39 | "không zoom/không đóng" viết ngay; cuộn hội thoại `Chờ Q-12` + `ĐO & GHI` |
| Giữ-kéo | ảnh → "double click"? | không nhận thành double click; xử lý như kéo | AC-17[2], BR-17 | viết ngay (chuỗi click–kéo–click ngưỡng 4 px, `flaky-risk` → lặp ≥ 3) |

Ngưỡng 4 CSS px (CR:128): kéo **< 4 px** vẫn là click; **≥ 4 px** là kéo — chỉ **kế thừa** cho kéo trên ảnh; áp cho vùng tối = giả định `Chờ Q-04 (c)`. Boundary: 3 px / 4 px / 5 px trên ảnh rồi thả (ở ảnh, ở vùng tối).

**(c) N3 — Đồng bộ ba cách zoom.** Chuỗi hai cách liền nhau, mỗi cách đặt điểm zoom khác nhau: **scroll = vị trí con trỏ; icon = tâm vùng xem** ("trừ giới hạn vị trí", CR:111; BR-07). Pairwise {scroll, icon Phóng, icon Thu, double click} × {thứ nhất, thứ hai}: scroll→icon (AC-07), icon→scroll (AC-08), double click→scroll (AC-13), double click→icon (AC-14), scroll→double click, icon→double click, double click→double click (AC-06: điểm A rồi điểm B), và chuỗi 3 cách trộn. Với mỗi bước: mức mới đúng, **hai icon enable/disable đúng** (cả hai enable ở 1,5 và 1 — BR-16), "tiếp tục từ mức vừa đạt". Điểm zoom của icon sau chuỗi con trỏ lệch tâm → `Chờ Q-02 (d)`.

**(d) Môi trường — Pairwise (mục 3.1).** Tham số: Trình duyệt {Chrome, Edge, Firefox, Safari} · Hệ điều hành {Windows, macOS} · Thiết bị vào {chuột nấc cứng, trackpad} · DPR {1, 2} · Zoom trang {100%, ≠ 100%} · Cửa sổ {thường, nhỏ}. **Bộ "smoke core" chạy lặp theo pairwise** (≈ 8–10 case): AC-01, AC-09, AC-10, AC-11, AC-12, AC-19, AC-23, AC-24 (đo 52×52). Case còn lại chạy ở cấu hình **chính**.

### 1.6 Ma trận regression (N7, nhóm B, `[QA BỔ SUNG]`, không tính phủ CRNR)

Spec cha **chưa có test case nào** (INTAKE §1) → phần kế thừa **viết mới** ở tầng smoke + biên; không có suite có sẵn để chạy lại.

| Mã | Nội dung | Spec đối chiếu | Ưu tiên | Ghi chú |
|---|---|---|---|---|
| **R1** | **Icon Phóng to/Thu nhỏ** vẫn theo tâm vùng xem, chuỗi mức, disable ở 0,5/4; **Xoay** vẫn reset mức 1 theo góc mới + căn giữa; **kéo** vẫn ngưỡng 4 px, giới hạn toạ độ ("không tạo khoảng trống ở mép khi ảnh còn nội dung vượt khung"), con trỏ bàn tay mở/nắm | CR:96, :105-111, :116-132; BR-07 | Blocking | Đ-03: kéo có giới hạn (spec cha) vs zoom scroll không clamp (CRNR) → ca giao nhau `Chờ Q-02` (c) |
| **R2** | **Đóng viewer:** icon Đóng; **ESC** một lần đóng viewer giữ đoạn chat, không thoát đoạn chat; ESC khi tooltip hiện; ESC khi modal mở chỉ đóng modal | ESC:11, :19-23, :27; CR:136-141, :214; BR-37 | Blocking | CRNR không nhắc ESC → kế thừa nguyên (Đ-09) |
| **R3** | **Chuyển ảnh:** nút trước/sau và **thumbnail** theo logic hiện có; ảnh đầu/cuối; chuyển ảnh **reset** zoom/vị trí (CR:108) | CR:163, :169-170; CAV AC-33; BR-28 | Blocking | Hành vi đầu/cuối `ĐO & GHI` (Q-09, CAV Q-02 còn mở) |
| **R4** | **Modal Chuyển tiếp** mở từ viewer: chặn tương tác phía sau, Esc chỉ đóng modal, đóng modal quay về đúng ảnh/trạng thái | CR:210-214; BR-35…37 (N6) | Cao | Kiểm lớp tương tác ở N6; R4 chỉ smoke luồng đầy đủ |
| **R5** | **Ảnh thu hồi** mở viewer, hiển thị màu nguồn; **cùng bộ thao tác kể cả thao tác mới CRNR** (suy từ Đ-10); thu hồi khi đang xem → giữ mức zoom/vị trí | TH:15, :23-24, :100-112, :146, :215 | Cao | Nền xám cho nút chuyển ảnh (ảnh nguồn đen trắng, TH:96) |
| **R6** | **Hội thoại phía sau:** vị trí cuộn và nội dung đang soạn giữ nguyên sau mọi cách đóng; không kích hoạt nút/link phía sau (rủi ro: click thứ hai của double click ở vùng tối rơi xuống hội thoại) | BR-22, AC-19; CR:141 | Blocking | Phần click thứ hai `Chờ Q-06` |
| **R7** | **Hiển thị nút chuyển ảnh** trên nền sáng/tối/xám/thu hồi; hover/active/focus/disabled không vỡ | BR-28, BR-29; Q-08 | Cao | Ảnh chụp so sánh; ngưỡng số `Chờ Q-08` |
| **R8** | **Zoom trang trình duyệt** không bị viewer ghi đè (Ctrl +/−); zoom trang = resize, giữ mức zoom ảnh | CR:113, AC-26 (CR:247); CAV D9-1 | Trung bình | Ctrl+scroll `Chờ Q-11` (Đ-05) |

Chạy lại **R1, R2, R3, R6** sau mỗi lần Dev sửa. Case N7 **không** được dùng để đóng AC/BR của CRNR.

## 2. Test types áp dụng

Intake: `lane = normal`, flags `regression-scope`, `flaky-risk`; **không** hard gate. `testDepth` = Happy + Edge + Error đủ mọi AC (mọi bước `[n]`) và mọi BR + exploratory (`flaky-risk`); không bắt buộc automation regression, không cần confirm scope.

| Type | Có? | Ghi chú |
|---|---|---|
| Acceptance (theo AC) | ✅ | Mỗi bước `[n]` của AC-01…AC-27 ≥ 1 case; nhóm N1–N6. 27/27 AC phải có ≥ 1 case **không Chờ** (điều kiện exit, mục 4.2); BR-30 có case đo riêng |
| System / E2E | ✅ | Viewer là máy trạng thái (mức × vị trí × góc xoay × ảnh đang xem × lớp trên cùng): (1) chuỗi **scroll ↔ icon ↔ double click ↔ xoay ↔ kéo ↔ chuyển ảnh** (N3); (2) modal Chuyển tiếp phía trên viewer (AC-27); (3) đóng viewer giữ hội thoại/cuộn/nội dung soạn (AC-19). Không có `cross-service-e2e` (thuần client) |
| Regression | ✅ | `regression-scope`: N7 / R1–R8 (mục 1.6); nhóm B, **không tính phủ CRNR**; chạy lại R1/R2/R3/R6 sau mỗi lần sửa |
| Exploratory | ✅ | `flaky-risk`. Charter: (1) **scroll liên tục / quán tính / chuột mượt** (Q-01, `ĐO & GHI`); (2) **double click sát biên ảnh**, triple click, hai click xa nhau (Q-05); (3) **thao tác chồng**: scroll/double click khi đang giữ chuột, trong lúc xoay/zoom transition, nhấn Esc/chuyển ảnh/mở modal giữa lúc đang kéo (Q-15); (4) **Ctrl/Shift+scroll, scroll ngang, pinch trackpad** (Q-11); (5) **chuột phải/giữa** ở ảnh và vùng tối (Q-14); (6) **kéo ra ngoài cửa sổ**, mất focus giữa chừng; (7) **ảnh bất thường:** GIF/WebP/APNG, PNG trong suốt (hit-test Q-17), ảnh rất nhỏ (50×50), ảnh rất dài, EXIF xoay (Q-16); (8) **zoom trang ≠ 100%, DPR 1,25/1,5**, cửa sổ rất nhỏ chồng nút/thumbnail/toolbar (Q-10); (9) click vùng tối khi tooltip đang hiện, focus sau đóng (Q-19); (10) mở viewer ở ảnh đầu/cuối rồi bấm nút chuyển (Q-09); (11) double click vùng tối rồi quan sát hội thoại phía sau (Q-06). Kết quả = ghi nhận + câu hỏi mới, không assert |
| Accessibility (a11y) | ✅ | **Chỉ phần spec có:** tương phản và nhìn thấy nút chuyển ảnh (BR-29, AC-24) trên ảnh sáng/tối/nhiều chi tiết/xám; vùng bấm 52×52, mũi tên 24 px (BR-30). **Không** có yêu cầu phím tắt/bàn phím mới (CRNR:39) → không viết case a11y bàn phím ngoài hồi quy ESC/Đóng (R2). Ngưỡng tương phản số (vd 3:1) **không tự đặt** → `Chờ Q-08`; chạy axe (Playwright) trên viewer, ghi findings, không assert cứng |
| Perf-smoke | ☐ | Spec **không** có tiêu chí hiệu năng ("mượt" không được yêu cầu) → không tạo case perf. Nếu quan sát giật lag khi scroll liên tục → ghi vào exploratory (charter 1) |
| Unit / Integration / Contract | ☐ | **Dev sở hữu** — KHÔNG in-scope |

## 3. Môi trường + dữ liệu

### 3.1 Môi trường

- **Env (theo config inline):** local / staging / uat. Chạy chính = **staging** (cần dữ liệu hội thoại ≥ 3 ảnh, ảnh thu hồi, tin nhắn ảnh cũ); **uat** smoke core + sign-off; **local** chỉ cho kiểm UI nếu Dev cung cấp dữ liệu giả.
- **Chưa có thông tin:** URL env, build, Dev assignee, thời điểm release CRNR so với spec cha (Q-23b). Chặn **thực thi**, không chặn viết case. Ghi build/commit và version spec (CRNR Approved 15/10/2026 + spec cha v1.1) vào mọi run.
- **Phạm vi:** **web desktop** (CRNR:28). Cảm ứng/app **ngoài phạm vi** (CRNR:38).

**Ma trận (đề xuất, chờ BA duyệt Q-20):**

| Mã | Trình duyệt / OS | Thiết bị vào | DPR | Zoom trang | Cửa sổ | Vai trò |
|---|---|---|---|---|---|---|
| **E1 (chính)** | Chrome · Windows | **chuột bánh xe nấc cứng** | 1 | 100% | thường | Chạy **toàn bộ** case viết ngay (ưu tiên, không phụ thuộc Q-01) |
| E2 | Chrome · macOS (Retina) | chuột nấc cứng | 2 | 100% | thường | Smoke core; DPR 2 (đo toạ độ làm tròn) |
| E3 | Firefox · Windows | chuột nấc cứng | 1 | 100% | thường | Smoke core (`wheel` `deltaMode` line khác Chrome) |
| E4 | Edge · Windows | chuột nấc cứng | 1 | 100% | thường | Smoke core |
| E5 | Safari · macOS | chuột nấc cứng | 2 | 100% | thường | Smoke core (wheel/dblclick khác Chromium) |
| E6 | Chrome · Windows | chuột nấc cứng | 1 | **125% / 150%** (≠ 100%) | thường | BR-10, Q-13 (`ĐO & GHI` phần toạ độ) |
| E7 | Chrome · Windows | chuột nấc cứng | 1 | 100% | **nhỏ** | BR-32 / AC-25 resize (một phần `Chờ Q-10`) |
| **E8** | Chrome / Safari · macOS | **trackpad** (quán tính, Natural scrolling bật/tắt) | 2 | 100% | thường | **`Chờ Q-01`**; chạy tay để `ĐO & GHI` |

- **Chuột bánh xe nấc cứng = ưu tiên, viết ngay** (mục 1.4 giả định Q-01). **Trackpad / chuột mượt (smooth scrolling) / quán tính = `Chờ Q-01`**: Playwright `mouse.wheel` **không tái tạo được** quán tính thật → case trackpad cần máy thật, chạy tay.
- **Hệ điều hành:** Safari chỉ macOS, Edge chủ yếu Windows → cặp trình duyệt × OS là **ràng buộc** của pairwise, không sinh tổ hợp vô nghĩa.
- Cửa sổ nhỏ: chỉ ≥ kích thước tối thiểu hỗ trợ của sản phẩm (Q-10 c chưa nêu); 390 px chỉ `ĐO & GHI` (CAV/02 §10).

### 3.2 Bộ dữ liệu

> Dữ liệu giả, hội thoại riêng của team test. KHÔNG dùng hội thoại/khách thật hoặc tài khoản production.

**Bộ ảnh test (`qa-test-data`)** — đặt tên tạm để tham chiếu trong case:

| ID | Mô tả | Dùng cho |
|---|---|---|
| **IMG-GRID** | Ảnh **lưới toạ độ** có mốc chi tiết dễ nhận (ô đánh số, chấm màu ở góc và lệch tâm, chữ nhỏ), kích thước **lớn** (thu vừa vùng xem) | "Chi tiết dưới con trỏ giữ nguyên vị trí" (BR-03, BR-14; AC-02, 05, 06, 11, 12); AC-04 (đã xoay + kéo) |
| **IMG-BIG** | Ảnh nguồn **lớn** (vd ≥ 4000 px), thu vừa vùng xem khi mở | AC-15 (ảnh lớn), AC-18 (Slow 3G), AC-10 (zoom 4) |
| **IMG-SMALL** | Ảnh nguồn **nhỏ**, nằm vừa vùng xem sẵn; cặp **IMG-TINY** 50×50 | AC-15 (ảnh nhỏ, Q-07), exploratory |
| **IMG-LIGHT / IMG-DARK / IMG-BUSY** | Nền **sáng** (trắng, mũi tên sáng khó thấy), nền **tối**, **nhiều chi tiết**; cả ba ở dạng **ảnh lớn** đè lên khu vực nút chuyển ảnh | AC-24, AC-25 (đo nhìn thấy rõ BR-29); R7 |
| **IMG-GREY** | Ảnh nền xám trung tính | Thêm cho tương phản (R7) |
| **IMG-PORT / IMG-LAND** | Ảnh dọc, ảnh ngang | Vùng xem lệch tỉ lệ, hộp bao sau xoay (Q-17 b) |
| **IMG-EXIF** | Ảnh có EXIF xoay | Hiển thị mức 1 theo góc ban đầu |
| **IMG-PNGT** | PNG có vùng trong suốt | Hit-test vùng tối vs ảnh (Q-17 a), `ĐO & GHI` |
| **IMG-GIF / IMG-WEBP** | GIF, WebP (động nếu có) | Q-16, `ĐO & GHI` |
| **IMG-RECALL** | **Ảnh đã thu hồi** (hiển thị màu nguồn; có bản nguồn đen trắng) | R5, N7, nền xám cho nút chuyển |
| **IMG-OLD** | Ảnh trong **tin nhắn cũ** (gửi trước build CRNR) | §7 (Q-21), N6 |

**Hội thoại:**
- Hội thoại **≥ 3 ảnh** (gồm IMG-LIGHT, IMG-DARK, IMG-BUSY **ở giữa danh sách** để không phụ thuộc đầu/cuối, Q-09) — AC-24.
- Hội thoại **≥ 5 ảnh** có ảnh đầu và cuối rõ ràng (R3, `ĐO & GHI` đầu/cuối).
- Hội thoại có **nội dung đang soạn** trong ô nhập + **vị trí cuộn** lệch khỏi đáy (AC-19, BR-22, R6) — mỗi case đóng viewer ghi lại trước/sau.
- Hội thoại có **nút/liên kết/ảnh/tin nhắn khác ở phía sau vùng tối** (R6: click thứ hai rơi xuống).
- Hội thoại cho **modal Chuyển tiếp** (AC-27): có thể chọn ≥ 1 nơi nhận; **không gửi thật** tới khách (Huỷ modal trong case).
- Hội thoại có **ảnh thu hồi** và **ảnh tin nhắn cũ**.
- **Tạo "ảnh đang tải/lỗi" (AC-18):** DevTools throttling **Slow 3G** + IMG-BIG (đang tải); **chặn URL ảnh** (DevTools request blocking / `route.abort`) hoặc ảnh 404 (tải lỗi). Mỗi trường hợp **độc lập, từ trạng thái đầu** (Given AC-18). Tải **muộn sau khi đóng** (BR-34): gỡ throttle/chặn sau khi đóng viewer rồi kiểm viewer **không tự mở lại**.

### 3.3 Cách đo / đọc trạng thái (UI không có nhãn %)

- **Đọc mức zoom (UI không có nhãn %, CRNR:39):** (1) **ưu tiên** thuộc tính **`data-zoom` / `data-rotate`** do Dev gắn (CAV Q-13 **còn mở, CRNR phụ thuộc nhiều hơn** — mọi AC đều nêu mức) → **ghi là phụ thuộc Dev**; (2) **fallback** khi chưa có: `getBoundingClientRect` của ảnh, hệ số = chiều rộng (hoặc cao, theo góc xoay) render / chiều rộng ở mức 1 **của chính ảnh đó và của build đang test** (Q-10: cơ sở mức 1 có thể đổi), dung sai **±1 px** (CAV D5-1). Mức 1 được đo **ngay sau mở ảnh**, ghi vào case.
- **Đo điểm zoom:** đặt con trỏ trên một mốc của IMG-GRID, ghi toạ độ mốc **trước** (màn hình, CSS px) → scroll/double click → ghi toạ độ mốc **sau**; chênh ≤ ±2 CSS px (Q-13). Chụp màn hình trước/sau làm evidence; Playwright: `locator.boundingBox()` của phần tử mốc nếu ảnh vẽ bằng DOM; nếu ảnh là `<img>` thì so pixel/đối chiếu ô lưới qua screenshot.
- **Đo nút chuyển ảnh:** `getBoundingClientRect` của phần tử nút = **52×52 CSS px**, mũi tên **24 px** (BR-30; Đ-07: CR:169 40 px/20-24 px không mâu thuẫn). Đo trước và sau zoom/xoay/kéo để chứng minh "không dịch/co giãn" (BR-32); đo vị trí tương đối sau resize.
- **Con trỏ trên "ảnh" vs "vùng tối":** xác định theo hộp bao của ảnh đang hiển thị (Q-17 giả định); chuẩn bị điểm test cố định (toạ độ so với góc khung) trong case.
- **Hội thoại không cuộn / zoom trang:** ghi `scrollTop` của danh sách tin nhắn và `window.visualViewport.scale`/`devicePixelRatio` trước-sau (BR-10).
- **Mô phỏng:** Playwright `mouse.wheel(0, ±100)` (1 lệnh = 1 wheel event), `dblclick`, `mouse.down/move/up` cho kéo; **không** dùng để chứng minh trackpad.
- `reportEvidence: true`: mọi run lưu screenshot/trace; ghi trình duyệt/OS/DPR/zoom trang/thiết bị vào, build.

### 3.4 Automation

- Định hướng theo config inline: **Playwright** (`e2eWeb`; wheel, dblclick, kéo, visual regression, axe).
- **Ứng viên automation (Phase 4):** N1 bảng mức zoom (data-driven mức × hướng, gồm biên 0,5/0,75/3/4); N2 double click từ mỗi mức × góc xoay; N3 chuỗi ba cách; N4 decision table (click/kéo/thả × khởi điểm — **lặp ≥ 3** vì `flaky-risk`); N5 đo 52×52/24 và visual regression nút trên IMG-LIGHT/DARK/BUSY; N6 modal + trạng thái đang tải/lỗi (`route`); R2 ESC/Đóng.
- **Manual:** trackpad/quán tính (E8), Safari/Firefox thật, DPR 2 thật, kéo ra ngoài cửa sổ, mất focus, đánh giá "nhìn thấy rõ" bằng mắt (BR-29), thao tác chồng (exploratory).
- Vòng này (Phase 2–3): viết plan + case; automation chỉ xác nhận ứng viên. Không dùng REST-assured/Karate (không API).

### 3.5 Phụ thuộc Dev / BA phải có trước khi **chạy**

| Phụ thuộc | Ai | Để chạy được | Ảnh hưởng nếu thiếu |
|---|---|---|---|
| **`data-zoom` / `data-rotate`** (CAV Q-13, còn mở) | **Dev** | Đọc mức/góc chính xác cho mọi case có mức | Dùng fallback đo kích thước (±1 px); case biên 0,75/3/1,25 kém tin cậy, flaky tăng |
| **Q-01** quy tắc nấc scroll, trackpad/liên tục, hướng cuộn, `deltaY` chuẩn | BA + Dev | Case trackpad/quán tính/cộng dồn | `Chờ`; chuột nấc cứng chạy theo giả định |
| **Q-02** vị trí ảnh sau zoom: hở mép/giới hạn | BA | Case lệch tâm/ảnh nhỏ/sau đó kéo/icon (AC-05, 06, 13, 15 phần vị trí) | `Chờ` |
| **Q-03** BR-24 + AC-21[3] vs AC-22[3] | BA | AC-22 toàn bộ, vị trí sau thả AC-21[3]/AC-23 | `Chờ`; **AC-22 không đạt 27/27** |
| Build + env + Dev assignee; thời điểm release; spec cha chưa cập nhật (Đ-01, Q-23) | Dev/BA | Mọi thực thi | — |
| Hội thoại seed (≥3 ảnh, thu hồi, tin nhắn cũ) + khả năng chặn request ảnh | Dev | N5, N6 | — |
| Q-06, Q-07, Q-08, Q-09, Q-10, Q-11, Q-12, Q-18, **Q-24** (vị trí tương đối cụm nút khi resize; BR-32/AC-25, TXAN_119 phần vị trí) | BA | Chỉ phần đổi kỳ vọng | Phần đó `Chờ` |
| Q-20 trình duyệt bắt buộc | BA | Ma trận E1–E8 | Ma trận mục 3.1 là **đề xuất** |

## 4. Entry / Exit criteria

### 4.1 Entry (execution)

Không có FEAT nên không có `deps.qa` (be.done + fe.done). Entry thực tế:

1. **Env + build:** URL env, build Dev báo xong CRNR; hội thoại/ảnh test theo mục 3.2; ghi version spec (CRNR Approved 15/10/2026 + CR v1.1) trong mỗi run. Spec đã Approved → **không** có điều kiện "Draft" như G034.
2. **Dữ liệu dựng được:** bộ ảnh (mục 3.2), hội thoại ≥3 ảnh, tin nhắn cũ, ảnh thu hồi, khả năng chặn request ảnh.
3. **Theo nhóm (thực thi):**
   - **N1, N2, N3, N5, N6, N7:** build + env + **chuột nấc cứng (E1)**; thực thi ngay các case viết ngay (giả định mục 1.4); `Chờ` thực thi khi Q có trả lời.
   - **N4:** case "không đóng", AC-19, AC-20, AC-21[1][2], AC-23 phần không đóng thực thi ngay; AC-22 và vị trí sau thả **sau Q-03**.
   - **E8 trackpad:** sau Q-01 hoặc chạy tay `ĐO & GHI`.
   - **Đo mức zoom:** sau khi Dev gắn `data-zoom`/`data-rotate` (hoặc chấp nhận fallback đo kích thước).
4. Dev/BA đã nhận **27 câu hỏi** (INTAKE §7). Ưu tiên gửi BA: **Q-03, Q-02, Q-01, Q-23**; Dev: `data-zoom`/`data-rotate`. Case `Chờ Q-nn` thực thi khi có trả lời; **không chờ** để thực thi case đã rõ.

### 4.2 Exit (sign-off)

- **AC coverage = 27/27 AC có ≥ 1 case KHÔNG `Chờ`** (đã thực thi, có evidence; mọi bước `[n]` có case). Case `Chờ Q-nn` không tính phủ. Sign-off cần mọi `Chờ` đã đóng và thực thi, hoặc user ghi nhận loại/hoãn rõ ràng (vd "oos" khi câu hỏi phụ thuộc open question chưa chốt). **Lưu ý:** **AC-22** (toàn bộ nằm trên đường chặn Q-03) và phần "lệch tâm" của **AC-05** (Q-02) **không thể đạt phủ không Chờ** trước khi Q đóng hoặc "oos"; writer tách case "không đóng viewer / chuỗi mức" (không Chờ) khỏi case "vị trí" (`Chờ`) để các AC liên quan (AC-21, AC-23, AC-02, AC-06, AC-13, AC-15) vẫn có phần phủ được.
- **BR coverage:** BR-01…BR-39 mỗi BR ≥ 1 case; **BR-30** có case đo (không AC).
- **Review (qa-reviewer) đạt ngưỡng `wiki/SCORING.md`:** total ≥ 85/100 (anti-hallucination 40% + chất lượng 60%), không must-fix/block (critical/high), ⑤ Contradiction = 5, không finding thiếu evidence; nếu không → `loop-back`.
- **Blocking severity pass = 100%; open critical defects = 0.** Blocking: N1 biên mức 0,5/4 (không cuộn hội thoại, không zoom trang), N2 (một lần xử lý), N4 (click vùng tối đóng đúng, **không đóng khi kéo/thả từ ảnh**; không kích hoạt nút phía sau), N6 (modal chặn viewer), R1/R2/R3/R6 (nhóm B).
- **Bổ sung theo intake:**
  - **Q chặn Q-01, Q-02, Q-03** đã đóng hoặc user chốt "oos"; Q-23 (đồng bộ spec cha) đã trả lời hoặc ghi nhận.
  - Mọi `ĐO & GHI` đã chạy và quan sát được ghi (không pass/fail).
  - Phần nhóm B (N7) **không** dùng để đóng AC/BR CRNR; defect nhóm B ghi nguồn `CR:`/`ESC:`/`TH:`.
  - Ma trận môi trường: **E1 chính** pass đầy đủ; smoke core pass ở E2–E5; E8 trackpad `ĐO & GHI` hoặc đã đóng Q-01.
- **Evidence đầy đủ** cho mọi case pass (screenshot trước/sau, toạ độ mốc, `data-zoom` hoặc số đo, trace; trình duyệt/OS/DPR/zoom trang/cửa sổ/build).

## 5. Rủi ro / lane

- **Lane:** `normal` (INTAKE-CRNR-TRINH-XEM-ANH; 2 flag, không hard gate; không cần gate xác nhận).
- **Flags:** `regression-scope`, `flaky-risk`. Không có `data-integrity`, `security-test`, `multi-tenant-isolation`, `cross-service-e2e` (thuần client, không đổi dữ liệu — CRNR:40, :160).
- **Hard gates chạm:** **không** (hard gate = 0).

### 5.1 Ảnh hưởng tới test focus

- **`regression-scope` →** nhóm B (N7/R1–R8): viết **mới** toàn bộ phần kế thừa vì spec cha chưa có case; **Đ-01**: không dùng case "cuộn chuột/nhấp đúp không zoom" của spec cha; ESC, thu hồi, modal giữ nguyên.
- **`flaky-risk` →** nấc scroll vs liên tục (BR-02), double click vs click đơn vs kéo (BR-17, BR-21, BR-25; ngưỡng 4 px), thả tại vùng tối (BR-23…25), click thứ hai của double click (BR-18/39): **lặp ≥ 3 lần**, assert trạng thái **cuối khi ổn định** (Q-15), ghi ngưỡng thực tế đo được; mô phỏng `mouse.wheel` ≠ trackpad thật.
- **Rủi ro lớn nhất = độ chính xác kỳ vọng** (nấc scroll, vị trí ảnh sau zoom, vùng tối/kéo), không phải hậu quả dữ liệu → xử lý bằng 3 Q chặn + ma trận môi trường, không bằng nâng lane.

### 5.2 Câu hỏi Q chặn (xem INTAKE §7, không chép lại)

| Q | Mức | Nhóm ảnh hưởng | Cách xử lý trong plan |
|---|---|---|---|
| **Q-01** nấc scroll / trackpad / hướng cuộn | **CHẶN nhóm** trackpad & scroll liên tục | N1, N3, E8, X | Chuột nấc cứng viết ngay (giả định mục 1.4); trackpad/quán tính/cộng dồn/Natural scrolling `Chờ Q-01`, không tính phủ |
| **Q-02** vị trí ảnh sau zoom (hở mép / giới hạn) | **CHẶN nhóm** vị trí ảnh | N1 (AC-02[2] lệch tâm, AC-04 hở mép, **AC-05**), N2 (AC-06, 11, 12, 15 vị trí), N3, R1 | Con trỏ gần tâm/ảnh chưa chạm mép viết ngay; lệch tâm/ảnh nhỏ/vừa vùng xem/hở mép/kéo-hoặc-icon sau đó `Chờ Q-02` |
| **Q-03** BR-24 "kéo cả ảnh trong vùng tối"; AC-21[3] vs AC-22[3] | **CHẶN nhóm** AC-22 và vị trí sau thả | N4 | AC-21[1][2], AC-23 (không đóng) viết ngay; **AC-22 toàn bộ** và vị trí sau thả AC-21[3]/AC-23 `Chờ Q-03` |
| Q-04, Q-06, Q-07, Q-08, Q-09, Q-10, Q-11, Q-12, Q-18, **Q-24** | MỘT PHẦN | Theo mục 1.3 cột Q liên quan; Q-24: N5 (BR-32, AC-25), TXAN_119 | Chỉ phần đổi kỳ vọng `Chờ Q-nn` (Q-24: phần vị trí tương đối cụm nút khi resize; phần còn lại của AC-25 viết bình thường) |
| Q-05, Q-13, Q-14, Q-15, Q-16, Q-17, Q-19, Q-20, Q-21, Q-22, Q-23, Q-25, Q-26, Q-27 | KHÔNG CHẶN | Mục 1.4 | `[giả định Q-nn]` hoặc `ĐO & GHI`, tính phủ bình thường |

Q gửi BA/Dev song song; trả lời sau → writer cập nhật case `Chờ` → đóng + tính phủ. Q cũ CR-ANH-VIEWER còn mở nhưng chạm CRNR: CAV Q-02 (thumbnail/đầu-cuối → Q-09), Q-03 (ảnh nhỏ vượt tự nhiên → Q-07), Q-08 (→ Q-18), Q-09 (→ Q-19), **Q-13 (`data-zoom`/`data-rotate`)**.

### 5.3 Rủi ro riêng

- **Spec cha cấm, CRNR yêu cầu (Đ-01)** và spec cha chưa cập nhật (Q-23): rủi ro Dev/QA đọc nhầm spec cha → case nhầm kỳ vọng. Mỗi case mang nhãn nguồn `CRNR:`.
- **"Không tự căn giữa/mép" (CRNR) vs "kéo giới hạn, không hở mép" (CR:126) (Đ-03):** mọi case vị trí sau zoom phụ thuộc Q-02; không tự chọn một đọc.
- **Kỳ vọng "nhìn thấy rõ" không có số** (BR-29): chỉ kiểm bằng ảnh chụp so sánh; Q-08.
- **Mức 1 phụ thuộc cơ sở vùng xem** (Đ-06/Q-10: nút đè ảnh có đổi vùng xem?) → đo hệ số trên build thực tế.
- **Flaky tự động hoá** (wheel/dblclick/kéo) và **không tái tạo được trackpad**.
- **Khó dựng:** ảnh đang tải/lỗi (cần throttle/chặn), `data-zoom`/`data-rotate` (Dev), hội thoại thu hồi/tin nhắn cũ.
- **Chưa biết build/trạng thái dev; mã yêu cầu CRNR là "—"; change log trống** (CRNR:164-166).

## 6. Liên kết

- Test cases: `wiki/qa/test-cases/CRNR-TRINH-XEM-ANH.md` (Phase 3; mã case `TXAN`)
- Test runs: `wiki/qa/test-runs/CRNR-TRINH-XEM-ANH_*.md`
- Intake: `wiki/qa/intake/INTAKE-CRNR-TRINH-XEM-ANH.md` (23 Q ở §7)
- Spec: `tailieu/[CRNR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh (1).md`
- Spec cha / liên quan: `tailieu/[CR] Bổ sung các thao tác đối với ảnh đang được mở ra xem trong đoạn chat (1).md` · `tailieu/[Zalo chat] Điều chỉnh lại hành vi hiển thị khi click nút ESC trong khi ảnh đang mở.md` · `tailieu/[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md`
- Phân tích spec cha: `wiki/qa/features/CR-ANH-VIEWER/` (01-requirement-analysis, 02-alignment-summary, cau-hoi-gui-BA)
- FEAT: **chưa tồn tại** — khi BA/orchestrator cấp mã yêu cầu, backfill `feature:` và tick row "Test plan".

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-02 | QA | Tạo test plan lần đầu (Phase 2) từ INTAKE-CRNR-TRINH-XEM-ANH: scope NR-01…03/CR-01, BR-01…BR-39, AC-01…AC-27 (mọi bước `[n]`), §7; nhóm A N1–N6 + nhóm B N7 + exploratory X với kỹ thuật (state-transition bảng mức zoom biên 0,5/0,75 và 3/4; decision table thao tác × khởi điểm; pairwise môi trường); giả định Q-01/05/07/13/14/15/17/19/21/22 ở cấp case; ma trận trình duyệt/DPR/zoom trang/thiết bị vào; bộ ảnh + cách đo mức zoom khi không có nhãn %; regression R1–R8; entry/exit (27/27 AC không Chờ + SCORING ≥85, AC-22 chờ Q-03); bảng Q chặn trỏ INTAKE. Không có FEAT nên bỏ verify claim, không tick §4.4. status Ready. |
| 2026-11-03 | QA | Đồng bộ với INTAKE đã lên 27 câu hỏi: đổi "23 câu hỏi" → 27 (Q-01…Q-27); thêm **Q-24** (MỘT PHẦN, vị trí tương đối cụm nút khi resize; BR-32/AC-25, TXAN_119 phần vị trí `Chờ Q-24`) vào các bảng Q một phần (mục quy ước, 1.3 N5, 3.5, 5.2); thêm Q-25…Q-27 vào nhóm KHÔNG CHẶN. Không đổi nội dung khác. |
