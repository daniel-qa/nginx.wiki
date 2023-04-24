# Nginx 參數

* 了解 document_root、$realpath_root 和$request_filename



* **前言**

>像這類 X 開頭的 HTTP header 一開始都是要用來實驗看看是不是真的能增加安全性，後來因為逐漸普及也不能再隨便亂改，便決定維持這個名字。所以千萬不要看到他是 X 開頭就覺得他不是標準的 header 哦，他們沒改名只是為了向已經寫好的網站相容而已～


* **X-Content-Type-Options** [#](https://ithelp.ithome.com.tw/articles/10273029)
```
add_header X-Content-Type-Options "nosniff";
```

為了防止瀏覽器在那邊亂猜檔案的 Content-Type 是什麼（而且麻煩的是每個瀏覽器猜的方式還不太一樣），我們要在 headers 裡面加上 X-Content-Type-Options: nosniff 告訴瀏覽器直接用 header 裡面提供的 Content-Type 就好，不要在那邊瞎猜，如此一來就不會再有純文字、圖片被判斷成腳本這種事

* **X-Frame-Options**

平常在寫網頁時，若是想把其他網頁的內容拿過來用，可以用 **<iframe src="https://website.com">** 把他嵌入進來；反之，若是別人想把我做的網站嵌入到他的網站裡面也是可以的. 

X-Frame-Options: deny 這個 header，意思是告訴瀏覽器說我這個網站不想被嵌入（為了安全起來大部分的銀行都會加這個 header）

```
X-Frame-Options: deny
```
```
# nginx 
add_header X-Frame-Options SAMEORIGIN;
```
