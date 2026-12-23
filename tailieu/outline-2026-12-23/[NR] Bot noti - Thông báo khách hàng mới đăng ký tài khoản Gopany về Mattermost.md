<!-- nguồn: https://docs.gopany.tech/doc/nr-bot-noti-thong-bao-khach-hang-moi-dang-ky-tai-khoan-gopany-ve-mattermost-NEDHC18LhO | id 092fa0b9-0e7a-4828-960d-e48449667029 | updatedAt 2026-12-23T07:33:06.550Z | tải 2026-12-23 -->

| New request |     |     |     |
|:------------|-----|:----|:----|
| Feature     | Bot noti - Thông báo khách hàng mới đăng ký tài khoản Gopany về Mattermost | ID  |     |
| Requested by | PM  | Date | 21/12/2026 |
| Priority    | High |     |     |
| Status      | Approved |     |     |
| Written by  | BA - Đỗ Văn An | Supervised by | BA Lead |


1. # *Business Context & Objectives*

   ## **1.1 Objectives**

* Khi có khách hàng mới tự đăng ký tài khoản Gopany, hệ thống tự gửi một tin thông báo vào channel nội bộ trên Mattermost.
* Giúp đội Sale/CS biết ngay có khách mới để liên hệ chăm sóc sớm.
* Bảo vệ dữ liệu cá nhân của khách: thông tin liên hệ trong tin được che bớt, chỉ thành viên channel xem được.

  ## **1.2. Target Audiences**
* Đội Sale/CS của Gopany (thành viên channel nhận thông báo).

  ## **1.3. Definitions**

| Term | Description |
|------|-------------|
| Màn Sign up | Màn tạo tài khoản Gopany trên web và app, có 4 cách đăng ký: Số điện thoại, Email, Google, Apple. |
| Màn Đăng nhập | Màn đăng nhập Gopany trên web và app. Khách chưa có tài khoản bấm Sign in with Google/Apple ở màn này thì hệ thống cũng tạo tài khoản mới. |
| Tạo tài khoản thành công | Với Số điện thoại/Email: khách nhập đúng mã xác thực và đặt mật khẩu thành công, tài khoản được tạo. Với Google/Apple: khách dùng Google/Apple lần đầu, ở màn Sign up hoặc màn Đăng nhập, và tài khoản mới được tạo. |
| Lời mời trong 30 ngày | Lời mời nhân sự vào Store được gửi trong 30 ngày gần nhất (tính đến thời điểm tạo tài khoản) và chưa bị huỷ. Lời mời đã quá hạn 24 giờ vẫn được tính. |
| Bot noti | Phần xử lý phía hệ thống gửi tin vào channel Mattermost qua Incoming Webhook hoặc bot account. |
| Che thông tin | Thay một phần SĐT/email bằng dấu \* trước khi đưa vào tin. |


2. # *Scope of Work*

   ## **2.1. In Scope**

* Gửi 1 tin vào channel Mattermost mỗi khi có khách tự đăng ký tài khoản thành công.
* Nội dung tin: cách đăng ký, SĐT hoặc email đã che, thời gian tạo tài khoản.
* Áp dụng cho đăng ký trên cả web và app, nội dung tin giống nhau, không ghi nguồn web hay app.
* Tạo 1 channel Mattermost chung cho cả 4 môi trường Dev, Staging, PreProduction, Production; mỗi tin ghi rõ môi trường ở dòng đầu.

  ## **2.2. Out of Scope**
* Không có màn quản lý/cấu hình bot trong admin.
* Không gửi lại khi gửi tin lỗi.
* Không báo cho tài khoản do nhân sự được mời vào Store hoặc do nội bộ tạo hộ.
* Không báo khi người có lời mời trong 30 ngày tự đăng ký bằng đúng email được mời, kể cả khi lời mời đã quá hạn 24 giờ.
* Không báo các mốc khác: tạo Store, Publish lần đầu, nâng gói, tổng hợp cuối ngày.
* Không thay đổi luồng và giao diện màn Sign up, màn Đăng nhập trên web và app.


3. # *Actors*

| Actor | Description |
|-------|-------------|
| Khách hàng | Người tự đăng ký tài khoản Gopany trên web hoặc app, từ màn Sign up hoặc bằng Google/Apple ở màn Đăng nhập. |
| Hệ thống Gopany | Ghi nhận tài khoản tạo thành công và gửi tin vào Mattermost. |
| Thành viên channel (Sale/CS) | Xem và nhận thông báo trong channel. |


