<!-- nguồn: https://docs.gopany.tech/doc/hrm_toi-uu-tim-kiem-danh-sach-nhan-su-bmuBg7N4gV | id ac59a0d6-d80d-4ac3-a7f0-e93ae5593675 | updatedAt 2026-12-17T04:45:26.845Z | tải 2026-12-17 -->

| Change request |     |     |     |
|----------------|-----|-----|-----|
| Change Title   | Ưu tiên kết quả phù hợp khi tìm nhân sự | Change ID | CR-NS-01 |
| Requested by   | Mingi | Change Date | 12/12/2026 |
| Priority       | Cao | Status | Draft |
| Written by     | Đặng Quang Dũng | Supervised by |     |

## Current Situation

Ô tìm kiếm Danh sách nhân sự đang tìm theo họ tên, email, mã nhân sự, chức vụ và phòng ban nhưng chưa ưu tiên người có tên chính trùng từ khóa. Tìm "Yến" hoặc "An" khiến người cần tìm nằm gần cuối kết quả.

Một số hồ sơ chưa hoàn thiện đang hiển thị email thay cho họ tên. Màn Nghỉ phép nhân sự dùng chung API danh sách nhân sự.

Khách hàng Mingi phản ánh trên môi trường **work** ngày 02/12/2026, cần đáp ứng trước **30/12/2026**.

## Expectation

* Ưu tiên khớp họ tên, sau đó đến email, mã nhân sự, chức vụ và phòng ban.
* Với cụm nhiều từ, cho phép gõ dở từ cuối và ưu tiên cụm nằm cuối họ tên.
* Trong cùng mức, ưu tiên phần khớp đúng dấu, sau đó xếp A–Z.
* Áp dụng cùng logic cho Danh sách nhân sự và Nghỉ phép nhân sự.

## Scope

**In Scope**

Tìm kiếm, xếp hạng và phân trang tại Danh sách nhân sự ở ba chế độ Lưới/Danh sách/Bảng và tại màn Nghỉ phép nhân sự dùng chung API.

**Out of Scope**

Thay đổi hồ sơ, quyền xem và tìm kiếm ở những màn hình khác.

## Change Details

| ID  | Hiện trạng | Thay đổi |
|-----|------------|----------|
| CR-01 | Chưa ưu tiên tên chính. | Dùng bốn mức khớp họ tên, sau đó mới xét các trường khác. |
| CR-02 | Email hiển thị thay tên có thể bị hiểu thành tên chính. | Xét như email, thuộc nhóm sau họ tên. |
| CR-03 | Chưa rõ cách tìm cụm đang gõ dở và xếp tên khác dấu. | Khớp tiền tố ở từ cuối, ưu tiên cụm cuối tên rồi đúng dấu trong cùng mức. |
| CR-04 | Hai màn dùng chung API danh sách nhân sự. | Áp dụng thống nhất, xếp hạng trước khi phân trang. |

## Business Rules

**BR-01 · Chuẩn hóa và phạm vi tìm**

* Tìm trong họ tên, email, mã nhân sự, chức vụ và phòng ban.
* Bỏ khoảng trắng đầu/cuối và gộp khoảng trắng liên tiếp. So khớp không phân biệt hoa/thường, dấu tiếng Việt, gồm đ/Đ → d.
* Giữ bản có dấu để hiển thị và xét ưu tiên đúng dấu tại BR-05.
* Chỉ trả về người dùng được phép xem, đáp ứng trạng thái và bộ lọc của màn đang tìm.

**BR-02 · Xác định họ tên**

| Thành phần | Cách xác định với "Nguyễn Thị Hải Yến" |
|------------|----------------------------------------|
| Tên chính  | Từ cuối cùng, Yến                      |
| Họ         | Từ đầu tiên khi có ít nhất hai từ, Nguyễn |
| Tên đệm    | Các từ nằm giữa, Thị Hải               |

* Tên một từ chỉ có tên chính. Tên hai từ có họ và tên chính.
* Hồ sơ có tên đang hiển thị là địa chỉ email, ví dụ anbeohust19@gmail.com, được xét như email và bỏ qua bốn mức khớp họ tên.
* Tên trống vẫn có thể khớp email, mã nhân sự, chức vụ hoặc phòng ban.
* Với dữ liệu chỉ hiển thị email, dùng cả email làm khóa A–Z, giữ các hồ sơ trùng tên thành bản ghi riêng.

