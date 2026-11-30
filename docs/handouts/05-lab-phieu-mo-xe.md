# Lab · Mổ xẻ một sự cố (theo nhóm · 50 phút)

Mỗi nhóm nhận một ca trong [ho-so-ca/](../ho-so-ca/), điền Phần A, viết 3 thẻ kiểm soát ở Phần B, trình bày 2 phút trên giấy A1. Cả lớp bình chọn kiểm soát **rẻ nhất mà vẫn chặn được sự cố**.

Nhịp: 0–5′ giao ca · 5–20′ Phần A · 20–35′ Phần B · 35–47′ trình bày (nhóm cùng ca chỉ nêu điểm khác) · 47–50′ bình chọn.

Bài được chấm theo [thang 100 điểm](07-phieu-ra-lop-va-thang-cham.md#thang-chấm-lab-theo-nhóm--100-điểm); đọc trước khi làm.
**Đoàn Gia Long** - Ca 1 Mars Climate Orbiter (NASA, 1999)
## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Bài video | Trả lời |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | | Phần mềm mặt đất "Small Forces" của nhà thầu xuất xung lực theo lbf·s, trái với đặc tả giao tiếp yêu cầu N·s. Đội dẫn đường đã thấy quỹ đạo lệch từ nhiều tháng trước nhưng chỉ trao đổi qua email. Kết quả là tàu vào quỹ đạo quá thấp và bị mất ngày 23/9/1999 (MIB tr. 6, 16). |
| 2 | Lỗi gì tồn tại? | 3 | Lỗi đơn vị giữa hai bên giao nhận dữ liệu. File AMD do SM_FORCES tạo ra ghi xung lực bằng lbf·s thay vì N·s, nên mọi giá trị bị lệch hệ số 4,45 (MIB tr. 14, 16). Đặc tả giao tiếp phần mềm (SIS) quy định hệ mét nhưng "không được tuân theo" (tr. 16). Đi kèm là lỗi quy trình: khâu kiểm định phần mềm mặt đất không bắt được lỗi này (nguyên nhân góp phần số 8, tr. 6). |
| 3 | Ai đã thấy, khi nào? Trỏ tới chi tiết trong hồ sơ | 3 | 	Đội Dẫn đường (Navigation Team) ở JPL. Từ tháng 4/1999, đội thấy rõ các lần hiệu chỉnh động lượng (AMD) bị mô hình hóa sai (MIB tr. 18). Suốt mùa xuân và mùa hè 1999, sai số dẫn đường chỉ được báo cáo không chính thức (tr. 13). Khi dữ liệu mâu thuẫn, đội dựa vào email để xử lý thay vì dùng quy trình chính thức ISA (Incident, Surprise, Anomaly) (tr. 22). Trước khi vào quỹ đạo, cận điểm ước tính đã xuống tới khoảng 110 km, so với kế hoạch 226 km và ngưỡng tối thiểu để tàu sống sót là 80 km (tr. 13). |
| 4 | Quyết định nào đã không được ra? | 3 | 	(a) Không mở phiếu ISA, nên không có quyết định chính thức buộc phải điều tra tận gốc sai lệch AMD (tr. 22). (b) Không thực hiện lần hiệu chỉnh quỹ đạo TCM-5. Việc này chỉ được "bàn miệng" và "không bao giờ được thực thi" (tr. 19). Không ai ký một quyết định go/no-go về việc có hiệu chỉnh trước khi vào quỹ đạo hay không. |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó: owner, steward, custodian hay consumer? | 2 | 	Owner, ở đây là người chịu trách nhiệm cuối cùng về dữ liệu dẫn đường và kết quả nhiệm vụ. Đội Dẫn đường là consumer: họ thấy lỗi nhưng không có quyền và quy trình để chốt. Nhà thầu (Lockheed Martin) tạo và chuyển file là custodian/producer. Người lẽ ra giữ vai trò steward, tức người giữ cho SIS và đơn vị được tuân thủ, thì không có. Chính báo cáo khuyến nghị bổ nhiệm một mission manager (tr. 33) và lập tổ chức kỹ thuật hệ thống cho TCM-5 (tr. 21), tức là thừa nhận vị trí ra quyết định đang bị bỏ trống. |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | 4 | 	Kiểu hỏng gần nhất: dữ liệu sai định nghĩa/ngữ nghĩa giữa bên tạo và bên dùng (vi phạm hợp đồng dữ liệu SIS), cộng thêm việc không có chủ sở hữu cho tín hiệu cảnh báo. (Hãy đối chiếu với đúng tên 5 kiểu trong bài video 4.) Ba dấu hiệu lẽ ra đo được: ① Kiểm tra đơn vị và giá trị file AMD so với SIS ngay từ lúc giao nhận. Tỷ lệ lệch cố định 4,45 rất dễ phát hiện (tr. 14, 16). ② Sai số dẫn đường quanh các sự kiện AMD lệch có hệ thống từ tháng 4/1999 (tr. 13, 18). ③ Cận điểm ước tính tụt dần về gần ngưỡng 80 km trước khi vào quỹ đạo (tr. 13). |
| 7 | Xếp thiệt hại vào 3 loại: trực tiếp, làm lại, cơ hội bị lỡ. Số nào là ước đoán thì ghi khoảng và giả định | 3 | Trực tiếp: mất tàu quỹ đạo. Con số thường được NASA và báo chí nêu là khoảng 125 triệu USD. Cả chương trình Mars Surveyor '98 (tàu quỹ đạo và tàu đổ bộ) là 327,6 triệu USD. Hai con số này lấy từ nguồn ngoài báo cáo MIB. Làm lại (ước đoán: 2–10 triệu USD): chi phí cho ba nhóm điều tra, rà soát đơn vị và mức độ tuân thủ SIS của phần mềm Mars Polar Lander (tr. 16), chuẩn bị TCM-5 và quy trình EDL cho MPL (tr. 21). |

## Phần B · Thẻ kiểm soát (mỗi nhóm 3 thẻ)

Thẻ 1
| Mục | Ghi gì |
|---|---|
| Tên kiểm soát | Kiểm tra hợp đồng dữ liệu (đơn vị và khoảng giá trị) cho mọi file AMD trước khi nạp vào phần mềm dẫn đường |
| Đặt ở đâu | Bước thu nhận/nạp dữ liệu (ingestion), tại điểm giao file từ nhà thầu sang JPL |
| Ngưỡng hoặc điều kiện | File phải có trường đơn vị = N·s đúng theo SIS. Giá trị xung lực phải nằm trong ±10% giá trị tính độc lập từ telemetry của tàu cho cùng sự kiện. Lệch quá 10%, hoặc tỷ lệ gần 4,45, thì từ chối nạp |
| Người ký | Kỹ sư trưởng phần mềm mặt đất của dự án (Project Ground Software Lead), người chịu trách nhiệm tuân thủ SIS |
| Tự động thế nào | Kiểm tra schema và khoảng giá trị chạy trong pipeline nạp. File không đạt bị chặn và tự sinh cảnh báo. Muốn bỏ qua phải có chữ ký điện tử của người ký nêu trên |
| Bằng chứng để lại | Log kiểm tra cho từng file (thời gian, kết quả, giá trị so sánh). Bản ghi mọi lần bỏ qua kèm chữ ký |
| Đáng làm không | Có. Chi phí: xây khoảng 2–4 tuần công (khoảng 20–40 nghìn USD), mỗi lần chạy gần như bằng 0, khoảng vài trăm file mỗi nhiệm vụ. Lợi ích kỳ vọng: giả định 1–5% xác suất xảy ra lỗi giao tiếp đơn vị trong một nhiệm vụ, nhân với 125 triệu USD, được 1,25–6,25 triệu USD, gấp hơn 30 lần chi phí |

Thẻ 2
| Mục | Ghi gì |
|---|---|
| Tên kiểm soát | Sai số dẫn đường vượt ngưỡng thì tự mở phiếu ISA, và phiếu phải được đóng trước lần hiệu chỉnh kế tiếp |
| Đặt ở đâu | Bước sử dụng/giám sát (vận hành dẫn đường), tại mỗi lần cập nhật nghiệm quỹ đạo |
| Ngưỡng hoặc điều kiện | Sai số quanh sự kiện AMD vượt 2σ trong 3 lần liên tiếp, hoặc có độ lệch hệ thống cùng dấu, thì mở phiếu ISA. Phiếu chỉ được đóng khi có nguyên nhân gốc và cách khắc phục |
| Người ký | Trưởng đội Dẫn đường (Navigation Team Chief) ký đóng phiếu |
| Tự động thế nào | Phần mềm dẫn đường tính sai số sau mỗi lần cập nhật và gọi hệ thống ISA để tạo phiếu. Lệnh TCM tiếp theo không được nạp nếu còn phiếu ISA dẫn đường đang mở |
| Bằng chứng để lại | Phiếu ISA (thời điểm mở, dữ liệu sai số, nguyên nhân gốc, người ký đóng). Không dùng email làm hồ sơ |
| Đáng làm không | Có. Chi phí: tích hợp khoảng 1–2 tháng công (khoảng 30–60 nghìn USD). Mỗi phiếu tốn vài giờ công, khoảng 10–30 phiếu mỗi nhiệm vụ (khoảng 5–20 nghìn USD). Lợi ích kỳ vọng: giả định cảnh báo bị bỏ sót qua kênh không chính thức có 2–5% khả năng gây mất tàu, nhân với 125 triệu USD, được 2,5–6,25 triệu USD |

Thẻ 3
| Mục | Ghi gì |
|---|---|
| Tên kiểm soát | Cổng go/no-go trước khi vào quỹ đạo: bắt buộc quyết định TCM-5 bằng văn bản |
| Đặt ở đâu | Bước ra quyết định/vận hành, khoảng 48 giờ trước MOI (Mars Orbit Insertion) |
| Ngưỡng hoặc điều kiện | Cận trên 3σ của độ cao cận điểm ước tính phải ≥ 150 km (ngưỡng an toàn là 80 km, tr. 13), và không còn phiếu ISA dẫn đường nào mở. Không đạt một trong hai điều kiện thì bắt buộc thực hiện TCM-5, hoặc phải có văn bản chấp nhận rủi ro |
| Người ký | Mission Manager, đúng vị trí báo cáo khuyến nghị lập |
| Tự động thế nào | Hệ thống lập lệnh tự lấy nghiệm quỹ đạo mới nhất và trạng thái ISA, rồi hiện kết quả đạt/không đạt. Chuỗi lệnh MOI bị khóa cho đến khi có chữ ký điện tử trên bản ghi cổng |
| Bằng chứng để lại | Bản ghi phê duyệt cổng (số liệu cận điểm, danh sách ISA, quyết định, chữ ký, thời gian) |
| Đáng làm không | Có. Chi phí: chuẩn bị sẵn quy trình TCM-5 và chạy cổng 1 lần mỗi nhiệm vụ, khoảng 50–150 nghìn USD (báo cáo cho biết TCM-5 không làm được một phần vì chưa có quy trình dự phòng, tr. 19). Lợi ích kỳ vọng: giả định 5–10% xác suất vào quỹ đạo với sai số lớn, nhân với 125 triệu USD, được 6,25–12,5 triệu USD |

Thẻ ghi "nâng cao nhận thức" hay "chú ý hơn" không đạt: thiếu ngưỡng, người ký, cách tự động và bằng chứng.
