# Review protocol — RBL-1 (Tuần 6), RQ SP27-W3-01

## 1. Câu hỏi nghiên cứu

| Thành phần | Nội dung |
|---|---|
| P (dataset) | OWASP Benchmark v1.2, Java, có nhãn chuẩn `expectedresults-1.2.csv` |
| I (can thiệp) | SpotBugs + Find Security Bugs (FindSecBugs) |
| C (đối chứng) | Semgrep, bộ quy tắc `p/java` |
| O (kết quả) | Precision, recall, F1 (tổng và theo CWE) |

- H0: tỷ lệ phát hiện đúng của hai công cụ trên cùng các test case không khác nhau. H1: có khác nhau (hai phía).
- Kiểm định dự kiến: McNemar (đúng/sai trên cùng test case); bootstrap 95% CI cho F1.

## 2. Search string (String A của thẻ RQ)

```
("OWASP Benchmark" OR "static application security testing" OR SAST OR "vulnerability detection") AND (SpotBugs OR "Find Security Bugs" OR FindSecBugs OR Semgrep) AND (precision OR recall OR "F1" OR "false positive")
```

- Trên 500 kết quả: thêm khối thứ 4 `AND "OWASP Benchmark"`.
- Dưới 20 kết quả: bỏ khối O (khối thứ 3).
- Đổi chuỗi thì ghi chuỗi đã gửi, trường tìm, bộ lọc năm và số kết quả vào `search-log.md`.

## 3. Nguồn và người phụ trách

| Nguồn | Người | Cách lấy |
|---|---|---|
| IEEE Xplore | Nhi | Command Search, xuất CSV, nhập vào SLR Harvester |
| ACM Digital Library | Phương | Advanced Search, xuất BibTeX, nhập vào SLR Harvester |
| OpenAlex | Tùng | API trong SLR Harvester |
| Semantic Scholar | Khoa | API trong SLR Harvester |
| Google Scholar | Phúc | Tìm thủ công trên trình duyệt, SLR Harvester đọc trang đang xem; không tự động hóa, không vượt captcha |

Công cụ: extension [SLR Harvester](https://github.com/phuc220204/swt302-slr-harvester) bản v0.3.0 trở lên.

## 4. Quy trình mỗi người (trong `<ten>/SLR/`)

1. Search theo mục 2, ghi `search-log.md` (chuỗi, trường, bộ lọc, ngày, số kết quả) và 3 phép kiểm của RBL-1.
2. Xuất `01_all_records.csv` (13 cột chuẩn) sau bỏ trùng.
3. Lọc vòng 1 theo `ie_criteria.md` → `02_after_screening_v1.csv`.
4. Lấy toàn văn cho INCLUDE/Unsure (tab Full-text), PDF vào `papers/` tên `Author_Year_Keyword.pdf`. Không dùng nguồn lậu.
5. Lọc vòng 2 → `03_final_included.csv`; `prisma-flow.md`.
6. Snowball một lượt (lùi + tiến) từ 1 seed, ghi bảng snowball vào `search-log.md`.
7. `evidence-table.md` (10 cột bắt buộc), `crosscheck.md` (người khác kiểm lại 20%).

## 5. Gộp nhóm (PL, trong `team-synthesis/`)

`evidence-table-merged.md`, `prisma-team.md`, `rq-evidence-map.md`. Mục tiêu ≥ 12 paper sau gộp.
