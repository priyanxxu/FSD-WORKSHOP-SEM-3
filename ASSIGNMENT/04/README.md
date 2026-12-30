# Assignment 04 – Help-Desk Request Manager

A browser-based request manager backed by an Express API and a local JSON data file.

## Files

- `index.html`, `style.css`, `index.js` – frontend form and request list
- `backend.js` – Express server and CRUD routes
- `requests.json` – local request data
- `package.json` – dependencies and project configuration

## Run

```bash
npm install
node backend.js
```

The server listens on port `3000`. Open `http://localhost:3000`.

## API reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/requests` | List all requests |
| GET | `/api/requests/:id` | Get one request |
| POST | `/api/requests` | Create a request |
| PUT | `/api/requests/:id` | Update a request |
| DELETE | `/api/requests/:id` | Delete a request |

A request uses `studentName`, `email`, `category`, `description`, and `priority` fields. The create route requires all five fields.

## Data and limitations

Requests are stored in `requests.json`; this is suitable for a local exercise, not concurrent production use. The current server enables permissive CORS, so restrict allowed origins before deploying it publicly. Use a database and stronger validation for a production application.
