# sc

Someone is cooked :)

## What?

`sc` is a dead man's switch, written in Go with only the standard library. You
do one action, before a deadline you choose:

- Tap a button with a passkey
- Reply to an SMS
- Call a number and type a PIN
- Run `sc alive`

If you don't, `sc` starts the cascade you set up in advance, step by step:

- Posts on Mastodon, Bluesky and X
- Phone calls that play a recorded message
- YouTube videos switched from private to public
- Emails with attachments
- Files released to trustees

Each step can wait for the one before it, have its own delay, or be cancelled
by a trustee who knows you're fine.

The interface is server-rendered HTML from the Go binary, with no JavaScript
framework. You can check in from any browser, any phone, or a landline.

## Why?

A dead man's switch is only worth something if you can trust it in both
directions. If it fires by mistake, private things go public and can't be
taken back. If it fails to fire, the reason you set it up is lost. Most
switches are a cron job on one server, which fails both ways. `sc` is built
like a piece of infrastructure that has to outlive its owner.

## Hardcore feature

A switch that can't fire by mistake, can't be stopped by one failure, and
can't be opened early:

- **No single point of failure:** `sc` runs as a 3- or 5-node cluster spread
  across different providers, with its own Raft implementation for the
  switch's state. Losing your home server, or any minority of nodes, doesn't
  stop the cascade.
- **Exactly once, for actions that can't be undone:** every step goes through
  a durable outbox with idempotency keys and a check against the provider
  before retrying, so a node that crashes in the middle of posting never
  produces a duplicate post or a skipped step.
- **Sealed until it fires:** payloads are encrypted, and the key is split
  across the nodes with Shamir secret sharing. No single node or admin can
  read a payload or fire the cascade early.
- **Check-ins you can't fake:** passkeys implemented from scratch (WebAuthn
  with its own CBOR and COSE parsing), plus a duress PIN that looks like a
  normal check-in but starts the cascade.
- **Phone calls from scratch:** its own SIP user agent, RTP and G.711 codec,
  talking to any SIP trunk. The same stack answers incoming calls for
  check-ins by phone.
- **Channels that stay alive for years:** OAuth tokens, API keys and SIP
  credentials are tested on a schedule with harmless dry runs. If any channel
  breaks while you're alive, `sc` tells you, not your contacts.

## Verifiable

- **Raft:** histories from a 5-node cluster under crashes, partitions and
  clock skew pass the Porcupine linearizability checker. A TLA+ model of the
  switch, checked with TLC, proves two properties:
  - It never fires while the owner checks in within the allowed clock skew.
  - It always fires within the deadline plus a bounded delay once they stop.
- **Exactly once:** the cascade runs against a real Mastodon instance, a real
  Asterisk server and a fake YouTube API that counts calls. Nodes are killed
  at every step of the cascade, thousands of times. The server-side counts
  show each action happened exactly once, in the declared order, every time.
- **Telephony:** SIPp's standard call scenarios pass against `sc`'s SIP stack.
  Calls through Asterisk deliver the recorded message, and the audio received
  matches the original within G.711's expected error. The codec passes the
  ITU-T G.191 reference tests.
- **Passkeys:** check-ins work with real authenticators (a YubiKey, iOS and
  Android passkeys), and malformed or replayed assertions are rejected in a
  fuzzing run.
- **Sealing:** Shamir secret sharing passes published test vectors, and any
  set of shares below the threshold decrypts nothing.
- **Game day:** a full drill with test accounts, run in CI on a schedule. A
  missed check-in produces a real post, a real call and a real public video,
  and a check-in one second before the deadline produces nothing.

## Scope

About 9 weeks: Raft and the cluster; switch state machine and TLA+ model;
outbox and exactly-once delivery; Mastodon, Bluesky, X, YouTube and email
channels; SIP, RTP and G.711; passkeys and duress PIN; Shamir sealing;
channel health checks; fault injection and game day.
