# ID-MAP — CR-TIN-GHIM-LIEN-KET (gộp part P1 + P2)

Bước gộp /qa-orchestrator ngày 17/12/2026. File chính: `wiki/qa/test-cases/CR-TIN-GHIM-LIEN-KET.md`.
Quy tắc đánh số lại: nhóm A trước (P1 rồi P2), nhóm B sau (P1 rồi P2) → `[TGLK_001]`…`[TGLK_068]`. Mọi tham chiếu chéo ID trong case (Precondition, Data, Note, ma trận) đã đổi theo bảng này.

> **Lưu ý (17/12, sau review):** cột "ID mới" ở mục Tóm tắt dải, Bảng ID cũ → mới và Case loại trùng là **ID lúc gộp** (68 case). Sau REVIEW 91.33 file chính có 69 case: thêm [TGLK_046] nhóm A, nhóm B dời +1. ID **hiện hành** xem mục **Đổi số sau review 17/12** cuối file.

## Tóm tắt dải

| Part | Nhóm | ID cũ | ID mới | Số case |
| --- | --- | --- | --- | ---: |
| P1 (liên kết) | A | `TGLK_001`–`TGLK_027` | [TGLK_001]→[TGLK_027] | 27 |
| P2 (toast + regression) | A | `TGLK_101`–`TGLK_118` | [TGLK_028]→[TGLK_045] | 18 |
| P1 (liên kết) | B | `TGLK_028`–`TGLK_042` | [TGLK_046]→[TGLK_060] | 15 |
| P2 (toast + regression) | B | `TGLK_119`–`TGLK_126` | [TGLK_061]→[TGLK_068] | 8 |
| **Tổng** | | 68 | 68 | **68** |

## Bảng ID cũ → mới

