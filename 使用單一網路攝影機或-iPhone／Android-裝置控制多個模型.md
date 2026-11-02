## 準備工作



您可以使用單一網路攝影機或 iPhone／Android 裝置來控制多個 VTube Studio 執行個體。



若要這樣做，您首先必須啟動多次 VTube Studio。您可以按一下此按鈕來執行：



<br/>

<p align="center">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/start_new_vts_instance_button.png"/>

</p>

<br/>



或者，使用主 VTube Studio `.exe` 檔案旁的 `start_without_steam.bat` 檔案，請參閱[「不使用 Steam 啟動 VTube Studio」](https://github.com/rubujo/VTubeStudio/wiki/不使用-Steam-啟動)。現在您已經有多個 VTube Studio 同時執行中。



## 使用單一網路攝影機控制多個 VTube Studio 執行個體



您只需在各個 VTube Studio 視窗中多次選取同一個網路攝影機即可。追蹤運算僅會執行一次，因此在多個模型中使用同一個網路攝影機不會帶來額外的效能負擔。



## 使用單一 iPhone 或 Android 裝置控制多個 VTube Studio 執行個體



### 使用 iPhone／Android 網路追蹤時



**注意：** 如果使用 USB 而非網路連線，請向下滾動至「**使用 iPhone USB 連線時**」。



假設您啟動了 5 個 VTS 執行個體。當在同一個連接埠上重複啟動網路伺服器時，VTube Studio 會自動選擇下一個可用的連接埠並在那裡啟動。原本的連接埠號碼將會被劃上刪除線來表示。



<br/>

<p align="center">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/network_server_auto_ip.png"/>

</p>

<br/>



這 5 個執行個體將在以下連接埠上執行：



* **(A)** "VTube Studio" - 連接埠 25565

* **(B)** "VTube Studio Window 2" - 連接埠 25566

* **(C)** "VTube Studio Window 3" - 連接埠 25567

* **(D)** "VTube Studio Window 4" - 連接埠 25568

* **(E)** "VTube Studio Window 5" - 連接埠 25569



請注意，所有執行個體都必須開啟其網路伺服器才能正常運作。您現在可以使用智慧型手機在 iOS／Android App 中輸入其連接埠，連線至**上述任何一個執行個體**。假設您連線至連接埠 25566 的執行個體 **(B)**。該執行個體接著會將追蹤資料傳遞給 `<自身連接埠> - 1` 與 `<自身連接埠> + 1` 的執行個體，也就是向上與向下雙向傳遞資料。接收資料的執行個體會進一步接收資料並繼續傳遞，在兩個方向上建立起資料鏈。如果鏈結因某個連接埠沒有執行 VTube Studio 執行個體而中斷，資料將不會繼續往後傳遞。



這也意味著，如果您希望使用**兩支智慧型手機**在**同一台電腦上分別控制兩個不同的 VTube Studio 執行個體**，這兩個執行個體的連接埠號碼必須相隔至少 2 個連接埠，否則它們會嘗試互相傳送資料。



<br/>

<p align="center">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vtube_studio_multi_instance_1.png"/>

</p>

<br/>



### 使用 iPhone USB 連線時



其運作方式有些許不同。**由一個執行個體透過 USB 接收資料**，並傳遞給**另一個執行個體**。假設我們有以下 5 個執行個體正在執行：



* **(A)** "VTube Studio" - USB 伺服器已啟用，網路伺服器關閉，但選取了連接埠 **25565**。

* **(B)** "VTube Studio Window 2" - 連接埠 **25565**

* **(C)** "VTube Studio Window 3" - 連接埠 25566

* **(D)** "VTube Studio Window 4" - 連接埠 25567

* **(E)** "VTube Studio Window 5" - 連接埠 25568



請注意，執行個體 **(A)** 與 **(B)** 的網路伺服器選取了相同的連接埠。這之所以可行，是因為執行個體 **(A)** 啟用了 USB，這意味著其網路伺服器無法同時處於活動狀態。執行個體 **(A)** 透過 USB 接收資料，並將其轉發至其（已停用的）網路伺服器所設定的連接埠。正在該連接埠上執行的執行個體 **(B)** 將接收該資料，然後再次向下和向上傳遞，即傳送至連接埠 25564（該處沒有執行任何程式）與連接埠 25566（執行個體 **(C)**）。資料鏈從該處開始正常延續。



<br/>

<p align="center">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vtube_studio_multi_instance_2.png"/>

</p>

<br/>
