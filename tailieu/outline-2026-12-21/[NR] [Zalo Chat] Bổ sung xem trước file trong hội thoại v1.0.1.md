<!-- nguồn: https://docs.gopany.tech/doc/nr-zalo-chat-bo-sung-xem-truoc-file-trong-hoi-thoai-JZB3DfwbKX | id 4af11ee6-f90c-4f40-b8c8-982a49b251e3 | updatedAt 2026-12-17T18:07:25.226Z | tải 2026-12-21 -->

| Request |     |     |     |
|---------|-----|-----|-----|
| Feature | \[Zalo Chat\]<br>Bổ sung xem trước file trong hội thoại | ID  | ZC-008 |
| Requested by | Mingi - Khách hàng | Date | 19/11/2026 |
| Priority | Medium |     |     |
| Status  | Approved |     |     |
| Written by | BA - Nguyễn Thị Phương Thảo | Supervised by | BA - Nguyễn Thị Phương Thảo |

 

## 1. Business Objective

Hiện tại, Zalo Chat chưa hỗ trợ xem nội dung file trong hội thoại. Muốn kiểm tra nội dung file khách hàng gửi như hợp đồng, báo giá, chứng từ, ảnh chụp giấy tờ, user phải tải file về máy, mở bằng phần mềm khác rồi quay lại hội thoại. File tải về tiếp tục nằm lại trên máy dùng chung.

Bổ sung xem trước file Word, Excel, PDF và ảnh `.jpg`, `.jpeg`, `.png` gửi dạng file ngay tại hội thoại trên Zalo Chat, giúp user kiểm tra nội dung file mà không cần tải về và không rời hội thoại đang xử lý. Nội dung xem trước hiển thị như file gốc. File chưa hỗ trợ xem trước giữ nguyên hành vi tải xuống hiện tại.

 

## 2. Scope of Work

### 2.1. In Scope

Áp dụng tại màn Hội thoại trên web máy tính, cho hội thoại cá nhân và hội thoại nhóm của mọi tài khoản Zalo đang liên kết mà user xem được theo phân quyền hiện tại.

* Điều chỉnh hành vi click thẻ file đủ điều kiện xem trước trong khung chat từ tải file về máy sang mở Trình xem file.
* Bổ sung tooltip xem trước và trạng thái đang tải tại thẻ file đủ điều kiện xem trước trong khung chat.
* Bổ sung Trình xem file tại màn Hội thoại.
* Bổ sung xem trước file Word `.doc`, `.docx` và Excel `.xls`, `.xlsx` tại Trình xem file.
* Bổ sung xem trước file PDF `.pdf` tại Trình xem file.
* Bổ sung xem trước file ảnh định dạng `.jpg`, `.jpeg`, `.png` gửi dạng file tại Trình xem file.

*Note: Giữ nguyên logic nghiệp vụ hiện tại về gửi, hiển thị, tải tin nhắn file, toast tải file, giới hạn gửi file 5 MB, thu hồi/xóa tin nhắn (G003), phân quyền và phân công hội thoại (G002, G003), xem lịch sử khi tài khoản Zalo mất kết nối (G010), đồng bộ tin nhắn khi kết nối lại (G006, G031), hiển thị người gửi (NR Hiển thị người gửi và tên file trên danh sách hội thoại), các mức zoom và thao tác zoom bằng scroll, double click, kéo ảnh của trình xem ảnh (CR/NR Bổ sung thao tác và cải thiện hiển thị trình xem ảnh), ngoại trừ các thay đổi được mô tả trong New Request này.*

### 2.2. Out of Scope

* Không hỗ trợ xem trước file ảnh định dạng `.gif`, `.webp`, `.heic` và các định dạng ảnh khác ngoài `.jpg`, `.jpeg`, `.png`.
* Không hỗ trợ xem trước file `.ppt`, `.pptx`, `.txt`, `.zip`, `.rar`, video, audio và các đuôi file khác không có trong Bảng điều kiện xem trước.
* Không hỗ trợ xem trước file tại mục Tài liệu của Panel Thông tin, popup tin ghim, phần trích dẫn khi trả lời, dòng tin nhắn trên danh sách hội thoại, kết quả tìm kiếm.
* Không hỗ trợ sửa, in, chia sẻ file tại Trình xem file.
* Không hỗ trợ tìm kiếm nội dung trong file tại Trình xem file.
* Không hỗ trợ chuyển qua lại giữa các file tại Trình xem file.
* Không hỗ trợ xoay ảnh dạng file tại Trình xem file.
* Không hỗ trợ xem trước file trên app Gopany mobile.
* Không lưu lịch sử user đã xem trước file.

 

## 3. Definition

| STT | Khái niệm | Định nghĩa nghiệp vụ |
|-----|-----------|----------------------|
| 1   | **Thẻ file** | Thành phần hiển thị tin nhắn file trong khung chat, gồm icon loại file, tên file kèm đuôi, dung lượng và icon Tải xuống. |
| 2   | **Ảnh dạng file** | Ảnh `.jpg`, `.jpeg`, `.png` được gửi bằng chức năng gửi tệp từ app Zalo, hiển thị trong khung chat dưới dạng thẻ file. Khác tin ảnh gửi qua mục ảnh, tin ảnh hiển thị ảnh trực tiếp trong khung chat. |
| 3   | **Trình xem file** | Lớp hiển thị phủ toàn màn Hội thoại, mở khi user click thẻ file đủ điều kiện xem trước. Trình xem file hiển thị nội dung file Word, Excel, PDF, ảnh `.jpg`, `.jpeg`, `.png` ở chế độ chỉ xem. |
| 4   | **Bộ xem Microsoft** | Dịch vụ xem tài liệu trực tuyến của Microsoft, được nhúng vào Trình xem file để hiển thị file Word, Excel. |
| 5   | **Thư viện PDF.js** | Thư viện mã nguồn mở đọc và hiển thị file PDF ngay trên trình duyệt của user. File PDF không gửi ra hệ thống bên ngoài. |

 

## 4. Request

| ID  | Current Behavior | New Behavior | Reason |
|-----|------------------|--------------|--------|
| NR-01 | User click thẻ file trong khung chat, hệ thống tải file về máy và hiển thị toast theo TOAST-01. | • File đủ điều kiện xem trước:<br>+ Hover thẻ file hiển thị tooltip "Nhấn để xem trước".<br>+ Click thẻ file mở Trình xem file tại hội thoại đang mở, không tải file về máy.<br>+ Click icon Tải xuống trên thẻ file tải file về máy và hiển thị toast theo TOAST-01.<br>• Trình xem file hiển thị nội dung file ở chế độ chỉ xem theo loại file:<br>+ Word, Excel: hiển thị bằng bộ xem Microsoft, giữ nội dung và định dạng như file gốc. Word cuộn qua các trang. Excel chuyển sheet, cuộn, click ô để xem nội dung ô, user không sửa được nội dung.<br>+ PDF: hệ thống dùng thư viện PDF.js đọc file ngay trên trình duyệt của user, không gửi file ra hệ thống bên ngoài. Các trang hiển thị xếp dọc trên nền tối. Thanh công cụ gồm ô chuyển trang, icon Thu nhỏ, icon Kính lúp, icon Phóng to.<br>+ Ảnh`.jpg`, `.jpeg`, `.png`: ảnh hiển thị căn giữa, vừa vùng nội dung, không lớn hơn kích thước gốc. User phóng to/thu nhỏ bằng cuộn chuột trên ảnh tại vị trí con trỏ, double click trên ảnh để chuyển giữa kích thước ban đầu và mức phóng to 1,5, click icon Thu nhỏ/Kính lúp/Phóng to tại thanh công cụ. Khi ảnh đã phóng to vượt vùng nội dung, user giữ chuột trái và kéo ảnh để xem phần bị khuất.<br>+ Thanh thông tin file gồm avatar người gửi, tên file, tên người gửi, thời gian gửi, dung lượng, icon Tải xuống, icon Đóng.<br>• Các định dạng file còn lại, file vượt ngưỡng dung lượng xem trước: giữ nguyên hành vi hiện tại. Hover thẻ file không hiển thị tooltip "Nhấn để xem trước". Click thẻ file, hệ thống tải file về máy và hiển thị toast theo TOAST-01. | User kiểm tra nội dung file ngay tại hội thoại, không phải tải file về máy rồi mở bằng phần mềm khác. |

 

## 5. UI Specification

*Note: Các bảng dưới mô tả thành phần UI được bổ sung, điều chỉnh trong New Request này. Các thành phần UI và logic còn lại giữ nguyên theo hệ thống hiện tại.*

### 5.1. Thẻ file trong khung chat

*Note: Thẻ file giữ cách hiển thị hiện tại. Bảng dưới chỉ mô tả thành phần thay đổi hành vi. File đủ điều kiện xem trước xác định theo Bảng điều kiện xem trước. Kết quả khi click vùng thẻ file theo Bảng xử lý khi click thẻ file.*

