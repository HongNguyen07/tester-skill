# [CR/NR] [Zalo Chat] Bổ sung thao tác và cải thiện hiển thị trình xem ảnh

| Request | | | |
|---|---|---|---|
| Component | [Zalo Chat]<br>Bổ sung thao tác và cải thiện hiển thị trình xem ảnh | ID | — |
| Requested by | AVZ - Khách hàng | Date | 15/10/2026 |
| Priority | Medium | | |
| Status | Approved | | |
| Written by | BA - Nguyễn Thị Phương Thảo | | |

## 1. Business Objective

Tại Zalo Chat, bổ sung phóng to/thu nhỏ ảnh tại vị trí con trỏ bằng scroll, double click và thao tác click vùng tối để đóng trình xem ảnh. Đồng thời, điều chỉnh hai nút chuyển ảnh để luôn hiển thị rõ trên các nền ảnh khác nhau, giúp user xem chi tiết, chuyển ảnh và trở về hội thoại thuận tiện hơn.

## 2. Expectation

| Mục tiêu | Nội dung |
|---|---|
| Xem nhanh chi tiết ảnh | Scroll lên/xuống trên ảnh để phóng to/thu nhỏ, lấy vị trí con trỏ làm điểm zoom. |
| Thay đổi nhanh tỷ lệ hiển thị | Double click khi ảnh ở mức 1 để phóng to đến mức 1,5. Double click khi ảnh ở mức khác 1 để trở về mức 1. Cả hai trường hợp lấy vị trí con trỏ làm điểm zoom, không tự căn giữa ảnh. |
| Đóng trình xem thuận tiện | Click vùng tối xung quanh ảnh để đóng trình xem và tiếp tục ở đúng hội thoại hiện tại. |
| Nhận biết và thao tác nút chuyển ảnh | Icon Ảnh trước/Ảnh sau hiển thị rõ trên lớp ảnh, không bị che trên nền ảnh sáng, tối, nhiều chi tiết và thao tác được theo trạng thái hiện có. |

## 3. Scope of Work

### 3.1. In Scope

Áp dụng cho trình xem ảnh trong hội thoại Zalo trên giao diện web desktop.

- Bổ sung phóng to/thu nhỏ ảnh bằng thao tác scroll tại vị trí con trỏ.
- Bổ sung double click để phóng to ảnh và trở về tỷ lệ hiển thị ban đầu tại vị trí con trỏ.
- Bổ sung thao tác click vùng tối để đóng trình xem ảnh, phân biệt với thao tác giữ/kéo ảnh.
- Điều chỉnh hiển thị hai nút Ảnh trước/Ảnh sau.
- Kế thừa toàn bộ logic và quy tắc nghiệp vụ hiện tại của trình xem ảnh trong tài liệu **[CR] Bổ sung các thao tác đối với ảnh đang được mở ra xem trong đoạn chat**, ngoại trừ các thay đổi được mô tả tại mục Request và Business Rules.

### 3.2. Out of Scope

- Không mở rộng các thao tác mới sang giao diện cảm ứng/app.
- Không bổ sung cử chỉ đa điểm, phím tắt, nhãn phần trăm zoom.
- Không chỉnh sửa file ảnh nguồn.

## 4. Request

| ID | Current Behavior | New Behavior | Reason |
|---|---|---|---|
| NR-01 | Chỉ hỗ trợ phóng to/thu nhỏ ảnh bằng icon Phóng to/Thu nhỏ. | Bổ sung thao tác zoom in/zoom out bằng scroll lên/xuống trên ảnh, lấy vị trí con trỏ làm điểm zoom và đồng bộ với icon Phóng to/Thu nhỏ. | Giúp user xem nhanh chi tiết cần quan sát ngay tại vị trí đang trỏ. |
| NR-02 | N/A | Bổ sung double click trên ảnh. Khi ảnh ở mức 1, phóng to đến mức 1,5. Khi ảnh ở mức khác 1, đưa về mức 1. Cả hai trường hợp zoom tại vị trí con trỏ, không tự căn giữa ảnh. | Giúp user chuyển nhanh giữa xem chi tiết và tỷ lệ hiển thị ban đầu. |
| NR-03 | User click icon Đóng để đóng trình xem ảnh. | Bổ sung thao tác click vùng tối xung quanh ảnh để đóng trình xem, phân biệt với thao tác giữ/kéo ảnh. | Giảm thao tác khi user muốn trở về hội thoại, tránh đóng trình xem khi đang kéo ảnh. |
| CR-01 | Khi ảnh hiển thị tại khu vực nút chuyển ảnh, user có thể không nhìn thấy icon dù nút vẫn nhận click. | Điều chỉnh hiển thị icon Ảnh trước/Ảnh sau để luôn nhìn thấy trên lớp ảnh, không bị ảnh che trên nền sáng, tối, nhiều chi tiết. Giữ nguyên logic nghiệp vụ hiện tại của nút chuyển ảnh. | Giúp user nhận biết vị trí nút chuyển ảnh để thao tác trong lúc xem ảnh. |

