# Search log — Phúc — Google Scholar

## Google Scholar — Phúc — 2026-12-09

- Search string gốc (thẻ RQ): `("OWASP Benchmark" OR "static application security testing" OR SAST OR "vulnerability detection") AND (SpotBugs OR "Find Security Bugs" OR FindSecBugs OR Semgrep) AND (precision OR recall OR "F1" OR "false positive")`
- Công cụ: đọc trang kết quả Scholar trên Chrome, xử lý dữ liệu bằng mã của SWT302 SLR Harvester. Mỗi lượt dưới đây ghi **đúng chuỗi đã gửi**.

| # | Ngày | Nguồn | Cách lấy | Chuỗi đã gửi (nguyên văn) | Số khối | Trường tìm + bộ lọc | Nguồn báo | Lấy về | Lý do chỉnh / ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-09 | Google Scholar | Đọc trang đang xem | `"OWASP Benchmark" "SpotBugs" "precision"` | 3 khối (P·I·O) | Google Scholar mặc định (toàn văn); năm ≥ 2018; 20 kết quả/trang; tối đa 200 kết quả đầu theo relevance | 47 | 47 | Chuỗi rút gọn 1/4 của String A (Scholar không chạy Boolean dài; mỗi khối một từ khóa). 47 kết quả (20–500): giữ nguyên chuỗi, đọc hết.; 3 trang (start 0, 20, 40) |
| 2 | 2026-12-09 | Google Scholar | Đọc trang đang xem | `"static application security testing" "Find Security Bugs" "recall"` | 3 khối (P·I·O) | Google Scholar mặc định (toàn văn); năm ≥ 2018; 20 kết quả/trang; tối đa 200 kết quả đầu theo relevance | 34 | 34 | Chuỗi rút gọn 2/4 của String A. 34 kết quả (20–500): giữ nguyên chuỗi, đọc hết.; 2 trang (start 0, 20) |
| 3 | 2026-12-09 | Google Scholar | Đọc trang đang xem | `"SAST" "FindSecBugs" "F1"` | 3 khối (P·I·O) | Google Scholar mặc định (toàn văn); năm ≥ 2018; 20 kết quả/trang; tối đa 200 kết quả đầu theo relevance | 34 | 34 | Chuỗi rút gọn 3/4 của String A. 34 kết quả (20–500): giữ nguyên chuỗi, đọc hết.; 2 trang (start 0, 20) |
| 4 | 2026-12-09 | Google Scholar | Đọc trang đang xem | `"vulnerability detection" "Semgrep" "false positive"` | 3 khối (P·I·O) | Google Scholar mặc định (toàn văn); năm ≥ 2018; 20 kết quả/trang; tối đa 200 kết quả đầu theo relevance | 454 | 200 | Chuỗi rút gọn 4/4 của String A. 454 kết quả (< 500): giữ nguyên chuỗi, không thêm khối dataset; đọc 200 kết quả đầu theo relevance (giới hạn nhóm chốt cho Scholar).; 10 trang (start 0, 20, 40, 60, 80, 100, 120, 140, 160, 180) |
| 5 | 2026-12-09 | Thẻ RQ | Thêm theo DOI (bài trên thẻ RQ) | `("OWASP Benchmark" OR "static application security testing" OR SAST OR "vulnerability detection") AND (SpotBugs OR "Find Security Bugs" OR FindSecBugs OR Semgrep) AND (precision OR recall OR "F1" OR "false positive")` | 3 khối (P·I·O) | tra metadata theo DOI từng bài | — | 19 | 19 DOI bài nền trên thẻ RQ; metadata tra theo DOI qua Semantic Scholar (16) và doi.org (3); lấy đủ 19/19. |

- Bỏ trùng: trước **334**, sau **287** (trùng DOI: 28; trùng tiêu đề + tác giả + năm: 19). record_id đánh khi gộp, trước bỏ trùng, nên 01 có thể nhảy số.
- Kiểm 1 phút (287 dòng): trống doi 88 (31%), trống abstract 86 (30%), trống year 12 (4%).
- 88 bản ghi **không có DOI**: bỏ trùng bằng tiêu đề chuẩn hóa + năm (+ họ tác giả đầu nếu có).
- Bổ sung DOI và abstract (2026-12-09): DOI theo tiêu đề qua Crossref, chỉ nhận khi tiêu đề chuẩn hóa khớp hoàn toàn; abstract theo DOI qua Semantic Scholar và doi.org, bài không có DOI dò tiêu đề khớp hoàn toàn trên Semantic Scholar, bổ sung thêm từ trang nhà xuất bản khi rà lại vòng 1 (thêm 203 abstract). OpenAlex không dùng được vì đã hết hạn mức miễn phí trong ngày.

