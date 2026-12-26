# Stillday

**Make your years yours.** Stillday is a calm personal planner for 2026 and 2027, with daily plans, meaningful goals, and small wins.

## What you can do

- See both 2026 and 2027 in full 12-month calendars and jump into any day.
- Organize monthly plans, daily tasks, and upcoming events.
- Track habits, routines, goals, and projects.
- Keep daily notes and see progress at a glance.
- Switch between a quiet dark theme and a soft light theme.
- Export or import planner data as JSON.

## Run locally

You’ll need Node.js 20 or newer.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

To create a production build:

```bash
npm run build
npm run preview
```

## Data and privacy

Planner data is stored in browser LocalStorage on this device. It remains available after refreshes in the same browser, but does not sync between devices. Use **Settings → Export JSON** to make a backup, or import a previous export there.

## Keyboard shortcuts

- `⌘ K` / `Ctrl K` — focus planner search
- `N` — add a task

The calendar opens on today's date in India Standard Time when the date is in 2026 or 2027.

## Built with

React, TypeScript, Vite, Tailwind CSS, Lucide React, and Framer Motion.

## Project structure

```text
src/
  App.tsx       Planner views, state, and interactions
  main.tsx      React entry point
  styles.css    Responsive themes and interface styles
```
