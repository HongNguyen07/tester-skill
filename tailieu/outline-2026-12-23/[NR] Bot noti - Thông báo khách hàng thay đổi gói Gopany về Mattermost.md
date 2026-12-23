<!-- nguồn: https://docs.gopany.tech/doc/nr-bot-noti-thong-bao-khach-hang-thay-doi-goi-gopany-ve-mattermost-g2sH4b55E1 | id bf942b38-2249-494d-bc89-8e3572546475 | updatedAt 2026-12-23T07:18:03.937Z | tải 2026-12-23 -->

| New request |     |     |     |
|:------------|-----|:----|:----|
| Feature     | Bot noti - Thông báo khách hàng thay đổi gói Gopany về Mattermost | ID  |     |
| Requested by | PM  | Date | 21/12/2026 |
| Priority    | High |     |     |
| Status      | Approved |     |     |
| Written by  | BA - Đỗ Văn An | Supervised by | BA Lead |



1. # *Business Context & Objectives*

   ## **1.1 Objectives**

* Khi khách hàng thay đổi gói Gopany (nâng gói, gia hạn, đổi kỳ, hạ gói, mua thêm người dùng/dung lượng) hoặc khi gói hết hạn, hệ thống tự gửi một tin thông báo vào channel nội bộ trên Mattermost.
* Giúp đội Sale biết ngay khách vừa trả tiền để chăm sóc, và đội CS biết khách hạ gói/gói hết hạn để liên hệ giữ chân.
* Giúp Sale/CS biết đúng Company (workspace) của khách vừa thay đổi gói để tra cứu và chăm sóc.
* Bảo vệ dữ liệu cá nhân của khách: thông tin liên hệ trong tin được che bớt, chỉ thành viên channel xem được.

  ## **1.2. Target Audiences**
* Đội Sale/CS của Gopany (thành viên channel nhận thông báo).

  ## **1.3. Definitions**

| Term | Description |
|------|-------------|
| Gói  | Một trong 4 gói trên màn Bảng giá, xếp từ thấp đến cao: Miễn phí, Cá nhân, Đội nhóm, Doanh nghiệp. |
| Kỳ   | Thời hạn mua gói trả phí: 6 tháng, 12 tháng, 1 tháng ưu đãi lần đầu, hoặc 6 tháng kèm 1 tháng ưu đãi (dùng 7 tháng). Gói nội bộ đặt không có kỳ, chỉ có ngày hết hạn. |
| Gói Doanh nghiệp | Gói khách tự chọn số người dùng và dung lượng lưu trữ (GB) khi mua. |
| Gói trả phí gần nhất | Gói trả phí hoặc gói nội bộ đặt mà Company đang dùng; nếu gói đó đã hết hạn thì là gói cuối cùng Company đã dùng. Gói tặng từ mã ưu đãi không tính. Company chưa từng có gói được tính thì coi như đang ở Miễn phí. |
| Gói nội bộ đặt | Gói do nội bộ Gopany đặt trực tiếp cho Company, không qua đơn mua và không qua mã ưu đãi; không có kỳ, chỉ có ngày hết hạn. |
| Loại thay đổi | Một trong 6 loại: Nâng gói, Gia hạn, Đổi kỳ, Hạ gói, Mua thêm, Hết hạn (định nghĩa tại BR-01). |
| Thay đổi có hiệu lực | Thanh toán thành công (hoặc nội bộ kích hoạt đúng đơn khách đã tạo, xem FR-08) và gói/số lượng mới đã được kích hoạt cho Company. |
| Người mua | Người tạo đơn và thanh toán gói, có thể là chủ workspace hoặc nhân viên trong workspace. |
| Chủ workspace | Tài khoản sở hữu Company. |
| Job Hết hạn | Lịch chạy hằng ngày, chỉ gửi tin cho gói đã hết hạn, không đổi trạng thái workspace (BR-15). |
| Mã ưu đãi tặng gói | Mã khách nhập khi đăng ký, tạo workspace xong được dùng ngay gói trả phí trong một thời hạn mà không thanh toán. |
| Bot noti | Phần xử lý phía hệ thống gửi tin vào channel Mattermost qua Incoming Webhook hoặc bot account. |
| Company | Workspace của khách trên Gopany, có mã companyId và tên (name). Gói được áp dụng cho Company; một tài khoản có thể thuộc nhiều Company. |
| Che thông tin | Thay một phần SĐT/email bằng dấu \* trước khi đưa vào tin. |


2. # *Scope of Work*

   ## **2.1. In Scope**

* Gửi 1 tin vào channel Mattermost mỗi khi một giao dịch mua gói do khách tự tạo có hiệu lực.
* Gửi 1 tin khi gói của Company hết hạn, qua Job Hết hạn chạy hằng ngày.
* 6 loại tin: Nâng gói, Gia hạn, Đổi kỳ, Hạ gói, Mua thêm (gói Doanh nghiệp), Hết hạn. Loại được xác định bằng cách so với gói trả phí gần nhất.
* Nội dung tin: loại thay đổi (ở tiêu đề), companyId và tên Company, gói cũ → gói mới, gói trước đã hết hạn (nếu có), kỳ, số người dùng/dung lượng (gói Doanh nghiệp), số tiền đã thanh toán, ngày hết hạn, nguồn gói (gói tặng), SĐT hoặc email đã che của người mua hoặc chủ workspace, thời gian.
* Tạo 1 channel Mattermost chung cho cả 4 môi trường Dev, Staging, PreProduction, Production, riêng với channel khách đăng ký mới; mỗi tin ghi rõ môi trường ở dòng đầu.

  ## **2.2. Out of Scope**
* Không có màn quản lý/cấu hình bot trong admin.
* Không gửi lại khi gửi tin lỗi; Job Hết hạn không chạy bù ngày bị lỡ.
* Không gửi tin khi khách mới bấm nút Nâng cấp, đang chờ thanh toán, thanh toán thất bại, bỏ dở hoặc mã QR đã hết hạn.
* Không báo lúc nội bộ Gopany tạo đơn mới thay khách, đặt gói trực tiếp, đổi gói, tặng gói hoặc thêm số lượng hộ khách (chỉ báo khi gói nội bộ đặt hết hạn).
* Không báo lúc khách được tặng gói qua mã ưu đãi khi đăng ký (chỉ báo khi gói tặng hết hạn).
* Không thay đổi cách hệ thống đưa workspace về Miễn phí và khóa nhân sự khi hết hạn (vẫn như hiện tại, khi có người mở workspace).
* Chưa có chức năng khách tự hạ gói giữa kỳ, tự về Miễn phí hoặc đổi sang kỳ ngắn hơn khi gói còn hạn, nên không có tin cho các trường hợp này.
* Gói mua trên app qua App Store / Google Play (gắn với tài khoản, không có companyId).
* Không có tin cho việc giảm số người dùng/dung lượng khi gói còn hạn, vì hệ thống không cho phép.
* Không gửi tin tổng hợp theo ngày/tuần.
* Không thay đổi luồng và giao diện màn Bảng giá, màn thanh toán.


3. # *Actors*

| Actor | Description |
|-------|-------------|
| Người mua | Chủ workspace hoặc nhân viên trong workspace tự tạo đơn và thanh toán gói. |
| Chủ workspace | Người sở hữu Company; là thông tin liên hệ trong tin Hết hạn. |
| Nội bộ Gopany | Kiểm tra tiền và kích hoạt đơn khi khách chuyển khoản sai nội dung (FR-08). |
| Hệ thống Gopany | Ghi nhận thay đổi gói có hiệu lực, chạy Job Hết hạn và gửi tin vào Mattermost. |
| Thành viên channel (Sale/CS) | Xem và nhận thông báo trong channel. |


4. # *Preconditions*

* Đã tạo channel Mattermost chung (xem BR-10), để chế độ Private và đã thêm thành viên Sale/CS.
* Incoming Webhook (hoặc bot account) của channel chung đã được cấu hình trên server của cả 4 môi trường, kèm tên môi trường của từng server để hiển thị trong tin.
* Job Hết hạn đã được cấu hình chạy hằng ngày trên server của cả 4 môi trường.


