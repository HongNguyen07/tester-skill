<!-- nguồn: https://docs.gopany.tech/doc/adm-010-thoi-gian-ghi-nhan-link-CO6mRP39IS | id d65d9327-ccde-419d-8ee7-9363a1681664 | updatedAt 2026-12-23T02:07:24.995Z | tải 2026-12-24 -->

> 📄 Nguồn: `ADM - 010 - Thời gian ghi nhận link - thanhnt - 22-12-2026.md` (kho đặc tả Gopany-App, thư mục dac-ta/ADM). Bản trên Outline cập nhật ngày 23/12/2026. Link trong đặc tả gốc trỏ tới mục khác đã chuyển thành chữ thường; tìm theo mã (Quy tắc 01, Ngoại lệ 02, TB-01…) bằng Ctrl/Cmd+F.

> 🎨 **Thiết kế màn hình và sơ đồ luồng:** xem mục **Thiết kế (canvas)** ở cuối trang · bản tương tác: https://claude.ai/artifact/GJZuNZSxGmzoA7gBH18U9c

> 🏷 **ADM-010 - Thời gian ghi nhận link - thanhnt - 22/12/2026**

> Cách đọc (🔴 🟢 🟡, mã bước, Ngoại lệ, Quy tắc, TB): docs/01-CACH-DOC-DAC-TA · Thuật ngữ: docs/02-THUAT-NGU-VIET-TAT · Câu hỏi và câu trả lời gốc: docs/08-CAU-HOI-CHO-DUYET


---

## Lịch sử thay đổi — Changelog

| Ngày | Phiên bản | Người thay đổi | Mục thay đổi | Nội dung | Vị trí |
|------|-----------|----------------|--------------|----------|--------|
| 22-12-2026 | v1.1      | thanhnt        | 1, 3, 5, 6, 7, 10C, 11, 12, 16 | Ô Thời gian ghi nhận link bắt buộc, **không điền sẵn 30** (lượt 4 điểm 2); Xem trước khi ô trống. Tắt chiến dịch: link cũ vẫn ghi vết, không có quyền lợi; tắt và tạm dừng là một, không bật lại được, giữ như hiện có (CH-APP-049, CH-APP-055, CH-APP-060). Ngoại lệ 03 dừng ở chế độ chỉ đọc. Tiêu chí ô số thêm 7.5, 07. Quay lại bản cũ: tắt chiến dịch đang chạy có N dưới 30 | Quy tắc 01 |
| 22-12-2026 | v1.0      | thanhnt        | Tất cả       | Tách phần Gopany Admin từ `APP-004` v1.0 (Luồng phụ 01, Quy tắc 10, Ngoại lệ 06 đến 10, TB-01 đến TB-03) theo yêu cầu thanhnt 22/12/2026; câu trả lời CH-APP-036, CH-APP-039; kiểm chứng admin.gopany.test ngày 22/12/2026 | —      |


---

## Thông tin tài liệu

| Trường | Nội dung |
|--------|----------|
| **Feature ID** | ADM-010  |
| **Tên** | Thời gian ghi nhận link của chiến dịch giới thiệu (referral attribution window) |
| **Module** | Gopany Admin › Tăng trưởng › Chiến dịch giới thiệu › form chiến dịch, nhóm "Nhập mã & ghi nhận" |
| **Owner (BA)** | thanhnt  |
| **Dev assignee** | Chưa giao |
| **Priority** | P1 — đi cùng `APP-004` Ghi nhận link giới thiệu |
| **Sprint** | Chưa xếp |
| **Version** | 1.1      |
| **Status** | Chờ dev  |
| **Last updated** | 22-12-2026 |

> 🟡 **Thiết kế tham chiếu:** form chiến dịch đang chạy trên admin.gopany.test (`Tăng trưởng › Chiến dịch giới thiệu`); hiện trạng ghi ở `Nguồn/2026-12-22 - Kiểm chứng cơ chế giới thiệu hiện tại - thanhnt.md` mục 5. Chưa có bảng Figma.

