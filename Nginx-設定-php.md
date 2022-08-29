# Nginx 設定 php
## 最簡易的設置

[default.conf](https://github.com/daniel-qa/nginx/blob/main/php_config/defaut.conf)

* 如果要使用 unix socket，則要修改 php 的 www.conf

* [設定 unix socket.md](https://github.com/daniel-qa/PHP/blob/main/config/%E8%A8%AD%E5%AE%9A%20unix%20socket.md)

***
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
        #fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        fastcgi_pass 127.0.0.1:9000;
    }
 
    location ~ /\.ht {
        deny all;
    }
}
```
其中最關鍵的是 **location ~ \.php$ 中 fastcgi_pass** 這個設定

表示把副檔名為.php的腳本 丟給php7.4-fpm來執行

這樣就能依據自己使用情境來設定哪些腳本要丟給哪個版本的PHP-fpm

## 設置 php網頁有接參數 ( subpath )

要再設定後面的 $args , fastcgi_param
```
...
        location / {
                 try_files $uri $uri/ /index.php$is_args$args;
        }
        location ~ \.php$ {
                 try_files $uri /index.php =404;             
                 fastcgi_pass 127.0.0.1:9000;
                 fastcgi_index index.php;
                 fastcgi_buffers 16 16k;
                 fastcgi_buffer_size 32k;
                 fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                 #fixes timeouts
                 fastcgi_read_timeout 600;
                 include fastcgi_params;
         }         

```
[nginx中fastcgi_params配置参数](https://segmentfault.com/a/1190000009429802)
主要完成的工作是将 Nginx 中的变量翻译成 PHP 中能够理解的变量。


***
# Nginx 預設 default
* nano /etc/nginx/sites-available/default
預設會看到如下的設定
```
server {
    listen 80 default_server;
    listen [::]:80 default_server;
 
    root /var/www/html;
    index index.html index.htm index.nginx-debian.html;
 
    server_name _;
 
    location / {
        try_files $uri $uri/ =404;
    }
}
```


***
* 可能的定檔位置
```
COPY ./laravel.ini /usr/local/etc/php/conf.d
COPY ./xlaravel.pool.conf /usr/local/etc/php-fpm.d/
COPY ./php.ini /usr/local/etc/php/
```