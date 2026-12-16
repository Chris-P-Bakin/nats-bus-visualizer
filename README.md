# NATS bus visualizer

Paste a `nats-server.conf` and see who can publish and subscribe to what, plus
the misconfigurations that fail silently: a pull consumer that can fetch but
never acknowledge, a stream nothing is allowed to read, a deny that quietly
cancels a grant.

Download [`index.html`](index.html) and open it in a browser. Nothing to
install, nothing to build. Press **Load an example** to see it work.

## Your config never leaves your machine

**Nothing is uploaded to a server — the parsing happens in your browser.**

That is the reason this tool exists, so don't take it on trust:

- Turn the network off and reload the file from disk. It works unchanged,
  because it never needed the network. It also runs straight from `file://`.
- Search the file for `fetch`, `XMLHttpRequest`, `WebSocket` and `sendBeacon`.
  There are none, and no external script, stylesheet or image. The page
  declares a Content-Security-Policy of `default-src 'none'`, so the browser
  itself refuses any request the page might attempt, whatever the code says.

## Checking against the running server

Optionally paste either or both of these from the broker's monitoring port
beside the config, and it reconciles what the config allows against what the
server is actually running:

```
/jsz?streams=true&consumers=true&config=true
/connz?auth=1&subs=1
```

`config=true`, `auth=1` and `subs=1` carry the fields the checks read; without
them most checks have nothing to work with and say so. The page never requests
these itself — you fetch them and paste the result.

## What it cannot see

Read these before trusting a clean result.

- **Operator mode.** With `operator`, `resolver` or `trusted_keys`, permissions
  live in JWTs, not in the file. The tool says so rather than showing an empty
  bus.
- **Anything from another server.** `leafnodes`, `cluster`, `gateway` and
  subject `mappings` are named as unmodeled, not drawn.
- **Partial denies.** A deny is subtracted only where it covers a whole grant.
  `deny ["x.>"]` against a grant on `x.y` is understood; `deny ["o.created"]`
  against `o.*` leaves the grant looking live, because the rest of it is.
- **Wildcards in the matrix** are matched as literals, so a grant of `o.*`
  shows against an `o.>` column it cannot actually reach in full.

Targets `nats-server` 2.10 and later. Anything it parses but does not model is
listed on screen by name. Credential-shaped values are masked before display.

## Reporting a bug

Open an issue, but **don't paste a real config into it** — it names your
principals, subjects and streams. Reduce it to a small made-up config that
reproduces the problem.

## Licence

MIT.
