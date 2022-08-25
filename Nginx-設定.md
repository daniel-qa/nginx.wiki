http://nginx.org/en/docs/beginners_guide.html (官方說明)
# Nginx 設定

* 設定 Nginx 轉發請求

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

### nginx 与 php-fpm 通信的两种方式

在 linux 中，nginx 服务器和 php-fpm 可以通过 **tcp socket 和 unix socket** 两种方式实现。

**unix socket** 是一种终端，可以使同一台操作系统上的两个或多个进程进行数据通信。

这种方式需要再 nginx 配置文件中填写 **php-fpm 的 pid 文件位置**，效率要**比 tcp socket 高**。

**tcp socket 的优点是可以跨服务器**，当 nginx 和 php-fpm 不在同一台机器上时，只能使用这种方式。

windows 系统只能使用 tcp socket 的通信方式

* 1. tcp socket：tcp socket 通信方式，

 需要在 nginx 配置文件中填写 php-fpm 运行的 ip 地址和端口号。
```
location ~ \.php$ {

include fastcgi_params;

fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;;

fastcgi_pass 127.0.0.1:9000;

fastcgi_index index.php;

}
```




```

server {

    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;  

    server_name localhost;
    root /var/www;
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