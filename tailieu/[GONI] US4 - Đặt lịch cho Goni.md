# US4 – Đặt lịch cho Goni

> **Tóm tắt:** Đặt lịch bằng lời ngay trong hội thoại; Goni tự chạy câu hỏi đúng giờ, gửi kết quả vào cuộc trò chuyện và báo qua thông báo; sửa, tạm dừng, chạy ngay, xoá lịch; trang Lịch đã đặt · **Nền tảng:** Android, iOS (React Native) · **Màn:** G1–G13 · **Số AC:** 50 · **Priority:** Medium · **Trạng thái:** DRAFT – chờ review
>
> **Phụ trách:** chưa gán (BE · FE mobile · QA · Design · BA)
>
> **Wireframe:** <https://claude.ai/artifact/3rCNMUEwiCTNz6eDRNz1D6> (hàng G) · **Liên quan:** US1 (hỏi đáp), US3 (menu trái, cài đặt), US7 Epic SĐT (hạn mức)

## 1. Background

* Người dùng làm marketing có những việc lặp lại theo tuần: lên ý tưởng bài đăng, tóm tắt tin, nhắc lên bài. Đặt lịch giúp Goni tự làm đúng giờ.
* Sếp muốn theo cách ChatGPT làm: đặt bằng lời trong hội thoại, trong chat chỉ có một chip nhỏ, bấm chip mới mở bảng sửa.
* Mỗi lần lịch chạy là một câu hỏi gửi qua tài khoản ChatGPT dùng chung, nên phải tính hạn mức và giới hạn số lịch để tránh tốn chi phí khi người dùng không còn dùng.

## 2. User Story

Là **người dùng Gopany**, tôi muốn **nhờ Goni tự làm một việc vào giờ cố định và báo cho tôi khi xong**, để **không phải nhớ và gõ lại cùng một yêu cầu mỗi tuần**.

## 3. Scope

**Trong phạm vi:**

* Đặt lịch bằng lời trong hội thoại; chip lịch trong chat.
* Bảng sửa lịch: tên, nội dung, thông báo, lặp lại, ngày bắt đầu, giờ.
* Kiểu lặp lại: không lặp, hằng ngày, các ngày trong tuần, hằng tuần, hằng tháng, tuỳ chỉnh.
* Menu "…" của bảng sửa: chạy ngay, mở cuộc trò chuyện, tạm dừng, thông báo, xoá.
* Trang Lịch đã đặt: 3 tab, mẫu gợi ý, nút Lịch mới.
* Lịch chạy đúng giờ, kết quả vào cuộc trò chuyện, thông báo đẩy.
* Xin quyền thông báo sau khi đặt lịch lần đầu.
* Các trường hợp: hết hạn mức lúc đến giờ, đủ số lịch, lịch tạm dừng.

**Ngoài phạm vi:**

* Lịch tạo ảnh, lịch có tệp đính kèm · lịch gửi kết quả qua email hay Zalo · chia sẻ lịch cho người khác · lịch chạy theo sự kiện (không theo giờ).
* Trang Admin cấu hình con số.

## 4. User flow

 ![](attachments/fb823708-9a79-4db5-83cf-c154502bd08c.png " =2720x4860")

> Ghi chú QA (chép lại nội dung ảnh user flow để đọc được dạng chữ, 17/11/2026):
> Gõ yêu cầu trong chat (Ô nhập · G1) → **Đủ việc và giờ?** Không → Goni hỏi lại giờ (chọn giờ rồi đặt lại) · Có → **Giờ hợp lệ? (cách ≥ 5 phút)** [nhánh vào thứ hai: Bảng tạo lịch từ trang Lịch đã đặt] Không → Báo chọn giờ khác (chưa tạo lịch) · Có → **Đủ 5 lịch? (đang hoạt động)** Có → Thẻ đủ lịch · G12 (không tính hạn mức) · Không → **Tạo lịch, hiện chip** (Đã đặt lịch · G2) → **Máy có quyền thông báo?** Không → Thẻ Bật thông báo (bấm Bật mới xin quyền) → nhập lại · Có → **Chờ đến giờ hẹn** (giờ Việt Nam UTC+7) → **Đang hoạt động?** Không → Không chạy · G13 (chip xám, Chạy tiếp) · Có → **Còn hạn mức?** Không → Không chạy · G11 (Chạy bù hoặc bỏ qua) · Có → **BE chạy câu hỏi** (kết quả vào chat · G6) → **Bật thông báo? (và có quyền)** Có → Thông báo đẩy · G5 (bấm thì mở chat) → nhập lại · Không → **Lịch có lặp?** Có → Chờ lần tới (quay lại Chờ đến giờ hẹn) · Không → **Đã hoàn thành** (tab Đã hoàn thành).

