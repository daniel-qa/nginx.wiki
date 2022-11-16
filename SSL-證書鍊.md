https://www.cnblogs.com/dance-walter/p/10382819.html

# SSL 證書鍊
![](https://github.com/daniel-qa/nginx/blob/main/PIC/SSL%20%E8%AD%89%E6%9B%B8%E9%8D%8A.png?raw=true)


> 更新nginx证书后，报错：
```
$ nginx -t
nginx: [emerg] SSL_CTX_use_PrivateKey_file("/usr/local/nginx/conf/ssl/allzainanjing365.com.key") 
failed (SSL: error:0B080074:x509 certificate routines:X509_check_private_key:key values mismatch)
```

出现如下错误只有两种可能：

## 一、私钥与认证过后与证书不匹配
因为nginx首先需要用私钥去解密服务器证书，解不了。

* 解决办法：
```
~]# openssl x509 -in /path/to/yourdomain.crt -noout -modulus | openssl sha1 
~]# openssl rsa -in /path/to/yourdomain.key -noout -modulus | openssl sha1 
```
如果获取的模数值相等则表示该密钥与证书匹配。不相等则表示不匹配，不匹配时你需要仔细重新操作一遍了。

##　二、证书连接的顺序不正确
