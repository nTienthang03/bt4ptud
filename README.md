# ĐỀ BÀI

## KHAI THÁC N8N ĐỂ TỰ ĐỘNG ĐĂNG BÀI LÊN WORDPRESS

**Môn:** Phát triển ứng dụng với mã nguồn mở - TEE0421  
**Lớp:** 58KTPM  
**Bài tập:** Bài tập 04  
**Deadline:** 23h59 ngày 25/05/2026  

---

# SV THỰC HIỆN

**Họ và tên:** Nguyễn Tiến Thắng
**MSSV:** K225480106058 
**Lớp:** 58KTPM  
link git đề bài : https://github.com/duycop/Developing-applications-with-open-source/blob/main/btvn_04.md

# CÁC BƯỚC THỰC HIỆN BÀI TẬP 4

## 1. Mục tiêu bài tập

Bài tập yêu cầu xây dựng một hệ thống tự động đăng bài lên WordPress bằng n8n.

Luồng hoạt động cuối cùng là:

```text
Người dùng nhắn tin vào Telegram Bot
        ↓
n8n nhận nội dung tin nhắn
        ↓
Google Gemini tạo bài viết HTML/CSS
        ↓
Code JavaScript tách tiêu đề và nội dung
        ↓
WordPress tự động đăng bài
```

---

# PHẦN 1: CÀI ĐẶT DOCKER VÀ CHẠY CÁC SERVICE

## 2. Tạo thư mục bài tập

Trên Ubuntu, tạo thư mục riêng cho bài tập 4:

```bash
mkdir ~/bt4-n8n
cd ~/bt4-n8n
```

Thư mục này dùng để chứa file `docker-compose.yml`.

---

## 3. Tạo file docker-compose.yml

Tạo file:

```bash
nano docker-compose.yml
```

Nội dung file gồm 5 service:

```yaml
services:

  bt4-mariadb:
    image: mariadb:latest
    container_name: bt4-mariadb
    restart: always
    environment:
      TZ: "Asia/Ho_Chi_Minh"
      MARIADB_ROOT_PASSWORD: root123
      MARIADB_DATABASE: bt4wp
      MARIADB_USER: bt4wp
      MARIADB_PASSWORD: bt4pass
    volumes:
      - bt4_mariadb_data:/var/lib/mysql

  bt4-phpmyadmin:
    image: phpmyadmin:latest
    container_name: bt4-phpmyadmin
    restart: always
    ports:
      - "8091:80"
    environment:
      PMA_HOST: bt4-mariadb
      PMA_ARBITRARY: 1
    depends_on:
      - bt4-mariadb

  bt4-wordpress:
    image: wordpress:latest
    container_name: bt4-wordpress
    restart: always
    ports:
      - "8092:80"
    environment:
      TZ: "Asia/Ho_Chi_Minh"
      WORDPRESS_DB_HOST: bt4-mariadb
      WORDPRESS_DB_NAME: bt4wp
      WORDPRESS_DB_USER: bt4wp
      WORDPRESS_DB_PASSWORD: bt4pass
    volumes:
      - bt4_wordpress_data:/var/www/html
    depends_on:
      - bt4-mariadb

  bt4-n8n:
    image: n8nio/n8n:latest
    container_name: bt4-n8n
    restart: always
    ports:
      - "5688:5678"
    environment:
      TZ: "Asia/Ho_Chi_Minh"
      WEBHOOK_URL: https://n8n-bt4.nthangi.id.vn/
      N8N_HOST: n8n-bt4.nthangi.id.vn
      N8N_PROTOCOL: https
      N8N_PORT: 5678
    volumes:
      - bt4_n8n_data:/home/node/.n8n

  bt4-cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: bt4-cloudflared
    restart: always
    command: tunnel --no-autoupdate run --token TOKEN_CLOUDFLARE
    depends_on:
      - bt4-wordpress
      - bt4-phpmyadmin
      - bt4-n8n

volumes:
  bt4_mariadb_data:
  bt4_wordpress_data:
  bt4_n8n_data:
```

Trong đó:

```text
bt4-mariadb      → Cơ sở dữ liệu cho WordPress
bt4-phpmyadmin   → Giao diện quản lý MariaDB
bt4-wordpress    → Website WordPress
bt4-n8n          → Công cụ automation
bt4-cloudflared  → Public website ra Internet
```

