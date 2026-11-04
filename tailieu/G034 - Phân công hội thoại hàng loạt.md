# [G034] Phân công hội thoại hàng loạt

| Trường | Nội dung |
|--------|----------|
| **Feature ID** | **G034** |
| **Tên** | Màn Phân công hội thoại — gán nhân sự cho nhiều hội thoại cùng lúc |
| **Module** | Thiết lập hội thoại / Phân công |
| **Owner (BA)** | Trân (BA) |
| **Dev assignee** | — |
| **Priority** | **Cao** |
| **Version** | ~~1.0~~ ~~1.1~~ **1.2** |
| **Status** | Draft |
| **Last updated** | **2026-10-08** |

---

## 1. Tổng quan (Overview)

Việc phân công hội thoại cho nhân sự hiện chỉ thực hiện được trong phạm vi **từng hội thoại**: mở chi tiết hội thoại, chọn icon `Assign`, tích nhân sự rồi lưu (**G003 UC-07**). Với đặc thù CSKH — mỗi workspace quản lý hàng chục đến hàng trăm hội thoại, gồm cả hội thoại cá nhân lẫn hội thoại nhóm — cách thao tác này biến việc phân bổ nguồn lực thành chuỗi thao tác lặp lại kéo dài, đặc biệt khi cần bàn giao công việc hoặc tái phân bổ trên diện rộng.

Tính năng **Phân công hội thoại hàng loạt** bổ sung một tab riêng trong **Thiết lập hội thoại**, cho phép Admin và nhân sự có quyền **Quản lý tài khoản / Phân công khách hàng** chọn nhiều hội thoại rồi gán nhân sự phụ trách trong **một lượt thao tác duy nhất**. Màn hình hiển thị đồng thời danh sách hội thoại và danh sách nhân sự, kèm **hiện trạng phân công của từng hội thoại**, để người thực hiện nắm được tình hình trước khi ra quyết định.

Luồng phân công trong từng hội thoại (**G003 UC-07**) được **giữ nguyên**. Hai lối vào thao tác trên **cùng một dữ liệu**, cho kết quả như nhau.

**Use Case Description:**
> Là **Admin hoặc nhân sự có quyền Quản lý tài khoản / Phân công khách hàng**, tôi muốn gán nhiều hội thoại cho nhân sự trong một lượt thao tác, để phân bổ và tái phân bổ khối lượng công việc CSKH mà không phải mở lần lượt từng hội thoại.

**Người dùng mục tiêu (Target users):**
- **Admin workspace** — toàn quyền: gán thêm nhân sự, thay thế toàn bộ người phụ trách, gỡ nhân sự khỏi hội thoại
- **Nhân sự có quyền Quản lý tài khoản / Phân công khách hàng** — trên màn này chỉ **gán thêm**, không có kiểu *Thay thế* (BR10). **Gỡ người khỏi từng hội thoại** thì làm tại **G003 UC-07**
- **Nhân sự không được cấp quyền** — tab Phân công hội thoại bị ẩn hoàn toàn

**Nền tảng:** Web · Android · iOS — hành vi và giới hạn **đồng nhất**, chỉ cách trình bày được khác (BR14).

**Phụ thuộc:** **G002** (Chia sẻ tài khoản Zalo cho Staff) — phạm vi hội thoại nhân sự được xem; **G003** (Chat) — luồng phân công hiện có, quyền gán và gỡ; **G008** (Quản lý nhóm) — hội thoại nhóm trong danh sách; **G020** (Bộ lọc hội thoại) — cơ chế lọc.

**Cross-reference:**
- **G003 UC-07 / BR15** — luồng **gán và gỡ** trong từng hội thoại **giữ nguyên**. Màn này thêm lối **gán hàng loạt**; kiểu *Thay thế* chỉ Admin (BR10).
- **G002 BR09** — tùy chọn *"Xem hội thoại chưa gắn nhân sự"* quyết định nhân sự có thấy và gán được hội thoại chưa gán hay không (BR02).
- **Thiết lập hội thoại** — tab mới chèn vào **vị trí thứ 2**, giữa *Liên kết tài khoản* và *Quản lý thẻ* (BR01, §10A).

---

## 2. Điều kiện tiên quyết & Trigger

**Trigger:** vào **Thiết lập hội thoại** → tab **Phân công hội thoại**.

**Pre-conditions:**
- [ ] Người dùng là **Admin** hoặc **nhân sự có quyền Quản lý tài khoản / Phân công khách hàng** (BR01)
- [ ] Workspace có ít nhất **1 tài khoản Zalo** đang hoạt động

**Post-conditions:** các hội thoại đã chọn có danh sách người phụ trách mới; hội thoại hiện ngay trong danh sách chat của người được gán.

---

## 3. Luồng chính

### UC-01 — Gán thêm nhân sự cho nhiều hội thoại

