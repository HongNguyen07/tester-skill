# ADR-001: Chiến lược môi trường, đồng hồ thử và hạ tầng async cho test NR-SUPPORT-01

| Thuộc tính | Giá trị |
|---|---|
| **Status** | `Proposed` (draft do qa-initiative-builder, chờ Tester + DevOps + Dev BE chốt) |
| **Ngày** | `2026-10-31` |
| **Người quyết định** | Tester (Hồng), DevOps, Dev BE/FE |

---

## Context

NR-SUPPORT-01 có nhiều ca phụ thuộc thời gian và hạ tầng async: SLA theo giờ làm việc/nghỉ lễ (TC-24…29), tự đóng/nhắc theo ngày (TC-30, 31), Goni cần worker `goni-agent` (TC-32, 33), realtime cần Reverb/WebSocket (TC-37, 38), tranh chấp nhận ticket cần MySQL thật (TC-17). Tài liệu §4 mục 7 nói "dùng đồng hồ kiểm thử hoặc dữ liệu dựng sẵn trong môi trường cô lập" nhưng không nói cách nào. §15 mục 1: chưa kiểm MySQL, Reverb, Goni thật; chưa chạy ghép FE/BE thật. Hard gate QA liên quan: `security-test`, `multi-tenant-isolation`, `data-integrity`, `cross-service-e2e`.

---

## Decision

> Chưa chốt. Đề xuất để thảo luận.

1. Có một môi trường "cô lập" cho ca thời gian + thiết lập (S5, S6, S7): dữ liệu dựng sẵn hoặc đồng hồ thử, không chạm môi trường Test dùng chung (vì §15 mục 5: đổi cấu hình SLA không tính lại ticket cũ, ảnh hưởng chéo).
2. Ca scheduler (S6) do DevOps/Dev chạy tay `support:process-tickets` hoặc cho phép Tester kích hoạt; không chờ mốc giờ thật.
3. Ca Goni dùng nhánh có kiểm soát (bật/tắt/hết hạn mức/lỗi model); ca "Goni thật" xếp riêng, không chặn S1–S5, S7.
4. Ca realtime ghi frame WebSocket + GET tải lại; môi trường phải có Reverb.

---

## Alternatives Considered

| Option | Pros | Cons | Tại sao không chọn |
|---|---|---|---|
| Chạy trên Test dùng chung, chờ mốc giờ thật | Không cần dựng thêm | Ca ngày/giờ không chạy được; đổi SLA ảnh hưởng người khác | Không khả thi cho TC-24…31 |
| Môi trường cô lập + đồng hồ thử/dữ liệu dựng (đề xuất) | Lặp lại được, kiểm biên chính xác | Cần DevOps/Dev hỗ trợ | Đề xuất |
| Chỉ kiểm bằng unit test của Dev | Rẻ | Không phải black-box, không chứng minh end-to-end | Ngoài vai trò QA |

---

## Consequences

**Positive:**
- Ca SLA/scheduler lặp lại được, đối chiếu đúng số mẫu trong TC-24…29.

**Negative / Trade-offs:**
- Phụ thuộc DevOps/Dev; nếu chưa có thì S5, S6, S8 chỉ hoàn tất giai đoạn thiết kế (shift-left), chưa execute.

---

## References

- `tailieu/12-new-request-ticket-ho-tro-giua-gopany-va-cong-ty-khach.md` (NR:66, NR:68, NR:539, NR:543)
- `wiki/document/initiatives/INIT-001_nr-support-01-ticket-ho-tro.md`