**BR-03 · Từ khóa một từ**

Mỗi nhân sự chỉ xuất hiện một lần ở mức tốt nhất. Luôn xếp **1 → 2 → 3 → 4 → 5**.

| Mức | Điều kiện | Ví dụ tìm "An" |
|-----|-----------|----------------|
| 1   | Tên chính trùng từ khóa | Đỗ Văn An      |
| 2   | Tên chính bắt đầu bằng từ khóa, chưa trùng toàn bộ | Nguyễn Văn Anh |
| 3   | Họ hoặc một từ trong tên đệm trùng từ khóa | Trần An Bình   |
| 4   | Họ hoặc một từ trong tên đệm bắt đầu bằng từ khóa, chưa trùng toàn bộ | Lê Anh Tú      |
| 5   | Khớp trường khác theo bảng bên dưới | Email anbeohust19@gmail.com |

| Trường tại mức 5 | Cách khớp |
|------------------|-----------|
| Mã nhân sự       | Toàn bộ giá trị bắt đầu bằng từ khóa. "nv00" khớp NV001, NV002. |
| Email            | Toàn bộ địa chỉ bắt đầu bằng từ khóa. "an" khớp anbeohust19@gmail.com. |
| Chức vụ, phòng ban | Khớp nguyên từ hoặc đầu từ. Với nhiều từ, áp dụng cách khớp cụm tại BR-04. |

* Họ tên, chức vụ và phòng ban chỉ khớp ở đầu từ. "An" không khớp riêng từ "Lan" hoặc "Văn".
* "Yến" không khớp họ "Nguyễn" hoặc email thomnguyen@... vì từ/địa chỉ không bắt đầu bằng "yen".
* Người đã khớp họ tên vẫn giữ mức 1–4 dù cũng khớp trường khác. Các trường ở mức 5 cùng một nhóm, không có thứ tự ưu tiên riêng giữa mã/email/chức vụ/phòng ban.

**BR-04 · Từ khóa nhiều từ**

* Các từ phải khớp liền nhau, đúng thứ tự và bắt đầu từ đầu một từ.
* Các từ trước từ cuối phải khớp nguyên từ. Từ cuối được khớp nguyên từ hoặc bắt đầu bằng từ đang nhập.
* "Hải y" khớp "Nguyễn Thị Hải Yến", "Lê Hải Yên"; không khớp "Nguyễn Hải Minh Yến".

| Thứ tự | Kết quả |
|--------|---------|
| 1      | Cụm khớp kéo dài đến từ cuối cùng của họ tên. |
| 2      | Cụm khớp nằm trước từ cuối cùng của họ tên. |
| 3      | Chỉ khớp mã/email/chức vụ/phòng ban theo BR-03. |

Ví dụ "Hải Yến" xếp Nguyễn Thị Hải Yến trước Trần Hải Yến Nhi. Nếu một người khớp ở nhiều vị trí, chọn vị trí tốt nhất.

**BR-05 · Đúng dấu và sắp xếp phụ**

* Xếp mức ưu tiên trước, sau đó xét đúng dấu, rồi A–Z.
* Với một từ, dùng thứ tự mức 1 → 2 → 3 → 4 → 5. Với nhiều từ, dùng thứ tự cụm cuối tên → cụm giữa tên → trường khác.
* Trong cùng mức, nếu từ khóa có dấu tiếng Việt, ưu tiên phần khớp giữ đúng dấu của từ khóa, không phân biệt hoa/thường. Với khớp đầu từ, chỉ so phần tiền tố đã khớp.
* Nếu có nhiều phần khớp trong cùng mức, chỉ cần một phần khớp đúng dấu để được ưu tiên. Từ khóa không dấu thì bỏ qua bước ưu tiên đúng dấu.
* Sau đó xếp A–Z tiếng Việt theo tên chính → họ → cả cụm tên đệm. Thành phần trống đứng trước thành phần có nội dung. Nếu trùng hết, xếp ID nhân sự tăng dần.
* Ví dụ tìm "Yến" xếp Lê Thị Yến → Nguyễn Thị Hải Yến → Phạm Thị Yên khi đều ở mức 1.
* Đúng dấu không đẩy một kết quả ở mức thấp lên trước mức cao. Cụm nằm cuối tên vẫn đứng trước cụm giữa tên.