### Ba phép kiểm (RBL-1 Bước 3)

| Phép kiểm | Cách làm | Kết quả |
|---|---|---|
| 1. Số bản ghi khớp nguồn | So số bản ghi đọc được với số Scholar báo ở trang 1 | Chuỗi 1: 47/47; chuỗi 2: 34/34; chuỗi 3: 34/34; chuỗi 4: 200/454 (dừng ở giới hạn 200 kết quả đầu). Khớp. |
| 2. Đối chiếu 5 bản ghi ngẫu nhiên | Chọn ngẫu nhiên 5 bản ghi Scholar có DOI, so tiêu đề và năm trong 01 với metadata gốc trên doi.org | R048, R165, R173, R207, R269: 5/5 khớp tiêu đề và năm. |
| 3. Chạy lại cùng chuỗi | So số kết quả Scholar báo ở các trang sau của cùng chuỗi | Chuỗi 1–3 giữ nguyên số (47, 34, 34). Chuỗi 4 báo 454 ở trang 1–8 và 452 ở trang 9–10: Scholar ước lượng lại tổng, lệch 2 kết quả (< 0,5%), không ảnh hưởng 200 kết quả đầu đã đọc. |

### Lọc vòng 1 (tiêu đề + abstract) → 02_after_screening_v1.csv

- Tổng 287 bản ghi: INCLUDE 29, EXCLUDE 258.
- EXCLUDE theo mã: IC-T 104, IC-P 104, IC-I 23, EC-O 8, IC-L 8, EC-N 7, EC-D 2, EC-S 2.
- Chỉ dùng hai nhãn INCLUDE và EXCLUDE (cô yêu cầu ngày 2026-12-10). Bản ghi thiếu abstract, hoặc abstract chưa nêu rõ dataset (OWASP Benchmark) hay công cụ (SpotBugs + FindSecBugs, Semgrep), được INCLUDE để đọc PDF ở vòng 2; `v1_reason` của các bản ghi này bắt đầu bằng "Kiểm ở PDF".
- Bản tô màu: sheet `V1` trong `03_final_included.xlsx` (cùng dữ liệu với file .csv này); sheet `V2` là kết quả vòng 2.

### Rà lại vòng 1 (2026-12-10)

- 54 preprint từng bị loại theo IC-T: tra bản đã đăng trên arXiv, Crossref (tiêu đề khớp hoàn toàn) và Semantic Scholar. 8 bài đã đăng hoặc có dấu hiệu được nhận đăng thì xét lại theo tiêu chí khác: R055, R147, R197, R213, R293, R323 loại theo IC-P; R270 loại theo EC-O; R237 loại theo EC-D. 46 bài còn lại giữ IC-T. 8 preprint SSRN không có trong Semantic Scholar nên chỉ tra được trên Crossref.
- 22 bài không có abstract, từng bị loại vì lý do khác IC-T/IC-L: tìm được abstract của 12 bài. R304 chuyển sang đọc PDF. R026 sửa lý do từ EC-D sang IC-P, R315 từ IC-I sang IC-P. Các bài vẫn không có abstract chỉ giữ EXCLUDE khi tiêu đề đã đủ rõ (PHP, iOS, DAST, bài trùng, bộ dữ liệu riêng).
- R285 và R295 chuyển sang EXCLUDE IC-P sau khi đọc abstract/giới thiệu trên trang Springer. R295 và R300 sửa DOI bị dư đuôi `.pdf`.
- R191: tiêu đề trên Scholar bị cắt cụt, đã tìm ra tên đầy đủ và DOI qua Crossref (RAID 2026, trang 143–172). EXCLUDE IC-P vì không dùng OWASP Benchmark.
- R016: EXCLUDE IC-T ngay ở vòng 1 như các preprint khác; khớp RQ 3/4 nên giữ trong danh sách ứng viên phản chứng, PDF vẫn lưu ở `papers/`.

### Toàn văn (Bước 5) → 03_final_included.csv

29 bản ghi INCLUDE ở vòng 1 được tìm toàn văn ngày 2026-12-10. Lấy được 24 bài (PDF trong `papers/`) từ OpenAlex, arXiv, trang nhà xuất bản (ACM, MDPI, TechScience, ZeusPress, Nature, CEUR, IEEE Access, ScienceDirect), kho NVA (Na Uy), kho KU Leuven, kho đại học Mälardalen, eScholarship (đại học California) và trang tạp chí. R002 dùng bản preprint arXiv 2506.16899 của chính bài ISI 2025.

