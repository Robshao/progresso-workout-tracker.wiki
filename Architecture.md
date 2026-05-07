# Architecture

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Build tool | Vite 8 | Dev server + bundler |
| UI framework | React 19 + TypeScript | Component rendering |
| Routing | React Router v7 | Client-side navigation |
| Styling | Tailwind CSS v4 + CSS variables | Utility + design tokens |
| Icons | Custom SVG (angular, brutalist) | Zero-curve iconography |
| Fonts | Oswald + Share Tech Mono (Google Fonts) | Industrial typography |
| Database | Dexie.js (IndexedDB wrapper) | Offline-first persistence |
| Package manager | npm | Dependency management |

---

## Folder Structure

```
progresso-vite/
├── index.html                  ← Google Fonts link, app shell
├── vite.config.ts              ← Vite + React + Tailwind plugins
├── src/
│   ├── main.tsx                ← React root mount
│   ├── App.tsx                 ← BrowserRouter + route tree
│   ├── index.css               ← Design system: CSS vars, keyframes, textures
│   ├── lib/
│   │   └── db/
│   │       └── database.ts     ← Dexie schema (SavedWorkout, SavedExercise, SavedSet)
│   ├── components/
│   │   └── nav/
│   │       └── BottomNav.tsx   ← 5-tab navigation with custom SVG icons
│   └── pages/
│       ├── WorkoutPage.tsx     ← Home: CTA + weekly stats + recent log
│       ├── AnalyticsPage.tsx   ← Volume chart + muscle breakdown
│       ├── ExercisesPage.tsx   ← Searchable exercise library
│       ├── HistoryPage.tsx     ← Full workout log
│       ├── SettingsPage.tsx    ← Data management + app info
│       ├── workout/
│       │   └── ActiveWorkoutPage.tsx  ← Live session logger
│       └── history/
│           └── ManualEntryPage.tsx    ← Manual past-session entry
```

---

## Data Model

```typescript
// Stored in IndexedDB table: "workouts"
// Indexed on: id, startedAt, endedAt

interface SavedWorkout {
  id:          string          // crypto.randomUUID()
  startedAt:   number          // Unix timestamp ms — DO NOT MODIFY
  endedAt:     number          // Unix timestamp ms
  durationSec: number          // endedAt - startedAt / 1000
  exercises:   SavedExercise[]
  totalVolume: number          // kg — only done=true sets, repsUnit='次'
  totalSets:   number          // count of done=true sets
}

interface SavedExercise {
  name:      string
  group:     string            // 胸 | 腿 | 背 | 肩 | 手臂 | 核心
  equipment: string
  repsUnit:  string            // 次 | 秒 | 分 | 時
  sets:      SavedSet[]
}

interface SavedSet {
  weight:   string             // raw string input
  reps:     string             // raw string input
  repsUnit: string
  done:     boolean            // only done=true sets count toward volume
}
```

---

## Route Architecture

```
BrowserRouter
├── /workout/active     → <ActiveWorkoutPage />   (full-screen, NO BottomNav)
├── /history/add        → <ManualEntryPage />      (full-screen, NO BottomNav)
│
└── MainLayout (flex column, height 100%)
    ├── <div flex-1 overflow-y-auto>   ← scrollable page content
    │   ├── /workout     → <WorkoutPage />
    │   ├── /analytics   → <AnalyticsPage />
    │   ├── /exercises   → <ExercisesPage />
    │   ├── /history     → <HistoryPage />
    │   └── /settings    → <SettingsPage />
    └── <BottomNav />                  ← fixed 5-tab nav
```

---

## Data Flow

```
User Action
    │
    ▼
React Component (Presentation Layer)
    │  reads/writes via
    ▼
Dexie.js (db.workouts)
    │  wraps
    ▼
IndexedDB (browser storage)
    │
    ▼
Persisted locally — no network calls
```

### Volume Calculation Rule
```
totalVolume = Σ ( weight × reps )
              for all sets where:
                set.done     === true
                AND
                repsUnit === '次'   ← time-based units excluded
```

---

## CSS Design System

All design tokens live in `src/index.css` as CSS custom properties:

```css
:root {
  --bg:              #080808;   /* Onyx Black */
  --surface:         #0f0f0f;   /* Dark steel */
  --surface-variant: #161616;   /* Charcoal */
  --border:          #222222;
  --border-heavy:    #303030;
  --primary:         #cc1111;   /* Crimson Red — CTAs only */
  --primary-dark:    #880000;
  --font-brutal:     'Oswald', 'Impact', sans-serif;
  --font-mono:       'Share Tech Mono', 'Courier New', monospace;
}
```

Global rules: `border-radius: 0 !important` — zero rounded corners everywhere.
