---
title: Dev Diagrams
subtitle: Draw to communicate
group: Project Management
order: 20
summary: "What to draw to agree on scope, flows, and structure without relying on meetings?"
---

## Which diagram, for what

| Question to answer                                      | Diagram                  |
| ------------------------------------------------------- | ------------------------ |
| Who uses the system and for what?                       | Use cases                |
| How is the domain structured?                           | Classes / data model     |
| What happens over time between components?              | Sequence                 |
| What is the flow of a process with decisions?           | Activity                 |
| Which states does an entity go through, and who triggers them? | State              |
| How does the system look to different audiences?        | C4                       |

Drawing is for communicating, not for archiving: a diagram is understood in a meeting and goes stale in three months if nobody updates it. Use it while it resolves a conversation; if it only documents, it's usually unnecessary.

## UML

| Diagram      | To decide                                                                                  |
| ------------ | ------------------------------------------------------------------------------------------ |
| Use cases    | Scope: actors and what they can do; whatever is outside the box is outside the project     |
| Classes      | Domain before writing the ORM: entities, attributes, and relationships                     |
| Sequence     | An endpoint with more than two participants: request, validation, query, response, errors  |
| Activity     | Processes with decisions and branches: user signup, pipelines, and workflows               |
| State        | Lifecycle and valid transitions: the spec when the database has rules                      |

## Data model

| Situation     | What to keep                                                                          |
| ------------- | ------------------------------------------------------------------------------------- |
| SQL           | Real tables with columns, PK/FK, and cardinalities: a snapshot of the database         |
| With an ORM   | A single dialect (classes or ER) kept in sync with migrations: avoid two sources of truth |

## Tools

| Tool                       | Model                  | When                                                                                       |
| -------------------------- | ---------------------- | ------------------------------------------------------------------------------------------ |
| **Mermaid**                | Diagrams as code       | The default: lives in markdown, reviewed in PR; sequence, classes, state, activity, and ER  |
| **draw.io (diagrams.net)** | Free visual editor     | Complex layouts Mermaid can't achieve; commit the `.drawio` and regenerate the exported SVG/PNG |
| **PlantUML**               | Diagrams as code       | As-code alternative with more UML diagram types                                            |
| **Excalidraw**             | Freeform canvas        | Whiteboard sketches, not for archiving                                                     |

If the diagram is kept alive, use as-code (Mermaid/PlantUML); if it's a one-off architecture snapshot to present, draw.io is enough and doesn't incur the synchronization debt.

## C4

Four-level architecture (context, containers, components, code) to explain the system to different audiences: C4 context for the product, containers for the team. The natural complement to the patterns in [back-architectures](../back-architectures/). Drawn in Mermaid, PlantUML (with the C4 library), or Structurizr.

> What comes before these diagrams —what is requested, what is decided, and what is tested— is in [dev-planning](../dev-planning/); the diagram illustrates, the requirement rules.
