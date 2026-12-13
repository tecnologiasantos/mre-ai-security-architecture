# 0006 · A second, external classifier for manipulated CVs

**Status:** Postponed (December 2026) · **Layer:** 2 · File

## Context
[0002](0002-hidden-content-in-cvs.md) checks CVs with our own rules. An external AI classifier for prompt injection (for example, Azure AI Content Safety Prompt Shields) could catch instructions phrased in ways our rules do not cover.

## Decision
Not now. The decision is recorded so it can be revisited.

## Why
- **Language coverage.** The service is optimised for English; most CVs evaluated by MRE·AI are in Portuguese and Spanish, and the provider does not guarantee the same quality for them.
- **One more subprocessor.** Every CV would be sent to a new company, which changes the privacy policy and the answers our customers give to their own clients.
- **Size limits per request** would require splitting longer CVs.
- **No signal yet.** The flag rates seen by [0002](0002-hidden-content-in-cvs.md) do not show attacks that the current layers miss.

## When to revisit
- The share of flagged CVs rises, or a manipulated CV is found that the current layers did not flag.
- A customer requires an independent classifier.
- The provider's support for Portuguese and Spanish improves.

## If adopted
It would run on the already anonymised text, add a flag (never change the score), let requests through when its free quota or service is unavailable, and be listed as a subprocessor before going live.
