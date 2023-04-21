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
```