5. # *Functional Requirements*

| ID  | Name of the Function | System Responses | UI/UX States |
|:----|:---------------------|:-----------------|:-------------|
| FR-01 | Khách mua gói cao hơn gói trả phí gần nhất, hoặc Company chưa từng có gói trả phí | Kích hoạt gói mới, sau đó gửi tin NT-01 (Nâng gói). | Khách đi tiếp luồng sau thanh toán như hiện tại, không chờ kết quả gửi tin. |
| FR-02 | Khách mua lại đúng gói và đúng kỳ của gói trả phí gần nhất (thường là sau khi gói hết hạn), hoặc mua lại đúng gói của gói nội bộ đặt; gói Doanh nghiệp có thể mua lại với số lượng ít hơn hoặc nhiều hơn | Kích hoạt gói, sau đó gửi tin NT-02 (Gia hạn), không phải Nâng gói từ Miễn phí. | Như FR-01.   |
| FR-03 | Khách mua lại đúng gói nhưng khác kỳ so với gói trả phí gần nhất, kể cả gói Doanh nghiệp đổi số lượng trong cùng đơn | Kích hoạt gói, sau đó gửi tin NT-03 (Đổi kỳ). | Như FR-01.   |
| FR-04 | Khách mua gói trả phí thấp hơn gói trả phí gần nhất (sau khi gói cũ hết hạn) | Kích hoạt gói, sau đó gửi tin NT-04 (Hạ gói). | Như FR-01.   |
| FR-05 | Gói của Company (gói trả phí, gói tặng từ mã ưu đãi hoặc gói nội bộ đặt) đã hết hạn | Job Hết hạn gửi tin NT-05 (Hết hạn) theo BR-15. Không đổi trạng thái workspace, không khóa nhân sự. | Không đổi.   |
| FR-06 | Company đang dùng gói Doanh nghiệp còn hạn, khách mua lại gói Doanh nghiệp cùng kỳ với số người dùng và/hoặc dung lượng lớn hơn | Hệ thống trừ phần tiền còn lại của gói cũ, kỳ tính lại từ ngày mua; sau khi kích hoạt gửi tin NT-06 (Mua thêm). | Như FR-01.   |
| FR-07 | Khách bấm Nâng cấp nhưng chưa thanh toán, thanh toán thất bại, bỏ dở, hoặc chuyển tiền sau khi mã QR (hạn 15 phút) đã hết hạn | Không gửi tin cho đơn đó. | Không đổi.   |
| FR-08 | Khách chuyển khoản sai nội dung nên hệ thống không tự nhận ra, nội bộ kiểm tra tiền rồi kích hoạt đúng đơn khách đã tạo | Gửi tin như khách tự mua, loại xác định theo BR-01. Người mua là người tạo đơn; thời gian là lúc nội bộ kích hoạt. | Không đổi.   |
| FR-09 | Nội bộ tạo đơn mới thay khách, đặt gói trực tiếp, đổi gói, gia hạn hộ, tặng gói hoặc thêm số lượng hộ khách | Lúc nội bộ thao tác: không gửi tin. Khi gói nội bộ đặt hết hạn: gửi tin Hết hạn theo FR-05, có dòng Nguồn gói. | Không đổi.   |
| FR-10 | Khách nhập mã ưu đãi tặng gói khi đăng ký | Lúc được tặng: không gửi tin. Khi gói tặng hết hạn: gửi tin Hết hạn theo FR-05, có dòng Nguồn gói. | Không đổi.   |
| FR-11 | Có người mở workspace sau ngày hết hạn, hệ thống đưa workspace về Miễn phí như hiện tại | Không gửi thêm tin (tin Hết hạn đã do Job gửi). | Không đổi.   |
| FR-12 | Gửi tin lên Mattermost không thành công | Không gửi lại. Ghi log phía server gồm ID tài khoản, companyId, loại thay đổi, mã giao dịch (nếu có), thời điểm và lý do lỗi. Thay đổi gói của khách vẫn có hiệu lực bình thường. | Khách không thấy lỗi nào. |

## *Trả lời cho câu hỏi "System should do what?"*


6. # *Non-functional Requirements*

* Tin loại Nâng gói, Gia hạn, Đổi kỳ, Hạ gói, Mua thêm được gửi ngay khi thay đổi có hiệu lực; tin Hết hạn gửi theo Job Hết hạn. Mỗi thay đổi một tin, không gom nhiều khách hoặc nhiều thay đổi vào một tin.
* Việc gửi tin chạy tách khỏi luồng thanh toán và kích hoạt gói: không làm chậm và không làm lỗi các luồng này.
* Mỗi giao dịch chỉ sinh tối đa 1 tin, kể cả khi cổng thanh toán gọi lại (callback) nhiều lần cho cùng một giao dịch. Mỗi Company và mỗi ngày hết hạn chỉ sinh tối đa 1 tin Hết hạn.
* Job Hết hạn không làm chậm hệ thống khi có nhiều Company hết hạn cùng ngày.
* URL webhook/token lưu trong cấu hình server, không ghi trong mã nguồn.
* Log lỗi không ghi SĐT/email đầy đủ của khách.


7. # *Sequence Diagram*

**Trigger:** giao dịch mua gói do khách tự tạo có hiệu lực, hoặc Job Hết hạn tìm thấy gói đã hết hạn. **Related FR:** FR-01 → FR-12 · **Related BR:** BR-01, BR-02, BR-07, BR-09, BR-10, BR-12, BR-14, BR-15

```mermaid
sequenceDiagram
    actor KH as Người mua
    participant FE as Màn Bảng giá / Thanh toán
    participant BE as Hệ thống Gopany
    participant Pay as Cổng thanh toán
    actor NB as Nội bộ Gopany
    participant Job as Job Hết hạn
    participant MM as Channel Mattermost

    Note over KH,MM: Giai đoạn 1 - Có thay đổi cần báo

    alt Khách mua gói: Nâng gói, Gia hạn, Đổi kỳ, Hạ gói, Mua thêm
        KH->>FE: Chọn gói, kỳ, số lượng và bấm Nâng cấp
        FE->>BE: Tạo đơn
        BE-->>FE: Mã QR / link thanh toán
        FE-->>KH: Hiện mã QR
        KH->>Pay: Thanh toán
        Pay->>BE: Báo kết quả giao dịch
        break Thanh toán thất bại, bỏ dở hoặc mã QR đã hết hạn (FR-07)
            BE-->>FE: Đơn không thành công
            Note over BE,MM: Không gửi tin
        end
        alt Hệ thống nhận đúng giao dịch
            BE->>BE: Kích hoạt gói hoặc số lượng mới
            BE-->>FE: Thanh toán thành công
            FE-->>KH: Đi tiếp luồng sau thanh toán, không chờ gửi tin
        else Chuyển khoản sai nội dung, đơn vẫn chờ (FR-08)
            NB->>BE: Kiểm tra tiền, kích hoạt đúng đơn khách đã tạo
        end
    else Gói của Company đã hết hạn (FR-05)
        Job->>BE: Chạy hằng ngày, lấy Company có gói hết hạn ngày hôm trước (BR-15)
        BE->>BE: Bỏ Company đang có gói còn hạn (bất kể ai kích hoạt), không đổi trạng thái workspace
    end

    Note over BE: Không gửi tin lúc nội bộ tạo đơn mới, đặt, đổi, gia hạn hộ, tặng gói (FR-09), khi được tặng gói qua mã ưu đãi (FR-10), khi workspace về Miễn phí lúc có người mở (FR-11)

    Note over KH,MM: Giai đoạn 2 - Gửi tin, chạy tách khỏi luồng của khách

    break Giao dịch hoặc ngày hết hạn này đã có tin (callback lặp, Job chạy lại)
        Note over BE,MM: Không gửi thêm tin (BR-02)
    end
    BE->>BE: So với gói trả phí gần nhất, xác định loại tin (BR-01, BR-14)
    BE->>BE: Lấy companyId và tên Company (BR-12)
    BE->>BE: Lấy liên hệ người mua, hoặc chủ workspace với tin Hết hạn, che SĐT/email (BR-07)
    BE->>BE: Dựng tin theo mẫu của loại (BR-03)
    BE-)MM: Gửi tin vào channel chung, dòng đầu ghi môi trường hiện tại (BR-10)

    alt Gửi thành công
        MM-->>BE: Đã nhận
        Note over MM: Thành viên channel nhận thông báo
    else Mattermost lỗi hoặc không phản hồi (FR-12)
        MM-->>BE: Lỗi hoặc quá thời gian chờ
        BE->>BE: Ghi log, không gửi lại, gói của khách vẫn có hiệu lực
    end
```


