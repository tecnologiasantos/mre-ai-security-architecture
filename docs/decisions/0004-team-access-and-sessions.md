# 0004 · Passwordless sign-in, team roles and expiring sessions

**Status:** Accepted · **Layer:** 4 · Access

## Context
Recruiting teams share candidates and jobs, but not every recruiter should see everything: usage totals, billing and the activity log belong to whoever is responsible for the account. Passwords are the most common way accounts are taken over, and HR teams often share computers.

## Decision
- **Passwordless sign-in** by a one-time link sent to the person's work e-mail.
- **Team roles:** account holder, administrator and recruiter. Recruiters see only their own comparisons; account holders and administrators see the team's comparisons, the usage totals and the activity log. Only the account holder and administrators manage billing.
- **One company per e-mail domain.** New people from the same domain need approval from the account holder or an administrator.
- **Sessions end** after 24 hours without use and, in any case, 7 days after signing in. Signing out, blocking or suspending a person ends their sessions on the server immediately.
- **Activity log** of sign-ins, comparisons, invitations, role changes and deletions, kept for a fixed period and deleted with the company account.
- **Deleting a company account** needs confirmation by e-mail and waits a few days, during which the account holder can cancel.

## Why
- No password to steal, reuse or phish.
- Roles map to how HR teams already work.
- Short idle sessions limit the damage of an unattended computer; the absolute limit forces a fresh e-mail check every week.

## Consequences
- Access depends on the security of the person's e-mail account; companies keep control through their own e-mail provider.
- The waiting period protects against accidental or malicious deletion of a whole company account.

## Alternatives considered
- **Passwords + optional 2FA** — more friction, and optional 2FA is rarely turned on.
- **Long-lived sessions** — convenient but risky on shared computers.
