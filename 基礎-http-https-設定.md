* Http 和 Https 的設定範例

   [default](https://github.com/daniel-qa/nginx/blob/main/http%20and%20https%20default/default) 

* 基礎 http https 設定

```
server {
    listen 80;
    server_name _;

    root /var/www;
    index index.php index.html index.htm;

    location / {
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
}

```
```
server {
    listen 443;
    server_name _;

    root /var/www;
    index index.php index.html index.htm;

    ssl_certificate /etc/nginx/sites-available/server.crt;
    ssl_certificate_key /etc/nginx/sites-available/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
    }
}
```

```
 # 導向至 HTTPS
  rewrite ^(.*) https://$host$1 permanent;
```

* 自簽憑證

```
# 生成私钥：运行以下命令生成一个私钥：

openssl genrsa -out server.key 2048

这将生成一个名为 server.key 的私钥文件，长度为 2048 位。

# 生成证书签名请求（CSR）：运行以下命令生成一个 CSR：

openssl req -new -key server.key -out server.csr

# 生成自签名证书：运行以下命令生成一个自签名证书：

openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt

此命令将在 365 天内使用您的私钥（server.key）签署您的 CSR（server.csr），并将结果保存到 server.crt 文件中。

```
* [ngx_http_ssl_module](http://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_ciphers)

* Root Directory and Index Files

https://docs.nginx.com/nginx/admin-guide/web-server/serving-static-content/
```
server {
    root /www/data;

    location / {
    }

    location /images/ {
    }

    location ~ \.(mp3|mp4) {
        root /www/media;
    }
}

```

***

Nginx server 和 location 優先順序

http://bigpxuan.blogspot.com/2018/07/nginx-server-location.html

自動補齊
```
listen IP:PORT;

而缺少的部分(不管是缺少IP還是Port號)Nginx會自動使用預設值補齊。
補齊的方式如下

缺少IP
如 listen 80;，Nginx會自動補0.0.0.0，變成 :
listen 0.0.0.0:80;

缺少Port
如 listen 10.1.1.1;，Nginx會自動補80 Port號，變成 :
listen 10.1.1.1:80;

兩個都缺
也就是沒有使用 listen ，nginx會自動補上 listen 0.0.0.0:80;

知道自動補齊的方法後，就可以開始討論選擇server的順序。

首先
Nginx會先檢查 IP:Port 的匹配。
選擇順序為
listen 有指定IP (如 10.1.1.1)
listen 無指定或使用0.0.0.0

第二
比對 server_name
當第一個IP:Port匹配檢查完後，發現有多個符合的結果，才會繼續比對。
選擇順序為
1. 完整比對到server_name，如 server_name www.example.com;
2. server_name前面有 * 符號，如 server_name *.example.com;
3. server_name後面有 * 符號，如 server_name www.*;
4. server_name是正規表示法，如 server_name ~www.example[1-3].com;
5. 全部的server_name都不匹配，此時Nginx會使用 listen 後面有 default_server字樣的
    如 :
    listen 80 default_server;
    server_name _;


Location
location的選擇比較複雜，如果再加上內部重新導向的功能，選擇上更加複雜。
這邊先說明單純的 location 選擇機制。
之所以使用機制這個說法，是因為在選擇的過程中並不像 server 這樣順序往下看。
下面的步驟中，出現 則使用 這個文字，代表Nginx不會再去看其它的 location ，而是選擇這個 location。
首先要介紹這邊會用到的 location種類 :
none - location後面沒有任何特殊符號，如 location /var/www {...}
= - location後面帶 = 符號，如 location = /var/www {...}
^~ - location後面帶 ^~ 符號，如 location ^~ /var/www {...}
~或~* - location後面帶 ~或~* 符號，如 location ~ /var/www {...}


稍為說明一下這些的功能:

none    - 最普通的寫法。
=     - 精確匹配，Client送進來的 URI必須完全一樣。
^~    - 排除正規表示法的匹配，功能等同 none ，可是使用的優先權高於正規表示法
~    - 正規表示法，區分大小寫
~*    - 正規表示法，不區分大小寫

(URI，以 "http://abc.com/image/logo.png" 這個為例，http:// 是 protocol，abc.com 是host_name或server name，/image/logo.png 這個就是 URI)
(在nginx內，$host_name沒有帶Port號，$server_name有帶Port號)

```

* 內部重新導向
```
所謂 "內部重新導向" 就是原本在某一個 location 內處理，
因為設定的語法會跑到其它 location 或再一次進到相同的 location 進行處理。


會發生內部重新導向的狀況主要是有底下幾個語法 :
(執行的優先順序也會照這個順序進行)

rewrite
try_file
index
error_page
```


* try_file

直接尋找檔案或資料夾

```
try_file可以讓Nginx進行一系列的檔案或資料夾的查找，並可在最後放置一個URI讓Nginx進行內部重新導向。
如 : try_file $uri $uri/ /default/error.html;


舉個例子
有一個請求是 /example/default
且設定檔如下

root /var/www/html;
location / {
    try_file $uri $uri/ /default/error.html;
}

location /default {
    index index.html;
}

請求會先進到 "location /" 裡面，並且依序尋找 :
"/var/www/html/example/default" 這個檔案
"/var/www/html/example/default/" 這個資料夾
當上面兩個都找不到時，重新導向到 /default/error.html


!!注意 : 當try_file和rewrite寫在同一個location時，會優先執行rewrite。

如以下設定，Nginx還是會先進行rewrite處理。

root /var/www/html;
location / {
    try_file $uri $uri/ /default/error.html;
    rewrite ^/example/(.*)$ /$1 last;
}

location /default {
    index index.html;
}
```

* index

最後面會加上 index 去搜尋 index檔案，及index資料俠

```
一般 index 是用做當請求的最後一個文字是 "/" 符號時，進行一系列檔案的查找。
如 "/example/default/" 或 最基本的 "/"。

index 也可以包含URI在裡面，如 index index.html /default/index.html，當找不到index.html，就會被內部重新導向到/default。


舉個例子
有一個請求是 /example/default/
且設定檔如下

root /var/www/html;
index index.html /default/index.htm;
location / {
    access_log /var/log/nginx/access.log;
}

location /default {
    access_log /var/log/default.log;
}

請求會先進到 "location /" 裡面，並且依序尋找 :
"/var/www/html/example/default/index.html" 這個檔案
"/var/www/html/default/index.htm" 這個檔案

```
* error_page
```
這個功能是定義當出現錯誤代碼時，要導到那個頁面。

!!注意 : 404 錯誤回傳的網頁大小不能大於512K。


舉個例子
有一個請求是 /example/default
且設定檔如下

root /var/www/html;
index index.html /default/index.htm;
location / {
    error_page 404 /fail/page.html;
}

location /fail {
    access_log /var/log/404.log;
}

請求會先進到 "location /" 裡面，並且尋找 :
"/var/www/html/example/default" 這個檔案

當找不到時，Nginx會產生404錯誤碼，這時會觸發 error_page 404。
被重新導向到 "/fail/page.html"。
```