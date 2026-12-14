# Kiểm chứng RQ — phần của Phúc

**Nguồn phụ trách:** Google Scholar (+ snowball từ R006)   **Lớp bổ sung:** không   **Ngày:** 2026-12-14

**RQ SP27-W3-01:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc p/java) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

Số liệu và số trang lấy từ [`evidence-table.md`](evidence-table.md); "Đạt" nghĩa là paper có yếu tố đó giống RQ.

## 1. Bảng đối chiếu paper (ứng viên từ nguồn của tôi)

| Paper | P (OWASP Benchmark v1.2, Java) | I (SpotBugs + FindSecBugs) | C (Semgrep p/java) | O (P, R, F1) | Hạn chế paper nêu | Chi tiết |
|---|---|---|---|---|---|---|
| R006 Li 2023 | Đạt, 2.740 ca (tr.3–4); không ghi "v1.2" | Đạt, 4.7.0 + 1.12.0 (tr.3) | Một phần: Semgrep 0.108.0, không ghi bộ luật (tr.3) | Đạt; chỉ in F1: 82,8% với 79,8% (Hình 3, tr.5) | Tính khái quát (tr.10); ánh xạ CWE tự làm (tr.11) | 4/4 — gần RQ nhất; 7 công cụ, không bàn riêng cặp này, không kiểm định |
| R010 Koterba 2026 | Đạt, v1.2 (tr.5) | Đạt, không ghi phiên bản (tr.7) | Một phần: không ghi phiên bản, bộ luật (tr.6) | Đạt: F1 0,56 với 0,66 (Bảng 4, tr.17) | Dữ liệu tổng hợp, chỉ Java (tr.17–18) | 4/4 — nhưng số của FindSecBugs có vẻ không đếm theo từng ca; mục tiêu chính là LLM |
| R005 Lavens 2022 | Đạt, v1.2 (tr.3, tr.9) | Đạt, 4.1.4 + 1.10.1 (tr.10) | Không | Một phần: TPR, FPR trên biểu đồ (tr.5) | Không nêu | 3/4 |
| R015 Feng 2026 | Một phần: 393 ca tập test (tr.4) | Không dùng được: ra 0 (tr.5–6) | Một phần: không ghi bộ luật (tr.4) | Đạt cho Semgrep (Bảng 7, tr.6) | Cách đếm "có cảnh báo" đơn giản hoá (tr.9) | 3/4 |
| R050 Ciavatta 2025 | Đạt, 2.740 ca (tr.4) | Đạt, 1.13.0 (tr.19) | Không | Đạt, có theo CWE (tr.19, tr.21–31) | Chỉ Java, dữ liệu tổng hợp (tr.14) | 3/4 — Bảng 12 có chỗ mâu thuẫn TPR/recall |
| R122 Li 2026 | Đạt, v1.2 (tr.9) | Không | Một phần: Semgrep 1.177.0, p/owasp-top-ten (tr.10) | Đạt (Bảng 6, tr.11); có McNemar (tr.12) | Dữ liệu tổng hợp; một công cụ (tr.15) | 3/4 |
| R141 Munson 2025 | Đạt, v1.2 (tr.3) | Không | Một phần: không ghi phiên bản, bộ luật (tr.3–4) | Một phần: recall, FPR, F1, không precision (Bảng III, tr.6) | Một benchmark, có thể không phản ánh lỗ hổng thật (tr.8) | 3/4 |
| R232 Xiong 2026 | Đạt, v1.2 (tr.6) | Không | Một phần: Semgrep 1.145.0, luật mặc định (tr.6) | Đạt (Bảng 2, tr.11) | Mẫu Vul4J nhỏ (tr.20) | 3/4 |

**Kết luận phần của tôi: không có phản chứng.** Paper gần nhất là R006 (giống 4/4 yếu tố ở mức có số), nhưng R006 không làm đúng RQ:

| Yếu tố | R006 | RQ nhóm | Khác ở đâu |
|---|---|---|---|
| P | OWASP Benchmark, 2.740 ca | OWASP Benchmark v1.2 | Giống |
| I | SpotBugs 4.7.0 + FindSecBugs 1.12.0 | SpotBugs + FindSecBugs bản hiện tại | Bản mới hơn (G3) |
| C | Semgrep 0.108.0, không ghi bộ luật | Semgrep, cố định `p/java` | Bộ luật (G3) |
| O | Chỉ in F1; 3 nhóm CWE; không kiểm định | P, R, F1 theo 11 CWE, TP/FP/FN/TN từng ca, McNemar + bootstrap CI | Khía cạnh đo (G2) |

Nhãn tính mới đề xuất: **extension** của R006 (cùng dữ liệu, cùng cặp công cụ, thêm cấu hình cố định, đo theo CWE và kiểm định). R010 cho kết quả ngược với R006 (G1), nên lặp lại có kiểm soát vẫn có giá trị.

## 2. Lớp tìm kiếm bổ sung

Không được phân công lớp bổ sung. Đã snowball lùi + tiến từ R006: 31 bài, INCLUDE 0 (xem `search-log.md`, mục Snowball). Không bài nào trong 31 bài so thẳng hai công cụ trên OWASP Benchmark.

## 3. Ghi chú khả thi từ các paper tôi đọc

- **Code/dữ liệu có sẵn:** OWASP Benchmark v1.2 công khai, có `expectedresults-1.2.csv` và BenchmarkUtils chấm điểm. Trang dữ liệu của R006 (tr.13); repo của R050 ([eltitopera/Experiment-SAST-LLM-Tools](https://github.com/eltitopera/Experiment-SAST-LLM-Tools), tr.37) là code thí nghiệm của bài, cần mở xem có dùng lại được không.
- **Cỡ mẫu họ dùng:** cả 8 bài dùng đủ 2.740 ca (trừ R015 dùng 393 ca test). Chạy một lần là đủ vì công cụ phân tích tĩnh cho kết quả cố định.
- **Chi phí:** 0 đồng — SpotBugs, FindSecBugs, Semgrep miễn phí, không gọi API.
- **Khó khăn họ báo:** cách ánh xạ cảnh báo sang ca/CWE ảnh hưởng mạnh tới số (R015 ra 0, R006 tự ánh xạ CWE tr.11, R010 có vẻ không đếm theo ca). Nhóm cần ghi rõ cách ánh xạ trong §5 Protocol và chấm bằng BenchmarkUtils.
