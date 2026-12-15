# PRISMA — Tùng · OpenAlex

SP27-W3-01 · Cập nhật ngày 15/12/2026.

- String A có 57 kết quả. Nạp thêm 19 DOI nền. Loại một cặp trùng tiêu đề và một DOI đã có, còn 74 bản ghi chính.
- Snowball từ R163 rà 41 tiêu đề lùi và 18 tiêu đề tiến. Chọn 10 ứng viên, một trùng, thêm 9 vào file 01.
- File 01 và 02 giữ toàn bộ bản ghi sau bỏ trùng. File 03 ghi quyết định vòng 2 cho cả 14 bài. Chỉ đếm INCLUDE vào Evidence.

| Luồng | Sau bỏ trùng | Loại V1 | Qua V1 | Loại V2 | Trong đó EC-A | INCLUDE |
|---|---|---|---|---|---|---|
| Chính | 74 | 61 | 13 | 8 | 3 | 5 |
| Snowball | 9 | 8 | 1 | 0 | 0 | 1 |
| Tổng | 83 | 69 | 14 | 8 | 3 | 6 |

Đã đọc hoặc kiểm tra lại 11 PDF. Trong 8 bài bị loại, 5 bài không đạt sau khi đọc PDF và 3 bài bị loại theo EC-A vì chưa lấy được toàn văn. Sẽ xét lại khi có PDF. [Chi tiết lượt tìm và truy cập](search-log.md).

| Mã | Quyết định V2 | Căn cứ |
|---|---|---|
| R033 | EXCLUDE | EC-N — §4.3, tr.5 tổng hợp số liệu đã công bố, không có thử nghiệm độc lập. |
| R016 | INCLUDE | Bảng 4, tr.17 · P/R/F1 của Semgrep 0,55/0,81/0,66, FindSecBugs 0,42/0,81/0,56. |
| R029 | EXCLUDE | IC-P — CryptoAPI-Bench và ApacheCryptoAPI-Bench. |
| R034 | EXCLUDE | IC-P — 7.215 ca Juliet, Bảng II. |
| R051 | INCLUDE | Bảng 6, tr.11 · Semgrep P 65,7%, R 70,3%, F1 67,9%, FPR 39,2%. |
| R065 | EXCLUDE | EC-A (chưa lấy được toàn văn; các cách đã thử xem search-log mục 4; có PDF sẽ xét lại) |
| R011 | EXCLUDE | EC-A (chưa lấy được toàn văn; các cách đã thử xem search-log mục 4; có PDF sẽ xét lại) |
| R024 | EXCLUDE | EC-A (chưa lấy được toàn văn; các cách đã thử xem search-log mục 4; có PDF sẽ xét lại) |
| R013 | EXCLUDE | IC-L — Nội dung chính bằng tiếng Ukraina, tr.4. |
| R041 | INCLUDE | Bảng 7, tr.6 · Semgrep P 66,43%, R 89,42%, F1 76,23%. Quy tắc ánh xạ không ghi nhận cảnh báo SpotBugs/FindSecBugs. |
| R053 | INCLUDE | Bảng III, tr.5 của PDF 8 trang · Semgrep R 80,49%, FPR 39,09%, F1 74,15%. Precision N/A. |
| R071 | EXCLUDE | IC-P — CWE-Bench-Java ở §4. |
| R163 | INCLUDE | Bảng 2, tr.11 · Semgrep P 56,3%, R 90,4%, F1 69,4%, FPR 74,8%. |
| R196 | INCLUDE | Hình 3, tr.5 · F1 trên OWASP của SpotBugs + FindSecBugs 82,8%, Semgrep 79,8%. Hình không ghi riêng P và R. |
