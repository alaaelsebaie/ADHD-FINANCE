[README (1).md](https://github.com/user-attachments/files/28199029/README.1.md)
# ADHD-FINANCE
Finance Tracking App 
# 🧠 ADHD Daily OS

> A personal life operating system built for the ADHD brain.  
> Finance tracking · Brain dump · Daily anchors · Mood intelligence — all in one.

---

## What This Is

This is a single-file web app designed specifically for how the ADHD brain works — not how productivity apps *think* it should work.

Built by **Alaa El-Sebaie** as a personal tool and prototype for a broader product line targeting ADHD individuals who need structure without shame, systems that survive bad days, and tools that adapt to their energy — not demand constant from it.

---

## The 3 Tools Inside

### 🧭 Mood Identifier
Check in with your mood every morning (or anytime it shifts). The app gives you:
- A protocol for the day based on your exact mood state
- A task load limit (1–5 tasks depending on energy)
- Recommended vs blocked work modes
- A warning if your mood carries risk (bad decisions, client conflict, impulse behaviour)

**8 moods mapped to your reality:**
🔥 Motivated · 🎯 Focused · ⚡ Hyper · 😰 Anxious · 🪫 Willing but Empty · 🌫️ Foggy · 😤 Frustrated · 😮‍💨 Drained

> *"Willing but Empty" is a clinically recognised ADHD state — intention without motivation. It's in here because most apps pretend it doesn't exist.*

---

### 🧠 Brain Dump
Everything in your head → out of your head → sorted → actionable.

**How it works:**
1. Dump everything — no filter, no structure, just write
2. The app takes each thought one at a time and asks: what do you do with this?
3. Four buckets: ⚡ Do It · 📅 Schedule · 🤝 Delegate · 🗑 Delete
4. 🅿️ Parking Lot for things you can't decide yet
5. "Do It" tasks go straight to your live Task List
6. "Schedule It" tasks get a day (Today / Tomorrow / This Week / Later) + time block (Morning / Afternoon / Evening / Night)

**Persistent storage:**
- Task List survives between sessions — your tasks don't disappear when you close the app
- Dump History keeps your last 30 sessions
- Scheduled tasks flow automatically into your Daily Anchors

---

### ⚓ Daily Anchors
Not a to-do list. A set of anchors that hold your day together even when everything else collapses.

**Two types:**
- 🔒 **Non-Negotiables** — the 3 things that must happen no matter what. Your fixed anchors + today's "Do It" tasks from Brain Dump appear here automatically.
- ✨ **Optional & Scheduled** — everything else. Your optional anchors + scheduled tasks from Brain Dump appear here with their time block tags.

**Features:**
- 🆘 **Crash Mode** — bad day? One tap hides everything except your 3 non-negotiables
- 🔥 **Streak counter** — tracks consecutive days you completed your non-negotiables
- 🏆 **Daily score** /10 — weighted: non-negotiables count more than optional
- **Mood integration** — if your mood is low energy, Crash Mode is auto-suggested

---

## How Data Is Stored

Everything saves to your phone/browser's **localStorage**. This means:
- Data persists between sessions ✅
- No account needed ✅
- No server, no cloud, no privacy risk ✅
- Don't clear your browser storage or data resets ⚠️

---

## How to Install on Your Phone

### iPhone
1. Open the app link in **Safari**
2. Tap the **Share** button (box with arrow)
3. Tap **"Add to Home Screen"**
4. Tap **Add**

### Android
1. Open the app link in **Chrome**
2. Tap the **3-dot menu**
3. Tap **"Add to Home Screen"**
4. Tap **Add**

The app opens fullscreen with no browser bar — it looks and feels like a native app.

---

## How to Deploy (GitHub Pages)

1. Upload `adhd-daily-os.html` to this repository
2. Go to **Settings → Pages**
3. Set Branch: `main` / Folder: `/ (root)`
4. Save — your app is live at:

```
https://yourusername.github.io/adhd-daily-os/adhd-daily-os.html
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 (via CDN) |
| Styling | Inline JS styles (no CSS framework) |
| Storage | localStorage |
| Build | None — single HTML file, zero dependencies |
| Hosting | GitHub Pages (free) |

---

## Roadmap

- [ ] Export / import data (backup to JSON file)
- [ ] Goal Roadmap module (90-day milestones)
- [ ] Energy & mood pattern insights (weekly report)
- [ ] Notification reminders for morning anchor check-in
- [ ] Finance Tracker integration (separate module)

---

## Project Context

This app is **Client Zero** — built by the creator for themselves first, as a real-world test of a product line designed for ADHD individuals. It is part of a larger suite of personal life artefacts covering:

- 💰 Financial control (separate app — Finance Tracker)
- 🧠 Brain dump & task capture (this app)
- ⚓ Daily structure (this app)
- 🧭 Mood-based goal setting (this app)
- 🎯 Goal roadmap & 90-day execution (coming)
- 🔋 Energy & pattern tracking (coming)

---

## License

Personal use. Built with ❤️ for brains that work differently.

---

*"The goal is not to be more productive. The goal is to stop fighting your own brain."*