> 🟡 **Quy ước tài liệu:** đặc tả viết **thuần nghiệp vụ** (CH-CHUNG-003). Mục 8D và mục 9 ghi `N/A` — đây là chủ đích. Ô **Thời gian ghi nhận link** đã có; tài liệu chỉ tả **phần đổi**: giới hạn từ 30–180 thành **0–180** ngày, bỏ điền sẵn 30, câu Xem trước khi ô trống và khi N = 0, các câu báo lỗi. Các ô khác của chiến dịch giữ như hiện tại.


---

## 1. Tổng quan

Mỗi chiến dịch giới thiệu (mặc định hoặc đối tác) có **Thời gian ghi nhận link** (N ngày): khách bấm link rồi tạo xong tài khoản trong N × 24 giờ thì được gắn với người giới thiệu. Cách ghi nhận và gắn viết ở `APP-004`. Tài liệu này tả việc quản trị viên đặt N khi tạo chiến dịch:

* N là số nguyên từ **0 đến 180**, bắt buộc; tạo mới **để trống**, quản trị viên tự nhập.
* **N = 0** nghĩa là không nhớ: chỉ ghi nhận khi khách đăng ký ngay trong lần mở link.
* Chỉ đặt được khi chiến dịch chưa chạy; chiến dịch đang chạy chỉ đọc.
* Đổi N chỉ áp cho lượt bấm sau đó; lượt đã ghi giữ hạn cũ.
* Chiến dịch chỉ tắt được, không bật lại (tắt và tạm dừng là một, như hiện có). Tắt rồi tạo chiến dịch mới: link cũ vẫn ghi vết theo N của chiến dịch cũ, nhưng không có quyền lợi (`APP-004` Quy tắc 15).

**Use Case Description:**

> Là quản trị viên phụ trách tăng trưởng, tôi muốn đặt số ngày ghi nhận link phù hợp cho từng chiến dịch, kể cả 0 ngày, để chiến dịch ngắn hạn không tính người quay lại quá muộn và chiến dịch đối tác được nhớ lâu hơn.

**Người dùng mục tiêu:** quản trị viên Gopany Admin có quyền quản lý Chiến dịch giới thiệu (tạo, sửa); quyền xem Chiến dịch giới thiệu chỉ xem.

**Vị trí trong vòng đời dữ liệu:**

| Thao tác | Nội dung | Ở đâu trong tài liệu |
|----------|----------|----------------------|
| **Thêm** | **Đặt Thời gian ghi nhận link khi tạo chiến dịch** | ⭐ **Luồng chính** — mục 3 |
| Sửa      | Sửa Thời gian ghi nhận link của chiến dịch đã lưu nháp | Luồng phụ 01         |
| Xem      | Xem ô ở chế độ chỉ đọc khi chiến dịch đang chạy | Nhánh 1b ở Toàn cảnh luồng |
| Xoá      | Không có — ô bắt buộc, không xoá được | Quy tắc 01           |


---

## 2. Điều kiện tiên quyết

**Trigger:** Quản trị viên bấm **Tạo chiến dịch mặc định** hoặc **Tạo chiến dịch đối tác** ở Tăng trưởng › Chiến dịch giới thiệu.

**Pre-conditions:**

- [ ] Vai trò quản trị có quyền quản lý Chiến dịch giới thiệu (mục 10E)
- [ ] Chiến dịch chưa chạy (đang tạo, hoặc đã lưu nháp) (Quy tắc 01)

**Post-conditions:**

* Chiến dịch lưu Thời gian ghi nhận link
* Lượt bấm ghi từ lúc chiến dịch chạy có hạn N × 24 giờ (`APP-004` Quy tắc 02)
* Nhật ký hoạt động có dòng thay đổi (Quy tắc 05)


---

## 3. Luồng chính

### Toàn cảnh luồng

**Luồng chính** *(tạo chiến dịch mới, đặt Thời gian ghi nhận link)*


1. Quản trị viên bấm **Tạo chiến dịch mặc định** hoặc **Tạo chiến dịch đối tác**
2. Hệ thống mở form chiến dịch; nhóm "Nhập mã & ghi nhận" có ô **Thời gian ghi nhận link** để trống (Quy tắc 01, Quy tắc 03)
   * Màn hình: ô trống, chữ "ngày" ở cuối ô, ghi chú dưới ô "0–180 ngày"; Xem trước, mục "Gắn mã giới thiệu": "Qua link: chưa đặt thời gian ghi nhận."
