# Stillday

**Make 2027 yours.** Stillday is a calm personal planner for daily plans, meaningful goals, and small wins.

## What you can do

- See the whole year in a 12-month calendar and jump into any day.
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

## Built with

React, TypeScript, Vite, Tailwind CSS, Lucide React, and Framer Motion.

## Project structure

```text
src/
  App.tsx       Planner views, state, and interactions
  main.tsx      React entry point
  styles.css    Responsive themes and interface styles
```
