<!-- nguồn: https://docs.gopany.tech/doc/app-002-thanh-toan-lan-dau-OVX2fgmPvm | id db7533c3-3ac4-4461-936e-f91948274f45 | updatedAt 2026-12-23T04:03:41.483Z | tải 2026-12-24 -->

> 📄 Nguồn: `APP - 002 - Thanh toán lần đầu - thanhnt - 12-12-2026.md` (kho đặc tả Gopany-App, thư mục dac-ta/APP). Bản trên Outline cập nhật ngày 23/12/2026. Link trong đặc tả gốc trỏ tới mục khác đã chuyển thành chữ thường; tìm theo mã (Quy tắc 01, Ngoại lệ 02, TB-01…) bằng Ctrl/Cmd+F.

> 🏷 **APP-002 - Thanh toán lần đầu - thanhnt - 12/12/2026**

> Cách đọc (🔴 🟢 🟡, mã bước, Ngoại lệ, Quy tắc, TB): docs/01-CACH-DOC-DAC-TA · Thuật ngữ: docs/02-THUAT-NGU-VIET-TAT · Câu hỏi và câu trả lời gốc: docs/08-CAU-HOI-CHO-DUYET


---

## Lịch sử thay đổi — Changelog

| Ngày | Phiên bản | Người thay đổi | Mục thay đổi | Nội dung | Vị trí |
|------|-----------|----------------|--------------|----------|--------|
| 22-12-2026 | v1.8      | thanhnt        | 4            | Bỏ số 90 ngày cố định ở điểm vào Luồng phụ qua đối tác; trỏ sang Thời gian ghi nhận link của từng chiến dịch (CH-APP-058) | —      |
| 12-12-2026 | v1.7      | thanhnt        | 10I, 12      | Phần gia hạn, nâng cấp sau tháng ưu đãi chuyển sang `APP-003` | —      |
| 12-12-2026 | v1.6      | thanhnt        | 3            | Qua đối tác: thẻ gói trong hộp thoại bước 1 hiện giá đã giảm, giá gốc gạch ngang, nhãn số tiền tiết kiệm | Toàn cảnh luồng |
| 12-12-2026 | v1.5      | thanhnt        | 11           | Thêm tiêu chí: workspace đã thanh toán thì không còn lựa chọn 1 tháng ưu đãi, không còn dòng Thanh toán lần đầu, không còn giảm giá đối tác | Quy tắc 08 |
| 12-12-2026 | v1.4      | thanhnt        | 3, 6         | Qua đối tác: thẻ gói ở trang chọn gói hiện giá kỳ sau giảm % đối tác, giá gốc gạch ngang (thanhnt yêu cầu 12/12/2026) | Quy tắc 04 |
| 12-12-2026 | v1.3      | thanhnt        | Tất cả       | Viết lại theo mô hình anh Thành chốt: kỳ bán thường 6 / 12 tháng; ưu đãi lần đầu là **1 tháng giá ưu đãi** (giá cố định từng gói ở `ADM-009`). Không qua đối tác: mặc định chọn 1 tháng ưu đãi, đổi được sang 6 / 12 tháng. Qua đối tác: mua kỳ 6 / 12 tháng giảm % đối tác, kèm dòng "Thanh toán lần đầu" bỏ được bằng nút − (CH-APP-018 đến CH-APP-021). Bỏ hộp thoại "Bỏ ưu đãi?" | Toàn cảnh luồng |
| 12-12-2026 | v1.2      | thanhnt        | 3, 4, 6, 11  | Chu kỳ thanh toán chỉ còn 6 tháng và 12 tháng (sếp chốt); ví dụ tiền tính lại theo kỳ 6 tháng | Quy tắc 05 |
| 12-12-2026 | v1.1      | thanhnt        | 1, 3, 4, 6, 8, 11, 13 | Tạm tính = giá bán của gói; Tóm tắt thanh toán chỉ có ưu đãi giới thiệu và ưu đãi lần đầu | Quy tắc 04 |
| 12-12-2026 | v1.0      | thanhnt        | Tất cả       | Tạo bản nháp từ mô tả luồng tổng quan của thanhnt, câu trả lời CH-APP-011 đến CH-APP-016, kiểm chứng hộp thoại thanh toán trên app.gopany.com và Chiến dịch giới thiệu ở Gopany Admin ngày 12/12/2026 | —      |


---

## Thông tin tài liệu

| Trường | Nội dung |
|--------|----------|
| **Feature ID** | APP-002  |
| **Tên** | Thanh toán lần đầu (first plan purchase) |
| **Module** | Ứng dụng Gopany › trang chọn gói (app.gopany.com/plan) › hộp thoại Thanh toán |
| **Owner (BA)** | thanhnt  |
| **Dev assignee** | Chưa giao |
| **Priority** | P1 — chuyển workspace miễn phí sang trả phí |
| **Sprint** | Chưa xếp |
| **Version** | 1.8      |
| **Status** | Draft    |
| **Last updated** | 22-12-2026 |