8. # *Business Rule*

* **BR-01 Loại thay đổi:** so gói, kỳ và số lượng của đơn mới với gói trả phí gần nhất (BR-14) để xác định loại, xét theo thứ tự từ trên xuống, gặp điều kiện đầu tiên đúng thì dừng:

| Thứ tự | Loại | Điều kiện | Tiêu đề tin |
|--------|------|-----------|-------------|
| 1      | Hết hạn | Job Hết hạn tìm thấy gói đã hết hạn (BR-15) | ⌛ GÓI HẾT HẠN |
| 2      | Nâng gói | Gói mới cao hơn gói trả phí gần nhất, hoặc Company chưa từng có gói trả phí (không phụ thuộc kỳ) | 🚀 KHÁCH NÂNG CẤP GÓI |
| 3      | Hạ gói | Gói mới thấp hơn gói trả phí gần nhất (không phụ thuộc kỳ) | ⬇️ KHÁCH HẠ GÓI |
| 4      | Đổi kỳ | Cùng gói, kỳ khác (kể cả gói Doanh nghiệp đổi số lượng trong cùng đơn). Không xét nếu gói trả phí gần nhất là gói nội bộ đặt (không có kỳ) | 🗓️ KHÁCH ĐỔI KỲ GÓI |
| 5      | Mua thêm | Gói Doanh nghiệp đang còn hạn, đơn mới cùng gói, cùng kỳ, số người dùng và/hoặc dung lượng lớn hơn | ➕ KHÁCH MUA THÊM NGƯỜI DÙNG / DUNG LƯỢNG |
| 6      | Gia hạn | Cùng gói, cùng kỳ; hoặc cùng gói với gói nội bộ đặt (không xét kỳ). Gói Doanh nghiệp mua lại sau hết hạn có thể có số lượng ít hơn hoặc nhiều hơn | 🔁 KHÁCH GIA HẠN GÓI |

* **BR-02 Điều kiện gửi:** chỉ gửi khi giao dịch do khách tự tạo có hiệu lực (kể cả trường hợp FR-08), hoặc khi Job Hết hạn tìm thấy gói hết hạn. Mỗi giao dịch chỉ gửi tối đa 1 tin; mỗi Company với mỗi ngày hết hạn chỉ gửi tối đa 1 tin Hết hạn.
* **BR-03 Các dòng trong tin:** các dòng hiển thị theo đúng thứ tự trong bảng; mỗi loại chỉ hiển thị dòng có giá trị, không hiển thị dòng trống hoặc "—":

| Dòng | Nâng gói | Gia hạn | Đổi kỳ | Hạ gói | Mua thêm | Hết hạn |
|------|----------|---------|--------|--------|----------|---------|
| 🏢 Company | Có       | Có      | Có     | Có     | Có       | Có      |
| 📦 Gói | Cũ → mới (cũ là Miễn phí nếu chưa từng trả phí) | 1 tên gói | 1 tên gói | Cũ → mới | 1 tên gói | 1 tên gói vừa hết hạn |
| ⏳ Gói trước | Có nếu gói trả phí gần nhất đã hết hạn | Có nếu gói trả phí gần nhất đã hết hạn | Có nếu gói trả phí gần nhất đã hết hạn | Có     | Không    | Không   |
| 🗓️ Kỳ | Kỳ mới   | Kỳ mới  | Cũ → mới | Kỳ mới | Kỳ mới   | Kỳ của gói vừa hết hạn; không hiển thị nếu là gói tặng từ mã ưu đãi hoặc gói nội bộ đặt |
| 👥 Người dùng | Có nếu gói mới là Doanh nghiệp | Có nếu Doanh nghiệp; cũ → mới nếu đổi (tăng hoặc giảm) | Có nếu Doanh nghiệp; cũ → mới nếu đổi | Có nếu gói mới là Doanh nghiệp | Có; cũ → mới nếu tăng | Có nếu Doanh nghiệp |
| 💾 Dung lượng | Như dòng Người dùng | Như dòng Người dùng | Như dòng Người dùng | Như dòng Người dùng | Như dòng Người dùng | Như dòng Người dùng |
| 💰 Số tiền | Có       | Có      | Có     | Có     | Có       | Không   |
| 📅 Hết hạn | Ngày hết hạn mới | Ngày hết hạn mới | Ngày hết hạn mới | Ngày hết hạn mới | Ngày hết hạn mới (tính lại từ ngày mua) | Ngày gói đã hết hạn |
| 🎁 Nguồn gói | Không    | Không   | Không  | Không  | Không    | Có nếu gói tặng từ mã ưu đãi hoặc gói nội bộ đặt |
| 📱/📧 Liên hệ | Người mua | Người mua | Người mua | Người mua | Người mua | Chủ workspace |
| ⏰ Thời gian | Có       | Có      | Có     | Có     | Có       | Có      |

* **BR-04 Gói:** ghi đúng tên gói hiển thị trên màn Bảng giá: Miễn phí, Cá nhân, Đội nhóm, Doanh nghiệp. Khi gói đổi, ghi dạng "Gói cũ → Gói mới"; khi không đổi, chỉ ghi 1 tên gói. Dòng Gói trước ghi dạng "⏳ Gói trước: {tên gói}, hết hạn dd/MM/yyyy"; nếu gói trước là gói nội bộ đặt thì thêm "(nội bộ đặt)" sau tên gói, ví dụ "⏳ Gói trước: Đội nhóm (nội bộ đặt), hết hạn 30/06/2027". Dòng Nguồn gói nhận một trong 2 giá trị "Mã ưu đãi", "Nội bộ đặt".
* **BR-05 Số tiền:** là số tiền khách thực trả cho giao dịch (sau giảm giá, sau khi trừ phần tiền còn lại của gói cũ với Mua thêm), đơn vị VNĐ, dấu chấm ngăn cách hàng nghìn, ghi kèm "đ". Ví dụ: 9.767.800 đ.
* **BR-06 Ngày hết hạn:** ngày hết hạn của gói sau khi thay đổi, định dạng dd/MM/yyyy. Với Mua thêm, kỳ tính lại từ ngày mua nên ngày hết hạn là ngày mới (ví dụ mua 15/03/2027, kỳ 12 tháng → 15/03/2028). Với tin Hết hạn, là ngày gói đã hết hạn.
* **BR-07 Thông tin liên hệ:** tin có giao dịch lấy thông tin của người mua, nhãn "Số điện thoại người mua" hoặc "Email người mua". Tin Hết hạn lấy thông tin của chủ workspace, nhãn "Số điện thoại chủ workspace" hoặc "Email chủ workspace". Mỗi tin chỉ hiển thị đúng một thông tin liên hệ theo cách người đó đăng ký tài khoản: Số điện thoại → dòng SĐT; Email, Google, Apple → dòng Email. Che thông tin giống NR "Bot noti - Khách hàng mới đăng ký":
  * SĐT: đổi đầu số +84 về 0 trước, sau đó chỉ giữ 3 số cuối, phần trước thay bằng 7 dấu \*. Ví dụ: 0912345678 → \*\*\*\*\*\*\*678; +84912345678 → \*\*\*\*\*\*\*678.
  * Email: giữ ký tự đầu tiên của phần trước @, thay phần còn lại bằng 3 dấu \* (cố định, không phụ thuộc độ dài thật), giữ nguyên phần từ @ trở đi. Ví dụ: [nguyenvana@gmail.com](mailto:nguyenvana@gmail.com) → n\*\*\*@gmail.com; [a@gmail.com](mailto:a@gmail.com) → a\*\*\*@gmail.com; [abc123xyz@privaterelay.appleid.com](mailto:abc123xyz@privaterelay.appleid.com) → a\*\*\*@privaterelay.appleid.com.
