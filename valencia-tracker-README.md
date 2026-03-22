# 🥘 Operation Valencia — Spanish Learning Tracker

A personal Spanish learning tracker built for the journey from A1 to conversational Spanish, specifically designed for moving to Valencia.

## 🚀 Live Demo

> After hosting: `https://[your-username].github.io/valencia-tracker`

## ✨ Features

- **📅 Daily Tasks** — 5 core tasks per day with date-specific tracking
- **📊 Progress** — streak counter, activity heatmap (8 weeks), stats dashboard  
- **🗓️ 8-Week Roadmap** — milestone tasks per week with visual progress
- **💬 15 Phrases** — survival phrase tracker (say it before you check it!)
- **💾 Import / Export** — full JSON data portability, back up anytime
- **🔁 Persistent** — saves to browser localStorage automatically

## 📁 Structure

```
valencia-tracker/
└── index.html      ← the entire app (zero dependencies, zero build step)
```

That's it. One file.

## 🌐 Deploy to GitHub Pages

### Option 1 — GitHub UI (easiest)

1. Create a new repo: `valencia-tracker`
2. Upload `index.html`
3. Go to **Settings → Pages**
4. Source: **Deploy from a branch** → `main` → `/ (root)`
5. Save → wait ~60 seconds
6. Visit `https://[your-username].github.io/valencia-tracker`

### Option 2 — Git CLI

```bash
git init
git add index.html README.md
git commit -m "🥘 Initial commit — Operation Valencia"
git branch -M main
git remote add origin https://github.com/[username]/valencia-tracker.git
git push -u origin main
```

Then enable GitHub Pages in repo Settings.

## 💾 Data & Backup

All data is stored in **your browser's localStorage** under the key `valencia_v2`.

**To back up:** Go to the **Data** tab → click **Export JSON** → save the file somewhere safe.

**To restore:** Go to the **Data** tab → click **Import JSON** → select your backup file.

**To move to another device:** Export on device A, import on device B.

> ⚠️ Clearing browser data/cookies will erase your progress. Export regularly!

## 🗺️ The 8-Week Plan

| Week | Phase | Focus |
|------|-------|-------|
| 1 | Sofrito | Build the base — 50 words, sticky notes, Dreaming Spanish |
| 2 | Sabor | Find the flavour — order in Spanish, music lyrics |
| 3 | Calor | Add heat — 10 core verbs, first Tandem call |
| 4 | Ebullición | Boiling point — Taxi Driver method, 200 words |
| 5 | Arroz | Add substance — past tense, Netflix |
| 6 | Fuego | Full heat — opinions, no English subtitles |
| 7 | Vapor | Almost there — Valencia vocab, no-English morning |
| 8 | ¡Punto! | Ready to land — full simulation, 5-min conversation |

## 🛠️ Tech Stack

- React 18 (via CDN)
- Babel Standalone (JSX transpilation in browser)
- Google Fonts (Syne + Lora)
- localStorage (data persistence)
- Zero npm, zero build step, zero backend

---

*Built for one mission: hold a conversation in Valencia. ¡Vamos!* 🇪🇸
