# λ ATTENDANCE GUARD

A personal attendance tracker for **Academy of Architecture · Semester VI** students. Keep your attendance safely above 75%, plan unavoidable bunks, and know exactly how much room you have before the semester closes.

---

## Features

- **Multi-user auth** — Register and log in with a username and password. Credentials are stored server-side using `scrypt`-hashed passwords.
- **Offline fallback** — If the server is unreachable (or you open the file directly), the app falls back to `localStorage` so nothing is lost.
- **Per-course attendance tracking** — Mark each class as *Attended*, *Missed*, *Cancelled* (ignored in calculations), or a *Mandatory Bunk* (planned absence).
- **Admin Dashboard** — Access the administrative panel by logging in as `admin` (password: `god`) when running with a server connection. Monitor active users, inspect daily class markings and events on an all-user calendar, and view detailed metrics in a comparative statistics table.
- **Live statistics** — Each course card shows your current attendance percentage, a progress bar, and two key metrics:
  - **Can Bunk** — how many more classes you can safely skip and still meet your target.
  - **Must Attend** — how many upcoming classes you cannot miss.
- **Semester calendar** — Full semester calendar (June – October 2026) with colour-coded dots for bunked and marked days. Click any day to jump to it.
- **Bunk-day shortcut** — Mark an entire day as a mandatory bunk with one button.
- **Adjustable target** — Slide the attendance target between 75% and 95% to see how the projections change in real time.
- **Two themes** — Switch between the **Forest** (dark green) and **Rose** (deep pink) colour schemes from the top navigation bar.
- **Event & task planner** — Schedule custom events/tasks for any date using the floating action button (`+`). Events are saved in your state and show up under your day's schedule.
- **Weekly schedule view** — View the full week's timetable in a dedicated tab with holiday warnings and click-to-navigate daily shortcuts.
- **Responsive layout** — Works on desktops, tablets, and phones.
- **Digital Bouquet** — A special digital bouquet button appears in the topbar exclusively for `@sanikaaa_jain` and `@test`.
  - **[BOUQUET_LINK_LOCATION]**: To update the link, search for `[BOUQUET_LINK_LOCATION]` in `public/index.html` (around line 155) and change the `href` attribute.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | Vanilla CSS (CSS custom properties, grid, flex) |
