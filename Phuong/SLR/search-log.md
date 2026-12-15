# Search log — Phương — ACM Digital Library

## 1. Tìm kiếm chính thức theo String A (ngày 2026-12-15)

- **Nguồn:** ACM Digital Library (`dl.acm.org`), The ACM Full-Text Collection (`expand=dl`, 869.753 bản ghi tại thời điểm truy vấn).
- **Bộ lọc năm:** E-Publication Date từ `01/01/2018` đến `12/31/2026` (`AfterMonth=1&AfterYear=2018&BeforeMonth=12&BeforeYear=2026`).
- **Chuỗi chuẩn (String A từ `team-synthesis/review-protocol.md`):**

```
("OWASP Benchmark" OR "static application security testing" OR SAST OR "vulnerability detection") AND (SpotBugs OR "Find Security Bugs" OR FindSecBugs OR Semgrep) AND (precision OR recall OR "F1" OR "false positive")
```

### Diễn biến chọn trường tìm kiếm (theo quy tắc 20–500 của protocol)

| Bước | Ngày giờ (+07:00) | Trường tìm | Chuỗi đã gửi | Kết quả ACM | Quyết định theo protocol |
|---|---|---|---|---:|---|
| 1a | 2026-12-15 14:20:43 | `Title / Abstract / Keywords` | String A đầy đủ (3 khối P·I·O) | 0 | `< 20`: thử bỏ khối O (khối 3). Nguyên nhân: các bài ACM (kể cả R001, R003, R027) nêu tên công cụ cụ thể trong toàn văn, không ghi trên tiêu đề/tóm tắt. |
| 1b | 2026-12-15 14:22:34 | `Title / Abstract / Keywords` | Bỏ khối 3 (chỉ giữ khối 1 & khối 2) | 4 | Vẫn `< 20` và bỏ sót toàn bộ bài trọng tâm (R001, R003, R027). 4 bài thu được là R033, R030, R040 và bài mới `10.1145/3374664.3379537` (2 trang, trượt `EC-S`). |
| **1c (chọn)** | **2026-12-15 14:26:30** | **`AllField` (Anywhere)** | **String A nguyên bản đầy đủ 3 khối** | **147** | **Nằm trong khoảng 20–500 → giữ làm lượt tìm chính thức.** Chứa đủ 87/87 bài ACM cũ, 1 bài trùng với snowball cũ (`R098`) và 59 bản ghi mới (`R118`–`R176`). |
| 1c (lặp lần 2) | 2026-12-15 14:31:46 | `AllField` (Anywhere) | Lặp đúng URL / chuỗi bước 1c (`pageSize=50`) | **147** | Khớp tuyệt đối với lần 1 (`147 = 147`). |

- **Chuỗi ACM hiển thị chính xác ở lượt chọn (bước 1c):**
  `[[All: "owasp benchmark"] OR [All: "static application security testing"] OR [All: sast] OR [All: "vulnerability detection"]] AND [[All: spotbugs] OR [All: "find security bugs"] OR [All: findsecbugs] OR [All: semgrep]] AND [[All: precision] OR [All: recall] OR [All: "f1"] OR [All: "false positive"]] AND [E-Publication Date: (01/01/2018 TO 12/31/2026)]`
- **Ghi chú kỹ thuật về giao diện ACM:** Trên bản ACM Basic Edition, dropdown `Search Within` tách riêng `Title`, `Abstract`, `Author Keyword` (không có mục gộp) và nút `Edit Search` bị khóa Premium, nên các truy vấn theo trường được gửi trực tiếp qua URL `/action/doSearch`. Nút xuất BibTeX (`POST /action/exportCiteProcCitation`) trả lỗi `HTTP 403` từ Cloudflare, nên toàn bộ 147 bản ghi được thu trực tiếp từ 3 trang kết quả (`50 bài/trang`: `1–50`, `51–100`, `101–147`), sau đó bổ sung đầy đủ tóm tắt và danh sách tác giả cho 59 bản ghi mới qua OpenAlex, Crossref và Semantic Scholar.

## 2. Ba phép kiểm tìm kiếm (Reproducibility checks)