| ID  | Tên thành phần | Loại điều khiển | Mặc định | Mô tả |
|-----|----------------|-----------------|----------|-------|
| 1   | Vùng thẻ file  | Container       | Theo hiển thị hiện tại | Vùng thẻ gồm icon loại file, tên file, dung lượng, không gồm icon Tải xuống.<br>• Với file đủ điều kiện xem trước, hover vùng thẻ hiển thị tooltip "Nhấn để xem trước", con trỏ chuyển thành bàn tay. Click để mở Trình xem file.<br>• Với file không đủ điều kiện xem trước, tin đã gửi/đã nhận, hover vùng thẻ không hiển thị tooltip "Nhấn để xem trước". Click để tải file về máy và hiển thị toast theo TOAST-01.<br>• Với tin ở trạng thái Đang gửi/Lỗi gửi, hover vùng thẻ không hiển thị tooltip "Nhấn để xem trước". Thẻ file giữ hành vi hiện tại theo trạng thái tin. |
| 2   | Icon loại file | Icon            | Icon theo loại file | Khi user click vùng thẻ của file đủ điều kiện xem trước, icon loại file chuyển thành icon đang tải trong lúc hệ thống lấy file. Sau khi hệ thống lấy được file/không lấy được file, icon trở về icon loại file. |
| 3   | Icon Tải xuống | Icon Button     | Hiển thị | Tooltip giữ như hiện tại. Click để tải file về máy và hiển thị toast theo TOAST-01. Trình xem file không mở. Áp dụng cho mọi thẻ file. |

### 5.2. Trình xem file

*Note: Trình xem file mở khi user click vùng thẻ của file đủ điều kiện xem trước và hệ thống lấy được file. Trình xem file phủ toàn màn Hội thoại, gồm vùng nội dung ở phía trên và thanh thông tin file ở cạnh dưới. Màn Hội thoại phía sau giữ nguyên hội thoại đang mở, vị trí cuộn, nội dung đang soạn, trạng thái trả lời.* *Cách đóng Trình xem file:*

* *Click icon Đóng: đóng Trình xem file với mọi loại file.*
* *Nhấn Esc: với PDF, ảnh dạng file thì đóng Trình xem file, kể cả khi nội dung đang tải, đang hiển thị trạng thái lỗi, user đang nhập ô số trang. Với Word, Excel thì Trình xem file không đóng.*
* *Click vùng trống trong Trình xem file: Trình xem file không đóng.*

| ID  | Tên thành phần | Loại điều khiển | Mặc định | Mô tả |
|-----|----------------|-----------------|----------|-------|
| 1   | Vùng nội dung  | Container       | Theo loại file | Hiển thị nội dung file theo loại file:<br>• Word, Excel theo mục 5.3.<br>• PDF theo mục 5.4.<br>• Ảnh dạng file theo mục 5.5.<br>• Hệ thống không đọc được nội dung PDF, ảnh dạng file thì hiển thị theo mục 5.6. |
| 2   | Avatar người gửi | Image           | Avatar người gửi tin chứa file | Hiển thị avatar theo người gửi đang hiển thị của tin chứa file trong khung chat:<br>• Tin của khách hàng/thành viên nhóm: avatar của người gửi.<br>• Tin user gửi từ Zalo Chat: avatar của nhân sự gửi tin.<br>• Tin tài khoản Zalo đang liên kết gửi từ app Zalo: avatar của tài khoản Zalo đang liên kết.<br>User không click được avatar. |
| 3   | Tên file       | Text            | Tên file kèm đuôi | Hiển thị tên file đầy đủ kèm đuôi như trên thẻ file. Tên vượt độ rộng hiển thị thì truncate "...", hover hiển thị tooltip tên file đầy đủ. User không click được tên file. |
| 4   | Thông tin gửi  | Text            | `{Tên người gửi} - {Thời gian gửi} - {Dung lượng}` | • Tên người gửi: tin của khách hàng/thành viên nhóm hiển thị tên gợi nhớ, không có tên gợi nhớ thì hiển thị tên Zalo. Tin user gửi từ Zalo Chat hiển thị tên nhân sự gửi tin. Tin tài khoản Zalo đang liên kết gửi từ app Zalo hiển thị tên Zalo của tài khoản.<br>• Thời gian gửi: thời điểm gửi tin chứa file, không phải thời điểm đồng bộ, không phải thời điểm mở Trình xem file. Tin gửi trong ngày hiện tại hiển thị`Hôm nay lúc HH:mm`. Tin gửi trong ngày liền trước hiển thị `Hôm qua lúc HH:mm`. Tin gửi trước ngày liền trước hiển thị `dd/MM/yyyy lúc HH:mm`.<br>• Với tin chuyển tiếp có file, tên người gửi và thời gian gửi lấy theo tin chuyển tiếp trong hội thoại đang mở, không lấy theo tin gốc.<br>• Dung lượng: hiển thị dung lượng file. |
| 5   | Icon Tải xuống | Icon Button     | Enable   | Hover hiển thị tooltip "Lưu về máy". Click để tải file về máy và hiển thị toast theo TOAST-01. Trình xem file giữ nguyên nội dung, trang, sheet, mức zoom đang xem. |
| 6   | Icon Đóng      | Icon Button     | Enable   | Hover hiển thị tooltip "Đóng". Click để đóng Trình xem file và quay lại hội thoại đang mở. |

### 5.3. Vùng nội dung Word, Excel

*Note: Vùng nội dung nhúng bộ xem Microsoft. Thanh công cụ, cách hiển thị số trang, mức zoom, trạng thái đang tải và câu thông báo lỗi trong vùng nội dung thuộc bộ xem Microsoft. Gopany không chỉnh sửa các thành phần này, Microsoft có thể thay đổi các thành phần này mà không báo trước. Thanh thông tin file theo mục 5.2.*

| ID  | Tên thành phần | Loại điều khiển | Mặc định | Mô tả |
|-----|----------------|-----------------|----------|-------|
| 1   | Bộ xem Microsoft | Container       | Word ở trang đầu. Excel ở sheet mặc định của file | • Word: hiển thị đủ các trang của file. User cuộn dọc để xem các trang.<br>• Excel: user xem được các sheet của file, chuyển sheet, cuộn ngang và dọc, click ô để xem nội dung ô. User không sửa được nội dung ô.<br>• Nội dung và định dạng hiển thị như file gốc.<br>• Giao diện bộ xem hiển thị tiếng Việt. Thao tác sửa, tải, in, chia sẻ của bộ xem Microsoft không hiển thị.<br>• Bộ xem Microsoft không đọc được file thì vùng nội dung hiển thị thông báo lỗi của bộ xem. Hệ thống không hiển thị toast. |

### 5.4. Vùng nội dung PDF

*Note: Hệ thống dùng thư viện PDF.js đọc file ngay trên trình duyệt của user. Khi Trình xem file mở, vùng nội dung hiển thị icon đang tải ở giữa đến khi trang 1 hiển thị. Sau khi trang 1 hiển thị, các trang PDF xếp dọc, căn giữa vùng nội dung trên nền tối, ở trang 1, mức zoom 1. Khi user cuộn tới trang chưa hiển thị xong, vùng trang hiển thị khung trang trống, nội dung trang hiển thị khi tải xong. Thanh công cụ PDF nổi ở giữa cạnh dưới vùng nội dung, chỉ hiển thị sau khi trang 1 hiển thị và luôn hiển thị khi user cuộn qua các trang. Thao tác phóng to/thu nhỏ theo Bảng thao tác zoom.*

| ID  | Tên thành phần | Loại điều khiển | Mặc định | Mô tả |
|-----|----------------|-----------------|----------|-------|
| 1   | Vùng trang     | Container       | Trang 1, mức 1 | • User cuộn chuột không giữ Ctrl để cuộn dọc qua các trang. Mức zoom giữ nguyên.<br>• Khi trang rộng hơn vùng nội dung, vùng trang hiển thị thanh cuộn ngang. User cuộn ngang bằng thanh cuộn/giữ Shift và cuộn chuột. User không kéo trang bằng chuột.<br>• User bôi đen được chữ trên trang. Hệ thống không chặn copy chữ đã bôi đen. Trang PDF dạng ảnh scan không có chữ để bôi đen.<br>• Link có sẵn trong file PDF: click để mở link tại tab mới của trình duyệt. Trình xem file giữ nguyên trang, mức zoom đang xem.<br>• Ô nhập liệu có sẵn trong file PDF hiển thị như nội dung trang. User không nhập được vào ô nhập liệu.<br>• Chuột phải trên trang hiển thị menu mặc định của trình duyệt. Hệ thống không chặn menu này. |
| 2   | Nhãn Trang     | Text            | "Trang"  | Hiển thị cố định trước ô số trang. |
| 3   | Ô số trang     | Textbox         | 1        | Hiển thị số trang đang xem, cập nhật khi user cuộn qua các trang.<br>• Khi user nhập số từ 1 đến tổng số trang rồi nhấn Enter, hệ thống chuyển tới trang tương ứng và giữ mức zoom hiện tại.<br>• Khi user nhập số ngoài khoảng 1 đến tổng số trang/ký tự không phải số/để trống rồi nhấn Enter, ô số trang trở về số trang đang xem. Hệ thống không chuyển trang.<br>• Khi user rời khỏi ô số trang mà chưa nhấn Enter, ô số trang trở về số trang đang xem. Hệ thống không chuyển trang. |
| 4   | Tổng số trang  | Text            | "/ {Tổng số trang}" | Hiển thị tổng số trang của file PDF. |
| 5   | Icon Thu nhỏ   | Icon Button     | Enable   | Hover hiển thị tooltip "Thu nhỏ". Click để giảm một mức zoom, giữ trang đang xem.<br>• Icon chuyển sang trạng thái disable khi nội dung ở mức 0,5.<br>• Icon enable trở lại khi mức zoom lớn hơn 0,5. |
| 6   | Icon Kính lúp  | Icon Button     | Enable   | Hover hiển thị tooltip "Đặt lại thu phóng". Click để đưa nội dung về mức 1, giữ trang đang xem. |
| 7   | Icon Phóng to  | Icon Button     | Enable   | Hover hiển thị tooltip "Phóng to". Click để tăng một mức zoom, giữ trang đang xem.<br>• Icon chuyển sang trạng thái disable khi nội dung ở mức 4.<br>• Icon enable trở lại khi mức zoom nhỏ hơn 4. |

