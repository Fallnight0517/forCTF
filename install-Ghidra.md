## Ghidra 安裝與首次反編譯教學

Ghidra 沒有傳統的「安裝程式」，它是免安裝版，但**必須先安裝特定版本的 Java 才能運行**。請跟著以下步驟進行：

1. **安裝 Java JDK 17+:** Ghidra 運行的必要條件.
Ghidra 是用 Java 寫成的。你必須安裝 **JDK 17 或更新的版本**（建議下載 64-bit 版本）。

* 推薦前往 [Eclipse Temurin](https://adoptium.net/) 或 [Amazon Corretto](https://aws.amazon.com/tw/corretto/) 下載免費的 JDK 並完成安裝。


2. **下載與解壓縮 Ghidra:**
* 前往 Ghidra 的 [官方 GitHub Releases 頁面](https://github.com/NationalSecurityAgency/ghidra/releases)。
* 下載最新版的 `.zip` 壓縮檔（例如 `ghidra_xx.x.x_PUBLIC_xxxx.zip`）。
* 將下載的檔案解壓縮到你喜歡的資料夾（例如 `C:\Ghidra`）。


3. **啟動 Ghidra:**
打開你剛剛解壓縮的資料夾：

* **Windows 用戶**：點擊兩下 `ghidraRun.bat`。
* **Mac/Linux 用戶**：在終端機執行 `./ghidraRun`。
* *註：第一次啟動時，如果有跳出黑色命令提示字元視窗，請不要關閉它。*


4. **建立專案並匯入程式:** 準備你的分析目標.
1. 在 Ghidra 主介面中，點選 `File -> New Project`，選擇 `Non-Shared Project`，隨便取個專案名稱。
2. 把你想分析的執行檔（例如一個 `.exe` 檔或 `.bin` 檔）直接**拖曳**進 Ghidra 的專案視窗中。
3. 彈出的視窗中直接按 `OK`，Ghidra 會初步辨識這個檔案的格式。


5. **開啟 CodeBrowser 並自動分析:** 見證奇蹟的時刻.
1. 在專案視窗中，**點擊兩下**你剛剛匯入的檔案。這會開啟名為 **CodeBrowser** 的核心分析介面。
2. 右下角會跳出提示問你是否要立即分析（Auto-Analyze），請點擊 **Yes**。
3. 接著直接按 **Analyze**，讓右下角的進度條跑完（如果是大程式可能需要幾分鐘）。


---

## 如何找到「虛擬碼」？

當分析進度條跑完後，尋找程式邏輯的起點：

1. 看向左側的 **Symbol Tree**（符號樹）面板。
2. 展開 `Functions` 資料夾。
3. 尋找並點擊名為 `main`、`entry` 或你想看的函數名稱。
4. 你的畫面中間會跳轉到該函數的組合語言；而**畫面右側的 Decompile 視窗，就會立刻顯示出易讀的 C 語言虛擬碼**！

> **專家小技巧**：在右側的 Decompile 視窗中，你可以對著看不懂的變數名稱（如 `iVar1`）點擊右鍵選擇 `Rename Variable`（快捷鍵 `L`），將它改成有意義的名稱。這個動作會同步更新整個程式碼，是逆向工程中最常用的技巧！

---

有的！Kali Linux 身為最知名的滲透測試作業系統，裡面**內建了一整個「逆向工程」（Reverse Engineering）的專屬工具類別**，Ghidra 當然也在其中。

### Ghidra 在 Kali 中的使用方式

Kali 官方已經把 Ghidra 收錄在軟體源（Repository）中。這代表你**完全不需要像在 Windows 裡那樣手動去下載 Java 和設定環境變數**，Kali 都幫你處理好了。

* **檢查是否已安裝**：點開 Kali 左上角的應用程式選單，尋找 `05 - Reverse Engineering` 分類，看看裡面是否有 Ghidra 的圖示。
* **一鍵安裝指令**：如果你的 Kali 是預設輕量版而沒有看到它，只要打開終端機輸入以下指令，系統就會自動把所需環境和 Ghidra 一次裝好：
```bash
sudo apt update && sudo apt install ghidra

```


* **啟動方式**：安裝完成後，直接在終端機輸入 `ghidra` 即可開啟程式。

---

### Kali 裡面還有哪些「大神級」的同類工具？

除了 Ghidra，Kali 還打包了幾個非常有名的逆向分析與反編譯工具，各自擅長不同的領域：

#### 1. Cutter（強烈推薦給新手）

如果你覺得 Ghidra 的介面有點像上個世紀的產物，Kali 裡面另一個極度受歡迎的圖形化逆向工具叫做 **Cutter**。
最棒的是，**Cutter 內建了 Ghidra 的反編譯引擎**！這意味著你可以擁有跟 Ghidra 完全一樣的「C 語言虛擬碼」轉換能力，但同時享受更具現代感、更直覺、且支援深色模式的介面。

#### 2. JADX-GUI（手機 App 專用）

如果你想分析的不是電腦執行檔，而是 **Android 手機 App（`.apk` 檔）**，Kali 內建的 JADX 是目前的業界標準。它可以直接把 APK 檔層層剝開，並反編譯回開發者當初寫的 Java 原始碼。

#### 3. GDB 系列（動態除錯專用）

Ghidra 和 Cutter 屬於「靜態分析」（像看藍圖一樣，在程式不執行的狀態下看程式碼）。但很多時候遇到惡意程式加殼或混淆，靜態看會是一團亂。這時資安人員會使用 Kali 內建的 **GDB** 進行「動態分析」——也就是讓程式實際跑起來，像看 X 光一樣即時觀察記憶體與暫存器的變化。
