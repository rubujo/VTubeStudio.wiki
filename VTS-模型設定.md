## 基本設定



<p float="left">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/model_settings_main.jpg" width="290" />

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/model_settings_physics.jpg" width="290" />

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/model_settings_autosetup.jpg" width="290" />

</p>



載入模型後，您可以在 VTube Studio 的模型設定分頁中調整該模型的各項參數。



在最頂部，您可以為模型輸入自訂名稱，此名稱會顯示於模型選取列中。

下方則會顯示該 Live2D 模型的原始檔案名稱，以及自動生成的 VTube Studio 模型設定檔。



您可以為模型挑選專屬圖示（`.jpg` 或 `.png`，點擊右上角圖示開啟檔案選取器）以及預設待機動畫（`.motion3.json`）。您可以選取模型資料夾內的任何對應檔案。



您亦可點擊執行 VTube Studio 模型的「**自動設定**」。這會依照 Live2D 標準參數命名與數值規則自動完成基本對應。關於這些標準參數的詳細說明，請參閱 Live2D 官方文件：https://docs.live2d.com/zh-CHS/cubism-editor-manual/standard-parametor-list/#



如果您修改過參數 ID 或取值範圍，自動設定可能無法正確辨識，此時您需要手動進行對應。即使使用了自動設定，通常也需要依據您的 Live2D 模型特性進行些許微調。



## 動作設定



透過「動作設定」，您可以讓模型根據您頭部的實體前後左右位置，在螢幕上產生相對應的左右平移與遠近縮放。透過滑桿可以自訂模型位移的靈敏度與幅度。



## 物理演算設定



在此處您可以增強或減弱 Live2D 物理演算的效果。您還可以開啟「風」效果，系統會隨機為物理演算施加類似微風吹拂的動態推力。這是一項實驗性功能，視覺效果取決於您模型的物理綁定方式。



您還可以透過點擊「物理演算強度」與「風力強度」滑桿旁的小齒輪圖示，為 Live2D 模型中的各個物理群組分別設定 0 到 2 之間的乘數倍率（預設為 1）。



早期的 VTube Studio 會忽略 Live2D 物理設定中的「有效性」。在近期的版本中已修復此問題。若要啟用「有效性」，請確保關閉「傳統物理演算」。



您還可以在此設定模型的 Live2D 物理演算影格率。這讓您能以固定的影格率計算模型物理，而不會受到使用垂直同步（VSync）時螢幕更新率的干擾。Live2D 建模師在調整物理時通常會鎖定特定影格率，建議您在此設定與建模時相同的影格率數值。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/physics_fps_1.png]]



請注意：將物理演算影格率設定為「符合應用程式的 FPS（Same as Game FPS）」以外的任何數值時，會啟用多執行緒物理演算，這目前屬於實驗性功能。請謹慎使用，若遇到異常歡迎至 VTube Studio Discord 反映。



## VTS 參數對應設定



<p float="left">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/model_settings_params.jpg" width="290" />

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/model_settings_param_in.jpg" width="290" />

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/model_settings_param_out.jpg" width="290" />

</p>



這是模型設定中最關鍵的核心部分。在此處您可以設定由哪些臉部追蹤參數來驅動哪些 Live2D 參數。



核心概念如下：



* 您可以自由地將任何 **輸入參數** ** （臉部追蹤、滑鼠等）映射至任何**輸出參數** （Live2D 參數）。

* 數值之間的對應映射可以完全自由配置。例如，輸入參數 `MouthOpen`（張嘴）的數值區間為 [0, 1]，0 代表完全閉合，1 代表完全張開。如果您的 Live2D 參數（例如 `ParamMouthOpen`）的區間為 [-10, 10]，您可以設定讓（IN, 0）對應至（OUT, -10），（IN, 1）對應至（OUT, 10）。或者以任何您希望的方式自由映射，沒有限制。

* 紅色圓點會即時顯示當前輸入數值在輸入與輸出區間中的位置。

* 開啟「限制範圍」可確保輸入或輸出數值絕不會超出您設定的範圍邊界，並且在接近極限時產生平滑減速停頓效果。

