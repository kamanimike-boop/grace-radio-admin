# Grace Radio Admin — Base44 notes

## What this is
A single self-contained `index.html` static page: an admin panel for "Grace Radio".
It uses Firebase Auth + Realtime Database, loaded via ES module imports from the
`gstatic.com` CDN (firebasejs 10.12.2). The Firebase web config (apiKey, projectId,
databaseURL, etc.) is hardcoded in the file — these are public client identifiers;
Firebase security relies on Auth + database security rules, not API-key secrecy.

## Running it
`docker compose -f docker-compose.base44.yml up -d` — nginx:alpine serves
`index.html` (bind-mounted read-only) on host port 3000. No build step, no backend,
no database service. Edits to `index.html` are reflected on browser refresh.

## Secrets
None required to boot. Login requires a valid Firebase Auth account in the
project's own Firebase console, but that is the user's existing project — no
credentials are needed for the app to load and render the login page.

## Verify it works
`curl -sf -H "Host: external-preview.example.com" http://localhost:3000/` returns
the HTML (contains `<title>Grace Radio Admin</title>`).
