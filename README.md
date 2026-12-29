# The Dream Life Planner 2027

A responsive, installable web app (PWA) built with plain HTML, CSS and JavaScript. No build step or external dependency is required.

## Run locally

For a quick preview, open `index.html` in a modern browser. Most features work locally. Service-worker offline installation requires serving the folder from `localhost` or HTTPS.

Example using Python from this folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Install on Android

1. Host the folder on an HTTPS static host (for example, GitHub Pages, Netlify or Vercel).
2. Open the hosted URL in Chrome on Android.
3. Use Chrome's menu → **Install app** or **Add to Home screen** (wording varies).

## Included sections

- Home and vision board
- Academic assessments with subject averages and strongest/weakest subject
- Assignment tracker
- Extracurricular activity log
- Lecture-by-lecture attendance, monthly and subject-wise summaries
- Weekly priorities and to-dos; monthly goals and to-dos
- Adjustable Pomodoro timer and daily/weekly/monthly focus-time summaries
- Syllabus progress: not started, studied, revised, perfected
- Expenses, weekly/monthly spending and 75/90/100% budget alerts
- Weekly exercise tracker
- Exam countdowns
- Semester subject grade points, credit-weighted SGPA and CGPA
- Achievement scrapbook
- Monthly reflections
- Study streaks
- JSON backup and restore

## Important data notes

- Data is stored in browser local storage on the current device/browser. It is not cloud-synchronised.
- Export JSON backups regularly. Importing a backup replaces the current data.
- Attendance is calculated from the lecture records entered.
- Study time is added only when a complete focus timer finishes. A timer session interrupted or paused before completion is not counted.
- Study streaks count consecutive calendar days with at least one completed focus session.
- Subject strength uses combined marks (sum obtained / sum maximum), not weighted assessment rules.
- SGPA and CGPA use the credits and grade points entered. Confirm your institution's official rules, treatment of excluded courses and rounding policy before relying on the result.
- The app does not currently provide cloud sync, accounts, multi-device collaboration, notifications or file/image attachments in the scrapbook.
