# prisma-flow.md — Khoa · Semantic Scholar · RQ SP27-W3-01

Sơ đồ: [prisma-flow-Khoa.png](prisma-flow-Khoa.png). Mọi số là phép đếm trên `01_all_records.csv`, `02_after_screening_v1.xlsx` (sheet V1, V2) và `03_final_included.csv`, ngày 2026-12-11.

## Phễu chính (source = search, chốt trước, không sửa khi làm snowball)

| Ô | Số | Cách đếm |
|---|---|---|
| Paper từ nguồn (XX) | 728 | 40 bản ghi lượt gốc + 688 bản ghi thô của 6 chuỗi bổ sung (search-log mục 1–2) |
| Bỏ ra trước khi lọc | 488 | 198 bản trùng (40 trùng bài gốc + 158 trùng giữa các lượt) + 290 bài mới không lấy vì giới hạn 200 bài |
| Sau bỏ trùng (YY) | 240 | Số dòng `source = search` trong 01 |
| Loại V1 (ZZ) | 222 | EXCLUDE ở `v1_decision`: IC-P 125 · IC-T 48 · IC-L 12 · IC-Y 11 · IC-I 10 · EC-S 7 · EC-O 5 · EC-N 3 · EC-D 1 |
| Full-text đọc (WW) | 18 | Số dòng search trong 03 |
| Loại V2 (VV) | 15 | EXCLUDE ở `v2_decision`: EC-A 6 · IC-I 3 · IC-P 3 · IC-T 2 · IC-E 1 |
| Final phễu chính (UU) | 3 | INCLUDE, source = search: R010, R194, R211 |

## Nhánh snowballing (seed R211, 1 lượt, làm sau V2)

| Ô | Số | Cách đếm |
|---|---|---|
| Đã lướt | 201 | 107 references (Crossref) + 94 citations (Semantic Scholar) |
| Trùng với 01 (EC-D, không thêm) | 13 | lùi 3 · tiến 10 |
| Snowballing thêm vào 01 (SS) | 25 | lùi 10 · tiến 15 (R267–R291) |
| Snowball: loại V1 (S1) | 19 | IC-P 13 · IC-Y 2 · IC-T 1 · IC-L 1 · EC-N 1 · IC-I 1 |
| Snowball: full-text (S2) | 6 | R271, R274, R277, R282, R283, R290 |
| Snowball: loại V2 (S3) | 6 | EC-A 5 · IC-P 1 |
| Included từ snowballing (KK) | 0 | INCLUDE, source = snowball-* |

## Tổng

Final included = UU + KK = 3 + 0 = **3** (R010, R194, R211) = số dòng INCLUDE trong 03.

Ghi chú: EC-A là tạm thời (chưa xin tác giả, cách 4). R282 (IST 2026, Semgrep trên OWASP Benchmark v1.2) có bản mở trên ScienceDirect nhưng bị captcha; mở được thì đọc lại V2 và cập nhật các số trên.