## 5. Business Rules

Giữ nguyên logic zoom hiện có và các mức zoom: **0,5 → 0,75 → 1 → 1,25 → 1,5 → 2 → 3 → 4**. Mức **1** là tỷ lệ hiển thị ban đầu khi mở ảnh.

Scroll và double click thay đổi kích thước ảnh tại vị trí con trỏ, không áp dụng việc tự căn giữa, căn chỉnh mép ảnh sau zoom. Các thao tác khác tiếp tục xử lý theo logic hiện có.


### 5.1. Phóng to/thu nhỏ bằng scroll

| ID | Nội dung | Mô tả |
|---|---|---|
| BR-01 | Điều kiện thao tác | Ảnh đã tải thành công, trình xem ảnh là lớp tương tác trên cùng. Con trỏ nằm trên phần ảnh đang hiển thị trong vùng xem. |
| BR-02 | Chiều scroll và mức zoom | Scroll lên để phóng to, scroll xuống để thu nhỏ. Mỗi nấc scroll chuyển một mức theo các mức zoom hiện có. Scroll liên tiếp đi qua các mức theo thứ tự, không vượt mức nhỏ nhất và mức lớn nhất. |
| BR-03 | Điểm zoom | Lấy vị trí con trỏ trên ảnh làm điểm zoom. Chi tiết đang trỏ được giữ tại cùng vị trí trên màn hình khi thay đổi kích thước.<br><br>Giữ con trỏ tại một vị trí và tiếp tục scroll thì tiếp tục zoom tại vị trí đó, không tự chuyển điểm zoom về tâm vùng xem. Di chuyển đến chi tiết khác rồi tiếp tục scroll thì lấy vị trí mới làm điểm zoom. |
| BR-04 | Vị trí ảnh sau scroll | Không tự căn giữa, căn chỉnh mép ảnh sau scroll. Áp dụng cả khi ảnh thu nhỏ đến mức nằm vừa vùng xem. Vị trí ảnh được thay đổi theo điểm zoom để giữ chi tiết dưới con trỏ tại cùng vị trí trên màn hình. |
| BR-05 | Chỉ hover và di chuyển con trỏ | Không thay đổi kích thước, vị trí ảnh khi user chỉ hover và di chuyển con trỏ, không scroll và không giữ kéo. |
| BR-06 | Ảnh đã xoay, đã kéo | Xác định điểm zoom theo ảnh đang hiển thị, tiếp tục từ mức zoom và vị trí đang xem, giữ góc xoay hiện tại. Không reset ảnh trước khi zoom. |
| BR-07 | Đồng bộ với icon Phóng to/Thu nhỏ | Scroll và icon dùng chung mức zoom hiện tại. Khi user chuyển cách thao tác, hệ thống tiếp tục từ mức đang xem, cập nhật trạng thái icon ngay sau mỗi thao tác.<br><br>Scroll lấy vị trí con trỏ trên ảnh làm điểm zoom. Click icon Phóng to/Thu nhỏ tiếp tục lấy tâm vùng xem và xử lý vị trí ảnh theo logic hiện có của icon. |
| BR-08 | Khi đạt giới hạn zoom | Đạt mức nhỏ nhất thì icon Thu nhỏ disable, icon Phóng to enable. Đạt mức lớn nhất thì icon Phóng to disable, icon Thu nhỏ enable.<br><br>Scroll vượt giới hạn không thay đổi mức zoom và vị trí ảnh. Scroll theo chiều ngược lại thì tiếp tục đổi mức zoom, icon tương ứng enable trở lại. |
| BR-09 | Khu vực nhận thao tác | Chỉ zoom bằng scroll khi con trỏ nằm trên ảnh. Scroll trên vùng tối, toolbar, thumbnail, nút điều khiển không phóng to/thu nhỏ ảnh. Các thành phần này xử lý theo chức năng tương ứng. |
| BR-10 | Ảnh hưởng đến hội thoại và trình duyệt | Khi scroll trên ảnh, không cuộn hội thoại phía sau, không thay đổi mức zoom trang trình duyệt. Áp dụng cả khi ảnh đã đạt giới hạn zoom. |