1. **[Người dùng]** Vào **Thiết lập hội thoại** → tab **Phân công hội thoại** [→ E01]
2. **[Hệ thống]** Mở màn hai cột (§10B). Cột trái liệt kê **hội thoại trong phạm vi người đó được xem** — gồm **cả cá nhân và nhóm** (BR02, BR03). Dưới mỗi hội thoại hiện **người đang phụ trách** (BR05)
3. **[Người dùng]** Lọc và tìm để thu hẹp danh sách (BR04)
4. **[Người dùng]** Tick các hội thoại cần gán
5. **[Hệ thống]** Mở khoá cột nhân sự; mỗi nhân sự hiện **một trong ba trạng thái** theo nhóm hội thoại vừa chọn (BR07)
6. **[Người dùng]** Tick nhân sự cần gán
7. **[Hệ thống]** Cập nhật **dòng tóm tắt** — *"Sẽ thêm {tên} vào {n} hội thoại"* (BR09). Nhân sự không bỏ tick được người đang phụ trách (BR07)
8. **[Người dùng]** Bấm **Lưu**
9. **[Hệ thống]** Hiện **hộp xác nhận** (BR08, §10C). Với **nhân sự có quyền Quản lý tài khoản / Phân công khách hàng**, hộp chỉ nêu nội dung sắp áp và nút **Xác nhận** — kiểu áp cố định là **Thêm vào** [→ AF01]
10. **[Người dùng]** Bấm **Xác nhận** [→ E03, E04, E05, E06]
11. **[Hệ thống]** Áp hàng loạt; toast *"Đã phân công {n} hội thoại"*; danh sách làm mới; người được gán thấy hội thoại ngay (BR13)

*Use case kết thúc.*

### UC-02 — Admin thay thế toàn bộ người phụ trách

1. **[Admin]** Làm bước 1–8 như UC-01
2. **[Hệ thống]** Hiện hộp xác nhận, **có thêm lựa chọn kiểu áp** (BR08, §10C):
   - **Thêm vào** — cộng người đã tick, **giữ nguyên** người đang phụ trách *(chọn sẵn)*
   - **Thay thế** — người đã tick thành **danh sách duy nhất**; ai không tick bị **gỡ**
3. **[Admin]** Chọn kiểu áp → bấm **Xác nhận** [→ AF01, E02, E03, E04]
4. **[Hệ thống]** Áp hàng loạt; toast nêu rõ **đã thêm bao nhiêu, đã gỡ bao nhiêu**

*Use case kết thúc.*

> **Lựa chọn kiểu áp chỉ Admin thấy.** *Thay thế* gỡ người trên **nhiều hội thoại cùng lúc** — xem BR10. Nhân sự vẫn thấy hộp xác nhận, nhưng không có lựa chọn kiểu áp.

### Sơ đồ 1 — Vào màn và chọn

```mermaid
flowchart TD
    A(["Bắt đầu"]) --> B["Vào Thiết lập hội thoại"]
    B --> C{"Có quyền Quản lý tài khoản<br/>hoặc Phân công khách hàng?"}
    C -- "Không" --> X["Không thấy tab Phân công hội thoại — E01"]
    X --> Y(["Kết thúc"])
    C -- "Có" --> D["Mở tab Phân công hội thoại"]
    D --> E["Lọc và tìm hội thoại — BR04"]
    E --> F["Tick hội thoại cần gán"]
    F --> G["Cột nhân sự mở khoá<br/>hiện 3 trạng thái — BR07"]
    G --> H["Tick nhân sự cần gán"]
    H --> I["Dòng tóm tắt: sẽ thêm ...<br/>Admin: gỡ ... nếu chọn Thay thế — BR09"]
    I --> J(["Bấm Lưu — sang sơ đồ 2"])
```

> Auto-generated — comment nếu cần sửa logic

### Sơ đồ 2 — Xác nhận và áp hàng loạt

```mermaid
flowchart TD
    A(["Bấm Lưu"]) --> B["Hộp xác nhận<br/>Admin có thêm lựa chọn Thêm vào / Thay thế — BR08"]
    B --> C{"Xác nhận hay Huỷ?"}
    C -- "Huỷ" --> D(["Quay lại màn<br/>giữ nguyên ô đã tick — AF01"])
    C -- "Xác nhận" --> E["Hệ thống áp hàng loạt"]
    E --> F{"Kết quả"}
    F -- "Xong toàn bộ" --> G(["Người được gán thấy hội thoại ngay — BR13"])
    F -- "Lỗi một phần" --> H(["Giữ phần đã áp<br/>Báo n/tổng + Thử lại phần lỗi — E04"])
    F -- "Lỗi toàn bộ" --> I(["Không áp gì<br/>Phân công cũ giữ nguyên — E05/E06"])
```

> Auto-generated — comment nếu cần sửa logic

### Luồng phụ

- **AF01 — Huỷ ở hộp xác nhận:** bấm **Huỷ** *(hoặc ✕, hoặc phím `Esc`)* → đóng hộp, **không áp gì**, quay lại màn phân công với **toàn bộ ô đã tick giữ nguyên**. Quay lại bước 4 của UC-01.
- **AF02 — Bỏ tick hết hội thoại:** bỏ tick đến khi không còn hội thoại nào được chọn → cột nhân sự **khoá lại**, dòng tóm tắt biến mất (BR06). Quay lại bước 4 của UC-01.

---

## 4. User Flow — người dùng đi qua những gì

