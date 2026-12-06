# CrewClock

**A free punch in/out time clock for small trade crews.** One HTML file, no install, no account, works offline — built by a working plumber for the shops that enterprise time-clock systems price out.

## Why

Small trade shops — plumbing, HVAC, electrical, carpentry crews of 2 to 50 people — mostly track hours on paper or in messy spreadsheets. Commercial time-clock software charges per-seat monthly fees that a small shop can't justify, so workers lose pay to rounding, missed overtime, and lost timesheets.

CrewClock fills that gap: a dead-simple punch clock designed for a job site. Big one-thumb buttons that work with gloves on, correct overtime math, and no signal required — it runs in a basement with zero bars.

## Features

- **Punch in/out** per job, with a live timer and live earnings estimate
- **Unpaid break toggle** — break time comes off billable hours automatically
- **Overtime done right** — daily threshold (default 8h) and weekly threshold (default 40h, Monday–Sunday), paid at 1.5x
- **Jobs** — each with its own hourly rate, color tag, and overtime thresholds
- **Timesheets** — every shift with regular/overtime split and pay; filter by This Week, Last Week, This Month, or All Time; add, edit, or delete shifts by hand
- **Payroll export** — CSV download, a plain-text summary you can text to a supervisor, and full JSON backup/restore
- **Offline-first** — everything is stored on the device (`localStorage`); nothing is sent anywhere; an active shift survives closing and reopening the page

## How to use

1. Open `index.html` in any modern phone or desktop browser (or host it anywhere static files can live — GitHub Pages works).
2. Optional: use "Add to Home Screen" so it opens like an app.
3. Add your job(s) in the Jobs tab, then punch in from the Clock tab.

No server, no sign-in, no account. Your data never leaves your phone — back it up with the JSON export before switching devices.

## Roadmap

- Multi-crew sync with a manager view (invite-based, no per-seat fees)
- Native Android companion app
- Weekly summary reports for payroll

## About

CrewClock is built and maintained by Erion Vreto, a Tier 5 plumbing apprentice in Massachusetts who writes software for the skilled trades in the evenings. The trades are an ecosystem open source largely ignores — this project is one small step toward fixing that.

## License

MIT — free to use, modify, and share.
