# <img src="images/icon.png" width="34" height="34" alt="DOS Icon" valign="middle" style="vertical-align: middle; border-radius: 6px;" /> DOS — 1v1 Tabletop Card Arena

<p align="left">
  <img src="https://img.shields.io/badge/MULTIPLAYER-ONLINE_1v1_%26_PASS_%26_PLAY-10B981?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPGNpcmNsZSBjeD0iOSIgY3k9IjgiIHI9IjMuNSIvPjxwYXRoIGQ9Ik0yIDIwYTcgNiAwIDAgMSAxNCAwSDJ6Ii8%2BPGNpcmNsZSBjeD0iMTYuNSIgY3k9IjkiIHI9IjIuNyIvPjxwYXRoIGQ9Ik0xNy4zIDIwSDIyYTUuNSA1IDAgMCAwLTUuNy01Yy45IDEuNCAxLjEgMy4xIDEgNXoiLz48L3N2Zz4=" alt="Multiplayer" />
  <img src="https://img.shields.io/badge/THEME-LIQUID_GLASS_%26_CASINO_FELT-007ACC?style=for-the-badge&logo=snowflake&logoColor=white" alt="Theme" />
  <img src="https://img.shields.io/badge/PLATFORM-WEB_%2F_HTML5_%26_CSS3-73A800?style=for-the-badge&logo=html5&logoColor=white" alt="Platform" />
  <img src="https://img.shields.io/badge/AUDIO-PROCEDURAL_WEB_AUDIO-E65C00?style=for-the-badge&logo=soundcharts&logoColor=white" alt="Audio" />
  <img src="https://img.shields.io/badge/BOT_AI-CASUAL_%7C_SMART_%7C_RUTHLESS-7C3AED?style=for-the-badge&logo=probot&logoColor=white" alt="Bot AI" />
</p>

An authentic, modern web recreation of the official **DOS** card game (the sequel to UNO), designed as an interactive 1v1 arena featuring **Online 1v1 Multiplayer**, **Local Pass & Play**, intelligent **Bot AI**, procedural Web Audio sound synthesis, a custom theme engine, and a tactile tabletop experience.

Made with ❤️ by **Antigravity** & **SohamRoy20**.

---

## 🎮 How to Play DOS

### 🎯 Objective
Be the first player to empty your hand. In **200-pt Match Mode**, the winner of each round scores points for all cards remaining in the opponent's hand until someone reaches 200 points.

### 🃏 Matching the Center Row
The Center Row starts with **2 piles**. On your turn, you can match one or multiple piles (each center card can be matched at most once per turn):
- **Single Match**: Play **1 card** from your hand matching the *number* of a Center Row card (any color).
- **Double Match**: Play **2 cards** from your hand whose numbers *add up* to the Center Row card's number (e.g. $3 + 4 = 7$).
- **If No Match Possible**: Click the **Draw Pile** to draw 1 card. You may immediately match with it if eligible, or click **End Turn**.

### ✨ Color Match Bonuses
- **Single Color Match**: If your played card also matches the center card's *color*, you earn a bonus! At the end of your turn, discard **1 extra card** from your hand into the Center Row.
- **Double Color Match**: If *both* cards in a double match share the center card's *color*, you place **1 extra card** into the Center Row **AND** your opponent draws a **+1 penalty card**!

### 🌈 Special Wild Cards
- **Wild # (Colored)**: Counts as any number ($1\text{--}10$) in its specific card color (worth 20 points). An interactive value selector allows choosing its value when placed in the Center Row.
- **Wild DOS (Multi-Color 2)**: Counts as the number **2** in *any* color, automatically triggering Color Match Bonuses! (worth 50 points).

### 🚨 Calling "DOS!"
When you are down to **2 cards** in your hand, you **must** press the glowing **DOS!** button before ending your turn. If you forget, your opponent (Bot or human player) can catch you for a **+2 card penalty**! Watch closely: if your opponent forgets to shout DOS, click **Catch! (+2)** to penalize them!

---

## 🚀 Key Features

- **🌐 Multiplayer (Online 1v1 & Pass & Play)**:
  - **Online 1v1 (Peer-to-Peer WebRTC)**: Play live with a friend on any device with no backend required (powered by PeerJS).
    - **Room Codes & Invite Links**: Host a private room to get a 6-character Room Code and a one-click shareable `?room=CODE` invite link that auto-connects friends.
    - **Host-Authoritative Fair Sync**: Hidden hands stay private—only your own hand and the opponent's card count are synced, along with live staged matches, Wild `#` prompts, `DOS!` / `Catch!` races, and round scoring.
    - **Lobby & Room Controls**: Custom player nicknames, live connection status pill, and **Cancel Lobby / Leave Room** controls at any time.
  - **Pass & Play (Local 2-Player)**: Play head-to-head on a single screen with an automatic hand-privacy curtain between turns so neither player can peek.