| # | Màn | Người dùng thấy | Người dùng làm | Kết quả → đi đâu |
|---|---|---|---|---|
| 1 | Thiết lập hội thoại | Thanh tab, tab **Phân công hội thoại** nằm ngay sau *Liên kết tài khoản* | Bấm vào tab | Không có quyền → **không thấy tab**, dừng · Có quyền → *(B2)* |
| 2 | Phân công | Hai cột; cột trái đủ hội thoại **trong quyền mình**, kèm người đang phụ trách; cột phải **đang khoá** | Đọc lướt hiện trạng | → B3 |
| 3 | Phân công | Thanh lọc: tài khoản Zalo · loại · trạng thái gán · ô tìm | Lọc *(vd: chỉ nhóm, chưa gán)* | Danh sách rút gọn → B4 |
| 4 | Phân công | Danh sách đã lọc, mỗi dòng một ô tick | Tick các hội thoại cần gán | Cột phải **mở khoá** → B5 |
| 5 | Phân công | Nhân sự kèm **3 trạng thái** ☑ ▣ ☐ | Tick người cần gán | Dòng tóm tắt hiện ra → B6 |
| 6 | Phân công | *"Sẽ thêm Minh vào 3 hội thoại"* | Bấm **Lưu** | → B7 |
| 7 | Hộp xác nhận | **Nhân sự:** nội dung sắp áp + nút Xác nhận<br>**Admin:** thêm lựa chọn **Thêm vào / Thay thế**, kèm cảnh báo số người bị gỡ | Chọn kiểu áp *(Admin)* → **Xác nhận** | Bấm **Huỷ** → quay lại B4, giữ nguyên ô đã tick · **Xác nhận** → B8 |
| 8 | Phân công | Đang xử lý | — | **Xong toàn bộ** → B9 · **Lỗi một phần** → B10 · **Lỗi toàn bộ** → B11 |
| 9 | Phân công | Toast *"Đã phân công n hội thoại"*, danh sách làm mới | — | Xong. Người được gán thấy hội thoại **ngay** |
| 10 | Phân công | Toast *"Đã phân công n/tổng"* + nút **Thử lại phần lỗi** | Bấm thử lại *(tuỳ chọn)* | Phần đã áp **giữ nguyên**; thử lại chỉ chạy phần lỗi |
| 11 | Phân công | Toast lỗi; **phân công cũ giữ nguyên**, không thay đổi gì | Thử lại sau | → B4 |

**Ba điểm rủi ro trong luồng và cách xử lý:**

| Rủi ro | Cách xử lý |
|---|---|
| Chọn nhân sự trước khi chọn hội thoại | Cột nhân sự **khoá**, kèm hướng dẫn *"Chọn hội thoại trước"* (BR06) |
| Không nắm được phân công hiện tại sẽ bị thay đổi thế nào | **Dòng tóm tắt** ở bước 6 nêu số **thêm** *(Admin thêm vế gỡ có điều kiện)*; **hộp xác nhận** ở bước 7 chốt **thêm** và **gỡ** theo kiểu áp đã chọn (BR09) |
| Nhân sự thao tác nhầm trên nhiều hội thoại | Hộp xác nhận của nhân sự **không có lựa chọn kiểu áp**; kiểu áp cố định là *Thêm vào* — màn này **không gỡ ai** (BR08, BR10). Gỡ thì làm từng hội thoại tại G003 UC-07 |

---

## 5. Luồng ngoại lệ

| Code | Trigger | UI Response | Notification | Recovery |
|------|---------|-------------|--------------|----------|
| **E01** | **Không có quyền Quản lý tài khoản hay Phân công khách hàng** *(UC-01 b1)* | **Ẩn hoàn toàn** tab *Phân công hội thoại* (**BR-C06**) — thanh tab chỉ còn 4 tab như cũ. Gọi thẳng URL → từ chối | Ghi log truy cập trái phép | — |
| **E02** | **Nhân sự không phải Admin** cố dùng kiểu **Thay thế** *(UC-02 b3)* | Hộp chọn **không hiện** với họ. Gọi API thẳng → từ chối | Ghi log | — |
| **E03** | **Hội thoại không còn tồn tại** khi lưu *(nhóm đã giải tán, đã rời)* | Bỏ qua hội thoại đó, **vẫn áp cho phần còn lại**; toast nêu rõ *"{n} hội thoại không còn tồn tại, đã bỏ qua"* | Ghi error log | Tải lại danh sách |
| **E04** | **Áp thành công một phần** — một số hội thoại lỗi | **Giữ kết quả đã áp được**, không hoàn tác. Toast: *"Đã phân công {n}/{tổng} hội thoại. {m} hội thoại lỗi."* + nút **Thử lại phần lỗi** | Ghi error log kèm danh sách lỗi | Bấm **Thử lại phần lỗi** |
| **E05** | **Mất mạng** *(bước lưu)* | **Không áp gì** — phân công cũ giữ nguyên (BR12). Toast: *"Mất kết nối, vui lòng thử lại"*; **giữ nguyên** các ô đã tick | — | Lưu lại khi có mạng |
| **E06** | **Lỗi hệ thống (500)** *(bước lưu)* | **Không áp gì** — phân công cũ giữ nguyên (BR12). Toast: *"Lỗi hệ thống. Vui lòng thử lại sau"*; giữ nguyên ô đã tick | Ghi error log | Lưu lại |
| **E07** | **Chọn quá 200 hội thoại** một lượt *(UC-01 b4)* | Chặn tick thêm; dòng nhắc *"Tối đa 200 hội thoại một lượt"* | — | Chia làm nhiều lượt |

**Confirmation Log:** E01 ← UC-01 b1 · E02 ← UC-02 b3 *(điểm thi hành BR10)* · E03/E04 ← UC-01 b9 · UC-02 b4 · E07 ← UC-01 b4 *(điểm thi hành BR12)* · E05/E06 ← độc lập (mạng/server).

---

## 6. Business Rules

