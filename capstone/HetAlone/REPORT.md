# Báo cáo nhóm · Mổ xẻ sự cố (cả 3 ca)

- **Nhóm:** HetAlone
- **Thành viên:** L (Trưởng nhóm, Steward dữ liệu), B (Quyền riêng tư, Rủi ro AI); họ tên trong TEAM.md
- **Ca được giao:** cả 3 ca (Mars Climate Orbiter, London Whale, Robodebt)

Quy ước nguồn: "MIB" = báo cáo NASA Mishap Investigation Board Phase I (10/11/1999); "PSI" = báo cáo Tiểu ban Điều tra Thượng viện Mỹ (15/3/2013); "RC" = báo cáo Ủy ban Hoàng gia Robodebt, tập 1 (7/7/2023). Số trang là số in trên báo cáo; bản gốc lưu ở `docs/nguon/`, bảng đối chiếu ở `docs/nguon/doi-chieu-nguon.md`. Số ước đoán đều ghi khoảng và giả định; giá trị nào không có trong nguồn thì ghi rõ là giả định.

> Viết theo lối không đổ lỗi: ghi chức danh, không ghi tên người.

---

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

---

## Ca 2 · London Whale

Hồ sơ: [docs/ho-so-ca/london-whale.md](../../docs/ho-so-ca/london-whale.md)

### Tóm tắt cho lãnh đạo

- **Kết luận:** Khoản lỗ xảy ra vì Giám đốc Rủi ro khối CIO chưa quyết định chặn việc dùng mô hình VaR mới khi các yêu cầu sửa của bộ phận rà soát mô hình chưa hoàn thành.
- **Con số đáng chú ý nhất:** Lỗ ít nhất 6,2 tỷ USD; VaR bị giảm 50% (từ 132 xuống 66 triệu USD) ngay ngày dùng; thời gian phát hiện 104 ngày (27/1/2012 đến 10/5/2012).
- **Đề nghị:** Giám đốc Rủi ro Mô hình duyệt thẻ 1 (hệ thống khóa trạng thái "sản xuất" khi còn điều kiện mở) trong 4 tuần, trước đợt phê duyệt mô hình kế tiếp.

### Dòng thời gian

Thời gian phát hiện: 104 ngày, từ 27/1/2012 (mô hình VaR mới có hiệu lực) đến 10/5/2012 (ngân hàng công bố lỗ 2 tỷ USD và hủy mô hình).

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| 27/1/2012 | Mô hình VaR mới có hiệu lực; VaR của CIO giảm từ 132 xuống 66 triệu USD (lỗi bắt đầu) | Đội phát triển mô hình của CIO | PSI tr. 182 |
| 27-30/1/2012 | Bộ phận rà soát mô hình thấy lỗi vận hành và toán học, đòi kế hoạch hành động nhưng không đặt hạn; nhân viên rà soát khuyên cứ dùng trước khi rà soát xong | Nhân viên Model Review Group | PSI tr. 180-181 |
| 30/1/2012 | Báo tin mô hình đã được duyệt | Nhân viên Model Risk and Development báo Giám đốc Rủi ro Thị trường CIO | PSI tr. 181 |
| 3/2012 | Lỗ lũy kế của danh mục tín dụng tổng hợp đạt 719 triệu USD | Nhóm giao dịch CIO | PSI tr. 87 |
| 6/4/2012 | Báo chí công khai vụ giao dịch lần đầu | Bên ngoài (báo chí) | PSI tr. 10 |
| 10/5/2012 | Ngân hàng công bố lỗ 2 tỷ USD; thu hồi mô hình VaR do không chính xác (được phát hiện) | Ban lãnh đạo ngân hàng | PSI tr. 8, 11 |
| 12/2012 | Lỗ lũy kế đạt ít nhất 6,2 tỷ USD | Ngân hàng | PSI tr. 4, 87 |
| 15/3/2013 | Công bố báo cáo và điều trần (được xử lý) | Tiểu ban Điều tra Thượng viện | `docs/ho-so-ca/london-whale.md`, mục Mốc |

### Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Mô hình VaR mới được duyệt khi các yêu cầu sửa còn dở rồi đưa ngay vào dùng, dữ liệu nhập tay vào bảng tính có lỗi công thức nên rủi ro hiện thấp hơn thực tế; ngân hàng lỗ ít nhất 6,2 tỷ USD. | Hồ sơ ca 2, mục Sự kiện; PSI tr. 8 |
| 2 | Lỗi gì tồn tại? | Mô hình chưa hoàn tất kế hoạch sửa lỗi đã được đưa vào sản xuất; triển khai kém, nhập tay dễ lỗi, lỗi công thức và tính toán. Hồ sơ ca mô tả điều kiện duyệt là phải xây cơ sở dữ liệu nạp tự động. | PSI tr. 8, 180; hồ sơ ca 2, dữ kiện 2-4 |
| 3 | Ai đã thấy, khi nào? | Nhân viên Model Review Group thấy vấn đề khi rà soát (27-30/1/2012) qua kênh email nội bộ; kênh lẽ ra phải có là cổng "không còn điều kiện mở thì mới được dùng", nhưng không tồn tại. Một chuyên gia mô hình của CIO thấy VaR giảm 50% "rất đáng kể" nhưng không ai chất vấn. | PSI tr. 180-181 |
| 4 | Quyết định nào đã không được ra? | Giám đốc Rủi ro khối CIO chưa quyết định rằng mô hình VaR mới không được dùng để báo cáo hạn mức cho đến khi các yêu cầu sửa của bộ phận rà soát hoàn thành và có chữ ký xác nhận. Bỏ từ kỹ thuật thì câu vẫn còn nghĩa: chưa ai quyết định chặn việc dùng khi điều kiện chưa xong. | PSI tr. 180 (kế hoạch hành động không đặt hạn, không hoàn thành); tr. 181 ("chưa rà soát xong cũng cứ dùng") |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó? | Owner: Giám đốc Rủi ro khối CIO (CIO Chief Risk Officer, người rủi ro cao nhất của CIO). Người này chịu giải trình con số VaR trước hạn mức; người dựng và chạy bảng tính (custodian) không có quyền quyết định con số đủ tin để dùng. | PSI tr. 23 (chức danh); tr. 180 (VaR dùng cho hạn mức) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Kiểu 2, "Chính sách không ai thực thi": quy định mọi mô hình VaR phải được Model Review Group duyệt có trên giấy, nhưng không ai buộc làm theo. Dấu hiệu đo được: số yêu cầu sửa còn mở vào ngày dùng (thực tế khác 0, cần bằng 0); chênh VaR mô hình mới so với cũ khi chạy song song (thực tế 50%, ngưỡng đề xuất 20%). | PSI tr. 180 (không có hạn), tr. 181 (không chạy song song) |
| 7 | Thiệt hại theo 3 loại | **Trực tiếp:** lỗ ít nhất 6,2 tỷ USD (số trong hồ sơ ca và báo cáo). **Làm lại:** 3,6-12 triệu USD cho điều tra nội bộ, xây lại mô hình và cơ sở dữ liệu (giả định: 30-100 người × 6 tháng × 20 nghìn USD/người·tháng). **Cơ hội bị lỡ:** 0,2-0,5 tỷ USD, gồm lợi nhuận mất do vị thế phải đóng và nguồn lực quản lý chuyển sang xử lý khủng hoảng (giả định: 1-2,5% lợi nhuận ròng 2012 là 21,3 tỷ USD; độ tin cậy thấp). | PSI tr. 1, 4, 87 (trực tiếp); tr. 18 (lợi nhuận 21,3 tỷ); số làm lại và cơ hội là giả định |

### Phần B · Thẻ kiểm soát

#### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng "không còn điều kiện mở thì không vào sản xuất" cho mô hình |
| Đặt ở đâu | AI/mô hình: điểm phê duyệt mô hình |
| Ngưỡng hoặc điều kiện | Số yêu cầu sửa còn mở của mô hình bằng 0 thì mới chuyển trạng thái sang "sản xuất". Điều kiện đúng/sai, máy kiểm tra được. |
| Người ký (một chức danh) | Giám đốc Rủi ro Mô hình của tập đoàn (Head of Model Risk and Development) |
| Tự động thế nào | Hệ thống quản lý mô hình khóa quyền đặt trạng thái "sản xuất" khi còn điều kiện mở. Bỏ qua phải bằng override có chữ ký người ký và ghi log; không đổi trạng thái được mà không để lại dấu. |
| Bằng chứng để lại | Bản ghi phê duyệt kèm danh sách điều kiện và ngày đóng từng điều kiện |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | Xây khoảng 200 giờ × 150 USD = 30 nghìn USD; chạy khoảng 10 lần/năm (số lần đổi mô hình, giả định), gần 0 USD mỗi lần. Rủi ro: 1-3% mỗi năm (giả định) × 6,2 tỷ USD = 62-186 triệu USD. Đáng làm. |

#### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Chặn nhập tay vào đầu vào VaR, đối soát tự động với nguồn |
| Đặt ở đâu | Tạo hoặc thu thập dữ liệu: nạp đầu vào cho mô hình VaR |
| Ngưỡng hoặc điều kiện | Số ô đầu vào nhập tay không có phê duyệt bằng 0; mọi đầu vào có mã nguồn và hash. |
| Người ký (một chức danh) | Giám đốc Rủi ro khối CIO |
| Tự động thế nào | Bảng tính/pipeline VaR khóa ghi tay, tự đối soát với nguồn mỗi ngày; sai khác thì chặn và giữ số cũ. |
| Bằng chứng để lại | Log thay đổi đầu vào theo ngày |
| Đáng làm không | Xây khoảng 300 giờ × 150 USD = 45 nghìn USD; chạy mỗi ngày làm việc (khoảng 250 lần/năm), gần 0 USD mỗi lần. Rủi ro như thẻ 1 (62-186 triệu USD). Đáng làm. |

#### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Chạy song song mô hình VaR cũ và mới, chênh lệch lớn phải giải trình |
| Đặt ở đâu | AI/mô hình: theo dõi sau triển khai |
| Ngưỡng hoặc điều kiện | Chạy song song ít nhất 60 ngày (giả định; báo cáo nói thông thường là vài tháng). Chênh VaR trên 20% (giả định) giữa hai mô hình thì phải có giải trình bằng văn bản trước khi dùng số mới. |
| Người ký (một chức danh) | Giám đốc Rủi ro toàn tập đoàn (Chief Risk Officer) |
| Tự động thế nào | Job so sánh hằng ngày, tự cảnh báo khi chênh vượt ngưỡng và giữ số của mô hình cũ làm số chính thức cho đến khi người ký chấp thuận. |
| Bằng chứng để lại | Báo cáo so sánh theo ngày; bản giải trình có chữ ký |
| Đáng làm không | Xây khoảng 150 giờ × 150 USD = 22,5 nghìn USD; chạy mỗi ngày làm việc. Rủi ro như thẻ 1. Đáng làm. |

### Đề xuất của nhóm