3. Quản trị viên nhập số ngày
   * Màn hình: dòng "Qua link" ở Xem trước đổi theo ngay, chưa cần lưu
4. Quản trị viên bấm **Lưu nháp** hoặc **Lưu và bật**
   * Màn hình: nút đang bấm quay tròn; cả hai nút lưu khóa tới khi có kết quả
5. Hệ thống kiểm Thời gian ghi nhận link (Quy tắc 01)
6. Hệ thống lưu chiến dịch, ghi Nhật ký hoạt động (Quy tắc 02, Quy tắc 04, Quy tắc 05)
   * Màn hình: về trang chiến dịch, hiện giá trị đã lưu; **không hiện toast**

**Luồng phụ** *(vẫn thành công)*

* **1a.** Quản trị viên mở một chiến dịch đã lưu nháp, chưa chạy (Luồng phụ 01)
  * Màn hình: form chiến dịch, ô có giá trị đang lưu; Xem trước theo giá trị đó
  * → tiếp tục bước 3
* **1b.** Quản trị viên mở chiến dịch đang chạy (Quy tắc 01)
  * Màn hình: ô khóa; như màn hiện có: "Chế độ chỉ đọc. Không thể chỉnh sửa cấu hình khi chiến dịch đang chạy. Bạn có thể gia hạn ngày kết thúc hoặc tắt chiến dịch."
  * → Use Case dừng lại
* **3a.** Quản trị viên nhập 0 (Quy tắc 03)
  * Màn hình: Xem trước "Qua link: chỉ ghi nhận khi đăng ký ngay trong lần mở link."
  * → tiếp tục bước 4

**Ngoại lệ** *(thất bại, hoặc quay lại sửa)*

* **5a.** Ô trống (Ngoại lệ 01)
  * Màn hình: lỗi tại chỗ "Thời gian ghi nhận link đang trống. Vui lòng nhập số ngày từ 0 đến 180."; giữ dữ liệu đã nhập
  * → quay lại bước 3
* **5b.** Nhỏ hơn 0, lớn hơn 180 hoặc không phải số nguyên (Ngoại lệ 02)
  * Màn hình: lỗi tại chỗ "Thời gian ghi nhận link phải là số nguyên từ 0 đến 180. Vui lòng nhập lại."; giữ dữ liệu đã nhập
  * → quay lại bước 3
* **6a.** Chiến dịch vừa chuyển sang chạy trong lúc đang sửa (Ngoại lệ 03)
  * Màn hình: toast TB-02; không lưu
  * → Use Case dừng lại; tải lại trang thì ô chỉ đọc (nhánh 1b)
* **6b.** Vai trò quản trị vừa bị thu quyền quản lý Chiến dịch giới thiệu (Ngoại lệ 04)
  * Màn hình: toast TB-03; không lưu
  * → Use Case dừng lại
* **6c.** Lỗi kết nối hoặc lỗi hệ thống (Ngoại lệ 05)
  * Màn hình: toast TB-01; form giữ dữ liệu đã nhập
  * → quay lại bước 4

### Sơ đồ luồng

**Tác nhân:**

| Tác nhân | Vai trò |
|----------|---------|
| Quản trị viên | Tạo chiến dịch, nhập Thời gian ghi nhận link, lưu |
| Hệ thống | Gopany Admin: điền sẵn, kiểm, lưu, ghi nhật ký |

**Điểm vào:** nút Tạo chiến dịch. **Điểm ra:** thành công — chiến dịch đã lưu Thời gian ghi nhận link; thất bại — lỗi dưới ô (Ngoại lệ 01, 02) hoặc lưu thất bại (Ngoại lệ 03 đến 05).

 ![Luồng chính — Đặt Thời gian ghi nhận link](/api/attachments.redirect?id=8ff9e220-8e73-4d93-838e-fda2b7365c9b)

> 🗂 BPMN: ADM - 010 - Luồng chính - Đặt Thời gian ghi nhận link - thanhnt - 22-12-2026.drawio · .bpmn


---

## 4. Luồng phụ

