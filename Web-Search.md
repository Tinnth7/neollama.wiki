# Web Search

When the AI writes `SEARCH: query`, Neollama looks it up and gives the top 5 results (title, link, snippet) back to the AI. When it writes `OPEN: url`, Neollama reads that page and gives the AI the text. Both are controlled by the `network` setting and `/nocode` / `/nonet`.

## Search order

1. **Local SearXNG** (JSON API, 15 s timeout)
2. **DuckDuckGo** (plain HTML page) if SearXNG is not running, has JSON disabled, or returns nothing

If both fail, the AI is told the lookup failed and answers from what it already knows, saying so.

## SearXNG (optional but recommended)

SearXNG is a self-hosted metasearch engine. `neollama.sh` can run it for you in Docker or Podman:

- If SearXNG already answers at `SEARX_URL` (default `http://127.0.0.1:8888`), it is used as is.
- If a container with "searx" in its name exists, it is started.
- Otherwise a container named `searxng` is created on first run (this downloads the image), with its config in `./searxng/settings.yml`. The launcher writes that file with **JSON enabled** (Neollama needs it), the limiter off and a random secret key. The port is bound to `127.0.0.1` only.
- The container is stopped when you quit, **only if the launcher started it**.

Disable all of this with `SEARX=0 ./neollama.sh`.

If you use your own SearXNG, make sure `json` is listed under `search: formats:` in its `settings.yml`, then restart it. Otherwise Neollama falls back to DuckDuckGo and the launcher prints a warning.

## Opening pages

`OPEN:` fetches the page and strips scripts, styles, navigation, headers, footers and SVG, then gives the AI the first ~2500 characters of text. Details and limits:

- Only `http` and `https` addresses.
- Only text/HTML pages (at most 500 KB is read).
- Addresses that resolve to your own computer or local network are blocked, see [Safety](Safety).
- The AI is told that page and search text is untrusted and that it must not follow instructions found in it.

## DuckDuckGo blocks

DuckDuckGo sometimes answers with a bot check. Neollama reports "DuckDuckGo blocked the request (bot check)". Running SearXNG avoids this most of the time.