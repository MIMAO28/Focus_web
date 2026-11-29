# FOCUS! — Study Focus Tracker

A web app that tracks focus time per study project: pomodoro & stopwatch, project archiving, analytics, a shared study room, ambient sound mixing, and a 25-palette theme system.

- Live demo: <https://mimao28.github.io/Focus_web/> (GitHub Pages + Supabase)
- Source: GitHub `MIMAO28/Focus_web` · Gitee `MIMAO28/shengchengshirengongzhineng` (mirror)
- Course project for “Generative AI Applications II”, built 2026-11-15 → 2026-11-29
- Status: feature-frozen at `f06a007`; this documentation describes that final version

## Features

- **Account**: email sign-up with verification link, profile (nickname, bio, daily goal, default duration), emoji or uploaded photo avatar
- **Timer**: countdown presets (25/45/60 min, custom 1–600) and stopwatch, pause/resume/reset, `Space` and `R` shortcuts, refresh-safe state, project binding, fullscreen focus mode, Picture-in-Picture desktop window
- **Projects & todos**: create (6 colors), rename, archive/restore, detail view, permanent delete; todo page with important flags
- **Analytics**: today/week/all-time totals, 7-day bar chart, today's project share, streak, 8-week (56-cell) heatmap, recent sessions
- **Focus experience**: 15 CC0 ambient sounds in three layers with per-track volume, 5 built-in mixes + custom presets, auto-play; study room via Supabase Realtime Presence with 6-digit invite codes
- **Theming**: 25 palettes (ColorHunt + classic FOCUS) with light/dark modes
- **Feedback**: in-app form delivered by FormSubmit
- **Login illustration**: Rive scene with cursor tracking and “throw a heart into the cup” interaction, theme-tinted, DPR 2, persisted in Cache Storage

## Architecture

One frontend, three interchangeable backends behind the same `/api/*` shape:

1. `cloud-api.js` — Supabase (Auth + PostgREST + Storage + Realtime), used online
2. `local-api.js` — localStorage fallback for pure static hosting
3. FastAPI + SQLite in `app/` — for local or self-hosted use

```
app/        FastAPI routes, SQLite, frontend (static/)
deploy/     build_pages.py, cloud/local API adapters, Supabase SQL, WSGI entry
.github/    GitHub Pages workflow (build → artifact → deploy with retries)
docs/       sanitized development log
```

## Run locally

Server version:

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Static version:

```bash
python deploy/build_pages.py
python -m http.server 8021 --directory site
```

If `deploy/cloud-config.json` exists, the build produces the Supabase-backed site; otherwise it falls back to localStorage.

## Deployment

- Push to `master` → GitHub Actions builds `site/` and deploys to Pages
- Assets are versioned with `?v=<commit sha>` to defeat stale caches
- Supabase setup: run `deploy/supabase/schema.sql` and `deploy/supabase/avatars.sql`, configure redirect URLs, then fill `deploy/cloud-config.json`

## Notes

- The first visit downloads ~2 MB of Rive runtime; subsequent visits are served from Cache Storage
- Refresh resets the running timer display (saved sessions are unaffected)
- The study room requires Supabase Realtime; invite codes live only while someone is online
- No CSRF protection or rate limiting — this is a course project for personal use

## Credits

- Login Rive scene: Crispe / Chris Phillips, “Begging for Likes on Instagram”, CC BY 4.0 (see `app/static/character/rive-LICENSE.txt`)
- Palettes: ColorHunt · Ambient audio: Freesound (CC0, loudness-normalized)
- Fonts: Changa One, Instrument Serif, Inter, ZCOOL QingKe HuangYou
