# Chốt 4 GAP → đề xuất 1 GAP — Nhóm 1 BL3W

PL: Phúc. Cô review buổi **thứ 3 (15/12/2026)**. **Trạng thái: 4 GAP dựng từ 8 bài của Phúc**; mỗi người bổ sung bài của nguồn mình vào cột "Paper nêu" trước buổi review.

Quy tắc của cô: gap lấy từ cột Hạn chế; gạch hạn chế đã có paper khác giải quyết; **≥ 3 paper cùng nêu là gap mạnh**. Một gap một loại: GAP-T, GAP-M, GAP-D, GAP-C. Phát biểu theo mẫu "Trong N paper, x paper (tên) cùng nêu …; không paper nào trong bảng giải quyết" — không chứa giải pháp.

**Gap RQ ban đầu (ghi trước khi đếm):** "Chưa ai so thẳng SpotBugs + FindSecBugs với Semgrep p/java trên OWASP Benchmark v1.2 bằng precision, recall, F1." — Loại: GAP-C.

## 4 GAP

| Mã | Loại | Phát biểu (N = 8, chờ cập nhật N nhóm) | Paper nêu | Số paper | Mạnh/yếu | Rẻ/đắt | Khớp gap ban đầu |
|---|---|---|---|---|---|---|---|
| G1 | GAP-C | Trong 8 paper, chỉ 2 (R006, R010) có số của cả hai công cụ, và kết quả ngược nhau; 6 paper còn lại thiếu một trong hai công cụ. Không paper nào so riêng cặp này. | R005, R015, R050, R122, R141, R232 | 6 | Mạnh | Rẻ | Khớp |
| G2 | GAP-M | Trong 8 paper, không paper nào báo P, R, F1 của cả hai công cụ theo đủ 11 CWE kèm kiểm định: R006 chỉ 3 nhóm CWE, không kiểm định; R050 có theo CWE nhưng chỉ FindSecBugs; R141, R232 có số theo 11 CWE nhưng không có SpotBugs; R122 có McNemar nhưng cho Semgrep với LLM. | R006, R050, R122, R141, R232 | 5 | Mạnh | Rẻ | Mở rộng |
| G3 | GAP-T | Trong 8 paper, không paper nào ghi dùng Semgrep `p/java`; 6 paper dùng bộ luật khác hoặc không ghi bộ luật/phiên bản. | R006, R010, R015, R122, R141, R232 | 6 | Mạnh | Rẻ | Mở rộng |
| G4 | GAP-D | Trong 8 paper, 4 paper tự nêu kết quả chỉ trên dữ liệu tổng hợp, chưa chắc đúng với mã thật. R006 giải quyết một phần (thêm 165 CVE thật). | R010, R050, R122, R141 | 4 | Mạnh | Đắt | Không (đổi P) |

Chi tiết số trang: `Phuc/SLR/evidence-table.md`, mục GAP.

## Khả thi (Bước 3) — chấm sơ bộ

| Tiêu chí | G1 + G2 + G3 (gộp) | G4 |
|---|---|---|
| Dữ liệu | ✅ OWASP Benchmark v1.2 công khai, 2.740 ca có nhãn | ⚠️ cần bộ CVE Java có nhãn (Java CVE Benchmark, Vul4J) |
| Công cụ | ✅ SpotBugs, FindSecBugs, Semgrep miễn phí, chạy cục bộ | ⚠️ build từng dự án thật |
| Chi phí API | ✅ 0 đồng | ✅ 0 đồng |
| Thời gian (Tuần 8–9) | ✅ một lượt quét mỗi công cụ | ❌ dựng môi trường nhiều dự án |
| Kiểm định | ✅ McNemar trên 2.740 cặp đúng/sai | ⚠️ cỡ mẫu nhỏ |

## Đề xuất 1 GAP cho buổi review

**G1 (GAP-C), đo theo G2 và cố định cấu hình theo G3.** Lý do: gap mạnh (6/8 paper), khớp gap ban đầu nên không phải đổi RQ, dữ liệu và công cụ đều sẵn, làm xong trong Tuần 8–9. G4 đưa vào §7 Threats to Validity.

**RQ giữ nguyên.** O đo bằng số: precision, recall, F1 tổng và theo 11 CWE; McNemar trên cặp đúng/sai từng ca.

**Lợi ích:** nhóm bảo mật chọn công cụ SAST miễn phí cho dự án Java biết công cụ nào bắt được nhiều lỗ hổng hơn ở loại CWE nào. Nếu McNemar không bác H0, kết luận là hai công cụ thay thế được cho nhau trên bộ này, nên chọn theo chi phí cài đặt; nếu bác H0, chọn theo CWE mà dự án quan tâm.

## Câu hỏi cho cô (thứ 3)

1. Chọn G1 làm gap chính, G2 + G3 làm phần mở rộng có được không, hay phải tách mỗi RQ một gap?
2. Bảng trắng ghi "Contributor GitHub ≤10 → NEXT": nghĩa là gì?
