<!-- nguồn: https://docs.gopany.tech/doc/app-004-ghi-nhan-link-gioi-thieu-UMJ6SZph0g | id 45c2de3d-61f0-459d-ae8b-e52de7f62b21 | updatedAt 2026-12-23T08:42:30.499Z | tải 2026-12-24 -->

> 📄 Nguồn: `APP - 004 - Ghi nhận link giới thiệu - thanhnt - 22-12-2026.md` (kho đặc tả Gopany-App, thư mục dac-ta/APP). Bản trên Outline cập nhật ngày 23/12/2026. Link trong đặc tả gốc trỏ tới mục khác đã chuyển thành chữ thường; tìm theo mã (Quy tắc 01, Ngoại lệ 02, TB-01…) bằng Ctrl/Cmd+F.

> 🎨 **Thiết kế màn hình và sơ đồ luồng:** xem mục **Thiết kế (canvas)** ở cuối trang · bản tương tác: https://claude.ai/artifact/GJZuNZSxGmzoA7gBH18U9c · phần admin: ADM-010 Thời gian ghi nhận link.

> 🏷 **APP-004 - Ghi nhận link giới thiệu - thanhnt - 22/12/2026**

> Cách đọc (🔴 🟢 🟡, mã bước, Ngoại lệ, Quy tắc, TB): docs/01-CACH-DOC-DAC-TA · Thuật ngữ: docs/02-THUAT-NGU-VIET-TAT · Câu hỏi và câu trả lời gốc: docs/08-CAU-HOI-CHO-DUYET


---

## Lịch sử thay đổi — Changelog

| Ngày | Phiên bản | Người thay đổi | Mục thay đổi | Nội dung | Vị trí |
|------|-----------|----------------|--------------|----------|--------|
| 22-12-2026 | v1.2      | thanhnt        | Tất cả       | Tách **ghi vết** khỏi **quyền lợi** (CH-APP-049): chiến dịch tắt, hết hạn vẫn ghi lượt bấm và gắn người giới thiệu để theo dõi, chỉ không có quyền lợi (Quy tắc 06, 15; CH-APP-053, CH-APP-059). Quay lại không qua link thì không banner, ô mã trống, vết vẫn giữ; khách tự nhập mã khác thì tính cho mã tự nhập (Quy tắc 04, 08; CH-APP-050, CH-APP-051). N = 0 giữ lượt bấm trong lần mở từ link, kể cả khi đi Google, Apple, lấy mã xác thực (Quy tắc 04, 06). Thêm nguồn đăng ký Qua link · Quay lại sau · Nhập mã (Quy tắc 16; CH-APP-052), bỏ qua máy tự động (Quy tắc 17), không ghi được lượt bấm (Quy tắc 18). Người giới thiệu bị khóa: không ghi gì (CH-APP-054). "Đã kết thúc dd/mm/yyyy" ở Giới thiệu bạn bè (CH-APP-057). Câu trả lời rà soát lượt 4, 5 | Quy tắc 06 |
| 22-12-2026 | v1.1      | thanhnt        | 1, 2, 4, 5, 6, 10, 11, 13, 16 | Tách phần Gopany Admin (đặt Thời gian ghi nhận link) sang `ADM-010`: Luồng phụ 01, Quy tắc 10, Ngoại lệ 06 đến 10, TB-01 đến TB-03 trỏ sang `ADM-010` | Luồng phụ 01 |
| 22-12-2026 | v1.0      | thanhnt        | Tất cả       | Tạo bản nháp từ yêu cầu điều chỉnh cơ chế giới thiệu của thanhnt, câu trả lời CH-APP-035 đến CH-APP-043, kiểm chứng app-dev.gopany.site và admin.gopany.test ngày 22/12/2026 | —      |


---

## Thông tin tài liệu

| Trường | Nội dung |
|--------|----------|
| **Feature ID** | APP-004  |
| **Tên** | Ghi nhận link giới thiệu (referral link tracking & attribution) |
| **Module** | Ứng dụng Gopany › trang đăng ký, Giới thiệu bạn bè (phần admin ở `ADM-010`) |
| **Owner (BA)** | thanhnt  |
| **Dev assignee** | Chưa giao |
| **Priority** | P1 — cơ chế đang chạy sai, người giới thiệu mất công |
| **Sprint** | Chưa xếp |
| **Version** | 1.2      |
| **Status** | Chờ dev  |
| **Last updated** | 22-12-2026 |

> 🟡 **Thiết kế tham chiếu:** màn đang chạy trên app-dev.gopany.site (trang đăng ký, Giới thiệu bạn bè); phần admin ở `ADM-010`; hiện trạng ghi ở `Nguồn/2026-12-22 - Kiểm chứng cơ chế giới thiệu hiện tại - thanhnt.md`. Chưa có bảng Figma.

> 🟡 **Quy ước tài liệu:** đặc tả viết **thuần nghiệp vụ** (CH-CHUNG-003). Mục 8D và mục 9 ghi `N/A` — đây là chủ đích. Tài liệu là **chuẩn để dev đối chiếu và sửa** cơ chế đang chạy (CH-APP-043): link, trang đăng ký đã có; phần mới là cách nhớ và gắn đúng hạn, tách ghi vết khỏi quyền lợi, nguồn đăng ký, thẻ Chờ đăng ký và hạn chiến dịch. N đặt ở Gopany Admin, viết ở `ADM-010`.


---

## 1. Tổng quan

Người dùng Gopany giới thiệu bạn bè bằng link giới thiệu hoặc mã giới thiệu. Nhiều người bấm link, xem rồi rời đi, vài ngày sau mới tự quay lại đăng ký, không qua link nữa. Hiện nay những người này không được gắn với người giới thiệu.

Tài liệu tách hai việc:

* **Ghi vết** (giống theo dõi UTM): hệ thống nhớ lượt bấm trên trình duyệt trong **Thời gian ghi nhận link** (N ngày) và gắn tài khoản mới với người giới thiệu nếu tạo xong trước hạn. Ghi vết chạy cả khi chiến dịch đã tắt hoặc hết hạn, để biết bao nhiêu người bấm link, bao nhiêu người đăng ký ngay qua link, bao nhiêu người bấm link rồi quay lại đăng ký sau.
* **Quyền lợi** (hoa hồng, thưởng lượt reset Goni, giảm giá giới thiệu): chỉ có khi lúc tạo xong tài khoản, chiến dịch của lượt bấm còn chạy và người giới thiệu còn thuộc chiến dịch đó.

Sau thay đổi:

* Khách mở link thì trang đăng ký có banner người mời và ô mã tự điền, khóa. Khách quay lại không qua link thì trang đăng ký không banner, ô mã trống, nhưng lượt bấm vẫn được dùng để gắn.
* N do quản trị viên đặt ở từng chiến dịch, từ 0 đến 180 ngày — xem `ADM-010`.
* Người giới thiệu thấy **Chờ đăng ký**, Đã đăng ký chia theo nguồn (**Qua link · Quay lại sau · Nhập mã**) và hạn chiến dịch ở Giới thiệu bạn bè.

Cách tính hoa hồng, thưởng lượt reset Goni, điều kiện bạn được mời hợp lệ và giảm giá giới thiệu giữ nguyên; chúng chỉ áp cho tài khoản được gắn **có quyền lợi** theo tài liệu này.

**Use Case Description:**

> Là người giới thiệu, tôi muốn người đã bấm link của tôi vẫn được tính cho tôi khi họ quay lại đăng ký sau vài ngày, miễn là còn trong thời gian ghi nhận, và tôi thấy được bao nhiêu người đang chờ đăng ký, bao nhiêu người đăng ký ngay hay quay lại sau.

**Người dùng mục tiêu:**

| Tác nhân | Là ai |
|----------|-------|
| Khách hàng tiềm năng | Người chưa có tài khoản Gopany, bấm link giới thiệu |
| Người giới thiệu | Người dùng Gopany đã có tài khoản và mã giới thiệu |

**Vị trí trong vòng đời dữ liệu:**

