# PRISMA flow — Phúc — Google Scholar

Ngày cập nhật: 2026-12-10. Số liệu khớp `01_all_records.csv`, `02_after_screening_v1.csv`, `03_final_included.csv` và `search-log.md`.

```
NHẬN DIỆN QUA TÌM KIẾM                                 NHẬN DIỆN QUA SNOWBALL (seed R006)
  Google Scholar (4 chuỗi, năm ≥ 2018)   n = 315         Lùi (References): lướt 107, thêm   n = 7
    "OWASP Benchmark" "SpotBugs" …          47           Tiến (Cited by): lướt 121, thêm    n = 24
    "static application …" "Find Sec…" …    34           Bài mới vào 01                     n = 31
    "SAST" "FindSecBugs" "F1"               34                 │
    "vulnerability detection" "Semgrep" …  200                 │
  Bài trên thẻ RQ (theo DOI)             n = 19                │
  Tổng bản ghi                           n = 334               │
        │                                                      │
        ├── Loại trùng (DOI 28, tiêu đề 19)  n = 47            │
        ▼                                                      ▼
SÀNG LỌC VÒNG 1                          n = 287        SÀNG LỌC VÒNG 1                     n = 31
        │                                                      │
        ├── Loại vòng 1                  n = 256               ├── Loại vòng 1              n = 27
        │     IC-T 103 · IC-P 103 · IC-I 23                    │     IC-P 16 · IC-T 10 · IC-L 1
        │     IC-L 8 · EC-O 8 · EC-N 7                         │
        │     EC-D 2 · EC-S 2                                  │
        ▼                                                      ▼
TÌM TOÀN VĂN (INCLUDE 4 + Unsure 27)     n = 31         TÌM TOÀN VĂN (Unsure 4)             n = 4
        │                                                      │
        ├── Chưa có toàn văn             n = 8                 ├── Chưa có toàn văn         n = 2
        ▼                                                      ▼
ĐÁNH GIÁ TOÀN VĂN (vòng 2)               n = 23         ĐÁNH GIÁ TOÀN VĂN (vòng 2)          n = 2
        │                                                      │
        ├── Loại vòng 2                  n = 15                ├── Loại vòng 2              n = 2
        │     IC-P 12 · IC-I 1 · IC-T 1 · EC-O 1               │     IC-P 2
        ▼                                                      ▼
INCLUDE                                  n = 8          INCLUDE                             n = 0
                                \                        /
                                 INCLUDE tổng      n = 8
```

| Bước | Tìm kiếm | Snowball | Tổng | Ghi chú |
|---|---|---|---|---|
| Bản ghi vào vòng 1 | 287 | 31 | 318 | số dòng của 01 và 02 |
| Loại vòng 1 | 256 | 27 | 283 | mã IC/EC ở `02_after_screening_v1.csv` |
| Tìm toàn văn | 31 | 4 | 35 | số dòng của 03 |
| Chưa có toàn văn | 8 | 2 | 10 | `v2_decision = Unsure`, chưa gán EC-A; danh sách ở `search-log.md` |
| Đánh giá toàn văn | 23 | 2 | 25 | PDF trong `papers/` |
| Loại vòng 2 | 15 | 2 | 17 | mã IC/EC ở `03_final_included.csv` |
| **INCLUDE** | **8** | **0** | **8** | R002, R005, R006, R010, R015, R050, R122, R232 |
