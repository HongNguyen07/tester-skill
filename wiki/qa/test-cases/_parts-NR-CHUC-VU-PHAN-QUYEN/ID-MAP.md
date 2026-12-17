# ID-MAP — NR-CHUC-VU-PHAN-QUYEN: ID part → file gộp, Q tạm → Q chính thức

> Bước gộp Phase 3 /qa-orchestrator ngày 17/12/2026 (vai qa-test-case-writer). File gộp: `wiki/qa/test-cases/NR-CHUC-VU-PHAN-QUYEN.md`. File part giữ nguyên làm nguồn. **ID đánh lại liên tục**: nhóm A trước (P1 rồi P2), nhóm B sau (P1 rồi P2) → `[CVPQ_001]…[CVPQ_052]`. Tham chiếu chéo trong case (Precondition / Postcondition) đã sửa theo số mới.

Tổng: 52 dòng part → **52 case** (nhóm A 36, nhóm B 16). Bỏ do trùng: **0**. Chuyển nhóm A ↔ B: 0. Case mới: 0.

| Part | Nhóm A (dòng part) | Nhóm B (dòng part) | Bỏ do trùng | Vào file gộp |
| --- | ---: | ---: | --- | ---: |
| P1 — Hiển thị chức vụ tại 3 khu vực | 23 | 5 | — | 28 |
| P2 — Real time, lỗi/quyền, regression, a11y/perf | 13 | 11 | — | 24 |

## Ánh xạ ID cũ → mới

| ID cũ (part) | Part | Nhóm | ID mới |
| --- | --- | --- | --- |
| [CVPQ_001]…[CVPQ_023] | P1 | A | [CVPQ_001]…[CVPQ_023] (giữ số) |
| [CVPQ_041] | P2 | A | [CVPQ_024] |
| [CVPQ_042] | P2 | A | [CVPQ_025] |
| [CVPQ_043] | P2 | A | [CVPQ_026] |
| [CVPQ_044] | P2 | A | [CVPQ_027] |
| [CVPQ_045] | P2 | A | [CVPQ_028] |
| [CVPQ_046] | P2 | A | [CVPQ_029] |
| [CVPQ_047] | P2 | A | [CVPQ_030] |
| [CVPQ_048] | P2 | A | [CVPQ_031] |
| [CVPQ_049] | P2 | A | [CVPQ_032] |
| [CVPQ_050] | P2 | A | [CVPQ_033] |
| [CVPQ_051] | P2 | A | [CVPQ_034] |
| [CVPQ_052] | P2 | A | [CVPQ_035] |
| [CVPQ_053] | P2 | A | [CVPQ_036] |
| [CVPQ_024] | P1 | B | [CVPQ_037] |
| [CVPQ_025] | P1 | B | [CVPQ_038] |
| [CVPQ_026] | P1 | B | [CVPQ_039] |
| [CVPQ_027] | P1 | B | [CVPQ_040] |
| [CVPQ_028] | P1 | B | [CVPQ_041] |
| [CVPQ_054] | P2 | B | [CVPQ_042] |
| [CVPQ_055] | P2 | B | [CVPQ_043] |
| [CVPQ_056] | P2 | B | [CVPQ_044] |
| [CVPQ_057] | P2 | B | [CVPQ_045] |
| [CVPQ_058] | P2 | B | [CVPQ_046] |
| [CVPQ_059] | P2 | B | [CVPQ_047] |
| [CVPQ_060] | P2 | B | [CVPQ_048] |
| [CVPQ_061] | P2 | B | [CVPQ_049] |
| [CVPQ_062] | P2 | B | [CVPQ_050] |
| [CVPQ_063] | P2 | B | [CVPQ_051] |
| [CVPQ_064] | P2 | B | [CVPQ_052] |

Lưu ý: số cũ [CVPQ_024]…[CVPQ_028] (P1 nhóm B) và [CVPQ_041]…[CVPQ_053] (P2 nhóm A) **trùng dải** với số mới của case khác — khi đọc file part phải tra bảng này, không so số trực tiếp.

## Q tạm → Q chính thức

