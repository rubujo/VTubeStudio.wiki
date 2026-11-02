<br/>



除了使用 OpenSeeFace 追蹤之外，VTube Studio 現在還支援使用專為 RTX GPU 打造的全新 **NVIDIA Broadcast 表情追蹤器**進行高品質、高效能的網路攝影機追蹤。



此處免費下載：https://store.steampowered.com/app/2178540/VTube_Studio__NVIDIA_Broadcast_Tracker



如果您沒有 RTX GPU，可以改為參考 [Google Mediapipe 追蹤器](https://github.com/rubujo/VTubeStudio/wiki/Mediapipe-網路攝影機追蹤器)以獲得相當水準的追蹤品質。



<br/>



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/nvidia_broadcast_logo_full.png]]



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/rtx_on_smol.png]]



（插圖繪者 [@GiruteaCafe](https://x.com/GiruteaCafe)）



<br/>



此追蹤器採用 GPU 加速的 NVIDIA 機器學習技術，運行速度極快且效能優異。即使在 60 FPS 下，追蹤器佔用的 CPU／GPU 資源也極少，因此能夠與任何其他遊戲同時順暢執行。



<br/>



<img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/nvidia_tracker_example.gif" width="800" /> 



# 如何取得追蹤器？



此追蹤器僅適用於 Windows，且僅能在 NVIDIA RTX 系列 GPU 上運作。



若要使用，請從此處下載**免費的 NVIDIA Broadcast Tracker DLC**：https://store.steampowered.com/app/2178540/VTube_Studio__NVIDIA_Broadcast_Tracker



[[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/rtx_dlc_download.png]]](https://store.steampowered.com/app/2178540/VTube_Studio__NVIDIA_Broadcast_Tracker)



請注意，追蹤器檔案相對較大（約 2 GB），因此請確保您的硬碟有足夠的儲存空間。



啟動 VTube Studio 前，請確保 DLC 已經**下載**並**安裝**完成（DLC 視窗中有勾選）：



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/rtx_tracker_dlc_installed.png]]



# 如何使用？



NVIDIA Broadcast 追蹤器的啟動方式與一般的 OpenSeeFace 網路攝影機追蹤器完全相同。只要按一下「**追蹤類型**」按鈕後選取 **"RTX - NVIDIA Broadcast"** 即可（見 1）。僅當您確實擁有支援 RTX 的 GPU 時，此選項才可供選取。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/rtx_ui_explanation.png]]



1. 按一下此按鈕選取新的 NVIDIA Broadcast 追蹤器。如果您的 GPU 不受支援，此按鈕將無法使用。

2. 追蹤類型。若使用 NVIDIA Broadcast 追蹤器，此處僅會顯示「只有人臉追蹤」（Face Tracking Only）。目前使用 NVIDIA Broadcast 追蹤器時不支援手部追蹤。

3. 如果您想限制追蹤 FPS，可使用此滑桿調整。由於 VTube Studio 會將追蹤資料插值至 60 FPS，因此將追蹤頻率設在 30 FPS 以上對於模型動作品質並沒有太大差異。

4. 追蹤初始化完成後按一下此按鈕。在看著鏡頭的同時點擊，以設定中立臉部姿勢與中立 Blendshape。

5. 按一下此按鈕可開啟或關閉帶有怪異臉龐的外部追蹤預覽視窗（見 7）。

6. 按一下此按鈕可開啟 Blendshape 微調視窗。詳見下節說明。

7. 外部追蹤預覽視窗。可用於檢查 Blendshape 是否校準正確。算繪 3D 臉部會消耗一些 CPU／GPU 資源，因此若不需要，平時應將其關閉。您也可以透過一般的 **"X 按鈕"** 關閉此視窗。



追蹤器初始化並開始追蹤後，您可以點擊追蹤預覽畫面右下角的灰色齒輪圖示，以顯示 Windows 網路攝影機設定視窗。



# 微調與校準



您可以微調追蹤器處理個別 Blendshape 的方式。這僅建議進階使用者操作。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/nvidia_tracker_finetuning.png]]



微調功能允許您透過修改 `Offset`、`Scale` 和 `Exponent` 參數，設定追蹤器套用於 Blendshape 數值的函數。這些參數決定了實際 Blendshape 數值該如何計算。然而，您無法直接在 VTube Studio 中使用這些 Blendshape：VTS 使用自己的程式碼根據這些 Blendshape 來計算追蹤參數。



拖曳滑桿將顯示目前用於計算該 Blendshape 的函數圖形。X 軸表示輸入值，Y 軸表示輸出值。您也可以直接在 3D 人臉追蹤預覽視窗中看到調整的效果。



