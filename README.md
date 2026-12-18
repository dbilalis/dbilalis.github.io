# dbilalis.github.io

Personal GitHub Pages site, served at **https://dbilalis.github.io**.

## What's here

- **`index`** — a small personal landing page ("My GitHub Page").
- **`msx/`** — a [Media Station X](https://msx.benzac.de/info/) service that opens
  Stremio on a TV. The site hosts the start/content JSON that MSX loads:
  - `msx/start.json` — MSX start parameter pointing at `msx/data/content.json`
  - `msx/data/content.json` — the link MSX opens (the Stremio web shell)

  See [`msx/README.md`](msx/README.md) for the full setup tutorial.

## How MSX uses this site

On a TV running Media Station X, set the Start Parameter to `dbilalis.github.io`.
MSX fetches `msx/start.json`, which forwards to `msx/data/content.json`, which in
turn opens Stremio in the TV's browser.

## Development

This is a static site — no build step. Edit the files and push to `main`; GitHub
Pages publishes automatically.
