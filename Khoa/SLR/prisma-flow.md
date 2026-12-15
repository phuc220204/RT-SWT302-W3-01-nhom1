# prisma-flow.md — Khoa · Semantic Scholar · RQ SP27-W3-01

Sơ đồ: [prisma-flow-Khoa.png](prisma-flow-Khoa.png). Mọi số là phép đếm trên `01_all_records.csv`, `02_after_screening_v1.xlsx` (sheet V1, V2) và `03_final_included.csv`, ngày 2026-12-11, cập nhật 2026-12-15 sau khi đọc 5 PDF nhóm có trong `Phuc/SLR/papers`.

## Phễu chính (source = search, chốt trước, không sửa khi làm snowball)

| Ô | Số | Cách đếm |
|---|---|---|
| Paper từ nguồn (XX) | 728 | 40 bản ghi lượt gốc + 688 bản ghi thô của 6 chuỗi bổ sung (search-log mục 1–2) |
| Bỏ ra trước khi lọc | 488 | 198 bản trùng (40 trùng bài gốc + 158 trùng giữa các lượt) + 290 bài mới không lấy vì giới hạn 200 bài |
| Sau bỏ trùng (YY) | 240 | Số dòng `source = search` trong 01 |
| Loại V1 (ZZ) | 222 | EXCLUDE ở `v1_decision`: IC-P 125 · IC-T 48 · IC-L 12 · IC-Y 11 · IC-I 10 · EC-S 7 · EC-O 5 · EC-N 3 · EC-D 1 |
| Full-text đọc (WW) | 18 | Số dòng search trong 03 |
| Loại V2 (VV) | 14 | EXCLUDE ở `v2_decision`: EC-A 5 · IC-I 3 · IC-P 3 · IC-T 2 · IC-E 1 |
| Final phễu chính (UU) | 4 | INCLUDE, source = search: R008, R010, R194, R211 |

## Nhánh snowballing (seed R211, 1 lượt, làm sau V2)

| Ô | Số | Cách đếm |
|---|---|---|
| Đã lướt | 201 | 107 references (Crossref) + 94 citations (Semantic Scholar) |
| Trùng với 01 (EC-D, không thêm) | 13 | lùi 3 · tiến 10 |
| Snowballing thêm vào 01 (SS) | 25 | lùi 10 · tiến 15 (R267–R291) |
| Snowball: loại V1 (S1) | 19 | IC-P 13 · IC-Y 2 · IC-T 1 · IC-L 1 · EC-N 1 · IC-I 1 |
| Snowball: full-text (S2) | 6 | R271, R274, R277, R282, R283, R290 |
| Snowball: loại V2 (S3) | 5 | IC-P 4 (R271, R277, R283, R290) · EC-A 1 (R274) |
| Included từ snowballing (KK) | 1 | INCLUDE, source = snowball-*: R282 |

## Tổng

Final included = UU + KK = 4 + 1 = **5** (R008, R010, R194, R211, R282) = số dòng INCLUDE trong 03.

Ghi chú: EC-A còn lại (R001, R027, R151, R183, R202 ở phễu chính; R274 ở snowball) là tạm thời, chưa xin tác giả. Ngày 2026-12-15 đọc 5 PDF nhóm đã có: R008 và R282 thành INCLUDE; R271, R277, R283 thành EXCLUDE IC-P.