* **BR-08 Thời gian:** với tin có giao dịch, là thời điểm gói/số lượng mới được kích hoạt; với tin Hết hạn, là thời điểm Job gửi tin. Theo giờ Việt Nam (GMT+7), định dạng dd/MM/yyyy HH:mm:ss, ghi kèm "(VN)".
* **BR-09 Lỗi gửi:** không gửi lại; chỉ ghi log. Lỗi gửi tin không ảnh hưởng việc thanh toán và kích hoạt gói.
* **BR-10 Môi trường và channel:** bot gửi tin ở cả 4 môi trường Dev, Staging, PreProduction, Production, tất cả vào cùng một channel chung, không gửi vào channel khách đăng ký mới. Dòng đầu tiên của mỗi tin ghi rõ môi trường gửi tin theo dạng "🌐 Môi trường: {tên môi trường}", tên môi trường là một trong 4 giá trị Dev, Staging, PreProduction, Production. Channel để chế độ Private; chỉ thành viên channel mới xem và nhận được thông báo.

| Môi trường | Tên hiển thị channel |
|------------|----------------------|
| Dev - Staging - PreProduction - Production | Thông báo - Khách thay đổi gói |

* **BR-11 Cấu hình:** channel, mẫu tin và giờ chạy Job Hết hạn do dev cấu hình cứng; muốn đổi thì dev sửa.
* **BR-12 Company:** lấy đúng Company (workspace) mà khách đang thao tác mua gói, không lấy Company mặc định hay Company khác của tài khoản. Với Hết hạn, lấy Company có gói vừa hết hạn. Tin hiển thị dòng "🏢 Company:" rồi 2 dòng thụt lề theo đúng format:

  ```
      "companyId": 243,
      "name": "Gopany_AVZ"
  ```

  companyId là số, không có dấu ngoặc kép; name là tên Company đặt trong dấu ngoặc kép, giữ nguyên như khách đặt, không che.
* **BR-13 Kỳ:** dòng Kỳ nhận một trong các giá trị "6 tháng", "12 tháng", "1 tháng (ưu đãi lần đầu)", "6 tháng + 1 tháng ưu đãi". Khi so kỳ ở BR-01, "6 tháng + 1 tháng ưu đãi" tính là kỳ 6 tháng. Khách dùng "1 tháng (ưu đãi lần đầu)" rồi mua tiếp cùng gói kỳ 6 hoặc 12 tháng là tin Đổi kỳ, ví dụ Kỳ "1 tháng (ưu đãi lần đầu) → 6 tháng".
* **BR-14 Gói trả phí gần nhất:** là gói trả phí hoặc gói nội bộ đặt mà Company đang dùng; nếu đã hết hạn thì là gói cuối cùng trước khi hết hạn, dù workspace đã về Miễn phí hay chưa. Gói tặng từ mã ưu đãi không tính. Ví dụ gói nội bộ đặt: nội bộ đặt Đội nhóm cho Company đến 30/06/2027, ngày 02/07/2027 khách tự mua Đội nhóm 12 tháng → tin Gia hạn, có dòng "⏳ Gói trước: Đội nhóm (nội bộ đặt), hết hạn 30/06/2027". Ví dụ: Đội nhóm 12 tháng hết hạn 21/12, ngày 23/12 khách mua lại Đội nhóm 12 tháng → tin Gia hạn, không phải "Nâng gói: Miễn phí → Đội nhóm".
* **BR-15 Job Hết hạn:**
  * Chạy hằng ngày lúc 08:00 (VN), lấy các Company có gói (trả phí, tặng từ mã ưu đãi hoặc nội bộ đặt) hết hạn vào ngày hôm trước.
  * Bỏ qua Company đang có gói còn hạn tại lúc Job chạy, bất kể ai kích hoạt (khách tự mua, nội bộ gia hạn hộ hoặc đặt gói).
  * Chỉ gửi tin, không đổi trạng thái workspace, không khóa nhân sự. Việc đưa workspace về Miễn phí và khóa nhân sự vượt giới hạn vẫn như hiện tại (khi có người mở workspace) và không gửi thêm tin.
  * Company đã quá hạn từ trước ngày tính năng chạy thì không gửi tin, tránh dồn tin cũ vào channel.
  * Nếu Job không chạy một ngày thì không chạy bù cho ngày đó.


9. # *Acceptance Criteria*