| ID cũ (part) | Part | Nhóm | ID mới | Purpose |
| --- | --- | --- | --- | --- |
| `TGLK_001` | P1 | A | [TGLK_001] | URL bắt đầu bằng `http://` hiển thị thành liên kết có màu và gạch chân |
| `TGLK_002` | P1 | A | [TGLK_002] | URL bắt đầu bằng `https://` hiển thị thành liên kết có màu và gạch chân |
| `TGLK_003` | P1 | A | [TGLK_003] | Địa chỉ viết ngắn `www.…` hiển thị thành liên kết có màu và gạch chân |
| `TGLK_004` | P1 | A | [TGLK_004] | Địa chỉ viết ngắn `zalo.me/g/…` hiển thị thành liên kết có màu và gạch chân |
| `TGLK_005` | P1 | A | [TGLK_005] | Hai URL cùng một dòng thành hai liên kết riêng, chữ nối giữa giữ nguyên |
| `TGLK_006` | P1 | A | [TGLK_006] | Tin nhiều dòng: chữ, dấu câu ngoài URL và ngắt dòng giữ nguyên cách hiển thị |
| `TGLK_007` | P1 | A | [TGLK_007] | Dấu `,` và `.` đứng ngay sau URL nằm ngoài liên kết |
| `TGLK_008` | P1 | A | [TGLK_008] | URL đứng riêng một dòng và URL ở cuối nội dung vẫn thành liên kết |
| `TGLK_009` | P1 | A | [TGLK_009] | Nội dung chỉ có văn bản, không URL, hiển thị dạng văn bản |
| `TGLK_010` | P1 | A | [TGLK_010] | Chuỗi có dấu chấm giống số, ngày, dấu lửng không bị nhận nhầm là liên kết |
| `TGLK_011` | P1 | A | [TGLK_011] | Click lần lượt URL `http://`, `https://`, `www.…` mở đúng địa chỉ tương ứng trong tab mới |
| `TGLK_012` | P1 | A | [TGLK_012] | Click `zalo.me/g/…` mở đúng địa chỉ trong tab mới |
| `TGLK_013` | P1 | A | [TGLK_013] | URL có đủ đường dẫn, tham số và phần sau `#` mở nguyên vẹn |
| `TGLK_014` | P1 | A | [TGLK_014] | URL chỉ có tham số và URL chỉ có `#` đều mở đúng, không thêm phần thừa |
| `TGLK_015` | P1 | A | [TGLK_015] | URL có ký tự mã hóa phần trăm (tiếng Việt, khoảng trắng) mở đúng địa chỉ |
| `TGLK_016` | P1 | A | [TGLK_016] | Click vào dấu câu hoặc chữ ngoài URL không mở tab mới |
| `TGLK_017` | P1 | A | [TGLK_017] | Hai URL sát nhau cùng dòng: mỗi liên kết mở đúng địa chỉ của chính nó |
| `TGLK_018` | P1 | A | [TGLK_018] | Mở URL có đường dẫn + tham số rồi quay lại: popup còn mở đúng vị trí cuộn (giữa nội dung) |
| `TGLK_019` | P1 | A | [TGLK_019] | Click liên kết khi popup đã cuộn tới cuối: sau khi quay lại vẫn ở cuối, không nhảy về đầu |
| `TGLK_020` | P1 | A | [TGLK_020] | Click hai liên kết liên tiếp ở hai vị trí cuộn khác nhau: popup luôn còn mở và giữ vị trí lần click gần nhất |
| `TGLK_021` | P1 | A | [TGLK_021] | URL trong mô tả tin ảnh thành liên kết và mở đúng địa chỉ |
| `TGLK_022` | P1 | A | [TGLK_022] | URL trong mô tả tin video xử lý như mô tả tin ảnh |
| `TGLK_023` | P1 | A | [TGLK_023] | URL trong tin ghim đã thu hồi vẫn thành liên kết và mở đúng địa chỉ |
| `TGLK_024` | P1 | A | [TGLK_024] | URL trong tin ghim đã xóa vẫn thành liên kết và mở đúng địa chỉ |
| `TGLK_025` | P1 | A | [TGLK_025] | Tin ghim văn bản cũ (ghim trước triển khai): mở popup thấy URL bấm được ngay |
| `TGLK_026` | P1 | A | [TGLK_026] | Tin ghim ảnh cũ có mô tả chứa URL: URL bấm được ngay |
| `TGLK_027` | P1 | A | [TGLK_027] | Tin ghim cũ và tin ghim mới cùng nội dung hiển thị và hoạt động giống nhau |
| `TGLK_101` | P2 | A | [TGLK_028] | Sao chép tin văn bản thành công → toast TOAST-01 hiện khi popup còn mở |
| `TGLK_102` | P2 | A | [TGLK_029] | Sao chép tin nhiều dòng → dán ra đủ văn bản, URL và ký tự xuống dòng |
| `TGLK_103` | P2 | A | [TGLK_030] | Trình duyệt từ chối ghi bộ nhớ tạm → toast TOAST-02 đúng chữ |
| `TGLK_104` | P2 | A | [TGLK_031] | Sau TOAST-02 popup vẫn mở và icon Sao chép bấm lại được |
| `TGLK_105` | P2 | A | [TGLK_032] | Thất bại rồi khôi phục quyền, thử lại → TOAST-01 và dán ra đủ nội dung |
| `TGLK_106` | P2 | A | [TGLK_033] | Sao chép tin tệp → toast Thành công và dán ra đúng tên tệp |
| `TGLK_107` | P2 | A | [TGLK_034] | Sao chép tin ảnh có mô tả chứa URL → toast Thành công và dán ra đúng mô tả |
| `TGLK_108` | P2 | A | [TGLK_035] | Sao chép tin ghim đã thu hồi còn nội dung → toast Thành công |
| `TGLK_109` | P2 | A | [TGLK_036] | Sao chép tin ghim đã xóa còn nội dung → toast Thành công |
| `TGLK_110` | P2 | A | [TGLK_037] | Bấm Sao chép lần hai sau khi toast đã ẩn → toast hiện lại |
| `TGLK_111` | P2 | A | [TGLK_038] | Sao chép tin có URL viết ngắn → dán ra đúng chữ gốc, không thêm tiền tố |
| `TGLK_112` | P2 | A | [TGLK_039] | Sao chép tin có URL tiếng Việt, ký tự mã hóa → dán ra nguyên vẹn từng ký tự |
| `TGLK_113` | P2 | A | [TGLK_040] | Ảnh/video không text: icon Sao chép vẫn disabled, bấm không có toast |
| `TGLK_114` | P2 | A | [TGLK_041] | Click liên kết rồi đóng popup bằng icon X → giữ vị trí cuộn và nội dung đang soạn |
| `TGLK_115` | P2 | A | [TGLK_042] | Click liên kết rồi đóng popup bằng nút Đóng → giữ vị trí cuộn và nội dung đang soạn |
| `TGLK_116` | P2 | A | [TGLK_043] | Click liên kết rồi đóng popup bằng click lớp phủ → chỉ đóng popup, không kích hoạt màn phía sau |
| `TGLK_117` | P2 | A | [TGLK_044] | Click liên kết rồi đóng popup bằng phím Esc → giữ vị trí cuộn và nội dung đang soạn |
| `TGLK_118` | P2 | A | [TGLK_045] | Click liên kết, Sao chép và cuộn trong popup → màn phía sau không bị kích hoạt |
| `TGLK_028` | P1 | B | [TGLK_046] | Domain trần không có `www.` (`example.com`, `cand.vn`) có thành liên kết không |
| `TGLK_029` | P1 | B | [TGLK_047] | Giao thức viết hoa lẫn thường (`HTTPS://`, `Http://`, `WWW.`) có thành liên kết không |
| `TGLK_030` | P1 | B | [TGLK_048] | Email, địa chỉ IP, `localhost` không có giao thức có thành liên kết không |
| `TGLK_031` | P1 | B | [TGLK_049] | Địa chỉ dùng scheme khác (`ftp://`, `mailto:`, scheme chạy mã trình duyệt) có thành liên kết không và có chạy mã không |
| `TGLK_032` | P1 | B | [TGLK_050] | Dấu `;` `:` `!` `?` đứng sát sau URL thuộc URL hay tách ra ngoài |
| `TGLK_033` | P1 | B | [TGLK_051] | URL nằm trong ngoặc hoặc dấu nháy: ngoặc đóng và dấu nháy thuộc URL hay tách ra |
| `TGLK_034` | P1 | B | [TGLK_052] | Dấu `…` và ký tự `?` `#` `&` `%` ở cuối URL thuộc URL hay tách ra |
| `TGLK_035` | P1 | B | [TGLK_053] | URL rất dài không có khoảng trắng: ghi cách hiển thị và địa chỉ mở ra |
| `TGLK_036` | P1 | B | [TGLK_054] | Tên tệp có dạng URL trong tin tệp: ghi hành vi hiển thị và khi bấm |
| `TGLK_037` | P1 | B | [TGLK_055] | Tên người gửi chứa URL ở dòng "Từ {Tên}": ghi hành vi hiển thị và khi bấm |
| `TGLK_038` | P1 | B | [TGLK_056] | URL trong tin chuyển tiếp: ghi hành vi hiển thị và khi bấm |
| `TGLK_039` | P1 | B | [TGLK_057] | Ctrl/Cmd + click, chuột giữa và chuột phải trên liên kết: ghi hành vi |
| `TGLK_040` | P1 | B | [TGLK_058] | Tab mới mở từ liên kết có tách khỏi tab Zalo Chat không |
| `TGLK_041` | P1 | B | [TGLK_059] | Dùng bàn phím: Tab tới liên kết, thấy tiêu cự, Enter mở tab mới |
| `TGLK_042` | P1 | B | [TGLK_060] | Liên kết vẫn phân biệt được với văn bản khi không dựa vào màu |
| `TGLK_119` | P2 | B | [TGLK_061] | Đo vị trí, hình thức, thời lượng của toast trong popup |
| `TGLK_120` | P2 | B | [TGLK_062] | Bấm Sao chép liên tiếp nhanh → quan sát cách hiển thị toast |
| `TGLK_121` | P2 | B | [TGLK_063] | Đóng popup ngay khi toast đang hiện → toast còn hay mất |
| `TGLK_122` | P2 | B | [TGLK_064] | Đổi quyền Bộ nhớ tạm qua lại giữa các lần sao chép → toast khớp kết quả từng lần |
| `TGLK_123` | P2 | B | [TGLK_065] | Mất mạng khi popup đang mở rồi bấm Sao chép → toast thuộc loại nào |
| `TGLK_124` | P2 | B | [TGLK_066] | a11y: dùng bàn phím đến icon Sao chép và nhãn đọc màn hình của icon, toast |
| `TGLK_125` | P2 | B | [TGLK_067] | Dán nội dung sao chép vào trình soạn có định dạng → có thành liên kết định dạng không |
| `TGLK_126` | P2 | B | [TGLK_068] | Tin có chuỗi giống thẻ script cạnh URL → hiển thị như văn bản, URL vẫn là liên kết, sao chép dán ra nguyên chuỗi |