- **🤖 3-Tier Bot Intelligence (`vs Bot`)**:
  - **Casual** *(Default)*: Relaxed playstyle, occasionally misses optimal double matches or forgets to call DOS.
  - **Smart**: Calculates optimal point reductions and maximizes single and double color match bonuses.
  - **Ruthless**: Aggressive minimax point-denial, forces maximum draw penalties, and catches missed DOS shouts instantly.

- **🎨 Dynamic Table Theme & Button Engine**:
  - Switch between **10 curated table backgrounds**:
    - <img src="images/swatch-emerald.svg" width="12" height="12" alt="" valign="middle" /> **Emerald Felt** *(Classic Casino Felt)*
    - <img src="images/swatch-liquid-glass.svg" width="12" height="12" alt="" valign="middle" /> **Liquid Glass** *(Apple-style Liquid Glass following iOS 26 / macOS 26 HIG: two-layer content-vs-chrome hierarchy, specular top sheen, directional bevel rims, live SVG edge refraction via `js/refraction.js`, elevated opaque card zones, capsule controls, and accessibility fallbacks)*
    - ❄️ **Snowdust** *(Interactive winter snow globe powered by [`snowdust`](https://github.com/neetikapaliwal98/snowdust) — drifting snowflakes, bottom snow pile-up, mouse-shake swirl, **Shake Snow** button, and frosted alpine UI)*
    - <img src="images/swatch-midnight.svg" width="12" height="12" alt="" valign="middle" /> **Midnight Blue**
    - <img src="images/swatch-crimson.svg" width="12" height="12" alt="" valign="middle" /> **Royal Crimson**
    - <img src="images/swatch-amethyst.svg" width="12" height="12" alt="" valign="middle" /> **Deep Amethyst**
    - <img src="images/swatch-charcoal.svg" width="12" height="12" alt="" valign="middle" /> **Charcoal Slate**
    - <img src="images/swatch-amber.svg" width="12" height="12" alt="" valign="middle" /> **Warm Mahogany**
    - <img src="images/swatch-ocean.svg" width="12" height="12" alt="" valign="middle" /> **Teal Ocean**
    - <img src="images/swatch-pitch-black.svg" width="12" height="12" alt="" valign="middle" /> **OLED Black**
  - **Custom Color Support**: Visual color picker + hex/name text box (`#0F3B2E`, `teal`, `navy`) with automatic shade derivation.
  - **Dynamic Theme-Matched UI & Typography**: Action buttons (`New Game`, `End Turn`, `Next Round`), topbar dropdown menus (`Mode`, `Bot`, `Goal`, `Background`), Rules modal, Lobby Chat, and scrollbars share Apple-style capsule/rounded corners and SF/Inter system typography while adopting colors matching the active theme.
  - **Persistence**: Remembers your preferred background theme, difficulty, and sound settings in `localStorage`.

- **🔊 Pure Web Audio Synth**:
  - Zero external `.mp3` or `.wav` dependencies.
  - Procedurally generated sound effects for card clicks, matches, color bonuses, draws, penalties, and victory fanfares.
  - Toggle sound on/off anytime with the topbar audio control.

- **📱 Responsive & Tactile UI**:
  - Card hover animations, selection indicators, staged match undo (`↩ Undo`), and hand sorting (`Sort by Color` & `Sort by Number`).
  - Fluid mobile and desktop layout with touch-friendly interaction.

---

## 📂 Project Structure

```
uno-dos-ai/
├── index.html            # Main game markup and UI layout
├── README.md             # Project documentation and rules
├── css/
│   └── styles.css        # Responsive styling, glassmorphism, animations, theme tokens
├── js/
│   ├── game.js           # Core DOS engine, Online 1v1 (PeerJS), Pass & Play, Bot AI, Web Audio synth
│   └── refraction.js     # Liquid Glass SVG displacement rim refraction engine
└── images/
    ├── favicon.ico       # Standard browser favicon
    ├── favicon.png       # PNG favicon
    ├── icon.png          # High-resolution app & touch icon (1024x1024)
    ├── icon.jpg          # Original icon artwork
    ├── uno-dos-logo.png  # Transparent header brand logo
    └── ...               # Additional game artwork and promotional banners
```
