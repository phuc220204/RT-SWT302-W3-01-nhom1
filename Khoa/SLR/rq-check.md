# Kiểm chứng RQ — phần của Khoa

**Nguồn phụ trách:** Semantic Scholar (+ snowball từ R211) **Lớp bổ sung:** không **Ngày:** 2026-12-14, cập nhật 2026-12-15 (thêm R008, R282)

**RQ SP27-W3-01:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc p/java) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

Số liệu và số trang lấy từ [`evidence-table.md`](evidence-table.md); "Đạt" nghĩa là paper có yếu tố đó giống RQ.

## 1. Bảng đối chiếu paper (ứng viên từ nguồn của tôi)

| Paper | P (OWASP Benchmark v1.2, Java) | I (SpotBugs + FindSecBugs) | C (Semgrep p/java) | O (P, R, F1) | Hạn chế paper nêu | Chi tiết |
|---|---|---|---|---|---|---|
| R211 Li 2023 (= R006 Phúc) | Đạt, 2.740 ca (tr.4); không ghi "v1.2" | Đạt, 4.7.0 + 1.12.0 (tr.3) | Một phần: Semgrep 0.108.0, không ghi bộ luật (tr.3) | Một phần: chỉ in F1, 82,8% với 79,8% (Hình 3, tr.5) | Tính khái quát (tr.10); ánh xạ CWE tự làm (tr.11) | 4/4 — gần RQ nhất; 7 công cụ, không bàn riêng cặp này, không kiểm định |
| R010 Li 2026 (= R122 Phúc) | Đạt, v1.2 (tr.9) | Không | Một phần: Semgrep 1.177.0, p/owasp-top-ten (tr.10) | Đạt cho Semgrep (Bảng 6, tr.11); có McNemar (tr.12) nhưng giữa Semgrep và Semgrep + LLM | Dữ liệu tổng hợp; một công cụ, một LLM (tr.15) | 3/4 |
| R194 Xiong 2026 (= R232 Phúc) | Đạt, v1.2 (tr.6) | Không | Một phần: Semgrep v1.145.0, luật mặc định (tr.6) | Đạt cho Semgrep (Bảng 2, tr.11) | Mẫu Vul4J nhỏ, LLM không tất định (tr.19–20) | 3/4 |
| R008 Munson 2025 (= R141 Phúc) | Đạt, v1.2, 2.740 ca (tr.3) | Không | Một phần: không ghi phiên bản, bộ luật (tr.3–4) | Một phần: recall, FPR, F1, không in precision (Bảng III, tr.6); F1 theo 11 CWE (Bảng IV, tr.7) | Một benchmark cố định, có thể không phản ánh lỗ hổng thật (tr.8) | 3/4 |
| R282 Koterba 2026 (= R010 Phúc) | Đạt, v1.2 (Bảng 1, tr.5) | Đạt, FindSecBugs, không ghi phiên bản (tr.7) | Một phần: không ghi phiên bản, bộ luật (tr.6) | Đạt: F1 0,56 với 0,66 (Bảng 4, tr.17) | Dataset từ 2016, chỉ Java (tr.18) | 4/4 — nhưng số của FindSecBugs có vẻ không đếm theo từng ca; mục tiêu chính là LLM |

Bài loại ở V2 nhưng gần RQ (không phải phản chứng vì không đo riêng công cụ): R199 Wagner 2025 có chạy SpotBugs + FindSecBugs trên OWASP Benchmark v1.2 nhưng chỉ để sinh 2.015 cảnh báo cho LLM lọc, không báo P/R/F1 của công cụ (IC-I, tr.2 và Hình 5 tr.4 bản arXiv 2506.16899).

**Kết luận phần của tôi: không có phản chứng.** Hai bài có cả hai công cụ là R211 và R282, nhưng cho thứ hạng ngược nhau (R211: SpotBugs + FindSecBugs 82,8% hơn Semgrep 79,8%; R282: Semgrep 0,66 hơn FindSecBugs 0,56). R282 nhắm vào LLM và có vẻ không đếm theo từng ca. Paper gần nhất là R211, nhưng R211 không làm đúng RQ:

| Yếu tố | R211 | RQ nhóm | Khác ở đâu |
|---|---|---|---|
| P | OWASP Benchmark, 2.740 ca | OWASP Benchmark v1.2 | Giống |
| I | SpotBugs 4.7.0 + FindSecBugs 1.12.0 | SpotBugs + FindSecBugs bản hiện tại | Bản mới hơn (K2 / G3) |
| C | Semgrep 0.108.0, không ghi bộ luật | Semgrep, cố định `p/java` | Bộ luật (K2 / G3) |
| O | Chỉ in F1; tự ánh xạ CWE; không kiểm định | P, R, F1 theo 11 CWE, chấm khớp CWE bằng BenchmarkUtils, McNemar | Khía cạnh đo (K3 / G2) |

Nhãn tính mới đề xuất: **extension** của R211 (cùng dữ liệu, cùng cặp công cụ, thêm cấu hình cố định, đo theo CWE và kiểm định). Vì R211 và R282 cho kết quả ngược nhau, lặp lại có kiểm soát vẫn có giá trị. Khớp với kết luận của Phúc ở `Phuc/SLR/rq-check.md`.

## 2. Lớp tìm kiếm bổ sung

Không được phân công lớp bổ sung. Đã snowball lùi + tiến từ R211: lướt 201 bài, thêm 25 bài vào 01, INCLUDE 0 (xem `search-log.md`, mục 5). Ngày 2026-12-15 đọc lại 5 bài từng ghi EC-A bằng PDF nhóm có sẵn: R282 (snowball) và R008 (phễu chính) thành INCLUDE, R271, R277, R283 loại IC-P. Còn R274 tạm EC-A.

## 3. Ghi chú khả thi từ các paper tôi đọc

- **Code/dữ liệu có sẵn:** OWASP Benchmark v1.2 công khai, có `expectedresults-1.2.csv` (R010 ghi rõ cả mã băm SHA-256 của file, tr.9). Artifact của R194 trên Zenodo (tr.21) có script quét 4 công cụ SAST, có thể tham khảo cách chạy Semgrep.
- **Cỡ mẫu họ dùng:** cả 5 bài dùng đủ 2.740 ca. Chạy một lần là đủ vì công cụ phân tích tĩnh cho kết quả cố định.
- **Chi phí:** 0 đồng — SpotBugs, FindSecBugs, Semgrep miễn phí, không gọi API.
- **Khó khăn họ báo:** cách chấm ảnh hưởng mạnh tới số. R010 và R194 tính một ca là dương khi có cảnh báo bất kỳ trong file, không cần khớp CWE (R010 tr.10, R194 tr.6), còn R008 yêu cầu khớp CWE (tr.5); bộ luật p/owasp-top-ten không có luật cho CWE-330, CWE-614 (R010 tr.11). Nhóm cần ghi rõ bộ luật và cách chấm trong §5 Protocol.
