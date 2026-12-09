虛擬機-VirtualBox
===============================================

概述
------------------------------------------------------------

本手冊介紹 FAIRINO SimMachine 虛擬機的安裝與使用方法。

操作說明
------------------------------------------------------------

安裝虛擬機軟體
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

手冊以 VirtualBox 為例進行說明。

在瀏覽器中搜尋 VirtualBox 官網，或直接存取 https://www.virtualbox.org/wiki/Downloads 下載安裝套件，下載後按預設配置安裝即可。

本手冊操作演示所用版本：Version 7.1.12。

.. image:: controller_virtual_machine/001.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-1 VirtualBox介面

啟用虛擬機
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

匯入鏡像
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

1. 下載虛擬機鏡像 FAIRINO_SimMachine.zip 並解壓縮，例如解壓縮至路徑：D:\FAIRINO_SimMachine。
2. 開啟 VirtualBox 軟體，點擊「註冊」按鈕，在彈出的視窗中虛擬電腦選擇解壓縮路徑下 FAIRINO_SimMachine 資料夾中的 .vbox 格式檔案，點擊「開啟」。路徑，如圖 2-2 所示。

.. image:: controller_virtual_machine/002.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-2 選擇虛擬機

.. note:: 注意： 若解壓縮後的資料夾中未找到 .vbox 格式檔案，請跳轉章節「手動建立虛擬機」的方法匯入鏡像。

3. 選中 FAIRINO_SimMachine 虛擬機，點擊「啟動」按鈕，開啟虛擬機，如圖 2-3 所示。

.. image:: controller_virtual_machine/003.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-3 虛擬機介面

存取WebApp
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

**方式1**：在 Windows 中存取 WebApp

1. 雙擊桌面上的 get_ip 應用，視窗中會自動顯示虛擬機的 IP 位址。

.. image:: controller_virtual_machine/004.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-4 get_ip介面

.. note:: 注意：若取得失敗，可右鍵桌面開啟「Open Terminal Here」，輸入ifconfig，按 Enter，如圖得到虛擬機的IP為「192.168.56.101」。

.. image:: controller_virtual_machine/005.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-5 終端取得IP介面

2. 取得 IP 後，在 Windows 瀏覽器中直接存取該 IP，如「192.168.56.101」，即可進入 WebApp。

.. image:: controller_virtual_machine/006.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-6 存取虛擬機IP進入WebApp介面

**方式2**：在虛擬機中直接存取

雙擊桌面上的 Web Browser 應用，瀏覽器會自動存取並跳轉至 WebApp。若電腦或虛擬機的硬體配置較低，出現畫面卡頓，建議使用方式一存取。

.. image:: controller_virtual_machine/007.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-7 虛擬機中直接存取WebApp介面

手動建立虛擬機（備用方案）
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

1. 若已透過 2.2.1 節成功啟用鏡像並存取 WebApp，可忽略本節。

2. 開啟 VirtualBox，點擊「新建」按鈕，彈出新建虛擬機視窗。

虛擬機名稱填寫 FAIRINO_SimMachine；資料夾可選擇鏡像解壓縮路徑 D:\FAIRINO_SimMachine；虛擬光碟選擇「未指定」；類型選擇 Linux，Subtype 選擇 Oracle Linux，版本選擇 Oracle Linux (64-bit)。

.. image:: controller_virtual_machine/008.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-8 新建虛擬機配置

3. 進入「虛擬硬碟」頁面，選擇「使用已有的虛擬硬碟檔案」，點擊「瀏覽」按鈕。

.. image:: controller_virtual_machine/009.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-9 新建虛擬機配置

4. 在虛擬硬碟選擇視窗中點擊「註冊」按鈕，選擇解壓縮路徑下後綴為 .vmdk 的檔案，確認後點擊「選擇」。

.. image:: controller_virtual_machine/010.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-10 新建虛擬機配置

5. 點擊「完成」，虛擬機建立完畢，回到軟體主介面。
6. 選中剛建立的虛擬機，在右側設定欄中將顯示控制器設為 "VBoxVGA"，網路設定為「僅主機（Host-Only）網路」。

.. image:: controller_virtual_machine/011.png
   :width: 6in
   :align: center

.. centered:: 圖表 1.2-11 配置顯示控制器及網路

7. 點擊「啟動」，執行 FAIRINO SimMachine 鏡像。
8. 啟動完成後，參考 2.2.2 節「存取 WebApp」使用。