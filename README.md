# Work Tracker — Offline-First PWA (Grit + Atoms Edition)

100% private, offline-first yearly task & habit tracker (no login, no server required).

## Features
- **Measurable Target Columns**: Track Yes/No habits or numeric targets (`20 pages`, `3 hrs`, `8 km`) with partial progress.
- **Custom Active Days + Rest/Snooze Days**: Choose active days (Mon–Sun) per task; scheduled `OFF` days and `Rest` days never break streaks or hurt Momentum.
- **Habit Strength (Momentum %)**: Smoothly grows on completions and gently dips on a single miss instead of harsh zero-resets, with a **Don't miss 2x** nudge.
- **Weekday Breakdown Insights**: Mon–Sun consistency chart showing your strongest and toughest days, alongside Monthly trends and Top Miss Reasons.
- **Offline PWA**: IndexedDB + persistent storage (`navigator.storage.persist()`), Service Worker caching, and CSV/JSON backup.

## Deploy to Vercel
1. Push all files in this folder to a GitHub repository.
2. Import the repo at [vercel.com/new](https://vercel.com/new) → Framework Preset: **Other** → **Deploy**.
3. Open the live URL on your phone and tap **Install** (Android) or **Share → Add to Home Screen** (iPhone).
