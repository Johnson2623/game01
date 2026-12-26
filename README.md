# 品格教育遊戲

[開啟遊戲](https://johnson2623.github.io/game01/) · [勤勞](https://johnson2623.github.io/game01/#diligence) · [誠實](https://johnson2623.github.io/game01/#honesty)

適合國小三至六年級。使用頁面上方「選擇品格主題」切換遊戲。兩個主題各有 16 關，可以分別設定關卡範圍、播放故事、練習回答。

- 勤勞品格教育遊戲以箴言 6:6–8 為主題，觀察螞蟻，學習主動做事和提前預備。
- 誠實品格教育遊戲從校園生活出發，練習在壓力下說實話、承擔責任和補救。

切換主題會停止朗讀與音效，同一頁面內保留各自的進度。如需繼續聆聽，切回後按「朗讀」或「開音效」。重新整理或關閉頁面會重設進度。

## 離線遊玩

解壓縮整個 ZIP，保留檔案在同一個資料夾，用瀏覽器開啟 index.html。也能單獨開啟 diligence.html 或 honesty.html。

## 加入新主題

1. 在 index.html 旁放入獨立遊戲頁，例如 kindness.html。沿用現有遊戲時，請同步修改教材、圖像、音檔與頁尾下載路徑。
2. 在 index.html 的 select 元素內加入一行，value 使用唯一的英文代號，data-file 指向遊戲網頁。

   `<option value="kindness" data-file="kindness.html">仁愛品格教育遊戲</option>`

3. 新遊戲應監聽來自 parent 的 character:pause 訊息，收到時停止播放。可參考現有遊戲的 message 事件處理。
4. 測試主題切換、返回時的進度與聲音。網址結尾加上 #kindness 即可直達新遊戲。