### 5.2. Phóng to và trở về tỷ lệ ban đầu bằng double click

| ID | Nội dung | Mô tả |
|---|---|---|
| BR-11 | Điều kiện thao tác | Ảnh đã tải thành công, trình xem ảnh là lớp tương tác trên cùng. User double click trực tiếp trong phạm vi ảnh. |
| BR-12 | Ảnh đang ở mức 1 | Phóng to đến mức 1,5, lấy vị trí con trỏ tại thời điểm double click làm điểm zoom. |
| BR-13 | Ảnh đang ở mức khác 1 | Đưa ảnh về mức 1, lấy vị trí con trỏ tại thời điểm double click làm điểm zoom. Áp dụng cho cả mức nhỏ hơn 1 và lớn hơn 1, không phân biệt ảnh đã được zoom bằng scroll, icon, double click. |
| BR-14 | Giữ điểm zoom khi phóng to và trở về mức 1 | Trong cả hai trường hợp, giữ chi tiết dưới con trỏ tại cùng vị trí trên màn hình khi thay đổi kích thước. Không tự căn giữa, căn chỉnh mép ảnh sau double click.<br><br>Nếu user di chuyển con trỏ đến vị trí khác trước lần double click tiếp theo, lấy vị trí mới làm điểm zoom. Trở về mức 1 chỉ thay đổi mức zoom, không tự đặt lại vị trí ảnh theo lần double click đầu tiên. |
| BR-15 | Góc xoay | Giữ góc xoay hiện tại khi phóng to và khi trở về mức 1. |
| BR-16 | Đồng bộ với thao tác khác | Cập nhật mức zoom dùng chung và trạng thái icon ngay sau double click. Tại mức 1,5 và mức 1, cả hai icon Phóng to/Thu nhỏ đều enable.<br><br>User có thể tiếp tục scroll, click icon Phóng to/Thu nhỏ từ mức vừa cập nhật. |
| BR-17 | Phân biệt thao tác | Mỗi double click chỉ xử lý một lần. Click đơn trên ảnh không zoom. Thao tác giữ/kéo không được nhận thành double click. |
| BR-18 | Khu vực nhận thao tác | Chỉ nhận double click để zoom trong phạm vi ảnh. Double click trên vùng tối, toolbar, thumbnail, các nút điều khiển không phóng to/thu nhỏ ảnh.<br><br>Thao tác tại các thành phần điều khiển được xử lý theo chức năng tương ứng. Click tại vùng tối xử lý đóng trình xem theo mục 5.3. |


### 5.3. Đóng trình xem ảnh bằng click vùng tối và phân biệt thao tác kéo ảnh

