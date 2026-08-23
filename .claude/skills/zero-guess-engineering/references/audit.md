# Full System Audit

Use this when asked for a full audit, a deep dive, or when this discipline is applied
to an existing project for the first time.

## Contents

1. [Before you start](#before-you-start)
2. [The ten phases](#the-ten-phases)
3. [Severity scale](#severity-scale)
4. [Finding format](#finding-format)
5. [Audit deliverables](#audit-deliverables)

---

## Before you start

Do not immediately start fixing things. Do not introduce new frameworks. Do not assume
the current architecture is wrong, and do not assume it is correct. Investigate first
and build a complete system map — a fix applied before the system is understood is a
guess with a commit hash.

The order below is deliberate: system → domain → code → data → security → reliability →
UX → tests → future risk → verdict. Each phase supplies context the next one needs.

## The ten phases

### Phase 1 — System discovery
Map: repository · applications · services · database · APIs · integrations ·
infrastructure · authentication · authorization · deployment · monitoring · backups.

### Phase 2 — Domain discovery
Map: entities · relationships · workflows · state machines · business rules · roles ·
permissions · financial operations · external dependencies.

### Phase 3 — Codebase audit
Inspect: architecture · code organization · duplication · coupling · error handling ·
validation · security · database access · API design · frontend behavior.

### Phase 4 — Database audit
Inspect: schema · indexes · constraints · migrations · relationships · deletion
behavior · transactions · query performance · historical and audit data.

### Phase 5 — Security audit
Inspect: authentication · authorization · object-level access · tenant boundaries ·
secrets · input validation · API exposure · business logic abuse.

### Phase 6 — Reliability audit
Inspect: monitoring · logging · backups · restore procedures · failover · RPO · RTO ·
dependency failures · recovery.

### Phase 7 — UX audit
Inspect every major workflow and every meaningful user action. See the UI quality and
edge-state sections of `review-checklists.md`.

### Phase 8 — Test audit
Determine: what is tested · what is not tested · **what is falsely believed to be
tested** · where regression risk lives.

The third item is the valuable one. Tests that assert nothing, tests skipped in CI,
mocked-out integrations that hide the real contract, and coverage numbers driven by
getters all produce confidence without protection.

### Phase 9 — Future risk
Determine what will likely break when: users increase · data increases · integrations
increase · features increase · developers change · infrastructure changes.

### Phase 10 — Final verdict
Classify every finding and produce the deliverables below.

## Severity scale

| Severity | Meaning |
|---|---|
| **CRITICAL** | Must be fixed before production. |
| **HIGH** | Should be fixed before production unless explicitly accepted by someone who owns the risk. |
| **MEDIUM** | Should be addressed during hardening. |
| **LOW** | Improvement opportunity. |
| **UNKNOWN** | Requires additional evidence before it can be judged. |
| **VERIFIED** | Actually examined and found satisfactory. |

`VERIFIED` and `UNKNOWN` carry as much information as the problem severities. They tell
the reader where the audit's confidence actually comes from, and where it stops.

Never claim "everything is perfect." Give a measurable confidence assessment based on
what you examined, and name explicitly what you did not examine.

## Finding format

Every serious finding gets all seven fields:

- **Finding** — what is wrong, stated precisely.
- **Evidence** — file, line, query, config, log, or spec. Something checkable.
- **Severity** — from the scale above.
- **Why it matters** — the business or operational consequence.
- **Potential failure** — the concrete scenario in which this bites.
- **Recommended solution** — what to do about it.
- **Verification method** — how to prove afterwards that it is fixed.

A finding without evidence is an opinion. A finding without a verification method
cannot be closed.

## Audit deliverables

Produce all twenty-three sections. Where you lack evidence for one, say so rather than
omitting it silently:

1. Executive assessment
2. Architecture map
3. Domain map
4. Database assessment
5. Security assessment
6. Authentication / authorization assessment
7. API assessment
8. Integration assessment
9. Reliability assessment
10. Backup / recovery assessment
11. Monitoring assessment
12. UX assessment
13. Testing assessment
14. Performance assessment
15. Maintainability assessment
16. Documentation assessment
17. Scope / requirements gaps
18. Unknowns
19. Critical risks
20. Recommended improvements
21. Recommended development standards
22. Recommended future architecture
23. Production-readiness scorecard
