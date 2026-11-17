# US3 - Lịch sử trò chuyện và Cài đặt Goni

> **Tóm tắt:** Menu trái chứa lịch sử theo ngày, tìm kiếm, ghim, đổi tên, xoá cuộc trò chuyện; nút "…" trên header cho cuộc trò chuyện đang mở; Cài đặt Goni và bảng Hạn mức của bạn · **Nền tảng:** Android, iOS (React Native) · **Màn:** E1–E10 · **Số AC:** 44 · **Priority:** High · **Trạng thái:** DRAFT – chờ review
>
> **Phụ trách:** chưa gán (BE · FE mobile · QA · Design · BA)
>
> **Wireframe:** <https://claude.ai/artifact/3rCNMUEwiCTNz6eDRNz1D6> (hàng E) · **Liên quan:** US1 (hỏi đáp), US4 (đặt lịch), US7 Epic SĐT (hạn mức), hàng F (chia sẻ)

## 1. Background

* Người dùng cần quay lại các cuộc trò chuyện cũ để dùng tiếp, không phải hỏi lại từ đầu.
* Sếp muốn bố cục theo ChatGPT: lịch sử nằm trong menu trượt từ trái, không phải một tab riêng.
* Trong Goni không có thanh menu dưới, nên menu trái cũng là nơi đi tới Lịch đã đặt, Cài đặt Goni và xem hạn mức.
* Có ba loại hạn mức (chat theo %, ảnh và giọng nói theo lượt); cần một chỗ xem chung.

## 2. User Story

Là **người dùng Gopany**, tôi muốn **xem lại, tìm, sắp xếp và xoá các cuộc trò chuyện với Goni**, để **dùng tiếp việc đang dở và giữ danh sách gọn**.

## 3. Scope

**Trong phạm vi:**

* Menu trái: ô tìm, "Cuộc trò chuyện mới", "Lịch đã đặt", danh sách theo nhóm ngày, mục Đã ghim, thanh hạn mức, nút Cài đặt Goni.
* Tìm cuộc trò chuyện theo tiêu đề và nội dung.
* Nhấn giữ một dòng: đổi tên, ghim, chia sẻ, xoá.
* Nút "…" trên header cho cuộc trò chuyện đang mở.
* Trạng thái trống, tìm không ra.
* Cài đặt Goni: thông báo, hạn mức, số điện thoại, link đã chia sẻ, xoá toàn bộ lịch sử.
* Bảng "Hạn mức của bạn".

**Ngoài phạm vi:**

* Lưu trữ (archive), thư mục, nhãn · xuất cuộc trò chuyện ra tệp · khôi phục sau khi xoá.
* Luồng chia sẻ và quản lý link (hàng F) · trang Lịch đã đặt (US4) · cách tính hạn mức (US7 Epic SĐT).

## 4. User flow

* Bấm nút menu góc trái hoặc vuốt từ cạnh trái → E1.
* Ở E1: bấm một dòng → mở cuộc trò chuyện · gõ vào ô tìm → E2, không có kết quả → E8 · nhấn giữ một dòng → E3 → Đổi tên (E4) hoặc Xoá (E5).
* Tài khoản chưa có cuộc trò chuyện → E6.
* Trong một cuộc trò chuyện, bấm "…" trên header → E7.
* Ở E1: bấm thanh hạn mức → E10 · bấm nút bánh răng → E9.

## 5. Wireframe

