## 重要必讀：我該如何在 OBS 中錄影／直播？



* **請勿使用綠幕去背。** VTube Studio 原生支援多種無需綠幕的純淨**透明背景**擷取技術。

* 在 Windows 系統上，強烈建議使用 **Spout2**。它速度極快、幾乎不佔用 CPU，且完全不會擷取到 VTube Studio 的操作介面 UI。詳情請參閱下一節說明。

* 在 macOS 系統上，可使用一般的「遊戲擷取」或「NDI」（亦支援透明視訊串流）。不過 NDI 可能會消耗較多 CPU 資源。



## 使用 Spout2 串流至 OBS（隱藏操作介面、透明背景）



**僅限 WINDOWS 系統**。這是官方**最推薦**的 VTube Studio OBS 擷取方案，原因如下：



* **速度極快 **（幾乎零 CPU 佔用，完全透過 GPU 記憶體高速傳輸）。

* 畫質極高且原生支援透明通道（完全無需使用綠幕色彩去背）。

* 完全不會擷取到 VTube Studio 的按鈕與操作介面 UI。

* 完美支援同時多開任意數量的 VTube Studio 視窗（多開教學請參閱[不使用 Steam 啟動](https://github.com/rubujo/VTubeStudio/wiki/不使用-Steam-啟動)）。



若要使用 Spout2，您必須先在電腦上安裝 OBS 的 Spout2 外掛程式。



### ⚠️ 重要提醒：Spout2 官方教學曾提及「Resize Output (source size)」。若您閱讀官方教學，請千萬不要勾選此步驟，否則可能會弄亂您的 OBS 場景配置！！！ ⚠️



您可以從此處下載 Spout2 OBS 外掛程式：https://github.com/Off-World-Live/obs-spout2-plugin/releases



請注意針對不同的 OBS 版本（例如 OBS v27、v28、v29、v30...）下載對應版本的 Spout2 外掛。



**若安裝失敗**，請嘗試使用另一個安裝程式（官方提供手動「manual」與自動「automatic」兩種安裝包），並嘗試以系統管理員身分執行安裝程式。



安裝外掛後，請在 VTube Studio 中開啟 Spout2 開關：



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/turn_on_spout2.png]]



最後，在 OBS 中新增一個「Spout2 來源（Spout2 Capture）」，如下圖所示：



若要在 OBS 中獲得最準確的色彩表現，請務必將「**混合模式（Composite mode）** 」設定為「**預乘 Alpha（Premultiplied Alpha）** 」。如果您的模型包含半透明部位，或者您啟用了泛光（Bloom）等[後製視覺特效](https://github.com/rubujo/VTubeStudio/wiki/視覺效果)，此設定至關重要。若未使用預乘 Alpha，這些光影特效若未置於模型上方會被硬生生裁切截斷，或者顏色會產生異常。使用預乘 Alpha 時，請確保在 VTube Studio 中將背景選取為「透明黑色（TRANSPARENT BLACK）」。



*注意：*除了選擇「First available sender」之外，您也可以在此處直接指定 **"VTubeStudioSpout"**。如果您啟動了多個 VTS 視窗，它們會依序顯示為 **"VTubeStudioSpout2"**、**"VTubeStudioSpout3"**……以此類推。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/obs_spout2_settings.png]]



若要使用透明背景（強烈建議使用），請確保在 VTube Studio 中選取了「檢色器背景」，並開啟「擷取時透明」。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/obs_2.png|width=526px]]



## 使用一般遊戲擷取進行 OBS 錄製（透明背景）



在電腦版 VTube Studio 中，選擇**檢色器背景**。在 Windows 上開啟「擷取時透明」選項，在 OBS 擷取視窗畫面時背景就會自動變成透明，**完全不需要使用綠幕／色度去背**。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/obs_2.png|width=526px]]



**在 macOS 系統上，OBS 不支援此透明擷取功能**，因此請在此處挑選任意單色背景。接著可以在 OBS 中透過「**色度金鑰（色度去背，Chroma Key）** 」濾鏡將該背景顏色去背去除。請注意：背景顏色不可與 Live2D 模型身上的顏色重複，否則模型的相應部位也會被意外挖空變透明。



在 OBS 中新增背景後，新增一個 VTube Studio 擷取來源。請在來源清單中選擇「**遊戲擷取（Game Capture）** 」。此來源支援透明背景，但僅適用於 Windows 平台。

在 macOS 上，類似的選項稱為 **"Syphon Client"**，但在 macOS 10.14 Mojave 之後的版本已無法正常運作，因此在 Mac 上需要使用一般「視窗擷取」搭配色度去背濾鏡。



<p float="left">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/obs_4.png" width="394" /> 

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/obs_5.png" width="394" /> 

</p>