| ID | Nội dung | Mô tả |
|---|---|---|
| BR-19 | Điều kiện thao tác | Trình xem ảnh đang mở và là lớp tương tác trên cùng. |
| BR-20 | Vùng nhận thao tác đóng | Vùng nền tối trống xung quanh ảnh, không bao gồm ảnh, toolbar, thumbnail, các nút điều khiển. |
| BR-21 | Click vùng tối để đóng | User click trực tiếp vùng tối. Click phải bắt đầu và kết thúc trên vùng này, không phát sinh từ thao tác giữ/kéo ảnh. |
| BR-22 | Kết quả sau khi đóng | Đóng trình xem ảnh, giữ user tại đúng hội thoại hiện tại, giữ vị trí cuộn và nội dung đang soạn. Thao tác click đóng trình xem không kích hoạt nút, liên kết trên giao diện hội thoại phía sau. |
| BR-23 | Kéo ảnh phóng to để xem chi tiết | Khi ảnh đã phóng to và có nội dung nằm ngoài vùng xem, user giữ chuột trái trên ảnh, kéo để xem phần bị khuất. Khi thả chuột, giữ vị trí vừa kéo trong giới hạn hiện có, giữ mức zoom và góc xoay.<br><br>Trình xem không đóng trong suốt quá trình giữ, kéo và thả chuột, kể cả khi thả tại vùng tối. Không tự đưa ảnh về vị trí căn giữa sau thao tác này. |
| BR-24 | Kéo cả ảnh di chuyển trong vùng tối | User giữ chuột trái và thực hiện thao tác kéo cả ảnh trong vùng nền tối. Ảnh di chuyển theo thao tác kéo của user, trình xem không đóng.<br><br>Khi thả chuột, ảnh trở về vị trí trước khi kéo, giữ mức zoom và góc xoay hiện tại. Nếu trước khi kéo ảnh đang căn giữa thì trở về đúng vị trí căn giữa đó.<br><br>Trình xem không đóng trong suốt quá trình giữ, kéo và thả chuột. Thả tại vùng tối không được nhận thành click vùng tối để đóng trình xem. |
| BR-25 | Giữ chuột trên ảnh và thả tại vùng tối | Thao tác bắt đầu bằng việc nhấn giữ trên ảnh rồi thả tại vùng tối không được tính là click trực tiếp vùng tối, trình xem không đóng. Nếu đã phát sinh kéo ảnh, vị trí sau khi thả được xử lý theo thao tác kéo tương ứng ở trên. |
| BR-26 | Click tại ảnh và khu vực điều khiển | Click ảnh, toolbar, thumbnail, nút chuyển ảnh được xử lý theo chức năng tương ứng. Các thao tác này không được tính là click vào vùng tối để đóng trình xem. |
| BR-27 | Scroll tại vùng tối | Không đóng trình xem ảnh. |


### 5.4. Hiển thị icon chuyển ảnh

| ID | Nội dung | Mô tả |
|---|---|---|
| BR-28 | Phạm vi điều chỉnh | Điều chỉnh cách hiển thị để icon Ảnh trước/Ảnh sau luôn nhìn thấy, không bị ảnh che. Giữ nguyên vị trí, thứ tự hiển thị và toàn bộ logic nghiệp vụ hiện tại của nút chuyển ảnh, bao gồm điều hướng, trạng thái enable/disable, xử lý đầu/cuối danh sách. |
| BR-29 | Hình thức và độ tương phản | Nền tròn tối bán trong suốt, mũi tên sáng. Bảo đảm user nhìn thấy rõ icon trên nền ảnh sáng, tối, nhiều chi tiết và bấm được theo trạng thái thao tác hiện tại. |
| BR-30 | Kích thước | Mỗi nút và vùng bấm có kích thước 52 × 52 CSS px. Mũi tên có kích thước 24 px. |
| BR-31 | Hiển thị trên lớp ảnh | Icon nằm trên lớp ảnh, không bị che khi ảnh lớn, khi ảnh phóng to đến khu vực nút, khi ảnh đang xoay, kéo. |
| BR-32 | Khi ảnh biến đổi, cửa sổ đổi kích thước | Giữ vị trí và kích thước nút theo vùng xem. Zoom, xoay, kéo ảnh không làm nút dịch chuyển, phóng to, thu nhỏ theo ảnh.<br><br>Khi thay đổi kích thước cửa sổ, cụm nút tiếp tục nằm trong vùng xem, giữ vị trí tương đối và không chồng lên thumbnail, toolbar. |
| BR-33 | Tương tác khi nút đè lên ảnh | Nút nhận tương tác theo logic hiện có. Click nút chỉ thực hiện chức năng của nút, không kéo ảnh, zoom ảnh, đóng trình xem qua vùng tối. Scroll, double click tại nút không kích hoạt chức năng zoom ảnh phía dưới. |


### 5.5. Trạng thái ảnh và lớp tương tác

