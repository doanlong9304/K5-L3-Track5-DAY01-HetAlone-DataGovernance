# Báo cáo nhóm · Mổ xẻ một sự cố

- **Nhóm:** HetAlone
- **Thành viên:** Đoàn Gia Long (người làm ca này), Đoàn Xuân Duy Bảo (soát)
- **Ca được giao:** Ca 1 · Mars Climate Orbiter (NASA, 1999)

Nguồn chính: NASA, *Mars Climate Orbiter Mishap Investigation Board Phase I Report*, 10/11/1999 (viết tắt "MIB"; "tr." là số trang của báo cáo gốc). Xem [hồ sơ ca](../../docs/ho-so-ca/mars-climate-orbiter.md).

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

- **Kết luận:** Tàu Mars Climate Orbiter mất ngày 23/9/1999 không phải vì thiếu quy định, mà vì quy định đơn vị (SIS) và quy trình báo bất thường (ISA) không ai thực thi: sai lệch bị thấy từ 4/1999 nhưng chỉ trao đổi qua email, không có người được giao quyền chốt.
- **Con số đáng chú ý nhất:** Lỗi bị thấy khoảng 5–6 tháng trước khi mất tàu, nhưng chỉ được xác định chính thức 6 ngày sau khi tàu đã mất (29/9/1999), làm mất con tàu trị giá khoảng 125 triệu USD.
- **Đề nghị:** Kỹ sư trưởng phần mềm mặt đất của dự án triển khai kiểm tra tự động đơn vị và khoảng giá trị cho mọi file AMD trước khi nạp, và Giám đốc dự án Mars Polar Lander bổ nhiệm Mission Manager; cả hai xong trước EDL của Mars Polar Lander (3/12/1999).

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| 11/12/1998 | Phóng tàu. Phần mềm SM_FORCES xuất lbf·s đã nằm sẵn trong hệ thống mặt đất. 4 tháng đầu, file AMD chưa được dùng để xác định quỹ đạo vì lỗi định dạng | Kỹ sư phần mềm mặt đất của nhà thầu (bên tạo file AMD) | MIB tr. 6, 9 (ngày phóng); tr. 17 (4 tháng đầu không dùng file) |
| 4/1999 | **Lỗi bắt đầu:** đội vận hành bắt đầu dùng file AMD đúng định dạng nhưng sai đơn vị để xác định quỹ đạo | Kỹ sư dẫn đường vận hành (bên dùng file AMD) | MIB tr. 18 |
| 4/1999 | **Có người thấy:** nhận ra các lần AMD bị mô hình hóa sai | Kỹ sư dẫn đường vận hành | MIB tr. 18 |
| 4–9/1999 | **Cảnh báo bị bỏ qua (1):** sai số dẫn đường chỉ được báo cáo không chính thức, xử lý qua email, không mở phiếu ISA | Kỹ sư dẫn đường vận hành | MIB tr. 13, 22 |
| 8/9 và 15/9/1999 | TCM-4 được tính (8/9) và thực hiện (15/9). Sai lệch AMD vẫn chưa có kết luận | Kỹ sư dẫn đường vận hành | MIB tr. 13 |
| Ngay trước 23/9/1999 | **Cảnh báo bị bỏ qua (2):** cận điểm ước tính xuống khoảng 110 km (kế hoạch 226 km, ngưỡng sống sót 80 km). TCM-5 chỉ được bàn miệng, không thực hiện | MIB không nêu người quyết. Chính khoảng trống này là vị trí Mission Manager bị bỏ trống | MIB tr. 13 (cận điểm); tr. 19 (TCM-5) |
| 23/9/1999 | **Mất tàu** khi vào quỹ đạo sao Hỏa | — | MIB tr. 6; hồ sơ ca |
| 27/9/1999 | Đội dẫn đường hỏi ý kiến kỹ sư tàu về sai lệch | Kỹ sư dẫn đường vận hành, kỹ sư tàu vũ trụ | MIB tr. 14 |
| 29/9/1999 | **Được phát hiện (chính thức):** xác định xung lực AMD thấp hơn thực tế 4,45 lần do dữ liệu giao theo lbf·s thay vì N·s | MIB không nêu chức danh người phát hiện | MIB tr. 14 |
| 15/10/1999 | Lập Ban điều tra sự cố (MIB) | Phó Tổng Giám đốc NASA phụ trách Khoa học Vũ trụ (Associate Administrator for Space Science) | MIB tr. 15 |
| 10/11/1999 | **Được xử lý:** công bố báo cáo MIB giai đoạn I, gồm nguyên nhân gốc và khuyến nghị cho Mars Polar Lander | Chủ tịch Ban điều tra sự cố | MIB, trang bìa; hồ sơ ca |

