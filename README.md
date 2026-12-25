<p align="center">
  <img alt="QUEEN ZARA MD" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=QUEEN%20ZARA%20MD&fontSize=72&fontColor=fff&animation=twinkling&fontAlignY=35&desc=Next-Gen%20WhatsApp%20Automation%20Bot&descAlignY=62&descSize=20" width="100%"/>
</p>

<p align="center">
  <img src="assets/menu.jpg" alt="QUEEN ZARA MD — WhatsApp Bot" width="320" />
</p>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=22&duration=2500&pause=800&color=FF00A6&center=true&vCenter=true&width=720&lines=171%2B+Commands+%F0%9F%9A%80;AI+Assistant+Built+In+%F0%9F%A4%96;Advanced+Group+Management+%F0%9F%9B%A1%EF%B8%8F;2-Player+TicTacToe+%F0%9F%8E%AE;Multi-Device+WhatsApp+Bot+%F0%9F%93%B1" alt="Typing SVG" />

<br>

<p>
  <a href="https://github.com/nagiipdigital/QUEEN-ZARA-MD"><img src="https://img.shields.io/github/stars/nagiipdigital/QUEEN-ZARA-MD?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117&color=FF00A6" alt="Stars" /></a>
  <a href="https://github.com/nagiipdigital/QUEEN-ZARA-MD/network/members"><img src="https://img.shields.io/github/forks/nagiipdigital/QUEEN-ZARA-MD?style=for-the-badge&logo=git&logoColor=white&labelColor=0d1117&color=6f42c1" alt="Forks" /></a>
  <a href="https://github.com/nagiipdigital/QUEEN-ZARA-MD/commits"><img src="https://img.shields.io/github/last-commit/nagiipdigital/QUEEN-ZARA-MD?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117&color=00d4aa" alt="Last Commit" /></a>
  <a href="https://github.com/nagiipdigital/QUEEN-ZARA-MD/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-3b82f6?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=0d1117" alt="License: MIT" /></a>

<p>
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Baileys-7.3.0-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Baileys" />
  <img src="https://img.shields.io/badge/Commands-171%2B-FF00A6?style=for-the-badge&logo=terminal&logoColor=white" alt="Commands" />
  <img src="https://img.shields.io/badge/Status-Online-brightgreen?style=for-the-badge&logo=activity&logoColor=white" alt="Status" />
</p>

<br>

> **👑 QUEEN ZARA MD** — a powerful, modern multi-device WhatsApp bot with 171+ commands, AI assistant, advanced group management, games, downloaders and full owner controls. Built for speed, stability and style.

<br>

<a href="https://wa.me/252639005850"><img src="https://img.shields.io/badge/%F0%9F%93%B1%20WhatsApp%20Owner-25D366?style=for-the-badge&logo=whatsapp&logoColor=white&labelColor=075E54" height="40" alt="WhatsApp Owner" /></a>
<a href="https://nagiip.bid"><img src="https://img.shields.io/badge/%F0%9F%8C%90%20Website%20nagiip.bid-FF00A6?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0d1117" height="40" alt="Website" /></a>
<a href="https://chat.whatsapp.com/Ez9lRClfzPK2DU8T7cwEtB"><img src="https://img.shields.io/badge/%F0%9F%91%A5%20WhatsApp%20Group-6f42c1?style=for-the-badge&logo=whatsapp&logoColor=white&labelColor=0d1117" height="40" alt="WhatsApp Group" /></a>
<a href="https://github.com/nagiipdigital/QUEEN-ZARA-MD"><img src="https://img.shields.io/badge/%F0%9F%90%99%20GitHub%20Repo-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117" height="40" alt="GitHub Repo" /></a>

</div>

---

## 📋 Contents