| Thao tác | Nội dung | Ở đâu trong tài liệu |
|----------|----------|----------------------|
| **Thêm** | **Ghi lượt bấm, nhớ trên trình duyệt, gắn người giới thiệu khi tạo xong tài khoản** | ⭐ **Luồng chính** — mục 3 |
| Sửa      | Không có ở tài liệu này — đặt N ở `ADM-010` | Luồng phụ 01         |
| Xem      | Người giới thiệu xem hạn chiến dịch, Lượt mở link, Chờ đăng ký, Đã đăng ký theo nguồn | Luồng phụ 02         |
| Xoá      | Không có — lượt bấm hết hiệu lực tự động, không xoá tay | mục 7                |


---

## 2. Điều kiện tiên quyết

**Trigger:** Khách hàng tiềm năng mở link giới thiệu của một người dùng Gopany.

**Pre-conditions:**

- [ ] Mã trong link đúng và người giới thiệu không bị khóa (Quy tắc 07); không thì trang đăng ký mở với ô mã trống (Ngoại lệ 01)
- [ ] Trình duyệt chưa đăng nhập Gopany; đã đăng nhập thì vào thẳng ứng dụng (Quy tắc 09)
- [ ] Trình duyệt cho phép trang lưu dữ liệu; không cho thì chỉ gắn được khi đăng ký ngay trong lần mở link

* Chiến dịch **không** phải điều kiện để ghi lượt bấm: chiến dịch đã tắt, hết hạn vẫn ghi để theo dõi (Quy tắc 03, Quy tắc 15)

**Post-conditions:**

* Lượt bấm được ghi với hạn N × 24 giờ; Lượt mở link của người giới thiệu cộng 1
* Tài khoản tạo xong trong hạn được gắn người giới thiệu, chiến dịch và nguồn đăng ký; lượt bấm chuyển **Đã gắn**
* Tài khoản được gắn **có quyền lợi** khi chiến dịch còn chạy (Quy tắc 15); hoa hồng, thưởng lượt reset Goni, giảm giá giới thiệu (`APP-002`) chỉ đọc tài khoản có quyền lợi


---

## 3. Luồng chính

### Toàn cảnh luồng

**Luồng chính** *(khách bấm link, rời đi, quay lại đăng ký trong hạn — nguồn Quay lại sau)*


1. Khách hàng tiềm năng mở link giới thiệu (dạng `app.gopany.com/r/LINH24`) trên trình duyệt chưa đăng nhập Gopany
2. Hệ thống kiểm mã và người giới thiệu; xác định chiến dịch áp cho người giới thiệu; ghi lượt bấm, tính hạn; cộng Lượt mở link; nhớ lượt bấm trên trình duyệt; mở trang đăng ký (Quy tắc 01, Quy tắc 02, Quy tắc 03, Quy tắc 04, Quy tắc 11, Quy tắc 17)
   * Màn hình: trang đăng ký; banner bên trái "Trần Thu Linh mời bạn dùng Gopany ERP" · "Công ty TNHH Minh An · Mã LINH24"; ô **Mã giới thiệu** điền sẵn LINH24, khóa, dấu tích xanh, ghi chú "Tự điền từ link giới thiệu"
3. Khách hàng tiềm năng xem rồi rời trang, chưa đăng ký
4. Trong hạn, khách hàng tiềm năng tự mở lại trang đăng ký, không qua link
5. Hệ thống đọc lượt bấm còn hạn trên trình duyệt và giữ để gắn khi tạo xong tài khoản (Quy tắc 04, Quy tắc 08)
   * Màn hình: trang đăng ký **không banner**; ô Mã giới thiệu **trống**, gõ được
6. Khách hàng tiềm năng không nhập mã; nhập số điện thoại hoặc email, bấm **Gửi mã xác thực** rồi nhập mã; hoặc bấm **Đăng nhập bằng Google**, **Đăng nhập bằng Apple**
   * Màn hình: theo luồng đăng ký hiện có, không đổi
7. Hệ thống tạo xong tài khoản (khách bấm đăng ký và xác thực xong); kiểm điều kiện gắn; gắn người giới thiệu, chiến dịch, nguồn **Quay lại sau**; xét quyền lợi; lượt bấm chuyển **Đã gắn** (Quy tắc 06, Quy tắc 15, Quy tắc 16)
8. Hệ thống đưa khách vào ứng dụng (Quy tắc 12, Quy tắc 14)
   * Màn hình: ứng dụng Gopany; **không hiện toast**. Ở Giới thiệu bạn bè của người giới thiệu: Đã đăng ký cộng 1 (Quay lại sau cộng 1), Chờ đăng ký trừ 1

**Luồng phụ** *(vẫn thành công)*

* **1a.** Trình duyệt đang đăng nhập Gopany (Quy tắc 09)
  * Màn hình: vào thẳng ứng dụng; không ghi lượt bấm, Lượt mở link không đổi
  * → Use Case dừng lại
* **2a.** Trình duyệt đang giữ lượt bấm của link khác, hoặc của chính link này (Quy tắc 05)
  * **2a1.** Hệ thống ghi lượt bấm mới, thay lượt cũ; hạn tính lại từ lần bấm mới; lượt cũ chuyển **Bị thay thế**; Chờ đăng ký của người cũ trừ 1, của người mới cộng 1 (cùng người thì không đổi)
    * Màn hình: banner, ô mã theo người giới thiệu của link vừa bấm
  * → tiếp tục bước 3
* **2b.** Chiến dịch áp cho người giới thiệu đã tắt hoặc hết hạn (khách bấm link cũ) (Quy tắc 03, Quy tắc 15)
  * Màn hình: như bước 2 — banner, ô mã tự điền, khóa; không có câu ưu đãi. Lượt bấm vẫn ghi để theo dõi, N theo chiến dịch đó
  * → tiếp tục bước 3; tài khoản tạo xong trong hạn được gắn **không có quyền lợi** (7a)
* **3a.** Khách đăng ký ngay, không rời trang (kể cả khi đi Google, Apple hoặc lấy mã xác thực rồi quay về) (Quy tắc 04, Quy tắc 16)
  * Màn hình: ô mã vẫn tự điền, khóa
  * → tiếp tục bước 6; ở bước 7 nguồn là **Qua link**
* **5a.** Khách tự nhập mã của người khác (mã B) vào ô trống (Quy tắc 08)
  * Màn hình: ô mã kiểm như hiện có
  * → tiếp tục bước 6; ở bước 7 hệ thống gắn theo mã B, nguồn **Nhập mã**; lượt bấm đang giữ chuyển **Bị thay thế**, Chờ đăng ký của người cũ trừ 1
* **6a.** Ô mã trống, trình duyệt không giữ lượt bấm còn hạn (sau Ngoại lệ 01, Ngoại lệ 03); khách tự nhập mã (Quy tắc 08)
  * Màn hình: ô mã gõ được, kiểm như hiện có; mã tự nhập không có lượt bấm nên không áp N
  * → tiếp tục bước 6; nguồn **Nhập mã**
* **7a.** Đủ điều kiện gắn nhưng không đủ điều kiện quyền lợi: chiến dịch của lượt bấm đã tắt, hết hạn, hoặc người giới thiệu không còn thuộc chiến dịch đó (Quy tắc 15)
  * Màn hình: như bước 8, **không báo gì**; tài khoản gắn người giới thiệu để theo dõi, không có quyền lợi; không có giảm giá giới thiệu ở `APP-002`
  * → tiếp tục bước 8

**Ngoại lệ** *(không gắn được người giới thiệu, hoặc dừng)*

* **2c.** Mã sai, hoặc người giới thiệu bị khóa (Ngoại lệ 01, Quy tắc 07)
  * Màn hình: trang đăng ký không có banner; ô mã trống, gõ được; không ghi lượt bấm; **không báo lỗi**. Trình duyệt đang giữ lượt bấm còn hạn thì giữ nguyên
  * → tiếp tục bước 6
* **2d.** Hệ thống không ghi được lượt bấm (Ngoại lệ 02, Quy tắc 18)
  * Màn hình: vẫn mở trang đăng ký có banner và ô mã cho lần mở này
  * → tiếp tục bước 3; rời trang thì không còn nhớ
* **2e.** Máy tự động mở link (bot, trình tạo ảnh xem trước của ứng dụng nhắn tin, mạng xã hội) (Ngoại lệ 12, Quy tắc 17)
  * Màn hình: không áp dụng; không ghi lượt bấm, Lượt mở link không đổi
  * → Use Case dừng lại
