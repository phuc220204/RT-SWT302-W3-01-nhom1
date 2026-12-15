# PRISMA Flow — Nhi

**Phạm vi:** IEEE Xplore và snowballing từ seed R010. Số đếm theo các CSV V1/V2 đã lưu; số duplicate trước screening và số hit hiển thị trên IEEE không có trong workbook.

![Sơ đồ PRISMA — Nhi](prisma-flow.png)

## Luồng sàng lọc

| Bước | Số lượng | Chi tiết |
|---|---:|---|
| Record hiện có sau thu thập | 190 | 179 search + 11 snowball |
| Qua vòng 1 | 32 | 29 search + 3 snowball |
| Loại vòng 1 | 158 | 150 search + 8 snowball |
| Toàn văn có sẵn/được đọc | 24 | 21 search + 3 snowball |
| Tạm loại EC-A | 8 | Chưa lấy được toàn văn |
| Loại sau đọc toàn văn | 21 | 19 search + 2 snowball |
| INCLUDE cuối | 3 | R010, R179, R239 |

### Phễu chính — IEEE Xplore

| Bước | Số | Chi tiết |
|---|---:|---|
| Record search trong CSV | 179 | Không phải số hit giao diện đã xác nhận |
| Qua vòng 1 | 29 | 150 bị loại |
| Có toàn văn | 21 | 8 EC-A |
| Vòng 2 INCLUDE | 2 | R010, R179 |
| Vòng 2 EXCLUDE | 19 | IC-P 17; IC-I 2 |

### Snowball — seed R010

| Bước | Số | Chi tiết |
|---|---:|---|
| Lùi — references | 5 | Record được ghi vào CSV |
| Tiến — cited by | 6 | Record được ghi vào CSV |
| Tổng | 11 | Không tính là tổng hit của nền tảng |
| Qua vòng 1 | 3 | 8 bị loại: IC-P 5; IC-T 2; IC-L 1 |
| Vòng 2 INCLUDE | 1 | R239 |
| Vòng 2 EXCLUDE | 2 | IC-P 1; IC-I 1 |

**Final included: 3 bài** = IEEE Xplore 2 (R010, R179) + snowball 1 (R239).

**Khử trùng lặp:** số record trùng bị loại không được lưu; 190 là số dòng hiện có trong CSV, không phải số trước deduplication đã kiểm toán. Không suy ra số duplicate.

**Ghi chú hoàn tất:** 24 PDF phải được đặt trong [papers/](papers/) để hỗ trợ kiểm tra trang trích. Bản PR hiện chưa chứa đủ các PDF; luồng record không đồng nghĩa với việc PDF đã được nộp.

