<h3 >Hi 👋, I'm Riceball</h3>
<p>A self-taught frontend developer from Taiwan, Passionate about developing interesting web apps!</p>

- [📜 Resume](https://weweweb.pages.dev/en/resume/)
- [💼 Portfolio](https://weweweb.pages.dev/en/work/)
- [🏡 Personal Website](https://weweweb.pages.dev/en/)
- [📝 Blog](https://www.webdong.dev/en/)
---

<!--START_SECTION:feed-->
#### [不把指標當作前進方向](https:&#x2F;&#x2F;www.webdong.dev&#x2F;zh-tw&#x2F;notes&#x2F;about-performance-evaluation&#x2F;) 
最近遇到一個情況是被人問到如果把工作分出去，會不會讓績效變差？因為績效評估上事蹟會減少。我從兩個面向來思考： 1. 從管理的角度：想到一句話是古德哈特定律的：「當一項指標變成目標時，它就不再是一個好指標」。指標最好只拿來衡量片面的價值，一但把指標視為方向，就容易本末倒置在盲目追尋指標當中。 2.…
#### [sh 與 bash 的差別？](https:&#x2F;&#x2F;www.webdong.dev&#x2F;zh-tw&#x2F;notes&#x2F;sh-vs-bash&#x2F;) 
忘了在哪執行個 Shell Script 檔案 .sh 出了錯，原因是因為用 sh 而非 bash，當時沒有想太多，之後檢討才發現把 sh 和 bash 當成同一種東西了。 sh 是標準，bash 是實作 sh 不是某支特定的程式，而是 POSIX 定義的一組 shell 介面規範。系統上的…
#### [實作棘輪機制達成強制密碼學敏捷性](https:&#x2F;&#x2F;www.webdong.dev&#x2F;zh-tw&#x2F;posts&#x2F;crypto-agility-with-ratchet&#x2F;) 
上一篇文章：密碼學敏捷性：把「密碼有天會被攻破」作為系統設計前提提到了一種類似棘輪只能單向前進防止逆轉的機制，可以逐步推出新算法並淡出舊算法，基於這個概念整理成一個簡單的 Go 函式庫 riceball-tw&#x2F;ratchet。
#### [密碼學敏捷性：把「密碼有天會被攻破」作為系統設計前提](https:&#x2F;&#x2F;www.webdong.dev&#x2F;zh-tw&#x2F;posts&#x2F;crypto-agility&#x2F;) 
計算能力會增加、密碼分析會進步、實作漏洞會被發現，合規要求也會改變，今天安全的演算法，不代表十年後仍然安全，真正困難的不是選到一個新演算法，而是在不中斷服務、不遺失舊資料的情況下換掉它。從歷史、背景、問題與真實解決範例進行探討密碼學敏捷性。
#### [使用 Bash 製作一個 release 分支自動同步工具](https:&#x2F;&#x2F;www.webdong.dev&#x2F;zh-tw&#x2F;posts&#x2F;build-a-git-release-backporting-tool&#x2F;) 
注意到一個反覆出現卻又容易被低估的痛點：當從主幹分支切出 release 分支後，接下來一到兩週內，每個落在主幹上的 hotfix 都必須被 cherry-pick 回到 release 分支，而任何一個錯誤都會讓 release 分支處於不一致的狀態。
#### [紀錄尋找最適合在瀏覽器裡面跑的快速雜湊函式 - cyrb53](https:&#x2F;&#x2F;www.webdong.dev&#x2F;zh-tw&#x2F;notes&#x2F;hash-in-browser&#x2F;) 
最近在處理前端資料表單時需要一個雜湊函式把所有的欄位精簡為一串 id 方便儲存欄位偏好到後端，無關安全性且速度應該也不是太大重點。 如果雜湊函式最有名直覺想到MD5或 SHA-2 ，但不是要引入額外的套件就是 API 是非同步的（Web Crypto API…
<!--END_SECTION:feed-->

