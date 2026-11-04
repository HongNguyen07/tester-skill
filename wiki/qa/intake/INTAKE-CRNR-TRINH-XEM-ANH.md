---
featureId: CRNR-TRINH-XEM-ANH
caseCode: TXAN
title: "[CR/NR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh"
sourceDoc: "tailieu/[CRNR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh (1).md (Approved 15/10/2026, BA Nguyễn Thị Phương Thảo, requested by AVZ - khách hàng, Priority Medium, 166 dòng)"
specDependencies: "tailieu/[CR] Bổ sung các thao tác đối với ảnh đang được mở ra xem trong đoạn chat (1).md (v1.1, 13/10/2026, BA Đỗ Văn An) · tailieu/[Zalo chat] Điều chỉnh lại hành vi hiển thị khi click nút ESC trong khi ảnh đang mở.md · tailieu/[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md"
createdBy: QA
createdAt: 2026-11-02
updatedBy: QA
updatedAt: 2026-11-02
phase: 1 — intake & classification (CHƯA có plan / case)
status: ok
lane: normal
---

# INTAKE — CRNR-TRINH-XEM-ANH Bổ sung thao tác và cải thiện hiển thị trình xem ảnh

> Phase 1 (qa-intake-classifier). CHƯA viết plan / case.
> Quy ước trích dẫn: `CRNR:<dòng>` = dòng trong `tailieu/[CRNR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh (1).md`. `CR:<dòng>` = dòng trong spec cha `tailieu/[CR] Bổ sung các thao tác đối với ảnh đang được mở ra xem trong đoạn chat (1).md` (v1.1). `ESC:<dòng>` = `tailieu/[Zalo chat] Điều chỉnh lại hành vi hiển thị khi click nút ESC trong khi ảnh đang mở.md`. `TH:<dòng>` = `tailieu/[CR] [Zalo chat] Thao tác đối với ảnh-file đã bị thu hồi (1).md`. `CAV:` = `wiki/qa/features/CR-ANH-VIEWER/` (01-requirement-analysis, 02-alignment-summary, cau-hoi-gui-BA). Mã `BR-xx` / `AC-xx` không có tiền tố là của CRNR (giữ số gốc); mã BR của spec cha do QA tự đánh ở `CAV/01` nên luôn viết kèm `CAV`.
> **Quy ước project đã áp dụng (kế thừa INTAKE-G034 / INTAKE-CR-LICH-SU-NHOM):** (1) không có `wiki/features/FEAT-*.md` và không có `.project-config.yml`; BR-01…BR-39 / AC-01…AC-27 / NR / CR trong CRNR là AC-source, không trả `blocked-no-ac`; featureId = `CRNR-TRINH-XEM-ANH` (id kebab, BA chưa cấp mã, CRNR:5 ghi ID "—"), mã case 4 chữ = `TXAN`; không claim, không tick §4.4. (2) File trong `tailieu/` là bản **duy nhất và hiện hành**; spec khác chưa chứa nội dung CRNR = **chưa cập nhật**, không phải thiếu file (nêu thành câu hỏi / điểm lệch cho BA). (3) QA test theo spec hiện hành; điểm chỉ có ở một spec ghi nhãn "nguồn: CRNR only". (4) Trục truy vết chính là **BR-01…BR-39** (giữ số gốc), AC-01…AC-27 giữ số gốc kể cả bước `[1]/[2]/[3]`. (5) Q chặn một nhóm case → case viết sẵn phần suy ra được, phần còn lại ghi `Chờ Q-nn`; Q chặn toàn cục → giả định minh bạch, không `Chờ` hàng loạt. (6) Lane normal: không có gate xác nhận, parent đi tiếp Phase 2.

## 1. Nguồn và AC-source (B1)

- **AC-source = CRNR** (Approved): §4 Request (NR-01, NR-02, NR-03, CR-01; CRNR:46-49), §5 Business Rules (BR-01…BR-39, chia 5 nhóm 5.1-5.5; CRNR:58-124), §6 Acceptance Criteria (AC-01…AC-27, dạng Given/When/Then, nhiều AC có bước `[1]/[2]/[3]`; CRNR:128-156), §7 Data Migration (CRNR:160). Đủ để suy ra kỳ vọng. **Không `blocked-no-ac`.**
- Spec thuần client (UI tương tác trên web desktop): không đổi dữ liệu, không API mới (CRNR:40 "không chỉnh sửa file ảnh nguồn", CRNR:160). QA **không** có tầng API để test; toàn bộ case là black-box qua trình duyệt.
- §8 Change Log **trống** (CRNR:164-166) nên không biết đã sửa qua mấy vòng; ID yêu cầu "—" (CRNR:5). Hỏi BA ở Q-23.
- CRNR là **thay đổi trên nền spec cha** (CRNR:34 "kế thừa toàn bộ logic … ngoại trừ các thay đổi được mô tả tại mục Request và Business Rules"). Test CRNR phải đọc cùng spec cha; phần kế thừa là regression, không tính là phạm vi mới.
- Nguồn có / không có trong `tailieu/`:

| Nguồn | Có? | Ghi chú |
|---|---|---|
| Spec cha CR v1.1 | Có | Không có ô Status; change log v1.1 ghi "Chưa thực thi kiểm thử" (CR:281). 3 wireframe WF-01…03 không có (CAV/01 §1) |
| Spec ESC | Có | 27 dòng, 3 AC (ESC:19-23). CRNR **không** nhắc ESC → kế thừa nguyên |
| Spec thu hồi | Có | TH:15 ("không click mở viewer") là **Current**; hành vi mới ở TH:23-24, :100-112 (cùng bộ thao tác, không viewer riêng) |
| Spec viewer "hiện hành" (thumbnail, điều hướng đầu/cuối) | **Không có** | Đã hỏi ở CAV Q-02, chưa có trả lời; CRNR BR-28 vẫn dựa vào "logic hiện tại" → Q-09 |
| Wireframe/Figma của CRNR | Không có | Không có hex/alpha cho nút chuyển ảnh → Q-08 |

- **Phân tích QA đã có cho spec cha:** `CAV/01-requirement-analysis.md`, `CAV/02-alignment-summary.md`, `CAV/cau-hoi-gui-BA.md` (14/10/2026). Cột "BA trả lời" của `cau-hoi-gui-BA.md` **còn trống toàn bộ**; `02-alignment-summary` gate **closed**, 4 điểm trọng yếu còn mở (Q-01, Q-04, Q-15, Q-16 của CAV, đều thuộc tải xuống / chuyển tiếp, không chạm CRNR). **Thư mục `CAV/` KHÔNG có test case**: chỉ có 01, 02 và `cau-hoi-gui-BA.md`, không có 03-test-design / 04-testcases; `wiki/qa/test-cases/` và `wiki/qa/test-plans/` cũng không có file nào cho CR-ANH-VIEWER. Nghĩa là **chưa có test case nền để hồi quy** cho viewer: phần kế thừa từ spec cha cũng phải được viết mới (ít nhất tầng smoke).
- Thuật ngữ kế thừa từ CAV: "viewer" = "trình xem ảnh" = "lightbox" (ESC:11); "vùng xem" = khung ảnh trừ toolbar, thumbnail, khoảng nút điều hướng (CR:98); "hệ số/mức" zoom = chuỗi 0,5→0,75→1→1,25→1,5→2→3→4 (CR:96; CRNR:53); "click nền" (CR:131) = "click vùng tối" (CRNR:94). Cách đo hệ số zoom bằng DevTools, dung sai ±1 px (CAV/02 D5-1); đề nghị Dev gắn `data-zoom` / `data-rotate` (CAV Q-13, **còn mở**, CRNR dùng nhiều hơn vì mọi AC đều nêu mức).

## 2. Trục truy vết

### 2.1 Request (NR/CR) — 4

| ID | Nội dung rút gọn | Dòng | BR | AC |
|---|---|---|---|---|
| NR-01 | Zoom bằng scroll tại vị trí con trỏ, đồng bộ với icon Phóng to/Thu nhỏ | CRNR:46 | BR-01…BR-10 | AC-01…AC-10 |
| NR-02 | Double click: mức 1 → 1,5; mức khác 1 → 1; tại vị trí con trỏ, không tự căn giữa | CRNR:47 | BR-11…BR-18 | AC-06, AC-11…AC-17 |
| NR-03 | Click vùng tối để đóng, phân biệt với giữ/kéo ảnh | CRNR:48 | BR-19…BR-27 | AC-16, AC-17, AC-19…AC-23 |
| CR-01 | Icon Ảnh trước/Ảnh sau luôn nhìn thấy trên nền ảnh sáng/tối/nhiều chi tiết; giữ nguyên logic nghiệp vụ nút | CRNR:49 | BR-28…BR-33 | AC-24…AC-26 |
| (xuyên suốt) | Trạng thái ảnh và lớp tương tác (đang tải/lỗi, modal phía trên) | §5.5 CRNR:115-124 | BR-34…BR-39 | AC-18, AC-26, AC-27 |

### 2.2 Business Rule (trục chính) — 39

Quy tắc chung §5 (CRNR:53, :55): giữ chuỗi mức 0,5→4, mức 1 = tỷ lệ hiển thị ban đầu khi mở ảnh; scroll và double click **không** tự căn giữa / căn chỉnh mép sau zoom; "các thao tác khác tiếp tục theo logic hiện có".

