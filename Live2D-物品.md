**注意：** 本頁面中所使用的*「物品」*、*「素材」*與*「道具」*皆指同一個概念。



關於 VTube Studio 中整體物品與素材系統的基本功能，請參閱[此頁面](https://github.com/rubujo/VTubeStudio/wiki/物品系統)。



## 什麼是 Live2D 物品？



除了[一般的 PNG、JPG 與動態逐格素材](https://github.com/rubujo/VTubeStudio/wiki/物品系統)（GIF 等）之外，VTube Studio 還支援將完整的 Live2D 模型作為道具匯入至場景中。您亦可將它們吸附釘選在主要模型身上。藉由此功能，您可以製作出能即時跟隨臉部追蹤動態反應、具備物理搖晃效果，甚至擁有專屬快速鍵可觸發表情與動畫的智慧型 Live2D 配件道具！



例如：會呼吸擺動的動態帽子、能隨著您的臉部朝向瞄準並在點擊滑鼠時開火的槍枝，或是能隨著頭部立體轉動的精準眼鏡。Live2D 道具亦完全支援物理重力運算。



<p align="center">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/pudding_head_gif.gif" />

</p>



在正確設定下，當它們被吸附在主模型上且主模型移動時，配件身上的物理飄動效果亦會隨之產生逼真的擺動反饋。



## 如何載入與使用 Live2D 物品？



載入方式就如同載入一般物品一樣。您亦可在物品清單中透過篩選功能設定僅顯示 Live2D 物品（如下圖所示）。「水平翻轉」與「圖層順序」等設定亦完全相容於 Live2D 物品。



[如同一般物品](https://github.com/rubujo/VTubeStudio/wiki/物品系統)，Live2D 物品也是從 `Items` 資料夾讀取。只要 `Items` 資料夾中的任何子資料夾包含**有效的 VTube Studio 模型檔案**，系統就會自動將其識別為 Live2D 物品，因此您可以將任何喜歡的模型複製進該資料夾，它就會出現在物品清單中。



當您水平翻轉 Live2D 物品時，其 X 軸與 Z 軸動態會自動產生鏡像反轉。這樣一來，例如獸耳等左右對稱的配件，只需在場景中載入兩次並將其中一隻水平翻轉，兩隻耳朵就能以正確的對稱角度隨頭部轉動。



若要快速翻轉已載入至場景中的物品，可按住 **Ctrl 並點擊該物品**。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_items_select.png]]



## 如何配置與微調 Live2D 物品？（例如頭部旋轉角度 X／Y 軸不契合我的模型）



有時特定配件道具在最初製作時，預設的頭部 X／Y 旋轉幅度可能大於或小於您自己的主模型。這對於眼鏡或面具等需要精準貼合臉部的配件格外重要。



要解決此問題非常簡單：選取您想調整的物品，點擊「**設定／微調 Live2D 物品**」。在此介面中，您可以為該 Live2D 物品模型所使用的「ParamAngleX/Y/Z」Live2D 輸出參數分別指定乘數倍率。您亦可在此微調各對應參數的平滑度數值。



開啟「**在未被釘選時回到預設值**」選項，會讓該物品在未吸附於模型身上時將「ParamAngleX/Y/Z」參數數值還原為預設水平基準。例如能避免眼鏡在被拔下丟在一旁時依然跟著實況主轉頭而歪曲變形。



若開啟「**使用一般的快速鍵觸發器**」，在該物品模型內部配置的鍵盤快速鍵組合，在該物品載入期間即可直接透過實體鍵盤觸發執行。



最後，您還可以調整「**拖曳物理效果**」。拖曳物理會在手動拖曳該物品，或是該物品隨主模型位移運動時，將物理輸入推向左／右側，產生生動的慣性甩動效果。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/configure_item_live2d.png]]



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_items_adjust_params_with_button.png]]



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_top.png]]

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/bunny_point.png|alt="重要重點！！"|height=59px|width=189px]]<br/>

拖曳物理同樣適用於一般的 VTube Studio 主要模型，您可以在模型的物理設定分頁中進行配置。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_bottom.png]]



## 如何觸發 Live2D 物品內的快速鍵？



### 選項 A：*使用一般實體鍵盤快速鍵*



若您為該 Live2D 物品開啟了「**使用一般快速鍵觸發**」，只要快速鍵屬於表情或動畫類型，您就能直接透過該物品模型當初配置的鍵盤按鍵進行觸發。



### 選項 B：*透過主模型的「物品動作」快速鍵觸發*



您可以直接透過主模型身上的快速鍵，連動觸發 Live2D 物品中設定的快速鍵。只有滿足以下條件的物品快速鍵才能透過此方式跨模型觸發：



1. 快速鍵類型必須為「**表情**」、「**移除所有表情**」或「**動畫（待機／單次）** 」。

2. 該快速鍵必須具備有名稱，不可為空白。



在您的主要模型中建立一個類型為「**Live2D 物品動作**」的快速鍵：



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_items_action_hotkey_1.png]]



建立此類型的快速鍵時，下拉選單會列出您所有 Live2D 物品中的全部有效快速鍵。因此當您按下該快速鍵時，就會自動觸發指定物品中的特定快速鍵（前提是該物品當前已被載入至場景中）。



如果您在場景中同時載入了多個相同的 Live2D 物品執行個體，此操作會一次同時觸發所有同款物品的該快速鍵。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_top.png]]

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/bunny_point.png|alt="重要重點！！"|height=59px|width=189px]]<br/>