* **5b.** Lượt bấm đã hết hạn; hoặc N = 0 và khách đã đóng trang đăng ký (Ngoại lệ 03, Quy tắc 04)
  * Màn hình: như bước 5 — không banner, ô mã trống; không báo lỗi; không còn lượt bấm để gắn
  * → tiếp tục bước 6
* **6b.** Số điện thoại, email, tài khoản Google hoặc Apple đã có tài khoản Gopany (Ngoại lệ 05, Quy tắc 09)
  * Màn hình: theo luồng đăng nhập hiện có; không gắn người giới thiệu
  * → Use Case dừng lại
* **7b.** Lúc tạo xong tài khoản đã quá hạn; N = 0 mà không còn trong lần mở từ link; hoặc người giới thiệu vừa bị khóa (Ngoại lệ 04, Quy tắc 06)
  * Màn hình: khách vào ứng dụng bình thường, **không báo gì**; tài khoản không có người giới thiệu; lượt bấm chuyển **Hết hiệu lực**
  * → tiếp tục bước 8

### Sơ đồ luồng

**Tác nhân:**

| Tác nhân | Vai trò |
|----------|---------|
| Khách hàng tiềm năng | Bấm link, rời đi, quay lại đăng ký |
| Hệ thống | Ứng dụng Gopany: ghi lượt bấm, nhớ trên trình duyệt, gắn người giới thiệu, xét quyền lợi |

**Điểm vào:** link giới thiệu. **Điểm ra:** thành công — tài khoản đã gắn người giới thiệu, có hoặc không có quyền lợi (7a); không gắn — tài khoản không có người giới thiệu (Ngoại lệ 01, 03, 04); dừng — đã đăng nhập, máy tự động hoặc đã có tài khoản (1a, 2e, Ngoại lệ 05).

 ![Luồng chính — Ghi nhận và gắn người giới thiệu](/api/attachments.redirect?id=0247406b-4164-4dca-9c15-fb49d0835cec)

> 🗂 BPMN: APP - 004 - Luồng chính - Ghi nhận và gắn người giới thiệu - thanhnt - 22-12-2026.drawio · .bpmn


---

## 4. Luồng phụ

### Luồng phụ 01 — Chuyển sang ADM-010

Từ v1.1, việc quản trị viên đặt Thời gian ghi nhận link khi tạo, sửa chiến dịch viết ở `ADM-010` Thời gian ghi nhận link. Giữ số Luồng phụ 02 để không đổi mã đã dẫn.

### Luồng phụ 02 — Xem kết quả giới thiệu

 ![Luồng phụ 02 — Xem kết quả giới thiệu](/api/attachments.redirect?id=197497f2-2504-404a-b787-a9b62488c10e)

> 🗂 BPMN: APP - 004 - Luồng phụ 02 - Xem kết quả giới thiệu - thanhnt - 22-12-2026.drawio · .bpmn

* **Tác nhân:** người giới thiệu — mọi tài khoản Gopany đã đăng nhập, xem số của chính mình.
* **Điểm vào:** thanh bên › **Giới thiệu bạn bè**. **Điểm ra:** màn có hạn chiến dịch và năm thẻ số liệu.
* Diễn tiến:

  
  1. Người giới thiệu bấm **Giới thiệu bạn bè**
     * Màn hình: khung xương ở thẻ chiến dịch và hàng thẻ số liệu khi đang tải
  2. Hệ thống lấy chiến dịch áp cho người này và số liệu (Quy tắc 03, Quy tắc 11, Quy tắc 12, Quy tắc 13, Quy tắc 16)
     * Màn hình: cạnh nhãn trạng thái "Đang diễn ra · Kết thúc 31/01/2027"; năm thẻ theo thứ tự **Lượt mở link** · **Chờ đăng ký** (mới) · **Đã đăng ký** (dưới số có dòng "Qua link 3 · Quay lại sau 2 · Nhập mã 1") · **Hợp lệ** · **Lượt reset còn lại**
  3. Người giới thiệu rê chuột lên biểu tượng gợi ý cạnh Lượt mở link, Chờ đăng ký hoặc Đã đăng ký
     * Màn hình: tooltip theo mục 10D
* Nhánh:
  * **2a.** Chiến dịch không giới hạn ngày kết thúc → "Đang diễn ra · Không giới hạn" → tiếp tục bước 3
  * **2b.** Chưa ai mở link → mọi thẻ hiện 0 → tiếp tục bước 3
  * **2c.** Không tải được số liệu → Ngoại lệ 11 → bấm **Thử lại** thì quay lại bước 1
  * **2d.** Chiến dịch áp cho người này đã tắt hoặc hết hạn → "Đã kết thúc dd/mm/yyyy"; số liệu vẫn hiện; không có link, mã để chia sẻ như hiện có (Quy tắc 13) → tiếp tục bước 3
* Số liệu lấy mới mỗi lần mở màn. Phần còn lại của màn (phần thưởng, link và mã, hoa hồng, Bạn bè đã mời) giữ như hiện có.


---

## 5. Luồng ngoại lệ

| Code | Tại bước | Trigger (Điều kiện kích hoạt) | UI Response (Phản hồi giao diện) | Notification (Thông báo bên ngoài) | Recovery (Hướng xử lý) | Kết cục |
|------|----------|-------------------------------|----------------------------------|------------------------------------|------------------------|---------|
| Ngoại lệ 01 | 2c       | Mã sai, hoặc người giới thiệu bị khóa (Quy tắc 07) | Không banner, ô mã trống, không báo lỗi | —                                  | Khách tự nhập mã đúng (6a) | Tiếp bước 6, không ghi lượt bấm; lượt bấm còn hạn đang giữ (nếu có) giữ nguyên |
| Ngoại lệ 02 | 2d       | Hệ thống không ghi được lượt bấm (Quy tắc 18) | Vẫn hiện banner, ô mã cho lần mở này | Ghi nhật ký lỗi hệ thống           | Khách đăng ký ngay thì gắn theo mã trên link, như mã tự nhập | Tiếp bước 3 |
| Ngoại lệ 03 | 5b       | Lượt bấm hết hạn; N = 0 và đã đóng trang (Quy tắc 04) | Không banner, ô mã trống, không báo lỗi | —                                  | Khách tự nhập mã (6a)  | Tiếp bước 6 |
| Ngoại lệ 04 | 7b       | Tạo xong tài khoản khi đã quá hạn; N = 0 mà không còn trong lần mở từ link; người giới thiệu vừa bị khóa (Quy tắc 06) | Không báo gì; khách vào ứng dụng | —                                  | Khách nhập mã tay sau đăng ký theo cơ chế hiện có (ngoài phạm vi, CH-APP-056) | Tài khoản không có người giới thiệu; lượt bấm Hết hiệu lực |
| Ngoại lệ 05 | 6b       | Số điện thoại, email, Google hoặc Apple đã có tài khoản (Quy tắc 09) | Theo luồng đăng nhập hiện có     | —                                  | —                      | Dừng, không gắn |
| Ngoại lệ 06 đến 10 | —        | Chuyển sang `ADM-010` Ngoại lệ 01 đến 05 từ v1.1 | —                                | —                                  | —                      | Giữ số để không đổi mã đã dẫn |
| Ngoại lệ 11 | Luồng phụ 02 · 2c | Không tải được số liệu giới thiệu | Thay hàng thẻ số liệu bằng "Không tải được số liệu giới thiệu. Vui lòng bấm Thử lại." và nút **Thử lại** | —                                  | Bấm **Thử lại**        | Quay lại bước 1 |
| Ngoại lệ 12 | 2e       | Máy tự động mở link (Quy tắc 17) | —                                | —                                  | —                      | Dừng; không ghi lượt bấm, không cộng số |

Khách hàng tiềm năng không thấy câu báo nào khi không được gắn hoặc không có quyền lợi (Ngoại lệ 01, 03, 04; nhánh 7a).


---

## 6. Quy tắc nghiệp vụ