| Code | Rule | Lý do |
|------|------|-------|
| **BR01** | **Lối vào: Thiết lập hội thoại → tab "Phân công hội thoại".** Tab đặt **ngay sau *Liên kết tài khoản*, trước *Quản lý thẻ***. Thứ tự tab sau khi thêm: *Liên kết tài khoản · **Phân công hội thoại** · Quản lý thẻ · Tin nhắn mẫu · Tài khoản ngân hàng*. Tab **ẩn hoàn toàn** với người không có quyền **Quản lý tài khoản** hay **Phân công khách hàng** (**BR-C06**) | Vị trí này khớp trình tự thiết lập của người dùng: **liên kết tài khoản Zalo → phân công hội thoại cho nhân sự → cấu hình thẻ và tin nhắn mẫu** |
| **BR02** | **Cột hội thoại chỉ liệt kê hội thoại người đó được xem** — theo đúng phạm vi tài khoản Zalo được gán (**G002**) và luật xem hội thoại (**G003 BR02/BR11/BR18**). Admin thấy tất cả.<br>**Hội thoại chưa gán:** nhân sự đang bật **"Xem hội thoại chưa gắn nhân sự"** (**G002 BR09**) **thấy và gán được** các hội thoại đó ngay tại màn này | Màn hình này **không mở rộng** phạm vi dữ liệu so với màn Chat. Chiều ngược lại cũng đúng: hội thoại đã nhìn thấy thì phải phân công được — nhóm nhân sự bật tùy chọn *"Xem hội thoại chưa gắn nhân sự"* chính là đối tượng sử dụng chủ yếu, thao tác điển hình là lọc *"chưa gán"* rồi phân bổ cho cả đội trong một lượt |
| **BR03** | Cột hội thoại gồm **cả hội thoại cá nhân và hội thoại nhóm**, cùng một danh sách, phân biệt bằng **biểu tượng** 👤 / 👥 | Hội thoại cá nhân cũng phát sinh nhu cầu phân công hàng loạt tương đương hội thoại nhóm; tách thành hai màn hình là nhân đôi cùng một nghiệp vụ |
| **BR04** | **Bộ lọc:** tài khoản Zalo · loại *(cá nhân / nhóm / tất cả)* · trạng thái *(đã gán / chưa gán / tất cả)* · **ô tìm theo tên hội thoại**. Lọc xong **giữ nguyên các ô đã tick** trước đó | Không có bộ lọc thì màn hình mới không nhanh hơn cách cũ. Giữ lựa chọn khi đổi bộ lọc để người dùng gom hội thoại từ nhiều nhóm điều kiện khác nhau trong cùng một lượt |
| **BR05** | Dưới mỗi hội thoại hiện **tên người đang phụ trách**; chưa ai phụ trách thì ghi **"chưa gán"** | Người phân công cần nắm hiện trạng trước khi quyết định; nếu phải mở từng hội thoại để xem thì màn hình này không còn tác dụng |
| **BR06** | **Chưa tick hội thoại nào → cột nhân sự bị khoá**, kèm câu *"Chọn hội thoại trước"* | Chưa xác định tập hội thoại thì không tính được trạng thái của nhân sự (BR07). Khoá chủ động rõ ràng hơn là cho thao tác rồi báo lỗi |
| **BR07** | Mỗi nhân sự hiện **một trong ba trạng thái** theo nhóm hội thoại đang chọn: **☑** có ở **tất cả** · **▣** có ở **một số** *(ghi rõ "có ở n/N")* · **☐** **không có** ở cái nào.<br>**Nhân sự** chỉ tick **thêm**: ô ☐ → ☑, ô ▣ → ☑. **Không bỏ được tick** xuống thấp hơn hiện trạng — người đang phụ trách **không bỏ tick được**. Người vừa tick thêm trong lượt này thì bỏ tick lại được.<br>**Admin** tick và bỏ tick tự do | Khi tập hội thoại được chọn có phân công khác nhau, hai trạng thái tick/không tick không diễn đạt đủ hiện trạng, dẫn tới thao tác sai. Nhân sự chỉ có kiểu *Thêm vào* (BR10) nên bỏ tick người đang phụ trách **không có tác dụng** — cho bỏ tick thì màn báo một việc sẽ không xảy ra |
| **BR08** | **Bấm Lưu luôn mở hộp xác nhận** — áp cho mọi vai trò.<br>• **Nhân sự có quyền Quản lý tài khoản / Phân công khách hàng:** hộp nêu nội dung sắp áp và nút **Xác nhận**; kiểu áp **cố định là Thêm vào**, không có lựa chọn<br>• **Admin:** hộp có thêm **hai kiểu áp** — **Thêm vào** *(cộng thêm, giữ người đang phụ trách; chọn sẵn)* và **Thay thế** *(người đã tick thành danh sách duy nhất, ai không tick bị gỡ)*<br>**Huỷ ở hộp này không áp gì**, quay lại màn với các ô đã tick giữ nguyên (AF01) | Thao tác này ảnh hưởng **tới 200 hội thoại một lượt**, nên một bước xác nhận là cần cho **mọi vai trò**. Riêng lựa chọn kiểu áp chỉ mở cho Admin vì *Thay thế* gỡ người **hàng loạt** (BR10) |
| **BR09** | Trước khi Lưu luôn hiện **dòng tóm tắt** nêu rõ **sẽ thêm ai vào bao nhiêu hội thoại**.<br>• **Nhân sự:** chỉ có vế **thêm** — không bao giờ hiện vế gỡ.<br>• **Admin:** bỏ tick người đang phụ trách thì có thêm vế gỡ, **kèm điều kiện**: *"gỡ {tên} khỏi {n} hội thoại — nếu chọn Thay thế"*. Kiểu áp chọn sau ở hộp xác nhận nên lúc này chưa chắc có gỡ.<br>**Đây KHÔNG phải toast.** Dòng này **nằm cố định cuối màn**, **luôn hiển thị**, và **cập nhật ngay** mỗi lần tick thêm hoặc bỏ tick | Điểm kiểm soát cuối trước khi áp trên diện rộng. Sai sót ở bước này ảnh hưởng đồng thời nhiều hội thoại và khó khôi phục. Toast tự tắt sau vài giây nên **không dùng được** ở đây — người dùng cần đọc rồi mới quyết định bấm Lưu |
| **BR10** | **Kiểu "Thay thế" chỉ Admin dùng được.** Nhân sự có quyền Quản lý tài khoản / Phân công khách hàng **không thấy** hộp chọn kiểu áp | *Thay thế* gỡ **mọi người không được tick** trên **tới 200 hội thoại một lượt**, và **không khôi phục được**. Gỡ từng người trong một hội thoại *(G003 UC-07)* thì nhân sự làm được; gỡ hàng loạt thì giữ cho Admin vì **mức ảnh hưởng** khác hẳn |
| **BR11** | **Luồng gán trong từng hội thoại (G003 UC-07) giữ nguyên.** Hai lối vào, **cùng một dữ liệu** — gán ở đâu cũng cho kết quả như nhau | Phân công một hội thoại đơn lẻ vẫn thực hiện tại chỗ, không buộc người dùng rời khỏi ngữ cảnh đang làm việc |
| **BR12** | **Tối đa 200 hội thoại một lượt** (E07). Kết quả áp hàng loạt chia **hai trường hợp**:<br>• **Lỗi toàn bộ** *(mất mạng, lỗi hệ thống)* — **không áp gì**, phân công cũ **giữ nguyên**, báo lỗi và cho thử lại (E05, E06)<br>• **Lỗi một phần** — phần nào áp được thì **giữ**, báo *"Đã phân công {n}/{tổng}"* kèm nút **Thử lại phần lỗi** (E04) | Lỗi toàn bộ thì hoàn tác là đúng: người dùng biết chắc hệ thống chưa đổi gì. Lỗi một phần mà hoàn tác hết là **huỷ cả phần đã chạy được**, buộc thao tác lại từ đầu vì một vài trường hợp lỗi |
| **BR13** | Gán xong **cập nhật realtime** (**BR-C12**): hội thoại hiện ngay trong danh sách chat của người được gán, biến mất khỏi người bị gỡ — **không cần tải lại trang** | Phân công chỉ có giá trị khi người được gán tiếp nhận được ngay; chậm trễ cập nhật buộc phải thông báo thủ công song song |
| **BR14** | **Nền tảng:** hành vi và giới hạn **đồng nhất** Web · Android · iOS. **Web** hai cột cạnh nhau; **mobile** xếp dọc — chọn hội thoại xong bấm **Tiếp** để sang bước chọn nhân sự | Bố cục hai cột trên màn hình hẹp làm tên hội thoại và tên nhân sự đều bị cắt, không đọc được |

