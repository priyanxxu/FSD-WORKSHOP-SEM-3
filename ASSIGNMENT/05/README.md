# Assignment 05 – Static Files and Downloads

This exercise uses Express to serve a frontend and expose downloadable text files.

## Files

- `server.js` – Express server and download route
- `public/index.html` – browser interface
- `files/` – sample text files for download
- `package.json` – dependencies and scripts

## Run

```bash
npm install
node server.js
```

The server listens on port `5000`. Open `http://localhost:5000`.

## Download route

`GET /files/:filename` asks Express to download a file from the local `files` directory. The sample files include `backend.txt`, `fsd.txt`, and `react.txt`.

## Security note

The current route joins the supplied filename to the files directory. For a production implementation, validate the requested filename against an allowlist and verify the resolved path remains inside the intended directory.
