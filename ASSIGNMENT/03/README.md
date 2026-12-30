# Assignment 03 – Portfolio Static Site

This exercise serves a static portfolio page using Express.

## Files

- `Public/index.html` – portfolio page markup
- `Public/style.css` – page styling
- `server.js` – Express static-file server
- `package.json` – project scripts and dependencies

## Run

From this directory:

```bash
npm install
node server.js
```

The server calls `express.static("public")` and listens on port `3000`. Note: the checked-in folder is named `Public` with a capital P. On case-sensitive systems, rename it to `public` or update the static path in `server.js` so both names match.

Open `http://localhost:3000` after the server starts.

## What this demonstrates

- Serving HTML and CSS as static assets
- Separating page structure from presentation
- Using Express as a lightweight local development server