| BR | Nhóm | Nội dung rút gọn | Dòng | Request | AC phủ |
|---|---|---|---|---|---|
| BR-01 | 5.1 | Điều kiện scroll: ảnh đã tải, viewer là lớp trên cùng, con trỏ trên ảnh | CRNR:62 | NR-01 | Given của AC-01…AC-10 |
| BR-02 | | Scroll lên = phóng to, xuống = thu nhỏ; mỗi nấc 1 mức; không vượt biên | :63 | NR-01 | AC-01, AC-05 |
| BR-03 | | Điểm zoom = vị trí con trỏ; giữ con trỏ thì tiếp tục zoom tại đó; đổi vị trí thì đổi điểm zoom | :64 | NR-01 | AC-02, AC-05 |
| BR-04 | | Không tự căn giữa/căn mép sau scroll, kể cả khi thu nhỏ đến vừa vùng xem | :65 | NR-01 | AC-02[1], AC-05 |
| BR-05 | | Chỉ hover/di chuyển: ảnh không đổi | :66 | NR-01 | AC-03 |
| BR-06 | | Ảnh đã xoay/kéo: zoom theo ảnh đang hiển thị, giữ góc xoay, không reset | :67 | NR-01 | AC-04 |
| BR-07 | | Đồng bộ icon: dùng chung mức; scroll theo con trỏ, icon theo tâm vùng xem (logic hiện có) | :68 | NR-01 | AC-07, AC-08 |
| BR-08 | | Đạt giới hạn: icon disable/enable; scroll vượt biên không đổi mức/vị trí | :69 | NR-01 | AC-09, AC-10 |
| BR-09 | | Chỉ zoom khi con trỏ trên ảnh; vùng tối/toolbar/thumbnail/nút thì không | :70 | NR-01 | AC-16[1] |
| BR-10 | | Scroll trên ảnh: không cuộn hội thoại, không đổi zoom trang trình duyệt, kể cả ở biên | :71 | NR-01 | AC-01, AC-09[1], AC-10[1] |
| BR-11 | 5.2 | Điều kiện double click: ảnh đã tải, lớp trên cùng, trong phạm vi ảnh | :78 | NR-02 | Given của AC-11…AC-15 |
| BR-12 | | Ở mức 1 → 1,5 tại con trỏ | :79 | NR-02 | AC-11[1], AC-15[1] |
| BR-13 | | Mức khác 1 (nhỏ hơn hoặc lớn hơn, bất kể cách đã zoom) → 1 tại con trỏ | :80 | NR-02 | AC-11[2], AC-12, AC-15[2] |
| BR-14 | | Giữ chi tiết dưới con trỏ; không căn giữa; về mức 1 không đặt lại vị trí theo lần click đầu | :81 | NR-02 | AC-06, AC-11, AC-12 |
| BR-15 | | Giữ góc xoay | :82 | NR-02 | AC-06, AC-11, AC-12 |
| BR-16 | | Đồng bộ: mức dùng chung; mức 1,5 và 1 thì cả hai icon enable; tiếp tục scroll/icon từ mức vừa đạt | :83 | NR-02 | AC-11…AC-14 |
| BR-17 | | Mỗi double click xử lý một lần; click đơn không zoom; giữ/kéo không thành double click | :84 | NR-02 | AC-11[1], AC-17 |
| BR-18 | | Double click ngoài ảnh không zoom; click vùng tối đóng theo 5.3 | :85 | NR-02 | AC-16[2] |
| BR-19 | 5.3 | Điều kiện đóng: viewer đang mở, lớp trên cùng | :92 | NR-03 | Given AC-19 |
| BR-20 | | Vùng nhận đóng = nền tối trống xung quanh ảnh, không gồm ảnh/toolbar/thumbnail/nút | :93 | NR-03 | AC-19 |
| BR-21 | | Click phải bắt đầu và kết thúc tại vùng tối, không từ giữ/kéo ảnh | :94 | NR-03 | AC-19, AC-17[2] |
| BR-22 | | Sau đóng: giữ hội thoại, cuộn, nội dung soạn; không kích hoạt nút/link phía sau | :95 | NR-03 | AC-19, AC-18[3] |
| BR-23 | | Kéo ảnh phóng to (có phần khuất): giữ vị trí trong giới hạn hiện có; không đóng kể cả thả ở vùng tối | :96 | NR-03 | AC-21 |
| BR-24 | | Kéo cả ảnh trong vùng tối: ảnh di chuyển theo, thả thì trở về vị trí trước khi kéo; không đóng | :97 | NR-03 | AC-22 |
| BR-25 | | Nhấn giữ trên ảnh, thả ở vùng tối: không phải click vùng tối, không đóng | :98 | NR-03 | AC-23 |
| BR-26 | | Click ảnh/toolbar/thumbnail/nút chuyển: xử lý theo chức năng, không tính là click vùng tối | :99 | NR-03 | AC-20 |
| BR-27 | | Scroll tại vùng tối: không đóng | :100 | NR-03 | AC-16[1] |
| BR-28 | 5.4 | Phạm vi CR-01: chỉ đổi hiển thị; giữ vị trí, thứ tự, toàn bộ logic nút (điều hướng, enable/disable, đầu/cuối) | :107 | CR-01 | AC-24, AC-18[2] |
| BR-29 | | Nền tròn tối bán trong suốt, mũi tên sáng; nhìn rõ trên ảnh sáng/tối/nhiều chi tiết | :108 | CR-01 | AC-24 |
| BR-30 | | Nút/vùng bấm 52×52 CSS px, mũi tên 24 px | :109 | CR-01 | **Không có AC riêng** (đo ở AC-24/25) |
| BR-31 | | Icon trên lớp ảnh, không bị che khi ảnh lớn/phóng to/xoay/kéo | :110 | CR-01 | AC-25 |
| BR-32 | | Nút giữ vị trí/kích thước theo vùng xem; zoom/xoay/kéo không làm nút dịch/co giãn; resize cửa sổ giữ vị trí tương đối, không chồng thumbnail/toolbar | :111 | CR-01 | AC-25 |
| BR-33 | | Click nút chỉ thực hiện chức năng nút; scroll/double click tại nút không zoom ảnh phía dưới | :112 | CR-01 | AC-26 |
| BR-34 | 5.5 | Ảnh đang tải/lỗi: không zoom/kéo; vẫn đóng bằng icon Đóng, click vùng tối, chuyển ảnh; kết quả tải muộn không mở lại | :119 | NR-01/02/03 | AC-18 |
| BR-35 | | Modal phía trên: viewer không nhận scroll/double click/kéo/click vùng tối/click nút chuyển | :120 | tất cả | AC-27[1] |
| BR-36 | | Icon chuyển ảnh nằm trên lớp ảnh trong viewer, không nằm trên modal | :121 | CR-01 | AC-27[1] |
| BR-37 | | Đóng/hủy modal: không đóng viewer; trở về đúng ảnh và trạng thái | :122 | tất cả | AC-27[2] |
| BR-38 | | Con trỏ trên nút đè ảnh: nút nhận tương tác thay ảnh | :123 | CR-01 | AC-26[1] |
| BR-39 | | Scroll/double click tại nút: không zoom ảnh dưới; nút xử lý theo chức năng hiện có | :124 | CR-01 | AC-26[2], AC-16 |

BR không có AC riêng: **BR-30** (kích thước 52/24). BR-01, BR-11, BR-19 chỉ là điều kiện (Given). Mọi BR còn lại có ≥1 AC.

### 2.3 Acceptance Criteria — AC-01…AC-27 (giữ số gốc, bước `[n]` giữ nguyên)

| AC | Dòng | Scenario | BR | Request | Bước |
|---|---|---|---|---|---|
| AC-01 | CRNR:130 | Scroll phóng to/thu nhỏ ở mức 1 | BR-02, BR-03, BR-10 | NR-01 | [1] 1→1,25; [2] 1→0,75 |
| AC-02 | :131 | Giữ / đổi điểm zoom theo con trỏ | BR-03, BR-04 | NR-01 | [1], [2] |
| AC-03 | :132 | Hover, di chuyển con trỏ | BR-05 | NR-01 | — |
| AC-04 | :133 | Scroll trên ảnh đã xoay, đã kéo | BR-06 | NR-01 | — |
| AC-05 | :134 | Scroll thu nhỏ về vừa vùng xem rồi mức nhỏ nhất, không căn mép | BR-02, BR-03, BR-04 | NR-01 | — |
| AC-06 | :135 | Double click trở về mức 1 tại điểm B (sau 1,5 tại A) | BR-13, BR-14, BR-15 | NR-02 | — |
| AC-07 | :136 | Icon sau khi zoom bằng scroll (1,25 → 1,5 / 1,25) | BR-07 | NR-01 | [1], [2] |
| AC-08 | :137 | Scroll sau khi zoom bằng icon | BR-07 | NR-01 | [1], [2] |
| AC-09 | :138 | Scroll ở mức tối thiểu 0,5 | BR-08, BR-10 | NR-01 | [1] giữ; [2] → 0,75 |
| AC-10 | :139 | Scroll ở mức tối đa 4 | BR-08, BR-10 | NR-01 | [1] giữ; [2] → 3 |
| AC-11 | :140 | Double click 1 → 1,5 → 1, ở góc ban đầu và góc đã xoay | BR-11…BR-17 | NR-02 | [1], [2] |
| AC-12 | :141 | Double click khi mức khác 1 (nhỏ hơn / lớn hơn, gồm 0,5 và 4) | BR-13…BR-16 | NR-02 | [1], [2] |
| AC-13 | :142 | Scroll sau khi double click 1,5 | BR-07, BR-16 | NR-02 | [1] → 2; [2] → 1,5 |
| AC-14 | :143 | Icon sau khi double click 1,5 | BR-07, BR-16 | NR-02 | [1] → 2; [2] → 1,25 |
| AC-15 | :144 | Double click ảnh nguồn lớn và nhỏ | BR-12, BR-13, BR-14 | NR-02 | [1], [2] |
| AC-16 | :145 | Zoom ngoài vùng ảnh (vùng tối, toolbar, thumbnail, nút) | BR-09, BR-18, BR-27, BR-39 | NR-01/02/03 | [1] scroll; [2] double click |
| AC-17 | :146 | Phân biệt double click / click đơn / giữ-kéo | BR-17, BR-21 | NR-02/03 | [1], [2] |
| AC-18 | :147 | Ảnh đang tải, tải lỗi | BR-34 | NR-01/02/03 | [1], [2], [3] |
| AC-19 | :148 | Click vùng tối để đóng | BR-19…BR-22 | NR-03 | — |
| AC-20 | :149 | Click ảnh / toolbar / thumbnail / nút chuyển | BR-26 | NR-03 | — |
| AC-21 | :150 | Giữ vị trí sau kéo ảnh phóng to | BR-23 | NR-03 | [1], [2], [3] thả ở vùng tối |
| AC-22 | :151 | Trả ảnh về vị trí trước khi kéo cả ảnh trong vùng tối | BR-24 | NR-03 | [1], [2], [3] |
| AC-23 | :152 | Giữ chuột từ ảnh, thả tại vùng tối | BR-25 | NR-03 | — |
| AC-24 | :153 | Icon chuyển ảnh khi chuyển qua lại giữa ≥3 ảnh (sáng, tối, nhiều chi tiết) | BR-28, BR-29 | CR-01 | — |
| AC-25 | :154 | Icon chuyển ảnh khi zoom/xoay/kéo/resize cửa sổ | BR-31, BR-32 | CR-01 | — |
| AC-26 | :155 | Tương tác nút chuyển ảnh nằm trên ảnh | BR-33, BR-38, BR-39 | CR-01 | [1], [2] |
| AC-27 | :156 | Modal Chuyển tiếp mở phía trên viewer | BR-35, BR-36, BR-37 | CR-01 / tất cả | [1], [2] |

Tổng **27** AC. AC không có BR "mồ côi": cả 27 ánh xạ được. **Dữ liệu dẫn xuất:** AC-01…AC-27 sinh 39 bước `[n]` trên 18 AC, 9 AC không chia bước.

### 2.4 §7 Data Migration (CRNR:160)

"Các hành vi mới áp dụng cho ảnh trong tin nhắn cũ và mới khi đủ điều kiện mở bằng trình xem hiện hành. Không thay đổi file ảnh nguồn và dữ liệu tin nhắn." → không có migration. Không có AC riêng; kiểm bằng case "ảnh trong tin nhắn cũ (trước release)" cùng bộ thao tác. Điều kiện "đủ điều kiện mở bằng trình xem hiện hành" chưa định nghĩa → Q-21.

### 2.5 Có trong BR/AC nhưng chưa có kỳ vọng đo được (case ghi nguồn BR)

BR-29 "nhìn thấy rõ" (không có số) · BR-30 (52/24, không AC) · "một nấc" (BR-02) · "không tự căn giữa" khi ảnh lệch ra ngoài vùng xem (BR-04) · "kéo cả ảnh" (BR-24) · "giới hạn hiện có" (BR-23, AC-21) · "vị trí tương đối" của cụm nút khi resize (BR-32, Q-24).

## 3. B2–B3: Flag và lane (RISK_LANES § Lanes — QA, `wiki/RISK_LANES.md:165-182`)

Chỉ dùng 7 flag trong RISK_LANES. Cross-browser, trackpad/chuột, pixel ratio, a11y **không phải flag** → xử lý bằng ma trận môi trường (§5) và loại test.

| Flag | Bật? | Lý do (bám spec) |
|---|---|---|
| `regression-scope` | **Có** | CRNR kế thừa toàn bộ trình xem ảnh của spec cha (CRNR:34): mức zoom, icon Phóng to/Thu nhỏ, xoay, kéo, thumbnail, nút chuyển ảnh, icon Đóng, ESC, modal Chuyển tiếp. Đụng đúng luồng xem ảnh đã dùng hằng ngày; còn đụng spec ESC (ESC:11) và spec thu hồi (TH:100-112). Lưu ý: spec cha chưa có test case nào (xem §1), nên "regression" ở đây là viết mới phần kế thừa chứ không chạy lại suite có sẵn |
| `flaky-risk` | **Có** | Thao tác chuột phụ thuộc thời gian/thứ tự: scroll nấc vs scroll liên tục (BR-02), double click vs click đơn vs kéo (BR-17, BR-21, BR-25; ngưỡng 4 CSS px ở CR:128 chỉ nói cho kéo trên ảnh), thả tại vùng tối (BR-23…BR-25), hai click liên tiếp của double click (BR-18/39), thao tác khi đang xoay/transition. Case tự động bằng Playwright dễ lệch ngưỡng và nấc scroll |
| `data-integrity` | Không | Không đụng tiền/tồn/số dư/migration; không sửa ảnh nguồn và dữ liệu tin nhắn (CRNR:40, :160) |
| `security-test` | Không | Không đổi auth/permission/tenant-scope; quyền xem ảnh là spec cha (CR:80) |
| `multi-tenant-isolation` | Không | Hành vi hiển thị cục bộ trong phiên, không có dữ liệu giữa tenant |
| `cross-service-e2e` | Không | Thuần client; không API/service mới. Modal Chuyển tiếp là chức năng dùng chung có sẵn (CR:198), CRNR chỉ kiểm lớp tương tác (BR-35…BR-37) |
| `no-ac-source` | Không | §1 |