**BR-06 · Màn hình, bộ lọc và phân trang**

* Áp dụng cùng cách khớp và xếp hạng tại Danh sách nhân sự và Nghỉ phép nhân sự.
* Mỗi màn dùng quyền xem, bộ lọc và tập nhân sự hợp lệ của chính màn đó. Cùng từ khóa và cùng tập dữ liệu cho cùng thứ tự.
* Thứ tự xử lý là kiểm tra quyền/bộ lọc → tìm khớp các trường → lấy mức tốt nhất → xét đúng dấu và A–Z → phân trang.
* Đổi từ khóa, bộ lọc hoặc số dòng mỗi trang đưa về trang 1. Tổng số tính sau lọc và tìm.
* Khi có từ khóa, dùng sắp xếp Phù hợp nhất. Khi bỏ từ khóa hoặc chỉ nhập khoảng trắng, trở lại bộ lọc và sắp xếp trước khi tìm.
* Đổi Lưới/Danh sách/Bảng giữ cùng điều kiện và thứ tự kết quả.

**BR-07 · Kết quả rỗng và lỗi**

Không có kết quả thì hiện "Không tìm thấy nhân sự phù hợp". Khi gõ nhanh, chỉ hiển thị phản hồi của từ khóa mới nhất. Nếu lỗi, giữ từ khóa/bộ lọc, báo lỗi và cho thử lại.

## Ví dụ kết quả mong đợi

Mỗi ví dụ chỉ xét các hồ sơ được liệt kê, trong cùng tập nhân sự hợp lệ.

| Từ khóa | Thứ tự kết quả hoặc xử lý |
|---------|---------------------------|
| An      | Đỗ Văn An → Nguyễn Văn Anh → Trần An Bình → Lê Anh Tú → anbeohust19@gmail.com. |
| Yến     | Lê Thị Yến → Nguyễn Thị Hải Yến → Phạm Thị Yên → Trần Yến Nhi. Nguyễn Thị Thơm có email thomnguyen@... bị loại nếu các trường còn lại không khớp. |
| nv00    | Các hồ sơ mã NV001, NV002 được tìm thấy ở nhóm trường khác, sắp theo BR-05. |
| Kế toán | Người có họ tên khớp cụm đứng trước người chỉ khớp chức vụ/phòng Kế toán. |
| Hải y   | Lê Hải Yên → Nguyễn Thị Hải Yến. Cùng nhóm cụm cuối tên và cùng khớp đúng phần đã gõ, nên xét A–Z theo tên chính. |

Ở ví dụ "Hải y", cả Yến và Yên đều khớp cùng tiền tố "y"; thứ tự cuối cùng dùng A–Z tại BR-05. Khi nhập đủ "Hải Yến", phần khớp đúng dấu được ưu tiên trong cùng nhóm vị trí.

## Acceptance Criteria