---

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/32ef4b2e-e889-4bd0-8b8d-2905672cd947" />


## 4. Lấy token Cloudflare Tunnel

Vào Cloudflare:

```text
Zero Trust → Networks → Tunnels
```

Chọn tunnel:

```text
blog-tunnel
```

Vào phần chạy tunnel bằng Docker, copy token sau `--token`.

Sau đó thay trong file compose:

```yaml
command: tunnel --no-autoupdate run --token TOKEN_CLOUDFLARE
```

bằng token thật.

---

## 5. Chạy Docker Compose

Chạy lệnh:

```bash
docker compose up -d
```

Kiểm tra container:

```bash
docker ps
```

Kết quả phải có đủ:

```text
bt4-mariadb
bt4-phpmyadmin
bt4-wordpress
bt4-n8n
bt4-cloudflared
```

Tất cả phải ở trạng thái `Up`.

---
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/80876959-b773-4ef6-bfdc-6285f3b806ab" />


# PHẦN 2: CẤU HÌNH CLOUDFLARE ROUTE

## 6. Tạo route public cho các service

Trong Cloudflare Tunnel `blog-tunnel`, tạo 3 route:

```text
wp-bt4.nthangi.id.vn
→ http://bt4-wordpress:80
```

```text
pma-bt4.nthangi.id.vn
→ http://bt4-phpmyadmin:80
```

```text
n8n-bt4.nthangi.id.vn
→ http://bt4-n8n:5678
```

Sau đó restart cloudflared:

```bash
docker restart bt4-cloudflared
```

---
<img width="1342" height="720" alt="image" src="https://github.com/user-attachments/assets/2ccfd86d-8e55-4f18-a46c-160dcec1c295" />

## 7. Kiểm tra các đường dẫn

Mở trình duyệt:

```text
https://wp-bt4.nthangi.id.vn
```

```text
https://pma-bt4.nthangi.id.vn
```

```text
https://n8n-bt4.nthangi.id.vn
```

Nếu vào được cả 3 trang là phần Docker + Cloudflare đã hoàn thành.

---

# PHẦN 3: CẤU HÌNH WORDPRESS

## 8. Cài đặt WordPress

Truy cập:

```text
https://wp-bt4.nthangi.id.vn
```

Điền thông tin database:

```text
Database Name: bt4wp
Username: bt4wp
Password: bt4pass
Database Host: bt4-mariadb
Table Prefix: wp_
```

Sau đó tạo tài khoản quản trị WordPress.

Ví dụ:

```text
Username: thang
Password:@Admin123
Email: tienthangws@gmail.com
```

---
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e84b6826-413c-47bb-9c50-4743efd3e505" />


## 9. Kiểm tra database bằng phpMyAdmin

Truy cập:

```text
https://pma-bt4.nthangi.id.vn
```

Đăng nhập:

```text
Username: root
Password: root123
```

Sau khi cài WordPress, database `bt4wp` sẽ xuất hiện các bảng:

```text
wp_posts
wp_users
wp_options
wp_comments
wp_terms
...
```

---

## 10. Tạo Application Password cho n8n

Vào WordPress Admin:

```text
https://wp-bt4.nthangi.id.vn/wp-admin
```

Chọn:

```text
Users → Profile
```

Kéo xuống phần:

```text
Application Passwords
```

Ở ô tên nhập:

```text
n8n
```

Bấm:

```text
Add Application Password
```

WordPress sẽ sinh ra một mật khẩu ứng dụng. Copy mật khẩu này để lát dùng trong n8n.

---

<img width="1342" height="720" alt="image" src="https://github.com/user-attachments/assets/08466df4-0468-4a54-b83d-87a3535a84e4" />


# PHẦN 4: TẠO TELEGRAM BOT

## 11. Tạo bot bằng BotFather

Mở Telegram, tìm:

```text
@BotFather
```

Gửi lệnh:

```text
/newbot
```

Đặt tên bot:

```text
Thang AI Blog
```

Đặt username bot:

```text
thang_ai_blog_bot
```

Username phải kết thúc bằng chữ `bot`.

Sau khi tạo xong, BotFather trả về token dạng:

```text
8842563260:AA...
```

Token này dùng để kết nối Telegram với n8n.

