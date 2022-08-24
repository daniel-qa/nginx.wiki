* 設定檔路徑

nginx 的設定檔名為 ngix.conf，會依據安裝方式導致被放置的路徑不同，可以透過 nginx -t 來查詢

```
nginx -t

* 確保以超級用戶身份運行測試。

sudo nginx -t

# nginx: the configuration file /usr/local/etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /usr/local/etc/nginx/nginx.conf test is successful
# 表示設定檔路徑為 /usr/local/etc/nginx/nginx.conf
```
* 主要的設定
```
# Nginx 設定主檔
/usr/local/etc/nginx/nginx.conf
# 預設主機的配置
/usr/local/etc/nginx/conf.d/default.conf
# log文檔位置
/usr/local/var/log/nginx
```
* 編寫文件

這邊以基本的 HTML 作為教學
基礎樣貌會以這樣貌為主，通常我會以預設主機的配置去指定的HTML
default.conf預設的格式會以http、server、location去做巢狀描述：
```
http{
    ...
    server{
        ...
        location{
            ...
        }
    }
}
```
* 本地測試

快速啟動 [http://localhost:80/](http://localhost/)

> * default.conf

```
server{
    listen       80;
    server_name  localhost;
    location / {
        # 實際的檔案位置
        # root   /usr/share/nginx/html;
        root /var/www; 
        # 預設首頁檔名
        index  index.html index.htm;
    }

    # 網頁發生錯誤轉導頁面 處理
    error_page  404              /404.html;
    error_page   500 502 503 504  /50x.html;
    location = /50x.html { 
        root /var/www; 
    }
}
```

* 如果没有以下4行，laravel将只能访问首页，其他页面都是404
```
       try_files $uri $uri/ index.php?$query_string;

       if (!-e $request_filename){

           rewrite ^/(.*) index.php last;

       }
```