# 0003 · Route every AI call through one gateway, without logging content

**Status:** Accepted · **Layer:** 3 · AI

## Context
MRE·AI calls a language model (Claude, from Anthropic) for the evaluation itself, for job criteria, for interview questions and for the support agents. Each call costs money, and the calls were spread across several services. We needed to see cost per company and per operation, add a spending ceiling that does not depend on application code, and do it without creating a new copy of candidate data.

## Decision
Every model call, from every service, goes through one function and one gateway (Cloudflare AI Gateway):

- **Payload logging is off.** The gateway records model, tokens, cost, status and duration for each call — never the prompt or the answer. CV text does not end up in any log.
- **Usage metadata** travels with each call: the type of operation and an internal company identifier (never a name or e-mail), so cost can be broken down per customer and per feature.
- **Routing is pinned to the model provider** declared as a subprocessor. The gateway is not allowed to send requests to another provider, and it does not bill through its own credits.
- **Authenticated gateway.** Only our services can use it.
- **Caching is off**, because every call carries one company's data.

If the gateway itself refuses a request or cannot be reached, the same request goes straight to the model provider once and the event is logged. A timeout is never retried.

## Why
- One place for monitoring and limits instead of one per service.
- The gateway runs on the infrastructure provider already declared, so there is no new subprocessor — only a new statement in the privacy policy that usage data, not content, is recorded.
- The fallback means a gateway misconfiguration cannot stop customers' comparisons.

## Consequences
- The application keeps its own daily cost ceiling and per-person and per-company limits; the gateway is a second, independent layer.
- Turning the gateway off is a configuration change, not a code change.

## Alternatives considered
- **Log full payloads for debugging** — rejected: it would store CV text outside the agreed retention.
- **Cache answers** — rejected: no two companies' calls should ever share a response.
- **Keep calling the provider directly** — simpler, but no unified cost view and no limit outside the code.
