# FocusFlow

> A gamified habit tracker, Pomodoro focus economy, SQLite/Express REST API, and Manifest V3 Chrome blocker extension — paired with a space-exploration landing page.

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Backend-Express%20%2B%20SQLite3-339933?logo=node.js&logoColor=white)](https://expressjs.com/)
[![Chrome Extension](https://img.shields.io/badge/Extension-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/extensions/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Created by Chandrajit Biswas**

---

## Features

- **Habit & Focus Economy Dashboard (`focusflow.html`)** — Track daily habits, complete 25-minute Pomodoro sessions to earn Focus Credits and XP, level up, and spend credits on timed unlocks.
- **Local-First, Offline-Capable PWA** — Works offline via `localStorage` and a service worker (`sw.js`), with optional cloud sync to the Express/SQLite backend.
- **Chrome Blocker Extension (Manifest V3)** — Uses `declarativeNetRequest` to intercept distracting sites (`youtube.com`, `instagram.com`, `facebook.com`, `twitter.com`, `x.com`, `tiktok.com`, `reddit.com`) and redirect to `blocked.html` unless unlocked with earned credits.
- **REST API Backend (`focusflow/backend/`)** — Node.js + Express + SQLite3 API with bcrypt password hashing, JWT authentication, habit/focus endpoints, unlock scheduling, and transaction audit logs.
- **Cinematic Landing Page (`index.html`)** — React + Tailwind CSS + Framer Motion landing page bundled alongside the dashboard via Vite multi-page routing.

---

## Architecture

```mermaid
flowchart LR
  subgraph Web["Vite Multi-Page Client"]
    LAND["src/landing/ (index.html)"]
    DASH["src/dashboard/ (focusflow.html)"]
    LS[("localStorage + sw.js")]
  end

  subgraph Ext["Chrome Extension (Manifest V3)"]
    CS["content.js (FOCUSFLOW_SYNC)"]
    ST[("chrome.storage.local")]
    BG["background.js (1m Alarm + DNR)"]
    BLK["blocked.html"]
  end

  subgraph API["Backend (optional sync)"]
    SRV["backend/server.js (Express :5000)"]
    DB[("focusflow.db (SQLite3)")]
  end

  DASH <--> LS
  DASH -->|"postMessage / storage"| CS --> ST --> BG
  BG -->|"redirects blocked sites"| BLK
  DASH <-->|"JWT REST API"| SRV
  BG -->|"GET /api/rewards/active"| SRV
  SRV <--> DB
```

---

## Project Structure

```text
.
├── LICENSE                         # Root MIT License
├── README.md                       # Repository documentation
└── focusflow/
    ├── .github/workflows/deploy.yml # GitHub Pages auto-deployment workflow
    ├── backend/                    # Express + SQLite3 REST API server
    │   ├── server.js               # Auth, habits, focus, rewards & audit routes
    │   ├── package.json
    │   └── README.md               # Detailed API endpoint reference
    ├── extension/                  # Chrome Blocker Extension (Manifest V3)
    │   ├── manifest.json           # Permissions & host rules
    │   ├── background.js           # Service worker enforcing declarativeNetRequest rules
    │   ├── content.js              # Syncs unlocks with the web dashboard
    │   └── blocked.html            # Block overlay page
    ├── src/
    │   ├── index.css               # Tailwind & glassmorphism styles
    │   ├── landing/                # Space exploration landing page app
    │   └── dashboard/              # FocusFlow habit & Pomodoro client app
    ├── index.html                  # Entrypoint for landing page
    ├── focusflow.html              # Entrypoint for FocusFlow dashboard
    ├── manifest.json               # PWA manifest
    ├── sw.js                       # Offline caching service worker
    ├── vite.config.js              # Multi-page Vite config
    └── package.json
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Chandrajitbiswascloud/focusflow.git
cd focusflow/focusflow
```

### 2. Run the Frontend (Vite Dev Server)

```bash
npm install
npm run dev
```

- **Landing Page:** `http://localhost:5173/`
- **FocusFlow Dashboard:** `http://localhost:5173/focusflow.html`

Build for production with:

```bash
npm run build
```

### 3. Run the Backend API (Optional Cloud Sync)

```bash
cd backend
npm install
npm start
```

The server automatically initializes `focusflow.db` (SQLite3) and listens on `http://localhost:5000`. See [`focusflow/backend/README.md`](focusflow/backend/README.md) for the full REST API reference.

### 4. Load the Chrome Blocker Extension

1. Open `chrome://extensions/` in Google Chrome (or any Chromium browser).
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select the `focusflow/extension/` folder.
4. *(Optional, for local `file://` testing)* Open **Details** on the extension card and toggle **Allow access to file URLs**.

---

## Key Backend Endpoints

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | No | Register account and seed default habits |
| `POST` | `/api/auth/login` | No | Authenticate and receive a JWT |
| `GET` | `/api/auth/me` | Yes | Fetch profile, level, XP, and credits |
| `GET` / `POST` | `/api/habits` | Yes | List or create habits |
| `POST` | `/api/habits/:id/complete` | Yes | Toggle habit completion and update credits/XP |
| `POST` | `/api/focus/complete` | Yes | Claim credits/XP for a completed Pomodoro session |
| `GET` | `/api/rewards/active` | Yes | List active site unlock expirations |
| `POST` | `/api/rewards/unlock` | Yes | Spend credits to temporarily unlock a blocked site |
| `GET` | `/api/transactions` | Yes | Retrieve credit earning and spending history |

---

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
