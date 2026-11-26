# Unpacked Verify（脫殼後的認證）

![Stars](https://img.shields.io/github/stars/amasun/unpacked-verify?style=social)
![Forks](https://img.shields.io/github/forks/amasun/unpacked-verify?style=social)
![Issues](https://img.shields.io/github/issues/amasun/unpacked-verify)
![License](https://img.shields.io/github/license/amasun/unpacked-verify)

> 🔓 **脫殼後的認證**：剝離黑盒封裝，透明、可審計、可自託管的多平台 SheerID 自動化身分認證 Telegram Bot

[English](README_EN.md) | [简体中文](README.md) | 繁體中文

---

## 📋 專案簡介

**Unpacked Verify（脫殼後的認證）** 是一個基於 Python 的自託管 Telegram 機器人專案，旨在將原本封裝在黑盒 Bot 或商業服務背後的 SheerID 學生/教師身分認證流程徹底「脫殼」——讓身分資訊建構、證明文件（PNG/PDF）產生、SheerID 介面提交、並行控制以及積分與使用者管理等每一個環節都完全透明、可審查、可二次客製化。

你可以直接將其部署在自己的伺服器或本機環境中，獨立掌控資料、設定與認證邏輯，無須依賴第三方黑盒服務。

### 🎯 支援的認證服務

| 指令 | 服務 | 類型 | 狀態 |
|------|------|------|------|
| `/verify` | Gemini One Pro | 教師認證 | ✅ 完整 |
| `/verify2` | ChatGPT Teacher K12 | 教師認證 | ✅ 完整 |
| `/verify3` | Spotify Student | 學生認證 | ✅ 完整 |
| `/verify4` | Bolt.new Teacher | 教師認證 | ✅ 完整 |
| `/verify5` | YouTube Premium Student | 學生認證 | ⚠️ 開發中 |

> **⚠️ 使用前必讀**：各平台的 `programId` 可能會定期變更。若認證持續失敗，請檢查並更新對應模組下的 `config.py` 設定，具體步驟見下方「設定說明」章節。

### ✨ 核心特性

- 🔓 **流程全透明**：脫殼後的完整認證鏈路，資訊產生、文件渲染與介面請求邏輯一目了然
- 🚀 **一鍵自動化**：傳送包含 `verificationId` 的認證連結即可自動完成資訊建構、文件產生與提交
- 🎨 **本機文件產生**：自動繪製並輸出用於審核的學生證/教師證 PNG 及 PDF 文件
- 💰 **內建積分體系**：支援每日簽到、邀請回饋、卡密兌換及管理員手動調帳
- 🔐 **資料自主可控**：基於 MySQL 持久化儲存，敏感憑證全部透過 `.env` 環境變數管理
- ⚡ **並行與風控管理**：內建並行控制機制，避免高並行請求導致的異常與阻塞
- 👥 **完整後台管理**：支援使用者封鎖/解封、黑名單查詢、卡密批次產生與全員廣播

---

## 🛠️ 技術堆疊

- **語言**：Python 3.11+
- **Bot 框架**：python-telegram-bot 20.0+
- **資料庫**：MySQL 5.7+
- **瀏覽器自動化**：Playwright
- **HTTP 客戶端**：httpx
- **圖像與文件處理**：Pillow, reportlab, xhtml2pdf
- **環境管理**：python-dotenv

---

## 🚀 快速開始

### 1. 複製專案

```bash
git clone https://github.com/amasun/unpacked-verify.git
cd unpacked-verify
```

### 2. 安裝依賴

```bash
pip install -r requirements.txt
playwright install chromium
```

### 3. 設定環境變數

複製 `env.example` 為 `.env` 並填寫設定：

```env
BOT_TOKEN=your_bot_token_here
CHANNEL_USERNAME=your_channel
CHANNEL_URL=https://t.me/your_channel
ADMIN_USER_ID=your_admin_id

MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DATABASE=tgbot_verify
```

### 4. 啟動機器人

```bash
python bot.py
```

---

## 🐳 Docker 部署

```bash
cp env.example .env
nano .env
docker-compose up -d
docker-compose logs -f
```

手動建置：

```bash
docker build -t unpacked-verify .
docker run -d --name unpacked-verify --env-file .env -v $(pwd)/logs:/app/logs unpacked-verify
```

---

## 📖 使用說明

### 使用者指令

```
/start              # 開始使用（註冊）
/about              # 瞭解機器人功能
/balance            # 查看積分餘額
/qd                 # 每日簽到（+1 積分）
/invite             # 產生邀請連結（+2 積分/人）
/use <卡密>         # 使用卡密兌換積分
/verify <連結>      # Gemini One Pro 認證
/verify2 <連結>     # ChatGPT Teacher K12 認證
/verify3 <連結>     # Spotify Student 認證
/verify4 <連結>     # Bolt.new Teacher 認證
/verify5 <連結>     # YouTube Premium Student 認證
/help               # 查看幫助資訊
```

### 管理員指令

```
/addbalance <使用者ID> <積分>               # 增加使用者積分
/block <使用者ID>                           # 封鎖使用者
/white <使用者ID>                           # 取消封鎖
/blacklist                                  # 查看黑名單
/genkey <卡密> <積分> [次數] [天數]         # 產生卡密
/listkeys                                   # 查看卡密列表
/broadcast <文字>                           # 群發通知
```

### 使用流程

1. 造訪對應服務的認證頁面，啟動 SheerID 認證流程
2. 複製瀏覽器網址列中包含 `verificationId` 的完整 URL
3. 傳送給機器人：`/verify3 https://services.sheerid.com/verify/xxx/?verificationId=yyy`
4. 等待機器人自動處理，審核通常在幾分鐘內完成

---

## 📁 專案結構

```
unpacked-verify/
├── bot.py                  # 機器人主程式
├── config.py               # 全域設定
├── database_mysql.py       # MySQL 資料庫管理
├── env.example             # 環境變數範本
├── requirements.txt        # Python 依賴
├── Dockerfile              # Docker 設定
├── docker-compose.yml      # Docker Compose 設定
├── DEPLOY.md               # 簡體中文部署指南
├── DEPLOY_EN.md            # 英文部署指南
├── handlers/               # 指令處理器
│   ├── user_commands.py
│   ├── admin_commands.py
│   └── verify_commands.py
├── one/                    # Gemini One Pro 模組
├── k12/                    # ChatGPT K12 模組
├── spotify/                # Spotify Student 模組
├── youtube/                # YouTube Premium 模組
├── Boltnew/                # Bolt.new 模組
├── military/               # ChatGPT 軍人認證文件
├── oaiteam/                # OpenAI Team 邀請輔助
└── utils/                  # 工具函式
    ├── messages.py
    ├── concurrency.py
    └── checks.py
```

---

## ⚙️ 設定說明

### 環境變數

| 變數名稱 | 必填 | 說明 |
|----------|------|------|
| `BOT_TOKEN` | ✅ | Telegram Bot Token |
| `ADMIN_USER_ID` | ✅ | 管理員 Telegram ID |
| `MYSQL_HOST` | ✅ | MySQL 主機位址 |
| `MYSQL_USER` | ✅ | MySQL 使用者名稱 |
| `MYSQL_PASSWORD` | ✅ | MySQL 密碼 |
| `MYSQL_DATABASE` | ✅ | 資料庫名稱 |
| `CHANNEL_USERNAME` | ❌ | 頻道使用者名稱 |
| `CHANNEL_URL` | ❌ | 頻道連結 |
| `MYSQL_PORT` | ❌ | MySQL 連接埠（預設 3306） |

### 更新 programId

如果認證持續失敗，通常是 `programId` 已過期。更新步驟：

1. 造訪對應服務認證頁面，開啟瀏覽器開發者工具（F12）→ 網路（Network）標籤
2. 開始認證流程，尋找 `https://services.sheerid.com/rest/v2/verification/` 請求
3. 從請求中擷取 `programId`，更新對應模組的 `config.py` 檔案

需要更新的檔案：`one/config.py` | `k12/config.py` | `spotify/config.py` | `youtube/config.py` | `Boltnew/config.py`

### 積分設定（config.py）

```python
VERIFY_COST = 1        # 驗證消耗積分
CHECKIN_REWARD = 1     # 簽到獎勵
INVITE_REWARD = 2      # 邀請獎勵
REGISTER_REWARD = 1    # 註冊獎勵
```

---

## 🐛 問題回饋與二次開發

- 問題回饋與建議請提交至：[GitHub Issues](https://github.com/amasun/unpacked-verify/issues)
- 歡迎基於本專案進行學習研究與二次開發，請遵守 MIT 開源協議並保留上游作者與儲存庫署名

---

## 🙏 致謝與來源

- 本專案派生自 [PastKing/tgbot-verify](https://github.com/PastKing/tgbot-verify)（作者：PastKing）
- 感謝 [@auto_sheerid_bot](https://t.me/auto_sheerid_bot) GGBond 提供的早期程式碼基礎
- 感謝所有為上游專案做出貢獻的開發者

---

## 📜 開源協議

本專案沿用 [MIT License](LICENSE) 開源協議。
