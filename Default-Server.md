* server_names

http://nginx.org/en/docs/http/server_names.html

* 導向 http
```

server{
        listen 443;
        server_name localhost;
        ssl on;
        ssl_certificate /etc/nginx/sites-available/f3c5e07556b472ca.crt;
        ssl_certificate_key /etc/nginx/sites-available/private.key;
        #rewrite ^(.*) http://$host$request_uri;
        return 301 http://$host$request_uri;

}

```

* 显示的定义一个 default server
```
http {
    server {
        listen 80;
        server_name www.a.com;
        ...
    }
    
    server {
        listen 80;
        server_name www.b.com;
        ...
    }
    
    # 显示的定义一个 default server
    server {
        listen 80 default_server;
        server_name _;
        return 403; # 403 forbidden
    }
    
}
```