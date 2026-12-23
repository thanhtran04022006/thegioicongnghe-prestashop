# Website Thương mại điện tử "Thế Giới Công Nghệ" (PrestaShop 9.2.1)
Đồ án xây dựng website bán lẻ thiết bị công nghệ trên nền tảng **PrestaShop 9.2.1**, theme **`hummingbird`** (có tùy biến `custom.css` và đồng bộ thương hiệu trang quản trị).
Nhóm 1 CNTT K24B
Trần Lê Tiến Thạnh C1240163
Trần Phú Quốc
Nguyễn Văn Toàn
Đặng Hoàng Chí Thái

## Trải nghiệm trực tiếp
- **Website:** https://thegioicongngheshop.id.vn
- **Trang quản trị:** https://thegioicongngheshop.id.vn/admin1 *(tên đăng nhập:thanhtran04022006@gmail.com mật khẩu:Adminthanh1234@)*
- 
## Thành phần lưu trữ
- **Mã nguồn đầy đủ:** Tải file `tgcn.zip` tại mục **Releases** (`v1.0`) của repository này.
- **Cơ sở dữ liệu:** `atgpjoxuhosting_prestashop.sql` (đã chuyển bảng mã sang `utf8mb4_unicode_ci` để tương thích cả MariaDB trên XAMPP lẫn MySQL 8).

## Hướng dẫn triển khai chạy thử trên localhost (XAMPP / Laragon)
1. **Giải nén mã nguồn:** Giải nén `tgcn.zip` vào `C:\xampp\htdocs\tgcn\` *(hoặc `C:\laragon\www\tgcn\`; nếu bên trong có thêm lớp thư mục `public_html` thì dời toàn bộ file bên trong ra ngoài `tgcn\`)*.
2. **Bật extension PHP:** Trong `php.ini`, bỏ dấu `;` trước dòng `extension=intl` (và `gd`, `zip` nếu đang tắt), đảm bảo `mod_rewrite` của Apache đang bật, sau đó khởi động lại Apache.
3. **Nạp cơ sở dữ liệu:** Tạo CSDL `atgpjoxuhosting_prestashop` (collation `utf8mb4_unicode_ci`) trên phpMyAdmin và Import file `atgpjoxuhosting_prestashop.sql`.
4. **Đổi tên miền về localhost:** Chạy đoạn SQL sau trong CSDL `atgpjoxuhosting_prestashop`:

```sql
UPDATE ps_shop_url
SET domain = 'localhost',
    domain_ssl = 'localhost',
    physical_uri = '/tgcn/'
WHERE id_shop_url = 1;

UPDATE ps_configuration
SET value = 'localhost'
WHERE name IN ('PS_SHOP_DOMAIN', 'PS_SHOP_DOMAIN_SSL');

UPDATE ps_configuration
SET value = '0'
WHERE name IN ('PS_SSL_ENABLED', 'PS_SSL_ENABLED_EVERYWHERE');
