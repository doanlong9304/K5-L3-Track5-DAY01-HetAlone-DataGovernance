# Bản đồ vai trò · HetAlone

## Bước 3 · Bản đồ vai trò cho hai bảng (20 phút)

Dùng bảng doanh thu theo kênh và bảng dữ liệu chuyến đi trong [Hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md). Bảng giá cước đã làm ở Vòng 2 nên không dùng.

| | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Giám đốc Tài chính | Trưởng khối Vận hành |
| Steward | Trưởng nhóm Phân tích kinh doanh | Trưởng đội Ứng dụng đặt xe |
| Custodian | Trưởng nhóm Data Engineering | Trưởng nhóm Data Engineering |
| Consumer | Ban điều hành; Trưởng Marketing | Nhóm Phân tích kinh doanh; khối Vận hành; đối tác bảo hiểm khi được phép |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản; xem [trích luật](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md)) | Chủ sở hữu: CaseCo (Đ.3 k.14), Giám đốc Tài chính quyết thay mặt. Chủ quản: nhóm Data Engineering, xây dựng và vận hành theo yêu cầu chủ sở hữu (Đ.3 k.13). CaseCo tự tổ chức quản trị theo Đ.15 k.4. | Chủ sở hữu: CaseCo (Đ.3 k.14), Trưởng khối Vận hành quyết thay mặt. Chủ quản: nhóm Data Engineering (Đ.3 k.13). |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân (xem [trích luật](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md)) | Không áp dụng nếu chỉ là số tổng hợp theo kênh; cần kiểm bảng nguồn có cột cá nhân không. | CaseCo là bên kiểm soát và xử lý dữ liệu cá nhân (Đ.2 k.9) vì tự quyết mục đích và tự xử lý. Nhà cung cấp lưu trữ thuê ngoài (nếu có) là bên xử lý (k.8). Đối tác bảo hiểm là bên thứ ba (k.10). Hành khách là chủ thể dữ liệu cá nhân (k.5), không phải vai trò quản trị. |
| Dữ liệu này của ai? | Của CaseCo. | Của CaseCo, phản ánh hành khách (chủ thể dữ liệu). |
| Ai được dùng, vào mục đích gì? | Ban điều hành và Marketing dùng để quyết ngân sách theo kênh. | Vận hành dùng để điều phối, Phân tích dùng để thống kê; bảo hiểm chỉ dùng khi hành khách đồng ý (Đ.9, Đ.15) hoặc dữ liệu đã khử nhận dạng. |
| Thế nào là đúng? | Doanh thu từng kênh/ngày khớp sổ cái, lệch ≤0,5% (giả định); không thiếu đối tác hay kênh; job ETL "thành công" phải kèm số dòng đạt ngưỡng. | Mỗi chuyến đủ trường bắt buộc, không trùng, giá khớp công thức; dữ liệu nhận dạng chỉ dùng đúng mục đích đã được đồng ý. |
| Hỏng thì ai sửa, ai ký? | Steward sửa định nghĩa, Custodian sửa pipeline; Giám đốc Tài chính ký chấp nhận số. | Steward sửa quy tắc, Custodian sửa kho; Trưởng khối Vận hành ký. Lộ dữ liệu cá nhân thì thông báo theo Đ.23 Luật 91/2025. |
| Câu nào nhóm chưa trả lời được? | (L) Khi các nhóm cùng nói "không phải việc tôi", ai có quyền buộc một nhóm nhận việc? CaseCo chưa có người như vậy. Bảng nguồn của doanh thu có chứa dữ liệu cá nhân không? | (B) Ai quyết định cho đối tác bảo hiểm nhận dữ liệu chuyến đi, và ai kiểm sự đồng ý của hành khách trước khi chia sẻ? |

### Tự kiểm trước khi nộp

- [x] Không ô owner nào ghi tên một phòng ban.
- [x] Data Engineering không là owner của bảng nào.
- [x] Bảng chuyến đi có ghi vai trò theo Luật 91/2025.
- [x] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
- [x] Dòng cuối có ít nhất một câu: câu chưa trả lời được là chỗ cần governance.
