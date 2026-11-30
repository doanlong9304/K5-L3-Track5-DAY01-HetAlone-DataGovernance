# Vòng 1 · Ai quyết định? (cá nhân, rồi so theo cặp · 7 phút)

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu trong tờ này là hư cấu.

Với mỗi thẻ, ghi: **(a)** quyết định nằm trong việc này là gì, **(b)** governance hay management, **(c)** ai nên quyết.

Bài kiểm tra một dòng: *việc này đặt ra điều phải làm, hay thi hành điều đã được đặt ra?*

| # | Thẻ | (a) Quyết định bên trong | (b) G hay M | (c) Ai nên quyết |
|---|---|---|---|---|
| 1 | Data Engineering muốn đổi tên một cột trong bảng giá cước cho thống nhất cách đặt tên trong kho dữ liệu. | Áp dụng quy ước đặt tên đã có cho một cột cụ thể, và lên lịch đổi tên sao cho các báo cáo, pipeline đang dùng cột đó không bị hỏng | M | Data Engineering tự quyết và làm, theo chuẩn đặt tên có sẵn. Cần báo trước cho data owner của bảng giá cước và các nhóm đang dùng cột đó |
| 2 | Một đối tác bảo hiểm xin dữ liệu chuyến đi của khách để thiết kế gói bảo hiểm chuyến đi. | có nên chia sẻ dữ liệu của khách cho bên đối tác bảo hiểm không, cho một mục đích mới là thiết kế bảo hiểm hay không. Nếu được thì ở mức nào (ẩn danh, tổng hợp hay chi tiết) và dựa trên cơ sở pháp lý nào | G | Data Owner (chủ sở hữu dữ liệu chuyến đi), cùng Pháp chế và DPO (người phụ trách bảo vệ dữ liệu cá nhân).  |
| 3 | Data Engineering xóa log ứng dụng cũ hơn 2 năm để tiết kiệm dung lượng. Con số 2 năm do chính nhóm này chọn. | Dữ liệu được giữ bao lâu. Con số "2 năm" chính là một chính sách lưu trữ, việc xóa chỉ là bước thi hành | G | Data Owner, vì thời hạn lưu trữ phụ thuộc vào yêu cầu pháp lý, kiểm toán và điều tra khiếu nại. |
| 4 | Nhóm Định giá muốn huấn luyện lại mô hình gợi ý giá giờ cao điểm bằng dữ liệu chuyến đi 6 tháng gần nhất. | Huấn luyện lại một mô hình nội bộ bằng dữ liệu chuyến đi, cho mục đích định giá. | M | Nhóm Định giá (chủ của mô hình), làm trong phạm vi chính sách dùng dữ liệu đã có |
| 5 | Nhóm Phân tích kinh doanh muốn công bố dashboard doanh thu theo kênh bản mới cho ban điều hành. | Xây dựng và công bố một báo cáo mới từ dữ liệu, với chỉ số doanh thu đã có định nghĩa | M | custodian |