R007 đọc miễn phí được trên ACM Digital Library (lúc đầu OpenAlex báo closed).

Đã gửi mail nhờ cô hỗ trợ ngày 2026-12-10. Kiểm tra Drive của cô cùng ngày: chưa có bài nào trong 5 bài dưới đây.

Chưa lấy được 5 bài (`DOI | các cách đã thử | ngày`):

| record_id | DOI | Các cách đã thử | Ngày |
|---|---|---|---|
| R008 | 10.1109/icbase70763.2026.11619421 | OpenAlex (closed); Semantic Scholar (closed); arXiv theo tiêu đề; IEEE (không có quyền truy cập) | 2026-12-10 |
| R073 | 10.1007/978-3-030-34339-2_11 | OpenAlex (closed); Semantic Scholar (không có PDF); arXiv theo tiêu đề; Springer (chỉ có abstract) | 2026-12-10 |
| R096 | 10.1109/icspis68676.2025.11551686 | OpenAlex (closed); Semantic Scholar (closed); arXiv theo tiêu đề; IEEE (không có quyền truy cập) | 2026-12-10 |
| R217 | 10.1109/icast68191.2025.11300153 | OpenAlex (closed); Semantic Scholar (không có PDF); arXiv theo tiêu đề; IEEE (không có quyền truy cập) | 2026-12-10 |
| R304 | 10.1007/978-3-032-11539-3_7 | arXiv theo tiêu đề; Springer (chỉ có abstract) | 2026-12-10 |

"IEEE (không có quyền truy cập)": thử tải một bài IEEE khác của nhóm bằng tài khoản cá nhân thì bị từ chối, và trường không có truy cập theo tổ chức; không thử lại từng bài.

Các bài này tạm gán EC-A ở vòng 2. Có PDF sẽ đọc và xét lại.

### Lọc vòng 2 (toàn văn)

- 24 bài đã xét trên toàn văn, tập trung vào phần phương pháp, dữ liệu và kết quả; số trang dẫn chứng ghi ở cột `v2_reason`. INCLUDE 8, EXCLUDE 16 (IC-P 13, IC-I 2, EC-O 1). 5 bài chưa có toàn văn tạm EXCLUDE theo EC-A.
- `near_rq` chấm theo PICO của RQ, chỉ cho bài INCLUDE: mỗi ô gồm 4 dòng P, I, C, O (đạt hay không, kèm số trang) và 1 dòng kết luận. Bảng tóm tắt:

| record_id | P: OWASP Benchmark v1.2 (Java) | I: SpotBugs + FindSecBugs | C: Semgrep | O: precision, recall, F1 | Khớp |
|---|---|---|---|---|---|
| R006 (seed) | có, OWASP Benchmark 2.740 ca (tr.3–4) | có, SpotBugs 4.7.0 + FindSecBugs 1.12.0 (tr.3) | có, Semgrep 0.108.0, không ghi dùng p/java (tr.3) | có, precision, recall, F1 (Hình 3, tr.5) | 4/4 |
| R010 | có, OWASP Benchmark v1.2, 2.740 ca (tr.5) | có, FindSecBugs, không ghi phiên bản (tr.7) | có, Semgrep, không ghi bộ luật (tr.6) | có, precision, recall, F1 (Bảng 4, tr.17) | 4/4 |
| R005 | có, OWASP Benchmark v1.2, 2.740 ca (tr.3, tr.9) | có, SpotBugs 4.1.4 + FindSecBugs 1.10.1 (tr.10) | không có Semgrep | có một phần, chỉ TPR (tức recall) và FPR trên biểu đồ (tr.5) | 3/4 |
| R050 | có, OWASP Benchmark 2.740 ca (tr.4) | có, SpotBugs + FindSecBugs 1.13.0 (tr.19) | không có Semgrep | có, precision, recall, F1 (Bảng 12, tr.19) | 3/4 |
| R015 | có, OWASP Benchmark, chấm trên 393 ca của tập test (tr.4–6) | không tính, SpotBugs/FindSecBugs không ra cảnh báo nào (tr.5–6) | có, Semgrep (tr.4) | có, precision, recall, F1 (Bảng 7, tr.6) | 3/4 |
| R122 | có, OWASP Benchmark v1.2, 2.740 ca (tr.9) | không có SpotBugs | có, Semgrep 1.177.0, bộ luật p/owasp-top-ten (tr.10) | có, precision, recall, F1, FPR (Bảng 6, tr.11) | 3/4 |
| R141 | có, OWASP Benchmark v1.2, 2.740 ca (tr.3) | không có SpotBugs | có, Semgrep, không ghi bộ luật (tr.3–4) | có, TPR (tức recall), FPR, F1 (Bảng III, tr.6) | 3/4 |
| R232 | có, OWASP Benchmark v1.2, 2.740 ca (tr.6) | không có SpotBugs | có, Semgrep 1.145.0, luật mặc định (tr.6) | có, precision, recall, F1, FPR (Bảng 2, tr.11) | 3/4 |

