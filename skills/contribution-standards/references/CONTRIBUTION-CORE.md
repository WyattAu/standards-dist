# CONTRIBUTION-CORE; the WyattAu upstream-contribution canon

Status: CURRENT, 2026-12. The commitment ladder, the human-oversight
gate, repro discipline, upstream conformance, reputation rules, and
closure procedure for contributing to repositories outside the estate.
Projection source for the `contribution-standards` skill. Founding
incident: inc-quinn-2992-agent-authored-pr-rejected (ADR-0001).

## 1. Doctrine

An upstream contribution spends estate reputation to buy upstream
change. Reputation is the scarce asset: maintainers judge the account,
not the patch. A merged diagnosis buys more than a rejected patch; a
rejected patch on a Tier-1 repository costs more than the change was
worth. Every rule in this canon exists because skipping it cost
something real; the founding incident is recorded in ADR-0001.

The canon admits only mechanically checkable rules. A rule that
requires vigilance is a wish. Each REQ names its oracle: the command or
file that proves compliance without judgment.

## 2. Where the truth lives

| Fact | Home |
|---|---|
| Normative rules (this canon) | CONTRIBUTION-CORE.md |
| Per-engagement state | docs/UPSTREAM-LEDGER.md |
| Rejections and lessons | estate-registries incident records (EP-5) |
| Upstream's own contribution rules | their CONTRIBUTING.md, read first (REQ-C5) |
| CI verdicts and review state | the upstream PR page |
| Operator approvals | the ledger's `oversight` column (REQ-C2 oracle) |

A fact stated here and in a ledger row is a defect; the ledger row
links here and records only the engagement's own state.

## 3. The commitment ladder (REQ-C1)

Classify the rung before acting. Cost and irreversibility rise with
the rung; required evidence rises with the rung.

| Rung | Act | Reversibility | Evidence floor |
|---|---|---|---|
| R0 | Diagnosis comment on someone else's issue | high | verified local repro |
| R1 | New issue filed | medium | minimal repro + version matrix |
| R2 | Documentation PR | medium | conformance gates green locally |
| R3 | Code PR | low (the commitment act) | before/after matrix + green upstream gates |

Rules:

1. Never enter a rung to "see what happens". The rung is chosen from
   the evidence, not from enthusiasm (oracle: ledger row exists before
   the act, with the rung column filled).
2. Prefer the lowest rung that resolves the problem. A diagnosis that
   unblocks a maintainer outperforms a patch they did not ask for.
3. Escalate rungs only after the lower rung got a concrete signal:
   a maintainer reply, a label, a merged docs change. Silence is not
   a signal (oracle: the ledger row cites the signal in `escalation`).

## 4. The human-oversight gate (REQ-C2)

Tier-1 repositories: the operator reads and approves the exact final
text and patch before it is sent. The agent prepares; the operator
sends. Tier-1 means any repository with 3k+ stars, or any repository
whose governance the estate depends on (rust-lang, tokio-rs, quinn-rs,
biomejs, oven-sh, and their siblings).

Tier-2 repositories (everything else): the agent may open the PR
directly; the operator reviews it within the same engagement.

Rules:

1. The gate applies to public text: PR bodies, issue bodies, comments.
   Private branches and local experiments are unrestricted.
2. Approval is recorded in the ledger `oversight` column
   (`operator-approved <date>` or `agent-filed, reviewed <date>`).
3. A Tier-1 PR opened without the `oversight` mark is a canon violation
   regardless of merge outcome (oracle: `scripts/check-canon.py` fails
   on any Tier-1 ledger row without an oversight mark).
4. Founding evidence: quinn-rs/quinn#2992 was closed by a maintainer
   with "we don't accept changes that don't seem to have had human
   oversight". The patch was correct; the provenance was not.

## 5. Repro discipline (REQ-C3)

1. Reproduce on the exact released version the report names, from a
   standalone crate, before any public text. Tag-checkout sources are
   for debugging, not for the first claim (oracle: the repro crate
   path appears in the ledger row).