## 5. Wireframe

| Màn | Nội dung |
|-----|----------|
| G1  | Ô nhập có yêu cầu: "Mỗi sáng thứ Hai lúc 8 giờ, gợi ý cho mình 3 ý tưởng bài đăng Facebook cho shop nến thơm" |
| G2  | Câu hỏi · chip lịch "T2 08:00 · Ý tưởng bài đăng sáng thứ Hai" · nhãn xanh lá "Đã đặt lịch" · câu xác nhận của Goni có giờ, nơi nhận kết quả và ngày chạy đầu · thẻ "Bật thông báo để Goni báo đúng giờ" + nút "Bật" |
| G3  | Bảng "Sửa lịch": X · "…" · nút tích lưu · ô tên · ô nội dung · công tắc "Thông báo khi có kết quả" · dòng Lặp lại · Ngày bắt đầu · Giờ · ghi chú "Mỗi lần chạy tính vào hạn mức như một câu hỏi. Ngày và giờ chọn bằng lịch và bánh xe giờ của máy." |
| G7  | Danh sách kiểu lặp: Không lặp lại · Hằng ngày · Các ngày trong tuần (T2–T6) · Hằng tuần · Hằng tháng · Tuỳ chỉnh… · chọn Hằng tuần thì có hàng "Vào ngày" với 7 nút T2–CN |
| G8  | Menu "…": Chạy ngay · Mở cuộc trò chuyện · Tạm dừng · Thông báo · Xoá lịch (đỏ) · ghi chú "Chạy ngay tính vào hạn mức như một câu hỏi." |
| G9  | Hộp thoại "Xoá lịch này?" · Huỷ · Xoá (đỏ) |
| G4  | Trang "Lịch đã đặt": 3 tab Đang hoạt động · Đã tạm dừng · Đã hoàn thành · mỗi lịch: biểu tượng, tên, "Hằng tuần · T2 08:00 · lần tới T2, 16/11", nút "…" · mục "Mẫu gợi ý" 4 dòng · nút nổi "+ Lịch mới" |
| G10 | Tab trống: "Chưa có lịch nào đã hoàn thành" + giải thích |
| G5  | Thông báo đẩy trên màn khoá: "GONI · Kết quả theo lịch đã sẵn sàng · \[tóm tắt\]. Chạm để xem." |
| G6  | Cuộc trò chuyện: chip lịch · câu trả lời của lần chạy · chip "Sửa lịch", "Tạm dừng lịch" |
| G11 | Thẻ cam "Lịch T2 08:00 chưa chạy được" + lý do + nút "Chạy bù ngay", "Bỏ qua lần này" |
| G12 | Thẻ "Bạn đang có 5 lịch hoạt động, là mức tối đa" + nút "Xem lịch đã đặt" |
| G13 | Chip lịch màu xám · nhãn "Đã tạm dừng" · chip "Chạy tiếp lịch", "Sửa lịch" |

## 6. Business Rules

