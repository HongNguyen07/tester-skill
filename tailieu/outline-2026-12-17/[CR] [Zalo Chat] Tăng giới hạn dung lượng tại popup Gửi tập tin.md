<!-- nguồn: https://docs.gopany.tech/doc/cr-zalo-chat-tang-gioi-han-dung-luong-tai-popup-gui-tap-tin-Gj4lIt6OqM | id 44e1656f-a958-4ff7-800c-1a6f01e6c59b | updatedAt 2026-12-16T01:49:46.139Z | tải 2026-12-17 -->

| **Change Request** |     |     |     |
|:---------------|:----|:----|:----|
| Feature        | \[Zalo Chat\]<br>Tăng giới hạn dung lượng tại popup Gửi tập tin | ID  |     |
| Requested by   | BA - Nguyễn Thị Phương Thảo | Date | 14/12/2026 |
| Priority       | Medium |     |     |
| Status         | Approved |     |     |
| Written by     | BA - Nguyễn Thị Phương Thảo |     |     |

## 1. Current Situation

Tại popup Gửi tập tin trong hội thoại Zalo Chat, tổng dung lượng tối đa mỗi lần tải lên là 25 MB, dung lượng tối đa của một tệp là 5 MB. Mô tả trong vùng kéo thả ghi "tối đa 5MB". Khi user chọn tệp vượt giới hạn, popup hiển thị inline message ngay dưới vùng kéo thả.

*Note: Tổng dung lượng mỗi lần tải lên là tổng dung lượng của các tệp user chọn để gửi cùng nhau, kể cả khi user thêm tệp qua nhiều lần chọn trong cùng popup.*

## 2. Expectation

| Mục tiêu | Nội dung |
|:---------|:---------|
| Tăng dung lượng tệp được phép tải lên | Cho phép tổng dung lượng mỗi lần tải lên ≤ 30 MB và dung lượng mỗi tệp tải lên ≤ 25 MB. User xem được cả hai giới hạn ngay tại popup Gửi tập tin. |

## 3. Scope of Work

### 3.1. In Scope

* Điều chỉnh giới hạn dung lượng tại popup Gửi tập tin cho cả hai thao tác chọn tệp từ thiết bị và kéo thả tệp.
* Cập nhật mô tả trong vùng kéo thả và số MB trong inline message báo vượt giới hạn dung lượng.

*Note: Giữ nguyên logic nghiệp vụ hiện tại của luồng gửi tập tin, gồm quyền gửi, định dạng được phép, thao tác thêm/gỡ tệp, trạng thái nút Gửi, cách xử lý khi chọn cùng lúc tệp hợp lệ và tệp lỗi, thứ tự báo lỗi và xử lý kết quả gửi. Giữ cách hiển thị inline message ngay dưới vùng kéo thả tại thời điểm chọn tệp theo logic hiện tại của hệ thống.*

### 3.2. Out of Scope

* Không bổ sung định dạng tệp được phép tải lên.
* Không áp dụng giới hạn mới cho luồng gửi ảnh, dán ảnh, gửi video và đính kèm tệp trong tin nhắn mẫu.

## 4. Change Details

| ID  | Current Behavior | New Behavior | Reason |
|:----|:-----------------|:-------------|:-------|
| CR-01 | Hiện tại, Zalo Chat cho phép tải tệp lên với hai giới hạn:<br>• Tổng dung lượng tối đa mỗi lần tải lên là 25 MB.<br>• Dung lượng tối đa của một tệp là 5 MB. | Nới giới hạn dung lượng tệp được tải lên:<br>• Tổng dung lượng mỗi lần tải lên ≤ 30 MB.<br>• Dung lượng mỗi tệp tải lên ≤ 25 MB.<br><br>Điều chỉnh mô tả tại popup Gửi tập tin:<br>• Từ "Chỉ chấp nhận các tệp tài liệu: .PDF, .DOC, .DOCX, .XLS, .XLSX, .PPT, .PPTX, .TXT, .ZIP, .RAR, tối đa 5MB."<br>• Thành "Chỉ chấp nhận các tệp tài liệu: .PDF, .DOC, .DOCX, .XLS, .XLSX, .PPT, .PPTX, .TXT, .ZIP, .RAR. Tối đa 25 MB mỗi tệp. Tổng dung lượng tối đa 30 MB mỗi lần tải lên." | User gửi được tài liệu lớn hơn 5 MB và có thể gửi nhiều tài liệu với tổng dung lượng đến 30 MB trong cùng một lần. |

