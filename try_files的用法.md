[Nginx 的基础内置变量 / Nginx 重写 url 的模式](https://segmentfault.com/a/1190000022499679)

```
rewrite / try_files 指令
rewrite / try_files 都是对 $uri（不包含 $query_string） 进行处理，但 rewrite 会保持原请求 $query_string，try_files 会丢弃，这也是为什么 try_files 重写时，通常都会加上 $query_string。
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


