【Description 使用說明】  [回到首頁](https://github.com/Barry23412/McSngbot/wiki/Home-%E9%A6%96%E9%A0%81)
```腳色下線前請站在你想要掛機的位置(其實也可以使用/tpa /tpahere)

1.請先用"記事本"開啟【config.json】文件(只要是文件編輯軟體都可以)
2.請按照格式輸入資料，填寫完畢請務必記得儲存!!!
3.開啟【McSngbot】程式 
(如果出現防火牆，請按接受，此程式沒有任何病毒，如有疑慮可以來問我)
```
```fix
指令列表:   注意以下的【BotID】這裡要輸入你的bot的MinecraftID
           以下所有的指令，須把輸入指令者加入白名單(不會用可以詢問我)

/server server<分流>        切換分流
/spawn                      回到當前分流重生點
/back                       回到上一個位置
/tpa <BotID>                將您傳送至Bot的位置
/tpahere <BotID>            將Bot傳送至您目前所在的位置
/m BotID exp                查詢目前經驗值、等級、升級%數
/m BotID throw <格數>       丟棄身上某一格物品 (1-45)
/m BotID throwall           丟棄身上全部物品
/m BotID attack             啟動自動打怪功能(支援突襲塔)
/m BotID about              顯示bot相關資訊
/m BotID exit               關閉bot
/m BotID attack-help        顯示自動打怪說明
/m BotID reload             重新啟動bot(此為測試功能)
```
```json
config.json 範例  注意" " 或[ ] 千萬不要刪除
{
  "ip": "kr.mcfallout.net",  //伺服器ip
  "port": "25565",  //伺服器port
  "username": "123@gmail.com",  //Minecraft 帳號(emali)
  "password": "123456", //密碼
  "Publicity": "!歡迎來我的設施/warp 12345",  //設施宣傳內容
  "Transaction": "$販售村民幣快來買喔!", //交易頻道宣傳內容
  "whitelist": ["12345"], //指令白名單ID
注意如果要超過2個以上的白名單請輸入 "whitelist": ["ID1","ID2","ID3"], 以此類推
  "Discord": "@菘菘#8663"  //discord id  (可以是開發者模式的id也可以不是)
}
```
```json
settings.json 範例  true為【是】 false為【否】
{
  "language": "zh_tw",  //顯示語言 zh_tw(繁體中文)zh_cn(簡體中文)en_us(英文)
  "attack": "true",     //是否要自動開啟打怪功能
  "Publicity": "true",  //是否要開啟宣傳設施及交易頻道
  "death": "ture"       //是否開啟自動重生並且/back
}
```
```
以上有任何問題請到 #:question:問題與討論:question: 來詢問我，或者私訊菘菘
```
```
免責聲明:
注意!!!   請勿作為商業用途，否則將不進行後續更新
此程式不會回傳任何帳號密碼，只會回傳log，查看機器人是否運作正常
如果認為有安全疑慮，有提供原始碼，自行編譯
有任何Bug&建議，歡迎請到Github的issues，或者到DC伺服器回報&建議。
本bot為開源bot(開放原始碼):https://github.com/Barry23412/McSngbot
```
如果說明看不到，請往上滑即可