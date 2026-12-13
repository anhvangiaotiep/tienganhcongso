# Bách khoa tiếng Anh công sở

## Đưa lên GitHub
1. Giải nén file zip.
2. Tạo repository mới trên GitHub, chọn **Add file → Upload files**, kéo tất cả file và thư mục `dict` vào rồi **Commit**.

## Xuất bản bằng Cloudflare Pages
1. Trong Cloudflare: **Workers & Pages → Create → Pages → Connect to Git**, chọn repository.
2. Framework preset: **None**. Build command: để trống. Output directory: `/`.
3. **Save and Deploy**.

## Thêm nội dung
Sửa `data.js` , `skills.js` hoặc `gen.js`. Mỗi câu viết dạng `English=Tiếng Việt`, cách nhau bằng `|`. Dùng dấu ’ thay cho '.
