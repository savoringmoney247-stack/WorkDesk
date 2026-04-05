# WorkDesk — Professional Command Center

A single-file Progressive Web App (PWA) serving as a daily command center for working professionals. No server, no build step — just open `index.html` in a browser.

---

## Features

| Module | Details |
|---|---|
| **Task Board** | Add tasks with High / Medium / Low priority. Filter by All, Active, Done, or High-priority. Persistent via `localStorage`. |
| **Quick Notes** | Monospace scratchpad with auto-save (800 ms debounce). Copy to clipboard, clear, or export as `.txt`. |
| **Focus Timer** | Pomodoro-style timer: 25 min focus, 5 min short break, 15 min long break. SVG ring progress indicator, audio beeps on completion, optional browser notifications. |
| **Daily Habits** | Four habit cards (Hydration, Exercise, Reading, Deep Work Block) with per-habit streak counters. Habits reset at midnight. |
| **Meetings** | Schedule meetings with title, time, and location/link. Countdown badges: Now, Soon (≤ 60 min), Future, Done. |
| **Stats Bar** | Live summary of tasks done, focus minutes, meeting count, and habits completed. |
| **Live Clock** | Header clock updating every second with full date. |
| **PWA / Offline** | Service Worker caches all assets. Install banner appears on supported browsers. Works fully offline after first load. |

---

## File Structure

```
workdesk/
├── index.html       # Entire app — HTML + CSS + JS in one file
├── manifest.json    # PWA web app manifest
├── sw.js            # Service Worker for offline caching
├── icon-192.png     # App icon 192 × 192 px
├── icon-512.png     # App icon 512 × 512 px
└── README.md        # This file
```

---

## Getting Started

### Locally (no server needed)
Open `index.html` directly in any modern browser. Note: the Service Worker and PWA install prompt require **HTTPS or `localhost`** — they will be silently skipped on plain `file://` URLs, but the app works fully otherwise.

### With a local dev server (recommended for PWA features)
```bash
# Python 3
python3 -m http.server 8080

# Node (npx)
npx serve .
```
Then open `http://localhost:8080`.

### Deploy
Upload all five files (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) to any static host (GitHub Pages, Netlify, Vercel, Cloudflare Pages, etc.). No build step required.

---

## Data Storage

All user data is saved in `localStorage` under `wd_*` keys. Data is **per-browser / per-origin** and never leaves the device.

| Key | Contents |
|---|---|
| `wd_tasks` | Task array |
| `wd_notes` | Notes string |
| `wd_meetings` | Meeting array |
| `wd_habits_done` | Array of completed habit IDs for today |
| `wd_habit_streak_<id>` | Streak counter per habit |
| `wd_focus_mins` | Cumulative focus minutes today |
| `wd_pomos_done_today` | Total completed pomodoros today |
| `wd_last_day` | Date string used to trigger daily reset |

Daily counters (`habits_done`, `focus_mins`, `pomos_done_today`) reset automatically when the date changes.

---

## Bugs Fixed (vs original source)

1. **Missing CSS variables** — `--radius`, `--radius-sm`, `--green`, `--red`, `--amber`, `--cyan`, `--pink`, and `--accent-glow` were used throughout but never defined in `:root`. All added.
2. **Incorrect filename in Service Worker** — SW cached `/index.html` but the source file was named `index.htm`. File renamed to `index.html` to match.
3. **Duplicate Google Fonts `<link>`** — Two separate font `<link>` tags loaded different subsets of the same families. Merged into one request (includes Nunito, Syne, JetBrains Mono, Instrument Serif).
4. **`pomos_done_today` modulo reset bug** — `pomosDone = ... % 5` caused the counter to silently reset to 0 every 5 sessions, losing history. Changed to plain increment; dots now cycle via `done % 4` in `renderPomoDots`.
5. **`stat-focus` not initialised on load** — Focus-minutes stat showed `0` even when minutes were saved from a previous session. Fixed by reading `focusMins` from storage and updating the DOM on page load.
6. **Wrong CSS class for future meetings** — Meetings more than 60 min away were styled with `meeting-past` (greyed-out). Added a dedicated `.meeting-future` class with a subtle cyan tint.
7. **SVG icon data URIs in manifest** — `manifest.json` referenced inline SVG `data:` URIs. Many browsers/OS icon pickers do not support this format. Updated to reference proper PNG files (`icon-192.png` / `icon-512.png`).
8. **SW asset list missing icons** — Service Worker did not pre-cache the icon PNGs. Added both icons to the `ASSETS` array.
9. **Unescaped `&` in install banner HTML** — Raw `&` in attribute text replaced with `&amp;` for valid HTML.

---

## Browser Support

Works in all evergreen browsers (Chrome, Edge, Firefox, Safari). PWA install prompt is supported on Chrome/Edge desktop and Android. Safari supports "Add to Home Screen" via the share menu.

---

## License

MIT — do whatever you like with it.