4. # *Preconditions*

* Đã tạo channel Mattermost chung (xem BR-07), để chế độ Private và đã thêm thành viên Sale/CS.
* Incoming Webhook (hoặc bot account) của channel chung đã được cấu hình trên server của cả 4 môi trường, kèm tên môi trường của từng server để hiển thị trong tin.


5. # *Functional Requirements*

| ID  | Name of the Function | System Responses | UI/UX States |
|:----|:---------------------|:-----------------|:-------------|
| FR-01 | Khách đăng ký bằng Số điện thoại, nhập đúng mã xác thực và đặt mật khẩu thành công | Hệ thống tạo tài khoản, sau đó gửi tin NT-01 vào channel với Phương thức "Số điện thoại" và SĐT đã che. | Khách đi tiếp luồng sau đăng ký như hiện tại, không chờ kết quả gửi tin. |
| FR-02 | Khách đăng ký bằng Email, nhập đúng mã xác thực và đặt mật khẩu thành công | Hệ thống tạo tài khoản, sau đó gửi tin NT-01 với Phương thức "Email" và email đã che. | Như FR-01.   |
| FR-03 | Khách bấm Sign in with Google ở màn Sign up hoặc màn Đăng nhập, tài khoản mới được tạo | Gửi tin NT-01 với Phương thức "Google" và email Google trả về, đã che. | Như FR-01.   |
| FR-04 | Khách bấm Sign in with Apple ở màn Sign up hoặc màn Đăng nhập, tài khoản mới được tạo | Gửi tin NT-01 với Phương thức "Apple" và email Apple trả về (kể cả email ẩn dạng @privaterelay.appleid.com), đã che. | Như FR-01.   |
| FR-05 | Khách đăng nhập Google/Apple vào tài khoản đã có | Không gửi tin.   | Không đổi.   |
| FR-06 | Khách bấm Send verification code nhưng không xác thực, hoặc nhập sai mã | Không gửi tin.   | Không đổi.   |
| FR-07 | Tài khoản được tạo do mời nhân sự vào Store hoặc do nội bộ tạo hộ | Không gửi tin.   | Không đổi.   |
| FR-08 | Gửi tin lên Mattermost không thành công | Không gửi lại. Ghi log phía server gồm ID tài khoản, thời điểm và lý do lỗi. Tài khoản của khách vẫn được tạo bình thường. | Khách không thấy lỗi nào. |
| FR-09 | Khách nhập đúng mã xác thực nhưng thoát ở bước đặt mật khẩu | Chưa tạo tài khoản nên không gửi tin. | Không đổi.   |
| FR-10 | Người có lời mời trong 30 ngày tự đăng ký bằng đúng email được mời (Email, Google hoặc Apple), kể cả khi lời mời đã quá hạn 24 giờ | Tài khoản được tạo như bình thường, không gửi tin. | Không đổi.   |
| FR-11 | Người chỉ có lời mời đã quá 30 ngày hoặc đã bị huỷ tự đăng ký, hoặc người được mời tự đăng ký bằng SĐT hay email khác email được mời | Gửi tin NT-01 như FR-01 → FR-04. | Như FR-01.   |

## *Trả lời cho câu hỏi "System should do what?"*


6. # *Non-functional Requirements*

* Tin được gửi ngay sau khi tạo tài khoản thành công, mỗi khách một tin, không gom nhiều khách vào một tin.
* Việc gửi tin chạy tách khỏi luồng đăng ký: không làm chậm và không làm lỗi luồng đăng ký.
* URL webhook/token lưu trong cấu hình server, không ghi trong mã nguồn.
* Log lỗi không ghi SĐT/email đầy đủ của khách.
* Bot được kích hoạt tại thời điểm hệ thống tạo tài khoản, dùng chung một điểm kích hoạt cho web và app.


7. # *Sequence Diagram*

