# Chrome 設定

* Settings
  * Advanced Sync Settings
    * 取消勾選 Bookmarks 跟 Open Tabs (因為我要用 Xmarks 同步。除了此項目以外，其他的項目都只要設過一次就會同步了)
  * Passwords and forms
    * 取消勾選 Offer to save passwords I enter on the web.
  * Languages
    * 取消勾選 Offer to translate pages that aren't in a language I read (會跳翻譯的橫幅，根本沒用到過)

## 外掛
不見得每個都要裝，看狀況。

* AdBlock
* Awesome Screenshot
* Evernote Web Clipper
* Facebook QSearch: Facebook 的搜尋真他X的垃圾，這個才像話
* FlashBlock
* Google Analytics Opt-out
* Copy as Markdown
* Google Dictionary (official)
* Humble New Tab Page
* Incredible StartPage
* I wanna quit Facebook Shopping Group
* JSON Formatter 或 JSONView
* Lazarus: 會暫存表單輸入，誤關瀏覽器時有機會救回來。
* New Tong Wen Tang
* Readerful
* OneTab
* Page Monitor
* QPush - 從電腦快推到手機
* Buffer
* Dev HTTP Client
* Postman - REST Client (Packaged App)
* RSS Feed Reader
* Ruby API Search
* Send to Kindle: 可以把網頁文章的醜樣板、JavaScript 都清除掉，變成好閱讀的格式（不一定真的要有 Kindle）
* StayFocusd
* Stylebot
* Tab Split
* Unblock Youku
* Web Timer
* Xmarks Bookmark Sync
* 新聞小幫手
* 搜書比價助手

## Google Calendar

透過 tempermonkey 套用 [Google Calendar - Weekend coloration](http://userscripts.org/scripts/source/77648.user.js)

自從改使用 Apple 內建的 Calendar 串接 Google Calendar 後就很少開網頁版，這部分就不是必要了。

### 拿掉 Chrome　視窗右上角的帳號切換按鈕

<https://blog.gslin.org/archives/2015/01/20/5544/%E6%8A%8A-google-chrome-%E5%8F%B3%E4%B8%8A%E8%A7%92%E7%9A%84%E5%B8%B3%E8%99%9F%E7%AE%A1%E7%90%86%E5%8A%9F%E8%83%BD%E6%8B%BF%E6%8E%89-profile-management/>
### YouTube, NicoNico 影片下載外掛

* Youtube Downloader 似乎已經全面從 Chrome app store 消失，優質替代方案 = Firefox + `Youtube Video and Audio Downloader` Add-on
* NicoNico 則用 Firefox + NicoFox

## 自定搜尋引擎

|keyword      |URL                                                                  |
|:------------|:--------------------------------------------------------------------|
| yd          | http://tw.dictionary.yahoo.com/dictionary?p=%s                      |
| gt          | http://translate.google.com.tw/#auto/zh-TW/%s                       |
| cam         | http://dictionary.cambridge.org/search/british/?source=gadgets&q=%s |
| mw          | http://www.merriam-webster.com/dictionary/%s                        |
| oxd         | http://oxforddictionaries.com/search/english/?direct=1&multi=1&q=%s |
| rg         | {google:baseURL}search?q=%s+site:guides.rubyonrails.org             |
| rb          | (from Ruby API Search Extension)                                    |
| fkcc        | http://www.flickr.com/search/?q=%s&l=cc&ct=0&mt=all&adv=1           |
| issue       | (issue tracking system)                                             |
| is          | (issue tracking system)                                             |
| extensions  | https://chrome.google.com/webstore/search/%s?hl=en-US               |
| fbd         | https://developers.facebook.com/tools/debug/og/object?q=%s          |
| ve          | http://video.eyny.com/search.php?keyword=%s&createtime=0&channel=0&key=title&page=1|
| usd         | {google:baseURL}search?q=%susd=?twd                                 |
| jpy         | {google:baseURL}search?q=%sjpy=?twd                                 |
| todo        | {google:baseURL}search?q=remind+me+to+%s                            |