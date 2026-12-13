# 0001 · Bot protection on sign-up, sign-in and contact

**Status:** Accepted · **Layer:** 1 · Entry

## Context
MRE·AI offers a free trial. Every trial account can run AI evaluations, which cost money. Automated sign-ups would burn that budget, fill the database with fake companies and use the contact form for spam. Sign-in links are sent by e-mail, so automated sign-in requests could also be used to send unwanted e-mails to third parties.

## Decision
Put a bot check (Cloudflare Turnstile, managed mode) in front of sign-up, sign-in and the site's contact form. The token is verified on the server before any account, sign-in link or message is created. CV upload is only reachable after signing in, so it inherits this protection without asking recruiters to solve a challenge for every comparison.

When the verification service itself is unreachable, the request is let through and the event is counted, so a third-party outage does not lock customers out. Requests without a token, or with a rejected token, are always refused. Refusals are counted per day, route and reason — never with the person's IP address.

## Why
- No image puzzles: the check is invisible for most people, which matters for a sales funnel.
- It runs on the same provider as the backend, with no extra subprocessor.
- Counting by reason (missing, rejected, unavailable) separates attacks from outages.

## Consequences
- During a verification outage, protection relies on the other limits (per address and per account) until the service returns.
- The admin panel shows the counts, so a wave of automated attempts is visible.

## Alternatives considered
- **Image CAPTCHA** — more friction for recruiters, worse accessibility.
- **Fail closed during outages** — safer against bots, but a provider outage would stop every customer from signing in.
- **Challenge on every CV upload** — redundant after sign-in and annoying in daily use.
