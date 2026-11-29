# news-feed-server-main

**Type:** Backend API server

## Tech stack

- Axios
- Express
- node-cron jobs
- PostgreSQL (pg)
- Winston logging
- dbmate migrations

## Project structure

```
db/
LICENSE
logs/
package-lock.json
package.json
README.md
src/
```

## Getting started

```bash
npm install
npm run dev
npm start
```

## Environment variables

Create a `.env` file (never commit it). Variables from `.env.example`:

- `NODE_ENV`
- `SERVICE_NAME`
- `SERVER_PORT`
- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `CONSOLE_LOG_LEVEL`
- `FILE_LOG_LEVEL`

## License

Proprietary. Copyright (c) 2026 One-x-agency. All rights reserved. See [LICENSE](LICENSE).
