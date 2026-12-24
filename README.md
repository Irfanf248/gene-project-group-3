# Block TAU (E0) Smart Navigator — IIUM Kulliyyah of Engineering

**GENE 4301 (Engineering Ethics, Safety and Sustainability) · University Social Responsibility (USR) Project — Group 3**

A lightweight, mobile-friendly, zero-download web application providing **4-floor interactive 2D navigation (Levels 1–4)**, a **searchable lecturer & room directory**, **real front-door landmark photos**, **live GPS geofencing**, **barrier-free OKU lift routing**, and **trilingual support (English · Bahasa Melayu · العربية)** for **Block TAU (E0), Kulliyyah of Engineering (KOE), International Islamic University Malaysia (IIUM)**.

---

## Live Links

- **Smart Navigator Web App (Vercel):** https://naviappkoee0.vercel.app/
- **Printable A4 "You Are Here" QR Boards (6 Lobbies, L1–L4):** https://naviappkoee0.vercel.app/qr-boards.html
- **GitHub Pages Mirror:** https://irfanf248.github.io/gene-project-group-3/
- **Modular Room & Lecturer Database:** [`rooms-data.json`](./rooms-data.json) *(159 mapped locations across Levels 1–4)*

---

## Key Features (Driven by Stakeholder Survey, *n* = 35)

- **Complete 4-Floor Interactive Map (`L1` · `L2` · `L3` · `L4`) & Slide-Out Directory:**
  - Full-screen map on both desktop and mobile — click **`☰ Directory`** anytime to search and filter all 152 locations.
  - **Level 1 (Ground):** Lecture Theatre 1 & 2 (LT1/LT2), INHART, Main Foyer & Reception (Gate 1), Control Room (MFAP), Robotics & Automation Lab (`1-003`), Tool & Die Lab (`1-004`), Mechanical IoT Lab (`1-048`), Thermal Science Labs, I.C. Engine Room, CIM Lab (`E0-1-007`), Production Lab (`E0-1-010`), Materials Testing (`1-42`) & Materials Labs (`1-31`), Rooms `E0-1-09`–`E0-1-22` (`TAU LR 4` / HSE Operation Room), Central Gazebo, **Gates 1–9**, and **36 real front-door & lab board photos**.
  - **Level 2:** **Male & Female Musolla (Surau, `2-047`/`2-049`)**, **Dept. of Mechanical & Aerospace Engineering (MAE `2-96`)**, **Dept. of Manufacturing & Material Engineering (MME `2-115` & CTSSR)**, **Finance Department (FZ1)**, **LeaDS Office**, **8 named NE Lecturer Offices (`2-003`–`2-018`) with official emails & door photos**, Postgraduate Common Rooms (`PGCRS E0`), Metrology Lab (`2-80`), Machine Vision Lab (`2-87`), Metallography Lab (`2-130`), Electromechanical System Lab (`2-124`), Industrial Lab (`2-053`), `TAU LR 9` (`2-85`), and **25 real front-door photos**.
  - **Level 3:** Engineering Labs (GPCL `3-192`, Software Engineering `3-200`, Multimedia `3-189`, Basic Circuits `3-186`, Analog Electronics `3-177`, Digital System `3-217`, Control System Lab 1 & 2, Mechatronics System Design `3-235`, Instrumentation `3-155`, Biomechatronics Research `3-069`, Power Electronic / ISEL), Lecture & Seminar Rooms (`TAU SR 12`–`TAU SR 19`), Exam Hall 3 & 4 entrances, and **8 named Lecturer Office suites** (NE `3-006`–`3-017` & SE `3-203`–`3-208`) with **direct `@iium.edu.my` email buttons, Official IIUM Staff Directory links, and 50 enhanced real front-door photos**.
  - **Level 4:** **Exam Hall 3**, **Exam Hall 4**, **Computer Aided Design (CAD) Lab (`4-242`)**, **Conference Room C (`4-267`)**, **AMTech Research Unit (`4-019`)**, Exam Hall 3/4 stair lobbies, Level 4 Lecturer Suites, and **10 real front-door & stair photos**.
- **Gender-Differentiated Toilets (`♂ Male` vs `♀ Female`):**
  - Color-coded across the floorplan and directory filter chips: **Blue (`♂ Male Toilet`)** and **Pink (`♀ Female Toilet`)** so students and visitors immediately find the right restroom on every floor.
