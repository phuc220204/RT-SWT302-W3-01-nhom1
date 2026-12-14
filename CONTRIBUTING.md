# Hướng dẫn commit, push và mở Pull Request

Nhánh `main` được bảo vệ: không ai push thẳng, không force-push, không xoá được. Mọi thay đổi vào `main` đều qua Pull Request (PR) và cần 1 người duyệt.

**Mỗi người tự đưa file của mình lên bằng tài khoản GitHub của mình.** Cô chấm cả trang Contributors, nên không nhờ người khác up hộ. Commit nhiều lần nhỏ (mỗi file hoặc mỗi bước một lần) thay vì dồn một lần cuối tuần.

Có hai cách, chọn một:
- **Cách A — Upload trên web GitHub** (không cần cài gì): xem mục 0.
- **Cách B — Dùng git trên máy**: xem mục 1 trở đi.

## 0. Cách A — Upload trên web GitHub

**Lần đầu (tạo nhánh + PR):**
1. Mở email mời của GitHub, bấm **Accept invitation**. Vào `https://github.com/phuc220204/RT-SWT302-W3-01-nhom1`.
2. Đang ở nhánh `main`, bấm vào thư mục của mình: `<Ten>` → `SLR` (ví dụ `Nhi/SLR`).
3. Bấm **Add file → Upload files**. Kéo file vào (mỗi file ≤ 25 MB; PDF bỏ vào thư mục `papers`, xem bước 6).
4. Ô **Commit changes**: ghi `[RBL-1A] add search-log + 01 + 02 - ten` (đổi nội dung cho đúng file vừa up).
5. Chọn **Create a new branch for this commit and start a pull request**, đặt tên nhánh như bảng phân công: `rbl1/nhi-ieee`, `rbl1/phuong-acm`, `rbl1/tung-openalex`, `rbl1/khoa-s2`. Bấm **Propose changes** → **Create pull request**. Phần mô tả thêm dòng `Closes #<số issue của mình>`.
6. Up PDF: trên trang PR, bấm tên nhánh của mình để mở nhánh, vào `<Ten>/SLR/papers` → **Add file → Upload files** → chọn **Commit directly to the `rbl1/...` branch**.

**Những lần sau:** vào repo, ở ô chọn nhánh (góc trái, đang ghi `main`) chọn **nhánh của mình**, rồi upload như trên và chọn **Commit directly to the `rbl1/...` branch**. PR tự cập nhật, không tạo PR mới.

**Sửa file đã up:** mở file trên nhánh của mình → biểu tượng bút chì (file .md, .csv) hoặc upload file mới cùng tên để thay (file .xlsx, .pdf).

> Nếu GitHub báo không commit được vào `main`: bạn đang đứng ở `main`. Chọn lại nhánh của mình, hoặc chọn **Create a new branch** ở bước 5.

## Phải nộp gì trong `<Ten>/SLR/`

Xem thư mục `Phuc/SLR/` trên nhánh `rbl1/phuc-scholar` làm mẫu.

| File | Tuần | Nội dung |
|---|---|---|
| `search-log.md` | 6 | Chuỗi tìm, bộ lọc, số kết quả, ngày; log tìm toàn văn |
| `01_all_records.csv` | 6 | Mọi bản ghi tìm được, kể cả snowball |
| `02_after_screening_v1.csv` | 6 | Lọc vòng 1 (tiêu đề + abstract), nhãn INCLUDE/EXCLUDE + mã IC/EC |
| `03_final_included.csv` | 6 | Lọc vòng 2 (đọc PDF), `near_rq` cho bài INCLUDE |
| `prisma-flow.md` | 6 | Sơ đồ PRISMA, số khớp CSV |
| `evidence-table.md` | 6 | 10 cột cho bài INCLUDE + mục **GAP** |
| `papers/*.pdf` | 6 | PDF bài vòng 2 + snowball, tên `Author_Year_Keyword.pdf` |
| `rq-check.md` | 7 | Bảng phản chứng P/I/C/O từng paper |

## 1. Cách B — Lần đầu với git

1. Mở email mời của GitHub (hoặc vào trang repo) và bấm **Accept invitation**.
2. Clone repo về máy:
   ```
   git clone https://github.com/phuc220204/RT-SWT302-W3-01-nhom1.git
   cd RT-SWT302-W3-01-nhom1
   ```
3. Tạo nhánh của mình từ `main` (tên nhánh lấy ở bảng phân công trong README):
   ```
   git switch -c rbl1/<ten>-<nguon>
   ```
   Ví dụ Nhi: `git switch -c rbl1/nhi-ieee`.

## 2. Làm việc và commit

- Chỉ sửa trong thư mục của mình: `<Ten>/SLR/` (thư mục đã tạo sẵn). File chung (`README.md`, `team-synthesis/`, `notes.md`) do leader sửa.
- PDF đặt trong `<Ten>/SLR/papers/`, tên `Author_Year_Keyword.pdf`.
- Commit theo quy ước của môn:
  ```
  git add <Ten>/SLR
  git commit -m "[RBL-1A] add search-log + 01 + 02 - ten"
  ```
  Mẫu: `[RBL-1A] add evidence-table - nguyen-van-a`, `[fix] correct typo in search-log - ten`.
- Commit nhỏ, mỗi commit một việc. Xem lại bằng `git status` và `git diff --staged` trước khi commit.

## 3. Push và mở PR

1. Push nhánh lên GitHub:
   ```
   git push -u origin rbl1/<ten>-<nguon>
   ```
2. Vào trang repo, bấm **Compare & pull request** (base: `main`, compare: nhánh của bạn).
3. Tiêu đề: `[RBL-1A] <Tên> – <Nguồn>: ...`. Phần mô tả ghi đã làm gì, số liệu chính, và thêm dòng `Closes #<số issue của mình>` (xem bảng phân công).
4. Chờ review. Có góp ý thì sửa trên cùng nhánh, commit rồi `git push` lại; PR tự cập nhật. Trả lời hoặc bấm **Resolve** từng góp ý.
5. Leader merge khi PR đã được duyệt. Nhánh tự xoá sau khi merge.

## 4. Khi `main` có thay đổi mới

```
git switch rbl1/<ten>-<nguon>
git pull origin main
```

Có xung đột thì sửa file bị báo, rồi `git add` và `git commit`. Không chắc thì hỏi leader trước khi sửa.

## 5. Không được làm

- Push thẳng lên `main`, hoặc `git push --force`.
- Sửa thư mục của thành viên khác.
- Commit API key, `.env`, mật khẩu, email cá nhân.
- Commit file tạm (`~$*.xlsx`, `.DS_Store`, thư mục `venv/`).
