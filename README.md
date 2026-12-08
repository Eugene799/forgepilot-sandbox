# ForgePilot preview sandbox

A static page that renders one generated app, posted to it by the ForgePilot
workspace it is embedded in. It holds no code and no data of its own: it waits
for `forgepilot-preview:render` from its parent window, replaces its own document
with the one it was handed, and the app runs in this site's origin.

The workspace embeds it with `sandbox="allow-scripts allow-forms allow-modals"`
and no `allow-same-origin`, so the frame's origin is opaque to the app: no
storage, no cookies, and no handle on the workspace page, even though the
workspace is the one that sent it the document.

## Files

- `index.html` — the shell and the single message handler.
- `_headers` — Cloudflare Pages headers: `frame-ancestors` names the workspace
  origins allowed to embed this page.

## Deploy (Cloudflare Pages, direct upload)

```bash
bunx wrangler pages deploy . --project-name=forgepilot-sandbox --branch=main
```

The page is then served from `https://forgepilot-sandbox.pages.dev`. Set that
origin as `FORGEPILOT_PREVIEW_SANDBOX_ORIGIN` on the workspace; unset, the
workspace falls back to rendering the same document in a local sandboxed frame.

## Adding an origin

`frame-ancestors` must list every workspace origin that embeds the page (the
production Worker and any local `http://localhost:3000`). A new origin that is
missing here renders a blank frame: the browser refuses to display this page
inside it, which is the intended failure.