| Phép kiểm | Nội dung thực hiện | Kết quả |
|---|---|---|
| 1. So số kết quả ACM với số bản ghi thu được | Trang kết quả `dl.acm.org` báo **147** (`Showing 1 - 50 of 147`, `51 - 100 of 147`, `101 - 147 of 147`). Đã thu đủ **147/147** bản ghi duy nhất (0 bản ghi trùng nội bộ), trong đó 87 bài đã có từ lượt tìm trước (`R001`–`R087`), 1 bài trùng với snowball trước đây (`R098`, chuyển sang nguồn tìm chính `search`) và 59 bài mới (`R118`–`R176`). | **Đạt** (`147 = 147`) |
| 2. Đối chiếu ngẫu nhiên 5 bản ghi trên ACM | Chọn ngẫu nhiên 5 bản ghi từ 147 bản ghi String A bằng Fisher–Yates với seed `20261215`; đối chiếu tiêu đề, năm xuất bản và DOI giữa `01_all_records.csv`, trang kết quả trực tiếp trên `dl.acm.org` ngày 2026-12-15 và bản ghi DOI Crossref độc lập (xem bảng chi tiết dưới đây). | **Đạt** (5/5 khớp cả tiêu đề, năm, DOI) |
| 3. Chạy lại cùng chuỗi và so số kết quả | Lần 1 (`2026-12-15 14:26:30 +07:00`, `pageSize=20`): **147** kết quả. Lần 2 (`2026-12-15 14:31:46 +07:00`, `pageSize=50`, chạy lại đúng URL/chuỗi String A): **147** kết quả; thứ tự 20 kết quả đầu trùng khớp hoàn toàn. | **Đạt** (`147 = 147`) |

### Chi tiết phép kiểm 2 — Đối chiếu ngẫu nhiên 5 bản ghi (seed `20261215`)

| ID | Hạng ACM | Tiêu đề | Năm | DOI | Đối chiếu ACM & Crossref |
|---|---:|---|---:|---|---|
| R004 | #47 | Mutation-based Evaluation of Cryptographic API Misuse Detectors | 2026 | [10.1145/3796221](https://doi.org/10.1145/3796221) | Khớp cả 3 (Tiêu đề, Năm, DOI) |
| R175 | #145 | MuC '26: Proceedings of Mensch und Computer 2026 | 2026 | [10.1145/3820253](https://doi.org/10.1145/3820253) | Khớp cả 3 (Tiêu đề, Năm, DOI) |
| R156 | #105 | Internetware '24: Proceedings of the 15th Asia-Pacific Symposium on Internetware | 2024 | [10.1145/3671016](https://doi.org/10.1145/3671016) | Khớp cả 3 (Tiêu đề, Năm, DOI) |
| R036 | #7 | Do Developers Use Static Application Security Testing (SAST) Tools Straight Out of the Box? A large-scale Empirical Study | 2024 | [10.1145/3674805.3690750](https://doi.org/10.1145/3674805.3690750) | Khớp cả 3 (Tiêu đề, Năm, DOI) |
| R009 | #92 | ESEC/FSE 2023: Proceedings of the 31st ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering | 2023 | [10.1145/3611643](https://doi.org/10.1145/3611643) | Khớp cả 3 (Tiêu đề, Năm, DOI) |

## 3. Lượt tìm trước (đã thay thế bởi String A ở mục 1)

Lượt tìm ban đầu ngày `2026-12-10` trong `03_final_included_ACM_v2.xlsx` dùng 4 chuỗi rút gọn tách rời trên `AllField` (năm 2018–2026), thu được 105 kết quả (87 duy nhất sau khi loại 18 trùng). Toàn bộ 87 bản ghi này đều nằm gọn trong 147 kết quả của String A ở mục 1, nên lượt tìm cũ được giữ lại ở đây chỉ để lưu vết đối chiếu và **không cộng dồn** vào PRISMA.

| Query (cũ) | Chuỗi đã gửi (ngày 2026-12-10, AllField) | Kết quả báo về |
|---|---|---:|
| Q1 | `"OWASP Benchmark" "SpotBugs" "precision"` | 14 |
| Q2 | `"static application security testing" "Find Security Bugs" "recall"` | 4 |
| Q3 | `"SAST" "FindSecBugs" "F1"` | 13 |
| Q4 | `"vulnerability detection" "Semgrep" "false positive"` | 74 |
| **Tổng (cũ)** | 4 truy vấn tách rời (18 trùng → 87 duy nhất; đã thay thế) | **105** |

## 4. Snowballing (1 lượt từ seed R001)