> 🟡 **Thiết kế tham chiếu:** hộp thoại Thanh toán 3 bước đang chạy trên app.gopany.com (ảnh bước 1: `Nguồn/hinh/2026-12-12 - Hop thoai nang cap buoc 1.png`); design system `docs/design-system/web.md`; bảng màn trên Figma trang "APP-002 · Thanh toán lần đầu".

> 🟡 **Quy ước tài liệu:** đặc tả viết **thuần nghiệp vụ** (CH-CHUNG-003). Mục 8D và mục 9 ghi `N/A` — đây là chủ đích. Tài liệu chỉ tả **phần thêm** vào luồng thanh toán đang chạy; bước Thông tin khách hàng, mã QR, xác nhận tiền giữ như hiện tại.


---

## 1. Tổng quan

Gói bán theo kỳ **6 tháng** và **12 tháng**. Workspace chưa từng thanh toán được thêm một lựa chọn: **1 tháng giá ưu đãi** (giá cố định từng gói, cấu hình ở `ADM-009`), dùng **một lần**.

* **Không qua đối tác:** trang chọn gói mặc định chọn sẵn "1 tháng ưu đãi"; khách đổi được sang 6 / 12 tháng giá thường.
* **Qua đối tác** (đăng ký bằng link hoặc mã của chiến dịch giới thiệu có giảm giá): khách mua kỳ 6 / 12 tháng, được giảm % theo chiến dịch; tóm tắt thanh toán có thêm dòng **Thanh toán lần đầu** (1 tháng giá ưu đãi, không giảm %), khách bấm **−** về 0 thì không tính tiền dòng này.

Thanh toán xong bất kỳ đơn gói nào thì workspace không còn ưu đãi lần đầu, không còn giảm giá đối tác.

**Use Case Description:**

> Là chủ doanh nghiệp đang dùng gói Miễn phí, tôi muốn trả ít tiền cho tháng đầu để dùng thử gói trả phí, hoặc mua luôn kỳ 6 / 12 tháng với ưu đãi của người giới thiệu, và thấy rõ mình trả bao nhiêu.

**Người dùng mục tiêu:** chủ doanh nghiệp của workspace chưa từng thanh toán gói.

**Vị trí trong vòng đời dữ liệu:**

| Thao tác | Nội dung | Ở đâu trong tài liệu |
|----------|----------|----------------------|
| **Thêm** | **Mua 1 tháng ưu đãi (không qua đối tác)** | ⭐ **Luồng chính** — mục 3 |
| Thêm     | Đổi sang kỳ 6 / 12 tháng giá thường | Luồng phụ 01         |
| Thêm     | Mua gộp qua đối tác | Luồng phụ 02         |
| Xoá      | Bỏ dòng Thanh toán lần đầu bằng nút − | Luồng phụ 03         |


---

## 2. Điều kiện tiên quyết

**Trigger:** Chủ doanh nghiệp mở trang chọn gói hoặc bấm **Nâng cấp ‹gói›**.

**Pre-conditions:**

- [ ] Workspace chưa từng có đơn gói đã thanh toán (Quy tắc 01)

**Post-conditions:**

* Đơn chốt từng dòng và tổng tiền lúc tạo mã QR
* Thanh toán xong: gói kích hoạt như hiện tại; workspace hết "lần đầu" — không còn ưu đãi lần đầu, không còn giảm giá đối tác


---

## 3. Luồng chính

### Toàn cảnh luồng

**Luồng chính** *(không qua đối tác, có chương trình ưu đãi đang chạy)*


1. Chủ doanh nghiệp mở trang chọn gói
2. Hệ thống ghi ngày workspace thấy ưu đãi (lần đầu), hiện dải ưu đãi và công tắc chu kỳ chọn sẵn **1 tháng ưu đãi** (Quy tắc 02, Quy tắc 03)
   * Màn hình: dải "Ưu đãi đăng ký lần đầu: dùng thử 1 tháng giá ưu đãi · Còn 14 ngày"; công tắc **1 tháng ưu đãi** · 6 tháng · 12 tháng; gói có giá ưu đãi hiện "28.000đ / 1 tháng", giá gạch là giá 1 tháng quy đổi (56.000đ), nhãn "Ưu đãi lần đầu"; gói không có giá ưu đãi hiện giá kỳ 6 tháng
3. Chủ doanh nghiệp bấm **Nâng cấp ‹gói›**
4. Hệ thống mở hộp thoại Thanh toán, bước 1 **Xác nhận gói** (Quy tắc 05)
   * Màn hình: Gói nâng cấp · Chu kỳ "1 tháng · ưu đãi lần đầu" · Tạm tính 28.000đ · VAT · Tổng thanh toán 28.000đ; dòng ghi chú "Ưu đãi chỉ dùng một lần. Hết tháng, gia hạn theo kỳ 6 hoặc 12 tháng."