## Case loại trùng

Không có (0 case). Đã rà theo cùng mục đích + bước giữa 2 part:

| Cặp đã rà | Kết luận |
| --- | --- |
| `TGLK_018`–`TGLK_020` (P1, BR-03: popup còn mở + giữ cuộn sau click) ↔ `TGLK_114`–`TGLK_118` (P2, regression đóng popup X / Đóng / lớp phủ / Esc, không kích hoạt màn sau) | Giữ cả hai: P2 dùng bước click liên kết làm tiền đề nhưng kỳ vọng chính là cách đóng popup + giữ cuộn khung chat + nội dung đang soạn (BR-06, `CRLS:58`); P1 không có case đóng popup. Bốn case đóng popup kiểm bốn cách đóng khác nhau |
| `TGLK_015` (P1, mở URL mã hóa, F12-mã hóa) ↔ `TGLK_112` (P2, sao chép URL tiếng Việt, F12-B) | Giữ cả hai: khác thao tác (mở vs sao chép) và khác fixture. Đã sửa Note `TGLK_112` (cũ ghi "phần mở link của F12-B kiểm ở P1" — không đúng, P1 mở F12-mã hóa) |
| `TGLK_023`/`TGLK_024` (P1, liên kết trong tin thu hồi/xóa, F06/F07) ↔ `TGLK_108`/`TGLK_109` (P2, toast sao chép tin thu hồi/xóa, F14-TH/F14-XÓA) | Giữ cả hai: khác BR (BR-01/02 vs BR-04) |
| `TGLK_041` (P1, Tab/Enter tới liên kết) ↔ `TGLK_124` (P2, Tab tới icon Sao chép, nhãn icon, toast) | Giữ cả hai: khác phần tử được kiểm |
| `TGLK_031` (P1, scheme chạy mã trên liên kết) ↔ `TGLK_126` (P2, chuỗi dạng thẻ script cạnh URL) | Giữ cả hai: khác rủi ro (liên kết hoá scheme lạ vs hiển thị văn bản thô) |

