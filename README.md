# T1: App Architecture
Project: 26T-M2-AD-P03, AI-Powered Student Productivity App ("Orbit")
Assigned task: Design and implement a modern cross-platform app architecture with reusable components
Main output: Functional multi-screen app

## What was built
- A single-page web app (installable as a PWA, so it also runs on phones) with a Node server.
- Seven screens: Dashboard, Tasks, Study planner, Study coach, Rewards, My students (mentors), Settings.
- Reusable UI pieces: one shared page layout (`shell`), one navigation builder, shared headings, task rows, cards and form fields used across screens.
- The server is split into a static file server (`server.js`) and a data module (`server-api.js`).

## Where to find it (`project/` folder)
- `app.js` line 515 `navItems`, line 522 `shell` (shared layout and navigation)
- `app.js` render functions: `renderDashboard` 664, `renderTasks` 698, `renderPlanner` 806, `renderCoach` 850, `renderRewards` 733, `renderMentor` 651, `renderSettings` 862
- `manifest.webmanifest`, `icon.svg`, `sw.js` (installable app)
- `server.js` and `server-api.js` (backend)

## How to run and check it
1. Install Node.js 18 or newer.
2. Open a terminal in the `project` folder and run `npm start`.
3. Open http://localhost:4173 in Chrome. (No install step is needed.)
4. Click through every item in the left menu. The screens share the same layout and theme (light and dark follow your device).

## Limits to be aware of
- Built with plain HTML, CSS and JavaScript, not a mobile framework. The phone version is the installable PWA; a Capacitor wrapper for an Android or iOS package is not included.
