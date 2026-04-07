<h1 align="center">TradeNest</h1>

<p align="center">
	Full-stack trading platform clone with a public landing site, a trading dashboard, and a Node.js backend API.
</p>

<p align="center">
	<img src="./assets/tradenest-banner.svg" alt="TradeNest project banner" width="920" />
</p>

<p align="center">
	<img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=000000" alt="Frontend React" />
	<img src="https://img.shields.io/badge/Dashboard-MUI-007FFF?style=for-the-badge&logo=mui&logoColor=ffffff" alt="Dashboard MUI" />
	<img src="https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=ffffff" alt="Backend Node.js" />
	<img src="https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=ffffff" alt="Database MongoDB" />
</p>

<p align="center">
	<a href="#overview">Overview</a> •
	<a href="#architecture">Architecture</a> •
	<a href="#tech-stack">Tech Stack</a> •
	<a href="#project-structure">Project Structure</a> •
	<a href="#getting-started">Getting Started</a> •
	<a href="#api-endpoints">API Endpoints</a> •
	<a href="#troubleshooting">Troubleshooting</a>
</p>

---

## Overview

This repository contains a multi-app trading platform demo:

- `frontend` -> Public landing pages (`/`, `/about`, `/product`, `/pricing`, `/support`, `/signup`)
- `dashboard` -> Logged-in style trading dashboard (holdings, positions, orders, watchlist)
- `backend` -> Express + MongoDB API for holdings, positions, and order placement

The backend includes a safe fallback mode when MongoDB is unavailable, so the UI can still run for demo/testing.

## Architecture

```mermaid
flowchart LR
	A[Frontend App\nReact + React Router\nPort 3000] --> C[Backend API\nExpress + Mongoose\nPort 3002]
	B[Dashboard App\nReact + MUI + Charts\nPort 3001] --> C
	C --> D[(MongoDB)]
```

## Tech Stack

| Layer | Stack |
|---|---|
| Frontend | React 18, React Router, CSS |
| Dashboard | React 18, MUI, Axios, Chart.js |
| Backend | Node.js, Express, Body Parser, CORS |
| Database | MongoDB, Mongoose |
| Tooling | npm, nodemon, CRA scripts |

## Project Structure

```text
TradeNest/
|- backend/
|  |- model/
|  |- index.js
|  |- package.json
|  |- .env
|- frontend/
|  |- src/
|  |  |- landing_page/
|  |- package.json
|- dashboard/
|  |- src/
|  |  |- components/
|  |- package.json
|  |- .env
|- README.md
```

## Getting Started

### 1) Prerequisites

- Node.js 18+
- npm
- MongoDB connection string (for full backend functionality)

### 2) Clone and install

```bash
git clone <your-repo-url>
cd <repo-folder>

cd backend && npm install
cd ../frontend && npm install
cd ../dashboard && npm install
```

### 3) Environment setup

Copy `backend/.env.example` to `backend/.env` and update values:

```env
MONGO_URL=<your_mongodb_connection_string>
PORT=3002
```

Copy `dashboard/.env.example` to `dashboard/.env`:

```env
PORT=3001
```

### 4) Run all apps (three terminals)

Terminal 1:

```bash
cd backend
npm start
```

Terminal 2:

```bash
cd frontend
npm start
```

Terminal 3:

```bash
cd dashboard
npm start
```

Open:

- Frontend: `http://localhost:3000`
- Dashboard: `http://localhost:3001`
- Backend API: `http://localhost:3002`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/allHoldings` | Returns holdings list |
| GET | `/allPositions` | Returns positions list |
| POST | `/newOrder` | Creates a new order |

## Troubleshooting

### MongoDB DNS/SRV error

If you see an error similar to `querySrv ECONNREFUSED`, check:

- Your internet/DNS access
- MongoDB Atlas network access/whitelist
- Connection string format (`mongodb+srv://...` vs `mongodb://...`)

When DB is unavailable, backend stays up in demo mode and returns empty datasets.

### Port conflicts

- Frontend default: `3000`
- Dashboard fixed: `3001`
- Backend default: `3002`

If a port is occupied, stop the existing process or change the app port in `.env`.

## Contributing

Contributions are welcome. Please open an issue first to discuss major changes.

See `CONTRIBUTING.md` for the workflow.

## Acknowledgements

- This project is inspired by the educational Zerodha clone repository by apna-college.
- Original reference: https://github.com/apna-college/Zerodha

## Notes

- This project is intended for learning and portfolio demonstration.
- Base project inspiration/reference: apna-college Zerodha educational repository.
