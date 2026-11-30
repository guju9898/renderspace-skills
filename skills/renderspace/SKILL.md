---
name: renderspace
description: Turn a job-site photo into a photorealistic design concept render in about 30 seconds using the Renderspace API. Use when a user wants to visualize a finished landscape, exterior, or interior project from a photo of the actual site — e.g. showing a client a pool, backyard, patio, remodel, or room design before quoting or building. Requires a Renderspace API key (Professional or Business plan) in the RENDERSPACE_API_KEY environment variable.
---

# Renderspace

Renderspace turns a photo of a real job site into a photorealistic concept render in about 30 seconds, so pool builders, landscape and outdoor-living contractors, remodelers, home builders, and interior designers can show clients the finished project before quoting.

The API is a synchronous REST API:

- **Base URL:** `https://www.renderspace.ai/api/v1`
- **OpenAPI spec:** https://www.renderspace.ai/openapi/v1.yaml
- **Docs:** https://www.renderspace.ai/developers
- **Output:** concept renders for visualisation and sales only. Renderspace does **not** produce construction documents, permit plans, or build-ready drawings.

## Authentication

All requests use an API key created from a Renderspace Professional or Business account (Profile → API Keys). Keys look like `rs_live_…`.

Read the key from the `RENDERSPACE_API_KEY` environment variable. Never hardcode a key, and never ask the user to paste a key into chat — if the variable is unset, tell the user to set it and stop.

Send it either way:

```
Authorization: Bearer $RENDERSPACE_API_KEY
```

or

```
X-API-Key: $RENDERSPACE_API_KEY
```

## Endpoints

### Check credits — `GET /credits`

Returns the caller's plan and balance. Does not consume credits. Call this before a batch of renders.

Response fields: `plan_id` (`professional` | `business`), `credits_remaining`, `monthly_limit`, `period_start`, `near_limit`.

### Create a render — `POST /renders`

Synchronous. Send JSON with an image URL, or multipart form data with an image file. The response is the completed render (HTTP 201, `status: "completed"`, with the result in `image_url`), or a failed render object (HTTP 500, `status: "failed"`, with an `error`).

**Each successful render costs 2 credits.** Failed validation or auth errors do not charge. HTTP 402 means credits are exhausted or the subscription is inactive.

JSON body:

| Field | Required | Notes |
|---|---|---|
| `space_type` | Yes | `landscape`, `exterior`, or `interior` |
| `image_url` | Yes (JSON mode) | Publicly reachable URL of the site photo |
| `instruction` | No | Natural-language design brief, e.g. "Modern backyard with a linear pool, warm evening lighting, and tropical planting" |
| `options` | No | Structured options object |
| `prompt` | No | Full prompt override |
| `realism` | No | Number 0–100 |
| `idempotency_key` | No | Reusing a key returns the prior render instead of charging again |

Example:

```bash
curl -s https://www.renderspace.ai/api/v1/renders \
  -H "Authorization: Bearer $RENDERSPACE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "space_type": "landscape",
    "image_url": "https://example.com/yard.jpg",
    "instruction": "Modern backyard with a linear pool, warm evening lighting, and tropical planting."
  }'
```

### Get one render — `GET /renders/{id}`

Returns a single render by its UUID, including `status` (`queued` | `running` | `completed` | `failed`), `image_url` when completed, and `credits.charged`.

### List renders — `GET /renders`

Returns recent renders. Query parameter `limit`: 1–100, default 20.

## Rate limits and errors

- **60 requests/minute per API key.** Responses include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`; a 429 response adds `Retry-After` — wait and retry rather than hammering.
- Errors are JSON: `{ "error": { "code": "...", "message": "..." } }`.
- 401 = missing/invalid key · 402 = out of credits · 403 = plan is not Professional/Business · 422 = invalid request.

## Webhooks (optional)

Accounts can register HTTPS completion webhooks (via a signed-in browser session, not the API key). After each render finishes, Renderspace POSTs a signed `render.completed` / `render.failed` event (HMAC-SHA256, `X-Renderspace-Signature` header). Because `POST /renders` is synchronous, most agent workflows don't need webhooks.

## Alternative client: npm CLI

The same API is available from the command line via the published npm package [`renderspace-cli`](https://www.npmjs.com/package/renderspace-cli) — useful when shelling out is easier than writing HTTP calls. It uses the same `RENDERSPACE_API_KEY`.