### 5.5. Vùng nội dung ảnh dạng file

*Note: Khi Trình xem file mở, vùng nội dung hiển thị icon đang tải ở giữa đến khi ảnh hiển thị. Sau khi ảnh hiển thị, ảnh căn giữa vùng nội dung trên nền tối, ở mức 1. Thanh công cụ ảnh nổi ở giữa cạnh dưới vùng nội dung, chỉ hiển thị sau khi ảnh hiển thị. Thao tác phóng to/thu nhỏ, kéo ảnh theo Bảng thao tác zoom.*

| ID  | Tên thành phần | Loại điều khiển | Mặc định | Mô tả |
|-----|----------------|-----------------|----------|-------|
| 1   | Ảnh            | Image           | Mức 1    | • Ảnh hiển thị theo chiều của file gốc. User không xoay được ảnh.<br>• User cuộn chuột trên ảnh để phóng to/thu nhỏ tại vị trí con trỏ. Cuộn chuột ngoài ảnh không thay đổi mức zoom.<br>• User double click trên ảnh để chuyển giữa mức 1 và mức 1,5.<br>• Khi ảnh đã phóng to vượt vùng nội dung, user giữ chuột trái trên ảnh và kéo để xem phần bị khuất. Trình xem file không đóng trong lúc giữ, kéo, thả chuột.<br>• Chuột phải trên ảnh hiển thị menu mặc định của trình duyệt. Hệ thống không chặn menu này. |
| 2   | Icon Thu nhỏ   | Icon Button     | Enable   | Hover hiển thị tooltip "Thu nhỏ". Click để giảm một mức zoom.<br>• Icon chuyển sang trạng thái disable khi ảnh ở mức 0,5.<br>• Icon enable trở lại khi mức zoom lớn hơn 0,5. |
| 3   | Icon Kính lúp  | Icon Button     | Enable   | Hover hiển thị tooltip "Đặt lại thu phóng". Click để đưa ảnh về mức 1, ảnh căn giữa vùng nội dung. |
| 4   | Icon Phóng to  | Icon Button     | Enable   | Hover hiển thị tooltip "Phóng to". Click để tăng một mức zoom.<br>• Icon chuyển sang trạng thái disable khi ảnh ở mức 4.<br>• Icon enable trở lại khi mức zoom nhỏ hơn 4. |

### 5.6. Trạng thái lỗi PDF, ảnh dạng file

*Note: Hiển thị giữa vùng nội dung khi hệ thống không đọc được nội dung PDF, ảnh dạng file do file hỏng/đổi đuôi/dung lượng 0 byte/PDF có mật khẩu, khi bộ hiển thị không tải tiếp được nội dung. Thanh công cụ PDF, thanh công cụ ảnh không hiển thị. Thanh thông tin file giữ nguyên theo mục 5.2. Hệ thống không yêu cầu nhập mật khẩu, không hiển thị toast.*

| ID  | Tên thành phần | Loại điều khiển | Mặc định | Mô tả |
|-----|----------------|-----------------|----------|-------|
| 1   | Icon lỗi       | Icon            | Hiển thị | Hiển thị phía trên tiêu đề lỗi. |
| 2   | Tiêu đề lỗi    | Text            | "Không thể xem trước file này" | Hiển thị cố định. |
| 3   | Mô tả lỗi      | Text            | "File có thể bị lỗi hoặc không đúng định dạng. Vui lòng tải xuống để kiểm tra." | Hiển thị dưới tiêu đề lỗi. |

 

## 6. Bảng quy tắc

### 6.1. Bảng điều kiện xem trước

*Note: Bảng dùng để xác định file đủ điều kiện xem trước trước khi user hover thẻ file. File đủ điều kiện xem trước khi thỏa mãn đồng thời:*

* *Đuôi file có trong bảng dưới. Đuôi file xác định theo tên file trên thẻ file, không phân biệt chữ hoa, chữ thường.*
* *Dung lượng file nằm trong ngưỡng của dòng tương ứng.*
* *Tin chứa file đã gửi/đã nhận, không ở trạng thái Đang gửi, Lỗi gửi.*

*File Word, Excel nằm trong ngưỡng nhưng bộ xem Microsoft không đọc được thì vùng nội dung hiển thị thông báo lỗi của bộ xem.*

| STT | Loại file | Đuôi file | Dung lượng được xem trước | Cách hiển thị |
|-----|-----------|-----------|---------------------------|---------------|
| 1   | Word      | `.doc`, `.docx` | `≤ 10 MB`                 | Bộ xem Microsoft |
| 2   | Excel     | `.xls`, `.xlsx` | `≤ 5 MB`                  | Bộ xem Microsoft |
| 3   | PDF       | `.pdf`    | `≤ 10 MB`                 | Thư viện PDF.js trên trình duyệt của user |
| 4   | Ảnh dạng file | `.jpg`, `.jpeg`, `.png` | `≤ 10 MB`                 | Trình duyệt của user |

### 6.2. Bảng xử lý khi click thẻ file

*Note: Bảng áp dụng khi user click vùng thẻ file. Click icon Tải xuống trên thẻ file luôn tải file về máy và hiển thị toast theo TOAST-01.*

| STT | Trường hợp | Điều kiện | Xử lý của hệ thống |
|-----|------------|-----------|--------------------|
| 1   | File không đủ điều kiện xem trước, tin đã gửi/đã nhận | Thỏa mãn một trong các điều kiện:<br>• Đuôi file không có trong Bảng điều kiện xem trước.<br>• Dung lượng file vượt ngưỡng tại Bảng điều kiện xem trước.<br>• Tin file không có dung lượng. | Tải file về máy theo logic tải hiện tại, hiển thị toast theo TOAST-01. Trình xem file không mở. |
| 2   | Tin chứa file chưa gửi xong | Tin ở trạng thái Đang gửi/Lỗi gửi | Giữ hành vi hiện tại của thẻ file theo trạng thái tin. Trình xem file không mở. |
| 3   | File đủ điều kiện xem trước, hệ thống lấy được file | Thỏa mãn đồng thời:<br>• File đủ điều kiện xem trước.<br>• Hệ thống lấy được file tại thời điểm click. | Trong lúc lấy file, icon loại file trên thẻ chuyển thành icon đang tải. Sau khi lấy được file, hệ thống mở Trình xem file tại hội thoại đang mở. Không mở tab mới, không tải file về máy. |
| 4   | File đủ điều kiện xem trước, hệ thống không lấy được file | Thỏa mãn đồng thời:<br>• File đủ điều kiện xem trước.<br>• Hệ thống không lấy được file do link file đã hết hạn/file không còn trên Zalo/lỗi kết nối/quá 15 giây kể từ khi user click mà hệ thống chưa lấy được file. | Trình xem file không mở. Icon trên thẻ trở về icon loại file. Hệ thống hiển thị toast theo TOAST-02 và tự tải file về máy theo logic tải hiện tại, không hiển thị thêm toast theo TOAST-01. |

### 6.3. Phóng to/thu nhỏ PDF, ảnh dạng file

*Note: Các mức zoom của PDF, ảnh dạng file: 0,5 → 0,75 → 1 → 1,25 → 1,5 → 2 → 3 → 4. Mức 1 là tỷ lệ hiển thị ban đầu khi mở Trình xem file. Ở mức n, nội dung hiển thị bằng n lần kích thước ở mức 1. Trình xem file không hiển thị phần trăm zoom.*

| STT | Thao tác | PDF | Ảnh dạng file |
|-----|----------|-----|---------------|
| 1   | Click icon Thu nhỏ/Phóng to | Chuyển một mức, giữ trang đang xem. | Chuyển một mức, lấy tâm vùng nội dung làm điểm zoom. |
| 2   | Giữ Ctrl và cuộn chuột | Mỗi nấc chuyển một mức, giữ trang đang xem. | Con trỏ nằm trên ảnh: mỗi nấc chuyển một mức, lấy vị trí con trỏ làm điểm zoom. Con trỏ nằm ngoài ảnh: mức zoom giữ nguyên. |
| 3   | Cuộn chuột không giữ Ctrl | Cuộn dọc qua các trang, mức zoom giữ nguyên. | Con trỏ nằm trên ảnh: mỗi nấc chuyển một mức, lấy vị trí con trỏ làm điểm zoom. Con trỏ nằm ngoài ảnh: mức zoom giữ nguyên. |
| 4   | Double click | Mức zoom giữ nguyên. | Ảnh ở mức 1 thì chuyển lên mức 1,5. Ảnh ở mức khác 1 thì chuyển về mức 1. Cả hai trường hợp lấy vị trí con trỏ làm điểm zoom. |
| 5   | Click icon Kính lúp | Chuyển về mức 1, giữ trang đang xem. | Chuyển về mức 1, ảnh căn giữa vùng nội dung. |
| 6   | Nội dung vượt vùng nội dung | User cuộn bằng thanh cuộn ngang, dọc. Giữ Shift và cuộn chuột để cuộn ngang. | User giữ chuột trái trên ảnh và kéo để xem phần bị khuất. Khi thả chuột, ảnh giữ vị trí vừa kéo và mức zoom hiện tại. |
| 7   | Thu nhỏ tại mức 0,5/phóng to tại mức 4 | Mức zoom, vị trí đang xem giữ nguyên. | Mức zoom, vị trí ảnh giữ nguyên. |

 

## 7. Business Rules

