
## 解釋try_files $uri $uri/ /index.php$is_args$args;
```
語法： try_files 【$uri 】 【 $uri/ 】 參數
如：
try_files $uri $uri/ /index.php$is_args$args 或 try_files $uri $uri/ = 404

$uri 是請求文件的路徑
$uri/ 事請求目錄的路徑

參數: $uri
解釋: 表示當前請求的URI,不帶任何參數
訪問: curl http://test.wanglei.com/192.168.1.200?a=10 -I
返回: "/192.168.1.200"

原理:
(1)、當location匹配到以後，如 www.123.com/example 配置為 try_files $uri = 404
他只會在發布目錄裏邊找examplt這個文件，（因為你只配置了$uri)

(2)、當你訪問 www.123.com/example 配置為 try_files $uri/ = 404 他會在發布目錄裏邊尋找example 這個目錄，
    （因為只配置了$uri/ ）

(3)、當你的配置為 try_files $uri $uri/ = 404 ，訪問 www.123.com/example 的時候 會先在發布目錄裏邊找example這個文件，
     如果沒有的話 就在尋找example這個目錄。
     在try_files 尋找完以後不會跳出location，而是往下執行，如果後邊沒有需要執行的，就會返回給客戶端

(4)、當try_files 找不到文件時，內部會將這次請求重定向到最後一個參數，所以最後一個參數必須存在， 
     try_files $uri $uri/ = 404 這個配置，當你訪問 www.123.com/example 時找不到example文件或目錄的時候，
     就會重定向到最後一個參數，就是 =404 ，當然也可以指向到其他的location，等等

(5)、/index.php$is_args$args

      $is_args 解釋: 表示請求中的URL是否帶參數,如果帶參數,$is_args值為"?"。
      如果不帶參數,則是空字符串 訪問: curl http://test.wanglei.com/192.168.1.200?a=10 -I 返回: "?"
      訪問: curl http://test.wanglei.com/192.168.1.200 -I 返回: ""

     參數: $args -----只接收參數
     解釋: HTTP請求中的完整參數。
     訪問: curl http://test.wanglei.com/192.168.1.200?a=10 -I
     返回: "a=10"

     有參數的話 就變成了 /index.php?a=10     //這樣就能訪問了。
```
```
現在解釋自己的配置：如下

server{
listen 80;
server_name example.123.cn;
index index.html index.htm index.php;
root /alidata/txall/callback/web;

location / {
root /alidata/txall/123/web;
index index.html index.php index.htm;
try_files $uri $uri/ /index.php$is_args$args;
}
location ~ .php$ {
fastcgi_pass 127.0.0.1:9000;
fastcgi_index index.php;
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
include fastcgi_params;
}

定義到了 /alidata/txall/123/web。web裏邊有index.php,
當我訪問 example.123.cn/index 的時候，
try_files 會在web下找是否有index文件和目錄（因為配置了 $uri 和 $uri/ ), 
很顯然web目錄裏邊沒有，所以就把index當成了參數，
所以原來的 example.123.cn/index 就變成了 

==> example.123.cn/index.php?index

```
***
## fastcgi_split_path_info与传递PATH_INFO
```
fastcgi_split_path_info ^(.+\.php)(/.*)$;
fastcgi_param  PATH_INFO $fastcgi_path_info;
```
PHP的很多框架里面都是通过获取$_SERVER['PATH_INFO']处理路由 , 这个变量是通过nginx传递过来的 , 我们在nginx中经常见到下面两句

fastcgi_split_path_info ^(.+\.php)(/.*)$;
fastcgi_param  PATH_INFO $fastcgi_path_info;

这两句是什么意思呢?

nginx默认获取不到PATH_INFO的值，得通过fastcgi_split_path_info指定定义的正则表达式来获取值

^(.+\.php)(/.*)$; 这个正则表达是有两个小括号 , 也就是有两个捕获

第二个捕获到的值会自动重新赋值给$fastcgi_path_info变量。

第一个捕获的值会重新赋值给$fastcgi_script_name变量。

如果访问 /index.php/test ,第二个捕获的是/test $fastcgi_path_info就是/test,因此就会把/test传递给php的$_SERVER['PATH_INFO']
***


[Nginx 的基础内置变量 / Nginx 重写 url 的模式](https://segmentfault.com/a/1190000022499679)

```
rewrite / try_files 指令
rewrite / try_files 都是对 $uri（不包含 $query_string） 进行处理，
但 rewrite 会保持原请求 $query_string，try_files 会丢弃，
这也是为什么 try_files 重写时，通常都会加上 $query_string。
```

```
 # 但必须得加上 $is_args$query_string，否则 $_GET 就空了
 try_files $uri $uri/ /index.php$is_args$query_string;
```

## 例子 1
```
location / {
             try_files $uri $uri/ /index.php?$query_string;
}
```
先找有沒有對應 **$uri** 的文件名稱，沒有，則再找有沒有對應的目錄 **$uri/**

再沒有的話，就會導到根目錄下的 **index.php**

```
当用户请求 http://localhost/example 时，这里的 $uri 就是 /example。try_files 会到硬盘里尝试找这个文件。
如果存在名为 /$root/example（其中 $root 是项目代码安装目录）的文件，就直接把这个文件的内容发送给用户。 
显然，目录中没有叫 example 的文件。然后就看 $uri/，增加了一个 /，也就是看有没有名为 /$root/example/ 的目录。 
又找不到，就会 fall back 到 try_files 的最后一个选项 /index.php，发起一个内部 “子请求”，
也就是相当于 nginx 发起一个 HTTP 请求到 http://localhost/index.php。 
```

## 例子 2
```
loaction / {

try_files $uri @apache
}

loaction @apache{

proxy_pass http://127.0.0.1:88

include aproxy.conf

}
```
try_files方法让Ngxin尝试访问后面得$uri链接，并进根据@apache配置进行内部重定向。

当然try_files也可以以错误代码赋值，如try_files /index.php = 404 @apache，则表示当尝试访问得文件返回404时，根据@apache配置项进行重定向。

























***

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


