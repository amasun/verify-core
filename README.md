# Unpacked Verify（脱壳后的认证）

![Stars](https://img.shields.io/github/stars/amasun/unpacked-verify?style=social)
![Forks](https://img.shields.io/github/forks/amasun/unpacked-verify?style=social)
![Issues](https://img.shields.io/github/issues/amasun/unpacked-verify)
![License](https://img.shields.io/github/license/amasun/unpacked-verify)

> 🔓 **脱壳后的认证**：剥离黑盒封装，透明、可审计、可自托管的多平台 SheerID 自动化身份认证 Telegram Bot

[English](README_EN.md) | [繁體中文](README_TW.md) | 简体中文

---

## 📋 项目简介

**Unpacked Verify（脱壳后的认证）** 是一个基于 Python 的自托管 Telegram 机器人项目，旨在将原本封装在黑盒 Bot 或商业服务背后的 SheerID 学生/教师身份认证流程彻底“脱壳”——让身份信息构造、证明文档（PNG/PDF）生成、SheerID 接口提交、并发控制以及积分与用户管理等每一个环节都完全透明、可审查、可二次定制。

你可以直接将其部署在自己的服务器或本地环境中，独立掌控数据、配置与认证逻辑，无需依赖第三方黑盒服务。

### 🎯 支持的认证服务

| 命令 | 服务 | 类型 | 状态 |
|------|------|------|------|
| `/verify` | Gemini One Pro | 教师认证 | ✅ 完整 |
| `/verify2` | ChatGPT Teacher K12 | 教师认证 | ✅ 完整 |
| `/verify3` | Spotify Student | 学生认证 | ✅ 完整 |
| `/verify4` | Bolt.new Teacher | 教师认证 | ✅ 完整 |
| `/verify5` | YouTube Premium Student | 学生认证 | ⚠️ 开发中 |

> **⚠️ 使用前必读**：各平台的 `programId` 可能会定期变更。若认证持续失败，请检查并更新对应模块下的 `config.py` 配置，具体步骤见下方「配置说明」章节。

### ✨ 核心特性

- 🔓 **流程全透明**：脱壳后的完整认证链路，信息生成、文档渲染与接口请求逻辑一目了然
- 🚀 **一键自动化**：发送包含 `verificationId` 的认证链接即可自动完成信息构造、文档生成与提交
- 🎨 **本地文档生成**：自动绘制并输出用于审核的学生证/教师证 PNG 及 PDF 文档
- 💰 **内置积分体系**：支持每日签到、邀请返利、卡密兑换及管理员手动调账
- 🔐 **数据自主可控**：基于 MySQL 持久化存储，敏感凭证全部通过 `.env` 环境变量管理
- ⚡ **并发与风控管理**：内置并发控制机制，避免高并发请求导致的异常与阻塞
- 👥 **完整后台管理**：支持用户封禁/解封、黑名单查询、卡密批量生成与全员广播

---

## 🛠️ 技术栈

- **语言**：Python 3.11+
- **Bot 框架**：python-telegram-bot 20.0+
- **数据库**：MySQL 5.7+
- **浏览器自动化**：Playwright
- **HTTP 客户端**：httpx
- **图像与文档处理**：Pillow, reportlab, xhtml2pdf
- **环境管理**：python-dotenv

---

## 🚀 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/amasun/unpacked-verify.git
cd unpacked-verify
```

### 2. 安装依赖

```bash
pip install -r requirements.txt
playwright install chromium
```

### 3. 配置环境变量

复制 `env.example` 为 `.env` 并填写配置：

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

### 4. 启动机器人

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

手动构建：

```bash
docker build -t unpacked-verify .
docker run -d --name unpacked-verify --env-file .env -v $(pwd)/logs:/app/logs unpacked-verify
```

---

## 📖 使用说明

### 用户命令

```
/start              # 开始使用（注册）
/about              # 了解机器人功能
/balance            # 查看积分余额
/qd                 # 每日签到（+1 积分）
/invite             # 生成邀请链接（+2 积分/人）
/use <卡密>         # 使用卡密兑换积分
/verify <链接>      # Gemini One Pro 认证
/verify2 <链接>     # ChatGPT Teacher K12 认证
/verify3 <链接>     # Spotify Student 认证
/verify4 <链接>     # Bolt.new Teacher 认证
/verify5 <链接>     # YouTube Premium Student 认证
/help               # 查看帮助信息
```

### 管理员命令

```
/addbalance <用户ID> <积分>               # 增加用户积分
/block <用户ID>                           # 拉黑用户
/white <用户ID>                           # 取消拉黑
/blacklist                                # 查看黑名单
/genkey <卡密> <积分> [次数] [天数]       # 生成卡密
/listkeys                                 # 查看卡密列表
/broadcast <文本>                         # 群发通知
```

### 使用流程

1. 访问对应服务的认证页面，启动 SheerID 认证流程
2. 复制浏览器地址栏中包含 `verificationId` 的完整 URL
3. 发送给机器人：`/verify3 https://services.sheerid.com/verify/xxx/?verificationId=yyy`
4. 等待机器人自动处理，审核通常在几分钟内完成

---

## 📁 项目结构

```
unpacked-verify/
├── bot.py                  # 机器人主程序
├── config.py               # 全局配置
├── database_mysql.py       # MySQL 数据库管理
├── env.example             # 环境变量模板
├── requirements.txt        # Python 依赖
├── Dockerfile              # Docker 配置
├── docker-compose.yml      # Docker Compose 配置
├── DEPLOY.md               # 中文部署指南
├── DEPLOY_EN.md            # 英文部署指南
├── handlers/               # 命令处理器
│   ├── user_commands.py
│   ├── admin_commands.py
│   └── verify_commands.py
├── one/                    # Gemini One Pro 模块
├── k12/                    # ChatGPT K12 模块
├── spotify/                # Spotify Student 模块
├── youtube/                # YouTube Premium 模块
├── Boltnew/                # Bolt.new 模块
├── military/               # ChatGPT 军人认证文档
├── oaiteam/                # OpenAI Team 邀请辅助
└── utils/                  # 工具函数
    ├── messages.py
    ├── concurrency.py
    └── checks.py
```

---

## ⚙️ 配置说明

### 环境变量

| 变量名 | 必填 | 说明 |
|--------|------|------|
| `BOT_TOKEN` | ✅ | Telegram Bot Token |
| `ADMIN_USER_ID` | ✅ | 管理员 Telegram ID |
| `MYSQL_HOST` | ✅ | MySQL 主机地址 |
| `MYSQL_USER` | ✅ | MySQL 用户名 |
| `MYSQL_PASSWORD` | ✅ | MySQL 密码 |
| `MYSQL_DATABASE` | ✅ | 数据库名称 |
| `CHANNEL_USERNAME` | ❌ | 频道用户名 |
| `CHANNEL_URL` | ❌ | 频道链接 |
| `MYSQL_PORT` | ❌ | MySQL 端口（默认 3306） |

### 更新 programId

如果认证持续失败，通常是 `programId` 已过期。更新步骤：

1. 访问对应服务认证页面，打开浏览器开发者工具（F12）→ 网络（Network）标签
2. 开始认证流程，查找 `https://services.sheerid.com/rest/v2/verification/` 请求
3. 从请求中提取 `programId`，更新对应模块的 `config.py` 文件

需要更新的文件：`one/config.py` | `k12/config.py` | `spotify/config.py` | `youtube/config.py` | `Boltnew/config.py`

### 积分配置（config.py）

```python
VERIFY_COST = 1        # 验证消耗积分
CHECKIN_REWARD = 1     # 签到奖励
INVITE_REWARD = 2      # 邀请奖励
REGISTER_REWARD = 1    # 注册奖励
```

---

## 🐛 问题反馈与二次开发

- 问题反馈与建议请提交至：[GitHub Issues](https://github.com/amasun/unpacked-verify/issues)
- 欢迎基于本项目进行学习研究与二次开发，请遵守 MIT 开源协议并保留上游作者与仓库署名

---

## 🙏 致谢与来源

- 本项目派生自 [PastKing/tgbot-verify](https://github.com/PastKing/tgbot-verify)（作者：PastKing）
- 感谢 [@auto_sheerid_bot](https://t.me/auto_sheerid_bot) GGBond 提供的早期代码基础
- 感谢所有为上游项目做出贡献的开发者

---

## 📜 开源协议

本项目沿用 [MIT License](LICENSE) 开源协议。