## 5. User Flow

### UF-01. Gửi tập tin trong hội thoại

**Description:** User thêm tệp vào popup Gửi tập tin, kiểm tra danh sách chờ gửi và gửi các tệp vào hội thoại đang mở.

| Step | User Action | System Response |
|:-----|:------------|:----------------|
| 1    | Mở popup Gửi tập tin trong hội thoại. | Hiển thị vùng chọn, kéo thả tệp cùng mô tả về định dạng và hai giới hạn dung lượng. |
| 2    | Thêm tệp vào popup (chọn từ thiết bị, kéo thả). | Hệ thống kiểm tra dung lượng từng tệp và tổng dung lượng của lần tải lên ngay khi user thêm tệp.<br><br>\[1\] Từng tệp ≤ 25 MB và tổng ≤ 30 MB: hiển thị các tệp hợp lệ trong danh sách chờ gửi.<br><br>\[2\] Chỉ vượt giới hạn mỗi tệp: hiển thị inline message báo tệp vượt 25 MB ngay dưới vùng kéo thả. Tệp vượt giới hạn không được thêm vào danh sách chờ gửi.<br><br>\[3\] Chỉ vượt giới hạn tổng: hiển thị inline message báo tổng dung lượng vượt 30 MB ngay dưới vùng kéo thả.<br><br>\[4\] Vượt đồng thời hai giới hạn: hiển thị inline message ngay dưới vùng kéo thả theo thứ tự báo lỗi hiện tại của hệ thống. |
| 3    | Bấm Gửi.    | Khi gửi thành công, các tệp đã gửi hiển thị trong hội thoại. Khi gửi thất bại, hệ thống hiển thị thông báo theo luồng gửi hiện tại. |
|      | **Dòng sự kiện phụ** |                 |
| 2a   | Chọn thêm tệp khi popup đã có tệp chờ gửi. | Cộng dung lượng các tệp vừa chọn với dung lượng các tệp đang chờ gửi. Nếu từng tệp ≤ 25 MB và tổng ≤ 30 MB, thêm các tệp hợp lệ vào danh sách. Nếu vượt giới hạn dung lượng, hiển thị inline message tương ứng ngay dưới vùng kéo thả. |
| 2b   | Gỡ một tệp trước khi gửi. | Xóa tệp khỏi danh sách chờ gửi. Lần chọn tiếp theo chỉ tính dung lượng của các tệp còn lại và các tệp vừa chọn. |
| 2c   | Bấm Hủy trước khi gửi. | Đóng popup. Các tệp trong lượt này chưa được gửi vào hội thoại. |

## 6. Business Rules

| ID  | Nội dung | Mô tả |
|:----|:---------|:------|
| BR-01 | Điều kiện dung lượng khi tải tệp lên | Hệ thống kiểm tra đồng thời hai điều kiện khi user thêm tệp vào popup:<br>• Dung lượng mỗi tệp tải lên ≤ 25 MB.<br>• Tổng dung lượng mỗi lần tải lên ≤ 30 MB.<br>Khi cả hai điều kiện đều thoả mãn, hệ thống thêm các tệp đúng định dạng vào danh sách chờ gửi. Giới hạn này bao gồm trường hợp một tệp đúng 25 MB và trường hợp tổng đúng 30 MB. |
| BR-02 | Tính tổng dung lượng | Khi user thêm tệp, cộng dung lượng các tệp vừa chọn với dung lượng các tệp đang chờ gửi. Tệp đã gỡ khỏi popup không tính vào tổng. Khi bắt đầu lượt gửi mới, hệ thống tính tổng riêng cho lượt đó. |
| BR-03 | Inline message khi vượt dung lượng | Ngay khi user chọn tệp, hệ thống hiển thị inline message dưới vùng kéo thả theo logic hiện tại:<br>\[1\] Chỉ vượt giới hạn mỗi tệp: hiển thị`Tệp: "{Tên tệp}" vượt quá kích thước tối đa là 25 MB`. Tệp vượt giới hạn không được thêm vào danh sách chờ gửi.<br>\[2\] Chỉ vượt giới hạn tổng: hiển thị inline message báo vượt tổng dung lượng mỗi lần tải lên theo mẫu hiện tại, với giới hạn 30 MB.<br>\[3\] Vượt đồng thời hai giới hạn: hiển thị lỗi theo thứ tự hiện tại của hệ thống. Khi user chọn lẫn tệp hợp lệ và tệp lỗi, các tệp còn lại được xử lý theo logic hiện tại của popup. |

