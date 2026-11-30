# Renderspace — Agent Skill

Turn a job-site photo into a photorealistic design concept in about 30 seconds.

This repository holds the **Renderspace agent skill**: a [SKILL.md](skills/renderspace/SKILL.md) that teaches AI agents how to use the [Renderspace API](https://www.renderspace.ai/developers) — send a photo of a real landscape, exterior, or interior site and get back a photorealistic concept render a client can react to before anyone quotes or builds.

Built for pool builders, landscape and outdoor-living contractors, remodelers, home builders, and interior designers who lose bids when clients can't picture the finished project.

## Install

With the [skills CLI](https://skills.sh):

```bash
npx skills add guju9898/renderspace-skills
```

Or copy `skills/renderspace/SKILL.md` into your agent's skills directory manually.

## What the skill covers

- Authentication via the `RENDERSPACE_API_KEY` environment variable (Renderspace Professional or Business plan)
- `POST /renders` — create a render (2 credits per successful render)
- `GET /renders/{id}` and `GET /renders` — fetch and list renders
- `GET /credits` — check plan and balance
- Rate limits (60 requests/minute per key) and error handling

Full API docs: https://www.renderspace.ai/developers · OpenAPI spec: https://www.renderspace.ai/openapi/v1.yaml

Prefer the command line? The same API is published on npm as [`renderspace-cli`](https://www.npmjs.com/package/renderspace-cli).

## Notes

Renders are concept visualisations for sales and design conversations. Renderspace does not produce construction documents, permit plans, or build-ready drawings.

Support: frank@renderspace.ai · https://www.renderspace.ai
