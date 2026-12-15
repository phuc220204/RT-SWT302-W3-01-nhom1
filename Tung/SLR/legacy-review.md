# Đối chiếu bộ OpenAlex ngày 09/12/2026

Tệp cá nhân OpenAlex_SAST_180.xlsx có 180 dòng, 14 nhóm DOI lặp và 9 dòng thiếu abstract. Các dòng này chưa qua cùng một lượt tìm theo giao thức mới. Không dùng tổng 180 cho PRISMA ngày 15/12.

| Truy vấn cũ | Số dòng |
|---|---|
| ("OWASP Benchmark" OR "static application security testing" OR SAST OR "vulnerability detection") AND (SpotBugs OR "Find Security Bugs" OR FindSecBugs OR Semgrep) AND (precision OR recall OR "F1" OR "false positive") | 70 |
| ("CryptoAPI-Bench" OR "ApacheCryptoAPI-Bench" OR "CWE-Bench-Java" OR Vul4J) AND ("static analysis" OR "vulnerability detection") | 36 |
| Java AND (CodeQL OR SonarQube OR CryptoGuard OR CogniCrypt OR Xanitizer) AND (benchmark OR evaluation OR empirical) AND (security OR vulnerability OR "cryptographic misuse") | 74 |

## Mười bài từng vào vòng 2

| ID cũ | Tên bài | Quyết định cũ | Lượt mới |
|---|---|---|---|
| R034 | Critical Understanding of Security Vulnerability Detection Plugin Evaluation Reports | EXCLUDE | EXCLUDE |
| R045 | CryptoLLM: Harnessing the Power of LLMs to Detect Cryptographic API Misuse | EXCLUDE | Ngoài tập chạy lại |
| R053 | ♪ With a Little Help from My (LLM) Friends: Enhancing Static Analysis with LLMs to Detect Software Vulnerabilities | EXCLUDE | INCLUDE |
| R071 | IRIS: LLM-Assisted Static Analysis for Detecting Security Vulnerabilities | EXCLUDE | EXCLUDE |
| R097 | TriVul: Improving Precision of Static Vulnerability Detection through Multi-agent Reasoning | EXCLUDE | Ngoài tập chạy lại |
| R123 | CryptoAPI-Bench: A Comprehensive Benchmark on Java Cryptographic API Misuses | EXCLUDE | Ngoài tập chạy lại |
| R124 | Automatic Detection of Java Cryptographic API Misuses: Are We There Yet? | INCLUDE | Ngoài tập chạy lại |
| R136 | CryptoGuard: High Precision Detection of Cryptographic Vulnerabilities in Massive-sized Java Projects | EXCLUDE | Ngoài tập chạy lại |
| R159 | Industrial Experience of Finding Cryptographic Vulnerabilities in Large-scale Codebases | EXCLUDE | Ngoài tập chạy lại |
| R163 | Sifting the Noise: A Comparative Study of LLM Agents in Vulnerability False Positive Filtering | INCLUDE | INCLUDE |

Đã tìm lại [PDF R097 của nhóm tác giả](https://s2elab.org/preprints/sas26-preprint.pdf). Bài dùng CWE-Bench-Java nên không đáp ứng IC-P. PDF được lưu cục bộ cùng bộ cũ.

## Bằng chứng bổ sung ngoài phễu hiện tại

R124 là kết quả của lượt tìm mở rộng cũ. Không đưa vào tổng INCLUDE khi chưa có quyết định của nhóm về nguồn bổ sung.

| Paper | Tool/LLM | Dataset | Metric | Đối chứng | Kết quả | Code | Hạn chế | Gần RQ | Tin cậy |
|---|---|---|---|---|---|---|---|---|---|
| **R124**<br>Zhang và cộng sự, *Automatic Detection of Java Cryptographic API Misuses: Are We There Yet?*, 2023 (trực tuyến 2022), IEEE Transactions on Software Engineering<br>[10.1109/TSE.2022.3150302](https://doi.org/10.1109/TSE.2022.3150302) | SpotBugs với plugin Find Security Bugs (FindSecBugs), dùng luật tích hợp. Phiên bản hai thành phần N/A. Không có Semgrep. | Ba bộ dữ liệu gồm CryptoBench, MUBench và OWASP Benchmark v1.2. Phần OWASP có 975 chương trình Java, gồm 477 ca dùng sai và 498 ca dùng đúng API mật mã (tr.8). | Precision, recall, F1 theo từng loại API và trên cả tập con (tr.8–10). | So FindSecBugs với CogniCrypt, CryptoGuard, SonarQube và Xanitizer trên cùng nhãn chuẩn (Bảng 9, tr.10). | Bảng 9 (tr.10), dòng Overall (477) cho **FindSecBugs P 100%, R 92%, F1 96%**.<br>F1 theo API là 100% với Cipher, 82% với MessageDigest và 100% với SecureRandom. | [GitHub · TSE-2022](https://github.com/NiSE-Virginia-Tech/TSE-2022/) (tr.2) | Tác giả lưu ý kết quả phụ thuộc vào dạng lỗi, công cụ và dữ liệu được chọn (§6, tr.13). Phần OWASP chỉ xét ba loại API (tr.8). | P (dữ liệu) · Đạt một phần — Tập con OWASP v1.2, 975 chương trình (tr.8).<br>I (SpotBugs + FindSecBugs) · Đạt — Bảng 9 có kết quả riêng cho FindSecBugs.<br>C (Semgrep) · Không đạt — Không có Semgrep.<br>O (số đo) · Đạt — Có P, R và F1 (tr.10).<br>Khớp RQ · 3/4 nếu tính cùng benchmark — Dùng làm căn cứ cho nhóm API mật mã. | **Cao** (4/4) |
