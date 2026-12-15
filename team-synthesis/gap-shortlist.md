# Chốt 4 GAP → đề xuất 1 GAP — Nhóm 1 BL3W

PL: Phúc. Cô review buổi **thứ 3 (15/12/2026)**. **Trạng thái: N = 9, gộp từ 5 người** (cập nhật 15/12/2026). Danh sách 9 bài: `evidence-table-merged.md`.

Quy tắc của cô: gap lấy từ cột Hạn chế; gạch hạn chế đã có paper khác giải quyết; **≥ 3 paper cùng nêu là gap mạnh**. Một gap một loại: GAP-T, GAP-M, GAP-D, GAP-C. Phát biểu theo mẫu "Trong N paper, x paper (tên) cùng nêu …; không paper nào trong bảng giải quyết" — không chứa giải pháp.

**Cách đếm (dùng chung cho cả 4 gap):** đếm số paper còn thiếu, hoặc tự nêu hạn chế đó; paper đã làm được thì không đếm. Mã `R…` là mã của Phúc, `Nhi-R179` là mã của Nhi.

**Gap RQ ban đầu (ghi trước khi đếm):** "Chưa ai so thẳng SpotBugs + FindSecBugs với Semgrep p/java trên OWASP Benchmark v1.2 bằng precision, recall, F1." — Loại: GAP-C.

## 4 GAP

| Mã | Loại | Phát biểu (N = 9) | Paper nêu | Số paper | Mạnh/yếu | Rẻ/đắt | Khớp gap ban đầu |
|---|---|---|---|---|---|---|---|
| G1 | GAP-C | Trong 9 paper, 7 paper không có số dùng được cho cả hai công cụ: R005, R050, Nhi-R179 không có Semgrep; R122, R141, R232 không có SpotBugs + FindSecBugs; R015 có chạy SpotBugs/FindSecBugs nhưng ra 0 do cách ánh xạ. Hai paper còn lại (R006, R010) có số của cả hai nhưng thứ hạng ngược nhau. Không paper nào so riêng cặp này. | R005, R015, R050, R122, R141, R232, Nhi-R179 | 7 | Mạnh | Rẻ | Khớp |
| G2 | GAP-M | Trong 9 paper, không paper nào báo P, R, F1 của cả hai công cụ theo đủ 11 CWE kèm kiểm định: R006 chỉ chia 3 nhóm CWE; R010 chỉ có số tổng; R005 chỉ có TPR, FPR trên biểu đồ; R050 có theo CWE nhưng chỉ FindSecBugs; R141, R232 có theo 11 CWE nhưng chỉ Semgrep; R015, R122 có McNemar nhưng là Semgrep so với phương pháp dùng mô hình học máy; Nhi-R179 chỉ có 3 nhóm mật mã. | R005, R006, R010, R015, R050, R122, R141, R232, Nhi-R179 | 9 | Mạnh | Rẻ | Mở rộng |
| G3 | GAP-T | Trong 9 paper, 6 paper có chạy Semgrep và không paper nào ghi dùng `p/java`: R122 dùng `p/owasp-top-ten`, R232 dùng luật mặc định, R006, R010, R015, R141 không ghi bộ luật. | R006, R010, R015, R122, R141, R232 | 6 | Mạnh | Rẻ | Mở rộng |
| G4 | GAP-D | Trong 9 paper, 5 paper tự nêu OWASP Benchmark là dữ liệu tổng hợp hoặc cố định, có thể không phản ánh mã thật. R006 giải quyết một phần (thêm 165 CVE thật). | R010, R050, R122, R141, Nhi-R179 | 5 | Mạnh | Đắt | Không (đổi P) |

G1–G3 là điều nhóm rút ra khi đối chiếu bảng evidence. G4 là hạn chế do chính các paper nêu.

### Căn cứ trang

Số trang đếm theo file PDF. "—" là paper không được đếm ở gap đó.

| Paper | G1 | G2 | G3 | G4 |
|---|---|---|---|---|
| R005 Lavens 2022 | tr.10 | tr.5 | — | — |
| R006 Li 2023 | — (có cả hai, Hình 3, tr.5) | Hình 5, tr.6 | tr.3 | — (một phần: 165 CVE thật, tr.3) |
| R010 Koterba 2026 | — (có cả hai, Bảng 4, tr.17) | Bảng 4, tr.17 | tr.6 | tr.17–18 |
| R015 Feng 2026 | tr.5–6 | tr.5, Bảng 7 tr.6 | tr.4 | — |
| R050 Ciavatta 2025 | tr.19 | tr.21–31 | — (không chạy Semgrep) | tr.14 |
| R122 Li 2026 | tr.10 | tr.11–12 | tr.10 | tr.15 |
| R141 Munson 2025 | tr.4 | Bảng IV, tr.7 | tr.4 | tr.8 |
| R232 Xiong 2026 | tr.6 | Hình 5, tr.11 | tr.6 | — |
| Nhi-R179 Zhang 2023 | tr.8 | Bảng 9, tr.10 | — (không chạy Semgrep) | tr.13 |

### Đối chiếu mã gap của từng người

| Nhóm | Phúc (N = 8) | Nhi (N = 3) | Phương (N = 3) | Tùng (N = 6) | Khoa (N = 5) |
|---|---|---|---|---|---|
| G1 | G1 | G1 | G1 | G1 | K1 |
| G2 | G2 | G2 | G2 | G2 | K3 |
| G3 | G3 | G3 | G3 | G3 | K2 |
| G4 | G4 | G4 | đưa vào Threats | G4 | K4 |