| Code | Rule (Quy tắc) | Lý do |
|------|----------------|-------|
| Quy tắc 01 | **Ghi lượt bấm:** người chưa đăng nhập mở link giới thiệu có mã đúng, người giới thiệu không bị khóa, và không phải máy tự động (Quy tắc 17) thì hệ thống ghi một lượt bấm (mã, người giới thiệu, chiến dịch, thời điểm bấm, hạn ghi nhận, trình duyệt đã bấm, lần mở) rồi mở trang đăng ký có banner và mã tự điền. Chiến dịch đã tắt, hết hạn vẫn ghi | Kiểm chứng app-dev 22/12/2026; CH-APP-040, CH-APP-049, CH-APP-053, CH-APP-054 |
| Quy tắc 02 | **Hạn ghi nhận** = thời điểm bấm + N × 24 giờ. N (đặt ở `ADM-010`) lấy từ chiến dịch áp cho người giới thiệu **ngay lúc bấm** (Quy tắc 03); lượt đã ghi giữ hạn này. Hạn **không** theo ngày kết thúc chiến dịch: chiến dịch không giới hạn thì lượt bấm vẫn chỉ có N ngày; chiến dịch kết thúc trước hạn thì lượt bấm vẫn còn hạn, chỉ không còn quyền lợi (Quy tắc 15). Ví dụ N = 7, bấm 01/12 lúc 10:00 → hạn 08/12 lúc 10:00. N = 0 theo Quy tắc 04 | thanhnt chốt 22/12/2026 (CH-APP-037, CH-APP-039, lượt 4 điểm 8) |
| Quy tắc 03 | **Chiến dịch áp cho người giới thiệu:** chiến dịch đối tác mà người đó là thành viên; không thuộc chiến dịch đối tác nào thì chiến dịch mặc định đang chạy. Không có chiến dịch nào đang chạy cho người đó thì lấy **chiến dịch cuối cùng người đó thuộc về** (đã tắt hoặc hết hạn) — chỉ để lấy N và ghi vết. Người giới thiệu không có chiến dịch chạy thì không có link, mã để chia sẻ (như hiện có); link cũ vẫn ghi lượt bấm | Mô tả hai loại chiến dịch ở Gopany Admin; thanhnt chốt 22/12/2026 (CH-APP-053, CH-APP-059) |
| Quy tắc 04 | **Nhớ lượt bấm trên trình duyệt:** trình duyệt giữ lượt bấm mới nhất tới hết hạn; đóng trình duyệt, tắt máy rồi mở lại vẫn còn. Mã được ghi nhận **trước khi** khách rời trang sang Google, Apple hoặc đi lấy mã xác thực. Mở lại trang đăng ký trong hạn, không qua link: **không banner, ô mã trống**; lượt bấm vẫn dùng để gắn khi tạo xong. **N = 0:** chỉ giữ trong lần mở từ link, kể cả khi khách sang Google, Apple, lấy mã xác thực rồi quay về; đóng trang đăng ký là mất | thanhnt chốt 22/12/2026 (CH-APP-036, CH-APP-050, lượt 4 điểm 1) |
| Quy tắc 05 | **Lần bấm sau cùng được tính:** trình duyệt đang giữ lượt bấm còn hạn mà khách bấm link khác hoặc bấm lại cùng link thì lượt mới thay lượt cũ; hạn tính lại từ lần bấm mới; lượt cũ chuyển **Bị thay thế**; Chờ đăng ký của người cũ trừ 1, của người mới cộng 1 (cùng người thì không đổi). Link không ghi được lượt bấm (Quy tắc 07, Quy tắc 17) không thay lượt đang giữ | thanhnt chốt 22/12/2026 (CH-APP-038, lượt 4 điểm 4, 5) |
| Quy tắc 06 | **Điều kiện gắn (ghi vết):** lúc tài khoản mới **tạo xong** (khách bấm đăng ký và xác thực mã xong, hoặc đăng nhập Google, Apple lần đầu xong), hệ thống gắn người giới thiệu, chiến dịch và nguồn đăng ký (Quy tắc 16) của lượt bấm khi đủ cả ba: (1) N từ 1: thời điểm tạo xong trước hạn ghi nhận; N = 0: lượt bấm còn giữ trong lần mở từ link; (2) mã vẫn đúng; (3) người giới thiệu không bị khóa. Chiến dịch tắt, hết hạn **không** cản việc gắn, chỉ cản quyền lợi (Quy tắc 15). Thiếu một điều kiện thì tài khoản vẫn được tạo, không gắn, không báo gì | thanhnt chốt 22/12/2026 (CH-APP-037, CH-APP-049, lượt 4 điểm 1, 11) |
| Quy tắc 07 | **Link không hợp lệ:** mã sai hoặc người giới thiệu bị khóa thì trang đăng ký để trống ô mã, ẩn banner; khách tự nhập mã được; không ghi lượt bấm; không cộng Lượt mở link; không báo lỗi. Lượt bấm còn hạn trình duyệt đang giữ (nếu có) giữ nguyên | thanhnt chốt 22/12/2026 (CH-APP-040, lượt 4 điểm 3, 4) |
| Quy tắc 08 | **Ô Mã giới thiệu:** lần mở từ link — tự điền, khóa, không sửa, xoá được. Lần mở khác — trống, gõ được, kiểm như hiện có. Khách tự nhập mã **khác** mã của lượt bấm đang giữ thì gắn theo mã tự nhập, nguồn Nhập mã; lượt bấm chuyển **Bị thay thế**. Tự nhập đúng mã của lượt bấm thì gắn theo lượt bấm. Mã tự nhập không có lượt bấm nên không áp N, theo cơ chế nhập mã hiện có | thanhnt chốt 22/12/2026 (CH-APP-041, CH-APP-050, CH-APP-051, CH-APP-056) |
| Quy tắc 09 | **Chỉ tài khoản mới:** người mở link hoặc người đăng ký đã có tài khoản Gopany thì không ghi lượt bấm, không gắn người giới thiệu | thanhnt chốt 22/12/2026 (CH-APP-040) |
| Quy tắc 10 | Thời gian ghi nhận link của chiến dịch: số nguyên 0–180 ngày, bắt buộc, đặt theo `ADM-010` Quy tắc 01 | thanhnt chốt 22/12/2026 (CH-APP-036, lượt 4 điểm 2) |
| Quy tắc 11 | **Lượt mở link:** mỗi lượt bấm được ghi thì cộng 1; mở lại nhiều lần thì cộng nhiều lần, không lọc trùng. Lần mở không được ghi lượt bấm (Quy tắc 07, Quy tắc 09, Quy tắc 17) thì không cộng | thanhnt chốt 22/12/2026: giữ cách đếm cũ (CH-APP-042) |
| Quy tắc 12 | **Chờ đăng ký:** số trình duyệt đang giữ lượt bấm **Còn hạn** của người giới thiệu; mỗi trình duyệt tính một. Lượt Đã gắn, Hết hiệu lực, Bị thay thế và lượt có N = 0 không đếm. Đây là số **ước tính theo trình duyệt**: khách xoá dữ liệu trình duyệt hoặc đóng cửa sổ ẩn danh thì lượt vẫn được đếm tới hết hạn | thanhnt chốt 22/12/2026 (CH-APP-042, lượt 4 điểm 6) |
| Quy tắc 13 | **Hạn chiến dịch** ở Giới thiệu bạn bè, cạnh nhãn trạng thái, theo chiến dịch áp cho người giới thiệu (Quy tắc 03): đang chạy — "Đang diễn ra · Kết thúc dd/mm/yyyy" theo ngày kết thúc, giờ Việt Nam; không giới hạn — "Đang diễn ra · Không giới hạn"; đã tắt hoặc hết hạn — "Đã kết thúc dd/mm/yyyy" (ngày tắt hoặc ngày kết thúc, ngày nào tới trước), số liệu vẫn hiện | thanhnt chốt 22/12/2026 (CH-APP-042, CH-APP-057) |
| Quy tắc 14 | Gắn người giới thiệu thành công thì **không hiện toast**; kết quả thấy ngay trên màn | CH-CHUNG-001 |
| Quy tắc 15 | **Quyền lợi:** tài khoản đã gắn được hưởng quyền lợi (hoa hồng, thưởng lượt reset Goni, giảm giá giới thiệu ở `APP-002`) khi, **lúc tạo xong tài khoản**, (1) chiến dịch của lượt bấm còn chạy và (2) người giới thiệu vẫn thuộc chiến dịch đó. Không đủ thì tài khoản vẫn được gắn, chỉ để theo dõi. Chiến dịch tắt rồi thay bằng chiến dịch mới: lượt bấm của chiến dịch cũ không có quyền lợi, kể cả khi người giới thiệu thuộc chiến dịch mới. Người bị gỡ khỏi chiến dịch đối tác là đã rời chương trình cũ. Gắn theo mã tự nhập thì quyền lợi theo cơ chế nhập mã hiện có | thanhnt chốt 22/12/2026 (CH-APP-049, CH-APP-050, CH-APP-053, lượt 4 điểm 2, 7) |
| Quy tắc 16 | **Nguồn đăng ký** của tài khoản đã gắn: **Qua link** — tạo xong trong cùng lần mở từ link (kể cả đi Google, Apple, lấy mã xác thực rồi quay về); **Quay lại sau** — tạo xong ở một lần mở khác, nhờ lượt bấm còn hạn; **Nhập mã** — gắn theo mã khách tự nhập. Đã đăng ký = Qua link + Quay lại sau + Nhập mã, cộng tài khoản gắn trước bản sửa (không có nguồn, không hiện ở dòng nguồn) | thanhnt chốt 22/12/2026 (CH-APP-049, CH-APP-052) |
| Quy tắc 17 | **Máy tự động:** lần mở link từ bot, trình tạo ảnh xem trước của ứng dụng nhắn tin, mạng xã hội không ghi lượt bấm, không cộng Lượt mở link, Chờ đăng ký. ⏳ Cách nhận biết do dev chốt (CH-APP-044) | thanhnt chốt 22/12/2026 (lượt 4 điểm 6) |
| Quy tắc 18 | **Không ghi được lượt bấm:** vẫn mở trang đăng ký có banner, mã tự điền cho lần mở này; tạo xong trong lần mở này thì gắn theo mã trên link như mã tự nhập; rời trang thì không còn nhớ | thanhnt chốt 22/12/2026 (lượt 4 điểm 15) |


