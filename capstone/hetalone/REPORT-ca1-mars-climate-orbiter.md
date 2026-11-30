# Báo cáo nhóm · Mổ xẻ sự cố · Ca 1 Mars Climate Orbiter

- **Nhóm:** HetAlone
- **Thành viên:** L (Trưởng nhóm, Steward dữ liệu), B (Quyền riêng tư, Rủi ro AI); họ tên trong TEAM.md
- **Ca được giao:** Ca 1 · Mars Climate Orbiter (người làm: L, người soát: B)

Quy ước nguồn: "MIB" = báo cáo NASA Mishap Investigation Board Phase I (10/11/1999). Số trang là số in trên báo cáo; bản gốc lưu ở `docs/nguon/`, bảng đối chiếu ở `docs/nguon/doi-chieu-nguon.md`. Số ước đoán đều ghi khoảng và giả định; giá trị nào không có trong nguồn thì ghi rõ là giả định.

> Viết theo lối không đổ lỗi: ghi chức danh, không ghi tên người.
## Ca 1 · Mars Climate Orbiter

Hồ sơ: [docs/ho-so-ca/mars-climate-orbiter.md](../../docs/ho-so-ca/mars-climate-orbiter.md)

### Tóm tắt cho lãnh đạo

- **Kết luận:** Tàu mất vì Trưởng dự án chưa quyết định coi sai lệch quỹ đạo, đã được nhận thấy từ tháng 4/1999, là một bất thường chính thức phải mở phiếu và điều tra.
- **Con số đáng chú ý nhất:** Thời gian phát hiện khoảng 5,5 tháng (4/1999 đến 23/9/1999); cận điểm quỹ đạo dự kiến 226 km nhưng thực tế khoảng 57 km, thấp hơn ngưỡng sống sót 80 km (MIB tr. 13-14).
- **Đề nghị:** Trưởng dự án duyệt thẻ 2 (tự mở phiếu bất thường khi Δv lệch quá 10%) trong 2 tuần, trước lần hiệu chỉnh quỹ đạo kế tiếp.

### Dòng thời gian

Thời gian phát hiện: khoảng 5,5 tháng, từ 4/1999 (dữ liệu AMD đúng định dạng cho thấy bất thường) đến 23/9/1999 (mất tàu); nguyên nhân gốc xác định thêm 6 ngày sau, ngày 29/9/1999.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| 11/12/1998 | Tàu phóng; phần mềm mặt đất xuất xung lực theo lbf·s trái đặc tả N·s đã nằm sẵn trong hệ thống (lỗi bắt đầu) | Nhà thầu phần mềm mặt đất | MIB tr. 13, 16-17 |
| Đầu 1999 (4 tháng) | Tệp AMD sai định dạng; đội dẫn đường tự ước lượng nhiễu loạn từ email của nhà thầu | Kỹ sư dẫn đường quỹ đạo | MIB tr. 18 |
| 4/1999 | Tệp đúng định dạng đầu tiên cho thấy dữ liệu bất thường; trong vòng một tuần thấy ước lượng thấp hơn thực | Kỹ sư dẫn đường quỹ đạo | MIB tr. 18 |
| Xuân-hè 1999 | Lo ngại về chênh lệch dẫn đường chỉ được báo không chính thức, không giải quyết | Đội dẫn đường vận hành | MIB tr. 13 |
| 8/9 và 15/9/1999 | Tính và thực hiện hiệu chỉnh TCM-4 trên dữ liệu sai | Đội vận hành dẫn đường | MIB tr. 13 |
| 23/9/1999 | Vào quỹ đạo sao Hỏa; mất tín hiệu 09:04:52 UTC (được phát hiện) | Đội vận hành sứ mệnh | MIB tr. 13 |
| 29/9/1999 | Xác định nguyên nhân: dữ liệu AMD giao theo lbf·s thay vì N·s, thấp hơn 4,45 lần | Đội dẫn đường cùng kỹ sư tàu | MIB tr. 14 |
| 10/11/1999 | Công bố báo cáo giai đoạn I (được xử lý) | Ban điều tra sự cố | `docs/ho-so-ca/mars-climate-orbiter.md`, mục Mốc |

### Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Phần mềm mặt đất của nhà thầu xuất xung lực theo lbf·s trong khi đặc tả đòi N·s; người dẫn đường thấy sai lệch từ 4/1999 nhưng chỉ trao đổi qua email, không vào quy trình bất thường chính thức, nên không ai ra quyết định xử lý, và tàu mất ngày 23/9/1999. | Hồ sơ ca 1, mục Sự kiện; MIB tr. 18 |
| 2 | Lỗi gì tồn tại? | Tệp AMD giao xung lực bằng lbf·s thay vì N·s như Software Interface Specification yêu cầu, làm các Δv nhỏ thấp đi 4,45 lần. | MIB tr. 14, 16-17 |
| 3 | Ai đã thấy, khi nào? | Kỹ sư dẫn đường quỹ đạo thấy bất thường dữ liệu AMD từ 4/1999 và chênh lệch dẫn đường trong xuân-hè 1999; trao đổi qua email, không qua phiếu ISA. Kênh lẽ ra phải dùng là phiếu Incident, Surprise, Anomaly. | MIB tr. 13, 18 |
| 4 | Quyết định nào đã không được ra? | Trưởng dự án chưa quyết định coi sai lệch quỹ đạo đã thấy là bất thường chính thức: mở phiếu, điều tra, và chặn các bước tiếp theo cho đến khi đối chiếu đơn vị với đặc tả. Bỏ từ kỹ thuật thì câu vẫn còn nghĩa: chưa ai quyết định coi điều đã thấy là một sự cố cần xử lý chính thức. | MIB tr. 13 ("không giải quyết"); hồ sơ ca 1, dữ kiện 4-5 |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó? | Owner: Trưởng dự án Mars Climate Orbiter (Project Manager). Người này chịu giải trình kết quả quỹ đạo và có quyền buộc nhà thầu và đội dẫn đường theo quy trình; người vận hành phần mềm mặt đất (custodian) chỉ chạy theo đặc tả, không có quyền quyết định tàu có đi tiếp hay không. | MIB tr. 47 (chức danh Project Manager); tr. 24 (khuyến nghị về trách nhiệm tuân thủ SIS) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Kiểu 2, "Chính sách không ai thực thi": quy trình ISA và đặc tả giao tiếp có trên giấy nhưng không ai buộc làm theo. Dấu hiệu đo được: số bất thường được bàn qua email mà chưa có phiếu ISA sau 3 ngày (mục tiêu 0); độ lệch giữa Δv dự đoán và Δv đo sau mỗi lần hiệu chỉnh. | MIB tr. 22 (dựa vào email thay vì ISA) |
| 7 | Thiệt hại theo 3 loại | **Trực tiếp:** mất con tàu; giá trị không có trong hồ sơ và báo cáo MIB, nhóm ước 100-150 triệu USD (giả định: chi phí phát triển và phóng một tàu thăm dò hành tinh cỡ nhỏ; chưa có nguồn, cần kiểm trước khi trình bày). **Làm lại:** 0,3-1,0 triệu USD cho điều tra và rà soát quy trình (giả định: 20-40 người·tháng × 15-25 nghìn USD/người·tháng). **Cơ hội bị lỡ:** mất vĩnh viễn dữ liệu khoa học của sứ mệnh quan sát sao Hỏa, vì cửa sổ phóng chỉ lặp lại sau khoảng 2 năm (kiến thức chung, chưa kiểm nguồn); ước 50-150 triệu USD (giả định: bằng 0,5-1,0 lần giá trị trực tiếp). | MIB tr. 14 (kết quả); số tiền là giả định |

### Phần B · Thẻ kiểm soát

#### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng kiểm đơn vị tại nơi nhận tệp xung lực từ phần mềm mặt đất |
| Đặt ở đâu | Điểm hai hệ thống trao đổi số liệu (phần mềm mặt đất của nhà thầu sang đội dẫn đường) |
| Ngưỡng hoặc điều kiện | Mọi trường xung lực phải khai báo đơn vị N·s, và mẫu thử đối chiếu với giá trị chuẩn lệch không quá 1%. Sai thì tệp bị từ chối; máy kiểm tra được. |
| Người ký (một chức danh) | Trưởng nhóm dẫn đường vận hành |
| Tự động thế nào | Chạy trong cổng nhận tệp của hệ thống dẫn đường, mỗi lần có tệp AMD mới. Chỉ bỏ qua được bằng cờ override ghi log và cần chữ ký Trưởng dự án. |
| Bằng chứng để lại | Log kiểm tra theo từng tệp kèm hash tệp |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | Xây khoảng 40-80 giờ × 100 USD = 4-8 nghìn USD; chạy khoảng 290 lần (1 tệp/ngày × 290 ngày hành trình), gần 0 USD mỗi lần. Rủi ro: 5-10% (giả định, dự án không có kiểm giao điểm) × 100-150 triệu USD (giả định) = 5-15 triệu USD. Đáng làm. |

#### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Sai lệch đã thấy tự thành phiếu bất thường chính thức |
| Đặt ở đâu | Dùng dữ liệu: theo dõi quỹ đạo, so Δv đo với Δv dự đoán sau mỗi lần hiệu chỉnh |
| Ngưỡng hoặc điều kiện | Δv đo lệch Δv dự đoán hơn 10% (giả định) thì hệ thống tự mở phiếu. Phiếu mở quá 7 ngày thì tự leo lên Trưởng dự án. Không phiếu nào được đóng khi chưa có lời giải thích bằng văn bản. |
| Người ký (một chức danh) | Trưởng dự án Mars Climate Orbiter |
| Tự động thế nào | Job chạy trong hệ thống dẫn đường sau mỗi lần hiệu chỉnh quỹ đạo, tự tạo phiếu trong hệ thống ISA. Chỉ người ký mới đóng được phiếu; không bỏ qua được mà không để lại dấu thời gian. |
| Bằng chứng để lại | Phiếu ISA, dấu thời gian mở/leo thang/đóng |
| Đáng làm không | Xây khoảng 100 giờ × 100 USD = 10 nghìn USD; chạy khoảng 5-6 lần hiệu chỉnh × 1 giờ xem xét (100 USD) khoảng 600 USD. Rủi ro như thẻ 1 (5-15 triệu USD). Đáng làm. |

#### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng go/no-go trước khi vào quỹ đạo: không còn phiếu bất thường mở |
| Đặt ở đâu | Dùng dữ liệu: cổng quyết định ngay trước điểm không quay lại (nhập quỹ đạo sao Hỏa) |
| Ngưỡng hoặc điều kiện | Số phiếu bất thường còn mở bằng 0 và checklist có đủ chữ ký; nếu không, chuỗi lệnh nhập quỹ đạo không được nạp. |
| Người ký (một chức danh) | Trưởng nhóm vận hành sứ mệnh |
| Tự động thế nào | Hệ thống lệnh từ chối nạp chuỗi lệnh khi checklist điện tử thiếu chữ ký hoặc còn phiếu mở. |
| Bằng chứng để lại | Bản ghi phê duyệt go/no-go có dấu thời gian |
| Đáng làm không | Xây khoảng 60 giờ × 100 USD = 6 nghìn USD; chạy 1 lần, 1-2 giờ họp. Rủi ro như thẻ 1. Đáng làm. |

### Đề xuất của nhóm

Nhóm đề cử thẻ 2. Thẻ này rẻ (khoảng 10 nghìn USD để xây, khoảng 600 USD để chạy cả hành trình) và chặn đúng mắt xích đã đứt: có người thấy sai lệch nhưng không thành quyết định chính thức. Không như thẻ 1 chỉ bắt lỗi đơn vị, thẻ 2 bắt được cả những lỗi chưa ai dự đoán, miễn là chúng làm lệch quỹ đạo.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Job tự mở phiếu ISA khi Δv lệch quá 10% | Trưởng dự án Mars Climate Orbiter | 2 tuần, trước lần hiệu chỉnh quỹ đạo kế tiếp | cao |
| Cổng kiểm đơn vị tại nơi nhận tệp AMD | Trưởng nhóm dẫn đường vận hành | 3 tuần, trước lần hiệu chỉnh kế tiếp | cao |
| Cổng go/no-go chặn nạp lệnh khi còn phiếu mở | Trưởng nhóm vận hành sứ mệnh | 4 tuần, trước điểm nhập quỹ đạo | vừa |

