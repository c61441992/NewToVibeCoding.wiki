# 前言
一直見到各文章各影片說著 Vibe Coding 多厲害多好用, 剛好市面上的記帳 APP 都不太符合我的需求, 就想說拿這個來當作題材試著做一個 APP 看看。
需求如下: 
- 需要支援 Android 跟 iOS
- 需要兩個人都能夠編輯記帳
- 需要記錄這筆支出是誰付的款
- 需要月結兩人各自為家庭支出了多少

想好了需求之後, 我就開始問 ChatGPT 我要如何開始進行 Vibe Coding, GPT 首推的是 'Glide' 這個工具, 但當我跟他聊沒幾句話就發生了...

_`登登, 您的免費次數用完了`_

Q_Q 都還沒開始就已經結束了, 只好再問 GPT 老大有沒有其他的工具可以使用, 它給了我幾個選擇: Adalo, Softr, Bubble, Thunkable, AppSheet。

考慮到我的資料庫來源主要是來自 Google Sheet, 同是 Google 出產的 AppSheet 可能會有比較好的相容性, 所以最終選擇了 AppSheet 來做開發。

# Start
基本上我是一直問 chatGPT 然後一邊穿梭在 Google Sheet 和 AppSheet 來回跑做設定跟 debug, 但這篇我只是想分享一下如何架出自己的共同記帳 APP, 所以只會紀錄要設定哪些東西, 設定完之後就可以架出屬於自己的共同記帳 APP。

## Step 1. 建立資料庫
AppSheet 支援多種資料庫來源, 而我使用的是 Google Sheet, 所以一開始要到 [Google Sheet](https://docs.google.com/spreadsheets/u/0/) 建立你的資料表
<img width="1015" height="911" alt="image" src="https://github.com/user-attachments/assets/954a8268-aedd-4238-9e4e-c44d58a4ab25" />

由上圖可以見到我建立了三個分頁, 分別是家庭支出、每月結算和FilterTable，接下來會一一講解用途，首先先建立出你的試算表文件, 然後建立這三個分頁, 家庭支出的欄位設計如我圖片所展示的:
- 日期：記錄支出日期
- 項目：消費名稱（例如早餐、車票、學費…）
- 金額：支出金額
- 收入/支出: 記錄這筆金額是收入還是支出
- 類別：餐費 / 交通費 / 學費 / 其他
- PayBy: 是誰付的錢 (付錢的時候我跟我先生會先付錢, 事後月結計算各自花了多少然後從共同帳戶轉帳給各自帳戶)
- 建立人: 自動抓使用者的 Google 帳號
- 備註：額外說明
- 年月: 這個欄位主要是為了每月結算使用, 如果不需要"每月結算"或是"顯示每月開銷分布"的功能可以不用有這個欄位

每月結算的欄位設計:
- 年月
- XXX支出: 這個月XXX付了多少$$
- OOO支出: 這個月OOO付了多少$$
- 共同帳戶支出: 這個月從共同帳戶付了多少$$
- 總支出

FilterTable 的欄位設計:
- 年月選擇

建立好這三個分頁之後就可以開始到 AppSheet 開始進行 Vide Code 了。

## Step 2. AppSheet include 資料庫

首先到 [AppSheet](https://www.appsheet.com/home/apps) 登入你的 google 帳號後按左上角的 Create -> App -> Start with existing data。

填寫完你的App name 後, Select data source 選擇 "Google Sheets" 點選你剛剛建立的試算表，Default 就會建立出家庭支出的頁面。

首先先到左側欄第二的 icon 點下去來到 "Data" 設定
<img width="1156" height="797" alt="image" src="https://github.com/user-attachments/assets/645cfbaa-4bae-4d3c-9134-608dad8189c5" />

日期 Type 設定為 Date, 然後因為我不想要每次記帳都還要在那邊填日期, 所以在 Formula 的欄位中我直接填入 "= TODAY()" 讓他在新增資料的時候自動帶入當下的日期。

金額 Type 設定為 Number (這個很重要, 因為這牽扯到後面你圓餅圖和結算能不能計算, 如果讓它維持原本 Text type 是無法幫你做數字計算的)。

收入/支出 Type 設定為 Enum, 然後點選欄位左邊的鉛筆到 Type Details-> Values 新增兩個 value "支出", "收入", 然後 Allow other values 和 Auto-complete other values 記得不要勾選。

類別 Type 設定為 Enum, 然後點選欄位左邊的鉛筆到 Type Details-> Values 新增你想要的類別, 這個選項我是選擇可以 Allow other values 和 Auto-complete other values。

PayBy Type 設定為 Enum, 然後點選欄位左邊的鉛筆到 Type Details-> Values 新增付款人資訊, 這邊我是設我和我先生的綽號跟共同帳戶作為 value, 然後不允許 Allow other values 和 Auto-complete other values。

建立人 Type 設定為 Email, Formula = USEREMAIL() 讓它自動帶入登入者的 email。

年月 Type 設定為 Text, Formula = TEXT([日期],'yyyy-mm'), 讓它自動根據日期去產生。

-> 這邊設定好之後就可以到右邊的 APP 介面操作看看 insert 資料了!! 記帳的初步功能也算完成了 XDDD
<img width="369" height="645" alt="image" src="https://github.com/user-attachments/assets/383a2e88-3b0c-4266-90e1-e267a3ec5038" />

## Step 3. Security 設定

既然是共同記帳, 當然不能只有自己有權限去記帳, 也要加入共同記帳者的資料, 這就要來到 Security 設定頁面了。

到左側欄第五的 icon Security 設定頁面: Security->Require sign-in->Manage users, 加入需要共同記帳的 gmail 帳戶並分享給對方使用吧!

## Step 4. 下載 APP

到 APP store 安裝 AppSheet。

# 進階功能開發與設定

待續...