2. Pin by exact version (`=x.y.z`) when patching. `cargo` silently
   ignores `[patch.crates-io]` entries whose version does not satisfy
   the dependency requirement; a patch that did not apply looks like a
   bug that reproduces when it does not.
3. Produce a before/after matrix: the failing configuration, the
   working configuration, and one line of output each. Publish the
   matrix, not a narrative.
4. State the environment: OS, runtime, versions, dates. An unreproducible
   claim is noise the maintainer pays for.

## 6. Root-cause ladder (REQ-C4)

Climb in order; do not skip.

1. Read the source at the tag in question, not at main.
2. Instrument locally (eprintln or tracing at the suspect demux).
3. Prove the mechanism by construction: flip the suspected input, get
   the flipped output.
4. Only then write public text, citing file, function, and line.

A diagnosis published from step 0 guesses is how an account earns a
"cannot reproduce" reply. The quinn#2991 diagnosis followed this
ladder and was accepted without pushback; the mechanism was proven
before the comment existed.

## 7. Upstream conformance (REQ-C5)

1. Read the upstream CONTRIBUTING.md before writing anything. If it
   says agent-authored changes are not accepted, that is REQ-C2 with
   their name on it.
2. Run their gates locally before pushing: fmt, clippy or lint
   equivalent, tests, and docs. Doc gates bite: rustdoc with
   `-Dwarnings` rejects redundant explicit intra-doc links; quinn's
   lint job failed on a ``[`Incoming`](crate::Incoming)`` link before
   it passed on the bare ``[`Incoming`]`` form.
3. Match their commit-message and changelog conventions; if a changelog
   exists, update it; if not, do not invent one.
4. Respect their MSRV and feature matrix; run the narrowest feature set
   that compiles the touched code, and let CI run the rest.

## 8. Reputation rules (REQ-C6)

1. One thread per problem. Never re-litigate a closed issue or PR; a
   new mechanism gets a new thread only with new evidence.
2. Never argue a rejection. Record it as an incident (EP-5), extract
   the rule, and move on. djc's #2992 closure is doctrine now; the
   reply slot stayed empty.
3. Do not bundle unrelated fixes. One PR, one mechanism, one test.
4. Preserve upstream authorship when landing anything derived from
   upstream work (graphify#4694 landed in 0.9.103 with authorship
   preserved; that is the model).
5. The account is the estate's. No force-push to shared checkouts; PR
   branches live on the estate fork.

## 9. Fork and branch hygiene (REQ-C7)

1. Upstream work happens on a fork (`gh repo fork --clone=false`), on
   a named branch, never on a shared estate checkout.
2. Force-push only the estate's own PR branch on the estate's fork.
3. When origin converges with estate work (the automation landed it
   independently), drop the estate copy; never race upstream.
4. The repro crate and the instrumented source checkout live under
   `/tmp/opencode/<name>-<repo>`; the ledger row records the path.

## 10. Closure and follow-through (REQ-C8)

1. Engagement ends in exactly one of: merged, diagnosis accepted
   (maintainer engaged without contradiction), closed-with-lesson
   (incident recorded), or withdrawn.
2. Watch the upstream CI on anything opened until every check is
   green or a maintainer says stop. A red PR the estate stopped
   watching is a reputational debt (oracle: ledger `status` column is
   one of the four endings).
3. Merge-fast on upstream feedback: CI fixes within the session.
4. On rejection, record the incident the same day (EP-5: records,
   never prose) and update the canon if the lesson is general.

## 11. The ledger

`docs/UPSTREAM-LEDGER.md` is one table, one row per engagement:
repo, rung, artifact (links), oversight, status, evidence path.
`scripts/check-canon.py` enforces: REQ IDs referenced in the CORE
resolve; every ledger row has all columns; Tier-1 rows carry an
operator oversight mark; status values are in the closure set.