### Luồng phụ 01 — Sửa chiến dịch đã lưu nháp

 ![Luồng phụ 01 — Sửa chiến dịch đã lưu nháp](/api/attachments.redirect?id=e488e191-8517-4c85-8b4e-fc32ad31a479)

> 🗂 BPMN: ADM - 010 - Luồng phụ 01 - Sửa chiến dịch đã lưu nháp - thanhnt - 22-12-2026.drawio · .bpmn

* **Điểm vào:** mở một chiến dịch đã lưu nháp ở danh sách Chiến dịch giới thiệu. **Điểm ra:** như luồng chính từ bước 3.
* Diễn tiến: nhánh **1a** ở Toàn cảnh luồng.
* Chiến dịch đang chạy không vào được luồng này (nhánh **1b**). Hai người cùng sửa một chiến dịch nháp: người lưu sau ghi đè, như màn hiện có.


---

## 5. Luồng ngoại lệ

| Code | Tại bước | Trigger (Điều kiện kích hoạt) | UI Response (Phản hồi giao diện) | Notification (Thông báo bên ngoài) | Recovery (Hướng xử lý) | Kết cục |
|------|----------|-------------------------------|----------------------------------|------------------------------------|------------------------|---------|
| Ngoại lệ 01 | 5a       | Ô Thời gian ghi nhận link trống | Lỗi tại chỗ: "Thời gian ghi nhận link đang trống. Vui lòng nhập số ngày từ 0 đến 180." | —                                  | Nhập số ngày           | Quay lại bước 3 |
| Ngoại lệ 02 | 5b       | Nhỏ hơn 0, lớn hơn 180 hoặc không phải số nguyên (Quy tắc 01) | Lỗi tại chỗ: "Thời gian ghi nhận link phải là số nguyên từ 0 đến 180. Vui lòng nhập lại." | —                                  | Nhập lại               | Quay lại bước 3 |
| Ngoại lệ 03 | 6a       | Chiến dịch vừa chuyển sang chạy trong lúc đang sửa | Toast TB-02                      | —                                  | Tải lại trang          | Không lưu; tải lại thì form ở chế độ chỉ đọc (nhánh 1b) |
| Ngoại lệ 04 | 6b       | Vai trò quản trị vừa bị thu quyền quản lý Chiến dịch giới thiệu | Toast TB-03                      | Ghi nhật ký truy cập bị từ chối    | Liên hệ người quản lý tài khoản quản trị | Dừng, không lưu |
| Ngoại lệ 05 | 6c       | Lỗi kết nối hoặc lỗi hệ thống khi lưu | Toast TB-01; form giữ dữ liệu    | Ghi nhật ký lỗi hệ thống           | Bấm lưu lại            | Quay lại bước 4 |


---

## 6. Quy tắc nghiệp vụ

| Code | Rule (Quy tắc) | Lý do |
|------|----------------|-------|
| Quy tắc 01 | **Thời gian ghi nhận link** của chiến dịch: bắt buộc, số nguyên từ **0 đến 180** ngày; tạo mới **để trống**, không điền sẵn. Chỉ đặt khi tạo hoặc sửa chiến dịch chưa chạy; chiến dịch đang chạy chỉ đọc, chỉ gia hạn ngày kết thúc hoặc tắt (tắt là không bật lại được) | thanhnt chốt 22/12/2026 (CH-APP-036, lượt 4 điểm 2, 13; CH-APP-055); chế độ chỉ đọc theo Gopany Admin hiện có |
| Quy tắc 02 | Lưu N mới **chỉ áp cho lượt bấm sau đó**; lượt đã ghi giữ hạn theo N lúc bấm. Tắt chiến dịch rồi tạo chiến dịch mới: lượt bấm của chiến dịch cũ giữ hạn cũ, khách đăng ký trong hạn vẫn được gắn để theo dõi nhưng không có quyền lợi. Link cũ bấm sau khi chiến dịch tắt vẫn ghi theo N của chiến dịch đó. Cách tính hạn, quyền lợi ở `APP-004` Quy tắc 02, 03, 15 | thanhnt chốt 22/12/2026 (CH-APP-039, CH-APP-049, CH-APP-059) |
| Quy tắc 03 | Câu Xem trước, mục "Gắn mã giới thiệu", đổi theo số trong ô: ô trống — "Qua link: chưa đặt thời gian ghi nhận."; N từ 1 — "Qua link: ghi nhận nếu đăng ký trong ‹N› ngày sau khi bấm link."; N = 0 — "Qua link: chỉ ghi nhận khi đăng ký ngay trong lần mở link." | N = 0 là không nhớ (CH-APP-036); câu cho N ≥ 1 giữ như màn hiện có |
| Quy tắc 04 | Lưu thành công **không hiện toast**; trang chiến dịch hiện giá trị mới | CH-CHUNG-001 |
| Quy tắc 05 | Tạo, sửa chiến dịch ghi **Nhật ký hoạt động**: hành động, người thực hiện, thời gian, chiến dịch, bảng Thay đổi có dòng **Thời gian ghi nhận link** · Trước · Sau | docs/01 mục 8 — quy ước chung (CH-ADM-008) |


