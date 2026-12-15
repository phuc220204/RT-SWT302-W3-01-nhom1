# Search log — Mạc Minh Tùng · OpenAlex

## 1. Tìm kiếm ngày 15/12/2026

SP27-W3-01 · Chạy trực tiếp mô-đun [OpenAlex của SLR Harvester v0.3.0](https://github.com/phuc220204/swt302-slr-harvester/blob/8c8aaef/src/sources/openalex.ts) dưới Node.js, không qua giao diện Chrome. Trường title_and_abstract.search, from_publication_date 2018-01-01. Không dùng API key. Chuỗi lấy từ [review protocol](../../team-synthesis/review-protocol.md).

```
("OWASP Benchmark" OR "static application security testing" OR SAST OR "vulnerability detection") AND (SpotBugs OR "Find Security Bugs" OR FindSecBugs OR Semgrep) AND (precision OR recall OR "F1" OR "false positive")
```

| Lượt | Nguồn | Báo về | Đã lấy |
|---|---|---:|---:|
| 1 | OpenAlex, String A | 57 | 57 |
| 2 | Lặp cùng chuỗi | 57 | 57 |

Khoảng 20–500 nên giữ String A. Mốc 701 của nhóm ngày 09/12 không tái hiện được. Chưa đủ căn cứ để xác định nguyên nhân. Không dùng mốc tham chiếu làm kết quả thực tế.

## 2. Ba phép kiểm

1. [API OpenAlex](https://api.openalex.org/works?filter=title_and_abstract.search%3A%28%22OWASP+Benchmark%22+OR+%22static+application+security+testing%22+OR+SAST+OR+%22vulnerability+detection%22%29+AND+%28SpotBugs+OR+%22Find+Security+Bugs%22+OR+FindSecBugs+OR+Semgrep%29+AND+%28precision+OR+recall+OR+%22F1%22+OR+%22false+positive%22%29%2Cfrom_publication_date%3A2018-01-01&per-page=200&select=id%2Cdoi%2Cdisplay_name%2Cpublication_year%2Cauthorships%2Cprimary_location%2Cabstract_inverted_index%2Ctype&cursor=*) báo 57, mô-đun thu 57. Truy vấn riêng chỉ lấy ID cũng báo 57. [Giao diện web](https://openalex.org/works?filter=title_and_abstract.search%3A%28%22OWASP+Benchmark%22+OR+%22static+application+security+testing%22+OR+SAST+OR+%22vulnerability+detection%22%29+AND+%28SpotBugs+OR+%22Find+Security+Bugs%22+OR+FindSecBugs+OR+Semgrep%29+AND+%28precision+OR+recall+OR+%22F1%22+OR+%22false+positive%22%29%2Cfrom_publication_date%3A2018-01-01) trả HTTP 403, chưa đối chiếu được bộ đếm trên web.
2. Mẫu Python random.Random(20261215).sample trên vị trí có DOI trong 57 dòng. Tra từng DOI qua endpoint works độc lập và đối chiếu tiêu đề, năm và DOI.

| ID | Tên | Năm | DOI / OpenAlex | Kết quả |
|---|---|---|---|---|
| R002 | Security Audit of WordPress 4.7.0: A Comparative Evaluation of SAST and DAST Tools Against a Known CVE Record | 2026 | [10.5281/zenodo.19638501](https://openalex.org/W7154840291) | Khớp cả 3 |
| R017 | LLM-Driven SAST-Genius: A Hybrid Static Analysis Framework for Comprehensive and Actionable Security | 2025 | [10.48550/arxiv.2509.15433](https://openalex.org/W4415933333) | Khớp cả 3 |
| R041 | Research on calibrated and cost-sensitive vulnerability alert governance for open-source software auditing | 2026 | [10.1016/j.array.2026.101061](https://openalex.org/W7167454698) | Khớp cả 3 |
| R010 | Penerapan DevSecOps pada Backend Sistem Koperasi Karyawan YPTM Universitas Merdeka Malang Menggunakan Pengujian SAST | 2026 | [10.55606/jupikom.v5i3.7725](https://openalex.org/W7221722655) | Khớp cả 3 |
| R006 | Fixed Detectors, Moving Code: How Well Do Static Security Analyzers Hold Up over a Decade of C/C++ Evolution? | 2026 | [10.48550/arxiv.2611.03742](https://openalex.org/W7225242462) | Khớp cả 3 |

3. So sánh toàn bộ 57 dòng trước làm sạch ở hai lượt, thứ tự và nội dung trùng nhau.

## 3. Nguồn và làm sạch

Nạp đủ 19 DOI từ [thẻ RQ](https://github.com/phuc220204/swt302-slr-harvester/blob/8c8aaef/src/core/rq.ts). Cột query đánh dấu các dòng DOI bổ sung. R001 đã có trong String A. R039 có bản trùng tên thiếu DOI, giữ bản có DOI. Giữ ID từ bảng cá nhân khi cùng DOI hoặc tiêu đề chuẩn hóa, cấp mã từ R181 cho bài mới. Mã không liên tục.

API OpenAlex không trả abstract cho R054, R065 và R068. CSV lưu đoạn trích tiếng Anh có đánh dấu, xem bản công bố của [R054](https://link.springer.com/chapter/10.1007/978-3-031-94273-0_4), bản tóm tắt theo DOI của [R065](https://eurekamag.com/research/100/875/100875206.php) và bản công bố của [R068](https://link.springer.com/chapter/10.1007/978-981-92-6837-5_20). R200 dùng abstract Semantic Scholar theo DOI. Địa chỉ email trong nội dung CSV được ẩn. Bản cũ có ba chuỗi tìm khác nhau, không cộng 180 dòng vào lượt này. Xem [đối chiếu hồ sơ cũ](legacy-review.md).

## 4. Toàn văn

| ID | PDF và cách lấy |
|---|---|
| R033 | [Pavlyshyn 2026](https://science.lpnu.ua/sites/default/files/journal-paper/2026/mar/42040/paper13vpavlyshynokrasko.pdf) |
| R029 | [Afrose 2022](https://arxiv.org/pdf/2112.04037) |
| R013 | [Spys 2025](https://csecurity.kubg.edu.ua/index.php/journal/article/download/957/792) · nội dung chính bằng tiếng Ukraina |
| R034, R053, R071, R163 | PDF trong thư mục cá nhân. R053 đã có bản 8 trang nên bỏ EC-A cũ, xem Bảng III trang 5. |
| R016, R041, R051, R196 | Bản PDF lưu trong Phuc/SLR/papers, sao chép vào papers của Tùng và đối chiếu số liệu. |
| R011 | IEEE 11551686, OpenAlex không có PDF, Semantic Scholar CLOSED, CORE hết thời gian chờ. [ResearchGate](https://www.researchgate.net/publication/406899373_Enhancing_Static_Analysis_through_LLM-Based_Semantic_Validation) yêu cầu xin bản. |
| R024 | IEEE 11300153, OpenAlex không có PDF, Semantic Scholar CLOSED, CORE hết thời gian chờ. [Kho UGM](https://prisma.simaster.ugm.ac.id/karya_files/design-and-evaluation-of-a-secure-coding-approach-based-on-static-and-dynamic-testing-in-compliance-with-iso-27001-2022-standard-dcfcd07e645d245babe887e5e2daa016/65aa188b-6601-11f1-ae8a-e4434b0aa6de) yêu cầu khóa do chủ tài liệu cấp. |
| R065 | Elsevier S0952197625034414, OpenAlex và Semantic Scholar không trả PDF, CORE không có kết quả. [Kho dữ liệu](https://github.com/w226688/HyVD-VP) không thay thế toàn văn. |

Chưa gửi yêu cầu cho tác giả. R011, R024 và R065 được ghi EXCLUDE theo EC-A ở vòng 2 vì chưa lấy được toàn văn. Khi có toàn văn, cập nhật quyết định, PRISMA và bảng Evidence.

## 5. Snowball một lượt

Seed [R163](https://doi.org/10.1145/3832100) có bản mở, đủ 2.740 ca và báo riêng Semgrep ở Bảng 2. Truy vấn OpenAlex W7127178521, dùng referenced_works và cites. API theo lô trả 39/41 tham chiếu. Mở riêng W6960023109 và W7103754783 để kiểm hai tiêu đề còn lại. Chiều tiến có R033 đã thu qua String A.

| Seed | Vòng | Hướng | Số đã lướt | Số thêm vào 01 | Số INCLUDE cuối |
|---|---:|---|---:|---:|---:|
| R163 | 1 | Lùi | 41 | 6 | 1 |
| R163 | 1 | Tiến | 18 | 3 | 0 |

| ID | Hướng | Tiêu đề | Kết quả |
|---|---|---|---|
| R196 | snowball-back | [Comparison and Evaluation on Static Application Security Testing (SAST) Tools for Java](https://doi.org/10.1145/3611643.3616262) | INCLUDE |
| R197 | snowball-back | [Large Language Models Versus Static Code Analysis Tools: A Systematic Benchmark for Vulnerability Detection](https://doi.org/10.1109/access.2025.3635168) | EXCLUDE |
| R198 | snowball-back | [A critical comparison on six static analysis tools: Detection, agreement, and precision](https://doi.org/10.1016/j.jss.2022.111575) | EXCLUDE |
| R199 | snowball-back | [Semgrep*: Improving the Limited Performance of Static Application Security Testing (SAST) Tools](https://doi.org/10.1145/3661167.3661262) | EXCLUDE |
| R200 | snowball-back | [An empirical study of security warnings from static application security testing tools](https://doi.org/10.1016/j.jss.2019.110427) | EXCLUDE |
| R201 | snowball-back | [Benchmarking Approach to Compare Web Applications Static Analysis Tools Detecting OWASP Top Ten Security Vulnerabilities](https://doi.org/10.32604/cmc.2020.010885) | EXCLUDE |
| R202 | snowball-fwd | [Context Guardian: LLM-Assisted Context-Aware Static Analysis for Vulnerability Detection](https://doi.org/10.1109/csr69374.2026.11759831) | EXCLUDE |
| R203 | snowball-fwd | [How much model does warning triage need? A cost-aware comparison from rules to locally run language models](https://doi.org/10.66308/air.e80134906) | EXCLUDE |
| R142 | snowball-fwd | [What the Model Cannot See: Name-Based Trust Lets Unverifiable Sanitizers Silence True Alerts in LLM-Based Static-Analysis Triage](https://doi.org/10.48550/arxiv.2612.00086) | EXCLUDE |

## 6. Đối chiếu PDF với file 03

| Mã | Tên file | Toàn văn |
|---|---|---|
| R013 | Spys_2025_StaticAnalysis.pdf | [PDF](papers/Spys_2025_StaticAnalysis.pdf) |
| R016 | Koterba_2026_Leveraging.pdf | [PDF](papers/Koterba_2026_Leveraging.pdf) |
| R029 | Afrose_2022_CryptoAPI.pdf | [PDF](papers/Afrose_2022_CryptoAPI.pdf) |
| R033 | Pavlyshyn_2026_SAST.pdf | [PDF](papers/Pavlyshyn_2026_SAST.pdf) |
| R034 | Beba_2021_Plugins.pdf | [PDF](papers/Beba_2021_Plugins.pdf) |
| R041 | Feng_2026_Research.pdf | [PDF](papers/Feng_2026_Research.pdf) |
| R051 | Li_2026_Collaborative.pdf | [PDF](papers/Li_2026_Collaborative.pdf) |
| R053 | Munson_2025_StaticAnalysis.pdf | [PDF](papers/Munson_2025_StaticAnalysis.pdf) |
| R071 | Li_2025_IRIS.pdf | [PDF](papers/Li_2025_IRIS.pdf) |
| R163 | Xiong_2026_Sifting.pdf | [PDF](papers/Xiong_2026_Sifting.pdf) |
| R196 | Li_2023_Comparison.pdf | [PDF](papers/Li_2023_Comparison.pdf) |
