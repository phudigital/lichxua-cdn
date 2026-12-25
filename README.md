# cdn.lichxua.com

Kho tệp phát của [Lịch Xưa](https://www.lichxua.com/): ảnh bài viết, giao diện blog và mã nhúng lịch.
Mã nguồn nằm ở [phudigital/lich-ta](https://github.com/phudigital/lich-ta). Đừng sửa tay ở đây.

| Thư mục | Có gì | Bộ nhớ đệm |
|---|---|---|
| `anh/bai-viet/` | Ảnh bài viết | Cloudflare 30 ngày, trình duyệt 1 ngày |
| `anh/logo/` | Logo | như trên |
| `web/<phiên bản>/` | CSS, JS, hình của giao diện. Không sửa bản đã đăng, thêm số mới | 1 năm |
| tệp ở gốc | Mã nhúng: `embed.js`, `embed.html`, `widget.*`, `lich.js` | 10 phút |

- Tệp `CNAME` giữ tên miền `cdn.lichxua.com`. Đừng xoá.
- Thay ảnh cùng tên thì phải xoá bản đệm của địa chỉ đó trên Cloudflare.
- Kho công khai: đừng đưa mật khẩu hay khoá API vào đây.

```html
<script src="https://cdn.lichxua.com/embed.js"></script>
```