---
<img width="1342" height="720" alt="image" src="https://github.com/user-attachments/assets/edd535d4-3fd7-44f0-8bf3-0362ef2c9ab3" />

## 12. Chat thử với bot

Mở bot:

```text
t.me/thang_ai_blog_bot
```

Nhấn Start và gửi thử:

```text
hello
```

Việc này giúp Telegram kích hoạt bot để n8n nhận được tin nhắn.

---


# PHẦN 5: CẤU HÌNH WORKFLOW TRONG N8N

## 13. Tạo workflow mới

Truy cập:

```text
https://n8n-bt4.nthangi.id.vn
```

Tạo tài khoản admin n8n nếu lần đầu sử dụng.

Sau đó chọn:

```text
Create Workflow
```

---

# NODE 1: TELEGRAM TRIGGER

## 14. Thêm node Telegram Trigger

Thêm node:

```text
Telegram Trigger
```

Cấu hình:

```text
Trigger On: Message
```

Tạo Credential mới và dán token Telegram Bot vào.
<img width="1342" height="720" alt="image" src="https://github.com/user-attachments/assets/cf44b150-3769-40d8-99bf-e42a51b991ef" />

Sau đó bấm:

```text
Execute step
```

Gửi tin nhắn `hello` vào bot Telegram.

Nếu n8n nhận được dữ liệu `message.text` thì Telegram Trigger đã hoạt động.

---

<img width="1920" height="1080" alt="Screenshot (931)" src="https://github.com/user-attachments/assets/9a7b4beb-9323-4219-81c3-8d2ab0c193b8" />


# NODE 2: GOOGLE GEMINI

## 15. Tạo Gemini API Key

Vào:

```text
https://aistudio.google.com/app/apikey
```

Bấm:

```text
Create API Key
```

Copy API key.

---
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/116166cd-3871-4a09-a6e3-47f7711a041d" />


## 16. Thêm node Google Gemini

Thêm node:

```text
Message a model
```

Cấu hình:

```text
Resource: Text
Operation: Message a Model
Model: gemini-3-flash-preview
```

Tạo credential Gemini và dán API key vừa lấy.

---

## 17. Cấu hình Prompt

Trong ô Prompt, chuyển sang Expression và nhập:

```text
{{ $json.message.text }}

Hãy tạo bài viết chuẩn WordPress.
Trả kết quả ở dạng JSON:
{
  "post_title": "...",
  "post_content": "..."
}

post_content phải là HTML + CSS đẹp để đăng lên WordPress.
Không dùng markdown.
```

Ý nghĩa:

```text
{{ $json.message.text }}
```

là nội dung người dùng nhắn vào Telegram Bot.

Gemini sẽ nhận nội dung này làm yêu cầu và tạo bài viết.

---

<img width="1920" height="1080" alt="Screenshot (936)" src="https://github.com/user-attachments/assets/92841019-f459-48f3-9a06-ddd926bc396f" />

# NODE 3: CODE IN JAVASCRIPT

## 18. Thêm node Code

Thêm node:

```text
Code in JavaScript
```

Mục đích của node này là lấy kết quả Gemini trả về, tách ra thành:

```text
title
content
```

Code sử dụng:

```javascript
const rawText = $input.first().json.content.parts[0].text;

const jsonMatch = rawText.match(/\{[\s\S]*\}/);

const cleanData = JSON.parse(jsonMatch[0]);

return [
  {
    json: {
      title: cleanData.post_title,
      content: cleanData.post_content
    }
  }
];
```

Sau khi chạy node Code, kết quả đầu ra có dạng:

```json
{
  "title": "Tiêu đề bài viết",
  "content": "<style>...</style><h1>...</h1><p>...</p>"
}
```

---
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0191e8cd-9efe-4d0b-a780-ae8be4bead1c" />

# NODE 4: WORDPRESS CREATE POST

## 19. Thêm node WordPress

Thêm node:

```text
WordPress
```

Chọn:

```text
Resource: Post
Operation: Create
```

---

## 20. Tạo WordPress Credential

Trong node WordPress, tạo credential mới.

Điền:

```text
WordPress URL: https://wp-bt4.nthangi.id.vn
Username: thang
Password: Application Password đã tạo ở WordPress
Ignore SSL Issues: ON
```

Lưu credential.

---

## 21. Mapping dữ liệu

Ở trường Title, chọn Expression và nhập:

