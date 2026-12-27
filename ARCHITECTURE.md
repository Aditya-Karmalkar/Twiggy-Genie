# Architecture

## Components

- `server.js` serves the web UI, commerce API, and authenticated MCP Streamable HTTP endpoint.
- `data/` contains restaurant and dish catalogues plus 40 evaluation intents.
- `NVIDIA_API_KEY` enables NVIDIA NIM request interpretation. The model extracts search preferences only. If NIM is not configured or a request fails, the app uses rule-based parsing.
- `eval.js` runs repeatable API-level checks without relying on an LLM provider.
- `test.js` checks API contracts, the rendered browser script, auth isolation, checkout confirmations, and state persistence across local server restarts.

## Recommendation and chat flow

1. The chat UI extracts clear constraints and sends the original text and filters to `/api/genie/recommend`.
2. When enabled, NVIDIA NIM converts the request to structured search filters. It does not pick catalog items or alter the user's profile. Rule-derived filters are retained, restrictions are combined conservatively, and profile budget is capped on the server.
3. The server searches only the supplied catalogue and filters for open restaurants, city, price, spice, ETA, diet, allergens, and requested dish type.
4. If there is no matching candidate, the UI says so and offers a change to the request. It does not silently substitute an unrelated dish.
5. `addItem` independently enforces profile diet and profile plus request-specific allergens. The browser's candidate filtering is not trusted for order acceptance.

## Cart and confirmation flow

1. A single recommendation can be added to the cart. If there is already a cart and the user requests another dish, the chat asks whether to add from the current restaurant or replace the current cart.
2. `preview_order` checks that the cart is non-empty, within the user's budget, from one open restaurant, then issues a random UUID.
3. The server stores that UUID with the user id, a serialized cart snapshot, and a five-minute expiry. This lets `place_order` verify that the same user explicitly previewed the unchanged cart. A model or client cannot invent a valid confirmation by itself.
4. The UI calls `place_order` only after the user confirms in the order modal. Orders over ₹2,000 require a second explicit confirmation.
5. `track_order` advances a deterministic demo lifecycle based on elapsed time.

## Ask versus act

The app acts when it can identify a supported food request and find an eligible catalogue match. It asks when the request is ambiguous, no safe match exists, or the user wants to change a non-empty cart. Checkout always goes through a separate preview and explicit confirmation. NIM interprets language but does not get authority to add or place orders.

## State and deployment

Locally, user profiles, carts, orders, confirmations, and favourites are atomically saved to `.twiggy-state.json` by default. On Render's free tier, the service has ephemeral storage. State can reset after a restart or redeploy, and the service can spin down after inactivity. This is a demo deployment. Durable order data would require a persistent disk on a paid single-instance service or a managed database.

## Evaluation and limitations

The 40-intent harness is an API constraint and catalogue coverage check. It does not measure LLM quality or claim hidden-test performance. The latest local run passed 39 of 40 intents with zero constraint violations. Intent 34 has no vegetarian, tree-nut-safe dessert under ₹150 in the supplied Hyderabad catalogue. The UI reports the no-match case and offers another budget or closest options, while the harness still counts the missing catalogue item as a miss.

The ETA helper uses address coordinates only when they are available. Without coordinates it uses a fixed estimate. This is not a production routing system. The MCP implementation supports JSON-RPC initialization, `tools/list`, and `tools/call` over HTTP. Production MCP deployments should add broader conformance tests and rate limiting.
