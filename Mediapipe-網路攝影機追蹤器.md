<br/>



除了使用 OpenSeeFace 和 [NVIDIA RTX 網路攝影機追蹤器](https://github.com/rubujo/VTubeStudio/wiki/NVIDIA-網路攝影機追蹤器)進行追蹤之外，VTube Studio 現在還支援使用全新的 **Google Mediapipe 網路攝影機追蹤器**進行高品質的網路攝影機追蹤。其品質大致可與 NVIDIA 追蹤器媲美，且不需要任何特殊的硬體設備。



它直接內建於 VTube Studio 中（目前僅限 Windows），無需額外下載 DLC。



<br/>



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/mediapipe_A_small.png]]



<br/>



<img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/mediapipe_face_example_A.gif" width="800" /> 



# 如何取得追蹤器？



Google Mediapipe 追蹤器目前僅適用於 Windows，但與 NVIDIA 追蹤器不同的是，它不需要特定的顯示卡。該追蹤器直接內建於 VTube Studio，無需額外下載或安裝 DLC。



# 如何使用？



Google Mediapipe 追蹤器的啟動方式與一般的 OpenSeeFace 網路攝影機追蹤器完全相同。



只需按一下「**追蹤品質**」按鈕後選取 **"[Google] Mediapipe Tracker"** 即可。此選項僅在 Windows 上提供。



首次啟動追蹤器後，請務必在做出自然中立表情並直視螢幕的同時，至少校準一次。VTube Studio 會記住校準資料，因此您不必在每次啟動追蹤器或重新啟動 VTube Studio 時都重新校準。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/mediapipe_ui_explanation.png]]



# 常見問答



## 與 NVIDIA／iPhone／iPad 追蹤相比效果如何？



在追蹤品質方面，我認為它相當不錯，但仍不及 NVIDIA 追蹤。隨著後續更新，它絕對有可能達到相同甚至更好的水準。我也會研議將其引進至 VTube Studio 的 Android 版本。



嘴部追蹤相當精確，眼部追蹤也是如此。眨眼追蹤運作良好。單眼閉眼（眨眼）追蹤也不錯，但一如往常，根據眼睛的形狀／大小，效果可能有所不同。您可以自行嘗試並親身體驗。



Google Mediapipe 追蹤器的臉部旋轉角度範圍比大多數其他追蹤器更為受限。如果您向下看或向左／向右轉得太過頭，可能會失去追蹤。



它支援與 iOS 追蹤相同的參數，包括 **"Mouth X"** 與**單獨眉毛追蹤**，但目前**不支援鼓頰** （cheek puff）與**舌頭追蹤**。該追蹤器仍在積極開發中，因此未來有可能會加入這些功能。



## 可以預期怎樣的 CPU／GPU 使用率？



在 CPU／GPU 使用率方面，它應該與 OpenSeeFace 網路攝影機追蹤相當。



## 手部追蹤呢？



使用 Google Mediapipe 追蹤器時支援手部追蹤。



## 戴眼鏡能正常使用嗎？



我戴著眼鏡測試過，眼部追蹤與眨眼追蹤看起來效果相當不錯。當然，這也取決於網路攝影機的擺放位置與光線明暗。



## 一般的網路攝影機追蹤（OpenSeeFace）仍然可用嗎？



當然！它依然可用，並將始終保留為主要的網路攝影機追蹤器。這只是您可以嘗試的另一個選擇。



## 我可以使用既有的模型嗎？還是需要進行任何修改？



參數範圍／配置設定將盡可能接近 iOS 追蹤，因此您現有的所有模型都應該無需任何修改即可直接使用（鼓頰與舌頭追蹤除外，因為此追蹤器目前尚未提供這些功能）。
