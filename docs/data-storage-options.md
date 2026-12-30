# Data Storage Options in the Workshop

The exercises demonstrate simple ways to hold application data. Each option has different trade-offs.

| Approach | Data survives restart? | Best suited for | Main limitation |
| --- | --- | --- | --- |
| In-memory array | No | Small route demonstrations | Data resets when the process stops |
| JSON file | Yes, on the same machine | Simple local exercises | Concurrent writes and scaling need care |
| Database | Yes | Multi-user applications | Requires setup, schema/design, and connection management |

## In-memory arrays

An array is easy to understand and useful when learning GET, POST, PUT, and DELETE routes. It is not durable storage.

## JSON files

A JSON file can preserve data between restarts. The application should handle missing files, invalid JSON, and write failures. Multiple simultaneous writes can overwrite each other if not coordinated.

## Databases

A database is a better fit when an application needs durable records, concurrent access, querying, indexes, and controlled access. Choose a database based on the data model and deployment requirements.

## Choosing for an exercise

Use the simplest storage option that meets the learning objective. When moving beyond a classroom demo, plan for validation, backups, access control, error handling, and deployment configuration.