| Mã  | Quy tắc |
|-----|---------|
| BR1 | **Cách tạo:** (a) gõ yêu cầu có thời gian trong hội thoại, Goni tự nhận ra và đặt lịch; (b) bấm "+ Lịch mới" hoặc một mẫu gợi ý ở trang Lịch đã đặt. Cách (a) đặt lịch ngay, không có bước xác nhận; người dùng sửa hoặc xoá qua chip. |
| BR2 | **Một lịch gồm:** tên (1–60 ký tự), nội dung câu hỏi (1–1.000 ký tự), kiểu lặp, ngày bắt đầu, giờ (bước 5 phút), bật/tắt thông báo, trạng thái, cuộc trò chuyện gắn với lịch. |
| BR3 | **Gắn với cuộc trò chuyện:** lịch tạo trong hội thoại thì gắn với cuộc trò chuyện đó. Lịch tạo từ trang Lịch đã đặt thì BE tạo một cuộc trò chuyện mới mang tên lịch. Mọi kết quả của lịch gửi vào cuộc trò chuyện đã gắn. |
| BR4 | **Trạng thái:** Đang hoạt động · Đã tạm dừng · Đã hoàn thành. Lịch không lặp chuyển sang Đã hoàn thành sau khi chạy xong. Lịch lặp không tự hoàn thành. |
| BR5 | **Kiểu lặp:** Không lặp lại · Hằng ngày · Các ngày trong tuần (T2–T6) · Hằng tuần (chọn 1 hoặc nhiều thứ) · Hằng tháng (theo ngày của Ngày bắt đầu; tháng không có ngày đó thì chạy vào ngày cuối tháng) · Tuỳ chỉnh (mỗi N ngày hoặc N tuần, N từ 1 đến 30). |
| BR6 | **Múi giờ:** giờ của lịch tính theo múi giờ Việt Nam (UTC+7), không đổi theo múi giờ của máy. |
| BR7 | **Khoảng cách tối thiểu:** giờ chạy lần đầu phải sau thời điểm hiện tại ít nhất 5 phút. Hai lần chạy của cùng một lịch cách nhau ít nhất 1 giờ. |
| BR8 | **Giới hạn số lịch:** mỗi tài khoản tối đa **5 lịch Đang hoạt động** (số tạm, chỉnh được trong Admin). Lịch Đã tạm dừng và Đã hoàn thành không tính. Tiếp tục một lịch đã tạm dừng khi đã đủ 5 thì bị chặn. |
| BR9 | **Tính hạn mức:** mỗi lần chạy (đúng giờ, Chạy ngay, Chạy bù) tính 1 câu theo US7 Epic SĐT BR2, ở chế độ Tức thì (xem Open Question 3). Chạy lỗi thì không tính. Việc đặt lịch bằng lời trong hội thoại (câu ở G1) tính 1 câu. |
| BR10 | **Đến giờ mà hết hạn mức:** lịch không chạy, không tự chạy bù. Trong cuộc trò chuyện hiện thẻ báo (G11) và gửi thông báo đẩy. Lần chạy kế tiếp của lịch lặp không bị ảnh hưởng. |
| BR11 | **Đến giờ mà hệ thống lỗi** (tài khoản dùng chung quá tải, lỗi mạng phía BE): BE tự thử lại tối đa 3 lần trong 15 phút. Vẫn lỗi thì hiện thẻ báo lỗi trong cuộc trò chuyện với nút "Chạy lại", không tính hạn mức. |
| BR12 | **Thông báo đẩy:** gửi khi lịch chạy xong và công tắc thông báo của lịch đang bật. Tiêu đề: "Kết quả theo lịch đã sẵn sàng". Nội dung: tóm tắt tối đa 100 ký tự + "Chạm để xem." Máy chưa cấp quyền thì không gửi được; kết quả vẫn nằm trong cuộc trò chuyện. |
| BR13 | **Xin quyền thông báo:** không xin lúc mới vào app. Sau khi đặt lịch mà máy chưa cấp quyền, hiện thẻ "Bật thông báo để Goni báo đúng giờ" trong hội thoại; chỉ khi bấm "Bật" mới hiện hộp thoại quyền của máy. Thẻ hiện tối đa 1 lần cho mỗi lịch và không hiện lại sau khi người dùng đã cấp quyền. |
| BR14 | **Chip lịch:** hiện "\[thứ/ngày\] \[giờ\] · \[tên lịch\]", dùng ngày tương đối (Hôm nay, Mai, T2, T4 04/11). Lịch đang hoạt động: biểu tượng và giờ màu xanh (bấm được). Lịch tạm dừng: màu xám. Lịch đã xoá: chip gạch ngang, không bấm được, ghi "Lịch đã xoá". |
| BR15 | **Sửa lịch:** đổi được mọi trường. Thay đổi có hiệu lực từ lần chạy kế tiếp. Các kết quả cũ không đổi. |
| BR16 | **Xoá lịch:** lịch không chạy nữa; các kết quả đã có vẫn nằm trong cuộc trò chuyện. Xoá cuộc trò chuyện thì lịch gắn với nó cũng bị xoá (US3 BR7). |
| BR17 | **Tự tạm dừng:** lịch lặp chạy 5 lần liên tiếp mà người dùng không mở kết quả lần nào thì tự chuyển Đã tạm dừng và gửi 1 thông báo "Lịch \[tên\] đã tạm dừng vì bạn chưa xem các kết quả gần đây." (đề xuất để tiết kiệm chi phí, xem Open Question 4). |
| BR18 | **Lần tới:** mỗi lịch đang hoạt động luôn hiện thời điểm chạy kế tiếp. BE tính và trả về; app không tự tính. |

