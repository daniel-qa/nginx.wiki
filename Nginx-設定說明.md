# Nginx 設定說明

* sendfile off

* 直接輸出 log 在銀幕
```
    # Add stdout logging
    error_log /dev/stdout info;
    access_log /dev/stdout;
```


* **try_files** 
```
try_files
语法: try_files file ... uri 或 try_files file ... = code
默认值: 无
```
**其作用是按顺序检查文件是否存在，返回第一个找到的文件或文件夹**(**结尾加斜线表示为文件夹**)，如果所有的文件或文件夹都找不到，会进行一个内部重定向到最后一个参数。

```
实例1
try_files 会根据index指令指示的文件,设置内部指向

root /web;
location / {
     index index.php index.html;
     try_files  /static/ $uri $uri/ @callbak;
}
```

nginx 会依次查找 /static/index.php, /static/index.html, /web/$uri 文件,/web/$uri/目录. 前面一旦找到存在的相应文件,则立即返回文件内容。都找不到内部重定向到 [@callbak](https://github.com/callbak)处理

[@callbak](https://github.com/callbak)可以是一个文件,也可以是一个状态码( =404 )


## location 設定
* php 設定
```
	location ~* \.php$ {
        try_files $uri = 404;
        # try_files $uri /index.php =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;        
	fastcgi_pass unix:/run/php/php7.4-fpm.sock; # may also be: 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
	}	
```
***
## 常見錯誤

### 错误1
try_files 按顺序检查文件是否存在，返回第一个找到的文件，至少需要两个参数，但最后一个是内部重定向也就是说和rewrite效果一致，前面的值是相对$document_root的文件路径。也就是说参数的意义不同，甚至可以用一个状态码 (404)作为最后一个
参数。如果不注意会有死循环造成500错误。
```
location ~.*\.(gif|jpg|jpeg|png)$ {
        root /web/www;
        try_files /static/$uri $uri;
}
```
原意图是访问http://example.com/test.jpg 时先去检查/web/www/static/test.jpg是否存在，不存在就取/web/www/test.jpg
但由于最后一个参数是一个内部重定向，所以并不会检查/web/www/test.jpg是否存在，只要第一个路径不存在就会重新向然后再进入这个location造成死循环。结果出现500 Internal Server Error
```
location ~.*\.(gif|jpg|jpeg|png)$ {
        root /web/www;
        try_files /static/$uri $uri 404;
}
```
这样才会先检查/web/www/static/test.jpg是否存在，不存在就取/web/www/test.jpg再不存在则返回404 not found

***
## 參考
* 設定檔

https://gist.github.com/ashleydw/afd389b1e763d3c1cf1f

* try_files

https://rumenz.com/rumenbiji/nginx-try_files.html

