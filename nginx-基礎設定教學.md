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