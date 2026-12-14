# Kiểm chứng RQ — phần của Nhi

**Nguồn phụ trách:** IEEE Xplore, kèm snowballing lùi và tiến từ seed R010.  
**Lớp tìm kiếm bổ sung:** 11 bản ghi snowballing; 1 bài được giữ sau V2.  
**Ngày tổng hợp:** 2026-12-14.  
**Nguồn số liệu:** V1, V2 và `evidence-table_V3.md`; số trang theo ghi chú V2/PDF.

**RQ làm việc:** Trên OWASP Benchmark for Java, SpotBugs + FindSecBugs khác Semgrep thế nào về precision, recall và F1 khi phát hiện lỗ hổng? V2/V3 chưa cố định phiên bản hoặc rule set Semgrep; cần chốt trong protocol trước khi chạy thử nghiệm.

> “Đạt” nghĩa là paper có bằng chứng trực tiếp cho thành phần đó. “Một phần” nghĩa là có dùng benchmark nhưng phạm vi hoặc cấu hình chưa khớp hoàn toàn.

## 1. Bảng đối chiếu paper ứng viên V3

| Paper | P (OWASP Benchmark Java) | I (SpotBugs + FindSecBugs) | C (Semgrep) | O (P, R, F1) | Hạn chế paper nêu / giới hạn với RQ | Chi tiết |
|---|---|---|---|---|---|---|
| **R239** · Ciavatta, 2026 · [DOI](https://doi.org/10.32604/cmc.2025.074566) | Đạt — 2.740 ca (tr.4); bài không ghi rõ v1.2 trong ghi chú V2. | Đạt — SpotBugs + FindSecBugs 1.13.0 (Bảng 12, tr.19). | Không — không có Semgrep. | Đạt — P 0,70; R 0,85; F1 0,77; có phân tích theo CWE (tr.21–31). | Không thể so trực tiếp với Semgrep. Bảng 12 ghi TPR 0,97 nhưng recall 0,85; cần giữ riêng hai số và xác minh định nghĩa. | **3/4** — paper trọng tâm cho nhánh SpotBugs + FindSecBugs trên benchmark đầy đủ; không trả lời phần đối chứng. |
| **R010** · Munson, Gomez và Cárdenas, 2025 · [DOI](https://doi.org/10.1109/LLM4Code66737.2025.00008) | Đạt — OWASP Benchmark v1.2, Java, 2.740 ca (tr.3). | Không — không có SpotBugs + FindSecBugs. | Đạt — có Semgrep (tr.3–4); không ghi phiên bản hoặc bộ luật. | Đạt — Semgrep baseline: TPR/recall 80,49%; FPR 39,09%; F1 74,15% (Bảng III, tr.6). | Mục tiêu chính là LLM triage cảnh báo Semgrep; không đo nhóm SpotBugs + FindSecBugs. | **3/4** — baseline Semgrep trên toàn bộ benchmark; dùng làm đối chiếu, không phải head-to-head. |
| **R179** · Zhang và cộng sự, 2023 · [DOI](https://doi.org/10.1109/TSE.2022.3150302) | Một phần — 975/2.740 ca thuộc ba nhóm API mật mã (tr.8). | Đạt — FindSecBugs 1.10.1, plugin của SpotBugs (tr.6, tr.8). | Không — không có Semgrep. | Đạt — P 100%; R 92%; F1 96% (Bảng 9, tr.10). | Chỉ đại diện cho tập con crypto; phần phương pháp ghi 975 ca (477 misuse + 498 dùng đúng), trong khi hàng tổng hợp Bảng 9 ghi “Overall (477)”; cần nêu rõ mẫu số khi trích. | **3/4** — bằng chứng hỗ trợ cho nhóm FindSecBugs trên API mật mã. |

**Kết luận phần Nhi:** Chưa có paper nào trong V3 đạt đủ 4/4 thành phần. R239 khớp nhánh công cụ chính nhưng thiếu Semgrep; R010 khớp Semgrep nhưng thiếu SpotBugs + FindSecBugs; R179 chỉ bao phủ một tập con crypto. Các con số giữa ba bài không phải kết quả so sánh trực tiếp vì khác thiết kế, công cụ và cách chấm.

## 2. So R239 với RQ của dự án

| Yếu tố | R239 | RQ của dự án Nhi | Khác ở đâu |
|---|---|---|---|
| **P** | OWASP Benchmark for Java, 2.740 ca (tr.4); phiên bản không rõ trong ghi chú V2. | OWASP Benchmark for Java; V2 có R010/R179 ghi v1.2. | Cần xác nhận phiên bản benchmark sử dụng cho protocol. |
| **I** | SpotBugs + FindSecBugs 1.13.0. | SpotBugs + FindSecBugs; phiên bản sẽ được cố định khi chạy. | Dự án có thể dùng phiên bản mới hơn; cần ghi rõ. |
| **C** | Không chạy Semgrep. | Semgrep trên cùng dữ liệu. | Thiếu phép so sánh chính. |
| **O** | P/R/F1 và kết quả theo CWE; có chênh TPR/recall trong Bảng 12. | P/R/F1 trên cùng đơn vị, thêm FPR và confusion matrix nếu triển khai được. | Cần thống nhất cách đếm từng ca/cảnh báo và xác minh cách tính metric. |

**Hướng đóng góp đề xuất:** mở rộng R239 bằng cách chạy hai nhóm công cụ trên cùng OWASP Benchmark, cố định phiên bản và rule set, chấm theo cùng một quy tắc, rồi báo cáo chỉ số tổng thể và theo CWE. Đây là đề xuất cho nghiên cứu của nhóm, không phải kết quả đã có trong V1–V3.

## 3. Lớp tìm kiếm bổ sung: snowballing từ R010

| Bước | Số lượng | Kết quả |
|---|---:|---|
| Tìm lùi (references) | 5 | OpenAlex |
| Tìm tiến (cited by) | 6 | 5 OpenAlex; 1 nguồn gộp Semantic Scholar + OpenAlex |
| Tổng bản ghi snowballing | 11 | Đều truy ngược từ DOI của R010 |
| V1 giữ sang toàn văn | 3 | R235, R236, R239 |
| V1 loại | 8 | IC-P 5; IC-T 2; IC-L 1 |
| V2 loại sau toàn văn | 2 | R235: IC-P (16 ứng dụng web, không dùng OWASP Benchmark); R236: IC-I (CodeQL, không đánh giá công cụ mục tiêu) |
| V2 giữ | 1 | R239; vẫn thiếu Semgrep nên khớp RQ 3/4 |

Snowballing bổ sung được bằng chứng cho SpotBugs + FindSecBugs, nhưng chưa tìm được paper so sánh trực tiếp cả hai nhóm công cụ trên OWASP Benchmark.

## 4. Ghi chú khả thi từ các paper đã đọc

- **Dataset:** OWASP Benchmark for Java có 2.740 ca; R010 ghi 1.415 ca có lỗ hổng và 1.325 ca an toàn. Dự án nên giữ cùng một phiên bản benchmark cho cả hai công cụ.
- **Protocol:** cần chốt phiên bản SpotBugs, FindSecBugs, Semgrep và bộ luật Semgrep. V2 cho biết R010 không nêu phiên bản/bộ luật Semgrep; R239 dùng SpotBugs + FindSecBugs 1.13.0.
- **Đơn vị chấm:** cảnh báo cần ánh xạ nhất quán về test case/CWE trước khi tính TP, FP, FN, TN, precision, recall, F1 và FPR. R239 ghi TPR và recall khác nhau trong cùng Bảng 12; cần kiểm cách định nghĩa trước khi trích.
- **Phân tích:** nếu có thời gian, báo cáo theo CWE và dùng kiểm định ghép cặp/khoảng tin cậy để phân biệt chênh lệch quan sát với chênh lệch có ý nghĩa. Đây là kế hoạch đề xuất, chưa nằm trong dữ liệu V1–V3.
- **Chi phí/khối lượng:** workbook chưa có số đo thời gian chạy hoặc chi phí; không gán “0 đồng” khi chưa đo môi trường và công sức thiết lập.

## Nguồn paper và dữ liệu

- R239: [Toàn văn nhà xuất bản](https://www.techscience.com/cmc/v86n3/65509/html) · [DOI](https://doi.org/10.32604/cmc.2025.074566).
- R010: [Bản PDF toàn văn](https://escholarship.org/content/qt0kj3k9h9/qt0kj3k9h9_noSplash_89a9b72efd6d5fd5592f71e246c9bbff.pdf) · [DOI](https://doi.org/10.1109/LLM4Code66737.2025.00008).
- R179: [Bản PDF tác giả](https://people.cs.vt.edu/nm8247/publications/TSE3150302-2.pdf) · [DOI](https://doi.org/10.1109/TSE.2022.3150302).
- Benchmark: [OWASP Benchmark](https://owasp.org/www-project-benchmark/).
- Quyết định/lý do sàng lọc: sheet V1, V2 trong `final_included.xlsx`; fit PICO và nhận xét: sheet V3 / `evidence-table_V3.md`.
