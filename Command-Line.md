### 執行背景程式：
指令後面加個&，例如我要執行一個python程式，用背景執行的方式 $ python main.py &

這樣terminal會吐回一個訊息跟你講哪個thread接了這工作，輸入top、jobs -ls檢查或是ps -ef來查

殺執行緒用kill <pid>

### 刪除檔案：
rm -rf 刪除目錄底下所有檔案，rm -r 會一一詢問檔案是否刪除