| ID  | Nội dung | Business Rule |
|-----|----------|---------------|
| BR-01 | Phạm vi xem trước | Xem trước chỉ áp dụng cho thẻ file trong khung chat của màn Hội thoại. Mục Tài liệu của Panel Thông tin, popup tin ghim, phần trích dẫn khi trả lời, dòng tin nhắn trên danh sách hội thoại, kết quả tìm kiếm giữ nguyên hành vi hiện tại. |
| BR-02 | Phạm vi xem trước | Xem trước áp dụng như nhau cho tin file nhận từ khách hàng/thành viên nhóm, tin file user gửi từ Zalo Chat, tin file tài khoản Zalo đang liên kết gửi từ app Zalo và tin chuyển tiếp có file. |
| BR-03 | Phạm vi xem trước | Tin file đã thu hồi/xóa vẫn được xem trước khi file đủ điều kiện xem trước. Thẻ file giữ cách hiển thị thu hồi/xóa hiện tại. |
| BR-04 | Tin file gửi trước thời điểm triển khai | Tin file gửi trước thời điểm triển khai xét điều kiện xem trước như tin file mới. Khi hệ thống không lấy được file tại thời điểm click, Trình xem file không mở, hệ thống hiển thị toast theo TOAST-02 và tự tải file về máy. |
| BR-05 | Quyền xem trước | Hệ thống kiểm quyền khi mở Trình xem file theo cách kiểm quyền khi tải file, không bổ sung quyền mới. User xem được hội thoại theo phân quyền hiện tại thì xem trước được file trong hội thoại đó, kể cả hội thoại nhóm đang ở chế độ chỉ đọc do tài khoản Zalo đang liên kết đã rời nhóm/bị xóa khỏi nhóm/nhóm đã giải tán. |
| BR-06 | Xác định điều kiện xem trước | Hệ thống xác định file đủ điều kiện xem trước dựa trên đuôi file, dung lượng, trạng thái tin trước khi user hover thẻ file. Hệ thống không mở bộ xem để thử, không xét thời hạn của link file khi xác định điều kiện. |
| BR-07 | Dung lượng xem trước | • Word, PDF, ảnh dạng file: dung lượng `≤ 10 MB` thì xem trước được. Dung lượng `> 10 MB`thì click thẻ file tải file về máy.<br>• Excel: dung lượng`≤ 5 MB` thì xem trước được. Dung lượng `> 5 MB` thì click thẻ file tải file về máy. |
| BR-08 | Dung lượng xem trước | Tin file không có dung lượng thì không đủ điều kiện xem trước. Click thẻ file tải file về máy theo logic tải hiện tại. |
| BR-09 | Mở Trình xem file | Khi user click vùng thẻ của file đủ điều kiện xem trước, hệ thống lấy file trước khi mở Trình xem file. Lấy được file thì hệ thống mở Trình xem file tại hội thoại đang mở, không mở tab mới, không tải file về máy. |
| BR-10 | Mở Trình xem file | Khi hệ thống không lấy được file do link file đã hết hạn/file không còn trên Zalo/lỗi kết nối, Trình xem file không mở. Hệ thống hiển thị toast theo TOAST-02 và tự tải file về máy theo logic tải hiện tại, không hiển thị thêm toast theo TOAST-01. Kết quả tải xử lý theo logic tải hiện tại. |
| BR-11 | Thời gian chờ lấy file | Hệ thống chờ lấy file tối đa 15 giây kể từ khi user click vùng thẻ file. Quá 15 giây mà hệ thống chưa lấy được file thì Trình xem file không mở, icon trên thẻ trở về icon loại file, hệ thống hiển thị toast theo TOAST-02 và tự tải file về máy theo logic tải hiện tại. |
| BR-12 | Click liên tục | Hệ thống chỉ ghi nhận lượt click đầu tiên trên thẻ file, chỉ mở một Trình xem file, không phát sinh nhiều lần lấy file/tải file theo thao tác click liên tục của user. Áp dụng cả trong lúc hệ thống đang lấy file. |
| BR-13 | Thao tác khác trong lúc lấy file | Khi hệ thống đang lấy file mà user click vùng thẻ của file khác đủ điều kiện xem trước, hệ thống dừng lấy file trước và chỉ xử lý file vừa click. |
| BR-14 | Thao tác khác trong lúc lấy file | Khi hệ thống đang lấy file mà user chuyển sang hội thoại khác, hệ thống không mở Trình xem file sau khi lấy xong file. |
| BR-15 | Tải xuống | Icon Tải xuống trên thẻ file và tại Trình xem file tải file gốc theo logic tải hiện tại, hiển thị toast theo TOAST-01. File đã được tải về không làm thay đổi điều kiện xem trước của file. |
| BR-16 | Chế độ chỉ xem | Trình xem file chỉ cho xem nội dung file. User không sửa, in, chia sẻ file, không thực hiện thao tác tin nhắn gồm trả lời, chuyển tiếp, ghim, thu hồi, xóa tại Trình xem file. |
| BR-17 | Đóng Trình xem file | Đóng Trình xem file không hủy trạng thái trả lời, không xóa nội dung đang soạn, không thay đổi vị trí cuộn của hội thoại đang mở. Nội dung tải xong sau khi user đã đóng Trình xem file không làm Trình xem file tự mở lại. |
| BR-18 | Đóng Trình xem file | Khi user tải lại trang/click Back của trình duyệt trong lúc Trình xem file đang mở, Trình xem file đóng theo trang. Sau khi trang tải lại, Trình xem file không tự mở lại. |
| BR-19 | Đóng Trình xem file | Khi user click thông báo trình duyệt của tin nhắn mới để mở hội thoại trong lúc Trình xem file đang mở, Trình xem file đóng và hệ thống chuyển sang hội thoại được click theo logic hiện tại. |
| BR-20 | Mở lại Trình xem file | Mỗi lần mở Trình xem file, Word, PDF bắt đầu ở trang đầu, Excel bắt đầu ở sheet mặc định của file, PDF, ảnh dạng file bắt đầu ở mức zoom 1. Hệ thống không lưu trang, sheet, mức zoom của lần xem trước. |
| BR-21 | Thanh thông tin file | Avatar, tên người gửi tại thanh thông tin file lấy tại thời điểm mở Trình xem file. Khi avatar, tên gợi nhớ, tên Zalo của người gửi thay đổi trong lúc Trình xem file đang mở, thanh thông tin file giữ giá trị lúc mở. Lần mở Trình xem file tiếp theo hiển thị giá trị mới. |
| BR-22 | Ctrl + cuộn chuột | Khi con trỏ nằm trong vùng nội dung, kể cả khi user đã click chọn ô Excel, giữ Ctrl và cuộn chuột chỉ thay đổi mức zoom của nội dung file. Mức zoom trang trình duyệt và giao diện Zalo Chat giữ nguyên. Áp dụng cho Word, Excel, PDF, ảnh dạng file. |
| BR-23 | Cuộn trong Trình xem file | Thao tác cuộn trong Trình xem file không cuộn hội thoại phía sau. |
| BR-24 | Bộ xem Microsoft | File Word, Excel hiển thị bằng bộ xem Microsoft, giữ nội dung và định dạng như file gốc. |
| BR-25 | Bộ xem Microsoft | Trình xem file không hiển thị thao tác sửa, tải, in, chia sẻ của bộ xem Microsoft. Giao diện bộ xem Microsoft hiển thị tiếng Việt. |
| BR-26 | Truy cập file Word, Excel | Hệ thống chỉ cung cấp cho bộ xem Microsoft link truy cập file tạm thời. Link trỏ về Zalo Chat, không chứa tên file và thông tin người gửi, hết hiệu lực sau 5 phút kể từ khi tạo. Mỗi lần mở Trình xem file, hệ thống tạo link mới. Hệ thống không cung cấp link file gốc trên Zalo cho bộ xem Microsoft. |
| BR-27 | Truy cập file PDF, ảnh dạng file | Hệ thống lấy file theo quyền hiện tại và hiển thị trên trình duyệt của user, không gửi file ra hệ thống bên ngoài. |
| BR-28 | Mức 1 của PDF | Ở mức 1, trang 1 hiển thị trọn trong vùng nội dung với kích thước lớn nhất, giữ tỷ lệ của trang. Các trang khác hiển thị cùng tỷ lệ với trang 1. |
| BR-29 | Mức 1 của ảnh dạng file | Ở mức 1, ảnh căn giữa, hiển thị trọn trong vùng nội dung với kích thước lớn nhất, giữ tỷ lệ, không lớn hơn kích thước gốc của ảnh. Ảnh nhỏ hơn vùng nội dung hiển thị ở kích thước gốc. |
| BR-30 | Chuyển mức zoom | Mỗi lần click icon Thu nhỏ/Phóng to, mỗi nấc Ctrl + cuộn chuột, mỗi nấc cuộn chuột trên ảnh chuyển một mức theo thứ tự 0,5 → 0,75 → 1 → 1,25 → 1,5 → 2 → 3 → 4. Click icon Kính lúp đưa nội dung về mức 1. |
| BR-31 | Giới hạn mức zoom | Ở mức 0,5, icon Thu nhỏ disable. Ở mức 4, icon Phóng to disable. Thao tác thu nhỏ tại mức 0,5, phóng to tại mức 4 không thay đổi mức zoom, không thay đổi vị trí đang xem. Thao tác theo chiều ngược lại thì đổi mức zoom, icon tương ứng enable trở lại. |
| BR-32 | ~~Thay đổi kích thước cửa sổ~~Thay đổi mức thu phóng trang trình duyệt | ~~Khi user thay đổi kích thước cửa sổ trình duyệt trong lúc Trình xem file đang mở, PDF, ảnh dạng file giữ mức zoom đang xem. Kích thước ở mức 1 tính lại theo vùng nội dung mới.~~  <br>Khi user thay đổi mức thu phóng trang trình duyệt trong lúc Trình xem file đang mở, nội dung PDF và ảnh dạng file thay đổi kích thước theo tỷ lệ thu phóng của trang. Mức zoom đã chọn trong Trình xem file được giữ nguyên. *==(v.1.0.1)==* |
| BR-33 | Lỗi hiển thị Word, Excel | Bộ xem Microsoft không đọc được file do file hỏng/đổi đuôi/có mật khẩu/vượt khả năng hiển thị của bộ xem: vùng nội dung hiển thị thông báo lỗi của bộ xem Microsoft. Hệ thống không hiển thị thêm toast. Icon Tải xuống, icon Đóng tại thanh thông tin file vẫn dùng được. |
| BR-34 | Lỗi hiển thị PDF, ảnh dạng file | Hệ thống không đọc được nội dung PDF, ảnh dạng file do file hỏng/đổi đuôi/dung lượng 0 byte/PDF có mật khẩu: vùng nội dung hiển thị trạng thái lỗi theo mục 5.6. Hệ thống không yêu cầu nhập mật khẩu, không hiển thị toast. Icon Tải xuống, icon Đóng tại thanh thông tin file vẫn dùng được. |
| BR-35 | Lỗi khi Trình xem file đang mở | Khi Trình xem file đang mở mà mất kết nối/bộ xem không tải tiếp được nội dung, Word, Excel hiển thị thông báo lỗi của bộ xem Microsoft, PDF, ảnh dạng file hiển thị trạng thái lỗi theo mục 5.6. Trình xem file không tự đóng. |
| BR-36 | Thay đổi khi Trình xem file đang mở | Khi Trình xem file đang mở mà tin chứa file bị thu hồi/xóa, user mất quyền xem hội thoại, hội thoại được gỡ phân công, tài khoản Zalo đang liên kết mất kết nối/bị hủy liên kết, Trình xem file giữ nguyên nội dung đang hiển thị đến khi user đóng. Trình xem file không tự đóng, hệ thống không hiển thị toast. |
| BR-37 | Thay đổi khi Trình xem file đang mở | Icon Tải xuống tại Trình xem file cho kết quả như icon Tải xuống trên thẻ file tại cùng thời điểm. Lần mở Trình xem file tiếp theo áp dụng quyền và điều kiện xem trước tại thời điểm mở. |
| BR-38 | Tin mới khi Trình xem file đang mở | Tin mới đến khi Trình xem file đang mở không làm đóng Trình xem file. Thông báo, số tin chưa đọc, thứ tự danh sách hội thoại xử lý theo logic hiện tại. |
| BR-39 | Không ảnh hưởng dữ liệu hội thoại | Mở, xem, đóng Trình xem file không gửi yêu cầu lên Zalo, không thay đổi trạng thái đã đọc/chưa đọc, không phát thông báo, không tự phân công hội thoại, không đẩy hội thoại lên đầu danh sách. |

 