**Thời gian phát hiện:** khoảng **5–6 tháng** (từ 4/1999 đến 29/9/1999, tức khoảng 150–180 ngày). Nếu tính từ lúc phóng tàu (11/12/1998), con số là **292 ngày**. Điểm đáng chú ý: lỗi bắt đầu tác động và bị thấy gần như **cùng lúc (4/1999)**. Toàn bộ 5–6 tháng trễ nằm ở khoảng giữa "có người thấy" và "được phát hiện chính thức". Mốc chính thức đến **6 ngày sau khi tàu đã mất**. Đây là bằng chứng cho Kiểu 2: chính sách (SIS, ISA) đã có nhưng không ai thực thi.

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Phần mềm mặt đất của nhà thầu xuất xung lực theo lbf·s thay vì N·s như SIS quy định; người thấy sai lệch từ 4/1999 chỉ trao đổi qua email thay vì mở phiếu ISA theo quy trình xử lý bất thường chính thức, nên tàu vào quỹ đạo quá thấp và bị mất ngày 23/9/1999. | MIB tr. 6, 16, 18, 22 |
| 2 | Lỗi gì tồn tại? | Lỗi đơn vị giữa hai bên giao nhận dữ liệu. File AMD do SM_FORCES tạo ra ghi xung lực bằng lbf·s thay vì N·s, nên mọi giá trị bị lệch hệ số 4,45. Đặc tả giao tiếp phần mềm (SIS) quy định hệ mét nhưng "không được tuân theo". Đi kèm là lỗi quy trình: khâu kiểm định phần mềm mặt đất không bắt được lỗi này (nguyên nhân góp phần số 8). | MIB tr. 14, 16 (đơn vị, hệ số 4,45, SIS); tr. 6 (nguyên nhân góp phần số 8) |
| 3 | Ai đã thấy, khi nào? | Đội Dẫn đường (Navigation Team) ở JPL. Từ tháng 4/1999, đội thấy rõ các lần hiệu chỉnh động lượng (AMD) bị mô hình hóa sai. Suốt mùa xuân và mùa hè 1999, sai số dẫn đường chỉ được báo cáo không chính thức. Khi dữ liệu mâu thuẫn, đội dựa vào email để xử lý thay vì dùng quy trình chính thức ISA (Incident, Surprise, Anomaly). Trước khi vào quỹ đạo, cận điểm ước tính đã xuống tới khoảng 110 km, so với kế hoạch 226 km và ngưỡng tối thiểu để tàu sống sót là 80 km. | MIB tr. 18 (thấy từ 4/1999); tr. 13 (báo cáo không chính thức; cận điểm 110/226/80 km); tr. 22 (email thay ISA) |
| 4 | Quyết định nào đã không được ra? | Không ai được giao quyền quyết định mở phiếu ISA và buộc điều tra tận gốc sai lệch AMD khi sai số dẫn đường quanh các lần AMD lệch có hệ thống từ tháng 4/1999, nên vấn đề chỉ trôi qua email và không bao giờ trở thành quyết định chính thức. Hệ quả: không có cổng go/no-go nào buộc phải làm TCM-5, việc này chỉ được bàn miệng và không bao giờ được thực thi. | MIB tr. 18, 22 (ISA); tr. 19 (TCM-5) |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | Owner, chức danh: Mission Manager (Quản lý nhiệm vụ). Lý do: người này có quyền chốt và chịu trách nhiệm giải trình với dữ liệu dẫn đường và các quyết định vận hành như mở ISA hay làm TCM-5, trong khi người thấy lỗi chỉ là consumer (người dùng dữ liệu AMD để tính quỹ đạo) nên không có quyền chốt. Báo cáo MIB khuyến nghị bổ nhiệm một mission manager (tr. 33), cho thấy vị trí này đã bị bỏ trống. | MIB tr. 33 (mission manager); tr. 21 (tổ chức kỹ thuật hệ thống cho TCM-5) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Kiểu 2 · Chính sách không ai thực thi: đặc tả giao tiếp SIS đã quy định hệ mét và quy trình ISA đã có sẵn, nhưng file AMD vẫn ghi lbf·s mà không bị kiểm tra, còn sai lệch quỹ đạo chỉ được trao đổi qua email chứ không đi vào quy trình ISA. Dấu hiệu lẽ ra đo được: ① kiểm tra đơn vị và giá trị file AMD so với SIS ngay khi giao nhận, vì tỷ lệ lệch cố định 4,45 rất dễ phát hiện; ② sai số dẫn đường quanh các sự kiện AMD lệch có hệ thống từ tháng 4/1999; ③ cận điểm ước tính tụt dần về gần ngưỡng 80 km trước khi vào quỹ đạo. | ① MIB tr. 14, 16; ② tr. 13, 18; ③ tr. 13 |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | Trực tiếp: mất tàu quỹ đạo, khoảng 125 triệu USD (nguồn: CNN, 30/9/1999, dẫn kết quả rà soát của NASA). Cả chương trình Mars Surveyor '98 (tàu quỹ đạo và tàu đổ bộ) là 327,6 triệu USD.<br>Làm lại (ước đoán 2–10 triệu USD; giả định: 40–80 người × 3–6 tháng × 15–20 nghìn USD/người/tháng): chi phí cho ba nhóm điều tra, rà soát đơn vị và mức tuân thủ SIS của phần mềm Mars Polar Lander, chuẩn bị TCM-5 và quy trình EDL cho MPL. Cơ hội bị lỡ: mất dữ liệu khí hậu và khí quyển sao Hỏa của nhiệm vụ khoa học chính (khoảng một năm sao Hỏa quan sát), và mất trạm chuyển tiếp liên lạc dự kiến cho Mars Polar Lander. Không định lượng được vì dữ liệu khoa học không có giá thị trường. Nếu buộc phải quy đổi, có thể lấy phần chi phí vận hành nhiệm vụ làm cận trên. | Trực tiếp: CNN 30/9/1999 (ngoài MIB); làm lại: MIB tr. 16, 21 |