Số flag (ngoài `no-ac-source`): **2** (`regression-scope`, `flaky-risk`); hard gate: **0**. → **lane normal** (2-3 flag, không hard gate).

**Vì sao không high-risk:** không có hard gate nào trong 4 gate QA (`data-integrity`, `security-test`, `cross-service-e2e`, `multi-tenant-isolation`) và số flag chỉ 2, dưới ngưỡng ≥4. Rủi ro lớn nhất của feature là **độ chính xác của kỳ vọng** (nấc scroll, vị trí ảnh, vùng tối) chứ không phải hậu quả dữ liệu; xử lý bằng 3 Q [CHẶN] + ma trận môi trường, không bằng nâng lane. Không có mâu thuẫn "claim vs nội dung thực" (không có FEAT claim lane).

**Test depth:** Happy / Edge / Error phủ **đủ mọi AC** (AC-01…AC-27, mọi bước `[n]`) và mọi BR; thêm exploratory vì `flaky-risk`. Không bắt buộc automation regression và không cần confirm scope với user (đặc trưng của high-risk). Nếu orchestrator muốn tự động hoá, chọn các case thao tác chuột lặp lại nhiều lần (scroll/double click/kéo), vì tay khó giữ ổn định.

**Loại test đề xuất:**

| Loại | Vì sao | Trọng tâm |
|---|---|---|
| `acceptance` | Luôn | Toàn bộ AC-01…AC-27 |
| `system` | Viewer là máy trạng thái (mức × vị trí × góc xoay × ảnh đang xem × lớp trên cùng) | Tổ hợp scroll ↔ icon ↔ double click ↔ xoay ↔ kéo ↔ chuyển ảnh; reset khi chuyển ảnh/mở lại (CR:108) |
| `e2e` | Có UI flow trên trình duyệt (wheel, double click, kéo, modal). Không phải cross-service | Dùng Playwright để lặp thao tác chuột; modal Chuyển tiếp phía trên viewer (AC-27) |
| `regression` | `regression-scope` | ESC (ESC:19-23), icon Đóng (AC-20), thumbnail/nút chuyển ảnh (CAV AC-33), zoom bằng icon, xoay, kéo (CR:116-132), ảnh thu hồi (TH:100-112, :146, :215) |
| `exploratory` | `flaky-risk` | Scroll liên tục/quán tính, kéo ra ngoài cửa sổ, double click sát biên, thao tác chồng (Q-15), ảnh bất thường (Q-16, Q-17) |
| `a11y` | Có UI, chạm critical flow, lane normal | Chỉ phần spec có: tương phản và nhìn thấy nút chuyển ảnh (BR-29, AC-24) trên ảnh sáng/tối/nhiều chi tiết; không có yêu cầu phím tắt/bàn phím mới (CRNR:39). Không viết case a11y bàn phím ngoài regression ESC/Đóng |
| `perf-smoke` | **Không đề xuất** | Spec không có tiêu chí hiệu năng; "mượt" không được yêu cầu |

Unit / integration / contract (logic tính toạ độ zoom, xử lý sự kiện wheel) thuộc dev, QA không lặp lại.

**Skill qa-* gợi ý:** `qa-test-design` (boundary mức zoom 0,5/4 và nấc scroll; decision table click-đơn/double-click/kéo × vùng ảnh/vùng tối/nút; state-transition mức × vị trí × góc), `qa-test-types`, `qa-e2e-playwright` (wheel, dblclick, kéo, modal; visual regression + axe cho nút chuyển ảnh trên ảnh sáng/tối), `qa-test-data` (bộ ảnh mẫu: sáng, tối, nhiều chi tiết, lớn, nhỏ, dọc, ngang, PNG trong suốt, ảnh có EXIF xoay, ảnh thu hồi, tin nhắn cũ), `qa-defect`, `qa-exit-criteria`. Không cần `qa-api-test`.

## 4. Điểm lệch giữa CRNR với spec cha / ESC / thu hồi

Lệch = hai spec hiện hành nói khác nhau, hoặc CRNR dựa vào nội dung spec kia chưa có. Mọi điểm dẫn dòng cả hai bên; điểm "spec kia chưa cập nhật" gửi BA (Q-23).

| # | Điểm lệch | CRNR | Spec kia | Câu |
|---|---|---|---|---|
| Đ-01 | **Zoom bằng cuộn chuột và nhấp đúp: spec cha CẤM, CRNR YÊU CẦU.** Spec cha: ngoài phạm vi "không zoom bằng cuộn chuột, nhấp đúp"; "phím +, -, 0 và cuộn chuột không được viewer sử dụng để zoom"; AC-27 "cuộn chuột hoặc nhấp đúp ảnh → không kích hoạt zoom ảnh". Đây là mâu thuẫn trực tiếp, CRNR được chủ động đưa ra để thay (CRNR:34 "ngoại trừ…") | CRNR:46-47 (NR-01/02), :62-71, :78-85 | CR:45, CR:113, CR:248 (AC-27); `CAV/01` BR-09 (QA) | Q-23. Test theo CRNR; case "cuộn chuột / nhấp đúp không zoom" của spec cha **không được dùng** |
| Đ-02 | **"Click nền/vùng tối đóng viewer": spec cha ngầm coi là đã có, CRNR coi là chưa có.** CAV đã suy (nhãn `[DIỄN GIẢI AI]`) rằng viewer hiện hành có click nền đóng, từ CR:131. CRNR NR-03 ghi Current Behavior = chỉ icon Đóng, tức click vùng tối **chưa** đóng trước CRNR. Trả lời được một phần CAV Q-02 (không còn hỏi click nền): click vùng tối đóng, click đơn trên ảnh **không** đóng (AC-17[1], CRNR:146) | CRNR:48, :94, :146 | CR:131 ("click nền để đóng viewer"); `CAV/01` §8.1, `CAV/02` Q-02 | Đã chốt một phần ở CRNR:48, :146; phần thumbnail/điều hướng đầu-cuối còn mở → Q-09 |
| Đ-03 | **Vị trí ảnh sau zoom: CRNR không clamp, spec cha có clamp.** Scroll/double click "không căn chỉnh mép ảnh sau zoom" và khi thu nhỏ đến vừa vùng xem vẫn không căn giữa. Spec cha: zoom icon giữ tâm vùng xem "trừ trường hợp cần giới hạn vị trí"; kéo luôn "không tạo khoảng trống ở mép khi ảnh vẫn còn nội dung vượt khung"; toàn ảnh trong vùng xem thì căn giữa. BR-23 lại dùng "giới hạn hiện có" cho kéo. Chưa nói kết quả khi ảnh bị zoom ra hở mép rồi kéo/zoom icon tiếp | CRNR:55, :65, :81, AC-05 :134, BR-23 :96 | CR:111, CR:124-126, AC-17/18/19 (CR:238-240) | Q-02 [CHẶN nhóm] |
| Đ-04 | **Kéo cả ảnh trong vùng tối.** BR-24: ảnh **di chuyển theo con trỏ** trong vùng tối rồi thả thì **trở về vị trí trước khi kéo**. Spec cha: khi toàn ảnh nằm trong vùng xem, giữ/kéo **không làm ảnh trôi khỏi vị trí căn giữa** (AC-18); mọi kéo bị giới hạn toạ độ (AC-17). Hành vi mới đảo ngược AC-18 cha nhưng không nêu điều kiện (ảnh vừa vùng xem hay đang phóng to?) | CRNR:97, AC-22 :151 | CR:125-126, AC-17 (CR:238), AC-18 (CR:239) | Q-03 [CHẶN nhóm] |
| Đ-04b | **Hai kết quả khác nhau cho cùng thao tác "kéo rồi thả ở vùng tối".** AC-21[3]: thả ở vùng tối → **giữ** vị trí vừa kéo (giới hạn hiện có). AC-22[3]: thả ở vùng tối → **trở về** vị trí trước khi kéo. Phân biệt duy nhất là tên scenario ("phóng to để xem chi tiết" / "kéo cả ảnh"), Given của AC-22 không nêu zoom. BR-25 "xử lý theo thao tác kéo tương ứng ở trên" không chọn được nhánh nào | CRNR:96-98, :150-152 | — (nội bộ CRNR) | Q-03 |
| Đ-05 | **Ctrl+scroll / zoom trang trình duyệt.** CRNR: scroll trên ảnh "không thay đổi mức zoom trang trình duyệt", kể cả ở biên (cần chặn hành vi mặc định của wheel). Spec cha: viewer "không ghi đè thao tác zoom trang của trình duyệt". Ctrl+wheel và pinch trackpad (gửi wheel có `ctrlKey`) chạm cả hai câu | CRNR:71, :130 (AC-01) | CR:113, AC-26 (CR:247) | Q-11 |
| Đ-06 | **Vùng xem vs nút chuyển ảnh.** Spec cha: vùng xem (cơ sở của hệ số 1) **không gồm** "khoảng dành cho nút điều hướng", nút trước/sau ở hai bên. CRNR BR-31/CR-01: nút nằm **trên lớp ảnh**, có khi ảnh "lớn" đè lên khu vực nút, kể cả khi chưa phóng to (CRNR:49 "ảnh hiển thị tại khu vực nút chuyển ảnh"). Không rõ CRNR có đổi vùng xem (nút nay đè lên ảnh) hay chỉ xử lý ảnh phóng to/kéo chạm vào nút | CRNR:49, :107, :110-111 | CR:98, CR:163, CR:169 | Q-10 |
| Đ-07 | **Kích thước vùng bấm.** CR:169 "vùng bấm icon tối thiểu 40×40, icon 20-24 px" (đang nói toolbar). CRNR: nút chuyển ảnh 52×52, mũi tên 24 px. Không mâu thuẫn (52 ≥ 40, 24 ở biên 20-24), chỉ cần biết CR:169 có áp cho nút chuyển ảnh không để chọn nguồn khi đo | CRNR:109 | CR:169 | Không hỏi riêng; ghi vào Q-08 |
| Đ-08 | **Mức 1 = "tỷ lệ hiển thị ban đầu khi mở ảnh"** (CRNR:53) so với spec cha: sau Xoay, hệ số về 1 "theo góc mới" và căn giữa, nên mức 1 sau xoay ≠ tỷ lệ lúc mở ảnh. AC-11 (CRNR:140) đã dặn kiểm "tại góc ban đầu và tại góc đã xoay" → tạm hiểu mức 1 luôn = vừa vùng xem **tại góc hiện hành** | CRNR:53, :140 | CR:98, CR:107 | Q-27 (xác nhận; bổ sung từ qa-test-case-writer) |
| Đ-09 | **ESC không được nhắc trong CRNR.** Không có lệch, nhưng phải hồi quy: ESC đóng viewer, giữ đoạn chat; Esc một lần không thoát đoạn chat | CRNR:34 (kế thừa), AC-20 :149 (chỉ icon Đóng) | ESC:11, ESC:21-23, ESC:27; CR:136-141, CR-AC-23/24 | Không hỏi. ESC khi modal mở: CRNR BR-37 (:122) khớp CR:214 |
| Đ-10 | **Ảnh thu hồi mở viewer.** TH:15 vẫn ghi "User không thể click mở viewer" (phần **Current**), hành vi mới TH:23-24. TH:100-112 liệt kê thao tác viewer (xoay, zoom icon, kéo, chuyển ảnh, Đóng/Esc) **không có** scroll/double click/click vùng tối vì viết trước CRNR, nhưng TH:100 "cùng bộ thao tác … không tạo giới hạn riêng" và TH:112 kế thừa spec cha. Suy ra: các thao tác mới của CRNR **áp dụng cả cho ảnh thu hồi**; ảnh thu hồi đang xem giữ nguyên mức zoom/vị trí khi có sự kiện thu hồi (TH:146, :215) | CRNR:34 | TH:15, :23-24, :100-112, :146, :215 | Đã chốt bằng suy luận (không hỏi); ảnh thu hồi hiển thị màu nguồn (TH:24) có thể là ảnh nguồn đen trắng (TH:96) → ca nền xám cho nút chuyển ảnh |

