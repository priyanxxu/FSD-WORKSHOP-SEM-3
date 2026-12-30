# Backend Security Basics

These practices help make workshop APIs safer. The current exercises are learning examples and should not be treated as production-secure.

## Validate input

- Check that required fields exist and have the expected type.
- Trim user-provided text where appropriate.
- Validate numeric values with `Number.isFinite()`.
- Enforce reasonable length limits.
- Reject unexpected values rather than trusting browser-side validation.

## Protect sensitive configuration

- Store secrets in environment variables.
- Keep `.env` files out of Git.
- Provide a safe `.env.example` containing placeholder values only.
- Rotate any credential that was accidentally committed.

## Handle files carefully

- Do not concatenate untrusted filenames into filesystem paths without validation.
- Resolve the requested path and verify it stays inside the intended directory.
- Prefer an allowlist of downloadable filenames.

## Configure access

- Restrict CORS to the frontend origins that actually need access.
- Add authentication and authorization before exposing private data.
- Apply rate limits to public endpoints where appropriate.
- Use HTTPS for deployed applications.

## Handle errors

Return helpful client messages without exposing stack traces, filesystem paths, secrets, or internal implementation details.

## Before deployment

- [ ] Review dependencies and remove unused packages.
- [ ] Check that secrets are not tracked by Git.
- [ ] Validate every route's input.
- [ ] Restrict CORS and file access.
- [ ] Use persistent, appropriately protected storage.