5. Chủ doanh nghiệp bấm **Tiếp tục**, điền **Thông tin khách hàng** (như hiện tại), bấm **Tiếp tục**
6. Hệ thống kiểm lại ưu đãi, tính lại tổng, tạo đơn chốt các dòng, hiện mã QR (Quy tắc 08, Quy tắc 09)
   * Màn hình: bước 3 Thanh toán QR như hiện tại; số tiền là tổng ở bước 1
7. Chủ doanh nghiệp chuyển khoản
8. Hệ thống xác nhận thanh toán, kích hoạt gói 1 tháng, đánh dấu ưu đãi lần đầu **Đã dùng** (Quy tắc 06, Quy tắc 08)
   * Màn hình: "Thanh toán thành công" như hiện tại; trang chọn gói không còn dải, công tắc chỉ còn 6 tháng · 12 tháng; **không hiện toast** mới

**Luồng phụ** *(vẫn thành công)*

* **2a.** Không có ưu đãi cho workspace: không có chương trình đang diễn ra, quá hạn dùng, hoặc workspace đã từng thanh toán (Quy tắc 01, Quy tắc 02)
  * Màn hình: không có dải; công tắc chỉ 6 tháng · 12 tháng, chọn sẵn 6 tháng; giá kỳ thường
  * → tiếp tục bước 3
* **2b.** Chủ doanh nghiệp đăng ký qua đối tác (Luồng phụ 02, Quy tắc 04)
  * **2b1.** Hệ thống hiện công tắc 6 tháng · 12 tháng, chọn sẵn 6 tháng; không có lựa chọn 1 tháng ưu đãi
    * Màn hình: thẻ gói hiện **giá kỳ đã giảm** (Cơ bản "302.400đ / 6 tháng"), giá gốc gạch ngang bên dưới (336.000đ), nhãn "−10% giới thiệu"; đổi sang 12 tháng thì cả hai giá tính theo kỳ 12 tháng; dải "Bạn được giảm 10% gói trả phí đầu tiên nhờ người giới thiệu"
  * → tiếp tục bước 3
* **3a.** Chủ doanh nghiệp (không qua đối tác) đổi công tắc sang 6 tháng hoặc 12 tháng (Luồng phụ 01)
  * **3a1.** Hệ thống hiện giá kỳ thường
    * Màn hình: thẻ gói "336.000đ / 6 tháng"; bước 1: Chu kỳ 6 tháng · Tạm tính 336.000đ · Tổng 336.000đ; không có dòng ưu đãi; ưu đãi vẫn còn nếu khách quay lại chọn 1 tháng ưu đãi trước khi thanh toán
  * → tiếp tục bước 3
* **4a.** Qua đối tác: bước 1 mua gộp (Luồng phụ 02, Quy tắc 04)
  * **4a1.** Hệ thống hiện tóm tắt: Gói · 6 tháng 336.000đ · **Giảm giá giới thiệu (−10%)** −33.600đ · **Thanh toán lần đầu · 1 tháng ưu đãi** \[− 1 +\] 28.000đ · VAT · Tổng 330.400đ
    * Màn hình: thẻ gói bên trái hiện giá kỳ đã giảm "302.400đ / 6 tháng", giá gốc 336.000đ gạch ngang và nhãn "Tiết kiệm 33.600đ"; dòng Thanh toán lần đầu nền xanh nhạt, nút **−** và **+**, số lượng 1 (tối đa 1); ghi chú "Dùng 1 tháng ưu đãi trước, kỳ 6 tháng tính từ sau tháng này."
  * → tiếp tục bước 5
* **4b.** Chủ doanh nghiệp bấm **−** ở dòng Thanh toán lần đầu (Luồng phụ 03)
  * **4b1.** Hệ thống đặt số lượng 0, không tính dòng này, tính lại tổng
    * Màn hình: dòng mờ "0 · 0đ", nút **+** bấm được để thêm lại; Tổng 302.400đ; **không hiện toast**
  * → tiếp tục bước 5
* **4c.** Gói được chọn không có giá ưu đãi trong chương trình (Quy tắc 05)
  * Màn hình: không có lựa chọn 1 tháng ưu đãi cho gói đó; bước 1 tính giá kỳ; dưới tóm tắt: "Ưu đãi đăng ký lần đầu áp dụng cho gói Cơ bản, Mở rộng."
  * → tiếp tục bước 5

**Ngoại lệ** *(thất bại, hoặc quay lại sửa)*

* **6a.** Ưu đãi hoặc giảm giá đối tác đã đổi so với màn đang hiện: chương trình tắt, hết hạn dùng, workspace vừa thanh toán ở nơi khác, chiến dịch đổi mức (Ngoại lệ 01, Quy tắc 09)
  * Màn hình: toast TB-01 mức Cảnh báo "Ưu đãi đã thay đổi · Vui lòng kiểm tra lại tổng thanh toán."; hộp thoại quay về bước 1 với các dòng và tổng mới; không tạo đơn
  * → quay lại bước 4
