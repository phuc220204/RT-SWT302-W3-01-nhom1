# Hướng dẫn commit, push và mở Pull Request

Nhánh `main` được bảo vệ: không ai push thẳng, không force-push, không xoá được. Mọi thay đổi vào `main` đều qua Pull Request (PR) và cần 1 người duyệt.

## 1. Lần đầu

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
