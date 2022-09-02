https://super9.space/archives/2050

## 進程間的關係
```
Nginx 支持僅單進程（master）提供服務
常態的部署是使用一個 master 進程來管理多個 worker 進程
Worker 數量與 CPU 核心數相等，進程切換代價最小
```