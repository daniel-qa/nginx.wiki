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

> 設定檔路徑 /etc/nginx/sites-available

設定放置目錄
```
server {
  ssl_certificate /path/to/example.com.crt;
  ssl_certificate_key /path/to/example.com.key;
}
```
就完成了。
使用 https:// 協定進入你的首頁吧！































































































































