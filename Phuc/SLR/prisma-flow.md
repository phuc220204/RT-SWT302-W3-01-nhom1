# PRISMA flow — Phúc — Google Scholar

Ngày cập nhật: 2026-12-10. Số liệu khớp `01_all_records.csv`, `02_after_screening_v1.csv`, `03_final_included.csv` và `search-log.md`.

```
NHẬN DIỆN
  Google Scholar (4 chuỗi rút gọn của String A, năm ≥ 2018)   n = 315
    "OWASP Benchmark" "SpotBugs" "precision"                     47
    "static application security testing" "Find Security Bugs" "recall"   34
    "SAST" "FindSecBugs" "F1"                                    34
    "vulnerability detection" "Semgrep" "false positive"        200 (200 đầu / 454)
  Bài trên thẻ RQ (thêm theo DOI)                               n = 19
  Tổng bản ghi                                                  n = 334
        │
        ├── Loại trùng (DOI 28, tiêu đề + tác giả + năm 19)      n = 47
        ▼
SÀNG LỌC VÒNG 1 (tiêu đề + abstract)                            n = 287
        │
        ├── Loại vòng 1                                          n = 255
        │     IC-T 111 · IC-P 93 · IC-I 25 · IC-L 8 · EC-O 7 · EC-N 7 · EC-D 2 · EC-S 2
        ▼
TÌM TOÀN VĂN (INCLUDE 4 + Unsure 28)                            n = 32
        │
        ├── Chưa lấy được toàn văn (đang chờ, chưa gán EC-A)     n = 12
        │     10 bài IEEE/ACM/Springer đóng (đã xin cô) · 2 bài ScienceDirect chờ xác minh captcha
        ▼
ĐÁNH GIÁ TOÀN VĂN (vòng 2)                                      n = 20
        │
        ├── Loại vòng 2                                          n = 14
        │     IC-P 10 · IC-I 2 · IC-T 1 · EC-O 1
        ▼
INCLUDE sau vòng 2 (chưa tính snowball)                         n = 6
```

| Bước | Số | Ghi chú |
|---|---|---|
| Nhận diện | 334 | Scholar 315 + thẻ RQ 19 |
| Sau bỏ trùng | 287 | loại 47 trùng |
| Loại vòng 1 | 255 | theo mã IC/EC ở `02_after_screening_v1.csv` |
| Tìm toàn văn | 32 | INCLUDE 4 + Unsure 28 |
| Chưa có toàn văn | 12 | `v2_decision = Unsure`; danh sách ở `search-log.md` |
| Đánh giá toàn văn | 20 | PDF trong `papers/` |
| Loại vòng 2 | 14 | theo mã IC/EC ở `03_final_included.csv` |
| **INCLUDE** | **6** | R002, R005, R006, R050, R122, R232 |

Snowballing (V3) chưa làm; sẽ thêm nhánh snowball-back / snowball-fwd vào sơ đồ này sau khi chọn seed.
