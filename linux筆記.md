ch1
![](https://cdn.discordapp.com/attachments/650950122234052631/986594567052746752/linux.jpg)

ch2
root帳號:擁有系統內一切權限
再建立一個用戶帳號，為了安全性設想，需要用到管理者權限再切換成root執行即可
ifconfig:虛擬機ip位置

linux系統必要分割區有兩個
一個為根目錄「/」給整個系統用、另一個為swap(linux的虛擬記憶體)

網路設定:
     橋接介面卡:虛擬機的虛擬網卡藉由實體主機網路卡連接外部網路
     NAT:提供內部IP的主機可經由主機進行網路封包修改而達到上網(虛擬機網卡以DHCP取得10.20.2.x的IP位置)
     「僅限主機」介面卡:具有內部網路環境的虛擬機器群(虛擬機可互通，主機也可正常聯繫)
     內部網路:禹橋接方式相同，若需主機host與兩部虛擬機互通，應選擇此模式

ch3
runlevel0:系統開機
runlevel1:單人模式
runlevel2:多人模式(不載入外部檔案系統)
runlevel3:文字模式，完整多人使用
runlevel4:未使用，保留
runlevel5:圖形化介面，完整多人使用
runlevel6:系統重啟

命令提示符號:
     [root@mylinux ~]#  (#為最高權限管理者專用符號)
     [jack@localhost ~]$  ($為一般使用者)
     jack     @  mylinux  home
     使用者名稱   主機名稱  目前目錄
w指令:列出目前登入linux的使用者帳號資訊

指令:都以
