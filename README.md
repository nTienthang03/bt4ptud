# bt4ptud

* Domain: `nthangi.id.vn`
* WP: `wp.nthangi.id.vn`
* PMA: `pma.nthangi.id.vn`
* n8n: `n8n.nthangi.id.vn`
* WordPress port: `8082`
* phpMyAdmin port: `8081`
* n8n port: `5678`

## BƯỚC 1 — Vào thư mục project

SSH vào Ubuntu rồi:

```bash
cd ~
mkdir bt4-n8n
cd bt4-n8n
```

---

## BƯỚC 2 — Tạo `docker-compose.yml`

```bash
nano docker-compose.yml
```

Dán file này (đúng yêu cầu đề):

```yaml
version: '3.9'

services:

  mariadb:
    image: mariadb:latest
    container_name: mariadb
    restart: always
    environment:
      TZ: "Asia/Ho_Chi_Minh"
      MARIADB_ROOT_PASSWORD: root123
      MARIADB_DATABASE: wpuser
      MARIADB_USER: wpuser
      MARIADB_PASSWORD: wp123
    command: --default-time-zone='+07:00'
    volumes:
      - mariadb_data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    restart: always
    ports:
      - "8081:80"
    environment:
      PMA_HOST: mariadb
      PMA_ARBITRARY: 1
    depends_on:
      - mariadb

  wordpress:
    image: wordpress:latest
    container_name: wordpress
    restart: always
    ports:
      - "8082:80"
    environment:
      TZ: "Asia/Ho_Chi_Minh"
      WORDPRESS_DB_HOST: mariadb
      WORDPRESS_DB_NAME: wpuser
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wp123
    depends_on:
      - mariadb
    volumes:
      - wordpress_data:/var/www/html

  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      TZ: "Asia/Ho_Chi_Minh"
      WEBHOOK_URL: https://n8n.nthangi.id.vn/
      N8N_HOST: n8n.nthangi.id.vn
      N8N_PROTOCOL: https
      N8N_PORT: 5678
    volumes:
      - n8n_data:/home/node/.n8n

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: always
    command: tunnel --no-autoupdate run --token TOKEN_CLOUDFLARE

volumes:
  mariadb_data:
  wordpress_data:
  n8n_data:
```

Lưu:

```text
Ctrl + O
Enter
Ctrl + X
```

---

## BƯỚC 3 — Chạy Docker

```bash
docker compose up -d
```

Kiểm tra:

```bash
docker ps
```

Phải thấy:

```text
mariadb
wordpress
phpmyadmin
n8n
cloudflared
```

**STATUS phải là Up**, không restart liên tục.

📸 **CHỤP ẢNH 1:** `docker ps`

---

## BƯỚC 4 — Cloudflare Tunnel

Mở Cloudflare Dashboard:

### Zero Trust

→ Networks
→ Tunnels
→ chọn tunnel của bạn

### Public Hostnames / Routes

Thêm:

### WordPress

Subdomain:

```text
wp
```

Domain:

```text
nthangi.id.vn
```

Service:

```text
http://localhost:8082
```

Save

---

### phpMyAdmin

Subdomain:

```text
pma
```

Service:

```text
http://localhost:8081
```

Save

---

### n8n

Subdomain:

```text
n8n
```

Service:

```text
http://localhost:5678
```

Save

📸 **CHỤP ẢNH 2:** các route cloudflare

---

## BƯỚC 5 — Mở phpMyAdmin

Vào:

```text
https://pma.nthangi.id.vn
```

Login:

```text
user: root
pass: root123
```

Bạn sẽ thấy **database wpuser chưa có bảng**

📸 **CHỤP ẢNH 3:** DB rỗng

---

## BƯỚC 6 — Cài WordPress

Mở:

```text
https://wp.nthangi.id.vn
```

Điền:

Database Name:

```text
wpuser
```

Username:

```text
wpuser
```

Password:

```text
wp123
```

Database Host:

```text
mariadb
```

Prefix:

```text
wp_
```

Tiếp tục setup.

Tạo:

```text
username: admin
password: (tự đặt)
email: email thật
```

📸 **CHỤP ẢNH 4:** wp-admin

---

## BƯỚC 7 — Kiểm tra DB có bảng

Quay lại:

```text
https://pma.nthangi.id.vn
```

Mở DB `wpuser`

Bạn sẽ thấy:

```text
wp_posts
wp_users
wp_options
...
```

📸 **CHỤP ẢNH 5:** bảng DB WordPress

---

## BƯỚC 8 — Tạo 2 bài viết thủ công

