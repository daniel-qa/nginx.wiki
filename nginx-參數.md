# Nginx 參數

* 了解 document_root、$realpath_root 和$request_filename



* **前言**

>像這類 X 開頭的 HTTP header 一開始都是要用來實驗看看是不是真的能增加安全性，後來因為逐漸普及也不能再隨便亂改，便決定維持這個名字。所以千萬不要看到他是 X 開頭就覺得他不是標準的 header 哦，他們沒改名只是為了向已經寫好的網站相容而已～


* **X-Content-Type-Options** [#](https://ithelp.ithome.com.tw/articles/10273029)
```
add_header X-Content-Type-Options "nosniff";
```

為了防止瀏覽器在那邊亂猜檔案的 Content-Type 是什麼（而且麻煩的是每個瀏覽器猜的方式還不太一樣），我們要在 headers 裡面加上 X-Content-Type-Options: nosniff 告訴瀏覽器直接用 header 裡面提供的 Content-Type 就好，不要在那邊瞎猜，如此一來就不會再有純文字、圖片被判斷成腳本這種事

* **X-Frame-Options**

平常在寫網頁時，若是想把其他網頁的內容拿過來用，可以用 **<iframe src="https://website.com">** 把他嵌入進來；反之，若是別人想把我做的網站嵌入到他的網站裡面也是可以的. 

X-Frame-Options: deny 這個 header，意思是告訴瀏覽器說我這個網站不想被嵌入（為了安全起來大部分的銀行都會加這個 header）

```
X-Frame-Options: deny
```
```
# nginx 
add_header X-Frame-Options SAMEORIGIN;
```

* 暫時關閉 log

favicon.ico 文件是浏览器收藏网址时显示的图标，当第一次访问页面时，浏览器会自动发起请求获取页面的favicon.ico文件。当/favicon.ico文件不存在时，服务器会记录404日志。

当一个站点没有设置favicon.ico时，access.log会记录了大量favicon.ico 404信息。

这样有两个缺点：
1.使access.log文件变大，记录很多没有用的数据。
2.因为大部分是favicon.ico 404信息，当要查看信息时，会影响搜寻效率。

解决方法如下：

```
    location = /favicon.ico { access_log off; log_not_found off; }
```

以上配置说明：
```
location = /favicon.ico 表示当访问/favicon.ico时，
log_not_found off 关闭日志
access_log off 不记录在access.log
```
log_not_found off 改成 error_log off 效果也一样，不同的是写成error_log off是将错误日志输出到off文件，而 log_not_found则是关闭日志。