| Màn | Nội dung |
|-----|----------|
| E1  | Menu rộng 320px trượt từ trái, phần còn lại của màn tối đi · ô "Tìm cuộc trò chuyện" · "Cuộc trò chuyện mới" · "Lịch đã đặt" · nhóm "Đã ghim" (có biểu tượng ghim) · các nhóm ngày: Hôm nay, Hôm qua, 7 ngày trước… · dòng đang mở có nền xám · cuối menu: thanh hạn mức + nút bánh răng |
| E2  | Ô tìm có từ khoá và nút X · dòng "2 kết quả cho "quảng cáo"" · mỗi kết quả: tiêu đề (từ khoá in đậm), ngày, trích đoạn có từ khoá nếu khớp trong nội dung |
| E3  | Bảng dưới: ngày + tiêu đề cuộc trò chuyện · Đổi tên · Ghim · Chia sẻ · Xoá (đỏ) |
| E4  | Hộp thoại "Đổi tên cuộc trò chuyện": ô "Tên" điền sẵn · Huỷ · Lưu |
| E5  | Hộp thoại "Xoá cuộc trò chuyện này?": tên trong ngoặc kép + cảnh báo xoá vĩnh viễn, link chia sẻ ngừng hoạt động · Huỷ · Xoá (đỏ) |
| E6  | Menu trống: biểu tượng + "Chưa có cuộc trò chuyện nào" + "Các cuộc trò chuyện với Goni sẽ được lưu ở đây." |
| E7  | Bảng dưới: tiêu đề + "4 tin nhắn · 0 ảnh · 0 tệp · Hôm nay" · Tìm trong cuộc trò chuyện · Ảnh và tệp trong cuộc trò chuyện · Chia sẻ · Lịch đã đặt của cuộc trò chuyện này · Đổi tên · Ghim · Xoá cuộc trò chuyện (đỏ) |
| E8  | "Không có kết quả cho "hoá đơn"" + "Thử từ khoá ngắn hơn, hoặc tìm theo một từ có trong câu hỏi của bạn." |
| E9  | Trang "Cài đặt Goni": nhóm Thông báo (2 công tắc) · nhóm Tài khoản (Hạn mức của bạn, Số điện thoại) · nhóm Dữ liệu (Link đã chia sẻ, Xoá toàn bộ lịch sử trò chuyện) |
| E10 | Bảng "Hạn mức của bạn": "Tất cả làm mới lúc HH:MM, sau mỗi 5 giờ." · 3 thanh: Chat (%), Tạo ảnh (lượt), Giọng nói (lượt) · nút "Xác thực số điện thoại để có thêm" |

## 6. Business Rules

| Mã  | Quy tắc |
|-----|---------|
| BR1 | **Tự lưu:** mọi cuộc trò chuyện tự lưu theo tài khoản từ câu hỏi đầu tiên và đồng bộ giữa các thiết bị. Cuộc trò chuyện chưa gửi câu nào thì không lưu. |
| BR2 | **Thứ tự:** sắp theo thời điểm có tin mới nhất, mới ở trên. Mở xem mà không gửi gì thì không đổi thứ tự. |
| BR3 | **Nhóm ngày:** Hôm nay · Hôm qua · 7 ngày trước · 30 ngày trước · sau đó theo tháng ("Tháng 10") · khác năm thì ghi cả năm ("Tháng 12, 2025"). Tính theo giờ của máy. Nhóm không có dòng nào thì không hiện. |
| BR4 | **Ghim:** tối đa 5 cuộc trò chuyện. Mục "Đã ghim" nằm trên cùng, sắp theo thời điểm ghim, mới ở trên. Cuộc trò chuyện đã ghim không hiện lại trong nhóm ngày. |
| BR5 | **Tiêu đề:** mặc định do BE đặt (US1 BR15). Người dùng đổi tên: 1–60 ký tự sau khi cắt khoảng trắng đầu cuối. Đã đổi tên thì BE không tự đặt lại. Trong menu hiện 1 dòng, quá thì "…". |
| BR6 | **Tìm kiếm:** tìm trong tiêu đề và nội dung tin nhắn của cả hai phía. Không phân biệt hoa thường; không phân biệt có dấu hay không dấu ("quang cao" tìm ra "quảng cáo"). Bắt đầu tìm từ 2 ký tự, chờ 300ms sau lần gõ cuối. Khớp tiêu đề xếp trước khớp nội dung; trong mỗi nhóm xếp mới trước. |
| BR7 | **Xoá một cuộc trò chuyện:** xoá vĩnh viễn, không có thùng rác. Kéo theo: link chia sẻ của cuộc trò chuyện đó ngừng hoạt động; lịch đã đặt gắn với cuộc trò chuyện đó bị xoá (xem Open Question 2). Ảnh Goni đã tạo trong đó cũng bị xoá khỏi Goni; ảnh người dùng đã lưu về máy thì không ảnh hưởng. |
| BR8 | **Xoá toàn bộ lịch sử:** xoá mọi cuộc trò chuyện, mọi link chia sẻ, mọi lịch đã đặt. Phải xác nhận bằng hộp thoại. Không ảnh hưởng hạn mức đã dùng và trạng thái xác thực SĐT. |
| BR9 | **Tải danh sách:** tải 30 dòng mỗi lần, cuộn gần cuối thì tải tiếp. |
| BR10 | **Menu:** mở bằng nút menu hoặc vuốt từ cạnh trái vào. Đóng bằng chạm vùng tối, vuốt sang trái, hoặc phím Back (Android). Mở menu thì bàn phím hạ xuống. |
| BR11 | **Thanh hạn mức cuối menu:** hiện % chat đã dùng và giờ làm mới theo US7 Epic SĐT BR5. Bấm vào mở E10. Chưa có khung 5 giờ nào đang chạy thì hiện "Hạn mức 5 giờ · đã dùng 0%", không hiện giờ làm mới. |
| BR12 | **Hạn mức của bạn (E10):** Chat hiện %, không hiện số câu (US7 Epic SĐT BR5). Tạo ảnh và Giọng nói hiện "còn X / Y lượt". Ba loại dùng chung một khung 5 giờ (xem Open Question 4). Tài khoản đã xác thực SĐT thì không có nút xác thực ở cuối bảng. |
| BR13 | **Thông báo trong Cài đặt:** hai công tắc độc lập: "Kết quả của lịch đã đặt" và "Hạn mức mở lại". Máy chưa cấp quyền thông báo thì công tắc tắt; bật lên sẽ xin quyền của máy. Người dùng đã từ chối quyền thì chỉ cách vào Cài đặt của máy. |
| BR14 | **Số liệu ở E7:** số tin nhắn đếm cả hai phía ở bản đang hiển thị; số ảnh và tệp đếm cả thứ người dùng gửi và thứ Goni tạo. |

