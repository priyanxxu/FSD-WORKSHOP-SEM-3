# HTTP Status Codes Quick Reference

HTTP status codes tell the client whether a request succeeded and what happened.

| Code | Meaning | Typical API use |
| --- | --- | --- |
| 200 | OK | Successful GET or update with a response body |
| 201 | Created | A resource was created successfully |
| 204 | No Content | Successful operation with no response body |
| 400 | Bad Request | Missing or invalid request data |
| 401 | Unauthorized | Authentication is required or invalid |
| 403 | Forbidden | The caller is authenticated but not allowed |
| 404 | Not Found | The requested route or record does not exist |
| 409 | Conflict | The request conflicts with current resource state |
| 500 | Internal Server Error | An unexpected server-side failure occurred |

## Express examples

```js
app.post('/items', (req, res) => {
  const { name } = req.body;

  if (!name || !name.trim()) {
    return res.status(400).json({ message: 'Name is required' });
  }

  const item = { id: 1, name: name.trim() };
  return res.status(201).json(item);
});

app.delete('/items/:id', (req, res) => {
  // Delete the matching item after validating its ID.
  return res.status(204).send();
});
```

Choose a status code that matches the result. Avoid returning 200 for every outcome, and keep error response shapes consistent across routes.