```mermaid
sequenceDiagram
    actor KH as Khách hàng
    participant SU as Màn Sign up / Đăng nhập (web, app)
    participant BE as Hệ thống Gopany
    participant OA as Google / Apple
    participant MM as Mattermost

    alt Đăng ký bằng Số điện thoại / Email (màn Sign up)
        KH->>SU: Nhập SĐT hoặc email, bấm Send verification code
        SU->>BE: Yêu cầu gửi mã xác thực
        BE-->>KH: Gửi mã qua SMS / email
        KH->>SU: Nhập mã xác thực, đặt mật khẩu
        SU->>BE: Kiểm tra mã và lưu mật khẩu
        alt Mã sai, không nhập mã hoặc thoát ở bước đặt mật khẩu
            BE-->>SU: Xử lý như hiện tại
            Note over BE,MM: Chưa tạo tài khoản, không gửi tin
        else Mã đúng và đặt mật khẩu thành công
            BE->>BE: Tạo tài khoản thành công
        end
    else Bấm Google / Apple (màn Sign up hoặc màn Đăng nhập)
        KH->>SU: Bấm Sign in with Google / Apple
        SU->>OA: Chuyển sang đăng nhập Google / Apple
        OA-->>BE: Trả về email (Apple có thể là email ẩn)
        alt Email đã có tài khoản Gopany
            BE-->>SU: Đăng nhập bình thường
            Note over BE,MM: Không phải khách mới, không gửi tin
        else Chưa có tài khoản
            BE->>BE: Tạo tài khoản thành công
        end
    end

    Note over SU,MM: Các bước dưới đây chỉ chạy khi tài khoản vừa được tạo thành công
    BE-->>SU: Hoàn tất đăng ký
    SU-->>KH: Đi tiếp luồng sau đăng ký, không chờ gửi tin
    BE->>BE: Kiểm tra email đăng ký có lời mời vào Store trong 30 ngày, chưa bị huỷ (BR-10)
    alt Có lời mời trong 30 ngày, chưa bị huỷ (kể cả đã quá hạn 24 giờ)
        Note over BE,MM: Là nhân sự của khách đã có, không gửi tin
    else Không có lời mời như trên (hoặc đăng ký bằng SĐT)
        BE->>BE: Che SĐT / email, lấy phương thức và thời gian (VN)
        BE-)MM: Gửi tin vào channel chung, dòng đầu ghi môi trường hiện tại (BR-07)
        alt Gửi thành công
            MM-->>MM: Hiện tin cho thành viên channel
        else Gửi lỗi (webhook hỏng, Mattermost không phản hồi...)
            BE->>BE: Ghi log ID tài khoản, thời điểm, lý do. Không gửi lại
        end
    end
```


8. # *Business Rule*

* **BR-01 Điều kiện gửi:** chỉ gửi khi tài khoản mới được tạo thành công do khách tự đăng ký, dù khách bắt đầu từ màn Sign up hay bấm Google/Apple ở màn Đăng nhập, trên web hay app. Mỗi tài khoản chỉ được gửi tối đa 1 tin.
* **BR-02 Thông tin liên hệ:** tin chỉ hiển thị đúng một thông tin liên hệ theo cách đăng ký: Số điện thoại → dòng SĐT; Email, Google, Apple → dòng Email. Không hiển thị dòng trống cho thông tin còn lại.
* **BR-03 Che SĐT:** đổi đầu số +84 về 0 trước, sau đó chỉ giữ 3 số cuối, phần trước thay bằng 7 dấu \*. Ví dụ: 0912345678 → \*\*\*\*\*\*\*678; +84912345678 → \*\*\*\*\*\*\*678.
* **BR-04 Che email:** giữ ký tự đầu tiên của phần trước @, thay phần còn lại bằng 3 dấu \* (cố định, không phụ thuộc độ dài thật), giữ nguyên phần từ @ trở đi. Ví dụ: nguyenvana@gmail.com → n\*\*\*@gmail.com; a@gmail.com → a\*\*\*@gmail.com; abc123@privaterelay.appleid.com → a\*\*\*@privaterelay.appleid.com.
* **BR-05 Thời gian:** là thời điểm tạo tài khoản thành công (với Số điện thoại/Email là lúc đặt mật khẩu thành công), theo giờ Việt Nam (GMT+7), định dạng dd/MM/yyyy HH:mm:ss, ghi kèm "(VN)".
* **BR-06 Phương thức:** nhận một trong 4 giá trị: "Số điện thoại", "Email", "Google", "Apple".
* **BR-07 Môi trường và channel:** bot gửi tin ở cả 4 môi trường Dev, Staging, PreProduction, Production, tất cả vào cùng một channel chung. Dòng đầu tiên của mỗi tin ghi rõ môi trường gửi tin theo dạng "🌐 Môi trường: {tên môi trường}", tên môi trường là một trong 4 giá trị Dev, Staging, PreProduction, Production. Channel để chế độ Private; chỉ thành viên channel mới xem và nhận được thông báo.