此時擷取畫面已處於啟用狀態。在 macOS 上，您需要在來源上**按滑鼠右鍵 → 濾鏡 → 新增濾鏡 → 色度金鑰（Chroma Key**） 來去除綠幕（或您設定的背景色）。



現在您可以直接在 VTube Studio 中或在 OBS 畫布中隨意拖曳、縮放與旋轉模型，將角色擺放在畫面的任何位置。



或者，您也可以使用 VTube Studio 內建的**虛擬攝影機（Virtual Webcam**） 功能或 **NDI** 來生成攝影機視訊串流，直接在 Zoom、Discord 等應用程式中作為視訊鏡頭使用（詳情請參閱常見問答）。



## 使用 NDI 串流至 OBS（隱藏操作介面、透明背景）



雖然官方最推薦使用 Spout2 或遊戲擷取，但您亦可選擇使用虛擬攝影機或 NewTek NDI（Network Device Interface）來生成高品質的視訊串流，作為 OBS 的輸入訊號源。



NDI 串流的畫質與延遲表現極佳，原生支援透明背景（完全無需綠幕去背），且絕對不會錄製到 VTube Studio 的 UI 介面。使用 NDI 時 VTS 的 CPU 佔用率可能會略有上升。OBS 針對 Windows 與 macOS 皆提供了對應的 NDI 外掛。



**OBS NDI 外掛介紹頁面：** https://obsproject.com/forum/resources/obs-ndi-newtek-ndi%E2%84%A2-integration-into-obs-studio.528/



**OBS NDI 外掛下載（Win／Mac）：** https://github.com/Palakis/obs-ndi/releases/tag/4.9.1



若要使用 NDI，請從上述 GitHub 頁面下載對應安裝檔（Windows 為 `.exe`，macOS 為 `.pkg`）並完成安裝。接著在 VTube Studio 的 「**相機設定」分頁**中**開啟 NDI 開關**。雖然技術上可行，但強烈建議不要同時開啟 NDI 與虛擬攝影機。



VTube Studio 允許您在 NDI 4 與 NDI 5 之間切換。若您的電腦運作順暢不卡頓，建議優先使用 NDI 5。此外，VTube Studio 生成的 NDI 串流在整個區域網路上皆可被搜尋讀取，因此您甚至可以在另一台獨立的電腦上執行 OBS 來接收來自 VTS 的 NDI 視訊串流（除非本機防火牆或區網設定阻擋）。



虛擬攝影機僅支援單一輸出串流，而 NDI 則不同：若您多開了多個 VTS 視窗，所有視窗都會以帶有編號的獨立 NDI 來源呈現在 OBS 中。



在 OBS 的 NDI 來源設定中，官方建議以下配置：



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/obs_ndi.png]]



## 使用虛擬攝影機串流至 OBS（隱藏操作介面、透明背景）



此功能的運作原理與 NDI 類似。只需在 **VTube Studio 設定中啟用虛擬攝影機**，切換至檢色器背景並確認勾選了「**在 OBS 中透明（Transparent in OBS）** 」。



此時在 OBS 中新增「視訊擷取裝置」，您應該會看到名為 **"VTubeStudioCam"** 的攝影機選項。將其新增至場景中，並參考以下設定進行配置（解析度除外）：



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/obs_virtual_webcam_settings.png]]



## OBS 常見疑難排解



### 找不到虛擬攝影機，或是畫面呈現一片綠色！



請確認您已在 VTube Studio 中確實開啟了虛擬攝影機服務。請進入 VTube Studio 的相機設定中，檢查「啟用虛擬攝影機」開關是否已開啟。



### OBS 無法擷取 VTube Studio 畫面



請嘗試同時**以系統管理員身分執行 OBS 與 VTube Studio**。操作步驟請參閱[以系統管理員身分啟動](https://github.com/rubujo/VTubeStudio/wiki/以系統管理員身分啟動)說明頁面。



此外，某些軟體（例如 **RTSS RivaTuner Statistics Server**）可能會阻擋 OBS 正常 Hook 擷取特定應用程式（如 VTube Studio），若有安裝請暫時關閉。



### 我的遊戲擷取或 Spout2 擷取完全無法運作（黑畫面）！



請確認 OBS 正以系統管理員身分執行。



此外，如果您使用的是筆記型電腦（或配備多張顯示卡的電腦主機），而遊戲擷取或 Spout2 擷取只呈現全黑或完全看不見畫面，這通常是因為 VTube Studio 與 OBS 運行在不同的顯示卡上！許多筆電配備了一張內顯（`Integrated GPU`，整合於 CPU 中）與一張獨立顯卡（`Dedicated GPU`）。請確認 OBS 與 VTS **皆設定於相同的獨立顯示卡（獨顯**） 上執行。



詳細的跨顯卡設定步驟請參閱 OBS 官方指引：https://obsproject.com/kb/gpu-selection-guide



[[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/gpu_selection_obs.png]]](https://obsproject.com/kb/gpu-selection-guide)
