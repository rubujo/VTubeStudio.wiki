<p float="left">

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/akaridance_anim.gif" width="110" /> 

  <img src="https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_icon_text_dark.png" width="200" /> 

</p>

**VNet** 是 VTube Studio 內建的**線上連動合作系統**，為適用於 Windows 與 macOS 的**付費 DLC**。

您可以在此購買：https://store.steampowered.com/app/2384550

* 每次連動房間**最多支援 6 人**同時參與。

* 您**必須透過 Steam 啟動 VTube Studio** 才能使用 VNet。

* 您載入的任何模型與物品（包含 Live2D 物品）都會**自動同步給其他參與者**。目前對於載入數量沒有限制。

* 您可以將物品釘選到其他人身上，也可以拿走別人的物品！

* 透過 VNet，連動夥伴將會**直接出現在您的 VTS 畫面中**，您不再需要忍受連動視訊畫質壓縮或延遲問題。

* 您甚至可以**將其他參與者的模型釘選在自己身上**。

* 動作資料是透過 Steam P2P 網路在參與者之間傳輸，因此您必須登入 Steam 才能使用此功能，且主持連動的主揪必須與所有參與者互為 **Steam 好友**。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_top.png]]

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/bunny_point.png|alt="重要重點！！"|height=59px|width=189px]]<br/>

**注意：** 本頁面主要介紹 VNet 的功能與操作教學。若您想深入了解連線安全性細節，請參閱[[VNet-安全性]]頁面。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_bottom.png]]

## 如何主持／加入連動房間？

主選單中有兩個對應按鈕：

* **【左側】：協作設定**

  * 用於建立或加入連動。此介面會顯示個人私密資訊，例如 Steam 帳號名稱、Steam ID 與 Steam 個人檔案頭貼。

* **【右側】：協作控制**

  * 在連動進行期間使用。此介面僅會顯示各成員的暱稱，不會洩漏個人隱私資訊，適合直播中開啟。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_main_buttons.png]]

在`協作設定畫面`中，您可以選擇主持或加入連動房間。接著請設定一個暱稱，此暱稱將在連動期間用來標示您的身分，並替代顯示您的 Steam 名稱或 Steam ID，保護個人隱私。

請確認輸入正確的密碼，且所有連動成員均使用相同版本的 VTube Studio。接著執行主持／加入步驟：

* 若您是**主持**連動，最多可從好友名單中選取 5 位 Steam 好友加入連動房間。---> 接著點擊 `Host` 按鈕。

* 若您是**加入**連動，必須在名單中選取正在主持該連動的 Steam 好友。---> 接著點擊 `Join` 按鈕。

您還可以選擇`檔案伺服器區域`。這決定了您的檔案將上傳至哪個 VNet 節點伺服器。建議選擇距離您最近的區域，讓模型／物品的上傳速度達到最快。

主揪還可以自訂`資料 FPS`，決定連動成員之間同步動作資料的更新頻率。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_top.png]]

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/bunny_point.png|alt="重要重點！！"|height=59px|width=189px]]<br/>

建議由網路連線品質最佳（上傳／下載頻寬最高且穩定）的人來主持連動！

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/hint_bottom.png]]

點擊右上角按鈕可以進入一般連動設定。在此處您可以禁止分享拖曳載入的外部物品（作為一項安全防護措施），亦可限制 VTS 檔案分享的上傳與下載頻寬。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_basic_setup_2.png]]

設定完成後，畫面上會列出所有目前已加入連動的成員，您可以確認名單後決定是否進入。

一旦加入連動房間，您所載入的所有模型／物品都會自動同步至其他所有成員的畫面上。

在此介面中會顯示所有連線成員的 Ping 值延遲，以及背景是否正在上傳／下載任何物品或模型。頭貼旁出現紅點代表該名好友目前尚未真正進入連動房間。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_users_list.png|height=430px]]

當有人加入房間時，對方的模型／物品會自動在畫面上生成；當對方離開時則會自動消失。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_main_scene.png]]

## 我可以把物品釘選在其他人身上嗎？

可以！只需載入任何物品並將其拖曳釘選至其他成員的模型上。畫面上會顯示數秒鐘的「釘選中……（Pinning...）」倒數計時。在倒數進行期間，您仍可隨意移動、旋轉該物品，或是將其移開以取消倒數。

倒數結束且對方電腦完成下載後，該物品就會在對方的畫面中載入並成功釘選在對方的模型上。此時該物品的所有權將轉移為「對方」的物品。

您也可以點擊其他成員身上的物品將其取走。點擊時系統會跳出確認提示：「您想拿走這個物品嗎？（Do you want to take this item?）」。

如果被釘選的物品是會隨追蹤產生反應的 Live2D 物品，該物品將會依據其所釘選之成員的即時追蹤數值產生相應動態。