* **6b.** Lỗi tạo mã QR (Ngoại lệ 02)
  * Màn hình: báo lỗi tạo mã QR như luồng hiện có, không đổi; ưu đãi không bị đánh dấu dùng
  * → quay lại bước 5
* **7a.** Khách huỷ đơn hoặc mã QR hết hạn (Ngoại lệ 03, Quy tắc 08)
  * Màn hình: như hiện tại; ưu đãi còn hạn thì vẫn hiện ở lần mở sau
  * → Use Case dừng lại

### Sơ đồ luồng

**Tác nhân:**

| Tác nhân | Vai trò |
|----------|---------|
| Chủ doanh nghiệp | Chọn gói, kỳ, giữ hoặc bỏ dòng Thanh toán lần đầu, thanh toán |
| Hệ thống | Ứng dụng Gopany: xác định ưu đãi, tính tiền, tạo đơn, kích hoạt gói |

**Điểm vào:** trang chọn gói. **Điểm ra:** thành công — gói kích hoạt, ưu đãi lần đầu Đã dùng; thất bại — quay lại bước 1 (Ngoại lệ 01, 02) hoặc dừng (Ngoại lệ 03).

 ![Luồng chính — Mua 1 tháng ưu đãi](/api/attachments.redirect?id=feb288a2-4728-49e0-b08b-87d50fde9360)

> 🗂 BPMN: APP - 002 - Luồng chính - Mua 1 tháng ưu đãi - thanhnt - 12-12-2026.drawio · .bpmn


---

## 4. Luồng phụ

### Luồng phụ 01 — Đổi sang kỳ 6 hoặc 12 tháng

 ![Luồng phụ 01 — Đổi sang kỳ 6 hoặc 12 tháng](/api/attachments.redirect?id=3df5c6f9-50d6-4ef5-81d3-d1b5a07e7787)

> 🗂 BPMN: APP - 002 - Luồng phụ 01 - Đổi sang kỳ 6 hoặc 12 tháng - thanhnt - 12-12-2026.drawio · .bpmn

* **Điểm vào:** công tắc chu kỳ trên trang chọn gói (khách không qua đối tác). **Điểm ra:** như luồng chính từ bước 3, giá kỳ thường.
* Diễn tiến: nhánh **3a** ở Toàn cảnh luồng.
* Thanh toán kỳ 6 / 12 tháng xong thì ưu đãi 1 tháng mất theo Quy tắc 08.

### Luồng phụ 02 — Mua gộp qua đối tác

 ![Luồng phụ 02 — Mua gộp qua đối tác](/api/attachments.redirect?id=05de28c3-a68a-43a1-a323-2134f5a9545c)

> 🗂 BPMN: APP - 002 - Luồng phụ 02 - Mua gộp qua đối tác - thanhnt - 12-12-2026.drawio · .bpmn

* **Điểm vào:** chủ doanh nghiệp đã gắn với một chiến dịch giới thiệu có "Giảm giá gói trả phí đầu tiên" > 0% (link 🔴 ~~trong 90 ngày~~ 🟢 trong Thời gian ghi nhận link của chiến dịch — `APP-004`, `ADM-010`, hoặc mã nhập tay trong 7 ngày sau đăng ký — theo cấu hình chiến dịch). **Điểm ra:** như luồng chính từ bước 5.
* Diễn tiến: nhánh **2b**, **4a** ở Toàn cảnh luồng.
* Ví dụ gói Cơ bản kỳ 6 tháng 336.000đ, chiến dịch giảm 10%, giá ưu đãi 1 tháng 28.000đ: 336.000đ − 33.600đ + 28.000đ = **330.400đ**. Bỏ dòng Thanh toán lần đầu: **302.400đ**.
* Giữ dòng Thanh toán lần đầu: dùng 1 tháng ưu đãi trước, kỳ 6 tháng bắt đầu sau tháng này (tổng 7 tháng) (Quy tắc 06).

### Luồng phụ 03 — Bỏ dòng Thanh toán lần đầu

 ![Luồng phụ 03 — Bỏ dòng Thanh toán lần đầu](/api/attachments.redirect?id=42d1bada-b25c-4e3f-9272-0c2ccf4fd866)

> 🗂 BPMN: APP - 002 - Luồng phụ 03 - Bỏ dòng Thanh toán lần đầu - thanhnt - 12-12-2026.drawio · .bpmn

