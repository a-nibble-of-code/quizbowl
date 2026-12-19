# 🏆 Family Quiz Bowl Game Show

An interactive, TV-friendly **elementary trivia game show** built as a single-file web application (`familyqb.html`) — no build step, server, or bundler required. Launch it on your living room TV with built-in teams, test player mode in split-screen right inside your browser, or hook up Firebase for live **Blooket-style** phone buzzers!

## ✨ Features

### 📺 Host View

* **Room Code Lobby:** Generates a 6-character room code and a one-click **Copy Player Link** button. You can also click **Start Game** immediately with 0 remote players to spin up default TV-only teams.

* **Two Full Rounds + Final Bonus Round:**

  * **Round 1** (standard points: 100-500) and **Round 2** (double points: 200-1000) deal completely separate 5-category boards and remember played tiles when switching between rounds.

  * **Final Bonus Round** supports custom team wagers (up to a team's score, or 500 pts if lower), a 45-second timer, and answer reveal.

* **Scaling Countdown Timer:** Automatically gives harder questions less time, with a color-shifting urgency bar (green -> amber -> red), pause/resume, and reset controls.

* **Complete Host Control:** Reveal/hide answers, mark **No Team Got It** (marks tile played and rotates turn), manually adjust scores (`+100` / `-100`), rename or remove teams, add extra local teams, pass the picker turn manually, mute/unmute audio, shuffle rounds on the fly, or end early to jump to the podium.

* **180+ Built-In Elementary Questions + Custom Editor:**

  * 6 built-in categories (**Science & Space**, **Pop Culture & Fun**, **World & Geography**, **Math & Logic**, **Animals & Nature**, **Reading & History**) with 30 questions each (6 per difficulty tier), plus **10 Final Bonus questions**.

  * **Edit Qs** lets you add and delete your own family trivia saved in `localStorage` (custom questions are prioritized so they appear frequently).

### 📱 Player / Team View (Phones, Tablets & Split-Screen)

* **Join Lobby:** Enter the 6-character room code (or open a `?code=XXXXXX` link), choose a team name, and pick from **10 emojis** and **8 team colors**.

* **Active Tile Picker:** The team that starts (chosen randomly) or answers correctly picks the next tile directly from a mobile board that displays all category headers and remaining open tiles.

* **Synced 3-2-1-GO! Countdown & Live Buzzers:** Questions appear after the countdown with a timestamp-synced timer. First team to tap **BUZZ IN!** pauses the timer and locks out everyone else until the host judges the answer.

* **Wrong-Answer Lockout:** Teams that buzz in and miss are locked out for the rest of that question while the timer resumes so other teams can steal.

* **Live Team Stats & Leaderboard:** Players track their real-time **Score**, **Rank**, **Accuracy %**, **Correct/Wrong counts**, **Win Streak**, and live rankings.

### 🎉 Game-Show Effects & Audio

* Synthesized **Web Audio API** sound effects (no external audio files needed) with ascending chimes that scale with win streaks, buzzer tones, countdown beeps, and wrong-answer buzzes.

* Confetti bursts, floating `+pts` / `-penalty` popups, glowing streak badges (`2x` and up), screen shake + red edge flash on misses, and a celebratory **Final Podium** with medals (`🥇🥈🥉`), accuracy stats, best streak, tie detection, and **Play Again (Same Teams)**.

* Custom in-app confirmation modal and toast notifications (zero browser `alert()` / `confirm()` popups).

## 🎮 Scoring & Timers

| Base Tier | Round 1 | Round 2 (2x) | Timer | Wrong-Answer Penalty (-50%) | 
| ----- | ----- | ----- | ----- | ----- | 
| Easy | 100 pts | 200 pts | **25s** | \-50 pts / -100 pts | 
| Medium-Easy | 200 pts | 400 pts | **20s** | \-100 pts / -200 pts | 
| Medium | 300 pts | 600 pts | **15s** | \-150 pts / -300 pts | 
| Hard | 400 pts | 800 pts | **12s** | \-200 pts / -400 pts | 
| Expert | 500 pts | 1000 pts | **10s** | \-250 pts / -500 pts | 
| **Final Bonus** | Wager | Wager | **45s** | \-Wager | 

> **Note:** When the timer reaches `0s`, buzzers automatically lock and show **"Time's Up!"** on all screens. If a team answers wrong, the question stays open and the timer resumes (minimum `3s`).

## 🚀 Quick Start

### Option 1: Single TV or Same-Browser Split-Screen (No Setup)

1. Download or clone this repository.

2. Open `family_quiz_bowl_app.html` in any modern browser (Chrome, Edge, Safari, Firefox).

3. Click **Host Game (TV Screen)**.

   * **Playing on one TV?** Click **Start Game** right away to play with built-in local teams (`Team 1`, `Team 2`, or click **Add Team**).

   * **Testing multiplayer locally?** Open the same file in a second tab or split-screen window, enter the TV's 6-character code, and click **Join Lobby**. Without Firebase configured, the app automatically falls back to the browser's `BroadcastChannel` API (`fqb_sync_channel`) for real-time same-browser sync!

### Option 2: Cross-Device Multiplayer (Phones + TV via Firebase)

`BroadcastChannel` only connects tabs inside the **same browser on the same device**. To connect separate phones and tablets over the internet:

1. Create a free project in the [Firebase Console](https://console.firebase.google.com/).

2. Enable **Authentication -> Anonymous** sign-in.

3. Enable **Cloud Firestore** and configure security rules for your room path:

   ```
   artifacts/{appId}/public/data/quiz_rooms/{roomCode}
   
   ```

   *(For a casual home game night, allow authenticated read/write access on that collection.)*

4. Provide your Firebase config before the module script initializes by defining `window.__firebase_config` (or passing it base64-encoded via URL query parameter `?fbc=<base64-json>&aid=<appId>`).

   * When Firebase config is active, clicking **Copy Player Link** in the host lobby automatically embeds the URL-encoded `fbc` and `aid` parameters so players can join right from their phones.

> **Security Tip:** Never commit private admin credentials to a public GitHub repository. Standard Firebase web configs are intended for client use, so protect your Firestore database with appropriate Security Rules and restrict your API key to your GitHub Pages domain in Google Cloud Console.

### Option 3: Host on GitHub Pages

1. Push your files to a GitHub repository (optionally rename or copy `family_quiz_bowl_app.html` to `index.html` if you want it at the root URL).

2. Go to **Settings -> Pages**.

3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.

4. Open your live site URL on your TV browser!

## ⌨️ Host Keyboard Shortcuts

While hosting a question card:

| Key | Action | 
| ----- | ----- | 
| `Space` | Pause / Resume the countdown timer | 
| `R` | Reveal / Hide the correct answer | 
| `Esc` | Close active modal (keeps the tile open if closing a question card) | 

## 🗂️ Repository Structure

```
.
├── family_quiz_bowl.html       # static slide-deck version
└── README.md                   # Project documentation

```

### Browser Storage Keys (`localStorage`)

* `fqb_custom_qs` — Saved custom family trivia questions (`[{ cat, pts, q, a }]`).

* `fqb_title` / `fqb_subtitle` — Custom persisted header metadata (when present).

## 🛠️ Built With

* **HTML5 / CSS3 / Vanilla JavaScript** (single-file architecture)

* [**Tailwind CSS**](https://tailwindcss.com/) (CDN)

* [**Font Awesome 6.5.1**](https://fontawesome.com/) (CDN)

* [**Google Fonts**](https://fonts.google.com/) (`Fredoka` & `Inter`)

* **Web Audio API** for procedural sound effects

* **BroadcastChannel API** for zero-config local/split-screen sync

* [**Firebase v11.6.1**](https://firebase.google.com/) (optional Auth + Firestore) for cross-device multiplayer

## 📝 Customization Ideas

* **Add more categories or questions:** Edit `QUESTION_BANK` and `FINAL_BONUS_BANK` directly inside `familyqb.html` — new questions automatically shuffle into both rounds.

* **Adjust timer difficulty:** Modify `TIMER_BY_BASE_POINTS` (`{ 100: 25, 200: 20, 300: 15, 400: 12, 500: 10 }`).

* **Tweak wrong-answer penalties:** Change `Math.round(activeTile.pts * 0.5)` inside `scoreTeam()` and `openQuestionModalUI()`.

* **Add custom team icons or colors:** Update the `TEAM_EMOJIS` and `TEAM_COLORS` arrays.

## 📄 License

This project is open for personal and family use. 