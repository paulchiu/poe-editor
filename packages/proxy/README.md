# Poe Editor Proxy

A Cloudflare Worker in front of [Poe Markdown Editor](../../README.md). It serves shared documents and adds Open Graph meta tags so links show a title and snippet when shared.

## Shared links

Shared URLs put the title and snippet in the path and the compressed document in the fragment:

```text
https://poe.paulchiu.net/:title/:snippet#<content-hash>
```

For example: `https://poe.paulchiu.net/The-Raven/Once-upon-a-midnight-dreary#abc123...`

For these paths, the worker fetches the app's HTML and uses HTMLRewriter to add Open Graph and Twitter meta tags built from the title and snippet, plus the image from `?hero=<image-url>` when one is given. Path values are HTML-escaped before they go into the tags. Other requests are passed through to the app.

## Environment variables

- `ORIGIN_URL`: where the worker fetches the app from. The `dev` environment in `wrangler.toml` sets it to `http://localhost:5173`. When it isn't set, the worker fetches the request's own URL.

## Development

Run these from the repository root:

```bash
npm install

npm run dev:proxy   # proxy dev server
npm run dev         # app and proxy together
```

From this package directory:

```bash
cd packages/proxy

npm run dev           # local dev server (uses --env dev)
npm run dev:remote    # remote dev server (uses --env dev)

npm test              # watch mode
npm run test:run      # run once

npm run deploy        # deploy to Cloudflare Workers
```

## Deployment

Cloudflare Workers Git integration deploys the worker on every push to `main`, with these settings:

- Root Directory: `packages/proxy/`
- Build Command: (leave empty)
- Deploy Command: `npx wrangler deploy`

The Worker name in Cloudflare has to match `poe-editor-proxy`, the `name` in `wrangler.toml`.

To deploy by hand:

```bash
npm run deploy:proxy  # from the repo root
npm run deploy        # from this package directory
```

## wrangler.toml

`wrangler.toml` turns on compiled WASM imports, which Workers need because they can't JIT-compile:

```toml
compatibility_flags = ["nodejs_compat"]

[[rules]]
type = "CompiledWasm"
globs = ["**/*.wasm"]
fallthrough = false
```

MIT License © 2026 Paul Chiu