Điểm **không lệch** (đã kiểm): đạt giới hạn zoom → icon disable/enable (CRNR:69 khớp CR:105-106); click icon zoom lấy tâm vùng xem (CRNR:68 khớp CR:111, **đã trả lời** câu "logic hiện có của icon ở dòng nào": CR:111); "giữ tỷ lệ" (AC-01, CRNR:130) khớp "giữ nguyên tỷ lệ ảnh" (CR:98); thả chuột ngoài ảnh kết thúc kéo (CR:129) khớp BR-23; modal chặn tương tác phía sau và Esc chỉ xử lý modal (CRNR:120-122 khớp CR:212-214, CR-AC-39/43); reset hệ số 1 khi chuyển ảnh/mở lại (CR:108) và CRNR không đổi; tooltip 300 ms (CR:159) không bị CRNR đụng tới.

## 5. Điều kiện dữ liệu / môi trường

- **Ma trận môi trường (không phải flag, chỉ để đặt cột "môi trường" ở plan):** web desktop (CRNR:28). Trình duyệt Chrome / Edge / Firefox / Safari (spec không liệt kê, Q-20); chuột bánh xe nấc cứng, chuột bánh xe mượt (smooth scrolling), trackpad (quán tính, `deltaMode` pixel/line, Natural scrolling bật/tắt), chuột giữ nút; Windows / macOS; `devicePixelRatio` 1, 1,25, 1,5, 2; zoom trang trình duyệt 100% và ≠ 100%; kích thước cửa sổ thường / nhỏ (BR-32). Ưu tiên bộ nhỏ nhất đủ phủ rủi ro: Chrome (Win, chuột) + Chrome/Safari (macOS, trackpad) + Firefox (Win) + Edge, ghi rõ bộ nào là bắt buộc ở plan.
- **Ảnh mẫu (`qa-test-data`):** ≥3 ảnh trong cùng viewer gồm sáng, tối, nhiều chi tiết (AC-24); ảnh nguồn lớn (thu vừa vùng xem) và ảnh nguồn nhỏ nằm vừa vùng xem (AC-15); ảnh có chi tiết nhận dạng được ở góc/lệch tâm để kiểm "chi tiết dưới con trỏ giữ nguyên vị trí" (AC-02, AC-05, AC-06); ảnh dọc, ảnh ngang; ảnh có EXIF xoay; PNG trong suốt (hit-test vùng tối, Q-17); ảnh thu hồi (màu và nguồn vốn đen trắng); ảnh trong tin nhắn cũ (§7); GIF/WebP (Q-16).
- **Trạng thái cần dựng:** ảnh đang tải / tải lỗi (throttle Slow 3G, chặn request; AC-18), modal Chuyển tiếp mở phía trên (AC-27), hội thoại có nội dung đang soạn và vị trí cuộn (AC-19, BR-22), ảnh đã xoay + phóng to + kéo (AC-04).
- **Đo đạc:** hệ số = tỉ lệ kích thước render so với kích thước ở mức 1, dung sai ±1 px (CAV/02 D5-1); "chi tiết dưới con trỏ giữ nguyên vị trí" đo bằng toạ độ điểm đánh dấu trước/sau, dung sai ± vài px (làm tròn); cần `data-zoom`/`data-rotate` (CAV Q-13, còn mở). Nút chuyển ảnh: `getBoundingClientRect` 52×52 CSS px, mũi tên 24 px. Playwright mô phỏng wheel bằng `mouse.wheel(dx, dy)` (một lệnh = một wheel event), không tái tạo được quán tính trackpad thật → case trackpad cần máy thật.
- Build, môi trường, Dev assignee: chưa có.

## 6. Regression cần canh

- **R1 Zoom icon + xoay + kéo của spec cha:** icon Phóng to/Thu nhỏ vẫn theo tâm vùng xem (BR-07); xoay vẫn reset hệ số 1 và căn giữa (CR:107); kéo vẫn ngưỡng 4 CSS px, giới hạn toạ độ, bàn tay mở/nắm (CR:128, :127). Cảnh báo: spec cha chưa có case.
- **R2 Đóng viewer:** icon Đóng (AC-20, CR:141), ESC một lần/giữ ESC (ESC:19-23; CR:136-141), ESC khi modal mở (BR-37), ESC khi tooltip đang hiện (CR:139).
- **R3 Điều hướng ảnh:** nút trước/sau và thumbnail theo logic hiện có (BR-28; CAV AC-33): đầu/cuối danh sách, chuyển ảnh reset zoom.
- **R4 Modal Chuyển tiếp:** mở từ viewer, lớp tương tác, Esc chỉ đóng modal (AC-27; CR:210-214).
- **R5 Ảnh thu hồi:** mở viewer, màu nguồn, cùng bộ thao tác kể cả thao tác mới (Đ-10); thu hồi khi đang xem giữ trạng thái (TH:146, :215).
- **R6 Click chồng lớp:** click đóng viewer không kích hoạt nút/link/ảnh phía sau (BR-22) — rủi ro lớn nhất là click thứ hai của double click rơi xuống hội thoại (Q-06).
- **R7 Hiển thị nút chuyển ảnh** (CR-01) trên nền ảnh sáng/tối/xám/thu hồi: kiểm bằng ảnh chụp so sánh, không có số đo.

## 7. Câu hỏi làm rõ

Nhãn: **CHẶN** = chưa viết được kỳ vọng cho **nhóm case** nêu (phần còn lại viết được); **MỘT PHẦN** = viết được phần suy ra từ spec, phần còn lại ghi `Chờ Q-nn`; **KHÔNG CHẶN** = QA có cách xử lý tạm. Người trả lời ghi cuối tiêu đề. Gồm **27 câu** (Q-01…Q-23 ở intake lần đầu; Q-24…Q-27 bổ sung từ qa-test-case-writer, cùng ngày 2026-11-02). Các câu cũ của CAV đã đối chiếu ở §7.2.

### Q-01 — "Một nấc scroll" là bao nhiêu delta; trackpad, scroll liên tục, hướng cuộn   [CHẶN nhóm trackpad/scroll liên tục — BA + Dev]
- **Trích:** "Mỗi nấc scroll chuyển một mức … Scroll liên tiếp đi qua các mức theo thứ tự, không vượt mức nhỏ nhất và lớn nhất" (CRNR:63); "Scroll lên để phóng to, scroll xuống để thu nhỏ" (CRNR:63); AC-01 "scroll lên một nấc" (CRNR:130), AC-02[1] "scroll nhiều nấc" (CRNR:131). Spec cha không có wheel (CR:45, :113).
- **Khoảng trống:** (a) một nấc = một wheel event, hay một lượng `deltaY` cố định (chuột bánh xe thường ra 100 px Chrome-Win, 3 line Firefox, `deltaMode` khác nhau), hay cộng dồn tới ngưỡng; (b) trackpad / chuột mượt bắn hàng chục event nhỏ một lần vuốt, kèm quán tính sau khi thả tay: đi qua bao nhiêu mức, có throttle/debounce khoảng thời gian không; (c) hai cú vuốt liên tiếp; (d) "scroll lên" tính theo `deltaY < 0` hay theo hướng ngón tay khi Natural scrolling bật (macOS/Windows đảo chiều); (e) event nhỏ hơn một nấc (`deltaY` = 1…10) có đổi mức không.
- **Ảnh hưởng:** BR-02, BR-03, BR-08, BR-10; AC-01, AC-02[1], AC-05, AC-09, AC-10, AC-13[1], AC-08. Mọi case scroll, đặc biệt trackpad (flaky-risk).
- **Đề xuất QA:** nhóm chuột bánh xe nấc cứng (1 notch = 1 wheel event với |`deltaY`| chuẩn của trình duyệt = 1 mức) viết ngay, ghi giả định. Nhóm trackpad / vuốt liên tục / quán tính → `Chờ Q-01`. Nhờ Dev nêu quy tắc cộng dồn (nếu có) và số `deltaY` chuẩn.

### Q-02 — Vị trí ảnh sau zoom quanh con trỏ: có hở mép / có giới hạn kéo không   [CHẶN nhóm vị trí ảnh sau zoom — BA]
- **Trích:** "không áp dụng việc tự căn giữa, căn chỉnh mép ảnh sau zoom" (CRNR:55); BR-04 "Không tự căn giữa, căn chỉnh mép ảnh sau scroll. Áp dụng cả khi ảnh thu nhỏ đến mức nằm vừa vùng xem" (CRNR:65); AC-05 "không căn chỉnh mép ảnh sau scroll" (CRNR:134); BR-14 (CRNR:81). BR-23 "giữ vị trí vừa kéo trong giới hạn hiện có" (CRNR:96).
- **Spec cha:** zoom icon "trừ trường hợp cần giới hạn vị trí" (CR:111); kéo "không tạo khoảng trống ở mép khi ảnh vẫn còn nội dung vượt khung" (CR:126, AC-17 CR:238); toàn ảnh trong vùng xem → căn giữa (CR:125).
- **Khoảng trống:** (a) khi ảnh nhỏ hơn vùng xem rồi phóng to quanh con trỏ lệch tâm, ảnh có thể tràn ra ngoài vùng xem một bên (hoặc để hở mép bên kia) — có bị giữ/dịch lại để khỏi hở không (CR:126), hay cho hở (CRNR:65)? (b) khi thu nhỏ về vừa vùng xem, ảnh được phép nằm **lệch**, thậm chí một phần ra ngoài vùng xem? Có giới hạn nào ("không kéo mất toàn bộ ảnh", CR:126)? (c) ảnh đang lệch/hở mép rồi người dùng **kéo**: ảnh nhảy về giới hạn hiện có hay giữ? (d) ảnh đang lệch rồi bấm icon Phóng to/Thu nhỏ (tâm vùng xem, CR:111 "trừ giới hạn vị trí"): có bị căn giữa/giới hạn lại, tức nhảy một cái? (e) "vị trí con trỏ giữ nguyên" của AC-05 đo bằng gì.
- **Ảnh hưởng:** BR-03, BR-04, BR-14, BR-06; AC-02, AC-05, AC-06, AC-11, AC-12, AC-13, AC-15, AC-21 (giới hạn); R1.
- **Đề xuất QA:** BA chốt: zoom bằng scroll/double click **có hay không** áp giới hạn hở mép của CR:126; giới hạn khi kéo sau đó. QA tạm viết các case mà con trỏ gần tâm vùng xem và ảnh chưa chạm mép (kỳ vọng "chi tiết dưới con trỏ giữ nguyên vị trí" đo được). Ca con trỏ lệch tâm / ảnh nhỏ / vừa vùng xem / sau đó kéo hoặc bấm icon → `Chờ Q-02`.

