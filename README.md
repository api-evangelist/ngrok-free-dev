# Removed from the API Evangelist catalog

This entry was removed on **2026-12-31** as a catalog-hygiene correction. It was not a
removal request — no owner asked for it, and no company was taken down.

## Why

`ngrok-free.dev` is **ngrok's own free-tier tunnel domain**. A hostname under it is a
temporary forwarding address for whoever ran the `ngrok` command, so the registrable
domain belongs to the tunnelling service rather than to any publisher.

This entry should never have existed:

- It was scored against ngrok's landing page and ngrok's own `.well-known` files, not
  against any publisher's API surface.
- **19 unrelated publishers** sit behind that single domain in the MCP registry, and every
  one of them derives this same slug — so the next one catalogued would have silently
  overwritten the last.

The slug-minting guard was fixed forward so the whole tunnel family (ngrok, Serveo,
localtunnel, localhost.run, Microsoft dev tunnels) can no longer be mistaken for a company.

## This is not about the publisher

No judgement is implied about any software published through an ngrok tunnel. What is
delisted here is the **tunnel-domain pseudo-company**, not a business. Any publisher
previously collapsed into this entry is welcome in the catalog under a domain of its own,
on the ordinary terms — nothing is owed and no fee applies.

**ngrok itself** (ngrok.com) is a real company and remains listed and unaffected.

## Removal requests

To ask for a listing to be removed, open an issue on this repository or write to
`info@apis.io`. Removal is free and honored on request.
