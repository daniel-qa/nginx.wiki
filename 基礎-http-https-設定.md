基礎 http https 設定


```
server {
    listen 80;
    server_name localhost;

    location / {
        root /var/www;
        index index.html;
    }
}
```

```
server {
    listen 443 ssl;
    server_name localhost;

    #ssl_certificate /path/to/ssl/certificate;
    #ssl_certificate_key /path/to/ssl/certificate/key;

    location / {
        root /var/www;
        index index.html;
    }
}

```