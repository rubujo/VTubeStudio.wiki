VTube Studio 僅透過 Steam 提供，所有更新都會以此方式分發。但是，下載後，**您可以不透過 Steam 直接啟動 VTube Studio**。



**注意：**

在未透過 Steam 啟動 VTube Studio 的情況下，[多人遊戲（VNet）](https://github.com/rubujo/VTubeStudio/wiki/多人遊戲)功能將無法使用。



請使用 VTube Studio 主要 `.exe` 檔案旁的 `start_without_steam.bat` 檔案來啟動 VTube Studio。



<br/>

<p align="center">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/start_without_steam.png"/>

</p>

<br/>



在 macOS 上，此檔案位於：`~/Library/Application Support/Steam/steamapps/common/VTube Studio`。由於 "Library" 資料夾在 macOS 上是隱藏的，因此存取該資料夾可能需要額外步驟。關於如何存取該資料夾的詳細資訊，請參閱此頁面：https://forums.macrumors.com/threads/how-to-find-steam-apps-folder-location-on-mac.2303715/



### 多次啟動 VTube Studio



使用 `start_without_steam.bat` 檔案，您甚至可以同時啟動多個 VTube Studio。



如果您已經啟動過一次 VTube Studio（無論是否透過 Steam 啟動），您還可以使用第一個設定分頁中的「啟動 VTube Studio」按鈕來多次啟動 VTube Studio。



<br/>

<p align="center">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/start_new_vts_instance_button.png"/>

</p>

<br/>



當您啟動多個 VTube Studio 執行個體時，您所選擇的網路伺服器以及 API 連接埠會已被佔用，因此它們將會在下一個可用的連接埠上自動啟動。



接著，您可以使用多個網路攝影機或多台智慧型手機來分別控制模型。您也可以只使用單一網路攝影機控制多個 VTube Studio 執行個體。

當您多次啟動 VTube Studio 時，各視窗將會有不同的標題（僅限 Windows，macOS 不支援），因此 OBS 可以輕鬆地分別擷取它們。



<br/>

<p align="center">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vts_multi_window_title.png" width="730px"/>

</p>

<br/>



現在，您可以使用多個（不同連接埠的）網路攝影機或智慧型手機來控制不同的 VTube Studio 執行個體。您還可以將單一網路攝影機或 iPhone／Android 裝置用於多個 VTube Studio 執行個體，讓它們共用相同的追蹤資料。在這種情況下，人臉追蹤只會執行一次，因此不會產生額外的 CPU 負擔。



想要了解如何操作，請參閱[使用單一網路攝影機或 iPhone／Android 裝置控制多個模型](https://github.com/rubujo/VTubeStudio/wiki/使用單一網路攝影機或-iPhone／Android-裝置控制多個模型)頁面。



<br/>

<p align="center">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/multi_vts.gif" width="740px"/>

</p>

<br/>



如果您購買了 `Remove Watermark DLC`，首次需要透過 Steam 啟動應用程式至少一次完成驗證，之後該 DLC 亦可在該電腦上不透過 Steam（且完全離線）正常使用。
