# Paper trọng tâm — Nhi — RQ: SAST trên OWASP Benchmark

**R239.** José Armando Santas Ciavatta và cộng sự. *Integration of Large Language Models (LLMs) and Static Analysis for Improving the Efficacy of Security Vulnerability Detection in Source Code*. *Computers, Materials & Continua*, tập 86, số 3, bài 11, **2026**. [DOI 10.32604/cmc.2025.074566](https://doi.org/10.32604/cmc.2025.074566) · [Toàn văn nhà xuất bản](https://www.techscience.com/cmc/v86n3/65509/html).

> **RQ làm việc theo phạm vi V2/V3:** Trên OWASP Benchmark for Java, kết quả precision, recall và F1 của SpotBugs + FindSecBugs và Semgrep khác nhau thế nào?

V3 có 3 bài được giữ, đều khớp 3/4 thành phần PICO. Chọn R239 làm paper trọng tâm vì bài đánh giá đúng nhóm SpotBugs + FindSecBugs trên benchmark đầy đủ và có số đo định lượng. R239 **không** có Semgrep nên không tự trả lời phép so sánh chính; R010 bổ sung baseline Semgrep, còn R179 là bằng chứng hỗ trợ riêng cho nhóm lỗ hổng mật mã.

Số trang dưới đây theo số trang/bảng được ghi trong V2. Thư mục đầu vào hiện không có PDF cục bộ; các chi tiết về số liệu được đối chiếu với ghi chú V2 và các bản toàn văn được liên kết bên dưới.

## Vì sao chọn R239

| Tiêu chí | R239 (chọn làm trọng tâm) | R010 (đối chiếu Semgrep) |
|---|---|---|
| Mục tiêu | Đánh giá Find Security Bugs/SAST và các cách kết hợp với LLM trong nhiều kịch bản. | Dùng LLM để phân loại cảnh báo của Semgrep; so sánh baseline Semgrep với các mô hình LLM. |
| Công cụ | SpotBugs + FindSecBugs 1.13.0 (Bảng 12, tr.19). Không có Semgrep. | Semgrep (tr.3–4); không ghi phiên bản/bộ luật. Không có SpotBugs + FindSecBugs. |
| Dữ liệu | OWASP Benchmark for Java, 2.740 ca (tr.4). | OWASP Benchmark v1.2 for Java, 2.740 ca (tr.3). |
| Số đo liên quan | Bảng 12: P 0,70; recall 0,85; F1 0,77; TPR 0,97; FPR 0,53 (tr.19). | Semgrep baseline: TPR/recall 80,49%; FPR 39,09%; F1 74,15% (Bảng III, tr.6). |
| Mức khớp RQ | **3/4** — có benchmark, công cụ mục tiêu và số đo; thiếu Semgrep. | **3/4** — có benchmark, Semgrep và số đo; thiếu SpotBugs + FindSecBugs. |
| Vai trò trong dự án | Bằng chứng trọng tâm cho nhóm SpotBugs + FindSecBugs; có thể dùng thêm phân tích theo CWE. | Baseline cho nhánh Semgrep; số đo là trước bước LLM triage. |

R239 phù hợp hơn làm paper trọng tâm cho **nhánh công cụ chính** của đề tài. R010 là phép đối chiếu cần thiết để đặt kết quả Semgrep bên cạnh, nhưng hai bài chạy cấu hình và mục tiêu thí nghiệm khác nhau; không xem chênh lệch số giữa hai bài là một phép so sánh head-to-head.

## Đối chiếu với RQ (PICO)

| Thành phần | Yêu cầu của dự án Nhi | R239 | Kết luận |
|---|---|---|---|
| **P — Population** | OWASP Benchmark for Java | OWASP Benchmark, 2.740 ca (tr.4) | Đạt |
| **I — Intervention** | SpotBugs + FindSecBugs | SBwFindSecBugs 1.13.0 (Bảng 12, tr.19) | Đạt |
| **C — Comparison** | Semgrep | Không có Semgrep | Không đạt |
| **O — Outcome** | Precision, recall, F1 | Bảng 12 báo cáo P, recall, F1; kèm TPR/FPR (tr.19) | Đạt |

**Khớp RQ: 3/4.** Điểm thiếu là phép so sánh Semgrep trong cùng bộ dữ liệu và cùng cách tính.

## Kết quả chính

| Bài / phạm vi | SpotBugs + FindSecBugs | Semgrep | Cách đọc |
|---|---:|---:|---|
| R239 — OWASP Benchmark, kết quả tổng hợp trong Bảng 12 (tr.19) | **P 0,70 · R 0,85 · F1 0,77**; TPR 0,97 · FPR 0,53 | Không có | Dùng làm số của nhánh SpotBugs + FindSecBugs. Bảng còn báo cáo số theo CWE (tr.21–31). |
| R010 — Semgrep baseline, OWASP Benchmark (Bảng III, tr.6) | Không có | **TPR/R 80,49% · FPR 39,09% · F1 74,15%** | Dùng làm số baseline Semgrep trước LLM triage. Bảng III còn ghi TP 1.139, FP 518, TN 807, FN 276. |
| R179 — OWASP Benchmark, ba nhóm API mật mã (Bảng 9, tr.10) | FindSecBugs: **P 100% · R 92% · F1 96%** | Không có | Bằng chứng hỗ trợ cho phạm vi mật mã, không đại diện toàn bộ benchmark. |

### Nhìn theo RQ

R239 cung cấp kết quả của SpotBugs + FindSecBugs trên benchmark đầy đủ; R010 cung cấp kết quả Semgrep trên cùng tên benchmark. Hai bài **không chạy hai công cụ trong cùng một thí nghiệm**, nên chưa thể kết luận công cụ nào tốt hơn dựa trên việc trừ trực tiếp các chỉ số trên. R179 giúp xem riêng ba nhóm mật mã, nhưng phạm vi hẹp hơn.

## Lưu ý khi trích số

- **R239:** Bảng 12 ghi đồng thời TPR = 0,97 và recall = 0,85. V2 cũng ghi nhận khác biệt này. Khi trích, giữ nguyên hai cột theo bài và kiểm tra định nghĩa/cách tính; không tự đồng nhất TPR với recall.
- **R239:** Dùng các số in trong Bảng 12 làm số báo cáo chính. V2 có ghi phép tính lại từ kết quả theo CWE (P 0,68; R 0,97; F1 0,80); đánh dấu đó là kiểm tra phụ, không thay thế số trong bảng nếu chưa xác minh cách tổng hợp.
- **R010:** Bảng III chọn ngưỡng classifier để tối đa hóa TPR − FPR. Khi dùng số baseline Semgrep, giữ đúng bối cảnh và không nhầm với kết quả sau LLM triage.
- **R179:** Phần phương pháp nêu 975 chương trình thuộc ba nhóm API mật mã, gồm 477 chương trình có misuse và 498 chương trình dùng đúng. Hàng tổng hợp Bảng 9 ghi “Overall (477)” và FindSecBugs P 100%, R 92%, F 96%. Khi trích cần nêu rõ tập con và nhãn số 477 trong bảng; không gọi 477 là toàn bộ 975 ca.
- **Không so trực tiếp các số của ba bài** nếu chưa chuẩn hóa phiên bản công cụ, rule set, phạm vi CWE, đơn vị đánh giá và cách xác định positive/negative.

## Dự án Nhi cần làm thêm gì so với R239

1. Chạy SpotBugs + FindSecBugs và Semgrep trực tiếp trên cùng bản OWASP Benchmark for Java.
2. Ghi lại chính xác phiên bản, rule set và cấu hình của từng công cụ; V2 cho biết R010 không ghi phiên bản/bộ luật Semgrep.
3. Đếm TP, FP, FN, TN theo từng ca rồi tính precision, recall, F1 và FPR bằng cùng một quy tắc.
4. Báo kết quả theo CWE, đồng thời ghi rõ số ca dương/âm của từng nhóm.
5. Nếu muốn kết luận chênh lệch có ý nghĩa, dự kiến kiểm định ghép cặp như McNemar và khoảng tin cậy bootstrap cho metric phù hợp.

Đây là các hướng thiết kế đề xuất để lấp phần RQ mà R239 và R010 chưa cùng trả lời; chúng không phải kết quả đã có trong các bài.

## Nguồn đối chiếu

- R239: [Toàn văn nhà xuất bản — TechScience](https://www.techscience.com/cmc/v86n3/65509/html) · [DOI](https://doi.org/10.32604/cmc.2025.074566). Nhà xuất bản ghi bài thuộc tập 86, số 3, năm 2026; workbook V3 ghi năm 2025 theo năm trong DOI.
- R010: [Bản PDF toàn văn — eScholarship](https://escholarship.org/content/qt0kj3k9h9/qt0kj3k9h9_noSplash_89a9b72efd6d5fd5592f71e246c9bbff.pdf) · [DOI](https://doi.org/10.1109/LLM4Code66737.2025.00008).
- R179: [Bản PDF tác giả — Virginia Tech](https://people.cs.vt.edu/nm8247/publications/TSE3150302-2.pdf) · [DOI](https://doi.org/10.1109/TSE.2022.3150302).
- Độ tin cậy theo RBL-1: **chưa chấm**; workbook V2/V3 không có đủ mục appraisal để cho điểm. Điểm **3/4** ở trên là độ khớp PICO, không phải điểm chất lượng nghiên cứu.
