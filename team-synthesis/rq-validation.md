# Kiểm chứng RQ — SP27-W3-01

PL: Phúc. Tổng hợp từ `<Ten>/SLR/rq-check.md` của 5 người. **Trạng thái: đã có rq-check của cả 5 người** (Nhi, Phương, Tùng, Khoa ở nhánh PR). Cả 5 cùng kết luận chưa có phản chứng.

## 1. RQ (nguyên văn trên thẻ) + PICO

Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc p/java) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

| P | I | C | O |
|---|---|---|---|
| OWASP Benchmark v1.2, Java, `expectedresults-1.2.csv` | SpotBugs + Find Security Bugs | Semgrep, bộ luật `p/java` | Precision, recall, F1 (tổng và theo CWE) |

## 2. Bằng chứng làm nền

Tóm tắt `rq-evidence-map.md`, N = 9 paper sau khi gộp 5 nguồn và bỏ trùng.

## 3. Phản chứng tổng hợp mọi nguồn

Nhãn tính mới của nhóm: **extension** (nhãn trên thẻ: …), lý do: cùng dữ liệu và cặp công cụ với R006 nhưng cố định `p/java`, bản công cụ mới, đo theo 11 CWE và kiểm định McNemar.

Paper gần nhất: **R006, Li và cộng sự 2023** (giống RQ chốt 4/4 yếu tố ở mức có số).

| Yếu tố | Paper gần nhất (R006) | RQ nhóm | Khác ở đâu, căn cứ |
|---|---|---|---|
| P | OWASP Benchmark, 2.740 ca (tr.3–4) | OWASP Benchmark v1.2 | Giống |
| I | SpotBugs 4.7.0 + FindSecBugs 1.12.0 (tr.3) | Bản hiện tại | G3: bản cũ |
| C | Semgrep 0.108.0, không ghi bộ luật (tr.3) | Semgrep `p/java` | G3: bộ luật |
| O | Chỉ in F1, 3 nhóm CWE, không kiểm định (tr.5–6) | P, R, F1 theo 11 CWE + McNemar | G2 |

So với 2–3 paper mạnh nhất 12 tháng gần đây: [R122 (2026), R232 (2026), R010 (2026) — điền sau khi gộp].

## 4. Khả thi của từng gap đang cân nhắc

### Phần A: RQ kiểm định được không

| Tiêu chí | Gap A: G1 (+ G2, G3) | Chấm |
|---|---|---|
| Metric (O): tên, công thức, công cụ tính | Precision = TP/(TP+FP), recall = TP/(TP+FN), F1; BenchmarkUtils + script | |
| Đối tượng so sánh (C), ghép cặp hay không | Hai công cụ trên cùng 2.740 ca → ghép cặp | |
| H0/H1 (đại lượng, một hay hai phía), kiểm định | H0: tỷ lệ phân loại đúng của hai công cụ bằng nhau trên cùng các ca; H1: khác nhau (hai phía); McNemar | |
| Ngưỡng / chênh lệch đáng quan tâm: Case 1/2/3, nguồn | [cần nguồn: vd. chênh F1 3,0 điểm của R006 (Hình 3, tr.5) — chờ nhóm chốt] | |
| N có / N cần, số mục pilot đã tách | 2.740 / [tính từ ngưỡng]; pilot [số] ca tách riêng | |

### Phần B: đủ nguồn lực không

| Tiêu chí | Gap A | Chấm |
|---|---|---|
| Dữ liệu | Công khai | |
| Công cụ, máy | Miễn phí, chạy trên laptop | |
| Chi phí API | 0 | |
| Thời gian Tuần 8–9 | | |

Đếm: A = Phần A […] ❌ / […] ⚠️, Phần B […] ❌ / […] ⚠️ → An toàn / Rủi ro cao (+ kế hoạch) / Downscope.
Gap chọn: […]. Việc xử lý từng ⚠️ của gap chọn: […]

## 5. Gap mà RQ lấp (kết quả Bước 2)

Gap RQ ban đầu (1 câu, ghi TRƯỚC khi đếm): "Chưa ai so thẳng SpotBugs + FindSecBugs với Semgrep p/java trên OWASP Benchmark v1.2 bằng precision, recall, F1." Loại: GAP-C.

Bảng gap đầy đủ: `gap-shortlist.md`. Gap RQ ban đầu rơi vào: **khớp gap mạnh G1**.

- Gap A (GAP-C): G1. RQ lấp gap A: RQ hiện tại. Khác RQ ban đầu ở: không.
- Lợi ích: xem `gap-shortlist.md`.
- Vì sao gap còn trống: các bài so nhiều công cụ hoặc tập trung LLM, coi SAST chỉ là đối chứng (R010, R050, R122, R141, R232); Nhi-R179 chỉ xét nhóm lỗi dùng sai API mật mã.

## 6. Quyết định

Giữ RQ / đổi I hoặc C (đã báo giảng viên ngày …): [chờ buổi review 15/12].
