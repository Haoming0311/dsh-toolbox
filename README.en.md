# dsh-toolbox

A toolbox inside the DSH Web GUI: one more row in the left navigation (inside the drawer on phones) that opens a right-side drawer — full screen on phones, closable at any time, with measurements continuing in the background.

On desktop the main page **makes room**: the drawer takes width, the chat content shifts left instead of being covered. In narrow windows (content under ~640 px after shifting) the left navigation also collapses into an icon rail, and restores when the panel closes. The drawer width adapts between 424 px and 340 px.

## The friction this removes

- When the model says "the network is slow", you cannot tell whether it is the model, a proxy, or your Wi-Fi — so you guess.
- Verifying means opening a speed-test site and a packet tool in another tab, then pasting the conclusion back into the chat.

## After installing

- One sidebar row: connection type (LAN / Tailscale / public, Wi-Fi band, channel, rate, signal), one-click health check, speed test and quality monitor in a single drawer.
- Speed tests are server-timed with four concurrent streams; closing the drawer does not stop them, and the chart is there when you return.
- Results are summarised and copied into the conversation in one click, so the model no longer has to guess which hop is slow.
- On desktop the page makes room instead of being covered; on phones the drawer is full screen.

## Features

| Area | What it does |
|---|---|
| Connection | Refreshed on open: LAN / loopback / Tailscale / public, client IP, local address, public egress, Wi-Fi band, channel, rate and signal |
| One-click check | Opening the panel runs a **light** check (~1–2 s, small requests only); the button runs a **full** check (gateway ping, DNS, public egress) and grades it good / fair / poor with suggestions |
| Speed test | Quick 20 MB / standard 100 MB / extreme 500 MB / 30 s continuous / custom (download, upload, duration). Server-side timing, 4 concurrent streams, live chart — keeps running after you close the panel |
| Quality monitor | 30 s / 1 min / 3 min low-traffic sampling (a small request every 0.3 s) producing a latency chart, packet loss and stall spikes — for "it feels laggy", not for bandwidth |
| History | Checks, speed tests and monitors are stored locally (localStorage, last 40), and each speed test is compared with the previous one |
| Auto patrol | While the page is open, 3 light probes every 3/5/10 minutes; a red dot on the nav entry and an in-panel hint when the network degrades |
| Share / report | Builds a short summary (connection type, check result, speed, monitor, advice) with one-click copy |

## Implementation

- **Host `index.js`** registers `/api/toolbox/net/*` through `ctx.connection.fetch.register` (download stream, upload stream, info, diagnostics, server timing, status) and inlines `client.css` / `client.js` into `index.html` via the official `webserver/index-inject` hook. The host reads this file once at startup; CSS and JS are read on every page load, so UI changes need no restart.
- **Client `client.js`** is pure DOM injection — no React dependency, no layout changes to DSH. The measurement engine is decoupled from the panel: close the panel and the job keeps running; reopen it and you see live state. A dot on the nav row and a 2 px progress line at the top indicate a background job.
- **Auth**: routes live under `/api` and inherit the connection layer's Host/Origin + cookie checks.

## How measurement works

| Item | Method |
|---|---|
| Download | `GET /api/toolbox/net/download?mb=N` streams N × 1 MiB of random data; the client counts as it reads, and the number is **server-timed** |
| Upload | `POST /api/toolbox/net/upload`; the browser posts a random Blob, the server counts bytes and returns first-byte → last-byte duration |
| Latency / jitter / loss | Repeated small requests to `/api/toolbox/net/info`; timeouts count as loss |

> Running it on the same machine goes over loopback, where numbers inflate to GB/s levels — the panel labels that case as "local loopback".

## Install / update

```sh
dsh plugin --profile web add github:Haoming0311/dsh-toolbox
```

> npm hosts a **different, same-named** package `dsh-toolbox` (stock tracking + novel reader). `dsh plugin add dsh-toolbox` installs the wrong one; use the `github:` source above, or the scoped npm name `@hao0311/dsh-toolbox`.

For development, this directory ships a sync script that copies it into `~/.dsh/profiles/web/node_modules/dsh-toolbox/` and adds an `insert:` entry inside a marker block of `cordis.patch.yml` (idempotent):

```powershell
powershell -NoProfile -File D:\Workspaces\DSH\plugins\dsh-toolbox\install.ps1
```

- **Only `client.js` / `client.css` changed**: run install.ps1 and reload the page — no DSH restart.
- **`index.js` changed**: restart DSH (plugins load at startup).

## Adding your own tool

```js
window.DSHToolbox.register({
  id: 'my-tool',          // unique
  title: 'My tool',
  hint: 'one line',       // optional
  render(container) {     // draw into a plain DOM node
    container.textContent = 'hello';
  },
});
```

Registration order is the order shown under "more tools" at the bottom of the panel.

## Self-check

- Search the page source for `__DSH_TOOLBOX__` (the host-injected global reporting injected lines and route status).
- Request `/api/toolbox/net/info` directly; it should return `{ ok: true, ip, host, ... }`.
- Local verification scripts: `.cdp-verify/cdp-toolbox.js` (desktop/mobile screenshots) and `.cdp-verify/cdp-toolbox-func.js` (click through checks, speed test, monitor, background continuation).

## License

MIT