| ID  | Scenarios | Given | When | Then |
|-----|-----------|-------|------|------|
| AC-01 | Nâng gói lần đầu | Chủ workspace đăng ký bằng SĐT 0912345678, Company chưa từng trả phí | Mua Cá nhân 6 tháng, thanh toán thành công | Channel nhận 1 tin "🚀 KHÁCH NÂNG CẤP GÓI": Gói "Miễn phí → Cá nhân", Kỳ "6 tháng", Số tiền, Hết hạn, "Số điện thoại người mua: \*\*\*\*\*\*\*678", Thời gian; không có dòng Gói trước, Người dùng, Dung lượng |
| AC-02 | Nâng gói giữa kỳ | Company đang dùng Đội nhóm còn hạn | Mua Doanh nghiệp 12 tháng, 4 người dùng, 60 GB, thanh toán thành công | Tin Nâng gói có Gói "Đội nhóm → Doanh nghiệp", "Người dùng: 4", "Dung lượng: 60 GB"; không có dòng Gói trước |
| AC-03 | Nâng gói kèm đổi kỳ | Company đang dùng Cá nhân 6 tháng | Mua Đội nhóm 12 tháng thành công | Tin là Nâng gói (không phải Đổi kỳ), Kỳ "12 tháng" |
| AC-04 | Nâng gói sau hết hạn | Cá nhân 6 tháng hết hạn 21/12/2026, workspace đã về Miễn phí | Ngày 23/12 mua Đội nhóm 12 tháng | Tin Nâng gói, Gói "Cá nhân → Đội nhóm", "⏳ Gói trước: Cá nhân, hết hạn 21/12/2026" |
| AC-05 | Gia hạn sau hết hạn | Đội nhóm 12 tháng hết hạn 21/12/2026 | Ngày 23/12 mua lại Đội nhóm 12 tháng | Tin "🔁 KHÁCH GIA HẠN GÓI", Gói "Đội nhóm", "⏳ Gói trước: Đội nhóm, hết hạn 21/12/2026"; không phải "Nâng gói: Miễn phí → Đội nhóm" |
| AC-06 | Đổi kỳ sau hết hạn | Đội nhóm 12 tháng hết hạn | Mua lại Đội nhóm 6 tháng | Tin "🗓️ KHÁCH ĐỔI KỲ GÓI", Kỳ "12 tháng → 6 tháng", có dòng Gói trước |
| AC-07 | Hạ gói sau hết hạn | Đội nhóm hết hạn 21/12/2026 | Mua Cá nhân 6 tháng | Tin "⬇️ KHÁCH HẠ GÓI", Gói "Đội nhóm → Cá nhân", có Gói trước, Kỳ, Số tiền, Hết hạn; không phải "Nâng gói: Miễn phí → Cá nhân" |
| AC-08 | Mua thêm người dùng | Doanh nghiệp 12 tháng, 4 người dùng, 60 GB, hết hạn 21/12/2027 | Ngày 15/03/2027 mua lại Doanh nghiệp 12 tháng với 6 người dùng | Tin là Mua thêm (không phải Gia hạn): "Người dùng: 4 → 6", "Dung lượng: 60 GB", Kỳ "12 tháng", Hết hạn "15/03/2028", Số tiền đã trừ phần tiền còn lại |
| AC-09 | Mua thêm cả hai | Như AC-08 | Mua lại với 6 người dùng và 100 GB | Tin có "Người dùng: 4 → 6" và "Dung lượng: 60 GB → 100 GB" |
| AC-10 | Đổi kỳ kèm tăng người dùng | Doanh nghiệp 6 tháng, 4 người dùng, còn hạn | Mua Doanh nghiệp 12 tháng, 6 người dùng trong cùng đơn | Tin là Đổi kỳ: Kỳ "6 tháng → 12 tháng", "Người dùng: 4 → 6" |
| AC-11 | Kỳ ưu đãi lần đầu | Company chưa từng trả phí | Mua Cá nhân với ưu đãi tháng đầu | Tin Nâng gói, Kỳ "1 tháng (ưu đãi lần đầu)" |
| AC-12 | Kỳ 6 + 1 tháng | Company chưa từng trả phí | Mua Đội nhóm 6 tháng kèm 1 tháng ưu đãi | Tin Nâng gói, Kỳ "6 tháng + 1 tháng ưu đãi", Hết hạn sau 7 tháng |
| AC-13 | Hết hạn đúng ngày | Đội nhóm của Company 243 hết hạn 21/06/2027, không ai mở workspace | Job chạy 22/06/2027 08:00 | Channel nhận 1 tin "⌛ GÓI HẾT HẠN": Gói "Đội nhóm", Kỳ, "Hết hạn: 21/06/2027", liên hệ chủ workspace đã che; trạng thái workspace không đổi |
| AC-14 | Không gửi thêm khi về Miễn phí | Như AC-13, đã có tin Hết hạn | Ngày 10/07 có người mở workspace, hệ thống đưa về Miễn phí | Không có tin mới |
| AC-15 | Quá hạn từ trước | Company hết hạn trước ngày tính năng chạy | Job chạy lần đầu | Không có tin cho Company đó |
| AC-16 | Mua lại trước giờ Job | Gói hết hạn 21/06, khách mua lại lúc 22/06 07:00 | Job chạy 22/06 08:00 | Chỉ có tin của giao dịch mua lại, không có tin Hết hạn |
| AC-17 | Nội bộ gia hạn hộ trước giờ Job | Gói hết hạn 21/06, nội bộ gia hạn hộ lúc 07:00 ngày 22/06 | Job chạy 22/06 08:00 | Không có tin Hết hạn, không có tin gia hạn |
| AC-18 | Gói tặng từ mã ưu đãi | Khách nhập mã tặng Cá nhân 30 ngày khi đăng ký | Tạo workspace xong; sau 30 ngày gói hết hạn | Lúc tặng không có tin; khi hết hạn có tin Hết hạn với "🎁 Nguồn gói: Mã ưu đãi" |
| AC-19 | Mua sau gói tặng | Gói tặng Cá nhân đã hết hạn, Company chưa từng trả phí | Mua Cá nhân 6 tháng | Tin là Nâng gói "Miễn phí → Cá nhân" (gói tặng không tính là gói trả phí gần nhất) |
| AC-20 | Gói nội bộ đặt hết hạn | Nội bộ đặt Đội nhóm cho Company 243 đến 30/06/2027 | Job chạy 01/07/2027 08:00 | Tin "⌛ GÓI HẾT HẠN" có "🎁 Nguồn gói: Nội bộ đặt", không có dòng Kỳ |
| AC-21 | Mua sau gói nội bộ đặt | Như AC-20 | Ngày 02/07/2027 khách tự mua Đội nhóm 12 tháng | Tin là Gia hạn (không xét Đổi kỳ), có "⏳ Gói trước: Đội nhóm (nội bộ đặt), hết hạn 30/06/2027" |
| AC-22 | Giảm người dùng sau hết hạn | Doanh nghiệp 12 tháng, 6 người dùng đã hết hạn | Khách mua lại Doanh nghiệp 12 tháng, 4 người dùng | Tin là Gia hạn, "Người dùng: 6 → 4" |
| AC-23 | Mua tiếp sau tháng ưu đãi | Company đang dùng Cá nhân "1 tháng (ưu đãi lần đầu)" có trả tiền | Mua Cá nhân 6 tháng | Tin là Đổi kỳ, Kỳ "1 tháng (ưu đãi lần đầu) → 6 tháng" |
| AC-25 | Chưa thanh toán | Khách bấm Nâng cấp Cá nhân | Đóng trang thanh toán, hoặc thanh toán thất bại | Không có tin trong channel |
| AC-26 | QR hết hạn | Khách tạo đơn 10:00 | Chuyển tiền 10:20 khi mã QR đã hết hạn | Không có tin cho đơn đó |
| AC-27 | Chuyển khoản sai nội dung | Khách tạo đơn và chuyển khoản sai nội dung, đơn vẫn chờ | Nội bộ kiểm tra tiền và kích hoạt đúng đơn đó | Channel nhận 1 tin như khách tự mua, liên hệ của người tạo đơn, thời gian là lúc kích hoạt |
| AC-28 | Nội bộ làm hộ | Nội bộ tạo đơn mới, đặt gói hoặc đổi gói trực tiếp cho khách | Gói có hiệu lực | Không có tin trong channel |
| AC-29 | Người mua là nhân viên | Chủ workspace A đăng ký bằng SĐT, nhân viên B đăng ký bằng email [nguyenvana@gmail.com](mailto:nguyenvana@gmail.com) | B mua gói thành công; sau đó gói hết hạn | Tin mua gói có "Email người mua: n\*\*\*@gmail.com"; tin Hết hạn có "Số điện thoại chủ workspace" của A |
| AC-30 | Callback lặp | Cổng thanh toán gọi lại 2 lần cho cùng một giao dịch thành công | Hệ thống xử lý xong | Channel chỉ có 1 tin cho giao dịch đó |
| AC-31 | Job chạy lại | Job đã gửi tin Hết hạn cho Company 243 | Job chạy lại trong cùng ngày | Không gửi thêm tin cho Company 243 |
| AC-32 | Gửi tin lỗi | Webhook bị xoá hoặc Mattermost không phản hồi | Khách nâng gói thành công | Gói vẫn được kích hoạt, khách đi tiếp bình thường; không gửi lại; server có log lỗi theo FR-12 |
| AC-33 | Che SĐT dạng +84 | Người mua đăng ký bằng SĐT +84912345678 | Mua gói thành công | Tin có "Số điện thoại người mua: \*\*\*\*\*\*\*678" |
| AC-34 | Che email | Người mua đăng ký bằng Google với [tranthib@gmail.com](mailto:tranthib@gmail.com) | Mua gói thành công | Tin có "Email người mua: t\*\*\*@gmail.com", không có dòng SĐT |
| AC-35 | Ghi đúng môi trường | Khách mua gói trên một trong 4 môi trường Dev, Staging, PreProduction, Production | Thay đổi có hiệu lực | Tin vào channel chung "Thông báo - Khách thay đổi gói" theo BR-10, dòng đầu ghi đúng môi trường đó (ví dụ "🌐 Môi trường: Staging"); không xuất hiện ở channel khách đăng ký mới |
| AC-36 | Quyền xem | Người dùng Mattermost không phải thành viên channel | Tìm hoặc mở channel | Không thấy channel và không nhận thông báo |
| AC-37 | Đúng Company đang mua gói | Tài khoản của người mua thuộc 2 Company: 243 "Gopany_AVZ" và 518 "Shop_HoaMai" | Đang ở workspace Shop_HoaMai, nâng gói thành công | Tin có dòng 🏢 Company với "companyId": 518, "name": "Shop_HoaMai"; không lấy Company 243 |
| AC-38 | Company khi hết hạn | Gói Đội nhóm của Company 243 "Gopany_AVZ" hết hạn | Job gửi tin | Tin Hết hạn có "companyId": 243, "name": "Gopany_AVZ" |
| AC-39 | Format Company | Bất kỳ tin nào | Tin được gửi | Dòng 🏢 Company có đúng 2 dòng thụt lề: "companyId": {số}, và "name": "{tên Company}", đúng format BR-12 |

