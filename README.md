2027 Anime Quest Calendar

A single-file, anime-inspired gamified calendar and goal tracker built with pure HTML, CSS, and JavaScript. Check off quests across 2027 to earn XP, level up, maintain streaks, unlock trophies, and trigger celebratory burst animations, comic popups, mascot reactions, and synthesized audio chimes.

✨ Features
Accurate 2027 Calendar Grid: Browse all 12 months of 2027, jump to a specific date, and see visual indicators for days with scheduled quests or completions.
Gamified Goal Tracking: Add, edit, toggle, and delete daily quests with XP values and categories/difficulty tiers.
Reward Animations: Checking off a quest triggers sakura/star particle bursts, comic-style callouts (e.g., SUGOI!, CRITICAL HIT!), and celebratory UI feedback.
Interactive Chibi Mascot: An SVG mascot that reacts to your progress, streaks, and level-ups.
Web Audio Chimes: Built-in synthesized sparkle/reward sound effects (no external audio assets required; can be muted).
Progression & Trophies: Track total XP, current level, daily/active streaks, and milestone trophies.
Zero-Backend Persistence: Automatically saves quests, XP, streaks, and trophies in localStorage.
🚀 Quick Start
Download or clone the repository containing index.html.
Double-click index.html to open it in any modern browser (Chrome, Firefox, Edge, Safari).
Select a day in 2027 (such as Jan 1, 2027), add or check off a quest, and watch the rewards play.

Optional local server (if you prefer serving over HTTP):

npx serve .
# or
python3 -m http.server 8080
📁 Project Structure
.
Copy path
index.html
 Self-contained app (markup, styles, SVG mascot, audio, state logic)
Copy path
README.md
 Project documentation
Copy path
💾 Data & Privacy

All user data is stored locally in your browser via localStorage. Nothing is sent to an external server.

Backup / Reset: Clearing browser site data (or running localStorage.clear() in DevTools) resets your quests, XP, streaks, and trophies.
🛠️ Tech Stack
HTML5 & CSS3 (animations, responsive grid layout, anime UI styling)
Vanilla JavaScript (2027 calendar math, state management, particle/burst effects)
SVG (chibi mascot and icons)
Web Audio API (procedural reward chimes)
🗺️ Roadmap Ideas
[ ] Export/import JSON backups for quests and progress
[ ] Recurring quest templates (daily, weekdays, weekly)
[ ] Theme switcher (Sakura Day, Midnight Neon, Pastel Shrine)
[ ] Keyboard shortcuts for quick quest entry and month navigation
📄 License

MIT License — feel free to fork, customize, and share.
