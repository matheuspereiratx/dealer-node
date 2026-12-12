# dealer handover check for Node liveness

Confirms the buyer at vehicle handover. Written in JavaScript, targeting Node liveness.

Sales staff capture a selfie and match it to the ID from the finance paperwork.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Getting started

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Notes

There is no auth on this endpoint. Put it behind something before you expose it.

## Full pipeline

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Happy to take fixes — open an issue if something looks off.