* **Điểm vào:** nút **−** ở dòng Thanh toán lần đầu. **Điểm ra:** tổng không còn dòng này; bấm **+** để thêm lại trước khi thanh toán.
* Diễn tiến: nhánh **4b** ở Toàn cảnh luồng.
* Không hỏi xác nhận vì thêm lại được ngay. Thanh toán đơn không có dòng này thì workspace đã trả tiền gói, nên ưu đãi lần đầu mất theo Quy tắc 08.


---

## 5. Luồng ngoại lệ

| Code | Tại bước | Trigger (Điều kiện kích hoạt) | UI Response (Phản hồi giao diện) | Notification (Thông báo bên ngoài) | Recovery (Hướng xử lý) | Kết cục |
|------|----------|-------------------------------|----------------------------------|------------------------------------|------------------------|---------|
| Ngoại lệ 01 | 6a       | Ưu đãi hoặc giảm giá đối tác đổi so với màn (Quy tắc 09) | Toast TB-01; về bước 1 với tổng mới | —                                  | Xem lại tổng           | Quay lại bước 4 |
| Ngoại lệ 02 | 6b       | Lỗi hệ thống khi tạo mã QR    | Báo lỗi tạo mã QR như luồng hiện có, không đổi | Ghi nhật ký lỗi hệ thống           | Thử lại sau            | Quay lại bước 5 |
| Ngoại lệ 03 | 7a       | Huỷ đơn, mã QR hết hạn        | Như hiện tại                     | —                                  | Mua lại; ưu đãi còn nếu còn hạn | Dừng    |


---

## 6. Quy tắc nghiệp vụ

| Code | Rule (Quy tắc) | Lý do |
|------|----------------|-------|
| Quy tắc 01 | **Lần đầu** = workspace chưa từng có đơn gói **đã thanh toán**. Đơn huỷ, hết hạn không tính | thanhnt chốt 12/12/2026 (CH-APP-015) |
| Quy tắc 02 | Ưu đãi lần đầu hiện khi: có chương trình **Đang diễn ra** (`ADM-009`), workspace lần đầu, còn trong hạn dùng. **Thấy ưu đãi** = lần đầu chủ doanh nghiệp mở trang chọn gói hoặc hộp thoại Thanh toán khi chương trình đang diễn ra; hạn dùng = ngày đó + N ngày, không quá ngày kết thúc. Dải hiện số ngày còn lại | thanhnt chốt 12/12/2026 (CH-APP-012, CH-ADM-107) |
| Quy tắc 03 | Không qua đối tác: công tắc chu kỳ **1 tháng ưu đãi · 6 tháng · 12 tháng**, chọn sẵn 1 tháng ưu đãi. Khách đổi sang 6 / 12 tháng được, giá thường | thanhnt chốt 12/12/2026 (CH-APP-018, CH-APP-019) |
| Quy tắc 04 | Qua đối tác: công tắc chỉ 6 tháng · 12 tháng. Bước 1 có **Giảm giá giới thiệu** = % của chiến dịch × giá kỳ, và dòng **Thanh toán lần đầu** (1 tháng giá ưu đãi, số lượng 0 hoặc 1, mặc định 1). % đối tác **không** áp vào dòng Thanh toán lần đầu. Ngay trên thẻ gói ở trang chọn gói đã hiện giá kỳ sau giảm và giá gốc gạch ngang, để khách thấy ưu đãi trước khi mở hộp thoại | thanhnt chốt 12/12/2026 (CH-APP-020, CH-APP-021) |
| Quy tắc 05 | Giá 1 tháng ưu đãi lấy từ chương trình (`ADM-009`), theo từng gói. Gói không có giá ưu đãi thì không có lựa chọn 1 tháng ưu đãi và không có dòng Thanh toán lần đầu | `ADM-009` Quy tắc 01, Quy tắc 02 |
| Quy tắc 06 | Tháng ưu đãi dùng 1 tháng từ lúc thanh toán. Mua gộp qua đối tác: tháng ưu đãi dùng trước, kỳ 6 / 12 tháng tính tiếp sau. Điểm GOni của tháng ưu đãi bằng điểm 1 tháng của gói (`ADM-004`) | Giả định của BA, chờ thanhnt xác nhận (CH-APP-022, CH-APP-023) |
| Quy tắc 07 | Thứ tự tính khi qua đối tác: giá kỳ → trừ giảm giá giới thiệu → cộng dòng Thanh toán lần đầu (nếu số lượng 1). Làm tròn xuống tới đồng. Mỗi khoản một dòng | Đề xuất của BA theo CH-APP-020 |
| Quy tắc 08 | Đơn chốt các dòng và tổng lúc tạo mã QR; trả theo đơn dù ưu đãi hết hạn sau đó. Huỷ đơn, mã hết hạn: ưu đãi vẫn còn nếu còn hạn. Thanh toán xong bất kỳ đơn gói nào: ưu đãi lần đầu **Đã dùng**, workspace không còn giảm giá đối tác | thanhnt chốt 12/12/2026: "Sau khi thanh toán xong sẽ mất ưu đãi" |
| Quy tắc 09 | Lúc tạo mã QR hệ thống tính lại tổng theo ưu đãi hiện tại; khác số trên màn thì không tạo đơn, báo TB-01 | Không thu số tiền khác số khách thấy |
| Quy tắc 10 | Hoa hồng người giới thiệu tính trên số tiền thực nhận của đơn | Theo cấu hình Chiến dịch giới thiệu sẵn có |


