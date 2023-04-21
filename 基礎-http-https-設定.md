基礎 http https 設定


```
server {
    listen 80;
    server_name example.com;

    location / {
        root /var/www/example.com;
        index index.html;
    }
}
```

```
server {
    listen 443 ssl;
    server_name example.com;

    #ssl_certificate /path/to/ssl/certificate;
    #ssl_certificate_key /path/to/ssl/certificate/key;

    location / {
        root /var/www/example.com;
        index index.html;
    }
}

```