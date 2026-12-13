# MRE·AI · Security architecture

[🇧🇷 Português](README.md) · 🇺🇸 English

**MRE·AI** is an AI recruiting platform by [Tecnologia Santos](https://tecnologiasantos.com): it ranks CVs for a job and explains every score. This repository shows **how MRE·AI protects candidate data and the integrity of evaluations**: the design of the security layers and the reasoning behind each choice.

> This repository holds **architecture and decisions, not code**. Detection rules, limits and the implementation of the defences are not published, so they stay effective.

## The layers, from sign-up to results

```mermaid
flowchart LR
    U([Recruiter]) --> A[1 · Entry<br/>bot protection]
    A --> B[2 · File<br/>anonymisation and<br/>hidden-content check]
    B --> C[3 · AI<br/>monitored calls<br/>with usage limits]
    C --> R([Explainable ranking])
    U -.-> D[4 · Access<br/>team roles and<br/>expiring sessions]
    T([Tecnologia Santos team]) --> E[5 · Administration<br/>additional identity check]
```

| Layer | Protects | How, in one sentence |
|---|---|---|
| 1 · Entry | Sign-up, sign-in and contact | A bot check (Cloudflare Turnstile) before any account is created |
| 2 · File | The integrity of the evaluation | CVs anonymised in the browser and checked for hidden text and instructions aimed at the AI |
| 3 · AI | Cost, abuse and privacy | Every model call goes through a gateway that records usage and cost, without storing the text |
| 4 · Access | Each company's data | Passwordless sign-in, team roles and expiring sessions |
| 5 · Administration | The internal panel | An additional identity check in front of the panel's own access control |

Details: [docs/architecture.md](docs/architecture.md) · Decisions: [docs/decisions/](docs/decisions/)

## Principles

1. **Defence in depth.** No single layer is enough; each one reduces what reaches the next.
2. **Less data, less risk.** CV text is anonymised before it leaves the browser and is not stored in full.
3. **AI supports, people decide.** The manipulation check warns the recruiter but never changes the score.
4. **Fail safely.** If a supporting service is down, MRE·AI keeps working with the other layers and records the event.
5. **Publish the design, not the rules.** Open architecture; closed detection.

## Privacy and data protection (LGPD)

The public Security page describes where data is kept, for how long, who the subprocessors are and how data subjects exercise their rights:

**https://tecnologiasantos.com/mre-ai/seguranca/en/** ([PT](https://tecnologiasantos.com/mre-ai/seguranca/) · [ES](https://tecnologiasantos.com/mre-ai/seguranca/es/))

## Reporting a vulnerability

See [SECURITY.md](SECURITY.md). First reply within 5 business days.

## Credits

The hidden-content check on CVs was inspired by the [ResumeShield](https://github.com/jbarach2012/ResumeShield) project (Apache-2.0). The ideas were reimplemented from scratch; none of its code is used.

## License

Documentation under [CC BY 4.0](LICENSE). © 2026 Tecnologia Santos.
