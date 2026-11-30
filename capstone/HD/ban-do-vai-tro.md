# Bản đồ vai trò cho hai bảng CaseCo

**Nhóm:** HD

## Bước 3 · Bản đồ vai trò cho hai bảng (20 phút)

| | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Trưởng khối Tài chính (đề xuất phê duyệt định nghĩa doanh thu và kết quả công bố). | |
| Steward | Trưởng nhóm Phân tích kinh doanh (quản lý công thức tổng hợp, đối soát và quy tắc chất lượng). | |
| Custodian | Kỹ sư Data Engineering (vận hành kho dữ liệu, ETL và lưu trữ). | |
| Consumer | Ban điều hành và Marketing (xem dashboard để quyết định ngân sách). | |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản; xem [trích luật](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md)) | **Chủ sở hữu:** CaseCo (tổ chức); **chủ quản:** CaseCo tổ chức quản lý, vận hành dữ liệu thông qua bộ phận được giao như Data Engineering. Không đồng nhất hoàn toàn “chủ quản” với “custodian”. | |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân (xem [trích luật](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md)) | Bảng chỉ mô tả doanh thu tổng hợp theo ngày/kênh, chưa thấy trường nhận diện cá nhân; **chưa đủ căn cứ** coi bảng này là dữ liệu cá nhân. Nếu có thông tin giúp nhận diện cá nhân thì phải xem xét Luật 91/2025. | |
| Dữ liệu này của ai? | CaseCo (dữ liệu kinh doanh được công ty tổng hợp từ các nguồn). | |
| Ai được dùng, vào mục đích gì? | Ban điều hành và Marketing: theo dõi doanh thu từng kênh, đánh giá hoạt động và phân bổ ngân sách. | |
| Thế nào là đúng? | Số liệu đủ ngày/kênh, không ghi trùng, đối soát được với giao dịch và sổ cái; áp dụng đúng công thức tổng hợp đã phê duyệt. | |
| Hỏng thì ai sửa, ai ký? | Data Engineering xử lý lỗi xử lý/nạp dữ liệu; nhóm Phân tích kinh doanh kiểm tra công thức; **Trưởng khối Tài chính** phê duyệt số liệu được công bố lại. | |
| Câu nào nhóm chưa trả lời được? | Công thức và nguồn dữ liệu doanh thu theo kênh nào được công nhận là chuẩn, và ai duyệt khi thay đổi? | |

### Tự kiểm trước khi nộp

- [ ] Không ô owner nào ghi tên một phòng ban.
- [ ] Data Engineering không là owner của bảng nào.
- [ ] Bảng chuyến đi có ghi vai trò theo Luật 91/2025.
- [ ] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
- [ ] Dòng cuối có ít nhất một câu: câu chưa trả lời được là chỗ cần governance.
