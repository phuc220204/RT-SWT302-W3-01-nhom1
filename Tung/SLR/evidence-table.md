# Evidence Table — Mạc Minh Tùng — OpenAlex

RQ SP27-W3-01: Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc p/java) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

Ngày 15/12/2026 · Mỗi dòng ứng với một quyết định INCLUDE ở file 03. P là precision, R là recall. N/A là dữ liệu chưa được báo cáo. Số trang tính từ trang đầu của PDF trong `papers/`. Điểm gần RQ phản ánh mức tương đồng, không xác nhận hai bộ luật tương đương.

| Paper | Tool/LLM | Dataset | Metric | Đối chứng | Kết quả | Code | Hạn chế | Gần RQ | Tin cậy |
|---|---|---|---|---|---|---|---|---|---|
| **R196** · [PDF](papers/Li_2023_Comparison.pdf)<br>Kaixuan Li và cộng sự, *Comparison and Evaluation on Static Application Security Testing (SAST) Tools for Java*, 2023, ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering (ESEC/FSE)<br>[10.1145/3611643.3616262](https://doi.org/10.1145/3611643.3616262) | SpotBugs 4.7.0 + Find Security Bugs 1.12.0 và Semgrep 0.108.0 (tr.3) | OWASP Benchmark, Java, 2.740 ca (bài không ghi phiên bản) và 165 CVE Java thực tế. | F1, tỷ lệ phát hiện | CodeQL, Contrast, Horusec, Insider, SonarQube | Hình 3, tr.5 · F1 trên OWASP của **SpotBugs + FindSecBugs 82,8%**, **Semgrep 79,8%**. Hình không ghi riêng P và R. | [Dữ liệu](https://sites.google.com/view/java-sast-study/home) | Tác giả tự ghép luật SpotBugs với CWE, có thể gây sai lệch (tr.10–11). | P · Đủ bộ<br>I · Có<br>C · Semgrep 0.108.0<br>O · F1<br>Gần RQ · 4/4 theo công cụ, chưa xác nhận p/java. | **Cao** (4/4) |
| **R016** · [PDF](papers/Koterba_2026_Leveraging.pdf)<br>Damian Koterba và cộng sự, *Leveraging Large Language Models for advanced static code analysis: Assessing the feasibility of AI superseding traditional vulnerability detection methods*, 2026, Information and Software Technology<br>[10.1016/j.infsof.2026.108213](https://doi.org/10.1016/j.infsof.2026.108213) | FindSecBugs, Semgrep, CodeQL, ShiftLeft Scan và 30 LLM. Phiên bản SAST N/A. | OWASP Benchmark v1.2, Java, 2.740 ca (1.415 dương, 1.325 âm) và 242 file CUT. | Precision, recall, F1 | So sánh 4 công cụ SAST và nhóm LLM. | Bảng 4, tr.17 · P/R/F1 của Semgrep **0,55/0,81/0,66**, FindSecBugs **0,42/0,81/0,56**. | N/A | Tập Java tổng hợp có thể đơn giản hơn dự án thực tế (tr.17–18). | P · Đủ bộ<br>I · Có<br>C · Semgrep chưa rõ luật<br>O · P/R/F1<br>Gần RQ · 4/4 theo công cụ, chưa xác nhận p/java. | **Cao** (3/4) |
| **R041** · [PDF](papers/Feng_2026_Research.pdf)<br>Xiaorong Feng và cộng sự, *Research on calibrated and cost-sensitive vulnerability alert governance for open-source software auditing*, 2026, Array<br>[10.1016/j.array.2026.101061](https://doi.org/10.1016/j.array.2026.101061) | Semgrep, SpotBugs/FindSecBugs, CodeQL và CodeBERT. Phiên bản N/A. | OWASP Java, 1.943 ca huấn luyện, 404 hiệu chỉnh, 393 kiểm thử. | Precision, recall, F1 | Ba công cụ SAST và mô hình CodeBERT. | Bảng 7, tr.6 · Semgrep **P 66,43%, R 89,42%, F1 76,23%**. Quy tắc ánh xạ không ghi nhận cảnh báo SpotBugs/FindSecBugs. | N/A | Chia tập, chọn ngưỡng và gom cảnh báo theo ca có thể ảnh hưởng kết quả (tr.9). | P · 393 ca kiểm thử<br>I · Không dùng số 0 để xếp hạng<br>C · Semgrep<br>O · P/R/F1<br>Gần RQ · 3/4 theo công cụ, chưa xác nhận p/java. | **Cao** (3/4) |
| **R051** · [PDF](papers/Li_2026_Collaborative.pdf)<br>Daiqi Li, *A Collaborative Software Vulnerability Detection Method Based on Large Language Models and Static Analysis*, 2026, Computers and Artificial Intelligence<br>[10.70267/cai.v3n8.6076](https://doi.org/10.70267/cai.v3n8.6076) | Semgrep 1.177.0, p/owasp-top-ten, deepseek-chat. | OWASP Benchmark v1.2, Java, 2.740 ca (1.415 dương, 1.325 âm), 11 CWE. | P/R/F1, FPR | Semgrep độc lập và Semgrep kết hợp DeepSeek. | Bảng 6, tr.11 · Semgrep **P 65,7%, R 70,3%, F1 67,9%**, FPR 39,2%. | N/A | Một ngôn ngữ, một LLM và dữ liệu tổng hợp (tr.15). | P · Đủ bộ<br>I · Thiếu<br>C · p/owasp-top-ten<br>O · P/R/F1<br>Gần RQ · 3/4 theo công cụ, chưa xác nhận p/java. | **Cao** (4/4) |
| **R053** · [PDF](papers/Munson_2025_StaticAnalysis.pdf)<br>Amy Munson và cộng sự, *♪ With a Little Help from My (LLM) Friends: Enhancing Static Analysis with LLMs to Detect Software Vulnerabilities*, 2025, International Workshop on Large Language Models for Code (LLM4Code)<br>[10.1109/llm4code66737.2025.00008](https://doi.org/10.1109/llm4code66737.2025.00008) | Semgrep, GPT-4, GPT-4o mini, o1-preview, o1-mini, Claude 3.5 Sonnet. | OWASP Benchmark v1.2, Java, 2.740 ca (1.415 dương, 1.325 âm), 11 CWE. | Recall, FPR, F1, accuracy | Semgrep trước và sau khi lọc bằng LLM. | Bảng III, tr.5 của PDF 8 trang · Semgrep **R 80,49%, FPR 39,09%, F1 74,15%**. Precision N/A. | N/A | Dữ liệu tổng hợp có thể đã xuất hiện khi huấn luyện LLM (tr.7). | P · Đủ bộ<br>I · Thiếu<br>C · Semgrep chưa rõ luật<br>O · Recall, F1<br>Gần RQ · 3/4 theo công cụ, chưa xác nhận p/java. | **Cao** (3/4) |
| **R163** · [PDF](papers/Xiong_2026_Sifting.pdf)<br>Yunpeng Xiong và Ting Zhang, *Sifting the Noise: A Comparative Study of LLM Agents in Vulnerability False Positive Filtering*, 2026, Proceedings of the ACM on Software Engineering<br>[10.1145/3832100](https://doi.org/10.1145/3832100) | Semgrep 1.145.0 với luật mặc định. Chỉ lấy kết quả SAST trước bước lọc LLM. | OWASP Benchmark v1.2, Java, 2.740 ca (1.415 dương, 1.325 âm). Vul4J và OSS-Fuzz được báo riêng. | P/R/F1, accuracy, FPR | CodeQL 2.23.7, Joern 4.0.454, SonarQube Community 9.9.8. | Bảng 2, tr.11 · Semgrep **P 56,3%, R 90,4%, F1 69,4%**, FPR 74,8%. | [Zenodo](https://doi.org/10.5281/zenodo.18420284) | Chỉ cấu hình mạnh nhất được kiểm tra trên OSS-Fuzz (tr.20). | P · Đủ bộ<br>I · Thiếu<br>C · Luật mặc định<br>O · P/R/F1<br>Gần RQ · 3/4 theo công cụ, chưa xác nhận p/java. | **Cao** (4/4) |

Các mục Gần RQ đồng bộ với `near_rq` của file 03. Cả sáu bài là ứng viên kiểm tra phản chứng ở RBL-2. Ưu tiên R196 và R016 vì có kết quả của cả hai công cụ.

## Căn cứ chấm cột Tin cậy

Mỗi tiêu chí đạt được một điểm. 3–4 là Cao, 2 là Vừa, 0–1 là Thấp. Với LLM, thiếu số lượt chạy thì không tính điểm thiết kế. Đây là đánh giá ban đầu, chưa qua kiểm chéo.

| Bài | 1. Thiết kế rõ | 2. Dataset và cỡ mẫu | 3. Đối chứng | 4. Định nghĩa và cách đo | Tin cậy |
|---|---|---|---|---|---|
| R196 | Có, 7 công cụ và 3 lần đo thời gian (tr.4, 9) | Có (tr.3–4) | Có (tr.5) | Có (tr.4) | Cao (4/4) |
| R016 | Không rõ số lần chạy của tất cả LLM (tr.8) | Có (tr.5) | Có (tr.7) | Có (tr.7) | Cao (3/4) |
| R041 | Không rõ số lượt CodeBERT (tr.4) | Có (tr.4–5) | Có (tr.6) | Có (tr.3–4) | Cao (3/4) |
| R051 | Có, 3 lượt trên 30 cảnh báo (tr.10) | Có (tr.9–10) | Có (tr.11) | Có (tr.5) | Cao (4/4) |
| R053 | Không rõ số lượt LLM (tr.4) | Có (tr.2) | Có (tr.4–5) | Có (tr.4) | Cao (3/4) |
| R163 | Có, một lượt mỗi ca (tr.15) | Có (tr.6, 8–9) | Có (tr.7, 11) | Có (tr.7) | Cao (4/4) |

## Lưu ý khi dùng số

- R196 báo F1 của FindSecBugs cao hơn Semgrep. R016 cho thứ tự ngược lại. Chưa thể quy khác biệt cho riêng công cụ nếu cấu hình và cách đếm cảnh báo chưa thống nhất.
- R041 chỉ dùng 393 ca kiểm thử. Số 0 phụ thuộc cách ánh xạ cảnh báo, không thể suy rộng cho cả benchmark.
- R053 và R163 lấy số đo trước bước lọc. R051 dùng p/owasp-top-ten. Không cộng hoặc lấy trung bình F1 giữa các bài.
- Khi gộp nguồn, đối chiếu DOI với Google Scholar của Phúc. Các cặp Tùng/Phúc tương ứng là R196/R006, R016/R010, R041/R015, R051/R122, R053/R141 và R163/R232.

## GAP

Đánh giá dựa trên sáu bài có kết quả trong bảng. Mức mạnh chỉ mô tả tần suất quan sát trong mẫu này, không đại diện toàn bộ tài liệu.

| Mã | Loại | Phát biểu (N = 6) | Paper nêu | Mạnh/yếu | Dạng rẻ / đắt |
|---|---|---|---|---|---|
| G1 | GAP-C (đối chứng chưa so) | Trong 6 paper, 4 paper không có số dùng được cho cả SpotBugs + FindSecBugs lẫn Semgrep: R051, R053, R163 không chạy SpotBugs; R041 có chạy nhưng ra 0 do cách ánh xạ cảnh báo. Hai paper còn lại (R196, R016) có số của cả hai nhưng thứ hạng ngược nhau. Không paper nào so riêng cặp này. | R041 (tr.5–6), R051 (tr.10), R053 (tr.3), R163 (tr.6) | **Mạnh** (4/6) | Rẻ: OWASP Benchmark công khai, hai công cụ miễn phí |
| G2 | GAP-M (khía cạnh chưa đo) | Trong 6 paper, không paper nào báo precision, recall, F1 của cả hai công cụ theo đủ 11 CWE kèm kiểm định. R196 chỉ chia 3 nhóm CWE. R053 có F1 và R163 có accuracy, FPR theo 11 CWE, nhưng trong hai công cụ chỉ có Semgrep. R051 và R041 có McNemar nhưng là Semgrep so với phương pháp dùng mô hình học máy. R016 chỉ có số tổng cho hai công cụ. | R196 (Hình 5, tr.6), R016 (Bảng 4, tr.17), R041 (tr.5), R051 (tr.11–12), R053 (Bảng IV, tr.6), R163 (Hình 5, tr.11) | **Mạnh** (6/6) | Rẻ: benchmark có nhãn CWE cho từng ca |
| G3 | GAP-T (công cụ/cấu hình chưa thử) | Trong 6 paper, không paper nào ghi dùng bộ luật Semgrep `p/java`: R051 dùng `p/owasp-top-ten`, R163 dùng luật mặc định, R196, R016, R041, R053 không ghi bộ luật. | R196 (tr.3), R016 (tr.6), R041 (tr.4), R051 (tr.10), R053 (tr.3), R163 (tr.6–7) | **Mạnh** (6/6) | Rẻ: chỉ đổi cấu hình khi chạy |
| G4 | GAP-D (dữ liệu/quy mô thiếu) | Trong 6 paper, 3 paper tự nêu OWASP Benchmark là dữ liệu tổng hợp hoặc cố định, có thể không phản ánh mã thật. R196 giải quyết một phần: chạy thêm trên 165 CVE thật. | R016 (tr.17–18), R051 (tr.15), R053 (tr.7) | **Mạnh** (3/6) | Đắt: cần lỗ hổng thật có nhãn; ngoài phạm vi RQ |

**Gạch** — Chi phí và tính không tất định của LLM không phải biến nghiên cứu khi chỉ so đầu ra SAST.

**Đề xuất của Tùng** — Chạy hai công cụ trên cùng 2.740 ca, đối chiếu expectedresults-1.2.csv, công bố cách quy cảnh báo về ca và CWE. Báo P/R/F1 chung và theo CWE, kiểm định McNemar trên cặp đúng/sai và bootstrap khoảng tin cậy 95% cho F1.