### Q-03 — "Kéo cả ảnh trong vùng tối" (BR-24) là thao tác gì, khác BR-23 thế nào, bắt đầu nhấn ở đâu   [CHẶN nhóm AC-22 và AC-21[3]/AC-23 — BA]
- **Trích:** BR-23 "Khi ảnh đã phóng to và có nội dung nằm ngoài vùng xem, user giữ chuột trái trên ảnh, kéo … Khi thả chuột, giữ vị trí vừa kéo trong giới hạn hiện có … kể cả khi thả tại vùng tối" (CRNR:96). BR-24 "User giữ chuột trái và thực hiện thao tác kéo cả ảnh trong vùng nền tối. Ảnh di chuyển theo thao tác kéo … Khi thả chuột, ảnh trở về vị trí trước khi kéo … Nếu trước khi kéo ảnh đang căn giữa thì trở về đúng vị trí căn giữa đó" (CRNR:97). BR-25 (CRNR:98). AC-21[3] giữ vị trí (CRNR:150); AC-22[3] trở về vị trí trước kéo (CRNR:151).
- **Spec cha:** toàn ảnh trong vùng xem → kéo không làm ảnh trôi khỏi giữa (CR:125, AC-18 CR:239); kéo luôn giới hạn toạ độ (CR:126).
- **Khoảng trống:** (a) BR-24 áp cho điều kiện nào: ảnh **vừa vùng xem** (không có phần khuất, khác BR-23), hay mọi mức zoom; Given của AC-22 không nêu zoom; (b) "kéo cả ảnh trong vùng nền tối": nhấn **trên ảnh** rồi kéo ra vùng tối (ảnh bám theo con trỏ ra ngoài giới hạn CR:126?), hay nhấn **ở vùng tối** rồi kéo (ảnh có di chuyển dù không nhấn trên ảnh?); (c) khi ảnh đang phóng to và kéo cho tới khi thả ở vùng tối: áp BR-23 (giữ vị trí) hay BR-24 (trở về) — AC-21[3] và AC-22[3] mâu thuẫn nếu điều kiện zoom không phân định; (d) ảnh di chuyển "theo thao tác kéo" bị giới hạn mép (CR:126) hay đi tự do; (e) "trở về" có animation không (kiểm "trở về đúng vị trí" lúc nào: thả chuột hay sau khi transition xong); (f) BR-24 vs ngưỡng 4 CSS px (CR:128): kéo dưới ngưỡng vẫn là click.
- **Ảnh hưởng:** BR-23, BR-24, BR-25; AC-21, AC-22, AC-23; R1, R6.
- **Đề xuất QA:** BA chốt điều kiện (ảnh vừa vùng xem / đang zoom), điểm nhấn xuống và hành vi khi thả. QA viết AC-21[1][2] (kéo ảnh đã phóng to, thả trong ảnh) và AC-23 phần "không đóng viewer" (chỉ assert không đóng) ngay. AC-22 và AC-21[3] phần vị trí sau thả → `Chờ Q-03`.

### Q-04 — Nhấn ở vùng tối rồi di chuyển; ngưỡng phân biệt click / kéo ở vùng tối   [MỘT PHẦN — BA]
- **Trích:** BR-21 "Click phải bắt đầu và kết thúc trên vùng này, không phát sinh từ thao tác giữ/kéo ảnh" (CRNR:94); BR-25 (CRNR:98); AC-19 (CRNR:148); AC-17[2] (CRNR:146). Ngưỡng ở spec cha: "Di chuyển từ 4 CSS px được nhận diện là kéo; click đơn không bắt đầu kéo hoặc zoom" (CR:128) — nói cho kéo **trên ảnh**; "Thả chuột ngoài vùng ảnh hoặc mất focus cửa sổ phải kết thúc kéo" (CR:129).
- **Khoảng trống:** (a) nhấn ở vùng tối, rê chuột (< hay ≥ 4 px) rồi thả vẫn ở vùng tối: là click đóng hay không (BR-21 chỉ nói bắt đầu và kết thúc tại vùng tối, không nói quãng đường); (b) nhấn ở vùng tối, thả ở trên ảnh / toolbar / nút / thumbnail; (c) ngưỡng 4 CSS px của CR:128 có dùng chung cho nhận diện kéo ở BR-21/23/25 không; (d) nhấn trên ảnh, rê < 4 px, thả ở vùng tối (hai bên ngưỡng); (e) thả ngoài cửa sổ / mất focus (CR:129) khi bắt đầu ở vùng tối.
- **Ảnh hưởng:** BR-21, BR-23, BR-24, BR-25; AC-17, AC-19, AC-21, AC-23.
- **Đề xuất QA:** AC-19 (click trực tiếp vùng tối, không rê) và AC-23 (nhấn trên ảnh, thả vùng tối, không đóng) viết ngay. (a), (b), (d) → `Chờ Q-04`; (c) tạm kế thừa 4 CSS px, ghi giả định.

### Q-05 — Ngưỡng thời gian / khoảng cách của double click   [KHÔNG CHẶN — BA/Dev]
- **Trích:** BR-17 "Mỗi double click chỉ xử lý một lần. Click đơn trên ảnh không zoom. Thao tác giữ/kéo không được nhận thành double click" (CRNR:84); AC-11[1] "Chỉ xử lý một lần" (CRNR:140); AC-17 (CRNR:146).
- **Khoảng trống:** nhận bằng sự kiện `dblclick` của trình duyệt (thời gian do OS/trình duyệt quyết định, khác nhau Win/macOS) hay tự đo; hai click cách xa nhau bao nhiêu px vẫn là double click; click, kéo (≥ 4 px), click có thành double click không; triple click (ba click liên tiếp: một hay hai lần zoom); click lẻ rồi click lại sau thời gian dài.
- **Ảnh hưởng:** BR-12, BR-13, BR-17; AC-11, AC-17, AC-06. `flaky-risk`.
- **Đề xuất QA:** giả định theo `dblclick` của trình duyệt; case biên tự động dùng `dblclick` / `click({clickCount: 2})` của Playwright; ghi rõ ngưỡng thực tế đo được. Triple click và hai click xa nhau → `ĐO & GHI` đến khi BA chốt.

### Q-06 — Double click trên vùng tối / nút chuyển ảnh: hai click xử lý thế nào   [MỘT PHẦN — BA]
- **Trích:** BR-18 "Double click trên vùng tối, toolbar, thumbnail, các nút điều khiển không phóng to/thu nhỏ … Click tại vùng tối xử lý đóng trình xem theo mục 5.3" (CRNR:85); BR-22 "không kích hoạt nút, liên kết trên giao diện hội thoại phía sau" (CRNR:95); BR-39 (CRNR:124); AC-16[2] (CRNR:145); AC-26[2] (CRNR:155).
- **Khoảng trống:** (a) double click ở vùng tối: click đầu đóng viewer, click thứ hai rơi xuống hội thoại phía sau (có thể là một ảnh/nút/link, kể cả mở lại viewer): có chặn không; (b) double click ở nút chuyển ảnh: mỗi click chuyển một ảnh (hai ảnh liền) hay chỉ một lần; ảnh sau chuyển thứ nhất có thể nằm dưới con trỏ → click thứ hai có zoom không (BR-33 nói không); (c) double click ở thumbnail / toolbar icon (Xoay, Phóng to, Thu nhỏ): mỗi click xử lý riêng (2 lần xoay?); (d) double click ở icon Đóng.
- **Ảnh hưởng:** BR-18, BR-22, BR-26, BR-33, BR-39; AC-16[2], AC-19, AC-26[2]; R6.
- **Đề xuất QA:** viết case "không phóng to/thu nhỏ ảnh" (đúng như AC-16[2], AC-26[2]) ngay. Kết quả cụ thể của click thứ hai (a), (b) → `Chờ Q-06`, `ĐO & GHI`.

### Q-07 — Ảnh nguồn nhỏ: mức 1,5 tính từ kích thước hiển thị ban đầu có phóng vượt kích thước tự nhiên không   [MỘT PHẦN — BA]
- **Trích:** AC-15 "ảnh nguồn nhỏ đã nằm vừa vùng xem … Mỗi ảnh chuyển đến mức 1,5, tính từ kích thước hiển thị ban đầu của chính ảnh đó … Không lấy kích thước file nguồn lớn để hiển thị tràn vùng xem ngay khi mở" (CRNR:144); mức 1 = tỷ lệ hiển thị ban đầu (CRNR:53).
- **Spec cha:** "Kích thước cơ sở là ảnh vừa vùng xem …, **không phóng ảnh nhỏ vượt kích thước tự nhiên**; kích thước hiển thị = cơ sở × hệ số" (CR:98). CAV Q-03 hỏi đúng câu này (zoom 2/3/4 có vượt tự nhiên không) và **chưa có trả lời** (`cau-hoi-gui-BA.md`, Phần B).
- **Khoảng trống:** AC-15 nghiêng về cách (a) của CAV Q-03 (ảnh nhỏ nhân 1,5 so với kích thước hiển thị = tự nhiên, nên vượt tự nhiên) nhưng không nói rõ; (b) các mức 2, 3, 4 và ảnh rất nhỏ (ví dụ 50×50): vượt tự nhiên (mờ/vỡ hạt) hay chặn ở tự nhiên (khi đó double click ở ảnh nhỏ có thể không đổi gì); (c) double click quay về 1 từ mức đã chặn.
- **Ảnh hưởng:** BR-12, BR-13; AC-15[1], AC-10; CAV Q-03.
- **Đề xuất QA:** ghi **đã mở ở CAV Q-03**, gộp trả lời. Tạm: ảnh nhỏ nhân 1,5 × kích thước hiển thị theo AC-15 (đọc literal); mức 2-4 ảnh nhỏ → `Chờ Q-07`.

### Q-08 — Nút chuyển ảnh: giá trị cụ thể của nền/màu và tiêu chí "nhìn thấy rõ"   [MỘT PHẦN — BA]
- **Trích:** "Nền tròn tối bán trong suốt, mũi tên sáng. Bảo đảm user nhìn thấy rõ icon trên nền ảnh sáng, tối, nhiều chi tiết" (CRNR:108); "52 × 52 CSS px … mũi tên 24 px" (CRNR:109); AC-24 "luôn hiển thị rõ" (CRNR:153). Không wireframe/hex/alpha trong tài liệu. CR:169 "vùng bấm ≥ 40×40, icon 20-24 px" (Đ-07).
- **Khoảng trống:** (a) alpha và màu nền, màu mũi tên, có viền/bóng không; (b) tiêu chí đo "rõ": tỉ lệ tương phản tối thiểu (ví dụ 3:1 cho thành phần UI) hay chỉ kiểm bằng mắt trên bộ ảnh sáng/tối/nhiều chi tiết (AC-24 ≥3 ảnh); (c) trạng thái hover / active / focus / disabled của nút có style mới không (BR-28 "giữ trạng thái"); (d) 52×52 có phải vùng bấm của phần tử (kể cả phần trong suốt xung quanh vòng tròn), hay chỉ hình tròn.
- **Ảnh hưởng:** BR-29, BR-30, BR-31; AC-24, AC-25. `a11y`.
- **Đề xuất QA:** đo được 52×52 và 24 px bằng DevTools (BR-30 chưa có AC riêng, thêm case đo). "Nhìn thấy rõ" kiểm bằng ảnh chụp so sánh trên ≥3 ảnh (sáng/tối/nhiều chi tiết) + ảnh nền xám; ngưỡng số → `Chờ Q-08` (không tự đặt 3:1).

### Q-09 — Nút ở đầu/cuối danh sách: hiển thị khi disable trên nền ảnh; điều hướng "hiện hành" chưa có spec   [MỘT PHẦN — BA]
- **Trích:** BR-28 "Giữ nguyên vị trí, thứ tự hiển thị và toàn bộ logic nghiệp vụ hiện tại của nút chuyển ảnh, bao gồm điều hướng, trạng thái enable/disable, xử lý đầu/cuối danh sách" (CRNR:107); AC-18[2] "icon chuyển ảnh đang cho phép thao tác" (CRNR:147); AC-26 "đang cho phép thao tác" (CRNR:155).
- **Spec cha:** "Giữ nguyên nguồn, thứ tự và quy tắc điều hướng đầu/cuối của danh sách ảnh hiện hành" (CR:170); CAV Q-02 hỏi rõ (thumbnail gồm ảnh nào, đầu/cuối ra sao, click nền) và **chưa có trả lời**.
- **Khoảng trống:** (a) ở ảnh đầu/cuối nút trước/sau bị ẩn, mờ (disable), hay vẫn bấm được rồi vòng lại; (b) nếu disable: style disable trên nền ảnh (CR-01 yêu cầu "luôn nhìn thấy") có nhìn thấy không, có phân biệt với enable không; (c) danh sách ảnh gồm ảnh nào (thumbnail strip) — cần cho case AC-24 "chuyển qua lại giữa ≥3 ảnh".
- **Ảnh hưởng:** BR-28, BR-33; AC-24, AC-26, AC-18[2]; CAV Q-02.
- **Đề xuất QA:** ghi "đã mở ở CAV Q-02". `ĐO & GHI` hành vi đầu/cuối trên bản build; AC-24 dựng sẵn 3 ảnh ở giữa danh sách để không phụ thuộc đầu/cuối.

