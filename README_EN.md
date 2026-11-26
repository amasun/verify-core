# Unpacked Verify

![Stars](https://img.shields.io/github/stars/amasun/unpacked-verify?style=social)
![Forks](https://img.shields.io/github/forks/amasun/unpacked-verify?style=social)
![Issues](https://img.shields.io/github/issues/amasun/unpacked-verify)
![License](https://img.shields.io/github/license/amasun/unpacked-verify)

> 🔓 **Unpacked Verify**: Transparent, auditable, self-hosted SheerID automated verification Telegram bot — stripped of black-box wrappers.

[简体中文](README.md) | [繁體中文](README_TW.md) | English

---

## 📋 Overview

**Unpacked Verify** is a self-hosted Python Telegram bot that unpacks and exposes the entire SheerID student/teacher identity verification workflow. Instead of relying on opaque black-box bots or closed wrappers, every stage—identity profile generation, verification document rendering (PNG/PDF), SheerID API submission, concurrency control, and user/points management—is open, inspectable, and customizable.

Deploy it on your own server or local machine to retain full control over configuration, data, and verification logic.

### 🎯 Supported Services

| Command | Service | Type | Status |
|---------|---------|------|--------|
| `/verify` | Gemini One Pro | Teacher | ✅ Complete |
| `/verify2` | ChatGPT Teacher K12 | Teacher | ✅ Complete |
| `/verify3` | Spotify Student | Student | ✅ Complete |
| `/verify4` | Bolt.new Teacher | Teacher | ✅ Complete |
| `/verify5` | YouTube Premium Student | Student | ⚠️ In Progress |

> **⚠️ Before Use**: The `programId` in each module's `config.py` may change periodically. If verification keeps failing, inspect and update the corresponding `config.py`. See the Configuration section below.

### ✨ Key Features

- 🔓 **Transparent Pipeline**: Unpacked end-to-end verification flow with clear, inspectable generation and submission logic
- 🚀 **One-Click Automation**: Submit a URL containing `verificationId` to automate profile generation, document creation, and submission
- 🎨 **Local Document Rendering**: Generates student/teacher ID PNG and PDF documents automatically
- 💰 **Built-in Points System**: Daily check-ins, referral invites, redemption keys, and admin balance controls
- 🔐 **Self-Hosted & Private**: MySQL persistence with `.env`-based configuration
- ⚡ **Concurrency Control**: Manages concurrent verification tasks to keep execution stable
- 👥 **Admin Tooling**: User blocking/unblocking, blacklist inspection, key generation, and broadcast messaging

---

## 🛠️ Tech Stack

- **Language**: Python 3.11+
- **Bot Framework**: python-telegram-bot 20.0+
- **Database**: MySQL 5.7+
- **Browser Automation**: Playwright
- **HTTP Client**: httpx
- **Image & Document Processing**: Pillow, reportlab, xhtml2pdf
- **Environment Management**: python-dotenv

---

## 🚀 Quick Start

### 1. Clone Repository

```bash
git clone https://github.com/amasun/unpacked-verify.git
cd unpacked-verify
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
playwright install chromium
```

### 3. Configure Environment Variables

Copy `env.example` to `.env` and fill in your settings:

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

### 4. Start Bot

```bash
python bot.py
```

---

## 🐳 Docker Deployment

```bash
cp env.example .env
nano .env
docker-compose up -d
docker-compose logs -f
```

Manual build:

```bash
docker build -t unpacked-verify .
docker run -d --name unpacked-verify --env-file .env -v $(pwd)/logs:/app/logs unpacked-verify
```

---

## 📖 Usage

### User Commands

```
/start              # Start (register)
/about              # Learn about bot features
/balance            # Check points balance
/qd                 # Daily check-in (+1 point)
/invite             # Generate invitation link (+2 points/person)
/use <code>         # Redeem points with key
/verify <link>      # Gemini One Pro verification
/verify2 <link>     # ChatGPT Teacher K12 verification
/verify3 <link>     # Spotify Student verification
/verify4 <link>     # Bolt.new Teacher verification
/verify5 <link>     # YouTube Premium Student verification
/help               # View help
```

### Admin Commands

```
/addbalance <user_id> <points>               # Add user points
/block <user_id>                             # Block user
/white <user_id>                             # Unblock user
/blacklist                                   # View blacklist
/genkey <code> <points> [times] [days]       # Generate redemption key
/listkeys                                    # View redemption keys
/broadcast <text>                            # Broadcast notification
```

### Verification Process

1. Visit the target service's verification page and start the SheerID verification flow
2. Copy the full URL containing `verificationId` from the browser address bar
3. Send to the bot: `/verify3 https://services.sheerid.com/verify/xxx/?verificationId=yyy`
4. Wait for automatic processing — review usually completes within minutes

---

## 📁 Project Structure

```
unpacked-verify/
├── bot.py                  # Main bot entrypoint
├── config.py               # Global configuration
├── database_mysql.py       # MySQL database management
├── env.example             # Environment variables template
├── requirements.txt        # Python dependencies
├── Dockerfile              # Docker configuration
├── docker-compose.yml      # Docker Compose configuration
├── DEPLOY.md               # Chinese deployment guide
├── DEPLOY_EN.md            # English deployment guide
├── handlers/               # Command handlers
│   ├── user_commands.py
│   ├── admin_commands.py
│   └── verify_commands.py
├── one/                    # Gemini One Pro module
├── k12/                    # ChatGPT K12 module
├── spotify/                # Spotify Student module
├── youtube/                # YouTube Premium module
├── Boltnew/                # Bolt.new module
├── military/               # ChatGPT Military verification docs
├── oaiteam/                # OpenAI Team invite helper
└── utils/                  # Utility helpers
    ├── messages.py
    ├── concurrency.py
    └── checks.py
```

---

## ⚙️ Configuration

### Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `BOT_TOKEN` | ✅ | Telegram Bot Token |
| `ADMIN_USER_ID` | ✅ | Admin Telegram ID |
| `MYSQL_HOST` | ✅ | MySQL host address |
| `MYSQL_USER` | ✅ | MySQL username |
| `MYSQL_PASSWORD` | ✅ | MySQL password |
| `MYSQL_DATABASE` | ✅ | Database name |
| `CHANNEL_USERNAME` | ❌ | Channel username |
| `CHANNEL_URL` | ❌ | Channel link |
| `MYSQL_PORT` | ❌ | MySQL port (default: 3306) |

### Updating programId

If verification keeps failing, the `programId` is likely outdated. To update:

1. Open the service's verification page and open DevTools (F12) → Network tab
2. Start verification and locate the `https://services.sheerid.com/rest/v2/verification/` request
3. Extract `programId` and update the corresponding module's `config.py`

Files to update: `one/config.py` | `k12/config.py` | `spotify/config.py` | `youtube/config.py` | `Boltnew/config.py`

### Points Configuration (config.py)

```python
VERIFY_COST = 1        # Points cost per verification
CHECKIN_REWARD = 1     # Daily check-in reward
INVITE_REWARD = 2      # Invitation reward
REGISTER_REWARD = 1    # Registration reward
```

---

## 🐛 Issues & Secondary Development

- Report bugs or suggestions via [GitHub Issues](https://github.com/amasun/unpacked-verify/issues)
- Forks and customizations are welcome under the MIT License; please retain upstream repository links and author attribution

---

## 🙏 Attribution & Acknowledgments

- Forked from [PastKing/tgbot-verify](https://github.com/PastKing/tgbot-verify) by PastKing
- Thanks to [@auto_sheerid_bot](https://t.me/auto_sheerid_bot) (GGBond) for the earlier codebase foundation
- Thanks to all contributors to the upstream project

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).
