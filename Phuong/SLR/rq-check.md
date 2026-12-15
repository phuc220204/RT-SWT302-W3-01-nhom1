# Kiểm chứng RQ — phần của Phương

**Nguồn phụ trách:** ACM Digital Library (+ snowball từ R001)   **Lớp bổ sung:** không   **Ngày:** 2026-12-15

**RQ SP27-W3-01:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc `p/java`) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

Số liệu và số trang trích trực tiếp từ [`evidence-table.md`](evidence-table.md) và các file PDF lưu trong `Phuong/SLR/papers/`; "Đạt" nghĩa là paper có yếu tố đó giống RQ.

## 1. Bảng đối chiếu paper (ứng viên từ nguồn của tôi)

| Paper | P (OWASP Benchmark v1.2, Java) | I (SpotBugs + FindSecBugs) | C (Semgrep `p/java`) | O (P, R, F1) | Hạn chế paper nêu | Chi tiết |
|---|---|---|---|---|---|---|
| R001 Li 2023 (= R006 Phúc) | Đạt, v1.2, 2.740 ca (tr.3; Bảng 2, tr.4) | Đạt, SpotBugs 4.7.0 + FindSecBugs 1.12.0 (Bảng 1, tr.3) | Một phần: Semgrep 0.108.0, không ghi dùng bộ luật `p/java` (Bảng 1, tr.3) | Đạt một phần: có đo P, R, F1 (tr.4) nhưng Hình 3 (tr.4) chỉ in số F1: 82,8% với 79,8% (mục 3.1.2, tr.5); không in số P/R cụ thể | Tính khái quát (tr.10); chọn lọc công cụ có tài liệu luật rõ (tr.10); ánh xạ luật SpotBugs sang CWE tự làm có thể chủ quan (tr.10–11); dữ liệu tổng hợp đơn giản hơn mã thật (tr.2, tr.5, tr.8) | 4/4 — gần RQ nhất; đánh giá 7 công cụ, chỉ tách 3 nhóm CWE lớn (Hình 5, tr.6), không bàn riêng cặp này và không có kiểm định thống kê |
| R003 Lavens 2022 (= R005 Phúc) | Đạt, v1.2, 2.740 ca (tr.3; Bảng 2, tr.9) | Đạt, SpotBugs 4.1.4 + FindSecBugs 1.10.1 (Bảng 3, tr.10) | Không (không có Semgrep trong 24 scanner, Bảng 3 tr.10) | Một phần: chỉ có TPR (recall), FPR và điểm `TPR − FPR` dạng biểu đồ (tr.3; Hình 1–2, tr.5); không có precision, F1 | Không có mục Hạn chế riêng (tr.6 chỉ nhận xét chung về điểm yếu của các scanner) | 3/4 — cho biết vị trí SpotBugs + FindSecBugs trong 24 scanner web, không so với Semgrep |
| R027 Xiong 2026 (= R232 Phúc) | Đạt, v1.2, 2.740 ca (Bảng 1, tr.6) | Không (4 SAST gồm Semgrep, CodeQL, SonarQube, Joern, tr.6) | Một phần: Semgrep 1.145.0 dùng bộ luật mặc định (tr.6–7), khác `p/java` | Đạt cho Semgrep: Accuracy 58,9%, P 56,3%, R 90,4%, F1 69,4%, FPR 74,8% (Bảng 2, tr.11); Hình 5 (tr.11) báo Accuracy và FPR theo 11 CWE | LLM không tất định dù temperature = 0 (tr.19); mẫu Vul4J và OSS-Fuzz nhỏ (50 cảnh báo, tr.20) | 3/4 — có số liệu đầy đủ cho Semgrep trên OWASP Benchmark v1.2 trước bước lọc bằng LLM agent, không có SpotBugs + FindSecBugs |

*Bài bị loại ở vòng toàn văn (V2) nhưng gần RQ (không phải phản chứng vì không tách riêng kết quả công cụ/bộ dữ liệu):*
- **R031** (Bennin 2026, `Bennin_2026_Multi-agent-Workflows.pdf`): chạy Semgrep 1.141.0 (`security-audit`, `secrets`) cùng CodeQL 2.23.8 trên OWASP Benchmark Java nhưng gộp chung cảnh báo hai công cụ thành một `SAST Baseline` duy nhất (tr.37–38 [tr.4–5 PDF], loại `IC-I`).
- **R095** (Altiero 2026, `Altiero_2026_CWE-aware-Fusion.pdf`): có OWASP Benchmark Java (2.657 mẫu) và Semgrep (nhiều bộ luật, không có SpotBugs) nhưng gộp chung với 4 bộ Java khác, không tách được kết quả riêng trên OWASP Benchmark (Bảng 5 tr.19; mục 6 tr.24–26, loại `IC-P`).