| ID | Nội dung | Mô tả |
|---|---|---|
| BR-34 | Ảnh đang tải, tải lỗi | Không thực hiện zoom bằng scroll, double click khi ảnh chưa tải thành công. Không thực hiện kéo ảnh trong trạng thái này.<br><br>User vẫn có thể đóng trình xem bằng icon Đóng, click vùng tối và chuyển ảnh theo khả năng thao tác hiện có. Kết quả tải về sau khi đóng không tự mở lại trình xem. |
| BR-35 | Modal đang mở phía trên | Modal nhận tương tác. Trình xem ảnh phía sau không nhận scroll để zoom, double click để zoom, giữ/kéo ảnh, click vùng tối, click nút chuyển ảnh. Không thay đổi ảnh đang xem, mức zoom, góc xoay và vị trí ảnh do các thao tác phía sau modal. |
| BR-36 | Lớp hiển thị của nút chuyển ảnh | Icon chuyển ảnh nằm trên lớp ảnh trong trình xem, không nằm trên modal đang mở. |
| BR-37 | Đóng/hủy modal | Xử lý tại modal, không đóng trình xem ảnh phía sau. Khi modal đóng, user trở về đúng ảnh và trạng thái xem trước khi mở modal. Các thao tác trên trình xem hoạt động trở lại theo trạng thái hiện tại. |
| BR-38 | Con trỏ nằm trên nút chuyển ảnh đang đè lên ảnh | Nút nhận tương tác thay cho ảnh phía dưới. Click nút xử lý chuyển ảnh theo logic hiện có, không kéo ảnh, zoom ảnh, đóng trình xem qua vùng tối. |
| BR-39 | Scroll, double click tại nút chuyển ảnh | Không phóng to/thu nhỏ ảnh phía dưới. Nút xử lý thao tác theo chức năng hiện có. |

## 6. Acceptance Criteria