## 7. Acceptance Criteria

*Cột "Kết quả mong đợi": **FE** = kiểm tra ngay trên màn · **BE** = kiểm tra sau khi gọi server · nội dung trong "…" là câu hiển thị chính xác. Cột Mã lỗi BE do BE điền.*

| Mã  | Tình huống | Kết quả mong đợi | Mã lỗi BE |
|-----|------------|------------------|-----------|
| **Đặt lịch bằng lời (G1, G2)** |            |                  |           |
| AC1 | Gửi yêu cầu có đủ việc cần làm, thời gian và kiểu lặp | BE tạo lịch theo BR1–BR3 · trong chat hiện: câu hỏi → chip lịch → nhãn "Đã đặt lịch" → câu xác nhận dạng "Đã đặt lịch. Mỗi sáng thứ Hai lúc 8:00, Goni sẽ gửi … vào cuộc trò chuyện này và báo cho bạn qua thông báo. Lần đầu: T2, 16/11." |           |
| AC2 | Yêu cầu thiếu giờ ("mỗi thứ Hai nhắc mình…") | Goni hỏi lại giờ bằng thẻ lựa chọn (US1 BR13) với các giờ gợi ý 07:00, 08:00, 12:00, 20:00 + "Khác, mình tự nhập" · chưa tạo lịch |           |
| AC3 | Yêu cầu không nói kiểu lặp ("8 giờ sáng mai nhắc mình…") | Tạo lịch Không lặp lại · câu xác nhận ghi rõ "một lần, vào Mai lúc 08:00" |           |
| AC4 | Thời gian đã qua hoặc cách hiện tại dưới 5 phút | Không tạo · Goni trả lời: "Giờ này đã qua hoặc quá gần. Bạn chọn giờ khác cách bây giờ ít nhất 5 phút nhé." |           |
| AC5 | Tên lịch   | BE tự đặt tên ngắn theo nội dung, tối đa 60 ký tự |           |
| AC6 | Đặt lịch khi máy chưa cấp quyền thông báo | Dưới câu xác nhận hiện thẻ "Bật thông báo để Goni báo đúng giờ" + "Không bật thì kết quả vẫn nằm trong cuộc trò chuyện này." + nút "Bật" |           |
| AC7 | Bấm "Bật"  | Hiện hộp thoại quyền của máy · đồng ý: thẻ đổi thành dòng "Đã bật thông báo" · từ chối: thẻ ẩn, không hỏi lại cho lịch này |           |
| AC8 | Máy đã cấp quyền thông báo | Không hiện thẻ ở AC6 |           |
| AC9 | Đặt lịch khi đã có 5 lịch đang hoạt động | Không tạo · thẻ "Bạn đang có 5 lịch hoạt động, là mức tối đa" + "Tạm dừng hoặc xoá bớt một lịch để đặt lịch mới. Yêu cầu này chưa được đặt và không tính hạn mức." + nút "Xem lịch đã đặt" → G4 |           |
| **Chip lịch** |            |                  |           |
| AC10 | Bấm chip lịch đang hoạt động hoặc tạm dừng | Mở bảng Sửa lịch (G3) của lịch đó |           |
| AC11 | Lịch đã bị xoá | Chip gạch ngang, ghi "Lịch đã xoá", không bấm được |           |
| AC12 | Sửa tên hoặc giờ của lịch | Mọi chip của lịch đó trong cuộc trò chuyện cập nhật theo |           |
| **Bảng sửa lịch (G3)** |            |                  |           |
| AC13 | Mở bảng    | Trượt từ dưới lên, cao gần hết màn · các trường điền sẵn giá trị hiện tại · nút tích ở góc phải mờ khi chưa đổi gì |           |
| AC14 | Xoá trống ô tên hoặc ô nội dung | FE · nút tích mờ · dòng lỗi dưới ô: "Vui lòng nhập tên lịch." / "Vui lòng nhập nội dung cho Goni." |           |
| AC15 | Gõ quá 60 ký tự ở tên, quá 1.000 ký tự ở nội dung | FE · không nhận thêm ký tự |           |
| AC16 | Bấm ô Ngày bắt đầu | Mở lịch chọn ngày của máy · không chọn được ngày đã qua |           |
| AC17 | Bấm ô Giờ  | Mở bánh xe giờ của máy, bước 5 phút, dạng 24 giờ |           |
| AC18 | Chọn ngày và giờ cách hiện tại dưới 5 phút | Dòng lỗi: "Chọn giờ cách bây giờ ít nhất 5 phút." · nút tích mờ |           |
| AC19 | Bật/tắt "Thông báo khi có kết quả" | Bật khi máy chưa cấp quyền thì xin quyền của máy; bị từ chối thì công tắc về tắt + dòng "Bật thông báo cho Gopany trong Cài đặt của máy để nhận kết quả." |           |
| AC20 | Bấm nút tích | Lưu · đóng bảng · thông báo nổi "Đã lưu lịch" · chip và trang Lịch đã đặt cập nhật · "lần tới" tính lại |           |
| AC21 | Bấm X khi đã đổi mà chưa lưu | Hộp thoại "Bỏ thay đổi?" · "Tiếp tục sửa", "Bỏ" |           |
| AC22 | Lưu bị lỗi | Bảng vẫn mở, giữ giá trị đã nhập · thông báo: "Chưa lưu được lịch. Vui lòng thử lại." |           |
| **Lặp lại (G7)** |            |                  |           |
| AC23 | Bấm dòng Lặp lại | Mở danh sách 6 kiểu, kiểu đang chọn có dấu tích |           |
| AC24 | Chọn "Hằng tuần" | Hiện hàng "Vào ngày" với 7 nút T2, T3, T4, T5, T6, T7, CN · chọn được nhiều thứ · phải còn ít nhất 1 thứ được chọn |           |
| AC25 | Chọn "Hằng tháng" | Dòng Lặp lại ghi "Hằng tháng · ngày \[N\]" theo Ngày bắt đầu · N là 29, 30, 31 thì có ghi chú "Tháng không có ngày này sẽ chạy vào ngày cuối tháng." |           |
| AC26 | Chọn "Tuỳ chỉnh…" | Mở ô chọn "Mỗi \[N\] \[ngày/tuần\]", N từ 1 đến 30 |           |
| AC27 | Chọn "Không lặp lại" | Dòng "Ngày bắt đầu" đổi nhãn thành "Ngày" |           |
| AC28 | Sau khi chọn kiểu lặp | Dòng Lặp lại hiện tóm tắt, ví dụ "Hằng tuần · T2, T5" |           |
| **Menu "…" (G8, G9)** |            |                  |           |
| AC29 | Bấm "…" trên bảng sửa hoặc trên một dòng ở G4 | Menu: "Chạy ngay", "Mở cuộc trò chuyện", "Tạm dừng" (lịch đang tạm dừng thì ghi "Chạy tiếp"), "Thông báo", "Xoá lịch" (đỏ) · ghi chú "Chạy ngay tính vào hạn mức như một câu hỏi." |           |
| AC30 | Bấm "Chạy ngay" khi còn hạn mức | Đóng bảng · mở cuộc trò chuyện của lịch · Goni trả lời như một lần chạy · lịch định kỳ không đổi |           |
| AC31 | Bấm "Chạy ngay" khi hết hạn mức | Không chạy · hiện màn hết hạn mức theo US7 Epic SĐT |           |
| AC32 | Bấm "Tạm dừng" | Lịch chuyển Đã tạm dừng · chip xám · thông báo nổi "Đã tạm dừng lịch" |           |
| AC33 | Bấm "Chạy tiếp" khi chưa đủ 5 lịch hoạt động | Lịch về Đang hoạt động · "lần tới" tính từ thời điểm hiện tại, không chạy bù các lần đã lỡ |           |
| AC34 | Bấm "Chạy tiếp" khi đã đủ 5 lịch hoạt động | Không đổi · thông báo: "Bạn đang có 5 lịch hoạt động, là mức tối đa. Hãy tạm dừng hoặc xoá bớt một lịch." |           |
| AC35 | Bấm "Xoá lịch" | Hộp thoại "Xoá lịch này?" · ""\[Tên lịch\]" sẽ không chạy nữa. Các kết quả đã có vẫn nằm trong cuộc trò chuyện." · "Huỷ", "Xoá" (đỏ) |           |
| AC36 | Xác nhận "Xoá" | Xoá theo BR16 · đóng bảng · thông báo nổi "Đã xoá lịch" · chip đổi theo AC11 |           |
| **Trang Lịch đã đặt (G4, G10)** |            |                  |           |
| AC37 | Mở từ menu trái | Trang có 3 tab; mặc định "Đang hoạt động" · mỗi dòng: tên + "\[kiểu lặp\] · \[giờ\] · lần tới \[ngày\]" · sắp theo lần tới gần nhất |           |
| AC38 | Tab "Đã tạm dừng" / "Đã hoàn thành" | Dòng ghi "Tạm dừng từ \[ngày\]" / "Đã chạy \[ngày giờ\]" · sắp mới trước |           |
| AC39 | Tab chưa có lịch | "Chưa có lịch nào đang hoạt động" / "…đã tạm dừng" / "…đã hoàn thành" + một dòng giải thích · tab Đang hoạt động trống vẫn có mục Mẫu gợi ý |           |
| AC40 | Bấm một dòng lịch | Mở bảng Sửa lịch |           |
| AC41 | Bấm một mẫu gợi ý hoặc "+ Lịch mới" | Mở bảng "Lịch mới" cùng dạng G3 · bấm mẫu thì điền sẵn tên, nội dung, kiểu lặp, giờ · lưu thì tạo lịch theo BR3 |           |
| AC42 | Bấm "+ Lịch mới" khi đã đủ 5 lịch | Không mở bảng · thông báo như AC34 |           |
| **Đến giờ (G5, G6)** |            |                  |           |
| AC43 | Đến giờ, còn hạn mức | BE chạy câu hỏi của lịch · kết quả thêm vào cuộc trò chuyện: chip lịch + câu trả lời + chip "Sửa lịch", "Tạm dừng lịch" · tính 1 câu hạn mức · cuộc trò chuyện lên đầu danh sách lịch sử |           |
| AC44 | Lịch chạy xong, thông báo bật, máy đã cấp quyền | Gửi thông báo đẩy theo BR12 trong vòng 1 phút sau khi có kết quả |           |
| AC45 | Bấm thông báo đẩy | Mở app thẳng vào cuộc trò chuyện của lịch, cuộn tới kết quả vừa có · chưa đăng nhập thì đăng nhập xong mới vào |           |
| AC46 | Đang mở chính cuộc trò chuyện đó lúc lịch chạy | Kết quả hiện dần như một câu trả lời thường · không gửi thông báo đẩy |           |
| AC47 | Lịch không lặp chạy xong | Chuyển sang tab Đã hoàn thành |           |
| **Ngoại lệ (G11–G13)** |            |                  |           |
| AC48 | Đến giờ mà hết hạn mức | Không chạy · trong cuộc trò chuyện: chip lịch + thẻ "Lịch \[T2 08:00\] chưa chạy được" + "Lúc đó bạn đã hết hạn mức 5 giờ. Hạn mức mở lại lúc HH:MM. Lịch tuần sau vẫn chạy như thường." + nút "Chạy bù ngay", "Bỏ qua lần này" · gửi thông báo đẩy "Lịch \[tên\] chưa chạy được vì hết hạn mức." |           |
| AC49 | Bấm "Chạy bù ngay" / "Bỏ qua lần này" | Chạy bù: còn hạn mức thì chạy như AC43, vẫn hết thì hiện màn hết hạn mức · Bỏ qua: thẻ đổi thành dòng "Đã bỏ qua lần chạy T2 08:00" |           |
| AC50 | Mở cuộc trò chuyện có lịch đang tạm dừng | Chip xám · nhãn "Đã tạm dừng" · câu "Lịch này đang tạm dừng nên \[lần tới\] Goni sẽ không gửi. Các kết quả cũ vẫn nằm trong cuộc trò chuyện." · chip "Chạy tiếp lịch", "Sửa lịch" |           |