---

## 7. State Machine

**N/A** — màn này **không tạo trạng thái mới**. Vòng đời phân công hội thoại vẫn theo **G003** *(đã gán ↔ chưa gán)*; G034 chỉ là **một cách thao tác khác** lên cùng dữ liệu (BR11).

---

## 8. Data Model / 9. API Contract

**N/A — thuần nghiệp vụ.** Dùng lại dữ liệu phân công sẵn có của **G003**. Cách gọi hàng loạt do kỹ thuật quyết, miễn thỏa **BR12** *(không phải tất-cả-hoặc-không-gì)* và **BR13** *(realtime)*.

---

## 10. UI/UX Notes

### 10A — Lối vào: thêm một tab

Menu trái **Chăm sóc khách hàng → Thiết lập hội thoại**, thanh tab hiện có **4 tab**. Thêm tab mới vào **vị trí thứ 2**:

```
┌ Cài đặt tin nhắn ─────────────────────────────────────────────────────┐
│                                                                        │
│  Liên kết tài khoản │ Phân công hội thoại │ Quản lý thẻ │ Tin nhắn mẫu │
│                     └─────── MỚI ────────┘                             │
│                                             │ Tài khoản ngân hàng      │
└────────────────────────────────────────────────────────────────────────┘
```

| Thành phần | Quy định |
|---|---|
| **Vị trí tab** | **Thứ 2** — ngay sau *Liên kết tài khoản*, **trước** *Quản lý thẻ* (BR01) |
| **Tên tab** | **"Phân công hội thoại"** |
| **Bốn tab cũ** | **Giữ nguyên** tên và thứ tự tương đối |
| Quyền | **Ẩn hoàn toàn** tab này với người không có quyền **Quản lý tài khoản** hay **Phân công khách hàng** — thanh tab về lại 4 tab (BR01, BR-C06, E01) |

### 10B — Màn Phân công hội thoại *(bản Web)*

```
┌ Phân công hội thoại ──────────────────────────────────────────────┐
│  Tài khoản Zalo: [Tất cả ▾]   Loại: [Tất cả ▾]   [Chưa gán ▾]     │
│  🔍 Tìm hội thoại                                                  │
├────────────────────────────────┬──────────────────────────────────┤
│  HỘI THOẠI            Đã chọn 3│  NHÂN SỰ                         │
│                                │  🔍 Tìm nhân sự                   │
│  ☑ 👥 Kho Q7                   │                                  │
│       Lan, Hoa                 │  ☑ Lan          có ở cả 3         │
│  ☑ 👥 Giao hàng Q1             │  ▣ Hoa          có ở 2/3          │
│       Lan                      │  ☐ Minh                          │
│  ☑ 👤 Chị Mai - 0909...        │  ☐ Tuấn                          │
│       Lan, Hoa                 │                                  │
│  ☐ 👥 Nội bộ CSKH              │                                  │
│       chưa gán                 │                                  │
│  ☐ 👤 Anh Nam - 0912...        │                                  │
│       Minh                     │                                  │
├────────────────────────────────┴──────────────────────────────────┤
│  Sẽ thêm Minh vào 3 hội thoại                     [Huỷ]  [Lưu]    │
└───────────────────────────────────────────────────────────────────┘
```

