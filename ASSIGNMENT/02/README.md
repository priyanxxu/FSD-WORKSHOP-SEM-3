# Assignment 02 – Express Product API

A small REST API built with Express. Product records are currently stored in an in-memory array, so changes are lost when the server restarts.

## Run

```bash
npm install
node server.js
```

The API listens on port `3000` by default and uses `process.env.PORT` when provided.

## Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/products` | List all products |
| GET | `/api/products/:id` | Get one product |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/:id` | Replace a product |
| DELETE | `/api/products/:id` | Delete a product |

## Example request

```bash
curl http://localhost:3000/api/products
```

Create a product with JSON:

```bash
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Keyboard","price":1800,"category":"Electronics"}'
```

The create and update routes require `name`, `price`, and `category`. Unknown product IDs return HTTP 404; invalid or missing fields return HTTP 400.

## Implementation notes

- `express.json()` parses incoming JSON request bodies.
- Product IDs are generated from an incrementing counter.
- Data is not persisted to a database or file.