---

## 7. Trạng thái

**Entity:** Lượt bấm link giới thiệu

| Từ trạng thái | Sự kiện (Event) | Sang trạng thái | Điều kiện | Side Effect (Tác dụng phụ) |
|---------------|-----------------|-----------------|-----------|----------------------------|
| *(chưa có)*   | Bấm link        | Còn hạn         | Chưa đăng nhập, mã đúng, người giới thiệu không bị khóa, không phải máy tự động; chiến dịch chạy hay đã tắt đều được | Ghi hạn; Lượt mở link +1; Chờ đăng ký +1 nếu trình duyệt chưa có lượt còn hạn của người này và N từ 1 |
| Còn hạn       | Tạo xong tài khoản | Đã gắn          | Đủ ba điều kiện (Quy tắc 06) | Tài khoản có người giới thiệu, chiến dịch, nguồn; có hoặc không có quyền lợi (Quy tắc 15); Đã đăng ký +1; Chờ đăng ký −1 |
| Còn hạn       | Quá hạn; N = 0 và đóng trang; người giới thiệu bị khóa | Hết hiệu lực    | —         | Chờ đăng ký −1             |
| Còn hạn       | Trình duyệt bấm link khác hoặc bấm lại; khách tự nhập mã khác rồi tạo xong | Bị thay thế     | —         | Chờ đăng ký của người cũ −1 |

Chiến dịch tắt hoặc hết hạn **không** đổi trạng thái lượt bấm; chỉ đổi quyền lợi lúc gắn.

```mermaid
stateDiagram-v2
    [*] --> ConHan : Bấm link
    ConHan --> DaGan : Tạo xong tài khoản trong hạn
    ConHan --> HetHieuLuc : Quá hạn, người giới thiệu bị khóa
    ConHan --> BiThayThe : Bấm link khác, bấm lại, tự nhập mã khác
    DaGan --> [*]
    HetHieuLuc --> [*]
    BiThayThe --> [*]
    ConHan : Còn hạn
    DaGan : Đã gắn
    HetHieuLuc : Hết hiệu lực
    BiThayThe : Bị thay thế
```


---

## 8. Dữ liệu — Trường & Biến thể

### 8A — Trường nghiệp vụ

| Trường | Bắt buộc | Kiểu | Quy tắc nghiệp vụ | Ghi chú |
|--------|----------|------|-------------------|---------|
| Chiến dịch — Thời gian ghi nhận link | ✅        | số ngày, nguyên 0–180 | Quy tắc 10        | Chỉ đọc ở tài liệu này; đặt ở `ADM-010` |
| Lượt bấm — Mã, Người giới thiệu, Chiến dịch | ✅        | mã, người, chiến dịch | Quy tắc 01, Quy tắc 03 | 📌      |
| Lượt bấm — Thời điểm bấm, Hạn ghi nhận | ✅        | ngày giờ, giờ Việt Nam | Quy tắc 02        | 📌 hạn tính lúc bấm, không đổi theo chiến dịch |
| Lượt bấm — Trình duyệt đã bấm, Lần mở | ✅        | nhận biết một trình duyệt, một lần mở từ link | Quy tắc 04, Quy tắc 12, Quy tắc 16 | ⏳ cách nhận biết do dev chốt (CH-APP-044) |
| Lượt bấm — Trạng thái | ✅        | *(bộ trạng thái mục 7)* | mục 7             |         |
| Tài khoản — Người giới thiệu, Chiến dịch | ❌        | người, chiến dịch | Quy tắc 06        | 📌 gắn một lần lúc tạo xong; một tài khoản nhiều nhất một người giới thiệu |
| Tài khoản — Nguồn đăng ký | ❌        | *(bộ Nguồn đăng ký 8B)* | Quy tắc 16        | 📌 có khi đã gắn |
| Tài khoản — Có quyền lợi | ❌        | có / không | Quy tắc 15        | 📌 xét một lần lúc tạo xong |
| ⚙️ Lượt mở link | —        | số đếm | Quy tắc 11        | Của từng người giới thiệu |
| ⚙️ Chờ đăng ký | —        | số đếm | Quy tắc 12        | Của từng người giới thiệu |
| ⚙️ Đã đăng ký theo nguồn | —        | ba số đếm | Quy tắc 16        | Của từng người giới thiệu |

### 8B — Bộ giá trị cố định (Biến thể) ⭐

| Bộ  | Giá trị | Người dùng tự thêm? | Mặc định |
|-----|---------|---------------------|----------|
| Trạng thái lượt bấm | Còn hạn · Đã gắn · Hết hiệu lực · Bị thay thế | Không               | Còn hạn  |
| Nguồn đăng ký | Qua link · Quay lại sau · Nhập mã | Không               | —        |

### 8C — Quan hệ với đối tượng khác

| Đối tượng này liên quan tới | Kiểu quan hệ | Xóa bên kia thì sao? |
|-----------------------------|--------------|----------------------|
| Chiến dịch giới thiệu       | Một chiến dịch có nhiều lượt bấm; lượt bấm 📌 lưu hạn theo N lúc bấm | Chiến dịch chỉ tắt, không xoá ở tính năng này; tắt hoặc hết hạn thì lượt bấm vẫn Còn hạn, tài khoản gắn sau đó không có quyền lợi |
| Người giới thiệu            | Một người có nhiều lượt bấm | Bị khóa: không ghi lượt bấm mới; lượt Còn hạn chuyển Hết hiệu lực |
| Trình duyệt                 | Mỗi trình duyệt giữ một lượt bấm mới nhất | Khách xoá dữ liệu trình duyệt: mất lượt bấm, khách tự nhập mã |
| Tài khoản mới               | Một tài khoản có nhiều nhất một người giới thiệu | —                    |
| Hoa hồng, thưởng lượt reset Goni, giảm giá giới thiệu (`APP-002`) | Chỉ đọc tài khoản đã gắn **có quyền lợi** | —                    |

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
| Trang đăng ký có banner người mời, ô mã tự điền và khóa | Màn hiện có, app-dev.gopany.site | Bước 2, 2b, 3a |
| Trang đăng ký không banner, ô mã trống | Màn hiện có      | Bước 5, 2c, 5b |
| Giới thiệu bạn bè có hạn chiến dịch, thẻ Chờ đăng ký, Đã đăng ký theo nguồn | Màn hiện có, thêm phần mới ở 10D | Luồng phụ 02 |