## Phần B · Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm tra hợp đồng dữ liệu (đơn vị và khoảng giá trị) cho mọi file AMD trước khi nạp vào phần mềm dẫn đường |
| Đặt ở đâu | Bước thu nhận/nạp dữ liệu (ingestion), tại điểm giao file từ nhà thầu sang JPL |
| Ngưỡng hoặc điều kiện | File phải có trường đơn vị = N·s đúng theo SIS. Giá trị xung lực phải nằm trong ±10% giá trị tính độc lập từ telemetry của tàu cho cùng sự kiện. Lệch quá 10%, hoặc tỷ lệ gần 4,45, thì từ chối nạp |
| Người ký (một chức danh) | Kỹ sư trưởng phần mềm mặt đất của dự án (Project Ground Software Lead), người chịu trách nhiệm tuân thủ SIS |
| Tự động thế nào | Kiểm tra schema và khoảng giá trị chạy trong pipeline nạp. File không đạt bị chặn và tự sinh cảnh báo. Muốn bỏ qua phải có chữ ký điện tử của người ký nêu trên |
| Bằng chứng để lại | Log kiểm tra cho từng file (thời gian, kết quả, giá trị so sánh). Bản ghi mọi lần bỏ qua kèm chữ ký |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | Có. Chi phí: xây khoảng 2–4 tuần công (khoảng 20–40 nghìn USD), mỗi lần chạy gần như bằng 0, khoảng vài trăm file mỗi nhiệm vụ. Lợi ích kỳ vọng: giả định 1–5% xác suất xảy ra lỗi giao tiếp đơn vị trong một nhiệm vụ, nhân với 125 triệu USD, được 1,25–6,25 triệu USD, gấp hơn 30 lần chi phí |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Sai số dẫn đường vượt ngưỡng thì tự mở phiếu ISA, và phiếu phải được đóng trước lần hiệu chỉnh kế tiếp |
| Đặt ở đâu | Bước sử dụng/giám sát (vận hành dẫn đường), tại mỗi lần cập nhật nghiệm quỹ đạo |
| Ngưỡng hoặc điều kiện | Sai số quanh sự kiện AMD vượt 2σ trong 3 lần liên tiếp, hoặc có độ lệch hệ thống cùng dấu, thì mở phiếu ISA. Phiếu chỉ được đóng khi có nguyên nhân gốc và cách khắc phục |
| Người ký (một chức danh) | Trưởng đội Dẫn đường (Navigation Team Chief) ký đóng phiếu |
| Tự động thế nào | Phần mềm dẫn đường tính sai số sau mỗi lần cập nhật và gọi hệ thống ISA để tạo phiếu. Lệnh TCM tiếp theo không được nạp nếu còn phiếu ISA dẫn đường đang mở |
| Bằng chứng để lại | Phiếu ISA (thời điểm mở, dữ liệu sai số, nguyên nhân gốc, người ký đóng). Không dùng email làm hồ sơ |
| Đáng làm không | Có. Chi phí: tích hợp khoảng 1–2 tháng công (khoảng 30–60 nghìn USD). Mỗi phiếu tốn vài giờ công, khoảng 10–30 phiếu mỗi nhiệm vụ (khoảng 5–20 nghìn USD). Lợi ích kỳ vọng: giả định cảnh báo bị bỏ sót qua kênh không chính thức có 2–5% khả năng gây mất tàu, nhân với 125 triệu USD, được 2,5–6,25 triệu USD |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng go/no-go trước khi vào quỹ đạo: bắt buộc quyết định TCM-5 bằng văn bản |
| Đặt ở đâu | Bước ra quyết định/vận hành, khoảng 48 giờ trước MOI (Mars Orbit Insertion) |
| Ngưỡng hoặc điều kiện | Cận trên 3σ của độ cao cận điểm ước tính phải ≥ 150 km (ngưỡng an toàn là 80 km, MIB tr. 13), và không còn phiếu ISA dẫn đường nào mở. Không đạt một trong hai điều kiện thì bắt buộc thực hiện TCM-5, hoặc phải có văn bản chấp nhận rủi ro |
| Người ký (một chức danh) | Mission Manager, đúng vị trí báo cáo khuyến nghị lập |
| Tự động thế nào | Hệ thống lập lệnh tự lấy nghiệm quỹ đạo mới nhất và trạng thái ISA, rồi hiện kết quả đạt/không đạt. Chuỗi lệnh MOI bị khóa cho đến khi có chữ ký điện tử trên bản ghi cổng |
| Bằng chứng để lại | Bản ghi phê duyệt cổng (số liệu cận điểm, danh sách ISA, quyết định, chữ ký, thời gian) |
| Đáng làm không | Có. Chi phí: chuẩn bị sẵn quy trình TCM-5 và chạy cổng 1 lần mỗi nhiệm vụ, khoảng 50–150 nghìn USD (báo cáo cho biết TCM-5 không làm được một phần vì chưa có quy trình dự phòng, MIB tr. 19). Lợi ích kỳ vọng: giả định 5–10% xác suất vào quỹ đạo với sai số lớn, nhân với 125 triệu USD, được 6,25–12,5 triệu USD |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