* 一般建議僅修改輸出範圍，保留輸入範圍為預設值。

* 調高「平滑度」可以減少畫面抖動，但相對會增加少許動作延遲。請為各個參數反覆微調出最滿意的平滑數值。在 iOS 裝置上，通常只需要極少量的平滑化。

* 「自動呼吸」會以呼吸節奏讓輸出參數自動上下循環浮動。使用此選項時無需指定輸入參數，任何輸入值都會被忽略。

* 「自動眨眼」會隨機將參數數值歸零。這可以與輸入參數結合使用，但非絕對必要。

* 輸入參數可從可用參數清單中挑選。iOS 支援的臉部追蹤參數數量多於 Android（詳見下表）。

* 輸出參數可指定為任何 Live2D 參數。每個 Live2D 輸出參數只能被指派一次，避免多個輸入來源同時寫入同一個輸出參數造成衝突。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_top.png]]

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/bunny_point.png|alt="重要重點！！"|height=59px|width=189px]]<br/>

如果 VTS 模型設定中的 Live2D 參數數值明明正隨動態變化，但畫面上的模型卻紋絲不動，最常見的原因是該參數正被某個啟動中的表情、動畫或物理系統強制覆寫。詳情請參閱此章節說明：



[動畫、追蹤、物理等之間的互動](https://github.com/rubujo/VTubeStudio/wiki/動畫、追蹤、物理等之間的互動)

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_bottom.png]]



## 支援的輸入參數（臉部追蹤等）



VTube Studio 目前支援以下可映射至 Live2D 輸出參數的輸入參數。僅支援 iOS 的專屬參數在軟體介面中也會給予相應標示。



