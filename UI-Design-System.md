# UI Design System

## Theme: Brutalist Bodybuilding

The visual language is inspired by raw industrial materials — scratched steel, weathered concrete, and the aesthetic of a hardcore iron gym. Every design decision reinforces the "no-nonsense" philosophy.

---

## Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `--bg` | `#080808` | Page backgrounds (Onyx Black) |
| `--surface` | `#0f0f0f` | Card/panel backgrounds |
| `--surface-variant` | `#161616` | Section headers, input fields |
| `--border` | `#222222` | Default borders |
| `--border-heavy` | `#303030` | Emphasized borders |
| `--primary` | `#cc1111` | **Crimson Red — CTAs and accents ONLY** |
| `--primary-dark` | `#880000` | Button shadows, pressed states |
| `--primary-dim` | `rgba(204,17,17,0.12)` | Active tab background |
| `--text` | `#c8c8c8` | Body text (steel white) |
| `--text-muted` | `#484848` | Secondary text, labels |
| `--text-dim` | `#2e2e2e` | Disabled / empty states |

### Rule: Red is Reserved
Crimson red (`--primary`) is used **exclusively** for:
- CTA buttons ("INITIATE SESSION", "LOCK IN", "SAVE")
- Active navigation tab
- Data values (volume KG, set counts)
- Left-border accents on content cards

It is **never** used for decorative purposes.

---

## Typography

### Headers — Oswald 700
```css
font-family: 'Oswald', 'Impact', 'Arial Narrow', sans-serif;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.05em;
line-height: 1;
```
Used for: page titles, section headers (`▸ THIS WEEK`), exercise names, button labels.

### Data / Metrics — Share Tech Mono
```css
font-family: 'Share Tech Mono', 'Courier New', monospace;
```
Used for: all numbers (volume, reps, weight, timer), body text, labels, search inputs.

### Scale Reference

| Element | Font | Size | Color |
|---------|------|------|-------|
| Page title | Oswald 700 | 30px | `--primary` |
| App brand | Oswald 700 | 34px | `--primary` |
| Section label | Oswald 700 | 13px | `--text-muted` |
| Exercise name | Oswald 700 | 16px | `--text` |
| Live timer | Share Tech Mono | 28px | `--primary` |
| Volume stat | Share Tech Mono | 26px | `--primary` |
| Input values | Share Tech Mono | 18px bold | `--text` |
| Meta text | Share Tech Mono | 10px | `--text-muted` |

---

## Layout Principles

### Zero Rounded Corners
```css
* { border-radius: 0 !important; }
```
Every element — buttons, inputs, cards, selects — has sharp 90° corners. This is non-negotiable.

### Borders: Hand-Forged Weight
- Default borders: `2px solid var(--border)`
- Heavy/accent borders: `3px solid var(--primary)` (top accent on active cards)
- Left accent: `4px solid var(--primary)` (content cards, workout entries)
- Dashed dividers: `2px dashed var(--border-heavy)` ("+ ADD SET" separator)

### Thumb-Zone Optimization (Single-Handed Use)
The "Complete Set" button in `ActiveWorkoutPage` follows the **right-bottom primary zone** rule:

```
Grid: 32px | 1fr | 1fr | 76px
         #   KG   REPS  [DONE]
                         ↑
               76px wide, 54px tall minimum
               Full row height, right-anchored
               65% visual weight of the row
```

Minimum touch target: **54×76px** — exceeds WCAG 44px requirement.

---

## Texture Effects

### Scratched Steel Surface
Applied via layered `repeating-linear-gradient` in `.steel` class:
```css
background:
  repeating-linear-gradient(-52deg, transparent 0px, transparent 2px,
    rgba(255,255,255,0.013) 2px, rgba(255,255,255,0.013) 3px),
  repeating-linear-gradient(-130deg, transparent 0px, transparent 7px,
    rgba(255,255,255,0.007) 7px, rgba(255,255,255,0.007) 8px),
  var(--surface);
```

### Concrete Grain Overlay
A fixed `body::after` pseudo-element using an inline SVG `feTurbulence` filter at 4% opacity overlays the entire app with organic film grain noise.

### Rebar Progress Bar
Dashed `repeating-linear-gradient` creates a segmented "rebar" divider:
```css
background: repeating-linear-gradient(90deg,
  var(--primary) 0px, var(--primary) 8px,
  transparent 8px, transparent 12px);
```

---

## Animation & Kinetics

### Screen Shake — `kShake`
Triggered when a set is marked complete. 8-frame horizontal offset + micro-rotation.
```css
@keyframes kShake {
  0%  { transform: translateX(0) rotate(0deg); }
  12% { transform: translateX(-6px) rotate(-0.4deg); }
  25% { transform: translateX(6px) rotate(0.4deg); }
  ...
  100% { transform: translateX(0) rotate(0deg); }
}
duration: 0.38s cubic-bezier(0.36, 0.07, 0.19, 0.97)
```

### Done Flash — `kDoneFlash`
Crimson glow pulse on the "Complete Set" button at moment of completion.
```css
@keyframes kDoneFlash {
  0%   { box-shadow: 0 0 0px rgba(204,17,17,0); }
  40%  { box-shadow: 0 0 24px rgba(204,17,17,0.6); }
  100% { box-shadow: 0 0 6px rgba(204,17,17,0.15); }
}
```

### Haptic Feedback (Web Vibration API)
| Interaction | Pattern | Feel |
|-------------|---------|------|
| Select exercise / Add set | `10ms` | Light tap |
| Finish session | `25ms` | Medium impact |
| Complete a set | `[15, 8, 30]ms` | Double-pulse iron hit |

---

## Custom SVG Icons

All navigation icons are custom-built SVGs using **only rectangles** — zero curves, zero paths, zero circles. Each icon is designed on a 24×22 viewBox.

| Nav Tab | Icon Concept | Key Element |
|---------|-------------|-------------|
| TRAIN | Barbell with knurl marks | Plates as `<rect>`, bar as `<rect>` |
| STATS | Ascending bar chart | 3 bars + baseline rule |
| IRON | Weight plate ring | Outer frame + inner hole |
| LOG | Horizontal log lines + checkmark | 3 lines + L-shaped check |
| SET | Hex bolt / settings | Corner squares + center bolt with cutout |

### Icon Usage Rule
Never use Lucide or any third-party icon library in this project. All iconography must maintain the angular, forged-steel aesthetic.

---

## Button Variants

### Primary CTA (`.btn-brutal`)
```css
background: var(--primary);     /* Crimson fill */
color: #000;                    /* Black text on red */
font-family: var(--font-brutal);
font-size: 20px;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.12em;
border: 3px solid var(--primary);
box-shadow: 5px 5px 0 var(--primary-dark);  /* Brutal offset shadow */
/* Active state: translate(3px, 3px), shadow shrinks to 2px 2px */
```

### Ghost / Secondary
```css
background: transparent;
border: 2px solid var(--border-heavy);
color: var(--text-muted);
font-family: var(--font-brutal);
```

### Danger (Abort / Delete)
Same as ghost but `color: var(--primary)` and `border-color: var(--primary)`.
