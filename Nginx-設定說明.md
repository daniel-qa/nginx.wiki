# Nginx 設定說明

* sendfile off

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
* 參考
https://gist.github.com/ashleydw/afd389b1e763d3c1cf1f