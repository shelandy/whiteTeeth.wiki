Welcome to the whiteTooth (白牙) wiki!

白牙是一個loop/鼓點機器/midi 控制器設計

我想要有個好用小巧的 loop/鼓點機器/midi 控制器可以隨身攜帶，所以我可以作到類似像 [Reinhardt Buhr Looping & Multi Instrumentalist](https://www.youtube.com/watch?v=uB6pYdO7Dr8) 那樣多重樂器 looping

# 設計目標：
* 實用
 ** 方便使用 （可以接電腦也可不接）
 ** 可攜帶(不須外接電源)
* upcycle
 ** 盡量環保用回收材料＆便宜
 ** 公開硬體設計
* 高反差視覺效果：
  看起來很酷（但不是臭銅氣）

# 硬體界面配備設計：
盡量採原來見的設計配置 （免得搞混＆反差看起來很酷）

電源/節奏/音量： 5 個鍵沿用

節奏/音高鍵
* 22 白鍵(音高/節奏) ＋ 15 黑鍵 （音高/指定 GM 音色）

其他功能鍵
* 三個紅鍵： （錄製/播放音色:  開始/停止loop)
* 3 個籃鍵: 拍子記號 （4/4 3/4 2/4）
* 5 個粉紅鍵: loop 用多少小節為一單位  (1/2/4/6/8 小節)
** 4/4 拍: 1/2/4 小節
** 3/4 拍: 1/2/4/6 小節
** 2/4 拍: 1/2/4/6/8 小節
* 8 個黃鍵： General Midi 音色 (需要用前十個黑鍵指定 GM 音色號碼)  
* 8 個橘鍵 : 現場錄製音色

新增 I/O
* 加入 midi in/out/through? (through 傳遞指定 GM 音色號碼給外接合成器 ) 
* 3 位數 (LED/或者1624 字元型LCD 液晶顯示器) : 顯示當下GM 音色號碼/音量之類數位資訊 
* 2 插頭： 
  ** serial/USB 讓 Arduino 連接電腦midi port
  ** USB 充電  
* （選配）重置鍵？
* （選配）錄音傳輸（假如現場音色錄音要送到電腦去存）

# 困難：
* 需要同時讀大量輸入 ：
光節奏就至少16 平行輸入，還要在不同模式下切換, 可能至少要三個以上 74HC165 （Parallel-in/serial-out）IC    
* 需要大量 LED 輸出 :
   ** 光節奏就至少16＋8 平行輸出: 16 個發聲點，至少8個顯示小節開始（應該不只：還有3/4 跟2/4 不同的小節起始點）
   ** 16 個可能同時輸出的音色需要同時閃爍顯示 
   所以需要 (16+8+? + 16)/8 = 至少 6個 74HC595 Serial-in/parallel-out IC
* MCU需要大量信號線
（Arduino Uno 接頭可能不夠需要精算）
* 程式須要仔細規劃插斷中的插斷
（我不熟）
* （構思中）現場音色錄音要存在loop 機器上？還是送到電腦？

# 零件成本
* 台北光華商場的源達 74HC165/74HC595 約莫10 個，一個15 台幣。光IC 就 150 （應該要找更便宜的來源） 
* Arduino Uno 或其他開發板
* 至少要40 多個LED 跟 字元型LCD 液晶顯示器
* USB 頭/PCB/電阻/midi 頭（可從AT 鍵盤回收）/ ...  

# 外型概念
## 改裝前
![Oringinal outllok](https://github.com/shelandy/whiteTooth/blob/main/toyPiano2Orign.jpg)

## 改裝後
![after hacking ](https://github.com/shelandy/whiteTooth/blob/main/whiteTeeth.png)
