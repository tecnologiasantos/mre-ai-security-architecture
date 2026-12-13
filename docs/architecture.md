# Architecture

This document describes the security architecture of MRE·AI at the level of components, data flows and trust boundaries. It does not describe detection rules, thresholds or implementation details.

## Components

```mermaid
flowchart TB
    subgraph Browser["Recruiter's browser"]
        P[MRE·AI app]
        X[Local CV reading<br/>and anonymisation]
    end

    subgraph CF["Cloudflare"]
        T[Turnstile<br/>bot check]
        W[Application backend<br/>serverless]
        DB[(Database<br/>accounts, rankings,<br/>activity log)]
        KV[(Encrypted file store<br/>CVs received by e-mail)]
        AG[AI Gateway<br/>usage and cost, no content]
        AC[Access<br/>identity check]
        ADM[Admin panel]
        SA[Support agents<br/>no public address]
    end

    AN[Anthropic · Claude]
    ST[Stripe · hosted checkout]
    EM[E-mail providers]

    P --> T
    P --> X --> W
    W --> DB
    W --> KV
    W --> AG --> AN
    W --> SA --> AG
    P -. card details .-> ST
    ST -. payment events .-> W
    W --> EM
    AC --> ADM --> DB
```

- **Serverless backend.** The application runs on Cloudflare's serverless platform; there are no servers to patch or long-lived machines to compromise.
- **One way out to the AI.** Every call to the language model, from the app and from the support agents, goes through the same gateway function. This gives one place for cost monitoring, usage limits and privacy settings.
- **Support agents are internal.** The help-chat agents have no public address: only the application backend can call them, and it always passes the scope of the signed-in customer, so an agent cannot read another company's data.
- **Payments never touch our servers.** Card details are typed on Stripe's hosted page. The backend only receives signed payment events.

## A comparison, step by step

```mermaid
sequenceDiagram
    autonumber
    actor R as Recruiter
    participant B as Browser
    participant W as Backend
    participant G as AI Gateway
    participant C as Claude (Anthropic)

    R->>B: Chooses the job and the CV files
    B->>B: Reads the files locally, removes personal data,<br/>leaves out text a person cannot see
    B->>W: Anonymised text (signed-in session)
    W->>W: Checks role, plan and usage limits
    W->>W: Removes instructions aimed at the AI,<br/>records what was found
    W->>G: Evaluation request + usage metadata
    G->>C: Same request
    C-->>G: Scores and reasons
    G-->>W: Answer (gateway keeps tokens, cost, duration only)
    W-->>B: Ranking, with "possible manipulation" flags
    Note over W: The score is never changed by the security check.<br/>The full CV text is not stored.
```

## Trust boundaries

| Boundary | What crosses it | Protection |
|---|---|---|
| Internet → application | Sign-up, sign-in, contact form | Bot check; per-address and per-account limits |
| Browser → backend | Anonymised CV text, never the original file | Signed-in session that expires; role checks on every request |
| CV content → AI model | Text written by a third party (the candidate) | Hidden-content removal; the CV is passed to the model as data, never as instructions |
| Backend → AI provider | Job description and anonymised CV text | Single gateway; payload logging off; spending limits |
| E-mail → backend | CVs forwarded to the company's reception address | Encrypted at rest, short retention, deleted after use |
| Team → admin panel | Internal operations | Identity check at the edge, then the panel's own allow-list |
| Payment provider → backend | Payment events | Signature verification |

## Failure modes

| If this fails… | MRE·AI… |
|---|---|
| The bot-check service is unreachable | Lets the request through, keeps the other limits, and counts the event |
| The AI gateway refuses or is unreachable | Sends the same request straight to the AI provider once, and logs it |
| The AI provider is down | Shows a clear error; nothing is charged for a comparison that did not run |
| A spending limit is reached | Pauses AI calls until the limit resets, instead of overspending |

## Data protection

Where data is kept, retention periods, subprocessors and data-subject rights are published on the Security page:
https://tecnologiasantos.com/mre-ai/seguranca/en/
