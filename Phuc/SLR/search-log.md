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

- Tổng 287 bản ghi: INCLUDE 4, Unsure 27, EXCLUDE 256.
- EXCLUDE theo mã: IC-T 103, IC-P 103, IC-I 23, EC-O 8, IC-L 8, EC-N 7, EC-D 2, EC-S 2.
- Unsure: bản ghi thiếu abstract, hoặc abstract chưa nêu rõ dataset (OWASP Benchmark) hay công cụ (SpotBugs + FindSecBugs, Semgrep); preprint khớp đủ P/I/O cũng để Unsure. Các bản ghi INCLUDE và Unsure sang Bước 5 (lấy toàn văn).
- Bản có tô màu theo quyết định vòng 1 là `02_after_screening_v1.xlsx` (cùng dữ liệu với file .csv).

### Rà lại vòng 1 (2026-12-10)

- 54 preprint từng bị loại theo IC-T: tra bản đã đăng trên arXiv, Crossref (tiêu đề khớp hoàn toàn) và Semantic Scholar. 8 bài đã đăng hoặc có dấu hiệu được nhận đăng thì xét lại theo tiêu chí khác: R055, R147, R197, R213, R293, R323 loại theo IC-P; R270 loại theo EC-O; R237 loại theo EC-D. 46 bài còn lại giữ IC-T. 8 preprint SSRN không có trong Semantic Scholar nên chỉ tra được trên Crossref.
- 22 bài không có abstract, từng bị loại vì lý do khác IC-T/IC-L: tìm được abstract của 12 bài. R304 đổi thành Unsure. R026 sửa lý do từ EC-D sang IC-P, R315 từ IC-I sang IC-P. Các bài vẫn không có abstract chỉ giữ EXCLUDE khi tiêu đề đã đủ rõ (PHP, iOS, DAST, bài trùng, bộ dữ liệu riêng).
- R285 và R295 đổi từ Unsure sang EXCLUDE IC-P sau khi đọc abstract/giới thiệu trên trang Springer. R295 và R300 sửa DOI bị dư đuôi `.pdf`.

### Toàn văn (Bước 5) → 03_final_included.csv

31 bản ghi INCLUDE/Unsure ở vòng 1 được tìm toàn văn ngày 2026-12-10. Lấy được 23 bài (PDF trong `papers/`) từ OpenAlex, arXiv, trang nhà xuất bản (ACM, MDPI, TechScience, ZeusPress, Nature, CEUR, IEEE Access, ScienceDirect), kho NVA (Na Uy), kho KU Leuven và trang tạp chí. R002 dùng bản preprint arXiv 2506.16899 của chính bài ISI 2025.

R007 đọc miễn phí được trên ACM Digital Library (lúc đầu OpenAlex báo closed).

Đã gửi mail nhờ cô hỗ trợ ngày 2026-12-10. Kiểm tra Drive của cô cùng ngày: chưa có bài nào trong 8 bài dưới đây.

Chưa lấy được 8 bài (`DOI | các cách đã thử | ngày`):

| record_id | DOI | Các cách đã thử | Ngày |
|---|---|---|---|
| R008 | 10.1109/icbase70763.2026.11619421 | OpenAlex (closed); Semantic Scholar (closed); arXiv theo tiêu đề; IEEE (không có quyền truy cập) | 2026-12-10 |
| R073 | 10.1007/978-3-030-34339-2_11 | OpenAlex (closed); Semantic Scholar (không có PDF); arXiv theo tiêu đề; Springer (chỉ có abstract) | 2026-12-10 |
| R096 | 10.1109/icspis68676.2025.11551686 | OpenAlex (closed); Semantic Scholar (closed); arXiv theo tiêu đề; IEEE (không có quyền truy cập) | 2026-12-10 |
| R141 | 10.1109/llm4code66737.2025.00008 | OpenAlex (closed); Semantic Scholar (closed); arXiv theo tiêu đề; IEEE (không có quyền truy cập) | 2026-12-10 |
| R191 | (chương sách RAID 2026, chưa có DOI) | Tiêu đề trên Scholar bị cắt cụt, chưa xác định được tên đầy đủ để tìm | 2026-12-10 |
| R217 | 10.1109/icast68191.2025.11300153 | OpenAlex (closed); Semantic Scholar (không có PDF); arXiv theo tiêu đề; IEEE (không có quyền truy cập) | 2026-12-10 |
| R267 | 10.1109/icstw72326.2026.00040 | OpenAlex (closed); Semantic Scholar (closed); arXiv theo tiêu đề; IEEE (không có quyền truy cập) | 2026-12-10 |
| R304 | 10.1007/978-3-032-11539-3_7 | arXiv theo tiêu đề; Springer (chỉ có abstract) | 2026-12-10 |

