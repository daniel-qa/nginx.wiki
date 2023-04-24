# Nginx 參數

* 了解 document_root、$realpath_root 和$request_filename



* **X-Content-Type-Options** [#](https://ithelp.ithome.com.tw/articles/10273029)
```
add_header X-Content-Type-Options "nosniff";
```

為了防止瀏覽器在那邊亂猜檔案的 Content-Type 是什麼（而且麻煩的是每個瀏覽器猜的方式還不太一樣），我們要在 headers 裡面加上 X-Content-Type-Options: nosniff 告訴瀏覽器直接用 header 裡面提供的 Content-Type 就好，不要在那邊瞎猜，如此一來就不會再有純文字、圖片被判斷成腳本這種事

* **X-Frame-Options**
```
```
