# Crash Alert SOS & Triage Dashboard (Prototype)

> **Hackathon Prototype Disclaimer:** Simulated emergency alert for Road Safety Hackathon 2027. Does **not** dispatch real ambulances. For real emergencies, call **112**.

## 1. Theme and Problem
- **Theme:** Theme 03 — Emergency Care that Saves Crash Victims
- **Problem:** In India, crash severity reached 36.3 deaths per 100 accidents in 2024 (up from 21.6 in 2005). Delays in sharing accurate crash locations and injury context slow down triage and response.

## 2. Solution Overview
A zero-install web proof-of-concept with two views:
- **SOS Alert Page (`index.html`):** Lets a bystander select context tags (`Two-wheeler`, `Car`, `Multiple victims`, `Severe bleeding`), triggers a 3-second cancellable countdown, and sends GPS coordinates + accuracy radius.
- **Responder Triage Dashboard (`dashboard.html`):** Displays live alerts on a map with accuracy circles, server-synced elapsed timestamps, and triage status toggles (`Pending`, `Ambulance Dispatched`, `Resolved`).

## 3. How It Works
1. Browser Geolocation API captures latitude, longitude, and horizontal accuracy over HTTPS.
2. Client pushes the alert payload (`lat`, `lng`, `accuracy`, `tags`, `status: "Pending"`, `createdAt: serverTimestamp()`) to Firebase Realtime Database under `/alerts`.
3. The dashboard subscribes via `onValue`, offsets local clock drift using `.info/serverTimeOffset`, renders Leaflet markers + accuracy circles, and updates alert status via `update`.

## 4. Setup and Run
1. Create a Firebase project and enable **Realtime Database** (note: test-mode rules are for PoC only; production requires authentication and strict rules).
2. Copy the web `firebaseConfig` object into `index.html` and `dashboard.html`.
3. Host over **HTTPS** (required by browsers for mobile Geolocation), e.g., Netlify or GitHub Pages.
   - Live prototype: `https://tangerine-gaufre-c48e45.netlify.app/`
   - Dashboard: `https://tangerine-gaufre-c48e45.netlify.app/dashboard`

## 5. Data or Components
- **Frontend:** Static HTML/CSS/JS modules (`index.html`, `dashboard.html`)
- **Backend / Sync:** Firebase Realtime Database (`crash-alert-poc`)
- **Mapping:** Leaflet.js + OpenStreetMap tiles

## 6. Results
- **Tested flow:** Verified end-to-end SOS submission and live dashboard updates in Incognito across multiple test alerts (e.g., `28.57139, 77.44560` ±202m, `28.57200, 77.44604` ±107m, `28.57207, 77.44539` ±32m) and status transitions (`Pending` → `Ambulance Dispatched` → `Resolved`).
- **Where it fails / limitations:**
  - Requires HTTPS, GPS/location permission, and active data connectivity.
  - Accuracy degrades indoors, under heavy tree cover, or in rural dead zones (observed spread up to ±202m in testing).
  - Open test-mode database rules are unsafe for production.
  - **Future scope:** SMS/USSD fallback, authenticated responder roles, hospital/ambulance routing, and automated crash detection integration.

## 7. Demo and Pitch Links
- **Demo Video (≤ 2 min):** `PASTE_DEMO_VIDEO_LINK`
- **Pitch Deck (novelty first):** `PASTE_PITCH_DECK_LINK`

## 8. Team
- **Omisha Jaiswal** — Prototype architecture, Firebase/Leaflet integration, deployment, and documentation *(add co-members & roles if applicable)*.
