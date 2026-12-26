# Bài 2 – Định tuyến request đến API Gateway

Nginx lắng nghe trên cổng 80 và định tuyến theo tiền tố đường dẫn.

| Đường dẫn | Dịch vụ nhận yêu cầu |
| --- | --- |
| `/api/`, `/api/products?page=2` | API Gateway tại `127.0.0.1:8080` |
| `/`, `/about`, `/products`, `/api` | Frontend tại `127.0.0.1:3000` |

`proxy_pass` không có phần URI sau địa chỉ upstream, nên Nginx giữ tiền tố `/api/` và chuỗi truy vấn khi chuyển tiếp. Tuyến API giữ giá trị `Host` từ yêu cầu gốc qua `$http_host` và đặt `X-Real-IP` bằng địa chỉ máy kết nối trực tiếp đến Nginx.

## Vì sao cần X-Forwarded-For?

Backend nhận kết nối TCP do Nginx mở, nên địa chỉ của đầu kết nối mà backend thấy là `127.0.0.1` trong cấu hình này. `X-Forwarded-For` mang chuỗi địa chỉ qua các proxy. Biến `$proxy_add_x_forwarded_for` thêm `$remote_addr` vào cuối chuỗi hiện có hoặc tạo chuỗi mới nếu yêu cầu chưa có header này. Nếu thiếu header, backend không có chuỗi địa chỉ đó và địa chỉ TCP vẫn là IP của Nginx. Với cấu hình trên, backend vẫn có thể lấy địa chỉ do Nginx ghi riêng trong `X-Real-IP`. Khi đọc chuỗi `X-Forwarded-For`, backend cần dựa trên danh sách proxy tin cậy vì client có thể tự gửi giá trị đầu vào.

## Áp dụng

Trên Debian hoặc Ubuntu, dùng [default](default) làm cấu hình site tại `/etc/nginx/sites-available/default` và bật site qua `/etc/nginx/sites-enabled/`. Frontend và API Gateway cần lắng nghe trên IPv4 tại các cổng tương ứng.

```sh
sudo nginx -t && sudo systemctl reload nginx
curl -i 'http://localhost/api/products?page=2'
curl -i 'http://localhost/about'
```
