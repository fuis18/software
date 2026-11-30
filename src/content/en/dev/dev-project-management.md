---
title: Dev Project Management
subtitle: Project management tools
group: Project Management
order: 18
summary: "How to coordinate who does what and when it's done on an agile team?"
---

## Methodologies

| Methodology | When it fits                                                        |
| ----------- | ------------------------------------------------------------------- |
| **SCRUM**   | Work in fixed sprints (1-4 weeks) with defined roles and ceremonies |
| **Kanban**  | Continuous flow with a WIP limit, no fixed sprints                  |
| **XP**      | Technical quality front and center: TDD, pair programming, CI, refactoring |
| **Lean**    | Cut waste and optimize the flow of value                            |
| **SAFe**    | Coordinate many teams and portfolios in a large organization        |

## Agile

Agile is the framework that gives meaning to SCRUM, Kanban, XP, and Lean: incremental delivery, short feedback loops, and self-organizing teams. SAFe extends that approach to large organizations with multiple teams and portfolios.

| Agile principle         | How it's applied                                                    |
| ----------------------- | ------------------------------------------------------------------- |
| Incremental delivery    | Every cycle ends with something usable, not with a progress report  |
| Short feedback          | The demo and retrospective adjust the next cycle                    |
| Self-organizing teams   | Whoever does the work decides how; leadership removes impediments   |
| Expected change         | The backlog is reordered with new information, not frozen up front  |

## Platforms

| Platform         | When to choose it                                                         |
| ---------------- | ------------------------------------------------------------------------- |
| **Plane**        | The team lives in issues, cycles, and sprints, with a direct link to code |
| **Vikunja**      | Tasks for the whole organization (non-dev areas), with calendars and Gantt |
| **AppFlowy** 🦀  | Offline work on desktop and mobile, data on your own machine              |
| **Kaneo**        | Just the board, no sprint machinery                                       |
| **Teable**       | Work over visual tables, with direct SQL on the data                      |
| **Forge issues** | Free baseline, living next to the code (see [dev-vcs](../dev-vcs/))       |

All are self-hosted with free licenses (AGPL except Kaneo, MIT). Plane imports from Jira and GitHub, and its webhooks bring commits, PRs, and CI statuses into the issue, with alerts from [ops-incident](../../ops/ops-incident/) opening tickets automatically.

## Plane in depth

| Feature          | What you can do                                                                          |
| ---------------- | ---------------------------------------------------------------------------------------- |
| Workflows        | A state flow per issue type (To Do → In Progress → Done), designed per project           |
| Automations      | "When this, do that" rules: PR merged → issue to Done, blocker closed → notify           |
| Views and filters | Kanban, list, spreadsheet, and calendar over the same issues                            |
| Cycles and modules | Set the sprint rhythm and group longer-running themes                                   |
