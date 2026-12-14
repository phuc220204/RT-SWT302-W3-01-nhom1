# Search log — Nhi — IEEE Xplore + snowballing

**Dự án:** đánh giá SpotBugs + FindSecBugs và Semgrep trên OWASP Benchmark v1.2 (Java) theo precision, recall và F1  
**Nguồn truy vấn chính:** IEEE Xplore  
**Ngày truy vấn ghi trong dữ liệu:** 2026-12-09  
**Ngày tìm kiếm snowball ghi trong dữ liệu:** 2026-12-10  
**Nguồn số liệu:** sheet `V1` và `V2` trong [`final_included.xlsx`](final_included.xlsx).

> Nhật ký này được dựng lại từ metadata và quyết định sàng lọc đã lưu trong workbook. Workbook không lưu tổng số kết quả hiển thị trên giao diện IEEE Xplore, lịch sử phân trang, hay số bản ghi bị loại trùng; các số đó được ghi là **không lưu**, không suy đoán.

## Truy vấn chính — IEEE Xplore — 2026-12-09

### Chuỗi tìm kiếm

```text
("OWASP Benchmark" OR "static application security testing" OR SAST OR "vulnerability detection") AND (SpotBugs OR "Find Security Bugs" OR FindSecBugs OR Semgrep) AND (precision OR recall OR "false positive")
```

| # | Ngày | CSDL | Cách lấy ghi trong workbook | Chuỗi đã chạy | Bộ lọc / trường | Số ghi trong V1 | Ghi chú |
|---:|---|---|---|---|---|---:|---|
| 1 | 2026-12-09 | IEEE Xplore | Truy vấn; phương thức xuất và trường tìm cụ thể không được lưu | Chuỗi đầy đủ ở trên | Không lưu chi tiết bộ lọc giao diện | 179 | Đây là số bản ghi được đưa vào V1, không phải tổng số hit của giao diện. |

### Sàng lọc vòng 1 — tiêu đề và tóm tắt

Trong 179 bản ghi tìm kiếm, 29 được giữ để xem toàn văn và 150 bị loại.

| Quyết định vòng 1 | Số | Mã lý do |
|---|---:|---|
| INCLUDE — chuyển sang vòng toàn văn | 29 | — |
| EXCLUDE | 150 | IC-Y 54; IC-P 36; EC-O 33; IC-I 23; EC-S 3; EC-N 1 |

### Toàn văn — vòng 2

| Kết quả | Số | Ghi chú |
|---|---:|---|
| Bản ghi được sàng lọc ở vòng 2 | 29 | Toàn văn đã tìm được cho 21 bài; 8 bài tạm loại theo EC-A vì chưa lấy được toàn văn. |
| INCLUDE | 2 | R010, R179 |
| EXCLUDE sau khi đọc toàn văn | 19 | IC-P 17; IC-I 2 |
| Chưa lấy được toàn văn | 8 | EC-A; để mở nếu sau này tìm được PDF. |

## Snowballing — seed R010 — 2026-12-10

Seed là R010, DOI `10.1109/llm4code66737.2025.00008`. Workbook ghi truy vấn theo DOI ở hai hướng; không lưu lịch sử giao diện hoặc tổng số hit của từng nền tảng.

| # | Ngày | Hướng | Chuỗi / seed | CSDL ghi trong V1 | Đưa vào V1 | V1 INCLUDE | V1 EXCLUDE |
|---:|---|---|---|---|---:|---:|---:|
| 1 | 2026-12-10 | Lùi — tài liệu tham khảo | `references of 10.1109/llm4code66737.2025.00008` | OpenAlex | 5 | 2 | 3 — IC-P |
| 2 | 2026-12-10 | Tiến — bài trích dẫn | `citations of 10.1109/llm4code66737.2025.00008` | OpenAlex (5); Semantic Scholar; OpenAlex (1) | 6 | 1 | 5 — IC-P 2; IC-T 2; IC-L 1 |
| **Tổng** |  |  |  |  | **11** | **3** | **8** |

### Sàng lọc toàn văn snowball — vòng 2

Ba bài được chuyển sang vòng toàn văn: R235, R236 (lùi) và R239 (tiến). Kết quả: R235 bị loại IC-P; R236 bị loại IC-I; R239 được giữ.

| Quyết định vòng 2 | Số | Chi tiết |
|---|---:|---|
| INCLUDE | 1 | R239 |
| EXCLUDE | 2 | IC-P 1; IC-I 1 |

## Tổng hợp luồng bản ghi

| Giai đoạn | Tìm kiếm chính | Snowball | Tổng |
|---|---:|---:|---:|
| Được ghi vào V1 | 179 | 11 | 190 |
| INCLUDE sau vòng 1 | 29 | 3 | 32 |
| Được ghi vào V2 để xét toàn văn | 29 | 3 | 32 |
| Không có toàn văn (EC-A) | 8 | 0 | 8 |
| INCLUDE cuối vòng 2 | 2 | 1 | 3 |

**Bài INCLUDE cuối:** R010, R179, R239. Cả ba có `near_rq = 3/4` trong V2. Chi tiết PICO và lý do đánh giá nằm ở [`rq-check.md`](rq-check.md) và [`evidence-table_V3.md`](evidence-table_V3.md).

## Kiểm tra tính nhất quán

| Phép kiểm | Kết quả |
|---|---|
| Số ghi nhận dạng nguồn | 179 tìm kiếm + 5 lùi + 6 tiến = 190 bản ghi trong V1. |
| Vòng 1 | 179 − 150 loại = 29 bài tìm kiếm chuyển tiếp; 11 − 8 loại = 3 bài snowball chuyển tiếp; tổng 32. |
| Vòng 2 | 32 bài − 8 bài chưa lấy được toàn văn − 21 bài bị loại sau đọc = 3 bài INCLUDE. |
| Đối chiếu ID cuối | R010 và R179 từ tìm kiếm; R239 từ snowball tiến. Khớp với quyết định trong V2. |
| Bản ghi trùng | Số bị loại trùng không có trong V1/V2; không thể xác nhận số bản ghi duy nhất trước sàng lọc. |

## Metadata và khả năng tái lập

- V1 có 190 dòng dữ liệu: 179 `search`, 5 `snowball-back`, 6 `snowball-fwd`.
- Trong V1, 9 bản ghi thiếu DOI, 1 bản ghi thiếu abstract; không bản ghi nào thiếu năm xuất bản.
- Tất cả 11 bản ghi snowball cùng ghi seed DOI `10.1109/llm4code66737.2025.00008`.
- File không lưu tổng số hit truy vấn trên IEEE Xplore, ngày cập nhật/số phiên bản dữ liệu, cách xuất, số trang đã xem, lý do gộp bản ghi trùng, hay nhật ký kiểm tra lặp lại truy vấn.

## Lưu ý khi dùng số liệu

Các số 179 và 11 là số record đã đưa vào workbook, không phải tổng kết quả của từng cơ sở dữ liệu. Vòng 1 được tính theo `v1_decision`; vòng 2 theo `v2_decision`. Tám trường hợp EC-A được giữ riêng như chưa truy cập được toàn văn, không tính là bài đã đánh giá nội dung toàn văn.