### Q-10 — Vùng xem có đổi không: nút chuyển ảnh nay đè lên ảnh (BR-31) so với "vùng xem không gồm khoảng nút điều hướng" (CR:98)   [MỘT PHẦN — BA]
- **Trích:** CR-01 "Khi ảnh hiển thị tại khu vực nút chuyển ảnh, user có thể không nhìn thấy icon dù nút vẫn nhận click" (CRNR:49); BR-31 "Icon nằm trên lớp ảnh, không bị che khi ảnh lớn, khi ảnh phóng to đến khu vực nút, khi ảnh đang xoay, kéo" (CRNR:110); BR-32 (CRNR:111).
- **Spec cha:** "Vùng xem không bao gồm toolbar, thumbnail và khoảng dành cho nút điều hướng" (CR:98); nút trước/sau "ở hai bên" (CR:163).
- **Khoảng trống:** (a) ở mức 1 ảnh vẫn nằm gọn trong vùng xem chừa khoảng nút (nên chỉ ảnh phóng to/kéo mới đè nút), hay CRNR cho ảnh "lớn" đè nút ngay khi mở (CRNR:49 "ảnh hiển thị tại khu vực nút")? Nếu đổi thì "kích thước cơ sở" (mức 1) đổi và mọi phép đo hệ số (CAV D5-1) phải đo lại; (b) "ảnh đang xoay" ở BR-31 = trạng thái đã xoay hay đang trong animation xoay (Q-15); (c) BR-32 cửa sổ nhỏ: nút 52 px + toolbar + thumbnail không đủ chỗ — kích thước cửa sổ tối thiểu hỗ trợ, ưu tiên hiển thị.
- **Ảnh hưởng:** BR-28, BR-31, BR-32; AC-24, AC-25; kích thước cơ sở của mọi phép đo AC-01…AC-15.
- **Đề xuất QA:** tạm giữ nguyên vùng xem theo CR:98 (mọi phép đo hệ số dùng cơ sở của build thực tế). Phần "cửa sổ nhỏ/chồng thumbnail" → `ĐO & GHI`, `Chờ Q-10`.

### Q-11 — Ctrl+scroll, pinch trên trackpad, Shift+scroll, scroll ngang   [MỘT PHẦN — BA]
- **Trích:** BR-10 "Khi scroll trên ảnh, không cuộn hội thoại phía sau, không thay đổi mức zoom trang trình duyệt. Áp dụng cả khi ảnh đã đạt giới hạn zoom" (CRNR:71); AC-01 (CRNR:130). Spec cha: "không ghi đè thao tác zoom trang của trình duyệt" (CR:113), AC-26 (CR:247).
- **Khoảng trống:** (a) Ctrl+scroll trên ảnh (mặc định là zoom trang): zoom ảnh theo nấc, hay vẫn zoom trang (CR:113) hay bị chặn; pinch trên trackpad (gửi `wheel` có `ctrlKey`) cùng loại; (b) Shift+scroll (nhiều trình duyệt hiểu thành cuộn ngang) / `deltaX` ≠ 0 / vuốt ngang trên trackpad: zoom, bỏ qua, hay cuộn; (c) "không thay đổi mức zoom trang" chỉ áp cho scroll thường, hay cả Ctrl+scroll (mâu thuẫn CR:113 nếu chặn).
- **Ảnh hưởng:** BR-10; AC-01, AC-09[1], AC-10[1]; Đ-05.
- **Đề xuất QA:** viết scroll thường (không phím bổ trợ) ngay. Ctrl/Shift/ngang/pinch → `Chờ Q-11`, `ĐO & GHI`.

### Q-12 — Scroll tại vùng tối / toolbar / thumbnail / nút: có cuộn hội thoại phía sau không; thumbnail có cuộn không   [MỘT PHẦN — BA]
- **Trích:** BR-09 "Scroll trên vùng tối, toolbar, thumbnail, nút điều khiển không phóng to/thu nhỏ ảnh. Các thành phần này xử lý theo chức năng tương ứng" (CRNR:70); BR-27 "Scroll tại vùng tối: Không đóng trình xem ảnh" (CRNR:100); BR-10 chỉ nói khi scroll **trên ảnh** (CRNR:71); AC-16[1] (CRNR:145).
- **Khoảng trống:** (a) scroll trên vùng tối / toolbar có cuộn hội thoại phía sau (viewer là lớp phủ nên thường phải chặn): BR-10 không nêu; (b) thumbnail: dải thumbnail có cuộn ngang bằng scroll (nhiều ảnh) hay "chức năng tương ứng" là không có; spec thumbnail "hiện hành" không có (CAV Q-02); (c) scroll tại nút chuyển ảnh: BR-39 chỉ nói không zoom.
- **Ảnh hưởng:** BR-09, BR-10, BR-27, BR-39; AC-16[1], AC-26[2].
- **Đề xuất QA:** assert phần spec nói (không zoom, không đóng viewer). "Có cuộn hội thoại phía sau / thumbnail cuộn" → `ĐO & GHI`, `Chờ Q-12`.

### Q-13 — Zoom trang trình duyệt ≠ 100%, pixel ratio: dung sai khi đo   [KHÔNG CHẶN — BA/Dev]
- **Trích:** BR-10 "không thay đổi mức zoom trang trình duyệt" (CRNR:71); BR-03 "giữ chi tiết đang trỏ tại cùng vị trí trên màn hình" (CRNR:64); AC-05 (CRNR:134). Spec cha: không ghi đè zoom trang (CR:113); CAV D9-1: zoom trang là resize, giữ hệ số (CAV/02).
- **Khoảng trống:** chi tiết dưới con trỏ "cùng vị trí" dung sai bao nhiêu px (làm tròn khác nhau theo `devicePixelRatio`, zoom trang 125%/150%, màn Retina); khi zoom trang ≠ 100%, "con trỏ trên ảnh" và toạ độ có đúng không. CAV đã nêu "cần thống nhất dung sai" (`CAV/01` §8.4) chưa chốt.
- **Ảnh hưởng:** BR-03, BR-04, BR-14; AC-02, AC-05, AC-06, AC-11…AC-12.
- **Đề xuất QA:** dung sai ±1 px cho kích thước (CAV D5-1) và ±2 CSS px cho vị trí điểm đánh dấu (QA đặt tạm, ghi rõ); ca zoom trang ≠ 100% `ĐO & GHI`.

### Q-14 — Chuột giữa / chuột phải / nút phụ   [KHÔNG CHẶN — BA]
- **Trích:** BR-21 "click" (CRNR:94), BR-12/13 "double click" (CRNR:79-80), BR-23 "giữ chuột trái" (CRNR:96), BR-24 (CRNR:97). Spec cha: "Nhấn giữ chuột trái" (CR:118).
- **Khoảng trống:** double click bằng chuột phải/giữa có zoom không; click chuột phải/giữa ở vùng tối có đóng không (có thể bật context menu của trình duyệt); click chuột phải/giữa trên ảnh; giữ chuột phải kéo.
- **Ảnh hưởng:** BR-12, BR-13, BR-21, BR-23, BR-24; AC-11, AC-19, AC-21.
- **Đề xuất QA:** giả định chỉ **chuột trái** kích hoạt (theo BR-23); chuột phải/giữa → case `ĐO & GHI` (không assert đóng/zoom, assert không crash/không đóng ngoài ý muốn).

### Q-15 — Thao tác khi đang xoay (animation), đang zoom (transition), đang kéo; thao tác chồng   [KHÔNG CHẶN — BA/Dev]
- **Trích:** BR-06 (CRNR:67), BR-07 "cập nhật trạng thái icon ngay sau mỗi thao tác" (CRNR:68), BR-31 "khi ảnh đang xoay, kéo" (CRNR:110); BR-05 "không scroll và không giữ kéo" (CRNR:66). Spec cha không nói animation (CR:84-90).
- **Khoảng trống:** (a) xoay/zoom có animation không; nếu có, scroll/double click/click icon trong lúc animation: tính từ mức hiển thị hay mức đích; scroll nhanh nhiều nấc khi mức đang chuyển; (b) scroll hoặc double click **trong khi đang giữ chuột** (đang kéo): zoom hay bị bỏ qua; (c) click icon Xoay giữa hai click của double click; (d) nhấn Esc / chuyển ảnh / mở modal giữa lúc đang kéo; (e) resize cửa sổ giữa lúc đang kéo.
- **Ảnh hưởng:** BR-02, BR-06, BR-07, BR-16, BR-31; `flaky-risk`.
- **Đề xuất QA:** assert **trạng thái cuối khi đã ổn định** (mức/góc/vị trí), không assert trạng thái giữa chừng. Case chồng thao tác là exploratory, `ĐO & GHI`.

### Q-16 — Ảnh GIF / WebP / ảnh động; ảnh thu hồi (đã chốt) và ảnh lỗi định dạng   [KHÔNG CHẶN — BA]
- **Trích:** BR-01 "Ảnh đã tải thành công" (CRNR:62); §7 "đủ điều kiện mở bằng trình xem hiện hành" (CRNR:160). G003 chỉ ghi "Ảnh PNG/JPG: View preview trực tiếp" (xem `CAV/01` §1, G003:467); `CAV/02` §10 liệt kê GIF/WebP như ca QA bổ sung, không phải spec.
- **Đã chốt ở:** ảnh thu hồi mở viewer và dùng **cùng bộ thao tác** (TH:100-112; xem Đ-10) → áp dụng zoom scroll / double click / click vùng tối cho ảnh thu hồi; không hỏi lại.
- **Khoảng trống còn lại:** GIF/WebP động có mở bằng viewer không; nếu có, zoom có làm ảnh động chạy lại/đứng; ảnh nhiều khung (APNG).
- **Ảnh hưởng:** phạm vi áp dụng của NR-01/02; §7.
- **Đề xuất QA:** `ĐO & GHI` trên GIF/WebP, kỳ vọng "không báo lỗi, zoom đúng mức" nếu viewer mở được.

### Q-17 — Vùng "ảnh" và vùng "tối" xác định thế nào (hit-test)   [KHÔNG CHẶN — BA/Dev]
- **Trích:** BR-20 "Vùng nền tối trống xung quanh ảnh, không bao gồm ảnh, toolbar, thumbnail, các nút điều khiển" (CRNR:93); BR-09, BR-18 "con trỏ nằm trên ảnh" (CRNR:62, :70, :85).
- **Khoảng trống:** (a) ảnh PNG có vùng trong suốt: click lên pixel trong suốt là ảnh hay vùng tối; (b) ảnh đã xoay (90° đổi khung; ảnh vuông thì không): "ảnh" là hộp bao đã xoay; (c) ảnh phóng to tràn qua cả toolbar/thumbnail/nút (toolbar "tách khỏi lớp ảnh biến đổi", CR:168): phần ảnh nằm dưới toolbar không click được; (d) khoảng trống giữa nút chuyển ảnh và ảnh, quanh icon Đóng và quanh toolbar là vùng tối (click đóng) hay thuộc phần tử điều khiển; (e) vùng 52×52 của nút (kể cả góc trong suốt) có nhận click.
- **Ảnh hưởng:** BR-09, BR-18, BR-20, BR-26, BR-33; AC-16, AC-19, AC-20.
- **Đề xuất QA:** coi "ảnh" = hộp bao của ảnh đang hiển thị (đã xoay); vùng tối = phần còn lại trừ phần tử điều khiển. Case PNG trong suốt/khoảng trống quanh nút → `ĐO & GHI`.