若該物品設定為[穿插在模型圖層之間](https://github.com/rubujo/VTubeStudio/wiki/層間物品釘選)，釘選至其他成員身上時亦能正確維持圖層深度排序，只要對方的模型具備相同的 ArtMesh ID，或該物品使用了「永遠置於最前方／最後方」等特殊模式。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_cross_pinning_1.png|height=630px]]

## 開啟連動畫面時顯示「無法連線至 Steam 伺服器」怎麼辦？

請確認您是透過 Steam 正常啟動 VTube Studio。此外，請嘗試重新啟動 Steam，並確保 Steam 與 VTube Studio 皆已更新至最新版本。

若問題仍未解決，請嘗試在 VTube Studio 中開啟 [Steam 工作坊](https://github.com/rubujo/VTubeStudio/wiki/Steam-工作坊)並隨意下載一個物品，接著再重試連動。

最後，請確認您的 Steam 帳號已設定有效的個人檔案頭貼。有時 Steam 會遺失或刪除頭貼，導致帳號無法正常連線至 Steam 伺服器。

## 如何調整模型前後圖層順序？

您可以自由拖曳、縮放與旋轉您自己的模型。可使用滑鼠左鍵或右鍵進行拖曳：

* **【左鍵】：** 以滑鼠左鍵點擊並拖曳模型時，您的模型會被移至最上層（高於其他所有成員的模型）。此變更會在您自己以及所有參與者的畫面上同步生效。其他成員也可以用同樣方式將自己移至最上層。

* **【右鍵】：** 以滑鼠右鍵點擊並拖曳模型，則僅會移動位置，而不會變更前後圖層順序。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_gif_drag.gif]]

此外，您也可以為每位成員指定固定的顯示圖層順序。開啟「**協作控制畫面**」，啟用「**使用固定排序**」並點擊「**排序**」即可調整先後順序。此自訂順序僅會在您本機畫面上生效，無論您是否控制其他成員的位置，都會套用這套圖層順序。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_manual_order.png|width=670px]]

## 如何檢視誰已加入連動？

請點擊右側按鈕開啟「**協作控制畫面**」。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_control_2.png|width=670px]]

此畫面在直播進行中開啟非常安全，因為它不會顯示任何如 Steam ID 等隱私資料，僅會呈現成員自訂的暱稱。房主在清單中會標有一頂小皇冠圖示。

您也可以隨時在此處退出連動房間。當房主退出時，整場連動工作階段將會結束，所有成員隨之斷線。

**關於 Ping 值：** Ping 是您的動作資料送達房主電腦並由房主回應至您本機所需的網路延遲時間（以毫秒 ms 為單位）。因此依定義，房主本人的 Ping 永遠是 0 ms。您的 Ping 值主要取決於您與房主之間的實體距離，以及您的網路頻寬品質。一般通常介於 100 至 300 ms 之間。

在此畫面中，您可以針對每位成員進行 4 種控制：

* **【1】：** 切換該成員的模型位置控制權（可將其他成員轉變為 Live2D 物品，詳見後述）。

* **【2】：** 顯示／隱藏該成員的模型。若只有一位成員在進行直播串流，其他參與者可以隱藏彼此的模型，減輕 VTS 渲染與運算負擔。

* **【3】：** 顯示／隱藏該成員的物品。

* **【4】：** 設定該成員的「平滑度」（此功能未來可能會更名為「動作緩衝區」，因為本質並非單純平滑運算）。允許您在 0 到 1 秒之間為動作資料設定緩衝。較大的緩衝區能有效消除網路延遲所造成的動作卡頓或瞬移，但相對會帶來些許延遲。若網路流暢無卡頓，建議保持在 0.05（預設）至 0.10 秒之間；若出現抖動則可逐步調高直到平順為止。

此外，每位成員下方有兩條進度條，顯示對方目前是否正在背景上傳／下載模型或物品資料。進度條會呈現傳輸進度，將滑鼠懸停於其上方時還會顯示剩餘傳輸檔案大小。

## 如何將其他成員釘選在自己身上？

只需針對該成員開啟`「由您控制位置」`即可。這本質上會將對方的模型轉變成一個 Live2D 物品，您可以像操作物品一樣隨意拖曳、縮放、旋轉它，甚至將它釘選在您自己的模型身上。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_gif_pin_to_other.gif]]

## 我的 Live2D 模型包含逐格動畫參數，但在其他成員畫面中看起來破圖，該如何解決？

請嘗試針對這些逐格 Live2D 參數關閉 `VNet 參數平滑化`。您可以在此處進行設定：

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/vnet_param_smoothing.png]]

## VNet 的效能表現如何？需要高規格電腦與高速網路嗎？

同時渲染並運算多個複雜的 Live2D 模型對 CPU 有一定要求。但本質上這與在一台電腦上透過 VTS 的 Live2D 物品功能載入多個模型是完全相同的。

由於所有連動對方的模型僅儲存於記憶體（RAM）中，絕不會寫入連動夥伴的硬碟上，因此載入多個大型模型會消耗可觀的記憶體：如果下載的加密模型檔案總計為 50 MB，當模型載入時，VTube Studio 的記憶體使用量將至少增加 50 MB。物品亦同理。

網路頻寬方面，取決於您希望以多快的速度向其他成員發送模型動態資料。在 30–60 FPS 下，VTube Studio 的上傳／下載頻寬需求大約為 30–60 kb/s。對於房主而言，頻寬需求通常約為 100–300 kb/s。所需頻寬主要取決於使用模型的複雜度（Live2D 參數總數）。