Trong:

```text
/wp-admin
```

### Bài 1

Giới thiệu bản thân

Có:

* thông tin cá nhân
* sở thích
* ảnh/video nếu muốn

### Bài 2

Kiến thức học được môn mã nguồn mở

Ví dụ:

* Docker
* WordPress
* MariaDB
* Cloudflare Tunnel
* n8n
* automation

📸 **CHỤP ẢNH 6:** 2 bài viết

---

## BƯỚC 9 — Vào n8n

Mở:

```text
https://n8n.nthangi.id.vn
```

Tạo account admin.

Điền email thật.

---

### License key

Bấm:

```text
Send me a License key
```

Điền thông tin.

Check mail.

Copy key.

Vào:

```text
Settings
→ Usage and Plan
→ Enter Activation Key
```

Paste key.

Nếu đúng sẽ hiện:

```text
Your Registered Community Edition has been successfully activated
```

📸 **CHỤP ẢNH 7:** activated

---

## BƯỚC 10 — Tạo Telegram Bot

Telegram:

Chat:

```text
@BotFather
```

Gõ:

```text
/newbot
```

Đặt:

Tên bot

Ví dụ:

```text
ThangAIWPBot
```

username bot:

```text
thang_ai_wp_bot
```

BotFather trả về token.

Ví dụ:

```text
123456:ABCDEF
```

**Copy token**

---

### Quan trọng

Mở bot mới vừa tạo.

Chat thử:

```text
hello
```

Bước này bắt buộc.

📸 **CHỤP ẢNH 8:** bot telegram

---

## BƯỚC 11 — Tạo workflow n8n

Home:

```text
Create Workflow
```

---

### Node 1: Telegram Trigger

Search:

```text
Telegram Trigger
```

Chọn:

```text
On Message
```

Credential:

```text
Set up credential
```

Paste token bot.

Test node.

Bạn chat bot sẽ thấy data hiện ra.

📸 **CHỤP ẢNH 9**

---

## BƯỚC 12 — Google Gemini

Search:

```text
Google Gemini
```

Chọn:

```text
Message a Model
```

---

### API KEY

Mở:

```text
https://aistudio.google.com/api-keys
```

Create API key.

Paste vào n8n.

---

Prompt:

```text
{{ $json.message.text }}

Hãy tạo bài viết blog bằng HTML+CSS.
Trả về JSON duy nhất theo format:

{
"post_title":"",
"post_content":""
}

post_content phải là HTML sạch để đăng WordPress.
Không markdown.
```

Bật:

```text
Output content as JSON
```

### Option nên dùng:

**System Message**

Dùng:

```text
Bạn là AI chuyên viết bài WordPress chuẩn SEO.
Luôn trả về JSON hợp lệ.
```

📸 **CHỤP ẢNH 10**

---

## BƯỚC 13 — Code JS Node

Add:

```text
Code
```

Language:

```text
JavaScript
```

Dán:

```javascript
const rawText =
$input.first().json.content.parts[0].text;

const cleanData = JSON.parse(rawText);

return {
  title: cleanData.post_title,
  content: cleanData.post_content
};
```

Execute previous node để test.

📸 **CHỤP ẢNH 11**

---

## BƯỚC 14 — WordPress Node

Add:

```text
WordPress
```

Chọn:

```text
Create a Post
```

---

### Tạo mật khẩu ứng dụng WP

Mở:

```text
https://wp.nthangi.id.vn/wp-admin
```

Users
→ Profile

Cuối trang:

```text
Application Password
```

Tên:

```text
n8n
```

Add.

Copy password 24 ký tự.

---

### Credential n8n

URL:

```text
https://wp.nthangi.id.vn
```

Username:

```text
admin
```

Password:

```text
(mật khẩu ứng dụng)
```

Bật:

```text
Ignore SSL Issues
```

---

### Mapping field

Title:

kéo:

```text
title
```

Content:

kéo:

```text
content
```

Status:

```text
Publish
```

📸 **CHỤP ẢNH 12**

---

## BƯỚC 15 — Publish workflow

Góc phải trên:

```text
Publish
```

---

## BƯỚC 16 — Test thật

Telegram bot:

Gửi:

```text
Viết bài giới thiệu ngành công nghệ thông tin
```

n8n sẽ:

```text
Telegram
→ Gemini
→ Code JS
→ WordPress
```

Sau đó:

F5 WordPress

Sẽ thấy bài mới.

📸 **CHỤP ẢNH 13:** bài auto đăng

📸 **CHỤP ẢNH 14:** workflow chạy xanh thành công