### Q-18 — Ảnh đang tải/lỗi: "vùng ảnh" và "vùng tối" là gì khi chưa có ảnh   [MỘT PHẦN — BA]
- **Trích:** BR-34 "Không thực hiện zoom bằng scroll, double click khi ảnh chưa tải thành công … vẫn có thể đóng trình xem bằng icon Đóng, click vùng tối và chuyển ảnh theo khả năng thao tác hiện có" (CRNR:119); AC-18 (CRNR:147). CAV Q-08 hỏi thumbnail mờ có tính là "chưa tải xong" không, **chưa có trả lời**.
- **Khoảng trống:** (a) khi viewer hiện thumbnail mờ / placeholder / khung lỗi, phần đó là "ảnh" hay "vùng tối" (click vào placeholder đóng không?); (b) AC-18[1] "giữ/kéo tại vùng ảnh" khi chưa có ảnh; (c) "Kết quả tải về sau khi đóng không tự mở lại" (CRNR:119): kiểm bằng cách nào (ảnh tải sau khi đóng viewer, kể cả chuyển sang ảnh khác).
- **Ảnh hưởng:** BR-34; AC-18[1][3]; CAV Q-08.
- **Đề xuất QA:** ghi "đã mở ở CAV Q-08"; case AC-18 dùng Slow 3G + ảnh lớn (CAV D4-3), click vùng tối xa ảnh/placeholder để không phụ thuộc (a).

### Q-19 — Sau khi đóng bằng click vùng tối: focus, tooltip, trạng thái hộp thoại khác   [KHÔNG CHẶN — BA]
- **Trích:** BR-22 (CRNR:95), AC-19 (CRNR:148). Spec cha: "Đóng viewer trả focus về ảnh đã mở; nếu ảnh không còn trong giao diện, trả focus về vùng lịch sử hội thoại" (CR:141); "tooltip đang hiện, Esc đóng viewer cùng tooltip" (CR:139).
- **Khoảng trống:** click vùng tối đóng cũng trả focus về ảnh đã mở như icon Đóng / Esc không; tooltip đang hiện (hover icon rồi click vùng tối) có đóng cùng; CAV Q-09 (kiểm focus bằng gì) còn mở.
- **Ảnh hưởng:** BR-22; AC-19; R2.
- **Đề xuất QA:** giả định giống icon Đóng; `ĐO & GHI`.

### Q-20 — Phạm vi trình duyệt / nền tảng của "web desktop"   [KHÔNG CHẶN — BA]
- **Trích:** "Áp dụng cho trình xem ảnh trong hội thoại Zalo trên giao diện web desktop" (CRNR:28); "Không mở rộng các thao tác mới sang giao diện cảm ứng/app" (CRNR:38). Spec thu hồi có web và app, cảm ứng (TH:83, :107, :159-160).
- **Khoảng trống:** (a) trình duyệt và phiên bản bắt buộc (Chrome / Edge / Firefox / Safari?); (b) laptop màn cảm ứng, tablet chạy trình duyệt desktop mode, chuột trên iPad: có thuộc "web desktop" không; hành vi cảm ứng "giữ nguyên hiện tại" (double tap, pinch) có phải kiểm hồi quy không; (c) cửa sổ nhỏ (390 px, CAV/02 §10) chỉ `ĐO & GHI`; (d) macOS trackpad có trong phạm vi nghiệm thu (liên quan Q-01).
- **Ảnh hưởng:** ma trận môi trường (§5), Q-01, Q-11.
- **Đề xuất QA:** bộ bắt buộc đề xuất ở §5, chờ BA duyệt; cảm ứng/tablet `ĐO & GHI`, không assert (CRNR:38 loại khỏi phạm vi).

### Q-21 — §7 "ảnh trong tin nhắn cũ … khi đủ điều kiện mở bằng trình xem hiện hành"   [KHÔNG CHẶN — BA]
- **Trích:** CRNR:160.
- **Khoảng trống:** "đủ điều kiện" gồm những gì (ảnh còn nguồn, có quyền xem — theo CR:63, :80; có kích thước/thumbnail); ảnh trong tin nhắn cũ thiếu metadata kích thước có ảnh hưởng mức 1 / hit-test không. Không cần migration, backfill hay dữ liệu đặc biệt (spec khẳng định không đổi dữ liệu).
- **Ảnh hưởng:** §7; data test (§5).
- **Đề xuất QA:** dùng tin nhắn ảnh gửi **trước** khi deploy build có CRNR làm dữ liệu; case so sánh với ảnh mới (cùng thao tác, cùng kết quả). Không cần chuẩn bị dữ liệu đặc biệt.

### Q-22 — Diễn đạt AC: "giữ tỷ lệ", "vị trí con trỏ giữ nguyên", "không thay đổi vị trí con trỏ"   [KHÔNG CHẶN — BA]
- **Trích:** AC-01 "giữ tỷ lệ và góc xoay ảnh" (CRNR:130); AC-05 "Vị trí con trỏ giữ nguyên" (CRNR:134); AC-09[1] "không thay đổi vị trí con trỏ" (CRNR:138).
- **Đã chốt ở:** "giữ tỷ lệ" = giữ nguyên tỷ lệ ảnh (không bóp méo) — CR:98 ("giữ nguyên tỷ lệ ảnh"); không hỏi lại.
- **Khoảng trống còn lại:** "vị trí con trỏ giữ nguyên" của AC-05/AC-09: vị trí của con trỏ trên màn hình (người dùng không di chuyển nên luôn đúng) hay chi tiết dưới con trỏ (đã có ở BR-03). QA đọc theo cách sau và ghi giả định.
- **Ảnh hưởng:** AC-05, AC-09[1].
- **Đề xuất QA:** viết theo "chi tiết dưới con trỏ giữ nguyên vị trí"; BA xác nhận khi sửa spec.

### Q-23 — Đồng bộ spec cha, mã yêu cầu, trạng thái spec cha, change log   [KHÔNG CHẶN — BA]
- **Trích:** CRNR:5 (ID "—"); CRNR:164-166 (change log trống); CRNR:34 (kế thừa spec cha); spec cha: ngoài phạm vi "Không zoom bằng cuộn chuột, nhấp đúp" (CR:45), CR:113, AC-27 (CR:248); CR không có ô Status (`CAV/02` Q-12), CR:281 "Chưa thực thi kiểm thử".
- **Khoảng trống:** (a) CRNR thay thế các dòng CR:45, CR:113, AC-27 (CR:248) — nhờ BA cập nhật/đánh dấu trong spec cha để không còn hai spec mâu thuẫn (Đ-01); (b) spec cha đã release hay phát hành cùng CRNR (ảnh hưởng việc coi phần kế thừa là regression hay là phạm vi mới, và việc chưa có test case nào cho spec cha); (c) mã yêu cầu chính thức cho CRNR (QA tạm dùng `CRNR-TRINH-XEM-ANH`); (d) CRNR là lần sửa nào (change log trống).
- **Ảnh hưởng:** Đ-01…Đ-03, Đ-06, traceability, phạm vi regression.
- **Đề xuất QA:** test theo CRNR, case nguồn "CRNR only" cho phần mâu thuẫn spec cha. Phần kế thừa spec cha dùng nhãn nguồn `CR:` rõ.

### Q-24 — "Giữ vị trí tương đối" của cụm nút chuyển ảnh khi đổi kích thước cửa sổ hiểu thế nào   [MỘT PHẦN — BA]
- **Nguồn:** bổ sung từ qa-test-case-writer (`wiki/qa/test-cases/CRNR-TRINH-XEM-ANH.md`, mục "Q mới đề xuất"), 2026-11-02.
- **Trích:** BR-32 "Khi thay đổi kích thước cửa sổ, cụm nút tiếp tục nằm trong vùng xem, giữ vị trí tương đối và không chồng lên thumbnail, toolbar" (CRNR:111); AC-25 "Khi cửa sổ đổi kích thước, cụm nút nằm trong vùng xem, giữ vị trí tương đối và không chồng lên thumbnail, toolbar" (CRNR:154). Spec cha: nút trước/sau "ở hai bên" vùng ảnh (CR:163); AC-31 resize chỉ nói toolbar vẫn thấy (CR:252).
- **Khoảng trống:** "vị trí tương đối" là (a) giữ khoảng cách px cố định tới mép vùng xem; (b) giữ theo tỉ lệ kích thước vùng xem; hay (c) chỉ cần còn nằm trong vùng xem, không chồng thumbnail/toolbar. Ba cách cho kỳ vọng đo khác nhau khi thu nhỏ rồi phóng lại cửa sổ.
- **Ảnh hưởng:** BR-32; AC-25; case TXAN_119.
- **Đề xuất QA:** TXAN_119 dùng kỳ vọng tạm: nút cùng cạnh trái/phải, căn giữa theo chiều dọc vùng xem ±2 px, về đúng vị trí khi phóng cửa sổ trở lại; ghi giả định, đổi nếu BA chốt khác. Phần "không chồng thumbnail/toolbar" ở cửa sổ rất nhỏ liên quan Q-10(c).

### Q-25 — Modal Chuyển tiếp mở từ viewer: nhãn nút Hủy/đóng; click phần phủ ngoài hộp modal có đóng modal không   [KHÔNG CHẶN — BA]
- **Nguồn:** bổ sung từ qa-test-case-writer, 2026-11-02.
- **Trích:** "Hủy hoặc đóng modal không gửi ảnh. Trở về đúng ảnh, góc xoay, mức zoom và vị trí kéo trước đó" (CR:213); AC-38 "Hủy hoặc đóng modal" (CR:260); BR-37 "Đóng/hủy modal: xử lý tại modal, không đóng trình xem ảnh phía sau" (CRNR:122); AC-27[2] "User đóng/hủy modal" (CRNR:156); BR-35 (CRNR:120).
- **Khoảng trống:** (a) nhãn chính xác của nút Hủy/đóng trong modal dùng chung (tài liệu chỉ ghi "Hủy", "đóng"); (b) click vào phần phủ (backdrop) ngoài hộp modal có đóng modal không — liên quan BR-35 (click vùng tối phía sau viewer phải không nhận) và BR-37 (kết quả là chỉ đóng modal).
- **Ảnh hưởng:** BR-35, BR-37; AC-27; case TXAN_132…TXAN_139, TXAN_155, TXAN_156.
- **Đề xuất QA:** Steps ghi "nút Hủy ❓ (nhãn theo UI)"; Expected chỉ assert viewer phía sau không đổi và không đóng. Click backdrop → `ĐO & GHI`, không assert đóng/không đóng modal.

### Q-26 — Ảnh vừa khít vùng xem (không còn vùng tối): đóng bằng cách nào   [KHÔNG CHẶN — BA]
- **Nguồn:** bổ sung từ qa-test-case-writer, 2026-11-02.
- **Trích:** BR-20 "Vùng nền tối trống xung quanh ảnh, không bao gồm ảnh, toolbar, thumbnail, các nút điều khiển" (CRNR:93); BR-21 (CRNR:94); AC-19 "User click trực tiếp vùng tối" (CRNR:148); AC-15 ảnh nguồn lớn "được thu vừa vùng xem" (CRNR:144). Spec cha: vùng xem là khung ảnh trừ toolbar, thumbnail, khoảng nút (CR:98).
- **Khoảng trống:** ảnh nguồn lớn thu vừa vùng xem ở mức 1 thì có thể không còn nền tối đủ để click: có đảm bảo luôn có vùng tối tối thiểu (lề) quanh ảnh không; nếu không, người dùng đóng bằng icon Đóng / ESC (không phải click vùng tối).
- **Ảnh hưởng:** BR-20, BR-21; AC-19, AC-17[2], AC-21[3], AC-22[3], AC-23, AC-16; case TXAN_38, TXAN_74, TXAN_78, TXAN_80, TXAN_82, TXAN_141, TXAN_144.
- **Đề xuất QA:** các case tạo vùng tối bằng cách bấm Thu nhỏ 1-2 lần (mức 0,75 / 0,5) trước khi click. Ca "ảnh vừa khít ở mức 1 thì click mép" → `ĐO & GHI`.