- R002 bị loại theo IC-I, cùng lý do với R307: SpotBugs + FindSecBugs chỉ sinh cảnh báo để LLM lọc, bài không đánh giá riêng công cụ.

Kết quả của hai công cụ trên OWASP Benchmark ở các bài INCLUDE (F1; R005 chỉ có biểu đồ nên không ghi):

| | R006 | R010 | R050 | R015 (393 ca) | R122 | R141 | R232 |
|---|---|---|---|---|---|---|---|
| SpotBugs + FindSecBugs | 82,8% | 56% | 77% | – | – | – | – |
| Semgrep | 79,8% | 66% | – | 76,2% | 67,9% | 74,2% | 69,4% |

- R010 cho kết quả ngược với R006, nhưng không so thẳng được: precision 0,42 và recall 0,81 trên 1.415 ca lỗi suy ra khoảng 1.583 cảnh báo sai, vượt 1.325 ca an toàn, nên bài không đếm theo từng ca.
- R050: Bảng 12 ghi TPR 0,97 nhưng Recall 0,85. Tính lại từ bảng từng CWE (tr.21–31) ra precision 0,68, recall 0,97, F1 0,80.
- Cách đếm, phiên bản và bộ luật Semgrep khác nhau giữa các bài. Không bài INCLUDE nào ghi dùng bộ luật `p/java`.

### Snowball (Bước 8) — 2026-12-10

Seed: R006, Li và cộng sự 2023, *Comparison and Evaluation on Static Application Security Testing (SAST) Tools for Java*, DOI 10.1145/3611643.3616262. Chọn vì INCLUDE ở vòng 2, near_rq 4/4 (cần ≥ 3/4) và có khoảng 100 bài trích dẫn (cần 10–200). R010 cũng 4/4 nhưng mới có 4 bài trích dẫn.

| Seed | Vòng | Hướng | Số đã lướt | Số thêm vào 01 | Số include cuối |
|---|---|---|---|---|---|
| R006 | 1 | Lùi (References) | 107 | 7 | 0 |
| R006 | 1 | Tiến (Cited by) | 121 | 24 | 0 |

- Lùi: 107 mục trong danh mục tham khảo của PDF. OpenAlex có siêu dữ liệu của 40 bài khoa học, các mục còn lại chủ yếu là trang web và công cụ. Semantic Scholar không trả về danh mục tham khảo của bài này.
- Tiến: Semantic Scholar 93 bài và OpenAlex 116 bài, gộp và bỏ trùng còn 121.
- Bỏ các bài đã có trong 01 (lùi 4, tiến 28), bài trước 2018 và bài có tiêu đề không liên quan. Bài mới là R335–R365, `source` = `snowball-back` hoặc `snowball-fwd`.
- Vòng 1: 31 bài mới, INCLUDE 4, EXCLUDE 27 (IC-P 16, IC-T 10, IC-L 1).
- Vòng 2: R337 và R345 bị loại theo IC-P. R342 bị loại theo IC-P sau khi đọc bản SSRN. R355 chưa có toàn văn, tạm EXCLUDE theo EC-A, nên "số include cuối" có thể tăng khi đọc được bài này.
- R364 (luận văn, chạy Semgrep và SpotBugs + FindSecBugs trên OWASP Benchmark v1.2) bị loại theo IC-T nhưng đưa vào danh sách ứng viên phản chứng.
- R006 cũng là paper trọng tâm của RQ: xem `paper-trong-tam.md`. Danh sách riêng 31 bài snowball: `04_snowball_v3.xlsx` (sheet `V3`), cùng dữ liệu với 02 và 03.

| record_id | DOI | Các cách đã thử | Ngày |
|---|---|---|---|
| R355 | 10.1109/dessert65323.2024.11122171 | OpenAlex (closed); Semantic Scholar (không có PDF) | 2026-12-10 |

### Tổng hợp

| | Tổng | INCLUDE | EXCLUDE |
|---|---|---|---|
| Vòng 1 (`02_after_screening_v1.csv`, sheet V1) | 318 | 33 | 285 |
| Vòng 2 (`03_final_included.csv`, sheet V2) | 33 | 8 | 25 (19 bài đã đọc, 6 bài EC-A) |

Danh sách paper FINAL: R005, R006, R010, R015, R050, R122, R141, R232.
