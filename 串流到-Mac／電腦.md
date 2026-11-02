VTube Studio 最核心的使用情境，是利用智慧型手機進行高精準度的人臉追蹤，並在 Mac／PC 電腦版應用程式中渲染您的模型，接著透過 OBS（或類似的錄影／直播軟體）將畫面串流至 YouTube 或 Twitch。任何 Windows／macOS 上的錄影與串流軟體皆能與 VTube Studio 完美搭配運作。



關於如何在 VTube Studio 中搭配使用 OBS（或其他錄製／串流軟體），請參閱[「使用 OBS 錄製／串流」](https://github.com/rubujo/VTubeStudio/wiki/使用-OBS-錄製／串流)頁面。



如果您使用 iPhone／iPad 進行追蹤，可以選擇透過 Wi-Fi 無線網路或 USB 有線連接將臉部追蹤資料串流至電腦版。若使用 Android 裝置，則僅支援 Wi-Fi 連線。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_top.png]]

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/bunny_point.png|alt="重要重點！！"|height=59px|width=189px]]<br/>

VTube Studio 透過您的區域網路（TCP／UDP）或 USB 將臉部追蹤資料從智慧型手機傳輸至 PC 或 Mac。根據您家庭網路的配置環境，有時可能會遇到連線問題，最常見的原因是本機防火牆阻擋。更多疑難排解資訊請參閱此章節：



[連線問題＆故障排除](https://github.com/rubujo/VTubeStudio/wiki/連線問題＆故障排除)

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_bottom.png]]



## 透過 Wi-Fi 串流 —— PC／Mac 端事前準備



將臉部追蹤資料從手機透過 Wi-Fi 串流至 PC／Mac 非常簡單。首先，請確保您的智慧型手機與 PC／Mac 連線至同一個區域網路（同一台 Wi-Fi 路由器），否則兩者將無法互相辨識通訊。



接著啟動電腦桌面版應用程式。在設定選單中選擇連接埠（Port，建議初次使用時先保留預設的 `25565`），然後開啟伺服器開關。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/connection_server.png]]



這會在您電腦的所有可用網路介面卡上啟動 VTube Studio 伺服器服務。由於電腦可能安裝了多張網卡（如乙太網路、Wi-Fi、虛擬網卡），點擊 「**顯示 IP 清單」（Show IP list**） 按鈕時可能會看到多組 IP 位址。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/ip_vx.png]]



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_top.png]]

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/bunny_point.png|alt="重要重點！！"|height=59px|width=189px]]<br/>

雖然此處顯示的 IPv4 位址通常為本機內部虛擬位址，無法直接從外部網際網路存取；但顯示的 IPv6 位址極有可能是公開的實體 IP 位址！若您將設定畫面截圖分享至網路上，請務必先將這些 IP 位址塗黑遮蔽，確保資訊安全！

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_bottom.png]]

<br/>



初次啟動伺服器時，畫面上可能會跳出 Windows Defender 防火牆的安全性提示。請務必勾選「私人網路」並點擊「允許存取」。否則手機將會被防火牆阻擋，無法連線至電腦版應用程式。



此時伺服器已處於啟用狀態，並開始監聽來自手機應用程式的連線請求。請保持此狀態。



## 透過 Wi-Fi 串流 —— 手機應用程式端連線



接下來，請開啟智慧型手機上的 VTS 應用程式。在設定中，您可以手動輸入電腦桌面版顯示的 IP 位址與連接埠，也可以點擊 「**搜尋伺服器」（Find Server**） 按鈕自動搜尋區網內的伺服器並自動填入 IP 與連接埠。此搜尋過程通常不超過 5 秒鐘。



<p float="left">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/server_scan.png" width="290" />

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/settings_main_2.jpg" width="290" />

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/smartphone_connected_real.png" width="290" />

</p>



現在，點擊「連線至電腦」（Connect to PC）。手機應用程式將會建立與伺服器的連線。若因故中途斷線，應用程式會自動嘗試重新建立連線。



**恭喜！** 您現在已成功將臉部追蹤資料即時串流至電腦。您可以在電腦桌面版中開啟任何 VTS 模型，模型將即時跟隨手機的臉部追蹤動態做出反應。如果您願意，也可以同時在手機上載入相同或不同的模型。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_top.png]]

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/bunny_point.png|alt="重要重點！！"|height=59px|width=189px]]<br/>

將資料串流至電腦時，智慧型手機上並不需要開啟任何模型。事實上，出於手機散熱與運算效能考量，強烈建議不要在手機上開啟模型。使用「串流模式（Streaming Mode）」時，連線成功後手機上已開啟的模型將會被自動卸載。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_bottom.png]]



## Wi-Fi 以外的替代方案：iOS 透過 USB 有線串流至 PC／Mac



⚠️ **重要提醒：** 在 Windows 系統上，如果您想透過 **USB** 連線您的 iPhone／iPad，必須安裝 [iTunes](https://apps.microsoft.com/detail/9PB2MZ1ZMB1S?hl=zh-tw&gl=tw) 或 [Apple 裝置](https://apps.microsoft.com/detail/9NP83LWLPZ9K?hl=zh-tw&gl=tw)應用程式。如果安裝 iTunes，它平時不需要保持開啟，只需初次啟動過一次即可。原因是它會在 Windows 背景啟動與 iOS 裝置通訊所必需的系統服務，VTube Studio 隨後才能透過該背景服務連線至您的 iPhone／iPad。 ⚠️



若您使用 iPhone／iPad 進行追蹤，亦可使用有線 USB 連接來即時傳輸臉部追蹤資料。有線傳輸極為可靠，連線穩定度優於 Wi-Fi。目前這是官方最為推薦的臉部追蹤資料傳輸方式。



若要啟動 USB 連線，請先在手機端開啟「連線 USB」（Connect USB）開關。如果當前正處於與電腦的 Wi-Fi 臉部追蹤連線狀態，此操作會自動中斷 Wi-Fi 連線，因為兩者無法同時運作。接著在 PC／Mac 電腦版軟體中同樣開啟「連線 USB」開關。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/usb_con_pc_1.png]]



如果您的裝置未出現在清單中或連線失敗，請依序檢查以下事項：

* iOS 裝置已透過 USB 傳輸線確實連接至電腦。

* iOS 裝置處於已解鎖狀態，且正開啟執行 VTube Studio 應用程式。

* iOS 上的應用程式顯示「USB started. Waiting for PC app to connect.（USB 已啟動，正在等待電腦版連線）」。

* iPhone 已與電腦完成「信任配對」（手機螢幕必須點選「信任這部電腦」）。您可以透過確認電腦上的 iTunes 能否讀取 iPhone 內容來驗證此點。

* **重要：請確認您已從微軟商店（Windows App Store）安裝了 iTunes 或 Apple 裝置（Apple Devices）應用程式！** iTunes 會在 Windows／macOS 背景啟動與 iPhone 通訊所需的系統服務。iTunes 平時不需要持續開啟，但請確保已安裝且至少啟動過一次。若 USB 連線失敗，可嘗試在啟動 VTube Studio 之前先將 iTunes 開啟一次。