### 10B — Bảng dữ liệu

N/A — không có bảng mới; bảng Bạn bè đã mời giữ như hiện có.

### 10C — Form / Input

| Ô   | Màn | Nhãn | Bắt buộc | Mặc định khi Thêm | Khi Sửa | Ghi chú dưới ô | Kiểm khi |
|-----|-----|------|----------|-------------------|---------|----------------|----------|
| Mã giới thiệu | Trang đăng ký | Mã giới thiệu | Không    | Lần mở từ link: mã của link. Lần mở khác: trống | Không áp dụng | "Tự điền từ link giới thiệu" khi tự điền | Tự điền: khóa, dấu tích xanh bên phải. Trống: gõ được, kiểm như hiện có (Quy tắc 08) |

Ô Thời gian ghi nhận link ở form chiến dịch: xem `ADM-010` mục 10C.

### 10D — Trạng thái & Phản hồi

**Phần đổi trên Giới thiệu bạn bè:**

| Vị trí | Hiện gì | Câu chữ | Quy tắc |
|--------|---------|---------|---------|
| Thẻ chiến dịch, cạnh nhãn trạng thái | Nhãn kèm hạn, cùng một dòng | "Đang diễn ra · Kết thúc dd/mm/yyyy"; "Đang diễn ra · Không giới hạn"; "Đã kết thúc dd/mm/yyyy" | Quy tắc 13 |
| Hàng thẻ số liệu | Năm thẻ: Lượt mở link · **Chờ đăng ký** (mới, ngay sau Lượt mở link) · Đã đăng ký · Hợp lệ · Lượt reset còn lại | Nhãn thẻ mới: "Chờ đăng ký" | Quy tắc 11, Quy tắc 12 |
| Thẻ Đã đăng ký | Số tổng; dòng nhỏ dưới số | "Qua link ‹n› · Quay lại sau ‹n› · Nhập mã ‹n›" | Quy tắc 16 |
| Tooltip Lượt mở link | Rê chuột lên biểu tượng gợi ý | "Số lần link được mở, tính cả mở lại." | Quy tắc 11 |
| Tooltip Chờ đăng ký | Rê chuột lên biểu tượng gợi ý | "Số trình duyệt đã mở link, còn trong thời gian ghi nhận và chưa đăng ký. Số ước tính theo trình duyệt." | Quy tắc 12 |
| Tooltip Đã đăng ký | Rê chuột lên biểu tượng gợi ý | "Qua link: đăng ký ngay khi mở link. Quay lại sau: mở link rồi tự quay lại đăng ký. Nhập mã: tự nhập mã giới thiệu." | Quy tắc 16 |

| Tình huống | Kiểu hiển thị |
|------------|---------------|
| Gắn người giới thiệu thành công, có hoặc không có quyền lợi | Khách vào ứng dụng; **không toast** |
| Không gắn được (Ngoại lệ 01, 03, 04) | **Không báo gì** cho khách |
| Giới thiệu bạn bè không tải được | Thông báo lỗi thay hàng thẻ, nút **Thử lại** (Ngoại lệ 11) |

Không có thông báo nổi. Ba câu báo khi lưu chiến dịch của v1.0 chuyển sang `ADM-010` từ v1.1.

### 10E — Quyền & Hiển thị có điều kiện

| Phần tử | Cần quyền | Không có quyền thì |
|---------|-----------|--------------------|
| Link giới thiệu, trang đăng ký, banner, ô Mã giới thiệu | Không cần — trang công khai | Trình duyệt đã đăng nhập thì vào thẳng ứng dụng (Quy tắc 09) |
| Gắn người giới thiệu (hệ thống tự làm) | Chỉ cho tài khoản vừa tạo, đủ ba điều kiện (Quy tắc 06) | Không gắn, không báo; hệ thống từ chối mọi yêu cầu gắn cho tài khoản đã có hoặc tài khoản khác, ghi nhật ký |
| Giới thiệu bạn bè: hạn chiến dịch, năm thẻ số liệu | Tài khoản Gopany đã đăng nhập; chỉ số của chính mình | Chưa đăng nhập: về trang đăng nhập |

Không có quyền mới. Quyền ở Gopany Admin: xem `ADM-010` mục 10E. Tài khoản workspace (Quản trị viên, Người dùng) không vào được Gopany Admin.

### 10H — Điều không được làm ⚠️

* ❌ **Không** gắn người giới thiệu khi tài khoản tạo xong sau hạn ghi nhận (Quy tắc 06)
* ❌ **Không** cho quyền lợi khi chiến dịch của lượt bấm đã tắt, hết hạn, hoặc người giới thiệu đã rời chiến dịch đó (Quy tắc 15)
* ❌ **Không** bỏ ghi vết chỉ vì chiến dịch đã tắt (Quy tắc 01)
* ❌ **Không** ghi gì cho người giới thiệu bị khóa (Quy tắc 07)
* ❌ **Không** tự điền mã, hiện banner khi khách quay lại không qua link (Quy tắc 04)
* ❌ **Không** cho khách sửa, xoá ô mã đã tự điền trong lần mở từ link (Quy tắc 08)
* ❌ **Không** gắn người giới thiệu cho tài khoản đã có (Quy tắc 09)
* ❌ **Không** báo lỗi cho khách khi không gắn được hoặc không có quyền lợi (Quy tắc 06, Quy tắc 07)
* ❌ **Không** đổi hạn của lượt bấm đã ghi khi chiến dịch đổi N hoặc kết thúc (Quy tắc 02)
* ❌ **Không** đếm lượt mở của máy tự động (Quy tắc 17)
* ❌ **Không** cho người giới thiệu thấy tên, số điện thoại, IP, trình duyệt của người chưa đăng ký; chỉ thấy số đếm

### 10I — Thông báo đẩy

Không có thông báo đẩy. thanhnt không yêu cầu báo người giới thiệu khi có lượt bấm hay lượt chờ; số liệu xem ở Giới thiệu bạn bè.


---

## 11. Tiêu chí nghiệm thu

### Ghi nhận và gắn

