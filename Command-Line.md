## 執行背景程式：
指令後面加個&，例如我要執行一個python程式，用背景執行的方式 $ python main.py &

這樣terminal會吐回一個訊息跟你講哪個thread接了這工作，輸入top、jobs -ls檢查或是ps -ef來查

殺執行緒用kill <pid>

### 刪除檔案：
rm -rf 刪除目錄底下所有檔案，rm -r 會一一詢問檔案是否刪除

### screen用法：

[使用 Screen 指令操控 UNIX/Linux 終端機的教學與範例](https://blog.gtwang.org/linux/screen-command-examples-to-manage-linux-terminals/)

### 設定uuid：
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" showhdinfo Ubuntu1404Server.vdi

切到目的資料夾改後面的Ubuntu1404Server.vid即可，前面是VB的位置

"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" internalcommands sethduuid Ubuntu1404Server.vdi

"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" showhdinfo Ubuntu1404Server.vdi