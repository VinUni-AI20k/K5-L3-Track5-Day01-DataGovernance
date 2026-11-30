# BÀI LÀM CÁ NHÂN - VÒNG 1 VÀ VÒNG 2

**Môn/lab:** Data Governance - Track 5 · Day 01  
**Ngữ cảnh:** CaseCo (tình huống giả lập)  
**Người thực hiện:** Nguyễn Văn Hùng

> **Căn cứ:** `docs/handouts/01-ho-so-caseco.md`, `02-vong-1-ai-quyet-dinh.md` và `03-vong-2-mau-raci.md`

## Vòng 1 - Ai quyết định?

**Yêu cầu:** Với mỗi tình huống, xác định (a) quyết định nằm bên trong, (b) thuộc *Governance* (G) hay *Management* (M), (c) ai nên quyết định.

| # | Thẻ / tình huống | (a) Quyết định bên trong | (b) G hay M | (c) Ai nên quyết |
|---|---|---|---|---|
| **1** | Data Engineering muốn đổi tên một cột trong bảng giá cước cho thống nhất cách đặt tên trong kho dữ liệu. | Có thể đổi tên cột kỹ thuật theo quy ước hiện hành mà không đổi ý nghĩa dữ liệu hoặc làm hỏng hệ thống đang dùng không? | **M** nếu chỉ thực thi quy ước đã có. **G** nếu phải đặt/sửa chuẩn dữ liệu hoặc phê duyệt thay đổi ảnh hưởng nghiệp vụ. | **Data Engineering** quyết định cách triển khai kỹ thuật trong phạm vi đã duyệt; **Trưởng khối Vận hành** phê duyệt nếu thay đổi ảnh hưởng định nghĩa hoặc việc sử dụng bảng giá. |
| **2** | Đối tác bảo hiểm xin dữ liệu chuyến đi để thiết kế gói bảo hiểm. | Có cho phép chia sẻ dữ liệu chuyến đi của khách với đối tác, trong phạm vi và mục đích nào không? | **G** chịu trách nhiệm | **Trưởng khối Vận hành** *(đề xuất làm người chịu trách nhiệm về dữ liệu chuyến đi)*, sau khi tham vấn bộ phận phụ trách bảo vệ dữ liệu cá nhân và kiểm tra căn cứ chia sẻ. |
| **3** | Data Engineering xóa log ứng dụng trên 2 năm; thời hạn 2 năm do chính nhóm này chọn. | Ai có quyền ấn định thời hạn lưu log, và thời hạn lưu/xóa hợp lệ là bao lâu? | **G** đối với quy tắc lưu giữ; **M** đối với thao tác xóa theo chính sách đã duyệt. | **Người được giao trách nhiệm về chính sách lưu log** *(đề xuất: Trưởng khối Vận hành, có tham vấn bộ phận tuân thủ/pháp lý)*; không để Data Engineering tự quyết thời hạn. |
| **4** | Nhóm Định giá muốn huấn luyện lại mô hình gợi ý giá giờ cao điểm từ dữ liệu chuyến đi 6 tháng gần nhất. | Có cho phép tái sử dụng dữ liệu chuyến đi để huấn luyện mô hình cho mục đích này và với điều kiện nào không? | **G** đối với việc duyệt mục đích dùng dữ liệu; **M** đối với việc huấn luyện sau phê duyệt. | **Trưởng khối Vận hành** *(đề xuất là người chịu trách nhiệm về dữ liệu chuyến đi)*, tham vấn người phụ trách quyền riêng tư; **Nhóm Định giá** triển khai chuyên môn. |
| **5** | Nhóm Phân tích kinh doanh muốn công bố dashboard doanh thu theo kênh bản mới cho ban điều hành. | Ai phê duyệt dashboard mới là báo cáo chính thức, sau khi kiểm tra định nghĩa chỉ tiêu và chất lượng số liệu? | **G** đối với phê duyệt công bố; **M** đối với thao tác phát hành bản đã duyệt. | **Trưởng khối Tài chính** *(đề xuất là người phê duyệt nghiệp vụ báo cáo doanh thu)*; **Nhóm Phân tích kinh doanh** chuẩn bị và phát hành theo phê duyệt. |

### Giải thích ngắn từng câu