Bảng GAP của từng người (mục GAP): [Phúc](../Phuc/SLR/evidence-table.md) · [Nhi](../Nhi/SLR/evidence-table.md) · [Phương](../Phuong/SLR/evidence-table.md) · [Tùng](../Tung/SLR/evidence-table.md) · [Khoa](../Khoa/SLR/evidence-table.md). Link của Nhi, Phương, Tùng, Khoa mở được sau khi PR của từng người vào `main`.

## Khả thi (Bước 3) — chấm sơ bộ

| Tiêu chí | G1 + G2 + G3 (gộp) | G4 |
|---|---|---|
| Dữ liệu | ✅ OWASP Benchmark v1.2 công khai, 2.740 ca có nhãn | ⚠️ cần bộ CVE Java có nhãn (Java CVE Benchmark, Vul4J) |
| Công cụ | ✅ SpotBugs, FindSecBugs, Semgrep miễn phí, chạy cục bộ | ⚠️ build từng dự án thật |
| Chi phí API | ✅ 0 đồng | ✅ 0 đồng |
| Thời gian (Tuần 8–9) | ✅ một lượt quét mỗi công cụ | ❌ dựng môi trường nhiều dự án |
| Kiểm định | ✅ McNemar trên 2.740 cặp đúng/sai | ⚠️ cỡ mẫu nhỏ |

## Đề xuất 1 GAP cho buổi review

**G1 (GAP-C), đo theo G2 và cố định cấu hình theo G3.** Lý do: gap mạnh (7/9 paper), khớp gap ban đầu nên không phải đổi RQ (G2 có số đếm cao hơn nhưng là cách đo của cùng phép so sánh này), dữ liệu và công cụ đều sẵn, làm xong trong Tuần 8–9. G4 đưa vào §7 Threats to Validity.

**Vì sao chọn G1**

1. 7/9 paper không có số dùng được cho cả hai công cụ.
2. Hai paper có đủ số lại cho thứ hạng ngược nhau: R006 cho SpotBugs + FindSecBugs cao hơn (F1 82,8% và 79,8%, Hình 3, tr.5), R010 cho Semgrep cao hơn (0,66 và 0,56, Bảng 4, tr.17).
3. Làm được trong thời gian của nhóm: dữ liệu công khai, công cụ miễn phí, chạy trên máy cá nhân.
4. G2 và G3 là cách đo và cấu hình của cùng phép so này nên gộp vào G1. G4 cần lỗ hổng thật có nhãn và phải đổi P.

**Vì sao R006 chưa lấp gap:** R006 so chung 7 công cụ, chỉ in số F1, chia 3 nhóm CWE, không ghi bộ luật Semgrep và không kiểm định cặp này.

**Cách triển khai** (chi tiết chốt ở `proposal.md`)

| Bước | Làm gì | Lý do |
|---|---|---|
| 1 | Cố định phiên bản ba công cụ và bộ luật `p/java` [phiên bản chưa chốt] | 6 paper có chạy Semgrep nhưng không paper nào ghi dùng `p/java` |
| 2 | Chạy thử trên một phần nhỏ, kiểm tay cách ghép cảnh báo về ca [số ca chưa chốt] | R015 ra 0 cho SpotBugs/FindSecBugs do cách ánh xạ (tr.5–6) |
| 3 | Quét cùng 2.740 ca bằng cả hai công cụ, mỗi công cụ một lượt | Cùng dữ liệu, cùng nhãn; công cụ tĩnh cho kết quả cố định |
| 4 | Ghép cảnh báo về ca và CWE theo một quy tắc chung, so với `expectedresults-1.2.csv` | Các paper chấm khác nhau: R122, R232 không cần khớp CWE, R141 bắt khớp CWE |
| 5 | Tính precision, recall, F1 tổng và theo 11 CWE | Điểm tổng che điểm yếu theo CWE |
| 6 | McNemar trên kết quả đúng/sai từng ca, bootstrap 95% CI cho F1, hiệu chỉnh Bonferroni khi xét 11 CWE [ngưỡng chênh lệch chưa chốt] | Hai công cụ chấm trên cùng các ca nên dữ liệu ghép cặp |

**RQ giữ nguyên.** O đo bằng số: precision, recall, F1 tổng và theo 11 CWE; McNemar trên cặp đúng/sai từng ca.

**Lợi ích:** nhóm bảo mật chọn công cụ SAST miễn phí cho dự án Java biết công cụ nào bắt được nhiều lỗ hổng hơn ở loại CWE nào. Nếu McNemar không bác H0, kết luận là chưa đủ bằng chứng công cụ nào hơn trên bộ này (không chứng minh hai công cụ tương đương), có thể chọn theo chi phí cài đặt; nếu bác H0, chọn theo CWE mà dự án quan tâm.

## Câu hỏi cho cô (thứ 3)

1. Chọn G1 làm gap chính, G2 + G3 làm phần mở rộng có được không, hay phải tách mỗi RQ một gap?
2. Sau khi gộp và bỏ trùng, nhóm có 9 paper, dưới mục tiêu 12. Nhóm có cần tìm bổ sung không, và nên mở rộng theo hướng nào?
3. G1–G3 rút ra từ việc đối chiếu bảng, không phải câu hạn chế do paper tự viết. Cách đếm này có được chấp nhận không?
4. Bảng trắng ghi "Contributor GitHub ≤10 → NEXT": nghĩa là gì?
