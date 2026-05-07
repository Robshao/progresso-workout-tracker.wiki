# ☠ PROGRESSO — Iron Discipline Tracker

> **Progressive Overload Workout Journal** — Offline-first, brutalist, no-BS training log built for serious lifters.

---

## Quick Links

| Page | Description |
|------|-------------|
| [[Architecture]] | Tech stack, data flow, folder structure |
| [[UI Design System]] | Color palette, typography, component patterns |
| [[Feature Roadmap]] | Current status + planned features |
| [[Development Guide]] | How to run, build, and contribute |
| [[Commit Convention]] | Git commit message standards |

---

## What Is Progresso?

Progresso is a **browser-based progressive overload tracker** that runs entirely offline. No account required, no server, no cloud — all data lives in your browser's IndexedDB.

### Core Philosophy
- **Iron first** — every UI decision serves the lifter, not aesthetics
- **Offline-first** — works without internet, always
- **Zero friction** — log a set in under 3 taps
- **Honest data** — only completed sets count toward volume

---

## Current Status

```
Version : 1.0 (MVP)
Stack   : Vite + React 19 + TypeScript
Storage : Dexie.js (IndexedDB)
Styling : Tailwind CSS v4 + inline styles
Fonts   : Oswald (headers) + Share Tech Mono (data)
Theme   : Brutalist Bodybuilding — Onyx Black / Crimson Red
```

### Feature Status

| Feature | Status |
|---------|--------|
| Live workout session tracking | ✅ Done |
| Manual workout entry (past sessions) | ✅ Done |
| Exercise picker with search | ✅ Done |
| Reps unit selector (次/秒/分/時) | ✅ Done |
| IndexedDB persistence | ✅ Done |
| Weekly volume summary | ✅ Done |
| Training history with expandable detail | ✅ Done |
| Analytics — weekly chart + muscle breakdown | ✅ Done |
| Exercise library with group filter | ✅ Done |
| Thumb-zone layout (Single-Handed Optimization) | ✅ Done |
| Screen-shake on set completion | ✅ Done |
| Haptic feedback (Web Vibration API) | ✅ Done |
| Brutalist UI overhaul | ✅ Done |
| Custom angular SVG icons | ✅ Done |
| RPE / fatigue tracking | 🔲 Planned |
| Deload advisor | 🔲 Planned |
| Body weight tracking | 🔲 Planned |
| Export / backup data | 🔲 Planned |
| PWA (installable on home screen) | 🔲 Planned |

---

## App at a Glance

```
/workout          → Home: start session, weekly stats, recent history
/workout/active   → Live session: timer, exercise blocks, set logger
/history          → Full training log (expandable per-set detail)
/history/add      → Manual entry: forge past sessions into the log
/analytics        → Volume chart, muscle group heatmap
/exercises        → Searchable iron library (12 movements)
/settings         → Local data management, app info
```
