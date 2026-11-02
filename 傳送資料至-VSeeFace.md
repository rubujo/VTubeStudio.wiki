您可以在 iPhone／iPad 上使用 VTube Studio 將 Blendshape 追蹤資料傳送給電腦上執行的 [VSeeFace](https://www.vseeface.icu/)，為您的 3D 模型發揮高品質 iPhone 追蹤的優勢。此功能**完全免費**內建於 iOS 版 VTube Studio 中，因此即使想使用此功能也無需購買 PRO 版本（當然，若您願意付費支援，我們依然非常感謝）。



**致開發者：** 想要建立自己的應用程式來接收來自 VTube Studio 的追蹤資料嗎？請參閱[此頁面](https://github.com/DenchiSoft/VTubeStudioBlendshapeUDPReceiverTest) ❤️



## 什麼是 VSeeFace？



VSeeFace 是一款免費且高度可自訂的人臉與手部追蹤 VRM 及 [VSFAvatar](https://www.vseeface.icu/#vsfavatar) 虛擬化身操作程式，專為 **3D VTuber**（相對於 Live2D）設計，由 Emiliana（[@emiliana_vt](https://x.com/emiliana_vt)）製作，專注於穩健的追蹤效果與高畫質表現。



它主要使用網路攝影機追蹤來控制 3D VTuber 化身，但近期新增了透過各種第三方應用程式（包含 VTube Studio）提供的高品質 iPhone 追蹤支援。



要使用此功能，您的 PC／Mac 上完全不需要安裝 VTube Studio。您的 iPhone／iPad 可以透過區域網路直接連線至電腦上執行的 VSeeFace（不支援 USB 連線）。



如果您是 3D VTuber 且擁有 iPhone，絕對值得一試 VSeeFace！



## 如何使用 VTube Studio 在 VSeeFace 中控制 3D 模型？



### 設定 VSeeFace



首先，如同往常一樣在 VSeeFace 中設定好您的 3D 模型。不需要進行特殊設定。在 iPhone／iPad 上的 VTube Studio 與 VSeeFace 搭配使用時，支援所有 iOS Blendshape。



### 設定 VTube Studio



接下來，在您的 iPhone／iPad 上[下載](https://github.com/rubujo/VTubeStudio/wiki/開始使用)並啟動 VTube Studio。如需支援的 iOS 裝置清單，請查看[「開始使用」](https://github.com/rubujo/VTubeStudio/wiki/開始使用)頁面。



在 VTube Studio 主選單中，有三個與搭配 VSeeFace 使用相關的圖示：



* **[1]：** 攝影機預覽。將顯示帶有追蹤網格的面孔。

  * **重要事項：在 iPhone／iPad 上安裝 VTube Studio 後，請務必點擊此圖示至少一次，否則追蹤功能將無法完成初始化。**

  * 在搭配 VSeeFace 使用時，您可以保持此預覽開啟或關閉。

* **[2]：** 快速校準。

  * 在不顯示攝影機預覽的情況下立即完成校準。

  * 會將當前的面部姿勢重設為「正對攝影機」。

  * VTube Studio 也可以在橫向模式下使用，但在將 iPhone／iPad 旋轉至橫向後，請務必重新校準一次。

  * 也可以在攝影機預覽開啟時點擊預覽畫面來觸發校準。

* **[3]：** 設定／偏好設定。

  * 僅 VSeeFace 設定與此相關。位於第一個分頁的最下方。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vseeface_setup_1.png|alt="VSeeFace 設定步驟 1"|width=1024px]]



若要查看 VSeeFace 設定，請從主選單開啟設定，並在第一個設定分頁中向下滾動至最底部。



您將看到以下設定：



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vseeface_setup_2.png|alt="VSeeFace 設定步驟 2"|width=512px]]



您在此處唯一需要做的就是開啟「啟用」（Activate）。VTube Studio 現在已準備好向 VSeeFace 傳送 Blendshape 資料。一旦 VSeeFace 連線成功（且如果您未開啟設定選單），螢幕將會自動變暗以節省電量。您可以透過停用「串流模式」來關閉此自動變暗功能（在第一個設定分頁稍微向上滾動，位於「串流至電腦（WiFi）」下方）。



**重要事項：** 若要查詢 VSeeFace 所需的 IP／連接埠，請按下「顯示 IP 清單」按鈕。



### 連線 VSeeFace



回到電腦上執行的 VSeeFace。開啟「設定」（Settings）並選取「一般設定」（General Settings）。向下滾動至此區塊：



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vseeface_setup_3.png|alt="VSeeFace 設定步驟 3"|width=1100px]]



在追蹤應用程式下拉選單中選取 "VTube Studio"，並輸入您從 VTube Studio 取得的 IP／連接埠（即您 iPhone 的 IP 位址）。此處應使用 IPv4 位址。目前連接埠始終為 **21412**。



請確保已勾選接收所有資料的核取方塊，包括「接收面部特徵」（Blendshape）、「接收頭部動作」與「接收視線注視」。如果您已經使用 Blendshape 來控制視線注視，則可能不希望勾選「接收視線注視」核取方塊。



VSeeFace 現在應會自動連線至 VTube Studio，追蹤亦會隨之生效。如果您在 iPhone／iPad 上退出 VTube Studio 時保持追蹤為「啟用」狀態，下次啟動 VTube Studio 時將會自動重新啟動追蹤。



最後，向上滾動並檢查／最佳化所有其他設定，例如各項追蹤靈敏度、注視強度等。



在 VTube Studio 中，建議保持攝影機預覽關閉，並讓螢幕完全變暗以節省電力並確保 iPhone／iPad 不會發燙。使用時您也可以／應該一邊進行充電。在正常情況下不應出現過熱情形，尤其是較新的裝置。像 iPhone X 這樣的較舊裝置可能會有些發熱，但也不應達到燙手的程度。



## 故障排除（如果 iPhone／iPad 無法連線）



如果 VSeeFace 與 VTube Studio 無法建立連線，通常與某種網路問題有關。可能是以下原因之一：



* 防火牆或防毒軟體／安全性軟體封鎖了連線。請為 VSeeFace 新增例外規則，或暫時將其停用以確認是否能解決問題。測試完畢後請務必重新啟用。

* 您的電腦與 iPhone／iPad 未處於同一個 WiFi／區域網路。如果您的路由器有多個 WiFi 網路（例如 2.4 GHz 與 5 GHz），請嘗試連接同一個。

* 電腦上的網路連線未設定為「私人網路」。請確保已設為「私人」。



所有這些問題以及更多內容在 [VTube Studio 的連線問題](https://github.com/rubujo/VTubeStudio/wiki/連線問題＆故障排除)頁面中有詳細解說。該頁面列出的所有問題同樣適用於 VSeeFace 連線。



您可以在 [VSeeFace 官方網站](https://www.vseeface.icu/)上找到更多資訊與 VSeeFace 專屬的疑難排解步驟。



## 我可以在哪裡取得協助？



如果您需要有關 VTube Studio 的協助，請查看 [VTube Studio Discord](https://discord.gg/VTubeStudio)。



如果您對 VSeeFace 有任何疑問、問題或回饋，請前往 [@Virtual_Deat](https://x.com/Virtual_Deat) 的 Discord 伺服器中的 **#vseeface** 頻道：https://discord.gg/BjBgk7k
