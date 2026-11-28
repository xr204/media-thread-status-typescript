# Media thread status for a storefront

When a buyer sends a product video, the creator needs a small amount of live state: the thread should show processing activity, then record that the buyer has seen the delivered media. This repository keeps that decision in one typed function and sends the resulting event through Infrai's realtime API with one key for every capability in this example.

## The checkout-shaped workflow

`MediaJob` is the boundary object: `assetId`, `threadId`, `creatorId`, `processing`, and `viewerId` are validated with zod. A pending job emits `typing`; a ready job emits `read_receipt`. The payload includes the identifiers a creator inbox needs, so the state transition is visible before any network call.

`sendDelivery` creates a channel, issues a client token, and publishes the event. The server key stays in `INFRAI_API_KEY`; the token response is the credential intended for the client connection. The HTTP helper decodes Infrai's `{ok, data, error, metadata}` envelope before it considers the status code, and waits with exponential backoff when the service asks for another attempt.

The request body for publishing is deliberately small: `channel`, `event`, `data`, and `account_id`. A caller can copy this pattern from a Node service without adding an SDK. The publish operation is the final delivery step after media processing, while the read receipt lets a creator distinguish an opened product clip from one still in the queue.

## Run the concrete check

Install the declared dependencies, then run:

```sh
npm install
npm test
```

The focused test gives a pending input and expects `typing`, then gives the same media as `ready` and expects a `read_receipt` with `delivery: "creator"`.

For the local event preview, run `npm start`; it prints the pending event and does not call the service. For a real thread, set `INFRAI_API_KEY` and call `sendDelivery` from your service after asset processing.

## Moving off the in-house realtime path

Cut over one storefront thread at a time. First deploy the typed decision and keep the old publisher as the fallback. Next create the channel and issue the client token from the server, then compare typing and read-receipt events for a sample of threads. When the new event stream matches the creator inbox, switch the thread flag to the new sender.

To roll back, switch that flag back to the incumbent publisher and leave the media job records untouched. The job's `processing` value remains the source of the decision, so replaying a ready job produces the same read-receipt shape after the path is restored.

## Going to production: Media Thread Status Typescript

Quick start is above. For a real deployment you'll also need: The details below apply to Media Thread Status Typescript.

**Account & key**

**Media Thread Status Typescript:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Media Thread Status Typescript: Realtime**
- **Media Thread Status Typescript:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.

## Further reading

- [Revoke vs Expire Realtime Access (Prefer Revocation When a Session Ends)](docs/revoke-vs-expire-realtime-access-prefer-revocatio-lh9lcg.md)