- [ ] Khách chưa đăng nhập mở link của người có chiến dịch đang chạy → trang đăng ký có banner "‹tên› mời bạn dùng Gopany ERP", ô mã điền sẵn, khóa, có dấu tích; Lượt mở link của người giới thiệu cộng 1 (Quy tắc 01, Quy tắc 11)
- [ ] Chiến dịch đặt N = 7; khách bấm link 01/12 lúc 10:00, đóng trình duyệt; 05/12 mở thẳng trang đăng ký → không banner, ô mã trống, gõ được (Quy tắc 04)
- [ ] Cùng ví dụ, khách không nhập mã, bấm đăng ký và xác thực xong 08/12 lúc 09:59 → được gắn, nguồn Quay lại sau, có quyền lợi; xác thực xong 08/12 lúc 10:01 → tài khoản vẫn tạo, không gắn, không có câu báo (Quy tắc 02, Quy tắc 06, Quy tắc 16)
- [ ] Khách mở trang đăng ký lúc 09:58 ngày 08/12 (hạn 10:00), xác thực xong lúc 10:01 → không gắn, không báo; mốc là lúc xác thực xong (Quy tắc 06)
- [ ] Khách bấm link rồi đăng ký ngay → gắn, nguồn Qua link (Quy tắc 16)
- [ ] Khách bấm link, bấm **Đăng nhập bằng Google** hoặc **Apple**, hoặc gửi mã xác thực, rồi quay về xác thực xong → vẫn gắn, nguồn Qua link (Quy tắc 04)
- [ ] Người giới thiệu là thành viên chiến dịch đối tác đặt N = 90 → lượt bấm có hạn 90 ngày, không theo chiến dịch mặc định (Quy tắc 03)
- [ ] Chiến dịch không giới hạn ngày kết thúc, N = 30 → lượt bấm vẫn hết hạn sau 30 ngày (Quy tắc 02)
- [ ] Khách bấm link của A rồi link của B, đăng ký trong hạn → tài khoản gắn với B; lượt của A Bị thay thế; Chờ đăng ký của A trừ 1, của B cộng 1 (Quy tắc 05)
- [ ] Khách bấm lại link của A ngày thứ 6 (N = 7) → hạn tính lại từ lần bấm mới; Chờ đăng ký của A không đổi (Quy tắc 05)
- [ ] Trình duyệt giữ lượt của A, khách quay lại trang đăng ký và tự nhập mã của B → tài khoản gắn với B, nguồn Nhập mã; lượt của A Bị thay thế (Quy tắc 08)
- [ ] Trình duyệt giữ lượt của A, khách quay lại và tự nhập đúng mã của A → gắn với A, nguồn Quay lại sau (Quy tắc 08)
- [ ] Mã sai, hoặc người giới thiệu bị khóa → không banner, ô mã trống và gõ được; không ghi lượt bấm, Lượt mở link không đổi (Quy tắc 07)
- [ ] Trình duyệt giữ lượt còn hạn của A, khách mở link có mã sai → lượt của A giữ nguyên; quay lại đăng ký trong hạn vẫn gắn với A (Quy tắc 07)
- [ ] N = 0: khách bấm link rồi đăng ký ngay → được gắn; bấm link, đóng trang, mở lại trang đăng ký rồi đăng ký → không gắn (Quy tắc 04, Quy tắc 06)
- [ ] N = 0: khách bấm link, đi Google rồi quay về xác thực xong → được gắn (Quy tắc 04)
- [ ] Trình duyệt đã đăng nhập Gopany mở link → vào thẳng ứng dụng, Lượt mở link không đổi (Quy tắc 09)
- [ ] Đăng ký bằng số điện thoại đã có tài khoản → không gắn (Quy tắc 09)
- [ ] Người giới thiệu bị khóa trước lúc khách tạo xong tài khoản → không gắn; lượt bấm Hết hiệu lực (Quy tắc 06)
- [ ] Gửi link qua Zalo, Facebook (ứng dụng tự tạo ảnh xem trước) → Lượt mở link, Chờ đăng ký không đổi tới khi có người thật bấm (Quy tắc 17)
- [ ] Tạo xong và được gắn → không toast; người giới thiệu thấy Đã đăng ký cộng 1 đúng nguồn, Chờ đăng ký trừ 1 (Quy tắc 12, Quy tắc 14)

### Quyền lợi

- [ ] Chiến dịch còn chạy lúc tạo xong → tài khoản có quyền lợi; trang chọn gói có giảm giá giới thiệu (`APP-002`) (Quy tắc 15)
- [ ] Chiến dịch mặc định N = 30 có lượt bấm còn hạn; quản trị viên tắt, tạo chiến dịch mặc định mới N = 7; khách đăng ký ngày thứ 20 → được gắn để theo dõi, **không** có quyền lợi; không có giảm giá giới thiệu (Quy tắc 02, Quy tắc 15)
- [ ] Chiến dịch hết hạn ngày 10/12; khách bấm link 08/12 (N = 7), đăng ký 12/12 → được gắn, không có quyền lợi (Quy tắc 02, Quy tắc 15)
- [ ] Người giới thiệu đã tắt chiến dịch, khách mở link cũ → vẫn có banner, ô mã tự điền; Lượt mở link cộng 1; đăng ký trong hạn → gắn, không có quyền lợi (Quy tắc 01, Quy tắc 03)
- [ ] Người giới thiệu bị gỡ khỏi chiến dịch đối tác sau khi khách bấm link; khách đăng ký trong hạn → gắn, không có quyền lợi (Quy tắc 15)
- [ ] Mỗi lần gắn: không có câu báo cho khách, dù có hay không có quyền lợi

### Xem kết quả giới thiệu

- [ ] Chiến dịch áp cho người giới thiệu kết thúc 31/01/2027 → "Đang diễn ra · Kết thúc 31/01/2027" cạnh nhãn trạng thái (Quy tắc 13)
- [ ] Chiến dịch không giới hạn → "Đang diễn ra · Không giới hạn"
- [ ] Chiến dịch đã tắt ngày 15/12/2026 → "Đã kết thúc 15/12/2026"; năm thẻ số liệu vẫn hiện (Quy tắc 13)
- [ ] Một trình duyệt mở link 3 lần, trình duyệt khác mở 1 lần, chưa ai đăng ký → Lượt mở link 4, Chờ đăng ký 2 (Quy tắc 11, Quy tắc 12)
- [ ] Một trong hai trình duyệt trên quá hạn → Chờ đăng ký 1, Lượt mở link vẫn 4
- [ ] 3 người đăng ký ngay qua link, 2 người quay lại sau, 1 người tự nhập mã → Đã đăng ký 6, dòng dưới "Qua link 3 · Quay lại sau 2 · Nhập mã 1" (Quy tắc 16)
- [ ] Thẻ Chờ đăng ký đứng ngay sau Lượt mở link; tooltip ba thẻ đúng câu ở 10D

### Thông báo

- [ ] Giới thiệu bạn bè không tải được → "Không tải được số liệu giới thiệu. Vui lòng bấm Thử lại."

### Phạm vi dữ liệu ⚠️ (thay cho Multi-tenant Isolation)

- [ ] Người giới thiệu A chỉ thấy số của A; không có cách xem số của B
- [ ] Giới thiệu bạn bè không lộ tên, số điện thoại, IP, trình duyệt của người chưa đăng ký
- [ ] Gửi thẳng yêu cầu gắn người giới thiệu cho một tài khoản đã có → bị từ chối, tài khoản không đổi, có dòng nhật ký


---

## 12. Ngoài phạm vi

| Nội dung | Thuộc về |
|----------|----------|
| Tỷ lệ, thời hạn, xác nhận, chi trả hoa hồng; tính hoa hồng khi thanh toán (lần đầu hay gia hạn, ai trả trong workspace) | Chiến dịch giới thiệu, Hoa hồng & chi trả — cấu hình riêng (CH-APP-043, CH-APP-047) |
| Chống tự giới thiệu (cùng IP, thiết bị, số điện thoại, phương thức thanh toán) | Gắn cờ cùng IP 24 giờ và Lời mời bị gắn cờ đang có (CH-APP-047) |
| Thưởng lượt reset Goni, điều kiện bạn được mời hợp lệ | Chiến dịch giới thiệu — không đổi |
| Giảm giá giới thiệu khi thanh toán | `APP-002` |
| Nhập mã tay sau khi đã tạo tài khoản (trong 7 ngày) | Chiến dịch giới thiệu, Thông tin tài khoản — giữ cơ chế hiện có (CH-APP-056) |
| Đặt Thời gian ghi nhận link ở Gopany Admin | `ADM-010` |
| Tạm dừng, bật lại chiến dịch | Không làm: tắt và tạm dừng là một, không bật lại được, giữ như hiện có (CH-APP-055, CH-APP-060) |
| Báo cáo lượt bấm, nguồn đăng ký cho quản trị viên | Chưa có — viết đặc tả riêng khi cần (CH-APP-052) |
| Link mở về app di động | Chưa có (CH-APP-035) |
| Các ô khác của chiến dịch; danh sách Bạn bè đã mời | Màn hiện có — không đổi |


---

## 13. Phụ thuộc

| Phụ thuộc | Quan hệ | Trạng thái | Ảnh hưởng |
|-----------|---------|------------|-----------|
| Đăng ký tài khoản Gopany (web) | Ràng buộc | Có sẵn     | Trang đăng ký, mốc tạo xong tài khoản (Quy tắc 06) |
| `ADM-010` Thời gian ghi nhận link | Trỏ sang | Chờ dev    | N của từng chiến dịch, 0–180 ngày |
| Chiến dịch giới thiệu (Gopany Admin) | Ràng buộc | Có sẵn     | Trạng thái, ngày kết thúc, thành viên đối tác — quyết định quyền lợi |
| `APP-002` Thanh toán lần đầu | Bị phụ thuộc | Chờ dev    | Giảm giá giới thiệu chỉ áp cho tài khoản Đã gắn có quyền lợi |
| Hoa hồng & chi trả, thưởng lượt reset Goni | Bị phụ thuộc | Có sẵn     | Chỉ tài khoản Đã gắn có quyền lợi mới được tính |


---