| Thành phần | Quy định |
|---|---|
| **Thanh lọc** | Tài khoản Zalo · Loại · Trạng thái gán · ô tìm (BR04) |
| **Cột trái — hội thoại** | Biểu tượng **👤 cá nhân / 👥 nhóm** (BR03) · tên hội thoại · **dòng dưới là người đang phụ trách** hoặc *"chưa gán"* (BR05) · bộ đếm **"Đã chọn n"** |
| **Cột phải — nhân sự** | Ô tìm · checkbox **3 trạng thái** ☑ ▣ ☐ (BR07) · ô ▣ ghi rõ **"có ở n/N"**. **Khoá** khi chưa chọn hội thoại nào (BR06). Với **nhân sự**, ô của người đang phụ trách **không bỏ tick được** (BR07) |
| **Dòng tóm tắt** | **Thanh cố định cuối màn**, luôn hiện, cập nhật ngay theo thao tác. **Không phải toast** (BR09). Nhân sự: chỉ vế thêm. Admin: vế gỡ ghi *"— nếu chọn Thay thế"* |
| **Nút** | **Huỷ** · **Lưu** |

### 10C — Hộp xác nhận

**Nhân sự có quyền Quản lý tài khoản / Phân công khách hàng:**

```
┌ Xác nhận phân công ───────────────────────────┐
│                                               │
│  Sẽ thêm Minh vào 3 hội thoại.                │
│  Người đang phụ trách được giữ nguyên.        │
│                                               │
│                      [ Huỷ ]  [ Xác nhận ]    │
└───────────────────────────────────────────────┘
```

**Admin — có thêm lựa chọn kiểu áp:**

```
┌ Xác nhận phân công cho 3 hội thoại ───────────┐
│                                               │
│  ( ) Thêm vào                                 │
│      Cộng thêm người đã chọn.                 │
│      Người đang phụ trách GIỮ NGUYÊN.         │
│                                               │
│  ( ) Thay thế                                 │
│      Người đã chọn thành danh sách duy nhất.  │
│      ⚠️ Sẽ gỡ Hoa khỏi 2 hội thoại.           │
│                                               │
│                      [ Huỷ ]  [ Xác nhận ]    │
└───────────────────────────────────────────────┘
```

| Thành phần | Quy định |
|---|---|
| **Ai thấy hộp này** | **Mọi vai trò** — nhân sự và Admin đều phải xác nhận trước khi áp (BR08) |
| **Lựa chọn kiểu áp** | **Chỉ Admin** (BR08, BR10). Nhân sự không thấy phần này; kiểu áp cố định là *Thêm vào* |
| **Mặc định của Admin** | **Thêm vào** được chọn sẵn — kiểu an toàn |
| **Cảnh báo** | Kiểu *Thay thế* ghi rõ **sẽ gỡ ai khỏi bao nhiêu hội thoại**; không gỡ ai thì **không hiện** dòng ⚠️ |
| **Huỷ** | Đóng hộp, **không áp gì**, quay lại màn với **các ô đã tick giữ nguyên** (AF01). Phím `Esc` và nút ✕ có tác dụng như Huỷ |

### 10D — Bản mobile

Hai cột xếp thành **hai bước**: chọn hội thoại → bấm **Tiếp** → chọn nhân sự → **Lưu**. Nút **Quay lại** ở bước 2 **giữ nguyên các ô đã tick** ở bước 1.

**Giữ nguyên hệt Web:** bộ lọc · 3 trạng thái checkbox · dòng tóm tắt · hộp chọn kiểu áp · mọi giới hạn (BR14).

---

## 11. Acceptance Criteria

**Lối vào & quyền**
- [ ] **Thiết lập hội thoại** có tab **Phân công hội thoại** ở **vị trí thứ 2** — sau *Liên kết tài khoản*, trước *Quản lý thẻ* (AC-BR01/10A)
- [ ] Bốn tab cũ **giữ nguyên** tên và thứ tự tương đối (AC-BR01)
- [ ] Người **không có quyền Quản lý tài khoản hay Phân công khách hàng** → **không thấy tab này**, thanh tab còn 4 tab; gọi thẳng URL → từ chối + ghi log (AC-BR01/E01)

**Danh sách hội thoại**
- [ ] Cột trái có **cả hội thoại cá nhân và nhóm**, phân biệt bằng biểu tượng (AC-BR03)
- [ ] Nhân sự **chỉ thấy hội thoại của tài khoản Zalo mình được gán**; Admin thấy tất cả (AC-BR02)
- [ ] Nhân sự **bật "Xem hội thoại chưa gắn nhân sự"** → **thấy và gán được** hội thoại chưa gán (AC-BR02, G002 BR09)
- [ ] Nhân sự **tắt** tùy chọn đó → **không thấy** hội thoại chưa gán trong danh sách (AC-BR02)
- [ ] Dưới mỗi hội thoại hiện **người đang phụ trách**, chưa ai thì ghi *"chưa gán"* (AC-BR05)
- [ ] Lọc theo **tài khoản Zalo · loại · trạng thái gán** và tìm theo tên đều chạy (AC-BR04)
- [ ] Đổi bộ lọc → **các ô đã tick vẫn giữ** (AC-BR04)