## 8. Dependencies

* BE: bộ chạy lịch theo giờ (múi giờ UTC+7), hàng đợi và thử lại, API tạo/sửa/tạm dừng/xoá/chạy ngay, tính "lần tới", nhận biết yêu cầu đặt lịch trong câu hỏi.
* Thông báo đẩy: Firebase đang có; cần mở thẳng vào cuộc trò chuyện từ thông báo (deep link).
* US7 Epic SĐT: hạn mức. US1: thẻ lựa chọn. US3: menu trái, công tắc thông báo trong Cài đặt, quy tắc xoá.
* Admin: cấu hình số lịch tối đa, số lần thử lại.
* Design: Figma final G1–G13; bảng "Lịch mới".
* QA: môi trường rút ngắn được chu kỳ lặp (ví dụ mỗi 2 phút) và khung hạn mức; máy đã cấp, chưa cấp và đã từ chối quyền thông báo.

## 9. Open Questions

| #   | Câu hỏi | Người chốt | Kết quả |
|-----|---------|------------|---------|
| 1   | BE nhận biết yêu cầu đặt lịch trong câu hỏi bằng cách nào? Nếu chưa làm được thì bản đầu chỉ tạo lịch từ trang Lịch đã đặt. | BE         |         |
| 2   | Tài khoản ChatGPT dùng chung có chạy được câu hỏi khi người dùng không mở app không, và chịu được bao nhiêu lịch chạy cùng một giờ (ví dụ 08:00 sáng thứ Hai)? | BE         |         |
| 3   | Lịch chạy ở chế độ nào: luôn Tức thì (đề xuất), hay theo chế độ lúc đặt? | Hường      |         |
| 4   | Có áp dụng tự tạm dừng sau 5 lần không xem (BR17) không? | Hường      |         |
| 5   | Số lịch tối đa: 5 cho mọi tài khoản, hay chưa xác thực SĐT thì ít hơn (ví dụ 1)? | Hường      |         |
| 6   | Tài khoản chưa xác thực chỉ có 3 câu/5 giờ: lịch có nên dùng hạn mức riêng để không chiếm hết hạn mức chat không? | Hường, BE  |         |
| 7   | Nội dung 4 mẫu gợi ý ở trang Lịch đã đặt | Hường      |         |
| 8   | Wireframe chưa có màn riêng cho "Tuỳ chỉnh…" (AC26) và hộp thoại "Bỏ thay đổi?" (AC21). Có cần vẽ thêm không? | Hường      |         |

## 10. Lịch sử thay đổi

| Ngày | Nội dung | Người quyết định |
|------|----------|------------------|
| 16/11/2026 | Đổi tên US-G thành US4; các tham chiếu tới Epic SĐT ghi rõ "US2 Epic SĐT", "US7 Epic SĐT", "US8 Epic SĐT" | Hường            |
| 16/11/2026 | Bản nháp đầu, viết theo wireframe bố cục ChatGPT (G1–G13) | Hường            |
