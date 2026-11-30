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
| Người trình bày | **L + B** | L trình bày Phần A, B trình bày Phần B (2 phút) |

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
| 1.7 | Tạo repo nhóm `K5-L3-Track5-DAY01-Alone-DataGovernance`, mời B vào | L | [ ] |

## 2. Ba vòng khởi động (trong lớp, cá nhân rồi so cặp, không chấm)

| # | Việc | Người | Xong |
|---|---|---|---|
| 2.1 | Vòng 1 · Ai quyết định? ([handout 02](docs/handouts/02-vong-1-ai-quyet-dinh.md)): mỗi người làm riêng 5 thẻ rồi so | L, B | [ ] |
| 2.2 | Vòng 2 · Một dòng RACI ([handout 03](docs/handouts/03-vong-2-mau-raci.md)): làm riêng rồi so | L, B | [ ] |
| 2.3 | Vòng 3 · Ca nào thiếu gì? ([handout 04](docs/handouts/04-vong-3-the-ca.md)): L dẫn Tàu sao Hỏa, B dẫn Robodebt, London Whale làm chung | L, B | [ ] |

Ghi lại các điểm hai người bất đồng: đó là nguyên liệu cho phần lập luận ở REPORT.

## 3. Lab · Mổ xẻ sự cố → `capstone/alone/REPORT.md` (chấm 100 điểm)

Nhóm được giao **cả 3 ca**. Chia theo ca, mỗi người chủ trì Phần A + Phần B của ca mình; ca London Whale chia đôi để khối lượng cân bằng.

> ⚠️ `REPORT_TEMPLATE.md` chỉ có chỗ cho một ca. **Hỏi giảng viên** trước: nộp 1 REPORT có 3 mục (mỗi ca một bộ Phần A + Phần B), hay chọn 1 ca chính? Nếu chỉ cần 1 ca, cả hai làm chung ca được chọn theo cách chia ở mục 3b.

### 3a. Phân công theo ca

| Ca | Phần A · Phiếu mổ xẻ (câu 1–7) + dòng thời gian | Phần B · 3 thẻ kiểm soát |
|---|---|---|
| Ca 1 · [Mars Climate Orbiter](docs/ho-so-ca/mars-climate-orbiter.md) | **L** | **L** |
| Ca 2 · [London Whale](docs/ho-so-ca/london-whale.md) | **L** | **B** |
| Ca 3 · [Robodebt](docs/ho-so-ca/robodebt.md) | **B** | **B** |
| Soát chéo (rubric) | B soát phần của L | L soát phần của B |

### 3b. Nếu chỉ làm 1 ca: chia theo tiêu chí rubric

| Tiêu chí rubric | Điểm | Câu / mục trong REPORT | Chủ trì | Soát |
|---|---:|---|---|---|
| Quyết định bị thiếu | 20 | Phần A câu 1–4 | **L** | B |
| Bằng chứng | 15 | cột "Bằng chứng" + Dòng thời gian | **L** | B |
| Vai trò | 15 | Phần A câu 5 | **B** | L |
| Kiểu hỏng | 10 | Phần A câu 6 | **B** | L |
| Chi phí | 10 | Phần A câu 7 | **L** | B |
| Thẻ kiểm soát | 20 | Phần B · Thẻ 1, 2, 3 | **B** (Thẻ 1, 2), **L** (Thẻ 3) | chéo |
| Đáng làm không | 10 | dòng cuối mỗi thẻ + Đề xuất của nhóm | **B** | L |

### 3c. Checklist cho mỗi ca