Seed: **R001**, *Comparison and Evaluation on Static Application Security Testing (SAST) Tools for Java* (DOI `10.1145/3611643.3616262`). Từ workbook thu được 31 bản ghi (7 lùi + 24 tiến). Khi đối chiếu với tập ACM String A mới (147 bài), có **2** bản ghi trùng với tập tìm chính (1 bản ghi trùng từ trước + **R098** `10.1145/3832783.3837435` nay đã nằm ở hạng #24 của String A), nên phần snowball bổ sung **29** bản ghi mới vào tập sàng lọc V1 (`147 + 29 = 176`).

| Seed | Vòng | Hướng | Số bản ghi giữ lại (trước bỏ trùng) | Trùng với tìm chính | Số thêm vào 01 | Số INCLUDE cuối |
|---|---:|---|---:|---:|---:|---:|
| R001 | 1 | Lùi (References) | 7 | 0 | 7 | 0 |
| R001 | 1 | Tiến (Cited by) | 24 | 2 | 22 | 0 |
| **Tổng** | 1 | Lùi + Tiến | **31** | **2** | **29** | **0** |

*(Ghi chú: workbook ban đầu không ghi tổng số tiêu đề đã lướt ở mỗi chiều trước khi chọn 31 bản ghi giữ lại; không suy diễn số đã lướt.)*

## 5. Sàng lọc và toàn văn

- **V1 (Tiêu đề + Abstract):** 176 bản ghi (`147` ACM String A + `29` snowball) → **12 INCLUDE** (`10` ACM, `2` snowball) và **164 EXCLUDE** (`137` ACM, `27` snowball).
  - Trong 59 bản ghi mới từ String A (`R118`–`R176`): 58 bản ghi bị loại ở V1 và 1 bản ghi qua V1 là **R125** (*YASA: Scalable Multi-Language Taint Analysis on the Unified AST at Ant Group*, `10.1145/3803437.3805225`).
  - Đã rà sửa lý do loại của các bài năm 2018 (`R090`, `R092`) và năm 2019 (`R007`, `R091`, `R093`, `R094`) theo đúng tiêu chí `IC-Y >= 2018` trong `team-synthesis/ie_criteria.md`.
- **V2 (Toàn văn):** 12 bài tìm toàn văn → 1 không truy cập được (**R107**, `EC-A`) → **11 bài được đánh giá toàn văn** → 8 EXCLUDE và **3 INCLUDE cuối cùng** (**R001, R003, R027**).
- Cả **11/11** bài được đánh giá toàn văn đều đã có bản PDF hợp pháp lưu trong `Phuong/SLR/papers/`:

| Mã V2 | File PDF trong `papers/` | Nguồn hợp pháp / ghi chú phiên bản |
|---|---|---|
| R001 | `Li_2023_SAST-Tools.pdf` | Bản PDF tác giả lưu trên trang trường; INCLUDE cuối cùng |
| R003 | `Lavens_2022_Web-Scanners.pdf` | Kho lưu trữ mở KU Leuven; INCLUDE cuối cùng |
| R018 | `Esposito_2024_SAST-Comparison.pdf` | Bản preprint tác giả trên arXiv; EXCLUDE (`IC-P`) |
| R027 | `Xiong_2026_Sifting-Noise.pdf` | Bản preprint tác giả trên arXiv (`2601.22952v3`); INCLUDE cuối cùng |
| R031 | `Bennin_2026_Multi-agent-Workflows.pdf` | Tải từ ACM Open Access (CC BY 4.0); EXCLUDE (`IC-I`: gộp Semgrep 1.141.0 + CodeQL 2.23.8 thành một `SAST Baseline` ở Bảng 1 tr.38 [tr.5 PDF], không tách riêng kết quả Semgrep) |
| R040 | `Zhao_2026_Budget-Aware.pdf` | Bản preprint tác giả; EXCLUDE (`IC-I`) |
| R051 | `Zhou_2026_Hybrid-Testing.pdf` | Bản Preprints.org (`10.20944/preprints202602.0769.v1`); EXCLUDE (`IC-P`: 3 hệ thống microservice + 1 hệ thống công nghiệp, không dùng OWASP Benchmark) |
| R065 | `Liu_2023_Java-QA.pdf` | Bản PDF tác giả lưu trên trang trường; EXCLUDE (`EC-O`) |
| R095 | `Altiero_2026_CWE-aware-Fusion.pdf` | Bản nộp SSRN mở hợp pháp (`10.2139/ssrn.7113580`), tải qua trình duyệt ngày 2026-12-15 (bản JSS Elsevier trả phí); EXCLUDE (`IC-P`: gộp OWASP Benchmark với 4 bộ Java khác, không tách được kết quả riêng, Bảng 5 tr.19 & mục 6 tr.24–26) |
| R098 | `Li_2026_Top-CWEs.pdf` | Bản PDF tác giả lưu trên trang trường; EXCLUDE (`IC-P`) |
| R107 | Không có (`EC-A`) | Chưa tìm được bản toàn văn mở hợp pháp qua OpenAlex, Semantic Scholar, Unpaywall; giữ mã `EC-A` |
| R125 | `Wang_2026_YASA.pdf` | Bản preprint tác giả trên arXiv (`2601.17390v2`), tải ngày 2026-12-15; EXCLUDE (`IC-P`: đánh giá trên xAST 851 ca, chủ động không dùng OWASP Benchmark và loại trừ Semgrep, mục 4.1 tr.7–8) |
