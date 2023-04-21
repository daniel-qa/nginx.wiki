http://nginx.org/en/docs/beginners_guide.html (官方說明)
# Nginx 設定

* [監聽 443 及 https](https://github.com/daniel-qa/nginx/wiki/%E7%9B%A3%E8%81%BD-443-%E5%8F%8A-https)

* [nginx下設定上傳檔案大小](https://github.com/daniel-qa/nginx/wiki/Nginx-%E8%A8%AD%E5%AE%9A%E6%AA%94%E6%A1%88%E4%B8%8A%E5%82%B3%E5%A4%A7%E5%B0%8F)
* [nginx 參數]()
* php 7.4 位置 :  

**/usr/local/etc/php**

**/usr/local/etc/php-fpm.d**

* root 設定完，後面接著設定 index.php
```
 root /var/www/blog/public;
 index index.php index.html index.htm;
```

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
```
主要透過 fastcgi_pass 的設定
```
### nginx 与 php-fpm 通信的两种方式

在 linux 中，nginx 服务器和 php-fpm 可以通过 **tcp socket 和 unix socket** 两种方式实现。

**unix socket** 是一种终端，可以使同一台操作系统上的两个或多个进程进行数据通信。

这种方式需要再 nginx 配置文件中填写 **php-fpm 的 pid 文件位置**，效率要**比 tcp socket 高**。

**tcp socket 的优点是可以跨服务器**，当 nginx 和 php-fpm 不在同一台机器上时，只能使用这种方式。

windows 系统只能使用 tcp socket 的通信方式

#### 1. tcp socket：tcp socket 通信方式，

 需要在 nginx 配置文件中填写 php-fpm 运行的 ip 地址和端口号。
```
location ~ \.php$ {

include fastcgi_params;

fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;;

fastcgi_pass 127.0.0.1:9000;

fastcgi_index index.php;

}
```
#### 2. unix socket：unix socket 通信方式，

需要在 nginx 配置文件中填写 php-fpm 运行的 pid 文件地址。

```

//service php-fpm start生成.sock文件

location ~ \.php$ {

include fastcgi_params;

fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;;

fastcgi_pass unix:/var/run/php5-fpm.sock;

fastcgi_index index.php;

}
```

php-fpm 的运行端口号和 socket 文件的地址都是在 php-fpm.conf 中配置的。

php-fpm.conf 文件在 php 安装文件的 /etc 目录下，

比如你的 php 安装在 /opt/php 目录，则应该是 /opt/php/php-fpm.conf。

( 也有可能在  /usr/local/etc/ ，但主設定會在 php-fpm.d/ 目錄下)

要打開 unix socket ，要先設定 www.conf
```

listen = 127.0.0.1:9000  # 預設

listen = /var/run/php-fpm.sock
```

php-fpm 的 listen 指令可以通过五种方式处理 FastCGI 请求，分别是：

1. ipv4: 端口号

2. ipv6: 端口号

3. port 相当于 0.0.0.0:port，本机所有 ipv4 对应的端口号

4. [::]:port，包括 ipv4 和 ipv6

5. unix socket 文件


直接配置使用 unix socket 文件之后，会遇到 access deny 的问题，由于 socket 文件本质上还是一个文件，

存在权限控制问题，默认由 root 用户创建，因此 nginx 进程无权限访问，应该配置如下命令：

```

; Set permissions for unix socket, if one is used. In Linux, read/write

; permissions must be set in order to allow connections from a web server. Many

; BSD-derived systems allow connections regardless of permissions.

; Default Values: user and group are set as the running user

; mode is set to 0660

listen.owner = www

listen.group = www

listen.mode = 0660
```