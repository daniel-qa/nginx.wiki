# alias設定

* **location** : 是 url

* **alias** : 是實體檔案位置

* **try_files** : "$uri" 是網址，/index.php 是 web root 的相對路徑

```
root /var/www/ies3/public;


location / {
    try_files $uri /index.php$is_args$args;
}

/index.php 將會對應到 /var/www/app/public/index.php 的實體位置
```



> 當使用者訪問 /app/js 時，伺服器會從 /var/www/app/public/js 提供檔案。

***

* try file

> 裡面就算是相對 web/root的目錄，還是要用 alias 名稱

```
  try_files $uri/ies3 $uri/ies3/ /ies3/index.php?$query_string;

```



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


* target_fastcgi_script_name 

> target_fastcgi_script_name ,是相對 WEB ROORT 的檔案路徑，不是 url

```
 set $target_fastcgi_script_name $fastcgi_script_name;
        if ($target_fastcgi_script_name ~ ^/ies3/(.*)$) {
                set $target_fastcgi_script_name /$1;
        }
```

