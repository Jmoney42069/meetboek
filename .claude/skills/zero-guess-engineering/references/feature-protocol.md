# Feature Protocol

How to take a non-trivial feature from request to genuinely complete.

## Contents

1. [The sixteen steps](#the-sixteen-steps)
2. [Requirements matrix](#requirements-matrix)
3. [Definition of done](#definition-of-done)
4. [Production readiness gate](#production-readiness-gate)
5. [Architectural decision records](#architectural-decision-records)

---

## The sixteen steps

Before implementing any non-trivial feature, work through these in order. The steps
before implementation are the point — they are where wrong architecture gets caught
while it is still cheap.

1. **Understand the requirement.** Not the proposed solution — the actual need.
2. **Identify affected domains.** Which modules and entities does this touch?
3. **Identify affected data.** Which tables, which rows, which lifecycles.
4. **Identify permissions.** Who may do this, and who may not.
5. **Identify state transitions.** What states change, and which are now reachable.
6. **Identify dependencies.** Internal services, external APIs, jobs, schedules.
7. **Identify failure modes.** What breaks, and what the system looks like afterwards.
8. **Research uncertain technical decisions.** Formulate the question before writing
   code; prefer primary sources; record question → sources → findings → conclusion →
   confidence → remaining uncertainty.
9. **Propose the architecture.**
10. **Challenge the architecture.** Argue against your own proposal. What would a
    skeptical reviewer say? What is the simplest thing that could work instead, and
    what specifically does it fail to handle?
11. **Implement.**
12. **Test.** See the testing section of `review-checklists.md`.
13. **Attempt to break it.** Red team mode, same file.
14. **Review observability.** If this fails at 03:00, what shows up and where?
15. **Document non-obvious decisions.** Especially the ones whose reasoning is not
    visible in the code.
16. **Only then mark it complete.**

Steps 9 and 10 are a pair. A proposal that has not been challenged is a draft.

## Requirements matrix

For every module, and for every feature within it, identify:

| Aspect | Question |
|---|---|
| Purpose | What business problem does this solve? |
| Users | Who uses it, in what situation? |
| Permissions | Who may read, create, update, delete, approve, export, override? |
| Inputs | What data enters, from where, in what shape? |
| Outputs | What data, documents, events, or side effects leave? |
| States | What states can the entity be in? |
| Transitions | Which transitions are valid, and who may trigger them? |
| Dependencies | What must be available for this to work? |
| Side effects | What else changes when this runs? |
| Validations | What is rejected, and where is that enforced? |
| Error states | What does each failure look like to the user and to the data? |
| Audit requirements | What must be reconstructible afterwards, and for how long? |
| Integrations | Which external systems are involved? |
| Performance expectations | At what volume, at what latency? |
| Security implications | What is exposed, and to whom? |
| Tests | Which tests prove this works? |
| Documentation | What must someone else know to maintain it? |

Anything you cannot answer from evidence is **UNKNOWN**. Write UNKNOWN. Do not fill
missing requirements with imagination — an invented requirement is indistinguishable
from a real one once it is in the code, and nobody will ever know to question it.

## Definition of done

A feature is not complete because it works locally, because it compiles, because the
UI renders, or because the happy path works.

```
Requirement understood
        ↓
Architecture reviewed
        ↓
Implementation
        ↓
Validation
        ↓
Automated tests
        ↓
Failure cases
        ↓
Security review
        ↓
Integration testing
        ↓
Production verification
        ↓
Monitoring
        ↓
Documentation
```

## Production readiness gate

Before calling anything production ready, verify each of these:

- [ ] requirements
- [ ] business logic
- [ ] permissions
- [ ] validation
- [ ] database integrity
- [ ] concurrency
- [ ] error handling
- [ ] security
- [ ] tests
- [ ] logging
- [ ] monitoring
- [ ] recovery
- [ ] performance
- [ ] UX
- [ ] documentation

If one of these is materially unresolved, **do not call it production ready.** Say
which ones are unresolved and what it would take to resolve them. Shipping with a known
gap can be a legitimate business decision — but only if it is made knowingly, by the
people who carry the consequences.

## Architectural decision records

Record decisions that will be expensive to reverse. Every ADR answers:

- **Problem** — what needed deciding.
- **Context** — the constraints in play at the time.
- **Options considered.**
- **Decision.**
- **Evidence** — what the decision rests on, and at which level of the evidence hierarchy.
- **Rejected alternatives** — and specifically why.
- **Consequences** — including the ones you don't like.
- **Reversal cost** — how hard is it to undo in a year?

Do not write ADRs for trivial implementation details. The value is entirely in the
expensive-to-reverse decisions: data model shape, tenancy boundaries, authentication
model, transaction and consistency strategy, the choice to introduce (or not introduce)
distribution, and anything that becomes load-bearing for other modules.
