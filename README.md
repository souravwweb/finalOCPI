# Current — eMSP console

See [Project documentation](PROJECT_DOCUMENTATION.md) for the application overview, features, architecture, APIs and limitations.

A development driver-facing eMSP app that connects to the Rally OCPI Mock Hub. It uses Leaflet and OpenStreetMap tiles to discover stations, select an available connector, and request a charging session. The browser communicates only with the local Node backend; the backend discovers the hub's OCPI endpoints and performs requests with its stored credentials.

## Start

Requires Node.js 22.13 or later and a running mock hub. Install dependencies with `npm install`, then run `npm run dev`. Open http://localhost:5173. The backend listens on port 3000 (override with `PORT`). Run `npm run build` to type-check and build the frontend.

On OCPI Connections, enter the hub URL (normally `http://localhost:4000`), its configured Token A (the mock's documented default is `mock-token-a-secret`), your eMSP identity, a unique Token C, and an eMSP versions URL reachable **from the hub**, normally `http://localhost:3000/api/ocpi/versions` when both run on the same machine. For a remote hub, expose port 3000 with a tunnel and use the public HTTPS versions URL. Registering rotates the hub's Token B and can affect other clients using the same mock instance.

Connection secrets and callbacks are persisted in `data/emsp.sqlite`. The database is intended for local development and is not encrypted; protect access to the file and host. This application has no user authentication and must not be exposed publicly as-is. The callback routes require the exchanged OCPI token, but the management API does not authenticate users.

## API

- `GET /api/connection`, `POST /api/connection`, `POST /api/connection/test`, `DELETE /api/connection`
- `GET /api/data/:module` for locations, tariffs, sessions, cdrs and hubclientinfo. Optional `country` and `party` query parameters route through the hub; `date_from` and `date_to` are passed through.
- `GET /api/location/:id` retrieves a location.
- `POST /api/commands/START_SESSION` and `POST /api/commands/STOP_SESSION` send OCPI commands. `GET /api/commands` lists stored command states.
- `/api/ocpi/versions`, `/api/ocpi/2.2.1`, `/api/ocpi/commands/:id`, and `/api/ocpi/receiver/...` accept authenticated discovery and callbacks.

Drivers can enter a kWh or monetary planning goal before starting. The mock hub does not accept an automatic energy or spending cap in its START_SESSION command, and there is no wallet or payment integration. Goals are not enforced or persisted, and drivers must stop the session themselves. Commands are asynchronous: immediate acceptance is displayed as pending; the actual session state comes from the hub. CDRs do not indicate payment. The mock hub simulates charging and does not control hardware.

## Limitations

This is an initial implementation, not production ready. Callback updates are persisted but do not yet merge into the displayed pull data. Re-registration, payment and wallet integration, enforced charging targets, detailed receipt/PDF, session detail, comprehensive analytics, and the requested full automated end-to-end and error-mode test suite are not implemented. The frontend does not yet use Tailwind or shadcn/ui.
