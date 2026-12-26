<div align="center">

<img src="./assets/banner.png" alt="KINETIK — Every Rep Moves You Forward" width="100%" />

<br />

[![Live Demo](https://img.shields.io/badge/LIVE_APP-Open_in_Browser-B7FF00?style=for-the-badge&logo=vercel&logoColor=101800)](https://YOUR-VERCEL-LINK.vercel.app)
[![Zero Login](https://img.shields.io/badge/ACCESS-No_Login_·_No_Install-151F16?style=for-the-badge&labelColor=0E1410&color=B7FF00)](./index.html)
[![Zero API Keys](https://img.shields.io/badge/PRIVACY-Zero_API_Keys_·_100%25_Local-151F16?style=for-the-badge&labelColor=0E1410&color=F4F7F2)](./index.html)
[![Mobile First](https://img.shields.io/badge/VIEWPORT-Mobile_Only_390×844-151F16?style=for-the-badge&labelColor=0E1410&color=A4AEA5)](./index.html)
[![License: MIT](https://img.shields.io/badge/LICENSE-MIT-151F16?style=for-the-badge&labelColor=0E1410&color=B7FF00)](./LICENSE)

<br />

> ### *"Starting is easy. Staying consistent is hard."*
> **KINETIK** is a zero-guilt, multiplayer beginner fitness companion where **every rep moves you forward** — turning intimidating solo workouts into playful 3D co-op rituals with friends.

</div>

---

## Why KINETIK Exists

Most fitness apps punish beginners: miss two days, lose your streak, sink to the bottom of a leaderboard, and quit. Research shows **50% of non-members find gyms intimidating**, **~40% worry about doing movements wrong**, and manual calorie tracking collapses from **5.4 to 1.4 days/week** by week 12.

**KINETIK flips the script** around four core questions:

| Core Question | How KINETIK Solves It |
| :--- | :--- |
| **Consistency** *(Day 2, Day 7 & Missed Days)* | **Anti-Streak Hover Mode** never resets progress to zero. Tapping **"Not today"** launches the **AI Workout Haggler**, shrinking any workout down to a 30–90 second guilt-free micro-win. |
| **Fun** *(Looking Forward to Moving)* | **DOMINO 3D** stacks every rep as a glowing marble-run tile; **LOOP** turns your squad's reps into a live 16-step Web Audio beatbox track; **CHAPTER** unlocks a branching sci-fi story with reps. |
| **Friends** *(Better Than a Group Chat)* | Donate **5 Rescue Reps** or a **Mercy Card (-50% target)** to pull a busy friend out of Hover Mode, pace alongside Diya's **3D Ghost Silhouette**, and collectively **Crack the 3D Mystery Vault**. |
| **Gen Z Virality** *(Why Share It?)* | Export a dark-and-lime **Squad Sweat Receipt PNG** (*"Squad lifted 1.8 Auto-Rickshaws · Zero Guilt Penalties"*) built natively for Instagram Stories and WhatsApp Status. |

---

## System Architecture

<div align="center">
  <img src="./assets/architecture.png" alt="KINETIK 4-Tab Architecture" width="100%" />
</div>

<br />

### Signature Modules Inside the 4 Tabs

* **01 · FLOW (Zero-Guilt Daily Start)**
  * **Energy Morph Slider (`15%–100%`)** — morphs today's routine in real time from a 90-second desk/shoulder reset to a full-body boost.
  * **AI Workout Haggler (`Not today`)** — witty excuse-aware negotiation with a literal `Haggle Easier (-50%)` button.
  * **Live Space Crowd Checker** — removes gym anxiety by highlighting quiet beginner spots (hostel corner, rooftop, gym).
  * **Scroll Tax & CHAPTER: Sector 09** — converts doomscrolling into 60-second counter-moves and lets friends vote on sci-fi story branches using reps.
  * **Fast Set Logger, Rite Multi-Mode Timer, Sports Watch HUD, Circuit TV & Offline AI Coach** — complete offline training toolkit with body-scaled fair effort scoring, persistent per-exercise notes, and shareable routine codes.
* **02 · FORM 3D (Precision 3D Biomechanics Coach)**
  * **Sculpted 3D Human + Analytic 2-Bone IK Engine** — zero-dependency native HTML5 3D projection with articulated 5-finger hands, floor hand/foot placement pads, width ruler, and live joint angle protractor arcs.
  * **Exact Form vs. Common Mistake Morph** — compare proper `45°` elbow tuck and neutral spine against common beginner errors (`86°` flare, hip sag, knee valgus) across 5 camera presets including **Hands Close-Up**.
  * **36+ Offline Exercise Vault + Custom Movement Builder** — filter by muscle/place, swap similar movements in 1 tap, track independent PRs across the **Variation Ladder**, and train beside **Diya's Ghost Pacer**.
* **03 · PLAY (Kinetic Arcade & Offline Pro Tools)**
  * **DOMINO 3D Marble Run** — every rep drops a permanent kinetic tile; drop the marble to hear escalating pentatonic Web Audio chimes.
  * **LOOP Squad Body Beatboxer** — 4-instrument interactive sequencer with live 3D equalizer bars and BPM control.
  * **Offline Pro Tools** — visual 3D Olympic Barbell Plate Loader (`20/15/10kg` bars), Multi-RM Estimator (`1RM/5RM/8RM/10RM`), 12-week Consistency Heatmap, Unlockable Deeds, Steady-Pace Body Stats sparkline, and CSV/JSON Export & Restore.
* **04 · SQUAD (Co-Op Social Rituals)**
  * **Crack-the-Vault 3D Mystery Cube & 3D Champion Medal** — starts at `88/100` so evaluators can crack the vault open in seconds.
  * **Hover Mode Roster** — donate **Rescue Reps** or send a **Mercy Card** to support friends during busy exam/work weeks.
  * **No-Numbers Indian Fuel & Hydration Check** — parses everyday home meals (*"2 rotis, rajma, curd"*) into a gentle Protein/Energy/Hydration battery with zero calorie guilt and zero medical claims.
  * **Downloadable Squad Sweat Receipt PNG** — 1-tap canvas renderer for social sharing.

---

## Exact Design System

<div align="center">
  <img src="./assets/design-system.png" alt="KINETIK Design Tokens" width="100%" />
</div>

* **Mobile-Only Shell:** Framed at `390×844` on desktop browsers and seamlessly full-bleed on mobile devices — no installation or APK required.
* **One Clear Main Action:** Full-width `#B7FF00` primary CTA (`#101800` text, `14px` corners) paired with a low-pressure dark secondary action (`Not today`) and a floating frosted-glass bottom navigation bar.

---

## Zero-Dependency Tech Stack & Privacy

| Layer | Technology | Why It Matters |
| :--- | :--- | :--- |
| **Core App** | Single-file HTML5, CSS3 & Vanilla ES6 (`index.html`) | Boots in `< 20ms`, zero bundler failures, easy to explain and modify live |
| **3D Graphics & IK** | Custom HiDPI HTML5 2D→3D Perspective Projection + Analytic 2-Bone IK | Guaranteed rendering on every device/browser without WebGL context loss |
| **Live Audio Engine** | Native Browser Web Audio API + Web Speech API | Real-time beat synthesis, pentatonic marble chimes & voice form cues with zero MP3 assets |
| **Persistence** | Browser `localStorage` + Client-Side CSV/JSON Export | 100% offline-ready, zero backend, **zero API keys**, zero user tracking |

> **Safety & Privacy Guarantee:** KINETIK contains **zero API keys**, **zero passwords**, **zero real personal data**, and **zero medical or extreme-diet claims**.

---

## Quick Start & 1-Click Deployment

### Run Locally
```bash
# Clone the repository
git clone https://github.com/saivaibhavtamiri1306/kinetik-fitness-app.git
cd kinetik-fitness-app

# Open index.html directly in any browser — no npm install or API keys required!
```

### Deploy to Vercel (Zero Config)
1. Push this repository to GitHub.
2. Import the repository at [vercel.com/new](https://vercel.com/new).
3. Leave **Framework Preset = `Other`**, **Build Command = empty**, **Output Directory = `.`**, and **Environment Variables = none needed**.
4. Click **Deploy** — live in under 20 seconds!

---

## Project Structure

```text
KINETIK/
├── index.html               # Complete mobile-only 3D social fitness web app
├── vercel.json              # Static deployment & clean header configuration
├── README.md                # Visual product documentation & setup guide
├── LICENSE                  # MIT License
├── .gitignore               # Standard ignore rules
└── assets/
    ├── banner.png           # Hero showcase banner
    ├── architecture.png     # 4-tab system architecture diagram
    └── design-system.png    # Exact dark-obsidian & lime token sheet
```

---

## Credits & Open-Source Inspiration

* Offline-first training ergonomics and modular tools inspired by open-source community fitness projects including **GymMane**, **Ironvellum**, **AnotaGym**, **Rite**, and **RepDB**.
* Typography uses **Manrope** via Google Fonts (SIL Open Font License).
* Built cleanly from scratch for the **SKG Real Estate Developers LLP — AI Product Development & Agentic AI Internship (Round 2 Challenge)**.

<div align="center">
  <br />
  <sub>Crafted with care by <strong>T. Sai Vaibhav</strong> · <em>Every rep moves you forward.</em></sub>
</div>
