# Sony mocopi 追蹤器



您可以在 VTube Studio 中使用 [Sony mocopi 追蹤器](https://www.bhphotovideo.com/c/product/1794690-REG/sony_qmss1_uscx_mocopi_mobile_motion_capture.html)來進行身體的動態捕捉。



***



### 本頁面亦提供日文版本：



**日文教學：** https://xyn.sony.net/ja/developer/technical/mocopi/mocopi_vtubestudio_howto



***



VTube Studio 會將您的 3D 身體動作即時轉換為追蹤參數，讓您可以輕鬆應用於 2D 模型中，包含身體運動、頭部轉動、腿部動作以及手臂／手部動作。



VTube Studio 可在 **Windows** 與 **macOS** 上接收並使用 mocopi 資料。



<br>

<img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/mocopi_example_dance.gif" width="690" />

<br>



## 範例模型



Sony mocopi 團隊提供了一款專為 VTube Studio 設定且支援所有 mocopi 參數的 Live2D 範例模型。如果您想體驗 mocopi 功能，或希望以範例模型作為製作自己模型的參考，可以在此免費下載：



https://www.sony.co.jp/en/Products/mocopi-dev/en/downloads/DownloadInfo.html#RAYNOS



下載的檔案名稱為 `RAYNOS-chan-avatar_for_VTubeStudio_v1.0.0.zip​`



**注意：** 該模型可自由在直播中使用，但可能包含某些規範限制。下載模型前請務必詳閱隨附的*角色授權合約（Character License Agreement）*。



## 設定步驟



第一步是設定您的 mocopi 裝置以將資料傳送至 VTube Studio。mocopi 裝置無法直接透過藍牙連線到 VTube Studio，必須透過 mocopi **iOS／Android** 應用程式或 Windows **電腦版應用程式**中繼。



* **mocopi iOS／Android 應用程式：** 在您的智慧型手機上執行，接收來自 mocopi 追蹤器的感應資料，接著透過區域網路／Wi-Fi 將資料傳送至電腦上的 VTube Studio。

  * **免費**。

  * 更多資訊：https://www.sony.co.jp/en/Products/mocopi-dev/en/documents/ReceiverPlugin/SendData.html



* **mocopi 電腦桌面應用程式（PC app）：** 直接在您的 PC 上執行並接收來自 mocopi 追蹤器的資料。此方式需要搭配 [Sony mocopi USB 感應資料接收器（sensor data receiver）](https://www.bhphotovideo.com/c/product/1878122-REG/sony_qmpr1_sensor_data_receiver_for.html)並插在電腦的 USB 連接埠上，隨後透過本地網路傳送到同一台 PC 上的 VTube Studio。

  * 電腦版應用程式搭配 USB 接收器需**按月訂閱**。

  * 更多資訊：https://www.sony.co.jp/en/Products/mocopi-dev/en/documents/mocopiPC/HowTo_mocopiPC.html



這兩款應用程式的基本使用流程相同：連線您的 mocopi 裝置，接著設定與 VTube Studio 的連線。連線至 VTube Studio 時，請在 VTube Studio 中的 mocopi 設定頁面查看您的 IP 位址與指定的連接埠（Port）。然後將該 **IP** 與**連接埠**填入 mocopi 應用程式的第三方連線設定中。



接著在 mocopi 應用程式中點擊「開始傳送資料」（Start sending data），並確認 VTube Studio 內的 mocopi 接收器開關已開啟。此時您應該會在 VTube Studio 中看到連線已建立，且 mocopi 追蹤資料已可正常取用。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/mocopi_1.png]]



## 支援的參數



在設定模型時，VTube Studio 預設會在追蹤參數清單中隱藏 mocopi 相關參數。如果您想使用 mocopi，請確保在 VTube Studio 的 mocopi 設定中開啟 「**顯示追蹤參數」（Show tracking parameters）** 。



**關於 mocopi 追蹤參數範圍的重要說明：** 下方清單中列出的參數範圍僅為 VTube Studio 在建立新參數對應時採用的預設最小／最大值。對於某些參數（例如 `MocopiAngleX`，標示範圍為 [-30, 30]），數值實際上可以遠超出此範圍。而對於標示 [-180, 180] 範圍的參數，則無法超出該範圍：一旦參數達到一端邊界，便會瞬間跳轉至另一端（360° 旋轉，以 0 為中心，向兩側各 180°）。



關於各參數與運動範圍如何運作的詳細資訊，強烈建議參考 Sony 提供的 mocopi Live2D 範例模型（上方連結）。



在 VTube Studio 的 mocopi 設定中開啟「**顯示追蹤參數**」後，即可使用以下參數：



* `MocopiConnected`

  * **範圍：** [0, 1]

  * **說明：** 當 VTube Studio 的 mocopi 接收器關閉或目前未接收到資料時為 0；接收到 mocopi 資料時為 1。

