# Brief chung cho writer Phase 3 — GONI-US4 (run /qa-orchestrator 17/11/2026)

> File điều phối của orchestrator, không phải test case. Mỗi writer đọc file này + phạm vi part trong prompt.

## Nguồn (chỉ đọc đúng các file này)
- Spec: `tailieu/[GONI] US4 - Đặt lịch cho Goni.md` (DRAFT 16/11, 18 BR, 50 AC, OQ1–OQ8, màn G1–G13) — trích `US4:<dòng>`. §4 "Ghi chú QA" = flow dạng chữ.
- Intake: `wiki/qa/intake/INTAKE-GONI-US4.md` (Đ-01…Đ-28, Q-01…Q-32, GA-01…GA-18, T0–T13, R…, RK…).
- Plan: `wiki/qa/test-plans/TP-GONI-US4.md` — mục 0 (quyết định Hồng), 1.3 (bảng part + quy tắc sở hữu), 1.4 (GA + điều kiện), 1.5 (kỹ thuật theo part), 3 (môi trường + dữ liệu), 5.2 (Q ảnh hưởng part).
- Template + rule: `wiki/qa/test-cases/_template.md` + rule `qa-test-case-writing/skill.md` (đường dẫn trong repo, chữ thường) — bảng 15 cột, nhóm A / nhóm B, Trace BR bắt buộc mỗi case, Expected Result đánh số theo bước Steps. Kỹ thuật: `qa-test-design/skill.md` nếu cần.
- Phụ thuộc (chỉ khi part cần, chỉ dòng intake/plan dẫn tới): US3 `tailieu/[GONI] US3 - Lịch sử trò chuyện và Cài đặt Goni.md`; US7 / US8 trong `tailieu/Signup] Đăng ký, đăng nhập bằng số điện thoại & hạn mức ChatGoni-export.markdown/00  [EPIC][Login%2FSignup] Đăng ký, đăng nhập bằng số điện thoại & hạn mức ChatGoni/`. P8 được đọc `wiki/qa/test-cases/GONI-US3.md` để tránh trùng case cascade xoá.

## Quyết định Hồng 17/11/2026
1. Shift-left Phase 2–3 qua gate high-risk. Case phụ thuộc Q chặn nhóm vẫn viết đủ bước + dữ liệu; Expected ghi `Chờ Q-nn`, không tính phủ. Q chặn rộng Q-01…Q-07 → áp GA có điều kiện (Note ghi điều kiện), KHÔNG `Chờ` hàng loạt.
2. Giữ **3 hard gate**: `data-integrity`, `security-test`, `cross-service-e2e`.
3. Duyệt cả **GA-01…GA-18**, áp có điều kiện theo plan 1.4.
4. **GA-07 xác nhận:** push kết quả lịch chỉ gửi khi công tắc của lịch AND công tắc toàn cục US3 "Kết quả của lịch đã đặt" AND quyền OS đều bật.
5. **GA-05 xác nhận:** thẻ G11 theo đúng chữ AC48 — chỉ 2 nút "Chạy bù ngay", "Bỏ qua lần này", không có nút xác thực SĐT; mâu thuẫn với US7 AC7 gửi BA.
6. 8 part chạy song song theo plan 1.3.

## Quy ước viết
- ID `[GNDL_NNN]` trong đúng dải ID của part (plan 1.3). Không dùng ID ngoài dải. Vượt trần số case → dừng, báo orchestrator.
- Trace BR theo `BRn / ACn` (kèm GA-nn khi áp giả định). Nhóm A = có chữ/số trong spec (AC, hoặc BR không có AC như BR6/BR11/BR17, bất biến GA đã duyệt); nhóm B = QA bổ sung, ĐO & GHI.
- Một case chạy cả Android + iOS (Note "chạy 2 nền tảng"); chỉ tách dòng khi hành vi khác theo nền tảng (quyền thông báo, bánh xe giờ, deep link…).
- Chuỗi UI: assert nguyên văn trong dấu "…" của AC/BR; chữ ngoài spec → ĐO & GHI (chỉ nhóm B). Nhóm A không dùng ĐO & GHI.
- Cột Error Code để trống (rule qa-test-case-writing); spec chưa có mã lỗi BE → không bịa mã.
- Case "đến giờ" cần môi trường rút ngắn chu kỳ: viết Expected đầy đủ; Note ghi "cần môi trường Q-18" (lúc chạy chưa có thì Result `Blocked (Chờ Q-18)`).
- Tuân thủ quy tắc sở hữu plan 1.3: phần thuộc part khác chỉ trace, không viết lại. Không tham chiếu ID của part khác.
- Không bịa nội dung US1 (thẻ lựa chọn), Figma G1–G13, màn "Tuỳ chỉnh…"/"Bỏ thay đổi?" (OQ8), 4 mẫu gợi ý (OQ7) → dùng GA/Q tương ứng trong intake.
- Q mới: mã tạm `Q-P<n>-nn`; GA mới: `GA-P<n>-nn` (chưa tính phủ tới khi orchestrator/Hồng duyệt).
- Không nạp skill `qa-testcase-mobile`; không viết chuỗi payload XSS / injection nguyên dạng (chỉ mô tả bằng lời, vd "tên lịch chứa thẻ script").
- KHÔNG đọc: `wiki/qa/test-cases/ZALO-OTP-2.md`, `wiki/qa/test-cases/G032.md`, `wiki/qa/test-cases/NR-SUPPORT-01-S2.md`, mọi `_parts/EPIC-WS-US1-*.md`, `wiki/qa/test-plans/TP-G032.md`, `wiki/qa/test-plans/TP-EPIC-WS-US1.md`, `wiki/qa/intake/INTAKE-G032.md`, toàn bộ `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`, và part của writer khác.