## 7. Acceptance Criteria

*Cột "Kết quả mong đợi": **FE** = kiểm tra ngay trên màn · **BE** = kiểm tra sau khi gọi server · nội dung trong "…" là câu hiển thị chính xác. Cột Mã lỗi BE do BE điền.*

| Mã  | Tình huống | Kết quả mong đợi | Mã lỗi BE |
|-----|------------|------------------|-----------|
| **Mở và đóng menu (E1)** |            |                  |           |
| AC1 | Bấm nút menu góc trái, hoặc vuốt từ cạnh trái | Menu trượt ra từ trái, rộng 320px · phần còn lại tối đi · bàn phím hạ |           |
| AC2 | Chạm vùng tối, vuốt menu sang trái, hoặc bấm Back (Android) | Menu đóng, về đúng màn trước đó |           |
| AC3 | Mở menu khi đang ở một cuộc trò chuyện | Dòng của cuộc trò chuyện đó có nền xám và nằm trong vùng nhìn |           |
| AC4 | Có cuộc trò chuyện ở nhiều ngày | Hiện đúng nhóm theo BR3, thứ tự theo BR2 |           |
| AC5 | Tiêu đề dài | Hiện 1 dòng, cắt bằng "…" |           |
| AC6 | Bấm một dòng | Menu đóng · mở cuộc trò chuyện đó ở tin cuối cùng |           |
| AC7 | Bấm "Cuộc trò chuyện mới" | Menu đóng · mở màn trống B1, bàn phím mở |           |
| AC8 | Bấm "Lịch đã đặt" | Mở trang Lịch đã đặt (US4) |           |
| AC9 | Cuộn gần cuối danh sách khi có hơn 30 cuộc trò chuyện | Tải thêm 30 dòng, có vòng xoay nhỏ ở cuối trong lúc tải |           |
| AC10 | Mất mạng khi mở menu | Hiện danh sách đã tải lần gần nhất · dòng "Mất kết nối mạng. Danh sách có thể chưa mới nhất." ở đầu danh sách |           |
| **Tìm kiếm (E2, E8)** |            |                  |           |
| AC11 | Gõ 1 ký tự | Chưa tìm, danh sách giữ nguyên |           |
| AC12 | Gõ từ 2 ký tự, ngừng gõ 300ms | BE tìm theo BR6 · hiện "N kết quả cho "\[từ khoá\]"" · từ khoá in đậm trong tiêu đề hoặc trích đoạn |           |
| AC13 | Khớp trong nội dung, không khớp tiêu đề | Dưới tiêu đề hiện ngày + trích đoạn có từ khoá, dạng "…chạy **quảng cáo** 30 giây…" |           |
| AC14 | Gõ không dấu | "quang cao" tìm ra cuộc trò chuyện có "quảng cáo" |           |
| AC15 | Bấm một kết quả | Mở cuộc trò chuyện · nếu khớp trong nội dung thì cuộn tới tin có từ khoá |           |
| AC16 | Bấm X trong ô tìm | Xoá từ khoá, về danh sách đầy đủ |           |
| AC17 | Không có kết quả | "Không có kết quả cho "\[từ khoá\]"" + "Thử từ khoá ngắn hơn, hoặc tìm theo một từ có trong câu hỏi của bạn." |           |
| AC18 | Tìm khi mất mạng | "Không tìm được khi mất mạng. Kiểm tra kết nối rồi thử lại." |           |
| **Nhấn giữ một dòng (E3)** |            |                  |           |
| AC19 | Nhấn giữ một dòng | Rung nhẹ · bảng dưới hiện ngày + tiêu đề đầy đủ (tối đa 2 dòng) · 4 mục: "Đổi tên", "Ghim", "Chia sẻ", "Xoá" (đỏ) |           |
| AC20 | Dòng đang được ghim | Mục thứ hai ghi "Bỏ ghim" |           |
| AC21 | Bấm "Ghim" | Bảng đóng · dòng chuyển lên mục "Đã ghim", có biểu tượng ghim · thông báo nổi "Đã ghim" |           |
| AC22 | Bấm "Ghim" khi đã có 5 dòng ghim | Không ghim · thông báo: "Bạn chỉ ghim được tối đa 5 cuộc trò chuyện. Hãy bỏ ghim bớt." |           |
| AC23 | Bấm "Bỏ ghim" | Dòng về lại đúng nhóm ngày của nó |           |
| AC24 | Bấm "Chia sẻ" | Mở luồng chia sẻ (hàng F) cho cuộc trò chuyện đó |           |
| **Đổi tên (E4)** |            |                  |           |
| AC25 | Bấm "Đổi tên" | Hộp thoại "Đổi tên cuộc trò chuyện" · ô "Tên" điền sẵn tên hiện tại, chọn sẵn toàn bộ chữ · bàn phím mở |           |
| AC26 | Ô rỗng, chỉ có khoảng trắng, hoặc không đổi so với tên cũ | FE · nút "Lưu" mờ |           |
| AC27 | Gõ quá 60 ký tự | FE · không nhận thêm ký tự |           |
| AC28 | Bấm "Lưu"  | Lưu tên mới · cập nhật ngay trong menu và trên header · thứ tự danh sách không đổi |           |
| AC29 | Bấm "Huỷ" hoặc chạm ra ngoài | Đóng hộp thoại, không đổi gì |           |
| AC30 | Lưu bị lỗi | Hộp thoại vẫn mở, giữ chữ đã gõ · thông báo: "Chưa đổi được tên. Vui lòng thử lại." |           |
| **Xoá (E5)** |            |                  |           |
| AC31 | Bấm "Xoá"  | Hộp thoại "Xoá cuộc trò chuyện này?" · ""\[Tên\]" sẽ bị xoá vĩnh viễn, không khôi phục được. Link đã chia sẻ của cuộc trò chuyện này cũng ngừng hoạt động." · nút "Huỷ", "Xoá" (đỏ) |           |
| AC32 | Cuộc trò chuyện có lịch đã đặt | Câu cảnh báo thêm: "Lịch đã đặt trong cuộc trò chuyện này cũng bị xoá." |           |
| AC33 | Bấm "Xoá"  | Xoá theo BR7 · dòng biến mất khỏi menu · thông báo nổi "Đã xoá cuộc trò chuyện" |           |
| AC34 | Xoá đúng cuộc trò chuyện đang mở | Sau khi xoá, chuyển về màn trống B1 |           |
| AC35 | Xoá bị lỗi | Dòng vẫn còn · thông báo: "Chưa xoá được. Vui lòng thử lại." |           |
| **Trạng thái trống (E6)** |            |                  |           |
| AC36 | Tài khoản chưa có cuộc trò chuyện nào mở menu | "Chưa có cuộc trò chuyện nào" + "Các cuộc trò chuyện với Goni sẽ được lưu ở đây." · ô tìm, "Cuộc trò chuyện mới", "Lịch đã đặt", thanh hạn mức vẫn có |           |
| **Nút "…" trên header (E7)** |            |                  |           |
| AC37 | Bấm "…" khi đang ở một cuộc trò chuyện | Bảng dưới: tiêu đề + dòng số liệu theo BR14 · 7 mục như wireframe |           |
| AC38 | Bấm "Tìm trong cuộc trò chuyện" | Hiện thanh tìm ở đầu màn chat · gõ thì tô nền các chỗ khớp, có "1/5" và mũi tên lên xuống để nhảy giữa các chỗ khớp |           |
| AC39 | Bấm "Ảnh và tệp trong cuộc trò chuyện" | Mở lưới ảnh và danh sách tệp của cuộc trò chuyện · chưa có thì ghi "Chưa có ảnh hay tệp nào" |           |
| AC40 | Bấm "Lịch đã đặt của cuộc trò chuyện này" | Mở trang Lịch đã đặt đã lọc theo cuộc trò chuyện này · cuộc trò chuyện không có lịch thì mục này ẩn |           |
| AC41 | Đổi tên, Ghim, Chia sẻ, Xoá từ E7 | Hoạt động như AC21–AC35 |           |
| **Cài đặt Goni và Hạn mức (E9, E10)** |            |                  |           |
| AC42 | Bấm nút bánh răng cuối menu | Mở trang "Cài đặt Goni" với 3 nhóm: Thông báo, Tài khoản, Dữ liệu · dòng "Số điện thoại" ghi "Chưa xác thực" hoặc số đã che giữa "09•• ••• 678" |           |
| AC43 | Bấm "Xoá toàn bộ lịch sử trò chuyện" | Hộp thoại xác nhận: "Xoá toàn bộ lịch sử trò chuyện?" · "Tất cả cuộc trò chuyện, link đã chia sẻ và lịch đã đặt sẽ bị xoá vĩnh viễn." · "Huỷ", "Xoá tất cả" (đỏ) · xoá xong về màn trống B0 |           |
| AC44 | Bấm thanh hạn mức cuối menu, hoặc "Hạn mức của bạn" trong Cài đặt | Mở bảng E10 theo BR12 · thanh đổi màu cam từ 80%, đen ở 100% · bấm X thì đóng |           |

