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

參數: $uri
解釋: 表示當前請求的URI,不帶任何參數
訪問: curl http://test.wanglei.com/192.168.1.200?a=10 -I
返回: "/192.168.1.200"

```


***
```
try_files $uri $uri/ /index.php?$args;
或者
try_files $uri $uri/ /index.php?$query_string;
```