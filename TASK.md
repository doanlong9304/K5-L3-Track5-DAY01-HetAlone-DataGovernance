# TASK · Nhóm HetAlone · Track 5 · Day 01

Phân công cho nhóm 2 người: **L** (Đoàn Gia Long) và **B** (Đoàn Xuân Duy Bảo). Chấm theo [`Rubric.md`](Rubric.md): lab nhóm 100 điểm + phiếu ra lớp cá nhân 0/1/2.

> Nguyên tắc chung: mỗi kết luận trỏ tới bằng chứng (tệp, ngày, dòng); vai trò ghi **một chức danh**, không ghi phòng ban hay "IT"; thẻ kiểm soát đủ 4 tiêu chí (ngưỡng, người ký, tự động, bằng chứng). Không đưa dữ liệu cá nhân thật vào bài. Không sửa `data/`, `labkit/`.

## 0. Vai trò trong nhóm (handout 06, Bước 1)

| Vai | Người giữ | Ghi chú |
|---|---|---|
| Trưởng nhóm (A của nhóm, ký nộp) | **L** | giữ tiến độ, chạy `check_submission`, nộp bài |
| Steward dữ liệu | **L** | giữ định nghĩa, quy tắc chất lượng; soát tính nhất quán thuật ngữ trong REPORT |
| Phụ trách quyền riêng tư | **B** | đối chiếu Luật 91/2025 (handout 09), soát chỗ dùng dữ liệu cá nhân |
| Phụ trách rủi ro AI | **B** | theo dõi mô hình CaseCo, ba điểm kiểm soát AI; soát các thẻ kiểm soát có dính AI |
| Người trình bày | **L + B** | mỗi người trình bày ca của mình (2 phút mỗi ca) |

→ Cập nhật cột "Vai trò" và "Phần việc phụ trách" trong [`TEAM.md`](TEAM.md) theo bảng này.

## 1. Chuẩn bị (trước buổi học) · cả hai

| # | Việc | Người | Xong |
|---|---|---|---|
| 1.1 | `pip install -r requirements.txt` → `python scripts/prepare_data.py` → `python check_setup.py` (in "Sẵn sàng") | L, B | [ ] |
| 1.2 | Đọc [README](README.md), [Rubric](Rubric.md), [REPORT_TEMPLATE](REPORT_TEMPLATE.md) | L, B | [ ] |
| 1.3 | Đọc [Hồ sơ CaseCo](docs/handouts/01-ho-so-caseco.md) và cả 3 [hồ sơ ca](docs/ho-so-ca/) | L, B | [ ] |
| 1.4 | Đọc trích luật: [Luật Dữ liệu 60/2024](docs/handouts/08-trich-luat-du-lieu-60-2024.md) | L | [ ] |
| 1.5 | Đọc trích luật: [Luật BVDLCN 91/2025](docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md) | B | [ ] |
| 1.6 | Mở [`example.ipynb`](example.ipynb) xem dữ liệu và hình `L.viz.*` trông ra sao | L, B | [ ] |
| 1.7 | Tạo repo nhóm `K5-L3-Track5-DAY01-HetAlone-DataGovernance`, mời B vào | L | [x] |

## 2. Ba vòng khởi động (trong lớp, cá nhân rồi so cặp, không chấm)

| # | Việc | Người | Xong |
|---|---|---|---|
| 2.1 | Vòng 1 · Ai quyết định? ([handout 02](docs/handouts/02-vong-1-ai-quyet-dinh.md)): mỗi người làm riêng 5 thẻ rồi so | L, B | [ ] |
| 2.2 | Vòng 2 · Một dòng RACI ([handout 03](docs/handouts/03-vong-2-mau-raci.md)): làm riêng rồi so | L, B | [ ] |
| 2.3 | Vòng 3 · Ca nào thiếu gì? ([handout 04](docs/handouts/04-vong-3-the-ca.md)): L dẫn Tàu sao Hỏa, B dẫn Robodebt, London Whale làm chung | L, B | [ ] |

Ghi lại các điểm hai người bất đồng: đó là nguyên liệu cho phần lập luận ở REPORT.

## 3. Lab · Mổ xẻ sự cố → `capstone/hetalone/` (chấm 100 điểm)

Mỗi người làm **một ca** và viết **một báo cáo riêng** theo đầy đủ [`REPORT_TEMPLATE.md`](REPORT_TEMPLATE.md) (tóm tắt lãnh đạo, dòng thời gian, Phần A, 3 thẻ ở Phần B, đề xuất). Người kia soát chéo theo rubric.

> ⚠️ Handout 05 ghi "mỗi nhóm nhận **một ca**". Nhóm làm 2 ca là làm thêm: **xác nhận với giảng viên** rằng nộp 2 báo cáo được chấp nhận, và hỏi bài nào được dùng để chấm điểm nhóm.

### 3a. Phân công theo ca

| Ca | Người làm | Tệp báo cáo | Người soát |
|---|---|---|---|
| Ca 1 · [Mars Climate Orbiter](docs/ho-so-ca/mars-climate-orbiter.md) | **L** | `capstone/hetalone/REPORT-ca1-mars-climate-orbiter.md` | B |
| Ca 3 · [Robodebt](docs/ho-so-ca/robodebt.md) | **B** | `capstone/hetalone/REPORT-ca3-robodebt.md` | L |

### 3b. Việc trong mỗi báo cáo (mỗi người tự làm cho ca của mình)