## 8. Dependencies

* BE: API danh sách có phân trang, tìm kiếm toàn văn không dấu, ghim, đổi tên, xoá, xoá tất cả, số liệu cuộc trò chuyện, hạn mức 3 loại.
* US1: tiêu đề tự đặt. US4: trang Lịch đã đặt và quan hệ lịch với cuộc trò chuyện. Hàng F: chia sẻ và danh sách link.
* US7 Epic SĐT và US8 Epic SĐT (Admin): con số hạn mức chat; cần bổ sung cấu hình số lượt ảnh và giọng nói.
* Design: Figma final cho E1–E10.
* QA: tài khoản có hơn 30 cuộc trò chuyện trải nhiều tháng; tài khoản trống; dữ liệu có dấu tiếng Việt để test tìm không dấu.

## 9. Open Questions

| #   | Câu hỏi | Người chốt | Kết quả |
|-----|---------|------------|---------|
| 1   | Tìm kiếm toàn văn không dấu trong nội dung tin nhắn có làm được ở bản đầu không, hay bản đầu chỉ tìm theo tiêu đề? | BE         |         |
| 2   | Xoá cuộc trò chuyện có lịch đã đặt: xoá luôn lịch (đề xuất), hay giữ lịch và tạo cuộc trò chuyện mới khi lịch chạy? | Hường      |         |
| 3   | Có giới hạn số cuộc trò chuyện lưu cho một tài khoản, hoặc tự xoá sau một thời gian không? | Hường, BE  |         |
| 4   | Lượt ảnh và giọng nói dùng chung khung 5 giờ với chat, hay có khung riêng? Số lượt mặc định cho tài khoản chưa xác thực và đã xác thực? | Hường, BE  |         |
| 5   | "Tìm trong cuộc trò chuyện" và "Ảnh và tệp trong cuộc trò chuyện" (AC38, AC39) có vào bản đầu không? Wireframe chưa vẽ màn riêng. | Hường      |         |
| 6   | Số ghim tối đa là 5 có phù hợp không? | Hường      |         |

## 10. Lịch sử thay đổi

| Ngày | Nội dung | Người quyết định |
|------|----------|------------------|
| 16/11/2026 | Đổi tên US-E thành US3; các tham chiếu tới Epic SĐT ghi rõ "US2 Epic SĐT", "US7 Epic SĐT", "US8 Epic SĐT" | Hường            |
| 16/11/2026 | Bản nháp đầu, viết theo wireframe bố cục ChatGPT (E1–E10) | Hường            |
