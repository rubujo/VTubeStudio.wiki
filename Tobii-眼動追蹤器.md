## 什麼是 Tobii 追蹤器？



在 **Windows** 上，您可以使用 [Tobii Eye Tracker 5 或 4C](https://gaming.tobii.com/product/eye-tracker-5/) 來改善眼部與頭部的追蹤資料。



其他 Tobii 追蹤器**未經官方支援或測試**。



這些是可以安裝在螢幕底部的特殊追蹤器。它們不會進行任何面部特徵追蹤（例如嘴巴、眉毛等），但可以針對您在螢幕上的**頭部位置／旋轉**以及**視線注視位置**提供**非常精確的追蹤**。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/tobii_tracker_img.png|alt="Tobii Eye Tracker 5"]]



_**重要事項：** _ 如果您使用的是 **Tobii 4C 追蹤器**，且希望在眼部追蹤之外同時使用頭部追蹤，則需要安裝 **Tobii Experience** 的特殊測試版驅動程式。如需更多資訊，請查看[此頁面](https://help.tobii.com/hc/en-us/articles/4408130344337-Head-tracking-is-no-longer-working-for-those-using-Tobii-Core)。下文亦將對此進行更詳細的說明。



## 如何使用？



您可以在以下畫面（僅在 Windows 上顯示）設定 Tobii 眼部與頭部追蹤：



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/tobii_basic.png|alt="Tobii Eye Tracker 設定"]]



請確保您的 Tobii 眼動追蹤器已連接至電腦且運作正常（在 VTube Studio 之外）。為確認這一點，請遵循 Tobii 為該追蹤器提供的設定指南，包括**安裝所有必要的驅動程式／軟體**以及正確**校準 Tobii 追蹤器**。



### 針對 Tobii Eye Tracker 5



1. 前往 https://gaming.tobii.com/getstarted/

2. 選取 `"Tobii Eyetracking"`

3. 選取 `"Tobii Eye Tracker 5"`

4. 按一下 `"Download Driver"` 並安裝以安裝 `"Tobii Experience"`。

5. 執行 `"Tobii Experience"` 確保其與您的裝置搭配良好並完成校準。



### 針對 Tobii Eye Tracker 4C



針對 Tobii 4C，**除非使用測試版驅動程式，否則不支援頭部追蹤**。若使用該測試版驅動程式，您可能會失去部分 Tobii-Windows 協助工具功能。



如果不使用測試版驅動程式，您在 VTube Studio 中將僅能使用眼部追蹤。



1. 前往 https://gaming.tobii.com/getstarted/

2. 選取 `"Tobii Eyetracking"`

3. 選取 `"Tobii Eye Tracker 4C"`

4. 選取 `"Tobii Experience - beta only"`，然後按一下 `"Download Driver"` 並安裝以安裝 `"Tobii Experience"`。如果您不想安裝測試版驅動程式，請改為選取 `"Tobii Eye Tracking Core Software"`（但如此一來將無法使用頭部追蹤）。

5. 執行 `"Tobii Experience"` 確保其與您的裝置搭配良好並完成校準。



## 在 VTube Studio 中可以用它做什麼？



VTube Studio 可以使用 Tobii 追蹤器來**改善**來自網路攝影機或 iOS／Android 裝置的頭部與眼部追蹤。根據您開啟的選項，它會執行以下操作：



* 只要 Tobii 追蹤器偵測到頭部，便**覆蓋 iPhone／網路攝影機的頭部 X/Y/Z 位置與旋轉**。

  * 此位置／旋轉非常平滑且精確。最重要的是，眨眼時**不會**出現惱人的點頭現象。

* 只要 Tobii 追蹤器偵測到眼睛，便**覆蓋 iPhone／網路攝影機的眼睛 X/Y**。

  * 若開啟此選項，只要 Tobii 追蹤器仍偵測到您的眼睛，VTube Studio 就會確保眼睛永遠不會完全閉上。這解決了低頭看鍵盤或繪圖板時眼睛閉合的問題。此功能效果極佳，因為 Tobii 追蹤器位於螢幕下方且非常精準，能夠判斷眼睛是否仍然張開。



您還可以將注視位置視覺化。該位置將在 VTube Studio 視窗中顯示為白色圓圈／泡泡。注視圓圈的座標是追蹤器所在螢幕內的 X/Y 注視座標，因此僅當 VTube Studio 位於該螢幕且處於全螢幕模式時，顯示的位置才會準確。



## 我可以單獨使用 Tobii 追蹤器，而不搭配任何其他網路攝影機／手機追蹤嗎？



這是可行的，**但不建議這麼做**。Tobii 追蹤器不支援眉毛／嘴巴等特徵的追蹤，因此如果單獨使用 Tobii 追蹤器，可能無法達到您期望的整體追蹤品質。



## 我的 Tobii 追蹤器在眨眼／閉單眼時遇到問題



請確認您沒有不小心將追蹤器設定為僅追蹤單眼。您可以在 **Tobii Experience** 應用程式中進行此項檢查與設定。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/tobii_experience_eyes_on.png|alt="Tobii 眼動追蹤器設定：僅追蹤單眼"]]
