# Kiểm chéo — Tùng · OpenAlex

Khoa kiểm độc lập vòng 1. Mở [file 01](01_all_records.csv) và [tiêu chí](../../team-synthesis/ie_criteria.md) trước khi xem file 02. Ghi nhãn và mã IC/EC trước khi đối chiếu.

Mẫu ngẫu nhiên 17/83 dòng (20% làm tròn lên), dùng Python random.Random(20261215).sample theo thứ tự file 01, không tính tiêu đề. Mẫu có cả dòng nhận và loại.

Khoa ghi nhãn ngày 2026-12-15 từ tiêu đề, abstract, năm và nơi công bố trong file 01 (commit e2b874b), xét mã theo thứ tự IC-L → IC-T → IC-E → EC-D → EC-A → EC-S → EC-N → IC-Y → IC-P → IC-I → EC-O, ghi mã đầu tiên không đạt. Chỉ dùng INCLUDE/EXCLUDE. Sau khi ghi xong mới mở file 02 để điền cột lệch.

| ID | Khoa | Căn cứ | Tùng sau khi đối chiếu | Lệch và cách thống nhất |
|---|---|---|---|---|
| R044 | EXCLUDE – IC-T | Bản lưu trên Zenodo, chưa đăng hội nghị hay tạp chí | | Khớp |
| R023 | EXCLUDE – IC-P | Công cụ cho Python (Bandit, Pyre, Pylint), ứng dụng Flask, không phải Java hay OWASP Benchmark | | Khớp |
| R184 | EXCLUDE – IC-P | Phát hiện test smell trên kho Java bằng LLM, không dùng OWASP Benchmark | | Cùng EXCLUDE, khác mã (Tùng ghi EC-O). Theo thứ tự xét mã, IC-P đứng trước EC-O nên Khoa đề xuất IC-P |
| R008 | EXCLUDE – IC-T | Luận văn trên kho NVA, chưa đăng hội nghị hay tạp chí | | Khớp |
| R187 | EXCLUDE – IC-P | Tập con Big-Vul (C/C++), không phải Java hay OWASP Benchmark | | Khớp |
| R189 | EXCLUDE – IC-P | Code smell trên kho java-design-patterns bằng SonarQube, PMD, SpotBugs; không dùng OWASP Benchmark | | Cùng EXCLUDE, khác mã (Tùng ghi EC-O). IC-P đứng trước EC-O nên Khoa đề xuất IC-P |
| R028 | EXCLUDE – IC-P | Luật Semgrep cho ứng dụng Android, benchmark Android | | Khớp |
| R190 | EXCLUDE – IC-P | Ứng dụng PHP | | Khớp |
| R063 | EXCLUDE – IC-T | Luận văn trên kho UTUPub, chưa đăng hội nghị hay tạp chí | | Khớp |
| R065 | EXCLUDE – IC-P | Abstract chỉ nói dự án Java quy mô lớn, không nhắc OWASP Benchmark, SpotBugs, FindSecBugs hay Semgrep | | **Lệch:** Tùng INCLUDE (kiểm ở PDF). Lưu ý: ô abstract của R065 trong file 01 là tóm tắt tiếng Việt do Codex soạn, không phải abstract gốc. Đề xuất: chép abstract gốc vào file 01 rồi xét lại; nếu abstract gốc cũng không nhắc OWASP Benchmark hay hai công cụ thì EXCLUDE IC-P. Hiện R065 đã là EXCLUDE EC-A ở vòng 2 nên PRISMA cuối không đổi |
| R016 | INCLUDE | OWASP Benchmark v1.2, Semgrep, có precision, recall, F1 (Semgrep F1 0,66); tạp chí IST 2026 | | Khớp |
| R192 | EXCLUDE – IC-P | Phần mềm IIoT, CodeQL so với GPT-4o-mini, không dùng OWASP Benchmark | | Cùng EXCLUDE, khác mã (Tùng ghi IC-I). IC-P đứng trước IC-I nên Khoa đề xuất IC-P |
| R024 | INCLUDE | Semgrep trên OWASP Benchmark, recall 88,20%; hội nghị iCAST 2025. Kiểm phiên bản v1.2 ở PDF | | Khớp |
| R034 | INCLUDE | SpotBugs, FindSecBugs trên 7.215 ca, 11 loại lỗ hổng web Java (khớp cấu trúc OWASP Benchmark nhưng abstract không nêu tên); APSEC 2021. Kiểm ở PDF | | Khớp |
| R197 | EXCLUDE – IC-P | 10 dự án C#, không phải Java hay OWASP Benchmark | | Khớp |
| R041 | INCLUDE | 2.740 ca OWASP Benchmark Java, có Semgrep và SpotBugs/FindSecBugs; tạp chí Array 2026 | | Khớp |
| R007 | EXCLUDE – IC-T | Bản lưu trên Zenodo, chưa đăng hội nghị hay tạp chí | | Khớp |

**Kết quả (quyết định INCLUDE/EXCLUDE):** khớp 16/17 bài = 94,1%. Lệch 1 bài: R065.
**Kết quả (cả mã IC/EC):** khớp 13/17 bài = 76,5%. Ba bài cùng EXCLUDE nhưng khác mã: R184, R189, R192. Khác mã không đổi số trong PRISMA, chỉ đổi phân bố mã loại.

## Kiểm chéo trích xuất

Đề nghị PL phân công người khác kiểm 3/6 bài. Đọc PDF và ghi riêng các giá trị trước khi mở Evidence. Nếu số ô lệch vượt 10% số ô kiểm, rà lại toàn bảng.

| Bài | Phạm vi | Người kiểm | Giá trị độc lập | Ô lệch và cách xử lý |
|---|---|---|---|---|
| R196 | Hình 3, tr.5 | | | |
| R016 | Bảng 4, tr.17 | | | |
| R053 | Bảng III, tr.5 | | | |