## Mã câu hỏi tạm → chính thức

| Mã tạm | Mã chính thức | Case liên quan (ID hiện hành, sau review 17/12) |
| --- | --- | --- |
| Q-P1-01 | Q-09 | [TGLK_011], [TGLK_012] |
| Q-P1-02 | Q-10 | [TGLK_001], [TGLK_061] |
| Q-P2-01 | Q-11 | [TGLK_068] |
| Q-P2-02 | Q-12 | [TGLK_030]→[TGLK_032], [TGLK_065] |

## Đổi số sau review 17/12

Dọn SF/nit theo `wiki/qa/reviews/REVIEW-CR-TIN-GHIM-LIEN-KET.md` (gate pass 91.33). SF-2: vế "bấm URL rất dài, địa chỉ mở đủ ký tự" (BR-02, `ZTG:49`) tách khỏi case B lúc gộp [TGLK_053] thành case nhóm A mới, đặt cuối nhóm A → [TGLK_046]; cả nhóm B dời +1. Nhóm A [TGLK_001]→[TGLK_045] giữ nguyên số. Tổng 68 → 69 (A 45 → 46, B 23 giữ nguyên).

| Nhóm | ID lúc gộp | ID hiện hành | Số case |
| --- | --- | --- | ---: |
| A | [TGLK_001]→[TGLK_045] | [TGLK_001]→[TGLK_045] (không đổi) | 45 |
| A (mới) | — (tách từ [TGLK_053] lúc gộp, part P1 `TGLK_035`) | [TGLK_046] | 1 |
| B | [TGLK_046]→[TGLK_068] | [TGLK_047]→[TGLK_069] | 23 |
| **Tổng** | 68 | 69 | **69** |

