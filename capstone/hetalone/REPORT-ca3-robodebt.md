# Báo cáo nhóm · Mổ xẻ sự cố

- **Nhóm:** HetAlone
- **Thành viên:** Đoàn Gia Long (L · Trưởng nhóm, Steward dữ liệu), Đoàn Xuân Duy Bảo (B · Phụ trách quyền riêng tư, Phụ trách rủi ro AI)
- **Ca được giao:** Ca 3 · Robodebt (người làm: B, người soát: L)

Quy ước nguồn: "RC" = báo cáo Ủy ban Hoàng gia Robodebt, tập 1 (7/7/2023). Số trang là số in trên báo cáo; bản gốc lưu ở `docs/nguon/`, bảng đối chiếu ở `docs/nguon/doi-chieu-nguon.md`. Số ước đoán đều ghi khoảng và giả định.

> Viết theo lối không đổ lỗi: ghi chức danh, không ghi tên người.

---

## Ca 3 · Robodebt

Hồ sơ: [docs/ho-so-ca/robodebt.md](../../docs/ho-so-ca/robodebt.md)

### Tóm tắt cho lãnh đạo

- **Kết luận:** Robodebt chạy nhiều năm vì Deputy Secretary phụ trách Integrity chưa quyết định kiểm tra tính hợp pháp của cách tính bằng thu nhập trung bình trước khi chạy hàng loạt, và chưa dừng khi cảnh báo xuất hiện.
- **Con số đáng chú ý nhất:** Hoàn 746 triệu AUD cho khoảng 381.000 người, tổng nợ xóa hoặc giảm 1,751 tỷ AUD; thời gian phát hiện khoảng 40 tháng (1/7/2016 đến 19/11/2019).
- **Đề nghị:** Tổng cố vấn pháp lý duyệt thẻ 1 (phiếu pháp lý bắt buộc cho mọi quy tắc tính nợ) trong 3 tuần, trước lần đổi quy tắc tính nợ kế tiếp.

### Dòng thời gian

Thời gian phát hiện: khoảng 40 tháng, từ 1/7/2016 (hệ thống tự động chạy) đến 19/11/2019 (ngừng đánh nợ chỉ dựa trên thu nhập trung bình). Cảnh báo pháp lý nội bộ đã có từ 2014, tức trước khi chạy.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| 2014 | Tư vấn chính sách của bộ DSS nói việc lấy trung bình mâu thuẫn với luật | Chuyên viên chính sách DSS | RC tr. xxvii, 41 |
| 12/5/2015 | Ngân sách 2015-16 đưa biện pháp vào | Bộ trưởng Ngân khố (Treasurer) | RC tr. 379, 417 |
| 1/7/2016 | Hệ thống OCI chạy chính thức (lỗi bắt đầu) | Deputy Secretary phụ trách Integrity của DHS | RC tr. 137 |
| 9/2016 | Tăng từ khoảng 1.000 người lên 20.000 thông báo mỗi tuần | Deputy Secretary phụ trách Integrity của DHS | RC tr. xxvii |
| 12/2016 | Truyền thông đầy bài về nợ sai; hội đồng ACOSS viết thư chỉ ra số liệu sai do lấy trung bình | Giám đốc điều hành ACOSS | RC tr. xxvii, 142 |
| 4/2017 | Thanh tra Chính phủ công bố báo cáo, kết luận quy tắc "đúng" | Thanh tra Chính phủ Liên bang (Commonwealth Ombudsman) | RC tr. 176 |
| 19/11/2019 | Bộ trưởng thông báo ngừng đánh nợ chỉ dựa trên dữ liệu thuế; vụ Amato dàn xếp kèm tuyên bố của tòa (được phát hiện chính thức) | Bộ trưởng Dịch vụ Chính phủ, Tòa Liên bang | RC tr. xxix |
| 11/2020 | Dàn xếp vụ kiện tập thể (được xử lý) | Bộ trưởng Dịch vụ Chính phủ | RC tr. xxix |
| 7/7/2023 | Công bố báo cáo Ủy ban Hoàng gia | Ủy viên Hoàng gia (Royal Commissioner) | `docs/ho-so-ca/robodebt.md`, mục Mốc |

### Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Hệ thống tự động tính nợ trợ cấp bằng thu nhập trung bình trong khi luật tính theo thu nhập thực của từng kỳ; cảnh báo có từ 2014 và 12/2016 nhưng không ai có quyền dừng, nên hệ thống chạy đến 19/11/2019 và nhà nước phải hoàn 746 triệu AUD. | Hồ sơ ca 3, mục Sự kiện; RC tr. xxix |
| 2 | Lỗi gì tồn tại? | Cách tính trung bình thu nhập năm chia đều cho từng kỳ trái với luật; 76% nợ do OCI tạo ra dựa trên trung bình (tính đến 27/1/2017: 99.404 người), thông báo nợ không giải thích cách tính. | Hồ sơ ca 3, dữ kiện 2-3; RC tr. xxvii |
| 3 | Ai đã thấy, khi nào? | Chuyên viên chính sách DSS năm 2014 (qua tư vấn nội bộ); ACOSS và truyền thông tháng 12/2016; Thanh tra Chính phủ tháng 4/2017 (nhưng kết luận quy tắc đúng). Kênh lẽ ra phải dùng: rà soát tính hợp pháp của quy tắc tính nợ trước khi chạy, và theo dõi tỷ lệ nợ bị đảo ngược sau khi chạy; cả hai không được dùng hoặc bị bỏ qua. | RC tr. 41, 142, 176 |
| 4 | Quyết định nào đã không được ra? | Deputy Secretary phụ trách Integrity chưa quyết định kiểm tra tính hợp pháp của cách tính bằng thu nhập trung bình (có ý kiến pháp lý bằng văn bản đối chiếu luật an sinh xã hội) trước khi chạy hàng loạt. | RC tr. xxvii (ý kiến "pháp lý" nội bộ không dẫn điều luật nào); tr. xxvii ("đầu 2017... bất công, có thể trái luật... lẽ ra phải bỏ") |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó? | Owner: Deputy Secretary phụ trách Integrity của bộ DHS (chương trình thuộc quyền Deputy Secretary này). Người này quyết định cách tính phải bám luật và chịu giải trình khi nợ sai; bên vận hành hệ thống (custodian) chạy theo công thức được giao, không quyết công thức có hợp pháp không. | RC tr. 6 (chương trình thuộc quyền Deputy Secretary "Integrity and Information"); tr. 168 (không ai bảo đảm tính hợp pháp) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Kiểu 2, "Chính sách không ai thực thi": luật tính theo thu nhập từng kỳ có trên giấy nhưng hệ thống không bị buộc tuân thủ. Dấu hiệu đo được: tỷ lệ nợ chỉ dựa trên trung bình (thực tế 76% tại 27/1/2017, cần bằng 0); tỷ lệ nợ bị đảo ngược khi kháng nghị; số khiếu nại trên 1.000 nợ tạo ra. | RC tr. xxvii (76%); tr. xxviii (các quyết định của AAT hủy nợ vì trung bình không chứng minh được nợ) |
| 7 | Thiệt hại theo 3 loại | **Trực tiếp:** hoàn 746 triệu AUD cho khoảng 381.000 người; tổng nợ xóa hoặc giảm 1,751 tỷ AUD (đã gồm khoản hoàn, không cộng hai lần). **Làm lại:** 46-114 triệu AUD để rà lại hồ sơ (giả định: 381.000 hồ sơ × 2-5 giờ × 60 AUD/giờ). **Cơ hội bị lỡ:** 0,1-0,3 tỷ AUD, là nguồn lực tuân thủ bị dùng cho nợ sai thay vì phát hiện gian lận thật (giả định: 5-10% × ngân sách tuân thủ khoảng 0,5-0,75 tỷ AUD/năm × 4 năm; ngân sách gốc là giả định, không có trong RC; độ tin cậy thấp). Tổn hại đối với con người không quy ra tiền, ghi là chưa đo. | RC tr. xxix, 402 (trực tiếp); số làm lại và cơ hội là giả định |

### Phần B · Thẻ kiểm soát

#### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Phiếu pháp lý bắt buộc cho mọi quy tắc tính nợ trước khi vào sản xuất |
| Đặt ở đâu | Dùng dữ liệu: phê duyệt quy tắc tính nợ trước khi triển khai |
| Ngưỡng hoặc điều kiện | Mỗi quy tắc tính nợ phải có điều luật tham chiếu và phiếu xác nhận pháp lý bằng văn bản trỏ đúng điều luật đó. Thiếu một trong hai thì quy tắc không được triển khai. |
| Người ký (một chức danh) | Tổng cố vấn pháp lý của bộ DHS (General Counsel) |
| Tự động thế nào | Hệ thống quản lý thay đổi chặn triển khai khi quy tắc chưa gắn phiếu pháp lý. Bỏ qua phải để lại log override. |
| Bằng chứng để lại | Phiếu pháp lý gắn mã quy tắc và điều luật |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | Xây khoảng 100 giờ × 150 AUD = 15 nghìn AUD; chạy khoảng 5 lần/năm (số lần đổi quy tắc, giả định). Rủi ro: 30% (giả định, vì cảnh báo nội bộ đã có từ 2014) × 1,751 tỷ AUD = khoảng 525 triệu AUD. Đáng làm. |

#### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng chặn nợ thiếu bằng chứng thu nhập từng kỳ trước khi gửi thông báo |
| Đặt ở đâu | Điểm hệ thống trao đổi với người dân: trước khi phát thông báo nợ |
| Ngưỡng hoặc điều kiện | Số nợ chỉ dựa trên thu nhập trung bình, không có bằng chứng thu nhập từng kỳ, bằng 0. Nợ vi phạm không được gửi. |
| Người ký (một chức danh) | Deputy Secretary phụ trách Integrity |
| Tự động thế nào | Cổng trong hệ thống tạo nợ kiểm từng khoản trước khi phát thư; khoản không đủ bằng chứng bị giữ lại, không bỏ qua được mà không có log. |
| Bằng chứng để lại | Log từng khoản nợ bị chặn |
| Đáng làm không | Xây khoảng 400 giờ × 150 AUD = 60 nghìn AUD; chạy mỗi lô (20.000 thông báo mỗi tuần, khoảng 50 lô/năm). Rủi ro: thẻ chỉ chặn phần nợ dựa trên trung bình, khoảng 76% (RC tr. xxvii) × 1,751 tỷ AUD = khoảng 1,33 tỷ AUD; 30% (giả định) × 1,33 tỷ = khoảng 400 triệu AUD. Đáng làm. |

#### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Giám sát sau triển khai: tự dừng lô khi nợ bị đảo ngược nhiều |
| Đặt ở đâu | Theo dõi sau triển khai |
| Ngưỡng hoặc điều kiện | Tỷ lệ nợ bị đảo ngược khi kháng nghị trên 5% hoặc khiếu nại trên 10 mỗi 1.000 nợ trong tháng (cả hai là giả định) thì tự dừng gửi lô mới. |
| Người ký (một chức danh) | Tổng Giám đốc Khối Tuân thủ Khách hàng (General Manager, Customer Compliance Division) |
| Tự động thế nào | Job hằng tháng tính tỷ lệ từ hệ thống kháng nghị, tự dừng gửi lô mới và báo người ký; chỉ người ký mở lại được. |
| Bằng chứng để lại | Báo cáo hằng tháng và log dừng lô |
| Đáng làm không | Xây khoảng 200 giờ × 150 AUD = 30 nghìn AUD; chạy 12 lần/năm. Rủi ro: thẻ chỉ dừng sau khi nợ đã gửi; giả định dừng được sau khoảng 3 tháng thay vì 40 tháng, tránh được khoảng 37/40 × 1,751 tỷ = 1,62 tỷ AUD; 30% (giả định) × 1,62 tỷ = khoảng 486 triệu AUD. Đáng làm. |

### Đề xuất của nhóm

Nhóm đề cử thẻ 1. Quy tắc tính nợ đổi rất ít lần mỗi năm nên chi phí chạy gần như bằng 0, và thẻ chặn từ gốc: không quy tắc nào vào sản xuất khi chưa có người ký xác nhận hợp pháp. Thẻ 3 là lớp bổ sung rẻ nhưng chỉ chặn sau khi nợ đã gửi.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Cổng phiếu pháp lý cho mọi quy tắc tính nợ | Tổng cố vấn pháp lý của bộ DHS | 3 tuần, trước lần đổi quy tắc kế tiếp | cao |
| Chặn nợ thiếu bằng chứng thu nhập từng kỳ trước khi gửi | Deputy Secretary phụ trách Integrity | 8 tuần | cao |
| Giám sát tỷ lệ đảo ngược, tự dừng lô | Tổng Giám đốc Khối Tuân thủ Khách hàng | 6 tuần | vừa |
