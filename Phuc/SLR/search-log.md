# Search log — Phúc — Google Scholar

## Google Scholar — Phúc — 2026-12-09

- Search string gốc (thẻ RQ): `("OWASP Benchmark" OR "static application security testing" OR SAST OR "vulnerability detection") AND (SpotBugs OR "Find Security Bugs" OR FindSecBugs OR Semgrep) AND (precision OR recall OR "F1" OR "false positive")`
- Công cụ: SWT302 SLR Harvester (extension). Mỗi lượt dưới đây ghi **đúng chuỗi đã gửi**.

| # | Ngày | Nguồn | Cách lấy | Chuỗi đã gửi (nguyên văn) | Số khối | Trường tìm + bộ lọc | Nguồn báo | Lấy về | Lý do chỉnh / ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-09 | Google Scholar | Đọc trang đang xem | `"OWASP Benchmark" "SpotBugs" "precision"` | 3 khối (P·I·O) | Google Scholar mặc định (toàn văn); năm ≥ 2018; 20 kết quả/trang; tối đa 200 kết quả đầu theo relevance | 47 | 47 | Chuỗi rút gọn 1/4 của String A (Scholar không chạy Boolean dài; mỗi khối một từ khóa). 47 kết quả (20–500): giữ nguyên chuỗi, đọc hết.; 3 trang (start 0, 20, 40) |
| 2 | 2026-12-09 | Google Scholar | Đọc trang đang xem | `"static application security testing" "Find Security Bugs" "recall"` | 3 khối (P·I·O) | Google Scholar mặc định (toàn văn); năm ≥ 2018; 20 kết quả/trang; tối đa 200 kết quả đầu theo relevance | 34 | 34 | Chuỗi rút gọn 2/4 của String A. 34 kết quả (20–500): giữ nguyên chuỗi, đọc hết.; 2 trang (start 0, 20) |
| 3 | 2026-12-09 | Google Scholar | Đọc trang đang xem | `"SAST" "FindSecBugs" "F1"` | 3 khối (P·I·O) | Google Scholar mặc định (toàn văn); năm ≥ 2018; 20 kết quả/trang; tối đa 200 kết quả đầu theo relevance | 34 | 34 | Chuỗi rút gọn 3/4 của String A. 34 kết quả (20–500): giữ nguyên chuỗi, đọc hết.; 2 trang (start 0, 20) |
| 4 | 2026-12-09 | Google Scholar | Đọc trang đang xem | `"vulnerability detection" "Semgrep" "false positive"` | 3 khối (P·I·O) | Google Scholar mặc định (toàn văn); năm ≥ 2018; 20 kết quả/trang; tối đa 200 kết quả đầu theo relevance | 454 | 200 | Chuỗi rút gọn 4/4 của String A. 454 kết quả (< 500): giữ nguyên chuỗi, không thêm khối dataset; đọc 200 kết quả đầu theo relevance (giới hạn nhóm chốt cho Scholar).; 10 trang (start 0, 20, 40, 60, 80, 100, 120, 140, 160, 180) |
| 5 | 2026-12-09 | Thẻ RQ | Thêm theo DOI (bài trên thẻ RQ) | `("OWASP Benchmark" OR "static application security testing" OR SAST OR "vulnerability detection") AND (SpotBugs OR "Find Security Bugs" OR FindSecBugs OR Semgrep) AND (precision OR recall OR "F1" OR "false positive")` | 3 khối (P·I·O) | tra metadata theo DOI từng bài | — | 19 | 19 DOI bài nền trên thẻ RQ; metadata tra theo DOI qua Semantic Scholar (16) và doi.org (3); lấy đủ 19/19. |

- Bỏ trùng: trước **334**, sau **287** (trùng DOI: 28; trùng tiêu đề + tác giả + năm: 19). record_id đánh khi gộp, trước bỏ trùng, nên 01 có thể nhảy số.
- Kiểm 1 phút (287 dòng): trống doi 89 (31%), trống abstract 104 (36%), trống year 12 (4%).
- 89 bản ghi **không có DOI**: bỏ trùng bằng tiêu đề chuẩn hóa + năm (+ họ tác giả đầu nếu có).
- Bổ sung DOI và abstract (2026-12-09): DOI theo tiêu đề qua Crossref, chỉ nhận khi tiêu đề chuẩn hóa khớp hoàn toàn; abstract theo DOI qua Semantic Scholar và doi.org, bài không có DOI dò tiêu đề khớp hoàn toàn trên Semantic Scholar (thêm 185 abstract). OpenAlex không dùng được vì đã hết hạn mức miễn phí trong ngày.

### Ba phép kiểm (RBL-1 Bước 3)

| Phép kiểm | Cách làm | Kết quả |
|---|---|---|
| 1. Số bản ghi khớp nguồn | So số bản ghi đọc được với số Scholar báo ở trang 1 | Chuỗi 1: 47/47; chuỗi 2: 34/34; chuỗi 3: 34/34; chuỗi 4: 200/454 (dừng ở giới hạn 200 kết quả đầu). Khớp. |
| 2. Đối chiếu 5 bản ghi ngẫu nhiên | Chọn ngẫu nhiên 5 bản ghi Scholar có DOI, so tiêu đề và năm trong 01 với metadata gốc trên doi.org | R048, R165, R173, R207, R269: 5/5 khớp tiêu đề và năm. |
| 3. Chạy lại cùng chuỗi | So số kết quả Scholar báo ở các trang sau của cùng chuỗi | Chuỗi 1–3 giữ nguyên số (47, 34, 34). Chuỗi 4 báo 454 ở trang 1–8 và 452 ở trang 9–10: Scholar ước lượng lại tổng, lệch 2 kết quả (< 0,5%), không ảnh hưởng 200 kết quả đầu đã đọc. |