| ID lúc gộp | ID part | Nhóm | ID hiện hành | Purpose hiện hành |
| --- | --- | --- | --- | --- |
| — | (tách từ `TGLK_035` P1) | A | [TGLK_046] | URL rất dài không khoảng trắng: bấm liên kết mở đủ toàn bộ đường dẫn trong tab mới |
| [TGLK_046] | `TGLK_028` P1 | B | [TGLK_047] | Domain trần không có `www.` (`example.com`, `cand.vn`) có thành liên kết không |
| [TGLK_047] | `TGLK_029` P1 | B | [TGLK_048] | Giao thức viết hoa lẫn thường (`HTTPS://`, `Http://`, `WWW.`) có thành liên kết không |
| [TGLK_048] | `TGLK_030` P1 | B | [TGLK_049] | Email, địa chỉ IP, `localhost` không có giao thức có thành liên kết không |
| [TGLK_049] | `TGLK_031` P1 | B | [TGLK_050] | Địa chỉ dùng scheme khác (`ftp://`, `mailto:`, scheme chạy mã trình duyệt) có thành liên kết không và có chạy mã không |
| [TGLK_050] | `TGLK_032` P1 | B | [TGLK_051] | Dấu `;` `:` `!` `?` đứng sát sau URL thuộc URL hay tách ra ngoài |
| [TGLK_051] | `TGLK_033` P1 | B | [TGLK_052] | URL nằm trong ngoặc hoặc dấu nháy: ngoặc đóng và dấu nháy thuộc URL hay tách ra |
| [TGLK_052] | `TGLK_034` P1 | B | [TGLK_053] | Dấu `…` và ký tự `?` `#` `&` `%` ở cuối URL thuộc URL hay tách ra |
| [TGLK_053] | `TGLK_035` P1 | B | [TGLK_054] | URL rất dài không có khoảng trắng: ghi cách hiển thị trong popup (vế mở địa chỉ đã tách sang [TGLK_046]) |
| [TGLK_054] | `TGLK_036` P1 | B | [TGLK_055] | Tên tệp có dạng URL trong tin tệp: ghi hành vi hiển thị và khi bấm |
| [TGLK_055] | `TGLK_037` P1 | B | [TGLK_056] | Tên người gửi chứa URL ở dòng "Từ {Tên}": ghi hành vi hiển thị và khi bấm |
| [TGLK_056] | `TGLK_038` P1 | B | [TGLK_057] | URL trong tin chuyển tiếp: ghi hành vi hiển thị và khi bấm |
| [TGLK_057] | `TGLK_039` P1 | B | [TGLK_058] | Ctrl/Cmd + click, chuột giữa và chuột phải trên liên kết: ghi hành vi |
| [TGLK_058] | `TGLK_040` P1 | B | [TGLK_059] | Tab mới mở từ liên kết có tách khỏi tab Zalo Chat không |
| [TGLK_059] | `TGLK_041` P1 | B | [TGLK_060] | Dùng bàn phím: Tab tới liên kết, thấy tiêu cự, Enter mở tab mới |
| [TGLK_060] | `TGLK_042` P1 | B | [TGLK_061] | Liên kết vẫn phân biệt được với văn bản khi không dựa vào màu |
| [TGLK_061] | `TGLK_119` P2 | B | [TGLK_062] | Đo vị trí, hình thức, thời lượng của toast trong popup |
| [TGLK_062] | `TGLK_120` P2 | B | [TGLK_063] | Bấm Sao chép liên tiếp nhanh → quan sát cách hiển thị toast |
| [TGLK_063] | `TGLK_121` P2 | B | [TGLK_064] | Đóng popup ngay khi toast đang hiện → toast còn hay mất |
| [TGLK_064] | `TGLK_122` P2 | B | [TGLK_065] | Đổi quyền Bộ nhớ tạm qua lại giữa các lần sao chép → toast khớp kết quả từng lần |
| [TGLK_065] | `TGLK_123` P2 | B | [TGLK_066] | Mất mạng khi popup đang mở rồi bấm Sao chép → toast thuộc loại nào |
| [TGLK_066] | `TGLK_124` P2 | B | [TGLK_067] | a11y: dùng bàn phím đến icon Sao chép và nhãn đọc màn hình của icon, toast |
| [TGLK_067] | `TGLK_125` P2 | B | [TGLK_068] | Dán nội dung sao chép vào trình soạn có định dạng → có thành liên kết định dạng không |
| [TGLK_068] | `TGLK_126` P2 | B | [TGLK_069] | Tin có chuỗi giống thẻ script cạnh URL → hiển thị như văn bản, URL vẫn là liên kết, sao chép dán ra nguyên chuỗi |
