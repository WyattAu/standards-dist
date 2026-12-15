---
name: estate-registries
description: Estate registry canon — record incidents instead of prose lessons, resolve canonical estate terms via the ontology, query the estate meta-graph instead of re-deriving estate facts, triage concept-lint candidates, and apply the extraction policy (EP rules). Use when capturing a lesson, failure, or post-mortem; naming or defining an estate concept; deciding whether to extract or deduplicate; answering "where is X defined"; or working in WyattAu/estate-registries.
---

# estate-registries

Canon repo: `~/dev/src/github.com/WyattAu/estate-registries` (may be absent
on non-workstation hosts — then only record-keeping duties that need it are
skipped; term/graph contracts still apply to canon copies).
Policy: `policy/EXTRACTION-POLICY.md` (EP-1..EP-8). Oracle: `./build.sh --check`.

## Contracts

- **Registries in this canon:** incidents, ontology, meta-graph, dod
  (definition-of-done), lifecycle (cadences/TTLs), claims (inventory
  v0), lint candidates. Each has one generator under `tools/`.

- **Lessons → records, never prose (EP-5).** Add an entry to
  `tools/mk_incidents.py` (id, date, class ∈ config-single-source |
  tooling-reality | fleet-sync | target-hygiene, invariant, detection,
  rule, evidence `file:line`), then run `./build.sh`. Never narrate a
  lesson inside AGENTS.md or instruction files.
- **Terms resolve through the ontology (EP-6).** `ontology/terms.json`
  maps term → home → gloss. Add new terms in `tools/mk_ontology.py`
  with an existing home document. A term stated in two homes is a defect.
- **Estate facts come from the graph (EP-7).** Repo kind, CI presence,
  and estate dependency edges: read `graph/estate.meta.graph.json`.
  Do not re-derive estate facts per session.
- **Extraction decisions follow EP-3.** ≥3 consumers → crate (dogfood
  the kit catalog first); a concept in ≥2 canons → one address (SM-1);
  variation not understood → tolerate duplication; cycles → stratify or
  declare the fixed point.
- **Invariants are earned (EP-4).** Promote a rule to invariant only with
  a recorded incident citing `file:line` evidence.
- **The lint proposes; the operator extracts (EP-8).**
  `lint/candidates.json` is a triage queue, never auto-applied.

## Commands

```sh
./build.sh           # regenerate aggregates + validate
./build.sh --check   # validate only (fast; hourly sys-check gate)
python3 lint/lint.py # weekly concept-lint → lint/candidates.json
```