---

## 7. Trạng thái

Không có trạng thái mới. Ô theo trạng thái chiến dịch hiện có: chiến dịch **chưa chạy** (đang tạo, nháp) thì nhập được; **đang chạy** thì chỉ đọc; **đã tắt** hoặc hết hạn thì chỉ đọc, không bật lại được. Chiến dịch tắt hoặc hết hạn: link cũ vẫn ghi lượt bấm để theo dõi, tài khoản gắn sau đó không có quyền lợi (`APP-004` Quy tắc 01, 15).


---

## 8. Dữ liệu — Trường & Biến thể

### 8A — Trường nghiệp vụ

| Trường | Bắt buộc | Kiểu | Quy tắc nghiệp vụ | Ghi chú |
|--------|----------|------|-------------------|---------|
| Chiến dịch — Thời gian ghi nhận link | ✅        | số ngày, nguyên 0–180, không có mặc định | Quy tắc 01        | Ô đã có; đổi giới hạn dưới từ 30 xuống 0; bỏ điền sẵn 30 |

### 8B — Bộ giá trị cố định (Biến thể) ⭐

N/A — không có bộ giá trị mới.

### 8C — Quan hệ với đối tượng khác

| Đối tượng này liên quan tới | Kiểu quan hệ | Xóa bên kia thì sao? |
|-----------------------------|--------------|----------------------|
| Lượt bấm link giới thiệu (`APP-004`) | Lượt bấm 📌 lưu hạn theo N của chiến dịch lúc bấm | Đổi N không đổi lượt đã ghi (Quy tắc 02) |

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
| Form chiến dịch, nhóm "Nhập mã & ghi nhận" và Xem trước | Màn hiện có, admin.gopany.test | Bước 2, 3  |
| Chiến dịch đang chạy, chế độ chỉ đọc | Màn hiện có      | 1b         |

### 10B — Bảng dữ liệu

N/A — không có bảng mới; danh sách Chiến dịch giới thiệu giữ như hiện có.

### 10C — Form / Input

| Ô   | Nhãn | Bắt buộc | Mặc định khi Thêm | Khi Sửa | Ghi chú dưới ô | Kiểm khi |
|-----|------|----------|-------------------|---------|----------------|----------|
| Thời gian ghi nhận link | Thời gian ghi nhận link | Có       | Trống             | Giá trị đang lưu; chiến dịch đang chạy thì chỉ đọc | "0–180 ngày" (thay "30–180 ngày") | Khi bấm **Lưu nháp**, **Lưu và bật** |

* Ô số, chữ "ngày" ở cuối ô. Mô tả dưới nhãn giữ như hiện có: "Người dùng bấm link giới thiệu rồi đăng ký trong số ngày này thì được gắn với người giới thiệu."
* Câu Xem trước theo Quy tắc 03.

### 10D — Trạng thái & Phản hồi

| Tình huống | Kiểu hiển thị |
|------------|---------------|
| Đổi số trong ô | Xem trước đổi ngay; **không toast** |
| Lưu thành công | Trang chiến dịch hiện giá trị mới; **không toast** |
| Ô sai      | **Lỗi tại chỗ** dưới ô (Ngoại lệ 01, 02) |
| Lưu thất bại không gắn ô | **Toast** mức Lỗi |

