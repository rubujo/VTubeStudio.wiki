# Web 物品



**Web 物品（Web Items**） 是 VTube Studio（僅限 Windows／macOS）提供的一種物品類型。



Web 物品本質上是一個完整的網頁瀏覽器，作為物品存在於 VTube Studio 中。它們可以像一般物品一樣進行移動、旋轉與釘選，但顯示的是您可以進行互動的網頁。在底層技術上，Web 物品使用 [Chromium 嵌入式框架（CEF）](https://en.wikipedia.org/wiki/Chromium_Embedded_Framework)，因此具備 Google Chrome 的大部分功能。



Web 物品基本上就像「OBS 瀏覽器來源」（同樣使用 CEF），只不過是直接存在於 VTube Studio 內部。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/web_items_a.png|alt="VTube Studio Web 物品"|width=792px]]



一些基本資訊：



* 任何能在 Google Chrome 中正常運作的網站，也能在 VTube Studio Web 物品中正常運作。

* 就像 OBS 瀏覽器來源一樣，Web 物品也支援透明網頁背景。如此一來，您可以輕鬆地直接在 VTS 中使用聊天室小工具、贊助小工具等。

* 就像使用一般瀏覽器一樣，您可以登入網站、使用 Cookie 儲存資料等。根據您的 Web 物品設定，每次重新啟動 VTS 時可以記住或清除登入狀態／Cookie 與其他資料。

* 亦支援音訊播放（可靜音），因此您可以直接將 Twitch／YouTube 影片載入為 VTS 中的可釘選物品。

* Web 物品亦可與物品場景搭配使用，因此您可以使用快速鍵載入帶有特定預設設定／URL 的 Web 物品。

* Web 物品**不會**透過 [VNet 多人遊戲](https://github.com/rubujo/VTubeStudio/wiki/多人遊戲)進行同步。在連線聯動時，它們僅會在您自己的畫面中顯示。

* 您也可以使用**快速鍵**來執行生成新的 Web 物品、刪除它們或將其靜音／取消靜音等操作。



## 快速操作按鈕



當您將滑鼠懸停在 Web 物品右上角時（見上圖），會顯示幾個按鈕。大多數都淺顯易懂。一些特殊按鈕如下：



* `設定按鈕：` 開啟完整的設定頁面。這讓您可以存取所有 Web 物品設定，例如物品裁切、滾輪靈敏度等。

* `鎖定按鈕：` 讓您鎖定／解鎖此 Web 物品。當與載入的網頁進行互動時，您應該鎖定 Web 物品，否則您會同時滾動／拖曳該物品本身。

* `互動按鈕：` 開啟／關閉此 Web 物品的網頁互動功能。當您想要拖曳／移動／縮放 Web 物品時，應該關閉互動功能，否則您會同時與網頁發生互動。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/web_items_examples.png]]



## 快速鍵與物品場景



您可以使用 `觸發 Web 物品操作`（Trigger Web Item Action）類型的快速鍵對 Web 物品執行各種操作，例如：

* 生成新的 Web 物品。

* 刪除所有 Web 物品。

* 將所有 Web 物品靜音／取消靜音。

* …以及更多！



此外，Web 物品亦相容於[「物品場景以及物品快速鍵」](https://github.com/rubujo/VTubeStudio/wiki/物品場景以及物品快速鍵)。這意味著您可以設定好 Web 物品並將其儲存至物品場景中，然後使用快速鍵載入／卸載這些 Web 物品。



Web 物品將連同其 URL、解析度、位置、靜音狀態等一同儲存在物品場景中。



<p float="left">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/web_items_item_scenes.gif" width="490" /> 

</p>



## 背景透明度



如同 OBS 瀏覽器來源一樣，VTube Studio Web 物品支援帶有透明背景的網頁。您可以使用此功能將聊天室視窗或贊助小工具等直接放入 VTube Studio。在完整的 Web 物品設定中可以找到為特定 Web 物品啟用／停用透明背景的選項。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/web_items_settings_a.png|width=613px]]



## 載入本機檔案



就像 Google Chrome 一樣，您可以使用 Web 物品來載入本機檔案（文字、圖片、HTML 網頁…）甚至瀏覽本機資料夾。



預設情況下此功能處於關閉狀態，因此您必須手動允許載入的 Web 物品存取本機檔案。完成設定後，您只需將本機檔案路徑用作 Web 物品的 URL，即可進行載入。



格式範例：

* `C:\Downloads\my_video.mp4` 將在 Web 物品上載入並播放本機影片。