* `MocopiHipAngleZ`

  * **範圍：** [-30, 30]

  * **說明：** 臀部左右擺動角度。負值為向左，正值為向右。

* `MocopiAngleX`

  * **範圍：** [-30, 30]

  * **說明：** 頭部左右旋轉（搖頭）。

* `MocopiAngleY`

  * **範圍：** [-30, 30]

  * **說明：** 頭部上下旋轉（點頭）。

* `MocopiAngleZ`

  * **範圍：** [-30, 30]

  * **說明：** 頭部向左／右側傾斜。

* `MocopiBodyAngleX`

  * **範圍：** [-10, 10]

  * **說明：** 身體左右旋轉。

* `MocopiBodyAngleY`

  * **範圍：** [-10, 10]

  * **說明：** 身體向前／後傾斜旋轉。

* `MocopiBodyAngleZ`

  * **範圍：** [-10, 10]

  * **說明：** 身體向左／右側傾斜旋。

* `MocopiBodyPositionX`

  * **範圍：** [-1, 1]

  * **說明：** 身體絕對座標位置：X。

* `MocopiBodyPositionY`

  * **範圍：** [-1, 1]

  * **說明：** 身體絕對座標位置：Y。

* `MocopiBodyPositionZ`

  * **範圍：** [-1, 1]

  * **說明：** 身體絕對座標位置：Z。

* `MocopiUpperArmLeftAngleY` ／ `MocopiUpperArmRightAngleY`

  * **範圍：** [-90, 90]

  * **說明：** 左／右上手臂向前／後旋轉。

* `MocopiUpperArmLeftAngleZ` ／ `MocopiUpperArmRightAngleZ`

  * **範圍：** [-180, 180]

  * **說明：** 左／右上手臂向上／下旋轉（360° 旋轉）。

* `MocopiLowerArmLeftAngleX` ／ `MocopiLowerArmRightAngleX`

  * **範圍：** [-180, 180]

  * **說明：** 左／右手腕旋轉（360° 旋轉）。

* `MocopiLowerArmLeftAngleY` ／ `MocopiLowerArmRightAngleY`

  * **範圍：** [-90, 90]

  * **說明：** 左／右下手臂向前／後旋轉。

* `MocopiLowerArmLeftAngleZ` ／ `MocopiLowerArmRightAngleZ`

  * **範圍：** [-180, 180]

  * **說明：** 左／右下手臂彎曲（360° 旋轉）。當上手臂向內指時數值可能變為負數。

* `MocopiUpperLegLeftAngleY` ／ `MocopiUpperLegRightAngleY`

  * **範圍：** [-30, 30]

  * **說明：** 左／右大腿向前／後旋轉。

* `MocopiUpperLegLeftAngleZ` ／ `MocopiUpperLegRightAngleZ`

  * **範圍：** [-30, 30]

  * **說明：** 左／右大腿向側邊外開旋轉。

* `MocopiLowerLegLeftAngleY` ／ `MocopiLowerLegRightAngleY`

  * **範圍：** [-30, 30]

  * **說明：** 左／右小腿向前／後彎曲旋轉。

* `MocopiLowerLegLeftAngleZ` ／ `MocopiLowerLegRightAngle`

  * **範圍：** [-30, 30]

  * **說明：** 左／右小腿向側邊旋轉。



## 與網路攝影機／iOS／Android 追蹤搭配使用



使用 mocopi 時，所有一般的追蹤參數仍然照常運作。您可以將其與網路攝影機或智慧型手機的臉部追蹤完美結合。



若您希望使用 mocopi 來追蹤頭部旋轉，可以使用以下參數：`MocopiAngleX`、`MocopiAngleY`、`MocopiAngleZ`。



當 VTube Studio 中的 mocopi 接收器關閉，或是尚未接收到來自 mocopi 追蹤器的資料時，這些參數會自動退回改用網路攝影機或智慧型手機追蹤器所提供的頭部追蹤資料。



當 VTube Studio 停止接收來自 mocopi 追蹤器的資料時，所有 mocopi 追蹤參數都會平滑淡出歸零。



## 疑難排解與常見問題



### 如果同時有多組 mocopi 追蹤器在傳送資料會怎樣？



VTube Studio 一次只能接收來自單一 mocopi 追蹤器的資料。多餘的追蹤器所傳送的資料將會被自動忽略。



### 當我將 mocopi 手機應用程式移至背景執行時，它會停止傳送資料，該怎麼辦？



在 Android 裝置上，系統為了省電，通常會在應用程式處於背景時限制其存取藍牙或區域網路。這會導致背景運行的 mocopi 應用程式中斷與 mocopi 追蹤器（藍牙）或與 VTube Studio（Wi-Fi）的連線。



要解決此問題，請在 Android 系統設定中確認 mocopi 應用程式已關閉所有省電與電池最佳化限制，確保其擁有不受限的背景電池使用權限。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/mocopi_battery.jpg]]