## File output của part
`wiki/qa/test-cases/_parts-GONI-US4/GONI-US4-P<n>.md` — chỉ phần: căn cứ cách hiểu ngắn của part, bảng nhóm A, bảng nhóm B, ma trận BR/AC → case của part, Q/GA mới, thống kê part. Không viết khối thông tin đầu file / lịch sử (orchestrator gộp sau).

## Bước gộp (sau khi 8 part xong) — quyết định 17/11/2026

8 part: P1 60 · P2 68 · P3 64 · P4 54 · P5 50 · P6 55 · P7 57 · P8 72 = **480 case** (orchestrator đếm lại bằng grep, không trùng ID).

**Hồng duyệt:**
1. **Duyệt cả 14 GA mới** → đánh số chính thức GA-19…GA-32 (bảng dưới), áp có điều kiện, tính phủ; điều kiện ghi ở Note.
2. **R1/R2/R3/R5 (regression US1/US7/US3) giữ nhóm A, blocking** theo plan 4.2.
3. **P8 bổ sung 3 case** dùng GNDL_544–546: (1) đặt lịch bằng lời và "+ Lịch mới" cùng lúc khi còn đúng 1 chỗ (giới hạn 5 lịch, data-integrity); (2) lịch tạo từ trang Lịch đã đặt rồi xoá cuộc trò chuyện BE tạo cho nó (cascade, data-integrity); (3) cuộc trò chuyện đã ghim nhận kết quả lịch (liên quan Q-11(b) US3).
4. **Gộp theo quy tắc sở hữu plan 1.3:** chỉ bỏ case trùng hẳn (cùng màn, cùng dữ liệu, cùng Expected), giữ bản của part sở hữu; giữ biến thể khác màn / khác điều kiện. Đánh số liên tục + `ID-MAP.md` như US3. Không sửa file US3. Điểm cần rà: P5 GNDL_317/318 ↔ P2 (bảng "Lịch mới" vs "Sửa lịch"); P3 GNDL_190 ↔ P4 (Chạy tiếp); P3 GNDL_202 ↔ P7 / P8 (Chạy bù); P8 GNDL_503 ↔ P6 AC45; P8 GNDL_513/516 ↔ US3 GNLS_122/127/147.

**Đánh số Q chính thức (orchestrator):**
| Mã tạm | Q chính thức | Mức |
|---|---|---|
| Q-P1-01 | Q-33 | không chặn |
| Q-P1-02 | Q-34 | không chặn |
| Q-P1-03 | Q-35 | không chặn |
| Q-P1-04 | Q-36 | không chặn |
| Q-P1-05 | Q-37 | một phần |
| Q-P2-01 | Q-38 | một phần |
| Q-P2-02 | Q-39 | không chặn |
| Q-P3-01 | Q-40 | một phần |
| Q-P3-02 | Q-41 | một phần |
| Q-P3-03 | Q-42 | không chặn |
| Q-P4-01 | Q-43 | một phần |
| Q-P4-02 | Q-44 | một phần |
| Q-P4-03 | Q-45 | không chặn |
| Q-P4-04 | Q-46 | không chặn |
| Q-P5-01 | Q-47 | không chặn |
| Q-P5-02 | Q-48 | không chặn |
| Q-P5-03 | Q-49 | một phần (data-integrity) |
| Q-P5-04 | Q-50 | không chặn |
| Q-P6-01 | Q-51 | một phần |
| Q-P6-02 | Q-52 | một phần |
| Q-P6-03 | Q-53 | một phần |
| Q-P6-04 | Q-54 | không chặn |
| Q-P7-01 | Q-55 | không chặn |
| Q-P7-02 | Q-56 | một phần |
| Q-P7-03 | Q-57 | một phần |
| Q-P7-04 | Q-58 | không chặn (làm rõ Q-03) |
| Q-P8-01 | Q-59 | chặn thực thi một phần |
| Q-P8-02 | Q-60 | không chặn |
| Q-P8-03 | Q-61 | không chặn |

**Đánh số GA chính thức (Hồng duyệt 17/11):** GA-P1-01 → GA-19 · GA-P1-02 → GA-20 · GA-P2-01 → GA-21 · GA-P3-01 → GA-22 · GA-P4-01 → GA-23 · GA-P4-02 → GA-24 · GA-P5-01 → GA-25 · GA-P5-02 → GA-26 · GA-P6-01 → GA-27 · GA-P6-02 → GA-28 · GA-P7-01 → GA-29 · GA-P7-02 → GA-30 · GA-P8-01 → GA-31 · GA-P8-02 → GA-32.

**Mâu thuẫn spec gửi BA (không phải Q thường):** Đ-24 (US4 BR3 tạo cuộc rỗng ↔ US3 BR1); Đ-01 (AC9 "không tính hạn mức" ↔ BR9 câu G1 tính 1 câu); AC12 "mọi chip cập nhật" ↔ BR15 "kết quả cũ không đổi"; GA-05 (AC48 ↔ US7 AC7).
