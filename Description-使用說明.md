# 此專案已經停止更新及支援。
# 此專案已經停止更新及支援。
# 此專案已經停止更新及支援。

【Description 使用說明】(使用說明為最新版本為準)  [回到首頁](https://github.com/Barry23412/McSngbot/wiki)
```腳色下線前請站在你想要掛機的位置(其實也可以使用/tpa /tpahere)

1.請先用"記事本"開啟【config.json】文件(只要是文件編輯軟體都可以)
2.請按照格式輸入資料，填寫完畢請務必記得儲存!!!
3.開啟【McSngbot】程式 
(如果出現防火牆，請按接受，此程式沒有任何病毒，如有疑慮可以來問我)
```
```
指令列表:   注意以下的【BotID】這裡要輸入你的bot的MinecraftID
           以下所有的指令，須把輸入指令者加入白名單(不會用可以詢問我)
/tpa <BotID>                將您傳送至Bot的位置
/tpahere <BotID>            將Bot傳送至您目前所在的位置
/m BotID exp                查詢目前經驗值、等級、升級%數
/m BotID throw <格數>       丟棄身上某一格物品 (1-45)
/m BotID throwall           丟棄身上全部物品
/m BotID attack             啟動自動打怪功能(支援突襲塔)
/m BotID about              顯示bot相關資訊
/m BotID exit               關閉bot
/m BotID cmd <指令或者訊息>  發送<>內的文字(可以是指令或訊息)
```
```
config.json 範例  注意" " 或[ ] 千萬不要刪除
{
  "ip": "kr.mcfallout.net",  //伺服器ip
  "port": "25565",  //伺服器port (預設25565)
  "username": "123@gmail.com",  //Minecraft 帳號(emali)
  "password": "123456", //密碼
  "whitelist": ["12345"], //指令白名單ID
注意如果要超過2個以上的白名單請輸入 "whitelist": ["ID1","ID2","ID3"], 以此類推
}
```
```
settings.json 範例  true為【是】 false為【否】
{
  "Pycontent": "!歡迎來我的設施/warp 12345",  //設施宣傳內容
  "Toncontent": "$販售村民幣快來買喔!", //交易頻道宣傳內容
  "attack": "true",     //是否開啟自動開啟打怪功能
  "Publicity": "true",  //是否開啟宣傳設施及交易頻道
  "health": "false"     //是否開啟血量顯示
}
```
```
免責聲明:
注意!!!   請勿作為商業用途，否則將不進行後續更新
此程式不會儲存任何資料，如果認為有安全疑慮，有提供原始碼，自行編譯
有任何Bug&建議，歡迎請到Github的issues，或者到DC伺服器回報&建議。
本bot為開源bot:https://github.com/Barry23412/McSngbot
```
如果說明看不到，請往上滑即可
以上有任何問題請到 [這裡詢問](https://github.com/Barry23412/McSngbot/discussions)