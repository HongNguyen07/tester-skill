---
id: TP-NR-TIM-NHOM-CHUNG
feature: NR-TIM-NHOM-CHUNG   # không có FEAT spine (brief OUTLINE-1712 §1) → dùng featureId; không tick FEAT §4.4
createdBy: QA (qa-test-planner)
createdAt: 2026-12-17
status: Draft          # Draft | Ready | Executing | Signed-off
lane: high-risk
caseCode: TNCH
sourcePrefix: ZTN:
---

# TP-NR-TIM-NHOM-CHUNG: Test Plan — [Zalo Chat] Bổ sung tìm kiếm nhóm chung theo tên thành viên (Z06)

> Phase 2 (qa-test-planner), run /qa-orchestrator OUTLINE-1712, **đợt 2**, dòng Z06. Brief: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md` (§4 quy ước case, §5 CẤM, §7 quyết định Hồng, §8 bài học đợt 1).
> Nguồn AC/BR = `wiki/qa/intake/INTAKE-NR-TIM-NHOM-CHUNG.md` (§2.1 bảng ánh xạ mã ↔ dòng: **BR-01…BR-14 và AC-01…AC-45 theo mã tài liệu; BR-15…BR-19 do intake gán**) + tài liệu gốc `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung tìm kiếm nhóm chung theo tên thành viên.md` (v1.0.1, Outline updatedAt 2026-12-10; trích nguồn `ZTN:<dòng>`, AC-n ở dòng 92+n) + ảnh `tailieu/outline-2026-12-17/anh/Z06-tim-nhom-chung.png`.
> Hồng đã **duyệt GA-01…GA-12** của intake (brief §7.2) → case dựa GA ghi `GA-nn` ở cột Trace (sau BR/AC), Expected viết theo GA như khẳng định. Shift-left Phase 2–3 (brief §7.1): case phụ thuộc Q chặn viết đủ bước/dữ liệu, Expected `Chờ Q-nn`, Note "KHÔNG tính phủ".
> Chỉ phần hiện hành v1.0.1 (gạch ngang = bản cũ, không viết case). Automation chưa cấu hình → chỉ design. Không có FEAT → không tick §4.4.

## 1. Scope
- **FEAT:** Không có FEAT spine — `NR-TIM-NHOM-CHUNG (Z06)`: ô tìm kiếm danh sách hội thoại Zalo Chat trả thêm **nhóm chung** theo **tên đang hiển thị của thành viên** (trong mục **Liên hệ**, sau liên hệ cá nhân, nhãn `Thành viên: {Tên}`, tối đa 2 chip nguồn + `+N`), **phạm vi theo vai trò** (Admin: toàn bộ TK liên kết của workspace; nhân sự: chỉ nhóm được phân công + còn quyền xem), gộp nguồn cùng nhóm Zalo + cùng tên, sắp xếp (nhân sự: theo nguồn đầu; Admin: ưu tiên nhóm Admin phụ trách rồi tin mới nhất), xem trước 10 dòng / Xem tất cả, popover **Chọn tài khoản để tương tác** (tìm theo tên + SĐT) và **kiểm lại vai trò + quyền lúc mở hội thoại** (`ZTN:21-22`, `:46`, `:74-87`).
- **In scope (QA black-box):** acceptance 45 AC / 14 BR (+ BR-15…19 intake gán) · system (vai trò × số nguồn × trạng thái kết nối × phân công × thời điểm tin) · e2e (tìm → mở hội thoại, đổi quyền/vai trò/kết nối giữa chừng) · regression (ô tìm kiếm hợp nhất G017: Liên hệ cá nhân, Hội thoại, Tin nhắn, tra cứu SĐT, luồng mở, ngắt kết nối) · **security-test** (hard gate) · exploratory · a11y (popover) · perf-smoke (không ngưỡng).
  - Việc cần đo: chuẩn hoá từ khoá (trim, gộp khoảng trắng, ≥ 2 ký tự, hoa/thường, dấu, `đ`=`d`), tên đang hiển thị (gợi nhớ / gốc), điều kiện nhóm (chưa giải tán, nguồn + người khớp còn là thành viên, người khớp ≠ nguồn, có hội thoại trên Gopany), phạm vi theo vai trò **trước** khi gộp, gộp nhóm, nhãn / chip / `+N`, thứ tự + số lượng + 10 dòng xem trước, tên ≤ 20 ký tự, popover (5 dòng, cuộn, tìm tên/SĐT, trạng thái rỗng), mở hội thoại (1 nguồn / ≥ 2 nguồn / ngắt kết nối), kiểm lại quyền lúc mở, **không rò phạm vi** (UI + API).
- **Out of scope (dev sở hữu):** unit / integration / contract (BE/FE tự lo).
- **Out of scope (theo tài liệu `ZTN:28-31`, chỉ viết case **phủ định**, không viết case chức năng):** OOS-01 tìm theo tên Zalo gốc của thành viên đã có tên gợi nhớ trên nguồn đó · OOS-02 tìm nhóm chung theo SĐT thành viên · OOS-03 danh sách Nhóm chung trong popup thông tin TK / danh bạ nhóm / quản lý nhóm · OOS-04 gộp dữ liệu hội thoại / lịch sử / phân công giữa các nguồn.
- **Giữ nguyên (hồi quy, `ZTN:24`):** liên hệ cá nhân theo từng TK, tra cứu SĐT, mục Hội thoại và Tin nhắn, quyền xem, quy tắc phân công, luồng mở hội thoại, ngắt kết nối, cách rút gọn chip nguồn (quy tắc chip: **Q-06**).

## 2. Test types áp dụng
| Type | Có? | Ghi chú |
| --- | --- | --- |
| Acceptance (theo AC) | ✅ | AC-01…AC-45 mỗi AC ≥ 1 case; quy tắc có trong BR nhưng không có AC (BR-05 "không gọi Hub", BR-14 "đổi từ khoá → về đầu", BR-18 "không nhãn chữ / không tooltip", BR-15, BR-16, BR-17, BR-19) → **nhóm A**, Trace ghi BR, Expected đúng chữ tài liệu |
| System / E2E | ✅ | Tìm → click → hội thoại đúng nguồn; đổi quyền / vai trò / kết nối **giữa chừng** (AC-21, 41, 42; cần 2 phiên); phạm vi nhân sự vs Admin trên **cùng dữ liệu** |
| Regression | ✅ | Cờ `regression-scope`: G017 (Liên hệ cá nhân, Hội thoại, Tin nhắn, tra cứu SĐT, Xem tất cả); popup Nhóm chung của NRTT giữ nguyên (`ZTN:77`). Ứng viên automation (chưa chạy) |
| Exploratory | ✅ | Charter ngắn (cờ `flaky-risk`): gõ liên tục + mạng chậm, đổi vai trò khi popover mở, nhiều cửa sổ; ghi charter ở P6 (không viết thành case chi tiết) |
| Accessibility (a11y) | ✅ (nhẹ) | Popover: phím tắt / focus / Esc (GA-11, nhóm B đo quan sát); tối đa ~6 case nhóm B |
| Perf-smoke | ✅ (nhẹ) | Số nhóm lớn (~60 nhóm cho 1 từ khoá: seed **GP01…GP60**, từ khoá `Perf`, §3.5 D / T46 — bổ sung 18/12 cho [TNCH_221]) + gõ nhanh; **không đặt ngưỡng** (Q-15). Tối đa ~3 case nhóm B |
| **Security-test** | ✅ (**hard gate**) | Rò rỉ phạm vi xem theo vai trò (Admin / nhân sự / nhân sự không phân công / mất quyền xem), workspace khác, kiểm lại quyền lúc mở, **mở hội thoại không tạo / đổi phân công**, cả qua API tìm kiếm / mở hội thoại bằng token nhân sự (mô tả bằng lời, **không viết payload**). Phân bổ: P2 (UI nhân sự) + P3 (Admin, API, workspace khác) |

**Chiến lược thiết kế (cho writer):** (1) decision table **vai trò × phân công × quyền xem × trạng thái nhóm** (BR-03/04) mỗi ô ≥ 1 case; (2) mỗi AC → case trên **seed cụ thể §3** (không dựng dữ liệu mới); (3) biên: 1 ký tự / 2 ký tự, đúng 20 / > 20 ký tự, đúng 10 / 11 dòng, đúng 5 / 6 nguồn; (4) **cặp đối chứng** cho mọi quy tắc lọc (có nhóm "control" cùng từ khoá để chứng minh chỉ nhóm bị loại mới biến mất — xem G16, G22); (5) security: luôn kiểm **kết quả + tổng số + hành vi mở**; (6) không độn case.

## 3. Môi trường + dữ liệu
- **Env:** web CRM Zalo Chat `*.gopany.test` (không có `projectConfig.qa.environments`; brief §1). Run chính: môi trường test của team (không dùng env của khách). Local không áp dụng.
- **Automation:** chưa cấu hình → Phase 4/5 bỏ qua; bước E2E / a11y thiết kế để sau chuyển Playwright; security API mô tả bằng lời (qa-api-test chỉ để thiết kế, không REST-assured/Karate). Evidence khi execute: ảnh chụp mục Liên hệ (từ khoá + người tìm + workspace), ảnh popover, ảnh trạng thái sau click.
- **Cách dựng dữ liệu (GA-13 đề xuất, CHƯA được Hồng duyệt tính tới 18/12 — vẫn là cách chuẩn bị môi trường, nhưng case không lấy GA-13 làm căn cứ Expected, §5.2):** dữ liệu thành viên nhóm theo **từng nguồn**, nhóm giải tán, nguồn đã rời, người khớp đã rời, thời điểm tin nhắn cố định, ngắt kết nối TK — **Dev / seeder** dựng trước khi chạy (QA không dựng qua UI Zalo thật vì không điều khiển được tên theo nguồn và thời điểm tin). Mỗi case ghi `Seed: <mã>` ở Pre-condition; case có **trạng thái động** (rời nhóm, đổi tên, gỡ phân công, đổi vai trò, ngắt kết nối) **tự dựng + tự khôi phục** (brief §8).
- **Tenant / workspace:** `multi-tenant-isolation` không tính flag (intake), nhưng Admin giới hạn "workspace đang thao tác" (`ZTN:39`, `:76-77`) → có **WS-KHAC** (§3.2) để kiểm không lọt dữ liệu workspace khác (P3, trace BR-03/BR-04). Mọi dữ liệu là **giả** (tên người, SĐT dạng 0900000xxx), không dùng dữ liệu khách Mingi.
- **Thời điểm tin nhắn:** ký hiệu `D-1 HH:MM` = hôm trước ngày chạy; chỉ **thứ tự** quan trọng. Seeder gán đúng giây `:00`. Hai dòng "cùng thời điểm" = **trùng tới giây** (seeder gán cùng timestamp).

### 3.1 Người dùng
| Mã | Vai | Ghi chú / dùng cho |
|---|---|---|
| **ADM1** | Admin WS-TNCH (cả WS-KHAC) | **Có phụ trách** các hội thoại ghi "ADM1" ở §3.5. Dùng cho AC-36…45 |
| **ADM2** | Admin WS-TNCH, **không phụ trách hội thoại nào** | AC-44; đối chứng ưu tiên Admin |
| **ADM-T** | Admin tạm, không phụ trách gì | AC-42: **đổi Admin → nhân sự** giữa chừng, rồi **khôi phục** Admin sau case |
| **OWN1** | Owner WS-TNCH | **GA-01:** coi như Admin; case chéo Admin ↔ Owner |
| **NS1** | Nhân sự **được phân công** (nhân sự chính) | Được chia sẻ **ZA-01…ZA-08** (quyền xem); phụ trách các hội thoại ghi "NS1" |
| **NS2** | Nhân sự **không được phân công** hội thoại nào, **có quyền phân công** hội thoại | AC-09 vế quyền phân công |
| **NS3** | Nhân sự không được phân công, **có quyền "Hiển thị cuộc hội thoại chưa gắn nhân sự"** | AC-09 vế quyền xem hội thoại chưa gán; case chéo G017:274 |
| **NS4** | Nhân sự **được phân công nhưng đã mất quyền xem** (không còn được chia sẻ ZA-04) | AC-09[2]; hội thoại G21 |
| **NS5** | Nhân sự **"người khác phụ trách"** | Phụ trách các hội thoại ghi "NS5"; không phải người tìm trừ khi ghi rõ |

Quy ước: **mỗi hội thoại seed chỉ có 1 người phụ trách** (GA-14 chưa duyệt → chỉ là ràng buộc dựng seed; vế nhiều người phụ trách `Chờ Q-19`). Mọi tài khoản tìm kiếm dùng cùng 1 workspace WS-TNCH trừ khi ghi WS-KHAC.

### 3.2 Workspace khác (WS-KHAC)
`WS-KHAC`: ADM1 cũng là Admin. TK Zalo liên kết duy nhất **ZA-X1 "Ngoại Vi Zalo"** (0911111111). Nhóm **GK1 "Nhóm TNCH-K1"** (ZA-X1, chưa phân công, T = D-1 09:00) có thành viên **"Nguyễn Kiều Oanh"** (trùng tên với G01 để kiểm không lọt). Kỳ vọng: ADM1 ở WS-TNCH tìm `Kiều Oanh` chỉ thấy G01; chuyển sang WS-KHAC chỉ thấy GK1.

### 3.3 Tài khoản Zalo liên kết WS-TNCH (thứ tự liên kết cố định ZA-01 → ZA-08)
| Mã | Tên TK (nguồn) | Ký tự | SĐT | Trạng thái | Dùng cho |
|---|---|---|---|---|---|
| ZA-01 | Trần Gia Linh Mai Vy Anh | 24 | 0900000001 | Hoạt động | Nguồn mặc định; tên > 20 (hiện `Trần Gia Linh Mai Vy…`, đúng ảnh Z06); phần ẩn `Anh` |
| ZA-02 | Nguyễn Hoàng Thu Hà | 19 | 0900000002 | **Ngắt kết nối** | Đứng **trước** TK hoạt động (AC-16) |
| ZA-03 | Phạm Nguyễn Gia Huy | 19 | 0900000003 | Hoạt động | Tên **chính nguồn** trùng từ khoá `Gia Huy` (AC-05) |
| ZA-04 | Lê Nguyễn Bảo Trâm | 18 | 0900000004 | Hoạt động | |
| ZA-05 | Võ Hoàng Lê Hải Nam | 19 | 0900000005 | Hoạt động | |
| ZA-06 | Đặng Quốc Khánh Hưng Thịnh | 26 | 0900000006 | **Ngắt kết nối** | Vị trí thứ 6 (sau dòng 5, AC-32); hiện `Đặng Quốc Khánh Hưng…`; phần ẩn ` Thịnh` |
| ZA-07 | Hồ Minh Thư Anh Khoa | **đúng 20** | **chưa có SĐT** | Hoạt động | AC-33; **TK bật/tắt kết nối trong case** (AC-18, 21): ngắt rồi **nối lại** sau case |
| ZA-08 | Kho 2468 Miền Nam | 17 | 0924681357 | Hoạt động | AC-33 (tên **và** SĐT cùng chứa `2468`); AC-35 (dãy sau số 0 đầu `924681357`) |

SĐT lưu **bắt đầu bằng 0, các chữ số liền nhau, không khoảng trắng** (GA-05; ảnh Z06 dạng `+84 000 000 001` chỉ minh hoạ bố cục, Q-08). Ảnh Z06 (5 dòng, 3 xanh + 2 đỏ, scrollbar) khớp BR-12 / BR-18; ảnh không có nút đóng (cách đóng popover: GA-11).

**Quy tắc thành viên của TK nguồn (bổ sung 18/12, Q-22):** TK ZA-nn là thành viên của nhóm Zalo Gxx **khi và chỉ khi** seed có hội thoại `Gxx@ZA-nn` (trừ G10: ZA-01 đã rời). Nhìn từ **nguồn khác** cùng nhóm, TK đó hiển thị **tên Zalo gốc** ở cột "Tên TK" trên (không ai đặt gợi nhớ cho TK nguồn). Theo đúng chữ BR-03 (`ZTN:76` chỉ loại "chính tài khoản nguồn"), TK nguồn **là người được tìm** khi nhìn từ nguồn khác → từ khoá trùng tên TK nguồn sẽ ra dòng của các nhóm nhiều nguồn (bảng §3.6 T3b, T8a, T42). Cách hiểu này **chưa được BA xác nhận: Q-22(a)**.

**TK đã huỷ liên kết (bổ sung 18/12, BR-03 vế "tài khoản Zalo liên kết trong workspace"):** **ZA-X9 "Phùng Bá Lực"** (0900000009) từng liên kết WS-TNCH sau ZA-08, NS1 được chia sẻ; có hội thoại nhóm **GX9@ZA-X9 "Nhóm TNCH-X9"** (NS1 · D-1 14:45), thành viên **"Tôn Nữ Bích Ly"**. **Trước khi chạy:** ZA-X9 đã **Ngắt kết nối rồi Xoá** khỏi danh sách tài khoản liên kết (`G001:141` BR04, `G001:155`; planner hiểu "huỷ liên kết" = Xoá). Lúc chạy WS-TNCH chỉ còn ZA-01…ZA-08 → mọi bảng / popover / thứ tự liên kết ở trên **không đổi**. Đối chứng: G115 (§3.5 D). Dựng bằng seeder; nếu QA tự dựng thì cần QR TK thật (thiếu → case NA môi trường). Case: [TNCH_183] (ADM1), [TNCH_184] (NS1). Cách hiểu "huỷ liên kết = Xoá" chưa BA xác nhận: **Q-36** (không chặn).

### 3.4 Liên hệ cá nhân (phục vụ "Liên hệ cá nhân trước nhóm", đếm tổng)
| Mã | Liên hệ (TK nguồn : phụ trách) | Từ khoá |
|---|---|---|
| PC-T01…12 | 12 liên hệ **ZA-01 : NS1**: Nguyễn Thị Thơm · Trần Hồng Thơm · Lê Kim Thơm · Phạm Bích Thơm · Vũ Diễm Thơm · Đặng Thu Thơm · Bùi Lan Thơm · Đỗ Ngọc Thơm · Hồ Thúy Thơm · Lý Hà Thơm · Ngô Minh Thơm · Mai Thanh Thơm | `Thơm` (AC-13[1]) |
| PC-Q01…07 | 7 liên hệ **ZA-01 : NS1**: Âu Quyên Diệu · Bạch Quyên Diệu · Cù Quyên Diệu · Diệp Quyên Diệu · Giang Quyên Diệu · Ung Quyên Diệu · Yên Quyên Diệu | `Quyên` (AC-13[2]), `Diệu` (AC-14) |
| PC-D01, PC-D02 | **Đinh Thanh Dung** trên **ZA-01** và trên **ZA-03** (cùng người, 2 dòng theo TK), SĐT liên hệ **0987000111**; phụ trách NS1 | `Thanh Dung` (AC-23) |
| PC-M01 | Lăng Mộng Điệp (ZA-01 : **NS1**) | `Mộng Điệp` |
| PC-M02 | Sử Mộng Điệp (ZA-03 : **NS5**) | `Mộng Điệp` (Admin thấy cả hai; NS1 chỉ PC-M01) |
| PC-V01 | Phó Văn Tài (ZA-01 : NS1), SĐT **0933445566** | `Văn Tài`, tra SĐT (OOS-02) |

Thứ tự giữa các liên hệ cá nhân giữ **hành vi hiện tại** (không thuộc phạm vi Z06) → Expected chỉ khẳng định "liên hệ cá nhân đứng trước nhóm" + số lượng; thứ tự riêng của cá nhân ghi nhận quan sát (không bịa).

### 3.5 Nhóm Zalo, hội thoại nhóm, thành viên, phân công, tin mới nhất
Ký hiệu: `Gnn@ZA-mm (phụ trách · tin mới nhất)`; "—" = chưa phân công; "không tin" = chưa có tin nhắn. Tên hội thoại mặc định **`Nhóm TNCH-nn`** (không chứa từ khoá nào). **Zone từ khoá** (xem §3.8). Tên thành viên là **tên đang hiển thị trên nguồn đó** (gợi nhớ nếu có, không thì tên Zalo gốc).

**A. Nhân sự NS1 — chuẩn hoá, tên, điều kiện nhóm (P1, P2)**
| Mã | Hội thoại | Thành viên khớp (hiển thị) | Ghi chú / dùng cho |
|---|---|---|---|
| G01 | G01@ZA-01 (NS1 · 09:00) | **Nguyễn Kiều Oanh** | AC-01, 02, 26 (không có liên hệ cá nhân; tên nhóm không khớp). `GK1` ở WS-KHAC cùng tên |
| G02 | G02@ZA-01 (NS1 · 09:10) | **Lê Thanh Trúc** | AC-25 |
| G03 | G03@ZA-03 (NS1 · 09:20) | **Phan Trúc Mai** | AC-25 |
| G04 | G04@ZA-01 (**NS5** · 09:30) | **Tô Trúc Linh** | AC-25: ngoài phạm vi NS1; Admin thấy. **ZA-01 là trưởng nhóm (key) của nhóm Zalo G04** (bổ sung 18/12, [TNCH_060] BR-16: trưởng nhóm Zalo ≠ Admin workspace; thuộc tính không đổi kết quả tìm nào) |
| G05 | G05@ZA-01 (NS1 · 09:40) + G05@ZA-03 (NS1 · 09:35), **cùng nhóm Zalo** | ZA-01: **Cục Cưng Sóc** · ZA-03: **Bạn Gấu Mật** (cùng 1 người, khác tên theo nguồn) | AC-03 |
| G06 | G06@ZA-01 (NS1 · 09:50) + G06@ZA-03 (NS1 · 09:45), cùng nhóm Zalo | ZA-01: **Chị Nhi Thu Ngân** (tên gợi nhớ) · ZA-03: **Lạc Tuyết Nhi** (tên Zalo gốc, chưa gợi nhớ) | AC-34; dựng bằng seeder theo GA-13 (**chưa duyệt** → case AC-34 hiện `Chờ Q-17`); E2E đặt gợi nhớ qua UI `Chờ Q-17` |
| G07 | G07@ZA-01 (NS1 · 10:00) | gợi nhớ **Chị Bếp Trưởng** (tên Zalo gốc **Lương Thảo Vy**) | OOS-01 / BR-02: tìm `Thảo Vy` → không ra |
| G08 | G08@ZA-01 (NS1 · 10:10) | **Phí Diễm Quỳnh** — chưa kết bạn, chưa nhắn, **không có hội thoại cá nhân** | AC-04 |
| G09 | G09@ZA-01 (NS1 · 10:20) — **nhóm đã giải tán** | Hầu Đại Lộc | AC-05, 43 |
| G10 | G10@ZA-01 (NS1 · 10:30) — **nguồn ZA-01 đã rời nhóm** | Kha Minh Triết | AC-05, 43 |
| G11 | **Nhóm Zalo chưa có hội thoại trên Gopany** (không có G11@ZA-*) | Dư Phúc Hậu | AC-05, 43 |
| G13 | G13@ZA-01 (NS1 · 10:40) — **người khớp đã rời nhóm** | Lăng Quốc Đạt | AC-43 |
| G12 | G12@ZA-03 (NS1 · 10:50) — mọi nhóm của ZA-03 có thành viên **Phạm Nguyễn Gia Huy** (chính nguồn) | Phạm Nguyễn Gia Huy (= ZA-03) | AC-05: từ khoá `Gia Huy` → **không dòng nào** |
| **G16** | G16@ZA-01 (NS1 · 11:00) — **control** hoạt động, đủ điều kiện | **Hầu Đại Lộc · Kha Minh Triết · Dư Phúc Hậu · Lăng Quốc Đạt** (4 người, đều còn trong nhóm) | AC-05, 43: mỗi từ khoá chỉ ra **G16**, chứng minh G09/G10/G11/G13 bị loại |
| G14 | G14@ZA-01 (NS1 · 11:10) | **Âu Thế Cường** (người khớp duy nhất) | AC-06: **tự dựng** "rời nhóm" rồi tìm lại; khôi phục |
| G17 | G17@ZA-01 (NS1 · 11:20) | tên cũ **Hứa Bội Lam** → tên mới **Hứa Bội Khuê** | AC-07: **tự dựng** đổi tên rồi tìm lại; khôi phục |
| G18 | G18@ZA-01 (**NS1** · 11:30) + G18@ZA-04 (**NS5** · 11:40), cùng nhóm Zalo | **Dương Tố Như** trên cả hai nguồn | AC-08 (NS1 chỉ thấy chip ZA-01) |
| G22 | G22@ZA-01 (NS1 · 10:30) | **Tiêu Hải Đăng** | AC-09: nhóm **control** của NS1 |
| G23 | G23@ZA-01 (NS1 · 12:00, tên hội thoại **"Nhóm TNCH-23 Gốc"**) + G23@ZA-02 (NS1 · 11:50, tên **"Nhóm TNCH-23 Cũ"**) + G23@ZA-04 (NS1 · 11:55, "Nhóm TNCH-23 Cũ"), cùng nhóm Zalo | **Châu Bảo Thy** trên cả 3 | AC-10, 16: 1 dòng, tên/ảnh lấy từ **ZA-01** (nguồn đứng đầu), chip ZA-01 + ZA-02, `+1`; ZA-02 ngắt kết nối nằm trước ZA-04 hoạt động |
| G85A, G85B | G85A@ZA-01 (NS1 · 12:10) và G85B@ZA-03 (NS1 · 12:15) — **cùng tên "Nhóm TNCH-85", cùng ảnh**, khác nhóm Zalo (cách "chưa xác nhận cùng nhóm": **Q-05**) | **Ninh Quế Chi** | AC-11 `Chờ Q-05` (cách dựng) |
| G86 | G86@ZA-01 (NS1 · 12:20) + G86@ZA-03 (NS1 · 12:25), **cùng nhóm Zalo** | ZA-01: **Sầm Văn Cát** · ZA-03: **Sầm Cát Tường** (hai tên khác nhau cùng chứa `Sầm`) | AC-12 |

**B. Nhân sự NS1 — hiển thị, số lượng, mở hội thoại (P4, P5, P6)**
| Mã | Hội thoại | Thành viên khớp | Ghi chú / dùng cho |
|---|---|---|---|
| G90 | G90@ZA-01 (NS1 · 12:30) | Bành Hồng Thơm | AC-13[1]: 12 cá nhân + 3 nhóm |
| G91 | G91@ZA-03 (NS1 · 12:35) | Cổ Thu Thơm | |
| G92 | G92@ZA-04 (NS1 · 12:40) | Dư Ngọc Thơm | |
| GQ1…GQ3 | GQ1…3@ZA-01 (NS1 · 12:41 / 12:42 / 12:43) | **Bành / Cao / Dương Quyên Diệu** (3 người khác nhau) | `Quyên` và `Diệu` đều khớp |
| GQ4, GQ5 | GQ4, GQ5@ZA-01 (NS1 · 12:44 / 12:45) | **Ca Ngọc Quyên · Đới Mai Quyên** | chỉ `Quyên` |
| G95 | G95@**ZA-01, ZA-02, ZA-03, ZA-04, ZA-05** (NS1 · 10:00), cùng nhóm Zalo, 5 nguồn | **Quách Thục Đan** (cả 5 nguồn) | AC-17[1]: popover đúng 5 dòng, không scrollbar; chip ZA-01, ZA-02, `+3` |
| **G96** | G96@**ZA-01…ZA-08** (NS1 · 11:00), cùng nhóm Zalo, **8 nguồn** | **Quách Thục Đan** (cả 8 nguồn) | AC-17[2], 29-33, 35: popover > 5 dòng, cuộn; chip ZA-01, ZA-02, `+6`. Cặp G95/G96 cùng `Thục Đan` |
| G80 | G80@ZA-07 (NS1 · 13:00) — **1 nguồn** | **Xa Bội Linh** | AC-18 (bật/tắt kết nối ZA-07 trong case) |
| G81 | G81@ZA-02 (NS1 · 13:05) + G81@ZA-03 (NS1 · 13:10), cùng nhóm Zalo | **Lý Thái Hà** (cả hai) | AC-19: 2 chip ZA-02 + ZA-03, không `+N` (màu chip không khẳng định — Q-30; trạng thái kết nối kiểm ở chấm popover) |
| G82 | G82@ZA-02 (NS1 · 13:15) + G82@ZA-06 (NS1 · 13:20), cùng nhóm Zalo; **cả 2 ngắt kết nối** | **Giáp Phương Thảo** | AC-20; BR-05 (ngắt kết nối vẫn xét) |
| G83 | G83@ZA-03 (NS1 · 13:25) + G83@ZA-07 (NS1 · 13:30), cùng nhóm Zalo; cả 2 hoạt động lúc đầu | **Khúc Gia Hân** | AC-21: ngắt ZA-07 khi popover đang mở |
| G98 | G98@ZA-03 (NS1 · 13:35) + G98@ZA-06 (NS1 · 13:40), cùng nhóm Zalo (ZA-06 ngắt kết nối) | **Lương Trà Lộc** | AC-30: SĐT trong popover; ZA-01 (ngoài dòng nhóm) cũng chứa đoạn số |
| G99 | G99@ZA-01 (NS1 · 13:45) | **Tăng Nhã Phương** | AC-22[1] gỡ phân công (tự dựng + khôi phục) |
| G100 | G100@ZA-07 (NS1 · 13:50) | **Tăng Nhã Phương** | AC-22[2] mất quyền xem (thu hồi chia sẻ ZA-07 của NS1; khôi phục) |
| G97 | G97@ZA-01 (NS1 · 13:55) tên hội thoại **"Nhóm Gấm Thêu"**; tin mới nhất nội dung **"Gấm ơi gửi báo giá nhé"** | **Lều Mỹ Gấm** | AC-27: khớp cả Liên hệ (thành viên), Hội thoại (tên), Tin nhắn (nội dung) |
| G101 | G101@ZA-01 (NS1 · 14:00) | **Đồng Đức Thọ** | BR-01: `DONG  DUC` (không dấu, hoa, khoảng trắng thừa) |
| G102 | G102@ZA-01 (NS1 · 14:05) | **Phó Văn Tài** (SĐT thành viên 0933445566) | OOS-02: tìm `0933445566` **không** thêm dòng nhóm |
| G103 | G103@ZA-01 (NS1 · 14:10) | **Tiệm Vàng 88** | GA-09: từ khoá 2–8 chữ số vẫn tìm tên thành viên (`88`) |
| G104 | G104@ZA-01 (NS1 · 14:15) | **Dương Thị Thanh Tâm.** (**đúng 20 ký tự**, gồm khoảng trắng và dấu chấm) | AC-15 / BR-10: hiển thị đủ |
| G105 | G105@ZA-01 (NS1 · 14:20) | **Nguyễn Văn Quốc Thịnh Phát** (26 ký tự) | AC-15: hiện `Nguyễn Văn Quốc Thịn…` (20 ký tự + `…`); tìm bằng `Thịnh Phát` (sau ký tự 20) vẫn ra |
| G46 | G46@ZA-01 (NS1 · 14:00) | **Tôn Mộng Điệp** | AC-24 (và nằm trong bộ Admin dưới) |
| G49 | G49@**ZA-03** (NS1 · 17:00) | **Tôn Mộng Điệp** | AC-24: nguồn đầu ZA-03 **mới hơn** nhưng xếp **sau** G46 (nguồn đầu ZA-01) |

**C. Admin / người khác — AC-36…AC-45 (P3, P4)**
| Mã | Hội thoại | Thành viên khớp | Ghi chú / dùng cho |
|---|---|---|---|
| G19 | G19@ZA-03 (**—** · 10:00), **tên hội thoại "Nhóm Hải Đăng Club"** | Tiêu Hải Đăng | AC-36[1] chưa phân công; AC-09 / case chéo G017:274 (NS3 thấy ở **Hội thoại**, không ở **Liên hệ**) |
| G20 | G20@ZA-03 (**NS5** · 10:10) | Tiêu Hải Đăng | AC-36[2], AC-09[1] |
| G21 | G21@ZA-04 (**NS4** · 10:20) | Tiêu Hải Đăng | AC-09[2] (NS4 mất quyền xem) |
| G24 | G24@ZA-01 (**ADM1** · 08:00, tên "Nhóm TNCH-24 D"), G24@ZA-03 (**ADM1** · 08:10, "Nhóm TNCH-24 A"), G24@ZA-04 (**NS5** · 08:20, "Nhóm TNCH-24 B"), G24@ZA-05 (**—** · 08:30, "Nhóm TNCH-24 C"), cùng nhóm Zalo | ZA-03/04/05: **Lăng Gia Khiêm** · ZA-01 (D): **Khiêm Buôn Sỉ** (không chứa `Gia Khiêm`) | AC-37: A=ZA-03, B=ZA-04, C=ZA-05, **D=ZA-01 không khớp**; dòng tên "Nhóm TNCH-24 A" |
| G25 | G25@ZA-03 (**ADM1** · 11:00) + G25@ZA-04 (**NS5** · 12:00), cùng nhóm Zalo | **Mạc Thùy Thương** | AC-39: dòng gộp **thuộc phần Admin** (A=ZA-03 phụ trách ADM1); thời điểm = **12:00** (nguồn B) |
| G28 | G28@ZA-05 (**ADM1** · 11:30) | Mạc Thùy Thương | AC-39: dòng Admin phụ trách khác để so (11:30 < 12:00 của G25) |
| G26 | G26@ZA-01 (NS5 · **13:00**) | Mạc Thùy Thương | AC-39: dòng ngoài ưu tiên, tin **mới hơn** cả G25 |
| G27 | G27@ZA-01 (NS5 · 11:30) | Mạc Thùy Thương | |
| G29 | G29@ZA-03 (**NS5** · 14:00) khớp tên; G29@ZA-04 (**ADM1** · **15:00**) nguồn B, tên **không khớp**, cùng nhóm Zalo | ZA-03: **Ông Vĩnh Khang** · ZA-04: **Khang Béo** | AC-40 (tên theo nguồn → [TNCH_104] `Chờ Q-17`; cách dựng thay thế không cần tên theo nguồn: G110, §3.5 D) |
| G30 | G30@ZA-01 (NS5 · 14:30) | Ông Vĩnh Khang | AC-40: đứng giữa 14:00 và 15:00 để phát hiện dùng sai thời điểm |
| G31 | G31@ZA-05 (**ADM1** · 09:00) | Ông Vĩnh Khang | AC-40: dòng ưu tiên Admin |
| G40…G43 | G40…G43@ZA-01 (**ADM1** · 08:00 / 09:00 / 10:00 / 11:00) | **Tôn Mộng Điệp** | AC-38: **4 dòng Admin phụ trách** |
| G44 | G44@ZA-01 (— · 12:00) | Tôn Mộng Điệp | AC-38: 8 dòng còn lại gồm G44, G45, G46, G47, G48, G49, G50, G51 (G46 và G49 mô tả ở bảng B: NS1 phụ trách) |
| G45 | G45@ZA-03 (NS5 · 13:00) | | |
| G47 | G47@ZA-04 (— · 15:00) | | |
| G48 | G48@ZA-03 (NS5 · 16:00) | | |
| G50 | G50@ZA-05 (— · 18:00) | | |
| G51 | G51@ZA-04 (NS5 · **19:00**) | | tin **mới nhất** toàn bộ, không do Admin phụ trách |
| G60 | G60@ZA-01 (NS5 · **10:00:00**) | **Nghiêm Phụng Hà** | AC-44: hai dòng cùng thời điểm, cùng nguồn đầu |
| G66 | G66@ZA-01 (NS5 · **10:00:00**) | Nghiêm Phụng Hà | AC-44: tie → thứ tự hội thoại hiện tại (**ghi lại thứ tự thấy trên danh sách ở bước chuẩn bị**, GA-08) |
| G61 | G61@ZA-03 (— · **10:00:00**) | Nghiêm Phụng Hà | cùng thời điểm, nguồn đầu **sau** G60/G66 |
| G64 | G64@ZA-04 (NS5 · 12:00) | Nghiêm Phụng Hà | mới nhất |
| G65 | G65@ZA-05 (— · 09:00) | Nghiêm Phụng Hà | cũ nhất có tin |
| G63 | G63@ZA-01 (— · **không tin**) | Nghiêm Phụng Hà | chưa có tin: nguồn đầu ZA-01 |
| G62 | G62@ZA-03 (NS5 · **không tin**) | Nghiêm Phụng Hà | chưa có tin: nguồn đầu ZA-03 → sau G63 |
| G70 | G70@ZA-01 (**ADM1** · 09:00) | **Triệu Kỳ Duyên** | AC-41 (gỡ phân công, tự dựng + khôi phục) |
| G71 | G71@ZA-01 (NS5 · 15:00) | Triệu Kỳ Duyên | |
| G72 | G72@ZA-01 (NS5 · 16:00) | Triệu Kỳ Duyên | AC-42 (ADM-T đổi vai) |
| G73 | G73@ZA-02 (**NS5** · 08:00, **ngắt kết nối**) + G73@ZA-03 (— · 08:05), cùng nhóm Zalo | **Bạch Nhật Hạ** | AC-45: nguồn ngắt kết nối không phân công; chip ZA-02, ZA-03 |

**D. Seed bổ sung 18/12 (sau Phase 3 / review) — case viết 18/12 theo quyết định Hồng: [TNCH_181]–[TNCH_184], [TNCH_224]; perf [TNCH_221]** (đã tự tính lại bằng script: thêm bộ D **không làm lệch** kết quả của mọi từ khoá đang dùng ở §3.6–3.8 và mục Quy ước dữ liệu file case, với NS1 / NS2 / NS3 / NS4 / ADM1 / ADM2, cả cách khớp đầu từ lẫn khớp mọi vị trí)
| Mã | Hội thoại | Thành viên khớp | Ghi chú / dùng cho |
|---|---|---|---|
| G110 | G110@**ZA-04** (**NS5** · 14:00) + G110@**ZA-08** (**ADM1** · **15:00**), cùng nhóm Zalo, tên "Nhóm TNCH-110" | Không có thành viên thường nào chứa `Miền Nam`. Người khớp duy nhất là **TK ZA-08 "Kho 2468 Miền Nam"**: trên ZA-04 là thành viên khác nguồn (khớp); trên ZA-08 là **chính nguồn** (bị loại, BR-03) | **AC-40 không cần tên khác theo nguồn**: nguồn A = ZA-04 (khớp, không phân công Admin), nguồn B = ZA-08 (không khớp vì người khớp là chính nó, phân công ADM1, tin mới hơn). **Phụ thuộc Q-22(a)** (TK liên kết cùng workspace có là "người được tìm"): BA trả lời "có" → AC-40 khẳng định được trên G110 (thay [TNCH_104] đang `Chờ Q-17`); trả lời "không" → G110 không ra dòng, AC-40 quay về Q-17. Case: **[TNCH_181]** (`Chờ Q-22` vế G110 / G96) |
| G111 | G111@ZA-05 (NS5 · **14:30**) | **Thạch Miền Nam** | AC-40: dòng "còn lại" nằm giữa 14:00 (A) và 15:00 (B) để phát hiện dùng sai thời điểm |
| G112 | G112@ZA-05 (**ADM1** · 09:00) | **Thạch Miền Nam** | AC-40: dòng ưu tiên Admin (đối chứng) |
| G113 | G113@ZA-01 (NS1 · 14:25) | **Vi Ngọc Hân** và **Mẫn Ngọc Hân** (2 người khác tên, cùng nhóm) | **GA-04** vế "N thành viên khác tên cùng khớp → N dòng riêng" (nhóm A, Trace BR-06 · GA-04). Case: **[TNCH_182]** |
| G114 | G114@ZA-01 (NS1 · 14:35) | **Từ Bảo Ngân** — **2 người khác nhau trùng tên đầy đủ** trong cùng nhóm | GA-04 vế "trùng tên đầy đủ → gộp theo tên" (1 case nhóm B). Case: **[TNCH_224]** (ĐO & GHI) |
| G115 | G115@ZA-01 (NS1 · 14:40) | **Tôn Nữ Bích Ly** | Đối chứng cho **GX9@ZA-X9** (TK đã xoá liên kết, §3.3): cùng từ khoá chỉ ra G115. Case: **[TNCH_183]** (ADM1), **[TNCH_184]** (NS1) |
| GP01…GP60 | GP01…GP30@ZA-01 (**NS1**), GP31…GP60@ZA-05 (**—** chưa phân công); tin D-1 lúc 07:01, 07:02, … 08:00 (GPnn = 07:00 + nn phút); tên hội thoại "Nhóm TNCH-P01"…"Nhóm TNCH-P60" | **Vạn Perf 01** … **Vạn Perf 60** (mỗi nhóm 1 người, số 2 chữ số theo mã) | **Perf-smoke [TNCH_221]** (~60 nhóm cho 1 từ khoá): ADM1 `Perf` → 60 dòng; NS1 `Perf` → 30 dòng. Seeder dựng hàng loạt; không dùng cho case chức năng. Case: **[TNCH_221]** |

**Phạm vi mà từng người tìm thấy (tóm tắt, để writer rà nhanh):** NS1 thấy nhóm ghi "NS1" + hội thoại tương ứng; NS2, NS3 **không thấy nhóm nào** ở Liên hệ; NS4 không thấy G21; Admin (ADM1, ADM2, OWN1, ADM-T) thấy **mọi** hội thoại nhóm của ZA-01…ZA-08 không cần phân công (trừ khi bị loại do điều kiện nhóm: G09, G10, G11, G13). Không ai thấy GX9 (ZA-X9 đã xoá liên kết).

### 3.6 Bảng kết quả kỳ vọng — từ khoá chính (Liên hệ; Hội thoại / Tin nhắn giữ hành vi hiện tại, chỉ kiểm khi AC nói)
> Mỗi dòng nhóm gồm: ảnh nhóm + **tên nhóm** + `Thành viên: {tên}` + chip (thứ tự liên kết, tối đa 2, `+N`). Thứ tự nhóm: **nhân sự** = theo nguồn đầu (ZA nhỏ trước), cùng nguồn đầu → thứ tự hội thoại hiện tại (GA-08); **Admin** = nhóm Admin phụ trách trước, mỗi phần mới nhất trước; chưa có tin xếp sau. Liên hệ cá nhân luôn đứng trước nhóm. Tổng Liên hệ = cá nhân + nhóm sau gộp (BR-08; vị trí hiển thị tổng theo G017 hiện hành, Q-20).

| # | Từ khoá gõ | Người tìm | Kỳ vọng mục Liên hệ | AC / BR |
|---|---|---|---|---|
| T1 | `  KIEU    OANH  ` (hoa, không dấu, khoảng trắng đầu/cuối/giữa) và `Kiều Oanh` | NS1 | 1 nhóm: **Nhóm TNCH-01**, `Thành viên: Nguyễn Kiều Oanh`, chip ZA-01. Hai cách gõ cho **cùng kết quả**. Không có liên hệ cá nhân | AC-01, 26; BR-01 |
| T2 | `K` (1 ký tự, sau trim) | NS1 | **Không** hiện kết quả tìm kiếm (gợi ý mờ G017 E01 vẫn có, GA-12) | AC-02[1]; GA-12 |
| T3 | `Ki` (2 ký tự, khớp một phần; gõ thêm `i` sau `K` của T2) — **thay `Oa` từ 18/12** | NS1 | **1 cá nhân "Lê Kim Thơm"** (PC-T03) rồi **1 nhóm Nhóm TNCH-01**, nhãn tên **đầy đủ** `Nguyễn Kiều Oanh`, chip ZA-01. Kết quả **như nhau** dù khớp đầu từ hay mọi vị trí (Q-18 không ảnh hưởng); không tên TK nguồn nào chứa `ki` | AC-02[2]; BR-01 ([TNCH_004]) |
| T3b | `Oa` (**không dùng cho AC-02** từ 18/12) | NS1 | Tự tính từ seed. **Khớp đầu từ:** chỉ Nhóm TNCH-01 (`Nguyễn Kiều Oanh`, ZA-01). **Khớp mọi vị trí (Q-18) + TK nguồn là người được tìm (Q-22(a)):** 10 dòng — Nhóm TNCH-01 · Nhóm TNCH-23 Gốc (`Nguyễn Hoàng Thu Hà`, chip ZA-01, ZA-04) · Nhóm TNCH-95 ×2 (`Nguyễn Hoàng Thu Hà` chip ZA-01, ZA-03 `+2`; `Võ Hoàng Lê Hải Nam` chip ZA-01, ZA-02 `+2`) · Nhóm TNCH-96 ×3 (`Nguyễn Hoàng Thu Hà` ZA-01, ZA-03 `+5`; `Võ Hoàng Lê Hải Nam` ZA-01, ZA-02 `+5`; `Hồ Minh Thư Anh Khoa` ZA-01, ZA-02 `+5`) · Nhóm TNCH-81 (`Nguyễn Hoàng Thu Hà`, ZA-03) · Nhóm TNCH-83 (`Hồ Minh Thư Anh Khoa`, ZA-03) · Nhóm TNCH-82 (`Nguyễn Hoàng Thu Hà`, ZA-06) — do chuỗi `oa` nằm giữa từ "Hoàng" (ZA-02, ZA-05) / "Khoa" (ZA-07) | BR-01; [TNCH_012] `Chờ Q-18, Q-22` |
| T4 | `Trúc` | NS1 | 2 nhóm: **G02** (`Lê Thanh Trúc`, ZA-01) → **G03** (`Phan Trúc Mai`, ZA-03); **không** G04 | AC-25[1]; BR-04 |
| T4a | `Phan Trúc Mai` | NS1 | 1 nhóm: **G03** | AC-25[2] |
| T4b | `Trúc` | ADM1 / ADM2 | 3 nhóm (không ai phụ trách): **G04** (09:30) → **G03** (09:20) → **G02** (09:10) | AC-36; BR-08 |
| T5 | `Cưng Sóc` | NS1 | 1 nhóm **Nhóm TNCH-05**, `Thành viên: Cục Cưng Sóc`, **chỉ chip ZA-01** | AC-03[1] |
| T5a | `Gấu Mật` | NS1 | **Nhóm TNCH-05**, `Thành viên: Bạn Gấu Mật`, **chỉ chip ZA-03** | AC-03[2] |
| T6 | `Nhi Thu Ngân` | NS1 | **Nhóm TNCH-06**, `Thành viên: Chị Nhi Thu Ngân`, chỉ chip ZA-01 | AC-34[1] |
| T6a | `Tuyết Nhi` | NS1 | **Nhóm TNCH-06**, `Thành viên: Lạc Tuyết Nhi`, chỉ chip ZA-03 | AC-34[2] |
| T6b | `Thảo Vy` | NS1 | **Không** dòng nhóm nào (tên Zalo gốc, đã có gợi nhớ — OOS-01) | OOS-01; BR-02 |
| T6c | `Bếp Trưởng` | NS1 | **Nhóm TNCH-07**, `Thành viên: Chị Bếp Trưởng`, chip ZA-01 | BR-02 |
| T7 | `Diễm Quỳnh` | NS1 | **Nhóm TNCH-08**, nhãn `Phí Diễm Quỳnh`, chip ZA-01 (dù chưa kết bạn / chưa nhắn) | AC-04; BR-03 |
| T8 | `Đại Lộc` / `Minh Triết` / `Phúc Hậu` / `Quốc Đạt` | NS1 và ADM1 | Mỗi từ khoá **đúng 1 nhóm: G16 (Nhóm TNCH-16)**. **Không** G09 (giải tán), G10 (nguồn đã rời), G11 (chưa có hội thoại), G13 (người khớp đã rời) | AC-05, 43; BR-03 |
| T8a | `Gia Huy` | NS1 và ADM1 | **Sửa 18/12 (Q-22) — chọn ghi đúng tập kết quả tự tính từ seed, không đổi tên TK nguồn** (lý do ở §3.8). **Khẳng định được (không phụ thuộc Q):** **không** có dòng **Nhóm TNCH-12** (G12@ZA-03, người khớp duy nhất là chính ZA-03) và **không** dòng nào mang chip **ZA-03** (ZA-03 không bao giờ khớp chính nó). **Danh sách đầy đủ — `Chờ Q-22(a)`** (đúng chữ BR-03: ZA-03 là "người khác" khi nhìn từ nguồn khác; nhãn mọi dòng `Thành viên: Phạm Nguyễn Gia Huy`): **NS1 — 8 dòng**, theo nguồn đầu: ZA-01 {Nhóm TNCH-05, TNCH-06, TNCH-86 (chip ZA-01), TNCH-95 (ZA-01, ZA-02 `+2`), TNCH-96 (ZA-01, ZA-02 `+5`)} (cùng nguồn đầu → thứ tự hội thoại hiện tại, ghi quan sát) → Nhóm TNCH-81 (ZA-02) → Nhóm TNCH-98 (ZA-06) → Nhóm TNCH-83 (ZA-07); không Xem tất cả. **ADM1 — 12 dòng**: phần ADM1 phụ trách **Nhóm TNCH-29** (chip ZA-04, 15:00) → **Nhóm TNCH-24 D** (chip ZA-01, ZA-04 `+1`, 08:30); phần còn lại TNCH-98 (13:40) → TNCH-83 (13:30) → TNCH-81 (13:05) → TNCH-86 (12:20) → **TNCH-25 (chip ZA-04, 12:00 — nguồn ZA-03 do ADM1 phụ trách bị loại, không làm dòng được ưu tiên)** → TNCH-96 (11:00) → TNCH-95 (10:00) → TNCH-06 (09:50) → TNCH-05 (09:40) → TNCH-73 (chip ZA-02, 08:00); xem trước 10 dòng + Xem tất cả 12 | AC-05; BR-03; BR-08 ([TNCH_037], [TNCH_066], [TNCH_195]) |
| T9 | `Thế Cường` | NS1 | Trước rời: **Nhóm TNCH-14**, `Âu Thế Cường`, chip ZA-01. Sau khi Zalo ghi nhận rời và Gopany đã lưu: **không** dòng nhóm | AC-06; BR-05 (`Chờ Q-04` nếu tìm lại cùng từ khoá trong ≤ 30 giây) |
| T10 | `Bội Lam` rồi `Bội Khuê` | NS1 | Trước đổi: `Bội Lam` → Nhóm TNCH-17 (`Hứa Bội Lam`). Sau đổi: `Bội Lam` **không** ra; `Bội Khuê` → Nhóm TNCH-17 nhãn `Hứa Bội Khuê` | AC-07; BR-05 (`Chờ Q-04` phần "tìm lại cùng từ khoá") |
| T11 | `Tố Như` | NS1 | 1 nhóm **G18**, **chỉ chip ZA-01**. ZA-04 (NS5 phụ trách) không tính | AC-08; BR-04 |
| T11a | `Tố Như` | ADM1 | 1 nhóm **G18**, chip **ZA-01 + ZA-04**, không `+N` (cùng nhóm Zalo, cùng tên, gộp; không dòng nào phụ trách bởi ADM1 → phần "còn lại") | AC-37; BR-06 |
| T12 | `Hải Đăng` | NS1 | **G22 duy nhất** (Nhóm TNCH-22, chip ZA-01). **Không** G19 (chưa phân công), G20 (NS5), G21 (NS4) | AC-09; BR-04 |
| T12a | `Hải Đăng` | NS2 | **Không** nhóm nào (dù có quyền phân công) | AC-09[1] |
| T12b | `Hải Đăng` | NS3 | **Không** nhóm nào ở **Liên hệ** (dù có quyền xem hội thoại chưa gán). Mục **Hội thoại** vẫn có **"Nhóm Hải Đăng Club"** (G19) theo G017:274 (hành vi hiện tại, `ZTN:77`) | AC-09[1]; BR-04; BR-19 |
| T12c | `Hải Đăng` | NS4 | **Không** G21 (đã phân công nhưng mất quyền xem) | AC-09[2] |
| T12d | `Hải Đăng` | ADM1 | 4 nhóm theo mới nhất trước (không ai thuộc ADM1): **G22 (10:30) → G21 (10:20) → G20 (10:10) → G19 (10:00)**; mỗi nhóm 1 chip. Click G19 / G20 mở thẳng hội thoại; **không** tự phân công cho Admin | AC-36; BR-08 |
| T13 | `Bảo Thy` | NS1 | 1 dòng **Nhóm TNCH-23 Gốc**, `Thành viên: Châu Bảo Thy`, chip **ZA-01, ZA-02** + `+1`; click → popover ZA-01, ZA-02 (chấm đỏ), ZA-04 | AC-10, 16; BR-06, 07 |
| T14 | `Quế Chi` | NS1 | **Hai dòng riêng** "Nhóm TNCH-85" (chip ZA-01 và chip ZA-03), mỗi dòng tính riêng vào tổng | AC-11 — **`Chờ Q-05`** (cách dựng "chưa xác nhận cùng nhóm") |
| T15 | `Sầm` | NS1 | **Hai dòng riêng** "Nhóm TNCH-86": `Sầm Văn Cát` chip ZA-01 → `Sầm Cát Tường` chip ZA-03 | AC-12; BR-06 |
| T16 | `Thơm` | NS1 | **Xem trước 10 dòng = 10 liên hệ cá nhân**, có **Xem tất cả** (không thấy nhóm ở xem trước). Xem tất cả: **15 dòng** = 12 cá nhân (PC-T01…12) → nhóm **G90 (ZA-01) → G91 (ZA-03) → G92 (ZA-04)** | AC-13[1]; BR-09 |
| T17 | `Quyên` | NS1 | Xem trước 10 = **7 cá nhân** (PC-Q01…07) + **3 nhóm** đầu theo nguồn đầu (ZA-01, cùng nguồn → thứ tự hội thoại hiện tại: ghi quan sát). Có Xem tất cả: **12 dòng** (7 + GQ1…GQ5) | AC-13[2] |
| T18 | `Diệu` | NS1 | **Đúng 10 dòng**: 7 cá nhân + 3 nhóm (GQ1…GQ3). **Không** hiện Xem tất cả | AC-14; BR-09 |
| T19 | `Thanh Tâm` | NS1 | **Nhóm TNCH-104**: nhãn `Thành viên: Dương Thị Thanh Tâm.` **đủ 20 ký tự, không `…`** | AC-15; BR-10 |
| T19a | `Thịnh Phát` | NS1 | **Nhóm TNCH-105**: nhãn `Thành viên: Nguyễn Văn Quốc Thịn…` (20 ký tự + `…`; không tính tiền tố `Thành viên:` và `…`) | AC-15; BR-10 |
| T20 | `Thục Đan` | NS1 | **2 dòng**: Nhóm TNCH-95 (chip ZA-01, ZA-02, `+3`) và Nhóm TNCH-96 (chip ZA-01, ZA-02, `+6`); cùng nguồn đầu ZA-01 → thứ tự hội thoại hiện tại (ghi quan sát) | AC-17; BR-07, 08 |
| T21 | `Bội Linh` | NS1 | **Nhóm TNCH-80**, chip ZA-07 (1 nguồn) → click mở **trực tiếp** | AC-18 |
| T22 | `Thái Hà` | NS1 | **Nhóm TNCH-81**: chip **ZA-02, ZA-03**, không `+N`. **Không khẳng định màu chip** (`ZTN:46`, `:80` không nói; sửa 18/12 theo Q-30); trạng thái kết nối chỉ kiểm bằng chấm trong popover (ZA-02 đỏ, ZA-03 xanh) | AC-19 |
| T23 | `Phương Thảo` | NS1 | **Nhóm TNCH-82**: chip ZA-02, ZA-06 (không khẳng định màu chip — Q-30); popover: ZA-02, ZA-06 đều chấm đỏ | AC-20 |
| T24 | `Gia Hân` | NS1 | **Nhóm TNCH-83**: chip ZA-03, ZA-07 | AC-21 |
| T25 | `Nhã Phương` | NS1 | 2 dòng: **Nhóm TNCH-99** (ZA-01), **Nhóm TNCH-100** (ZA-07) — chỉ dùng làm tiền điều kiện; Expected nằm ở bước sau khi đổi quyền | AC-22 |
| T26 | `Thanh Dung`, rồi `0987000111` | NS1 | `Thanh Dung`: **2 dòng liên hệ cá nhân** (Đinh Thanh Dung trên ZA-01 và ZA-03), **không** nhóm. Tra `0987000111`: hành vi hiện tại (liên hệ có SĐT đó), **không** thêm nhóm | AC-23; BR-19 |
| T27 | `Mộng Điệp` | NS1 | **1 cá nhân (Lăng Mộng Điệp)** rồi nhóm **G46 (ZA-01, 14:00) → G49 (ZA-03, 17:00)** — G46 trước dù G49 mới hơn | AC-24; BR-08 |
| T28 | `Gấm` | NS1 | Liên hệ: **Nhóm Gấm Thêu**, `Thành viên: Lều Mỹ Gấm`; Hội thoại: "Nhóm Gấm Thêu" (theo tên); Tin nhắn: "Gấm ơi gửi báo giá nhé" | AC-27; BR-19 |
| T29 | `DONG  DUC` | NS1 | **Nhóm TNCH-101**, `Thành viên: Đồng Đức Thọ` (`đ` = `d`, GA-10) | BR-01; GA-10 |
| T30 | `Văn Tài` rồi `0933445566` | NS1 | `Văn Tài`: 1 cá nhân (Phó Văn Tài) + **Nhóm TNCH-102**. `0933445566`: tra SĐT → cá nhân, **không** nhóm | OOS-02; GA-09 |
| T31 | `88` | NS1 | **Nhóm TNCH-103**, `Thành viên: Tiệm Vàng 88` (2 chữ số vẫn tìm theo tên) | GA-09; BR-01 |
| T32 | `Trà Lộc` | NS1 | **Nhóm TNCH-98**, chip ZA-03 + ZA-06; popover: ZA-03, ZA-06 | AC-30 |
| T33 | `Gia Khiêm` | ADM1 | 1 dòng **"Nhóm TNCH-24 A"**, `Thành viên: Lăng Gia Khiêm`, chip **ZA-03, ZA-04** + `+1`; popover **ZA-03, ZA-04, ZA-05** (không ZA-01). Chọn ZA-04 / ZA-05 mở đúng hội thoại, **không** phân công cho Admin | AC-37; BR-04, 06, 07, 11 |
| T34 | `Thùy Thương` | ADM1 | **Phần Admin phụ trách: G25 (gộp, thời điểm 12:00) → G28 (11:30)**; **phần còn lại: G26 (13:00) → G27 (11:30)**. G25 chip ZA-03, ZA-04 | AC-39; BR-08 |
| T35 | `Vĩnh Khang` | ADM1 | Phần Admin phụ trách: **G31** (09:00); phần còn lại: **G30 (14:30) → G29 (14:00)**. G29 chỉ chip ZA-03 (nguồn ZA-04 bị loại do tên `Khang Béo` không khớp) | AC-40; BR-04, 08 |
| T36 | `Mộng Điệp` | ADM1 | **2 cá nhân** (Lăng, Sử) rồi nhóm: **ADM1 phụ trách**: G43 (11:00) → G42 → G41 → G40 (08:00); **còn lại**: G51 (19:00) → G50 → G49 → G48 → G47 → G46 → G45 → G44 (12:00). Xem trước 10 = 2 cá nhân + G43, G42, G41, G40 + G51, G50, G49, G48. Xem tất cả: **14 dòng** cùng thứ tự | AC-38; BR-08, 09 |
| T36a | `Mộng Điệp` | ADM2 / OWN1 | Không phần ưu tiên: G51 → G50 → G49 → G48 → G47 → G46 → G45 → G44 → G43 → … → G40 (mới nhất trước). Xem trước = 2 cá nhân + G51…G44. Xem tất cả 14 dòng | AC-44; BR-08; GA-01 (OWN1) |
| T37 | `Phụng Hà` | ADM2 | 7 dòng: **G64 (12:00) → G60 → G66 → G61 (10:00:00)** (G60/G66 cùng nguồn ZA-01 → thứ tự hội thoại hiện tại; G61 nguồn đầu ZA-03 sau) **→ G65 (09:00) → G63 (không tin, ZA-01) → G62 (không tin, ZA-03)** | AC-44; BR-08; GA-08 |
| T38 | `Kỳ Duyên` | ADM1 | Phần ưu tiên **G70** (09:00); còn lại **G72 (16:00) → G71 (15:00)**. Sau khi gỡ phân công G70: **G72 → G71 → G70** (G70 sang phần còn lại, **vẫn mở được**) | AC-41 (`Chờ Q-04` vế "lần tìm tiếp theo" nếu tìm lại cùng từ khoá ≤ 30 giây) |
| T39 | `Kỳ Duyên` | ADM-T | Khi còn Admin (ADM-T **không** phụ trách G70 → không có phần ưu tiên, tin mới nhất trước): **G72 (16:00) → G71 (15:00) → G70 (09:00)** (sửa 18/12; khác T38 của ADM1). Sau khi đổi thành nhân sự (không phân công): click **G72** → **không mở**, không chuyển nguồn; tìm lại **không** có G72 | AC-42 (`Chờ Q-04` vế tìm lại) |
| T40 | `Nhật Hạ` | ADM1 hoặc OWN1 | 1 dòng **G73**: chip **ZA-02, ZA-03**, không `+N`; popover ZA-02 (đỏ), ZA-03 (xanh); chọn ZA-02 → mở **lịch sử** nguồn ngắt kết nối, cảnh báo, ô soạn tin vô hiệu; không tự chuyển sang ZA-03; **không** phân công G73@ZA-02 cho Admin | AC-45; BR-11, 17; GA-01 |
| T41 | `Kiều Oanh` | ADM1 ở WS-TNCH / WS-KHAC | WS-TNCH: chỉ **G01**. WS-KHAC: chỉ **GK1** (không G01). Tổng không đếm workspace kia | BR-03, 04 (security) |
| T42 | `Miền Nam` | ADM1 | *(seed D, 18/12)* Phần ADM1 phụ trách: **Nhóm TNCH-112** (09:00, chip ZA-05); phần còn lại: **Nhóm TNCH-111** (14:30, ZA-05) → **Nhóm TNCH-110** (14:00, **chỉ chip ZA-04**, nhãn `Thành viên: Kho 2468 Miền Nam`) → **Nhóm TNCH-96** (11:00, chip ZA-01, ZA-02 `+5`, nhãn `Kho 2468 Miền Nam`). Tổng 4. Sai kiểu "dùng phân công của B" → TNCH-110 lên phần ưu tiên; sai kiểu "dùng tin của B" → TNCH-110 đứng trước TNCH-111. Dòng TNCH-110 và TNCH-96 **phụ thuộc Q-22(a)**; TNCH-111, TNCH-112 không phụ thuộc | AC-40; BR-08; BR-04 — **[TNCH_181]** `Chờ Q-22` |
| T42a | `Miền Nam` | NS1 | Chỉ **Nhóm TNCH-96** (chip ZA-01, ZA-02 `+5`) — `Chờ Q-22(a)`; G110 / G111 / G112 ngoài phạm vi NS1 | BR-04 — **không viết case riêng** (vế khẳng định cùng bản chất [TNCH_009]; vế TNCH-96 phụ thuộc Q-22(a)) |
| T43 | `Ngọc Hân` | NS1 (ADM1 giống hệt) | *(seed D)* **2 dòng Nhóm TNCH-113**, chip ZA-01 mỗi dòng: `Thành viên: Vi Ngọc Hân` và `Thành viên: Mẫn Ngọc Hân` (thứ tự giữa 2 dòng cùng hội thoại: ghi quan sát). Tổng 2 | BR-06; GA-04 — **[TNCH_182]** |
| T44 | `Bảo Ngân` | NS1 | *(seed D)* **1 dòng Nhóm TNCH-114**, `Thành viên: Từ Bảo Ngân`, chip ZA-01 (2 người trùng tên đầy đủ → gộp theo tên, GA-04). Tổng 1 | GA-04 (nhóm B) — **[TNCH_224]** |
| T45 | `Bích Ly` | NS1 và ADM1 | *(seed D)* Chỉ **Nhóm TNCH-115** (chip ZA-01). **Không** "Nhóm TNCH-X9", không chip ZA-X9 (TK đã xoá liên kết) | BR-03 (Admin: TK liên kết trong workspace); BR-04 — **[TNCH_183]** (ADM1), **[TNCH_184]** (NS1); Q-36 |
| T46 | `Perf` | ADM1 / NS1 | *(seed D, perf)* ADM1: **60 dòng** GP60 (08:00) → GP59 → … → GP01 (07:01), xem trước 10 + Xem tất cả 60. NS1: **30 dòng** GP01…GP30 (cùng nguồn ZA-01 → thứ tự hội thoại hiện tại) | **[TNCH_221]** perf-smoke (không ngưỡng, Q-15) |

### 3.7 Popover — kỳ vọng với **G96** (8 nguồn ZA-01…ZA-08) và G95 (5 nguồn)
| # | Thao tác | Kỳ vọng | AC / BR |
|---|---|---|---|
| PP1 | Mở G95 (5 nguồn) | Ô tìm trống, 5 dòng ZA-01…ZA-05 theo thứ tự liên kết, **không** scrollbar; ZA-02 chấm đỏ, còn lại xanh; SĐT dưới tên | AC-17[1]; BR-12 |
| PP2 | Mở G96, cuộn, click dòng 6 | Tối đa 5 dòng nhìn thấy, **có** scrollbar; tiêu đề + ô tìm **cố định**; click dòng 6 (**ZA-06**) mở đúng hội thoại ZA-06 (lịch sử, cảnh báo, ô soạn tin vô hiệu) | AC-17[2]; BR-12 |
| PP3 | ` MAI VY ANH ` | Chỉ **ZA-01** (khớp cả phần bị `…`), hiện ngay, không Enter. Gõ `mai  vy anh` (2 khoảng trắng giữa) → **không** khớp | AC-29; BR-13 |
| PP4 | ` 900000 ` rồi `900 000` (G96) | ` 900000 `: ZA-01…ZA-06 (6 tài khoản có SĐT 090000000x) theo thứ tự liên kết; `900 000` → không khớp. Trên **G98** (chỉ ZA-03, ZA-06): ` 900000 ` ra **ZA-03, ZA-06**; ZA-01 (ngoài dòng nhóm) **không** | AC-30; BR-13 |
| PP5 | ` 8 ` (1 ký tự sau trim) — **thay `a` từ 18/12** | `Nhập từ 2 ký tự để tìm kiếm`, không lọc: **không** xuất hiện danh sách chỉ gồm ZA-08. Dùng `8` vì trong G96 **chỉ ZA-08** chứa `8` (tên `Kho 2468 Miền Nam` + SĐT `0924681357`) nên phân biệt được lọc / không lọc; `a` có trong cả 8 tên ZA → không phân biệt được | AC-31[1]; BR-14 ([TNCH_168]) |
| PP6 | `Qwxz` | `Không tìm thấy tài khoản` | AC-31[2]; BR-14 |
| PP7 | Xoá từ khoá; rồi chỉ khoảng trắng | Khôi phục đủ 8 dòng thứ tự liên kết, tối đa 5 dòng nhìn + scrollbar | AC-31[3]; BR-14 |
| PP8 | `Hưng Thịnh` rồi click | Chỉ **ZA-06** (nằm sau dòng 5, ngắt kết nối); **không** scrollbar; popover **không tự đóng / mở hội thoại**; click mở lịch sử ZA-06 có cảnh báo | AC-32; BR-14 |
| PP9 | `Minh Thư` rồi `2468` | `Minh Thư`: **ZA-07** (không có dòng SĐT). `2468`: **ZA-08** chỉ **một lần** (khớp cả tên và SĐT) | AC-33; BR-13 |
| PP10 | `924681357` | **ZA-08**; SĐT hiển thị **đầy đủ** `0924681357` | AC-35; BR-13 (Q-08) |
| PP11 | Đổi từ khoá khi đang cuộn | Danh sách **về đầu** (BR-14; nhóm A, không có AC) | BR-14 |

### 3.8 Zone từ khoá + quy tắc dùng seed
- **Zone:** mỗi từ khoá chỉ khớp (sau khi bỏ dấu, `đ`=`d`, không phân biệt hoa/thường) nhóm / liên hệ trong bảng trên. Đã rà: không tên thành viên / liên hệ cá nhân / tên hội thoại / nội dung tin nào **ngoài** bảng chứa các chuỗi: `oa` (zone `Oa`; tránh `Hoàng`, `Hoài`, `Khoa`, `Toán`, `Đoàn`, `Doãn`, `Đoan` ở tên thành viên / liên hệ), `quyen` (zone `Quyên`; lưu ý `Nguyễn` = `nguyen` **không** chứa `quyen`), `dieu` (zone `Diệu`), `phuong` (**`Phương` và `Phượng` trùng khi bỏ dấu** → từ khoá nhóm 12 liên hệ dùng `Thơm`, không dùng `Phượng`), `thom`. **Không** dùng `Hạnh` làm từ khoá vì `hanh` là chuỗi con của `Thanh` / `Khánh`.
- ~~**Tên TK nguồn không được tìm ở ô tìm chính** (chỉ popover tìm tên TK). Mọi chuỗi có chữ cái `oa` trong tên TK (Hoàng, Khoa) chỉ gây hiệu ứng ở popover.~~ **Sửa 18/12 (Q-22):** câu trên **sai** — TK nguồn là thành viên của các nhóm nhiều nguồn, nhìn từ nguồn khác là "người khác chính tài khoản nguồn" nên đủ điều kiện BR-03 (`ZTN:76`). Từ khoá trùng tên TK nguồn **có thể** ra dòng nhóm ở ô tìm chính (T3b, T8a, T42). Rà bằng script trên toàn bộ từ khoá đang dùng: **chỉ** `Oa` (khi khớp giữa từ), `iều Oa` (giữa từ), `Gia Huy` và `Miền Nam` (seed D) bị ảnh hưởng; mọi từ khoá khác **không** khớp tên TK nào.
- **Vì sao không đổi tên TK nguồn (quyết định planner 18/12):** đổi tên không xoá được va chạm — TK nguồn luôn là thành viên nhóm nhiều nguồn, nên mọi từ khoá trùng tên bất kỳ TK nào vẫn ra dòng từ nguồn khác; trong khi tên ZA-01…ZA-08 đang gánh biên độ dài (24 / 19 / 26 / đúng 20 ký tự), từ khoá popover (`hoang`, `nguyen`, `INH`, `vy`, `Hưng Thịnh`, `Minh Thư`, `2468`…) và Expected của ~40 case P6. → Giữ tên, **ghi đúng tập kết quả tự tính** ở §3.6 (T3b, T8a), vế phụ thuộc ghi `Chờ Q-22(a)`; AC-02 dùng `K` → `Ki` (T2, T3).
- Từ khoá chính dùng **từ nguyên / đầu từ**, không dùng giữa từ → tránh phụ thuộc Q-18. Case giữa từ (vd `uyet` trong `Lạc Tuyết Nhi`) viết **`Chờ Q-18`**.
- **Writer không tự thêm / sửa seed.** Cần thêm → báo orchestrator để bổ sung vào TP. Từ khoá mới ngoài §3.6 phải tự rà với toàn bảng trước khi viết Expected — **gồm cả 8 tên TK nguồn** (Q-22).
- **Từ khoá Phase 3 đang dùng trong file case (ngoài §3.6) — planner đã tự tính lại từ seed 18/12** (so tên đã bỏ dấu, `đ`=`d`; "đầu từ" = cách khớp đang khẳng định, giữa từ `Chờ Q-18`). Ô tìm chính, NS1 trừ khi ghi khác:

| Từ khoá | Kết quả mục Liên hệ (tự tính) | Ghi chú |
|---|---|---|
| `Ki` | 1 cá nhân "Lê Kim Thơm" + Nhóm TNCH-01 | T3 (AC-02[2]); giống nhau ở cả hai cách khớp |
| `Kiề`, `Kiều`, `Nguyễn Kiều`, `Oanh`, `kieu oanh`, `NGUYỄN KIỀU OANH`, `Kiêu Oánh` | Chỉ Nhóm TNCH-01 (`Nguyễn Kiều Oanh`, ZA-01), không cá nhân | `Kiêu Oánh` = dấu khác tên lưu, bỏ dấu thì trùng |
| `iều Oa` | Đầu từ: 0 dòng. Mọi vị trí: Nhóm TNCH-01 | `Chờ Q-18` ([TNCH_012]) |
| `Nguyễn Oanh`, `Oanh Kiều` | Phụ thuộc Q-21 (từ không liên tiếp / đảo thứ tự) | `Chờ Q-21` ([TNCH_013]) |
| `Lê Thanh Trúc` | Chỉ Nhóm TNCH-02 | |
| `Tô Trúc Linh`, `Trúc Linh` | NS1: 0 dòng; ADM1: chỉ Nhóm TNCH-04 (ZA-01) | security đối chứng ([TNCH_009]) |
| `Chị Bếp` | Nhóm TNCH-07 (`Chị Bếp Trưởng`) | |
| `Lương Thảo Vy` | 0 dòng (tên gốc đã có gợi nhớ, OOS-01) | |
| `Hứa Bội` | Nhóm TNCH-17 (`Hứa Bội Lam`, trước khi đổi tên) | |
| `Đức Thọ`, `dong duc tho` | Nhóm TNCH-101 | `Xưởng Gỗ` chỉ ra dòng khi tên gợi nhớ tạm `Thọ Xưởng Gỗ` đang đặt ([TNCH_018], tự khôi phục; `Chờ Q-17`) |
| `33445566` (8 chữ số) | 0 dòng nhóm (8 chữ số vẫn tìm theo tên — GA-09; không tên thành viên nào chứa; SĐT thành viên không được tìm — OOS-02) | [TNCH_027] |
| `+84987000111`, `0912345678` | Tra SĐT (G017 hiện hành), không thêm dòng nhóm | GA-09 |
| `Qwzx` (ô chính), `Qwxz` (popover) | Không kết quả | |
| `Triệu Kỳ Duyên` | ADM1: G70 (phụ trách) → G72 → G71; ADM-T: G72 → G71 → G70; NS1: 0 | dùng thay `Kỳ Duyên` để tránh Q-04 |
| `Mạc Thùy Thương`, `Mạc Thùy` | ADM1 như T34: phần ADM1 phụ trách G25 (chip ZA-03, ZA-04) → G28; phần còn lại G26 → G27; NS1: 0 | |
| `Nguyễn Văn Quốc Thịnh Phát`, `Phát` | Nhóm TNCH-105 | `Phát` nằm **hoàn toàn sau ký tự 20** (review SF-2) |
| `Xa Bội Linh` / `Lý Thái Hà` / `Tăng Nhã Phương` / `Khúc Gia Hân` / `Giáp Phương Thảo` / `Châu Bảo Thy` | Lần lượt = T21 / T22 / T25 / T24 / T23 / T13 | tên đầy đủ dùng tránh Q-04 khi tìm lại |
| `Thái Hà`, `Phương Thảo` | = T22, T23 (seed G81, G82) | |

- **Kiểm seed bổ sung (18/12):** thêm bộ D (G110–G115, GP01–GP60) + ZA-X9 / GX9 (đã xoá liên kết) vào mô hình seed, so trước / sau cho **toàn bộ** từ khoá §3.6, bảng trên và T42–T46, với NS1 / NS2 / NS3 / NS4 / ADM1 / ADM2, cả khớp đầu từ lẫn mọi vị trí: **0 từ khoá cũ đổi kết quả**. Tên mới (`Miền Nam`, `Ngọc Hân`, `Bảo Ngân`, `Bích Ly`, `Vạn Perf nn`) không chứa chuỗi zone (`oa`, `quyen`, `dieu`, `phuong`, `thom`, `hanh`) và không trùng tên cá nhân / tên hội thoại nào.
- Seed tuỳ chọn nhóm B (chưa duyệt, không tính vào trên): thành viên có emoji đơn; thành viên NFD (GA-10 không kiểm). Chỉ đề xuất sau khi Hồng duyệt.

### 3.9 Công cụ / trạng thái động
- **2 phiên song song** (hai cửa sổ trình duyệt đăng nhập 2 user, xếp cạnh nhau) cho AC-21, 41, 42, 22 (đổi quyền / vai trò / kết nối giữa lúc kết quả đang hiển thị).
- DevTools **throttling** (phản hồi của từ khoá cũ về **muộn hơn** từ khoá mới) cho AC-28; ghi rõ bước tạo trễ.
- Ngắt / nối TK: ZA-07 (case tự ngắt rồi **nối lại**). ZA-02, ZA-06 ngắt sẵn, **không** nối.
- Network log (nhóm B): xác nhận **không gọi Hub** mỗi lần gõ (BR-05; Dev xác nhận).
- Case security API: dùng token của NS1 / NS2 / NS4 / ADM-T để gọi **trực tiếp** API tìm kiếm / mở hội thoại (qa-api-test); **mô tả bằng lời**, không viết payload nguyên dạng.

## 4. Entry / Exit criteria
- **Entry (execution):** (không có FEAT → không có `deps.qa`)
  - Bản NR-TIM-NHOM-CHUNG v1.0.1 đã deploy lên `*.gopany.test` (cả web Zalo Chat, popover, phạm vi Admin).
  - **Seeder / Dev** đã dựng toàn bộ §3.1–3.5 (người dùng, WS-KHAC, ZA-01…08, liên hệ cá nhân, nhóm, thành viên theo nguồn, phân công, thời điểm tin cố định, ZA-02 / ZA-06 ngắt kết nối) và xác nhận số lượng (Dev trả lời Q-17 về cách dựng tên theo nguồn). **Bổ sung 18/12:** ZA-01 là trưởng nhóm Zalo G04 ([TNCH_060]); bộ D (G110–G115, GP01…GP60); ZA-X9 / GX9 đã Ngắt kết nối + Xoá trước khi chạy; tin trùng tới giây G60 / G66 / G61 ([TNCH_103], [TNCH_107], Q-28 — không có seeder thì vế đó NA).
  - Có ≥ 2 phiên đăng nhập đồng thời + công cụ throttling. Log gọi Hub do Dev cung cấp cho [TNCH_185] (không có → NA).
  - Test-DESIGN (plan / case) shift-left theo quyết định Hồng 17/12, **không chờ** điều kiện trên.
- **Exit (sign-off):** (không có `projectConfig.qa.exitCriteria` → dùng mặc định template)
  - AC coverage = 100%: **AC-01…AC-45** mỗi AC ≥ 1 case (case `Chờ Q-nn` KHÔNG tính phủ; liệt kê riêng, chốt khi Q được trả lời); mọi BR-01…BR-14 + BR-15…19 có ≥ 1 case. **Hiện trạng sau Phase 3 (18/12):** 40 / 45 AC có case nhóm A không Chờ; **chưa phủ AC-03, AC-12, AC-34, AC-40 (Q-17) và AC-11 (Q-05)** → sign-off chỉ khi BA chốt Q-17 / Q-05 (hoặc Hồng duyệt GA-13) và writer đổi Chờ → Expected; AC-40 có thể phủ bằng [TNCH_181] (seed G110) nếu Q-22(a) = "có" (§3.5 D). Hồng chốt 18/12: review nhận cách chấm "AC chỉ có case Chờ không tính thiếu" (94 pass); sign-off vẫn cần các AC này có case không Chờ.
  - Blocking severity pass = 100%; open critical defects = 0.
  - **Hard gate security-test:** toàn bộ case rò rỉ phạm vi (nhân sự không thấy nhóm ngoài phạm vi ở UI **và API**, tổng số không đếm; Admin không lọt workspace khác; kiểm lại quyền lúc mở; mở không tạo phân công) **pass**, không bỏ qua.
  - Evidence đầy đủ cho mọi case pass (ảnh Liên hệ kèm từ khoá + người tìm).
  - Case `Chờ Q-nn` (Q-04, Q-05, Q-06, Q-17, Q-18, **Q-19, Q-21, Q-22**) liệt kê trong báo cáo sign-off là phần chưa phủ — **23 case** nhóm A (đồng bộ lần 2, 18/12; danh sách §5.1).

## 5. Rủi ro / lane
- **Lane:** **high-risk** (RISK_LANES § QA: ≥ 1 hard gate). Test depth = Happy / Edge / Error đủ AC + exploratory + a11y + security.
- **Hard gates chạm:** **`security-test`** — v1.0.1 đổi phạm vi tìm / mở nhóm theo Admin vs nhân sự (`ZTN:76-77`, `:84`); sai = lộ nhóm / mở hội thoại ngoài quyền. Test focus: decision table vai trò × phân công × quyền xem; kiểm lại quyền tại thời điểm mở (AC-22, 41, 42); workspace khác; "mở không tạo phân công"; qua API.
- **Flag khác:** `regression-scope` (ô tìm kiếm hợp nhất G017 đã ship) · `flaky-risk` (gõ liên tục + phản hồi muộn AC-28; sắp xếp theo thời điểm tin AC-38/44; đổi quyền / vai trò / kết nối giữa lúc popover mở AC-21/41/42).
- **Không chạm:** `data-integrity`, `cross-service-e2e` (tìm trên dữ liệu đã lưu, không gọi Hub, `ZTN:78`), `auth/payment`, `multi-tenant-isolation` (không tính flag; chỉ 1–2 case WS-KHAC trong bộ security).
- **Rủi ro chính và cách xử lý:**

| Rủi ro | Xử lý |
|---|---|
| Dữ liệu "tên theo từng nguồn" khó dựng qua UI; G032 BR01 nói tên gợi nhớ là dữ liệu **dùng chung workspace** (G032 bản hiệu lực dòng 135) trong khi NR BR-02 / AC-03 / 12 / 34 / 40 yêu cầu khác tên theo nguồn | GA-13 (seeder dựng) **chưa duyệt — Hồng chốt 18/12 gửi BA** → mọi vế tên theo nguồn `Chờ Q-17` (8 case), AC-03 / 12 / 34 / 40 chưa phủ. AC-40 có đường dựng thay thế không cần tên theo nguồn (G110, [TNCH_181], phụ thuộc Q-22(a)) |
| Cache 30 giây của G017 (BR22) có áp cho dòng nhóm chung không | Q-04; case "tìm lại cùng từ khoá" `Chờ Q-04`; mọi case khác **gõ từ khoá khác** hoặc đợi > 30 giây giữa các lần tìm (ghi ở Steps) |
| Quy tắc chip rút gọn hiện tại không có trong spec | Q-06; Expected nhận diện chip bằng **mã ZA** + "tên nguồn hiển thị theo quy tắc rút gọn hiện hành"; chỉ assert chữ chip dài ở case `Chờ Q-06` |
| Thứ tự khi trùng thời điểm / chưa có tin | GA-08 (đã duyệt); case ghi lại thứ tự hội thoại hiện tại ở bước chuẩn bị rồi so |
| Seed vênh bảng kỳ vọng khi từ khoá trùng tên TK nguồn (TK nguồn là thành viên nhóm nhiều nguồn) | Q-22; §3.6 T3b / T8a ghi đúng tập tự tính, vế phụ thuộc `Chờ Q-22(a)`; AC-02 đổi sang `Ki`; writer rà từ khoá mới với cả 8 tên TK (§3.8) |
| Sắp xếp Admin chỉ lộ khi dữ liệu có đúng cấu hình (ưu tiên > tin mới hơn) | Seed G25/G26, G29/G30/G31, G40…G51 đã dựng để phát hiện từng lỗi (dùng nguồn bị loại, dùng thời điểm nguồn A thay B, ưu tiên sau giới hạn 10) |
| Tên có dấu / `đ` / hai chữ `Phương`≡`Phượng` khi bỏ dấu | GA-10; zone §3.8; `Phượng` không dùng làm từ khoá |

### 5.1 Q — chặn / không chặn
Q-01…Q-16 theo intake §4; **Q-17…Q-20 do planner bổ sung** (đầy đủ nội dung ở dưới); **Q-21…Q-35 phát sinh ở Phase 3, Q-36 thêm 18/12** (intake mục "Q bổ sung từ Phase 3 (18/12)", file case mục "Câu hỏi cần chốt"). **0 Q chặn toàn cục.** Cột "Case `Chờ`" = số thực tế trong file case lúc đồng bộ lần 2 ngày 18/12 (**23 case**, đều nhóm A).

| Q | Nội dung rút gọn | Chặn? | Case `Chờ` (thực tế 18/12) |
|---|---|---|---|
| Q-04 | Cache kết quả 30 giây (G017 BR22) có áp cho nhóm chung? "Tìm lại cùng từ khoá" ngay sau khi đổi dữ liệu (AC-06, 07, 41, 42, 22) | **Chặn nhóm** | 5: [TNCH_022], [TNCH_024], [TNCH_079], [TNCH_083], [TNCH_143] |
| Q-05 | "Chưa xác nhận cùng nhóm Zalo" dựa trên khoá nào; dựng dữ liệu thế nào (G85A/B) | **Chặn nhóm** → **AC-11 chưa phủ** | 2: [TNCH_055], [TNCH_056] |
| Q-06 | Quy tắc rút gọn chip nguồn "hiện tại" (không có trong spec) | **Chặn nhóm** (vế chữ chip tên dài) | 3: [TNCH_097], [TNCH_133], [TNCH_180] |
| Q-17 | G032 BR01: tên gợi nhớ là dữ liệu **dùng chung workspace**; NR BR-02 / 04 / 06 / 08 (AC-03, 12, 34, 37 nguồn D, 40) cần cùng một thành viên hiển thị tên **khác nhau theo nguồn**. Cách dựng / hành vi khi đặt gợi nhớ qua UI G032 rồi tìm trên nguồn khác? | **Chặn nhóm** — chặn **AC-03, AC-12, AC-34, AC-40** (chưa phủ) + vế nguồn D của AC-37 (GA-13 **chưa duyệt** nên không có case khẳng định trên seed) | 8: [TNCH_017], [TNCH_018], [TNCH_051], [TNCH_052], [TNCH_057], [TNCH_069], [TNCH_104], [TNCH_158] |
| Q-18 | "Một phần tên" (BR-01): chuỗi con ở **bất kỳ vị trí** (kể cả giữa từ) hay chỉ **đầu từ**? | **Chặn nhóm nhỏ** | 1: [TNCH_012] (cùng Q-22) |
| Q-19 | Một hội thoại có thể phân công **nhiều người** cùng lúc không? Hội thoại phân công cho Admin + người khác có tính là "được phân công cho Admin" (BR-08)? | **Chặn** vế nhiều người phụ trách (GA-14 **chưa duyệt**; seed vẫn dựng 1 người / hội thoại như ràng buộc dựng seed) | 1: [TNCH_110] |
| Q-20 | Vị trí / dạng hiển thị **tổng số** ở mục Liên hệ theo G017 hiện hành | Không | 0 (Expected khẳng định giá trị tổng, đọc theo cách hiển thị hiện hành) |
| Q-21 *(Phase 3)* | Từ khoá gồm các từ của tên nhưng **không liên tiếp** (`Nguyễn Oanh`) hoặc **đảo thứ tự** (`Oanh Kiều`) có khớp "Nguyễn Kiều Oanh"? | **Chặn cục bộ** | 1: [TNCH_013] |
| Q-22 *(Phase 3)* | Seed lệch §3.6 khi từ khoá trùng tên TK nguồn: (a) BA — TK Zalo liên kết khác của cùng workspace có là "người được tìm" khi nhìn từ nguồn khác? (b) planner — sửa §3.6 (**đã sửa 18/12**: T3 → `Ki`, T3b / T8a ghi tập tự tính) | **Chặn cục bộ** vế danh sách đầy đủ (vế tự khớp của ZA-03 đã khẳng định); cũng quyết định G110 có dùng được cho AC-40 không | 3: [TNCH_012], [TNCH_066], [TNCH_181] |
| Q-23 | Kết quả đang hiển thị có tự cập nhật khi phân công / quyền thay đổi, hay chỉ ở lần tìm sau và khi mở? | Không | 0 (nhóm B [TNCH_194]) |
| Q-24 | Đổi vai trò Admin ↔ nhân sự: phiên đang đăng nhập có bị tải lại / đăng xuất; hội thoại đang mở có bị chặn ngay? | Không | 0 (case giả định phiên giữ; bị tải lại thì AC-42 chỉ kiểm qua API [TNCH_090]) |
| Q-25 | API từ chối tìm / mở ngoài phạm vi trả mã gì? | Không | 0 (Expected chỉ khẳng định từ chối + không trả dữ liệu) |
| Q-26 | Bộ nhớ kết quả 30 giây có tách theo workspace đang thao tác? | Không | 0 (nhóm B [TNCH_196]) |
| Q-27 | Dòng nhóm trong màn Xem tất cả có cùng hiển thị / hành vi click như xem trước? | Không | 0 (nhóm B [TNCH_199]) |
| Q-28 | "Cùng thời điểm" so tới giây hay mili giây? Xác nhận trùng khi không có seeder? | Không | 0 (seed trùng tới giây; không trùng thật → vế đó NA) |
| Q-29 | Sau click dòng 1 nguồn / chọn tài khoản: popover và danh sách kết quả đóng hay còn? | Không | 0 (case A có bước dự phòng) |
| Q-30 | Chip nguồn trên dòng nhóm có thể hiện trạng thái kết nối (màu) không? | Không | 0 — **TP T22 / T23 / G81 đã bỏ "đỏ / xanh" (18/12)**; nhóm A không khẳng định màu chip |
| Q-31 | Popover mở lại sau khi một nguồn mất phân công / quyền: dữ liệu lúc tìm hay làm mới? Còn 1 nguồn thì mở thẳng? | Không | 0 (nhóm B [TNCH_208]) |
| Q-32 | Popover còn 1 ký tự: vùng danh sách dưới thông báo trống hay hiện đủ? (NRTT hiện lại danh sách chưa lọc) | Không | 0 ([TNCH_168], [TNCH_215]) |
| Q-33 | Cửa sổ / zoom không đủ 5 dòng: popover giữ vùng 5 dòng hay giảm; đổi hướng mở? | Không | 0 (nhóm B [TNCH_214]) |
| Q-34 | Chấm trạng thái không nhãn / không tooltip: có cần accessible name? | Không | 0 (nhóm B [TNCH_178], [TNCH_213]) |
| Q-35 | Popover đang mở khi từ khoá ô chính đổi; xác nhận khác biệt khoảng trắng ô chính (gộp) vs popover (giữ) | Không | 0 (nhóm B [TNCH_222]) |
| Q-36 *(18/12, case seed ZA-X9)* | TK Zalo "không còn liên kết" với workspace ứng với trạng thái nào của G001 — chỉ **đã Xoá** (`G001:155`) hay còn trạng thái khác? Hội thoại / phân công cũ của TK đã xoá có còn được xét? (TP §3.3 dựng ZA-X9 theo cách hiểu planner "huỷ liên kết = Ngắt kết nối rồi Xoá"; TK chỉ Ngắt kết nối vẫn được xét — BR-05, AC-45) | Không | 0 (tham chiếu [TNCH_183], [TNCH_184]; case chỉ kiểm trạng thái đã Xoá) |
| Q-01 … Q-03, Q-07 … Q-16 | Theo intake §4 (đều không chặn: GA-01 … GA-12 đã duyệt; Q-15 NFR không ngưỡng). Q-07 / GA-04: seed G113 / G114 (18/12) → [TNCH_182] (A), [TNCH_224] (B) | Không | 0 |

- **Q-17 chi tiết (cho BA):** G032:135 BR01 "Tên gợi nhớ là dữ liệu dùng chung cấp workspace … Không có tên riêng theo từng người"; G032:137 BR03 ghi tên lên Zalo của chủ TK; G032:146 BR12 tìm theo tên đang hiển thị. Nếu tên gợi nhớ là **một giá trị cho cả workspace**, "có gợi nhớ trên A, chưa có trên B" (ZTN:126, :95) xảy ra khi nào? Có phải do dữ liệu thành viên **lưu theo nguồn** (BR-05) lệch pha đồng bộ?
- **Q-18 chi tiết:** AC-15 ("phần tên sau ký tự thứ 20") cho thấy khớp **không** phải tiền tố của cả tên; chưa rõ giữa từ.

### 5.2 GA — đã duyệt và bổ sung
- **GA-01…GA-12 (intake §5):** đã duyệt (brief §7.2). Tóm: GA-01 Owner = Admin · GA-02 xem trước 10 dòng cho mọi lần tìm ở Liên hệ, Hội thoại / Tin nhắn giữ 5 · GA-03 Xem tất cả theo G017, case kiểm đủ N dòng + thứ tự · GA-04 N thành viên khớp khác tên → N dòng; trùng tên đầy đủ → gộp (1 case nhóm B) · GA-05 SĐT dữ liệu bắt đầu 0 liền nhau · GA-06 thành viên chưa có hội thoại cá nhân → tên Zalo gốc · GA-07 mở bị chặn chỉ khẳng định "không mở, không chuyển nguồn" · GA-08 tie-break = thứ tự hội thoại hiện tại; tin thường (gửi / nhận) · GA-09 9-12 chữ số = tra SĐT, 2-8 chữ số vẫn tìm tên · GA-10 `đ`=`d`, NFC, mỗi ký tự có dấu = 1 · GA-11 popover đóng bằng click ngoài / Esc, chấm cập nhật khi mở lại · GA-12 "không hiển thị kết quả" cùng tồn tại với gợi ý mờ G017 E01.
- **GA-13 (planner, CHƯA duyệt — Hồng chốt 18/12: giữ chưa duyệt, gửi BA cùng Q-17):** dữ liệu thành viên theo nguồn / giải tán / rời / thời điểm tin / ngắt kết nối do **seeder (Dev)** dựng; QA chỉ kiểm. Vì chưa duyệt, file case **không** dùng GA-13 ở Trace / Expected: mọi vế cần cùng một thành viên mang tên khác nhau theo nguồn đã `Chờ Q-17` (8 case, AC-03 / 12 / 34 / 40 chưa phủ). Nếu Hồng duyệt → writer đổi các case này sang Expected khẳng định, Trace thêm `GA-13`.
- **GA-14 (planner, CHƯA duyệt — Hồng chốt 18/12: giữ chưa duyệt, gửi BA cùng Q-19):** mỗi hội thoại seed có **1 người phụ trách** (không dựng nhiều người). File case chỉ ghi GA-14 ở Precondition như ràng buộc dựng seed; vế nhiều người phụ trách `Chờ Q-19` ([TNCH_110]).

## 6. Liên kết
- Test cases: **`wiki/qa/test-cases/NR-TIM-NHOM-CHUNG.md`** (file gộp Phase 3 + bổ sung 18/12: **224 case** — nhóm A `[TNCH_001]`–`[TNCH_184]` = 184, nhóm B `[TNCH_185]`–`[TNCH_224]` = 40; `Chờ` 23, đều nhóm A. 18/12 thêm A [TNCH_181]–[TNCH_184], B [TNCH_224]; nhóm B cũ 181–219 đổi số +4 → 185–223) · part gốc (giữ làm nguồn, ID cũ chỉ có nghĩa trong part): `wiki/qa/test-cases/_parts-NR-TIM-NHOM-CHUNG/NR-TIM-NHOM-CHUNG-P1.md` … `P6.md` · bảng ID part → ID file gộp, 7 case bỏ trùng, mã Q tạm → Q-21…Q-35, mục "Case thêm sau quyết định Hồng 18/12" (5 case mới + bảng đổi số nhóm B cũ → mới): `wiki/qa/test-cases/_parts-NR-TIM-NHOM-CHUNG/ID-MAP.md`
- Review: `wiki/qa/reviews/REVIEW-NR-TIM-NHOM-CHUNG.md` (Phase 8 loop 0, 18/12: **94 pass (Hồng nhận cách chấm 18/12)** — AC chỉ có case Chờ không tính thiếu; MF-1 [TNCH_074], MF-2 [TNCH_140], SF-1…SF-5 writer đã vá 18/12; SF-1 seed trưởng nhóm G04, N-3…N-6 phần TP đã xử lý ở lần sửa 18/12)
- Test runs: `wiki/qa/test-runs/NR-TIM-NHOM-CHUNG_*.md`
- Intake: `wiki/qa/intake/INTAKE-NR-TIM-NHOM-CHUNG.md` (§2.1 ánh xạ mã, §4 Q-01…Q-16, §5 GA-01…GA-12, §6 ảnh hưởng chéo)
- Brief: `wiki/qa/features/OUTLINE-1712/_brief-orchestrator.md`
- Nguồn: `tailieu/outline-2026-12-17/[NR] [Zalo Chat] Bổ sung tìm kiếm nhóm chung theo tên thành viên.md` (`ZTN:`) · ảnh `anh/Z06-tim-nhom-chung.png`
- Rà chéo (chỉ đọc, không sửa): `tailieu/G017 - Tìm kiếm hợp nhất (2).md` (:272-276, :301-302), `tailieu/G032 - Đổi tên gợi nhớ (1).md` (:135-146), `tailieu/G002 - Chia sẻ tài khoản Zalo cho Staff.md`, `wiki/qa/test-cases/NR-THONG-TIN-TK-NHOM-CHUNG.md` (popup Nhóm chung giữ nguyên, 1 case hồi quy nhóm B), `wiki/qa/test-cases/NR-DOI-TEN-NHANH.md` (đổi tên nhóm → tên nhóm trên dòng, 1 case chéo nhóm B). **Không có case hiện có cần sửa** (intake §6).
- FEAT: không có (không tick §4.4)

## 7. Chia part cho writer

> Trần **~55 case/part**; dải ID **riêng, không chồng, chừa khoảng trống** (cuối phần có thể bỏ trống, không đánh lại giữa chừng). Mã `[TNCH_nnn]`, nguồn `ZTN:<dòng>`. Tất cả part dùng **cùng seed §3** và bảng §3.6–3.7. Part ghi ra `wiki/qa/test-cases/_parts-NR-TIM-NHOM-CHUNG/NR-TIM-NHOM-CHUNG-P<n>.md`. Orchestrator gộp + đánh số lại ở Phase 3 (ID-MAP).

| Part | Phạm vi (BR / AC / vế) | Dải ID | Ước | Seed | Q / GA |
|---|---|---|---|---|---|
| **P1** — Tìm theo tên: chuẩn hoá, một phần / đầy đủ, tên gợi nhớ, hồi quy, phủ định OOS | **BR-01** (trim, gộp khoảng trắng, ≥ 2 ký tự, hoa/thường, dấu, `đ`=`d`) · **BR-02** (tên đang hiển thị, gợi nhớ vs gốc, OOS-01) · **BR-05** (dữ liệu đã lưu, lần sau dùng tên / trạng thái mới nhất, **không gọi Hub** = nhóm B; vế "ngắt kết nối vẫn xét" → P5) · **BR-19** (giữ nguyên Liên hệ cá nhân / tra SĐT / Hội thoại / Tin nhắn; OOS-02 phủ định) · AC-01, 02, 04, 06, 07, 23, 25, 26, 27, 28, 34 · hồi quy popup Nhóm chung NRTT (1 case nhóm B) · 1 case chéo đổi tên nhóm DTNH (nhóm B) | **TNCH_001–070** | ~55 | G01–G08, G14, G17, G101–G103, PC-D01/02, PC-V01; T1–T3, T4–T4a, T5–T7, T9, T10, T26–T31 | GA-05, 06, 09, 10, 12, 13. `Chờ`: Q-04 (AC-06, 07 tìm lại cùng từ khoá), Q-17 (E2E đặt gợi nhớ qua UI), Q-18 (từ khoá giữa từ) |
| **P2** — Điều kiện nhóm + phạm vi **nhân sự** + gộp | **BR-03** (điều kiện nhóm: giải tán, nguồn rời, người khớp rời, chưa hội thoại, người khớp ≠ nguồn) · **BR-04** (nhân sự: phạm vi, quyền phân công / quyền chưa gán **không** mở rộng; lọc từng nguồn **trước** gộp) · **BR-06** (gộp cùng nhóm + cùng tên đầy đủ; chưa xác nhận → tách; mỗi nguồn 1 lần) · **BR-15** (thứ tự xử lý) · AC-03, 05, 08, 09, 10, 11, 12 · **security UI nhân sự** (NS1 / NS2 / NS3 / NS4: không thấy nhóm ngoài phạm vi, tổng số không đếm) · case chéo NS3 thấy G19 ở Hội thoại nhưng không ở Liên hệ | **TNCH_101–170** | ~55 | G05, G09–G13, G16, G18, G19–G22, G23 (gộp), G85A/B, G86, G02–G04; T4, T5, T8, T8a, T11, T12–T12c, T13, T14, T15 | GA-04, 13. `Chờ`: Q-05 (AC-11 cách dựng) |
| **P3** — **Admin** (v1.0.1): phạm vi, mở không cần phân công, vai trò đổi giữa chừng, **security API**, workspace khác | **BR-03** (Admin) · **BR-04** (Admin; nguồn không khớp không vào dòng) · **BR-11** (kiểm lại vai trò + quyền lúc mở; mở không tạo / đổi phân công; ngắt kết nối vẫn xem lịch sử) · **BR-16** (định nghĩa Admin ≠ trưởng nhóm Zalo; Owner GA-01) · AC-36, 37, 41, 42, 43, 45 · **security API** (token nhân sự gọi tìm kiếm / mở hội thoại ngoài phạm vi; token Admin ở WS-KHAC; ADM-T sau đổi vai; token NS4) · WS-KHAC (T41) · tổng số không rò | **TNCH_201–270** | ~55 | G19, G20, G24, G70–G73, G09–G13 + G16 (Admin), G01 / GK1; T4b, T11a, T12d, T33, T38, T39, T40, T41, T8 (Admin) | GA-01, 07, 11, 13. `Chờ`: Q-04 (AC-41, 42 vế "lần tìm tiếp theo"). Q-10 → GA-07 (không Chờ) |
| **P4** — Hiển thị dòng nhóm, vị trí, sắp xếp (nhân sự + Admin), 10 dòng / Xem tất cả, tên 20 ký tự | **BR-07** (ảnh, tên nhóm từ nguồn đứng đầu, nhãn, tối đa 2 chip, `+N`) · **BR-08** (vị trí sau cá nhân; Hội thoại / Tin nhắn giữ; nhân sự theo nguồn đầu; Admin ưu tiên → tin mới nhất; áp dụng **trước** giới hạn 10 và cho Xem tất cả; dòng gộp; không dùng nguồn bị loại; chưa có tin xếp sau; tổng = cá nhân + nhóm) · **BR-09** · **BR-10** · AC-13, 14, 15, 16 (vế chip trên dòng: 2 chip đầu theo thứ tự liên kết), 24, 38, 39, 40, 44 | **TNCH_301–370** | ~55 | PC-T, PC-Q, PC-M; G90–G92, GQ1–5, G104, G105, G23 (chip), G46, G49, G25–G31, G40–G51, G60–G66; T16–T20 (chip/`+N`), T19–19a, T27, T34–T37 | GA-02, 03, 08. `Chờ`: Q-06 (chip tên dài, ~2). Q-11 → GA-08 (không Chờ) |
| **P5** — Mở hội thoại + trạng thái kết nối (nhân sự) | **BR-11** (nhân sự: còn phân công + quyền; mất quyền → không mở, không chuyển nguồn) · **BR-17** (1 nguồn mở trực tiếp; ≥ 2 nguồn popover; ngắt kết nối vẫn xem lịch sử + cảnh báo + vô hiệu ô soạn tin) · **BR-05** (vế ngắt kết nối vẫn xét) · AC-16 (vế popover: cùng thứ tự liên kết, chấm xanh / đỏ, không đổi vị trí theo trạng thái), AC-18, 19, 20, 21, 22 · mở không tự đổi phân công (nhân sự) · cảnh báo + ô soạn tin vô hiệu | **TNCH_401–470** | ~55 | G80–G83, G99, G100, G23 (popover), G82; T13, T21–T25 | GA-07, 11. `Chờ`: Q-06 (chip tên dài ~1). Q-10 → GA-07 |
| **P6** — Popover tìm tài khoản nguồn + a11y + exploratory + perf-smoke | **BR-12** (ô tìm trống, đủ nguồn, SĐT dưới tên, vùng 5 dòng, scrollbar, cố định) · **BR-13** (trim, ≥ 2 ký tự, lọc ngay, tên / SĐT, không quy đổi 0 ↔ mã QG, một lần, thiếu SĐT, không loại theo trạng thái) · **BR-14** (4 trạng thái; đổi từ khoá → về đầu; còn 1 kết quả giữ popover mở) · **BR-18** (UI popover: placeholder, tên 1 dòng ≤ 20, chấm, **không nhãn chữ, không tooltip**) · AC-17, 29, 30, 31, 32, 33, 35 · a11y (Esc, click ngoài, focus, phím mũi tên; ≤ 6 nhóm B) · exploratory charter (gõ liên tục + mạng chậm, đổi vai trò khi popover mở) · perf-smoke (≤ 3, không ngưỡng) | **TNCH_501–560** | ~50 | G95, G96, G98; ZA-01…ZA-08; §3.7 PP1–PP11; T20, T32 | GA-05, 10, 11, 12. `Chờ`: Q-06 (chip / tên nguồn dài ~1). Q-08 / GA-05: SĐT chỉ dạng liền nhau; Q-14 → GA-11; Q-15 không ngưỡng |
| **Tổng** | 14 BR + BR-15…19 · 45 AC | 001–560 (dải dùng thật 6 × ≤ 55) | **~325** (nhóm A ~280, nhóm B ~45) | | `Chờ` ước ~19 case |

### 7.0 Số thực tế sau Phase 3 (gộp 18/12, đồng bộ lần 2 cùng ngày)

Ước ~325 case → thực tế **226 dòng part → 219 case** sau bỏ 7 trùng (A 5, B 2) → **+5 case mới 18/12 cho seed bổ sung = 224 case** (A 184 / B 40). File gộp đánh lại liên tục: nhóm A P1 → P6 rồi nhóm B P1 → P6; case mới nối cuối từng nhóm, nhóm B cũ đổi số +4 (bảng đầy đủ: `_parts-NR-TIM-NHOM-CHUNG/ID-MAP.md`). Đếm theo mục Thống kê file case.

| Part | Dải ID part (TP) | Dòng part (A + B) | Bỏ trùng | ID file gộp — nhóm A | ID file gộp — nhóm B | `Chờ` (nhóm A) |
|---|---|---|---|---|---|---|
| P1 | 001–070 | 40 (32 + 8) | B 1 (P1-036) | [TNCH_001]–[TNCH_032] (32) | [TNCH_185]–[TNCH_191] (7) | 6: 012, 013, 017, 018, 022, 024 |
| P2 | 101–170 | 30 (26 + 4) | A 1 (P2-114) | [TNCH_033]–[TNCH_057] (25) | [TNCH_192]–[TNCH_195] (4) | 5: 051, 052, 055, 056, 057 |
| P3 | 201–270 | 40 (36 + 4) | A 1 (P3-203), B 1 (P3-239) | [TNCH_058]–[TNCH_092] (35) | [TNCH_196]–[TNCH_198] (3) | 4: 066, 069, 079, 083 |
| P4 | 301–370 | 33 (28 + 5) | A 2 (P4-306, P4-328) | [TNCH_093]–[TNCH_118] (26) | [TNCH_199]–[TNCH_203] (5) | 3: 097, 104, 110 |
| P5 | 401–470 | 32 (26 + 6) | A 1 (P5-404) | [TNCH_119]–[TNCH_143] (25) | [TNCH_204]–[TNCH_209] (6) | 2: 133, 143 |
| P6 | 501–560 | 51 (37 + 14) | 0 | [TNCH_144]–[TNCH_180] (37) | [TNCH_210]–[TNCH_223] (14) | 2: 158, 180 |
| Bổ sung 18/12 (seed §3.3 ZA-X9, §3.5 D) | — | — | — | [TNCH_181]–[TNCH_184] (4: T42, T43, T45 ADM1, T45 NS1) | [TNCH_224] (1: T44) | 1: 181 (Q-22) |
| **Tổng** | | **226** (185 + 41) + 5 mới | **7** | **184** | **40** | **23** (Q-17 ×8, Q-04 ×5, Q-06 ×3, Q-22 ×3, Q-05 ×2, Q-18 / Q-19 / Q-21 ×1; [TNCH_012] chờ cả Q-18 và Q-22) |

- Category (file case): nhóm A Positive 60 · Negative 27 · Edge case 64 · UI 4 · Security 29; nhóm B Positive 2 · Negative 1 · Edge case 16 · UI 11 · Security 7 · Performance 3. Hard gate `security-test`: **46** case nhóm A (thêm [TNCH_183], [TNCH_184]) + **7** nhóm B.
- Phủ: BR 19 / 19 có case nhóm A không Chờ (phủ một phần BR-01, 02, 03, 04, 06, 08); AC 40 / 45 (chưa phủ AC-03, 12, 34 — Q-17; AC-40 — Q-17 [TNCH_104] / Q-22 [TNCH_181]; AC-11 — Q-05); OOS 4 / 4. Review loop 0: **94 pass (Hồng nhận cách chấm 18/12** — AC chỉ có case Chờ không tính thiếu).
- So với ước: ít hơn ~100 case chủ yếu vì writer không độn biến thể Admin / nhân sự trùng kỳ vọng (§7.2 mục 12) và Q-17 / Q-05 dồn vế tên theo nguồn vào 10 case `Chờ`.
- Seed bổ sung 18/12 đã có case: T42 → [TNCH_181] (`Chờ Q-22`), T43 → [TNCH_182], T44 → [TNCH_224] (B), T45 → [TNCH_183] (ADM1) / [TNCH_184] (NS1), T46 → [TNCH_221] (perf, đổi sang bộ GP01…GP60). **T42a không có case riêng** (quyết định orchestrator 18/12: vế khẳng định trùng bản chất [TNCH_009], vế TNCH-96 phụ thuộc Q-22(a)).
- Số liệu trên chụp lúc đồng bộ lần 2 ngày 18/12 (sau khi writer vá MF / SF review và thêm 5 case); nếu file case đổi tiếp, mục Thống kê của file case là nguồn đúng.

### 7.1 Phủ AC → part (chống sót / chống trùng)
| AC | Part chính | Ghi chú |
|---|---|---|
| AC-01, 02, 04, 06, 07, 23, 25, 26, 27, 28, 34 | P1 | AC-06, 07 `Chờ Q-04` ở vế tìm lại cùng từ khoá |
| AC-03, 05, 08, 09, 10, 11, 12 | P2 | AC-11 `Chờ Q-05` |
| AC-13, 14, 15, 24, 38, 39, 40, 44 | P4 | AC-38, 39, 40, 44 là **Admin** (seed §3.5 C); AC-24 là **nhân sự** (G46 / G49) |
| AC-16 | **P4** (chip: 2 chip đầu, `+1`) + **P5** (popover: thứ tự, chấm xanh / đỏ, không đổi theo trạng thái) | tách 2 vế, Trace cùng AC-16 |
| AC-17 | **P6** | vùng nhìn 5 dòng + scrollbar + click dòng 6 |
| AC-18, 19, 20, 21, 22 | P5 | AC-21, 22 tự dựng + khôi phục |
| AC-29, 30, 31, 32, 33, 35 | P6 | |
| AC-36, 37, 41, 42, 43, 45 | P3 | AC-41, 42 vế "lần tìm tiếp theo" `Chờ Q-04` |

### 7.2 Ghi chú cho writer — các điểm bài học brief §8 (bắt buộc)
1. **Trace / GA:** case nhắc `GA-nn` ở Expected hoặc Note thì **cột Trace phải có GA đó** (lỗi hay gặp nhất ở review đợt 1). Trace dùng đúng mã intake (BR-01…BR-19, AC-01…AC-45) + `GA-nn` + dòng nguồn `ZTN:<dòng>`.
2. **Nhóm A vs B:** vế tài liệu **đã khẳng định** (kể cả BR không có AC: BR-14 về đầu, BR-18 không tooltip / không nhãn chữ, BR-05 dùng dữ liệu đã lưu) → **nhóm A**, Expected đúng chữ. Nhóm B chỉ cho phần phụ thuộc Q hoặc chỉ đo được (không gọi Hub qua network log, a11y, perf). Mỗi case **nhóm A có `Evidence:` ở Note**; **nhóm B** có `Ưu tiên` + "Loại: QA bổ sung".
3. **Thứ tự / số lượng / gộp dòng:** Expected phải **tính được từ seed §3.5–3.6** — nêu **tên nhóm, thứ tự, chip, `+N`, tổng** cụ thể. Quy tắc so chữ chưa chốt (giữa từ Q-18; cache 30 giây Q-04) → vế đó `Chờ Q`, **không tự chọn cách hiểu**; chia case sao cho vế đã chốt vẫn là nhóm A.
4. **Đo thời gian / đồng thời** (AC-21, 28, 41, 42, AC-38 trên nhiều cửa sổ): **quan sát đồng thời** (hai cửa sổ cạnh nhau hoặc quay màn hình có đồng hồ), không chuyển tab tuần tự.
5. **Case có tiền điều kiện state do case khác dựng → tự dựng + tự khôi phục** (rời nhóm G14, đổi tên G17, gỡ phân công G70 / G99, mất quyền G100, đổi vai ADM-T, ngắt / nối ZA-07). Ghi **Postcondition**.
6. **Seed / tên nhân vật dùng ở Expected phải có tên cụ thể** (§3.5 đã có); không placeholder, không tự thêm / sửa seed.
7. **Case bảo mật (XSS / injection / API):** mô tả **bằng lời** ("chuỗi có thẻ script", "gọi trực tiếp API tìm kiếm bằng token nhân sự…"), **KHÔNG viết payload nguyên dạng** (brief §5).
8. **Danh sách CẤM brief §5:** không nạp `qa-testcase-mobile`; không đọc `ZALO-OTP-2.md`, `G032.md` (test case), `NR-SUPPORT-01-S2.md`, `_parts/EPIC-WS-US1-*.md`, `TP-G032.md`, `TP-EPIC-WS-US1.md`, `INTAKE-G032.md`, `wiki/qa/_backup/`, `tailieu/12-new-request-*.md`, `tailieu/luong-dong-bo-gopany.html`. Script tạm: dùng **thư mục con riêng** `/tmp/claude-1001/s/010774706121/scratchpad/<việc>_TNCH/`.
9. **Chip tên nguồn:** nhận diện bằng mã `ZA-nn` kèm tên nguồn "hiển thị theo quy tắc rút gọn hiện hành"; **không** khẳng định chữ chip với TK tên dài (ZA-01, ZA-06) ngoài case `Chờ Q-06`.
10. **OOS:** chỉ viết case **phủ định** cho OOS-01 (tên gốc khi đã gợi nhớ), OOS-02 (tìm theo SĐT thành viên), OOS-03 / 04 (không đổi popup Nhóm chung, không gộp hội thoại / phân công); không viết case chức năng.
11. **Admin ≠ trưởng nhóm Zalo** (BR-16, ZTN:39): Pre-condition ghi rõ "Admin workspace"; ít nhất 1 case chứng minh trưởng nhóm Zalo **không** tự thành Admin.
12. **Không độn case:** mỗi case một lý do (ô decision table / AC / biên / Q). Gần trùng giữa Admin và nhân sự chỉ giữ khi seed khác nhau cho kỳ vọng khác nhau.

## Lịch sử cập nhật
- 2026-12-17: tạo test plan (Phase 2, run /qa-orchestrator OUTLINE-1712, đợt 2, dòng Z06). Lane high-risk, hard gate security-test. 6 part (P1–P6), dải ID 001–070 / 101–170 / 201–270 / 301–370 / 401–470 / 501–560. Bổ sung Q-17…Q-20, GA-13, GA-14.
- 2026-12-18 (lần 1): đồng bộ sau Phase 3 (file gộp 219 case, A180 / B39, Chờ 22) + review loop 0 (94 pass / nghiêm 82). §3.3 quy tắc TK nguồn là thành viên nhóm (Q-22) + ZA-X9 / GX9 TK đã xoá liên kết (BR-03); §3.5 G04 thêm "ZA-01 là trưởng nhóm Zalo" ([TNCH_060]), G81 bỏ màu chip, thêm bộ D (G110–G112 AC-40 không cần tên theo nguồn — phụ thuộc Q-22(a); G113 / G114 GA-04; G115 đối chứng; GP01…GP60 perf [TNCH_221]); §3.6 T3 `Oa` → `Ki` (+ T3b ghi tập tự tính cho `Oa`), T8a `Gia Huy` ghi tập tự tính NS1 8 dòng / ADM1 12 dòng (vế đầy đủ `Chờ Q-22(a)`; chọn không đổi tên TK nguồn), T22 / T23 bỏ "chip đỏ / xanh" (Q-30), T39 → G72 → G71 → G70, thêm T42–T46; §3.7 PP5 `a` → ` 8 `; §3.8 sửa câu "tên TK nguồn không được tìm ở ô chính", thêm bảng từ khoá Phase 3 tự tính + kết quả kiểm seed bổ sung (0 từ khoá cũ lệch); §4 Entry seed mới, Exit hiện trạng 40 / 45 AC + Chờ thêm Q-19 / Q-21 / Q-22; §5 bỏ "AC-03/12/34 trên seed không Chờ (GA-13)" (GA-13 / GA-14 chưa duyệt), Q-17 "Chặn nhóm" (AC-03, 12, 34, 40), Q-19 chặn, thêm Q-21…Q-35 + rủi ro seed vênh; §6 đường dẫn file gộp / ID-MAP / review; §7.0 số thực tế. Script tự tính: `/tmp/claude-1001/s/010774706121/scratchpad/tp_tnch/seed.py` (tạm, không lưu repo).
- 2026-12-18 (lần 2): đồng bộ sau khi writer vá MF / SF review, thêm 5 case cho seed bổ sung (A [TNCH_181]–[TNCH_184], B [TNCH_224]) và đổi số nhóm B cũ 181–219 → 185–223 (+4). Mọi ID nhóm B trong TP đổi sang số mới (kể cả dòng lịch sử lần 1: perf [TNCH_217] → [TNCH_221]). §3.3 / §3.5 D / §3.6 T42–T46 ghi ID case (T42a không case riêng); §4 Exit Chờ 23; §5 GA-13 / GA-14 "Hồng chốt chưa duyệt, gửi BA", Q-22 thêm [TNCH_181], thêm **Q-36** (huỷ liên kết = Xoá?, không chặn), Q-07 trỏ [TNCH_182] / [TNCH_224]; §6 224 case + ID-MAP mục mới + review "94 pass (Hồng nhận cách chấm 18/12)"; §7.0 thêm dòng bổ sung 18/12, tổng A184 / B40, Chờ 23, Category mới, hard gate A 46 / B 7.
