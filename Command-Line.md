## screen指令：
[screen基本指令教學](http://ashkenazy.blogspot.tw/2013/05/screen.html)

## 執行背景程式：
指令後面加個&，例如我要執行一個python程式，用背景執行的方式 $ python main.py &

這樣terminal會吐回一個訊息跟你講哪個thread接了這工作，輸入top、jobs -ls檢查或是ps -ef來查

殺執行緒用kill <pid>

### 刪除檔案：
rm -rf 刪除目錄底下所有檔案，rm -r 會一一詢問檔案是否刪除

### scp用法：
scp root@hadoop1-m:/xxx/yyy.pig . 

. 當前目錄的意思，整句的意思就是ssh到指定機器，然後copy指定檔案到當前目錄 

### screen用法：

[使用 Screen 指令操控 UNIX/Linux 終端機的教學與範例](https://blog.gtwang.org/linux/screen-command-examples-to-manage-linux-terminals/)

### 設定uuid：
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" showhdinfo Ubuntu1404Server.vdi

切到目的資料夾改後面的Ubuntu1404Server.vid即可，前面是VB的位置

"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" internalcommands sethduuid Ubuntu1404Server.vdi

"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" showhdinfo Ubuntu1404Server.vdi

### 其他指令：
sestatus

bzcat 201507_warroom_data.sql.bz2|mysql warroom

check history of new VM

SCREEN  ctrl+先a+後d

screen -r

screen

screen ctrl + a? + n

screen ctrl +a +c  = create

YUM

sed

## handle warromdata
## bunzip2 FileName.bz2
## sed -i '1,52d' 201603_warroom_data.sql
## mysql warroom < 201609_warroom_data.sql
## bash dump.sh(mysqldump -h 127.0.0.1 -u root --tab='./' --fields-terminated-by=',' warroom warroom_data
)

# mariadb
### show databases; 
### create database warroom;
### use warroom;
### 
CREATE TABLE `warroom_data` (
  `ID` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `UID` int(20) NOT NULL,
  `PID` int(20) NOT NULL,
  `CID` varchar(20) COLLATE utf8_unicode_ci NOT NULL,
  `Viewer_ID` varchar(80) COLLATE utf8_unicode_ci NOT NULL,
  `Event_Date_Y` int(2) NOT NULL,
  `Event_Date_M` int(2) NOT NULL,
  `Event_Date_D` int(2) NOT NULL,
  `Event_Date_H` int(2) NOT NULL,
  `Event_Date_W` int(2) NOT NULL,
  `Change_Time` int(4) NOT NULL DEFAULT '0',
  `Play_Time` int(4) NOT NULL DEFAULT '0',
  `Total_Time` int(4) NOT NULL DEFAULT '0',
  `Embedded_URL` text COLLATE utf8_unicode_ci NOT NULL,
  `CID_Event` int(10) NOT NULL,
  `counter` varchar(50) COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`ID`),
  UNIQUE KEY `index_counter` (`PID`,`Viewer_ID`,`counter`,`Event_Date_Y`,`Event_Date_M`,`Event_Date_D`),
  KEY `UID` (`UID`,`PID`,`Viewer_ID`,`Event_Date_Y`,`Event_Date_M`,`Event_Date_D`),
  KEY `Event_Date_Y` (`Event_Date_Y`,`Event_Date_M`,`Event_Date_D`,`Event_Date_H`)
) ENGINE=InnoDB AUTO_INCREMENT=2863524696 DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
###

yum list mysql-server

yum install epel-release

yum list 'mysql*'

yum whatprovides '*/mysqld'

yum install mariadb-server

service mysqld start

service mysql start

service mariadb start

df -h 

htop

time cat *.sql | ?warrom.db?

install mysql (mysqlmaria?)

ctrl+<-鍵

scp -r drill:/mnt/rawdata/warroom_data .

yum install bzip2

bzcat 201507_warroom_data.sql.bz2|less

yum install screen

yum install htop

cd /var/lib/mysql/

### du -sh
du(disk usage)

功能说明：显示目录或文件的大小。

语　　法：du [-abcDhHklmsSx][-L <符号连接>][-X <文件>][--block-size][--exclude=<目录或文件>][--max-depth=<目录层数>][--
help][--version][目录或文件]

补充说明：du会显示指定的目录或文件所占用的磁盘空间。

参　　数：

-a或-all   显示目录中个别文件的大小。

-b或-bytes   显示目录或文件大小时，以byte为单位。

-c或--total   除了显示个别目录或文件的大小外，同时也显示所有目录或文件的总和。

-D或--dereference-args   显示指定符号连接的源文件大小。

-h或--human-readable   以K，M，G为单位，提高信息的可读性。

-H或--si   与-h参数相同，但是K，M，G是以1000为换算单位。

-k或--kilobytes   以1024 bytes为单位。

-l或--count-links   重复计算硬件连接的文件。

-L<符号连接>或--dereference<符号连接>   显示选项中所指定符号连接的源文件大小。

-m或--megabytes   以1MB为单位。

-s或--summarize   仅显示总计。

-S或--separate-dirs   显示个别目录的大小时，并不含其子目录的大小。

-x或--one-file-xystem   以一开始处理时的文件系统为准，若遇上其它不同的文件系统目录则略过。

-X<文件>或--exclude-from=<文件>   在<文件>指定目录或文件。

--exclude=<目录或文件>   略过指定的目录或文件。

--max-depth=<目录层数>   超过指定层数的目录后，予以忽略。

--help   显示帮助。

--version   显示版本信息。

du -sh warroom/

du -sh

du -sh *

### wc
Linux wc命令用于计算字数。

利用wc指令我们可以计算文件的Byte数、字数、或是列数，若不指定文件名称、或是所给予的文件名为"-"，则wc指令会从标准输入设备读取数据。

语法

wc [-clw][--help][--version][文件...]

参数：

-c或--bytes或--chars 只显示Bytes数。

-l或--lines 只显示列数。

-w或--words 只显示字数。

--help 在线帮助。

--version 显示版本信息。

wc - l *  與  wc -l * 不一樣，要小心不要打錯

### 用vim編輯器按到headline時，取消的方法no headline：
:nohl