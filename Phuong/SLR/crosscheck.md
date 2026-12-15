# Cross-check — Phương SLR

Reviewer được phân công: Tùng (theo vòng crosscheck RBL-1).
Tổng thể: 117 bản ghi ở `02_after_screening_v1.csv`. Mẫu: 24 bản ghi (ceil(20% × 117)), chọn ngẫu nhiên bằng Fisher–Yates với seed `20261215`. Mẫu này chỉ chuẩn bị việc kiểm tra; Tùng chưa đưa ra đánh giá.

| ID | Phương: quyết định / lý do V1 | Tùng: quyết định / lý do | Khớp? / cách xử lý |
|---|---|---|---|
| R010 | EXCLUDE — IC-T (toàn tập kỷ yếu hội nghị / proceedings volume, không phải bài báo đơn lẻ) | Pending | Pending |
| R031 | INCLUDE — Kiểm ở PDF: IC-P; IC-I (2 benchmark tổng hợp mã nguồn mở và 1 benchmark thực tế cho lọc cảnh báo SAST; chưa nêu tên benchmark và công cụ SAST) | Pending | Pending |
| R005 | EXCLUDE — IC-P (iDetector đánh giá lỗ hổng injection trên các dự án khung Java Spring thực tế, không dùng OWASP Benchmark v1.2) | Pending | Pending |
| R055 | EXCLUDE — IC-P (RepoSPD phát hiện bản vá bảo mật cấp kho mã nguồn, không đánh giá SAST trên OWASP Benchmark v1.2) | Pending | Pending |
| R023 | EXCLUDE — IC-P (SemScan đánh giá trên bộ dữ liệu CVE Python và 200 dự án Python, không phải Java / OWASP Benchmark v1.2) | Pending | Pending |
| R082 | EXCLUDE — IC-T (toàn tập kỷ yếu hội nghị / proceedings volume, không phải bài báo đơn lẻ) | Pending | Pending |
| R091 | EXCLUDE — IC-P (nghiên cứu trên C++; không đánh giá Java/OWASP Benchmark v1.2) | Pending | Pending |
| R093 | EXCLUDE — IC-T (luận văn thạc sĩ, không phải bài báo hội nghị/tạp chí) | Pending | Pending |
| R087 | EXCLUDE — IC-T (toàn tập kỷ yếu hội nghị / proceedings volume, không phải bài báo đơn lẻ) | Pending | Pending |
| R056 | EXCLUDE — EC-O (LAMeD sinh chú thích bằng LLM để phát hiện lỗi rò rỉ bộ nhớ với Cooddy/Infer/CodeQL, không đánh giá lỗ hổng bảo mật Java) | Pending | Pending |
| R089 | EXCLUDE — IC-P (Juliet; SpotBugs, FindSecBugs) | Pending | Pending |
| R099 | EXCLUDE — IC-P (OWASP Juice Shop, SonarQube) | Pending | Pending |
| R095 | INCLUDE — Kiểm ở PDF: IC-P; IC-I (24 bộ dữ liệu C/C++, Java, Python; chưa rõ có OWASP Benchmark và công cụ nào) | Pending | Pending |
| R063 | EXCLUDE — IC-P (TerrARA mô hình hóa mối đe dọa bảo mật cho Terraform IaC, không phải mã Java / OWASP Benchmark v1.2) | Pending | Pending |
| R016 | EXCLUDE — IC-T (toàn tập kỷ yếu hội nghị / proceedings volume, không phải bài báo đơn lẻ) | Pending | Pending |
| R021 | EXCLUDE — IC-T (toàn tập kỷ yếu hội nghị / proceedings volume, không phải bài báo đơn lẻ) | Pending | Pending |
| R052 | EXCLUDE — EC-O (SemOpt tối ưu hiệu năng mã nguồn bằng LLM và phân tích dựa trên luật, không phải phát hiện lỗ hổng bảo mật) | Pending | Pending |
| R058 | EXCLUDE — IC-P (ContractGuard kiểm toán hợp đồng ngữ nghĩa của công cụ MCP, không phải Java / OWASP Benchmark v1.2) | Pending | Pending |
| R022 | EXCLUDE — IC-T (toàn tập kỷ yếu hội nghị / proceedings volume, không phải bài báo đơn lẻ) | Pending | Pending |
| R033 | EXCLUDE — IC-P (Semgrep* đánh giá trên bộ dữ liệu mã sản xuất tự tuyển chọn, không dùng OWASP Benchmark v1.2) | Pending | Pending |
| R015 | EXCLUDE — IC-T (toàn tập kỷ yếu hội nghị / proceedings volume, không phải bài báo đơn lẻ) | Pending | Pending |
| R020 | EXCLUDE — IC-T (toàn tập kỷ yếu hội nghị / proceedings volume, không phải bài báo đơn lẻ) | Pending | Pending |
| R048 | EXCLUDE — IC-P (SemantiGuard phát hiện mã độc cho hệ thống tác tử IoT biên-đám mây, không phải Java / OWASP Benchmark v1.2) | Pending | Pending |
| R094 | EXCLUDE — IC-P (đánh giá lỗi dùng sai mật mã, không dùng OWASP Benchmark v1.2) | Pending | Pending |


Reviewer: kiểm tra tiêu đề + abstract theo `team-synthesis/ie_criteria.md`; ghi quyết định và mã loại đầu tiên không đạt. Nếu lệch, ghi lý do thảo luận và quyết định đã thống nhất. Không đánh dấu hoàn tất trước khi Tùng thực hiện.