* `C:\` 將顯示該資料夾的內容。開啟本機資料夾時請**格外小心**，其中可能包含個人隱私資訊。

* `file://C:` 與上述相同，只是使用 `file://` 前綴明確而非隱式地開啟本機檔案。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/web_items_local.png]]



## 預設值



您可以針對某些選項設定預設值，例如新生成的 Web 物品是否應該靜音，或是新 Web 物品是否應該被允許載入本機檔案。



這些預設值可以在 Web 物品設定中進行配置（在設定清單中向下滾動）。



## 限制事項



Web 物品具有以下各項限制：



* 它們**不會透過 [VNet 多人遊戲](https://github.com/rubujo/VTubeStudio/wiki/多人遊戲)進行同步**。同步瀏覽器上下文將極度不安全。在連線聯動期間，您的 Web 物品僅會在您自己的一側顯示。

* 在 Web 物品中播放高解析度影片時，效能並非最佳。如果您遇到效能問題，或同時播放多個 YouTube 影片時，建議將 Web 物品的解析度維持在 1024 像素以下。

* 由於 CEF 的限制，縮放比例（Zoom Level）是按網域（Domain）共用的。這意味著所有處於同一個網域下的 Web 物品都將具有相同的縮放比例。



## 特殊檔案格式支援（.mp4、.pdf 等）



Web 物品可以直接顯示特定格式的檔案，例如影片、音樂檔案或文字檔案。無論這些檔案儲存在線上還是電腦本機，皆可正常運作。



支援的格式包括：`.mp4`、`.webm`、`.mp3`、`.bmp`、`.pdf`、`.txt`、`.html`、`.json`



您也可以直接將這些類型的檔案拖曳至 VTube Studio 視窗中。如此一來將會在 VTube Studio Web 物品中載入該檔案。對於直接拖入 VTube Studio 的 Web 物品，系統會自動開啟本機檔案存取權限。即使以此方式載入圖片檔案（例如 `.bmp`），它仍然是一般的 Web 物品，不會透過 VNet 進行分享。



## 安全性



Web 物品使用 [Chromium 嵌入式框架（CEF）](https://en.wikipedia.org/wiki/Chromium_Embedded_Framework)。這意味著在 VTube Studio Web 物品中開啟 URL 的安全性基本上與在 Google Chrome 中開啟該 URL 相同。



這表示 Web 物品相對安全，但您絕不應該造訪任何可疑網站或開啟觀眾在聊天室中隨意傳送的連結。



在 Web 物品中開啟的網站一律被禁止存取您的網路攝影機或麥克風。基於安全性考量，沒有任何方法可以允許 Web 物品存取您的網路攝影機／麥克風。



VTube Studio 外掛程式無法透過 API 生成 Web 物品。Web 物品顯示的任何網站都必須由使用者手動開啟（或透過先前儲存的物品場景開啟）。



若外掛程式未來獲得存取 Web 物品功能的權限，該功能將受到額外[權限](https://github.com/DenchiSoft/VTubeStudio/tree/master/Permissions)機制的保護。



## Web 物品與 Steam 工作坊



Web 物品無法上傳至 Steam 工作坊。



## API 存取



Web 物品一個有趣的特點是，它們本身也可以成為 VTube Studio 外掛程式：

1. 將 URL 為 `https://website.com/my_vts_plugin_url.html` 的 Web 物品載入至場景中。

2. 該網站使用 JavaScript 連線至 VTube Studio API。

3. 該網站現在既是 VTube Studio 中的一個物品，同時又透過 API 連線至 VTube Studio。

4. 該網站可以使用 VTube Studio API 來移動、釘選、取消釘選、刪除它自己的物品本身。

5. 當物品被刪除時，瀏覽器處理程序會結束，API 連線亦會隨之自動中斷。



*注意：* 如果外掛程式想要移動、釘選它自己的物品，它需要知道該物品的*物品執行個體 UUID*（Item Instance UUID）。載入至 VTube Studio Web 物品中的網站在頁面載入時可以使用 JavaScript 接收該 ID，詳見[「Web 物品 ‐ 物品 UUID 監聽器」](https://github.com/rubujo/VTubeStudio/wiki/Web-物品-‐-物品-UUID-監聽程式)。



一般而言，與 Web 物品相關的 API 存取非常有限：



* VTS 外掛程式無法生成 Web 物品。

* 您可以使用 API 像處理一般物品一樣移動、釘選和刪除 Web 物品。

* 未來可能會提供更進階的功能，例如允許外掛程式載入 URL。如果加入此功能，將需要外掛程式手動請求並由使用者授予額外的[權限](https://github.com/DenchiSoft/VTubeStudio/tree/master/Permissions)。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/web_item_api_1.png|width=587px]]
