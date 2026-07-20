# Job Search Tracker

A lightweight, single-file web app for tracking job applications — built with plain HTML, CSS and JavaScript. No installs, no accounts, no server.

## Features

- **Track every application** — role, organisation, sector (Government / University / Private), location, salary, job ad link and notes
- **Status pipeline** — Saved → Applied → Interview → Offer / Rejected / Withdrawn, changeable right from each card
- **Closing dates** — cards flag roles closing within 7 days so government deadlines don't slip by
- **Follow-up reminders** — set a follow-up date; overdue follow-ups are highlighted
- **Dashboard stats** — totals, active applications, interviews, offers and interview rate at a glance
- **Search, filter and sort** — by keyword, status, sector, closing date or recency
- **Backup / restore** — export all data to JSON and import it on any machine
- **Dark mode** — follows your system preference

## Usage

Open `index.html` in any modern browser. That's it.

Data is saved in your browser's localStorage, so it persists between visits on the same browser. Use **Export** regularly to back up, and **Import** to move your data to another browser or machine.

## Hosting (optional)

Because it's a static page, you can host it free on GitHub Pages: enable Pages for this repository and point it at the branch containing this folder, then visit `https://<user>.github.io/<repo>/job-search-tracker/`.