如同一般物品，Live2D 物品亦可透過 「**物品場景」快速鍵**進行批次載入與卸載。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_bottom.png]]



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_items_action_hotkey_2.png]]



或者，您也可以選擇「**最後點選的 Live2D 物品的快速鍵 1／2／3／4**」。使用此快速鍵能動態觸發畫面上最後被點擊選取之 Live2D 物品的第 N 個快速鍵。



## 我可以更改 Live2D 物品部分元件的顏色嗎？（例如膚色調整）



**重要提醒：** 許多繪師並不希望自己的畫作被擅自更改，擅自改色可能會被視為不禮貌。如果您想為模型或配件進行重新著色且該素材並非由您親自繪製，請務必先取得原繪師的明確許可。



針對特定配件素材，您可能希望更改特定部件的色彩。例如調整手部持物配件的膚色以完美匹配您自己模型的膚色，或是調整飲品顏色、眼鏡框顏色等。



若要進行重新著色，請點擊「**設定／微調 Live2D 物品**」按鈕開啟該物品。按下「**儲存**」後，畫面上會彈出以下提示對話框：



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_item_recolor_yes_no.png]]



在此介面中，您可以針對個別 ArtMesh 圖層指定「色彩增值（Multiply）」與「濾色（Screen）」疊加色。套用後這些色彩組態會直接儲存至該物品的模型檔案中，下次載入該物品時（包含透過物品場景快速鍵召喚時）就會自動套用您自訂的色彩。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_top.png]]

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/bunny_point.png|alt="重要重點！！"|height=59px|width=189px]]<br/>

對於在此選單中重新著色的 ArtMesh 圖層，原本由 Live2D 標準參數（Live2D Cubism 4.2 及以上）所控制的「濾色」與「色彩增值」功能將會被此自訂選單覆寫而失效。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_bottom.png]]



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_item_recolor.png]]



您亦可利用**快速鍵**為場景中的任何模型或 Live2D 物品切換載入這些色彩預設檔。設定方式為：先將模型調整好您想登記的 ArtMesh 色彩，接著建立一個類型為「**ArtMesh 色彩預設**」的新快速鍵，並點擊介面上的「**記錄設定**」儲存當前色彩。日後即可透過此快速鍵一鍵套用或卸載該色彩預設檔。



您也可以建立一個配置為空白設定的此類型快速鍵，作為一鍵清除該模型當前色彩預設檔的重設開關。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_item_recolor_hotkey.png]]



## 如何製作我自己的 Live2D 物品？



Live2D 物品本質上就是標準的 VTube Studio 模型！



首先，以正常方式載入您想作為 Live2D 物品的模型，並按照一般 VTS 模型的標準流程配置好所有參數對應與物理。當調整滿意後，開啟物品選單並點選「**將當前模型載入為 Live2D 物品（Load current model as Live2D Item）** 」。



此操作會直接將該模型資料夾複製一份至 `Items` 資料夾中，並立即將其作為 Live2D 物品載入。隨後您便能重新載入您的主要人物模型，並將剛剛製作的全新 Live2D 物品吸附在身上。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_items_select.png]]



Live2D 物品沒有任何類型限制，您甚至可以載入一尊完全體的人物模型，或藉此在同一個畫面中多開多個自己的人物模型分身。但請注意：同時載入多個巨大且複雜的模型在載入瞬間會讓畫面短暫凍結數秒，且若沒有高階 CPU 支撐，場景中同時運行多個大模型可能會導致顯著掉幀。



一般而言，強烈建議僅將結構輕巧的 Live2D 模型作為物品使用，例如眼鏡、杯子飲品、獸耳、翅膀等配件。



特別建議將 Live2D 物品的貼圖圖集解析度控制在 1024 或 2048 以內，以確保流暢無比的操作體驗。



## 想要拖曳 Live2D 物品但很難點選，因為必須精確點在模型實體上



這常發生在眼鏡等空心部件素材上。您可能想點擊眼鏡正中間進行拖曳，但眼鏡正中央並沒有任何 ArtMesh 圖層（該處完全透明）。因此 VTube Studio 只能在您精確點擊鏡框或鏡片時才能拖曳它。



解決此問題的簡單訣竅，是在 Live2D 模型中新增一個專門用於「**點擊碰撞判定（Hitbox）** 」的 ArtMesh 圖層。這是一個完全透明不可見、純粹用於滑鼠點擊偵測的專用網格。



在 Live2D Cubism Editor 中，依序點選 *「建模」* => *「圖形網格（ArtMesh）」* => *「建立碰撞判定網格」*。接著可將生成的透明網格自由調整為您想要的形狀與覆蓋範圍。您也可以建立多個 Hitbox 網格。從 Live2D Cubism 匯出時，請確認這些網格已妥善配置在貼圖圖集上。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/artmesh_coll_1.png]]



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/artmesh_coll_2.png]]



## VTube Studio 提示模型使用了過多遮罩，該怎麼辦？



Live2D 對剪裁遮罩有原生數量上限。預設情況下，所有已載入模型累計最多允許 64 個遮罩。此上限可在 VTube Studio 的「Live2D 遮罩設定」中進行擴充。



若您調高遮罩數量上限，請確認每個遮罩的解析度足夠高，否則部分較大的遮罩邊緣可能會出現模糊毛邊。官方推薦的平衡設定為「**256 個遮罩，每個遮罩 512x512 像素**」。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/live2d_model_mask_config.png]]