| Môi trường | Tên hiển thị channel |
|------------|----------------------|
| Dev - Staging - PreProduction - Production | Thông báo - Khách đăng ký mới |

* **BR-08 Lỗi gửi:** không gửi lại; chỉ ghi log. Lỗi gửi tin không ảnh hưởng việc tạo tài khoản.
* **BR-09 Cấu hình:** channel và mẫu tin do dev cấu hình cứng; muốn đổi thì dev sửa.
* **BR-10 Người có lời mời trong 30 ngày:** khi tạo tài khoản, nếu email đăng ký (Email, Google hoặc Apple) trùng email của một lời mời nhân sự vào Store được gửi trong 30 ngày gần nhất và chưa bị huỷ thì không gửi tin, kể cả khi lời mời đã quá hạn 24 giờ. Nếu chỉ có lời mời đã quá 30 ngày hoặc đã bị huỷ thì vẫn gửi. Đăng ký bằng SĐT hoặc email khác email được mời thì hệ thống không nhận ra được, vẫn gửi tin.
* **BR-11 Web và app:** đăng ký trên web và app đều gửi tin, nội dung giống nhau, không ghi nguồn web hay app.


9. # *Acceptance Criteria*

| ID  | Scenarios | Given | When | Then |
|-----|-----------|-------|------|------|
| AC-01 | Đăng ký bằng SĐT | Khách chưa có tài khoản, chọn Phone number | Nhập SĐT 0912345678, nhập đúng mã xác thực, đặt mật khẩu thành công | Channel nhận 1 tin: Phương thức "Số điện thoại", "Số điện thoại: \*\*\*\*\*\*\*678", thời gian đúng giờ tạo tài khoản (VN); không có dòng Email |
| AC-02 | Đăng ký bằng SĐT dạng +84 | Khách chưa có tài khoản | Đăng ký với +84912345678 thành công | Tin hiển thị "\*\*\*\*\*\*\*678" |
| AC-03 | Đăng ký bằng Email | Khách chưa có tài khoản, chọn Email | Nhập nguyenvana@gmail.com, nhập đúng mã xác thực, đặt mật khẩu thành công | Channel nhận 1 tin: Phương thức "Email", "Email: n\*\*\*@gmail.com"; không có dòng SĐT |
| AC-04 | Đăng ký bằng Google | Email Google chưa có tài khoản | Bấm Sign in with Google, đăng nhập thành công | Channel nhận 1 tin: Phương thức "Google", email đã che theo BR-04 |
| AC-05 | Đăng ký bằng Apple, email ẩn | Tài khoản Apple chưa có tài khoản Gopany, khách chọn ẩn email | Bấm Sign in with Apple thành công | Channel nhận 1 tin: Phương thức "Apple", email @privaterelay.appleid.com đã che theo BR-04 |
| AC-06 | Đăng nhập lại Google/Apple | Khách đã có tài khoản tạo từ Google/Apple | Bấm Sign in with Google/Apple | Không có tin mới trong channel |
| AC-07 | Không xác thực | Khách đã bấm Send verification code | Không nhập mã, hoặc nhập sai mã | Không có tin trong channel |
| AC-08 | Nhân sự được mời | Admin mời một nhân sự chưa có tài khoản vào Store | Tài khoản của nhân sự được tạo | Không có tin trong channel |
| AC-09 | Gửi tin lỗi | Webhook bị xoá hoặc Mattermost không phản hồi | Khách đăng ký thành công | Tài khoản vẫn được tạo, khách đi tiếp bình thường; không gửi lại; server có log lỗi gồm ID tài khoản, thời điểm, lý do |
| AC-10 | Nhiều khách cùng lúc | 3 khách đăng ký thành công gần như cùng lúc | Hệ thống xử lý xong | Channel nhận 3 tin riêng, mỗi tin một khách |
| AC-11 | Ghi đúng môi trường | Khách đăng ký trên một trong 4 môi trường Dev, Staging, PreProduction, Production | Tạo tài khoản thành công | Tin vào channel chung theo BR-07, dòng đầu ghi đúng môi trường đó, ví dụ đăng ký trên Staging thì tin có "🌐 Môi trường: Staging" |
| AC-12 | Quyền xem | Người dùng Mattermost không phải thành viên channel | Tìm hoặc mở channel | Không thấy channel và không nhận thông báo |
| AC-13 | Thoát ở bước đặt mật khẩu | Khách chưa có tài khoản, đăng ký bằng SĐT hoặc Email | Nhập đúng mã xác thực rồi thoát ở bước đặt mật khẩu | Chưa tạo tài khoản, không có tin trong channel |
| AC-14 | Google ở màn Đăng nhập | Email Google chưa có tài khoản | Ở màn Đăng nhập, bấm Sign in with Google thành công | Tài khoản mới được tạo, channel nhận 1 tin Phương thức "Google" |
| AC-15 | Có lời mời chưa quá 24 giờ | Store A mời lan@gmail.com 2 giờ trước, lời mời chưa bị huỷ | lan@gmail.com tự vào màn Sign up, đăng ký bằng Email lan@gmail.com thành công | Tài khoản được tạo, không có tin trong channel |
| AC-16 | Lời mời quá 24 giờ nhưng trong 30 ngày | Store A mời lan@gmail.com 10 ngày trước, lời mời đã quá hạn 24 giờ, chưa bị huỷ | lan@gmail.com tự đăng ký bằng Email thành công | Tài khoản được tạo, không có tin trong channel |
| AC-17 | Được mời nhưng dùng SĐT | Store A mời lan@gmail.com 2 giờ trước, lời mời chưa bị huỷ | Lan tự đăng ký bằng SĐT thành công | Channel nhận 1 tin như AC-01 |
| AC-18 | Đăng ký trên app | Khách chưa có tài khoản | Đăng ký trên app bằng SĐT thành công | Channel nhận 1 tin giống hệt tin đăng ký trên web, không ghi nguồn app |
| AC-19 | Lời mời quá 30 ngày | Store A mời lan@gmail.com 31 ngày trước, lời mời chưa bị huỷ | lan@gmail.com tự đăng ký bằng Email thành công | Channel nhận 1 tin như AC-03 |
| AC-20 | Lời mời đã bị huỷ | Store A mời lan@gmail.com 2 ngày trước, sau đó huỷ lời mời | lan@gmail.com tự đăng ký bằng Email thành công | Channel nhận 1 tin như AC-03 |

