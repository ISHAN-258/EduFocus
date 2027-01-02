# EduFocus (demo)

A design for a study dashboard: study timer, planner, analytics and profile.
Live: https://ishan-258.github.io/EduFocus/

## What is real and what is not

- **Real:** the 25-minute timer, the planner tasks and the profile goals. Tasks and goals are saved in the browser (localStorage) and go nowhere else.
- **Sample:** posture, focus and phone alerts are random. No camera or AI is used. The analytics, streak, hours and badges are made-up numbers. Each page says so.

## Files

- `index.html`, `study.html`, `planner.html`, `analytics.html`, `profile.html`
- `site.css`: styles shared by all pages

No build step. Tailwind, Lucide, GSAP and Chart.js load from CDNs, so it needs the internet.
