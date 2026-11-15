@AGENTS.md

## This project

Pebble watchapp for Planning Center Services. The spec is
`../Pebble Planning Center App — Design Document.md`. Read it before changing behavior.

- Pebble SDK 4.44 (manifest version 2). C watchapp. `targetPlatforms`: aplite, basalt, chalk, diorite, emery, flint, gabbro.
- Pebble SDK docs: https://developer.repebble.com/llms.txt. Fetch the .md version of any page before using an API.
- Look up C and PebbleKit JS symbols in https://developer.repebble.com/api-index.json.
- Planning Center API docs: https://developer.planning.center/docs/ (JavaScript site; read it in a browser).

Layout:
- `src/c/` watch app. `main.c` (startup, routing), `comm.c` (AppMessage with timeout/retry),
  `data.c` (stores + persistent cache), `ui_*.c` (one file per screen).
- `src/pkjs/` phone side. `index.js` (messaging), `auth.js` (OAuth PKCE + refresh), `pco.js` (API calls),
  `sha256.js`, `prefs.js` (service type list and filter), `config.js` (client ID, login page URL, demo mode).
- `../login-page/index.html` static HTTPS page that relays the OAuth code to `pebblejs://close#`.

Rules:
- Never log tokens. Never add a client secret. Use `localStorage.setItem/removeItem`.
- No `fetch()` in pkjs (not on iOS). Read XHR results from the request object.
- Manifest version 2: PebbleKit JS may only reach the domains in `usesPermissions` (package.json):
  `planningcenteronline.com` and `rinvenom.github.io`. A new host must be added there, or the phone refuses it.
- `config.js` `DEMO_MODE` must be `false` in a release build. Demo mode serves canned data for emulator screenshots.
