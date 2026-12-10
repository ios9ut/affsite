# Website affiliate — Q.Bao

Một file `index.html` duy nhất, không cần build. Mở trực tiếp bằng trình duyệt để test.

## Thêm / sửa sản phẩm

Mở `index.html`, tìm khối `const PRODUCTS = [` (gần cuối file). Mỗi dòng là một ô sản phẩm:

```js
{ name: "Tên sản phẩm", price: "199.000đ", image: "", link: "https://vt.tiktok.com/MA_CUA_BAN/" },
```

- **name**: tên hiển thị.
- **price**: giá, ghi tự do.
- **image**: đường dẫn ảnh. Để trống `""` thì web thử lấy thumbnail từ TikTok; nếu không lấy được sẽ hiện ô số thứ tự.
- **link**: link affiliate TikTok, nút **Xem** mở link này ở tab mới.

Thêm sản phẩm: copy một dòng, dán xuống dưới, sửa nội dung. Nhớ giữ dấu phẩy cuối mỗi dòng. Xoá sản phẩm: xoá dòng đó.

## Về ảnh sản phẩm

Link `vt.tiktok.com` là link rút gọn nên TikTok thường không trả ảnh tự động, và ảnh từ máy chủ TikTok có hạn dùng. Cách ổn định nhất:

1. Mở link trên TikTok, lưu ảnh sản phẩm.
2. Bỏ ảnh vào thư mục `images/` (ví dụ `images/tai-nghe.jpg`).
3. Điền `image: "images/tai-nghe.jpg"`.

Ảnh dọc tỉ lệ 3:4, rộng khoảng 600px là đẹp và nhẹ.

## Đưa lên mạng

**GitHub Pages:** tạo repo mới → Upload files → kéo toàn bộ nội dung thư mục (index.html, README.md, images/) → Commit. Vào Settings → Pages → Source: `main` / root → Save.

**Vercel:** vercel.com → Add New → Project → chọn repo GitHub vừa tạo → Deploy (không cần chỉnh gì). Hoặc kéo thả thư mục vào vercel.com/new.

## Đổi chữ

Tiêu đề, đoạn giới thiệu và footer nằm trong phần `<main>` và `<footer>` của `index.html`, sửa trực tiếp.
