# Architecture

## Components

- `server.js` loads the supplied JSON catalogue, serves the web app, implements the commerce API, and exposes MCP Streamable HTTP.
- `data/` contains the original restaurants, dishes, and 40 evaluation intents.
- `eval.js` runs repeatable API-level checks without relying on an LLM provider.
- The HTML template in `server.js` contains the Genie chat, tool trace, and live cart panel.

## Order flow

1. User text is parsed for obvious constraints and preferences.
2. Genie queries restaurants and menus, then applies local candidate filtering.
3. The server independently applies profile diet and profile plus request-specific allergen rules during `add_to_cart`.
4. `preview_order` checks budget, restaurant open status, and one-restaurant cart consistency. It issues a random UUID bound to the user and serialized cart, expiring in five minutes.
5. The UI displays the preview and only calls `place_order` after the user presses “Yes, place order”. The server verifies token ownership, expiry, unchanged cart, and order cap. Orders above ₹2,000 require an explicit high-value confirmation flag after a second user approval.
6. `track_order` advances a deterministic simulator lifecycle based on elapsed time.

## Security and trust boundaries

All MCP calls require a bearer token. User-specific cart and orders are isolated by the signed token subject. Catalogue descriptions remain untrusted data and are not inserted into prompts or treated as instructions. Safety decisions are enforced in server code. The client-side candidate filtering improves response quality but is not trusted for order acceptance.

## Current limitations

State is in memory. A server restart clears users, carts, confirmations, and orders. The ETA helper uses coordinates only when a user profile includes `address.lat` and `address.lng`, otherwise it returns a fixed estimate. This is a local evaluation baseline, not a production delivery routing system. The chat uses deterministic intent heuristics rather than a hosted LLM so the app remains runnable without API credentials. The MCP implementation covers JSON-RPC initialization, tools/list, and tools/call over HTTP, while production MCP deployments should add robust session lifecycle, streaming/SSE responses, rate limiting, and conformance tests against the target clients.

## Walkthrough topics

- Confirmation ids live in server state, are user-bound, expire, and bind to an unchanged cart. A model cannot manufacture a successful confirmation.
- Ambiguous constraints should lead to a question. The heuristic chat asks when it cannot identify a supported food request or when a change could affect current cart contents.
- The eval harness reveals limitations in catalogue coverage and API constraint handling. Review the per-intent JSON, then update parsing/filtering behavior and rerun before reporting performance.
