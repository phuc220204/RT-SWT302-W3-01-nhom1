# Evidence Table — Khoa — Semantic Scholar

RQ SP27-W3-01: Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc p/java) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

Trích ngày 2026-12-14 cho 3 bài INCLUDE trong `03_final_included.csv` (phễu chính 3, snowballing 0). Số trang đếm theo file PDF trong `papers/` (trang 1 là trang đầu của file, không theo số in trên trang). P = precision, R = recall. N/A là bài không nêu.

Ba bài này trùng với bài của Phúc (Google Scholar): R211 = R006 của Phúc, R010 = R122, R194 = R232. Cột "Mã Phúc" để gộp ở `team-synthesis/`.

| Paper | Tool/LLM | Dataset | Metric | Đối chứng | Kết quả | Code | Hạn chế | Gần RQ | Tin cậy |
|---|---|---|---|---|---|---|---|---|---|
| **R211** (seed snowball; = R006 của Phúc)<br>Li và cộng sự, *Comparison and Evaluation on Static Application Security Testing (SAST) Tools for Java*, 2023, ESEC/FSE 2023<br>[10.1145/3611643.3616262](https://doi.org/10.1145/3611643.3616262) | SpotBugs 4.7.0 + Find Security Bugs 1.12.0; Semgrep 0.108.0; cùng CodeQL, Contrast, Horusec, Insider, SonarQube — 7 công cụ (Bảng 1, tr.3) | OWASP Benchmark (Java): 2.740 ca, gồm 1.415 có lỗ hổng và 1.325 an toàn (tr.4)<br>Java CVE Benchmark: 165 CVE thật (tr.3) | Precision, recall, F1 (tr.4) | 7 công cụ so với nhau, trong đó có SpotBugs + FindSecBugs và Semgrep (tr.3) | F1 trên OWASP Benchmark (Hình 3, tr.5): **SpotBugs + FindSecBugs 82,8%; Semgrep 79,8%**<br>Precision, recall riêng: N/A (hình không in số) | Trang dữ liệu của bài (tr.13) | Tính khái quát của kết quả (tr.10); ánh xạ luật sang CWE do tác giả tự làm (tr.11) | P (dữ liệu) · Đạt — OWASP Benchmark, 2.740 ca (tr.4); không ghi "v1.2".<br>I (SpotBugs + FindSecBugs) · Đạt — 4.7.0 + 1.12.0 (Bảng 1, tr.3).<br>C (Semgrep) · Đạt — Semgrep 0.108.0 (Bảng 1, tr.3). Không ghi bộ luật p/java.<br>O (số đo) · Đạt — F1 82,8% với 79,8% (Hình 3, tr.5).<br>Khớp RQ · 4/4 — bài duy nhất trong nguồn của Khoa đủ P, I, C, O. | **Cao** (4/4) |
| **R010** (= R122 của Phúc)<br>Li, *A Collaborative Software Vulnerability Detection Method Based on Large Language Models and Static Analysis*, 2026, Computers and Artificial Intelligence<br>[10.70267/cai.v3n8.6076](https://doi.org/10.70267/cai.v3n8.6076) | Semgrep 1.177.0, bộ luật p/owasp-top-ten; DeepSeek (deepseek-chat, temperature 0) (Bảng 4, tr.10). Không có SpotBugs | OWASP Benchmark Java v1.2: 2.740 ca, gồm 1.415 có lỗ hổng và 1.325 an toàn, 11 CWE (Bảng 3, tr.9); tập con 500 ca, seed 42 (tr.10) | Precision, recall, FPR, F1; đếm theo từng ca (micro) và trung bình theo CWE (macro) (tr.10); McNemar, bootstrap 95% CI (tr.12) | Semgrep + DeepSeek so với Semgrep chạy riêng (2.740 ca) và LLM chạy riêng (500 ca) (tr.9–11) | 2.740 ca (Bảng 6, tr.11): **Semgrep P 65,7%, R 70,3%, FPR 39,2%, F1 0,679** (TP 995, FP 520, FN 420, TN 805)<br>Macro theo 11 CWE: Semgrep P 0,674, R 0,716 (tr.11)<br>Semgrep không có luật cho CWE-330 và CWE-614 nên recall 2 loại này bằng 0 (tr.11) | N/A (không nêu kho code) | OWASP Benchmark là dữ liệu tổng hợp, khác mã công nghiệp (tr.15); chỉ một công cụ (Semgrep), một LLM (tr.15); chỉ Java, so với LLM chạy riêng chưa công bằng về token (tr.15) | P (dữ liệu) · Đạt — OWASP Benchmark Java v1.2, 2.740 ca (tr.9).<br>I (SpotBugs + FindSecBugs) · Không đạt — không chạy SpotBugs hay FindSecBugs.<br>C (Semgrep) · Đạt — Semgrep 1.177.0, p/owasp-top-ten (tr.10), khác p/java.<br>O (số đo) · Đạt — P 65,7%, R 70,3%, F1 0,679 (Bảng 6, tr.11).<br>Khớp RQ · 3/4 — thiếu I. | **Cao** (4/4) |
| **R194** (= R232 của Phúc)<br>Xiong và Zhang, *Sifting the Noise: A Comparative Study of LLM Agents in Vulnerability False Positive Filtering*, 2026, Proceedings of the ACM on Software Engineering (ISSTA)<br>[10.1145/3832100](https://doi.org/10.1145/3832100) (đọc bản arXiv 2601.22952v3) | Semgrep v1.145.0, CodeQL v2.23.7, SonarQube Community v9.9.8, Joern v4.0.454, luật mặc định (tr.6)<br>Aider, OpenHands, SWE-agent với Claude Sonnet 4, DeepSeek Chat, GPT-5. Không có SpotBugs | OWASP Benchmark v1.2: 2.740 ca, gồm 1.415 có lỗ hổng và 1.325 an toàn (Bảng 1, tr.6)<br>Vul4J 50 cảnh báo; OSS-Fuzz 50 cảnh báo (tr.20) | Accuracy, precision, recall, F1, FPR (Bảng 2, tr.11); FPR sau khi lọc (tr.12) | 4 công cụ SAST so với nhau (Bảng 2, tr.11); 3 agent so với LLM thường (tr.12) | Bảng 2 (tr.11): **Semgrep P 56,3%, R 90,4%, F1 69,4%, FPR 74,8%**; F1 cao nhất là CodeQL 74,4%<br>SWE-agent + Claude Sonnet 4 giảm FPR của tập hợp cảnh báo từ 98,3% còn 6,3% (tr.12) | [Zenodo 10.5281/zenodo.18420284](https://doi.org/10.5281/zenodo.18420284) (tr.21) | LLM không tất định dù temperature 0 (tr.19); mẫu Vul4J 50 cảnh báo, phần lớn một người gán nhãn (tr.20); OSS-Fuzz chỉ là tập kiểm 50 cảnh báo, không xếp hạng đủ (tr.20) | P (dữ liệu) · Đạt — OWASP Benchmark v1.2, 2.740 ca (tr.6).<br>I (SpotBugs + FindSecBugs) · Không đạt — không chạy SpotBugs.<br>C (Semgrep) · Đạt — Semgrep v1.145.0, luật mặc định (tr.6), khác p/java.<br>O (số đo) · Đạt — P 56,3%, R 90,4%, F1 69,4% (Bảng 2, tr.11).<br>Khớp RQ · 3/4 — thiếu I. | **Cao** (4/4) |

Cột Gần RQ lấy từ `near_rq` trong `03_final_included.csv`, đã đối lại với PDF và sửa số trang theo file PDF.

## Căn cứ chấm cột Tin cậy

Đếm số câu "có" trong 4 câu của RBL-1: 3–4 là Cao, 2 là Vừa, 0–1 là Thấp. Câu 1 chỉ tính "có" khi bài nêu cả so gì với gì lẫn số lần chạy (công cụ phân tích tĩnh cho kết quả cố định nên không bắt buộc chạy lặp).

| Bài | 1. Thiết kế rõ | 2. Dataset và cỡ mẫu | 3. Có baseline/đối chứng | 4. Metric có định nghĩa, cách đo | Tin cậy |
|---|---|---|---|---|---|
| R211 | Có: 7 công cụ, 2 bộ dữ liệu (tr.3–4); đo thời gian 3 lần (tr.9) | Có (tr.3–4) | Có (tr.3, tr.5) | Có (tr.4) | Cao |
| R010 | Có: 3 cách so với nhau (tr.9–10); gọi lặp 3 lần trên 30 cảnh báo để kiểm độ ổn định (tr.10) | Có (tr.9–10) | Có (tr.11) | Có (tr.10) | Cao |
| R194 | Có: 4 SAST, 3 agent, 3 LLM (tr.6–7); SAST quét một lượt với luật mặc định (tr.6), đủ vì kết quả cố định | Có (tr.6) | Có (tr.11–12) | Có (tr.6, tr.11) | Cao |

## Lưu ý khi dùng số

- **Chỉ R211 có số của cả hai công cụ**, và chỉ in F1 (82,8% với 79,8%). R010 và R194 chỉ có Semgrep.
- **Số của Semgrep giữa hai bài không so thẳng được:** R010 dùng p/owasp-top-ten (F1 0,679), R194 dùng luật mặc định (F1 69,4%), R211 không ghi bộ luật (F1 79,8%). Không bài nào dùng p/java.
- **Cách chấm khác nhau:** R010 và R194 đều tính một ca là "dương" khi có cảnh báo bất kỳ trong file, không cần CWE của cảnh báo khớp CWE của ca (R010 tr.10, R194 tr.6). R211 tự ánh xạ luật sang CWE (tr.11). Nhóm nên chấm bằng BenchmarkUtils và ghi rõ.
- **R010:** Semgrep p/owasp-top-ten không có luật cho CWE-330 và CWE-614 (tr.11), nên recall tổng bị kéo xuống; khi so theo CWE phải tách 2 loại này.
- **R194:** FPR 98,3% (tr.12) là của tập hợp cảnh báo cả 4 công cụ, không phải riêng Semgrep (74,8%).

## GAP

Lấy từ cột Hạn chế và cột Gần RQ của 3 bài trên. Gạch hạn chế đã có bài khác giải quyết. Vì N = 3 nên "mạnh" ở đây nghĩa là cả 3 bài cùng nêu; khi gộp với nhóm thì 3 bài này đã nằm trong 8 bài của Phúc (xem mã tương ứng ở trên), nên không làm tăng N.

| Mã | Loại | Phát biểu (N = 3) | Paper nêu | Mạnh/yếu | Dạng rẻ / đắt | Khớp G nhóm |
|---|---|---|---|---|---|---|
| K1 | GAP-C (đối chứng chưa so) | Trong 3 paper, chỉ 1 paper (R211) có số của cả SpotBugs + FindSecBugs lẫn Semgrep, và chỉ in F1; 2 paper còn lại (R010, R194) không chạy SpotBugs. Không paper nào so riêng cặp này. | R211 (Hình 3, tr.5), R010 (tr.10), R194 (tr.6) | **Mạnh** (3/3) | Rẻ: OWASP Benchmark công khai, hai công cụ miễn phí | G1 |
| K2 | GAP-T (cấu hình chưa thử) | Trong 3 paper, không paper nào dùng bộ luật Semgrep `p/java`: R010 dùng p/owasp-top-ten (tr.10), R194 dùng luật mặc định (tr.6), R211 không ghi bộ luật (tr.3). | R010, R194, R211 | **Mạnh** (3/3) | Rẻ: chỉ đổi cấu hình khi chạy | G3 |
| K3 | GAP-M (khía cạnh chưa đo) | Trong 3 paper, không paper nào báo P, R, F1 của cả hai công cụ theo 11 CWE và chấm có khớp CWE: R010 có số theo CWE và McNemar nhưng chỉ cho Semgrep với LLM, và không yêu cầu CWE khớp (tr.10–12); R194 chấm theo file, không theo CWE (tr.6); R211 tự ánh xạ CWE (tr.11) và chỉ in F1 (tr.5). | R010, R194, R211 | **Mạnh** (3/3) | Rẻ: OWASP Benchmark có nhãn từng ca theo CWE, BenchmarkUtils chấm sẵn | G2 |
| K4 | GAP-D (dữ liệu thiếu) | Trong 3 paper, 2 paper tự nêu kết quả chỉ trên dữ liệu tổng hợp hoặc khó khái quát: R010 (tr.15), R211 (tr.10). R194 có thêm Vul4J và OSS-Fuzz nhưng chỉ cho cảnh báo của CodeQL, mẫu 50 (tr.20). | R010, R211 (R194 một phần) | Yếu (2/3) | Đắt: cần dữ liệu lỗ hổng thật có nhãn | G4 |

**Gạch:** "LLM không tất định" (R194 tr.19) và "chỉ một LLM, so với LLM chưa công bằng về token" (R010 tr.15) không thuộc RQ vì RQ không dùng LLM.

**Ý kiến của Khoa:** đồng ý với đề xuất của nhóm (G1 làm gap chính, đo theo G2, cố định cấu hình theo G3). Nguồn Semantic Scholar thêm hai chứng cứ cho G2/G3: (1) Semgrep p/owasp-top-ten không có luật cho CWE-330 và CWE-614 (R010 tr.11), nên kết quả theo CWE phụ thuộc mạnh vào bộ luật; (2) hai bài dùng cách chấm theo file, không khớp CWE (R010 tr.10, R194 tr.6), nên Protocol cần cố định cách chấm.
