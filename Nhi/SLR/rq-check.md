# Kiểm chứng RQ — phần của Nhi

**Nguồn phụ trách:** IEEE Xplore và snowball lùi/tiến từ seed R010.  
**Dữ liệu:** [01_all_records.csv](01_all_records.csv), [02_after_screening_v1.csv](02_after_screening_v1.csv), [03_final_included.csv](03_final_included.csv), [evidence-table.md](evidence-table.md).  
**RQ SP27-W3-01:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc `p/java`) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

> “Đạt” nghĩa là bài có bằng chứng trực tiếp cho thành phần. “Một phần” nghĩa là dataset/phạm vi hoặc cấu hình chưa khớp hoàn toàn.

## Đối chiếu ba bài INCLUDE

| Paper | P — benchmark | I — công cụ | C — đối chứng | O — số đo | Gần RQ |
|---|---|---|---|---|---|
| R239 | OWASP Benchmark Java, 2.740 ca (tr.4) | SpotBugs + FindSecBugs 1.13.0 (tr.19) | Không có Semgrep | P/R/F1 và kết quả theo CWE; Bảng 12 tr.19 có TPR 0,97, recall 0,85 | 3/4 |
| R010 | OWASP Benchmark v1.2 Java, 2.740 ca (tr.3) | Không có SpotBugs + FindSecBugs | Semgrep, phiên bản/bộ luật không nêu (tr.3–4) | TPR/FPR/F1 (Bảng III, tr.6) | 3/4 |
| R179 | OWASP Benchmark v1.2, tập con 975 ca/3 nhóm crypto (tr.8) | FindSecBugs 1.10.1 (tr.6, 8) | Không có Semgrep | P/R/F1 (Bảng 9, tr.10) | 3/4 |

**Kết luận:** Không bài nào so trực tiếp hai nhóm công cụ trên cùng benchmark, phiên bản và bộ luật `p/java`. R239 là bằng chứng cho nhánh SpotBugs + FindSecBugs; R010 là baseline Semgrep; R179 bổ sung bằng chứng crypto. Chỉ số giữa các bài không phải head-to-head vì thiết kế, phạm vi và cách tính khác nhau.

## Snowballing

| Bước | Số lượng |
|---|---:|
| Lùi references từ R010 | 5 |
| Tiến cited-by từ R010 | 6 |
| Qua vòng 1 | 3 |
| INCLUDE cuối | 1 (R239) |

Snowballing thêm một bài INCLUDE nhưng chưa tìm thấy nghiên cứu so trực tiếp cặp công cụ theo RQ.

## Khả thi và bước tiếp theo

- Chốt đúng bản OWASP Benchmark v1.2 và quy tắc ánh xạ một cảnh báo về từng test case/CWE.
- Ghi phiên bản SpotBugs, FindSecBugs, Semgrep và cố định Semgrep `p/java`.
- Chạy cả hai nhóm công cụ trên cùng dataset; báo cáo TP/FP/FN/TN, precision, recall và F1 tổng thể, sau đó theo 11 CWE.
- Kiểm tra chênh lệch theo cặp và báo khoảng tin cậy/kiểm định phù hợp với thiết kế.
- Mâu thuẫn TPR/recall của R239 cần rà trước khi dùng số. Đây là kế hoạch, chưa phải kết quả nghiên cứu.

Chi tiết trích số, mã nguồn, hạn chế do paper nêu và GAP nằm trong [evidence-table.md](evidence-table.md). Quy trình tìm kiếm và trạng thái kiểm tra nằm trong [search-log.md](search-log.md).