- **Single Shortest-Path Routing & Unmistakable ♿ OKU / Wheelchair Mode:**
  - Computes and draws **one clean shortest route** via Dijkstra's algorithm with collapsible, icon-guided turn-by-turn step cards, distance/ETA summary, and floor-jump buttons.
  - Clear **`Standard Route` vs `♿ OKU / Wheelchair (Lift Only · No Stairs)`** segmented toggle + high-visibility blue **`♿ OKU / WHEELCHAIR MODE`** banner with one-tap `Switch to Standard` so regular users never confuse OKU routing with standard routing.
- **Automatic Visual Positioning System (`📷 Auto-Scan`):**
  - Continuously scans your live rear camera view against **`vps-index.json` (~500+ visual fingerprints extracted from all 4 floors of Block E0 walkthrough videos & 128 door photos)**, fuses real-time **on-device room-sign OCR** and **lobby QR decoding**, and automatically locks your **exact floor (`L1–L4`) and walkway** with a pulsing **YOU ARE HERE** pin — zero tapping or extra hardware required.
- **QR Code "You Are Here" Localization:**
  - Scanning lobby QR codes (`?from=l1:n-gate1`, `?from=l3:se-corner&oku=1`, etc.) drops a pulsing **YOU ARE HERE** pin and sets the starting point automatically.
- **Live Block E0 GPS Geofencing:**
  - Detects whether the user is at **Block E0 KOE** (`3.25265° N, 101.73258° E`), snaps a live blue GPS dot to the nearest corridor when onsite, or offers one-tap **Google Maps walking directions** when elsewhere on campus.
- **Trilingual UI (`EN` · `BM` · `عربي`):**
  - Instant switching between English, Bahasa Melayu, and Arabic (with RTL panel support, requested by 68.6% of respondents).
- **Direct Room Sharing:**
  - Every room and lecturer card supports deep links (`?room=...`) with one-click **Copy Room Link** and **Share on WhatsApp**.
- **Privacy & Accessibility Compliance:**
  - **PDPA 2010:** Displays only official room numbers, departments, official `@iium.edu.my` work emails, official IIUM staff directory links, and public corridor door photos (no personal phone numbers).
  - **Barrier-Free Access:** Dedicated OKU / Wheelchair Lift-Only routing mode clearly separated from standard stair-and-lift routing.

---

## Project Structure

```text
gene-project-group-3/
├── index.html         # Complete 4-floor interactive navigator web app (L1–L4)
├── qr-boards.html     # Printable A4 "You Are Here" QR sticker generator (6 lobbies)
├── rooms-data.json    # Structured room & lecturer database (159 entries)
├── manifest.json      # PWA manifest (Add to Home Screen support)
├── photos/            # 121 enhanced real front-door landmark photos (All 4 Floors: L1–L4)
└── README.md          # Project overview & setup guide
```

---

## Group 3 Members (GENE 4301)

| Name | Matric No. | Role |
| :--- | :--- | :--- |
| **Muhammad Fahim bin Ahmad Norisham** | 2312369 | Project Manager & Web Interface |
| **Tan Yong Jia** | 2319155 | Mapping, Routing & QR Localization |
| **Ahmad Irfan Fahmi bin Ahmad Usri** | 2318631 | Field Data Collection & Survey Analysis |
| **Muhamad Nur Hafiz bin Rosly** | 2317001 | UI/UX, QR Boards & Documentation |

**Course Instructor:** Assoc. Prof. Ir. Dr. Noor Hazrin Hany Mohamad Hanif  
**Alignment:** UN SDGs 4, 9, 11 & 12 · *Maqasid al-Shariah* (*Hifz al-'Aql*, *Hifz al-Din*, *Hifz al-Nafs*) · *Amanah*, *Itqan*, *Ihsan*, & *Maslahah Ammah*.

---

## Updating Room Data Each Semester

To add or edit rooms, lecturer names, consultation notes, or door photos:
1. Update the room entry in `rooms-data.json` / `index.html` and drop any new `.jpg` door photo into `photos/`.
2. Commit and push to `main` — Vercel (`https://naviappkoee0.vercel.app/`) and GitHub Pages automatically redeploy within ~1 minute at **RM 0.00** hosting cost.
