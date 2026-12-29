# 雲端管理工具


## 用 rclone 連 Dropbox 的選單程式
   │~/final-proj/
[ ]├── cloud         主程式：選單迴圈，依選項呼叫下面的程式   ← 寫到一半
[x]├── check         檢查環境（rclone、remote、transfer.log）
[ ]├── list          列出雲端檔案  ← 寫到一半
[x]├── upload        上傳檔案 ← 完成基本功能
[x]├── download      下載檔案 ← 完成基本功能
[x]├── remove        刪除雲端檔案 ← 完成基本功能
[x]├── showlog       顯示傳輸紀錄
[x]├── search        搜尋雲端檔案
[x]├── backup        一鍵備份
[ ]├── README.txt    說明文件 ← 正在製作
[x]└── transfer.log  紀錄檔（check自動建立）
[x]└── TODO.md       待辦清單
想法
list
rclone lsf --format "tsp" --separator " " "$REMOTE" 
不要讓 rclone 直接印到畫面，先存起來，再一行一行讀

transfer.log
樣式範例
2026-12-22 00:34:13 上傳 成功 /Users/boanglai/Desktop/test.txt
2026-12-22 00:35:02 刪除 失敗 abc.txt

search 搜尋雲端檔案
問關鍵字 -> 有輸入嗎？ -> 取得全部檔案清單 -> 從清單裡找 -> 找不到就說一聲

dialog --title "標題" --menu "說明" 高 寬 選單高  號碼 "文字"  號碼 "文字" ...

太扯了
寫了這麼久的list結果rclone就有tree

決定兩個都放上去 因為功能不同
tree只有路徑 自製版有時間 大小

重改list顯示資料夾類型
