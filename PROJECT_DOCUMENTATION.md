# Current: EV charging application

## Project overview

Current is a driver-facing electric mobility service provider (eMSP) development application. It connects to the [Rally OCPI Mock Hub](https://github.com/rally-finance/ocpi-mock-hub), a simulator for charging point operators (CPOs). Drivers can find a station, choose a connector, request a charging session, and follow its reported status. The simulator does not control a physical charger.

The project is a development prototype, not a production charging or payment service.

## Driver features

- **Find a charger:** A Leaflet map uses OpenStreetMap tiles and actual coordinates returned by the hub. Drivers can search by station, city, address or operator, and filter for available connectors. A location button selects a nearby station when browser location permission is granted.
- **Station details:** Selecting a map pin or station lists its address, operator, available connectors, reported status, maximum power and directions. Availability comes from the EVSE status supplied by the hub.
- **Charging setup:** The driver chooses an available connector and enters a desired energy or monetary amount as a planning goal. The UI shows available tariff components and restrictions. A cost or energy estimate is shown only for a supported simple tariff.
- **Start and stop:** The app sends OCPI START_SESSION and STOP_SESSION commands. A sample token UID is generated for the simulator. The UI shows that a request is pending and relies on hub session data for actual charging status.
- **My activity:** The app displays live sessions, reported energy and cost when available, and previous sessions. It refreshes active session data and provides a stop action.
- **My vehicle:** Drivers can save a usable battery capacity in their browser. The application estimates the percentage of capacity represented by session energy: `session kWh / battery capacity kWh × 100`. This is energy delivered as a share of capacity, not the current battery state of charge. Charging losses can make the actual battery increase lower. Historical estimates use the currently saved capacity.
- **Connection settings:** An operator can configure and register the eMSP connection to the mock hub.

A monetary goal is not a wallet deposit or payment. Goals are not persisted or enforced, and the driver must stop charging manually. The generated mock token is not a real customer credential.

## Architecture and technology

```text
React browser app ── /api ──> Node / Express eMSP backend ── OCPI 2.2.1 ──> Mock Hub ──> simulated CPOs
       │                             ▲
       └── OpenStreetMap tiles       └── command and data callbacks
```

The browser does not call the hub directly. The backend discovers the hub's module URLs, holds credentials, sends OCPI requests and receives callbacks.

| Component | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite, TanStack Query, Leaflet, Lucide icons, CSS |
| Map tiles | OpenStreetMap |
| Backend | Node.js, TypeScript, Express, Axios |
| Local persistence | SQLite through Node's `node:sqlite`; browser local storage for battery capacity |
| Protocol | OCPI 2.2.1, using the mock hub's advertised endpoints |

Main files: `frontend/src/main.tsx` (driver interface), `frontend/src/style.css` (styles), `backend/src/server.ts` (API and OCPI integration), and `vite.config.ts` (frontend and development proxy).

## Connection and OCPI flow

1. The backend calls the hub's `/ocpi/versions` using the configured initial Token A.
2. It selects OCPI 2.2.1 and requests the advertised version-details URL.
3. It discovers the credentials receiver and posts the eMSP identity, versions URL and Token C. The hub returns Token B.
4. The backend stores Token B and the discovered module URLs in SQLite and validates the credentials endpoint. Token B is used for subsequent hub requests; Token C is used for inbound callbacks.
5. For party-specific requests, the backend sends the applicable OCPI-To country and party headers, together with OCPI-From headers. List requests handle pagination. GET requests retry certain network, 429 and 5xx failures.
6. Commands include a callback URL. Immediate acceptance means the request is pending, not that charging has started. The backend records command results and the UI reads session status from the hub.

The sample token UID generated during charging setup identifies the simulated authorization request. It is separate from the hub connection credentials. A real provider would issue and manage a valid token.

The hub source identifies five simulated CPOs: FastCharge GmbH (DE/AAA), GreenPlug BV (NL/BBB), ChargeRapide SA (FR/CCC), AlpenStrom (AT/DDD), and PowerBelgium (BE/EEE). The app reads network and station data from the hub rather than relying on that list.

## Application backend API

These are local app endpoints, normally under `http://localhost:3000`. The Vite development server proxies `/api` requests to them.

| Method and route | Purpose |
| --- | --- |
| `GET /api/connection` | Return connection metadata and whether credentials are stored; secrets are omitted. |
| `POST /api/connection` | Discover the hub and register credentials. |
| `POST /api/connection/test` | Validate the current credentials with the hub. |
| `DELETE /api/connection` | Unregister from the hub and remove local connection settings. |
| `GET /api/data/:module` | Pull all pages for `locations`, `tariffs`, `sessions`, `cdrs`, or `hubclientinfo`. Supports `country`, `party`, `date_from`, and `date_to` query parameters. |
| `GET /api/location/:id` | Retrieve a location from the hub. |
| `GET /api/commands` | List up to 50 locally recorded command requests and results. |
| `POST /api/commands/START_SESSION` | Send a start command to the discovered commands receiver. |
| `POST /api/commands/STOP_SESSION` | Send a stop command to the discovered commands receiver. |
| `GET /api/ocpi/versions` and `GET /api/ocpi/2.2.1` | Advertise the eMSP's callback endpoints to the hub. |
| `POST /api/ocpi/commands/:id` | Receive a command result callback. |
| `PUT`, `PATCH`, or `POST /api/ocpi/receiver/{module}/...` | Receive and persist location, tariff, session, or CDR updates. |

Callback routes check an exchanged token. The management endpoints currently have no user authentication.

## Hub APIs used

The hub normally advertises the following paths. The backend uses the URLs from discovery instead of relying on these paths after registration.

| OCPI module | Typical hub endpoint and use |
| --- | --- |
| Versions | `GET /ocpi/versions` and the returned version-details URL |
| Credentials | Discovered credentials receiver: `POST` registration, `GET` validation, `DELETE` unregistration |
| Locations | Discovered locations sender: list and individual location retrieval |
| Tariffs | Discovered tariffs sender: list tariff elements and price components |
| Sessions | Discovered sessions sender: list current and historical sessions |
| CDRs | Discovered CDR sender: backend retrieval of charging detail records |
| Hub client info | Discovered hubclientinfo sender: backend retrieval of simulated network information |
| Commands | Discovered commands receiver: `POST .../START_SESSION` and `POST .../STOP_SESSION` |

The current driver UI uses locations, tariffs and sessions. CDR and hub-client data are available through the backend but do not have dedicated driver screens. A CDR is not evidence that a payment was processed.

## Running locally

1. Install Node.js 22.13 or later and start the OCPI Mock Hub, normally at `http://localhost:4000`.
2. In the project directory, run `npm install` and then `npm run dev`.
3. Open `http://localhost:5173`. The backend listens on port 3000 by default; `PORT` overrides it.
4. Open connection settings and enter the hub URL, Token A, eMSP identity, Token C and an eMSP versions URL reachable by the hub. When both processes run on the same machine, the versions URL is normally `http://localhost:3000/api/ocpi/versions`.
5. Run `npm run build` to type-check and build the frontend.

The mock hub documents `mock-token-a-secret` as its default development Token A; use the value configured on your instance. Registration rotates the hub's Token B and may affect other clients connected to that instance. A remote hub needs a publicly reachable callback URL, for example through a tunnel.

## Data storage and limitations

Connection settings, command records and received callback payloads are stored in `data/emsp.sqlite`. This database is not encrypted. Vehicle battery capacity is stored in the current browser's local storage and is not synchronized across devices.

The application has no user authentication, payment processing, wallet, automatic monetary or energy cap, real vehicle battery state, credential re-registration, detailed receipt/PDF, or complete automated end-to-end test suite. Incoming update payloads are persisted, but are not merged into the displayed pull data. Command and session views depend on the hub and network being available. The management API is unauthenticated and the application must not be exposed publicly as-is.
