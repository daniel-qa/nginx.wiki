https://insights.rytass.com/%E5%AF%A6%E9%9A%9B%E7%90%86%E8%A7%A3-nginx-try-files-409361637081

# 實際理解 nginx try_files

相信眾多的 Back-end Developers 應該都有寫過下面這行經典 Config:
```
try_files $uri /$uri /index.html;
```

透過這行程式我們可以將所有的 HTTP 路由，在目標路徑找不到時，重導向去回應 index.html 的檔案，進而使 SPA 在抓取其路徑進行渲染，並使用 [History API](https://developer.mozilla.org/zh-TW/docs/Web/API/History) 來控制各種頁面的跳轉與資料的傳遞。上述這句大慨就是大部分人對於這個 try_files 指令的認知了。

try_files 只能運行於 server, location 之中，有兩種不同的用法：
```
try_files file ... uri;
try_files file ... =code;
```
其中 file 遵循該 context 中所提供的 root / alias 為根目錄，

往後尋找相對路徑的結果，所以大部分的 SPA 沒有經過特殊設計的情況下，會有這樣的 nginx config:
```
server {
  listen 80;
  server_name yoursite.org;
  root /var/www/yoursite_path;
  
  location / {
    try_files $uri /$uri /index.html;
  }
}
```
也就是說，當一個來自 yoursite.org 的請求，

nginx 會去尋找 /var/www/youtsite_path/$uri 這個檔案是否存在，

如果找不到時回傳 /var/www/youtsite_path/index.html 這個檔案出去。


此外，我們還可以使用第二種用法，指定跳轉到其他的 location 之中。

當我有一個存放圖片的資料夾，並且希望他在找不到時回傳 404 給使用者時，便可以使用：

```
  location /images {
  root /var/www/yoursite_path/images;
  try_files $uri /$uri =404;
}
```

或是我希望當找不到圖片時，自動跳轉到另一台上傳的服務站，也可以透過下面的方法（假設我的服務跑在 127.0.0.1:3000）：
```
location @upload_service {
  proxy_set_header Host $host;
  proxy_pass http://127.0.0.1:3000;/
}
location /images {
  root /var/www/yoursite_path/images;
  try_files $uri /$uri @upload_service;
}
```