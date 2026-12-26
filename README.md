# 光碟分光鏡

用光碟片當反射式繞射光柵的 3D 分光鏡。光碟上刻的是真正編碼過的資料，換不同的資料，看光譜怎麼變。

**打開網站：<https://hmjvaliney.github.io/cd-spectroscope/>**

![網站首頁：紙盒做的光碟分光鏡，光從狹縫進來，被光碟分成彩虹](preview.png)

- 三個畫面：分光鏡、放大到微米尺度的刻痕、光往哪些方向繞射
- 九片光碟：小星星、電子嗶聲、無聲、文字檔、葉子圖片、全部填 0、空白片和兩片測試圖樣，也可以放自己的文字或檔案
- 光碟可以轉動：彩虹停在原地，刻痕一個一個通過雷射，音樂、文字和圖片跟著讀出來
- 可以調轉速，聽聲音變快變高或變慢變低
- 可以點刻痕看它記了什麼
- 八種光源，可換成 DVD 和藍光光碟的尺寸，也能在光源前放一管葉綠素萃取液
- 九片比較圖、原理互動圖，以及自製紙盒分光鏡的尺寸
- 整個網站就是一個 `index.html`，下載後離線也能開
- 不用登入；自己放的文字和檔案只在瀏覽器裡處理，不會上傳

## 觀察重點

- 換資料時，彩虹的位置不會動，因為位置只看軌道間隔。
- 轉動光碟時，彩虹也不會動，因為軌道是繞著圓心的圓。改變傾斜角度，彩虹才會移動。
- 資料改變的是彩虹兩側的光：刻痕長短很亂時是一片霧光，花紋重複時會變成一條條細線。
- 最好的對照是「無聲」和「全部填 0」：內容都是 0，但資料光碟會先攪亂再刻，所以只有無聲片看得到明顯的細線。

模型的簡化寫在網站最後一節。紙盒的角度和尺寸是照模型算出來的，實作時請再微調。不要把狹縫對準太陽，也不要讓雷射光或它的反射光進到眼睛。

## 資料來源

- 光碟編碼與尺寸：[ECMA-130](https://www.ecma-international.org/wp-content/uploads/ECMA-130_2nd_edition_june_1996.pdf)、[Compact disc（維基百科）](https://www.wikipedia.org/wiki/Compact_disc)
- 光碟轉速：[Constant linear velocity（維基百科）](https://en.wikipedia.org/wiki/Constant_linear_velocity)、[TEAC CD-552E 手冊](https://www.manualslib.com/manual/1967197/Teac-Cd-552e.html?page=6)
- 光碟繞射實驗：[耶魯大學](https://volga.eng.yale.edu/node/86)
- DVD 尺寸：[Sharp DV-500D 手冊](https://manualslib.com/manual/2802992/Sharp-Dv-500d.html?page=7)
- 藍光光碟尺寸：[CyberLink](https://www.cyberlink.com/stat/bd-support/enu/bd-specs.jsp)
