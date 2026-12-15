# Bản đồ bằng chứng RQ — Nhóm 1 BL3W — RQ SP27-W3-01

**RQ:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc p/java) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

PL: Phúc. **Trạng thái: 9 bài, gộp từ 5 người.** ✔ = có đúng yếu tố, ◐ = có một phần, — = không có. Căn cứ trang ở `evidence-table-merged.md`.

| Paper | P: OWASP Benchmark v1.2 | I: SpotBugs + FindSecBugs | C: Semgrep p/java | O: P, R, F1 | Gần RQ | Ứng viên phản chứng? | Người kiểm (RBL-2) |
|---|---|---|---|---|---|---|---|
| Phuc-R006 | ✔ | ✔ | ◐ (không ghi bộ luật) | ◐ (chỉ in F1) | 4/4 | Có — gần nhất | Phúc |
| Phuc-R010 | ✔ | ✔ | ◐ | ✔ | 4/4 | Có | |
| Phuc-R005 | ✔ | ✔ | — | ◐ (TPR, FPR) | 3/4 | | |
| Phuc-R015 | ◐ (393 ca) | — (ra 0) | ◐ | ✔ | 3/4 | | |
| Phuc-R050 | ✔ | ✔ | — | ✔ | 3/4 | | |
| Phuc-R122 | ✔ | — | ◐ (p/owasp-top-ten) | ✔ | 3/4 | | |
| Phuc-R141 | ✔ | — | ◐ | ◐ (không precision) | 3/4 | | |
| Phuc-R232 | ✔ | — | ◐ (luật mặc định) | ✔ | 3/4 | | |
| Nhi-R179 | ◐ (975 ca nhóm mật mã) | ✔ | — | ✔ | 3/4 | | |

## Mỗi yếu tố có bài làm nền chưa?

| Yếu tố | Số bài có (✔) | Bài làm nền |
|---|---|---|
| P | 7/9 | R006, R122, R232 |
| I | 5/9 | R006, R050 |
| C | 0/9 đúng `p/java` | R122, R232 (bộ luật khác) |
| O | 6/9 | R122, R232 |

## Phân công kiểm ứng viên phản chứng (RBL-2)

Mỗi người kiểm các bài 4/4 và 3/4 của nguồn mình trong `SLR/rq-check.md`; PL tổng hợp vào `rq-validation.md`.
