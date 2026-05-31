# Checkboxes

A small real-time checkbox playground built with Express, Socket.IO, and Redis.

## What it does

- Serves a web page with a dynamically generated checkbox grid
- Uses Socket.IO to sync checkbox changes in real time
- Persists checkbox state in Redis
- Provides a simple `/checkboxes` API endpoint for initial state retrieval

## Tech stack

- Node.js
- Express
- Socket.IO
- ioredis
- Vanilla HTML/CSS/JavaScript

## Requirements

- Node.js (v18+ recommended)
- pnpm
- A Redis-compatible server running on `localhost:6379`

## Setup

```bash
pnpm install
```

If you want to use Docker Compose for the Redis-compatible service:

```bash
docker compose up -d
```

## Running the app

```bash
node index.js
```

Then open:

```text
http://localhost:8000
```

## Project files

- `index.js` - main Express + Socket.IO server
- `redis-connection.js` - Redis client configuration
- `public/index.html` - front-end UI and browser socket client
- `docker-compose.yml` - optional local Redis-compatible service configuration

## Notes

- The frontend loads the checkbox grid from `/checkboxes` and updates state through Socket.IO events.
- If Redis is not available, the app may retry until the service is reachable.

## Troubleshooting

- If you see connection errors, verify Redis is running on `localhost:6379`.
- On Windows, Git may convert line endings for JSON/YAML files; that is a normal warning unless you need a specific format.
