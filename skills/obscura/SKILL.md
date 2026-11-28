---
name: obscura
description: Operate the Obscura Rust headless browser for web scraping and browser automation. Use when a page needs a real JavaScript runtime, when bot detection blocks a plain HTTP client, or when a task needs browser automation without running Chromium — render SPAs, dump HTML/text/markdown/links/assets/cookies, evaluate JS, capture screenshots and PDFs, scrape many URLs in parallel, and drive it over CDP with Puppeteer or Playwright, including stealth mode, proxies, timeouts and private-network rules.
---

# Obscura

Obscura is a lightweight headless browser engine written in Rust. It embeds V8,
owns the DOM and a native rendering pipeline (no Chromium), and speaks the
Chrome DevTools Protocol, so Puppeteer and Playwright can drive it as a
drop-in replacement for headless Chrome.

Use it for scraping and automation. It is not a desktop browser: there is no
tabbed UI, and long-tail web-platform behavior differs from Chromium (see
[Expectations](#expectations)).

## Install

Unpack both binaries into `~/.local/bin`:

```bash
mkdir -p ~/.local/bin
curl -L https://github.com/h4ckf0r0day/obscura/releases/latest/download/obscura-x86_64-linux.tar.gz \
  | tar xz -C ~/.local/bin
```

Swap `x86_64-linux` for `aarch64-linux`, `aarch64-macos`, or `x86_64-macos`.
Make sure `~/.local/bin` is on `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

The archive suffix selects features: no suffix = rendering (screenshots, PDF),
`-stealth` = rendering + stealth, `-no-render` / `-no-render-stealth` = smaller
build with no capture. Keep `obscura` and `obscura-worker` side by side — the
`scrape` command needs the worker binary in the same directory.

Verify:

```bash
obscura --version
obscura fetch https://example.com --eval "document.title"   # -> "Example Domain"
obscura fetch https://example.com --screenshot smoke.png     # nonempty PNG
```

For Docker, Nix, AUR, Scoop, or building from source, see
[docs/Installation.md](https://github.com/h4ckf0r0day/obscura/blob/main/docs/Installation.md).

## Mental model

- Global flags (`--stealth`, `--proxy`, `--user-agent`, `--allow-private-network`,
  `--obey-robots`, `--storage-dir`, `-v`) work **before or after** the
  subcommand. `--v8-flags` and `--port` are positional: pass `--v8-flags`
  before the subcommand, `--port` after `serve`.
- `fetch` = one URL, render, print. `scrape` = many URLs, one JS expression,
  parallel workers. `serve` = CDP endpoint for Puppeteer/Playwright.
- Output goes to stdout unless `--output` / `--screenshot` is given.
- Obscura refuses private/internal addresses by default (SSRF protection,
  checked at DNS-resolution time). Pass `--allow-private-network` for
  localhost/LAN.

## `obscura fetch <URL>`

| Flag | Default | Notes |
| --- | --- | --- |
| `--dump <FORMAT>` | `html` | `html`, `text`, `links`, `markdown`, `assets`, `original`, `cookies` |
| `-e, --eval <JS>` | — | Evaluate JS, print result as JSON |
| `-o, --output <FILE>` | — | Write dump/eval output to a file |
| `-s, --screenshot <FILE>` | — | PNG capture; render build; single URL only |
| `--wait-until <LEVEL>` | `load` | `domcontentloaded`, `load`, `networkidle2`, `networkidle0` |
| `--timeout <SECONDS>` | `30` | Navigation timeout |
| `--wait <SECONDS>` | adaptive (5s cap) | Fixed post-load delay instead |
| `--selector <CSS>` | — | Wait for a selector before dumping |
| `--file <PATH>` | — | Batch raw fetches from a URL list; `-` reads stdin |
| `--concurrency <N>` | `1` | Parallel batch fetches (with `--file`) |
| `--storage-dir <DIR>` | — | Persist cookies + localStorage |
| `--user-agent <UA>` | — | Override UA (does not change OS/TLS profile) |
| `--proxy <URL>` | — | `http://`, `https://`, or `socks5://` |
| `--stealth` | off | Fingerprint + tracker blocking (global) |
| `-q, --quiet` / `-v, --verbose` | — | Log level |

`--dump` values:

| Value | Output |
| --- | --- |
| `html` | Rendered HTML (default) |
| `text` | Plain text |
| `markdown` | DOM-to-Markdown |
| `links` | One URL per line, optional tab-separated text |
| `assets` | NDJSON, one object per external resource (DOM assets + `fetch()`/XHR) |
| `original` | Raw response body, binary-safe, bypasses the engine |
| `cookies` | JSON array of the whole jar, including HttpOnly |

```bash
# Static content
obscura fetch https://example.com --dump text

# JS-heavy SPA: wait for network to settle
obscura fetch https://example.com --wait-until networkidle0 --dump html

# Evaluate and write to a file
obscura fetch https://example.com --eval "document.querySelector('h1').textContent" -o title.txt

# Binary resource: use original, never html
obscura fetch https://picsum.photos/200/300 --dump original > photo.jpg

# Screenshot (default 1280x720; --eval runs before capture)
obscura fetch https://example.com --screenshot page.png
obscura fetch https://example.com \
  --eval "window.scrollTo(0, document.documentElement.scrollHeight)" \
  --screenshot bottom.png

# Local dev server
obscura fetch http://127.0.0.1:3000 --allow-private-network --dump text

# Batch raw fetches (one JSON status line per URL; no screenshots)
obscura fetch --file urls.txt --concurrency 8 --dump original
```

Screenshot viewport is configurable with `OBSCURA_SHOT_W` / `OBSCURA_SHOT_H`
(default `1280` / `720`).

## `obscura scrape <URL...>`

| Flag | Default | Notes |
| --- | --- | --- |
| `-e, --eval <JS>` | — | JS run on every page |
| `--concurrency <N>` | `10` | Parallel pages |
| `--timeout <SECONDS>` | `60` | Per-URL timeout |
| `--format <FORMAT>` | `json` | `json` or tab-separated `text` |
| `--proxy <URL>` | — | Inherited by every worker |
| `--stealth` | off | Global flag, inherited by workers |
| `-q, --quiet` / `-v, --verbose` | — | Log level |

```bash
obscura scrape https://a.example https://b.example \
  --concurrency 25 \
  --eval "document.querySelector('h1').textContent" \
  --format json

# URLs from stdin
cat urls.txt | obscura scrape - --eval "document.title" --concurrency 20
```

Results stay in input order. `obscura-worker` must sit beside `obscura`.

## `obscura serve` (CDP)

```bash
obscura serve --port 9222
# -> obscura listening on ws://127.0.0.1:9222
```

| Flag | Default | Notes |
| --- | --- | --- |
| `-p, --port <PORT>` | `9222` | `0` lets the OS pick |
| `--host <HOST>` | `127.0.0.1` | IP only; non-loopback needs `OBSCURA_CDP_TOKEN` (≥32 bytes) |
| `--workers <N>` | `1` | Worker processes |
| `--max-connections <N>` | `128` | Live CDP connections per worker; `0` refuses |
| `--worker-max-connections` / `--worker-max-rss` / `--worker-max-age` | — | Graceful recycling (requires `--workers` > 1) |
| `--worker-drain-timeout <SECS>` | `120` | Time a replaced worker may finish live connections |
| `--ready-file <PATH>` | — | Publish bound address after startup (`--workers 1`) |
| `--allow-file-access` | off | Permit `file://` navigation |
| `--storage-dir <DIR>` | — | Persist cookies + localStorage |
| `--font-dir <DIR>` | — | Extra fonts, repeatable (render build); required for CJK/non-Latin glyphs — system fonts are not loaded |
| `--proxy`, `--user-agent`, `--stealth`, `--allow-private-network`, `-q`, `-v` | — | Global flags |

Puppeteer (use `puppeteer-core`, not `puppeteer`):

```js
import puppeteer from 'puppeteer-core';

const browser = await puppeteer.connect({
  browserWSEndpoint: 'ws://127.0.0.1:9222',
});
const page = await browser.newPage();
await page.goto('https://example.com', { waitUntil: 'networkidle0' });
console.log(await page.title());
await browser.disconnect();
```

Playwright (use `connectOverCDP`, not `connect`):

```js
import { chromium } from 'playwright';

const browser = await chromium.connectOverCDP('ws://127.0.0.1:9222');
const context = browser.contexts()[0] || await browser.newContext();
const page = await context.newPage();
await page.goto('https://example.com');
console.log(await page.title());
await browser.close();
```

`waitUntil` semantics: `domcontentloaded` (HTML parsed), `load` (subresources,
default), `networkidle2` (≤2 connections for 500 ms), `networkidle0` (0 for
500 ms; Playwright calls this `networkidle`).

Supported surface includes `goto`/`reload`/`goBack`/`goForward`,
`evaluate`, `click`/`type`/`fill`/`focus`, `waitForSelector`/`waitForFunction`/
`waitForNavigation`, cookies, request interception, `exposeFunction`,
`content`/`title`/`url`, `screenshot` (viewport, clipped, full page), `pdf`,
and raw CDP `Page.startScreencast` (ack every frame). DOM-agent frameworks
such as browser-use connect via `DOMSnapshot.captureSnapshot` +
`Target.targetInfoChanged` + `DOM.focus`.

## Stealth

```bash
obscura --stealth fetch https://example.com --dump text
obscura serve --stealth --port 9222
```

Requires a `-stealth` build. It applies a consistent fingerprint across TLS
(wreq/BoringSSL ClientHello, ALPN, cipher order), headers, UA, `navigator`,
and WebGL; masks `navigator.webdriver` and patched natives; and blocks a
built-in tracker list (3,520 domains). Disable blocking with
`OBSCURA_BLOCK_TRACKERS=0` while keeping the TLS fingerprint.

It does **not** solve interactive Cloudflare challenges, Datadome/Akamai active
challenges, CAPTCHAs, IP-based rate limiting, or passive TCP/IP stack
fingerprinting (kernel-owned). For those, use residential proxies or run on a
matching host/VM.

Identity knobs:

```bash
OBSCURA_PROFILE=2            # pin a profile from the built-in pool
OBSCURA_ROTATE_PROFILE=1     # random profile per browser context
OBSCURA_TIMEZONE=America/New_York   # default Europe/Berlin
OBSCURA_GEOLOCATION="40.7128,-74.0060"
```

Keep profile, timezone, geolocation, and proxy region consistent; rotation
with a pinned TLS/proxy region creates a mismatch.

## Proxies and UA

```bash
obscura fetch https://example.com --proxy http://user:pass@proxy.example.com:8080
obscura fetch https://example.com --proxy socks5://127.0.0.1:1080
obscura serve --proxy http://proxy.example.com:8080
```

Obscura does **not** honor `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY`. Use
`--proxy`; `OBSCURA_PROXY` works for `serve` and direct worker invocations.

## Timeouts and limits

| Variable | Default | Effect |
| --- | --- | --- |
| `OBSCURA_NAV_TIMEOUT_MS` | `30000` | Hard ceiling per navigation |
| `OBSCURA_NAV_CHAIN_LIMIT` | `10` | Documents per navigation chain (SSO needs more) |
| `OBSCURA_SCRIPT_DEADLINE_MS` | `30000` | Page script-execution budget |
| `OBSCURA_MODULE_BUDGET_MS` | `3000` | Per-module budget for enhancement modules |
| `OBSCURA_CDP_COMMAND_TIMEOUT_MS` | `60000` | Per-command V8 deadline (`0` disables) |
| `OBSCURA_FETCH_TIMEOUT_MS` | `30000` | `fetch()`/XHR/module network timeout |
| `OBSCURA_ALLOW_PRIVATE_NETWORK` | off | Same as `--allow-private-network` |

`--v8-flags` fixes `JavaScript heap out of memory`:

```bash
obscura --v8-flags "--max-old-space-size=4096" fetch https://example.com
```

Defaults are `--max-old-space-size=4096 --max-semi-space-size=4
--optimize-for-size` on 64-bit.

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| `cannot execute binary file` | Wrong arch; check `uname -m` |
| `GLIBC_2.35 not found` | Distro older than Ubuntu 22.04; use Docker or build from source |
| macOS Gatekeeper warning | `xattr -d com.apple.quarantine ./obscura` |
| `Access to private/internal IP address ... is not allowed` | Add `--allow-private-network` |
| `--screenshot` produces nothing | Build lacks rendering; use a render-enabled archive |
| CDP client refused on non-loopback | Set `OBSCURA_CDP_TOKEN` (≥32 bytes) and send `Authorization: Bearer <token>` |
| Empty SPA shell | Raise `OBSCURA_SCRIPT_DEADLINE_MS`, then `--wait-until networkidle0` |

## Expectations

- Obscura is **not** a bundled Chromium. Long-tail CSS, service workers, some
  Web APIs, native media, GPU/compositor effects, PDF structure, and platform
  font rasterization can differ. Verify against your target site rather than
  assuming Chrome parity.
- PDF output is raster-backed: no selectable text, tagged PDF, outlines, or
  headers/footers. Use CDP for screencasting; MCP/CLI only expose still images.
- `--dump original` for anything non-HTML; the HTML path parses and rewrites
  the document.
- Live DOM mutation events are not implemented; re-request the document after
  page-side inserts.
- Rendering and stealth are separate build features; don't assume a binary has
  either — check the archive suffix.
