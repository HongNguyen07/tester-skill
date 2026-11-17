# Brief chung cho writer Phase 3 — GONI-US3 (run /qa-orchestrator 17/11/2026)

> File điều phối của orchestrator, không phải test case. Mỗi writer đọc file này + phạm vi part trong prompt.

## Nguồn (chỉ đọc đúng các file này)
- Spec: `tailieu/[GONI] US3 - Lịch sử trò chuyện và Cài đặt Goni.md` (DRAFT 16/11, 14 BR, 44 AC, OQ1–OQ6) — trích `US3:<dòng>`.
- Intake: `wiki/qa/intake/INTAKE-GONI-US3.md` (Q-01…Q-29, GA-01…GA-16, Đ-01…Đ-14, T0–T9, R1–R8).
- Plan: `wiki/qa/test-plans/TP-GONI-US3.md` — mục 0 (quyết định Hồng), 1.3 (bảng part + quy tắc sở hữu), 1.4 (GA + điều kiện), 3 (dữ liệu T0–T9).
- Template + rule: `wiki/qa/test-cases/_template.md` + skill `qa-test-case-writing` (bảng 15 cột, nhóm A / nhóm B, Trace BR bắt buộc mỗi case, Expected Result đánh số theo bước Steps). Skill `qa-test-design` nếu cần kỹ thuật.
- Phụ thuộc (chỉ P6 / khi cần): US7, US8 Epic SĐT trong `tailieu/Signup] Đăng ký, đăng nhập bằng số điện thoại & hạn mức ChatGoni-export.markdown/00  [EPIC][Login%2FSignup] Đăng ký, đăng nhập bằng số điện thoại & hạn mức ChatGoni/`.

## Quyết định Hồng 17/11/2026
1. Shift-left Phase 2–3 qua gate high-risk. Case phụ thuộc Q chặn vẫn viết đủ bước + dữ liệu; Expected ghi `Chờ Q-nn`, không tính phủ. Theo plan mục 0: Q-01…Q-06 → áp GA (tính phủ, điều kiện ở Note), không Chờ hàng loạt; `Chờ` chỉ cho phần GA không suy ra được.
2. Giữ 2 hard gate `data-integrity` và `security-test`.
3. Duyệt cả 16 GA (GA-01…GA-16), áp có điều kiện theo plan mục 1.4.

## Quy ước viết
- ID `[GNLS_NNN]` trong đúng dải ID của part (plan 1.3). Không dùng ID ngoài dải. Vượt trần số case → dừng, báo orchestrator.
- Trace BR theo `BRn / ACn`. Nhóm A = có AC; nhóm B = QA bổ sung (vế không có AC, edge/negative ngoài AC, hồi quy...).
- Một case chạy cả Android + iOS (Note "chạy 2 nền tảng"); chỉ tách dòng khi hành vi khác theo nền tảng.
- Chuỗi UI: assert nguyên văn trong dấu "…" của AC; chữ ngoài AC → ĐO & GHI (chỉ nhóm B). Nhóm A không dùng ĐO & GHI.
- Cột Error Code để trống (skill qa-test-case-writing); mã lỗi kỳ vọng (nếu có) nằm trong Expected. Spec chưa có mã lỗi BE → không bịa mã.
- Case xuyên part trace theo AC/BR, không tham chiếu ID của part khác.
- Q mới: mã tạm `Q-P<n>-nn`; GA mới: `GA-P<n>-nn` (chưa tính phủ tới khi orchestrator/Hồng duyệt).
- Không bịa nội dung US1 / US4 / hàng F / Figma (chưa có tài liệu) → GA-13 / `Chờ Q-25`, `Q-26`.

## File output của part
`wiki/qa/test-cases/_parts-GONI-US3/GONI-US3-P<n>.md` — chỉ phần: căn cứ cách hiểu ngắn của part, bảng nhóm A, bảng nhóm B, ma trận BR/AC → case của part, Q/GA mới, thống kê part. Không viết khối thông tin đầu file / lịch sử (orchestrator gộp sau).

## Bước gộp (sau khi 7 part xong) — quyết định 17/11/2026

**Hồng duyệt:**
- Case nhóm B ghi "Bất biến" (P4: GNLS_336, 339, 346, 347, 348, 349; P2: GNLS_141–143) → **chuyển lên nhóm A**, Trace BR theo BR7 / BR8 / BR6 + GA-10 / GA-12 (đã duyệt), tính vào hard gate. P2 141–143 (hiển thị an toàn) trùng P7 616–619 → gộp, giữ bản P7.
- **Duyệt cả 6 GA mới** (ngưỡng 1 phút của GA-21 vẫn gửi BA xác nhận qua Q-39).

**Đánh số Q chính thức (orchestrator):**
| Mã tạm | Q chính thức | Ghi chú |
|---|---|---|
| Q-P1-01 | Q-30 | không chặn |
| Q-P1-02 | Q-31 | không chặn |
| Q-P2-01 | Q-32 | không chặn |
| Q-P2-02 | Q-33 | không chặn (giả định: hiện đúng chữ đã gõ) |
| Q-P2-03 | Q-34 | không chặn |
| Q-P3-01 | Q-35 | không chặn |
| Q-P3-02 | Q-36 | không chặn |
| Q-P3-03 | Q-37 | không chặn |
| Q-P4-01 | Q-38 | không chặn |
| Q-P4-02 + Q-P7-01 | Q-39 | gộp: độ trễ thu hồi link / ảnh Goni qua địa chỉ trực tiếp; một phần |
| Q-P5-01 | Q-40 | không chặn |
| Q-P5-02 | Q-41 | không chặn, phụ thuộc Q-06 |
| Q-P5-03 | Q-42 | không chặn, phụ thuộc Q-06 |
| Q-P5-04 | Q-43 | một phần |
| Q-P6-01 | Q-44 | không chặn |
| Q-P6-02 | Q-45 | một phần (BR13 Android ≤12) |
| Q-P7-02 | Q-46 | **chặn nhóm đồng bộ 2 thiết bị** (phiên đơn → nhóm đồng bộ Blocked) |
| Q-P7-03 | Q-47 | không chặn |

**Đánh số GA chính thức (Hồng duyệt 17/11):** GA-P4-01 → GA-17 · GA-P5-01 → GA-18 · GA-P6-01 → GA-19 · GA-P6-02 → GA-20 · GA-P7-01 → GA-21 · GA-P7-02 → GA-22.

**Trùng lặp cần xử lý khi gộp:** cascade xoá + link ẩn danh + máy thứ hai khi xoá thuộc P4 — case P7 trùng ý thì giữ P4, P7 chỉ giữ phần security / đồng bộ riêng. P2 GNLS_139 (cuộc bị xoá ở máy khác rồi bấm kết quả tìm) đối chiếu với nhóm đồng bộ P7 — trùng thì giữ một.

## DANH SÁCH CẤM ĐỌC (tránh lỗi 403 do payload)
Không nạp skill `qa-testcase-mobile`; không đọc `wiki/qa/test-cases/ZALO-OTP-2.md`, `G032.md`, `NR-SUPPORT-01-S2.md`, `wiki/qa/test-cases/_parts/`, `TP-G032.md`, `TP-EPIC-WS-US1.md`, `INTAKE-G032.md`, `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`. Không đọc file part của writer khác. Không viết chuỗi payload XSS/injection nguyên dạng — mô tả bằng lời (vd "tiêu đề chứa thẻ HTML dạng script").