---

## 7. Trạng thái

**Entity:** Ưu đãi đăng ký lần đầu của một workspace

| Từ trạng thái | Sự kiện (Event) | Sang trạng thái | Điều kiện | Side Effect (Tác dụng phụ) |
|---------------|-----------------|-----------------|-----------|----------------------------|
| *(chưa có)*   | Lần đầu thấy ưu đãi | Đang có         | Workspace lần đầu, chương trình đang diễn ra | Ghi ngày thấy, tính hạn dùng |
| Đang có       | Thanh toán xong bất kỳ đơn gói nào | Đã dùng         | —         | Không còn ưu đãi, không còn giảm giá đối tác |
| Đang có       | Quá hạn dùng, chương trình tắt hoặc kết thúc | Hết hạn         | —         | Không hiện nữa             |

```mermaid
stateDiagram-v2
    [*] --> DangCo : Lần đầu thấy ưu đãi
    DangCo --> DaDung : Thanh toán xong
    DangCo --> HetHan : Quá hạn hoặc chương trình dừng
    DaDung --> [*]
    HetHan --> [*]
    DangCo : Đang có
    DaDung : Đã dùng
    HetHan : Hết hạn
```


---

## 8. Dữ liệu — Trường & Biến thể

### 8A — Trường nghiệp vụ

| Trường | Bắt buộc | Kiểu | Quy tắc nghiệp vụ | Ghi chú |
|--------|----------|------|-------------------|---------|
| Ưu đãi của workspace — Chương trình, Ngày thấy, Hạn dùng tới, Trạng thái | ✅        | chương trình (`ADM-009`), ngày giờ, *(bộ trạng thái mục 7)* | Quy tắc 02        | Một workspace một dòng |
| Đơn — Chu kỳ (1 tháng ưu đãi / 6 tháng / 12 tháng), Giá kỳ, Giảm giá giới thiệu, Thanh toán lần đầu (số lượng, giá), Tổng | ✅        | chọn, tiền | Quy tắc 04, Quy tắc 07 | 📌 lưu cứng lúc tạo mã QR |
| Đơn — Chương trình ưu đãi lần đầu, Chiến dịch giới thiệu | ❌        | tên  |                   | 📌      |

### 8B — Bộ giá trị cố định (Biến thể) ⭐

| Bộ  | Giá trị | Người dùng tự thêm? | Mặc định |
|-----|---------|---------------------|----------|
| Trạng thái ưu đãi của workspace | Đang có · Đã dùng · Hết hạn | Không               | Đang có  |
| Lựa chọn chu kỳ khi thanh toán | 1 tháng ưu đãi · 6 tháng · 12 tháng | Không — kỳ 6 / 12 tháng lấy từ Kỳ thanh toán (`ADM-002`) | 1 tháng ưu đãi (không qua đối tác) · 6 tháng (qua đối tác) |

### 8C — Quan hệ với đối tượng khác

| Đối tượng này liên quan tới | Kiểu quan hệ | Xóa bên kia thì sao? |
|-----------------------------|--------------|----------------------|
| Chương trình ưu đãi lần đầu (`ADM-009`) | Nhiều workspace dùng một chương trình | Chương trình đã có workspace dùng không xoá được |
| Chiến dịch giới thiệu       | Đọc mức giảm lúc tính; 📌 đơn lưu tên chiến dịch và số tiền giảm | Chiến dịch tắt: không còn giảm giá cho đơn mới |
| Đơn thanh toán gói (hiện có) | Thêm các dòng chu kỳ, giảm, Thanh toán lần đầu | —                    |

### 8D — Mô hình dữ liệu kỹ thuật *(tùy chọn)*

N/A — xem Quy ước tài liệu ở đầu đặc tả.


---

## 9. Giao diện lập trình

N/A — xem Quy ước tài liệu ở đầu đặc tả.


---

## 10. UI/UX Notes — Ghi chú giao diện

### 10A — Tổng quan

| Màn / trạng thái | Mã node thiết kế | Thuộc bước |
|------------------|------------------|------------|
| Trang chọn gói, công tắc 1 tháng ưu đãi · 6 · 12 tháng | Figma APP-002 thẻ 2 | Bước 2     |
| Bước 1 — 1 tháng ưu đãi | Figma APP-002 thẻ 4 | Bước 4     |
| Trang chọn gói và bước 1 khi qua đối tác | Figma APP-002 thẻ 2b1, 4a1 | 2b1, 4a1   |
| Dòng Thanh toán lần đầu về 0 | Figma APP-002 thẻ 4b1 | 4b1        |