* `Offset`：［**校準時自動設定**］ 定義 Blendshape 的零點。例如，如果設為 `0.5`，則在輸入達到 `0.5` 之前，Blendshape 的輸出都將維持在 `0`。

* `Scale`：［**校準時自動設定**］ 定義位移（Offset）之後的斜率陡峭程度。校準程序會計算此數值，使斜率從 Offset 開始並完美達到 `X=1`／`Y=1`。

* `Exponent`：設定函數圖形的曲率。可以手動微調以取得您想要的 Blendshape 反應曲線。



實際使用的函數為 `1 - max(0, 1 - max(x - OFFSET, 0) * SCALE) ^ EXPONENT`。您可以在[此處](https://www.desmos.com/calculator/a1hkhsp5ri)查看其圖形示範。



# 常見問答



## 這是免費的嗎？



它是免費的（帶有浮水印），就像一般的網路攝影機追蹤一樣。無需額外付費購買。



## 為什麼我的網路攝影機沒有達到最高 FPS？



VTube Studio 會將追蹤資料插值至 60 FPS（或 VTS 目前執行的影格率），因此即使是低 FPS 的網路攝影機追蹤資料看起來也很順暢。網路攝影機在 30 FPS 與 60 FPS 之間的肉眼可見差異極小，因此如果您沒有達到最高影格率，通常不會造成太大困擾。



然而，理論上追蹤器應該能夠以您的網路攝影機所支援的完整 FPS 運作（至少可達 60 FPS）。如果您遇到影格率不足的情況，可以嘗試以下方法：



### 1）安裝最新的 NVIDIA GPU 驅動程式



請確保您的顯示卡驅動程式為最新版本。您可以透過 [GeForce Experience（現稱為 NVIDIA App）](https://www.nvidia.com/zh-tw/geforce/geforce-experience/) 更新，或直接從此處下載適用於您顯示卡的最新驅動程式：https://www.nvidia.com/zh-tw/drivers/



### 2）確保關閉「微光補償」



如果您的攝影機具備「微光補償」（Low-Light Compensation）模式，請確保將其關閉。否則攝影機可能會為了提升曝光而降低影格率。當然，關閉此功能可能會降低視訊亮度，因此請注意採光。如需更多資訊，請查看此影片：https://www.youtube.com/watch?v=g02DBKjFXzs



您可以按一下 VTube Studio 追蹤預覽視窗右下角的小齒輪圖示來開啟攝影機設定視窗。



<img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/tracker_webcam_config_win.png" width="490" /> 



這將開啟以下視窗：（請確認微光補償處於關閉狀態）



<img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/low_fps_low_light_compensation.png" width="578" /> 



### 3）確保將「防閃爍」設定為 60 Hz



如果「防閃爍」（Anti-Flicker）設定為 50 Hz，攝影機影格率將被限制在 50 FPS。



<img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/low_fps_anti_flicker.png" width="578" /> 



### 4）安裝最新的攝影機驅動程式



如果您的攝影機有專屬的驅動程式或配套軟體，請下載並安裝。例如對於羅技（Logitech）攝影機，該軟體為 Logitech G HUB。



### 5）確保您的攝影機確實支援該 FPS



在 VTube Studio 中再次確認您的攝影機是否確實提供該 FPS 設定選項。如果清單中沒有列出，表示您的攝影機並不支援。



### 6）確保沒有在 VTube Studio 中將 FPS 限制滑桿設得太低



您可以透過 VTube Studio 網路攝影機選取畫面上的「攝影機 FPS 限制」（Camera FPS Limit）滑桿進一步限制 FPS。請確認該處沒有設定過低的上限。



### 7）嘗試其他視訊格式與解析度



如果您的攝影機支援多種視訊格式，請嘗試其他格式。例如 MJPEG 有時可能會稍慢。您也可以嘗試降低解析度。1080p 與 720p 之間的追蹤品質差異極小甚至沒有差別。



### 8）嘗試不同的 USB 連接埠



某些較舊的 USB 連接埠速度不夠快，在高解析度下無法支援完整的 60 FPS 串流傳輸（因為資料量龐大）。請確保您沒有使用 USB 延長線或 USB 集線器（Hub），並將攝影機直接插入電腦背面的主機板 USB 連接埠。



### 9）以系統管理員身分執行 VTube Studio



有時以系統管理員身分啟動 VTube Studio 會有所幫助。詳情請查看[此頁面](https://github.com/rubujo/VTubeStudio/wiki/以系統管理員身分啟動)。



### 10）在 OBS 中檢查攝影機



在 OBS 中開啟您的網路攝影機，檢查它在那裡是否確實能達到預期的 FPS。



## 為什麼網路攝影機指示燈亮了，追蹤器卻沒有啟動？



追蹤器會透過區域網路將追蹤資料傳送至 VTube Studio，因此您的 Windows 防火牆可能封鎖了該連線。請確保已將 `"ExpressionApp.exe"` 新增為防火牆允許的例外。



該檔案位於 `Live2DModels` 資料夾旁的 `MXTracker` 資料夾中。如果已經新增過，**請嘗試重新新增一次**。有時當 .exe 檔案因更新而變更時，Windows 會使這些防火牆規則失效。



您可以按照以下方式新增：（僅為範例，請將 `"vtube studio.exe"` 替換為 `"ExpressionApp.exe"`）



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/firewall_config.png]]



## 與 iPhone／iPad 追蹤相比效果如何？



就追蹤品質而言，兩者非常相似。嘴部追蹤非常精準，眼部追蹤也是如此。眨眼追蹤效果良好。單眼閉眼（眨眼）追蹤也很不錯，但一如往常，根據眼睛的形狀／大小，效果可能有所不同。您可以自行嘗試並親身體驗。



NVIDIA 追蹤器的臉部旋轉角度範圍也非常大，因此在多數情況下（即使臉部快速移動）也不容易失去追蹤。我曾嘗試快速甩頭直到頭痛，但從未讓它失去追蹤。



它支援與 iOS 追蹤相同的參數，包括 **"Mouth X"** 與**單獨眉毛追蹤**，但目前**不支援鼓頰 （**cheek puff）與**舌頭追蹤**。該追蹤器仍在積極開發中，因此未來有可能會加入這些功能。



## 那麼為什麼我還需要 iPhone？



使用 iPhone 時，所有追蹤運算完全在手機上進行，因此電腦上的 VTube Studio 僅需耗用極少的 CPU／GPU 資源。這款新的 NVIDIA 追蹤器雖然效能非常出色，但仍會產生一定的 CPU／GPU 負擔。



如果您已經擁有 iPhone，且對現有的追蹤與配置感到滿意，建議繼續使用即可。



不過，不必同時使用多台裝置的感覺確實非常方便，因此絕對值得嘗試看看這款新追蹤器，或許對您而言是一個很好的替代方案。



## 可以預期怎樣的 CPU／GPU 使用率？



這取決於您的 CPU／GPU，但即使在高影格率下，佔用率也應該相當低。在我的 RTX 3080 上，以 60 FPS 和 1920x1080 網路攝影機解析度執行追蹤器時，CPU 與 GPU 使用率均維持在 10% 以下。



追蹤系統的絕大部分（但非全部）可以在 NVIDIA RTX GPU 的機器學習最佳化 **Tensor 核心 （**tensor-cores）上執行。大多數電玩遊戲並不會使用這些核心，因此不會干擾您的遊戲體驗。



## 手部追蹤呢？



目前該追蹤器不支援手部追蹤，但 NVIDIA 正在實驗各種追蹤類型，因此未來若加入手部追蹤也不足為奇。不過目前尚無具體消息。



## 我需要準備什麼硬體設備？



唯一的要求是一張 NVIDIA RTX 系列 GPU 以及一個網路攝影機（任何網路攝影機皆可）。支援所有 RTX GPU，包括任何 RTX 20 系列、30 系列、40 系列或 50 系列顯示卡，筆記型電腦 GPU 亦包含在內。不支援 GTX GPU 或其他廠商的顯示卡。目前的 Steam 調查顯示約有 30% 的使用者擁有 RTX 顯示卡，且隨著每個新 NVIDIA GPU 世代的推出，這一比例持續增加。



如果您不確定自己是否擁有 RTX GPU，請參考[本指南](https://www.tomsguide.com/how-to/what-graphics-card-do-i-have)進行確認。如果您的 GPU 名稱以 "NVIDIA GeForce RTX" 開頭，即表示您的 GPU 受到支援。



## 戴眼鏡能正常使用嗎？



我戴著眼鏡測試過，眼部追蹤與眨眼追蹤看起來效果相當不錯。當然，這也取決於網路攝影機的擺放位置與光線明暗。



## 我可以使用既有的模型嗎？還是需要進行任何修改？



參數範圍／配置設定將盡可能接近 iOS 追蹤，因此您現有的所有模型都應該無需任何修改即可直接使用（鼓頰與舌頭追蹤除外，因為此追蹤器目前尚未提供這些功能）。
