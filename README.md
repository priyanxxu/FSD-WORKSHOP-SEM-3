# FSD Workshop – Semester 3

A collection of Full Stack Development (FSD) workshop assignments and class exercises completed while learning JavaScript, Node.js, Express, REST APIs, and frontend development.

## Repository map

| Folder | What it contains |
| --- | --- |
| `ASSIGNMENT/01` | Student record manager using Node.js HTTP and JSON-file storage |
| `ASSIGNMENT/02` | Express REST API for product CRUD operations |
| `ASSIGNMENT/03` | Static portfolio served with Express |
| `ASSIGNMENT/04` | Help-desk request manager with frontend and CRUD API |
| `ASSIGNMENT/05` | Express file-download example and static frontend |
| `CLASS TASK` | Daily JavaScript, DOM, event, Express, MongoDB, and REST API exercises |

## Prerequisites

- Node.js (use a current LTS release)
- npm
- A browser and a code editor

Check your installation:

```bash
node --version
npm --version
```

## Run an assignment

Each assignment is a separate exercise and may have its own dependencies. Open a terminal in the relevant folder, install its dependencies when a `package.json` is present, and run the script defined there.

Example for the Express product API:

```bash
cd ASSIGNMENT/02
npm install
node server.js
```

Then visit `http://localhost:3000/api/products`.

For assignments using ES modules, follow the `type` setting in that folder's `package.json`. Do not assume every folder uses the same port or start command.

## Learning topics

- JavaScript fundamentals and browser DOM interaction
- Node.js modules, events, and HTTP servers
- Express middleware and routing
- REST conventions: GET, POST, PUT, and DELETE
- JSON request/response handling
- Reading and writing local JSON files
- Serving static frontend assets

## Important notes

- Several exercises use in-memory arrays or local JSON files. Their data may reset when the server restarts or may be suitable only for local practice.
- Start each exercise from its own directory so relative file paths resolve correctly.
- Do not commit `node_modules`, credentials, API keys, or local environment files.
- These are learning exercises, not production-ready services.

## Author

Maintained by [@priyanxxu](https://github.com/priyanxxu).
