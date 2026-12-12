# Node liveness — Proof-of-life check

Confirms a pensioner is alive and present for a periodic review. This repo is the Node liveness version (JavaScript).

The recipient does a short liveness capture, and a pass refreshes the payment schedule.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Getting started

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Gotchas

There is no auth on this endpoint. Put it behind something before you expose it.

## Related

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Small PRs welcome. Nothing here is set in stone.