**Thẻ 1: Kiểm tra hợp đồng dữ liệu (đơn vị và khoảng giá trị) cho mọi file AMD trước khi nạp vào phần mềm dẫn đường.** Đây là thẻ rẻ nhất trong ba thẻ: xây mất khoảng 2–4 tuần công (khoảng 20–40 nghìn USD), mỗi lần chạy gần như không tốn gì. Lợi ích kỳ vọng ước tính 1,25–6,25 triệu USD, gấp hơn 30 lần chi phí. Thẻ này cũng chặn sự cố sớm nhất: nó chặn ngay ở khâu nạp, tức là ở bước ① "lỗi tồn tại" của chuỗi. Thẻ này không cần ai nhớ mà báo cáo lên. Ca MCO cho thấy việc báo lên bằng con người đã thất bại, vì người thấy lỗi chỉ trao đổi qua email. 

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Triển khai Thẻ 1: kiểm tra hợp đồng dữ liệu (đơn vị, khoảng giá trị) cho mọi file AMD trước khi nạp vào phần mềm dẫn đường | Kỹ sư trưởng phần mềm mặt đất của dự án | Trước EDL của Mars Polar Lander (3/12/1999) | Cao |
| Triển khai Thẻ 2: sai số dẫn đường vượt ngưỡng thì tự mở phiếu ISA, phiếu phải đóng trước lần hiệu chỉnh kế tiếp | Trưởng đội Dẫn đường (Navigation Team Chief) | Trước lần hiệu chỉnh quỹ đạo kế tiếp của Mars Polar Lander | Vừa |
| Bổ nhiệm Mission Manager cho dự án, có quyền ký cổng go/no-go | Giám đốc dự án Mars Polar Lander | Trước EDL của Mars Polar Lander (3/12/1999) | Cao |
| Triển khai Thẻ 3: cổng go/no-go bắt buộc quyết định TCM-5 bằng văn bản trước điểm tới hạn | Mission Manager | Trước EDL của Mars Polar Lander (3/12/1999) | Cao |
