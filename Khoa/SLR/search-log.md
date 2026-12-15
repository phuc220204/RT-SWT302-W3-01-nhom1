# search-log.md — Khoa · Semantic Scholar · RQ SP27-W3-01

## 1. Bản ghi gốc

- 40 bản ghi trong file 01 ban đầu (R001–R066), giữ nguyên mã và nội dung.

## 2. Lượt tìm bổ sung (2026-12-11)

- Nguồn: Semantic Scholar Graph API, endpoint `paper/search/bulk` (`+` = AND, `|` = OR), tìm trên tiêu đề + abstract, không lọc năm khi tìm.
- String A đủ 3 khối chỉ ra 31 kết quả, đều đã có trong 40 bài gốc, nên nới dần chuỗi như bảng dưới.

| Lượt | Chuỗi | Số kết quả |
|---|---|---|
| A (đủ 3 khối) | `("OWASP Benchmark" | "static application security testing" | SAST | "vulnerability detection") + (SpotBugs | "Find Security Bugs" | FindSecBugs | Semgrep) + (precision | recall | "F1" | "false positive")` | 31 |
| A bỏ khối O | `("OWASP Benchmark" | "static application security testing" | SAST | "vulnerability detection") + (SpotBugs | "Find Security Bugs" | FindSecBugs | Semgrep)` | 49 |
| Khối I + static analysis | `(SpotBugs | "Find Security Bugs" | FindSecBugs | Semgrep) + ("static analysis" | "security" | vulnerability)` | 136 |
| OWASP Benchmark | `"OWASP Benchmark"` | 47 |
| SAST + Java | `("static application security testing" | SAST | "static analysis security") + Java` | 50 |
| SAST + đánh giá công cụ | `("static application security testing" | SAST) + (evaluation | comparison | benchmark | empirical)` | 375 |

- Tổng thô: 688 bản ghi. Bỏ 40 bản trùng với 40 bài gốc và 158 bản trùng giữa các lượt, còn 490 bài mới.
- Cách chọn 200 bài: lấy hết 177 bài mới từ 4 lượt hẹp (A bỏ khối O, Khối I + static analysis, OWASP Benchmark, SAST + Java). Còn thiếu 23 bài thì lấy từ lượt "SAST + đánh giá công cụ" (313 bài mới), ưu tiên bài có nhắc Java hoặc OWASP trong tiêu đề/abstract, rồi đến bài mới nhất.
- Mã bài mới: R067–R266. Số trang lấy từ trường trang của Crossref (theo DOI) hoặc Semantic Scholar.

## 3. Lọc V1 (tiêu đề + abstract + metadata)

- Xét 11 mã theo thứ tự: IC-L → IC-T → IC-E → EC-D → EC-A → EC-S → EC-N → IC-Y → IC-P → IC-I → EC-O. `v1_reason` ghi mã đầu tiên bị trượt kèm lý do cụ thể.
- IC-E và EC-A không xét ở V1 (cần toàn văn), để V2.
- IC-Y = 2018 (SpotBugs thay FindBugs từ cuối 2017, theo ie_criteria.md).
- IC-P: bài ghi "OWASP Benchmark" mà không nêu phiên bản thì cho đạt, kiểm v1.2 ở V2.
- Bài thiếu abstract: cho đạt và ghi "kiểm ở PDF", trừ khi tiêu đề hoặc metadata đã cho thấy trượt (năm < 2018, ngôn ngữ, số trang, chủ đề khác hẳn).
- Bài có Java + SpotBugs/FSB/Semgrep hoặc OWASP Benchmark nhưng abstract chưa nêu đủ bộ dữ liệu/công cụ: cho đạt, ghi "kiểm ở PDF".

- Kết quả: 240 bài, INCLUDE 18, EXCLUDE 222.
- Phân bố mã loại: IC-P 125, IC-T 48, IC-L 12, IC-Y 11, IC-I 10, EC-S 7, EC-O 5, EC-N 3, EC-D 1.

## 4. Lọc V2 (đọc toàn văn, 2026-12-11)

- Xét 18 bài INCLUDE ở V1, theo Bước 5–6 Tuần 6: mỗi bài ghi một mã loại chính vào `v2_reason` (mã đầu tiên trượt theo thứ tự 11 mã), bài INCLUDE ghi thêm `near_rq` (P/I/C/O).
- File: sheet `V2` trong `02_after_screening_v1.xlsx` và `03_final_included.csv` (18 dòng, thêm cột v2_decision, v2_reason, near_rq).
- Kết quả: INCLUDE 4 (R008, R010, R194, R211), EXCLUDE 14 (cập nhật 2026-12-15, xem mục 4b).
- Phân bố mã loại: EC-A 5 (R001, R027, R151, R183, R202), IC-I 3 (R068, R116, R199), IC-P 3 (R094, R208, R228), IC-T 2 (R137, R173), IC-E 1 (R225).
- Khớp RQ: R211 đủ 4/4 (P, I, C, O); R008, R010 và R194 3/4 (thiếu SpotBugs + FindSecBugs).
- Ứng viên phản chứng (bản arXiv giống RQ từ 3 yếu tố): không có trong 18 bài này.

