---
title: Dev Planning
subtitle: What happens before writing code
group: Project Management
order: 19
summary: "What to write before the first commit so that 'done' isn't up for debate?"
---

## Requirements

A requirement answers one question: what should the system do, and how will we know that it does it? Writing it down forces you to resolve ambiguities before the code does — and code always resolves them its own way.

- **Functional** — what it should do: observable behaviors from the outside ("the user can reset their password"). Written as user stories with acceptance criteria (Given/When/Then) so that "it's done" is verifiable and not an opinion.
- **Non-functional** — how it should do it: performance, security, availability, limits ("99.9% availability", "response < 200 ms"). They're not optional: they're usually what breaks the project in production when nobody wrote them down.
- **The requirements document** — when a project justifies more than an issue: a first page of vision (problem, users, measurable goals) and, behind it, detail grouped by module with numbered requirements (REQ-001...) so they can be referenced in specs, tests, and ADRs. The classic format is an SRS, but judgment matters more than the template: numbered, traceable, and in the repo.
- **The minimum needed** — not everything deserves a document: for a small task, a bullet in the issue is enough; the full format pays off when more than one person is involved or when "done" starts being debated.

## Test traceability

The natural complement to numbered requirements: which test covers which requirement, defined before coding, not reconstructed afterwards.

- **REQ ↔ test matrix** — every numbered requirement in the document is crossed against the test cases that cover it; the empty cell is a bug waiting for production. If a requirement can't be tested, it isn't well written.
- **Acceptance criteria as cases** — the Given/When/Then of the stories become almost 1:1 test cases; that way "it's done" is defined by the matrix, not by the opinion of whoever closes the issue.
- **The right time** — building the matrix during planning forces you to discover unlikely requirements (how do you test "99.9% availability"?) while changing them is free. Reconstructing it at the end of the project only measures what's left; it doesn't guide what gets built.

## Documents

The right document is the one that gets read without anyone having to remember it. Rule of thumb: if it lives in the repo, it lives beside the code it describes.

- **One-pager** — a page summarizing the what and why of a feature: context, goal, scope, and out of scope. The cheap format, fitting in the issue description or in `docs/`.
- **Full spec** — when several teams, interfaces, or money are involved: behaviors, edge cases, and success metrics. Reviewed in PR like any other code ([dev-vcs](../dev-vcs/)).
- **Where it lives** — in the repo (`docs/` or beside the feature), versioned and reviewed in PR. The tools where the team keeps the rest of its documentation (wikis, docs-as-code) are covered in [dev-project-management](../dev-project-management/).

## ADR

An _Architecture Decision Record_ is the note that answers "why did we decide this?" six months later, when the chat thread is gone. One per expensive-to-reverse decision — not per technical choice.

```adr
# ADR-001: Postgres instead of MongoDB

## Context
What was happening and what pressures existed (data volume, team, deadlines).

## Decision
We chose X because... (and which option was discarded).

## Consequences
What we gained, what we gave up, and what to watch out for.
```

- **Format** — context / decision / consequences; fits on half a page. Without it the decision is lost; with too much text, nobody writes one.
- **When to write one** — when the discarded option was also reasonable (framework change, database choice, sync vs. async). If there was only one viable option, there's no decision to record.
- **Where it lives** — in `docs/adr/` with a sequential number, created in a PR; from there the patterns in [back-architectures](../back-architectures/) and the principles in [dev-principles](../dev-principles/) are linked.

> When the explanation needs a drawing —use cases, classes, sequences, activities, the data model— the [dev-diagrams](../dev-diagrams/) page covers it: which diagram to use and with which tool.
