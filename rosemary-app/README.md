# 🌹 RoseMary — AI Reading Companion

Your personal AI reading assistant. Built with React + Vite, deployable to Vercel in minutes.

---

## 🚀 Deploy to Vercel (Free — 5 Steps)

### Step 1 — Get the code on GitHub
1. Go to [github.com](https://github.com) and create a free account (if you don't have one)
2. Click **"New repository"** → name it `rosemary-app` → click **Create**
3. Upload all these files into the repo (drag & drop in the GitHub web UI)

### Step 2 — Connect to Vercel
1. Go to [vercel.com](https://vercel.com) and sign up with your GitHub account (free)
2. Click **"Add New Project"**
3. Select your `rosemary-app` repository
4. Vercel auto-detects Vite — click **Deploy**

### Step 3 — Your app is live!
- Vercel gives you a free URL like: `https://rosemary-app.vercel.app`
- Share it with anyone — works on any phone or desktop

---

## 📱 Install on iPhone (No App Store needed!)

1. Open your Vercel URL in **Safari** on iPhone
2. Tap the **Share button** (box with arrow) at the bottom
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **"Add"** — RoseMary appears as an app icon!

It opens full-screen like a real app, with mic and voice features fully working.

---

## 💻 Run Locally (Optional)

```bash
npm install
npm run dev
```

Then open http://localhost:5173

---

## 📁 Project Structure

```
rosemary-app/
├── index.html          ← HTML shell with iPhone PWA tags
├── vercel.json         ← Vercel deployment config
├── vite.config.js      ← Vite build config
├── package.json        ← Dependencies
├── public/
│   └── manifest.json   ← PWA manifest (makes it installable)
└── src/
    ├── main.jsx        ← React entry point
    └── RoseMary.jsx    ← The full app
```

---

## 🔑 Features
- 📖 **Reader** — Paste text, hear it read aloud
- 🖥️ **Screen** — Capture & read your screen
- 🎓 **Lessons** — English from Beginner to Mastery
- 💪 **Practice** — Daily pronunciation exercises
- 🌹 **RoseMary** — AI teacher chat (powered by Claude)
- 🎤 **Voice** — Record & get pronunciation feedback
- 🌍 **Translate** — 7 languages including Twi
