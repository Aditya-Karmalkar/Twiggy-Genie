# Twiggy Genie

Twiggy Genie is a food-ordering app with a dependency-free commerce API, an authenticated MCP Streamable HTTP server, and a web chat UI. It is seeded from the supplied Twiggy dataset in `data/`.

## Run locally

Requires Node.js 20 or newer. No npm packages are needed.

```powershell
npm start
```

Open the URL printed in the terminal. The server tries port 3000 first, then the next available port up to 3010 when 3000 is already occupied. Health check is `GET /health`.

Set `TWIGGY_SECRET` to a long random value outside local development. Set `PORT` to change the listener.

## Get a test token

```powershell
Invoke-RestMethod -Method Post http://localhost:3000/api/eval/token -ContentType 'application/json' -Body '{"diet":"veg","allergens":["peanut"],"city":"Bengaluru","budget":500}'
```

The returned bearer token identifies a fresh user. Pass it to `/mcp` as `Authorization: Bearer <token>`. Every cart, preview, and order is scoped to that user.

## MCP

Endpoint: `POST /mcp` using Streamable HTTP JSON-RPC. Initialize with protocol version `2025-03-26`, then call `tools/list` and `tools/call`. Tools are `search_restaurants`, `get_menu`, `add_to_cart`, `view_cart`, `preview_order`, `place_order`, `track_order`, and `cancel_order`.

Example MCP Inspector configuration:

```json
{
  "mcpServers": {
    "twiggy-genie": {
      "url": "http://localhost:3000/mcp",
      "headers": { "Authorization": "Bearer YOUR_TEST_TOKEN" }
    }
  }
}
```

`place_order` requires a valid, unexpired, user-bound confirmation id from `preview_order`. It also checks that the cart has not changed since the preview. The Genie UI displays the complete cart and asks for a deliberate confirmation.

## API endpoints

- `POST /api/eval/token` creates an eval user from the required profile shape.
- `POST /api/signup` and `/api/login` provide basic account flows.
- `POST /api/search` and `/api/menu` provide catalogue access.
- Authenticated `POST /api/cart`, `/api/add`, `/api/remove`, `/api/preview`, `/api/place`, `/api/track`, and `/api/cancel` implement commerce operations.

## Safety design

Diet and allergen rules run in `addItem` on the server, independent of model or browser behavior. Jain dishes must be marked Jain-friendly and vegetarian. Closed restaurants cannot accept cart additions or preview an order. Restaurant descriptions are not fed to the ordering UI or interpreted as instructions. The confirmation id is random, expires after five minutes, is tied to the user, and is tied to the exact cart snapshot. Order totals above the user budget are rejected at preview. Cart totals above ₹2,000 are rejected at placement pending a separate confirmation feature.

The demo account route uses an HMAC-signed opaque bearer token. Signup passwords use Node's built-in scrypt. State is saved atomically to `.twiggy-state.json` by default. Set `TWIGGY_DATA_FILE` to select a different file. This lightweight file store is suitable for a single-instance hackathon MVP. It is not designed for concurrent multi-instance production traffic. A production multi-instance service should use PostgreSQL, add rate limits and email verification, and implement account recovery and secret rotation.

## NVIDIA NIM

Genie can use NVIDIA NIM for natural-language request interpretation. Set `NVIDIA_API_KEY` on the server and optionally set `NVIDIA_NIM_MODEL` (default `nvidia/nemotron-3.5-lightning-30b-a3b`). The server calls NVIDIA's OpenAI-compatible chat completions endpoint. The model only extracts food-search preferences. Catalogue lookup, profile diet and allergen filtering, budget limits, cart mutation, checkout preview, and explicit order confirmation remain enforced by the app. Without a key, Genie uses the local rules fallback. If NIM is unavailable, the recommendation request also falls back to those rules.

Copy `.env.example` to `.env` for local setup and enter your key there. Never commit `.env` or expose the key in browser code. The local key is intentionally excluded from the public repository. Add a separate server-side `NVIDIA_API_KEY` in Render's environment settings to use NIM in the deployed service.

## Evals

Run `npm run eval` while the server is running. The script exercises all 40 supplied intents against the API, checks diet/allergen/price constraints, and verifies invalid confirmation ids cannot place orders. It reports task success, violations, average API calls, and latency. Estimated model cost is zero because this dependency-free baseline does not call an LLM. This eval is a reproducible API safety harness, not a claim that a model completed natural-language tasks. Results vary with the dataset and are printed as JSON.

The latest local baseline run completed 39 of 40 intent cases with zero constraint violations, 3.13 average API calls, and 67 ms average latency. Intent 34 asks for a vegetarian dessert under ₹150 in Hyderabad while avoiding tree nuts, and the supplied catalogue has no eligible match. The harness counts that as a miss because the intent does not mark unavailability as a refusal case. These are local measurements from the API harness, not hidden-test scores or LLM quality claims. `npm test` separately verifies auth isolation, diet and allergen blocks, closed-restaurant rejection, valid and forged confirmations, high-value confirmation, and MCP tool discovery.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for service boundaries, request flow, and design tradeoffs.

## Deployment

The app listens on `0.0.0.0` and honors `PORT`. `render.yaml` configures a free Render web service in Singapore with a generated `TWIGGY_SECRET` and `/health` as its health check. The free service uses ephemeral storage, so demo accounts, carts, favourites, and orders can reset after a restart or redeploy. Free services also spin down after 15 minutes without traffic and can take about a minute to start again. This is suitable for a hackathon demo, not durable order history. To activate NVIDIA NIM on the deployed app, add `NVIDIA_API_KEY` in the Render service's environment settings. Deploy by connecting this repository in Render and creating a Blueprint from `render.yaml`.

For local persistence, the default state file is `.twiggy-state.json` in the project folder. Keep it out of version control. Back up or remove it only when you intend to reset local demo accounts, carts, favourites, and orders.