- [ ] Câu 4 viết thành **một quyết định** (ai quyết cái gì), không phải lỗi kỹ thuật.
- [ ] Mọi câu trả lời có cột bằng chứng: tệp + ngày/dòng; một bằng chứng không dùng cho hai tiêu chí.
- [ ] Câu 5: một vai trò (owner/steward/custodian/consumer) + **một chức danh** + một câu lý do.
- [ ] Câu 6: tên kiểu hỏng + **một dấu hiệu đo được** (hoặc lập luận vì sao không khớp).
- [ ] Câu 7: đủ 3 loại (trực tiếp, làm lại, cơ hội); số ước đoán có **khoảng + giả định**.
- [ ] Mỗi thẻ: ngưỡng cụ thể, đúng một người ký (chức danh), tự động trong hệ thống, bằng chứng để lại. Không có "nâng cao nhận thức".
- [ ] "Đáng làm không": so `chi phí × số lần chạy` với `xác suất × thiệt hại`, ghi giả định.
- [ ] Dòng thời gian có ghi rõ **thời gian phát hiện** (từ lúc lỗi bắt đầu đến lúc phát hiện).

### 3d. Phần chung của REPORT

| # | Việc | Người | Xong |
|---|---|---|---|
| 3.1 | Tạo `capstone/alone/REPORT.md` từ `REPORT_TEMPLATE.md`, điền Nhóm / Thành viên / Ca | L | [ ] |
| 3.2 | "Đề xuất của nhóm": chọn kiểm soát "rẻ nhất mà vẫn chặn được sự cố" + bảng việc cần làm (chức danh, hạn, ưu tiên) | B viết, L chốt | [ ] |
| 3.3 | "Tóm tắt cho lãnh đạo" (viết **sau cùng**, ≤ 3 câu) | L | [ ] |
| 3.4 | Viết theo lối không đổ lỗi: ghi chức danh, không ghi tên người | L, B | [ ] |

## 4. Capstone · Làm quen CaseCo (handout 06)

| # | Việc | Tệp | Người | Xong |
|---|---|---|---|---|
| 4.1 | Bản cam kết nhóm: mục tiêu, cách chốt khi bất đồng, lịch, nơi lưu | `capstone/alone/cam-ket-nhom.md` | **L** viết, B duyệt | [ ] |
| 4.2 | Bản đồ vai trò · cột **Bảng doanh thu theo kênh** (owner, steward, custodian, consumer, thuật ngữ Luật 60/2024, các câu hỏi) | `capstone/alone/ban-do-vai-tro.md` | **L** | [ ] |
| 4.3 | Bản đồ vai trò · cột **Bảng dữ liệu chuyến đi** (gồm vai trò theo Luật 91/2025, vì có dữ liệu cá nhân) | `capstone/alone/ban-do-vai-tro.md` | **B** | [ ] |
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
| 6.1 | Soát chéo toàn bộ REPORT theo bảng rubric, tự chấm thử từng tiêu chí | L, B | [ ] |
| 6.2 | `python -c "import labkit as L; L.check_submission('capstone/alone')"`: không thiếu tệp, không còn "…" | **L** | [ ] |
| 6.3 | Điền `TEAM.md`: dòng thành viên 2 (B tự điền họ tên, MSSV) + vai trò, phần việc | L, B | [ ] |
| 6.4 | Mục `INDIVIDUAL` trong `TEAM.md`: mỗi người tự viết 1 việc đã làm + 1 điều học được | L, B (mỗi người phần mình) | [ ] |
| 6.5 | Phiếu ra lớp (cá nhân, 7 phút): một quyết định chưa có người chịu trách nhiệm + chức danh nghiệp vụ nên giữ + một câu lý do | L, B (mỗi người tự làm) | [ ] |
| 6.6 | Commit, push, nộp link repo | **L** | [ ] |

## Tóm tắt khối lượng

| | L | B |
|---|---|---|
| Vai nhóm | Trưởng nhóm, Steward dữ liệu, trình bày Phần A | Quyền riêng tư, Rủi ro AI, trình bày Phần B |
| Lab (3 ca) | Ca 1 (A + B), Ca 2 Phần A, Tóm tắt lãnh đạo | Ca 3 (A + B), Ca 2 Phần B, Đề xuất của nhóm |
| Capstone | Cam kết nhóm, cột bảng doanh thu | Cột bảng chuyến đi (Luật 91/2025), tự kiểm |
| Notebook | Bước 1, 2 | Bước 3, 4 |
| Nộp bài | check_submission, commit/push | soát chéo |