### Lọc vòng 1 (tiêu đề + abstract) → 02_after_screening_v1.csv

- Tổng 287 bản ghi: INCLUDE 4, Unsure 28, EXCLUDE 255.
- EXCLUDE theo mã: IC-T 111, IC-P 93, IC-I 25, IC-L 8, EC-O 7, EC-N 7, EC-D 2, EC-S 2.
- Unsure: bản ghi thiếu abstract, hoặc abstract chưa nêu rõ dataset (OWASP Benchmark) hay công cụ (SpotBugs + FindSecBugs, Semgrep); preprint khớp đủ P/I/O cũng để Unsure. Các bản ghi INCLUDE và Unsure sang Bước 5 (lấy toàn văn).
- Bản có tô màu theo quyết định vòng 1 là `02_after_screening_v1.xlsx` (cùng dữ liệu với file .csv).

### Toàn văn (Bước 5) → 03_final_included.csv

32 bản ghi INCLUDE/Unsure ở vòng 1 được tìm toàn văn ngày 2026-12-10. Lấy được 20 bài (PDF trong `papers/`), qua OpenAlex (open access), arXiv, trang nhà xuất bản (ACM, MDPI, TechScience, ZeusPress, Nature, CEUR, IEEE Access), kho NTNU và trang tạp chí. Bài R002 dùng bản preprint arXiv 2506.16899 của chính bài ISI 2025.

Chưa lấy được 12 bài (`DOI | các cách đã thử | ngày`):

| record_id | DOI | Các cách đã thử | Ngày |
|---|---|---|---|
| R007 | 10.1145/3319008.3319011 | OpenAlex OA; Semantic Scholar; arXiv theo tiêu đề; ACM DL (đóng); đã xin cô qua email | 2026-12-10 |
| R008 | 10.1109/icbase70763.2026.11619421 | OpenAlex OA; Semantic Scholar; arXiv; IEEE Xplore (không có quyền truy cập); đã xin cô | 2026-12-10 |
| R010 | 10.1016/j.infsof.2026.108213 | OpenAlex (hybrid OA); ScienceDirect yêu cầu xác minh captcha, chưa tải | 2026-12-10 |
| R015 | 10.1016/j.array.2026.101061 | OpenAlex (gold OA); ScienceDirect yêu cầu xác minh captcha, chưa tải | 2026-12-10 |
| R073 | 10.1007/978-3-030-34339-2_11 | OpenAlex OA; Semantic Scholar; arXiv; Springer (đóng); đã xin cô | 2026-12-10 |
| R096 | 10.1109/icspis68676.2025.11551686 | OpenAlex OA; Semantic Scholar; arXiv; IEEE Xplore (không có quyền truy cập); đã xin cô | 2026-12-10 |
| R141 | 10.1109/llm4code66737.2025.00008 | OpenAlex OA; Semantic Scholar; arXiv; IEEE Xplore (không có quyền truy cập); đã xin cô | 2026-12-10 |
| R191 | (chương sách RAID 2026, chưa có DOI) | Google Books; Semantic Scholar; arXiv (không xác định được bài); đã xin cô | 2026-12-10 |
| R217 | 10.1109/icast68191.2025.11300153 | OpenAlex OA; Semantic Scholar; arXiv; IEEE Xplore (không có quyền truy cập); đã xin cô | 2026-12-10 |
| R267 | 10.1109/icstw72326.2026.00040 | OpenAlex OA; Semantic Scholar; arXiv; IEEE Xplore (không có quyền truy cập); đã xin cô | 2026-12-10 |
| R285 | 10.1007/978-3-032-40374-2_14 | OpenAlex OA; Semantic Scholar; arXiv; Springer (đóng); đã xin cô | 2026-12-10 |
| R295 | 10.1007/978-3-658-51496-9 | OpenAlex OA; Semantic Scholar; arXiv; Springer (đóng); đã xin cô | 2026-12-10 |

Các bài này để `v2_decision = Unsure` trong 03, chưa gán EC-A. Khi có PDF sẽ đọc và cập nhật.

### Lọc vòng 2 (toàn văn)

- 20 bài đã đọc toàn văn: INCLUDE 6, EXCLUDE 14 (IC-P 10, IC-I 2, IC-T 1, EC-O 1). 12 bài chưa có toàn văn để Unsure.
- `near_rq` = số yếu tố khớp trong 4: P (OWASP Benchmark v1.2, Java), I (SpotBugs + FindSecBugs được đánh giá), C (Semgrep được đánh giá), O (có precision/recall/F1 hoặc TPR/FPR). Bài chưa đọc để trống.
- R016 (preprint arXiv, khớp 3/4) bị loại theo IC-T nhưng đưa vào danh sách ứng viên phản chứng.
