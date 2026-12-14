# Kiểm chứng RQ — phần của Khoa

**Nguồn phụ trách:** Semantic Scholar (+ snowball từ R211) **Lớp bổ sung:** không **Ngày:** 2026-12-14

**RQ SP27-W3-01:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc p/java) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

Số liệu và số trang lấy từ [`evidence-table.md`](evidence-table.md); "Đạt" nghĩa là paper có yếu tố đó giống RQ.

## 1. Bảng đối chiếu paper (ứng viên từ nguồn của tôi)

| Paper | P (OWASP Benchmark v1.2, Java) | I (SpotBugs + FindSecBugs) | C (Semgrep p/java) | O (P, R, F1) | Hạn chế paper nêu | Chi tiết |
|---|---|---|---|---|---|---|
| R211 Li 2023 (= R006 Phúc) | Đạt, 2.740 ca (tr.4); không ghi "v1.2" | Đạt, 4.7.0 + 1.12.0 (tr.3) | Một phần: Semgrep 0.108.0, không ghi bộ luật (tr.3) | Một phần: chỉ in F1, 82,8% với 79,8% (Hình 3, tr.5) | Tính khái quát (tr.10); ánh xạ CWE tự làm (tr.11) | 4/4 — gần RQ nhất; 7 công cụ, không bàn riêng cặp này, không kiểm định |
| R010 Li 2026 (= R122 Phúc) | Đạt, v1.2 (tr.9) | Không | Một phần: Semgrep 1.177.0, p/owasp-top-ten (tr.10) | Đạt cho Semgrep (Bảng 6, tr.11); có McNemar (tr.12) nhưng giữa Semgrep và Semgrep + LLM | Dữ liệu tổng hợp; một công cụ, một LLM (tr.15) | 3/4 |
| R194 Xiong 2026 (= R232 Phúc) | Đạt, v1.2 (tr.6) | Không | Một phần: Semgrep v1.145.0, luật mặc định (tr.6) | Đạt cho Semgrep (Bảng 2, tr.11) | Mẫu Vul4J nhỏ, LLM không tất định (tr.19–20) | 3/4 |

Bài loại ở V2 nhưng gần RQ (không phải phản chứng vì không đo riêng công cụ): R199 Wagner 2025 có chạy SpotBugs + FindSecBugs trên OWASP Benchmark v1.2 nhưng chỉ để sinh 2.015 cảnh báo cho LLM lọc, không báo P/R/F1 của công cụ (IC-I, tr.2 và Hình 5 tr.4 bản arXiv 2506.16899).

**Kết luận phần của tôi: không có phản chứng.** Paper gần nhất là R211 (giống 4/4 yếu tố ở mức có số), nhưng R211 không làm đúng RQ:

| Yếu tố | R211 | RQ nhóm | Khác ở đâu |
|---|---|---|---|
| P | OWASP Benchmark, 2.740 ca | OWASP Benchmark v1.2 | Giống |
| I | SpotBugs 4.7.0 + FindSecBugs 1.12.0 | SpotBugs + FindSecBugs bản hiện tại | Bản mới hơn (K2 / G3) |
| C | Semgrep 0.108.0, không ghi bộ luật | Semgrep, cố định `p/java` | Bộ luật (K2 / G3) |
| O | Chỉ in F1; tự ánh xạ CWE; không kiểm định | P, R, F1 theo 11 CWE, chấm khớp CWE bằng BenchmarkUtils, McNemar | Khía cạnh đo (K3 / G2) |

Nhãn tính mới đề xuất: **extension** của R211 (cùng dữ liệu, cùng cặp công cụ, thêm cấu hình cố định, đo theo CWE và kiểm định). Khớp với kết luận của Phúc ở `Phuc/SLR/rq-check.md`.

## 2. Lớp tìm kiếm bổ sung

Không được phân công lớp bổ sung. Đã snowball lùi + tiến từ R211: lướt 201 bài, thêm 25 bài vào 01, INCLUDE 0 (xem `search-log.md`, mục 5). 5 bài snowball tạm EC-A vì chưa lấy được toàn văn; trong đó R282 (Koterba 2026, IST) đã được Phúc đọc (R010 của Phúc): có số của cả FindSecBugs và Semgrep nhưng có vẻ không đếm theo từng ca, nên cũng không phải phản chứng.

## 3. Ghi chú khả thi từ các paper tôi đọc

- **Code/dữ liệu có sẵn:** OWASP Benchmark v1.2 công khai, có `expectedresults-1.2.csv` (R010 ghi rõ cả mã băm SHA-256 của file, tr.9). Artifact của R194 trên Zenodo (tr.21) có script quét 4 công cụ SAST, có thể tham khảo cách chạy Semgrep.
- **Cỡ mẫu họ dùng:** cả 3 bài dùng đủ 2.740 ca. Chạy một lần là đủ vì công cụ phân tích tĩnh cho kết quả cố định.
- **Chi phí:** 0 đồng — SpotBugs, FindSecBugs, Semgrep miễn phí, không gọi API.
- **Khó khăn họ báo:** cách chấm ảnh hưởng mạnh tới số. R010 và R194 tính một ca là dương khi có cảnh báo bất kỳ trong file, không cần khớp CWE (R010 tr.10, R194 tr.6); bộ luật p/owasp-top-ten không có luật cho CWE-330, CWE-614 (R010 tr.11). Nhóm cần ghi rõ bộ luật và cách chấm trong §5 Protocol.
