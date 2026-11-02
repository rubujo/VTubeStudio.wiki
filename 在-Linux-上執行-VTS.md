以下是如何在 Linux（特別是 Arch Linux）上使用 **OpenSeeFace** 進行人臉追蹤來執行 **VTube Studio** 的說明。這需要一些 Linux 的技術知識，不建議初學者使用，但如果您正在閱讀這篇文章，我相信您已經了解這一點了。



感謝 **Ruyi#0110** 製作了此指南。



# 指南：在 Linux 上使用 OpenSeeFace 網路攝影機追蹤來執行 VTube Studio



使用的發行版：**Arch Linux**。開頭的 `$` 符號代表命令列的提示符號，輸入時請勿包含它。



## 安裝 python39



`$ sudo pacman -Sy python39`



請注意，`pacman` 不能在沒有 `sudo` 的情況下執行。`pacman` 是所使用之 Arch Linux 上的套件管理程式，您的系統可能有所不同。



`-Sy` 是 `pacman` 的參數，指示其更新軟體庫鏡像並安裝套件。



`python39` 是套件本身的名稱（在 Ubuntu 上可能被稱為 `python3.9`）。



## 安裝所需套件



`$ sudo pacman -Sy python-pip python-virtualenv git`



`python-pip` 是我們用來在虛擬環境中安裝套件的工具。



`python-virtualenv` 則是虛擬環境工具本身。



`git` 用於下載 `OpenSeeFace`。同樣地，套件名稱可能會有所不同，某些套件可能您已經安裝過了。



*注意：* 在 Ubuntu 24.04 上設定 Python 環境的等效指令如下：

```bash

sudo add-apt-repository ppa:deadsnakes/ppa

sudo apt update

sudo apt-get install python3.9-distutils

python3.9 -m pip install tomli

virtualenv -p python3.9 env

```



## 下載／安裝 OpenSeeFace



`$ git clone https://github.com/emilianavt/OpenSeeFace`



然後進入該資料夾：



`$ cd OpenSeeFace`



並建立虛擬環境：



`$ virtualenv -p python39 env`



接著啟用虛擬環境：



`$ source env/bin/activate`



並安裝執行人臉追蹤所需要的全部套件：



`$ pip install onnxruntime opencv-python pillow numpy==1.26.1`



此處 `numpy` 指定版本的原因，是因為我們需要特定舊版本的 `numpy`。必須使用此特定版本。



最後，在啟動人臉追蹤器之前，我們需要確認 VTube Studio 能夠偵測到它。



在您的 Steam 收藏庫中對 VTube Studio 按一下右鍵，選取「內容」>「已安裝檔案」>「瀏覽」。



前往 `VTube Studio_Data` > `StreamingAssets` 資料夾，並開啟 `ip.txt`（若該檔案不存在，請先建立）。



在該檔案內，您需要確認兩項設定正確無誤：

`ip=0.0.0.0`

以及

`port=11573`



編輯／新增完畢後請確認已儲存檔案。現在，VTube Studio 將會監聽人臉追蹤器的正確 IP 和連接埠。



現在，見證奇蹟的時刻到了！回到您的終端機並輸入：



`$ python facetracker.py  -W 1280 -H 720 --discard-after 0 --scan-every 0 --no-3d-adapt 1 --max-feature-updates 900 -c 0`



請注意，`-c 0` 代表您的攝影機編號。它通常是 `0`，但如果您有多個攝影機（例如 Valve Index 上的攝影機），您可能需要在此處嘗試不同的數字（例如 `1`、`2` 等）。



## 啟動 VTube Studio



現在您應該可以開啟 VTube Studio，選取 `VTubeStudioCam` 並開始體驗（如果解析度顯示為 4x4 請不用擔心，我們只需要取得其中的 `OpenSeeFace` 追蹤資訊即可）。



請注意，每次要使用 `OpenSeeFace` 時都需要先啟用虛擬環境，使用以下三個指令：



* `$ cd OpenSeeFace`

* `$ source env/bin/activate`

* `$ python facetracker.py -c 0 -W 1280 -H 720 --discard-after 0 --scan-every 0 --no-3d-adapt 1 --max-feature-updates 900`



請注意，`-c 0` 代表您的攝影機編號。它通常是 `0`，但如果您有多個攝影機（例如 Valve Index 上的攝影機），您可能需要在此處嘗試不同的數字（例如 `1`、`2` 等）。
