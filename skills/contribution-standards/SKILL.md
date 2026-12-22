---
name: wyattau-contribution
description: |
  Upstream contribution doctrine for the WyattAu estate: the commitment
  ladder (R0 diagnosis comment through R3 code PR), the Tier-1
  human-oversight gate (agent prepares, operator sends), repro
  discipline (tag-exact versions, before/after matrix), the root-cause
  ladder, upstream conformance (CONTRIBUTING.md first, local gates),
  reputation rules, fork hygiene, and closure. Use when filing issues
  or PRs on repositories outside github.com/WyattAu, responding to
  upstream maintainer feedback, deciding whether to escalate an issue
  into a PR, or recording an upstream rejection. Does not: estate-
  internal API review (api-review), skill authoring (estate-skill-
  forge), incident mechanics (estate-registries).
---

# wyattau-contribution

Canon: `references/CONTRIBUTION-CORE.md` (normative, REQ-C1..C8 with
oracle lines). This file is the routing layer; the canon owns the
rules.

## The four decisions

1. **Which rung?** (REQ-C1) Diagnosis comment (R0) < issue (R1) < docs
   PR (R2) < code PR (R3). Lowest rung that resolves it; escalate only
   on a concrete maintainer signal.
2. **Who sends?** (REQ-C2) Tier-1 (3k+ stars or governance-sensitive):
   the operator approves the exact final text and patch; the operator
   sends. Tier-2: agent opens, operator reviews in-session. Record in
   the ledger `oversight` column.
3. **Is it provable?** (REQ-C3, C4) Tag-exact repro first; instrument;
   prove by construction; only then write public text. Publish a
   before/after matrix, not a narrative.
4. **What did it cost?** (REQ-C6, C8) Rejections become incident
   records the same day. Never argue. Merged or diagnosis-accepted or
   closed-with-lesson or withdrawn: exactly one ending per engagement.

## The gate you must not skip

Read the upstream CONTRIBUTING.md before writing anything (REQ-C5).
Quinn's says agent-authored changes are not accepted; quinn#2992 was
closed for exactly that. The canon exists so the estate pays that
lesson once.

## Ledger

Live engagement state: `docs/UPSTREAM-LEDGER.md` in the canon repo.
`scripts/check-canon.py` is the mechanical gate (REQ resolution,
ledger schema, Tier-1 oversight).
