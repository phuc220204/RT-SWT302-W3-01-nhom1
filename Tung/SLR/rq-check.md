# Kiểm chứng RQ — phần của Tùng

**Nguồn phụ trách** OpenAlex và một lượt snowball từ R163 · **Ngày** 15/12/2026

**RQ SP27-W3-01** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep với bộ quy tắc `p/java` thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

## 1. Bảng đối chiếu paper

Số trang tính từ trang đầu của từng PDF trong `papers/`. Điểm gần RQ tính cả yếu tố khớp một phần. Điểm 4/4 cho biết bài có dữ liệu liên quan đến cả bốn yếu tố. Vẫn cần kiểm tra phiên bản, bộ luật và phạm vi đo.

| Paper | P (OWASP Benchmark v1.2, Java) | I (SpotBugs + FindSecBugs) | C (Semgrep p/java) | O (P, R, F1) | Hạn chế paper nêu | Chi tiết |
|---|---|---|---|---|---|---|
| [R196 Li 2023](papers/Li_2023_Comparison.pdf) | 2.740 ca Java, không ghi phiên bản OWASP (tr.3–4). | SpotBugs 4.7.0 và FindSecBugs 1.12.0 (tr.3). | Semgrep 0.108.0, không nêu bộ luật (tr.3). | Hình 3 chỉ in F1, lần lượt 82,8% và 79,8% (tr.5). | Khả năng khái quát và việc tác giả tự ánh xạ luật sang CWE (tr.10–11). | 4/4 · Gần nhất về cấu hình công cụ. Hình 5 chia ba nhóm CWE (tr.6). |
| [R016 Koterba 2026](papers/Koterba_2026_Leveraging.pdf) | Đủ 2.740 ca v1.2 (tr.5). | Có FindSecBugs, thiếu phiên bản (tr.6–7). | Có Semgrep, thiếu phiên bản và bộ luật (tr.6–7). | Bảng 4, tr.17 ghi P/R/F1 của FindSecBugs là 0,42/0,81/0,56 và Semgrep là 0,55/0,81/0,66. | Tập kiểm thử cố định và chỉ xét Java (tr.17–18). | 4/4 · Có đủ ba số đo tổng. Thứ hạng F1 đảo chiều so với R196. |
| [R041 Feng 2026](papers/Feng_2026_Research.pdf) | Dùng 393 ca kiểm thử trong 2.740 ca OWASP (tr.4). | Có chạy, nhưng cách ánh xạ không ghi nhận cảnh báo (tr.5–6). | Có Semgrep, không nêu bộ luật (tr.4). | Semgrep đạt P 66,43%, R 89,42%, F1 76,23% (Bảng 7, tr.6). | Việc chia tập, chọn ngưỡng và quy cảnh báo về ca có thể thay đổi kết quả (tr.9). | 3/4 · Không dùng số 0 để kết luận FindSecBugs không phát hiện được lỗi. |
| [R051 Li 2026](papers/Li_2026_Collaborative.pdf) | 2.740 ca v1.2, 11 CWE (tr.9). | Không có. | Semgrep 1.177.0 dùng `p/owasp-top-ten` (tr.10). | Semgrep độc lập đạt P 65,7%, R 70,3%, F1 67,9% (Bảng 6, tr.11). | Dữ liệu tổng hợp, chỉ một ngôn ngữ và một công cụ SAST (tr.15). | 3/4 · Kiểm định so với phương pháp kết hợp LLM (tr.12). |
| [R053 Munson 2025](papers/Munson_2025_StaticAnalysis.pdf) | 2.740 ca v1.2 (tr.2). | Không có. | Semgrep không ghi phiên bản hay bộ luật (tr.3). | R 80,49%, F1 74,15%. Bảng III không ghi precision (tr.5). | Phạm vi benchmark hẹp và khả năng LLM đã gặp dữ liệu (tr.7). | 3/4 · Bảng IV có F1 theo 11 CWE cho Semgrep (tr.6). |
| [R163 Xiong 2026](papers/Xiong_2026_Sifting.pdf) | 2.740 ca v1.2 (tr.6). | Không có. | Semgrep 1.145.0 với luật mặc định (tr.6–7). | Trước lọc, Semgrep đạt P 56,3%, R 90,4%, F1 69,4% (Bảng 2, tr.11). | Chỉ cấu hình mạnh nhất được kiểm trên OSS-Fuzz (tr.20). | 3/4 · Hình 5 báo accuracy và FPR theo CWE (tr.11). |

**Kết luận phần của Tùng** Trong sáu bài, chưa có phản chứng cho thấy một nghiên cứu đã thực hiện đúng toàn bộ RQ. R196 gần nhất vì nêu phiên bản cả hai công cụ, nhưng không xác nhận OWASP v1.2 hay `p/java` và chỉ in F1 ở Hình 3. R016 cho đủ ba chỉ số trên v1.2 nhưng thiếu cấu hình để tái lập. Chưa bài nào báo đủ P, R và F1 cho cả hai công cụ theo từng CWE trong 11 CWE kèm kiểm định ghép cặp.

## 2. Ghi chú khả thi

- **Code và dữ liệu có sẵn** — Dùng nhãn chuẩn `expectedresults-1.2.csv` của OWASP Benchmark. Có thể tham khảo [dữ liệu R196](https://sites.google.com/view/java-sast-study/home) và [gói tái lập R163](https://doi.org/10.5281/zenodo.18420284).
- **Cỡ mẫu** — Đề xuất dùng cùng 2.740 ca cho hai công cụ. R041 chỉ báo kết quả trên 393 ca kiểm thử nên cần giữ riêng khi đối chiếu.
- **Chi phí** — Có thể chạy cục bộ bằng công cụ miễn phí. Chi phí chính là thời gian thiết lập môi trường Java và kiểm tra ánh xạ cảnh báo.
- **Khó khăn** — R196 tự ánh xạ CWE, còn R041 không ghi nhận cảnh báo FindSecBugs sau ánh xạ. Cần lưu phiên bản và bộ luật, thống nhất cách ghép ID ca với CWE và xử lý nhiều cảnh báo trên cùng một ca trước khi tính chỉ số.