**Chọn nhân sự**
- [ ] Chưa tick hội thoại nào → cột nhân sự **khoá**, hiện *"Chọn hội thoại trước"* (AC-BR06)
- [ ] Chọn 3 hội thoại, người A có ở cả 3 → ô A hiện **☑** (AC-BR07)
- [ ] Người B có ở 2/3 → ô B hiện **▣** kèm chữ **"có ở 2/3"** (AC-BR07)
- [ ] Người C không có ở cái nào → ô C hiện **☐** (AC-BR07)
- [ ] Dòng tóm tắt nêu đúng **số sẽ thêm** (AC-BR09)
- [ ] **Nhân sự**: ô của người đang phụ trách (☑, hoặc phần đã có của ▣) **không bỏ tick được**; người vừa tick thêm thì bỏ tick lại được (AC-BR07)
- [ ] **Nhân sự**: dòng tóm tắt **không bao giờ** có vế "gỡ" (AC-BR09)
- [ ] **Admin** bỏ tick người đang phụ trách → dòng tóm tắt thêm *"gỡ {tên} khỏi {n} hội thoại — nếu chọn Thay thế"*; chọn **Thêm vào** ở hộp xác nhận → **không ai bị gỡ** (AC-BR09/BR08)
- [ ] Dòng tóm tắt **nằm cố định cuối màn và không tự tắt**; tick thêm hoặc bỏ tick thì **cập nhật ngay** (AC-BR09)

**Lưu**
- [ ] **Mọi vai trò** bấm Lưu → đều hiện **hộp xác nhận** (AC-BR08/10C)
- [ ] **Nhân sự có quyền Quản lý tài khoản / Phân công khách hàng** → hộp **không có** lựa chọn kiểu áp; xác nhận là áp kiểu **Thêm vào** (AC-BR08/BR10)
- [ ] **Admin** → hộp có **hai kiểu áp**, mặc định chọn sẵn **Thêm vào** (AC-BR08/10C)
- [ ] Chọn **Thêm vào** → người đang phụ trách **giữ nguyên**, chỉ cộng thêm (AC-BR08)
- [ ] Chọn **Thay thế** → người không tick **bị gỡ**; hộp đã cảnh báo trước số người bị gỡ (AC-BR08/10C)
- [ ] Bấm **Huỷ** *(hoặc phím `Esc`, hoặc ✕)* → **không áp gì**, quay lại màn với **ô đã tick giữ nguyên** (AC-AF01)
- [ ] Bỏ tick hết hội thoại → cột nhân sự **khoá lại**, dòng tóm tắt biến mất (AC-AF02/BR06)
- [ ] Nhân sự gọi API kiểu **Thay thế** → **từ chối** + ghi log (AC-BR10/E02)

**Sau khi lưu**
- [ ] Người được gán thấy hội thoại **ngay**, không cần tải lại trang (AC-BR13)
- [ ] Người bị gỡ thấy hội thoại **biến mất ngay** (AC-BR13)
- [ ] Gán ở màn này và gán trong từng hội thoại (**G003 UC-07**) cho **kết quả như nhau** (AC-BR11)

**Giới hạn & lỗi**
- [ ] Tick đến **200** hội thoại → chặn tick thêm, hiện *"Tối đa 200 hội thoại một lượt"* (AC-BR12/E07)
- [ ] **Lỗi một phần** → **giữ phần đã áp được**, báo *"Đã phân công n/tổng"* + nút **Thử lại phần lỗi** (AC-BR12/E04)
- [ ] **Lỗi toàn bộ** *(mất mạng, lỗi hệ thống)* → **không áp gì**, phân công cũ **giữ nguyên** (AC-BR12/E05/E06)
- [ ] Hội thoại đã giải tán → **bỏ qua**, vẫn áp cho phần còn lại (AC-E03)
- [ ] Mất mạng khi lưu → **giữ nguyên các ô đã tick** (AC-E05)

**Nền tảng**
- [ ] **Mobile** chia hai bước, bấm **Quay lại** vẫn **giữ ô đã tick** ở bước 1 (AC-BR14/10D)
- [ ] Không có chênh lệch **hành vi** giữa Web · Android · iOS (AC-BR14)

---

## 12. Out of Scope

| # | Nội dung | Ghi chú |
|---|---|---|
| **OOS01** | **Chọn một nhân sự rồi tick nhiều hội thoại** *(chiều ngược)* | Chiều hiện tại đã phủ được: chọn N hội thoại rồi tick 1 người |
| **OOS02** | **Phân công tự động** theo thẻ, theo tải, theo ca trực | Cần luật chia việc riêng — nghiệp vụ khác hẳn |
| **OOS03** | **Chuyển toàn bộ việc của người A sang người B** bằng một nút | Làm được bằng cách lọc *"đã gán cho A"* rồi dùng kiểu **Thay thế** |
| **OOS04** | **Lịch sử phân công** — ai gán ai, lúc nào | Backlog |
| **OOS05** | Phân công cho **nhóm nhân sự / phòng ban** | Hiện chỉ gán theo từng người |
| **OOS06** | Mở kiểu **Thay thế** cho nhân sự | Giữ cho Admin (BR10). Gỡ từng hội thoại đã mở cho nhân sự tại **G003 BR15** |

---

## 13. Dependencies

**Phụ thuộc vào**

| Spec | Nội dung |
|---|---|
| **G003 — Chat** | **UC-07** luồng gán hiện có *(giữ nguyên — BR11)* · **BR15** ai được gán, ai được gỡ (BR10) · **BR02/BR11/BR18** phạm vi xem hội thoại (BR02) |
| **G002 — Chia sẻ tài khoản Zalo** | Nhân sự được gán tài khoản Zalo nào → thấy hội thoại nào · **BR09** tùy chọn *"Xem hội thoại chưa gắn nhân sự"* quyết định có thấy và gán được hội thoại chưa gán không (BR02). Cùng nằm trong **Thiết lập hội thoại**, tab *Liên kết tài khoản* đứng ngay trước (BR01) |
| **G020 — Bộ lọc hội thoại** | Dùng lại cách lọc sẵn có (BR04) |
| **G008 — Quản lý nhóm** | Hội thoại nhóm trong danh sách (BR03) |

