# Vòng 2 · Một dòng RACI (cá nhân · 7 phút)

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu trong tờ này là hư cấu.

Quyết định: **"Đổi công thức tính giá cước."** Điền R, A, C hoặc I. Mỗi bên một chữ, kèm một dòng lý do.

R = người làm · A = người chịu trách nhiệm giải trình và ký · C = được hỏi ý kiến trước · I = được báo sau.

| Bên | R, A, C hay I | Vì sao |
|---|---|---|
| Nhóm Định giá | R | Nhóm này soạn công thức và hệ số cước, tức là người trực tiếp làm việc thay đổi. |
| Trưởng khối Vận hành | A | Đây là người phê duyệt bảng giá cước, nên ký và chịu trách nhiệm giải trình nếu giá sai. Mỗi quyết định chỉ có một A. |
| Data Engineering | I | Nhóm này chỉ chạy tác vụ nạp bảng mỗi đêm, không quyết nội dung công thức. Họ chỉ cần được báo để nạp đúng phiên bản mới và theo dõi lần nạp đó. |
| Đội ứng dụng đặt xe | C | Ứng dụng dùng bảng này để báo giá cho khách, nên đổi công thức có thể làm sai hoặc hỏng việc báo giá. Đội này cần được hỏi trước để kiểm tra ứng dụng có tính và hiển thị đúng hay không. |

**Xong sớm:** ai là A của quyết định "đổi cách tính doanh thu của một kênh" trong bảng doanh thu theo kênh?
