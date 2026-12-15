# Evidence Table — Nhi — IEEE Xplore

**RQ SP27-W3-01:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc `p/java`) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

Tổng hợp 3 bài INCLUDE ở vòng 2: R010, R179 (tìm kiếm chính) và R239 (snowballing). Không bài nào so trực tiếp cả hai nhóm công cụ đúng cấu hình RQ. P = precision; R = recall; F1 = F1-score. Số trang theo PDF/toàn văn được ghi trong hồ sơ sàng lọc.

| Paper | Tool/LLM | Dataset | Metric | Đối chứng | Kết quả | Code | Hạn chế | Gần RQ | Tin cậy |
|---|---|---|---|---|---|---|---|---|---|
| **R239** · Ciavatta và cộng sự, *Integration of Large Language Models (LLMs) and Static Analysis for Improving the Efficacy of Security Vulnerability Detection in Source Code*, 2025, *Computers, Materials & Continua* · [DOI](https://doi.org/10.32604/cmc.2025.074566) | SpotBugs + FindSecBugs 1.13.0 (Bảng 12, tr.19); có kịch bản kết hợp LLM. Không có Semgrep. | OWASP Benchmark, Java, 2.740 ca (tr.4). | Precision, recall, F1; số theo CWE (Bảng 12, tr.19; tr.21–31). | So các kịch bản SAST/LLM; không có đối chứng Semgrep. | Bảng 12, tr.19: **P 0,70; R 0,85; F1 0,77**. Bảng ghi TPR 0,97 trong khi recall 0,85; giữ riêng hai số, cần rà lại trước khi trích. | [Experiment-SAST-LLM-Tools](https://github.com/eltitopera/Experiment-SAST-LLM-Tools) (tr.37). | Bài nêu giới hạn ở Java và dữ liệu tổng hợp (tr.14). | P · Đạt — OWASP Benchmark Java, 2.740 ca (tr.4).<br>I · Đạt — SpotBugs + FindSecBugs 1.13.0 (tr.19).<br>C · Không — không có Semgrep.<br>O · Đạt — P/R/F1 và kết quả theo CWE.<br>**Khớp RQ 3/4** — có số cho nhánh SpotBugs + FindSecBugs, thiếu phép so trực tiếp. | **Cao (4/4)** — thiết kế/so sánh rõ; dataset và cỡ mẫu nêu rõ; có baseline; metric được định nghĩa và đo (tr.4, 8, 19). |
| **R010** · Munson, Gomez và Cárdenas, *With a Little Help from My (LLM) Friends: Enhancing Static Analysis with LLMs to Detect Software Vulnerabilities*, 2025 · [DOI](https://doi.org/10.1109/LLM4Code66737.2025.00008) | Semgrep (tr.3–4), không nêu phiên bản hay bộ luật; nghiên cứu LLM triage. Không có SpotBugs + FindSecBugs. | OWASP Benchmark v1.2, Java, 2.740 ca (tr.3). | TPR/recall, FPR, F1 (Bảng III, tr.6); F1 theo 11 CWE (Bảng IV, tr.7). | Semgrep baseline so với các kịch bản LLM; không có SpotBugs + FindSecBugs. | Semgrep baseline: **TPR/recall 80,49%; FPR 39,09%; F1 74,15%** (Bảng III, tr.6). | N/A. | Bài nêu benchmark cố định và phạm vi CWE hạn chế (tr.8). | P · Đạt — benchmark Java 2.740 ca (tr.3).<br>I · Không — không có SpotBugs + FindSecBugs.<br>C · Đạt một phần — có Semgrep nhưng không nêu phiên bản/bộ luật.<br>O · Đạt — có TPR/recall, FPR, F1.<br>**Khớp RQ 3/4** — baseline Semgrep, không có đối chứng chính. | **Cao (4/4)** — thiết kế/baseline rõ; dataset và cỡ mẫu rõ; baseline có; metric được nêu (tr.3, 6–8). |
| **R179** · Zhang và cộng sự, *Automatic Detection of Java Cryptographic API Misuses: Are We There Yet?*, 2023 · [DOI](https://doi.org/10.1109/TSE.2022.3150302) | FindSecBugs 1.10.1 (plugin của SpotBugs; tr.6, 8). Không có Semgrep. | OWASP Benchmark v1.2, Java; 975/2.740 ca thuộc ba nhóm API mật mã (tr.8). | Precision, recall, F1 (Bảng 9, tr.10). | So sánh nhiều công cụ trên bài toán lạm dụng API mật mã; không có Semgrep. | FindSecBugs: **P 100%; R 92%; F1 96%** (Bảng 9, tr.10). Phương pháp nêu 975 ca, còn hàng tổng Bảng 9 ghi “Overall (477)”; cần nêu mẫu số thận trọng. | [TSE-2022](https://github.com/NiSE-Virginia-Tech/TSE-2022) (tr.2). | Bài nêu mã nguồn dựng sẵn có thể khác phần mềm thực tế (tr.13). | P · Một phần — chỉ tập con 975 ca, ba nhóm crypto (tr.8).<br>I · Đạt — FindSecBugs 1.10.1.<br>C · Không — không có Semgrep.<br>O · Đạt — P/R/F1 (Bảng 9, tr.10).<br>**Khớp RQ 3/4** — bằng chứng hỗ trợ trên tập con crypto. | **Cao (4/4)** — so sánh công cụ và thiết kế rõ; dataset/cỡ mẫu rõ; có baseline; metric được nêu (tr.6–10). |

## Căn cứ chấm cột Tin cậy

Chấm theo bốn câu hỏi trong RBL-1: (1) thiết kế so sánh rõ và số lần chạy được nêu (với công cụ phân tích tĩnh có kết quả cố định, không bắt buộc chạy lặp); (2) dataset và cỡ mẫu được mô tả; (3) có baseline/đối chứng; (4) metric và cách đo được nêu. 3–4 câu “có” = Cao; 2 = Vừa; 0–1 = Thấp. Các đánh giá dưới đây cần crosscheck với PDF trước khi chốt.

| Paper | 1. Thiết kế | 2. Dataset/cỡ mẫu | 3. Baseline/đối chứng | 4. Metric/cách đo | Tin cậy |
|---|---|---|---|---|---|
| R239 | Có — các kịch bản SAST/LLM được mô tả | Có — 2.740 ca | Có — SAST baseline | Có — P/R/F1 (tr.4, 19) | Cao (4/4) |
| R010 | Có — Semgrep baseline và LLM triage | Có — 2.740 ca | Có — Semgrep baseline | Có — TPR/FPR/F1 (tr.6) | Cao (4/4) |
| R179 | Có — nhiều công cụ được so sánh | Có — 975 ca, 3 nhóm crypto | Có — các công cụ đối chứng | Có — P/R/F1 (tr.8, 10) | Cao (4/4) |

## Ghi chú khi dùng số

- R239: Bảng 12 ghi TPR 0,97 nhưng recall 0,85. Không gộp hai số; cần kiểm định nghĩa và phép tính từ bảng theo CWE.
- R179: nêu rõ 975 ca trong phương pháp; Bảng 9 ghi “Overall (477)”. Không diễn giải các tỷ lệ nếu chưa làm rõ mẫu số.
- Các bài dùng phạm vi, cấu hình và cách tính khác nhau; không so trực tiếp các tỷ lệ giữa ba bài như một thử nghiệm head-to-head.
- Gần RQ 3/4 là mức khớp PICO, không có nghĩa bài đã kiểm tra đúng cặp công cụ và cấu hình `p/java`.

## GAP

GAP được tổng hợp từ ba bài INCLUDE. GAP-C/M/T/D lần lượt chỉ đối chứng, phép đo, cấu hình công cụ và dữ liệu/quy mô còn thiếu.

| Mã | Loại | Phát biểu (N = 3) | Paper nêu | Mạnh/yếu | Dạng rẻ / đắt |
|---|---|---|---|---|---|
| G1 | GAP-C (đối chứng chưa so) | Trong 3 paper, cả 3 thiếu một trong hai công cụ: R010 không có SpotBugs + FindSecBugs; R239 và R179 không có Semgrep. Không paper nào so riêng cặp công cụ của RQ. | R010 (tr.3–4), R239 (tr.19), R179 (tr.8) | **Mạnh (3/3)** | Rẻ: OWASP Benchmark công khai, hai nhóm công cụ miễn phí |
| G2 | GAP-M (khía cạnh chưa đo) | Trong 3 paper, không paper nào báo P, R, F1 của cả hai công cụ theo đủ 11 CWE kèm kiểm định: R010 có F1 theo 11 CWE nhưng chỉ cho Semgrep; R239 có số theo CWE nhưng chỉ cho FindSecBugs; R179 chỉ có 3 nhóm mật mã. | R010 (Bảng IV, tr.7), R239 (tr.21–31), R179 (Bảng 9, tr.10) | **Mạnh (3/3)** | Rẻ: benchmark có nhãn CWE từng ca |
| G3 | GAP-T (công cụ/cấu hình chưa thử) | Trong 3 paper, chỉ R010 có chạy Semgrep nhưng không ghi phiên bản hoặc bộ luật; không paper nào ghi dùng bộ luật `p/java`. | R010 (tr.3–4) | Yếu (1/3) | Rẻ: chỉ đổi cấu hình khi chạy |
| G4 | GAP-D (dữ liệu/quy mô thiếu) | Trong 3 paper, cả 3 nêu giới hạn gắn với benchmark/tập dữ liệu cố định hoặc dữ liệu dựng sẵn, có thể không phản ánh đầy đủ mã nguồn thật. | R010 (tr.8), R239 (tr.14), R179 (tr.13) | **Mạnh (3/3)** | Đắt: cần lỗ hổng thật có nhãn; ngoài phạm vi RQ |

**Đề xuất:** G1–G3 cùng gợi ý mở rộng R239 bằng cách chạy hai nhóm công cụ trên cùng OWASP Benchmark v1.2, cố định phiên bản và Semgrep `p/java`, chấm trên từng ca và theo 11 CWE. Báo cáo P/R/F1, confusion matrix và kiểm định ghép cặp/khoảng tin cậy nếu thiết kế cho phép. Đây là hướng làm, chưa phải kết quả đã đo. Ghi chú TPR/recall của R239 giữ ở phần “Ghi chú khi dùng số”, không dùng làm GAP.