1. **Đổi tên cột:** Không phải mọi thay đổi kỹ thuật đều là governance. Nếu đã có chuẩn đặt tên, việc sửa cột đúng chuẩn là quản lý/thực thi (*M*). Nếu thay đổi chuẩn chung hoặc ảnh hưởng những nơi đang dùng bảng giá thì cần quyết định quản trị (*G*).
2. **Chia sẻ dữ liệu:** Đây là quyết định về quyền sử dụng, mục đích và rủi ro đối với dữ liệu khách hàng, không phải thao tác xuất file. Vì vậy trọng tâm là *G*.
3. **Xóa log:** Việc Data Engineering *tự chọn* mốc 2 năm là vấn đề chính: nhóm kỹ thuật đã tự đặt chính sách lưu giữ. Quy tắc phải được phê duyệt trước; thao tác xóa mới là *M*.
4. **Huấn luyện lại mô hình:** Cần tách quyết định cho phép dùng dữ liệu chuyến đi cho một mục đích mới (*G*) với công việc huấn luyện mô hình (*M*). Hồ sơ không khẳng định quyền sử dụng dữ liệu 6 tháng đã được cấp.
5. **Dashboard mới:** Nghiệm thu chỉ tiêu và công bố số liệu chính thức thuộc *G*; đăng tải dashboard đã được duyệt thuộc *M*. Đề bài **không nói rõ** bản mới có đổi công thức doanh thu hay không, vì vậy không được tự khẳng định công thức đã đổi.

## Vòng 2 - Một dòng RACI

**Quyết định trong đề:** **“Đổi công thức tính giá cước.”** Mỗi bên điền đúng một chữ.

| Bên | R / A / C / I | Vì sao? |
|---|---|---|
| **Nhóm Định giá** | **R - Responsible** | Là bên chuyên môn xây dựng, đề xuất và đánh giá công thức giá cước mới. |
| **Trưởng khối Vận hành** | **A - Accountable** | Theo hồ sơ CaseCo, đây là chức danh phê duyệt bảng giá; chịu trách nhiệm giải trình và ký quyết định đổi công thức. |
| **Data Engineering** | **C - Consulted** | Cần tham vấn trước về cách nạp bảng giá, cấu trúc dữ liệu và tác động đến hệ thống xử lý. |
| **Đội ứng dụng đặt xe** | **I - Informed** | Được thông báo quyết định đã duyệt để phối hợp cập nhật phần hiển thị/tính giá ở ứng dụng. |

**Lưu ý về phạm vi RACI:** Bảng trên mô tả **quyết định phê duyệt công thức**, không phải RACI cho toàn bộ dự án triển khai. Nếu đội ứng dụng phải đánh giá tác động *trước khi quyết định*, họ cũng cần vai trò *C* trong một RACI chi tiết hơn; nhưng đề đang yêu cầu mỗi bên chọn một chữ.

### Câu xong sớm

**Ai là A cho quyết định “đổi cách tính doanh thu của một kênh” trong bảng doanh thu theo kênh?**

**Đề xuất: Trưởng khối Tài chính (A).** Đây là quyết định nghiệp vụ liên quan đến định nghĩa doanh thu và độ tin cậy của số liệu báo cáo; Nhóm Phân tích kinh doanh xây dựng cách tổng hợp, còn Data Engineering chạy xử lý kỹ thuật. **Hồ sơ chưa chỉ định owner chính thức của bảng doanh thu**, vì vậy chức danh A ở đây là phân công đề xuất, không phải thông tin được nêu sẵn.

## Ghi nhớ nhanh

- **Governance (G):** Đặt ra/phê duyệt **quy tắc, quyền, mục đích, tiêu chuẩn** - *được phép làm gì, ai chịu trách nhiệm?*
- **Management (M):** **Thực hiện** những việc đã được phê duyệt - *làm như thế nào?*
- **R:** Người trực tiếp làm/đề xuất; **A:** Người chịu trách nhiệm giải trình và ký; **C:** Được hỏi **trước** quyết định; **I:** Được thông báo **sau** quyết định.
- Một tình huống thực tế có thể chứa **cả G và M**: phải gọi đúng **quyết định bên trong** chứ không chỉ nhìn động từ “đổi”, “xóa”, “huấn luyện” hay “công bố”.

