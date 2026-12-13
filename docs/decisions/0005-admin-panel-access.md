# 0005 · Identity check at the edge for the admin panel

**Status:** Accepted · **Layer:** 5 · Administration

## Context
The internal admin panel can see every company, approve sign-ups, suspend accounts and start deletions. It is the most sensitive surface of the system and should never be reachable by a simple guess of its address.

## Decision
Two independent checks, both required:

1. **At the edge (Cloudflare Access).** Before any request reaches the panel, the person proves their identity with a one-time code sent to an authorised e-mail address (or with the infrastructure account's own sign-in). Sessions last 24 hours. Anyone else never reaches the application.
2. **In the panel.** The panel verifies the signed identity token issued by the edge — signature, audience, issuer and expiry — and checks the e-mail against its own allow-list. If the edge is ever misconfigured, the panel still refuses everyone.

Scheduled jobs do not go through the panel's public address, and payment webhooks go to the customer application, so no bypass rule is needed.

## Why
- The edge check removes the panel from the public internet for everyone who is not authorised.
- The in-panel check means a single misconfiguration cannot expose it.
- One-time codes by e-mail need no extra app and no shared password.

## Consequences
- Adding a person to the team means adding them in both places, by design.

## Alternatives considered
- **Only an application login** — one layer, and the panel would stay reachable from the internet.
- **IP allow-list** — impractical for a team that works from different networks.