## *Trả lời cho câu hỏi "How do we know it's done?"*


10. # *Messages*

* Không có message mới trên giao diện Gopany.


11. # *Notifications*

| ID  | Action | Trigger | Tài khoản nhận thông báo | Title | Nội dung | Note |
|-----|--------|---------|--------------------------|-------|----------|------|
| NT-01 | FR-01 → FR-04, FR-11 | Tạo tài khoản thành công do khách tự đăng ký (web hoặc app) | Thành viên channel Mattermost chung (BR-07) | 🎉 KHÁCH HÀNG MỚI ĐĂNG KÝ | Xem mẫu bên dưới | Che thông tin theo BR-03, BR-04 |

Mẫu tin giống nhau ở cả 4 môi trường, chỉ khác dòng Môi trường ở đầu tin (Dev, Staging, PreProduction hoặc Production); các mẫu dưới đây lấy ví dụ Production. Tin dùng Markdown của Mattermost. Giá trị trong mẫu là ví dụ.

**Mẫu 1. Đăng ký bằng Số điện thoại** (ví dụ SĐT 0912345678 hoặc +84912345678)

```
🌐 Môi trường: Production
🎉 KHÁCH HÀNG MỚI ĐĂNG KÝ
🔑 Phương thức: Số điện thoại
📱 Số điện thoại: *******678
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```

**Mẫu 2. Đăng ký bằng Email** (ví dụ nguyenvana@gmail.com)

```
🌐 Môi trường: Production
🎉 KHÁCH HÀNG MỚI ĐĂNG KÝ
🔑 Phương thức: Email
📧 Email: n***@gmail.com
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```

**Mẫu 3. Đăng ký bằng Google** (ví dụ tranthib@gmail.com)

```
🌐 Môi trường: Production
🎉 KHÁCH HÀNG MỚI ĐĂNG KÝ
🔑 Phương thức: Google
📧 Email: t***@gmail.com
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```

