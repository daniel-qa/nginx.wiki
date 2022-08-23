# Nginx 設定說明

* sendfile off

* **try_files** 
```
try_files
语法: try_files file ... uri 或 try_files file ... = code
默认值: 无
```
其作用是按顺序检查文件是否存在，返回第一个找到的文件或文件夹(结尾加斜线表示为文件夹)，如果所有的文件或文件夹都找不到，会进行一个内部重定向到最后一个参数。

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
        fastcgi_split_path_info ^(.+\.php)(/.+)$;        
	fastcgi_pass unix:/run/php/php7.4-fpm.sock; # may also be: 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
	}	
```














***
## 參考
* 設定檔

https://gist.github.com/ashleydw/afd389b1e763d3c1cf1f

* try_files

https://rumenz.com/rumenbiji/nginx-try_files.html