## 8. Toast notification

*Note: Toast hiển thị theo kiểu toast hiện tại của hệ thống.*

| ID  | Điều kiện hiển thị | Nội dung |
|-----|--------------------|----------|
| TOAST-01 | User click icon Tải xuống trên thẻ file/tại Trình xem file. User click vùng thẻ của file không đủ điều kiện xem trước, tin đã gửi/đã nhận. | Theo thông báo tải file hiện tại của hệ thống: "Đã bắt đầu tải file. Kiểm tra mục tải xuống của trình duyệt." |
| TOAST-02 | User click vùng thẻ của file đủ điều kiện xem trước, hệ thống không lấy được file. | Không thể xem trước file này. Đã bắt đầu tải file, kiểm tra mục tải xuống của trình duyệt. |

 

## 9. Acceptance Criteria

*Note: Áp dụng trên web máy tính. Tài khoản Zalo đang liên kết T1 đang kết nối, user A xem được hội thoại theo phân quyền hiện tại, hệ thống lấy được file tại thời điểm click, trừ khi Given nêu khác.*

| ID  | Scenarios | Given | When | Then |
|-----|-----------|-------|------|------|
| AC-01 | Hover thẻ file đủ điều kiện và không đủ điều kiện | Hội thoại cá nhân với khách hàng B có các tin file đã nhận:<br>\[1\] F1.pdf, 2 MB.<br>\[2\] F2.pptx, 3 MB.<br>\[3\] F3.pdf, 18 MB.<br>\[4\] F4.webp, 1 MB. | User A hover vùng thẻ file. | \[1\] Hiển thị tooltip "Nhấn để xem trước", con trỏ chuyển thành bàn tay.<br><br>\[2\] Không hiển thị tooltip "Nhấn để xem trước".<br><br>\[3\] Không hiển thị tooltip "Nhấn để xem trước".<br><br>\[4\] Không hiển thị tooltip "Nhấn để xem trước". |
| AC-02 | Mở Trình xem file theo loại file | Hội thoại cá nhân với khách hàng B có các tin file đủ điều kiện xem trước:<br>\[1\] F5.docx.<br>\[2\] F6.xlsx.<br>\[3\] F1.pdf.<br>\[4\] F7.png. | User A click tên file trên thẻ file. | \[1\] Mở Trình xem file tại hội thoại, vùng nội dung hiển thị F5.docx bằng bộ xem Microsoft ở trang đầu.<br><br>\[2\] Mở Trình xem file tại hội thoại, vùng nội dung hiển thị F6.xlsx bằng bộ xem Microsoft ở sheet mặc định của file.<br><br>\[3\] Mở Trình xem file tại hội thoại, vùng nội dung hiển thị F1.pdf ở trang 1, mức zoom 1. Thanh công cụ PDF hiển thị "Trang 1 / {Tổng số trang}", icon Thu nhỏ, icon Kính lúp, icon Phóng to.<br><br>\[4\] Mở Trình xem file tại hội thoại, F7.png hiển thị ở mức 1. Thanh công cụ ảnh hiển thị icon Thu nhỏ, icon Kính lúp, icon Phóng to.<br><br>Cả 4 trường hợp đều không mở tab mới, không tải file về máy, không hiển thị toast. |
| AC-03 | Trạng thái đang tải khi mở PDF | Hội thoại cá nhân với khách hàng B có tin file F8.pdf, 9 MB, đủ điều kiện xem trước. | User A click tên file F8.pdf. | Trong lúc hệ thống lấy file, icon loại file trên thẻ chuyển thành icon đang tải. Sau khi lấy được file, Trình xem file mở, icon trên thẻ trở về icon loại file. Vùng nội dung hiển thị icon đang tải ở giữa, thanh công cụ PDF chưa hiển thị. Sau khi trang 1 hiển thị, thanh công cụ PDF hiển thị. |
| AC-04 | Click thẻ file không đủ điều kiện | Hội thoại cá nhân với khách hàng B có các tin file đã nhận:<br>\[1\] F2.pptx, 3 MB.<br>\[2\] F3.pdf, 18 MB.<br>\[3\] F4.webp, 1 MB.<br>\[4\] F9.pdf, tin không có dung lượng. | User A click tên file trên thẻ file. | Cả 4 trường hợp đều tải file về máy theo logic tải hiện tại và hiển thị toast theo TOAST-01. Trình xem file không mở. |
| AC-05 | Đuôi file viết hoa | Hội thoại cá nhân với khách hàng B có tin file đã nhận BAO_GIA.XLSX, 1 MB. | User A hover rồi click tên file. | Hiển thị tooltip "Nhấn để xem trước". Click mở Trình xem file, hiển thị BAO_GIA.XLSX bằng bộ xem Microsoft. |
| AC-06 | Mốc dung lượng xem trước | Hội thoại cá nhân với khách hàng B có tin file đã nhận:<br>\[1\] F10.docx, đúng 10 MB.<br>\[2\] F11.docx, lớn hơn 10 MB.<br>\[3\] F12.xlsx, đúng 5 MB.<br>\[4\] F13.xlsx, lớn hơn 5 MB.<br>\[5\] F14.pdf, đúng 10 MB.<br>\[6\] F15.pdf, lớn hơn 10 MB.<br>\[7\] F16.jpg, đúng 10 MB.<br>\[8\] F17.jpg, lớn hơn 10 MB. | User A click tên file. | \[1\] Mở Trình xem file, hiển thị F10.docx.<br><br>\[2\] Tải F11.docx về máy, hiển thị toast theo TOAST-01. Trình xem file không mở.<br><br>\[3\] Mở Trình xem file, hiển thị F12.xlsx.<br><br>\[4\] Tải F13.xlsx về máy, hiển thị toast theo TOAST-01. Trình xem file không mở.<br><br>\[5\] Mở Trình xem file, hiển thị F14.pdf.<br><br>\[6\] Tải F15.pdf về máy, hiển thị toast theo TOAST-01. Trình xem file không mở.<br><br>\[7\] Mở Trình xem file, hiển thị F16.jpg.<br><br>\[8\] Tải F17.jpg về máy, hiển thị toast theo TOAST-01. Trình xem file không mở. |
| AC-07 | Tin file đang gửi, lỗi gửi | User A vừa gửi F1.pdf từ Zalo Chat trong hội thoại với khách hàng B.<br>\[1\] Tin ở trạng thái Đang gửi.<br>\[2\] Tin ở trạng thái Lỗi gửi. | User A hover rồi click tên file. | Cả 2 trường hợp đều không hiển thị tooltip "Nhấn để xem trước", giữ hành vi hiện tại của thẻ file theo trạng thái tin. Trình xem file không mở. |
| AC-08 | Tải xuống từ thẻ file đủ điều kiện | Hội thoại cá nhân với khách hàng B có tin file F1.pdf, 2 MB.<br>\[1\] User A chưa tải F1.pdf.<br>\[2\] User A đã tải F1.pdf về máy. | \[1\] User A click icon Tải xuống trên thẻ file.<br><br>\[2\] User A click tên file trên thẻ file. | \[1\] Tải F1.pdf về máy theo logic tải hiện tại, hiển thị toast theo TOAST-01. Trình xem file không mở.<br><br>\[2\] Mở Trình xem file, hiển thị F1.pdf. Không tải lại file về máy. |
| AC-09 | Không lấy được file khi click | Hội thoại cá nhân với khách hàng B có tin file F1.pdf, 2 MB, thẻ file hiển thị tooltip "Nhấn để xem trước". Tại thời điểm click:<br>\[1\] Link file đã hết hạn.<br>\[2\] File không còn trên Zalo.<br>\[3\] Kết nối khi lấy file bị lỗi.<br>\[4\] Sau 15 giây kể từ khi click, hệ thống vẫn chưa lấy được file. | User A click tên file. | Cả 4 trường hợp đều không mở Trình xem file. Icon trên thẻ trở về icon loại file. Hiển thị toast theo TOAST-02 và tự tải file về máy theo logic tải hiện tại. Không hiển thị toast theo TOAST-01. |
| AC-10 | Tin file gửi trước thời điểm triển khai | Hội thoại cá nhân với khách hàng B có tin file F18.pdf, 2 MB, gửi trước thời điểm triển khai.<br>\[1\] Hệ thống lấy được file tại thời điểm click.<br>\[2\] Link file đã hết hạn tại thời điểm click. | User A hover rồi click tên file. | \[1\] Hiển thị tooltip "Nhấn để xem trước". Click mở Trình xem file, hiển thị F18.pdf.<br><br>\[2\] Hiển thị tooltip "Nhấn để xem trước". Click không mở Trình xem file, hiển thị toast theo TOAST-02 và tự tải file về máy theo logic tải hiện tại. |
| AC-11 | Click liên tục | Hội thoại cá nhân với khách hàng B có tin file F5.docx đủ điều kiện xem trước. | User A click tên file 3 lần liên tiếp. | Hệ thống chỉ ghi nhận lượt click đầu tiên, chỉ mở một Trình xem file, không phát sinh nhiều lần lấy file/tải file. |
| AC-12 | Thao tác khác trong lúc hệ thống đang lấy file | Hội thoại cá nhân với khách hàng B có tin file F8.pdf và F5.docx đủ điều kiện xem trước. User A vừa click tên file F8.pdf, icon trên thẻ F8.pdf đang hiển thị icon đang tải. | \[1\] User A click tên file F5.docx.<br><br>\[2\] User A chuyển sang hội thoại với khách hàng C. | \[1\] Hệ thống dừng lấy F8.pdf, icon trên thẻ F8.pdf trở về icon loại file. Hệ thống lấy F5.docx rồi mở Trình xem file hiển thị F5.docx. Trình xem file không hiển thị F8.pdf.<br><br>\[2\] Hệ thống chuyển sang hội thoại với C. Sau khi lấy xong F8.pdf, Trình xem file không mở. |
| AC-13 | Hiển thị người gửi | Hội thoại nhóm N1 có tin file đủ điều kiện xem trước:<br>\[1\] Thành viên C gửi F1.pdf, user A đã đặt tên gợi nhớ C2 cho C.<br>\[2\] Thành viên D chưa có tên gợi nhớ, tên Zalo D1, gửi F5.docx.<br>\[3\] Nhân sự E gửi F6.xlsx từ Zalo Chat.<br>\[4\] Tài khoản T1 có tên Zalo T1a gửi F7.png từ app Zalo. | User A click tên file. | \[1\] Thanh thông tin file hiển thị avatar của C, tên người gửi C2.<br><br>\[2\] Thanh thông tin file hiển thị avatar của D, tên người gửi D1.<br><br>\[3\] Thanh thông tin file hiển thị avatar của nhân sự E, tên nhân sự E.<br><br>\[4\] Thanh thông tin file hiển thị avatar của T1, tên người gửi T1a. |
| AC-14 | Thời gian gửi | Ngày hiện tại là 19/11/2026. Hội thoại cá nhân với khách hàng B có tin file F1.pdf đủ điều kiện xem trước, gửi lúc:<br>\[1\] 19/11/2026 11:09.<br>\[2\] 18/11/2026 13:50.<br>\[3\] 10/11/2026 08:05. | User A click tên file. | \[1\] Thông tin gửi hiển thị thời gian "Hôm nay lúc 11:09".<br><br>\[2\] Thông tin gửi hiển thị thời gian "Hôm qua lúc 13:50".<br><br>\[3\] Thông tin gửi hiển thị thời gian "10/11/2026 lúc 08:05".<br><br>Cả 3 trường hợp đều hiển thị theo thời điểm gửi tin, không theo thời điểm mở Trình xem file. |
| AC-15 | Thông tin gửi của tin chuyển tiếp | Hội thoại nhóm N1 có tin chuyển tiếp chứa F1.pdf đủ điều kiện xem trước. Thành viên D có tên Zalo D1, chưa có tên gợi nhớ, chuyển tiếp tin vào N1 lúc 19/11/2026 09:30. Tin gốc do khách hàng C gửi lúc 15/11/2026 08:00. Ngày hiện tại là 19/11/2026. | User A click tên file F1.pdf tại tin chuyển tiếp. | Thanh thông tin file hiển thị avatar của D, tên người gửi D1, thời gian "Hôm nay lúc 09:30". Không hiển thị thông tin người gửi, thời gian gửi của tin gốc. |
| AC-16 | Người gửi thay đổi khi Trình xem file đang mở | Trình xem file đang mở F1.pdf do khách hàng B gửi, thanh thông tin file hiển thị tên gợi nhớ B2. | \[1\] User A đổi tên gợi nhớ của B thành B3 tại một tab khác.<br><br>\[2\] User A đổi tên gợi nhớ của B thành B3 tại một tab khác, sau đó đóng rồi mở lại Trình xem file F1.pdf. | \[1\] Thanh thông tin file vẫn hiển thị tên B2.<br><br>\[2\] Thanh thông tin file hiển thị tên B3. |
| AC-17 | Tên file dài | Hội thoại cá nhân với khách hàng B có tin file đủ điều kiện xem trước, tên file vượt độ rộng hiển thị tại thanh thông tin file. | User A mở Trình xem file rồi hover tên file tại thanh thông tin file. | Tên file hiển thị truncate "...". Hover hiển thị tooltip tên file đầy đủ kèm đuôi. |
| AC-18 | Tải xuống tại Trình xem file | Trình xem file đang mở F1.pdf ở trang 3, mức zoom 2. | User A hover rồi click icon Tải xuống tại thanh thông tin file. | Hover hiển thị tooltip "Lưu về máy". Click tải F1.pdf về máy theo logic tải hiện tại, hiển thị toast theo TOAST-01. Trình xem file giữ nguyên, vẫn ở trang 3, mức zoom 2. |
| AC-19 | Đóng Trình xem file theo loại file | Hội thoại với khách hàng B đang cuộn ở vị trí P, ô soạn tin có nội dung đang soạn, đang ở trạng thái trả lời tin M.<br>\[1\] Trình xem file đang mở F1.pdf.<br>\[2\] Trình xem file đang mở F1.pdf.<br>\[3\] Trình xem file đang mở F7.png.<br>\[4\] Trình xem file đang mở F5.docx.<br>\[5\] Trình xem file đang mở F6.xlsx, user A đã click chọn ô B5.<br>\[6\] Trình xem file đang mở F1.pdf. | \[1\] User A click icon Đóng.<br><br>\[2\] User A nhấn Esc.<br><br>\[3\] User A nhấn Esc.<br><br>\[4\] User A nhấn Esc.<br><br>\[5\] User A nhấn Esc.<br><br>\[6\] User A click vùng trống trong Trình xem file. | \[1\] Đóng Trình xem file. Hội thoại với khách hàng B giữ vị trí cuộn P, nội dung đang soạn, trạng thái trả lời tin M.<br><br>\[2\] Đóng Trình xem file. Hội thoại với khách hàng B giữ vị trí cuộn P, nội dung đang soạn, trạng thái trả lời tin M.<br><br>\[3\] Đóng Trình xem file. Hội thoại với khách hàng B giữ vị trí cuộn P, nội dung đang soạn, trạng thái trả lời tin M.<br><br>\[4\] Trình xem file không đóng, nội dung F5.docx giữ nguyên.<br><br>\[5\] Trình xem file không đóng, nội dung F6.xlsx giữ nguyên.<br><br>\[6\] Trình xem file không đóng, nội dung F1.pdf giữ nguyên. |
| AC-20 | Đóng PDF đang tải, đang nhập số trang | \[1\] Trình xem file vừa mở F8.pdf, vùng nội dung đang hiển thị icon đang tải.<br>\[2\] Trình xem file đang mở F13.pdf có 20 trang, đang ở trang 4, user A đã nhập 12 vào ô số trang, chưa nhấn Enter. | User A nhấn Esc. | \[1\] Đóng Trình xem file. Sau khi nội dung F8.pdf tải xong, Trình xem file không tự mở lại.<br><br>\[2\] Đóng Trình xem file. Số trang đang nhập không được áp dụng. |
| AC-21 | Tải lại trang, click thông báo trình duyệt | Trình xem file đang mở F1.pdf trong hội thoại với khách hàng B.<br>\[1\] User A đang ở tab Zalo Chat.<br>\[2\] User A đang ở tab Zalo Chat.<br>\[3\] User A đang ở tab khác của trình duyệt. Khách hàng C gửi tin mới cho tài khoản T1, trình duyệt hiển thị thông báo tin mới. | \[1\] User A tải lại trang.<br><br>\[2\] User A click Back của trình duyệt.<br><br>\[3\] User A click thông báo trình duyệt của tin nhắn từ C. | \[1\] Trình xem file đóng. Sau khi trang tải lại, Trình xem file không tự mở lại.<br><br>\[2\] Trình xem file đóng theo trang.<br><br>\[3\] Trình duyệt quay về tab Zalo Chat. Trình xem file đóng, hệ thống chuyển sang hội thoại với C theo logic hiện tại. |
| AC-22 | Mở lại Trình xem file | Lần xem gần nhất, user A đóng Trình xem file khi F13.pdf đang ở trang 5, mức zoom 2. | User A click lại tên file F13.pdf. | Trình xem file mở F13.pdf ở trang 1, mức zoom 1. |
| AC-23 | Xem Excel bằng bộ xem Microsoft | Trình xem file đang mở F6.xlsx có 3 sheet S1, S2, S3, đang ở S1. | \[1\] User A chuyển sang S2.<br><br>\[2\] User A click ô B5 tại S1 rồi nhập ký tự. | \[1\] Vùng nội dung hiển thị S2, giữ định dạng như file gốc.<br><br>\[2\] Hiển thị nội dung ô B5. Nội dung ô không thay đổi.<br><br>Cả 2 trường hợp, vùng nội dung không hiển thị thao tác sửa, tải, in, chia sẻ của bộ xem Microsoft. |
| AC-24 | Ctrl + cuộn chuột | Trình xem file đang mở:<br>\[1\] F6.xlsx, user A đã click chọn ô B5.<br>\[2\] F5.docx.<br>\[3\] F1.pdf ở mức 1.<br>\[4\] F7.png ở mức 1, con trỏ nằm trên ảnh. | User A giữ Ctrl và cuộn lên một nấc trong vùng nội dung. | \[1\] Nội dung F6.xlsx phóng to theo công cụ của bộ xem Microsoft.<br><br>\[2\] Nội dung F5.docx phóng to theo công cụ của bộ xem Microsoft.<br><br>\[3\] F1.pdf chuyển sang mức 1,25, giữ trang đang xem.<br><br>\[4\] F7.png chuyển sang mức 1,25 tại vị trí con trỏ.<br><br>Cả 4 trường hợp, mức zoom trang trình duyệt và giao diện Zalo Chat giữ nguyên, hội thoại phía sau không cuộn. |
| AC-25 | Cuộn và chuyển trang PDF | Trình xem file đang mở F13.pdf có 20 trang, đang ở trang 1, mức 1.<br>\[1\] Ô số trang không được chọn.<br>\[2\] Ô số trang không được chọn. | \[1\] User A cuộn chuột xuống, không giữ Ctrl, đến trang 4.<br><br>\[2\] User A nhập 12 vào ô số trang rồi nhấn Enter. | \[1\] Ô số trang hiển thị 4. Mức zoom giữ mức 1.<br><br>\[2\] Chuyển tới trang 12, ô số trang hiển thị 12. Mức zoom giữ mức 1. |
| AC-26 | Nhập số trang không hợp lệ | Trình xem file đang mở F13.pdf có 20 trang, đang ở trang 4. | \[1\] User A nhập 0 rồi nhấn Enter.<br><br>\[2\] User A nhập 25 rồi nhấn Enter.<br><br>\[3\] User A nhập "abc" rồi nhấn Enter.<br><br>\[4\] User A xóa trống ô số trang rồi nhấn Enter.<br><br>\[5\] User A nhập 12 rồi click ra ngoài ô số trang, không nhấn Enter. | Cả 5 trường hợp đều không chuyển trang, ô số trang trở về 4. |
| AC-27 | Mức 1 của PDF | Hội thoại cá nhân với khách hàng B có tin file đủ điều kiện xem trước:<br>\[1\] F19.pdf, trang 1 là trang dọc.<br>\[2\] F20.pdf, trang 1 là trang ngang.<br>\[3\] F21.pdf, trang 1 là trang dọc, trang 2 có kích thước lớn hơn trang 1. | User A click tên file. | \[1\] Trang 1 hiển thị trọn trong vùng nội dung với kích thước lớn nhất, giữ tỷ lệ trang.<br><br>\[2\] Trang 1 hiển thị trọn trong vùng nội dung với kích thước lớn nhất, giữ tỷ lệ trang.<br><br>\[3\] Trang 1 hiển thị trọn trong vùng nội dung với kích thước lớn nhất. Trang 2 hiển thị cùng tỷ lệ với trang 1. |
| AC-28 | Phóng to, thu nhỏ PDF bằng icon | Trình xem file đang mở F13.pdf, đang ở trang 6.<br>\[1\] Đang ở mức 1.<br>\[2\] Đang ở mức 3.<br>\[3\] Đang ở mức 0,75.<br>\[4\] Đang ở mức 2. | \[1\] User A click icon Phóng to.<br><br>\[2\] User A click icon Phóng to.<br><br>\[3\] User A click icon Thu nhỏ.<br><br>\[4\] User A click icon Kính lúp. | \[1\] Chuyển sang mức 1,25. Icon Thu nhỏ, icon Phóng to enable.<br><br>\[2\] Chuyển sang mức 4. Icon Phóng to chuyển sang trạng thái disable.<br><br>\[3\] Chuyển sang mức 0,5. Icon Thu nhỏ chuyển sang trạng thái disable.<br><br>\[4\] Chuyển về mức 1.<br><br>Cả 4 trường hợp đều giữ trang 6 đang xem. |
| AC-29 | Thao tác zoom tại giới hạn | Trình xem file đang mở F1.pdf.<br>\[1\] Đang ở mức 4, icon Phóng to disable.<br>\[2\] Đang ở mức 0,5, icon Thu nhỏ disable. | \[1\] User A giữ Ctrl và cuộn lên một nấc, sau đó click icon Thu nhỏ.<br><br>\[2\] User A giữ Ctrl và cuộn xuống một nấc, sau đó click icon Phóng to. | \[1\] Cuộn lên không thay đổi mức zoom, giữ mức 4. Click icon Thu nhỏ chuyển sang mức 3, icon Phóng to enable trở lại.<br><br>\[2\] Cuộn xuống không thay đổi mức zoom, giữ mức 0,5. Click icon Phóng to chuyển sang mức 0,75, icon Thu nhỏ enable trở lại. |
| AC-30 | Xem PDF rộng hơn vùng nội dung | Trình xem file đang mở F1.pdf ở mức 3, trang rộng hơn vùng nội dung. | \[1\] User A giữ Shift và cuộn chuột.<br><br>\[2\] User A giữ chuột trái trên trang và kéo sang trái. | \[1\] Vùng trang cuộn ngang. Mức zoom giữ mức 3.<br><br>\[2\] Vùng trang không di chuyển theo thao tác kéo. Mức zoom giữ mức 3. |
| AC-31 | Bôi đen chữ và link trong PDF | \[1\] Trình xem file đang mở F1.pdf có chữ.<br>\[2\] Trình xem file đang mở F22.pdf dạng ảnh scan.<br>\[3\] Trình xem file đang mở F23.pdf có link L tại trang 2, đang ở trang 2, mức 1,5.<br>\[4\] Trình xem file đang mở F32.pdf có ô nhập liệu Q tại trang 1. | \[1\] User A bôi đen một đoạn chữ rồi nhấn Ctrl + C.<br><br>\[2\] User A giữ chuột trái và kéo trên trang.<br><br>\[3\] User A click link L.<br><br>\[4\] User A click ô nhập liệu Q rồi nhập ký tự. | \[1\] Đoạn chữ được bôi đen và được copy.<br><br>\[2\] Không có chữ được bôi đen.<br><br>\[3\] Mở link L tại tab mới của trình duyệt. Trình xem file giữ trang 2, mức 1,5.<br><br>\[4\] Ô nhập liệu Q hiển thị như nội dung trang. Nội dung ô không thay đổi. |
| AC-32 | Cuộn nhanh PDF nhiều trang | Trình xem file đang mở F33.pdf có 300 trang, đang ở trang 1. | User A kéo thanh cuộn dọc tới trang 250. | Ô số trang hiển thị 250. Trang chưa hiển thị xong hiển thị khung trang trống, nội dung trang hiển thị khi tải xong. Trình xem file không tự đóng, không hiển thị trạng thái lỗi. |
| AC-33 | Zoom ảnh dạng file | Trình xem file đang mở F7.png.<br>\[1\] Đang ở mức 1.<br>\[2\] Đang ở mức 2.<br>\[3\] Đang ở mức 1.<br>\[4\] Đang ở mức 1. | \[1\] User A double click tại chi tiết X trên ảnh.<br><br>\[2\] User A double click tại chi tiết Y trên ảnh.<br><br>\[3\] User A cuộn chuột lên một nấc tại chi tiết X trên ảnh, không giữ Ctrl.<br><br>\[4\] User A cuộn chuột lên một nấc tại vùng nền ngoài ảnh. | \[1\] Ảnh chuyển sang mức 1,5, chi tiết X giữ tại vị trí con trỏ.<br><br>\[2\] Ảnh chuyển về mức 1, chi tiết Y giữ tại vị trí con trỏ.<br><br>\[3\] Ảnh chuyển sang mức 1,25, chi tiết X giữ tại vị trí con trỏ.<br><br>\[4\] Mức zoom giữ mức 1. |
| AC-34 | Kéo ảnh dạng file đã phóng to | Trình xem file đang mở F7.png ở mức 3, ảnh vượt vùng nội dung. | User A giữ chuột trái trên ảnh, kéo sang trái rồi thả chuột. | Ảnh di chuyển theo thao tác kéo, giữ vị trí vừa kéo sau khi thả chuột, giữ mức 3. Trình xem file không đóng. |
| AC-35 | Ảnh dạng file nhỏ hơn vùng nội dung | Hội thoại cá nhân với khách hàng B có tin file F24.png, kích thước gốc nhỏ hơn vùng nội dung. | User A click tên file. | Mở Trình xem file. F24.png hiển thị căn giữa vùng nội dung ở kích thước gốc, không phóng to cho vừa vùng nội dung. |
| AC-36 | Thay đổi kích thước cửa sổ | Trình xem file đang mở:<br>\[1\] F1.pdf ở mức 2.<br>\[2\] F7.png ở mức 1. | User A thu nhỏ cửa sổ trình duyệt. | \[1\] F1.pdf giữ mức 2. Kích thước nội dung tính lại theo vùng nội dung mới.<br><br>\[2\] F7.png giữ mức 1, ảnh hiển thị trọn trong vùng nội dung mới, giữ tỷ lệ. |
| AC-37 | Lỗi hiển thị Word, Excel | Hội thoại cá nhân với khách hàng B có tin file đủ điều kiện xem trước:<br>\[1\] F25.docx bị hỏng.<br>\[2\] F26.xlsx có mật khẩu.<br>\[3\] F27.xlsx, 3 MB, bộ xem Microsoft không đọc được do vượt khả năng hiển thị. | User A click tên file. | Cả 3 trường hợp đều mở Trình xem file, vùng nội dung hiển thị thông báo lỗi của bộ xem Microsoft. Không hiển thị toast. Icon Tải xuống, icon Đóng vẫn dùng được. |
| AC-38 | Lỗi hiển thị PDF, ảnh dạng file | Hội thoại cá nhân với khách hàng B có tin file đủ điều kiện xem trước:<br>\[1\] F28.pdf bị hỏng.<br>\[2\] F29.pdf được đổi đuôi từ file .docx.<br>\[3\] F30.pdf có mật khẩu.<br>\[4\] F31.png dung lượng 0 byte. | User A click tên file. | Cả 4 trường hợp đều mở Trình xem file, vùng nội dung hiển thị trạng thái lỗi theo mục 5.6, thanh công cụ không hiển thị. Không yêu cầu nhập mật khẩu, không hiển thị toast. Icon Tải xuống, icon Đóng vẫn dùng được. |
| AC-39 | Mất kết nối khi Trình xem file đang mở | Trình xem file đang mở F13.pdf, nội dung chưa tải xong toàn bộ các trang. | Máy của user A mất kết nối, bộ hiển thị không tải tiếp được nội dung. | Vùng nội dung hiển thị trạng thái lỗi theo mục 5.6. Trình xem file không tự đóng. |
| AC-40 | Các nguồn tin file | Tin file F1.pdf đủ điều kiện xem trước:<br>\[1\] Khách hàng B gửi trong hội thoại cá nhân.<br>\[2\] User A gửi từ Zalo Chat.<br>\[3\] Tài khoản T1 gửi từ app Zalo.<br>\[4\] Tin chuyển tiếp từ hội thoại khác. | User A hover rồi click tên file. | Cả 4 trường hợp đều hiển thị tooltip "Nhấn để xem trước" và mở Trình xem file, hiển thị F1.pdf. |
| AC-41 | Tin file đã thu hồi, đã xóa | Hội thoại cá nhân với khách hàng B có tin file F1.pdf đủ điều kiện xem trước, tin:<br>\[1\] Đã thu hồi.<br>\[2\] Đã xóa. | User A hover rồi click tên file. | Cả 2 trường hợp đều hiển thị tooltip "Nhấn để xem trước" và mở Trình xem file, hiển thị F1.pdf. Thẻ file giữ cách hiển thị thu hồi/xóa hiện tại. |
| AC-42 | Vị trí ngoài phạm vi xem trước | F1.pdf có tại mục Tài liệu của Panel Thông tin, đang được ghim, đang được trích dẫn trong tin trả lời, là tin gần nhất trên danh sách hội thoại. | \[1\] User A click F1.pdf tại mục Tài liệu của Panel Thông tin.<br><br>\[2\] User A click F1.pdf tại popup tin ghim.<br><br>\[3\] User A click phần trích dẫn F1.pdf.<br><br>\[4\] User A click dòng tin nhắn F1.pdf trên danh sách hội thoại. | Cả 4 trường hợp đều giữ hành vi hiện tại của vị trí đó. Trình xem file không mở. |
| AC-43 | Tài khoản Zalo mất kết nối | Tài khoản T1 đang mất kết nối. Hội thoại với khách hàng B có tin file F1.pdf đủ điều kiện xem trước, đã nhận trước khi mất kết nối.<br>\[1\] Hệ thống lấy được file tại thời điểm click.<br>\[2\] Hệ thống không lấy được file tại thời điểm click. | User A hover rồi click tên file. | \[1\] Hiển thị tooltip "Nhấn để xem trước". Click mở Trình xem file, hiển thị F1.pdf.<br><br>\[2\] Hiển thị tooltip "Nhấn để xem trước". Click không mở Trình xem file, hiển thị toast theo TOAST-02 và tự tải file về máy theo logic tải hiện tại. |
| AC-44 | Hội thoại nhóm chỉ đọc | Tài khoản T1 đã rời nhóm N1. Hội thoại nhóm N1 ở chế độ chỉ đọc, có tin file F5.docx đủ điều kiện xem trước. | User A click tên file. | Mở Trình xem file, hiển thị F5.docx bằng bộ xem Microsoft. Hội thoại N1 giữ chế độ chỉ đọc. |
| AC-45 | Thay đổi khi Trình xem file đang mở | Trình xem file đang mở F1.pdf trong hội thoại với khách hàng B. | \[1\] Tin chứa F1.pdf bị thu hồi.<br><br>\[2\] User A mất quyền xem hội thoại với khách hàng B.<br><br>\[3\] Tài khoản T1 mất kết nối.<br><br>\[4\] Tài khoản T1 bị hủy liên kết. | Cả 4 trường hợp đều giữ Trình xem file và nội dung đang hiển thị đến khi user A đóng. Trình xem file không tự đóng, không hiển thị toast. Click icon Tải xuống tại Trình xem file cho kết quả như icon Tải xuống trên thẻ file tại cùng thời điểm. |
| AC-46 | Tin mới đến khi Trình xem file đang mở | Trình xem file đang mở F1.pdf trong hội thoại với khách hàng B. | Khách hàng C gửi tin mới cho tài khoản T1. | Trình xem file giữ nguyên. Thông báo, số tin chưa đọc, thứ tự danh sách hội thoại cập nhật theo logic hiện tại. |
| AC-47 | Không ảnh hưởng dữ liệu hội thoại | Hội thoại với khách hàng B chưa được gán cho nhân sự nào, đang ở vị trí thứ 5 trên danh sách hội thoại. | User A mở Trình xem file F1.pdf rồi click icon Đóng. | Hội thoại giữ vị trí thứ 5 trên danh sách, vẫn chưa được gán cho nhân sự nào. Không phát sinh thông báo, không gửi yêu cầu lên Zalo. |
| AC-48 | Link truy cập file tạm thời của Word, Excel | User A mở Trình xem file F5.docx lúc 10:00. | \[1\] Link truy cập file tạm thời được gọi lại lúc 10:06.<br><br>\[2\] User A đóng rồi mở lại Trình xem file F5.docx lúc 10:06. | \[1\] Link không trả file do đã hết hiệu lực sau 5 phút.<br><br>\[2\] Hệ thống tạo link mới, Trình xem file hiển thị F5.docx. |
| AC-49 | Thay đổi mức thu phóng trang trình duyệt khi đang xem file*==(v.1.0.1)==* | User A đang mở Trình xem file tại mức thu phóng trang trình duyệt 100%, lần lượt với: File PDF, Ảnh gửi dạng file, Excel, Word | User A thay đổi mức thu phóng trang trình duyệt từ 100% lên 150%, sau đó về 100% và xuống 80%. | Áp dụng cho cả file PDF,  ảnh dạng file, excel, word:<br>\[1\] Tại 150%, nội dung file phóng to theo tỷ lệ thu phóng của trang.<br>\[2\] Khi về 100%, nội dung file trở về kích thước hiển thị ban đầu.<br>\[3\] Tại 80%, nội dung file thu nhỏ theo tỷ lệ thu phóng của trang.<br>\[4\] Mức zoom đã chọn trong Trình xem file được giữ nguyên trong suốt các lần thay đổi. |

 

## 10. Change Log

| Version | Date | Nội dung thay đổi | Reason |
|---------|------|-------------------|--------|
| v.1.0.1 | 18/12/2026 | Điểu chỉnh BR-32, bổ sung AC-49: Điều chỉnh nội dung trong Trình xem file thay đổi kích thước tỷ lệ thuận với mức thu phóng trang trình duyệt, áp dụng cho PDF, ảnh dạng file, Word, Excel | Điều chỉnh logic hệ thống |