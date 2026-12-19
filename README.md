# ResponLink

**Unified emergency service coordination and smart routing platform.** This is an academic prototype built around Graph Theory and Dijkstra's algorithm.

A person in an emergency picks a service (ambulance, fire, police, roadside help, hospital, blood bank). They share their location by GPS, address search or a tap on the map. ResponLink then finds the **verified** providers that can actually help. It ranks them by **road travel time computed with an in-house Dijkstra over a real OpenStreetMap road graph**, sends the request to the best one in real time, and shows the responder moving on a live map with an updating route and ETA.

> ⚠️ **Academic prototype, not an emergency service.** All providers in the demo data are **fictional** (every name starts with "Demo"). Traffic is **simulated**. In a real emergency, call **112** (India: 108 ambulance, 101 fire, 100 police). The app shows these numbers on every screen.

| | |
|---|---|
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS 4, React Router, Leaflet / react-leaflet, Socket.IO client, sonner |
| **Backend** | Node.js 24, Express 5, TypeScript, Socket.IO 4, zod, JWT + bcrypt, helmet, rate limiting |
| **Database** | SQLite through Node's built-in `node:sqlite`, so there is no native build step. Uses versioned migrations. |
| **Routing** | Own Dijkstra (binary min-heap) on an OpenStreetMap graph of south-central Pune around VIT (Bibwewadi): 20,710 intersections and 25,339 road segments. **No external routing API.** |
| **Maps** | CARTO Voyager tiles (set `CARTO_API_KEY` in `backend/.env`; without a key it falls back to standard OSM tiles). OSM data © OpenStreetMap contributors (ODbL) |
| **Tests** | Vitest + Supertest + socket.io-client (backend), Vitest + Testing Library (frontend) |

---

## 1. Quick start (one laptop)

Requirements: **Node.js 24+** (for `node:sqlite`) and npm 10+. Check with `node -v`.

```bash
# 1. Backend
cd backend
npm install
npm run db:seed        # creates backend/data/responlink.sqlite: road graph and fictional demo data
npm run dev            # API and Socket.IO on http://0.0.0.0:4000

# 2. Frontend (second terminal)
cd frontend
npm install
npm run dev            # http://localhost:5173, also printed with your LAN address
```

Open **http://localhost:5173**. The backend seeds itself on first start if the database is empty, so `db:seed` is only needed to **reset** the demo.

No `.env` file is needed for the demo. To change settings, copy [backend/.env.example](backend/.env.example) to `backend/.env` and [frontend/.env.example](frontend/.env.example) to `frontend/.env`.

## 2. Demo accounts

All passwords are fictional demo credentials, created by [seed.ts](backend/src/db/seed.ts).

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@responlink.demo` | `Admin@1234` |
| User | `user@responlink.demo`, `user2@responlink.demo` | `User@1234` |
| Ambulance owner (Demo LifeLine) | `ambulance@responlink.demo` | `Provider@1234` |
| Ambulance dispatcher | `dispatch@responlink.demo` | `Provider@1234` |
| Ambulance driver (vehicle AMB-101) | `driver@responlink.demo` | `Provider@1234` |
| Ambulance operator near VIT (Demo Rapid Response) | `rapid@responlink.demo` | `Provider@1234` |
| Second ambulance org (Demo CityCare) | `citycare@responlink.demo` | `Provider@1234` |
| Hospitals | `hospital@` (+ ER desk `erdesk@`), `sunrise@`, `northgate@`, `lakeview@` (near VIT), `hillside@` …`responlink.demo` | `Provider@1234` |
| Blood bank (verified, near VIT) | `lifestream@responlink.demo` | `Provider@1234` |
| Fire / Police / Roadside | `fire@`, `police@`, `roadside@` …`responlink.demo` | `Provider@1234` |
| Blood bank (**pending verification**) | `bloodbank@responlink.demo` | `Provider@1234` |

The login page has one-tap buttons for these accounts. You can also request help **as a guest** without an account.

> **Several roles on one laptop:** each browser **tab** keeps its own session (sessionStorage). You can open the provider dashboard in one tab and the admin console in another.

## 3. Laptop + phone demo over Wi-Fi

Both devices must be on the **same Wi-Fi network**.

1. **Find the laptop's LAN IP.**
   - Windows: `ipconfig`, then look for *IPv4 Address* under your Wi-Fi adapter, for example `192.168.31.162`.
   - macOS: `ipconfig getifaddr en0`.
   - Linux: `hostname -I`.

   Both dev servers also print the address on start-up.
2. Start the backend (`npm run dev` in `backend/`) and the frontend (`npm run dev` in `frontend/`). Both bind to `0.0.0.0`.
3. On the phone, open **`http://<LAN-IP>:5173`**. The phone only talks to Vite: Vite proxies `/api` and the Socket.IO websocket to the backend on port 4000, so no API URL needs configuring.
4. If the phone cannot connect, allow Node.js through the laptop firewall on private networks. On Windows, accept the prompt the first time, or run `netsh advfirewall firewall add rule name="ResponLink" dir=in action=allow protocol=TCP localport=5173`.

