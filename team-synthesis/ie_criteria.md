# Tiêu chí chọn / loại (IC/EC) — RQ SP27-W3-01

> Commit file này **trước** lượt search đầu tiên (RBL-1 Bước 1). Sau đó chỉ sửa qua PR và ghi lý do ở cuối file.

**RQ:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc p/java) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?

| Số | Mã | Quy tắc sàng lọc |
|---|---|---|
| 1 | IC-L | Bài viết bằng tiếng Anh. |
| 2 | IC-T | Bài đã được công bố tại hội nghị hoặc trên tạp chí. Blog, luận văn và bản thảo chưa xuất bản không đạt tiêu chí này. |
| 3 | IC-E | Bài có ít nhất một số liệu kết quả trong bảng hoặc hình. |
| 4 | EC-D | Loại bản ghi trùng với bài đã có trong danh sách. |
| 5 | EC-A | Loại nếu không lấy được toàn văn sau khi đã thử đủ các cách ở bước 5. Ghi lại các cách đã thử vào search-log.md. |
| 6 | EC-S | Loại tài liệu dưới 4 trang, chẳng hạn bản tóm tắt hoặc poster. |
| 7 | EC-N | Loại bài không có thực nghiệm, chẳng hạn bài chỉ nêu định hướng nghiên cứu hoặc hướng dẫn sử dụng công cụ. |
| 8 | IC-Y | Chọn bài công bố từ năm 2018 trở đi, bao gồm năm 2018, để tập trung vào các đánh giá gần đây về công cụ phân tích tĩnh bảo mật cho Java. |
| 9 | IC-P | Chọn bài đánh giá phát hiện lỗ hổng trên mã nguồn Java bằng OWASP Benchmark v1.2 và đối chiếu với nhãn chuẩn của bộ dữ liệu. Nếu bài dùng nhiều bộ dữ liệu, phải tách được kết quả trên OWASP Benchmark v1.2. |
| 10 | IC-I | Chọn bài có đánh giá SpotBugs kết hợp Find Security Bugs hoặc Semgrep cho Java. Ghi lại phiên bản và cấu hình được báo cáo, đặc biệt là bộ quy tắc p/java của Semgrep. Khi dùng kết quả để so sánh trực tiếp, kiểm tra xem hai công cụ có được đánh giá trên cùng tập ca kiểm thử và cùng nhãn chuẩn hay không. |
| 11 | EC-O | Loại bài chỉ nghiên cứu (1) kiểm thử bảo mật động hoặc kiểm thử xâm nhập trên ứng dụng đang chạy, hoặc (2) phân tích lỗi lập trình thông thường, lỗi phong cách hay vấn đề bảo trì mã. Nếu bài kết hợp nhiều nhiệm vụ, giữ qua EC-O khi tách riêng được kết quả phát hiện lỗ hổng bằng phân tích tĩnh trên Java. |

## Lý do chọn IC-Y = 2018

- SpotBugs thay FindBugs từ cuối 2017. Các bài 2018–2019 đánh giá SpotBugs/Find Security Bugs trên OWASP Benchmark là prior work trực tiếp cho khối I.
- Mốc năm gần như không thu hẹp kết quả: OpenAlex (tiêu đề + abstract, String A, ngày 2026-12-09) ra 701 bài từ 2018 và 680 bài từ 2020. Chọn 2020 chỉ bớt khoảng 20 bài nhưng mất nhóm prior work trên.

## Cách ghi khi lọc

- Vòng 1 (tiêu đề + abstract): `v1_decision` = INCLUDE / EXCLUDE / Unsure; `v1_reason` = mã IC/EC đầu tiên không đạt (vd `EC-O`). Phân vân thì để Unsure, không loại.
- Vòng 2 (toàn văn): `v2_decision`, `v2_reason` theo cùng bảng mã; `near_rq` ghi bài gần RQ nhất.

## Lịch sử sửa đổi

| Ngày | Sửa gì | Lý do | Người |
|---|---|---|---|
| 2026-12-09 | Bản đầu | | Nhóm |