"IEEE (không có quyền truy cập)": thử tải một bài IEEE khác của nhóm bằng tài khoản cá nhân thì bị từ chối, và trường không có truy cập theo tổ chức; không thử lại từng bài.

Các bài này để `v2_decision = Unsure` trong 03, chưa gán EC-A. Khi có PDF sẽ đọc và cập nhật.

### Lọc vòng 2 (toàn văn)

- 23 bài đã xét trên toàn văn, tập trung vào phần phương pháp, dữ liệu và kết quả; số trang dẫn chứng ghi ở cột `v2_reason`. INCLUDE 8, EXCLUDE 15 (IC-P 12, IC-I 1, IC-T 1, EC-O 1). 8 bài chưa có toàn văn để Unsure.
- `near_rq` = số yếu tố khớp trong 4: P (OWASP Benchmark v1.2, Java), I (SpotBugs + FindSecBugs được đánh giá), C (Semgrep được đánh giá), O (có precision/recall/F1 hoặc TPR/FPR). Bài chưa có toàn văn để trống.
- Bài khớp 4/4: R006 và R010, hai bài cho kết quả ngược chiều về F1 (R006: SpotBugs + FindSecBugs 82,8%, Semgrep 79,8%; R010: FindSecBugs 0,56, Semgrep 0,66).
- R016 (preprint arXiv, khớp 3/4) bị loại theo IC-T nhưng đưa vào danh sách ứng viên phản chứng.

### Snowball (Bước 8) — 2026-12-10

Seed: R006, Li và cộng sự 2023, *Comparison and Evaluation on Static Application Security Testing (SAST) Tools for Java*, DOI 10.1145/3611643.3616262. Chọn vì khớp RQ 4/4, có số liệu và có bản mở. R010 cũng khớp 4/4 nhưng ra năm 2026 nên gần như chưa có bài trích dẫn.

| Seed | Vòng | Hướng | Số đã lướt | Số thêm vào 01 | Số include cuối |
|---|---|---|---|---|---|
| R006 | 1 | Lùi (References) | 107 | 7 | 0 |
| R006 | 1 | Tiến (Cited by) | 121 | 24 | 0 |

- Lùi: 107 mục trong danh mục tham khảo của PDF. OpenAlex có siêu dữ liệu của 40 bài khoa học, các mục còn lại chủ yếu là trang web và công cụ. Semantic Scholar không trả về danh mục tham khảo của bài này.
- Tiến: Semantic Scholar 93 bài và OpenAlex 116 bài, gộp và bỏ trùng còn 121.
- Bỏ các bài đã có trong 01 (lùi 4, tiến 28), bài trước 2018 và bài có tiêu đề không liên quan. Bài mới là R335–R365, `source` = `snowball-back` hoặc `snowball-fwd`.
- Vòng 1: 31 bài mới, Unsure 4, EXCLUDE 27 (IC-P 16, IC-T 10, IC-L 1).
- Vòng 2: R337 và R345 bị loại theo IC-P. R342 và R355 chưa có toàn văn, để Unsure. Vì vậy "số include cuối" có thể tăng khi đọc được hai bài này.
- R364 (luận văn, chạy Semgrep và SpotBugs + FindSecBugs trên OWASP Benchmark v1.2) bị loại theo IC-T nhưng đưa vào danh sách ứng viên phản chứng.

| record_id | DOI | Các cách đã thử | Ngày |
|---|---|---|---|
| R342 | 10.1016/j.jss.2026.113202 | OpenAlex (bản mở trên SSRN, trang không mở được); ScienceDirect (captcha); arXiv theo tiêu đề | 2026-12-10 |
| R355 | 10.1109/dessert65323.2024.11122171 | OpenAlex (closed); Semantic Scholar (không có PDF) | 2026-12-10 |

Sau snowball: 01 có 318 bản ghi; 02 có INCLUDE 4, Unsure 31, EXCLUDE 283; 03 có 35 bài (INCLUDE 8, EXCLUDE 17, Unsure 10).
