基礎 http https 設定


```
server {
    listen 80;
    server_name localhost;

    location / {
        root /var/www;
        index index.html;
    }
}
```

```
server {
    listen 443 ssl;
    server_name localhost;

    #ssl_certificate /path/to/ssl/certificate;
    #ssl_certificate_key /path/to/ssl/certificate/key;

    location / {
        root /var/www;
        index index.html;
    }
}

```


***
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
```