**Được phụ thuộc bởi**

| Spec | Nội dung |
|---|---|
| **Ma trận phân quyền** | §3 bổ sung dòng **Phân công hàng loạt** |

---

## 14. Open Questions

| # | Câu hỏi | Người quyết định | Trạng thái |
|---|---|---|---|
| **OQ01** | **Trần 200 hội thoại một lượt có hợp lý không?** Con số này BA đặt để màn không treo; dev đo thử xem hệ thống chịu được bao nhiêu thì chốt lại | Dev | ⏳ Chờ dev — **không chặn build** |

---

## 15. Performance & Scalability

| Mục | Yêu cầu |
|---|---|
| **Mở màn** | Danh sách hội thoại hiện trong ≤ **2 giây** với **1.000 hội thoại đầu**; còn lại cuộn tới đâu tải tới đó |
| **Lọc / tìm** | Kết quả trong ≤ **1 giây** |
| **Tick hội thoại** | Cột nhân sự tính lại **3 trạng thái** trong ≤ **300 mili giây**, kể cả khi chọn 200 hội thoại |
| **Lưu hàng loạt** | 200 hội thoại xong trong ≤ **10 giây**; quá thì hiện tiến độ *"Đang phân công n/tổng"* |

---

## 16. Rollout & Migration

| Mục | Nội dung |
|---|---|
| **Rollout strategy** | Phát hành cùng lúc **tab mới** và **nội dung tab**. Bốn tab cũ và luồng gán trong từng hội thoại **giữ nguyên suốt quá trình** |
| **Data migration** | **Không cần** — dùng lại dữ liệu phân công sẵn có của G003 |
| **Breaking change** | **Không.** Lối cũ giữ nguyên, lối mới là thêm |
| **User communication** | Báo cho Admin và nhân sự có quyền Quản lý tài khoản / Phân công khách hàng: nay gán được **nhiều hội thoại một lượt** tại *Thiết lập hội thoại → tab **Phân công hội thoại***; lưu ý **Thay thế sẽ gỡ người đang phụ trách** |
| **Deploy order** | G002, G003 (đã có) → G034 |

---

## Changelog

| Ngày | Version | Người thay đổi | Sections | Nội dung |
|------|---------|----------------|----------|----------|
| 2026-09-30 | **1.0** | Trân (BA) | Toàn bộ | Tạo G034 — gán nhiều hội thoại cho nhân sự trong một lượt, tại **tab thứ 2 của Thiết lập hội thoại**. Màn hai cột: hội thoại · nhân sự **3 trạng thái** ☑ ▣ ☐. Chống xoá nhầm: **dòng tóm tắt** · **hộp xác nhận cho mọi vai trò** · cột nhân sự khoá khi chưa chọn hội thoại. Áp lỗi một phần thì giữ phần đã áp + **Thử lại phần lỗi**. Luồng gán từng hội thoại (G003 UC-07) giữ nguyên |
| 2026-10-08 | **1.1** | Trân (BA) | 1–6, 10–12, 16 | **Theo CR-005:** đổi tên quyền thành **Quản lý tài khoản / Phân công khách hàng**. BR10 giữ luật *Thay thế chỉ Admin*, đổi lý do sang **mức ảnh hưởng** |
| 2026-10-08 | **1.2** | Trân (BA) | 3, 4, 6, 10, 11 | **Dòng tóm tắt:** nhân sự không bỏ tick được người đang phụ trách, không có vế gỡ; Admin ghi vế gỡ kèm *"nếu chọn Thay thế"*. **+3 AC** |

---

> **Lưu ý cho AI khi đọc spec này:**
> - Spec **thuần nghiệp vụ** — Section 8 và 9 ghi `N/A`.
> - **BR02 quan trọng nhất về dữ liệu:** màn này **KHÔNG nới phạm vi xem** — ai không thấy hội thoại ở màn Chat thì cũng không thấy ở đây. Ngược lại, nhân sự bật **"Xem hội thoại chưa gắn nhân sự"** (G002 BR09) thì **thấy và gán được** hội thoại chưa gán.
> - **BR07:** checkbox nhân sự có **3 trạng thái**, không phải 2. Ô ▣ phải ghi rõ **"có ở n/N"**. **Nhân sự chỉ tick lên**, không bỏ tick được người đang phụ trách.
> - **BR08 + BR10 đi liền nhau:** **mọi vai trò đều qua hộp xác nhận**; riêng **lựa chọn kiểu áp chỉ Admin thấy**. Đây là cách giới hạn *Thay thế* cho Admin mà không phải khoá từng ô.
> - **BR09:** dòng tóm tắt là **chốt chặn chống xoá nhầm hàng loạt** — không được bỏ để tiết kiệm chỗ, và **không được làm thành toast** *(toast tự tắt, người dùng không kịp đọc trước khi bấm Lưu)*.
> - **BR11:** **không gỡ** luồng gán cũ trong từng hội thoại (G003 UC-07).
> - **BR12 có hai vế, đừng gộp:** **lỗi toàn bộ** → không áp gì, giữ nguyên phân công cũ. **Lỗi một phần** → giữ phần đã áp, cho thử lại phần lỗi.
> - Section 12 (Out of Scope) là danh sách **cấm** — không implement dù có vẻ logic.
> - Section 11 (Acceptance Criteria) là checklist tự verify trước khi báo done.
