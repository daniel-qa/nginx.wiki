# SSL 憑證

## 1. 開啟 web server 的 443 port，用來傳送 https 的 port
> nginx 開 443

* 設定檔路徑 /etc/nginx/sites-available
```
server {
  listen 80 default_server;
  listen [::]:80 default_server;

  # SSL configuration

  listen 443 ssl default_server;
  listen [::]:443 ssl default_server;
  # ...
}
```
重開 web server
```
sudo service nginx restart
```
> 檢查是否正確
查看佔用 port

```
$ sudo lsof -i -P -n | grep :443
nginx     11361             web    8u  IPv4 4260616      0t0  TCP *:443 (LISTEN)
nginx     11361             web    9u  IPv6 4260617      0t0  TCP *:443 (LISTEN)
nginx     11366        www-data    8u  IPv4 4260616      0t0  TCP *:443 (LISTEN)
nginx     11366        www-data    9u  IPv6 4260617      0t0  TCP *:443 (LISTEN)
```

重開伺服器，確認 443 port 有被佔用，就是開啟成功。

## 2.設定 CRT 和 Private key
```
example.com.crt
example.com.key
```

* 設定檔路徑 /etc/nginx/sites-available

設定放置目錄
```
server {
  ssl_certificate /path/to/example.com.crt;
  ssl_certificate_key /path/to/example.com.key;
}
```
就完成了。
使用 https:// 協定進入你的首頁吧！

## 憑證報錯
* 私钥与证书不匹配

> (SSL: error:0B080074:x509 certificate routines:X509_check_private_key:key values mismatch) 
* 原因和解决方案
```
一般来讲，我们拿到的官方证书，不是最终的证书，
而是一个中间证书intermediate.crt和一个根证书，需要我们把两个证书合成一个最终的证书。

1.证书顺序错误
 调整证书顺序，一般是：服务器证书+CV证书的第二段

2.证书内容合并时末尾有空格
 删除空格
 为了避免空格出现，可以通过cat root.crt intermediate.crt > ca_****.crt来生成证书。
 调整之后，使用openssl检查证书的私钥和证书是否匹配。方式如下：

* 检查证书的私钥和证书是否匹配
[root@--]# openssl x509 -noout -modulus -in ssl.crt | openssl md5
(stdin)= 8216eeaa8e1a346dd1f5dfecaadfec1d
[root@--]# openssl rsa -noout -modulus -in ssl.key | openssl md5
(stdin)= 8216eeaa8e1a346dd1f5dfecaadfec1d

两个一致，则nginx可以重启成功。

PS.证书路径
nginx SSL证书路径不支持'.'符号，如果路径中有'.'符号，则https不生效，网站依然显示不安全

错误例子: /etc/nginx/ssl/ssl.co.vn/t.key

```































































































































