---
title: Dev Testing
subtitle: What and how to test
group: Project Management
order: 21
summary: "What to test at each level so the suite stays fast and survives refactors?"
---

## The pyramid

| Level           | Test                                            | Speed         | How many |
| --------------- | ----------------------------------------------- | ------------- | -------- |
| **Unit**        | Isolated functions and modules                  | Milliseconds  | Thousands |
| **Integration** | Components collaborating (DB, API, queue)      | Seconds       | Dozens   |
| **E2E**         | Complete user flows in the real system          | Minutes       | A few    |

The pyramid shape matters: many cheap tests at the bottom, few expensive ones at the top. Inverting it — a few unit tests and a heavy e2e suite — is the classic recipe for slow, flaky CI that nobody maintains. The test suite that runs on every commit is the [ops-ci](../../ops/ops-ci/) pipeline; this page is about writing the tests that pipeline runs.

## Unit

They validate isolated units of code — a function, a hook, a utility — without touching the network, disk, or database.

- **What to cover** — logic with decisions: happy paths, edge cases, and errors. If a function has no branches or state, it may not need its own test; effort goes where the complexity is.
- **Isolate with test doubles** — when the unit collaborates with something slow or external, replace that dependency:

| Double   | What it does                                                  |
| -------- | ------------------------------------------------------------- |
| **Stub** | Fixed responses: "when you ask for X, I return Y"              |
| **Mock** | Verifies interactions: "this should have been called with Z"   |
| **Fake** | A real lightweight implementation (an in-memory DB, a fake repo) |

Rule of thumb: stubs for inputs, mocks in moderation — a test full of mocks verifies the implementation instead of the behavior, and breaks on every refactor without catching bugs.

- **Naming** — the test name is the specification: `rejects the payment if the card is expired` says more than `testPayment3`.

## Integration

They verify that the pieces collaborate: the endpoint against the real database, the handler against the queue, the UI component against the store.

- **The point** — this is where bugs live that unit tests miss: misunderstood contracts, invalid SQL, broken serialization. A unit test with a mocked database will never discover a typo in the query.
- **Bounded realism** — a real database (in a container, disposable), not database mocks: faking what you're supposed to be testing cancels out the level.
- **Tools** — Testing Library for UI interaction with the system, testcontainers or equivalents for ephemeral external dependencies.

## E2E

They simulate complete user flows on the deployed system: open the app, log in, make a purchase, verify the result.

- **Playwright** — the standard tool: multi-browser, autowait (waits for elements instead of sleeps), traces to debug the failing step.
- **Stagehand** — browser automation on top of Playwright, driven by scripts or AI; useful for exploring flows and bootstrapping tests before settling them as deterministic code. The rule: whatever stays in the permanent suite must be reproducible, not probabilistic.
- **Only the critical path** — every e2e test is expensive to write, slow to run, and fragile by nature; the criterion is to test flows that must never break (signup, login, payment) and rely on lower levels for the rest.
- **Stable selectors** — the difference between a maintainable suite and a pile of flaky tests; selection priority:

  1. **Roles (ARIA)** — the most stable.
  2. **Text / labels / placeholders**.
  3. **data-testid** — when there's no other option.
  4. **CSS selectors** — last resort, they break easily.

## Coverage

- **What it measures** — the percentage of code executed by the tests. Useful as a gap detector: a critical module at 20% says something.
- **Its limits** — 100% coverage means nothing was really tested: you can cover all the code with weak assertions. The metric incentivizes trivial tests when it becomes the goal.
- **Healthy use** — a modest floor threshold (a drop in coverage fails the build), but quality is judged by reading the tests, not by looking at the number. A coverage quality gate lives in the [ops-ci](../../ops/ops-ci/) pipeline.

## Healthy suite

- **Deterministic** — a test either always passes or always fails; never "sometimes". Fix or delete the flaky test the same day: if it stays, the team learns to re-run and ignore red, and the whole suite loses authority. Typical causes: order dependencies, fixed sleeps instead of waits, shared data, system clock/date.
- **Fast and parallel** — the suite that runs on every push defines how often people integrate; if it runs in 30 seconds, people run it always. If it takes 30 minutes, people stop running it locally and CI becomes the bottleneck.
- **Behavior, not implementation** — the test survives refactors when it asserts what comes out (result, contract, observable state), not how it got there (internal calls, order of private methods).
- **Where it lives** — beside the code it tests, versioned in the same repo and reviewed in PR ([dev-vcs](../dev-vcs/)): a PR without its test is half a change.
- **TDD as an option, not dogma** — writing the test first is an excellent tool when the contract is clear (algorithms, parsers, APIs); forced onto exploratory UI or prototypes, it costs more than it gives.

> What gets tested comes from planning — requirements and acceptance criteria in [dev-planning](../dev-planning/), traced in the REQ ↔ test matrix. Whoever runs the suite on every commit is [ops-ci](../../ops/ops-ci/).
