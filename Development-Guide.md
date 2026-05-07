# Development Guide

## Prerequisites

| Tool | Version | Check |
|------|---------|-------|
| Node.js | 18+ | `node --version` |
| npm | 9+ | `npm --version` |
| Git | any | `git --version` |

---

## Setup

```bash
# 1. Clone the repo
git clone https://github.com/Robshao/progresso-workout-tracker.git
cd progresso-workout-tracker

# 2. Install dependencies
cd progresso-vite
npm install

# 3. Start dev server
npm run dev

# 4. Open in browser
open http://localhost:5173
```

---

## Available Scripts

```bash
npm run dev      # Start dev server with HMR at http://localhost:5173
npm run build    # TypeScript check + Vite production build → dist/
npm run preview  # Preview the production build locally
npm run lint     # ESLint check
```

---

## Project Layout

```
progresso-workout-tracker/
├── README.md                          ← Quick-start guide
├── Progresso_App_PRD_step 2.md       ← Product requirements doc
├── TECH_DESIGN_step 3.md             ← Technical design doc
├── AGENTS_rules_step 4.md            ← Agent/AI development rules
└── progresso-vite/                   ← The actual web application
    ├── index.html
    ├── package.json
    ├── vite.config.ts
    ├── tsconfig.json
    └── src/
        ├── App.tsx                   ← Route definitions
        ├── main.tsx                  ← React root
        ├── index.css                 ← Global styles + design tokens
        ├── lib/db/database.ts        ← Dexie schema
        ├── components/nav/           ← BottomNav
        └── pages/                   ← All page components
```

---

## Adding a New Exercise

Exercises are defined in two places. Add to both:

**1. `src/pages/workout/ActiveWorkoutPage.tsx`**
```typescript
const EXERCISES = [
  // ... existing entries ...
  { id: 13, name: '新動作名稱', equipment: '器材', group: '肌群' },
]
```

**2. `src/pages/exercises/ExercisesPage.tsx`**
```typescript
const EXERCISES = [
  // Same entry
  { id: 13, name: '新動作名稱', equipment: '器材', group: '肌群' },
]
```

Valid groups: `胸` `腿` `背` `肩` `手臂` `核心`
Valid equipment: `槓鈴` `啞鈴` `機械` `繩索` `自體重量`

> **Note:** In a future refactor, exercises should live in a shared `src/lib/exercises.ts` constant to avoid duplication.

---

## Adding a New Page

1. Create `src/pages/YourPage.tsx`
2. Register the route in `src/App.tsx`:

```tsx
// With bottom nav (standard pages)
<Route path="/your-route" element={<MainLayout><YourPage /></MainLayout>} />

// Full-screen (no bottom nav, like active workout)
<Route path="/your-route" element={<YourPage />} />
```

3. Add to `BottomNav.tsx` if it needs a nav tab.

---

## Styling Rules

All new components must follow these constraints:

```
✅ Use CSS custom properties (var(--primary), var(--font-brutal), etc.)
✅ Use inline styles for layout-critical properties
✅ border-radius: 0 always (enforced globally, but don't add it anyway)
✅ Oswald for headers, Share Tech Mono for data/numbers
✅ Minimum touch target: 44×44px (prefer 54px for primary actions)
✅ All section labels: fontFamily brutal, fontSize 13px, letterSpacing 0.15em, color --text-muted
✅ Prefix style constant names with 'k' (e.g., kBrutalInput, kHeaderStyle)

❌ Do NOT import or use Lucide icons
❌ Do NOT use Tailwind classes for critical layout (use inline styles)
❌ Do NOT add border-radius to any element
❌ Do NOT use colors outside the design system for new elements
❌ Do NOT modify database.ts schema without a migration plan
```

---

## Database Operations

```typescript
import { db } from '../lib/db/database'

// Read all workouts (newest first)
const workouts = await db.workouts.orderBy('startedAt').reverse().toArray()

// Add a workout
await db.workouts.add({ id: crypto.randomUUID(), ... })

// Clear all data
await db.workouts.clear()
```

**Critical:** Never modify `startTime` / `startedAt` after it is set. The timestamp is the source of truth for session duration and weekly bucketing.

---

## Build for Production

```bash
cd progresso-vite
npm run build
```

Output: `progresso-vite/dist/` — a static site you can host anywhere.

### Deploy to Netlify (free)
1. Drag the `dist/` folder to [netlify.com/drop](https://app.netlify.com/drop)
2. Done — live in 30 seconds

### Deploy to Vercel (free)
```bash
npm i -g vercel
cd progresso-vite
vercel --prod
```

---

## Browser Compatibility

| Browser | Support | Notes |
|---------|---------|-------|
| Chrome (Android) | ✅ Full | Haptic feedback works |
| Safari (iOS) | ✅ Full | Haptic feedback limited |
| Firefox | ✅ Full | No haptic feedback |
| Chrome (Desktop) | ✅ Full | No haptic feedback |
| Edge | ✅ Full | No haptic feedback |

Haptic feedback via `navigator.vibrate()` silently fails on unsupported browsers — no errors thrown.