### Q-27 — Xác nhận Đ-08: mức 1 sau Xoay = vừa vùng xem theo góc mới; cơ sở đo của AC-15 khi góc ≠ 0°   [KHÔNG CHẶN — BA]
- **Nguồn:** bổ sung từ qa-test-case-writer, 2026-11-02.
- **Trích:** "Mức 1 là tỷ lệ hiển thị ban đầu khi mở ảnh" (CRNR:53); AC-11 "Kiểm tra ảnh ở mức 1 tại góc ban đầu và tại góc đã xoay" (CRNR:140); AC-15 "tính từ kích thước hiển thị ban đầu của chính ảnh đó" (CRNR:144). Spec cha: "Kích thước cơ sở là ảnh vừa vùng xem tại góc hiện hành" (CR:98); Xoay → "căn giữa, hệ số 1 theo góc mới" (CR:107).
- **Khoảng trống:** xác nhận mức 1 sau Xoay = vừa vùng xem theo góc mới (không phải tỷ lệ lúc mở ảnh); và với ảnh nguồn lớn/nhỏ của AC-15 ở góc ≠ 0° thì "kích thước hiển thị ban đầu" là của góc hiện hành hay của góc 0°.
- **Ảnh hưởng:** BR-12, BR-13; AC-11, AC-15; mọi phép đo hệ số sau Xoay; case TXAN_26, TXAN_50, TXAN_51, TXAN_116, TXAN_118.
- **Đề xuất QA:** đo lại W1 ngay sau Xoay (mức 1 theo góc mới) và ghi vào bộ đo; đổi nếu BA chốt khác.

### 7.1 Tóm tắt bảng Q

**27 câu** (Q-01…Q-23 ở intake lần đầu; Q-24…Q-27 bổ sung từ qa-test-case-writer, cùng ngày 2026-11-02).

| Mức | Câu |
|---|---|
| **[CHẶN]** (theo nhóm case) | **Q-01** (nấc scroll: trackpad / scroll liên tục), **Q-02** (vị trí ảnh sau zoom: hở mép / giới hạn), **Q-03** (BR-24 kéo cả ảnh trong vùng tối, AC-21[3] vs AC-22[3]) |
| [MỘT PHẦN] | Q-04, Q-06, Q-07, Q-08, Q-09, Q-10, Q-11, Q-12, Q-18, Q-24 |
| [KHÔNG CHẶN] | Q-05, Q-13, Q-14, Q-15, Q-16, Q-17, Q-19, Q-20, Q-21, Q-22, Q-23, Q-25, Q-26, Q-27 |

Người trả lời: BA = Q-02…Q-04, Q-06…Q-14, Q-16, Q-18…Q-27; Dev = Q-01 (một phần), Q-05 (một phần), Q-13 (một phần), Q-15, Q-17 (một phần); Q-01 cần cả BA và Dev. **Ưu tiên gửi BA:** Q-03, Q-02, Q-01 (cần thêm Dev), Q-23.

### 7.2 Đối chiếu câu cũ CR-ANH-VIEWER (`cau-hoi-gui-BA.md`, 14/10/2026 — cột "BA trả lời" vẫn trống)

| Câu CAV | Chủ đề | Liên quan CRNR | Tình trạng |
|---|---|---|---|
| Q-02 | Spec viewer hiện hành: thumbnail, đầu/cuối, click nền, click đơn trên ảnh | BR-28, BR-26, BR-34 | **Trả lời một phần bằng CRNR:** click vùng tối đóng (CRNR:94), click đơn trên ảnh không đóng (AC-17[1], CRNR:146). Phần thumbnail / đầu-cuối vẫn mở → Q-09, Q-12 |
| Q-03 | Ảnh nhỏ có phóng vượt tự nhiên | AC-15 | Còn mở → Q-07 |
| Q-08 | Thumbnail mờ có tính "chưa tải xong" | BR-34, AC-18 | Còn mở → Q-18 |
| Q-09 | Kiểm "trả focus về ảnh đã mở" | BR-22 | Còn mở → Q-19 |
| Q-13 | Dev gắn `data-zoom` / `data-rotate` | mọi AC có mức | Còn mở, **CRNR phụ thuộc nhiều hơn** → gửi Dev kèm đợt này |
| Q-01, Q-04, Q-05, Q-06, Q-07, Q-10, Q-11, Q-14, Q-15, Q-16 | Tải xuống, chú thích, modal, thu hồi, file nguồn, wireframe, mã yêu cầu | Không chạm CRNR | Giữ nguyên ở CAV; không nhắc lại |
| Q-12 | Trạng thái spec cha | Q-23(b) | Còn mở |

## 8. Viết được ngay (không chờ BA)

- **Zoom bằng scroll, chuột bánh xe nấc cứng:** AC-01, AC-03, AC-07, AC-08, AC-09, AC-10 (biên 0,5 / 4, icon enable/disable, không cuộn hội thoại, không zoom trang), AC-13, AC-14, AC-16[1] (không zoom ngoài ảnh), AC-18[1] (không zoom khi ảnh đang tải).
- **Điểm zoom:** AC-02 (con trỏ gần tâm vùng xem, ảnh chưa chạm mép), AC-04 (đã xoay, đã kéo, phần không chạm hở mép).
- **Double click:** AC-11 (1 → 1,5 → 1, góc ban đầu và đã xoay), AC-12 (mức 0,5 / 0,75 / 1,25 / 2 / 3 / 4 → 1), AC-06, AC-15 (ảnh nguồn lớn; ảnh nhỏ mức 1,5 theo đọc literal, ghi giả định), AC-16[2], AC-17[1], click đơn không zoom.
- **Đóng bằng click vùng tối:** AC-19, AC-20 (click ảnh / toolbar / thumbnail / nút chuyển không đóng), AC-21[1][2], AC-23 (không đóng), AC-18[3] (click vùng tối khi ảnh đang tải).
- **Nút chuyển ảnh:** AC-24 (≥3 ảnh sáng/tối/nhiều chi tiết, kiểm bằng mắt + ảnh chụp), AC-25 (không dịch/co giãn khi zoom/xoay/kéo/resize, kích thước 52×52 và 24 px; phần "vị trí tương đối" khi resize dùng kỳ vọng tạm Q-24), AC-26, AC-27 (modal; nhãn Hủy ❓ theo Q-25).
- **Trạng thái:** AC-18 (ảnh đang tải/lỗi), AC-27 (modal Chuyển tiếp mở).
- **Regression** R1…R5.
- **Không viết / `Chờ`:** Q-01 (trackpad, quán tính, cộng dồn nấc, hướng cuộn), Q-02 (vị trí ảnh sau zoom khi con trỏ lệch tâm, ảnh nhỏ / vừa vùng xem / hở mép, kéo và icon sau đó), Q-03 (AC-22 toàn bộ, AC-21[3] vị trí sau thả), Q-04 (nhấn vùng tối rồi rê), Q-06 (click thứ hai), Q-07 (ảnh nhỏ mức 2-4), Q-08 (ngưỡng tương phản), Q-09 (đầu/cuối), Q-10 (cửa sổ nhỏ), Q-11 (Ctrl/Shift/pinch), Q-12 (scroll vùng tối cuộn hội thoại). Q-24…Q-27 đã có kỳ vọng tạm trong case (Q-24 TXAN_119; Q-25 chỉ assert viewer không đổi; Q-26 tạo vùng tối bằng Thu nhỏ; Q-27 đo lại W1 sau Xoay), không `Chờ` hàng loạt.

## 9. Kết quả intake (output block)

```yaml
status: ok
featureId: "CRNR-TRINH-XEM-ANH"
caseCode: "TXAN"
lane: normal
flags: [regression-scope, flaky-risk]
hardGatesTriggered: []
testDepth: "Happy/Edge/Error đủ mọi AC (AC-01..AC-27, mọi bước [n]) và mọi BR (BR-01..BR-39) + exploratory (flaky-risk); không bắt buộc automation regression, không cần confirm scope"
recommendedTestTypes: [acceptance, system, e2e, regression, exploratory, a11y]
suggestedSkills: [qa-test-design, qa-test-types, qa-e2e-playwright, qa-test-data, qa-defect, qa-exit-criteria]
traceAxes: "BR-01..BR-39 (trục chính, số gốc) · AC-01..AC-27 (số gốc, bước [1]/[2]/[3]) · NR-01..NR-03, CR-01 · §7 migration. BR-30 chưa có AC riêng"
questions: 27   # 23 từ intake lần đầu + Q-24..Q-27 từ qa-test-case-writer (2026-11-02)
blockingQuestions: [Q-01, Q-02, Q-03]   # chặn theo nhóm case, không chặn toàn cục
deviations: [Đ-01 (spec cha cấm scroll/dblclick zoom, CRNR yêu cầu), Đ-02, Đ-03, Đ-04/Đ-04b, Đ-05, Đ-06, Đ-07..Đ-10]
parentFolder: "wiki/qa/features/CR-ANH-VIEWER/ có 01, 02, cau-hoi-gui-BA; KHÔNG có test case (03/04); cột BA trả lời trống"
reason: "Thay đổi UI tương tác thuần client (web desktop) trên trình xem ảnh: zoom scroll, double click, click vùng tối đóng, hiển thị nút chuyển ảnh. Không đổi dữ liệu, không API, không chạm hard gate. 2 flag: regression-scope (kế thừa toàn bộ viewer spec cha, ESC, thu hồi; spec cha chưa có test case) và flaky-risk (nấc scroll, double click/click/kéo, thả vùng tối). Lane normal. Rủi ro chính là kỳ vọng chưa đo được: Q-01 nấc scroll trackpad, Q-02 vị trí ảnh sau zoom không clamp vs CR:126, Q-03 BR-24 kéo cả ảnh trong vùng tối (AC-21[3] vs AC-22[3])."
nextAction:
  - "ok -> parent gọi qa-test-planner (Phase 2); lane normal, không gate xác nhận"
  - "Chuyển Q-01..Q-27 cho BA/Dev song song; ưu tiên BA: Q-03, Q-02, Q-23; BA + Dev: Q-01; Dev: Q-13 cũ (data-zoom/data-rotate) từ CR-ANH-VIEWER"
  - "Case Q chặn: viết sẵn phần suy ra, phần còn lại ghi Chờ Q-nn (không giả định hàng loạt); không tính vào độ phủ cho tới khi Q được trả lời"
  - "Báo thêm: spec cha CR v1.1 chưa có test case nào -> plan nên có tầng smoke cho phần kế thừa (icon zoom, xoay, kéo, Đóng/ESC, thumbnail) hoặc xác nhận với parent có viết riêng CR-ANH-VIEWER trước/sau"
```

## Lịch sử cập nhật

| Ngày | Người | Thay đổi |
|---|---|---|
| 2026-11-02 | QA (qa-intake-classifier) | Tạo intake lần đầu cho CRNR (Approved 15/10/2026): nguồn + AC-source, trục truy vết (BR-01…BR-39 ↔ AC-01…AC-27 ↔ NR-01…NR-03/CR-01, §7), flag + lane (normal: regression-scope + flaky-risk, không hard gate), 10 điểm lệch với spec cha / ESC / thu hồi (nổi bật: Đ-01 spec cha cấm zoom cuộn chuột/nhấp đúp), 23 câu hỏi (3 CHẶN theo nhóm: Q-01, Q-02, Q-03), đối chiếu 14 câu cũ của CR-ANH-VIEWER, điều kiện dữ liệu/môi trường, regression, danh sách viết được ngay. |
| 2026-11-02 | QA (nguồn: qa-test-case-writer) | Bổ sung Q-24…Q-27 vào §7 (Q-24 MỘT PHẦN; Q-25, Q-26, Q-27 KHÔNG CHẶN; tất cả BA), có dòng trích CRNR/CR và case liên quan; tổng Q = 27 (bảng tóm tắt §7.1, §2.5, §8, `questions` và nextAction ở §9, dòng đầu §7); Đ-08 gắn Q-27. Q-01…Q-23, lane, flag, hard gate, 3 Q CHẶN giữ nguyên. |
