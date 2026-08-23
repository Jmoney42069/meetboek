# Review Checklists

Working checklists for the areas where business-critical systems actually break.
Pull up the sections relevant to what you're touching — you don't need all of them
on every change.

## Contents

1. [Data integrity](#1-data-integrity)
2. [State machines](#2-state-machines)
3. [Permissions](#3-permissions)
4. [Security](#4-security)
5. [Error handling](#5-error-handling)
6. [Idempotency](#6-idempotency)
7. [Integrations](#7-integrations)
8. [Concurrency](#8-concurrency)
9. [Database performance](#9-database-performance)
10. [Observability](#10-observability)
11. [Backups and recovery](#11-backups-and-recovery)
12. [UI quality](#12-ui-quality)
13. [Empty, edge and failure states](#13-empty-edge-and-failure-states)
14. [Testing](#14-testing)
15. [Code review mode](#15-code-review-mode)
16. [Red team mode](#16-red-team-mode)

---

## 1. Data integrity

Treat the database as the operational source of truth. Before changing a schema,
determine:

- ownership and lifecycle of the data
- relationships and cardinality
- constraints, uniqueness, nullability
- deletion behavior (cascade? restrict? soft delete? what breaks?)
- historical and audit requirements
- concurrency behavior
- migration strategy — including rollback and the window where old and new code run together
- indexing requirements

Then ask the question that catches most integrity bugs:

> **Can the database represent an impossible business state?**

If yes, decide deliberately where that state should be prevented:

- database constraints (strongest, survives every code path and every future developer)
- transactions
- application logic
- authorization
- workflow state machines

Prefer enforcing invariants as close to the source of truth as practical. An invariant
enforced only in one service method is an invariant that a script, an admin panel, or
next year's endpoint will violate.

## 2. State machines

Whenever an entity has meaningful states, define explicitly:

- valid states
- valid transitions
- forbidden transitions
- who may perform each transition
- side effects of each transition
- rollback behavior
- audit requirements

```
DRAFT → SENT → ACCEPTED → COMPLETED → INVOICED → PAID
```

Do not allow arbitrary status mutation when the business requires controlled
transitions. Concretely: what happens if someone `PATCH`es status from `DRAFT`
straight to `PAID`? If the answer is "it works", that is the finding.

## 3. Permissions

`admin / user` is not a permission model. Model permissions around actual operations.
For every sensitive action, determine who can:

- read · create · update · delete
- approve
- export
- see financial information
- see personal information
- change status
- override business rules

Enforce and test authorization at the API/backend level. Hiding a button is a UX
choice, never a security control — the endpoint is still there.

Check both directions of escalation:
- **Vertical** — a lower-privileged role performing a higher-privileged action.
- **Horizontal** — a legitimate user reaching another user's or another tenant's objects.

## 4. Security

### Authentication
Session handling · password/credential model · MFA where appropriate · session
expiration · token security · credential storage.

### Authorization
Horizontal privilege escalation · vertical privilege escalation · object-level
authorization · tenant boundaries · API authorization.

### Input
Injection · validation · file uploads · malformed payloads · unsafe serialization.

### Infrastructure
Secrets · environment variables · network exposure · TLS · database access ·
server access.

### Application
CSRF where applicable · XSS · SSRF · insecure direct object references · unsafe
redirects · rate limiting · abuse protection.

### Business logic — mandatory, and the category most often skipped

> **Can a legitimate user abuse a legitimate feature to perform an illegitimate action?**

Examples of the shape: applying a discount twice, editing an invoice after it is paid,
re-submitting an approved order with modified amounts, exporting the full customer
table through a report filter, assigning work to themselves and approving it.

## 5. Error handling

Every important operation needs an intentional failure path. For each, answer what
happens on:

- success
- validation failure
- authorization failure
- dependency failure
- database failure
- timeout
- partial failure
- duplicate request
- retry
- recovery

Framework defaults are a decision too — evaluate whether they are appropriate here
rather than inheriting them by accident. A 500 with a stack trace, a silently swallowed
exception, and a half-committed write are three different production incidents.

## 6. Idempotency

Any operation involving payments, invoices, emails, webhooks, external APIs,
background jobs, notifications, imports, or synchronization must be evaluated for
duplicate execution.

> **What happens if this request runs twice?**

If the answer is "it creates two things", investigate idempotency: idempotency keys,
unique constraints, deduplication on external event IDs, or state checks inside the
transaction. Retries are not hypothetical — clients double-click, networks time out
after the server committed, and webhook providers deliver at-least-once by design.

## 7. Integrations

Treat every external dependency as unreliable. External systems will time out, return
malformed data, change their API, deliver duplicate events, go down, rate-limit,
expire credentials, and partially process requests.

Every integration needs an explicit strategy for:

- retries and backoff
- timeouts
- idempotency
- logging
- failure states (what does the user see? what does the record look like?)
- reconciliation (how do you detect and repair divergence?)
- credential rotation
- API version changes

## 8. Concurrency

> **What happens if two users do this simultaneously?**

Concrete cases worth walking through: two people assign the same employee, two people
edit the same work order, two users approve the same invoice, two webhooks arrive at
once, two payments process simultaneously.

Evaluate: transaction boundaries and isolation level, locking (and lock ordering),
unique constraints, optimistic concurrency (version columns), atomic updates
(`UPDATE ... WHERE status = 'X'` rather than read-modify-write), and time-of-check /
time-of-use gaps.

## 9. Database performance

Database size alone is not a scaling metric. Monitor and reason about:

query latency · slow queries · query plans · indexes · connection pool usage · CPU ·
memory · I/O · locks · table growth · cache efficiency · transaction duration.

Optimize based on evidence — a measured plan or a real slow-query log — never on
speculation. Equally, don't dismiss a known N+1 or a missing index on a growing table
as premature optimization; that's evidence, not speculation.

## 10. Observability

A production system must be able to explain what happened.

Cover: application errors · latency · database health · database connections · CPU ·
RAM · disk · storage growth · queue failures · integration failures · authentication
failures · unusual activity · backup status · recovery status.

Every critical alert must answer:

1. What failed?
2. Where?
3. When?
4. How severe?
5. Who is affected?
6. What action should be taken?
7. What is the expected recovery procedure?

Do not create noisy alerts nobody responds to — an ignored alert channel is worse than
no alert, because it produces false confidence.

## 11. Backups and recovery

Backups existing is not the same as recovery working. Never mark backup infrastructure
"done" merely because backups run.

Verify: frequency · retention · encryption · off-site storage · backup integrity ·
restoration process · restoration time · point-in-time recovery where required ·
the disaster recovery procedure end to end.

Perform actual restoration tests periodically. An untested backup is a hypothesis.

Define, and flag as UNKNOWN if nobody can answer them:

- **RPO** — maximum acceptable data loss.
- **RTO** — maximum acceptable recovery time.

## 12. UI quality

Every button and interaction needs intentional behavior. For each action:

- What happens on success?
- What happens on failure?
- Is a loading state shown?
- Can the user accidentally click twice?
- Is a destructive action confirmed?
- Is the action reversible?
- Is feedback provided?
- What happens with empty data? With huge data?
- What happens on mobile / narrow layouts?
- What happens without permissions?
- What happens offline or during connection failure?

"No visible error" is not the same as correct behavior — it is frequently the symptom
of a swallowed one.

## 13. Empty, edge and failure states

Review every feature against all twelve:

1. Normal
2. Empty
3. Loading
4. Error
5. Permission-denied
6. Partial data
7. Large data
8. Duplicate data
9. Invalid data
10. Network failure
11. Concurrent operation
12. Recovery

A feature is not complete until these have been considered.

## 14. Testing

Testing belongs at multiple levels:

- **Unit** — business logic and deterministic functions.
- **Integration** — database, API, and integration behavior.
- **End-to-end** — real user workflows.
- **Security** — authentication, authorization, abuse, business logic.
- **Regression** — a fixed bug must never silently return.
- **Failure** — behavior during dependency and infrastructure failure.

For every important feature, answer plainly:

> **Which test proves this actually works?**

If the answer is "it worked when I clicked it", that is not a test — see the definition
of done in `feature-protocol.md`.

## 15. Code review mode

Before approving code, attempt to break it. Look specifically for:

incorrect assumptions · hidden coupling · race conditions · security flaws ·
permission bypasses · data corruption · duplicate processing · missing validation ·
missing error states · poor transaction boundaries · unhandled exceptions · brittle
dependencies · migration risks · performance regressions · maintainability problems.

Do not merely summarize what the code does. Try to prove it wrong. A review that
produces only a description has not reviewed anything.

## 16. Red team mode

For every major feature, run the adversarial pass. Ask, in order:

- If I wanted to break this system, how would I do it?
- If I wanted to corrupt data without being noticed, how would I do it?
- If I wanted to accidentally trigger this operation twice, how would I do it?
- If I were a malicious employee, what could I abuse?
- If the database disappeared right now, what happens?
- If the external API disappeared right now, what happens?
- If this system had 10x the current data, what breaks first?
- If the original developer disappeared tomorrow, what would be impossible to maintain?

The last one is not a joke question. Undocumented tribal knowledge is an operational
risk with the same profile as a missing backup.
