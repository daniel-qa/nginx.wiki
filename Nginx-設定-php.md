# Nginx 設定 php

```
server {
    listen 80 default_server;
    listen [::]:80 default_server;
 
    root /var/www/html;
    index index.php index.html index.htm index.nginx-debian.html;
 
    server_name _;
 
    location / {
        try_files $uri $uri/ =404;
    }
 
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php7.1-fpm.sock;
    }
 
    location ~ /\.ht {
        deny all;
    }
}
```
其中最關鍵的是location ~ \.php$ 中 fastcgi_pass 這個設定

表示把副檔名為.php的腳本 丟給php7.1-fpm來執行

這樣就能依據自己使用情境來設定哪些腳本要丟給哪個版本的PHP-fpm

以下的範例便是不同domain丟給不同版本的php-fpm (注意default_server只能有一個)：