### 10B — Bảng dữ liệu

N/A — không có bảng.

### 10C — Form / Input

Nút **−** / **+** ở dòng Thanh toán lần đầu: số lượng 0 hoặc 1; ở 0 thì − mờ, ở 1 thì + mờ.

### 10D — Trạng thái & Phản hồi

| Tình huống | Kiểu hiển thị |
|------------|---------------|
| Đổi chu kỳ, bấm − / + | Màn tự đổi; **không toast** |
| Ưu đãi đổi lúc tạo đơn | **Toast** TB-01 |
| Thành công | Như hiện tại; **không thêm toast** |

| Mã  | Kích hoạt tại | Mức độ | Tiêu đề | Mô tả | Nút hành động | Tự tắt | Màn hình sau đó |
|-----|---------------|--------|---------|-------|---------------|--------|-----------------|
| `TB-01` | Ngoại lệ 01   | Cảnh báo | Ưu đãi đã thay đổi | Vui lòng kiểm tra lại tổng thanh toán. | —             | 8 giây | Về bước 1, tổng mới |

### 10E — Quyền & Hiển thị có điều kiện

| Phần tử | Cần quyền | Không có quyền thì |
|---------|-----------|--------------------|
| Công tắc chu kỳ, nút Nâng cấp, nút − / + | Chủ doanh nghiệp của workspace | Như trang chọn gói hiện tại |

### 10H — Điều không được làm ⚠️

* ❌ **Không** cho mua 1 tháng ưu đãi lần thứ hai (Quy tắc 01, Quy tắc 08)
* ❌ **Không** áp % đối tác vào dòng Thanh toán lần đầu (Quy tắc 04)
* ❌ **Không** cho số lượng dòng Thanh toán lần đầu lớn hơn 1 (Quy tắc 04)
* ❌ **Không** thu số tiền khác số trên màn (Quy tắc 09)
* ❌ **Không** đánh dấu ưu đãi đã dùng khi đơn chưa thanh toán (Quy tắc 08)

### 10I — Thông báo đẩy

Không có thông báo đẩy. Mọi phản hồi xảy ra khi chủ doanh nghiệp đang ở trang chọn gói, hộp thoại thanh toán. Nhắc gia hạn khi hết tháng ưu đãi thuộc `APP-003`.


---

## 11. Tiêu chí nghiệm thu

### Không qua đối tác

- [ ] Chương trình Cơ bản 28.000đ, Mở rộng 84.000đ, hạn 14 ngày đang chạy; workspace Miễn phí mở trang chọn gói → dải "… · Còn 14 ngày"; công tắc chọn sẵn "1 tháng ưu đãi"; Cơ bản "28.000đ / 1 tháng", giá gạch 56.000đ
- [ ] Bấm Nâng cấp Cơ bản → Chu kỳ "1 tháng · ưu đãi lần đầu" · Tạm tính 28.000đ · Tổng 28.000đ
- [ ] Đổi sang 6 tháng → "336.000đ / 6 tháng"; bước 1 Tổng 336.000đ, không có dòng ưu đãi; đổi lại 1 tháng ưu đãi → 28.000đ
- [ ] Gói Tùy chỉnh không có giá ưu đãi → không có lựa chọn 1 tháng; câu "Ưu đãi đăng ký lần đầu áp dụng cho gói Cơ bản, Mở rộng."
- [ ] Thanh toán xong 1 tháng ưu đãi → gói Cơ bản dùng 1 tháng; trang chọn gói không còn dải, công tắc chỉ 6 · 12 tháng
- [ ] Huỷ đơn khi chưa trả → mở lại vẫn thấy ưu đãi, số ngày còn lại không reset
- [ ] Mở trang lần đầu ngày 05/01, hạn 14 ngày → từ 19/01 không còn dải, không còn lựa chọn 1 tháng
- [ ] Workspace đã có một đơn gói đã thanh toán (kể cả đơn trước khi có chương trình) → không có dải, công tắc chỉ 6 · 12 tháng, không có lựa chọn 1 tháng ưu đãi (Quy tắc 01)

### Qua đối tác

