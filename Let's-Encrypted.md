# 自己手動產生SSL憑證給智邦生活平價方案使用
智邦後台有介面可以產生SSL憑證給一個網址使用, 但是平價方案支援以下網域名稱, 因此必須2選1 
* example.com
* www.example.com
但是若產生的憑證若用example.com, 當瀏覽www.example.com的時候會發生憑證部正確得錯誤, 反之亦然, 非常尷尬。我發現後台的憑證是需要手動貼入憑證文字資料 (crt, key, CA Bundle)，因此產生一個想法，是否可以自己手動產生憑證支援多個網址，然後匯入後台?

## 廢話不多說，實驗開始
### 下載憑證產生程式win-acme
我是使用windows系統, 所以直接就採用win-acme, 下載後解壓縮, 什麼設定都不用做, 只要網路有通, 即可開始使用. 
開啟windows命令列到win-acme目錄, 執行指令:

```dos
[wacs.exe]
```

```dos
 N: Create certificate (default settings) 建立憑證 (預設選項, 簡單模式)
 M: Create certificate (full options)     建立憑證 (進階模式)
 R: Run renewals (0 currently due)        執行憑證更新
 A: Manage renewals (2 total)             管理憑證更新
 O: More options...                       其他功能
 Q: Quit                                  離開

 Please choose from the menu: [N]         選項輸入提示
```
第一層主選單請選N
```dos
 Please specify how the list of domain names that will be included in the
 certificate should be determined. If you choose for one of the "all bindings"
 options, the list will automatically be updated for future renewals to
 reflect the bindings at that time.

 1: Read bindings from IIS                直接讀取本機IIS
 2: Manual input                          手動輸入
 3: CSR created by another program        用其他程式建立
 C: Abort                                 放棄回主選單

 How shall we determine the domain(s) to include in the certificate?: [2]

Description:         A host name to get a certificate for. This may be a
                     comma-separated list.

 Host: [example.com,*.example.com]
```

為了同時可以讓example.com, www.example.com兩個網域可以涵蓋在這個憑證中, 也考慮到未來若新增其他的子網域(www2, www3)也可以適用, 因此我們這邊用萬用字元 *.example.com, 如此一來這憑證就更方便了. 此輸入順序, 憑證會第一個網域為主要的網域名稱, 後面的網域為alternative subject