| # | Việc | Xong (L) | Xong (B) |
|---|---|---|---|
| 3.1 | Chép `REPORT_TEMPLATE.md` thành tệp báo cáo của ca mình, điền Nhóm / Thành viên / Ca | [ ] | [ ] |
| 3.2 | Dòng thời gian (ghi rõ thời gian phát hiện) + Phần A câu 1–7, mỗi câu có bằng chứng | [ ] | [ ] |
| 3.3 | Phần B: 3 thẻ kiểm soát, mỗi thẻ có "Đáng làm không" | [ ] | [ ] |
| 3.4 | "Đề xuất của nhóm": kiểm soát "rẻ nhất mà vẫn chặn được sự cố" + bảng việc cần làm | [ ] | [ ] |
| 3.5 | "Tóm tắt cho lãnh đạo" (viết **sau cùng**, ≤ 3 câu) | [ ] | [ ] |
| 3.6 | Viết theo lối không đổ lỗi: ghi chức danh, không ghi tên người | [ ] | [ ] |

### 3c. Tệp `REPORT.md` chung

`L.check_submission` bắt buộc có tệp tên đúng `REPORT.md` và chỉ kiểm dấu "…" trong tệp đó. Vì vậy:

| # | Việc | Người | Xong |
|---|---|---|---|
| 3.7 | Tạo `capstone/hetalone/REPORT.md` làm trang mục lục: tên nhóm, thành viên, 2 ca, đường dẫn tới 2 tệp báo cáo (không để dấu "…") | **L** | [ ] |

## 4. Capstone · Làm quen CaseCo (handout 06)

| # | Việc | Tệp | Người | Xong |
|---|---|---|---|---|
| 4.1 | Bản cam kết nhóm: mục tiêu, cách chốt khi bất đồng, lịch, nơi lưu | `capstone/hetalone/cam-ket-nhom.md` | **L** viết, B duyệt | [ ] |
| 4.2 | Bản đồ vai trò · cột **Bảng doanh thu theo kênh** (owner, steward, custodian, consumer, thuật ngữ Luật 60/2024, các câu hỏi) | `capstone/hetalone/ban-do-vai-tro.md` | **L** | [ ] |
| 4.3 | Bản đồ vai trò · cột **Bảng dữ liệu chuyến đi** (gồm vai trò theo Luật 91/2025, vì có dữ liệu cá nhân) | `capstone/hetalone/ban-do-vai-tro.md` | **B** | [ ] |
| 4.4 | Dòng "Câu nào nhóm chưa trả lời được?": mỗi người góp ít nhất 1 câu | `ban-do-vai-tro.md` | L, B | [ ] |
| 4.5 | Chạy 5 mục "Tự kiểm trước khi nộp" của handout 06 | | B soát, L xác nhận | [ ] |

## 5. Lab mở rộng trên notebook (không chấm, làm nếu còn thời gian)

Làm trong [`starter.ipynb`](starter.ipynb), dùng `con.sql(...).df()`.

| Bước | Việc | Người |
|---|---|---|
| 1 | Đọc dashboard, giao dịch, log ETL, ticket, email; tìm lỗi gì, từ ngày nào | **L** |
| 2 | Xếp 12 thẻ sự kiện thành timeline; ai thấy, khi nào, quyết định nào không được ra | **L** |
| 3 | Điền vai trò cho danh mục tài sản dữ liệu (`assets`) | **B** |
| 4 | Ước chi phí `C = C_hỏng + C_làm_lại + C_cơ_hội`, ghi nguồn hoặc giả định cho từng tham số | **B** |
| Mở rộng | Friday Afternoon Measurement trên 100 bản ghi | ai xong trước |

## 6. Hoàn thiện và nộp

| # | Việc | Người | Xong |
|---|---|---|---|
| 6.1 | Soát chéo báo cáo của nhau theo bảng rubric, tự chấm thử từng tiêu chí (B soát ca 1, L soát ca 3) | L, B | [ ] |
| 6.2 | `python -c "import labkit as L; L.check_submission('capstone/hetalone')"`: không thiếu tệp, `REPORT.md` không còn "…" | **L** | [ ] |
| 6.2b | Tự kiểm 2 tệp báo cáo riêng không còn "…" (`check_submission` không kiểm 2 tệp này): `grep -c "…" capstone/hetalone/REPORT-ca*.md` phải ra 0 | L, B | [ ] |
| 6.3 | Điền `TEAM.md`: dòng thành viên 2 (B tự điền họ tên, MSSV) + vai trò, phần việc | L, B | [ ] |
| 6.4 | Mục `INDIVIDUAL` trong `TEAM.md`: mỗi người tự viết 1 việc đã làm + 1 điều học được | L, B (mỗi người phần mình) | [ ] |
| 6.5 | Phiếu ra lớp (cá nhân, 7 phút): một quyết định chưa có người chịu trách nhiệm + chức danh nghiệp vụ nên giữ + một câu lý do | L, B (mỗi người tự làm) | [ ] |
| 6.6 | Commit, push, nộp link repo | **L** | [ ] |

## Tóm tắt khối lượng

| | L | B |
|---|---|---|
| Vai nhóm | Trưởng nhóm, Steward dữ liệu, trình bày ca 1 | Quyền riêng tư, Rủi ro AI, trình bày ca 3 |
| Lab | Báo cáo đầy đủ ca 1 (Mars Climate Orbiter), `REPORT.md` mục lục, soát ca 3 | Báo cáo đầy đủ ca 3 (Robodebt), soát ca 1 |
| Capstone | Cam kết nhóm, cột bảng doanh thu | Cột bảng chuyến đi (Luật 91/2025), tự kiểm |
| Notebook | Bước 1, 2 | Bước 3, 4 |
| Nộp bài | check_submission, commit/push | soát chéo |
