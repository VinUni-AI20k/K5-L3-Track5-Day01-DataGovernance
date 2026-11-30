# Báo cáo nhóm · Mổ xẻ một sự cố

Chép tệp này thành `capstone/<ten-nhom>/REPORT.md` rồi thay mọi dấu "…" bằng nội dung của nhóm. Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** HD
- **Thành viên:** Nguyễn Văn Hùng (2A202603816); Phạm Duy Đức (2A202603611)
- **Ca được giao:** Robodebt

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** sự cố xảy ra vì quyết định nào chưa ai ra? …
- **Con số đáng chú ý nhất:** thiệt hại hoặc độ trễ phát hiện, kèm khoảng ước đoán. …
- **Đề nghị:** chức danh nào phê duyệt kiểm soát nào, trước ngày nào. …

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| 06/11/2014 | **Cảnh báo trước triển khai:** thử nghiệm 229 hồ sơ cho thấy khi dùng thu nhập bình quân, 55,9% khoản nợ cao hơn và 39,3% thấp hơn cách tính gốc. | Phó giám đốc phụ trách tuân thủ khách hàng tại DHS phát hiện qua kết quả phân tích và gửi cho cấp quản lý. | [Royal Commission, Báo cáo 2023, chương 3, tr. 43](https://www.royalcommission.gov.au/robodebt/report) (mục “The Department of Human Services analysis and red flags”). |
| 18/12/2014 | **Cảnh báo pháp lý:** bộ phận pháp lý DSS nêu tính thu nhập trung bình không xác định được thu nhập thực theo từng kỳ, không có cơ sở pháp lý như đề xuất. Chưa có bằng chứng rõ ràng rằng toàn bộ tư vấn này đã được chuyển cho DHS. | Luật sư thuộc Bộ Dịch vụ Xã hội (DSS). | [Royal Commission, Báo cáo 2023, chương 3, tr. 42](https://www.royalcommission.gov.au/robodebt/report). |
| 07/2015 | **Bắt đầu triển khai:** chương trình Robodebt bắt đầu phát sinh các khoản nợ dựa vào thông tin thu nhập ATO được bình quân hóa. | Cơ quan thực thi trợ cấp của Úc (DHS). | [Services Australia, “Information about Robodebt”, mục “What are robodebts”](https://www.servicesaustralia.gov.au/information-about-robodebt). |
| 19/11/2019 | **Chấm dứt cách tính gây vấn đề:** thông báo ngừng sử dụng duy nhất thu nhập ATO bình quân để xác lập khoản nợ; không đồng nghĩa đã sửa xong toàn bộ khoản nợ cũ. | Bộ trưởng phụ trách Dịch vụ Chính phủ Úc công bố quyết định. | [Royal Commission, Báo cáo 2023, chương 9, tr. 317](https://www.royalcommission.gov.au/robodebt/report); [Services Australia](https://www.servicesaustralia.gov.au/information-about-robodebt). |
| 29/05/2020–30/06/2020 | Công bố hoàn trả các khoản đã thu theo phương pháp trên (29/05); chương trình đóng hoàn toàn (30/06). | Cơ quan quản lý chương trình và cơ quan thực thi trợ cấp. | [Royal Commission, Báo cáo 2023, chương 9, tr. 317](https://www.royalcommission.gov.au/robodebt/report). |

**Mốc phát hiện và thời gian vận hành:** Rủi ro đã được nhận diện **trước khi triển khai** (2014), nên không thể gọi 2019 là “lần đầu phát hiện”. Từ khi chương trình bắt đầu (07/2015) đến lúc ngừng dùng dữ liệu bình quân làm căn cứ duy nhất (11/2019) là khoảng **4 năm 4 tháng**; đây là thời gian tiếp tục vận hành, **không phải độ trễ phát hiện lần đầu**.

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Robodebt dùng thu nhập năm được bình quân hóa để tự động xác định các khoản nợ trợ cấp theo kỳ, dẫn đến nhiều khoản nợ không có cơ sở pháp lý và phải hủy/hoàn trả. | `docs/ho-so-ca/robodebt.md`, mục “Sự kiện”; Royal Commission (2023), phần Giới thiệu, tr. v và chương 3, tr. 42. |
| 2 | Lỗi gì tồn tại? | Dùng thu nhập bình quân năm như bằng chứng về **thu nhập thực tế theo từng kỳ hai tuần**, trong khi cách tính trợ cấp phải dựa trên thu nhập đúng kỳ; chênh lệch dữ liệu không đủ chứng minh phát sinh nợ. | Royal Commission (2023), chương 3, tr. 42–43; `docs/ho-so-ca/robodebt.md`, mục “Sự kiện”. |
| 3 | Ai đã thấy, khi nào? | **Trước khi triển khai**, Phó giám đốc thuộc nhánh Tuân thủ khách hàng (DHS) đã gửi kết quả thử nghiệm sai lệch ngày **06/11/2014**; các luật sư DSS hoàn tất ý kiến pháp lý cảnh báo ngày **18/12/2014**. Chưa có bằng chứng chắc chắn DSS đã chuyển nguyên ý kiến đó cho DHS lúc ấy. | Royal Commission (2023), chương 3, tr. 42–43: thư 06/11/2014, tư vấn 18/12/2014 và nhận định về việc truyền đạt tư vấn. |
| 4 | Quyết định nào đã không được ra? | **Quyết định quản trị bị thiếu:** Không cho phép ban hành nợ tự động bằng cách bình quân thu nhập năm **khi chưa có căn cứ pháp lý và dữ liệu thu nhập đúng từng kỳ**; nếu kiểm tra không đạt thì phải dừng triển khai/đình chỉ cách tính và yêu cầu thẩm định lại. Đây là quyết định phê duyệt chính sách và phương pháp, không chỉ là sửa công thức phần mềm. | Royal Commission (2023), chương 3, tr. 42–43: cảnh báo pháp lý và sai lệch kiểm thử từ 2014; mục khuyến nghị 15.1–15.2 và 17.1 tại trang báo cáo chính thức. |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | **Owner – Secretary, Department of Human Services (DHS)** (người đứng đầu cơ quan triển khai): cần chịu trách nhiệm giải trình về việc cho phép vận hành và dừng phương pháp gây rủi ro; phải yêu cầu bộ phận pháp lý DSS xác nhận căn cứ trước khi ký. Đây là **phân vai nhóm đề xuất** cho quyết định, không khẳng định chức danh này đã được giao làm Data Owner trong lịch sử. | Royal Commission (2023), chương 2, tr. 25–26 (DHS xây dựng và triển khai, DSS phụ trách tư vấn chính sách/pháp luật); chương 3, tr. 42 (cảnh báo pháp lý). |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | … | … |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | … | … |

## Phần B · Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Chặn tính nợ khi thiếu căn cứ thu nhập theo từng kỳ và phê duyệt pháp lý |
| Đặt ở đâu | Khâu xác lập khoản nợ tự động, trước khi phát hành thông báo nợ; kiểm tra lại khi đổi phương pháp. |
| Ngưỡng hoặc điều kiện | **0 khoản nợ** được phát hành nếu chỉ có thu nhập ATO bình quân mà thiếu chứng cứ thu nhập thực theo từng kỳ; chỉ chạy phiên bản quy tắc đã được phê duyệt pháp lý. |
| Người ký (một chức danh) | Secretary, Department of Human Services (DHS) – người đứng đầu cơ quan triển khai (vai trò phê duyệt đề xuất). |
| Tự động thế nào | Hệ thống kiểm tra trường dữ liệu chứng minh thu nhập từng kỳ và mã phiên bản quy tắc đã được duyệt; thiếu một trong hai thì chặn phát hành, ghi cảnh báo để rà soát thủ công. |
| Bằng chứng để lại | Log kiểm tra từng hồ sơ, nguồn thu nhập theo kỳ, phiên bản quy tắc, thời gian chặn/phê duyệt và bản ghi ký duyệt. |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | **Minh họa giả định, không phải số liệu thực:** chi phí vận hành rà soát 100 AUD/lần × 52 lần/năm = 5.200 AUD/năm; xác suất xảy ra lỗi nghiêm trọng nếu không kiểm soát 1%/năm × thiệt hại giả định 1 triệu AUD/sự cố = 10.000 AUD/năm. Theo giả định này có lợi (10.000 > 5.200 AUD), **chưa tính chi phí phát triển ban đầu**. Cần thay giả định bằng ước tính có nguồn trước khi kết luận chính thức. |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không | … |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không | … |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

…

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| … | … | … | … |