| Logic | Vanilla JavaScript (ES2022, no build step) |
| Server | Node.js built-in `http` + `crypto` + `fs` modules |
| Fonts | [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) · [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts |

No framework, no bundler, no dependencies — just `node server.js`.

---

## Project Structure

```
attendance-tracker-s/
├── api/
│   └── index.js        # Vercel serverless API handler
├── public/
│   ├── index.html      # Single-page front-end shell
│   ├── styles.css      # Styling (CSS variables, layout, components, themes)
│   ├── app.js          # Client-side state and UI rendering logic
│   ├── favicon.png     # Application icon
│   └── [1-3].png       # Asset images
├── vercel.json         # Vercel routing configuration
├── server.js           # Local Node.js HTTP server (delegates to api/index.js)
├── data.json           # Local JSON fallback database (gitignored)
└── package.json        # npm metadata, scripts, and dependencies
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later

### Installation

Clone the repository and install dependencies:

```bash
npm install
```

### Run the server

For local development without remote database environment variables:

```bash
node server.js
# or
npm start
```

The local development database will automatically be created at `data.json` in the root directory. The app will be available at **http://localhost:3000**.

> **Note:** You can also open `public/index.html` directly in a browser without running the server. In that mode, the app skips all API calls and stores data in `localStorage` instead.

### Local Development with Environment Variables

To run the server locally with simulated Vercel serverless integration, create a `.env.local` file in the root directory:

```env
JWT_SECRET="your-local-random-secret"
UPSTASH_REDIS_REST_URL="https://your-upstash-redis-url"
UPSTASH_REDIS_REST_TOKEN="your-upstash-redis-token"
```

To run the server utilizing these environment variables:

- **Using Node v20.6.0+ native env file support:**
  ```bash
  node --env-file=.env.local server.js
  ```
- **Using Vercel CLI (recommended for full environment parity):**
  ```bash
  npm i -g vercel
  vercel dev
  ```

### Change the port

Set the `PORT` environment variable before starting (only applies when running `server.js` directly):

```bash
PORT=8080 node server.js
```

### Use a custom data file

By default, local user data is written to `data.json` in the project root when Vercel Upstash variables are not defined. Override this path with `DATA_FILE`:

```bash
DATA_FILE=/var/data/attendance.json node server.js
```

---

## REST API

All endpoints are prefixed with `/api/`.

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/register` | — | Create a new user account |
| `POST` | `/api/login` | — | Authenticate and receive a session token |
| `GET` | `/api/state` | Token | Load saved attendance state |
| `POST` | `/api/state` | Token | Save attendance state |
| `GET` | `/api/admin/users` | Token (Admin) | Retrieve states and metrics of all registered users |
| `GET` | `/api/admin/settings` | Token (Admin) | Retrieve global application settings |
| `POST` | `/api/admin/settings` | Token (Admin) | Update global application settings |
| `POST` | `/api/admin/toggle-block` | Token (Admin) | Block or unblock a specific user |

### `POST /api/register`

```json
{ "username": "sanika", "password": "mypassword" }
```

Returns `201` with `{ username, token, state }` on success.

### `POST /api/login`

```json
{ "username": "sanika", "password": "mypassword" }
```

Returns `200` with `{ username, token, state }` on success, `401` on bad credentials.

### `GET /api/state?username=sanika&token=<token>`

Returns `200` with `{ username, state }`.

### `POST /api/state`

```json
{
  "username": "sanika",
  "token": "<token>",
  "state": {
    "target": 75,
    "records": {},
    "events": []
  }
}
```

Returns `200` with the saved `{ username, state }`.

### `GET /api/admin/users?token=<token>`

Returns `200` on success with a list of active users, their registration/update timestamps, and saved attendance states:

```json
{
  "users": [
    {
      "username": "sanika",
      "createdAt": "2026-06-16T03:20:55.239Z",
      "updatedAt": "2026-06-16T15:00:58.754Z",
      "state": {
        "target": 75,
        "records": {},
        "events": []
      }
    }
  ]
}
```

Requires an admin token (obtained by logging in as `admin`).

### `GET /api/admin/settings?token=<token>`

Returns `200` on success with the global settings:

```json
{
  "registrationDisabled": false
}
```

### `POST /api/admin/settings`

```json
{
  "token": "<admin_token>",
  "registrationDisabled": true
}
```

Returns `200` with `{ success: true, settings }` on success.

### `POST /api/admin/toggle-block`

```json
{
  "token": "<admin_token>",
  "username": "sanika",
  "blocked": true
}
```

Returns `200` with `{ success: true, username: "sanika", blocked: true }` on success. Used to prevent specific users from logging in or making changes.

---

## Data Model

### User record (in `data.json`)

```json
{
  "users": {
    "sanika": {
      "passwordAlgo": "scrypt",
      "passwordSalt": "<hex>",
      "passwordHash": "<hex>",
      "state": { ... },
      "createdAt": "2026-06-16T00:00:00.000Z",
      "updatedAt": "2026-06-16T00:00:00.000Z"
    }
  }
}
```

### Attendance state

```json
{
  "target": 75,
  "records": {
    "2026-06-16": {
      "AD-7:30AM-10:30AM": {
        "actual": "attended"
      },
      "HUM-11:00AM-2:00PM": {
        "actual": "missed"
      },
      "ABC-7:30AM-10:30AM": {
        "planned": "bunk"
      }
    }
  },
  "events": [
    {
      "id": "jr7y48s2",
      "name": "Jury Submission",
      "date": "2026-06-16",
      "allDay": false,
      "time": "10:30"
    }
  ]
}
```

- **`target`** — Attendance percentage goal (75–95).
- **`records`** — Keyed by `YYYY-MM-DD`. Each day maps class IDs (built from `COURSE-START-END` with whitespace removed) to an object with optional `actual` (`"attended"` | `"missed"` | `"cancelled"`) and `planned` (`"bunk"`) fields.
- **`events`** — An array of custom event/task objects scheduled by the user. Each event has a unique `id`, `name`, `date` (`YYYY-MM-DD`), `allDay` (boolean), and optional `time` (e.g., `"10:30"`).

---

## Semester Configuration

The active semester runs **November 23, 2026 – April 2, 2027**. Its dates, courses, holidays, and weekly timetable are defined at the top of `public/app.js`.

### Courses

| Code | Name |
|---|---|
| `601` | Architectural Design Studio 5 & 6 |
| `602` | Allied Design Studio 6 (Landscape) |
| `603` | Architectural Building Construction 6 |
| `604` | Theory & Design of Structures 5 & 6 |
| `605` | Humanities 5 & 6 |
| `607` | Architectural Representation & Detailing 6 (Working Drawing) |
| `608` | Architectural Building Services 3 & 4 |
| `620` | College Projects 6 |
| `621` | Elective 6 |

### Weekly Schedule

| Day | 7:30 AM – 10:30 AM | 11:00 AM – 2:00 PM |
|---|---|---|
| Monday | 603 — Architectural Building Construction 6 | 607 — Architectural Representation & Detailing 6 |
| Tuesday | 601 — Architectural Design Studio 5 & 6 | 605 — Humanities 5 & 6 |
| Wednesday | 608 — Architectural Building Services 3 & 4 | 602 — Allied Design Studio 6 |
| Thursday | 607 — Architectural Representation & Detailing 6 | 604 — Theory & Design of Structures 5 & 6 |
| Friday | 601 — Architectural Design Studio 5 & 6 | 620 — College Projects 6 |

During elective week (January 4–8), course 621 occupies Tuesday’s second half in place of course 605. No classes are scheduled during the Rachana Sansad exhibition week (January 11–16).

### Holidays and No-Class Dates

| Date | Event |
|---|---|
| 2026-11-23 | Semester commencement |
| 2026-11-24 | Guru Nanak Jayanti |
| 2026-12-25 – 31 | Christmas vacation |
| 2027-01-11 – 16 | Rachana Sansad exhibition week |
| 2027-01-26 | Republic Day |
| 2027-02-19 | Chhatrapati Shivaji Maharaj Jayanti |
| 2027-03-06 | Mahashivratri |
| 2027-03-09 | Ramzan Id |
| 2027-03-22 | Holi / Rangpanchami |
| 2027-03-26 | Good Friday |
| 2027-03-31 | Holiday (unnamed on the calendar) |
| 2027-04-02 | End of semester; closing of internal marks |

---
## Security Notes

- Passwords are hashed with **Node.js `crypto.scryptSync`** (salt length 16 bytes, key length 64 bytes). Plain-text passwords are never stored.
- Session tokens are stateless **HMAC-SHA256 JWTs** signed with a server secret (`JWT_SECRET`). They survive server restarts and cold starts.
- The server blocks direct access to root files like `data.json`, `server.js`, and `package.json` via static file serving.
- Path traversal is prevented by resolving the requested path and checking that it starts within the static asset folder (`public/`).

---

## Customising

To adapt this tracker for a different semester or institution, edit the top section of `app.js`:

- **`semester`** — Change `start` and `end` dates.
- **`holidays`** — Add or remove `["YYYY-MM-DD", "Event name"]` pairs.
- **`courses`** — Add, rename, or remove courses.
- **`weeklySchedule`** — Adjust which courses run on which days and at what times.

The CSS theming system lives entirely in `styles.css` under the `:root` / `body[data-theme="forest"]` and `body[data-theme="rose"]` blocks. Swap the colour variables there to create your own theme.

---

## License

Private repository — all rights reserved.

---

## Changelog

### Cancelled classes & Admin dashboard

- **Cancelled classes (`⊘`)** — Users can mark a scheduled class as cancelled. Cancelled classes are styled with lower opacity, cross-through titles, and a `CANC` badge. They are completely ignored in the attendance percentage calculations (the total classes count is reduced). The calendar displays a neutral grey dot indicator for days containing only cancelled classes.
- **Admin Dashboard** — Access a comprehensive administrator panel by logging in with the reserved `admin` account (password: `god`).
  - **Users View**: Lists all active users, their account creation/last-update timestamps, and overall attendance percentages.
  - **All-User Calendar**: Displays color-coded dots representing active days/changes for different users. Click any day to see detailed user marks and scheduled events.
  - **Detailed Stats**: View a complete tabular breakdown of all users, their activity timestamps, overall and individual course attendance percentages (601, 602, 603, etc.), and counts of held, attended, missed, cancelled, and bunked classes.

### UI redesign

- Replaced all gradient-based styles with a flat dark surface design inspired by rig.ai.
- Typography switched to **IBM Plex Mono** (monospace headings / labels) + **Inter** (body).
- All layout gradients removed; colours are now flat, solid, and role-specific.
- Per-course **accent strips** (3 px left border) added to every card, class item, and schedule slot. Each course has its own unique colour that is consistent across all views.
- Two colour themes: **Forest** (dark green) and **Rose** (deep pink), toggled from the top bar.
- Sidebar and main content panels separated by 1 px borders — no box-shadows, no glows.

### New features

#### + Event / task button
- A floating action button (FAB `+`) appears in the bottom-right corner once you are logged in.
- Opens a modal dialog to schedule an event or task for any date.
- Fields: **Name**, **Date** (pre-filled to the currently selected calendar day), **Time** (hidden when "All day" is checked).
- Events are stored in `state.events[]` and persist alongside attendance records.
- Events appear below the class list in the day panel and can be deleted with the × button.

#### Weekly schedule view
- A **Schedule** tab next to the **Courses** tab shows the full weekly timetable for the current week.
- Each weekday is a column showing the actual date, course name, time range, and type (Studio / Lecture).
- Today's column is highlighted in green.
- Holiday detection: if a day falls on a holiday the slot shows the holiday name in red.
- Clicking any day column switches back to the Courses tab and selects that day in the calendar.

### Schedule corrections (Sem V, Batch 2026–27)

The following corrections were made to the weekly timetable based on the official ACED schedule:

| Day | Before | After |
|---|---|---|
| Monday AM | ABC Studio | ARD Studio |
| Monday PM | ARD Studio (11:00–2:00) | ARD Studio (11:00–12:30) + AT3 Lecture (12:30–2:00) |
| Wednesday AM | ABC Studio | ABS (Building Services) Studio |
| Wednesday PM | AD Studio | ALD (Landscaping) Studio |
| Thursday PM | LAND (elective, removed) | TDS (Theory & Design of Structures) |
| Friday AM | HUM Lecture | AD Studio |
| Friday PM | ABC Lecture | CF (College Projects) |
| Saturday | CF all-day | Removed (electives over) |

New courses added:

| Code | Name |
|---|---|
| `AT3` | Architectural Theory 3 |
| `ABS` | Architectural Building Services |
| `ALD` | Landscaping & Allied Design |
| `TDS` | Theory & Design of Structures |

Removed courses: `LAND` (Landscape & Design of Gardens — elective, semester ended).

### Vercel deployment

The app is now deployable on **Vercel** (serverless). The following files were added:

| File | Purpose |
|---|---|
| `api/index.js` | Serverless function handling all `/api/*` routes |
| `vercel.json` | Routes `/api/*` to `api/index.js`; static files served automatically |

Two architectural changes were required for serverless compatibility:

| Problem | Old approach | New approach |
|---|---|---|
| Sessions | In-memory `Map` (lost on cold start) | **HMAC-SHA256 JWT** (stateless, self-contained) |
| User data | `data.json` file writes (ephemeral on Vercel) | **Upstash Redis** REST API (persistent) |

`server.js` is used for local development (`node server.js`), serving static files from `public/` and delegating API endpoints to `api/index.js`.

Required environment variables on Vercel (or local simulation):

| Variable | Description / Where to get it |
|---|---|
| `JWT_SECRET` | Any long random string. Generate: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| `KV_REST_API_URL` or `UPSTASH_REDIS_REST_URL` | Upstash/Vercel KV endpoint URL |
| `KV_REST_API_TOKEN` or `UPSTASH_REDIS_REST_TOKEN` | Upstash/Vercel KV endpoint Bearer token |