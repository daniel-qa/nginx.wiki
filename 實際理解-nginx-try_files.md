https://insights.rytass.com/%E5%AF%A6%E9%9A%9B%E7%90%86%E8%A7%A3-nginx-try-files-409361637081

# 實際理解 nginx try_files

相信眾多的 Back-end Developers 應該都有寫過下面這行經典 Config:
```
try_files $uri /$uri /index.html;
```