| 參數名稱 | 說明描述 | iOS | Android | 網路攝影機 | [網路攝影機 NVIDIA](https://github.com/rubujo/VTubeStudio/wiki/NVIDIA-網路攝影機追蹤器) | [網路攝影機 Mediapipe](https://github.com/rubujo/VTubeStudio/wiki/Mediapipe-網路攝影機追蹤器) |

| --------------- | -------------------------- | ---- | ------- | ------- | ------- | ------- |

| **FacePositionX** | 臉部水平位置 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **FacePositionY** | 臉部垂直位置 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **FacePositionZ** | 與鏡頭的距離（前後） | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **FaceAngleX** | 臉部左右旋轉（轉頭） | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **FaceAngleY** | 臉部上下旋轉（點頭／仰頭） | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **FaceAngleZ** | 臉部側傾旋轉（歪頭） | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **MouthSmile** | 微笑程度 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **MouthOpen** | 張嘴程度 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **Brows** | 雙眉上下移動結合 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **MousePositionX** | 滑鼠游標或手指在指定範圍內的水平 X 座標 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **MousePositionY** | 滑鼠游標或手指在指定範圍內的垂直 Y 座標 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **TongueOut** | 吐舌頭動態偵測 | ✔️ | ✔️ | ❌ | ❌ | ❌ |

| **EyeOpenLeft** | 左眼睜開程度 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **EyeOpenRight** | 右眼睜開程度 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **EyeLeftX** | 左眼球水平注視方向 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **EyeLeftY** | 左眼球垂直注視方向 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **EyeRightX** | 右眼球水平注視方向 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **EyeRightY** | 右眼球垂直注視方向 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **CheekPuff** | 鼓腮／鼓臉頰偵測 | ✔️ | ❌ | ❌ | ❌ | ❌ |

| **BrowLeftY** | 左眉上下移動 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **BrowRightY** | 右眉上下移動 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **VoiceFrequency** | 依據偵測到的語音音素頻率變化 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **VoiceVolume** | 麥克風音量大小 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **VoiceVolume<br/>PlusMouthOpen** | 張嘴程度 + 麥克風音量加成 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **VoiceFrequency<br/>PlusMouthSmile** | 微笑程度 + 語音頻率加成 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **VoiceA** | 偵測到的母音音素：A | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **VoiceI** | 偵測到的母音音素：I | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **VoiceU** | 偵測到的母音音素：U | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **VoiceE** | 偵測到的母音音素：E | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **VoiceO** | 偵測到的母音音素：O | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **VoiceSilence** | 偵測到靜音／無聲狀態 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

| **MouthX** | 嘴部水平位置（嘴角左右平移） | ✔️ | ✔️ | ❌ | ✔️ | ✔️ |

| **FaceAngry** | 生氣表情偵測<br/>（實驗性，不推薦） | ✔️ | ❌ | ❌ | ❌ | ❌ |



網路攝影機版本的 VTube Studio 亦支援手部追蹤。手部追蹤參數清單請參閱：https://github.com/rubujo/VTubeStudio/wiki/手部追蹤



## 快速鍵設定與類型



<p float="left">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hotkey_settings_1.jpg" width="290" />

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hotkey_settings_2.jpg" width="290" />

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hiyori_1.jpg" width="290" />

</p>



在 VTube Studio 中，您可以使用快速鍵觸發各種操作行為。建立新快速鍵時，它會儲存於該 VTube Studio 模型設定檔中。您可以為快速鍵自訂名稱，當快速鍵被觸發時，該名稱亦會記錄於日誌中。



觸發快速鍵有以下兩種方式：



* **實體鍵盤快速鍵（僅限 PC／Mac）**

  * 顧名思義，可透過按下實體鍵盤按鍵來觸發快速鍵。

  * 最多支援 2 顆按鍵的組合鍵。

  * 當 VTube Studio 視窗處於非焦點狀態時（例如正在全螢幕玩遊戲），按鍵輸入依然能被全域偵測讀取。但請注意：全域背景按鍵在 macOS 上無法使用。

  * 同時包含滑鼠快速鍵支援（滑鼠左鍵、右鍵、中鍵點擊）。



* **螢幕虛擬按鈕快速鍵（PC／Mac 與智慧型手機）**

  * 最多可將 8 個快速鍵指派為螢幕畫面上的虛擬按鈕。它們會以半透明白色圓形按鈕顯示在主畫面右側（見圖 3）。

  * 按鈕透明度可自由調整，亦可設定為完全隱形。

  * 您可以自訂每個螢幕按鈕的專屬顏色。

  * 若開啟「**傳送快速鍵至 PC**」，在智慧型手機上點擊螢幕快速鍵會向電腦（若已連線）發送信號，觸發電腦上對應 ID 的快速鍵。

  * 手機端無需載入模型即可將快速鍵點擊傳送至 PC。若未載入模型，所有 8 個螢幕虛擬按鈕都會顯示出來。



## 快速鍵動作類型



快速鍵可觸發以下多種豐富操作：



* **播放動畫（Play Animation，.motion3.json）**

  * 單次播放指定動畫（會暫時覆寫臉部追蹤）。

* **變更待機動畫（.motion3.json）**

  * 更換當前持續循環的待機動畫。此變更不會寫入永久模型設定檔。

* **設定／取消表情（.exp3.json）**

  * 切換模型中指定的表情開關（會覆寫臉部追蹤與動畫）。

  * 若多個表情對同一個 Live2D 參數設定不同數值，將以最後啟動的表情數值為準。

  * 詳見「表情」章節說明。

* **清除所有表情**

  * 清除當前啟動中的所有表情（標記為模型自訂 ⭐ 的表情除外）。

* **重新載入模型貼圖**

  * 即時重新載入模型的貼圖檔案。這意味著您可以在軟體外部修改模型的 `.png` 貼圖檔，並在不重啟軟體的情況下即時重載，適合在直播中呈現各種趣味變身效果。

* **移動模型**

  * 將模型平滑移動至指定的位置、旋轉角度與縮放大小。

  * 可自訂平滑移動所需花費的秒數。

  * 可透過「記錄位置」按鈕將模型當前的位置、角度與尺寸儲存至該快速鍵中。顯示的數值格式為：

    * X 座標／Y 座標／縮放尺寸 旋轉角度

* **更換背景**

  * 將背景更換為此快速鍵所指定的背景圖。

* **重新載入麥克風**

  * 重新載入當前用於語音唇音同步的麥克風音訊裝置。

  * 或者，此快速鍵亦可用來切換麥克風的開啟與靜音。

* **校準攝影機**

  * 觸發相機的預設基準姿態校準。

* **更換 VTS 模型**

  * 切換載入此快速鍵所指定的 VTube Studio 模型。

* **拍攝螢幕截圖**

  * 依據先前配置的截圖設定拍攝一張螢幕截圖。

* **螢幕光源疊加**

  * 將 Live2D 模型的光源疊加設定切換為此快速鍵中記錄的組態。僅適用於 Windows 與 macOS。詳情請參閱[「顯示器光源」](https://github.com/rubujo/VTubeStudio/wiki/顯示器光源)。

* **從場景中移除所有物品**

  * 一鍵清除場景中所有的物品。您亦可在此指定特定「物品場景群組」，僅將該群組內的物品移除。請參閱[「物品場景以及物品快速鍵」](https://github.com/rubujo/VTubeStudio/wiki/物品場景以及物品快速鍵)。

* **切換物品場景**

  * 切換開啟／關閉指定的物品場景（需預先建立）。請參閱[「物品場景以及物品快速鍵」](https://github.com/rubujo/VTubeStudio/wiki/物品場景以及物品快速鍵)。

* **從 Steam 工作坊隨機下載物品至場景**

  * 從 Steam 工作坊隨機下載選取的一項物品並放入當前場景中。請參閱[「Steam 工作坊」](https://github.com/rubujo/VTubeStudio/wiki/Steam-工作坊)。

* **Live2D 物品動作**

  * 觸發已載入 Live2D 物品內部的快速鍵。詳情請參閱[「Live2D 物品」](https://github.com/rubujo/VTubeStudio/wiki/Live2D-物品)。

* **ArtMesh 色彩預設檔**

  * 為模型載入濾色／色彩增值預設檔，亦相容於 Live2D 物品。詳情請參閱[「Live2D 物品」](https://github.com/rubujo/VTubeStudio/wiki/Live2D-物品)。

* **開啟／關閉追蹤器**

  * 僅適用於 Windows／macOS。切換指定追蹤器的連線開關。追蹤器可為 Wi-Fi／USB（連線的手機）或網路攝影機。

* **開啟／關閉 Twitch 功能**

  * 僅適用於 Windows／macOS。切換指定的 Twitch 功能開啟或關閉。

* **載入視覺特效預設檔**

  * 僅適用於 Windows／macOS。載入特定[「視覺特效」](https://github.com/rubujo/VTubeStudio/wiki/視覺效果)預設檔。

* **Live2D Editor API 參數同步開關**

  * 僅適用於 Windows／macOS。開啟或關閉與 Live2D Cubism Editor 的 API 參數同步。詳情請參閱[「Live2D Cubism Editor 溝通」](https://github.com/rubujo/VTubeStudio/wiki/Live2D-Cubism-Editor-溝通)。

* **觸發 Web 物品動作**

  * 僅適用於 Windows／macOS。為 [Web-Items](https://github.com/rubujo/VTubeStudio/wiki/Web-物品) 觸發特定動作，例如刪除物品、生成新物品或切換音訊靜音／播放。

* **切換模型音量**

  * 僅適用於 Windows／macOS。切換主模型或 Live2D 物品的音量開啟／關閉。詳情請參閱[「音效」](https://github.com/rubujo/VTubeStudio/wiki/音效)。



針對動畫與表情，還提供了一些額外設定可用於自訂淡入淡出時間與播放邏輯。例如，您可以設定在經過特定秒數後自動停止動畫／表情，或在放開按鈕時立即停止。



特別是針對動畫，您可以設定讓動畫「**停在最後一幀**」。這會在動畫播映完畢後將畫面定格在最後一幀，並將所有參數維持在該位置，直到您再次按下快速鍵為止。** 模型中所有用於臉部追蹤的 Live2D 參數均不受此定格影響**，在動畫播放完畢後依然會自動淡出並恢復正常臉部追蹤。
