https://super9.space/archives/2050

# 進程間的關係
```
Nginx 支持僅單進程（master）提供服務
常態的部署是使用一個 master 進程來管理多個 worker 進程
Worker 數量與 CPU 核心數相等，進程切換代價最小
```

## 使用多進程的好處
```
master 進程僅專注於純管理工作，為管理員提供命令行服務（啟動、停止、重配置、升級）
master 進程需要比較大的權限，通常會以 root 使用者啟動
一個 worker 進程出錯後，其他 worker 仍然可以正常服務
充分利用 SMP（Symmetric multiprocessing） 多核架構，實現微觀上真正的多核併發處理
Worker 通常不會進入睡眠狀態：可以同時處理多個請求，不像 Apache 每個進程只能同時處理一個請求，以致進程切換代價大
```

## 配置語法
每個模組都有自己感興趣的配置項，大部分模組都必須在 nginx.conf 中讀取到某個配置後才會啟用，
例如只有當配置 http {…} 時， ngx_http_module 模組才會啟用，其他依賴的模組也才能正常使用

### 區塊配置項
```
http {
    ...
    gzip on;
    server {
        ...
        location /webstatic {
            gzip off;
        }
    }
}
```
* 由名稱及一對大括號組成，如 http, server, location 都屬於區塊配置項
* 傳入的參數取決於解析這個區塊配置項的模組
* 大括號表示包含其中的配置同時生效
* 可以嵌套，內層配置直接繼承外層
* 當內外層配置發生衝突，以哪層配置為準，取決於解析這個區塊配置項的模組，例如範例的 gzip 開關


## 基本配置
配置可以依照功能區分為四種：1) 用來調整進程，定位問題的相關配置 2) 運行相關配置 3)優化性能相關的配置 4) 事件相關的配置
有些配置項即使沒有明確配置，仍會套用默認值，如 daemon

### 用來調整進程，定位問題的相關配置
```
daemon： 守護進程，脫離終端於背景運行的，避免進程被終端的訊號打斷；在 debug 及研究 Nginx 時設為 off 非常有用
master_process： 是否以多進程服務
error_log： 設定日誌，須注意磁碟空間是否能應付所選的 level （預設為 error）
debug_connection： 實屬事件類配置，參數為 IP 或 CIDR，只有請求來自於批配的地址，
                   才會輸出日誌，在高併發請求下定位特定請求很有幫助
```

***

# 為什麼要加 nginx -g "daemon off;"

這句話是什麼意思？

在常規的虛機上，nginx預設是以守護程式來執行的(daemon on)，在後臺默默提供服務，同時部署多個ngxin服務也不會相互干擾。

在容器環境，one container == one process，容器要能持續執行，必須有且僅有一個前臺程式，所以對nginx程式容器化，需要將nginx轉為前後程式( daemon off)。

我們能順利執行docker run nginx，啟動容器並不退出，是因為[nginx的官方映象Dockerfile](https://github.com/nginxinc/docker-nginx/blob/master/Dockerfile-alpine.template) 已經指定 nginx -g "daemon off;"

# FILE: Dockerfile
...
EXPOSE 80
COPY --from=builder /react-frontend/replace_api_url.sh /
CMD ["sh", "replace_api_url.sh"]
下面是replace_api_url.sh的內容
```
#!/usr/bin/env sh
find '/usr/share/nginx/html' -name '*.js' -exec sed -i -e 's,API_BASE_URL,'"$API_BASE_URL"',g' {} \;
nginx -g "daemon off;"
```

==> 總之，就是有改寫啟動指令的話(CMD)，最後還是把官預設指令加回去在 shell schipt 中
* nginx 的官方預設啟動指令
```
CMD ["nginx", "-g", "daemon off;"]
```