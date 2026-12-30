# Testing REST APIs Locally

You can test the Express exercises with curl, an API client, or the browser for simple GET requests.

## GET a collection

```bash
curl -i http://localhost:3000/api/products
```

## GET one record

```bash
curl -i http://localhost:3000/api/products/1
```

## Create a record

```bash
curl -i -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Mouse","price":650,"category":"Accessories"}'
```

## Update a record

```bash
curl -i -X PUT http://localhost:3000/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop Stand","price":950,"category":"Accessories"}'
```

## Delete a record

```bash
curl -i -X DELETE http://localhost:3000/api/products/1
```

## What to verify

1. A collection request returns JSON.
2. A valid create request returns HTTP 201.
3. Missing required fields return HTTP 400.
4. An unknown ID returns HTTP 404.
5. A successful delete uses the status documented by that exercise.
6. Restarting an in-memory example resets its data.

The examples use the Assignment 02 product API. Check the README in another exercise for its actual port and route prefix.
