VTube Studio 支援在 macOS 上即使 VTube Studio 視窗不在焦點（背景執行）時亦可觸發快速鍵。然而，這需要 VTube Studio 在背景讀取鍵盤輸入，基於安全性考量，系統預設通常不允許此行為。



因此，為了使此功能正常運作，您必須授予 VTube Studio **兩項權限**。這兩項權限都必須處於啟用狀態。



1. 「輔助使用」（Accessibility）權限。

2. 「輸入監控」（Input Monitoring）權限。



如果未授予這些權限，將無法讀取背景按鍵。請確保在 macOS 系統設定中將其啟用。



### 1. 新增輔助使用權限



* 開啟 macOS 系統設定。

* **隱私權與安全性** => **輔助使用** => **將 VTube Studio 新增至清單並確保切換按鈕處於開啟狀態。**

* 如果 VTube Studio 正在執行，請重新啟動它。



### 2. 新增輸入監控權限



* 開啟 macOS 系統設定。

* **隱私權與安全性** => **輸入監控** => **將 VTube Studio 新增至清單並確保切換按鈕處於開啟狀態。**

* 如果 VTube Studio 正在執行，請重新啟動它。



### 如何將 VTube Studio 新增至這些權限清單？



您必須在 Steam 資料夾中找到 VTube Studio 的可執行檔。通常它位於此處：



``Macintosh HD > 使用者 > 使用者名稱 > Library > Application Support > Steam > steamapps > common > VTube Studio``



如果您在使用者資料夾中找不到 `Library` 資料夾，請按照此說明將其取消隱藏：https://discussions.apple.com/thread/254002152?sortBy=best



⚠️ **請確保將 VTube Studio 新增至這兩個清單中，並確認它們均已切換為開啟狀態。** ⚠️ 



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/macos_acc_bg_3.png]]



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/macos_acc_bg_2.png]]



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/macos_acc_bg_4.png]]