| ID  | Tình huống | Kết quả mong đợi |
|-----|------------|------------------|
| AC-01 | Tìm "An"   | Bốn mức họ tên đứng trước nhóm khớp trường khác. Mỗi hồ sơ xuất hiện một lần ở mức tốt nhất. |
| AC-02 | Tìm "Yến"  | Lê Thị Yến, Nguyễn Thị Hải Yến đứng trước Phạm Thị Yên trong cùng mức. Họ Nguyễn/email thomnguyen@... không tự tạo kết quả. |
| AC-03 | Tìm "nv00" hoặc tiền tố email | Trả về mã/email bắt đầu bằng từ khóa, sau các kết quả họ tên nếu có. |
| AC-04 | Tìm chức vụ/phòng ban | Khớp nguyên từ/đầu từ; "Kế toán" tìm được Phòng Kế toán và xếp sau nhóm họ tên. |
| AC-05 | Tên hiển thị là email hoặc tên trống | Bỏ qua xếp hạng họ tên, vẫn xét các trường khác. Email bắt đầu bằng "an" đứng sau Lê Anh Tú khi tìm "an". |
| AC-06 | Tìm "Hải y" | Khớp Hải Yến và Hải Yên liền nhau, loại trường hợp Hải Minh Yến nếu không có trường khác khớp. |
| AC-07 | Tìm "Hải Yến" | Nguyễn Thị Hải Yến đứng trước Trần Hải Yến Nhi theo vị trí cụm. |
| AC-08 | Có dấu, không dấu, hoa/thường, khoảng trắng | Chuẩn hóa đúng. Có/không dấu cho cùng tập khớp nhưng có thể khác thứ tự đúng dấu. Hoa/thường và khoảng trắng thừa không đổi kết quả. |
| AC-09 | Nhiều người cùng mức và cùng độ khớp dấu | Sắp theo tên chính → họ → tên đệm → ID, ổn định qua các lần tìm. |
| AC-10 | Nhiều trang kết quả | Xếp hạng toàn bộ trước phân trang, mức cao nhất nằm đầu toàn bộ kết quả. |
| AC-11 | Danh sách nhân sự và Nghỉ phép nhân sự | Dùng cùng logic ranking trên API chung, giữ quyền và tập nhân sự hợp lệ của mỗi màn. |
| AC-12 | Đổi từ khóa, bộ lọc, số dòng, chế độ xem | Tính lại đúng kết quả và trang theo BR-06. |
| AC-13 | Xóa từ khóa | Bỏ Phù hợp nhất và dùng lại bộ lọc/sắp xếp trước khi tìm. |
| AC-14 | Rỗng, lỗi hoặc gõ nhanh | Hiển thị đúng trạng thái, không dùng phản hồi cũ ghi đè phản hồi mới. |

## User Interface

* Ô tìm kiếm hỗ trợ họ tên, email, mã nhân sự, chức vụ và phòng ban.
* Có từ khóa thì hiện Phù hợp nhất, tạm khóa các lựa chọn sắp xếp khác. Xóa từ khóa thì khôi phục lựa chọn trước đó.
* Giữ cách hiển thị hồ sơ hiện hành, cập nhật số lượng và phân trang.
* Màn Nghỉ phép nhân sự dùng cùng thứ tự phù hợp trong kết quả tìm nhân sự.

[Wireframe tương tác](Gopany%20%E2%80%93%20Wireframe%20T%C3%ACm%20ki%E1%BA%BFm%20nh%C3%A2n%20s%E1%BB%B1.html)

## User Flow

```mermaid
flowchart TD
  A[Nhập từ khóa tại Danh sách nhân sự hoặc Nghỉ phép] --> B[Chuẩn hóa từ khóa và lọc tập nhân sự được phép xem]
  B --> C{Có từ khóa?}
  C -->|Không| D[Hiển thị theo bộ lọc và sắp xếp trước khi tìm]
  C -->|Có| E[Tìm khớp họ tên và các trường khác]
  E --> F[Chọn mức tốt nhất hoặc vị trí cụm tốt nhất]
  F --> G[Trong cùng mức, ưu tiên đúng dấu rồi A–Z]
  G --> H[Phân trang và hiển thị]
```

## User Story

| Nhu cầu | Người dùng | Tiêu chí |
|---------|------------|----------|
| Tìm người bằng tên hoặc thông tin hồ sơ | Admin Workspace, quản lý, hành chính nhân sự | AC-01 đến AC-10 |
| Tìm nhất quán trên các màn hình | Người có quyền dùng từng màn | AC-11 đến AC-14 |

## Definition of Done

* Đạt AC-01 đến AC-14 trên API chung và hai màn hình.
* Kết quả đúng thứ tự họ tên → trường khác, vị trí cụm → đúng dấu → A–Z.
* Hồ sơ hiển thị email được xử lý đúng; quyền, bộ lọc và phân trang được áp dụng trước/sau ranking đúng thứ tự.
* Kiểm tra dữ liệu có tên khác dấu, tên trùng, cụm gõ dở, cụm giữa/cuối tên và khớp nhiều trường.
* Dev và QA dùng cùng ví dụ và điều kiện trong Business Rules.

## Change Log

| Version | Date | Người thay đổi | Nội dung |
|---------|------|----------------|----------|
|         |      |                |          |