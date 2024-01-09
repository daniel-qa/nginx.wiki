# alias設定

* **location** : 是 url

* **alias** : 是實體檔案位置

* **try_files** : "/" 開頭的，是實體資料夾目錄，"$uri" 是網址


> 當使用者訪問 /app/js 時，伺服器會從 /var/www/app/public/js 提供檔案。

### ex
```
root /var/www/app/public;
index index.php index.html index.htm;

location /app/js {
    alias /var/www/app/public/js;
}

location /app/css {
    alias /var/www/app/public/css;
}

location / {
    try_files $uri /index.php$is_args$args;
}
```