## *Trả lời cho câu hỏi "How do we know it's done?"*


10. # *Messages*

* Không có message mới trên giao diện Gopany.


11. # *Notifications*

| ID  | Action | Trigger | Tài khoản nhận thông báo | Title | Nội dung | Note |
|-----|--------|---------|--------------------------|-------|----------|------|
| NT-01 | FR-01  | Nâng gói có hiệu lực | Thành viên channel chung (BR-10) | 🚀 KHÁCH NÂNG CẤP GÓI | Mẫu 1, 2, 3, 4, 13, 14 | Dòng theo BR-03 |
| NT-02 | FR-02  | Gia hạn có hiệu lực | Như NT-01                | 🔁 KHÁCH GIA HẠN GÓI | Mẫu 5, 6, 18, 19 | Như NT-01 |
| NT-03 | FR-03  | Đổi kỳ có hiệu lực | Như NT-01                | 🗓️ KHÁCH ĐỔI KỲ GÓI | Mẫu 7, 8, 20 | Như NT-01 |
| NT-04 | FR-04  | Hạ gói có hiệu lực | Như NT-01                | ⬇️ KHÁCH HẠ GÓI | Mẫu 9    | Như NT-01 |
| NT-05 | FR-05, FR-09, FR-10 | Job Hết hạn tìm thấy gói đã hết hạn | Như NT-01                | ⌛ GÓI HẾT HẠN | Mẫu 15, 16, 17 | Như NT-01 |
| NT-06 | FR-06  | Mua thêm có hiệu lực | Như NT-01                | ➕ KHÁCH MUA THÊM NGƯỜI DÙNG / DUNG LƯỢNG | Mẫu 10, 11, 12 | Như NT-01 |

Mẫu tin giống nhau ở cả 4 môi trường, chỉ khác dòng Môi trường ở đầu tin (Dev, Staging, PreProduction hoặc Production); các mẫu dưới đây lấy ví dụ Production. Tin dùng Markdown của Mattermost. Giá trị trong mẫu là ví dụ (giá lấy theo màn Bảng giá hiện tại; companyId và tên Company là ví dụ).

**Mẫu 1. Nâng gói lần đầu Miễn phí → Cá nhân, người mua đăng ký bằng SĐT**

```
🌐 Môi trường: Production
🚀 KHÁCH NÂNG CẤP GÓI
🏢 Company:
    "companyId": 243,
    "name": "Gopany_AVZ"
📦 Gói: Miễn phí → Cá nhân
🗓️ Kỳ: 6 tháng
💰 Số tiền: 112.000 đ
📅 Hết hạn: 21/06/2027
📱 Số điện thoại người mua: *******678
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```

**Mẫu 2. Nâng gói Cá nhân → Đội nhóm giữa kỳ, người mua là nhân viên đăng ký bằng Email**

```
🌐 Môi trường: Production
🚀 KHÁCH NÂNG CẤP GÓI
🏢 Company:
    "companyId": 518,
    "name": "Shop_HoaMai"
📦 Gói: Cá nhân → Đội nhóm
🗓️ Kỳ: 12 tháng
💰 Số tiền: 9.767.800 đ
📅 Hết hạn: 21/12/2027
📧 Email người mua: n***@gmail.com
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```

**Mẫu 3. Nâng gói lên Doanh nghiệp, người mua đăng ký bằng Google**

```
🌐 Môi trường: Production
🚀 KHÁCH NÂNG CẤP GÓI
🏢 Company:
    "companyId": 1027,
    "name": "ThoiTrang_Linh"
📦 Gói: Đội nhóm → Doanh nghiệp
🗓️ Kỳ: 12 tháng
👥 Người dùng: 4
💾 Dung lượng: 60 GB
💰 Số tiền: 9.408.000 đ
📅 Hết hạn: 21/12/2027
📧 Email người mua: t***@gmail.com
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```

**Mẫu 4. Nâng gói sau khi gói cũ hết hạn, người mua đăng ký bằng SĐT**

```
🌐 Môi trường: Production
🚀 KHÁCH NÂNG CẤP GÓI
🏢 Company:
    "companyId": 864,
    "name": "MyPham_Tam"
📦 Gói: Cá nhân → Đội nhóm
⏳ Gói trước: Cá nhân, hết hạn 21/12/2026
🗓️ Kỳ: 12 tháng
💰 Số tiền: 9.767.800 đ
📅 Hết hạn: 23/12/2027
📱 Số điện thoại người mua: *******678
⏰ Thời gian: 23/12/2026 09:30:12 (VN)
```

**Mẫu 5. Gia hạn Đội nhóm sau khi hết hạn, người mua đăng ký bằng SĐT**

```
🌐 Môi trường: Production
🔁 KHÁCH GIA HẠN GÓI
🏢 Company:
    "companyId": 243,
    "name": "Gopany_AVZ"
📦 Gói: Đội nhóm
⏳ Gói trước: Đội nhóm, hết hạn 21/12/2026
🗓️ Kỳ: 12 tháng
💰 Số tiền: 9.767.800 đ
📅 Hết hạn: 23/12/2027
📱 Số điện thoại người mua: *******678
⏰ Thời gian: 23/12/2026 09:12:05 (VN)
```

**Mẫu 6. Gia hạn Doanh nghiệp sau khi hết hạn, người mua đăng ký bằng Apple, chọn ẩn email**

```
🌐 Môi trường: Production
🔁 KHÁCH GIA HẠN GÓI
🏢 Company:
    "companyId": 1027,
    "name": "ThoiTrang_Linh"
📦 Gói: Doanh nghiệp
⏳ Gói trước: Doanh nghiệp, hết hạn 20/06/2027
🗓️ Kỳ: 6 tháng
👥 Người dùng: 4
💾 Dung lượng: 60 GB
💰 Số tiền: 4.704.000 đ
📅 Hết hạn: 21/12/2027
📧 Email người mua: a***@privaterelay.appleid.com
⏰ Thời gian: 21/06/2027 10:00:00 (VN)
```

**Mẫu 7. Đổi kỳ Đội nhóm 12 → 6 tháng sau khi hết hạn, người mua đăng ký bằng Email**

```
🌐 Môi trường: Production
🗓️ KHÁCH ĐỔI KỲ GÓI
🏢 Company:
    "companyId": 518,
    "name": "Shop_HoaMai"
📦 Gói: Đội nhóm
⏳ Gói trước: Đội nhóm, hết hạn 21/12/2026
🗓️ Kỳ: 12 tháng → 6 tháng
💰 Số tiền: 336.000 đ
📅 Hết hạn: 23/06/2027
📧 Email người mua: l***@icloud.com
⏰ Thời gian: 23/12/2026 15:51:40 (VN)
```

**Mẫu 8. Đổi kỳ Doanh nghiệp 6 → 12 tháng kèm tăng người dùng trong cùng đơn, người mua đăng ký bằng Email**

```
🌐 Môi trường: Production
🗓️ KHÁCH ĐỔI KỲ GÓI
🏢 Company:
    "companyId": 305,
    "name": "NoiThat_Viet"
📦 Gói: Doanh nghiệp
🗓️ Kỳ: 6 tháng → 12 tháng
👥 Người dùng: 4 → 6
💾 Dung lượng: 60 GB
💰 Số tiền: 12.150.000 đ
📅 Hết hạn: 15/03/2028
📧 Email người mua: n***@gmail.com
⏰ Thời gian: 15/03/2027 14:20:11 (VN)
```

**Mẫu 9. Hạ gói Đội nhóm → Cá nhân sau khi hết hạn, người mua đăng ký bằng SĐT**