**Kết luận phần của tôi: không có phản chứng.** Paper gần nhất là **R001 (Li và cộng sự, 2023)** (khớp 4/4 yếu tố ở mức có số liệu F1 của cả hai họ công cụ), nên không thể phát biểu "chưa từng có bài nào so hai công cụ". Tuy nhiên R001 chưa trả lời đúng RQ của nhóm:

| Yếu tố | Paper gần nhất (R001 — Li 2023) | RQ nhóm (SP27-W3-01) | Khác ở đâu (liên kết GAP) |
|---|---|---|---|
| P | OWASP Benchmark v1.2, Java, 2.740 ca (tr.3–4) | OWASP Benchmark v1.2, Java, 2.740 ca | Giống |
| I | SpotBugs 4.7.0 + FindSecBugs 1.12.0 (Bảng 1, tr.3) | SpotBugs + FindSecBugs phiên bản hiện tại | Bản cũ hơn (G3) |
| C | Semgrep 0.108.0, không ghi bộ luật (Bảng 1, tr.3) | Semgrep phiên bản mới, cố định bộ luật `p/java` | Thiếu tên bộ luật `p/java` và bản cũ (G3) |
| O | Chỉ in số F1 (82,8% vs 79,8%, Hình 3 tr.4), chia 3 nhóm CWE lớn (Hình 5 tr.6), không kiểm định | Đủ P, R, F1 tổng và theo đủ 11 CWE, đếm TP/FP/FN/TN từng ca, kiểm định McNemar + bootstrap 95% CI | Khía cạnh đo và kiểm định thống kê (G2) |

Nhãn tính mới đề xuất: **`extension`** của R001 (cùng bộ dữ liệu OWASP Benchmark v1.2 và cặp công cụ, nhưng cố định rõ cấu hình `p/java` cùng phiên bản mới, báo đầy đủ P/R/F1 theo đủ 11 CWE và kiểm định ghép cặp McNemar). Khớp với kết luận của Phúc ở `Phuc/SLR/rq-check.md` và `team-synthesis/rq-validation.md`.

## 2. Lớp tìm kiếm bổ sung

Không được phân công lớp tìm kiếm bổ sung. Đã thực hiện:
- Chạy chính thức **String A** trên ACM Digital Library (`AllField`, 2018–2026) thu 147 bản ghi sau khi kiểm chứng trên `Title / Abstract / Keywords` chỉ ra 0 bài (3 khối) và 4 bài (2 khối); bổ sung 59 bản ghi mới so với lượt 4 chuỗi cũ (`R125` YASA qua V1 nhưng bị loại ở V2 theo `IC-P` do dùng xAST và loại trừ Semgrep, tr.7–8).
- Snowball 1 lượt (lùi + tiến) từ seed **R001**: 31 bản ghi, loại 2 bản ghi trùng với tập tìm chính (gồm 1 trùng cũ và `R098`) còn 29 bản ghi mới; 0 bài INCLUDE cuối (`R095` loại `IC-P`, `R107` tạm `EC-A`). Không có bài nào trong tập mở rộng hay snowball tạo ra phản chứng cho RQ.

## 3. Ghi chú khả thi từ các paper tôi đọc

- **Code và dữ liệu có sẵn:** OWASP Benchmark v1.2 công khai kèm nhãn chuẩn `expectedresults-1.2.csv` và bộ công cụ chấm `BenchmarkUtils`. Có thể tham khảo thêm [trang dữ liệu R001](https://sites.google.com/view/java-sast-study/home) (tr.11, tr.13) và [gói tái lập Zenodo của R027](https://doi.org/10.5281/zenodo.18420284) (tr.21, có sẵn script chạy Semgrep).
- **Cỡ mẫu họ dùng:** Cả 3 bài INCLUDE (`R001, R003, R027`) đều chạy trên đủ 2.740 ca (1.415 có lỗ hổng, 1.325 an toàn). Công cụ phân tích tĩnh cho kết quả tất định nên chỉ cần chạy một lượt cho mỗi cấu hình.
- **Chi phí:** 0 đồng — SpotBugs, Find Security Bugs và Semgrep đều miễn phí, chạy cục bộ trên máy cá nhân, không phát sinh chi phí API.
- **Khó khăn họ báo:** Cách ánh xạ cảnh báo sang CWE và đơn vị chấm (theo file hay theo từng cảnh báo) làm thay đổi mạnh chỉ số (R001 phải tự ánh xạ luật SpotBugs sang CWE, tr.10–11; R027 coi một file là dương nếu có cảnh báo bất kỳ thuộc khung benchmark, tr.6; bài loại V2 R031 cũng chỉ ra chênh lệch lớn giữa chấm cấp file của scorecard và chấm từng cảnh báo, tr.37). Nhóm cần cố định phiên bản công cụ, bộ luật `p/java`, và chuẩn hóa quy tắc chấm theo từng ca khớp CWE bằng `BenchmarkUtils` trong mục Protocol.
