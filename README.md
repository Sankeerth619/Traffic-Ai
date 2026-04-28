# Traffic Violation Reporter

A citizen-powered traffic violation reporting web app built with React and TypeScript. Users upload photos or videos of traffic incidents, and Google Gemini AI automatically analyses the evidence, identifies violations, and tags them with GPS coordinates. A gamified ranking and rewards system incentivises continued participation.

---

## Features

- **AI-Powered Analysis** — Gemini 2.5 Flash analyses uploaded images and videos for traffic violations with structured JSON output (violation type, severity, confidence score, vehicle details, environment)
- **Image & Video Support** — Images are analysed directly; videos are split into sequential frames and analysed for temporal violations (e.g. red-light runs tracked across frames)
- **Automatic Location Tagging** — GPS coordinates sourced via the browser Geolocation API or extracted from JPEG EXIF metadata embedded in the uploaded photo
- **Interactive Map** — Reports and nearby police stations are plotted on a map view
- **Police Station Finder** — Gemini generates a list of police stations near the report's coordinates
- **Duplicate Detection** — Perceptual image hashing prevents the same evidence from being submitted twice
- **Gamified Ranks** — Users earn points per verified report and progress through five ranks: Dirt → Iron → Bronze → Silver → Gold
- **Rewards Store** — Points can be redeemed for partner promo codes
- **User Auth** — Sign up / log in with SHA-256 hashed passwords stored in `localStorage`; sessions persist via `sessionStorage`
- **Offline-Friendly Storage** — All reports stored locally in IndexedDB (`TrafficAI_DB`)
- **Dashboard** — View, filter, and delete all submitted reports with map overlay
- **Toast Notifications & Modals** — Real-time feedback for points awarded and rank-up events

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 19 + TypeScript 5.8 |
| Build Tool | Vite 6 |
| AI / Vision | Google Gemini 2.5 Flash (`@google/genai ^1.29.0`) |
| Storage | IndexedDB (reports), localStorage (users), sessionStorage (session) |
| Location | Browser Geolocation API + custom EXIF parser |
| Video Processing | HTML5 Canvas frame extraction |
| Routing | Hash-based (`window.location.hash`) |
| Styling | Tailwind CSS (via CDN in `index.html`) |

---

## Project Structure

```
traffic-violation-reporter/
├── index.html                        # HTML shell, Tailwind CDN
├── index.tsx                         # React DOM entry point
├── App.tsx                           # Root component, hash router, global state
├── types.ts                          # All TypeScript types, interfaces & rank constants
├── vite.config.ts                    # Vite config — injects GEMINI_API_KEY as process.env
│
├── components/
│   ├── HomePage.tsx                  # Upload UI, triggers analysis flow
│   ├── DashboardPage.tsx             # Report list with map and delete
│   ├── ViolationReport.tsx           # Detailed report card component
│   ├── Map.tsx                       # Map view for reports & police stations
│   ├── Header.tsx                    # Nav bar with auth state & cart badge
│   ├── Auth.tsx                      # Login / signup form overlay
│   ├── LoginSignupPage.tsx           # Standalone login/signup page
│   ├── ProfilePage.tsx               # User profile, rank, stats
│   ├── RewardsPage.tsx               # Points redemption store
│   ├── PoliceStationsPage.tsx        # Nearby stations list + map
│   ├── RulesPage.tsx                 # Traffic rules reference
│   ├── ContactPage.tsx               # Contact information page
│   ├── CameraFeed.tsx                # Live camera capture component
│   ├── PointsAwardedModal.tsx        # Modal shown after earning points
│   ├── RankUpModal.tsx               # Modal shown on rank promotion
│   ├── Toast.tsx                     # Success / error toast notification
│   ├── Footer.tsx                    # App footer
│   └── Icons.tsx                     # Centralised SVG icon library
│
├── hooks/
│   └── useAuth.ts                    # AuthContext — login, signup, points, rank logic
│
└── services/
    ├── geminiService.ts              # Gemini API calls — image analysis, video analysis, police station lookup
    ├── databaseService.ts            # IndexedDB CRUD for reports
    ├── videoService.ts               # Video → frame extraction via Canvas
    ├── exifService.ts                # JPEG EXIF GPS parser
    ├── locationService.ts            # Browser Geolocation wrapper
    └── imageHashingService.ts        # Perceptual hash for duplicate detection
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- A **Google Gemini API key** — get one at [aistudio.google.com](https://aistudio.google.com)

### Installation

```bash
# 1. Unzip and enter the project directory
cd traffic-violation-reporter

# 2. Install dependencies
npm install

# 3. Create an environment file
echo "GEMINI_API_KEY=your_api_key_here" > .env

# 4. Start the development server
npm run dev
```

The app will be available at `http://localhost:3000`.

### Build for Production

```bash
npm run build
npm run preview   # preview the production build locally
```

---

## Environment Variables

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Your Google Gemini API key (required) |

Vite exposes this as `process.env.API_KEY` and `process.env.GEMINI_API_KEY` inside the app (see `vite.config.ts`).

---

## How It Works

### Image Analysis
1. User uploads a JPEG/PNG image on the Home page.
2. The app attempts to extract GPS coordinates from the image's EXIF data (`exifService`). If unavailable, it falls back to the browser Geolocation API (`locationService`).
3. A perceptual hash of the image is computed (`imageHashingService`) and checked against IndexedDB to prevent duplicates.
4. The image is sent to Gemini 2.5 Flash as base64 with a structured schema requesting violation type, vehicle details, severity, confidence score, and environmental context.
5. The structured result is stored in IndexedDB (`databaseService`) and displayed as a report card.

### Video Analysis
1. User uploads a video file.
2. `videoService` extracts up to 5 sequential frames using an HTML5 `<canvas>` element.
3. All frames are sent together to Gemini (`analyzeViolationVideo`), which considers temporal context across frames — enabling detection of violations like running a red light that spans multiple frames.

### Gamification
- Each accepted report awards points to the logged-in user.
- `useAuth` recalculates rank thresholds on every update: Dirt (0), Iron (5), Bronze (10), Silver (15), Gold (20) violations.
- Rank-up and points-awarded events trigger modal popups.

---

## Key Data Models

```ts
// A single detected violation within a report
interface ViolationInstance {
  violationType: 'Red Light Violation' | 'No Helmet' | 'Wrong Way' |
                 'Stop Sign Violation' | 'Illegal Parking' |
                 'Phone Usage While Driving' | 'None';
  vehicleDetails: { type: string; licensePlate: string; color: string; make?: string; model?: string };
  severity: 'Low' | 'Medium' | 'High';
  reasoning: string;
  confidenceScore: number; // 0.0 – 1.0
}

// User rank progression
type Rank = 'dirt' | 'iron' | 'bronze' | 'silver' | 'gold';
```

---

## Browser Permissions Required

| Permission | Purpose |
|---|---|
| `geolocation` | Tag reports with current GPS coordinates when EXIF data is absent |
| `camera` | Live camera capture via `CameraFeed` component |

---

## Notes & Limitations

- **Authentication is client-side only.** Passwords are SHA-256 hashed but stored in `localStorage`. This is suitable for a demo — a production app should use a backend auth service.
- **All data is local.** Reports live in IndexedDB on the user's device; there is no server or cloud sync.
- **Gemini API costs apply.** Each image or video analysis consumes API quota. Keep your key private and do not commit `.env` to version control.
- **Police station data** is AI-generated based on coordinates and may not be fully accurate — treat it as indicative.

---

## License

This project is for demonstration purposes.
