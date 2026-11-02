## 設定檔案



按一下主選單中的設定圖示（齒輪圖示）後，將會顯示設定畫面。它包含多個分頁、一個說明圖示（連結至本手冊），以及一個允許您變更介面語言的語言選擇器按鈕（需要重新啟動應用程式）。



全域（非特定模型）設定儲存在以下檔案中：



`<VTS應用程式路徑>/VTube Studio_Data/StreamingAssets/Config/vts_config.json`



## 一般設定（雜項）



<p float="left">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/settings_main_1.jpg" width="290" /> 

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/settings_main_2.jpg" width="290" /> 

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/settings_mouse.jpg" width="290" /> 

</p>



在此處，您可以購買 **VTube Studio PRO（僅限 iOS／Android）** 。在 iOS 上，此畫面中還有一個用於恢復購買的按鈕。



此外，還有一些用於隱藏 VTS 標誌、記住場景（重新啟動時儲存開啟的背景與模型）等的一般設定。



接下來是「串流至電腦」設定。這是用於將手機連接到電腦，將人臉追蹤資料串流傳輸到電腦端應用程式。此部分將在「**[串流到 Mac／電腦](https://github.com/rubujo/VTubeStudio/wiki/串流到-Mac／電腦)**」章節中進行說明。在 iOS 裝置上，您也可以在此處啟動 USB 連線作為 Wi-Fi 的替代方案。建議使用 USB，因為它似乎比 Wi-Fi 更穩定可靠。在 Android 上遺憾的是目前無法使用此選項。



最後是「滑鼠輸入設定」。這允許您除了人臉追蹤之外，還可以使用滑鼠／手指位置作為輸入參數來為模型製作動畫。您可以選取像素單位的 **X 軸範圍**與 **Y 軸範圍**。此範圍將對應至 X 與 Y 的 [-1, 1]。透過此設定，例如可以讓模型的眼睛跟隨您的手指或滑鼠游標。這裡還會顯示可用於觸發快速鍵的滑鼠點擊（左鍵、右鍵、中鍵）。在智慧型手機應用程式中，可透過單指觸控螢幕（左鍵點擊）、雙指觸控（右鍵點擊）與三指觸控（中鍵點擊）來觸發這些滑鼠點擊。



## 一般設定（語音唇音同步）



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/mouth_vowel_example_video.gif|width=582px]]



VTube Studio 支援語音唇音同步。這可以使用麥克風錄製的聲音來替代或改善攝影機的嘴部追蹤。



此功能目前已在 Windows、macOS、Android 和 iOS 上提供。如需更多資訊，請參閱「[唇音同步](https://github.com/rubujo/VTubeStudio/wiki/唇音同步)」。



## 攝影機設定（iPhone／Android）



<p float="left">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/ar_cam_config.jpg" width="290" /> 

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/sensitivity_settings.jpg" width="290" /> 

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/blink_fix.jpg" width="290" /> 

</p>



此設定分頁可讓您變更與算繪及相機相關的設定：



* **擴增實境（AR）相機設定**

  * 變更人臉追蹤相機 FPS。這不會影響應用程式本身的影格率。

  * 變更是否顯示相機預覽。如果您想確保臉部永遠不會顯示在智慧型手機螢幕上，可以在此處進行設定（請參閱第三張圖）。

  * 變更是否在臉上顯示人臉遮罩。



* **追蹤設定**

  * 變更失去人臉追蹤時模型的行為。您可以讓模型在失去人臉時保持目前姿勢，或是讓它回到預設姿勢。

  * 變更同步眨眼行為：

    * 若選取「一律」（Always），則左眼和右眼的 EyeOpen 數值將始終設定為兩者的平均值。

    * 若選取「當人臉轉動時」（When face is rotated），當您的頭部轉向側面過多時，雙眼的 EyeOpen 數值將會同步。這將使用頭部轉向一側時仍然可見的那隻眼睛的數值。

  * iOS／Android 人臉追蹤器的各項靈敏度。例如，如果您的嘴巴張開得不夠大，快速的解決方法可能是增加此處的靈敏度。



* **iOS 眨眼修正**

  * 由於 iOS 人臉追蹤近期的一個錯誤，眨眼時您的 HeadY 參數會非常輕微地向上抽動。在 Apple 官方修復之前（希望能盡快），可以使用這些滑桿來抵消這個現象。建議將 Y 設定在 30-45 左右，但請測試哪種數值適合您。X 通常可以保留為 0。根據您的 Live2D 模型，由於此效果非常輕微，您可能完全不需要進行此項設定。



* **畫質與特效**

  * 開啟反鋸齒（FXAA，模型邊緣更平滑，但會消耗效能，不建議在行動裝置上開啟）。

  * 變更應用程式 FPS。VSync 表示 FPS 將與您的螢幕更新率同步。在電腦上建議開啟以防止畫面撕裂。

  * **人臉追蹤 V2（Tracking V2）：** 新增多項實驗性的 iOS 追蹤改進。請謹慎使用！

    * **更好的眨單眼：** 當一隻眼睛完全閉合而另一隻眼睛沒有閉合時，這會強制讓微張的眼睛張得更開一些。這使得眨單眼更容易／效果更好。

    * **更好的皺眉：** 透過放低眉毛自動做出更多皺眉動作。這是透過偵測眉毛下壓並在該情況下扣除一定的 MouthSmile 數值來實現的。



* **錄製螢幕**

  * 僅限智慧型手機。讓您直接錄製螢幕畫面，包括麥克風聲音。錄製時右下角會顯示一個紅色小圓點。隨時點擊它即可停止錄製。



## 攝影機設定（macOS／Windows 上的網路攝影機）



從 VTube Studio 的 Steam 版本開始，您可以使用網路攝影機進行人臉追蹤。請注意，如同 iPhone／Android 版本一樣，您的網路攝影機畫面絕不會在 VTube Studio 中顯示。



**VTube Studio 中沒有任何方式可以顯示網路攝影機視訊，且 VTube Studio 也沒有任何可以實現該功能的程式碼。**



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/face_track_win.png]]



