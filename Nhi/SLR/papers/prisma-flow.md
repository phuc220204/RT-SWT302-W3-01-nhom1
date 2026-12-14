# PRISMA Flow — Nhi

**Phạm vi:** IEEE Xplore và nhánh snowballing; số liệu lấy từ V1/V2 trong `final_included.xlsx`.

![Sơ đồ PRISMA — Nhi](prisma-flow.png)

## Luồng phễu chính

| Bước | Số lượng | Chi tiết |
|---|---:|---|
| Bản ghi tìm kiếm IEEE Xplore | 179 | V1 `source=search` |
| Sàng lọc tiêu đề + abstract | 179 | Loại 150; giữ sang tìm toàn văn 29 |
| Loại ở vòng 1 | 150 | IC-Y 54; IC-P 36; EC-O 33; IC-I 23; EC-S 3; EC-N 1 |
| Tìm được toàn văn | 21 | Trong 29 bài chuyển tiếp; 8 bài EC-A không lấy được PDF |
| Đánh giá toàn văn V2 | 21 | Loại 19 (IC-P 17; IC-I 2); giữ 2 |
| Bài được giữ từ phễu chính | 2 | R010, R179 |

## Luồng snowballing

| Bước | Số lượng | Chi tiết |
|---|---:|---|
| Tìm ngược (references) | 5 | OpenAlex |
| Tìm xuôi (cited by) | 6 | 5 OpenAlex; 1 nguồn gộp Semantic Scholar + OpenAlex |
| Tổng bản ghi snowballing | 11 | V1 `snowball-back` + `snowball-fwd` |
| Sàng lọc tiêu đề + abstract | 11 | Loại 8 (IC-P 5; IC-T 2; IC-L 1); giữ 3 |
| Tìm được toàn văn | 3 | Không có mục EC-A trong V2 |
| Đánh giá toàn văn V2 | 3 | Loại 2 (IC-P 1; IC-I 1); giữ 1 |
| Bài được giữ từ snowballing | 1 | R239 |

## Tổng kết

**Final included: 3 bài** = phễu chính 2 (R010, R179) + snowballing 1 (R239).

**Khử trùng lặp:** V1/V2 không ghi số bản ghi trùng bị loại; tổng nhận diện trong dữ liệu là 179 + 11 = 190 trước bước này. Không suy diễn số trùng.

**Mã lý do loại:** IC-Y năm ngoài phạm vi; IC-P sai population/dataset; EC-O ngoài chủ đề; IC-I không đánh giá công cụ; EC-S bài một trang; EC-N tổng quan; IC-T luận văn; IC-L ngôn ngữ Ukraina; EC-A không lấy được toàn văn.