- [ ] Trang chọn gói, chiến dịch "Giảm 10%": thẻ Cơ bản "302.400đ / 6 tháng", giá gạch 336.000đ, nhãn "−10% giới thiệu"; đổi sang 12 tháng → "604.800đ / 12 tháng", giá gạch 672.000đ (Quy tắc 04)
- [ ] Đăng ký qua link chiến dịch "Giảm 10%" → công tắc chỉ 6 · 12 tháng; bước 1 Cơ bản 6 tháng: 336.000đ · Giảm giá giới thiệu −33.600đ · Thanh toán lần đầu \[− 1 +\] 28.000đ · Tổng 330.400đ
- [ ] Bấm − → dòng "0 · 0đ", Tổng 302.400đ; bấm + → 330.400đ; không bấm + quá 1
- [ ] Dòng Thanh toán lần đầu không bị giảm 10%
- [ ] Thanh toán giữ dòng → tháng ưu đãi dùng trước, kỳ 6 tháng tính sau (hết hạn gói = ngày thanh toán + 7 tháng)
- [ ] Thanh toán đơn 302.400đ (đã bấm −, không mua tháng ưu đãi) → mở lại trang chọn gói: không có nhãn "−10% giới thiệu", không có giá gạch; bước 1 không có dòng Giảm giá giới thiệu, không có dòng Thanh toán lần đầu (Quy tắc 08)
- [ ] Chiến dịch giảm 0% → không có dòng giảm giá giới thiệu; khách được xem như không qua đối tác

### Thông báo

- [ ] TB-01: quản trị viên tắt chương trình lúc khách ở bước 2; bấm Tiếp tục → "Ưu đãi đã thay đổi · Vui lòng kiểm tra lại tổng thanh toán."; về bước 1 với tổng mới; không có đơn

### Phạm vi dữ liệu ⚠️ (thay cho Multi-tenant Isolation)

- [ ] Chủ doanh nghiệp có hai workspace: A đã thanh toán, B chưa → B vẫn có ưu đãi lần đầu
- [ ] Hoa hồng người giới thiệu của đơn 330.400đ tính trên 330.400đ (sau VAT, phí store theo cấu hình chiến dịch)


---

## 12. Ngoài phạm vi

| Nội dung | Thuộc về |
|----------|----------|
| Cấu hình chương trình, giá 1 tháng ưu đãi | `ADM-009` |
| Cấu hình giảm giá, hoa hồng đối tác | Chiến dịch giới thiệu — đã có |
| Kỳ thanh toán 6 / 12 tháng | `ADM-002` |
| Nhắc và gia hạn khi hết tháng ưu đãi, nâng cấp giữa kỳ, về Miễn phí khi không gia hạn | `APP-003` Gia hạn và đổi gói |
| Bước Thông tin khách hàng, mã QR, xác nhận tiền, hoá đơn | Luồng thanh toán hiện tại — không đổi |


---

## 13. Phụ thuộc

| Phụ thuộc | Quan hệ | Trạng thái | Ảnh hưởng |
|-----------|---------|------------|-----------|
| `ADM-009` Ưu đãi đăng ký lần đầu | Trỏ sang | In Review  | Giá 1 tháng ưu đãi, thời gian, hạn dùng |
| `ADM-002` Kỳ thanh toán | Trỏ sang | Chờ dev    | Kỳ 6 / 12 tháng — cần đổi kỳ tạo sẵn |
| `ADM-004` Cấp điểm GOni | Ràng buộc | Chờ dev    | Điểm của tháng ưu đãi (Quy tắc 06) |
| Chiến dịch giới thiệu (Gopany Admin) | Trỏ sang | Có sẵn     | Mức giảm, hoa hồng |
| Hộp thoại Thanh toán 3 bước | Ràng buộc | Có sẵn     | Nơi thêm các dòng |


---

## 14. Câu hỏi chưa giải quyết

| Mã  | Câu hỏi | Ai quyết | Chặn cái gì |
|-----|---------|----------|-------------|
| CH-APP-022 | Mua gộp qua đối tác giữ dòng Thanh toán lần đầu: dùng tháng ưu đãi trước rồi mới tới kỳ 6 tháng (tổng 7 tháng) — đúng không? | thanhnt  | Quy tắc 06  |
| CH-APP-023 | Điểm GOni của tháng ưu đãi = điểm 1 tháng của gói? | thanhnt  | Quy tắc 06, `ADM-004` |
| ⏳ CH-APP-017 | Đơn tạo mã QR gửi kèm ưu đãi lần đầu và chiến dịch giới thiệu; máy chủ tự tính lại tổng | dev      | Không chặn  |


---

## 15. Hiệu năng

| Mục | Yêu cầu |
|-----|---------|
| Người dùng chờ | Công tắc, dòng giảm, nút − / + cập nhật tổng ngay |
| Việc hệ thống tự chạy | Chuyển ưu đãi quá hạn sang Hết hạn |


---

## 16. Triển khai

| Mục | Chi tiết |
|-----|----------|
| Thứ tự phát hành | Cùng `ADM-009`; sau khi `ADM-002` có kỳ 6 tháng, 12 tháng |
| Người dùng / dữ liệu cũ | Workspace Miễn phí chưa từng trả: thấy ưu đãi khi có chương trình chạy; người đã gắn chiến dịch giới thiệu được giảm giá giới thiệu ngay |
| Quay lại bản cũ | Tắt chương trình ở `ADM-009` |
| Báo người dùng | Dải ưu đãi trên trang chọn gói là kênh báo chính |