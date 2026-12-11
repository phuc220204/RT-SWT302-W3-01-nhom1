# PRISMA flow — Phúc — Google Scholar

Ngày cập nhật: 2026-12-10. Mỗi số trong sơ đồ là một phép đếm trên CSV, cách đếm ở bảng bên dưới.

## Sơ đồ

![PRISMA flow của Phúc](prisma-flow.png)

Bản sửa được trên draw.io: [prisma-flow.drawio](prisma-flow.drawio). Bản chữ:

```
PHỄU CHÍNH (Google Scholar)                            NHÁNH SNOWBALLING (seed R006)
  Google Scholar (4 chuỗi, năm ≥ 2018)   n = 315         Lùi (References)                    n = 7
  Bài trên thẻ RQ (thêm theo DOI)        n = 19          Tiến (Cited by)                     n = 24
  Tổng bản ghi                           n = 334                │
        │                                                      │
        ├── Loại trùng                   n = 47                │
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
        ├── Không lấy được PDF (EC-A)    n = 5                 ├── Không lấy được PDF (EC-A) n = 1
        ▼                                                      ▼
VÒNG 2: đọc PDF                          n = 24         VÒNG 2: đọc PDF                     n = 3
        │                                                      │
        ├── EXCLUDE                      n = 16                ├── EXCLUDE                  n = 3
        │     IC-P 13 · IC-I 2 · EC-O 1                        │     IC-P 3
        ▼                                                      ▼
FINAL PHỄU CHÍNH                         n = 8          INCLUDED TỪ SNOWBALLING             n = 0
                                \                        /
                                 FINAL INCLUDED    n = 8
```

**Final included = Final phễu chính (8) + Included từ snowballing (0) = 8 dòng INCLUDE trong `03_final_included.csv`:** R005, R006, R010, R015, R050, R122, R141, R232.

Cho PRISMA nhóm: phần của Phúc góp **n4 = 8** (Final phễu chính, Google Scholar) và **n5 = 0** (Included từ snowballing).

## Cách đếm từng ô

`01` = `01_all_records.csv`, `02` = `02_after_screening_v1.csv`, `03` = `03_final_included.csv`. Phễu chính lọc `source = search`; nhánh snowballing lọc `source = snowball-back` (lùi) và `snowball-fwd` (tiến).

| Ô | Phễu chính | Snowballing | Đếm ở đâu |
|---|---|---|---|
| Nhận diện | 334 (315 + 19) | 31 (7 + 24) | Phễu chính: `record_id` trong `01` đánh trước khi bỏ trùng, R001–R315 là Google Scholar, R316–R334 là thẻ RQ. Snowballing: số dòng trong `01` theo `source` |
| Loại trùng | 47 | – | 334 − 287 (các `record_id` bị nhảy số trong `01`) |
| Vào vòng 1 | 287 | 31 | số dòng trong `02` |
| EXCLUDE vòng 1 | 258 | 27 | `02`: `v1_decision = EXCLUDE`; mã là mã IC/EC đầu tiên trong `v1_reason` |
| Tìm toàn văn | 29 | 4 | `02`: `v1_decision = INCLUDE`, bằng số dòng trong `03` |
| Không lấy được PDF | 5 | 1 | `03`: `v2_reason` bắt đầu bằng EC-A |
| Đọc PDF ở vòng 2 | 24 | 3 | `03`: các dòng không phải EC-A |
| EXCLUDE vòng 2 | 16 | 3 | `03`: `v2_decision = EXCLUDE` và không phải EC-A |
| **INCLUDE** | **8** | **0** | `03`: `v2_decision = INCLUDE` |

## Số theo ô kiểm PRISMA cá nhân (RBL-1 Bước 8)

| Paper từ nguồn (XX) | Sau bỏ trùng (YY) | Loại V1 (ZZ) | Đọc full-text (WW) | Loại V2 (VV) | Final phễu chính (UU) |
|---|---|---|---|---|---|
| 334 | 287 | 258 | 29 | 21 | 8 |

| Snowballing (SS) | Snowball: loại V1 (S1) | Snowball: full-text (S2) | Snowball: loại V2 (S3) | Included từ snowballing (KK) |
|---|---|---|---|---|
| 31 | 27 | 4 | 4 | 0 |

Kiểm: 334 − 47 = 287 · 287 − 258 = 29 · 29 − 21 = 8 | 31 − 27 = 4 · 4 − 4 = 0 | 8 + 0 = 8.

Loại V2 ở bảng này gồm cả bài không lấy được PDF (EC-A): 21 = 5 + 16 và 4 = 1 + 3. Sơ đồ ở trên tách EC-A thành ô riêng.

Phễu chính chưa chốt: 6 bài EC-A đang chờ PDF (danh sách ở `search-log.md`). Có PDF thì đọc và đếm lại trước khi chốt.