## 7. Acceptance Criteria

| ID  | Scenarios | Given | When | Then |
|:----|:----------|:------|:-----|:-----|
| AC-01 | Mô tả tại popup Gửi tập tin | User đang mở hội thoại Zalo Chat. | User mở popup Gửi tập tin. | Trong vùng kéo thả, sau danh sách định dạng hiện tại, hiển thị "Tối đa 25 MB mỗi tệp. Tổng dung lượng tối đa 30 MB mỗi lần tải lên." |
| AC-02 | Tải lên một tệp | Popup Gửi tập tin đang trống. | \[1\]. User chọn một tệp có dung lượng < 25 MB.<br><br>\[2\]. User chọn một tệp có dung lượng = 25 MB.<br><br>\[3\]. User chọn một tệp có dung lượng > 25 MB. | \[1\]. Hệ thống kiểm tra dung lượng và hiển thị tệp trong danh sách chờ gửi.<br><br>\[2\]. Hệ thống kiểm tra dung lượng và hiển thị tệp 25 MB trong danh sách chờ gửi.<br><br>\[3\]. Hệ thống kiểm tra dung lượng, hiển thị inline message ngay dưới vùng kéo thả tại thời điểm chọn. Tệp không xuất hiện trong danh sách chờ gửi. Nếu tệp đồng thời vượt tổng 30 MB, áp dụng thứ tự báo lỗi hiện tại. |
| AC-03 | Tổng dung lượng mỗi lần tải lên | Popup đang trống. Dung lượng từng tệp ≤ 25 MB. | \[1\]. User chọn các tệp có tổng dung lượng < 30 MB.<br><br>\[2\]. User chọn các tệp có tổng dung lượng = 30 MB.<br><br>\[3\]. User chọn các tệp có tổng dung lượng > 30 MB. | \[1\]. Hệ thống kiểm tra từng tệp và tổng dung lượng, sau đó hiển thị toàn bộ tệp đã chọn trong danh sách chờ gửi.<br><br>\[2\]. Hệ thống kiểm tra từng tệp và tổng dung lượng, sau đó hiển thị toàn bộ tệp của lượt tải lên đúng 30 MB trong danh sách chờ gửi.<br><br>\[3\]. Ngay khi user chọn tệp, hệ thống hiển thị inline message báo vượt tổng dung lượng tối đa 30 MB dưới vùng kéo thả. |
| AC-04 | Thêm tệp, gỡ tệp và bắt đầu lượt gửi mới | \[1\]. Popup đã có tệp chờ gửi. Tệp user chuẩn bị thêm có dung lượng ≤ 25 MB.<br><br>\[2\]. Danh sách chờ gửi có tổng dung lượng đúng 30 MB.<br><br>\[3\]. User đã gửi thành công các tệp có tổng dung lượng 30 MB. | \[1\]. User kéo thả thêm tệp khiến tổng dung lượng vượt 30 MB.<br><br>\[2\]. User gỡ một tệp, thêm một tệp khác cùng dung lượng rồi bấm Gửi.<br><br>\[3\]. User mở lại popup, chọn một tệp 25 MB rồi bấm Gửi. | \[1\]. Hệ thống tính cả dung lượng các tệp đang chờ gửi và hiển thị inline message báo vượt tổng dung lượng tối đa 30 MB ngay dưới vùng kéo thả.<br><br>\[2\]. Sau khi gỡ, tệp cũ biến mất khỏi danh sách. Khi user thêm tệp mới, hệ thống tính tổng trên các tệp còn lại cùng tệp mới và hiển thị tệp mới trong danh sách chờ gửi. Khi gửi thành công, hội thoại hiển thị đúng các tệp trong danh sách này.<br><br>\[3\]. Hệ thống tính tổng của lượt mới là 25 MB và hiển thị tệp trong danh sách chờ gửi. Khi gửi thành công, tệp hiển thị trong hội thoại. |

## 8. Change Log

| Version | Date | Nội dung thay đổi | Reason |
|:--------|:-----|:------------------|:-------|
|         |      |                   |        |