| Q tạm | Part | Q chính thức | Case (ID mới) | Mức |
| --- | --- | --- | --- | --- |
| Q-P1-01 | P1 | Q-13 | [CVPQ_015] | Chặn cục bộ |
| Q-P1-02 | P1 | Q-14 | [CVPQ_010] | Chặn cục bộ |
| Q-P2-01 | P2 | Q-15 | [CVPQ_024] | Không chặn (giả định 3 tab riêng) |

Đã ghi thêm Q-13…Q-15 vào cuối `wiki/qa/intake/INTAKE-NR-CHUC-VU-PHAN-QUYEN.md` (mục "Q bổ sung từ Phase 3 (17/12)").

## ID bị loại (trùng hẳn)

Không có. Quy tắc: chỉ loại khi cùng mục đích + cùng bước (tiền điều kiện, thao tác, điều assert).

## Cặp đã rà nhưng giữ cả hai (khác góc kiểm)

| Cặp (ID mới) | Quyết định | Lý do |
| --- | --- | --- |
| [CVPQ_005] (P1) ↔ [CVPQ_033] (P2) | Giữ cả hai | 005: phân quyền NV-07 rồi mở lại → NV-07 ở nhóm đã chọn kèm chức vụ (BR-02). 033: regression G002 với NV-02 — tuỳ chọn "Hiển thị cuộc hội thoại chưa gắn nhân sự", số nhân sự N → N+1, không báo "Lưu thất bại" |
| [CVPQ_011] (P1) ↔ [CVPQ_034] (P2) | Giữ cả hai | Cùng gán NV-07 vào CV-03, nhưng 011 assert khu vực người đang phụ trách có chức vụ (BR-03); 034 assert CV-03 xuất hiện trong danh sách chat của NV-07 ở phiên B (regression G003 UC-07) |
| [CVPQ_018], [CVPQ_019] (P1) ↔ [CVPQ_036] (P2) | Giữ cả ba | 018/019: trùng tên khác ID → mỗi người đúng chức vụ (BR-05). 036: ô tìm theo tên vẫn lọc đúng và xoá trắng thì hiện lại đủ (regression). Bước 3 của 036 chồng một phần với 019 nhưng điều assert chính khác |
| [CVPQ_007] (P1) ↔ [CVPQ_049] (P2) | Giữ cả hai | 007: nhóm A, mọi hàng đầu/giữa/cuối có chức vụ đúng. 049: nhóm B perf-smoke, đo thời gian mở và độ mượt khi cuộn ở 3 khu vực |
| [CVPQ_017] (P1) ↔ [CVPQ_031] (P2) | Giữ cả hai | 017: hiển thị tĩnh 2 người trùng tên. 031: đổi chức vụ NV-01 thì chỉ dòng NV-01 đổi real time |

## Chỉnh sửa khi gộp (ngoài đánh số)

| Case (ID mới) | Sửa | Lý do |
| --- | --- | --- |
| [CVPQ_010], [CVPQ_015], [CVPQ_021] | Bỏ mã Q (Q-P1-02 / Q-P1-01 / Q-01) khỏi cột Trace BR | Trace chỉ chứa BR / AC / GA (skill §3); Q đã có ở Note `❓ Cần chốt` và Expected `Chờ Q-nn` |
| [CVPQ_031], [CVPQ_032] | Thêm `GA-07` vào Trace BR | Expected dùng ngưỡng "≤ 5 giây" là giả định GA-07 (brief §4: case dựa GA ghi GA ở Trace) |
| [CVPQ_024] | Precondition "(xem Q-P2-01)" → "(xem Q-15)" | Gán Q chính thức |
| [CVPQ_035], [CVPQ_047] | Giữ placeholder `{tên NV-07}` | TP §3 không đặt tên cho NV-07 (chỉ ví dụ chức vụ "CEO"); ghi rõ ở mục "Quy ước dữ liệu và dựng tình huống" của file gộp |
| Nhóm B | Thêm 2 group row (biên hiển thị P1 / lỗi-quyền-real time-perf-a11y P2) | Dễ đọc; không đổi case |