目前連動房間最多支援 6 人同時連線。但請注意，在一台電腦上同時運行 6 個高度精細的複雜模型對 CPU 負擔較重；若是結構單純的模型則運作十分輕鬆。

## 是否有任何限制？（例如物品／模型大小或 Live2D 物品限制）

目前設有以下幾項規格限制，但在正常使用 VNet 的情況下通常很難觸及這些上限：

* **【1】：** 您可以載入任意數量的物品、Live2D 物品或模型。

* **【2】：** 載入的任何物品／模型最多包含 150 個檔案。

* **【3】：** 載入的任何物品／模型總檔案大小上限為 300 MB（經 VNet 壓縮後）。

* **【4】：** 若物品／模型中有單一檔案壓縮後超過 95 MB，將無法正常載入傳輸。

* **【5】：** 您可以載入任意數量的 Live2D 物品，但若所有 Live2D 物品的 Live2D 參數總數累計超過 100 個，導致總數超標的那些 Live2D 物品將無法同步參數數值。不過它們依然會在其他成員的畫面上載入，並在對方本機維持物理搖晃反應。

* **【6】：** Live2D 參數數值不可大於 9000 或小於 -9000。

* **【7】：** 所有模型／物品皆常駐於記憶體中。若在連動期間載入了非常多巨大的模型與物品，VTube Studio 的記憶體佔用量會持續增長。目前系統未對記憶體總量設定硬性上限，因此若記憶體不足可能會導致軟體閃退崩潰。

* **【8】：** 單次連動時間上限為 24 小時。超過 24 小時後房間會自動結束，需重新開房。

## 可以在連動期間修改模型設定嗎？

部分模型設定可能可以即時調整，但一般而言強烈不建議在連動中變更設定。

## 可以一邊使用 VNet，一邊與朋友玩 Steam 遊戲嗎？

可以！您可以透過 Steam 同時開啟 VTube Studio 以及任意數量的 Steam 遊戲。

如果該款遊戲使用了 Steam 的`「邀請加入遊戲」`功能，請確保您是在開啟 VTube Studio **之後**才啟動遊戲。這樣 Steam 才會將該遊戲標記為「當前遊玩中」，發送出的所有好友邀請也才會正確對應該遊戲。

## 發生異常該如何處理？

若遇到任何程式錯誤，歡迎回報至 VTube Studio Discord 社群：https://discord.gg/VTubeStudio :heart:

您亦可在連動設定中開啟**詳細記錄**。但請僅在排查疑難雜症時開啟，因為此選項會以極快頻率輸出大量日誌，可能會拖慢軟體效能或產生龐大的記錄檔案。

[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/vnet/detailed_log_c_e.jpg|width=700px]]

## 為什麼我有時會在連動過程中斷線？

中斷連線可能由多種因素引起。網路連線的微小波動可能會導致 Steam 將您從連動房間中踢出。如果您是房主，這代表整場連動會瞬間結束且全員斷線。若發生這種情況，您必須重新開房主持連動。

其他引發 Steam 連線異常的常見原因包括：

* VPN 代理軟體

* 防毒軟體／反間諜軟體及其他安全性防護工具（例如 AVG）

* 防火牆阻擋

* 系統效能加速／最佳化軟體

* 佔用大量網路頻寬的 P2P 下載軟體

* Steam 官方伺服器暫時不穩定或停機維護

* ……等等。

更多疑難排解資訊請參閱 Steam 官方說明文件：https://help.steampowered.com/zh-tw/faqs/view/1F39-DCB4-FF28-5748

此外，Steam **每週皆有固定例行性維護時間**。在維護期間，Steam 線上服務（包含 VTube Studio 的 VNet）將暫時無法連線。維護通常於**每週二太平洋時間下午 3–4 點左右（臺灣時間週三清晨 6–7 點左右）** 進行，通常持續約 **10–30 分鐘**。請妥善規劃您的連動直播時段。

您可以在此第三方網站即時查看 Steam 當前伺服器運作狀態：https://steamstat.us/

## VNet 的安全性如何？我的模型會被偷走嗎？

完整的資安機制說明請參閱[[VNet-安全性]]頁面。整體而言，如果您不信任連動房間的其他參與者，請勿使用此功能；因為惡意成員可能會利用特製的側錄軟體在連動期間盜取您所分享的模型檔案（僅限您載入的模型與物品）。這一點對於 VNet 以及任何需要將模型傳送給其他參與者的連動軟體皆然。連動房間以外的外部人員則絕對無法竊取您的模型。

VNet 只是您在連動合作時可選用的其中一項工具。在許多情境下，採用基於視訊畫面分享的工具（如 [VDO.Ninja](https://vdo.ninja/)、[Discord](https://discord.com/)、[ping.gg](https://ping.gg/) 或 [MultiV](https://iv.gg/multiv/login)）仍是非常理想且安全的選擇。

若您是資安研究人員並發現了任何系統漏洞，歡迎透過 **support at denchisoft dot com** 與我聯繫 :heart:
