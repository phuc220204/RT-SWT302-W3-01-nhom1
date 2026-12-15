# Search log — Nhi — IEEE Xplore

**Dự án:** SpotBugs + FindSecBugs và Semgrep trên OWASP Benchmark v1.2 (Java).  
**RQ:** Trên OWASP Benchmark v1.2 (Java), SpotBugs kết hợp Find Security Bugs khác Semgrep (bộ quy tắc `p/java`) thế nào về precision, recall và F1 khi phát hiện lỗ hổng?  
**Ngày trong dữ liệu hiện có:** truy vấn chính 2026-12-09; snowballing 2026-12-10.  
**Nguồn số:** [01_all_records.csv](01_all_records.csv), [02_after_screening_v1.csv](02_after_screening_v1.csv), [03_final_included.csv](03_final_included.csv).

> Lượt đầu trong workbook không lưu đủ bộ lọc giao diện, số hit IEEE hiển thị, tổng số trùng bị loại, hay ba phép kiểm RBL-1. Vì vậy 190 là số record hiện có trong CSV (179 search + 11 snowball), không phải số kết quả xác nhận trên trang IEEE.

## Truy vấn IEEE Xplore

### String A — chuỗi chuẩn cần chạy lại

```text
("OWASP Benchmark" OR "static application security testing" OR SAST OR "vulnerability detection") AND (SpotBugs OR "Find Security Bugs" OR FindSecBugs OR Semgrep) AND (precision OR recall OR "F1" OR "false positive")
```

| Ngày | Trường tìm | Bộ lọc năm | Nguồn báo số | Số hit | Trạng thái |
|---|---|---|---|---:|---|
| 2026-12-09 (lượt đã lưu) | Không lưu | Không lưu | CSV V1 | 179 record search trong file; số giao diện không lưu | Lượt cũ dùng chuỗi thiếu OR "F1"; không tương đương String A |
| Chưa ghi nhận | Advanced Search → Command Search; All Metadata cần xác nhận khi chạy | 2018–2026 cần xác nhận khi chạy | IEEE Xplore | Chưa chạy/ghi nhận | Chạy lại String A rồi cập nhật số và so với dataset |

### Quy trình và kiểm tra cần hoàn tất

1. Chạy String A ở Advanced Search → Command Search, trường All Metadata, năm 2018–2026; ghi nguyên văn ngày và số IEEE hiển thị.
2. Xuất CSV và so số record export với số trên trang. Ghi rõ nếu giao diện giới hạn kết quả hoặc cần chia theo năm.
3. Mở 5 record được chọn ngẫu nhiên; đối chiếu title, year, DOI với trang IEEE.
4. Chạy lại nguyên chuỗi và bộ lọc để so số hit. Chỉ ghi “khớp” khi đã thực hiện.
5. Ghi số bản trùng đã loại từ dữ liệu có thể kiểm tra; nếu lượt đầu không có số thì ghi “không lưu ở lượt đầu”, không suy đoán.
6. Nếu có record mới, thêm vào CSV gốc, deduplicate, rồi sàng lọc cả hai vòng theo protocol.

**Tình trạng phép kiểm RBL-1:** (1) chưa có số hit giao diện để đối chiếu; (2) chưa có danh sách 5 record và ảnh chụp đối chiếu kèm log; (3) chưa có lần chạy lặp. Không được xem là đã hoàn tất chỉ từ workbook hiện tại.

## Sàng lọc và PRISMA

| Giai đoạn | Số | Diễn giải |
|---|---:|---|
| Record đang lưu | 190 | 179 search + 11 snowball |
| Chuyển từ vòng 1 | 32 | 29 search + 3 snowball |
| Đọc toàn văn được | 24 | 21 search + 3 snowball |
| Tạm loại EC-A | 8 | Chưa truy cập được toàn văn |
| INCLUDE cuối vòng 2 | 3 | R010, R179, R239 |
| EXCLUDE sau toàn văn đọc được | 21 | 19 search + 2 snowball |

Vòng 1: 29 search được giữ, 150 search bị loại; 3 snowball được giữ, 8 snowball bị loại. Vòng 2: 21 bài search toàn văn được đọc (2 INCLUDE, 19 EXCLUDE); 3 bài snowball được đọc (1 INCLUDE, 2 EXCLUDE). Số duplicate trước sàng lọc chưa được lưu; tổng 190 là số dòng hiện có sau xử lý của workbook.

## Snowballing — seed R010

Seed: R010, DOI `10.1109/llm4code66737.2025.00008`. Số dưới đây là record được ghi vào bảng sau thu thập, không nhất thiết là toàn bộ hit của nền tảng.

| Seed | Vòng | Hướng | Số ghi nhận | Số đưa vào CSV | INCLUDE cuối |
|---|---:|---|---:|---:|---:|
| R010 | 1 | Lùi — references | 5 | 5 | 0 |
| R010 | 1 | Tiến — cited by | 6 | 6 | 1 |
| **Tổng** |  |  | **11** | **11** | **1** |

R010/R179 từ tìm kiếm chính; R239 từ snowball tiến. Các quyết định/lý do theo từng record nằm trong CSV vòng 1 và 2. Lý do EC-A được ghi ở [03_final_included.csv](03_final_included.csv).

## Tệp và liên kết

- [01_all_records.csv](01_all_records.csv): 190 record, bỏ hai cột quyết định/lý do vòng 1.
- [02_after_screening_v1.csv](02_after_screening_v1.csv): quyết định và lý do vòng 1.
- [03_final_included.csv](03_final_included.csv): kết quả vòng 2.
- [prisma-flow.md](prisma-flow.md): sơ đồ và số liệu luồng.
- [evidence-table.md](evidence-table.md): evidence table và GAP.
- [rq-check.md](rq-check.md): đối chiếu RQ.
- Thư mục [papers/](papers/) dành cho PDF; hiện chưa có đủ 24 PDF trong bản nộp.