| Mã  | Kích hoạt tại | Mức độ | Tiêu đề | Mô tả | Nút hành động | Tự tắt | Màn hình sau đó |
|-----|---------------|--------|---------|-------|---------------|--------|-----------------|
| `TB-01` | Ngoại lệ 05   | Lỗi    | Không lưu được chiến dịch | Lưu chiến dịch thất bại do lỗi kết nối. Vui lòng kiểm tra mạng rồi bấm lưu lại. | —             | 8 giây | Form giữ dữ liệu |
| `TB-02` | Ngoại lệ 03   | Lỗi    | Không sửa được chiến dịch | Chiến dịch đã bắt đầu chạy nên không sửa được cấu hình. Vui lòng tải lại trang. | —             | 8 giây | Form, không lưu |
| `TB-03` | Ngoại lệ 04   | Lỗi    | Không thực hiện được thao tác | Tài khoản không còn quyền sửa chiến dịch. Vui lòng liên hệ người quản lý tài khoản quản trị. | —             | 8 giây | Form, không lưu |

### 10E — Quyền & Hiển thị có điều kiện

| Phần tử | Cần quyền | Không có quyền thì |
|---------|-----------|--------------------|
| Mục **Chiến dịch giới thiệu**, xem ô Thời gian ghi nhận link | Vai trò quản trị có quyền xem Chiến dịch giới thiệu | Ẩn mục menu; mở thẳng đường dẫn thì bị từ chối, ghi nhật ký |
| Nút **Tạo chiến dịch mặc định**, **Tạo chiến dịch đối tác**, **Lưu nháp**, **Lưu và bật**; nhập ô Thời gian ghi nhận link | Vai trò quản trị có quyền quản lý Chiến dịch giới thiệu | Ẩn nút; ô chỉ đọc  |

Hai quyền trên **đã có** ở Quản trị admin › Vai trò quản trị; tài liệu không thêm quyền mới. Hệ thống kiểm quyền ở mọi lần lưu (docs/01 mục 8).

### 10H — Điều không được làm ⚠️

* ❌ **Không** cho lưu ô trống, số âm, số lớn hơn 180 hoặc số lẻ (Quy tắc 01)
* ❌ **Không** cho sửa N khi chiến dịch đang chạy (Quy tắc 01)
* ❌ **Không** đổi hạn của lượt bấm đã ghi khi lưu N mới (Quy tắc 02)

### 10I — Thông báo đẩy

Không có thông báo đẩy. Mọi phản hồi xảy ra trên form chiến dịch.


---

## 11. Tiêu chí nghiệm thu

### Đặt Thời gian ghi nhận link

- [ ] Mở form tạo chiến dịch mặc định hoặc đối tác → ô trống, ghi chú "0–180 ngày", không còn "30–180 ngày"; Xem trước "Qua link: chưa đặt thời gian ghi nhận." (Quy tắc 01, Quy tắc 03)
- [ ] Nhập 0, 7, 180 rồi bấm **Lưu nháp** → lưu được, không toast
- [ ] Mở form tạo mới, không nhập ô, bấm **Lưu nháp** → "Thời gian ghi nhận link đang trống. Vui lòng nhập số ngày từ 0 đến 180."
- [ ] Nhập -1, 181, 7,5 hoặc 7.5 rồi bấm lưu → "Thời gian ghi nhận link phải là số nguyên từ 0 đến 180. Vui lòng nhập lại."
- [ ] Nhập 0 → Xem trước "Qua link: chỉ ghi nhận khi đăng ký ngay trong lần mở link."; nhập 14 → "Qua link: ghi nhận nếu đăng ký trong 14 ngày sau khi bấm link." (Quy tắc 03)
- [ ] Nhập 07 rồi bấm **Lưu nháp** → lưu thành 7
- [ ] Mở chiến dịch nháp đã lưu 45 → ô hiện 45, sửa được
- [ ] Mở chiến dịch đang chạy → ô chỉ đọc, không có nút lưu
- [ ] Chiến dịch mặc định N = 30 có lượt bấm còn hạn; tắt, tạo chiến dịch mặc định mới N = 7 → lượt cũ vẫn hết hạn sau 30 ngày; khách đăng ký trong hạn được gắn để theo dõi, không có quyền lợi (Quy tắc 02)
- [ ] Mở chiến dịch đã tắt → ô chỉ đọc, không có nút bật lại (Quy tắc 01)

