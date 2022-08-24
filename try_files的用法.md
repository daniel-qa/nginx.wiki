```
nginx 裏邊 try_files的用法
核心作用：可以替代rewrite
作用域： server 、location
沒有默認值
語法： try_files 【$uri 】 【 $uri/ 】 參數
如：
try_files $uri $uri/ /index.php$is_args$args 或 try_files $uri $uri/ = 404

$uri 是請求文件的路徑
$uri/ 事請求目錄的路徑

```


***
```
try_files $uri $uri/ /index.php?$args;
或者
try_files $uri $uri/ /index.php?$query_string;
```