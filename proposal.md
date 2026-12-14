# Proposal — SpotBugs + Find Security Bugs so với Semgrep trên OWASP Benchmark

> Version 0.1 (khung, PL Phúc soạn 2026-12-14). Nộp version 1.0 hết ngày 4 Tuần 7. Mọi số và ngưỡng phải có nguồn; chỗ `[…]` là chưa chốt.

## §1 Thông tin

| | |
|---|---|
| Tiêu đề | SpotBugs + Find Security Bugs so với Semgrep (p/java) trên OWASP Benchmark v1.2: precision, recall và F1 theo CWE |
| Nhóm | Nhóm 1, lớp BL3W — Nhi, Phương, Tùng, Khoa, Phúc (PL) |
| Topic | RT-SWT302-W3-01 (thẻ RQ SP27-W3-01) |
| Ngày | […] |
| Version | 1.0 |

## §2 Problem Statement

[≥ 3 paper cụ thể theo tên.] Nháp: Li và cộng sự (R006, FSE 2023) xếp SpotBugs + FindSecBugs trên Semgrep theo F1 (82,8% so với 79,8%), còn Koterba và cộng sự (R010, IST 2026) cho kết quả ngược lại (0,56 so với 0,66). Các nghiên cứu gần đây như Li (R122, 2026), Munson và Gomez (R141, 2025), Xiong và Zhang (R232, 2026) chỉ đo Semgrep làm đối chứng cho LLM, với bộ luật khác nhau. Chưa nghiên cứu nào so thẳng hai công cụ với bộ luật `p/java`, theo từng CWE và có kiểm định.

## §3 Related Work

[Tổng hợp theo pattern: cùng công cụ, cùng metric, cùng dataset — lấy từ `team-synthesis/evidence-table-merged.md`.]

## §4 Research Questions

**RQ:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc p/java) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

- H0: tỷ lệ phân loại đúng của hai công cụ trên cùng 2.740 ca bằng nhau.
- H1: khác nhau (hai phía).

## §5 Experiment Protocol

| Mục | Nội dung |
|---|---|
| Công cụ, phiên bản | SpotBugs […] + FindSecBugs […]; Semgrep […], bộ luật `p/java` |
| Cấu hình | [effort, threshold của SpotBugs; tham số Semgrep — ghi nguyên văn lệnh chạy] |
| Dataset | OWASP Benchmark v1.2, 2.740 ca (1.415 có lỗ hổng, 1.325 an toàn), nhãn `expectedresults-1.2.csv` |
| Tập thử / tập chính thức | Pilot [n] ca tách riêng, không trùng tập chính thức |
| Pipeline | Quét → xuất SARIF/XML → ánh xạ cảnh báo về ca + CWE → so với nhãn → TP/FP/FN/TN |
| Metric + thư viện | Precision, recall, F1 tổng và theo 11 CWE; BenchmarkUtils / script Python […] |
| Gán nhãn và IAA | Nhãn có sẵn từ benchmark; [quy trình kiểm tay mẫu ánh xạ cảnh báo, hai người, Cohen's κ ≥ 0,7] |
| Số lần chạy | 1 (công cụ tĩnh cho kết quả cố định); ghi lại để kiểm |

## §6 Evaluation Plan

- Kiểm định: **McNemar** trên bảng 2×2 đúng/sai từng ca (dữ liệu ghép cặp); bootstrap 95% CI cho F1.
- Điều kiện bác H0: p < 0,05 [và chênh lệch ≥ ngưỡng có nguồn].
- Theo CWE: chạy cho 11 CWE, hiệu chỉnh Bonferroni.
- Effect size: [theo bảng của cô cho McNemar].
- Kết quả âm tính (không bác H0): [diễn giải].
- Nhóm con: 11 CWE định nghĩa trước theo `expectedresults-1.2.csv`.

## §7 Threats to Validity

| Loại | Threat | Mitigation (hành động cụ thể) |
|---|---|---|
| Internal | Cách ánh xạ cảnh báo về ca/CWE làm lệch số (R015, R006) | […] |
| External | Dữ liệu tổng hợp, chưa chắc đúng với mã thật (G4) | […] |
| Construct | […] | […] |
| Conclusion | […] | […] |

## §8 Timeline, phân công, chi phí

| Tuần | Việc | Người |
|---|---|---|
| 7 | Chốt proposal, slide, bảo vệ | Cả nhóm |
| 8 | Pilot, §1–§3 | […] |
| 9 | Chạy đủ, thống kê, §4–§6 | […] |
| 10 | Hoàn thiện, trình bày | […] |

Chi phí API: 0 đồng (không dùng LLM). Contingency: […]
