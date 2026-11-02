⚠️ **此功能僅適用於 Live2D 模型師！如果您不是 Live2D 模型師，請忽略此頁面。** ⚠️ 



VTube Studio 可以使用 **Live2D Cubism 外部應用程式**功能直接連線至 Live2D Cubism Editor。



這實現了以下整合功能：

* 您可以將追蹤資料從 VTS 傳送至 Live2D Cubism Editor 中。在 Live2D Cubism 的物理演算預覽視窗中擁有即時的追蹤動態，可讓物理設定變得更加輕鬆，因為您無需匯出模型即可直接查看物理設定對人臉追蹤動態的反應。這在直接使用來自 VTube Studio 的追蹤資料於 Live2D Cubism Editor 中錄製動畫時也很有用。

* VTube Studio 可以自動偵測何時從 Live2D Cubism Editor 匯出模型。當模型匯出時，VTube Studio 可以自動將模型複製到 VTube Studio 模型資料夾中。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_api_editor_vts_2.png]]



## 如何設定



首先，您必須確保開啟了 Live2D Cubism Editor API。依序選取 `檔案` => `外部應用程式連線設定...`，然後按一下播放圖示以啟動 API。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_api_editor_1.png]]



完成後，在 VTube Studio 中啟動與 Live2D Cubism Editor API 的連線（第一個設定分頁）。如果 VTube Studio 與 Live2D Cubism 執行在不同電腦上，您也可以透過區域網路連線至 Live2D Cubism Editor API，只需開啟「編輯器在遠端電腦上執行」並填入執行 Live2D Cubism 的電腦的區網 IP 位址即可。請確保防火牆例外規則已正確設定以使其正常運作。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_api_editor_vts_1.png]]



VTube Studio 現在應會自動在背景嘗試連線／重新連線。首次連線時，您必須在 Live2D Cubism 中勾選「允許」核取方塊。此時 VTube Studio 將擁有存取 Live2D Cubism Editor API 的完整權限。VTube Studio 會記住其權杖（Token），因此您只需操作一次。



請記住，VTube Studio 會將目前載入模型的所有 Live2D 參數數值傳送至 Live2D Cubism Editor。因此，只有在兩側載入具有相同 Live2D 參數的模型時，VTube Studio 與 Live2D Cubism Editor 之間的模型動作同步才能真正正常運作。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_api_editor_2.png]]



## Live2D Editor 動畫錄製



當動畫視窗處於作用中時，您也可以使用此功能將追蹤資料傳送至 Live2D Cubism Editor。如此一來，您便可以使用 VTube Studio 追蹤資料來錄製單格畫面或完整動畫。



Live2D Cubism Editor 動畫視窗中有兩個按鈕。當 VTube Studio 未連線時，這些按鈕呈灰色且無法按下。當 VTube Studio 連線成功時，您可以**按住不放**這些按鈕以接收來自 VTS 的追蹤資料。



* **快照按鈕（Snapshot）：** 按住不放可將目前傳送的追蹤資料套用至目前選取的動畫影格。只要按住按鈕，資料就會持續傳送至目前選取的影格並覆蓋其參數值。

* **錄製按鈕（Record）：** 按住不放可錄製追蹤資料。只要按住按鈕，動畫視窗中的時間便會前進並錄製各影格資料。



使用此功能時，請記住以下幾個重點：



* 您必須始終在動畫時間軸中選取要傳送資料的目的模型。當時間軸中載入多個模型時，只要選取了其中一個模型，此功能亦可正常運作。顯然地，您在 VTube Studio 中應該載入相應的模型，以使傳送／接收的參數彼此吻合。

* 您在 Live2D Cubism Editor 動畫視窗中的動畫具有設定的 FPS（例如 60 FPS）。VTube Studio 則始終以其目前的應用程式 FPS 傳送資料。這意味著兩者之間可能存在些微的 FPS 不一致，即使您將兩者設定為相同的目標 FPS 也是如此。在某些情況下，這可能會導致動畫在 Editor 中漏掉某些未接收到資料的影格。這通常不成問題，因為它只會在影格之間進行補插值，動畫依然能維持極佳的流暢度。但是，在現有動畫資料上進行覆寫錄製時可能會引發問題，因為新接收到的動畫資料只會填補那些「遺漏的影格」，導致混合後的資料損壞。因此，不建議在現有動畫資料上直接覆寫錄製。相反地，在開始新的錄製前，請先清除時間軸上的現有資料。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_api_editor_vts_anim.png]]



## 快速鍵



在 Live2D Cubism 中製作模型時，您可能希望即時啟動／停止將參數從 VTS 傳送至 Editor。



若要這樣做，您可以在 VTube Studio 中設定一個快速鍵來切換參數資料傳送的開關。該快速鍵類型稱為 `"Live2D Editor API param sync"`。



## 效能



VTube Studio 會在每幀將所有參數數值傳送到 Live2D Cubism Editor。對於在 Live2D Cubism Editor 中以低 FPS 執行的龐大模型，這可能會導致編輯器完全凍結。



如果您的模型出現這種情況，建議僅在 Live2D Cubism 中的物理演算視窗處於作用中狀態時才使用參數同步功能，因為物理視窗通常能順暢執行。



若要確保 VTube Studio 僅在物理視窗處於作用中時傳送參數資料，請啟用「僅物理視窗」（Physics window only）切換開關。