Nhóm đề cử thẻ 1. Đây chỉ là một cờ trạng thái trong hệ thống quản lý mô hình (khoảng 30 nghìn USD), và chặn đúng mắt xích đã đứt: mô hình được đưa vào dùng khi các yêu cầu sửa chưa xong. Các thẻ 2 và 3 bổ trợ nhưng đắt hơn và chặn muộn hơn.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Khóa trạng thái "sản xuất" khi còn điều kiện mở | Giám đốc Rủi ro Mô hình của tập đoàn | 4 tuần, trước đợt phê duyệt mô hình kế tiếp | cao |
| Chặn nhập tay vào đầu vào VaR | Giám đốc Rủi ro khối CIO | 8 tuần | cao |
| Chạy song song cũ/mới, giải trình khi chênh trên 20% | Giám đốc Rủi ro toàn tập đoàn | 8 tuần | vừa |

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
| 12/5/2015 | Ngân sách 2015-16 đưa biện pháp vào | Chính phủ | RC tr. 379, 417 |
| 1/7/2016 | Hệ thống OCI chạy chính thức (lỗi bắt đầu) | Bộ DHS | RC tr. 137 |
| 9/2016 | Tăng từ khoảng 1.000 người lên 20.000 thông báo mỗi tuần | Bộ DHS | RC tr. xxvii |
| 12/2016 | Truyền thông đầy bài về nợ sai; hội đồng ACOSS viết thư chỉ ra số liệu sai do lấy trung bình | Tổ chức phúc lợi, người dân | RC tr. xxvii, 142 |
| 4/2017 | Thanh tra Chính phủ công bố báo cáo, kết luận quy tắc "đúng" | Thanh tra Chính phủ | RC tr. 176 |
| 19/11/2019 | Bộ trưởng thông báo ngừng đánh nợ chỉ dựa trên dữ liệu thuế; vụ Amato dàn xếp kèm tuyên bố của tòa (được phát hiện chính thức) | Bộ trưởng Dịch vụ Chính phủ, Tòa Liên bang | RC tr. xxix |
| 11/2020 | Dàn xếp vụ kiện tập thể (được xử lý) | Chính phủ | RC tr. xxix |
| 7/7/2023 | Công bố báo cáo Ủy ban Hoàng gia | Ủy ban Hoàng gia | `docs/ho-so-ca/robodebt.md`, mục Mốc |

### Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Hệ thống tự động tính nợ trợ cấp bằng thu nhập trung bình trong khi luật tính theo thu nhập thực của từng kỳ; cảnh báo có từ 2014 và 12/2016 nhưng không ai có quyền dừng, nên hệ thống chạy đến 19/11/2019 và nhà nước phải hoàn 746 triệu AUD. | Hồ sơ ca 3, mục Sự kiện; RC tr. xxix |
| 2 | Lỗi gì tồn tại? | Cách tính trung bình thu nhập năm chia đều cho từng kỳ trái với luật; 76% nợ do OCI tạo ra dựa trên trung bình (tính đến 27/1/2017: 99.404 người), thông báo nợ không giải thích cách tính. | Hồ sơ ca 3, dữ kiện 2-3; RC tr. xxvii |
| 3 | Ai đã thấy, khi nào? | Chuyên viên chính sách DSS năm 2014 (qua tư vấn nội bộ); ACOSS và truyền thông tháng 12/2016; Thanh tra Chính phủ tháng 4/2017 (nhưng kết luận quy tắc đúng). Kênh lẽ ra phải dùng: rà soát tính hợp pháp của quy tắc tính nợ trước khi chạy, và theo dõi tỷ lệ nợ bị đảo ngược sau khi chạy; cả hai không được dùng hoặc bị bỏ qua. | RC tr. 41, 142, 176 |
| 4 | Quyết định nào đã không được ra? | Deputy Secretary phụ trách Integrity chưa quyết định kiểm tra tính hợp pháp của cách tính bằng thu nhập trung bình (có ý kiến pháp lý bằng văn bản đối chiếu luật an sinh xã hội) trước khi chạy hàng loạt, và chưa quyết định dừng khi khiếu nại tăng cuối 2016. Bỏ từ kỹ thuật thì câu vẫn còn nghĩa. | RC tr. xxvii (ý kiến "pháp lý" nội bộ không dẫn điều luật nào); tr. xxvii ("đầu 2017... bất công, có thể trái luật... lẽ ra phải bỏ") |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó? | Owner: Deputy Secretary phụ trách Integrity của bộ DHS (chương trình thuộc quyền Deputy Secretary này). Người này quyết định cách tính phải bám luật và chịu giải trình khi nợ sai; bên vận hành hệ thống (custodian) chạy theo công thức được giao, không quyết công thức có hợp pháp không. | RC tr. 6 (chương trình thuộc quyền Deputy Secretary "Integrity and Information"); tr. 168 (không ai bảo đảm tính hợp pháp) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Kiểu 2, "Chính sách không ai thực thi": luật tính theo thu nhập từng kỳ có trên giấy nhưng hệ thống không bị buộc tuân thủ. Dấu hiệu đo được: tỷ lệ nợ chỉ dựa trên trung bình (thực tế 76% tại 27/1/2017, cần bằng 0); tỷ lệ nợ bị đảo ngược khi kháng nghị; số khiếu nại trên 1.000 nợ tạo ra. | RC tr. xxvii (76%); tr. xxviii (các quyết định của AAT hủy nợ vì trung bình không chứng minh được nợ) |
| 7 | Thiệt hại theo 3 loại | **Trực tiếp:** hoàn 746 triệu AUD cho khoảng 381.000 người; tổng nợ xóa hoặc giảm 1,751 tỷ AUD (đã gồm khoản hoàn, không cộng hai lần). **Làm lại:** 46-114 triệu AUD để rà lại hồ sơ (giả định: 381.000 hồ sơ × 2-5 giờ × 60 AUD/giờ). **Cơ hội bị lỡ:** 0,1-0,3 tỷ AUD, là nguồn lực tuân thủ bị dùng cho nợ sai thay vì phát hiện gian lận thật (giả định: 5-10% ngân sách tuân thủ trong 4 năm; độ tin cậy thấp). Tổn hại đối với con người không quy ra tiền, ghi là chưa đo. | RC tr. xxix, 402 (trực tiếp); số làm lại và cơ hội là giả định |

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
| Đáng làm không | Xây khoảng 400 giờ × 150 AUD = 60 nghìn AUD; chạy mỗi lô (20.000 thông báo mỗi tuần, khoảng 50 lô/năm). Rủi ro như thẻ 1 (khoảng 525 triệu AUD). Đáng làm. |

#### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Giám sát sau triển khai: tự dừng lô khi nợ bị đảo ngược nhiều |
| Đặt ở đâu | Theo dõi sau triển khai |
| Ngưỡng hoặc điều kiện | Tỷ lệ nợ bị đảo ngược khi kháng nghị trên 5% hoặc khiếu nại trên 10 mỗi 1.000 nợ trong tháng (cả hai là giả định) thì tự dừng gửi lô mới. |
| Người ký (một chức danh) | Tổng Giám đốc Khối Tuân thủ Khách hàng (General Manager, Customer Compliance Division) |
| Tự động thế nào | Job hằng tháng tính tỷ lệ từ hệ thống kháng nghị, tự dừng gửi lô mới và báo người ký; chỉ người ký mở lại được. |
| Bằng chứng để lại | Báo cáo hằng tháng và log dừng lô |
| Đáng làm không | Xây khoảng 200 giờ × 150 AUD = 30 nghìn AUD; chạy 12 lần/năm. Rủi ro như thẻ 1. Đáng làm. |

### Đề xuất của nhóm

Nhóm đề cử thẻ 1. Quy tắc tính nợ đổi rất ít lần mỗi năm nên chi phí chạy gần như bằng 0, và thẻ chặn từ gốc: không quy tắc nào vào sản xuất khi chưa có người ký xác nhận hợp pháp. Thẻ 3 là lớp bổ sung rẻ nhưng chỉ chặn sau khi nợ đã gửi.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Cổng phiếu pháp lý cho mọi quy tắc tính nợ | Tổng cố vấn pháp lý của bộ DHS | 3 tuần, trước lần đổi quy tắc kế tiếp | cao |
| Chặn nợ thiếu bằng chứng thu nhập từng kỳ trước khi gửi | Deputy Secretary phụ trách Integrity | 8 tuần | cao |
| Giám sát tỷ lệ đảo ngược, tự dừng lô | Tổng Giám đốc Khối Tuân thủ Khách hàng | 6 tuần | vừa |
