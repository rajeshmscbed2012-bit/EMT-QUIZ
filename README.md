# EMT Quiz App — PWA

## Quick Deploy (2 minutes)

### Option A: Netlify Drop (Easiest — no account needed)
1. Go to **https://app.netlify.com/drop**
2. Drag the entire `emt-quiz-pwa` folder onto the page
3. You get a live HTTPS URL instantly
4. Open that URL on your phone in Chrome/Safari → install to home screen

### Option B: GitHub Pages (Free forever)
1. Create a free account at github.com
2. New repository → upload all files from this folder
3. Settings → Pages → Source: main branch → Save
4. Your URL: `https://yourusername.github.io/repo-name`

## Install on Android (Chrome)
1. Open your hosted URL in Chrome
2. Tap the **⋮ menu → "Add to Home Screen"**
3. Tap **Install** — done! Works offline.

## Install on iPhone (Safari)
1. Open your URL in **Safari** (not Chrome)
2. Tap the **Share button ↑** (bottom toolbar)
3. Tap **"Add to Home Screen"**
4. Tap **Add**

## Files
- `index.html` — The entire app (368 questions, all logic)
- `manifest.json` — PWA install metadata
- `sw.js` — Service worker for offline support
- `icon-192.png` / `icon-512.png` — App icons

## Features
- ⚡ Quiz Mode with countdown timer
- 📝 Exam Mode (answer all, review at end)
- 🃏 Flashcards with 3D flip
- 🧠 Smart Mode (focuses on weak areas)
- 📊 Stats & session history
- 🏆 10 achievements to unlock
- 🔖 Bookmark questions
- ✅ Works fully offline after first load
