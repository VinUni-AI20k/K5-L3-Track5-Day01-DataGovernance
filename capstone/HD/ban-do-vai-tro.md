# Bản đồ vai trò cho hai bảng CaseCo

**Nhóm:** HD

## Bước 3 · Bản đồ vai trò cho hai bảng (20 phút)

| | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Trưởng khối Tài chính (đề xuất phê duyệt định nghĩa doanh thu và kết quả công bố). | Trưởng khối Vận hành (đề xuất chịu trách nhiệm quyết định mục đích sử dụng và quyền truy cập dữ liệu chuyến đi). |
| Steward | Trưởng nhóm Phân tích kinh doanh (quản lý công thức tổng hợp, đối soát và quy tắc chất lượng). | Chuyên viên quản trị dữ liệu vận hành (vai trò đề xuất: giữ định nghĩa các trường, kiểm tra chất lượng và yêu cầu sửa lỗi). |
| Custodian | Kỹ sư Data Engineering (vận hành kho dữ liệu, ETL và lưu trữ). | Kỹ sư Data Engineering (lưu trữ và vận hành kho dữ liệu chuyến đi). |
| Consumer | Ban điều hành và Marketing (xem dashboard để quyết định ngân sách). | Khối Vận hành và nhóm Phân tích kinh doanh; đối tác bảo hiểm mới đề nghị nhận dữ liệu, chưa mặc nhiên được truy cập. |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản; xem [trích luật](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md)) | **Chủ sở hữu:** CaseCo (tổ chức); **chủ quản:** CaseCo tổ chức quản lý, vận hành dữ liệu thông qua bộ phận được giao như Data Engineering. Không đồng nhất hoàn toàn “chủ quản” với “custodian”. | **Chủ sở hữu dữ liệu:** CaseCo đối với tập dữ liệu do doanh nghiệp tạo lập, quản lý; **chủ quản dữ liệu:** CaseCo tổ chức vận hành, khai thác qua bộ phận được giao. Theo Điều 3 Luật 60/2024; không đồng nhất chủ quản với riêng nhân viên kỹ thuật. |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân (xem [trích luật](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md)) | Bảng chỉ mô tả doanh thu tổng hợp theo ngày/kênh, chưa thấy trường nhận diện cá nhân; **chưa đủ căn cứ** coi bảng này là dữ liệu cá nhân. Nếu có thông tin giúp nhận diện cá nhân thì phải xem xét Luật 91/2025. | **Hành khách:** chủ thể dữ liệu cá nhân; **CaseCo:** bên kiểm soát và xử lý dữ liệu cá nhân nếu trực tiếp quyết định mục đích, phương tiện và xử lý qua ứng dụng; **đối tác bảo hiểm:** bên thứ ba nếu được cung cấp để xử lý. Chia sẻ phải có căn cứ hợp pháp và sự đồng ý khi luật yêu cầu (Điều 2, 9, 15); chú ý thông báo sử dụng dữ liệu vị trí (Điều 31). |
| Dữ liệu này của ai? | CaseCo (dữ liệu kinh doanh được công ty tổng hợp từ các nguồn). | CaseCo tạo lập và quản lý hồ sơ chuyến đi; tên, số điện thoại và vị trí trong hồ sơ phản ánh **hành khách** (chủ thể dữ liệu cá nhân), nên CaseCo không được tùy ý sử dụng hay chia sẻ. |
| Ai được dùng, vào mục đích gì? | Ban điều hành và Marketing: theo dõi doanh thu từng kênh, đánh giá hoạt động và phân bổ ngân sách. | Khối Vận hành xử lý và kiểm tra chuyến đi; nhóm Phân tích tổng hợp số liệu phục vụ báo cáo theo quyền được cấp. Chỉ cung cấp phần dữ liệu cần thiết cho đối tác bảo hiểm sau khi kiểm tra mục đích, căn cứ pháp lý và quyền của hành khách. |
| Thế nào là đúng? | Số liệu đủ ngày/kênh, không ghi trùng, đối soát được với giao dịch và sổ cái; áp dụng đúng công thức tổng hợp đã phê duyệt. | Mỗi chuyến có bản ghi nhất quán về hành khách, điểm đón/trả và giá; giá khớp giao dịch và dữ liệu được cập nhật đầy đủ, không trùng chuyến; quyền truy cập đúng mục đích. |
| Hỏng thì ai sửa, ai ký? | Data Engineering xử lý lỗi xử lý/nạp dữ liệu; nhóm Phân tích kinh doanh kiểm tra công thức; **Trưởng khối Tài chính** phê duyệt số liệu được công bố lại. | Đội ứng dụng đặt xe sửa lỗi ghi nhận từ ứng dụng, Data Engineering sửa lỗi đồng bộ/lưu trữ, Steward đối soát; **Trưởng khối Vận hành** phê duyệt kết quả sửa và việc dùng lại dữ liệu. |
| Câu nào nhóm chưa trả lời được? | Công thức và nguồn dữ liệu doanh thu theo kênh nào được công nhận là chuẩn, và ai duyệt khi thay đổi? | Đối tác bảo hiểm thực sự cần những trường dữ liệu nào và CaseCo đã có căn cứ pháp lý/sự đồng ý hợp lệ để chia sẻ dữ liệu hành khách cho mục đích đó chưa? |

### Tự kiểm trước khi nộp

- [ ] Không ô owner nào ghi tên một phòng ban.
- [ ] Data Engineering không là owner của bảng nào.
- [ ] Bảng chuyến đi có ghi vai trò theo Luật 91/2025.
- [ ] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
- [ ] Dòng cuối có ít nhất một câu: câu chưa trả lời được là chỗ cần governance.
