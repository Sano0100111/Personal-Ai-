# 🤖 ARIA — AI Chat Assistant

> A full-stack AI chatbot powered by NVIDIA's Llama 4 Maverick model

![ARIA Banner](https://readme-typing-svg.demolab.com?font=Fira+Code&size=14&pause=1000&color=00C851&center=true&vCenter=true&width=500&lines=Powered+by+NVIDIA+Llama+4+Maverick;Full-stack+React+%2B+Express;File+Upload+%2B+Image+Analysis;Built+by+Arbashali+%F0%9F%87%AE%F0%9F%87%B3)

---

## ✨ Features

- 💬 **AI Chat** — Powered by NVIDIA Llama 4 Maverick
- 📎 **File Upload** — Images & code files
- 🖼️ **Image Analysis** — AI describes uploaded images
- 💾 **Chat History** — Persists across page refreshes
- 🔄 **Regenerate** — Retry any AI response
- 📱 **Mobile Friendly** — Works on Android & iOS
- 🌙 **Dark UI** — Clean ChatGPT-style design

---

## 🛠️ Tech Stack

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA_API-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

---

## 🚀 Live Demo

[![Live Demo](https://img.shields.io/badge/Live_Demo-00C851?style=for-the-badge&logo=replit&logoColor=white)](https://nvidia-chat-bot--arbashali13110.replit.app)

---

## ⚙️ How It Works

```
User types message
      ↓
React Frontend
      ↓
Express Backend (keeps API key safe)
      ↓
NVIDIA API → Llama 4 Maverick
      ↓
AI response back to user ✅
```

---

## 🔐 Setup

1. Clone the repo
```bash
git clone https://github.com/Sano0100111/aria-chatbot
cd aria-chatbot
npm install
```

2. Add your NVIDIA API key
```bash
# Create .env file
NVIDIA_API_KEY=your_nvapi_key_here
```

3. Run the app
```bash
npm run dev
```

---

## 📁 Project Structure

```
aria-chatbot/
├── client/          # React frontend
│   └── src/
│       └── App.jsx  # Main chat UI
├── server/          # Express backend
│   └── index.js     # API routes
└── .env             # API keys (never commit this!)
```

---

## 👨‍💻 Built By

**Arbashali** — 16yo freelance developer from Chennai 🇮🇳

[![GitHub](https://img.shields.io/badge/GitHub-Sano0100111-181717?style=for-the-badge&logo=github)](https://github.com/Sano0100111)

---

> ⭐ Star this repo if you found it useful!