**Mẫu 4. Đăng ký bằng Apple, khách chia sẻ email thật** (ví dụ levanc@icloud.com)

```
🌐 Môi trường: Production
🎉 KHÁCH HÀNG MỚI ĐĂNG KÝ
🔑 Phương thức: Apple
📧 Email: l***@icloud.com
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```

**Mẫu 5. Đăng ký bằng Apple, khách chọn ẩn email** (ví dụ abc123xyz@privaterelay.appleid.com)

```
🌐 Môi trường: Production
🎉 KHÁCH HÀNG MỚI ĐĂNG KÝ
🔑 Phương thức: Apple
📧 Email: a***@privaterelay.appleid.com
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```

**Mẫu 6. Phần trước @ chỉ có 1 ký tự** (ví dụ a@gmail.com, áp dụng cho Email/Google/Apple)

```
🌐 Môi trường: Production
🎉 KHÁCH HÀNG MỚI ĐĂNG KÝ
🔑 Phương thức: Email
📧 Email: a***@gmail.com
⏰ Thời gian: 21/12/2026 15:51:40 (VN)
```


12. # *Definition of Done*

* Tất cả Functional Requirements và Business Rule trong tài liệu đã được thực hiện.
* Tất cả Acceptance Criteria đã được kiểm thử và đạt.
* Channel chung đã được tạo, để Private, đã thêm thành viên Sale/CS; cả 4 môi trường đều gửi được tin vào channel với đúng dòng Môi trường.
* Luồng đăng ký bằng cả 4 cách trên web và app vẫn hoạt động đúng như trước khi có bot.
* PO đã nghiệm thu trên môi trường staging.


13. # *Change Log*

| Version | Date | Description / Change | Reason |
|---------|------|----------------------|--------|
| v1.0.1  | 09:55 am 22/12/2026 | Thời điểm tạo tài khoản với Số điện thoại/Email: ~~nhập đúng mã xác thực~~ -> nhập đúng mã xác thực **và đặt mật khẩu thành công**. Sửa mục 1.3, FR-01, FR-02, BR-05, AC-01, AC-03, sơ đồ mục 7; thêm FR-09, AC-13 (thoát ở bước đặt mật khẩu thì không gửi tin). | Trả lời câu hỏi của dev |
| v1.0.1  | 09:55 am 22/12/2026 | BR-01: ~~chỉ gửi khi tài khoản được tạo thành công từ màn Sign up~~ -> gửi khi tài khoản mới được tạo do khách tự đăng ký, **dù bắt đầu từ màn Sign up hay bấm Google/Apple ở màn Đăng nhập**. Sửa mục 1.3, Actors, FR-03, FR-04; thêm AC-14. | Trả lời câu hỏi của dev |
| v1.0.1  | 09:55 am 22/12/2026 | Thêm trường hợp người đang có lời mời vào Store còn hiệu lực tự đăng ký bằng đúng email được mời thì không gửi tin; lời mời hết hạn/đã huỷ hoặc dùng SĐT/email khác thì vẫn gửi. Thêm mục 1.3 (Lời mời còn hiệu lực), Out of Scope, FR-10, FR-11, BR-10, AC-15, AC-16, AC-17, sơ đồ mục 7; NT-01 thêm FR-11. | Trả lời câu hỏi của dev |
| v1.0.1  | 09:55 am 22/12/2026 | Áp dụng cho đăng ký trên **cả web và app**, tin giống nhau, không ghi nguồn. Thêm In Scope, Non-functional, BR-11, AC-18; sửa NT-01, Definition of Done. | Trả lời câu hỏi của dev |
| v1.0.2  | 10:25 am 22/12/2026 | Người được mời tự đăng ký bằng đúng email được mời: ~~không gửi tin khi lời mời còn hiệu lực (24 giờ)~~ → **không gửi tin khi lời mời được gửi trong 30 ngày gần nhất và chưa bị huỷ, kể cả khi đã quá hạn 24 giờ**. Lời mời quá 30 ngày hoặc đã bị huỷ thì vẫn gửi. Sửa mục 1.3, Out of Scope, FR-10, FR-11, BR-10, AC-15, AC-16, AC-17, sơ đồ mục 7; thêm AC-19, AC-20. | Cập nhật nghiệp vụ theo đề xuất |