### Real phone GPS needs HTTPS

Mobile browsers only allow `navigator.geolocation` on **secure origins** (HTTPS or `localhost`). For GPS on the phone:

```bash
cd frontend
npm run dev:https      # https://<LAN-IP>:5173 with a self-signed development certificate
```

Open `https://<LAN-IP>:5173` on the phone, accept the certificate warning (*Advanced → Proceed*), and allow location access. Over plain HTTP the app says why GPS is unavailable and falls back to **address search** or **tapping the map**. Every location flow works without GPS.

> **Coverage:** the road graph covers about 12 × 11 km of Pune centred on the VIT Bibwewadi campus: bounding box `18.420,73.815 – 18.530,73.920`, from Katraj in the south to Shivajinagar in the north. On campus, real phone GPS works directly. From elsewhere, the app asks you to pick a point on the map instead. To use your own area, see [Importing another road network](#7-importing-another-road-network).

The step-by-step presentation script is in **[docs/demo-script.md](docs/demo-script.md)**.

## 4. What you can do

- **Users / guests:**
  - Pick a category and set the location by GPS, address search (server-side Nominatim, cached) or a draggable pin.
  - See **ranked providers** with the road ETA, road distance, route lines and a plain-language reason for the recommendation, plus providers that were excluded and why.
  - Call any provider directly (`tel:` links).
  - Send a request and follow it live: offer countdown, status steps, the vehicle moving, the route and ETA updating, and the suggested destination hospital. Requests can be cancelled.
- **Provider organisations:**
  - Register independently. A new organisation starts as `PENDING_VERIFICATION`, and the server refuses to list it or send it requests until an admin verifies it.
  - Manage staff (owner, dispatcher, driver, facility staff), vehicles, facilities and declared resource availability (with timestamps), plus organisation availability.
  - Receive requests in real time with sound and a countdown. Accept or decline; an unanswered offer expires and moves to the next provider.
  - Share live GPS from the device, or run the **vehicle simulation** that drives the vehicle along its Dijkstra route.
  - Move through the statuses EN_ROUTE → ARRIVED → TRANSPORTING → COMPLETED.
- **Administrators:**
  - Use the verification queue (verify, reject or suspend; suspending withdraws live offers).
  - Manage organisations and users, see all live requests and analytics (including Dijkstra compute times), and configure service categories.
  - Control the **traffic simulation** (presets, seed and incident hotspots on a map, with a congestion overlay). Applying a new snapshot re-routes every active vehicle.
  - Read the audit log.

## 5. How routing works (short version)

- The road network is a directed weighted graph **G = (V, E, w)**. Vertices are OSM intersections and edges are road segments; one-way streets are single arcs.
- **w(e) = length(e) / (speed(e) × trafficFactor(e))**, which gives travel time in seconds. Speeds come from OSM `maxspeed` or road-class defaults. The traffic factor comes from the active **simulated** snapshot.
- [dijkstra.ts](backend/src/algorithms/dijkstra.ts) uses a binary min-heap with lazy deletion, rejects negative or invalid weights, and supports time or distance metrics: **O((|V|+|E|) log |V|)**.
- Points are snapped to the nearest node of the **largest strongly connected component** (Kosaraju, [scc.ts](backend/src/algorithms/scc.ts)), so every snapped pair is mutually reachable despite one-way streets.
- Every eligible unit gets its own route. Candidates are ranked by ETA, then road distance, then matched capabilities. The nearest provider in a straight line is often not the fastest by road, and the UI says so when that happens.
- External traffic (Mapbox, optional, server-side token) is only used to **compare** ETAs. It never replaces Dijkstra.

Full explanation: [docs/algorithm-explanation.md](docs/algorithm-explanation.md).

## 6. Commands

| Where | Command | What it does |
|---|---|---|
| backend | `npm run dev` | API with auto-reload (tsx watch) |
| backend | `npm start` | API without watch |
| backend | `npm run db:seed` | **Wipes** the local DB, imports the road graph, seeds demo data |
| backend | `npm test` | 51 tests: Dijkstra, matching, REST API, multi-client Socket.IO |
| backend | `npm run typecheck` | `tsc --noEmit` |
| backend | `npm run bench` | Performance evaluation; rewrites [docs/performance-results.md](docs/performance-results.md) |
| backend | `npm run import:osm -- --name <name> --bbox S,W,N,E` | Builds a road graph from OpenStreetMap (Overpass) |
| frontend | `npm run dev` / `npm run dev:https` | Vite dev server on 0.0.0.0:5173 (HTTP / self-signed HTTPS) |
| frontend | `npm test` | Frontend unit tests |
| frontend | `npm run build` | Type-check and production build |
| frontend | `npm run lint` | ESLint |

## 7. Importing another road network

```bash
cd backend
npm run import:osm -- --name my-city --bbox 12.90,77.55,12.99,77.65
# then point the backend at it (backend/.env):
#   ROAD_NETWORK_FILE=../data/road-network/my-city.json
npm run db:seed
```

Keep bounding boxes small (a few km): the public Overpass API rate-limits large queries. The demo organisations are positioned relative to the network's bounding box, so they move with it.

## 8. Configuration and modes

[backend/.env.example](backend/.env.example) documents every variable. The most important ones:

| Variable | Default | Meaning |
|---|---|---|
| `APP_MODE` | `demo` | `demo` seeds fictional data and enables simulation; `real` does neither |
| `TRAFFIC_MODE` | `simulated` (demo) | `simulated` or `none` (free-flow speeds) |
| `ALLOW_VEHICLE_SIMULATION` | `true` (demo) | Allows the "Simulate driving" button |
| `JWT_SECRET` | dev-only value | **Required** when `NODE_ENV=production` |
| `OFFER_TIMEOUT_SECONDS` | `60` | Time a provider has to accept before the next one is offered |
| `COUNTRY` | `IN` | Emergency numbers shown (IN, US, GB, EU) |
| `MAPBOX_TOKEN` | empty | Optional external ETA **comparison** only |

## 9. Project structure

```text
backend/            Express + Socket.IO API (TypeScript)
  src/algorithms/   dijkstra.ts, minHeap.ts, scc.ts, geo.ts — pure, framework-free
  src/services/     routingEngine, trafficService, notifications, audit
  src/modules/      auth, users, providers, facilities, units, matching, requests, tracking, routes, admin, services, meta
  src/sockets/      authenticated rooms and real-time emitters
  src/db/           schema (migrations), database wrapper, seed
  scripts/          import-osm.ts, benchmark.ts
  tests/            vitest suites
frontend/           React + Vite client
  src/pages/        landing, auth, emergency flow, tracking, provider console, admin console
  src/components/   UI kit, Leaflet map components, timeline
data/road-network/  OSM-derived road graph (ODbL)
docs/               report, architecture, API, DB, algorithm, testing, demo script, limitations, research/
legacy/             the earlier Django prototype, kept for reference
```

## 10. Documentation

- [Project report](docs/project-report.md)
- [Architecture](docs/architecture.md)
- [Database design](docs/database-design.md)
- [API documentation](docs/api-documentation.md)
- [Algorithm explanation](docs/algorithm-explanation.md)
- [Testing report](docs/testing-report.md)
- [Performance results](docs/performance-results.md)
- [Demo script](docs/demo-script.md)
- [Limitations](docs/project-limitations.md)
- Research: [literature review](docs/research/literature-review.md), [research gap](docs/research/research-gap.md), [existing solutions](docs/research/existing-solutions-comparison.md), [methodology](docs/research/research-methodology.md), [references](docs/research/references.md)

## 11. Troubleshooting

| Symptom | Fix |
|---|---|
| `EADDRINUSE :4000` or `:5173` | Another instance is running. Stop it, or set `PORT` (backend) or `FRONTEND_PORT` (frontend). |
| Phone shows "site can't be reached" | Use the Wi-Fi IPv4 address (not a VPN or WSL adapter), make sure both devices are on the same network, and allow Node through the firewall. |
| "Location unavailable: not a secure context" | Use `npm run dev:https`, or pick the location on the map. |
| "Outside coverage" | The point is outside the imported road graph. Pick a point inside the shaded area. |
| Request goes straight to "No provider available" | No verified, available provider with the required capabilities is in range. Check availability in the provider console or the admin overview. |
| Need a clean demo | Stop the backend, run `npm run db:seed`, and start it again. |

## Licence and data

The code is for academic use. Road data © OpenStreetMap contributors, available under the [Open Database License](https://www.openstreetmap.org/copyright). Map tiles © CARTO.
