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

## Rung selection

| Rung | Act | Evidence floor | Default when |
|---|---|---|---|
| R0 | diagnosis comment | verified local repro | you can explain it but have no patch |
| R1 | issue | minimal repro + version matrix | no existing thread covers it |
| R2 | docs PR | local conformance gates green | the fix is documentation |
| R3 | code PR | before/after matrix + upstream gates | a lower rung got a signal |

Prefer the lowest rung that resolves the problem. Silence is not a
signal: escalate only after a maintainer reply, a label, or a merged
lower-rung change, and cite it in the ledger `escalation` field.

## Tier check before any public text

- **Tier-1**: 3k+ stars, or governance the estate depends on. The
  operator approves the exact final text and patch, and sends it.
  Ledger: `operator-approved <date>`.
- **Tier-2**: everything else. The agent files it; the operator
  reviews in-session. Ledger: `agent-filed, reviewed <date>`.

The gate covers PR bodies, issue bodies and comments. Local branches
and experiments are unrestricted. A Tier-1 row without an oversight
mark fails `scripts/check-canon.py` regardless of the merge outcome.

## Evidence before text

Reproduce on the exact released version in a standalone crate, not on
a tag checkout. Pin `=x.y.z` when patching: cargo silently ignores
`[patch.crates-io]` entries whose version does not satisfy the
requirement. Publish the matrix (failing config, working config, one
line of output each) plus OS, runtime, versions and date. An
unreproducible claim is noise the maintainer pays for.

## One thread, one mechanism

One PR, one mechanism, one test. Never bundle unrelated fixes. Never
re-litigate a closed thread without a new mechanism and new evidence.
Preserve upstream authorship for derived work. The account is the
estate's: force-push only the estate's own PR branch on the estate
fork, never a shared checkout.

## Endings

Exactly one per engagement: **merged**, **diagnosis accepted**,
**closed-with-lesson** (incident recorded), or **withdrawn**. Watch
upstream CI until every check is green or a maintainer says stop; a
red PR nobody watches is reputational debt. On rejection, record the
incident the same day and update the canon if the lesson is general.

## Before you write anything

1. Read upstream's CONTRIBUTING.md (REQ-C5). If it rejects agent
   authorship, the operator is the sender, full stop.
2. Confirm the rung from the evidence, not from enthusiasm.
3. Open or update the ledger row: repo, rung, artifact, oversight,
   status, evidence path.
4. Only then produce text, and only the text the rung allows.

## Ledger

`docs/UPSTREAM-LEDGER.md`, one table, one row per engagement.
`scripts/check-canon.py` enforces REQ resolution, the column set,
Tier-1 oversight marks, and the closure status set. Fill the row
before the act, not after it.
