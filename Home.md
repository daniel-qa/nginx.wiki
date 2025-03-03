
* [基礎 http https 設定](https://github.com/daniel-qa/nginx/wiki/%E5%9F%BA%E7%A4%8E-http-https-%E8%A8%AD%E5%AE%9A)

* [alias設定](https://github.com/daniel-qa/nginx/wiki/alias%E8%A8%AD%E5%AE%9A)

* [Nginx 安裝](https://github.com/daniel-qa/nginx/wiki/Nginx-%E5%AE%89%E8%A3%9D)
* [基礎觀念](https://github.com/daniel-qa/nginx/wiki/%E5%9F%BA%E7%A4%8E%E8%A7%80%E5%BF%B5)

* [Nginx 設定](https://github.com/daniel-qa/nginx/wiki/Nginx-%E8%A8%AD%E5%AE%9A)
  > * [Default Server](https://github.com/daniel-qa/nginx/wiki/Default-Server)
  > * [Nginx 設定檔案上傳大小](https://github.com/daniel-qa/nginx/wiki/Nginx-%E8%A8%AD%E5%AE%9A%E6%AA%94%E6%A1%88%E4%B8%8A%E5%82%B3%E5%A4%A7%E5%B0%8F) 
  > * [Nginx 參數](https://github.com/daniel-qa/nginx/wiki/nginx-%E5%8F%83%E6%95%B8) 
  > * * [正則運算式 regex](https://github.com/daniel-qa/nginx/wiki/%E6%AD%A3%E5%89%87%E9%81%8B%E7%AE%97%E5%BC%8F) 
  > * [SSL 憑證]()
  > * [SSL 證書鍊](https://github.com/daniel-qa/nginx/wiki/SSL-%E8%AD%89%E6%9B%B8%E9%8D%8A)

* [Nginx 設定說明](https://github.com/daniel-qa/nginx/wiki/Nginx-%E8%A8%AD%E5%AE%9A%E8%AA%AA%E6%98%8E#nginx-%E8%A8%AD%E5%AE%9A%E8%AA%AA%E6%98%8E)

* [Nginx 設定連接 Php](https://github.com/daniel-qa/nginx/wiki/Nginx-%E8%A8%AD%E5%AE%9A-php)

* [服務權限設定](https://github.com/daniel-qa/nginx/wiki/%E6%9C%8D%E5%8B%99%E6%AC%8A%E9%99%90%E8%A8%AD%E5%AE%9A)
***

## 設定檔


```
/etc/nginx/sites-enabled
```

*  default.conf
```
default.conf
upstream api {
    server localhost:5000;
    server localhost:5001;
}

server {
    listen 80;
    listen [::]:80;
    server_name SERVER_IP;
    root /home/ryan;

    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    location / {
            proxy_pass http://api/;
    }
}
```

* location
這個 block 非常重要，不過幸好概念還蠻易懂的，它其實就像是 routing 的概念，設定不同的 path 要對應到怎麼樣的設定。上圖的範例 location 後面接的是 /，代表任何路徑都會被這個 block 給接收處理。

（location 後面也是可以吃 regex 的喔，例如：location ~* .(pl|cgi|perl|prl)$ {}）

...

其實 Nginx conf 的設定真的太千變萬化了，絕非一篇文章可以講解完的，因此這邊只列出最最最基本的 block，其他設定讀者可以依照需求再去做查詢囉！

接下來想針對 gzip、https 與 load balancer 這三個例子示範 conf 的撰寫，以簡單的範例加深讀者的印象與理解，也證實 Nginx 的多工與強大。