此處的大多數設定都淺顯易懂。一般而言，建議使用 1280x720 的解析度與至少 10 以上的 FPS 以獲得良好的追蹤效果。對於眼部與眨眼追蹤更是如此。



勾選「啟動 VTS 時，同時開啟網路攝影機」後，在啟動 VTube Studio 場景載入完成幾秒後，攝影機將會自動啟動。



首次啟動網路攝影機後，請在做出自然中立表情並直視攝影機的同時按下「校準」。您的校準資料會被儲存，因此即使重新啟動 VTube Studio 也不需要再次校準，但如果您覺得模型的角度與您的臉部相比看起來不正確，您可以隨時重新校準。網路攝影機校準資料儲存在以下檔案中：



`<VTS應用程式路徑>/VTube Studio_Data/StreamingAssets/Config/webcam_calibration.json`



有關不同人臉追蹤品質等級的詳細資訊，請參考在 VTube Studio 中選取它們時顯示的說明。**重要事項：僅第 5 級（Level 5）支援單眼眨眼。**



開啟攝影機後，攝影機會立即進行校準。您也可以在之後透過按鈕或快速鍵手動進行校準。這會將人臉位置重設為正視前方。**校準非常重要，因此執行校準時請務必以中立表情直視攝影機。**



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/face_track_win_2.png]]



網路攝影機追蹤設定可用於自訂計算人臉追蹤數值的行為方式。同樣地，大多數設定都一目了然。嘗試不同的數值，直到找到適合您的配置。「**同步眨眼**」與「**網路攝影機參數計算模式**」將進行更詳細的說明。



### 同步眨眼：



使用此設定，可以在遇到奇怪的眨眼行為時將雙眼同步。建議將其設定為「當人臉轉動時」（When face is rotated）。其作用是：當臉部向左／右旋轉到追蹤器看不到其中一隻眼睛的程度時，將使用另一隻可見的眼睛來控制眨眼。



### 網路攝影機參數計算模式：



**「自動模式（A）」（Automatic**） 是舊版方式。如果這對您有效，歡迎繼續使用。這需要約 10 秒鐘的初始熱身階段（請參閱 VTube Studio 中的說明）。新的 「**手動模式（B）」（Manual）** （目前為預設）模式不需要熱身，且對多數人在多數情況下可能更準確。



對於「**手動模式（B）** 」，重要的是將靈敏度滑桿設定為適合您的數值，並且**始終以中立表情直視攝影機進行一次校準**。這些滑桿僅對網路攝影機追蹤有效。如果您想為智慧型手機追蹤設定靈敏度，請在 Android／iOS 版本中使用相同的滑桿。
