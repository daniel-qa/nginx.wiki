# Nginx 設定

*設定 Nginx 轉發請求

目前我們的 Nginx 是根據 /etc/nginx/nginx.conf 這個預設設定檔在執行，

比較好的做法是把這個檔案裡的 server 區段註解掉，

然後讓同樣這個檔案裡的 include /etc/nginx/conf.d/*.conf; 引入其他設定。

所以首先，先打開預設的設定檔
```
nano /etc/nginx/nginx.conf
```
然後把 server 區段用井號（#）註解掉

```
#    server {
#        listen       80;
#        listen       [::]:80;
#        server_name  _;
#        root         /usr/share/nginx/html;
#
#        # Load configuration files for the default server block.
#       include /etc/nginx/default.d/*.conf;
#
#        error_page 404 /404.html;
#        location = /404.html {
#        }
#
#        error_page 500 502 503 504 /50x.html;
#        location = /50x.html {
#        }
#    }
```

接著，在 /etc/nginx/conf.d/ 資料夾底下，新增屬於我們 API 專案的設定檔
```
sudo touch /etc/nginx/conf.d/ironman.conf
```
再用 vim 打開這個檔案，加入下列設定
```
server {
    listen        80;
    server_name   example.com *.example.com;
    root /var/www;
    index index.php index.html index.htm;
    
    location / {
        proxy_pass         http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection keep-alive;
        proxy_set_header   Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```
存檔之後用 sudo nginx -t 指令測試設定檔有沒有問題。沒有問題的話就能用 

sudo nginx -s reload 讓 Nginx 重新載入設定檔
***
## Nginx + PHP 設定
```

server {

    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    # For https
    # listen 443 ssl default_server;
    # listen [::]:443 ssl default_server ipv6only=on;
    # ssl_certificate /etc/nginx/ssl/default.crt;
    # ssl_certificate_key /etc/nginx/ssl/default.key;

    server_name www.teammodel.org;
    root /var/www/teammodel;
    index index.php index.html index.htm;

    client_max_body_size 102480M;
    keepalive_timeout 120;

    location / {
         try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ \.php$ {
        try_files $uri /index.php =404;
        fastcgi_pass php-upstream;
        fastcgi_index index.php;
        fastcgi_buffers 16 16k;
        fastcgi_buffer_size 32k;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        #fixes timeouts
        fastcgi_read_timeout 600;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }

    
    error_log /var/log/nginx/teammodel_error.log;
    access_log /var/log/nginx/teammodel_access.log;
}

```