### Nhật ký tìm toàn văn (EC-A): `DOI | các cách đã thử | ngày`

Cách đã thử cho mọi bài: (1) Unpaywall qua OpenAlex `open_access` (đều báo closed); (2) Semantic Scholar `openAccessPdf` (CLOSED); (3) tìm bản mở khác: arXiv theo tiêu đề và tìm web. Chưa làm cách (4) xin tác giả (ResearchGate/email): cần người trong nhóm gửi. Không dùng Sci-Hub vì protocol nhóm ghi "không dùng nguồn lậu". EC-A ở đây là tạm thời: có PDF trước ngày chốt thì đọc và lọc lại V2.

- 10.1109/icspis68676.2025.11551686 (R001) | Unpaywall/OpenAlex, Semantic Scholar, arXiv, web; nhóm chốt bỏ vì không tải được | 2026-12-11
- 10.1109/llm4code66737.2025.00008 (R008) | Unpaywall/OpenAlex, Semantic Scholar, arXiv, web; có bản trên eScholarship (escholarship.org/uc/item/0kj3k9h9) nhưng không mở được từ máy mình | 2026-12-11
- 10.1109/icast68191.2025.11300153 (R027) | Unpaywall/OpenAlex, Semantic Scholar, arXiv, web; nhóm chốt bỏ vì không tải được | 2026-12-11
- 10.36871/2618-9976.2026.08.002 (R151) | Unpaywall/OpenAlex, Semantic Scholar, arXiv, web | 2026-12-11
- 10.1109/ICBASE70763.2026.11619421 (R183) | Unpaywall/OpenAlex, Semantic Scholar, arXiv, web | 2026-12-11
- 10.1109/ICCVBIC71195.2026.11689485 (R202) | Unpaywall/OpenAlex, Semantic Scholar, arXiv, web | 2026-12-11

### Bản toàn văn đã đọc

- R010: Li 2026 (Computers and AI), PDF trong `papers/Li_2026_LLMSemgrep.pdf`.
- R194: Xiong 2026, bản arXiv 2601.22952 (`papers/Xiong_2026_SiftingNoise.pdf`); bản đã đăng: PACMSE, DOI 10.1145/3832100.
- R211: Li et al. FSE 2023, DOI 10.1145/3611643.3616262.
- R199: bản arXiv 2506.16899 (preprint của bài ISI 2025).
- R208: bản arXiv 2403.09219 (bản tác giả của bài EASE 2024).
- R116: bản tác giả trên NSF PAR (par.nsf.gov/servlets/purl/10466294).
- R225: bản trên NSF PAR / DigitalCommons@Kennesaw (KSU CCERP 2019).
- R094: CEUR-WS Vol-3382, Short3.
- R137: trang NTNU Open (luận văn thạc sĩ). R173: Cardinal Scholar, Ball State University.
- R068, R228: PDF đọc ở lượt trước (ACM; arXiv 2601.17390).

### 4b. Đọc lại bằng PDF nhóm đã có (2026-12-15)

Phúc góp ý ở PR #10: nhóm đã có PDF của 5 bài đang ghi EC-A trong `Phuc/SLR/papers`. Khoa đọc lại toàn văn và lọc lại V2 theo cùng 11 mã:

| Mã | PDF | Quyết định V2 | Căn cứ |
|---|---|---|---|
| R008 | `Munson_2025_LLMFriends.pdf` (bản eScholarship) | INCLUDE | OWASP Benchmark v1.2, 2.740 ca (tr.3); Semgrep TPR 80,49%, FPR 39,09%, F1 74,15% (Bảng III, tr.6) |
| R282 | `Koterba_2026_Leveraging.pdf` | INCLUDE | OWASP Benchmark v1.2 (Bảng 1, tr.5); Semgrep F1 0,66, FindSecBugs F1 0,56 (Bảng 4, tr.17) |
| R271 | `Li_2019_Evaluation.pdf` | EXCLUDE IC-P | Dùng Juliet Test Suite; bài nói OWASP Benchmark không đủ ca nên không dùng (tr.1, tr.3) |
| R277 | `Altiero_2026_CWE.pdf` | EXCLUDE IC-P | Gộp 24 bộ dữ liệu C/C++, Java, Python (Bảng 5, tr.19); kết quả theo ngôn ngữ và họ CWE, không tách được OWASP Benchmark (tr.24) |
| R283 | `Ramires_2026_Friends.pdf` | EXCLUDE IC-P | SQLi trên mã PHP, dữ liệu NIST SARD PHP (tr.2–3) |

