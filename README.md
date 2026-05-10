# GIS Learning Tracker

A personal learning management tool for tracking GIS skills development, certifications, and daily/weekly goals.

## What it does

This is a single-file HTML application that helps track:

- **Master plan** — full list of skills and courses to learn, organized by status and priority
- **Goals** — learning goals with frequency, priority, and target completion dates. Goals can be assigned directly to weekly or daily plans
- **This week** — focused weekly goals
- **Today** — daily tasks and priorities
- **Certificates** — a personal repository of completed courses, certifications, and degrees with issuing organization and date

## How to use it

### Option 1 — Open locally
Download `gis_learning_tracker.html` and open it in any browser (Chrome, Firefox, Edge). Data saves automatically in your browser's localStorage.

### Option 2 — Use via GitHub Pages
Visit the live version at:
`https://[your-github-username].github.io/gis-learning-tracker/gis_learning_tracker.html`

## Features

- Check off items to mark them complete
- Four priority levels: Urgent, High, Medium, Low
- Assign goals directly to this week or today with one click
- Add new skills, goals, tasks, and certificates at any time
- Progress bar and stats dashboard on the Overview tab
- Data persists automatically between sessions on the same device

## Backing up your data

Your data is saved in browser localStorage. To back it up:

1. Open the app in your browser
2. Press F12 to open the browser console
3. Type: `localStorage.getItem('gis_tracker_v2')`
4. Copy the text that appears and save it somewhere safe

To restore from a backup:
1. Open the browser console (F12)
2. Type: `localStorage.setItem('gis_tracker_v2', 'PASTE_YOUR_BACKUP_HERE')`
3. Refresh the page

## Note on cross-device sync

Data currently saves to each device's localStorage separately. Changes made on your phone will not automatically appear on your computer and vice versa. To work around this, use the backup/restore process above to transfer data between devices, or use the GitHub Pages version consistently on one device at a time.

## Tech stack

- Plain HTML, CSS, and JavaScript — no frameworks or dependencies
- Browser localStorage for data persistence
- No server required

## About

Built as a personal learning management tool to support GIS professional development including Python, ArcGIS Pro, Survey123, Field Maps, GitHub, and Arcade scripting.
