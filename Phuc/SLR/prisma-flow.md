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
VÒNG 1: tiêu đề + abstract               n = 287        VÒNG 1: tiêu đề + abstract          n = 31
        │                                                      │
        ├── EXCLUDE                      n = 258               ├── EXCLUDE                  n = 27
        │     IC-T 104 · IC-P 104 · IC-I 23                    │     IC-P 16 · IC-T 10 · IC-L 1
        │     IC-L 8 · EC-O 8 · EC-N 7                         │
        │     EC-D 2 · EC-S 2                                  │
        ▼                                                      ▼
TÌM TOÀN VĂN (INCLUDE vòng 1)            n = 29         TÌM TOÀN VĂN (INCLUDE vòng 1)       n = 4
        │                                                      │
        ├── Không lấy được PDF (EC-A)    n = 6                 ├── Không lấy được PDF (EC-A) n = 2
        ▼                                                      ▼
VÒNG 2: đọc PDF                          n = 23         VÒNG 2: đọc PDF                     n = 2
        │                                                      │
        ├── EXCLUDE                      n = 15                ├── EXCLUDE                  n = 2
        │     IC-P 13 · IC-I 1 · EC-O 1                        │     IC-P 2
        ▼                                                      ▼
INCLUDE                                  n = 8          INCLUDE                             n = 0
                                \                        /
                                 PAPER FINAL       n = 8
```

| Bước | Tìm kiếm | Snowball | Tổng | Ghi chú |
|---|---|---|---|---|
| Vào vòng 1 | 287 | 31 | 318 | số dòng của 01 và 02 |
| EXCLUDE vòng 1 | 258 | 27 | 285 | mã IC/EC ở `02_after_screening_v1.csv` |
| Tìm toàn văn | 29 | 4 | 33 | số dòng của 03 |
| Không lấy được PDF (EC-A) | 6 | 2 | 8 | tạm thời, có PDF sẽ xét lại; danh sách ở `search-log.md` |
| Đọc PDF ở vòng 2 | 23 | 2 | 25 | PDF trong `papers/` |
| EXCLUDE vòng 2 sau khi đọc | 15 | 2 | 17 | mã IC/EC ở `03_final_included.csv` |
| **Paper FINAL** | **8** | **0** | **8** | R002, R005, R006, R010, R015, R050, R122, R232 |