Kết luận khớp với Phúc ở cả 5 bài. Số trang theo file PDF (trang 1 của bản Munson là trang bìa eScholarship).

## 5. Snowballing (Bước 7, 2026-12-11)

- Seed: **R211**, Li et al. 2023, "Comparison and Evaluation on Static Application Security Testing (SAST) Tools for Java" (ESEC/FSE 2023), DOI 10.1145/3611643.3616262.
- Lý do chọn: (1) đã INCLUDE ở V2; (2) `near_rq` 4/4, là bài duy nhất khớp đủ P, I, C, O (R010 và R194 chỉ 3/4); (3) bài hội nghị FSE có danh mục tham khảo dài (107 mục), tốt cho hướng lùi; (4) 94 trích dẫn trên Semantic Scholar, nằm trong khoảng 10–200, nên không cần bộ lọc khối P/I. Không cần phá hoà vì chỉ một bài đủ điều kiện 4/4.
- Hướng lùi: Semantic Scholar ẩn danh sách references của bài này (nhà xuất bản không cho), nên lấy 107 references từ Crossref (`api.crossref.org/works/10.1145/3611643.3616262`), tra tiêu đề theo DOI.
- Hướng tiến: Semantic Scholar `/paper/DOI:10.1145/3611643.3616262/citations`, 94 bài, tất cả từ 2023 trở đi (đạt IC-Y). Có bài trong 12 tháng gần nhất (2026).
- Lướt tiêu đề: giữ bài về đánh giá công cụ SAST, phát hiện lỗ hổng bằng phân tích tĩnh, SpotBugs/FindSecBugs/Semgrep hoặc OWASP Benchmark. Bỏ trang web công cụ, CVE, tài liệu, sách và bài ngoài chủ đề (Android banking, ngoại lệ Android, phụ thuộc gói, sinh mã AI…). Bài đã có trong 01 thì không thêm (EC-D).
- Dừng sau 1 lượt: không snowball tiếp từ bài mới.

| Seed (DOI) | Vòng | Hướng | Số đã lướt | Số thêm vào 01 | Số include cuối |
|---|---|---|---|---|---|
| 10.1145/3611643.3616262 | 1 | lùi | 107 | 10 | 0 |
| 10.1145/3611643.3616262 | 1 | tiến | 94 | 15 | 1 (R282) |

- Trùng với 01, không thêm: lùi 3 (R140, R012, R137), tiến 10 (R185, R239, R248, R232, R255, R194, R027, R213, R065, R209).
- 25 bài mới: R267–R291, `source = snowball-back` (R267–R276) hoặc `snowball-fwd` (R277–R291), cột `seed` = 10.1145/3611643.3616262.
- V1 (cùng 11 mã): INCLUDE 6 (R271, R274, R277, R282, R283, R290), EXCLUDE 19 (IC-P 13, IC-Y 2, IC-T 1, IC-L 1, EC-N 1, IC-I 1).
- V2 (cập nhật 2026-12-15): INCLUDE 1 (R282). EXCLUDE 5: IC-P 4 (R290 dùng Juliet Java 1.3; R271 dùng Juliet; R277 gộp 24 bộ dữ liệu không tách được OWASP Benchmark; R283 mã PHP), EC-A 1 (R274). Lịch sử tìm toàn văn ban đầu:

`DOI | các cách đã thử | ngày`

- 10.1145/3319008.3319011 (R271) | Unpaywall/OpenAlex closed, Semantic Scholar CLOSED, không có arXiv, NTNU Open chỉ có thông tin không có file, ACM DL chặn | 2026-12-11
- 10.1007/s00607-018-0664-z (R274) | Unpaywall/OpenAlex closed, Semantic Scholar CLOSED, không có arXiv, tìm web không thấy | 2026-12-11
- 10.1016/j.jss.2026.113202 (R277) | OpenAlex chỉ tới bản SSRN 10.2139/ssrn.7113580 nhưng trang SSRN không mở được; không có arXiv | 2026-12-11
- 10.1016/j.infsof.2026.108213 (R282) | Bản mở (hybrid OA) trên ScienceDirect, bị captcha; chờ nhóm mở thủ công | 2026-12-11
- 10.1109/ICSTW72326.2026.00040 (R283) | Unpaywall/OpenAlex closed, Semantic Scholar CLOSED, không có arXiv, tìm web không thấy | 2026-12-11

## 6. PRISMA

Xem `prisma-flow.md` và `prisma-flow-Khoa.png`.