```
🌐 Môi trường: Production
⬇️ KHÁCH HẠ GÓI
🏢 Company:
    "companyId": 243,
    "name": "Gopany_AVZ"
📦 Gói: Đội nhóm → Cá nhân
⏳ Gói trước: Đội nhóm, hết hạn 21/12/2026
🗓️ Kỳ: 6 tháng
💰 Số tiền: 112.000 đ
📅 Hết hạn: 23/06/2027
📱 Số điện thoại người mua: *******678
⏰ Thời gian: 23/12/2026 15:51:40 (VN)
```

**Mẫu 10. Doanh nghiệp mua thêm người dùng, người mua đăng ký bằng Email**

```
🌐 Môi trường: Production
➕ KHÁCH MUA THÊM NGƯỜI DÙNG / DUNG LƯỢNG
🏢 Company:
    "companyId": 305,
    "name": "NoiThat_Viet"
📦 Gói: Doanh nghiệp
🗓️ Kỳ: 12 tháng
👥 Người dùng: 4 → 6
💾 Dung lượng: 60 GB
💰 Số tiền: 3.250.000 đ
📅 Hết hạn: 15/03/2028
📧 Email người mua: n***@gmail.com
⏰ Thời gian: 15/03/2027 14:20:11 (VN)
```

**Mẫu 11. Doanh nghiệp mua thêm dung lượng, người mua đăng ký bằng Google**

```
🌐 Môi trường: Production
➕ KHÁCH MUA THÊM NGƯỜI DÙNG / DUNG LƯỢNG
🏢 Company:
    "companyId": 305,
    "name": "NoiThat_Viet"
📦 Gói: Doanh nghiệp
🗓️ Kỳ: 12 tháng
👥 Người dùng: 4
💾 Dung lượng: 60 GB → 100 GB
💰 Số tiền: 2.850.000 đ
📅 Hết hạn: 15/03/2028
📧 Email người mua: t***@gmail.com
⏰ Thời gian: 15/03/2027 14:20:11 (VN)
```

**Mẫu 12. Doanh nghiệp mua thêm cả người dùng và dung lượng, người mua đăng ký bằng SĐT**

```
🌐 Môi trường: Production
➕ KHÁCH MUA THÊM NGƯỜI DÙNG / DUNG LƯỢNG
🏢 Company:
    "companyId": 305,
    "name": "NoiThat_Viet"
📦 Gói: Doanh nghiệp
🗓️ Kỳ: 12 tháng
👥 Người dùng: 4 → 6
💾 Dung lượng: 60 GB → 100 GB
💰 Số tiền: 3.600.000 đ
📅 Hết hạn: 15/03/2028
📱 Số điện thoại người mua: *******678
⏰ Thời gian: 15/03/2027 14:20:11 (VN)
```

**Mẫu 13. Nâng gói với ưu đãi tháng đầu, người mua đăng ký bằng Email**

```
🌐 Môi trường: Production
🚀 KHÁCH NÂNG CẤP GÓI
🏢 Company:
    "companyId": 864,
    "name": "MyPham_Tam"
📦 Gói: Miễn phí → Cá nhân
🗓️ Kỳ: 1 tháng (ưu đãi lần đầu)
💰 Số tiền: 19.000 đ
📅 Hết hạn: 21/01/2027
📧 Email người mua: n***@gmail.com
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```

**Mẫu 14. Nâng gói 6 tháng kèm 1 tháng ưu đãi, người mua đăng ký bằng SĐT**

```
🌐 Môi trường: Production
🚀 KHÁCH NÂNG CẤP GÓI
🏢 Company:
    "companyId": 518,
    "name": "Shop_HoaMai"
📦 Gói: Miễn phí → Đội nhóm
🗓️ Kỳ: 6 tháng + 1 tháng ưu đãi
💰 Số tiền: 336.000 đ
📅 Hết hạn: 21/07/2027
📱 Số điện thoại người mua: *******678
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```

**Mẫu 15. Gói trả phí hết hạn, chủ workspace đăng ký bằng SĐT**

```
🌐 Môi trường: Production
⌛ GÓI HẾT HẠN
🏢 Company:
    "companyId": 243,
    "name": "Gopany_AVZ"
📦 Gói: Đội nhóm
🗓️ Kỳ: 12 tháng
📅 Hết hạn: 21/06/2027
📱 Số điện thoại chủ workspace: *******678
⏰ Thời gian: 22/06/2027 08:00:05 (VN)
```

**Mẫu 16. Gói tặng từ mã ưu đãi hết hạn, chủ workspace đăng ký bằng Email**

```
🌐 Môi trường: Production
⌛ GÓI HẾT HẠN
🏢 Company:
    "companyId": 1027,
    "name": "ThoiTrang_Linh"
📦 Gói: Cá nhân
📅 Hết hạn: 20/01/2027
🎁 Nguồn gói: Mã ưu đãi
📧 Email chủ workspace: t***@gmail.com
⏰ Thời gian: 21/01/2027 08:00:03 (VN)
```

**Mẫu 17. Gói nội bộ đặt hết hạn, chủ workspace đăng ký bằng SĐT**

```
🌐 Môi trường: Production
⌛ GÓI HẾT HẠN
🏢 Company:
    "companyId": 243,
    "name": "Gopany_AVZ"
📦 Gói: Đội nhóm
📅 Hết hạn: 30/06/2027
🎁 Nguồn gói: Nội bộ đặt
📱 Số điện thoại chủ workspace: *******678
⏰ Thời gian: 01/07/2027 08:00:04 (VN)
```

**Mẫu 18. Gia hạn sau gói nội bộ đặt, người mua đăng ký bằng SĐT**

```
🌐 Môi trường: Production
🔁 KHÁCH GIA HẠN GÓI
🏢 Company:
    "companyId": 243,
    "name": "Gopany_AVZ"
📦 Gói: Đội nhóm
⏳ Gói trước: Đội nhóm (nội bộ đặt), hết hạn 30/06/2027
🗓️ Kỳ: 12 tháng
💰 Số tiền: 9.767.800 đ
📅 Hết hạn: 02/07/2028
📱 Số điện thoại người mua: *******678
⏰ Thời gian: 02/07/2027 10:15:30 (VN)
```

**Mẫu 19. Gia hạn Doanh nghiệp sau hết hạn, giảm người dùng 6 → 4, người mua đăng ký bằng Email**

```
🌐 Môi trường: Production
🔁 KHÁCH GIA HẠN GÓI
🏢 Company:
    "companyId": 305,
    "name": "NoiThat_Viet"
📦 Gói: Doanh nghiệp
⏳ Gói trước: Doanh nghiệp, hết hạn 15/03/2028
🗓️ Kỳ: 12 tháng
👥 Người dùng: 6 → 4
💾 Dung lượng: 60 GB
💰 Số tiền: 9.408.000 đ
📅 Hết hạn: 17/03/2029
📧 Email người mua: n***@gmail.com
⏰ Thời gian: 17/03/2028 09:05:42 (VN)
```

**Mẫu 20. Mua tiếp Cá nhân 6 tháng sau tháng ưu đãi, người mua đăng ký bằng Google**

```
🌐 Môi trường: Production
🗓️ KHÁCH ĐỔI KỲ GÓI
🏢 Company:
    "companyId": 864,
    "name": "MyPham_Tam"
📦 Gói: Cá nhân
🗓️ Kỳ: 1 tháng (ưu đãi lần đầu) → 6 tháng
💰 Số tiền: 112.000 đ
📅 Hết hạn: 21/07/2027
📧 Email người mua: t***@gmail.com
⏰ Thời gian: 21/01/2027 11:02:18 (VN)
```


12. # *Definition of Done*

