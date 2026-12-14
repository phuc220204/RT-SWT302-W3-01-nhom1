# Paper trọng tâm — Phúc — RQ SP27-W3-01

**R006.** Li, K., Chen, S., Fan, L., Feng, R., Liu, H., Liu, C., Liu, Y., Chen, Y. (2023). *Comparison and Evaluation on Static Application Security Testing (SAST) Tools for Java*. ESEC/FSE 2023, tr. 921–933. DOI [10.1145/3611643.3616262](https://doi.org/10.1145/3611643.3616262). PDF: [Li_2023_Comparison.pdf](papers/Li_2023_Comparison.pdf).

> **RQ:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc p/java) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

Số trang dưới đây đếm theo file PDF (trang 1 là trang đầu của file).

## Vì sao chọn R006

Trong 8 bài INCLUDE, chỉ R006 và R010 có `near_rq` 4/4, tức là có số liệu của cả hai công cụ trên OWASP Benchmark. Chọn R006 vì:

| | R006 (chọn) | R010 (không chọn) |
|---|---|---|
| Mục đích bài | So sánh các công cụ SAST cho Java, đúng chủ đề RQ | So sánh LLM với SAST; trong nhóm SAST chỉ phân tích Semgrep (tr.7) |
| Phiên bản công cụ | SpotBugs 4.7.0 + FindSecBugs 1.12.0, Semgrep 0.108.0 (tr.3) | Không ghi |
| Số liệu hai công cụ | F1 82,8% và 79,8% (Hình 3, tr.5) | F1 0,56 và 0,66 (Bảng 4, tr.17). Số của FindSecBugs không hợp lý: P 0,42, R 0,81 suy ra khoảng 1.583 cảnh báo sai, trong khi chỉ có 1.325 ca an toàn |
| Dùng làm seed snowball | Khoảng 100 bài trích dẫn | Mới 4 bài trích dẫn |

## Đối chiếu với RQ (PICO)

| | RQ của nhóm | R006 | Đạt |
|---|---|---|---|
| P | OWASP Benchmark v1.2, Java | OWASP Benchmark, 2.740 ca: 1.415 có lỗ hổng, 1.325 an toàn (tr.3–4). Bài không ghi "v1.2" | Đạt |
| I | SpotBugs + FindSecBugs | SpotBugs 4.7.0 + FindSecBugs 1.12.0, bài viết tắt là SBwFSB (tr.3) | Đạt |
| C | Semgrep, p/java | Semgrep 0.108.0 (tr.3). Bài không ghi bộ luật | Đạt |
| O | Precision, recall, F1 | Có tính cả ba (tr.4). Hình 3 (tr.5) chỉ in số F1 | Đạt |

## Kết quả chính

| F1 | SpotBugs + FindSecBugs | Semgrep | Công cụ cao hơn |
|---|---|---|---|
| **Toàn bộ 2.740 ca** (Hình 3, tr.5) | **82,8%** | **79,8%** | SpotBugs + FindSecBugs, hơn 3,0 điểm |
| CWE-664, quản lý tài nguyên, 394 ca (Hình 5a, tr.6) | 75,4% | 72,9% | SpotBugs + FindSecBugs |
| CWE-693, cơ chế bảo vệ, 1.042 ca (Hình 5b, tr.6) | 90,3% | 96,0% | Semgrep |
| CWE-707, xử lý dữ liệu đầu vào, 1.304 ca (Hình 5c, tr.6) | 70,6% | 67,6% | SpotBugs + FindSecBugs |

Nhìn chung SpotBugs + FindSecBugs nhỉnh hơn, nhưng thứ hạng đổi theo loại lỗ hổng. Bài không kiểm định xem chênh lệch này có ý nghĩa thống kê hay không.

## Lưu ý khi trích số

- Precision và recall của hai công cụ không in trong bài. Đo theo cột của Hình 3: precision khoảng 72% và 71%, recall khoảng 97% và 91% (SpotBugs + FindSecBugs và Semgrep). Khi dùng phải ghi "xấp xỉ, đọc từ Hình 3".
- Bài không nói rõ cách đếm cảnh báo đúng, sai. Ví dụ Insider có P 9,8%, R 23,9% (tr.5), suy ra khoảng 3.100 cảnh báo sai, vượt 1.325 ca an toàn. Vì vậy không suy ngược TP, FP từ các số này.

## RQ của nhóm làm thêm gì so với R006

1. Cố định bộ quy tắc Semgrep `p/java` và dùng phiên bản công cụ mới hơn.
2. So trực tiếp hai công cụ. Trong R006, đây chỉ là 2 trong 7 công cụ và bài không bàn riêng cặp này.
3. Đếm theo từng ca, công bố TP, FP, FN, TN cùng precision, recall, F1.
4. Báo kết quả theo 11 loại CWE, thay vì 3 nhóm lớn.
5. Kiểm định McNemar và khoảng tin cậy 95% (bootstrap) cho F1.