```javascript
{{ $json.title }}
```

Ở trường Content, chọn Expression và nhập:

```javascript
{{ $json.content }}
```

Ở trường Status chọn:

```text
Publish
```

Lưu ý: nếu để chế độ `Fixed`, n8n sẽ đăng nguyên chữ `{{ $json.title }}`. Vì vậy phải chuyển sang `Expression`.

---

# PHẦN 6: KẾT NỐI CÁC NODE

## 22. Nối các node theo thứ tự

Workflow hoàn chỉnh:

```text
Telegram Trigger
        ↓
Message a model
        ↓
Code in JavaScript
        ↓
Create a post
```

---
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d8334113-e17d-4017-89cd-d0a0ae997ee7" />


## 23. Test workflow

Bấm:

```text
Execute Workflow
```

Sau đó gửi tin nhắn Telegram:

```text
Viết bài giới thiệu về du lịch Sa Pa
```

Nếu thành công, các node sẽ báo màu xanh.

Vào WordPress:

```text
https://wp-bt4.nthangi.id.vn
```

hoặc:

```text
https://wp-bt4.nthangi.id.vn/wp-admin/edit.php
```

sẽ thấy bài viết mới được tạo.

---

# PHẦN 7: PUBLISH WORKFLOW

## 24. Bật workflow chạy tự động

Ở góc trên bên phải n8n, bật trạng thái:

```text
Published
```

Sau khi bật, workflow sẽ tự chạy khi Telegram Bot nhận tin nhắn mới.

---

## 25. Test tự động

Mở Telegram bot:

```text
t.me/thang_ai_blog_bot
```

Gửi tin nhắn:

```text
Viết bài về trí tuệ nhân tạo AI
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/89a69d57-0765-47fd-ac88-928f39273a51" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/36997c49-4a04-47a0-8744-18786446baee" />


Hệ thống sẽ tự động:

```text
Nhận tin nhắn Telegram
→ Gửi sang Gemini
→ Tạo HTML/CSS
→ Tách title/content bằng JavaScript
→ Đăng bài lên WordPress
```

---
<img width="1920" height="1080" alt="Screenshot (957)" src="https://github.com/user-attachments/assets/1b9e7c4f-a59c-411d-a90d-994cf448f768" />


# PHẦN 8: KẾT QUẢ ĐẠT ĐƯỢC

Sau khi hoàn thành, hệ thống có các chức năng:

```text
1. Người dùng có thể chat với Telegram Bot.
2. Nội dung chat được gửi vào n8n.
3. Google Gemini nhận nội dung chat làm prompt.
4. Gemini sinh bài viết có tiêu đề và nội dung HTML/CSS.
5. Node JavaScript xử lý JSON đầu ra.
6. Node WordPress tự động tạo bài viết mới.
7. Bài viết được publish trực tiếp trên website WordPress.
```

---
<img width="1117" height="606" alt="image" src="https://github.com/user-attachments/assets/92c7746f-ecab-4daa-92f2-2381bd515dc7" />

# PHẦN 9: CÁC LINK SỬ DỤNG

```text
WordPress:
https://wp-bt4.nthangi.id.vn
```

```text
phpMyAdmin:
https://pma-bt4.nthangi.id.vn
```

```text
n8n:
https://n8n-bt4.nthangi.id.vn
```

```text
Telegram Bot:
https://t.me/thang_ai_blog_bot
```

---

# PHẦN 10: NHẬN XÉT

Qua bài tập này, em đã biết cách triển khai một hệ thống tự động hóa hoàn chỉnh bằng mã nguồn mở. Cụ thể, em đã sử dụng Docker Compose để chạy nhiều service gồm MariaDB, phpMyAdmin, WordPress, n8n và Cloudflared. Em cũng biết cách public các service nội bộ ra Internet bằng Cloudflare Tunnel.

Ngoài ra, em đã biết cách tạo bot Telegram bằng BotFather, kết nối bot với n8n, sử dụng Google Gemini API để sinh nội dung bài viết, xử lý dữ liệu JSON bằng JavaScript và tự động đăng bài lên WordPress thông qua Application Password.

Kết quả cuối cùng là hệ thống cho phép người dùng chỉ cần nhắn nội dung vào Telegram Bot, sau đó AI tự tạo bài viết và đăng trực tiếp lên website WordPress.