* Tất cả Functional Requirements và Business Rule trong tài liệu đã được thực hiện.
* Tất cả Acceptance Criteria đã được kiểm thử và đạt.
* Channel chung "Thông báo - Khách thay đổi gói" đã được tạo, để Private, đã thêm thành viên Sale/CS; cả 4 môi trường đều gửi được tin vào channel với đúng dòng Môi trường.
* Job Hết hạn chạy hằng ngày trên cả 4 môi trường và không đổi trạng thái workspace.
* Luồng mua gói, thanh toán, kích hoạt và hết hạn gói vẫn hoạt động đúng như trước khi có bot.
* PO đã nghiệm thu trên môi trường staging.


13. # *Change Log*

| Version | Date | Description / Change | Reason |
|---------|------|----------------------|--------|
| 1.1     | 22/12/2026 | Che SĐT/email giống NR Khách hàng mới đăng ký (BR-07); thêm thông tin Company (companyId, name) của workspace đang đổi gói vào tin (BR-12), cập nhật mẫu tin, AC, sequence diagram | Theo yêu cầu PM |
| 1.2     | 22/12/2026 | **Cách xác định loại tin** (BR-01, BR-14, FR-01 → FR-04, FR-06): so với gói trả phí gần nhất thay vì gói đang dùng, nên mua lại sau khi hết hạn được tính là Gia hạn/Đổi kỳ/Hạ gói/Nâng gói, không phải "Nâng gói từ Miễn phí". Xét Mua thêm trước Gia hạn | Theo câu hỏi của dev, PO đã chốt |
| 1.2     | 22/12/2026 | **Hạ gói** (FR-04, BR-01): chỉ xảy ra khi khách mua gói trả phí thấp hơn sau khi gói cũ hết hạn. Bỏ trường hợp khách tự hạ về Miễn phí | Theo câu hỏi của dev, PO đã chốt |
| 1.2     | 22/12/2026 | **Mua thêm** (FR-06, BR-05, BR-06): khách mua lại gói Doanh nghiệp cùng kỳ với số lượng lớn hơn; kỳ và ngày hết hạn tính lại từ ngày mua (trước đây giữ nguyên ngày hết hạn); số tiền đã trừ phần còn lại của gói cũ | Theo câu hỏi của dev, PO đã chốt |
| 1.2     | 22/12/2026 | **Hết hạn** (FR-05, FR-11, BR-15): tin gửi qua Job chạy hằng ngày lúc 08:00 (VN) thay vì gửi khi hệ thống đưa về Miễn phí; Job chỉ gửi tin, không đổi trạng thái workspace, không chạy bù. Tiêu đề đổi từ "⌛ GÓI HẾT HẠN - VỀ MIỄN PHÍ" thành "⌛ GÓI HẾT HẠN" | Theo câu hỏi của dev, PO đã chốt |
| 1.2     | 22/12/2026 | **Kỳ ưu đãi** (BR-13): thêm "1 tháng (ưu đãi lần đầu)" và "6 tháng + 1 tháng ưu đãi" | Theo câu hỏi của dev, PO đã chốt |
| 1.2     | 22/12/2026 | **Gói tặng từ mã ưu đãi** (FR-10, BR-14, BR-15): không gửi tin lúc được tặng, chỉ gửi khi gói tặng hết hạn; không tính là gói trả phí gần nhất | Theo câu hỏi của dev, PO đã chốt |
| 1.2     | 22/12/2026 | **Đơn do nội bộ xử lý** (FR-08, FR-09): nội bộ kích hoạt đúng đơn khách đã tạo thì vẫn gửi tin; nội bộ tạo đơn mới, đổi gói, tặng gói hoặc thêm số lượng hộ thì không gửi. Không gửi tin cho đơn chuyển tiền sau khi mã QR hết hạn (FR-07) | Theo câu hỏi của dev, PO đã chốt |
| 1.2     | 22/12/2026 | **Thông tin liên hệ** (BR-07): ghi rõ là của người mua (tin có giao dịch) hoặc của chủ workspace (tin Hết hạn) | Theo câu hỏi của dev, PO đã chốt |
| 1.2     | 22/12/2026 | **Các dòng trong tin** (BR-03, BR-04, BR-08): thêm dòng "⏳ Gói trước" và "🎁 Nguồn gói"; tin Hết hạn có thêm Kỳ, ngày hết hạn và số lượng gói Doanh nghiệp; tin Mua thêm có thêm Kỳ và luôn hiện cả Người dùng, Dung lượng | Theo câu hỏi của dev, PO đã chốt |
| 1.2     | 22/12/2026 | **Phạm vi** (mục 2): đưa ra ngoài phạm vi gói mua qua App Store / Google Play, giảm số lượng giữa kỳ (chờ dev xác nhận), tự hạ gói hoặc đổi sang kỳ ngắn hơn khi gói còn hạn | Theo câu hỏi của dev, PO đã chốt |
| 1.2     | 22/12/2026 | **Cập nhật theo các thay đổi trên:** Objectives, Definitions, Actors, Preconditions, Non-functional, Sequence Diagram, Definition of Done. Đánh số lại FR (FR-08 cũ → FR-09, FR-09 cũ → FR-12), AC (21 → 33) và mẫu tin (12 → 16) | Theo câu hỏi của dev, PO đã chốt |
| 1.3     | 22/12/2026 | **Kỳ của gói tặng** (BR-03): tin Hết hạn không hiển thị dòng Kỳ nếu là gói tặng từ mã ưu đãi | Thống nhất BR-03 với Mẫu 16 |
| 1.3     | 10:58 am 22/12/2026 | **Gói trả phí gần nhất** (định nghĩa, BR-14): ~~gói trả phí; gói tặng từ mã ưu đãi không tính~~ → gói trả phí hoặc gói nội bộ đặt; gói tặng từ mã ưu đãi và tháng ưu đãi 0đ không tính | Theo câu hỏi của dev, PO đã chốt |
| 1.3     | 10:58 am 22/12/2026 | **Gói nội bộ đặt** (FR-05, FR-09, BR-03, BR-04): ~~không gửi tin~~ → không gửi lúc đặt; khi hết hạn gửi tin Hết hạn không có dòng Kỳ, có "🎁 Nguồn gói: Nội bộ đặt"; tin mua sau đó ghi "⏳ Gói trước: {gói} (nội bộ đặt)" | Theo câu hỏi của dev, PO đã chốt |
| 1.3     | 10:58 am 22/12/2026 | **BR-01 Gia hạn, Đổi kỳ:** ~~Gia hạn: cùng gói, cùng kỳ~~ → thêm cùng gói với gói nội bộ đặt (không xét kỳ, không xét Đổi kỳ); gói Doanh nghiệp mua lại sau hết hạn có thể giảm số lượng | Theo câu hỏi của dev, PO đã chốt |
| 1.3     | 10:58 am 22/12/2026 | **BR-15 Job Hết hạn:** ~~bỏ qua Company đã mua gói trả phí mới~~ → bỏ qua Company đang có gói còn hạn tại lúc Job chạy, bất kể ai kích hoạt | Theo câu hỏi của dev, PO đã chốt |
| 1.3     | 10:58 am 22/12/2026 | **BR-13 Kỳ:** thêm "1 tháng (ưu đãi lần đầu) → 6 tháng" là Đổi kỳ; tháng ưu đãi 0đ coi như gói tặng | Theo câu hỏi của dev, PO đã chốt |
| 1.3     | 10:58 am 22/12/2026 | **Out of Scope:** ~~giảm số người dùng/dung lượng giữa kỳ (chờ dev xác nhận)~~ → không có tin cho việc giảm khi gói còn hạn vì hệ thống không cho phép; thêm AC giảm sau hết hạn, 4 mẫu tin mới (Mẫu 17 → 20), AC đánh lại số | Theo câu hỏi của dev, PO đã chốt |
| 1.4     | 11:09 am 22/12/2026 | **Tháng ưu đãi 0đ** (định nghĩa Gói trả phí gần nhất, BR-13, BR-14): bỏ các câu nói về tháng ưu đãi 0đ; bỏ AC-24, các AC khác giữ nguyên số | Không xảy ra: admin bắt giá ưu đãi tối thiểu 1.000đ, hệ thống không cho mua đơn 0đ |