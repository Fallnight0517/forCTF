# VSCode 全新 Windows 環境安裝指南

> 適用情境：拿到一台全新的 Windows 筆電，已裝好 VSCode，要從零建立開發環境。
> 涵蓋工具：Git / Node.js(npm) / Python / C# / C / C++ / MySQL / HTML·CSS·JS。
> 全程以 **winget**（Windows 內建套件管理員）為主，它會自動幫你設定 PATH，比手動下載安裝檔少踩雷。

---

## 目錄

1. [前置準備](#0-前置準備)
2. [Git（GitHub）](#1-gitgithub)
3. [Node.js / npm](#2-nodejs--npm)
4. [Python](#3-python)
5. [C#（.NET SDK）](#4-c-net-sdk)
6. [C / C++](#5-c--c)
7. [MySQL（純命令列，不裝 GUI）](#6-mysql純命令列不裝-gui)
8. [HTML / CSS / JavaScript](#7-html--css--javascript)
9. [Git 日常使用速查](#8-git-日常使用速查)
10. [建議安裝順序與擴充套件總表](#9-建議安裝順序與擴充套件總表)

---

## 0. 前置準備

**開啟終端機**：在 VSCode 裡按 `Ctrl + ~`（或選單 Terminal → New Terminal）。

**確認 winget 可用：**

```powershell
winget --version
```

- 有版本號 → 可用。
- 找不到指令 → 到 Microsoft Store 搜尋安裝「**App Installer**」，裝好就有 winget。

> ⚠️ 通則：**每裝完一項，把終端機關掉重開（或重開 VSCode），PATH 才會生效。**
> 擴充套件（Extensions）建議等對應語言環境裝好、VSCode 重開後再裝，才能正確偵測到編譯器/直譯器。

---

## 1. Git（GitHub）

```powershell
winget install --id Git.Git -e
```

裝完重開終端機，設定身分（換成你的名字與 GitHub 註冊信箱）：

```powershell
git config --global user.name "你的名字"
git config --global user.email "你的信箱@example.com"
```

**GitHub 驗證**：Git for Windows 內建 Git Credential Manager。第一次 clone/push 私人 repo 時會自動跳瀏覽器讓你登入授權，登入一次後就會記住，不用每次輸入密碼。

**VSCode 擴充套件**：
- `GitHub Pull Requests`（官方，方便看/開 PR）
- `GitLens`（選裝，強化 Git 歷史檢視）

VSCode 內建 Git 圖形介面（左側原始檔控制圖示），裝好 Git 就能用。

---

## 2. Node.js / npm

> **只寫純 HTML/CSS + 瀏覽器裡的 JS 其實用不到 Node.js。** 用瀏覽器打開 `.html` 就能跑 JS。
> Node.js 是讓 JS 能在瀏覽器以外執行的環境；npm 是它附帶的套件管理員（類似 Python 的 pip）。
> **會用到的時機**：用前端框架（React/Vue/Angular）、用開發工具（Vite/webpack/ESLint/Sass）、寫後端、跑別人的專案（`npm install`）。
> 短期用不到可以先跳過，裝著放也不會怎樣。

```powershell
winget install --id OpenJS.NodeJS.LTS -e
```

驗證：

```powershell
node --version
npm --version
```

### ⚠️ 常見錯誤：npm 在 PowerShell 被擋（執行原則）

若出現 `因為這個系統上已停用指令碼執行，所以無法載入 ... npm.ps1`，這是 **PowerShell 執行原則（Execution Policy）** 預設禁止跑 `.ps1` 指令碼所致。三種解法擇一：

**解法 A（一勞永逸，推薦）** — 放寬到安全等級：
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```
- `CurrentUser`：只改你這個帳號、不需管理員權限。
- `RemoteSigned`：允許本機自己的指令碼，網路下載的需簽章。是微軟對開發者的建議等級。
- 只需做這一次，之後所有用到 PowerShell 指令碼的工具都不再被擋。改完重開終端機。

**解法 B** — 改用 cmd（命令提示字元），完全不用改設定：`npm` 在 cmd 會抓不受限制的 `npm.cmd`。
（VSCode 終端機右上角下拉箭頭 → Select Default Profile → Command Prompt。）

**解法 C** — 在 PowerShell 裡改打 `npm.cmd`（臨時用，較麻煩）。

**VSCode 擴充套件**：
- `Live Server`（Ritwick Dey）— HTML 即時預覽（右下角「Go Live」）
- `Prettier - Code formatter` — 自動排版

---

## 3. Python

```powershell
winget install --id Python.Python.3.13 -e
```

> 版本會更新，可到 python.org 查當前最新穩定版替換末尾數字。若用官網安裝檔，**務必勾選「Add python.exe to PATH」**（winget 版會自動處理）。

驗證：

```powershell
python --version
pip --version
```

**VSCode 擴充套件**：`Python`（Microsoft 官方，會一併裝 Pylance）。

> 小建議：每個專案用虛擬環境隔離套件 —— 在專案資料夾跑 `python -m venv venv` 再啟用。

---

## 4. C#（.NET SDK）

```powershell
winget install --id Microsoft.DotNet.SDK.8 -e
```

> `.8` = .NET 8（LTS 穩定推薦）。可到 dotnet.microsoft.com/download 看當前推薦版本。

驗證：

```powershell
dotnet --version
```

**VSCode 擴充套件**：`C# Dev Kit`（Microsoft 官方，會自動附帶基礎 C# 擴充套件）。

建立測試專案：

```powershell
dotnet new console -o HelloCS
cd HelloCS
dotnet run
```

---

## 5. C / C++

在 Windows 上用 **MSYS2 + MinGW-w64（GCC/G++/GDB）**。

**5-1. 裝 MSYS2：**
```powershell
winget install --id MSYS2.MSYS2 -e
```

**5-2. 裝編譯工具鏈**：從開始選單開「**MSYS2 MSYS**」視窗，執行（問要裝什麼就按 Enter 全裝）：
```bash
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
```

**5-3. 加入 Windows PATH**：
1. 開始選單搜尋「編輯系統環境變數」→「環境變數」
2. 系統變數的 `Path` → 編輯 → 新增：`C:\msys64\ucrt64\bin`
3. 確定後重開 VSCode / 終端機

驗證：
```powershell
gcc --version
g++ --version
gdb --version
```

**VSCode 擴充套件**：`C/C++`（Microsoft，ID：ms-vscode.cpptools）。

> ⚠️ 這項步驟最多、PATH 最容易漏。若 `gcc` 抓不到，多半是 PATH 沒設好或 VSCode 沒重開。

---

## 6. MySQL（純命令列，不裝 GUI）

> **重要觀念**：VSCode 的 Database Client 插件只是「客戶端」，**不含資料庫本體**。
> 你一定要另外裝 **MySQL Server（伺服器本體，背景服務、無畫面）**，插件才連得到。
> 「不想用 GUI」= 不裝 MySQL Workbench，用插件取代它即可；但 Server 該裝還是得裝。

### 6-1. 用 winget 安裝伺服器（不含 Workbench）

```powershell
winget install --id Oracle.MySQL -e
```

### 6-2. 檢查安裝結果（winget 版常常「檔案裝好但沒建服務」）

```powershell
Get-Service -Name "*mysql*"     # 沒輸出 = 沒有服務（需手動註冊，見下）
winget list mysql               # 確認 winget 有記錄安裝成功與版本
Get-ChildItem -Path "C:\Program Files\MySQL" -Recurse -Filter "mysqld.exe" -ErrorAction SilentlyContinue | Select-Object FullName
```
`mysqld.exe` 是伺服器本體執行檔；有找到路徑代表檔案在，只是還沒初始化 / 沒註冊成服務。

### 6-3. 手動初始化並註冊服務

> ⚠️ **整段要用「系統管理員身分」的 PowerShell**（否則註冊服務會失敗）。
> 開法：Win 鍵 → 打「PowerShell」→ 右鍵「以系統管理員身分執行」→「是」。**請在 VSCode 外面做。**
> 以下路徑以 `MySQL Server 8.4` 為例，請依你實際版本調整。

先切到 bin 資料夾：
```powershell
cd "C:\Program Files\MySQL\MySQL Server 8.4\bin"
```

**(1) 建立設定檔 my.ini：**
```powershell
@"
[mysqld]
basedir=C:/Program Files/MySQL/MySQL Server 8.4
datadir=C:/Program Files/MySQL/MySQL Server 8.4/data
port=3306
"@ | Out-File -FilePath "C:\Program Files\MySQL\MySQL Server 8.4\my.ini" -Encoding ASCII
```

**(2) 初始化資料目錄（會產生臨時 root 密碼）：**
```powershell
.\mysqld --defaults-file="C:\Program Files\MySQL\MySQL Server 8.4\my.ini" --initialize --console
```
畫面會出現一行 `A temporary password is generated for root@localhost: 一串亂碼`，**務必記下那串臨時密碼**（等下第一次登入用）。

**(3) 註冊成 Windows 服務並啟動：**
```powershell
.\mysqld --install MySQL84 --defaults-file="C:\Program Files\MySQL\MySQL Server 8.4\my.ini"
net start MySQL84
```
看到 `Service successfully installed.` 與 `MySQL84 服務已經啟動成功` 即可。

### 6-4. 用臨時密碼登入、改成自己的密碼

```powershell
.\mysql -u root -p
```
出現 `Enter password:` 時貼上臨時密碼（**輸入時畫面不顯示任何字元是正常的**），按 Enter，看到 `mysql>` 即登入成功。

在 `mysql>` 提示字元下（結尾分號 `;` 不可省）：
```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '你的新密碼';
FLUSH PRIVILEGES;
EXIT;
```
> MySQL 8.4 密碼原則：至少 8 碼、建議含大小寫+數字+符號（如 `MyPass123!`）。**這組密碼請記牢。**

驗證新密碼：
```powershell
.\mysql -u root -p
```
```sql
SELECT VERSION();   -- 跑出 8.4.x 版本號即成功
EXIT;
```

### 6-5. 在 VSCode Database Client 插件建立連線

1. 點左側 **資料庫圖示** 打開面板 → 按「**Create Connection**」或 `+`。
2. 資料庫類型選 **MySQL**，填入：
   | 欄位 | 值 |
   |---|---|
   | Host | `127.0.0.1` |
   | Port | `3306` |
   | Username | `root` |
   | Password | 你設定的新密碼 |
   （Database 可留空 = 看得到所有資料庫；勾「Save Password」免每次重打。）
3. 按 **Connect**。左側展開出現 `information_schema`、`mysql`、`sys`、`performance_schema` 即連上。
4. 右鍵連線 → New Query → 輸入 `SELECT VERSION();` → 按 ▶ 或 `Ctrl+Enter`，出版本號即整條路打通。

> 💡 MySQL 註冊成服務後，**開機會自動啟動**，關機由 Windows 自動安全停止，平常完全不用手動管它。插件的連線關掉 VSCode 或關機會自動斷，不必手動中斷。

---

## 7. HTML / CSS / JavaScript

本身不需編譯器，瀏覽器就能跑。需要 JS 執行環境/套件/工具時才裝 Node.js（見第 2 節）。

**VSCode 擴充套件**：
- `Live Server` — HTML 即時預覽
- `Prettier - Code formatter` — 自動排版
- （HTML/CSS 自動補全 VSCode 內建 Emmet 已支援，免另裝。）

---

## 8. Git 日常使用速查

### 8-1. Clone repo 到本機

**公開 repo**（不需登入）：
```powershell
cd C:\要存放的資料夾
git clone https://github.com/使用者/repo.git
```

**私人 repo**：指令一樣。第一次存取時 Git Credential Manager 會自動跳瀏覽器要你登入 GitHub 授權，授權一次後往後都免登入。
- ⚠️ 若沒跳瀏覽器、反而要你輸入 Username/Password → **不要輸入 GitHub 密碼**（現已不支援，必失敗），代表 Credential Manager 沒觸發，需另外排查。
- `Repository not found` / `403` → 網址打錯，或登入帳號對該 repo 無權限。

Clone 後可驗證：
```powershell
cd repo名稱
git status          # On branch main, working tree clean
git log --oneline   # 列出 commit 歷史
```

### 8-2. 把改動推上 GitHub

心智模型：**改檔案 → `add`(選要提交哪些) → `commit`(打包成版本) → `push`(推上 GitHub)**。add/commit 在本機，push 才上傳。

**共通步驟（先把改動 commit）：**
```powershell
git status                       # 看改了哪些檔案
git add .                        # 把所有改動加入暫存區（或 git add 檔名）
git commit -m "簡短描述這次改了什麼"
```

**方式 A：直接推上 main**（自己的專案、想快）
```powershell
git push
# 若提示需設定上游：git push -u origin main（之後只要 git push）
```

**方式 B：開 Pull Request**（想審查後再合併 / 多人協作）

> 建議「開分支」在 commit **之前**做。若已 commit 到 main 才想改用 PR，需另外補救（把 commit 移到新分支）。

```powershell
git checkout -b 分支名        # 建立並切到新分支（例：fix-typo）
git add .
git commit -m "說明"
git push -u origin 分支名
```
推完終端機會印出建立 PR 的網址；或去 GitHub repo 頁面點黃色橫幅的「**Compare & pull request**」→ 填標題說明 → 「**Create pull request**」→ 之後按「Merge pull request」合併進 main。

| | 直接推 main | 開 PR |
|---|---|---|
| 適合時機 | 自己專案、小改動、想快 | 想審查後合併、多人協作 |
| 分支 | 直接在 main | 另開新分支 |
| 上傳指令 | `git push` | `git push -u origin 分支名` → 去 GitHub 開 PR |

---

## 9. 建議安裝順序與擴充套件總表

**安裝順序**（前面幾個一行指令很快，C/C++ 與 MySQL 步驟多留到有精神時做）：

```
Git → Node.js → Python → .NET SDK → C/C++ 工具鏈 → MySQL
```

**擴充套件總表**（對應環境裝好、VSCode 重開後再裝）：

| 用途 | 擴充套件 |
|---|---|
| Git / GitHub | GitHub Pull Requests、GitLens（選） |
| Python | Python（含 Pylance） |
| C# | C# Dev Kit |
| C / C++ | C/C++ (ms-vscode.cpptools) |
| 前端 | Live Server、Prettier |
| MySQL | Database Client（或 SQLTools + MySQL 驅動） |

**收尾檢查清單：**

- [ ] `git --version` / `git config --global user.name` 正常
- [ ] `node --version` / `npm --version` 正常（必要時已處理執行原則）
- [ ] `python --version` / `pip --version` 正常
- [ ] `dotnet --version` 正常
- [ ] `gcc --version` / `g++ --version` / `gdb --version` 正常
- [ ] `Get-Service -Name "*mysql*"` 顯示 Running；插件能連線並 `SELECT VERSION();` 出版本號