### Thông báo

- [ ] TB-01: mất mạng lúc bấm lưu → "Không lưu được chiến dịch"; form giữ dữ liệu
- [ ] TB-02: chiến dịch chuyển sang chạy lúc đang sửa, bấm lưu → "Không sửa được chiến dịch"; không lưu
- [ ] TB-03: vai trò bị thu quyền quản lý lúc form đang mở, bấm **Lưu nháp** → "Không thực hiện được thao tác"; chiến dịch giữ nguyên

### Phân quyền (Authorization)

- [ ] Vai trò quản trị chỉ có quyền xem → thấy ô chỉ đọc, không có nút tạo, nút lưu
- [ ] Vai trò quản trị không có quyền quản lý gửi thẳng yêu cầu tạo, sửa chiến dịch → bị từ chối, có dòng nhật ký

### Nhật ký hoạt động

- [ ] Sửa Thời gian ghi nhận link của chiến dịch nháp từ 30 thành 14 → Nhật ký hoạt động có dòng Sửa chiến dịch, bảng Thay đổi "Thời gian ghi nhận link · 30 · 14" (Quy tắc 05)


---

## 12. Ngoài phạm vi

| Nội dung | Thuộc về |
|----------|----------|
| Ghi lượt bấm, nhớ trên trình duyệt, gắn người giới thiệu; thẻ Chờ đăng ký, hạn chiến dịch ở Giới thiệu bạn bè | `APP-004` |
| Các ô khác của chiến dịch (nhập mã tay, điều kiện hợp lệ, thưởng, hoa hồng, ưu đãi) | Chiến dịch giới thiệu — không đổi |
| Gia hạn ngày kết thúc, tắt chiến dịch đang chạy | Chiến dịch giới thiệu — không đổi |
| Tạm dừng, bật lại chiến dịch | Không làm — tắt và tạm dừng là một, không bật lại được (CH-APP-055, CH-APP-060) |


---

## 13. Phụ thuộc

| Phụ thuộc | Quan hệ | Trạng thái | Ảnh hưởng |
|-----------|---------|------------|-----------|
| `APP-004` Ghi nhận link giới thiệu | Bị phụ thuộc | Draft      | Dùng N để tính hạn lượt bấm |
| Chiến dịch giới thiệu (Gopany Admin) | Ràng buộc | Có sẵn     | Form, trạng thái, chế độ chỉ đọc |
| Vai trò quản trị (Gopany Admin) | Trỏ sang | Có sẵn     | Quyền xem, quản lý Chiến dịch giới thiệu |


---

## 14. Câu hỏi chưa giải quyết

| Mã  | Câu hỏi | Ai quyết | Chặn cái gì |
|-----|---------|----------|-------------|
| ⏳ CH-APP-045 | Lưu Thời gian ghi nhận link 0–180 khi tạo, sửa chiến dịch và câu báo khi trống hoặc ngoài khoảng (cùng các câu cổng của `APP-004`) | dev      | Không chặn  |
| ⏳ CH-CHUNG-002 | Mã lỗi chung khi dữ liệu sai, không có quyền | dev      | Không chặn  |

Phiếu hỏi dev: `Nguồn/2026-12-22 - Phiếu hỏi dev - APP-004.md` (dùng chung cho `APP-004` và `ADM-010`).


---

## 15. Hiệu năng

| Mục | Yêu cầu |
|-----|---------|
| Người dùng chờ | Đổi số trong ô thì Xem trước đổi ngay; lưu theo tốc độ form chiến dịch hiện có |
| Việc hệ thống tự chạy | Không có |


---

## 16. Triển khai