| | |
|---|---|
| [🔐 Pairing / Session](#-step-1--pairing-code) | [✨ Features](#-features) |
| [🚀 Deploy](#-step-2--deploy) | [🎮 Commands](#-commands) |
| [⚙️ Environment Variables](#%EF%B8%8F-environment-variables) | [🤝 Connect](#-connect-with-the-owner) |

---

<a id="-step-1--pairing-code"></a>
## 🔐 Step 1 — Pairing Code

> ⚡ You need a **pairing code** before deploying. It links the bot to your WhatsApp account — no QR scan needed.

<div align="center">

<a href="https://wa.me/252639005850"><img src="https://img.shields.io/badge/%F0%9F%93%B1%20WhatsApp%20Me%20-%20%2B252639005850-25D366?style=for-the-badge&labelColor=075E54&logoColor=white" height="45" alt="WhatsApp" /></a>

</div>

<br>

```
1. Set PAIRING_NUMBER in .env (your number, digits only, no +)
   Example: PAIRING_NUMBER=252639005850
2. Start the bot:  npm start
3. The console shows your 8-character PAIRING CODE
4. On your phone: WhatsApp → Settings → Linked Devices
   → Link a device → Link with phone number instead
5. Enter the pairing code — the bot goes online ✅
```

> ⚠️ **Never share your `.auth_info/` session folder.** It grants full access to your WhatsApp account. Keep it on your server between restarts.

---

<a id="-step-2--deploy"></a>
## 🚀 Step 2 — Deploy

### 💻 Local / VPS (recommended)

**Requirements:** Node.js 20+ · Git

```bash
# Clone & install
git clone https://github.com/nagiipdigital/QUEEN-ZARA-MD.git
cd QUEEN-ZARA-MD
npm install

# Configure
cp .env.example .env
# → Fill in PAIRING_NUMBER (and OWNER_NUMBER if different)

# Start
npm start
```

**Keep it running 24/7 with PM2:**

```bash
npm install -g pm2
pm2 start index.js --name queen-zara-md
pm2 save && pm2 startup
```

<details>
<summary><a href="https://www.wispbyte.com"><img src="https://img.shields.io/badge/🖥️%20WISPBYTE%20/%20PTERODACTYL-Panel%20Hosting-2ea44f?style=for-the-badge&logo=gnubash&logoColor=white" /></a></summary>

<br>

| Step | Action |
|:----:|--------|
| **1** | Create a server with **Node.js 20, 21 or 22** (never Node 19 — Baileys 7 needs 20+) |
| **2** | Upload the bot files to the server root (`index.js`, `package.json`, `src/`, `data/`) |
| **3** | Startup command: `node index.js` · Install step: `npm install` |
| **4** | Panel → Variables: set `PAIRING_NUMBER`, `PREFIX`, `BOT_MODE` |
| **5** | Start — grab the pairing code from the Console and link your phone ✅ |

</details>

<details>
<summary><a href="https://www.heroku.com/deploy?template=https://github.com/nagiipdigital/QUEEN-ZARA-MD"><img src="https://img.shields.io/badge/🟣%20HEROKU-24/7%20Uptime-430098?style=for-the-badge&logo=heroku&logoColor=white" /></a></summary>

<br>

| Step | Action |
|:----:|--------|
| **1** | Click Deploy to Heroku (no fork needed) |
| **2** | Enter an app name in **lowercase** (e.g. `queen-zara-md`) |
| **3** | Fill in `PAIRING_NUMBER`, `OWNER_NUMBER`, `PREFIX` |
| **4** | Click **Deploy App** — wait ~2 minutes |
| **5** | View logs → confirm `✅ NAGIIP STAR is connected to WhatsApp and online.` |

</details>

---

<a id="%EF%B8%8F-environment-variables"></a>
## ⚙️ Environment Variables

> Set these in your `.env` file, or as Variables/Secrets on your host.

### 🔑 Essential

| Variable | Default | Description |
|----------|:-------:|-------------|
| `PAIRING_NUMBER` | **required** | Your WhatsApp number, digits only with country code, no `+` — e.g. `252639005850` |
| `OWNER_NUMBER` | auto (= pairing number) | Bot owner number; auto-saved from the linked number |
| `BOT_MODE` | `public` | `public` · `private` |
| `PREFIX` | `.` | Command prefix |
| `LOG_LEVEL` | `silent` | Logging level |
| `TIME_ZONE` | `Africa/Mogadishu` | Timezone used in menus & schedules |

### 🔌 Optional

| Variable | Default | Description |
|----------|:-------:|-------------|
| `KNIGHTBOT_API_KEY` | `knight` (demo) | KnightBot API key for downloader commands (`.play`, `.song`, `.tiktok`, `.instagram`…) — free key at [knightbotapi.stream](https://knightbotapi.stream) |
| `TELEGRAM_BOT_TOKEN` | empty | Only needed for `.tgsticker` — get one free from [@BotFather](https://t.me/BotFather) |

Example `.env`:

```env
PAIRING_NUMBER=252639005850
OWNER_NUMBER=252639005850
BOT_MODE=public
PREFIX=.
LOG_LEVEL=silent
TIME_ZONE=Africa/Mogadishu
KNIGHTBOT_API_KEY=knight
```

---

<a id="-features"></a>
## ✨ Features

<div align="center">

| Feature | Description |
|:--------|:------------|
| 🤖 **AI Assistant** | Chat AI, image analysis, stickers & smart replies (KnightBot AI) |
| 🛡️ **Group Protection** | Antilink, antibadword, antitag, antisticker, antibot, antiforward — with delete / warn / kick actions |
| 👥 **Member Tools** | `.listallmembers`, `.staff`, `.groupinfo`, tagall / hidetag, warnings system |
| ✅ **Join Requests** | `.approveall`, `.disapproveall`, `.approveone`, `.disapproveone` + `except` lists |
| ⏰ **Scheduled Groups** | `.closeat` / `.openat` — auto close/open at an exact date & time |
| 🎮 **Games** | 2-player `.tictactoe` (X vs O, global room, final winner/loser screen), trivia, riddles, truth & dare |
| ⬇️ **Downloaders** | `.play`, `.song`, `.video`, `.tiktok`, `.instagram`, `.facebook`, `.spotify` & more |
| 🖼️ **Stickers & Media** | Sticker maker, `.brat`, view-once reveal (`.vv` / `.vv2`), profile pictures |
| 🎨 **Bot Settings** | Rebrand live with `.setbotname`, `.setbotimage`, `.setbotsong`, `.setbotdesc` — no restart |
| 👑 **Owner Tools** | Antidelete, anticall, pmblocker, AI auto-reply, autostatus, bio & mode control |
| 🔢 **Clean Display** | Names & real phone numbers everywhere — LID/JID numbers never shown in replies |

</div>

---

<a id="-commands"></a>
## 🎮 Commands — 171+

> Type `.menu` in WhatsApp for the full, live list. Highlights:

| Category | Count | Examples |
|----------|:-----:|:---------|
| 👑 ADMIN COMMANDS | 48 | `.kick` `.ban` `.promote` `.antilink` `.tagall` `.listallmembers` `.approveone` `.approveall except ...` `.closeat` |
| 👑 OWNER COMMANDS | 22 | `.antidelete` `.anticall` `.pmblocker` `.setbio` `.getpp` |
| ⚙️ BOT SETTINGS | 5 | `.setbotname` `.setbotimage` `.setbotsong` `.setbotdesc` |
| 🤖 AI COMMANDS | 14 | `.ai` `.chat` `.imagine` `.gpt` |
| 🎮 GAMES | 10 | `.tictactoe` `.ttt` `.trivia` `.riddle` `.truth` `.dare` `.tod` |
| ⬇️ DOWNLOADER | 8 | `.play` `.song` `.video` `.tiktok` `.instagram` |
| 🖼️ MEDIA TOOLS | 7 | `.sticker` `.vv` `.vv2` `.getgroupp` |
| 🔧 UTILITIES | 9 | `.ping` `.runtime` `.owner` `.menu` |
| 🔄 CONVERTER | 4 | `.tts` `.toimg` `.tomp3` |
| 🎵 AUDIO | 7 | `.bass` `.earrape` `.reverb` … |
| ✍️ TEXTMAKER | 18 | Logo & text-effect makers |
| 🕵️ STALK | 3 | `.igstalk` `.ghstalk` `.tiktokstalk` |
| 📖 RELIGION | 2 | `.quran` `.hadith` |
| 🌐 General | 14 | `.alive` `.fact` `.joke` `.attp` |

---

<a id="-connect-with-the-owner"></a>
## 🤝 Connect with the Owner

<div align="center">

| | |
|:--|:--|
| 👑 **Owner & Developer** | **Nagiip Star** |
| 📱 **WhatsApp** | [+252 63 900 5850](https://wa.me/252639005850) |
| 🌐 **Website** | [nagiip.bid](https://nagiip.bid) |
| 👥 **WhatsApp Group** | [Join our group](https://chat.whatsapp.com/Ez9lRClfzPK2DU8T7cwEtB) |
| 🐙 **GitHub** | [github.com/nagiipdigital](https://github.com/nagiipdigital) |

<br>

<a href="https://github.com/nagiipdigital/QUEEN-ZARA-MD/fork"><img src="https://img.shields.io/badge/%F0%9F%8D%B4%20Fork%20this%20repo-6f42c1?style=for-the-badge&logo=gitfork&logoColor=white&labelColor=0d1117" height="40" alt="Fork" /></a>
<a href="https://github.com/nagiipdigital/QUEEN-ZARA-MD/stargazers"><img src="https://img.shields.io/badge/%E2%AD%90%20Star%20this%20repo-FF00A6?style=for-the-badge&logo=star&logoColor=white&labelColor=0d1117" height="40" alt="Star" /></a>

</div>

---

## 📜 License & Credits

- **Owner & Developer:** [Nagiip Star](https://wa.me/252639005850) · [nagiip.bid](https://nagiip.bid)
- **Framework:** [Baileys](https://github.com/WhiskeySockets/Baileys) (Multi-Device WhatsApp API)
- **AI & Downloaders:** [KnightBot API](https://knightbotapi.stream)

> ⭐ If this bot helps you, please **star the repo** and join the WhatsApp group above.

<br>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer&fontSize=28&fontColor=fff&animation=twinkling&fontAlignY=55&text=QUEEN%20ZARA%20MD&desc=Powered%20by%20Nagiip%20Star&descSize=16" width="100%"/>
</p>

<p align="center">
  <sub>👑 QUEEN ZARA MD · Owner & Developer: <b>Nagiip Star</b> · +252639005850 · nagiip.bid</sub>
</p>