| ID | Scenarios | Given | When | Then |
|---|---|---|---|---|
| AC-01 | Phóng to/thu nhỏ ảnh bằng scroll | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Ảnh đang ở mức 1 trong từng trường hợp. | [1] User scroll lên một nấc trên ảnh.<br><br>[2] User scroll xuống một nấc trên ảnh. | [1] Mức zoom thành 1,25.<br><br>[2] Mức zoom thành 0,75.<br><br>Lấy vị trí con trỏ làm điểm zoom, giữ tỷ lệ và góc xoay ảnh. Không cuộn hội thoại phía sau, không thay đổi mức zoom trang trình duyệt. |
| AC-02 | Giữ và thay đổi điểm zoom theo vị trí con trỏ | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. User đang trỏ vào một chi tiết trên ảnh. | [1] User giữ con trỏ tại một chi tiết và scroll nhiều nấc.<br><br>[2] User di chuyển con trỏ sang chi tiết khác rồi tiếp tục scroll. | [1] Chi tiết đang trỏ tiếp tục nằm dưới con trỏ, không tự chuyển điểm zoom về tâm vùng xem, không tự căn giữa ảnh.<br><br>[2] Lấy vị trí mới làm điểm zoom. |
| AC-03 | Hover và di chuyển con trỏ trên ảnh | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. | User hover và di chuyển con trỏ trên ảnh, không scroll và không giữ kéo. | Kích thước và vị trí ảnh giữ nguyên. |
| AC-04 | Scroll trên ảnh đã xoay, đã kéo | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Ảnh đã xoay, phóng to và kéo đến vị trí hợp lệ. | User scroll trên một chi tiết ảnh. | Zoom tại vị trí con trỏ trên ảnh đang hiển thị, giữ góc xoay và tiếp tục từ mức zoom hiện tại. Không reset ảnh trước khi zoom. |
| AC-05 | Giữ điểm zoom khi scroll thu nhỏ ảnh về vừa vùng xem | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Ảnh đang phóng to. Con trỏ nằm trên một chi tiết lệch tâm ảnh. | User giữ vị trí con trỏ, scroll xuống đến mức ảnh nằm vừa vùng xem, tiếp tục đến mức nhỏ nhất. | Mức zoom giảm theo các mức đã quy định. Chi tiết đang trỏ được giữ tại cùng vị trí trên màn hình. Không tự đưa ảnh về giữa, không căn chỉnh mép ảnh sau scroll. Vị trí con trỏ giữ nguyên. |
| AC-06 | Double click trở về mức 1 tại vị trí con trỏ mới | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. User đã double click tại điểm A để đưa ảnh từ mức 1 lên mức 1,5. | User di chuyển con trỏ đến điểm B trên ảnh rồi double click. | Mức zoom trở về 1, lấy điểm B làm điểm zoom. Chi tiết tại B giữ nguyên vị trí trên màn hình. Không tự căn giữa ảnh, không đặt lại vị trí ảnh theo lần double click tại A. Giữ góc xoay hiện tại. |
| AC-07 | Sử dụng icon sau khi zoom bằng scroll | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. User đã scroll từ mức 1 lên mức 1,25. | [1] User click icon Phóng to.<br><br>[2] User click icon Thu nhỏ. | [1] Mức zoom thành 1,5.<br><br>[2] Mức zoom trở về 1,25.<br><br>Mỗi click lấy tâm vùng xem làm điểm zoom và tiếp tục từ mức đang xem. |
| AC-08 | Scroll sau khi zoom bằng icon | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. User đã click icon Phóng to từ mức 1 lên mức 1,25. | [1] User scroll lên một nấc trên ảnh.<br><br>[2] User scroll xuống một nấc trên ảnh. | [1] Mức zoom thành 1,5.<br><br>[2] Mức zoom trở về 1,25.<br><br>Mỗi lần scroll lấy vị trí con trỏ trên ảnh làm điểm zoom. |
| AC-09 | Scroll khi đạt mức thu nhỏ tối thiểu | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Ảnh ở mức 0,5, icon Thu nhỏ disable, icon Phóng to enable. | [1] User scroll xuống trên ảnh.<br><br>[2] User scroll lên một nấc trên ảnh. | [1] Giữ mức zoom 0,5 và vị trí ảnh, không thay đổi vị trí con trỏ, không cuộn hội thoại, không zoom trang trình duyệt.<br><br>[2] Mức zoom thành 0,75, icon Thu nhỏ enable trở lại. |
| AC-10 | Scroll khi đạt mức phóng to tối đa | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Ảnh ở mức 4, icon Phóng to disable, icon Thu nhỏ enable. | [1] User scroll lên trên ảnh.<br><br>[2] User scroll xuống một nấc trên ảnh. | [1] Giữ mức zoom 4 và vị trí ảnh, không cuộn hội thoại, không zoom trang trình duyệt.<br><br>[2] Mức zoom thành 3, icon Phóng to enable trở lại. |
| AC-11 | Double click phóng to từ mức 1 và trở về | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Kiểm tra ảnh ở mức 1 tại góc ban đầu và tại góc đã xoay. | [1] User double click trên ảnh.<br><br>[2] User double click tiếp trên ảnh. | [1] Chỉ xử lý một lần, chuyển đến mức 1,5 và lấy vị trí double click làm điểm zoom.<br><br>[2] Trở về mức 1, lấy vị trí double click tại bước này làm điểm zoom.<br><br>Cả hai bước giữ chi tiết dưới con trỏ tại cùng vị trí trên màn hình, không tự căn giữa ảnh, giữ góc xoay hiện tại. Cả hai icon Phóng to/Thu nhỏ enable. |
| AC-12 | Double click khi mức zoom khác 1 | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Ảnh đã được zoom bằng icon, scroll.<br><br>[1] Mức hiện tại nhỏ hơn 1, bao gồm mức tối thiểu.<br><br>[2] Mức hiện tại lớn hơn 1, bao gồm mức tối đa. | User double click trên ảnh. | Cả hai trường hợp đều đưa ảnh về mức 1, lấy vị trí con trỏ làm điểm zoom và giữ chi tiết đang trỏ tại cùng vị trí trên màn hình. Không tự căn giữa ảnh. Giữ góc xoay hiện tại, cả hai icon Phóng to/Thu nhỏ enable. |
| AC-13 | Scroll sau khi double click phóng to | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. User vừa double click từ mức 1 lên mức 1,5. | [1] User scroll lên một nấc trên ảnh.<br><br>[2] User scroll xuống một nấc trên ảnh. | [1] Mức zoom thành 2.<br><br>[2] Mức zoom trở về 1,5.<br><br>Điểm zoom tại vị trí con trỏ, tiếp tục từ mức vừa đạt bằng double click. |
| AC-14 | Sử dụng icon sau khi double click phóng to | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Trong từng trường hợp, user vừa double click từ mức 1 lên mức 1,5. | [1] User click icon Phóng to.<br><br>[2] User click icon Thu nhỏ. | [1] Mức zoom thành 2.<br><br>[2] Mức zoom thành 1,25.<br><br>Điểm zoom tại tâm vùng xem, tiếp tục từ mức vừa đạt bằng double click. |
| AC-15 | Double click đối với ảnh nguồn lớn và nhỏ | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Kiểm tra ảnh nguồn lớn được thu vừa vùng xem và ảnh nguồn nhỏ đã nằm vừa vùng xem. Mỗi ảnh đang ở mức 1. | [1] User double click để phóng to.<br><br>[2] User double click tiếp để trở về. | [1] Mỗi ảnh chuyển đến mức 1,5, tính từ kích thước hiển thị ban đầu của chính ảnh đó.<br><br>[2] Mỗi ảnh trở về mức 1.<br><br>Cả hai bước zoom tại vị trí con trỏ, không tự căn giữa ảnh. Không lấy kích thước file nguồn lớn để hiển thị tràn vùng xem ngay khi mở. |
| AC-16 | Thao tác zoom ngoài vùng ảnh | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. | [1] User scroll trên vùng tối, toolbar, thumbnail, nút chuyển ảnh.<br><br>[2] User double click trên vùng tối, toolbar, thumbnail, nút chuyển ảnh. | [1] Không phóng to/thu nhỏ ảnh. Scroll trên vùng tối không đóng trình xem.<br><br>[2] Không phóng to/thu nhỏ ảnh. Các thành phần điều khiển xử lý theo chức năng tương ứng. Click tại vùng tối xử lý đóng trình xem theo NR-03. |
| AC-17 | Phân biệt double click với click đơn và giữ/kéo ảnh | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. | [1] User click đơn trên ảnh.<br><br>[2] User giữ/kéo ảnh. | [1] Không zoom, không đóng trình xem.<br><br>[2] Không nhận thành double click để zoom, xử lý theo trường hợp kéo tương ứng. |
| AC-18 | Thao tác khi ảnh đang tải, tải lỗi | Trình xem là lớp tương tác trên cùng. Kiểm tra ảnh đang tải và ảnh tải lỗi. Mỗi trường hợp được thực hiện độc lập từ trạng thái này. | [1] User scroll, double click, giữ/kéo tại vùng ảnh.<br><br>[2] User click icon chuyển ảnh đang cho phép thao tác.<br><br>[3] User click vùng tối để đóng. | [1] Không zoom, không kéo ảnh.<br><br>[2] Chuyển đến ảnh được chọn theo logic hiện có, không bị chặn chỉ vì ảnh trước đang tải, tải lỗi.<br><br>[3] Trình xem đóng, giữ đúng hội thoại, vị trí cuộn và nội dung đang soạn. Kết quả tải về muộn không tự mở lại trình xem. |
| AC-19 | Click vùng tối để đóng trình xem ảnh | Trình xem là lớp tương tác trên cùng. Hội thoại có nội dung đang soạn và vị trí cuộn. | User click trực tiếp vùng tối, bắt đầu và kết thúc click tại vùng này. | Đóng trình xem, giữ đúng hội thoại, vị trí cuộn và nội dung đang soạn. Thao tác đóng không kích hoạt nút, liên kết trên hội thoại phía sau. |
| AC-20 | Click ảnh và khu vực điều khiển | Trình xem ảnh đang mở và là lớp tương tác trên cùng. | User click ảnh, toolbar, thumbnail, nút chuyển ảnh trong từng trường hợp. | Các thành phần điều khiển thực hiện chức năng tương ứng. Các thao tác không được tính là click vào vùng tối để đóng trình xem. Icon Đóng tiếp tục đóng theo chức năng của icon. |
| AC-21 | Giữ vị trí sau khi kéo ảnh phóng to để xem chi tiết | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Ảnh đã phóng to và có nội dung nằm ngoài vùng xem. | [1] User giữ chuột trái trên ảnh, kéo liên tục để xem phần bị khuất.<br><br>[2] User thả chuột trong ảnh.<br><br>[3] Trong lượt thực hiện khác, user kéo ảnh rồi thả chuột tại vùng tối. | [1] Ảnh di chuyển để user xem chi tiết theo giới hạn kéo hiện có, trình xem không đóng.<br><br>[2] Kết thúc kéo, giữ vị trí vừa kéo, mức zoom và góc xoay. Trình xem không đóng.<br><br>[3] Kết thúc kéo, giữ vị trí vừa kéo theo giới hạn hiện có, mức zoom và góc xoay. Không nhận thao tác thả chuột thành click vùng tối, trình xem không đóng. |
| AC-22 | Trả ảnh về vị trí trước khi kéo cả ảnh trong vùng tối | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. Ghi nhận vị trí, mức zoom và góc xoay trước thao tác. | [1] User giữ chuột trái, kéo cả ảnh di chuyển liên tục trong vùng nền tối.<br><br>[2] User thả chuột trong ảnh.<br><br>[3] Trong lượt thực hiện khác, user kéo cả ảnh rồi thả chuột tại vùng tối. | [1] Ảnh di chuyển theo thao tác kéo của user, trình xem không đóng.<br><br>[2] Ảnh trở về vị trí trước khi kéo, giữ mức zoom và góc xoay. Trình xem không đóng.<br><br>[3] Ảnh trở về vị trí trước khi kéo, giữ mức zoom và góc xoay. Không nhận thao tác thả chuột thành click vùng tối, trình xem không đóng. |
| AC-23 | Giữ chuột từ ảnh và thả tại vùng tối | Ảnh đã tải thành công, trình xem là lớp tương tác trên cùng. | User nhấn giữ trên ảnh rồi thả tại vùng tối. | Trình xem không đóng. Thao tác bắt đầu từ ảnh không được tính là click trực tiếp vùng tối. Nếu phát sinh kéo ảnh, vị trí sau khi thả được xử lý theo thao tác kéo tương ứng. |
| AC-24 | Hiển thị icon khi chuyển qua lại giữa các ảnh | Trình xem có ít nhất 3 ảnh, gồm ảnh nền sáng, nền tối, nhiều chi tiết. Các ảnh có thể hiển thị tại khu vực nút chuyển ảnh. | User click icon Ảnh trước/Ảnh sau để chuyển qua lại giữa các ảnh. | Icon chuyển ảnh luôn hiển thị rõ, không bị ảnh che khi chuyển sang từng ảnh. User nhìn thấy và tiếp tục click để chuyển ảnh theo logic hiện có. |
| AC-25 | Hiển thị icon chuyển ảnh khi ảnh phóng to, xoay, kéo | Trình xem ảnh đang mở với ảnh lớn có thể hiển thị tại khu vực nút chuyển ảnh. | User zoom bằng các cách hỗ trợ, xoay, kéo ảnh, thay đổi kích thước cửa sổ. | Icon chuyển ảnh vẫn nhìn thấy rõ, không bị ảnh che. Zoom, xoay, kéo ảnh không làm nút dịch chuyển, phóng to, thu nhỏ theo ảnh. Khi cửa sổ đổi kích thước, cụm nút nằm trong vùng xem, giữ vị trí tương đối và không chồng lên thumbnail, toolbar. |
| AC-26 | Tương tác nút chuyển ảnh nằm trên ảnh | Nút chuyển ảnh đang cho phép thao tác và nằm trên vùng ảnh. Trình xem là lớp tương tác trên cùng. | [1] User click icon chuyển ảnh.<br><br>[2] User scroll, double click tại nút. | [1] Chuyển ảnh theo logic hiện có, không kéo ảnh, zoom ảnh, đóng trình xem qua vùng tối.<br><br>[2] Không phóng to/thu nhỏ ảnh phía dưới. Nút nhận tương tác theo chức năng hiện có. |
| AC-27 | Thao tác khi modal mở phía trên trình xem ảnh | Modal Chuyển tiếp đang mở phía trên ảnh. | [1] User thử scroll, double click, giữ/kéo trên ảnh, click vùng tối, click nút chuyển ảnh phía sau.<br><br>[2] User đóng/hủy modal. | [1] Trình xem phía sau không nhận các thao tác. Ảnh đang xem, mức zoom, góc xoay và vị trí ảnh giữ nguyên. Icon chuyển ảnh không nằm trên modal.<br><br>[2] Chỉ đóng modal, trình xem ảnh vẫn mở và giữ trạng thái xem trước khi mở modal. Các thao tác trên trình xem hoạt động trở lại theo trạng thái hiện tại. |

## 7. Data Migration

Các hành vi mới áp dụng cho ảnh trong tin nhắn cũ và mới khi đủ điều kiện mở bằng trình xem hiện hành. Không thay đổi file ảnh nguồn và dữ liệu tin nhắn.

## 8. Change Log

| Version | Date | Description / Change | Reason |
|---|---|---|---|
| | | | |
