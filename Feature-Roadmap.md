# Feature Roadmap

## Version 1.0 — MVP (Shipped ✅)

All core tracking functionality is live.

| Feature | Description |
|---------|-------------|
| ✅ Live session tracker | Real-time timer, exercise blocks, set logger |
| ✅ Manual past-session entry | Forge historical records without a live session |
| ✅ Exercise picker | Searchable list of 12 movements with group filter |
| ✅ Reps unit selector | Per-exercise: 次 / 秒 / 分 / 時 |
| ✅ Volume auto-calculation | Tonnage = weight × reps, done sets only |
| ✅ IndexedDB persistence | Offline-first, no login, no server |
| ✅ Training history | Full log with expandable per-set detail |
| ✅ Weekly summary | Volume (kg), session count, sets completed |
| ✅ Analytics dashboard | 6-week volume chart, muscle group distribution |
| ✅ Exercise library | 12 movements, group-filtered, color-coded |
| ✅ Brutalist UI | Onyx/Crimson theme, Oswald + Share Tech Mono |
| ✅ Custom SVG icons | Angular barbell, weight plate, chart, log, gear |
| ✅ Thumb-zone layout | 76×54px "Complete Set" button in right-bottom zone |
| ✅ Screen-shake animation | Kinetic feedback on set completion |
| ✅ Haptic feedback | Web Vibration API — light / medium / double-pulse |
| ✅ GitHub repo + wiki | Full documentation and version control |

---

## Version 1.1 — Tracking Depth 🔲

Focus: richer data capture for serious athletes.

| Feature | Priority | Description |
|---------|----------|-------------|
| 🔲 RPE logging | High | Rate of Perceived Exertion (1–10) per set |
| 🔲 Rest timer | High | Countdown timer between sets with haptic alert |
| 🔲 1RM estimator | Medium | Epley formula: `weight × (1 + reps/30)` |
| 🔲 Notes per workout | Medium | Free-text session notes |
| 🔲 Body weight log | Low | Daily BW tracking with trend graph |
| 🔲 Exercise custom tags | Low | User-defined tags (e.g., "compound", "isolation") |

---

## Version 1.2 — Intelligence Layer 🔲

Focus: data-driven deload and progression advice.

| Feature | Priority | Description |
|---------|----------|-------------|
| 🔲 Deload advisor | High | Triggers when RPE ≥ 9 + declining volume for 3+ weeks |
| 🔲 Progressive overload alert | High | Flags stalled lifts (no weight increase in 2+ sessions) |
| 🔲 Personal records tracker | Medium | Auto-detect and celebrate new PRs per movement |
| 🔲 Muscle frequency heatmap | Medium | Weekly per-group volume vs. optimal frequency |
| 🔲 Volume landmarks | Low | MV / MEV / MAV / MRV guidance per muscle group |

---

## Version 1.3 — Platform 🔲

Focus: installability, sharing, and data safety.

| Feature | Priority | Description |
|---------|----------|-------------|
| 🔲 PWA (Progressive Web App) | High | Install to home screen, offline service worker |
| 🔲 Data export (JSON) | High | One-tap backup of all workout data |
| 🔲 Data import | Medium | Restore from JSON backup file |
| 🔲 Share a session | Medium | Generate shareable summary card (image) |
| 🔲 Exercise library expansion | Low | 50+ movements with muscle diagrams |
| 🔲 Multi-language support | Low | EN / 繁中 toggle |

---

## Known Limitations (v1.0)

| Limitation | Impact | Planned Fix |
|------------|--------|-------------|
| 12 exercises only | Medium | v1.3 library expansion |
| No rest timer | Medium | v1.1 |
| No RPE tracking | Medium | v1.1 |
| Data not backed up | High | v1.3 export |
| No PWA install | Medium | v1.3 |
| Haptic only on Android Chrome | Low | Platform limitation — no fix |
| Data tied to one browser | High | v1.3 export/import |

---

## Contribution Ideas

If you want to contribute, these are the best entry points:

1. **Add more exercises** — extend the `EXERCISES` array in `ActiveWorkoutPage.tsx` and `ExercisesPage.tsx`
2. **Rest timer** — add a countdown `useEffect` that triggers after each set is marked done
3. **RPE selector** — add a 1–10 picker alongside the weight/reps inputs per set
4. **Data export** — serialize `db.workouts.toArray()` to JSON and trigger a file download
5. **PWA manifest** — add `manifest.json` and a service worker via `vite-plugin-pwa`
