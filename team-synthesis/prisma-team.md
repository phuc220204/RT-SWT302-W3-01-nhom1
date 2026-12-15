# PRISMA nhóm — Nhóm 1 BL3W — RQ SP27-W3-01

PL: Phúc. **Trạng thái: đủ số của 5 người, cập nhật 15/12/2026.** Mỗi ô là số lấy từ `prisma-flow.md` của từng người; tổng nhóm phải khớp số dòng của `evidence-table-merged.md`.

| Ô | Phúc (Google Scholar) | Nhi (IEEE) | Phương (ACM) | Tùng (OpenAlex) | Khoa (S2) | Nhóm |
|---|---|---|---|---|---|---|
| Nhận diện (phễu chính) | 334 (315 + 19 thẻ RQ) | 179 (a) | 147 | 76 (57 + 19 thẻ RQ) | 728 | 1.464 |
| Bỏ trước khi lọc (trùng trong nguồn) | 47 | không lưu (a) | 0 | 2 | 488 (b) | 537 |
| Vòng 1: tiêu đề + abstract | 287 | 179 | 147 | 74 | 240 | 927 |
| EXCLUDE vòng 1 | 258 | 150 | 137 | 61 | 222 | 828 |
| Tìm toàn văn | 29 | 29 | 10 | 13 | 18 | 99 |
| Không lấy được PDF (EC-A) | 5 | 8 | 0 | 3 | 5 | 21 |
| Vòng 2: đọc PDF | 24 | 21 | 10 | 10 | 13 | 78 |
| EXCLUDE vòng 2 | 16 | 19 | 7 | 5 | 9 | 56 |
| **n4 — Final phễu chính** | **8** | **2** | **3** | **5** | **4** | **22** |
| Snowball: đưa vào vòng 1 (seed) (c) | 31 (R006) | 11 (R010) | 29 (R001) | 9 (R163) | 25 (R211) | 105 |
| **n5 — Included từ snowball** | **0** | **1** | **0** | **1** | **1** | **3** |
| Trùng giữa các nguồn (bỏ khi gộp) | — | — | — | — | — | 16 |
| **Final nhóm = Σ(n4 + n5) − trùng** | | | | | | **22 + 3 − 16 = 9** |

- (a) Nhi: 179 là số bản ghi đưa vào vòng 1. Lượt tìm đầu không lưu số kết quả IEEE báo và số bản trùng. Nhi sẽ chạy lại String A, cột này có thể đổi.
- (b) Khoa: 488 gồm 198 bản trùng và 290 bài không lấy do giới hạn 200 bài (xem `Khoa/SLR/search-log.md`).
- (c) Đếm bản ghi còn lại sau khi bỏ bài đã có trong file 01 của từng người.

Sơ đồ nhóm vẽ lại bằng draw.io theo mẫu `Phuc/SLR/prisma-flow.drawio` khi đủ 5 cột.
