---
name: openrouter-models
description: Use before you spend on a hosted model behind the router. Covers current ids and prices, the spend you must track yourself, which prompts a free tier may see, and how to request a model that isn't served.
license: MIT
metadata:
  version: 1.0.0
  author: ai-delegation maintainers
  hermes: '{"category":"research","related_skills":["fast-subagent"],"tags":["openrouter","models","pricing","budget","egress"]}'
---

# openrouter-models

The delegation hook reaches hosted models through router aliases, so a session
never names the model behind one. `fast-subagent` covers when to delegate and how
to call.

## Nothing stops your spend

The router enforces **which** models your credential reaches. A `400` for an
unlisted one costs nothing and is a correct answer. It usually doesn't meter **how
much** you spend.

- **Work under a cap.** Use the deployment's figure. If it states none, name one
  before the first paid call.
- **Keep a daily total** (`openrouter-spend-<YYYY-MM-DD>`): tokens used times the
  current price. Check it before each paid call and stop at the cap.
- **Prefer free variants** when they are good enough and the next section allows
  it. Never run a long unattended loop on a paid model.
- **Report** what you spent.

A `429` or a spend-cap message means this deployment does meter spend. Defer the
call.

## Free tiers log your prompts

Many free endpoints keep prompts, and some train on them. Send them only public or
made-up material. Secrets, private topology, incident detail and personal data go
to a local model or stay with you.

## Current models and prices

The catalog is public and needs no key:

```sh
curl -fsS --max-time 15 https://openrouter.ai/api/v1/models | jq '
  .data[] | {id, context_length,
             prompt_usd_per_mtok: ((.pricing.prompt | tonumber) * 1000000),
             completion_usd_per_mtok: ((.pricing.completion | tonumber) * 1000000)}'
```

Free variants: `.data[] | select(.id | endswith(":free")) | .id`. Rankings on the
web are opinion; use the catalog for price and context length.

**The catalog isn't what the router serves.** `GET /model/info` on the router
(`LLM_ROUTER_URL`) lists that. Never write a model id or a price into a rule,
skill, doc or config; the router's entry is the only copy.

## Request a model that isn't served

Look for an open request first. Then file one in the task tracker, never in a
public issue tracker, with the exact upstream id, both current prices per million
tokens, the context length, the kind of task that needs it, and the spend you
expect.
