# nginx下設定上傳檔案大小

* Nginx配置更改 
```
如果上傳檔案時超過了nginx限制，就會返回一個“413 Request Entity Too Large”的錯誤
我們只要更改nginx的配置檔案“nginx.conf”即可
在http{}中新增一個 client_max_body_size 20m; 配置項；
```