| Mục | Chi tiết |
|-----|----------|
| Thứ tự phát hành | Cùng bản sửa của `APP-004` |
| Người dùng / dữ liệu cũ | Chiến dịch đang có giữ N đã đặt (CD-01: 30 ngày, CB-DD01: 90 ngày — nằm trong 0–180); không cần chuyển dữ liệu. Bỏ điền sẵn chỉ áp cho chiến dịch tạo mới |
| Quay lại bản cũ | Đưa giới hạn về 30–180. Chiến dịch nháp có N dưới 30: quản trị viên sửa lại trước. Chiến dịch đang chạy có N dưới 30 thì chỉ đọc, không sửa được: tắt trước khi quay lại, rồi tạo chiến dịch mới N từ 30 (lượt 4 điểm 13) |
| Báo người dùng | Không cần — chỉ đổi giới hạn ô nội bộ |


---

## Thiết kế (canvas)

Bản tương tác (bấm, nhập thử, xem từng trường hợp): https://claude.ai/artifact/GJZuNZSxGmzoA7gBH18U9c

Dựng bằng Gopany Design System, bố cục theo màn admin.gopany.test › Tăng trưởng › Chiến dịch giới thiệu. Mỗi màn ứng với một bước hoặc nhánh của Luồng chính (mã bước ghi trong ngoặc).

### Sơ đồ luồng và các trường hợp

 ![Sơ đồ · ADM-010 Thời gian ghi nhận link](/api/attachments.redirect?id=f665d9d3-e4d9-4b6d-9c02-adf8b02679ff)

### Màn hình theo từng trường hợp

**AD-01 · Tạo chiến dịch: ô để trống, Xem trước chưa đặt (bước 2)**

 ![AD-01 · Tạo chiến dịch: ô để trống, Xem trước chưa đặt (bước 2)](/api/attachments.redirect?id=4fde48a1-3890-4a93-b8fa-afb2701042a0)

**AD-02 · Nhập 30: Xem trước đổi ngay (bước 3)**

 ![AD-02 · Nhập 30: Xem trước đổi ngay (bước 3)](/api/attachments.redirect?id=ae861b86-1ff4-4a4b-b6d5-4a5eea9aa19c)

**AD-03 · Nhập 0: chỉ ghi nhận trong lần mở link (3a)**

 ![AD-03 · Nhập 0: chỉ ghi nhận trong lần mở link (3a)](/api/attachments.redirect?id=6023b036-9a96-4e17-b73c-64725e182d9b)

**AD-04 · Bấm lưu khi ô trống: Ngoại lệ 01 (5a)**

 ![AD-04 · Bấm lưu khi ô trống: Ngoại lệ 01 (5a)](/api/attachments.redirect?id=61e8c5f8-7584-48cb-a8e0-171dd2f7e99f)

**AD-05 · Nhập 181: Ngoại lệ 02 (5b)**

 ![AD-05 · Nhập 181: Ngoại lệ 02 (5b)](/api/attachments.redirect?id=11f553a5-81a0-4a93-b5d0-4081c75a1c11)

**AD-06 · Đang lưu: nút quay tròn, các nút khóa (bước 4)**

 ![AD-06 · Đang lưu: nút quay tròn, các nút khóa (bước 4)](/api/attachments.redirect?id=1da93b10-5820-4e7c-a0d7-2c0cf17d8d1a)

**AD-07 · Lưu thất bại: toast TB-01, form giữ dữ liệu (6c)**

 ![AD-07 · Lưu thất bại: toast TB-01, form giữ dữ liệu (6c)](/api/attachments.redirect?id=00308c2c-354c-422e-ae18-e2f589f0341b)

**AD-08 · Chiến dịch đang chạy: chỉ đọc (1b)**

 ![AD-08 · Chiến dịch đang chạy: chỉ đọc (1b)](/api/attachments.redirect?id=a8d4643b-2c96-4627-be8b-d9fdcdf320ea)

**AD-09 · Chiến dịch đã tắt: chỉ đọc, không bật lại (1b)**

 ![AD-09 · Chiến dịch đã tắt: chỉ đọc, không bật lại (1b)](/api/attachments.redirect?id=cb7f816a-3c69-4b60-b526-bc55a6f1c1d8)

**AD-10 · Ba toast lỗi TB-01, TB-02, TB-03**

 ![AD-10 · Ba toast lỗi TB-01, TB-02, TB-03](/api/attachments.redirect?id=8b5c6f2c-1246-499b-93eb-f1577d23f8b0)