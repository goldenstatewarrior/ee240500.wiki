# Lab2 Preview Report 
### Topics
* Booting process of an embedded system board
* OS kernel and file system

### Booting process of an embedded system board
* **Introduction**

  此次實驗利用 kermit，U-boot對Nitrogen6X啟動嵌入式系統

 **Bootloader**

  Bootloader,啟動程式,用於初始化目標板硬件，給嵌入式操作系統提供板上硬件資源信息，並進一步裝載、引導嵌入式操作系統運行的固件。
  
 **U—Boot**

  U—Boot(Universal BootLoader)，是遵循GPL條款的開放源碼項目,其源碼目錄、編譯形式與Linux內核很相似。U-Boot支援許多嵌入式系統的引導,也包含Linux,這是U-boot中Universal的一層含義。U-Boot也支援許多處理器,對PowerPC系列處理器支持最為豐富， 對Linux的支持最完善。

 **kermit**

 檔案運輸協議，用於在PC之間交換檔案的一種簡單的檔案運輸協議。

 **TFTP server**

  有時候臨時需要暫時性的分享檔案，就可以使用 TFTP Server,提供 kernel file 下載
 

* **Related parts of our lab**  

  我們會安裝U-boot在板子的Flash memory上,並利用U-boot進行讀寫,且利用 TFTP server 下載檔案

* **Questions about the topic or our lab**

  不了解TFTP和FTP的差別,還有對kermit檔案傳輸協議還是不太清楚

### OS kernel and file system

* **Introduction**  

  **OS kernel**

  kernel是作業系統裡重要的中樞部分,主管著硬體控制、記憶體管理、行程通訊、網路協定、檔案系統等,kernel是作業系統裡重要元件的集合中心，在作業系統進行任何動作都會與之有關。

  **file system**
 
  儲存和組織電腦檔案和資料的方法,可以存放檔案及取回檔案的系統。

* **Related parts of our lab**  

  我們將安裝kernel,且了解怎麼運作file system。

* **Questions about the topic or our lab**

 對CPU 和 OS kernel 的差別還不是很懂。
