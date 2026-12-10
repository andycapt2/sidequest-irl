# SideQuest IRL

A lightweight, local-first Progressive Web App (PWA) that turns everyday life into fun, real-world micro-adventures. Built with zero external dependencies so it runs instantaneously on both phones and desktops.

## Features
- **Quest Generator:** Filter real-world side quests by available time (`15 Mins`, `1 Hour`, `Half-Day`) and mood (`Explore`, `Creative`, `Social`, `Home`).
- **Built-in Countdown Timer:** Start, pause, and reset timers directly inside active quests.
- **RPG Progression & Stamp Book:** Earn XP, rank up from *Wanderer* to *Legend of the Realm*, and log completed adventures locally.
- **Custom Side Quests:** Add your own ideas to your personal adventure deck.
- **Offline PWA Support:** Includes `manifest.json` and a Service Worker (`sw.js`) so you can install it to your phone's home screen or desktop.
- **Cross-Device JSON Sync:** Export and import your progress as a portable `.json` file with zero accounts or cloud lock-in.

## Deploy to GitHub Pages
1. Create a new public or private repository on GitHub (e.g., `sidequest-irl`).
2. Upload all files from this folder (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`, `.gitignore`) to the root of your repository.
3. Open your repository **Settings -> Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
5. Your app will be live at `https://<your-username>.github.io/sidequest-irl/`.