## 14. Câu hỏi chưa giải quyết

| Mã  | Câu hỏi | Ai quyết | Chặn cái gì |
|-----|---------|----------|-------------|
| ⏳ CH-APP-044 | Cách nhớ lượt bấm trên trình duyệt đủ 180 ngày, kể cả Safari; nhận biết một trình duyệt, một lần mở từ link; nhận biết máy tự động; xử lý khi không ghi được lượt bấm; lượt bấm cũ; quay lại bản cũ | dev      | Không chặn  |
| ⏳ CH-APP-045 | Lưu 0–180 (`ADM-010`); ghi lượt bấm trả hạn; ghi lượt bấm khi chiến dịch đã tắt; số liệu Chờ đăng ký, Đã đăng ký theo nguồn và hạn chiến dịch; gắn kèm nguồn và cờ quyền lợi, chỉ cho tài khoản vừa tạo | dev      | Không chặn  |
| ⏳ CH-APP-046 | Tốc độ mong đợi | dev      | Không chặn  |

Câu nghiệp vụ đã trả lời hết (CH-APP-035 đến CH-APP-043, CH-APP-047 đến CH-APP-060). Phiếu hỏi dev: `Nguồn/2026-12-22 - Phiếu hỏi dev - APP-004.md`.


---

## 15. Hiệu năng

| Mục | Yêu cầu |
|-----|---------|
| Người dùng chờ | ⏳ Từ lúc mở link tới khi trang đăng ký hiện ô mã; mở Giới thiệu bạn bè (CH-APP-046) |
| Độ bền | Lượt bấm Còn hạn giữ đủ N ngày, tới 180 ngày, trên mọi trình duyệt Gopany hỗ trợ, kể cả Safari; đóng trình duyệt, tắt máy rồi mở lại vẫn còn; giữ qua bước chuyển sang Google, Apple và lấy mã xác thực. Không áp cho cửa sổ ẩn danh đã đóng, trình duyệt đã xoá dữ liệu trang |
| Việc hệ thống tự chạy | Chuyển lượt bấm quá hạn, lượt của người giới thiệu bị khóa sang Hết hiệu lực |


---

## 16. Triển khai

| Mục | Chi tiết |
|-----|----------|
| Thứ tự phát hành | Cùng `ADM-010` trong một bản sửa; trước hoặc cùng `APP-002` |
| Người dùng / dữ liệu cũ | Chiến dịch đang chạy giữ N đã đặt (CD-01: 30 ngày, CB-DD01: 90 ngày — nằm trong 0–180). Lượt bấm ghi trước bản sửa giữ hạn theo N của chiến dịch lúc bấm; ⏳ lượt cũ có đủ thông tin để tính hạn không (CH-APP-044). Tài khoản đã gắn trước bản sửa: không có nguồn đăng ký; vẫn đếm vào tổng Đã đăng ký, không hiện ở dòng nguồn (Quy tắc 16) |
| Quay lại bản cũ | ⏳ CH-APP-044 — phải giữ lượt bấm đã ghi |
| Báo người dùng | Không báo trước vì là sửa cho đúng cơ chế đã có (CH-APP-048); lưu lượt bấm dùng thông báo cookie hiện có của Gopany; thẻ Chờ đăng ký, nguồn đăng ký và dòng hạn chiến dịch tự giải thích bằng tooltip |
| Theo dõi sau phát hành | Ghi sự kiện: lượt bấm (mã, người giới thiệu, chiến dịch, thời điểm, hạn); gắn (thời điểm bấm, thời điểm tạo xong, nguồn, có quyền lợi); lượt Hết hiệu lực, Bị thay thế kèm lý do; lượt mở bị bỏ qua vì máy tự động. Dùng để biết khách thường đăng ký sau bao lâu và N nên đặt bao nhiêu |


---

## Thiết kế (canvas)

Bản tương tác (bấm, nhập thử, xem từng trường hợp): https://claude.ai/artifact/GJZuNZSxGmzoA7gBH18U9c

Dựng bằng Gopany Design System, bố cục theo màn đang chạy (trang đăng ký, work.gopany.space/referral). Mỗi màn ứng với một bước hoặc nhánh của đặc tả (mã bước ghi trong ngoặc).

Cách đọc sơ đồ: khung viền xanh **ĐIỀU KIỆN** là chỗ hệ thống kiểm, dòng "Cách xác định" ghi dựa vào quy tắc nào. Mũi tên đi xuống có nhãn "Nếu …" là điều kiện đi tiếp luồng chính. Mũi tên sang phải mang mã nhánh; thẻ bên phải mở đầu bằng "NẾU …" là điều kiện rẽ nhánh và điều xảy ra.

### Sơ đồ luồng và các trường hợp

**Sơ đồ · APP-004 mở link → trang đăng ký**

 ![Sơ đồ · APP-004 mở link → trang đăng ký](/api/attachments.redirect?id=952529d4-ecc3-4cc1-bae4-cc4d592c6c39)

**Sơ đồ · APP-004 tạo xong tài khoản → gắn, quyền lợi**

 ![Sơ đồ · APP-004 tạo xong tài khoản → gắn, quyền lợi](/api/attachments.redirect?id=d3634d9a-690c-4920-917e-962b8e1ad23f)

**Sơ đồ · APP-004 Luồng phụ 02 Giới thiệu bạn bè**

 ![Sơ đồ · APP-004 Luồng phụ 02 Giới thiệu bạn bè](/api/attachments.redirect?id=e82b8141-8be2-483b-b0d8-38a297af2fb2)

### Trang đăng ký

**DK-01 · Mở từ link: banner, mã tự điền, khóa (bước 2, 2a1, 2b, 2d)**

 ![DK-01 · Mở từ link: banner, mã tự điền, khóa (bước 2, 2a1, 2b, 2d)](/api/attachments.redirect?id=43959e32-f5a9-42b8-98e6-c8871415db15)

**DK-02 · Đăng ký ngay trong lần mở link: ô mã vẫn khóa (3a)**

 ![DK-02 · Đăng ký ngay trong lần mở link: ô mã vẫn khóa (3a)](/api/attachments.redirect?id=3a5b355b-67bd-4f27-b699-ba5378c5eb5d)

**DK-03 · Không banner, ô mã trống (bước 5, 2c, 5b)**

 ![DK-03 · Không banner, ô mã trống (bước 5, 2c, 5b)](/api/attachments.redirect?id=6d795454-8a0a-4be6-858b-2fdd6bc34a6c)

**DK-04 · Khách tự nhập mã khác (5a, 6a)**

 ![DK-04 · Khách tự nhập mã khác (5a, 6a)](/api/attachments.redirect?id=10487cd8-d6c8-4ac1-b794-bcb160e8ecdd)

### Màn Giới thiệu bạn bè

**GT-01 · Đang diễn ra · Kết thúc 31/01/2027, tooltip Chờ đăng ký (bước 2, 3)**

 ![GT-01 · Đang diễn ra · Kết thúc 31/01/2027, tooltip Chờ đăng ký (bước 2, 3)](/api/attachments.redirect?id=72b845fd-28e7-48b5-810a-0f04b3c7e6b4)

**GT-02 · Đang diễn ra · Không giới hạn, tooltip Đã đăng ký (2a)**

 ![GT-02 · Đang diễn ra · Không giới hạn, tooltip Đã đăng ký (2a)](/api/attachments.redirect?id=ea5f6fdb-7420-42da-87e3-7464ce669ef4)

**GT-03 · Đã kết thúc 15/12/2026, tooltip Lượt mở link (2d)**

 ![GT-03 · Đã kết thúc 15/12/2026, tooltip Lượt mở link (2d)](/api/attachments.redirect?id=963d0cbb-8d2e-4aff-990f-ea543f78433b)

**GT-04 · Đang tải: khung xương (bước 1)**

 ![GT-04 · Đang tải: khung xương (bước 1)](/api/attachments.redirect?id=dd07df40-bde6-4fe6-98a6-338eb76f6c66)

**GT-05 · Không tải được số liệu (2c · Ngoại lệ 11)**

 ![GT-05 · Không tải được số liệu (2c · Ngoại lệ 11)](/api/attachments.redirect?id=019ae5a6-c7a1-4fad-8b48-bef4b1460aee)


\